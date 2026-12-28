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

In this final module you learn advanced patterns for scaling your workflow.

> **New terms this module uses:**
> - **Worktree** -- a Git feature that lets you check out multiple branches in separate directories at the same time. Great for running parallel experiments without stashing and switching.
> - **Plugin (Claude Code)** -- a bundled set of extensions (skills, hooks, agents, MCP servers) that others can install in their projects. Installed with `/plugin`.
> - **Evaluation framework** -- a setup for running your agents/skills against a fixed set of inputs to measure quality over time. Like unit tests, but for AI behavior.
>
> See the [glossary](../../../GLOSSARY.md) for related terms.

**Which folder?** The steps in this module assume that you started Claude in the course root (`cc-self-train`). Claude Code loads `.claude/settings.json`, `.claude/skills/`, `.claude/agents/` and `.mcp.json` from that folder. Your program is in `workspace/sentinel/` and has its own git repository, so the commands and prompts name that path. If you started Claude inside the project folder, remove `workspace/sentinel/` from the paths. In the git commands, remove the complete `-C workspace/sentinel`. Where a command starts with `cd workspace/sentinel &&`, remove that part.

### 10.1 Git Worktrees

<!-- guide-only -->
**Why this step:** Git worktrees let you have multiple working copies of the same repo *without cloning it again*. Each worktree shares the same git history but has its own working directory and branch. Combined with Claude Code, this means you can have two or three Claude instances building different features in parallel on the same project -- true concurrent development.
<!-- /guide-only -->

Git worktrees let you have multiple working copies of the same repo. Each worktree can have its own Claude Code session working on a different feature simultaneously. Use the manual approach or the `--worktree` (`-w`) shortcut.

Commit your work in the program first: a worktree has only committed files. `git -C workspace/sentinel` runs git in the repository of your program, and the `../` path starts at that folder.

Manual approach: `-b` creates the branch at the same time as the worktree. Run the commands one at a time:

```
! git -C workspace/sentinel worktree add -b feature/coverage-html ../sentinel-coverage-html
```

```
! git -C workspace/sentinel worktree add -b feature/rule-import ../sentinel-rule-import
```

**Or use the shortcut.** Claude Code can make the worktree itself. Run it in a second terminal, in the program folder. In the course root it makes a worktree of the course.

```
cd workspace/sentinel
claude -w my-feature
```

This creates `.claude/worktrees/my-feature/` in the program folder, on the branch `worktree-my-feature`. If you never started Claude in that folder, run `claude` there once and accept the trust dialog. Add `.claude/worktrees/` to the `.gitignore` of the program. When you exit, Claude Code removes a worktree without changes, or asks if you want to keep it. If you choose to remove it, its branch and all work in it are deleted. The next steps use the two manual worktrees.

To copy ignored files such as `.env` into the worktrees that Claude Code creates, list them in a `.worktreeinclude` file in the root of the program. A file that `.gitignore` does not cover is not copied. Use a `WorktreeCreate` hook only to replace how a worktree is created: the hook must create the directory itself and return its path.

Now you have three working copies in `workspace/`:
- `sentinel/` -- main development
- `sentinel-coverage-html/` -- HTML coverage reports
- `sentinel-rule-import/` -- importing rules from external files

**STOP -- What you just did:** You created two git worktrees -- separate working directories that share the same repository. Each one is on its own feature branch. This is the infrastructure for parallel development: you now have three separate directories where Claude Code sessions can work independently without merge conflicts until you are ready to combine the work.

Ready to spin up parallel Claude Code sessions?

### 10.2 Multiple Claude Code Instances With Shared Tasks

<!-- guide-only -->
**Why this step:** This is where everything comes together -- worktrees for isolation, shared task lists for coordination, and multiple Claude instances for speed. Each instance picks up a different task and works on it independently. This is how you multiply your throughput on large features.
<!-- /guide-only -->

Open two terminal windows in the course root and start Claude Code in each worktree:

Terminal 1:
```
cd workspace/sentinel-coverage-html
CLAUDE_CODE_ENABLE_TODO_TOOLS=1 CLAUDE_CODE_TASK_LIST_ID=sentinel-parallel claude
```

Terminal 2:
```
cd workspace/sentinel-rule-import
CLAUDE_CODE_ENABLE_TODO_TOOLS=1 CLAUDE_CODE_TASK_LIST_ID=sentinel-parallel claude
```

Models newer than Opus 4.7, Sonnet 4.6 and Haiku 4.5 have the task tools only with `CLAUDE_CODE_ENABLE_TODO_TOOLS=1`. Set both variables in both terminals. In PowerShell, set each variable first, for example `$env:CLAUDE_CODE_ENABLE_TODO_TOOLS = "1"`, and then run `claude`.

