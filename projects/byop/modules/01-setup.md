# Module 1 -- Setup and First Contact

<!-- progress:start -->
**Progress:** Module 1 of 10 `[█░░░░░░░░░]` 10%

**Estimated time:** ~30-45 min
<!-- progress:end -->

<details>
<summary>What you’ll use in this module</summary>

**CC features:** CLAUDE.md, `/init`, `/memory`, interactive mode, keyboard
shortcuts

**Persona -- Guide:** Explain everything, define terms, celebrate small wins. "Let's try...", "Here's what that does..."

</details>

**Used `/start`?** Module 1 was completed during onboarding. Jump to [Module 2 -- Blueprint and Build](02-blueprint.md).

**Stuck on a step anywhere in the curriculum?** Type `/stuck` — it reads where you are and re-explains differently. No judgment, no "try harder." The course commands, such as `/stuck`, work only in a session that you start in the course root (`cc-self-train`).

**Safety & trust primer:** Skim [docs/SAFETY-AND-TRUST.md](../../../docs/SAFETY-AND-TRUST.md) before Module 7. Covers prompt injection, hallucinated packages, secrets-in-context, destructive-op posture, and cognitive debt. One read now will save you from a bad day later.

### 1.1 Verify Your Project

Before launching Claude Code, make sure your existing project is ready. Open a terminal in your project directory and run:

```
git status
```

Confirm that:

- Your project is a git repository (if not, run `git init`)
- You know roughly how many files and what languages are in the project
- You have a clean working tree (no uncommitted changes you are not aware of)

Take a quick inventory. Ask yourself: what languages does this project use? What is the directory structure? Are there existing docs, configs, or READMEs? You will feed this context to Claude in a moment.

**STOP -- What you just did:** You confirmed your project is git-initialized and took stock of its structure. This matters because Claude Code works best when it can see your project's git history and file layout. A clean starting point means fewer surprises.

### 1.2 Launch Claude Code

Navigate to your project directory and start Claude Code:

```
cd /path/to/your/project
claude --permission-mode manual
```

By default, new sessions start in auto mode, where a classifier reviews most actions instead of asking you. The steps before Module 7 expect permission prompts, so start in manual mode.

Claude Code starts in interactive mode. You are now inside a session.

