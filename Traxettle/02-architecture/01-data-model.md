# Data Model

All persistence is **Firestore**, accessed exclusively through the Firebase Admin SDK from
the API. Clients are blocked by `firestore.rules`. Types are defined once in
`libraries/shared/src/index.ts` (core) and `libraries/shared/src/pool.ts` (pooling) and
imported by API, web and mobile.

---

## 1. Collections

| Path | Type | Written by |
|---|---|---|
| `users/{userId}` | user profile + entitlement + payment methods | `auth.service`, `users` route, `entitlement.service`, `revenuecat.service` |
| `users/{userId}/sessions/{sessionId}` | active session for revocation | `auth.service` |
| `signInIdentities/{google-<sub> or apple-<sub>}` | `{ userId, linkedAt }`: the account a Google or Apple identity was linked to (TA-72). Deleted with the account | `account-linking.service` |
| `endedSignIns/{userId}:{auth_time}` and `endedSignIns/{userId}` | Firebase sign-ins that are over: one device's, and every one made before `signedInBefore` (TA-87). Ids and times only; kept after the account is deleted | `ended-sign-ins` |
| `events/{eventId}` | event incl. `fundingModel`, `poolConfig`, `settlementApprovals` | `event.service`, `settlement.service`, `pool.service` |
| `events/{eventId}/participants/{userId}` | membership, role, status | `event.service`, `household.service` (the creator) |
| `events/{eventId}/household/settings` | **household only**: time zone, budget, income, buffer, custom categories, account labels (TA-46) | `household.service` |
| `events/{eventId}/householdEntries/{entryId}` | **household only**: the ledger (TA-47) | `household-ledger.service` |
| `events/{eventId}/householdSchedules/{scheduleId}` | **household only**: planned expenses and money in (TA-48) | `household-schedule.service`, `household-ledger.service` (moves `nextDate`) |
| `events/{eventId}/householdMonths/{YYYY-MM}` | **household only**: that month's totals, recalculated on every write (TA-47) | `household-ledger.service` |
| `expenses/{expenseId}` | expense incl. `fundingSource`, `poolCycleId`, `poolDraw`, `poolFlags` | `expense.service`, `pool.service` |
| `groups/{groupId}` | group with `eventIds[]`, members, payer, representative | `group.service` |
| `invitations/{invitationId}` | invitation with token and expiry | `invitation.service` |
| `settlements/{settlementId}` | settlement leg incl. `kind`, `poolCycleId`, audit trail | `settlement.service`, `pool.service` |
| `poolCycles/{cycleId}` | pool accounting period | `pool.service` |
| `poolContributions/{contributionId}` | money-in record | `pool.service` |
| *pool advances* | `PoolAdvance` — cash handed out to a spender, returned, or an early repayment to a lender | `pool.service`, `pool-netting` |
| *FX cache* | end-of-day rates | `fx-rate.service` |
| *billing events* | processed RevenueCat events (idempotency) | `billing-events.service` |

Notable modelling choices:

- **Participants are a subcollection, not an array.** A membership check is one document
  read: `events/{eventId}/participants/{userId}`.
- **Expenses, settlements, groups and pool documents are top-level**, queried by
  `where('eventId','==',…)`. There are no composite indexes
  (`firestore.indexes.json` is `{}`), so every query is single-field.
- **Pool cycles and contributions are separate collections**, not subcollections of the
  event — `pools.ts` resolves an `eventId` from a contribution/expense id before doing the
  access check.
- **Pool amounts are integer minor units.** `Expense.amount` stays a float major-unit value
  for backward compatibility and is converted on read into the pool ledger.

---

## 2. Core entities

### User / UserProfile

```ts
interface UserProfile {
  userId: string;
  displayName: string;
  email: string;
  phoneNumber?: string;
  photoURL?: string;
  authProviders?: ('email' | 'google' | 'microsoft' | 'phone')[];
  hasPassword?: boolean;
  tier: PlanTier;                            // 'free' | 'pro'
  entitlementStatus: EntitlementStatus;      // active | grace_period | billing_retry | expired | revoked
  entitlementExpiresAt?: Date | string | null;
  entitlementSource?: EntitlementSource;     // revenuecat | manual_override | system
  internalTester?: boolean;
  capabilities: UserCapabilities;            // { multiCurrencySettlement, contributorPools?, otherCurrencyExpenses? } — DERIVED
  preferences: UserPreferences;              // { notifications, currency, timezone }
  paymentMethods?: UserPaymentMethod[];
}

interface UserPaymentMethod {
  id: string; label: string; currency: string;
  type: 'upi' | 'bank' | 'paypal' | 'wise' | 'swift' | 'other';
  details: string; isActive: boolean;
  createdAt?: Date | string; updatedAt?: Date | string;
}
```

