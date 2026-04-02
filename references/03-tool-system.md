# Tool System Patterns

---

### 1. Three-Tier Tool Interface

**Problem**: Flattening behavioral, security, and UX concerns into one interface
creates coupling. Authors forget security fields; defaults become attack surface.

**Pattern**: Stratify into three tiers of increasing optionality.

**Implementation**:
```
interface Tool<Input, Output, Progress = void> {
  // Tier 1 — Required behavioral contract (5 methods)
  name: string
  call(input: Input, context: ToolContext): Promise<ToolResult<Output>>
  checkPermissions(input: Input, context: PermContext): PermissionResult
  mapResult(output: Output): ToolResponseContent
  prompt: string
  render(input: Input, output: Output): ReactNode

  // Tier 2 — Security & validation (defaults fail-closed)
  validateInput?(input: Input): ValidationResult
  isConcurrencySafe: boolean      // default false
  isReadOnly: boolean             // default false
  isDestructive: boolean          // default false
  preparePermissionMatcher?(input: Input): PermissionMatcher

  // Tier 3 — UX (optional progressive enhancement)
  onProgress?(progress: Progress): void
  renderResultSummary?(output: Output): string
  groupKey?: string
}
```

**Why it works**: Tier 1 forces every tool to be callable, permissioned, and renderable.
Tier 2 defaults fail-closed so omission is safe. Tier 3 never blocks execution.

**Anti-pattern**: Optional security fields defaulting to permissive. A forgotten
`isReadOnly: true` silently allows concurrent execution of a mutating tool.

---

### 2. buildTool with satisfies

**Problem**: `as const` loses type checking; explicit annotations lose literal inference.
Tool definitions need both.

**Pattern**: Factory function + TypeScript `satisfies`.

**Implementation**:
```
function buildTool<S extends ZodSchema, O>(def: ToolDef<S, O>): Tool<z.infer<S>, O> {
  return { isConcurrencySafe: false, isReadOnly: false, isDestructive: false, ...def }
}

export const ReadTool = buildTool({
  name: "Read",
  schema: ReadInputSchema,
  isConcurrencySafe: true, isReadOnly: true,
  call: async (input, ctx) => { /* ... */ },
} satisfies ToolDef<typeof ReadInputSchema, ReadOutput>)
```

**Why it works**: `satisfies` checks types at compile time while preserving literal types.
Factory merges fail-closed defaults. Named singletons are importable and testable.

**Anti-pattern**: Anonymous tool objects in a registry array. No singleton identity means
no direct import, no individual tests, and name typos silently create duplicates.

---

### 3. Seven-Step Tool Lifecycle

**Problem**: Ad-hoc ordering of validation, permissions, hooks, and result processing
creates inconsistent behavior and security gaps.

**Pattern**: Fixed seven-step pipeline. Each step can short-circuit with a structured error.

**Implementation**:
```
1. Registration       Tool added to pool, schema extracted, deferred flag set
2. Schema validation  Zod parse -> typed Input             [short-circuit: parse error]
3. validateInput()    Business-logic checks beyond schema   [short-circuit: validation error]
4. backfillObservable Shallow-clone input + derived fields for hooks/permissions
5. Pre-tool hooks     onToolStart with observable input     [short-circuit: hook abort]
6. Permission check   allow | deny | ask-user              [short-circuit: deny]
7. call() -> mapResult() -> post-tool hooks
```

**Why it works**: Fixed ordering prevents security bypass. The model always gets a
parseable result even on failure. Short-circuits return structured errors, keeping the
agent loop in control instead of unwinding exceptions.

**Anti-pattern**: Permission checks inside `call()`. Couples authorization to
implementation, prevents checking permissions without executing, and means different
tools enforce at different pipeline stages.

---

### 4. Concurrent Read / Serial Write Batching

**Problem**: Serial execution wastes time on read-heavy turns. Parallel execution
risks data races on writes.

**Pattern**: Partition tool calls into parallel-read batches broken by serial-write
boundaries. Cap at MAX_TOOL_USE_CONCURRENCY=10.

