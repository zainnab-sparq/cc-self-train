# Module 6 -- MCP Servers

<!-- progress:start -->
**Progress:** Module 6 of 10 `[██████░░░░]` 60%

**Estimated time:** ~60-75 min
<!-- progress:end -->

<details>
<summary>What you’ll use in this module</summary>

**CC features:** MCP servers, .mcp.json, scopes, skills+MCP, claude mcp add

**Persona -- Collaborator:** Ask before telling, give pointers not answers. "What do you think…", "Try this and tell me…"

</details>

In this module you connect Claude to external tools through the Model Context Protocol.

> **New term this module uses:**
> - **MCP (Model Context Protocol)** -- an open standard for connecting Claude Code to external tools (databases, APIs, filesystems). An **MCP server** is a small program that exposes tools Claude can call. You install one with `claude mcp add`. Think of MCP as the "USB port" that lets Claude plug into other systems.
>
> See the [glossary](../../../GLOSSARY.md) for related terms.

**Which folder?** The steps in this module assume that you started Claude in the course root (`cc-self-train`). Claude Code loads `.claude/skills/` and `.mcp.json` from that folder. Your program is in `workspace/sentinel/`, so the commands and prompts name that path. If you started Claude inside the project folder, remove `workspace/sentinel/` from the paths. When a step says "restart" or "new session", type `/exit` and run `claude` in the same folder.

### 6.1 What Is MCP

Ask Claude what MCP is and how it extends Claude Code's capabilities.

Try something like:

```
What is the Model Context Protocol? How do MCP servers give you new abilities?
```

MCP servers give Claude access to external tools, databases, and APIs through a standardized protocol. Claude can call MCP tools just like its built-in tools (Read, Write, Bash, etc.).

### 6.1b MCP Transports

MCP servers talk to Claude Code over a **transport**. You will see three:

- **`stdio`** (default) -- the MCP server runs as a subprocess Claude spawns. The server reads requests from stdin and writes responses to stdout. Use this for local tools (filesystems, databases, local APIs). This is what 90% of `claude mcp add` commands use.
- **`http`** -- the MCP server is a long-running HTTP service. You give Claude a URL and it makes HTTP requests to the server. Use this when the MCP server is shared across machines or already running as a web service.
- **`sse`** (server-sent events) -- an older transport for remote servers. It is deprecated.

**Rule of thumb:** Start with `stdio`. Move to `http` if you need the server to run on a different machine. `sse` is deprecated: use `http` for every remote server. Claude Code switches to SSE when a server supports only that.

### 6.1c MCP Security Posture

Before you connect your first MCP server, three security concepts worth holding in mind.

**Untrusted servers run arbitrary code.** Adding an MCP server means Claude can call into whatever that server does. For a local `stdio` server this is "whatever command you spawned" — you're the one who typed it. For an `http` or `sse` server it's "whatever the remote service does" — you're trusting whoever operates that URL. `.mcp.json` in a cloned repo is a third-party pushing a server definition at you (see the `.mcp.json` caveat later in this module). Before connecting, ask: who wrote this server? Who's running it? What does it need to work (file access, database creds, network reach)? If any answer is "not sure," run Claude Code in a container or virtual machine, or skip the server. The Bash sandbox does not limit local MCP servers.

**Elicitation lets servers ask you questions.** MCP servers can emit elicitation requests mid-conversation — "I need an API key to proceed" or "Confirm you want me to write to this path." Claude surfaces these for approval. There's also an auto-answer mechanism for routine prompts.

The abuse pattern: a compromised server emits an elicitation that looks routine ("retry with default parameters?") but carries a parameter change under the hood. Auto-answering elicitations from untrusted servers is the same trust decision as permanent-approving a command — fine for well-known routine interactions, risky otherwise. When in doubt, answer each elicitation manually.

**Permission rules limit the attack surface.** Deny the tools that you do not need in the `permissions` block of your settings. For read-only work, deny every tool that can write, not only the tool with "delete" in its name. The `query` tool of the SQLite server in this module runs any SQL, so it can also delete: deny it too, for example `"deny": ["mcp__sentinel-db__query", "mcp__sentinel-db__create_record", "mcp__sentinel-db__update_records", "mcp__sentinel-db__delete_records"]`, or connect the server to a copy of the database. (Do not deny `query` for this module: the exercises use it.) `/mcp` shows the tools of each server. Don't hand an MCP server write access to the filesystem unless it genuinely needs that to work.

