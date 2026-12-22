<!-- BEGIN brew-shared (the same in every app; from Workshop templates/stub.md, do not edit here) -->

# Shared agent rules

The full shared rules live in the owner's private Workshop, not in this repo.
This text is the same in every app of the family and names none of them, so it
stays as it is when an app is renamed or a shared rule changes. This app's own
rules are in `CLAUDE.md`; where they differ from a shared rule they win for this
app, except that safety and approval rules can only be tightened.

## Get the full rules first

- **On the owner's Mac:** run `~/.workshop/bin/workshop context .` before you
  change anything, and read the files it lists for the work at hand. In Claude
  Code the Workshop plugin prints the same list at the start of a session.
- **Without Workshop** (cloud session, fresh clone, another machine): the rules
  below are the minimum and still apply. If the work needs a rule that isn't
  here, such as which database a change belongs to, don't guess: leave that step
  out and report it as a pending action.

## Always

- Work only in this repo; never edit a sibling app as a side effect.
- Stage files by name, never `git add -A` or `git add .`. Never commit
  `graphify-out/`.
- Never print, log, paste or commit a password, token or service key.
- Apps never read each other's data; they hand off by link only.
- Shared packages are pinned to a commit SHA. Never commit a `path:` dependency, or
  a lockfile that has one.
- Local AI models run only through Command Center. Never call one directly.
- Work on a story carries its id in the branch name, the PR and every board
  entry, with your real session id.

## Supabase projects

- Some apps share one database project. Before any push, deploy or SQL, check the
  project ref against this app's `CLAUDE.md` or Workshop. If neither gives you the
  ref, run none of them.
- Use only this app's own schema, plus the shared `core` schema where `CLAUDE.md`
  says so, and name the schema in every client.
- Never run `supabase db push` against a shared project, and never the
  `supabase migration repair --status reverted` it may suggest: that rewrites
  another app's history. If you can't tell whether a project is shared, treat it
  as shared.
- A schema change goes in two places: a migration, and a new file in
  `supabase/bundle/` where the repo has one. Never edit an applied file of either.
- A database built from a dump loses its grants and opens every table and function
  to the public key. Compare the grants for `anon` and `authenticated` with the
  source before anyone uses it.

## No GitHub Actions: local CI, then merge and deploy

- Hosted CI is off. Don't add workflows.
- Merge only with the shared merge script that `workshop context` names, never
  `gh pr merge` or the GitHub button. Merging and deploying need the owner's
  approval; approval to merge is not approval to deploy.
- A behaviour change has a test, and a bug fix has a regression test. Never
  weaken, skip or delete a test to get a pass.
- A red check is a blocker, never "pre-existing". Say where evidence ran: local
  is not hosted, merged is not deployed, an emulator is not a device.

## Latest APKs in Google Drive

- An APK is built from the default branch, on the owner's Mac, and its signature is
  verified before it replaces the old one. The full rules say how for each app.

## Pending user actions

End every job by recording what only the owner can do. Without Workshop: log each
item on the story with `board_log_run` (action `handoff`), the summary starting
`PENDING-ACTION <App>:`, or put the same lines in the PR description under "Not
done / needs owner". Always end the job's final message with a `PENDING-ACTION`
section that repeats each item, says where else it was recorded (or "nowhere
else"), and starts it with `<session-or-run-id>/<reply time, UTC,
YYYYMMDDTHHMMSSZ>#<n>`.

<!-- END brew-shared -->
