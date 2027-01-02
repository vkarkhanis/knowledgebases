# Mobile App — Code Map

`apps/mobile` · `@traxettle/mobile` v**1.2.5** in production (iOS build `2612100357`, Android build `48`, live 2026-12-16) ·
React Native **0.88.1** / **Expo SDK ~58.0.26**
/ React **19.3.0** · React Navigation 6 (native stack) · styled-components 6 ·
Firebase JS SDK 10 (auth only) · `react-native-purchases` **^11.0.5** (RevenueCat).

> **Toolchain:** Expo 58 requires **Xcode 27 / the iOS 27 SDK**, which App Store uploads
> require from **April 2027**. An Expo 54 app cannot be built with the iOS 27 SDK, so the
> migration is phased. See
> [`../03-operations/04-build-and-release.md`](../03-operations/04-build-and-release.md)
> § Toolchain, and the repo runbook `traxettle-app/docs/runbook/XCODE_27_AND_MACOS_27.md`.
>
> The **Razorpay SDK has been removed** along with its dormant checkout.

```bash
cd apps/mobile
npm start                 # expo start (Metro :8081)
npm run ios               # expo run:ios      — builds & launches the iOS simulator
npm run android           # expo run:android  — builds & launches the Android emulator
npm run typecheck         # tsc --noEmit
npm test                  # jest
npm run prebuild:ios      # expo prebuild --platform ios --clean
npm run prebuild:android  # expo prebuild --platform android --clean

npm run version:show      # bash scripts/version.sh status
npm run version:bump      # start a release (patch | minor | major | x.y.z)
npm run build:ios:testflight      # archive locally with Xcode + upload
npm run build:android:production  # signed .aab
```

> Run the app on a simulator against the **deployed staging API** with
> `bash scripts/local-dev/06_staging_mobile.sh ios|android` from the repo root.

Identity: bundle id / package `com.traxettle.app`; URL scheme `com.traxettle.app`;
EAS project `c54ee544-0b20-4d5a-b8d3-873f4df16602`; owner `vkarkhanis`.
Native projects (`ios/`, `android/`) are committed, so `expo run:*` works without a prebuild.

---

## 1. Navigation

`src/App.tsx` composes three navigators selected by auth state
(`user`, `loading`, `pinSetupRequired`, `sessionLocked`):

| Stack | Screens |
|---|---|
| **Auth** | `Login`, `Register`, `ForgotPassword` |
| **Lock** | `SetupPin`, `Unlock` — gates the app behind a PIN / biometric when enabled |
| **Main** | `Dashboard` · `EventDetail` · **`Pool`** · `CreateEvent` · `CreateExpense` · `EditExpense` · `Profile` · `Invitations` · `ProUpgrade` · `AllEvents` · `ClosedEvents` · `Help` · `Analytics` · `UnsettledPayments` · `Household` · `CreateHousehold` · `HouseholdEntry` · `HouseholdSchedules` · `HouseholdSettings` |

`CreateEvent`, `CreateExpense`, `EditExpense` and `ProUpgrade` present as `card` on iOS and
`modal` on Android. The `Pool` screen takes its title from
`route.params.title` (the preset noun), defaulting to `"Pool"`.

## 2. Screens → files

