# WORK_LOG.md — Malickland 2.0 Coordination Ledger
> All agents must append an entry here after any session that makes changes.
> This is the memory layer between agents. Do not delete prior entries.
> Format: ## YYYY-MM-DD — Agent Name

---

## 2026-11-18 — Claude (privacy policy and SMS terms pages)

### Objective
Close the gap where public forms collect phone numbers and SMS consent ("Reply STOP") while `/privacy` and `/terms` returned 404.

### Changes Made
- `app/privacy.html`, `app/terms.html` (new). Served at `/privacy` and `/terms` by the existing static handler. Both carry the brokerage disclosure. Wording is a DRAFT for Phil and broker approval.
- Every consent paragraph that says "Reply STOP" now links to the Privacy Policy and SMS Terms: 6 in `index.html`, 1 in `search.html`.
- Footer links on `index`, `search`, `start`, `listing`, `listings`, `county` and `37-advent`.
- `tests/http-smoke.test.js` has 2 new checks: both pages return 200 with the disclosure and the SMS language, and the consent pages link to them.

### Verification (Truthfulness Rule applies)
- `node tests/http-smoke.test.js` → 16 passed. A first run failed on a case mismatch in my own test, which was fixed.
- `verify-security-fixes` PASSED; `public-assistant-flag` 7/7.
- Rendered `/privacy` and `/terms` in a local dev server (screenshots taken).
- `bash scripts/preflight.sh` NOT run locally (sandbox). CI is the proof.

### Remaining Risks
The legal wording is not lawyer-reviewed. Phil and Sheila must approve it before merge. If analytics are added later, the Cookies section has to change first.

---

## 2026-11-27 — Claude (dev-server load check on every start, follow-up to PR #168)

### Objective
Fix the independent review findings on #168 (review comment: https://github.com/malickland-304/wv-property-intelligence/pull/168#issuecomment-7213539718) and its Sourcery threads. #168 was merged at `6a1c94c` before that review finished. `scripts/dev-server.sh` is local-dev tooling only; nothing is deployed.

### Changes Made
- `scripts/dev-server.sh`:
  - **`better-sqlite3` load check on every start (blocking finding).** #168 ran the check only after an install. A stamped install that later lost its native binding therefore skipped the check, and the server crashed. Now the check runs on every start. If it fails, the stamp is deleted and `npm ci` runs again;
  - **credential-bearing npm URLs are not passed to `npm ci`.** `registry`, `proxy` and `https_proxy` values are skipped when the URL has userinfo in its authority (`scheme://user:pass@host`, pattern `^[A-Za-z][A-Za-z0-9+.-]*://[^/?#]*@`), or a `token`/`auth`/`pass`/`secret`/`key` parameter in its query string. An `@` in the path, query or fragment still passes. The warning names the variable without printing its value, and says to put the credential in `~/.npmrc` as `//<registry-host>/:_authToken=…` (or `:_auth`), not in the URL;
  - the `base_env` comment says plainly that a credentialed `HTTP(S)_PROXY` reaches `npm ci`'s install scripts and the server.
- `WORK_LOG.md`: in the #168 entry, the preflight line now cites the CI `verify` job, and a rollback note was added. This entry was added.

### Verification (Truthfulness Rule applies)
Every run used a fresh `git archive` copy of `1e6207a` at a path containing a space, started from `cwd=/` under `/bin/bash` 3.2. Each used Node 22 (`DEV_NODE`, fnm v22.22.3), an empty `npm_config_cache`, and a poisoned environment (`RESEND_API_KEY`, `INQUIRY_WEBHOOK_URL`/`SECRET`, `npm_config__authToken`). An `npm` wrapper recorded the environment `npm ci` received. CAs were passed as a PEM via `NODE_EXTRA_CA_CERTS`, because Node can't read keychain trust settings in this sandbox.
- **Credentialed URLs:** `npm_config_registry=https://fakeuser:fakepass@…` and `NPM_CONFIG_PROXY=http://fakeuser:fakepass@…` were exported:
  - both were skipped with a warning, and `npm ci` received neither;
  - the fake password appeared on 0 log lines;
  - `npm_config_fetch_retries` still passed;
  - `npm ci` added 174 packages and created `api/.env` (mode 600). Health returned 200, and Gmail, Resend, inquiry forward and auto-reply were all `false`.
- **Stamped install whose native binding is gone** (`node_modules/better-sqlite3/build` moved away, stamp kept):
  - previous version (`6a1c94c`): it skipped the install, and the server crashed with `Could not locate the bindings file`;
  - new: it printed `better-sqlite3 does not load from the existing install; reinstalling`, ran `npm ci` (174 packages), and health returned 200.