> **If you see "command not found: claude"** -- Claude Code is not installed or not on your PATH. Run `npm install -g @anthropic-ai/claude-code` (needs Node.js 18+). If that succeeds but the error persists, close and reopen your terminal so it picks up the new PATH. Still stuck? See the [Manual Setup section of the README](../../../README.md#manual-setup-if-you-prefer).

### 1.2b Terminal or IDE? Choose Your Setup

Claude Code works in two modes. You can use either -- or both at the same time.

> **What is an "extension"?** In VS Code and Cursor, an extension is a plugin that adds features to the editor -- like a browser extension adds features to Chrome. You install them from a marketplace inside the editor.

**VS Code / Cursor extension (recommended for beginners).** Install the Claude Code extension from the marketplace (`Ctrl+Shift+X` -> search "Claude Code" -> Install). You get a graphical chat panel, inline diffs, and you can see files appear in your editor's file tree as Claude creates them. The extension has its own copy of Claude Code for the chat panel. To run `claude` in the VS Code terminal, install the standalone CLI too.

**Terminal (full power).** Some commands and the `!` bash shortcut work only in the CLI. The extension panel has its own `/` menu and an `/mcp` dialog. If you installed the standalone CLI, the CLI-only features work in the VS Code integrated terminal too.

**Best of both worlds.** Run the VS Code extension for the graphical experience and open the integrated terminal (`` Ctrl+` ``) when you need CLI-only features. This curriculum works in either mode -- we will note when a feature requires the terminal.

You do not have to choose one forever. The extension and CLI share the same conversation history and project configuration.

**STOP -- What you just did:** You chose your development environment -- terminal, IDE, or both. This is a personal preference, not a locked-in decision. You can switch anytime because the CLI and extension share the same project configuration and conversation history.

### 1.3 Run /init OR Enhance Existing CLAUDE.md

Type this into Claude Code:

```
/init
```

Claude scans your project and generates a `CLAUDE.md` file. If your project already has a `CLAUDE.md`, Claude will read it and suggest enhancements based on what it finds in your codebase.

> **If `/init` fails or seems to hang** -- look at the mode indicator under the input box. In manual mode, most often a permission prompt is waiting for your response in the terminal (scroll up to check). Approve it and `/init` will continue. If you see a real error, paste it to Claude and ask "what does this mean?" -- Claude can debug its own errors.

Read through the generated or updated `CLAUDE.md`. It should contain:

- A project description
- Build and test commands
- Code style conventions
- Key dependencies or frameworks

Since this is your own project, you know it better than Claude does. Review what Claude generated and correct anything that is wrong or incomplete. Add details Claude could not infer -- your deployment process, team conventions, or architectural decisions.

**Engineering value:**
- *Entry-level:* A CLAUDE.md is like onboarding docs for your AI pair programmer -- it remembers your project so you don't re-explain it every session.
- *Mid-level:* On teams, CLAUDE.md ensures every developer's Claude session follows the same conventions -- consistent code style, correct build commands, shared architecture decisions.
- *Senior+:* CLAUDE.md is declarative project configuration for AI tooling -- the same pattern as .editorconfig, .eslintrc, or Makefile, but for your AI assistant. It scales across repos.

**STOP -- What you just did:** You ran `/init` to create or enhance CLAUDE.md for your existing project. Since you already know this codebase, you are the expert -- Claude drafted, you edited. This is a pattern you will use constantly: Claude proposes, you decide.

### 1.4 Tour of CLAUDE.md

Ask Claude:

```
Explain what CLAUDE.md is, how Claude Code uses it, and why it matters.
Mention the memory hierarchy: user, project, project-local, and managed.
```

Key points to understand (Claude has multiple "memory" files, each for a different scope):

- **Project memory** (`./CLAUDE.md` or `./.claude/CLAUDE.md`) -- things everyone on the project should know. Checked into Git, shared with the team.
- **Project local** (`./CLAUDE.local.md`) -- your personal notes for *this* project. Add it to `.gitignore` yourself so your teammates never see it.
- **User memory** (`~/.claude/CLAUDE.md`) -- things you want Claude to know in *every* project you work on. Lives in your home directory.
- **Managed policy** -- rules your employer's IT team can push to everyone's machine (only relevant inside large companies; you can ignore this for personal projects).

**The rule of thumb:** If a teammate would benefit from knowing it, put it in project memory. If it's just your workflow or progress, put it in project-local memory. If it's a habit you want across every project, put it in user memory.

**STOP -- What you just did:** You now understand the memory hierarchy -- project, local, user, and managed. This matters because it controls what Claude knows and when. Project memory is shared with your team. Local memory is just for you. User memory follows you everywhere.

### 1.5 Keyboard Shortcuts

Start with just these three. You will learn the rest naturally as you go:

| Shortcut | What It Does |
|----------|-------------|
| `Tab` | Accept suggestion or autocomplete |
| `@` | File path mention -- trigger file autocomplete |
| `!` | Bash mode -- run a shell command directly (e.g., `! git status`) |

Try these now:

1. Type `@` and browse files in your project
2. Type `! git status` to run a shell command
3. Type a few characters and press `Tab` to see autocomplete

<details>
<summary><strong>More shortcuts</strong> -- open this when you are comfortable with the three above</summary>

| Shortcut | What It Does |
|----------|-------------|
| `Shift+Tab` | Cycle through the permission modes: manual, accept edits, plan (not in every session, see Module 2), and auto when it is available (Module 2 uses this). The indicator under the input box names the current mode |
| `Ctrl+C` | Cancel current input or generation |
| `Ctrl+L` | Redraw the screen when the display is garbled (keeps your input and conversation history) |
| `Shift+Enter` | Multiline input (or `\` + `Enter` in any terminal) |
| `Esc Esc` | With an empty input box, open the rewind menu (same as `/rewind`), then choose a prompt and what to restore. Files that only a shell command changed are not restored; use Git for those |
| `Ctrl+O` | Toggle between normal and verbose transcript view |
| `Ctrl+A` (in `/resume` picker) | Show sessions from all projects |
| `Ctrl+R` | Reverse search command history |
| `Ctrl+X Ctrl+E` | Open external editor for composing long prompts |
| `/` | Start a command or skill |

Full reference: [Interactive mode](https://code.claude.com/docs/en/interactive-mode).

</details>

### 1.5b Slash Commands

Slash commands are Claude Code's built-in commands -- you type `/` followed by a command name. You already know `/init`. The two most useful right now:

| Command | What It Does |
|---------|-------------|
| `/memory` | Lists your memory files (CLAUDE.md and others). Select one to open it in your editor and view or edit what Claude remembers |
| `/recap` | Get a one-line summary of the session. It also appears by itself when you return after three minutes or more away. In a session that you start in the course root, the course skill with the same name runs instead and reviews the modules you finished |

**The discovery trick:** Type `/` and press `Tab`. You will see every available command autocomplete. Whenever you wonder "can Claude Code do X?", this is the fastest way to check.

<details>
<summary><strong>More slash commands</strong> -- open when you want to explore</summary>

| Command | What It Does |
|---------|-------------|
| `/copy` | Pick and copy specific code blocks from the conversation |
| `/simplify` | Review your changed code for cleanups and apply them (this edits your code) |
| `/powerup` | Interactive lessons with animated demos of CC features |
| `/btw` | Ask a side question without interrupting Claude's current work |
| `/focus` | Minimal display -- only last prompt and final response |
| `/undo` | Step back to a previous point in the conversation (alias for `/rewind`) |
| `/team-onboarding` | Generate a teammate ramp-up guide from your usage |
| `/batch <instruction>` | Plan a large change across the codebase and give the parts to parallel subagents. Each subagent opens a pull request or reports what happened (this edits your code) |
| `/tui fullscreen` | Flicker-free alternate-screen rendering |

</details>

**STOP -- What you just did:** You explored slash commands and discovered Tab completion for the `/` menu. From here on, whenever you wonder "can Claude Code do X?", your first instinct should be to type `/` and Tab to check.

### 1.6 Explore /memory

Type:

```
/memory
```

This lists your memory files. Select the project `CLAUDE.md` to open it in
your editor. Since this is your own project, add details that Claude could not have inferred from scanning the codebase -- things like:

- Why the project exists and who it serves
- Architectural decisions and the reasoning behind them
- Common pitfalls or gotchas that trip up new contributors
- Your preferred workflow (how you test, deploy, review code)

Save and close the editor.

**STOP -- What you just did:** You edited CLAUDE.md through `/memory` and gave Claude persistent context about your project. This is how you teach Claude what it needs to know -- not by repeating yourself every session, but by writing it down once in CLAUDE.md.

### 1.7 Exercise

Ask Claude:

```
Read the CLAUDE.md file in this project and explain what it contains.
Then suggest three improvements I could make to it based on what you can
see in the codebase.
```

Review Claude's suggestions. Apply at least one of them by editing `CLAUDE.md`. Since this is your own project, Claude might spot patterns, conventions, or dependencies that you forgot to document. It might also get things wrong -- correct it when it does.

**STOP -- What you just did:** You asked Claude to read and improve its own memory file. This is a powerful pattern -- Claude can analyze and suggest improvements to CLAUDE.md, and you decide what to keep. You are the editor, Claude is the drafter.

### 1.8 Skip -- Your Project Already Exists

Unlike the other learning paths, you do not need to create any starter files. Your project already has its codebase. Instead, take a moment to verify that Claude can see and understand your project:

```
Describe the structure of this project. What languages and frameworks does it
use? What are the main entry points?
```

If Claude's description is wrong or incomplete, correct it and update CLAUDE.md with the accurate information. This ensures Claude has the right mental model of your project going forward.

**STOP -- What you just did:** You verified that Claude understands your existing project structure. Any corrections you made go into CLAUDE.md so Claude gets it right in future sessions. This replaces the file-creation step in other learning paths -- your project is already built, so the goal is to make Claude understand it.

### 1.9 First Commit

Commit the CLAUDE.md and any other configuration files Claude created:

```
! git add CLAUDE.md .claude/
! git commit -m "feat: add Claude Code configuration with CLAUDE.md"
```

These commands work when you started Claude inside the project folder (step 1.2). If you started it in the course root, write `! git -C "<your project path>"` in place of `! git`.

**STOP -- What you just did:** You made your first commit with Claude Code configuration. From Module 2 onward, you will commit after every significant step. Building a clean commit history is a professional habit -- it lets you rewind, review, and understand your project's evolution.

### Leaving and Coming Back

You can exit Claude Code at any time with `Ctrl+D` or `/exit`. To pick up where you left off:

- **`claude -c`** -- continues your most recent session in this directory. This is the fastest way to resume.
- **`/resume`** -- opens a session picker so you can choose which session to continue. Use this if you have multiple sessions.
- **`/rename my-session-name`** -- names your current session before you leave, so you can find it easily with `/resume` later.
- **`claude --resume`** -- opens an interactive picker (like `/resume`) from the command line. Useful when you have multiple named sessions and want to choose which one to continue.

Your CLAUDE.md, rules, and project files persist between sessions. Conversation history is restored when you resume, but you may need to re-approve permission prompts.

**Tip:** Before exiting a long session, run `/memory` to save any important context. Claude reads CLAUDE.md at the start of every session, so anything saved there carries forward automatically.

**Pro tip: Multiple Claude sessions in your IDE.** In VS Code, you can open multiple Claude conversations: use the Command Palette (`Ctrl+Shift+P`) -> "Claude Code: Open in New Tab" to run side-by-side conversations. In the terminal, split your terminal pane (`Ctrl+Shift+5` in VS Code) and run `claude` in each. This becomes especially useful in Module 10 when you work with git worktrees and parallel development.

**Engineering value:**
- *Entry-level:* Session persistence means you can work on a problem across days without losing context -- like saving your game.
- *Mid-level:* Named sessions (`/rename`) let you maintain separate contexts for different workstreams -- bug investigation in one, feature work in another.

### 1.10 Make the Session Your Own

Two small personalizations to try now:

**Color your prompt bar.** Type `/color` and pick a color -- this sets the accent color on your prompt bar for the session. Try `/color blue`. `/color` alone picks a random color, and `/color default` resets it.

**Name your sessions.** Launch Claude with `-n`: `claude -n "My Project"`. Named sessions are easier to find when you come back via `/resume`.

<details>
<summary><strong>More customization you can explore later</strong></summary>

- **Effort level.** `/effort` opens a slider for reasoning depth. Current models have the levels low, medium, high, xhigh and max. Higher = deeper thinking, slower responses. Leave it on the default until you have a reason to change it -- Module 8 covers this in depth.
- **Model overrides.** `modelOverrides` in settings lets you point the model picker at custom provider model IDs. Ignore until Module 8.
- **Recent release notes.** `/release-notes` opens an interactive version picker. `/tag` and `/vim` were removed -- use `/config` -> Editor mode for vim keybindings and `/rename` for session naming.

</details>

> **STOP** -- Try `/color` and name your session with `-n` on your next launch. These small touches make sessions easier to find and more personal.

### 1.11 Recent UX refinements

Claude Code evolves between releases. Here's what's changed recently that's worth knowing — none of it is required to finish Module 1, but you'll see these in later modules:

- **Effort levels:** Current models have five levels: `low`, `medium`, `high`, `xhigh` and `max`. You'll see the slider when you try `/effort` in Module 4.
- **Auto mode:** A permission mode in which a classifier, not you, reviews most actions before they run. New sessions start in it unless you change that. The steps before Module 7 expect manual mode. (It is not an effort setting.)
- **Keyboard polish (v2.1.111, v2.1.113):** `Ctrl+U` deletes from the cursor to the start of the line (`Ctrl+Y` pastes the deleted text). `Ctrl+A` / `Ctrl+E` jump to start/end of the line. On **Windows**, `Ctrl+Backspace` now deletes the previous word.
- **Theme auto-match (v2.1.111):** `/theme` has a new "Auto (match terminal)" option that follows your terminal's light/dark setting.
- **PowerShell tool (Windows):** On Windows with Git Bash, Claude has a PowerShell tool beside the Bash tool. It is on by default for claude.ai and Console accounts. Set `CLAUDE_CODE_USE_POWERSHELL_TOOL=0` to turn it off. This curriculum assumes Git Bash.
- **`/ultrareview` (v2.1.111):** A cloud-based multi-agent code review command. Module 10 walks through it.

If something in a later module doesn't match what you see, check `/help` — the curriculum is synced to CC v2.1.119, but releases keep coming.

> **STOP** — Try `Ctrl+A` then `Ctrl+E` in your session. Small thing, but muscle memory here saves keystrokes in every future module.

### 1.12 Session craft updates (v2.1.116 – v2.1.119)

Claude Code ships small session-interaction improvements between releases. Here's a digest of what's landed since v2.1.114 — skim it once, then move on. You'll hit most of these naturally in later modules.

**Usage dashboard unified.** `/cost` and `/stats` are merged into `/usage` (v2.1.118). Old commands still work as aliases. `/usage` now shows plan limits, token cost, 5-hour + weekly usage, session history, and model preferences in one place.

**Vim visual modes.** If you use vim input mode, `v` enters character-wise visual mode and `V` enters line-wise visual mode (v2.1.118). Esc in INSERT no longer pulls queued messages back into the buffer (v2.1.119).

**Theme customization.** `/theme` creates and switches named custom themes; plugins can ship themes via a `themes/` directory (v2.1.118). `/color` syncs the per-session accent color to claude.ai/code when Remote Control is connected.

**Model selection persists.** `/model` remembers your choice across restarts (v2.1.117). Set `ANTHROPIC_DEFAULT_OPUS_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL` or `ANTHROPIC_DEFAULT_HAIKU_MODEL` to a model ID to pin the version that the alias uses. Each model has its own default effort level; run `/effort` to see yours. The startup header flags when your active model was selected by project or managed settings.

**`/config` persists.** As of v2.1.119, `/config` changes (theme, editor mode, verbose output) write to `~/.claude/settings.json` instead of reverting on restart.

**Session resume smarter.** `--continue` and `--resume` now find sessions that added the current directory via `/add-dir` (v2.1.118). `/resume` offers a summarized restore for stale, large sessions (v2.1.117), and runs up to 67% faster on large sessions (v2.1.116).

**Two new env vars.**
- `CLAUDE_CODE_HIDE_CWD=1` hides the working directory in the startup logo — useful when screen-sharing or pairing over a call.
- `DISABLE_UPDATES=1` blocks every update path (`claude update`, background checks, plugin auto-updates). Stricter than `DISABLE_AUTOUPDATER` (which only blocks automatic upgrades).

Run `/usage` now to see the merged dashboard.

### Shell tools you'll need later

Module 5 (Hooks) uses **`jq`** to parse JSON from hook stdin. If you don't already have it, install now so you're not blocked later:

- **macOS:** `brew install jq`
- **Ubuntu/Debian:** `sudo apt install jq`
- **Windows (Git Bash):** `choco install jq` (requires [Chocolatey](https://chocolatey.org/install)) or download from https://jqlang.github.io/jq/download/. Module 5 also shows a Python fallback if you'd rather skip the install.

Verify with `jq --version`.

### Windows setup — one-time fixes for Git Bash / MSYS

Skip this section if you're on macOS or Linux. Windows users: these four tweaks prevent friction you'll otherwise hit in Modules 2, 5, and 6.

**1. Default branch.** Later modules use `main` as the branch name. Git's default on Windows is `master`:

```bash
git config --global init.defaultBranch main
```

Run this once; every new `git init` now uses `main`. If you already created a repo as `master`, rename with `git branch -m master main`.

**2. Line endings.** Git will show `warning: LF will be replaced by CRLF` on every commit — this is informational, not an error. To acknowledge and stop worrying:

```bash
git config --global core.autocrlf true
```

This converts line endings on checkout (CRLF for Windows tools) and commit (LF for the repo). If your team uses LF everywhere, set `core.autocrlf input` instead.

**3. `cmd /c` wrapper for npx.** Several `claude mcp add` commands in Module 6 prefix `npx` with `cmd /c`:

```
claude mcp add --transport stdio fs -- cmd /c npx -y @modelcontextprotocol/server-filesystem .
```

The `cmd /c` tells Git Bash to invoke `npx` through the native Windows `cmd` shell, which is how `npx` is typically installed on Windows. Without it, you may hit "command not found." macOS/Linux users drop `cmd /c`.

**Stuck?** In a session that you start in the course root, `/stuck` re-explains any of the above for your specific platform.

**4. Windows path translation for hook scripts.** Git Bash sets `$CLAUDE_PROJECT_DIR` to a POSIX-style path like `/c/Users/you/project`. Native Windows tools (Python, PowerShell) expect `C:\Users\you\project`. When a hook script pipes `$CLAUDE_PROJECT_DIR` into native tools, convert with `cygpath`:

```bash
# In a hook script:
PROJECT_DIR_WIN=$(cygpath -w "$CLAUDE_PROJECT_DIR")
python "$PROJECT_DIR_WIN\\scripts\\check.py"
```

Module 5 revisits this at the first hook script that pipes into Python.

### 1.13 Session-craft updates (v2.1.120 - v2.1.123)

A few small but useful improvements have shipped since v2.1.119:

**`/resume` finds sessions by PR URL.** Paste any pull-request URL into the `/resume` search box -- GitHub, GitHub Enterprise, GitLab, or Bitbucket -- and Claude Code finds the session that produced it (v2.1.122). Useful when a teammate sends you a PR and you want the session history that built it.

**Windows: PowerShell as a built-in fallback.** Git for Windows is no longer a hard requirement. When Git Bash is missing, Claude Code automatically uses PowerShell as the shell tool (v2.1.120). The curriculum still recommends Git Bash because module examples assume POSIX-style commands -- but if you land on a clean Windows machine without it, you can still get started.

> **STOP** -- If you have any past PRs, try pasting one into `/resume` and confirm it finds the session. Otherwise, just run `/resume` once to see the picker.

### 1.14 Env vars that tune the CLI

Three new environment variables for fine-tuning the CLI:

**`CLAUDE_CODE_DISABLE_ALTERNATE_SCREEN=1`** (v2.1.132). Opts out of the fullscreen alternate-screen renderer and keeps the conversation in the terminal's native scrollback. Useful when you rely on terminal scrollback to search or copy past output.

**`CLAUDE_CODE_FORCE_SYNC_OUTPUT=1`** (v2.1.129). Force-enables synchronized terminal output on terminals where auto-detection misses (Emacs `eat`, certain hosted terminals). Set this if you see flicker or torn output.

**`CLAUDE_CODE_PACKAGE_MANAGER_AUTO_UPDATE`** (v2.1.129). On Homebrew or WinGet installations, Claude Code runs the upgrade command in the background and prompts to restart when a new version is ready. No effect on npm-installed deployments.

> **STOP** -- Pick whichever feels useful (or skip all if none apply) and add it to your shell profile (`~/.bashrc`, `~/.zshrc`, or PowerShell `$PROFILE`). Restart your session to verify.

### 1.15 Cleanup with `claude purge`

`claude purge [path]` (before v2.1.288: `claude project purge`) deletes the local Claude Code state of one project: transcripts, **auto memory** (the notes Claude saved about the project), tasks, file history, its prompt history lines, and its entry in `~/.claude.json` (trust, history and MCP servers). It does NOT touch your code, your project's `.claude/` directory, or `CLAUDE.md`. Without a path, it opens a list of all your projects, so always give the path.

**Careful:** without `--dry-run`, this deletes the saved conversations for the project, and you cannot undo it. Do not use `-y` or `--all` in this course.

Flags:
- `--dry-run` previews what would be deleted
- `-y` / `--yes` skips confirmation
- `-i` / `--interactive` steps through the deletion plan one item at a time
- `--all` purges every project's state (deletes the entire `~/.claude/projects/` tree)

Useful when archiving an old codebase, freeing disk after long sessions, or scrubbing transcripts before handing off code.

> **STOP** -- In a normal terminal (not inside Claude Code), run `claude purge "<full path of the folder where you started Claude>" --dry-run`. If you came through `/start`, that is the course folder (`cc-self-train`). The command exits with an error if no saved state matches the path. Read the output. Confirm nothing in your project tree itself shows up -- only Claude Code's own state, such as transcripts and auto memory under `~/.claude/projects/` and the project's entry in `~/.claude.json`.

### 1.16 Windows: the PowerShell tool

(Mac/Linux learners: skim and continue.)

Two recent Windows-shell changes:

**PowerShell 7 detection expanded** (v2.1.126). Claude Code now finds `pwsh` installations from Microsoft Store, MSI installs without PATH, and .NET global tool installs -- not just standard PATH entries.

**PowerShell tool beside Bash.** On Windows with Git Bash, the PowerShell tool is on by default for claude.ai and Console accounts. It is a separate tool: Bash commands still run in Bash. If Git Bash is missing, Claude Code uses PowerShell as the shell tool. Set `CLAUDE_CODE_USE_POWERSHELL_TOOL=0` to turn the PowerShell tool off when you have Git Bash.

> **STOP** -- Windows users: you do not need to set anything. Mac/Linux users: continue.

### Checkpoint

You just configured Claude Code for your existing project, taught it about your codebase, and made your first commit. That is a real foundation -- everything from here builds on it.

- [ ] Your project directory has `git init` completed (or was already a git repo)
- [ ] `CLAUDE.md` exists and accurately describes your project
- [ ] Claude can describe your project structure, languages, and entry points correctly
- [ ] You ran `/init` and `/memory` successfully
- [ ] You tried all keyboard shortcuts from the table above
- [ ] You know how to exit (`Ctrl+D`) and resume (`claude -c`) a session
- [ ] You made your first commit with Claude Code configuration
- [ ] Tried `/color` and `/effort` to customize your session
- [ ] Tried one of the new readline shortcuts (`Ctrl+A`, `Ctrl+E`, or `Ctrl+U`)
- [ ] Ran `/usage` (replaces `/cost` + `/stats`) and spotted the 5-hour + weekly indicators
- [ ] Tried `/resume` (the picker, or paste a PR URL to find the session that built it)
- [ ] Considered the new tuning env vars (`CLAUDE_CODE_DISABLE_ALTERNATE_SCREEN`, `CLAUDE_CODE_FORCE_SYNC_OUTPUT`, `CLAUDE_CODE_PACKAGE_MANAGER_AUTO_UPDATE`) and set or skipped each
- [ ] Ran `claude purge "<full path of the folder where you started Claude>" --dry-run` and reviewed what would be deleted
- [ ] (Windows) Read how the PowerShell tool works beside the Bash tool
