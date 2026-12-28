# Module 8 -- Subagents

<!-- progress:start -->
**Progress:** Module 8 of 10 `[████████░░]` 80%

**Estimated time:** ~60-90 min
<!-- progress:end -->

<details>
<summary>What you’ll use in this module</summary>

**CC features:** `.claude/agents/`, subagent frontmatter, chaining, parallel,
background, resuming, `claude agents` CLI

**Persona -- Peer:** Terse guidance, point to docs, let them debug first. "Your call", "What would you do here?"

</details>

> **New term this module uses:**
> - **Subagent** -- a separate, focused instance of Claude with its own context window, spawned to handle a specific task (code review, research, refactoring). Subagents keep heavy work out of your main conversation so your main context stays clean. You define them in `.claude/agents/`.
>
> See the [glossary](../../../GLOSSARY.md) for related terms.

**Module pacing override:** Subagents are structurally novel — the mental model (subagents report to a main conversation vs. agent teams that peer-communicate) is non-obvious even for experienced engineers. If your persona for this module would normally be Peer ("terse guidance, point to docs"), prefer Collaborator-style explanations here anyway: define each concept before using it, give one worked example per feature, and pause to verify the mental model is landing. Terseness in Module 8 is premature. Module 10 goes back to Peer/Launcher.

**Which folder?** The steps in this module assume that you started Claude in the course root (`cc-self-train`). Claude Code loads `.claude/agents/` and `.claude/settings.json` from that folder. Your program is in `workspace/forge-toolkit/`, so the prompts name that path. If you started Claude inside the project folder, remove `workspace/forge-toolkit/` from the paths.

### 8.1 What Are Subagents

<!-- guide-only -->
**Why this step:** Up to now, your main Claude session does everything -- planning, coding, testing, searching. Subagents let you delegate specialized tasks to focused assistants that have their own context windows and tool restrictions. This keeps your main conversation clean and lets you route tasks to cheaper, faster models (like Haiku for search) while reserving the more capable model for complex work.
<!-- /guide-only -->

Subagents are specialized AI assistants with their own context windows, system
prompts, tool access, and permissions. When Claude encounters a task matching
a subagent's description, it delegates to that subagent. The subagent works
independently and returns results.

Benefits:
- **Preserve context:** heavy work stays out of your main conversation
- **Enforce constraints:** limit which tools a subagent can use
- **Specialize behavior:** focused system prompts for specific domains
- **Control costs:** route tasks to faster, cheaper models

### 8.2 Create the Agents Directory

```
! mkdir -p .claude/agents
```

### 8.3 Create: search-agent

Describe your search agent to Claude. It should be a specialist that parses queries, searches across all data types, ranks results by relevance, and suggests alternatives when nothing matches. Since search is a focused task, use a fast, cheap model.

"Create a search-agent in .claude/agents/search-agent.md. It should be a search specialist for my toolkit in workspace/forge-toolkit that parses queries, searches all data types, ranks results by relevance (exact title matches first, then tags, then body text), and suggests related searches if no results. Use model: haiku and restrict tools to Read, Grep, Glob, and Bash."

On macOS, Linux and WSL, an agent that has Bash searches with `grep` and `find` through Bash, so you will see Bash calls instead of Grep calls.

### 8.4 Create: format-agent

Create a format conversion agent. Describe the formats you want it to handle and what "good output" looks like for each one.

"Create a format-agent in .claude/agents/format-agent.md. It should convert the forge items in workspace/forge-toolkit to Markdown, JSON, HTML, or CSV with proper formatting for each output type. It should handle edge cases like special characters and report a summary of what it exported. Use model: haiku and restrict tools to Read, Write, and Bash."

**STOP -- What you just did:** You created two subagents with different models and tool sets. The search-agent uses Haiku (fast, cheap) because search is a focused task that does not require complex reasoning. The format-agent also uses Haiku because format conversion is mechanical. By choosing the right model for each agent, you control both cost and speed. You will use this pattern whenever a task is well-defined enough that a smaller model can handle it.

**Engineering value:**
- *Entry-level:* Subagents are specialists — instead of one generalist trying to do everything, you have focused experts that each do one thing well.
- *Mid-level:* Model selection matters for cost. A small, frequent task such as a lint scan does not need your most capable model. Set `model: haiku` for it, and keep the larger models for work that needs stronger reasoning.
- *Senior+:* This is the microservices pattern applied to AI: decompose a monolithic conversation into specialized, independently scalable agents with defined interfaces and resource constraints.

**No restart needed.** New agents load within a few seconds — just invoke them. If Claude cannot find your agent, restart Claude Code.

Shall we create a review agent with read-only permissions?

### 8.5 Create: review-agent

Create a review agent for quality-checking your knowledge base. This one needs better reasoning than search or format conversion, so use a more capable model. And since a reviewer should never modify anything, make it read-only.

