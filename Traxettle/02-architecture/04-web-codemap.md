# Web App — Code Map

`apps/web` · `@traxettle/web` · Next.js **16.1.6** (App Router, `--webpack`), React
**19.2.3**, styled-components **6.3**, Firebase JS SDK 10 (auth only), socket.io-client 4.

```bash
cd apps/web
npm run dev        # next dev --webpack  → http://localhost:3000
npm run build      # next build --webpack
npm run typecheck  # tsc --noEmit
npm test           # jest (jsdom) — coverage thresholds include the pool components
```

---

## 1. Routes → files

| Route | File | What it does |
|---|---|---|
| `/` | `src/app/page.tsx` | Landing / redirect to dashboard or login |
| `/auth/login` | `src/app/auth/login/page.tsx` | Email+password, Google, email-link; password visibility toggle |
| `/auth/register` | `src/app/auth/register/page.tsx` | Sign-up |
| `/auth/forgot-password` | `src/app/auth/forgot-password/page.tsx` | Reset request |
| `/dashboard` | `src/app/dashboard/page.tsx` | Event tiles with status badges, FX badge and **pool tile status**; the person's households as cards above them, and **New Household** when creating is enabled (TA-50); multi-event socket room subscription for live updates |
| `/events/create` | `src/app/events/create/page.tsx` | Event form incl. the **funding step** |
| `/events/[eventId]` | `src/app/events/[eventId]/page.tsx` | **The big one — ~2,400 lines.** Tabbed event detail |
| `/events/[eventId]/expenses/create` | `.../expenses/create/page.tsx` | Expense form incl. **Paid with** + receipts |
| `/events/[eventId]/expenses/[expenseId]/edit` | `.../edit/page.tsx` | Same form, pre-populated |
| `/households/create` | `src/app/households/create/page.tsx` | New household: name, currency, starting balance (saved as an `opening` entry). Says it isn't available when `GET /api/config` has `features.household` off (TA-50) |
| `/households/[householdId]` | `src/app/households/[householdId]/page.tsx` | One household: Overview, Schedules, Insights and Settings tabs. See §2a. `/events/:id` of a household redirects here (on `NOT_FOR_HOUSEHOLD`) |
| `/invitations` | `src/app/invitations/page.tsx` | Pending invitations, accept/decline. A household opens at `/households/:id`, by the invitation's `eventType` |
| `/invitations/accept` | `src/app/invitations/accept/page.tsx` | Tokenised invite landing page |
| `/closed-events` | `src/app/closed-events/page.tsx` | History (latest 5) + email last 3 months. No export |
| `/unsettled-payments` | `src/app/unsettled-payments/page.tsx` | Cross-event outstanding legs + export |
| `/profile` | `src/app/profile/page.tsx` | Profile, payment methods, theme, local tier switch (flag-gated) |
| `/pro` | `src/app/pro/page.tsx` | Pro explainer; purchase happens on mobile |
| `/help` | `src/app/help/page.tsx` | Help content. The household card shows only when creating is enabled (TA-54) |
| `/open/event/[eventId]` | `src/app/open/event/[eventId]/page.tsx` | Deep-link entry that routes into the event |
| — | `src/app/layout.tsx` | Root layout, providers, `StyledComponentsRegistry` |

### The event detail page

`src/app/events/[eventId]/page.tsx` is the densest file in the web app (~2,400 lines, ~41
`useState` calls). It owns:

- the tab set, which is **conditional on the funding model**:

  | Tab | `data-testid` | Shown when |
  |---|---|---|
  | *\<pool noun\>* (Kitty/Fund/Treasury/Budget/Collection) | `tab-pool` | pooled or hybrid, with a `poolConfig` |
  | Expenses *(n)* | `tab-expenses` | always |
  | Spenders *(n)* | `tab-spenders` | **sponsor** pool only |
  | Participants *(n)* | `tab-participants` | non-sponsor |
  | Groups *(n)* | `tab-groups` | non-sponsor |
  | Invitations *(n)* | `tab-invitations` | non-sponsor |

- the summary grid (`pool-summary-grid`), settlement section, in-page modals (edit event,
  invite, create group, confirmations), and the socket subscription for the event room.

> This is why the design chose a **creation-time** funding choice rather than a runtime
> toggle: a toggle would have doubled every branch in an already very large page.

---

## 2. Pool components — `src/components/pool/`

