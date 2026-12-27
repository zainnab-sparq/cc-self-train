# Module 9 -- Tasks & TDD

<!-- progress:start -->
**Progress:** Module 9 of 10 `[█████████░]` 90%

**Estimated time:** ~45-60 min
<!-- progress:end -->

<details>
<summary>What you’ll use in this module</summary>

**CC features:** Tasks system, TaskCreate, dependencies/blockedBy, cross-session persistence, TDD loops, SubagentStop

**Persona -- Peer:** Terse guidance, point to docs, let them debug first. "Your call", "What would you do here?"

</details>

**Which folder?** The steps in this module assume that you started Claude in the course root (`cc-self-train`). Claude Code loads `.claude/settings.json` from that folder. Your program is in `workspace/nexus-gateway/`, so the prompts name that path. If you started Claude inside the project folder, remove `workspace/nexus-gateway/` from the paths.

### 9.1 Tasks System Overview

Tasks replace the old "Todos" system. Key differences: dependency graphs (DAG structure where tasks can block other tasks), filesystem persistence (`~/.claude/tasks`), cross-session sharing (multiple Claude instances on one task list), and broadcast updates.

<!-- guide-only -->
**Why this step:** Up to now, each conversation with Claude has been self-contained. Tasks persist across sessions and even across multiple Claude instances. This means you can start building a feature, close your laptop, come back tomorrow, and Claude picks up exactly where you left off -- with the same task list, the same dependency graph, the same progress.
<!-- /guide-only -->

### 9.2 Cross-Session Persistence

In a normal terminal session, Claude has the Task tools by default only on Opus 4.7, Sonnet 4.6, Haiku 4.5 and earlier models. On newer models, turn them on with `CLAUDE_CODE_ENABLE_TODO_TOOLS=1`. Without it, Claude creates no tasks and `Ctrl+T` shows nothing.

To share a task list across sessions, also set `CLAUDE_CODE_TASK_LIST_ID`. Set the variables before Claude Code starts. Type `/exit` to leave the running session. Then run this command in the same folder:

```bash
CLAUDE_CODE_ENABLE_TODO_TOOLS=1 CLAUDE_CODE_TASK_LIST_ID=nexus-middleware claude --resume
```

In Windows PowerShell:

```powershell
$env:CLAUDE_CODE_ENABLE_TODO_TOOLS = "1"
$env:CLAUDE_CODE_TASK_LIST_ID = "nexus-middleware"
claude --resume
```

`--resume` shows a list of your sessions. Select the one that you left, and the conversation continues. To start a new conversation, leave out `--resume`. In PowerShell, the variables stay set until you close the window.

Any tasks created are stored under that ID. Another terminal with the same two variables sees the same tasks. Leave out `--resume` there.

### 9.3 Multi-Step Pipeline -- Add Middleware System

Describe the middleware system you want to build and ask Claude to break it into a task list with dependencies. Explain the high-level pieces -- a middleware interface, a couple of concrete middleware implementations, wiring them into the pipeline, and integration tests.

```
I want to add a middleware system to the gateway in workspace/nexus-gateway/. Use TaskCreate to break this into a task list with dependencies. I need: defining the middleware interface (how functions are called, ordering), implementing a logging middleware, implementing an auth middleware that checks for API keys, wiring the middleware chain into the request pipeline, and integration tests for the whole thing. Figure out the dependency order -- what blocks what.
```

Claude will create the dependency graph automatically. It will recognize that the logging and auth middleware both depend on the interface definition, and that wiring and tests come after the implementations.

**STOP -- What you just did:** You created a dependency graph (DAG) where tasks explicitly declare what they depend on. Task 4 (wire middleware into the pipeline) cannot start until both Tasks 2 and 3 (logging and auth middleware) are complete. Task 5 (integration tests) waits for Task 4. Claude enforces this ordering automatically -- it will not skip ahead or start a blocked task. This is how you decompose complex features into safe, ordered steps.

Claude creates tasks with explicit dependencies. Task 4 cannot start until both Tasks 2 and 3 are complete. Task 5 cannot start until Task 4 is done.

Press `Ctrl+T` to toggle the task list view in your terminal. It shows up to five tasks at a time. You will see tasks with their status indicators.

Now work through the tasks. Ask Claude to start with the first one and show you the plan before implementing.

```
Start on the first task -- define the middleware interface. Show me the plan before you implement. When a task is complete, commit it in the workspace/nexus-gateway/ repository.
```

After completing each task, Claude automatically marks it done and moves to the next unblocked task.

