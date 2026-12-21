<!-- BEGIN brew-shared (synced from ~/Desktop/code/brewapps/AGENTS.md by sync-agent-rules.sh; do not edit here) -->

# Brew ecosystem — shared agent rules

Rules for every app in the Brew family (GitHub account `kartikjain-dev`; the `bufferbrewlabs` org until 2026-11-18). They apply to
any coding agent — Claude Code, Codex, Cursor, Gemini, Copilot — working in
any Brew repo. App-specific rules live in that repo's own `CLAUDE.md` /
`AGENTS.md` below the shared block; where the two conflict, the app's own
rules win for that app.

Canonical source: `~/Desktop/code/brewapps/AGENTS.md`. Each repo carries a synced
copy between `brew-shared` markers — edit the canonical file, then run
`~/Desktop/code/brewapps/sync-agent-rules.sh`. Never edit the synced block in place.

## Members

Brew apps live under `~/Desktop/code/brewapps/`, one git repo per folder:
BREW, BrewHire, BrewTales, BrewVoyage, Kurio, Synapse, Auri, WealthBrew.
BrewVoyage is an active standalone app, not retired (owner, 2026-12-16); its
trips live in Nook's `voyage` schema.
Former names (treat them as these apps): NeuroBrew → Synapse, BrewWire →
Kurio, BrewSkolar → Synapse (retired), BrewFeed → BREW Blogging (retired,
schema dropped).

Not Brew, whatever older docs say: `craftsman`, `castack`, `WinCtrl`,
`LitmusLLM`. Don't rename those or fold them into Brew docs.

## App boundaries

Before adding a feature, check it belongs to the app you're in:

| App | Owns | Rule |
|---|---|---|
| Kurio | News APIs, RSS, sports, and the daily AI brief with its collector | Pulls from external sources? It goes here |
| BREW (Nook) | Blogging Studio: articles, editor, comments, rubric scoring, notes, Medium stats | Writing and editing your own posts? It goes here |
| Synapse | Courses, deep dives, voiceover, learning progress from a topic or source | The goal is to understand something? It goes here |

