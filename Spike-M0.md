# M0 spike findings

Throwaway spike code (decision #25) proved the hard parts on real platforms before the registry and
the public API exist. This file is the record. The code was deleted in T10 (2026-10-17); it lived
in `ios/Sources/CapacitorHealthPlugin/Spike/` (iOS) and
`android/src/main/kotlin/com/caplugins/health/spike/` (Android), and T13–T17 borrowed from it.

## iOS (T06, 2026-10-15)

**Setup:** example app `com.caplugins.health.example` on the iPhone 17 Pro simulator, iOS 26.5,
built against the iOS 27 SDK. Spike code in `ios/Sources/CapacitorHealthPlugin/Spike/` with bridge
methods `spikeRequestAuth`, `spikeWrite`, `spikeRead`, `spikeChanges`, `spikeDelete`,
`spikeRawValues`, driven from buttons in the example app. Results captured from the app's console
(`xcrun simctl launch --console-pty`). All data synthetic: flow days 2026-10-01 to 10-05 (+ a 6th),
written midnight to midnight local time (+05:30), day 1 flagged as cycle start.

### What worked as planned

- **Authorization:** `getRequestStatusForAuthorization` went `shouldRequest` (1) → `unnecessary` (2)
  after the sheet; `authorizationStatus(for:)` = `sharingAuthorized` (2). The sheet appeared from a
  Capacitor plugin call with no extra plumbing.
- **Write + read:** 5 `HKCategorySample`s saved in one `save(_:)` call and read back with value,
  dates, metadata and source intact. Source = `HKSource` name "Health Example", bundle id
  `com.caplugins.health.example`, plus `HKSourceRevision` version "1", productType `iPhone18,1`,
  OS 26.5. `device` is nil unless the writer sets one.
- **Upsert via sync identifier:** re-saving the same `HKMetadataKeySyncIdentifier` never duplicates.
  A higher `HKMetadataKeySyncVersion` replaced day 3 (medium → heavy).
- **Anchored changes with an opaque cursor:** `HKQueryAnchor` archived with `NSKeyedArchiver`
  (secure coding) → base64, **552 characters for one type**; decoding it and querying again returned
  exactly the new sample, and after a delete exactly one `HKDeletedObject`.
- **Delete:** `deleteObjects(of:predicate:)` with a UUID predicate deleted 1 and reported it.
- **Health app:** shows the 5 days under Cycle Tracking → Menstruation with the right values and the
  cycle-start marker on day 1.
- **Denied access:** "Don't Allow" still resolves `requestAuthorization` with `success: true`;
  `authorizationStatus` = `sharingDenied` (1). A read then returns **0 samples and no error**, even
  though samples from this bundle id exist (a previous install wrote them). A write fails with
  `"Not authorized"`. Matches R3: read denial is invisible.

### Surprises (design impact)

| # | Finding | Impact |
|---|---|---|
| S1 | **An equal `SyncVersion` also replaces.** Re-saving identical samples (same sync id, same version) deleted the old objects and inserted new ones with **new UUIDs** | Platform ids are not stable across upserts; `clientId` is the stable key. Docs: don't re-save unchanged samples, it churns `getChanges` |
| S2 | **A lower `SyncVersion` is silently ignored** but `save` still succeeds and the in-memory sample has a UUID that is never stored (a "phantom" id) | `saveSamples` can't return HealthKit's ids blindly. T15 resolves ids after saving by querying the sync identifiers (decision #28) |
| S3 | **A cursor-less anchored query returns everything, including tombstones**: 5 live samples plus 10 `HKDeletedObject`s for every replaced version | Confirms decision #17 (no cursor → only a fresh cursor). T17 must find a cheap way to get a "now" anchor without scanning all history |
| S4 | **`HKDeletedObject.metadata` keeps `HKMetadataKeySyncIdentifier` and `SyncVersion`** (other keys are dropped) | `getChanges().deleted` can carry `clientId` on iOS, as the API draft wanted |
| S5 | **An upsert appears in changes as delete + insert** (old UUID deleted, new UUID inserted) | As [Architecture](Architecture) assumed; docs must say so |
| S6 | **Booleans come back as `NSNumber` 0/1** (`__NSCFNumber`, not `__NSCFBoolean`): `HKMenstrualCycleStart` reads as `1`/`0` | Codecs can't infer bool vs number; the registry must declare each metadata key's type |
| S7 | **Metadata key raw values differ from symbol names** for iOS 8/9 keys: `HKMenstrualCycleStart`, `HKTimeZone`, `HKWasUserEntered`, `HKExternalUUID`, `HKSexualActivityProtectionUsed`. The sync keys match (`HKMetadataKeySyncIdentifier`, `HKMetadataKeySyncVersion`) | Pinned by `HealthKitRawValuesTests`; registry stores raw values |
| S8 | **Health shows the 10-05 sample as "6 Oct" and counts 6 entries for 5 samples.** Our samples end at the next local midnight, so the last one ends on Oct 6 | Midnight-to-midnight may not be what Apple Health writes or expects. T07 decides the expansion shape |
| S9 | **`simctl privacy` has no `health` service, and `reset all` does not reset HealthKit.** Uninstalling the app does (the sheet reappears on the next request) | [Development and Testing](Development-and-Testing) corrected |
| S10 | **Capacitor's iOS bridge logs every result** (`⚡️ TO JS {…}`) in debug builds, and the `--console-pty` capture truncates lines at ~4 KB | Same logging concern as Android (T21 README warning). Spike logs in chunks |

### Not covered here

- The exact `NSError` code for "Not authorized" (only the message was captured). T13 maps errors by
  `HKError.Code`.
- iOS 27's limited-history sheet and `getEarliestAuthorizedSampleDateForTypes:completion:` need the
  iOS 27 simulator (T13).
- What Apple Health itself writes for a period: see T07 below.

## T07: what Apple Health writes (2026-10-15)

Logged by hand in the simulator's Health app (iOS 26.5, zone +05:30), then read with the spike:

| How it was logged | Samples written | start / end | Value | `HKMenstrualCycleStart` | Other metadata |
|---|---|---|---|---|---|
| Menstruation → "+" (Add Data), Light, Start of Cycle left at "No", time 17:33 | 1 | 2026-10-15 17:33 = 17:33 (instantaneous) | 2 (light) | 0 | `HKWasUserEntered` = 1 |
| Cycle Tracking → "Select Period Days", Oct 10, 11, 12 | 3 | each day **12:00 local**, instantaneous | 1 (unspecified) | **0 on every day, including Oct 10** | `HKWasUserEntered` = 1 |

- No `HKTimeZone`, no sync identifier, source `com.apple.Health`.
- **Health doesn't need the flag.** After the single "Add Data" entry, Cycle Tracking treated Oct 15
  as a period start and predicted the following days, and the setup flow reported "last period
  started on 1 October 2026" from our app's samples. Periods come from Health's own gap logic.
- **S8 explained:** the "Select Period Days" calendar showed Oct **1–6** marked for our five
  midnight-to-midnight samples (Oct 1–5), because the Oct 5 sample ends at Oct 6 00:00. Health counts
  every day a sample's [start, end] touches.
- Not checked: how many blank days Health tolerates inside one period (Oct 1–6 and Oct 10–12, three
  blank days apart, look like two periods in the calendar). Our N = 2 rule splits them too.
- Getting there needs Cycle Tracking set up in Health (all questions skippable; notifications off).

## Android (T08, 2026-10-15)

**Setup:** example app `com.caplugins.health.example` on the `Pixel_7_Pro_API_34` emulator (Health
Connect built into the platform), `connect-client` 1.1.0, zone +05:30. Spike code in
`android/src/main/kotlin/com/caplugins/health/spike/` (`MenstruationSpike`, `SpikeRationaleActivity`)
with bridge methods `spikeRequestAuth`, `spikeGranted`, `spikeRevokeAll`, `spikeWrite`, `spikeRead`,
`spikeChanges`, `spikeDelete`, `spikePeriodLimit`, `spikeRawValues`, plus buttons in the example app.
Results captured from logcat (`Capacitor/Console`). All data synthetic: flow days 2026-10-01 to 10-05
(+ a 6th) at local noon, one period over the same days, two test periods in September.

### What worked as planned

- **Manifest check:** `PackageManager.getPackageInfo(…, GET_PERMISSIONS).requestedPermissions`
  sees the merged manifest. Requesting `READ_OVULATION_TEST` (not declared by the example app) was
  rejected with `MISSING_DECLARATION` before touching Health Connect. The check is needed because
  Health Connect itself fails silently (A1).
- **Permission flow:** `PermissionController.createRequestPermissionResultContract().createIntent(…)`
  + Capacitor's `startActivityForResult(call, intent, "callback")` + an `@ActivityCallback` that calls
  `contract.parseResult(resultCode, data)` works. No `ActivityResultLauncher` registration needed.
  `parseResult` and a follow-up `getGrantedPermissions()` agreed every time. Flow and period share
  `READ/WRITE_MENSTRUATION`, so the dialog shows one "Menstruation" row for read and one for write.
- **Rotation and backgrounding:** rotating the dialog keeps it and its state; Home then returning
  through **Recents** keeps it too, and the result arrives normally. With "Don't keep activities" on,
  the result still arrives: the Health Connect activity is translucent, so `MainActivity` only pauses
  and is never destroyed. (Process death while the dialog is open was not tested.)
- **Write + read:** 5 `MenstruationFlowRecord`s + 1 `MenstruationPeriodRecord` in one
  `insertRecords` call, read back with `clientRecordId`, `clientRecordVersion`, `dataOrigin` =
  our package, `recordingMethod` 3 (`Metadata.manualEntry(clientId, version)`), zone offsets intact,
  `device` null. Health Connect → Data and access → Cycle tracking → Menstruation lists them under
  "Health Example" ("Medium flow", "Heavy flow", "Period").
- **Upsert via `clientRecordId`:** re-inserting the same ids never duplicates; a higher version
  replaced day 3 (medium → heavy).
- **Changes:** one token per type (`ChangesTokenRequest(setOf(type))`); writes come back as
  `UpsertionChange` with the full record, deletes as `DeletionChange` with the record id, deletes by
  `clientRecordId` included. `changesTokenExpired` stayed false.
- **Period limit (step 6):** 1.1.0 `MenstruationPeriodRecord.<init>` runs
  `require(startTime.isBefore(endTime))` and `require(Duration.between(start, end) <= MAX_DURATION)`
  with `MAX_DURATION = Duration.ofDays(31)` (`javap -c` on the 1.1.0 AAR). At runtime exactly 31 days
  inserts; 31 days + 1 s throws `IllegalArgumentException("Period must not exceed 31 days")` and
  start = end throws `"startTime must be before endTime."`, both in the constructor, before any IPC.
  (androidx-main has since moved this check to the platform record on API 34+.)
- **`OvulationTestRecord.RESULT_HIGH` (step 6):** value 2; javadoc: "High fertility. Refers to a rise
  in estrogen or luteinizing hormone that may signal the fertile window". `RESULT_POSITIVE` (1) is
  "peak" fertility, the LH surge with ovulation expected in 10–36 hours. Values from `javap` on 1.1.0;
  javadoc from the `OvulationTestRecord.kt` source on androidx-main (same constants).

### Surprises (design impact)

| # | Finding | Impact |
|---|---|---|
| A1 | **Undeclared permissions fail silently.** Requesting one the manifest doesn't declare returns `RESULT_OK` immediately, no dialog, nothing granted | Confirms the `MISSING_DECLARATION` pre-check (R17, decision #9) |
| A2 | **No rationale activity → no dialog, no error.** Health Connect logs `PermissionsActivity: App should support rationale intent, finishing!` and returns `RESULT_OK` with nothing granted. On API 34 the `VIEW_PERMISSION_USAGE` / `HEALTH_PERMISSIONS` `activity-alias` **alone** was enough, declared in the **plugin's** manifest (merged into the app). The "privacy policy" link in the dialog opens that alias | Validates decision #19's placement. The Android ≤13 `ACTION_SHOW_PERMISSIONS_RATIONALE` filter was not testable here (no API ≤33 image); T14 ships both |
| A3 | **Two denials, then silence.** After "Don't allow" twice, every later request returns at once with nothing granted and no dialog. Health Connect delegates to the platform `GrantPermissionsActivity`, which sets `USER_SET|USER_FIXED` (Android's normal don't-ask-again rule). The cordova README's "3 requests" counts the silent third one | `requestAuthorization` can't tell "denied now", "suppressed" and "no rationale screen" apart (all `RESULT_OK` + no grants). Report exact grants; README tells apps to offer `openHealthSettings` when nothing new was granted |
| A4 | **Relaunching from the launcher icon kills the dialog.** Capacitor's template `MainActivity` is `launchMode="singleTask"`, which clears the Health Connect activity above it; the call resolves with no grants. Returning through Recents is fine | README note (T21); the result is still correct (nothing granted) |
| A5 | **Record ids are stable and derived from `clientRecordId`** (version-3 UUIDs; the same id came back after delete + re-insert). An equal `clientRecordVersion` replaces (`lastModifiedTime` moves) and keeps the id; a **lower** version is ignored silently and `insertRecords` returns the existing id | Unlike iOS (S1–S2), Android `saveSamples` can return `insertRecords`' ids directly; no post-save lookup |
| A6 | **`DeletionChange` has only the record id**, even for a delete by `clientRecordId` | `getChanges().deleted[].clientId` is iOS-only (S4); Android apps match deletes by `id` |
| A7 | **Changes collapse per record.** Five write calls touching the same six records since a token came back as one upsert per record, with its latest state, not in write order | Docs: changes are "current state of what changed", not an event log |
| A8 | **Tokens are tiny** (`"1"`, `"2"`, … on API 34), so a composite cursor of one token per type stays short (iOS: 552 chars per type) | No size concern for `{ v: 1, tokens }` |
| A9 | **Health Connect labels a period by the local dates of start and end, inclusive.** Our Oct 1 00:00 → Oct 6 00:00 period shows as "Oct 1 – 6 · Period (6 days)"; periods ending at the last day's 23:59:59.999 or at its noon show "Sep 1 – 5 · Period (5 days)". Same effect as iOS S8 | Decision #30: write periods ending inside the last day; read end-exclusive |
| A10 | **`revokeAllPermissions()` is deferred until the app process dies** (API 34 logs `PermissionControllerServiceImpl: Self revoked permissions`; it's the platform's revoke-self-on-kill). `getGrantedPermissions()` still lists them until then | If a revoke method is ever exposed, document it; for tests use `pm revoke` or force-stop |
| A11 | **Timestamps are stored at millisecond precision** (`LocalTime.MAX` came back as `.999`) | Codecs truncate to ms on both platforms; don't compare nanos |

### Testing recipes found

- Reset don't-ask-again: `adb shell pm clear-permission-flags com.caplugins.health.example
  android.permission.health.READ_MENSTRUATION user-set user-fixed` (repeat per permission); the
  dialog shows again. `dumpsys package <pkg> | grep health.` shows grants and flags.
- Tap by visible text instead of coordinates: `adb shell uiautomator dump` and parse `bounds` (works
  for Health Connect's own screens; the example app's WebView buttons are easier by coordinates).
- The AVD has **no lock screen** (`adb shell locksettings verify` succeeds), so it can run unattended.
