# Module 2 -- Blueprint and Build

<!-- progress:start -->
**Progress:** Module 2 of 10 `[██░░░░░░░░]` 20%

**Estimated time:** ~60-90 min
<!-- progress:end -->

<details>
<summary>What you’ll use in this module</summary>

**CC features:** Plan mode, model selection, git integration, basic prompting

**Persona -- Guide:** Explain everything, define terms, celebrate small wins. "Let's try...", "Here's what that does..."

</details>

### 2.1 Enter Plan Mode

**Why this actually matters -- a story:**

Dev A asks Claude to "refactor the auth flow to use JWT." Claude touches 14 files, introduces a bug in the refresh logic, and Dev A spends 3 hours reverting half the changes and debugging the other half.

Dev B enters plan mode first and asks the same question. Claude produces a 6-step plan, flags that the refresh logic is subtle, and asks whether the existing session-based code needs to coexist. Dev B clarifies the scope, agrees to the plan, exits plan mode -- and the refactor lands clean in 20 minutes.

Same model, same task, same prompt. **The difference is plan mode.** You spend 2 minutes planning to save 3 hours untangling. Use it every time the answer might touch more than one file.

Claude Code starts new sessions in auto mode unless you change it. The steps in this course expect manual mode. To get into plan mode, press `Shift+Tab` slowly and read the mode indicator under the input box after each press:

