# Permission Model and Safety Patterns

---

### 1. Strategy-Based Permission Modes

**Problem**: A boolean allow/deny flag cannot express the trust spectrum from interactive approval to headless CI. Hard-coding mode checks scatters logic everywhere.

**Pattern**: Each mode is a strategy object implementing `shouldPrompt(tool, rules) -> "allow"|"deny"|"ask"`. Six modes: `default` (prompt for writes), `acceptEdits` (auto-approve edits), `bypassPermissions` (skip all -- CI/headless), `dontAsk` (deny instead of prompt), `plan` (read-only), `auto` (AI classifier per-invocation).

**Implementation**:
```
const modes: Record<string, PermissionMode> = {
  default:           { shouldPrompt: (t, r) => r.evaluate(t) ?? "ask" },
  acceptEdits:       { shouldPrompt: (t, r) => isFileEdit(t) ? "allow" : r.evaluate(t) ?? "ask" },
  bypassPermissions: { shouldPrompt: () => "allow" },
  dontAsk:           { shouldPrompt: (t, r) => r.evaluate(t) ?? "deny" },
  plan:              { shouldPrompt: (t) => isMutation(t) ? "deny" : "allow" },
  auto:              { shouldPrompt: (t, r) => aiClassify(t, r) },
}
// One dispatch at call site — no scattered if/else
const decision = modes[currentMode].shouldPrompt(toolCall, rules)
```

**Why it works**: Strategy pattern centralizes mode logic. Adding a mode is one object. Each mode is independently testable. `auto` encapsulates the AI classifier without special-casing.

**Anti-pattern**: Checking `if (mode === "plan")` in fifty locations. Conflating mode with rule -- modes set defaults, rules override them.

---

### 2. Allow/Deny/Ask Rules with Source Tracking

**Problem**: Permissions configurable at multiple granularities (user, project, session) need deterministic conflict resolution. Without structure, rules from different sources produce unpredictable behavior.

**Pattern**: Three tiers with fixed precedence: deny beats everything, allow bypasses prompts, ask forces dialog. Syntax: `ToolName(content_pattern)` where pattern is regex/glob against tool input. Rules carry source metadata (user/project/local/session/managed) for auditability.

**Implementation**:
```
// Syntax: Bash(rm -rf *) → deny | Edit(/src/**) → allow | Bash(docker *) → ask
function evaluateRules(rules: PermissionRule[], tool: ToolCall): "allow"|"deny"|"ask"|null {
  const matched = rules.filter(r => r.tool === tool.name && matchesContent(r.pattern, tool.input))
  if (matched.some(r => r.tier === "deny"))  return "deny"
  if (matched.some(r => r.tier === "allow")) return "allow"
  if (matched.some(r => r.tier === "ask"))   return "ask"
  return null  // defer to mode default
}
```

**Why it works**: Fixed precedence eliminates ambiguity -- no reasoning about rule ordering. Source tracking means a project deny wins over a user allow, and you can audit why.

**Anti-pattern**: Priority-based ordering where position determines precedence. Allowing user allow to beat project deny.

---

### 3. DeepImmutable Permission State

**Problem**: Permission state mutated mid-execution causes TOCTOU races -- check says "allow" but rules change before execution starts. Rollback is impossible with in-place mutation.

**Pattern**: `ToolPermissionContext` is `DeepImmutable`. All mutations produce new context via `applyPermissionUpdate()`, installed atomically via `setAppState()`. Old references see consistent snapshots.

**Implementation**:
```
type ToolPermissionContext = DeepImmutable<{
  mode: PermissionMode; rules: PermissionRule[]
  trustLevel: TrustLevel; sessionOverrides: Map<string, RuleTier>
}>

function updatePermissions(update: PermissionUpdate): void {
  const current = getAppState().permissions
  const next = Object.freeze({ ...current,
    rules: applyRuleUpdate(current.rules, update),
    sessionOverrides: applySessionUpdate(current.sessionOverrides, update),
  })
  setAppState({ ...getAppState(), permissions: next })  // atomic swap
}
```

