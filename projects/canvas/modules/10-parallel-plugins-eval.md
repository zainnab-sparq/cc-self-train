# Module 10 -- Parallel Dev, Plugins, and Evaluation

<!-- progress:start -->
**Progress:** Module 10 of 10 `[██████████]` 100%

**Estimated time:** ~90-120 min
<!-- progress:end -->

<details>
<summary>What you’ll use in this module</summary>

**CC features:** Git worktrees, agent teams (experimental), plugins, evaluation,
PermissionRequest hooks, continuous learning

**Persona -- Launcher:** State the goal, step back. Only help if stuck after multiple tries. "You've got this", "Go build it."

</details>

> **New terms this module uses:**
> - **Worktree** -- a Git feature that lets you check out multiple branches in separate directories at the same time. Great for running parallel experiments without stashing and switching.
> - **Plugin (Claude Code)** -- a bundled set of extensions (skills, hooks, agents, MCP servers) that others can install in their projects. Installed with `/plugin`.
> - **Evaluation framework** -- a setup for running your agents/skills against a fixed set of inputs to measure quality over time. Like unit tests, but for AI behavior.
>
> See the [glossary](../../../GLOSSARY.md) for related terms.

**Which folder?** The steps in this module assume that you started Claude in the course root (`cc-self-train`). Claude Code loads `.claude/settings.json`, `.claude/skills/` and `.claude/agents/` from that folder. Your program is in `workspace/canvas-site/` and has its own git repository, so the commands and prompts name that path. If you started Claude inside the project folder, remove `workspace/canvas-site/` from the paths. In the git commands, remove the complete `-C workspace/canvas-site`.

### 10.1 Git Worktrees for Parallel Development

<!-- guide-only -->
**Why this step:** Until now, you have worked on one feature at a time. Git worktrees let you have multiple branches checked out simultaneously in different directories -- each with its own Claude Code session. This is how you do true parallel development: two features being built at the same time by two Claude instances that can even share a task list.
<!-- /guide-only -->

Git worktrees let you work on multiple branches simultaneously without
switching. Each worktree is a separate directory pointing to the same repo.

Create two worktrees for parallel feature development. You can use the manual approach or the `--worktree` (`-w`) shortcut that launches Claude Code directly in an isolated worktree:

Commit your work in the program first: a worktree has only committed files. `git -C workspace/canvas-site` runs git in the repository of your program, and the `../` path starts at that folder.

Manual approach: `-b` creates the branch at the same time as the worktree. Run the commands one at a time:

```
! git -C workspace/canvas-site worktree add -b feature/dark-mode ../canvas-dark
```

```
! git -C workspace/canvas-site worktree add -b feature/blog-engine ../canvas-blog
```

**Or use the shortcut.** Claude Code can make the worktree itself. Run it in a second terminal, in the program folder. In the course root it makes a worktree of the course.

```
cd workspace/canvas-site
claude -w my-feature
```

This creates `.claude/worktrees/my-feature/` in the program folder, on the branch `worktree-my-feature`. If you never started Claude in that folder, run `claude` there once and accept the trust dialog. Add `.claude/worktrees/` to the `.gitignore` of the program. When you exit, Claude Code removes a worktree without changes, or asks if you want to keep it. If you choose to remove it, its branch and all work in it are deleted. The next steps use the two manual worktrees.

**Why `-b`?** Without `-b`, `git worktree add ../path feature/X` fails with `fatal: invalid reference: feature/X` unless the branch already exists. The `-b` flag creates the branch alongside the worktree in one command — simpler and hard to get wrong.

To copy ignored files such as `.env` into the worktrees that Claude Code creates, list them in a `.worktreeinclude` file in the root of the program. A file that `.gitignore` does not cover is not copied. Use a `WorktreeCreate` hook only to replace how a worktree is created: the hook must create the directory itself and return its path.

Now you have three directories:
- `workspace/canvas-site/` -- main branch
- `workspace/canvas-dark/` -- feature/dark-mode branch
- `workspace/canvas-blog/` -- feature/blog-engine branch

