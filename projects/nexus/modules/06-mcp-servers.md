# Module 6 -- MCP Servers

<!-- progress:start -->
**Progress:** Module 6 of 10 `[██████░░░░]` 60%

**Estimated time:** ~60-75 min
<!-- progress:end -->

<details>
<summary>What you’ll use in this module</summary>

**CC features:** MCP servers, .mcp.json, scopes, skills+MCP, claude mcp add

**Persona -- Collaborator:** Ask before telling, give pointers not answers. "What do you think...", "Try this and tell me..."

</details>

> **New term this module uses:**
> - **MCP (Model Context Protocol)** -- an open standard for connecting Claude Code to external tools (databases, APIs, filesystems). An **MCP server** is a small program that exposes tools Claude can call. You install one with `claude mcp add`. Think of MCP as the "USB port" that lets Claude plug into other systems.
>
> See the [glossary](../../../GLOSSARY.md) for related terms.

**Which folder?** The steps in this module assume that you started Claude in the course root (`cc-self-train`). Claude Code loads `.claude/skills/` and `.mcp.json` from that folder. Your program is in `workspace/nexus-gateway/`, so the commands and prompts name that path. If you started Claude inside the project folder, remove `workspace/nexus-gateway/` from the paths. When a step says "restart" or "new session", type `/exit` and run `claude` in the same folder.

### 6.1 What is MCP

MCP (Model Context Protocol) connects Claude Code to external tools, databases, and APIs. Skills teach Claude **what to do**; MCP gives Claude **access to things**.

<!-- guide-only -->
**Why this step:** Without MCP, Claude can only interact with your database through your application code. With an MCP server connected, Claude can directly query, inspect, and manage the database -- like giving it a database client. This is the difference between "Claude can read your code" and "Claude can read your data."
<!-- /guide-only -->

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

**Permission rules limit the attack surface.** Deny the tools that you do not need in the `permissions` block of your settings. For read-only work, deny every tool that can write, not only the tool with "delete" in its name. The `query` tool of the SQLite server in this module runs any SQL, so it can also delete: deny it too, for example `"deny": ["mcp__sqlite__query", "mcp__sqlite__create_record", "mcp__sqlite__update_records", "mcp__sqlite__delete_records"]`, or connect the server to a copy of the database. (Do not deny `query` for this module: the exercises use it.) `/mcp` shows the tools of each server. Don't hand an MCP server write access to the filesystem unless it genuinely needs that to work.

The principle: every MCP server is a new principal in your trust boundary. Treat it like a service account with narrow scopes, not like you gave it root. See also [docs/SAFETY-AND-TRUST.md](../../../docs/SAFETY-AND-TRUST.md) for the cross-feature threat model.

**Verify the package exists before installing.** MCP scopes and names change. Before running any `claude mcp add ... -- npx -y <package>` command in this module, verify:

```bash
npm view <package>
```

If that returns 404, the package doesn't exist — ask Claude for the current equivalent and verify again. The commands below use packages confirmed real at the time of writing (`@modelcontextprotocol/server-filesystem` is Anthropic-published; `mcp-sqlite` is community-maintained). Treat community packages with the same scrutiny you'd give any npm dependency. See SAFETY-AND-TRUST.md §2 on hallucinated packages.

**Keep the versions.** `npx -y` downloads and runs a package with your user rights and asks nothing. The version pin covers only that package, not its dependencies, and it does not mean that somebody reviewed the code. Skip the step if you are not sure. If Claude writes `.mcp.json`, make sure that it keeps the versions. The filesystem server needs Node.js 24 or later. Check with `node --version`.

### 6.2 Add the SQLite MCP Server

Connect an MCP server so Claude can directly inspect and manage the cache database.

Run each `claude mcp add` command in a terminal, in the course root (the folder where you start Claude), not inside Claude and not in another folder: a local server belongs to the project where you ran the command. The shell replaces `$PWD` with the absolute path of that folder. In Windows `cmd.exe`, use PowerShell instead, or type the full path in place of `$PWD`. Start a new Claude Code session after you add a server.

