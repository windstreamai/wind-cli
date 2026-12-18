# Coding Agent Sessions

Connect Claude Code, Codex, or Antigravity CLI (`agy`) to Wind Stream, bracket branch worktrees with `wind up` and `wind down`, and return session traces automatically.

---

## 1. Configure your coding agent

After [installing `wind`](install.md) and signing in (`wind auth login`), select your default coding agent and run `wind setup`:

```bash
wind agent claude   # or: wind agent codex | wind agent agy
wind setup
```

`wind setup` touches only the selected agent's configuration and keeps OAuth credentials in OS-protected storage (never written in plaintext into agent config files):

| Agent | What `wind setup` configures | Verify |
|-------|------------------------------|--------|
| **Claude Code** (`claude`) | Local OAuth MCP bridge, `SessionStart`/`SessionEnd` hooks, `windstream-*` slash commands *(restart Claude Code after setup)* | `claude mcp list` · `/windstream-connect` |
| **Codex** (`codex`) | Native `windstream` MCP entry, lifecycle hooks *(open `/hooks` once in Codex to trust them)*, `$windstream-connect` skill | `codex mcp list` · `$windstream-connect` |
| **Antigravity CLI** (`agy`) | Native plugin under `~/.gemini/config/plugins/windstream/` (OAuth MCP bridge, `SessionStart`/`Stop` hooks, `/windstream` skill) | `agy plugin validate ~/.gemini/config/plugins/windstream --strict` |

- Run `wind status` anytime to inspect readiness across installed tools, or `wind auth use --organization <id>` to switch organizations.
- Where lifecycle hooks and trace uploads use an API token, generate one under **Settings → API Tokens** in Wind Stream and store it with `wind auth login --token`.
- If multiple `wind` binaries exist on disk, pin the active binary during setup with `/path/to/wind setup --binary /path/to/wind` (see [commands.md#wind-setup](commands.md#wind-setup) for `--json` and Codex `--repair-connection`).

---

## 2. Start a session (`wind up`)

`wind up` creates a clean Git worktree, writes `.session-state.json`, and launches your configured coding agent connected to Wind Stream:

```bash
# Release-train worktree (../worktrees/<repo>-<release>-<slug>)
wind up <release> <slug>
wind up current <slug>                 # use the active release branch

# Standalone feature branch off the default branch
wind up feature <slug>
wind up continue <slug>                # reopen an existing feature/<slug> branch

# Pull request review seat
wind up review --gh <pr-url|number>
```

- Pass `--ws <session-ref>` to attach an existing Wind Stream session, `--gh <issue>` to record a GitHub issue anchor, or `--agent claude|codex|agy` to override the launcher for one run.
- Working in an existing checkout without `wind up`? Bind it directly with `wind connect <ws-session-ref>`.
- Open the bound Wind Stream session in your browser from anywhere in the worktree with `wind open` (`wind open --print` on SSH/headless hosts).

---

## 3. Traces and wrap-up (`wind down`)

Lifecycle hooks return the compressed session transcript and provenance metadata (harness, per-model token counts, tool calls, and recent commit subjects) to the bound Wind Stream session automatically: on `SessionEnd` for Claude Code and Codex, and per turn via Wind's local sync server for Antigravity CLI. Offline traces spool under `~/.windstream/` and retry automatically (`wind sync` flushes pending entries immediately; see [trace.md](trace.md) for the full payload schema).

At the end of a task, record a concise retrospective back to the Wind Stream session:

```bash
wind down
```

- In a terminal, `wind down` drafts a summary from verified session facts and prompts before recording (`--interview` opens the free-form interview; on Windows, use **Windows Terminal** for the full-screen TUI).
- From an agent or script: run `wind down` with no flags to print the self-review brief without recording, then pass user-approved text via `wind down --message-file <path>` (or `--yes` in unattended scripts).
