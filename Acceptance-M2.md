# M2 acceptance (T35)

The example app's acceptance runner (`example-app/src/acceptance.ts`) run on
2026-10-17 for the 98 M2 types. On top of M1's cycle (write, read shape, upsert, stale version,
`getChanges`, delete; [Acceptance M1](Acceptance-M1)) it reads every quantity back in each of its units and
aggregates the sample's day in 6-hour buckets with every metric the type has; aggregate-only types
aggregate without samples. The M1 types passed again in every run below (the iOS 26.5 period miss is
noted under open items).

| Run | Where | Access |
|---|---|---|
| iOS 27, granted | iPhone 17 Pro simulator, iOS 27.0 | all topics granted |
| iOS 26.5, granted | iPhone 17 Pro simulator, iOS 26.5, fresh install | "Turn On All" |
| iOS 26.5, denied | same, fresh install | "Don't Allow" |
| Android 14, granted / denied | `Pixel_7_Pro_API_34` emulator | all permissions granted / every health permission revoked (`pm revoke`) |
| Android 13, granted / denied | `Pixel_7_Pro_API_33` emulator, Health Connect app from Play | all permissions and history granted / Health Connect's data and grants cleared (`pm clear`) |

Open items:

- **iOS 26.5: `bloodPressure` stays `notDetermined`.** HealthKit on the iOS 26.5 simulator never
  shows the two blood pressure types: a fresh install asking for `bloodPressure` alone gets no sheet,
  and its log says `Finished prompting authorization request to share (BloodPressureDiastolic,
  BloodPressureSystolic), read (…)` at once; read and write stay `notDetermined` and writes reject
  with `PERMISSION_DENIED` "Authorization is not determined". The plugin asks for the right types
  (iOS 27 shows them as one "Blood Pressure" row and the cycle passes), and asking for the
  correlation type itself raises an exception on 26.5 too. Check on an iOS 26 device in the real-device pass (old task V4, now a GitHub issue); if it
  happens there, document it as an iOS 26 limitation.
- **iOS 26.5: `menstruationPeriod`** (an M1 type) wasn't found by `clientId` after the write; the
  delete by `clientId` worked and the same run passes on iOS 27. This simulator holds periods from
  the T22 fresh-app checks, and a period next to another app's flow days merges with them and takes
  the first day's `clientId` (documented in the README), which is the likely cause. Not confirmed.

