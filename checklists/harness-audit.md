# Harness Audit Checklist

> Evaluate any agentic tool/harness for production readiness.
> Each item is pass/fail. Mark `[x]` for pass, `[ ]` for fail, add notes inline.

---

## Architecture (8)

- [ ] **Multiple execution modes**: supports at least CLI, SDK, and headless/CI invocation from the same codebase without mode-specific forks
- [ ] **State layers separated**: ephemeral (in-memory turn), session (conversation file), persistent (config/settings) are distinct with clear boundaries
- [ ] **Single composition primitive**: one async pattern (e.g., AsyncGenerator) used throughout; no callback/promise/event-emitter mix
- [ ] **Bootstrap isolation**: initialization sequence does not depend on user config being valid; corrupt config fails fast before session starts
- [ ] **Entry point unification**: all execution modes converge to a shared core within 1-2 function calls of the entry point
- [ ] **Feature flag strategy**: flags are simple booleans or enums; no feature flag framework unless 20+ flags exist
- [ ] **Extension model uses primary abstraction**: external extensions (plugins, MCP tools) go through the same interface as built-in features
- [ ] **Import graph discipline**: no circular imports; module-level singletons are leaf nodes only; dependency direction is enforced

## Agentic Loop (8)

- [ ] **Generator-based loop**: the core loop yields tool calls, text chunks, and permission requests as a single typed stream
- [ ] **Context management pipeline**: system prompt, conversation history, tool results, and user messages assembled in a deterministic, cacheable order
- [ ] **Autocompact strategy**: compaction triggers are budget-based (not just window-full); summary quality is validated before discarding original
- [ ] **Token budget tracking**: per-turn and per-session token usage tracked in real time during streaming, not post-hoc
- [ ] **Crash-resilient persistence**: user messages and tool results persisted to disk before the next LLM call; no state exists only in memory for multiple turns
- [ ] **Streaming tool execution**: tool results stream incrementally to the LLM/UI rather than blocking until complete
- [ ] **Compaction circuit breaker**: repeated compaction failures halt the loop rather than producing an infinite shrink-retry cycle
- [ ] **Session resume**: a crashed or interrupted session can be resumed from the last persisted state without replaying expensive operations

## Tool System (8)

- [ ] **Typed tool interface**: every tool has a schema (JSON Schema or equivalent) validated at registration time, not just at call time
- [ ] **Lifecycle pipeline**: tools pass through validation, permission check, execution, result truncation, and cost tracking in a fixed order
- [ ] **Concurrent batching**: independent tool calls within a single turn execute concurrently, not sequentially
- [ ] **Result budget**: tool output is truncated or summarized to fit a per-tool token budget before being sent to the LLM
- [ ] **Deferred loading**: tool schemas loaded lazily (on first use or explicit fetch) to keep startup fast and system prompt stable
- [ ] **MCP integration**: MCP tools instantiated as first-class Tool objects with the same lifecycle as built-in tools
- [ ] **Cache-stable ordering**: tools presented to the LLM in a deterministic order (sorted by name) regardless of registration sequence
- [ ] **Alias and migration**: renamed or deprecated tools have aliases that route to the new implementation with a deprecation notice

## Permission & Safety (8)

- [ ] **Mode-based strategy**: at least three permission modes (auto-accept, interactive ask, deny-all) selectable at session start
- [ ] **Rule cascade**: permission rules resolve in a defined priority order (CLI flags > project settings > user settings > defaults)
- [ ] **Immutable permission context**: permission settings frozen at session start; mid-session config edits don't alter behavior without explicit reload
- [ ] **Hook-permission bridge**: user-authored hooks cannot escalate permissions or modify the permission model at runtime
- [ ] **Sandbox integration**: subprocess execution strips inherited environment variables and capabilities the subprocess shouldn't have
- [ ] **Path security**: all file operations resolve symlink chains and reject path traversal (e.g., `../`, UNC paths on Windows) before granting access
- [ ] **Trust gate on external code**: MCP servers, plugins, and hooks run in a restricted context with explicit capability grants
- [ ] **Enterprise policy layer**: organizational policies can override user settings and cannot be circumvented by project-level config

## Extensibility (6)

- [ ] **Hook system with event contracts**: lifecycle hooks (pre-tool, post-tool, pre-commit, etc.) have typed event payloads and documented contracts
- [ ] **Skill/plugin architecture**: users can author reusable workflows that are discovered, loaded, and invoked through the same mechanism as system features
- [ ] **Conditional activation**: skills and plugins activate based on declared triggers (file patterns, commands, context) rather than always-on registration
- [ ] **Self-authoring mechanism**: the system can capture observed workflows and encode them as new skills or tool definitions with user approval
- [ ] **Multi-source priority**: when multiple sources (user, project, system) define the same hook or skill, resolution order is explicit and documented
- [ ] **Namespace collision prevention**: plugin-provided tools and hooks are namespaced to prevent collisions with built-in or other plugin names

## LLM Integration (8)

- [ ] **Multi-provider client**: supports at least 2 LLM providers behind a unified interface; provider switch doesn't require call-site changes
- [ ] **Manual retry with backoff**: retries are explicit (not hidden in a library), with exponential backoff, jitter, and a hard retry limit
- [ ] **Streaming state machine**: response streaming has explicit states (receiving, tool_use, text, done, error) with defined transitions
- [ ] **System prompt pipeline**: system prompt assembled from modular sections (identity, tools, rules, context) in a deterministic, testable order
- [ ] **Cache boundary design**: a clear sentinel separates the cacheable prefix from per-request dynamic content; no dynamic data leaks into the prefix
- [ ] **Beta header management**: provider-specific beta headers are latched at session start and not changed mid-session to preserve cache
- [ ] **Cost tracking at stream time**: token costs calculated during streaming (not after completion) enabling budget enforcement before overspend
- [ ] **Stale-while-revalidate**: cached resources (tool schemas, MCP capabilities) served from cache immediately while a background refresh runs

## UI/UX (6)

- [ ] **Incremental rendering**: output renders token-by-token or chunk-by-chunk; the user never waits for a complete response before seeing anything
- [ ] **Virtual scroll or pagination**: conversation history with 1000+ messages doesn't degrade scroll/render performance
- [ ] **Streaming markdown**: markdown formatting applied incrementally during streaming without layout thrash or reflow flicker
- [ ] **Permission UI**: permission prompts are clearly distinguishable from content, show exactly what will happen, and support keyboard-driven accept/deny
- [ ] **Keybinding system**: core actions (submit, cancel, accept, scroll) have configurable keybindings with chord support
- [ ] **Responsive during long operations**: UI remains interactive (can cancel, scroll, switch context) while tools or LLM calls are in flight

## Infrastructure (6)

- [ ] **FS abstraction**: file operations go through a thin abstraction layer enabling testing with in-memory FS and future sandboxing
- [ ] **Config management**: settings loaded from a defined hierarchy (CLI > env > project > user > defaults) with schema validation at load time
- [ ] **Git integration security**: all git operations validate refs, reject path traversal, and never pass unsanitized user input to git commands
- [ ] **Settings validation**: config files are validated against a schema at load time; invalid settings produce clear error messages, not silent misbehavior
- [ ] **Logging and telemetry**: structured logging with severity levels; telemetry is opt-in with clear data inventory; no PII in logs
- [ ] **Cleanup registry**: background tasks, temp files, and open connections registered for cleanup on exit; verified by a shutdown hook

---

**Scoring**: Count passing items per category. Minimum viable harness: 70% overall, no category below 50%. Production-grade: 90% overall, no category below 75%.
