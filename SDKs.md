# SDKs

All third-party libraries and plugins used in the project, grouped by how they're declared. Versions live in `gradle/libs.versions.toml` (Gradle) or `iosApp/Podfile` (CocoaPods) — not repeated here since they change independently of this page.

## Gradle libraries

| Library | Purpose | id |
|---|---|---|
| Activity Compose | Bridges Compose UI into an Android `Activity` (`setContent {}`), and provides the `ComponentActivity` base `MainActivity` extends | `androidx.activity:activity-compose` |
| Core SplashScreen | Backport of the Android 12+ `SplashScreen` API; `MainActivity` uses `installSplashScreen()` + `setKeepOnScreenCondition` to hold the native splash until startup work finishes | `androidx.core:core-splashscreen` |
| Credentials / Credentials Play Services Auth | Android Credential Manager — the modern replacement for the old Google Sign-In SDK; used to request a Google ID token during sign-in without a separate consent-screen library | `androidx.credentials:credentials` / `androidx.credentials:credentials-play-services-auth` |
| DataStore Preferences | Backs the Android `actual` of `SettingsRepository` — stores the session JWT and other key/value app settings, replacing `SharedPreferences` | `androidx.datastore:datastore-preferences` |
| Lifecycle Runtime/ViewModel Compose | Lets Composables collect `StateFlow`/`Flow` state lifecycle-safely (`collectAsStateWithLifecycle`) and scopes `ViewModel`s to a Composable's lifecycle | `org.jetbrains.androidx.lifecycle:lifecycle-runtime-compose` / `lifecycle-viewmodel-compose` |
| Paging | Powers the paginated Guides and Authors lists — `Pager`/`PagingData`/`LazyPagingItems`, with a `RemoteMediator` that merges network pages into the local Room cache | `androidx.paging:paging-common` / `paging-compose` / `paging-testing` |
| Room | Local cache/persistence layer — backs the offline-first paged lists (Guides/Authors) and other cached entities via `Dao` interfaces | `androidx.room:room-compiler` / `room-paging` / `room-runtime` |
| SQLite Bundled | Room's bundled, version-pinned SQLite driver, used instead of the platform's system SQLite so behavior is identical across Android and iOS (KMP) | `androidx.sqlite:sqlite-bundled` |
| Coil | Async image loading/caching for Composables (`AsyncImage`), with its network layer routed through the shared Ktor `HttpClient` instead of a separate HTTP stack | `io.coil-kt.coil3:coil-compose` / `coil-network-ktor3` |
| Compose Multiplatform | The actual shared UI toolkit — every screen, component, and theme in `commonMain` is built on this, compiled natively for both Android and iOS | `org.jetbrains.compose.*` |
| Compose Material Icons Extended | Extended Material icon set (`Icons.Outlined.*`, `Icons.AutoMirrored.*`, etc.) beyond the small default icon set bundled with Material3 | `org.jetbrains.compose.material:material-icons-extended` |
| Firebase BOM | Version-aligns every Firebase artifact (Analytics, Crashlytics) so they all resolve to mutually-compatible versions without pinning each one manually | `com.google.firebase:firebase-bom` |
| Firebase Analytics | Declared as a dependency (self-initializes via `google-services.json`) but **not currently instrumented anywhere in app code** — no events are logged | `com.google.firebase:firebase-analytics` |
| Firebase Crashlytics | Native crash reporting on both platforms; collection is explicitly disabled in debug builds (`setCrashlyticsCollectionEnabled(!BuildConfig.DEBUG)` / `#if DEBUG` on iOS) so dev/test crashes never reach the real dashboard | `com.google.firebase:firebase-crashlytics` |
| Google Identity (googleid) | Parses/validates the Google ID token returned by Credential Manager during Google Sign-In, before it's sent to the backend for verification | `com.google.android.libraries.identity.googleid:googleid` |
| Navigation 3 UI / ViewModel-Navigation3 | JetBrains' newer Navigation library (`NavDisplay`, back stack) plus the adapter that scopes a `ViewModel` to a navigation entry instead of the whole Activity | `org.jetbrains.androidx.navigation3:navigation3-ui` / `org.jetbrains.androidx.lifecycle:lifecycle-viewmodel-navigation3` |
| Koin (core/compose-viewmodel) | Dependency injection container for the whole app — wires repositories, use cases, and ViewModels together (see `di/Koin.kt`); `compose-viewmodel` adds `koinViewModel()` for Composable-scoped injection | `io.insert-koin:koin-core` / `koin-compose-viewmodel-navigation` |
| kotlinx.serialization JSON | JSON (de)serialization for all Ktor network models, and also serializes the `@Serializable` `Route` sealed interface for Navigation 3's type-safe navigation arguments | `org.jetbrains.kotlinx:kotlinx-serialization-json` |
| Ktor Client | The shared HTTP client for talking to `api.socialfood.pt` — OkHttp engine on Android, Darwin (NSURLSession) on iOS, plus a separate unsigned `S3HttpClient` for photo uploads | `io.ktor:ktor-client-*` |
| Turbine | Testing library for asserting on `Flow`/`StateFlow` emissions in order (`.test { awaitItem() }`) — used throughout ViewModel tests instead of manual `.value` snapshots | `app.cash.turbine:turbine` |
| Kotlin Test / kotlinx-coroutines-test | Base `kotlin.test` assertions (`assertEquals`, `assertIs`) plus `runTest`/`TestDispatcher` for driving suspend functions deterministically in tests | `org.jetbrains.kotlin:kotlin-test` / `org.jetbrains.kotlinx:kotlinx-coroutines-test` |

