---
name: traxettle-kb-refresh
description: >-
  Check whether the Traxettle knowledgebase has gone stale against the Traxettle codebase,
  and update the affected documents. Use this when asked to refresh/update/verify/audit the
  Traxettle knowledgebase or its docs, when the KB looks out of date or contradicts the
  code, or after any non-trivial change to the Traxettle repo.
---

# Traxettle Knowledgebase — Staleness Check & Refresh

## Locating things (no absolute paths)

Everything is derived from **this skill's own directory**, which you are given when the skill
is invoked. Let `SKILL_DIR` be that directory:

```
SKILL_DIR  <kb>/Traxettle/.devin/skills/traxettle-kb-refresh
KB         SKILL_DIR/../../..            → knowledgebase root (public, docsify site)
PRIVATE    KB/../__restricted__/Traxettle → sensitive docs, separate private repo
REPO       per KB/MANIFEST.json → repo.rootRelativeToKb
MANIFEST   KB/MANIFEST.json
SCRIPT     SKILL_DIR/scripts/check-staleness.mjs
```

```bash
KB="$(cd "$SKILL_DIR/../../.." && pwd)"
SCRIPT="$SKILL_DIR/scripts/check-staleness.mjs"
```

**The script needs no configuration** — it derives `KB` from its own path and reads the repo
and private roots from the manifest's *relative* paths. Override only if a checkout lives
somewhere unusual:

| Variable | Overrides |
|---|---|
| `TRAXETTLE_REPO` | the Traxettle repo root |
| `TRAXETTLE_KB_RESTRICTED` | the private overlay root |

Each document declares, in `MANIFEST.json`, the source files it describes. The script
fingerprints them (sha256 of content, so uncommitted edits count) and compares with the
pinned digest. **A changed digest means the document may no longer describe reality** — a
prompt to review, not proof of error.

The KB is split: the public docsify site under `$KB`, and a private overlay under
`$PRIVATE` holding `02-architecture/07-auth-and-security.md`,
`04-engineering/02-known-issues-and-debt.md` and `REMEDIATION.md`. Manifest entries with
`"restricted": true` resolve against `$PRIVATE`. **Never copy private content into public
documents.**

---

## Commands

```bash
node $SCRIPT                 # report; 0 fresh, 1 stale, 2 config error
node $SCRIPT --verbose       # every changed file
node $SCRIPT --json          # machine-readable
node $SCRIPT --doc 02-api-reference.md   # one document (suffix match)
node $SCRIPT --public-only   # skip restricted docs (private repo absent)
node $SCRIPT --init          # pin entries that have no digest
node $SCRIPT --update        # RE-PIN. Only after the docs are updated.
```

> **Never run `--update` before updating the documents.** It silently blesses stale content.
> `--update` only advances the pinned commit on a full run; `--doc` / `--public-info` runs
> re-pin just those entries, so incremental work keeps the remaining signals intact.

---

## Workflow

### 1. Check

```bash
node "$SCRIPT" --verbose
```

Reports pinned vs current branch/commit, whether the tree is dirty, and stale documents
ordered `critical → high → normal → low`, each with files added (`+`), removed (`-`) or
modified (`~`). If it's fresh, say so and stop — don't make busywork edits.

### 2. Triage, critical first

For each stale document: read the changed sources, read the document, decide whether the
change alters what it claims. If not (a comment, a rename, a test-only tweak) it still needs
re-pinning so the signal stays meaningful.

### 3. Update, preserving conventions

| Rule | |
|---|---|
| Cite paths | Every technical claim names the file; paths relative to `traxettle-rush/` unless stated |
| Keep the `**Sources:**` footer accurate | It closes every document |
| `01-product/` stands alone | A product reader should never need to open code |
| Verify, don't assume | Read the code; run a probe. Don't infer from the old doc |
| Record defects honestly | Real problems go to the **private** known-issues doc with severity, verified location and a fix |
| Update `INDEX.md` | Anything a reader would search for must be findable |
| Extend `sources` | A document describing new files needs them in the manifest |

### 4. Triggers worth watching

| If this changed | Also update |
|---|---|
| `libraries/shared/src/index.ts` exports | data model, shared libraries, glossary |
| `libraries/shared/src/pool*.ts` | pooling engine **and** pooling functional — they must agree |
| `apps/api/src/routes/*` | API reference; capability matrix if it's a new capability |
| `apps/api/src/utils/pro-gates.ts` | plans & entitlements, capability matrix, API reference |
| `config/websocket.ts` (`WsEventType`) | realtime |
| `pool.schemas.ts` | API reference (bodies/limits), data model |
| A refusal `code` or copy in `pool-ui.ts` | API reference, pooling functional, test scenarios |
| `scripts/local-dev/*` | local development, staging verification |
| `apps/mobile/scripts/*`, `app.json`, `eas.json`, Expo/RN versions | build & release, mobile codemap, troubleshooting |
| `scripts/api-deployment/*` | deployment |
| Tests added/removed, Maestro flows | testing & QA |
| New file under `apps/web/src` or `apps/mobile/src` | the matching code map |
| A new env var or `.env.example` | environments §5 |

