# Agentic Loop and Context Management Patterns

---

### 1. While-True AsyncGenerator Loop

**Problem**: An agent must alternate LLM calls and tool execution indefinitely. The caller needs control over cancellation, backpressure, and streaming. Recursive/callback designs couple control flow to the framework.

**Pattern**: Model the agentic loop as `async function*`. Each `yield` returns a streaming event. The caller drives via `for await...of` and can `break`/`return()` at any point. State is replaced (not mutated) at each continue point for debuggability.

**Implementation**:
```
async function* agentLoop(initialState: AgentState): AsyncGenerator<Event> {
  let state = initialState
  while (true) {
    state = await prepareContext(state)               // Pattern 3
    const stream = api.streamMessage(state.messages)
    let response: AssistantMessage
    for await (const chunk of stream) {
      yield { type: "stream_chunk", chunk }
      response = accumulate(response, chunk)
    }
    state = { ...state, messages: [...state.messages, response] }

    if (response.toolCalls.length === 0) { yield { type: "done", state }; return }
    const toolResults = await executeTools(response.toolCalls)
    state = { ...state, messages: [...state.messages, ...toolResults] }

    const decision = checkContinuation(state)         // Pattern 6
    if (decision === "stop") { yield { type: "stopped", state }; return }
    yield { type: "turn_complete", state }
  }
}
```

**Why it works**: AsyncGenerators give pull-based control. Backpressure is automatic (loop blocks at `yield`). Cancellation is `.return()`. Immutable state replacement means any iteration is serializable for debugging or session resume.

**Anti-pattern**: Recursive `processMessage()` calls (stack growth, no cancellation). Event emitters (inverted control, subscription lifecycle management).

**See also**: 00 §4 (AsyncGenerator as Universal Composition Primitive), 08 §7 (AsyncGenerator as Lingua Franca).

---

### 2. Per-Conversation Engine Class

**Problem**: Concurrent conversations need isolated message history, file state, and usage tracking. Global singletons make testing and session resume painful.

**Pattern**: One `QueryEngine` per conversation owns: mutable messages array, file state cache, cumulative usage. `submitMessage()` is an AsyncGenerator scoped to one user turn. The engine is the lifecycle unit -- create, run turns, persist, resume, destroy.

**Implementation**:
```
class QueryEngine {
  conversationId: string
  messages: Message[] = []
  fileCache: Map<string, FileState> = new Map()
  usage = { inputTokens: 0, outputTokens: 0 }

  async *submitMessage(userMsg: string): AsyncGenerator<Event> {
    this.messages.push({ role: "user", content: userMsg })
    for await (const event of agentLoop({
      messages: this.messages, fileCache: this.fileCache, config: this.config,
    })) {
      if (event.type === "turn_complete" || event.type === "done") {
        this.messages = event.state.messages
        this.usage.inputTokens += event.state.turnUsage.input
        this.usage.outputTokens += event.state.turnUsage.output
      }
      yield event
    }
  }

  serialize(): PersistedSession { /* messages + fileCache + usage */ }
  static resume(data: PersistedSession): QueryEngine { /* reconstruct */ }
}
```

**Why it works**: Tests instantiate engines in isolation. Usage accounting is per-conversation. `serialize()`/`resume()` gives crash recovery for free. Each `submitMessage()` is a clean generator lifecycle.

**Anti-pattern**: Singleton agent manager routing messages via IDs. Centralizes state, complicates testing, blocks per-session serialization.

---

### 3. Context Management Pipeline

**Problem**: Conversation history exceeds the context window. Multiple strategies (truncation, summarization, caching) interact -- wrong ordering wastes tokens or destroys useful context.

**Pattern**: Ordered pipeline of stages before each API call. Each stage: `(messages, budget) -> (messages, budget, signal)`. Signal is `continue` or `sufficient` (short-circuit). Cheap stages first, expensive (summarization) last.

**Implementation**:
```
const pipeline: ContextStage[] = [
  toolResultBudget,    // Cap individual tool results to N tokens
  historySnip,         // Remove rounds beyond sliding window
  microcompact,        // Replace old tool results with [cleared] — Pattern 5
  contextCollapse,     // Merge consecutive same-role messages
  autocompact,         // Fork summarization agent — Pattern 4 (expensive)
]

async function prepareContext(state: AgentState): AgentState {
  let messages = state.messages, budget = state.contextBudget
  for (const stage of pipeline) {
    const result = await stage.process(messages, budget)
    messages = result.messages; budget = result.remainingBudget
    if (result.signal === "sufficient") break
  }
  return { ...state, messages }
}
```