Start each session in its worktree folder. Claude Code loads the `.claude/` files of that folder, so the skills, agents and hooks of the course root are not active there. The worktree has the committed files of your program, with its `CLAUDE.md` and rules. It has no installed dependencies and no ignored files. If your program needs dependencies, first ask Claude to install them there.

Create tasks in one session. Describe two independent features that can be built in parallel:

Try something like:

```
Create two independent tasks: 1) Add HTML coverage report with charts and drill-down, 2) Add rule import from YAML/JSON files. No dependencies between them.
```

Then tell each session which task to take: the HTML report in Terminal 1, the rule import in Terminal 2. They work in parallel on separate branches, sharing task status.

**STOP -- What you just did:** You ran two Claude Code instances simultaneously, each in its own worktree with its own branch, sharing a single task list. Session 1 works on HTML coverage reports while Session 2 works on rule import -- neither blocks the other. When both are done, you merge their branches. This is the most advanced Claude Code workflow: parallel, coordinated, independent development.

**Quick check before continuing:**
- [ ] You have two (or more) worktrees created from the sentinel repo
- [ ] Each worktree has its own Claude Code session running
- [ ] Both sessions share the same task list via CLAUDE_CODE_TASK_LIST_ID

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

Try something like:

```
Create an agent team to harden Sentinel in workspace/sentinel. One teammate adds new analysis rules for common vulnerabilities, another writes test fixtures with planted bugs, and a third improves the HTML report output. They share findings and coordinate.
```

Observe: Claude spawns teammates, assigns tasks, and they message each other directly. This automates the manual `CLAUDE_CODE_TASK_LIST_ID` coordination from 10.2. Use the up and down arrow keys in the agent panel to select a teammate, then press Enter to open it. In split panes, switch to the pane of the teammate.

Agent Teams also works on Bedrock, Vertex, and Foundry API providers -- not just the direct Anthropic API.

**Subagents vs agent teams:** By default, a subagent reports to whoever started it. Agent teams are designed for work in which the members send messages to each other and share tasks. Use subagents for focused delegation, agent teams for collaborative parallel work.

**STOP -- What you just did:** You used agent teams to coordinate multiple Claude instances automatically. Instead of managing separate terminals yourself, Claude handled the orchestration. This is experimental: no session resume for teams, no nested teams, and best suited for tasks with genuine interdependencies rather than simple parallelism.

**Remove it:** ask Claude to shut down the teammates. Then delete the `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` line from `.claude/settings.local.json` (or the complete `env` block, if it has nothing else) and restart Claude Code. While the variable is set, Claude can start teammates also when you did not ask for a team.

### 10.4 Build a Plugin

Ask Claude to bundle everything you have built into a distributable plugin. Describe what you want packaged -- skills, agents, hooks, and MCP config -- and the directory structure.

Try something like:

```
Create a plugin called 'quality-tools' in workspace/quality-tools that packages the skills, the agents and the SQLite MCP config that we built in this course, and the hooks that are in .claude/settings.json now. Leave out the skills and scripts that came with the course, and the five course hooks that run welcome.js, check-updates.js, learner-context.js, learner-streak-check.js and observe-interaction.js. It needs a manifest at .claude-plugin/plugin.json with name, description, and version. Copy the scripts of these hooks from .claude/hooks/ and .claude/scripts/ into scripts/ in the plugin and use ${CLAUDE_PLUGIN_ROOT} for their paths in hooks/hooks.json. Do not change or delete the originals. In .mcp.json, use ${CLAUDE_PROJECT_DIR} for the path of the database.
```

Claude will create the plugin structure. You can share a plugin as a folder or a `.zip` file, or list it in a marketplace. A marketplace entry can point to a git repository or an npm package.

```
quality-tools/
  .claude-plugin/plugin.json    # manifest (name, description, version)
  skills/                       # all SKILL.md dirs
  agents/                       # all agent .md files
  hooks/hooks.json              # guard rail hooks
  scripts/                      # the scripts that the hooks run
  .mcp.json                     # SQLite MCP server
```

The hooks are your own hooks from Modules 5, 7 and 9. A plugin ignores `hooks`, `mcpServers`, `permissionMode` and `initialPrompt` in the frontmatter of its agents. An agent that uses these fields works differently inside the plugin, so keep the original in `.claude/agents/`.

<!-- guide-only -->
**Why this step:** Plugins are how you distribute Claude Code customizations. Everything you built in Modules 4-8 -- skills, agents, hooks, MCP configs -- gets bundled into a single directory that anyone can load with `--plugin-dir`. This is how you share your work with teammates or the community.
<!-- /guide-only -->

