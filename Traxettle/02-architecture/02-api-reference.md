# API Reference

Base URLs: see [`../03-operations/00-environments.md`](../03-operations/00-environments.md).
Local: `http://localhost:3001`.

**Every response** is an `ApiResponse<T>`:

```ts
{ success: boolean; data?: T; error?: string; message?: string; code?: string; feature?: string }
```

**Auth:** `Authorization: Bearer <token>`. Accepted token forms, in the order the middleware
tries them: `mock-<uid>` (local/test only) → a Traxettle-issued JWT → a Firebase ID token →
an emulator ID token. See `07-auth-and-security.md`.

Legend: 🔓 public · 🔐 authenticated · 👥 participant · 🛡 event admin · 💰 custodian/admin ·
⭐ Pro-gated

---

## Infrastructure

| Method | Path | | Notes |
|---|---|---|---|
| GET | `/health` | 🔓 | `{ status: "OK", timestamp }` |
| GET | `/api/config` | 🔓 | Runtime config: `env`, `apiUrl` (derived from the request), `firebaseConfig`, `revenueCatConfig`, `features: { household }` (whether new households can be created, TA-46) |
| GET | `/auth/email-link` | 🔓 | HTML page that deep-links a Firebase email-link into the mobile app (`com.traxettle.app://auth/email-link?...`) |

---

## `/api/auth`

| Method | Path | | Body / notes |
|---|---|---|---|
| POST | `/register` | 🔓 | `{ email, password, displayName }` — bcrypt-hashed. Returns tokens + profile |
| POST | `/login` | 🔓 | `{ identifier, password?, provider? }` — `identifier` is email or phone. Once the account's email is confirmed only Firebase checks its password, so this returns `401` (TA-72); the apps try Firebase first |
| POST | `/forgot-password` | 🔓 | `{ email }` |
| POST | `/email-link/send` | 🔓 | `{ email }` — passwordless sign-in link |
| POST | `/email-link/complete` | 🔓 | `{ email, link?, oobCode? }` — completes via Identity Toolkit REST (needs `FIREBASE_WEB_API_KEY`) |
| POST | `/google` | 🔓 | `{ token }` — Google's ID token from the mobile apps, or a Firebase ID token from a Google sign-in (others get `401`). The web app doesn't call it. See **Linking** below |
| POST | `/refresh` | 🔓 | `{ refreshToken }` → new access token |
| POST | `/logout` | 🔐 | Ends the sign-in the token belongs to, at once and for every kind of account; the person's other devices stay signed in (TA-87) |
| POST | `/revoke-sessions` | 🔐 | Signs the person out on **every** device. Neither app has a button for it |
| POST | `/bootstrap-firebase` | 🔐 | `{ password? }` — creates/links the Firebase Auth user for an existing account. `401 AUTH_SESSION_REVOKED` for a session that was signed out (`refuseRevokedSession`; also on `DELETE /api/users/account`) |
| POST | `/send-otp` | 🔓 | ❌ returns "not available in phase 1" |
| POST | `/verify-otp` | 🔓 | ❌ returns "not available in phase 1" |
| POST | `/apple` | 🔓 | **Sign in with Apple** (iOS). Verifies Apple's identity token and upserts the user. See **Linking** below. Setup: `traxettle-app/docs/runbook/SIGN_IN_WITH_APPLE_SETUP.md` |
| POST | `/microsoft` | 🔓 | ❌ returns **410** |

