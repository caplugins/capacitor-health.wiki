# Prior art: existing health plugins

Researched 2026-10-15 during planning. Method: npm registry metadata and published tarballs (not READMEs), Apple's documentation JSON, the published `connect-client` AARs on Google Maven, and developer.android.com. Anything not confirmed against a primary source is marked **[unverified]**. Re-check before relying on version numbers; they move.

## A. Existing plugins

### A1. Capacitor / Cordova (npm registry data as of 2026-10-15)

| Package | Latest (date) | Capacitor peer | Platforms | Menstrual / reproductive | Maintenance |
|---|---|---|---|---|---|
| `@perfood/capacitor-healthkit` | 1.3.2 (2025-02-13) | `^4.0.0` | iOS | **None** (0 mentions in tarball) | Stale, still on Cap 4 peer |
| `capacitor-health` (mley) | 8.4.0 (2026-09-23) | `>=8.0.0` | iOS + HC (connect-client 1.2.0-alpha01, minSdk 26) | **None.** Types: steps, workouts, calories, distance, flights, HR, route, mindfulness, weight, height, body fat, lean mass, nutrition | Active |
| `@capgo/capacitor-health` | 8.11.12 (2026-10-15) | `>=8.0.0` | iOS + HC (connect-client 1.1.0, minSdk 26) | **No menstrual.** Has `basalBodyTemperature`, `appleSleepingWristTemperature`, `bodyTemperature`. Licence **MPL-2.0** | Very active |
| `@capacitor/health-fitness` (Ionic official) | 1.0.2 (2026-10-07) | Cap 8 | iOS (IONHealthFitnessLib ~2.0, iOS 15) + HC (ionhealthfitness-android, minSdk 26) | **None.** Types: steps, HR, sleep, weight, height, body fat, BP, glucose, SpO2, body temp, BMR, calories, distance, walking speed | New |
| `capacitor-health-connect` (ubie-oss) | 0.7.0 (2024-08-29) | `^5.0.0` | Android | Has reproductive record types (forked by kiwi, see below) | **Abandoned** |
| `@kiwi-health/capacitor-health-connect` | 0.0.43 (2026-09-29) | `^7.0.0` | **Android only** (connect-client 1.1.0, minSdk 26, Kotlin) | **Yes, all HC cycle records:** MenstruationFlow, MenstruationPeriod, IntermenstrualBleeding, CervicalMucus, OvulationTest, SexualActivity, BasalBodyTemperature. API: `checkAvailability`, `requestHealthPermissions({history})`, `readRecords`, `insertRecords`, `getChangesToken`/`getChanges`, `revokeHealthPermissions`. Licence Apache-2.0 | Active fork, but the peer dep is not Cap 8 yet |
| `@pianissimoproject/capacitor-health-connect` | 0.7.1 (2025-07-10) | – | Android | Another ubie fork **[unverified contents]** | Low |
| `@devmaxime/capacitor-health-connect` | 1.1.0 (2025-10-26) | – | Android | README mentions menstruation mapping only (1 file) **[unverified depth]** | Low |
| `@flomentumsolutions/capacitor-health-extended` | 0.8.3 (2026-02-05) | `>=8.0.0` | iOS + HC (1.2.0-alpha02, **default minSdk 36**) | None | Low |
| `@interval-health/capacitor-health`, `@krzysztofkostecki/capacitor-health`, `@asiriindatissa/capacitor-health`, `@felix-health/capacitor-health-data`, `@devmaxime/capacitor-healthkit`, `@hassankbrian/capacitor-healthkit` | various 2025–26 | – | – | **None** (0 "menstrua" hits in tarballs). Mostly forks of capgo or perfood | – |
| **`cordova-plugin-health`** (dariosalvi78) | **3.3.1 (2026-10-11)**; 3.3.0 on 2026-09-26 | Cordova (usable in Capacitor) | iOS (Obj-C) + HC (Java; `connect-client` default `1.2.0-alpha06`, overridable via `HEALTH_CONNECT_CLIENT_VERSION`) | **Yes:** `menstruation_flow` on both platforms (values unknown/light/medium/heavy, with `followsFlowInPeriod` mapped to `HKMetadataKeyMenstrualCycleStart`). `menstruation_period` on Android only. Also BBT, skin temp, Apple wrist temp. **No** cervical mucus, ovulation test, sexual activity or intermenstrual bleeding. It already ships the HC rationale activity, activity-alias and `<queries>` manifest entries. Uses `HKObserverQuery` and `enableBackgroundDelivery` on iOS. Android uses `BuildersKt.runBlocking` for every suspend call. MIT | Active again after a 2024–2026 gap |

