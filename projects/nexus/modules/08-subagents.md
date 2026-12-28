# Module 8 -- Subagents

<!-- progress:start -->
**Progress:** Module 8 of 10 `[████████░░]` 80%

**Estimated time:** ~60-90 min
<!-- progress:end -->

<details>
<summary>What you’ll use in this module</summary>

**CC features:** .claude/agents/, subagent frontmatter, chaining, parallel, background, resuming, `claude agents` CLI

**Persona -- Peer:** Terse guidance, point to docs, let them debug first. "Your call", "What would you do here?"

</details>

> **New term this module uses:**
> - **Subagent** -- a separate, focused instance of Claude with its own context window, spawned to handle a specific task (code review, research, refactoring). Subagents keep heavy work out of your main conversation so your main context stays clean. You define them in `.claude/agents/`.
>
> See the [glossary](../../../GLOSSARY.md) for related terms.

**Module pacing override:** Subagents are structurally novel — the mental model (subagents report to a main conversation vs. agent teams that peer-communicate) is non-obvious even for experienced engineers. If your persona for this module would normally be Peer ("terse guidance, point to docs"), prefer Collaborator-style explanations here anyway: define each concept before using it, give one worked example per feature, and pause to verify the mental model is landing. Terseness in Module 8 is premature. Module 10 goes back to Peer/Launcher.

**Which folder?** The steps in this module assume that you started Claude in the course root (`cc-self-train`). Claude Code loads `.claude/agents/` and `.claude/settings.json` from that folder. Your program is in `workspace/nexus-gateway/`, so the prompts name that path. If you started Claude inside the project folder, remove `workspace/nexus-gateway/` from the paths.

### 8.1 What Are Subagents

Subagents are specialized AI assistants running in their own context window with custom system prompts, specific tool access, and independent permissions. Benefits: preserve main conversation context, enforce tool constraints, specialize behavior, control costs by routing to faster models.

<!-- guide-only -->
**Why this step:** Your main Claude session handles everything -- routing, caching, security, testing. Subagents let you split that into specialists. A routing expert agent does not need write access or knowledge of caching. A security agent does not need to edit files. By restricting each agent's tools and focus, you get better results and preserve your main conversation's context window.
<!-- /guide-only -->

### 8.2 Create the "router-agent"

Ask Claude to create a subagent that specializes in route analysis. Describe its focus area and what tools it should have access to.

```
Create a router-agent subagent that specializes in route matching, conflict detection, and optimization. Give it Read, Grep, and Glob tools, and use the Sonnet model to save costs. When invoked, it should analyze the route config in workspace/nexus-gateway for conflicts, unreachable routes, and ordering issues, and present findings as a table.
```

Claude will create `.claude/agents/router-agent.md` with the appropriate frontmatter, including `tools:` to restrict what the agent can do and `model: sonnet` for cost efficiency.

### 8.3 Create the "cache-agent"

Now create a caching specialist. Describe what it should analyze and what tools it needs.

```
Create a cache-agent subagent that manages the SQLite cache layer. It should be able to query workspace/nexus-gateway/cache.db, analyze hit/miss rates and entry ages, suggest TTL adjustments and eviction strategies, and debug stale or oversized entries. Sonnet model, with Read, Bash, Grep, and Glob tools.
```

On macOS, Linux and WSL, an agent that has Bash searches with `grep` and `find` through Bash, so you will see Bash calls instead of Grep calls.

**STOP -- What you just did:** You created two specialist agents with different tool sets. The router-agent has `Read, Grep, Glob` because it only needs to analyze code and configs. The cache-agent also has `Bash` so it can query the database. Notice the `model: sonnet` field -- this routes these agents to a faster, cheaper model since they are doing analysis, not complex reasoning. You will use Opus for design decisions and Sonnet for routine analysis.

**Engineering value:**
- *Entry-level:* Subagents are specialists -- instead of one generalist trying to do everything, you have focused experts that each do one thing well.
- *Mid-level:* Model selection matters for cost. A small, frequent task such as a lint scan does not need your most capable model. Set `model: haiku` for it, and keep the larger models for work that needs stronger reasoning.
- *Senior+:* This is the microservices pattern applied to AI: decompose a monolithic conversation into specialized, independently scalable agents with defined interfaces and resource constraints.

**No restart needed.** New agents load within a few seconds — just invoke them. If Claude cannot find your agent, restart Claude Code.

Ready to create a read-only security auditor agent?

### 8.4 Create the "security-agent"

Create a security auditor agent. This one should have read-only access -- no Bash, no Write -- because a security auditor should not be able to modify code.

```
Create a security-agent subagent that audits the gateway in workspace/nexus-gateway for security issues. It should check route configs for exposed admin endpoints and missing rate limits, review code for missing input validation and header injection risks, and check for missing auth and security headers. Give it only Read, Grep, and Glob tools -- no Bash or Write. Sonnet model. Output should be an audit report with severity levels.
```

