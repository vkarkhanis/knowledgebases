# Money Pooling — Functional Guide

The feature introduced on branch `feature/money-pooling` (commit `a65f586`). This document
is the functional view: what a user can do, what the app does back, and why.

For the maths and the enforcement rules, see
[`../02-architecture/03-money-pooling-engine.md`](../02-architecture/03-money-pooling-engine.md).

---

## 1. The idea in one paragraph

Traxettle's original model is **expense-first, debt-derived**: people spend their own money,
splits accrue, balances net out, and one settlement plan appears at the end. Pooling is
**fund-first, balance-drawn**: money goes into a pool up front, expenses draw it down, and
at the end you reconcile the surplus or the deficit. These are not two applications — they
are two *funding models* over the same expense ledger. A pool expense is still an expense
(amount, currency, date, payer, receipt). What changes is only who funded it, whether it
creates debt, and what "settling" means.

**Nothing about existing events changes.** Every pooling field is optional and an absent
field always means today's behaviour. An event with no `fundingModel` is peer-to-peer; an
expense with no `fundingSource` is `self`.

---

## 2. Choosing how an event is funded

At event creation the user answers at most three questions, presented as cards (not a
dropdown) because the choice is consequential and one-way.

**Q1 — How is this event funded?**

| | |
|---|---|
| **Split expenses** *(default)* | "Everyone pays their own way. Settle up at the end." → exactly today's behaviour |
| **Pool money** | "Collect money up front. Spend from the pool." |

**Q2 — (only if Pool) Who puts money in?**

| | |
|---|---|
| **Several of us** | A contribution roster appears → Kitty / Fund / Treasury / Collection |
| **Just me** | No roster; a budget + spender authorisation UI instead → Budget |

> **"Several of us" is released in production, as a Pro feature**
> (`CONTRIBUTOR_POOLS_IN_PRODUCTION = true`). Only the pool's creator needs Pro; everyone invited
> joins free. Free users see it locked with a PRO badge. *Verified at `stage@cd68ee2`, 2026-12-22.*
>
> On web, someone can pick *Pool money* before their profile has loaded, which starts on *Several of
> us*. If the profile then shows they don't have Pro, the choice moves to *Just me*. A later tier
> change with the page open keeps their choice: if Pro ends, the form explains the lock and can't be
> submitted until they pick *Just me* or get Pro back. Mobile loads the profile before showing the
> create screen, so it doesn't have the first case. *TA-62, 2026-12-23.*

**Q3 — the preset**, plus its one or two headline amounts ("Each person puts in", or
"Total budget" / "Amount to collect").

An **Advanced** disclosure exposes: overdraft allowance %, approval mode and threshold, and
*"Also allow regular split expenses"* (which makes the event **hybrid**).

> The user never has to understand `surplusPolicy` or `deficitPolicy`. The preset sets them.

**Adding a pool later.** An existing split-expenses event can gain a pool
(`POST /api/pools/event/:id/convert`), which makes it **hybrid**. This is one-way, and
existing expenses are untouched. *(TA-107, release 1.4.0; verified at `feat/TA-107-add-pool-to-event`, 2027-01-01.)*

- **Where:** **Add a pool** on the web event page, and a card on the mobile event screen that opens
  its own form. Only event admins see it, and only while the event is **active** and has no pool.
- **Pro:** only *Several of us* presets can be added (the API refuses a sponsor budget), so the
  person adding it needs Pro. Free admins see a PRO label and how to upgrade.
- **The form** is the create-event pool questions without *Split expenses*, *Just me* and *Also
  allow regular split expenses* (always on here). It starts on a Kitty and says that a pool can't
  be removed, that earlier expenses stay as they are, and that whoever adds it looks after the money.
- **Groups:** an event group counts as one contributor, paid for by its payer.
- **All or nothing:** the pool, its first cycle and the dues are saved together. If two admins add
  one at the same moment, one succeeds and the other is told the event already has a pool.

---

## 3. The five presets

