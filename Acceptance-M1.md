# M1 acceptance (T19)

The per-type checklist from [Development and Testing](Development-and-Testing#acceptance-checklist-per-type-used-by-the-roadmap),
run on 2026-10-17 for all 44 M1 types with the example app's acceptance runner
(`example-app/src/acceptance.ts`, buttons "Run acceptance (access granted / denied)",
or `await window.example.runAcceptance('granted' | 'denied')` from DevTools).

For each writable type the runner takes a changes cursor, writes a sample with a `clientId`,
reads it back (the right `type`, `kind`, value, `source.id`, `recordingMethod: manual`,
`native.type`, `platform`), upserts it with `clientVersion: 2` and a different value (one sample,
new value), writes version 1 again (ignored), checks `getChanges` reports the upsert, deletes by
`clientId` (`deleted ≥ 1`, nothing left) and checks `getChanges` reports the deletion.
Read-only types must read without error and reject writes with `READ_ONLY_TYPE`; types missing on
the platform must reject with `UNSUPPORTED_TYPE`.

| Run | Where | Access |
|---|---|---|
| iOS, granted | iPhone 17 Pro simulator, iOS 27.0 | all 62 HealthKit topics granted (Health's own sheet) |
| iOS, denied | iPhone 17 Pro simulator, iOS 26.5 | fresh install, "Don't Allow" |
| Android, granted | `Pixel_7_Pro_API_34` emulator, Health Connect in the platform | all M1 permissions granted |
| Android, denied | same | every health permission revoked (`pm revoke`) |
| Android ≤13, granted | `Pixel_7_Pro_API_33` emulator (Android 13, Google Play image), Health Connect app 2026.09.03 from Play | all M1 permissions and history granted in the dialog |
| Android ≤13, denied | same | every permission removed in Health Connect's app permissions screen ("Allow all" off, then "Remove all"; `pm revoke` doesn't work there) |

Not covered here, by design:

- **Aggregation** ("0.2.0" below): `aggregate()` ships in 0.2.0 (M2). No M1 type is aggregatable yet
  (`TypeSupport.aggregatable` is `false`).
- **README type table**: written in T21; this file is the source for it.
- **Real devices** (Apple Watch data, other apps writing): the 0.1.0 real-device pass (old task V2, now a GitHub issue).

Findings fixed while running it: an iOS period re-written with a lower `clientVersion` deleted the
day the newer version had added (the stale write must leave it; fixed in T19). HealthKit disallows
sharing `wristTemperature` and the four cycle-deviation flags (decision #43).

## iOS

Granted run on iOS 27. The denied column comes from iOS 26.5, where `bleedingAfterMenopause` and
`menopausalState` are `UNSUPPORTED_TYPE` (`osVersion`, they need iOS 27); every other type read
empty and wrote `PERMISSION_DENIED`. A denied read is indistinguishable from no data: iOS hides read
access.

| Type | Registry | Read shape | Write round-trip | Upsert + stale version | Delete by clientId | getChanges | Access denied | Aggregation |
|---|---|---|---|---|---|---|---|---|
| `menstrualFlow` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `menstruationPeriod` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | n/a: follow `menstrualFlow` (#41) | ✓ read empty, write PERMISSION_DENIED | — |
| `intermenstrualBleeding` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `cervicalMucus` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `ovulationTest` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `sexualActivity` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `basalBodyTemperature` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | 0.2.0 |
| `wristTemperature` | ✓ read-only | ✓ (0 samples) | write → `READ_ONLY_TYPE` ✓ | — | — | — | ✓ read empty | 0.2.0 |
| `skinTemperature` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `pregnancyTest` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `progesteroneTest` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `contraceptive` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `pregnancy` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `lactation` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `bleedingDuringPregnancy` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `bleedingAfterPregnancy` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `bleedingAfterMenopause` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | — (osVersion) | — |
| `menopausalState` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | — (osVersion) | — |
| `infrequentMenstrualCycles` | ✓ read-only | ✓ (0 samples) | write → `READ_ONLY_TYPE` ✓ | — | — | — | ✓ read empty | — |
| `irregularMenstrualCycles` | ✓ read-only | ✓ (0 samples) | write → `READ_ONLY_TYPE` ✓ | — | — | — | ✓ read empty | — |
| `persistentIntermenstrualBleeding` | ✓ read-only | ✓ (0 samples) | write → `READ_ONLY_TYPE` ✓ | — | — | — | ✓ read empty | — |
| `prolongedMenstrualPeriods` | ✓ read-only | ✓ (0 samples) | write → `READ_ONLY_TYPE` ✓ | — | — | — | ✓ read empty | — |
| `abdominalCramps` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `acne` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `appetiteChanges` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `bladderIncontinence` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `bloating` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `breastPain` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `chills` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `constipation` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `diarrhea` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `drySkin` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `fatigue` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `hairLoss` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `headache` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `hotFlashes` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `lowerBackPain` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `memoryLapse` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `moodChanges` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `nausea` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `nightSweats` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `pelvicPain` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `sleepChanges` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |
| `vaginalDryness` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read empty, write PERMISSION_DENIED | — |

## Android

| Type | Registry | Read shape | Write round-trip | Upsert + stale version | Delete by clientId | getChanges | Access denied | Aggregation |
|---|---|---|---|---|---|---|---|---|
| `menstrualFlow` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read PERMISSION_DENIED, write PERMISSION_DENIED | — |
| `menstruationPeriod` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read PERMISSION_DENIED, write PERMISSION_DENIED | — |
| `intermenstrualBleeding` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read PERMISSION_DENIED, write PERMISSION_DENIED | — |
| `cervicalMucus` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read PERMISSION_DENIED, write PERMISSION_DENIED | — |
| `ovulationTest` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read PERMISSION_DENIED, write PERMISSION_DENIED | — |
| `sexualActivity` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read PERMISSION_DENIED, write PERMISSION_DENIED | — |
| `basalBodyTemperature` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read PERMISSION_DENIED, write PERMISSION_DENIED | 0.2.0 |
| `wristTemperature` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `skinTemperature` | ✓ | ✓ | ✓ | ✓ ✓ | ✓ | ✓ | ✓ read PERMISSION_DENIED, write PERMISSION_DENIED | — |
| `pregnancyTest` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `progesteroneTest` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `contraceptive` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `pregnancy` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `lactation` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `bleedingDuringPregnancy` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `bleedingAfterPregnancy` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `bleedingAfterMenopause` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `menopausalState` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `infrequentMenstrualCycles` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `irregularMenstrualCycles` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `persistentIntermenstrualBleeding` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `prolongedMenstrualPeriods` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `abdominalCramps` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `acne` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `appetiteChanges` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `bladderIncontinence` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `bloating` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `breastPain` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `chills` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `constipation` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `diarrhea` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `drySkin` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `fatigue` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `hairLoss` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `headache` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `hotFlashes` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `lowerBackPain` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `memoryLapse` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `moodChanges` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `nausea` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `nightSweats` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `pelvicPain` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `sleepChanges` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |
| `vaginalDryness` | ✓ | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform) | — | — | — | — | — | — |

Other apps' records, 2026-10-17 (decision #47): the second copy of the example app from the
Android 13 run below (application id `com.caplugins.health.example.other`) wrote two flow, one
basal body temperature and one period record on this emulator (Health Connect module
`com.google.android.healthfitness` 360915160). The example app sees them in `readSamples` with
that `source.id`, then:

| Delete call from the example app | Before the fix | After the fix (decision #47) |
|---|---|---|
| `ids: [the other app's id]` (flow, basal body temperature or period), or both of its flow ids | rejected `INVALID_ARGUMENT`: Health Connect threw `IllegalArgumentException` "… is not the owner for <id>", naming one id | `deleted: 0`, the records stay |
| `ids:` its own id mixed with the other app's ids and a missing id | rejected the same way; its own record wasn't deleted either | `deleted: 1`, only its own record goes |
| `clientIds:` the other app's clientIds (flow, basal body temperature or period) | `deleted: 0`, no error: clientIds are per app, so they're missing keys | same |
| a `startDate`–`endDate` range (flow, basal body temperature or period) covering both apps' records | deletes only its own, no error | same |

The other app's records were read back after every call (by the example app, and at the end by
the copy itself): all four stayed. Health Connect names the first of the other app's records in
its storage order, whatever the order of the ids passed, reports ownership even when a missing id
comes first, and still skips missing ids; with the fix each other app's id costs one more call.
In the background the copy could only read its own records ("Caller does not have permission to
read data … from other applications"); the app in the foreground read both. The round-trip (24),
`getChanges` (6), period (4) and granted acceptance checks (8 pass, 36 unsupported) pass with the
fix.

## Android 13 and lower (Health Connect app)

Run on 2026-10-17 on the API 33 emulator above, after the plugin's own checks (decision #45):
`isAvailable()` reported `notInstalled` before Health Connect was installed and every other call
rejected `NOT_INSTALLED`; `openHealthConnectInstall()` opened its Play page; after the install
`requestAuthorization` showed Health Connect's onboarding, then the permission dialog (types, then a
second page for history), and the dialog's privacy-policy link opened `privacyPolicyUrl` through the
`ACTION_SHOW_PERMISSIONS_RATIONALE` intent filter. The result reported all 7 types granted for read
and write and `historyGranted: true`.

The granted run matches the API 34 table, except `skinTemperature`:

| Type | Result on Android 13 |
|---|---|
| `menstrualFlow`, `menstruationPeriod`, `intermenstrualBleeding`, `cervicalMucus`, `ovulationTest`, `sexualActivity`, `basalBodyTemperature` | ✓ every step: write, read shape, upsert, stale version ignored, delete by clientId, `getChanges` upsert and deletion |
| `skinTemperature` | unsupported: `UNSUPPORTED_TYPE` (featureUnavailable). `connect-client` 1.1.0 only offers `FEATURE_SKIN_TEMPERATURE` on Android 14+ |
| the other 36 | unsupported: `UNSUPPORTED_TYPE` (notOnPlatform), as on API 34 |

The example app's round-trip (24 checks), `getChanges` (6) and period (4) checks pass there too.

Denied run, the same day: the 7 types reject both read and write with `PERMISSION_DENIED`, as on
API 34, and the other 37 reject with `UNSUPPORTED_TYPE` as above. Deleting (by ids or clientIds) and
`getChanges` reject `PERMISSION_DENIED` too, even for ids that don't exist: Health Connect checks the
permission before the ids. Access was removed in Health Connect's own screen (App permissions →
Health Example → "Allow all" off → "Remove all", data kept). `adb shell pm revoke` fails on
Android 13 with `IllegalArgumentException: Unknown permission: android.permission.health.…`: the
platform doesn't define health permissions, the Health Connect app keeps its own grants, so
`pm grant` doesn't work either. Removing access didn't kill the app: `checkAuthorization` in the
same process reported every type `notGranted` straight away.

Other apps' records, the same day: a second copy of the example app, built with the application id
`com.caplugins.health.example.other`, wrote flow, basal body temperature and period records. The
example app sees them in `readSamples` with that `source.id`, then:

| Delete call from the example app | Before the fix | After the fix (decision #46) |
|---|---|---|
| `ids: [the other app's id]` (flow, basal body temperature or period) | rejected `PERMISSION_DENIED`: "… doesn't own data points of the following UIDs: [id]" | `deleted: 0`, the record stays |
| `ids:` its own id mixed with the other app's ids and a missing id | rejected the same way; its own record wasn't deleted either | `deleted: 1`, only its own record goes |
| `clientIds: [a clientId only the other app used]` (flow or period) | `deleted: 0`: clientIds are per app, so it's a missing key | same |
| a `startDate`–`endDate` range (flow or period) covering both apps' records | deletes only its own (and its own period's day flows) | same |

Findings:

- **Fixed:** the Health Connect app rejects a delete by ids or clientIds when any of them doesn't
  exist ("Request contains invalid UID.") and deletes nothing, where Android 14 skips them. Every
  period re-write and delete failed, since they clean up day flows that may not exist. Deletes now
  skip missing keys on every version (decision #45); before the fix the period row failed at the
  upsert.
- **Fixed:** the Health Connect app rejects a delete by ids that names another app's record, with a
  `SecurityException` listing every such id, and deletes nothing, not even the caller's own ids in
  the same call. The plugin passed it on as `PERMISSION_DENIED`. Deletes now drop the named ids and
  retry the rest, so other apps' records are left alone and not counted, as documented (decision
  #46). The granted run, round trips, `getChanges` and period checks pass again with the fix.
  Android 14 rejects another app's id too, with a different error; see the Android section above
  (decision #47).
- **Seen once, not reproduced:** the first run's first `getChanges` call, right after Health
  Connect's first onboarding, returned `CURSOR_EXPIRED` for a cursor a few seconds old. It didn't
  recur in later runs, nor after clearing Health Connect's data and granting again. Apps handle it as
  any expired cursor: read everything again and start over without a cursor.