- **Plain restart (new):** no reinstall; health 200.
- **Credential patterns under bash 3.2** (after the Sourcery threads on #170):
  - skipped: `https://u:p@reg.example/`, `http://user@proxy:8080`, `https://reg.example/?Access_Token=abc` and `https://reg.example/?apikey=1`;
  - passed: `https://registry.npmjs.org/`, `http://proxy:8080`, `https://host?x=a@b`, `https://host#frag@x`, `https://host/path@scope/`, `https://reg.example/@scope/`, `https://reg.example/?page=2&sort=a` and `https://reg.example/#token=x`.
- **Fresh-copy re-run of `9dc99c1`**, same setup. Exported: `npm_config_registry=https://fakeuser:fakepass@…`, `NPM_CONFIG_PROXY=http://127.0.0.1:9/?token=FAKEQTOKEN` and `npm_config_noproxy=https://host.invalid?x=a@b`:
  - both credentialed values were skipped with the new `~/.npmrc` advice;
  - `npm ci` received `npm_config_noproxy=https://host.invalid?x=a@b`;
  - 0 log lines contained `fakepass` or `FAKEQTOKEN`;
  - `npm ci` added 174 packages, health returned 200, and integrations were all `false`. A restart didn't reinstall, and health returned 200.
- `bash -n` (bash 3.2.57) OK. `node --check` on the 5 AGENTS.md files OK. `node tests/verify-security-fixes.test.js` 60/60 passed.
- `scripts/preflight.sh`: not run locally; the PR's CI `verify` job runs it.

### Security Notes
- **A credentialed `HTTP_PROXY`/`HTTPS_PROXY` (or the lowercase forms) reaches `npm ci`'s dependency install scripts and the server.** These are passed as-is in the shared minimal environment, as they have been since #167. Filtering them would break installs behind an authenticated proxy, so they are left unchanged, and the script comment now says so.
- **A credentialed registry URL in `~/.npmrc` is still exposed.** npm 10 exports `registry=https://user:pass@…` from `~/.npmrc` to lifecycle scripts as `npm_config_registry`. It does not export the per-host `//host/:_authToken`/`:_auth` keys (checked by the reviewer with npm 10.9.8). The warning points to the per-host keys for that reason.

### Remaining Risks
- Each start now spends one extra Node process loading `better-sqlite3` (well under a second).
- A credentialed registry or proxy URL set only in the environment is now ignored. Its credential has to move to a per-host auth key in `~/.npmrc`.
- npm doesn't authenticate through registry query strings, so the query-parameter check only catches values that were never going to work as credentials. It's there to keep them out of install scripts.

### Rollback
`git revert` the merge commit of this PR. Local dev only; nothing is deployed and no data changes.

### Recommended Next Task
Independent re-review on this PR, then Phil runs `scripts/pr-readiness.sh`.

---

## 2026-11-27 — Claude (admin login rate limit never counted failed logins)

### Objective
Repo audit finding: `adminLoginRateLimit` (`api/middleware/rate-limits.js`) uses `skipSuccessfulRequests: true`, which un-counts every response with status < 400. `POST /admin/login` answered a wrong password with **200** (the error page), so failed logins were never counted and the 10-per-15-minutes limit never triggered. Local probe on `main` @ `848cb71`: 14 wrong passwords in a row, all 200, no 429.

### Changes Made
- `api/routes/admin.js` — a wrong password now returns the same error page with status 401, so it counts toward the limit.
- `tests/admin-auth.test.js` — the wrong-password test expects 401 and the error text; a new last test sends wrong passwords until 429 (by the 11th failure) and checks that the right password is then also refused with 429.

### Verification (Truthfulness Rule applies)
- `node tests/admin-auth.test.js` → 8 passed; against the unfixed `admin.js` the two new assertions fail (6 passed, 2 failed).
- `node tests/verify-security-fixes.test.js` → 60/60 passed; `bash scripts/preflight.sh` → PRE-FLIGHT PASSED (both on Node 22.23.5 locally; CI uses Node 24, not run here).

### Security Notes
`scripts/smoke-admin.sh` already treats any status other than 302/200 as a failed login, so a wrong `ADMIN_PASSWORD` there now reports "→ 401". No change to the limiter, session or CSRF code.

### Remaining Risks
The limit is per client IP (`trust proxy` = 1); it is only as good as the proxy's `X-Forwarded-For`. Not deployed: merge is not a deploy.

---

## 2026-11-27 — Claude (#163: readiness script re-reads PR, checks, statuses, reviews, threads and VPS SHA at the end of a run)

### Objective
Close the "stale PR state" gap (Sourcery on #158; Sourcery and Codex on #163): the readiness verdict must not describe a PR state that changed while the script ran.

### Changes Made
- `scripts/pr-readiness.sh` — after the VPS step, re-read and compare:
  - check runs on the head (id, status, conclusion);
  - legacy commit statuses on the head (combined state, each context's state);
  - reviews and review threads (review count, thread total, every unresolved non-outdated thread), via a new `fetch_threads()` used by both reads;
  - the VPS SHA over SSH, when `EXPECT_VPS_SHA` is set and the first read was a valid SHA;
  - last, the PR itself: head SHA, state, draft, mergeable, mergeable_state, base ref and base SHA (so a push during the other re-reads is caught).
  GraphQL responses count as unreadable (UNKNOWN on the first read, blocker on the re-read) when they carry `errors`, a non-numeric review/thread count, fewer thread or review nodes than `totalCount` (up to 100); more than 100 reviews or threads blocks (verify by hand), or a thread without boolean `isResolved`/`isOutdated`. Review ids and states are compared, so a pending review submitted mid-run is caught. A status response without a `statuses` array blocks. The PR fingerprint keeps JSON types (`tojson`), so `true` vs `"true"` is a change.
  Any change blocks with "… changed during this run; run again". A failed or malformed re-read blocks with "could not re-read …" (no `set -e` exit before the verdict). New text from GitHub goes through the `clean` filter.
- `AGENTS.md` — the interim-gate sentence now lists what is re-read.

### Verification (Truthfulness Rule applies)
- `bash -n` OK; `scripts/preflight.sh` PRE-FLIGHT PASSED.
- Stand-in `curl`/`gh` with recorded JSON, each ending in NOT READY with the matching blocker: head moved, base SHA moved, draft flipped, partial or errored GraphQL response, PR re-read returns junk, check run changed, commit status turned failing, new unresolved thread mid-run, new review with no inline comments, pending review submitted mid-run, short thread page (first read and re-read), string `isResolved`, status response without `statuses`, `draft` returned as a string, thread re-read returns junk, VPS SHA moved, VPS re-read fails. Unchanged run with a matching VPS SHA → `READY`, exit 0. Unchanged run adds no re-read blocker.

### Remaining Risks
The verdict still goes stale after the script exits (and between the last re-read and the printed verdict); re-run it immediately before merge and merge with an expected head SHA (AGENTS.md).

---

## 2026-11-27 — Claude (Node 24 production deploy of `d86831a`, run by Phil)

### Objective
Deploy `main` @ `d86831a` (#155: Node 24 runtime and the hardened backup script) to the Hostinger VPS, with a pre-deploy DB backup, a recorded rollback SHA, and production proof. Phil approved the deploy in chat ("deploy d86831a to the VPS") and ran every command himself over SSH. The agent sandbox can't SSH, and the Hostinger API returned 401 "Unauthenticated".

### Changes Made (on the VPS, by Phil)
1. **Checked state before deploying:** src @ `f17d187`; container Node `v20.20.2`. `/etc/cron.d/wv-db-backup` and `backup-db.sh` exist, and `/var/log/wv-db-backup.log` showed nightly `backup ok` (`integrity ok`) on 2026-11-25, 26 and 27.
2. **Rollback SHA and pre-deploy backup:**
   - `f17d187` written to `rollback-sha-2026-11-27.txt`;
   - the old script copied to `backup-db.sh.pre-d86831a`;
   - `./backup-db.sh` → `backup ok file=wv_property-20261127T082252Z.db.gz` (`integrity ok`; properties 2, contacts 4, counties 55).
3. **Deploy:** `git -C src fetch origin && git -C src checkout --detach d86831a…`, then `docker compose build && docker compose up -d`.
   - The image built on `node:24-bookworm-slim`, and `npm ci --omit=dev` reported "found 0 vulnerabilities".
   - The container came up `Up 20 seconds (healthy)`, and `node -v` → `v24.22.3`.
4. **Backup script:** `install -m 700 -o root src/scripts/backup-db.sh backup-db.sh`, then `./backup-db.sh` → `backup ok file=wv_property-20261127T082555Z.db.gz` (`integrity ok`). `backups/` is `drwx------`, and the new `.db.gz` and `.sha256` files are `-rw-------`. This was the first run of the hardened script (exec as `1001:1001`) against the real container.

5. **Accidental rollback, then redeploy (same day):** after step 4 the rollback block was run by mistake, which put production back on `f17d187` (Node 20). The site stayed up, and the hardened backup script stayed installed. Phil then asked to redeploy ("No, redeploy d86831a") and ran:
   - `./backup-db.sh` → `backup ok file=wv_property-20261127T214329Z.db.gz` (`integrity ok`; properties 2, contacts 4, counties 55);
   - `git -C src checkout --detach d86831a…`, then `docker compose build && docker compose up -d`. Every build layer was cached, so this is the same image as the morning build (`image_created=2026-11-27T08:23:49Z`);
   - result: `Up 20 seconds (healthy)`, `node -v` → `v24.22.3`. The rollback file still holds `f17d187`.

### Changes Made (repo, this PR)
- `PROJECT_STATE.md`:
  - **Production deploy, DB backups, Runtime Node version and Dependency advisories rows:** updated to the proven state.
  - **Closed gates:** the Node 24 runtime deploy, the #153 deploy, and the `12d255d` SHA-proof gate (superseded).
  - **Backup gate:** narrowed to the off-host copy plus alerting.
- `WORK_LOG.md`: this entry.

### Verification (Truthfulness Rule applies)
- `EXPECTED_SHA=d86831ad85e7b66aad7fca41bdbf3ea97d2a968b bash scripts/verify-vps-prod.sh`, run by Phil from his Mac after the first deploy **and again after the redeploy** (21:44 UTC) → `VPS production verified` both times:
  - `dns_ip=31.97.58.203`;
  - `remote_sha=d86831a…`;
  - `container=running healthy`;
  - production smoke passed (listings disabled and gated).
- The second proof also showed `image=2d64c675…` (created 08:23:49Z), `container=running healthy` and `/api/config` → `listingsEnabled:false`.
- **Public read-only smoke, run by Claude after the deploy and again after the redeploy** (the second run skipped `/listings` and `/privacy`):
  - `/api/health`, `/api/config`, `/api/properties?limit=2` (DB-backed, so `better-sqlite3` loads on Node 24), `/`, `/37-advent`, `/search` and `/start` → 200;
  - `/admin` and `/listings` → 302;
  - the brokerage disclosure (`Sheila Judy`) is present on `/`, `/37-advent`, `/search` and `/start`;
  - `/privacy` → 404 (expected until #165).
- **NOT run:** a `POST /api/contacts` test lead. It would reach the live intake sheet and need cleanup, and was skipped by choice. The notification path is still unverified (Resend domain not verified).

### Security Notes
- No secrets were printed. The deploy used SSH from Phil's Mac.
- If port 22 was opened in the Hostinger firewall for this deploy, it should be closed again (`web-ssh-only` group).
- Pre-existing backups made by the old script were `-rw-r--r--`, but `backups/` is now 700, so other accounts can't reach them.

### Remaining Risks
- **npm 11.19** warns that `better-sqlite3`'s install scripts are "not yet covered by allowScripts". They still ran this time. If a later npm blocks them by default, image builds would ship without the native driver, so the Dockerfile would then need an explicit approval.
- **Off-host backup copy and backup failure alerting:** still open.
- **Rollback:** rebuild `f17d187` (Node 20 Dockerfile) with `git -C src checkout --detach "$(cat rollback-sha-2026-11-27.txt)"` and then `docker compose build && docker compose up -d`.

### Recommended Next Task
Choose an off-host backup destination. Merge #164 (admin login hardening) after Phil's readiness run. Have Phil and Sheila approve the #165 privacy/terms wording.

```
Done: d86831a (Node 24 + hardened backup) live on the VPS, proven
Verified by: verify-vps-prod.sh (Phil, after the deploy and after the redeploy), node -v v24.22.3, public smoke, backup ok with the new script
Remaining risk: off-host backups; npm allowScripts behaviour in future npm
Next owner: Phil
Next action: off-host backup destination; #164 readiness; #165 wording
Approval needed: none for this docs PR beyond the normal merge
```

---

## 2026-11-27 — Claude (dev-server follow-ups to Codex threads on PR #167)

### Objective
Fix three P2 findings Codex posted on PR #167 about three minutes after it merged. `scripts/dev-server.sh` is local-dev tooling only; nothing is deployed.

### Changes Made
- `scripts/dev-server.sh`:
  - **npm settings for `npm ci` are allowlisted.** Before, every exported `npm_config_*` was passed into the `env -i` install, so a secret such as `npm_config__authToken` reached dependency install scripts. Now only `registry`, `cache`, `cafile`, `strict_ssl`, `proxy`, `https_proxy`, `noproxy`, `prefer_offline` and `fetch_retries` pass, in lowercase or uppercase form. Auth values (`_auth*`, `*token*`, `*password*`) and `ignore_scripts` stay out;
  - **relative `DATABASE_PATH`/`LISTINGS_ROOT` are read with Node's own `.env` rules.** The old `sed` kept an inline `# comment` that `--env-file` strips, so the server got a different path. The value is now read with `util.parseEnv`, the parser behind `--env-file`; Node also strips `#` without a leading space (`./a#b` becomes `./a`). `util.parseEnv` needs Node 20.12+, so the Node 20 floor went from 20.9 to 20.12. 22 and 24 are unchanged;
  - **the install stamp is written only after `better-sqlite3` loads.** `npm ci` can succeed while skipping native builds (for example `ignore-scripts=true` in `~/.npmrc`). Before, the stamp was still written, so later starts never reinstalled. Now the script runs `require('better-sqlite3')(':memory:').close()` after `npm ci`, and on failure exits with a clear message and no stamp.

### Verification (Truthfulness Rule applies)
Every run used a fresh `git archive` copy at a path containing a space, started from `cwd=/` under `/bin/bash` 3.2. Each used Node 22 (`DEV_NODE`, fnm v22.22.3), an empty `npm_config_cache` per run, and a poisoned environment (`RESEND_API_KEY`, `INQUIRY_WEBHOOK_URL`/`SECRET`). `DEV_NODE` pointed at a folder whose `npm` wrapper recorded the environment `npm ci` received. Old = `origin/main` (`1a9f036`, then `d86831a`; `dev-server.sh` is the same in both), new = this branch.
- **Fix 1, npm settings:**
  - old: `npm ci` received `npm_config__authToken` and `npm_config_ignore_scripts`;
  - new: with `npm_config__authToken`, `NPM_CONFIG_PASSWORD` and `npm_config_ignore_scripts` also exported, `npm ci` received only `npm_config_cache`, `npm_config_registry` and `NPM_CONFIG_FETCH_RETRIES`.
- **Fix 2, `DATABASE_PATH=./database/dev.db # local copy` in `api/.env`:**
  - old: the server created `database/dev.db # local copy`;
  - new: the server created `database/dev.db`.
- **Fix 3, install that skipped native builds:**
  - old, `npm_config_ignore_scripts=true`: `npm ci` added 174 packages, the stamp was written, and the server crashed (`Could not locate the bindings file`). The next start without the flag skipped the install and crashed again;
  - new, `ignore-scripts=true` in `~/.npmrc` (the env var no longer gets through): `npm ci` added 174 packages, then the script exited 1 with `better-sqlite3 does not load … Install not recorded`, and no stamp was written.
- **Healthy path, new:** fresh installs with the poisoned environment created `api/.env` (mode 600), and `GET /api/health` returned 200. Startup reported Gmail, Resend, inquiry forward and customer auto-reply all `false`. A restart with the commented `DATABASE_PATH` skipped the install, and health returned 200.
- **Node floor rule:** checked against version strings: 20.9.0 and 20.11.1 rejected; 20.12.0, 20.19.5, 22.0.0 and 24.14.1 accepted; 21.7.0 and 26.0.0 rejected.
- `bash -n` under `/bin/bash` 3.2.57 → OK. `node --check` on the 5 AGENTS.md files → OK. `node tests/verify-security-fixes.test.js` → 60/60 passed.
- `scripts/preflight.sh` → not run locally. The CI job `verify` (`.github/workflows/preflight.yml`, Node 24) runs `./scripts/preflight.sh` and passed on `6a1c94c` (run 45964959631).
- **Sandbox limits seen in testing, not caused by this change:**
  - Node can't read keychain trust settings in this sandbox, so `NODE_USE_SYSTEM_CA` fails. Test runs passed the keychain CAs as a PEM file through `NODE_EXTRA_CA_CERTS`, which the script already allowlists;
  - the sandbox proxy sometimes stalls the `better-sqlite3` prebuilt download (`prebuild-install warn install aborted`). It hit old and new alike, with any npm settings: old failed twice with `npm_config_registry` set, and new failed once with only `npm_config_cache`, then passed.

### Security Notes
Install scripts now see fewer secrets. npm still reads the user's `~/.npmrc` (HOME is passed so the cache and config work), so an auth token kept there is unchanged by this PR.

### Remaining Risks
- Node 20.9–20.11 users now need 20.12+, 22 or 24. Node 20 is past end of life, and production is on Node 24 since #155.
- `proxy`/`https_proxy` values can embed proxy credentials. They pass through as `HTTPS_PROXY` already did.

### Rollback
`git revert` the merge commit of this PR. It touches only `scripts/dev-server.sh` (local dev) and this log; nothing is deployed and no data changes.

### Recommended Next Task
Phil runs `scripts/pr-readiness.sh` on this PR once the independent review threads are answered.

---

## 2026-11-27 — Claude (dev server that sets itself up in any checkout, PR #167)

### Objective
The preview dev server kept failing in new Claude Code sessions. Each session gets a fresh worktree with no `api/node_modules` and no `api/.env` (gitignored), and Homebrew's Node is now 26, which has no prebuilt `better-sqlite3`.

### Changes Made
- `scripts/dev-server.sh` (new):
  - picks Node 24, then 22, then 20.9+ (20.6 added `--env-file`; the locked `sharp` needs 20.9). Candidates are `/usr/local/bin/node`, Homebrew `node@N` under `/opt/homebrew` and `/usr/local`, fnm, nvm, then `PATH`. An invalid `DEV_NODE` override is an error, not a silent fallback;
  - runs `npm ci` with that Node's npm when `api/node_modules` is missing, or the stamp (`api/node_modules/.dev-install-stamp`: Node ABI, platform, arch and a `package-lock.json` hash) differs. The stamp is written only after a successful install;
  - takes a per-checkout lock (in `$TMPDIR`) around setup, so two first starts don't run `npm ci` into the same folder. A stale lock is taken over under a second lock with a PID re-check, so two waiters can't both remove it;
  - creates a mode-600 `api/.env` with random local-only secrets when none exists. It writes a temp file, checks every value is non-empty, then renames it into place, so `api/.env` is never left half written. The temp name `api/.env.tmp.*` is gitignored. An existing `api/.env` is never touched;
  - runs `npm ci` under `env -i` with a minimal environment (including the proxy and CA settings such as `NODE_USE_SYSTEM_CA`, so prebuilt downloads work behind a proxy) plus `npm_config_*`, so dependency install scripts never see integration keys;
  - a relative `DATABASE_PATH` or `LISTINGS_ROOT` in `api/.env` (the `.env.example` value is `./database/...`) still resolves from the repo root, as before; the script passes it as an absolute path;
  - starts `api/server.js` from `api/` with `env -i` and an explicit minimal environment: PATH, HOME, PORT, locale and proxy basics, plus `NODE_ENV=development`. Integration keys exported in the launching shell, or a root `.env`, never reach the server: only `api/.env` configures it.
- `.claude/launch.json`: runs `bash scripts/dev-server.sh` instead of a fixed Node path.

### Verification (Truthfulness Rule applies)
All runs below used a fresh copy of the branch at a path containing a space, started from `cwd=/`. Node 22 (`DEV_NODE`) unless noted.
- `bash -n` → OK.
- **Invalid `DEV_NODE`** (Node 26) → exits 1 with a clear message.
- **First start, poisoned environment:**
  - inherited `NODE_ENV=production`, `INQUIRY_WEBHOOK_URL`/`SECRET`, `RESEND_API_KEY`, `GOOGLE_REFRESH_TOKEN`, and a root `.env` with fake integration values;
  - result: installed, created `api/.env` (600, all 3 secrets non-empty), and `/api/health`, `/`, `/search`, `/37-advent` and `/start` returned 200 on the preset `PORT`;
  - startup reported Gmail, Resend and inquiry forward all **off**, and the request log used dev format (`NODE_ENV` was not production).
- **Two simultaneous starts after forcing a reinstall:** the second waited for the lock, the first ran `npm ci`, and both came up healthy. `api/.env` was unchanged.
- **Restart with the same Node and lockfile:** no reinstall, health 200.
- **AGENTS.md validation on the copy:**
  - `node --check` on all 5 files → OK;
  - `tests/verify-security-fixes.test.js` → 60/60;
  - `scripts/preflight.sh` → PASSED. It ran from a copy whose `mktemp -d` pointed at a sandbox-writable folder; the sandbox blocks the default temp folder.
  - `api/package-lock.json` was byte-identical after `npm ci`.
- **Node 24 (`/usr/local/bin/node` v24.14.1), outside the sandbox:** Phil ran `bash scripts/dev-server.sh` at `6c1bc60` in his own terminal. It picked Node 24, `npm ci` took 3 s, and the server started on :3000. That was the earlier version of the script, and the current version was not re-run on Node 24. Inside the agent sandbox, Node 24's npm can't download the prebuilt (keychain block): a sandbox limit.

### Remaining Risks
- The first start in a fresh checkout needs network access for `npm ci` and takes about 10–30 s.
- Production and CI still run Node 20 until #155 merges, so local dev prefers Node 24 ahead of that change.

---

## 2026-11-18 — Claude (#155 review threads: backup script hardening)

### Changes Made
- `scripts/backup-db.sh`, in three rounds (Sourcery/Codex threads, then the independent review, then two Codex P2 threads on `98c3e83`, fixed 2026-11-27):
  - **Scope comment in the header:** database-level incidents only, because the copies stay on the same VPS. The first round claimed this but the edit had been dropped; the independent review caught it.
  - **One run at a time:** `flock` on the backup folder itself (root-owned, 700), not on a file in the world-writable `/run/lock`. The container temp file sits next to the database and its name includes the PID.
  - **Database path:**
    - read with a `docker inspect` template that prints only `DATABASE_PATH`, so no other container env (secrets) reaches the shell;
    - fails if a pinned `DB_PATH` differs;
    - fails instead of guessing when the container sets none.
  - **Backup folder:** refuses a symlinked or foreign-owned folder and forces it to 700. Files are set to 600.
  - **Checksum:** written to a `mktemp` file and renamed into place.
  - **Failures:** an EXIT trap removes leftover temp files and logs a single timestamped `backup FAILED` line for any failure, including steps that fail through `set -e`.
  - The install line now uses `install -m 700 -o root` and says to reinstall after deploys.
  - **Round 3 (Codex P2 threads `PRRT_kwDORme_NM65GYx4` and `PRRT_kwDORme_NM65GYyH`, confirmed by the independent review session):**
    - the `DB_PATH` mismatch failure now logs a fixed message without either path, because `DATABASE_PATH` is on the never-print list in `AGENTS.md` and the message goes to `/var/log/wv-db-backup.log`;
    - both `docker exec` calls (the node backup and the cleanup `rm -f`) run as `-u 1001:1001` (`appuser:appgroup`, `api/Dockerfile`). Before, they ran as container root while writing a temp file with a predictable name into the data folder, which `appuser` owns; a symlink planted there could have pointed a root write anywhere in the container;
    - found while re-running the dry runs: the cleanup removed only the temp `.db`. The copy inherits WAL mode, so opening it read-only for the integrity check leaves `-wal` and `-shm` side files, and every run would have left two files in the data folder. Cleanup now removes all three.
- `DECISIONS.md`:
  - 2026-09-30: acknowledges the existing in-app daily backup (`api/db.js`): same volume, not integrity-checked;
  - Node 24 entry: `sharp` 0.35.x.
- `PROJECT_STATE.md`: the backup gate now says to copy the merged script over the cron copy and run it once. A deploy does not update the cron copy.
- `WORK_LOG.md`: restored the closing fence and separator that my `f7e9715` merge dropped. The fence count is now even (8).

### Verification (Truthfulness Rule applies)
- `bash -n` → OK.
- Dry runs on macOS, with shims for docker, flock, `stat -c` and sha256sum:
  - success: folder 700, `.db.gz` and `.sha256` 600, one `backup ok` line;
  - mismatched `DB_PATH` → exit 1, one FAILED line;
  - no `DATABASE_PATH` → exit 1;
  - integrity_check failure → exit 1, one FAILED line, no files left;
  - symlinked folder → exit 1 (first round).
- Round 3 (2026-11-27, macOS arm64, Node v24.14.1, shims for docker, flock, `stat -c` and sha256sum; the docker shim runs the script's real better-sqlite3 code against a WAL-mode fixture DB and records every call):
  - `bash -n` → OK;
  - success → exit 0, one `backup ok` line, folder 700, `.db.gz` and `.sha256` 600, `shasum -c` OK, both `docker exec` calls carry `-u 1001:1001`, no temp files left;
  - pinned `DB_PATH` that matches → exit 0;
  - mismatched `DB_PATH` → exit 1, one FAILED line with no path in it;
  - no `DATABASE_PATH` → exit 1;
  - integrity_check failure → exit 1, one FAILED line, no new backup files, no temp files left (before this round: `-wal` and `-shm` were left);
  - symlinked folder → exit 1, nothing written through the link.
- NOT run on Linux or against a real container, so `-u 1001:1001` reading `/workspace/api/node_modules` and writing next to the database is inferred from `api/Dockerfile` and `api/docker-entrypoint.sh` (the app itself runs as 1001), not observed. Run it once by hand on the VPS after installing it, as in the PROJECT_STATE gate.

---

## 2026-11-15 — Claude (Node 24 + backup script onto main)

### Objective
Bring two finished changes onto `main` that never reached it. PR #146 (nightly backup script, commit `64b5bc6`) and PR #147 (Node 24 LTS, commit `f5ba8bb`) were merged into the PR #145 branch (`docs/record-vps-deploy-b22a119`) instead of `main`, and #145 was never merged. On `origin/main` @ `673bfbe` the Dockerfile and CI were still on Node 20 and `scripts/backup-db.sh` did not exist. Branch `chore/node-24-and-backup-script`, cut from `origin/main` @ `673bfbe`. Supersedes PR #145.

### Changes Made
- `api/Dockerfile` — both stages `node:20-bookworm-slim` → `node:24-bookworm-slim`.
- `.github/workflows/nodejs-ci.yml`, `.github/workflows/preflight.yml` — `node-version: 20.x` → `24.x`.
- `README.md`, `AGENTS.md`, `ARCHITECTURE.md`, `CONTEXT.md`, `PROJECT_STATE.md` — "Node.js 20" → "Node.js 24" where it names the runtime.
- `scripts/backup-db.sh` — added, byte-for-byte from `64b5bc6` (mode 755).
- `DECISIONS.md` — the three 2026-09-30 entries from `64b5bc6` (nightly backup; sharp LGPL accepted; Express/VPS stays primary), each with a "Recorded on `main`" note, plus a new 2026-11-15 entry for the Node 24 move (problem, decision, reasoning, alternatives, migration impact, rollback, files).
- `PROJECT_STATE.md` — added a `DB backups` row and a `Runtime Node version` row, and two open gates (Node 24 runtime deploy; nightly backup health + off-host copy). `main`'s `12d255d` deploy record was kept as is.
- Not carried over: the `PROJECT_STATE.md` / `WORK_LOG.md` / `TASKS.md` text from `51c2ef8`, `64b5bc6` and `f5ba8bb`. It describes `b22a119` as the live, verified deploy, which `main` has since replaced with the claimed `12d255d` deploy. The 2026-09-30 work-log entries stay readable on the `docs/record-vps-deploy-b22a119` branch.
- No application code, dependency or lockfile change.

### Other Node pins checked on `main`
- `.github/workflows/docker-upload-e2e.yml`: no Node pin; it builds `api/Dockerfile`, so it follows. Not changed.
- `.github/workflows/codeql.yml`, `codescan.yml`, `api-docs-consistency.yml`: no Node version pin. `compose.yml`: builds `api/Dockerfile`.
- No `.nvmrc`, `.node-version` or `.tool-versions`. No `engines` field in `api/package.json`.

### Verification (Truthfulness Rule applies)
All run in this session on **Node v24.14.1, npm 11.11.0, macOS arm64** (not Linux, not Docker).
- Command: `cd api && npm ci` → Result: PASSED (173 packages; lockfile unchanged).
- Command: `require('better-sqlite3')` + in-memory query, `require('sharp')` → Result: PASSED (better-sqlite3 12.8.0, sharp 0.35.4 / libvips 8.18.6 load on Node 24).
- Command: `npm ls express better-sqlite3 csrf-csrf` → Result: PASSED.
- Command: `node --check` on `server.js`, `db.js`, `middleware/auth.js`, `routes/admin.js`, `routes/api.js`, `routes/documents.js`, `routes/public.js` → Result: PASSED.
- Command: `node tests/verify-security-fixes.test.js` → Result: PASSED (60 passed, 0 failed).
- Command: every other file in `tests/` (`admin-document-review` 9, `chat-assistant` 14, `document-registry` 28, `inquiry-forward` 12, `public-assistant-flag` 7, `upload-e2e`, `ai-generator-routing`, `email`, `lead-notifications`) → Result: PASSED (exit 0).
- Command: `node tests/http-smoke.test.js` → Result: FAILED 1 of 14 inside the `.claude/worktrees/...` checkout (`GET /search` → 500, Express `sendFile` refuses a dot-directory path); PASSED 14 of 14 from a copy of the same tree at a path with no dot-directory. Environment artifact, not a Node 24 result.
- Command: `bash scripts/preflight.sh` → Result: NOT RUN as a script (the sandbox blocks macOS `mktemp -d`). Its steps were run one by one, the test steps from the non-dot copy: dependency check, syntax checks, the five test steps, then server start with a temp DB, `/api/health` 200, property API 200, property page 200, `/api/chat` 200 with a `reply` field → all PASSED.
- Command: `bash -n scripts/backup-db.sh` → Result: PASSED (syntax only; the script was not executed, it needs the production container).
- NOT RUN: anything inside `node:24-bookworm-slim` (Docker daemon not reachable in this session); Linux x64; `docker build -f api/Dockerfile`. The `Docker upload e2e` and `Preflight` CI jobs on the PR cover the image build and Linux. The 2026-09-30 container results in `f5ba8bb` are a prior session's claim, not re-run here.
- NOT RUN: any VPS or production check.

### Security Notes
- No secrets read or printed. No VPS access. No production data touched.
- `npm audit` (run here, same lockfile as `main`) reports 10 advisories: 1 critical (`proxy-addr`), 5 high (`body-parser`, `brace-expansion`, `compression`, `multer`, `sharp`), 4 moderate. These exist on `main` today and are not caused or changed by this PR. They need their own dependency PR.

### Remaining Risks
- The live VPS still runs the Node 20 image. After this merges, the next manual deploy of `main` rebuilds the image on Node 24 whatever else it ships; treat that deploy as a runtime upgrade (backup, rollback SHA, `node -v` check).
- Node 24 was verified here on macOS arm64 only. Linux x64 proof is the CI run on the PR.
- The nightly backup install on the VPS was reported on 2026-09-30 and has not been re-checked. Backups are still on the same server.

### Recommended Next Task
Codex: verify the PR (checks, threads, merge state, head SHA). Phil: merge, then close PR #145 as superseded. Separate PR: dependency advisories above.

```
Done: Node 24 pins, backup script, 3 carried decisions + Node 24 decision on one branch off main
Verified by: npm ci, node --check, 60/60 security tests, all tests/ files, preflight steps by hand on Node v24.14.1 (macOS arm64)
Remaining risk: no Docker/Linux run locally; VPS still Node 20; backup cron unverified
Next owner: Codex (PR readiness), then Phil (merge)
Next action: wait for CI on the PR; Codex gatekeeper check
Approval needed: Phil to merge; Phil to approve any deploy (not requested here)
```

---

## 2026-11-18 — Claude (admin login hardening)

### Objective
Close two small admin-auth weak points found in the 2026-11-18 product review.

### Changes Made
- `api/middleware/auth.js` — new `safeEqual()` (SHA-256 both sides, then `crypto.timingSafeEqual`). `requireApiKey` uses it instead of `!==`.
- `api/routes/admin.js` — `POST /admin/login` compares with `safeEqual` and calls `req.session.regenerate()` before setting `admin`, so a session id planted before login is never the one that becomes authenticated (session fixation).
- `tests/admin-auth.test.js` (new) — real HTTP on a temp DB: wrong password, correct login, new session id on login with the old id retired, API key right/wrong/different length. Added to `scripts/preflight.sh`.

### Verification (Truthfulness Rule applies)
- `node --check` on server.js, middleware/auth.js, routes/{admin,api,public}.js → PASSED
- `node tests/admin-auth.test.js` → 5 passed. Break-it: with `regenerate` removed, the session-id test fails (4/1); restored.
- `admin-document-review` 9/9, `http-smoke` 14/14, `upload-e2e` 5 PASS, `verify-security-fixes` PASSED (Node 22 locally).
- `bash scripts/preflight.sh` itself NOT run locally (sandbox); CI preflight is the proof.

### Security Notes
No new dependencies, env changes or schema changes.

**Correction (independent review, same day):** I first wrote that "regeneration does not break forms". That was wrong. CSRF tokens are bound to `req.sessionID`, and `csrf-csrf` `generateToken` throws by default when the browser still holds a `csrf_token` cookie hashed for a different session id. So:
- logging in again after visiting `/admin` returned **403 on `/admin`**. That was a regression from `regenerate()`.
- logout then login already returned 403 on `main`, from the same cause.

Fix: `csrfToken()` in `api/middleware/auth.js` now calls `req.csrfToken(false, false)`, so a stale cookie is replaced instead of throwing. `doubleCsrfProtection` re-defines `req.csrfToken` on every admin request, which is why the arguments are passed there and not in a wrapper in `server.js`. POST validation is unchanged.

`safeEqual` no longer hashes. CodeQL flagged SHA-256 of a password, a false positive here but noise. It now does a length check plus `timingSafeEqual`; only the secret's length can be inferred from timing.

**Follow-up verification:**
- `admin-auth` 7/7. The 2 new cookie-jar tests (re-login, and logout then login, each keeping both cookies) fail without the fix (5 passed, 2 failed).
- `admin-document-review` 9/9, `upload-e2e` PASS, `verify-security-fixes` PASSED, `http-smoke` 14/14 from a path with no dot-directory.

### Remaining Risks
Single shared admin password, no 2FA. An IP allowlist or basic auth for `/admin` at Traefik would be the next layer (VPS config, Phil).

### Recommended Next Task
Privacy policy and SMS terms pages (wording needs Phil/broker approval).

---

## 2026-11-16 — Claude (dependency advisories)

### Objective
Clear the `npm audit` advisories for `api/` on `main` (`673bfbe`) using lockfile-only updates that stay inside the ranges already in `api/package.json`. Anything that needs a `package.json` change goes to Phil.

### Changes Made
- `api/package-lock.json` — `npm update compression multer body-parser proxy-addr qs ip-address minimatch brace-expansion` (npm `update` does not save to `package.json`). Resolved versions: compression 1.8.1→1.8.2 (adds `destroy` 1.2.0), multer 2.4.0→2.5.0, body-parser 2.3.0→2.4.0 (pulls content-type 2.1.0, iconv-lite 0.7.3), proxy-addr 2.0.7→2.0.8, qs 6.16.0→6.17.1, ip-address 10.7.2→10.7.6, minimatch 10.2.5→10.2.6, brace-expansion 5.0.8→5.0.13.
- `api/package.json` — unchanged.
- `PROJECT_STATE.md` — "Dependency advisories" row updated with the new lockfile versions and the two items left open.

### Advisory inventory (before)
| Package | Installed | Patched | Direct? | In existing range? |
|---|---|---|---|---|
| proxy-addr (critical) | 2.0.7 | 2.0.8 | no (express `^2.0.7`) | yes |
| body-parser (high) | 2.3.0 | 2.4.0 | no (express `^2.2.1`) | yes |
| brace-expansion (high) | 5.0.8 | 5.0.12+ | no (minimatch `^5.0.5`, dev) | yes |
| compression (high) | 1.8.1 | 1.8.2 | yes `^1.8.1` | yes |
| multer (high) | 2.4.0 | 2.5.0 | yes `^2.4.0` | yes |
| sharp (high) | 0.35.4 | 0.35.5 | yes, exact pin `0.35.4` | **no** (Phil) |
| ip-address (moderate) | 10.7.2 | 10.7.4+ | no (express-rate-limit `^10.2.0`) | yes |
| minimatch (moderate) | 10.2.5 | 11.0.1 | no (nodemon `^10.2.1`, dev) | **no** |
| nodemon (moderate, via minimatch) | 3.1.14 | n/a | yes, dev | n/a |
| qs (moderate) | 6.16.0 | >6.16.0 | no (express `^6.14.0`) | yes |

### Verification (Truthfulness Rule applies)
Runtime: Node v22.22.3 / npm 10.9.8 on macOS arm64. No Node 20 was available locally (CI and the Dockerfile use Node 20), so Node 20 is NOT verified here; CI covers it.
- `npm audit` before → 10 (1 critical, 5 high, 4 moderate). After → 3 (0 critical, 1 high, 2 moderate). `npm audit --omit=dev` after → 1 high (sharp).
- `cd api && npm ci` → PASSED (lockfile installs cleanly).
- `node --check` server.js, db.js, middleware/auth.js, routes/admin.js, routes/api.js, routes/public.js, routes/documents.js → PASSED.
- `node tests/verify-security-fixes.test.js` → PASSED.
- Every file in `tests/`: admin-document-review 9/9, ai-generator-routing 18/18, chat-assistant 14/14, document-registry 28/28, email 10/10, inquiry-forward 12/12, lead-notifications 6/6, public-assistant-flag 7/7, upload-e2e PASSED (sharp 0.35.4), verify-security-fixes PASSED. http-smoke: 13/14 in the `.claude/worktrees` path (known `GET /search` dot-directory failure), 14/14 from a copy at a path with no dot-directory.
- `scripts/preflight.sh` NOT run as a script (macOS sandbox blocks `mktemp -d`); its steps run one by one: `npm ls express better-sqlite3 csrf-csrf` OK, syntax checks OK, the four test steps OK, startup smoke from the no-dot copy: `/api/health` 200, `/api/properties/advent-dr-lot-hampshire-wv` 200, `/properties/advent-dr-lot-hampshire-wv` 200, `POST /api/chat` 200 with `reply`. (Inside the worktree path the public property page returned 500, the same dot-directory problem as `/search`.)

### Security Notes
No application code changed. No secrets touched. No deploy, no VPS access.

### Remaining Risks
- sharp GHSA-wq5f-xc86-pv6w (high, production dependency) stays open until Phil approves moving the exact pin `0.35.4` → `0.35.5` in `api/package.json`.
- minimatch GHSA-g3hv-75wg-m249 (moderate) stays open on the dev-only `nodemon` path; not in the Docker image (`npm ci --omit=dev`).
- The 5 GitHub Dependabot alerts were not read one by one (no alert API in this session); the only open Dependabot PR is #150 (proxy-addr), covered here.

### Recommended Next Task
Phil decides on the sharp pin; Codex verifies the PR (checks, threads, head SHA). After merge, a deploy is still manual and Phil's call.

### Update (same day) — sharp pin moved, Phil approved
Phil: "go ahead and fix and or review anything you found". This was the item left for him in this PR.
- `api/package.json` — `"sharp": "0.35.4"` → `"sharp": "0.35.5"` (still an exact pin; same `engines.node >=20.9.0`). Lockfile refreshed with `npm update sharp` (not `npm install <pkg>`): `sharp` and its `@img/sharp-*` platform packages changed (0.35.5; libvips binaries 1.3.4, libvips 8.18.7), plus one more entry: `tslib` 2.8.1 → 2.9.1, optional, pulled in only by sharp's wasm32 build via `@emnapi/runtime`, so not installed on the Linux/macOS builds. (Corrected after the independent review: the first version of this line said no other entry moved. That check compared package-name lines and missed a version-only change. Re-checked by comparing every lockfile entry's version: `tslib` is the only unlisted one.)
- `npm audit` → 2 moderate (`minimatch` via dev-only `nodemon`), 0 high, 0 critical. `npm audit --omit=dev` → **0**.
- `npm ci` OK; `node --check` list OK; every test passes. upload-e2e 5/5 with `sharp=0.35.5`. http-smoke 14/14 from a no-dot copy (13/14 in the worktree path, the known dot-directory issue). Preflight startup smoke from the copy: health, property API, property page, `POST /api/chat` all 200.
- Still open: `minimatch` via `nodemon` (dev-only, not in the image). The only clean option is downgrading nodemon to 3.1.11; not applied (see the PR).
- Codex is unavailable; readiness goes through the interim gate (PR #158).

## 2026-11-15 — Claude (audit of PR #154 and the repo on GitHub)

### Objective
Phil asked for an audit of PR #154 and of the repository on GitHub while he was away. Read-only except for the test and comment changes below, which stay on the PR #154 branch.

### Changes Made
- `tests/inquiry-outbox.test.js` — two review gaps closed (Sourcery, PR #154). New check: the outbox INSERT is forced to fail with a TEMP trigger after the lead INSERT has run, and the lead and its mirrored contact must roll back. The `/api/contacts` check no longer kicks the worker itself: delivery must come from the route's own kick. It also checks that a failed outbox insert returns 500 and stores no contact. 19 checks (was 18).
- `api/services/inquiryOutbox.js` — header comment only: states what "delivered" means (see Findings 1). No behaviour change.
- 2026-11-16, Phil-approved follow-up: `api/services/inquiryForward.js` `TIMEOUT_MS` 5 s → 30 s. The draft n8n change (unpublished draft `d62f0d6b`, made in a side session) answers only after the Leads row is written, which can take longer than 5 s. With 5 s, a filed lead would time out and be retried; safe because n8n skips repeats, but every slow send would log a false failure. Delivery runs in the outbox worker, never in the visitor's request, so the form is not slowed. The 2-minute claim lease (`LEASE_MS`) is still 4× the timeout. New check in `tests/inquiry-outbox.test.js` (20 checks) asserts timeout ≥ 30 s and lease ≥ 2× timeout; it fails when the timeout is put back to 5 s. **Order: deploy this before publishing the n8n draft.**

### Findings (verified in this session)
1. **"Delivered" means accepted by n8n, not filed in the sheet.** Read from the live workflow "Inquiry intake (all brands)" (active version): the webhook node uses respond-on-receipt, so n8n returns 200 before it reads Config or writes the Leads row. The outbox therefore covers n8n down / slow / inactive / wrong secret. It does not cover a failure inside the workflow, and it does not cover `pause_switch` ON (n8n answers 200 and logs "paused; inquiry not processed"). Those leads stay in the site DB only. Fix belongs in n8n (answer after the Leads row is written); not changed here.
2. **Replay assumption confirmed.** The workflow derives its lead id from `submission_id` and skips an id it has already filed ("replay_ignored"), so outbox retries do not create second rows or drafts. A repeat from the same contact and brand inside the dedupe window updates the existing row and creates no second draft.
3. **PR #154 review threads:** 4 open (Sourcery), Codex review: no findings. Two were test gaps (fixed above). Two are declined for this PR: delivered-row pruning (about 1 KB per lead; production held 3 contacts on 2026-09-30) and a client idempotency key (needs a form change and a schema column; n8n already de-duplicates repeats).
4. **PR #145 is stranded and carries real work.** PRs #146 (nightly backup script, three DECISIONS entries) and #147 (Node 24 LTS) were merged into the #145 branch, not `main`. #145 never merged and now conflicts with `main` (`PROJECT_STATE.md`, `WORK_LOG.md`). `origin/main` @ `673bfbe` still has `node:20-bookworm-slim` in `api/Dockerfile`, Node 20 in both CI workflows, and no `scripts/backup-db.sh`.
5. **PR #150 (proxy-addr 2.0.8, GHSA-jqcg-44mw-7w3h, rated critical) has been open since 2026-10-16**, checks green, mergeable. The advisory needs a trusted proxy *subnet* written as short-prefix IPv4-mapped IPv6; this app sets `trust proxy` to `1` (hop count) in `api/server.js`, so that path is not reachable here. Still worth merging to clear the alert.
6. PR #153: checks green, 6 of 6 threads resolved, merge state clean; waiting on Phil.
7. `.github/dependabot.yml` only covers `devcontainers`. npm and GitHub Actions get security PRs only, no version updates.
8. Branches: `claude/update-in-vscode` is fully merged; five older unmerged branches look like squash-merge leftovers (not verified one by one). No open issues.

### Verification (Truthfulness Rule applies)
- `node tests/inquiry-outbox.test.js` → 19 passed, 0 failed (run 5 times).
- Mutation checks: with the route kick removed, the `/api/contacts` check fails; with the enqueue moved outside the `insertLead` transaction, the new rollback check fails. Code restored after each.
- `node --check` on the touched files, `verify-security-fixes` 60/60, `inquiry-forward` 14/14, `lead-notifications` 8/8 → PASSED.
- NOT run: `scripts/preflight.sh` locally (sandbox blocks `mktemp`; CI runs it). NOT checked: Dependabot / code-scanning alert pages, the VPS, real delivery to n8n.

### Security Notes
- No secrets read or printed. The n8n workflow was read, not changed.

### Remaining Risks
- Finding 1: a lead accepted by n8n but not written to the sheet is marked delivered and not retried.
- Finding 4: production and `main` are on Node 20, which the repo's own notes list as end-of-life since 2026-04-30.

### Recommended Next Task
Rescue the Node 24 and backup-script commits from PR #145 into a fresh PR on `main`; then decide the n8n respond-after-write change.

```
Done: PR #154 audit; two test gaps closed; repo-level findings recorded
Verified by: outbox tests 19/19, two mutation checks, security and forward suites
Remaining risk: n8n answers before filing; main still on Node 20; #150 unmerged
Next owner: Phil
Next action: merge #153, then #154; decide on #145 rescue, #150, n8n change
Approval needed: Phil (merges, deploy, any n8n change)
```

---

## 2026-11-15 — Claude (durable outbox for the n8n lead forward)

### Objective
A failed copy of a website lead to the n8n inquiry intake was never retried (fire-and-forget), so a lead could be saved on the site but never reach Phil's intake sheet. Flagged by an external audit and by Sourcery/Codex on PR #153, where it was deliberately deferred to its own PR. Built on `origin/fix/lead-forms-drafts-only` @ `94e27c7` (PR #153, not yet merged at build time).

### Changes Made
- `api/db.js` — idempotent `migrateInquiryOutbox()` (`CREATE TABLE/INDEX IF NOT EXISTS`): `inquiry_outbox` (id, submission_id UNIQUE, payload JSON, status pending/delivered/failed with CHECK, attempts, next_attempt_at, last_error_class, created_at, delivered_at) + `(status, next_attempt_at)` index. Additive only; no existing table touched. The webhook secret is never stored.
- `api/services/inquiryForward.js` — new `deliverInquiryPayload()`: one send of a pre-built payload, classified as delivered / retryable (network, timeout, 429, 5xx, other 4xx) / permanent (400, 401, 403). Keeps https-only and `redirect: 'error'`. `forwardInquiry()` now delegates to it (same behaviour).
- `api/services/inquiryOutbox.js` (new) — `enqueueInquiry()` (`INSERT OR IGNORE`, so a submission_id is never queued twice), `processInquiryOutbox()` (compare-and-set claim, exponential backoff 30 s → 6 h cap with equal jitter, `failed` after a permanent error or 20 attempts ≈ 3 days), in-process worker with `kick()` and non-overlapping passes. Logs carry outbox id / submission_id / error class only — no PII, no secret.
- `api/routes/api.js` (POST `/api/contacts`) and `api/routes/leads.js` (`insertLead`/`handleLeadCapture`) — the outbox row is written in the SAME transaction as the contact/lead, keeping `malickland-contact-<id>` / `malickland-lead-<lead_id>`; the worker is kicked right after so the normal case still delivers immediately. Only queued when the forward is configured (same as before).
- `api/server.js` — startup log `[Startup] Inquiry outbox: N pending, M failed` (+ WARN when failed > 0); worker started in the `listen` callback (idles while unconfigured).
- `tests/inquiry-outbox.test.js` (new, 18 checks, temp SQLite + injected fetch, no external network) and `scripts/preflight.sh` now runs it plus the existing `tests/inquiry-forward.test.js` (which CI was not running).

### Verification (Truthfulness Rule applies)
- `cd api && npm ci` (with a temp npm cache; sandbox cannot write `~/.npm`) → PASSED.
- `node --check` server.js, db.js, middleware/auth.js, routes/admin.js, routes/api.js, routes/public.js, routes/leads.js, services/inquiryForward.js, services/inquiryOutbox.js → PASSED.
- `node tests/verify-security-fixes.test.js` → 60/60 PASSED.
- `node tests/inquiry-outbox.test.js` → 18/18 PASSED. `tests/inquiry-forward.test.js` 14/14, `tests/lead-notifications.test.js` 8/8 PASSED.
- Preflight test steps run one by one: public-assistant-flag 7/7, upload-e2e PASS, document-registry 28/28, admin-document-review 9/9, http-smoke 14/14 (run from a copy outside `.claude/`; inside the worktree `/search` returns 500 because Express `sendFile` refuses the `.claude` dot-directory in the path — the untouched base commit behaves identically there and passes 14/14 from the same outside copy).
- Local boot: `/api/health` 200 and the new outbox startup line printed.
- `bash scripts/preflight.sh` itself → NOT RUN locally (sandbox blocks macOS `mktemp -d`); CI `preflight` job is the proof.
- Real delivery to n8n → NOT TESTED (no network to n8n from tests by design).

### Security Notes
No new dependencies. Secret read from env at send time only; never in the DB or logs. Payload (customer PII) lives in the same SQLite file as the existing `contacts`/`leads` rows, not in logs. https-only and no-redirect rules unchanged.

### Remaining Risks
- Rows parked as `failed` need a person: see the startup WARN, then re-queue with `UPDATE inquiry_outbox SET status='pending', attempts=0, next_attempt_at=strftime('%Y-%m-%dT%H:%M:%fZ','now') WHERE id=<id>;` after fixing the cause (e.g. a rotated secret).
- Leads captured before this deploy that failed to forward are not back-filled.
- Delivered rows are kept (no pruning yet); volume is tiny.

### Recommended Next Task
Phil: review and merge PR #153 first, then this PR; deploy both together (manual, VPS). After deploy, confirm `[Startup] Inquiry outbox: 0 pending, 0 failed` in the container log and send one test lead.

---

## 2026-11-16 — Claude (wiki sync after #159)

### Objective
Phil asked to check the auto-merged PRs (#153, #157, #159). Code on `main` @ `32b41d8` checked out clean (tree equals the tested #159 head; CI 6/6 green; every test passes). `/docs-lint` found the one wiki page stale because #159 changed `api/routes/public.js`.

### Changes Made
- `docs/operations/dependency-maintenance.md` — dot-directory trap rewritten as the rule that keeps #159's fix (`res.sendFile` with `{ root: APP_DIR }`), citations moved to `api/routes/public.js:50/182/210`, `verified_at` → `32b41d8`.
- `.claude/scripts/docs-lint.py` — extensionless citations (`Dockerfile`, ...) need a directory or `:line`; bare names in prose were reported as missing files.
- `docs/log.md` — sync entry.

### Verification (Truthfulness Rule applies)
- `python3 .claude/scripts/docs-lint.py --root .` → page not stale, no false "cited file not found" notes; the 10 governance-file findings remain (expected, documented).
- Throwaway repo: `Dockerfile:9` in a 1-line file still reported; a bare `` `Dockerfile` `` in prose no longer is.
- No code change; code tests not re-run for this PR (main's suite was run at `32b41d8`: all pass).

### Remaining Risks
None.

---

## 2026-11-16 — Claude (pr-readiness.sh: fixes from the independent review of #158)

### Objective
Fix the findings from the independent post-merge review of #158. #158 merged with its 9 bot threads resolved without a code change. Phil approved opening this fix PR ("Yes, open fix PR").

### Changes Made
- `scripts/pr-readiness.sh`:
  - **Head SHA.** Both SHAs must be full 40-character SHAs, compared exactly (was a 7-char prefix match). A missing expected SHA is now a blocking fact (was listed under "Verified:").
  - **VPS.** Without `EXPECT_VPS_SHA`, the VPS goes under a new "Not checked:" section instead of "Verified:". With it set, non-SHA output from SSH also blocks.
  - **Control characters.** Every author- or commenter-controlled string (check-run names and conclusions, head/base ref, review path, login, comment excerpt) passes through a jq `clean` that replaces C0/C1 control characters with `?`. This blocks the terminal-redraw attack reproduced in the review.
  - **Token.** `GITHUB_TOKEN` is passed to curl on stdin (`-H @-`), no longer in argv. `VPS_SRC` is quoted with `printf %q` for the remote shell.
- `AGENTS.md` — "When Codex is unavailable" now matches the script: full SHAs, missing SHA blocks, VPS checked only with `EXPECT_VPS_SHA` (otherwise "Not checked:" and Phil confirms), control-character stripping. Phil merges only with any "Not checked:" line confirmed.

### Verification (Truthfulness Rule applies)
- `/bin/bash -n scripts/pr-readiness.sh` (bash 3.2.57) → OK. shellcheck is not installed here → NOT RUN.
- Fixture runs (stand-in `curl`, `gh` and `ssh` on PATH, recorded JSON):
  - all green + full SHA → READY, exit 0, with the VPS under "Not checked:";
  - no expected SHA → NOT READY; short SHA → exit 2; SHA mismatch → NOT READY;
  - check-run name and review comment carrying ESC/CSI/BEL and U+009B → 0 output lines with C0 or C1 control bytes, Unicode text kept;
  - the token appeared 0 times in curl argv and 8 times on its stdin;
  - VPS match → READY; mismatch → blocks; garbage output → blocks; ssh unreachable → blocks;
  - `VPS_SRC="/srv/a'b; touch /tmp/pwn"` reaches the remote shell as one path argument.
- Live from the sandbox: `pr-readiness.sh 160 4c64d04…` → NOT READY. The real blockers were a head mismatch (#160 had moved to `3e79a08`) and threads UNKNOWN (no GraphQL auth). Merge clean, 9/9 checks green.
- NOT RUN: an authenticated GraphQL call (Phil's terminal).

### Security Notes
Read-only against GitHub, as before. No secret is printed or placed in argv.

### Follow-up commit: the independent review of #162 (3 non-blocking comments, all applied)
- **Bidi/zero-width characters.** `clean` also replaces U+200B–U+200F, U+2028–U+202E, U+2066–U+206F and U+FEFF. Before, a head ref like `fix/<U+202E>evil` reached the "Verified:" line of a READY run unchanged.
- **Partial READY.** With anything unchecked, the verdict line is `VERDICT: READY (GitHub conditions only; see "Not checked:")` and the exit code is **3**, so `&& gh pr merge` or a quoted first line can't treat it as a full READY. "Not checked:" now prints right after "Blocking facts:".
- **Uppercase SHAs** are lowercased before validation instead of being rejected.
- **Docs.** `AGENTS.md` documents exit codes 0/1/2/3 and either-case SHAs. `DECISIONS.md` 2026-11-16 gains a dated update line for the narrowed "fails closed".

### Remaining Risks
- With the VPS unchecked, READY still depends on Phil confirming the "Not checked:" line. This is stated in `AGENTS.md`; the script now signals it with exit code 3 but cannot enforce it.

### Recommended Next Task
Independent review of this PR by a session that did not write it (it touches `scripts/` and `AGENTS.md`). Then Phil runs the script on it from his terminal.

---

## 2026-11-16 — Claude (interim readiness gate while Codex is down)

### Objective
Phil: "codex is down indefinetly so we need to fix that". Replace Codex's gatekeeper role for the duration without lowering the READY conditions.

### Changes Made
- `scripts/pr-readiness.sh` — new. Live check of the READY conditions (PR open and not a draft, head SHA, `mergeable_state` clean, every check run green, 0 unresolved non-outdated review threads via GraphQL, optional VPS SHA over SSH). Prints the existing `VERDICT` format. Exits 0 only when READY and fails closed.
- `AGENTS.md` — notice at the top of the Codex Gatekeeper Protocol, plus a "When Codex is unavailable" subsection: script output + independent review + Phil merges.
- `DECISIONS.md` — 2026-11-16 entry (problem, decision, reasoning, alternatives, migration impact, rollback, security impact, files).
- `PROJECT_STATE.md` — open gates: Codex unavailable (interim gate), and deploy of `main` @ `e253685` (#153 merged, not deployed); the `12d255d` VPS-proof gate drops Codex as owner.

### Verification (Truthfulness Rule applies)
- `/bin/bash -n scripts/pr-readiness.sh` (bash 3.2.57, macOS default) → OK.
- Live against GitHub REST from the agent sandbox: #156 → head `076286f`, merge state clean, 10/10 checks green; #157 → head `03a60bb`, clean, 9/9 green. Both NOT READY only because review threads were UNKNOWN (`gh` fails TLS in the sandbox, no `GITHUB_TOKEN`), i.e. fail-closed works.
- Thread logic with a stand-in `gh` returning recorded GraphQL JSON: 0 open (resolved + outdated ignored) → READY, exit 0. 2 open → NOT READY with path:line, author and excerpt listed, exit 1.
- Expected-SHA mismatch → blocking fact. Non-numeric PR or non-hex SHA → usage error, exit 2. `EXPECT_VPS_SHA` with SSH closed → blocking fact.
- NOT RUN: the `GITHUB_TOKEN` GraphQL path and a real authenticated `gh` GraphQL call. Phil's terminal is the first real run.

### Security Notes
Read-only against GitHub. Arguments validated as a number or hex SHA before use. No secrets read or printed (the token is only passed in a header).

### Remaining Risks
- The independent-review half depends on someone starting a fresh reviewer session; the script cannot enforce that part.
- #153 was merged without a Codex verdict before this gate existed; listed for Codex re-verification.

### Recommended Next Task
Phil runs `bash scripts/pr-readiness.sh 157 03a60bb` in his own terminal to confirm the GraphQL path, then uses it for #154–#157.

---

## 2026-11-16 — Claude (sendFile under a dot-directory)

### Objective
Phil: "fix and or review anything you found". While testing #156, `GET /search` (listings off) and the public property page failed (404 → 500) whenever the checkout sat under a dot-directory such as `.claude/worktrees/...`, and `tests/http-smoke.test.js` failed there.

### Changes Made
- `api/routes/public.js` — new `APP_DIR = path.join(PROJECT_ROOT, 'app')`. The three `res.sendFile` calls (`/favicon.ico`, `/listing/:id` + `/properties/:id`, `/search`) now pass a file name with `{ root: APP_DIR }` instead of an absolute path. Cause: `send` 1.2.1 rejects any path containing a dot-segment (`dotfiles: 'ignore'` → 404). With no root it checks the whole absolute path (`send/index.js` ~451); with a root, only the part below it (~438). Same files served, same headers (`maxAge` on the favicon kept).
- `tests/verify-security-fixes.test.js` — the `/search` source-text assertion now matches the new call, asserts `APP_DIR` is `<project>/app`, and fails if any `res.sendFile(path.join(` comes back (checked: it flags the old code).

### Verification (Truthfulness Rule applies)
Node v22.22.3, run **from inside the `.claude/worktrees` checkout** (the failing environment), with `main`'s lockfile (`npm ci`):
- `node --check` server.js, db.js, middleware/auth.js, routes/admin.js, routes/api.js, routes/public.js, routes/documents.js → OK.
- `tests/http-smoke.test.js` → 14/14, including `GET /search` (it was 13/14 here before). Every other file in `tests/` passes (admin-document-review 9, ai-generator-routing 18, chat-assistant 14, document-registry 28, email 10, inquiry-forward 14, lead-notifications 8, public-assistant-flag 7, upload-e2e, verify-security-fixes).
- Startup smoke, listings ON: `/api/health` 200, `/api/properties/advent-dr-lot-hampshire-wv` 200, `/properties/advent-dr-lot-hampshire-wv` 200 html (500 before), `/listing/1` 200 html, `/search` 302, `/favicon.ico` 200 png, `POST /api/chat` 200. Listings OFF: `/search` 200 html, property routes 302, favicon 200.
- `scripts/preflight.sh` as a script → NOT RUN (sandbox blocks `mktemp -d`); its steps covered above.

### Security Notes
`root` also makes `send` reject `..` traversal; the file names are constants, so no request input reaches them. Production's path (`/docker/wv-property-intelligence/src`) has no dot-segment, so the live site was not affected.

### Remaining Risks
None known. No production change until deployed.

### Recommended Next Task
Review under the interim gate (#158), then Phil merges.

---

## 2026-11-16 — Claude (docs wiki, grow mode)

### Objective
Phil approved starting an LLM-maintained docs wiki that grows as agents work (a skeleton plus one page), in its own PR, separate from the dependency PR #156.

### Changes Made
- `docs/CLAUDE.md` — wiki contract (page format, `verified_at`, what counts as code, `docs-mode: grow`, `release-commands: docker compose (build|up)`). Adds a section saying the governance files at the top of `docs/` are not wiki pages and must not be moved or given frontmatter without Phil.
- `docs/index.md`, `docs/log.md`, `docs/raw/README.md` — contents, wiki log, raw-material placeholder.
- `docs/operations/dependency-maintenance.md` — how to clear `npm audit` advisories in `api/` within existing ranges, with the traps hit in #156 (exact pins, `npm audit fix` side effects, `--omit=dev`, dot-directory test failures, sandbox preflight).
- `.claude/commands/docs-{sync,lint,query,status}.md`, `.claude/scripts/docs-lint.py` — the `/docs-*` commands and the vendored linter (generated by the llm-project-docs scaffold, unmodified).
- No application code, no existing document changed apart from this entry.

### Verification (Truthfulness Rule applies)
- `python3 .claude/scripts/docs-lint.py --root .` → the new page has no findings. 10 problems remain, all on the five pre-existing governance files at the top of `docs/` (orphan + missing frontmatter); expected and documented in `docs/CLAUDE.md`.
- Cited lines in the new page re-checked against `673bfbe`.
- Code validation (`npm ci`, `node --check`, tests, preflight) → NOT RUN; docs/tooling-only change.

### Security Notes
No secrets. The docs mention the production host by name, as `AGENTS.md` already does; the repository must stay private.

### Remaining Risks
- This entry and the #156 entry are both inserted at the top of this file; whichever PR merges second needs a trivial conflict resolution here.
- `/docs-lint` exits 1 because of the governance files until Phil decides how to treat them.

### Recommended Next Task
Agents add a page when they finish work in an area no page covers; run `/docs-sync` after each manual deploy.

---

## 2026-11-13 — Claude (lead forms: drafts-only + intake forward)

### Objective
Close the gap an external audit found: the property-lead forms (`POST /api/leads/37-advent`, `POST /api/leads/property/:slug`) could email the customer automatically and did not reach the n8n inquiry intake. Scope approved by Phil in chat ("Yes, write it"). Built from `origin/main` @ `673bfbe`.

### Changes Made
- `api/services/leadNotifications.js`: `sendLeadAutoReplyEmail()` now returns `false` unless `LEAD_AUTO_REPLY_ENABLED` is exactly `true`. New `isLeadAutoReplyEnabled()`. Owner notification (`sendLeadNotificationEmail`, to Phil) is unchanged.
- `api/routes/leads.js`: after the lead is stored, a best-effort copy goes to the n8n intake via `forwardInquiry()` with `submission_id` `malickland-lead-<lead_id>`, property address, buyer type and SMS consent. Failure logs the lead id only; response is still 201.
- `api/services/inquiryForward.js`: payload accepts a caller-supplied `submission_id`, `location`, `need_type`, `consent_sms`; `/api/contacts` payload is unchanged.
- Tests: `tests/inquiry-forward.test.js` (+2, now 14), `tests/lead-notifications.test.js` (+2, now 8).
- Docs: `LEAD_AUTO_REPLY_ENABLED` in `api/.env.example` and `AGENTS.md`.
- Review follow-ups (same PR): with auto-reply off, no `lead_followups` rows are stored and the lead is saved with `follow_up_status = 'disabled'`; `consent_sms` is forwarded as an explicit boolean when the form supplied it; startup now logs `[Startup] Inquiry forward configured:` (with a warning when off) and `[Startup] Customer auto-reply enabled:`; the auto-reply test spies on the mail transport and asserts zero calls when the flag is unset.
- Not changed: `leadFollowupWorker.js` (never started anywhere; imports that do not exist), page copy/consent wording on `/37-advent`. Deferred to follow-ups: a durable outbox with retry for failed forwards, and a client idempotency key for repeated form posts (the intake already collapses repeats from the same contact and brand within the dedupe window).

### Verification (run in this session, Node 22.22.3, macOS arm64)
- `node --check` on server.js, routes/leads.js, routes/api.js, routes/admin.js, routes/public.js, middleware/auth.js, services/inquiryForward.js, services/leadNotifications.js -> OK.
- `node tests/inquiry-forward.test.js` -> 14 passed; `node tests/lead-notifications.test.js` -> 8 passed; `node tests/verify-security-fixes.test.js` -> 60/60; `node tests/http-smoke.test.js` -> 14/14.
- Local server, throwaway DB, `RESEND_API_KEY` set to a fake value, flag unset, forward pointed at an unreachable https URL: `POST /api/leads/37-advent` -> 201; lead stored; `lead_followups` rows marked sent = 0 (no auto-reply attempted); log `CAPTURED but NOT forwarded`.
- NOT run: `scripts/preflight.sh` (sandbox blocks its `mktemp`; CI runs it). NOT verified: production behaviour, whether `RESEND_API_KEY` is set on the VPS, a real forward from these routes reaching n8n.

### Security Notes
- Default is now fail-closed for customer email from this path. Enabling it is an explicit env change.
- Forwarded message is the same text already stored in `contacts` for the admin view; n8n treats it as untrusted data.

### Remaining Risks
- Not deployed. Until deploy, production keeps the old behaviour (auto-reply if Resend is configured).
- Leads forwarded from these routes are filed under `INQUIRY_BRAND` (default MalickLand).
- A failed forward is still not retried (no outbox); tracked as a follow-up.

### Recommended Next Task
Phil-approved VPS deploy; at the same SSH window check `[Startup] Resend configured:` in the container log, delete test contact #5, run `verify-vps-prod.sh`.

```
Done: auto-reply gated off by default; property-lead forms forward to intake
Verified by: unit tests, security suite, smoke, local POST check (above)
Remaining risk: not deployed; no retry on failed forward
Next owner: Codex (review), then Phil
Next action: review, merge decision, then deploy decision
Approval needed: Phil
```

---

## 2026-11-13 — Claude (deploy record)

### Objective
Record the manual VPS deploy of `12d255d` that Phil ran on 2026-11-13, and its smoke results. Docs only.

### Changes Made
- `PROJECT_STATE.md`: production deploy row, last runtime deploy, and live-SHA paragraph now say `12d255d` (from `b22a119`).
- No code changed. Claude did not run the deploy; Phil ran every server command in his own SSH session.

### What happened on the VPS (from Phil's terminal output, read by Claude)
- Before: `git -C src rev-parse --short HEAD` → `b22a119`; `compose.yml` has an `env_file` line.
- `.env` backed up to `.env.bak-2026-11-13`; `INQUIRY_WEBHOOK_URL` and `INQUIRY_WEBHOOK_SECRET` appended. The secret was generated to Phil's clipboard and typed at a silent prompt; it was never shown to Claude. The same value was set by Phil in the n8n `Header Auth account` credential.
- `git -C src checkout 12d255d…`, `docker compose build`, `docker compose up -d` → container started; `docker exec wv-property-intelligence printenv INQUIRY_WEBHOOK_URL` printed the n8n URL; `now live: 12d255d`.

### Verification (run by Claude in this session, public endpoints only)
- Status: deploy is CLAIMED, not proven. `scripts/verify-vps-prod.sh` was not run, so `PROJECT_STATE.md` marks it unverified.
- `GET /`, `/37-advent`, `/admin`, `/api/health`, `/api/properties`, `/listings` on `https://malickland.net` → 200.
- `/37-advent` contains `Broker: Sheila Judy` (was absent before the deploy) → #148 is live.
- `POST /api/contacts` with a test lead → 201 `{"id":5}`; n8n execution 13 (webhook mode) succeeded; the lead appeared in the Ops Hub `Leads` tab as brand `MalickLand`, source `web_form`, with a Gmail draft link. Notification email path: NOT verified (open gate in `PROJECT_STATE.md`).
- NOT run: `scripts/verify-vps-prod.sh` (needs SSH from the agent), in-container dependency checks, MLS-number check.

### Security Notes
- A temporary SSH firewall rule (source-limited to Phil's IP) was opened for the deploy by a separate session; it must be removed.
- Test residue: contacts row #5 (`TEST Deploy Check`, `test.deploy@example.com`) is still in the production DB and must be deleted inside the container per `docs/SMOKE_CHECKLIST.md` §4 (needs SSH; open gate). The Ops Hub test row and the Gmail test drafts were deleted.

### Remaining Risks
- `/api/leads` (37-advent form) is not forwarded to n8n.
- The VPS login banner reports `System restart required`.

### Recommended Next Task
Codex: confirm VPS SHA with `EXPECTED_SHA=12d255d924cbcc0ecf9d90d6c0d85cb017a19089 bash scripts/verify-vps-prod.sh` next time SSH is open.

```
Done: deploy of 12d255d recorded
Verified by: public smoke + end-to-end test lead (above); VPS SHA from Phil's session output
Remaining risk: verify-vps-prod.sh not run; SSH rule to be removed
Next owner: Phil (close SSH rule), Codex (SHA proof)
Next action: remove temporary SSH firewall rule
Approval needed: Phil to merge this docs PR
```

---

## 2026-11-13 — Claude

### Objective
Forward each lead captured by `POST /api/contacts` to the n8n "Inquiry intake (all brands)" workflow (`https://n8n.malickland.cloud`, workflow `XdV8v93pPhBOjLt7`), authenticated with a shared-secret header, without changing lead capture. Scope approved by Phil in chat on 2026-11-13 ("Yes, write it"). Built from `origin/main` @ `15797d0`.

### Changes Made
- Added `api/services/inquiryForward.js`: `isInquiryForwardConfigured()`, `buildInquiryPayload()`, `forwardInquiry()`. Posts JSON to `INQUIRY_WEBHOOK_URL` with header `X-Inquiry-Secret: $INQUIRY_WEBHOOK_SECRET`; https only, 5s timeout, `redirect: 'error'`, never throws, returns `false` when unconfigured or on any failure. `submission_id` is `malickland-contact-<contacts.id>` so n8n treats a repeat as a replay.
- `api/routes/api.js`: after the existing insert + email notification, `POST /api/contacts` calls the forward when configured. Fire-and-forget; a failed forward logs the lead id only (no PII) and the response stays `201`.
- Added `tests/inquiry-forward.test.js` (12 checks, injected fetch, no network).
- Documented `INQUIRY_WEBHOOK_URL`, `INQUIRY_WEBHOOK_SECRET`, `INQUIRY_BRAND` in `api/.env.example`, `README.md`, `AGENTS.md`.
- No new dependencies (uses Node 20 global `fetch`). No schema change. `/api/leads` (37-advent form) is not forwarded.

### Verification (run in this session, Node 22.22.3, macOS arm64)
- `npm ci` in `api/`; `node --check` on server.js, middleware/auth.js, routes/admin.js, routes/api.js, routes/public.js, services/inquiryForward.js -> OK.
- `node tests/inquiry-forward.test.js` -> 12 passed. `node tests/verify-security-fixes.test.js` -> 60/60.
- `tests/http-smoke.test.js` 14/14, plus public-assistant-flag, upload-e2e, document-registry, admin-document-review -> pass.
- Local server, throwaway DB: `POST /api/contacts` -> 201 with forward unconfigured (no forward log line); -> 201 with forward configured against an unreachable https URL, log `Lead #2 CAPTURED but NOT forwarded to inquiry intake`, secret absent from the log.
- NOT run: `scripts/preflight.sh` itself (its `mktemp -d` is blocked by the agent sandbox; its component tests and startup/health steps were run by hand as above). NOT verified: a real forward reaching n8n — the n8n workflow is inactive and the secret value is known only to Phil.

### Security Notes
- Secret is read from env at send time, sent only over https, never logged, never in the request body, and not re-sent on redirect.
- Outbound target comes only from operator-set env, not from request data.
- The inquiry message is forwarded as data; n8n treats it as untrusted text.

### Remaining Risks
- Not deployed. Nothing forwards until Phil sets `INQUIRY_WEBHOOK_URL` and `INQUIRY_WEBHOOK_SECRET` in `/docker/wv-property-intelligence/.env`, the VPS compose passes them to the container, the container is rebuilt, and the n8n workflow is activated.
- A forward that fails is logged but not retried; the lead remains in `contacts` and the email notification path is unchanged.
- `INQUIRY_BRAND` must match an entry in the Ops Hub `Config` `brands_allowed` list or n8n rejects the lead.

### Recommended Next Task
Phil-approved VPS deploy with the two env vars set, then one test lead through the live form to confirm it lands in the Ops Hub sheet.

---

_Ported verbatim from PR #145 (closed as superseded by #155) on 2026-11-17, so these 2026-09-30 records are not lost._

## 2026-09-30 — Claude (Node 24 LTS)

### Objective
Move off Node 20 (end-of-life 2026-04-30) to Node 24 LTS (supported to 2028-04-30).

### Changes Made
- `api/Dockerfile`: both stages `node:20-bookworm-slim` -> `node:24-bookworm-slim`. `.github/workflows/nodejs-ci.yml` and `preflight.yml`: `node-version: 24.x`. Docs that stated "Node.js 20" updated (README, AGENTS, ARCHITECTURE, CONTEXT, PROJECT_STATE). No dependency or application code changes.

### Verification (run in this session, Docker `node:24-bookworm-slim` v24.21.0, Linux arm64)
- `npm ci` in `api/`, then full `scripts/preflight.sh` -> PRE-FLIGHT PASSED (7+13+28+9 tests, upload/resize e2e 5/5, startup/health/property/assistant smoke).
- All 10 files in `tests/` pass. `docker build -f api/Dockerfile` succeeds; image runs Node v24.21.0 with better-sqlite3 12.8.0 (627 MB).
- Note: a first preflight attempt failed only because the slim image lacks `curl`; the server started fine on Node 22 and 24 (not a Node issue).
- Not verified: Linux x64 locally (the `Docker upload e2e` CI job runs it on the PR), production runtime, deploy.

### Remaining Risks / Next
- Live VPS still runs Node 20 until deployed. Deploy after merge with the backup + rollback runbook (rollback = previous SHA rebuild).

---

## 2026-09-30 — Claude (backup automation + cleanup)

### Changes Made
- Added `scripts/backup-db.sh` (WAL-safe online backup, verify, gzip+sha256, 14-day retention). Installed on the VPS at `/docker/wv-property-intelligence/backup-db.sh` with `/etc/cron.d/wv-db-backup` (03:17 UTC).
- Removed `/docker/wv-property-intelligence/.env.codex-backup-20260622-152642` after a key-name/hash comparison against live `.env` (same 12 keys, identical values except `PUBLIC_ASSISTANT_ENABLED`); nothing unique was lost. Values were never printed.
- Recorded three decisions in `DECISIONS.md` (nightly backup, LGPL sharp accepted, Express primary for now).

### Verification (run in this session)
- Manual run: `backup ok`, integrity ok, counts 2/3/55. sha256 check OK. Restore drill (gunzip, copy into container, integrity ok, contacts 3, `attribution` column present).
- cron service active; entry present. Not verified: the first scheduled (03:17 UTC) run; off-host copy; failure alerting.
- Container stayed healthy; `/api/health` 200 after cleanup.
- Hostinger API (read-only): 2 weekly VM backups (2026-09-20, 2026-09-27); no snapshot present.

### Remaining Risks / Next
- Off-server nightly copy and failure alerting. June `wv-data-backup-*` folders and old `.db` files on the VPS kept until the nightly job has run successfully for several nights.

---

## 2026-09-30 — Claude

### Objective
Deploy PR #144 (merge `b22a119`) to the Hostinger VPS with a verified backup and rollback point, on Phil's explicit go-ahead.

### Changes Made (production)
- Pre-checks: src clean at `65a2b32d`, container healthy, 89G free, SQLite in WAL mode (so backup used the online backup API, not a file copy).
- Wrote `ROLLBACK_SHA_20260930.txt` (`65a2b32d`); took consistent backup `wv_property.pre-deploy-20260930.db` via better-sqlite3 `backup()`. Backup verified: integrity ok; properties 2 / contacts 3 / counties 55 / `contacts.attribution` present, identical to live.
- `git checkout --detach b22a119`, `docker compose build`, `docker compose up -d`.

### Verification (run in this session)
- Container `Up (healthy)`; src = `b22a11930f73cf39786823fe6329622d50ed43ca`.
- In-container: multer 2.4.0, sharp 0.35.4, morgan 1.12.1, ip-address 10.7.2, qs 6.16.0, body-parser 2.3.0, express 5.2.1.
- Live DB after deploy: integrity ok, same row counts, attribution column intact.
- `EXPECTED_SHA=b22a119… scripts/verify-vps-prod.sh` -> "VPS production verified"; `/api/health` 200, `/api/config` -> `listingsEnabled:false`, `/search` 200, `/` 200.
- Not verified: authenticated admin photo upload against production (covered by the x64 CI e2e), live lead submission/email.

### Rollback
`git -C src checkout --detach 65a2b32d` then `docker compose build && up -d`. Do not restore the DB copy unless data is damaged (would discard newer leads).

---

## 2026-09-29 — Claude

### Objective
Move the `api/` runtime dependencies to the patched floors for the open Dependabot alerts, from a fresh clone of `origin/main` (`44b88dd`). Supersedes the sharp/multer targets of PR #143 (sharp 0.35.0 is below the 0.35.4 floor).

### Changes Made
- Refreshed current-state records (`PROJECT_STATE.md` dated rows, `TASKS.md` open task); the June "0 vulnerabilities" rows are marked historical.
- Review follow-ups: reconciled `PROJECT_STATE.md` production SHA (VPS verified at `65a2b32d` on 2026-09-29; June `24ee74b` rows kept as dated history) and added a "VPS deploy of PR #144" open gate.
- Added `tests/upload-e2e.test.js` (real `/admin/upload/:slug`, throwaway DB/listings folder, exact 400/403 assertions, verifies rejected requests leave no files), hooked into `scripts/preflight.sh`, plus `.github/workflows/docker-upload-e2e.yml` which builds `api/Dockerfile` on `ubuntu-latest` (x64) and runs the test inside the image with no production credentials or volumes.
- `api/package.json`: `multer ^2.4.0`, `morgan ^1.12.1`, `sharp 0.35.4` (exact pin kept).
- `api/package-lock.json` regenerated with npm: multer 2.2.0→2.4.0, morgan 1.11.0→1.12.1, sharp 0.33.5→0.35.4 (+ platform binaries, libvips 1.3.3), ip-address 10.2.0→10.7.2, qs 6.15.2→6.16.0; body-parser stays 2.3.0. Side effects: multer no longer pulls concat-stream; sharp swaps color/simple-swizzle for @img/colour.
- No application code changed.

### Verification (run in this session, Node 22.22.3, macOS arm64)
- `npm ci --prefix api` then `./scripts/preflight.sh` -> PRE-FLIGHT PASSED.
- All 9 files in `tests/` run with `node` -> pass.
- sharp 0.35.4 resize (2400px PNG -> 1200px JPEG, the path used in `api/routes/admin.js`) -> OK.
- `docker build -f api/Dockerfile .` succeeded; sharp 0.35.4 and multer load inside the Linux aarch64 image.
- Upload e2e also run in the built image on Linux arm64 / Node 20.20.2 (pass). Not verified locally: linux x86_64 (no emulation available; covered by the new CI workflow once it runs), production behavior.

### Remaining Risks
- `npm audit` still lists dev-only `brace-expansion` (via nodemon); it is not among the open Dependabot alerts.
- Not deployed. VPS runs `65a2b32d`; deploy needs a separate approved plan with rollback.
- PR #143 should be closed as superseded after this merges.

---

## 2026-06-28 — Codex

### Objective
Apply and verify Claude's corrected VPS lead-attribution patch on a clean `origin/main` worktree without touching the dirty local feature branch or production.

### Changes Made
- Added first-touch attribution capture to `app/index.html`, `app/listing.js`, and `app/start.html` using the shared `ml_attribution` localStorage key. Capture is first-touch, best-effort, and non-fatal if storage is unavailable.
- Wired attribution into all known public `/api/contacts` POST paths: homepage shared `submitForm()` forms, `pmSend()`, `submitChatLead()`, listing detail `submitContact()`, and the `/start` buyer-guide form.
- Added `contacts.attribution` as an idempotent SQLite migration in `api/db.js`.
- Added `sanitizeAttribution()` to `api/routes/api.js`; it allow-lists known attribution keys, trims/caps values, rejects arrays/non-objects, persists JSON-or-null, and forwards sanitized attribution to `sendLeadNotification()`.
- Included `c.attribution` in the protected `GET /api/contacts` list so API-key lead review can see persisted attribution.
- Added an escaped Attribution row to the existing `api/services/email.js` lead email body. The email transport path was not changed.
- Updated `tests/verify-security-fixes.test.js` and `tests/http-smoke.test.js` to cover attribution sanitization, persistence, notification pass-through, and HTTP-level storage/retrieval.
- Updated `TASKS.md`, `docs/agent-handoff.md`, and this work log.

### Verification (Truthfulness Rule)
- `npm ci` in `api/` -> pass, 0 vulnerabilities reported by install audit.
- `node --check api/db.js && node --check api/routes/api.js && node --check api/services/email.js && node --check app/listing.js` -> pass.
- `node --check tests/http-smoke.test.js` -> pass.
- `node tests/verify-security-fixes.test.js` -> 59/59 pass.
- `node tests/http-smoke.test.js` -> 11/11 pass, including attribution persistence/retrieval through `/api/contacts`.
- `node tests/email.test.js` -> 10 pass.
- `node tests/lead-notifications.test.js` -> 6 pass.
- `node tests/public-assistant-flag.test.js` -> 7 pass.
- `node tests/admin-document-review.test.js` -> 9 pass.
- `node tests/ai-generator-routing.test.js` -> 18 pass.
- `node tests/chat-assistant.test.js` -> 14 pass.
- `node tests/document-registry.test.js` -> 28 pass.
- `cd api && npm test` -> syntax OK.

### Remaining Risks
- This is repo-safe only. No VPS deploy, live database mutation, live email, DNS, Vercel, Cloudflare Worker, or listing-route change was performed.
- Production still requires a human-approved manual deploy and the mutating lead-pipeline smoke from `docs/SMOKE_CHECKLIST.md` to prove live email delivery.

## 2026-05-27 — Claude Code (Sonnet 4.6)

### Objective
Full repository audit per Malickland 2.0 Unified Engineering Operating Prompt. Create missing governance coordination files. Implement autonomous repository-governed authority hierarchy per user direction.

### Changes Made
- `PROJECT_STATE.md` — created: verified product completeness, known bugs, architecture notes, open work
- `TASKS.md` — created: prioritized backlog with critical/high/medium/low/completed sections
- `DECISIONS.md` — created: 6 recorded technical decisions (csurf migration, OpenHands scope, npm ci policy, googleapis choice, SQLite choice, leads.js unmount)
- `QA_CHECKLIST.md` — created: pre-PR, security-sensitive, UI, pre-deploy, and production readiness gates
- `AGENTS.md` — rewritten: replaced human-arbitrated source-of-truth hierarchy with repository authority rule; added Architectural Stability Rule, Autonomous Safety Stop Rule, Verification Truthfulness Rule, WORK_LOG reference; updated env vars to include services layer (Resend, Twilio); changed conflict resolution from "ChatGPT adjudicates" to "safer path wins + DECISIONS.md entry"
- `ARCHITECTURE.md` — created: full system architecture, directory tree, route map, auth model, DB schema summary, deployment topology, constraints, phase roadmap
- `WORK_LOG.md` — created (this file)

### Verification (Truthfulness Rule)
- Command: `npm audit` (in api/) → Result: PASSED — 0 vulnerabilities
- Command: `node tests/verify-security-fixes.test.js` → Result: FAILED — 14+ tests fail because tests check server.js for code refactored to routes/
- Command: `git status` → Result: local branch is `fix/hook-npm-save-patterns` (stale, superseded by PR #68 merged to origin/main)
- Preflight, smoke scripts: NOT RUN in this session

### Security Notes
- No new security issues introduced (documentation-only changes)
- Confirmed: 0 npm audit vulnerabilities
- Confirmed: CORS without origin restriction on public API — acceptable, tracked
- Updated 2026-06-01: `leads.js` is mounted after adding a local-safe `googleSheets.js` adapter and server-side lead guards.

### Remaining Risks
1. **CRITICAL — Test suite broken**: 14+ tests fail. Tests assert against server.js for code now in routes/api.js and routes/admin.js. CI gate `verify-security-fixes.test.js` is not catching regressions. This is the #1 quality risk.
2. **RESOLVED 2026-06-01 — leads.js unmounted with broken deps**: `services/googleSheets.js` now exists as a no-op adapter; `/api/leads` is mounted behind JSON and same-origin guards.
3. **MEDIUM — Local branch stale**: `fix/hook-npm-save-patterns` is superseded by merged PR #68. Next work should start from `main`.
4. **MEDIUM — Services layer undocumented in docs/agent-handoff.md**: email, Twilio, leadFollowupWorker added after last handoff update.
5. **LOW — 73 remote branches**: many stale copilot/* and claude/* branches add noise.
6. **LOW — No background scheduler**: `leadFollowupWorker.js` has no scheduler — follow-up emails would never fire without one.

### Recommended Next Task
~~Fix test suite~~ — COMPLETED in this session (see below).
Next: wire real Google Sheets append support only if that integration is needed.

---

## 2026-05-27 (session continued) — Claude Code (Sonnet 4.6)

### Objective
Fix broken test suite (14+ failing tests). Update test file to check actual code locations after route-module refactor. Add governance file presence checks.

### Changes Made
- `tests/verify-security-fixes.test.js` — rewritten: updated all assertions from server.js to routes/api.js, routes/admin.js, helpers.js; updated rate limiter names (publicReadRateLimit, adminActionRateLimit); updated Gmail test for raw HTTPS pattern; replaced stale AGENTS.md copilot-instructions assertion with repository authority rule checks; added Suite 9 (governance file presence)

### Verification (Truthfulness Rule)
- Command: `node tests/verify-security-fixes.test.js` → Result: PASSED — 42/42 tests pass

### Security Notes
- No functional code changes — test-only update
- All security invariants confirmed: CSRF on admin mutations, rate limiters on public routes, status=active guard on public property detail, no shell exec in server.js

### Remaining Risks
1. **HIGH — leads.js unmounted with broken deps**: decision needed from ChatGPT — implement `services/googleSheets.js` + add twilio, OR delete leads.js
2. **MEDIUM — local branch stale**: still on `fix/hook-npm-save-patterns`; switch to `main` before next work
3. **LOW — services layer undocumented in docs/agent-handoff.md**

### Recommended Next Task
**Decide leads.js fate.** Options: (A) implement `services/googleSheets.js` stub + add twilio dependency with human approval, or (B) delete leads.js and its service dependencies. This unblocks the leads feature decision without breaking anything. Requires ChatGPT spec decision first.

---
## 2026-05-27 (session 3) — Claude Code (Sonnet 4.6)

### Objective
PR #73 correction pass: fix documentation accuracy issues and eliminate CodeQL false-positive in test suite. Authorized scope: 5 files only.

### Changes Made
- `tests/verify-security-fixes.test.js` — added 2 escapeHtml coverage tests (double quotes `&quot`, single quotes `&#39`/`&apos`) with proper assert guard; added `router.post('/ai/:id'` to CSRF mutatingRoutes array (confirmed in admin.js:563); rewrote Suite 7 Gmail/Drive tests using regex `.test()` on `hostname:` property pattern instead of `.includes()` on hostname string — eliminates CodeQL `js/incomplete-url-scheme-check` false positive; removed ineffective `lgtm` comments; suite now 44/44 (was 42/42)
- `AGENTS.md` — named Phil Malick explicitly as approval authority in workflow steps 3, 7, 8 (was generic "human")
- `ARCHITECTURE.md` — fixed admin auth docs (login/logout intentionally public, not covered by requireAuth); fixed /api/contacts auth table contradiction (POST public via contactsRateLimit only, GET protected by requireApiKey); added Data Authority section (Google Drive = documents/photos/media, SQLite = structured data); added Cloudflare as DNS/SSL/security layer in Deployment Architecture section
- `PROJECT_STATE.md` — replaced stale "CRITICAL — test suite broken (14+)" entry with accurate status (PR #73 fixes to 42/42 on branch, pending merge); updated Known Bugs table
- `QA_CHECKLIST.md` — corrected smoke-prod.sh invocation: `bash scripts/smoke-prod.sh <BASE_URL>` (was missing required positional arg; confirmed from scripts/smoke-prod.sh:4)

### Verification (Truthfulness Rule)
- Command: `node tests/verify-security-fixes.test.js` → Result: PASSED — 44/44 tests pass
- Command: `git diff --name-only HEAD~1` → Result: exactly 5 authorized files (AGENTS.md, ARCHITECTURE.md, PROJECT_STATE.md, QA_CHECKLIST.md, tests/verify-security-fixes.test.js)
- Command: `git push origin chore/governance-overhaul-2026-05-27` → Result: PUSHED (d0187b9)
- CI gate results: PENDING at time of WORK_LOG entry; CodeQL, Semgrep, preflight, validate-api-docs, CodeScan all queued

### Security Notes
- No functional code changes — documentation and tests only
- CodeQL fix is a test-code rewrite (regex vs .includes), not a suppression rule change
- `.github/codeql/codeql-config.yml` NOT modified (per user directive)

### Remaining Risks
1. **BLOCKER (merge) — 0 human approvals**: enforce_admins: true; PR author is malickland-304 (cannot self-approve); requires a second GitHub account with write access to approve
2. **BLOCKER (merge) — review threads**: 16 bot-generated review threads must be resolved before merge (required_conversation_resolution: true)
3. **BLOCKER (merge) — CodeQL GHAS result**: previous lgtm-based fix was ineffective; regex rewrite pushed in this session is the correct fix — result pending CI completion
4. **RESOLVED 2026-06-01 — leads.js unmounted**: mounted with a local-safe Google Sheets adapter; Twilio remains optional/fail-graceful
5. **MEDIUM — services layer undocumented**: docs/agent-handoff.md not yet updated for email.js, twilioService.js, leadFollowupWorker.js

### Recommended Next Task
Monitor CodeQL CI result on PR #73. If GHAS passes, the only remaining merge blockers are the review threads and Phil's approving review. Phil reviews and approves via GitHub UI — Claude cannot do this.

## 2026-05-27 (session 4) — Claude Code (Sonnet 4.6)

### Objective
Final narrow cleanup pass on PR #73 branch. Resolve 4 remaining review threads via source-evidence-based corrections. Strict 3-file scope authorized.

### Changes Made
- `AGENTS.md` — corrected SECURITY.md description in authority hierarchy from "security requirements, threat model" to "security policy, vulnerability reporting, scope" — reflects actual SECURITY.md content (vulnerability reporting policy + scope, not a threat model)
- `PROJECT_STATE.md` — replaced stale header "Canonical source: `docs/agent-handoff.md`" which contradicted AGENTS.md's explicit demotion of that file to deployment-state reference only; replaced with accurate non-authoritative note
- `tests/verify-security-fixes.test.js` — narrowed both SQL `status='active'` guard tests to extract `sendPropertyDetail` function body before assertion (was scanning entire file, creating false-positive risk from analytics/other queries that also reference `status` in WHERE clauses); suite remains 44/44

### Verification (Truthfulness Rule)
- Command: `git diff --name-only` → Result: exactly 3 files (AGENTS.md, PROJECT_STATE.md, tests/verify-security-fixes.test.js)
- Command: `node tests/verify-security-fixes.test.js` → Result: PASSED — 44/44
- Command: `git push origin chore/governance-overhaul-2026-05-27` → Result: PUSHED (7c35185)
- CI gate results: PENDING at time of WORK_LOG entry

### Security Notes
- No functional code changes — documentation and test-scoping only
- SQL guard tests now fail fast if sendPropertyDetail specifically loses the status filter, rather than passing because another query has the word "status"

### Remaining Risks
1. **BLOCKER (merge) — 0 human approvals**: enforce_admins: true; malickland-304 cannot self-approve; requires separate authorized reviewer
2. **BLOCKER (merge) — 12 unresolved review threads**: threads 1/14 (SQL assertion scope) and 8/9 (AGENTS.md SECURITY.md description + PROJECT_STATE.md header) addressed by 7c35185; remaining threads (3, 13 legacy routes; 2, 7 escapeHtml; 4, 5 PROJECT_STATE.md stale test; 6 CSRF coverage; 10, 11, 12 ARCHITECTURE.md/QA fixes) addressed by earlier commits in this PR — all need manual resolution by Phil in GitHub UI
3. **LOW — services layer undocumented in docs/agent-handoff.md**

### Recommended Next Task
Phil: review and resolve addressed review threads in GitHub UI, then obtain approving review from separate authorized account, then merge PR #73.

<!-- New entries go below this line. Append; never edit prior entries. -->

## 2026-06-04 — Codex (Issue #85 governance completion)

### Objective
Close the remaining governance checklist from Issue #85 by adding missing contributor-ownership docs and refreshing stale repo-state references.

### Changes Made
- `CONTRIBUTING.md` — created: contributor workflow, required validation, non-mutating smoke guidance, manual stale-work cadence, and current PR review policy
- `.github/CODEOWNERS` — created: assigns default ownership to `@malickland-304`
- `PROJECT_STATE.md` — updated verification date, current `main` SHA/merged PR references, local validation status, and governance-file presence
- `TASKS.md` — marked the Issue #85 governance follow-up and handoff refresh work complete
- `docs/agent-handoff.md` — removed stale `leads.js` note, added PR #84 / PR #86 state, documented read-only smoke path, and recorded the manual stale cadence

### Verification (Truthfulness Rule)
- Command: `cd api && npm ci && npm test && npm audit --audit-level=high` → Result: PASSED
- Command: `node tests/verify-security-fixes.test.js` → Result: PASSED — 52/52
- Command: `bash scripts/preflight.sh` → Result: PASSED
- Command: `bash scripts/smoke-prod.sh https://malickland.net` → Result: FAILED in sandbox — DNS resolution for `malickland.net` was unavailable, so no live re-check was possible from this session
- GitHub evidence: PR #84 is merged (`48c891d`), and its required checks all completed successfully before merge

### Security Notes
- Documentation and ownership metadata only; no runtime code changed
- Production smoke guidance remains explicitly non-mutating

### Remaining Risks
1. Live Railway smoke was not re-run from this sandbox because `malickland.net` did not resolve here
2. OpenHands executor activation remains pending developer action

### Recommended Next Task
If a fresh live deployment confirmation is still needed, run `bash scripts/smoke-prod.sh https://malickland.net` from an environment with public DNS/network access.

## 2026-05-28 (session 5) — Claude Code (Sonnet 4.6)

### Objective
Final corrective pass on PR #73 branch (authorized by Phil Malick). Four corrections prescribed; Correction 1 applied in prior session. Corrections 2–4 applied here. Strict 3-file scope (plus WORK_LOG.md).

### Changes Made
- `.openhands/instructions.md` — Correction 1 (prior session): replaced `cat docs/agent-handoff.md` with `cat AGENTS.md`; replaced claim that agent-handoff.md is "canonical source of truth" with accurate AGENTS.md-aligned wording: "deployment-state reference only; does not override AGENTS.md"
- `AGENTS.md` — Correction 2: removed false "CSRF check" claim from CI/Security Gates preflight row; updated description to "dependency check, syntax check, server startup, public endpoint smoke" — which is what `scripts/preflight.sh` actually performs (confirmed by reading script in prior sessions: `npm ls`, `node --check`, server start, `/api/health` + property endpoint hits only; no admin login, no CSRF round-trip)
- `tests/verify-security-fixes.test.js` — Correction 3: added 3 tests to Suite 3 checking `apiRoutesCode` (routes/api.js) for absence of legacy `router.post('/listings'`, `router.put('/listings/`, `router.delete('/listings/'` mutation routes — previously only `serverCode` (server.js) was checked, leaving the mounted router file unverified
- `tests/verify-security-fixes.test.js` — Correction 4: added explicit `assert(fnMatch, 'escapeHtml function body not found')` guard in Suite 5 tests 5a (ampersands) and 5b (angle brackets) — previously used silent `if (fnMatch)` which would pass without asserting anything if the regex failed to match; tests 5d/5e already had `assert(fnMatch)` and were correct

### Verification (Truthfulness Rule)
- Command: `node tests/verify-security-fixes.test.js` → Result: PASSED — 47/47 (was 44/44; +3 from new Suite 3 apiRoutesCode tests)
- Command: `git diff --name-only` → Result: exactly 3 authorized files (`.openhands/instructions.md`, `AGENTS.md`, `tests/verify-security-fixes.test.js`)
- Command: `git status --short --branch` → Result: on `chore/governance-overhaul-2026-05-27`, 3 modified files

### Security Notes
- No functional code changes — documentation accuracy and test coverage only
- CSRF protection itself is unchanged; only the inaccurate description of the preflight script was corrected
- escapeHtml coverage now fails loudly if function is removed rather than silently passing

### Remaining Risks
1. **BLOCKER (merge) — 0 human approvals**: enforce_admins: true; malickland-304 cannot self-approve; requires separate authorized reviewer
2. **BLOCKER (merge) — unresolved review threads**: threads addressed by prior commits still need manual resolution by Phil in GitHub UI
3. **LOW — services layer undocumented in docs/agent-handoff.md**

### Recommended Next Task
Phil: review PR #73 diff for corrections 1–4, resolve addressed review threads in GitHub UI, obtain approving review from separate authorized account, then merge.

---

## 2026-05-28 (session 6) — Claude Code (Sonnet 4.6)

### Objective
Second corrective pass on PR #73 branch. Four new review findings identified after session 5 commit (fc0072a). Authorized scope: .openhands/instructions.md, .openhands/setup.sh, tests/verify-security-fixes.test.js, WORK_LOG.md.

### Changes Made
- `.openhands/instructions.md` — Correction 1 (new): aligned "Validation Before PR" checklist with AGENTS.md required validation sequence; added `node --check routes/api.js`, `node --check routes/public.js`, and `node tests/verify-security-fixes.test.js` — previously missing, meaning OpenHands could skip route syntax checks and the security test suite
- `.openhands/setup.sh` — Correction 2: replaced step 5 ("Handoff doc") authority conflict: `cat docs/agent-handoff.md` → `cat AGENTS.md`; updated step header to "Governance authority document"; added explicit note that docs/agent-handoff.md is deployment-state reference only and does not override AGENTS.md; updated validation commands listing to match AGENTS.md full sequence (was showing only preflight + npm audit + single syntax check)
- `tests/verify-security-fixes.test.js` — Correction 3: loaded `api/routes/public.js` as `publicRoutesCode`; added test verifying public property-page routes (`/listing/:id`, `/properties/:id`) are protected by `publicReadRateLimit` in routes/public.js — previously no test protected this rate-limit from regression
- `tests/verify-security-fixes.test.js` — Correction 4: strengthened admin.js shell-exec regression check: regex updated from `/require\('child_process'\)|execFile\s*\(/` to `/\bexec\s*\(|\bexecFile\s*\(|require\(['"]child_process['"]\)/` with `!line.includes('db.exec')` exclusion — now catches bare `exec(` and both single/double-quote `require('child_process')` / `require("child_process")` forms

### Verification (Truthfulness Rule)
- Command: `cd api && npm ci` → Result: PASSED (silent, no errors)
- Command: `node --check server.js && middleware/auth.js && routes/admin.js && routes/api.js && routes/public.js` → Result: PASSED — all clean
- Command: `bash scripts/preflight.sh` → Result: PASSED — dependency check, syntax check, startup, health, property API, public page all OK
- Command: `node tests/verify-security-fixes.test.js` → Result: PASSED — 48/48 (was 47/47; +1 public route rate-limit test)
- Command: `git diff --name-only` → Result: exactly 3 authorized files (.openhands/instructions.md, .openhands/setup.sh, tests/verify-security-fixes.test.js)

### Security Notes
- No runtime application code changed
- No CI or deployment configuration changed
- Shell-exec coverage improvement is test-only; does not affect admin.js runtime behavior
- All 4 corrections are documentation accuracy, OpenHands bootstrap alignment, and test coverage

### Remaining Risks
1. **BLOCKER (merge) — 0 human approvals**: enforce_admins: true; malickland-304 cannot self-approve
2. **BLOCKER (merge) — unresolved review threads**: threads from current findings must be resolved by Phil in GitHub UI after verifying this commit
3. **LOW — services layer undocumented in docs/agent-handoff.md**

### Recommended Next Task
Phil: verify diff of this commit, resolve current review threads in GitHub UI, obtain approving review from authorized second account, then merge PR #73.

---

## 2026-05-28 (session 7 — micro-fix) — Claude Code (Sonnet 4.6)

### Objective
Single targeted fix: replace four fragile exact-string .includes() checks in the `status=active` guard test with a scoped regex. Authorized files: tests/verify-security-fixes.test.js and WORK_LOG.md only.

### Changes Made
- `tests/verify-security-fixes.test.js` — "Property detail endpoint has status=active guard" test: replaced `fnBody.includes("p.status='active'") || fnBody.includes('p.status="active"') || fnBody.includes("status='active'") || fnBody.includes('status="active"')` with `/\b(?:p\.)?status\s*=\s*['"]active['"]/i.test(fnBody)`; test remains scoped to the extracted `sendPropertyDetail` function body; now tolerates legitimate whitespace around `=` and either quote style without weakening the security gate

### Verification (Truthfulness Rule)
- Command: `node tests/verify-security-fixes.test.js` → Result: PASSED — 48/48
- Command: `cd api && npm ci && node --check [5 files]` → Result: PASSED
- Command: `bash scripts/preflight.sh` → Result: PASSED — PRE-FLIGHT PASSED
- Command: `git diff --name-only` → Result: tests/verify-security-fixes.test.js only

### Security Notes
- No runtime code changed; test-only fix
- Guard behavior is equivalent or stronger: regex catches all variants the .includes() checks caught plus whitespace variations

### Remaining Risks
1. **BLOCKER (merge) — 0 human approvals**: enforce_admins: true; requires separate authorized reviewer
2. **BLOCKER (merge) — unresolved review threads**: require manual resolution by Phil in GitHub UI

### Recommended Next Task
All substantive findings now addressed. Phil: verify this commit, resolve review threads, obtain approving review, merge PR #73.

---

## 2026-05-28 (session 8 — documentation truth) — Claude Code (Sonnet 4.6)

### Objective
Two final documentation-truth corrections on PR #73. Authorized: QA_CHECKLIST.md, AGENTS.md, WORK_LOG.md. No test files, no runtime files, no scripts.

### Changes Made
- `QA_CHECKLIST.md` — removed false claim that `scripts/preflight.sh` "validates CSRF, auth redirect"; replaced with accurate description: "dependency check, syntax check, server startup, public endpoint smoke" — consistent with corrected AGENTS.md wording from session 5
- `AGENTS.md` — added `GOOGLE_GMAIL_USER` to the Google (Drive + Gmail) environment-variable list; confirmed by reading `api/google.js` which documents and consumes this variable: `sendContactEmail()` returns without sending when `GOOGLE_GMAIL_USER` is absent

### Verification (Truthfulness Rule)
- Command: `git diff --name-only` → Result: AGENTS.md, QA_CHECKLIST.md only
- Command: `git status --short --branch` → Result: on chore/governance-overhaul-2026-05-27, 2 modified files
- Tests not re-run (no test files changed; last run was 48/48 at HEAD 58db14f)

### Security Notes
- No functional code, test, script, or deployment files changed
- GOOGLE_GMAIL_USER addition is documentation only; does not change how the variable is used in runtime

### Remaining Risks
1. **BLOCKER (merge) — 0 human approvals**: requires separate authorized reviewer
2. **BLOCKER (merge) — unresolved review threads**: Phil must resolve in GitHub UI
3. **ADMIN — PR description stale**: still reads 42/42; Phil should update to 48/48 before requesting approving review

### Recommended Next Task
Phil: update PR description (42/42 → 48/48), resolve review threads, obtain approving review, merge PR #73.

---

## 2026-05-28 (session 9 — documentation consistency) — Claude Code (Sonnet 4.6)

### Objective
Three final documentation consistency corrections on PR #73 branch. Authorized: ARCHITECTURE.md, AGENTS.md, WORK_LOG.md. No test files, no runtime files, no scripts.

### Changes Made
- `ARCHITECTURE.md` — Correction 1: fixed directory tree entry for `scripts/preflight.sh` from "Full behavioral gate (start, health, auth, CSRF)" to "Dependency/syntax/startup/public endpoint smoke gate" — now consistent with AGENTS.md (session 5) and QA_CHECKLIST.md (session 8)
- `ARCHITECTURE.md` — Correction 3: clarified `/api/*` route-auth section: changed "Write routes require requireApiKey + apiWriteRateLimit" to "CRUD write routes require requireApiKey + apiWriteRateLimit" and added explicit exception statement; updated `POST /api/properties/generate-description` line to document it is a public rate-limited exception (generateDescRateLimit only; no requireApiKey) — reflects current live route code, not a new permission grant
- `AGENTS.md` — Correction 2: fixed step 4 of Standard Feature Workflow: changed "Codex audits PR → findings appended to WORK_LOG.md" to "Codex audits PR → findings reported for Phil or implementing agent to record if needed" — resolves contradiction between Codex role (Forbidden: Any repo mutation, commits) and workflow step that told Codex to append to WORK_LOG.md

### Verification (Truthfulness Rule)
- Command: `git diff --name-only` → Result: AGENTS.md, ARCHITECTURE.md only
- Command: `git status --short --branch` → Result: on chore/governance-overhaul-2026-05-27, 2 modified files
- Spot-checked: `preflight.sh` line 84, `generate-description` line 152, Codex step 4 line 135 — all confirmed correct
- Tests not re-run (no test files changed; last run was 48/48 at HEAD 58db14f)

### Security Notes
- No runtime code, tests, scripts, or deployment config changed
- `generate-description` exception is documentation of existing behavior only; no new permission granted

### Remaining Risks
1. **BLOCKER (merge) — 0 human approvals**: requires separate authorized reviewer
2. **BLOCKER (merge) — unresolved review threads**: Phil must resolve in GitHub UI
3. **ADMIN — PR description stale**: still reads 42/42; update to 48/48 before requesting approval

### Recommended Next Task
Phil: update PR description (42/42 → 48/48), resolve all addressed review threads in GitHub UI, obtain approving review from separate authorized account, merge PR #73.

---

## 2026-05-28 — Claude Code (Sonnet 4.6) — fix/notification-observability

### Objective
Add structured observability to notification provider paths — startup readiness logging and per-call skip warnings — so silent notification failures produce visible log output. No runtime behavior changes, no schema changes, no new dependencies.

### Changes Made
- `api/server.js` — added startup readiness check (Phil's exact design): logs `[Startup] Gmail configured: <bool>` and `[Startup] Resend configured: <bool>` on every startup; emits `[WARN] No outbound notification provider configured` when both are absent
- `api/google.js` — replaced two silent `return` statements in `sendContactEmail()` with structured `console.warn()` calls: one for missing `GOOGLE_GMAIL_USER` / `NOTIFICATION_EMAIL`, one for OAuth token unavailability
- `api/services/email.js` — added `console.warn()` when `NOTIFICATION_EMAIL` absent; added `console.warn()` when `RESEND_API_KEY` absent and falling through to Gmail OAuth
- `api/services/twilioService.js` — no change; existing `console.error` on package-unavailable and send-failure is appropriate for an intentionally feature-flagged service
- `SECURITY.md` — added operational security section documenting that `railway variables` CLI exposes all secret values verbatim; directs all operators to use Railway dashboard instead

### Verification (Truthfulness Rule)
- Command: `cd api && npm ci` → Result: PASSED (0 vulnerabilities)
- Command: `node --check api/server.js api/middleware/auth.js api/routes/admin.js api/routes/api.js api/routes/public.js api/google.js api/services/email.js api/services/twilioService.js` → Result: PASSED (ALL SYNTAX OK)
- Command: `node tests/verify-security-fixes.test.js` → Result: PASSED (48/48)
- Command: `bash scripts/preflight.sh` → Result: PASSED (PRE-FLIGHT PASSED)
- Command: `cd api && npm audit` → Result: PASSED (0 vulnerabilities)

### Security Notes
- No secrets referenced or printed; no auth, CSRF, or session logic changed
- All changes are additive log statements only
- `console.warn` on missing credentials is safe — outputs config state, not secret values

### Remaining Risks
1. **Contact form uses `google.js/sendContactEmail` directly** (`api/routes/api.js` line 107) — Resend is NOT in this call path. Adding `RESEND_API_KEY` to Railway will make `[Startup] Resend configured: true` log, but the contact form notification will still fail silently because it bypasses `services/email.js` entirely. A follow-on PR is needed to route `POST /api/contacts` through `services/email.js/sendLeadNotification` so Resend is tried first. This is a behavior change and requires separate authorization.
2. **Gmail OAuth remains unconfigured** — 5 variables required; deferred per Phil's decision 2026-05-28
3. **`leads.js` unmounted** — `GOOGLE_GMAIL_USER` absence warn in `google.js` will fire if `leads.js` is ever mounted without Gmail credentials

### Recommended Next Task
1. (Phil) Add `RESEND_API_KEY` to Railway → redeploy → verify `[Startup] Resend configured: true` in Railway logs
2. (Phil) Verify live contact form submission delivers notification email
3. (Phil, separate authorization required) Route `POST /api/contacts` through `services/email.js` so Resend is the active path for contact form notifications

---

## 2026-05-31 — Codex — fix/public-navigation-links

### Objective
Repair repo truth after multiple overlapping agent sessions: identify the canonical production checkout, stop agents from using stale clones or the separate Next.js experiment for production fixes, rebase the public navigation repair onto current `origin/main`, and prepare the branch for PR.

### Changes Made
- `api/server.js` — existing branch change retained: static HTML files are served with extension resolution so `/listings` and `/37-advent` can resolve without `.html`.
- `api/routes/public.js` — existing branch change retained: legacy Advent SEO URL redirects to `/37-advent`.
- `docs/CANONICAL_MAP.md` — added canonical repo/domain/stack map and guardrails from local git state plus read-only live probes.
- `AGENTS.md` — added required reference to `docs/CANONICAL_MAP.md` and MalickLand domain guardrails.
- `PROJECT_STATE.md` — refreshed current repo, branch, PR, validation, and stale-checkout status.
- `ARCHITECTURE.md` and `README.md` — corrected frontend file tree and documented `/37-advent` extensionless static serving.
- `TASKS.md` — updated completed PR/test status and added follow-up for broken `/wv/*-county` links.
- `docs/agent-handoff.md` — demoted to deployment-state reference and removed stale PR #64-era source-of-truth language.

### Verification (Truthfulness Rule)
- Command: `git fetch origin --prune` → Result: PASSED.
- Command: `git rebase origin/main` → Result: PASSED.
- Command: `cd api && npm ci` → Result: PASSED (0 vulnerabilities).
- Command: `node --check server.js && node --check middleware/auth.js && node --check routes/admin.js && node --check routes/api.js && node --check routes/public.js` → Result: PASSED.
- Command: `node tests/verify-security-fixes.test.js` → Result: PASSED (48/48).
- Command: `PREFLIGHT_PORT=43137 bash scripts/preflight.sh` → Result: PASSED after rerun; an earlier parallel run failed before `npm ci` completed and was not a code failure.
- Command: local route smoke on port 43138 for `/37-advent` and `/advent-drive-land-hampshire-county-wv` → Result: PASSED (`/37-advent` 200, legacy URL 301 then 200).
- Command: `curl -fsS https://malickland.net/api/health` → Result: PASSED (200 JSON health response).
- Command: live read-only probes for `/listings`, `/37-advent`, and `/listings.html` → Result: VERIFIED current production still has extensionless 404s before this branch is merged.

### Security Notes
- No secrets read or printed.
- No production mutation, deploy, merge, database mutation, or destructive filesystem cleanup performed.
- Cloudflare Worker deploy remains explicitly blocked without human approval and route-ownership decision.

### Remaining Risks
1. PR #76 still needs GitHub CI, review/approval, merge, Railway deploy, and production verification.
2. Homepage county links under `/wv/*-county` still point to missing routes/pages; tracked separately in `TASKS.md`.
3. Old local branches and stale duplicate checkouts still exist; do not delete until unpushed work is reviewed.

### Recommended Next Task
Wait for PR #76 GitHub checks, merge after approval, then verify production `/listings`, `/37-advent`, `/advent-drive-land-hampshire-county-wv`, and `/api/health`.

---

## 2026-05-31 — Codex — chore/post-pr76-doc-refresh

### Objective
Repair post-merge coordination state after PR #76 and PR #77 landed, and reduce future Cursor/Codex drift caused by wrong workspaces, stale duplicate checkouts, and outdated branch-protection claims.

### Changes Made
- `AGENTS.md` — folded the external assistant handoff protocol into the canonical agent instructions so `CODEX_COLLABORATION.md` can be removed instead of maintained as a duplicate source.
- `PROJECT_STATE.md` — updated current production branch to `origin/main` @ `b34e2fb`, recorded PR #77, marked PR #76 production smoke as passed, and corrected branch-protection status to match GitHub API evidence.
- `TASKS.md` — moved public-navigation deploy/smoke out of open work, added branch-protection policy mismatch as the current high-priority decision, and corrected the completed branch-protection item to required status checks only.
- `docs/CANONICAL_MAP.md` — updated canonical branch state, recorded live PR #76 smoke results, and documented PR #77 Cursor workspace guardrails.
- `CODEX_COLLABORATION.md` — removed after preserving its useful handoff protocol in `AGENTS.md`.

### Verification (Truthfulness Rule applies)
- Command: `git fetch origin --prune` → Result: PASSED; `origin/main` advanced to `b34e2fb`.
- Command: `gh pr view 77 --json state,mergedAt,mergeCommit,url,title` → Result: PASSED; PR #77 merged at `2026-05-31T18:11:58Z`, merge commit `b34e2fb`.
- Command: live read-only probes for `/api/health`, `/listings`, `/37-advent`, and `/advent-drive-land-hampshire-county-wv` → Result: PASSED (200, 200, 200, 301 to `/37-advent`).
- Command: `gh api repos/malickland-304/wv-property-intelligence/branches/main/protection` → Result: PASSED; required checks enabled, required PR reviews absent, conversation resolution disabled, admin enforcement disabled.
- Command: `git diff --check` → Result: PASSED.

### Security Notes
- No secrets read or printed.
- No branch protection, production environment, deployment, or database settings changed.
- Local-only stop rules were added in stale duplicate workspaces to prevent future production edits there; those stale checkouts remain unarchived.

### Remaining Risks
1. Cursor still has historical transcripts rooted in `openclaw-system` and stale Documents/GitHub checkouts; every new Cursor handoff must verify `workspace_roots`.
2. Branch protection policy still needs a decision: tighten GitHub settings or keep the lighter policy and document it.
3. `/wv/*-county` links remain a separate route repair item until fixed in its own PR.

### Recommended Next Task
Push this docs refresh branch and open a PR, then decide the branch-protection policy before changing GitHub settings.

---

## 2026-05-31 — Codex — GitHub issue and PR cleanup

### Objective
Audit all open GitHub issues and pull requests, finish stale/superseded PRs with evidence, and leave the GitHub issue/PR surface clean.

### Changes Made
- GitHub PR #60 — commented and closed as stale/unsafe to merge; remote branch `codex/malickland-2-consolidation` deleted.
- GitHub PR #70 — commented and closed as superseded by current `main`; remote branch `copilot/malickland-304-block-npm-install-save` deleted.
- GitHub PR #71 — commented and closed as not viable because the linked Issue #65 is closed and the PR failed CodeQL; remote branch `copilot/malickland-304replace-codeql-exclusion` deleted.
- `PROJECT_STATE.md` — recorded zero open issues / zero open PRs and the cleanup result for PRs #60, #70, and #71.
- `TASKS.md` — removed stale open work that pointed agents at closed Issue #65 and recorded the stale PR cleanup as complete.
- `docs/agent-handoff.md` — corrected OpenHands first-task guidance and branch-protection wording to match current GitHub state.

### Verification (Truthfulness Rule applies)
- Command: `gh issue list --state open --limit 100 --json number,title,url` → Result: PASSED (`[]`).
- Command: `gh pr list --state open --limit 100 --json number,title,url` → Result: PASSED (`[]`).
- Command: `gh pr view 60/70/71 --json state,closed,closedAt` → Result: PASSED (all closed at `2026-05-31T18:24:46Z`).
- Command: `git fetch origin --prune` → Result: PASSED; deleted stale remote PR branches were pruned.

### Security Notes
- No secrets read or printed.
- PR #71 was not merged because it failed CodeQL after removing the global `js/missing-token-validation` false-positive exclusion.
- No branch protection, production deployment, or environment settings changed.

### Remaining Risks
1. Local stale branches still exist and should only be deleted after confirming they have no unpushed work.
2. CodeQL suppression remains broad by design until a fresh narrowing approach passes CodeQL.
3. Branch protection policy mismatch remains a separate decision item.

### Recommended Next Task
Open and merge this docs cleanup PR, then address remaining non-GitHub-open-item work: branch-protection policy, `leads.js`, and `/wv/*-county` links.

---

## 2026-05-31 — Codex — Phil-authorized GitHub surface cleanup

### Objective
Resolve remaining GitHub repository-level cleanup after issues and PRs were closed: branch protection, stale remote branches, security queues, Actions health, and environment truth. This was performed under Phil's explicit instruction to resolve GitHub hygiene today and is recorded as a one-time exception in `DECISIONS.md`.

### Changes Made
- `DECISIONS.md` — recorded Phil's one-time authorization for Codex to execute GitHub metadata hygiene and the branch-protection policy; standing Codex implementation authority was later updated in `DECISIONS.md` on 2026-06-03.
- GitHub branch protection — enabled required conversation resolution on `main` while preserving required checks (`CodeQL`, `verify`, `check`, `CodeScan`, `semgrep-cloud-platform/scan`), `strict=false`, no PR review gate, and no admin enforcement.
- GitHub remote branches — deleted 73 stale non-`main` remote branches with no open PRs attached; only protected `main` remains on `origin`.
- GitHub security queues — verified open code-scanning alerts, Dependabot alerts, and secret-scanning alerts are all zero.
- GitHub Actions — verified recent `main` runs are green; cancelled Copilot dynamic review runs were non-required and from merged PR branches.
- GitHub environments — verified Railway deployment statuses use `alert-laughter / production`; `production` and `copilot` environments exist but do not gate Railway deploys.
- `PROJECT_STATE.md`, `TASKS.md`, and `docs/agent-handoff.md` — updated to match the final GitHub state.

### Verification (Truthfulness Rule applies)
- Command: `gh issue list --state open --limit 100` → Result: PASSED (`[]`).
- Command: `gh pr list --state open --limit 100` → Result: PASSED (`[]`).
- Command: `gh api repos/malickland-304/wv-property-intelligence/branches/main/protection` → Result: PASSED; required conversation resolution enabled, required checks preserved.
- Command: `gh api repos/malickland-304/wv-property-intelligence/code-scanning/alerts -f state=open` → Result: PASSED (0).
- Command: `gh api repos/malickland-304/wv-property-intelligence/dependabot/alerts -f state=open` → Result: PASSED (0).
- Command: `gh api repos/malickland-304/wv-property-intelligence/secret-scanning/alerts -f state=open` → Result: PASSED (0).
- Command: `gh api repos/malickland-304/wv-property-intelligence/branches --paginate` → Result: PASSED; only `main` remains.

### Security Notes
- No secrets read or printed.
- No production deployment or database mutation performed.
- Manual PR review and admin enforcement remain intentionally disabled per `DECISIONS.md` 2026-05-31 while automated checks and conversation resolution remain enforced.
- Production deployments, production secrets, schema-breaking changes, and publication decisions still require Phil's explicit approval.

### Remaining Risks
1. Local stale branches and worktrees remain on this machine; GitHub remote branches are clean.
2. Railway deployment gating is not controlled by GitHub environments; deployment statuses are reported to `alert-laughter / production`.
3. Product backlog items (`leads.js`, `/wv/*-county`, document registry) remain non-GitHub-open-item work.

### Recommended Next Task
Open and merge this final docs PR, then move from GitHub hygiene to product/runtime backlog: `leads.js`, `/wv/*-county`, and OpenHands runtime activation.

---

## 2026-06-03 — Codex — Phil-authorized governance, compliance copy, and contact source fixes

### Objective
Under Phil's explicit instruction, remove the stale Codex audit-only blocker, clean up high-risk MalickLand copy, preserve contact source tags, and fix the preflight port collision that could smoke the wrong local service.

### Changes Made
- `AGENTS.md`, `DECISIONS.md`, `docs/agent-handoff.md` — Codex may now make small scoped repo edits when Phil explicitly authorizes implementation in the current task. Direct `main` pushes, deploys, secrets, production data mutation, and self-authorized architecture/schema changes remain forbidden.
- `app/index.html`, `api/routes/public.js` — replaced AI pricing, valuation, seller-exposure, investment-property, and 2-hour guarantee language with AI-assisted research, listing visibility support, and practical follow-up wording.
- `app/37-advent.html`, `api/db.js`, `api/utils/propertyMarketing.js`, `api/ai-generator.js`, `api/routes/admin.js` — softened Advent and generated marketing language around upside, urgency, investment framing, and value claims; admin display now says Buyer Research Description while preserving the existing JSON key.
- `api/routes/api.js`, `api/google.js` — `/api/contacts` now sanitizes and preserves submitted `source` in the existing `contacts.source` column, includes it in Gmail notification text, and preserves submitted `interest` in the saved/emailed message.
- `tests/verify-security-fixes.test.js` — added regression checks that `/api/contacts` reads/sanitizes source, passes the source variable into the insert, preserves interest in the contact message, and includes source in Gmail notification text.
- `scripts/preflight.sh` — chooses a free local port by default to avoid false smoke results when another service already owns port 3000, falls back to 3000 if dynamic port selection fails, validates the chosen port, and still honors explicit `PREFLIGHT_PORT`.

### Verification (Truthfulness Rule applies)
- Command: `npm ci` in `api/` -> PASSED; 177 packages installed, 0 vulnerabilities.
- Command: `node --check server.js middleware/auth.js routes/admin.js routes/api.js routes/public.js` -> PASSED.
- Command: `node tests/verify-security-fixes.test.js` -> PASSED, 52/52 after review follow-up.
- Command: `bash scripts/preflight.sh` -> PASSED after preflight port fix.
- Command: `bash -n scripts/preflight.sh` -> PASSED.
- Command: `git diff --check` -> PASSED.

### Security Notes
- No secrets read or printed.
- No production deployment, production data mutation, schema migration, or live-service change performed.
- The remaining `investor_description` string is an internal compatibility key; visible admin labeling now uses Buyer Research Description.

### Remaining Risks
1. Compliance wording should still receive broker/legal review before publication.
2. This work was moved from the stale `fix/lead-review-followups` branch onto fresh branch `fix/codex-governance-copy-source` before PR creation.

---

## 2026-06-04 — Claude Code (Sonnet 4.6)

### Objective
Address remaining open items from Issue #85 (Full-Stack Stability Sprint Checklist — Week of 2026-06-01): add `CONTRIBUTING.md`, add `.github/CODEOWNERS`, verify smoke path non-mutation, document stale issue/PR policy.

### Changes Made
- `CONTRIBUTING.md` — created: development setup, branch/PR conventions, required validation steps, smoke script non-mutation guarantee, CI required checks table, security notes, stale issue/PR policy (45-day issues, 21-day PRs, weekly maintainer cadence), coordination document hierarchy, post-merge steps.
- `.github/CODEOWNERS` — created: `* @malickland-304` (sole owner of all files).

### Smoke Path Non-Mutation Verification
- `scripts/smoke-prod.sh` — reviewed; issues only `curl -fsS GET` requests to `/api/health`, `/api/properties/advent-dr-hampshire-wv`, and `/properties/advent-dr-hampshire-wv`. No POST/PUT/DELETE calls. No session mutations. Non-mutating: CONFIRMED.
- `scripts/preflight.sh` — reviewed; starts a local test server with ephemeral `DATABASE_PATH` and issues only `curl -fsS GET` requests to `/api/health`, `/api/properties/advent-dr-hampshire-wv`, and `/properties/advent-dr-hampshire-wv`. Non-mutating: CONFIRMED.

### Verification (Truthfulness Rule applies)
- Command: `node --check` → NOT RUN (no code files changed; CONTRIBUTING.md and CODEOWNERS are documentation/config only).
- Command: `bash scripts/preflight.sh` → NOT RUN (no code changes; smoke script review was a manual read-only inspection).

### Security Notes
- No secrets read or printed.
- No production deployment, production data mutation, schema migration, or live-service change performed.

### Remaining Risks / Requires Human Decision
1. **Required PR review policy** — Issue #85 notes that required PR review is not enabled on `main`. This is a governance decision for Phil Malick. Enabling it would require human review approval on all PRs; automation-first governance may intentionally omit it. No change made here; documented for human decision.
2. **Railway deployment health** — Confirming live Railway deployment health after PR #84 disposition requires production access (malickland.net). Not performed by agent per AGENTS.md OpenHands restrictions. Phil Malick should run `bash scripts/smoke-prod.sh https://malickland.net` to confirm.

### Recommended Next Task
- Phil Malick: decide required PR review policy (issue #85 checklist item 3) and run `bash scripts/smoke-prod.sh https://malickland.net` to confirm production health (checklist item 5).

---

## 2026-06-10 — Claude Code (Opus 4.8)

### Objective
Give the public "MalickLand Assistant" homepage chat widget a backend. The widget
(`app/index.html`) POSTs to `/api/chat`, but no such route existed on `main`, so the
button 404'd in production. Implemented option (A): a public, rate-limited, same-origin
`POST /api/chat` that reuses the gateway-aware AI plumbing merged in PR #90.

### Changes Made
- `api/ai-generator.js` — generalized `requestChat(messages, model, endpoint, options)` to support a `json:false` free-text mode (no `response_format`, returns raw string). Extracted the provider-resolution + model-failover core into `callProvider()`; `callAI()` is now a thin `{json:true}` wrapper (behavior identical to before). Added and exported `generateChatReply()` — the free-text caller that reuses the exact same gateway routing + failover.
- `api/utils/chatAssistant.js` — NEW. Pure helpers: `buildChatSystemPrompt()` (strict brokerage-safe system prompt — no ROI/appreciation/legal/tax/financing claims, never invents listings/prices, routes valuations to a CMA and humans to Phil) and `sanitizeChatMessages()` (drops any client-supplied `system` role, whitelists user/assistant, coerces+trims content, caps per-message/total length and turn count). Exports `FALLBACK_REPLY`.
- `api/routes/chat.js` — NEW. `createChatRouter()` factory (mirrors `createLeadsRouter`). Handles `POST /`: sanitize → require ≥1 user message (else 400) → safe-by-default fallback when no AI key → inject server-side system prompt → `generateChatReply()` → `{ reply }`. Upstream failure → 502 with a usable `reply` and a server-side log.
- `api/middleware/rate-limits.js` — added `chatRateLimit` (15/min/IP) and exported it.
- `api/server.js` — imported `createChatRouter`; mounted `app.use('/api/chat', requireLeadJson, requireLeadSameOrigin, createChatRouter())` directly after `/api/leads` (same JSON + same-origin guards; before the generic `/api` mount).
- `scripts/preflight.sh` — added a `/api/chat` smoke step (sends a same-origin POST; asserts HTTP 200 + a `reply` field with NO AI key configured — proves safe-by-default).
- `tests/chat-assistant.test.js` — NEW. 14 pure unit tests for the sanitizer (incl. system-role-stripping injection defense and the bounding logic) and the brokerage-safe prompt.
- `api/.env.example` — clarified the AI keys now also power the public assistant and that both features degrade gracefully when unset.
- `TASKS.md`, `DECISIONS.md` — recorded the task and the A-vs-B decision.

### Verification (Truthfulness Rule applies) — all run this session
- Command: `node --check` on server.js, ai-generator.js, routes/chat.js, routes/{api,public,admin}.js, middleware/{auth,rate-limits}.js, utils/chatAssistant.js → PASSED (all).
- Command: `cd api && npm ci` → PASSED (added 177 packages, audited 178, **found 0 vulnerabilities**).
- Command: `node tests/verify-security-fixes.test.js` → PASSED (52/52).
- Command: `node tests/ai-generator-routing.test.js` → PASSED (12/12; the generalized `requestChat`/new `callProvider` did not change provider-resolution behavior).
- Command: `node tests/chat-assistant.test.js` → PASSED (14/14).
- Command: `bash scripts/preflight.sh` → PASSED (incl. new assistant smoke; HTTP 200 + fallback reply with no AI key).
- Manual runtime (local server, no AI key) → no Origin **403**, bad Origin **403**, non-JSON **415**, empty messages **400**, system-role-only **400** (stripped → no user msg), system+user **200** (system stripped, runs), valid user **200** (fallback body), GET **404**.

### Security Notes
- No secrets read, printed, or committed. No production deploy, no schema/DB change.
- Endpoint is public but defended in depth: same-origin + JSON guards (reused from the lead routes), per-IP rate limit, client-`system`-role stripping (prompt-injection defense), server-injected system prompt the client cannot override, and capped input/output to bound spend.
- Safe-by-default: with no `AI_GATEWAY_API_KEY`/`OPENAI_API_KEY`, `/api/chat` returns a brokerage-safe fallback (no crash) — important because `main` auto-deploys to Railway. The endpoint stays a no-op cost-wise until Phil sets the key, matching the PR #90 admin-generator pattern.

### Remaining Risks / Requires Human Decision
1. **Phil approval + merge** — per AGENTS.md, Phil Malick is the sole merge authority. PR opened; NOT merged.
2. **AI key in Railway** — the assistant only answers live once `AI_GATEWAY_API_KEY` (preferred) is set in the Railway `alert-laughter` project. Until then it serves the safe fallback.
3. **No live listing context (by design)** — the assistant is advisory only; it is instructed not to invent specific inventory/prices and to send specifics to the listings page or Phil. Wiring a small read-only listings context is a possible follow-up (separate PR).
4. **CSP** — the widget fetch is same-origin (`connectSrc 'self'`), so no CSP change was needed; the outbound AI call is server-side.

### Recommended Next Task
- Phil: review/approve the PR; if approved and merged, set `AI_GATEWAY_API_KEY` in Railway and smoke `POST /api/chat` on production with a same-origin request.

---

## 2026-06-17 — Claude Code (Opus 4.8)

### Objective
Execute the agreed post-Phase-0 order: (1) docs PR correcting production truth to the Hostinger VPS, (2) add the Codex gatekeeper protocol to AGENTS.md, (3) add a manual lead-pipeline smoke checklist, (4) Railway twin audit, (5) rotate the weak VPS `ADMIN_PASSWORD`.

### Changes Made
- **PR #98** (`docs/vps-production-truth`) — docs-only, 3 commits:
  - production-truth truth-up across README, ARCHITECTURE, CONTEXT, PROJECT_STATE, QA_CHECKLIST, AGENTS, CONTRIBUTING, SECURITY, `docs/CANONICAL_MAP.md`, `docs/agent-handoff.md`, `.openhands/instructions.md` — Railway → Hostinger VPS (Docker+Traefik); deploy is **MANUAL** (merge ≠ deploy). Appended a 2026-06-17 migration entry to `DECISIONS.md` (rollback = Railway twin on standby); added a Railway decommission task to `TASKS.md`.
  - `AGENTS.md` — replaced the stale "External Assistant / Codex Handoff Protocol" with the **Codex gatekeeper protocol** (READY criteria, CLAUDE HANDOFF + Codex VERDICT formats, live-verify commands incl. VPS deploy-SHA).
  - new `docs/SMOKE_CHECKLIST.md` (lead capture → Resend → delivered, with required test-row cleanup); referenced from QA_CHECKLIST + agent-handoff.
- **Prod ops (VPS — not a repo change):** rotated the weak `ADMIN_PASSWORD` in `/docker/wv-property-intelligence/.env` (28-char random alnum) + `docker compose up -d --force-recreate`. Backup `.env.bak-adminpw-20260617` (perms 600) retained for rollback. New password delivered to Phil out-of-band (not recorded here).

### Verification (Truthfulness Rule applies)
- Live prod (SSH + DNS + curl, 2026-06-17): `GET /api/health` → 200 served by `31.97.58.203`; container `wv-property-intelligence:vps` healthy; VPS `src` HEAD == `origin/main` == `b9d1198`; Traefik routers `Host(malickland.net)||Host(www.malickland.net)` → `:3000`; apex A → `31.97.58.203`; volume `wv-property-intelligence_wv-data` → `/data`.
- Smoke-checklist routes/env/log strings checked against source (`api/routes/api.js`, `api/services/email.js`, `api/server.js`).
- PR #98 checks: **9/9 PASS** (CodeQL, CodeQL-JS, Semgrep, Sourcery, verify, check, CodeScan, validate-api-docs, Analyze-actions); `mergeable`; `mergeStateStatus=BLOCKED` (awaiting Codex VERDICT + Phil approval). NOT merged.
- ADMIN_PASSWORD rotation: after force-recreate → container healthy ~9s, `/api/health` 200; live `POST /admin/login` new password → **302** (success), wrong password → **200/Incorrect** (negative control). Auto-rollback guard armed (restore backup on non-302) — not triggered.

### Security Notes
- No secret values printed or committed. `.env` not echoed; only key presence/length checked. New admin password handed to Phil directly, not stored in the repo or this ledger.
- No code changed → the docs PR cannot affect runtime. Only prod change = the approved, reversible ADMIN_PASSWORD rotation.
- Per `SECURITY.md`, the Railway twin still holds a copy of the OLD weak `ADMIN_PASSWORD` — retire/rotate it as part of the Railway decommission.

### Remaining Risks / Requires Human Decision
1. **PR #98** — awaiting Codex `VERDICT: READY` + Phil merge. Docs-only; no deploy intended (VPS stays `b9d1198`).
2. **Railway twin audit (Task 4)** — blocked on `railway login` (CLI token expired). Phil runs `railway login`; then audit the old DB for pre-migration leads → standby-vs-shutdown.
3. **Backup hygiene** — `.env.bak-adminpw-20260617` (old weak password, root-only) — delete once Phil confirms the new password is saved/working.

### Recommended Next Task
- Phil: save the new admin password; run `railway login` to unblock the twin audit. Then Codex verifies PR #98 → Phil merges → (optional) manual VPS deploy of docs → Railway standby/shutdown decision.

---

## 2026-06-17 — Codex (GPT-5)

### Objective
Record the 37 Advent Dr closed sale at `$170,000` and add Phil's `$299`
transaction administration fee disclosure for real-estate brokerage
transactions only, excluding standalone consulting/advisory services.

### Changes Made
- `api/db.js` — updated the 37 Advent seed/migration from active/listed at
  `$219,900` to sold/closed at `$170,000`, with `mls_status='sold'` and
  `sold_at='2026-05-29'`.
- `app/37-advent.html` — converted the page from active-property CTAs to a
  closed-sale page that routes visitors toward similar WV properties.
- `app/index.html` and `app/listing.js` — added brokerage-only `$299`
  transaction administration fee disclosure, explicitly excluding standalone
  consulting/advisory services; listing detail pages show "Closed at" wording
  for sold listings.
- `api/utils/chatAssistant.js` and `api/ai-generator.js` — added the same
  brokerage-only fee rule to generated/assistant copy guardrails.
- `api/utils/validators.js` — corrected the 37 Advent lead address from Romney
  to Augusta, WV 26704.
- `app/admin.html` — replaced stale 37 Advent / `$219,900` example placeholders
  with neutral examples.

### Verification (Truthfulness Rule applies)
- Command: `node --check api/db.js api/ai-generator.js api/utils/chatAssistant.js api/utils/validators.js api/routes/public.js` → PASSED.
- Command: `node --check app/listing.js` → PASSED.
- Command: `DATABASE_PATH=/private/tmp/wv-admin-fee-smoke-2.db node -e ...` → PASSED; seeded 37 Advent as `status=sold`, `price=170000`, `mls_status=sold`, `sold_at=2026-05-29`.
- Command: `node tests/chat-assistant.test.js` → PASSED (14/14).
- Command: `node tests/verify-security-fixes.test.js` → PASSED (53/53).
- Command: `node tests/lead-notifications.test.js` → PASSED (6/6).
- Command: `git diff --check` → PASSED.

### Security Notes
- No secrets read, printed, or committed.
- No production deployment, live database mutation, Railway change, or VPS
  environment-variable change performed.
- `npm ci` was run in the isolated worktree to install test dependencies; npm
  reported one high-severity audit finding in the existing dependency tree.

### Remaining Risks / Requires Human Decision
1. ✅ Resolved (Phil confirmed): close date is `2026-05-29`; the seed/migration, packet, and ledger now use it.
2. Broker/legal review should confirm the exact `$299` fee disclosure wording
   before public deployment.

---

## 2026-06-17 — Claude Code (Opus 4.8) — #101 takeover (Codex review fixes)

### Objective
Phil handed #101 to me. Resolve Codex's review threads on the Advent-close + $299-fee PR and drive it to a clean, mergeable state. Do not deploy.

### Changes Made (on top of the Codex/Gemini commit)
- `api/utils/validators.js` — closed-sale "Reference page" URL → `/37-advent` (served landing) instead of active-only `/properties/:id`.
- `api/routes/leads.js` — `getPropertyBySlug` now matches `status IN ('active','sold')`, so sold-Advent leads keep the real `property_id` rather than the `id:null` fallback.
- `scripts/smoke-prod.sh` — restored listing-API coverage via the **active** Advent Dr Lot (`advent-dr-lot-hampshire-wv`), plus `/api/health`, `/`, `/37-advent`.
- `app/index.html` — `listings-off` CSS no longer hides `a[href="/37-advent"]`, so the closed-sale link stays reachable when public listings are off.
- `listings/advent-dr-hampshire-wv/{data.json,README.md}` — packet source-of-truth → **sold / $170,000**, with `description`/`marketing_description` rewritten to closed-sale framing.
- `api/db.js` + this ledger — **close date corrected to `2026-05-29`** (Phil confirmed; was `2026-06-17`).

### Verification (Truthfulness Rule applies — actually run this session)
- `node tests/verify-security-fixes.test.js` → PASSED (54).
- `node tests/lead-notifications.test.js` → 6 passed; `email.test.js` → 10; `chat-assistant.test.js` → 14; `ai-generator-routing.test.js` → 18.
- `bash scripts/preflight.sh` → PRE-FLIGHT PASSED.

### Security / Compliance Notes
- No secrets read/printed/committed. No deploy, no live-DB mutation, no Railway/VPS change. VPS unchanged at `b9d1198`.
- $299 fee wording confirmed broker-approved by Phil; it must also appear in the real representation/closing/invoice paperwork, not only the website.

### Remaining (deploy-time, not merge)
1. Confirm the sale **price** ($170,000) before deploy (Phil corrected only the date).
2. At deploy, UPDATE the live 37 Advent DB row — the `db.js` change is seed-only and does not touch the existing live record.

---

## 2026-06-18 — Codex (GPT-5) — Agent state framework / anti-loop ledger

### Objective
Create a durable framework so agents stop asking Phil to re-answer already-closed gates. The immediate trigger was repeated re-litigation of the Advent close, fee approval, Railway state, and #102 status after those facts were already verified.

### Changes Made
- `AGENTS.md` — added the **State Ledger Rule**: agents must read `PROJECT_STATE.md` before asking Phil for status, treat resolved facts/closed gates as closed, and ask only against explicit open gates.
- `PROJECT_STATE.md` — refreshed stale `b9d1198` / PR #97 state to current `origin/main` @ `b6eaefa`, live VPS @ `e7c2114`, and added the Agent State Ledger with resolved facts, closed gates, and open gates.
- `DECISIONS.md` — updated the VPS/Railway decisions to reflect the actual current state: production remains manual VPS deploy; Railway auto-deploy is disabled; Railway deployments are removed.
- `TASKS.md` — changed Railway from active decommission work to retention-window final deletion; recorded Advent close, smoke fix, and Railway auto-deploy disable as completed.
- `docs/CANONICAL_MAP.md` — refreshed production branch/live VPS/Railway truth so agents do not use stale `b9d1198` or "Railway standby" language as current.

### Verification (Truthfulness Rule applies)
- `git fetch origin` before work → succeeded.
- Fresh worktree created from `origin/main` @ `b6eaefa`.
- `rg` / targeted reads confirmed stale state references before patching.
- `git diff --check` → PASSED.
- Stale-state search across `AGENTS.md`, `PROJECT_STATE.md`, `DECISIONS.md`, `TASKS.md`, and `docs/CANONICAL_MAP.md` → no current-state stale `b9d1198` / Railway-auto-deploy-open references remain.
- `node tests/verify-security-fixes.test.js` → PASSED (54/54).
- `cd api && npm ci` → PASSED; npm reported one existing high-severity audit item in the dependency tree.
- `bash scripts/preflight.sh` → PASSED.

### Security / Compliance Notes
- Documentation/governance only; no runtime app code changed.
- No secrets read or printed.
- No deploy, Railway mutation, live DB mutation, or production environment change.

### Remaining Open Gates
1. WV real estate license number for public funnel materials, unless source material already contains it.
2. Sheila-approved alternate marketing/footer wording only if different from the live site disclosure.
3. Railway hard-delete and `railway.json` removal after the 30-90 day retention window.

---

## 2026-06-18 — Claude Code (Opus 4.8)

### Objective
Apply the State Ledger Rule (#104): verify the one actionable open gate — the WV license number — instead of asking, and update the canonical ledger (`PROJECT_STATE.md`).

### Changes Made
- Verified **WV license `WV0029577`** against the WV REC Active Salesperson Roster (10.25): `PHILIP MALICK · WV0029577 · Salesperson · WV Real Estate Agency · malickland@icloud.com · 501 E Main St, Romney, WV 26757` — all match. CLAIMED (from Gemini's funnel `build_pack.py`) → VERIFIED → FACT.
- `PROJECT_STATE.md`: moved the WV license # from Open gates → Resolved facts (with roster proof) + Closed gates; added the finalized content-funnel-pack fact; replaced the funnel "wording" open gate with a "publish" gate (Phil) + an optional Sheila-wording note; refreshed the last-verified line to `f821774`.
- Finalized the content funnel pack disclosure to the live broker-approved block across PDF + `/start` + emails (pack at `~/Documents/MalickLand_Content_Funnel_Pack_2026-06-17/`, outside this repo).
- Deprecated the stopgap `~/MALICKLAND_STATE_LEDGER.md` to a pointer at this canonical `PROJECT_STATE.md`.

### Verification (Truthfulness Rule applies)
- WV REC roster: downloaded `SP ACTIVE 10.25.xlsx` from `rec.wv.gov`, parsed with openpyxl → exact match (above).
- Funnel PDF: `pypdf` extract confirms `WV Real Estate Agency, LLC` + `Sheila Judy` + `WV0029577` + `Equal Housing`.
- No deploy, no prod/Railway/DB mutation. VPS unchanged `e7c2114`; Railway twin still dark.

### Remaining Open Gates
1. Funnel packet publish (Squarespace `/start`, PDF lead-magnet, welcome emails) — owner Phil.
2. Optional alternate marketing/footer wording from Sheila — only if different from the current live-aligned block (not blocking).
3. Railway hard-delete + `railway.json` removal after the 30-90 day retention window — owner Phil.

---

## 2026-06-18 — Codex (GPT-5) — Agent triage protocol

### Objective
Turn the anti-loop framework into an executable triage path so Phil does not have to copy/paste status between agents.

### Changes Made
- `scripts/agent-triage.sh` — added a read-only command that prints resolved facts, open gates, local git state, open GitHub PRs, live production health, and the question rule.
- `docs/AGENT_TRIAGE_PROTOCOL.md` — added the durable cross-agent triage protocol and Squarespace authentication boundary.
- `AGENTS.md` — made the triage command mandatory before asking Phil to relay another agent's status.
- `PROJECT_STATE.md` — added the triage entrypoint to the state ledger.
- `TASKS.md` — marked the agent triage protocol complete.

### Verification (Truthfulness Rule applies)
- Command: `git diff --check` → Result: PASSED.
- Command: `bash -n scripts/agent-triage.sh` → Result: PASSED.
- Command: `bash scripts/agent-triage.sh` → Result: PASSED; printed resolved facts/open gates, local git state, GitHub open PRs (0 after #106 merged), and live production `/api/health` + `/api/config`.

### Security Notes
- The triage script is read-only and uses public GitHub API reads plus public production health/config endpoints. It does not read secrets, mutate GitHub, mutate production, or deploy.

### Remaining Risks
- This protocol cannot make Claude and Codex share private chat state directly. It prevents relay loops by forcing agents to read durable repo/GitHub/live state first.

### Recommended Next Task
Open a small PR against current `origin/main` so every future agent has the executable triage entrypoint.

---

## 2026-06-18 — Codex (GPT-5) — Persistent listing uploads

### Objective
Remove the repo-side blocker that made admin-uploaded listing photos depend on the container filesystem instead of persistent VPS storage.

### Changes Made
- `api/helpers.js` — made listing storage configurable with `LISTINGS_ROOT`, defaulting to the existing repo `listings/` path for local development.
- `api/server.js` — serves `/images/*` from the shared `LISTINGS_ROOT`.
- `api/ai-generator.js` — creates the listing directory and writes `listing.json` through `safeListingPath()` so AI output follows the configured listing root.
- `api/docker-entrypoint.sh` / `api/Dockerfile` — ensure `/data/listings` exists on persistent-volume deployments and remove stale Railway-only wording.
- `tests/verify-security-fixes.test.js` — added checks that uploads, image serving, and AI listing JSON all use the shared configurable listing root.
- `README.md`, `ARCHITECTURE.md`, `QA_CHECKLIST.md`, `PROJECT_STATE.md`, `TASKS.md`, `AGENTS.md` — documented `LISTINGS_ROOT=/data/listings` as the VPS target and kept deploy/migration as an explicit human-approved production step.

### Verification (Truthfulness Rule applies)
- Command: `git diff --check` → Result: PASSED.
- Command: `node --check api/helpers.js && node --check api/server.js && node --check api/ai-generator.js && sh -n api/docker-entrypoint.sh` → Result: PASSED.
- Command: `node tests/verify-security-fixes.test.js` → Result: PASSED (57/57).
- Command: `cd api && npm ci` → Result: PASSED; npm reported one existing high-severity audit item.
- Command: `LISTINGS_ROOT=/tmp/wv-listings-test node -e "..."` → Result: PASSED (`/tmp/wv-listings-test`).
- Command: `bash scripts/preflight.sh` → Result: PASSED.

### Security Notes
- No secrets read, printed, or changed.
- No production deploy, VPS mutation, DB mutation, or Railway mutation.
- The live deployment remains gated: set `LISTINGS_ROOT=/data/listings`, migrate any existing `/workspace/listings` files, restart, then verify `/images/*` paths.

### Remaining Risks
- Existing live uploads, if any, still need a one-time migration into `/data/listings` during a Phil-approved deploy window.
- Google Drive remains the off-box media backup path; this change only makes VPS-local storage survive container recreate.

### Recommended Next Task
Open PR for review. After merge, schedule a controlled VPS deploy/migration only with explicit Phil approval.

---

## 2026-06-18 — Claude (Opus 4.8) — Public assistant cost-control flag (clean extraction)

### Objective
Land the `PUBLIC_ASSISTANT_ENABLED` flag as a focused PR off current `origin/main`. The flag was developed earlier (Codex, 2026-06-14) but sat as uncommitted WIP on the stale `feat/listings-feature-flag` branch (10 commits behind main, tangled with already-merged route aliases and local strays). This extracts the feature cleanly and drops the redundant/stale pieces.

### Changes Made (5 files, feature only)
- `api/featureFlags.js` — add `publicAssistantEnabled()` (default ON; `PUBLIC_ASSISTANT_ENABLED=false` → canned reply, zero LLM spend on anonymous visitors). Admin AI generator unaffected.
- `api/routes/chat.js` — early-return the canned `FALLBACK_REPLY` when the flag is off, before any provider call; safe-by-default header comment now includes the direct Anthropic path.
- `api/routes/admin.js` — admin AI disabled-state copy/tooltip/error mentions `ANTHROPIC_API_KEY` (recommended) alongside `AI_GATEWAY_API_KEY` / `OPENAI_API_KEY`.
- `scripts/preflight.sh` — wire `tests/public-assistant-flag.test.js` into the preflight gate.
- `tests/public-assistant-flag.test.js` (new) — stubs the AI provider; asserts disabled → 0 calls + canned reply; enabled/default/true → provider called.

### Deliberately excluded (kept the PR focused)
- `api/routes/public.js` `/contact` `/about` `/search` aliases + their `verify-security-fixes.test.js` assertion — already on `origin/main` (verified present).
- `AGENTS.md` Codex-gatekeeper handoff-format doc update — net-new but process-doc churn; deferred to a separate docs PR.
- Local strays `compose.override.yml`, root `package-lock.json` — not part of the feature; left on the WIP branch.

### Verification (Truthfulness Rule applies — clean worktree off origin/main @ 345d509, after `cd api && npm ci`)
- `node --check` server.js / routes/chat.js / routes/admin.js / featureFlags.js → PASSED.
- `node tests/public-assistant-flag.test.js` → 3/3 PASSED.
- `node tests/chat-assistant.test.js` → 14/14 PASSED.
- `node tests/ai-generator-routing.test.js` → 18/18 PASSED.
- `node tests/verify-security-fixes.test.js` → 57/57 PASSED (matches main baseline — no regression from dropping the redundant alias hunk).
- `bash scripts/preflight.sh` → PRE-FLIGHT PASSED (incl. new flag regression + safe-by-default `/api/chat` no-key smoke).

### Security Notes
- No secrets read, printed, committed, or changed. No production/VPS/DB mutation.
- `npm ci` on this base reports the pending high-sev multer advisory — that is main's state, remediated separately by PR #111 (out of scope here).

### Remaining Risks / Requires Human Decision
1. Merge — gated on Codex VERDICT (gatekeeper protocol) + Phil approval.
2. Deploy — Phil's manual VPS gate; merge ≠ deploy. To actually cut anonymous-visitor AI spend in prod, set `PUBLIC_ASSISTANT_ENABLED=false` in the VPS env after deploy.

### Recommended Next Task
Codex verifies the PR via GitHub; on READY, Phil merges. Optional follow-ups: small docs PR for the AGENTS.md gatekeeper-format update; gitignore the two local strays.

---

## 2026-06-18 — Claude (Opus 4.8) — #112 follow-up: listings-aware fallback (Codex P2)

### Objective
Resolve Codex P2 on PR #112 (`api/routes/chat.js:50`): when the public assistant is disabled (or no AI key / upstream failure) AND public listings are off (the current default), the canned `FALLBACK_REPLY` still told visitors to "browse current WV listings" — a dead end, since `/listings`, `/search`, `/listing/*`, `/wv/*` redirect/empty when `publicListingsEnabled()` is false.

### Changes Made
- `api/utils/chatAssistant.js` — added `buildFallbackReply(listingsEnabled)` that appends the "browse listings" pointer only when listings are live; `FALLBACK_REPLY` is now `buildFallbackReply(true)` (unchanged default copy / client parity). Exported `buildFallbackReply`.
- `api/routes/chat.js` — all four fallback returns (assistant-disabled, no-AI-key, empty reply, upstream error) now use `buildFallbackReply(publicListingsEnabled())`, so none point to hidden inventory. Imported `publicListingsEnabled`.
- `tests/public-assistant-flag.test.js` — disabled-case assertions are now listings-aware; added a dedicated case proving disabled + `PUBLIC_LISTINGS_ENABLED=false` omits the listings pointer while keeping the contact path and zero provider calls.

### Verification (Truthfulness Rule applies — worktree off origin/main @ 345d509, after `cd api && npm ci`)
- `node --check` routes/chat.js, utils/chatAssistant.js → PASSED.
- `node tests/public-assistant-flag.test.js` → 7/7.
- `node tests/chat-assistant.test.js` → 14/14.
- `node tests/ai-generator-routing.test.js` → 18/18.
- `node tests/verify-security-fixes.test.js` → 57/57.
- `bash scripts/preflight.sh` → PRE-FLIGHT PASSED.

### Note
- `publicListingsEnabled()` currently defaults **OFF** (inventory cleanup), so this fixes the DEFAULT prod path, not just an edge case.
## 2026-06-18 — Claude Code (Opus 4.8) — fix/multer-dos-advisory

### Objective
Remediate the high-severity `multer` DoS advisory (production dependency powering admin photo upload). Two advisories: GHSA-72gw-mp4g-v24j (DoS via deeply nested field names) and GHSA-3p4h-7m6x-2hcm (DoS via incomplete cleanup of aborted uploads); affected `multer` 1.0.0–2.1.1. This postdated the 2026-05-31 "0 vulnerabilities" audit, so `PROJECT_STATE.md` was stale on that point.

### Changes Made
- `api/package-lock.json` — `npm audit fix` bumped `multer` 2.1.1 → **2.2.0** (lockfile-only; non-`--force`, no breaking major bump). `api/package.json` caret `^2.1.1` already admits 2.2.0; per AGENTS.md the lockfile is canonical and installs are `npm ci`-only, so the manifest floor was intentionally left unchanged rather than hand-editing the lockfile or running `npm install` to resync a floor bump.
- `PROJECT_STATE.md` — updated the `npm audit` line and the GitHub-security-queues note to record the advisory + remediation.
- `WORK_LOG.md` — this entry.
- Done in an isolated git worktree branched off `origin/main` @ `0da3357`, then **rebased onto `origin/main` @ `345d509`** (after PRs #108/#109 merged) with the `PROJECT_STATE.md` / `WORK_LOG.md` coordination-file conflicts resolved by combining both sides; all gates re-run on the rebased base (below). Phil's uncommitted WIP on `feat/listings-feature-flag` was left untouched.

### Verification (Truthfulness Rule applies)
- Command: `npm ci` (api/) → PASSED — 178 pkgs; lock⇄package.json consistent; deterministically installs multer 2.2.0.
- Command: `npm audit` (api/) → PASSED — found 0 vulnerabilities (JSON totals high 0 / critical 0).
- Command: `npm audit --omit=dev` (api/) → PASSED — found 0 vulnerabilities (prod-only high 0 / critical 0).
- Command: `node --check` on server.js, db.js, middleware/auth.js, routes/{api,public,admin}.js → PASSED (all parse; multer 2.2.0 resolves).
- Command: `bash scripts/preflight.sh` → PASSED ("PRE-FLIGHT PASSED", exit 0).
- Command: `node tests/verify-security-fixes.test.js` → PASSED — 57/57 (on rebased base; suite grew 54→57 via #108).
- Live upload round-trip (server on temp DB + ephemeral port, multer 2.2.0): authed + CSRF + valid JPEG → HTTP 200 `{"ok":true,"filename":…}` with raw/compressed/mls files written; authed + no CSRF → 403; anonymous → 403.

### Security Notes
- Middleware order for `POST /admin/upload/:slug` (read from `api/server.js:153` + `api/routes/admin.js:318`): app-level `doubleCsrfProtection` (csrf-csrf) → `requireAuth` → `requireCsrf` → `uploadRateLimit` → `upload.single('photo')` (**multer LAST**). multer parses the body **after** auth + CSRF + rate-limiting — the DoS surface is unreachable without a valid admin session + CSRF token (empirically: anon and no-CSRF requests both 403 before any file is processed). No ordering regression — source is `origin/main`, unchanged by a lockfile bump.
- multer 2.1.1 → 2.2.0 is a minor, API-compatible release (`diskStorage`, `single`, `limits`, `fileFilter` unchanged).

### Remaining Risks
- None identified for this change. Re-query GitHub code-scanning / Dependabot / secret-scanning queues after merge to confirm the Dependabot alert clears.
- **Not deployed** — deploy to the Hostinger VPS is Phil's gate (merge ≠ deploy).

### Recommended Next Task
Per External Assistant / Codex Handoff Protocol: Codex independently verifies (gh pr view / gh pr checks / reviewThreads unresolved=0 / VPS SHA unchanged) and issues the READY/NOT READY verdict. Claude does not self-declare ready.

---

## 2026-06-18 — Codex — VPS production proof cleanup after Railway false positive

### Objective
Clean up the stale Railway-production documentation and add a repeatable proof gate after a Railway deployment was incorrectly treated as the live `malickland.net` deploy target. The live site is the Hostinger VPS at `31.97.58.203`; the old Railway twin is deleted.

### Changes Made
- `scripts/verify-vps-prod.sh` — new read-only proof script that checks DNS, VPS source SHA, container health, `/api/health`, `/api/config`, and `scripts/smoke-prod.sh`.
- `scripts/agent-triage.sh` — now prints DNS and VPS SHA/container proof when SSH is available, not just HTTP health.
- `AGENTS.md`, `docs/CANONICAL_MAP.md`, `docs/agent-handoff.md`, `docs/AGENT_TRIAGE_PROTOCOL.md` — production proof now requires VPS SHA/container state; Railway deployments and GitHub deployment environments are explicitly not production proof.
- `PROJECT_STATE.md`, `TASKS.md` — updated live SHA to `24ee74b`, closed stale `/start`, `multer`, public-assistant, and homepage dynamic HTML safety deploy gates, and recorded the VPS proof guardrail.
- `railway.json`, `railway.toml` — removed dead Railway deployment config after the linked old service was verified absent.
- `README.md`, `ARCHITECTURE.md`, `QA_CHECKLIST.md`, `DECISIONS.md` — documented the strict VPS proof command and the reason for the guardrail.

### Verification (Truthfulness Rule applies)
- Command: `EXPECTED_SHA=24ee74b378df0fa296876abca1699a36baacc0fe bash scripts/verify-vps-prod.sh` → PASSED.
- Command: `EXPECTED_SHA=24ee74b bash scripts/verify-vps-prod.sh` → PASSED (short-SHA prefix accepted after minimum-length check).
- Command: VPS `docker compose build --no-cache && docker compose up -d` → PASSED; final strict proof showed image `955c295f...` created `2026-06-18T16:24:00Z`, after the checked-out source commit.
- Command: `bash scripts/agent-triage.sh` → PASSED.
- Command: `bash scripts/preflight.sh` → PASSED.
- Command: `node tests/verify-security-fixes.test.js` → PASSED, 57/57.
- Command: `railway service status` from canonical checkout → linked old service not found.
- Command: `gh api repos/malickland-304/wv-property-intelligence/environments --paginate` → only `copilot` remains.

### Security Notes
- No production secrets printed or read. No database write performed. VPS was aligned from the deployed #113 branch SHA to the #113 squash commit on `origin/main`, then rebuilt/restarted and live-smoked.

### Remaining Risks
- Off-Railway backup from 2026-06-17 remains retained for rollback/audit; it is not in the repo.

### Recommended Next Task
Open and merge this docs/guardrail PR so future agents cannot confuse Railway health with live `malickland.net` production proof.

---

## 2026-06-18 — Codex — Document Registry Phase 1 spec

### Objective
Deliver the open Phase 1 Document Registry spec from `TASKS.md` so implementation can proceed without inventing schema, approval states, or AI extraction contracts mid-build.

### Changes Made
- `docs/DOCUMENT_REGISTRY_SPEC.md` — added the Phase 1 build contract: document/version/claim/event/audit tables, state machines, `/api/documents` route skeleton, AI extraction JSON contract, security requirements, phase boundaries, and implementation acceptance criteria.
- `TASKS.md` — moved the spec task to Completed, recorded the merged HTTP integration smoke test, and updated the Document Registry implementation task to depend on `docs/DOCUMENT_REGISTRY_SPEC.md`.
- `WORK_LOG.md` — this entry.

### Verification
- Documentation/spec-only change in this PR; no runtime code, schema migration, deployment config, production secrets, or VPS access.
- Required validation before opening PR: `git diff --check`; `bash scripts/preflight.sh`; `node tests/verify-security-fixes.test.js`.

### Remaining Risks
- Document Registry implementation remains open: SQLite migrations, `/api/documents` API skeleton, state-transition helpers, audit writes, extraction validation, and tests.
- The spec intentionally does not enable Google Drive sync, Gmail intake, AI review UI, or production deployment.

### Recommended Next Task
Implement the Phase 1 Document Registry skeleton from `docs/DOCUMENT_REGISTRY_SPEC.md` in a separate branch with focused tests.

---

## 2026-06-18 — Codex — CORS origin restriction review

### Objective
Close the open `TASKS.md` item asking whether `cors()` without an origin list is appropriate as API scope grows.

### Changes Made
- `tests/http-smoke.test.js` — extended the real HTTP smoke to start the app with `CORS_ORIGIN=https://trusted.example`; verified trusted origins receive `Access-Control-Allow-Origin`, untrusted origins do not, untrusted lead POSTs are rejected by `requireLeadSameOrigin`, and allowlisted cross-origin lead POSTs still work.
- `TASKS.md` — moved CORS origin restriction review to Completed with the tested behavior.
- `WORK_LOG.md` — this entry.

### Verification
- Required before PR: `node tests/http-smoke.test.js`, `bash scripts/preflight.sh`, `node tests/verify-security-fixes.test.js`, and `git diff --check`.

### Security Notes
- No runtime policy change was needed. Existing behavior is allowlist-based via `CORS_ORIGIN`; browser CORS access and lead/chat origin acceptance share that allowlist through `expectedLeadOrigins()`.
- No secrets, production config, or VPS state changed.

### Recommended Next Task
Continue with either the Twilio-path cleanup or the Document Registry implementation skeleton, depending on whether the next chunk should be low-risk cleanup or feature foundation.

---

## 2026-06-18 — Codex — Document Registry Phase 1 implementation skeleton

### Objective
Implement the Phase 1 Document Registry skeleton described in `docs/DOCUMENT_REGISTRY_SPEC.md` without enabling Drive sync, Gmail intake, AI review UI, public document access, or production deployment.

### Changes Made
- `api/db.js`, `database/schema.sql` — added `documents`, `document_versions`, `extracted_claims`, `integration_events`, and `audit_events` tables plus supporting indexes.
- `api/routes/documents.js` — added an API-key protected `/api/documents` router with document metadata CRUD, version registration/approval/rejection, extracted-claim insertion/approval/rejection, state-transition guards, AI extraction payload validation, and audit-event writes.
- `api/routes/api.js` — mounted the registry router under `/api/documents` behind `apiWriteRateLimit` and `requireApiKey`.
- `tests/document-registry.test.js` — added real HTTP coverage using a temporary SQLite DB for auth, schema creation, document/version creation, invalid transitions, AI claim validation, claim approval/rejection, version approval, and audit rows.
- `scripts/preflight.sh` — added route syntax checking and the registry smoke test to the standard preflight gate.
- `TASKS.md` — moved the Phase 1 implementation skeleton to Completed.

### Verification
- Required validation before opening PR: `node --check api/routes/documents.js`; `node --check tests/document-registry.test.js`; `node tests/document-registry.test.js`; `bash scripts/preflight.sh`; `node tests/verify-security-fixes.test.js`.

### Remaining Risks
- This is metadata/API skeleton only. It does not upload binaries, sync Google Drive, ingest Gmail, render an admin review UI, apply approved claims to listings, or deploy to production.

### Recommended Next Task
After this PR merges, start Phase 2 only from a fresh spec: AI Review Queue/admin UI for reviewing extracted claims and deciding whether to apply approved facts.

---

## 2026-06-18 — Codex — Disabled Twilio path removal

### Objective
Close the backlog choice to either add the missing `twilio` dependency or remove the disabled Twilio path. Chose removal to avoid adding a new package and because lead capture already persists locally and sends email notifications when configured.

### Changes Made
- `api/routes/leads.js` — removed the unused Twilio service import and fire-and-forget SMS alert call.
- `api/services/twilioService.js` — deleted the dead dynamic Twilio sender.
- `ARCHITECTURE.md`, `PROJECT_STATE.md`, `AGENTS.md` — removed Twilio as an active/optional runtime integration and corrected lead-route documentation.
- `TASKS.md` — moved the Twilio cleanup item to Completed.

### Verification
- Required before PR: `rg` for stale Twilio runtime references; `node --check api/routes/leads.js`; `bash scripts/preflight.sh`; `node tests/verify-security-fixes.test.js`.

### Remaining Risks
- SMS alerts are not implemented. Future SMS support should start from a fresh provider decision and package/env review.

---

## 2026-06-18 — Codex — Document Registry Phase 2 review queue API

### Objective
Start Phase 2 with a backend review-queue slice for extracted claims, without building the admin UI, applying approved facts to listings, enabling Drive/Gmail automation, or deploying to production.

### Changes Made
- `api/routes/documents.js` — added `GET /api/documents/review/claims`, defaulting to `pending_review` claims and supporting `status`, effective `property_id`, `claim_type`, `document_type`, and bounded `limit` filters; rejected/superseded source versions are excluded from the queue.
- `tests/document-registry.test.js` — added real HTTP coverage for the review queue, invalid status rejection, parsed claim values/source locations, safe omission of source storage URIs, document-property fallback filtering, rejected-version exclusion, and reviewed-claim filtering.
- `docs/DOCUMENT_REGISTRY_SPEC.md`, `TASKS.md`, `PROJECT_STATE.md` — recorded the Phase 2 queue API as complete while leaving admin UI and audited apply workflow open.

### Verification
- Required validation before PR: `node --check api/routes/documents.js`; `node tests/document-registry.test.js`; `bash scripts/preflight.sh`; `node tests/verify-security-fixes.test.js`; `git diff --check`.

### Remaining Risks
- This does not yet render the queue in `/admin`, mutate property/listing facts, or mark approved claims as `applied`.
- The existing Phase 1 schema validates AI `value_type` but does not persist it; that should be a separate schema decision if the admin UI needs it.

---

## 2026-06-19 — Codex — Document Registry Phase 2 read-only admin review page

### Objective
Add the first admin-facing review surface for extracted document claims without approving, rejecting, applying facts to listing records, enabling Drive/Gmail automation, or deploying to production.

### Changes Made
- `api/routes/admin.js` — added authenticated `GET /admin/document-claims` with status/property/claim/document filters, effective-property fallback, rejected/superseded version exclusion, escaped read-only claim rendering, and deliberate omission of source/storage URIs.
- `api/views/admin.js` — added a sidebar link and small table/filter styles for the document-claim review page.
- `tests/admin-document-review.test.js` — added real HTTP coverage with a temporary SQLite DB for auth redirect, admin login, rendered claim data, filter behavior, rejected-version exclusion, and source/storage URI redaction.
- `scripts/preflight.sh` — added the admin document review smoke test to the standard preflight gate.
- `TASKS.md`, `docs/DOCUMENT_REGISTRY_SPEC.md`, `PROJECT_STATE.md` — recorded the read-only admin review page as complete while leaving audited apply workflow open.

### Verification
- Required validation before PR: `node --check api/routes/admin.js`; `node --check api/views/admin.js`; `node --check tests/admin-document-review.test.js`; `node tests/admin-document-review.test.js`; `bash scripts/preflight.sh`; `node tests/verify-security-fixes.test.js`; `git diff --check`.

### Remaining Risks
- This is review-only. The audited workflow that applies approved claims into listing/property facts is still the next Phase 2 slice.
- Merge still does not deploy this admin page to the VPS; production remains on the last manually deployed runtime until Phil approves a VPS deploy.

---

## 2026-06-19 — Codex — Document Registry Phase 2 audited apply workflow

### Objective
Complete Phase 2 by allowing a human admin to apply approved extracted claims to mapped listing fields without letting AI claims mutate public facts directly.

### Changes Made
- `api/routes/admin.js` — added an explicit claim-type to property-field mapping and CSRF-protected `POST /admin/document-claims/:claimId/apply`; the route requires an approved claim, rejects rejected/superseded source versions, coerces mapped values, updates the property and claim status in one transaction, and writes `property.claim_applied` plus `extracted_claim.applied` audit rows.
- `api/routes/admin.js` — added an apply button for approved, mapped claims in `/admin/document-claims`; unmapped or not-yet-approved claims stay read-only.
- `tests/admin-document-review.test.js` — expanded real HTTP admin coverage to 8 tests, including authenticated CSRF apply, property mutation, claim `applied` status, audit rows, and rejection of non-approved claim application.
- `TASKS.md`, `docs/DOCUMENT_REGISTRY_SPEC.md`, `PROJECT_STATE.md` — recorded Phase 2 as complete and moved the registry roadmap to Phase 3 Drive event automation.

### Verification
- Required validation before PR: `node --check api/routes/admin.js`; `node --check tests/admin-document-review.test.js`; `node tests/admin-document-review.test.js`; `bash scripts/preflight.sh`; `node tests/verify-security-fixes.test.js`; `git diff --check`.

### Remaining Risks
- Only explicitly mapped property fields can be applied. Document-summary/public-copy application remains out of scope.
- Merge still does not deploy this admin workflow to the VPS; production changes require Phil's manual deploy approval.

---

## 2026-06-19 — Codex — Document Registry Phase 3 integration event capture

### Objective
Start Phase 3 with a safe event-ingest foundation that can record Drive/Gmail/OCR/AI automation events without creating external watches, fetching remote files, or requiring new runtime credentials.

### Changes Made
- `api/routes/documents.js` — added API-key protected `GET /api/documents/integration-events` and `POST /api/documents/integration-events`; events validate provider/status values, preserve document/version links, redact secret-like payload fields, and write an `integration_event.recorded` audit row.
- `tests/document-registry.test.js` — added HTTP coverage for invalid provider rejection, sanitized Google Drive event recording, filtered event listing, foreign-key validation, and audit redaction.
- `docs/DOCUMENT_REGISTRY_SPEC.md`, `TASKS.md`, `PROJECT_STATE.md` — recorded the event-capture API as the safe Phase 3 foundation while leaving real Drive watch setup/import worker work open.

### Verification
- Required validation before PR: `node --check api/routes/documents.js`; `node tests/document-registry.test.js`; `bash scripts/preflight.sh`; `node tests/verify-security-fixes.test.js`; `git diff --check`.

### Remaining Risks
- This records sanitized events only. It does not configure Google Drive watches, create webhook channels, import files, or deploy anything to the VPS.

---

## 2026-06-19 — Codex — State ledger refresh through #128 and #116

### Objective
Remove stale coordinator state after the repo-safe queue continued overnight, especially the outdated claim that #116 was still open and that the GitHub PR table only tracked through #124.

### Changes Made
- `PROJECT_STATE.md` — updated last-verified repo state to `origin/main` @ `349034d`, while preserving the live production boundary at VPS source `24ee74b`.
- `PROJECT_STATE.md` — recorded #116 and #125-#128 as merged, with runtime changes explicitly queued for the next Phil-approved manual VPS deploy where applicable.
- `PROJECT_STATE.md` — updated the Document Registry roadmap wording so Phase 2 includes #124/#126/#127 and Phase 3 notes #128 as the merged event-capture foundation.

### Verification
- `git fetch origin --prune` and `gh pr list --state open` confirmed `origin/main` current and zero open PRs before edits.
- `bash scripts/agent-triage.sh` passed and reported the refreshed repo-safe queue plus live `/api/health` and `/api/config`; VPS SSH proof was unavailable in this run, so production remains documented at the previously verified `24ee74b`.
- `git diff --check` passed.
- `npm run validate-api-docs --if-present` completed successfully.
- `bash scripts/preflight.sh` passed.
- `node tests/verify-security-fixes.test.js` passed — 57/57.

### Remaining Risks
- This is docs/state cleanup only and does not deploy #116/#120/#121/#124/#126/#127/#128 runtime changes to the VPS.
- Production remains on the last verified manual deploy (`24ee74b`) until Phil approves a VPS deploy and `scripts/verify-vps-prod.sh` proves the new SHA live.

---

## 2026-06-19 — Codex — Drive event document import foundation

### Objective
Advance Phase 3 without crossing into Google credentials or production infrastructure by converting already-recorded Google Drive integration event metadata into draft registry documents and first versions.

### Changes Made
- `api/routes/documents.js` — added `POST /api/documents/integration-events/:eventId/import-document` for API-key protected import of `google_drive` events in `recorded` state.
- `api/routes/documents.js` — import runs in one transaction: create `documents` row, create version 1 in `document_versions`, mark the integration event `processed`, link event to the new document/version, and write audit rows.
- `api/routes/documents.js` — tightened audit snapshots by redacting `payload_json`, preventing provider payload links/metadata from being duplicated into audit JSON.
- `tests/document-registry.test.js` — added HTTP coverage for Drive event import, processed-event reimport rejection, duplicate Drive file rejection, and audit redaction.
- `docs/DOCUMENT_REGISTRY_SPEC.md`, `TASKS.md`, `PROJECT_STATE.md` — recorded the repo-safe Phase 3 boundary: local import foundation complete; Drive watch setup, remote file fetch/OCR worker, and runtime credentials remain pending.

### Verification
- `node --check api/routes/documents.js && node --check tests/document-registry.test.js` passed.
- `node tests/document-registry.test.js` passed — 28/28.
- `git diff --check` passed.
- `npm run validate-api-docs --if-present` completed successfully.
- `bash scripts/preflight.sh` passed.
- `node tests/verify-security-fixes.test.js` passed — 57/57.

### Remaining Risks
- This does not call Google APIs, create Drive watches, fetch remote files, run OCR, or configure runtime credentials.
- Merge still does not deploy the new endpoint to the VPS; production remains on the last verified manual deploy until Phil approves a deployment and SHA proof is collected.

---

## 2026-07-01 — Claude (Claude Code)

### Objective
Full live-site audit of malickland.net (production, VPS) plus fixes for the confirmed issues, on a clean `origin/main` worktree.

### Audit summary (live site, 2026-07-01)
- Security headers strong (Helmet set: CSP, HSTS, XCTO, frame SAMEORIGIN); brotli compression on; www/http 301 to apex; /admin redirects to login; chat + public routes rate-limited.
- SEO/compliance on `/` verified: title/meta/OG/JSON-LD present, single h1, all imgs have alt, first-screen brokerage disclosure + $299 fee disclosure served (runtime-injected by `public.js` — confirmed NOT VPS drift; live output matches origin/main transforms).
- Live runtime confirmed ≥ 2d4d249 (serves the fixed "Broker: Sheila Judy" label). Whether 94c7801 (#131 attribution) is deployed is NOT externally verifiable — deploy + lead smoke still pending per ledger.

### Issues found & fixed in this session
- `sitemap.xml` advertised `/admin` while robots.txt disallows it → removed the `/admin` entry from `staticPages` in `api/routes/public.js`.
- `app/public/brand/favicon.png` was a byte-identical copy of the 529 KB 1999×1742 logo → replaced with a 23.6 KB 180×180 center-crop derived from `logo-primary.png`.
- Static assets served with `max-age=0` → added `staticAssetCache` (7-day maxAge, HTML forced no-cache) to both `express.static` mounts in `api/server.js`.
- `tests/verify-security-fixes.test.js`: loosened the `/images` literal-string assertion to a prefix match so it still enforces LISTINGS_ROOT sourcing but tolerates the cache-options argument.

### Verification
- `node --check` on server.js/public.js OK; full local suite green: http-smoke 11/11, verify-security-fixes 59/59, public-assistant-flag 7/7, admin-document-review 9/9, ai-generator-routing 18/18, chat-assistant 14/14, document-registry 28/28, email 10/10, lead-notifications 6/6.
- Booted server locally: sitemap has no /admin and is valid XML; favicon serves 23,658 bytes with `Cache-Control: public, max-age=604800`.

### Not fixed (recommendations, no action taken)
- og-image.jpg is 1024×1024/480 KB; `summary_large_image` wants ~1200×630 — needs a designed asset.
- Homepage links 9 county pages that 302 → `/` while listings flag is off (intentional, but visible dead links to users).
- MERGED ≠ DEPLOYED: #131 + this PR still need the manual VPS deploy + live lead smoke.

## 2026-07-07 — GitHub Copilot Coding Agent

### Objective
Apply exactly the requested PR #134 review-thread README corrections, with no unrelated code changes.

### Changes Made
- `README.md` — updated the architecture diagram to show `Gmail / Resend notifications` and marked AI/Drive dependencies as optional to match runtime behavior.
- `README.md` — replaced the local review credential guidance paragraph with the reviewer-suggested text including Resend and AI provider options (OpenAI/Anthropic/Vercel AI Gateway).

### Verification (Truthfulness Rule applies)
- Command: `cd api && npm ci && node --check server.js && node --check middleware/auth.js && node --check routes/admin.js && node --check routes/api.js && node --check routes/public.js && cd .. && node tests/verify-security-fixes.test.js && bash scripts/preflight.sh` → Result: PASSED.
- Command: `cd api && node --check server.js && node --check middleware/auth.js && node --check routes/admin.js && node --check routes/api.js && node --check routes/public.js && cd .. && node tests/verify-security-fixes.test.js && bash scripts/preflight.sh` → Result: PASSED after README edits.

### Security Notes
Documentation-only changes; no runtime logic, auth, routing, DB, or dependency changes.

### Remaining Risks
No known functional risk from this docs-only patch. Runtime behavior remains unchanged.

### Recommended Next Task
Resolve/close the linked PR review threads after confirming this README update in PR #134.
