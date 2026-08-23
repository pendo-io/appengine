# PRISM.md — sandbox run memory (pendo-io/appengine primary, Novus engagement)

Notes for future PRISM agent runs. No secrets here.

## 2025-12-11 — Engagement layout & app boot

- **All implementation goes in `/workspace/nova`** (engagement standard f6ea1736). This
  repo (appengine) and `/workspace/frontend` are read-only references for how Pendo's
  backend works (pages carry `rules: [{rule}]`, features carry `elementPathRules: string[]`,
  aggregations). The primary PR here carries only PRISM.md; the real PR is opened on the
  nova mount via `submit_secondary_work` with the same branch name.
- **The uploaded env files are Nova's**, despite being placed at `/workspace/repo/api/.env`
  and `/workspace/repo/frontend/.env.local` by the kickoff step. Copy them to
  `/workspace/nova/api/.env` and `/workspace/nova/frontend/.env.local` (both gitignored
  there). They are untracked in this repo — never `git add -A` here.
- **`api/.env` gotchas**: the uploaded file has NO trailing newline — appending a var with
  `>>` merges it into the last line (breaks dotenv silently). Also the API's
  `assertRequiredEnvVars` demands `JIRA_FORGE_APP_ID`, which the upload lacks; a
  placeholder value is fine locally (the hint in `main.ts` says so).
- **PostgreSQL**: Nova's env points at `localhost:5433/projectpink` and the migrations
  REQUIRE PostgreSQL >= 18 (`CanonicalizeNotNullConstraintNames` asserts
  `server_version_num >= 180000`) plus the `vector` extension. Sandbox default is PG 16.
  Working recipe: add the PGDG apt repo, `apt-get install postgresql-18
  postgresql-18-pgvector`, drop the 16 cluster, `pg_createcluster 18 main --port 5433
  --start`, set postgres password, create `projectpink`, `CREATE EXTENSION vector`, then
  `cd nova/api && TZ=UTC yarn migrate` (~30s).
- **Install**: `~/.npmrc` with the pendo jfrog registry token (from engagement standing
  instructions), then `yarn install --ignore-engines` at the nova root (~3 min).
- **Boot**: `cd nova/api && yarn dev` (port 3001, `/health`), `cd nova/frontend && yarn dev`
  (port 3000, returns 307 to /sign-in unauthenticated). API takes ~40s to compile+boot.
- **Evals**: real `setup run` evals take 15–45 min, need a dev Pendo subscription + GitHub
  App and create real PRs/Pendo objects — do NOT launch from the sandbox. Verify eval
  changes offline: `cd nova/evals && yarn typecheck && yarn test`, plus `setup validate`
  and the CLI `--help` surfaces.

## 2025-12-12 — Reviewer feedback on setup evals (run 847b0a4c continuation)

- **The setup eval must BE a real workflow run.** Reviewer rejected deterministic
  stand-ins: no canned artifact exports (`setup score --artifacts-file` was removed), no
  committed Playwright verification specs in `e2e/tests` layered on top of the eval. The
  eval = `novus-evals setup run` → real `POST /setup-workflow` (same rail as new-user
  onboarding) → score artifacts vs ground truth. QA evidence for eval work = terminal
  output/videos, never new committed e2e specs.
- `setup run`/`setup score` now guard that the scored run scanned the ground truth's repo
  (via the run's sanitized `input.repositories`); `evals/scripts/publish-travel-app.sh`
  publishes the checked-in fixture as a standalone repo for the GitHub App.
- **Fixture npm install gotcha**: the root `.gitignore` ignores `.npmrc` everywhere, and the
  engagement's jfrog registry (in `~/.npmrc`) 404s on public packages. Install fixture deps
  with `npm install --registry=https://registry.npmjs.org/` in `evals/fixtures/travel-app`.
  Fixture `vite build` takes ~2s; dev server on :5173.
- The publish script is testable against a local bare repo:
  `git init --bare /tmp/x.git && evals/scripts/publish-travel-app.sh file:///tmp/x.git`.
- The PG-18 + `--ignore-engines` + `TZ=UTC yarn migrate` recipe above still works verbatim
  (~5 min total; API healthy on :3001 ~60s after `yarn dev`).
