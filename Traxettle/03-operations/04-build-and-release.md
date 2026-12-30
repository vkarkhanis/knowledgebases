# Build & Release

> **Released 2026-12-29: 1.3.1** (branch `release/1.3.0`, commit `f1a5e0a`, tags `ios-v1.3.1` and `android-v1.3.1`, PR #100
> merged into `stage` as `8f4660a`). iOS build `2612281544`, Android versionCode 51. 1.3.0 (50) never went public. API
> `traxettle-api-prod-00016-nwt` and web `traxettle-web-prod-00012-rqn` (redeployed 2026-12-30 from `stage@fa2cb8e` for TA-83, the account deletion page; not in `main` yet) are live, households are on. Both stores show 1.3.1
> (App Store since 2026-12-29 18:02 UTC, checked 2026-12-30). The notes below are the earlier releases.
>
> **Earlier: 1.2.6**, branch `release/1.2.6` (cut from `stage@236e5ac`, TA-39, PR #64). Follow the repo's
> `traxettle-app/docs/deployment/RELEASE_1.2.6_CHECKLIST.md`. Apps only: TA-37 (Change PIN), plus TA-38 and
> KB-1 (tests, tooling), and TA-40 (Maestro runner turns Google Autofill off on Android; PR #65 into
> `release/1.2.6`, 2026-12-17), and TA-41 (pool flows go back to the event by its Expenses tab, a Maestro
> test fix, PR #66 into `release/1.2.6`), and TA-42 (Maestro sign-in/sign-up fields checked through
> `subflows/enter-text.yaml`, a test fix, into `release/1.2.6`). No API or web deploy: nothing under `apps/api`, `apps/web`, `libraries` or the deploy
> scripts changed since `ios-v1.2.5`. Expected builds: iOS 1.2.6, Android 1.2.6 / versionCode 49.
>
> **Live in production: 1.2.5** (iOS build `2612100357`, Android 1.2.5 / versionCode 48), in the App Store and
> Play Store as of 2026-12-16. Tagged `ios-v1.2.5` / `android-v1.2.5` at `release/1.2.4@e6f89c5`, merged into
> `stage` (PR #61, which also closed #57). Shipped Jiras, all marked Done on 2026-12-16: TA-19, TA-20, TA-22,
> TA-23, TA-24, TA-25, TA-26, TA-27, TA-28, TA-29, TA-36. In `stage` but **not** in 1.2.5: TA-37 (Change PIN),
> TA-38 (Maestro PIN-entry retry). Still to do: checklist I1–I6, including I5 (bring `main` up to date).
>
> **History of this release:** built from branch `release/1.2.4` (TA-29, 2026-12-08; renumbered 2026-12-09).
> 1.2.4 (iOS build `2612081605`, Android 47) was uploaded to TestFlight and Play internal testing but
> never released. TA-36 (PR #58) then changed the app, and `version.sh` treats an uploaded version as
> shipped, so the rebuild is **iOS 1.2.5 / Android 1.2.5, versionCode 48**, tagged `*-v1.2.5`. Never tag or
> submit 1.2.4. Branch `release/1.2.4` (cut from `stage@3eb6a9a`; PR #58 merged at `c1070fb`), PR #57 into `stage`. Follow the repo's
> `traxettle-app/docs/deployment/RELEASE_1.2.4_CHECKLIST.md`, starting at its section R.
> In brief: deploy the **API** (TA-19, TA-20, TA-22, TA-24) with the deploy scripts only, because TA-24 needs
> `GOOGLE_ALLOWED_CLIENT_IDS` in the config secret or every native Google sign-in fails. **No web deploy**:
> `apps/web` and `libraries` are unchanged since `ios-v1.2.3`. Then the iOS build 1.2.5 and Android 1.2.5 / versionCode 48
> (no `version:bump`: the build script picks 1.2.5), a hand test of the PIN migration (TA-25) and of sign-out keeping the PIN /
> Forgot PIN (TA-36), **tag on the branch, then merge**.
> Store rollout starts at 20% on Android because of the PIN change.

---

## 0. Toolchain — Expo SDK 58 and the iOS 27 SDK

The mobile app is on **Expo SDK ~58.0.26 / React Native 0.88.1 / React 19.3.0**, version
**1.2.2**. That upgrade exists for one external deadline:

> **From April 2027, App Store uploads require the iOS 27 SDK**, which means **Xcode 27**.
> An **Expo 54 app cannot be built with the iOS 27 SDK** — so the app had to move to Expo 58
> before Xcode 27 could become the default.

| | Needs |
|---|---|
| Expo 58 iOS build | **Xcode 27** (27.2 at time of writing), iOS 27 SDK |
| Expo 54 iOS build | Xcode 26 — it **breaks** against the iOS 27 SDK |

Because the two cannot share a default, the migration is **phased**, and during the overlap
one Mac can keep Xcode 26 as its default while a worktree pins Xcode 27 via a per-directory
`DEVELOPER_DIR`. The repo runbook is the operational source of truth and worth reading in
full before touching an iOS build:

| Document | Covers |
|---|---|
| `traxettle-app/docs/runbook/XCODE_27_AND_MACOS_27.md` | Day-to-day Xcode 27, proving a build really used the iOS 27 SDK, the phased plan, moving a Mac to macOS 27 |
| `traxettle-app/docs/utility/EXPO_58_IOS_27_UPGRADE_PLAN.md` | The 905-line upgrade plan, approved with recommendations D1–D8, including how milestone A was built and what it found |
| `traxettle-app/docs/runbook/EXPO_58_HAND_TEST.md` | The hand test that gated the upgrade — **passed on iOS and Android** |

Related changes that came with it:

- the **Android native project was regenerated** for SDK 58
  (`chore(android): regenerate the native project for SDK 58`)
- `react-native-purchases` moved to **^11.0.5**
- the **Razorpay SDK was removed** along with its dormant checkout
- `apps/mobile/scripts/ios-signing-info.sh` reports which signing identity and profile a
  build will actually use
- `build-ios.sh` gained an **`xcode` mode** that archives and uploads through Xcode, and
  clearer guidance when a TestFlight upload fails

> **If an iOS build fails right after a branch switch**, check the Xcode version before
> anything else. A Debug simulator build on top of a Release/TestFlight build can also fail
> to link — `06_staging_mobile.sh` detects this and regenerates the project.

---

## 1. What builds what

| Target | Command (from `apps/mobile`) | Task | Output |
|---|---|---|---|
| Android **debug APK** → local API | `bash scripts/build-android.sh debug` | `app:assembleDebug` | `android/app/build/outputs/apk/debug/app-debug.apk` — needs Metro running |
| Android **self-contained release APK** → staging API | `bash scripts/build-android.sh debug:staging` | `app:assembleRelease` | `android/app/build/outputs/apk/release/app-release.apk` — **no Metro needed**; auto-installs if a device is attached |
| Android **staging bundle** | `bash scripts/build-android.sh staging` | `app:bundleRelease` | `android/app/build/outputs/bundle/release/app-release.aab` → Play Console internal testing |
| Android **production bundle** | `npm run build:android:production` | `app:bundleRelease` | same path `.aab` → Play Console production. **Also runs `version.sh prepare/record android`** |
| iOS **local debug** | `bash scripts/build-ios.sh debug` | `expo run:ios --configuration Debug` | runs on simulator/device locally, against the local API |
| iOS **TestFlight** | `APPLE_TEAM_ID=… bash scripts/build-ios.sh testflight` <br>or `npm run build:ios:testflight` | **local Xcode archive** + upload | uploaded to App Store Connect → TestFlight → promote to App Store |
| iOS/Android **simulator vs deployed staging** | `bash scripts/local-dev/06_staging_mobile.sh ios\|android` *(from repo root)* | `expo run:ios` / `gradlew app:installDebug` | dev build on every booted simulator / the emulator |
| Web | `cd apps/web && npm run build` | `next build --webpack` | `.next/` |
| API | `cd apps/api && npm run build` | `tsc` | `dist/` |

### ⚠️ The iOS profiles changed

`build-ios.sh` now accepts **`debug | testflight` only**. The former `staging` and
`production` profiles used EAS Build and have been **removed** — EAS cloud builds cannot
install to a simulator. Passing them prints a redirect:

```
For TestFlight:   APPLE_TEAM_ID=<your Team ID> bash scripts/build-ios.sh testflight
For a simulator against the deployed staging API (from traxettle-rush/):
                  bash scripts/local-dev/06_staging_mobile.sh ios
```

`testflight` archives the **production release** build locally with Xcode and uploads it.
Release builds **choose their API at runtime** — production by default; testers switch to
staging by tapping **"Traxettle" 7 times on the sign-in screen**.

Removed npm scripts: `build:ios`, `build:ios:staging`, `build:ios:production`,
`build:android:dev`, and the misleading `build:android:staging` (which used to run the
*production* profile — now fixed by deletion). Added: `build:ios:testflight`,
`version:show`, `version:bump`.

---

## 2. What the build scripts actually do

Both `scripts/build-android.sh` and `scripts/build-ios.sh` follow the same five steps.

1. **Validate prerequisites** — the right `google-services.<env>.json` /
   `GoogleService-Info.<env>.plist`, and for release profiles the keystore and signing
   credentials. Missing files abort with an explicit message.
2. **Place the Firebase config** —
   `google-services.<env>.json` → `android/app/google-services.json`;
   `GoogleService-Info.<env>.plist` → `ios/Traxettle/GoogleService-Info.plist`
   (and the canonical `GoogleService-Info.plist` for the Expo config plugin).
3. **Load RevenueCat keys** from the gitignored `rc_<env>.properties` via
   `scripts/revenuecat/load-rc-config.sh`. For release profiles the key is
   **required** (`rc_require_nonempty`); for debug it only warns.
4. **Write the environment** —
   - a temporary `apps/mobile/.env` so Metro inlines the `EXPO_PUBLIC_*` values at bundle time
   - a temporary `apps/mobile/src/config/buildEnv.ts` as a TS fallback, so a release bundle
     always carries the RevenueCat keys even if Expo's dotenv inlining is skipped on some
     native paths

   Both are backed up if they already existed and **restored or deleted on exit** via a
   `trap`. Neither should ever be committed.
5. **Run the build** and print the output path.

### Environment per profile

| Profile | `EXPO_PUBLIC_APP_ENV` | API URL | Firebase env | RC properties |
|---|---|---|---|---|
| `debug` (both) | `local` | `http://localhost:3001` | `local` → `traxettle-test` | `rc_local` |
| `debug:staging` (Android) | `staging` | `https://<staging-api-host>` | `staging` | `rc_staging` |
| `staging` (Android) | `staging` | same staging URL | `staging` | `rc_staging` |
| `production` (Android) | `production` | `EXPO_PUBLIC_API_URL` if set, else the prod URL | `prod` (file compiled in, but see below) | `rc_production` |
| `testflight` (iOS) | `production` | chosen at **runtime** (production by default) | `staging` (file compiled in, but see below) | `rc_production` (`prod` is normalised) |

Override the production API URL explicitly:

```bash
EXPO_PUBLIC_API_URL=https://<prod-api-host> \
  bash scripts/build-android.sh production
```

### What is baked into a release binary, and what is chosen at runtime

**Design decision: one bundle for testing and production.** The build that goes to TestFlight
is the same build promoted to the App Store; there is no separate production bundle. It
starts against **production**, and testers switch it to **staging** by tapping "Traxettle"
7 times on the sign-in screen. So nothing environment-specific that has to differ between
staging and production may be baked in at build time. Here is what each piece actually does
(verified in code at `stage@14fdcc3`, 2026-12-07):

| Piece | Where it comes from | Used at runtime? |
|---|---|---|
| API URL | runtime (`RuntimeConfigManager`, production by default, staging after the 7-tap switch) | ✅ |
| Firebase project for sign-in (JS SDK) | **runtime**: `/api/config` from whichever API is selected (`services/firebase.ts` → `initializeApp(config.firebaseConfig)`), re-initialised by `app-rebootstrap.ts` after a switch | ✅ follows the selected environment |
| Compiled `GoogleService-Info.plist` / `google-services.json` | build time (`FIREBASE_ENV`) | **Effectively no.** The app has no native Firebase module (only the `firebase` JS SDK), and Google Sign-In gets its client ids explicitly (`App.tsx`), so the compiled file doesn't decide which project the app talks to. Which file gets compiled in (staging for iOS, prod for Android) therefore makes no functional difference today |
| Google Sign-In client ids (`EXPO_PUBLIC_GOOGLE_*_CLIENT_ID`) | **build time** (`ENV` in `config/env.ts`), staging (`943648574702-…`) ids in both release profiles | ✅, and the **same ids in both environments**. The app sends the Google ID token to the API (`POST /api/auth/google`), which verifies it itself against its `GOOGLE_ALLOWED_CLIENT_IDS` allow-list. Both APIs allow-list the staging and production ids (`scripts/api-deployment/google-client-ids.sh`, TA-24), so a single set of client ids works against either API. Registering production client ids would need a reversed-client-id URL scheme in `app.json` and a way to choose ids at runtime |

**Still open:**

1. `build-android.sh` prints `Using staging OAuth client IDs — replace with production IDs…`.
   Under the single-bundle design that's intended, not a bug, so the warning is misleading.
   Either make "one set of Google client ids for all environments" an explicit decision and
   drop the warning, or have runtime config supply the ids too.
2. `eas.json` still carries `EXPO_PUBLIC_API_URL: "https://REPLACE_WITH_PRODUCTION_API_URL"`,
   though `eas.json` is no longer on the build path for iOS. Fix it or delete it.

See `../04-engineering/02-known-issues-and-debt.md` for the tracked list.

Fixed since the previous KB revision: the iOS production profile no longer silently falls
back to the staging API (that profile is gone), and the misleading
`build:android:staging` npm alias has been removed.

---

## 2a. Versioning — iOS and Android share one version

New scheme (`scripts/version.mts`, driven by `scripts/version.sh`). Replaces the old
"bump four files by hand" process.

```bash
cd apps/mobile
npm run version:show            # = bash scripts/version.sh status
npm run version:bump            # = bash scripts/version.sh bump   (also: patch | minor | major | x.y.z)
```

| Command | Effect |
|---|---|
| `version.sh status` | current version, what each platform last shipped, what the next builds get |
| `version.sh --json` (or `status --json`) | the same facts as one JSON object, for scripts and the release agent (TA-30) |
| `version.sh prepare <ios\|android>` | picks this build's version and writes it to the files |
| `version.sh record <ios\|android> [build]` | records a finished store build (Android reads its `versionCode`) |
| `version.sh bump <patch\|minor\|major\|x.y.z>` | starts a release by hand, e.g. `bump minor` for new features |

`--json` prints this and changes nothing. Errors go to stderr with exit code 1. The release agent reads it, so add
fields but don't rename or remove any. `shipped.<platform>` is `null` when nothing is recorded; `build` is a string
or `null`. `android` is what `build.gradle` holds now: its `version` should equal the top-level one.

```json
{ "version": "1.2.6",
  "android": { "version": "1.2.6", "versionCode": 49 },
  "shipped": { "ios": { "version": "1.2.6", "build": "2612181210" },
               "android": { "version": "1.2.6", "build": "49" } },
  "next":    { "ios": { "version": "1.2.7" },
               "android": { "version": "1.2.7", "versionCode": 50 } } }
```

**The store build scripts call `prepare` and `record` themselves** —
`build-android.sh production` and `build-ios.sh testflight`. A *failed* build therefore
reuses its version on the next attempt.

How the shared version works:

- `app.json` `expo.version` is the version **both** platforms ship.
- `package.json` `version` and `android/app/build.gradle` `versionName` mirror it;
  `build.gradle` also holds the Android `versionCode`.
- `release-versions.json` records what each platform last shipped, so **a platform never
  ships the same version twice** (the patch number goes up), and **the second platform of a
  release ships the version the first one moved to**.

```jsonc
// apps/mobile/release-versions.json  (committed)
{ "ios":     { "version": "1.0.33", "build": null },
  "android": { "version": "1.0.37", "build": "39" } }
```

`version.mts` is TypeScript run **directly by Node** via type stripping, so it needs Node
≥22.18 (the repo pins 24). `version.sh` checks `process.features.typescript` and fails with a
clear message otherwise.

Files it writes (and that you must commit): `apps/mobile/app.json`, `package.json`,
`android/app/build.gradle`, `release-versions.json`.

`TRAXETTLE_MOBILE_DIR` points it at another `apps/mobile` directory (used by its tests,
`src/__tests__/version-script.test.ts`).

**An upload counts as shipped.** Once a version has gone to TestFlight or Play internal testing,
any later change to the app, however small, ships as a **new** version (the patch number goes
up), even if that version was never released to users. 1.2.4 → 1.2.5 (TA-36) is the example.
The same holds for the release checklist: a change after the upload means renumbering the
checklist, tags, store texts and Jira fix version, not reusing the uploaded number.

---

## 3. Android signing

| Key | Location | Alias |
|---|---|---|
| Release | `apps/mobile/keystore/traxettle-release-key.keystore` | `traxettle-key` |
| Debug (local) | `apps/mobile/debug.keystore.local` | `androiddebugkey` (store/key password `android`) |
| Debug (staging) | `apps/mobile/debug.keystore.staging` | `androiddebugkey` |

Signing credentials go in `apps/mobile/android/gradle.properties.local` (gitignored):

```properties
TRAXETTLE_RELEASE_STORE_FILE=traxettle-release-key.keystore
TRAXETTLE_RELEASE_STORE_PASSWORD=<password>
TRAXETTLE_RELEASE_KEY_ALIAS=traxettle-key
TRAXETTLE_RELEASE_KEY_PASSWORD=<password>
```

Upload key SHA-1 (per the repo's deployment doc):
`6A:77:3A:F7:80:44:DF:90:49:77:64:40:89:15:27:AB:8D:10:AE:26`

Generate a debug keystore: `sh scripts/firebase/create-debug-keystore.sh`.

> **Never commit keystores or `gradle.properties.local`.** Both are in `.gitignore`.
> **Every debug/release certificate's SHA-1 must be registered in the matching Firebase
> project** or Google Sign-In fails with Error 10.

---

## 4. iOS signing

| Path | Tooling |
|---|---|
| EAS (`build-ios.sh staging\|production`) | `credentialsSource: "local"`; EAS prompts for or reuses Apple credentials. Requires an enrolled Apple Developer account |
| Local Xcode archive | `npm run prebuild:ios` → `cd ios && pod install` → `open ios/Traxettle.xcworkspace` → set team + version → *Product → Archive* → Organizer → *Distribute App* |

Bundle identifier `com.traxettle.app`.

---

## 5. Version checklist

**Do not edit version fields by hand any more** — use `version.sh` (§2a). The store build
scripts run `prepare` before and `record` after the build.

```bash
cd apps/mobile
npm run version:show       # confirm what the next build will ship
npm run version:bump minor # only when starting a new feature release
```

> **`versionCode` must strictly increase for every Play Console upload.** `version.mts`
> handles this; it also guarantees a platform never ships the same `version` twice.

Current: `app.json`/`package.json` **1.0.37**; last shipped — iOS `1.0.33`,
Android `1.0.37` build `39`.

---

## 6. Release channels

| Channel | Artefact | Destination |
|---|---|---|
| Android internal testing | signed `.aab` (`staging` profile) | Play Console → Testing → Internal testing |
| Android production | signed `.aab` (`production` profile) | Play Console → Production |
| Android sideload | `app-release.apk` (`debug:staging`) | `adb install -r`, or Firebase App Distribution |
| iOS TestFlight → App Store | archive + upload (`testflight` profile) | App Store Connect → TestFlight, then promote to the App Store |
| iOS/Android simulator vs deployed staging | dev build | `scripts/local-dev/06_staging_mobile.sh` |

iOS now uploads in **one command**:

```bash
cd apps/mobile
APPLE_TEAM_ID=ABCDE12345 bash scripts/build-ios.sh testflight
```

It archives the production release build locally with Xcode and uploads it — no EAS. The
`plugins/ios-release-signing.js` config plugin signs with an **App Store profile when no
device is attached**. An App Store Connect API key is required; see
`traxettle-app/docs/utility/` for the iOS subscription runbook.

> The script leaves an `ios/.release-build` marker. `06_staging_mobile.sh` reads it and
> regenerates the iOS project before the next simulator (Debug) build, because building Debug
> on top of a Release build can fail to link
> (`Undefined symbols … facebook::react::Sealable`).

### Promoting the same bundle

The mobile release strategy intentionally supports **promoting the same bundle** from closed
testing to production:

- Released builds default to **production** at runtime.
- The hidden 7-tap gesture — **"Traxettle" tapped 7 times on the sign-in screen** — moves the
  runtime environment to **staging** for testing.
- Switching requires an app **re-bootstrap** so Firebase project selection stays aligned
  with the API.

This is why `/api/config` exists: the binary does not hard-code its environment.

---

## 7. Store assets

`play-store-assets/` holds the Play Console listing material (icons, screenshots, copy).
What to answer in both stores' privacy forms: repo `traxettle-app/docs/runbook/STORE_PRIVACY_ANSWERS.md` (TA-54). What the
consoles say today was never recorded.

---

## 8. CI

`.github/workflows/ci.yml` — on push to `main` and PRs to `main`/`stage`:

```
Node 24
  → node common/scripts/install-run-rush.js install
  → node common/scripts/install-run-rush.js build --to @traxettle/shared --to @traxettle/ui
  → typecheck: apps/api, apps/web, apps/mobile  (npx tsc --noEmit)
  → test: libraries/shared, libraries/ui, apps/api, apps/web   (npm test -- --ci)
  → test: apps/mobile   (continue-on-error: true)
```

CI invokes **package scripts directly**, not `rush test:*`, because those shell out to a
global `rushx`.

Mobile tests are non-blocking because of two **pre-existing** failures unrelated to pooling:
`src/__tests__/firebase.test.ts` (expects a stale emulator project id) and
`src/__tests__/App.test.tsx` (Jest cannot parse the suite).

CI does **not** build mobile artefacts, run Playwright, or run Maestro.

---

## 9. Pre-release checklist

| | Item |
|---|---|
| ☐ | `rush install` + shared/UI build clean |
| ☐ | `npx tsc --noEmit` green in api, web, mobile |
| ☐ | `npm test` green in shared, ui, api, web |
| ☐ | Playwright E2E green |
| ☐ | Maestro flows green on at least one platform |
| ☐ | Manual pass of [`03-staging-test-scenarios.md`](03-staging-test-scenarios.md) |
| ☐ | `npm run version:show` reports the intended version; `version:bump` run if this is a new feature release |
| ☐ | Correct `google-services.<env>.json` and `GoogleService-Info.<env>.plist` in place |
| ☐ | `rc_<env>.properties` populated (release builds **require** the RC key) |
| ☐ | Signing keystore + `gradle.properties.local` present |
| ☐ | Signing SHA-1 registered in the target Firebase project |
| ☐ | `EXPO_PUBLIC_API_URL` set explicitly for production |
| ☐ | `SETTLEMENT_GATEWAY_PILOT_ENABLED` **off** for production |
| ☐ | `ALLOW_MOCK_AUTH` **unset** everywhere deployed |
| ☐ | `JWT_SECRET` / `JWT_REFRESH_SECRET` set on the deployed API |
| ☐ | `bash scripts/doctor.sh production --non-interactive` clean |
| ☐ | No `.env` or `buildEnv.ts` accidentally committed (`git status` after a build) |
| ☐ | `app.json`, `package.json`, `android/app/build.gradle` and `release-versions.json` committed after a store build |
| ☐ | Everything in §9a "Unreleased on stage" is covered by this release's diff, hand tests and store text; then clear those rows |
| ☐ | Decide deliberately whether `CONTRIBUTOR_POOLS_IN_PRODUCTION` should still be `false` for this release |

Also see `traxettle-app/docs/deployment/FIRST_RELEASE_CHECKLIST.md`.

---

## 9a. Unreleased on stage

App changes merged into `stage` that no store release contains yet. The release tags are the
source of truth (`git log --oneline ios-v<last>..origin/stage`); this list is the reminder, so
whoever writes the next release checklist doesn't miss a feature that was merged between releases.

- **Add a row** when a PR with a user-visible app change merges into `stage` (not into a release branch).
- **Clear the rows** that a release covers, once it is tagged.
- Give each issue the Jira **fix version** of the release it is planned for (project TA; "1.2.6" was its first version, created 2026-12-09).

| Jira | PR | Change | Merged | Planned for |
|---|---|---|---|---|
| TA-62 | #72 | "Just me" is chosen when the group-pool lock arrives late | `stage` | 1.3.0 |
| TA-68 … TA-72 | #78, #81, #82, #85 | Invitations: confirm your email first, withdrawn ones disappear | `stage` | 1.3.0 |
| TA-79, TA-80 | #94, #93 | Web only: pages fit 375 px, no flicker on load | `stage` | web, with 1.3.0 |
| TA-81 | #96 | Taps go through a message to the back button | household branch | 1.3.0 |
| TA-44 | one PR to come | Household tracker ([Functional](../01-product/06-household-tracker.md)) | household branch | 1.3.0 |

1.3.1 shipped all of the above on 2026-12-29 (see the top of this page).


---

**Sources:** `apps/mobile/scripts/build-android.sh` · `apps/mobile/scripts/build-ios.sh` ·
`apps/mobile/scripts/version.sh` · `apps/mobile/scripts/version.mts` ·
`apps/mobile/release-versions.json` · `apps/mobile/plugins/ios-release-signing.js` ·
`apps/mobile/{package.json,app.json,eas.json}` · `scripts/local-dev/06_staging_mobile.sh` ·
`scripts/revenuecat/load-rc-config.sh` · `scripts/firebase/create-debug-keystore.sh` ·
`libraries/shared/src/pool-ui.ts` · `.github/workflows/ci.yml` · `.gitignore` ·
`traxettle-app/docs/deployment/{DEPLOYMENT_CHANNELS,FIRST_RELEASE_CHECKLIST}.md`
