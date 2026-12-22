---
name: android-compose
description: Build, review, and speed up Android apps written in Kotlin and Jetpack Compose. Covers ViewModel and state architecture, Hilt, Room migrations, coroutine safety, recomposition and image performance, accessibility, and WorkManager. Use when adding an Android screen or feature, reviewing Kotlin code, or fixing jank, memory, or background-job problems. Not for React Native or web.
compatibility: Android project with Kotlin, Jetpack Compose, the Gradle wrapper, and a JDK.
metadata:
  author: JoshiMinh
  version: "1.0.0"
  updated: "2026-12-22"
  category: mobile
  mode: "build and review"
  stack: "Kotlin, Jetpack Compose, Hilt, Room, WorkManager"
  tags: "Android, Architecture, Performance"
  homepage: "https://joshiminh.github.io/agent-skills/#android-compose"
---

# Android and Jetpack Compose

## When to use
Writing or reviewing Kotlin and Compose code. Follow the project's existing architecture and `AGENTS.md`; do not introduce Hilt, Room, or layers a project does not use.

## Rules

### Architecture
- Data flows one way: screens observe a `StateFlow<UiState>` from a ViewModel and send events back.
- ViewModels talk to repositories, not to DAOs or network services.
- Model screen state with a sealed interface or a data class.
- Use constructor injection; group external objects into Hilt modules. No service locators.

### Data and errors
- Room queries are `suspend` functions or `Flow`. Wrap multi-table writes in `@Transaction`.
- Every schema change ships a migration. Never fall back to destructive migration for user data.
- Turn network and parsing failures into domain errors the UI can show.

### Coroutines
- Never `runBlocking` on the main thread.
- `Dispatchers.IO` for disk and network, `Dispatchers.Default` for CPU work.
- Rethrow `CancellationException`. `runCatching` and `catch (e: Exception)` swallow it.
- Collect flows in UI with `collectAsStateWithLifecycle()`.

### Compose
- `remember` expensive results with precise keys; use `derivedStateOf` for values derived from fast-changing state such as scroll position.
- Keep UI state classes immutable.
- Give lazy list and grid items stable keys.
- Use `MaterialTheme.colorScheme` and `typography`, not raw `Color(...)` literals.
- Icon-only controls have a localized `contentDescription`; decorative images pass `null`.

### Images
- Decode at the displayed size, not the source size.
- Keep the image loader's memory and disk caches on, and show a placeholder for large images.

### Background work
- Set WorkManager constraints (network type, battery, charging) from what the job needs.
- Schedule repeating jobs with unique periodic work, so they are not queued twice. The minimum interval is 15 minutes.

## Checks
Use the project's Gradle wrapper (`.\gradlew.bat` on Windows):

```bash
./gradlew lint testDebugUnitTest assembleDebug
```

For jank or memory, measure on a release build before and after; debug builds mislead.

## Report
List findings with file paths and line numbers, what changed, and which Gradle tasks passed, failed, or were NOT CHECKED.
