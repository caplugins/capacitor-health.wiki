# Testing strategy

Health plugins fail in ways unit tests don't catch: permission sheets that never appear, empty
reads that are really denials, time-zone off-by-ones, double-counted steps. So we test on four
levels and treat the example app as a first-class deliverable.

## 1. Unit tests (fast, run on every change)

| Layer | What | Where |
|---|---|---|
| TypeScript | Registry ↔ `HealthType` union drift test; argument validation (dates, limits, units); cursor encode/decode | `src/**/*.test.ts` (Vitest or the template's runner) |
| Swift | Registry lookups and `minOS` gating; unit conversion; category value maps (incl. deprecated `HKCategoryValueMenstrualFlow` ⇄ `VaginalBleeding`, same raw values); **menstruation period and sleep session derivation and expansion** against fixtures; anchor cursor round-trip; JSON codecs | `ios/Tests/CapacitorHealthPluginTests` (XCTest via `xcodebuild test` or SPM) |
| Kotlin | Registry and permission strings; record ⇄ JSON codecs; series flattening/grouping; value maps; error mapping; changes/cursor handling | `android/src/test` (JUnit + `androidx.health.connect:connect-testing`'s `FakeHealthConnectClient`; Robolectric only if needed) |

**Fixtures for reproductive logic** (`fixtures/menstruation/*.json`): realistic flow-sample sets,
including:

- a clean 5-day period with the cycle-start flag
- Apple Health's own shape: instantaneous samples at local noon, flag `false` on every day
  including day 1, two periods separated by three blank days (T07)
- a third-party period written midnight to midnight (must not spill into the day after; T06 S8)
- the same with no flag (third-party writer)
- one blank day mid-period (still one period), and two blank days (two periods)
- spotting (`intermenstrualBleeding`) next to a period (must not merge)
- flow `none` samples
- a period crossing a month and a DST change
- samples from two sources on the same days (Apple Health + Flo)
- a period straddling the query start (needs the look-back)

Fixtures are synthetic. Never commit real users' health data. Each fixture is
`{ description, defaultTimeZone, query, samples, expected }`; `samples` use the bridge's shape
(`menstrualFlow` or other types the derivation must ignore), `expected` lists periods as
`{ firstDay, lastDay, flowSampleIds, source }`. XCTest (`PeriodDerivationTests`) reads them from the
repo through `#filePath`; Vitest (`src/fixtures.test.ts`) checks their shape.

**Fixtures for sleep sessions** (`fixtures/sleep/*.json`, decision #64), one per rule:

- in bed overlapping asleep / awake from one app (in-bed edges become `inBed` stages)
- Apple Watch stages and the iPhone's in-bed sample (two sources, two sessions)
- a 45-minute gap in the night (one session) and a two-hour gap (two sessions)
- a gap of exactly one hour (joins) and one second more (splits)
- a night and an afternoon nap
- iOS 15-style data: in bed and asleep only
- a long asleep sample with light and awake inside it (most specific stage wins)
- two apps recording the same night
- the night the clocks go back (Europe/Berlin)
- nights straddling both edges of the query range
- sessions the plugin wrote, 30 minutes apart, plus a look-alike `clientId`

Each is `{ description, query, samples, expected }`: `samples` are `sleepAnalysis` samples with the
value as a unified stage, `expected` lists sessions as `{ id, startDate, endDate, source, clientId?,
clientVersion?, stageSampleIds, stages }`. XCTest (`SleepDerivationTests`) runs them and checks the
write expansion round-trips; Vitest checks their shape and that every expected session passes the
Android write validation (Health Connect's stage rules).

## 2. Generated-data checks

- `scripts/healthkit-catalog.py` regenerates [registry/catalogs/healthkit-types.md](https://github.com/caplugins/capacitor-health/blob/main/registry/catalogs/healthkit-types.md)
  from the installed SDK.
- `npm run registry:coverage` (`scripts/coverage.mjs`, `--json` for scripts) lists the HealthKit
  identifiers and Health Connect records (Jetpack table + framework-only records in
  [registry/catalogs/health-connect.md](https://github.com/caplugins/capacitor-health/blob/main/registry/catalogs/health-connect.md)) the registry doesn't cover yet. That's
  the coverage report for milestones.
- `npm run registry:check` fails if a generated registry file is missing or stale (CI and `verify`
  run it). The registry itself is checked three ways: Vitest validates every entry against
  `registry/schema.json` plus cross-references (`scripts/registry.test.mjs`); the generated
  `RegistryRawValuesTests` pin each HealthKit identifier, enum raw value and metadata key to its SDK
  symbol; `RegistryTest.kt` compares each permission string with `HealthPermission`.
- `node scripts/crosscheck-kingstinct.mjs <unpacked @kingstinct/react-native-healthkit>` prints where
  our catalog and registry disagree with kingstinct's `healthkit-schema.json` (dev-time only, #27).
  Expected differences as of T09: kingstinct lists `menstrualFlow` under the deprecated enum, marks
  the five types of #35 writeable, and has the sync keys' raw values wrong (see prior-art §G).

## 3. Example app (manual + scripted, on simulator/emulator)

`example-app/` is a plain Vite + Capacitor app with one screen per area: availability, permissions,
read, aggregate, changes, write, delete, and a "seed test data" button that writes a known dataset
(including a few periods) so every read path has something to read.

### iOS simulator

- HealthKit **works on the iOS simulator** and the simulator has the Health app, so you can add data
  by hand and see what our writes look like. Wearable-only data (wrist temperature, HRV from Watch)
  can only be *written* by us there.
- Build and launch with `xcodebuild` + `xcrun simctl` (pass `-packageAuthorizationProvider netrc`
  to `xcodebuild`, or it can hang at "Resolve Package Graph" on a github.com keychain prompt). The
  record was produced on iPhone 17 Pro simulators with iOS 27.0 and iOS 26.5. Notes:
  - JS console output from Capacitor goes to stdout, not `log show`. Relaunch with
    `xcrun simctl launch --console-pty --terminate-running-process <udid> <bundle-id> > log.txt` in
    the background.
  - When driving the simulator by automation, plain taps don't flip switches in Settings /
    permission sheets: drag the knob. A plain swipe doesn't scroll Settings; use a slow drag.
  - Screenshots lag the last action: wait 1.5–2 s.
  - Reset HealthKit permissions: **uninstall the app** (`xcrun simctl uninstall <udid> <bundle-id>`,
    then reinstall); the sheet shows again on the next request. `simctl privacy` has no `health`
    service and `reset all` leaves HealthKit untouched (checked in T06, iOS 26.5), or erase the
    simulator.
  - Read logs with `xcrun simctl launch --console-pty`; it truncates lines at ~4 KB, so log long
    payloads in chunks.
  - Screenshots lag taps by 1–2 s, and lists keep scrolling after a swipe: screenshot again before
    tapping by coordinates, especially in the Health app.
  - HealthKit **background delivery doesn't work in the simulator**. Test it on a device once it
    exists.
  - iOS 27's limited-history permission screen needs an iOS 27 simulator runtime. Limited history
    doesn't hide the app's own older samples (T20). It's the sheet's
    second page ("Past 30 Days and Future Data" / "All Recorded Data…"), after the type toggles.
  - Two runtimes share the device name "iPhone 17 Pro": pass `OS=27.0` or an `id=` in
    `-destination`, or `xcodebuild` hangs after the tests finish (the `test:ios` default does).
  - `npm run test:ios -- -only-testing:…` can still hang after the tests finish (seen in T47): read
    the results from the log and stop `xcodebuild`.
  - HealthKit raises Objective-C exceptions for some invalid objects (an unknown workout activity
    type, a pool swim's laps without a lap length on the workout). To learn its rules, construct the
    objects in an XCTest: XCTest records the exception as that test's failure and carries on.
  - The example app's "Check workouts" writes a run with totals, a pause and laps, re-writes it, writes
    and deletes a pool swim, and leaves the run for Apple Health (Browse → Activity). It runs
  unchanged on Android (T48), which also needs write access to `activeEnergy` and `distance`. Since
  T49 the run has a 12-point route that must read back point for point, and the re-write drops it.
  "Read other apps' routes" reads every recent workout's route without and with
  `requestConsent`: with a second copy of the app (other application id, below) writing its run, it
  shows Health Connect's per-route consent screen, whose buttons you tap with `uiautomator dump`.
- "Check nutrition" (T50) writes a breakfast with six nutrients, re-writes it with two (on iOS the
  dropped sugar sample must go), deletes it with its nutrients and writes it again for the health
  app: Apple Health → search a nutrient → Show All Data → the sample shows "Food Type"; Health
  Connect → Data and access → Nutrition → previous day shows one entry with its name and meal type.

### Android emulator

- Use an **API 34+** system image: Health Connect is built in (Settings → Security & privacy →
  Privacy → Health Connect). On API 33 and below, install Health Connect from Play.
- Seed data with Google's **Health Connect Toolbox** app (inserts any record type), or with the
  example app's seed button. The Toolbox isn't on Play: its developer.android.com page (updated
  2026-01-19) links a ZIP of APKs at `goo.gle/health-connect-toolbox`, installed with `adb install`.
- Records from **another app** without a download: build the example app again with another
  application id through a Gradle init script, so nothing in the repo changes, and install it next to
  the first (decision #46):
  `allprojects { plugins.withId('com.android.application') { def c = project.extensions.getByName('androidComponents'); c.onVariants(c.selector().all()) { it.applicationId.set('com.caplugins.health.example.other') } } }`
  saved as `other-id.gradle`, then `./gradlew -I other-id.gradle assembleDebug` in
  `example-app/android`. Copy the APK out before building the normal one again (same output path).
  Each copy has its own WebView DevTools socket (`webview_devtools_remote_<pid>`, match the pid with
  `adb shell pidof <package>`). On Android 14+ an app in the background can only read its own
  records, so read both apps' from the one in front (`adb shell am start -n
  <package>/com.caplugins.health.example.MainActivity` brings a copy forward). The plugin retries around Health Connect's delete errors (#45–#47); to
  see the raw error, log it in `deleteSkippingMissing`'s `catch` for the run (`Log.w` breaks the
  JVM tests, so take it out again).
- API 34 AVD used for the record: `Pixel_7_Pro_API_34`, with no lock screen so it can run
  unattended (`adb shell locksettings verify` succeeds); with a lock screen, screencaps of it are
  black until someone unlocks it. Drive with `adb shell input tap` + `adb exec-out screencap -p`, or tap by
  visible text from `adb shell uiautomator dump` (works on Health Connect's own screens).
- Run plugin calls without tapping: forward the WebView's DevTools socket
  (`adb shell cat /proc/net/unix | grep webview_devtools_remote`, then
  `adb forward tcp:9333 localabstract:<socket>`) and send `Runtime.evaluate` over the page's
  `webSocketDebuggerUrl` (Node 22 has a global `WebSocket`). `window.Capacitor.Plugins.CapacitorHealth`
  is the raw native proxy: pass canonical dates, since the TypeScript validation is bypassed.
- Android ≤13 AVD: `Pixel_7_Pro_API_33` (Android 13, Google Play image, created 2026-10-17 by copying
  the API 34 AVD's `config.ini`; `avdmanager` alone leaves the Play Store off). Health Connect is the
  Play app `com.google.android.apps.healthdata`, installed after signing in to Play on the
  emulator. When both emulators run, pass its serial with `-s` (or
  set `ANDROID_SERIAL`; `emulator-5556` when it starts second). On a fresh Health Connect the first permission request shows its onboarding
  ("Get started") before the dialog, and history is asked on a second page. Find the dialog's buttons
  with `uiautomator dump` ("Allow all", "Allow"). `adb shell pm clear com.google.android.apps.healthdata`
  wipes Health Connect's data and grants for a clean run. Without the history permission,
  `getChanges` didn't report the app's own write dated 37 days back: date test samples within the
  last 30 days.
- Grant health permissions without the dialog: `adb shell pm grant <pkg> android.permission.health.<PERM>`
  (in a `while read` loop over a list, add `< /dev/null`: `adb shell` reads the rest of the list
  as its stdin otherwise).
  Android 14+ only: on Android ≤13 health permissions aren't platform permissions (the Health Connect
  app keeps the grants), so `pm grant` and `pm revoke` fail with "Unknown permission".
  A `pm grant`ed write permission doesn't put the app on Health Connect's priority lists, so sleep
  (and activity) aggregates leave its data out and come back empty: open Health Connect → Manage data
  → Data sources and priority → Sleep once, which adds it (T45). The dialog adds it right away.
- `FakeHealthConnectClient` (connect-testing 1.0.0-alpha03) returns an interval record only when it
  ends strictly before the range's end (real Health Connect matches by start time), and its
  `readRecord` finds no record by id; `WorkoutsTest` wraps it to read by listing (T48).
- On a freshly cleared Health Connect app (Android 13), the first `getChanges` cursor taken right after
  the first grant came back `CURSOR_EXPIRED` once; the next run passed (T45).
- The permission dialog stops appearing after two denials (T08 A3). Reset with
  `adb shell pm clear-permission-flags <pkg> android.permission.health.<PERM> user-set user-fixed`.
  `revokeAllPermissions()` only takes effect when the app process dies (A10).
- Revoke permissions to test denial: Health Connect settings → App permissions, or
  `adb shell pm revoke <pkg> android.permission.health.READ_…` (Android 14+). On Android ≤13 open
  Health Connect (`adb shell am start -a androidx.health.ACTION_HEALTH_CONNECT_SETTINGS`) → App
  permissions → the app → "Allow all" off → "Remove all", or wipe everything with `pm clear` as above.
  Removing access there doesn't kill the app.

## 4. Real devices (before each release)

Some behaviour only shows on hardware: Apple Watch / Wear OS data, real sources (Flo, Clue, Samsung
Health writing to Health Connect), background delivery later. Before a release, run the example app
on one iPhone with a paired Watch if possible, and one Android phone (ideally Samsung, since Samsung
Health is a major Health Connect source).

## 5. Inside a real app

- Install a local build into a consuming app from a tarball: `npm pack` here, then add the `.tgz`
  with the app's package manager (`npm i ./path/to.tgz`, `pnpm add ./path/to.tgz`) and
  `npx cap sync`. Prefer a tarball over `npm link` / `pnpm link`: links confuse Capacitor's native
  project resolution.
- Check CocoaPods and SPM apps both: the example app covers one, a real app usually the other.
- App-specific smoke tests belong in that app's repo, not here.

## Acceptance checklist per type (used by the roadmap)

A type counts as **done** when:

- [ ] Registry entry with both platform mappings (or an explicit "unsupported on X")
- [ ] Read returns the normalized shape with source, device and recording method
- [ ] Write round-trips: write → read back → same values, units and times (± platform precision)
- [ ] Upsert via `clientId` doesn't duplicate; delete by `clientId` works
- [ ] Shows in `getChanges` after a write and after a delete
- [ ] Aggregation correct (quantity types), including two overlapping sources
- [ ] Permission denied path returns the documented result (empty on iOS read, `PERMISSION_DENIED`
      on Android and on writes)
- [ ] Listed in the README type table with its permission strings