| Preset | Noun | Cycle | Surplus | Deficit | Overdraft | Receipts | Approval | Membership change |
|---|---|---|---|---|---|---|---|---|
| `trip_kitty` | **Kitty** | single | refund pro-rata | collect pro-rata | graduated 20% | optional | none | roster only grows |
| `household` | **Fund** | recurring monthly | carry forward | collect pro-rata | graduated 20% | claims required | none | **closes the cycle** (once money has moved) |
| `club_treasury` | **Treasury** | recurring monthly | carry forward | collect pro-rata | graduated 20% | claims required | none | roster updates, no cycle boundary |
| `sponsor_budget` | **Budget** | single | retain (stays with sponsor) | custodian absorbs | graduated 20% | **always** | **always** | n/a |
| `target_collection` | **Collection** | single | refund pro-rata | collect pro-rata | **block**, baseline = target, full funding required before spending | optional | none | roster only grows |

*Code: `POOL_PRESETS` in `libraries/shared/src/pool.ts`.*

### What each is for

- **Kitty** — *"Everyone drops ₹10,000 in before the trip; one person holds the cash."*
  Single cycle, multiple contributors who each expect a refund. The refund must be
  **pro-rata**: if A put in ₹15,000 and B ₹5,000 and ₹4,000 is left, A gets ₹3,000 and B
  ₹1,000. Refunding equally here would be a silent unfairness bug.
- **Fund** — *"Flatmates contribute ₹15,000 each per month; rent, electricity, internet and
  groceries come out of the fund."* Recurring cycles, carry-forward balance, arrears
  tracking, receipts for transparency, and reconciliation on membership change rather than
  only at the end.
- **Treasury** — *"A running club collects monthly dues at unequal tiers — full ₹500,
  student ₹200, patron ₹2,000."* Nobody expects a refund; surplus carries forward
  indefinitely. "Settlement" is replaced by a published, exportable ledger. Membership
  churns constantly **without** triggering reconciliation.
- **Budget** — *"I've budgeted ₹8,00,000 for the wedding. There are no contributors, but
  there are several spenders — one group shops, another handles the venue."* Budget vs
  actual, authorised spenders who are not contributors, reimbursement claims with mandatory
  receipts, per-spender visibility and caps. There is **no inter-participant settlement**:
  completion means every spender has been reimbursed and the unspent budget is reported
  back to the sponsor.
- **Collection** — *"I'm booking the villa — everyone send ₹8,000 by Friday."* The pool has
  a target and a funding state. Spending is **refused while underfunded**, which answers the
  organiser's actual question: *am I clear to book?*

### Hybrid

With *"Also allow regular split expenses"* on, one event carries both kinds of expense: the
villa, van hire and groceries come out of the kitty, while someone's spa afternoon and
Tuesday's bar round stay as ordinary peer-to-peer splits. The expense form then offers a
third option, *My money — split it* (the classic form). **Settle up produces one plan**
covering pool refunds and peer debts, so nobody has to settle twice.

---

## 4. Money in — contributions

### Setting what people owe

When the pool opens, one **contribution** of kind `regular` is created per roster entity,
using the "each person puts in" amount. A custodian or admin can later change amounts
individually via **Set amounts** — which is how tiered dues work (2,000 / 500 / 200).

New participants joining a contributor pool automatically get a contribution for the
current cycle at the default amount.

### Paying

People pay **outside the app** — UPI, bank transfer, cash — exactly as with settlements.
Then:

```
PENDING  ──contributor "Mark as paid" (+ amount, reference, note, proof)──►  INITIATED
INITIATED ──custodian "Confirm" (optionally a different received amount)──►  CONFIRMED
                                                                         └─►  PARTIAL   (received < expected)
INITIATED ──custodian "Reject" (with reason)──► back to PENDING
PENDING   ──custodian/admin "Waive" (with reason)──► WAIVED
```

Key behaviours:

- **Only confirmed money moves the balance.** A member marking themselves paid does not
  unblock the pool; the custodian confirming receipt does. This is the same two-sided
  confirmation as settlements, and it is deliberate.
- **The custodian's own dues confirm instantly.** Marking your own contribution (or top-up)
  paid as the custodian confirms it at once, because the money is already in your hands.
- **Partial payment is a first-class state**, because real people underpay.
- **Waived** covers *"he's covering it next month"*. A waived contribution carries no
  fair-share weight.
- Every transition appends an audit entry (actor, action, amount, note, reference, proof,
  status from → to).