**Verdict:** for iOS + Android **reproductive** coverage in a Cap 8 plugin, nothing is complete.
- cordova-plugin-health covers only flow and period.
- kiwi is Android-only, Cap 7 peer.
- A custom plugin is still justified. Kiwi (Apache-2.0) and cordova-plugin-health (MIT) can be borrowed from directly.

Sources: https://registry.npmjs.org/ (per-package), https://github.com/dariosalvi78/cordova-plugin-health, https://github.com/kiwi-health/capacitor-health-connect, https://github.com/Cap-go/capacitor-health, https://github.com/mley/capacitor-health, https://github.com/ionic-team/capacitor-health-fitness

### A2. Reference implementations in other ecosystems

| Library | Latest | Licence | Reproductive support |
|---|---|---|---|
| `@kingstinct/react-native-healthkit` (iOS only, Nitro modules, RN ≥0.79) | 16.2.0 (2026-10-12) | MIT | **Full.** Covers every HK reproductive category id: menstrualFlow, intermenstrualBleeding, infrequent/irregular/persistent/prolonged, cervicalMucusQuality, ovulation/progesterone/pregnancy test, sexualActivity, contraceptive, pregnancy, lactation, bleedingDuring/AfterPregnancy, **bleedingAfterMenopause**, vaginalDryness. Also both `CategoryValueMenstrualFlow` and `CategoryValueVaginalBleeding`, `MenstrualCycleStart` metadata, and already `getEarliestAuthorizedSampleDates` (iOS 27). Its types are generated from the SDK (`healthkit.generated.ts`, `healthkit-schema.json`), which is a good pattern to copy. |
| `react-native-health-connect` (matinzd, Android only) | 4.1.3 (2026-08-06) | MIT | **Full HC cycle set:** MenstruationFlow, MenstruationPeriod, IntermenstrualBleeding, CervicalMucus, OvulationTest, SexualActivity, BBT. connect-client 1.1.0, minSdk 26 |
| Flutter `health` (carp-dk) | 13.3.2 (2026-08-14) | MIT | **Only `MENSTRUATION_FLOW`** (read and write on both platforms; `writeMenstruationFlow` sets `HKMetadataKeyMenstrualCycleStart`). No other reproductive types. Android: connect-client 1.2.0-alpha02, minSdk 26, compileSdk 36 |

Sources: https://github.com/kingstinct/react-native-healthkit, https://github.com/matinzd/react-native-health-connect, https://pub.dev/packages/health (repo https://github.com/carp-dk/carp-health-flutter)

---


## F. Comprehensive plugins as design references

