# Testing & QA

---

## 1. The test estate

| Layer | Tool | Location | Scope |
|---|---|---|---|
| Shared library unit | Jest + ts-jest | `libraries/shared/src/__tests__/` | money helpers, presets, allocation, overdraft, reconciliation (incl. randomised invariants) |
| UI library unit | Jest + `@testing-library/react` | `libraries/ui/src/__tests__/` | components, theme, toast |
| API unit + integration | Jest + Supertest | `apps/api/src/__tests__/` | every route, every service, middleware, config |
| API regression | Jest | `apps/api/src/__tests__/regression.test.ts` (898 lines) | end-to-end behaviour guard |
| Web unit | Jest (jsdom) | `apps/web/src/__tests__/` | pages, hooks, utils, **pool components** |
| Mobile unit | Jest | `apps/mobile/src/__tests__/` | contexts, hooks, pool service |
| Web E2E | Playwright | `e2e/tests/` | full browser journeys |
| Mobile E2E | Maestro | `apps/mobile/maestro/flows/` | device/simulator journeys |
| API smoke | plain Node | `scripts/local-dev/pool-smoke.mjs` | live pooling check against a running API |
| Manual | — | [`03-staging-test-scenarios.md`](03-staging-test-scenarios.md) | scripted exploratory passes |

---

## 2. Run everything

```bash
cd /Users/vkarkhanis/workspace/Traxettle/traxettle-rush

# prerequisite
node common/scripts/install-run-rush.js install
node common/scripts/install-run-rush.js build --to @traxettle/shared --to @traxettle/ui

# typecheck (exactly what CI does)
(cd apps/api && npx tsc --noEmit) && \
(cd apps/web && npx tsc --noEmit) && \
(cd apps/mobile && npx tsc --noEmit)

# unit tests
(cd libraries/shared && npm test)
(cd libraries/ui && npm test)
(cd apps/api && npm test)
(cd apps/web && npm test)
(cd apps/mobile && npm test)       # 38 suites / 329 tests pass (2026-12-24, TA-51)

# coverage
(cd apps/api && npm run test:coverage)
(cd apps/web && npm run test:coverage)
(cd libraries/ui && npm run test:coverage)
(cd apps/mobile && npm run test:coverage)

# regression
(cd apps/api && npm run test:regression)

# E2E
(cd e2e && npx playwright test)

# Maestro (needs a simulator/emulator)
(cd apps/mobile && npm run test:maestro:ios)
(cd apps/mobile && npm run test:maestro:android)
```

Rush equivalents exist (`rush test:api`, `rush test:e2e`, `rush test:maestro`, …) but shell
out to a **global `rushx`**; if you do not have one, call the package scripts directly as
above. CI does the same.

---

## 3. API tests

`apps/api/src/__tests__/`

| File | Covers |
|---|---|
| `routes/pools.flows.test.ts` (794) | the full pooling lifecycle per use case |
| `routes/pools.cover.test.ts` | who is credited for a covered shortfall: groups, splits, Fund, "Just me" (TA-111) |
| `routes/pools.late-group.test.ts` | a group made after the pool starts: leftover and held money, loans, claims, shared costs, leavers, and the next month (TA-113) |
| `routes/pools.leaving.test.ts` | a leaver finishing their payments, names of former members (TA-103) |
| `routes/pools.recurring.test.ts` (307) | cycles, carry-forward, membership changes |
| `routes/expenses.test.ts` | expense CRUD incl. the pool funding paths |
| `routes/expenses.former-member.test.ts` | who can change an expense after its payer left or was removed: shared, pool and claims (TA-120) |
| `routes/expenses.emails.test.ts` | who is emailed about a shared or private expense, and when it changes between the two (TA-85) |
| `routes/events.test.ts`, `events.pro-gating.test.ts` | event CRUD, Pro gating |
| `routes/groups.test.ts`, `invitations.test.ts`, `users.test.ts`, `health.test.ts` | the rest of the surface |
| `routes/invitations.unverified-email.test.ts` | Matching an invitation by a confirmed email only, the confirmation email, and who sees the invited address (TA-69) |
| `routes/auth.linking.test.ts` | Google and Apple sign-in to an account that already exists, and everyone who signed in before (TA-72) |
| `routes/invitations.removal.test.ts` | Removing someone withdraws their pending invitations (TA-68), for trips, events and households: how they're matched, what is kept, inviting again, a failure part-way |
| `routes/households.test.ts`, `not-for-household.test.ts`, `config.test.ts`, `config/features.test.ts` | Households (TA-46): create, list, settings, hidden income, the limit of 3 at once, the switch, and the refusal on every split-expense, group, pool and settlement route that names an event |
| `routes/end-access.test.ts` | Signing out on one device and on all, deleting an account, and signing up again with the same id (TA-87): what is refused, and that expenses, balances, pool and names stay as they were |
| `routes/event-files.test.ts` | Uploaded files go with their trip or its only member's account (TA-64): every kind of file, Storage failing and trying again, uploads during a deletion. Also with their settlement or expense, which links may delete a file, and that only its uploader can delete a receipt (TA-67) |
| `routes/storage-proxy.test.ts` | On the emulators, an uploaded file's link opens it, and the route is `404` elsewhere (TA-66). A small server stands in for the Storage emulator and its rules |
| `routes/households.lifecycle.test.ts` | Deleting and archiving households (TA-49): nothing left behind, interrupted deletion, account deletion, read-only. Its store keeps the sub-collections of a deleted document, as Firestore does: `createMemoryFirestore({ keepOrphans: true })` |
| `routes/billing.test.ts`, `internal-entitlements.test.ts` | RevenueCat webhook, tier switch |
| `services/pool.service.test.ts` (284) | pool orchestration |
| `services/settlement.service.test.ts` | greedy algorithm, entity balances, initiate/approve, auto-settle, on-behalf-of, edge cases |
| `services/fx-rate.service.test.ts` | predefined, reverse, EOD cache/fetch/error, `convert`, provider routing |
| `services/{auth,event,expense,group,invitation,email,entitlement,payment,revenuecat,billing-events,upload}.service.test.ts` | per-service |
| `middleware/auth.test.ts` | the token ladder and the **mock-auth refusal** outside local/test |
| `utils/event-guards.test.ts`, `utils/notification-helper.test.ts` | lock states, notification fan-out |
| `utils/escape-html.test.ts`, `services/email.service.test.ts` | typed values in emails, for each field of each kind of email (TA-90); the history emails are in `events.test.ts` and `invitations.test.ts` |
| `config/firebase.test.ts`, `config/websocket.test.ts` | backend selection; who may connect, join and keep listening (real server and client), emitters |
| `regression.test.ts` (898) | broad behaviour guard |