## Gradle plugins

| Plugin | Purpose | id |
|---|---|---|
| Android Application | Applies the Android app-module build logic (manifest merging, resource processing, APK/AAB assembly) to `composeApp` | `com.android.application` |
| Android Library | Declared in the version catalog (`apply false` at root) but **not currently applied anywhere** — a leftover/unused catalog entry | `com.android.library` |
| Kotlin Multiplatform | Core KMP plugin — declares the `androidTarget`/`iosArm64`/`iosSimulatorArm64` targets and the `commonMain`/`androidMain`/`iosMain` source set structure | `org.jetbrains.kotlin.multiplatform` |
| Compose Compiler | The Kotlin compiler plugin that makes `@Composable` functions actually work (state tracking, recomposition) — separate from the Compose Multiplatform UI libraries themselves | `org.jetbrains.kotlin.plugin.compose` |
| Compose Multiplatform | JetBrains' Gradle plugin that wires up Compose resources (`Res.string.*`, `Res.drawable.*`) and cross-platform Compose compilation | `org.jetbrains.compose` |
| Kotlin Serialization | Compiler plugin that generates the actual (de)serialization code for every `@Serializable` class (network models, `Route`) | `org.jetbrains.kotlin.plugin.serialization` |
| KSP | Kotlin Symbol Processing — the annotation-processing engine Room's compiler uses to generate `Dao`/`Database` implementations at compile time | `com.google.devtools.ksp` |
| Room | Validates Room's schema and exports versioned schema JSON files (`composeApp/schemas/`) used to verify migrations don't silently break | `androidx.room` |
| Google Services | Reads `composeApp/google-services.json` at build time and generates the `BuildConfig`/resource values Firebase needs to initialize | `com.google.gms.google-services` |
| Firebase Crashlytics | Auto-registers `uploadCrashlyticsMappingFileRelease`, which uploads the R8/ProGuard deobfuscation mapping file so release crashes show real stack traces instead of obfuscated symbol names | `com.google.firebase.crashlytics` |
| Kover | Generates line-coverage reports (`koverHtmlReport`) and enforces a minimum coverage gate (`koverVerify`, currently 19% on `commonMain`/`commonTest`) in CI | `org.jetbrains.kotlinx.kover` |
| ktlint (jlleitschuh) | Enforces Kotlin formatting/style (`ktlint_official` code style) via `ktlintCheck`; a baseline file grandfathers pre-existing violations so only new code is held to the rule | `org.jlleitschuh.gradle.ktlint` |
| Detekt | Static analysis for Kotlin code smells/complexity (long methods, magic numbers, etc.) — separate concern from ktlint's pure formatting checks | `io.gitlab.arturbosch.detekt` |

## iOS CocoaPods (`iosApp/Podfile`)

| Library | Purpose | id |
|---|---|---|
| Firebase Core | Required base pod every other Firebase iOS SDK depends on; `FirebaseApp.configure()` in `iOSApp.swift` initializes it at app launch | `FirebaseCore` |
| Firebase Crashlytics | Native iOS crash reporting; requires a Run Script build phase (`${PODS_ROOT}/FirebaseCrashlytics/run`, Release-only) to upload dSYMs so crashes are symbolicated | `FirebaseCrashlytics` |
| Google Sign-In | Native iOS Google Sign-In SDK; wired into the shared Kotlin code via a bridge/delegate pattern (`GoogleSignInBridge`/`GoogleSignInDelegate`) since Kotlin can't call it directly | `GoogleSignIn` |

## See also

- [Home](Home) — project overview
- [Architecture](Architecture) — how these are wired via Koin/DI
- [CI/CD](CI-CD) — where `google-services.json`/`GoogleService-Info.plist` get materialized for these SDKs