**Why it works**: Each stage is a pure function, testable in isolation. Composable -- add/remove without touching others. Short-circuit means autocompact fires only when cheaper stages fail.

**Anti-pattern**: Monolithic `manageContext()` with nested conditionals. Untestable, unextensible, implicit strategy interactions.

---

### 4. Autocompact via Forked Agent

**Problem**: Context exceeds the window. Summarization must preserve critical state (file edits, decisions). Summarizing in-band wastes the context budget you are trying to free.

**Pattern**: Fork a short-lived agent to produce a 9-section structured summary. If summarization triggers prompt-too-long (PTL), retry loop drops oldest 20% of rounds. Circuit-break after 3 PTL failures -- fall back to hard truncation.

**Implementation**:
```
async function autocompact(messages: Message[], budget: Budget): StageResult {
  if (estimateTokens(messages) < budget.compactThreshold)
    return { messages, remainingBudget: budget, signal: "continue" }

  let attempt = 0, toSummarize = messages
  while (attempt < 3) {
    try {
      const summary = await forkSummaryAgent(toSummarize, SUMMARY_TEMPLATE)
      return {
        messages: [
          messages[0],  // system prompt preserved
          { role: "user", content: `<context_summary>\n${summary}\n</context_summary>` },
          { role: "assistant", content: "Understood. Continuing from the summary." },
          ...messages.slice(-RECENT_ROUNDS * 2),  // keep recent rounds
        ],
        remainingBudget: budget, signal: "sufficient",
      }
    } catch (e) {
      if (e.code !== "prompt_too_long") throw e
      const drop = Math.ceil(toSummarize.length * 0.2)
      toSummarize = [toSummarize[0], ...toSummarize.slice(drop + 1)]
      attempt++
    }
  }
  return hardTruncate(messages, budget)  // circuit breaker
}

const SUMMARY_TEMPLATE = `Summarize into exactly these sections:
1. TASK         2. PROGRESS       3. CURRENT_STATE
4. KEY_DECISIONS  5. OPEN_QUESTIONS  6. FILE_STATE
7. ERRORS       8. PRESERVED_RESULTS  9. NEXT_STEPS`
```

**Why it works**: Forked agent uses its own context -- no competition with main budget. Structured template prevents silent information loss. PTL retry with progressive dropping guarantees convergence. Circuit breaker prevents infinite loops.

**Anti-pattern**: In-band summarization ("summarize the above" in same conversation -- doubles context at worst time). Unstructured summaries that consistently lose file state and error history.

---

### 5. Microcompact (Inline Truncation)

**Problem**: Tool results (file reads, command outputs) are the biggest token consumers. Old results are rarely re-referenced but persist in history. Full autocompact is expensive and loses nuance.

**Pattern**: Replace old tool result content with `[cleared: <tool_name>]` placeholder. Time-based decay: different retention thresholds per tool type. Optional "cached microcompact" sends original content with `cache_control: ephemeral` to preserve server-side prompt cache while logically clearing.

**Implementation**:
```
const RETENTION = { Read: 5, Bash: 3, Grep: 3, Write: 8, default: 4 }  // turns

function microcompact(messages: Message[], budget: Budget): StageResult {
  const currentTurn = countTurns(messages)
  const cleared = messages.map(msg => {
    if (msg.role !== "tool_result") return msg
    const age = currentTurn - turnIndexOf(msg)
    if (age > (RETENTION[msg.toolName] ?? RETENTION.default)) {
      return { ...msg, content: `[cleared: ${msg.toolName}]` }
      // Cached variant: keep content + cache_control:"ephemeral" for cache hits
    }
    return msg
  })
  return { messages: cleared, remainingBudget: budget, signal: "continue" }
}
```

**Why it works**: Tool results follow power-law access -- recent results are active, old ones are dead weight. Per-type thresholds reflect actual re-reference rates (file contents >> command output). Placeholder preserves conversation structure (model knows a tool was called) without token cost.

**Anti-pattern**: Uniform age threshold for all tool types. Clears high-value `Read` results too early while keeping low-value `Bash` output too long.

---

### 6. Token Budget Tracking

**Problem**: The loop can run indefinitely. The API has hard limits (context window, max output tokens), but the client needs soft limits for cost control. Compaction resets API-side budget but must not reset client-side cost tracking.

**Pattern**: Two independent budgets. (1) **Client-side soft cap**: accumulates output tokens across all iterations. Actions: `continue` (inject resume meta-message), `stop_diminishing` (approaching cap + stalling detected), `completed` (model done). (2) **API-side task budget**: `remaining` decremented per response, reset after compaction.

