# Deployment

> **Release docs live in the repo,** in `traxettle-app/docs/deployment/`:
> - `RELEASE_PLAYBOOK.md` (TA-31): the steps every release shares. API and web deploys, both store builds, iOS signing
>   and upload recovery, the App Review notes template, Play rollout and halt, rollback, store probes.
> - `RELEASE_<version>_CHECKLIST.md`: what one release contains, in order. The newest one is current. Checklists link
>   to the playbook, never to each other, because old ones get deleted.
> - `.devops/release.yaml` (repo root, TA-32): the same steps as a manifest the release agent runs. See §9.
> - `RELEASE_MONEY_POOLING.md` (store text) and `APP_REVIEW_RESPONSE.md` (replies to App Review).
>
> They record what was **submitted**; to learn what is actually
> **live**, probe the store:
>
> ```bash
> curl -s "https://itunes.apple.com/lookup?id=6823113088&country=in" \
>   | python3 -c "import json,sys;r=json.load(sys.stdin)['results'][0];print(r['version'],r['currentVersionReleaseDate'])"
> ```

| Component | Target |
|---|---|
| API | Google Cloud Run, `us-central1` — `traxettle-api-staging` / `traxettle-api-prod` |
| Web | Cloud Run (`traxettle-web-*`) and/or Firebase Hosting |
| Data | Firebase per environment (`traxettle-staging`, `traxettle-prod`) |
| Mobile | Play Console / App Store Connect — see [`04-build-and-release.md`](04-build-and-release.md) |

Everything here needs `gcloud` authenticated and the right project selected.

```bash
gcloud auth login
gcloud config set project traxettle-staging    # or traxettle-prod
```

---

## 1. The deployment scripts

`scripts/api-deployment/` and `scripts/web-deployment/` wrap the whole thing so a deploy is
one command.

| Script | Purpose |
|---|---|
| `api-deployment/configure-staging.sh` | Interactive one-time (or when-secrets-change) configurator. Writes `.traxettle/api-staging.env` |
| `api-deployment/configure-prod.sh` | Same for production → `.traxettle/api-prod.env` |
| `api-deployment/deploy-staging.sh` | Deploy the API to `traxettle-api-staging` |
| `api-deployment/deploy-prod.sh` | Deploy the API to `traxettle-api-prod` |
| `api-deployment/deploy-staging-gmail.sh` / `deploy-prod-gmail.sh` | Thin wrappers that pre-set the Gmail SMTP path |
| `api-deployment/household-switch.sh` | Sourced by both deploy scripts: checks `HOUSEHOLD_TRACKER_ENABLED` and says what was chosen (TA-54) |
| `api-deployment/verify-deployed-api-env.sh` | Compares a deployed service's environment against expectations |
| `api-deployment/SECRET_CLEANUP.md` | How to rotate and remove secrets |
| `web-deployment/configure-prod.sh` | Production web configurator |
| `web-deployment/deploy-web-staging.sh` | Deploy the web app to staging |
| `web-deployment/deploy-web-prod.sh` | Deploy the web app to production |

Captured configuration lives in gitignored `.traxettle/{api-staging,api-prod,web-prod}.env`
and is sourced by the deploy scripts, so credentials are never passed on the command line.

SMTP credentials for deploys: `api-deployment/smtp_{staging,prod}.local.properties`
(template: `smtp_local.properties.example`).

### What `deploy-staging.sh` configures

| | Default |
|---|---|
| `GCP_PROJECT_ID` | `traxettle-staging` |
| `REGION` | `us-central1` |
| `SERVICE_NAME` | `traxettle-api-staging` |
| `RUNTIME_SA_NAME` | `traxettle-api-staging-runtime` |
| `NODE_ENV_VALUE` | `staging` |
| `MIN_INSTANCES` | `0` |
| `FIREBASE_PROJECT_ID` | `traxettle-staging` |
| `FIREBASE_STORAGE_BUCKET` | `traxettle-staging.firebasestorage.app` |
| `FIREBASE_CLIENT_EMAIL`, `FIREBASE_PRIVATE_KEY_FILE` | **must be supplied** (placeholders otherwise) |
| `JWT_SECRET`, `JWT_REFRESH_SECRET` | **must be supplied** |
| `GOOGLE_ALLOWED_CLIENT_IDS` | from `google-client-ids.sh` (staging + production Google client ids; an explicit value in the environment or `.traxettle/api-*.env` wins). Goes into the API config secret. The script stops if it ends up empty. `deploy-prod.sh` uses the same file |
| Optional | `FIREBASE_WEB_API_KEY`, `FIREBASE_AUTH_DOMAIN`, `FIREBASE_APP_ID`, `FIREBASE_MESSAGING_SENDER_ID`, `FIREBASE_MEASUREMENT_ID`, `AUTH_EMAIL_LINK_CONTINUE_URL`, `AUTH_ANDROID_PACKAGE_NAME`, `AUTH_IOS_BUNDLE_ID`, `APP_URL`, `DOMAIN_NAME` |
| SMTP | `SMTP_SERVICE=gmail` + `SMTP_USER` + `SMTP_PASS` (as a **secret**, not a plain env var) + `SMTP_FROM` |
| RevenueCat | loaded from `rc_<env>.properties` via `load-rc-config.sh` |

