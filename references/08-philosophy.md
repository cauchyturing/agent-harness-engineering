# Engineering Philosophy

---

### 1. Hide Latency, Don't Reduce It

**Essence**: Start I/O before you need the result; let computation fill the wait.

**In practice**:
- Module-level prefetches: kick off config reads, API health checks, and token counts at import time so they're resolved before the first user interaction.
- Preconnect to LLM providers during the setup phase — the TLS handshake is done before the first prompt is assembled.
- Deferred prefetches after first render: once the user sees the initial UI, start warming tool schemas, MCP server connections, and git state in background tasks.
- Pipeline file reads: when you know you'll need files A, B, C, read all three concurrently rather than sequentially.
- Speculatively prepare the next likely tool call while streaming the current response.

**Diagnostic question**: "Is there I/O happening right now that nothing is waiting for yet?" If yes, you're doing it right. If every I/O call blocks something, you're leaving latency on the table.

**Violation smell**: Users see spinners between operations that should feel instant. Sequential `await` chains where `Promise.all` (or `asyncio.gather`) would work. Setup functions that do everything in order.

**Realized in**: 01 §8 (Streaming Tool Execution — overlap tool exec with stream), 02 (Stale-while-revalidate for cached resources).

---

### 2. Fail-Fast for Safety, Fail-Open for UX

**Essence**: The response to failure depends on whether the failure is dangerous or merely inconvenient.

**In practice**:
- Security boundary violations (permission denied, sandbox escape, invalid git ref) terminate immediately with `exit(1)`. No fallback, no retry, no degraded mode.
- UX-facing failures (tool timeout, MCP server unreachable, markdown render error) continue with graceful degradation — show what you have, note what's missing.
- Startup validation is fail-fast: if config is corrupt, crash before the user types anything. Don't let them build a session on a broken foundation.
- Runtime tool failures are fail-open: surface the error to the LLM as a tool result so it can adapt, rather than crashing the entire loop.
- Network errors during streaming: flush what you have to the UI, mark the response as incomplete, offer retry.

**Diagnostic question**: "If this fails, is it dangerous or merely inconvenient?" Dangerous = fail-fast. Inconvenient = fail-open.

**Violation smell**: Security errors that get caught and retried. UX failures that crash the process. A single failure mode strategy applied uniformly across both categories.

**Realized in**: 05 §1 (Six Permission Modes — deny = fail-fast, degrade = fail-open), 01 §4 (Autocompact circuit breaker).

---

### 3. Treat Prompt Cache as Sacred

**Essence**: A cache bust at fleet scale is a cost multiplication event; every design decision must preserve cache stability.

**In practice**:
- Tool pools sorted deterministically (by name, not insertion order) so the system prompt is identical across sessions with the same tool set.
- Header latching: once a beta header is set for a session, don't change it mid-conversation even if a newer version becomes available.
- Content-hash paths for dynamic content: embed a hash of the content in the cache key, not a timestamp.
- Dynamic boundary sentinels: mark the exact point where the cached prefix ends and per-request content begins. Everything above the sentinel is frozen.
- Never inject per-request metadata (session IDs, timestamps) into the cacheable prefix region of the prompt.

**Diagnostic question**: "If I run this same request twice, will the LLM provider see identical content in the prefix?" If no, you're busting cache.

**Violation smell**: Cost spikes after "minor" prompt changes. Tool ordering that varies by registration order. Timestamps or session IDs appearing in system prompts. Prompt templates that concatenate dynamic content before static content.

**Realized in**: 03 (Tool Pool Sorted for Cache Stability, backfillObservableInput), 02 (Cache Boundary Design, Beta Header Latching), 04 (Fork Cache Sharing).

---

### 4. Just Enough Complexity

**Essence**: The right amount of complexity is what the task requires — no speculative abstractions.

**In practice**:
- A 34-line reactive store is better than importing a state management framework when you have 3 pieces of state.
- Pure-function transformations over class hierarchies when there's no shared mutable state to manage.
- Hash-deterministic buddy allocation over a full memory manager when you only need to assign fixed-size slots.
- One-file implementations that grow into modules only when there's a concrete reason (test isolation, reuse boundary, separate deployment).
- Feature flags as simple boolean checks, not a feature flag framework, until you have 20+ flags.

**Diagnostic question**: "Can I explain this component's design in one sentence?" If you need two sentences, it might be too complex. If you can't fill one sentence, it might be too simple.

**Violation smell**: Abstractions with one implementation. Interfaces defined before the second consumer exists. Config files for things that change once a year. "But what if we need to..." reasoning about hypothetical future requirements.

**Realized in**: 00 §3 (Two-Layer State — 34-line store > Redux), 00 §5 (Feature Flags via Dead-Code Elimination).

---

### 5. The Tool Interface Is The Extension Point

**Essence**: Don't create separate extension mechanisms; make the primary abstraction extensible.