| Screen | File | Notes |
|---|---|---|
| Login / Register / ForgotPassword | `screens/{Login,Register,ForgotPassword}Screen.tsx` | Email+password, Google (native sign-in), email-link; password visibility toggle |
| SetupPin / Unlock | `screens/{SetupPin,Unlock}Screen.tsx` | `expo-local-authentication` + `expo-secure-store` |
| Dashboard | `screens/DashboardScreen.tsx` | Event list, pull-to-refresh, status + FX badges, pool status on tiles |
| AllEvents | `screens/AllEventsScreen.tsx` | Full list beyond the dashboard's slice |
| EventDetail | `screens/EventDetailScreen.tsx` | Summary cards, expense list, settlement cards with dual currency and pay/confirm, groups. **`event-detail-pool-card`** opens the Pool screen; **`event-detail-settle-pool`** routes settle-up there. **Upload Proof Screenshot** (`event-detail-mark-paid-upload-proof`) uploads through `/api/settlements/:id/upload-proof` and only then attaches the returned address; a failed upload attaches nothing. Tested by `screens/EventDetailScreen.proof.test.tsx` (TA-99) |
| AddPool | `screens/AddPoolScreen.tsx` | Adds a pool to an existing event (TA-107). Opened from `event-detail-add-pool` on EventDetail. Uses `FundingStepView` with `addingToEvent`; on success it is **replaced** by Pool, so Back leads to the event. Test ids: `add-pool-note`, `add-pool-submit`. Verified at `feat/TA-107-add-pool-to-event`, 2027-01-01 |
| **Pool** | `screens/PoolScreen.tsx` | **580 lines.** Test ids: `pool-summary`, `pool-title`, `pool-arrears`, `pool-add-money`, `pool-set-amounts`, `pool-close-cycle`, `pool-settle-up` (labelled *"Finish & report"* for sponsors), `pool-pending-approvals`, `pool-payments`, `pool-contributions`, `pool-spender-permissions`, `pool-spenders`, `pool-ledger`, `pool-cycles`, `pool-add-expense` (FAB); a link per receipt or proof (TA-100): `approval-file-<id>-<index>` in the approval list, `ledger-file-<id>-<index>` in Activity; spenders and limits (TA-105): `spender-<userId>`, `spender-group-<groupId>`, `spender-limit-<id>`, then `limit-input`, `limit-submit`, `limit-remove`; who covered a shortfall (TA-105): `reconcile-cover`, `cover-<entityKey>` (e.g. `cover-user:<userId>`), `reconcile-updating` while the figures are worked out again Its pop-ups share one `Sheet`, which moves up for the keyboard (`KeyboardAvoidingView`, TA-105); before 1.4.0 the iPhone keyboard hid the amount and Save. |
| CreateEvent | `screens/CreateEventScreen.tsx` | Event form incl. the funding choice and Pro-gated FX fields |
| CreateExpense / EditExpense | `screens/{CreateExpense,EditExpense}Screen.tsx` | Entity selection, split calculation, on-behalf-of, **Paid with**, *Take photo / Choose photo* receipts. **Edit Expense shows its form only once the expense, the participants and the groups have all loaded** (TA-35); otherwise `edit-expense-load-error` with `edit-expense-retry` and `edit-expense-go-back`. Don't let participants or groups fail quietly: whoever is missing drops out of the split, and saving shares the cost among the rest. The profile and the event may fail; they only add extras. Tested by `screens/EditExpenseScreen.test.tsx`. Verified at `fix/TA-35-edit-expense-load-error@5f5bf56`, 2027-01-02 |
| Profile | `screens/ProfileScreen.tsx` | Profile, payment methods, theme, local security, environment badge (see `utils/backendLabel.ts`), the hidden 7-tap trigger |
| Invitations | `screens/InvitationsScreen.tsx` | Accept / decline. A household (`eventType: 'household'`, sent since TA-50) says so and opens once accepted |
| ClosedEvents | `screens/ClosedEventsScreen.tsx` | History (latest 5) + email last 3 months. No export |
| UnsettledPayments | `screens/UnsettledPaymentsScreen.tsx` | Cross-event outstanding legs, `components/pool/LeavingPayments.tsx` for events they've left (TA-103), CSV/PDF export (`utils/openFile.ts` opens the file) |
| ProUpgrade | `screens/ProUpgradeScreen.tsx` | RevenueCat offering + purchase |
| Help | `screens/HelpScreen.tsx` | Help & features. Households (`householdHelp('mobile')` from shared) only when creating is enabled (TA-54) |
| **Household** (five screens) | `screens/{Household,CreateHousehold,HouseholdEntry,HouseholdSchedules,HouseholdSettings}Screen.tsx` | See §2a |
| Analytics | `screens/AnalyticsScreen.tsx` | 🚧 "coming soon" placeholder |

## 2a. Household screens (TA-52)

The dashboard shows the households above the events (`components/household/HouseholdCards.tsx`; archived ones folded away). *+ New
Household* shows only when `GET /api/config` answers `features.household: true` (`hooks/useHouseholdEnabled.ts`); existing ones work either way.
The link `households/:householdId` opens one. An `events/:id` link to a household does too: `EventDetail` gets `NOT_FOR_HOUSEHOLD` and replaces itself.

