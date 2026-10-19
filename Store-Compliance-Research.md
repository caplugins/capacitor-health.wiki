# Store review and compliance

What an app using this plugin must do to pass App Store and Google Play review, and what the plugin
does to make that easy. The README's setup section is built from this file. Sources and detail:
[Reference: HealthKit and Capacitor Facts](Reference-HealthKit-and-Capacitor-Facts#b6-infoplist-entitlements-and-review)
and [Reference: Health Connect Policy](Reference-Health-Connect-Policy#c7-manifest-requirements).

## What the plugin guarantees

- It **declares no health permissions** in its AndroidManifest and requests none on its own. Apps
  only get what they declare and ask for.
- It never sends health data anywhere (no network, analytics or logs).
- It checks declarations before requesting permissions (`MISSING_DECLARATION`), so a missing
  Info.plist key doesn't crash the app.
- It never stores anything in iCloud (it stores nothing at all).

## iOS / App Store

The app must:

1. **Enable the HealthKit capability** on every target that uses the plugin. That's the
   `com.apple.developer.healthkit` entitlement, plus `com.apple.developer.healthkit.access` as an
   empty array unless the app uses clinical records.
2. **Add Info.plist usage strings:**
   - `NSHealthShareUsageDescription` (read) and `NSHealthUpdateUsageDescription` (write). Missing
     strings crash `requestAuthorization`; the plugin pre-checks and rejects instead. Strings must
     say what the app does with the data specifically; vague strings get rejected.
   - `NSHealthClinicalHealthRecordsShareUsageDescription` only for clinical records.
   - Workout routes need no location usage strings: they're HealthKit data, authorized in the
     Health sheet ("Workout Routes"), and the plugin never uses Core Location's services.
3. **Background delivery (later):** `com.apple.developer.healthkit.background-delivery`.
4. **Clinical records (opt-in add-on only, D6):** the Clinical Health Records capability
   (`healthkit.access` = `health-records`). Apple rejects the capability if the app doesn't use it,
   which is why clinical records may live in a separate opt-in module.
5. **Review guidelines:**
   - **2.5.1:** use HealthKit for health and fitness purposes, integrate with the Health app, and
     **mention the HealthKit integration in the app description** and in the UI.
   - **5.1.3(i):** no advertising, marketing or data-mining use; no disclosure to third parties
     without consent. Disclose the specific health data collected.
   - **5.1.3(ii):** don't write false or inaccurate data into HealthKit; **don't store personal
     health information in iCloud**.
   - A **privacy policy** is required for any HealthKit app.
6. **App Privacy (nutrition label):** declare "Health" data if anything read from HealthKit leaves
   the device. Data processed only on device isn't "collected".
7. Don't add `healthkit` to `UIRequiredDeviceCapabilities` unless you want to exclude devices
   without Health. iPad has had Health since iPadOS 17; call `isAvailable()`.

**Open risk [verify in M0]:** does the binary referencing clinical-record or medication APIs trigger
App Store Connect warnings (missing purpose strings or entitlements) for apps that never call them?
If so, compile those parts behind a separate pod subspec / SPM product.

## Android / Google Play

The app must:

1. **Declare only the permissions it uses** in `AndroidManifest.xml`, e.g. for a cycle tracker:

   ```xml
   <uses-permission android:name="android.permission.health.READ_MENSTRUATION"/>
   <uses-permission android:name="android.permission.health.WRITE_MENSTRUATION"/>
   <uses-permission android:name="android.permission.health.READ_HEALTH_DATA_HISTORY"/>
   ```

   Play rejects health permissions that aren't needed for a user-facing feature. Exercise routes
   are location data: declare `READ_EXERCISE_ROUTES` / `WRITE_EXERCISE_ROUTE` only for a feature that
   shows or records routes (decision #70).
2. **Rationale / privacy screen:** an activity handling
   `androidx.health.ACTION_SHOW_PERMISSIONS_RATIONALE` (Android ≤13) and an `activity-alias` for
   `android.intent.action.VIEW_PERMISSION_USAGE` with category
   `android.intent.category.HEALTH_PERMISSIONS` and permission
   `android.permission.START_VIEW_PERMISSION_USAGE` (Android 14+). It must show **the same privacy
   policy as the Play listing**. The plugin ships a default activity that opens
   `plugins.CapacitorHealth.privacyPolicyUrl` from `capacitor.config` (decision #19; both paths
   checked on emulators: the alias on API 34 in T14, the intent filter on API 33 in decision #45);
   the app can replace it.
3. `<queries><package android:name="com.google.android.apps.healthdata"/></queries>`: the plugin
   ships this (manifest merge).
4. **Play Console → App content → Health apps declaration:** list every Health Connect permission
   with a justification tied to a user-facing feature ("needed for app functionality" is a known
   rejection reason). Re-file whenever a permission is added or dropped. Access is tied to the
   package name, so staging and prod package ids each need it.
5. **Heightened scrutiny:** reproductive health data (explicitly `MENSTRUAL_CYCLE_PHASE`), and also
   alcohol, blood pressure, skin temperature and symptoms. Tie each to a visible feature. Approved
   use cases include "menstrual cycle tracking for wellness".
6. **Prohibited:** ads (including personalised ads) from Health Connect data, selling or transferring
   it to third parties, credit/insurance/employment decisions, headless apps, child-only targeting.
7. **Data safety form:** declare health data collected/shared as applicable. A privacy policy is
   required in the app and on the listing.
8. **minSdk:** Jetpack `connect-client` declares `minSdk 26`; the Health Connect app runs on API 28+.
   Apps on a lower minSdk either raise it to 26 or use `tools:overrideLibrary` and only touch Health
   Connect on API 28+ (the plugin's `isAvailable()` must handle that safely).

## Medical records (both platforms)

Health Connect medical records (FHIR) are experimental and Google says the Play policy for them is
"still being developed". HealthKit clinical records need a dedicated capability. Both are deferred
in the opt-in add-on (D6).

## For consuming apps in privacy-sensitive categories (e.g. cycle tracking)

Not plugin requirements, but worth repeating in the README's "privacy" section:

- Don't forward health-platform data to analytics, ads or attribution SDKs (Apple 5.1.3; Play
  Health Connect policy). Flo's FTC order and the 2025 Flo/Meta verdict are the cautionary tales.
- Treat data shared user-to-user (e.g. partner features) as disclosure to a third party: get
  explicit, specific consent, or share only derived app data.
