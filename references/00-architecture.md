# Architecture Patterns

---

### 1. Four Execution Modes from One Binary

**Problem**: An agentic tool must run as interactive REPL, headless SDK, MCP server, and
bridge daemon -- but four codebases diverge immediately.

**Pattern**: One binary, multiple entry points. A top-level dispatcher routes to
mode-specific thin shells that wire the same runtime core with different I/O adapters.

**Implementation**:
```
enum CliAction {
    Repl { model, tools, perms },       // Interactive TUI
    Prompt { prompt, model, format },   // Headless / SDK one-shot
    McpServe { transport },             // MCP server (JSON-RPC)
    BridgeDaemon { config },            // Long-running WebSocket bridge
}

fn main() {
    match parse_args() {
        Repl { .. }    => run_repl(runtime),      // stdin loop + TUI
        Prompt { .. }  => run_oneshot(runtime),    // single turn, stdout, exit
        McpServe { .. }=> run_mcp(runtime),        // JSON-RPC over stdio/SSE
        Bridge { .. }  => run_bridge(runtime),     // persistent WS loop
    }
}
```
The `runtime` (conversation loop + tool executor + permissions + hooks) is identical
across all four. Only the I/O boundary differs. Entry-point shells are <200 lines each.

**Why it works**: The conversation loop is the hardest code (tool execution, permissions,
hooks, compaction, streaming). Writing it once means fixes propagate to all modes.

**Anti-pattern**: Forking per mode. Within months one mode gets features the others lack,
and callers find bugs that exist only in their mode.

**Evidence**: Claude Code ships REPL, headless `-p`, MCP server, and bridge daemon from
one binary. Entry points (`cli.tsx`, `mcp.ts`, `sdk/`) are thin dispatchers.

---

### 2. Bootstrap State as Import Graph Leaf

**Problem**: Process-lifetime config (API keys, model, project root) must be accessible
everywhere without prop-drilling, but the state module must not create import cycles.

**Pattern**: A dedicated state module that imports **nothing local**. Module-level mutable
singletons with setter functions called once at startup. Import-graph leaf by construction.

**Implementation**:
```python
# bootstrap/state.py -- DO NOT ADD MORE STATE HERE.
# Imports NOTHING from the local codebase.
_model: str = ""
_api_key: str = ""
_project_root: str = ""

def set_model(m: str) -> None:
    global _model; _model = m
def get_model() -> str:
    return _model
# ... same pattern for each field (keep under ~15)
```
The comment is load-bearing. When this grows beyond ~15 fields, state is leaking.

**Why it works**: Zero local imports means it can never participate in an import cycle.
Any module at any depth can import it freely. Setters enforce write-once-at-startup.

**Anti-pattern**: A "config" module that imports your ORM, logger, and schema validators
-- now half the codebase can't import config without pulling the world.

**Evidence**: Claude Code's `bootstrap/state.ts` imports zero local modules. Stores
process-lifetime values as module-level variables with explicit getters/setters.

---

### 3. Two-Layer State

**Problem**: Bootstrap state (set once) and UI state (changes constantly during streaming)
have different update frequencies. Mixing them means bootstrap writes trigger UI
re-renders, and UI reads pull in bootstrap initialization.

**Pattern**: Layer 1: bootstrap singleton (Pattern 2) for process-lifetime values, no
subscribers. Layer 2: reactive store (~34 lines) for UI state with pub/sub.

**Implementation**:
```typescript
// state/store.ts
interface AppState {
  messages: Message[]; currentToolUse: ToolUse | null;
  isStreaming: boolean; permissionRequests: PermissionRequest[];
}
let state: AppState = { messages: [], currentToolUse: null, isStreaming: false, permissionRequests: [] };
const listeners: Set<(s: AppState) => void> = new Set();

function setState(partial: Partial<AppState>) {
  state = { ...state, ...partial };
  listeners.forEach(fn => fn(state));
}
function subscribe(fn: (s: AppState) => void) { listeners.add(fn); return () => listeners.delete(fn); }
function getState(): AppState { return state; }
```
UI components subscribe to the reactive store. The runtime reads bootstrap directly.
One-directional: reactive store never imports bootstrap.