| File | Purpose |
|---|---|
| `hooks/useHousehold.ts` | Used by every household screen. Loads the household and its members on focus, on live updates, and when the app returns from the background (`hooks/useAppResume.ts`); only the screen in front reacts. **Every change goes through `run(key, change)`**: one at a time, says why it was refused, and loads again after a `403`, `404` or `409`. `runAndLeave` is for deleting and leaving. Goes back to the dashboard, once, when the household or the person's membership has gone |
| `hooks/useHouseholds.ts` | The dashboard's list |
| `services/household.ts` | One method per endpoint; members, roles, rename and delete use the event routes |
| `utils/household.ts` | No React: labels, reading and writing amounts, and the Add/Edit form (`buildForm`) with only the fields the API takes for each type. A future or repeated date makes a schedule. A new correction is typed as the real balance and sent as the difference, from the balance read again on save |
| `HouseholdScreen` | One month: balances, budget bar (with **Free to spend** when part of the budget is set aside, as on web, TA-78), bills due, money to confirm, summary, bars by category and need, entries. Income and savings show only when the API sends them |
| `HouseholdEntryScreen` | Add or change an entry or a schedule. Receipts use the pool's `ReceiptPicker` (`max`, `onUploading`); save waits for an upload |
| `HouseholdSchedulesScreen`, `HouseholdSettingsScreen` | Coming up and finished; people, budget, income, own categories, accounts, archive, reopen, leave, delete. The buffer is shown here and changed in the calculator |
| `HouseholdCalculatorScreen`, `hooks/useHouseholdCalculator.ts` | The budget calculator (TA-51), from the Budget card and Settings. Same shared logic as on web (`household-costs.ts`), and the same rules for who saves costs (TA-95) and for Scheduled (TA-97). Setting the budget here also saves `setAsideMinor` (TA-78) |
| `components/household/` | `HouseholdFrame` (loading, errors, archived notice), `ui.tsx` (cards, buttons, chips), `HouseholdBars`, `FrequencyField` (how often, with a number and unit list for custom intervals, TA-97), `DueList`, `EntryList`, `HouseholdPeople` |

Dates follow the household's time zone (`todayInTimeZone`), not the phone's. Verified at `feat/TA-78-household-free-to-spend`, 2026-12-24; the calculator at `feat/TA-97-scheduled-costs`, 2026-12-27.

## 3. Components

| File | Purpose |
|---|---|
| `components/pool/PoolViews.tsx` | **261 lines** — the mobile pool primitives: meter (`pool-meter`, `pool-meter-caption`, `accessibilityRole="progressbar"`), the funding choice cards (`funding-pool`, `pool-target-input`, `pool-per-person-input`, `pool-allow-peer`), ledger/contribution rows. Files: `openPoolFile` opens a receipt or proof (an upload path or a full URL) with `Linking`, only if it is an http(s) address, or shows *Could not open*; `FileLinks` draws one 44-point-high link per file on its own line (TA-100); `ProofLink` is the inline link in contribution and hand-over text |
| `components/DeveloperOptions.tsx` | The developer sheet: environment switch, diagnostics |
| `components/DeveloperOptionsTrigger.tsx` | The **7-tap within ~2 s** gesture wrapper. Logs `[DevOptions] Tap n…`. ⚠️ On release builds the gesture is on **"Traxettle" on the sign-in screen**, not the profile version text |
| `components/DeveloperOptionsTest.tsx` | Harness for the trigger |
| `components/EnvironmentBadge.tsx` | Orange **STAGE** badge when staging mode is on |
| `components/GuidedWalkthrough.tsx` | Onboarding |
| `components/PasswordInput.tsx` | Password field with visibility toggle |
| `components/AppleSignInButton.tsx` | **Sign in with Apple** (iOS) |
| `components/DateField.tsx` | Native date picker (`@react-native-community/datetimepicker`) for expense and household dates; `max` limits the last day |
| `components/OtherCurrency.tsx` | **Expenses in another currency** — enter what you paid, see the converted amount |
| `components/CopyGroup.tsx` | **Copy from an earlier group** in EventDetail's Create Group sheet: `useGroupCopies` (fetches when the Groups tab opens) and `CopyGroupField` (TA-110) |
| `components/FxRatesAttribution.tsx` | ExchangeRate-API credit, shown wherever its rates appear |
| `components/PinScreenLayout.tsx` | Shared layout for the PIN set-up / unlock screens |
| `components/KeyboardAvoidingSheet.tsx` | Lifts a modal's bottom sheet above the keyboard, with `behavior="padding"` on **both** platforms (TA-28). Used by the event's *Invite to Event* sheet. **Don't use `KeyboardAvoidingView behavior="height"` inside a `Modal` on Android.** A modal's first layout isn't its final one (923 then 997 dp on a Pixel 8 Pro). When the keyboard reports a negative height, which Gboard does while stylus handwriting is on (`height: -24`), RN's height sum feeds back on itself, and the sheet jumps between 899 and 997 dp every frame. The full-screen users of `"height"` (Login, Register, PIN, Create/Edit Expense, Create Event, Forgot Password) don't loop: Login and Register were checked with handwriting on, at 2 frames/s. *Verified at `fix/TA-28-invite-sheet-flicker@a8b776e`.* |
| `examples/` | `DeveloperOptionsUsage.tsx`, `ProductionAPIErrorHandling.tsx` — reference patterns, not shipped UI |

