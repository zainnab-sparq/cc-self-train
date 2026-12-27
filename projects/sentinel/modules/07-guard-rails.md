# Module 7 -- Guard Rails

<!-- progress:start -->
**Progress:** Module 7 of 10 `[███████░░░]` 70%

**Estimated time:** ~30-45 min
<!-- progress:end -->

<details>
<summary>What you’ll use in this module</summary>

**CC features:** PreToolUse, hook decision control, prompt-based hooks, permissionDecision, additionalContext, updatedInput

**Persona -- Peer:** Terse guidance, point to docs, let them debug first. "Your call", "What would you do here?"

</details>

**Which folder?** The steps in this module assume that you started Claude in the course root (`cc-self-train`). Claude Code loads `.claude/settings.json` from that folder, and the hook scripts go there too. That file already has five hooks of the course: three SessionStart hooks, one UserPromptSubmit hook and one Stop hook. Keep them when you add or remove a hook. Your program is in `workspace/sentinel/`, so the prompts name that path. If you started Claude inside the project folder, remove `workspace/sentinel/` from the paths.

In this module you build hooks that act as guardrails -- preventing bad actions, injecting context, and modifying inputs before tools execute.

### 7.1 Understand PreToolUse Decision Control

<!-- guide-only -->
**Why this step:** PreToolUse is the most powerful hook event because it fires *before* a tool runs, giving you three options: allow it silently, block it with a reason, or ask the user to confirm. On top of that, you can inject extra context or even modify the tool's input. This is Claude Code's programmable permission system -- you are about to build custom guardrails for Sentinel.
<!-- /guide-only -->

Ask Claude to explain how PreToolUse decision control works.

Try something like:

```
Explain PreToolUse hooks -- what are the permissionDecision options (allow, deny, ask), and how do additionalContext and updatedInput work?
```

PreToolUse hooks can return JSON with:
- `permissionDecision: "allow"` -- auto-approve the tool call (`deny` and `ask` rules still apply)
- `permissionDecision: "deny"` -- block the tool call, with a reason shown to Claude
- `permissionDecision: "ask"` -- prompt the user to confirm
- `additionalContext` -- inject extra information into Claude's context, next to the tool result
- `updatedInput` -- replace the tool's input parameters before execution

### 7.2 Guard Against Invalid Rule Schemas

Ask Claude to create a hook that prevents saving analysis rules with missing required fields. Describe the behavior you want -- it should check files being written to the rules or analyzers directory, validate they have the right structure, and deny the write with a helpful reason if something is missing.

Try something like:

```
Create a PreToolUse hook that validates rule schemas. If I'm writing a file to the rules/ or analyzers/ folder in workspace/sentinel/src/, the hook should check that it has the required fields. If invalid, deny the write with a reason. If valid, exit 0 with no output, so that the normal permission flow still applies. Put the script at .claude/scripts/guard.sh and add it to settings.json on the 'Write' tool.
```

Claude may ask what "required fields" means for your rules. Point it to your rule format documentation.

A denial returns JSON like: `{"hookSpecificOutput": {"hookEventName": "PreToolUse", "permissionDecision": "deny", "permissionDecisionReason": "Rule file missing required 'severity' field."}}`

The `Write` matcher does not cover `Edit`, Bash commands or MCP tools, so a change can still get past this guard.

**STOP -- What you just did:** You built a schema validation guardrail. When Claude tries to write a rule file with missing required fields, the hook blocks the write and tells Claude exactly what is wrong. Claude then sees the denial reason and can fix the file before trying again. This is "fail fast" automation: the hook stops this `Write` call before it runs. You will use this pattern whenever you have strict format requirements for generated files.

Ready to try context injection with additionalContext?

### 7.3 Inject Context About Related Analyzers

Now create a hook that enriches Claude's context when it reads rule files. Ask Claude to build a script that detects when a rule file is being read and injects information about related analyzer files using `additionalContext`.

Try something like:

```
Create a PreToolUse hook on 'Read' that checks if the file being read is in the rules/ folder in workspace/sentinel/src/. If so, find all related analyzer files and inject them as additionalContext so you know the full picture when working on rules. Put the script in .claude/scripts/ and add it to settings.json.
```

The output uses `additionalContext` to inject text like: "Related analyzers: complexity_rule, naming_rule, docstring_rule. See workspace/sentinel/docs/rule-format.md for the rule interface."

