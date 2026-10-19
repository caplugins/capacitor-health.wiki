# HealthKit behaviour, special APIs, and Capacitor 8 scaffolding

Researched 2026-10-15 during planning. Method: npm registry metadata and published tarballs (not READMEs), Apple's documentation JSON, the published `connect-client` AARs on Google Maven, and developer.android.com. Anything not confirmed against a primary source is marked **[unverified]**. Re-check before relying on version numbers; they move.

> **Later findings (added 2026-10-19).** Some tags below were settled during the build; the text is
> kept as researched. Wrist temperature is not shareable: HealthKit disallows sharing it
> (decision #43). Correlations: HealthKit authorizes the member types, and asking to share the blood
> pressure correlation type raises an exception (decisions #54, #71). Statistics remove overlap
> between sources (decision #57). Workout routes are authorized as their own type (decision #70).
> Still open: whether third parties can write medications, background-delivery frequency limits for
> `menstrualFlow`, and the CocoaPods trunk date.

For the full list of HealthKit identifiers see [registry/catalogs/healthkit-types.md](https://github.com/caplugins/capacitor-health/blob/main/registry/catalogs/healthkit-types.md) (generated from the iOS 27 SDK).

## Headline contradictions / surprises

1. **Two existing plugins now handle menstrual data, so "none fit" is only partly true.**
   - `cordova-plugin-health` **3.3.0 (2026-09-26)** added `menstruation_flow` on iOS and Android, plus `menstruation_period` on Android only. It also added basal body temperature, skin temperature and Apple wrist temperature. Cordova plugins run in Capacitor. Its Android code is Java and calls `runBlocking`.
   - `@kiwi-health/capacitor-health-connect` **0.0.43 (2026-09-29)** is Android-only. It is a maintained fork of ubie-oss. It covers **all** HC cycle records (MenstruationFlow, MenstruationPeriod, IntermenstrualBleeding, CervicalMucus, OvulationTest, SexualActivity, BasalBodyTemperature) and has changes-token and history support. Its peer dependency is `@capacitor/core ^7`.
   - None of the general Capacitor plugins (@capgo, mley, Ionic's new official `@capacitor/health-fitness`, flomentum) has **any** menstrual or reproductive types.
2. **`HKCategoryValueMenstrualFlow` is deprecated as of iOS 18.** It is replaced by `HKCategoryValueVaginalBleeding`. The raw values are the same (unspecified=1, light=2, medium=3, heavy=4, none=5). The `menstrualFlow` *type* itself is not deprecated.
3. **iOS 27 (HealthKit "June 2026" updates) adds three things:**
   - **Time-limited read authorization.** Users can grant only a recent window of history. `getEarliestAuthorizedSampleDateForTypes:completion:` (Swift: async `earliestAuthorizedSampleDate(for: Set<HKObjectType>)`, returns a type→date dictionary) reports that window.
   - **Menopause API:** `menopausalState` and `bleedingAfterMenopause`.
   - **Workout zones.**
4. **Android 17 (API 37) framework Health Connect adds new types that the Jetpack `connect-client` (1.2.0-alpha06) does not expose yet:**
   - `MenstrualCyclePhaseRecord` (READ/WRITE_MENSTRUAL_CYCLE_PHASE)
   - `SymptomRecord`, covering about 60 symptom types (cramps, bloating, acne, breast tenderness, mood change and others) with severity
   - `AlcoholConsumptionRecord`
5. **The `connect-client` build requirements are the real constraint, more than minSdk:**
   - Stable `1.1.0` needs `minCompileSdk=36` and AGP ≥ 8.9.1. That fits the Capacitor 8 template (compileSdk 36).
   - `1.2.0-alpha06` needs `minCompileSdk=37` and **AGP ≥ 9.1.0**. Most apps can't use it yet.
   - Both AARs declare `minSdkVersion 26`, so apps below that must raise minSdk to 26 or use `tools:overrideLibrary` and gate at runtime. The HC app itself needs API 28+.
   - The 1.2.0-alpha05 release notes say "minSdk 24", but the published AAR still says 26. The notes and the artifact disagree.
6. **Health Connect permission naming:** the read permission is `READ_EXERCISE_ROUTES` (plural) and the write permission is `WRITE_EXERCISE_ROUTE` (singular). The data-types doc table wrongly shows `READ_EXERCISE_ROUTE`.

---


## B. Apple HealthKit (reproductive)

### B1. Types and minimum iOS (from Apple doc JSON `introducedAt`)

| Identifier | Kind | iOS | Value enum |
|---|---|---|---|
| `menstrualFlow` | category | 9.0 | `HKCategoryValueVaginalBleeding` (iOS 18+); formerly `HKCategoryValueMenstrualFlow`. Requires `HKMetadataKeyMenstrualCycleStart` |
| `intermenstrualBleeding` | category | 9.0 | `HKCategoryValue.notApplicable` |
| `infrequentMenstrualCycles` | category | 16.0 | notApplicable (written by the Health app's cycle deviation detection) |
| `irregularMenstrualCycles` | category | 16.0 | " |
| `persistentIntermenstrualBleeding` | category | 16.0 | " |
| `prolongedMenstrualPeriods` | category | 16.0 | " |
| `cervicalMucusQuality` | category | 9.0 | `HKCategoryValueCervicalMucusQuality` |
| `ovulationTestResult` | category | 9.0 | `HKCategoryValueOvulationTestResult` |
| `progesteroneTestResult` | category | 15.0 | `HKCategoryValueProgesteroneTestResult` |
| `pregnancyTestResult` | category | 15.0 | `HKCategoryValuePregnancyTestResult` |
| `sexualActivity` | category | 9.0 | notApplicable + `HKMetadataKeySexualActivityProtectionUsed` |
| `contraceptive` | category | 14.3 | `HKCategoryValueContraceptive` |
| `pregnancy` | category | 14.3 | notApplicable |
| `lactation` | category | 14.3 | notApplicable |
| `bleedingDuringPregnancy` | category | 18.0 | `HKCategoryValueVaginalBleeding` |
| `bleedingAfterPregnancy` | category | 18.0 | `HKCategoryValueVaginalBleeding` |
| **`bleedingAfterMenopause`** | category | **27.0** | `HKCategoryValueVaginalBleeding` |
| **`menopausalState`** | category | **27.0** | `HKCategoryValueMenopausalState` (menopause, perimenopause, none). **Point-in-time only:** start must equal end, otherwise the save fails |
| `basalBodyTemperature` | quantity | 9.0 | degC/degF |
| `appleSleepingWristTemperature` | quantity | 16.0 | Read-only in practice (written by Apple Watch) **[unverified: whether writes are rejected]** |
| Symptoms: `abdominalCramps`, `acne`, `appetiteChanges`, `bloating`, `breastPain`, `chills`, `constipation`, `diarrhea`, `fatigue`, `headache`, `hotFlashes`, `lowerBackPain`, `moodChanges`, `nausea`, `pelvicPain`, `sleepChanges` | category | 13.6 | `HKCategoryValueSeverity` (most); `HKCategoryValuePresence` (moodChanges, sleepChanges); `HKCategoryValueAppetiteChanges` (appetiteChanges) |
| Symptoms: `drySkin`, `hairLoss`, `memoryLapse`, `nightSweats`, `vaginalDryness` | category | 14.0 | `HKCategoryValueSeverity` |

Source pattern: `https://developer.apple.com/documentation/healthkit/hkcategorytypeidentifier/<name>`

### B2. The iOS 18 enum change
- `HKCategoryValueMenstrualFlow` is **deprecated** on iOS 18.0 / watchOS 11.0 / macOS 15.0. Its cases are `unspecified, none, light, medium, heavy`.
- `HKCategoryValueVaginalBleeding` was introduced in iOS 18.0 with `unspecified=1, light=2, medium=3, heavy=4, none=5`. These are the same raw values as the old enum, so stored data is compatible.
- Apple says to use VaginalBleeding for the bleeding-related types, including `menstrualFlow`, `bleedingDuringPregnancy` and `bleedingAfterMenopause`.
- Use the old enum symbol only behind `#available(iOS 18)` fallbacks. The plugin's deployment target is 15, so both are needed, or use raw ints.
- Sources: https://developer.apple.com/documentation/healthkit/hkcategoryvaluemenstrualflow, https://developer.apple.com/documentation/healthkit/hkcategoryvaluevaginalbleeding

### B3. `HKMetadataKeyMenstrualCycleStart`
- It is **required** on every `menstrualFlow` sample.
- Value semantics: `true` marks the sample that starts a menstrual cycle (period day 1); `false` marks every other sample in that period.
- You can store a period as one sample covering the whole period (start = period start, end = period end, key = true), or as one sample per day/segment (first = true, rest = false).
- Source: https://developer.apple.com/documentation/healthkit/hkmetadatakeymenstrualcyclestart, https://developer.apple.com/documentation/healthkit/hkcategorytypeidentifier/menstrualflow

### B4. Read-authorization privacy: confirmed
- "your app cannot determine whether or not a user has granted permission to read data. If you are not given permission, it simply appears as if there is no data." (`authorizationStatus(for:)` covers **share** permission only.)
- `requestAuthorization` succeeding means only that the prompt completed.
- `getRequestStatusForAuthorization` tells you whether a prompt *would* be shown. It does not tell you what was granted.
- **New in iOS 27:**
  - Users can pick "recent window" or "full history" on a second screen of the authorization sheet.
  - `getEarliestAuthorizedSampleDateForTypes:completion:` returns a date only for **limited** grants.
  - Full access and denied access both return no entry.
  - The boundary is evaluated on the sample's **end** date.
  - Treat data before that date as unknown, not absent.
  - This applies only to sample types.
- Sources: https://developer.apple.com/documentation/healthkit/hkhealthstore/authorizationstatus(for:), https://developer.apple.com/documentation/healthkit/authorizing-access-to-health-data, https://developer.apple.com/documentation/healthkit/hkhealthstore/getearliestauthorizedsampledate(for:completion:)

### B5. Incremental sync and background
- **`HKAnchoredObjectQuery`** returns new samples plus `HKDeletedObject`s since an `HKQueryAnchor`. Persist the anchor by archiving it with NSKeyedArchiver.
  - It can also be long-running via `updateHandler`.
  - With a saved anchor it is automatically scoped under limited authorization (iOS 27).
  - A multi-type form exists: `init(queryDescriptors:anchor:limit:resultsHandler:)`.
- **`HKObserverQuery` + `enableBackgroundDelivery(for:frequency:)`:**
  - Requires the **`com.apple.developer.healthkit.background-delivery`** entitlement (iOS 15+). Without it the call fails with `errorAuthorizationDenied`.
  - Register observer queries at app launch, in `didFinishLaunching`. For Capacitor, do it in the plugin's `load()` or the AppDelegate.
  - You must call the observer completion handler. After 3 missed calls, HealthKit stops delivering.
  - The wake rate is at most once per frequency period. "Some sample types have a maximum frequency of hourly" (e.g. stepCount on iOS). Apple does not publish per-category limits: **[unverified]** for menstrualFlow.
  - Background delivery does not work in the Simulator.
- **Locked device:** the HealthKit store is encrypted when the device is locked, so background **reads** can fail (database inaccessible). Writes are cached until unlock.
- Sources: https://developer.apple.com/documentation/healthkit/hkanchoredobjectquery, https://developer.apple.com/documentation/healthkit/hkhealthstore/enablebackgrounddelivery(for:frequency:withcompletion:), https://developer.apple.com/documentation/healthkit/protecting-user-privacy

### B6. Info.plist, entitlements and review
- **Info.plist:**
  - `NSHealthShareUsageDescription` (read) and `NSHealthUpdateUsageDescription` (write). If either is missing, the app **crashes** on `requestAuthorization`.
  - `NSHealthClinicalHealthRecordsShareUsageDescription` only for clinical records.
  - Optional `NSHealthRequiredReadAuthorizationTypeIdentifiers` (clinical only, ≥3 types).
- **Entitlements:**
  - `com.apple.developer.healthkit` = true.
  - `com.apple.developer.healthkit.access` is an array, empty unless you use `health-records`.
  - `com.apple.developer.healthkit.background-delivery` if you use background delivery.
- Do not add `healthkit` to `UIRequiredDeviceCapabilities` unless you want to exclude devices without Health. iPad has Health since iPadOS 17.
- Call `HKHealthStore.isHealthDataAvailable()` first.
- **App Review:**
  - **2.5.1:** "HealthKit should be used for health and fitness purposes and integrate with the Health app", and you must indicate the integration in the app description.
  - **5.1.3(i):** no advertising, marketing or data-mining use; disclose the specific health data collected.
  - **5.1.3(ii):** must not write false or inaccurate data into HealthKit, and **may not store personal health information in iCloud**.
- **Apple "Protecting user privacy" doc:**
  - The use must be clear "in both your marketing text and your user interface".
  - You must clearly disclose how HealthKit data is used.
  - A **privacy policy is required** for any HealthKit app.
- Sources: https://developer.apple.com/app-store/review/guidelines/ (2.5.1, 5.1.3), https://developer.apple.com/documentation/healthkit/protecting-user-privacy, https://developer.apple.com/documentation/healthkit/setting-up-healthkit

### B7. Recent HealthKit API changes (Apple "HealthKit updates" page)
- **June 2026 (iOS 27):**
  - Workout zones (`HKWorkoutZoneGroup`, `preferredWorkoutZoneConfiguration(for:)`).
  - **Menopause API** (`menopausalState`, `HKCategoryValueMenopausalState`, `bleedingAfterMenopause`).
  - Limited-history authorization plus `getEarliestAuthorizedSampleDateForTypes:completion:`.
- **June 2025 (iOS 26):**
  - `HKLiveWorkoutBuilder` / workout sessions on **iPhone**.
  - **Medications:** `HKUserAnnotatedMedicationQueryDescriptor`, `HKUserAnnotatedMedicationType`, `HKMedicationDoseEvent` / `HKMedicationDoseEventType`.
- **Sep 2024:** underwaterDepth and waterTemperature.
- **June 2024 (iOS 18):**
  - State of Mind (`HKStateOfMind`), PHQ-9/GAD-7 (`HKScoredAssessment`).
  - bleedingDuring/AfterPregnancy.
  - workoutEffortScore.
  - visionOS.
- **June 2023 (iOS 17):** HealthKit on iPadOS, cycling power/speed/cadence, time in daylight.
- Source: https://developer.apple.com/documentation/updates/healthkit

---


## G. HealthKit areas needing special APIs (beyond plain quantity/category samples)

| Area | API | Read / write |
|---|---|---|
| Workouts | `HKWorkout`; build with `HKWorkoutBuilder` (iOS 12+), `HKLiveWorkoutBuilder` + `HKWorkoutSession` (**iOS 26+ on iPhone**); workout activities, events, `workoutEffortScore` relation (iOS 18); zones (iOS 27, read) | Read and write |
| Workout routes | `HKWorkoutRoute` (series sample); write via `HKWorkoutRouteBuilder` (`insertRouteData`, `finishRoute(with: workout)`); read via `HKWorkoutRouteQuery` (CLLocation stream) | Read and write (needs its own `HKSeriesType.workoutRoute()` auth) |
| Sleep | `sleepAnalysis` category: `inBed`, `asleepUnspecified`, `awake`, `asleepCore`, `asleepDeep`, `asleepREM` (`asleep` is deprecated). In-bed and stage samples overlap; stages don't overlap each other | Read and write |
| Correlations | `HKCorrelation`: `bloodPressure` (systolic + diastolic samples), `food` (nutrition samples). Authorize the member quantity types, not the correlation type **[from memory; verify]** | Read and write |
| Characteristics | `dateOfBirthComponents()`, `biologicalSex()`, `bloodType()`, `fitzpatrickSkinType()`, `wheelchairUse()`, `activityMoveMode()` (synchronous getters) | **Read-only** |
| ECG | `HKElectrocardiogram` + `HKElectrocardiogramQuery` for voltages | **Read-only** ("read-only access to ECG data saved by Apple Watch") |
| Heartbeat series | `HKHeartbeatSeriesSample` + `HKHeartbeatSeriesQuery`; build with `HKHeartbeatSeriesBuilder` | Read and write |
| Audiograms | `HKAudiogramSample(sensitivityPoints:…)` | Read and write |
| State of Mind (iOS 18) | `HKStateOfMind` (kind, valence, labels, associations); `HKScoredAssessment` (PHQ-9 / GAD-7) | Read and write |
| Medications (iOS 26) | `HKUserAnnotatedMedicationQueryDescriptor` → `HKUserAnnotatedMedication` (nickname, isArchived, hasSchedule, medication concept with RxNorm codes); `HKMedicationDoseEvent` samples (logStatus, scheduled/dose quantity) | Read; **writes not offered to third parties [unverified]**; per-object style authorization (kingstinct exposes `requestMedicationsAuthorization`) |
| Clinical records | `HKClinicalRecord` (FHIR JSON) via `HKClinicalTypeIdentifier`. Needs the **Clinical Health Records** capability (`com.apple.developer.healthkit.access` = `health-records`) and `NSHealthClinicalHealthRecordsShareUsageDescription`. Shown on a separate permission sheet. App Review rejects the capability if unused | **Read-only** |
| Vision prescriptions (iOS 16) | `HKVisionPrescription` / `HKGlassesPrescription` / `HKContactsPrescription`, with image/PDF attachments (`HKAttachmentStore`); **per-object read authorization** via `requestPerObjectReadAuthorization(for:predicate:)` | Read and write |
| Statistics | `HKStatisticsQuery` / `HKStatisticsCollectionQuery` (anchor date + interval components; can be long-running). **Quantity types only**. Options: cumulativeSum vs discrete min/max/avg/mostRecent, `separateBySource`. The sum dedupes overlapping sources by Health app priority **[from memory]** | Read |
| Activity rings | `HKActivitySummaryQuery` | Read-only |
| Menopause (iOS 27) | `menopausalState` is point-in-time (start == end) | Read and write |
| Limited history (iOS 27) | `getEarliestAuthorizedSampleDateForTypes:completion:`; earlier, `earliestPermittedSampleDate()` (store-wide) | – |
| Deletion | Apps can delete only samples they created (`delete`, `deleteObjects(of:predicate:)`) **[from memory]** | – |

Sources: https://developer.apple.com/documentation/healthkit/hkworkoutbuilder, https://developer.apple.com/documentation/healthkit/hkworkoutroutebuilder, https://developer.apple.com/documentation/healthkit/hkcategoryvaluesleepanalysis, https://developer.apple.com/documentation/healthkit/hkcorrelationtypeidentifier, https://developer.apple.com/documentation/healthkit/hkhealthstore, https://developer.apple.com/documentation/healthkit/hkelectrocardiogram, https://developer.apple.com/documentation/healthkit/hkaudiogramsample, https://developer.apple.com/documentation/healthkit/hkstateofmind, https://developer.apple.com/documentation/healthkit/hkuserannotatedmedicationquerydescriptor, https://developer.apple.com/documentation/healthkit/accessing-health-records, https://developer.apple.com/documentation/healthkit/hkvisionprescription, https://developer.apple.com/documentation/healthkit/hkstatisticscollectionquery, https://developer.apple.com/documentation/healthkit/logging-symptoms-associated-with-a-medication

## D. Capacitor 8 plugin scaffolding
- The generator is still **`npm init @capacitor/plugin`** (`@capacitor/create-plugin` **0.22.0**, 2026-03-24). Also available as `npx @capacitor/create-plugin`.
- Options include `--android-lang kotlin|java`. **Java is the default**, so pass `kotlin`.
- The template generates **both** `Package.swift` (swift-tools 5.9, `.iOS(.v15)`, depends on `capacitor-swift-pm`) **and** a `.podspec` (`ios.deployment_target = '15.0'`).
- Capacitor 8 apps default to **SPM** for new iOS projects; CocoaPods is still supported. The CocoaPods trunk becomes read-only in Dec 2026 per third-party guides **[unverified]**.
- Android template:
  - `compileSdk 36`, `minSdk 24`, `targetSdk 36`.
  - AGP 8.13.0, Gradle 8.14.3, Kotlin 2.2.20, Java 21.
- Capacitor 8 requires Xcode 26+, Android Studio Otter 2025.2.1+ and Node 22+ (from the upgrade guides).
- Sources: https://www.npmjs.com/package/@capacitor/create-plugin, https://capacitorjs.com/docs/updating/8-0, https://capawesome.io/blog/how-to-upgrade-your-capacitor-plugin-to-capacitor-8/

---