## 4. Configuration

| File | Purpose |
|---|---|
| `config/env.ts` | The static `ENV` object: `APP_ENV`, `PROD_API_URL`, `STAGING_API_URL`, dev `API_URL` (`10.0.2.2` on Android, `localhost` on iOS), `WS_URL`, RevenueCat keys, Google OAuth client ids (with hard-coded dev/prod defaults), feature flags. Exports `getApiUrl()`, `getEmulatorApiUrl()`, `isLocalLikeEnv()` |
| `config/runtime.ts` | `RuntimeConfigManager` — fetch/cache `/api/config`, staging-mode toggle, completeness and environment-match validation. See [`00-system-architecture.md`](00-system-architecture.md) §5 |
| `config/buildEnv.ts` | `BUILD_ENV` fallback for RevenueCat keys. **Generated by the build scripts and gitignored** — they back it up and restore it afterwards |
| `utils/subscriptionTerms.ts` | App Review-ready subscription copy for the Pro screen (tested by `src/__tests__/subscriptionTerms.test.ts`) |
| `scripts/version.mts` / `version.sh` | One shared version for both stores — see [`../03-operations/04-build-and-release.md`](../03-operations/04-build-and-release.md) §2a |
| `release-versions.json` | **Committed** record of what each platform last shipped |
| `plugins/ios-release-signing.js` | Config plugin that signs with an App Store profile when no device is attached |

### API URL resolution (`getApiUrl()`), in order

1. `EXPO_PUBLIC_API_URL_ANDROID` / `EXPO_PUBLIC_API_URL_IOS` (platform-specific)
2. `EXPO_PUBLIC_API_URL`
3. `ENV.API_URL` — in `__DEV__`, `http://10.0.2.2:3001` (Android) or
   `http://localhost:3001` (iOS); otherwise the production URL

`10.0.2.2` is the Android emulator's alias for the host machine's loopback. On a physical
device use your LAN IP, or `adb reverse tcp:3001 tcp:3001`.

## 5. Services & state

| File | Purpose |
|---|---|
| `api.ts` | The HTTP client (263 lines) — see below |
| `services/pool.ts` | `poolService` — one method per pool endpoint, mirroring the web client, plus `payLeg` / `confirmLeg` / `rejectLeg` helpers for pool side legs and receipt upload |
| `services/firebase.ts` | Firebase JS SDK init from runtime config (auth only) |
| `services/local-session.ts` | PIN / biometric session state |
| `services/environment-switch.ts` | Orchestrates a staging ⇄ production switch |
| `services/app-rebootstrap.ts` | Full app re-bootstrap after an environment change, so Firebase is reinitialised against the right project |
| `services/onboarding.ts` | Walkthrough state |
| `services/purchases.ts` | RevenueCat configure / offerings / purchase / restore |
| `services/appleSignIn.ts` | Sign in with Apple flow → `POST /api/auth/apple` |
| `services/serverPro.ts` | Reads Pro from the server, so the UI shows Pro as soon as the purchase is confirmed |
| `hooks/useContributorPoolsAvailable.ts` | Whether "Several of us" pools are offered in this build (now released in production) |
| `utils/backendLabel.ts` | The Profile card's environment badge (`testID=profile-env-label`), from the API base URL the app really resolves (`getResolvedApiBaseUrl()`), compared by host: production API → no badge; staging API → "(Staging)"; anything else in a local-like build (`isLocalLikeEnv()`) → "(Local)", or "(Local · emulators)" with the Firebase-emulator dev option on; anything else in a release build → no badge. Replaced the old badge that said "(Production)" whenever the staging toggle was off (TA-27). Tested by `src/__tests__/backendLabel.test.ts`. Verified at `fix/TA-27-profile-env-label` (from `stage@14fdcc3`), 2026-12-08 |
| `utils/proFeatures.ts` | The Pro feature list as shown on the upgrade screen, Profile row, post-purchase message and Help |
| `context/AuthContext.tsx` | Session, token persistence, entitlement hydration, lock state |
| `context/PurchaseContext.tsx` | Purchase state and entitlement refresh |
| `context/ThemeContext.tsx` | Theme selection |
| `context/FeedbackContext.tsx` | Replaces `Alert.alert`: one button → a toast, choices → a dialog. Toasts lie over the header and never take touches (`pointerEvents="none"`, TA-81), so don't put anything tappable in one. A sheet renders `<ModalToasts />` last to show toasts above itself on Android |
| `hooks/useSocket.ts` | Socket.IO subscription incl. `pool:updated` and `household:updated`. All screens share one socket, so it counts the screens using each event's room and leaves with the last one (TA-52). Built on the shared `LiveUpdates`; `AuthContext` starts and ends it with the sign-in (TA-77) |
| `utils/unavailableEvent.ts` | On a `403` in the event and pool screens: says the event is no longer available and goes to the dashboard (TA-77) |
| `hooks/usePaymentProviders.ts` | Gateway availability |
| `utils.ts`, `utils/errorMessages.ts`, `utils/openFile.ts`, `utils/passwordRules.ts` | Helpers |
| `theme.ts`, `types.ts` | Theme tokens and local types |