`capabilities` is never stored — it is computed from the entitlement on every read via
`hasActivePro()`.

⚠️ **A lapsed subscription still reads `tier: 'pro'` with `entitlementStatus: 'expired'`.**
Never test `tier === 'pro'` alone; use `hasActivePro(entitlement)` from
`@traxettle/shared`, which requires status `active` or `grace_period`. The free-tier
3-event quota uses the same helper.

### Event

```ts
interface Event {
  id: string;
  name: string;
  description?: string;
  type: 'trip' | 'event' | 'household';   // 'household' only through POST /api/households (TA-46)
  startDate: Date;
  endDate?: Date;
  currency: string;                     // expense currency
  settlementCurrency?: string;          // defaults to currency. Pro to differ.
  fxRateMode?: 'predefined' | 'eod';
  predefinedFxRates?: Record<string, number>;   // key "USD_INR"
  status: 'active' | 'review' | 'payment' | 'settled' | 'closed';   // household: active | closed (archived) | deleted (being deleted)
  settlementApprovals?: Record<string, SettlementApproval>;   // key = entity key
  settlementStale?: boolean;
  fundingModel?: EventFundingModel;     // ABSENT ⇒ 'peer_to_peer'. Never written on p2p events.
  poolConfig?: PoolConfig;              // only when fundingModel is 'pool' or 'hybrid'
  createdBy: string;
  admins: string[];
  createdAt: Date; updatedAt: Date;
}

interface EventParticipant {
  userId: string; displayName?: string; email?: string;
  groupId?: string;
  role: 'admin' | 'member';
  joinedAt: Date; invitedBy: string;
  status: 'pending' | 'accepted' | 'declined';
}

interface SettlementApproval {
  approved: boolean; approvedAt?: string;
  entityType: 'user' | 'group'; displayName?: string;
}
```

### Household (TA-46)

An event with `type: 'household'`, so membership, invitations and roles work as on any event. Test for one with
`isHousehold(event)` from `@traxettle/shared`. It never has `fundingModel`, FX fields, expenses, groups, settlements or pool records.

`events/{id}/household/settings` holds `HouseholdSettings`:

```ts
{
  timeZone: string;                                     // set at creation
  bufferPercent?: number;                               // whole number, 0–100
  incomeVisibleToMembers?: boolean;                     // absent ⇒ admins only (D4)
  customCategories?: string[]; accountLabels?: string[];
  budgetMinorByMonth?: Record<'YYYY-MM', number | null>;  // applies from that month on; null ⇒ not set
  budgetSetAsideMinorByMonth?: Record<'YYYY-MM', number>;  // part of the budget starting that month (TA-78); absent ⇒ none
  incomeMinorByMonth?: Record<'YYYY-MM', number | null>;
}
```

- **Set aside (TA-78)** is for costs that come less than once a month, which the budget used doesn't count. It belongs to the
  budget with the same starting month and no other: read it with `budgetSetAsideForMonth`, never `amountForMonth`. Only the calculator
  sends it; saving a budget without it removes that month's. Budgets saved before TA-78 have none, so nothing was migrated.

- **`events/{id}/household/calculator`** (TA-95) holds `{ costs }`, each `{ id, title, amountMinor, frequency, category? }`, at most `HOUSEHOLD_MAX_COSTS` (100), written only by
  `HouseholdCostService`: one cost per transaction, so two admins don't overwrite each other. No document ⇒ no costs, so nothing was migrated. It is in the same
  sub-collection as the settings, so deleting a household removes it.
- **A scheduled cost (TA-97)** has a running, repeating expense schedule with the same id, written in the same transaction. Nothing else marks it: **the schedule is the source of
  truth**, and title, amount, frequency, category and due date are read from it (`withSchedule`). The cost document never holds a date; one kept there before TA-97 is ignored.
  Deleting the schedule writes its last values back to the cost. A cost whose schedule was made a one-off or money in counts as not scheduled.
