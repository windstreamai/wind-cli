# wind — the Wind Stream CLI

Binary distribution of **wind**, the Wind Stream CLI. `wind` connects Wind
Stream workflows to your AI coding tools like Claude Code, Codex, and Antigravity CLI (`agy`).
`wind` connects work to your GitHub integration and makes sure workstreams stay together.
It sets up the session, and returns traces and surfaces your retrospective to Wind Stream.

This repository is for the released binaries
([Releases](../../releases)) only and is written by Wind Stream's publish pipeline.

## Get started

1. Sign up or sign in at [app.windstream.ai/signup](https://app.windstream.ai/signup).
2. Install `wind` below, then choose your agent, sign in, and configure the integration:

```bash
wind agent claude   # or: wind agent codex | wind agent agy
wind auth login
wind setup
```

See the [coding agent setup guide](docs/agents.md) for agent-specific notes and verification.

Try [`wind run`](docs/commands.md#wind-run) with the [afc companion](https://github.com/windstreamai/afc). `wind run demo` runs an offline task without a model key. [Farm, Trail, Tri and managed execution](docs/commands.md#experimental-commands) require `WIND_EXPERIMENTAL=1`.

## Install

**macOS / Linux (Homebrew)** — available once the distribution repos are public:

```bash
brew install windstreamai/tap/wind
```

**Windows** — download `wind-windows-x64.exe` and `SHA256SUMS` from
[Releases](https://github.com/windstreamai/wind-cli/releases), then follow the
[Windows install guide](docs/install-windows.md) to verify and install it.
The winget listing is pending; public downloads do not require a GitHub login.

While the distribution repos are private, use the authenticated `gh` instructions
on the current release.

After any install: `wind setup` deploys the Wind Stream integration (hooks,
MCP, `windstream-*` commands).

## Docs

See [docs/](docs/README.md) for installation, getting started and the command reference. and troubleshooting.

## License

Proprietary — see [EULA.md](EULA.md), governed by the
[Wind Stream Terms of Use](https://windstream.ai/legal/tos).

Third-party notices: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
