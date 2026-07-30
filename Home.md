# SocialFood Mobile Wiki

Welcome! SocialFood is a Kotlin Multiplatform (KMP) app targeting **Android** and **iOS**, using Compose Multiplatform for a shared UI. The backend API is at `api.socialfood.pt`.

## Wiki pages

- [Architecture](Architecture) — Clean Architecture layers, data flow, Result type, DI, navigation
- [CI/CD](CI-CD) — workflows, composite actions, release pipelines, known issues
- [SDKs](SDKs) — table of all Gradle libraries/plugins and CocoaPods used
- [Testing Conventions](Testing-Conventions) — Given-When-Then, fakes, Turbine, coroutine test helpers
- [Git Conventions](Git-Conventions) — branch naming, commit/PR title format, PR description template

## Project overview

Clean Architecture with three layers inside `composeApp/src/commonMain/`:

```
data/          – API clients (Ktor), repository implementations, network models
domain/        – Repository interfaces, use cases, domain models, ErrorEntity
presentation/  – Screens, ViewModels, UI state classes, navigation
mapper/        – Network model → domain model converters
di/            – Koin DI module definitions
```

**Data flow:** `Screen` → `ViewModel` → `UseCase` → `RepositoryImpl` → `Api` (Ktor) → backend

**Result type:** all use cases and repositories return `core.Result<T>` (`Success`/`Error`). Never throw across layer boundaries — catch in `RepositoryImpl` and convert with `Exception.toErrorEntity()`.

**Naming convention:** each use case/repository has an interface (`GetGuidesUseCase`) and an `Impl` class (`GetGuidesUseCaseImpl`).

Platform-specific code (`androidMain`/`iosMain`) uses `expect`/`actual` for things like `GoogleSignInLauncher`, `ImagePickerLauncher`, `AppVersion`, and `platformModule` (Koin's `SettingsRepository` binding — Jetpack DataStore on Android, `NSUserDefaults` on iOS).

## Build commands

```bash
# Build Android debug APK
./gradlew :composeApp:assembleDebug

# Run all tests
./gradlew build

# Run tests only (no build)
./gradlew :composeApp:allTests

# Run a specific test class
./gradlew :composeApp:testDebugUnitTest --tests "pt.socialfood.presentation.sign_in.SignInViewModelTest"
```

For iOS: open `iosApp/` in Xcode and run from there (or `cd iosApp && pod install` first if pods have changed).

## Key libraries

| Library                | Purpose                                        |
|------------------------|-------------------------------------------------|
| Ktor 3.4                | HTTP client (OkHttp on Android, Darwin on iOS)  |
| Koin 4.2                | Dependency injection                            |
| Coil 3.4                | Async image loading                             |
| kotlinx.serialization   | JSON + route serialization                      |
| Firebase (BOM 34)       | Analytics (declared, unused) + Crashlytics       |
| Kover                   | Code coverage (line-coverage gate on `commonMain`/`commonTest`) |
| ktlint / Detekt         | Kotlin style + static analysis                  |
| Room                    | Local cache/persistence                         |

## CI/CD

- **`ci.yml`** — runs on PRs to `develop`/`main`: `android-build`, `android-test` (unit tests + Kover coverage report/gate), `ios-build`, `ios-test`, `static-analysis` (ktlint + Detekt + Android Lint), gated by a `finish` job.
- **`firebase.yml`** — builds a signed release AAB and distributes it via Firebase App Distribution (internal testers).
- **`testflight.yml`** — builds and uploads a signed iOS build to TestFlight via Fastlane.
- **`firebase-trigger.yml` / `testflight-trigger.yml`** — thin workflows living on `main` whose only job is to own the nightly `schedule:` cron and dispatch `firebase.yml`/`testflight.yml` against `develop`. This split exists because GitHub Actions only ever honors `schedule:` from the default branch's copy of a workflow file, regardless of which ref a job's checkout step uses — so these live separately from the actual build logic, which stays on `develop`.

Branch model: work happens on branches cut from `develop`; `main` only receives merges from `develop` for releases (see [Git Conventions](Git-Conventions)).

## Firebase

- **Analytics**: dependency is declared (`firebase-bom` + `firebase-analytics`) but intentionally unused/uninstrumented for now.
- **Crashlytics**: wired natively on both platforms (Android: Crashlytics Gradle plugin + `google-services.json`; iOS: `FirebaseCore`/`FirebaseCrashlytics` pods, `FirebaseApp.configure()` in `iOSApp.swift`, dSYM upload Run Script build phase gated to Release builds). Collection is disabled in debug builds on both platforms (`setCrashlyticsCollectionEnabled(!BuildConfig.DEBUG)` / `#if DEBUG` in Swift) so local dev/test crashes never reach the real dashboard.
- CI materializes `composeApp/google-services.json` and `iosApp/iosApp/GoogleService-Info.plist` from base64-encoded repo secrets (`GOOGLE_SERVICES_JSON_BASE64`, `GOOGLE_SERVICE_INFO_PLIST_BASE64`) via composite actions — see `.github/actions/setup-google-services` and `.github/actions/setup-google-service-info-plist`.

## Session & Auth

`SessionManager` stores the JWT via `SettingsRepository`. On 401 responses, `KtorHttpClient` calls `sessionManager.clear()`, which emits an `unauthorizedEvent` that `App.kt` observes to redirect to the login screen.