### Top-ups

**Add money** records an ad-hoc contribution of kind `top_up` at any time — typically to
unpause a latched pool, or to pay off carried arrears. Top-ups count as money in but
**do not enlarge your stake**: they do not increase your fair-share weight, so they are
simply refunded at close.

### Arrears

The pool tab shows outstanding regular contributions per entity, highlighted. This is the
feature that actually sells recurring funds.

---

## 5. Money out — draws

A pool-funded expense is called a **draw**. There are two kinds, chosen on the expense form
via **Paid with**:

| Paid with | `fundingSource` | What it means | Effect |
|---|---|---|---|
| **Pool funds** | `pool` | Paid directly with the pool's cash or card | Deducts on approval. No splits needed — the form has no split section. |
| **My money — claim it back** | `pool_reimbursement` | The spender used their own money and wants it back | Deducts on approval **and** creates a settlement leg paying the claimant back |
| **My money — split it** *(hybrid only)* | `self` | The classic peer-to-peer expense | Unchanged |

### Who may draw

- the **custodian**
- any user in `authorizedSpenders`
- any member of a group in `authorizedSpenderGroups`

Optional **per-spender caps** limit how much each spender (user or group) may draw. The
**Spenders** tab (web) and the **Who can spend** card (phone, TA-105) are where an event admin
allows people and groups and sets, changes or clears each one's limit. The rules are the same on both:
a limit of 0 is allowed, stopping someone from spending removes their limit, and switching a
"Several of us" pool to *Everyone* removes every limit. The limit applies to each cycle and counts
spends waiting for approval; event admins and the custodian have none. A claim over the
limit is still recorded: it is flagged *Over spending limit* (web) and waits for approval. A spend
asked for in advance is refused. *(Read in code at `8689442`, 31 Dec 2026.)*

### Receipts

- `receiptRequiredAboveMinor` — a receipt is mandatory on pool draws above this amount.
  `0` means always; `null` means never. Sponsor budgets default to **always**.
- `claimReceiptRequired` — reimbursement claims must carry a receipt. A config without the field
  counts as **true**, but the Kitty and Collection presets set it to **false**.
  *(Checked in `pool.ts` at `stage@8f4660a`, 30 Dec 2026.)*

Attempting a pool spend without a required receipt is refused
(`POOL_RECEIPT_REQUIRED` → *"Attach a receipt to record this."*).

### Approval

`expenseApproval` is `none`, `above_threshold` (with an amount), or `always`. While a draw
is `pending` it does **not** deduct; it shows in the custodian's **Waiting for your
approval** queue with approve/reject. Each receipt is a link that opens it, on the web and
the phone: *receipt*, or *receipt 1*, *receipt 2* when there are several. Opening one decides nothing.
The Activity list has the same links, called *proof* on hand-overs and contributions. The phone opens files
in its browser; if it can't, it says *"Could not open"*. Up to 1.3.1 the phone showed only the number of
receipts. *(TA-100, release 1.4.0; verified at `fix/TA-100-open-receipts-on-phone`, 31 Dec 2026.)*

### Nobody approves their own spending

⚠️ **A manager cannot approve their own pool expense — except the custodian, because it is
their money.** Attempting it returns
`403 POOL_SELF_APPROVAL`: *"You can't approve your own expense. Ask the custodian or another
admin."*

The same rule decides **auto-approval**: a manager's own new expense is auto-approved only
if they are the custodian. An ordinary admin's own spend goes into the pending queue for
someone else to decide.

*Code: `canApproveDraw(approverId, payerId, custodianUserId, approverIsManager)` in
`libraries/shared/src/pool.ts`.*

On **approve**:
- a `pool` draw simply starts deducting
- a `pool_reimbursement` claim creates a **Pool payment** leg (custodian → claimant), which
  the custodian pays and the claimant confirms. If the custodian filed the claim themselves,
  no leg is needed (`selfReimbursed`).

On **reject**, the draw never deducts and the reason is recorded.

### Reimbursement progress

An approved claim shows how far its pay-back has got, derived from the claim plus its leg:

| Status | Meaning |
|---|---|
| **To reimburse** | approved, leg not yet paid |
| **Reimbursement sent** | the leg is `initiated` — the custodian has paid, awaiting the claimant's confirmation |
| **Reimbursed** | the leg is `completed`, or the custodian self-reimbursed |

