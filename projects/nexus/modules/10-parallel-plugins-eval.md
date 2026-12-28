# Module 10 -- Parallel Dev, Plugins & Evaluation

<!-- progress:start -->
**Progress:** Module 10 of 10 `[██████████]` 100%

**Estimated time:** ~90-120 min
<!-- progress:end -->

<details>
<summary>What you’ll use in this module</summary>

**CC features:** Worktrees, agent teams (experimental), plugins, eval, PermissionRequest hooks, continuous learning

**Persona -- Launcher:** State the goal, step back. Only help if stuck after multiple tries. "You've got this", "Go build it."

</details>

<!-- guide-only -->
**Why this step:** Until now, you have worked on one feature at a time. Git worktrees create separate working directories that share the same repository, so you can have two Claude Code instances building two features simultaneously. This is how teams work on multiple features in parallel without merge conflicts blocking progress.
<!-- /guide-only -->

> **New terms this module uses:**
> - **Worktree** -- a Git feature that lets you check out multiple branches in separate directories at the same time. Great for running parallel experiments without stashing and switching.
> - **Plugin (Claude Code)** -- a bundled set of extensions (skills, hooks, agents, MCP servers) that others can install in their projects. Installed with `/plugin`.
> - **Evaluation framework** -- a setup for running your agents/skills against a fixed set of inputs to measure quality over time. Like unit tests, but for AI behavior.
>
> See the [glossary](../../../GLOSSARY.md) for related terms.

**Which folder?** The steps in this module assume that you started Claude in the course root (`cc-self-train`). Claude Code loads `.claude/settings.json`, `.claude/skills/` and `.claude/agents/` from that folder. Your program is in `workspace/nexus-gateway/` and has its own git repository, so the commands and prompts name that path. If you started Claude inside the project folder, remove `workspace/nexus-gateway/` from the paths. In the git commands, remove the complete `-C workspace/nexus-gateway`. Where a command starts with `cd workspace/nexus-gateway &&`, remove that part.

### 10.1 Git Worktrees for Parallel Development

Git worktrees give you multiple working directories for the same repo, enabling two Claude Code instances on different features simultaneously. Create two worktrees manually or use the `--worktree` (`-w`) shortcut.

Commit your work in the program first: a worktree has only committed files. `git -C workspace/nexus-gateway` runs git in the repository of your program, and the `../` path starts at that folder.

Manual approach: `-b` creates the branch at the same time as the worktree. Run the commands one at a time:

```
! git -C workspace/nexus-gateway worktree add -b feature/metrics ../nexus-gateway-metrics
```

```
! git -C workspace/nexus-gateway worktree add -b feature/websocket ../nexus-gateway-websocket
```

The new folders are `workspace/nexus-gateway-metrics` and `workspace/nexus-gateway-websocket`.

**Or use the shortcut.** Claude Code can make the worktree itself. Run it in a second terminal, in the program folder. In the course root it makes a worktree of the course.

```
cd workspace/nexus-gateway
claude -w my-feature
```

This creates `.claude/worktrees/my-feature/` in the program folder, on the branch `worktree-my-feature`. If you never started Claude in that folder, run `claude` there once and accept the trust dialog. Add `.claude/worktrees/` to the `.gitignore` of the program. When you exit, Claude Code removes a worktree without changes, or asks if you want to keep it. If you choose to remove it, its branch and all work in it are deleted. The next steps use the two manual worktrees.

To copy ignored files such as `.env` into the worktrees that Claude Code creates, list them in a `.worktreeinclude` file in the root of the program. A file that `.gitignore` does not cover is not copied. Use a `WorktreeCreate` hook only to replace how a worktree is created: the hook must create the directory itself and return its path.

### 10.2 Multiple CC Instances with Shared Tasks

Open two terminals in the course root, with shared tasks:
- **Terminal 1:** `cd workspace/nexus-gateway-metrics && CLAUDE_CODE_ENABLE_TODO_TOOLS=1 CLAUDE_CODE_TASK_LIST_ID=nexus-parallel claude`
- **Terminal 2:** `cd workspace/nexus-gateway-websocket && CLAUDE_CODE_ENABLE_TODO_TOOLS=1 CLAUDE_CODE_TASK_LIST_ID=nexus-parallel claude`

