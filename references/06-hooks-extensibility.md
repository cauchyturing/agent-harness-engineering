# Hook System and Extensibility Patterns

---

### 1. Event-Driven Hook Architecture

**Problem**: Extension points scattered across the lifecycle become bespoke callbacks
with independent registration APIs, error handling, and documentation debt.

**Pattern**: A closed set of 26 hook events covering the full agent lifecycle. Each
event has a name, typed frozen payload, and exit-code contract. Hooks register against
event names; the harness emits at fixed loop points.

```
Session:      SessionStart, SessionEnd, Stop
Loop:         PreToolUse, PostToolUse, PreCompact, PostCompact
Permission:   PermissionRequest
Subagent:     SubagentStart, SubagentStop
Config:       ConfigChange, SettingsLoaded
Filesystem:   FileChanged, FileRead, FileWritten
Notification: Notification, TaskComplete, TaskFailed
User:         UserMessage, AssistantMessage
Context:      ContextOverflow, ContextCompacted
Model:        ModelSwitch, ModelError, ModelRetry
System:       Heartbeat, Shutdown
```

**Implementation**: `HookRegistry.emit(event)` filters registered hooks by event
name + matcher, executes all applicable hooks in parallel, returns aggregated results.
Payloads are `Readonly` -- hooks cannot mutate them (PreToolUse returns decisions
out-of-band via return value, not payload mutation).

**Why it works**: Closed event set = versioned contract. Hook authors know exactly
what they can intercept. The harness team knows the full extension surface.

**Anti-pattern**: Open-ended event strings. Hooks depend on undocumented names that
silently break when internals change.

---

### 2. Six Hook Types

**Problem**: A git pre-commit check needs a shell subprocess. Style enforcement
needs an LLM call. CI integration needs an HTTP POST. One execution model fails all.

**Pattern**: Six types, each with distinct execution model and trust level:

| Type | Execution | Timeout | Use Case |
|------|-----------|---------|----------|
| `command` | Shell subprocess (sandboxed) | 30s | Linters, formatters, git hooks |
| `prompt` | Single-shot LLM call | 60s | Content validation, rewriting |
| `agent` | Subagent returning `{ok, reason}` | 120s | Multi-step validation |
| `http` | POST to URL with payload | 10s | CI webhooks, external integrations |
| `callback` | Internal JS function ref | 5s | Built-in extensions |
| `function` | Session-scoped internal fn | 30s | User-defined in-process logic |

**Implementation**: `executeHook(config, event)` switches on `config.type`.
`command` passes event as `HOOK_EVENT` env var. `agent` constrains tools via
`allowedTools` and enforces `{ok, reason}` return schema. All types default to
non-critical error on timeout (same as exit code 1).

**Why it works**: Each type maps to a natural execution boundary. The taxonomy is
exhaustive -- any hook fits one of six models.

**Anti-pattern**: Single "plugin" type always spawning a subprocess. Trivial checks
pay subprocess overhead; complex checks must implement their own LLM integration.

---

### 3. Startup Snapshot Isolation

**Problem**: Hook config lives in settings files that can change mid-session. Live
reads create a TOCTOU vector: mid-session injection executes arbitrary code.

**Pattern**: `captureHooksConfigSnapshot()` at startup reads and `deepFreeze`s all
hook config. Every execution reads the snapshot, never live settings. Mid-session
file changes are invisible.

Escape hatch: `/hooks` command re-reads and replaces the snapshot, but requires
interactive user action (not programmatic). Injection requires physical presence.

**Implementation**:
```
let hooksSnapshot: HooksConfig | null = null

captureHooksConfigSnapshot():
  hooksSnapshot = deepFreeze(structuredClone(readSettingsFile().hooks))

getHooksConfig():  // called on every emit
  return hooksSnapshot  // never reads live settings
```

**Why it works**: Trust boundary at session start. Settings verified once when the
user is present, then frozen. Least privilege applied to configuration.

**Anti-pattern**: Reading hook config on every event. One write to `settings.json`
injects a `command` hook that runs arbitrary shell on the next tool invocation.

**See also**: 08 §10 (Snapshot Isolation for User-Controlled Code), 05 (Immutable permission context).

---

### 4. Exit Code as Contract

**Problem**: Hooks need to signal success, blocking failure, and non-critical
warnings. Structured JSON output adds complexity to what should be a simple signal.

**Pattern**: Three exit codes, three meanings:

| Exit Code | Meaning | stdout | stderr | Effect |
|-----------|---------|--------|--------|--------|
| 0 | Success | Shown to model | -- | Continue |
| 2 | Blocking error | -- | Shown to model | Tool call blocked |
| Other | Non-critical | -- | Shown to user only | Continue, user warned |

