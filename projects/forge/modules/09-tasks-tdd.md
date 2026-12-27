# Module 9 -- Tasks and TDD

<!-- progress:start -->
**Progress:** Module 9 of 10 `[█████████░]` 90%

**Estimated time:** ~45-60 min
<!-- progress:end -->

<details>
<summary>What you’ll use in this module</summary>

**CC features:** Tasks system, `TaskCreate`, dependencies/blockedBy,
cross-session persistence, TDD loops, SubagentStop

**Persona -- Peer:** Terse guidance, point to docs, let them debug first. "Your call", "What would you do here?"

</details>

**Which folder?** The steps in this module assume that you started Claude in the course root (`cc-self-train`). Claude Code loads `.claude/settings.json` from that folder. Your program is in `workspace/forge-toolkit/`, so the prompts name that path. If you started Claude inside the project folder, remove `workspace/forge-toolkit/` from the paths.

### 9.1 Tasks System Overview

<!-- guide-only -->
**Why this step:** Up to now, you have been giving Claude one instruction at a time. Tasks let you define a *plan of work* with dependencies -- "do A, then B (which needs A), then C (which needs B)." Claude tracks progress, respects the dependency order, and persists the task list across sessions. This is how you manage multi-step work that spans hours or days.
<!-- /guide-only -->

Tasks replace the old TODO system. They provide:
- Dependency graphs (task A blocks task B)
- Cross-session persistence (stored on disk at `~/.claude/tasks/`)
- Multi-agent collaboration (shared task lists)
- Progress tracking visible in the terminal

Press `Ctrl+T` to toggle the task list view. It shows up to five tasks at a time, and nothing until Claude creates tasks. To see all tasks, ask Claude: "show me all tasks".

### 9.2 Cross-Session Persistence

<!-- guide-only -->
**Why this step:** By default, tasks live only in the current session. But real projects span multiple sessions -- you might define tasks today and work through them tomorrow. Cross-session persistence solves this. It also enables a powerful pattern: multiple Claude instances sharing the same task list, coordinating work across parallel sessions.
<!-- /guide-only -->

In a normal terminal session, Claude has the Task tools by default only on Opus 4.7, Sonnet 4.6, Haiku 4.5 and earlier models. On newer models, turn them on with `CLAUDE_CODE_ENABLE_TODO_TOOLS=1`. Without it, Claude creates no tasks and `Ctrl+T` shows nothing.

To share a task list across sessions, also set `CLAUDE_CODE_TASK_LIST_ID`. Set the variables before Claude Code starts. Type `/exit` to leave the running session. Then run this command in the same folder:

```bash
CLAUDE_CODE_ENABLE_TODO_TOOLS=1 CLAUDE_CODE_TASK_LIST_ID=forge-import claude --resume
```

In Windows PowerShell:

```powershell
$env:CLAUDE_CODE_ENABLE_TODO_TOOLS = "1"
$env:CLAUDE_CODE_TASK_LIST_ID = "forge-import"
claude --resume
```

`--resume` shows a list of your sessions. Select the one that you left, and the conversation continues. To start a new conversation, leave out `--resume`. In PowerShell, the variables stay set until you close the window.

Any session started with this ID shares the same task list. This enables
multiple Claude instances to coordinate work. In a second terminal, use the same
two variables and leave out `--resume`.

### 9.3 Build a Multi-Step Pipeline

Describe a multi-step import pipeline to Claude. Walk through the steps you envision -- scanning a directory for markdown files, parsing them, validating the data, importing into storage, rebuilding the index, and generating a report. Tell Claude about the dependencies between steps.

"Create a task list for importing markdown files as notes. I need these steps in order: scan the workspace/forge-toolkit/imports/ directory for .md files, parse title/body/tags from each one, validate the data, import into the forge database, rebuild the search index, and generate a summary report. Each step depends on the one before it. Use TaskCreate with blockedBy dependencies."

Press `Ctrl+T` to see tasks in the status area. Before executing, you need test data:

"Create a workspace/forge-toolkit/imports/ directory with 5 sample markdown files that have YAML frontmatter (title, tags) and varied body content for testing."

Then tell Claude to execute the pipeline:

"Execute the import pipeline. Work through each task in order."

**STOP -- What you just did:** You created a dependency graph of tasks and watched Claude execute them in order. Task 2 waited for Task 1 to complete, Task 3 waited for Task 2, and so on. The `blockedBy` field is what makes this work -- it tells the tasks system which tasks must finish before others can start. Press `Ctrl+T` to see the visual progress tracker. This is how you break down complex features into manageable, ordered steps.

**Quick check before continuing:**
- [ ] All six import pipeline tasks completed in dependency order
- [ ] `Ctrl+T` shows the task list with completion status
- [ ] The sample markdown files were successfully imported into forge

### 9.4 TDD Workflow: Build with Tests First

<!-- guide-only -->
**Why this step:** Test-driven development (TDD) flips the usual order: you write the test *first*, watch it fail, then write just enough code to make it pass. With Claude Code, TDD is especially effective because Claude can see the failing test, understand what is expected, and write precisely the code needed. This prevents over-engineering and gives you a comprehensive test suite as a side effect.
<!-- /guide-only -->

