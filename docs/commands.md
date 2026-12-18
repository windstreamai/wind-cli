# wind command reference

Every `wind` verb, what it does, its flags, and how it exits. For installation on macOS, Linux, and Windows, see [Install Wind CLI](install.md); for interactive agent worktrees, see [Coding Agent Sessions](sessions.md).

```text
wind — Wind Stream CLI

Usage:
  wind <command> [args]

Account
  auth       write  Manage Wind Stream connection
  usage      read   Show credit balance and metered usage

Factory
  factory    write  Plan, build, and review Factory work
    wind factory build <owner/repo#number>     Start from a GitHub issue or PR
    wind factory build list                   List your Factory builds
    wind factory build status <build-id>      Check build progress
    wind factory review <session-id>          Review prepared work
    wind factory diff <session-id>            Inspect a verified candidate diff
    wind factory approve <id>…                Approve one or more prepared plans
    wind factory accept <session-id>          Accept reviewed work
    wind factory signoff <session-id>         Sign off a verified candidate locally

Run
  run        write  Run coding tasks autonomously

Farm
  farm       write  Provision and route sandboxes across local and cloud providers

Review
  review     write  Run a grounded, SHA-pinned code review and verify or apply its receipt

Sessions
  setup      write  Set up the selected coding agent
  agent      write  Show or set the default coding agent
  up         write  Open or create a session on a release or feature branch
  down       write  Write a retrospective for this session
  status     read   Show readiness of installed coding tools

Additional
  bind       write  Persist the Wind Stream session id to the session manifest
  connect    write  Connect this repo to a Wind Stream session
  diff       read   Inspect a diff or candidate bundle locally (zero LLM)
  doctor     write  Capture diagnostics for a bug report
  mcp        write  Run the local OAuth MCP bridge or print its secret-free configuration
  open       read   Open this session's Wind Stream page or any Wind Stream ID in the browser
  sync       write  Deliver what is waiting to upload, or see why it is waiting
  trace      read   Inspect wind's system trace, or brief this seat's agent sessions
  trail      write  Capture workstream snapshots and verify SHA-pinned PR evidence
  tri        write  Triage, review, inspect, and apply tracker receipts

Learn more
  wind <command> --help    Show usage and flags for a command
  wind --version           Show the installed version

Global flags (any position)
  --tui / --no-tui         Open, or suppress, a command's full-screen view; the default follows
                           who is calling (a terminal gets the view, an agent or script gets text)

Effect column: read  leaves nothing behind · write  records, queues, or changes something (details on each command's --help)
```

