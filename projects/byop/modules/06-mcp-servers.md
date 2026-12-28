# Module 6 -- MCP Servers

<!-- progress:start -->
**Progress:** Module 6 of 10 `[██████░░░░]` 60%

**Estimated time:** ~60-75 min
<!-- progress:end -->

<details>
<summary>What you’ll use in this module</summary>

**CC features:** MCP servers, `.mcp.json`, scopes, skills+MCP, `claude mcp add`

**Persona -- Collaborator:** Ask before telling, give pointers not answers. "What do you think...", "Try this and tell me..."

</details>

> **New term this module uses:**
> - **MCP (Model Context Protocol)** -- an open standard for connecting Claude Code to external tools (databases, APIs, filesystems). An **MCP server** is a small program that exposes tools Claude can call. You install one with `claude mcp add`. Think of MCP as the "USB port" that lets Claude plug into other systems.
>
> See the [glossary](../../../GLOSSARY.md) for related terms.

**Which folder?** Claude Code loads `.claude/skills/` and `.mcp.json` from the folder where you started Claude: the course root (`cc-self-train`) or your project. Your program is in `<your project path>`, so the commands and prompts name that path. Replace it with the absolute path of your project. On Windows, write it with forward slashes, for example `C:/code/my-app`. When a step says "restart" or "new session", type `/exit` and run `claude` in the same folder.

### 6.1 What Is MCP

<!-- guide-only -->
**Why this step:** Until now, Claude Code has only worked with local files and shell commands. MCP (Model Context Protocol) servers extend Claude's reach to external systems -- file servers, web APIs, databases, and more. This is what turns Claude Code from a code assistant into an integration platform.
<!-- /guide-only -->

MCP (Model Context Protocol) is an open standard for connecting AI tools to
external data sources and APIs. MCP servers give Claude Code access to
databases, file systems, APIs, and more.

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

**Permission rules limit the attack surface.** Deny the tools that you do not need in the `permissions` block of your settings, for example `"deny": ["mcp__project-fs__write_file"]`. A rule covers only the tool that it names. If you only need a server to read, look at its tools in `/mcp` and deny each one that can write. Don't hand an MCP server write access to the filesystem unless it genuinely needs that to work.

The principle: every MCP server is a new principal in your trust boundary. Treat it like a service account with narrow scopes, not like you gave it root. See also [docs/SAFETY-AND-TRUST.md](../../../docs/SAFETY-AND-TRUST.md) for the cross-feature threat model.

**Verify the package exists before installing.** MCP scopes and names change. Before running any `claude mcp add ... -- npx -y <package>` command in this module, verify:

```bash
npm view <package>
```

If that returns 404, the package doesn't exist — ask Claude for the current equivalent and verify again. The commands below use packages confirmed real at the time of writing (`@modelcontextprotocol/server-filesystem` is Anthropic-published; `mcp-fetch-server` is community-maintained). Treat community packages with the same scrutiny you'd give any npm dependency. See SAFETY-AND-TRUST.md §2 on hallucinated packages.

**Keep the versions.** `npx -y` downloads and runs a package with your user rights and asks nothing. The version pin covers only that package, not its dependencies, and it does not mean that somebody reviewed the code. Skip the step if you are not sure. If Claude writes `.mcp.json`, make sure that it keeps the versions. The filesystem server needs Node.js 24 or later. Check with `node --version`.

### 6.2 Add an MCP Server Relevant to Your Stack

Pick the MCP server that best fits your project. Here are common choices by project type:

| Project Type | Recommended MCP Server | What It Gives You |
|-------------|----------------------|-------------------|
| Any project | Filesystem | Enhanced file operations beyond built-in Read/Write |
| Web app with DB | Database (Postgres, SQLite) | Query and inspect your database from Claude |
| Web frontend | Fetch | Pull in real content, APIs, design references |
| API project | Fetch | Test external endpoints, pull API specs |
| Data project | Filesystem + Fetch | Access data files and remote data sources |

Add the one that fits your project best.

Run each `claude mcp add` command in a terminal, in the folder where you start Claude, not inside Claude and not in another folder: a local server belongs to the project where you ran the command. Start a new Claude Code session after you add a server.

For filesystem (works for any project):

On Windows:

```
claude mcp add --transport stdio project-fs -- cmd /c npx -y @modelcontextprotocol/server-filesystem@2.4.3 "<your project path>"
```

On macOS/Linux:

```
claude mcp add --transport stdio project-fs -- npx -y @modelcontextprotocol/server-filesystem@2.4.3 "<your project path>"
```

