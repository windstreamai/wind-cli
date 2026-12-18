# wind farm

Provider-neutral execution sandboxes across local containers, microVMs, and cloud GPUs, built to be driven by coding agents, [wind run](run.md), MCP clients, or scripts.

Ask your agent to set up a farm workflow:

```bash
wind run "Spin up parallel wind farm microVMs with identical CPU and memory limits to benchmark competing implementations of our hot path"
```

---

## Parallel benchmark tournament

Local laptops and shared CI runners distort latency numbers whenever candidates share CPU cores, thermal headroom, or ports. Provision dedicated microVMs with identical `--vcpu`, `--memory-mb`, and `--egress none` limits to race competing implementations concurrently without contention:

```bash
for variant in baseline simd arena; do
  (
    SBX=$(wind farm up \
      --min-isolation micro-vm \
      --image rust:1.86-bookworm \
      --vcpu 2 --memory-mb 4096 --ttl-secs 600 \
      --egress none --format json | jq -r '.id // .sandbox_id')
    trap 'wind farm down "$SBX" >/dev/null 2>&1' EXIT

    wind farm sandbox write-file "$SBX" bench.tar.gz < "dist/${variant}.tar.gz"
    wind farm exec "$SBX" --cwd /workspace --timeout-ms 180000 \
      -- sh -lc "tar xzf bench.tar.gz && ./run-bench --json > result.json"
    wind farm sandbox read-file "$SBX" result.json > "results/${variant}.json"
  ) &
done
wait

jq -s 'sort_by(.p99_us)' results/*.json
```

---

## Zero-egress untrusted execution

Detonate untrusted payloads, third-party build scripts, or fuzz corpora inside a disposable microVM with `--egress none` so host credentials, local sockets, and internal networks remain unreachable:

```bash
SBX=$(wind farm up \
  --min-isolation micro-vm --egress none \
  --vcpu 4 --memory-mb 4096 --ttl-secs 900 \
  --format json | jq -r '.id // .sandbox_id')

wind farm sandbox write-file "$SBX" corpus.bin < suspect-payload.bin
wind farm exec "$SBX" -- ./fuzz-target /workspace/corpus.bin --dump-crash /workspace/crash.json
wind farm sandbox read-file "$SBX" crash.json > crash.json

wind farm status "$SBX"
wind farm down "$SBX"
```

For long-running `worker` sandboxes (`--mode worker --entrypoint ...`), initiate a graceful `SIGTERM` drain before teardown with `wind farm drain <sandbox>`.

---

## GPU and cross-OS burst (`wind run --farm`)

Pass `--farm` to [`wind run`](run.md) when the coding agent needs GPU hardware, a different operating system, or full host isolation. On connected runs, Wind leases the remote sandbox, routes every agent shell command to it, guarantees teardown on exit, and settles both model and compute spend on one signed `run_receipt`:

```bash
# Burst onto an H100 GPU directly from a laptop to profile and tune a kernel
wind run -m claude-opus-5-5-high \
  --farm --gpu H100:1 --min-vram-gb 80 --max-budget 15.00 -y \
  "Profile memory bandwidth on the attention kernel and optimize tile sizes until throughput beats baseline by 20%"

# Reproduce and fix a Windows or macOS native binary failure without switching machines
wind run -m gpt-6.3-astra \
  --farm --os windows --max-budget 5.00 -y \
  "Reproduce the named-pipe lock failure on Windows and verify the binary exits cleanly under concurrent writers"
```

### Self-hosted `wind farm serve` endpoints

Run your own HTTP/SSE sandbox gateway backed by local Docker or provider credentials in `hourglass.toml`, and point `wind run --farm <exec-url>` at it:

```bash
wind farm serve --bind 127.0.0.1:7070 &

wind run -m gemini-4-neon --byok \
  --farm http://127.0.0.1:7070/v1/afc/exec \
  -y "Fuzz the frame decoder against malformed inputs and patch any panic path"
```

---

## Providers and capability routing

Run `wind farm providers` (or `wind farm providers --local` for local-only config) to inspect enabled backends, isolation tiers, guest OS support, GPU inventory, egress controls, and per-second rate cards across the catalog (`docker`, `fly`, `e2b`, `cloudflare`, `modal`, `daytona`, `blaxel`, `tensorlake`, `boat`, `namespace`, `smolmachines`, `namespace_windows`, `daytona_windows`).