Secrets are **unified into two Secret Manager entries** rather than sixteen, explicitly to
cut Secret Manager cost. Read the script before changing that.

`FIREBASE_WEB_API_KEY` is only strictly required for **email-link passwordless sign-in**,
but it is also what `/api/config` hands to clients — set it.

---

## 2. Deploying a feature branch to staging

This is how you make money pooling live on the hosted staging API.

> ⚠️ Staging is a **shared environment**. Get sign-off before replacing what is running.

```bash
cd /Users/vkarkhanis/workspace/Traxettle/traxettle-rush
git checkout feature/money-pooling
git status --short                       # must be clean

gcloud auth login
gcloud config set project traxettle-staging

# One-time, or when secrets change
bash scripts/api-deployment/configure-staging.sh

# Deploy (builds from the current working tree)
bash scripts/api-deployment/deploy-staging.sh
```

### Verify

```bash
BASE=https://<staging-api-host>

curl -s $BASE/health
# {"status":"OK",...}

curl -s $BASE/api/config | python3 -m json.tool
# env: "staging", firebaseConfig.projectId: "traxettle-staging"

# Pooling present?
curl -s -o /dev/null -w '%{http_code}\n' $BASE/api/pools/event/x/summary
# 401 ⇒ deployed   ·   404 ⇒ not deployed

# Mock auth MUST be refused here
curl -s -o /dev/null -w '%{http_code}\n' $BASE/api/users/profile -H 'Authorization: Bearer mock-alice'
# 401 ⇒ correct

bash scripts/api-deployment/verify-deployed-api-env.sh
```

### Web, if the staging web app needs the matching build

```bash
bash scripts/web-deployment/deploy-web-staging.sh
```

### Rollback

```bash
gcloud run revisions list --service traxettle-api-staging --region us-central1
gcloud run services update-traffic traxettle-api-staging \
  --region us-central1 --to-revisions <PREVIOUS_REVISION>=100
```

**After a rollback, the next deploy gets no traffic by itself.** Traffic stays on the revision you named, so the deploy
succeeds but users keep the old one. Deploy the fix, then run `update-traffic` with `--to-latest`.
`status.traffic` should say `latestRevision: true`.

The web app rolls back the same way (`traxettle-web-staging` / `traxettle-web-prod`), because Hosting forwards to the
Cloud Run service without pinning a revision. Files in `apps/web/public` are Hosting's own copy and don't roll back.
Not tried yet. Full steps, for every environment: the playbook's "Roll back the API", "Roll back the web app" and
"Deploy again after a rollback".

---

## 3. Production

Same shape, different project and service, and **more caution**.

```bash
gcloud config set project traxettle-prod
bash scripts/api-deployment/configure-prod.sh
bash scripts/api-deployment/deploy-prod.sh
bash scripts/web-deployment/deploy-web-prod.sh
```

### Production invariants to re-check after every deploy

| | Check | Why |
|---|---|---|
| ☐ | `APP_ENV=production` | disables mock auth and the internal tier switch |
| ☐ | `ALLOW_MOCK_AUTH` **unset** | otherwise every account is impersonable |
| ☐ | `INTERNAL_TIER_SWITCH_ENABLED` unset or `false` | the route refuses in prod anyway, but defence in depth |
| ☐ | `JWT_SECRET` and `JWT_REFRESH_SECRET` set | the API throws without them rather than using a dev default |
| ☐ | `GOOGLE_ALLOWED_CLIENT_IDS` set in the API config secret and includes the **staging** client ids (`943648574702-…`) | without it, native Google sign-in fails for every mobile user; without the staging ids, it fails for the released app, which bakes them in |
| ☐ | Firebase credentials valid | otherwise the API refuses to start and the revision fails (TA-20; before that it silently fell back to an in-memory store) |
| ☐ | `SETTLEMENT_GATEWAY_PILOT_ENABLED` off | keeps Razorpay/BillDesk hidden |
| ☐ | `PAYMENT_ALLOW_REAL_IN_NON_PROD` irrelevant/false | |
| ☐ | `RAZORPAY_LIVE_APPROVED` / `BILLDESK_LIVE_APPROVED` false | |
| ☐ | `REVENUECAT_WEBHOOK_SECRET` set and the webhook URL registered in RevenueCat | otherwise no tier ever upgrades |
| ☐ | `REVENUECAT_PRO_ENTITLEMENT_ID` matches the RevenueCat entitlement | staging uses `traxettle-pro`, so do not assume `pro` |
| ☐ | SMTP configured | ⚠️ no `SMTP_HOST` ⇒ mock mode, invitation emails silently go to the console |
| ☐ | `APP_URL` / `AUTH_EMAIL_LINK_CONTINUE_URL` point at production and are authorised domains in Firebase Auth | |

