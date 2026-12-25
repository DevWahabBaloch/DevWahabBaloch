<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero.svg">
  <img src="assets/hero.svg" width="960" alt="Abdul Wahab — Mobile Software Engineer. Flutter, Native Android and cross-platform systems.">
</picture>

# Abdul Wahab

**Senior Flutter Developer · Mobile Software Engineer**

Lahore, Pakistan · [Portfolio](https://devwahabbaloch.web.app/) · [LinkedIn](https://www.linkedin.com/in/iamwahabbaloch/) · [Email](mailto:abdulwahabshafi001@gmail.com)

I build and maintain Android and iOS applications, from consumer products used at scale to native camera integrations and developer tools. Over 5 years of professional mobile development, including 4+ years in Flutter and a year of native Android development in Java, have shaped how I approach architecture, reliability and performance.

**Currently at TechTix** · Two published Dart packages · Production mobile apps across aviation, finance and wellness

## Engineering projects

### [HemoTrace](https://github.com/DevWahabBaloch/hemotrace) — GPU simulation for wearable optics

A Flutter research prototype for exploring smart-ring LED and photodiode placement before building hardware. The simulation separates photon tracing from parameter re-evaluation, allowing interactive investigation of sensor layouts.

- **Engineering:** Monte Carlo photon transport, a Metal compute engine, Dart FFI and reproducible benchmarks.
- **Measured performance:** 4.1–7.7 million photons/second on an Apple M4 Pro at a 100 mm path cutoff, with the Metal engine 21–26× faster than the 12-isolate Dart implementation in the published benchmark.
- **Validation:** Reference-model comparisons and CPU/GPU tests. A design exploration tool.

[Source and benchmark methodology](https://github.com/DevWahabBaloch/hemotrace)

<p align="center">
  <img src="https://raw.githubusercontent.com/DevWahabBaloch/hemotrace/main/docs/media/green.png" width="220" alt="HemoTrace simulation rendering photon paths through a finger cross-section">
</p>

### [Reframe Visual Inspection](https://github.com/DevWahabBaloch/reframe-visual-inspection) — native imaging and offline evidence

An early-stage Flutter toolkit for repeatable photo inspections. It guides users toward a baseline camera view, aligns new images, highlights changes and creates signed evidence records.

- **Engineering:** Federated Flutter camera plugin, Kotlin CameraX/Camera2, Swift AVFoundation and a shared C++17/OpenCV vision engine connected through Pigeon and native bridges.
- **Reliability:** Local SQLite storage, SHA-256 hashing, Ed25519 signatures, human review and PDF export. Includes native and Flutter tests and CI.
- **Status:** Device-tested camera capture; real-world inspection calibration and broader device validation are ongoing.

[Source and architecture](https://github.com/DevWahabBaloch/reframe-visual-inspection)

<p align="center">
  <img src="https://raw.githubusercontent.com/DevWahabBaloch/reframe-visual-inspection/main/docs/media/camera.png" width="220" alt="Reframe's guided camera with brackets locked around a drawn test van on the iOS simulator">
</p>

### [Prize Bond Checker](https://github.com/DevWahabBaloch/prize-bond-checker) — offline-first mobile workflows

Automates the verification of Pakistani prize bonds across eight denominations. It combines live ML Kit OCR with throttled camera frames, local Hive storage, automatic draw checks, notifications, bulk imports and PDF reports. Developed as my BS Software Engineering final-year project, graded A+.

[Source and architecture](https://github.com/DevWahabBaloch/prize-bond-checker)

## Published Dart tooling

I develop command-line tools that help Flutter teams catch regressions earlier in their development workflow. Both packages scored 160/160 Pub points (December 2026).

| Package | Engineering focus |
| :--- | :--- |
| **[flutter_asset_check](https://pub.dev/packages/flutter_asset_check)** | Static analysis of Dart asset references and Flutter bundle declarations. Reports missing assets at the call site, suggests corrections and provides JSON output and CI exit codes. [Source](https://github.com/DevWahabBaloch/flutter_asset_check) |
| **[flutter_dep_matrix](https://pub.dev/packages/flutter_dep_matrix)** | Compares Pub dependency resolution across Git refs and installed Flutter SDKs. Supports fresh and locked resolution, regression detection, and Markdown/JSON reports. [Source](https://github.com/DevWahabBaloch/flutter_dep_matrix) |

## Production mobile experience

| Product | What I worked on |
| :--- | :--- |
| **FLIGHTS** · [Google Play](https://play.google.com/store/apps/details?id=com.interdigital.flights) · [App Store](https://apps.apple.com/id/app/flights-flight-schedules/id6749759108) | Live flight tracking, airport arrivals and departures, weather and REST integration with GetX/MVC. |
| **[CHECUR](https://play.google.com/store/apps/details?id=com.app.convert.money.currencyconverter)** | Currency conversion, localization, cached rates and BLoC/Cubit with Clean Architecture. Also on [iOS](https://apps.apple.com/app/id6744959534). |
| **Weight Loser: Fitness Tracker** · [Google Play](https://play.google.com/store/apps/details?id=com.weightloser.app) · [App Store](https://apps.apple.com/us/app/weight-loser-fitness-tracker/id6479640660) | Nutrition and fitness tracking, meal scanning, exercise plans and mindfulness tools. |
| **Radio Luisteren** · [Google Play](https://play.google.com/store/apps/details?id=com.radio.luisteren) · [App Store](https://apps.apple.com/nl/app/radio-luisteren/id6737446191) | Dutch radio streaming, background playback, favourites, sleep timers, alarms, playlists and synchronized playback state. |
| **Blink** | Wellness and mood management with Flutter, BLoC/Cubit and Firebase. |

Product source is maintained in employer or client repositories. Further details and released work are available in my [portfolio](https://devwahabbaloch.web.app/).

## Engineering practice

- **Mobile architecture:** Flutter/Dart, native Android Java, Clean Architecture, MVC/MVVM, BLoC/Cubit, GetX, dependency injection and repository patterns.
- **Platform integration:** Kotlin, Swift, Pigeon, Dart FFI, Metal, OpenCV, camera processing and ML Kit.
- **Data and services:** REST, Dio, Firebase Auth/Firestore/FCM, Hive, SQLite, offline workflows and third-party SDKs.
- **Delivery and quality:** GitHub Actions, unit and integration tests, profiling, code reviews, Android/iOS release workflows and localization.

Further code samples: [Clean Architecture with BLoC](https://github.com/DevWahabBaloch/matchify) · [Firebase notifications](https://github.com/DevWahabBaloch/firebase_push_notifications) · [FastAPI integration service](https://github.com/DevWahabBaloch/automated-posting) · [Gemini chat assistant](https://github.com/DevWahabBaloch/aibuddy)

## Professional experience

| Role | Company | Period |
| :--- | :--- | :--- |
| Senior Flutter Developer | TechTix | Dec 2024 – Present |
| Flutter Developer | TechNerds Inc. | Nov 2023 – Dec 2024 |
| Flutter Developer | CAS | Nov 2022 – Nov 2023 |
| Android Developer (Java) | CAS | Nov 2021 – Nov 2022 |

**BS Software Engineering**, Virtual University of Pakistan · 2022–2026

Open to full-time mobile engineering opportunities. [View portfolio](https://devwahabbaloch.web.app/) · [Get in touch](mailto:abdulwahabshafi001@gmail.com)