Mobile and web also surface a one-line summary of what is waiting on *you* —
e.g. *"1 payment to confirm · 2 payments to make"*.

*Code: `reimbursementStatus()`, `REIMBURSEMENT_STATUS`, `poolPaymentActionsText()` in
`pool-ui.ts`; `poolPaymentActions()` in `index.ts`.*

---

## 6. Graduated overdraft — the "what if we overspend?" answer

Spending past the pool balance is **allowed with a warning down to 20% of the pool's value,
then paused** until money is added.

```
baseline  B  = the pool's value this cycle (default: opening + confirmed contributions + top-ups)
tolerance T  = floor(B × 20%)
floor        = −T
balance      = opening + confirmed in − approved out     (always derived, never stored)
```

Three zones, shown as a three-segment balance meter:

| Zone | Condition | Meter | Caption |
|---|---|---|---|
| **healthy** | balance > 0 | green | *"₹14,500 left of ₹53,400"* |
| **overdrawn** | balance ≤ 0 but above the floor | amber | *"Overdrawn ₹4,600 · ₹6,080 of overdraft headroom left"* |
| **blocked** | at/below the floor, or latched | red | *"Pool spending is paused — add more than ₹5,000 to resume"* |

### The latch

Reaching the floor **pauses** pre-authorised spending, and it stays paused until the balance
rises **above** `overdraftClearancePercent × B` — default `0`, meaning the whole overdraft
must be repaid *plus more*. A partial top-up therefore cannot unlock an equal-sized spend:
₹500 in does not unlock ₹500 out. Release is automatic once confirmed money lifts the
balance.

Set `overdraftClearancePercent > 0` only if you want to stop **dribbling** (top up ₹500,
spend ₹500, blocked again).

### Pre-authorisation vs recording — the distinction that matters

| Situation | Behaviour |
|---|---|
| *"I'm about to spend from the pool card"* — a pre-authorised `pool` draw | **Refused** past the floor. A limit a single large expense can blow through is not a limit. |
| *"I already paid the electricity bill"* — `alreadyIncurred`, or a reimbursement claim | **Recorded, flagged, custodian notified.** Refusing to record real money that already moved makes the ledger wrong, which is worse than an overdraft. |

So when a draw is refused, the UI offers **"It's already paid — record it anyway"**, which
saves it with a flag (`exceeds_tolerance`, `exceeds_spender_cap`, or `underfunded`) and
alerts the custodian.

### Headroom moves with the baseline

More confirmed money in means a bigger baseline, a bigger tolerance, and more headroom —
so the pool heals itself with no manual unblock step. The UI shows this live rather than
caching it.

### Worked example (a household fund)

```
opening balance                    ₹  8,400
confirmed contributions            ₹ 45,000
──────────────────────────────────────────
baseline  B                        ₹ 53,400
tolerance T = 20% of B             ₹ 10,680
floor                              ₹−10,680   → total spend permitted ₹64,080 (120% of B)

spent so far                       ₹ 58,000
balance                            ₹ −4,600   ⚠ overdrawn, ₹6,080 of headroom left

→ ₹4,000 repair bill   projected −₹8,600    ✅ allowed, warned
→ ₹9,000 repair bill   projected −₹13,600   ⛔ refused (needs ₹2,920 more in the pool)

Dev pays his ₹15,000 → B = ₹68,400, T = ₹13,680, balance +₹10,400 → healthy again
```

---

## 7. Transparency — the pool tab

The pool tab (web) / pool screen (mobile) is the feature that sells recurring funds. It
shows, for the selected cycle:

- **Header**: preset noun + cycle label, e.g. *"Fund · September 2026"*
- **Balance meter** with its one-line caption
- **Totals**: opening · collected · spent · remaining
- **Funding banner** — progress toward a target, for Collections and Budgets
- **Arrears** — who hasn't paid, highlighted
- **Waiting for your approval** — the custodian's draw queue
- **Pool payments** — reimbursement / cycle / leaver legs, with pay and confirm actions
- **Contributions** — the roster with per-entity status chips (*Not paid · Awaiting
  confirmation · Part paid · Confirmed · Waived*) and mark-paid / confirm / reject / waive
  actions