- **`frequency`** is a name (`daily` for costs only, `once` for schedules only, `weekly`, `monthly`, `quarterly`, `half_yearly`, `yearly`) or `<count>_<unit>`, such as `4_years` (TA-97). What has a
  name is stored under it: never `12_months`. Always read it with `householdInterval`. Verified at `feat/TA-97-scheduled-costs`, 2026-12-27.

- **Budget and income are never on the event document:** event reads return that document to every member.

**Archive and deletion (TA-49).** Both are the event's `status`, so there is no extra field:

| `status` | Meaning |
|---|---|
| `active` | In use |
| `closed` | **Archived**: readable, not changeable (`isArchivedHousehold(event)` from shared). An admin can reopen it |
| `deleted` | **Being deleted**: every route answers as if it had gone (`isDeletedHousehold` in `household-store.ts`). Never sent to the apps |

- **Every write to a household or under it is a transaction that starts with `loadHousehold(tx, id)`** (or `changeHousehold`, which also
  refuses an archived one, and anyone who isn't an admin when given an `adminId`). It reads the event document, so a write that meets a deletion or an archive runs again and is refused.
  New code that writes under `events/{id}` for a household must do the same, or it can leave data behind.
- **Deleting takes two steps** (`services/household-deletion.ts`): `markHouseholdDeleted`, then `finishHouseholdDeletion`, which removes
  entries, schedules, months, settings, invitations, uploaded files (`events/{id}/` in Storage), participants and, last, the event, in batches of 400.
  Everyone is told (`event:deleted`, email) once, by the call that marks it, and it stops counting towards the 3 per creator at once.
  If it is interrupted the mark stays: deleting again carries on, and so does any member listing their households.
  **A new sub-collection has to be added to `finishHouseholdDeletion`.**
- **Archived households don't catch up.** Dates missed meanwhile are entered when it is reopened, exactly as if it had never been archived.
- **A deleted account's participant record** (`deleted: true`) stays in shared events and households, for the others' expenses to refer to, and `participantIds` still lists it. It isn't a member:
  check `isDeletedParticipant` (`utils/event-access.ts`) before trusting either. Google and Apple accounts get the same id if the person signs up again; they are back in only once
  they're invited or added again, which replaces the record (TA-87).
- **Deleting an account** deletes a household with no other member who has joined. Otherwise the household keeps its whole ledger:
  the leaver becomes "Deleted user", the member who joined first becomes admin if there is no other, and the leaver's schedules go on
  under their id, so only an admin can change them.

`householdEntries/{entryId}` holds `HouseholdEntry` and `householdMonths/{YYYY-MM}` holds `HouseholdMonthTotals`
(both in `libraries/shared/src/household.ts`).

- **Totals are never adjusted.** Every write reads the month's entries, recalculates the whole month and saves it in the same
  transaction. An entry that changes month updates both. A month left without entries has its document deleted.
- **A balance is the sum of the months** (`computeBalances`). It isn't stored anywhere else.
- `HouseholdLedgerService.rebuildMonths(id)` rebuilds every month from the entries. No route calls it.
- Custom category names are keys in `spendingByCategory` and may contain `.` or `/`: write the document with `set()`, never a
  dotted `update()` path.
- Queries use only `==` on `monthKey` or `status`, so no composite index is needed.

`householdSchedules/{scheduleId}` holds `HouseholdSchedule` (same file). **There is no background job (TA-48):**

- Opening a household, changing its entries or schedules, or listing households first runs `HouseholdLedgerService.catchUp(id)`.
  It turns every date up to today (in the household's time zone) into an entry and moves the schedule's `nextDate` on in the same
  transaction, so two people opening it at once enter each date once. It does up to 200 entries per transaction, and repeats.
- **The entry's id is `<scheduleId>_<date due>`** and stays so after it is paid on another day. An id already there is never overwritten.
  Its `createdBy` is the schedule's creator, whoever opened the household.
- An automatic payment the emergency fund can't cover arrives as `due`. Earlier dates get the money first.
- A schedule's id is made by Firestore, or is the `requestId` it was added with (the calculator sends one for each cost, TA-51).
- Changing a schedule never enters past dates again: it carries on from today, or after today if the old dates had reached it.
- `services/household-occurrences.ts` holds these rules as pure functions. `HouseholdLedgerService.prepare()` is the only place that writes an entry (`save()` calls it).
- Verified at branch `feat/TA-49-household-delete-archive`, 2026-12-23.

### Uploaded files (TA-64)

> **Not in production yet (2026-12-23).** Everything here about deleting files (TA-64, TA-67, TA-74) is only on `feat/TA-44-household-tracker`.
> On `stage` (`f312e19`), which staging and production run, deleting an expense or a trip leaves its files in Storage and their links keep
> working. Files left that way are [TA-76](https://vkarkhanis.atlassian.net/browse/TA-76). The production bucket keeps a deleted file for 7 days (soft delete).

An event's files are under `events/{eventId}/`, `pools/{eventId}/` and, for each of its settlements, `settlements/{settlementId}/`.
`eventFilePrefixes` (`services/event-files.ts`) lists them. **A new kind of upload has to be stored with `storeEventFile` and be
under one of these, or added there.** Settlement proofs go through `storeSettlementProof`, which also checks the settlement.

| When | Files |
|---|---|
| A trip is deleted | Deleted. Its expenses and settlements stay in Firestore, but no screen shows them and no read route returns them without the event. Links on those records no longer work |
| An account is deleted, nobody else has joined the trip | Deleted with the trip |
| An account is deleted, others have joined | **All kept**, the leaver's own uploads included: they are the evidence for expenses and payments the others still share |
| The last member of that trip deletes their account | Deleted with the trip |
| A settlement is removed on its own: the plan is made again, or a pool claim or spend is edited or deleted (TA-67) | Its proofs are deleted. Pool payments folded into a plan stay, and keep theirs |
| An expense is deleted, or a receipt is taken off it (TA-67) | The receipt is deleted if the person doing it uploaded it, unless another expense of the trip links to it (private ones count). A receipt someone else uploaded comes off the expense, but its file stays until the trip is deleted, whoever is an admin |
| A household entry is deleted, or a change sends an `attachments` list without the receipt (TA-74) | The same rule: the receipt is deleted if the person doing it uploaded it, unless another entry of the household links to it. One someone else uploaded comes off the entry, but its file stays until the household is deleted. A change that sends no `attachments` keeps them all |

- **Order:** files, then documents, then a second look for files. If the first step fails, nothing else has changed and deleting again
  works. The second look, and the check in `storeEventFile`, catch a file uploaded during the deletion.
- **Clear files before reading what will be written.** Storage can be slow: `AccountDeletionService` clears households and the files of
  trips the user is alone in first, then reads the trips again, so it doesn't write old data over what others have just changed.
- **Who counts as "else":** anyone who has joined, and in older trips also a creator or admin without a participant record.
- Verified at branch `fix/TA-64-delete-trip-files`, 2026-12-23.

- **`attachments` and `proofUrl` can hold any link.** `uploadPathOf` (`upload.service.ts`) turns only links to our own bucket into a
  path, and only single files in that trip's or household's `receipts/` folder are deleted. Links from another trip, or in a `proofUrl`,
  don't keep a receipt: a file belongs to the trip it was uploaded for.
- **Who uploaded a file** is only in its name: `storeUpload` writes `{uploaderId}-{time}-{name}`, and `isUploadedBy(path, userId)` reads it.
  There is no field for it, so keep that name format. `droppedReceipts` (`event-files.ts`), used for expenses and household entries,
  takes the user and leaves out what others uploaded (TA-67, TA-74).
- **`deleteUploads(path)`** deletes one file, or a whole folder if the path ends in `/`.
- **An expense and its pool payment (TA-67):** receipts and proofs go before either record changes. Then the payment is checked again, so
  one marked paid meanwhile is refused with `409` and kept; the proofs uploaded for it are gone by then.
- **Household entries (TA-74):** Storage is never called inside a transaction, which can run several times. `replaceEntry` in
  `household-ledger.service.ts` runs one that makes every check but writes nothing if there are receipts to delete, deletes them,
  then runs it again to write. If Storage fails, the entry and its month are as they were, and the same action can be made again.
  Schedules have no `attachments`, and neither do the entries they bring until someone adds one.
- Verified at branch `fix/TA-74-household-receipt-files`, 2026-12-23.

### Group

```ts
interface Group {
  id: string;
  eventId: string;          // the originating event
  eventIds?: string[];      // just [eventId] since TA-110; older groups may list more, and are still read
  name: string; description?: string;
  createdBy: string;
  members: string[];
  representative: string;   // may update the group, approves on its behalf
  payerUserId: string;      // pays and receives for the group
  createdAt: Date; updatedAt: Date;
}
```

### Expense

```ts
interface Expense {
  id: string; eventId: string;
  title: string; description?: string;
  amount: number;            // MAJOR units (float) — legacy, kept for compatibility
  currency: string;
  paidBy: string;
  paidOnBehalfOf?: OnBehalfOfEntry[];   // payer's own split becomes 0
  isPrivate: boolean;
  splitType: 'equal' | 'ratio' | 'custom';
  splits: ExpenseSplit[];               // must sum exactly to amount
  selectedEntities?: SplitEntity[];
  attachments: string[];                // receipt URLs
  fundingSource?: ExpenseFundingSource; // ABSENT ⇒ 'self'
  poolCycleId?: string;
  poolDraw?: PoolDrawState;             // only approved draws deduct
  poolFlags?: PoolExpenseFlag[];        // limits breached when recorded after the fact
  createdAt: Date; updatedAt: Date;
}

interface ExpenseSplit { entityType: 'user'|'group'; entityId: string; amount: number; ratio?: number }
interface SplitEntity  { entityType: 'user'|'group'; entityId: string; name?: string }
interface OnBehalfOfEntry { entityId: string; entityType: 'user'|'group' }
```

**Pool draws carry no splits and no required `splitType`.** Splits on a pool expense are
optional and used only for `collect_by_consumption` weighting.

### Settlement

```ts
interface Settlement {
  id: string; eventId: string;
  fromEntityId: string; fromEntityType: 'user'|'group';
  toEntityId: string;   toEntityType: 'user'|'group';
  fromUserId: string;   // the actual payer (for a group, its payerUserId)
  toUserId: string;     // the actual payee
  amount: number; currency: string;                  // expense currency
  settlementAmount?: number; settlementCurrency?: string; fxRate?: number;
  status: 'pending' | 'initiated' | 'failed' | 'completed';
  paymentMethod?: string; paymentId?: string; paymentReference?: string;
  payerNote?: string; proofUrl?: string; checkoutUrl?: string;
  failureReason?: string; rejectionReason?: string; retryCount?: number;
  payerMarkedAt?: Date; payeeConfirmedAt?: Date; rejectedAt?: Date;
  payeePaymentMethods?: UserPaymentMethod[];   // so the payer knows where to send money
  auditTrail?: SettlementAuditEntry[];
  kind?: SettlementKind;        // ABSENT ⇒ 'standard'
  poolCycleId?: string;
  expenseId?: string;           // pool_reimbursement: the expense being reimbursed
  initiatedAt?: Date; createdAt: Date; failedAt?: Date; completedAt?: Date;
}

type SettlementKind = 'standard' | 'pool_reimbursement' | 'pool_cycle' | 'pool_member_exit';

interface SettlementAuditEntry {
  id: string;
  action: 'created'|'marked_paid'|'confirmed'|'rejected'|'retry_requested';
  actorUserId: string; note?: string; referenceId?: string; proofUrl?: string;
  statusFrom?: string; statusTo?: string; createdAt: string;
}
```

`isPoolSideLeg(settlement)` returns true for the three pool kinds. **Pool side legs live
alongside the settlement plan and do not drive the event lifecycle** — this is what allows
reimbursements to be paid while the event stays `active`.

### Invitation

```ts
interface Invitation {
  id: string; eventId: string; invitedBy: string;
  inviteeEmail?: string; inviteePhone?: string; inviteeUserId?: string;
  groupId?: string;                 // auto-join this group on accept
  role: 'admin' | 'member';
  status: 'pending' | 'accepted' | 'declined' | 'expired';
  token: string;                    // lookup key in the emailed link; lets its holder accept
  message?: string;
  emailSent?: boolean; emailError?: string;
  createdAt: Date; expiresAt: Date; // +7 days
  respondedAt?: Date;
}
```

The stored document may also have `confirmationSentAt` (when the invited person was last emailed a link to confirm their email, TA-69). The API doesn't return it.

### Balance — the universal money interface

```ts
interface Balance { entityId: string; entityType: 'user'|'group'; amount: number }
```

**Positive = owed money. Negative = owes money.** This is the pivot of the whole design:
`PoolEntityShare.netMinor` has identical semantics, so pool reconciliation can feed the
existing settlement engine with a one-line map.

---

## 3. Pool entities

### PoolConfig (embedded on the event)

```ts
interface PoolConfig {
  preset?: PoolPreset;                 // trip_kitty|household|club_treasury|sponsor_budget|target_collection
  funderMode: PoolFunderMode;          // 'contributors' | 'sponsor'       — FIXED after creation
  cycleMode: PoolCycleMode;            // 'single' | 'recurring'           — FIXED after creation
  recurrence?: PoolRecurrence;         // 'monthly' | 'quarterly' | 'custom'
  targetAmountMinor?: number | null;   // budget / collection target. null ⇒ open-ended
  defaultContributionMinor?: number | null;
  custodianUserId: string;             // holds the money, confirms, approves, pays out
  authorizedSpenders?: string[];       // sponsor mode: may draw without contributing
  authorizedSpenderGroups?: string[];
  spenderCapsMinor?: Record<string, number>;   // userId|groupId → minor
  surplusPolicy: 'refund_pro_rata'|'refund_equal'|'carry_forward'|'retain';
  deficitPolicy: 'collect_pro_rata'|'collect_equal'|'collect_by_consumption'|'custodian_absorbs';
  overdraftPolicy: 'block'|'graduated'|'allow';
  overdraftTolerancePercent?: number;          // default 20
  overdraftBaseline?: 'confirmed_funding'|'expected_funding'|'target_amount';   // default confirmed_funding
  overdraftClearancePercent?: number;          // default 0
  requireFullFundingBeforeSpend?: boolean;     // escrow behaviour
  receiptRequiredAboveMinor?: number | null;   // 0 ⇒ always, null ⇒ never
  claimReceiptRequired?: boolean;              // default true
  expenseApproval: 'none'|'above_threshold'|'always';
  approvalThresholdMinor?: number | null;
  membershipChangeClosesCycle?: boolean;
}
```

`funderMode` and `cycleMode` are **not** in `poolConfigPatchSchema` — the funding shape is
fixed once the event exists.

### PoolCycle — `poolCycles/{cycleId}`

```ts
interface PoolCycle {
  id: string; eventId: string;
  sequence: number;                 // 1, 2, 3…
  label: string;                    // "September 2026", or "(from 12 Oct)" after a membership split
  startDate: string; endDate?: string | null;
  status: 'open' | 'reconciling' | 'closed';
  currency: string;
  openingBalanceMinor: number;      // carried in; 0 for cycle 1
  openingCredits: Record<string, number>;  // entity key → minor; sums to openingBalanceMinor
  roster: PoolEntityRef[];          // entities that share this cycle's spending
  overdraftLatchedAt?: string | null;
  closeReason?: 'scheduled'|'membership_change'|'dissolution'|'manual' | null;
  closedAt?: string | null; closedBy?: string | null;
  reconciliation?: PoolReconciliation | null;
  createdAt: string; updatedAt: string;
}
```

Note what is **absent**: no stored running totals. There is no
`confirmedContributionTotal`, no `closingBalance`. All of it is derived on read by
`computeCycleTotals()`. Only `openingBalanceMinor` / `openingCredits` are persisted
(they are the committed result of the previous close).

The proposed `collecting` status was dropped: collection and spending happen concurrently,
so a stored funding status would drift. Funding progress is derived as
`PoolFundingState`.

### PoolContribution — `poolContributions/{contributionId}`

```ts
interface PoolContribution {
  id: string; eventId: string; cycleId: string;
  fromEntityId: string; fromEntityType: 'user'|'group';
  fromUserId: string;                      // for a group, its payer
  kind: 'regular' | 'top_up' | 'overdraft_cover';
  expectedMinor: number;                   // agreed amount → defines fair-share WEIGHT
  receivedMinor: number;                   // what the custodian confirmed receiving
  claimedMinor?: number | null;            // what the contributor says they sent
  currency: string;
  status: 'pending'|'initiated'|'partial'|'confirmed'|'waived';
  dueDate?: string | null;
  paymentReference?: string | null; payerNote?: string | null; proofUrl?: string | null;
  payerMarkedAt?: string | null; custodianConfirmedAt?: string | null;
  rejectionReason?: string | null;
  auditTrail: PoolAuditEntry[];
  createdBy: string; createdAt: string; updatedAt: string;
}
```

Deliberately shaped to mirror `Settlement` so the mark-paid → confirm interaction, the proof
uploader and the audit trail transfer directly. There is no `rejected` status — a rejection
returns the contribution to `pending`.

`PoolAuditEntry.action`: `created | marked_paid | confirmed | partially_confirmed |
rejected | waived | amount_changed`.

### PoolAdvance — Phase 2

```ts
type PoolAdvanceKind   = 'advance' | 'return' | 'repayment';
type PoolAdvanceStatus = 'initiated' | 'confirmed' | 'rejected' | 'cancelled';

interface PoolAdvance {
  id: string; eventId: string; cycleId: string;
  kind: PoolAdvanceKind;
  fromUserId: string;   // advance/repayment: the custodian. return: the holder.
  toUserId: string;     // advance: the spender. return: the custodian. repayment: the lender.
  amountMinor: number; currency: string;
  status: PoolAdvanceStatus;
  note?: string | null;
  proofUrl?: string | null;        // photo or PDF, as on contributions
  rejectionReason?: string | null;
  createdBy: string; createdAt: string;
  confirmedAt?: string | null; updatedAt: string;
  auditTrail: PoolAuditEntry[];
}
```

**An advance does not change the pool balance** — it changes *who is holding* the money.
Where it sits is derived, never stored:

```
withCustodianMinor + withSpendersMinor = remaining   (the cycle balance)
```

### Phase 3 config additions

```ts
type PoolSpendersMode = 'everyone' | 'listed';
// on PoolConfig:
spendersMode?: PoolSpendersMode;   // 'listed' ⇒ only named spenders may draw
approverUserIds?: string[];        // may approve spends and claims without being custodian/admin
```

A sponsor Budget always uses a spender list (`usesSpenderList()`).

### PoolDrawState (embedded on the expense)

```ts
interface PoolDrawState {
  status: 'pending' | 'approved' | 'rejected';
  decidedBy?: string | null; decidedAt?: string | null; reason?: string | null;
  settlementId?: string | null;   // pool_reimbursement: the leg paying the claimant back
  selfReimbursed?: boolean;       // claim filed by the custodian: no leg needed
  alreadyIncurred?: boolean;      // money had already moved — never refused, only flagged
}

type PoolExpenseFlag = 'exceeds_tolerance' | 'exceeds_spender_cap' | 'underfunded';
```

One approval model serves both pool spends and reimbursement claims; payment progress for a
claim is read from the linked settlement leg rather than duplicated here.

### PoolReconciliation (embedded on the closed cycle)

```ts
interface PoolReconciliation {
  cycleId: string; currency: string;
  openingBalanceMinor: number;
  confirmedContributionsMinor: number;
  overdraftCoverMinor: number;
  poolSpendMinor: number;
  reimbursementsMinor: number;
  preCoverBalanceMinor: number;    // opening + contributions − spend, before cover
  closingBalanceMinor: number;     // preCover + cover. Never negative once closed.
  outcome: 'surplus' | 'deficit' | 'balanced';
  shareBasis: 'commitment' | 'equal' | 'consumption' | 'custodian';
  disposition: 'carry_forward' | 'settle';
  entityShares: PoolEntityShare[];
  settlementIds: string[];
  generatedAt: string; generatedBy: string;
}

interface PoolEntityShare {
  entityId: string; entityType: 'user'|'group';
  openingCreditMinor: number;
  contributedMinor: number;    // confirmed regular + top-up this cycle
  coverMinor: number;          // fronted to cover a deficit at close
  commitmentMinor: number;     // agreed share weight (non-waived regular expected amounts)
  fairShareMinor: number;      // this entity's share of the cycle's spending
  netMinor: number;            // opening + contributed − fairShare + cover.  >0 owed · <0 owes
}
```

### Derived read models (never stored)

| Type | Purpose |
|---|---|
| `PoolCycleTotals` | expected/confirmed regular, confirmed top-ups, overdraft cover, pool spend, reimbursements, pending draws, balance |
| `PoolOverdraftState` | policy, baseline, tolerance %, tolerance, floor, balance, headroom, zone, latched, clearance threshold |
| `PoolFundingState` | target, funded, `underfunded`/`funded`/`open_ended` |
| `PoolArrear` | outstanding regular contribution per entity |
| `PoolCycleSummary` | cycle + totals + overdraft + funding + arrears — the `/summary` payload |
| `PoolLedgerEntry` | one movement: signed amount, status, actor, receipts, flags, `counted` |
| `PoolSpenderSummary` | spent / pending / cap per spender |
| `PoolLedger` | summary + contributions + entries + spenders + cycles — the `/ledger` payload |
| `PoolRefusalDetails` | the `data` payload of a refused draw (all minor units) |

### Entity keys

Pool records are keyed by a serialised entity reference:

```ts
entityKey('user', 'abc')   // "user:abc"
parseEntityKey('group:xyz') // { entityType: 'group', entityId: 'xyz' }
```

Used for `openingCredits`, `settlementBalances`, allocation weights and
`settlementApprovals`.

---

## 4. Money representation

| | Core expenses & settlements | Pool ledger |
|---|---|---|
| Unit | major units, JS `number` (float) | **integer minor units** |
| Rounding | `Math.round(x * 100) / 100` in places | exact integer arithmetic; `allocateMinor` guarantees parts sum to the total |
| Field naming | `amount`, `settlementAmount` | always suffixed `Minor` |
| Conversion | — | `toMinor(amount, currency)` / `fromMinor(minor, currency)` only at the presentation boundary |

`currencyExponent(currency)` returns 0 for `JPY, KRW, VND, CLP, ISK, UGX, XAF, XOF` and 2
otherwise. `toMinor` rounds half away from zero and is immune to the `1.005 × 100` float
trap via `toPrecision(15)`.

The reason for the split is explicit in the design: *"a running balance carried across
twelve monthly cycles accumulates float drift, and the ledger stops reconciling to zero.
You will notice this around month four and lose a day finding it."*

---

## 5. Invariants

Asserted in code and/or covered by tests. These are what make the ledger trustworthy.

1. `closingBalance === openingBalance + confirmedContributions − poolSpend − approvedReimbursements`
2. `Σ entityShares[].netMinor === closingBalanceMinor`
   — **actively thrown** by `reconcileCycle()`:
   *"reconcileCycle invariant violated: Σnet X ≠ closing Y"*
3. `Σ entityShares[].fairShareMinor === poolSpend + reimbursements`
4. `nextCycle.openingBalanceMinor === previousCycle.closingBalanceMinor`
5. A reimbursement's amount never exceeds its expense amount
6. No pool expense may be written against a `closed` cycle
   (`assertCycleWritable`, `assertDrawCycleWritable`)
7. Under `overdraftPolicy: 'block'`, no draw may take the balance negative
8. Under `'graduated'`, no **pre-authorised** draw may take the balance below the floor;
   after-the-fact records may breach it but must carry `exceeds_tolerance`
9. A cycle may not close with a negative balance **and** no `overdraft_cover` — the gap must
   be attributed (`uncoveredDeficitMinor` must be 0 to close)
10. `allocateMinor(total, weights)` parts always sum to exactly `total`
11. Expense splits sum exactly to the expense amount
12. The custodian cannot leave the pool (`splitForMembershipChange` throws)

Randomised invariant checks live in
`libraries/shared/src/__tests__/pool-math.test.ts` (700 lines).

---

## 6. Security rules

`firestore.rules` and `storage.rules` refuse clients everything (`allow read, write: if false`,
[TA-73](https://vkarkhanis.atlassian.net/browse/TA-73), verified at `fix/TA-73-deny-client-rules@1fbea83`, 2026-12-23). The
API bypasses rules entirely via the Admin SDK. This is a deliberate posture: the public
Firebase web config is extractable from the web bundle, so it must grant nothing.

`firestore.indexes.json` is `{}` — no composite indexes are defined, so all queries are
single-field.

---

**Sources:** `libraries/shared/src/index.ts` · `libraries/shared/src/pool.ts` ·
`libraries/shared/src/pool-math.ts` · `apps/api/src/services/pool.service.ts` ·
`apps/api/src/services/{event,expense,settlement,auth}.service.ts` ·
`apps/api/src/validation/pool.schemas.ts` · `firestore.rules` ·
`firestore.indexes.json` · `traxettle-app/docs/utility/MONEY_POOLING_DESIGN.md` §3, §3.8