**Turn the hooks off for the TDD steps.** A red test fails on purpose, but the Stop hooks from Modules 5 and 7 can send Claude back to work before you see it. Ask Claude:

```
Add "disableAllHooks": true to .claude/settings.local.json in the folder where I started you. Create the file if it does not exist, and keep the other entries.
```

This turns off all hooks, also the course hooks and the deny guard from Module 7, and your custom status line. The setting is in a file, so the hooks also stay off in new sessions until you remove it. Read each permission prompt. You turn the hooks on again at the end of 9.4a. If you stop before that, do the step "Turn the hooks on again" first.

Use strict test-driven development to build a new feature -- fuzzy search. Explain the TDD workflow to Claude and describe the search behavior you want. Be clear about the discipline: test first, then code, never the other way around.

"Let's build smart search with fuzzy matching in workspace/forge-toolkit/ using strict TDD. The rules: write a failing test first, run it to confirm it fails, write the minimum code to make it pass, run it to confirm it passes, refactor if needed, then repeat. I want fuzzy search to handle typos like 'ntes' matching 'notes', abbreviations like 'py snippet' matching Python snippets, and be case-insensitive. Start with the first failing test -- do NOT write any implementation yet."

Let Claude work through the TDD cycle. For each test case:
1. Claude writes the test
2. You or Claude runs it (it should fail)
3. Claude writes just enough code to pass
4. Run tests again (should pass)
5. Refactor

This enforces disciplined development and gives you a solid test suite.

**STOP -- What you just did:** You experienced the TDD cycle with Claude Code: write a failing test, run it (red), write minimal code to pass (green), refactor if needed. Each cycle produces both working code and a test that proves it works. After several cycles, you have a fuzzy search feature with comprehensive test coverage. This discipline is worth practicing -- it is one of the most reliable ways to build correct software, and Claude Code makes the cycle fast because Claude can see the test failure and write targeted fixes.

Want to add verification hooks for subagent output?

### 9.4a Walkthrough: one worked TDD cycle

Before Claude runs the full pipeline, walk through a single test end to end by hand. Three moves: RED, GREEN, REFACTOR.

**RED — write a failing test first.**

```
Add exactly one test in workspace/forge-toolkit/: assert that validateItemTitle("") returns {valid: false, error: "Title is required"}. Do NOT write validateItemTitle yet.
```

Run your tests: `! (cd workspace/forge-toolkit && <your test command>)`. You should see red — "validateItemTitle is not defined" or the test-framework equivalent. If it passes, something is wrong.

**GREEN — minimum code to pass.**

```
Write the smallest validateItemTitle that makes the failing test pass. Handle only the empty-string case -- nothing else.
```

Claude writes about three lines. Run tests: green. Don't add behavior the tests don't ask for; later tests will surface other cases.

**REFACTOR — improve without changing behavior.**

```
Refactor validateItemTitle for clarity -- pull the validation rule into a named constant if it helps. All existing tests must still pass.
```

Run tests: still green. That's a complete red-green-refactor cycle on one named behavior.

**Why this matters.** Without TDD, Claude will happily write a 50-line validator covering every case it imagines, most of them wrong, and then claim it's done. TDD forces one test at a time. Each test names one behavior. Each implementation covers exactly what the tests require. The final function is exactly as large as your tests demand -- not larger.

**STOP -- What you just did:** You saw the full red/green/refactor loop on one test case. The remaining tests (URL validation for bookmarks, tag format, length limits) run through the same loop -- each cycle short, each forcing you to decide "what's the next behavior?" before Claude writes code. That cadence is the discipline.

**Turn the hooks on again.** When your TDD cycles are finished and all tests pass, ask Claude:

```
Remove "disableAllHooks" from .claude/settings.local.json. Keep the other entries.
```

Then type `/hooks` to see that your hooks are back.

### 9.5 Stop and SubagentStop Hooks for Verification

Add a quality gate for subagent output. Ask Claude to create a SubagentStop hook that verifies subagents actually completed their tasks before returning results.

"Add a SubagentStop hook to .claude/settings.json with type: prompt and the matcher '.+' that evaluates whether the subagent completed its task. It should check last_assistant_message in the hook input: Did it produce output? Were there errors? Is the work complete? It should respond ok: true or ok: false with a reason. When stop_hook_active is true, it should respond ok: true. Keep the hooks that are there."

The matcher `.+` limits the hook to subagents that have a type name. Claude Code also fires SubagentStop for some of its own internal agents, and their type is normally empty. The hook model gets the hook input and your prompt, so it judges by what the subagent reports in its last message.

Test it: ask Claude to run one of your Module 8 agents on a small task.

**Keep or remove:** keep this hook for the checkpoint and Module 10. It calls a model each time a subagent finishes. To remove it later, delete its entry from `hooks.SubagentStop` in `.claude/settings.json`.