**Implementation**: `interpretHookResult(code, stdout, stderr)` maps to
`{action, modelContext?, userMessage?}`. A complete blocking hook is one line:
`grep -q "TODO" "$FILE" && exit 2`.

**Why it works**: Exit codes are universal across languages, shells, and OSes.
No SDK, no JSON schema, no serialization bugs.

**Anti-pattern**: Requiring JSON output. Every hook needs a serializer, error
handling for malformed output, and schema validation. One-liner becomes 50-line wrapper.

---

### 5. Async Hook Protocol

**Problem**: Long-running hooks (deploy verification, approval flows) must not block
the main loop, but backgrounding must be explicit.

**Pattern**: Hook writes `{"async": true}` as first stdout line. Harness detects it,
backgrounds the process, returns success immediately. Two variants:

- **Fire-and-forget**: Exit logged, does not affect agent.
- **asyncRewake**: If background hook exits code 2, harness enqueues a
  task-notification waking the model with stderr as context ("deferred block").

**Implementation**: `readFirstLine(proc.stdout)` within 5s. If async signal detected,
register exit handler. For asyncRewake, exit code 2 enqueues
`{type: "hook_async_failure", message: stderr, priority: "interrupt"}`.

**Why it works**: Async signal is in-band (first stdout line) -- the hook decides at
runtime, not static config. Handles hooks fast 99% of the time but occasionally slow.
asyncRewake preserves blocking semantics without blocking latency.

**Anti-pattern**: Backgrounding all hooks by default (impossible to implement blocking
checks). Requiring async in static config (prevents runtime-conditional decisions).

---

### 6. Matcher Resolution

**Problem**: Hooks must filter which tool invocations they apply to. Exact-match is
too coarse; full regex is error-prone. The syntax must align with the permission system.

**Pattern**: Three auto-detected syntaxes:

| Syntax | Example | Detection |
|--------|---------|-----------|
| Exact | `"Write"` | No special chars |
| Pipe-separated | `"Write\|Edit"` | Contains `\|` only |
| Regex | `"Bash\\(git .*\\)"` | Has regex metacharacters |

The `if` field reuses permission rule syntax: `Bash(git *)` matches Bash calls
where the command starts with "git ". Same language for permissions AND hooks.

**Implementation**: `buildMatcher(pattern)` returns a predicate. Exact and pipe
variants use `Set.has()` (O(1)). Regex variant compiles to `RegExp`. `matchesFilter`
combines matcher with optional `if` field via `matchPermissionRule()`.

**Why it works**: Users write the simplest syntax that works. Shared permission
syntax means docs, examples, and muscle memory transfer.

**Anti-pattern**: Separate matching languages. `Bash(git *)` works in permissions
but hooks need `{tool: "Bash", argPattern: "git.*"}`. Two syntaxes = guaranteed misconfiguration.

---

### 7. Hook-Permission Decision Bridge

**Problem**: PreToolUse hooks need to allow, deny, or prompt for tool calls. But
hooks run separately from the permission evaluator. Tight coupling creates fragility.

**Pattern**: PreToolUse hooks return `permissionDecision: {decision, updatedInput?}`.
Aggregation: **deny > ask > allow**. Single deny from any hook blocks the tool.
`updatedInput` rewrites tool args before execution (e.g., injecting `--dry-run`).

**Implementation**:
```
aggregateDecisions(results):
  if any deny -> return deny
  if any ask  -> return ask
  merge updatedInputs (last writer wins per field) -> return allow

preToolCheck(toolCall):
  emit PreToolUse -> collect decisions -> aggregate
  deny  -> block tool, return reason to model
  ask   -> prompt user, block if rejected
  allow -> apply updatedInput, proceed
```

**Why it works**: Deny-wins is fail-safe -- adding a security hook can only restrict,
never widen permissions. Bridge is unidirectional: hooks inform permissions, never
the reverse. Permission evaluator remains single authority.

**Anti-pattern**: Bidirectional coupling. Hook A grants, triggers Hook B which
revokes, re-triggers A. Circular permission evaluation is undebuggable.

**See also**: 05 §2 (Three-Tier Rule System — deny > ask > allow precedence), 03 (backfillObservableInput — hooks see enriched clone).

---

### 8. Skill System -- Unified Command Type

**Problem**: Skills come from many sources (bundled, plugins, project dirs, dynamic).
Without a unified type, each source needs its own registration, rendering, and
conflict resolution.

**Pattern**: Three variants under one `Command` union: `PromptCommand` (loads .md
into context), `LocalCommand` (executes function), `LocalJSXCommand` (renders UI).