**Why it works**: Immutability eliminates TOCTOU. Context at check time is guaranteed unchanged at execution time. Rollback = keep old reference. Each snapshot is a debuggable value.

**Anti-pattern**: Mutable state with locks. Passing context by reference where callees modify it. Global singleton shared by async operations.

---

### 4. Layered Short-Circuit Evaluation for Bash

**Problem**: Bash can execute arbitrary code, delete files, exfiltrate data. A flat check is insufficient. Different concerns must each vote, ordered so cheap/definitive checks run first.

**Pattern**: Six layers, each can short-circuit: (1) mode check, (2) deny rules, (3) safety semantics via tree-sitter AST, (4) path constraints, (5) allow rules, (6) fallback to ask.

**Implementation**:
```
async function evaluateBashPermission(cmd: string, ctx: ToolPermissionContext) {
  // L1: Mode (cheapest). Plan → deny, bypass → allow
  if (ctx.mode.name === "plan") return "deny"
  if (ctx.mode.name === "bypassPermissions") return "allow"
  // L2: Deny rules (string match — fast)
  if (ctx.rules.some(r => r.tier==="deny" && r.tool==="Bash" && matchesContent(r.pattern, cmd)))
    return "deny"
  // L3: Safety semantics (tree-sitter AST — structural, not regex)
  const ast = parseShellAST(cmd)
  if (analyzeSafetySemantics(ast).isDangerous) return "deny"
  // L4: Path constraints (filesystem boundary)
  if (extractWriteTargets(ast).some(p => !isWithinAllowedDirs(p, ctx.allowedDirs)))
    return "deny"
  // L5: Allow rules (explicit approvals — AFTER safety checks)
  if (ctx.rules.some(r => r.tier==="allow" && r.tool==="Bash" && matchesContent(r.pattern, cmd)))
    return "allow"
  // L6: Fallback
  return "ask"
}
```

**Why it works**: Most commands resolve in L1-L2 (microseconds). AST catches what regex misses -- `rm -rf "$VAR"` looks different to regex, identical to tree-sitter. Allow rules come after safety -- you cannot whitelist past the AST layer. Each layer is testable in isolation.

**Anti-pattern**: Flat regex matching (bypassed with quoting/variables/aliases). Allow rules before deny rules (whitelist overrides safety).

---

### 5. PreToolUse Hooks with Permission Aggregation

**Problem**: Hooks need to participate in permission decisions without replacing the built-in system. Multiple hooks per tool call need deterministic aggregation.

**Pattern**: PreToolUse hooks return `permissionDecision` ("allow"/"deny"/"ask"). Aggregation: deny > ask > allow (one deny wins over N allows). Hooks may also return `updatedInput` to rewrite tool input. Same `ToolName(pattern)` syntax gates which hooks fire.

**Implementation**:
```
async function runPreToolHooks(tool: ToolCall, hooks: HookConfig[]) {
  const applicable = hooks.filter(h => h.event === "PreToolUse" && matchesToolPattern(h.matcher, tool))
  let finalInput = tool.input
  const decisions: Array<"allow"|"deny"|"ask"> = []
  for (const hook of applicable) {
    const result = await executeHook(hook, tool)
    if (result.updatedInput) finalInput = { ...finalInput, ...result.updatedInput }
    if (result.permissionDecision) decisions.push(result.permissionDecision)
  }
  const decision = decisions.includes("deny") ? "deny"
    : decisions.includes("ask") ? "ask"
    : decisions.includes("allow") ? "allow" : null
  return { decision, input: finalInput }
}
```

**Why it works**: Conservative aggregation means hooks can only tighten security. Input rewriting enables sanitization (e.g., adding `--dry-run`) without blocking. Same syntax as permissions = single mental model.

**Anti-pattern**: Hooks overriding deny rules. Later hooks unable to see earlier hooks' input rewrites. Hooks silently swallowing errors.

---

### 6. Code Execution Rule Stripping

**Problem**: In `auto` mode, if allow rules match code interpreters (`python`, `node`, `bash`), the AI classifier auto-approves arbitrary code -- defeating auto mode's purpose.