**Why it works**: The hot path (streaming deltas at 60fps) only touches the reactive
store's small subscriber set, not bootstrap fields that never change.

**Anti-pattern**: One giant store holding both `apiKey` (set once) and `streamingDelta`
(set 100x/second). Every selector fires on every update.

**Evidence**: Claude Code uses `bootstrap/state.ts` (layer 1) and `state/store.ts`
(layer 2, ~34 lines). TUI components subscribe to reactive; runtime reads bootstrap.

**See also**: 08 §4 (Just Enough Complexity) — the 34-line store is a poster child.

---

### 4. AsyncGenerator as Universal Composition Primitive

**Problem**: Many subsystems produce values over time -- conversation loop, tool
execution, hooks, streaming, subagents. They need to compose, cancel, and backpressure.

**Pattern**: Every streaming subsystem is a generator. Compose with `for await...of`.
Cancel with `.return()`. Type each yield value.

**Implementation**:
```python
def run_turn(self, user_input: str):
    yield {"type": "message_start", "session_id": self.session_id}
    for tool_name, tool_input in pending_tool_uses:
        yield {"type": "tool_start", "tool": tool_name}
        result = self.tool_executor.execute(tool_name, tool_input)
        yield {"type": "tool_result", "tool": tool_name, "output": result}
    yield {"type": "message_delta", "text": assistant_output}
    yield {"type": "message_stop", "usage": usage, "stop_reason": reason}

# Consumer composes by iterating; backpressure is free; cancel = stop iterating
for event in engine.run_turn(prompt):
    if event["type"] == "tool_start": ui.show_spinner(event["tool"])
    elif event["type"] == "message_delta": ui.append_text(event["text"])
```

**Why it works**: Generators provide lazy evaluation, natural backpressure (producer
pauses at `yield` until consumer calls `next()`), composability, and cancellation via
`.close()`. Smallest abstraction that solves streaming -- unlike callbacks (no
backpressure), promises (no streaming), or observables (heavy dependency).

**Anti-pattern**: Callback-based streaming with no backpressure. Or: accumulating all
results in memory and returning a batch, losing the streaming benefit.

**Evidence**: Claude Code's query loop, tool pipeline, hooks, and streaming output all
use AsyncGenerator. `stream_submit_message` yields typed events consumed incrementally.

**See also**: 01 §1 (While-True AsyncGenerator Loop), 03 §8 (Streaming Tool Execution), 08 §7 (AsyncGenerator as Lingua Franca).

---

### 5. Feature Flags via Dead-Code Elimination

**Problem**: Internal-only features (debug tools, analytics, experimental modes) must
never ship externally. Runtime flags leave code in the binary.

**Pattern**: Build-time feature resolution. The bundler/compiler eliminates disabled
features entirely. Disabled modules don't exist in the output -- not as dead code, not
as unreachable branches, not at all.

**Implementation**:
```javascript
// Bundler replaces feature() with literal true/false; tree-shaker removes dead branch
const debugger = feature('INTERNAL_DEBUGGER') ? require('./internal/debugger') : null;
// External build: debugger.js and its transitive deps don't exist in the binary
```
```rust
#[cfg(feature = "internal")]
mod advanced_debugger;  // External build: doesn't compile, doesn't link, doesn't exist
```

**Why it works**: Runtime flags are a promise ("we won't call this"). Build-time
elimination is a guarantee ("this code doesn't exist"). No misconfiguration or
environment variable can activate absent code.

**Anti-pattern**: `if (process.env.ENABLE_INTERNAL === 'true')` at runtime. The code is
in the binary. A motivated user can find it. A misconfigured deploy can enable it.