**Quick check before continuing:**
- [ ] `Ctrl+T` shows the task list with status indicators
- [ ] You have completed at least Tasks 1-3 of the middleware system
- [ ] You can see that Task 4 became unblocked after Tasks 2 and 3 completed
- [ ] Each completed task has a corresponding commit

### 9.4 TDD -- Build Request Validation Middleware

<!-- guide-only -->
**Why this step:** TDD (Test-Driven Development) flips the normal workflow: you write the test first, watch it fail, then write the minimum code to make it pass. This might feel backwards, but it guarantees every feature has a test and prevents over-engineering. Claude is particularly good at this cycle because it can write a precise failing test, then implement exactly what is needed.
<!-- /guide-only -->

**Turn the hooks off for the TDD steps.** A red test fails on purpose, but the Stop hooks from Modules 5 and 7 can send Claude back to work before you see it. Ask Claude:

```
Add "disableAllHooks": true to .claude/settings.local.json in the folder where I started you. Create the file if it does not exist, and keep the other entries.
```

This turns off all hooks, also the course hooks and the deny guard from Module 7, and your custom status line. The setting is in a file, so the hooks also stay off in new sessions until you remove it. Read each permission prompt. You turn the hooks on again at the end of 9.4a. If you stop before that, do the step "Turn the hooks on again" first.

Use strict Test-Driven Development to build one more middleware. Tell Claude you want to follow the red-green-refactor cycle and describe the middleware you are building.

```
Let's build a request validation middleware in workspace/nexus-gateway/ using strict TDD. I want to follow the red-green-refactor cycle: write a failing test first, then the minimum code to pass it, then refactor. The middleware should validate Content-Type for POST/PUT requests, check Content-Length is reasonable, and reject directory traversal in paths. Start with the first failing test, then stop and wait for my OK before you implement. Commit each finished cycle in the workspace/nexus-gateway/ repository.
```

Claude will write a failing test, then ask you to confirm before implementing. Each red-green-refactor cycle should be a separate commit. Work through at least 4 cycles. Notice how each cycle adds exactly one behavior -- this incremental approach keeps the code clean and every feature tested.

**STOP -- What you just did:** You experienced the red-green-refactor TDD cycle with Claude. Each cycle produced a focused commit: failing test, passing implementation, cleanup. Look at your git log (`! git -C workspace/nexus-gateway log --oneline`) -- you should see a clean, incremental history where each commit adds one specific behavior. This is the gold standard for maintainable code, and Claude's tight build-test-commit loop makes it practical rather than tedious.

Ready to add quality gate hooks to the task system?

### 9.4a Walkthrough: one worked TDD cycle

Before Claude runs the full pipeline, walk through a single test end to end by hand. Three moves: RED, GREEN, REFACTOR.

**RED — write a failing test first.**

```
Add exactly one test in workspace/nexus-gateway/: assert that matchRoute({method: "GET", path: "/health"}, routes) returns the /health route config. Do NOT implement matchRoute yet.
```

Run your tests: `! (cd workspace/nexus-gateway && <your test command>)`. You should see red — "matchRoute is not defined" or the test-framework equivalent. If it passes, something is wrong.

**GREEN — minimum code to pass.**

```
Write the smallest matchRoute that makes the failing test pass. Handle only exact path + method match -- no prefix matching, no path parameters, nothing else.
```

Claude writes a few lines. Run tests: green. Don't add behavior the tests don't ask for; later tests will surface prefix matching and path parameters.

**REFACTOR — improve without changing behavior.**

```
Refactor matchRoute for clarity -- extract the match condition into a helper if it helps. All existing tests must still pass.
```

Run tests: still green. That's a complete red-green-refactor cycle on one named behavior.

**Why this matters.** Without TDD, Claude will happily write a 50-line matcher covering every case it imagines -- path parameters, wildcards, query-string handling -- most of them subtly wrong, then claim it's done. TDD forces one test at a time. Each test names one behavior. Each implementation covers exactly what the tests require. The final function is exactly as large as your tests demand -- not larger.

**STOP -- What you just did:** You saw the full red/green/refactor loop on one test case. The remaining tests (prefix match, path parameters, no-match returns null) run through the same loop -- each cycle short, each forcing you to decide "what's the next behavior?" before Claude writes code. That cadence is the discipline.

**Turn the hooks on again.** When your TDD cycles are finished and all tests pass, ask Claude:

```
Remove "disableAllHooks" from .claude/settings.local.json. Keep the other entries.
```

Then type `/hooks` to see that your hooks are back.

### 9.5 Stop and SubagentStop Hooks for Quality