Models newer than Opus 4.7, Sonnet 4.6 and Haiku 4.5 have the task tools only with `CLAUDE_CODE_ENABLE_TODO_TOOLS=1`. Set both variables in both terminals. In PowerShell, set each variable first, for example `$env:CLAUDE_CODE_ENABLE_TODO_TOOLS = "1"`, and then run `claude`.

Start each session in its worktree folder. Claude Code loads the `.claude/` files of that folder, so the skills, agents and hooks of the course root are not active there. The worktree has the committed files of your program, with its `CLAUDE.md` and rules. It has no installed dependencies and no ignored files. If your program needs dependencies, first ask Claude to install them there.

In Terminal 1, describe the metrics feature and ask Claude to create tasks for it:

```
I want to add a metrics system to the gateway. Create tasks for: a request counter per route, a response time histogram, a /metrics endpoint, and tests for metrics collection. Start on the first task.
```

In Terminal 2, describe the websocket feature:

```
I want to add websocket support to the gateway. Create tasks for: websocket upgrade handling in the router, proxying websocket connections to upstreams, websocket health checks, and tests. Start on the first task.
```

Both instances share the task list. When one completes a task, the other sees the update. This is the parallel development workflow.

**STOP -- What you just did:** You ran two Claude Code instances simultaneously, each building a different feature in its own worktree, while sharing a task list. This is the most advanced development pattern in Claude Code: parallel autonomous development with coordination. In a real team setting, each worktree could be a different developer's Claude instance, all contributing to the same backlog.

**Quick check before continuing:**
- [ ] Two worktrees exist (nexus-gateway-metrics and nexus-gateway-websocket)
- [ ] Two Claude Code instances are running with `CLAUDE_CODE_TASK_LIST_ID=nexus-parallel`
- [ ] Tasks created in one terminal appear in the other
- [ ] Both instances are making progress on their respective features

**Remove the worktrees** when both features are finished. Commit in each worktree and in `workspace/nexus-gateway`, close both worktree sessions, and check that `workspace/nexus-gateway` is on your main branch. Then merge the branches and remove the folders. Run the commands one at a time. If a merge has a conflict, ask Claude to resolve it with you before you continue:

```
! git -C workspace/nexus-gateway merge feature/metrics
```

```
! git -C workspace/nexus-gateway merge feature/websocket
```

```
! git -C workspace/nexus-gateway worktree remove ../nexus-gateway-metrics
```

```
! git -C workspace/nexus-gateway worktree remove ../nexus-gateway-websocket
```

Then delete the merged branches:

```
! git -C workspace/nexus-gateway branch -d feature/metrics feature/websocket
```

If you kept the worktree `my-feature`, merge its work first if you want to keep it. Then remove it with `! git -C workspace/nexus-gateway worktree remove .claude/worktrees/my-feature`, and delete its branch with `! git -C workspace/nexus-gateway branch -d worktree-my-feature`. If you do not want its work, git can refuse both commands. Then use `worktree remove --force` and `branch -D` in them. They delete the work permanently.

### 10.3 Agent Teams

Agent teams are experimental. Enable them:

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

Add this `env` block to `.claude/settings.local.json` in the folder where you started Claude. If the file has other settings, keep them. Then restart Claude Code there: `CLAUDE_CODE_ENABLE_TODO_TOOLS=1 claude`. In PowerShell, run `$env:CLAUDE_CODE_ENABLE_TODO_TOOLS = "1"` first, and then `claude`. `CLAUDE_CODE_ENABLE_TODO_TOOLS=1` gives the team a shared task list on current models. Without it, teammates coordinate by messages only. By default, teammates run inside your terminal. If you set them to open in split panes (tmux or iTerm2), a variable from the shell does not reach them. Then start with `claude --settings '{"env":{"CLAUDE_CODE_ENABLE_TODO_TOOLS":"1"}}'` instead. It sets the variable for your session and for the teammates. Each teammate is a separate Claude instance, so a team uses many more tokens than one session.

Tell Claude to create a team:

```
Create an agent team for the gateway in workspace/nexus-gateway. One teammate builds a health dashboard endpoint, another adds request logging middleware, and a third writes load tests. They share a task list and coordinate.
```