- **Spenders** — spend per spender against their cap (sponsor budgets)
- **Ledger** — every movement in chronological order: who, when, how much, signed
  (money in positive, money out negative), with links to receipts and proofs, flags, and whether the
  entry currently counts toward the balance
- **Cycle history** — past cycles with their closing balances and reconciliations

Actions available to a custodian/admin, by preset:

| Button | When it appears |
|---|---|
| **Add money** | always |
| **Set amounts** | contributor pools |
| **Close \<cycle label\>** | recurring pools |
| **Settle up** / **Finish & report** (sponsor) | event admin, event `active` |

The balance is **always derived**, never stored as a mutable running total. A corrected or
deleted expense therefore self-heals the balance instead of leaving the ledger wrong.

---

## 8. Closing a cycle (recurring pools)

**Close \<Month\>** is *bookkeeping*, not a payment event. The flow:

1. A **preview** reconciles without committing, and shows each entity's carried credit or
   debt.
2. If the cycle closed **short**, the preview asks *"the pool closed ₹6,600 short — who
   covered it?"* (defaulting to the custodian). The web and the phone (TA-105) both let you pick one
   other person or group in the pool; the API also accepts a split. This records
   an `overdraft_cover` contribution so the coverer is credited rather than being charged a
   share of spend they personally financed. **A cycle cannot close with an uncovered
   deficit.**
   The credit goes to whoever this cycle counts: the person, if they're on its list by themselves,
   otherwise their group. So if Family was a group before the pool started and Alice covers, Family
   is credited. If Family was made after a kitty started, Alice is. A "Just me" budget always
   credits whoever is named. The same rule applies when settling up, and the preview matches what is
   saved. *(TA-111, release 1.4.0; verified at `fix/TA-111-group-shortfall-cover`, 2027-01-01.)*
   The same rule covers everything else in the pool: leftover money, money someone holds, loans,
   claims and shared costs. For example, Alice (custodian), Bob and Carol each put in ₹1,000, and
   Alice and Bob are then made Family. With ₹300 left, Alice pays Bob ₹100 and Carol ₹100, whoever
   pays for Family. When a Fund's next month starts, it lists Family as one, so Alice's and Bob's
   credits and any money they hold move to Family.
   *(TA-113, release 1.4.0; verified at `fix/TA-113-count-people-as-listed`, 2027-01-01.)*
3. On confirm, the cycle is closed with a reconciliation snapshot, each entity's net
   position becomes their **opening credit** in the new cycle, the balance carries forward,
   and fresh dues are created: each member's own amount from the cycle just closed, or the
   usual amount for anyone new or set to zero. **Waive** excuses one cycle only, so after one or
   more waived cycles the member is asked for their own amount again.
   *(TA-108, release 1.4.0; verified at `fix/TA-108-waived-dues-amount`, 2027-01-01.)* If members joined or left
   during the month, all its parts count: see section 9.
4. The event stays `active`. **No money moves. No settlement legs.**

Under `carry_forward` (Fund, Treasury) this is the normal path. Under refund policies
(Kitty, Collection) a close settles instead of carrying.

---

## 9. Membership changes

| Pool kind | Behaviour when someone joins or leaves |
|---|---|
| **Fund** (`membershipChangeClosesCycle: true`) | Once money has moved, the current cycle **closes** and the leaver is squared up now through a **Pool payments** *Leaving settlement* — paid to them if they're in credit, paid by them if they owe. Everyone else carries forward into a continuing cycle labelled *"(from \<date\>)"*. In an untouched cycle the roster simply updates — no empty cycles while flatmates trickle in. |
| **Treasury**, **Kitty**, **Collection** | The roster updates; no cycle boundary. Nobody expects a refund mid-stream, and a kitty leaver who already consumed should not be retroactively refunded. In single-cycle pools the roster only ever grows. |
| A member leaving a **group** | Does **not** settle the group. |
| The **custodian** | Cannot leave. A new custodian must be assigned first. |

**Payments left open when someone leaves** (TA-103, release 1.4.0; verified at `fix/TA-103-fund-leaver-payment`, 2026-12-31):

