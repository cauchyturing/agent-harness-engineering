# Agent Orchestration Patterns

---

### 1. Recursive Query Invocation (AgentTool)

**Problem**: Spawning sub-agents via a separate engine creates two code paths
(main loop vs. agent loop) that inevitably diverge in capability and bugs.

**Pattern**: The Agent tool's `call()` invokes `query()` -- the same function driving
the main conversation loop. Spawning an agent IS running another conversation.

**Implementation**:
```
AgentTool.call(prompt, options):
  agentId   = uuid()
  model     = resolveModel(options.model ?? parent.model)
  context   = buildAgentContext(prompt, options.systemPrompt)
  perms     = overridePermissions(options.permissionMode)
  abortCtrl = options.async ? new AbortController() : parent.abortController
  result = query({ agentId, model, context, perms, abortCtrl,
    maxTurns: options.maxTurns ?? 20,
    tools: resolveAgentTools(options.allowedTools),
    onMessage: (msg) => streamToParent(msg) })
  return result.finalResponse
```

**Why it works**: Single code path -- every bug fix or guardrail to `query()`
automatically applies to all agents. No feature drift between parent and child.

**Anti-pattern**: A separate `AgentRunner` class reimplementing message handling
and tool dispatch. Guaranteed to diverge from the main loop within weeks.

**See also**: 01 §1 (While-True AsyncGenerator Loop) — the `query()` function agents reuse.

---

### 2. Sync vs Async Agents

**Problem**: Some work must block the parent ("research this first"). Other work runs
in background ("lint all files while I code"). One model creates blocking or orphan bugs.

**Pattern**: Two modes distinguished by abort controller linkage and state propagation.

**Implementation**:
```
Sync:  abortController = parent.abortController  // shared lifecycle
       setAppState     = parent.setAppState       // state changes visible
       execution       = await query(...)         // blocks parent
       return          = agent's final response

Async: abortController = new AbortController()    // unlinked lifecycle
       setAppState     = () => {}                 // no-op, detached
       taskId          = registerTask()
       execution       = query(...).then(r => tasks[taskId].status = 'completed')
       return          = taskId                   // immediate
```

**Why it works**: Two fields differ but the behavioral contract is completely different.
The abort controller linkage is the key invariant: shared = coupled lifecycle,
separate = independent lifecycle.

**Anti-pattern**: All agents async with `await` to simulate sync. Loses abort-controller
linkage, creating zombies when parent is cancelled.

---

### 3. Fork Subagents for Cache Sharing

**Problem**: N parallel agents on the same problem = N prompt-cache entries. With 100K+
token contexts, cache misses cost real money and latency.

**Pattern**: All forked children share an identical conversation prefix. Only the final
directive differs. The LLM provider's prompt cache hits on the shared prefix.

**Implementation**:
```
buildForkedMessages(parentHistory, childDirective):
  messages = deepClone(parentHistory)
  for msg in messages:
    if msg.role == 'tool':
      msg.content = "[tool result omitted]"   // identical placeholder
  messages.push({ role: 'user', content: childDirective })
  return messages
```

**Why it works**: Prompt caching matches on token prefix. Replacing variable tool
results with a fixed placeholder makes all messages before the directive byte-identical.
N children share one cache entry; per-child cost = only the directive tokens.

**Anti-pattern**: Passing full tool results in forked messages. Each child gets a unique
prefix, destroying cache sharing. The placeholder replacement IS the mechanism.

**See also**: 08 §3 (Treat Prompt Cache as Sacred) — fork cache sharing is this principle applied to multi-agent.

---

### 4. Agent Definition Schema (Multi-Source)

**Problem**: Hardcoded agent types limit extensibility. Users need custom agents without
modifying harness source.

**Pattern**: Agent definitions from multiple sources with clear priority, using structured
schema (not freeform prose).

**Implementation**:
```
Sources (highest priority wins):
  1. Built-in agents      (harness source)
  2. Plugin agents         (installed extensions)
  3. User agents           (.claude/agents/*.md)

Frontmatter schema:
---
name: security-reviewer
model: claude-sonnet-4-20250514      tools: [Read, Grep, Glob, Bash]
disallowedTools: [Write, Edit]    permissionMode: readonly
mcpServers:                       maxTurns: 30
  - name: semgrep                 isolation: process
    uri: stdio://semgrep-mcp      hooks: { preToolCall: validate.sh }
skills: [code-review]
---
```
Body of the .md file becomes the agent's system prompt.

**Why it works**: Agents are data, not code. Users create new types by dropping a
markdown file. Priority system prevents overriding safety-critical built-ins.

**Anti-pattern**: Defining agents purely in prose without structured capability
declarations. No way to enforce tool restrictions programmatically.

---

### 5. Agent Tool Filtering

**Problem**: Sub-agents with unrestricted tool access can self-modify the harness,
spawn unbounded children, or execute unintended operations.

**Pattern**: Defense-in-depth via two filter lists and a resolution function.

**Implementation**:
```
ALL_AGENT_DISALLOWED_TOOLS = ['AgentTool', 'TodoWrite', 'SettingsWrite']
ASYNC_AGENT_ALLOWED_TOOLS  = ['Read', 'Grep', 'Glob', 'Bash', 'Write', 'Edit']

resolveAgentTools(requested, isAsync):
  pool = (requested == '*')
    ? (isAsync ? ASYNC_AGENT_ALLOWED_TOOLS : allRegisteredTools())
    : validate(requested)
  return pool.filter(t => t not in ALL_AGENT_DISALLOWED_TOOLS)
```