### 5. Re-verify live facts

Digests cover files, not deployed state. `MANIFEST.json → liveProbes` lists what to re-check:

```bash
B=https://traxettle-api-staging-943648574702.us-central1.run.app
curl -s -o /dev/null -w 'health %{http_code}\n' $B/health
curl -s $B/api/config | python3 -m json.tool
curl -s -o /dev/null -w 'pools  %{http_code}\n' $B/api/pools/event/x/summary   # 401 present, 404 absent
curl -s -o /dev/null -w 'mock   %{http_code}\n' $B/api/users/profile -H 'Authorization: Bearer mock-x'  # must be 401
curl -s "https://itunes.apple.com/lookup?id=6823113088&country=in" | python3 -c "import json,sys;r=json.load(sys.stdin)['results'][0];print(r['version'],r['currentVersionReleaseDate'])"
```

The App Store lookup is the cheapest way to tell what version is actually **live** versus
merely submitted — release checklists record the submission, not the outcome.

### 6. Re-verify the private known-issues list

A fixed issue still listed is worse than no list. Spot-check the 🔴 entries:

```bash
cd "$REPO/traxettle-rush"
sed -n '140,160p' apps/api/src/routes/events.ts | grep -c requireEventAccess   # 0 = IDOR still open
grep -n "join-event" apps/api/src/config/websocket.ts                           # socket room auth
grep -n "using mock services" apps/api/src/config/firebase.ts                   # silent fallback
grep -rn 'FIREBASE_ENV="staging"' apps/mobile/scripts/build-*.sh                # prod using staging config
(cd apps/mobile && npm test 2>&1 | tail -20)                                    # known failing suites
```

### 7. Re-pin and report

```bash
node $SCRIPT --update && node $SCRIPT     # expect: all up to date
```

Tell the user: which documents were stale and why, which you edited and what changed
materially, which were re-pinned unchanged, anything that contradicted the KB (especially a
known issue now fixed, or a new one), and the new pinned commit.

---

## Adding a document

1. Write it in the right numbered directory, following the existing structure and the
   `**Sources:**` footer. Sensitive content goes in the **private** overlay.
2. Add a manifest entry:

   ```jsonc
   "02-architecture/09-my-doc.md": {
     "criticality": "high",            // critical | high | normal | low
     "restricted": false,              // true ⇒ lives under __restricted__/Traxettle
     "note": "One line on why staleness here matters.",
     "sources": ["traxettle-rush/apps/api/src/services/thing.service.ts"]
   }
   ```

   `sources` may be a file, a **directory** (walked, skipping `node_modules`, `dist`,
   `.next`, `coverage`, `artifacts`, `Pods`, build output), or a **glob** (`**`, `*`, `?`,
   `{a,b}`). Paths are relative to the **repo root**, so monorepo files start
   `traxettle-rush/`.
3. Add it to `INDEX.md`, and to `_sidebar.md` if it should appear on the published site.
4. `node $SCRIPT --init`.

### Criticality

| Level | Use for |
|---|---|
| `critical` | Behavioural contracts people act on: API reference, data model, pool engine, capability matrix, environments, test scenarios, known issues |
| `high` | Detailed reference that drifts: code maps, glossary, realtime, auth, build/release, playbooks |
| `normal` | Conventions, troubleshooting |
| `low` | Narrative: overview, README |

---

## Health check

| Report | Meaning | Fix |
|---|---|---|
| `error MANIFEST.json not found` | Wrong directory or moved KB | Use the absolute `$SCRIPT` path |
| `error repo root does not exist` | Repo moved | Fix `repo.rootRelativeToKb` |
| `private … not present` | Private repo not cloned | Expected; restricted docs are skipped |
| **Missing knowledgebase documents** | Entry points at a file that's gone | Restore it, move it to the right root, or remove the entry |
| **Source patterns matching nothing** | A source was renamed or deleted | Update `sources` — and check whether the doc is now wrong |
| **Not yet pinned** | New entry | `--init` |

## Cadence

| When | Do |
|---|---|
| Before relying on the KB for anything consequential | `node $SCRIPT` |
| After pulling the repo | `node $SCRIPT` |
| After your own non-trivial change | full workflow, then `--update` |
| Before a release | full workflow + live probes + known-issues spot-checks |
| When KB and code disagree | trust the code, fix the KB, report the discrepancy |