```
# macOS / Linux
claude mcp add --transport stdio sqlite -- npx -y mcp-sqlite@1.0.9 "$PWD/workspace/nexus-gateway/cache.db"

# Windows (requires cmd /c wrapper)
claude mcp add --transport stdio sqlite -- cmd /c npx -y mcp-sqlite@1.0.9 "$PWD/workspace/nexus-gateway/cache.db"
```

If a SQLite MCP server is not available, ask Claude: `Help me set up an MCP server for a SQLite database at workspace/nexus-gateway/cache.db for my platform.`

### 6.3 Add the Filesystem MCP Server

```
# macOS / Linux
claude mcp add --transport stdio filesystem -- npx -y @modelcontextprotocol/server-filesystem@2.4.3 "$PWD/workspace/nexus-gateway"

# Windows
claude mcp add --transport stdio filesystem -- cmd /c npx -y @modelcontextprotocol/server-filesystem@2.4.3 "$PWD/workspace/nexus-gateway"
```

**STOP -- What you just did:** You connected two MCP servers that give Claude new capabilities: direct SQLite database access and filesystem operations. The `claude mcp add` command registered them, and now Claude can use their tools alongside its built-in tools. Think of MCP servers as "plugins for Claude's toolbox" -- each one adds new abilities.

**Engineering value:**
- *Entry-level:* MCP servers are like USB ports for Claude -- they let you plug in new capabilities without changing Claude itself.
- *Mid-level:* In real engineering workflows, MCP connects Claude to your actual tools -- Jira for ticket tracking, Figma for designs, Sentry for error monitoring. Claude stops being a code-only tool and becomes a full engineering assistant.
- *Senior+:* MCP is a standardized integration protocol -- like LSP (Language Server Protocol) but for AI tool access. Building on open standards means your MCP configurations work across any AI tool that supports the protocol, not just Claude.

Ready to verify your MCP connections?

### 6.4 Verify MCP Connections

Inside Claude Code, run `/mcp` to see both servers with their status. Also verify with `claude mcp list`.

<!-- guide-only -->
**Why this step:** The `claude mcp add` command you just used stored the server config locally (just for you). A `.mcp.json` file at the project root makes the config shareable -- anyone who clones the repo gets the same MCP servers automatically. This is the difference between "works on my machine" and "works for the team."
<!-- /guide-only -->

### 6.5 Create .mcp.json for the Project

For team sharing, create a project-scoped `.mcp.json`. For this exercise, create it in the course root:

```json
{
  "mcpServers": {
    "sqlite": {
      "command": "npx",
      "args": ["-y", "mcp-sqlite@1.0.9", "${CLAUDE_PROJECT_DIR:-.}/workspace/nexus-gateway/cache.db"],
      "env": {}
    }
  }
}
```

Or use this command in the course root: `claude mcp add --scope project sqlite -- npx -y mcp-sqlite@1.0.9 '${CLAUDE_PROJECT_DIR:-.}/workspace/nexus-gateway/cache.db'`

`${CLAUDE_PROJECT_DIR:-.}` stands for the folder where you started Claude. It keeps your home path out of the file.

For this exercise, the file goes in the course root, because your session loads it from there. You do not need to commit it to your copy of the course. In a normal project, it goes in the root of that project, and you commit it so teammates get the same MCP setup.

Then remove the local copy, or it hides the project one. In a terminal in the course root, run:

```
claude mcp remove sqlite --scope local
```

Restart Claude Code, approve the server from `.mcp.json` when it asks, and check `/mcp`. The `filesystem` server stays local.

**`.mcp.json` is shipped with your repo.**

The `.mcp.json` file is a shared trust surface — everyone who clones the repo gets the same MCP servers configured. That's the whole point for team setup, but it's also the risk: a PR that adds a new MCP server to `.mcp.json` is a supply-chain event. The added server can point at any URL, any command. On first use Claude Code prompts for permission, but learners trained to approve prompts fast will approve it without reading. `claude -p` shows no prompt and connects these servers without asking. Read `.mcp.json` before you run it in a repo that you did not write.