- The leaver can't open the event any more (`requireEventAccess`). They finish their open pool payments (the *Leaving
  settlement*, or a claim or repayment that was still unpaid) from **Unsettled Payments**, in **From events you've left**:
  **I've Paid** when they owe, **Confirm** or **Reject** once the other side has marked it paid.
- `GET /api/settlements/leaving-payments` returns only the caller's own open pool payments from events they can't open:
  event name, both names, amount and status. Paying, confirming and rejecting use the usual routes, which allow only the
  payer or payee.
- Those still in the event see the leaver's name, not "Member": the ledger returns `formerMembers` (id and display name
  only, never the email) and pool payments carry `fromName` / `toName`. Without a display name it's "Former member".
- An open payment still stops the event from becoming settled. The leaver gets no email about it, and an admin has no way
  to close it for a leaver who never responds.

**Dues after a mid-month change** (TA-112, release 1.4.0; verified at `fix/TA-112-keep-own-amounts`, 2027-01-01):

- The rest of the month asks nobody for dues. The organizer can still ask with **Set amounts**.
- Next month, members who stayed are asked for their own amount: the latest one set in any part of the month, waived or
  not. This holds however many people join or leave. If the latest amount is zero, they get the usual amount.
- New members get the usual amount. So does someone who leaves and comes back in the same month.
- Before 1.4.0 everyone got the usual amount, or no dues if the pool had none. Months already opened that way aren't
  corrected; the organizer can fix them with **Set amounts**.

*Read in code at `8f4660a`, 30 Dec 2026, not tried in a running app:*

- **No proration.** Everything spent in the cycle is shared by agreed amounts, however late in the month someone leaves.
- If an expense, top-up or hand-over is still waiting, a Fund only updates the roster and squares nobody up.

---

## 10. Settling up — the final reconcile

**Settle up** (contributor pools) / **Finish & report** (sponsor budgets):

1. The pool is reconciled for **dissolution** — always settle, never carry.
2. Each entity's net position is computed as
   `opening + contributed − fairShare + cover`.
3. **Fair shares are weighted by agreed commitment, not by what was actually paid.** A
   member who paid nothing still bears their full share and correctly ends up owing. (Weighting
   by what was paid would let a non-payer escape their share — this was changed during
   implementation precisely because of that.)
4. The custodian is debited for the cash they are holding, so the balances sum to zero.
5. Those net positions become `Balance[]` — identical semantics to peer-to-peer balances —
   and, merged with any peer-to-peer expense balances in a hybrid event, are fed into the
   **existing** greedy settlement engine.
6. From there the event follows the normal lifecycle: `review → payment → settled → closed`,
   with the existing pay/confirm/proof/audit machinery.

> No new settlement algorithm. No new payment rails. No new payment UI.

**Sponsor budgets** are the exception worth stating plainly: there is no inter-participant
settlement. Nobody owes anyone; the unspent budget stays with the sponsor; the event goes to
settled with a final report (*budgeted ₹8,00,000, spent ₹7,42,300, unspent ₹57,700*).

---

## 11. Refusal messages the user will see

| Code | Message |
|---|---|
| `POOL_OVERDRAFT_BLOCKED` | *"This would go past the overdraft limit. Add at least ₹X to the pool to allow it."* — or, if latched: *"Spending is paused until the overdraft is repaid. Add more than ₹X to resume."* |
| `POOL_INSUFFICIENT_FUNDS` | *"Not enough money in the pool. Add at least ₹X first."* |
| `POOL_UNDERFUNDED` | *"The collection hasn't reached its target yet (₹X still to collect)."* |
| `POOL_SPENDER_CAP` | *"This would take you over your spending limit for this pool."* |
| `POOL_RECEIPT_REQUIRED` | *"Attach a receipt to record this."* |
| `POOL_SELF_APPROVAL` | *"You can't approve your own expense. Ask the custodian or another admin."* |
| `POOL_PENDING_DRAWS` | *"Approve or reject pending pool expenses before settling up"* |

The first five are refusals of a **draw**; all but `POOL_RECEIPT_REQUIRED` offer
**"It's already paid — record it anyway"**. `POOL_SELF_APPROVAL` and `POOL_PENDING_DRAWS`
are refusals of an **action**, and are not overridable.