Notice that the security-agent only has `Read, Grep, Glob` -- no `Bash`, no `Write`. This is intentional: a security auditor should analyze, not modify.

**Quick check before continuing:**
- [ ] `.claude/agents/` has three agent files: router-agent, cache-agent, security-agent
- [ ] Each agent has a `tools:` field limiting what it can do
- [ ] Each agent has `model: sonnet` (or another appropriate model)
- [ ] You can explain why the security-agent only has `Read, Grep, Glob` (no Bash, no Write)

### 8.5 Subagent Frontmatter Details

Review the key frontmatter fields:

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Unique identifier (lowercase, hyphens) |
| `description` | Yes | When to delegate to this agent |
| `tools` | No | Allowed tools (inherits all if omitted) |
| `disallowedTools` | No | Tools to deny |
| `model` | No | `sonnet`, `opus`, `haiku`, `fable`, a full model ID, or `inherit` |
| `permissionMode` | No | `default`, `plan`, `acceptEdits`, `auto`, `dontAsk`, `bypassPermissions` |
| `skills` | No | Skills to preload into context |
| `hooks` | No | Hooks scoped to this agent's lifecycle |
| `maxTurns` | No | Maximum number of agentic turns before the subagent stops |
| `mcpServers` | No | MCP servers available to this subagent (named reference or inline config) |
| `memory` | No | Persistent memory scope: `user`, `project`, or `local`. Enables cross-session learning |
| `isolation` | No | Set to `worktree` to run the agent in its own git worktree. Changes stay isolated from your working tree |
| `background` | No | Set to `true` to keep the agent in the background even when Claude asks to wait for it. Subagents already start in the background by default |

The worktree is a new checkout of the git repository of the folder where you started Claude. It does not contain uncommitted work. If the repository has a remote, it starts from the default branch on the remote, so it does not contain unpushed commits. The course repository ignores `workspace/`, so to use `isolation: worktree` for your program, start Claude in `workspace/nexus-gateway`.

To check that an agent loaded, type `@` in the prompt and look for its name, or ask Claude to list its subagents. `claude agents` opens the dashboard for background sessions (section 8.13).

**What about agents that talk to each other?** By default, a subagent reports back to whoever started it, which is usually your main conversation. In Module 10 you will learn about **agent teams**, which are designed for work in which the members share a task list and send messages to each other. Subagents are for focused delegation; agent teams are for collaborative parallel work.

### 8.6 Invoke, Chain, Parallel, and Background

**Direct invocation:** Ask Claude to delegate to a specific agent.

```
Use the security-agent to audit the current gateway configuration in workspace/nexus-gateway.
```

**Chaining** (sequential delegation): Ask Claude to run agents in sequence, where each feeds into the next.

```
First use the router-agent to check workspace/nexus-gateway for route conflicts, then pass any issues to the security-agent for a security audit, then have the cache-agent verify caching is correct for the affected routes.
```

**Parallel** (simultaneous delegation): Ask for two agents to work at the same time.

```
In parallel, have the router-agent analyze route performance in workspace/nexus-gateway and the cache-agent analyze cache hit rates. Combine the findings into one optimization report.
```

**STOP -- What you just did:** You chained subagents -- one agent's output feeds into the next. This is powerful for multi-stage analysis: first check for route conflicts, then audit the conflicts for security issues, then verify caching is correct for the affected routes. Each agent brings its specialized perspective, and the chain builds a complete picture that no single agent would produce alone.

**Engineering value:**
- *Entry-level:* Running agents in parallel means a full code review (routing + caching + security) takes the same time as one scan, not three.
- *Mid-level:* Chaining agents creates automated review pipelines: find issues → suggest fixes → verify fixes. This is the same find-fix-verify pattern used in CI/CD.

**Background** (non-blocking):

<!-- guide-only -->
**Why this step:** Long-running analyses (like a full security audit) can block your workflow. Background execution lets you keep working while the agent runs. You will use this pattern whenever an agent's work is not blocking your next step.
<!-- /guide-only -->

Subagents start in the background by default. You can continue working, and Claude tells you the result when the agent finishes. If an agent needs permission, the prompt appears in your main session and names the agent. Use `/tasks` to see running background tasks: select one and press `x` to stop it. To stop all background subagents, press `Ctrl+X Ctrl+K` twice within 3 seconds. (`Ctrl+B` moves a running Bash command, or a subagent that Claude waits for, to the background.)

```
Run the security-agent in the background to audit all code in workspace/nexus-gateway. I'll keep working on the rate limiter.
```

**Resuming:** When the background agent finishes, you can resume and extend its work.

```
Resume the security-agent and have it also check the new middleware code in workspace/nexus-gateway.
```

### 8.7 SendMessage & Agent Frontmatter

