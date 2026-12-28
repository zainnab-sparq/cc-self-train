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

In this module you create specialized AI agents that handle specific tasks within Sentinel.

> **New term this module uses:**
> - **Subagent** -- a separate, focused instance of Claude with its own context window, spawned to handle a specific task (code review, research, refactoring). Subagents keep heavy work out of your main conversation so your main context stays clean. You define them in `.claude/agents/`.
>
> See the [glossary](../../../GLOSSARY.md) for related terms.

**Module pacing override:** Subagents are structurally novel — the mental model (subagents report to a main conversation vs. agent teams that peer-communicate) is non-obvious even for experienced engineers. If your persona for this module would normally be Peer ("terse guidance, point to docs"), prefer Collaborator-style explanations here anyway: define each concept before using it, give one worked example per feature, and pause to verify the mental model is landing. Terseness in Module 8 is premature. Module 10 goes back to Peer/Launcher.

**Which folder?** The steps in this module assume that you started Claude in the course root (`cc-self-train`). Claude Code loads `.claude/agents/` and `.claude/settings.json` from that folder. Your program is in `workspace/sentinel/`, so the prompts name that path. If you started Claude inside the project folder, remove `workspace/sentinel/` from the paths.

### 8.1 What Are Subagents

<!-- guide-only -->
**Why this step:** Up to now, everything has happened in a single Claude conversation. Subagents let you spin up specialized Claude instances -- each with their own system prompt, tool access, and context window. Think of it as delegation: instead of doing everything yourself, you assign specific jobs to specialists. This keeps your main conversation clean and lets you parallelize work.
<!-- /guide-only -->

Ask Claude what subagents are and when you should use them instead of the main conversation.

Try something like:

```
What are Claude Code subagents? How are they different from this main conversation, and when should I use one?
```

Key points: subagents run in their own context window with a custom system prompt and specific tool access. They keep verbose output out of your main conversation. A subagent can spawn its own subagents, up to three layers below the main conversation. If its `tools` list leaves out `Agent`, it cannot.

### 8.2 Create the Analyzer Agent

Ask Claude to create a specialized analyzer agent. Describe its role -- deep code analysis, running the scanner, evaluating whether issues are true or false positives, and suggesting fixes. Tell Claude to give it no Write or Edit tool, since it must find issues, not fix them. It needs Bash to run the scanner, and Bash can still change files, so check the Bash commands that it runs. Suggest using the `sonnet` model to save tokens.

Try something like:

```
Create an analyzer agent at .claude/agents/analyzer-agent.md. It should be a deep analysis specialist for my project in workspace/sentinel -- runs the scanner, evaluates each issue for true/false positive, assesses severity, and suggests fixes. Give it only Read, Grep, Glob, and Bash tools (no Write). Use model: sonnet.
```

On macOS, Linux and WSL, an agent that has Bash searches with `grep` and `find` through Bash, so you will see Bash calls instead of Grep calls.

**STOP -- What you just did:** You created a specialized analyzer agent with limited tool access (Read, Grep, Glob, Bash -- no Write or Edit). This is intentional: the analyzer agent should *find* issues, not *fix* them. Without Write and Edit the agent has fewer ways to change files, but Bash can still change them. For a read-only agent, leave out Bash too. The `model: sonnet` setting means this agent uses a cheaper model -- since analysis does not require the most powerful model, this saves tokens.

**Engineering value:**
- *Entry-level:* Subagents are specialists — instead of one generalist trying to do everything, you have focused experts that each do one thing well.
- *Mid-level:* Model selection matters for cost. A small, frequent task such as a lint scan does not need your most capable model. Set `model: haiku` for it, and keep the larger models for work that needs stronger reasoning.
- *Senior+:* This is the microservices pattern applied to AI: decompose a monolithic conversation into specialized, independently scalable agents with defined interfaces and resource constraints.

**No restart needed.** New agents load within a few seconds — just invoke them. If Claude cannot find your agent, restart Claude Code.

Shall we create the test writer agent next?

### 8.3 Create the Test Writer Agent

Now create a test writer agent. This one needs Write and Edit tools since it creates test files. Describe its job -- read source files, identify public functions, generate comprehensive tests, run them, and fix failures.

Try something like:

```
Create a test writer agent at .claude/agents/test-writer-agent.md. It should read source files in workspace/sentinel/src/, identify all public functions, generate tests covering happy paths, edge cases, and error cases, then run them and fix any failures. Give it Read, Write, Edit, Bash, Grep, and Glob tools. Use model: sonnet. It should follow the conventions in workspace/sentinel/.claude/rules/tests.md.
```

