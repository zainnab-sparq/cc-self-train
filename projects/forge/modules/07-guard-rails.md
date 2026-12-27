# Module 7 -- Guard Rails

<!-- progress:start -->
**Progress:** Module 7 of 10 `[███████░░░]` 70%

**Estimated time:** ~30-45 min
<!-- progress:end -->

<details>
<summary>What you’ll use in this module</summary>

**CC features:** PreToolUse, hook decision control, prompt-based hooks,
`permissionDecision`, `additionalContext`, `updatedInput`

**Persona -- Peer:** Terse guidance, point to docs, let them debug first. "Your call", "What would you do here?"

</details>

**Which folder?** The steps in this module assume that you started Claude in the course root (`cc-self-train`). Claude Code loads `.claude/settings.json` from that folder, and the hook scripts go there too. That file already has five hooks of the course: three SessionStart hooks, one UserPromptSubmit hook and one Stop hook. Keep them when you add or remove a hook. Your program is in `workspace/forge-toolkit/`, so the prompts name that path. If you started Claude inside the project folder, remove `workspace/forge-toolkit/` from the paths.

### 7.1 PreToolUse Hooks with Decision Control

<!-- guide-only -->
**Why this step:** In Module 5 you built hooks that *observe* (SessionStart, PostToolUse, Stop). Now you are building hooks that *control* -- they intercept tool calls and decide whether to allow, deny, or modify them. This is the guard rail pattern: automated safety checks that prevent mistakes before they happen, without slowing you down.
<!-- /guide-only -->

PreToolUse hooks intercept tool calls before they execute. They can:
- **Allow:** skip the permission prompt (`deny` and `ask` rules still apply)
- **Deny:** block the tool call and tell Claude why
- **Ask:** show the user a confirmation prompt
- **Modify:** change the tool's input parameters

### 7.2 Guard: Validate Before Storage Writes

Create a hook that prevents writes to storage files unless validation passes. Describe the guard to Claude -- it should intercept Write operations, check if the target is a storage file, validate the JSON structure, and deny the write with a clear message if validation fails.

"Create a PreToolUse hook that validates storage writes. It should read the tool input from stdin, check if the file is a storage JSON file in workspace/forge-toolkit, and if so, validate the structure. If validation fails, deny the write with a permissionDecision of deny and a reason explaining what's wrong. If the data is valid or it's not a storage file, exit 0 with no output. Save the script as .claude/hooks/guard-storage.sh and add it to settings.json with a Write matcher."

Claude will create the hook script and wire it into your settings. Discuss the validation rules -- what counts as valid JSON structure for your data types. The `Write` matcher does not cover `Edit`, Bash commands or MCP tools, so a change can still get past this guard. The guard also does not see files that your own `forge` program writes.

**STOP -- What you just did:** You created a guard that prevents Claude from writing invalid data to your storage files. The key mechanism is `permissionDecision: "deny"` -- it blocks the tool call entirely and sends a reason back to Claude. Claude sees the denial message and can try again with valid data. This is a safety net: when Claude writes bad JSON to a storage file with the `Write` tool, the hook stops that call.

Want to build a guard that injects context instead of blocking?

### 7.3 Guard: Inject Context on File Reads

Create a hook that adds context when Claude reads source files. This one does not block anything -- it injects a reminder about your coding conventions.

"Create a PreToolUse hook with a Read matcher that checks if the file being read is a source file (in src/, lib/, or pkg/ of workspace/forge-toolkit). If it is, inject additionalContext reminding Claude to follow single-responsibility principle and add docstrings to public functions. If it's not a source file, do nothing."

The key is `hookSpecificOutput.additionalContext` -- it adds a string to
Claude's context, next to the tool result.

**STOP -- What you just did:** You created a hook that injects `additionalContext` when Claude reads source files. Unlike `deny` which blocks an action, `additionalContext` *adds information* to Claude's context, next to the content of the file. Claude reads the reminder together with the code, so it is more likely to follow single-responsibility principle. This is a subtle but powerful pattern for enforcing conventions without blocking anything.

**Quick check before continuing:**
- [ ] Your storage validation hook denies writes with invalid JSON
- [ ] Your read-context hook injects reminders when Claude reads source files
- [ ] You understand the difference between `deny` (blocks) and `additionalContext` (informs)

### 7.4 Guard: Auto-Add Timestamps

Create a hook that silently modifies tool input to inject timestamps. This is the third PreToolUse mechanism -- instead of blocking or informing, it *rewrites* what Claude is about to write.

"Create a PreToolUse hook with a Write matcher that auto-adds timestamps to storage files in workspace/forge-toolkit. When Claude writes to a storage file, the hook should parse the content, inject or update an 'updated_at' field with the current ISO timestamp, and pass the modified content through using updatedInput with permissionDecision allow. Return the full input object with file_path unchanged."