| | @capgo/capacitor-health 8.11.12 | capacitor-health (mley) 8.4.0 | Flutter `health` 13.3.2 | kingstinct RN HealthKit 16.2.0 | matinzd RN Health Connect 4.1.3 |
|---|---|---|---|---|---|
| Type model | One unified string union `HealthDataType` (28 camelCase names, e.g. `steps`, `heartRate`, `basalBodyTemperature`) with a fixed `HealthUnit` per type. Platform-only types are just documented | Narrow string unions per method (`RecordDataType = 'steps'\|'weight'…`); permissions as `'READ_STEPS'…` strings | One `HealthDataType` enum (~60 data types plus ~100 workout types) in SCREAMING_CASE. A README matrix shows iOS/Android support. Platform-only types throw or no-op; workout names are remapped across platforms | **Native identifiers 1:1** (`HKQuantityTypeIdentifier…`), with TS types generated from the SDK schema. Units are HK unit strings; `getPreferredUnits` is offered | **HC record names 1:1** (`'Steps'`, `'MenstruationFlow'`), with typed record shapes per name |
| Queries | `readSamples` (raw), `queryAggregated` (bucket hour/day/week/month, sum/avg/min/max), `queryWorkouts` | `queryRecords`, `queryAggregated`, `queryWorkouts`, `queryNutrition` (fixed-shape helpers) | `getHealthDataFromTypes` (raw), `getHealthIntervalDataFromTypes`, `getHealthAggregateDataFromTypes`, `getTotalStepsInInterval`, `getChangesToken`/`getChanges`. Results are deduplicated client-side | Per kind: `queryQuantitySamples(WithAnchor)`, `queryCategorySamples(WithAnchor)`, `queryCorrelationSamples`, `queryWorkoutSamples`, `queryStatisticsForQuantity`, `queryStatisticsCollectionForQuantity`, ECG, heartbeat series, state of mind, medications, activity summary, sources | `readRecords`, `readRecord`, `aggregateRecord`, `aggregateGroupByDuration/Period`, `getChanges`, `requestExerciseRoute` |
| Writes | `saveSample` | none except workouts permission | `writeHealthData` plus typed writers (`writeBloodPressure`, `writeMeal`, `writeMenstruationFlow`, `writeAudiogram`, `writeWorkoutData`, route builder) | `saveQuantitySample`, `saveCategorySample`, `saveCorrelationSample`, `saveWorkoutSample`… | `insertRecords`, `deleteRecordsByUuids`, `deleteRecordsByTimeRange` |
| Auth API | `requestAuthorization({read,write})` returns `{readAuthorized, readDenied, writeAuthorized, writeDenied, historyAccessAuthorized?}` (iOS read status cannot be truthful) | `requestHealthPermissions({permissions})` returns a per-permission map | `requestAuthorization(types, permissions: [READ\|WRITE\|READ_WRITE])` returns bool; `hasPermissions` returns bool? (null on iOS read). Separate history and background request/check methods | `requestAuthorization({toShare,toRead})`, `getRequestStatusForAuthorization`, `authorizationStatusFor` (share only), `requestPerObjectReadAuthorization`, `requestMedicationsAuthorization`, `getEarliestAuthorizedSampleDates` | `initialize`, `getSdkStatus`, `requestPermission([{accessType, recordType}])`, `getGrantedPermissions`, `revokeAllPermissions` |
| Background | – | – | Android background-read permission helpers | `enableBackgroundDelivery`, `configureBackgroundTypes` | – |
| Reproductive | **none** | **none** | **menstruation flow only** | **all HK types** | **all HC cycle types** |
| Licence | MPL-2.0 | MIT | MIT | MIT | MIT |

**Design takeaways for our plugin (synthesis):**
- Keep two layers:
  - (a) A native-faithful layer, kingstinct/matinzd style: `platformType` strings plus native value enums. This avoids lossy mapping.
  - (b) A small unified layer for common cross-platform types, Flutter/capgo style.
- Expose three query shapes: samples (paged), statistics/aggregates (bucketed), and changes (an iOS anchor or an HC token behind the same `getChanges(type, cursor)` call).
- The auth response must model the platform asymmetry: on iOS read status is `unknown`, on HC it is `granted`/`denied`. Include `earliestAuthorizedDate` (iOS 27) and `historyGranted`/`backgroundGranted` (HC).
- **Yes, the Capacitor ones still lack menstrual and reproductive types.**

Sources: tarballs of each package (npm/pub.dev), https://github.com/Cap-go/capacitor-health, https://github.com/mley/capacitor-health, https://github.com/carp-dk/carp-health-flutter, https://github.com/kingstinct/react-native-healthkit, https://github.com/matinzd/react-native-health-connect

---


## G. Borrow notes (T05, 2026-10-15)

Read from the published tarballs (`npm pack`): `@kiwi-health/capacitor-health-connect` 0.0.43,
`cordova-plugin-health` 3.3.1 and `@kingstinct/react-native-healthkit` 16.2.0. Licences checked
against each GitHub repo's LICENSE on the same day.