**Evidence**: Claude Code uses build-time resolution for internal/external builds.
Bootstrap phases (Chrome MCP, daemon worker, environment runner) are included or excluded
at compile time. The external package is a strict subset.

---

### 6. Dependency Injection via Context Objects

**Problem**: Tool execution needs permissions, file system, session state, hooks, usage
tracking, MCP clients, sandbox config. Individual arguments = 15+ params. Global service
locator = hidden coupling.

**Pattern**: Bundle dependencies into a typed context object. Thread it through execution.
For subagents, derive a child context (shared read-only, isolated mutable). For tests,
inject mocks.

**Implementation**:
```rust
pub struct ConversationRuntime<C, T> {
    session: Session, api_client: C, tool_executor: T,
    permission_policy: PermissionPolicy, system_prompt: Vec<String>,
    usage_tracker: UsageTracker, hook_runner: HookRunner,
    auto_compaction_input_tokens_threshold: u32,
}

impl<C: ApiClient, T: ToolExecutor> ConversationRuntime<C, T> {
    pub fn run_turn(&mut self, input: &str, prompter: Option<&mut dyn PermissionPrompter>)
        -> Result<TurnSummary, RuntimeError>;
}

// Tests inject mocks -- compiler enforces interface parity
let runtime = ConversationRuntime::new(
    Session::new(), MockApiClient::new(), MockToolExecutor::always_ok("done"),
    PermissionPolicy::new(PermissionMode::DangerFullAccess), system_prompt,
);
```
Sync subagents get the full parent context. Async subagents get a derived context with
no-op UI callbacks (can't render to parent terminal) but shared permission state.

**Why it works**: Every dependency is visible in the struct definition. Generic type
parameters enforce that mocks match production interfaces. Adding a dependency is a
visible API change, not a hidden import.

**Anti-pattern**: `ServiceLocator.get(PermissionService)` resolved at runtime by type
key. Tests pass because setup configured the locator; production fails because a
registration was missed.

**Evidence**: Claude Code's `ConversationRuntime<C, T>` is parameterized on `ApiClient`
and `ToolExecutor` traits. Permission policy, hook runner, and usage tracker are struct
fields -- explicit, typed, swappable.

---

### 7. Module-Level Singletons with Explicit Invalidation

**Problem**: Expensive objects (tool registries, config parsers, snapshot loaders) should
be created once, but "create once" without "invalidate when needed" causes stale state
across tests and config reloads.

**Pattern**: Memoized factory functions with explicit invalidation. Tests call
`.cache_clear()` in teardown. Config reloads invalidate before re-init.

**Implementation**:
```python
from functools import lru_cache

@lru_cache(maxsize=1)
def load_tool_snapshot() -> tuple[ToolDef, ...]:
    raw = json.loads(SNAPSHOT_PATH.read_text())
    return tuple(ToolDef(name=e["name"], hint=e["source_hint"]) for e in raw)

TOOLS = load_tool_snapshot()  # Module-level: evaluated once on first import

def reload_tools():  # Explicit invalidation
    global TOOLS
    load_tool_snapshot.cache_clear()
    TOOLS = load_tool_snapshot()
```
```rust
// Rust: OnceLock for production, thread_local RefCell for test-scoped overrides
static REGISTRY: OnceLock<Vec<ToolSpec>> = OnceLock::new();
pub fn tools() -> &'static [ToolSpec] { REGISTRY.get_or_init(|| load_from_disk()) }
```

**Why it works**: Avoids prop-drilling for truly global, rarely-changing data. The
`lru_cache(maxsize=1)` + `.cache_clear()` pattern is stdlib, well-known, and sufficient.

**Anti-pattern**: Singleton with no invalidation. Tests pass solo, fail together because
test A's mutations leak into test B. Or: re-reading config on every call "to be safe,"
turning 1ms into 50ms x 10,000 times per session.

**Evidence**: Claude Code's tool snapshot, command registry, and config parser all use
memoized singletons. Config loader merges three scoped sources (user/project/local) once
and caches the result.