**Why it works**: Three layers. (1) Disallow list always applied -- no declaration
overrides it. (2) Async agents get a whitelist (new tools denied by default).
(3) Resolution validates tool names, catching typos and injection.

**Anti-pattern**: Relying on the agent's system prompt to restrict tools. LLMs do not
reliably follow negative instructions under adversarial prompts. Filtering must be
structural, not instructional.

**See also**: 05 (Permission modes + rule cascade), 08 §8 (Security Is Pervasive).

---

### 6. Context Stripping for Read-Only Agents

**Problem**: Read-only agents (Explore, Plan) receive full CLAUDE.md with mutation
instructions. Irrelevant noise that wastes tokens and confuses agents into writing.

**Pattern**: Strip CLAUDE.md and git status from context for read-only agents.

**Implementation**:
```
buildAgentContext(agentType, parentContext):
  context = clone(parentContext)
  if agentType in ['explore', 'plan', 'research']:
    context.claudeMd = null
    context.gitStatus = null
    context.systemPrompt = stripMutationInstructions(context.systemPrompt)
  return context
```

**Why it works**: CLAUDE.md is typically 2-8K tokens. At fleet scale with thousands of
read-only invocations/day, stripping saves 5-15 GTok/week. Also eliminates confused-
agent bugs where Explore tries to write a fix.

**Anti-pattern**: Passing full context to all agents "just in case." Every irrelevant
token degrades output quality and burns money.

---

### 7. Task System (7 Task Types)

**Problem**: Multiple concurrent work units (scripts, agents, monitors) with no unified
tracking -- cannot inspect, cancel, or report on what is running.

**Pattern**: Typed task registry with single-letter ID prefixes, path-safe IDs, and a
minimal state machine.

**Implementation**:
```
Types:  L=local_bash  A=local_agent  R=remote_agent  T=in_process_teammate
        W=local_workflow  M=monitor_mcp  D=dream

ID format: {prefix}{base36_timestamp}_{random4}   e.g. A1k3f7x2_9g4h
Constraint: [A-Za-z0-9_] only (path-traversal-safe)

State machine:
  pending ──start()──> running ──complete()──> completed
                       running ──fail()─────> failed
  pending|running ─────kill()─────────────> killed

AppState.tasks[taskId] = { type, status, startedAt, completedAt,
  result, error, progress, parentId }
```

**Why it works**: Single-letter prefix = visible type in logs without parsing. Base-36
sorts chronologically. Path-safety prevents directory traversal when IDs appear in
file paths. Four states, four transitions, no ambiguity.

**Anti-pattern**: UUIDs as task IDs (not human-readable, no temporal sort). Arbitrary
state transitions (completed -> running) instead of enforcing the machine.

---

### 8. In-Process Teammate Isolation via AsyncLocalStorage

**Problem**: Per-process teammates are expensive (memory, startup, IPC). Same-process
without isolation causes shared mutable state bugs.

**Pattern**: AsyncLocalStorage creates logically isolated execution contexts within one
Node.js process. Paired with hard resource limits from production incidents.

**Implementation**:
```
const teamContext = new AsyncLocalStorage()

spawnTeammate(config):
  store = {
    agentId: uuid(),
    abortController: new AbortController(),
    permissionMode:  config.permissions,
    messageQueue:    new BoundedQueue(50),  // hard cap
    mailbox:         new Mailbox(),
  }
  teamContext.run(store, async () => {
    await query({ ...config,
      getContext: () => teamContext.getStore(),
      sendPermissionRequest: (req) =>
        store.mailbox.send(teamLeader.mailbox, req) })
  })
```

**Why it works**: AsyncLocalStorage follows the async call chain without global
pollution. Each teammate gets isolated abort, queues, and permissions.

The 50-message cap: 292 concurrent agents hit 36.8GB RSS and OOM'd. Bounded queue
drops oldest, preserving recent context. Mailbox-based permission sync routes all
escalation through team leader -- teammates cannot self-grant elevated access.

**Anti-pattern**: Global variables or module singletons for agent state (works for 1,
breaks at N). Unbounded message queues -- always set caps from memory profiling.

---

### 9. Subagent MCP Server Initialization

**Problem**: Different agents need different tool integrations. Loading all MCP servers
for all agents wastes connections and violates least-privilege.

**Pattern**: Agent definitions declare MCP dependencies. Harness initializes only those
servers per-agent, creating a scoped tool pool.

**Implementation**:
```
initializeAgentMcpServers(agentDef):
  clients = []
  for serverDef in agentDef.mcpServers:
    if serverDef.ref: serverDef = resolveSharedConfig(serverDef.ref)
    client = await connectMcp(serverDef.uri, { timeout: 30_000 })
    tools  = await client.listTools()
    clients.push({ client, tools, name: serverDef.name })
  return {
    clients,
    toolPool: [...resolveAgentTools(agentDef.tools),
               ...clients.flatMap(c => c.tools)],
    cleanup: () => clients.forEach(c => c.client.disconnect()) }
```
Cleanup called on agent completion or kill to release connections.

**Why it works**: Per-agent MCP scope: (1) agents see only relevant tools; (2)
connections scale with active agents, not total servers; (3) a broken MCP server
affects only its dependents. The `ref` mechanism avoids credential duplication
across agent types sharing a connection config.

**Anti-pattern**: All MCP servers at startup, full pool to every agent. Violates
least-privilege, wastes connections, one slow server blocks all spawning.