| File | Export | Purpose |
|---|---|---|
| `FundingStep.tsx` | `FundingStep` | The create-event funding choice: Split-expenses vs Pool-money cards, funder choice, preset cards, target / per-person amounts, Advanced (tolerance %, approval mode + threshold, allow-peer-expenses). Test ids: `funding-pool`, `pool-target-input`, `pool-per-person-input`, `pool-tolerance-input`, `pool-approval-select`, `pool-allow-peer`. The page (`app/events/create/page.tsx`) moves a locked "Several of us" to "Just me" when the **first** profile arrives (TA-62) |
| `AddPool.tsx` | `AddPool` | **Add a pool** on the event page, for admins of an active event without one (TA-107). Renders `FundingStep` with `addingToEvent`, which hides the split and sponsor choices. Reloads the event on `409`. Test ids: `add-pool-btn`, `add-pool-pro`, `add-pool-modal`, `add-pool-submit`, `add-pool-error`. Verified at `feat/TA-107-add-pool-to-event`, 2027-01-01 |
| `PoolTab.tsx` | `PoolTab` | **838 lines.** The whole pool surface: header with actions, meter, totals, funding banner, arrears, pending approvals, contributions table, spenders, ledger, cycle history, and every modal (amount, mark-paid, set-amounts, reconcile). Test ids: `pool-tab`, `pool-title`, `pool-add-money`, `pool-set-amounts`, `pool-close-cycle`, `pool-settle-up`, `pool-totals`, `pool-funding`, `pool-arrears`, `pool-pending-approvals`, `pool-contributions`, `pool-spenders`, `pool-ledger`, `pool-cycles`, `pool-amount-modal`, `pool-amount-input`, `pool-amount-submit`, `pool-mark-paid-modal`, `pool-amounts-modal`, `pool-reconcile-modal` |
| `PoolMeter.tsx` | `PoolMeter` | The three-zone balance meter. Renders `meterGeometry()` and `meterCaption()` from `@traxettle/shared`. Test ids `pool-meter` (with `data-zone`), `pool-meter-caption` |
| `LeavingPayments.tsx` | `LeavingPayments` | *From events you've left* on Unsettled Payments: `PoolPayments` with its own wording (TA-103). Test id `leaving-payments` |
| `PoolPayments.tsx` | `PoolPayments` | Pool side legs (reimbursement / cycle / leaver) with pay and confirm. Test ids `pool-payments`, `pool-leg-pay-submit` |
| `PoolTileStatus.tsx` | `PoolTileStatus`, `remainingPct` | The compact dashboard-tile pool indicator. Test id `pool-tile-status` |
| `PaidWithControl.tsx` | `PaidWithControl` | The **Paid with** selector on the expense form. Offers only the funding sources the event allows; shows live headroom and the receipt requirement |
| `SpenderPermissions.tsx` | `SpenderPermissions` | Sponsor budgets: tick *Can spend* per participant/group, set caps, save |
| `ReceiptField.tsx` | `ReceiptField`, `receiptUrl` | Receipt picker + uploader with required/disabled states and upload progress. Used by households too. `receiptUrl` adds the API's address, which is missing without cloud storage; household entries only take whole addresses |
| `fundingChoice.ts` | — | Thin re-export/adapter over the shared `FundingChoice` helpers |
| `poolFormat.ts` | — | Local formatting shims over `formatMinor` etc. |

Everything numeric in these components comes from `@traxettle/shared` — the web app does
not re-derive balances, headroom, captions or validation.

## 2a. Household components — `src/components/household/` (TA-50)

The page loads the household, one month of entries and its people through `hooks/useHousehold.ts` (only the latest
request may change the screen) and shares them, with `change()`, through `HouseholdContext`. **Every change goes
through `change(action, toast)`**: it runs the request, loads the household again and returns null, or the reason it
was refused. A `403`, `404` or `409` also loads it again, because someone else was first.
It also loads again when the page comes back into view: the day may have changed, and the shared socket doesn't rejoin
its rooms after losing the connection. Correcting a balance reads the balance again first, so the difference is right.
`POST /api/invitations` succeeds even if its email fails (`emailSent: false`), and the invite form says so.