Capability flags route each workload to the lowest-cost eligible provider instead of hardcoding vendor SDKs:

| Constraint | Flag | Values |
|------------|------|--------|
| Guest OS | `--os <os>` | `linux` · `macos` · `windows` · `isolate-runtime` |
| Minimum isolation | `--min-isolation <tier>` | `process` · `v8-isolate` · `container` · `gvisor` · `micro-vm` |
| GPU accelerator | `--gpu <spec>` | `<MODEL>`, `<MODEL>:<COUNT>`, or `any:<COUNT>` (e.g. `T4:1`, `A10G:2`, `H100`) |
| GPU memory floor | `--min-vram-gb <gib>` | Minimum per-GPU VRAM in GiB |
| Network posture | `--egress <mode>` / `--egress-allowlist <domains>` | `none` (default) · `full` · comma-separated domain allowlist |
| Explicit provider | `--provider <id>` | Pin a specific provider (`docker`, `cloudflare`, `modal`, `e2b`, `fly`, …) |

---

## Wind Stream and local modes

`wind farm` runs first-party on Wind Stream's Execution Gateway by default, matching `wind run`:

- **Wind Stream Execution Gateway (default):** authenticates with your Wind Stream sign-in (`wind auth login` or `WINDSTREAM_API_KEY`) via child environment variables (never `argv`) and routes sandbox, provider, benchmark, and ledger operations through `https://ai.windstream.ai/v1` against your Wind Stream credit balance (`wind usage`).
- **Local standalone (`--local`, and always for `serve`, `mcp`, and `verify-receipt`):** scrubs Wind Stream credentials from the child environment and executes directly against your local Docker Engine or provider keys configured in `./hourglass.toml` (or `--config <path>`), with zero Wind Stream network calls.

---

## MCP server, provider benchmarks, and receipts

Expose on-demand microVMs and GPU sandboxes directly to Claude Code, Codex, Antigravity, or custom MCP clients over stdio JSON-RPC:

```bash
wind farm mcp
```

Compare cold-start latency and cost across sandbox clouds, query ledger telemetry, or verify Ed25519-signed execution receipts offline:

```bash
# Benchmark cold-start, exec latency, and reliability across configured sandbox providers
wind farm bench

# Query latency and cost statistics from the SQLite receipt ledger
wind farm stats

# Verify an Ed25519-signed execution receipt offline
wind farm verify-receipt --public-key ./gateway-pub.pem receipt.json
```

---

## Controls

| Verb / Flag | Effect | Purpose |
|-------------|--------|---------|
| `wind farm up\|create [flags]` | `write` | Provision a `command` or `worker` sandbox (`= sandbox create`) |
| `wind farm exec <id> [-- <cmd…>]` | `write` | Execute a command inside a running sandbox (`= sandbox exec`) |
| `wind farm sandbox <write-file\|read-file> <id>` | `write` | Stream binary-safe files into or out of `/workspace` |
| `wind farm status <id>` | `read` | Inspect current sandbox lifecycle state |
| `wind farm drain <id>` | `write` | Initiate graceful `SIGTERM` drain on a `worker` sandbox |
| `wind farm down\|destroy <id>` | `write` | Tear down and destroy a sandbox (`= sandbox destroy`) |
| `wind farm providers` | `read` | List sandbox providers, capability descriptors, and rate cards |
| `wind farm serve` / `wind farm mcp` | `write` | Run a standalone local HTTP/SSE gateway or stdio MCP server |
| `wind farm stats` / `wind farm bench` | `read` / `write` | Query receipt ledger telemetry or run cross-provider benchmarks |
| `wind farm verify-receipt` | `read` | Verify an Ed25519-signed receipt JSON file offline |
| `--local` / `--gateway <url>` | n/a | Run standalone locally with credentials scrubbed, or override the Wind Stream Execution Gateway URL |

---

## Reference

- **[Command reference: `wind farm`](commands.md#wind-farm)**: full verb grammar, credential isolation, and `hourglass` runtime setup
- **[wind run](run.md)**: headless coding agent with `--farm` managed and self-hosted sandbox execution
- **[Command reference: `wind usage`](commands.md#wind-usage)**: credit balance, active holds, and settled execution receipts