Seven sources in priority order (first wins): bundled > builtinPlugin > skillDir >
workflow > plugin > dynamic > builtin. Dedup by file identity hash. Name collisions
across different files emit warnings.

**Implementation**: `loadAllCommands()` iterates sources in order, hashes each
skill's file path, first-seen wins. `Command` union means rendering, help, and
dispatch all use one code path.

**Why it works**: Priority ordering = deterministic conflict resolution. File-identity
dedup prevents symlink duplicates. Union type = one code path for all skill types.

**Anti-pattern**: Separate registries per source with ad-hoc merge at display time.
Plugin skills appear in a different list with different invocation syntax.

---

### 9. Frontmatter-Driven Skill Configuration

**Problem**: Skill metadata (description, tools, model, activation) in a separate
manifest drifts from the skill content.

**Pattern**: YAML frontmatter in the skill's .md file -- one file is both config and
content:

```yaml
---
description: "Shown in /help"
allowed-tools: ["Read", "Grep", "Bash"]
model: "claude-sonnet-4-20250514"
context: "fork"                        # inline (default) or fork (subagent)
paths: ["src/**/*.ts", "tests/**"]     # conditional activation
hooks: { pre: "npm run lint", post: "npm test" }
arguments: [{ name: "target", type: "string", required: true }]
---
```

`quoteProblematicValues()` retries YAML parse after auto-quoting values starting
with `{`, `[`, `*`, or containing `: `.

**Why it works**: Co-location = single source of truth. Frontmatter is a universal
markdown convention. Auto-quoting handles 90% of YAML gotchas without forcing users
to learn YAML escaping.

**Anti-pattern**: Separate `skill.json` + `skill.md`. Config says `allowed-tools:
["Read"]` but instructions tell the model to use Bash.

---

### 10. Conditional Skills via Path Matching

**Problem**: Large projects have many skills. Loading all into context wastes tokens
and confuses the model with irrelevant options.

**Pattern**: Skills with `paths:` frontmatter are held dormant. When the model
touches a file matching any pattern, the skill activates and injects into context.
Once activated, stays active for the session (one-way latch, no flicker).

**Implementation**: `ConditionalSkillManager` maintains dormant/active maps.
`onFileAccess(path)` checks dormant skills against patterns via `minimatch`.
Matched skills move to active and their prompts are returned for context injection.

**Why it works**: Path-based activation is zero-config for authors. One-way latch
prevents context thrashing. Context grows monotonically, matching "learning as I
work on it."

**Anti-pattern**: Loading all skills at start. 30+ skills = thousands of wasted
tokens; model invokes skills for wrong file types.

**See also**: 03 (Deferred Tool Loading / ToolSearch — same lazy-load principle for tools).

---

### 11. Plugin System Architecture

**Problem**: Third-party extensibility without compromising security, namespaces,
or user trust. Must prevent name squatting and impersonation.

**Pattern**: Three tiers: marketplace (git-installed, persistent), session-only
(`--plugin-dir`, ephemeral), built-in (toggleable). Standard directory:

```
my-plugin/
  plugin.json      # manifest: name, version, permissions, capabilities
  commands/        # slash commands
  skills/          # .md files with frontmatter
  agents/          # agent definitions
  hooks/           # hook scripts
  output-styles/   # custom formatters
```

Namespace: all plugin exports prefixed as `plugin-name:skill-name`. Impersonation
protection: names matching `claude-*`, `anthropic-*`, `system-*`, `builtin-*`
rejected at install time.

**Why it works**: Namespacing eliminates collision by construction. Blocked prefixes
prevent impersonation. Three tiers give granular trust control.

**Anti-pattern**: Flat namespace. First plugin to register "format" wins; later
plugins silently fail. Users cannot tell if `/format` is built-in or third-party.

---

### 12. Self-Authoring (/skillify)

**Problem**: Creating skills requires understanding frontmatter, file conventions,
and tool allowlists. This friction prevents capturing known workflows.

**Pattern**: `/skillify` meta-skill observes the session's tool usage and conversation,
generates a new .md skill file. Marked `disableModelInvocation: true` -- user-only,
never auto-invoked. Prevents recursive skill creation during autonomous operation.

Generated output: frontmatter with inferred tools/paths from session, step-by-step
instructions from tool sequence, expected inputs/outputs.

**Why it works**: The system extends itself. Perform a workflow once, `/skillify`,
get a reusable skill. The guard prevents agent-creates-skill-creates-skill loops.
Output is a plain .md -- editable, versionable, shareable.

**Anti-pattern**: Requiring manual skill authoring from docs. Conversion rate from
"I do this" to "I have a skill" drops to zero. Also: allowing model to invoke
/skillify autonomously fills the skills dir with unaudited low-quality skills.