**In practice**:
- MCP tools instantiated as real `Tool` objects — same type, same lifecycle, same permissions pipeline as built-in tools.
- External tool providers go through the same validation, result truncation, and cost tracking as first-party tools.
- Plugin tools registered in the same registry, discovered by the same mechanism, presented to the LLM in the same format.
- No "plugin API" separate from the "tool API." If you can write a tool, you can write a plugin.
- User-authored skills produce tool definitions through the same codepath as system skills.

**Diagnostic question**: "Does an external contributor need to learn a different abstraction than the one internal code uses?" If yes, you've created an unnecessary seam.

**Violation smell**: Two different ways to register capabilities. A "plugin SDK" that wraps the internal API. External tools that skip validation steps. Integration tests that test a different path than the one plugins actually use.

**Realized in**: 03 (MCP Tools as First-Class Citizens), 06 (Plugin System Architecture — same tool/hook/permission pipeline).

---

### 6. Persist Before the Crash Boundary

**Essence**: If a process can die at point X, state must be on disk before X.

**In practice**:
- User messages written to the conversation transcript before the API call is made. If the API call crashes, the user's input isn't lost.
- Transcript persisted before compaction. If compaction fails or the process dies, the full conversation history is recoverable.
- Bridge pointer (a small file referencing the last known good state) written before any destructive state transition, enabling recovery to the pre-transition state.
- Tool execution results persisted before being fed back to the LLM. A crash after tool execution but before the next turn doesn't lose the tool's work.
- Pending file edits staged to a temp location before being applied to the target, so a crash mid-write doesn't corrupt the original.

**Diagnostic question**: "If the process dies right after this line, what state is lost?" If the answer is anything other than "the current in-flight operation," you need more persistence.

**Violation smell**: "I lost my conversation" bugs. State that exists only in memory for multiple turns. Recovery that requires replaying expensive operations. Crash-then-restart producing a different state than crash-never-happened.

**Realized in**: 01 §7 (Persist-Before-API-Call — two-mode write queue), 01 §2 (Per-Conversation Engine — serialize/resume).

---

### 7. AsyncGenerator as Lingua Franca

**Essence**: One composition primitive for the entire system — streaming, backpressure, cancellation, and type safety in a single construct.

**In practice**:
- The agentic loop itself is an async generator: `yield` tool calls, `yield` text chunks, `yield` permission requests. The consumer decides how to render.
- Tool execution returns async generators so results can stream incrementally — large file reads, search results, API responses all flow through the same type.
- Backpressure is automatic: if the consumer is slow (e.g., the UI is rendering), the producer pauses at the next `yield`. No explicit buffer management.
- Cancellation propagates via generator `.return()` — closing the consumer closes the producer, which closes the tool, which closes the API call. One mechanism.
- Type-safe: `AsyncGenerator<ToolCall | TextChunk | PermissionRequest, UserResponse>` — the send type carries user decisions back into the loop.

**Diagnostic question**: "How many different async patterns does this system use?" If more than one (generators), you're paying complexity tax for no compositional benefit.

**Violation smell**: Callbacks in one subsystem, promises in another, event emitters in a third. Manual buffer management. Cancellation logic that differs per component. "How do I cancel this?" having different answers depending on what "this" is.

**Realized in**: 00 §4 (AsyncGenerator as Universal Composition Primitive), 01 §1 (While-True AsyncGenerator Loop), 03 §8 (Streaming Tool Execution).

---

### 8. Security Is Not a Layer, It's Pervasive

**Essence**: Security is a property of every boundary, not a module you call.

**In practice**:
- Symlink chain traversal for file permissions: resolve the full chain before granting access. A symlink from an allowed directory to `/etc/shadow` is still `/etc/shadow`.
- UNC path blocking on Windows: reject paths that could escape to network shares regardless of what the tool requested.
- Git ref validation: before any git operation, verify the ref is well-formed and exists. Don't pass user-supplied strings directly to git commands.
- Trust gates on hooks: user-authored hooks run in a restricted context. They cannot escalate permissions, modify the permission model, or access other hooks' state.
- Sandbox field stripping: when spawning subprocesses, remove environment variables and capabilities that the subprocess shouldn't inherit. Don't rely on the subprocess to ignore them.

**Diagnostic question**: "If a malicious actor controlled this input, what's the worst they could do?" Ask this at every boundary, not just the outermost one.

**Violation smell**: A "security module" that other modules are supposed to call but sometimes don't. Path operations without symlink resolution. Shell commands assembled via string concatenation. "We trust this input because it came from our own tool."

**Realized in**: 05 (entire module — pervasive security is the organizing principle), 04 (Agent Tool Filtering — structural, not instructional).

---

### 9. Module-Level Is Not Evil (When Constrained)

**Essence**: Process-lifetime singletons are fine when they're leaf nodes with explicit boundaries and invalidation.