**Policy (decision #27):** study and rewrite; don't copy files. Nothing below is good enough to take
verbatim (every library has bugs in the parts we'd want). If a snippet or table *is* copied, the file
gets a header naming the source, and `THIRD_PARTY_NOTICES.md` gets the source's licence text:

| Source | Licence | Notice text if copied |
|---|---|---|
| kiwi / ubie-oss `capacitor-health-connect` | Apache-2.0 (appendix never filled in; no NOTICE file upstream) | "Portions derived from ubie-oss/capacitor-health-connect and kiwi-health/capacitor-health-connect, Apache License 2.0; modified." + the Apache-2.0 text. Mark changed files |
| `cordova-plugin-health` | MIT, "Copyright (c) 2015 Telerik" (author Dario Salvi) | "Portions derived from cordova-plugin-health, Copyright (c) 2015 Telerik and Dario Salvi, MIT License" + MIT text. **Never copy `src/ios/HKHealthStore+AAPLExtensions.m`** (Apple sample-code licence) |
| `@kingstinct/react-native-healthkit` | MIT, "Copyright (c) 2020 Robert Herber" (no LICENSE in the tarball; from GitHub) | "Portions derived from @kingstinct/react-native-healthkit, Copyright (c) 2020 Robert Herber, MIT License" + MIT text. Core logic lives in a separate package, `@react-native-healthkit/core`, not reviewed |

### What to study, by task

| Task | Where | Take | Avoid |
|---|---|---|---|
| T06/T13 iOS auth | kingstinct `ios/CoreModule.swift` `getRequestStatusForAuthorization` (L176), `requestAuthorization` (L196), `getEarliestAuthorizedSampleDates` (L94–123, gated `#if compiler(>=6.4)` + `#available(iOS 27)`) | Gating pattern for the iOS 27 API | Silently dropping unknown identifiers (`ios/Helpers.swift:98`); reject instead. cordova's `checkAuthStatus` uses `authorizationStatus` for **read** types, exactly what our rule forbids |
| T06/T15 identifiers | kingstinct `ios/Helpers.swift:21–69` | Build types from raw strings via `HKObjectType.quantityType(forIdentifier:)` / `categoryType(forIdentifier:)`: returns nil on older iOS, so no `#available` per identifier | `HKQuantityType(HKQuantityTypeIdentifier(rawValue:))` (iOS 15+ initializer that doesn't fail safely) |
| T06/T15 metadata | cordova `src/ios/HealthKit.m` `normalizeMetadata` (132–169); kingstinct `ios/generated/HealthkitGenerated.swift` | Metadata **raw values differ from symbol names** (`HKMetadataKeyMenstrualCycleStart` = `"HKMenstrualCycleStart"`); NSNumber can't tell bool from number, so keep a known-boolean key list from the registry | kingstinct's write path passes raw JS values through, never rebuilding `HKQuantity` / `Date` metadata |
| T15 serialization | kingstinct `ios/Serializers.swift` (samples L31–73, `serializeDevice` L236, `serializeSourceRevision` L253) | Field list for source, sourceRevision and all 8 `HKDevice` fields | Unit probing for quantity metadata (L92–208), which is lossy |
| T15 reads/deletes | kingstinct `handleHKNoDataOrThrow` (`ios/QuantityTypeModule.swift:295–307`); `deleteObjects` (`ios/CoreModule.swift:367–388`) | `errorNoData` → empty result; refuse deletes without a predicate | Forcing `.separateBySource` on every statistics query |
| T15 flow values | cordova `www/ios/health.js` 369–397 (read), 626–650 (write) | — | Its bugs: truthiness test on the cycle-start flag (stored `0` reads as a cycle start), value 5 `none` read back as `unspecified`, dates rounded to whole seconds, no iOS 18 `VaginalBleeding` handling. Our tests must cover each |
| T08/T14 permissions | kiwi `HealthConnectPlugin.kt` `requestHealthPermissions` / `handleRequestPermission` (L262–321); history permission feature check (L350–363) | The same contract + `startActivityForResult` + `@ActivityCallback` pattern we planned; `FEATURE_READ_HEALTH_DATA_HISTORY` check in try/catch | Deprecated `call.errorCallback`; cordova reports success if *any* permission was granted and shares one callback across concurrent calls |
| T14 availability / install | cordova `HealthPlugin.java` install prompt (170–179), `openHealthSettings` (185–199) | `market://details?id=com.google.android.apps.healthdata` with `setPackage("com.android.vending")` + `overlay` / `callerId` extras; `ACTION_HEALTH_CONNECT_SETTINGS` below API 34, `getHealthConnectSettingsAction()` from 34 | Treating `PROVIDER_UPDATE_REQUIRED` as "not installed" (we split it, T04) |
| T14 rationale activity | cordova `plugin.xml` 129–152, `PermissionsRationaleActivity.java` | The `activity-alias` block (`VIEW_PERMISSION_USAGE`, `HEALTH_PERMISSIONS`, `START_VIEW_PERMISSION_USAGE`) | A bare WebView with no back handling; we open the URL in the browser / a Custom Tab instead |
| T16 codecs | kiwi `Serializer.kt` (metadata L602–626; skin temperature shape in cordova `SkinTemperatureFunctions.java` 38–91) | `Metadata.manualEntry(id, version)` / `unknownRecordingMethod()` factories (1.1.0 API); skin temperature as baseline + deltas | kiwi: raw ints for cycle enums, `getInt` throwing on optional fields, units that don't round-trip (`kcal` out vs `kilocalories` in), no device / recordingMethod on output |
| T16 errors | kiwi `failsafe/ErrorClassifier.kt` cause-chain walk (L85–93), `RemoteException` matched by class name | Walk the cause chain; per-record conversion `try/catch` that skips and counts bad records | Keyword matching on messages as the primary signal; retrying `TransactionTooLargeException` with the same page size. The isolated-process fail-safe reader (`failsafe/`) writes health data unencrypted to `cacheDir` and conflicts with D4; not needed |
| T16/T17 paging, changes | kiwi `readRecordsLegacy` (L193–219), `getChanges` (L221–260) | — | Unbounded read-all loops; one token for all types; **never checking `changesTokenExpired`** (expired tokens silently return nothing): our `CURSOR_EXPIRED` is the fix |
| T14 threading | — | — | kiwi runs everything on the activity's Main-dispatcher `lifecycleScope` with no try/catch (an exception crashes the app and the call never settles); cordova wraps every call in `runBlocking`. Confirms decision #22 |
| T09 registry | kingstinct `src/generated/healthkit-schema.json` (121 quantity + 72 category identifiers with `ios`, `canonicalUnit`, `aggregationStyle`, `writeable`; 37 value enums with raw values; 71 metadata keys with value kinds) | Use as a **cross-check** for our SDK-header catalog (intro version, unit, aggregation, writeable) and as a source for enum raw values and metadata value kinds, read from a local `npm pack` at dev time, not vendored | Using it as the primary source: it has no deprecation data, no characteristic/correlation/series types, and no Health Connect side |
| M3 workouts / sleep | cordova `activities_map.md`, `ActivityMapper.java` (61 HC types), `WorkoutActivityConversion.m` (78 HK types), `sleep_map.md` | Cross-check for our HK ⇄ HC workout and sleep tables | Using them as the source of truth: they map through a lossy intermediate vocabulary; known bugs (Pickleball gated at iOS 14 instead of 17; `SleepFunctions.java:188` uses the session end for every stage) |

### Facts confirmed or corrected by this review

- `HKCategoryValueMenstrualFlow` **is** deprecated (iOS 9.0–18.0, `API_DEPRECATED_WITH_REPLACEMENT("HKCategoryValueVaginalBleeding")`, iOS 27 SDK header); kingstinct doesn't mark it.
- T09 cross-check (`scripts/crosscheck-kingstinct.mjs`, kingstinct 16.2.0): identifiers, iOS versions, units, aggregation styles and every M1 enum raw value agree with our SDK-header catalog. kingstinct's `rawKey` for `HKMetadataKeySyncIdentifier` / `SyncVersion` is `HKSyncIdentifier` / `HKSyncVersion`, but the runtime values are the symbol names (T06). Its `writeable` column is unreliable (e.g. `IrregularHeartRhythmEvent: true`, `AppleSleepingWristTemperature: true`), so don't import it (#35).
- The iOS 27 API is `getEarliestAuthorizedSampleDateForTypes:completion:` (a set of types in, a type→date dictionary out); docs corrected.
- `connect-testing` needs Kotlin ≥ 2.1 metadata (kiwi's `build.gradle`); we're on Kotlin 2.2.20.
- Neither Android library validates `MenstruationPeriodRecord` duration. T08 confirmed the limit: 31 days inclusive, enforced in the 1.1.0 constructor.
- cordova's README claims Health Connect limits an app to **3 permission requests** before the dialog stops showing. T08 (API 34): after **two** "Don't allow"s the third and later requests return silently with nothing granted (the platform's don't-ask-again rule), so the claim holds if the silent request is counted.