**STOP -- What you just did:** You created two separate working directories from the same git repository. Each worktree is a full checkout of a different branch. They share the same git history, but files in one worktree do not affect the other. This is fundamentally different from `git stash` or `git checkout` -- you do not lose any work when switching between features because they live in separate directories.

Want to start building dark mode in the first worktree?

### 10.2 Feature: Dark Mode (Worktree 1)

Open a second terminal in the course root and start Claude in the `canvas-dark` worktree:

```
cd workspace/canvas-dark
claude
```

Start each session in its worktree folder. Claude Code loads the `.claude/` files of that folder, so the skills, agents and hooks of the course root are not active there. The worktree has the committed files of your program, with its `CLAUDE.md` and rules. It has no installed dependencies and no ignored files. If your program needs dependencies, first ask Claude to install them there.

Tell Claude to build dark mode support. Describe the behavior you want:

```
Add dark mode to the site. I want a toggle button in the header, CSS custom properties for both light and dark themes, localStorage to remember the preference, and detection of the system's preferred color scheme. Make the transitions smooth.
```

Claude will probably ask about your color choices for dark mode. Answer based on your design preferences -- this is your portfolio.

### 10.3 Feature: Blog Engine (Worktree 2)

Open a third terminal and start Claude in the same way in `workspace/canvas-blog`. Describe the blog engine you want to Claude:

```
Build a markdown-powered blog engine. I want to write blog posts as .md files in a posts/ directory, and have vanilla JS render them as HTML. I need an index page listing all posts, individual post pages, tag filtering, and previous/next navigation between posts.
```

Discuss the implementation details with Claude -- how the markdown rendering should work, what the post format should look like, how tags should be organized. These design decisions are yours to make.

**Quick check before continuing:**
- [ ] `workspace/canvas-dark/` directory exists with the feature/dark-mode branch checked out
- [ ] `workspace/canvas-blog/` directory exists with the feature/blog-engine branch checked out
- [ ] You can open files in each worktree independently without affecting the other
- [ ] Dark mode and blog engine features are defined but may not be fully built yet

### 10.4 Run Parallel Claude Instances

Close the two worktree sessions. Open two new terminals in the course root and start both sessions again with a shared task list:

```
# Terminal 1:
cd workspace/canvas-dark && CLAUDE_CODE_ENABLE_TODO_TOOLS=1 CLAUDE_CODE_TASK_LIST_ID=canvas-parallel claude

# Terminal 2:
cd workspace/canvas-blog && CLAUDE_CODE_ENABLE_TODO_TOOLS=1 CLAUDE_CODE_TASK_LIST_ID=canvas-parallel claude
```

Models newer than Opus 4.7, Sonnet 4.6 and Haiku 4.5 have the task tools only with `CLAUDE_CODE_ENABLE_TODO_TOOLS=1`. Set both variables in both terminals. In PowerShell, set each variable first, for example `$env:CLAUDE_CODE_ENABLE_TODO_TOOLS = "1"`, and then run `claude`.

In Terminal 1, tell Claude to create tasks for the rest of dark mode -- design tokens, implement the toggle, persist the preference, test transitions -- with dependencies between them. In Terminal 2, do the same for the blog engine -- markdown parser, post renderer, index page, tag filtering.

Both sessions see all tasks. When one completes a task, the other sees the new status.

**STOP -- What you just did:** You ran two Claude Code instances simultaneously, each in its own worktree with its own branch, sharing a single task list via `CLAUDE_CODE_TASK_LIST_ID`. This is the most powerful development pattern in Claude Code: parallel feature development with coordination. Each instance works independently but can see the other's progress. In a real team workflow, you might have three or four worktrees running simultaneously -- one per feature.

**Remove the worktrees** when both features are finished. Commit in each worktree and in `workspace/canvas-site`, close both worktree sessions, and check that `workspace/canvas-site` is on your main branch. Then merge the branches and remove the folders. Run the commands one at a time. If a merge has a conflict, ask Claude to resolve it with you before you continue:

```
! git -C workspace/canvas-site merge feature/dark-mode
```

```
! git -C workspace/canvas-site merge feature/blog-engine
```