Watch the team work: Claude spawns teammates, assigns tasks, and they message each other directly. This automates the manual `CLAUDE_CODE_TASK_LIST_ID` pattern from 10.2. Use the up and down arrow keys in the agent panel to select a teammate, then press Enter to open it. In split panes, switch to the pane of the teammate.

Agent Teams also works on Bedrock, Vertex, and Foundry API providers -- not just the direct Anthropic API.

**Subagents vs agent teams:** By default, a subagent reports to whoever started it. Agent teams are designed for work in which the members send messages to each other and share tasks. Use subagents for focused delegation, agent teams for collaborative parallel work.

**STOP -- What you just did:** You used agent teams to automate multi-instance coordination. Instead of managing separate terminals with a shared `CLAUDE_CODE_TASK_LIST_ID`, Claude handled the orchestration -- creating teammates, assigning work, and letting them communicate. This is experimental: no session resume for teams, no nested teams, and best suited for tasks with genuine interdependencies.

**Remove it:** ask Claude to shut down the teammates. Then delete the `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` line from `.claude/settings.local.json` (or the complete `env` block, if it has nothing else) and restart Claude Code. While the variable is set, Claude can start teammates also when you did not ask for a team.

### 10.4 Create a Plugin -- "gateway-plugin"

<!-- guide-only -->
**Why this step:** Everything you have built -- skills, agents, hooks -- lives inside your project's `.claude/` directory. A plugin packages all of that into a portable bundle that can be shared, versioned, and reused across projects. If you build another gateway next month, you bring the plugin instead of recreating everything from scratch.
<!-- /guide-only -->

Ask Claude to bundle your skills, agents, and hooks into a distributable plugin. Describe what you want packaged.

```
Package the skills and agents that we built, and the hooks that are in .claude/settings.json now, into a plugin called gateway-plugin in workspace/gateway-plugin. Leave out the skills and scripts that came with the course, and the five course hooks that run welcome.js, check-updates.js, learner-context.js, learner-streak-check.js and observe-interaction.js. Create the plugin directory structure with a .claude-plugin/plugin.json, copy the skills and agents from .claude/, and put the hook configuration in hooks/hooks.json. Copy the scripts of these hooks from .claude/hooks/ and .claude/scripts/ into scripts/ in the plugin and use ${CLAUDE_PLUGIN_ROOT} for their paths in hooks/hooks.json. Do not change or delete the originals. Version 1.0.0.
```

Claude will create the plugin structure with `.claude-plugin/plugin.json`, a `skills/` directory, an `agents/` directory, a `hooks/hooks.json` file, and a `scripts/` directory for the hook scripts. The hooks are your own hooks from Modules 5, 7 and 9. A plugin ignores `hooks`, `mcpServers`, `permissionMode` and `initialPrompt` in the frontmatter of its agents. An agent that uses these fields works differently inside the plugin, so keep the original in `.claude/agents/`.

You can share a plugin as a folder or a `.zip` file, or list it in a marketplace. A marketplace entry can point to a git repository or an npm package.

Test it in a second terminal, in the course root: `claude --plugin-dir ./workspace/gateway-plugin`. Then try `/gateway-plugin:add-route` and `/gateway-plugin:status-report`. Skills appear with the namespace prefix.

**The hooks run two times in this test.** Hooks have no namespace. A hook that is in your project settings and also in the plugin runs once from each place, so a prompt-based hook makes two model calls. This is normal here. The plugin loads only in a session that you start with `--plugin-dir`, so close this session when the test is done. If you install the plugin for permanent use later, delete the copied hooks from `.claude/settings.json` and leave the course hooks there.

**STOP -- What you just did:** You packaged your skills, agents, and hooks into a distributable plugin. Notice the namespace prefix (`/gateway-plugin:add-route`) -- this prevents naming collisions when multiple plugins are loaded. The plugin is a self-contained directory that anyone can use with `--plugin-dir`. You have gone from "tools that help me" to "tools I can share."

Ready to build an evaluation and scoring system?

### 10.5 Evaluation -- Test Specs and Scoring