*Code: `describePoolRefusal()` / `canRecordAnyway()` in `libraries/shared/src/pool-ui.ts`.*

---

## 12. What pooling deliberately does **not** do

- **No automatic cycle closing.** A custodian or admin closes cycles; there is no scheduler.
- **No email or push notifications** for pool events — in-app and WebSocket only.
- **No Pro gating of individual pool rules.** Creating a "Several of us" pool needs Pro (§2), but
  no rule inside a pool does. Consumption-weighted deficits were considered as a Pro
  differentiator and left open as a product decision.
- **No separate pool ledger.** It is the same expense collection with a funding dimension.

---

## 12a. Phase 2 — handing cash around, and paying lenders back

Phase 1 assumed the custodian held all the money. In practice they hand cash to the people
doing the spending, and sometimes someone lends the pool money. Phase 2 records both.

| Action | What it is | Effect on the balance |
|---|---|---|
| **Advance** | The custodian hands cash to a spender so they can spend it | **None.** The pool still has the money; it has just moved from the custodian to a spender |
| **Return** | A holder hands unspent cash back to the custodian | None |
| **Repayment** | The custodian pays a lender back **early**, before the cycle closes | Lowers what the pool still owes that lender |

Each one is recorded, then **the receiver confirms it** — or says it never arrived. The
recorder can cancel while waiting. Proof photos or PDFs are optional, and every step is in the
audit trail. It is the same two-sided pattern as contributions and settlement payments, which
is why it needed no new UI vocabulary.

**"See who holds what."** The pool tab shows the remaining money split between *with the
custodian* and *with spenders*. It is always derived from confirmed advances and returns, so
it cannot drift.

**One settle-up, not several.** At the end, advances, returns, early repayments, refunds and
unpaid claims are **netted into one final set of payments**. Without this you would settle the
pool, then settle the advances, then chase the repayments.

## 12b. Phase 3 — who can spend, and who approves

**Spenders.** A pool is either open to everyone in the event, or restricted to a **named
list**. Sponsor Budgets are always a list. The **Spenders** tab shows every spender, what they
have spent against any cap, and what they are currently holding.

**Approvers.** You can now name people as **approvers** — they check spends and claims without
being the custodian or an event admin. Useful when the person holding the money is not the
person who should be signing things off.

The self-approval rule still applies to everyone, approvers included: **nobody approves their
own spend**, except the custodian, because it is their money.

**Expenses in another currency.** Pay for dinner in dollars on a rupee trip: enter what you
actually paid, and Traxettle converts it to the event's currency and shows **both** amounts.

This is a **Pro** feature gated on the **organiser** — so if the person who created the event
has Pro, *everyone in that event can use it*. Rates come from **ExchangeRate-API**, credited
wherever they are shown.

## 13. Settle-up safety rails

Two refusals exist specifically so an event cannot be settled with pool money unaccounted
for:

1. **Pending draws block settle-up.** `POOL_PENDING_DRAWS` — *"Approve or reject pending pool
   expenses before settling up"*. An undecided draw has no agreed effect on the balance, so
   reconciling around it would be arbitrary.
2. **Approved claims are given their leg before reconciling.** At dissolution the service
   walks every approved `pool_reimbursement` that is not `selfReimbursed` and creates its leg
   if missing — *"settling with an approved claim that has no leg would close the event
   without paying the claimant back."*

A claim can also reference a leg that no longer exists (data written before an edit replaced
`poolDraw` kept the removed leg's id), so leg existence is **checked in Firestore**, not
inferred from the presence of `settlementId`.

---

**Sources:** `libraries/shared/src/pool.ts`, `pool-math.ts`, `pool-ui.ts` ·
`apps/api/src/services/pool.service.ts` · `apps/api/src/routes/pools.ts` ·
`apps/api/src/validation/pool.schemas.ts` ·
`apps/web/src/components/pool/*` · `apps/mobile/src/screens/PoolScreen.tsx` ·
`apps/mobile/src/components/pool/PoolViews.tsx` ·
`traxettle-app/docs/utility/MONEY_POOLING_DESIGN.md` ·
`traxettle-app/docs/runbook/MONEY_POOLING_TESTING.md`
