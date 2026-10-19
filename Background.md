# Background: why this plugin exists

For what to build, see [Requirements](Requirements).

## The short version

- Apps that track menstrual cycles need to read and write **reproductive health data** in Apple
  Health (HealthKit) and Google Health Connect: menstrual flow, periods, spotting, ovulation tests,
  cervical mucus, basal body temperature and so on.
- No Capacitor plugin does this on both platforms. The existing ones cover the fitness basics
  (steps, heart rate, workouts, sleep) and skip reproductive health.
- So we're writing **`@caplugins/capacitor-health`**: a public MIT package under the same npm scope
  as our earlier plugins (`@caplugins/capacitor-meta-sdk`, `@caplugins/capacitor-clevertap`).
- It's **general-purpose**. It covers everything HealthKit and Health Connect offer, read and write,
  so an app that needs cycle data *and* steps or heart rate uses one plugin, not two.
- Reproductive health ships first, because it's the gap nobody else fills.

## Why not an existing plugin

Checked against published package contents on Oct 15, 2026 (details in
[Reference: Prior Art](Reference-Prior-Art)):

- **General Capacitor health plugins have no reproductive types at all:** `@capgo/capacitor-health`
  8.11 (MPL-2.0), `capacitor-health` (mley) 8.4, Ionic's new official `@capacitor/health-fitness`
  1.0.2 (Oct 7, 2026), and a dozen forks. They cover a fixed fitness list (steps, distance,
  calories, heart rate, workouts, sleep, sometimes weight, blood pressure or BBT).
- **Partial option 1:** `cordova-plugin-health` 3.3 (Sep 26, 2026, MIT, usable in Capacitor) added
  menstrual **flow** on both platforms and **period** on Android only. It has no cervical mucus,
  ovulation tests, sexual activity or spotting, and its Android side blocks a thread per call
  (`runBlocking`).
- **Partial option 2:** `@kiwi-health/capacitor-health-connect` 0.0.43 (Sep 29, 2026, Apache-2.0)
  covers every Health Connect cycle record, with changes tokens and history. It's **Android-only**
  and declares Capacitor 7.
- Nothing gives iOS + Android, Capacitor 8, full reproductive coverage *and* the fitness types in
  one API. Forking would mean inheriting a model built around a handful of hard-coded types; ours
  needs a registry that scales to ~208 HealthKit identifiers and ~41 Health Connect records (plus
  Android 17's new framework records).

**Borrow from** (licences permitting, with attribution): kiwi (Apache-2.0) and cordova-plugin-health
(MIT) for Health Connect plumbing and manifest entries; `@kingstinct/react-native-healthkit` (MIT;
full HealthKit coverage, types generated from the SDK schema) and `react-native-health-connect`
(matinzd, MIT; full Health Connect cycle set) for type modelling and edge cases.

## Our previous plugin work (house style)

| Package | Where | Notes |
|---|---|---|
| `@caplugins/capacitor-meta-sdk` 1.1.0 | GitHub `caplugins/capacitor-meta-sdk` | Written from scratch. CocoaPods podspec, `ios/Plugin/` layout (older template) |
| `@caplugins/capacitor-clevertap` 1.0.0 | GitHub `vishnuchandrappan/capacitor-clevertap` | Fork + rewrite, Sep 2026. **Newest template, copy its conventions:** SPM `Package.swift` + podspec, `ios/Sources` / `ios/Tests`, `@capacitor/docgen` README, `verify` scripts, Ionic eslint/prettier/swiftlint configs, peer dep `@capacitor/core ^7 \|\| ^8`, Android versions overridable from the app's `variables.gradle`, CHANGELOG |

Author field used so far: `Vish <hello@iamvishnu.dev>`. This plugin's repo goes under the
**`caplugins` GitHub org** (`caplugins/capacitor-health`).