<!-- guide-only -->
**Why this step:** Evaluation is how you measure Claude's work against objective criteria. Instead of manually checking "does the gateway work?", you define test specs with pass/fail criteria and a scoring system. This pattern is essential for CI/CD pipelines where Claude runs headlessly via `claude -p` and you need automated quality assessment.
<!-- /guide-only -->

Describe the evaluation criteria you want for your gateway and ask Claude to build a scoring script. Think about what matters -- health checks, route matching, rate limiting, caching, middleware, and error handling.

```
Create an evaluation script in workspace/nexus-gateway/eval/ that scores the gateway out of 10. I want to check: health endpoint responds within 2 seconds, route matching works for at least 5 scenarios, rate limiting returns 429 when exceeded, caching works for GET requests, middleware chain executes in order, and error handling returns proper status codes for upstream failures and bad requests. Run the evaluation and show me the score.
```

Claude will build the evaluation script and run it. This is a basic evaluation framework. In production, you would use this pattern to score Claude's work against specifications.

**STOP -- What you just did:** You created a scoring rubric for your gateway and ran it as an automated evaluation. This is the foundation for continuous evaluation: every time you make changes, you can re-run the eval to check for regressions. In production workflows, this pattern runs in CI to score Claude's output against specifications before merging.

**Quick check before continuing:**
- [ ] The evaluation script runs and reports a score out of 10
- [ ] The plugin works with `--plugin-dir` and skills have the namespace prefix
- [ ] Both worktree features are progressing (or completed and merged)

### 10.6 PermissionRequest Hooks

<!-- guide-only -->
**Why this step:** PermissionRequest hooks control the permission dialogs Claude shows you. In manual mode, you can auto-approve known-safe commands, such as your tests, and auto-deny patterns that you never want, such as direct database edits. This is the final layer of automation: even the permission system is programmable.
<!-- /guide-only -->

The hook runs only when Claude Code is about to ask you. So use manual mode for this step: the indicator under the input box must show `manual mode on`. If not, start a session with `claude --permission-mode manual`. In auto mode a classifier decides, most prompts never appear, and the hook has nothing to answer.

**This hook approves commands without you.** A mistake in the script approves a dangerous command. For example, a script that checks only the start of the command also approves `npm test && rm -rf ~`. Read the script before you test it.

Ask Claude for two hooks. Replace `<your test command>` with the command that runs your tests:

```
Add two PermissionRequest hook handlers with the matcher "Bash" to .claude/settings.json. Keep the hooks that are there. Put the scripts in .claude/scripts/.
1. auto-approve.sh, with no "if" field. It reads tool_input.command from the JSON on stdin. If the command contains a backtick, $(, < or >, it prints nothing and exits 0. Otherwise it splits the command at &&, ||, ;, |, & and newlines and trims the spaces. Only if every part is exactly equal to an entry of this list, it prints {"hookSpecificOutput": {"hookEventName": "PermissionRequest", "decision": {"behavior": "allow"}}}:
- cd workspace/nexus-gateway
- <your test command>
In all other cases it prints nothing and exits 0, so that I get the normal prompt. Compare complete parts, never only the start of the command.
2. deny-db.sh, with "if": "Bash(sqlite3 *)" on the handler. If tool_input.command contains cache.db, it prints hookSpecificOutput with hookEventName "PermissionRequest" and decision.behavior "deny", with the message "Use the cache-agent or cache-inspect skill instead." Otherwise it prints nothing and exits 0.
```

The matcher tests only the tool name. The `if` field tests the command. An `if` pattern also matches a longer command that has a matching part, for example `npm test && git push`, so an approval must check the complete command in the script. The approve hook approves the text of the command. It does not check the folder or the content of your tests. The deny hook works only when Claude Code would ask you. For a rule that holds in every mode, use the PreToolUse guards from Module 7.

Test both paths:

1. Ask Claude to run exactly `cd workspace/nexus-gateway && <your test command>`. It must run without a prompt. If a prompt appears, compare the command in the prompt with the list in the script.
2. Ask Claude to run exactly `cd workspace/nexus-gateway && <your test command> && touch hook-test.txt`. A prompt must appear, because `touch` is not in the list. Answer no.

If you chose "don't ask again" for one of these commands before, a rule in `.claude/settings.local.json` already approves it and the hook does not run.