**Ended sign-ins (TA-87).** A request with an ended sign-in's token gets `401 AUTH_SESSION_REVOKED`, renewed tokens included; the phone app then signs out, and the website shows its lock screen. Our own tokens are
checked against `users/{uid}/sessions`, Firebase ones against `endedSignIns` (`services/ended-sign-ins.ts`), by the sign-in's `auth_time`. That is two small reads per request with a Firebase
token. If they fail the answer is `503`, so nobody is signed out over it. The website signs out by itself after 30 minutes without activity, which is why signing out covers one device
(the user's decision, 2027-01-02). Verified at `fix/TA-87-end-access-at-once`, 2027-01-02.

**Linking (TA-72).** `/google` and `/apple` open, in this order: the account this identity was linked to (`signInIdentities`), its own (`google-<sub>`, `apple-<sub>`),
one linked by `appleSub`, one with the same email, or a new one (`services/account-linking.service.ts`). For an account with the same email:

- **Email confirmed in Firebase:** linked, and nothing else changes.
- **Not confirmed:** linked, but first its password, other sign-ins and sessions are removed, and Firebase records the email as confirmed. If there was a password, the person is emailed how to
  set a new one. It happens once.
- **Not confirmed, and created by the other provider:** `409` asking them to sign in once with that provider or an email link. This is only for accounts not used since TA-69 was deployed.
- **Firebase has another email for it:** not linked; they get their own account.

Released apps (1.0.40 to 1.2.6) need no update: they show the `409` text as it is. Verified at branch `fix/TA-72-link-confirmed-emails-only`, 2026-12-23.

Token lifetimes: access **1 h**, refresh **7 d**. Sessions are tracked at
`users/{uid}/sessions/{sessionId}`; a revoked session makes `requireAuth` return
`401 AUTH_SESSION_REVOKED`.

---

## `/api/users`

| Method | Path | | Body / notes |
|---|---|---|---|
| GET | `/profile` | 🔐 | Full `UserProfile` incl. `tier`, `entitlementStatus`, derived `capabilities`, `paymentMethods` |
| PUT | `/profile` | 🔐 | `Partial<UserProfile>` — display name, phone, photo, preferences. An `email` other than the current one gets `400` (TA-72) |
| GET | `/payment-methods` | 🔐 | `UserPaymentMethod[]` |
| POST | `/payment-methods` | 🔐 | `{ label, currency, type, details, isActive? }` — `type`: `upi\|bank\|paypal\|wise\|swift\|other` |
| PUT | `/payment-methods/:methodId` | 🔐 | Partial update of the same fields |
| DELETE | `/payment-methods/:methodId` | 🔐 | |
| GET | `/account/outstanding` | 🔐 | Unsettled amounts the user still owes or is owed — shown as a **warning before account deletion** |
| DELETE | `/account` | 🔐 | Account deletion. Reworked: it **really deletes** the account and **keeps shared events intact for everyone else**, uploaded files included. Files of an event nobody else has joined are deleted (TA-64). See `services/account-deletion.service.ts` Every sign-in the account had ends at once, and it is no longer a member of anything (TA-87) |
| GET | `/debug/entitlement` | 🔐 | Diagnostic entitlement dump |

---

## `/api/events`

| Method | Path | | Body / notes |
|---|---|---|---|
| GET | `/` | 🔐 | Events the user created or participates in. Closed events excluded from the dashboard view. **Households are left out** (use `GET /api/households`) |
| POST | `/` | 🔐 ⭐ | `CreateEventDto` — see below. ⚠️ Also enforces the **free-tier quota**: a non-Pro user with ≥3 `active`-or-`closed` events gets `403`. Uses `hasActivePro()`, so a **lapsed** Pro counts as free; `mock-` users are exempt. Households don't count, and can't be created here |
| GET | `/:eventId` | 👥 | |
| PUT | `/:eventId` | 🛡 ⭐ | `UpdateEventDto` incl. `status` transitions. For a household, changing the type, currency, FX, status or funding gives `409 NOT_FOR_HOUSEHOLD`, and an archived one `409 HOUSEHOLD_READ_ONLY`; nothing can be turned into a household (`400`) |
| DELETE | `/:eventId` | 🛡 | Blocked for `payment`/`settled`/`closed`. Deletes the invitations and participants, and marks pending settlements `terminated`. Expenses, settlements and groups stay, but its uploaded receipts and proofs are deleted (TA-64). They go first, so a `500` from Storage leaves the event in place to delete again. **A household** can also be deleted when archived, and leaves nothing behind (TA-49) |
| GET | `/:eventId/participants` | 👥 | `EventParticipant[]` with display names resolved |
| POST | `/:eventId/participants` | 🛡 | `{ userId, role? }`. `404` if the event has just been deleted. In a household, someone already in it keeps their role and join date (or becomes admin) |
| DELETE | `/:eventId/participants/:userId` | 🛡 or self | Creator cannot be removed. In a pool, triggers `onMembershipChanged`. When an admin removes someone, their pending invitations to the event are deleted first (`withdrawPendingInvitations`), matched by user id, profile or Firebase email, or the email of an invitation they accepted. Someone who leaves by themself keeps theirs ([TA-68](https://vkarkhanis.atlassian.net/browse/TA-68), verified at `fix/TA-68-withdraw-invitations-on-removal`, 2026-12-23). Households too, before their own transaction ([TA-75](https://vkarkhanis.atlassian.net/browse/TA-75), verified at a3bf9e4) |
| PUT | `/:eventId/participants/:userId/role` | 🛡 | `{ role: 'admin'\|'member' }` |
| POST | `/:eventId/backfill-participants` | 🛡 | Repair utility for legacy events |
| GET | `/:eventId/fx-preview` | 👥 ⭐ | **Expenses in another currency**: what an amount entered in another currency comes to in the event currency, before saving. Needs the **organiser's** multi-currency Pro — everyone in their events can then use it. `services/expense-fx.service.ts` |
| POST | `/history-email` | 🔐 | Emails event history to the caller |

### `CreateEventDto`

```ts
{
  name: string;
  description?: string;
  type: 'trip' | 'event';
  startDate: Date; endDate?: Date;
  currency: string;
  settlementCurrency?: string;             // ⭐ Pro if different from currency
  fxRateMode?: 'predefined' | 'eod';       // ⭐
  predefinedFxRates?: Record<string, number>;  // ⭐  key "USD_INR"
  fundingModel?: 'peer_to_peer' | 'pool' | 'hybrid';   // OMIT for split-expenses
  pool?: CreatePoolConfigDto;
}

interface CreatePoolConfigDto {
  preset: 'trip_kitty'|'household'|'club_treasury'|'sponsor_budget'|'target_collection';
  custodianUserId?: string;                // defaults to the creator
  targetAmountMinor?: number | null;
  defaultContributionMinor?: number | null;
  allowPeerExpenses?: boolean;             // true ⇒ fundingModel becomes 'hybrid'
  overrides?: Partial<PoolConfig>;         // minus custodianUserId and preset
}
```

A free user supplying any FX field gets
`403 { code: "FEATURE_REQUIRES_PRO", feature: "multi_currency_settlement" }`.

When `pool` is present the API builds the full `PoolConfig` from the preset and opens
cycle 1 with contributions for the roster.

---

## `/api/expenses`

| Method | Path | | Body / notes |
|---|---|---|---|
| GET | `/event/:eventId` | 👥 | All expenses. **Other users' private expenses are stripped server-side** |
| GET | `/:expenseId` | 👥 | |
| POST | `/` | 👥 | `CreateExpenseDto` — see below |
| PUT | `/:expenseId` | creator or 🛡 | For people in the event; anyone else gets `403`. Once its payer has left, an admin can still correct it (TA-120, verified at `fix/TA-120-expense-membership`, 2027-01-02). `UpdateExpenseDto`. `fundingSource` **cannot** be changed. A receipt left out of `attachments` is deleted if the caller uploaded it and no other expense links to it; otherwise only the link comes off (TA-67). `500` from Storage changes nothing else |
| DELETE | `/:expenseId` | creator or 🛡 | For people in the event, as for `PUT`. For a pool draw, also removes any linked reimbursement leg. Deletes the leg's proofs, and those of its receipts that the caller uploaded and no other expense links to (TA-67). `500` from Storage leaves the expense to delete again |
| GET | `/event/:eventId/balances` | 👥 | `Record<entityKey, number>`. Shared expenses only: private and pool expenses are left out, the caller's own private ones too (TA-115, 1.4.0). Neither app calls it |
| POST | `/calculate-splits` | 🔐 | Split calculator helper; no persistence |

### `CreateExpenseDto`

```ts
{
  eventId: string;
  title: string;
  description?: string;
  amount: number;                 // major units, must be > 0
  currency: string;
  splitType: 'equal'|'ratio'|'custom';     // NOT required for pool draws
  splits: ExpenseSplit[];                  // must sum exactly to amount; NOT required for pool draws
  selectedEntities?: SplitEntity[];
  attachments?: string[];                  // receipt URLs from POST /api/uploads
  isPrivate?: boolean;
  paidOnBehalfOf?: OnBehalfOfEntry[];
  fundingSource?: 'self' | 'pool' | 'pool_reimbursement';   // omit ⇒ 'self'
  alreadIncurred?: boolean;                // (spelled `alreadyIncurred`) money already spent
}
```

**Funding-source rules** — `allowedFundingSources(model)`:

| Event funding model | Allowed `fundingSource` |
|---|---|
| `peer_to_peer` (absent) | `self` |
| `pool` | `pool`, `pool_reimbursement` |
| `hybrid` | `pool`, `pool_reimbursement`, `self` |

Violations return `400 { code: "FUNDING_SOURCE_NOT_ALLOWED" }`.

For a pool draw the API additionally checks: spender authorisation, currency match with the
pool, receipt requirement, spender cap, and the overdraft pre-flight. See
[Pool refusals](#pool-refusals).

---

## `/api/groups`

| Method | Path | | Body / notes |
|---|---|---|---|
| GET | `/my` | 🔐 | Every group the user is a member of, in any event, deleted ones included. Create Group offers copies from it (TA-110) |
| GET | `/event/:eventId` | 👥 | |
| GET | `/:groupId` | 👥 | Access to any one of the group's events (`eventId`, `eventIds`) is enough (TA-63) |
| POST | `/` | 🛡 | `CreateGroupDto { eventId, name, description?, memberIds, payerUserId, representative? }` |
| PUT | `/:groupId` | creator or representative | `UpdateGroupDto { name?, description?, memberIds?, payerUserId?, representative? }` |
| DELETE | `/:groupId` | creator or representative | |
| POST | `/:groupId/members` | creator | `{ userId }` |
| DELETE | `/:groupId/members/:userId` | creator or self | Leaving a group does **not** settle the group |
| PUT | `/:groupId/transfer-representative` | representative | `{ newRepresentative }` |

`POST /suggest` and `POST /:groupId/add-to-event` were removed in TA-110: no released app ever called them.

---

## `/api/invitations`

| Method | Path | | Body / notes |
|---|---|---|---|
| GET | `/my` | 🔐 | Pending invitations for the caller, with `inviterName`, `eventName`, `eventType` (`household` ⇒ open the household screen, TA-50) and `eventStatus` |
| GET | `/event/:eventId` | 🛡 | All invitations for an event. Only admins get `inviteeEmail` and `inviteePhone` (TA-69) |
| GET | `/:invitationId` | 🔐 | The person invited, or anyone in the event; others get `403`. Members who aren't admins don't get the invited email or phone |
| GET | `/token/:token` | 🔓 | **Public** — so an invite link works before sign-in. Adds `eventName`, `eventType` and `inviterName` |
| POST | `/` | 🛡 | `CreateInvitationDto { eventId, inviteeEmail?, inviteePhone?, inviteeUserId?, groupId?, role?, message? }` |
| POST | `/:invitationId/accept` | 🔐 | `{ token? }`. For the person invited (their user id, or a **confirmed** email) or whoever sends the link's `token`; others get `403`. If the email is theirs but not confirmed: `403` with code `EMAIL_NOT_CONFIRMED`, and they're emailed a link to confirm it (at most one every 2 minutes per invitation), after which the same request works (TA-69). Accepting again returns `200` and changes nothing while they're in the event, `400` once they aren't. Adds the participant; auto-joins `groupId` if set; expired invitations are marked `expired` and refused. `404` if the event has gone; `409 HOUSEHOLD_READ_ONLY` for an archived household (the invitation stays pending) |
| POST | `/:invitationId/decline` | 🔐 | `{ token? }`, for the same people as accepting |
| DELETE | `/:invitationId` | inviter | Revoke. Removing someone from the event also revokes theirs (TA-68) |
| POST | `/history-email` | 🔐 | Emails invitation history |

An invitation's `token` is returned only to the admin who creates it and by `GET /token/:token`; lists, answers and socket messages leave it out.

**Confirmed emails (TA-69).** `emailOwnership` (`services/email-ownership.service.ts`) uses the Firebase token's `email_verified`, or else the Firebase
user record, never the `users` document. Firebase marks an email verified after Google sign-in on the web, an email-link sign-in, a password reset or our
confirmation link. The API marks it for Google and Apple sign-ins in the app. Accounts with only a password start unconfirmed.
The confirmation link opens Firebase's own page. Verified at branch `fix/TA-69-verified-invitee-email`, 2026-12-23.

Invitations expire **7 days** after creation. An email goes out via nodemailer; when
`SMTP_HOST` is unset the service runs in mock mode and logs the message to the console,
recording `emailSent` / `emailError` on the invitation.

**Email footer and sender (TA-104, release 1.4.0; verified at `fix/TA-104-email-footer-text`, 2026-12-31).** Invitation and
event/household update emails end with an **Open Traxettle** link to `APP_URL`. Don't show `traxettle.app` as an address: it has no
DNS records. The sender is `SMTP_FROM`, then `SMTP_USER`, then `noreply@traxettle.app`. The deploy scripts set the first two whenever
Gmail sending is on, so the last is only a backup.

**Typed values in emails (TA-90, release 1.4.0; verified at `fix/TA-90-escape-email-values`, 2027-01-01).** Every value in the HTML part
of an email goes through `escapeHtml` (`utils/escape-html.ts`), links included: invitations, notifications, settlements, sign-in and both
history emails. Names with `&`, `<` or an apostrophe read as typed. Subjects and the plain-text part take the values as they are. Some
mail apps turn a typed web address into a link themselves.

---

## `/api/settlements`

### Reading

| Method | Path | | Notes |
|---|---|---|---|
| GET | `/event/:eventId/balances` | 👥 | Entity-level `Balance[]` — positive = owed |
| GET | `/event/:eventId` | 👥 | All legs for the event |
| GET | `/event/:eventId/pending-total` | 👥 | Sum still outstanding |
| GET | `/unsettled-payments/summary` | 🔐 | `pendingCount` and `eventCount` (owed to the caller), `leavingCount` (from events they've left, waiting on them and not in `pendingCount`) |
| GET | `/leaving-payments` | 🔐 | The caller's own open pool payments from events they can't open any more (TA-103) |
| GET | `/unsettled-payments` | 🔐 | Cross-event detail rows |
| GET | `/providers` | 🔐 | Gateway availability (`manual` only unless the pilot flag is on) |
| GET | `/storage-proxy/:objectPath` | 🔓 | **Local emulators only; `404` everywhere else** (deployed links are signed URLs). Opens an uploaded receipt or proof through the API, so phones and browsers reach it at the same address. Reads the emulator's Cloud Storage API (`/storage/v1/`), which skips `storage.rules`; its client API (`/v0/`) applies them and answers `403` ([TA-66](https://vkarkhanis.atlassian.net/browse/TA-66), verified at `fix/TA-66-emulator-file-links`, 2026-12-23) |

### Plan lifecycle

| Method | Path | | Notes |
|---|---|---|---|
| POST | `/event/:eventId/generate` | 🛡 | Computes balances (**reconciling the pool first** if pooled/hybrid), runs the greedy planner, moves the event to `review`, seeds `settlementApprovals`. All-zero balances ⇒ straight to `settled`. Emits `settlement:generated` |
| POST | `/event/:eventId/approve-settlement` | entity | Records one entity's approval. Last approval ⇒ event moves to `payment` |
| POST | `/event/:eventId/regenerate` | 🛡 | Recomputes after a stale change. This and `generate` delete the old plan's proofs first (TA-67); if Storage fails (`400` here, `500` from `generate`) the old plan is still there |

### Per-leg actions

| Method | Path | | Body / notes |
|---|---|---|---|
| POST | `/:settlementId/pay` | payer | `{ referenceId?, proofUrl?, useRealGateway?, paymentMode?, note? }` → `initiated`. `useRealGateway` is honoured only under the non-prod opt-in guardrails |
| POST | `/:settlementId/approve` | payee | Confirms receipt → `completed`. When all legs complete, the event auto-settles |
| POST | `/:settlementId/mark-paid-by-payee` | payee | `{ note? }` — payee records that money arrived |
| POST | `/:settlementId/reject` | payee | `{ reason? }` → back to `pending` with `rejectionReason` |
| POST | `/:settlementId/retry` | payer | `{ useRealGateway? }` — increments `retryCount` |
| POST | `/:settlementId/close-deleted-user` | 🛡 | Lets an event admin close a leg whose counterparty **deleted their account**, so the event can still reach `settled` |
| POST | `/:settlementId/upload-proof` | payer | `{ base64, contentType?, filename? }` → stored under `settlements/{id}/proofs`. `404`, and no file kept, if the settlement was removed meanwhile (TA-67) |
| POST | `/:settlementId/create-razorpay-order` | payer | 🚧 pilot. `{ prefillName?, prefillEmail?, prefillContact? }` |
| POST | `/:settlementId/verify-razorpay` | payer | 🚧 pilot. `{ razorpay_order_id, razorpay_payment_id, razorpay_signature }` |

Every transition appends a `SettlementAuditEntry` and emits `settlement:updated`.

---

## `/api/pools`

All pool writes are **zod-validated** (`apps/api/src/validation/pool.schemas.ts`) with
`.strict()` schemas — unknown keys are rejected. All amounts are **integer minor units**.
Every mutation emits `pool:updated` with a `reason`.

### Reading — any participant

| Method | Path | Returns |
|---|---|---|
| GET | `/event/:eventId/summary?cycleId=` | `PoolCycleSummary` — cycle, totals, overdraft state, funding state, arrears |
| GET | `/event/:eventId/ledger?cycleId=` | `PoolLedger` — summary + contributions + entries + spenders + cycles |
| GET | `/event/:eventId/cycles` | `PoolCycle[]` |

### Configuration

| Method | Path | | Body |
|---|---|---|---|
| PUT | `/event/:eventId/config` | 💰 | `poolConfigPatchSchema` — any of: `custodianUserId`, `recurrence`, `targetAmountMinor`, `defaultContributionMinor`, `authorizedSpenders[]` (≤200), `authorizedSpenderGroups[]` (≤100), `spenderCapsMinor`, `surplusPolicy`, `deficitPolicy`, `overdraftPolicy`, `overdraftTolerancePercent` (0–100), `overdraftBaseline`, `overdraftClearancePercent`, `requireFullFundingBeforeSpend`, `receiptRequiredAboveMinor`, `claimReceiptRequired`, `expenseApproval`, `approvalThresholdMinor`, `membershipChangeClosesCycle`. **`funderMode` and `cycleMode` are not patchable.** A new custodian must be a participant |
| POST | `/event/:eventId/convert` | 🛡 | `poolCreateSchema` — adds a pool to a split-expenses event; the event becomes `hybrid`. One-way. Saved all or nothing. `409` if it already has a pool or isn't active, `400` for a sponsor budget, `403 FEATURE_REQUIRES_PRO` without Pro. Emits `event:updated` |

### Contributions

| Method | Path | | Body |
|---|---|---|---|
| PUT | `/event/:eventId/contributions` | 💰 | `{ contributions: [{ entityId, entityType, expectedMinor, dueDate? }] }` — 1–200 entries. This is how tiered dues are set |
| POST | `/event/:eventId/top-ups` | 👥 | `{ amountMinor, note?, entityId?, entityType? }` — kind `top_up`. The custodian's own top-up self-confirms |
| POST | `/event/:eventId/advances` | 💰 | **Phase 2:** record cash handed to a spender as an *advance*, so you can see who is holding pool money. Advances, returns and early repayments net into the final settlement (`services/pool-netting.ts`) |
| POST | `/contributions/:id/mark-paid` | contributor | `{ amountMinor?, reference?, note?, proofUrl? }` → `initiated`. **The custodian's own contribution confirms immediately** |
| POST | `/contributions/:id/confirm` | 💰 | `{ receivedMinor? }` → `confirmed`, or `partial` if less than expected |
| POST | `/contributions/:id/reject` | 💰 | `{ reason? }` → back to `pending` |
| POST | `/contributions/:id/waive` | 💰 | `{ reason? }` → `waived` (carries no fair-share weight) |

### Draw approvals

Pool expenses are **created through `POST /api/expenses`** with a `fundingSource`. These
endpoints only decide them.

| Method | Path | | Notes |
|---|---|---|---|
| POST | `/expenses/:expenseId/approve` | 💰 | Deducts. For a `pool_reimbursement`, creates the settlement leg paying the claimant back (or marks `selfReimbursed` if the custodian filed it). ⚠️ **Refuses `403 POOL_SELF_APPROVAL` if the approver is the payer, unless they are the custodian.** `409` if the draw is not `pending`. Emits `expense:updated`, `settlement:updated` |
| POST | `/expenses/:expenseId/reject` | 💰 | `{ reason? }` — never deducts |

### Close & settle up

| Method | Path | | Body / notes |
|---|---|---|---|
| POST | `/event/:eventId/close-preview` | 💰 | `{ forDissolution?, cover? }` — reconciles **without committing**. Returns the reconciliation plus `coverNeededMinor`. Use this to render "who covered the shortfall?" |
| POST | `/event/:eventId/close` | 💰 | `{ cover?, openNext? }` — commits. Carries forward or pays out, optionally opens the next cycle. `cover` is `[{ entityId, entityType, amountMinor }]`, ≤50 |
| POST | `/event/:eventId/dissolve` | 🛡 | `{ cover? }` — final reconcile, then generates **one** settlement plan covering pool positions and any peer-to-peer expenses. Emits `settlement:generated`, `event:updated` |

> Both `POST /api/pools/event/:id/dissolve` **and** the ordinary
> `POST /api/settlements/event/:id/generate` reconcile the pool first. This is deliberate:
> otherwise the old "Settle now" button would compute peer debts only and mark a pool event
> settled with its money unaccounted for.

---

## `/api/households`

The free household ledger (Epic TA-44). A household **is an event**, so participants, roles, invitations, renaming and
deletion use the event routes.

| Method | Path | | Body / notes |
|---|---|---|---|
| POST | `/` | 🔐 | `{ name, currency, timeZone }` → `201 Household`. At most **3 per creator**, counted in a transaction (`403 HOUSEHOLD_LIMIT`); joining others' is unlimited. `403 HOUSEHOLD_DISABLED` when switched off |
| GET | `/` | 🔐 | The caller's `Household[]`, archived ones included (`status: 'closed'`), most recently updated first, each with `role`, `settings`, `balances` (now) and `billsDueCount` (unpaid expenses, every month) |
| GET | `/:eventId?month=YYYY-MM` | 👥 | `HouseholdDetails`: the household plus `currentMonth` and `month` (totals, balances at the end of that month, `afterBillsDueMinor`, `budgetMinor`, `budgetSetAsideMinor` (0 when nothing is, TA-78), `billsDue`, `moneyInDue`, and income and savings for those who may see them) and `costs`, the calculator's (TA-95), each as its schedule has it, with `nextDueDate` only when it is scheduled (TA-97). Default: the current month |
| GET | `/:eventId/entries?month=YYYY-MM` | 👥 | That month's `HouseholdEntry[]`, newest first. Default: the current month |
| POST | `/:eventId/entries` | 👥 | `SaveHouseholdEntryDto` → `201 HouseholdEntry`, always with status `done` |
| PUT | `/:eventId/entries/:entryId` | creator or 🛡 | The same body. **Replaces the entry**: an optional field left out is cleared, except `memberId` and `attachments`, which stay. **An `attachments` list replaces the old one, and `[]` removes them all. The receipts missing from it that the caller uploaded are deleted; the files of others stay** (TA-74). Status and schedule stay |
| DELETE | `/:eventId/entries/:entryId` | creator or 🛡 | Deletes the receipts the caller uploaded too, unless another entry links to them; the files of others stay until the household is deleted. For this and `PUT`, a `500` because Storage failed changes nothing: send it again (TA-74) |
| POST | `/:eventId/entries/:entryId/pay` | 👥 | `{ date, amountMinor }`, both required: the actual day (up to today) and amount → `HouseholdEntry`, now `done`. Also confirms scheduled money in. The entry moves to the month it was paid in |
| POST | `/:eventId/entries/:entryId/skip` | 👥 | No body → `HouseholdEntry`, now `skipped`. It stays in the ledger and counts for nothing |
| GET | `/:eventId/schedules` | 👥 | `HouseholdSchedule[]`: the next to come first, finished ones (`nextDate: null`) last |
| POST | `/:eventId/schedules` | 👥 | `SaveHouseholdScheduleDto`, plus an optional `requestId` (16–64 letters, digits or hyphens) → `201 HouseholdSchedule`. Dates up to today become entries at once. **The `requestId` becomes the schedule's id**: sending it again gives the same person the schedule it made, changing nothing; anyone else gets `400` (TA-51) |
| PUT | `/:eventId/schedules/:scheduleId` | creator or 🛡 | The same body. **Replaces the schedule** from its next date on; entries already created keep their amounts |
| DELETE | `/:eventId/schedules/:scheduleId` | creator or 🛡 | Stops it. Entries already created stay, unpaid bills included |
| PUT | `/:eventId/settings` | 🛡 | Any of `{ bufferPercent, incomeVisibleToMembers, customCategories, accountLabels, budget, income }` → the settings. `budget` / `income` are `{ fromMonth: 'YYYY-MM', amountMinor \| null }` and keep earlier months. `budget` also takes `setAsideMinor` (optional, at most `amountMinor`); without it nothing is set aside from that month (TA-78). A list replaces the whole list. The time zone can't be changed |
| PUT | `/:eventId/costs/:costId` | 🛡 | `{ title, amountMinor, frequency, nextDueDate?, category? }`: adds the calculator's cost with this id (16–64 letters, digits or hyphens, made by the client) or replaces it, so sending it again is safe. `nextDueDate` (today or later, not for `daily`) also adds or changes the schedule with the same id, under `other` without a category; left out, that schedule stops (TA-97). `409 HOUSEHOLD_COST_LIMIT` for a 101st, `409 HOUSEHOLD_COST_SCHEDULE` when its schedule was made a one-off or money in (TA-95, TA-97) |
| DELETE | `/:eventId/costs/:costId`, `/:eventId/costs` | 🛡 | Removes one, or all, and stops their schedules (TA-97). The budget and the bills already there stay. Repeating it is fine (TA-95) |
| POST | `/:eventId/archive` | 🛡 | No body → the `Household`, now `status: 'closed'`. Enters what is due by today first. Repeating it changes nothing (TA-49) |
| POST | `/:eventId/reopen` | 🛡 | No body → the `Household`, now `active`, with the dates missed meanwhile entered |

- **Income and savings are removed by the API** for members unless an admin sets `incomeVisibleToMembers`.
- **Entry body:** `type`, `fund`, `amountMinor`, `date`, `title`, and optional `memberId` (default: the caller), `accountLabel`
  and `attachments` (up to 10 `http(s)` links). `category` is required for an expense or refund, which may also have `need` and
  `infrequent`; `reason` is required for `money_in`. A field that doesn't belong to the type is refused.
- **Dates** run from 2000-01-01 to today *in the household's time zone*; a later one gives `400 HOUSEHOLD_FUTURE_DATE`.
- **The emergency fund can't go below zero:** `409 HOUSEHOLD_EMERGENCY_SHORT` for a withdrawal, and for removing or lowering
  money already spent. It looks at the balance now, not on the entry's date. The pool may go negative.
- `category` is a built-in key or one of the household's own. An entry keeps a category or payer that has since been removed.
- `billsDue` includes unpaid bills from earlier months. `afterBillsDueMinor` is null except in the current month and when archived, and
  takes off planned pool expenses still to come this month.
- **Schedule body:** `type` (`expense` or `money_in`), `fund`, `amountMinor`, `title`, `frequency` (`once`, `weekly`, `monthly`,
  `quarterly`, `half_yearly`, `yearly`, or `<count>_<unit>`: 2–31 `days`, 1–52 `weeks`, 1–12 `months`, 1–10 `years`, but by its name when it has one, TA-97), `startDate`, and optional `endDate` (repeating only), `memberId`, `accountLabel`.
  Category, need and reason work as on entries, except that `opening` can't be scheduled. `paidAutomatically` is for expenses,
  `infrequent` only for `once`. A new schedule may start at most 12 months back (from the 1st of that month) and no later than 2099.
- **A new day or frequency needs a new `startDate`**, because later dates are counted from it. Past dates aren't entered again.
- **Pay and skip act once:** `409 HOUSEHOLD_ALREADY_PAID` or `409 HOUSEHOLD_ALREADY_SKIPPED` when someone was first. Neither can be
  undone; the entry's creator or an admin can still change or delete it.
- An entry that is due or skipped **keeps its type** on `PUT` (`400`).
- **Archived is read-only (TA-49):** `409 HOUSEHOLD_READ_ONLY` for every change to entries, schedules, pay, skip, calculator costs and settings, and for renaming,
  adding or inviting people, accepting an invitation, changing a role and uploading a receipt. Still allowed: reading, leaving or removing
  someone, declining or withdrawing an invitation, and deleting it. It counts towards the 3 per creator.
- **Reading catches up**, unless archived: the GET routes above (the list included) may first create entries. See the [data model](01-data-model.md).
- Changes send `household:updated` with a `reason` only, and **no email**: `entry_added`, `entry_updated`, `entry_deleted`,
  `entry_paid`, `entry_skipped`, `schedule_added`, `schedule_updated`, `schedule_deleted`, `costs`, `archived`, `reopened`, or `entries_due` when a catch-up created entries. Only archiving and reopening change the household's `updatedAt`.
- **Emails** say "household" (TA-50): an invitation adds that the app may need updating, a rename links to `/households/:id`, and
  a deletion says its entries, schedules and receipts went too, with nothing to open. `EmailService` takes `household: true` for this.
- **Switch:** `HOUSEHOLD_TRACKER_ENABLED` (see [Environments](../03-operations/00-environments.md)). Turning it off only stops new households.
- **Other routes refuse households:** every `/event/:eventId…` route of `/api/expenses`, `/api/groups`, `/api/pools` and
  `/api/settlements`, the expense and group creation routes and `fx-preview` answer
  `409 NOT_FOR_HOUSEHOLD` through `middleware/not-for-household.ts` (a non-member gets the usual `403`). **A new route of
  that kind needs the same middleware.**
- Verified at branch `feat/TA-49-household-delete-archive`, 2026-12-23; the costs routes at `feat/TA-97-scheduled-costs`, 2026-12-27.

---

## `/api/uploads`

One shared uploader. `POST /api/uploads` 🔐, with a **discriminated union** body on `scope`:

```jsonc
// receipt for an expense — works before the expense exists
{ "scope": "expense_receipt", "eventId": "...", "base64": "...",
  "contentType": "image/jpeg", "filename": "bill.jpg" }

// proof of payment for a pool contribution
{ "scope": "pool_contribution_proof", "contributionId": "...", "base64": "...",
  "contentType": "application/pdf", "filename": "upi.pdf" }
```

| | |
|---|---|
| Households (TA-49) | `expense_receipt` accepts a household's id, unless it is archived; its files are deleted with it. `pool_advance_proof` answers `409 NOT_FOR_HOUSEHOLD` |
| Returns | `201` with the stored object (including a URL to put on the record) |
| Limits | 5 MB; MIME allowlist; **PDF allowed** for both scopes |
| Storage paths | `events/{eventId}/receipts/…`, `pools/{eventId}/contributions/{id}/…`, `pools/{eventId}/advances/…`, `settlements/{id}/proofs/…` |
| Deletion (TA-64) | every upload, settlement proofs included, goes through `storeEventFile` (`services/event-files.ts`): if the event was deleted meanwhile it answers `404 Event not found` and keeps no file |
| Access | receipts need event access; proofs need to be the contributor **or** the custodian |
| Body limit | the API raises `express.json` to **12 MB** to accommodate base64 |

---

## `/api/billing`

| Method | Path | | Notes |
|---|---|---|---|
| POST | `/revenuecat/webhook` | 🔓 (secret) | Idempotent — repeated deliveries of the same event are recorded and ignored. Authenticated by `REVENUECAT_WEBHOOK_SECRET`. Updates the entitlement and emits `user:tier-updated` |
| GET | `/revenuecat/webhook-debug` | 🔓 | Diagnostic |

---

## `/api/internal/entitlements`

**Non-production only.** Refused outright when `APP_ENV=production`, and additionally
requires `INTERNAL_TIER_SWITCH_ENABLED=true` plus either a local/dev/test environment or an
`internalTester` (or `mock-`) caller.

| Method | Path | Body |
|---|---|---|
| GET | `/me` | — → entitlement + capabilities |
| POST | `/switch` | `{ tier: 'free'\|'pro', userId? }`. Outside local/development you may only switch **your own** tier |

---

## Error codes

| HTTP | `code` | Meaning |
|---|---|---|
| 401 | `AUTH_MISSING` | No / malformed `Authorization` header |
| 401 | `AUTH_INVALID` | Token not verifiable (or a `mock-` token outside local/test) |
| 401 | `AUTH_SESSION_REVOKED` | Valid JWT but the session was revoked |
| 403 | `FEATURE_REQUIRES_PRO` | Pro capability required; `feature` names it (e.g. `multi_currency_settlement`) |
| 403 | — | `Forbidden: …` — not an admin, not the payer/payee, event locked |
| 400 | `VALIDATION_ERROR` | zod rejected a pool or household payload; `error` is `"<path>: <message>"` |
| 400 | `FUNDING_SOURCE_NOT_ALLOWED` | This funding source is not available in this event's funding model |
| 403 | `HOUSEHOLD_LIMIT` | The caller has already created 3 households |
| 409 | `HOUSEHOLD_READ_ONLY` | The household is archived |
| 409 | `HOUSEHOLD_COST_LIMIT` | The calculator already has 100 costs |
| 409 | `HOUSEHOLD_COST_SCHEDULE` | The cost's schedule was made a one-off or money in; change it under Schedules (TA-97) |
| 403 | `HOUSEHOLD_DISABLED` | New households are switched off on this API |
| 409 | `NOT_FOR_HOUSEHOLD` | A split-expense, group, pool or settlement action, or a fixed field, on a household |
| 403 | `POOL_SELF_APPROVAL` | *"You can't approve your own expense. Ask the custodian or another admin."* A manager may not approve their own pool expense — **except the custodian** |
| 409 | `POOL_PENDING_DRAWS` | *"Approve or reject pending pool expenses before settling up"* |
| 409 | — | `Cannot approve: this draw is <status>` — the draw is no longer `pending` |
| 403 | — | `Free users can have at most 3 active or closed events/trips` — the free-tier event quota (`mock-` users exempt; a lapsed Pro counts as free) |
| 404 | — | Not found, or not a participant (membership failures are not distinguished from 404 on some reads) |
| 500 | — | Unhandled |

### Pool refusals

Structured so clients can render the amber/red states without re-deriving anything. All
amounts are **minor units**.

```jsonc
{
  "success": false,
  "error": "Pool spending is paused",
  "code": "POOL_OVERDRAFT_BLOCKED",
  "data": {
    "balance": -1068000,
    "baseline": 5340000,
    "tolerance": 1068000,
    "floor": -1068000,
    "requested": 900000,
    "projected": -1968000,
    "shortfall": 900000,          // add this much to permit THIS draw
    "clearanceRequired": 1068000  // add this much to leave the paused state
  }
}
```

| `code` | When | User-facing text (`describePoolRefusal`) |
|---|---|---|
| `POOL_OVERDRAFT_BLOCKED` | graduated policy, draw would breach the floor or the pool is latched | *"This would go past the overdraft limit. Add at least ₹X…"* / *"Spending is paused until the overdraft is repaid. Add more than ₹X to resume."* |
| `POOL_INSUFFICIENT_FUNDS` | `block` policy, draw would go negative | *"Not enough money in the pool. Add at least ₹X first."* |
| `POOL_UNDERFUNDED` | `requireFullFundingBeforeSpend` and the target is not met | *"The collection hasn't reached its target yet (₹X still to collect)."* |
| `POOL_SPENDER_CAP` | the spender's cap would be exceeded | *"This would take you over your spending limit for this pool."* |
| `POOL_RECEIPT_REQUIRED` | a receipt is mandatory and absent | *"Attach a receipt to record this."* |

All except `POOL_RECEIPT_REQUIRED` are overridable by resubmitting with
`alreadyIncurred: true` (`canRecordAnyway(code)`), which records the draw and flags it.

---

## Quick cURL recipes (local, mock auth)

```bash
# health & config
curl -s localhost:3001/health
curl -s localhost:3001/api/config | python3 -m json.tool

# act as a test user
AUTH='Authorization: Bearer mock-alice'

# create a kitty event
curl -s -X POST localhost:3001/api/events -H "$AUTH" -H 'Content-Type: application/json' -d '{
  "name":"Goa Trip","type":"trip","startDate":"2026-11-01","currency":"INR",
  "fundingModel":"pool","pool":{"preset":"trip_kitty","defaultContributionMinor":1000000}}'

# add a second participant
curl -s -X POST localhost:3001/api/events/<eventId>/participants \
  -H "$AUTH" -H 'Content-Type: application/json' -d '{"userId":"mock-bob"}'

# pool state
curl -s localhost:3001/api/pools/event/<eventId>/summary -H "$AUTH"
curl -s localhost:3001/api/pools/event/<eventId>/ledger  -H "$AUTH"

# spend from the pool
curl -s -X POST localhost:3001/api/expenses -H "$AUTH" -H 'Content-Type: application/json' -d '{
  "eventId":"<eventId>","title":"Villa","amount":23000,"currency":"INR",
  "fundingSource":"pool","splits":[]}'

# preview the final settle-up
curl -s -X POST localhost:3001/api/pools/event/<eventId>/close-preview \
  -H "$AUTH" -H 'Content-Type: application/json' -d '{"forDissolution":true}'

# full automated smoke test against a running API
node scripts/local-dev/pool-smoke.mjs      # expects "ALL LIVE CHECKS PASSED"
```

---

**Sources:** `apps/api/src/index.ts` · `apps/api/src/routes/*.ts` ·
`apps/api/src/validation/{pool,household}.schemas.ts` · `apps/api/src/middleware/{auth,not-for-household}.ts` ·
`apps/api/src/utils/event-access.ts` · `libraries/shared/src/{index,pool,pool-ui}.ts` ·
`traxettle-app/docs/utility/MONEY_POOLING_DESIGN.md` §5
