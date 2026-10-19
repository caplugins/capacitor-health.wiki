# Reference: Health Connect facts and Play policy

Researched 2026-10-15 during planning. Method: npm registry metadata and published tarballs (not READMEs), Apple's documentation JSON, the published `connect-client` AARs on Google Maven, and developer.android.com. Anything not confirmed against a primary source is marked **[unverified]**. Re-check before relying on version numbers; they move.

This page holds the non-catalog parts of the planning research (library versions, history and
background permissions, the changes API, availability, manifest, Play policy, rate limits,
coroutines). The record tables are in [registry/catalogs/health-connect.md](https://github.com/caplugins/capacitor-health/blob/main/registry/catalogs/health-connect.md) in the code repo.

> **Later findings (added 2026-10-19).** cordova-plugin-health's code builds the same `market://`
> intent with the `overlay` / `callerId` extras (see [Reference: Prior Art §G](Reference-Prior-Art#g-borrow-notes-t05-2026-10-15)),
> which corroborates C6's "[unverified verbatim]" note.
> Still open: whether sexual activity is in Play's heightened-scrutiny list, and the FHIR version of
> medical records (deferred to the opt-in add-on).

## C. Google Health Connect

### C1. `androidx.health.connect:connect-client` versions and requirements (from Google Maven artifacts)

| Version | Date | AAR `minSdkVersion` | `minCompileSdk` | min AGP |
|---|---|---|---|---|
| **1.1.0** (latest stable) | 2025-10-08 | **26** | **36** | 8.9.1 |
| 1.2.0-alpha04 / -alpha05 | 2026-04-22 / 2026-08-12 | 26 (the alpha05 notes say "minSdk 24", **contradicting the artifact**) | – | – |
| **1.2.0-alpha06** (latest overall) | 2026-08-26 | **26** | **37** | **9.1.0** |

- Transitive dependencies (alpha06): `kotlinx-coroutines-android` 1.9.0, `kotlin-stdlib` 2.1.20, Guava 32 (android), `androidx.activity` 1.2.0, `core-ktx` 1.12.0.
- **For a typical Capacitor 8 app (compileSdk 36, AGP 8.9–8.13, minSdk often below 26):**
  - Use **1.1.0**.
  - minSdk below 26: either raise the app to 26, or add `<uses-sdk tools:overrideLibrary="androidx.health.connect.client"/>` and never touch HC below API 28.
  - The HC app/module needs **API 28+** ("SDK supports Android 8 (API 26)+, the Health Connect app is only compatible with Android 9 (API 28)+").
  - The Capacitor 8 default app minSdk is 24.
- Release notes, 1.2.x alphas:
  - Skin temperature and mindfulness backwards compatibility (alpha01).
  - ActivityIntensity API (alpha01, Android 14+).
  - `getChanges(token, pageSize)` and richer exercise fields (alpha03).
  - Matchmaking API (alpha04).
- Sources: https://dl.google.com/android/maven2/androidx/health/connect/connect-client/maven-metadata.xml, https://developer.android.com/jetpack/androidx/releases/health-connect

### C2. Cycle-tracking records

The cycle-tracking record table (Jetpack 1.1.0+) and the Android 17 framework-only records
(`MenstrualCyclePhaseRecord`, `SymptomRecord`, `AlcoholConsumptionRecord`) are in the catalog kept in
the code repo: [registry/catalogs/health-connect.md §C2](https://github.com/caplugins/capacitor-health/blob/main/registry/catalogs/health-connect.md#c2-cycle-tracking-records-jetpack-110).

### C3. History limit
- By default an app can read data only from **30 days before any permission was first granted**.
  - Android 14+: no limit on reading **your own** data.
  - Android ≤13: the 30-day limit applies to all data.
- Older reads need `android.permission.health.READ_HEALTH_DATA_HISTORY`, gated by `HealthConnectFeatures.FEATURE_READ_HEALTH_DATA_HISTORY`.
  - It was added in 1.1.0-alpha10 and extended to Android ≤13 (APK) in 1.1.0-alpha11.
  - In the framework it is API 35 / U-ext 13.
- Uninstalling the app revokes everything; the 30-day window restarts on re-grant.
- Source: https://developer.android.com/health-and-fitness/guides/health-connect/develop/read-data

### C4. Background reads
- Uses `android.permission.health.READ_HEALTH_DATA_IN_BACKGROUND`, gated by `FEATURE_READ_HEALTH_DATA_IN_BACKGROUND` via `healthConnectClient.features.getFeatureStatus(...) == FEATURE_STATUS_AVAILABLE`.
- Google's sample uses a `CoroutineWorker` with `PeriodicWorkRequestBuilder(1, HOURS)` and `enqueueUniquePeriodicWork(KEEP)`.
- Without it, reads only work in the foreground. Consider a foreground service for long reads.
- Source: same as C3.

### C5. Changes API
- `getChangesToken(ChangesTokenRequest(recordTypes=…))` then `getChanges(token)`, which returns `changes`, `nextChangesToken` and `hasMore`. Use one token **per data type**, so that a revoked permission does not break all tokens.
- Change types:
  - `UpsertionChange` carries the full record. Skip records whose `dataOrigin` is your own package.
  - `DeletionChange` carries **only the id, not the type**. Store HC ids, or use single-type tokens.
- **An unused token expires within 30 days.** Recovery: re-read the last 30 days and dedupe by id or `clientRecordId`.
- `getChanges(token, pageSize)` was added in 1.2.0-alpha03.
- Writes use `clientRecordId` + `clientRecordVersion` for idempotent upserts. A higher version overwrites the existing record. T08 (API 34): an equal version also overwrites, a lower one is ignored silently, and the record id stays the same throughout (it's derived from `clientRecordId`). A delete by `clientRecordId` arrives as a `DeletionChange` with the record id only.
- Source: https://developer.android.com/health-and-fitness/guides/health-connect/develop/sync-data

### C6. Availability
- Android 14+: HC is a framework module (it cannot be uninstalled).
- Android 9–13: HC is the Play app `com.google.android.apps.healthdata` (released 2022-11-11).
- Work profiles are not supported.
- `HealthConnectClient.getSdkStatus(context)` returns one of `SDK_UNAVAILABLE`, `SDK_UNAVAILABLE_PROVIDER_UPDATE_REQUIRED` or `SDK_AVAILABLE` (`SDK_UNAVAILABLE = 1`, `SDK_UNAVAILABLE_PROVIDER_UPDATE_REQUIRED = 2`, `SDK_AVAILABLE = 3`; read with `javap -constants` from the 1.1.0 AAR on 2026-10-15). `DEFAULT_PROVIDER_PACKAGE_NAME` (`com.google.android.apps.healthdata`) is `internal` in Kotlin, so the plugin keeps its own copy.
- On `PROVIDER_UPDATE_REQUIRED`, Google's sample opens `market://details?id=com.google.android.apps.healthdata&url=healthconnect%3A%2F%2Fonboarding` with `setPackage("com.android.vending")` and `putExtra("overlay", true)` / `putExtra("callerId", packageName)` (found via search of the get-started doc; **[unverified verbatim]**).
- Sources: https://developer.android.com/health-and-fitness/guides/health-connect/plan/availability, https://developer.android.com/health-and-fitness/health-connect/get-started

### C7. Manifest requirements
```xml
<uses-permission android:name="android.permission.health.READ_MENSTRUATION"/> <!-- etc., one per type -->
<queries><package android:name="com.google.android.apps.healthdata"/></queries>
<!-- Android ≤13 -->
<activity android:name=".PermissionsRationaleActivity" android:exported="true">
  <intent-filter><action android:name="androidx.health.ACTION_SHOW_PERMISSIONS_RATIONALE"/></intent-filter>
</activity>
<!-- Android 14+ -->
<activity-alias android:name="ViewPermissionUsageActivity" android:exported="true"
    android:targetActivity=".PermissionsRationaleActivity"
    android:permission="android.permission.START_VIEW_PERMISSION_USAGE">
  <intent-filter>
    <action android:name="android.intent.action.VIEW_PERMISSION_USAGE"/>
    <category android:name="android.intent.category.HEALTH_PERMISSIONS"/>
  </intent-filter>
</activity-alias>
```
- The rationale activity **must show the same privacy policy as the Play listing**.
- Optional onboarding actions: `androidx.health.ACTION_SHOW_ONBOARDING` / `android.health.connect.action.SHOW_ONBOARDING`.
- Plugin note: these manifest entries can live in the plugin's own `AndroidManifest.xml`, which gets merged. cordova-plugin-health does this.
- Source: https://developer.android.com/health-and-fitness/guides/health-connect/develop/get-started

### C8. Google Play policy
- Every publish that uses HC types requires the **Health apps declaration** in Play Console → App content.
  - It needs a per-permission justification. "Needed for app functionality" is cited as a denial reason.
  - Request the minimum set of types.
  - Re-file whenever you add or drop a type. A new app version alone does not need re-filing.
  - Access is tied to the package name.
  - The legacy "Health Connect API Request form" users had to migrate by 2025-01-22.
- Approved use cases include "menstrual cycle tracking for wellness".
- **Reproductive health data (`READ_MENSTRUAL_CYCLE_PHASE` named explicitly) is "subject to heightened scrutiny".** You must tie it to a user-facing feature such as fertility tracking.
  - Alcohol, blood pressure, skin temperature and symptoms are in the same bucket.
  - Sexual activity is not called out by name **[unverified whether it's in the heightened list]**.
- Prohibited: ads (including personalised ads), selling or transfer to third parties, use for credit/insurance/employment decisions, headless apps, child-only targeting, cross-platform sync to incompatible platforms.
- A privacy policy is required both in-app and on the listing.
- New "[NEW]" permissions (alcohol, menstrual cycle phase, cough symptom) appear on the policy page. No effective dates were found.
- Sources: https://support.google.com/googleplay/android-developer/answer/12991134, https://developer.android.com/health-and-fitness/guides/health-connect/publish/declare-access

### C9. Rate limits
- Google documents only **qualitative** limits:
  - Reads/changelog: a periodic limit and a daily limit.
  - Insert/update/delete: periodic and daily call limits plus memory limits for bulk and single inserts.
  - Background is stricter than foreground.
- **No numbers are published.**
- Quota errors surface as `IllegalStateException` in Google's sample ("Backoff"). Default `pageSize` is 1000; paginate with `pageToken` (it can be `""` at the end).
- Prefer aggregates and changelogs; retry writes from the point of failure.
- Source: https://developer.android.com/health-and-fitness/health-connect/rate-limiting

### C10. Kotlin coroutines
- The whole `HealthConnectClient` API is `suspend`, and permissions use the `ActivityResultContract` `PermissionController.createRequestPermissionResultContract()`.
- **Use Kotlin for the Android side.** The Capacitor 8 generator supports `--android-lang kotlin`.
- Recommended structure:
  - A plugin-scoped `CoroutineScope(SupervisorJob() + Dispatchers.Main)`, cancelled in `handleOnDestroy()`.
  - `call.resolve` / `call.reject` from inside coroutines.
  - For permissions, build the intent with `contract.createIntent(context, perms)`, launch it via Capacitor's `startActivityForResult(call, intent, "cb")` with `@ActivityCallback`, then `contract.parseResult(...)`.
- A Java plugin would need `BuildersKt.runBlocking`, which blocks the plugin thread (cordova-plugin-health does this). Avoid it.
- Testing: `androidx.health.connect:connect-testing` provides `FakeHealthConnectClient`.

---


## E. Health Connect full catalog

The full record catalog (fields, permissions, aggregates, feature gates, client API, exercise routes,
aggregation rules and medical records) stays in the code repo, where `npm run registry:coverage`
reads it: [registry/catalogs/health-connect.md §E](https://github.com/caplugins/capacitor-health/blob/main/registry/catalogs/health-connect.md#e-health-connect-full-catalog-jetpack-connect-client-120-alpha06-110-identical-except-activityintensity).