"Create a review-agent in .claude/agents/review-agent.md. It should check the items in workspace/forge-toolkit for completeness, clarity, tag consistency, and duplicates, then score them (Good/Needs Improvement/Poor) with specific suggestions. Use model: sonnet, permissionMode: plan (read-only), and restrict tools to Read, Grep, and Glob."

Note `permissionMode: plan` -- this agent can only read and analyze, never modify files. This works when your main session is in manual mode. In `auto` or `acceptEdits` mode, the agent runs in the mode of your main session, and only its `tools` list keeps it read-only.

**STOP -- What you just did:** You created a review agent with `permissionMode: plan`, which means it can only *read* and *analyze* -- it cannot write files or run commands that modify anything. This is the principle of least privilege applied to AI agents: give each agent only the permissions it needs. A reviewer should never accidentally edit the code it is reviewing.

**Quick check before continuing:**
- [ ] Three agent files exist in `.claude/agents/`
- [ ] search-agent and format-agent use `model: haiku`
- [ ] review-agent uses `model: sonnet` and `permissionMode: plan`
- [ ] Each agent has a focused description and restricted tool list

### 8.6 Subagent Frontmatter Reference

| Field | Required | Description |
|-------|---------|-------------|
| `name` | Yes | Unique identifier (lowercase, hyphens) |
| `description` | Yes | When Claude should use this agent |
| `tools` | No | Tools the agent can use (inherits all if omitted) |
| `disallowedTools` | No | Tools to explicitly deny |
| `model` | No | `sonnet`, `opus`, `haiku`, `fable`, a full model ID, or `inherit`. If omitted, the agent normally uses the model of your main conversation |
| `permissionMode` | No | `default`, `acceptEdits`, `auto`, `dontAsk`, `bypassPermissions`, `plan` |
| `skills` | No | Skills to preload into the agent's context |
| `hooks` | No | Lifecycle hooks scoped to this agent |
| `maxTurns` | No | Maximum number of agentic turns before the subagent stops |
| `mcpServers` | No | MCP servers available to this subagent (named reference or inline config) |
| `memory` | No | Persistent memory scope: `user`, `project`, or `local`. Enables cross-session learning |
| `isolation` | No | Set to `worktree` to run the agent in its own git worktree. Changes stay isolated from your working tree |
| `background` | No | Set to `true` to keep the agent in the background even when Claude asks to wait for it. Subagents already start in the background by default |

The worktree is a new checkout of the git repository of the folder where you started Claude. It does not contain uncommitted work. If the repository has a remote, it starts from the default branch on the remote, so it does not contain unpushed commits. The course repository ignores `workspace/`, so to use `isolation: worktree` for your program, start Claude in `workspace/forge-toolkit`.

To check that an agent loaded, type `@` in the prompt and look for its name, or ask Claude to list its subagents. `claude agents` opens the dashboard for background sessions (section 8.13).

**What about agents that talk to each other?** By default, a subagent reports back to whoever started it, which is usually your main conversation. In Module 10 you will learn about **agent teams**, which are designed for work in which the members share a task list and send messages to each other. Subagents are for focused delegation; agent teams are for collaborative parallel work.

### 8.7 Invoke Subagents

Try invoking your subagents. You can be explicit about which agent to use, or just describe a task and let Claude decide whether to delegate.

Explicit invocation:

"Use the search-agent to find all items in workspace/forge-toolkit tagged with 'reference'"

"Use the format-agent to export all notes as Markdown to workspace/forge-toolkit/exports/notes.md"

Automatic delegation -- just describe what you want and see if Claude routes it:

"Find items related to API design in my knowledge base in workspace/forge-toolkit"

Claude may route this to the search-agent on its own, based on the agent's description.

<!-- guide-only -->
**Why this step:** Subagents can be invoked explicitly ("Use the search-agent to...") or automatically by Claude when the task matches the agent's description. Automatic delegation is powerful but requires good descriptions in your agent frontmatter -- Claude uses the description to decide when to delegate.
<!-- /guide-only -->

Want to learn how to chain and parallelize agents?

### 8.8 Patterns: Chain, Parallel, Resume

**Chaining:** Connect agents in sequence -- the output of one feeds into the next:

"Use the search-agent to find all poorly-tagged items, then use the review-agent to suggest better tags for each one."

**Parallel (background):** Subagents start in the background by default, so you can start another task while one works:

"Use the review-agent to review all my notes in workspace/forge-toolkit"

While it runs, ask for another:

"Use the format-agent to export all bookmarks as HTML to workspace/forge-toolkit/exports/bookmarks.html"

Both agents work simultaneously. If an agent needs permission, the prompt appears in your main session and names the agent. Use `/tasks` to see running background tasks: select one and press `x` to stop it. To stop all background subagents, press `Ctrl+X Ctrl+K` twice within 3 seconds. (`Ctrl+B` moves a running Bash command, or a subagent that Claude waits for, to the background.)

