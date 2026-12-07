---
name: traxettle-kb
description: >-
  Answer any question about the Traxettle app — functional, product, architectural,
  data-model, API, build, deploy, test or troubleshooting — from the Traxettle
  knowledgebase, reading source code only when the KB genuinely does not cover it. Use
  this whenever a request concerns Traxettle, shared-expense events, expenses, splits,
  settlements, money pooling, pool cycles, contributions, custodians, overdrafts, the
  Traxettle web/mobile/API apps, or running/building/deploying Traxettle.
---

# Traxettle Knowledgebase

A curated knowledgebase for the **Traxettle** shared-expense app. **Use it before reading
source code.** It exists so routine questions cost one or two file reads instead of an
exploration.

## Locating things (no absolute paths)

Everything is derived from **this skill's own directory**, which you are given when the skill
is invoked. Let `SKILL_DIR` be that directory:

```
SKILL_DIR  <kb>/Traxettle/.devin/skills/traxettle-kb
KB         SKILL_DIR/../../..              → the knowledgebase root (public, docsify site)
PRIVATE    KB/../__restricted__/Traxettle  → sensitive docs, separate private repo
REPO       per KB/MANIFEST.json → repo.rootRelativeToKb   (currently "../../Traxettle")
CODE       REPO/traxettle-rush             → the active Rush monorepo
```

Resolve them once, then use them:

```bash
KB="$(cd "$SKILL_DIR/../../.." && pwd)"
PRIVATE="$(cd "$KB/../__restricted__/Traxettle" 2>/dev/null && pwd)"   # may not exist
REPO="$(cd "$KB/$(python3 -c "import json;print(json.load(open('$KB/MANIFEST.json'))['repo']['rootRelativeToKb'])")" && pwd)"
```

`TRAXETTLE_REPO` and `TRAXETTLE_KB_RESTRICTED` override the derived repo and private roots if
the checkouts live somewhere unusual.

Two documents live in the **private overlay** because they name exploitable weaknesses:
`02-architecture/07-auth-and-security.md` and `04-engineering/02-known-issues-and-debt.md`,
alongside `REMEDIATION.md`. Never paste their contents into anything public-facing.

---

## How to answer

**Step 1 — always read `$KB/INDEX.md` first.** It maps questions to documents. Don't guess
filenames.

**Step 2 — read the one or two documents it names.**

| Topic | Document |
|---|---|
| What the app is, personas, surfaces | `01-product/00-overview.md` |
| A domain term's precise meaning | `01-product/01-glossary.md` |
| "Is X supported?" | `01-product/02-capability-matrix.md` |
| Workflows, state machines, who-can-do-what | `01-product/03-user-journeys.md` |
| Money pooling, functionally | `01-product/04-money-pooling-functional.md` |
| Free vs Pro, entitlements, billing | `01-product/05-plans-entitlements-billing.md` |
| Components, request flow, runtime config | `02-architecture/00-system-architecture.md` |
| Firestore collections, types, invariants | `02-architecture/01-data-model.md` |
| Endpoints, bodies, error codes | `02-architecture/02-api-reference.md` |
| Pool maths: allocation, overdraft, reconciliation, netting | `02-architecture/03-money-pooling-engine.md` |
| "Which file does X?" (web / mobile) | `02-architecture/04-web-codemap.md` · `05-mobile-codemap.md` |
| Shared library exports | `02-architecture/06-shared-libraries.md` |
| Tokens, access control, rules | `07-auth-and-security.md` *(private)* |
| WebSocket rooms and events | `02-architecture/08-realtime.md` |
| Environments, URLs, env vars | `03-operations/00-environments.md` |
| Running locally | `03-operations/01-local-development.md` |
| Web + iOS + Android against staging | `03-operations/02-staging-verification-guide.md` |
| Manual test scenarios | `03-operations/03-staging-test-scenarios.md` |
| Builds, signing, versioning, Expo/Xcode | `03-operations/04-build-and-release.md` |
| Cloud Run deploys | `03-operations/05-deployment.md` |
| Test suites and how to run them | `03-operations/06-testing-and-qa.md` |
| Symptom → fix | `03-operations/07-troubleshooting.md` |
| Code style and patterns | `04-engineering/00-conventions.md` |
| "I need to add X" | `04-engineering/01-change-playbooks.md` |
| Known defects and trade-offs | `02-known-issues-and-debt.md` *(private)* |

