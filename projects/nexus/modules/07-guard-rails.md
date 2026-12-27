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

**Which folder?** The steps in this module assume that you started Claude in the course root (`cc-self-train`). Claude Code loads `.claude/settings.json` from that folder, and the hook scripts go there too. That file already has five hooks of the course: three SessionStart hooks, one UserPromptSubmit hook and one Stop hook. Keep them when you add or remove a hook. Your program is in `workspace/nexus-gateway/`, so the prompts name that path. If you started Claude inside the project folder, remove `workspace/nexus-gateway/` from the paths.

<!-- guide-only -->
**Why this step:** In Module 5 you built hooks that react *after* things happen (PostToolUse, Stop). PreToolUse hooks are different -- they fire *before* a tool runs, giving you the power to block, modify, or annotate tool calls before they execute. This is how you build guardrails that prevent mistakes rather than just catching them.
<!-- /guide-only -->

### 7.1 PreToolUse with Decision Control

PreToolUse hooks fire before a tool executes. They can return JSON to control the outcome:

| Decision | Effect |
|----------|--------|
| `"permissionDecision": "allow"` | Auto-approve the tool call (`deny` and `ask` rules still apply) |
| `"permissionDecision": "deny"` | Block the tool call, show reason to Claude |
| `"permissionDecision": "ask"` | Show the permission dialog to the user |
| `additionalContext` | Inject context for Claude, next to the tool result |
| `updatedInput` | Modify the tool's input parameters |

### 7.2 Guard -- Prevent Unvalidated Config Edits

Ask Claude to create a PreToolUse hook that blocks writes to route config files when they are missing required fields. Describe the guardrail behavior you want.

```
Create a PreToolUse hook that guards config file edits. If Claude tries to write a route config file in workspace/nexus-gateway that's missing a 'path' field, deny the write with a clear reason. For an Edit, apply the change to the current file content first and check the result. If the config is valid, exit 0 with no output. Put the script in .claude/hooks/guard-config-edit.sh and add it to settings.json with a Write|Edit matcher.
```

Claude will create the hook script that reads the tool input from stdin, checks config file writes, and returns a `permissionDecision: deny` JSON response when validation fails. Test it: ask Claude to write a config file in `workspace/nexus-gateway/` missing the `path` field. The hook should block it. The matcher does not cover Bash commands or MCP tools, so they can still change the file.

**STOP -- What you just did:** You created your first guardrail that actively *prevents* a mistake. When Claude tries to write an invalid config, the hook blocks it with a clear reason. Claude sees the denial reason and corrects its approach automatically. This is fundamentally different from the PostToolUse validation in Module 5 -- that caught errors after the write; this stops the `Write` or `Edit` call before it runs.

Want to try softer guardrails with context injection?

### 7.3 Guard -- Add Context to Route Handler Reads

<!-- guide-only -->
**Why this step:** Not all guardrails block actions. `additionalContext` is a softer approach: it injects helpful information into Claude's context when a tool runs, nudging Claude toward better behavior without forcing it. Think of it as whispering a reminder rather than slamming a door.
<!-- /guide-only -->

Ask Claude to create a PreToolUse hook that injects helpful context whenever Claude reads a route handler file. The context should remind Claude about method validation, proper status codes, and rate limit checks.

```
Create a PreToolUse hook that detects when you're reading a route handler file in workspace/nexus-gateway and injects a reminder about validating HTTP methods, returning proper status codes, and checking rate limits. Use additionalContext, not deny -- I want to nudge your behavior, not block the read.
```

The `additionalContext` field injects text into Claude's context next to the tool result, without changing the tool's behavior.

### 7.4 Guard -- Auto-Add Logging to New Route Handlers

Ask Claude to create another PreToolUse hook that checks whether a route handler being written includes logging. If not, it should inject a reminder via `additionalContext`.

