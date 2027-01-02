# Household Tracker — Functional

A free, shared record of one household's money: what it sets aside at home, what it spends, and what is left.
On web, iOS and Android. Epic [TA-44](https://vkarkhanis.atlassian.net/browse/TA-44), release 1.

> **Live in production since 2026-12-29** on the web, Android 1.3.1 and iOS 1.3.1.
> `HOUSEHOLD_TRACKER_ENABLED` is on ([Environments](../03-operations/00-environments.md)). Never run a production API from
> before this release: it would list households as ordinary events.

## 1. What it is, and what it isn't

- **It never works out who owes whom.** For fair shares and settling up, people use an event or a pool.
- **It isn't the Pro "Fund" pool**, whose internal preset key is also `household` ([Pooling](04-money-pooling-functional.md)).
- **It moves no money** and connects to no bank. People type everything in.
- **It is free.** Nothing in the Pro lists, the paywall or the store text may suggest otherwise.

## 2. Rules people meet

| Topic | Rule |
|---|---|
| How many | 3 per creator, archived ones included. Joining others' is unlimited. They don't count towards the free plan's 3 events |
| Currency | Chosen when creating it, then fixed |
| Members | Invited by email as a member or an admin. If the invited email address isn't confirmed, the person is asked to confirm it, unless they open the emailed invitation link. The creator can't leave or be removed |
| Who sees what | Everyone: balances, entries, receipts, bills due. **Income and savings: admins only**, unless an admin shows them to all. Only admins change settings or someone else's entry |
| Income and savings | Savings = monthly income + extra income − spending. Income is used only for this and never changes the balance. Someone who invests part of a salary adds only the rest as a *Contribution* and enters the full salary as income; investments entered as expenses would count as spending. There is one income figure per household, so two earners add theirs together. Since TA-98 (release 1.4.0) web and phone both say **Monthly income** and **Savings**, the income setting asks for the household's full take-home pay, and *Money in* says what to leave out while its reason is *Contribution*. Before 1.4.0 the web says **Income** and **Saved** |
| Months | What is left carries over, also when it is below zero |
| Schedules | A future date or a repeat: the usual intervals, or every 1–31 days (not every day), 1–52 weeks, 1–12 months or 1–10 years (TA-97). Due expenses wait under **Bills due** until paid or skipped, unless *Paid automatically*; money in waits under **Money to confirm**. Nothing runs in the background and nobody is reminded. Skipping can't be undone |
| Emergency fund | Kept apart from the balance; can't go below zero |
| Calculator | Recommends a monthly amount, with a 10% buffer unless changed. The **12-month check** shows the first month that would end below zero. **The costs are kept with the household** (TA-95): everyone sees them, and only an admin changes them, one at a time or all at once. A member, or anyone in an archived household, can try changes that stay on their device until a reload or the app closes. Each cost shows its **monthly share**. **Scheduled** (TA-97) asks for the next due date and makes the cost's schedule when it is saved; without it no date is asked, and the cost only counts towards the budget. Cost and schedule stay in step both ways; unticking or removing stops the schedule, and bills already there stay. Daily costs can't be scheduled. Changing costs never changes the budget: the calculator says when the two differ. A category is optional. The check starts from the current month, or from the next one once a *Contribution* was added this month, unless **First time in** is changed (checked at `8f4660a`) |
| Budget card | **Free to spend**, and **Set aside for less frequent bills**: the part kept for costs that come less than once a month. Free to spend = budget − budget used − set aside. It doesn't use the balance, so adding money to the household doesn't change it; raising the budget does. Since TA-94 (release 1.4.0) web and phone say so under the figure (*Based on your monthly budget, not your balance.*), and so does Help. A budget typed in Settings sets nothing aside: the card then shows only what is left, without Free to spend |
| Archive | Readable, not changeable; schedules pause until an admin reopens it |
| Delete | Removes entries, schedules, settings, invitations and receipts for everyone |
| Deleting an account | Deletes households only that person is in. Shared ones keep their entries, by "Deleted user", and another member becomes admin if needed |

Planned for release 2: pie chart and 12-month trends, export, email reminders.

## 3. Help and the release switch

Both Help screens explain households from one text, `householdHelp()` in `libraries/shared/src/household-help.ts`
(TA-54). It answers "My salary has arrived. What do I enter?", and the same file holds the two income and
contribution hints (TA-98) and the line under Free to spend (TA-94), so web and phone can't drift apart. **They show Help's section only when the API offers households**, the same
answer that shows **New Household**, so nothing is advertised while the switch is off. If the switch is turned off
later, members of existing households lose that section but nothing else.

## 4. Personal data

Income, balances and spending count as *Other financial info* in both stores. The questions and answers for both
consoles are in `traxettle-app/docs/runbook/STORE_PRIVACY_ANSWERS.md`. Change that page, the privacy policy
(`apps/web/public/privacy.html`) and the store forms together.

---

**Sources:** `libraries/shared/src/household*.ts` · `apps/api/src/services/household*.ts` ·
`apps/web/src/components/household/` · `traxettle-app/docs/proposal/household-tracker/` ·
`traxettle-app/docs/app/Functional.md` §17
**Verified at:** branch `chore/TA-54-household-release-prep`, 2026-12-24; the calculator row at `feat/TA-97-scheduled-costs`, 2026-12-27; income, savings and Help at
`fix/TA-98-household-salary-wording`, 2026-12-31; the Budget card at `fix/TA-94-free-to-spend-wording`, 2027-01-02.