**Step 3 — go to source only when you need exact current code to modify, a detail finer than
the KB records, or the KB looks wrong.** Start from the path the KB cites.

**Step 4 — report gaps.** If the KB didn't answer, say so, name the document that should have
covered it, and offer `traxettle-kb-refresh`.

---

## Non-negotiable facts

1. **Two funding models, one ledger.** `Event.fundingModel` is `peer_to_peer` (absent ⇒
   this), `pool`, or `hybrid`. `Expense.fundingSource` is `self` (absent ⇒ this), `pool`, or
   `pool_reimbursement`. **Absent always means today's behaviour. Nothing is backfilled.**
2. **Pool amounts are integer minor units**, always suffixed `Minor`. Core
   `Expense.amount` / `Settlement.amount` are float major units.
3. **`Balance.amount` and `PoolEntityShare.netMinor`: positive = owed, negative = owes.**
4. **Only *confirmed* contributions move the pool balance; only *approved* draws deduct.**
5. **The pool balance is derived on every read, never stored.**
6. **Fair shares weight agreed commitment, not amounts paid** — a non-payer still owes.
7. **Pre-authorised draws are refused past the overdraft floor; already-incurred money is
   always recorded and flagged.** The pause is **latched**.
8. **Nobody approves their own pool spend** — except the custodian (`canApproveDraw`).
9. **The API is authoritative.** Never re-derive a balance, headroom, caption or validation
   rule in a client — import from `@traxettle/shared`.
10. **Group pools ("Several of us") are a Pro feature, released in production.** Only the
    pool's creator needs Pro; **everyone invited joins free**. Same for expenses in another
    currency: one Pro organiser, and everyone in their events can use it.
11. **A lapsed subscription still reads `tier: 'pro'` with status `expired`.** Use
    `hasActivePro()`, never `tier === 'pro'`.
12. **`mock-<uid>` tokens work only when `APP_ENV=local` / `NODE_ENV=test|development` /
    `ALLOW_MOCK_AUTH=true`.**
13. **Web and mobile consume `@traxettle/shared` from its built `dist/`** — rebuild after any
    change to it.
14. **Store billing (RevenueCat / Play / Apple IAP) ≠ event settlement** (manual by default;
    gateway pilot off, Razorpay SDK removed).

---

## When asked to write code

1. `04-engineering/01-change-playbooks.md` — the files to touch, in order.
2. `04-engineering/00-conventions.md` — the patterns actually used here
   (`apps/api/src/routes/pools.ts` is the reference route; `libraries/shared/src/pool-math.ts`
   the reference pure module).
3. `02-known-issues-and-debt.md` *(private)* — so you neither re-break a deliberate trade-off
   nor get blamed for a pre-existing failure.

## When asked to run, build or test

`03-operations/00-environments.md` → `01-local-development.md` or
`02-staging-verification-guide.md` → `03-staging-test-scenarios.md` →
`07-troubleshooting.md`. For builds and the Expo/Xcode toolchain, `04-build-and-release.md`.

## When asked for functional / product output

Build specs, user stories and release notes from `01-product/` alone — those documents stand
without code. Use `02-capability-matrix.md` for honest scope boundaries (what is ❌, not only ✅).

---

## Rules

- **Cite your source** — the KB document, and the code path it cites.
- **Never invent** an endpoint, field, env var, script or command. If it is in neither the KB
  nor the code, say it does not exist.
- **Prefer correction over agreement.** If the user's premise contradicts the KB, or the KB
  contradicts the code, say so and show the evidence.
- **Distinguish supported from planned.**
- **Never leak the private overlay** into public text, posts, store listings or issues.