A broken Firebase credential now fails the deploy loudly: the revision logs
`❌ Firebase is unavailable (…) and the in-memory fallback is disabled outside local and test
environments` and never becomes ready, so traffic stays on the previous revision. Still verify
the project id and a real write after any credential change:

```bash
curl -s $BASE/api/config | python3 -c "import json,sys; print(json.load(sys.stdin)['data']['firebaseConfig']['projectId'])"
# then create something through the UI and confirm it survives a service restart
```

---

## 4. Firebase rules & indexes

```bash
cd traxettle-rush
firebase deploy --only firestore:rules,storage --project traxettle-staging    # or traxettle-prod
```

- **No deploy script does this**, so merging a rules change doesn't put it live ([TA-73](https://vkarkhanis.atlassian.net/browse/TA-73)).
- **It's `storage`, not `storage:rules`:** the CLI (15.34) takes the part after the colon as a target name and stops.
- **Don't deploy `firestore:indexes`:** the file is empty, so Firebase would offer to delete the indexes made in the console.
- **To see the rules a project has now,** use the console's Rules tabs, or the read-only command in
  `traxettle-app/docs/runbook/COMMAND_REFERENCE.md` §12.5.

`firebase.json` points at `firestore.rules`, `firestore.indexes.json` (currently `{}`) and
`storage.rules`. Every environment gets the same two files; the old per-environment variants were unused and
TA-73 removed them.

Both rule sets are **deny-all for clients** by design — see
`../02-architecture/07-auth-and-security.md` §5.

---

## 4a. Releasing the household tracker (TA-54)

The steps are in the repo: `traxettle-app/docs/deployment/RELEASE_1.3.0_CHECKLIST.md`. In short:

1. The household branch goes into `stage` in one pull request; then TA-77.
2. **API, then web, then the apps.** The API before this release refuses `requestId` and `budget.setAsideMinor`.
3. No migration and no index. Creating a household on staging proves the second. Rules only if they changed.
4. Production stays off until TA-77 is live. Then set `HOUSEHOLD_TRACKER_ENABLED='true'`, just before submitting to the stores.
5. **Once production has a household, don't send traffic back to an older API revision:** it would list households as events. Turn the switch off instead.

## 5. Containers

| File | Builds |
|---|---|
| `Dockerfile` | the API |
| `Dockerfile.web` | the web app |
| `.dockerignore` | shared exclusions |

Cloud Run deploys use `--source`, so these are mainly for local container testing and any
non-Cloud-Run host.

---

## 6. Manual `gcloud` equivalent

If you need to bypass the scripts (reference only — prefer the scripts, which handle Secret
Manager):

```bash
gcloud run deploy traxettle-api-staging \
  --source apps/api \
  --region us-central1 \
  --set-env-vars="APP_ENV=staging,PORT=3001,FIREBASE_USE_EMULATOR=false" \
  --set-env-vars="FIREBASE_PROJECT_ID=traxettle-staging" \
  --set-env-vars="FIREBASE_STORAGE_BUCKET=traxettle-staging.firebasestorage.app" \
  --set-secrets="FIREBASE_PRIVATE_KEY=...,JWT_SECRET=...,JWT_REFRESH_SECRET=..." \
  --allow-unauthenticated

gcloud run deploy traxettle-web-staging \
  --source apps/web \
  --region us-central1 \
  --set-env-vars="NEXT_PUBLIC_APP_ENV=staging" \
  --set-env-vars="NEXT_PUBLIC_API_URL=https://<staging-api-host>" \
  --allow-unauthenticated
```

---

## 7. Post-deploy smoke test

```bash
BASE=<deployed api base>

curl -s $BASE/health
curl -s $BASE/api/config | python3 -m json.tool
curl -s -o /dev/null -w 'pools: %{http_code}\n'  $BASE/api/pools/event/x/summary   # 401 expected
curl -s -o /dev/null -w 'mock:  %{http_code}\n'  $BASE/api/users/profile -H 'Authorization: Bearer mock-x'  # 401 expected
curl -s -o /dev/null -w '404:   %{http_code}\n'  $BASE/api/nope                    # 404 expected
```

