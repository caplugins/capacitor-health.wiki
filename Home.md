# @caplugins/capacitor-health wiki

This wiki is the **design record** of `@caplugins/capacitor-health`, a Capacitor 8 plugin for Apple
HealthKit and Google Health Connect: why the plugin exists, what it must do, how it's built, every
design decision (numbered; code comments cite them as `decision #N`), the platform research behind
them, and the test results for each milestone. It was written as the plugin was built, so older pages
keep the plans and version numbers of their time. **If you want to use the plugin, read the
[README](https://github.com/caplugins/capacitor-health#readme) and the repo's
[`docs/`](https://github.com/caplugins/capacitor-health/tree/main/docs) folder instead**; open work
is tracked in [issues](https://github.com/caplugins/capacitor-health/issues).

**Where things stand (2026-10-19):** the first npm release, **0.1.0**, holds milestones M1
(foundation + reproductive health) and M2 (activity, vitals, body). M3 (sleep, workouts, nutrition,
hydration, mindfulness) is on the `next` branch and targets **0.2.0**; M4 (everything else) follows.
Everything so far was verified on iOS simulators (iOS 27, 26.5) and Android emulators (API 34, 33);
the real-device passes are open. See the [Roadmap](Roadmap).

## Design

| Page | What's in it |
|---|---|
| [Background](Background) | Why the plugin exists, why existing plugins don't fit, what to borrow, house style |
| [Requirements](Requirements) | Product decisions D1–D7, goals and non-goals, platform minimums, requirements R1–R19, N1–N6, open questions |
| [Architecture](Architecture) | Type registry, data model, menstruation-period and sleep-session derivation, workouts, routes, nutrition, iOS and Android implementation notes, repo layout |
| [Type Mapping](Type-Mapping) | HealthKit ⇄ Health Connect mapping by area, with value maps (flow, ovulation tests, cervical mucus, sleep stages, workout activities and segments) |
| [Roadmap](Roadmap) | Milestones M0 → M4 and their versions |
| [Decisions](Decisions) | Append-only decision log, #1–#71 |

## Process and results

| Page | What's in it |
|---|---|
| [Development and Testing](Development-and-Testing) | Unit tests, fixtures, simulator and emulator recipes, testing inside a real app, the per-type acceptance checklist |
| [Store Compliance Research](Store-Compliance-Research) | App Store and Google Play requirements for apps using the plugin, and what the plugin guarantees |
| [Spike M0](Spike-M0) | M0 spike findings: iOS (S1–S10), what Apple Health writes for a period, Android (A1–A11) |
| [Acceptance M1](Acceptance-M1) | Per-type results for the 44 M1 types on iOS and Android |
| [Acceptance M2](Acceptance-M2) | Per-type results for the 98 M2 types on iOS 27, iOS 26.5, Android 14 and Android 13 |
| [Task Log](Task-Log) | The completed tasks T01–T50, one line each |

## Reference (raw facts, with sources)

| Page | What's in it |
|---|---|
| [Reference: HealthKit and Capacitor Facts](Reference-HealthKit-and-Capacitor-Facts) | HealthKit reproductive details, authorization privacy (incl. iOS 27 limited history), anchors and background delivery, entitlements and review rules, special APIs, Capacitor 8 plugin scaffolding |
| [Reference: Health Connect Policy](Reference-Health-Connect-Policy) | `connect-client` versions, history and background permissions, the changes API, availability, manifest, Play policy, rate limits |
| [Reference: Prior Art](Reference-Prior-Art) | Existing Capacitor / Cordova health plugins as of Oct 15, 2026, React Native and Flutter references, borrow notes |

Generated catalogs stay in the code repo, next to the scripts that produce and read them:
[healthkit-types.md](https://github.com/caplugins/capacitor-health/blob/main/registry/catalogs/healthkit-types.md)
(all HealthKit identifiers, iOS 27 SDK),
[health-connect.md](https://github.com/caplugins/capacitor-health/blob/main/registry/catalogs/health-connect.md)
(all Health Connect records and permissions) and
[workout-activity-types.md](https://github.com/caplugins/capacitor-health/blob/next/registry/catalogs/workout-activity-types.md)
(`HKWorkoutActivityType` and `EXERCISE_TYPE_*`, on the `next` branch).

Facts in the reference pages were gathered on Oct 15, 2026. Version numbers move: re-check before
relying on them.