```
! git -C workspace/canvas-site worktree remove ../canvas-dark
```

```
! git -C workspace/canvas-site worktree remove ../canvas-blog
```

Then delete the merged branches:

```
! git -C workspace/canvas-site branch -d feature/dark-mode feature/blog-engine
```

If you kept the worktree `my-feature`, merge its work first if you want to keep it. Then remove it with `! git -C workspace/canvas-site worktree remove .claude/worktrees/my-feature`, and delete its branch with `! git -C workspace/canvas-site branch -d worktree-my-feature`. If you do not want its work, git can refuse both commands. Then use `worktree remove --force` and `branch -D` in them. They delete the work permanently.

### 10.5 Agent Teams

<!-- guide-only -->
**Why this step:** You just coordinated two Claude instances manually -- separate terminals, shared task list, you managing both. Agent teams automate this: Claude spawns teammates, assigns tasks, and they message each other directly. It is the difference between you being the coordinator and Claude being the coordinator.
<!-- /guide-only -->

Agent teams are an experimental feature. Enable them first:

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

Add this `env` block to `.claude/settings.local.json` in the folder where you started Claude. If the file has other settings, keep them. Then restart Claude Code there: `CLAUDE_CODE_ENABLE_TODO_TOOLS=1 claude`. In PowerShell, run `$env:CLAUDE_CODE_ENABLE_TODO_TOOLS = "1"` first, and then `claude`. `CLAUDE_CODE_ENABLE_TODO_TOOLS=1` gives the team a shared task list on current models. Without it, teammates coordinate by messages only. By default, teammates run inside your terminal. If you set them to open in split panes (tmux or iTerm2), a variable from the shell does not reach them. Then start with `claude --settings '{"env":{"CLAUDE_CODE_ENABLE_TODO_TOOLS":"1"}}'` instead. It sets the variable for your session and for the teammates. Each teammate is a separate Claude instance, so a team uses many more tokens than one session.

Now tell Claude to create a team for a multi-agent task:

```
Create an agent team to polish the portfolio in workspace/canvas-site. One teammate audits accessibility across all pages, another reviews CSS consistency, and a third checks content quality. They should share findings and coordinate fixes.
```

Watch what happens: Claude creates a team, spawns teammates, assigns tasks, and the teammates message each other directly. You can observe the task list updating and messages flowing between agents. Use the up and down arrow keys in the agent panel to select a teammate, then press Enter to open it. In split panes, switch to the pane of the teammate.

Agent Teams also works on Bedrock, Vertex, and Foundry API providers -- not just the direct Anthropic API.

**Subagents vs agent teams:** By default, a subagent reports to whoever started it. Agent teams are designed for work in which the members send messages to each other and share a task list. Use subagents for focused delegation ("scan these files"), agent teams for collaborative work ("three specialists coordinating a review").

**STOP -- What you just did:** You used agent teams to coordinate multiple Claude instances automatically. Instead of managing separate terminals and a shared task list yourself, Claude handled the orchestration -- creating teammates, assigning work, and letting them communicate. This is an experimental feature with limitations: no session resume for teams, no nested teams, and the coordination overhead means it is best suited for tasks with genuine interdependencies, not simple parallelism.

**Remove it:** ask Claude to shut down the teammates. Then delete the `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` line from `.claude/settings.local.json` (or the complete `env` block, if it has nothing else) and restart Claude Code. While the variable is set, Claude can start teammates also when you did not ask for a team.

Ready to package everything into a reusable plugin?

### 10.6 Plugin Creation

<!-- guide-only -->
**Why this step:** Plugins let you package everything you have built -- skills, agents, hooks -- into a single distributable unit. Instead of every new project needing to recreate these tools from scratch, you bundle them once and reuse them anywhere. This is how you go from "project-specific tooling" to "reusable toolkit."
<!-- /guide-only -->

Package everything you have built into a reusable plugin. Tell Claude what you want to bundle:

```
Create a plugin called 'web-dev-plugin' in workspace/web-dev-plugin that packages all the skills and agents we have built, and the hooks that are in .claude/settings.json now. Leave out the skills and scripts that came with the course, and the five course hooks that run welcome.js, check-updates.js, learner-context.js, learner-streak-check.js and observe-interaction.js. It needs a .claude-plugin/plugin.json manifest, the skills and agents directories at the root level, and the hooks extracted into a hooks/hooks.json file. Copy the scripts of these hooks from .claude/hooks/ and .claude/scripts/ into scripts/ in the plugin and use ${CLAUDE_PLUGIN_ROOT} for their paths in hooks/hooks.json. Do not change or delete the originals.
```

Claude will handle the file copying and manifest creation. Review the structure it creates against the expected layout:

The directory layout must be:

```
web-dev-plugin/
  .claude-plugin/plugin.json    <-- manifest (required)
  skills/                       <-- at root, NOT inside .claude-plugin/
  agents/
  hooks/hooks.json
  scripts/                      <-- the scripts that the hooks run
```

The hooks are your own hooks from Modules 5, 7 and 9. A plugin ignores `hooks`, `mcpServers`, `permissionMode` and `initialPrompt` in the frontmatter of its agents. An agent that uses these fields works differently inside the plugin, so keep the original in `.claude/agents/`.

You can share a plugin as a folder or a `.zip` file, or list it in a marketplace. A marketplace entry can point to a git repository or an npm package.

### 10.7 Test the Plugin

Test your plugin locally. In a second terminal, in the course root:

```
claude --plugin-dir ./workspace/web-dev-plugin
```

Verify everything works:
- Skills invoke correctly: `/web-dev-plugin:new-page`, `/web-dev-plugin:component`, `/web-dev-plugin:check-site`
- Agents work under their new name: ask Claude to use the `web-dev-plugin:accessibility-agent` agent
- Hooks fire as expected

Note the namespacing: plugin skills are prefixed with the plugin name to
prevent conflicts.

**The hooks run two times in this test.** Hooks have no namespace. A hook that is in your project settings and also in the plugin runs once from each place, so a prompt-based hook makes two model calls. This is normal here. The plugin loads only in a session that you start with `--plugin-dir`, so close this session when the test is done. If you install the plugin for permanent use later, delete the copied hooks from `.claude/settings.json` and leave the course hooks there.

**STOP -- What you just did:** You packaged your skills, agents, and hooks into a plugin and tested it with `--plugin-dir`. Notice the namespacing: when loaded as a plugin, `/new-page` becomes `/web-dev-plugin:new-page`. This prevents conflicts when multiple plugins provide skills with similar names. The plugin directory structure (`.claude-plugin/plugin.json` at root, `skills/` and `agents/` alongside it) is the standard layout Claude Code expects.

**Quick check before continuing:**
- [ ] `workspace/web-dev-plugin/.claude-plugin/plugin.json` exists with name and version
- [ ] `workspace/web-dev-plugin/skills/` contains your skills (not nested inside `.claude-plugin/`)
- [ ] `workspace/web-dev-plugin/agents/` contains your agents
- [ ] `--plugin-dir` loaded the plugin and skills work with the `web-dev-plugin:` prefix

### 10.8 Evaluation

<!-- guide-only -->
**Why this step:** Building skills and agents is only half the job -- you need to verify they work correctly across different inputs. Evaluation suites test your tools systematically: does the `new-page` skill handle an empty name gracefully? Does the accessibility agent catch a missing alt attribute? This is how you catch regressions and build confidence in your toolkit.
<!-- /guide-only -->

Ask Claude to help you build an evaluation suite for your toolkit. Describe the kinds of test cases you want:

```
Create an evaluation suite for our skills and agents. I want test cases for the new-page skill (valid name, empty name, duplicate name), check-site skill (pages with issues, clean pages), accessibility-agent (missing alt text, missing labels, clean pages), and design-agent (inconsistent CSS, clean CSS). Each test should define input, expected output, and scoring criteria. Put everything in workspace/canvas-site/eval/. Write a script that runs everything and reports pass/fail. Then tell me the one command that runs it from the course root.
```