**Implementation**:
```
function checkContinuation(state: AgentState): "continue" | "stop_diminishing" | "completed" {
  const { clientBudget, lastResponse } = state
  // Model signals completion
  if (lastResponse.stopReason === "end_turn" && !lastResponse.toolCalls.length)
    return "completed"
  // Hard ceiling
  if (clientBudget.accumulatedOutput >= clientBudget.softCapTokens)
    return "stop_diminishing"
  // Diminishing returns: recent turns producing minimal new content
  const recent = state.turnOutputs.slice(-clientBudget.diminishingWindow)
  if (sum(recent) / recent.length < DIMINISHING_THRESHOLD)
    return "stop_diminishing"
  return "continue"
}

// On continue: inject meta-message so model knows it was auto-continued
function injectResumeMeta(messages: Message[]): Message[] {
  return [...messages, {
    role: "user",
    content: "[system: auto-continue. Resume where you left off.]",
  }]
}
```

**Why it works**: Decoupled budgets mean compaction does not reset cost tracking. Diminishing-returns detector catches loops where the model repeats itself. Resume meta-message prevents the model from restarting after auto-continue.

**Anti-pattern**: Single counter that resets on compaction (runaway cost). API-only max_tokens without client-side tracking (no UX cost control).

---

### 7. Persist-Before-API-Call

**Problem**: Process can crash at any point. Without persistence, the entire conversation is lost. Users expect to resume.

**Pattern**: Write messages to disk *before* the API call that consumes them. Two-mode write queue: **awaited** for user messages and compaction (must be durable), **fire-and-forget** for streaming chunks (latency-sensitive, loss tolerable). On startup, replay transcript to reconstruct state.

**Implementation**:
```
class TranscriptWriter {
  private queue: WriteOp[] = []
  private flushing: Promise<void> | null = null

  async writeAwaited(entry: TranscriptEntry): Promise<void> {
    await this.appendToDisk(entry)
  }
  writeBestEffort(entry: TranscriptEntry): void {
    this.queue.push(entry)
    if (!this.flushing) this.flushing = this.flushQueue().finally(() => this.flushing = null)
  }
}

// Usage in the agentic loop:
await transcript.writeAwaited({ type: "pre_api_snapshot", messages: state.messages })
const stream = api.streamMessage(state.messages)
for await (const chunk of stream) {
  transcript.writeBestEffort({ type: "chunk", chunk })     // fire-and-forget
  yield { type: "stream_chunk", chunk }
}
await transcript.writeAwaited({ type: "assistant", message: response })  // awaited
```

**Why it works**: Write-ahead guarantees (from databases) ensure any state consumed by an API call is already durable. Two-mode queue balances durability with streaming latency. On resume, replay transcript and optionally re-invoke the interrupted API call.

**Anti-pattern**: Persisting only after full response (crash mid-stream loses user message + tool results). Synchronous writes on every chunk (adds latency to every token).

**See also**: 08 §6 (Persist Before the Crash Boundary).

---

### 8. Streaming Tool Execution

**Problem**: Model returns multiple tool calls in one response. Waiting for the full response before starting execution wastes wall-clock time. Tools within a single message are independent.

**Pattern**: Start tool execution as soon as each `tool_use` block completes in the stream (before `message_stop`). Track as promises. After stream ends, await all and yield results. Overlaps execution with remaining stream.

**Implementation**:
```
async function* executeStreamWithTools(stream: APIStream): AsyncGenerator<Event> {
  const running: Map<string, Promise<ToolResult>> = new Map()
  let response: AssistantMessage

  for await (const event of stream) {
    if (event.type === "content_block_stop" && event.block.type === "tool_use") {
      const tool = event.block
      running.set(tool.id, executeTool(tool))           // start immediately
      yield { type: "tool_started", toolCall: tool }
    }
    yield { type: "stream_chunk", chunk: event }
    response = accumulate(response, event)
  }

  for (const [id, promise] of running) {
    const result = await promise
    yield { type: "tool_result", id, result }
  }
  yield { type: "turn_complete", response }
}
```

**Why it works**: First tool call often appears at ~30% of the stream. Starting immediately overlaps execution with the remaining 70% of streaming. For I/O-bound tools (file reads, HTTP, shell), overlap can eliminate tool latency from the critical path. Safe because tools within a single message are semantically independent.

**Anti-pattern**: Buffering entire response then executing sequentially (serializes parallel operations). Starting execution before `tool_use` block is complete (parameters may be incomplete, causing malformed calls).