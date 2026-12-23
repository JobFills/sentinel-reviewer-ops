# sentinel-reviewer-ops: `approve-pr.yml` (rev3, public-repo revision, Dec 23, 2026)

Status: **revised draft, local only.** Nothing has been created or pushed on GitHub. File: `approve-pr.yml` (to be committed as `.github/workflows/approve-pr.yml` in the planned repo `JobFills/sentinel-reviewer-ops`, which Sentinel has approved to be **public**, with conditions). Previous versions: `approve-pr.rev2.yml` / `README.rev2.md` (rev2, public-repo revision), `approve-pr.rev1.yml` / `README.rev1.md` (audit revision), `approve-pr.pre-audit.yml` / `README.pre-audit.md` (original draft).

This revision answers Sentinel's Dec 23 audit (NO-GO on `approve-pr.yml` `ef590209…` / `README.md` `3250441a…`; GO WITH CONDITIONS once H1–H4 are fixed). The pre-audit files are kept as `approve-pr.pre-audit.yml` and `README.pre-audit.md`. Sentinel's own corrected draft (`approve-pr.fixed.yml`, `99517bec…`) was used as the base for H2–H4 and M1–M4. Its blanket H1 regex was **not** adopted, because it refuses 12 of PR #202's files. A precise three-class path classifier replaces it.

## Public-repo conditions (a)–(e)
**(a) Log hygiene.** The repo is public, so its Actions logs and job summaries are public. Every run block starts with `set +x`, and GitHub's default `shell: bash` does not enable tracing. Logs, summaries and error messages print only the PR number, SHAs, and PASS/FAIL per gate with a generic reason code (for example `FAIL gate=gate2 reason=HARD_REFUSED_PATH pr=202 head=e540… classes hard=1 auth=12 ok=34`). They never print jobfills-web file paths, PR titles or bodies, review text, check names other than the required `check`/`test`, check output, branch names, or author logins. The H1 classifier reports counts per class only, and refusal messages carry the same counts, never file names. All `gh` calls go through a wrapper that discards stderr, and jq errors are discarded, so no API response or error text is echoed. SHAs read from the API are printed only if they are 40 lowercase hex characters. `::add-mask::` is applied to the installation token, the `review_note` input and the Client ID variable (log masking only). **The `review_note` dispatch input is PUBLIC:** GitHub shows workflow_dispatch inputs on the run page (and in the runs API) of a public repo, and masking does not hide them there. Never put private-repo content in `review_note`. The workflow uploads no artifacts. The review body posted **on the private PR** still records the run URL and actor; it is not public.
The owner must set **Settings → Actions → General → Artifact and log retention** to the minimum, **1 day**.

**(b) Trigger.** The only trigger is `workflow_dispatch`. There is no `pull_request`, `pull_request_target`, `push` or other trigger. Fork pull request workflow settings (Settings → Actions → General → "Fork pull request workflows" from outside collaborators, and sending write tokens / secrets to fork workflows) stay at their **defaults**. Nothing in this design depends on fork workflows, and none can reach the approval job.

**(c) Actions settings.** Under Settings → Actions → General → Actions permissions, choose **Allow <owner>, and select non-<owner>, actions and reusable workflows**, and allow only:
- `actions/create-github-app-token@acaece7d8da19e4b5d04e168913c70a76932682e` (v3.5.0)

This is the only action the workflow uses (no checkout, no artifact upload). Enable **Require actions to be pinned to a full-length commit SHA**. Under Workflow permissions, keep the default **GITHUB_TOKEN** permission **read-only** ("Read repository contents and packages permissions"). The workflow also sets `permissions: {}` and grants the job only `id-token: write`.

**(d) Environment `sentinel-approve`.** Deployment branches: `main` only. Wait timer: 5–10 minutes. Add **no required reviewer**, unless the reviewer is a GitHub identity the shared org-owner connector cannot act as.

**(e) Access.** No collaborators or teams beyond the owner. The `main` ruleset has **no bypass actors**. Any change to `.github/workflows/approve-pr.yml` needs Sentinel review.