**STOP -- What you just did:** You added a quality gate that runs every time a subagent finishes. The SubagentStop hook uses a prompt (not a script) to evaluate whether the subagent actually completed its task. This catches a common problem: subagents that return partial results or silently fail. In production workflows with multiple agents, this step catches incomplete reports before you pass the output downstream.

### 9.6 Recurring Tasks with /loop & Cron

Two new tools for recurring automation within a session:

**`/loop`** (v2.1.71) — run a prompt or slash command on a recurring interval. Examples:
- `/loop 5m check the deploy` — runs every 5 minutes
- `/loop 10m /doctor` — runs `/doctor` every 10 minutes
- If you leave out the interval, Claude chooses the delay after each run, between one minute and one hour

**Cron scheduling** (v2.1.71) — create recurring prompts using cron-style scheduling within a session. More flexible than `/loop` for complex schedules.

**`CLAUDE_CODE_DISABLE_CRON`** (v2.1.72) — set this env var to `1` to immediately stop all scheduled cron jobs mid-session.

Try `/loop` with a monitoring task that makes sense for your project. When you are done, ask Claude to cancel the loop.

- `/proactive` is now an alias for `/loop` (v2.1.105) -- use whichever name feels more natural.
- `--resume`/`--continue` restores unexpired scheduled tasks (v2.1.110), such as `/loop 5m`. To restart a loop without an interval, run its `/loop` command again.

### 9.7 /loop cancellation and wakeup banner (v2.1.113)

Two small `/loop` refinements worth noting:

- **Esc stops a loop without an interval.** While the loop waits for its next run, press `Esc` on an empty prompt. `Esc` does not stop a loop with an interval, such as `/loop 5m`. Ask Claude to cancel it, or select it in `/tasks` and press `x`. A loop that you do not cancel ends after 30 days.
- **Wakeup banner.** When a scheduled `/loop` fires, Claude displays "Claude resuming /loop wakeup" so you can tell the current turn is from the schedule rather than fresh input.

If you wire a long-running `/loop` for TDD verification or deployment polling, cancel it when the work is done.

### 9.8 `cleanupPeriodDays` retention + stable TaskList ordering (v2.1.117, v2.1.119)

Two settings-layer updates that affect how task data ages:

**`cleanupPeriodDays` now sweeps tasks and shell-snapshots too** (v2.1.117). The setting in `~/.claude/settings.json` controls how long Claude Code keeps local session artifacts before pruning them. It used to cover conversations only, so a long-running install could accumulate megabytes of dead `~/.claude/tasks/` metadata and shell snapshots that never got cleaned up. Now the same window applies to all three. In `~/.claude/settings.json`:

```json
{
  "cleanupPeriodDays": 30
}
```

30 days is the default, and the minimum is 1. If you rely on re-opening old tasks across months, bump it higher. A lower value deletes old conversations of all your projects without a message. To go back to the default, delete the line.

**`TaskList` returns stable order** (v2.1.119). `TaskList` previously returned tasks in arbitrary filesystem order — "first" could be anything. Now the tasks are sorted by ID. Matters if you have scripts or skills that iterate `TaskList` and expect consistent results across runs.

### 9.9 `/goal`: work until a condition is met

`/goal` (v2.1.139) sets a verifiable completion condition and Claude keeps working across turns until it's met -- a fast model checks after each turn and feeds its reasoning back if the condition fails. This is different from `/loop`, which reruns on a fixed *time interval* regardless of state.

```
/goal all fuzzy-search tests in workspace/forge-toolkit/ pass and lint is clean, or stop after 20 turns
```

A live overlay shows elapsed time, turns, and token spend. `/goal` (no args) reports status; `/goal clear` cancels an unmet goal. Write conditions Claude can prove from the transcript (e.g., "`npm test` exits 0") and bound long ones ("or stop after 20 turns"). Works in interactive, `-p`, and Remote Control. Gotcha: it's unavailable when `disableAllHooks` or `allowManagedHooksOnly` is set, since it relies on an internal Stop hook.

> **STOP** -- Set a small `/goal` with a clear, provable end state (e.g., a specific test passing). Let it run a turn or two, then `/goal clear`.

### Checkpoint

Task pipelines, TDD, and subagent quality gates. Your toolkit now builds itself with the same rigor as production software.

- [ ] You created a multi-step task pipeline with dependencies
- [ ] Tasks appeared in the terminal status area (`Ctrl+T`)
- [ ] Tasks executed in dependency order (blocked tasks waited)
- [ ] You built fuzzy search using strict TDD (test first, then implement)
- [ ] All fuzzy search tests pass
- [ ] You understand cross-session persistence with `CLAUDE_CODE_TASK_LIST_ID`
- [ ] SubagentStop hook verifies subagent completion
- [ ] The hooks are on again after the TDD steps (`/hooks` lists them)
- [ ] Tried `/loop` for a recurring task
- [ ] Know what `cleanupPeriodDays` does (30 days is the default, so you do not need to set it)
- [ ] Used `/goal` with a provable condition and know how it differs from `/loop`