Apps hand off to each other by link only (e.g. a Kurio story opens
Synapse's new-course screen with `?topic=`). They never read each other's
schema.

## Naming

- Every app has a one-word product name (e.g. Synapse) and sits under one
  umbrella, Brew: present it as "<Name> · a Brew app", target the `kartikjain-dev`
  account, and build on the shared `brew-packages` (code, theme, icon style).
  Apps are being renamed one at a time; older `<Thing>Brew` names stay until
  their turn. No ad-hoc names: agree a new name before using it.
- Supabase Edge Function slugs are flat across the shared project, so prefix
  them with the app: `kurio-*`, `synapse-*`, `wealthbrew-*`, `core-*`.

## Repo hygiene

- Each folder is its own repo with its own remote and dependencies. `cd` into
  it and treat it as the root; never edit or commit in a sibling app as a
  side effect.
- Stage files by name. No `git add -A` / `git add .`.
- **Link your work to the board.** On a story, log `board_log_run` with
  `correlation_id` set to your own session id (`CLAUDE_CODE_SESSION_ID`), not a
  free-text label, and tag any Command Center task you submit with
  `session:<id>` next to the story tag. This is what lets usage be attributed
  to a story as verified.
- **Never commit `graphify-out/`** — not even as a separate graph commit. If an
  app's own docs say to commit the graph, flag the conflict instead.
- Shared Flutter code lives in `kartikjain-dev/brew-packages`
  (`~/Desktop/code/brewapps/packages`, a pub workspace). Only schema-agnostic
  client code belongs there — HTTP/LLM provider dispatch, Supabase bootstrap,
  auth helpers — never a repository class tied to one app's tables.
- Apps depend on it by **git dep pinned to the commit SHA of a release tag**,
  with the tag in a comment (`ref: 9102a5b… # v0.2.2`), never a committed
  `path:` dep — a fresh clone of one app must build on its own. Not the tag
  name: brew_auth/brew_ui reach brew_core by an in-repo path, which pub records
  as the SHA, and a tag-name ref then counts as a different source and fails
  to resolve. Get the SHA with
  `git ls-remote https://github.com/kartikjain-dev/brew-packages.git 'refs/tags/vX.Y.Z^{}'`.
  To develop against a local checkout, add a git-ignored
  `pubspec_overrides.yaml` pointing at `../packages/<pkg>` — only
  while you're editing the package. It rewrites `pubspec.lock` to a `path:`
  source; never commit the lock in that state. Delete the override, tag a
  brew-packages release, bump `ref`, `pub get`, then commit.

## Engineering efficiency (US-262, Claude Code and Codex)

Applies to every Brew repo and client. Workspace detail: `~/Desktop/code/AGENTS.md`
§Engineering workflow. Existing approvals, reviews and security checks stay in force.

- **Session-to-ticket correlation is mandatory.** Work on a story carries the
  story id in its branch/worktree name and PR, every `board_log_run` entry uses
  your real session id as `correlation_id` (Claude: `CLAUDE_CODE_SESSION_ID`;
  Codex: its own thread id, never a label), and every Command Center task is
  tagged `story:<id>` and `session:<id>`. Child agents, reviews and retries
  repeat the same tags. Never invent a link afterwards.
- **Compact context.** Read the ticket once and reuse a small brief (goal, story,
  repo, head SHA, dirty files, approvals, checks, next action); refresh only
  changed fields. Use the approved repository notes before re-reading the repo.
- **Deterministic first.** Git, status, counts, parsing, CI results, file
  discovery and exact matching are scripts, not model calls.
- **Local models go through Command Center only.** Sanitized input piped to
  `~/Desktop/code/.craftsman/local-task logs|summary|triage|extract` (Qwen 4B
  for logs/summary, 9B for triage/extract; `--public` only for public or
  synthetic input). No credentials or personal data. Check cited lines against
  the source; use real exit codes and test receipts for decisions. Never call
  Ollama or pick a machine yourself; if Command Center is down, do independent
  work and wait.
- **Escalate by need.** Sonnet 5.5 or GPT-6.2 Sol for routine work; Opus 5.5 or
  GPT-6.3 Astra for architecture, security-sensitive changes, hard failures and
  cross-repo reasoning. Respect an explicit model choice. A failed quality
  check escalates one step; it does not loop.
- **One implementer per routine package.** Delegate only independent,
  authorized work; keep a warm session; reviews keep their isolation.
- **Event-driven delivery.** Focused tests while coding; `ci.sh` and `merge.sh`
  in the background with completion events; no polling loops, duplicate watchers
  or duplicate full runs.
- **Evidence-based completion.** Record head, commands, results and remaining
  risk; checkpoint (goal, SHA, dirty files, decisions, next action) at every
  handoff. Acceptance comes from explicit evidence and the owner, never from
  agent text.

## Supabase projects

Brew runs on **two** Supabase projects (both eu-west-1). Nook has its own since
2026-11-16 (`BREW/docs/30-Nook-Project-Move.md`); everything else still shares
the old one.

| Project | Ref | Apps |
|---|---|---|
| **Nook** ("nook") | `lijzebwgdvlywsspxjvv` | BREW (Nook) only: schemas `public`, `core`, `voyage` |
| **Shared** ("brew", was "AI Dashboard") | `torjnuovzvjgmkzokvfw` | Kurio, Synapse, WealthBrew, BrewHire |

Nook's service-role key reaches nothing else, and the other apps' keys reach
nothing of Nook's. Each project has its **own** `core`: a Nook app and a
shared-project app never meet through `core`; they hand off by link only.

On the shared project, apps are isolated by **Postgres schema**:

| Schema | Owner |
|---|---|
| `public` | Synapse's `syn_*` and the `content_*` pipeline (Nook's tables there are retired; docs/30 Phase 7) |
| `core` | cross-app contract layer on that project — app registry, outbox, shared LLM keys/connections. Every app may write its own rows |
| `kurio` | Kurio |
| `hire` | BrewHire |
| `wealth` | WealthBrew |

All of these fail silently if ignored:

- **No app reads another app's schema.** The only crossing point is `core.*`;
  cross-app data travels as a denormalized push into the `core.app_events`
  outbox. Why: `BREW/supabase/migrations-archive/0040_core_schema.sql`.