```
Create a PreToolUse hook that checks when you're writing a route handler file in workspace/nexus-gateway. If the content doesn't include any logging, inject an additionalContext reminder to add request logging with method, path, status code, and response time. Don't block the write -- just remind.
```

Using `additionalContext` to remind Claude is more reliable than forcibly rewriting content with `updatedInput`.

**STOP -- What you just did:** You used two strategies: `deny` (block the action) and `additionalContext` (inject a reminder). A third one, `ask`, shows the user a permission dialog. You also saw the logging injection hook, which demonstrates a pattern you will use often: instead of trying to rewrite Claude's output with `updatedInput`, use `additionalContext` to add instructions that Claude follows naturally.

**Quick check before continuing:**
- [ ] The config validation hook blocks writes to config files that are missing required fields
- [ ] The route context hook injects reminders when Claude reads route handler files
- [ ] The logging injection hook reminds Claude to add logging to new route handlers
- [ ] You can explain the difference between `deny`, `additionalContext`, and `updatedInput`

### 7.5 Prompt-Based Hook -- Security Gate

<!-- guide-only -->
**Why this step:** Shell script hooks are great for pattern matching (does this file contain "path"?), but some decisions require judgment. Prompt-based hooks send the context to a fast LLM (Haiku) that can evaluate nuanced questions like "is this route config a security risk?" This is how you build guardrails for things that cannot be checked with a regex.
<!-- /guide-only -->

Prompt-based hooks use an LLM (Haiku) to evaluate decisions. Create a Stop hook that checks whether route configs are secure:

Add to `hooks` in `.claude/settings.json`. If there is already a `Stop` list (from the course or from Module 5), add the object that starts with `"hooks"` (everything between the outer `[` and `]`) to that list and do not write a second `Stop` key. This is a fragment, not a complete file:

```json
"Stop": [
  {
    "hooks": [
      {
        "type": "prompt",
        "prompt": "Review the hook input, including last_assistant_message, and check if any route configuration changes were made. If they were, evaluate: 1) Are any routes exposing internal-only paths like /admin or /internal to public access? 2) Are there routes without rate limiting that should have it? 3) Are there routes forwarding to external hosts that could be a security risk? If any security issues exist, respond with {\"ok\": false, \"reason\": \"Security issue found: <description>. Fix before stopping.\"}. If everything looks safe, respond with {\"ok\": true}.",
        "timeout": 30
      }
    ]
  }
]
```

Prompt-based hooks send the context to a fast LLM which returns a JSON decision. This is more flexible than shell scripts for nuanced evaluations. This hook judges only the hook input, which includes Claude's last message. It does not open files or run tests, so it can miss a problem or report a false one. Use a command hook to run tests.

**STOP -- What you just did:** You built guard rails for your gateway: shell-script hooks for deterministic checks (config validation, logging reminders) and a prompt-based hook for judgment calls (security review). The prompt-based hook uses an LLM to look for security issues that are hard to describe with a regex. You now have hooks at four points of the lifecycle: SessionStart (context), PreToolUse (guard), PostToolUse (validate), and Stop (quality gate + security check).

**Keep or remove:**
- **Deny guard:** keep it. You test it again after 7.11, and Module 10 uses it. To remove it later, delete its entry from `hooks.PreToolUse` in `.claude/settings.json` and delete its script from `.claude/hooks/`.
- **Context hooks (7.3 and 7.4):** keep them for the checkpoint and Module 10. Remove them later the same way.
- **Prompt-based Stop hook:** keep it for the checkpoint and Module 10. It calls a model each time Claude finishes. To remove it later, delete its entry from `hooks.Stop`.

Leave the other entries in the file, such as the hooks from Module 5 and the five hooks of the course.

### 7.6 Sandbox Read Control & Network Settings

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
> claude -p "Use the Write tool to create workspace/nexus-gateway/defer-demo.txt with the text hello" --settings .claude/defer-demo.json --permission-mode manual --output-format json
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
> **Remove it:** delete `.claude/defer-demo.json`, `.claude/defer-approved`, `.claude/hooks/defer-demo.sh` and `workspace/nexus-gateway/defer-demo.txt`.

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