For Fetch (web projects, API projects):

On Windows:

```
claude mcp add --transport stdio project-fetch -- cmd /c npx -y mcp-fetch-server@2.0.1
```

On macOS/Linux:

```
claude mcp add --transport stdio project-fetch -- npx -y mcp-fetch-server@2.0.1
```

If your project uses a database, check `context/mcp.txt`: it has a PostgreSQL example and a Supabase server. For another database, look in its documentation for an MCP server. Add a version to each `npx` package.

**STOP -- What you just did:** You connected your first MCP server and it's one that actually fits your project's stack. The key command pattern is `claude mcp add --transport stdio <name> -- <command>`. You will use this same pattern to add any MCP server.

**Engineering value:**
- *Entry-level:* MCP servers are like USB ports for Claude -- they let you plug in new capabilities without changing Claude itself.
- *Mid-level:* In real engineering workflows, MCP connects Claude to your actual tools -- Jira for ticket tracking, Figma for designs, Sentry for error monitoring. Claude stops being a code-only tool and becomes a full engineering assistant.
- *Senior+:* MCP is a standardized integration protocol -- like LSP (Language Server Protocol) but for AI tool access. Building on open standards means your MCP configurations work across any AI tool that supports the protocol, not just Claude.

### 6.3 Try Your MCP Server

Use the MCP server you just added for a real task in your project. The task depends on which server you added:

**Filesystem server:** Ask Claude to use the MCP filesystem tools to analyze your project structure, find large files, or reorganize a directory.

```
Using the filesystem MCP server, analyze the directory structure of <your project path> and suggest which files could be better organized.
```

**Fetch server:** Ask Claude to pull in real data relevant to your project -- an API response, documentation, or a dependency's changelog.

```
Using the fetch MCP server, pull the latest changelog for [your main dependency] and summarize what changed in the most recent version.
```

**Database server:** Ask Claude to inspect your schema or run a diagnostic query.

```
Using the database MCP server, show me the current schema and flag any tables missing indexes on foreign keys.
```

### 6.4 Check MCP Status

```
/mcp
```

This shows all connected servers, their status, and available tools. You should see your MCP server listed and connected.

**STOP -- What you just did:** You used an MCP server for a real task in your project -- not a toy example, but something that actually helped. This is the key insight: MCP servers are most valuable when they connect Claude to the tools and data sources your project actually depends on.

**Quick check before continuing:**
- [ ] `/mcp` shows your MCP server as connected
- [ ] You used the MCP server for a real task in your project
- [ ] The result was useful (not just a demo)

### 6.5 Create .mcp.json for Team Sharing

To share MCP configuration with your team (or your future self on another machine), use the project scope. Run this in the folder where you start Claude:

```
claude mcp add --transport stdio project-fs --scope project -- npx -y @modelcontextprotocol/server-filesystem@2.4.3 "<your project path>"
```

This creates a `.mcp.json` file in that folder:

```json
{
  "mcpServers": {
    "project-fs": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem@2.4.3", "<your project path>"],
      "env": {}
    }
  }
}
```

Your session loads `.mcp.json` from the folder where you started Claude. If that is the course root, you do not need to commit the file there. In a normal project, it goes in the root of that project, and you commit it so teammates get the same MCP setup. Before you commit it, change the path to `${CLAUDE_PROJECT_DIR:-.}`, which stands for the folder where you started Claude. If your server requires secrets (API keys, database URLs), those should go in environment variables -- never in `.mcp.json`.

Then remove the local copy, or it hides the project one. In a terminal in the folder where you start Claude, run:

```
claude mcp remove project-fs --scope local
```

Restart Claude Code, approve the server from `.mcp.json` when it asks, and check `/mcp`. If you added only a Fetch or database server in 6.2, use its name and its command from 6.2 in these commands and in the steps below.

**`.mcp.json` is shipped with your repo.**

The `.mcp.json` file is a shared trust surface — everyone who clones the repo gets the same MCP servers configured. That's the whole point for team setup, but it's also the risk: a PR that adds a new MCP server to `.mcp.json` is a supply-chain event. The added server can point at any URL, any command. On first use Claude Code prompts for permission, but learners trained to approve prompts fast will approve it without reading. `claude -p` shows no prompt and connects these servers without asking. Read `.mcp.json` before you run it in a repo that you did not write.

Treat `.mcp.json` diffs in PRs with the same review bar as CI config changes or GitHub Actions workflow changes. Ask: what command or URL is being added, who controls it, what data does it see once connected.

### 6.6 Understand MCP Scopes