- **You see `plan mode on`** (from manual mode, after two presses): stop there.
- **The cycle returns to the mode where you began, without `plan mode on`:** this session has no plan mode in the cycle. That is normal when Claude Code uses [fullscreen mode](https://code.claude.com/docs/en/fullscreen) in a terminal at least 110 columns wide. Type `/exit`, then run `claude -c --permission-mode plan` in the same folder. It continues the same conversation in plan mode.
- **You use the VS Code panel:** click the mode name at the bottom of the prompt box and choose **Plan**.

Do not use `/plan` for this step. In fullscreen mode in a wide terminal it opens a sidebar and your session stays in its current mode, so Claude can still edit files while it plans.

**Instead of writing code, Claude thinks *with* you -- it analyzes, suggests architecture, and asks clarifying questions.** In plan mode its file tools are usually blocked. Shell commands can still run and change files, and by default a classifier reviews them instead of asking you, so look at the commands that Claude ran. (Optional: to get the permission prompts back, run `/config` and turn off **Use auto mode during plan**. You decide.) This is where you design before you build.

### 2.2 Design a Feature

Think about a feature you have been wanting to add to your project. Maybe it is a new API endpoint, a UI component, a refactored module, a CLI subcommand, or a performance improvement. Pick something real -- something you would actually want to ship.

Now describe it to Claude in plan mode. Don't worry about getting the prompt perfect. Just explain what you want and let Claude ask clarifying questions:

```
In my project at <your project path>, I want to add
[describe your feature]. Help me plan the implementation --
what files need to change, what new files should I create, what are the
edge cases, and what is the best approach given our existing architecture?
Don't write any code yet, just the plan.
```

Claude will probably ask about your existing patterns, how this feature fits with the rest of the codebase, and what trade-offs you are willing to make. Answer naturally -- these choices are yours. The back-and-forth is the point: you are designing *with* Claude, not dictating to it.

Once Claude produces a plan, read it carefully.

### 2.3 Review and Iterate

Still in plan mode, push back on the plan. Ask about the trade-offs Claude made. Challenge the decisions you are unsure about. For example:

```
Why did you choose that approach? What are the trade-offs? Are there
simpler alternatives? How does this interact with [existing part of
your codebase]?
```

Claude does not get defensive about its plans -- ask hard questions and it will revise. If something does not feel right, say so. Refine the plan until you are satisfied with the approach.

**STOP -- What you just did:** You used plan mode to design a real feature for your project before writing a single line of code. This is a pattern you will use constantly: plan first, then build. The back-and-forth questioning in step 2.3 is how you pressure-test a design. Claude does not get defensive about its plans -- ask hard questions and it will revise.

### 2.3b Models Work Automatically for Now

<!-- guide-only -->
**Why this step:** Claude Code picks a model for you based on your account type -- for this training, the default just works. You will learn fine-grained model control later, once the basics are solid.
<!-- /guide-only -->

- Pro, Max, Team and API users start on Opus 5.6. The default changes when new models come out, so run `/model` to see which model you have.

The default is great for what we are doing. Module 8 (subagents) shows when and how to switch models with `/model`, tune reasoning depth with `/effort`, or get faster responses with `/fast` on the models that support it (on a subscription, fast mode uses paid usage credits).

**STOP -- What you just did:** You learned that Claude Code picks a model automatically. Trust the default for this training; you will learn when and how to switch it in Module 8. Full reference: [Model configuration](https://code.claude.com/docs/en/model-config).

### 2.4 Exit Plan Mode and Execute

When the plan is finished, Claude asks for your approval. Do not approve it yet: in this step you want only the smallest useful piece. Press `Esc` if the approval question is open. Then press `Shift+Tab` until you see `manual mode on`: in that mode Claude asks before each edit and command. In VS Code, click the mode name and choose **Manual**. If you never see it, type `/exit` and run `claude -c --permission-mode manual` in the same folder.

Now tell Claude to start building -- but scope it down. You do not want the entire feature at once. Pick the smallest piece that is independently useful:

```
In my project at <your project path>, let's start building from
the plan. Implement just [the first piece --
e.g., the data model, the core function, the base component]. Don't build
[the rest] yet -- just this foundation.
```

Constraining scope is a key prompting skill -- it keeps Claude focused and prevents runaway changes across your codebase. Let Claude make the changes, then verify them.

**Try it now -- show Claude the result.** If your project has a UI, open it in the browser, take a screenshot, and paste it into the Claude Code chat. On Windows use `Alt+V` to paste from clipboard, on macOS/Linux use `Ctrl+V`. You can also drag and drop a screenshot file directly into the chat. Tell Claude something like: "Here is what the result looks like -- what do you think?" If your project is backend or CLI-based, run the relevant commands and share the output with Claude.

**STOP -- What you just did:** You went from plan mode to manual mode and gave Claude a focused, scoped instruction. Notice that you told Claude what to build *and* what NOT to build yet. Constraining scope is a key prompting skill -- it keeps Claude focused and prevents runaway changes. You also learned that you can share screenshots or command output with Claude for feedback.

**Quick check before continuing:**
- [ ] You have a plan that covers the full feature
- [ ] Claude built the first scoped piece of the feature
- [ ] You verified the changes work (browser, tests, or manual check)
- [ ] You are back in manual mode (check the mode indicator)

### 2.4a Spotting hallucinations

Claude just wrote real code. Before you trust it, run a three-check pass on every significant diff:

1. **Does this import exist?** Grep the file or search npm / PyPI / crates.io for any package name Claude suggested. Plausible-sounding names (`react-smart-forms`, `pyutil-validate`) that don't exist in the real registry are the classic slopsquatting attack surface.
2. **Is this API current?** If Claude used a library method or framework API, verify it against the official docs dated within the last year. LLMs sometimes regenerate APIs from old versions they trained on.
3. **Does this match the observed behavior?** Run the code. Read what actually happened in the terminal / browser / tests. Claude's description of what the code *should* do is not the same as what it *does* do.

This three-check loop is the habit to build now. Apply it on every Claude-written diff from Module 2 onward — it's the difference between shipping code you understand and shipping code that *looks* right. See [docs/SAFETY-AND-TRUST.md](../../../docs/SAFETY-AND-TRUST.md) §2 (hallucinated packages) and §5 (reviewing what Claude wrote) for the deeper treatment.

### 2.5 Create a Feature Branch

**New to branches?** A Git branch is a parallel copy of your code where you can experiment safely. If the experiment works, you merge it back to main. If it fails, you delete the branch and main is untouched. The command below creates a new branch called `feature/your-feature-name` and switches you to it -- you can see which branch you are on anytime with `! git -C "<your project path>" branch`.

<!-- guide-only -->
**Why this step:** Feature branches keep your experiments separate from working code. If something goes wrong, you can throw away the branch without affecting main. This is also how real teams work -- every feature gets its own branch.
<!-- /guide-only -->

```
! git -C "<your project path>" checkout -b feature/your-feature-name
```

Replace `<your project path>` with the path of your project. If you started Claude inside the project folder, plain `git` works, for example `! git status`.

### 2.6 Build the Next Piece

Ask Claude to build the next component from your plan. Be specific about what this piece should do and how it connects to what you already built:

```
In my project at <your project path>, now build
[the next piece from the plan]. It should [describe how it
connects to the first piece]. Follow the patterns we already use in
this project.
```

If the result does not match what you imagined, tell Claude what to change. This is a conversation, not a one-shot.

### 2.7 Build the Remaining Pieces

Continue building the remaining parts of your feature, one piece at a time. Each prompt should reference the plan and connect to what already exists:

```
In my project at <your project path>, next build
[another piece]. It needs to [describe the behavior and
how it integrates with what we have so far].
```

After each piece, verify it works. Test the integration between the pieces you have built so far.

**STOP -- What you just did:** You gave Claude multiple focused prompts to build your feature incrementally. Notice the pattern: each prompt specified what to build, how it connects to existing code, and what standards to follow. The more specific your prompt, the closer the result matches what you want. You also tested after each piece -- always verify Claude's output before moving on.

### 2.8 Write and Run Tests

<!-- guide-only -->
**Why this step:** Every project benefits from automated tests. Claude can write tests using whatever framework your project already uses -- pytest, Jest, Go's testing package, JUnit, or even a simple validation script. If your project does not have a test framework yet, this is a good time to add one.
<!-- /guide-only -->

Ask Claude to write tests for the feature you just built. Reference your project's existing test patterns:

```
In my project at <your project path>, write tests for the feature
we just built. Use [your test framework]
and follow the patterns in [your existing test directory]. Cover the
happy path, edge cases, and error handling. Then run them.
```

If your project has no tests yet, try:

```
In my project at <your project path>, set up a test framework
and write tests for the feature
we just built. Pick a framework that fits our language and project
structure. Then run the tests.
```

Watch Claude write the tests, run them, and fix any failures. The build-test-fix cycle is the core workflow -- Claude gets concrete error messages and fixes them immediately.

**STOP -- What you just did:** You just experienced the build-test-fix loop that will be your primary workflow for the rest of this project. Claude wrote tests, ran them, saw failures, fixed the code, and re-ran until everything passed. This tight feedback loop is why Claude Code is so effective -- Claude gets concrete error messages and fixes them immediately, rather than guessing.

### 2.9 Manual Testing

Test your feature manually. Run your application, exercise the new functionality, and look for anything that seems off. If you find issues -- bugs, unexpected behavior, integration problems -- tell Claude what you see and ask it to fix them.

```
In my project at <your project path>, I found an issue:
[describe what you observed]. The expected behavior
is [what should happen instead]. Fix it.
```

### 2.10 Commit and Merge

<!-- guide-only -->
**Why this step:** Committing through Claude Code (using `!` prefix for shell commands) keeps everything in one place. You do not need to switch terminals. The merge back to main means your feature branch work is now part of your stable codebase.
<!-- /guide-only -->

**If something goes wrong:** The most common issue on a first merge is a *conflict* -- when Git cannot figure out how to combine changes. For this module, `main` has not moved since you branched, so conflicts are not expected. If you do see a conflict message, do not panic -- ask Claude: "I got a merge conflict. Can you help me resolve it?" and Claude will walk you through it.

```
! git -C "<your project path>" status                # inspect what's about to be staged
! git -C "<your project path>" add <files or dirs you want to commit>   # name them explicitly
! git -C "<your project path>" commit -m "feat: add [your feature description]"
! git -C "<your project path>" checkout main
! git -C "<your project path>" merge feature/your-feature-name
```

Replace `<your project path>` with the path of your project. If you started Claude inside the project folder, plain `git` works, for example `! git status`. Give the names after `git add` as paths from the project folder.

**Heads up:** `git add -A` is tempting, but it will stage `.env` files, IDE configs, and build artifacts you may not have meant to commit. Run `git status` first, then `git add` the specific paths you actually want. The first time someone commits a `.env` is a very bad day.

**Note:** Real teams open a pull request and get a review here — we're fast-forwarding for solo learning. Module 10 covers the full PR + review workflow.

### 2.11 Branching & Quick Plans

Two workflow tricks to try now:

**`/branch`** -- makes a copy of your current conversation so you can explore a tangent without losing your main thread. Useful when you want to try something risky without burning your main session.

**`/plan <description>`** -- starts planning on the topic you describe. Example: `/plan add a contact form to the homepage`. In fullscreen mode in a terminal at least 110 columns wide, it opens a sidebar, and your session stays in its current mode, so Claude can edit files while it plans. When you want a plan before any edits, use plan mode as in step 2.1.

<details>
<summary><strong>Advanced settings you can ignore for now</strong></summary>

- **Session naming from plans.** When you accept a plan, your session is automatically named from the plan content, making `/resume` more useful.
- **Git instruction control.** The `includeGitInstructions` setting (or `CLAUDE_CODE_DISABLE_GIT_INSTRUCTIONS` env var) lets you remove Claude's built-in commit workflow from the system prompt if your CLAUDE.md already has custom git rules.
- **Edit without Read.** The Edit tool now works on files you have viewed via Bash (`sed -n` or `cat`), without requiring a separate `Read` call first -- fewer permission prompts when you are already looking at file content.

</details>

> **STOP** -- In manual mode, try `/plan add a contact form to the homepage`. Look at the mode indicator: did it change to `plan mode on`, or did a sidebar open? Do not approve any edits. If a sidebar opened, do not press `Enter` in the empty input box, because that carries out the plan. If the indicator says `plan mode on`, press `Esc` at the approval question and go back to manual mode as in step 2.4.

### 2.12 `--from-pr` across multiple PR providers (v2.1.119)

`claude --from-pr <N>` now also accepts full URLs for GitLab merge-requests, Bitbucket pull-requests, and GitHub Enterprise PRs — not just github.com numbers.

Examples of what now works:

```
claude --from-pr https://gitlab.mycorp.internal/backend/api/-/merge_requests/42
claude --from-pr https://bitbucket.org/myteam/website/pull-requests/7
claude --from-pr https://github.mycorp.com/platform/svc/pull/118
```

Before this, only `github.com` URLs and bare numbers resolved. If your team hosts code somewhere other than github.com, you can now resume a CC session linked to any PR across your forges with the same flag.

### Heads Up -- What's Coming in Module 3

Module 3 introduces **rule files** -- small Markdown files in `.claude/rules/` that tell Claude how to write code for different parts of your project. You will see files that start with `---` marks at the top, followed by a line like `paths: ["*.py"]`.

That opening block is called **frontmatter** -- metadata about the file, written in a format called **YAML**. Think of it like a form at the top of the document telling Claude Code how to use the file. One-sentence version: frontmatter lines are the file's settings, the body is its content. You will see much more of this starting in Module 3 and throughout skills, hooks, and agents.

If either term is still fuzzy, the [glossary](../../../GLOSSARY.md) has plain-English definitions.

### Checkpoint

You just planned and built a real feature for your project. Plan mode helped you think before building, and you shipped something real.

- [ ] Tried `/branch` and `/plan <description>` quick workflow
- [ ] You used plan mode to design the feature before writing code
- [ ] You ran `/model` and know which model you have
- [ ] The feature was built incrementally -- scoped pieces, not all at once
- [ ] Each piece was verified before moving to the next
- [ ] Automated tests exist and pass for the new feature
- [ ] Manual testing confirmed the feature works as expected
- [ ] Changes are committed and merged to main