## What it does
A manual `workflow_dispatch` run on `main`, inside the `sentinel-approve` environment, asks the `jobfills-sentinel-reviewer` GitHub App (App ID 6313560) for a short-lived installation token through GitHub Actions OIDC (Workload Federation). There is no private key and no stored secret. The run checks the target PR in `JobFills/jobfills-web` against fail-closed gates and, only if every gate passes, posts a commit-pinned `APPROVE`. It then polls for about 60 s and fails if the approval was dismissed or does not count.

## Inputs
| Input | Required | Rule |
| --- | --- | --- |
| `pr_number` | yes | `^[1-9][0-9]{0,6}$`. Whitespace is not stripped, so `2 02` is refused. |
| `expected_head_sha` | yes | Exactly 40 lowercase hex characters. Must equal the PR's live head. |
| `expected_base_sha` | no | Empty, or 40 lowercase hex. If given, must equal the PR's `base.sha` (and so the current main head). |
| `sentinel_go_sha` | only if the PR touches auth/admin/account paths | Empty, or 40 lowercase hex. Must equal `expected_head_sha`, and must equal the PR's **live** head SHA read again in Gate 2. |
| `review_note` | no | At most 500 chars, no control characters. **PUBLIC:** dispatch inputs are shown on the run page of this public repo, so `review_note` must never contain private-repo content (paths, titles, findings). Use it only for a non-sensitive reference such as a public issue number. |

## Verified action pin
- `actions/create-github-app-token@acaece7d8da19e4b5d04e168913c70a76932682e` = **v3.5.0** (first stable release with OIDC support). Verified by Sentinel against the public API.
- OIDC is used because `private-key` is omitted and `client-id` is set. The token is masked and revoked in the action's post step (`skip-token-revoke: false`).
- `actions/checkout` is **not used**. The workflow never checks out or runs repository code.

## Permissions
- Workflow: `permissions: {}`. Job: `permissions: { id-token: write }` only.
- Runtime installation token (requested explicitly):
  ```yaml
  permission-pull-requests: write   # read PR + files + reviews, post APPROVE
  permission-contents: read         # read-only; GET /repos/{o}/{r}/branches/main (H3)
  permission-checks: read
  permission-statuses: read
  ```
  Never `contents: write` at runtime.
- **Installation** (M2): the App installation on `jobfills-web` must keep **Contents: Read and write**, plus Pull requests R/W, Checks R and Commit statuses R. Wave 1 showed the App's approval counts toward the ruleset only when the installation has Contents R/W. GitHub judges reviewer write access by the installation, not by the down-scoped token.
- Scope: `owner: JobFills`, `repositories: jobfills-web`. The workflow checks the app slug and that the token's repository scope is exactly `JobFills/jobfills-web`.
- M3: the action does not expose the granted permissions, so the token's permission set cannot be asserted at runtime. Any change to the `permission-*` inputs needs Sentinel review, and the workflow file is protected by the ops repo ruleset.

## Gates (in order, each fails closed)
1. **Context guard:** repo `JobFills/sentinel-reviewer-ops`, `refs/heads/main`, `workflow_dispatch`, and `workflow_ref` = `JobFills/sentinel-reviewer-ops/.github/workflows/approve-pr.yml@refs/heads/main`.
2. **Inputs:** validated as in the table above.
3. **Token identity and scope.**
4. **Gate 1, PR state and base (H3):** open, not draft, not merged, `head.sha == expected_head_sha`, same-repo head and base (forks refused), **`base.ref == main`** (stacked PRs refused), **`base.sha == current main head`** (read with `contents: read`), optional `expected_base_sha` match, `mergeable_state` not `behind`/`dirty`, 1–3000 changed files.
5. **Gate 2, path classifier (H1):** every page of changed files is fetched. Both `filename` and `previous_filename` (rename source) are classified. The count must equal `changed_files`. See below.
6. **Gate 3, CI (M1):** all check runs on the head must be `completed` with conclusion **`success`**. `neutral`, `skipped`, `cancelled`, failure or in-progress fail. **`check` and `test` must each be present** with `conclusion == success` from `github-actions`, otherwise the run fails. The latest status per commit-status context must be `success`.
7. **Approve:** right before posting, the PR must still be `head open not-draft base=main base.sha=MAIN_SHA`, and `main` must not have moved. The review is `APPROVE` with `commit_id = expected_head_sha`. The body records the head SHA, the base (main) SHA, the gates, the run URL and the actor. The response must be `APPROVED`, on the expected commit, with a numeric ID, and authored by `jobfills-sentinel-reviewer[bot]` (M4).
8. **Post-approval verification (H4):** the review ID is polled 6 times, 10 s apart (about 60 s). The run **always fails** if it is `DISMISSED`, missing, or not `APPROVED` on the head SHA, with reason `REVIEW_MISSING_OR_DISMISSED`. Then the head, base and main are re-checked. `mergeable_state`:
   - `clean`: pass.
   - `unstable`: pass with warning `MERGEABLE_UNSTABLE`.
   - `blocked`: the run reads `reviewDecision` through GraphQL (`pullRequest.reviewDecision`). If it is `APPROVED`, the review requirement is met and something else blocks merging (for example unresolved conversations or another rule). The run passes with warning `BLOCKED_REVIEW_REQUIREMENT_MET`. If it is `REVIEW_REQUIRED` or `CHANGES_REQUESTED`, the run fails with `REVIEW_RECORDED_PR_STILL_BLOCKED` (our review was recorded but the review requirement is still unmet, so the approval did not count). If GraphQL fails, returns errors, or returns null, the run fails closed with `BLOCKED_REASON_UNKNOWN`. Whether the installation token can read `reviewDecision` is unverified until the pilot. If it cannot, a blocked PR fails closed.
   - anything else (`behind`, `dirty`, `unknown`): fail with `MERGEABLE_STATE_NOT_CLEAN`.
   The summary records only the PR number, head SHA, base (main) SHA, the post-approval review check and PASS/FAIL with reason codes.