**In practice**:
- Import graph leaves: module-level state only in modules that nothing else imports for side effects. A config reader is fine. A module that triggers network calls on import is not.
- "DO NOT ADD MORE" comments: when you create a module-level singleton, document that it's intentionally singular. Without this, the next developer adds another, and you have an implicit DI container.
- Explicit invalidation: every singleton has a `reset()` or `invalidate()` function for testing. Module-level doesn't mean untestable.
- The alternative (DI containers, service locators) adds wiring complexity without proportional benefit for state that genuinely lives for the process lifetime.
- Constrained to read-heavy, write-rare state: config, capability flags, provider clients. Not for request-scoped or conversation-scoped state.

**Diagnostic question**: "Would injecting this add clarity, or just ceremony?" If the answer is ceremony, a constrained singleton is the right call.

**Violation smell**: Module-level state that mutates frequently. Singletons that import other singletons (dependency chains). No `reset()` function. Test files that import modules in a specific order to work around initialization.

**Realized in**: 00 §2 (Bootstrap State as Import Graph Leaf), 00 §7 (Module-Level Singletons with Explicit Invalidation).

---

### 10. Snapshot Isolation for User-Controlled Code

**Essence**: User configuration is captured at startup; mid-session changes don't silently alter behavior.

**In practice**:
- Hooks captured at startup: the set of hooks that will run for this session is frozen when the session begins. Adding a new hook file mid-session doesn't activate it.
- Permission settings read once and cached: the permission mode (auto-accept, ask, deny) is determined at session start. Changing `.claude/settings.json` mid-session doesn't downgrade security.
- Explicit escape hatches for intentional updates: a `/reload` command re-reads config and shows the user what changed. The update is visible and deliberate.
- Skill definitions frozen at activation time. If a skill file is edited while the skill is running, the edits don't take effect until next invocation.
- Why: predictability. Users should be able to reason about "what will this session do" without worrying about external changes mid-flight.

**Diagnostic question**: "If someone edits a config file while I'm mid-session, does behavior change?" If yes without explicit user action, you have a snapshot isolation violation.

**Violation smell**: Bugs that only reproduce when config is edited during a session. Permission escalations via mid-session config changes. "It worked yesterday" problems caused by config drift between session start and the failing operation.

**Realized in**: 06 §3 (Startup Snapshot Isolation), 05 §3 (Immutable Permission Context).

---

### 11. Cost Is Architecture, Not Accounting

**Essence**: Token costs are a design parameter with the same weight as latency, correctness, and security.

**In practice**:
- Cost tracking at streaming time, not after completion. You know the cost as it accumulates, enabling budget enforcement before overspend.
- Cache stability as an architectural constraint: prompt structure decisions are evaluated against their cache impact. A 12x cost multiplier per cache bust times millions of sessions equals millions of dollars.
- Token budgets as design parameters: context window allocation is decided during architecture, not discovered during debugging. "How much context does this feature need?" is a design question.
- Compaction triggered by budget thresholds, not just context window limits. You compact because it's cheaper to summarize than to carry forward, even if the window isn't full.
- Fleet-scale thinking: a 1% efficiency improvement that saves 100ms per request saves years of compute per day at scale. Micro-optimizations matter when multiplied by millions.

**Diagnostic question**: "Do I know the cost of this operation before it runs, and do I have a budget for it?" If you only discover cost after the fact, cost is accounting, not architecture.

**Violation smell**: Surprise bills. "We'll optimize costs later." Context windows that fill up and trigger emergency compaction. No per-operation cost tracking. Cost dashboards that are looked at monthly instead of per-session.

**Realized in**: 02 §9 (Cost Tracking as Cross-Cutting Concern), 01 §6 (Token Budget Tracking), 01 §5 (Microcompact).

---

### 12. The Self-Authoring System

**Essence**: The system should extend itself through the same mechanisms it provides to users.

**In practice**:
- `/skillify` captures observed workflows as reusable skills — the agent watches what worked and encodes it for next time. The skill format is the same one users write manually.
- Agent definitions authored by users use the same primitives (tools, permissions, system prompts) that the system uses internally. No hidden internal-only API.
- Plugin architecture where plugins are first-class: they can define tools, register hooks, extend the UI, and participate in the permission model. Same privileges as built-in features.
- Self-referential improvement: the system can modify its own skills, update its own configuration, and evolve its own prompts — with the user's permission and visibility.
- The meta-principle: if users keep doing the same 5-step workflow, the system should be able to learn it and offer it as a one-step command. Automation of automation.

**Diagnostic question**: "Can a user extend this system to do something I didn't anticipate, using only the mechanisms I've already built?" If no, you've built a closed system pretending to be open.

**Violation smell**: Feature requests that can only be fulfilled by core developers. A plugin system that can't replicate what built-in features do. "You can customize X but not Y" where Y is architecturally identical to X. Internal tools that use a private API unavailable to extensions.

**Realized in**: 06 §12 (Self-Authoring / /skillify), 06 §11 (Plugin System Architecture), 04 §4 (Agent Definition Schema).
