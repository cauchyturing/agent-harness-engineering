# LLM Integration, Prompt Assembly, and Caching

Universal pattern catalog for connecting agent harnesses to LLM providers,
assembling system prompts, and preserving prompt cache across sessions.

---

### 1. Multi-Provider Client Factory

**Problem**: Agent must support direct Anthropic API, AWS Bedrock, GCP Vertex, and
Azure Foundry. Provider differences leak into call sites if not abstracted early.

**Pattern**: Single `createClient(config)` factory returns a provider-specific client.
Provider selection at construction time, never call time. All clients expose identical
`messages.create()` / `messages.stream()` surface. Custom `fetch` wrapper injected into
every client attaches `x-request-id` / `x-correlation-id` for distributed tracing.

**Implementation**:
```
createClient(config):
  match config.provider:
    "anthropic" -> new Anthropic({ fetch: instrumentedFetch })
    "bedrock"   -> new AnthropicBedrock({ fetch: instrumentedFetch })
    "vertex"    -> new AnthropicVertex({ fetch: instrumentedFetch })
  return client
```
`instrumentedFetch` is the single injection point for telemetry, retry-budget headers,
and auth tokens. It wraps platform `fetch`, not SDK internals.

**Why it works**: Call sites never branch on provider. New provider = one match arm.
Correlation headers enable latency debugging across agent -> API -> model boundaries.

**Anti-pattern**: Provider as runtime parameter per API call. Forces every call site
to handle provider-specific options and breaks cache key invariants.

---

### 2. Manual Retry Over SDK Retry

**Problem**: SDK retry is a black box -- no progress messages to UI during backoff,
no per-error-type decisions, no request parameter adjustment on context overflow.

**Pattern**: `maxRetries: 0` on SDK client. Dedicated `withRetry()` async generator
wraps every call. Generator `yield`s progress messages during sleep for UI display.

**Implementation**:
```
async function* withRetry(callFn, opts):
  for attempt in range(maxAttempts):
    try: return await callFn()
    catch error:
      match error.status:
        529 && opts.source == "background" -> throw       // fail fast
        401 -> await refreshOAuthToken(); continue
        overloaded | rateLimit ->
          delay = exponentialBackoff(attempt)
          yield { type: "retry", delay, attempt }
          await sleep(delay)
        contextOverflow ->
          opts.maxTokens = reduceMaxTokens(opts.maxTokens)
          yield { type: "param_adjusted", field: "max_tokens" }
  throw MaxRetriesExceeded
```

**Why it works**: Retry is policy, not transport. Generator turns retry into an
observable event stream -- agent feels responsive instead of frozen.

**Anti-pattern**: SDK retry opaquely. User sees 30s hang, 529s burn retries on
background tasks, context overflow loops forever without adjustment.

---

### 3. Streaming Event State Machine

**Problem**: Streaming events need structured handling. Naive if/else chains and
incremental JSON parsing of tool input cause fragile code and O(n^2) processing.

**Pattern**: Switch on `event.type`: `message_start` -> `content_block_start` ->
`content_block_delta` -> `content_block_stop` -> `message_delta` -> `message_stop`.
Tool input accumulated as raw strings, parsed once at `content_block_stop`.
Non-streaming fallback if 0 events received.

**Implementation**:
```
toolInputChunks = []
for event in stream:
  switch event.type:
    "content_block_delta" ->
      if text_delta  -> emit to UI
      if tool_input  -> toolInputChunks.push(event.partial_json)
    "content_block_stop"  ->
      if tool_use -> block.input = JSON.parse(toolInputChunks.join(""))
    "message_delta" -> extract stop_reason, usage
    "message_stop"  -> finalize
if eventCount == 0:
  result = await client.messages.create(params)  // fallback
```

**Why it works**: One handler per event type. Raw string accumulation avoids
re-parsing growing JSON on every delta. 10KB tool input: one 10KB parse vs ~50MB
of incremental parses.

**Anti-pattern**: `JSON.parse()` on every `content_block_delta`. For N deltas,
total parse work is O(N * avgLen) -- effectively O(n^2) on input size.

---

### 4. System Prompt Assembly Pipeline

**Problem**: System prompts assembled from many sources must maintain cache stability.
Ad-hoc concatenation busts cache on unrelated changes.

**Pattern**: 6-layer additive pipeline:
1. **Base sections** -- agent identity, behavior rules
2. **User context** -- preferences, custom instructions
3. **System context** -- environment, project state
4. **Attribution header** -- model/version ID
5. **Cache markers** -- `cache_control: { type: "ephemeral" }` on strategic blocks
6. **Dynamic injection** -- session-specific data

`SYSTEM_PROMPT_DYNAMIC_BOUNDARY` sentinel splits globally-cacheable prefix (layers
1-4) from session-specific suffix (layer 6).

**Implementation**:
```
sections = []
sections.push(...baseSections(), ...userContext(), ...systemContext())
sections.push(attributionHeader())
insertCacheMarkers(sections)          // layer 5, mutates in place
sections.push(DYNAMIC_BOUNDARY)
sections.push(...dynamicInjection())  // layer 6
```

**Why it works**: Each layer independently testable. Boundary makes cache scope
explicit in data structure. New context source = one layer insertion.