### 8.4 Create the Reporter Agent

Finally, create a reporter agent. Since formatting is a simpler task, this one can use `model: haiku` to save tokens. Describe its job -- gather analysis data and format it as text, JSON, or HTML.

Try something like:

```
Create a reporter agent at .claude/agents/reporter-agent.md. It should gather analysis data for workspace/sentinel and format it as text, JSON, or HTML reports. HTML reports should include summary metrics, issue distribution tables, and severity color coding. Save to workspace/sentinel/reports/. Use model: haiku since formatting doesn't need the most powerful model. Give it Read, Write, Bash, and Glob tools.
```

**STOP -- What you just did:** You created three agents with deliberately different configurations. The analyzer has no Write or Edit tool and uses sonnet. The test writer has write tools (it needs to create test files) and uses sonnet. The reporter uses haiku because formatting is a simpler task. This is the key design principle for subagents: match the model and tools to the job. Expensive models for hard reasoning, cheap models for mechanical work.

**Quick check before continuing:**
- [ ] `.claude/agents/` has three agent files: analyzer, test-writer, reporter
- [ ] Each agent has different tool access appropriate to its role
- [ ] You understand why different agents use different models

### 8.5 Understand Frontmatter Options

Ask Claude to walk you through all the available frontmatter fields for subagents.

Try something like:

```
What frontmatter fields can I use in subagent files? Walk me through name, description, tools, disallowedTools, model, permissionMode, skills, hooks, maxTurns, mcpServers, and memory.
```

Two additional frontmatter fields worth knowing: `isolation: worktree` runs the agent in its own git worktree so its changes stay isolated from your working tree, and `background: true` keeps the agent in the background even when Claude asks to wait for it. The worktree is a new checkout of the git repository of the folder where you started Claude. It does not contain uncommitted work. If the repository has a remote, it starts from the default branch on the remote, so it does not contain unpushed commits. The course repository ignores `workspace/`, so to use `isolation: worktree` for your program, start Claude in `workspace/sentinel`.

To check that an agent loaded, type `@` in the prompt and look for its name, or ask Claude to list its subagents. `claude agents` opens the dashboard for background sessions (section 8.13).

**What about agents that talk to each other?** By default, a subagent reports back to whoever started it, which is usually your main conversation. In Module 10 you will learn about **agent teams**, which are designed for work in which the members share a task list and send messages to each other. Subagents are for focused delegation; agent teams are for collaborative parallel work.

### 8.6 Chain Agents

<!-- guide-only -->
**Why this step:** Chaining is when the output of one agent feeds into the input of the next. This is a pipeline pattern -- the analyzer finds problems, then the test writer generates tests for exactly those problems. Neither agent needs to know about the other; Claude orchestrates the handoff in your main conversation.
<!-- /guide-only -->

Ask Claude to chain the two agents -- have the analyzer find issues first, then pass those findings to the test writer to generate targeted tests.

Try something like:

```
Use the analyzer-agent to analyze workspace/sentinel/src/rules/. Then use the test-writer-agent to generate tests for any files the analyzer flagged.
```

Claude will run the analyzer agent first, receive its findings, then pass relevant context to the test writer agent. This is **chaining**: the output of one agent feeds into the next.

**STOP -- What you just did:** You chained two subagents -- the analyzer found issues, and the test writer generated tests targeting those specific issues. This pipeline pattern is how you build complex workflows from simple, focused agents. In real projects, you might chain: analyzer -> fixer -> reviewer, or scanner -> reporter -> notifier.

Want to try running agents in parallel?

### 8.7 Run Agents in Parallel and Background

Ask Claude to fan out analysis across multiple directories using parallel subagents. Tell it to run them in the background so you can keep working.

Try something like:

```
In parallel, use separate subagents to analyze workspace/sentinel/src/scanner/, workspace/sentinel/src/rules/, and workspace/sentinel/src/reporters/ for code quality. Run them in the background so I can keep working.
```

Subagents start in the background by default, so you can keep typing. If an agent needs permission, the prompt appears in your main session and names the agent. Use `/tasks` to see running background tasks: select one and press `x` to stop it. To stop all background subagents, press `Ctrl+X Ctrl+K` twice within 3 seconds. (`Ctrl+B` moves a running Bash command, or a subagent that Claude waits for, to the background.)

**STOP -- What you just did:** You ran three subagents in parallel, each analyzing a different directory simultaneously. This is the key advantage of subagents for large codebases -- instead of analyzing directories one by one, you fan out the work. Background mode lets you continue working in your main conversation while agents crunch away. You will use this pattern whenever you have independent tasks that can run concurrently.

