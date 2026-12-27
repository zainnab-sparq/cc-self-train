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

**Which folder?** The steps in this module assume that you started Claude in the course root (`cc-self-train`). Claude Code loads `.claude/settings.json` from that folder. Your program is in `workspace/canvas-site/`, so the prompts name that path. If you started Claude inside the project folder, remove `workspace/canvas-site/` from the paths.

### 9.1 Tasks System Overview

<!-- guide-only -->
**Why this step:** Tasks give Claude Code a built-in project management system. Instead of keeping a mental checklist of what needs to happen, you define tasks with explicit dependencies -- task B cannot start until task A finishes. This prevents Claude from jumping ahead or working on things out of order, which is especially important for multi-step features like building a contact form.
<!-- /guide-only -->

Tasks replace the old TODO system. They provide:
- Dependency graphs (task A blocks task B)
- Cross-session persistence (stored on disk at `~/.claude/tasks/`)
- Multi-agent collaboration (shared task lists)
- Progress tracking visible in the terminal

Press `Ctrl+T` to toggle the task list view. It shows up to five tasks at a time, and nothing until Claude creates tasks. To see all tasks, ask Claude: "show me all tasks".

### 9.2 Cross-Session Persistence

In a normal terminal session, Claude has the Task tools by default only on Opus 4.7, Sonnet 4.6, Haiku 4.5 and earlier models. On newer models, turn them on with `CLAUDE_CODE_ENABLE_TODO_TOOLS=1`. Without it, Claude creates no tasks and `Ctrl+T` shows nothing.

To share a task list across sessions, also set `CLAUDE_CODE_TASK_LIST_ID`. Set the variables before Claude Code starts. Type `/exit` to leave the running session. Then run this command in the same folder:

```bash
CLAUDE_CODE_ENABLE_TODO_TOOLS=1 CLAUDE_CODE_TASK_LIST_ID=canvas-contact claude --resume
```

In Windows PowerShell:

```powershell
$env:CLAUDE_CODE_ENABLE_TODO_TOOLS = "1"
$env:CLAUDE_CODE_TASK_LIST_ID = "canvas-contact"
claude --resume
```

`--resume` shows a list of your sessions. Select the one that you left, and the conversation continues. To start a new conversation, leave out `--resume`. In PowerShell, the variables stay set until you close the window.

Any session started with this ID shares the same task list. This enables
multiple Claude instances to coordinate work. In a second terminal, use the same
two variables and leave out `--resume`.

<!-- guide-only -->
**Why this step:** Cross-session persistence means you can close Claude Code, come back tomorrow, and your task list is still there. It also means multiple Claude instances can share the same task list -- you will use this in Module 10 for parallel development with git worktrees.
<!-- /guide-only -->

### 9.3 Build a Multi-Step Pipeline

Create a task chain for building the contact form end-to-end. Describe the steps and their dependencies to Claude:

```
I want to build a contact form in workspace/canvas-site/ as a multi-step task pipeline. The steps are: design the form layout first, then create the HTML, then style it with CSS, then write JS validation, then add success/error states, then test everything. Each step depends on the previous one. Create these as tasks with blockedBy dependencies.
```

Press `Ctrl+T` to see tasks in the status area. Then tell Claude to execute:

```
Work through the contact form pipeline. Execute each task in dependency order.
```

**STOP -- What you just did:** You created a dependency graph where each task explicitly blocks the next. Task 3 ("Style form with CSS") cannot start until task 2 ("Create HTML form") is complete. Claude respects these dependencies automatically -- it will not jump to styling before the HTML exists. Press `Ctrl+T` to see the task list update in real time as each task completes. This is how you manage complex, multi-step features without losing track of progress.

**Quick check before continuing:**
- [ ] All 6 contact form tasks were created with `blockedBy` dependencies
- [ ] `Ctrl+T` shows the task list in the terminal status area
- [ ] Tasks executed in order (no blocked task ran before its dependency completed)
- [ ] The contact form page exists with HTML, CSS, and basic structure

### 9.4 TDD Workflow: Build with Tests First

**Turn the hooks off for the TDD steps.** A red test fails on purpose, but the Stop hooks from Modules 5 and 7 can send Claude back to work before you see it. Ask Claude:

```
Add "disableAllHooks": true to .claude/settings.local.json in the folder where I started you. Create the file if it does not exist, and keep the other entries.
```

This turns off all hooks, also the course hooks and the deny guard from Module 7, and your custom status line. The setting is in a file, so the hooks also stay off in new sessions until you remove it. Read each permission prompt. You turn the hooks on again at the end of 9.4a. If you stop before that, do the step "Turn the hooks on again" first.

Use strict test-driven development to build the form validation. Since this
is plain JavaScript, you will use a simple browser-based test runner.

Tell Claude you want to do strict TDD and describe the test cases:

```
Let's build form validation with strict TDD. First, create a workspace/canvas-site/test.html file that acts as a simple test runner -- loads the validation script, runs assertions, and shows pass/fail in the browser. I want test cases for email validation, required field checks, XSS prevention on the name field, message length limits, and correct error messages. Write the test runner and the first failing test now -- do NOT write any validation code yet.
```

The key discipline: Claude writes a test first, you verify it fails in the browser (red), then Claude writes the minimum code to pass, you verify it passes (green), then refactor. Push back if Claude tries to write all the validation code at once.

Let Claude work through the TDD cycle. For each test:
1. Claude writes the test
2. You open workspace/canvas-site/test.html in the browser (it should show red/fail)
3. Claude writes just enough code to pass
4. Refresh the browser (should show green/pass)
5. Refactor