Each skill or agent test starts `claude -p`, so each run of the suite uses your plan or API credit. Tell Claude to use `--permission-mode manual` in the script and never a bypass flag. In such a run nobody can answer a prompt, so a call that needs one is denied. A test in which a skill must write a file needs an approval for that file. Tell Claude to add `--allowedTools` to that test only, with the exact file, for example `claude -p "/new-page eval-test" --permission-mode manual --allowedTools "Edit(/workspace/canvas-site/eval-test.html)"`. The script must start `claude -p` in the course root: the skills load from there, and the first `/` in the rule means the folder where `claude -p` starts. An `Edit` rule also covers new files, but a `Write` rule with a path does not match. The script must delete the test page afterwards. Never list `Bash` without a command. Read the script before you approve its command automatically in 10.9.

Discuss with Claude which edge cases matter most to you and whether the scoring criteria make sense.

**STOP -- What you just did:** You wrote evaluation test specs for your skills and agents. Each test case defines an input, expected output, and scoring criteria. This is the same pattern used in professional software testing -- define expectations, run the tool, compare results. The evaluation script gives you a pass/fail report you can run any time you change a skill or agent.

Want to automate eval permissions with a PermissionRequest hook?

### 10.9 PermissionRequest Hooks for Eval Automation

During evaluation, auto-approve the eval command to avoid prompt fatigue. `Read`, `Grep` and `Glob` do not need this: they do not prompt inside your working folder.

The hook runs only when Claude Code is about to ask you. So use manual mode for this step: the indicator under the input box must show `manual mode on`. If not, start a session with `claude --permission-mode manual`. In auto mode a classifier decides, most prompts never appear, and the hook has nothing to answer.

**This hook approves commands without you.** A mistake in the script approves a dangerous command. For example, a script that checks only the start of the command also approves `<your eval command> && rm -rf ~`. Read the script before you test it.

Tell Claude what you need. Replace `<your eval command>` with the exact command from 10.8:

```
Add a PermissionRequest hook with the matcher "Bash" to .claude/settings.local.json (not the committed settings file). Create the script at .claude/scripts/auto-approve.sh. It reads tool_input.command from the JSON on stdin. If the command contains a backtick, $(, < or >, it prints nothing and exits 0. Otherwise it splits the command at &&, ||, ;, |, & and newlines and trims the spaces. Only if every part is exactly equal to an entry of this list, it prints {"hookSpecificOutput": {"hookEventName": "PermissionRequest", "decision": {"behavior": "allow"}}}:
- <your eval command>
In all other cases it prints nothing and exits 0, so that I get the normal prompt. Compare complete parts, never only the start of the command.
```

If your eval command contains `&&`, put each part on its own line of the list. The hook approves the text of the command. It does not check the folder or the content of the script that it runs.

Test both paths:

1. Ask Claude to run exactly `<your eval command>`. It must run without a prompt. If a prompt appears, compare the command in the prompt with the list in the script.
2. Ask Claude to run exactly `<your eval command> && touch workspace/canvas-site/hook-test.txt`. A prompt must appear, because `touch` is not in the list. Answer no.

If you chose "don't ask again" for one of these commands before, a rule in `.claude/settings.local.json` already approves it and the hook does not run.

**STOP -- What you just did:** You created a PermissionRequest hook that auto-approves one exact command during evaluation runs. In manual mode, each eval run would prompt you without it. The key safety decisions: the hook lives in `settings.local.json` (not committed to git), and it compares complete commands. Never auto-approve all of `Write` or `Bash`.

**Remove it:** an automatic approval must not stay active by accident. Delete the `PermissionRequest` entry from `hooks` in `.claude/settings.local.json` and delete `.claude/scripts/auto-approve.sh`. Leave the other entries.

Shall we wrap up with continuous learning and a final review?

### 10.10 Continuous Learning

Reflect on the full project and update your configuration. Ask Claude to help you review what you have built:

```
Review CLAUDE.md and .claude/rules/ in workspace/canvas-site, and our skills, agents, and hooks in .claude/. What worked well? What should we refine? Update each one based on what we learned -- better descriptions, missing edge cases, patterns to avoid, hook interaction notes.
```