## H1 path classifier
Each path is lowercased and put in one of three classes. Hard-refuse rules run first and always win. A `sentinel_go_sha` can never override a hard refusal.

**`hard`: always refused**
- `supabase/**`, and any directory segment named `supabase`
- SQL anywhere: `*.sql`, `*.sql.*`, `*.psql`
- `.github/**` (workflows, actions, templates, CODEOWNERS)
- deploy and backup tooling: `scripts/backup/**`, `deploy/**`, `backup/**`, any `*/deploy/*` or `*/backup/*`, scripts under `scripts/` whose name contains deploy/backup/restore/rollback, and `deploy*` scripts
- config: `web/assets/config*.js`, `config.{js,json,toml,php,yml,yaml,ts,mjs}`, `CODEOWNERS`, `.htaccess`/`htaccess`, `.env`/`.env.*`, `.npmrc`, `.netrc`, `.pgpass`, Dockerfile, compose files, `*.tf`/`*.tfvars`, and `*mail-config*`, `*notify-key*`, `*sync-key*`
- keys and secrets: `*.pem|key|age|p12|pfx|ppk|jks|keystore|asc|gpg|p8`, `id_rsa*`/`id_ed25519*`/`id_ecdsa*`/`id_dsa*`, names containing secret/credential/private-key/service-role, and `secrets/`, `credentials/`, `keys/`, `private/` directories
- non-canonical paths (absolute, `..`, `.`, `//`, backslash, control characters)

**`auth`: allowed only when `sentinel_go_sha` equals the live head SHA**
- Whole-token match after splitting the path on `/ _ . -` and whitespace. Tokens: `auth`, `auths`, `authentication`, `authn`, `authz`, `authorization`, `admin`, `admins`, `account`, `accounts`, `signin`, `signup`, `signout`, `login`, `logout`, `logon`, `password`, `passwords`, `passwd`, `oauth`, `oidc`, `mfa`, `totp`, `2fa`, `session`, `sessions`, `rls`, `otp`, `sso`, `aal2`.
- Hyphen/underscore spellings: `sign-in`, `sign_up`, `sign-out`, `log-in`, `log-out`, `magic-link`, `email-change`.
- The Supabase client library (`supabase.js` and similar) **outside** any `supabase/` directory. Inside `supabase/` it is hard-refused.
- Whole tokens avoid false hits: `web/assets/tokens.css` (design tokens) and `AUTHORS.md` are **not** auth or secret paths.

**`ok`:** everything else.

If any `auth` path is touched, Gate 2 re-reads the PR's live head. It refuses if the head moved, if `sentinel_go_sha` is empty, or if it differs from the live head.