Breaking change and new capabilities for subagents:

**`resume` parameter removed** (v2.1.77) — the Agent tool no longer accepts `resume`. Use `SendMessage({to: agentId})` to continue a previously spawned agent. `SendMessage` resumes a completed agent in the background. An agent that you stopped yourself does not resume this way.

**`model` parameter restored** (v2.1.72) — per-invocation model overrides on the Agent tool work again. Full model IDs (e.g., `claude-opus-5-5`) are now accepted in agent frontmatter `model:` field (v2.1.74).

**New agent frontmatter fields** (v2.1.78) — plugin-shipped agents support `effort`, `maxTurns`, and `disallowedTools` in frontmatter.

**Partial results preserved** (v2.1.76) — killing a background agent now preserves its partial results in the conversation context instead of losing them.

Update any agents that use `resume` to use `SendMessage` instead.

### 8.10 Agent Auto-Start with `initialPrompt`

Agents can now declare `initialPrompt` in their frontmatter to auto-submit a first turn when they run as the main agent of a session. Instead of waiting for instructions, the session starts working immediately. The field has no effect when Claude spawns the agent as a subagent.

Try adding `initialPrompt` to one of your existing agents. For example, add `initialPrompt: "Check the route config in workspace/nexus-gateway for conflicts and report findings"` to your router agent's frontmatter. Then open a second terminal in the folder where you started Claude and run `claude --agent router-agent` (the name after `--agent` is the `name` in the frontmatter). With `initialPrompt`, the session starts its first turn without you having to type anything. Without it, the session waits. Type `/exit` when you are done.

**Remove it:** delete the `initialPrompt` line from the agent file. If you leave it, each `claude --agent` run of this agent starts with that prompt.

When would you want this? Think about agents that always do the same thing -- linters, scanners, formatters. They do not need a prompt; they need a trigger.

### 8.11 Subagent stall timeout (v2.1.113)

Subagents that hang mid-stream now surface a clear error after 10 minutes instead of stalling silently. If you orchestrate long-running agents, you'll see the timeout message in the session log rather than having to guess whether the agent is making progress or dead.

No action required — this is a behavioral change you inherit automatically. Worth knowing when you're debugging a "why is my agent still running?" case: check the session log first, then re-invoke with fresh input if the prior run timed out.

### 8.12 Main-thread frontmatter, forked subagents, `--print` / `--agent` honors (v2.1.116 – v2.1.119)

Four subagent-related refinements in this window:

**Agent frontmatter fires in main-thread mode** (v2.1.116 + v2.1.117). If an agent's frontmatter declares `hooks:` or `mcpServers:`, those entries used to load *only* when the agent was invoked as a subagent — the main conversation ignored them. That's changed. Now an agent-frontmatter declaration applies uniformly whether you talk to the agent as a subagent or as the main chat. If you had workarounds duplicating hooks/MCP servers in both agent frontmatter and `settings.json`, you can clean those up.

**`CLAUDE_CODE_FORK_SUBAGENT`** (v2.1.117). A *fork* is a subagent that starts with your entire conversation so far, instead of a fresh context. Only its final result comes back. Claude can start a fork on its own, and you can start one with `/subtask <task>`. Fork mode is on by default. Set `CLAUDE_CODE_FORK_SUBAGENT=0` to turn it off, which also lets Claude wait for a subagent.

**`--print` honors agent `tools:` / `disallowedTools:`** (v2.1.119). Previously, `--print` mode ignored an agent's tool frontmatter, which meant restricted agents could accidentally run with full tool access in non-interactive mode. The agent's declared surface is now authoritative.

**`--agent <name>` honors `permissionMode`** (v2.1.119, for built-in agents). In your own agents, set `permissionMode: acceptEdits` (or `default`, `auto`, `dontAsk`, `plan`) in the frontmatter. For a subagent, your main session decides whether the field counts: if the main session is in `auto`, `acceptEdits`, `bypassPermissions` or `plan` mode, the subagent runs in that mode instead.

### 8.13 Agent view: `claude agents`

Module 8 so far has been about *subagents* -- workers that live inside this session and report back to it. v2.1.139 adds a third way to run Claude: **background sessions**, managed from a dashboard called **agent view**. The mental model matters here, so go slow.

A **background session** is a full, independent Claude Code conversation running under a supervisor daemon -- not a worker inside your session. You dispatch it, it runs without a terminal attached, and it does *not* report results back to a parent. **Agent view** (`claude agents`) is the single screen listing every background session across your projects: which are running, which are blocked waiting on you, which are done.

Three forms of "more than one Claude," kept distinct:
- **Subagents** (Module 8 so far): inside one session, report back, isolate verbose output.
- **Background sessions** (this step): separate sessions you dispatch and monitor from agent view.
- **`/loop` and tasks** (Module 9): time-driven polling inside one session.

