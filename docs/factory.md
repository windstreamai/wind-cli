# wind factory

Wind Factory runs on Wind Stream's shared operation contract using your signed-in OAuth connection (`wind auth login`) and selected organization:

## Command Reference

```bash
wind factory build <owner/repo#number|url> [--base BRANCH] [--branch BRANCH] [--instructions TEXT] [--dry-run | --request-id ID] [--json]
wind factory build list [--state STATE] [--repo OWNER/REPO] [--limit N] [--json]
wind factory build status|resume|abort <build-id> [--json]
wind factory build retarget <build-id> --base BRANCH [--branch BRANCH] [--handoff ID] [--request-id ID] [--json]
wind factory review <id>… [--json]
wind factory approve <id>… [--propose | --confirm --input TEXT] [--fallback ID… | --no-fallbacks] [--json]
wind factory revise <id> --message TEXT [--propose | --confirm --input TEXT] [--json]
wind factory accept|close|restart <id>… [--propose | --confirm --input TEXT] [--json]
wind factory signoff <session-id> --candidate-sha256 <sha256> [--branch BRANCH] [--base BRANCH] [--remote NAME] [--head-repo OWNER/REPO] [--pr NUMBER|URL] [--draft] [--no-dco] [--ai-disclosure] [--no-supersede] [--dry-run | --request-id ID] [--json]
```

## Subcommands

- `wind factory build <owner/repo#number|url> [--base BRANCH] [--branch BRANCH] [--instructions TEXT] [--dry-run | --request-id ID] [--json]` — preview (`--dry-run`) or start a durable build from a GitHub issue or pull request reference.
- `wind factory build list [--state STATE] [--repo OWNER/REPO] [--limit N] [--json]` — list recent Factory builds across your organization.
- `wind factory build status|resume|abort <build-id> [--json]` — inspect, resume, or abort a build record.
- `wind factory build retarget <build-id> --base BRANCH [--branch BRANCH] [--handoff ID] [--request-id ID] [--json]` — retarget an unstarted build onto a different base or work branch.
- `wind factory review <id>… [--json]` — inspect prepared plans across 1–20 build or session IDs.
- `wind factory approve|revise|accept|close|restart <id>…` — run human-confirmed owner lifecycle transitions across 1–20 build or session IDs (`--propose` first, then `--confirm --input "<owner confirmation>"`, interactive terminal confirmation, or native capture host; `--yes` is refused).
- `wind factory signoff <session-id> --candidate-sha256 <sha256>` — verify a completed candidate's SHA-256 locally, review and confirm interactively, commit under your git identity (DCO/GPG) with provenance trailers (`WS:`, `Factory-Run:`, `Factory-Attempt:`, `Candidate-SHA256:`), open or attach (`--pr`) a PR, and record human sign-off (`run.signoff`, `mode: "local_cli"`).