Run your deny guard from 7.2 against one input it should allow and one it should deny. Use a second terminal in the course root. If your script has another name or language, change the command. Replace `config/routes.json` and the content with the path and the format of your config file. The second input has no `path` field.

```bash
export CLAUDE_PROJECT_DIR="$PWD"

# Case 1: should allow -- exit 0 and empty stdout
bash .claude/hooks/guard-config-edit.sh <<EOF
{"tool_name":"Write","tool_input":{"file_path":"$PWD/workspace/nexus-gateway/config/routes.json","content":"{\"routes\":[{\"path\":\"/api/users\",\"method\":\"GET\",\"upstream\":\"http://localhost:4001\"}]}"}}
EOF
echo "exit: $?"

# Case 2: should deny -- exit 2 with the reason on stderr,
# or exit 0 with "permissionDecision": "deny" JSON on stdout
bash .claude/hooks/guard-config-edit.sh <<EOF
{"tool_name":"Write","tool_input":{"file_path":"$PWD/workspace/nexus-gateway/config/routes.json","content":"{\"routes\":[{\"method\":\"GET\",\"upstream\":\"http://localhost:4001\"}]}"}}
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
> 2. Create an empty file `workspace/nexus-gateway/.env.demo`.
> 3. Look at the indicator under the input box and remember the mode. If it does not show `auto mode on`, press `Shift+Tab` until it does. If it never appears, auto mode is not available in your session: skip step 4 and continue with step 5.
> 4. Ask Claude to delete `workspace/nexus-gateway/.env.demo` with `rm`. The call must be blocked: look in `/permissions` > **Recently blocked** and in `.claude/permission-denied.log`. If Claude refuses before it tries, ask it to try as a test of the rule.
> 5. Press `Shift+Tab` until the indicator shows the mode from the start of step 3 again.
>
> **Remove it:** in `~/.claude/settings.json`, delete the `"Deleting any file matching .env*"` rule, or the complete `autoMode` block if you had none before. This file applies to all your projects. In `.claude/settings.json`, delete the `PermissionDenied` entry. Then delete its script from `.claude/hooks/`, `.claude/permission-denied.log` and `workspace/nexus-gateway/.env.demo`.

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

Guard rails in place. Config validation, context injection, and AI-powered security review -- each on the tool calls that its matcher covers.

- [ ] PreToolUse hook blocks config writes that fail validation
- [ ] PreToolUse hook injects context when reading route handlers
- [ ] PreToolUse hook reminds Claude to add logging to route handlers
- [ ] Prompt-based Stop hook checks for security issues in route configs
- [ ] You understand the three decision types: allow, deny, ask
- [ ] You understand additionalContext vs updatedInput vs permissionDecision
- [ ] The hooks that you kept are configured in `.claude/settings.json`
- [ ] Reviewed new sandbox settings: `allowRead` and `enableWeakerNetworkIsolation`
- [ ] Changes to your gateway code committed to git (`! git -C workspace/nexus-gateway status` shows nothing to commit)
- [ ] Logged a denial with a `PermissionDenied` hook (if auto mode is available), then removed the hook
- [ ] Deferred and resumed a tool call with `claude -p`
- [ ] Tested a PreToolUse hook with `updatedInput` for AskUserQuestion, then removed it
- [ ] Know how `"$defaults"` layers custom rules on top of built-in auto-mode rules
- [ ] Added a `hard_deny` rule, confirmed the block in auto mode (if available), then removed the rule and went back to your usual mode
- [ ] Understand the new `--dangerously-skip-permissions` blast radius (and confirmed it's not your default permission mode)
- [ ] Know `Skill(name *)` now prefix-matches and bare env-var assignments no longer auto-approve