This is a conversation about your own tooling. Tell Claude what surprised you, what felt clunky, and what you would do differently. Then update the configuration together.

This is the continuous learning cycle: build, reflect, refine, repeat.

Claude also saves useful context automatically across sessions via **auto-memory**. Use `/memory` to review what has been saved and verify it matches your understanding. Auto-memory complements CLAUDE.md -- it captures things you might forget to write down.

**STOP -- What you just did:** You completed the full loop: build tools, use them, evaluate them, then refine them based on what you learned. This is the most important pattern in all of Claude Code -- your CLAUDE.md, rules, skills, agents, and hooks are living documents. Every project teaches you something, and updating your configuration captures that knowledge for future sessions. The best Claude Code users are the ones who continuously refine their setup.

### 10.11 Plugin Ecosystem Updates

The plugin system has expanded significantly. Explore these additions:

- **`source: 'settings'`** (v2.1.80) — declare plugin entries inline in settings.json
- **`${CLAUDE_PLUGIN_DATA}`** (v2.1.78) — persistent state directory that survives plugin updates
- **`/reload-plugins`** (v2.1.69) — activate plugin changes without restarting
- **`claude plugin validate`** (v2.1.77) — validates skill, agent, and command frontmatter plus hooks.json
- **`git-subdir`** (v2.1.69) — plugin source type pointing to a subdirectory within a git repo
- **`pluginTrustMessage`** (v2.1.69) — managed setting for org-specific plugin trust context
- **`CLAUDE_CODE_PLUGIN_SEED_DIR`** (v2.1.79) — now supports multiple directories

You've got this — run `! claude plugin validate ./workspace/web-dev-plugin` on the plugin that you built.

### 10.12 Worktrees, IDE & Remote Control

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

Start Claude with the plugin (`claude --plugin-dir ./workspace/web-dev-plugin`). With `--plugin-dir` the dialog does not open by itself: run `/plugin configure web-dev-plugin`. Type a fake value, never a real key. The dialog masks it. Check that the value is not in `plugin.json`.

**Remove it:** delete the `userConfig` section from `plugin.json`. If `~/.claude/settings.json` has an entry for the plugin under `pluginConfigs`, delete that entry. The fake value can stay in the credential store.

### 10.14 `/code-review ultra`: cloud multi-agent review (optional)

**This step is optional and it can cost money.** Pro, Max and Ultra accounts get three free runs in total. After that, a run typically costs $5 to $25 in usage credits, not from your plan. Team and Enterprise accounts have no free runs. A run that you stop early also counts.

`/code-review ultra` (alias: `/ultrareview`) runs a multi-agent code review in the cloud. Several reviewer agents look for bugs in parallel, and each reported finding is reproduced and verified. `/code-review` without `ultra` runs on your machine and uses your normal plan.

**When to reach for it:** before shipping a major PR or touching a sensitive area (auth, payments, webhooks). Slower and costlier than a local review — reserve for high-stakes changes.

**When to skip:** routine work, or anywhere a local `/code-review` or your own review subagents already do the job.

If you want to try it, start Claude in your program folder (`cd workspace/canvas-site`), on a branch with changes that are not merged yet. The command reviews the repository of the folder where it runs and uploads it to the cloud. The review includes your uncommitted changes, so remove secrets first. First run `/code-review` for the local result. Then run `/code-review ultra`, and read the scope and the price in the dialog before you confirm. Compare the findings. If you do not want to spend a run, stop after the local review.

### 10.15 Plugin ecosystem updates (v2.1.118 – v2.1.119)

A burst of plugin-layer polish worth skimming once you're comfortable with the basics:

- **Themes ship via plugins.** A plugin can include a `themes/` directory; every theme in there shows up in `/theme` once the plugin is enabled (v2.1.118). Brand palettes become a plugin, not a settings snippet.
- **`claude plugin tag`.** Plugin authors: this command creates a git tag for the plugin's declared version so downstream marketplaces that pin by tag can find it (v2.1.118).
- **Auto-install missing dependencies.** `/reload-plugins` (v2.1.116), `plugin install` (v2.1.117), and `claude plugin marketplace add` (v2.1.117) all now auto-resolve missing deps instead of erroring. Dependency errors distinguish "declared but not installed" from other failure modes. Plugins pinned by another plugin's version constraint auto-update when that constraint changes (v2.1.119).
- **Why a plugin did not load.** The **Errors** tab in `/plugin` lists what failed to load and why. In a terminal, `claude plugin list` shows the status or the load error of each plugin.
- **`prUrlTemplate` setting** (v2.1.119). Custom code-review URLs for internal tools. Example: `"prUrlTemplate": "https://reviews.example.com/{owner}/{repo}/pull/{number}"`. It changes only the PR links that Claude Code draws, in the footer badge and in tool results. A PR number that Claude writes in a message, such as `#123`, stays as it is.
- **Managed-settings enforcement.** `blockedMarketplaces` and `strictKnownMarketplaces` are enforced at plugin install time (v2.1.117); `blockedMarketplaces` now correctly honors both `hostPattern` and `pathPattern` (v2.1.119). Use in managed settings for locked-down environments.
- **`DISABLE_UPDATES`** (v2.1.118). Env var that blocks all updates, including manual `claude update` and `claude install`. Stricter than `DISABLE_AUTOUPDATER`, which blocks only the automatic updates. Appropriate for managed environments that mandate a specific CC version.

None of this requires action for Canvas. Surface-level awareness so when you hit a weird plugin state, you know where to look.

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

You made it. Every major Claude Code feature, learned by building something real.

- [ ] Created git worktrees for parallel feature development
- [ ] Dark mode works with toggle, localStorage persistence, and system preference detection
- [ ] Blog engine renders markdown posts with tag filtering
- [ ] Ran two Claude instances with a shared task list
- [ ] Both instances could see and update the same tasks
- [ ] (Experimental) Created an agent team with 2-3 teammates
- [ ] Teammates communicated and coordinated through messages and shared tasks, then you turned agent teams off
- [ ] Plugin created with manifest, skills, agents, and hooks
- [ ] Plugin tested with `--plugin-dir` and skills work with namespace prefix
- [ ] Evaluation suite exists with test specs for skills and agents
- [ ] Tested a PermissionRequest hook that approves only the exact eval command, then removed it
- [ ] CLAUDE.md and rules updated with lessons learned from the project
- [ ] Explored plugin ecosystem updates (validate, reload, settings source)
- [ ] Tested plugin `userConfig` with a sensitive field and a fake value
- [ ] Reviewed worktree and IDE/Remote Control additions

---

## Final Verification Checklist

Confirm you have touched every major Claude Code feature across all 10 modules:

- [ ] `/init`, `/memory`, `CLAUDE.md` -- project memory and configuration
- [ ] Keyboard shortcuts -- Tab, Shift+Tab, Ctrl+C, Ctrl+L, @, !, Esc Esc, Ctrl+O, Ctrl+B
- [ ] Plan mode -- designed architecture before building
- [ ] Git integration -- branches, commits, merges through Claude
- [ ] `.claude/rules/` -- path-scoped rules with YAML frontmatter
- [ ] `CLAUDE.local.md` -- personal, non-committed preferences
- [ ] `@imports` -- modular CLAUDE.md referencing external docs
- [ ] `/context`, `/compact`, `/stats` or `/cost`, `/statusline` -- context and usage management
- [ ] Custom skills -- `SKILL.md` with frontmatter, `$ARGUMENTS`, hot-reload
- [ ] `disable-model-invocation` -- manual-only skills
- [ ] Hooks -- SessionStart, PostToolUse, PreToolUse, Stop in `.claude/settings.json`
- [ ] Hook decision control -- `permissionDecision`, `additionalContext`, `updatedInput`
- [ ] Prompt-based hooks -- `type: "prompt"` for LLM-powered quality gates
- [ ] MCP servers -- `claude mcp add`, `/mcp`, `.mcp.json`, scopes
- [ ] Skills + MCP -- skill orchestrating MCP tools
- [ ] Subagents -- `.claude/agents/` with frontmatter, chaining, parallel, resume
- [ ] Tasks -- TaskCreate, dependencies, `CLAUDE_CODE_TASK_LIST_ID`
- [ ] TDD -- test-first development cycle
- [ ] SubagentStop hooks -- verification of subagent output
- [ ] Git worktrees -- parallel development with multiple Claude instances
- [ ] Agent teams (experimental) -- created a team, observed messaging and task coordination
- [ ] Plugins -- manifest, skills, agents, hooks, `--plugin-dir`
- [ ] Evaluation -- test specs for skills and agents
- [ ] PermissionRequest hooks -- tested an auto-approval for one exact command, then removed it
- [ ] Continuous learning -- updated CLAUDE.md with project insights
- [ ] Skimmed the plugin-ecosystem updates (themes via plugins, `prUrlTemplate`, `DISABLE_UPDATES`, deps auto-install)
- [ ] Know that `claude ultrareview` (billed after the free runs) and `claude plugin prune` exist for scripted workflows
- [ ] Know what `worktree.baseRef` does and which mode keeps unpushed commits in new worktrees
- [ ] Know the three ways to load a plugin without registering it (`--plugin-dir` directory, `--plugin-dir` zip, `--plugin-url`)

