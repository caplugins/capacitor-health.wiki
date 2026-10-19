# Requirements

What `@caplugins/capacitor-health` must do. The design is in [Architecture](Architecture);
the build order is in [Roadmap](Roadmap).

## Product decisions (from the user, Oct 15, 2026)

| # | Decision |
|---|---|
| D1 | **Name:** `@caplugins/capacitor-health`. Public, MIT, on npm under the `@caplugins` scope. (The unscoped npm name `capacitor-health` belongs to an unrelated plugin; ours is scoped, so there's no clash. Say so in the README to avoid confusion) |
| D2 | **General-purpose, app-agnostic.** Cover **everything HealthKit and Health Connect offer**, including steps, heart rate and the rest, so nobody needs a second plugin next to ours |
| D3 | **Read and write for every type** the platforms allow third parties to write. Some types are read-only by platform rule (e.g. ECG, Apple-computed metrics); the plugin reports that, it doesn't hide it |
| D4 | **Sync policy lives in the app.** When to sync, background sync, and conflict rules are the consuming app's job. The plugin provides the primitives (incremental change queries, idempotent writes, source info). Background delivery and background reads are documented as a later addition, not built first |
| D5 | **Reproductive health ships first** (M1), fully tested: it's the gap no other plugin fills. Everything else follows in milestones |
| D6 | **Clinical / medical records are a separate opt-in add-on**, not in the main package (decided Oct 15): they need extra entitlements and store justification that most apps shouldn't inherit |
| D7 | **Repo:** GitHub `caplugins/capacitor-health` |

## Goals

1. One TypeScript API that works on iOS (HealthKit) and Android (Health Connect), with a single
   cross-platform type vocabulary and platform-specific types where only one side has them.
2. Full coverage, built in milestones: every HealthKit sample type and every Health Connect record
   type, read and write where allowed.
3. Reproductive health is first-class, not an afterthought: menstrual flow, menstruation periods,
   spotting, ovulation / pregnancy / progesterone tests, cervical mucus, sexual activity,
   contraception, BBT, wrist/skin temperature, pregnancy, lactation, menopause, cycle symptoms.
4. Correct data, not just data: unit conversion, de-duplicated aggregates for cumulative types
   (steps from phone + watch), time zones, data source and recording method on every sample.
5. Safe for incremental sync: change queries with opaque cursors, idempotent upserts via client
   ids, deletions reported.
6. Store-review friendly: the plugin never declares permissions an app doesn't use; docs tell each
   app exactly what to add for the types it uses.
7. Maintainable: adding a type is mostly a registry entry plus tests, not new plumbing.

## Non-goals

- **No sync engine.** No scheduling, conflict resolution or local cache in the plugin (D4).
- **No server component.** Data goes plugin → app JS. What the app does next is its business.
- **No web implementation.** On web, `isAvailable()` resolves `{ available: false }` and every
  other method rejects with `UNAVAILABLE`.
- **No Google Fit.** Deprecated by Google; Health Connect replaces it.
- **No Samsung Health / Garmin / Oura / Whoop SDKs.** They reach us through Health Connect /
  HealthKit when the user enables them there.
- **No live workout sessions** (HKWorkoutSession / Wear OS exercise client) in the first major
  version. Writing *finished* workouts is in scope.
- **No watchOS / Wear OS targets.**

## Platforms and minimums

| | Minimum | Why |
|---|---|---|
| Capacitor | 8.x (peer `@capacitor/core ^8`, test against 7 only if it's free) | Current major version |
| iOS deployment target | **15.0** | Capacitor 8 plugin template default. Newer types are gated with `#available` and reported unsupported |
| iOS package managers | **CocoaPods and SPM** | Many existing apps still use CocoaPods; new Capacitor 8 apps default to SPM |
| Xcode / SDK | Built against the iOS 27 SDK | Lets us include iOS 18–27 types |
| Android `minSdk` | **26** (confirmed: both `connect-client` 1.1.0 and 1.2.0-alpha06 AARs declare it) | Apps on a lower minSdk must raise it or use `tools:overrideLibrary` (the plugin must then be safe on API < 28). Document both options in the README |
| Health Connect library | **`androidx.health.connect:connect-client` 1.1.0** (stable, Oct 2025), overridable from the app's `variables.gradle` | 1.1.0 needs compileSdk ≥ 36 and AGP ≥ 8.9.1, which most current Capacitor 8 apps meet. The latest alpha (1.2.0-alpha06) needs compileSdk 37 and **AGP 9.1**, which most apps don't have yet. Alpha-only features (ActivityIntensity, paged `getChanges`) wait |
| Android `compileSdk` / `targetSdk` | 36 | Capacitor 8 template values; required by `connect-client` 1.1.0 |
| Android language | **Kotlin** (scaffold with `--android-lang kotlin`; the generator defaults to Java) | The Health Connect client is a coroutine (`suspend`) API; Java means `runBlocking` per call |
| Health Connect availability | Built in on Android 14+; Android 9–13 (API 28–33) need the Health Connect app from Play; **below API 28 it's unavailable** even though the library allows 26 | Surfaced via `isAvailable()` status + `openHealthConnectInstall()` |

## Functional requirements

### Availability and authorization

- **R1** `isAvailable()` → `available` plus a reason: iOS `HKHealthStore.isHealthDataAvailable()`;
  Android `HealthConnectClient.getSdkStatus()` mapped to `available | notInstalled | updateRequired | notSupported`.
- **R2** `requestAuthorization({ read, write, options })` shows the native permission UI for the
  given types. Android options: `history` (`READ_HEALTH_DATA_HISTORY`), `background`
  (`READ_HEALTH_DATA_IN_BACKGROUND`), `exerciseRoutes`.
- **R3** `checkAuthorization({ read, write })` returns per-type status. **iOS can't tell whether
  read access was granted** (Apple hides it to protect privacy), so read status on iOS is
  `unknown` unless never requested (`notDetermined`). The API and docs must make this explicit,
  never pretend.
- **R3a** **iOS 27 limited history:** users can grant read access to a recent window only.
  Report `earliestAuthorizedDate` per type when `getEarliestAuthorizedSampleDateForTypes:completion:` (Swift: async `earliestAuthorizedSampleDate(for: Set<HKObjectType>)`, returns a type→date dictionary) returns one
  (it returns nothing for both full and denied access). Android's equivalent is whether
  `READ_HEALTH_DATA_HISTORY` was granted; report it as `historyGranted`.
- **R4** Before requesting, the plugin checks that each Android permission is **declared in the
  app's manifest** and that iOS has the needed Info.plist usage strings / entitlement, and rejects
  with a clear `MISSING_DECLARATION` error naming what to add. Otherwise the system dialog silently
  shows nothing, which is the #1 support issue with health plugins.
- **R5** Helpers to open the platform's settings: Health Connect settings / data management
  (Android), the Health app (iOS; there's no deep link to an app's own HealthKit permissions).

### Reading

- **R6** `readSamples({ type, startDate, endDate, limit, ascending, cursor, sources })` with paging.
  Returns normalized samples (see [Architecture](Architecture#data-model)).
- **R7** `aggregate({ type, startDate, endDate, bucket?, metrics })` for quantity types: sum for
  cumulative types; avg / min / max for discrete. Uses `HKStatisticsQuery` /
  `HKStatisticsCollectionQuery` and Health Connect `aggregate` / `aggregateGroupByDuration|Period`.
  HealthKit statistics de-duplicate overlapping sources; Health Connect de-duplicates **only
  activity and sleep**. Docs must warn that summing raw step samples double-counts.
- **R8** `getChanges({ types, cursor })` → `{ upserted, deleted, nextCursor, hasMore }`. iOS uses
  `HKAnchoredObjectQuery` (anchor serialized to an opaque string); Android uses the Changes API
  token. An expired token (Health Connect tokens expire, ~30 days) rejects with `CURSOR_EXPIRED`
  so the app can do a full re-read.
- **R9** Characteristics (iOS only, read-only): date of birth, biological sex, blood type,
  Fitzpatrick skin type, wheelchair use, activity move mode.
- **R10** Every sample includes its **source** (bundle id / package name, app name if known),
  **device** (if known), **recording method** (manual / automatic / active), platform id, and the
  app's `clientId` / `clientVersion` if it wrote it.

### Writing

- **R11** `saveSamples({ samples })` writes one or more samples of any writable type. Each sample
  may carry `clientId` + `clientVersion` for **idempotent upsert**: HealthKit
  `HKMetadataKeySyncIdentifier` / `SyncVersion` and Health Connect `clientRecordId` /
  `clientRecordVersion`.
- **R12** `deleteSamples({ type, ids | clientIds | timeRange })`. Both platforms only let an app
  delete data **it wrote**; the plugin documents that and returns how many were deleted.
- **R13** Writes validate against the type's value range and unit before touching the platform,
  and reject with `INVALID_ARGUMENT` naming the field.

### Reproductive health specifics

- **R14** `menstrualFlow` samples on both platforms (iOS `menstrualFlow` category samples with
  `HKMetadataKeyMenstrualCycleStart`; Android `MenstruationFlowRecord`).
- **R15** A `menstruationPeriod` type on both platforms: native `MenstruationPeriodRecord` on
  Android; on iOS (which has no period object) the plugin **derives** periods from flow samples
  (cycle-start flag plus consecutive flow days) on read, and **expands** a period into daily flow
  samples (first day flagged as cycle start) on write. The derivation rules are documented and
  unit-tested, because consuming apps will rely on them.
- **R16** Flow values are normalized (`unspecified | light | medium | heavy | none`). iOS 18+ uses
  `HKCategoryValueVaginalBleeding`; iOS 15–17 uses the deprecated `HKCategoryValueMenstrualFlow`,
  which has the **same raw values (1–5)**.

- **R16a** Health Connect has **no `none` flow value**, and none of its cycle records support
  aggregation. Writing `none` on Android rejects (see the mapping rules in
  [Type Mapping](Type-Mapping#mapping-rules-apply-to-every-row)).
- **R16b** `menopausalState` (iOS 27) is point-in-time: the plugin forces `endDate = startDate`, or
  rejects if both are given and differ.

### Android 17 framework-only records

- **R19** Android 17 (API 37) added `MenstrualCyclePhaseRecord`, `SymptomRecord` (~60 symptoms, one
  permission each) and `AlcoholConsumptionRecord` to the platform, but **not to Jetpack
  `connect-client`** yet. "Cover everything" (D2) includes them, so plan for a small framework
  adapter (`android.health.connect.HealthConnectManager`, gated on the SDK extension level) **or**
  wait for Jetpack support. Decide in M4; check Jetpack release notes first.

### Errors

- **R17** Every rejection carries a stable `code`: `UNAVAILABLE`, `NOT_INSTALLED`,
  `UPDATE_REQUIRED`, `MISSING_DECLARATION`, `PERMISSION_DENIED`, `UNSUPPORTED_TYPE` (type unknown
  on this platform or OS version), `READ_ONLY_TYPE`, `INVALID_ARGUMENT`, `CURSOR_EXPIRED`,
  `RATE_LIMITED`, `DEVICE_LOCKED` (iOS store inaccessible while locked), `NATIVE_ERROR` (with the
  native message).

### Discovery

- **R18** `getSupportedTypes()` → every type known to the plugin with per-platform availability on
  *this* device and OS: readable, writable, aggregatable, and the reason if not.

## Non-functional requirements

- **N1 Privacy:** the plugin logs no health values (not even in debug builds, except behind an
  explicit `debugLogging` config flag that's off by default), has no analytics, and makes no
  network calls.
- **N2 Performance:** reads page through the native APIs; no unbounded queries. Default `limit`
  1,000, max 10,000 per call. Health Connect rate limits surface as `RATE_LIMITED`.
- **N3 Threading:** no HealthKit or Health Connect work on the main thread. Android uses a
  plugin-scoped `CoroutineScope(SupervisorJob() + Dispatchers.IO)`, cancelled in
  `handleOnDestroy`.
- **N4 Docs:** README generated with `@capacitor/docgen`, plus per-platform setup (entitlements,
  Info.plist keys, manifest entries, Play Console declaration), a type table, and a migration note
  for people coming from other health plugins.
- **N5 Tests:** registry and conversion logic unit-tested on both platforms; reproductive
  derivations tested against fixtures; an example app that exercises every method. See
  [Development and Testing](Development-and-Testing).
- **N6 Versioning:** semver, CHANGELOG. A type addition is a minor version; a change to a
  normalized shape is a major one.

## Open questions

| # | Question | Default if nobody decides |
|---|---|---|
| Q1 | ~~Clinical records in the main package?~~ **Answered Oct 15:** separate opt-in add-on (D6). Still verify in M0 whether merely referencing those APIs triggers App Store checks; that shapes how the add-on is packaged | — |
| Q2 | ~~Minimum Android version~~ **Answered Oct 15:** the AARs say minSdk 26 (the 1.2.0-alpha05 release notes claim 24; the artifact disagrees). Health Connect itself needs API 28+. Plugin `minSdk` = 26 | — |
| Q3 | Background delivery (iOS) / background reads (Android) in v1? | No (D4). Design the API so it can be added without breaking changes |
| Q4 | Support Capacitor 7 as well (CleverTap plugin does `^7 \|\| ^8`)? | Only if it costs nothing; 8 is the target |
| Q5 | ~~Repo location~~ **Answered Oct 15:** GitHub `caplugins/capacitor-health` (D7) | — |