- **A new schema must be exposed** under dashboard → Project Settings → Data API
  → Exposed schemas (`PGRST106` otherwise). No SQL/CLI equivalent. Procedure:
  `BREW/docs/22-Core-Cutover-Runbook.md` (historical; same dashboard step).
- **Every client names its schema**, service-role clients included —
  service_role bypasses RLS, not PostgREST schema routing.
- **Check the project ref before any push, deploy or SQL.** A command run
  against the wrong project fails quietly or, worse, succeeds. Nook's scripts
  default to `lijzebwgdvlywsspxjvv`; everything else is `torjnuovzvjgmkzokvfw`.
- **`supabase db push` from `BREW` goes to the Nook project only**, and only
  `BREW/supabase/migrations/` (four baseline versions from 2026-11-15/16; the
  old 107 files are in `migrations-archive/`). The **shared** project's ledger
  still lists BREW's old history plus the satellites', so never run `db push`
  against it: a push from any app fails with `LegacyDbPushMissingLocalError`,
  and never run the `migration repair --status reverted` it suggests — that
  rewrites another app's history. Satellites apply migrations via the Supabase
  MCP or SQL editor, then `supabase migration fetch` into a scratch dir and
  copy their own file back into the repo.
- **Fresh installs use bundles, not migrations.** An install onto a new
  Supabase (self-hosting, a standalone app) runs brew-packages'
  `supabase/core/` bundle and then the app's own `supabase/bundle/`, via
  `brew-migrate` (brew-packages `supabase/README.md`). So a schema change goes
  in **two** places: a migration for the live project, and a new
  `supabase/bundle/000N_….sql` (or `supabase/core/000N_….sql` for `core`) for
  fresh installs. Never edit an applied bundle file; brew-migrate refuses it.
- **A bundle built from `supabase db dump` loses grants.** The dump drops
  EXECUTE revokes and the anon/authenticated table grants, so every function
  and table comes back open to the public anon key (found on the Nook project,
  2026-11-16). After building or restoring a database, diff
  `has_function_privilege` / `has_table_privilege` for `anon` and
  `authenticated` against the source, and run the security advisor.
- **Test users:** one `auth.users` row serves every app **on a project** —
  triggers fan signups out to `public.users`, `kurio.users`, `hire.users`.
  Use the shared test account `brew.test01@example.com`; don't create per-app
  test users. It exists on both projects (the Nook copy has the same password
  hash). Its password is in
  `~/Desktop/code/brewapps/.secrets/test-user.env`
  (`BREW_TEST_PASSWORD`, outside every repo). Read it into a variable or env
  file only — never print, echo, log, paste into chat, or commit it. To reset
  it, hash locally and update `auth.users`; don't put the plaintext in SQL.
- **Keys:** apps use `sb_publishable_…` and `sb_secret_…` keys, one pair per
  app where the project allows it, not the legacy anon/service_role JWTs (which
  are being retired; BREW docs/30). A service-role call must never reach a
  log, a chat or a commit.

## No GitHub Actions: local CI, then merge and deploy

GitHub Actions is off for every Brew repo (2026-11-14: no paid CI; the
workflows were removed). CI runs on this Mac instead, through two scripts in
`~/Desktop/code/brewapps/`:

- **`ci.sh <App> <PR#>`** runs the repo's checks on a clean checkout of the
  PR merged into its current base, and posts the result to the PR as the
  `local-ci` commit status (green/red check on GitHub). Checks: the repo's
  `scripts/check.sh` if it has one, else `flutter analyze` + `flutter test`,
  plus `npm ci` and the typecheck/build/test scripts of every Node package
  with a lockfile, and Gradle unit tests for Android-only repos. Also takes a
  branch or SHA (`ci.sh BREW master`), or no arguments inside a repo or
  worktree to test its HEAD (pushed or not; `--no-status` posts nothing).
  The clean checkout ignores untracked and gitignored files, so a pass can't
  depend on local state. Logs: `~/.cache/brew-ci/logs/`.
  Only one heavy run goes at a time on this Mac, across all apps; the others
  wait their turn and then test the base as it is by then. Flutter is skipped
  when a PR changes only files no Flutter test reads (Markdown and images in
  `docs/`, root `*.md`, BREW's `mac-agent/`); Node tests always run.
- **`merge.sh <App> <PR#>...`** is the only way to merge. It re-runs `ci.sh`
  unless that head already passed on top of the base as it is now, merges with
  `gh pr merge --squash --match-head-commit`, and then deploys once, after
  the last PR (`--no-deploy` to skip, `--dry-run` to check only). Don't merge
  with `gh pr merge` or the GitHub button: they skip the gate. Given several
  PRs, it tests them together once and then merges them; if that run fails it
  tests them one by one. One merge per app at a time; the next one waits.
- **One full run per PR, at merge time** (owner decision 2026-12-16: full runs
  were overloading the Mac and blocking sessions):
  - While coding, run only the tests for what you changed, plus
    `flutter analyze`. Run them on the Asus, from the app's checkout or
    worktree: `~/Desktop/code/brewapps/asus-test.sh test/path/x_test.dart`.
    It takes `flutter test`'s arguments, sends uncommitted changes too, and
    uses the Mac by itself when the Asus is off or busy.
  - Don't run the whole suite directly (bare `flutter test`): it skips the
    queue and slows every other run. If you need it, use `ci.sh`.
  - Asking for review needs the focused tests and analyze, not `ci.sh`. Run
    `ci.sh` earlier only for risky changes: shared code, dependencies,
    migrations. Say which tests ran.
  - Merging still needs the full run. `merge.sh` does it; don't run `ci.sh`
    right before it. Merge approved PRs of one app in one `merge.sh` call.
  - Run `ci.sh` and `merge.sh` in the background and carry on with other work.
    Don't poll, sleep or build your own lock around them: they queue.
- Report the real result (pass or the failing step). A red `local-ci` is a
  blocker, never "pre-existing".
- Report evidence by where it ran: local CI is not hosted CI, merged is not
  deployed, deployed is not owner-accepted, an emulator is not a physical
  device, and a `simulated_release` receipt is test evidence only.
- **Tests that come with a change** (US-132):
  - A behaviour change has a test for that behaviour. A bug fix has a
    regression test that fails without the fix. If neither is practical, say
    why in the PR and how you checked it instead.
  - Never weaken, skip or delete a test or assertion, or re-record a baseline,
    just to get a pass. Change one only when the intended behaviour changed or
    the test itself is wrong, and say which and why in the PR. Quarantine a
    flaky test only with a linked story, an owner and an end date, and never
    count it as passed.
  - Before asking for review, give the commit, where the tests ran, and what
    passed, failed, was skipped or was flaky. If the story needs the owner's
    acceptance, say it is still open.
  - Use scripted tests for repeat checks. Drive a browser yourself only to
    explore, to understand a failure the tests can't explain, or for a UX
    review. Pass on a short result and the failing trace, not a full tour.
- **Deploys:** `merge.sh` calls `~/Desktop/code/brewapps/deploy-vercel.sh <App>`
  for apps with a web build (BREW, Kurio, Synapse, WealthBrew, BrewHire;
  `all --if-changed` does every app whose default branch moved). It deploys
  `origin/<default>` from a `git archive` copy, so local branches, uncommitted
  work and untracked files never ship. Report the change as live only after
  it prints `Ready`.
- **Changing these scripts:** `ci.sh`, `merge.sh`, `asus-test.sh`,
  `deploy-vercel.sh`, `sync-agent-rules.sh`, `gitleaks.toml` and
  `asus-ci-setup.md` in `brewapps/` are links into `brewapps/scripts/`, its own
  private repo (`kartikjain-dev/brew-scripts`). An edit is live for every
  session at once, so test it, then commit only your change to `main` there
  and push in the same job. Keep the links, and call the scripts by their
  `brewapps/` paths.
- No preview deploys. Vercel's Git integration is not used (Hobby can't
  connect private org repos).
- Don't add workflows back without the owner's say-so. Possible next steps:
  a launchd watcher that runs `ci.sh` on new PR heads by itself, or a
  self-hosted runner.

## Pending user actions (Notion)