### 10.5 Test the Plugin

In a second terminal, in the course root:

```
claude --plugin-dir ./workspace/quality-tools
```

Verify that skills are available under the `quality-tools:` namespace:

```
/quality-tools:analyze workspace/sentinel/src/
```

**The hooks run two times in this test.** Hooks have no namespace. A hook that is in your project settings and also in the plugin runs once from each place, so a prompt-based hook makes two model calls. This is normal here. The plugin loads only in a session that you start with `--plugin-dir`, so close this session when the test is done. If you install the plugin for permanent use later, delete the copied hooks from `.claude/settings.json` and leave the course hooks there.

**STOP -- What you just did:** You bundled all of Sentinel's Claude Code customizations into a portable plugin and loaded it in a fresh Claude instance. Notice the namespace prefix (`quality-tools:analyze` instead of just `analyze`) -- this prevents naming conflicts when multiple plugins are loaded. Your skills, agents, hooks, and MCP configs all travel together as a single distributable unit.

Want to build an evaluation framework for Sentinel?

### 10.6 Build an Evaluation Framework

<!-- guide-only -->
**Why this step:** Evaluation measures how well Sentinel actually works. Without it, you are guessing whether your analyzer catches real issues or produces false positives. By creating fixtures with planted bugs and comparing Sentinel's output to expected results, you get concrete accuracy metrics. This is the same approach used to evaluate AI models -- ground truth comparison.
<!-- /guide-only -->

Ask Claude to build an evaluation framework for Sentinel. Describe what you need -- fixture files with planted bugs, expected outputs, a runner that scores accuracy, and a summary report.

Try something like:

```
Build an evaluation framework for Sentinel. I need fixture source files with planted bugs in workspace/sentinel/eval/fixtures/, expected analysis output in workspace/sentinel/eval/expected/, and a runner script that compares Sentinel's output to the expected results and scores true positive rate, false positive rate, false negative rate, and severity accuracy. Run the eval and show me the results.
```

Claude might ask about how many fixtures you want or what kinds of bugs to plant. Tell it to start with a few representative examples and you will add more over time.

**STOP -- What you just did:** You built a scoring framework that measures Sentinel's accuracy with real metrics: true positive rate (how many real issues it catches), false positive rate (how often it flags clean code), false negative rate (how many real issues it misses), and severity accuracy. These numbers tell you exactly where Sentinel needs improvement. Every time you add a new rule or change the analyzer, re-running the eval tells you whether you made things better or worse.

Shall we set up PermissionRequest hooks for auto-approvals?

### 10.7 PermissionRequest Hooks

Ask Claude to create a PermissionRequest hook that auto-approves safe operations but still prompts for risky ones.

The hook runs only when Claude Code is about to ask you. So use manual mode for this step: the indicator under the input box must show `manual mode on`. If not, start a session with `claude --permission-mode manual`. In auto mode a classifier decides, most prompts never appear, and the hook has nothing to answer.

**This hook approves commands without you.** A mistake in the script approves a dangerous command. For example, a script that checks only the start of the command also approves `sentinel scan . && rm -rf ~`. Read the script before you test it.

Try something like:

```
Add a PermissionRequest hook with the matcher "Bash" to .claude/settings.json. Keep the hooks that are there. Create the script at .claude/scripts/auto-approve.sh. It reads tool_input.command from the JSON on stdin. If the command contains a backtick, $(, < or >, it prints nothing and exits 0. Otherwise it splits the command at &&, ||, ;, |, & and newlines and trims the spaces. Only if every part is exactly equal to an entry of this list, it prints {"hookSpecificOutput": {"hookEventName": "PermissionRequest", "decision": {"behavior": "allow"}}}:
- cd workspace/sentinel
- <your scan command>
- <your test command>
In all other cases it prints nothing and exits 0, so that I get the normal prompt. Compare complete parts, never only the start of the command.
```

Replace `<your scan command>` with the command from Module 2 (for example `sentinel scan .`) and `<your test command>` with the command that runs your tests. The hook approves the text of the command. It does not check the folder or the content of your tests. The matcher `Bash` covers only shell commands, so file edits still prompt as before.

Test both paths:

1. Ask Claude to run exactly `cd workspace/sentinel && <your scan command>`. It must run without a prompt. If a prompt appears, compare the command in the prompt with the list in the script.
2. Ask Claude to run exactly `cd workspace/sentinel && <your scan command> && touch hook-test.txt`. A prompt must appear, because `touch` is not in the list. Answer no.

