# Task log

The plugin was built from an ordered task list (T01–T55, plus maintainer tasks V1–V7). This page
summarizes the completed tasks, one line each, with their outcome. Decisions they produced are in
[Decisions](Decisions) under the same numbers the code cites. Open work (T51–T55 and the real-device
passes) is tracked as [GitHub issues](https://github.com/caplugins/capacitor-health/issues).

Version numbers are as planned at the time (M1 → 0.1.0, M2 → 0.2.0, M3 → 0.3.0). Since then M1 and
M2 merged into the first release, 0.1.0, and M3 became 0.2.0; see the [Roadmap](Roadmap).

Unless stated otherwise, "checked" means on iPhone 17 Pro simulators (iOS 27.0, iOS 26.5) and
Android emulators (API 34 with Health Connect built in; API 33 with the Health Connect app from
Play). Nothing has been run on a physical device yet.

## M0: Spike and scaffold (done 2026-10-15 – 2026-10-17)

| Task | Outcome |
|---|---|
| T01 · Scaffold the plugin | Scaffolded with `@capacitor/create-plugin` 0.22.0 (Kotlin); the Kotlin template puts sources in `android/src/main/kotlin/` |
| T02 · Align build config | House conventions applied; `connect-testing` pinned to 1.0.0-alpha03 (decision #26); iOS scripts pass `-packageAuthorizationProvider netrc` to avoid a keychain hang |
| T03 · Test runners and CI | Vitest, XCTest and JUnit runners plus a GitHub Actions workflow (unrun until the repo is on GitHub) |
| T04 · Example app runs on both platforms | `isAvailable()` and an example app shell; `available` on iOS 26.5 and API 34 |
| T05 · Read the borrowable code | Borrow notes in [Reference: Prior Art §G](Reference-Prior-Art#g-borrow-notes-t05-2026-10-15); policy "study, rewrite, don't copy" (decision #27) |
| T06 · iOS spike | `menstrualFlow` auth, upsert, changes and delete proven; findings S1–S10 in [Spike M0](Spike-M0); decision #28 |
| T07 · What Apple Health writes for a period | One instantaneous sample per day at local noon, cycle-start flag false on every day (decision #29) |
| T08 · Android spike | Permissions, upsert, changes and period limits proven; findings A1–A11 in [Spike M0](Spike-M0); decisions #30, #31 |
| T09 · Registry schema, codegen and coverage report | 44 M1 types; format #32, fields #33, symptom list #34, conservative `writable` #35; `registry:check` compares in memory; generated XCTest pins HealthKit raw values |
| T10 · Close M0 | Spike code deleted; M0 outcomes recorded (decision #36) |

## M1: Foundation + reproductive health (done 2026-10-17)

| Task | Outcome |
|---|---|
| T11 · Public API + web stub | M1 surface in `src/definitions.ts` (decision #37) |
| T12 · TypeScript validation layer | Every call validated and normalized in TS (decision #38) |
| T13 · iOS foundation | Errors, type gating, supported types, authorization (decision #39); iOS 27 limited history reports `earliestAuthorizedDates`; iOS 26.5 reports `menopausalState` unsupported |
| T14 · Android foundation | Errors, features, supported types, authorization, rationale screen (decision #39); Android ≤13 path checked on API 33 (decision #45); deletes skip missing and other apps' records (decisions #45–#47) |
| T15 · iOS generic read/write/delete | Codecs, unit conversion, paging cursor, sync-identifier upserts; round-trip button passes 24 checks on iOS 27 |
| T16 · Android generic read/write/delete | Codecs for all 8 M1 records, paging, upserts, deletes (decision #40); 54 JUnit tests; round-trip passes 24 checks |
| T17 · `getChanges` on both platforms | Composite cursors, expiry → `CURSOR_EXPIRED` (decision #41); six checks pass on iOS 27 and API 34 |
| T18 · Menstruation periods | iOS derivation and expansion, Android native records (decision #42); 14 fixtures pass |
| T19 · Register and verify every M1 type | [Acceptance M1](Acceptance-M1): every type passes on both platforms; the five #35 types stay read-only (decision #43); a period re-write bug fixed |
| T20 · Example app screens | Every M1 method reachable from the UI |
| T21 · README, setup docs, CHANGELOG | Type table generated into the README (decision #44) |
| T22 · Release candidate in fresh apps | `npm pack` → 75 files; fresh SPM and CocoaPods Capacitor 8.5 apps set up from the README alone pass a smoke test; README fix for periods merging with other apps' days |
| T23 · Expand M2 | M2 planned as T24–T38 |

## M2: Activity, vitals, body (done 2026-10-17)

| Task | Outcome |
|---|---|
| T24 · Registry v2 | Units table, aggregates, combined and aggregate-only types (decision #49) |
| T25 · Register the M2 types | 98 types; 19 read-only because HealthKit disallows sharing them (decisions #50, #51) |
| T26 · iOS M2 quantities and combined ids | Units, combined ids, series samples, exception-safe ranges (decision #51); acceptance on iOS 27 with no failures |
| T27 · Android generated adapters | Generated `QuantityAdapter`s for quantity records (decision #52); 91 JUnit tests |
| T28 · Android series records | Series read as points, writes one point per record (decision #53) |
| T29 · Blood pressure | One `bloodPressure` sample on both platforms; correlation members handled on iOS (decision #54) |
| T30 · Energy types | `basalEnergy`, `basalMetabolicRate`, `totalEnergy` with aggregate-only flags (decision #55) |
| T31 · `aggregate()` API and validation | Bucket shape and validation (decision #56) |
| T32 · iOS `aggregate` | Statistics collection queries; HealthKit de-duplicates overlapping sources (1,350 of 1,600 raw) (decision #57) |
| T33 · Android `aggregate` | Health Connect aggregates; steps de-duplicated by app priority, weights averaged across apps (decision #58) |
| T34 · `hk:` / `hc:` passthrough ids | `hk:` on iOS for unregistered identifiers; `hc:` rejects (decision #59) |
| T35 · M2 acceptance | [Acceptance M2](Acceptance-M2): every row passes or is documented; iOS 26.5 blood pressure authorization left for a device |
| T36 · Example app: aggregate and M2 screens | Aggregate screen, explore options, seed data with overlapping phone and watch steps |
| T37 · README, CHANGELOG, release candidate | `npm pack` → 82 files; fresh SPM and CocoaPods apps pass a smoke test with steps, heart rate and a daily steps aggregate; one "Authorization session timed out" seen on iOS 27 |
| T38 · Expand M3 | M3 planned as T39–T55; hygiene events stay in M4; `plannedExercise` and `activityIntensity` stay with the opt-in add-on |

## M3: Sleep, workouts, nutrition, mindfulness (T39–T50 done 2026-10-17/18 on `next`)

| Task | Outcome |
|---|---|
| T39 · Registry v3 | 42 nutrients, session `parts`, `sleepStage` and `mindfulnessSessionType` value sets; single nutrients aggregate-only on Android (decision #61) |
| T40 · Workout activity-type map | 101 activity ids (46 shared, 40 iOS-only, 15 Android-only) with indoor / swimming-location metadata pairs (decision #62) |
| T41 · Register hydration, nutrients, mindful sessions | 186 types; nutrient types generated from the nutrient table (decision #63) |
| T42 · Hydration, nutrients, mindful sessions on both platforms | Read / write / delete / changes / aggregate; no mindful-session aggregate on Android 14+ (decision #63) |
| T43 · Sleep sessions: model and iOS derivation | One-hour gap, per-source sessions, stage priority sweep; 12 fixtures (decision #64) |
| T44 · iOS sleep sessions | Time asleep as an `aggregate()` `duration` metric; matches Apple Health's Sleep view (decision #65) |
| T45 · Android sleep sessions | 24-hour look-back, `SLEEP_DURATION_TOTAL` (decision #66) |
| T46 · Workout model | Segment types, Health Connect's segment / lap rules, totals as samples (decision #67) |
| T47 · iOS workouts | `HKWorkoutBuilder`, totals split around pauses, pool-swim lap length (decision #68) |
| T48 · Android workouts | Totals per page, deletes skip unwritable totals, `EXERCISE_DURATION_TOTAL` (decision #69) |
| T49 · Workout routes | `NewWorkout.route` + `readWorkoutRoute()`, iOS route authorization, Android consent flow (decision #70) |
| T50 · Nutrition entries | Food correlations ⇄ `NutritionRecord`, Health Connect limits on both platforms (decision #71) |

## Maintainer tasks

| Task | State |
|---|---|
| V1 · Create the GitHub repo and push | Done: the repository (and this wiki) exist |
| V2 + V4 · Real-device pass before the first release | Open (GitHub issues) |
| V3 + V5 · Publish 0.1.0 and 0.2.0 | Merged into one step: publish 0.1.0 (M1 + M2) after the real-device pass |
| V6 · Real-device pass for M3 | Open (GitHub issue) |
| V7 · Publish M3 | Becomes the 0.2.0 release |