| Type | iOS 27 | iOS 26.5 | iOS 26.5 denied | Android 14 | Android 14 denied | Android 13 | Android 13 denied |
|---|---|---|---|---|---|---|---|
| `steps` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | ✓ (aggregate) | ✓ | ✓ (aggregate) | ✓ |
| `distance` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | ✓ (units, aggregate) | ✓ | ✓ (units, aggregate) | ✓ |
| `distanceWalkingRunning` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `distanceCycling` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `distanceSwimming` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `distanceWheelchair` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `distanceDownhillSnowSports` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `distanceCrossCountrySkiing` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `distancePaddleSports` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `distanceRowing` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `distanceSkatingSports` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `activeEnergy` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | ✓ (units, aggregate) | ✓ | ✓ (units, aggregate) | ✓ |
| `basalEnergy` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | aggregate-only ✓ | aggregate-only ✓ | aggregate-only ✓ | aggregate-only ✓ |
| `basalMetabolicRate` | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported | ✓ (units) | ✓ | ✓ (units) | ✓ |
| `totalEnergy` | aggregate-only ✓ | aggregate-only ✓ | aggregate-only ✓ empty | ✓ (units, aggregate) | ✓ | ✓ (units, aggregate) | ✓ |
| `floorsClimbed` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | ✓ (aggregate) | ✓ | ✓ (aggregate) | ✓ |
| `elevationGained` | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported | ✓ (units, aggregate) | ✓ | ✓ (units, aggregate) | ✓ |
| `wheelchairPushes` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | ✓ (aggregate) | ✓ | ✓ (aggregate) | ✓ |
| `stepsCadence` | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported | ✓ (aggregate) | ✓ | ✓ (aggregate) | ✓ |
| `speed` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | ✓ (units, aggregate) | ✓ | ✓ (units, aggregate) | ✓ |
| `walkingSpeed` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `runningSpeed` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `cyclingSpeed` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `crossCountrySkiingSpeed` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `paddleSportsSpeed` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `rowingSpeed` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `power` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | ✓ (aggregate) | ✓ | ✓ (aggregate) | ✓ |
| `runningPower` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `cyclingPower` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `cyclingFunctionalThresholdPower` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `cyclingCadence` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | ✓ (aggregate) | ✓ | ✓ (aggregate) | ✓ |
| `vo2Max` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | ✓ | ✓ | ✓ | ✓ |
| `exerciseTime` | read-only ✓ | read-only ✓ | ✓ read empty | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `standTime` | read-only ✓ | read-only ✓ | ✓ read empty | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `moveTime` | read-only ✓ | read-only ✓ | ✓ read empty | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `physicalEffort` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `workoutEffortScore` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `estimatedWorkoutEffortScore` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `walkingStepLength` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `walkingAsymmetry` | read-only ✓ | read-only ✓ | ✓ read empty | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `walkingDoubleSupport` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `stairAscentSpeed` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `stairDescentSpeed` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `sixMinuteWalkTestDistance` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `runningStrideLength` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `runningVerticalOscillation` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `runningGroundContactTime` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `walkingSteadiness` | read-only ✓ | read-only ✓ | ✓ read empty | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `swimmingStrokeCount` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `standHour` | read-only ✓ | read-only ✓ | ✓ read empty | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `walkingSteadinessEvent` | read-only ✓ | read-only ✓ | ✓ read empty | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `heartRate` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | ✓ (aggregate) | ✓ | ✓ (aggregate) | ✓ |
| `restingHeartRate` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | ✓ (aggregate) | ✓ | ✓ (aggregate) | ✓ |
| `walkingHeartRateAverage` | read-only ✓ | read-only ✓ | ✓ read empty | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `heartRateVariabilitySdnn` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `heartRateVariabilityRmssd` | ✓ (aggregate) | unsupported (osVersion) | unsupported | ✓ | ✓ | ✓ | ✓ |
| `heartRateRecovery` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `oxygenSaturation` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | ✓ | ✓ | ✓ | ✓ |
| `respiratoryRate` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | ✓ | ✓ | ✓ | ✓ |
| `bodyTemperature` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | ✓ (units) | ✓ | ✓ (units) | ✓ |
| `bloodPressure` | ✓ | ✗  PERMISSION_DENIED: Authorization is not determined | ✓ read empty, write PERMISSION_DENIED | ✓ | ✓ | ✓ | ✓ |
| `bloodGlucose` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | ✓ (units) | ✓ | ✓ (units) | ✓ |
| `atrialFibrillationBurden` | read-only ✓ | read-only ✓ | ✓ read empty | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `peripheralPerfusionIndex` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `highHeartRateEvent` | read-only ✓ | read-only ✓ | ✓ read empty | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `lowHeartRateEvent` | read-only ✓ | read-only ✓ | ✓ read empty | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `irregularHeartRhythmEvent` | read-only ✓ | read-only ✓ | ✓ read empty | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `hypertensionEvent` | read-only ✓ | read-only ✓ | ✓ read empty | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `sleepApneaEvent` | read-only ✓ | read-only ✓ | ✓ read empty | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `lowCardioFitnessEvent` | read-only ✓ | read-only ✓ | ✓ read empty | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `breathingDisturbances` | read-only ✓ | read-only ✓ | ✓ read empty | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `weight` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | ✓ (units, aggregate) | ✓ | ✓ (units, aggregate) | ✓ |
| `height` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | ✓ (units, aggregate) | ✓ | ✓ (units, aggregate) | ✓ |
| `bodyFat` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | ✓ | ✓ | ✓ | ✓ |
| `leanBodyMass` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | ✓ (units) | ✓ | ✓ (units) | ✓ |
| `boneMass` | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported | ✓ (units) | ✓ | ✓ (units) | ✓ |
| `bodyWaterMass` | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported | ✓ (units) | ✓ | ✓ (units) | ✓ |
| `bmi` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `waistCircumference` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `electrodermalActivity` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `forcedVitalCapacity` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `forcedExpiratoryVolume1` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `peakExpiratoryFlowRate` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `inhalerUsage` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `bloodAlcoholContent` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `numberOfAlcoholicBeverages` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `numberOfTimesFallen` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `uvExposure` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `timeInDaylight` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `environmentalAudioExposure` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `headphoneAudioExposure` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `environmentalSoundReduction` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `underwaterDepth` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `waterTemperature` | ✓ (units, aggregate) | ✓ (units, aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `insulinDelivery` | ✓ (aggregate) | ✓ (aggregate) | ✓ read empty, write PERMISSION_DENIED | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `environmentalAudioExposureEvent` | read-only ✓ | read-only ✓ | ✓ read empty | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `headphoneAudioExposureEvent` | read-only ✓ | read-only ✓ | ✓ read empty | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
| `nikeFuel` | read-only ✓ | read-only ✓ | ✓ read empty | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) | unsupported (notOnPlatform) |