`claude agents --cwd <path>` scopes the dashboard to one directory; `claude agents --json` prints the session list for scripting (v2.1.145).

> **STOP** -- Open a second terminal in the folder where you started Claude and run `claude agents`. The list will likely be empty (no background sessions yet) -- that's expected; you'll populate it next. Confirm the dashboard opens and you can read its layout.

### 8.14 Dispatch and monitor background sessions

Now create one. Two ways to start a background session:
- `claude --bg "<prompt>"` from the shell -- starts a fresh background session.
- `/bg` (or `/background`) inside an interactive session -- backgrounds *this* conversation; text after `/bg` is an extra instruction. Pressing `←` on an empty prompt does the same and jumps into agent view.

Manage them from the shell or the dashboard:
- `claude attach <id>` -- open it in your terminal; `←` on an empty prompt, `/exit`, or `Ctrl+C` twice detaches without stopping it.
- `claude logs <id>` -- print recent output for a quick status check.
- `claude respawn <id>` -- restart with the conversation intact (e.g., after a CC update); `--all` restarts all running sessions.
- `claude rm <id>` -- remove it from the list and delete the worktree that Claude created for it, when that is safe. It refuses when the worktree has uncommitted changes or unpushed commits. In agent view, `Ctrl+X` twice also deletes the session and its worktree, with any uncommitted changes.

Backgrounding carries the transcript plus `--mcp-config`, `--settings`, `--add-dir`, `--plugin-dir`, and the current permission mode. Running background commands, background subagents and `/loop` tasks carry over too. A running monitor stops, and a dynamic workflow continues only when Claude relaunches it. `/resume` lists background sessions alongside interactive ones, marked `bg` (v2.1.144).

> **STOP** -- Dispatch a small background task from a terminal in the folder where you started Claude (e.g., `claude --bg "list every route handler in workspace/nexus-gateway missing a logging call"`). Switch to your `claude agents` terminal and watch it appear and finish. If the row shows `Needs input`, press `Enter` on it and answer the prompt. When it is finished, use `claude attach <id>` to read the result. Then press `Ctrl+Z` to go back to your shell, and remove the session with `claude rm <id>`.

### 8.15 Background-session worktree isolation

A session that you start with `claude --bg` or from agent view moves into its own git worktree under `.claude/worktrees/` before it edits files, so parallel sessions can't clobber each other's work. A session that you move with `/bg` or `←` keeps editing the files where it already worked. In a folder without git, sessions edit the files in place, unless you wire a `WorktreeCreate` hook (Module 5).

**Start it in the program folder.** The worktree comes from the repository where you start the session, and the course repository ignores `workspace/`. From the course root:

```bash
cd workspace/nexus-gateway
claude --bg "<prompt>"
```

Commit your work first: a worktree does not contain uncommitted changes. In its worktree, Claude is told to commit the work, and to push the branch if the repository has a remote. If you do not want that, write "do not commit or push" in the prompt. The agents in the course root do not load in this session.

`worktree.bgIsolation` (v2.1.143) controls this:
- default -- a session from `claude --bg` or agent view creates a worktree before editing.
- `"none"` -- edit the working copy directly, no worktree.

```json
{ "worktree": { "bgIsolation": "none" } }
```

This setting goes in `.claude/settings.json` of the folder where you start the background session.

Use `"none"` only when worktrees are impractical or you run one background session at a time -- two sessions editing the same working copy can overwrite each other. (This is separate from `worktree.baseRef`, which sets *which ref* a worktree branches from -- see Module 10.)

> **STOP** -- Decide which isolation fits your workflow. For a single-author gateway project, the default worktree isolation is fine -- confirm you understand why `"none"` would be risky with two background sessions running at once.

### Checkpoint

Three specialized agents for your gateway. Routing, caching, and security -- each one focused on what it does best.

- [ ] `.claude/agents/router-agent.md` exists and responds when invoked
- [ ] `.claude/agents/cache-agent.md` exists and can query the cache database
- [ ] `.claude/agents/security-agent.md` exists and produces an audit report
- [ ] You successfully chained two subagents in sequence
- [ ] You ran a subagent in parallel or in the background
- [ ] You understand the frontmatter fields: name, description, tools, model
- [ ] The subagent files are in `.claude/agents/` in the folder where you started Claude
- [ ] Understand SendMessage replaces Agent resume parameter
- [ ] Tested `initialPrompt` frontmatter on an agent
- [ ] Know that agent `hooks:` / `mcpServers:` now fire in main-thread mode too
- [ ] Opened agent view with `claude agents` and can explain how a background session differs from a subagent
- [ ] Dispatched a background session (`claude --bg` or `/bg`), monitored it in agent view, and attached to read the result
- [ ] Understand background-session worktree isolation and when `worktree.bgIsolation: "none"` is risky