| Scope | Where Stored | Who Sees It |
|-------|-------------|------------|
| **local** (default) | `~/.claude.json` under project path | Only you, this project |
| **project** | `.mcp.json` in project root | Everyone (via version control) |
| **user** | `~/.claude.json` | Only you, all projects |

<!-- guide-only -->
**Why this step:** The three scopes (local, project, user) control who sees an MCP configuration. The `project` scope creates `.mcp.json` which gets committed to git -- every teammate who clones the repo gets the same MCP servers automatically. This is how you standardize a team's tool setup.
<!-- /guide-only -->

**Engineering value:**
- *Entry-level:* Committing `.mcp.json` means anyone who clones your repo gets the same MCP servers -- no setup instructions to follow.
- *Mid-level:* Project-scoped MCP config is infrastructure-as-code for AI tooling. New team members clone, run `claude`, and everything just works.

### 6.7 Create a Skill That Orchestrates MCP Tools

Create a skill that combines MCP tools with built-in tools into a workflow that matters for your project. Think about what multi-step process you'd automate:

- **Build and validate:** lint, test, build, then summarize results
- **Deploy prep:** run checks, generate changelog, package artifacts
- **Database refresh:** pull schema, run migrations, verify integrity
- **Dependency audit:** fetch latest versions, check for vulnerabilities, update lockfile

Describe the workflow to Claude:

```
Create a skill that [describe your multi-step workflow] for the project in <your project path>. Set disable-model-invocation to true and include mcp__project-fs__* in the allowed-tools so it can use the filesystem MCP server. Also include any other MCP tools it needs.
```

Replace `project-fs` with whatever you named your MCP server. Discuss the steps with Claude -- you might want different ordering or additional checks.

Test it by invoking the skill.

**STOP -- What you just did:** You created a skill that combines MCP tools with built-in tools into a single workflow. The `allowed-tools` frontmatter field (`mcp__project-fs__*`) lets Claude use all tools of that server without a permission prompt while the skill runs, also the tools that write. The naming pattern is `mcp__<server-name>__<tool-name>`. This is the Skills + MCP integration pattern -- your most powerful automation combines custom skills with external data sources.

### 6.8 Connect a Tool You Actually Use

The MCP servers you added above are local utilities. But MCP also connects to cloud tools you already use.

**What tools do you use day-to-day?** Think about your design tools (Figma, Canva), deployment platforms (Netlify, Cloudflare), and project management (Jira, Linear). Many of these have MCP servers you can connect to Claude Code. Pick one from the table below, or browse `context/mcp.txt` for the full list:

| Tool | What it gives you | Command |
|------|------------------|---------|
| Figma | Read design files, extract colors and specs | `claude mcp add --transport http figma-remote-mcp https://mcp.figma.com/mcp` |
| Canva | Search and export Canva designs | `claude mcp add --transport http canva https://mcp.canva.com/mcp` |
| Netlify | Deploy and manage your site from Claude | `claude mcp add --transport http netlify https://netlify-mcp.netlify.app/mcp` |
| Jira / Confluence | Track issues, search docs from inside Claude | `claude mcp add --transport http atlassian https://mcp.atlassian.com/v1/mcp` |

Notice the `--transport http` flag -- that is how you connect to remote cloud servers (as opposed to `--transport stdio` for local servers like the filesystem MCP).

If you want the server available across all your projects, add `--scope user`:

```
claude mcp add --transport http figma-remote-mcp --scope user https://mcp.figma.com/mcp
```

After adding, start a new session and run `/mcp` to authenticate and verify the connection. Then try it out with a real task in your project.

This section is optional -- if you do not use any of these tools, skip ahead to the checkpoint.

### 6.9 MCP Elicitation & Channels

Two major MCP capabilities have landed. How might you use them?

**Elicitation** (v2.1.76) — MCP servers can now request structured input from you mid-task. When a server needs information it can't get on its own, Claude Code displays an interactive dialog (form fields or browser URL). No configuration needed on your side — dialogs appear automatically. Use the `Elicitation` hook to auto-respond programmatically.

**Channels** (v2.1.80, research preview) — MCP servers can push messages directly into your session. A server declares `claude/channel` capability, and you opt in with `--channels` at startup. Use cases: reacting to Telegram messages, Discord chats, CI results, or monitoring alerts while you work.

**OAuth discovery** (v2.1.69) — MCP servers can now set `oauth.authServerMetadataUrl` for custom OAuth metadata discovery when standard discovery fails.

What kind of MCP server would benefit most from elicitation in your workflow? Think about servers that need credentials or configuration mid-task.