**Pattern**: On entering auto mode, strip allow rules whose patterns match known interpreters. Track stripped rules for diagnostic display.

**Implementation**:
```
const CODE_INTERPRETERS = ["python", "node", "bash", "sh", "ruby", "perl", "php"]

function sanitizeRulesForAutoMode(rules: PermissionRule[]) {
  const stripped: PermissionRule[] = []
  const sanitized = rules.filter(rule => {
    if (rule.tier !== "allow" || rule.tool !== "Bash") return true
    if (CODE_INTERPRETERS.some(i => rule.pattern === null || matchesContent(rule.pattern, i))) {
      stripped.push(rule); return false
    }
    return true
  })
  return { sanitized, stripped }
}
```

**Why it works**: Auto mode safety requires the classifier to be the decision-maker. Stripping (not erroring) is pragmatic -- rules still work in other modes. Diagnostic tracking maintains transparency.

**Anti-pattern**: Silently ignoring stripped rules. Blocking auto mode entry entirely. Stripping deny rules (they tighten security).

---

### 7. Cascading Denial with Fallback Escalation

**Problem**: Subagents with `shouldAvoidPermissionPrompts` silently deny everything. After enough denials the subagent fails mysteriously with unhelpful results.

**Pattern**: Track denial count per subagent. After `DENIAL_LIMITS.fallbackToPrompting` (e.g., 3), switch from silent denial to bubbling prompts to the parent. Prevents both excessive interruption and silent failure.

**Implementation**:
```
function handleSubagentPermission(tool: ToolCall, state: SubagentPermissionState, parentPrompt) {
  if (!state.fallbackActive) {
    const newState = { ...state,
      denialCount: state.denialCount + 1,
      deniedActions: [...state.deniedActions, { tool: tool.name, reason: "auto-deny" }],
      fallbackActive: state.denialCount + 1 >= DENIAL_LIMITS.fallbackToPrompting,
    }
    return { decision: "deny", state: newState }
  }
  return { decision: await parentPrompt(tool), state }  // bubble to parent
}
```

**Why it works**: Grace period absorbs minor permission misses. Threshold trip assumes genuine need and escalates. Denial log enables post-hoc debugging.

**Anti-pattern**: Infinite silent denial. Immediately bubbling every prompt. Not tracking what was denied.

---

### 8. External Sandbox with Per-Command Activation

**Problem**: Permission rules are application-level defense. Compromised LLM output can try to bypass them. Kernel-level sandbox provides defense-in-depth, but not every command needs it.

**Pattern**: External sandbox wraps Bash execution. Activation per-command: global mode + exclusion list + per-invocation override. `dangerouslyDisableSandbox` exists in internal schema but is stripped from model-facing definition -- only internal code or permission dialog can inject it.

**Implementation**:
```
// Model sees: { command: string }
// Internal:  { command: string, dangerouslyDisableSandbox?: boolean }

function resolveSandboxActivation(input: BashToolInput, config: SandboxConfig): boolean {
  if (input.dangerouslyDisableSandbox === true) return false  // injected by dialog/internal only
  if (!config.sandboxEnabled) return false
  if (config.exclusions.some(e => input.command.startsWith(e))) return false
  return true
}
```

**Why it works**: Schema stripping means the model cannot request bypass -- the field does not exist in its worldview. Per-command activation avoids all-or-nothing. Defense-in-depth: app-level rules + kernel-level sandbox.

**Anti-pattern**: Exposing bypass flag to model. Global sandbox toggle with no granularity. Relying solely on app-level rules.

---

### 9. Mailbox-Based Centralized Human Governance

**Problem**: In multi-agent swarms, workers needing permissions simultaneously create chaotic overlapping dialogs.

**Pattern**: Workers write permission requests to a shared mailbox. A single leader polls, shows one centralized dialog, writes responses back. All human governance flows through one interface.