If you chose "don't ask again" for one of these commands before, a rule in `.claude/settings.local.json` already approves it and the hook does not run.

**STOP -- What you just did:** You built a programmable permission system. In manual mode, Claude Code asks before each test run or scan. The PermissionRequest hook answers for the exact commands in your list, and you still get the prompt for everything else, such as `git push`. In auto mode, use `permissions.ask` rules such as `Bash(git push *)` for commands that must always prompt.

**Remove it:** an automatic approval must not stay active by accident. Delete the `PermissionRequest` entry from `hooks` in `.claude/settings.json` and delete `.claude/scripts/auto-approve.sh`. Leave the other entries.

**Quick check before continuing:**
- [ ] Your evaluation framework has fixture files with planted bugs
- [ ] Running the eval produces accuracy metrics (TP rate, FP rate, etc.)
- [ ] The PermissionRequest hook approved the exact scan command
- [ ] A command with an extra part still prompted
- [ ] You removed the hook and its script

### 10.8 Continuous Learning

<!-- guide-only -->
**Why this step:** This is the capstone pattern -- a feedback loop where Sentinel improves itself over time. Misclassifications from the eval are logged, loaded into Claude's context at session start, and used to guide future fixes. After each fix, the eval runs again to confirm the fix worked and check for regressions. This is how production ML systems improve, and you are applying the same principle to your code analyzer.
<!-- /guide-only -->

Ask Claude to build a feedback loop where eval results drive improvements. Describe the cycle you want -- log misclassifications, load them at session start, fix them, re-run eval, and record lessons learned.

Try something like:

```
Create a continuous learning loop: log false positives and negatives from the eval to workspace/sentinel/eval/learning/misclassifications.jsonl. Add a SessionStart hook to .claude/settings.json that loads recent misclassifications into context, with its script in .claude/scripts/. Keep the hooks that are there. After fixing one, re-run the eval to confirm and check for regressions. Then update workspace/sentinel/CLAUDE.md with the lesson learned.
```

**STOP -- What you just did:** You closed the loop: eval finds problems, you fix them, eval confirms the fix, and CLAUDE.md records the lesson. This means every future session starts with the accumulated knowledge of past mistakes. Over time, Sentinel gets more accurate and Claude gets better at working with it. This continuous learning pattern is the most sophisticated workflow in the entire curriculum -- it combines hooks (SessionStart), memory (CLAUDE.md), evaluation (scoring framework), and iterative improvement into a single self-reinforcing system.

The SessionStart hook stays active. To remove it later, delete its entry from `hooks.SessionStart` in `.claude/settings.json` and delete its script from `.claude/scripts/`.

Claude also saves useful context automatically across sessions via **auto-memory**. Use `/memory` to review what has been captured. Auto-memory complements CLAUDE.md by catching things you might forget to write down.

Ready to clean up the worktrees and wrap up?

### 10.9 Clean Up Worktrees

After finishing parallel work, commit in each worktree and in `workspace/sentinel`, and close both worktree sessions. Check that `workspace/sentinel` is on your main branch. Then merge the feature branches and remove the folders. Run the commands one at a time. If a merge has a conflict, ask Claude to resolve it with you before you continue:

```
! git -C workspace/sentinel merge feature/coverage-html
```

```
! git -C workspace/sentinel merge feature/rule-import
```

```
! git -C workspace/sentinel worktree remove ../sentinel-coverage-html
```

```
! git -C workspace/sentinel worktree remove ../sentinel-rule-import
```

Then delete the merged branches:

```
! git -C workspace/sentinel branch -d feature/coverage-html feature/rule-import
```

If you kept the worktree `my-feature`, merge its work first if you want to keep it. Then remove it with `! git -C workspace/sentinel worktree remove .claude/worktrees/my-feature`, and delete its branch with `! git -C workspace/sentinel branch -d worktree-my-feature`. If you do not want its work, git can refuse both commands. Then use `worktree remove --force` and `branch -D` in them. They delete the work permanently.

### 10.10 Plugin Ecosystem Updates

The plugin system has expanded significantly. Explore these additions:

- **`source: 'settings'`** (v2.1.80) — declare plugin entries inline in settings.json
- **`${CLAUDE_PLUGIN_DATA}`** (v2.1.78) — persistent state directory that survives plugin updates
- **`/reload-plugins`** (v2.1.69) — activate plugin changes without restarting
- **`claude plugin validate`** (v2.1.77) — validates skill, agent, and command frontmatter plus hooks.json
- **`git-subdir`** (v2.1.69) — plugin source type pointing to a subdirectory within a git repo
- **`pluginTrustMessage`** (v2.1.69) — managed setting for org-specific plugin trust context
- **`CLAUDE_CODE_PLUGIN_SEED_DIR`** (v2.1.79) — now supports multiple directories