Then ask Claude to run exactly `sqlite3 workspace/nexus-gateway/cache.db "SELECT 1"`. The hook must deny it, and Claude must get the message about the cache-agent. If a prompt appears instead, answer no and check the script.

**STOP -- What you just did:** You automated the permission system itself. PermissionRequest hooks are the final piece of the hook lifecycle: SessionStart (context at launch), PreToolUse (guard before actions), PostToolUse (validate after actions), Stop (quality gate at completion), SubagentStop (quality gate for agents), and now PermissionRequest (control the permission dialogs). You can now program each of these points.

**Remove it:** an automatic approval must not stay active by accident. Delete the `PermissionRequest` entry from `hooks` in `.claude/settings.json` and delete `.claude/scripts/auto-approve.sh` and `.claude/scripts/deny-db.sh`. Leave the other entries.

Shall we capture what you learned in your project knowledge layer?

### 10.7 Continuous Learning

<!-- guide-only -->
**Why this step:** This is not just a cleanup step -- it is the most important habit you will take from this course. Every project improves Claude's effectiveness by capturing what you learned: architecture decisions in CLAUDE.md, coding patterns in rules files, workflows in skills, specialized analysis in agents. The project you just built is not just a gateway -- it is a knowledge base that makes your next project faster.
<!-- /guide-only -->

Update `workspace/nexus-gateway/CLAUDE.md` with architecture decisions, common commands, known issues, coding conventions, and performance characteristics. Also update `workspace/nexus-gateway/.claude/rules/` with new rules from your work.

The key insight: CLAUDE.md + rules + skills + agents + hooks form a complete "knowledge layer" that makes Claude more effective over time. Claude also saves useful context automatically across sessions via **auto-memory** -- use `/memory` to review what has been captured. Auto-memory complements CLAUDE.md by catching things you might forget to write down.

### 10.8 Plugin Ecosystem Updates

The plugin system has expanded significantly. Explore these additions:

- **`source: 'settings'`** (v2.1.80) — declare plugin entries inline in settings.json
- **`${CLAUDE_PLUGIN_DATA}`** (v2.1.78) — persistent state directory that survives plugin updates
- **`/reload-plugins`** (v2.1.69) — activate plugin changes without restarting
- **`claude plugin validate`** (v2.1.77) — validates skill, agent, and command frontmatter plus hooks.json
- **`git-subdir`** (v2.1.69) — plugin source type pointing to a subdirectory within a git repo
- **`pluginTrustMessage`** (v2.1.69) — managed setting for org-specific plugin trust context
- **`CLAUDE_CODE_PLUGIN_SEED_DIR`** (v2.1.79) — now supports multiple directories

You've got this — run `! claude plugin validate ./workspace/gateway-plugin` on the plugin that you built.

### 10.9 Worktrees, IDE & Remote Control

Final batch of updates spanning worktrees and IDE integration:

- **`ExitWorktree`** tool (v2.1.72) — leave an `EnterWorktree` session cleanly
- **`worktree.sparsePaths`** (v2.1.76) — check out only the directories you need in large monorepos
- **VS Code `/remote-control`** (v2.1.79) — bridge your session to claude.ai/code for browser/phone access
- **`vscode://anthropic.claude-code/open`** (v2.1.72) — URI handler to open Claude Code tabs programmatically
- **Native MCP dialog** (v2.1.70) — manage MCP servers from the VS Code chat panel
- **Spark icon** (v2.1.70) — activity bar icon listing all sessions
- **`/output-style <style>`** (v2.1.269) — list the output styles or switch to one, for example `/output-style concise`. The choice is saved as `outputStyle` in `.claude/settings.local.json`. To undo it, delete that line

No hints needed — explore what's relevant to your workflow. Go build it.

### 10.13 Plugin Configuration & Sensitive Storage

Plugins can now define user-facing configuration schemas in their manifest using `userConfig`. When a user enables the plugin in `/plugin`, a dialog asks for the values. Fields marked with `sensitive: true` go to the macOS keychain, or to `~/.claude/.credentials.json` on other platforms, and not to `settings.json`.

Add a `userConfig` section with one sensitive field to the `plugin.json` of the plugin that you built:

```json
{
  "userConfig": {
    "demo_token": {
      "type": "string",
      "title": "Demo token",
      "description": "A test value, not a real token",
      "sensitive": true
    }
  }
}
```

Start Claude with the plugin (`claude --plugin-dir ./workspace/gateway-plugin`). With `--plugin-dir` the dialog does not open by itself: run `/plugin configure gateway-plugin`. Type a fake value, never a real key. The dialog masks it. Check that the value is not in `plugin.json`.

**Remove it:** delete the `userConfig` section from `plugin.json`. If `~/.claude/settings.json` has an entry for the plugin under `pluginConfigs`, delete that entry. The fake value can stay in the credential store.

### 10.14 `/code-review ultra`: cloud multi-agent review (optional)

**This step is optional and it can cost money.** Pro, Max and Ultra accounts get three free runs in total. After that, a run typically costs $5 to $25 in usage credits, not from your plan. Team and Enterprise accounts have no free runs. A run that you stop early also counts.

`/code-review ultra` (alias: `/ultrareview`) runs a multi-agent code review in the cloud. Several reviewer agents look for bugs in parallel, and each reported finding is reproduced and verified. `/code-review` without `ultra` runs on your machine and uses your normal plan.

**When to reach for it:** before shipping a major PR or touching a sensitive area (auth, payments, webhooks). Slower and costlier than a local review — reserve for high-stakes changes.

**When to skip:** routine work, or anywhere a local `/code-review` or your own review subagents already do the job.

If you want to try it, start Claude in your program folder (`cd workspace/nexus-gateway`), on a branch with changes that are not merged yet. The command reviews the repository of the folder where it runs and uploads it to the cloud. The review includes your uncommitted changes, so remove secrets first. First run `/code-review` for the local result. Then run `/code-review ultra`, and read the scope and the price in the dialog before you confirm. Compare the findings. If you do not want to spend a run, stop after the local review.

### 10.15 Plugin ecosystem updates (v2.1.118 – v2.1.119)

A burst of plugin-layer polish worth skimming:

- **Themes ship via plugins.** A plugin can include a `themes/` directory; every theme in there shows up in `/theme` once the plugin is enabled (v2.1.118). Brand palettes become a plugin, not a settings snippet.
- **`claude plugin tag`.** Plugin authors: this command creates a git tag for the plugin's declared version so downstream marketplaces that pin by tag can find it (v2.1.118).
- **Auto-install missing dependencies.** `/reload-plugins` (v2.1.116), `plugin install` (v2.1.117), and `claude plugin marketplace add` (v2.1.117) all now auto-resolve missing deps instead of erroring. Dependency errors distinguish "declared but not installed" from other failure modes. Plugins pinned by another plugin's version constraint auto-update when that constraint changes (v2.1.119).
- **Why a plugin did not load.** The **Errors** tab in `/plugin` lists what failed to load and why. In a terminal, `claude plugin list` shows the status or the load error of each plugin.
- **`prUrlTemplate` setting** (v2.1.119). Custom code-review URLs for internal tools. Example: `"prUrlTemplate": "https://reviews.example.com/{owner}/{repo}/pull/{number}"`. It changes only the PR links that Claude Code draws, in the footer badge and in tool results. A PR number that Claude writes in a message, such as `#123`, stays as it is.
- **Managed-settings enforcement.** `blockedMarketplaces` and `strictKnownMarketplaces` are enforced at plugin install time (v2.1.117); `blockedMarketplaces` now correctly honors both `hostPattern` and `pathPattern` (v2.1.119).
- **`DISABLE_UPDATES`** (v2.1.118). Env var that blocks all updates, including manual `claude update` and `claude install`. Stricter than `DISABLE_AUTOUPDATER`, which blocks only the automatic updates.

None of this requires action. Surface-level awareness so when you hit a weird plugin state, you know where to look.

### 10.16 New CLI subcommands: `claude ultrareview` and `claude plugin prune` (v2.1.120, v2.1.121)

Two non-interactive CLI subcommands worth knowing for scripted workflows.

