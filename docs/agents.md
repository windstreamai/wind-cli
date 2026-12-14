# Connect your coding agent to Wind Stream

Use this guide in Claude Code, Codex, or Antigravity CLI (`agy`), in the person's current repository.
Connect using their Wind Stream identity and approved organization. Stop after
connection verification; creating a Brief or starting a build is a separate task.
Keep passwords, tokens, and credential files out of the conversation.

## 1. Check the existing setup

Identify the current coding agent and check for `wind`. Inspect the agent's Wind
MCP connection and any prepared-worktree binding without exposing credentials.
If the existing connection already works for the intended organization, keep it
and proceed to the native-agent check in step 5. Do not overwrite a custom MCP
entry, change another agent, or rebind existing work automatically.

## 2. Install Wind if needed

On macOS or Linux with Homebrew:

```sh
brew install windstreamai/tap/wind
```

Use `brew upgrade windstreamai/tap/wind` for an existing Homebrew installation.
For other installations, use the official instructions and release checksums:
https://github.com/windstreamai/wind-cli#install

Do not substitute token pasting or an unverified source build.

## 3. Sign up and sign in

New users should sign up in the browser at https://app.windstream.ai/signup and
complete account/organization setup there first.

Once the account and organization exist, sign in from the terminal:

```sh
wind auth login
```

`wind auth login` opens the browser approval page (or prints the URL and short
code if a browser cannot open). Approve access for the target organization. If
multiple organizations are approved, select the active one:

```sh
wind auth use --organization ORGANIZATION_ID
```

Credentials stay in OS-protected storage. A `WIND_TOKEN` override or conflicting
worktree pin blocks automatic OAuth selection; unset `WIND_TOKEN` explicitly for
OAuth setup and never print secret values.

## 4. Configure this coding agent

Select the coding agent and run setup:

```sh
wind agent claude
# For Codex: wind agent codex
# For Antigravity CLI: wind agent agy
wind setup
```

To target a specific stored connection without changing the default, pass paired
`--connection CONNECTION_ID --organization ORGANIZATION_ID` flags to `wind setup`.
Setup configures the selected agent integration. OAuth credentials stay in
Wind's protected store and worktree bindings remain unchanged.

Use `wind setup --json` for noninteractive setup. Check `mcp.status` and
`hooks_installed` separately. Preserve conflicting registrations. For a Codex
connection conflict with `mcp.repair` set to `available`, confirm the intended
profile in `mcp.config_home`. With approval, run `wind setup --repair-connection --json`
in the same directory and profile with the same connection and organization flags.
This verifies live access and keeps tool approvals. Removing and re-adding the
server discards them. Have the person review Wind hooks in Codex with `/hooks`. In
Antigravity CLI, if setup reports a conflicting global `windstream` MCP entry in
`~/.gemini/config/mcp_config.json`, have the person run `agy mcp remove windstream`
so the plugin's OAuth bridge is used cleanly.

## 5. Verify the connection

Check local auth readiness with `wind auth status`, then use the coding agent's
native Wind Stream MCP connection to discover Wind tools and make a fresh
read-only request for the expected organization. Do not create or upload work
merely to test access.

If the coding agent must reopen to load MCP changes, report configuration
complete with verification pending and give the exact continuation step.

Report the connected agent, approved organization, and successful check. If
blocked, state what remains and the next action. Let the person choose their
first task after the connection works.