**Anti-pattern**: `${base}\n${tools}\n${context}` template interpolation. Any
variable change busts entire cache. No per-block cache control possible.

---

### 5. Prompt Cache as Sacred Invariant

**Problem**: Cache bust = provider re-processes entire system prompt. At fleet scale,
~12x normal input token cost. Subtle changes silently destroy hit rates.

**Pattern**: Every architectural decision touching prompt content must answer: "Does
this change the cache key?" Specific techniques:
- **Sorted tool pool** -- deterministic order as stable prefix; new tools append only
- **Beta header latching** -- once sent, stays for session (details in next pattern)
- **Content-hash file paths** -- temp files use content hash, not random UUID
- **Context latches** -- features affecting prompt cannot toggle mid-session

**Implementation**: Functions contributing to system prompt annotated `@cache_stable`.
CI tests diff assembled prompts between runs; unexpected changes fail the build.

**Why it works**: Cache stability is structural, not an optimization to add later.
12x multiplier means one bust in a hot path can dominate the entire API bill.

**Anti-pattern**: `Math.random()` or `uuid()` in prompt content. Shuffling tool
order. Toggling mid-conversation features that change the prefix.

---

### 6. Beta Header Latching

**Problem**: API beta features enabled via headers. Changing headers between requests
changes the server-side cache key.

**Pattern**: Once a beta header is sent, it remains active for the session. Active
set only grows, never shrinks. Cleared only on `/clear` or `/compact`.

**Implementation**:
```
class BetaHeaderLatch:
  activeBetas: Set<string>
  add(beta):     this.activeBetas.add(beta)           // one-way
  getHeaders():  Array.from(this.activeBetas).sort()   // sorted for stability
  reset():       this.activeBetas.clear()              // /clear or /compact only
```

**Why it works**: Sorted, append-only set guarantees identical header string across
all requests in a session. Cache key stable from first beta activation.

**Anti-pattern**: Computing required betas per-request. Request N has beta, N+1
doesn't, N+2 has it again -- each transition busts the cache.

---

### 7. Global vs Session Cache Scope

**Problem**: API supports global (cross-user) and session (per-conversation) cache.
Wrong scope wastes capacity or leaks user content globally.

**Pattern**: Static prefix (base instructions, sorted tools) gets `scope: 'global'`.
Dynamic suffix gets session scope. Gate: global scope only when no MCP tools present
(MCP tools are per-user, making global caching unsafe).

**Implementation**:
```
getCacheScope(sections, hasMcpTools):
  if hasMcpTools: return "session"
  for section in sections:
    if section.position < DYNAMIC_BOUNDARY:
      section.cache_control = { type: "ephemeral", scope: "global" }
    else:
      section.cache_control = { type: "ephemeral" }  // session default
```

**Why it works**: Global cache multiplies savings across entire fleet -- base prompt
processed once for all users. MCP gate prevents cross-user tool definition leakage.

**Anti-pattern**: Session scope for everything "to be safe" (leaves 90%+ savings on
table). Global scope with user-specific content (cross-user information leakage).

---

### 8. Stale-While-Revalidate Caching

**Problem**: Hot paths (system context, git status, settings) block on I/O. 50ms
blocking per turn compounds at multi-turn-per-second rates.

**Pattern**: Return cached data immediately, refresh in background. Generation-based
identity guard prevents stale refresh from overwriting a concurrent `cache.clear()`.

**Implementation**:
```
class SWRCache<T>:
  value: T | null
  generation: number = 0
  get(fetchFn):
    if this.value != null:
      gen = this.generation
      background: fetchFn().then(fresh => {
        if this.generation == gen: this.value = fresh  // guard
      })
      return this.value          // stale, non-blocking
    this.value = await fetchFn() // cold start, must block
    return this.value
  clear():
    this.generation++            // invalidate in-flight refreshes
    this.value = null
```
Applied to: system context, user context, git status, settings.

**Why it works**: Generation counter solves the race: refresh starts -> `clear()`
called -> refresh completes -> generation mismatch prevents stale overwrite.

**Anti-pattern**: TTL cache without identity guard. `clear()` -> stale refresh
completes -> stale data silently restored. Config change appears to have no effect.

---

### 9. Cost Tracking as Cross-Cutting Concern

**Problem**: Cost must be tracked even when streams are interrupted. Tracking at
request completion misses partials. Must survive session restarts.

**Pattern**: Cost accumulated at `message_delta` time during streaming (not request
completion). Partial responses counted even if stream interrupted. Per-model
breakdown. Persisted with `sessionId` matching guard.

**Implementation**:
```
// In streaming state machine
case "message_delta":
  costTracker.add({ model, ...event.usage })

// Persistence
save(sessionId):  writeFile(COST_FILE, { sessionId, costs, totalUSD })
load(sessionId):
  store = readFile(COST_FILE)
  if store.sessionId != sessionId: return  // don't load stale session
  this.perModelCosts = store.costs
```

**Why it works**: `message_delta` fires per chunk -- incremental tracking survives
interruption. SessionId guard prevents cost bleed across sessions. Per-model
breakdown enables attribution when agent switches models mid-conversation.

**Anti-pattern**: Cost tracking only on successful completion (80% streamed but
interrupted = $0 recorded). Loading costs without sessionId check (accumulation
across unrelated sessions).
