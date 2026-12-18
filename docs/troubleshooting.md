# Troubleshooting wind

Symptom-first: find what you're seeing, read why, apply the fix. If nothing here matches, skip to [Still stuck?](#still-stuck).

## `windstream` missing from `claude mcp list`

Installing the binary doesn't connect it to Wind Stream. `wind setup` does, and Claude Code only picks up a newly-registered MCP after a restart. If `claude mcp list` doesn't show `windstream`, either `wind setup` hasn't run from this binary yet, or it has and Claude Code hasn't been restarted since.

Fix: run `wind setup`, then restart Claude Code. See [Coding Agent Sessions](sessions.md#1-configure-your-coding-agent) for what it configures, and re-check with `claude mcp list`.

## `/windstream-connect` not in the `/` list

Same root causes as above, applied to the slash commands: `wind setup` deploys `windstream-*` commands to Claude Code, and a session that was already open won't see them until it restarts.

Fix: run `wind setup` (idempotent, safe to re-run any time), then restart Claude Code and type `/` again. See [wind setup](commands.md#wind-setup) for what it deploys.

## `windstream` or `$windstream-connect` missing in Codex

Codex setup is selected through the persisted agent preference. If setup ran while Claude was the default, it correctly configured Claude instead and left Codex alone.

Fix: run `wind agent codex`, then `wind setup`. Confirm `codex mcp list` shows an enabled `windstream` entry backed by `WINDSTREAM_TOKEN`, and invoke `$windstream-connect` in a fresh Codex session. Setup never writes the token into Codex configuration; `wind up` supplies it to the Codex child process.

## Codex exits with “did not report a trace spool”

Codex requires explicit trust for installed lifecycle hooks. Without it, the coding session still runs and connects, but SessionEnd does not produce the trace-ready notification the parent `wind` CLI is waiting for.

Fix: open `/hooks` in Codex, review and trust the Wind SessionStart/SessionEnd handlers, then resume or start the worktree again. If the hooks are trusted but the note persists, inspect `wind trace`; any successfully written trace remains safe under `~/.windstream/spools/traces/` for a later SessionStart retry.

## `windstream` plugin conflict or missing `/windstream` in Antigravity CLI (`agy`)

Antigravity CLI setup installs a self-contained plugin under `~/.gemini/config/plugins/windstream/` with an OAuth-only `wind mcp bridge` (`timeoutSeconds: 360`), `SessionStart`/`Stop` hooks, and `/windstream` + `/windstream-connect` skills. It never modifies your global `~/.gemini/config/mcp_config.json`, and it requires an OAuth login (`wind auth login`).

Fix:
- Run `wind auth login`, then `wind agent agy`, then `wind setup` from the installed `wind` binary.
- Validate the generated plugin with `agy plugin validate ~/.gemini/config/plugins/windstream --strict`.
- If `wind setup` warns about a conflicting global `windstream` MCP entry in `~/.gemini/config/mcp_config.json`, run `agy mcp remove windstream` so the plugin's OAuth bridge does not collide with a global server.

## `wind -v` shows an unexpected version

If `wind -v` (or `wind --version`) doesn't print the version you just installed, another `wind` earlier on your `PATH` is shadowing the one you meant to run, which is the most common trap right after an update.

Fix: find every `wind` on `PATH` (`which wind` on macOS / Linux, or `where wind` on Windows) and remove or reorder so the one you just installed wins. On macOS, always install with `install -m 755` onto a fresh inode rather than overwriting the binary in place; a running binary replaced in place is killed by macOS. On Windows, a running `wind.exe` can't be overwritten in place: rename it, move the new build in, then delete the old one; see [Install Wind CLI → Windows (PowerShell)](install.md#windows-powershell).

## `wind run` requires a newer runtime (`afc` v0.6.2+)

`wind run` checks that the installed `afc` runtime meets the minimum version required for the run (`v0.6.2+` for `xhigh` reasoning effort, `v0.6.1+` for connected Wind Stream runs and LM Studio, and `v0.6.0+` for unmanaged `--worktree`), stopping cleanly before starting the task or allocating a lease if an older binary is found.

Upgrade `wind` via `brew upgrade wind` or the native `install.sh` installer to get the bundled `afc` `v0.6.2` and `hourglass` `v0.6.0` runtimes automatically. Package-bundled companions take precedence over older copies in `~/.local/bin` or `PATH`. If `WIND_AFC_BIN` points to an older override, unset `WIND_AFC_BIN` or point it to an updated binary; see the [runtime setup instructions](commands.md#wind-run).

## `wind farm` finds an older Hourglass

Check `wind farm --version`. Homebrew and the native installer include `hourglass` `v0.6.0`. If `WIND_HOURGLASS_BIN` points to an older binary, unset it or point it to the matching version. For manual installs, download the Hourglass asset from the same Wind release and follow [Install Wind CLI](install.md).

Use `wind farm providers --local` to check standalone providers. For [Modal Windows commands](commands.md#modal-windows-commands), enable the local bridge and provider or verify that `wind farm providers` lists `modal_windows` as available.

## An interrupted or failed `wind run --worktree`

Start at the Git repository root (or select it with `-C <root>`). On macOS and Linux, give `wind run` a moment to finish after Ctrl-C so the isolated worktree claim is released and any connected run lease settles cleanly as aborted.

If you saved the run with `--output-dir`, check `wind run inspect <run.json> --quiet` before retrying. If the snapshot shows `worktree.application` as `applied` with a `worktree.cleanup_error`, your checkout already has the patch, so clean up the temporary worktree rather than re-running the task.

## Terminal garbled or not restored after `wind down`

`wind down` uses a full-screen, raw-mode terminal UI. It renders and restores cleanly on ConPTY (Windows Terminal, modern PowerShell, any macOS/Linux terminal) but not reliably on a legacy console host (`conhost` on older Windows setups), where the screen can come back garbled or the prompt can stay in raw mode after you leave.

Fix: run wind from Windows Terminal instead of legacy `conhost`. Any of `/exit`, `Ctrl-C`, or `Ctrl-D` should leave the TUI and restore your terminal cleanly (if one leaves it stuck, try another). See [Coding Agent Sessions](sessions.md#3-traces-and-wrap-up-wind-down).

## Token problems (401s, "not authenticated")

Everything that talks to Wind Stream (the CLI, the MCP, and the session-end hook) uses the token `wind auth` manages. A 401, or a command reporting you're not authenticated, means that token is missing, expired, or was revoked.

Fix: run `wind auth status` to see whether a token is stored and whether Wind Stream still considers it live. If not, generate a fresh one in Wind Stream under **Settings → API Tokens** and run `wind auth login --token` (plain `wind auth login` is the browser sign-in, which the hooks and uploads do not use yet), which also refreshes the selected MCP registration. Claude's stored header is replaced; Codex's environment-backed entry is reconciled without storing the token there. See [wind auth](commands.md#wind-auth).

## Wrong or unreachable environment

Every request the CLI and the MCP send (trace uploads, `wind down`, and MCP calls) goes to the host `WIND_HOST` resolves to (default `https://app.windstream.ai`). If it's set to the wrong host, or set for the CLI and not picked up by the MCP, things fail or land somewhere you don't expect.

Fix: set `WIND_HOST` to your Wind Stream host, then re-run `wind setup` so the MCP registration is refreshed to match; CLI and MCP need to agree on the same host. See [Install → Notes](install.md#notes) (non-default environments).

## Still stuck?

- `wind setup`, `wind status`, `wind auth status`, and `wind trace`: the primary cross-agent diagnostics for Claude Code, Codex, and Antigravity CLI (plus `agy plugin validate ~/.gemini/config/plugins/windstream --strict` for Antigravity CLI, or `codex mcp list` and `/hooks` for Codex).
- `wind doctor`: legacy Claude-oriented diagnostics bundle (deprecation candidate; not extended for Antigravity CLI). Secrets are redacted in the bundle. See [wind doctor](commands.md#wind-doctor).
- `wind hook --selftest`: checks the session-hook path end to end (git, manifest, token, API reachability) and prints `[ok]`/`[FAIL]` per check. See [Plumbing](commands.md#plumbing).
- Still no luck: **success@windstream.ai**.