**Engineering value:**
- *Entry-level:* Running agents in parallel means a full code review (scanner + rules + reporters) takes the same time as one scan, not three.
- *Mid-level:* Chaining agents creates automated review pipelines: find issues → suggest fixes → verify fixes. This is the same find-fix-verify pattern used in CI/CD.

How about we try resuming a completed subagent?

### 8.8 Resume a Subagent

After a subagent completes, you can resume it to continue its work. Try extending the analyzer agent's previous run:

Try something like:

```
Continue the analyzer-agent from the previous analysis and now also check for security issues in the same files.
```

Claude resumes the agent with its full conversation history intact.

### 8.9 SendMessage & Agent Frontmatter

Breaking change and new capabilities for subagents:

**`resume` parameter removed** (v2.1.77) — the Agent tool no longer accepts `resume`. Use `SendMessage({to: agentId})` to continue a previously spawned agent. `SendMessage` resumes a completed agent in the background. An agent that you stopped yourself does not resume this way.

**`model` parameter restored** (v2.1.72) — per-invocation model overrides on the Agent tool work again. Full model IDs (e.g., `claude-opus-5-5`) are now accepted in agent frontmatter `model:` field (v2.1.74).

**New agent frontmatter fields** (v2.1.78) — plugin-shipped agents support `effort`, `maxTurns`, and `disallowedTools` in frontmatter.

**Partial results preserved** (v2.1.76) — killing a background agent now preserves its partial results in the conversation context instead of losing them.

Update any agents that use `resume` to use `SendMessage` instead.

### 8.10 Agent Auto-Start with `initialPrompt`

Agents can now declare `initialPrompt` in their frontmatter to auto-submit a first turn when they run as the main agent of a session. Instead of waiting for instructions, the session starts working immediately. The field has no effect when Claude spawns the agent as a subagent.

Try adding `initialPrompt` to one of your existing agents. For example, add `initialPrompt: "Analyze workspace/sentinel/src/ and report the issues by severity"` to your analyzer agent's frontmatter. Then open a second terminal in the folder where you started Claude and run `claude --agent analyzer-agent` (the name after `--agent` is the `name` in the frontmatter). With `initialPrompt`, the session starts its first turn without you having to type anything. Without it, the session waits. Type `/exit` when you are done.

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

> **STOP** -- Dispatch a small background task from a terminal in the folder where you started Claude (e.g., `claude --bg "list every analyzer rule in workspace/sentinel missing a test"`). Switch to your `claude agents` terminal and watch it appear and finish. If the row shows `Needs input`, press `Enter` on it and answer the prompt. When it is finished, use `claude attach <id>` to read the result. Then press `Ctrl+Z` to go back to your shell, and remove the session with `claude rm <id>`.

### 8.15 Background-session worktree isolation

A session that you start with `claude --bg` or from agent view moves into its own git worktree under `.claude/worktrees/` before it edits files, so parallel sessions can't clobber each other's work. A session that you move with `/bg` or `←` keeps editing the files where it already worked. In a folder without git, sessions edit the files in place, unless you wire a `WorktreeCreate` hook (Module 5).

**Start it in the program folder.** The worktree comes from the repository where you start the session, and the course repository ignores `workspace/`. From the course root:

```bash
cd workspace/sentinel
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

> **STOP** -- Decide which isolation fits your workflow. For a single-author analyzer project, the default worktree isolation is fine -- confirm you understand why `"none"` would be risky with two background sessions running at once.

### Checkpoint

Three agents that decompose your analyzer's workflow. Chain them for pipelines, parallel them for speed.

- [ ] `.claude/agents/` directory has analyzer-agent.md, test-writer-agent.md, reporter-agent.md
- [ ] Each agent has appropriate frontmatter (name, description, tools, model)
- [ ] You chained analyzer -> test-writer successfully
- [ ] You ran agents in parallel or background
- [ ] You resumed a completed agent to continue its work
- [ ] You understand when to use subagents vs the main conversation
- [ ] Understand SendMessage replaces Agent resume parameter
- [ ] Tested `initialPrompt` frontmatter on an agent
- [ ] Know that agent `hooks:` / `mcpServers:` now fire in main-thread mode too
- [ ] Opened agent view with `claude agents` and can explain how a background session differs from a subagent
- [ ] Dispatched a background session (`claude --bg` or `/bg`), monitored it in agent view, and attached to read the result
- [ ] Understand background-session worktree isolation and when `worktree.bgIsolation: "none"` is risky
