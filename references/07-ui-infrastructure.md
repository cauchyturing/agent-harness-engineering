# Terminal UI and Infrastructure Patterns

---

### 1. Custom Ink Renderer (Full Reimplementation)

**Problem**: npm ink lacks hardware scroll, blit optimization, character interning, and
double-buffering. Streaming 100+ tokens/sec hits all four limits.

**Pattern**: Replace ink internals, keep React as component model. Pipeline:
Reconciler(ConcurrentRoot) -> Yoga layout -> ScreenBuffer -> diff -> terminal write.
ConcurrentRoot: useTransition (markdown re-parse), useDeferredValue (scroll debounce).

**Implementation**:
```
ReactReconciler(ConcurrentRoot) -> YogaLayout(root) -> renderToBuffer(tree, buf)
  -> diff(prevBuf, nextBuf) -> flush(terminal, dirtyRegions)
```

**Why it works**: Each stage independently optimizable. ConcurrentRoot interrupts long
re-parse for keystrokes (input latency <8ms).

**Anti-pattern**: Wrapping ink with workarounds (`<Static>` abuse, manual ANSI). Fragile
layer that breaks on upgrades.

---

### 2. Screen Buffer with Integer Interning

**Problem**: 200x50 = 10K cells. String comparison per cell per field at 60fps = 600K
string ops/second just for diff.

**Pattern**: Intern all cell attributes to integer IDs. **CharPool**: `Int32Array[128]`
ASCII direct-index + `Map` Unicode fallback. **StylePool**: composite fg/bg/bold/... ->
single int (<20 unique typical). **HyperlinkPool**: url+id -> int (sentinel 0 = none).
Cell = `[charId, styleId, hyperlinkId, width]`. Diff = integer `===`.

**Implementation**:
```
class CharPool {
  ascii = new Int32Array(128)  // O(1) lookup, pre-filled 0..127
  unicode = new Map<string, number>()
  intern(ch: string): number {
    const c = ch.charCodeAt(0)
    return c < 128 ? this.ascii[c] : (this.unicode.get(ch) ?? this._add(ch))
  }
}
```

**Why it works**: Integer comparison = single CPU instruction. 95%+ hits ASCII fast path.

**Anti-pattern**: Cells as objects + deep equality. GC pauses visible as frame drops.

---

### 3. Blit Optimization

**Problem**: During streaming only last few lines change. Naive renderer re-walks
entire Yoga tree -- cost proportional to total content, not delta.

**Pattern**: Cache each DOM node's rendered output. If Yoga position/size unchanged and
not dirty, COPY cached region. `layoutShifted` propagates when ancestor geometry changes.

**Implementation**:
```
if (prev && !node.dirty && !node.layoutShifted && sameGeometry(prev, layout)) {
  buf.copyRegion(prevBuf, prev.x, prev.y, prev.w, prev.h)  // BLIT
  return
}
for (const child of node.children) renderNode(child, buf, prevBuf, cache)
```

**Why it works**: Only the token-receiving text node is dirty. Everything else blitted.
Cost = O(dirty nodes), 50-100x reduction for 500-line conversations.

**Anti-pattern**: Relying solely on diff stage -- catches unchanged cells but renderer
already paid the tree-walk cost. Blit eliminates upstream cost.

---

### 4. Hardware Scroll (DECSTBM)

**Problem**: ScrollBox scrolls by a few rows, nothing else moved. Even with diff,
O(viewport) cells rewritten. 50-row terminal, delta=1: ~10K cells vs ~200 needed.

**Pattern**: DECSTBM (`CSI top;bottom r`) sets scroll region, `CSI n S`/`CSI n T`
scrolls, then render only newly revealed rows. Terminal hardware handles pixel shift.