**Implementation**:
```
function partitionToolCalls(calls: ToolCall[]): Batch[] {
  const batches: Batch[] = []
  let readBatch: ToolCall[] = []
  for (const call of calls) {
    if (findTool(call.name).isConcurrencySafe) {
      readBatch.push(call)
    } else {
      if (readBatch.length) { batches.push({ mode: 'parallel', calls: readBatch }); readBatch = [] }
      batches.push({ mode: 'serial', calls: [call] })
    }
  }
  if (readBatch.length) batches.push({ mode: 'parallel', calls: readBatch })
  return batches
}
// Context mutations during parallel execution are queued, applied after batch completes.
```

**Why it works**: Read tools (Grep, Glob, Read) are idempotent and benefit most from
parallelism. The first write breaks the batch, ensuring reads complete before mutation.
Queued context mutations prevent mid-batch state corruption.

**Anti-pattern**: Relying on model-declared parallelism intent. Models reason poorly
about concurrency. The harness enforces safety from tool-declared properties.

---

### 5. Tool Result Budget and Persisted Output

**Problem**: Tools can return megabytes. Full injection wastes tokens and may exceed
context limits.

**Pattern**: Per-tool `maxResultSizeChars`. Oversized results persisted to disk; model
receives a `<persisted-output>` envelope with preview.

**Implementation**:
```
function processResult(tool: Tool, result: string): ModelContent {
  if (result.length <= tool.maxResultSizeChars) return { type: 'text', text: result }
  const path = writePersistedOutput(result)
  const preview = result.slice(0, PREVIEW_CHARS)
  return { type: 'text',
    text: `<persisted-output path="${path}">\n${preview}\n...(${result.length} chars)\n</persisted-output>` }
}
// FileReadTool.maxResultSizeChars = Infinity — prevents infinite persist-read-persist loop.
```

**Why it works**: Budget is per-tool because result-size distributions vary. The envelope
tells the model where full data lives. FileRead's infinity exception breaks the recursion
that would occur if reading a persisted file triggered another persist.

**Anti-pattern**: Global truncation. A 30K limit works for Bash but destroys a 31K source
file. Per-tool budgets let each tool make the right tradeoff.

---

### 6. Deferred Tool Loading / ToolSearch

**Problem**: 50+ tool schemas consume thousands of prompt tokens the model may never use.

**Pattern**: Tools with `shouldDefer=true` sent name-only. Model calls `ToolSearch(query)`
to retrieve full schemas on demand. `alwaysLoad=true` bypasses deferral.

**Implementation**:
```
function buildToolList(tools: Tool[]): PromptTools {
  const immediate = tools.filter(t => !t.shouldDefer || t.alwaysLoad)
  const deferred  = tools.filter(t => t.shouldDefer && !t.alwaysLoad)
  return {
    fullSchemas: immediate,
    deferredNames: deferred.map(t => ({ name: t.name, defer_loading: true }))
  }
}
// ToolSearch supports keyword search and "select:Name1,Name2" exact match.
```

**Why it works**: Most turns use 3-5 tools. Deferral saves thousands of tokens per turn.
The model pulls schemas when it recognizes need from context. `alwaysLoad` ensures
critical meta-tools are never hidden.

**Anti-pattern**: Deferring by usage frequency alone. A rarely-used but critical tool
(e.g., WebSearch) needs `alwaysLoad` or low defer threshold. Frequency != importance.

---

### 7. MCP Tools as First-Class Citizens

**Problem**: Dispatching MCP tools through a generic layer creates a two-class system
that skips validation, permissions, and rendering.

**Pattern**: Instantiate each MCP tool as a real `Tool` object at connect time.

**Implementation**:
```
function mcpToolToNative(mcpDef: MCPToolDef, server: MCPServer): Tool {
  return buildTool({
    name: `mcp__${server.name}__${mcpDef.name}`,
    schema: mcpDef.inputSchema,
    isConcurrencySafe: false, isReadOnly: false,  // fail-closed
    call: async (input, ctx) => server.callTool(mcpDef.name, input),
    checkPermissions: () => 'passthrough',  // unified rule system handles it
    prompt: mcpDef.description ?? '',
    render: defaultMCPRender, mapResult: defaultMCPMapResult,
  })
}
```

**Why it works**: `'passthrough'` defers to the unified permission system -- same rules,
same user prompts, same audit trail for MCP and built-in tools. The `mcp__server__tool`
naming convention provides namespace isolation without a separate dispatch layer.