Run `wind` with no arguments, `--help`, `-h`, or `help` to print the index. The example above shows signed-out help. For plan-limited commands, Wind checks the grants of the organization associated with your REST credential. This applies to the index, individual help pages and command suggestions. Each command's usage grammar and flags live on its own help page: `wind <command> --help` (or `-h`, or `wind help <command>`). An unrecognized command prints `unknown command: <cmd>` followed by the index, and exits 1. `wind hook` is deliberately absent from the index (it's [plumbing](#plumbing), invoked by coding-agent lifecycle hooks), while `wind help hook` still documents it.

Account and Sessions follow workflow order. Factory, Run, and Farm are Wind's autonomous execution and sandbox surfaces. Enterprise and Additional list commands alphabetically. Enterprise appears when your credential grants access to a command in that section.

## Global flags: `--tui` and `--no-tui`

Any command, any position. wind decides once per run who is calling and renders accordingly: a person at a terminal gets a command's full-screen view where it has one (`wind down`), while a coding agent's shell, CI, or a pipe gets the same command in plain text with the same receipts and exit codes. The decision reads the coding agent's own environment first (Claude Code marks its shells, attended or not), then `CI`, then whether stdin and stdout are a terminal, so a terminal opened inside an agent session still counts as the agent's. `--tui` opens the view where wind would not have (it still needs a real terminal to draw in; without one the command renders inline and says so), and `--no-tui` keeps a command in text at a terminal. Neither flag changes what a command records, and the two together are refused. The verdict a run took is on its systrace line (`wind trace`).

## wind up

```bash
wind up <release> [--create]
wind up <release> <slug> [--ws <ref>] [--gh <issue>] [--create] [--agent <agent>]
wind up current [<slug>] [--ws <ref>] [--gh <issue>] [--agent <agent>]
wind up bump major|minor|patch [<slug>] [--ws <ref>] [--gh <issue>] [--create] [--agent <agent>]
wind up feature <slug> [--ws <ref>] [--gh <issue>] [--agent <agent>]
wind up continue <slug> [--ws <ref>] [--gh <issue>] [--agent <agent>]
wind up review --gh <pr-url|number> [<slug>] [--ws <ref>] [--agent <agent>]
```

`wind up` opens work in one of three worlds: on a **release train** (`wind up <release> …`, the forms documented first below), **off the default branch** (`wind up feature …` / `wind up continue …`, [Feature sessions](#feature-sessions-feature-and-continue)), or **on a PR's head for review** (`wind up review …`, [Review sessions](#review-sessions-review)). Everything through worktree and manifest creation is the same across all three; then wind launches the selected coding agent. Review seats differ further; see the Review sessions caveat below.

In release mode, `wind up` has two forms. `wind up <release>` just makes sure `release/<release>` exists; if it doesn't, wind creates it off the repo's default branch on the remote and pushes it (with a confirm prompt at an interactive terminal, or immediately with `--create` for CI and scripts). Add a `<slug>` and it opens a session instead: wind creates a worktree off `release/<release>`, writes the session manifest into it, and launches the selected coding agent there. Claude Code enters `/windstream-connect`; Codex starts with `$windstream-connect`; Antigravity CLI (`agy`) launches `agy -i "/windstream"`. Every connected path attaches to (or creates) the Wind Stream session behind the work.

- `<release>`: required. A concrete version, or one of the two aliases below. Resolves to `release/<release>`.
- `<slug>`: optional. A short name for this piece of work; supplying it switches `wind up` into session mode. Omit it to just ensure the release branch exists (or, with an alias, to query it).
- `--ws <ref>`: session mode only. Attach a specific, already-existing Wind Stream session instead of letting `/windstream-connect` (or `/windstream`) create a new one.
- `--gh <issue>`: session mode only. Record the GitHub issue this session is anchored to (the bare number `94` or a pasted issue URL, normalized to the number); it lands in the session manifest as `gh_issue`, where downstream tooling can pick it up (e.g. to stamp `Closes #N` on the session's PR). Structural check only: the issue isn't looked up on GitHub, so `wind up` works before the network does.
- `--create`: allow Wind to create a missing release or publish an existing local release when origin confirms the branch is absent. At a terminal, Wind asks first unless you pass this flag. If origin is unreachable, the local branch stays local.
- `--agent <agent>`: launch `claude`, `codex`, or `agy` (`antigravity` aliases to `agy`) for this session. It overrides the preference set by `wind agent`; without either, wind defaults to Claude Code for backward compatibility.

Don't have a name for the work yet? Leave the slug off and pass a binding flag: `wind up <release> --gh <issue>` (or `--ws <ref>`) fetches the referenced source's title and **proposes a session name**; confirm at the terminal and the session starts under it. Non-interactively wind never guesses: it prints the proposal and the exact re-run command instead. If no title is fetchable (offline, `gh` missing, unresolvable reference), wind says the flags went unused rather than dropping them silently.

In session mode, the worktree lands at `../worktrees/<repo>-<release>-<slug>` (a sibling of your repo, scoped by release so the same slug used across two releases doesn't collide), branched off `release/<release>`, with `.session-state.json` (the session manifest) written at its root. Run from inside a worktree, `wind up` notices and offers to anchor back to the main checkout (default yes; off a terminal it anchors loudly), so new worktrees stay siblings of the repo instead of nesting under `worktrees/worktrees` (answer `n` to keep the worktree-derived location). The same anchoring guards every form that creates a worktree (`feature`, `continue`, `review` included).

### Release aliases: `current` and `bump`

`current` and `bump` name a release relative to what's already shipped, so you don't have to know or type an exact version. Both resolve against one live listing of origin's `release/*` branches and `v*` tags: they're strictly online, and only stable `vMAJOR.MINOR.PATCH` names count (a pre-release with an `-rc.N` suffix is ignored, so bump math never comes from an rc).

- `wind up current [<slug>]`: `current` is the open release train, the release branch whose version has no matching tag on origin yet. The tag is the ship marker; shipped release branches may linger on origin, and they don't count. Slug-less, it's a query: `wind up current` just prints the resolved version and exits, no fetch beyond the listing, nothing created. Add a slug and it opens a session on that release, same as `wind up <release> <slug>`. `current` refuses rather than guesses: if the latest version has shipped (its tag exists) it points you at `bump`; if more than one train is open above everything shipped (an early cut), it lists them and asks for a concrete version; an open branch below a shipped version is stale, so it never answers and never blocks the live train.
- `wind up bump major|minor|patch [<slug>]`: resolves the latest stable version the same way, then reports the next one bumped by that level (`major` → `x+1.0.0`, `minor` → `x.y+1.0`, `patch` → `x.y.z+1`) and treats it exactly like `wind up <that-version>`: if the bumped release branch doesn't exist yet (the normal case when cutting it), wind creates and pushes it under the same confirm-or-`--create` gate as the concrete form. A slug opens a session there; slug-less just cuts (or confirms) the release.
- Typing the bump level bare (`wind up major`) doesn't guess; it redirects you to the real grammar (`did you mean: wind up bump major?`) rather than silently doing something else.
- Both aliases need the network to resolve (they list origin first); if origin can't be reached, `wind up` says so and asks you to pass a concrete version instead.

Exit: 1 with a usage line for bad arguments, an invalid release name, running outside a git repo, an unresolvable release with no `--create` at a non-interactive terminal, a worktree that already has a live session in it, or (aliases) origin being unreachable or `current` refusing (latest shipped, multiple open trains, or a stale open branch). Declining the create prompt isn't an error and exits 0. In release-only mode, success (the release already existed, or was just created) exits 0; the `current` query form (no slug) also exits 0 after printing the resolved version. In session mode, once the worktree and manifest are ready, `wind up` hands off to the selected coding agent and exits with that agent's own exit code.

### Feature sessions: `feature` and `continue`

```bash
wind up feature <slug> [--ws <ref>] [--gh <issue>] [--agent <agent>]
wind up feature [--ws <ref>] [--gh <issue>] [--agent <agent>]
wind up continue <slug> [--ws <ref>] [--gh <issue>] [--agent <agent>]
```

Not every piece of work rides a release train. `wind up feature <slug>` opens a session off the repo's default branch instead: branch `feature/<slug>`, worktree at `../worktrees/<repo>-feature-<slug>`, and a manifest with no release in it. The selected coding agent launches in that worktree. `feature` and `continue` are reserved words in the `<release>` position, the same way `current` and `bump` are, so a release can't be named either of them.

- `<slug>`: the name of the work; it becomes the branch (`feature/dark-mode`), the worktree directory, and the session title. Leave it off and pass `--ws <ref>` or `--gh <issue>` and wind proposes a name from that source's title, exactly as release mode does (confirm at the terminal; non-interactively it prints the proposal and the exact re-run instead of guessing). Bare `wind up feature` (no slug, no flags) has nothing to name the work from and is a usage error: `usage: wind up feature <slug> [--ws <ref>] [--gh <issue>]`.
- `--ws <ref>` / `--gh <issue>`: carry over from release mode unchanged, and land in the manifest the same way.
- `--create` doesn't apply here and is refused rather than ignored: `--create doesn't apply to feature mode — nothing is pushed to origin`. Feature mode pushes nothing to origin; the branch is local until you push it yourself.

**Starting works offline.** wind picks the base in three steps and tells you which one answered before it creates anything (`feature dark-mode -> base main (origin default)`): origin's default branch when origin is reachable, else the cached `origin/HEAD` from your last fetch (`cached origin HEAD — offline`), else local `main` (`local main — no origin`). If none of the three resolves, that's a named error and nothing is created.

**The name has to be free.** Before creating anything, wind checks the branch name against local, cached-remote, and (when origin is reachable) live origin refs. Taken exactly, it refuses and points at the recovery: `feature/dark-mode already exists — yours? wind up continue dark-mode; otherwise pick another slug`. Taken as a prefix (git can't have both a `feature/dark-mode` branch and `feature/dark-mode/*` branches), it refuses too: `feature/dark-mode collides with existing feature/dark-mode/* branches — pick another slug`. Either way nothing is created; pick another slug, or `continue` the branch that's already there.

`wind up continue <slug>` is the other half: it reopens an existing `feature/<slug>` in a fresh worktree (local if it's there, tracked from origin if it only exists there). No branch is created and no ref is minted; you get a fresh worktree, a fresh manifest, and a fresh session that re-attaches to the same Wind Stream session by title. Nothing to reopen is a named error (`feature/dark-mode not found locally or on origin — wind up feature dark-mode to start it`), and so is a branch that's already checked out somewhere else (`feature/dark-mode is already checked out at <path> — cd in to resume`).

Because an offline `wind up feature` can only check the refs it can see, connect re-checks origin once: if `feature/<slug>` turns out to exist on origin **and** that origin branch has diverged from yours (it isn't an ancestor of your local branch, meaning a genuinely different branch wearing the same name), you get a non-fatal warning with the recovery: `warning: feature/dark-mode already exists on origin and this session's branch diverges from it — yours? you likely wanted wind up continue dark-mode. not yours? rename before pushing: git branch -m <new>`. A `continue` session, or a local branch that's simply ahead of origin, is not a divergence and stays silent, as does a check wind can't settle. The prefix case warns whenever it's found: `warning: feature/dark-mode collides with feature/dark-mode/* branches on origin — rename before pushing: git branch -m <new>`. These are warnings only; your local work already exists, so wind never blocks on them.

Exit: 1 with a usage line for bad arguments (`usage: wind up feature <slug> [--ws <ref>] [--gh <issue>]`, `usage: wind up continue <slug>`), for `--create`, for a slug that collides, for a slug that normalizes to nothing, for no resolvable base, for running outside a git repo, or for a worktree that already has a live session in it, plus, for `continue`, a target that doesn't exist or is checked out elsewhere. Otherwise `wind up` hands off to the selected coding agent and exits with that agent's own exit code.

### Review sessions: `review`

```bash
wind up review --gh <pr-url|number> [<slug>] [--ws <ref>] [--agent <agent>]
```

`wind up review` opens a session anchored to an existing GitHub pull request instead of a slug you pick yourself: branch `review/<number>-<title>`, worktree at `../worktrees/<repo>-review-<slug>`, and the PR recorded in the session manifest so the session opens already knowing what it's reviewing. This form needs the network up front, like the `current`/`bump` aliases, because it fetches the PR's details and head from GitHub before creating anything.

- `--gh <pr-url|number>`: required. A pasted PR URL (`https://github.com/acme/app/pull/907`) or a bare PR number (same-repo by construction, trusting the checkout you're standing in). A URL for a different repo is refused: `PR #907 belongs to acme/app, but this checkout is dan/app-fork — cd into the acme/app checkout and re-run`.
- `<slug>`: optional. Overrides the name half only; the branch always keeps the PR number as a prefix (`wind up review --gh 907 my-fix` → `review/907-my-fix`), so two reviews of the same PR can never collide and the PR stays identifiable from the branch name alone. Leave it off and wind proposes `<number>-<title>` from the PR's own title, confirming at the terminal; non-interactively it proceeds and logs what it derived instead of asking, since the name is a pure function of the PR and there's nothing to double-check by re-running.
- `--ws <ref>`: carries over unchanged, same as everywhere else.
- `--create` doesn't apply here either and is refused: `--create doesn't apply to review mode — nothing is pushed to origin`.

A PR that doesn't exist, that GitHub can't be reached to check, or that's already merged or closed is refused by name before anything is created: `PR #907 not found — check the number against the repo you're in`; `review needs the network — couldn't fetch PR #907 from GitHub` (plus a `gh` readiness hint naming the cause); `PR #907 is merged — review seats anchor open PRs`. The branch name has to be free the same way a feature branch does: taken and checked out elsewhere → `review/907-my-fix is already checked out at <path> — cd in to resume the seat`; taken with no worktree → `review/907-my-fix already exists — if it's yours locally, delete it (git branch -D review/907-my-fix) to re-cut the seat; if it only exists on origin, pick another slug`; taken as a prefix → `review/907-my-fix collides with existing review/907-my-fix/* branches — pick another slug`.

Exit: 1 with a usage line for bad arguments, for a missing or unparseable `--gh` value, for `--create`, for a cross-repo PR URL, an unreachable network, a PR that's missing/merged/closed, or a branch-name collision (every refusal creates nothing). Declining the terminal confirm isn't an error and exits 0, same as everywhere else in `wind up`. Otherwise `wind up` hands off to the selected coding agent and exits with that agent's own exit code.

**`wind down` on a review seat** knows it's a review: the seat records the PR it anchors, so the draft says what the review found and decided, and never credits the reviewed PR's features to the seat.

## wind next (removed in v0.4.0)

The next-action command introduced in v0.3.9 has been removed. Git and PR state do not establish whether work is complete or which action is appropriate. For session orientation, read `.session-state.json`, verify the worktree and branch with git, and inspect the PR with `gh`. Feature wrap-up performs these checks directly; the human still decides when a draft is ready.

## wind agent

```bash
wind agent
wind agent claude|codex|agy
```

`wind agent` prints the coding agent that `wind up` launches when that command has no explicit `--agent` flag. Pass an agent name to set that preference (`antigravity` is accepted as an alias and normalized to `agy`). It is stored in `~/.windstream/config.json`; existing installs with no preference continue to use Claude Code. An invocation-level flag always wins, for example `wind up feature mcp-bridge --agent agy`.

Claude Code keeps its named `/windstream-connect` launch. Codex (`codex`) receives the stored Wind token only in its child-process environment, then starts with `$windstream-connect`; selecting Codex with no stored Wind credential refuses up front, before any branch or worktree is created, with a pointer at `wind auth login`. After Codex exits, wind consumes the hook's trace-ready notification and uploads the durable spool; traces spooled without a bound Wind Stream session are named loudly (count and reason) rather than promised a retry no drain can deliver.

Antigravity CLI (`agy`, `1.5.16+`) launches interactively with `agy -i "/windstream"` (no token in child env; MCP runs through the plugin's OAuth-only `wind mcp bridge`). During the session, `Stop` hooks notify wind's durable per-turn local sync server (`~/.windstream/sync-server/`); after `agy` exits, `wind up` flushes that worktree's pending sync entries and prints honest delivered/pending/held receipts before returning `agy`'s exit code. A missing executable is reported as a launch failure, and `wind up` returns that agent process's exit code.

Changing the preference does not rewrite any agent configuration by itself. Run `wind setup` afterward to configure the newly selected integration. The Codex and Antigravity setup paths touch only their own configuration and never modify Claude Code configuration.

Exit: 1 for an unsupported agent or if the preference file is malformed/unreadable/unwritable. Otherwise 0 after printing the current preference or durably replacing it while preserving any other config keys.

## wind down

```bash
wind down [--interview] [--inline] [--yes | --message <text> | --message-file <path>]
```

`wind down` drafts a retrospective from this seat's own work (its own PRs and the agent sessions bound to this worktree, falling back to the branch's commits only when GitHub can't answer) and shows it with what wind verified and what it couldn't. On a review seat (one cut with `wind up review`), the draft says what the review found and never credits the reviewed PR's features to the seat. Then it asks *anything to add?* with three choices: **Down (record)**, **Add something**, **Cancel**. Choose Down to record it to the Wind Stream session this worktree is attached to, or Add something to type an addition (typing `down` there records it). No retrospective is recorded until you say `down`; Cancel (or `/exit`) records none, and the draft exchange stays on the session as context. You don't have to run it: the SessionEnd hook already returns a trace of the session to Wind Stream automatically when the coding session ends, `wind down` or not; running it adds your own account on top of that trace rather than replacing it.

- `--interview`: the full free-form retrospective conversation (a full-screen exchange framed as a retrospective), which was the default before v0.4.0. Type `/exit` when you're done. It cannot be combined with `--yes`, `--message`, or `--message-file`: an interview has no single text to approve, and wind refuses the combination.
- `--inline`: render line by line instead of taking over the full screen. For running `wind down` inside another tool's own terminal (such as a Claude Code session), where a full-screen takeover would fight with the surrounding UI. Orthogonal to everything else: it picks how it's drawn, not what's generated.
- `--yes`: record the generated draft without asking: no menu, it just writes. Unattended scripts only (CI). Never from an agent session, where the user approves with `down`.
- `--message <text>`: record `<text>` exactly as the user approved it, for a short literal typed at your own terminal. To pipe text in, let the shell hand it over: `wind down --message "$(cat)"`. wind never treats the argument as a path, so a value that looks like a flag (`--message --yes`) or a bare `-` is refused up front rather than recorded as your words.
- `--message-file <path>`: record the file's contents verbatim, byte for byte, as the retrospective. This is how an agent records: it runs `wind down` with no flags to get the brief, shows the draft, and once the user says `down`, writes the draft the user approved to a file with its own file tool and passes the path (the brief prints the command), so the words never pass through shell quoting (a heredoc inside `$(...)` inside a quoted argument is where long text gets mangled, and on a write-forward session a mangled turn is permanent). The file is also the draft itself, so it can be read before it is recorded. The path must name a regular file of at most 1 MiB: a directory, a device, a larger file, or a path that cannot be read is a usage error before anything is written; a flag-shaped path and a bare `-` are refused like `--message`'s; `--message` and `--message-file` together is refused.
- `--easy`: accepted for compatibility with v0.3.x scripts and does nothing; the quick draft is the default now.

`--yes`, `--message`, and `--message-file` no longer need any other flag.

Without a terminal and without `--yes`, `--message`, or `--message-file`, `wind down` prints its refusal (exit 1, nothing recorded) and then, when a Wind Stream session is attached, a self-review brief for the agent driving the run. The agent holds the whole session, so it writes the retrospective itself and records it with `wind down --message-file` once you say `down`.

Exit: 1 if you're not authenticated (run `wind auth login` first), with a usage line for an unrecognized flag, for a `--message` value that looks like a flag or is a bare `-`, for a `--message-file` path that is flag-shaped, a bare `-`, or cannot be read, or for `--message` and `--message-file` together. Non-interactive and unattended runs follow the refusal rule above. Otherwise 0: a deliberate cancel records no retrospective and exits 0, same as a worktree with no Wind Stream session attached (`wind down` says so and returns), unless the ask was non-interactive (`--yes`, `--message`, or `--message-file`), in which case asking to record with nothing to record into is a 1. When a retrospective is recorded, the exit code says what happened to your words, matching the three-way contract `wind sync` and `wind eval publish` use: **0** delivered to Wind Stream; **2** saved locally because Wind Stream couldn't be reached (offline, or your token needs a refresh), to sync on a later session start, and the receipt names the entry so `wind sync <entry>` delivers it now; **1** nothing saved anywhere, locally or on Wind Stream, in which case the words are printed to copy. (Before 0.4.0, spooled exited 0.)

## wind eval

```bash
wind eval publish <file>
wind eval outcome frame <family> [<family>…] --statement <text> --exit-condition <text>
wind eval outcome show <family|outcome-id>
wind eval outcome next <family|outcome-id> [<family>…] --statement <text> --exit-condition <text>
```

`wind eval publish` requires Enterprise Data access on the platform. An unavailable ingest endpoint (404) exits 1 without retrying or spooling; the CLI reports that ingestion is unavailable for the organization or deployment.

`wind eval publish` ships an eval-envelope NDJSON file to Wind Stream: eval results your harness wrote, one JSON event per line (`eval.charter`, `eval.run`, `eval.score`), delivered on the same lane wind's own traces ride, under the same stored token. What wind adds over a raw POST is provenance: each `eval.run` line is stamped with where the run came from (the bound Wind Stream session, branch, commit, release, repo, the git user as actor, the lane `local` at a terminal or `ci` otherwise, and `wind-cli` as the runner). Stamping is fill-absent: a value the file already carries always wins, so a CI sender's own stamps are never overwritten, and every other line reaches Wind Stream byte-exact; wind parses only what it stamps. What it can't stamp it names rather than drops silently (`provenance absent: ws_session_id (no wind manifest)`) and publishes anyway: absent is valid, silent isn't. You don't need to be in a wind worktree, or even a git repo; each provenance field degrades independently.

- `<file>`: required. The envelope file: every non-blank line a JSON object, with exactly one eval family across its `eval.charter`/`eval.run` lines. A malformed line, a missing or mixed family, or a family that isn't slug-shaped is refused by name before anything is sent, as is a file over the pipe's limits (5,000 events, 8 MB), which needs splitting first.

Delivery is honest about which lane you're on. At an interactive terminal, when Wind Stream can't be reached (offline, a server error, or a token that's missing, expired, or rejected), wind spools the batch under `~/.windstream/spools/evals/` and says so: `spooled, not delivered (<reason>)`, pending until the eval spool drain ships (tracked as windstream#943). Non-interactively (CI) there is no "pending": transient failures get a fixed number of synchronous retries and then fail hard, so a CI box is either delivered or failed, never left holding a batch its lifecycle can't flush.

A delivered publish also points forward: at an interactive terminal, if nothing is linked to that family yet, wind follows the success line with the next move: `next: this family isn't linked to an Outcome yet — begin one: wind eval outcome frame <family> …`. Visible, not automatic: it's an offer, printed only after a durable delivery and only when the link read came back clean, so a family that already has an Outcome (or a read that couldn't answer) gets silence rather than a guess. Non-interactively (CI) it doesn't run at all: there's no one there to accept an invitation, so a CI publish pays nothing for it. The publish result is never changed by it either way.

Exit (`publish`): 1 with a usage line for bad arguments; for an unreadable or malformed file, a missing/mixed/malformed family, or a file over the batch limits; when the pipe rejects the batch or any event in it (each failed event is itemized by line); when the acknowledgment doesn't reconcile as durable (reported, and treated as not delivered); and, non-interactively, for auth failures or for transient failures once the retries are exhausted. 2 when the batch spooled instead of delivering (interactive lane only), pending and not yet durable. 0 means durably delivered: Wind Stream acknowledged every event committed.

`wind eval outcome` builds the **Outcome** behind a family you're already publishing: the commitment the evaluation closes. Evals grade outputs; the Outcome is what the work was for, and the two meet at the eval family. A family already flowing through the pipe is a viable place to begin: these verbs make the next move visible from where you already stand, instead of sending you back to the platform to frame something first.

- `wind eval outcome frame <family> [<family>…] --statement <text> --exit-condition <text>`: frame the Outcome retroactively: create it, author its Target, and link every listed eval family to it. Framing is the act that writes the Target, and it carries its full set of families at birth, as peers, when the work spans more than one line.
- `wind eval outcome show <family|outcome-id>`: read the link state: whether this family has an Outcome yet, what it commits to (`Target:` and `Done looks like:`, the exit condition authored at Frame), and, once closed, when it closed and the Evaluation that closed it. A family with nothing linked isn't an error; wind prints the invitation to begin one and exits 0.
- `wind eval outcome next <family|outcome-id> [<family>…] --statement <text> --exit-condition <text>`: feed forward: read the **closed** prior Outcome, print what closed it, then create the next Outcome carrying the inheritance link back to it, linked to the same families the prior had (the whole set carries forward by default; listing families replaces it with exactly those). A prior that isn't closed is refused, not closed for you, and a closed Outcome is never reopened or edited; the next iteration is a new Outcome.

- `--statement <text>`: the Target's authored claim: what this Outcome commits to. Required by `frame` and `next`.
- `--exit-condition <text>`: what has to be true for the Outcome to close. Required by `frame` and `next`: the exit is authored at hypothesis time, even when the Outcome is authored after the fact, so a Target without one is refused by name rather than created half-formed.

**The close is never in the CLI: Outcomes close on the platform.** wind frames and feeds forward; the close belongs to a named human in Wind Stream, and comes back here only as something to read and inherit from. There is no `wind eval outcome close`, and there won't be.

Both writing verbs send **exactly once**. An Outcome is created state, not an appended event, so wind never retries a create: an ambiguous failure names the state to check (`wind eval outcome show <family>`) and tells you not to re-run, because a re-run would create a second Outcome. Reads retry quietly instead; a re-read costs nothing and answers the same. Nothing here spools: an Outcome verb is delivered or refused, never pending, so where `publish` can exit 2 these verbs stay on 0/1.

Outcomes are an entitled feature, and an organization without it gets the surface hidden rather than errored, so wind names it in words instead of leaking a bare 404: `Outcomes aren't enabled for your organization (the 'journeys' entitlement is off).` Your published evals are unaffected.

Exit (`outcome`): 0 when the Outcome was created and linked (`frame`, `next`), when a read returned one (`show`), or when `show` found nothing linked to a family (the read succeeded, and the answer is an invitation). 1 for a usage error or a family that isn't slug-shaped; for a missing `--statement` or `--exit-condition`; for a token that's missing, expired, or rejected (`wind auth login`); for feeding forward from an Outcome that isn't closed, or from a family with nothing to inherit from; for an `outcome-id` that genuinely isn't there; for the entitlement refusal above; and for a read or write that failed, including a create that landed but couldn't be linked, which names the unlinked Outcome's id instead of silently retrying.

## wind proxy

Wind Proxy requires an Enterprise organization with Proxy enabled. Wind verifies the grant before showing help or running a subcommand, including local recording and replay.

```bash
wind proxy init <service> --serve <url> --shadow <url> [--route "GET /path/:id"]… [--window <id>] [--coverage-min <0..1>] [--volume-floor <n>] [--port <n>] [--force]
wind proxy run [--config <path>] [--once] [--record <slug> [--record-max <n>]]
wind proxy record <slug> --from <url> --requests <file> [--out <dir>] [--unsafe] [--generator <text>] [--config <path>] [--force]
wind proxy record <slug> --transport exec --command "<cmd> {input}" --inputs <dir> [--out <dir>] [--media-type <type>] [--timeout-ms <n>] [--generator <text>] [--config <path>] [--force]
wind proxy replay <set-dir | paths-file> [--against <url | "cmd {input}">] [--transport http|exec] [--service <slug>] [--window <id>] [--out <dir>] [--media-type <type>] [--timeout-ms <n>] [--unsafe] [--no-evidence] [--config <path>]
wind proxy push <set-dir> [--config <path>]
wind proxy pull <set-id> --version <set-version-id> --out <dir> [--config <path>]
wind proxy replay --set <set-id> --version <set-version-id> --against <url | "cmd {input}"> [--transport http|exec] [--service <slug>] [--window <id>] [--out <dir>] [--media-type <type>] [--timeout-ms <n>] [--unsafe] [--no-evidence] [--config <path>]
wind proxy replay --divergence <id> --against <url> [--proxy <url>] [--media-type <type>] [--timeout-ms <n>] [--config <path>]
```

`wind proxy` shadows one service behind another so Wind Stream can score how far apart they are, and carries the set that makes the comparison repeatable. `init` registers the service with your organization and writes `wind-proxy.json` with its custody policy. `run` serves the `--serve` upstream unchanged while comparing the `--shadow` upstream off the response path and flushing counters to `/evals`; with `--record <slug>` it also captures what it serves into `<slug>-set/`. `record` captures a service's answers as a set without a proxy in the middle: over `http` it issues a paths file against `--from`; over `exec` it runs `--command` once per file in `--inputs`. `replay` issues a set against `--against` and, where the set carries expectations, compares and counts exactly as `run` does, so the platform sees one kind of window; divergences are written to `<slug>-divergences-set/` and their fixtures placed per custody. A plain paths file is a requests set: `replay` only drives it (the running proxy does the comparing). Replaying a divergences set is reproduction: each entry is issued again and shown side by side, expected against observed, with values, after redaction. `replay --divergence <id>` does the same for one divergence held in a running proxy's memory when the custody mode is `none`.

A set is a directory: `manifest.json` (identity, stage, provenance, transport, entries), `inputs/` (the artifacts entries are about), `expected/` (the recorded answers), and, in a divergences set, `observed/`. Every payload carries a sha256 that `replay` verifies before issuing anything. Transports in this release: `http` and `exec`.

- `--serve <url>`: the upstream callers get answers from.
- `--shadow <url>`: the upstream compared against, never served.
- `--route "GET /p/:id"`: a route template that names a counter (repeatable).
- `--window <id>`: the measurement window id (default `unwindowed-<date>`; for `replay`, overrides the config).
- `--coverage-min <0..1>`: route coverage required before the window can pass (default `0.99`).
- `--volume-floor <n>`: compared calls required before the window can pass.
- `--port <n>`: the port `wind proxy run` listens on (default `8787`).
- `--force`: `init`: re-register over an existing `wind-proxy.json`; `record`: overwrite an existing set directory. Overwriting does not delete payload files a previous recording left behind.
- `--config <path>`: the proxy config file (default `wind-proxy.json`). `record` and `replay` work without one; with one they apply its redaction rules, routes, and custody policy.
- `--once`: serve until the proxy is quiet, flush, then exit.
- `--record <slug>`, `--record-max <n>`: `run`: capture served exchanges into `<slug>-set/`, deduplicated by method and path, capped at `n` entries (default 500).
- `--from <url>`, `--requests <file>`: `record` over http: the truth and the requests to ask it, one per line (`GET /tags/abc` or `/tags/abc`, `#` comments).
- `--transport http|exec`: `record`: default `http`; `replay`: default from the set.
- `--command "<cmd> {input}"`, `--inputs <dir>`: `record` over exec: the command run once per input file; `{input}` is the file's path and `{id}` the entry id.
- `--against <target>`: `replay`: the candidate, a URL or, with `--transport exec`, a command template. Default: the config's `shadow` for a set that carries expectations; the running proxy at the config's `port` for a requests set, which has nothing to compare and is driving.
- `--service <slug>`: `replay`: the service the evidence is filed under (default: the config).
- `--out <dir>`: `record`: the set directory (default `<slug>-set`); `replay`: the divergences set directory (default `<slug>-divergences-set`, overwritten).
- `--media-type <type>`: exec: the media type of the command's stdout (default `application/json`).
- `--timeout-ms <n>`: per-entry timeout (default `30000`).
- `--unsafe`: record and replay methods other than `GET` and `HEAD`.
- `--no-evidence`: `replay`: compare and report locally, post nothing.
- `--set <set-id>`, `--version <set-version-id>`: `replay` and `pull`: one exact version of a set pushed to Wind Stream with `wind proxy push`. There is no `latest`: the version is always named, so a later upload cannot change what you replay. `pull` verifies the manifest and every payload before it writes `--out`. See [proxy.md](proxy.md) for the push, pull, replay walkthrough.
- `--divergence <id>`, `--proxy <url>`: `replay`: reproduce one divergence from the proxy running at `--proxy` (default: the config's port) in the `none` custody mode.
- `--generator <text>`: `record`: the name and version of the system whose answers were recorded.

`replay --divergence` reads one fixture from the running proxy's control endpoint (`/.wind-proxy/divergences/<id>`, loopback only, `none` custody mode only), and requires the running proxy's `wind-proxy.json` because the ring redacts what it holds and the reproduction needs the same rules to compare like with like. Its list endpoint reports `ring_size` as the ring's capacity, not its occupancy. Source-mode flags (`--transport`, `--service`, `--window`, `--out`, `--no-evidence`) have no effect with `--divergence`, and neither does `--media-type`, which only types an exec command's stdout.

Exit (`init`): 1 with a usage line for bad arguments, if `wind-proxy.json` already exists without `--force`, for a token that's missing, expired, or rejected (`wind auth login`), or if the platform refuses the registration or can't be reached; 0 once the service is registered and `wind-proxy.json` is written.

Exit (`run`): 1 if the config is missing or malformed, for a token problem, if the service isn't registered on the platform yet (run `wind proxy init` first), or if `--record`'s set directory already exists; otherwise it serves until `--once`'s quiet point or a shutdown signal, then exits 0, or 2 if the final flush at shutdown could not deliver its evidence (it is spooled for the next run or retained).

Exit (`record`): 1 for bad arguments, an existing set directory without `--force`, an unreadable requests file or inputs directory, a named config that can't be read, or any entry that failed at the transport; 0 once the set is written (entries the truth answered with an error status are recorded as such).

Exit (`replay`): 1 for bad arguments, a set that fails integrity, no target, a token problem when evidence is on or when custody is `windstream` (both need one), or any entry that failed at the transport; 0 when every entry was issued, divergences included; 2 when every entry was issued but the parity evidence could not be delivered.

## wind factory

Factory commands use your signed-in Wind Stream OAuth connection (`wind auth login`) and its selected organization (`wind auth use --organization <id>`). Explicit `WIND_TOKEN` remains supported for automation.

GitHub build entry and managed Factory work (requires an entitled organization and a platform advertising the operation):

```bash
wind factory build acme/app#123 --dry-run
wind factory build acme/app#123 [--base BRANCH] [--branch BRANCH] [--instructions TEXT] [--json]
wind factory build https://github.com/acme/app/pull/456 --instructions 'Address the review'
wind factory build list [--state STATE] [--repo OWNER/REPO] [--limit N] [--json]
wind factory build status <build-id> [--json]
wind factory build resume <build-id> [--json]
wind factory build abort <build-id> [--json]
wind factory build retarget <build-id> --base <branch> [--branch <branch>] [--handoff <id>] [--json]
wind factory review <id>… [--json]
wind factory diff <session-or-build-id> [--candidate-sha256 <sha256>] [--web] [--port <p>] [--out <path>] [--split | --unified] [--json | --patch]
wind factory approve <id>… [--propose | --confirm --input TEXT] [--fallback ID… | --no-fallbacks] [--json]
wind factory revise <id> --message TEXT [--propose | --confirm --input TEXT] [--json]
wind factory accept|close|restart <id>… [--propose | --confirm --input TEXT] [--json]
wind factory signoff <session-id> --candidate-sha256 <sha256> [--branch BRANCH] [--base BRANCH] [--pr NUMBER|URL] [--draft] [--no-dco] [--ai-disclosure] [--no-supersede] [--dry-run] [--json]
wind factory operation <operation> <arguments-json>
```

Build commands print a readable summary by default. Add `--json` to build, status,
resume, abort, retarget, or signoff for the complete, unchanged response object.

The CLI saves a request ID before submission and reuses it for the same source,
intent, identity and environment after a lost response. Use `--request-id <id>`
to explicitly name separate intent. The returned build ID is shared by platform, MCP,
and CLI. Accepted means durably recorded, not that execution has started;
repository readiness and existing owner plan approval still apply. Same-repository
PRs continue from a pinned head; changed heads and unsupported fork continuation
are refused explicitly. No command manufactures owner approval.

`wind factory signoff` supports Wind Stream v2.6.0 human sign-off for local checkouts,
forks, external OSS repositories, DCO `Signed-off-by:`, and local GPG/SSH signing.
It fetches the verified candidate via `run.candidate` (and `/api/sessions/:id/factory/output`
for patches over 256 KB), checks the SHA-256 against `--candidate-sha256`, requires interactive
human confirmation (never `--yes`), commits with provenance trailers (`WS:`, `Factory-Run:`,
`Factory-Attempt:`, `Candidate-SHA256:`), opens or attaches (`--pr`) a pull request, and
records the sign-off idempotently via `run.signoff` (`mode: "local_cli"`).

Embedded repository workflow lane (see [factory.md](factory.md)):


```bash
wind factory install [--into <dir>] [--force]
wind factory intake | dispatch | sweep | gate-sweep | health | charters | selftest
wind factory labels [<owner/repo>]
wind factory gate <pr> | capture <pr> [opened|ready|merged|closed|manual]
wind factory preflight <owner/repo> <pr>
wind factory launch <issue> [<base-branch>] [<custom-agent>]
wind factory triage <run-id>
wind factory brief "<task title>" [<user-id>…] | share <session-id> [<user-id>…]
wind factory brief-ref | base-branch <owner/repo> [<base>] | hold | loop-facts | scores-parse | eligible   (input on stdin)
wind factory no-human <owner/repo> <pr> [--out-json <f>] [--out-md <f>] [--out-ndjson <f>]
wind factory agent-log parse|emit <log> [options…]
wind factory otel init|span-start|span-end|event|flush <job> [args…]
wind factory mcp <method> [<params-json>] | mcp tools/call <tool> [<args-json>]
wind factory scripts [--into <dir>] [--force]
```

`wind factory` is the Wind Stream software factory: a person writes a brief in a Wind Stream session titled `FACTORY: …` (or labels an issue `factory-build` + `sprint-ready`), and the factory does the rest: intake opens the issue, dispatch launches the Copilot cloud agent against the repository's `factory-build` branch, the sweep readies the PR, lifts CI, nudges the agent on a dead session or red CI, and hands a green, gate-OK head to a person with the hold table and the no-human proof, while the gate sweep asks the brief session for a verdict on every unjudged head. A person merges. The guide is [wind factory](factory.md); this section is the verb reference.

`install` writes the repository's triggers (the four thin workflows `.github/workflows/windstream-{intake,gate,ci-triage,launch}.yml`, the Copilot hooks under `.github/hooks/`, the `windstream-issue` / `windstream-pr` agents, `.github/copilot-instructions.md`, `.github/copilot/mcp-servers.json`, the issue template, and the two helpers the hooks fall back to inside the Copilot sandbox, where wind is not on PATH: `scripts/factory/brief-ref.sh`, `scripts/factory/ws-mcp.sh`) into the current git repository (or `--into <dir>`), and adds `.factory/` to its `.gitignore` (the hooks' per-session state). The workflows check out `FACTORY_BASE_BRANCH`, install this wind version from the `windstreamai/wind-cli` release on every run, and call the verbs below, so the mechanics live in wind and move with its version: re-run `install` after upgrading wind to move the pin. A file whose only difference from what this wind ships is the pin is `updated` ("moved the wind pin"; a file written by an earlier wind whose template has since changed is not recognised: windstreamai/wind#332). Any other existing file that differs is kept and reported as `skipped`; `--force` overwrites it, including a file you edited on purpose, such as the triage trigger's `workflows:` list, so after an upgrade move that one file's wind pin by hand. The triggers run only from the default branch's workflow files, so commit them there. No project-scope `.mcp.json` is written: a project `windstream` server shadows the one configured at user scope. An empty `--into` is refused, and a file whose directory is a symlink leading out of the target is a `failed` row (exit 1) while the rest of the set still lands. `install` ends with the once-per-repository steps an admin completes.

Every other verb runs one of the lane's scripts. The scripts ship inside the binary and are unpacked, once per wind version, under `~/.windstream/factory/<version>/scripts/` (`selftest` unpacks the repo-side set beside them under `repo/`, so the guard self-test can reach the hook it tests); the verb execs the script with the current git repository as its working directory (`FACTORY_REPO_ROOT`), so `gh` and `git` see the repository you are in. They need `bash` and `python3` on PATH (macOS, Linux, WSL, or GitHub Actions; a verb refuses up front when either is missing), and the scripts themselves use `gh` (2.88 or later for `launch`), `curl`, and `jq`, and say so when one is absent. On macOS, `intake` and `sweep` also need Homebrew bash (4+) and coreutils (GNU `date`) until windstreamai/wind#330 lands upstream. Everything wind itself says (a refusal, a notice, or a failed self-test) goes to stderr; a verb's stdout is its script's (the hooks parse `brief-ref`'s). The scripts also see `WIND_FACTORY_DIR` and `WIND_FACTORY_VERSION` (where the tree was unpacked, and by which wind). The unpack is repaired only when the bundle changes (a digest marker, written last); a tree edited or damaged by hand is restored by removing `~/.windstream/factory/<version>/` and running any verb, and old versions' directories are never pruned. When the environment carries no `WINDSTREAM_MCP_TOKEN` (or `COPILOT_MCP_WINDSTREAM_TOKEN`), your stored wind token is passed as `WINDSTREAM_MCP_TOKEN`, so `wind auth login` is enough to run a verb by hand; `WINDSTREAM_MCP_URL` is then set to the MCP URL of the host `WIND_HOST` names, unless the environment sets it, so the token goes where every other wind command would send it. A token or URL the environment brings itself (GitHub Actions) is left exactly as given. Verbs marked "input on stdin" read what the scripts pipe to them.

- `intake`: `FACTORY:` sessions whose `Repo:` line matches become issues labelled `factory-build` + `sprint-ready`, one per session; it never launches. `dispatch`: the serialized label dispatcher; claims one eligible issue, launches it, and leaves `factory-building` or `factory-failed`; a no-op until `FACTORY_DISPATCH_ENABLED=true`, and `FACTORY_CANARY_ISSUES` is a strict ordered allow-list.
- `sweep`: the lifecycle, as the factory login (`FACTORY_ASSIGN_TOKEN`), over the pull requests the coding agent opened from this repository (exact login and GitHub's bot flag): ready a finished draft, lift the CI hold (approve the held runs, else an empty commit; never for a head that changes `.github/workflows/` or `.github/actions/` unless `FACTORY_LIFT_WORKFLOW_CHANGES=true`: a person approves that run), nudge a dead session or red CI three times then `factory-stuck`, label `factory-budget` on Copilot's usage limit, and hand a green, gate-OK head to a person once per head: hold table, no-human proof, `factory-ready`, `FACTORY_REVIEWERS`, receipt. `FACTORY_RESUME=true` clears the stops; `FACTORY_SWEEP_DRY_RUN=1` decides and prints, writing nothing.
- `gate-sweep`: a verdict for every open non-draft head of this repository that the factory has not judged (a fork's pull request is never gated); `gate <pr>`: preflight the immutable head, find the brief through an explicit pointer from someone the factory believes (the guide's *Who the factory believes*), attach the diff between the PR's base commit and that head and the touched files, ask the brief session, post the verdict as a comment signed by the factory login (the workflow token only when the factory has no token of its own) and a `windstream-gate` commit status, score it for `/evals`; a BLOCK is posted as `@copilot` and wakes the agent. `preflight <owner/repo> <pr>` is the head check alone (exit 3 for a non-open PR).
- `capture <pr> <event>`: the receipt into the brief session, for a same-repository pull request whose brief pointer the factory accepts; on merge or close also the verdict-quality and loop-outcome facts and the executor trace from the Copilot session log.
- `launch <issue> [base] [agent]`: `gh agent-task create` with the brief pointer the issue carries (the factory's own intake marker, else a visible `Wind Stream session:` line or the issue form's field; never a hidden marker in an issue a person filed) and the base from `base-branch` (argument → `Base branch:` line → `FACTORY_BASE_BRANCH` → default branch) and the custom agent; refuses rather than fall back when the base is not the default branch. `triage <run-id>`: a failed run of the named CI workflow on this repository's own `main`/`release/*` (never a pull request's run or a fork's) becomes a `FACTORY: CI failure` session, an issue, and (when armed) a launch against the failing branch.
- `brief "<title>" [ids…]`: a factory-owned `FACTORY:` session shared with `FACTORY_SHARE_IDS`; `share <session-id> [ids…]`: share a session the factory owns. `labels [<owner/repo>]`: create or update the factory labels. `health`: both credentials (exit 0 connected, 1 expired, 2 unreachable, 3 MCP token unset, 4 degraded). `charters`: the five eval charters as one NDJSON envelope for `wind eval publish`; it reads them from the repository's own `api/evals/charters/` (or `FACTORY_CHARTERS_DIR`), so it is for repositories that author charters. `selftest`: the lane's seventeen self-tests.
- `brief-ref`, `base-branch`, `hold`, `loop-facts`, `scores-parse`, `eligible`, `no-human`, `agent-log`, `otel`, `mcp`: the pure parts the scripts call: the brief-pointer rule, base-branch resolution, the hold (`Checks:` lines against the head's CI), the eval facts, the gate's scores block, dispatch selection, the no-human proof, the Copilot session-log reader, the OTLP emitter, the raw JSON-RPC client.

Variables the scripts read: `WINDSTREAM_MCP_TOKEN`, `FACTORY_ASSIGN_TOKEN` (secrets); `FACTORY_BASE_BRANCH` (the old `FACTORY_RELEASE_BRANCH` is honoured while the new one is unset), `FACTORY_ASSIGN_LOGIN`, `FACTORY_SHARE_IDS`, `FACTORY_MENTION_IDS`, `FACTORY_REVIEWERS`, `FACTORY_DISPATCH_ENABLED`, `FACTORY_DISPATCH_LIMIT` (1), `FACTORY_CANARY_ISSUES`, `FACTORY_RESUME`, `FACTORY_RESUME_NUDGES` (3), `FACTORY_CI_NUDGES` (3), `FACTORY_CI_WORKFLOW` (the CI workflow's `name:`, default `CI`), `FACTORY_LIFT_WORKFLOW_CHANGES`, `FACTORY_SWEEP_DRY_RUN`, `FACTORY_AGENT_LOG_FILE`, `FACTORY_OTEL_DIR`, `FACTORY_CHARTERS_DIR`, `FACTORY_EVAL_OWNER` (the owner named in the no-human eval charter; default the factory login), `WINDSTREAM_OTLP_URL`, `WINDSTREAM_MCP_URL`, `WS_MCP_TIMEOUT`.

Exit: 1 with a usage line for an unknown verb, a wrong argument count, a PR or issue number that is not a number, a repository that is not `owner/repo`, a session id that is not `session-<id>`, or an `agent-log` / `otel` operation the script does not have; 1 (message on stderr) when `bash` or `python3` is missing (a missing `gh`, `curl`, or `jq` surfaces as the script's own exit code), or the scripts cannot be unpacked under `~/.windstream`; for `install` and `scripts`, 1 if any file could not be written (the others still land), else 0. For every scripted verb, the script's own exit code.

## wind attach

Wind Attach requires a REST credential for an Enterprise organization with Attach enabled. Wind checks the grant before reading the files.

```bash
wind attach <file>... [--session <ref>] [--md]
```

`wind attach` uploads images, Markdown plans, plain text, logs, and structured UTF-8 JSON/JSONL artifacts to the Wind Stream session this worktree is bound to. Images (`png`, `jpg`, `jpeg`, `gif`, `webp`) may be up to 20 MiB each. Text and JSON (`md`, `txt`, `log`, `json`, `jsonl`, `ndjson`, `jsonlines`, `jsonc`, `json5`, `geojson`, `jsonld`, `sarif`, `har`) may be up to 1 MiB each and must be UTF-8 without NUL bytes. Filenames and file bytes are preserved; `.md` uses `text/markdown`, `.txt`/`.log` use `text/plain`, `.json`/`.har` use `application/json`, `.jsonl` uses `application/jsonl`, and `.ndjson` uses `application/x-ndjson`. Each accepted file gets an `att-*` reference; wind prints that reference, a markdown link, and the session's URL. The target resolves from the manifest's `ws_session_id`, falling back to `ws_session`, unless `--session` overrides it.

```bash
wind attach context/plans/plan.md diagnostics.log screenshot.png
wind attach notes.txt --session session-abc --md
```

Text uploads are stored as session attachments and are available to the session through their attachment fetch references, without pasting the content. Image thumbnails are generated only for images. For other supported document formats, use Wind Stream's session upload interface.

- `<file>...`: required, one or more; images and text can share a batch. Each is checked independently for type, per-type size limit, existence, non-emptiness, and valid text encoding where applicable.
- `--session <ref>`: attach to a specific session instead of the one bound in `.session-state.json`. Works outside a wind worktree entirely, with no manifest needed.
- `--md`: print only the markdown lines, one per uploaded file, nothing else. For piping straight into a PR body or a retrospective note.

The attachment's system of record is Wind Stream; the `att-*` reference is the durable pointer. The markdown line links to the session, where access to the uploaded file requires Wind Stream authentication. Text requires the server's session-scoped text upload extension. An image-only server rejects text with 400; wind reports the rejection and continues later files. Servers without the upload endpoint return 404.

Exit: 1 with a usage line for bad arguments; for no session bound anywhere (points at `/windstream-connect`, `wind bind`, or `--session`); for no stored token (`wind auth login`); or if any file in the batch failed. Per-file refusals (unsupported extension, over the per-type cap, missing, empty, invalid text) and per-request failures (server error, network error, the server's own oversize/bad-request response, with 413 reported using the server's own byte numbers) are all named without stopping the rest of the batch. A session-level rejection (bad token, session not found, not a contributor on the session) stops the batch outright instead, since retrying the next file against the same broken session is pointless. 0 only when every file in the batch uploaded.

## wind sync

Deliver what is waiting to upload, or see why it is waiting.

```bash
wind sync [--plain]                                         # deliver everything deliverable now; receipt per entry
wind sync status [--json | --plain]                         # list what is waiting, with the next action for each
wind sync <entry> [--session <ref>] [--use-current-host]    # deliver one entry, optionally to a session or host you name
wind sync drop <entry> [--yes]                              # discard one entry (asks first; names it in full)
```

In an interactive terminal, `wind sync` opens a live queue view and starts uploading.
`wind sync status` opens the same view without sending anything. The view shows worktree
names, delivery counts, the upload in progress, and guidance for the selected entry.
Use **↑/↓** to select, **s** to sync all, **r** to retry the selected entry, **b** to
enter a destination session ID or URL, **h** to move a mismatched entry to the current
host, and **d** to discard an entry. Host changes show the old and new hosts and require
**y** to save the change and retry that entry. If no session is connected, the view
asks for its destination first, then confirms and applies both changes together.
Canceling leaves the entry unchanged. Empty or unreadable records offer discard only;
changing their host or session cannot make them deliverable. In the discard dialog,
**Y** is the default: **Enter**, **y**, or **Y** confirms; **n** or **Esc** keeps the entry.
**Esc** cancels a dialog. **q** or **Esc** closes the
view; during delivery it waits for the current sync to finish and release its lock.
The view stays open after sync so you can inspect or resolve remaining entries.
When the saved worktree URL disagrees with its recorded session ID, a same-host URL
can appear as an **unverified** destination suggestion. **b** prefills it for review;
the entry changes only when you submit. Missing, unreadable, unrelated-worktree, and
cross-host manifests do not provide suggestions. New server failures distinguish
**Not found (404)** from **Access denied (403)**; older records without a saved status
show **Session unavailable**.
Use `--plain` to return immediately after the pass. Redirected or piped output uses
the plain format automatically.

Traces, retrospectives, and eval publishes that could not be delivered wait under
`~/.windstream/spools/`. Every session start drains that queue on its own, so `wind sync`
is for the moments the agents cannot handle: a trace from a worktree that was never
connected, a trace over the server's size cap, an expired token you have since renewed.

- `--session <ref>`: deliver `<entry>` to a session other than the one it was recorded
  against. For an entry whose worktree was never connected, or whose session has since
  been deleted.
- `--yes`: with `drop`, skip the confirm and discard immediately.
- `--use-current-host`: with a named entry, explicitly move its saved destination
  host to the current `WIND_HOST` (default `https://app.windstream.ai`) and retry it.
  This affects only that entry and clears multipart state belonging to the old host.
  It can be combined with `--session <ref>` when the destination session must change too.
- `--json`: with `status`, one document (`"schema": "wind.sync.status/1"`) instead of the listing: `entries`, one per queue entry with `id`, `short_id`, `kind`, `state` (`pending`, `held`, or `unreadable`), `reason`, `session_ref` and `worktree` (`null` when unbound), `host`, `size_bytes`, `spooled_at`, `age_seconds`, `attempts`, `last_outcome` and `last_attempt_at` when there was one, `next_action` (the same fixed copy the listing prints, without its arrow), `sidecar_path`, `payload_path`; and `counts` (`waiting`, `pending`, `held`, `unreadable`). An unreadable entry carries only its ids, paths, and next action. An empty queue is `"entries": []` with zero counts.

`wind sync status` shows each entry as **pending** (it will be retried) or **held** with a
reason: `over-cap` (kept locally until the platform can take it in parts), `no-session`
(name one with `--session`), `no-transcript` (the session ended with nothing to send),
`host-mismatch` (belongs to another Wind Stream host; `WIND_HOST=<host> wind sync`
delivers it there, or drop it), `no-access` (the session refused it, a 403; name another with `--session`, or drop it),
`not-found` (the session does not exist on that host, a 404; name another with
`--session`, or drop it), `gated` (eval publish, waiting on a
platform change). An entry whose sidecar cannot be read at all is listed as
**unreadable** with its path: nothing can deliver it, so the listed action is
`wind sync drop <entry>`, and it is counted among the held.

The queue is global: run `wind sync` from any directory, including outside a worktree.
A broken entry does not block later traces or unrelated retrospectives. A local read or
write failure stays visible as `local-error`; `wind trace` gives the diagnosis. Empty
trace records remain held as `no-transcript`, including after a host change. A failed
drain exits `2` and reports the failure instead of claiming the queue is clear.

Only one drain runs at a time on a machine: `wind sync` shares its lock with the drain a
session start spawns and the one that follows a Codex session, so the same retrospective
can never be posted twice. If a drain is already running, `wind sync` says so in one line
and exits `2` without touching the queue; re-run it in a moment. `wind sync status` and
`wind sync drop` take no lock; neither one delivers anything.

`wind sync` and `wind sync <entry>` exit `0` when nothing remains, `2` when something is
still pending or held (including when another drain holds the lock), `1` when refused;
`wind sync status` always exits `0`; `wind sync drop` exits `0` when it discarded, `1`
when refused or declined.

`wind status` prints one line when the queue is non-empty (the whole machine's queue across every
worktree's spool, and the line says so), and `wind down` opens with the queue's state for the
worktree you are closing.

## wind open

```bash
wind open [<id>] [--print]
```

`wind open` opens the Wind Stream session this worktree is attached to in your browser, for when you're beside the session rather than inside it. It resolves the target from the session manifest: the exact URL recorded when the session was bound, or, for a manifest bound before URLs were recorded, the session id plus your Wind Stream host. Either way it echoes the URL it's opening, so even a box where no browser window can appear still shows you the link.

Give it an id and the manifest doesn't matter: `wind open session-…` (or any Wind Stream id, such as `asset-…`, `att-…`, or `outcome-…`) opens `{host}/open/<id>`, the platform's go-link, which redirects to the item's page. wind checks only that the argument is id-*shaped*; the platform is the authority on which kinds have pages, so an id with no page yet gets the platform's honest 404 rather than a guess. Works from any directory, no worktree needed.

- `<id>`: optional. A Wind Stream id in storage form (`<kind>-<nanoid>`). With an id, `wind open` reads nothing locally: no manifest, no binding, no token.

- `--print`: print the bare URL instead of opening a browser, nothing else on the line. For terminals where a browser can't reach you (SSH, CI), or for pasting the link somewhere.

Exit: 1 with a usage line for anything other than one optional id and `--print`, or for an argument that isn't id-shaped; without an id, 1 if there's no session manifest here (run `wind up` or `wind connect` first) or if the manifest has no Wind Stream session bound yet (run `/windstream-connect` in your coding session to attach one). Otherwise 0: with `--print` that means the URL was printed; without it, that the URL was handed to your system's opener (wind can't see whether a window actually appeared).

## wind connect

```bash
wind connect <ws-session-ref> [--url <url>]
```

`wind connect` attaches the current repo to an already-existing Wind Stream session ad hoc, for repos `wind up` didn't set up. It writes the same kind of manifest `wind up` does, just minimal: no release, no branch, just enough for the SessionStart/SessionEnd hooks to know where this session's trace goes. Nothing uploads immediately: `connect` runs mid-session, so the transcript uploads to Wind Stream when the current connected coding-agent session ends.

- `<ws-session-ref>`: required. The Wind Stream session to attach to.
- `--url <url>`: optional. The session's canonical URL, stored alongside the reference.

Exit: 1 with a usage line for bad arguments, if you're not inside a git repo, or if a `.session-state.json` already exists here (`wind connect` never overwrites an existing manifest; a `wind up` session or an earlier `wind connect` already owns that directory). 0 on success.

## wind setup

```bash
wind setup [--binary <absolute path> | --repair-connection] [--connection <id> --organization <id>] [--json]
```

`wind setup` configures the coding agent selected by `wind agent`. After `wind auth login`, it registers the local OAuth MCP bridge using the installed wind binary. The registration contains only connection, organization and deployment references; credentials remain in wind's store. A single-organization connection needs no further choice. Prepared work uses its pinned connection even if the login default has changed. To configure a specific stored connection without changing the default, pass both `--connection <id>`
and `--organization <id>` to setup. These select the approved OAuth bridge without
changing the default connection or rebinding existing work. The organization must
belong to that connection, and an existing worktree pin must match both identifiers.
Without explicit selection, multi-organization prepared work requires
`wind auth use --organization <id>` before setup.

- **Claude Code (the compatibility default):** registers SessionStart/SessionEnd hooks, deploys `windstream-*` slash commands to `~/.claude/commands`, and registers the user-scoped Wind Stream MCP.
- **Codex** registers the Wind Stream MCP and installs `hooks.json` in the active profile (`CODEX_HOME` or `~/.codex`). The shared `$windstream-connect` skill lives in `~/.agents/skills/windstream-connect`. Review the installed hooks in Codex with `/hooks` to grant trust.
- **Antigravity CLI (`agy 1.5.16+`):** deploys a self-contained native plugin under `~/.gemini/config/plugins/windstream/` containing `plugin.json`, an OAuth-only `mcp_config.json` (`wind mcp bridge` with `timeoutSeconds: 360`; never falls back to PAT MCP and writes zero secrets to disk), flat-array `hooks.json` (`agy-session-start` and `agy-stop`), and thin `/windstream` + `/windstream-connect` skill stubs delegating to `wind __internal skill`. Setup never mutates global `~/.gemini/config/`; it performs a read-only check of `~/.gemini/config/mcp_config.json` and warns with `agy mcp remove windstream` if a conflicting global entry exists.

Re-running setup can repair the same bridge's binary location or Claude/Antigravity request timeout. Wind reports an existing conflicting entry with its reason and leaves it in place. For Claude Code, check the scope with `claude mcp get windstream`. To intentionally replace a user-scope entry, run `claude mcp remove windstream -s user && wind setup`. Check local or project entries separately. Codex and Antigravity setup leave Claude Code configuration alone.

### After signing in again with Codex

If `wind auth login` selected a new connection but Codex still uses the previous one, run `wind setup` in the intended profile and directory. Check the profile shown in the prompt. Press Enter to keep the existing registration or answer `y` to verify and update only its connection ID. Removing the server with `codex mcp remove` would discard saved tool approvals.

For the same update without a prompt, use `wind setup --repair-connection`. Keep any explicit `--connection` and `--organization` flags. This operation skips hook, skill and server installation. It works outside a prepared worktree and when the worktree already selects the new connection. Setup uses the active shell's Codex profile even if `wind up` recorded a different profile. To change a worktree binding and its saved profile together, see [wind auth reconnect](#wind-auth).

Both stored connections must identify the same account, issuer, deployment, MCP resource and organization. Wind verifies the selected connection's live identity and discovers MCP tools before writing. It checks the effective registration and file again, then replaces the connection ID in place. Avoid editing the profile during repair. Tool approvals, comments, other profiles, login defaults and worktree bindings stay intact. Restart or resume Codex to load the update.

### Credentials and installation selection

Without an OAuth connection, ordinary Claude and Codex setup retain their PAT flow. Setup reads or prompts for a token and registers the remote MCP (Codex uses an environment-backed bearer). Antigravity CLI plugin MCP requires `wind auth login` and never writes PAT tokens to `~/.gemini/config/plugins/windstream/mcp_config.json`. That path also preserves an existing stdio bridge after OAuth logout. An unusable or missing pinned OAuth connection blocks MCP setup. Unset `WINDSTREAM_API_KEY` and `WIND_TOKEN` for OAuth setup or manage the PAT registration explicitly.

The OAuth readout describes cached credentials, not live authorization. It reports PAT readiness separately because REST commands, lifecycle uploads and `wind up`'s Codex launch preflight still require a PAT. OAuth setup does not open a sign-in browser. Run `wind auth login --token` separately when those PAT-dependent operations are needed.

`--binary <absolute path>` selects which installation the agent should use when a native and a Homebrew copy coexist (find them with `wind doctor --installations`). The path must carry a verified native or Homebrew receipt and be byte-identical to the running build; prefer a stable alias such as `/opt/homebrew/bin/wind` over a versioned Cellar path, and run setup from the intended copy when builds differ. Without `--binary` or a saved selection, a Homebrew-owned wind registers its keg-independent `<prefix>/opt/wind/bin/wind` alias rather than the versioned keg, so hooks and the MCP bridge survive `brew upgrade`; a native wind registers its own path. The choice is saved in `~/.windstream/config.json` before setup repairs the selected agent's hooks and OAuth MCP path, and later setup runs revalidate it, stopping if the file is missing, changes owner, or differs from the running build. Repairs preserve OAuth connection, organization and deployment pins, mixed user hook handlers, and higher Claude timeouts; custom or conflicting registrations still need manual repair. It does not change PATH or uninstall either copy.

### Output and exit status

Ordinary setup prints readiness for Wind Stream, the selected agent, Git and GitHub. `--json` runs setup without prompts and writes a single `wind.setup/1` result. It still performs normal setup work. A repairable conflict looks like this.

```json
{"schema":"wind.setup/1","agent":"codex","hooks_installed":true,"mcp":{"status":"conflict","reason":"connection","config_home":"/home/me/.codex","repair":"available"}}
```

Check `mcp.status` for `registered`, `conflict`, `unregistered`, `blocked` or `failed`. A value of `available` means the local checks passed. Live verification happens only after consent or with `--repair-connection`. A completed update reports `mcp.repair` as `updated`.

Ordinary text setup exits 0 even with readiness warnings or conflicts. With `--json`, setup exits 0 only when `mcp.status` is `registered`. `--repair-connection` exits 0 for a successful update or an already matching entry and 1 on refusal or failure. Invalid arguments and installation selection errors exit 1.

## wind auth

```bash
wind auth login [--no-browser] [--organization <id>]
wind auth status [--connection <id>]
wind auth use [--connection <id>] [--organization <id>]
wind auth reconnect --agent codex [--config-home <path>] [--connection <id>] [--no-browser]
wind auth logout [--connection <id>] [--local]
wind auth <login|status|logout> --token
```

OAuth login uses the deployment selected by `WIND_HOST` and its advertised device flow. The terminal shows a verification address and code; approve access in your browser. `--no-browser` keeps the same journey but lets you open the address on another device. Login requires a human terminal and cancels with Ctrl-C. Unsupported deployments fail discovery without falling back to a pasted credential.

One approved organization is selected automatically for new work. An originally multi-org grant requires an explicit organization ID, even after narrowing to one remaining organization. In a prepared worktree, login pins a non-secret connection/organization reference only when no binding exists. Existing work keeps its binding; `auth use` explicitly changes it after validating current authorization. A new login preserves old grants for existing work; select their connection ID when revoking them.

`status` reports cached identity and expiry information, not a claim of live authorization. The bridge checks live identity before use and renews near expiry. Successful refresh replaces both tokens and the updated 30-day inactivity deadline. If renewal may have been consumed but its result is unknown, wind requires reconnect rather than reusing the old secret. No business operation is automatically replayed.

`reconnect --agent codex` repairs a prepared worktree and its selected Codex OAuth bridge together. It verifies the same Wind Stream account, deployment and organization, then initializes MCP and discovers tools before changing either binding. It reuses an eligible saved connection; `--connection` resolves multiple candidates. When a new grant is needed, a human terminal opens the OAuth journey (`--no-browser` prints the address instead). An agent invocation never waits for browser sign-in. OAuth defaults, other worktrees and other agent configurations remain unchanged.

`wind up` records the selected Codex configuration home and, when readable, its registered OAuth authority. A wrapper such as `config8 wind up v1.1.1 slug-111` therefore retains its `CODEX_HOME` scope in `agent_context`, independently of Wind Stream identity. Reconnect uses that saved scope when a resumed shell has no `CODEX_HOME`. A conflicting environment requires explicit `--config-home`; it never silently falls back to the primary Codex configuration. Legacy manifests use the inherited home (or Codex's default when unset) and gain the saved scope after reconnect. Run the command in the prepared worktree, including from a subdirectory.

A registered Codex OAuth bridge can launch through `wind up` without a separate PAT. Its credentials stay in the bridge's secure store; the launcher does not export an OAuth token to the agent environment. REST and hook operations retain their own credential requirements.

Reconnect changes only the connection argument of an existing Wind OAuth registration, preserving comments, timeouts and other settings. It refuses remote/PAT registrations, project overrides that select a different bridge, custom execution environments, and shared/symlinked config files. An interrupted update retains a non-secret recovery record: rerun the same command to finish it. Success means credentials, tool discovery and local bindings were verified; **restart or resume Codex with the same configuration** to load its tools. Reconnect does not restart a running agent. This command currently supports Codex configurations; it does not repair Claude Code or Antigravity registrations.

`logout` attempts whole-grant revocation and then removes local credentials. It reports an unconfirmed remote outcome and exits 1 if the server cannot confirm revocation. `--local` deliberately removes only local credentials. Other grants and PATs are unaffected.

OAuth credentials use an encrypted file under `~/.windstream/oauth/`, with cross-process locking. macOS protects its encryption key in Keychain, Linux uses Secret Service (`secret-tool`), and Windows uses user-bound DPAPI. Secrets travel to OS helpers through stdin, never command-line arguments. OAuth has no plaintext fallback: unlock or restore the OS credential service if protection is unavailable. Linux headless installations need a usable Secret Service for OAuth; the explicit PAT path retains its existing behavior.

On first access, wind migrates the earlier private plaintext OAuth file under the same lock. It verifies encryption and decryption before atomically replacing the file, preserving connection IDs, organization pins, defaults and uncertain-refresh markers. A failed migration leaves the old file intact and refuses OAuth use. Login checks secure storage before requesting browser approval. After migration, older wind versions cannot read this format; use a version with encrypted OAuth support for every concurrent installation.

The credential location and OS key identity are shared per user and independent of the executable path. Native installer and Homebrew binaries therefore use the same custody and lock; this does not establish that their updater, PATH, hooks or uninstall transitions are fully supported. Moving the file to a different OS user or machine is not a credential migration. Restore the original OS protection key to recover it; a missing key never silently creates replacement authority.

If the original key cannot be recovered, revoke the old grants through Wind Stream's connected-app management, then run `wind auth reset --all --local` to discard the unusable local store before reconnecting. Both flags are required: this removes **all OAuth connections across deployments**, does not revoke server grants, and preserves PAT credentials, OS keys, manifests and MCP registrations. Existing work must be explicitly rebound afterward. The command also recovers from corrupted ciphertext without decrypting it. A corrupted OS key itself still requires repair in the OS credential manager; reset does not overwrite an existing protection key.

**Automation credentials.** For connected commands such as `wind run`, `wind usage`, `wind attach` and `wind sync`, Wind checks `WINDSTREAM_API_KEY` first, then `WIND_TOKEN`, before using the signed-in OAuth connection or a stored personal access token. These environment overrides are temporary. Unset both to use your worktree’s OAuth identity. `wind auth login --token` explicitly selects personal access token login. Wind stops on an OAuth error instead of silently switching credentials.

## wind usage

```bash
wind usage [--window 24h|7d|30d] [--scope organization|me] [--limit <1..50>] [--json]
wind usage fund [--print]
```

`wind usage` reports your Wind Stream account standing, prepaid credit balance, auto-reload status, active in-flight holds, metered usage pulse by surface, and recent settled receipts. It uses Wind Stream's pre-formatted USD amounts directly with no client-side rounding and renders proportional credit and surface-spend bars from exact integer units.

In a human terminal, `wind usage` opens the interactive **Usage & Credits** view (`↑/↓` scroll, `1/2/3` switch `24h`/`7d`/`30d` windows, `s` toggle `organization`/`me` scope for owners and admins, `f` open Billing settings, `r` refresh, `esc` close). Inside an agent session, CI, a pipe, or with `--no-tui`, it prints the inline readout immediately. `--json` always emits the canonical `ws_account` JSON document.

`wind usage fund` opens your organization's Billing dashboard (`/settings/organization/billing` on the active Wind Stream host) in your default browser so you can add prepaid credit or configure auto-reload. Pass `--print` in headless or SSH sessions to print the URL without launching a browser.

Organization owners and admins default to `organization` scope and may pass `--scope me` to inspect only their own activity. Seated members default to `me` scope and see coarse readiness without organization-wide balances. `--window` selects the aggregation window (`24h`, `7d`, or `30d`; default `24h`), and `--limit` (or `--recent`) caps recent settled items (`1..50`; default `10`).

Exit: 0 on success; 1 when not signed in, unauthorized for the requested scope, unable to launch a browser for `fund` without `--print`, or given invalid flags.

## wind mcp

```bash
wind mcp config [--connection <id>] [--organization <id>] [--host <origin>]
wind mcp bridge [--connection <id>] [--organization <id>] [--host <origin>]
```

`config` prints a secret-free local stdio MCP entry containing `command` and `args`. Add that entry to your MCP host's local-server configuration, or use `wind setup` for the selected Claude Code, Codex, or Antigravity CLI integration. It pins the connection, organization and host; it contains no access or refresh credential.

`bridge` runs one stdio-to-Streamable-HTTP connection for the agent session. It uses wind's shared credential provider, keeps stdout exclusively for MCP, adds the pinned organization to tool calls and rejects a conflicting explicit organization. It refuses redirects and does not automatically replay failed requests. An explicit `WINDSTREAM_API_KEY` or `WIND_TOKEN` makes this OAuth bridge refuse, so it cannot silently substitute a stored identity for automation authority. Use the existing PAT MCP transport for that case.

Native remote MCP hosts manage their own OAuth grants; signing into wind does not sign them in. Deployments must advertise the device and identity endpoints before this client can connect. Local tests do not establish hosted or native-client acceptance.

## wind doctor

```bash
wind doctor
wind doctor --installations [--json]
```

`wind doctor` captures a diagnostics bundle for a bug report: platform, whether the token, MCP registration, deployed commands, and hooks are actually present (probed live, not cached), plus Claude Code and git/`gh` readiness. It writes the bundle as JSON to your home directory and prints the same grouped readiness readout `wind setup` does, so you can read the diagnosis without opening the file. Secrets are redacted in the written file, so you can share it freely on a bug report.

For OAuth, doctor reports cached connection selection and inspects the Claude bridge's pinned configuration without changing it. Authorization is checked when the bridge connects; doctor does not claim the stored grant is still authorized. Its PAT status remains a separate REST credential check. **Deprecation note:** `wind doctor` remains Claude-oriented and is a deprecation candidate (not extended for Antigravity CLI). For Codex and Antigravity CLI diagnostics, use `wind setup`, `wind status`, `wind auth status`, and `wind trace` (and `agy plugin validate ~/.gemini/config/plugins/windstream --strict` for the Antigravity plugin).

`wind doctor --installations` runs only the installation inventory: no credential access, network calls, diagnostics bundle, or configuration changes. It distinguishes the running executable from the first executable found on PATH, follows aliases to identify distinct copies, and reports broken candidates. It also checks common native/Homebrew installation locations; it is not an exhaustive filesystem search and cannot inspect shell aliases or functions. `--json` emits one `wind.installations/1` document.

Ownership is reported as native only when a native receipt matches the binary's checksum, or Homebrew when a matching keg receipt supports it. Legacy/manual copies remain `unknown`. Other binaries are never executed to obtain their versions: versions come from receipts, while the running build reports its own version. Detection does not choose an owner, modify PATH, uninstall another copy, or repair agent registrations.

No arguments or flags.

Exit: always 0.

## wind status

```bash
wind status [--json]
```

`wind status` reports readiness of the coding tools wind knows how to launch (Claude Code, Codex, and Antigravity CLI `agy`): whether each is installed, signed in, and its version. Because `agy` does not expose a CLI auth-status probe, `wind status` reports Antigravity CLI honestly as `Installed (<version>) — auth not verifiable from CLI` (and sets `"auth_state": "unverified"` in `--json`). It's distinct from `wind setup`'s readout (wind's own connection to the selected agent: hooks, MCP, command/skill/plugin) and from `wind doctor`'s Claude-oriented diagnostics bundle (a deprecation candidate); `status` is a quick, live probe of the tools themselves.

- `--json`: the same facts as one document instead of the readout, for a script or a coding agent:

  ```json
  {
    "schema": "wind.status/1",
    "invocation": { "mode": "agent-attended", "presentation": "text", "reason": "harness-attended", "harness": "claude-code" },
    "tools": [ { "name": "Claude Code", "installed": true, "signed_in": true, "version": "2.1.286", "ready": true } ],
    "queue": { "scope": "machine", "waiting": 1, "pending": 0, "held": 1, "unreadable": 0 }
  }
  ```

  `invocation` is how wind saw this run (see the global flags above; `forced` appears when `--tui`/`--no-tui` decided it). `queue` counts the upload queue for the whole machine across every worktree's spool, which is what `scope: "machine"` says: on a machine running many sessions, a held count here is not this seat's (the per-worktree view is `wind down`'s opening lines, and `wind sync status --json` carries each entry's `worktree`). When the queue could not be read at all it is `null` and `queue_unresolved: "read-failed"` says so, which is not the same as an empty queue. The `schema` tag names the shape; a changed shape gets a new tag.

Exit: always 0 (1 for an unknown flag).

## wind run

`wind run` is Wind's headless coding agent. Execute tasks autonomously across OpenAI, Anthropic, and Gemini models from scripts, CI, pipelines, or an interactive shell using one Wind Stream sign-in and no separate provider API keys. Connected runs can consume prepaid organization credit. See [wind run](run.md) for the dedicated guide and multi-model workflows.

Each foundation model provider's harness optimizes for its own model family. `wind run` gives you a provider-neutral headless agent so you can compare, contrast, and combine frontier models across workflows:

```bash
# Headless structured audit
wind run -m gpt-6.3-astra -y --json \
  "Audit error handling across src/ and report structured findings"

# Parallel multi-model design panel: compare three specialist lenses
wind run -m gemini-4-neon    --read-only -y --json "Architecture audit for <goal>" &
wind run -m gpt-6.3-astra    --read-only -y --json "Risk & execution audit for <goal>" &
wind run -m claude-fable-5-2 --read-only -y --json "Validation & rigor audit for <goal>" &
wait

# Chained multi-model pass: build with one model, polish or verify with another
wind run -m gpt-6.3-astra    -yq "Implement <spec> and pass the test suite"
wind run -m claude-opus-5-5  --read-only -y "Review recent changes for edge cases and regressions"
```

Explore runnable multi-model recipes (including **The Multi-Model Design Panel**, **Cross-Provider Adversarial Code Review**, **The Builder & The Polisher**, **The Chainsaw & The Lead**, and **Board-Coordinated Parallel Swarms**) in the [Multi-Model Agent Cookbook](https://windstream.dev/cookbook).

Execution controls for headless automation:

- **Model discovery and reasoning effort.** Run `wind run models [--provider <openai|anthropic|gemini>] [--json]` to inspect available OpenAI, Anthropic, and Gemini models, supported reasoning efforts (`low`, `medium`, `high`, `xhigh`, or `none`), and per-1M-token rates. Select any model and optional effort suffix with `-m <model>[-effort]`, such as `-m gemini-4-neon-xhigh`, or pass `--effort <level>`.
- **Workspace scope, worktrees, and sandboxes.** Pass `--read-only` for zero-mutation analysis and reviews, or `--allow-path <glob>` to restrict edits to matching relative paths. With `--worktree` from a Git checkout root with at least one commit, or selected via `-C <root>`, `wind run` works in an isolated checkout, checks the patch against allowed paths, and applies it only on clean success. Pass `--farm` (or `--farm=managed`, with optional `--os <linux|macos|windows|isolate-runtime>`, `--gpu <spec>`, and `--min-vram-gb <n>`) on connected runs to execute agent commands inside a Wind-managed remote sandbox, or `--farm <exec-url>` (with optional `--farm-teardown <url>`) to target an existing [`wind farm serve`](farm.md) endpoint.
- **Policy, budgets, and headless approval.** Govern runs with `--charter <file>`, cap steps with `--max-steps <n>` (defaulting to 20 and supporting up to 100 on connected runs), cap token spend with `--max-tokens`, cap the connected credit reservation in USD with `--max-budget <usd>`, and pass `-y` or `--yes` for headless command approval; `--max-budget-dollars` and `--max-budget-cents` are also accepted. Set `WIND_MODEL` or `WIND_PROVIDER` for environment defaults.
- **Metered settlement, parallel coordination, and receipts.** Connected runs print the credit hold on admission, release unused holds on completion, and print a sealed `Settlement` summary with model and sandbox line items plus account alerts on `stderr`; `-q` keeps `stdout` to the three-line quiet summary and suppresses reservation and settlement chatter. `--json` and `--output-dir <dir>` embed the canonical `airun_…` run ID and Ed25519-signed `run_receipt` for `wind run inspect <run.json>`, and `wind usage` shows your live credit balance and settled `wind-run` history. Coordinate concurrent headless workers over a shared message and path-claim board via `wind run board` with `--board <path> --as <name>`.

```text
wind run "<task>" [-m <model>] [flags]
wind run models [--provider <openai|anthropic|gemini>] [--json]
wind run board [<post|read|claim|release|claims>] [args…]
wind run inspect <run.json> [--json] [-q|--quiet]
```

- Wind generates a fresh AI Gateway session ID for each task. Pass `--session-id` or set `WIND_SESSION_ID` only to retry an active run; reusing a closed run’s ID returns `409 session_conflict`.
- Pass `--byok` with your own provider keys or a custom `--endpoint`, or pass `--offline`, to run without Wind Stream authentication.

**Runtime setup.** Homebrew (`brew install windstreamai/tap/wind` / `brew upgrade wind`) and the native installer (`install.sh`) bundle the [`afc`](https://github.com/windstreamai/afc) `v0.6.2` runtime automatically (`v0.6.2+` required for `xhigh` reasoning effort and live per-turn spend telemetry, `v0.6.1+` minimum for connected runs, and `v0.6.0+` for unmanaged `--worktree`). For manual standalone installs, download `afc-<platform>` from the matching `windstreamai/wind-cli` release into `~/.windstream/bin` or build the [tested v0.6.2 source](https://github.com/windstreamai/afc/tree/45d88d2cf1cd34354cbfd835d8f640c913bb4b9f) with Rust 1.100.1+:

```bash
cargo +stable install --git https://github.com/windstreamai/afc.git --rev 45d88d2cf1cd34354cbfd835d8f640c913bb4b9f afc
```

Package-bundled `afc` takes precedence over older copies in `~/.local/bin` or `PATH`; set `WIND_AFC_BIN` only when you want to point at a custom `v0.6.2+` binary.

Wind looks for each companion at its explicit override (`WIND_AFC_BIN`, `WIND_HOURGLASS_BIN`, `WIND_LOUPE_BIN`, `WIND_TRAIL_BIN` or `WIND_TRI_BIN`), then in the package's bundled `libexec/bin`, `~/.windstream/bin`, `~/.local/bin` and finally on `PATH`. `afc` and `hourglass` ship automatically with Homebrew and the native installer. Install `loupe`, `trail`, and `tri` binaries separately if you use them.

**Run a task in a sandbox.** With `WIND_MODEL` set, use `wind run "Run the tests" --farm` for one connected task. Wind requests a managed sandbox and settles teardown when the task ends. `--farm managed` and `--farm=managed` are equivalent. You can request resources with `--os`, `--gpu` and `--min-vram-gb`. The gateway selects the sandbox provider. On `wind run`, `--provider` selects the model provider. Sandbox charges can apply in addition to model usage.

For an existing execution endpoint, pass `wind run "Run the tests" --farm <exec-url> [--farm-teardown <url>]`. Use HTTPS or loopback HTTP. Command approvals still apply.

## wind farm

Homebrew and the native installer bundle [Hourglass](https://github.com/windstreamai/hourglass/tree/d4ae5f6c9bde1262a2144bfa257d51396ec2e174) `v0.6.0`. For manual installs, place the matching `hourglass-<platform>` release binary in `~/.windstream/bin` as `hourglass`. Use `wind farm --version` to check which companion Wind found, and see [Wind Farm](farm.md) for the dedicated workflow guide.

```bash
wind farm preflight [--local|--managed] [--provider <id>] [--image <img>] [--platform <os/arch>] [--pull never|missing|always] [--egress none|allowlist|full] [--json]
wind farm run [--local|--managed] [--workload <id>] [--idempotency-key <key>] [--input <path[:/workspace/…]>] [--output-dir <dir>] [--max-budget <usd>] [--json] -- <command…>
wind farm reconcile <attempt_id> [--cleanup] [--local|--managed] [--json]
wind farm event <attempt_id> --kind <graded|selected|discarded|held|rejected|promoted|purged> [--data <json>] [--idempotency-key <key>] [--local|--managed] [--json]
wind farm serve | mcp | bench | stats | providers | verify-receipt [hourglass flags…]
wind farm sandbox <create|exec|write-file|read-file|status|drain|destroy> [args…]
wind farm up|create [args…]
wind farm exec <sandbox> [-- <command…>]
wind farm status <sandbox>
wind farm drain <sandbox>
wind farm down|destroy <sandbox>
wind farm diff --bundle <candidate> [--web [--port <p>] | --json | --patch] [--receipt <f>] [--file <path[:line]>]
```

Sandbox, provider, benchmark, and stats commands (`sandbox`, `up`/`create`, `exec`, `status`, `drain`, `down`/`destroy`, `providers`, `bench`, `stats`) run first-party on Wind Stream's Execution Gateway (`https://ai.windstream.ai/v1`) by default using your Wind Stream sign-in (`wind auth login` or `WINDSTREAM_API_KEY`, with `WINDSTREAM_ORG` or `WINDSTREAM_ORGANIZATION_ID` to select an organization). Pass `--local` to use your own Hourglass configuration and provider credentials (`serve`, `mcp`, and `verify-receipt` always run locally). Explicit `--local` preflight and runs never fall through silently to paid managed execution; host image pull policy (`--pull`) and guest network isolation (`--egress`) are independent controls. A custom `--gateway <url>` must match your active Wind Stream or paired AI Gateway origin. Use `wind farm diff --bundle <candidate>` to inspect a portable candidate bundle locally in `loupe` with credentials scrubbed.

### Lifecycle runs, reconciliation, and events

Use `wind farm preflight` to inspect route, Docker socket, cached digest, host vs. image platform, pull policy, and egress (or live managed providers, pricing, and account readiness with `--managed`) before provisioning.

Use `wind farm run` for a single execution that stages `--input` files or stdin (`-:/workspace/...`), runs the guest command, captures outputs, always attempts teardown while preserving both execution and cleanup errors, and records an attempt record and `farm.event.v1` events under `~/.windstream/farm`. Pass `--idempotency-key <key>` to prevent duplicate execution on retries. If a response drops or teardown is unconfirmed, run `wind farm reconcile <attempt_id> [--cleanup]` to verify terminal state and settlement without re-running the workload.

Use `wind farm event <attempt_id> --kind <kind>` to append lightweight, zero-payload host decisions (`graded`, `selected`, `discarded`, `held`, `rejected`, `promoted`, `purged`) correlated to the immutable execution receipt.

### Modal Windows commands

Check `wind farm providers` first. Only use the connected example if the gateway advertises `modal_windows` as available to your organization. You can also request `wind farm up --os windows` to let the gateway choose a compatible provider. The Modal Windows adapter runs commands such as PowerShell. Omit `--image` to use the provider's Windows image. Worker mode, custom images and GPUs are unavailable.

```bash
wind farm up --os windows --provider modal_windows
# Set id to the sandbox_id returned by the create command.
wind farm exec --provider modal_windows "$id" -- powershell.exe -NoProfile -Command "Get-Date"
wind farm down --provider modal_windows "$id"
```

For standalone use, [configure the Modal bridge](https://github.com/windstreamai/hourglass/tree/d4ae5f6c9bde1262a2144bfa257d51396ec2e174/bridges/modal-node#windows-server-2025) with `MODAL_WINDOWS_ENABLED=1` and enable `[providers.modal_windows]` in `hourglass.toml`. Check `wind farm providers --local`, then run `wind farm up --local --os windows --provider modal_windows` (passing `--local` on `exec` and `down` too). Keep the bridge running until teardown.

## wind review

Run a SHA-pinned code review over a separately installed `loupe` companion (`v0.3.0+`), verify a sealed `loupe.receipt.v1` artifact against a PR head SHA, or apply review comments (`--dry-run` by default unless `--execute` is explicit).

```bash
wind review [target] [--bundle <path>] [-m|--model <slug>] [--slice-model <slug>] [--effort low|medium|high|xhigh] [--max-budget <usd>] [--deliberate] [--out <receipt.json>] [--handoff-out <path>] [--json] [--fail-on-block] [--no-grounding] [--context-pack <file>] [--no-keychain] [--fixture | --byok [--provider openai|gemini|anthropic] [--endpoint <url>]]
wind review verify --repo <owner/repo> --pr <number> --sha <head-sha> [--receipt <file>] [--tree-sha <sha>] [--base-sha <sha>] [--json]
wind review apply <receipt.json> --repo <owner/repo> --pr <number> [--sha <head-sha>] [--dry-run | --execute] [--json]
```

`wind review` slices the diff via `loupe slice --json`, executes grounded inference through Wind Stream's AI Gateway (`google/gemini-4-carbon` orchestrator and `google/gemini-4-hydrogen` parallel slice workers by default), validates duplicate-key and slice completeness before sealing via `loupe seal` (with a 1-shot anchor repair retry), and prints an 80/18/2 handoff (`Fix · Decision · Note`) plus signed settlement receipts. Pass `--byok` to call OpenAI, Anthropic, or Gemini directly with your own API key, or `--fixture` for a `$0` zero-LLM offline walkthrough.

## wind diff

Inspect a git diff, GitHub PR URL, or portable candidate bundle locally at `$0` (zero LLM) through a separately installed `loupe` companion (`v0.3.0+`).

```bash
wind diff [target] [--bundle <path>] [--receipt <file>] [--file <path[:line]>] [--split | --unified]
wind diff [target] [--bundle <path>] --web [--receipt <file>] [--port <p>] [--out <dir-or-html>]
wind diff [target] [--bundle <path>] --json | --patch [--out <bundle.json>]
```

Wind scrubs its own credentials from `loupe`'s environment. Pass `--receipt <file>` to overlay findings from a sealed `loupe.receipt.v1` JSON file in the terminal or `--web` HTML viewer.

## wind trail

Capture local workstream steps, inspect JSONL and visual filmstrips, and verify `head_sha`-pinned pull request evidence with a separately installed `trail` binary (`v0.2.1+` / `v0.2.2+`, resolved via `WIND_TRAIL_BIN`, package `libexec/bin/trail`, `~/.windstream/bin/trail`, `~/.local/bin/trail`, and `PATH`).

```text
wind trail [--store-dir <dir>] [--no-keychain] <snapshot|tui|list|view|diff|publish|verify|demo> [args…]
wind trail help <subcommand>
```

Capture files on a clean or dirty working tree with `wind trail snapshot screenshot.png` (the capture verb is `snapshot`, with no `snap` alias). Use `wind trail list` to inspect recorded steps, `wind trail tui` to open the terminal step and diff inspector, `wind trail view --out-dir viewer.html` to export a standalone `<trail-viewer>` filmstrip, or `wind trail demo` for a zero-key offline walkthrough. Use `wind trail help <subcommand>` to see the installed companion's options.

To compare two versions of a JSONL report, capture each version in the same stream and select the step numbers from `list`:

```bash
wind trail --no-keychain snapshot --stream checks report.jsonl --jsonl
# Regenerate report.jsonl, then capture the second version.
wind trail --no-keychain snapshot --stream checks report.jsonl --jsonl
wind trail list --stream checks --jsonl
wind trail diff 1 2 --stream checks --jsonl
```

Wind scrubs `WINDSTREAM_API_KEY` and Wind Stream tokens from the child environment. Trail can still use its own macOS Keychain lookup unless you pass `--no-keychain`. Configure hosted storage separately, for example with `TRAIL_STORE_URL` and `TRAIL_STORE_TOKEN`.

## wind tri

Triage, review, inspect, and apply `repo@sha`-grounded `tri.receipt.v1` tracker receipts with a separately installed `tri` binary (`v0.1.1+`, resolved via `WIND_TRI_BIN`, package `libexec/bin/tri`, `~/.windstream/bin/tri`, `~/.local/bin/tri`, and `PATH`). Use `wind tri demo --json` to inspect a sample receipt offline.

```bash
wind tri triage [SOURCE] [--repo <path>] [--sha <sha>] [--out <receipt.json>] [--attach[=<path>]] [tri flags…]
wind tri review <receipt.json> [--out <receipt.json>] [--attach[=<path>]]
wind tri inspect <target> [tri flags…] [--attach=<path>]
wind tri apply <receipt.json> [--dry-run | --execute] [tri flags…]
wind tri demo [--json]
```

`apply` previews changes (`--dry-run`) unless you pass `--execute`. To upload a receipt after a successful run, use `--attach` in a bound worktree with access to `wind attach`. Omit it to keep the receipt local.
## wind --version

```bash
wind --version
```

Prints the installed version and exits. `-v` and `version` are aliases.

A binary you built yourself (`bun run build`) reports its git state after a `+`, as semver build metadata: `0.4.0+dev.760b7d2`, or `0.4.0+dev.760b7d2.dirty` when the tree had uncommitted changes. Release binaries report the bare version.

Exit: always 0.

## wind --help

```bash
wind --help              # the command index reproduced at the top of this reference
wind <command> --help    # one command's usage and flags
wind help <command>      # same page, help-verb form
```

Bare `wind --help` prints the command index reproduced at the top of this reference; `-h`, `help`, and running `wind` with no arguments at all are aliases. With a command (`wind down --help`, `wind down -h`, `wind help down`, or git-style `wind --help down`), it prints that command's own page: summary, usage grammar, the command's effect (`read`: it leaves nothing behind; `write`: it records, queues, or changes something, with any read-only sub-verbs named, as in `Effect: write (wind sync status: read)`), and flags. The flag wins from any position (`wind up feature --help` shows `up`'s page rather than starting a session), and it is intercepted before the command runs, so `--help` can never trigger the command it's asking about.

Exit: 0, or 1 for help on a command that doesn't exist (`wind help bogus` uses the unknown-command path; a flag-shaped token gets `unknown help topic` instead).

## Plumbing

These are normally run *for* you (wind's own hooks invoke `wind hook`, and the selected agent's connect command or skill runs `wind bind`), though `bind` and `trace` are ordinary commands you can also type yourself (they appear under Additional in the index for that reason; `hook` doesn't). `wind trace` in particular is useful to reach for when you want to see what a run actually did.

- **`wind hook <session-start|session-end|session-end-spool|agy-session-start|agy-stop|drain>`**: invoked by the lifecycle hooks `wind setup` registers. Reads the hook's JSON off stdin; at session start, when the worktree has a manifest, writes the session binding and emits an orientation block to stdout (the manifest contents and two Verify lines for the current branch and working directory) so every agent session starts with its Wind Stream context in view; without a manifest, session start does nothing. Only the manifest fields wind recognizes are relayed, and their values pass the same secret-redaction as wind's traces; anything dropped or unrenderable is called out in the block itself (a count, never the raw content), with the details in `wind trace`. Claude's `session-end` uploads within its hook budget or spools on failure. Codex's internal `session-end-spool` performs no network work: it durably spools, writes a trace-ready marker, and returns within Codex's three-second ceiling; the parent `wind up` process drains the spool after Codex exits. Antigravity's `agy-session-start` and `agy-stop` honor `agy`'s strict JSON stdout contract (always printing valid JSON, `{ injectSteps: ... }` on manifest orientation and `{}` on skip or error, and reading `input.cwd` rather than the plugin directory): `agy-session-start` writes the binding and warms wind's durable local sync server (`~/.windstream/sync-server/`), and `agy-stop` sends a `<250ms` local-only Unix socket notify when a turn completes (`!continuationActive`) so the sync server uploads per turn asynchronously; `wind up` flushes pending worktree entries on exit. Always exits 0 because a lifecycle hook must never crash your coding session, so every internal failure is swallowed rather than surfaced as a nonzero exit. `wind hook --selftest` runs a quick manual check instead (git, manifest, token, API reachability) and prints `[ok]`/`[FAIL]` lines, exiting 1 if a check fails. At session start it also spawns one detached, lock-guarded `wind hook drain` child (spawned automatically, never run manually) that flushes every kind waiting in the home-level spool queues (`~/.windstream/spools/`; [`wind sync`](#wind-sync) is the command form of the same queue). No upload happens inside a hook budget, so a trace post at API scale and a conversation reply at LLM latency both finish without delaying your session.
- **`wind __internal <skill|sync-server>`**: hidden machine-invoked plumbing (omitted from `wind --help`). `wind __internal skill [--connect]` dynamically renders harness-aware, manifest-aware Wind Stream guidance for the `/windstream` and `/windstream-connect` skill stubs (detecting `ANTIGRAVITY_AGENT=1`, prepared worktrees vs bare self-service directories, and exact MCP tool names). `wind __internal sync-server` runs the single-owner durable local sync server daemon (`~/.windstream/sync-server/`, exclusive SQLite lock + Unix domain socket + durable SQLite ledger), auto-started on demand by `agy-session-start` / `agy-stop` / `wind up` and idling out cleanly when no pending work remains.
- **`wind bind <ws_session_id> [--url <url>]`**: run by `/windstream`, `/windstream-connect`, or `$windstream-connect` once it has resolved (or created) the Wind Stream session for this worktree, to persist that id (and optionally its URL) into `.session-state.json`. The ref is normalized at this boundary: `session-<id>` passes through, a pasted session URL has its id extracted, and a bare id gets the prefix; anything else is refused, naming the three shapes, so a ref that can't be read is caught here rather than becoming an upload that silently goes nowhere. What lands in the manifest is always the canonical `session-<id>`. In a feature session it also re-checks the branch name against origin and may print a non-fatal warning (see [Feature sessions](#feature-sessions-feature-and-continue)); the exit code is unaffected either way. Exits 1 with a usage line for bad arguments, or if there's no manifest here yet (run `wind up` first); 0 on success.
- **`wind trace [--run <id>] [--json]`**: inspect wind's own trace output, the events each `wind` invocation logs while it runs. Bare `wind trace` prints the most recent run, pretty-printed; `--run <id>` picks an older one by matching its filename; `--json` prints raw JSON lines instead of the pretty form. Exits 0, or 1 if `--run <id>` matches nothing or an unknown flag is passed.
- **`wind trace brief`**: print the extract of the agent sessions bound to this worktree (Claude Code and Antigravity CLI transcripts): your own messages, Wind Stream and peer turns, and the agent's last message per turn, with terminal escapes stripped. It ends with a footer counting the sessions read and not read (a session with no recorded transcript counts as not read); with nothing bound it says so. Takes no flags. Exits 0, or 1 if given an argument.
