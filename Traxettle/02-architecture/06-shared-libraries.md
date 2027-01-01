# Shared Libraries

Two packages under `libraries/`. Both are consumed from their **built `dist/`**, which has a
practical consequence worth stating up front:

```bash
# After ANY change to libraries/shared or libraries/ui, rebuild or the apps use stale code:
node common/scripts/install-run-rush.js build --to @traxettle/shared --to @traxettle/ui
```

Forgetting this is the most common source of *"I changed the type / the maths and nothing
happened"*.

---

## `@traxettle/shared` — `libraries/shared`

Types, enums, DTOs and **pure money, pool and household maths**. No I/O, no React, no platform APIs — which
is why the API, the web app and the mobile app can all depend on it.

| File | Lines | Contents |
|---|---|---|
| `src/index.ts` | ~700 | Core domain types, DTOs, enums, `ApiResponse`, `Balance`, `Settlement`, `isPoolSideLeg()`, `poolPaymentActions()`, `hasActivePro()`, `PaymentProvider`. Re-exports the pool modules, `currencies` and `expense-visibility` |
| `src/currencies.ts` | — | **Every ISO 4217 currency** (TA-16): `CURRENCIES`, `CurrencyInfo`, `POPULAR_CURRENCIES` (the 7 quick picks), `isCurrencyCode()`, `currencyName()`, `currencyLabel()`, `currenciesPopularFirst()`, `searchCurrencies()` |
| `src/pool.ts` | 512 | Pool types, `POOL_PRESETS`, `POOL_PRESET_LABELS`, `buildPoolConfig`, funding-model helpers, `entityKey`/`parseEntityKey`, `currencyExponent`/`toMinor`/`fromMinor` |
| `src/pool-math.ts` | 531 | `allocateMinor`, `computeCycleTotals`, `computeArrears`, `computeFundingState`, `computeOverdraftState`, `nextOverdraftLatch`, `evaluateDraw`, `reconcileCycle`, `splitForMembershipChange` |
| `src/pool-ui.ts` | 270 | Presentation helpers shared by both clients: formatting, refusal copy, receipt rule, meter geometry, the create-event funding choice |
| `src/expense-visibility.ts` | — | Who may see which expense — the private-expense and "paid on behalf of" visibility rule, shared so the API and both clients agree |
| `src/group-copy.ts` | — | `groupCopies()`: which groups from other events can be copied into an event, and what the form starts with; `groupCopyNotes()`: who was left out and why (TA-110) |
| `src/household.ts` | ~205 | **Household tracker types** (TA-45): entries, schedules, monthly totals, settings, `HOUSEHOLD_CATEGORIES`; the `/api/households` contracts, limits and access helpers (TA-46). See [Household tracker](#household-tracker-ta-45) |
| `src/household-dates.ts` | ~160 | Calendar rules: today in a time zone, month keys, intervals and their labels (TA-97), the dates a schedule falls on |
| `src/household-math.ts` | ~155 | Monthly totals, balances with carry-over, after bills due, savings, what is free to spend (TA-78) |
| `src/household-calculator.ts` | ~150 | Recommended monthly amount, what of it to set aside (TA-78) and the 12-month check |
| `src/household-help.ts` | ~85 | What Help says about households, for web and mobile (TA-54) |
| `src/household-costs.ts` | ~185 | The calculator's list of costs (TA-51): checks, figures, the household's kept costs (TA-95), and what each person is trying out |
| `src/passwordRules.ts` | 8 | `isStrongPassword`, `PASSWORD_RULE_MESSAGE` |

Tests (`src/__tests__/`): `index.test.ts` (615, with a snapshot), `pool.test.ts` (156),
`pool-math.test.ts` (**700**, including randomised invariant checks), `pool-ui.test.ts` (183), and
`household-{dates,math,calculator,costs}.test.ts` (every formula and worked example in the design, plus random
ledgers checked against a full recount).

```bash
cd libraries/shared && npm test          # 100% coverage target
cd libraries/shared && npm run build     # tsc → dist/
cd libraries/shared && npm run dev       # tsc --watch
```

### What belongs here

✅ A type used by more than one package · a pure calculation both the API and a client must
agree on · an enum or constant list · user-facing copy derived from structured data
(like a pool refusal message).

❌ Anything that touches Firestore, `fetch`, React, `react-native`, `AsyncStorage`,
`localStorage` or `process.env`.

The guiding rule stated in `pool-math.ts`: *"No I/O. Shared by the API (authoritative) and
the clients (rendering the balance meter), so both always agree."*

### Exported symbol groups

| Group | Symbols |
|---|---|
| Users | `User`, `UserPreferences`, `UserProfile`, `UserPaymentMethod`, `PaymentMethodType`, `PlanTier`, `EntitlementStatus`, `EntitlementSource`, `UserCapabilities`, **`hasActivePro()`** |
| Events | `Event`, `EventParticipant`, `SettlementApproval`, `CreateEventDto`, `UpdateEventDto`, `ParticipantDto`, `EventType`, `EventStatus` |
| Groups | `Group`, `CreateGroupDto`, `UpdateGroupDto`, `UserRole` |
| Expenses | `Expense`, `ExpenseSplit`, `SplitEntity`, `OnBehalfOfEntry`, `CreateExpenseDto`, `UpdateExpenseDto`, `ExpenseType`, `SplitType` |
| Settlement | `Balance`, `Settlement`, `SettlementKind`, `isPoolSideLeg`, **`poolPaymentActions()`**, `SettlementAuditEntry`, `SettlementPlan`, `CreateSettlementDto`, `SettlementStatus` |
| Invitations | `Invitation`, `CreateInvitationDto`, `InvitationStatus` |
| Currency / FX | `CURRENCIES`, `CurrencyInfo`, `POPULAR_CURRENCIES`, `PopularCurrency`, `isCurrencyCode`, `currencyName`, `currencyLabel`, `currenciesPopularFirst`, `searchCurrencies`, `FxRate`, `FxRateMode`, `PaymentProvider`. ⚠️ `SUPPORTED_CURRENCIES` / `SupportedCurrency` are **deprecated** aliases of the popular list — an event may use **any** ISO 4217 code |
| Payments | `PaymentIntent`, `PaymentResult`, `UPIData`, `CardData`, `PaymentMethod`, `PaymentStatus` |
| Notifications | `Notification`, `NotificationData`, `NotificationType` |
| API | `ApiResponse`, `PaginatedResponse`, `TokenPair`, `ValidationError`, `LoginRequest`, `RegisterRequest` |
| Pool — config | `EventFundingModel`, `ExpenseFundingSource`, `PoolConfig`, `CreatePoolConfigDto`, `PoolPreset`, `PoolFunderMode`, `PoolCycleMode`, `PoolRecurrence`, `PoolSurplusPolicy`, `PoolDeficitPolicy`, `PoolOverdraftPolicy`, `PoolOverdraftBaseline`, `PoolExpenseApprovalMode`, `POOL_PRESETS`, `POOL_PRESET_LABELS`, `buildPoolConfig`, `DEFAULT_FUNDING_MODEL`, `DEFAULT_FUNDING_SOURCE` |
| Pool — ledger | `PoolCycle`, `PoolCycleStatus`, `PoolCycleCloseReason`, `PoolContribution`, `PoolContributionKind`, `PoolContributionStatus`, `PoolAuditEntry`, `PoolAuditAction`, `PoolDrawState`, `PoolDrawStatus`, `PoolExpenseFlag`, `PoolLedger`, `PoolLedgerEntry`, `PoolSpenderSummary`, `PoolEntityRef`, `PoolEntityShare`, `PoolShareBasis`, `PoolReconciliation` |
| Pool — derived | `PoolCycleTotals`, `PoolOverdraftState`, `PoolBalanceZone`, `PoolFundingState`, `PoolArrear`, `PoolCycleSummary`, `PoolRefusalCode`, `PoolRefusalDetails` |
| Pool — maths | `allocateMinor`, `AllocationWeight`, `ContributionLike`, `DrawLike`, `computeCycleTotals`, `computeArrears`, `computeFundingState`, `computeOverdraftState`, `nextOverdraftLatch`, `evaluateDraw`, `DrawDecision`, `reconcileCycle`, `ReconcileInput`, `ReconcileResult`, `splitForMembershipChange` |
| Pool — money | `currencyExponent`, `toMinor`, `fromMinor`, `entityKey`, `parseEntityKey`, `resolveFundingModel`, `resolveFundingSource`, `isPoolFundedEvent`, `isPoolFundedExpense`, `allowedFundingSources`, **`canApproveDraw()`** |
| Pool — UI | `CURRENCY_SYMBOLS`, `currencySymbol`, `formatMinor`, `POOL_NOUN`, `poolNoun`, `ZONE_TONE`, `CONTRIBUTION_STATUS`, `describePoolRefusal`, `canRecordAnyway`, `toPoolError`, `poolErrorText`, `PoolErrorInfo`, `isReceiptRequired`, `meterGeometry`, `meterCaption`, `FundingKind`, `FunderChoice`, `FundingChoice`, `DEFAULT_FUNDING_CHOICE`, `CONTRIBUTOR_PRESETS`, `withPreset`, `needsTarget`, `validateFundingChoice`, `buildFundingPayload`, **`poolPaymentActionsText()`**, **`ReimbursementStatus`**, **`REIMBURSEMENT_STATUS`**, **`reimbursementStatus()`**, **`CONTRIBUTOR_POOLS_IN_PRODUCTION`**, **`contributorPoolsAvailable()`**, **`choosePool()`** |
| Household API (TA-46) | `Household`, `HouseholdRole`, `CreateHouseholdDto`, `UpdateHouseholdSettingsDto`, `HouseholdAmountChange`, `HouseholdBudgetChange` (TA-78), `HouseholdDetails`, `HouseholdMonth`, `SaveHouseholdEntryDto` (TA-47), `SaveHouseholdScheduleDto`, `PayHouseholdEntryDto`, `HOUSEHOLD_SCHEDULE_MAX_MONTHS_BACK` (TA-48), **`isHousehold()`**, `isArchivedHousehold()` (TA-49), **`canSeeHouseholdIncome()`** (use it for savings too), `HOUSEHOLD_MAX_PER_CREATOR`, `HOUSEHOLD_MAX_AMOUNT_MINOR` |
| Household (TA-45) | Types: `HouseholdEntry`, `HouseholdSchedule`, `HouseholdMonthTotals`, `HouseholdBalances`, `HouseholdSettings`, `HouseholdCost`, `HouseholdPlan`, `HouseholdForecast`. Dates: `todayInTimeZone`, `isTimeZone`, `isCalendarDate`, `isMonthKey`, `monthKeyOf`, `addMonths`, `monthEndDate`, `needsSchedule`. Schedules: `scheduleDatesBetween`, `nextScheduleDate`, `catchUpSchedule`, `scheduleEntryId`, `scheduleEntryStatus`, `scheduleIsInfrequent`, `isInfrequent`. Ledger: `entryEffect`, `computeMonthTotals`, `rebuildMonthTotals`, `computeBalances`, `computeAfterBillsDue`, `emergencyShortfall`, `amountForMonth`, `computeSavings`, `budgetSetAsideForMonth`, `computeBudgetFigures` (TA-78). Calculator: `computeHouseholdPlan`, `computeSetAside` (TA-78), `forecastHousehold`, `yearlyCost`, `monthlyShare` (TA-97), `HOUSEHOLD_DEFAULT_BUFFER_PERCENT`. Calculator costs (TA-51): `calculateHousehold`, `costProblem`, `householdCalculatorDrafts`. Kept costs (TA-95): `HouseholdSavedCost`, `SaveHouseholdCostDto`, `HOUSEHOLD_MAX_COSTS`, `calculatorCosts`, `costToSend`, `withCost`, `scheduleDateFrom`. Intervals (TA-97): `householdInterval`, `householdFrequencyOf`, `householdFrequencyLabel`, `householdTimesPerYear`, `isCostFrequency`, `isScheduleFrequency`, `isCustomFrequency`, `householdIntervalCounts`, `withIntervalUnit`, `HOUSEHOLD_FREQUENCY_LABELS`, `HOUSEHOLD_MAX_INTERVAL` |
| Password | `isStrongPassword`, `PASSWORD_RULE_MESSAGE` |

### Household tracker (TA-45)

The rules for the free household ledger (Epic TA-44). The API can create, list and
configure households, keep their entries and monthly totals, run their schedules, and archive and delete them (TA-46 to TA-49,
[API reference](02-api-reference.md)). The screens are TA-50 onwards.
`Event.type` includes `'household'`, but `CreateEventDto` and `UpdateEventDto` don't. It has nothing to do with the Pro **Fund** pool, whose preset key is also `household`.

| Rule | How it works |
|---|---|
| Months | Each month's totals are recalculated from its entries (`computeMonthTotals`), never adjusted. A balance is the sum of `poolChangeMinor` / `emergencyChangeMinor` over the months, so carry-over is automatic |
| Budget used | Everyday pool spending only. `budgetUsedMinor + infrequentSpendingMinor + emergencySpendingMinor = spendingMinor`; an infrequent cost paid from the emergency fund counts as emergency spending, so it isn't taken off twice |
| Refunds | Money in that lowers spending in its category, fund and need. A refund of an infrequent cost needs `infrequent` set too |
| After bills due | Current pool balance, less due pool expenses up to this month, less schedule dates from `nextDate` to month end. Each date is counted once whether or not the catch-up has run, as long as `nextDate` and the entries are saved together |
| Schedule dates | Counted from `startDate` every time, so the 31st returns after a short month. Changing a schedule's day or frequency therefore means setting a new `startDate` |
| "Less than once a month" | Every interval longer than 31 days or a month: quarterly, 5 weeks, 4 years. A one-off isn't, unless the person sets `infrequent` on it. Use `scheduleIsInfrequent(schedule)` for the entries a schedule creates |
| Bad data | Throws rather than showing a wrong figure: amounts that aren't whole minor units, anything but a correction at 0 or less, and invalid dates or months. Validate input first with `isCalendarDate`, `isMonthKey` and `isTimeZone` (which refuses offsets such as `+05:30`) |
| Calculator | The rounding step comes from the exact monthly cost. The buffer is added after rounding, and rounded up only where the currency has no smaller unit (yen) |
| Set aside (TA-78) | `calculateHousehold().setAsideMinor`: the recommended amount less the one without costs that come less than once a month, but never less than a twelfth of their year with the buffer (rounding can hide a small one). The same whatever amount is chosen, up to all of it. Free to spend = budget − budget used − set aside (`computeBudgetFigures`) |
| 12-month check | Twelve whole months from `startMonth`. Costs with a `nextDueDate` land in the months they fall due. Costs without one are spread evenly, whatever their interval (TA-97). With `today` in a month before `startMonth`, the dated bills until then come off the balance first |
| Whose costs show (TA-95) | `calculatorCosts(household, draft, shared)`. `shared` (an admin, household not archived): the household's, and changes are saved. Otherwise the household's until the person changes something; from then on their own copy (`draft.costs`), in memory only |
| Scheduled costs (TA-97) | A cost is scheduled exactly when it has a `nextDueDate`. `costProblem` asks for the date only then. The API makes, changes and stops the schedule with the cost, so there is no separate save |
| Calculator and income (TA-51) | It uses only the pool balance and the money put in this month, which every member sees anyway. Keep income and savings out of it |

---

## `@traxettle/ui` — `libraries/ui`

Styled-components primitives and the theme system. **Web only** — React 19 + `react-dom` +
`styled-components` are peer dependencies, so the mobile app does not consume it (mobile uses
`styled-components/native` with its own `theme.ts`).

| Path | Export |
|---|---|
| `src/components/Button.tsx` | `Button` — `$variant` (primary/secondary/outline/danger), `$size` |
| `src/components/Input.tsx` | `Input` |
| `src/components/TextArea.tsx` | `TextArea` |
| `src/components/Select.tsx` | `Select` |
| `src/components/Card.tsx` | `Card`, `CardTitle` |
| `src/components/Modal.tsx` | `Modal` — takes `dataTestId`; used for every confirmation (there are no browser `alert`/`confirm` calls anywhere in the web app) |
| `src/components/Badge.tsx` | `Badge` — status/tone colours shared by dashboard tiles and the event detail page |
| `src/components/Tabs.tsx` | `Tab`, `TabList`, `TabPanel`. Tabs that don't fit scroll inside `TabList`, never the page; padding is smaller up to 480 px (TA-79) |
| `src/components/EmptyState.tsx` | `EmptyState` |
| `src/components/AppShell.tsx` | `AppShell` layout frame |
| `src/theme/themes.ts` | Five themes: **light, dark, ocean, forest, midnight** |
| `src/theme/ThemeProvider.tsx` | `TraxettleThemeProvider`, `useTraxettleTheme`. First renders `defaultTheme` (the web layout passes the `traxettle.theme` cookie), then applies the saved theme: the cookie, else `localStorage`. Saves to both, so the server knows it next time (TA-80) |
| `src/toast/ToastProvider.tsx` | `ToastProvider` + the toast hook — all success/error feedback |
| `src/types/styled.d.ts` | Theme type augmentation |

```bash
cd libraries/ui && npm run build   # tsc → dist/
cd libraries/ui && npm test        # jest + @testing-library/react
```

Tested with `@testing-library/react` 16 and `jest-dom` 6. Coverage thresholds apply
(`npm run test:coverage`).

---

## Dependency graph

```
@traxettle/shared  ──►  @traxettle/api
                   ──►  @traxettle/web  ◄──  @traxettle/ui
                   ──►  @traxettle/mobile
```

`@traxettle/shared` depends on nothing in the monorepo. `@traxettle/ui` depends on nothing in
the monorepo either (it is pure React + styled-components). There are no cycles.

Rush resolves these as `workspace:^1.0.0` dependencies.

---

**Household section verified at:** branch `feat/TA-49-household-delete-archive`, 2026-12-23; the kept costs at `feat/TA-97-scheduled-costs`, 2026-12-27; the set-aside row at `feat/TA-78-household-free-to-spend`, 2026-12-24.

**Sources:** `libraries/shared/src/**` · `libraries/shared/package.json` ·
`libraries/ui/src/**` · `libraries/ui/package.json` · `rush.json` ·
`.github/workflows/ci.yml`