> **`socket hang up` / `ECONNRESET` in API tests (fixed, TA-70, 2026-12-23):** supertest starts a server for
> each request with `listen(0)`, on every interface (`::`), then connects to `127.0.0.1`. macOS can give `::` a
> port that another program already holds on `127.0.0.1` (IDEs, emulators and Claude Code all do), and that
> program gets the request. The test saw `socket hang up`, `ECONNRESET` or an empty 404. In 8 traced runs of
> the old setup, all 22 requests that missed the test's server had gone to such a port. Jest retried failed
> tests once, which hid most of it: without the retry, 13 of 16 runs failed. Keep-alive was not the cause:
> superagent opens a new connection for each request by default.
>
> `jest.config.ts` now maps `supertest` to `__tests__/helpers/loopbackSupertest.ts`: one server per app on
> `127.0.0.1`, with its connections reused. The retry is gone, so a failed API test is a real failure. Two rules
> if you change it: test servers must `listen(0, '127.0.0.1')`, and must not be started per request. A closed
> connection keeps its port for 30 s, so a loopback server per request ran out of ports (`EADDRNOTAVAIL`) after
> about 7 runs in a row. Verified at `fix/TA-70-api-test-socket-hangups`: 25 of 25 back-to-back runs passed.

### Test harnesses

| File | Purpose |
|---|---|
| `__tests__/helpers/memoryFirestore.ts` (147) | An in-memory Firestore mirroring the API's own fallback, so route tests run with no Firebase at all. **Limits:** `runTransaction` runs one transaction at a time and doesn't roll back, as does the API's own fallback (TA-46), so real conflicts between two writers need the Firebase emulator |
| `__tests__/helpers/loopbackSupertest.ts` | Supertest with one server per app on `127.0.0.1`. Tests import `supertest` as usual (TA-70) |
| `__tests__/helpers/poolHarness.ts` (118) | Builds pool fixtures — events, cycles, contributions, draws — so a pooling test is a few lines |
| `__tests__/utils/firestore-merge.test.ts` | Pins the stand-in's `set(merge)` / `update()` semantics to the real SDK's |

Use these rather than mocking `firebase-admin` by hand.

---

## 4. Shared-library tests

| File | Lines | Notes |
|---|---|---|
| `pool-math.test.ts` | **700** | The crown jewel: allocation exactness, overdraft/latch transitions, `evaluateDraw` for all three policies × already-incurred, reconciliation across every surplus/deficit policy, membership splits, **and randomised invariant checks** (Σnet === closing, parts sum to total) |
| `index.test.ts` | 615 | Core types + a snapshot of the exported surface — ⚠️ adding an export updates the snapshot, which is intentional: it makes API-surface changes visible in review |
| `pool.test.ts` | 156 | Presets, funding helpers, minor-unit conversion incl. zero-decimal currencies |
| `pool-ui.test.ts` | 183 | Formatting, refusal copy, receipt rule, meter geometry, funding-choice validation |
| `household-dates.test.ts`, `household-math.test.ts`, `household-calculator.test.ts`, `household-costs.test.ts` (TA-51) | — | Household tracker (TA-45): time zones, month ends, schedule dates, monthly totals, calculator rounding, the 12-month check, and random ledgers against a full recount |

Target: **100% coverage**. If you add a branch to `pool-math.ts`, add a test.

---

## 5. Web tests

`apps/web/src/__tests__/` — `pool/pool-components.test.tsx` (340),
`pool/pool-interactions.test.tsx` (358), `pool/pool-logic.test.ts`,
`hooks/useSocket.test.ts`, plus `app/`, `config/` and `utils/` (with snapshots).
`app/event-detail-invitations.test.tsx` renders the event page and hands it live messages (TA-71); start from it for other `useEventSocket` cases.
`app/event-detail-expenses.test.tsx` renders the same page's expenses list for "Exclude private" (TA-106).
`household/` renders the household screens against a pretend API: put answers in `harness.tsx`'s `answers` by "VERB path" and read `changes()` (TA-50).

`jest.config.cjs` applies coverage thresholds that **include the pool and household components**, so new
such UI without tests fails `npm test`.

---

## 6. Mobile tests

`apps/mobile/src/__tests__/` — `context/` (AuthContext entitlement hydration + switch),
`hooks/`, `services/pool.test.ts` (127), `version-script.test.ts` (145 — drives
`scripts/version.mts` against a throwaway `apps/mobile` via `TRAXETTLE_MOBILE_DIR`),
`subscriptionTerms.test.ts`, plus snapshots.