The key is `hookSpecificOutput.updatedInput` -- it replaces the tool's input
parameters before execution. `updatedInput` replaces the complete input, so the script must return all fields: `file_path` unchanged and `content` with the change. This hook also approves the writes that it changes, without a prompt. You remove it at the end of 7.6.

**STOP -- What you just did:** You created a hook that uses `updatedInput` to *modify* the tool's input before it executes. This is the third and most powerful PreToolUse mechanism: the hook silently rewrites what Claude is about to write, injecting timestamps into storage files. Claude thinks it wrote the original content, but the hook quietly added `updated_at`. This pattern is ideal for cross-cutting concerns like timestamps, audit trails, or data enrichment that should happen on every write without Claude having to remember.

Ready to try a prompt-based quality gate?

### 7.5 Prompt-Based Quality Gate

Now try a different kind of hook -- one powered by an LLM instead of a script. Ask Claude to create a prompt-based Stop hook that reviews the conversation for commit-quality issues.

"Add a prompt-based Stop hook (type: prompt, not command) with a 30-second timeout. Keep the hooks that are already there. The prompt should check whether Claude was asked to commit code, and if so, check that its last message reports passing tests and shows no unresolved TODOs and no leftover debug statements. It should respond with ok: true or ok: false with a reason."

Prompt-based hooks use a fast LLM (Haiku) to evaluate context and return a
structured decision. They are powerful for nuanced, context-aware checks that would be impractical to write as regex or shell scripts. This hook judges only the hook input, which includes Claude's last message. It does not open files or run tests, so it can miss a problem or report a false one. Use a command hook to run tests.

<!-- guide-only -->
**Why this step:** Some quality checks cannot be expressed as simple scripts. "Are there leftover debug statements?" requires understanding code context. Prompt-based hooks delegate this judgment to a fast LLM (Haiku), combining the automation of hooks with the reasoning ability of an AI. This is one of the most advanced hook patterns -- use it for nuanced checks that would be impractical to write as regex or shell scripts.
<!-- /guide-only -->

### 7.6 Test Each Guard

1. **Storage validation:** Ask Claude to use the Write tool to write invalid
   data to a new storage file in `workspace/forge-toolkit/`.
   Verify the hook blocks it.
2. **Read context:** Ask Claude to read a source file. Then ask Claude which hook context came
   with the file, to verify that it was injected.
3. **Timestamp injection:** Ask Claude to rewrite a storage file with the
   Write tool. Verify
   `updated_at` was added.
4. **Quality gate:** Ask Claude to write code with a `console.log`, commit, and show the code in its answer.
   Verify the stop hook catches it. Then ask Claude to remove the test code in a new commit.

**Keep or remove:**
- **Deny guard:** keep it. You test it again after 7.11, and Module 10 uses it. To remove it later, delete its entry from `hooks.PreToolUse` in `.claude/settings.json` and delete its script from `.claude/hooks/`.
- **Context hook:** keep it for the checkpoint and Module 10. Remove it later the same way.
- **Timestamp hook (7.4):** remove it now. It changes your files silently and approves these writes without a prompt. Delete its entry from `hooks.PreToolUse` and delete its script.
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
Create a PermissionDenied hook without a matcher. It should append tool_name, tool_input and reason to .claude/permission-denied.log. Put the script in .claude/hooks/ and add it to .claude/settings.json.
```

The log can stay empty for now: this hook fires only when the auto mode classifier denies a call. Step 7.12 causes a denial, checks the log, and then removes the hook.

- **`permissions.deny` precedence** (v2.1.101): `permissions.deny` rules now correctly override a PreToolUse hook's `permissionDecision: "ask"` -- previously the hook could downgrade a deny into a prompt.
- **`PreToolUse` reliability** (v2.1.110): `additionalContext` from PreToolUse hooks is no longer dropped when the tool call fails -- context is preserved for Claude's error handling.

Now set up a test for `defer`, in a separate settings file so that your normal sessions do not use it:

```
Create two files for a defer test. Do not change .claude/settings.json.
1. .claude/hooks/defer-demo.sh, a PreToolUse hook script. If the file_path in its input ends with defer-demo.txt, it returns permissionDecision "allow" when the file $CLAUDE_PROJECT_DIR/.claude/defer-approved exists, and "defer" when that file does not exist. For all other files it exits 0 with no output.
2. .claude/defer-demo.json, a settings file with one PreToolUse hook that has the matcher Write and runs this script.
```

> **STOP** -- Test the defer pattern in a second terminal, in the course root:
>
> ```bash
> claude -p "Use the Write tool to create workspace/forge-toolkit/defer-demo.txt with the text hello" --settings .claude/defer-demo.json --permission-mode manual --output-format json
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
> **Remove it:** delete `.claude/defer-demo.json`, `.claude/defer-approved`, `.claude/hooks/defer-demo.sh` and `workspace/forge-toolkit/defer-demo.txt`.

### 7.9 Auto-Answering with PreToolUse Hooks

