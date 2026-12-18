# wind factory

Turn a GitHub issue or pull request into a verified pull request from the CLI, with owner-confirmed plan approval, result acceptance, and local Git sign-off.

Ask your agent to help you find an issue:

```bash
wind run "List open GitHub issues in this repo, find a well-scoped candidate for Wind Factory, and preview it with wind factory build --dry-run"
```

---

## Start a build

Point `wind factory build` at `owner/repo#number` or a full GitHub issue or pull request URL. Use `--dry-run` first if you want to verify repository readiness and target branches without starting execution:

```bash
# Preview readiness and resolved branches without starting a build
wind factory build acme/app#128 --dry-run

# Start a build with explicit target branches and guidance
wind factory build acme/app#128 \
  --base main \
  --branch feat/webhook-backoff \
  --instructions "Preserve the existing retry header format and cover HTTP 429 Retry-After"

# Continue work on an existing same-repository pull request
wind factory build https://github.com/acme/app/pull/456 \
  --instructions "Address the review feedback on token expiry"
```

`wind factory build` persists an idempotent request ID automatically so retrying after a dropped connection does not start a duplicate build. Pass `--request-id <id>` only when you intentionally want a separate build for the same issue or pull request.

### Write a brief

Clear issue descriptions produce first-pass candidates without revision round-trips. State what is settled and which checks must pass:

```markdown
Brief: Add per-endpoint exponential backoff for outbound webhook deliveries.

Decisions already made:
- Reuse the existing delivery attempts table rather than adding a new queue.
- Cap backoff at 15 minutes with full jitter.

Acceptance:
- HTTP 429 responses honor Retry-After when present.
- Existing 2xx delivery paths incur no extra database writes.

Checks: bun run typecheck, bun test
```

---

## Monitor and steer builds

Filter active or waiting builds across your organization, inspect an individual build, retarget an unstarted build to a new base branch, or pause and resume work:

```bash
# List recent builds filtered by state or repository
wind factory build list --repo acme/app --state waiting_for_approval

# Inspect progress, retarget branches, resume, or abort
wind factory build status build_01J...
wind factory build retarget build_01J... --base release/v1.4
wind factory build resume build_01J...
wind factory build abort build_01J...
```

---

## Review, approve, and revise plans

Factory pauses at two human gates: **plan approval** (before modifying code) and **result acceptance** (when a candidate finishes verification). Unattended `--yes` flags are refused on owner lifecycle transitions.

- **In a terminal**, `approve`, `revise`, `accept`, `close`, and `restart` show the plan or candidate reference and prompt you directly.
- **From an agent or script**, use two-step confirm-by-reference: run `--propose` first to surface the confirmation prompt to the owner, then pass the owner's response via `--confirm --input "<owner confirmation>"`.

```bash
# Inspect one or more prepared plans (up to 20 build or session IDs)
wind factory review build_01J...

# Ask for changes to the plan before execution begins
wind factory revise build_01J... \
  --message "Reuse src/lib/backoff.ts instead of introducing a new timer module"

# Approve one or more prepared plans interactively
wind factory approve build_01J... build_01K...

# Two-step owner confirmation when driven by a coding agent
wind factory approve build_01J... --propose
wind factory approve build_01J... --confirm --input "<owner confirmation>"
```

---

## Accept results and sign off locally

Inspect the finished candidate and accept, restart, or close it:

```bash
wind factory review build_01J...
wind factory accept build_01J...
# Or: wind factory restart build_01J... | wind factory close build_01J...
```

When a repository requires local DCO `Signed-off-by:`, GPG/SSH commit signing, or opening a pull request from your own fork or Git identity, run `wind factory signoff` from a local checkout:

```bash
# Preview SHA-256 verification and target branches without committing or pushing
wind factory signoff session-abc123 \
  --candidate-sha256 <sha256> \
  --dry-run

# Verify the candidate patch SHA-256, confirm interactively, commit under your Git identity, and open or attach the PR
wind factory signoff session-abc123 \
  --candidate-sha256 <sha256> \
  --branch feat/webhook-backoff \
  --base main
```

Pass `--draft` to open a draft PR, `--pr <number|url>` to update an existing PR, `--head-repo <owner/repo>` and `--remote <name>` for fork workflows, `--no-dco` to omit the DCO trailer, or `--ai-disclosure` to include a `Co-authored-by` disclosure trailer.

---

## Structured output (`--json`)

Every Factory command accepts `--json` and writes a single JSON document to `stdout` so agents, scripts, and dashboards can poll and route work cleanly:

```bash
wind factory build list --state awaiting_result_acceptance --json \
  | jq -r '.builds[]? | [.id // .build_id, .repo, .state] | @tsv'
```

---

## Controls

| Command | Effect | Purpose |
|---------|--------|---------|
| `wind factory build <repo#n\|url>` | `write` (`--dry-run`: `read`) | Start (or preview with `--dry-run`) a Factory build from a GitHub issue or PR |
| `wind factory build list` | `read` | List Factory builds filtered by `--state`, `--repo`, and `--limit` |
| `wind factory build status <build-id>` | `read` | Inspect current state, session ID, and candidate metadata for a build |
| `wind factory build resume\|abort <build-id>` | `write` | Resume a paused build or abort an active build |
| `wind factory build retarget <build-id> --base <branch>` | `write` | Change the base (and optional `--branch`) of an unstarted build |
| `wind factory review <id>…` | `write` | Inspect plans or completed candidates across 1 to 20 build or session IDs |
| `wind factory approve <id>…` | `write` | Approve prepared plans (`--propose` / `--confirm --input` from agents) |
| `wind factory revise <id> --message <text>` | `write` | Request plan revisions before execution |
| `wind factory accept\|restart\|close <id>…` | `write` | Accept, restart, or close completed build candidates |
| `wind factory signoff <session-id> --candidate-sha256 <sha>` | `write` (`--dry-run`: `read`) | Verify a candidate's SHA-256 locally, commit with your Git identity, and open/update a PR |

---

## Reference

- **[Command reference: `wind factory`](commands.md#wind-factory)**: full flag grammar and exit codes
- **[Wind Run](run.md)**: headless local and worktree coding agent (`wind run --brief-id`)
- **[Wind Farm](farm.md)**: provider-neutral local and cloud execution sandboxes
- **[Command reference: `wind usage`](commands.md#wind-usage)**: credit balance, active holds, and settled Factory receipts