Then, through the UI: register → create an event → add an expense → invite someone (confirm
the **email actually arrives**) → generate a settlement → pay → confirm → close.

---

## 8. Observability

There is **no structured monitoring or log aggregation** — only console logging, which
surfaces as Cloud Run logs:

```bash
gcloud run services logs read traxettle-api-staging --region us-central1 --limit 100
gcloud run services logs tail traxettle-api-staging --region us-central1
```

There is also **no rate limiting**. Both are recorded in
`../04-engineering/02-known-issues-and-debt.md`.

---

## 9. The release manifest

`.devops/release.yaml` describes how this project is released, for `devops-agent` (private repo `useful-agents`, whose
`docs/MANIFEST.md` explains the format). Nothing in CI or the apps reads it.

| File | What it is |
|---|---|
| `.devops/release.yaml` | Every stage in order: command, checks, what it affects, rollback. Holds **references** to secrets, never values |
| `.devops/checklist-template.md` | What a new `RELEASE_<version>_CHECKLIST.md` starts from. Lists each stage of the manifest once |
| `.github/CODEOWNERS` | Names the owner as reviewer of `.devops/` |

- **It changes only through a pull request,** and the agent never edits it during a release. Review `affects` above all:
  it decides which stages wait for approval.
- **GitHub doesn't enforce that.** The repo is private on the free plan, which has no branch protection and ignores
  CODEOWNERS (checked 2026-12-25). Until that changes, it's a rule people keep.
- **Change the playbook and the manifest together** when a command or check changes.
- **The order** (TA-101, as 1.3.0 was planned): staging API and web, iOS and Android builds, hand test on staging, production
  API and web, hand test on production with the same builds, tag, merge into `stage`, feature switch, stores. An apps-only
  release skips the staging and production deploys and the staging hand test.
- **The stores are held:** manual release on the App Store, Managed publishing on Google Play. Both go out together once approved.
- **The feature switch steps** turn on what `vars.switch_setting` and `vars.switch_feature` name. They show only when
  `apps/api/src/config/features.ts` changed since the last release tag. A pull request that adds a switch changes both names.
- **The iOS build settings** come from `~/.config/traxettle/ios-release.env` on the Mac that builds: `APPLE_TEAM_ID`,
  `IOS_PROVISIONING_PROFILE`, `ASC_KEY_PATH`, `ASC_KEY_ID` and `ASC_KEY_ISSUER_ID`. It is private and outside git. The playbook's
  "Build and upload iOS" says how to make it, and `doctor` says when it is incomplete.
- **The App Review notes** are in the checklist template, ready to paste. Keep WHERE TO LOOK and PERMISSIONS true there.
- **Check a change** from the `useful-agents` checkout. Both only read:

  ```bash
  pnpm --silent devops-agent plan --repo ~/workspace/Traxettle --version <next version> --jira <release's TA key>
  pnpm --silent devops-agent doctor --repo ~/workspace/Traxettle
  ```

- **`--jira` is the release's own ticket** (TA-93). The two version commits use it: `chore (TA-n): iOS <version> …`.
  `plan`, `run` and `checklist` stop without it.
- **Write a release's checklist** with `pnpm --silent devops-agent checklist --repo ~/workspace/Traxettle --jira <TA key>`
  on the release branch. `docs/CHECKLIST.md` in `useful-agents` explains it, and it
  refuses to write one that isn't a single list to paste from top to bottom. Read the result before using it.
- **A deploy passes only if the new revision has the traffic,** so a rollback that is still in place is caught (§2).
- **Undoing a deploy** sends the traffic back to the revision that had it before this release. Each deploy step saves that name first,
  in `traxettle-rush/.traxettle/before-<version>-<service>` (not in git). "The revision before the latest" would be wrong: the
  feature switch makes a revision too. After an undo, later deploys get no traffic until `update-traffic … --to-latest`.
- **Never send production's API back to a revision from before 1.3.0:** production has households, which it doesn't understand.

---

**Sources:** `.devops/*` · `scripts/api-deployment/*` · `scripts/web-deployment/*` ·
`scripts/firebase/*` · `firebase.json` · `.firebaserc` · `Dockerfile`, `Dockerfile.web` ·
`apps/api/src/config/firebase.ts` · `apps/api/src/middleware/auth.ts` ·
`traxettle-app/docs/deployment/{RELEASE_PLAYBOOK,DEPLOYMENT_RUNBOOK,DEPLOYMENT_CHANNELS,FIRST_RELEASE_CHECKLIST}.md`
