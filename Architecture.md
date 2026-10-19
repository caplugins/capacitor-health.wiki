# Architecture and API design

**Status:** written at the end of M0 and extended through M3 (sleep, workouts, routes and nutrition sections). The open **[decide]** points were settled in the planning
session on Oct 15 (decisions #12–#25 in [Decisions](Decisions)). The M0 spikes confirmed them
and refined them with #28–#31 ([Spike M0](Spike-M0)); the registry format is #32. Any
change from here gets a new decision entry.

## Big picture

```
 App JS (Svelte, React, …)
   │  CapacitorHealth.readSamples({ type: 'menstrualFlow', … })
   ▼
 src/  ── TypeScript API, type vocabulary, shared validation, web stub
   │  Capacitor bridge (JSON)
   ├───────────────────────────────┐
   ▼                               ▼
 ios/Sources/CapacitorHealthPlugin  android/src/main/kotlin/com/caplugins/health
   ├ HealthPlugin.swift  (bridge)    ├ HealthPlugin.kt  (bridge, coroutine scope)
   ├ Generated/Registry  ◄─same ids─► ├ generated/Registry.kt
   ├ Codecs/ (sample ⇄ JSON)          ├ Codecs/ (record ⇄ JSON)
   ├ Queries/ (samples, stats,        ├ Queries/ (read, aggregate,
   │   anchored changes)              │   changes)
   ├ Special/ (workouts, sleep,       ├ Special/ (exercise, sleep,
   │   correlations, menstruation)    │   nutrition, menstruation)
   └ HKHealthStore                    └ HealthConnectClient
```

Three ideas carry the design:

1. **One type registry, mirrored on both platforms.** Each health type has a stable camelCase id
   (`steps`, `heartRate`, `menstrualFlow`) and a registry entry saying what it maps to on each
   platform, its kind, canonical unit, value enum and aggregation. The TypeScript union type, the
   Swift registry and the Kotlin registry are generated from one JSON file (`registry/types.json`,
   validated by `registry/schema.json`) by `scripts/gen-registry.mjs`; `npm run registry:check`
   fails on drift (#12, format #32).
2. **A small number of sample shapes.** Most of the ~250 platform types are "a number with a unit
   over a time range" or "an enum value over a time range". Those go through two generic code paths.
   Only a handful of types need bespoke code (workouts, sleep sessions, blood pressure, nutrition,
   menstruation periods, series records, HealthKit-only specials).
3. **The plugin stays stateless.** No caching, no scheduling. Cursors are opaque strings that the
   app stores. This keeps D4 (sync policy belongs to the app) honest.

### Unified only, or unified + native layer? (decided #13: unified + escape hatch)

The reference libraries split two ways: kingstinct (HealthKit) and matinzd (Health Connect) expose
**native types 1:1** and lose nothing; Flutter `health` and capgo expose **one unified list** and
are easier to use but lossy. Because D2 says "everything both platforms offer", a purely unified
API would either drop fields or grow a type per native quirk.

Recommendation: **unified ids as the main API, plus a lossless escape hatch:**

- every sample carries `native: { type: 'HKCategoryTypeIdentifierMenstrualFlow' | 'MenstruationFlowRecord', value?: number | string }`
  and native-only fields under namespaced `metadata` keys (mapping rule 3 in
  [Type Mapping](Type-Mapping#mapping-rules-apply-to-every-row));
- `type` also accepts a native identifier (`'hk:HKQuantityTypeIdentifierStepCount'`,
  `'hc:StepsRecord'`) for anything the registry hasn't unified yet. Generic quantity and category
  paths handle it with native units and values.

That keeps the common case simple and still covers every type from day one at the generic level.

## Type vocabulary

```ts
type HealthType =
  // generated from registry/types.json — illustrative subset
  | 'steps' | 'distance' | 'activeEnergy' | 'basalEnergy' | 'floorsClimbed'
  | 'heartRate' | 'restingHeartRate' | 'heartRateVariabilitySdnn' | 'heartRateVariabilityRmssd'
  | 'oxygenSaturation' | 'respiratoryRate' | 'bodyTemperature' | 'bloodPressure' | 'bloodGlucose'
  | 'weight' | 'height' | 'bodyFat' | 'leanBodyMass' | 'bmi'
  | 'sleepSession' | 'workout' | 'nutrition' | 'hydration'
  | 'menstrualFlow' | 'menstruationPeriod' | 'intermenstrualBleeding' | 'ovulationTest'
  | 'cervicalMucus' | 'sexualActivity' | 'basalBodyTemperature' | 'wristTemperature'
  | 'pregnancyTest' | 'progesteroneTest' | 'contraceptive' | 'pregnancy' | 'lactation'
  | 'menopausalState' | 'abdominalCramps' | 'bloating' | 'headache' | 'moodChanges' /* … */;
```

Naming rules:

- Use the **plain-English concept**, not either platform's name: `steps` (not `stepCount` /
  `StepsRecord`), `ovulationTest` (not `ovulationTestResult`).
- Types that exist on only one platform keep a neutral name and report `supported: false` on the
  other (e.g. `appleStandTime`, `wristTemperature`; Health Connect's `activityIntensity`). Don't
  prefix with `apple`/`hc` unless Apple's own name has it (Apple-computed metrics like
  `appleExerciseTime` keep the prefix, since that's what they are).
- Where one platform splits a concept and the other doesn't, the registry maps one id to several
  native types. Example: `distance` = HealthKit `distanceWalkingRunning` + `distanceCycling` + …
  vs. Health Connect `DistanceRecord`. **Decided (#14): both.** Expose the HealthKit splits as their own ids
  (`distanceWalkingRunning`, `distanceCycling`, …, unsupported on Android) **and** a combined
  `distance`, or only the splits. Recommendation: both, since Android apps want one distance and
  iOS apps want the split.

The full mapping table is [Type Mapping](Type-Mapping).

### Registry entry

The format is [registry/schema.json](https://github.com/caplugins/capacitor-health/blob/main/registry/schema.json) (#32, units / aggregates / combined ids
added by #49). Abridged real entry and the
value set it uses:

```jsonc
"valueSets": {
  "bleeding": {
    "values": ["unspecified", "light", "medium", "heavy", "none"],
    "ios": { "enum": "HKCategoryValueVaginalBleeding", "minOS": "18.0",       // raw values identical to the deprecated HKCategoryValueMenstrualFlow
             "map": { "unspecified": 1, "light": 2, "medium": 3, "heavy": 4, "none": 5 } },
    "android": { "constants": "MenstruationFlowRecord",
                 "map": { "unspecified": "FLOW_UNKNOWN", "light": "FLOW_LIGHT", "medium": "FLOW_MEDIUM", "heavy": "FLOW_HEAVY", "none": null } }
  }
},
"types": [{
  "id": "menstrualFlow", "kind": "category", "group": "reproductiveHealth", "values": "bleeding",
  "fields": { "isCycleStart": { "type": "boolean",
    "ios": { "metadata": "HKMetadataKeyMenstrualCycleStart", "key": "HKMenstrualCycleStart", "requiredOnWrite": true },
    "android": { "computed": "decision #16" } } },
  "ios": { "identifier": "HKCategoryTypeIdentifierMenstrualFlow", "minOS": "9.0", "writable": true },
  "android": { "record": "MenstruationFlowRecord", "time": "instant", "valueProperty": "flow", "writable": true,
               "readPermission": "android.permission.health.READ_MENSTRUATION",
               "writePermission": "android.permission.health.WRITE_MENSTRUATION" }
}]
```

Kinds: `quantity` (number + unit), `category` (one value from a value set), `event` (no value,
only start/end: `pregnancy`, `intermenstrualBleeding`), `special` (bespoke code in `Special/`, still
registered: `menstruationPeriod`, `skinTemperature`). Generated outputs: `src/generated/registry.ts`
(`HealthType`, `REGISTRY`, `VALUE_SETS`), `ios/…/Generated/Registry.generated.swift`,
`android/…/generated/Registry.kt`, and an XCTest pinning every HealthKit raw value. Workflow: edit
`registry/types.json`, run `npm run registry:gen`, commit the outputs.

Registry v3 (#61) adds what M3's sessions and meals need: a top-level `nutrients` table (unified
nutrient id → canonical unit, HealthKit `dietary*` identifier, `NutritionRecord` property and its
`*_TOTAL` metric; generated as `NUTRIENTS` / `Nutrient` in TypeScript, `Registry.nutrients` in Swift,
and in Kotlin a nutrient table plus a `NutritionRecord` builder that names every property, so the
compiler checks them), `parts` on special types for their child arrays (sleep `stages`, workout
`segments` / `laps`) with the value set each child uses, and the groups `sleep`, `nutrition` and
`mindfulness`. Android feature gates stay `android.feature` (`FEATURE_MINDFULNESS_SESSION`).

Every mapping detail (value maps, units, read-only flags, min OS) lives in the registry, so
reviewers can check correctness in one place.

## Data model

All dates cross the bridge as **ISO 8601 strings with offset** (`2026-10-15T08:00:00+05:30`). Every
sample also carries `zoneOffset` when the platform has it (Health Connect always; HealthKit when
`HKMetadataKeyTimeZone` was set).

```ts
interface SampleBase {
  id: string;                // platform UUID (HK) / record id (HC)
  type: HealthType;
  startDate: string;
  endDate: string;           // = startDate for instantaneous records
  zoneOffset?: string;       // "+05:30"
  source: { id: string; name?: string };          // bundle id / package name
  device?: { manufacturer?: string; model?: string; type?: string };
  recordingMethod?: 'manual' | 'automatic' | 'active' | 'unknown';
  clientId?: string;         // only if the writing app set one (HK sync identifier / HC clientRecordId)
  clientVersion?: number;
  metadata?: Record<string, string | number | boolean>;   // passthrough of non-sensitive native metadata
  platform: 'ios' | 'android';
}

interface QuantitySample extends SampleBase { kind: 'quantity'; value: number; unit: string; }
interface CategorySample extends SampleBase { kind: 'category'; value: string; }   // normalized enum value
// Special shapes, one per bespoke type:
interface MenstrualFlowSample extends CategorySample { isCycleStart?: boolean; }  // iOS flag; Android rule in decision #16
interface MenstruationPeriod extends SampleBase { derived: boolean; flowSampleIds?: string[]; }
interface BloodPressureSample extends SampleBase { systolic: number; diastolic: number; unit: 'mmHg'; bodyPosition?: string; measurementLocation?: string; }
interface SleepSession extends SampleBase { stages: { stage: SleepStage; startDate: string; endDate: string }[]; title?: string; notes?: string; derived: boolean; stageSampleIds?: string[]; }  // see src/definitions.ts
interface WorkoutSample extends SampleBase { activityType: WorkoutActivity; title?: string; notes?: string; totals: { energy?: number; distance?: number }; segments: { startDate: string; endDate: string; segmentType?: string; repetitions?: number }[]; laps: { startDate: string; endDate: string; length?: number }[]; activities?: { activityType: WorkoutActivity; startDate: string; endDate: string }[]; hasRoute: boolean; }  // see src/definitions.ts
interface NutritionSample extends SampleBase { name?: string; mealType?: MealType; nutrients: Partial<Record<Nutrient, number>>; }
```

### Units

- Each type has a **canonical unit** in the registry (SI-leaning, matching HealthKit's header
  comments: `count`, `m`, `kcal`, `kg`, `degC`, `count/min`, `%`, `mmHg`, `mg/dL`, `mL`, …). Reads
  return the canonical unit by default; callers may pass `unit` from the type's allowed list and the
  native side converts (`HKUnit` on iOS, the typed `Length`/`Energy`/`Mass`/… units on Android).
- Percentages: always `0–100` across the bridge (HealthKit stores 0–1). Decided (#15).

### Series records (Android) vs. discrete samples (iOS)

Health Connect stores some types as one record with many points (`HeartRateRecord.samples`,
`StepsCadenceRecord`, `SpeedRecord`, `PowerRecord`, `CyclingPedalingCadenceRecord`). HealthKit
stores one sample per point (or `HKQuantitySeriesSample`).

- **Read:** flatten to one `QuantitySample` per point, with `id` = `${recordId}#${index}` and
  `seriesId` = the record id, so apps see the same shape on both platforms.
- **Write:** the plugin groups consecutive points of the same type and source into one series
  record on Android, and writes discrete samples on iOS.

### Interval concepts that only one platform models as an object

| Concept | iOS | Android | Plugin behaviour |
|---|---|---|---|
| Menstruation period | Doesn't exist. Flow samples per day; `HKMetadataKeyMenstrualCycleStart` marks day 1 | `MenstruationPeriodRecord` (start, end) | iOS: derive periods from flow samples on read, expand into flow samples on write (rules below). Android: native records |
| Sleep session | Category samples per stage (`inBed`, `asleepCore`, …); `inBed` overlaps the others | `SleepSessionRecord` with `stages` that don't overlap | iOS: derive sessions per source, split by gaps longer than an hour (`derived: true`); write one sample per stage plus an `inBed` span (rules below). Android: native records |
| Blood pressure | Correlation of two quantity samples | `BloodPressureRecord` | One `bloodPressure` sample both sides |
| Food / nutrition | `HKCorrelation` (food) of dietary quantity samples | `NutritionRecord` with ~40 nutrient fields | One `nutrition` sample both sides. Also expose single nutrients (`dietaryProtein`, …) as plain quantity types on iOS |

### Menstruation period derivation (iOS)

HealthKit facts this relies on (Apple docs, confirmed Oct 15): `HKMetadataKeyMenstrualCycleStart`
is **required on every `menstrualFlow` sample**, `true` on the sample that starts a period and
`false` on the rest. Writers may store a period as **one sample per day** or as **one sample
spanning the whole period** (key = true). Both shapes must be handled on read.

**What Apple Health itself writes** (T07, iOS 26.5 simulator, decision #29): one **instantaneous**
sample per day (start = end), at **local noon** for days picked in Cycle Tracking's period calendar
(value `unspecified`) or at the chosen time for an "Add Data" entry; `HKMenstrualCycleStart` =
**false on every sample, including the first day of a new period**; `HKWasUserEntered` = true; no
`HKTimeZone`. Health works out periods itself (from gaps), so the flag can't be relied on. Health
also counts a sample as covering **every local day its [start, end] touches**: a sample ending at
exactly midnight also marks the next day (T06 S8).

Read (flow samples → periods):

1. Fetch `menstrualFlow` samples in the range, plus a look-back window (default 15 days) so a
   period straddling the range start isn't cut.
2. Sort by start date. Ignore samples whose value is `none`. Map each sample to local days (in its
   `HKTimeZone` if present, else the device's zone): an instantaneous sample covers the day of its
   start; a sample with duration covers every day from its start through the day of
   `end − 1 ms` (end-exclusive, so midnight-to-midnight third-party samples don't spill into the next
   day, unlike Health's own display). Multi-day samples keep their flag on the first day.
3. A flow day more than **N days** after the previous flow day (default N = 2, i.e. at most one blank
   day inside a period) starts a new period. A sample with `isCycleStart = true` also starts one.
   **The gap rule is primary**: Apple Health writes `false` even on day 1 (T07).
4. A period ends at the last flow day before the next start or gap.
5. Return `{ startDate, endDate, derived: true, flowSampleIds, source }`. When samples in one period
   come from different sources, `source` is the source of the first day; all ids are listed.

Write (period → flow samples): one `menstrualFlow` sample per day from start to end (inclusive),
**instantaneous at local noon** in the period's time zone, matching Apple Health (#29), with
`HKMetadataKeyTimeZone` set to that zone. Value `unspecified` unless the caller gives per-day flow,
`isCycleStart = true` on day 1 (Apple's documented meaning; Health shows it as the start) and an
explicit `false` on every other day (the key is required on every sample). All
samples share a `clientId` prefix (`${period.clientId}:${yyyy-mm-dd}`) so re-writing the same
period upserts instead of duplicating, and shrinking a period deletes the dropped days.

Android (#30) keeps native `MenstruationPeriodRecord`s but uses the same day semantics. On write,
`startTime` is local midnight of the first day and `endTime` is the last day's 23:59:59.999 in the
same zone, because Health Connect labels a period by the local dates of start and end inclusive (an
end at the next midnight shows an extra day, T08 A9). On read, the last day is the local date of
`endTime − 1 ms` (end-exclusive, as on iOS). More than 31 days, or start = end, is
`INVALID_ARGUMENT`.

These rules are a contract. Put them in the README and cover them with fixture tests
([Development and Testing](Development-and-Testing)).

### Sleep session derivation (iOS)

Decision #64; fixtures in `fixtures/sleep`. HealthKit facts this relies on: sleep is
`sleepAnalysis` category samples, one per stage, and **in bed is meant to overlap the asleep
stages** ("To represent the user being both in bed and asleep, use two or more samples with
overlapping times", `HKCategoryValueSleepAnalysis` in the iOS 27 SDK's `HKCategoryValues.h`). Health
Connect's `SleepSessionRecord` is the opposite: its stages must start before they end, lie inside the
session and touch at most (constructor checks in `connect-client` 1.1.0). The unified session takes
Health Connect's shape, so a session read on iOS can be written to Android unchanged.

Read (samples → sessions):

1. Fetch `sleepAnalysis` samples overlapping the range widened by **24 hours** either side, so a
   session crossing the range's edge is returned whole.
2. Group by source (bundle identifier). Apple Watch and the iPhone are different sources, so the
   iPhone's sleep-schedule in-bed sample and the Watch's stages are two sessions; nothing is merged
   across apps (Health Connect keeps one record per app too, and de-duplicates by app priority).
3. Within a source, samples whose `clientId` is `<id>:inBed` or `<id>:<n>`, when the source has an
   `<id>:inBed` sample, are one session per `<id>`: sessions the plugin wrote read back as written,
   even 30 minutes apart.
4. The other samples, in start order, join the current session when they start **at most one hour**
   after the latest end so far; a longer gap starts a new session. An hour keeps a night together
   when Apple Watch stops recording for a while (the "split night"), and still separates a nap or a
   second sleep. Midnight and DST don't matter: sessions are instants, not local days.
5. The session runs from its earliest sample start to its latest end. Its stages don't overlap:
   between any two sample boundaries the most specific covering stage wins (`light` / `deep` / `rem`,
   then `awake`, then `asleep`, then `inBed`; ties go to the earlier start, then the lower id), and
   neighbouring pieces of one sample merge. So in-bed time that no other stage covers becomes `inBed`
   stages (Health Connect's "awake in bed"), and time no sample covers is a gap. Zero-length samples
   add no stage.
6. Return `{ id, startDate, endDate, source, derived: true, stages, stageSampleIds }` for sessions
   overlapping the range; `id` is the earliest sample's (for a written session, its `inBed`
   sample's), and a written session also has its `clientId` and the `inBed` sample's version.

Data from before iOS 16 has only in bed, asleep (raw value 1, which iOS 16 renamed
`asleepUnspecified`) and awake, and derives the same way. `light`, `deep` and `rem` can't be written
on iOS 15 (HealthKit raises an exception, #59).

Write (session → samples): one `inBed` sample spanning the whole session (`<clientId>:inBed`), then
one sample per other stage in time order (`<clientId>:0`, `:1`, …), each with the session's version.
`inBed` stages the caller passes fold into the span. Reading the samples back gives the session
again, except that time the stages left uncovered comes back as `inBed`. Writing the same `clientId`
again replaces the stages and deletes this app's stage samples with that prefix the new write no
longer has. `title` and `notes` have no HealthKit field and reject on iOS (`valueUnsupportedOnPlatform`).

The rest of the iOS contract (decision #65): reads page by session start, like periods. Deleting by
session id, `clientId` (every own sample with that prefix, all time) or range deletes this app's
samples of the matched sessions and counts sessions. A re-write looks 14 days either side of the new
session for stale stages. `getChanges` anchors on `sleepAnalysis`, derives the sessions holding the
changed samples (read around them, 24 hours either side) and reports deleted sample ids, with a
written session's `clientId` for its stages; a lone deleted stage can't be placed, since tombstones
have no dates. `aggregate()` serves `duration` (registry `ios.metrics`): seconds in asleep stages,
united across sources so overlapping apps count once, `nil` for a bucket no session overlaps. Light,
deep and REM reject on iOS 15 before HealthKit can raise its exception.

### Sleep sessions (Android)

Decision #66. A session is a `SleepSessionRecord` (`SleepSessions.kt`): stages map one to one through
`sleepStage`, `title` / `notes` are unified fields, `derived: false`. Decoding checks the stage rules
again (`endNotAfterStart`, `outsideSession`, `stagesOverlap`) so the record's constructor never throws.
Health Connect matches interval records by start time and sessions have no maximum length, so reads
query from 24 hours before the range and keep sessions ending after its start (the iOS derivation's
window). `aggregate()` `duration` is `SLEEP_DURATION_TOTAL` (registry `android.aggregates`): session
time minus `AWAKE`, `AWAKE_IN_BED` and `OUT_OF_BED` stages, clipped to the bucket, counting only apps
on the user's sleep priority list (checked on API 34 and 33).

### Workouts

Decisions #67 (model), #68 (iOS), #69 (Android) and #70 (routes). A workout is one finished session:
HealthKit's `HKWorkout`, Health Connect's `ExerciseSessionRecord`. No live sessions.

| Part | iOS | Android |
|---|---|---|
| `activityType` | `HKWorkoutActivityType` + indoor / swimming-location metadata ([Type Mapping §4b](Type-Mapping#4b-workout-activity-types)) | `EXERCISE_TYPE_*` |
| `title`, `notes` | — (reject `valueUnsupportedOnPlatform`) | stored |
| `segments` | `pause` ⇄ a pause event and its resume event (motion pauses read as pauses); any other ⇄ an untyped segment event | `ExerciseSegment` (`segmentType`, `repetitions`) |
| `laps` | lap events, `length` in `HKMetadataKeyLapLength` | `ExerciseLap` (`length`) |
| `activities` | iOS 16 `HKWorkoutActivity` | — (reject) |
| `totals` | `HKWorkout` statistics of the associated active energy and distance samples | the session app's `ActiveCaloriesBurnedRecord` / `DistanceRecord`s over the session, prorated |
| `hasRoute` | an `HKWorkoutRoute` is associated | `ExerciseRouteResult` is `Data` or `ConsentRequired` |

**Validation** (`newWorkout` in `src/validate.ts`, both platforms): an end after the start; an
activity this platform stores (`WORKOUT_ACTIVITIES`); segments, laps and activities each start
before they end, lie inside the workout and don't overlap others of their kind (segments and laps may
cross each other), the rules of Health Connect's constructors; lap lengths and totals 0–1,000,000 (m,
kcal). On Android a segment's type must fit the activity (`WORKOUT_SEGMENTS`, the registry's copy of
`ExerciseSegment.isCompatibleWith`): boot camp, HIIT and other take any segment, pause, rest,
stretching and other fit any activity, and 20 activities list their own. The checks are shared with
sleep stages (`sessionChildren`).

**Totals and the samples around a workout.** HealthKit associates samples with a workout; Health
Connect has no association, so the plugin uses the session's app and time instead. Written totals are
samples of their own (`activeEnergy` and the activity's distance type, added to the `HKWorkoutBuilder`
on iOS; records on Android), with `clientId`s `<clientId>:energy` / `<clientId>:distance` when the
workout has one, so re-writes replace them and drop totals the new version lacks. Deleting a workout
deletes those samples too (iOS: this app's samples associated with it; Android: this app's active
calories and distance records spanning exactly the session). Anything else recorded during a workout
(heart rate, steps) stays independent: apps read it by the workout's time range.

**iOS** (decision #68; `Special/WorkoutCodec.swift`, `WorkoutPlan.swift`, `Workouts.swift`):

- Reads go through the generic paged query; each page is encoded with one concurrent route query per
  workout for `hasRoute`, so workout read access includes `workoutRoute`. Totals are
  `statistics(for:)` (iOS 16+) of active energy and of every distance type, else the deprecated
  workout totals.
- Writes use `HKWorkoutBuilder` after the batch save of the other samples; a failing step discards the
  builder. Write access to the totals' types is checked first (`PERMISSION_DENIED` with the type).
- Workout statistics exclude paused time, so a total is split over the stretches between pause
  segments, in proportion to their length (`<clientId>:energy`, `:energy:1`, …), and reads back as
  written. Distance goes to the activity's type, registry `workoutActivities.<id>.ios.distance`.
- HealthKit raises an exception for a pool swim with lap events and no positive lap length on the
  workout: on iOS a pool swim's laps must share one length above 0 (`poolLapLength`), written as the
  workout's `HKMetadataKeyLapLength`, and read back into laps without their own.

**Android** (decision #69; `Workouts.kt`, totals and deletes in `Samples.kt`):

- `activityType` through the registry's `workoutActivities` (unknown exercise types read as `other`,
  the raw value in `native.value`); segments (`UNKNOWN` ⇄ no `segmentType`, `repetitions` when above
  0) and laps sorted by start; empty `title` / `notes` dropped. Decoding repeats the TS checks with
  the caller's indexes, including `segmentNotAllowed` from the generated `Registry.WorkoutSegments`
  (JUnit checks it against the constructor for every activity × segment pair), so
  `ExerciseSessionRecord`'s constructor never throws.
- Reads look back 24 hours (as sleep, #66). Totals are computed per page: each app's sessions are
  read in windows from a day before to a day after, merged where they meet, one `readRecords` per
  window and type with the session's `DataOrigin`, and records are prorated by overlap. A
  `SecurityException` (no read access) leaves that total out. `getChanges` fills them the same way.
- Writes: totals become an `ActiveCaloriesBurnedRecord` / `DistanceRecord` spanning the session in
  the same insert, after a `getGrantedPermissions()` check (`PERMISSION_DENIED` with the type).
  With a `clientId`, this app's sessions 14 days either side are searched for the old version; unless
  it's newer, the `<clientId>:energy` / `:distance` the new write lacks are deleted.
- Deletes: before the sessions, this app's totals of the targets (by derived clientIds; for sessions
  without a clientId, this app's records spanning exactly the session), only in types it may write.
  Sessions by id are read with `readRecord` to learn their app and clientId; `deleted` counts sessions.
- `aggregate()` `duration` is `EXERCISE_DURATION_TOTAL` (registry `android.aggregates`).

**Routes** (decision #70; `WorkoutRoutes.swift`, `WorkoutRoutes.kt`). `NewWorkout.route` takes
`WorkoutRouteLocation`s checked in TS and again natively against `ExerciseRoute`'s rules (each point
at or after the start and before the end, distinct times, latitude ±90, longitude ±180, accuracies
≥ 0; read from `connect-client` 1.1.0 by constructing records on the JVM), sorted by time.
`readWorkoutRoute({ workoutId })` returns `{ locations }`.

- **iOS:** after `finishWorkout`, an `HKWorkoutRouteBuilder` inserts the `CLLocation`s and finishes
  with the workout (sync id `<clientId>:route` with the workout's version); if that fails the workout
  and its totals are deleted again. A missing horizontal accuracy is written as 0 (Core Location
  reads a negative one as an invalid point), a missing altitude as vertical accuracy -1, and reads
  report only the parts Core Location marks valid. Re-writes without a route delete this app's
  `<clientId>:route` within 14 days (versions not above). Reading queries the workout by UUID, its
  associated `HKWorkoutRoute`s, and each route's locations with `HKWorkoutRouteQuery`.
  Authorization: `HKSeriesType.workoutRoute()` is requested with `workout` for reading (#68) and
  writing; it's a separate toggle in the sheet ("Workout Routes" under both Read and Write, seen on
  iOS 27 and 26.5), so `workout`'s write status stays the workout type's alone and a route write
  checks route share access first (`routeNotAuthorized`).
- **Android:** the route is the session's `ExerciseRoute`; an empty list writes none. Saving checks
  `WRITE_EXERCISE_ROUTE` first (`routeNotAuthorized`). Reading uses `readRecord`: `Data` (the app's
  own routes always, others' with `READ_EXERCISE_ROUTES`), `NoData`, or `ConsentRequired`, which
  rejects with `routeConsentRequired` or, with `android.requestConsent`, launches
  `ExerciseRouteRequestContract` and returns the shared route (`routeConsentDenied` for none).
  `android.exerciseRoutes` adds `READ_EXERCISE_ROUTES` (no constant in 1.1.0) for `workout` reads and
  `WRITE_EXERCISE_ROUTE` for writes; `exerciseRoutesGranted` reports both.

### Nutrition entries

Decision #71. `nutrition` is a food or meal: `name`, `nutrients` (`NutrientAmounts`, canonical units
from the registry's nutrient table) and Android's `mealType`. TS checks every amount against Health
Connect's `NutritionRecord` limits on both platforms (registry `nutrients.<id>.android.max`, read by
constructing records on the JVM: 0–100,000 kcal / g for the two energies and ten fats and
carbohydrates, 0–100 g for the other 30) and rejects nutrients the platform lacks.

- **iOS** (`Special/Nutrition.swift`): an `HKCorrelation` of type `food`, one dietary
  `HKQuantitySample` per nutrient, the name as `HKMetadataKeyFoodType` on the correlation and on each
  member (Apple Health shows it in a sample's details and has no view of the correlation). Like blood
  pressure (#54), HealthKit authorizes the member types, not the correlation: reading and writing
  `nutrition` asks for all 38 dietary types, and its write status is `granted` only when all are.
  A save checks share access to the members it holds first (`PERMISSION_DENIED` with the dietary
  type id). Members get sync ids `<clientId>#<nutrient>` with the entry's version; before an upsert
  the plugin finds this app's stored correlation with that clientId (version not above) and, after
  saving, deletes its members whose nutrient the new version lacks. Reads add up a nutrient held
  twice and list `memberSampleIds`; deletes and `getChanges` use the generic correlation paths.
- **Android** (`Nutrition.kt`): one `NutritionRecord` (an interval: end after start) built through
  the generated `Registry.nutritionRecord`, nutrients read back through each property's accessor;
  amounts are checked against `Registry.nutrients[id].max` before the constructor would throw.
  `getSupportedTypes()` lists the nutrients each platform stores as `values`.

## API surface (draft)

**Superseded for 0.1.0 by [src/definitions.ts](https://github.com/caplugins/capacitor-health/blob/main/src/definitions.ts)** (decision #37), which is the
docgen source and the contract native code implements. The draft below is kept for the methods that
come later (`getCharacteristics`); `aggregate` is in `definitions.ts` since T31 (decision #56).

```ts
export interface CapacitorHealthPlugin {
  // availability & permissions
  isAvailable(): Promise<{ available: boolean; status: 'available' | 'notSupported' | 'notInstalled' | 'updateRequired' }>;
  getSupportedTypes(): Promise<{ types: TypeSupport[] }>;
  requestAuthorization(o: { read?: HealthType[]; write?: HealthType[]; android?: { history?: boolean; background?: boolean; exerciseRoutes?: boolean } }): Promise<AuthorizationResult>;
  checkAuthorization(o: { read?: HealthType[]; write?: HealthType[] }): Promise<AuthorizationResult>;
  openHealthSettings(): Promise<void>;          // HC settings / iOS Health app
  openHealthConnectInstall(): Promise<void>;    // Play Store page for HC (Android ≤13)

  // reading
  readSamples(o: { type: HealthType; startDate: string; endDate: string; limit?: number; ascending?: boolean; cursor?: string; unit?: string; sourceIds?: string[] }): Promise<{ samples: Sample[]; nextCursor?: string }>;
  aggregate(o: { type: HealthType; startDate: string; endDate: string; metrics: ('sum' | 'avg' | 'min' | 'max' | 'count' | 'duration')[]; bucket?: { unit: 'minute' | 'hour' | 'day' | 'week' | 'month'; size?: number }; unit?: string; sourceIds?: string[] }): Promise<{ buckets: AggregateBucket[] }>;
  getChanges(o: { types: HealthType[]; cursor?: string; limit?: number }): Promise<{ upserted: Sample[]; deleted: { type: HealthType; id: string; clientId?: string }[]; nextCursor: string; hasMore: boolean }>;
  getCharacteristics(): Promise<Characteristics>;                // iOS only

  // writing
  saveSamples(o: { samples: NewSample[] }): Promise<{ ids: string[] }>;
  deleteSamples(o: { type: HealthType; ids?: string[]; clientIds?: string[]; startDate?: string; endDate?: string }): Promise<{ deleted: number }>;

}
```

Notes:

- `getChanges` without a `cursor` returns **no samples**, only a fresh `nextCursor` marking "now".
  The app does an initial `readSamples` backfill, then polls changes. This matches both platforms
  and avoids accidental full-history dumps. Decided (#17).
- On iOS, `saveSamples` resolves the ids it returns by querying the written `clientId`s after the save
  (#28): HealthKit silently ignores a write whose sync version is lower than the stored one but still
  hands back a fresh UUID, and an equal version replaces the sample with a new UUID (T06, S1–S2).
  Platform ids are therefore not stable across upserts; `clientId` is. On Android the ids
  `insertRecords` returns are already right: Health Connect derives the record id from
  `clientRecordId`, keeps it across upserts and returns the stored id even when it ignores a
  lower-version write (T08 A5, #31).
- On iOS, `deleted` entries carry `clientId`: `HKDeletedObject.metadata` keeps the sync identifier
  and version (T06, S4).
- A HealthKit edit appears as delete + insert (HK samples are immutable; T06, S5). Health Connect reports
  upserts. Docs must say so.
- `readMenstruationPeriods` is **dropped** (#18): read periods with
  `readSamples({ type: 'menstruationPeriod' })`.
- Background change notifications (HealthKit `HKObserverQuery` + `enableBackgroundDelivery`,
  Android WorkManager + `READ_HEALTH_DATA_IN_BACKGROUND`) are **not** in the first release (D4).
  Reserve `addListener('healthDataChanged', …)` and an `enableBackgroundDelivery({ types })` method
  name for later, so they can be added without breaking anything.

## iOS implementation notes

- Swift only. One `HKHealthStore` per plugin instance.
- **Authorization:** `requestAuthorization(toShare:read:)` succeeding means "the sheet was handled",
  not "granted". Write status comes from `authorizationStatus(for:)`. Read status: use
  `getRequestStatusForAuthorization` to tell `notDetermined` from "already asked", and report read
  as `unknown` after that. A read the user denied returns **empty results, not an error**, and docs
  must explain it. On iOS 27+, also call `getEarliestAuthorizedSampleDateForTypes:completion:` (Swift: async `earliestAuthorizedSampleDate(for: Set<HKObjectType>)`, returns a type→date dictionary) and return
  `earliestAuthorizedDate` when the user granted only recent history; data before it is *unknown*,
  not absent.
- **Locked device:** HealthKit's store is encrypted while the phone is locked, so reads can fail
  with "database inaccessible". Map that to its own code (`DEVICE_LOCKED`, add to R17) so apps
  can retry on unlock. Matters once background work exists.
- **Availability gating:** each generated registry entry carries `minOS` and an `isAvailable`
  closure built from a literal `#available` check (#32); identifiers are raw strings, so newer types
  compile on the iOS 15 floor. Type lookups go through one helper that returns `nil` when
  `isAvailable()` is false, which turns into `UNSUPPORTED_TYPE`. Never reference a newer HealthKit
  symbol outside `if #available`.
- **Metadata:** keys are compared by their runtime strings, which differ from the symbol names for
  iOS 8/9 keys (`HKMetadataKeyMenstrualCycleStart` = `"HKMenstrualCycleStart"`, T06 S7); the
  registry stores both and a generated test pins them. Booleans read back as `NSNumber` 0/1 (S6),
  so codecs take each key's type from the registry.
- **Debug logging:** Capacitor's bridge logs every call's arguments and results in debug builds, on
  both platforms (T06 S10). The plugin can't turn that off; the README tells apps how (T21).
- **Anchors:** serialize `HKQueryAnchor` with `NSKeyedArchiver` (secure coding), then base64
  (~550 characters per type, T06). A query with no anchor returns every live sample *and* a
  tombstone for every replaced version, so the no-cursor path asks for samples starting 100 years
  ahead instead, which returns nothing but a current anchor (T17, decision #41).
  `getChanges` for several types = one anchored query per type, wrapped in one composite cursor
  (`{ v: 1, anchors: { type: b64 } }`, base64 JSON).
- **Statistics:** `HKStatisticsCollectionQuery` with anchor date = the bucket start in the
  caller's time zone, `.cumulativeSum` or `.discreteAverage/Min/Max` from the registry's
  aggregation style.
- **Deletes:** `deleteObjects(of:predicate:)` limited to `HKSource.default()`. HealthKit only lets
  an app delete its own objects anyway.
- **Entitlements:** the app needs the HealthKit capability (`com.apple.developer.healthkit`), and
  `com.apple.developer.healthkit.access` only for clinical records, and
  `…healthkit.background-delivery` only when background delivery lands. The plugin can't add these;
  the README must list them.
- **Info.plist (app):** `NSHealthShareUsageDescription` (read), `NSHealthUpdateUsageDescription`
  (write). The plugin checks they exist before requesting and fails with `MISSING_DECLARATION`
  instead of crashing (HealthKit throws an Objective-C exception when they're missing).

## Android implementation notes

- Kotlin, `androidx.health.connect:connect-client` (pin the version in `variables.gradle`-style
  `ext` so apps can override it, as the CleverTap plugin does).
- **Coroutines:** one `CoroutineScope(SupervisorJob() + Dispatchers.IO)` per plugin (#22; the HC
  client is main-safe, IO keeps JSON mapping off the main thread too; hop to the main thread only to
  launch activities). Each `@PluginMethod` launches a coroutine and resolves/rejects the
  `PluginCall`. Cancel the scope in `handleOnDestroy`. Never `runBlocking`.
- **Permissions:** build the intent with
  `PermissionController.createRequestPermissionResultContract().createIntent(context, perms)`,
  launch it with Capacitor's `startActivityForResult(call, intent, "permissionsResult")`, and in the
  `@ActivityCallback` method call `contract.parseResult(resultCode, data)`. This avoids registering
  an `ActivityResultLauncher` after the activity has started. `getGrantedPermissions()` gives exact
  status, unlike iOS. Confirmed in T08 (#31), including rotation and backgrounding. What the result
  can't tell: an undeclared permission, a missing rationale screen and the platform's
  don't-ask-again after two denials all return `RESULT_OK` with nothing granted and no dialog
  (T08 A1–A3), so the plugin reports grants only and the README points apps at
  `openHealthSettings`. Capacitor's template `singleTask` `MainActivity` closes the dialog if the
  user relaunches from the launcher icon (A4).
- **Testing:** `androidx.health.connect:connect-testing` provides `FakeHealthConnectClient` for unit
  tests. Inject the client behind an interface so tests can swap it.
- **The plugin's manifest must not declare health permissions.** If it did, every app using the
  plugin would inherit all ~90 of them, and Play rejects apps that request health permissions they
  don't use. The app declares the ones it needs; the plugin verifies at runtime via
  `PackageManager.getPackageInfo(…, GET_PERMISSIONS)` and rejects with `MISSING_DECLARATION`.
- **What the plugin manifest *can* ship:** the `<queries>` entry for the Health Connect package, and
  optionally a default **permissions-rationale activity** (required by Health Connect: an activity
  handling `androidx.health.ACTION_SHOW_PERMISSIONS_RATIONALE`, plus an `activity-alias` for
  `android.intent.action.VIEW_PERMISSION_USAGE` / `android.intent.category.HEALTH_PERMISSIONS` on
  Android 14+). T08: without it the dialog never shows (HC logs `App should support rationale intent,
  finishing!`); declared in the plugin's manifest, the API 34 alias alone was enough. **Decided
  (#19):** ship a default activity that opens a configurable privacy-policy
  URL (`capacitor.config` → `plugins.CapacitorHealth.privacyPolicyUrl`); apps can replace it with
  `tools:node="remove"` and their own.
- **History and background:** `READ_HEALTH_DATA_HISTORY` (data older than 30 days before the first
  grant) and `READ_HEALTH_DATA_IN_BACKGROUND` are separate permissions behind feature-availability
  checks (`HealthConnectFeatures`). `requestAuthorization` adds them only when asked, and
  `isAvailable` / `getSupportedTypes` report whether the device supports them.
- **Changes API:** `getChangesToken(ChangesTokenRequest(recordTypes))` then `getChanges(token)`.
  Use **one token per record type** inside the composite cursor (`{ v: 1, tokens: { type: token } }`):
  a `DeletionChange` carries only the record id, not its type, and a revoked permission for one type
  would otherwise break the whole token. Tokens expire if unused for ~30 days → `CURSOR_EXPIRED`.
  `DeletionChange` has no `clientRecordId`, and repeated writes to a record collapse into one
  upsert with its latest state (T08 A6–A7).
  Skip upserts whose `dataOrigin` is our own package only if the caller asks
  (`excludeOwnWrites: true`); the plugin doesn't decide that for the app.
- **Rate limits:** Health Connect throttles reads and writes (foreground and background quotas;
  Google publishes no numbers). Quota errors arrive as exceptions (Google's sample catches
  `IllegalStateException`); map them to `RATE_LIMITED` with the native message. Batch writes in
  chunks of ≤1,000 records and page reads with `pageToken` (empty string = end).
- **Aggregation de-duplication:** Health Connect de-duplicates **only activity and sleep** aggregates
  (by the user's app-priority list); other types sum across all apps. `aggregateGroupByPeriod`
  requires `LocalDateTime` ranges, and `Instant` throws. HealthKit statistics de-duplicate overlapping
  sources for every quantity type (checked in T32, decision #57). Documented in the README.
- **Availability below API 28:** the library allows minSdk 26, but Health Connect doesn't run below
  API 28. `isAvailable()` must return `notSupported` there without touching the client.

## Error handling

One helper per platform maps native errors to the codes in
[Requirements R17](Requirements#errors). Rejections look like
`{ code, message, data?: { type?, permission?, nativeCode? } }`. Never put health values in error
messages.

## Repository layout (target)

Follow the CleverTap plugin (`@caplugins/capacitor-clevertap`), which uses the current Capacitor
plugin template:

```
capacitor-health/
├── docs/                         # user-facing docs (the design record lives in this wiki)
├── registry/                     # types.json (single source, #12) + schema.json (#32)
├── fixtures/menstruation/        # shared derivation fixtures (#24)
├── scripts/                      # healthkit-catalog.py, gen-registry.mjs, coverage.mjs, crosscheck-kingstinct.mjs
├── src/                          # definitions.ts (docgen source), index.ts, web.ts, generated types
├── ios/Sources/CapacitorHealthPlugin/   ios/Tests/CapacitorHealthPluginTests/
├── android/src/main/kotlin/com/caplugins/health/   android/src/test/…
├── example-app/                  # Vite + Capacitor app exercising every method
├── Package.swift  CapluginsCapacitorHealth.podspec
├── package.json  rollup.config.mjs  tsconfig.json
└── README.md  CHANGELOG.md  CONTRIBUTING.md  LICENSE
```

Native identifiers: Swift module/target `CapacitorHealthPlugin`, pod/SPM product
`CapluginsCapacitorHealth`, Android namespace `com.caplugins.health`, JS plugin name
`CapacitorHealth` (`registerPlugin<CapacitorHealthPlugin>('CapacitorHealth')`).
