# wind run

Headless coding agent with access to state-of-the-art models, built to be driven by other agents, scripts, CI, [Wind Factory](factory.md), or you.

Ask your agent to run a multi-agent workflow:

```bash
wind run "Fan out parallel GPT, Claude, and Gemini read-only audits across this repo to summarize the one thing that stands out, elect one agent to fix it in a worktree, and run a full review panel"
```

---

## Single-model runs

### Research a codebase and produce a Factory brief

Have a wide-context model inspect existing call paths, invariants, and `.github/workflows/` check names to draft a grounded [Factory brief](factory.md#write-a-brief) (`Repo`, `Brief`, `Decisions already made`, `Acceptance`, `Checks`). `--allow-path "brief.md"` lets the agent write the brief while guaranteeing zero edits to source files:

```bash
wind run -m gemini-4-neon-high \
  --allow-path "brief.md" --max-steps 25 --max-budget 5.00 --output-dir ../runs -y \
  "Research how --byok, provider key scrubbing, and help flags work across src/commands/run.ts and src/commands/help.ts, then write a grounded Factory brief to brief.md (Repo, Brief, Decisions already made, Acceptance, Checks) for provider-scoped --byok=<providers> and WIND_BYOK_PROVIDERS."
```

### Execute a Factory brief

Run a structured [Factory brief](factory.md#write-a-brief) (`Brief`, `Decisions already made`, `Acceptance`, `Checks`) headlessly across up to `100` turns. `--brief-id` attributes metered spend and the signed `run_receipt` to the brief in Wind Stream, `--worktree` keeps your branch clean until acceptance checks pass, and `--output-dir` (outside the working tree) saves the full step snapshot for `wind run inspect`:

```bash
wind run -m gpt-6.3-astra \
  --brief-id "wind-457" \
  --worktree --max-steps 50 --max-budget 10.00 --output-dir ../runs -y \
  "Execute this Factory brief end-to-end. Do not reopen settled decisions. Verify every named check command passes before finishing:

$(cat brief.md)"
```

### PR compression with locked tests

Collapse an oversized feature branch down to its minimal idiomatic diff against `origin/main`. Combining `--worktree` with `--allow-path "src/**"` ensures the model must satisfy the existing `tests/**` suite as written rather than deleting or loosening assertions:

```bash
wind run -m claude-fable-5-2-high \
  --worktree --allow-path "src/**" --max-steps 40 --max-budget 8.00 -y \
  "Collapse git diff origin/main...HEAD to the smallest idiomatic implementation. Reuse existing repo helpers, run the full test suite, and report before/after git diff --shortstat origin/main...HEAD."
```

### Trace-driven root-cause reproduction and fix

Point an `-xhigh` reasoning model at a real failure trace or error code and require a deterministic regression test before the fix:

```bash
wind run -m gemini-4-neon-xhigh \
  --worktree --max-steps 35 --max-budget 5.00 -y \
  "Reproduce the 409 session_conflict failure on consecutive Gateway runs in a bound worktree with a deterministic failing test in tests/run.test.ts, fix session-ID allocation in src/commands/run.ts, and verify bun test passes."
```

---

## Multi-model workflows

### One-Thing operation

Fan out parallel read-only audits across three model families to independently identify the single highest-impact issue in the repository, elect one agent to fix it in an isolated worktree, and run a full cross-provider review panel:

```bash
# 1. Fan out parallel read-only audits to summarize the one thing that stands out
PROMPT="Audit this repository and in a few sentences summarize the one thing that stands out to fix."
wind run -m gemini-4-neon    --read-only -y --json "$PROMPT" > .one-neon.json &
wind run -m gpt-6.3-astra    --read-only -y --json "$PROMPT" > .one-astra.json &
wind run -m claude-fable-5-2 --read-only -y --json "$PROMPT" > .one-fable.json &
wait

# 2. Elect one agent to fix it in a worktree
wind run -m claude-opus-5-5 --allow-path ".one-thing.json" -yq \
  'Compare .one-neon.json, .one-astra.json, and .one-fable.json. Converge on the one thing to fix, elect the best-suited model (gemini-4-neon, gpt-6.3-astra, or claude-opus-5-5), and write {"model":"<slug>","goal":"<concise fix spec>"} to .one-thing.json.'

MODEL=$(jq -r '.model' .one-thing.json)
GOAL=$(jq -r '.goal' .one-thing.json)

wind run -m "$MODEL" --worktree --max-budget 8.00 -y \
  "Fix this issue and verify the test suite passes: $GOAL"

# 3. Run a full review panel on the fix
wind run -m gemini-4-neon    --read-only -y --json "Architecture audit for $GOAL"       > .review-neon.json &
wind run -m gpt-6.3-astra    --read-only -y --json "Risk & execution audit for $GOAL"   > .review-astra.json &
wind run -m claude-fable-5-2 --read-only -y --json "Validation & rigor audit for $GOAL" > .review-fable.json &
wait
```

### Cross-provider verification from inside an agent

Claude Code, Codex, and Antigravity can invoke `wind run` directly as a shell command when you want a different model family to audit a diff or test an alternative hypothesis without leaving your session:

```bash
wind run -m claude-opus-5-5-xhigh --read-only --max-budget 5.00 -y --json \
  "Audit uncommitted changes for security, state-machine, and rollback bugs"
```

### Builder and verifier

Implement with one model and verify or expand test coverage with another so the author model does not grade its own diff:

```bash
wind run -m gpt-6.3-astra \
  --allow-path "src/webhooks/**" --allow-path "tests/webhooks/**" \
  --max-budget 5.00 -yq \
  "Implement HMAC signature verification and replay window checks with unit tests"

wind run -m claude-opus-5-5-high \
  --allow-path "tests/webhooks/**" --max-budget 5.00 -y \
  "Add adversarial tests for malformed headers, truncated signatures, and clock skew; verify tests pass"
```

### Low-cost triage, targeted remediation

Scan broadly with a fast, low-cost model, then run a high-effort model only on matching files:

```bash
wind run -m gpt-6-luna-low --read-only -y --json \
  "Scan packages/*/src for unawaited promises or swallowed errors; output matching file paths" \
  > triage.json

wind run -m gemini-4-carbon-xhigh --worktree --max-budget 5.00 -y \
  "Fix confirmed bug paths listed in triage.json without changing public APIs, and run package tests"
```

### Parallel workers (`wind run board`)

Pair `--allow-path` with a shared `.jsonl` board so concurrent workers own separate directories and exchange schemas or findings without file collisions:

```bash
BOARD=".wind-board.jsonl"
wind run board claim --board "$BOARD" --as api "src/api/**" "tests/api/**"
wind run board claim --board "$BOARD" --as cli "src/commands/**" "tests/commands/**"

wind run -m gpt-6.3-astra --board "$BOARD" --as api \
  --allow-path "src/api/**" --allow-path "tests/api/**" --max-budget 5.00 -y \
  "Add cursor pagination to /v1/events and post the query/response schema to the board" &

wind run -m claude-opus-5-5 --board "$BOARD" --as cli \
  --allow-path "src/commands/**" --allow-path "tests/commands/**" --max-budget 5.00 -y \
  "Read api's schema from the board and wire --cursor into the events CLI command with tests" &

wait
wind run board read --board "$BOARD"
```

Additional runnable workflows are documented in the [Multi-Model Agent Cookbook](https://windstream.dev/cookbook).

---

## Models

Run `wind run models` (or `wind run models --provider <openai|anthropic|gemini> --json`) for the live catalog and per-1M-token rates. Append `-low`, `-medium`, `-high`, or `-xhigh` to any model slug to set reasoning effort inline, or set `WIND_MODEL` / `WIND_PROVIDER` in the environment.

| Use case | `-m <model[-effort]>` |
|----------|-----------------------|
| Default implementation & fixes | `gpt-6.3-astra` · `claude-opus-5-5` · `gemini-4-neon` |
| Deep reasoning, concurrency & adversarial review | `gpt-6.3-astra-xhigh` · `claude-fable-5-2-xhigh` · `claude-opus-5-5-xhigh` · `gemini-4-carbon-xhigh` |
| Cross-module synthesis | `gemini-4-neon` · `gemini-4-carbon` · `gpt-6.3-astra` |
| High-volume triage & repo scans | `gpt-6-luna-low` · `claude-haiku-5-5-low` · `gemini-4-hydrogen-low` |

---

## Pipeable streams and exit codes

Progress and credit notices write to `stderr`, keeping `stdout` clean for pipes, `jq`, and command substitution:

- **`--json`** writes one JSON object to `stdout` (`.status`, `.finish.summary`, `.finish.verification`, `.finish.changed_files`, `.run_receipt`).
- **`-q`** writes three lines to `stdout` (`summary:`, `verified:`, `files:`) and suppresses `stderr` notices.
- **Exit `0`** means the task completed; **`1`** means it hit `--max-steps` or `--max-budget`, had a command denied, or failed, so `&&` chains and CI steps stop on incomplete work.

```bash
# Pipe structured output into jq
wind run -m gemini-4-neon --read-only -y --json \
  "Audit src/auth/ for token leak paths" \
  | jq '{status, summary: .finish.summary, cost: .run_receipt.total_settled.usd}'

# Capture one model's output and feed it into the next stage, gated by &&
FINDINGS=$(wind run -m gpt-6-luna-low --read-only -yq \
  "Identify untested error branches in src/billing/") \
  && wind run -m claude-opus-5-5 --worktree --max-budget 5.00 -yq \
    "Add unit tests covering these branches and verify bun test passes: $FINDINGS"
```

---

## Controls

| Flag | Behavior | When to use it |
|------|----------|----------------|
| `--read-only` | Refuses all file writes | Reviews, audits, triage, parallel panels |
| `--worktree` | Runs in a temporary Git worktree; applies patch only on exit `0` | Unattended fixes and refactors without dirtying your branch |
| `--farm [<exec-url>]` | Leases a managed remote sandbox on connected runs (supports `--os`, `--gpu`, `--min-vram-gb`), or targets an existing [`wind farm`](farm.md) endpoint | Running untrusted commands, cross-OS checks, or GPU workloads off the host |
| `--allow-path "<glob>"` | Restricts writes to matching relative paths *(repeatable)* | Locking `tests/**` during refactors; parallel workers |
| `--max-budget <usd>` | Caps credit hold in USD (including single-turn worst-case headroom); releases unused credit on exit | Capping spend on unattended scripts and CI jobs |
| `--max-steps <n>` | Caps turns (default `20`, up to `100` connected) | Multi-file brief execution (`50`–`100`) or tight tasks |
| `--brief-id <id>` | Associates run spend and `run_receipt` with a Wind Stream brief | Attributing Factory or brief-driven runs |
| `-y, --yes` | Auto-approves shell commands | Headless scripts, pipelines, and CI |
| `--output-dir <dir>` | Saves `<airun_id>.json` and step receipts (use a path outside the repo when `--allow-path` is set) | Offline inspection via `wind run inspect <file>` and CI artifacts |

---

## Credits and local keys

Connected runs meter against your Wind Stream credit balance. Check balance, active holds, and settled receipts with `wind usage`, add credits or enable auto-reload with `wind usage fund`, and authenticate headless CI runners with `WINDSTREAM_API_KEY` or `WIND_TOKEN`.

Pass `--byok` to run directly against local provider keys (`GEMINI_API_KEY` / `GOOGLE_API_KEY`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`) or a custom `--endpoint` without using Wind Stream credits. Connected runs scrub local provider keys from the child environment and `--byok` / `--offline` scrub Wind Stream tokens, so both can run side by side in one script:

```bash
export GEMINI_API_KEY="..."

wind run --byok -m gemini-4-neon --read-only -y "Architecture pass" &  # local Gemini key
wind run -m gpt-6.3-astra       --read-only -y "Risk pass" &          # Wind Stream credits
wind run -m claude-opus-5-5     --read-only -y "Verification pass" &  # Wind Stream credits
wait
```

---

## Reference

- **[Command reference: `wind run`](commands.md#wind-run)**: full flag grammar, `wind run board`, `wind run inspect`, `--charter`, and `--session-id` retries
- **[wind farm](farm.md)**: provider-neutral local and cloud execution sandboxes (`--farm`, `wind farm serve`, `wind farm mcp`)
- **[Command reference: `wind usage`](commands.md#wind-usage)**: credit balance, active holds, and `wind usage fund`
- **[wind factory](factory.md)**: durable brief-to-PR cloud Factory builds
- **[Multi-Model Agent Cookbook](https://windstream.dev/cookbook)**: copy-pasteable multi-model workflows