| File | Purpose |
|---|---|
| `itemForm.ts` | The Add/Edit form without React: what applies, what it becomes and what is sent (`planItem`). A future or repeated date makes a schedule. Sends whole objects, because `PUT` replaces; leaves `attachments` out unless they changed; keeps a schedule's first `startDate`, so the 31st stays the 31st |
| `ItemModal.tsx` | That form, for entries and schedules. Remembers the last category in `localStorage` (`traxettle.household.category.{id}`) |
| `Overview.tsx`, `EntryModals.tsx` | Balances, budget bar (with **Free to spend** when part of the budget is set aside, from shared `computeBudgetFigures`, TA-78), bills due, money to confirm, entries; entry details, pay/receive, correct a balance |
| `Schedules.tsx`, `Insights.tsx` | Upcoming and finished schedules; bars by category and by need, and savings (hidden when the API leaves them out) |
| `Settings.tsx`, `Members.tsx` | Members and invitations, budget, income, own categories, account names, rename, archive, delete. The buffer is shown here and changed in the calculator |
| `Calculator.tsx`, `CostModal.tsx`, `hooks/useHouseholdCalculator.ts` | The budget calculator (TA-51). Opens from the Budget card and Settings, not from a tab (a fifth doesn't fit at 375 px). The figures and what a cost needs come from shared `household-costs.ts`. A cost with **Scheduled** ticked is saved with its date, and the API makes the schedule (TA-97). An admin's costs are saved with the household at once; a member's changes stay in memory (TA-95). Always works from the current month. Setting the budget here also saves `setAsideMinor` (TA-78) |
| `FrequencyField.tsx` | How often: the usual intervals, or Custom… as a number and a unit (TA-97). Used by the cost and the schedule form |
| `HouseholdCards.tsx` | The dashboard's cards; archived ones behind a button |
| `format.ts`, `parts.tsx`, `MonthSwitcher.tsx` | Labels, amounts and dates; shared pieces, including `Bar` and `Confirm` |

Verified at `feat/TA-78-household-free-to-spend`, 2026-12-24; the calculator at `feat/TA-97-scheduled-costs`, 2026-12-27.

## 3. Other components

| File | Purpose |
|---|---|
| `components/WebAppShell.tsx` | Navigation shell: dashboard, invitations, profile, theme. Up to 480 px (`COMPACT_HEADER`) spacing is tighter and the theme select, still a native one, shows only an icon; without that the signed-in header is 441 px wide and every page scrolls sideways at 375 px (TA-79). It now needs 339 px, so there is little room for another control |
| `components/GuidedTour.tsx` | Onboarding walkthrough |
| `components/PasswordInput.tsx` | Password field with a visibility toggle |
| `components/OtherCurrency.tsx` | **Expenses in another currency** — enter what you paid, see the converted amount via `GET /api/events/:id/fx-preview` |
| `components/CopyGroup.tsx` | **Copy from an earlier group** in the event page's Create Group dialog: `useGroupCopies` (fetches when the Groups tab opens) and `CopyGroupField` (TA-110) |
| `components/FxRatesAttribution.tsx` | ExchangeRate-API credit, shown wherever its rates appear |
| `app/auth/email-link/page.tsx` + `EmailLinkLanding.tsx` | The email-link (passwordless) sign-in landing page |
| `utils/email-link.ts` | Email-link helpers |
| `utils/proFeatures.ts` | `proBadges(groupPools)` / `poolingHelpLine()` — the Pro list shown on `/pro` and Help. **Group pools appear only once released**, so Pro never advertises what users can't open |
| `lib/StyledComponentsRegistry.tsx` | SSR style collection for styled-components |

### Hydration: the browser's first render must match the server's HTML (TA-80)

- **The React Compiler is off** (`reactCompiler: false` in `next.config.ts`). Next 16.1.6 runs it on browser code
  only (`getReactCompilerPlugins` in `next/dist/build/get-babel-loader-config.js` returns nothing for the server),
  before SWC's styled-components transform. That transform hashes the source it is given into each component's id,
  so the same component got different class names on each side, on every page, in production builds too (where React
  doesn't warn). Before turning it on again, for example after a Next upgrade, run `e2e/tests/hydration.spec.ts`.
  `babel-plugin-react-compiler` is still installed for that.
- **Saved browser state is read after the first render, in an effect**, never in `useState(() => localStorage…)` or
  behind `typeof window`. The theme works this way: see [`ThemeProvider`](06-shared-libraries.md).

Verified at `fix/TA-80-hydration-mismatch`, 2026-12-24.

## 4. Config, hooks, services, utils

| File | Purpose |
|---|---|
| `config/firebase-client.ts` | Firebase JS SDK init from `NEXT_PUBLIC_FIREBASE_*` — **auth only** |
| `config/dev-options.ts` | `getResolvedApiBaseUrl()` and local dev toggles |
| `hooks/useSocket.ts` | Live updates for one event or a list, on the shared `LiveUpdates`: signs in with a token, joins again after a drop, ends on sign-out (TA-77, [real-time §4](08-realtime.md#4-client-usage-pattern)) |
| `services/onboarding.ts` | Guided-tour state persistence |
| `utils/api.ts` | The HTTP client — see below |
| `utils/pool-api.ts` | `poolApi` — one method per pool endpoint, plus `uploadReceipt` / `uploadContributionProof`, `fileToBase64`, `RECEIPT_ACCEPT`, `MAX_RECEIPT_BYTES` (5 MB) |
| `utils/household-api.ts` | `householdApi` — one method per household request (people, invitations, rename and delete use the event routes), `householdErrorText` (refusal codes → copy), `isUnavailable`, `isOutOfDate` |
| `hooks/useHousehold.ts`, `hooks/useHouseholdCreation.ts` | Loading one household; whether creating is enabled |
| `utils/errorMessages.ts` | Error → user-facing copy mapping |
| `utils/passwordRules.ts` | Re-export of the shared password rule |
| `utils/closed-events-export.ts` | CSV / printable export for closed events. **Unused**: nothing imports it |
| `utils/unsettled-export.ts` | CSV / printable export for unsettled payments |
| `utils/mobile-subscribe.ts` | Routes web users to the mobile app for purchase |
| `types/styled.d.ts` | styled-components theme typing |

### The HTTP client (`utils/api.ts`)

- Resolves the base URL via `getResolvedApiBaseUrl()` (from `NEXT_PUBLIC_API_URL`, with dev
  overrides).
- **Renews the token only when it has to** (`getRequestToken`, TA-89). The token in `localStorage['traxettle.authToken']` is
  used as it is until five minutes before it expires. Then Firebase, which a reload doesn't start by itself, is started and
  asked for a new one; requests made together share that renewal. A `401 AUTH_INVALID` renews it and tries the request once
  more, for a computer whose clock is slow. `AUTH_SESSION_REVOKED` (a sign-in that was ended) isn't tried again.
- **Nobody signed in means no stored token.** Nothing is renewed without one, or when Firebase holds another person's sign-in,
  and the profile page shows "not signed in" whatever Firebase says.
- **`signOutOnThisDevice()`** is the one way to sign out, for the menu and Profile: it tells the API, then clears the browser and
  Firebase. It doesn't wait for the API, so it works offline.
- 25 s timeout via `AbortController`.
- Throws `WebApiError { message, status, code, data }` — **`data` carries the structured pool
  refusal details**, which is how `describePoolRefusal()` can render the exact shortfall.
- On 401 it dispatches a `traxettle:webAuthUnauthorized` window event, and the shell shows its lock screen. **Continue** there
  tries again, and signs the person out if the API still refuses.

Verified at `fix/TA-89-web-reload-signin`, 2027-01-02.

### Test-user shortcut (local only)

The Playwright suite and manual local testing sign in by writing to `localStorage`:

```js
localStorage.setItem('traxettle.authToken', 'mock-alice');
localStorage.setItem('traxettle.uid', 'mock-alice');
```

Then reload. Switching user = changing the value. This only works where the API accepts
`mock-` tokens (local/test).

## 5. Tests

`src/__tests__/`

| Path | Covers |
|---|---|
| `pool/pool-components.test.tsx` | 340 lines — rendering of the pool components |
| `pool/pool-interactions.test.tsx` | 358 lines — user interactions through the pool tab |
| `pool/pool-logic.test.ts` | Pool-adjacent web logic |
| `household/household-{logic,screen,dashboard}.test.ts(x)` | Households: the form's rules, the whole screen against a pretend API (`harness.tsx`), creating and the dashboard cards |
| `hooks/useSocket.test.ts` | Socket subscription and handler wiring |
| `app/`, `config/`, `utils/` (+ snapshots) | Page-level and utility coverage |

`jest.config.cjs` sets coverage thresholds that **include the pool and household components**, so adding
such UI without tests will fail `npm test`.

---

**Sources:** `apps/web/package.json` · `apps/web/src/**` ·
`apps/web/src/app/events/[eventId]/page.tsx` · `apps/web/src/components/pool/*` ·
`apps/web/src/utils/{api,pool-api}.ts` · `apps/web/jest.config.cjs`
