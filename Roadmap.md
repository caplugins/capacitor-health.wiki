# Roadmap

> **Versioning note (2026-10-19).** The plans below were written with one npm minor version per
> milestone (M1 → 0.1.0, M2 → 0.2.0, M3 → 0.3.0, M4 → 0.4.0 … 1.0.0). Nothing was published under
> that plan, and the version numbers have since moved:
>
> | Milestone | Version | State |
> |---|---|---|
> | M1 + M2 | **0.1.0**, the first npm release | Implemented and verified on iOS 27 / 26.5 simulators and Android API 34 / 33 emulators; the real-device pass is open |
> | M3 | **0.2.0** | On the `next` branch: T39–T50 done, T51–T55 open |
> | M4 | **0.3.0** … 1.0.0 | Outlined below |
>
> Headings below carry the new numbers. Older pages ([Decisions](Decisions), [Task Log](Task-Log),
> the acceptance pages) keep the numbers they were written with. Open work is tracked in
> [GitHub issues](https://github.com/caplugins/capacitor-health/issues); completed tasks are summarized in the [Task Log](Task-Log).

Milestones in build order. Each one ends in something releasable (a tagged npm version) and is
"done" only when every type in it passes the per-type checklist in
[Development and Testing](Development-and-Testing#acceptance-checklist-per-type-used-by-the-roadmap).

Reproductive health comes first because it's the gap no other plugin fills. The generic machinery built for
it (registry, quantity/category paths, changes, upserts) then makes later milestones mostly
registry work.

## M0: Spike and scaffold (no public release)

**Done 2026-10-17** (T01–T10). Findings in [Spike M0](Spike-M0); outcomes in decisions
#26–#36. The plan as written before it started:

Goal: prove the hard parts on real platforms before committing to the API.

- Scaffold with the official generator (`npm init @capacitor/plugin@latest`, i.e.
  `@capacitor/create-plugin` 0.22+) into a **temp directory**, then move the files here. The
  generator wants an empty target directory, and this folder already held `docs/` and `scripts/`. Pass **`--android-lang kotlin`** (the default is Java). Package
  `@caplugins/capacitor-health`. The template already emits `Package.swift` + podspec at iOS 15 and
  Android compileSdk 36. Align the rest with the `@caplugins/capacitor-clevertap` plugin (docgen, verify
  scripts, lint configs, `rootProject.ext` overrides).
- Pin `connect-client` **1.1.0** (fits AGP 8.9 / compileSdk 36; the 1.2 alphas need AGP 9.1 /
  compileSdk 37), set plugin `minSdk 26`, and add `connect-testing` for `FakeHealthConnectClient`.
- Read the borrowable code before writing your own: kiwi `capacitor-health-connect` (Apache-2.0)
  and `cordova-plugin-health` (MIT) for Health Connect plumbing and manifest entries;
  `@kingstinct/react-native-healthkit` for HealthKit type modelling and its SDK-schema codegen.
  Keep licence headers and NOTICE attribution for anything copied.
- Spike on simulator and emulator:
  1. Request read+write for `menstrualFlow`; write 5 flow days; read them back; see them in the
     Health app / Health Connect with the example app as the source.
  2. Health Connect permission contract wired through Capacitor's activity result API.
  3. HealthKit anchored query + Health Connect changes token round-tripped through an opaque
     cursor string.
  4. Upsert via sync identifier / clientRecordId (write twice, one sample).
  5. What does Apple Health itself write for a flow day (start/end times, cycle-start flag)? Record
     the answer in [Decisions](Decisions); the iOS period derivation depends on it.
- ~~Decide the open **[decide]** points~~ Done in planning (decisions #12–#25); the spikes may
  still overturn them.
- Set up `registry/types.json` + codegen or drift tests, with the reproductive entries filled in.

## M1: Foundation + reproductive health → `0.1.0`

**Done 2026-10-17** (T11–T22) on simulators and emulators; results in [Acceptance M1](Acceptance-M1).
Ships in 0.1.0 together with M2.

- Availability, authorization (incl. Android history permission and iOS 27
  `earliestAuthorizedDate`), `MISSING_DECLARATION` checks,
  settings helpers, error codes, web stub.
- Generic quantity + category read/write/delete, `readSamples` paging, `getChanges`, source and
  device info, `clientId` upserts.
- Types: `menstrualFlow`, `menstruationPeriod` (derived on iOS), `intermenstrualBleeding`,
  `ovulationTest`, `cervicalMucus`, `sexualActivity`, `basalBodyTemperature`, `pregnancyTest`,
  `progesteroneTest`, `contraceptive`, `pregnancy`, `lactation`, `wristTemperature` (iOS) /
  `skinTemperature` (Android), cycle-irregularity flags (iOS read-only), `menopausalState` and
  bleeding during/after pregnancy / after menopause (iOS 18–27, gated), cycle symptoms (the 22
  Apple Health's Cycle Tracking offers, decision #34, iOS only). All 44 are in
  `registry/types.json` since T09.
- Fixture tests for period derivation. Example app screens for all of the above.
- README with setup for both platforms and the period derivation contract.

## M2: Activity, vitals, body → `0.1.0` (planned as 0.2.0)

**Done 2026-10-17** (T24–T37) on simulators and emulators; results in [Acceptance M2](Acceptance-M2).
Merged into the first release, 0.1.0.

The types every other health plugin has, so apps can drop their second plugin.

- `aggregate` (statistics with buckets, source de-duplication).
- Activity: steps, distance (+ iOS splits), active/basal/total energy, floors, wheelchair pushes,
  exercise/stand/move time (iOS), speed, power, cadence, VO2 max, elevation.
- Vitals: heart rate (series flattening on Android), resting HR, HRV (SDNN iOS / RMSSD both),
  walking HR average, SpO2, respiratory rate, body temperature, blood pressure (correlation ↔
  record), blood glucose.
- Body: weight, height, body fat, lean mass, BMI, waist, bone mass, body water mass.

## M3: Sleep, workouts, nutrition, hydration, mindfulness → `0.2.0` (planned as 0.3.0)

**In progress on the `next` branch.** Done there (2026-10-17/18): registry v3 with nutrients, the
workout activity-type map, hydration, single nutrients and mindful sessions, sleep sessions on both
platforms, workouts on both platforms, workout routes and nutrition entries (T39–T50; decisions
#61–#71). Open: `stateOfMind` (iOS), M3 acceptance, example app screens, README / CHANGELOG / release
candidate, and expanding M4 (T51–T55), plus a real-device pass.

- `sleepSession` (derived sessions on iOS, stages both sides).
- `workout` / exercise sessions: activity-type mapping table (HKWorkoutActivityType ⇄ Health
  Connect exercise types), totals, segments/laps; routes behind their own permission.
- `nutrition` (HK food correlation ⇄ NutritionRecord) and single dietary quantities; `hydration`.
- Mindful sessions (HK `mindfulSession` ⇄ HC `MindfulnessSessionRecord`), `stateOfMind` (iOS 18).

## M4: Everything else → `0.3.0` … `1.0.0` (planned as 0.4.0 … 1.0.0)

Use the coverage report from `scripts/` to find what's left. Expected:

- iOS-only specials: characteristics, ECG (read), audiogram, heartbeat series, vision prescriptions,
  scored assessments (GAD-7 / PHQ-9), medications (iOS 26, likely read-only), audio exposure, UV
  exposure, walking steadiness and gait metrics, time in daylight, falls, handwashing / toothbrushing,
  sleep apnea events, alcohol, insulin, inhaler use, environmental metrics.
- Android-only: activity intensity (needs a 1.2 `connect-client`), planned exercise, any records
  added to `connect-client` since.
- Android 17 framework-only records (R19): `MenstrualCyclePhaseRecord`, `SymptomRecord`,
  `AlcoholConsumptionRecord`. Use Jetpack if it has added them by then, otherwise a framework
  adapter gated on the SDK extension level. `SymptomRecord` completes the cycle-symptom mapping on
  Android.
- **Clinical-records add-on** (separate package, D6): HealthKit clinical records and Health Connect
  medical records / FHIR. Settle its packaging (separate npm package vs. opt-in pod subspec / Gradle
  flag) after the M0 App Store check.

**1.0.0** when every type both platforms expose is mapped (or explicitly listed as unsupported with
a reason), the API has been stable for one minor release, and at least one production app has
shipped with it.

## Later (not scheduled)

- Background: `enableBackgroundDelivery` (HKObserverQuery + background delivery entitlement) and an
  Android WorkManager helper using `READ_HEALTH_DATA_IN_BACKGROUND`, plus a `healthDataChanged`
  event. Names reserved in the API now.
- Live workout sessions.
- Capacitor 9 support when it ships.