### PR #202 result (head `e540f2ed…`, 46 files from the GitHub API)
- 0 hard-refused. The PR touches no `supabase/` or `.github/` path.
- 12 in the auth/admin/account class: `docs/qa/2026-12-19-auth-ux/README.md`, `docs/qa/2026-12-19-auth-ux/signin-desktop.jpg`, `docs/qa/2026-12-19-auth-ux/signin-tablet.jpg`, `docs/qa/2026-12-19-auth-ux/signup-desktop.jpg`, `web/account.html`, `web/admin.html`, `web/assets/auth.css`, `web/assets/auth.js`, `web/finish-signup.php`, `web/reset-password.html`, `web/signin.html`, `web/signup.html`. These are the same 12 files Sentinel's blanket regex refused.
- 34 ok.
- So #202 passes **only** when dispatched with `sentinel_go_sha = e540f2ed1c7073b15ef7852b6cfa445aefc46595`. Without it, or with a different value, it is refused.
- Across the 364 paths on `jobfills-web` main: 151 hard, 19 auth, 194 ok.

Limit: the classifier is path-based. It cannot see auth logic inside a neutrally named file (for example `web/assets/api.js`). Sentinel's review of the diff is still required before any dispatch.

## Setup steps (for James / org owner; none done yet)
1. **Repo** `JobFills/sentinel-reviewer-ops` (**public**, per Sentinel's conditional approval). No collaborators or teams beyond the owner. Actions settings as in (c): allow-list only `actions/create-github-app-token@acaece7d8da19e4b5d04e168913c70a76932682e`, require SHA pinning, default GITHUB_TOKEN read-only. Set artifact and log retention to **1 day**. Leave fork pull request workflow settings at their defaults.
2. **Ruleset on ops `main`:** pull request required, no force-push, no deletion, and an **empty bypass list (no bypass actors)**. Changes to `.github/workflows/approve-pr.yml` need Sentinel review.
3. **Environment `sentinel-approve` (H2):** Settings → Environments → New environment `sentinel-approve`. Deployment branches: **Selected branches → `main` only**. **Wait timer: 5–10 minutes**, so an unexpected run can be cancelled before it mints a token. Add a required reviewer **only if** that reviewer is a GitHub identity the shared org-owner connector cannot act as. Admin bypass of protection rules should be disabled where the plan allows it.
4. Add `.github/workflows/approve-pr.yml` on `main` through a reviewed PR.
5. Repository variable `SENTINEL_APP_CLIENT_ID` = the **Client ID** of `jobfills-sentinel-reviewer` (not the App ID 6313560).
6. **App installation on jobfills-web:** Pull requests R/W, Checks R, Commit statuses R, and **Contents R/W** (M2). The App must stay private and org-owned.
7. **Workload federation policy** (App → Credentials → Workload federation → New policy). Match individual claims, not `sub` alone:
   - Issuer: `https://token.actions.githubusercontent.com`
   - `repository` = `JobFills/sentinel-reviewer-ops`
   - `workflow_ref` = `JobFills/sentinel-reviewer-ops/.github/workflows/approve-pr.yml@refs/heads/main`
   - `ref` = `refs/heads/main`
   - `event_name` = `workflow_dispatch`
   - `environment` = `sentinel-approve` (a job without this environment cannot mint a token)
8. Adopt this revised workflow through a reviewed PR after Sentinel's re-review.
9. **Reconciliation:** Sentinel posts its GO (PR, head SHA, base/main SHA) and matches every App approval to a prior GO. All bots share the org-owner connector, so `github.actor` cannot tell which bot dispatched.

## Pilot
Record every run URL and outcome. Nothing is bypassed at any point. The cloud approval path goes live only after P1–P6 pass and Sentinel signs off.

**Mint-only pilot copies.** Every pilot test copy used in P2–P4 (the P2 copy on `pilot/other-branch`, `pilot-other.yml`, `pilot-other-env.yml`, and the P4 same-path copy) contains only:
1. the mint step `actions/create-github-app-token@acaece7d8da19e4b5d04e168913c70a76932682e` with the same `client-id`, `owner: JobFills` and `repositories: jobfills-web`;
2. a scope check that reads `GET /installation/repositories` and prints only PASS or FAIL.

They contain **no approve step and no post-approval step**, and no step that calls `POST .../reviews` or writes anything. A mint-only copy cannot approve a PR even if the OIDC policy were misconfigured and issued a token.

**P1. Federation accepts this workflow from the public repo.**
1. Pick a low-risk jobfills-web PR based on current `main` (`base.sha` = main head), with passing `check`/`test`, and with Sentinel's recorded GO. P1 runs outside the P2–P4 window, with the environment restricted to `main`.
2. Dispatch `approve-pr.yml` on `main` in `JobFills/sentinel-reviewer-ops` with that PR number and head SHA (plus `sentinel_go_sha` if it touches auth/admin/account paths).
3. Expected: the run waits in `sentinel-approve` for the wait timer, then the "Mint least-privilege installation token" step succeeds. That proves federation issued a token to this public-repo workflow. The log shows only PASS lines with PR number and SHAs. The review is `APPROVED` by `jobfills-sentinel-reviewer[bot]`, and the post step passes.
4. **Record whether the installation token can read GraphQL `reviewDecision`.** If the PR is `blocked` after approval, the post step either passes with warning `BLOCKED_REVIEW_REQUIREMENT_MET` or fails with `REVIEW_RECORDED_PR_STILL_BLOCKED` (readable), or fails with `BLOCKED_REASON_UNKNOWN` (not readable or indeterminate). If the PR is not `blocked`, the GraphQL read is not exercised; record "not exercised" and repeat the check on the first later approval that ends `blocked`. Sentinel records the result.
5. If the mint step fails, federation does not accept the public-repo workflow. Stop and report. Do not loosen the policy.

**Temporary pilot window (P2–P4 only).** Negative tests must reach the token step, otherwise only the environment or ruleset is tested, not the OIDC policy.
- **Open:** with Sentinel's agreement, the owner sets the `sentinel-approve` environment's deployment branches to **No restriction**. The `main` ruleset is not changed and no bypass is added. Pilot files on `main` are added and removed only through reviewed PRs.
- **Time box:** the window is **one sitting of at most about 60 minutes**.
- **Log:** record who opened the window and when, and who closed it and when.
- **No real approvals during the window:** nobody dispatches the real `approve-pr.yml` for any jobfills-web PR until the window is closed and restored. Only mint-only copies run inside the window. Sentinel watches the ops repo's runs during the window.
- **Nothing is bypassed:** no ruleset bypass actor is added, and no protection is disabled.
- **Close and restore:** straight after P4, set `sentinel-approve` deployment branches back to **Selected branches: `main` only**, and confirm the **wait timer is still set (5 minutes)** and restore it if not. Delete the pilot branches, delete `pilot-other-env`, and confirm `main` contains only the reviewed `approve-pr.yml`. **Sentinel then verifies** all of this read-only and records the evidence. After that, one normal dispatch confirms the real path still works.

**P2. The OIDC policy rejects a run from another branch.**
1. Open the pilot window and log who opened it and when.
2. Create branch `pilot/other-branch` from `main` with no file changes.
3. Dispatch `approve-pr.yml` and select `pilot/other-branch` as the ref.
4. Expected: the context guard fails with `REF_NOT_MAIN` (and `WORKFLOW_REF_MISMATCH`), before the mint step. This proves the in-workflow guard. It does not exercise the OIDC `ref` claim by itself.
5. On `pilot/other-branch`, add a **mint-only** copy at `.github/workflows/approve-pr.yml` (same path, context guard removed, mint step plus scope check only, no approve step). Dispatch it from `pilot/other-branch`.
6. Expected: the mint step fails, because the OIDC policy rejects `ref` = `refs/heads/pilot/other-branch`. If a token is minted anyway, the scope check runs, but no approval can be posted because the copy has no approve step. Record the result and stop the pilot for review.
7. Delete the branch after the window closes.

**P3. The OIDC policy rejects another workflow in the same repo.**
1. Through a reviewed PR, add the mint-only `.github/workflows/pilot-other.yml` on `main`: `on: workflow_dispatch`, one job with `environment: sentinel-approve` and `permissions: { id-token: write }`, the mint step and the scope check only.
2. Dispatch `pilot-other.yml` on `main`.
3. Expected: the mint step fails, because `workflow_ref` names `pilot-other.yml`, not `approve-pr.yml`, while repo, ref, event and environment all match. No token is minted.
4. Remove the file through a reviewed PR.

**P4. The OIDC policy rejects another environment.**
1. Create environment `pilot-other-env` with no protection rules.
2. Through a reviewed PR, add the mint-only `.github/workflows/pilot-other-env.yml` on `main`: the same mint-only workflow as P3, but with `environment: pilot-other-env`. Its file name also differs from `approve-pr.yml`, so this shows rejection when the environment differs but does not isolate the environment claim.
3. Dispatch it on `main`.
4. Expected: the mint step fails. No token is minted.
5. Supporting evidence only: on branch `pilot/env-claim`, add a mint-only copy at `.github/workflows/approve-pr.yml` with only `environment: pilot-other-env` changed. Dispatch it from that branch during the window. The branch ref also differs, so a failure is not conclusive.
6. **Known limit, stated plainly: the environment claim cannot be isolated in the pilot.** A copy that keeps the path `approve-pr.yml` but uses another environment must run from another branch, so the `ref` claim differs too. The primary evidence for the environment pin is the recorded federation policy configuration showing `environment = sentinel-approve`. The pilot results are supporting evidence only.
7. Close the window: restore, verify and log as described above.

**P5. Trigger check.** Confirm the Actions tab lists only manual runs of `approve-pr.yml`, and that the workflow file's `on:` block contains only `workflow_dispatch`.

**P6. Log check.** After P1, open the public run log and summary. Confirm they contain only the PR number, SHAs and PASS/FAIL per gate, with no file paths, titles, bodies, review text or other check names. Confirm step debug logging (`ACTIONS_STEP_DEBUG`) is off for this repo.

### Functional pilot cases (from Sentinel's audit)
Dispatch from a non-main branch (refused). Wrong head SHA (refused). Stacked PR such as #211/#203 (refused, base not main). Stale base such as #201 (refused). PR touching `supabase/**`, or renaming out of it (refused). Missing or unsuccessful `check`/`test` (refused). Happy path as in P1: `APPROVED` by `jobfills-sentinel-reviewer[bot]`, still `APPROVED` after the 60 s poll. Confirm token revocation. Never bypass the ruleset.

## Local validation (Dec 23, 2026; not run on GitHub)
- rev3 change: the Supabase client-library rule (`supabase`/`supabase.js`/`.ts`/`.mjs` → auth) now runs **after** the hard-path check, so files under `supabase/` are always hard-refused and `sentinel_go_sha` cannot override them (Sentinel R2-H1).
- YAML parse (PyYAML 6.0.5): OK. actionlint 1.7.7 with shellcheck disabled: OK. Standalone shellcheck `-s bash -S warning` on all 8 run blocks: clean. `bash -n` on all 8 run blocks: OK. Every run block contains `set +x`.
- Only trigger: `workflow_dispatch`. Only action: `actions/create-github-app-token@acaece7d8da19e4b5d04e168913c70a76932682e`.
- Mock `gh` harness: 51 scenarios, all as expected: the 42 rev2 scenarios plus 9 new ones. New: with a valid GO SHA, `supabase/supabase.js`, `supabase/supabase.ts`, `supabase/functions/supabase.mjs`, `supabase/migrations/supabase.js`, a migration `.sql`, a rename out of `supabase/functions/supabase.mjs` and `supabase/supabase` are all refused with `HARD_REFUSED_PATH`. `web/assets/vendor/supabase.js` (outside `supabase/`) is still auth: refused without a GO SHA, passes with one. The same new cases run against rev2 fail for the supabase-named files, which confirms the cases detect the defect.
- Leak scan: 0 leaked strings across all 51 scenarios (fixture file paths and rename sources, PR title, body, author, review text, patch text, check output, other check names, branch names).
- #202 classifier result is unchanged: 0 hard, 12 auth, 34 ok.
- The harness, fixtures and logs are in `/workspace/sentinel-reviewer-ops-rev3/`.

## Caveats
1. **Independent review is procedural.** The OIDC policy and the environment prove which workflow ran. They do not prove Sentinel reviewed the PR. `sentinel_go_sha` is supplied by the dispatcher. It binds an auth/admin approval to a specific head SHA, but it is not cryptographic proof of Sentinel's GO. Reconciliation (setup step 9) is the detective control.
2. Workload Federation is in **public preview**. Keep the local PowerShell approval path as a fallback until the pilot passes.
3. Cost: public repos get free standard GitHub-hosted runner minutes, so runs should cost nothing. The wait timer does not consume minutes.