> **STOP** — Consider how elicitation and channels could enhance your MCP setup.

### 6.10 Skip tool-search deferral with `alwaysLoad` (v2.1.121)

By default, MCP tools are lazy-loaded through tool-search to keep your context lean -- Claude only sees a server's tools after asking for them. As of v2.1.121, you can opt a server out of that deferral with `"alwaysLoad": true` in `.mcp.json`:

```json
{
  "mcpServers": {
    "project-fs": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem@2.4.3", "<your project path>"],
      "alwaysLoad": true
    }
  }
}
```

Use it for small, frequently-needed servers in your workflow (a project-specific lint runner, a database connector) where the lazy-load round-trip is wasted overhead. Avoid it for servers with dozens of tools -- the tool descriptions count against your context window even when unused.

> **STOP** -- Add `"alwaysLoad": true` to the `project-fs` entry in `.mcp.json` and restart Claude Code. Check `/mcp`: the server must be connected. Then run `/context all`: it must not label the tools of this server `(deferred)` or `(loaded on-demand)`.

### 6.11 MCP polish: tool counts, channels-with-API, reserved names

Three small MCP changes since v2.1.122:

**`/mcp` shows per-server tool counts** (v2.1.128). Each connected server now displays its tool count (e.g., "github · 14 tools"). Servers that connected but failed `tools/list` show "connected · tools fetch failed" instead of silently appearing with 0 tools -- much easier to spot misconfiguration.

**`--channels` works with API-key auth** (v2.1.128). Previously OAuth-only. Now also works with `ANTHROPIC_API_KEY` / `ANTHROPIC_AUTH_TOKEN`. Console organizations with managed settings must explicitly set `channelsEnabled: true`; consumer/individual API-key users get it automatically.

**`workspace` is now a reserved server name** (v2.1.128). If you have a server named `workspace` in `.mcp.json` or your settings, rename it -- it'll be skipped at startup with a warning. Claude Code reserves the names of its built-in servers, for example `workspace` and `computer-use`.

> **STOP** -- Run `/mcp` and check that your servers show tool counts. If any show 0 tools (legitimately), or "connected · tools fetch failed", that's a misconfiguration to investigate.

### 6.12 `CLAUDE_PROJECT_DIR` in MCP & live reconnect

Two v2.1.139 MCP conveniences:

**`CLAUDE_PROJECT_DIR` reaches stdio servers.** MCP stdio servers now get `CLAUDE_PROJECT_DIR` in their environment (matching hooks), and plugin MCP configs can use `${CLAUDE_PROJECT_DIR}` in `command`/`args`. In `.mcp.json`, write it with a default: `${CLAUDE_PROJECT_DIR:-.}`. A server can resolve project-relative paths no matter what directory Claude is in -- this complements `${CLAUDE_PLUGIN_ROOT}`, which points at the plugin directory.

**`/mcp` Reconnect hot-reloads `.mcp.json`.** The Reconnect action now re-reads `.mcp.json` before reconnecting, so config edits apply without restarting the session. A failed reconnect now shows the HTTP status and URL instead of a generic error.

> **STOP** -- In the `project-fs` entry of your `.mcp.json`, add `/docs` to the end of the folder path (use a folder that exists). Use `/mcp` -> `project-fs` -> Reconnect, then open the server in `/mcp` and check that its command line shows the new path. Change the path back and reconnect again. If your server has no folder path, set `"env": {"DEMO": "1"}` in its entry instead, reconnect, check that it still connects, and set `"env"` back to `{}`. If the change does not show, restart Claude Code.

### Checkpoint

Claude Code now reaches beyond your local files. MCP servers give it access to databases, APIs, and tools you already use -- that's a big expansion of what's possible.

- [ ] At least one MCP server is connected (`/mcp` shows it active)
- [ ] You used the MCP server for a real task in your project
- [ ] `.mcp.json` exists in the folder where you started Claude, and the local copy of its server is removed
- [ ] You understand the three MCP scopes (local, project, user)
- [ ] A skill orchestrates MCP tools with built-in tools for a multi-step workflow
- [ ] Understand MCP elicitation and channels
- [ ] (Optional) You connected an MCP server for a cloud tool you actually use
- [ ] Set `"alwaysLoad": true` on at least one server in `.mcp.json`
- [ ] Ran `/mcp` and confirmed each connected server shows a tool count (no silent 0-tool servers)
- [ ] Reconnected an MCP server via `/mcp` after editing `.mcp.json` (no restart), and know stdio servers now receive `CLAUDE_PROJECT_DIR`