**`claude ultrareview [target]`** (v2.1.120). Runs `/code-review ultra` from the shell -- useful in CI, pre-merge scripts, or wrapper tools. It bills in the same way as 10.14, and it does not stop to ask you about the cost. `[target]` defaults to the current branch's diff against the default branch; pass a PR number (`1234`) to review that PR, or a base branch (`origin/main`) to compare against it. `--json` prints the raw findings payload for downstream tooling. Exit codes: `0` = completed, `1` = failed or timed out, `130` = Ctrl-C.

**`claude plugin prune`** (v2.1.121). Removes auto-installed plugin dependencies that no other plugin requires -- useful after uninstalling a plugin or refactoring your plugin set. Pair with `--dry-run` first to preview, then re-run to apply. The companion `plugin uninstall <name> --prune` cascades cleanup in one command instead of two.

Skim the changelog for both -- you'll find them when you need them.

### 10.17 Worktree base ref: `fresh` vs `head`

`worktree.baseRef` (v2.1.133) controls which ref new worktrees branch from:

- `"fresh"` (default) -- branch from `origin/<default-branch>`. The worktree does not have your unpushed commits. Best for clean isolation. If the repository has no remote, Claude Code uses your local `HEAD`.
- `"head"` -- branch from your local `HEAD`, with your unpushed commits. Best when subagents need in-progress work. Commit that work first: uncommitted changes stay in the original checkout.

Affects `claude --worktree`, the `EnterWorktree` tool, and subagent worktrees with `isolation: worktree`.

```json
{ "worktree": { "baseRef": "head" } }
```

This is an example to read. You do not need to add it. If you try it, delete the `worktree` block from your settings file afterwards.

History: between v2.1.128 and v2.1.132, `EnterWorktree` defaulted to `head`. v2.1.133 reverted to `fresh` -- if you depended on the old behavior (or your subagents are dropping unpushed work), opt in with `worktree.baseRef: "head"`.

### 10.18 Plugin distribution: `--plugin-url` and `.zip` archives

Three ways to load a plugin without registering it (all session-scoped):

- `--plugin-dir <path>` -- local directory
- `--plugin-dir <path/to/file.zip>` -- local zip archive (v2.1.128)
- `--plugin-url <url>` -- remote zip archive (v2.1.129). A plugin can run code with your user rights: use only archives that you control or trust

Useful for trying a plugin without committing to user/project settings or a marketplace.

Plugin manifest update (v2.1.129): declare experimental component types (`themes`, `monitors`) under `experimental: { ... }` instead of at the top level. Top-level still works but `claude plugin validate` will warn.

```json
{
  "experimental": {
    "themes": ["./themes/dark.json"],
    "monitors": "./monitors/monitors.json"
  }
}
```

### Checkpoint

You made it. A production-style gateway, built from scratch, using every major Claude Code feature.

- [ ] Two git worktrees created for parallel feature development
- [ ] Two Claude Code instances sharing a task list
- [ ] (Experimental) Created an agent team with 2-3 teammates
- [ ] Teammates communicated and coordinated through messages and shared tasks, then you turned agent teams off
- [ ] gateway-plugin created with skills, agents, and hooks
- [ ] Plugin tested with `--plugin-dir` flag
- [ ] Evaluation script runs and produces a score
- [ ] Tested PermissionRequest hooks that approve the exact test command and deny direct DB access, then removed them
- [ ] CLAUDE.md updated with comprehensive project knowledge
- [ ] All worktree branches merged back to main
- [ ] Final commit on main with all features integrated
- [ ] Explored plugin ecosystem updates (validate, reload, settings source)
- [ ] Reviewed worktree and IDE/Remote Control additions
- [ ] Tested plugin `userConfig` with a sensitive field and a fake value

---

## Final Verification Checklist

Go through this list to confirm you have covered every major CC feature:

**Foundation (Modules 1-2)**
- [ ] CLAUDE.md exists with comprehensive project documentation
- [ ] You have used Plan mode to design before building
- [ ] At least 10 meaningful git commits across the project
- [ ] The gateway starts, routes requests, and serves /health

**Context Management (Module 3)**
- [ ] .claude/rules/ has path-scoped rules for routing, config, and testing
- [ ] CLAUDE.local.md exists for personal preferences
- [ ] CLAUDE.md uses @imports for documentation files
- [ ] You have used /context, /compact, /stats or /cost, and /statusline

