# wind — the Wind Stream CLI

Binary distribution of **wind**, the Wind Stream CLI. `wind` drives autonomous agentic execution through `wind factory` and `wind run` — Wind's headless coding agent across OpenAI, Anthropic, and Gemini — and connects interactive sessions in Claude Code, Codex, and Antigravity CLI to Wind Stream.

This repository is for the released binaries
([Releases](../../releases)) only and is written by Wind Stream's publish pipeline.

## Get started

1. Sign up or sign in at [app.windstream.ai/signup](https://app.windstream.ai/signup).
2. Install `wind` below and sign in to Wind Stream:

```bash
wind auth login
wind usage
```

To connect an interactive coding agent for `wind up` sessions, select your agent and run `wind setup`:

```bash
wind agent claude   # or: wind agent codex | wind agent agy
wind setup
```

See the [coding agent setup guide](docs/agents.md) for agent-specific notes and verification.

[`wind run`](docs/commands.md#wind-run) is Wind's headless coding agent: execute autonomous tasks, cross-provider reviews, parallel multi-model panels, and chained workflows across OpenAI, Anthropic, and Gemini from one Wind Stream sign-in; explore recipes in the [Multi-Model Cookbook](https://windstream.dev/cookbook). [Experimental commands](docs/commands.md#experimental-commands) `farm`, `trail`, `tri`, and `wind run --farm` require `WIND_EXPERIMENTAL=1`.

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

After any install: `wind auth login` signs in to Wind Stream, and `wind setup` configures your selected interactive coding agent.

## Docs

See [docs/](docs/README.md) for installation, getting started, the command reference, and troubleshooting.

## License

Proprietary — see [EULA.md](EULA.md), governed by the
[Wind Stream Terms of Use](https://windstream.ai/legal/tos).

Third-party notices: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
