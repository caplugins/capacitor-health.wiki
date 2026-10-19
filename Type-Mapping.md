# Type mapping: HealthKit ⇄ Health Connect

**Status:** §1 (M1) is implemented and §2–§3 (M2) are registered in
[`registry/types.json`](https://github.com/caplugins/capacitor-health/blob/main/registry/types.json), which is the source of truth; when the two
disagree, the registry wins and this file gets fixed. §4 (M3) is registered on the `next` branch, except `stateOfMind` (open) and `plannedExercise` (left to the opt-in add-on); §5 is a proposal for M4. Raw sources:
[registry/catalogs/healthkit-types.md](https://github.com/caplugins/capacitor-health/blob/main/registry/catalogs/healthkit-types.md) (all 208 HealthKit identifiers, iOS 27
SDK) and [registry/catalogs/health-connect.md](https://github.com/caplugins/capacitor-health/blob/main/registry/catalogs/health-connect.md) (all Health Connect records and
permissions).

Legend: **—** = not available on that platform (the type reports `supported: false` there).
HC permissions are `android.permission.health.<NAME>`; only the suffix is shown.
"HK iOS" is the first iOS version with the identifier. Anything above 15.0 needs `#available`.

## 1. Reproductive health (M1; get these exactly right)

| Unified id | HealthKit | HK iOS | Health Connect | HC permission | Notes |
|---|---|---|---|---|---|
| `menstrualFlow` | `menstrualFlow` (category) | 9.0 | `MenstruationFlowRecord` (instant) | `READ/WRITE_MENSTRUATION` | Value map §1a. HK requires `HKMetadataKeyMenstrualCycleStart` on **every** sample (true on day 1, false otherwise). A HK sample may span several days |
| `menstruationPeriod` | *derived from `menstrualFlow`* | 9.0 | `MenstruationPeriodRecord` (interval) | `READ/WRITE_MENSTRUATION` (shared) | iOS derivation/expansion rules in [Architecture](Architecture#menstruation-period-derivation-ios). HC rejects periods longer than 31 days and zero-length ones (1.1.0 bytecode + runtime, T08); write/read day rules in decision #30 |
| `intermenstrualBleeding` | `intermenstrualBleeding` | 9.0 | `IntermenstrualBleedingRecord` | `READ/WRITE_INTERMENSTRUAL_BLEEDING` | No value (spotting yes/no) |
| `cervicalMucus` | `cervicalMucusQuality` | 9.0 | `CervicalMucusRecord` | `READ/WRITE_CERVICAL_MUCUS` | §1c. HC adds `sensation` (Android-only field) and the `unusual` / `unknown` appearances |
| `ovulationTest` | `ovulationTestResult` | 9.0 | `OvulationTestRecord` | `READ/WRITE_OVULATION_TEST` | §1b |
| `sexualActivity` | `sexualActivity` | 9.0 | `SexualActivityRecord` | `READ/WRITE_SEXUAL_ACTIVITY` | `protectionUsed?: boolean`. HK: `HKMetadataKeySexualActivityProtectionUsed`; HC: PROTECTED/UNPROTECTED/UNKNOWN |
| `basalBodyTemperature` | `basalBodyTemperature` (quantity, degC) | 9.0 | `BasalBodyTemperatureRecord` | `READ/WRITE_BASAL_BODY_TEMPERATURE` | `measurementLocation` on both (§1d): HK `HKMetadataKeyBodyTemperatureSensorLocation`, HC `measurementLocation` (#33) |
| `wristTemperature` | `appleSleepingWristTemperature` (degC, absolute) | 16.0 | — | — | Written by Apple Watch. Read-only: HealthKit disallows sharing it (T19, iOS 27 simulator; decision #43) |
| `skinTemperature` | — | — | `SkinTemperatureRecord` (interval; baseline + deltas) | `READ/WRITE_SKIN_TEMPERATURE` | Gated by `FEATURE_SKIN_TEMPERATURE`, which `connect-client` 1.1.0 only reports on Android 14+ (unsupported with the Health Connect app on Android ≤13, decision #45). Different shape from `wristTemperature` (deltas vs. absolute), so it stays a separate id |
| `pregnancyTest` | `pregnancyTestResult` | 15.0 | — | — | negative / positive / indeterminate |
| `progesteroneTest` | `progesteroneTestResult` | 15.0 | — | — | negative / positive / indeterminate |
| `contraceptive` | `contraceptive` | 14.3 | — | — | unspecified / implant / injection / intrauterineDevice / intravaginalRing / oral / patch |
| `pregnancy` | `pregnancy` | 14.3 | — | — | Interval, no value |
| `lactation` | `lactation` | 14.3 | — | — | Interval, no value |
| `bleedingDuringPregnancy` | `bleedingDuringPregnancy` | 18.0 | — | — | Flow values §1a |
| `bleedingAfterPregnancy` | `bleedingAfterPregnancy` | 18.0 | — | — | Flow values §1a |
| `bleedingAfterMenopause` | `bleedingAfterMenopause` | **27.0** | — | — | Flow values §1a |
| `menopausalState` | `menopausalState` | **27.0** | — | — | menopause / perimenopause / none. **Point-in-time: start must equal end** or the save fails |
| `infrequentMenstrualCycles`, `irregularMenstrualCycles`, `persistentIntermenstrualBleeding`, `prolongedMenstrualPeriods` | same names | 16.0 | — | — | Written by Apple's cycle-deviation detection. Read-only: HealthKit disallows sharing them (T19; decision #43) |
| `menstrualCyclePhase` | — | — | `MenstrualCyclePhaseRecord` (framework, **Android 17 / API 37**) | `READ/WRITE_MENSTRUAL_CYCLE_PHASE` | **Not in Jetpack `connect-client` yet.** Needs direct framework calls gated on SDK extension level. "Heightened scrutiny" in Play policy. M4 |
| Cycle symptoms (see §6) | symptom categories | 13.6–14.0 | `SymptomRecord` (framework, **API 37**) | one permission per symptom | M1 = the 22 symptoms Apple Health's Cycle Tracking offers (#34), iOS only. Android in M4 |

### 1a. Bleeding / flow values

| Unified | HK raw (`HKCategoryValueVaginalBleeding` iOS 18+, same raw values as deprecated `HKCategoryValueMenstrualFlow`) | HC `MenstruationFlowRecord.flow` |
|---|---|---|
| `unspecified` | 1 | `FLOW_UNKNOWN` |
| `light` | 2 | `FLOW_LIGHT` |
| `medium` | 3 | `FLOW_MEDIUM` |
| `heavy` | 4 | `FLOW_HEAVY` |
| `none` | 5 | *(no equivalent)*: on Android, reads never return it and writes reject with `INVALID_ARGUMENT` (`data.reason = 'valueUnsupportedOnPlatform'`) |

### 1b. Ovulation test values

| Unified | HK `HKCategoryValueOvulationTestResult` | HC `OvulationTestRecord.result` |
|---|---|---|
| `negative` | `negative` = 1 | `RESULT_NEGATIVE` |
| `lhSurge` | `luteinizingHormoneSurge` = 2 (was `positive`) | `RESULT_POSITIVE` |
| `estrogenSurge` | `estrogenSurge` = 4 (iOS 13) | `RESULT_HIGH` (javadoc: "High fertility… a rise in estrogen or luteinizing hormone that may signal the fertile window"; T08). Lossy from HC: an LH-driven `HIGH` also reads as `estrogenSurge` |
| `indeterminate` | `indeterminate` = 3 | `RESULT_INCONCLUSIVE` |

### 1c. Cervical mucus values

| Unified `appearance` | HK `HKCategoryValueCervicalMucusQuality` | HC `appearance` |
|---|---|---|
| `dry` | 1 | `APPEARANCE_DRY` |
| `sticky` | 2 | `APPEARANCE_STICKY` |
| `creamy` | 3 | `APPEARANCE_CREAMY` |
| `watery` | 4 | `APPEARANCE_WATERY` |
| `eggWhite` | 5 | `APPEARANCE_EGG_WHITE` |
| `unusual` | — (reject on iOS write) | `APPEARANCE_UNUSUAL` |
| `unknown` | — (reject on iOS write) | `APPEARANCE_UNKNOWN` |

Unified `sensation` (Android only): `light | medium | heavy` ↔ `SENSATION_*`; `SENSATION_UNKNOWN`
is an absent field (#33).

### 1d. Body temperature measurement location

`measurementLocation` on `basalBodyTemperature` (#33). Unknown / not recorded = field absent
(HC `MEASUREMENT_LOCATION_UNKNOWN`; HK metadata key not set).

| Unified | HK `HKBodyTemperatureSensorLocation` | HC `BodyTemperatureMeasurementLocation` |
|---|---|---|
| `armpit` | 1 | `MEASUREMENT_LOCATION_ARMPIT` |
| `body` | 2 | — |
| `ear` | 3 | `MEASUREMENT_LOCATION_EAR` |
| `earDrum` | 9 | — |
| `finger` | 4 | `MEASUREMENT_LOCATION_FINGER` |
| `forehead` | 11 | `MEASUREMENT_LOCATION_FOREHEAD` |
| `gastroIntestinal` | 5 | — |
| `mouth` | 6 | `MEASUREMENT_LOCATION_MOUTH` |
| `rectum` | 7 | `MEASUREMENT_LOCATION_RECTUM` |
| `temporalArtery` | 10 | `MEASUREMENT_LOCATION_TEMPORAL_ARTERY` |
| `toe` | 8 | `MEASUREMENT_LOCATION_TOE` |
| `vagina` | — | `MEASUREMENT_LOCATION_VAGINA` |
| `wrist` | — | `MEASUREMENT_LOCATION_WRIST` |
| `other` | 0 | — |

`skinTemperature` has its own location set (`finger | toe | wrist`, `SkinTemperatureRecord`
constants).

## 2. Activity (M2)

Registered in T25 (#50); the registry has every unit and aggregate. "Aggregates" are what the
aggregate API (T31) offers: iOS from the HealthKit aggregation style (cumulative → sum, discrete →
avg / min / max), Android from the record's `AggregateMetric`s. **RO** = read-only on that platform
(HealthKit disallows sharing it, #50, #51). Combined ids are read and followed per member on iOS (#51).

| Unified id | HealthKit | Health Connect | HC permission | Aggregates | Notes |
|---|---|---|---|---|---|
| `steps` | `stepCount` | `StepsRecord` | `STEPS` | sum | Phone and watch samples overlap: use aggregates for totals |
| `distance` | combined: the nine `distance*` types below | `DistanceRecord` | `DISTANCE` | sum | Reads merge the members; iOS writes go to `distanceWalkingRunning` unless a split id is used (#14) |
| `distanceWalkingRunning`, `distanceCycling`, `distanceSwimming`, `distanceWheelchair`, `distanceDownhillSnowSports`, `distanceCrossCountrySkiing`, `distancePaddleSports`, `distanceRowing`, `distanceSkatingSports` | same names | — | — | sum | iOS-only splits (18.0 for the last four) |
| `activeEnergy` | `activeEnergyBurned` | `ActiveCaloriesBurnedRecord` | `ACTIVE_CALORIES_BURNED` | sum | kcal, kJ |
| `basalEnergy` | `basalEnergyBurned` | aggregate-only: `BasalMetabolicRateRecord.BASAL_CALORIES_TOTAL` | `BASAL_METABOLIC_RATE` | sum | Energy over an interval (#21); Android RO. T30 |
| `basalMetabolicRate` | — | `BasalMetabolicRateRecord` | `BASAL_METABOLIC_RATE` | — | Power: kcal/day, W (#21). T30 |
| `totalEnergy` | aggregate-only: `activeEnergy` + `basalEnergy` | `TotalCaloriesBurnedRecord` | `TOTAL_CALORIES_BURNED` | sum | iOS RO. T30 |
| `floorsClimbed` | `flightsClimbed` | `FloorsClimbedRecord` | `FLOORS_CLIMBED` | sum | |
| `elevationGained` | — (workout metadata only) | `ElevationGainedRecord` | `ELEVATION_GAINED` | sum | |
| `wheelchairPushes` | `pushCount` | `WheelchairPushesRecord` | `WHEELCHAIR_PUSHES` | sum | |
| `stepsCadence` | — | `StepsCadenceRecord` (series) | `STEPS` | avg/min/max | |
| `speed` | combined: `walkingSpeed`, `runningSpeed`, `cyclingSpeed`, `crossCountrySkiingSpeed`, `paddleSportsSpeed`, `rowingSpeed` | `SpeedRecord` (series) | `SPEED` | avg/min/max | iOS writes go to `walkingSpeed` unless a split id is used |
| the six speed ids above | same names | — | — | avg/min/max | iOS-only splits (14.0–18.0) |
| `power` | combined: `runningPower`, `cyclingPower` | `PowerRecord` (series) | `POWER` | avg/min/max | iOS writes go to `runningPower` |
| `runningPower`, `cyclingPower`, `cyclingFunctionalThresholdPower` | same names | — | — | avg/min/max | iOS 16–17 |
| `cyclingCadence` | `cyclingCadence` (17.0) | `CyclingPedalingCadenceRecord` (series) | `EXERCISE` | avg/min/max | |
| `vo2Max` | `vo2Max` | `Vo2MaxRecord` | `VO2_MAX` | avg/min/max (iOS) | Fields `testType` (iOS metadata; `predictionStepTest` needs 26.0) and `measurementMethod` (Android) |
| `exerciseTime`, `standTime`, `moveTime` | `appleExerciseTime`, `appleStandTime`, `appleMoveTime` | — | — | sum | Apple-computed, RO |
| `standHour` | `appleStandHour` (category) | — | — | — | `stood` / `idle`, RO |
| `physicalEffort`, `workoutEffortScore`, `estimatedWorkoutEffortScore` | same names | — | — | avg/min/max | iOS 17–18; units `kcal/(kg·h)` and `appleEffortScore`; effort scores 0–10 (`ios.range`, #51) |
| `walkingStepLength`, `walkingAsymmetry`, `walkingDoubleSupport`, `stairAscentSpeed`, `stairDescentSpeed`, `sixMinuteWalkTestDistance`, `runningStrideLength`, `runningVerticalOscillation`, `runningGroundContactTime`, `walkingSteadiness` | same names (`walkingAsymmetryPercentage`, `walkingDoubleSupportPercentage`, `appleWalkingSteadiness`) | — | — | avg/min/max | `walkingAsymmetry` and `walkingSteadiness` RO |
| `walkingSteadinessEvent` | `appleWalkingSteadinessEvent` (category) | — | — | — | RO |
| `swimmingStrokeCount` | same | — | — | sum | |
| `nikeFuel` | same | — | — | sum | RO |
| `activityIntensity` | — | `ActivityIntensityRecord` | `ACTIVITY_INTENSITY` | — | **Not registered**: needs `connect-client` 1.2.0-alpha + a feature flag |

## 3. Vitals and body (M2)

| Unified id | HealthKit | Health Connect | HC permission | Aggregates | Notes |
|---|---|---|---|---|---|
| `heartRate` | `heartRate` | `HeartRateRecord` (series) | `HEART_RATE` | avg/min/max (+ count on Android) | One sample per series point on read (T28); motion context stays `hk.` metadata (#20) |
| `restingHeartRate` | `restingHeartRate` | `RestingHeartRateRecord` | `RESTING_HEART_RATE` | avg/min/max | |
| `walkingHeartRateAverage` | same | — | — | avg/min/max | RO |
| `heartRateVariabilitySdnn` | `heartRateVariabilitySDNN` | — | — | avg/min/max | |
| `heartRateVariabilityRmssd` | `heartRateVariabilityRMSSD` (**27.0**) | `HeartRateVariabilityRmssdRecord` | `HEART_RATE_VARIABILITY` | avg/min/max (iOS) | |
| `heartRateRecovery` | `heartRateRecoveryOneMinute` (16.0) | — | — | avg/min/max | |
| `oxygenSaturation` | `oxygenSaturation` (0–1) | `OxygenSaturationRecord` (%) | `OXYGEN_SATURATION` | avg/min/max (iOS) | 0–100 across the bridge (#15) |
| `respiratoryRate` | `respiratoryRate` | `RespiratoryRateRecord` | `RESPIRATORY_RATE` | avg/min/max (iOS) | |
| `bodyTemperature` | `bodyTemperature` | `BodyTemperatureRecord` | `BODY_TEMPERATURE` | avg/min/max (iOS) | Field `measurementLocation`, the BBT value set |
| `bloodPressure` | correlation `bloodPressure` (systolic + diastolic) | `BloodPressureRecord` | `BLOOD_PRESSURE` | later (T32–T33) | `special`, one sample with `systolic` / `diastolic` (#54). HealthKit authorizes the member quantity types; asking to share the correlation type raises an exception (checked on the iOS 27 simulator). Fields `bodyPosition`, `measurementLocation` (Android) |
| `bloodGlucose` | `bloodGlucose` | `BloodGlucoseRecord` | `BLOOD_GLUCOSE` | avg/min/max (iOS) | mg/dL, mmol/L. Fields `relationToMeal` (both; HK meal time), `mealType`, `specimenSource` (Android) |
| `atrialFibrillationBurden` | same (16.0) | — | — | avg/min/max | RO |
| `peripheralPerfusionIndex` | same | — | — | avg/min/max | |
| `highHeartRateEvent`, `lowHeartRateEvent`, `irregularHeartRhythmEvent`, `hypertensionEvent`, `sleepApneaEvent` | same names (12.2–26.2) | — | — | — | Events, RO |
| `lowCardioFitnessEvent` | same (14.3, category) | — | — | — | RO |
| `breathingDisturbances` | `appleSleepingBreathingDisturbances` (18.0) | — | — | avg/min/max | RO |
| `weight` | `bodyMass` | `WeightRecord` | `WEIGHT` | avg/min/max | |
| `height` | `height` | `HeightRecord` | `HEIGHT` | avg/min/max | |
| `bodyFat` | `bodyFatPercentage` | `BodyFatRecord` | `BODY_FAT` | avg/min/max (iOS) | 0–100 (#15) |
| `leanBodyMass` | `leanBodyMass` | `LeanBodyMassRecord` | `LEAN_BODY_MASS` | avg/min/max (iOS) | |
| `boneMass` | — | `BoneMassRecord` | `BONE_MASS` | — | |
| `bodyWaterMass` | — | `BodyWaterMassRecord` | `BODY_WATER_MASS` | — | |
| `bmi`, `waistCircumference`, `electrodermalActivity` | `bodyMassIndex`, `waistCircumference`, `electrodermalActivity` | — | — | avg/min/max | |
| `forcedVitalCapacity`, `forcedExpiratoryVolume1`, `peakExpiratoryFlowRate` | same | — | — | avg/min/max | |
| `inhalerUsage`, `numberOfAlcoholicBeverages`, `numberOfTimesFallen`, `insulinDelivery`, `timeInDaylight` | same | — | — | sum | `insulinDelivery` requires field `reason` (`basal` / `bolus`) on write |
| `bloodAlcoholContent`, `uvExposure`, `underwaterDepth`, `waterTemperature` | same | — | — | avg/min/max | |
| `environmentalAudioExposure`, `headphoneAudioExposure`, `environmentalSoundReduction` | same | — | — | avg/min/max | dBASPL, equivalent continuous level. The first two need a duration (`ios.time: "interval"`, #51) |
| `environmentalAudioExposureEvent` | same (14.0; runtime string `HKCategoryTypeIdentifierAudioExposureEvent`) | — | — | — | RO. Apple renamed the constant and kept the string (`rawValue` in the registry) |
| `headphoneAudioExposureEvent` | same (14.2) | — | — | — | RO |

Alcohol on Android is `AlcoholConsumptionRecord` (framework API 37, not in Jetpack): later.

## 4. Sleep, workouts, nutrition, mindfulness (M3)

| Unified id | HealthKit | Health Connect | HC permission | Notes |
|---|---|---|---|---|
| `sleepSession` | `sleepAnalysis` category samples (grouped into sessions) | `SleepSessionRecord` (+ stages) | `SLEEP` | Stage map §4a. HC's `SLEEP_DURATION_TOTAL` is session time minus awake / in-bed / out-of-bed stages, from apps on the sleep priority list only (decision #66); iOS counts asleep stages, overlap once (#65) |
| `workout` | `HKWorkout` (`HKWorkoutBuilder` to write) | `ExerciseSessionRecord` | `EXERCISE` | Activity types: §4b (HKWorkoutActivityType ⇄ `EXERCISE_TYPE_*`, decision #62); segments §4c; totals are associated samples on iOS, the session app's active calories and distance records on Android (decision #67). HC's `EXERCISE_DURATION_TOTAL` is session time minus pause and rest segments (decision #69) |
| `workoutRoute` | `HKWorkoutRoute` (`HKWorkoutRouteBuilder`, `HKWorkoutRouteQuery`) | `ExerciseRoute` inside the session | read **`READ_EXERCISE_ROUTES`** (plural), write **`WRITE_EXERCISE_ROUTE`** (singular) + `WRITE_EXERCISE` | Not a type of its own: `NewWorkout.route` and `readWorkoutRoute` (decision #70). HC per-session consent via `ExerciseRouteRequestContract` when the blanket permission isn't granted; Android 14's platform also defines a signature-only `READ_EXERCISE_ROUTE` (singular) apps can't hold; the Health Connect app on Android 13 doesn't offer `READ_EXERCISE_ROUTES`. iOS authorizes routes as their own type, requested with `workout` |
| `plannedExercise` | — | `PlannedExerciseSessionRecord` | `PLANNED_EXERCISE` | Feature-gated |
| `nutrition` | `food` correlation of `dietary*` quantities, name in `HKMetadataKeyFoodType` (on the members too) | `NutritionRecord` (42 nutrients, `name`, `mealType`) | `NUTRITION` | Decision #71: members get sync ids `<clientId>#<nutrient>`; HC limits (100,000 for energies and macronutrients, 100 g for the rest) apply on both platforms; iOS lacks 4 nutrients and meal type. Single nutrients are their own quantity types (`dietaryProtein`, `dietaryEnergy`, …: 38 on iOS, 42 on Android, where they're aggregate-only; decision #61) |
| `hydration` | `dietaryWater` | `HydrationRecord` | `HYDRATION` | mL / L / flOz; an interval on Android |
| `mindfulSession` | `mindfulSession` (category, an event) | `MindfulnessSessionRecord` | `MINDFULNESS` | `FEATURE_MINDFULNESS_SESSION`; `sessionType` Android only; no aggregate (decision #63) |
| `stateOfMind` | `HKStateOfMind` (18.0) | — | — | Valence, labels, associations |

### 4a. Sleep stage values

| Unified | HK `HKCategoryValueSleepAnalysis` | HC `SleepSessionRecord.STAGE_TYPE_*` |
|---|---|---|
| `inBed` | `inBed` = 0 | `AWAKE_IN_BED` (lossy: HealthKit's `inBed` overlaps the asleep stages by design, per `HKCategoryValues.h` in the iOS 27 SDK; Health Connect stages can't overlap, per `SleepSessionRecord`'s constructor in `connect-client` 1.1.0. iOS reads turn in-bed time no other stage covers into `inBed` stages, decision #64) |
| `asleep` | `asleepUnspecified` = 1 | `SLEEPING` |
| `awake` | `awake` = 2 | `AWAKE` |
| `light` | `asleepCore` = 3 | `LIGHT` |
| `deep` | `asleepDeep` = 4 | `DEEP` |
| `rem` | `asleepREM` = 5 | `REM` |
| `outOfBed` | — | `OUT_OF_BED` |
| `unknown` | — | `UNKNOWN` |

### 4b. Workout activity types

One unified id per activity (decision #62), generated into every platform from
`registry/types.json`'s `workoutActivities`; the native catalogs are
[registry/catalogs/workout-activity-types.md](https://github.com/caplugins/capacitor-health/blob/next/registry/catalogs/workout-activity-types.md)
(`scripts/workout-catalog.mjs`). Rules:

- **Ids pair only when both platforms mean the same activity.** Near matches keep separate ids and
  name each other in the notes ("nearest on …"): HealthKit `hockey` (any hockey) vs Health Connect
  `iceHockey` / `rollerHockey`, `mixedCardio` vs `exerciseClass`, `crossTraining` vs `bootCamp`,
  `flexibility` / `cooldown` vs `stretching`, the skiing and dance splits, `underwaterDiving` vs
  `scubaDiving`. Writing an id the platform lacks rejects with `valueUnsupportedOnPlatform`
  (mapping rule 2), so an app picks the nearest id itself instead of the plugin coercing silently.
- **HealthKit metadata completes a pair.** Health Connect's indoor and swimming variants are
  HealthKit's activity plus `HKMetadataKeyIndoorWorkout` or `HKMetadataKeySwimmingLocationType`:
  `runningTreadmill` = `running` + indoor, `cyclingStationary`, `rowingMachine`, `swimmingPool`,
  `swimmingOpenWater`. Reads pick the most specific match (indoor `true`; a pool or open-water
  location), and `running` / `cycling` / `rowing` match the absent or `false` key; writes set the key.
  HealthKit `swimming` without a location has no Health Connect pair.
- **Unmapped native values read as `other`**, with the raw value in `native.value`: HealthKit's
  deprecated `dance` (14), `danceInspiredTraining` (15) and `mixedMetabolicCardioTraining` (30), which
  only old data carries, and any case or constant newer than the registry.

<!-- workout-activities:start -->
<!-- Generated by scripts/gen-registry.mjs from registry/types.json. Do not edit. -->

| Unified | HealthKit `HKWorkoutActivityType` (raw) | Health Connect `EXERCISE_TYPE_*` | Notes |
|---|---|---|---|
| `americanFootball` | `americanFootball` (1) | `FOOTBALL_AMERICAN` |  |
| `archery` | `archery` (2) | — |  |
| `australianFootball` | `australianFootball` (3) | `FOOTBALL_AUSTRALIAN` |  |
| `badminton` | `badminton` (4) | `BADMINTON` |  |
| `barre` | `barre` (58, iOS 10.0) | — |  |
| `baseball` | `baseball` (5) | `BASEBALL` |  |
| `basketball` | `basketball` (6) | `BASKETBALL` |  |
| `bootCamp` | — | `BOOT_CAMP` | Nearest on iOS: crossTraining |
| `bowling` | `bowling` (7) | — |  |
| `boxing` | `boxing` (8) | `BOXING` |  |
| `calisthenics` | — | `CALISTHENICS` | Nearest on iOS: functionalStrengthTraining |
| `cardioDance` | `cardioDance` (77, iOS 14.0) | — | Nearest on Android: dancing |
| `climbing` | `climbing` (9) | `ROCK_CLIMBING` |  |
| `cooldown` | `cooldown` (80, iOS 14.0) | — | Nearest on Android: stretching |
| `coreTraining` | `coreTraining` (59, iOS 10.0) | — |  |
| `cricket` | `cricket` (10) | `CRICKET` |  |
| `crossCountrySkiing` | `crossCountrySkiing` (60, iOS 10.0) | — | Nearest on Android: skiing |
| `crossTraining` | `crossTraining` (11) | — | Nearest on Android: bootCamp |
| `curling` | `curling` (12) | — |  |
| `cycling` | `cycling` (13) + not indoor | `BIKING` | iOS: indoor metadata absent or false |
| `cyclingStationary` | `cycling` (13) + indoor | `BIKING_STATIONARY` | iOS: cycling with HKMetadataKeyIndoorWorkout true |
| `dancing` | — | `DANCING` | Nearest on iOS: cardioDance, socialDance |
| `discSports` | `discSports` (75, iOS 13.0) | `FRISBEE_DISC` |  |
| `downhillSkiing` | `downhillSkiing` (61, iOS 10.0) | — | Nearest on Android: skiing |
| `elliptical` | `elliptical` (16) | `ELLIPTICAL` |  |
| `equestrianSports` | `equestrianSports` (17) | — |  |
| `exerciseClass` | — | `EXERCISE_CLASS` | Nearest on iOS: mixedCardio |
| `fencing` | `fencing` (18) | `FENCING` |  |
| `fishing` | `fishing` (19) | — |  |
| `fitnessGaming` | `fitnessGaming` (76, iOS 13.0) | — |  |
| `flexibility` | `flexibility` (62, iOS 10.0) | — | Nearest on Android: stretching |
| `functionalStrengthTraining` | `functionalStrengthTraining` (20) | — | Nearest on Android: calisthenics, strengthTraining |
| `golf` | `golf` (21) | `GOLF` |  |
| `guidedBreathing` | — | `GUIDED_BREATHING` | iOS records breathing as mindful sessions |
| `gymnastics` | `gymnastics` (22) | `GYMNASTICS` |  |
| `handCycling` | `handCycling` (74, iOS 11.0) | — |  |
| `handball` | `handball` (23) | `HANDBALL` |  |
| `highIntensityIntervalTraining` | `highIntensityIntervalTraining` (63, iOS 10.0) | `HIGH_INTENSITY_INTERVAL_TRAINING` |  |
| `hiking` | `hiking` (24) | `HIKING` |  |
| `hockey` | `hockey` (25) | — | Any hockey; nearest on Android: iceHockey, rollerHockey |
| `hunting` | `hunting` (26) | — |  |
| `iceHockey` | — | `ICE_HOCKEY` | Nearest on iOS: hockey |
| `iceSkating` | — | `ICE_SKATING` | Nearest on iOS: skatingSports |
| `jumpRope` | `jumpRope` (64, iOS 10.0) | — |  |
| `kickboxing` | `kickboxing` (65, iOS 10.0) | — | Nearest on Android: martialArts |
| `lacrosse` | `lacrosse` (27) | — |  |
| `martialArts` | `martialArts` (28) | `MARTIAL_ARTS` |  |
| `mindAndBody` | `mindAndBody` (29) | — |  |
| `mixedCardio` | `mixedCardio` (73, iOS 11.0) | — | Nearest on Android: exerciseClass |
| `paddleSports` | `paddleSports` (31) | `PADDLING` |  |
| `paragliding` | — | `PARAGLIDING` |  |
| `pickleball` | `pickleball` (79, iOS 14.0) | — |  |
| `pilates` | `pilates` (66, iOS 10.0) | `PILATES` |  |
| `play` | `play` (32) | — |  |
| `preparationAndRecovery` | `preparationAndRecovery` (33) | — | Nearest on Android: stretching |
| `racquetball` | `racquetball` (34) | `RACQUETBALL` |  |
| `rollerHockey` | — | `ROLLER_HOCKEY` | Nearest on iOS: hockey |
| `rowing` | `rowing` (35) + not indoor | `ROWING` | iOS: indoor metadata absent or false |
| `rowingMachine` | `rowing` (35) + indoor | `ROWING_MACHINE` | iOS: rowing with HKMetadataKeyIndoorWorkout true |
| `rugby` | `rugby` (36) | `RUGBY` |  |
| `running` | `running` (37) + not indoor | `RUNNING` | iOS: indoor metadata absent or false |
| `runningTreadmill` | `running` (37) + indoor | `RUNNING_TREADMILL` | iOS: running with HKMetadataKeyIndoorWorkout true |
| `sailing` | `sailing` (38) | `SAILING` |  |
| `scubaDiving` | — | `SCUBA_DIVING` | Nearest on iOS: underwaterDiving |
| `skatingSports` | `skatingSports` (39) | `SKATING` | Android: iceSkating is its own type |
| `skiing` | — | `SKIING` | Nearest on iOS: downhillSkiing, crossCountrySkiing |
| `snowSports` | `snowSports` (40) | — |  |
| `snowboarding` | `snowboarding` (67, iOS 10.0) | `SNOWBOARDING` |  |
| `snowshoeing` | — | `SNOWSHOEING` | Nearest on iOS: snowSports |
| `soccer` | `soccer` (41) | `SOCCER` |  |
| `socialDance` | `socialDance` (78, iOS 14.0) | — | Nearest on Android: dancing |
| `softball` | `softball` (42) | `SOFTBALL` |  |
| `squash` | `squash` (43) | `SQUASH` |  |
| `stairClimbingMachine` | `stairClimbing` (44) | `STAIR_CLIMBING_MACHINE` | HealthKit stairClimbing is the stair stepper; stairs is climbing real stairs |
| `stairs` | `stairs` (68, iOS 10.0) | `STAIR_CLIMBING` |  |
| `stepTraining` | `stepTraining` (69, iOS 10.0) | — |  |
| `strengthTraining` | `traditionalStrengthTraining` (50) | `STRENGTH_TRAINING` | HealthKit traditionalStrengthTraining (free weights, machines) |
| `stretching` | — | `STRETCHING` | Nearest on iOS: flexibility, cooldown |
| `surfing` | `surfingSports` (45) | `SURFING` | HealthKit surfingSports includes kite and wind surfing |
| `swimBikeRun` | `swimBikeRun` (82, iOS 16.0) | — |  |
| `swimming` | `swimming` (46) | — | iOS: no swimming location; Android has only pool and open water |
| `swimmingOpenWater` | `swimming` (46) + openWater | `SWIMMING_OPEN_WATER` | iOS: swimming with HKMetadataKeySwimmingLocationType openWater |
| `swimmingPool` | `swimming` (46) + pool | `SWIMMING_POOL` | iOS: swimming with HKMetadataKeySwimmingLocationType pool |
| `tableTennis` | `tableTennis` (47) | `TABLE_TENNIS` |  |
| `taiChi` | `taiChi` (72, iOS 11.0) | — |  |
| `tennis` | `tennis` (48) | `TENNIS` |  |
| `trackAndField` | `trackAndField` (49) | — |  |
| `transition` | `transition` (83, iOS 16.0) | — |  |
| `underwaterDiving` | `underwaterDiving` (84, iOS 17.0) | — | Nearest on Android: scubaDiving |
| `volleyball` | `volleyball` (51) | `VOLLEYBALL` |  |
| `walking` | `walking` (52) | `WALKING` |  |
| `waterFitness` | `waterFitness` (53) | — |  |
| `waterPolo` | `waterPolo` (54) | `WATER_POLO` |  |
| `waterSports` | `waterSports` (55) | — |  |
| `weightlifting` | — | `WEIGHTLIFTING` | Nearest on iOS: strengthTraining |
| `wheelchair` | — | `WHEELCHAIR` | Nearest on iOS: wheelchairWalkPace, wheelchairRunPace |
| `wheelchairRunPace` | `wheelchairRunPace` (71, iOS 10.0) | — | Nearest on Android: wheelchair |
| `wheelchairWalkPace` | `wheelchairWalkPace` (70, iOS 10.0) | — | Nearest on Android: wheelchair |
| `wrestling` | `wrestling` (56) | — |  |
| `yoga` | `yoga` (57) | `YOGA` |  |
| `other` | `other` (3000) | `OTHER_WORKOUT` | Reads of a native value with no unified id return other, the raw value in native.value |

<!-- workout-activities:end -->

### 4c. Workout segment types

The value set `workoutSegmentType` in `registry/types.json` (decision #67) holds Health Connect's
`ExerciseSegment.EXERCISE_SEGMENT_TYPE_*` constants, catalogued in
[registry/catalogs/workout-activity-types.md](https://github.com/caplugins/capacitor-health/blob/next/registry/catalogs/workout-activity-types.md). Rules:

- Ids are the constants in camelCase (`ARM_CURL` → `armCurl`, `SWIMMING_FREESTYLE` →
  `swimmingFreestyle`), except where a segment type is named like an exercise type: then it takes that
  activity's id from §4b (`BIKING` → `cycling`, `BIKING_STATIONARY` → `cyclingStationary`,
  `STAIR_CLIMBING` → `stairs`, `OTHER_WORKOUT` → `other`). `UNKNOWN` is no id: it reads as an absent
  `segmentType` and is written for a segment without one.
- **HealthKit** segments have no type. `pause` is a pause event followed by a resume event
  (`HKWorkoutEventType` 1 and 2; motion pauses read as `pause` too), any other segment an untyped
  segment event (7), so iOS stores only `pause` and an absent type.
- **Health Connect** takes a segment only when it fits the session's exercise type
  (`ExerciseSegment.isCompatibleWith`, connect-client 1.1.0), copied to the registry's
  `workoutSegments`: `bootCamp`, `highIntensityIntervalTraining` and `other` take every segment type;
  `pause`, `rest`, `stretching` and `other` fit every activity; and these activities take their own:

| Activity | Further segment types |
|---|---|
| `calisthenics`, `gymnastics`, `strengthTraining`, `weightlifting` | the 42 strength exercises (`armCurl` … `weightlifting`) |
| `exerciseClass` | `yoga`, `cyclingStationary`, `pilates`, `highIntensityIntervalTraining` |
| `swimmingPool`, `swimmingOpenWater` | itself, `swimmingBackstroke`, `swimmingBreaststroke`, `swimmingFreestyle`, `swimmingButterfly`, `swimmingMixed`, `swimmingOther` |
| `running` | `running`, `walking` |
| `hiking` | `walking`, `wheelchair` |
| `cycling`, `cyclingStationary`, `elliptical`, `pilates`, `rowingMachine`, `runningTreadmill`, `stairs`, `stairClimbingMachine`, `walking`, `wheelchair`, `yoga` | itself |

## 5. iOS-only specials (M4)

| Unified id | HealthKit | Read/write | Notes |
|---|---|---|---|
| `characteristics` (method, not a type) | `dateOfBirth`, `biologicalSex`, `bloodType`, `fitzpatrickSkinType`, `wheelchairUse`, `activityMoveMode` | Read-only | `getCharacteristics()` |
| `electrocardiogram` | `HKElectrocardiogram` | Read-only | Voltages via `HKElectrocardiogramQuery` |
| `audiogram` | `HKAudiogramSample` | R/W | |
| `heartbeatSeries` | `HKHeartbeatSeriesSample` | R/W | |
| `visionPrescription` | `HKVisionPrescription` | R/W | Per-object read authorization |
| `phq9`, `gad7` | `HKScoredAssessment` (18.0) | R/W | |
| `medications`, `medicationDoseEvent` | iOS 26 medication APIs | Read [verify writes] | Separate authorization flow |
| `clinicalRecord` | `HKClinicalRecord` (FHIR) | Read-only | Separate entitlement; ships in the opt-in add-on (D6) |
| `activitySummary` | `HKActivitySummaryQuery` | Read-only | Rings |
| Habit/hygiene events | `handwashingEvent`, `toothbrushingEvent`, `mindfulSession` | R/W | |

Android-only beyond the above: `plannedExercise`, `activityIntensity`, medical records (FHIR,
experimental). Both go in the opt-in add-on (D6).

## 6. Symptoms

HealthKit has 39 symptom category types (iOS 13.6–14.0); see the "Symptoms" group in
[registry/catalogs/healthkit-types.md](https://github.com/caplugins/capacitor-health/blob/main/registry/catalogs/healthkit-types.md). Most use `HKCategoryValueSeverity`
(`unspecified | notPresent | mild | moderate | severe`); `moodChanges` and `sleepChanges` use
`HKCategoryValuePresence` (`present | notPresent`); `appetiteChanges` has its own enum.

Unified ids = the HealthKit names (`abdominalCramps`, `acne`, `bloating`, `breastPain`, `headache`,
`hotFlashes`, `lowerBackPain`, `moodChanges`, `nightSweats`, `pelvicPain`, `vaginalDryness`, …). M1
registers the 22 that Apple Health's Cycle Tracking offers (#34); the rest come with M4.
On Android they map to `SymptomRecord` symptom types (framework API 37, one permission per
symptom) once that's implemented (M4). Build the symptom-type map then.

## Mapping rules (apply to every row)

1. **One unified id → at most one native type per platform**, except declared combined ids
   (`distance`, `speed`, `power`), which list their HK members.
2. **Lossy value mappings are explicit.** If a unified value has no native equivalent, writes reject
   with `INVALID_ARGUMENT` (`data.reason: 'valueUnsupportedOnPlatform'`) and reads never produce it.
   Never silently coerce.
3. **Extra native fields go into `metadata`** with a namespaced key (`hc.measurementLocation`,
   `hk.HKMetadataKeyHeartRateMotionContext`) instead of being dropped, so no data is lost. Typed fields only where the unified shape needs
   them (#20).
4. **Read-only types** set `writable: false` in the registry; writes reject with `READ_ONLY_TYPE`.
5. **Newer types** carry `minOS` (iOS) or a Health Connect feature constant (Android); unsupported →
   `UNSUPPORTED_TYPE`.