Every job in a Brew app ends by recording that app's pending user actions,
whatever its size. Their home is the app's child page under **Brew Labs ›
Brew Apps Index** in Notion (e.g. "WealthBrew — what's done and what's
left"), but a job doesn't load the Notion connector just for this.

- List anything only the user can do: secrets and API keys, dashboard
  toggles (exposed schemas, OAuth), store/signing steps, device checks,
  decisions. Each item carries the date, the job or story it came from, and
  the reason it is not yet in Notion (e.g. "worker, Notion deferred",
  "Notion unavailable").
- **Where a job records them** (first that works):
  1. On the Mac: append checkbox lines to
     `~/Desktop/code/brewapps/.pending-actions/<App>.md` (one per app,
     outside every repo, so nothing gets committed).
  2. Without that path (a cloud or remote worker) and with a story: log each
     item on the story with `board_log_run` (action `handoff`), the summary
     starting `PENDING-ACTION <App>:`.
  3. With a PR but no board tools: put the same marked lines in the PR
     description under "Not done / needs owner".
  4. **Always, as the durable last resort**: every job's final message (the
     Herder session's last reply, or the scheduled task's run output) ends
     with a `PENDING-ACTION` section repeating each item and saying where
     else it was recorded, or "nowhere else" when there was no story or PR
     or a `board_log_run` call failed. Each item there starts with a stable
     ID unique to that reply: `<session-or-run-id>/<reply time, UTC,
     YYYYMMDDTHHMMSSZ>#<n>` (n = 1, 2, … within that reply), so two replies
     in one session never share an ID.
  - A job that already uses Notion for its own work may update the page
    directly instead, as below.
- **The flush is the owner's**, or a session the owner starts for it.
  - Gather: first copy into the local file every `PENDING-ACTION` item from
    job final messages marked "nowhere else" (the owner reads those; the
    file is then the durable copy), keeping its ID at the start of the line.
    Skip an ID that is already a line in the file or is listed under
    "Acknowledged IDs" at the end of that file: it was copied or handled
    before, so a re-read message can't bring it back. Then collect every **unacknowledged**
    item: lines in the local files, `PENDING-ACTION` run entries without a
    matching acknowledgement on the same story, and PR lines still marked
    `PENDING-ACTION`. There is no "since last flush" cut-off.
  - Push: per app, one Notion call carrying every change: add the items;
    tick or remove done ones after checking the live state (e.g. a SQL query
    for Vault secrets), not from memory. No page yet: create one under Brew
    Apps Index. Not the older "Steps for Live" database. Don't call the
    Notion MCP once per item; each extra call is more to fail and to
    rate-limit.
  - Acknowledge each exact item, and only after its app's Notion call
    succeeded: delete its line from the local file, and if the line had a
    final-message ID, append that ID to the file's "Acknowledged IDs" list
    (never pruned by a flush); log
    `PENDING-ACTION-FLUSHED <App>: <timestamp of the original entry>
    <its first line>` on the story with `board_log_run`; or edit the PR line
    from `PENDING-ACTION` to `PENDING-ACTION-FLUSHED`. If the Notion call or
    an acknowledgement fails, leave the item unacknowledged: it stays
    eligible for the next flush, which skips any item already on the page.
- An item counts as pending until it is on the Notion page, wherever it was
  recorded, and as done only when the live state says so.

## Latest APKs in Google Drive

Every app with an Android build keeps its latest APK in the one `apk` folder
at the top of My Drive. On the Mac that is exactly
`~/Library/CloudStorage/GoogleDrive-<account>/My Drive/apk` (directly under My Drive).
Never write to a nested `apk` folder, an `apk (1)` duplicate or anywhere else.
If the folder is missing, or Drive has made a duplicate, stop and tell the
user; don't create a new one. Whenever a job lands changes on an app's
default branch:

- Build the APK from the default branch (release where it builds, else debug),
  using the file name already in the folder (`<App>-release.apk` /
  `<App>-debug.apk`).
- Check it with `apksigner verify`, then overwrite the old file.
- After a replacement APK passes signature verification, remove stale APKs for
  that same app from that folder (including superseded debug/release variants).
  Keep one latest verified APK per app; never remove another app’s APK.
- Note it on the app's Notion page. Overwriting can change the Drive file id,
  so re-check any Notion link to the file.

<!-- END brew-shared -->