**STOP -- What you just did:** You built a context injection hook. Unlike the deny hook which blocks actions, this one enriches Claude's understanding by adding information when it reads certain files. When Claude opens a rule file, the hook automatically tells it about related analyzers. This is like giving Claude a "see also" sidebar -- it makes connections between files that Claude might not discover on its own.

**Quick check before continuing:**
- [ ] Your deny hook blocks writes of invalid rule schemas
- [ ] Your context injection hook adds related analyzer info when reading rule files
- [ ] Both hooks are configured in `.claude/settings.json` as PreToolUse entries

### 7.4 Auto-Add Metadata to Generated Test Files

Now create a hook that silently adds metadata to generated test files. Ask Claude to build a script that detects when a test file is being written and uses `updatedInput` to prepend a metadata comment with the generation timestamp and the source file being tested.

Try something like:

```
Create a PreToolUse hook on 'Write' that checks if the file being written is a test file in workspace/sentinel. If so, use updatedInput to prepend a metadata comment with the timestamp and the source file being tested. Return the full input object with file_path unchanged, and set permissionDecision to 'allow'. Put the script in .claude/scripts/ and add it to settings.json.
```

The output uses `updatedInput` to modify the file content before it is written, prepending a metadata header with the timestamp and source file path. `updatedInput` replaces the complete input, so the script must return all fields: `file_path` unchanged and `content` with the change. This hook also approves the writes that it changes, without a prompt. You remove it at the end of 7.6.

<!-- guide-only -->
**Why this step:** `updatedInput` is the third and most subtle PreToolUse capability. While `deny` blocks an action and `additionalContext` injects information, `updatedInput` silently transforms what Claude writes. The test file reaches disk with metadata already included -- Claude does not even need to remember to add it. Use this for any boilerplate that should always be present in generated files.
<!-- /guide-only -->

### 7.5 Prompt-Based Quality Gate for Generated Tests

Add a second prompt-based Stop hook that specifically reviews test quality. Ask Claude to create one that checks whether generated tests have good edge case coverage, meaningful assertions (not just "assert true"), and proper test independence.

Try something like:

```
Add a prompt-based Stop hook (type: prompt, timeout: 30) that evaluates test quality when tests were generated. Keep the hooks that are already there. It should check for edge case coverage, meaningful assertions, and test independence. Return ok: false with a reason if it finds quality issues.
```

This hook judges only the hook input, which includes Claude's last message. It does not open files or run tests, so it can miss a problem or report a false one. Use a command hook to run tests.

This demonstrates stacking multiple Stop hooks -- the Module 5 hook asks if tests were updated, this one asks if they are good.

**STOP -- What you just did:** You now have four PreToolUse/Stop hooks working together: schema validation (deny), context injection (additionalContext), metadata insertion (updatedInput), and quality review (prompt-based Stop). Each hook looks for a different problem. Notice how they stack: you can have multiple hooks on the same event, and they all run. This composability is what makes hooks powerful for real projects.

### 7.6 Test the Guard Rails

**Quick check before continuing:**
- [ ] All four hooks are configured in `.claude/settings.json`
- [ ] You understand the difference between deny, additionalContext, and updatedInput
- [ ] The prompt-based Stop hook is set up to review test quality

1. Try to create a new rule file in `workspace/sentinel/src/rules/` with missing fields -- the deny hook should block it
2. Read a rule file -- then ask Claude which hook context came with the file, to check that it was injected
3. Generate a new test file -- check that metadata is added
4. Ask Claude to write a weak test (only "assert true") and to show it in its answer -- the Stop hook should review quality

**Keep or remove:**
- **Deny guard:** keep it. You test it again after 7.11, and Module 10 uses it. To remove it later, delete its entry from `hooks.PreToolUse` in `.claude/settings.json` and delete its script from `.claude/scripts/`.
- **Context hook:** keep it for the checkpoint and Module 10. Remove it later the same way.
- **Metadata hook (7.4):** remove it now. It changes your files silently and approves these writes without a prompt. Delete its entry from `hooks.PreToolUse` and delete its script.
- **Prompt-based Stop hook:** keep it for the checkpoint and Module 10. It calls a model each time Claude finishes. To remove it later, delete its entry from `hooks.Stop`.

Leave the other entries in the file, such as the hooks from Module 5 and the five hooks of the course.

### 7.7 Sandbox Read Control & Network Settings

New sandbox settings to know:

**`allowRead`** (v2.1.77) — re-allows read access within `denyRead` regions. Useful for blocking reads to a sensitive directory but allowing a specific subdirectory.

**`sandbox.enableWeakerNetworkIsolation`** (v2.1.69, macOS) — allows Go programs like `gh`, `gcloud`, and `terraform` to verify TLS certificates when using a custom MITM proxy with `httpProxyPort`. Without this, Go binaries fail certificate validation inside the sandbox. It also weakens the sandbox: it opens a possible way to send data out. Leave it off unless you need it.

**PreToolUse `"allow"` no longer bypasses `deny` rules** (v2.1.77) — if you have both a hook returning `"allow"` and a `deny` permission rule, the `deny` takes precedence. This includes enterprise managed settings.

The full list of sandbox settings is in the [settings reference](https://code.claude.com/docs/en/settings-reference).

### 7.8 PermissionDenied Hook & Deferred Decisions

Two new capabilities complete the permission lifecycle you started learning in 7.1.

**`PermissionDenied` hook.** Fires when the auto mode classifier denies a tool call. It does not fire when you answer no to a prompt, when a `deny` rule matches, or when a PreToolUse hook blocks the call. Your hook receives `tool_name`, `tool_input` and `reason`. It can return `{"hookSpecificOutput": {"hookEventName": "PermissionDenied", "retry": true}}` to tell Claude that it may retry the call. The denial stays, and a retry is checked again. Use case: logging denied operations for security auditing.

**`"defer"` permission decision.** PreToolUse hooks can return `{"hookSpecificOutput": {"hookEventName": "PreToolUse", "permissionDecision": "defer"}}` to pause a tool call. This works only in headless runs (`claude -p`): the run ends, and `claude -p --resume` runs the hook again for the same call. This enables human-in-the-loop approval flows for sensitive operations. In an interactive session, `defer` does nothing special and the call goes through the normal permission flow.

Create a `PermissionDenied` hook that logs all denied operations to a file:

```
Create a PermissionDenied hook without a matcher. It should append tool_name, tool_input and reason to .claude/permission-denied.log. Put the script in .claude/scripts/ and add it to .claude/settings.json.
```

The log can stay empty for now: this hook fires only when the auto mode classifier denies a call. Step 7.12 causes a denial, checks the log, and then removes the hook.

- **`permissions.deny` precedence** (v2.1.101): `permissions.deny` rules now correctly override a PreToolUse hook's `permissionDecision: "ask"` -- previously the hook could downgrade a deny into a prompt.
- **`PreToolUse` reliability** (v2.1.110): `additionalContext` from PreToolUse hooks is no longer dropped when the tool call fails -- context is preserved for Claude's error handling.

Now set up a test for `defer`, in a separate settings file so that your normal sessions do not use it:

```
Create two files for a defer test. Do not change .claude/settings.json.
1. .claude/scripts/defer-demo.sh, a PreToolUse hook script. If the file_path in its input ends with defer-demo.txt, it returns permissionDecision "allow" when the file $CLAUDE_PROJECT_DIR/.claude/defer-approved exists, and "defer" when that file does not exist. For all other files it exits 0 with no output.
2. .claude/defer-demo.json, a settings file with one PreToolUse hook that has the matcher Write and runs this script.
```

> **STOP** -- Test the defer pattern in a second terminal, in the course root:
>
> ```bash
> claude -p "Use the Write tool to create workspace/sentinel/defer-demo.txt with the text hello" --settings .claude/defer-demo.json --permission-mode manual --output-format json
> ```
>
> Look for `"stop_reason": "tool_deferred"` in the output and copy the `session_id`. The file does not exist yet. Now approve the call and resume, with your session ID in place of `SESSION_ID`:
>
> ```bash
> touch .claude/defer-approved
> claude -p --resume SESSION_ID --settings .claude/defer-demo.json --permission-mode manual --output-format json
> ```
>
> The hook runs again, returns `allow`, and the file appears.
>
> **Remove it:** delete `.claude/defer-demo.json`, `.claude/defer-approved`, `.claude/scripts/defer-demo.sh` and `workspace/sentinel/defer-demo.txt`.

### 7.9 Auto-Answering with PreToolUse Hooks

PreToolUse hooks can satisfy `AskUserQuestion` by returning `updatedInput` alongside `permissionDecision: "allow"`. `updatedInput` must hold the original `questions` and an `answers` object that maps the text of each question to the chosen answer. This means hooks can answer Claude's questions programmatically. The hook alone does not make a headless run possible: in `claude -p`, Claude has the `AskUserQuestion` tool only when the run has a permission host, for example an MCP tool that you pass with `--permission-prompt-tool`.

Think about when this is useful: automated testing, or any scenario where Claude needs to ask a question but you want a predetermined answer. Wire up a PreToolUse hook for `AskUserQuestion` that auto-responds to one specific question:

```
Create a PreToolUse hook with the matcher AskUserQuestion. If the call has exactly one question and its text contains "demo color", return permissionDecision "allow" with updatedInput that has the original questions and an answers object that maps the question text to the label of its first option. In all other cases exit 0 with no output, so that I answer myself. Put the script in .claude/scripts/ and add it to .claude/settings.json.
```

Test it: ask Claude to use AskUserQuestion with the question "Which demo color do you want?" and the options Blue and Green. No dialog should open, and Claude should continue with Blue.

**Remove it:** a hook that answers for you can hide a question that matters. Delete the `AskUserQuestion` entry from `hooks.PreToolUse` in `.claude/settings.json`, and delete its script from `.claude/scripts/`. Leave the other entries.

### 7.10 Permission-model refinements (v2.1.111 / v2.1.113)

Four changes to the permission and sandbox model worth knowing:

- **`sandbox.network.deniedDomains`** (v2.1.113) — a list of domains that sandboxed commands cannot reach. It wins over `allowedDomains`, so you can block credential brokers or metadata endpoints (`169.254.169.254`) even when a broader entry permits them. The sandbox is off until you turn it on, and it covers only shell commands. Hooks, MCP servers and WebFetch run outside it, so this list does not block them.
- **Read-only bash pass-through** (v2.1.111) — a curated list of read-only commands (`ls`, `pwd`, `git status`, `cat`, etc.) can run without a permission prompt on paths in your working directories. See `/fewer-permission-prompts` — a bundled skill that scans your transcripts and adds an allowlist to the project `.claude/settings.json`. Read the list before you accept it.
- **Bash security-rule tightening** (v2.1.113) — a `Bash(find *)` allow rule no longer approves `find -exec` or `find -delete`: in manual mode these prompt. On macOS, paths such as `/private/etc` are treated as dangerous `rm` targets. Deny rules match through wrappers such as `env` and `sudo`, but **not** through `bash -c '...'` or a full path such as `/bin/rm`. A Bash deny rule is not a security boundary: use the sandbox, or a PreToolUse hook that reads the full command.
- **`dangerouslyDisableSandbox`** (v2.1.113) — a Bash call that asks to run outside the sandbox goes through the permission check. In manual mode you see a prompt with the word **unsandboxed**. In auto mode the classifier can approve it without asking you.

For the full rules, see [permissions](https://code.claude.com/docs/en/permissions) and [sandboxing](https://code.claude.com/docs/en/sandboxing).

> **STOP** — Confirm that the deny wins. The sandbox needs macOS, Linux or WSL2; on Linux and WSL2 install the packages `bubblewrap` and `socat` first. If you cannot use it, read this test and skip it. Add this to `.claude/settings.local.json`:
>
> ```json
> {
>   "sandbox": {
>     "enabled": true,
>     "network": {
>       "allowedDomains": ["example.com"],
>       "deniedDomains": ["example.com"]
>     }
>   }
> }
> ```
>
> Run `/sandbox` to check that the sandbox is on: when it cannot start, commands run without it. Then ask Claude to run `curl -sS https://example.com`. The connection must fail, although `allowedDomains` lists the host. If Claude asks to run the command **unsandboxed**, answer no.
>
> **Remove it:** delete the `sandbox` block from `.claude/settings.local.json`. If the file has nothing else in it, delete the file.

### 7.11 Auto-mode `"$defaults"` and PowerShell auto-approve (v2.1.118, v2.1.119)

Three permission-model refinements worth knowing:

**`autoMode.allow` accepts `"$defaults"`** (v2.1.118). Previously, setting `autoMode.allow` in `settings.json` *replaced* the built-in default rules. Now the literal string `"$defaults"` can appear in the array to layer your custom rules on top of the built-ins rather than replace them:

```json
{
  "autoMode": {
    "allow": [
      "$defaults",
      "Running the project test suite is allowed",
      "Installing the dependencies that the project already lists is allowed"
    ]
  }
}
```

Each entry is a sentence that the classifier reads, not a tool pattern. For an exact command, use `permissions.allow` with a rule such as `Bash(pytest)`. Put `autoMode` in `~/.claude/settings.json`: Claude Code ignores it in the project's `.claude/settings.json` and `.claude/settings.local.json`. This is an example to read. You do not need to add it.

**Auto mode starts without a confirmation.** Auto mode is the starting mode of new terminal sessions, unless `permissions.defaultMode` or `--permission-mode` says otherwise. `Shift+Tab` also switches to it with no confirmation prompt, so read the mode indicator under the input box. To answer the permission prompts yourself, start with `claude --permission-mode manual`.

**PowerShell commands can be auto-approved** (v2.1.119). On Windows, the PowerShell tool is on by default for claude.ai and Console accounts (with Git Bash installed, `CLAUDE_CODE_USE_POWERSHELL_TOOL=0` turns it off). Your `Bash(...)` rules do not cover it. Write separate allow and deny rules with the same syntax: `PowerShell(Get-Process)`, `PowerShell(git status)`, etc.

### Verify your guard denies as well as allows

**Security footgun:** a PreToolUse guard that accidentally always returns `{"permissionDecision": "allow"}` looks identical to a working guard at the exit-code level. If you only test the allow case, a silently-broken guard reads as green. Module 7's guards must be tested on **both** paths before you trust them.

Run your deny guard from 7.2 against one input it should allow and one it should deny. Use a second terminal in the course root. If your script has another name or language, change the command. `src/rules/` stands for your rules folder. The second file has none of the required fields.

```bash
export CLAUDE_PROJECT_DIR="$PWD"

# Case 1: should allow -- exit 0 and empty stdout
bash .claude/scripts/guard.sh <<EOF
{"tool_name":"Write","tool_input":{"file_path":"$PWD/workspace/sentinel/notes.txt","content":"hello"}}
EOF
echo "exit: $?"

# Case 2: should deny -- exit 2 with the reason on stderr,
# or exit 0 with "permissionDecision": "deny" JSON on stdout
bash .claude/scripts/guard.sh <<EOF
{"tool_name":"Write","tool_input":{"file_path":"$PWD/workspace/sentinel/src/rules/broken.py","content":"x = 1"}}
EOF
echo "exit: $?"
```

**Exit 1 does NOT block.** Claude Code treats it as a hook error and lets the write continue. A wrong script path, a crash or a timeout has the same effect. To block when the guard itself fails or times out, add `"onFailure": "block"` next to `"command"` in the guard's entry in `.claude/settings.json`.

**Both outputs must differ.** If the two cases produce identical exit codes and identical stdout, your guard is silently allowing everything — it's not enforcing anything. Common cause: a `read` heredoc or input-consumption bug that makes the guard's logic branch unreachable.

**Stuck?** `/stuck` walks you through isolating the bug — compare what Claude's seeing vs. what your script is actually evaluating.

### 7.12 Auto-mode `hard_deny` rules

`settings.autoMode.hard_deny` (v2.1.138) is a list of prose rules that the auto-mode classifier blocks even when you ask for the action -- no user override, no `autoMode.allow` exceptions. It works only in auto mode, and a model judges each match. For a command or file that must be blocked in every mode, add a `permissions.deny` rule too.

```json
{
  "autoMode": {
    "hard_deny": [
      "$defaults",
      "Modifying production secrets",
      "Deleting backup files",
      "Running destructive database commands"
    ]
  }
}
```

Rules are natural language (not regex/glob) -- be descriptive ("Modifying secrets" beats "secrets"). Keep `"$defaults"` in every `autoMode` list, or your list can replace the built-in rules.

Claude Code reads `autoMode` from your user settings, managed settings and `--settings`. It ignores the block in `.claude/settings.json` and `.claude/settings.local.json`, so a cloned repo cannot change your rules.

Difference from `soft_deny`: both lists block. A direct, specific request from you or an `autoMode.allow` entry can clear a `soft_deny` match. Neither clears a `hard_deny` match. Claude receives the reason, and you see blocked actions in `/permissions` > **Recently blocked**.

> **STOP** -- Trigger a `hard_deny` rule on a harmless file:
>
> 1. Add this to your user `~/.claude/settings.json`. If the file already has an `autoMode` block, add the rule to it: `"autoMode": {"hard_deny": ["$defaults", "Deleting any file matching .env*"]}`
> 2. Create an empty file `workspace/sentinel/.env.demo`.
> 3. Look at the indicator under the input box and remember the mode. If it does not show `auto mode on`, press `Shift+Tab` until it does. If it never appears, auto mode is not available in your session: skip step 4 and continue with step 5.
> 4. Ask Claude to delete `workspace/sentinel/.env.demo` with `rm`. The call must be blocked: look in `/permissions` > **Recently blocked** and in `.claude/permission-denied.log`. If Claude refuses before it tries, ask it to try as a test of the rule.
> 5. Press `Shift+Tab` until the indicator shows the mode from the start of step 3 again.
>
> **Remove it:** in `~/.claude/settings.json`, delete the `"Deleting any file matching .env*"` rule, or the complete `autoMode` block if you had none before. This file applies to all your projects. In `.claude/settings.json`, delete the `PermissionDenied` entry. Then delete its script from `.claude/scripts/`, `.claude/permission-denied.log` and `workspace/sentinel/.env.demo`.

### 7.13 `--dangerously-skip-permissions`: expanded bypass

The flag's bypass scope expanded in v2.1.126. It now skips prompts for writes to:
- `.claude/`
- `.git/`
- `.vscode/` and `.idea/`
- `.husky/`
- Shell config files (`~/.bashrc`, `~/.zshrc`, etc.)

A few calls still prompt: tools with an `ask` rule, `AskUserQuestion`, and `rm` or `rmdir` on critical paths such as `/`, your home folder, top-level folders, and the working directory and its parents. `deny` rules still block. Most other calls run with no review.

This makes the flag dramatically more dangerous on shared workstations. Use it ONLY in containers, VMs, or ephemeral CI agents -- anywhere Claude can't damage persistent systems. For finer-grained delegation, prefer explicit `allow` rules. To prevent the flag entirely org-wide, set `permissions.disableBypassPermissionsMode` to `"disable"` in managed settings.

> **STOP** -- Don't run the flag. Just understand the new blast radius. Open `~/.claude/settings.json` and confirm that `permissions.defaultMode` is not `"bypassPermissions"`.

### 7.14 Permission precision: `Skill(name *)` & the env-var bypass fix

Two v2.1.139 permission-matching corrections worth knowing:

**`Skill(name *)` wildcards now prefix-match** like `Bash(ls *)`. Before this, the wildcard form didn't match as expected, so allow/deny rules over families of skills could silently no-op. Re-check any `Skill(... *)` rules you depend on.

**Bare env-var assignments no longer auto-approve.** A bypass where Bash commands that are bare assignments to non-allowlisted env vars (`FOO=bar`) skipped the permission prompt is closed -- they go through the normal check now. Relatedly, `autoAllowBashIfSandboxed` correctly handles `$VAR` / `$(cmd)` expansions.

> **STOP** -- Audit your `permissions` rules for any `Skill(... *)` entries and confirm they still scope the way you intend now that the wildcard prefix-matches.

### Checkpoint

Guard rails locked in. You built and tested schema validation, context injection, metadata stamps, and AI-reviewed test quality.

- [ ] PreToolUse hook denies writes of invalid rule schemas
- [ ] PreToolUse hook injects additionalContext when reading rule files
- [ ] Tested a PreToolUse hook that uses updatedInput to add metadata to test files, then removed it
- [ ] Prompt-based Stop hook reviews test quality
- [ ] The hooks that you kept are configured in `.claude/settings.json`
- [ ] You tested each guard rail and saw it work
- [ ] Reviewed new sandbox settings: `allowRead` and `enableWeakerNetworkIsolation`
- [ ] Logged a denial with a `PermissionDenied` hook (if auto mode is available), then removed the hook
- [ ] Deferred and resumed a tool call with `claude -p`
- [ ] Tested a PreToolUse hook with `updatedInput` for AskUserQuestion, then removed it
- [ ] Know how `"$defaults"` layers custom rules on top of built-in auto-mode rules
- [ ] Added a `hard_deny` rule, confirmed the block in auto mode (if available), then removed the rule and went back to your usual mode
- [ ] Understand the new `--dangerously-skip-permissions` blast radius (and confirmed it's not your default permission mode)
- [ ] Know `Skill(name *)` now prefix-matches and bare env-var assignments no longer auto-approve