**Implementation**:
```
if (delta === 0 || scrollBox.parent.hasOtherDirtyChildren()) return false
terminal.write(`\x1b[${top+1};${bottom+1}r`)  // set scroll region
terminal.write(delta > 0 ? `\x1b[${delta}S` : `\x1b[${-delta}T`)
renderRows(scrollBox, revealedStart, revealedEnd)
terminal.write(`\x1b[r`)  // reset
```

**Why it works**: Terminal scroll = memory move, no retransmission. O(delta) vs
O(viewport). Biggest single optimization for LLM streaming, especially over SSH.

**Anti-pattern**: Full-viewport redraws. Stutters on slow connections.

---

### 5. Virtual Scroll with Quantized Commits

**Problem**: Thousands of lines. Mounting all as React elements = O(mounted)
reconciliation, unbounded memory. Standard virtualization conflicts with React.

**Pattern**: `scrollBy()` mutates DOM directly (bypasses React). React commits only
when mounted range shifts by SCROLL_QUANTUM=40 rows. MAX_MOUNTED_ITEMS=300 cap.
OffscreenFreeze returns cached ReactElement reference -- React `===` bail.

**Implementation**:
```
scrollBy(delta) {
  this.scrollTop += delta; this.yogaNode.markDirty()
  const newStart = Math.floor(this.scrollTop / SCROLL_QUANTUM) * SCROLL_QUANTUM
  if (newStart !== this.mountedRange.start)
    this.setMountedRange({ start: newStart, end: newStart + MAX_MOUNTED_ITEMS })
}
function OffscreenFreeze({ cached }) { return cached }  // same ref -> bail
```

**Why it works**: Scroll at 60+ Hz, React reconciles at most per ~40 rows. Bounded
mount = bounded cost regardless of conversation length.

**Anti-pattern**: Scroll -> setState (reconciles every tick = jank). Unbounded mount
with React.memo (prevents re-render but not mount cost).

---

### 6. Streaming Markdown Split

**Problem**: LLM output is a growing markdown string. Re-parsing per token = O(n^2).
Incremental parsing is non-trivial (``` changes interpretation of everything after it).

**Pattern**: Split at last stable top-level block boundary. stablePrefix parsed once,
memoized. Only unstableSuffix re-lexed per delta. Fast path: skip lexer if no markdown
syntax in first 500 chars of suffix.

**Implementation**:
```
const boundaryIdx = findLastStableBoundary(fullText)
const stableBlocks = stableText === prev.source ? prev : parse(stableText)
if (!hasMarkdownSyntax(unstableText, 500)) return [...stableBlocks, plainText(unstableText)]
return [...stableBlocks, ...parse(unstableText)]
```

**Why it works**: Stable prefix grows monotonically. Unstable suffix = last paragraph
(rarely >few hundred chars). O(n^2) -> O(n) amortized.

**Anti-pattern**: Full re-parse per token. 4K tokens = ~8M chars processed total.

---

### 7. Pure-Function Vim State Machine

**Problem**: Vim keybindings (modes, operator-pending, counts, registers) need a state
machine. Mutable class = hard to test + subtle state-reset bugs.

**Pattern**: `transition(state, input) -> { next, execute? }`. State is immutable value.
Execute callback called post-transition by caller, keeping side effects out entirely.

**Implementation**:
```
function transition(state: VimState, input: KeyEvent): TransitionResult {
  if (state.mode === "normal" && input.key === "d")
    return { next: { ...state, mode: "operator-pending", operator: "d" } }
  if (state.mode === "normal" && input.key === "i")
    return { next: { ...state, mode: "insert" }, execute: ctx => ctx.startInsert() }
  return { next: state }
}
```

**Why it works**: Testing = `assert transition(A, key) === B`. No mocking, no lifecycle.

**Anti-pattern**: Stateful class with `handleKey()` mutating fields + inline side
effects. Bugs hide in forgotten state resets between operations.

---

### 8. File System Abstraction

**Problem**: Tests need fs control without real disk. Symlinks bypass permission rules
(allowed path -> forbidden path).

**Pattern**: `FsOperations` interface wrapping all fs calls. `get/setFsImplementation()`
for test injection. `getPathsForPermissionCheck()` resolves entire symlink chain (depth
40) -- ALL intermediate paths must pass permission check.

**Implementation**:
```
let impl: FsOperations = realFsOps  // swappable for tests
function getPathsForPermissionCheck(path) {
  const paths = [path]; let current = path
  for (let d = 0; d < 40; d++) {
    try { current = resolve(dirname(current), impl.readlinkSync(current)); paths.push(current) }
    catch { break }
  }
  return paths  // ALL must pass
}
```

**Why it works**: Thin indirection, no production overhead. Symlink chain resolution
closes the permission bypass vector.

**Anti-pattern**: Global `jest.mock('fs')` (leaks, misses symlinks). Checking only final
resolved path.

---

### 9. CLAUDE.md Discovery and @include

**Problem**: Project instructions from multiple sources at different filesystem levels.

**Pattern**: Walk CWD to root: managed -> user -> project -> local -> auto-memory.
`@include` with depth-5 limit, circular detection, extension allowlist. Conditional
rules via frontmatter `paths:` globs.

**Implementation**:
```
function processIncludes(content, basePath, depth, seen) {
  if (depth > 5 || seen.has(basePath)) throw Error("depth/circular limit")
  seen.add(basePath)
  return content.replace(/@include\s+(.+)/g, (_, ref) => {
    const resolved = resolve(dirname(basePath), ref)
    if (!ALLOWED_EXT.has(extname(resolved))) throw Error("disallowed ext")
    return processIncludes(readFileSync(resolved, "utf-8"), resolved, depth+1, new Set(seen))
  })
}
```

**Why it works**: Walk-to-root handles monorepos. Depth + circular limits prevent
runaway. Extension allowlist blocks executables.

**Anti-pattern**: Single monolithic config. Unlimited include depth. No ext allowlist.

---

### 10. Multi-Source Settings System

**Problem**: Settings from 5+ sources with different trust levels and override semantics.

**Pattern**: Tiers (Default < User < Project < Local < Flag < Policy), later wins. Zod
validates per-field (keep valid fields when others fail). Enterprise: systemd-style
drop-in dirs (`policy.d/*.json`).

**Implementation**:
```
for (const tier of TIER_ORDER) {
  const result = Schema.safeParse(sources.get(tier))
  if (result.success) { merged = deepMerge(merged, result.data); continue }
  for (const [k, v] of Object.entries(raw))
    if (Schema.shape[k]?.safeParse(v).success) merged[k] = v  // field-level fallback
}
```

**Why it works**: One bad field doesn't kill config. Explicit tier order.

**Anti-pattern**: All-or-nothing validation (unknown key = tool refuses to start).

---

### 11. Git Integration with Security Hardening

**Problem**: Crafted branch names, fake `.git` files, adversarial SHAs exploit naive
git integration for injection or trust bypass.

**Pattern**: `findCanonicalGitRoot` validates `.git` file (must start `gitdir: `,
resolve to existing dir). `isSafeRefName`: allowlist `[a-zA-Z0-9._/-]`.
`isValidGitSha`: 40/64 hex only. `GitHeadWatcher`: mtime-cached.

**Implementation**:
```
const SAFE_REF = /^[a-zA-Z0-9._\/-]+$/
function isSafeRefName(ref) { return ref.length > 0 && ref.length < 256 && SAFE_REF.test(ref) }
function isValidGitSha(sha) { return (sha.length===40||sha.length===64) && /^[0-9a-f]+$/.test(sha) }
```

**Why it works**: Allowlist rejects unknown threats. Mtime cache avoids subprocesses.

**Anti-pattern**: Unvalidated ref names in shell commands (`main; rm -rf /`).

---

### 12. slowLogging via TC39 using Declarations

**Problem**: Performance instrumentation needs zero-cost when fast, zero import in
external builds, no try/finally boilerplate.

**Pattern**: `using _ = slowLogging\`description\`` returns Disposable. Logs only if
threshold exceeded. DCE to no-op singleton. Tagged template defers string building.

**Implementation**:
```
function slowLogging(strings: TemplateStringsArray, ...values: unknown[]): Disposable {
  if (!SLOW_LOG_ENABLED) return NO_OP_DISPOSABLE  // DCE eliminates
  const start = performance.now()
  return { [Symbol.dispose]() {
    const elapsed = performance.now() - start
    if (elapsed > THRESHOLD)
      log.warn(`Slow (${elapsed.toFixed(1)}ms): ${strings.reduce((a,s,i) => a+s+(values[i]??""), "")}`)
  }}
}
```

**Why it works**: `using` guarantees dispose on scope exit. Deferred string concat =
happy path zero-cost. Tree-shaking removes everything in external builds.

**Anti-pattern**: `console.time`/`timeEnd` (verbose, always formats). Eager formatting
even when discarded.

---

### 13. Configuration Management

**Problem**: Two-tier persistent config (user-global + per-project) must survive
concurrent writes, crashes, auth rotation, and schema evolution.

**Pattern**: GlobalConfig + ProjectConfig (nested by project path). Write-through cache
+ file locking. `fs.watchFile` for multi-terminal freshness. Auth-loss guard rejects
writes destroying valid auth. Migrations: version-gated, idempotent, stamped.

**Implementation**:
```
write(updater) {
  acquireLock(this.lockfile)
  try {
    const fresh = readFromDisk()
    const updated = updater(fresh)
    if (fresh.auth?.token && !updated.auth?.token) throw Error("Would destroy auth")
    writeToDisk(updated); this.cache = updated
  } finally { releaseLock(this.lockfile) }
}
for (const m of migrations)
  if (data.schemaVersion < m.version) { data = m.up(data); data.schemaVersion = m.version }
```

**Why it works**: Write-through = fast reads. Locking prevents concurrent corruption.
Auth guard catches updater bugs. Idempotent migrations survive mid-crash.

**Anti-pattern**: In-memory only (lost on crash). No locking. Non-idempotent migrations.
Auth without guard.