Treat `.mcp.json` diffs in PRs with the same review bar as CI config changes or GitHub Actions workflow changes. Ask: what command or URL is being added, who controls it, what data does it see once connected.

### 6.6 Understand MCP Scopes

| Scope | Storage Location | Shared With | Use Case |
|-------|-----------------|-------------|----------|
| local | ~/.claude.json (per-project path) | Just you | Personal servers, experiments |
| project | .mcp.json in project root | Team (via git) | Shared project servers |
| user | ~/.claude.json (global) | Just you (all projects) | Personal utilities |

**Quick check before continuing:**
- [ ] `/mcp` shows both SQLite and filesystem servers with green status
- [ ] `.mcp.json` exists in the course root with the `sqlite` server, and the local copy of `sqlite` is removed
- [ ] You can explain the difference between local, project, and user scopes

**Engineering value:**
- *Entry-level:* Committing `.mcp.json` means anyone who clones your repo gets the same MCP servers -- no setup instructions to follow.
- *Mid-level:* Project-scoped MCP config is infrastructure-as-code for AI tooling. New team members clone, run `claude`, and everything just works.

### 6.7 Build the Caching Layer with MCP

Now use the SQLite MCP server to build the caching layer. Describe the caching behavior you want and let Claude design the schema and implementation. Tell Claude to use MCP to inspect the database as it builds.

```
I want to add response caching to the gateway in workspace/nexus-gateway using SQLite. Store the cache in workspace/nexus-gateway/cache.db. Cache GET request responses with a configurable TTL per route. If a cached response exists and hasn't expired, return it without hitting the upstream. I also want CLI commands for cache stats and cache clear. Use the SQLite MCP tools to inspect the database as you build this.
```

Claude will design the cache table schema, implement the caching logic, and add the CLI commands. It may ask you about cache key strategy, what happens on TTL expiry, and whether you want cache size limits. Answer based on your preferences.

After building, ask Claude to query the live database:

```
Use the SQLite MCP server to show me what's in the cache. How many hits and misses have there been?
```

**STOP -- What you just did:** You built a real caching layer and then used MCP to inspect it from inside Claude Code. This is a major shift: instead of writing one-off SQL queries or print statements to debug your cache, you asked Claude to query the live database directly. MCP turns Claude from a code assistant into a system operator that can see your running application's state.

Want to see how skills and MCP work together?

### 6.8 Create a Skill That Uses MCP

<!-- guide-only -->
**Why this step:** This step combines two features you have already learned -- skills (Module 4) and MCP (this module). The skill provides the *workflow* ("check stats, find expired entries, format a table"), while MCP provides the *capability* ("query SQLite"). This skills+MCP pattern is how you build sophisticated developer tools inside Claude Code.
<!-- /guide-only -->

Ask Claude to create a skill that orchestrates MCP tools for cache inspection. Describe the kind of report you want -- totals, hit rates, top keys, expired entries.

```
Create a cache-inspect skill that uses the SQLite MCP tools to query workspace/nexus-gateway/cache.db and generate a report. I want to see total entries, size, oldest and newest entries, hit/miss ratio, top 5 most-accessed keys, and any expired entries that haven't been cleaned up. If I pass a path argument, filter to matching entries. This one can be auto-invoked by Claude.
```

This demonstrates the skills+MCP pattern: the skill provides the workflow logic ("what to do"), while MCP provides the tool access ("ability to query SQLite").

### 6.9 Connect a Tool You Actually Use

The MCP servers you added above are local utilities -- SQLite and filesystem. But MCP also connects to cloud tools you already use.

**What tools do you use day-to-day?** Think about your monitoring (Sentry, Honeycomb), infrastructure (Cloudflare), project management (Jira, Linear), and code hosting (GitHub). Many of these have MCP servers you can connect to Claude Code. Pick one from the table below, or browse `context/mcp.txt` for the full list:

| Tool | What it gives you | Command |
|------|------------------|---------|
| Sentry | Query real errors hitting your gateway | `claude mcp add --transport http sentry https://mcp.sentry.dev/mcp` |
| Honeycomb | Query observability data and SLOs | `claude mcp add --transport http honeycomb https://mcp.honeycomb.io/mcp` |
| GitHub | Manage issues for the gateway project | `claude mcp add --transport http github https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer YOUR_GITHUB_PAT"` |
| Cloudflare | Inspect deployed app state | `claude mcp add --transport http cloudflare https://bindings.mcp.cloudflare.com/mcp` |
| Jira / Confluence | Track issues, search docs from inside Claude | `claude mcp add --transport http atlassian https://mcp.atlassian.com/v1/mcp` |

Notice the `--transport http` flag -- that is how you connect to remote cloud servers (as opposed to `--transport stdio` for local servers like SQLite).

The GitHub server needs a personal access token. First create a fine-grained token in your [GitHub token settings](https://github.com/settings/personal-access-tokens), then put it in place of `YOUR_GITHUB_PAT` when you run the command in your terminal. Do not paste the token into the chat or into `.mcp.json`. The command stores it in `~/.claude.json`, so do not share that file.

If you want the server available across all your projects, add `--scope user`:

```
claude mcp add --transport http sentry --scope user https://mcp.sentry.dev/mcp
```

After adding, start a new session and run `/mcp` to verify the connection. Sign in there if the server asks for it. GitHub uses the token, so it needs no sign-in. Then try it out:

```
Using the Sentry MCP server, what are the most common errors in the last 24 hours?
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
    "sqlite": {
      "command": "npx",
      "args": ["-y", "mcp-sqlite@1.0.9", "${CLAUDE_PROJECT_DIR:-.}/workspace/nexus-gateway/cache.db"],
      "alwaysLoad": true
    }
  }
}
```

Use it for small, critical servers the gateway hits constantly (the SQLite cache store, an upstream-health probe) where the lazy-load round-trip is wasted overhead. Avoid it for servers with dozens of tools -- the tool descriptions count against your context window even when unused.

> **STOP** -- Add `"alwaysLoad": true` to the `sqlite` entry in `.mcp.json` and restart Claude Code. Check `/mcp`: the server must be connected. Then run `/context all`: it must not label the tools of this server `(deferred)` or `(loaded on-demand)`.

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

> **STOP** -- In the `sqlite` entry of your `.mcp.json`, change `cache.db` to `cache-test.db`. Use `/mcp` -> `sqlite` -> Reconnect, then ask Claude to list the tables: the test database has none. Change the name back, reconnect again, and delete `cache-test.db`. If the change does not show, restart Claude Code.

### Checkpoint

Your gateway now has persistent storage and Claude can query it directly. MCP servers bridge the gap between Claude and the external tools your project depends on.

- [ ] SQLite MCP server is connected (`/mcp` shows it)
- [ ] Filesystem MCP server is connected
- [ ] `.mcp.json` exists in the course root with the `sqlite` server, and the local copy of `sqlite` is removed
- [ ] You can explain the three MCP scopes (local, project, user)
- [ ] The caching layer works: GET requests are cached in SQLite
- [ ] `nexus cache stats` and `nexus cache clear` work
- [ ] The `/cache-inspect` skill queries the SQLite MCP server
- [ ] Claude can directly query cache.db through MCP tools
- [ ] Changes committed to git
- [ ] Understand MCP elicitation and channels
- [ ] (Optional) You connected an MCP server for a tool you actually use
- [ ] Set `"alwaysLoad": true` on at least one server in `.mcp.json`
- [ ] Ran `/mcp` and confirmed each connected server shows a tool count (no silent 0-tool servers)
- [ ] Reconnected an MCP server via `/mcp` after editing `.mcp.json` (no restart), and know stdio servers now receive `CLAUDE_PROJECT_DIR`