---

## Tips

**No build tools needed.** This is the beauty of Canvas. Open `index.html` in
your browser and refresh to see changes. No compilers, no bundlers, no watchers.

**Use plan mode liberally.** Before any significant change, switch to plan
mode and think it through. This is cheaper than fixing mistakes.

**Read the context files.** The `cc-self-train/context/` directory has detailed
reference docs for every CC feature: `claudemd.txt`, `skillsmd.txt`,
`hooks.txt`, `configure-hooks.txt`, `mcp.txt`, `skills-plus-mcp.txt`,
`subagents.txt`, `agent-teams.txt`, `tasks.txt`, `plugins.txt`,
`interactive-mode.txt`, `common-workflows.txt`, `when-to-use-features.txt`,
`boris-workflow.txt`.

**Commit often.** Small, focused commits make it easy to revert mistakes and
track progress.

**Test in the browser.** After every change to an HTML or CSS file, refresh
your browser to verify. Use the browser's DevTools (F12) for debugging
JavaScript and inspecting layout.

**Use `/compact` strategically.** Context management is a skill. When your
session gets long, use `/compact` with a focus argument to preserve what matters.
Check `/stats` or `/cost` periodically to understand your usage patterns.

**Keep CLAUDE.md up to date.** Every time you discover a pattern, convention,
or lesson, add it to your project memory. Future sessions benefit immediately.

**Test your hooks locally first.** Before adding a hook to settings.json, run
the script manually with sample JSON input to make sure it works. A broken
hook can block your workflow.

**Use `Ctrl+O` for debugging.** The transcript viewer shows tool calls and
other details that are hidden by default. Toggle it when troubleshooting.

**Background tasks are powerful.** Use `Ctrl+B` to background long-running
operations (tests, builds, agents) and keep working on something else.

---

## What Is Next

Take a second to appreciate what you just did. You built a complete personal portfolio site from scratch — and along the way, you used every major Claude Code feature: CLAUDE.md, plan mode, rules, skills, hooks, MCP servers, guard rails, subagents, tasks, worktrees, plugins, and evaluation. That's not a tutorial you read. That's a real project you shipped.

You're not a beginner anymore. You know how to make Claude Code work for you.

Here are paths forward:

- **Deploy your portfolio.** Host it on GitHub Pages, Netlify, or Vercel for free. Your site is already static — it just works.
- **Keep building on it.** Add a resume page, project case studies, animations, a real blog with RSS feed. The canvas is yours now.
- **Try another project.** Forge, Nexus, and Sentinel cover the same features through different domains — and you'll move through them faster this time.
- **Share your plugin.** If your web-dev plugin is useful, distribute it to your team or the community.
- **Build something new.** Take a project idea you've been putting off and build it with Claude Code. You have the full toolkit now — go use it.
- **Come back for updates.** This curriculum is actively maintained — `git pull` to get updated modules, new feature coverage, and refined exercises. Check the [changelog](../../../CHANGELOG.md) to see what's new.