**Skills (Module 4)**
- [ ] At least 4 skills in .claude/skills/
- [ ] At least one skill uses $ARGUMENTS or $0 substitution
- [ ] At least one skill has disable-model-invocation: true
- [ ] Skills are invokable via /skill-name

**Hooks (Modules 5 + 7)**
- [ ] SessionStart hook injects gateway status
- [ ] PostToolUse hook validates config after writes
- [ ] Stop hook runs tests before allowing completion
- [ ] PreToolUse hook with permissionDecision (deny)
- [ ] PreToolUse hook with additionalContext
- [ ] Prompt-based hook for security checking
- [ ] All hooks configured in .claude/settings.json

**MCP (Module 6)**
- [ ] SQLite MCP server connected
- [ ] .mcp.json exists at project root
- [ ] Cache layer uses SQLite through MCP
- [ ] A skill orchestrates MCP tools (cache-inspect)

**Subagents (Module 8)**
- [ ] At least 3 subagents in .claude/agents/
- [ ] Subagents have been invoked, chained, and run in background
- [ ] Subagent frontmatter includes tools and model restrictions

**Tasks & TDD (Module 9)**
- [ ] Task list with dependencies created and completed
- [ ] TDD cycles committed separately (red-green-refactor)
- [ ] SubagentStop hook validates subagent output

**Advanced (Module 10)**
- [ ] Git worktrees used for parallel development
- [ ] Agent teams (experimental) -- created a team, observed messaging and task coordination
- [ ] Plugin created and tested
- [ ] Evaluation script produces a score
- [ ] PermissionRequest hooks tested, then removed
- [ ] Skimmed the plugin-ecosystem updates (themes via plugins, `prUrlTemplate`, `DISABLE_UPDATES`, deps auto-install)
- [ ] Know that `claude ultrareview` (billed after the free runs) and `claude plugin prune` exist for scripted workflows
- [ ] Know what `worktree.baseRef` does and which mode keeps unpushed commits in new worktrees
- [ ] Know the three ways to load a plugin without registering it (`--plugin-dir` directory, `--plugin-dir` zip, `--plugin-url`)

---

## Tips

**Context management is the most important skill.** Use `/compact` aggressively, use subagents to isolate verbose work, and keep CLAUDE.md concise with @imports for details.

**Commit often.** Small, focused commits with `Esc Esc` (rewind) give easy rollback points.

**Use Plan mode before Act mode.** Design in Plan mode first. Thinking up front prevents costly rework.

**Skills encode workflow; subagents encode expertise.** Repeated processes become skills. Specialized perspectives (security, performance) become subagents.

**Hooks eliminate friction.** Any manual step you repeat is a candidate. Start with SessionStart and PostToolUse, then add more as friction points emerge.

**Test through the gateway.** Always test through HTTP, not by calling functions directly. This validates routing, middleware, caching, and rate limiting end-to-end.

**Read the context/ directory.** The cc-self-train repository has detailed CC feature reference docs in `context/`.

---

## What's Next?

Take a second to appreciate what you just did. You built a full-featured local API gateway from scratch -- routing, rate limiting, caching, health checks, middleware -- and along the way, you mastered every major Claude Code feature: CLAUDE.md, plan mode, rules, skills, hooks, MCP servers, guard rails, subagents, tasks, worktrees, plugins, and evaluation. That's not a walkthrough you followed. That's real infrastructure you built.

You're not a beginner anymore. You know how to make Claude Code work for you.

Here are paths forward:

**Extend the gateway.** WebSocket proxying, gRPC support, circuit breaker patterns, distributed rate limiting, request/response transformation middleware, OpenAPI spec generation from route configs.

**Go deeper with Claude Code.** Explore the `context/` directory in cc-self-train for advanced patterns. Build your own MCP server. Create and distribute plugins. Set up CI/CD pipelines using `claude -p` (headless mode).

**Try another project.** [Forge](../forge/) if you want to build a personal dev toolkit, or [Sentinel](../sentinel/) if you want to build a code analyzer and test generator. Both cover the same features through different domains -- and you'll move through them faster this time.

**Come back for updates.** This curriculum is actively maintained -- `git pull` to get updated modules, new feature coverage, and refined exercises. Check the [changelog](../../../CHANGELOG.md) to see what's new.