`household/` renders the household screens against a pretend API; see the [mobile code map](../02-architecture/05-mobile-codemap.md) §7 (TA-52).

---

## 7. Playwright E2E

`e2e/` — `@playwright/test` 1.42, Chromium only, serial (`workers: 1`,
`fullyParallel: false`), 30 s timeout, HTML report, trace on first retry, screenshot on
failure, 2 retries in CI.

**It starts its own servers on dedicated ports** so it never collides with your dev stack:

| Service | Port | Env |
|---|---|---|
| API | **3201** | `APP_ENV=local`, `INTERNAL_TIER_SWITCH_ENABLED=true`, `PAYMENT_ALLOW_REAL_IN_NON_PROD=false` |
| Web | **3200** | `NEXT_PUBLIC_APP_ENV=local`, `NEXT_PUBLIC_API_URL=http://localhost:3201`, `NEXT_PUBLIC_ALLOW_LOCAL_TIER_SWITCH=true` |

`reuseExistingServer: false` — it always starts fresh. Note the `webServer` commands use
`rushx`, so a **global `rushx`** is required to run Playwright.

Specs: `auth`, `navigation`, `events`, `event-detail`, `expenses`, `expense-lifecycle`,
`groups`, `invitations`, `settlements`, `closed-events`, `tier-entitlements`, `household-ui` (TA-50: the household screens, by an admin and a member; TA-51: the calculator; TA-95: costs that are still there later; TA-97: scheduled costs, and any interval; TA-78: what is free to spend; TA-53: last month's balance below zero, paying from the emergency fund, another budget than the recommended one and a budget from next month), `household-api`,
`household-entries`, `household-schedules`, `household-lifecycle`, `event-files` (run the household ones and `event-files` on the emulators too: only they show real conflicts and keep files),
`uploaded-file-links` (TA-66; skipped unless on the emulators), `security-rules` (TA-73; skipped unless on the emulators: a user's own token against the real rules files. In CI only the API's `config/security-rules.test.ts` checks them, by reading the files), `invitations-live` (TA-71: two people's open pages, one withdraws an invitation; wait for the `join-event` frame before acting, or the message can be missed).
On the emulators the API reaches Storage through `helpers/storage-proxy.mjs` (port 9198), so a test can make Storage fail for one path (TA-67).
`invitations` has one test that needs the emulators: opening the confirmation link (TA-69). Mock users count as having confirmed `mock@example.com`.
The in-memory store keeps Firebase users too, so `POST /api/auth/register` works with it. It issues no Firebase ID tokens and refuses any (TA-72).
`end-access` (TA-87) runs only on the emulators. Firebase keeps each sign-in's own `auth_time` in renewed tokens, but the **emulator puts the account's last sign-in in all of them**. So on the emulator,
signing out on the device that signed in last can sign out the others once their tokens renew. That doesn't happen with real Firebase.

`web-sign-in` (TA-89; only on the emulators) signs in through the login page, then reloads pages with an expired token and signs out. `playwright.config.ts` points the web app at the
emulator project for it, and the test turns on `traxettle.dev.firebaseEmulatorEnabled`. With `FIREBASE_USE_EMULATOR=true` the **API accepts expired tokens**, so the test checks that the
website never sends one. To see real refusals, run the API with `FIREBASE_USE_EMULATOR=false`, the emulator hosts set and a made-up service-account key.

`sign-in-linking` (TA-72; half of it needs the emulators) signs in with Google and Apple through `helpers/providers.ts`: the run signs its own tokens, and `helpers/trust-test-tokens.cjs`,
loaded only into the API under test, makes it trust them. The web profile page needs a real Firebase session, so it can't be opened with a mock token: sign in on the emulators, as `web-sign-in` does.
`hydration` (TA-80) fails on any React hydration warning on sign-in, the dashboard and an event page, in light and dark, and with a theme saved only in `localStorage`. React logs these only in development, which is what the suite runs.
**Two checkouts can't run the suite at once** on the same ports: the second API stops with `EADDRINUSE` and its tests may reach the other one's API. Use a temporary copy of `playwright.config.ts` with other ports.
`page-width` (TA-79) checks that no page is wider than a 375 px screen, with the event page on every tab, and that the header's controls fit and work at 375 and 1280 px in light and dark. Add new pages to its lists. It also covers households with long names and large amounts (TA-82): the dashboard card, create, every tab, the calculator and the dialogs. A dialog that is too wide scrolls inside itself, not the page, so check it with `visitDialog` or `expectDialogFits`.
**Filtering to one spec:** the filter is matched against the full path, folders included. `npx playwright test page-width` in a worktree named `ta-82-page-width` runs the whole suite; use `npx playwright test 'tests/page-width\.spec'` (TA-82).
Helpers: `helpers/api.ts`, `helpers/auth.ts` (which uses the `localStorage` mock-token
trick), `helpers/household.ts` (TA-53).

**Don't save files under `apps/` while a suite runs (TA-54).** The Playwright and Maestro runners start the API with `nodemon`, which
restarts it on every saved file in `apps/api/src`, tests included. A page that loads at that moment shows *Unable to reach server* and the
test times out, which looks like a flake.

**Household tests and dates (TA-53).** Take `ZONE`, `day()`, `month()` and `createHousehold()` from `helpers/household.ts`. `ZONE` is
`Pacific/Pago_Pago` or `Pacific/Kiritimati`, whichever has midnight at least an hour away, and its date is never the UTC one: a test
passes on a month's last day, and code that takes the UTC date instead of the household's fails. To try another date, load a script
that shifts `Date` into both the tests and the API with `NODE_OPTIONS=--require`.

**The expense form needs its people first (TA-53).** On web, **Create** is enabled before the people to split with have loaded, and pressing it then
shows "Select at least one group or individual to split with". `expenses.spec.ts` accepted that error as a pass; it now waits with `splitRow()`.

```bash
cd e2e
npx playwright install --with-deps chromium   # first time
npx playwright test
npx playwright test --headed
npx playwright test --ui
npx playwright show-report
```

---

## 8. Maestro mobile E2E

`apps/mobile/maestro/`

| Flow | Covers |
|---|---|
| `flows/auth/auth-and-profile.yaml` | auth + profile smoke |
| `flows/navigation/history-and-invitations.yaml` | invitations inbox, closed-events history, and what Help says about Free to spend (TA-94) |
| `flows/events/create-and-manage.yaml` | event creation and management |
| `flows/events/edit-expense-load-error.yaml` (TA-35) | an expense that can't be loaded: the error and no form, Try again, then edit and save. `scripts/hide-expense.js` takes the expense out of the Firestore emulator and puts it back |
| `flows/groups/create-group.yaml` | group creation |
| `flows/settlement/same-currency-mock.yaml` | same-currency settlement **including payer retry** (asserts `Retry Payment` then re-triggers before payee confirmation) |
| `flows/settlement/multi-currency-mock.yaml` | USD → INR with the EOD FX path |
| `flows/households/household.yaml` | a household by its admin: create, expense, monthly bill, pay it, budget, a scheduled calculator cost and one every 2 years (TA-97), still there after the app was closed (TA-95), a budget from the calculator and what is free to spend (TA-78), archive, reopen, delete (TA-52). Needs `HOUSEHOLD_TRACKER_ENABLED` on, which is the default locally. |
| `flows/households/shared-household.yaml` (TA-53) | two people: invite by email and accept, last month's ₹3,000 shortfall in this month's balance, add money, move some to the emergency fund and pay from it, what a member can't do. `scripts/seed-household.js` makes the household and last month's expense through the local API, since the calendar needs a different number of taps each day |

```bash
cd apps/mobile
npm run test:maestro                 # all flows, no artifacts
npm run test:maestro:artifacts       # + screenshots/logs → maestro/artifacts/
npm run test:maestro:android         # MAESTRO_DEVICE defaults to emulator-5556
npm run test:maestro:ios

# or a single flow
maestro test maestro/flows/auth/auth-and-profile.yaml
```

Runner behaviour (`maestro/scripts/run-maestro.sh`):

| Variable | Default | Effect |
|---|---|---|
| `MAESTRO_USE_FIREBASE_EMULATOR` | `true` | boots auth/firestore/storage emulators for the run |
| `MAESTRO_MANAGE_API` | `true` | starts and stops the API in emulator mode |
| `MAESTRO_API_PORT` | `3001` | emulator-backed API port |
| `MAESTRO_DEVICE` | `emulator-5556` (Android) | target device |
| `RUN_ID` | `$(date +%s)` | artifact folder name |

Also, on Android (TA-26), the runner turns **stylus handwriting off**
(`adb shell settings put secure stylus_handwriting_enabled 0`) on `MAESTRO_DEVICE`, or on every
attached Android device when none is named. It puts the old value back when the run ends. Ctrl-C
or `kill` now ends the runner (exit 130/143) instead of cleaning up and carrying on. Metro is
stopped through the runner's own process tree only: the old `pkill -f "expo start --port 8081"`
could kill a later run's Metro.

On Android the runner also turns **Google Autofill off** (TA-40):
`adb shell settings put secure autofill_service null`, on the same devices, with the old value put back on
exit, Ctrl-C or kill. The Autofill sheet (account and password suggestions for the emulator's own Google
account) took Maestro's keystrokes: on 2026-12-17 the preflight's password stayed empty and it stopped with
"sign-in didn't reach the local API" (`emulator-5556`, where the value was
`com.google.android.gms/.autofill.service.AutofillService`). Both settings now live in
`maestro/scripts/android-settings.sh`, which the runner sources (`override_secure_setting` /
`restore_secure_settings`). A key that was unset before the run (`settings get` prints `null`) is restored
with `settings delete`, never by writing "null" back. It's covered by
`apps/mobile/src/__tests__/android-settings-script.test.ts`, a Jest test that uses a fake `adb`. Not
covered: Credential Manager (`secure credential_service`, Android 14+). If a password sheet still shows up
with autofill set to `null`, check that setting next. Verified at `chore/TA-40-maestro-autofill-off@5a6b8be`
(PR #65): unit tests only. With it merged, Android run `20261217-163149` (`release/1.2.6@e88a07e`) showed no
Autofill sheet and passed 11/12 (the failure was TA-41, below).

**Going back from a pool screen (TA-41).** Pool flows used to go back to the event `while: visible:
pool-summary`. `pool-summary` is the pool screen's *first* card, so when the screen was left scrolled
down (Android, Medium Phone API 36.1, after the Cab spend in `pools/phase3-permissions`) the check was
false, no Back was sent, and the next tap on `event-detail-tab-expenses` failed. The app was right (the
spend showed *awaiting approval*). All three places (two in `phase3-permissions`, one in
`other-currency`) now call **`subflows/back-to-event.yaml`**: while `event-detail-tab-expenses` isn't
visible (at most 3 times), scroll up looking for it (the event's tabs scroll with the page, they aren't
pinned), and only if it's still missing go back. It ends by waiting for the tab. Don't test for a card
that may be scrolled away; test for where you want to end up. In PR #66 (`test/TA-41-pool-flow-go-back@a2c6d21`): `maestro check-syntax` OK; verified on Android in run `20261217-212406` (`release/1.2.6@4ef51df`, Medium Phone API 36.1): `back-to-event` reached the event's tabs in `phase3-permissions` and `other-currency` (which passed).

**A toast lies over the back button, but lets taps through (TA-81).** For about 3 seconds after `Alert.alert` shows a toast, its card
covers the header. Until TA-81 the card took the tap, so Back did nothing: `BackButton` on iOS and the header arrow on Android (not the system
back, which `go-back.yaml` uses there). Now the whole toast layer has `pointerEvents="none"`. `go-back.yaml` and `sign-out.yaml` don't wait for the
toast, so on iOS a flow that calls `go-back` right after a toast fails if toasts block Back again: don't add a wait. No flow covers Android's header arrow; the unit tests in
`FeedbackContext.test.tsx` do. An alert without buttons is a toast: there is no **OK** to tap. Verified at `fix/TA-81-toast-blocks-back@d188fb7`: Back works while a toast shows on iOS (iPhone 17 Pro) and Android (Pixel 8 Pro), and toasts still show above an open sheet; `households/household`, `households/shared-household` and `pools/phase3-permissions` pass on iOS, `households/household` on Android.

**Two Maestro steps to avoid (TA-53).** `scrollUntilVisible` with `centerElement: true` swipes even when the element is on screen already, and can push
it under the header, where the tap misses it. And don't wait for a success message on Android: on a slow emulator a tap can take over 10 seconds to
return, and the message is gone after 3. Check what the change leaves on the screen (`pools/phase3-permissions` checks that `approvers-unused` is gone).

**A slow Android emulator (TA-54).** After about 70 minutes beside an iOS run, the app took 9 to 11 seconds to open instead of 2 to 6. `sign-out`
waited 6, then pressed Back on the splash screen and closed the app, so 9 of 14 flows failed on `login-email-input`. `subflows/sign-up.yaml` now waits up
to 60 seconds for the sign-in screen on Android. Restart the emulator before a long run. Verified at `chore/TA-54-household-release-prep` (PR #98): 14 of 14 on
iOS (66 minutes) and on Android (2 hours 29 minutes); Playwright 219 on the emulators, 202 passed and 16 skipped in memory with one test rerun; unit suites
467 shared, 19 UI, 1,882 API, 326 web, 340 mobile.

**Accepting an invitation sent to an email (TA-53).** Since TA-69 the API answers 403 `EMAIL_NOT_CONFIRMED` until the person has confirmed that
email, and a user made by `sign-up` hasn't. From then until TA-53 the flows where someone accepts were broken (seen in `groups/create-group`; both `settlement`
flows and `pools/phase3-permissions` accept the same way), unnoticed because Maestro isn't in CI. `subflows/tap-accept.yaml` now runs `scripts/confirm-email.js`, which confirms
it in the Auth emulator; `accept-invitation.yaml` uses it, needs `EMAIL`, and waits for "Accepted". An accepted event invitation stays in the list with
that badge, while a household's opens the household. Verified at `test/TA-53-household-regression@1a43635` (PR #95): all 14 flows pass
on iOS (iPhone 17 Pro) and Android (Pixel 8 Pro and Medium Phone), three after correcting a step; Playwright 190 passed and 16 skipped in memory, 206 passed on the
emulators; unit suites 463 shared, 17 UI, 1,871 API, 321 web, 336 mobile. After the review fixes (`57c9a78`): Playwright in memory again, and `shared-household` on both platforms.

**Text typed into the wrong field on Android (TA-42).** Maestro sometimes reports a tap on the next
text field as done while the cursor stays in the previous field, so the next `inputText` lands there.
Seen twice on 2026-12-17 (Medium Phone API 36.1): run `20261217-211433`'s preflight typed the password
into the email field (no sign-in was sent, so the runner stopped with "didn't reach the local API",
though the app build was fine), and run `20261217-212406`'s `phase3-permissions` typed the third user's
email into the display-name field. **Fix:** sign-in and sign-up fields go through
**`subflows/enter-text.yaml`** (env `FIELD`, `TEXT`): wait for animations, tap, and on Android tap again
(up to 3 times) until `{id: FIELD, focused: true}` is visible; type; check the field's text matches
`TEXT|•+` (a hidden password reports dots), and if not, clear it and type once more. Clearing is tap +
`eraseText: 80`, **three times**: a tap leaves the cursor where it lands, and `eraseText` only deletes
what's before the cursor (a single pass left `ple.com` behind). Maestro has no End key, and
`pressKey: Remote Dpad Right` at the end of the text moves focus to the next control, so don't use it
to reach the end. `TEXT` is matched as a regex, so it must not contain `+ * ? ( ) [ ]`. Used by
`sign-in`, `sign-up`, `preflight.yaml` and both sign-ins in `auth/auth-and-profile`. **Write new
form-field steps with `enter-text`** (PIN fields: `enter-pin`). Other `inputText` steps (event names,
amounts, invites) don't use it yet. The preflight's STOP message now says to look at its screenshots
first. `COMMAND_REFERENCE.md` §6.2 has the emulator disk-resize steps. Verified on Android
(`emulator-5556`, Medium Phone API 36.1) at `test/TA-42-maestro-field-entry`: `auth/auth-and-profile` passed
(run `20261217-224559`; `phase3-permissions` froze at a launch there, the ANR above), the new preflight and
`pools/phase3-permissions` passed (run `20261217-232511`, 17 field entries), and a scratch flow proved the
focus selector tells fields apart, the clear-and-retype path, and the dots match. iOS not run.

**Emulator disk (2026-12-17).** A 6 GB AVD data partition (the default) filled up: installs failed with
`INSTALL_FAILED_INSUFFICIENT_STORAGE`, and with ~365 MB free every `clearState` relaunch hit an ANR
("Traxettle isn't responding", `Input dispatching timed out`), failing 11/12 flows at
`login-email-input`. Fix: stop the emulator, set `disk.dataPartition.size=16G` in
`~/.android/avd/<name>.avd/config.ini`, boot once with `-wipe-data`. Check which AVD is on
`emulator-5556` with `adb -s emulator-5556 emu avd name`: the run log's first line (`Running on …`)
names it too.

Firebase test data is cleaned **before and after** every run via
`maestro/scripts/cleanup-firebase-maestro.js`. A seeded emulator snapshot lives in
`maestro/.firebase-data/`.

### Pooling flows now exist

The earlier gap is closed. `maestro/flows/pools/` has **`kitty.yaml`**, **`after-leaving.yaml`** (TA-103),
**`limits-and-shortfall.yaml`** (TA-105), **`other-currency.yaml`** and **`phase3-permissions.yaml`**, and the suite was restructured
around a reusable **`subflows/`** library (`sign-in`, `sign-up`, `sign-out`,
`create-split-event`, `add-expense`, `invite`, `accept-invitation`, `tap-accept`, `open-event`, `set-pin`,
`switch-to-pro`, `go-back`, `close-number-pad`, `after-sign-in`, `enter-pin`, `enter-text`, `back-to-event`) plus `flows/config.yaml` and
`preflight.yaml`.

Supporting scripts: `maestro/scripts/build-test-app.sh` (builds a Debug app for the local
API), `capture-screenshots.sh`, `seed-screenshots.js`, `png-orientation.js`, `user-id.js`,
`confirm-email.js`, `attach-receipt.js` (puts a receipt on an expense through the local API, so a flow needn't use the photo picker), `seed-household.js`, `seed-left-fund.js`, `pay-left-fund.js`, `seed-short-kitty.js` (a Kitty ₹100 short, with a friend and a group),
and `maestro/screenshots/app-store.yaml` — **App Store screenshots are generated by Maestro**.

Flows are confirmed passing **on Android as well as iOS**.

> **Run on 2026-12-07 (iOS, iPhone 17 Pro).** `stage@14fdcc3` plus PRs #47–#50 passed 10 of 11
> flows. `flows/auth/auth-and-profile.yaml` failed on plain `stage` too, because after *Lock session*
> the unlock screen rejected PIN `1234`. **Fixed by TA-25 (PR #52), which was an app bug, not a
> test bug.** The PIN was one plain-text, device-wide keychain item that sign-out never cleared, and
> the iOS keychain survives `clearState` and reinstall. So the freshly registered test user skipped
> PIN set-up and was checked against a PIN left on the simulator that wasn't `1234`. A fresh 1.2.3
> Debug native build failed the same way on plain stage, which ruled out a stale build. The PIN is
> now hashed and tied to its account (see
> [`../02-architecture/05-mobile-codemap.md`](../02-architecture/05-mobile-codemap.md) §5,
> *Session lock and PIN*). The auth flow also checks that a wrong PIN is refused. With TA-25 the
> **full suite passes 11/11 on iOS** (iPhone 17 Pro, iOS 26.5, 37 min).
>
> **Android (TA-26, 2026-12-07/08): fixed, and the cause was the emulator, not the app.** The
> preflight stopped ("the app's sign-in attempt didn't reach the local API"): the email was typed,
> the password field was left empty, and no `/api/auth/login` arrived. The cause is **stylus
> handwriting**. The emulator's touchscreens report `TOUCHSCREEN | STYLUS` (`adb shell dumpsys
> input`), and on Android 14+ handwriting is on unless `secure stylus_handwriting_enabled` is 0
> (here it was unset). So a touch on a text field can start handwriting: Gboard swaps the keyboard
> for its floating handwriting toolbar (mic, backspace, ✓, emoji, menu down the left edge). The
> first time, it shows a full-screen "Stylus" introduction, which swallowed the password and the
> Sign In tap. Once the introduction was dismissed by hand the preflight passed, but flows still
> failed: e.g. `pools/phase3-permissions`' invite sheet stayed open with the toolbar flickering
> over it, and Send didn't register. Ruled out: networking (the emulator reaches `10.0.2.2:3001`,
> `:9099` and `:8081`), Metro, and a stale build (the 1.2.2 Debug app passes once handwriting is
> off, so no rebuild was needed). `run-maestro.sh` now turns handwriting off for the run (see the
> runner notes above). Result: **11/11 flows on Android** (`emulator-5556`, AVD
> `Maestro_Pixel_8_Pro`, Android 16 / API 36, 47 min), verified at
> `fix/TA-26-android-maestro-preflight@208d72c` (PR #53). The same commit passes **11/11 on iOS**
> (iPhone 17 Pro, iOS 26.5, 31 min; the simulator keychain was reset first, because `stage` doesn't
> have TA-25 yet). During that iOS run, SpringBoard crashed in `XCTAutomationSupport`
> (`-[XCTAutomationSession initWithAccessibilityFramework:dataSource:]`, `EXC_BAD_ACCESS`). That's
> an Apple simulator/XCUITest bug Maestro's iOS driver triggers. It also happened during the TA-25
> run, and the flows still pass. Dismiss the crash dialog. Testing by hand on the emulator with the
> mouse also counts as stylus input, so expect the same toolbar there. To turn it off by hand:
> `adb -s emulator-5556 shell settings put secure stylus_handwriting_enabled 0`.
>
> **The flickering *Invite to Event* sheet was an app bug (TA-28, 2026-12-08).** The sheet jumping
> up and down under the handwriting toolbar wasn't just the toolbar redrawing. While handwriting is
> on, Gboard's `keyboardDidShow` reports `height: -24`. The sheet's
> `KeyboardAvoidingView behavior="height"` (Android), inside a `Modal` whose first layout (923 dp) isn't
> its final one (997 dp), then switched between 899 and 997 dp every ~16 ms. That was logged in the
> app, and `screenrecord` encoded 60 frames/s for 40 s against ~2/s (cursor blink) with handwriting
> off. So real stylus users with Gboard saw it too. Fixed with `components/KeyboardAvoidingSheet`
> (`behavior="padding"`). After the fix, handwriting on or off, it stays at ~2 frames/s and the
> sheet still sits above the keyboard. Login and Register (full-screen `"height"`) don't loop.
> **How to measure a flicker:** `adb shell screenrecord`, then
> `ffprobe -select_streams v -show_entries packet=pts_time` and count packets per second.
> Suites at `fix/TA-28-invite-sheet-flicker`: Android 10/11 in the full run (handwriting off). The one
> failure was `pools/other-currency`: the expense title was saved with every character doubled
> ("VViissaa  ffeeee…"), Maestro's `inputText` on Android, in Create Expense. It passed when rerun
> alone. **iOS: 11/11** (iPhone 17 Pro, 31 min, simulator keychain reset first). Verified at
> `fix/TA-28-invite-sheet-flicker@a8b776e`.
>
> **Profile environment badge (fixed in TA-27):** it used to say "(Production)" whenever the
> staging toggle was off, so the Maestro test app (local API `10.0.2.2:3001` + Firebase emulators)
> claimed to be production. It now follows the API the app really uses (`utils/backendLabel.ts`):
> "(Local)" / "(Local · emulators)", "(Staging)", and nothing in production.
> `flows/auth/auth-and-profile.yaml` asserts `profile-env-label` reads `(Local…)` and that
> "(Production)" is not shown.
> Verified at `fix/TA-27-profile-env-label@10edb29`: the flow passes on Android (`emulator-5556`).
>
> **PIN keystrokes lost after an iOS system sheet (TA-38, 2026-12-10).** Regression run
> `20261209-234255` (iOS, `release/1.2.4@c1070fb`) failed `auth/auth-and-profile.yaml` at its last
> step, TA-36's Forgot PIN → sign in → `subflows/set-pin.yaml`. The test tapped "Save password? →
> Not Now", and 74 ms later typed `1234` into `setup-pin-input` while the sheet was still closing.
> Every keystroke was lost. The confirm field then got its `1234`, so Continue stayed disabled and
> the dashboard wait timed out. Rerunning the flow alone passed, so it was timing, not an app bug.
> **Fix:** every PIN entry now goes through **`subflows/enter-pin.yaml`** (env `FIELD`, `PIN`). It
> waits for animations to end, taps, types, and checks that the field holds four characters: regex
> `[•0-9]{4}`. A secure field reports its text as `••••` in the hierarchy on iOS **and Android**, so
> nothing platform-specific is needed. If the PIN didn't arrive it clears the field (`eraseText`),
> taps and types once more, then asserts. `set-pin` also waits for Continue to be `enabled` before
> tapping it. It's used by `set-pin`, the unlock steps in `after-sign-in`/`sign-out`, and the PIN
> entries in `auth-and-profile` and `change-pin`. **Write new PIN steps with `enter-pin`, not a bare
> `tapOn` + `inputText`.** The retry path was checked with a scratch flow that typed `12` and
> then nothing. Both retried and passed on iOS and Android. In normal runs it never fires.
> (`screenshots/subflows/sign-in-demo.yaml` still types its PIN without the check. It's not in the
> regression run.)
> Verified at `test/TA-38-harden-set-pin-maestro@634306a` (PR #60): mobile unit 235 passed; iOS (iPhone 17 Pro) full suite 12/12 (47 min) and the auth flows 2/2 in two more runs; Android (`emulator-5556`) auth flows 2/2.
>
> **Gotchas seen while rebuilding the iOS test app in a worktree:** `ios/` is generated, so run
> `CI=1 npx expo prebuild --platform ios` first. `pod install` needs a UTF-8 locale
> (`LANG=en_US.UTF-8`), or CocoaPods crashes with `Encoding::CompatibilityError`. After the build,
> `expo run:ios` leaves an *"Open in Traxettle app?"* system dialog on the simulator that hides
> the app from Maestro's preflight, so dismiss it before running the flows.

### Also new

- **Regression suite + runner**, with CI on every PR — `docs/runbook/REGRESSION_SUITE.md`
  and a coverage audit at `docs/runbook/REGRESSION_COVERAGE_AUDIT_2026-11-24.md`.
- **Copying a group from an earlier event (TA-110):** shared `group-copy.test.ts`, Playwright `group-copy`, Maestro `groups/copy-group`.
- **Adding a pool to an event (TA-107):** Playwright `pool-add-to-event`, Maestro `pools/add-to-event`.
- **Playwright specs added:** `pool-phase2`, `pool-phase3`, `pool-ui`, `expense-splits`,
  `groups-settlement`, `settlement-ui`, `event-edit-delete`, `email-link`, with
  `helpers/pool.ts` and `helpers/ui.ts`. The suite now clicks through the money flows and
  **no test is silently skipped**.
- **CI runs on `ubuntu-24.04`** — Playwright 1.58 does not support Ubuntu 26.04.
- **Playwright can run against the Firebase emulators on demand** (TA-18) as well as the
  in-memory store, which is what CI uses. Local runs default to the in-memory store so they
  match CI; see `traxettle-app/docs/runbook/` for when to choose the emulators.
- Playwright **waits for the settlement plan** before reading it (TA-17) — a past source of
  flakes — and there is coverage for **any-currency events** (TA-16).
- Maestro **accepts the iOS camera prompt** when its own grant doesn't take, and matches the
  Required-fields legend by its iOS accessibility label (TA-15).
- The CI workflow lives at **`.github/workflows/ci.yml`** at the repo root (it moved out of
  `traxettle-rush/`).
- Phase-by-phase hand-test plans: `docs/runbook/MONEY_POOLING_PHASE{1,2,3}_E2E.md`, and
  `EXPO_58_HAND_TEST.md` for the SDK upgrade.

---

## 9. The pooling smoke test

```bash
# with an API running on :3001 with APP_ENV=local
node scripts/local-dev/pool-smoke.mjs
API=http://localhost:3201 node scripts/local-dev/pool-smoke.mjs   # against the Playwright API
```

Uses `Bearer mock-*` tokens and unique per-run user ids (`mock-smoke-alice-<base36>`), and
exercises:

- a plain split event is still created with **no `fundingModel`** (the regression guard)
- kitty creation, contributions, receipt upload
- a pool draw
- the graduated-overdraft **refusal** and the **"already paid"** override
- access control
- the settle-up plan

Exits non-zero on any failed check; prints `ALL LIVE CHECKS PASSED` when clean. This is the
fastest possible confirmation that a pooling environment is wired correctly.

---

## 10. CI

`.github/workflows/ci.yml` (repo root). It runs on **every pull request, whatever the target
branch**, and on pushes to `main` and `stage`, using Node 24. Two jobs, both blocking
(re-verified at `stage@14fdcc3`, 2026-12-07):

| Job | Runs |
|---|---|
| **Type checks and unit tests** | `rush install`; build shared + ui; `tsc` for api, web and mobile; each package's own `npm test -- --ci` for shared, ui, api, web **and mobile** (mobile is blocking; no `continue-on-error`) |
| **Browser tests (Playwright)** | on `ubuntu-24.04`: the full `e2e/` suite on Chromium. The API runs on `:3201` with the **in-memory store and mock sign-in**; the web app runs on `:3200`. On failure the report is uploaded as an artifact |

**Not in CI:** Maestro (needs a simulator, so run it locally with `rush test:regression:mobile`
after `maestro/scripts/build-test-app.sh ios`), mobile artefact builds, deploys. Because CI
uses the in-memory store, anything that only shows up against real Firestore or in a deployed
service (startup config, `APP_ENV`, credentials) needs a staging check after deploy.

---

## 11. Coverage reference

Figures recorded in the repo's functional doc (verify before quoting them):

| Suite | Figure |
|---|---|
| API | 392 tests / 15 suites, ~92.9% statements, ~83.6% branches |
| Shared | 100% coverage target |
| Playwright | 31 tests |
| Regression | 48 tests |
| Settlement service | 38+ tests |
| FX rate service | 14 tests |
| Event guards | 10 tests |
| Web / mobile unit | 🚧 expanding |

The pooling commit added roughly **2,500 lines of new tests** across the shared library, API,
web and mobile.

---

## 12. Writing a new test

| You are testing | Do this |
|---|---|
| A pure calculation | `libraries/shared/src/__tests__/` — no mocks needed |
| An API route | `apps/api/src/__tests__/routes/` with Supertest + `memoryFirestore` |
| Pool behaviour on the API | add `poolHarness` fixtures; assert both the happy path **and** the refusal with its `code`/`data` |
| A web pool component | `apps/web/src/__tests__/pool/` — coverage thresholds will enforce it |
| A mobile screen | `apps/mobile/src/__tests__/` |
| A browser journey | `e2e/tests/` — reuse `helpers/auth.ts` |
| A device journey | `apps/mobile/maestro/flows/` |

Non-negotiables for pool changes:

1. If you touch `pool-math.ts`, add a case to `pool-math.test.ts` — including an invariant
   assertion if you changed a balance or share calculation.
2. If you add a refusal, assert the `code` **and** the structured `data` fields a client
   needs to render the message.
3. If you add a shared export, expect `index.test.ts`'s snapshot to change, and review that
   diff deliberately.
4. Always include the regression direction: *"a split-expenses event is unaffected."*

---

**Sources:** `apps/api/src/__tests__/**` · `libraries/shared/src/__tests__/**` ·
`apps/web/src/__tests__/**` · `apps/mobile/src/__tests__/**` ·
`e2e/{package.json,playwright.config.ts,tests,helpers}` ·
`apps/mobile/maestro/{README.md,flows,scripts}` ·
`scripts/local-dev/pool-smoke.mjs` · `.github/workflows/ci.yml` ·
`common/config/rush/command-line.json` · `traxettle-app/docs/app/Functional.md` §11