The principle: every MCP server is a new principal in your trust boundary. Treat it like a service account with narrow scopes, not like you gave it root. See also [docs/SAFETY-AND-TRUST.md](../../../docs/SAFETY-AND-TRUST.md) for the cross-feature threat model.

**Verify the package exists before installing.** MCP scopes and names change. Before running any `claude mcp add ... -- npx -y <package>` command in this module, verify:

```bash
npm view <package>
```

If that returns 404, the package doesn't exist — ask Claude for the current equivalent and verify again. The commands below use packages confirmed real at the time of writing (`@modelcontextprotocol/server-filesystem` is Anthropic-published; `mcp-sqlite` is community-maintained). Treat community packages with the same scrutiny you'd give any npm dependency. See SAFETY-AND-TRUST.md §2 on hallucinated packages.

**Keep the versions.** `npx -y` downloads and runs a package with your user rights and asks nothing. The version pin covers only that package, not its dependencies, and it does not mean that somebody reviewed the code. Skip the step if you are not sure. If Claude writes `.mcp.json`, make sure that it keeps the versions. The filesystem server needs Node.js 24 or later. Check with `node --version`.

### 6.2 Add a SQLite MCP Server

<!-- guide-only -->
**Why this step:** MCP servers give Claude new capabilities it does not have built in. By adding a SQLite server, Claude can directly query and modify a database -- no need to write scripts that Claude then runs via Bash. This is a cleaner, more reliable way to work with structured data.
<!-- /guide-only -->

You will use SQLite to store analysis results, coverage history, and trend data. Add the SQLite MCP server.

Run each `claude mcp add` command in a terminal, in the course root (the folder where you start Claude), not inside Claude and not in another folder: a local server belongs to the project where you ran the command. The shell replaces `$PWD` with the absolute path of that folder. In Windows `cmd.exe`, use PowerShell instead, or type the full path in place of `$PWD`. Start a new Claude Code session after you add a server.

```
claude mcp add --transport stdio sentinel-db -- npx -y mcp-sqlite@1.0.9 "$PWD/workspace/sentinel/sentinel.db"
```

On Windows, you may need:

```
claude mcp add --transport stdio sentinel-db -- cmd /c npx -y mcp-sqlite@1.0.9 "$PWD/workspace/sentinel/sentinel.db"
```

### 6.3 Add a Filesystem MCP Server

```
claude mcp add --transport stdio sentinel-fs -- npx -y @modelcontextprotocol/server-filesystem@2.4.3 "$PWD/workspace/sentinel"
```

On Windows:

```
claude mcp add --transport stdio sentinel-fs -- cmd /c npx -y @modelcontextprotocol/server-filesystem@2.4.3 "$PWD/workspace/sentinel"
```