### Session lock and PIN (`services/local-session.ts`, `context/AuthContext.tsx`)

Verified at `fix/TA-36-keep-pin-on-signout@843e450` (PR #58 into `release/1.2.4`), 2026-12-09.

- **Gate.** `App.tsx` shows `SetupPin` while `user && pinSetupRequired`, and `Unlock` while
  `user && sessionLocked`. The session locks after **5 minutes in the background**
  (`AppState` listener) or from Profile → developer options → **Lock Session Now**
  (`profile-lock-session-button`). `sessionLocked` is in-memory React state only.
- **Storage (since TA-25).** One SecureStore record, `traxettle.pin.v2` = JSON
  `{ owner: userId, salt, hash }`, where `hash = SHA-256(salt + ":" + pin)` (expo-crypto)
  and `salt` is a fresh `randomUUID()` on every save. It's stored with
  `AFTER_FIRST_UNLOCK_THIS_DEVICE_ONLY`. The PIN itself is never stored or logged. The biometrics choice is
  `traxettle.biometrics.enabled` (`'true'`/`'false'`).
- **The PIN belongs to one account.** `prepareLocalUnlockFor(userId)` runs on every user
  change (`syncLocalUnlockState`). It returns whether that account has a PIN and **clears** any
  record owned by someone else, an unreadable record, or an unclaimed legacy PIN, together with
  the biometrics choice, so the account is sent to `SetupPin`. `verifyPin(userId, pin)` only
  matches the owner's record.
- **Sign-out keeps the PIN (since TA-36).** `logout` (including the 401 handler) leaves the record,
  so the same account signing back in isn't asked for a new PIN and keeps its biometrics choice; a
  different account clears it through `prepareLocalUnlockFor`. Between TA-25 and TA-36 (never
  released) sign-out cleared it.
- **Forgot PIN (TA-36).** The Unlock screen's **Forgot PIN?** (`unlock-forgot-pin-button`) asks to
  confirm, then `forgotPin()` calls `clearLocalUnlockSecrets()` and `logout()`. The next sign-in goes
  to `SetupPin`. It's the only way to reset a forgotten PIN.
- **Change PIN (TA-37, PR #59 into `stage`, `feat/TA-37-change-pin@d7a88da`).** Profile → Security → **Change PIN**
  (`profile-change-pin-button`) opens `ChangePinScreen` (route `ChangePin`): current PIN, new PIN,
  confirm. `changePin(current, next)` throws *Current PIN is incorrect.* unless `verifyPin` matches,
  then saves the new PIN with a fresh salt and keeps the **stored** biometrics choice. Maestro:
  `flows/auth/change-pin.yaml`.
- **Legacy PIN (≤ 1.2.3).** Earlier releases stored the plain PIN under `traxettle.pin`, with no
  owner, and never cleared it on sign-out. At launch, `loadUser({ restoredSession: true })`
  hashes it into a record for the **restored** session's user (`claimLegacyPin`), so an update
  keeps that user's PIN. Any later sign-in discards it.
- **Why the owner matters (TA-25).** The iOS keychain outlives sign-out, app reinstall and
  Maestro's `clearState`. Before TA-25 a new account on the device skipped PIN set-up and was
  asked, once locked, for the previous account's PIN. That's what broke
  `flows/auth/auth-and-profile.yaml` on 2026-12-07.
- **Known gaps:** relaunching the app clears `sessionLocked`. There's no limit on wrong PIN
  attempts. A salted SHA-256 of a 4-digit PIN can be
  brute-forced offline by anyone who can read the keychain item. It protects against
  plain-text exposure, not against that.

### The HTTP client (`src/api.ts`)

- Tokens in AsyncStorage: `@traxettle_token`, `@traxettle_refresh_token`.
- Other keys: `@traxettle_staging_mode`, `@traxettle_dev_firebase_emulator`,
  `@traxettle_runtime_config`.
- **`setRuntimeApiBaseUrl(url)`** is called once runtime config loads, so `api.ts` talks to
  *the same server that supplied the Firebase config*. Without this the client could resolve
  its URL independently (via the staging-mode flag) and end up against a different Firebase
  project — producing `auth/custom-token-mismatch`.
- Single-flight token refresh (`refreshInFlight`) so a burst of 401s triggers one refresh.
- A pluggable `AuthFailureHandler` lets `AuthContext` sign the user out gracefully.
- Throws `ApiRequestError { message, status, code, feature, data }` — `feature` carries the
  Pro-gating feature name, `data` the structured pool refusal details.

## 6. Native configuration

| File | Purpose |
|---|---|
| `app.json` | Expo config: name, slug, scheme, version `1.0.33`, splash, iOS `infoPlist` (camera/photo usage strings, three `CFBundleURLTypes` — the app scheme plus a Google Sign-In reversed-client-id scheme for **each** of local and staging), Android package (no intent filters: the broken SEND one was removed in TA-99, and `android-share-entry.test.ts` keeps it out), plugin `./plugins/copy-google-service-plist`, EAS project id |
| `eas.json` | Three build profiles — `development` (dev client, internal, APK), `staging` (internal, app-bundle, local credentials, staging API), `production` (store, app-bundle, local credentials; `EXPO_PUBLIC_API_URL` still a placeholder) |
| `plugins/copy-google-service-plist` | Config plugin that places `GoogleService-Info.plist` during prebuild |
| `metro.config.js`, `babel.config.js` | Bundler config (monorepo-aware) |
| `scripts/build-android.sh`, `scripts/build-ios.sh` | The build entry points — see [`../03-operations/04-build-and-release.md`](../03-operations/04-build-and-release.md) |
| `maestro/` | Maestro E2E flows, run scripts, and a Firebase emulator data snapshot |

### Per-environment secret files (all gitignored)

| File | Environment |
|---|---|
| `google-services.local.json` / `.staging.json` / `.prod.json` | Android Firebase config |
| `GoogleService-Info.local.plist` / `.staging.plist` / `.prod.plist` | iOS Firebase config |
| `debug.keystore.local` / `.staging` | Android debug signing (SHA-1 must be registered in the matching Firebase project) |
| `keystore/traxettle-release-key.keystore` | Android release signing |
| `android/gradle.properties.local` | Release signing credentials |

`scripts/local-dev/bootstrap.sh <local|staging>` copies the right ones into place and
validates that the keystore SHA-1 matches `certificate_hash` in `google-services.json` —
a mismatch is the cause of Google Sign-In **Error 10 / DEVELOPER_ERROR**.

## 7. Tests

`src/__tests__/` — `context/` (AuthContext entitlement hydration and switching, and the
TA-25 PIN ownership cases), `services/local-session.test.ts` (PIN hash, owner, legacy
migration, clear), `context/AuthContext.test.tsx` also covers TA-36 (PIN kept on sign-out, Forgot PIN), `screens/PinScreens.test.tsx`, `hooks/`, plus snapshots.

`household/` renders the household screens against a pretend API (TA-52): put answers in `harness.tsx`'s `answers` by `METHOD /path`,
read what was sent with `changes()`, and import `mocks.ts` first.

> At `feat/TA-51-household-calculator` (2026-12-24), `npm test` passes **38 suites / 329 tests**.
>
> At `fix/TA-36-keep-pin-on-signout` (2026-12-09), `npm test` passes **32 suites / 233 tests**
> and CI's *Test mobile* step is blocking. The two failures this page used to list
> (`firebase.test.ts`, `App.test.tsx`) no longer occur.

---

**Sources:** `apps/mobile/package.json` · `apps/mobile/app.json` · `apps/mobile/eas.json` ·
`apps/mobile/src/**` · `apps/mobile/src/config/{env,runtime}.ts` ·
`apps/mobile/src/api.ts` · `apps/mobile/src/services/pool.ts` ·
`apps/mobile/scripts/build-{android,ios}.sh` · `scripts/local-dev/bootstrap.sh`