**Resuming:** After an agent completes, continue its work:

"Continue that review and now also check snippets for quality"

Claude resumes the previous agent with its full context preserved.

**STOP -- What you just did:** You practiced three subagent patterns: chaining (output of one feeds into the next), parallel (multiple agents working simultaneously in the background), and resuming (continuing a completed agent's work). These patterns compose -- you can chain two agents, run others in parallel, and resume whichever finishes first. In real projects, you will use chaining for pipelines (search then format), parallel for independent tasks (review notes while exporting bookmarks), and resuming for iterative refinement.

**Engineering value:**
- *Entry-level:* Running agents in parallel means a full check of your toolkit (search + review + export) takes the same time as one scan, not three.
- *Mid-level:* Chaining agents creates automated review pipelines: find issues → suggest fixes → verify fixes. This is the same find-fix-verify pattern used in CI/CD.

### 8.9 SendMessage & Agent Frontmatter

Breaking change and new capabilities for subagents:

**`resume` parameter removed** (v2.1.77) — the Agent tool no longer accepts `resume`. Use `SendMessage({to: agentId})` to continue a previously spawned agent. `SendMessage` resumes a completed agent in the background. An agent that you stopped yourself does not resume this way.

**`model` parameter restored** (v2.1.72) — per-invocation model overrides on the Agent tool work again. Full model IDs (e.g., `claude-opus-5-5`) are now accepted in agent frontmatter `model:` field (v2.1.74).

**New agent frontmatter fields** (v2.1.78) — plugin-shipped agents support `effort`, `maxTurns`, and `disallowedTools` in frontmatter.

**Partial results preserved** (v2.1.76) — killing a background agent now preserves its partial results in the conversation context instead of losing them.

Update any agents that use `resume` to use `SendMessage` instead.

### 8.10 Agent Auto-Start with `initialPrompt`

Agents can now declare `initialPrompt` in their frontmatter to auto-submit a first turn when they run as the main agent of a session. Instead of waiting for instructions, the session starts working immediately. The field has no effect when Claude spawns the agent as a subagent.

Try adding `initialPrompt` to one of your existing agents. For example, add `initialPrompt: "Find the items in workspace/forge-toolkit that have no tags and list them"` to your search agent's frontmatter. Then open a second terminal in the folder where you started Claude and run `claude --agent search-agent` (the name after `--agent` is the `name` in the frontmatter). With `initialPrompt`, the session starts its first turn without you having to type anything. Without it, the session waits. Type `/exit` when you are done.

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

> **STOP** -- Dispatch a small background task from a terminal in the folder where you started Claude (e.g., `claude --bg "list every TODO comment in workspace/forge-toolkit"`). Switch to your `claude agents` terminal and watch it appear and finish. If the row shows `Needs input`, press `Enter` on it and answer the prompt. When it is finished, use `claude attach <id>` to read the result. Then press `Ctrl+Z` to go back to your shell, and remove the session with `claude rm <id>`.

### 8.15 Background-session worktree isolation

A session that you start with `claude --bg` or from agent view moves into its own git worktree under `.claude/worktrees/` before it edits files, so parallel sessions can't clobber each other's work. A session that you move with `/bg` or `←` keeps editing the files where it already worked. In a folder without git, sessions edit the files in place, unless you wire a `WorktreeCreate` hook (Module 5).

**Start it in the program folder.** The worktree comes from the repository where you start the session, and the course repository ignores `workspace/`. From the course root:

```bash
cd workspace/forge-toolkit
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

> **STOP** -- Decide which isolation fits your workflow. For a solo dev toolkit, the default worktree isolation is fine -- confirm you understand why `"none"` would be risky with two background sessions running at once.

### Checkpoint

Three agents that know your toolkit inside and out. Chain them, parallel them, resume them -- they are yours to orchestrate.

- [ ] `.claude/agents/` contains `search-agent.md`, `format-agent.md`, `review-agent.md`
- [ ] Each agent has correct frontmatter (name, description, tools, model)
- [ ] You invoked each agent manually and it produced results
- [ ] You chained two agents (search then format, or search then review)
- [ ] You started another task while an agent worked in the background
- [ ] You resumed a completed agent to continue its work
- [ ] Understand SendMessage replaces Agent resume parameter
- [ ] Tested `initialPrompt` frontmatter on an agent
- [ ] Know that agent `hooks:` / `mcpServers:` now fire in main-thread mode too
- [ ] Opened agent view with `claude agents` and can explain how a background session differs from a subagent
- [ ] Dispatched a background session (`claude --bg` or `/bg`), monitored it in agent view, and attached to read the result
- [ ] Understand background-session worktree isolation and when `worktree.bgIsolation: "none"` is risky