<!-- guide-only -->
**Why this step:** Tasks and TDD work best when there is a quality gate preventing premature completion. The Stop hook checks whether Claude's current task is truly done (tests pass, requirements met). The SubagentStop hook does the same for subagent output. Together, they prevent Claude from marking work as "done" when it is merely "started."
<!-- /guide-only -->

Add hooks that enforce quality during task execution.

**Stop hook** (prompt-based) -- ensure tasks are truly complete:

Add to `hooks` in `.claude/settings.json`. The file already has a `Stop` list with a course hook, and with your hooks from Modules 5 and 7. Add the object that starts with `"hooks"` (everything between the outer `[` and `]`) to that list. Do not write a second `Stop` key, and leave the other entries. This is a fragment, not a complete file:

```json
"Stop": [
  {
    "hooks": [
      {
        "type": "prompt",
        "prompt": "Check if Claude is working on a task list. If yes, evaluate: 1) Is the current task actually complete? 2) Do the tests pass? If Claude waits for an answer from the user, or if a test fails on purpose in a TDD step, respond with {\"ok\": true}. If the current task is not complete or tests are failing, respond with {\"ok\": false, \"reason\": \"Task not complete: <explanation>\"}. Otherwise respond with {\"ok\": true}.",
        "timeout": 30
      }
    ]
  }
]
```

**SubagentStop hook** -- validate subagent output quality. Add this fragment to `hooks` in the same file, with a comma between it and the entry before it:

```json
"SubagentStop": [
  {
    "matcher": ".+",
    "hooks": [
      {
        "type": "prompt",
        "prompt": "Evaluate whether this subagent completed its assigned task successfully. If stop_hook_active is true, respond with {\"ok\": true}. Check last_assistant_message in the hook input: 1) Did it produce the expected output? 2) Are there any errors or incomplete work? 3) Does the output meet quality standards? Respond with {\"ok\": true} if satisfactory, or {\"ok\": false, \"reason\": \"explanation\"} if the subagent should continue.",
        "timeout": 30
      }
    ]
  }
]
```

The matcher `.+` limits the hook to subagents that have a type name. Claude Code also fires SubagentStop for some of its own internal agents, and their type is normally empty. The hook model gets the hook input and your prompt, so it judges by what the subagent reports in its last message.

Test it: ask Claude to run one of your Module 8 agents on a small task.

**Keep or remove:** keep both hooks for the checkpoint and Module 10. They call a model each time Claude or a subagent finishes. To remove them later, delete their entries from `hooks.Stop` and `hooks.SubagentStop`. Turn the hooks off again (see 9.4) before you do more TDD.

**STOP -- What you just did:** You added quality gates at two levels: the Stop hook ensures Claude itself does not prematurely finish a task, and the SubagentStop hook ensures subagents produce complete, quality output before returning control. These hooks close the loop on the task system -- tasks define *what* to do, dependencies define *when* to do it, and quality hooks ensure it is *actually done*. This is the complete automated development pipeline: plan, decompose, implement, verify.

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
/goal all middleware tests in workspace/nexus-gateway/ pass and the gateway builds, or stop after 20 turns
```

A live overlay shows elapsed time, turns, and token spend. `/goal` (no args) reports status; `/goal clear` cancels an unmet goal. Write conditions Claude can prove from the transcript (e.g., "`npm test` exits 0") and bound long ones ("or stop after 20 turns"). Works in interactive, `-p`, and Remote Control. Gotcha: it's unavailable when `disableAllHooks` or `allowManagedHooksOnly` is set, since it relies on an internal Stop hook.

> **STOP** -- Set a small `/goal` with a clear, provable end state (e.g., a specific test passing). Let it run a turn or two, then `/goal clear`.

### Checkpoint

Tasks, TDD, and quality hooks -- the full automated development pipeline. Plan, decompose, implement, verify.

- [ ] You created a task list with dependencies (Tasks 1-5)
- [ ] Tasks display correctly with `Ctrl+T`
- [ ] You completed the middleware system by working through tasks in order
- [ ] You used strict TDD (red-green-refactor) for the validation middleware
- [ ] At least 4 TDD cycles committed separately
- [ ] Stop hook checks task completion
- [ ] SubagentStop hook validates subagent output
- [ ] Middleware system works end-to-end with tests passing
- [ ] Changes committed to git
- [ ] The hooks are on again after the TDD steps (`/hooks` lists them)
- [ ] Tried `/loop` for a recurring task
- [ ] Know what `cleanupPeriodDays` does (30 days is the default, so you do not need to set it)
- [ ] Used `/goal` with a provable condition and know how it differs from `/loop`