**STOP -- What you just did:** You added two MCP servers using `claude mcp add`. Each server runs as a separate process that Claude communicates with through the Model Context Protocol. The SQLite server gives Claude direct database access, and the filesystem server gives it structured file operations. Notice that `claude mcp add` registered these servers locally -- they are stored in local scope (your `~/.claude.json`, under this project's path), not in the project yet. You will fix that in Step 6.

**Engineering value:**
- *Entry-level:* MCP servers are like USB ports for Claude — they let you plug in new capabilities without changing Claude itself.
- *Mid-level:* In real engineering workflows, MCP connects Claude to your actual tools — Jira for ticket tracking, Figma for designs, Sentry for error monitoring. Claude stops being a code-only tool and becomes a full engineering assistant.
- *Senior+:* MCP is a standardized integration protocol — like LSP (Language Server Protocol) but for AI tool access. Building on open standards means your MCP configurations work across any AI tool that supports the protocol, not just Claude.

Want to verify the MCP servers are connected?

### 6.4 Verify With /mcp

Inside Claude Code:

```
/mcp
```

You should see both `sentinel-db` and `sentinel-fs` listed as connected servers.

### 6.5 Use the SQLite MCP Server

Ask Claude to set up the database schema using the MCP server. Describe the tables you need -- scan results, individual issues, and coverage data. Tell Claude to also insert a sample record so you can verify everything works.

Try something like:

```
Using the sentinel-db MCP server, create tables for scan results, issues, and coverage tracking. I need things like timestamps, file paths, severity levels, and coverage percentages. Then insert a sample scan result from our last sentinel scan.
```

Claude will use the MCP SQLite tools (like `mcp__sentinel-db__query`) to create tables and insert data. Watch how it interacts with the database through natural language -- no SQL scripts needed.

**STOP -- What you just did:** You watched Claude use MCP tools to create database tables and insert data -- all through natural language. Instead of writing SQL scripts and running them manually, you asked Claude what you wanted and it used the `mcp__sentinel-db__query` tool directly. This is the power of MCP: Claude treats external tools just like its built-in tools. You will use this pattern whenever Sentinel needs to store or retrieve structured data.

**Quick check before continuing:**
- [ ] Both MCP servers show as connected when you run `/mcp`
- [ ] The `workspace/sentinel/sentinel.db` database exists with scan_results, issues, and coverage tables
- [ ] You can see Claude using `mcp__sentinel-db__` tools in its output

### 6.6 Create a Project-Scoped .mcp.json

Ask Claude to create a `.mcp.json` file. In a team, this file gives everyone the same MCP setup.

Try something like:

```
Create a .mcp.json file in the course root (cc-self-train) with both the sentinel-db and sentinel-fs server configurations. Use the same packages and versions as my local servers. Write the paths as ${CLAUDE_PROJECT_DIR:-.}/workspace/sentinel/sentinel.db and ${CLAUDE_PROJECT_DIR:-.}/workspace/sentinel.
```

`${CLAUDE_PROJECT_DIR:-.}` stands for the folder where you started Claude. It keeps your home path out of the file.

For this exercise, `.mcp.json` goes in the course root, because your session loads it from there. You do not need to commit it to your copy of the course. In a normal project, it goes in the root of that project, and you commit it so teammates get the same MCP setup.

Then remove the local copies, or they hide the project ones. In a terminal in the course root, run:

```
claude mcp remove sentinel-db --scope local
claude mcp remove sentinel-fs --scope local
```

Restart Claude Code, approve the servers from `.mcp.json` when it asks, and check `/mcp`.

**`.mcp.json` is shipped with your repo.**

The `.mcp.json` file is a shared trust surface — everyone who clones the repo gets the same MCP servers configured. That's the whole point for team setup, but it's also the risk: a PR that adds a new MCP server to `.mcp.json` is a supply-chain event. The added server can point at any URL, any command. On first use Claude Code prompts for permission, but learners trained to approve prompts fast will approve it without reading. `claude -p` shows no prompt and connects these servers without asking. Read `.mcp.json` before you run it in a repo that you did not write.

Treat `.mcp.json` diffs in PRs with the same review bar as CI config changes or GitHub Actions workflow changes. Ask: what command or URL is being added, who controls it, what data does it see once connected.

### 6.7 Understand MCP Scopes

<!-- guide-only -->
**Why this step:** MCP scopes determine who can use a server and where the config is stored. Getting this wrong means teammates cannot use your MCP setup, or you accidentally expose a local-only server in version control. Understanding scopes now saves confusion later.
<!-- /guide-only -->

Ask Claude about the different MCP scopes and when to use each one.

Try something like:

```
Explain MCP server scopes -- local, project, and user. When should I use each one, and where does each config live?
```

- **Local** (default): private to you, stored in ~/.claude.json under your project path
- **Project**: shared via `.mcp.json` in the project root, committed to version control
- **User**: available across all your projects, stored in ~/.claude.json

**Engineering value:**
- *Entry-level:* Committing `.mcp.json` means anyone who clones your repo gets the same MCP servers — no setup instructions to follow.
- *Mid-level:* Project-scoped MCP config is infrastructure-as-code for AI tooling. New team members clone, run `claude`, and everything just works.

### 6.8 Create a Skill That Uses MCP

<!-- guide-only -->
**Why this step:** This is where skills and MCP come together. You are about to create a skill that queries your SQLite database through MCP. This pattern -- a skill that orchestrates MCP tool calls -- is one of the most powerful combinations in Claude Code. The skill provides the workflow logic, and MCP provides the data access.
<!-- /guide-only -->

Ask Claude to create a skill that queries the SQLite database for coverage trends. Describe what you want it to show -- recent coverage entries, a trend visualization, regressions, and a summary.

Try something like:

```
Create a skill at .claude/skills/coverage-trend/SKILL.md that queries the sentinel-db MCP server for coverage history. It should show the last N entries (default 10, configurable via arguments), display a trend chart, highlight regressions over 2%, and summarize current coverage. It should use the mcp__sentinel-db__query tool.
```

This is where skills and MCP come together -- the skill provides the workflow logic, and MCP provides the data access.

Test it:

```
/coverage-trend --last 5
```

### 6.9 Connect a Tool You Actually Use

The MCP servers you added above are local utilities -- SQLite and filesystem. But MCP also connects to cloud tools you already use.

**What tools do you use day-to-day?** Think about your code hosting (GitHub), error monitoring (Sentry), and project management (Jira, Linear). Many of these have MCP servers you can connect to Claude Code. Pick one from the table below, or browse `context/mcp.txt` for the full list:

| Tool | What it gives you | Command |
|------|------------------|---------|
| GitHub | Read repos, PRs, issues -- analyze code from any repo | `claude mcp add --transport http github https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer YOUR_GITHUB_PAT"` |
| Sentry | Surface real production errors to write tests against | `claude mcp add --transport http sentry https://mcp.sentry.dev/mcp` |
| Linear | Connect Sentinel findings to Linear issues | `claude mcp add --transport http linear https://mcp.linear.app/mcp` |
| Jira / Confluence | Track issues, search docs from inside Claude | `claude mcp add --transport http atlassian https://mcp.atlassian.com/v1/mcp` |

Notice the `--transport http` flag -- that is how you connect to remote cloud servers (as opposed to `--transport stdio` for local servers like SQLite).

The GitHub server needs a personal access token. First create a fine-grained token in your [GitHub token settings](https://github.com/settings/personal-access-tokens), then put it in place of `YOUR_GITHUB_PAT` when you run the command in your terminal. Do not paste the token into the chat or into `.mcp.json`. The command stores it in `~/.claude.json`, so do not share that file.

If you want the server available across all your projects, add `--scope user`:

```
claude mcp add --transport http github --scope user https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer YOUR_GITHUB_PAT"
```

After adding, start a new session and run `/mcp` to verify the connection. Sign in there if the server asks for it. GitHub uses the token, so it needs no sign-in. Then try it out:

Try something like:

```
Using the GitHub MCP server, look at the open issues in [your repo]. Run Sentinel against the affected files and see if the issues are detectable.
```

This section is optional -- if you do not use any of these tools, skip ahead to the checkpoint.

### 6.10 MCP Elicitation & Channels

Two major MCP capabilities have landed. How might you use them?

**Elicitation** (v2.1.76) — MCP servers can now request structured input from you mid-task. When a server needs information it can't get on its own, Claude Code displays an interactive dialog (form fields or browser URL). No configuration needed on your side — dialogs appear automatically. Use the `Elicitation` hook to auto-respond programmatically.

**Channels** (v2.1.80, research preview) — MCP servers can push messages directly into your session. A server declares `claude/channel` capability, and you opt in with `--channels` at startup. Use cases: reacting to Telegram messages, Discord chats, CI results, or monitoring alerts while you work.

**OAuth discovery** (v2.1.69) — MCP servers can now set `oauth.authServerMetadataUrl` for custom OAuth metadata discovery when standard discovery fails.

What kind of MCP server would benefit most from elicitation in your workflow? Think about servers that need credentials or configuration mid-task.

> **STOP** — Consider how elicitation and channels could enhance your MCP setup.

### 6.11 Skip tool-search deferral with `alwaysLoad` (v2.1.121)

By default, MCP tools are lazy-loaded through tool-search to keep your context lean -- Claude only sees a server's tools after asking for them. As of v2.1.121, you can opt a server out of that deferral with `"alwaysLoad": true` in `.mcp.json`:

```json
{
  "mcpServers": {
    "sentinel-db": {
      "command": "npx",
      "args": ["-y", "mcp-sqlite@1.0.9", "${CLAUDE_PROJECT_DIR:-.}/workspace/sentinel/sentinel.db"],
      "alwaysLoad": true
    }
  }
}
```

Use it for small, frequently-needed servers (the analyzer's SQLite store, a project-specific scanner) where the lazy-load round-trip is wasted overhead. Avoid it for servers with dozens of tools -- the tool descriptions count against your context window even when unused.

> **STOP** -- Add `"alwaysLoad": true` to the `sentinel-db` entry in `.mcp.json` and restart Claude Code. Check `/mcp`: the server must be connected. Then run `/context all`: it must not label the tools of this server `(deferred)` or `(loaded on-demand)`.

### 6.12 MCP polish: tool counts, channels-with-API, reserved names

Three small MCP changes since v2.1.122:

**`/mcp` shows per-server tool counts** (v2.1.128). Each connected server now displays its tool count (e.g., "github · 14 tools"). Servers that connected but failed `tools/list` show "connected · tools fetch failed" instead of silently appearing with 0 tools -- much easier to spot misconfiguration.

**`--channels` works with API-key auth** (v2.1.128). Previously OAuth-only. Now also works with `ANTHROPIC_API_KEY` / `ANTHROPIC_AUTH_TOKEN`. Console organizations with managed settings must explicitly set `channelsEnabled: true`; consumer/individual API-key users get it automatically.

**`workspace` is now a reserved server name** (v2.1.128). If you have a server named `workspace` in `.mcp.json` or your settings, rename it -- it'll be skipped at startup with a warning. Claude Code reserves the names of its built-in servers, for example `workspace` and `computer-use`.

> **STOP** -- Run `/mcp` and check that your servers show tool counts. If any show 0 tools (legitimately), or "connected · tools fetch failed", that's a misconfiguration to investigate.

### 6.13 `CLAUDE_PROJECT_DIR` in MCP & live reconnect

Two v2.1.139 MCP conveniences:

**`CLAUDE_PROJECT_DIR` reaches stdio servers.** MCP stdio servers now get `CLAUDE_PROJECT_DIR` in their environment (matching hooks), and plugin MCP configs can use `${CLAUDE_PROJECT_DIR}` in `command`/`args`. In `.mcp.json`, write it with a default, as you did above: `${CLAUDE_PROJECT_DIR:-.}`. A server can resolve project-relative paths no matter what directory Claude is in -- this complements `${CLAUDE_PLUGIN_ROOT}`, which points at the plugin directory.

**`/mcp` Reconnect hot-reloads `.mcp.json`.** The Reconnect action now re-reads `.mcp.json` before reconnecting, so config edits apply without restarting the session. A failed reconnect now shows the HTTP status and URL instead of a generic error.

> **STOP** -- In the `sentinel-db` entry of your `.mcp.json`, change `sentinel.db` to `sentinel-test.db`. Use `/mcp` -> `sentinel-db` -> Reconnect, then ask Claude to list the tables: the test database has none. Change the name back, reconnect again, and delete `sentinel-test.db`. If the change does not show, restart Claude Code.

### Checkpoint

Your analyzer now has a real database backing it. Claude can query scan results, track trends, and connect to external tools -- all through MCP.

- [ ] SQLite MCP server is connected (verify with `/mcp`)
- [ ] Filesystem MCP server is connected
- [ ] Database tables exist for scan_results, issues, and coverage
- [ ] `.mcp.json` exists in the course root with both servers, and the local copies are removed
- [ ] `/coverage-trend` skill works and queries the SQLite database
- [ ] You understand the three MCP scopes (local, project, user)
- [ ] Understand MCP elicitation and channels
- [ ] (Optional) You connected an MCP server for a tool you actually use
- [ ] Set `"alwaysLoad": true` on at least one server in `.mcp.json`
- [ ] Ran `/mcp` and confirmed each connected server shows a tool count (no silent 0-tool servers)
- [ ] Reconnected an MCP server via `/mcp` after editing `.mcp.json` (no restart), and know stdio servers now receive `CLAUDE_PROJECT_DIR`
