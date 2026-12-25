# LearnoSphere (StudyPal) — `mscp-game`

[![CI](https://github.com/itsoumya-d/mscp-game/actions/workflows/ci.yml/badge.svg)](https://github.com/itsoumya-d/mscp-game/actions/workflows/ci.yml)

A gamified Flutter STEM learning app featuring bite-sized lessons, adaptive difficulty, spaced-repetition review, offline caching, and Flame-powered interactive gameplay. Built with Dart (`^3.6.0`), Riverpod, SQLite (`sqflite` / `sqflite_common_ffi`), Firebase, Sentry, and Flutter animations.

<p align="left">
  <img src="assets/icons/studypal_icon.jpg" alt="StudyPal app icon" width="96" />
</p>

## What Is Inside

| Area | Path | Highlights |
|---|---|---|
| Entry & startup | `lib/main.dart` | Initializes Firebase, performance optimization, error tracking, offline mode, accessibility, TTS, and sound manager before mounting the app |
| Feature modules | `lib/features/` | 33 feature folders covering onboarding, auth, learning paths, spaced repetition, flashcards, daily content, adaptive difficulty, progressive unlock, achievements, streaks, social hubs/leaderboards, analytics dashboards, parent/teacher portal, store, and settings |
| Core services | `lib/core/services/` | Save/recovery (`game_save_service`), content/level preloaders, smart caching, offline mode, Firebase sync, accessibility, analytics, notifications, question validation, and performance monitoring |
| Assets | `assets/` | SVG subject icons (`math`, `physics`, `chemistry`, `biology`, `science`, `language`, `history`), achievement badges, illustrations, and animations |
| CI workflow | `.github/workflows/ci.yml` | Runs `flutter pub get`, `flutter analyze --no-fatal-warnings --no-fatal-infos`, and `flutter test --no-pub --reporter expanded` on every push and PR to `main` |

## Quick Start

Prerequisites: Flutter SDK (`stable`, Dart `^3.6.0`).

```bash
flutter pub get
flutter analyze --no-fatal-warnings --no-fatal-infos
flutter test --no-pub --reporter expanded
```

To run the app on a connected device or simulator (requires your Firebase configuration matching `lib/firebase_options.dart` and `firebase.json`):

```bash
flutter run
```

## Real Test Output

Measured locally with `flutter test --no-pub --reporter compact` on Flutter `3.41.3` / Dart `3.11.1`:

```text
00:37 +326: .../test/services/performance_monitoring_service_test.dart: PerformanceStatistics Tests should serialize correctly
00:37 +327: .../test/services/performance_monitoring_service_test.dart: PerformanceStatistics Tests should handle empty statistics
00:38 +328: All tests passed!
```

## How It Is Tested

Run individual suites directly with `flutter test`:

- **Core game & content:** `test/level_system_test.dart`, `test/math_prompt_templates_test.dart`, `test/content_quality_validator_test.dart`, `test/cache_clearing_test.dart`, `test/widget_test.dart`
- **Services:** `test/services/accessibility_service_test.dart`, `test/services/analytics_service_test.dart`, `test/services/game_save_service_test.dart`, `test/services/game_save_recovery_test.dart`, `test/services/level_progression_service_test.dart`, `test/services/notification_service_test.dart`, `test/services/performance_monitoring_service_test.dart`, `test/services/progressive_difficulty_enhanced_service_test.dart`, `test/services/question_types_test.dart`, `test/services/question_validation_service_test.dart`
- **Feature widgets & fixtures:** `test/features/progressive_unlock/widgets/`, `test/fixtures/legacy_seven_question_game.json`

```bash
# Example: run a single service test file
flutter test test/services/game_save_recovery_test.dart
```

## Notes & Current Limits

- `flutter_tts` and `rive` are currently commented out in `pubspec.yaml` due to upstream native build constraints (CMake / ClangCL).
- Three archived test files (`*.dart.bak`) under `test/services/` are excluded from `flutter test`.
- Firebase services (`firebase_core`, `firebase_auth`, `cloud_firestore`, `firebase_storage`, `firebase_analytics`, `firebase_crashlytics`) are initialized at app startup in `lib/main.dart`; unit and widget tests run offline without live credentials.
