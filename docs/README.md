# wind — Wind Stream CLI

`wind` powers autonomous agentic execution with `wind factory` and `wind run` — Wind's headless coding agent across OpenAI, Anthropic, and Gemini — and connects interactive sessions in Claude Code, Codex, and Antigravity CLI to Wind Stream. Explore runnable multi-model workflows in the [Multi-Model Agent Cookbook](https://windstream.dev/cookbook).

## The loop

```
wind up <release> my-feature
  → worktree at ../worktrees/<repo>-<release>-my-feature, branched off release/<release>
  → Claude, Codex, or Antigravity CLI connects the worktree to a Wind Stream session
  → …do the work…
  → traces return to Wind Stream automatically
```

## Documentation

| Guide | What's in it |
|-------|--------------|
| [Connect your coding agent](agents.md) | Sign up, sign in, and configure Claude Code, Codex, or Antigravity CLI |
| [Install (macOS / Linux)](install.md) | Binary install, wind setup, verification |
| [Install (Windows)](install-windows.md) | PowerShell-first install, Windows gotchas |
| [Getting started](getting-started.md) | Headless runs and the interactive session lifecycle: up → work → down |
| [wind run](run.md) | Headless coding agent with access to state-of-the-art models |
| [wind factory](factory.md) | The software factory: a Wind Stream brief becomes a gated, evidenced pull request handed to a reviewer |
| [Command reference](commands.md) | Every verb: synopsis, flags, behavior |
| [wind proxy](proxy.md) | Shadow one service behind another, score the parity window |
| [What a trace contains](trace.md) | Everything the SessionEnd trace ships, listed up front |
| [Troubleshooting](troubleshooting.md) | Symptom-first fixes |

Issues and support: success@windstream.ai