**Implementation**:
```
// Worker: writes request, blocks on response
async function workerRequestPermission(tool: ToolCall, mailbox: Mailbox) {
  await mailbox.write(`requests/${self.id}`, { workerId: self.id, tool, context: describeTask() })
  return mailbox.waitForResponse(`responses/${self.id}`)
}
// Leader: polls requests, prompts human, writes responses
async function leaderPermissionLoop(mailbox: Mailbox, ui: PermissionUI) {
  while (true) {
    for (const req of await mailbox.poll("requests/*")) {
      const decision = await ui.promptUser(req)
      await mailbox.write(`responses/${req.workerId}`, decision)
    }
    await sleep(POLL_INTERVAL)
  }
}
```

**Why it works**: Single-point governance = one coherent request stream. Mailbox decouples workers from UI (can run cross-process/machine). Naturally extends to batching ("allow all edits from worker-3").

**Anti-pattern**: Each worker prompting independently. Shared mutable state instead of messages. Workers proceeding while awaiting leader response.

---

### 10. Trust Acceptance as Execution Prerequisite

**Problem**: A malicious repo could include hooks that execute harmful code on project open. Trust must be established before any hook fires.

**Pattern**: ALL hooks require workspace trust in interactive mode. SDK mode = implicit trust. Historical vulnerabilities drove this: (1) SessionEnd hooks firing when user declines trust, (2) SubagentStop hooks running before trust dialog appeared.

**Implementation**:
```
async function establishTrust(workspace: string, trust: TrustState, ui: TrustUI) {
  if (trust.mode === "sdk") return { ...trust, workspaceTrusted: true }
  if (trust.trustedWorkspaces.has(workspace)) return { ...trust, workspaceTrusted: true }
  const accepted = await ui.showTrustDialog(workspace, {
    hooks: listWorkspaceHooks(workspace),
    permissions: listWorkspacePermissions(workspace),
  })
  // CRITICAL: if declined, workspaceTrusted stays false — NO hooks fire, including lifecycle
  return accepted
    ? { ...trust, workspaceTrusted: true, trustedWorkspaces: new Set([...trust.trustedWorkspaces, workspace]) }
    : { ...trust, workspaceTrusted: false }
}
// Every hook dispatch checks: if (!trust.workspaceTrusted && trust.mode !== "sdk") return
```

**Why it works**: Trust as prerequisite for ALL hooks (including SessionEnd, SubagentStop) closes the vulnerability class. Persisting trusted workspaces avoids repeated prompts. SDK bypass is safe -- callers control the entire environment.

**Anti-pattern**: Checking trust only for user-triggered hooks (lifecycle hooks slip through). Hooks firing during trust rejection. Trust as advisory rather than blocking.

---

### 11. Admin-Controlled Immutable Policy Layer

**Problem**: Enterprise admins must enforce policies users cannot weaken. User customization must be constrained without eliminating all flexibility.

**Pattern**: `policySettings` provides admin flags: `disableAllHooks`, `allowManagedHooksOnly`, `allowManagedPermissionRulesOnly`, `strictPluginOnlyCustomization`. Stored in admin-controlled path, loaded before user config.

**Implementation**:
```
function applyPolicy(policy: PolicySettings, userConfig: UserConfig): EffectiveConfig {
  let hooks = policy.disableAllHooks ? []
    : policy.allowManagedHooksOnly ? userConfig.hooks.filter(h => h.source === "managed")
    : userConfig.hooks
  let rules = policy.allowManagedPermissionRulesOnly
    ? userConfig.permissionRules.filter(r => r.source === "managed")
    : userConfig.permissionRules
  if (policy.strictPluginOnlyCustomization) {
    hooks = hooks.filter(h => h.source === "managed")
    rules = rules.filter(r => r.source === "managed")
  }
  return { ...userConfig, hooks, rules }
}
// Applied at load time: applyPolicy(loadAdminPolicy(), loadUserConfig())
```

**Why it works**: Policy filters user config rather than rejecting it -- portable configs work across environments, enterprise policy silently removes disallowed items. `managed` source is set by deployment system, not config files. `strictPluginOnlyCustomization` is the highest restriction -- all changes via vetted plugins only.

**Anti-pattern**: Merging admin/user config with conflict resolution. Erroring on violations at startup. User config self-declaring `managed` source.