You've got this — run `! claude plugin validate ./workspace/quality-tools` on the plugin that you built.

### 10.11 Worktrees, IDE & Remote Control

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

Start Claude with the plugin (`claude --plugin-dir ./workspace/quality-tools`). With `--plugin-dir` the dialog does not open by itself: run `/plugin configure quality-tools`. Type a fake value, never a real key. The dialog masks it. Check that the value is not in `plugin.json`.

**Remove it:** delete the `userConfig` section from `plugin.json`. If `~/.claude/settings.json` has an entry for the plugin under `pluginConfigs`, delete that entry. The fake value can stay in the credential store.

### 10.14 `/code-review ultra`: cloud multi-agent review (optional)

**This step is optional and it can cost money.** Pro, Max and Ultra accounts get three free runs in total. After that, a run typically costs $5 to $25 in usage credits, not from your plan. Team and Enterprise accounts have no free runs. A run that you stop early also counts.

`/code-review ultra` (alias: `/ultrareview`) runs a multi-agent code review in the cloud. Several reviewer agents look for bugs in parallel, and each reported finding is reproduced and verified. `/code-review` without `ultra` runs on your machine and uses your normal plan.

**When to reach for it:** before shipping a major PR or touching a sensitive area (auth, payments, webhooks). Slower and costlier than a local review — reserve for high-stakes changes.

**When to skip:** routine work, or anywhere a local `/code-review` or your own review subagents already do the job.

If you want to try it, start Claude in your program folder (`cd workspace/sentinel`), on a branch with changes that are not merged yet. The command reviews the repository of the folder where it runs and uploads it to the cloud. The review includes your uncommitted changes, so remove secrets first. First run `/code-review` for the local result. Then run `/code-review ultra`, and read the scope and the price in the dialog before you confirm. Compare the findings. If you do not want to spend a run, stop after the local review.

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

You made it. A working code analyzer with plugins, evaluation, and a continuous learning loop -- built using every major Claude Code feature.

- [ ] You created and used git worktrees for parallel development
- [ ] You ran multiple Claude Code instances sharing a task list
- [ ] (Experimental) Created an agent team with 2-3 teammates
- [ ] Teammates communicated and coordinated through messages and shared tasks, then you turned agent teams off
- [ ] `quality-tools` plugin is built with skills, agents, hooks, and MCP config
- [ ] Plugin works when loaded with `--plugin-dir`
- [ ] Evaluation framework exists with fixtures, expected output, and scoring
- [ ] Tested a PermissionRequest hook that approves only exact commands, then removed it
- [ ] Continuous learning loop logs misclassifications and feeds them back
- [ ] Explored plugin ecosystem updates (validate, reload, settings source)
- [ ] Reviewed worktree and IDE/Remote Control additions
- [ ] Tested plugin `userConfig` with a sensitive field and a fake value
- [ ] Skimmed the plugin-ecosystem updates (themes via plugins, `prUrlTemplate`, `DISABLE_UPDATES`, deps auto-install)
- [ ] Know that `claude ultrareview` (billed after the free runs) and `claude plugin prune` exist for scripted workflows
- [ ] Know what `worktree.baseRef` does and which mode keeps unpushed commits in new worktrees
- [ ] Know the three ways to load a plugin without registering it (`--plugin-dir` directory, `--plugin-dir` zip, `--plugin-url`)

---

## What Is Next

Take a second to appreciate what you just did. You built a code analyzer and test generator from scratch — static analysis rules, automatic test generation, coverage tracking, a quality dashboard — and along the way, you mastered every major Claude Code feature: CLAUDE.md, plan mode, rules, skills, hooks, MCP servers, guard rails, subagents, tasks, worktrees, plugins, and evaluation. That's not a tutorial you followed. That's a real tool you built.

You're not a beginner anymore. You know how to make Claude Code work for you.

Here are paths forward:

- **Keep extending Sentinel.** Add more analysis rules, support additional languages, build IDE integration, add trend tracking to the quality dashboard. The analyzer is yours now.
- **Try another project.** Canvas, Forge, and Nexus cover the same features through different domains — and you'll move through them faster this time.
- **Share your plugin.** If your quality-tools plugin is useful, distribute it to your team or the community.
- **Build something new.** Take a project idea you've been putting off and build it with Claude Code. You have the full toolkit now — go use it.
- **Come back for updates.** This curriculum is actively maintained — `git pull` to get updated modules, new feature coverage, and refined exercises. Check the [changelog](../../../CHANGELOG.md) to see what's new.