This enforces disciplined development and gives you a solid test suite.

**STOP -- What you just did:** You used TDD (test-driven development) with Claude Code. The discipline is critical: write the test *first*, see it fail, *then* write the minimum code to pass. This prevents Claude from writing a monolithic validation function and then backfilling tests. The browser-based test runner (`test.html`) is your verification -- you can see red/green status with every refresh. TDD with Claude Code is one of the most effective development patterns because it forces both you and Claude to think about behavior before implementation.

Ready to add a SubagentStop hook for verifying agent output?

**Why this step (for the next section):** SubagentStop hooks verify that subagents actually completed their work properly. Without this check, a subagent could fail silently or return incomplete results, and you might not notice.

### 9.4a Walkthrough: one worked TDD cycle

Before Claude runs the full pipeline, walk through a single test end to end by hand. Three moves: RED, GREEN, REFACTOR.

**RED — write a failing test first.**

```
Add exactly one test to workspace/canvas-site/test.html: assert that validateEmail("notAnEmail") returns {valid: false, error: "Invalid email format"}. Do NOT write validateEmail yet.
```

Open `workspace/canvas-site/test.html`. You should see red — `ReferenceError: validateEmail is not defined`. If it passes, something is wrong.

**GREEN — minimum code to pass.**

```
Write the smallest validateEmail that makes the failing test pass. Handle only the case the test covers -- nothing else.
```

Claude writes about three lines. Refresh the browser: green. Don't add behavior the tests don't ask for; later tests will surface other cases.

**REFACTOR — improve without changing behavior.**

```
Refactor validateEmail for clarity -- extract the pattern to a named regex. All existing tests must still pass.
```

Refresh: still green. That's a complete red-green-refactor cycle on one named behavior.

**Why this matters.** Without TDD, Claude will happily write a 50-line validator covering every case it imagines, most of them wrong, and then claim it's done. TDD forces one test at a time. Each test names one behavior. Each implementation covers exactly what the tests require. The final function is exactly as large as your tests demand -- not larger.

**STOP -- What you just did:** You saw the full red/green/refactor loop on one test case. The remaining tests (required fields, XSS prevention, length limits) run through the same loop -- each cycle short, each forcing you to decide "what's the next behavior?" before Claude writes code. That cadence is the discipline.

**Turn the hooks on again.** When your TDD cycles are finished and all tests pass, ask Claude:

```
Remove "disableAllHooks" from .claude/settings.local.json. Keep the other entries.
```

Then type `/hooks` to see that your hooks are back.

### 9.5 Stop and SubagentStop Hooks for Verification

Add a SubagentStop hook that verifies subagent output. Describe the check to Claude:

```
Add a SubagentStop hook to .claude/settings.json with type 'prompt' and the matcher '.+' that evaluates whether a subagent actually completed its task. It should check last_assistant_message in the hook input -- did it produce output? Were there errors? Is the work complete? It should respond with ok true or ok false with a reason. When stop_hook_active is true, it should respond with ok true. Keep the hooks that are there.
```

The matcher `.+` limits the hook to subagents that have a type name. Claude Code also fires SubagentStop for some of its own internal agents, and their type is normally empty. The hook model gets the hook input and your prompt, so it judges by what the subagent reports in its last message.

Test it: ask Claude to run one of your Module 8 agents on a small task.

**Keep or remove:** keep this hook for the checkpoint and Module 10. It calls a model each time a subagent finishes. To remove it later, delete its entry from `hooks.SubagentStop` in `.claude/settings.json`.

**STOP -- What you just did:** You added a SubagentStop hook that acts as a quality gate for subagent output. This is a prompt-based hook (using an LLM to evaluate) rather than a script-based hook -- because determining whether a subagent "completed its task" requires judgment, not just string matching. This closes the loop on subagent reliability: you delegate work to a subagent, and the hook checks its report before the result comes back.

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
/goal a Node script that runs the form-validation tests in workspace/canvas-site/ exits 0, or stop after 20 turns
```

A live overlay shows elapsed time, turns, and token spend. `/goal` (no args) reports status; `/goal clear` cancels an unmet goal. Write conditions Claude can prove from the transcript (e.g., "`npm test` exits 0") and bound long ones ("or stop after 20 turns"). Works in interactive, `-p`, and Remote Control. Gotcha: it's unavailable when `disableAllHooks` or `allowManagedHooksOnly` is set, since it relies on an internal Stop hook.

> **STOP** -- Set a small `/goal` with a clear, provable end state (e.g., a specific test passing). Let it run a turn or two, then `/goal clear`.

### Checkpoint

Task pipelines, TDD, and quality gates on subagent output. You are managing complex work the way professional teams do.

- [ ] You created a multi-step task pipeline with dependencies
- [ ] Tasks appeared in the terminal status area (`Ctrl+T`)
- [ ] Tasks executed in dependency order (blocked tasks waited)
- [ ] You built form validation using strict TDD (test first, then implement)
- [ ] All form validation tests pass in the browser
- [ ] You understand cross-session persistence with `CLAUDE_CODE_TASK_LIST_ID`
- [ ] SubagentStop hook verifies subagent completion
- [ ] The hooks are on again after the TDD steps (`/hooks` lists them)
- [ ] Tried `/loop` for a recurring task
- [ ] Know what `cleanupPeriodDays` does (30 days is the default, so you do not need to set it)
- [ ] Used `/goal` with a provable condition and know how it differs from `/loop`