**Anti-pattern**: Generic `callMCPTool` that takes server/tool as strings. Bypasses
schema validation, skips permissions, and makes MCP tools invisible to rendering.

**See also**: 08 §5 (The Tool Interface Is The Extension Point), 05 (Permission rule cascade applies equally to MCP tools).

---

### 8. Tool Pool Sorted for Cache Stability

**Problem**: LLM providers cache prompt prefixes. MCP tool churn between turns busts the
cache key, forcing full prompt reprocessing.

**Pattern**: Built-in tools sorted by name as contiguous prefix. MCP tools appended after.
`uniqBy` with insertion order so built-ins win on name conflict.

**Implementation**:
```
function assembleToolPool(builtins: Tool[], mcpTools: Tool[]): Tool[] {
  const sorted = [...builtins].sort((a, b) => a.name.localeCompare(b.name))
  return uniqBy([...sorted, ...mcpTools], t => t.name)
}
// Result: [Bash, Edit, Glob, Grep, Read, Write, ..., mcp__figma__get_design, ...]
// Built-in prefix identical across turns. MCP churn only invalidates suffix.
```

**Why it works**: Provider caches match the longest contiguous prefix. Stable built-in
prefix maximizes cache hits. MCP appended after means connect/disconnect only invalidates
the suffix. `uniqBy` insertion order prevents MCP tools from shadowing built-ins.

**Anti-pattern**: Interleaving built-in and MCP tools alphabetically. One MCP tool named
"Abc" sorts before "Bash", busting cache on every connect/disconnect.

**See also**: 08 §3 (Treat Prompt Cache as Sacred), 02 (Cache Boundary Design).

---

### 9. Alias System for Backwards Compatibility

**Problem**: Renamed tools (KillShell -> TaskStop) break existing conversation transcripts
and cached few-shot examples that reference old names.

**Pattern**: `aliases?: string[]` on Tool. Lookup checks primary name (O(1) Map), then
aliases as fallback (linear scan, rare).

**Implementation**:
```
function findToolByName(name: string, pool: Tool[]): Tool | undefined {
  const direct = toolMap.get(name)
  if (direct) return direct
  return pool.find(t => t.aliases?.includes(name))  // fallback only
}

export const TaskStopTool = buildTool({
  name: "TaskStop", aliases: ["KillShell", "TaskKill"], /* ... */
})
```

**Why it works**: Old names resolve silently. Aliases are fallback-only -- never promoted
to primary -- so a stale alias cannot match when a new tool claims that name.

**Anti-pattern**: Wrapper tools under old names that delegate to new tools. Doubles pool
size, confuses the model with duplicates, and creates two-place maintenance burden.

---

### 10. backfillObservableInput Pattern

**Problem**: Hooks and permissions need derived fields (resolved paths, expanded globs)
to make decisions. Mutating original input changes API-bound bytes, busting prompt cache.

**Pattern**: Shallow-clone input, add derived fields to clone. Clone goes to hooks and
permissions. Original goes to `call()` and the API.

**Implementation**:
```
function executeToolWithBackfill(tool: Tool, rawInput: Input, ctx: Context) {
  const input = tool.schema.parse(rawInput)
  tool.validateInput?.(input)

  const observable = { ...input }                        // cheap shallow clone
  tool.backfillObservableInput?.(observable, ctx)        // e.g., resolve ~/foo -> /home/user/foo

  runPreHooks(tool, observable, ctx)                     // hooks see enriched clone
  const perm = tool.checkPermissions(observable, ctx)    // permissions see enriched clone
  if (perm === 'deny') return denyResult(tool)

  return await tool.call(input, ctx)                     // API sees ORIGINAL bytes
}
```

**Why it works**: API payload is byte-identical to model output, preserving prompt cache
key. Hooks get useful derived data. Cost is one object spread per invocation -- negligible
compared to the cache miss that in-place mutation would cause.

**Anti-pattern**: In-place mutation of input before API serialization. Changes bytes,
invalidates cache. The cache miss costs orders of magnitude more than a shallow clone.

**See also**: 08 §3 (Treat Prompt Cache as Sacred), 06 (Hook-Permission Decision Bridge).