PreToolUse hooks can satisfy `AskUserQuestion` by returning `updatedInput` alongside `permissionDecision: "allow"`. `updatedInput` must hold the original `questions` and an `answers` object that maps the text of each question to the chosen answer. This means hooks can answer Claude's questions programmatically. The hook alone does not make a headless run possible: in `claude -p`, Claude has the `AskUserQuestion` tool only when the run has a permission host, for example an MCP tool that you pass with `--permission-prompt-tool`.

Think about when this is useful: automated testing, or any scenario where Claude needs to ask a question but you want a predetermined answer. Wire up a PreToolUse hook for `AskUserQuestion` that auto-responds to one specific question:

```
Create a PreToolUse hook with the matcher AskUserQuestion. If the call has exactly one question and its text contains "demo color", return permissionDecision "allow" with updatedInput that has the original questions and an answers object that maps the question text to the label of its first option. In all other cases exit 0 with no output, so that I answer myself. Put the script in .claude/hooks/ and add it to .claude/settings.json.
```

Test it: ask Claude to use AskUserQuestion with the question "Which demo color do you want?" and the options Blue and Green. No dialog should open, and Claude should continue with Blue.

**Remove it:** a hook that answers for you can hide a question that matters. Delete the `AskUserQuestion` entry from `hooks.PreToolUse` in `.claude/settings.json`, and delete its script from `.claude/hooks/`. Leave the other entries.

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

Run your deny guard from 7.2 against one input it should allow and one it should deny. Use a second terminal in the course root. If your script has another name or language, change the command. Replace `data/notes.json` with the path of one of your storage files. Its content here is not valid JSON.

```bash
export CLAUDE_PROJECT_DIR="$PWD"

# Case 1: should allow -- exit 0 and empty stdout
bash .claude/hooks/guard-storage.sh <<EOF
{"tool_name":"Write","tool_input":{"file_path":"$PWD/workspace/forge-toolkit/README.md","content":"hello"}}
EOF
echo "exit: $?"

# Case 2: should deny -- exit 2 with the reason on stderr,
# or exit 0 with "permissionDecision": "deny" JSON on stdout
bash .claude/hooks/guard-storage.sh <<EOF
{"tool_name":"Write","tool_input":{"file_path":"$PWD/workspace/forge-toolkit/data/notes.json","content":"not json"}}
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
> 2. Create an empty file `workspace/forge-toolkit/.env.demo`.
> 3. Look at the indicator under the input box and remember the mode. If it does not show `auto mode on`, press `Shift+Tab` until it does. If it never appears, auto mode is not available in your session: skip step 4 and continue with step 5.
> 4. Ask Claude to delete `workspace/forge-toolkit/.env.demo` with `rm`. The call must be blocked: look in `/permissions` > **Recently blocked** and in `.claude/permission-denied.log`. If Claude refuses before it tries, ask it to try as a test of the rule.
> 5. Press `Shift+Tab` until the indicator shows the mode from the start of step 3 again.
>
> **Remove it:** in `~/.claude/settings.json`, delete the `"Deleting any file matching .env*"` rule, or the complete `autoMode` block if you had none before. This file applies to all your projects. In `.claude/settings.json`, delete the `PermissionDenied` entry. Then delete its script from `.claude/hooks/`, `.claude/permission-denied.log` and `workspace/forge-toolkit/.env.demo`.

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

Four guard patterns, all tested. The guards that you kept run on the tool calls that their matchers cover.

- [ ] PreToolUse hook denies invalid storage writes with a clear message
- [ ] PreToolUse hook injects `additionalContext` when reading source files
- [ ] Tested a PreToolUse hook that uses `updatedInput` to inject timestamps on writes, then removed it
- [ ] Prompt-based Stop hook reviews code quality before commit
- [ ] Each guard was tested and verified working
- [ ] You understand the difference between `permissionDecision`, `additionalContext`, and `updatedInput`
- [ ] Reviewed new sandbox settings: `allowRead` and `enableWeakerNetworkIsolation`
- [ ] Logged a denial with a `PermissionDenied` hook (if auto mode is available), then removed the hook
- [ ] Deferred and resumed a tool call with `claude -p`
- [ ] Tested a PreToolUse hook with `updatedInput` for AskUserQuestion, then removed it
- [ ] Know how `"$defaults"` layers custom rules on top of built-in auto-mode rules
- [ ] Added a `hard_deny` rule, confirmed the block in auto mode (if available), then removed the rule and went back to your usual mode
- [ ] Understand the new `--dangerously-skip-permissions` blast radius (and confirmed it's not your default permission mode)
- [ ] Know `Skill(name *)` now prefix-matches and bare env-var assignments no longer auto-approve

**STOP -- What you just did in this module:** You built and tested four guard rail mechanisms: `deny` blocks bad actions, `additionalContext` injects reminders, `updatedInput` silently modifies tool inputs, and prompt-based hooks use AI judgment for nuanced checks. In real projects, guard rails like these catch some bad data, broken conventions and quality issues early. They do not replace your review.
