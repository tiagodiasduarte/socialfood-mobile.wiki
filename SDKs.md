# SDKs

All third-party libraries and plugins used in the project, grouped by how they're declared. Versions live in `gradle/libs.versions.toml` (Gradle) or `iosApp/Podfile` (CocoaPods) — not repeated here since they change independently of this page.

## Gradle libraries

| Library | Purpose | id |
|---|---|---|
| Activity Compose | Compose integration for Android `Activity` | `androidx.activity:activity-compose` |
| Core SplashScreen | Android 12+ native splash screen API | `androidx.core:core-splashscreen` |
| Credentials / Credentials Play Services Auth | Android Credential Manager (Google Sign-In) | `androidx.credentials:credentials` / `androidx.credentials:credentials-play-services-auth` |
| DataStore Preferences | `SettingsRepository` backing store on Android | `androidx.datastore:datastore-preferences` |
| Lifecycle Runtime/ViewModel Compose | Lifecycle-aware state collection in Composables | `org.jetbrains.androidx.lifecycle:lifecycle-runtime-compose` / `lifecycle-viewmodel-compose` |
| Paging (common/compose/testing) | Paginated lists (Guides, Authors) | `androidx.paging:paging-common` / `paging-compose` / `paging-testing` |
| Room (compiler/paging/runtime) | Local cache/persistence | `androidx.room:room-compiler` / `room-paging` / `room-runtime` |
| SQLite Bundled | Room's bundled SQLite driver | `androidx.sqlite:sqlite-bundled` |
| Coil (compose/network-ktor3) | Async image loading | `io.coil-kt.coil3:coil-compose` / `coil-network-ktor3` |
| Compose Multiplatform (foundation/material3/runtime/ui/...) | Shared UI toolkit (Android + iOS) | `org.jetbrains.compose.*` |
| Compose Material Icons Extended | Extended Material icon set | `org.jetbrains.compose.material:material-icons-extended` |
| Firebase BOM | Version alignment for all Firebase artifacts | `com.google.firebase:firebase-bom` |
| Firebase Analytics | Declared, **not currently instrumented/used** | `com.google.firebase:firebase-analytics` |
| Firebase Crashlytics | Native crash reporting (both platforms) | `com.google.firebase:firebase-crashlytics` |
| Google Identity (googleid) | Google Sign-In identity token handling | `com.google.android.libraries.identity.googleid:googleid` |
| Navigation 3 UI / ViewModel-Navigation3 | Navigation graph + ViewModel scoping | `org.jetbrains.androidx.navigation3:navigation3-ui` / `org.jetbrains.androidx.lifecycle:lifecycle-viewmodel-navigation3` |
| Koin (core/compose-viewmodel) | Dependency injection | `io.insert-koin:koin-core` / `koin-compose-viewmodel-navigation` |
| kotlinx.serialization JSON | JSON parsing + `@Serializable` navigation routes | `org.jetbrains.kotlinx:kotlinx-serialization-json` |
| Ktor Client (core/content-negotiation/darwin/logging/mock/okhttp/serialization-kotlinx-json) | HTTP client (OkHttp engine on Android, Darwin on iOS) | `io.ktor:ktor-client-*` |
| Turbine | Flow testing | `app.cash.turbine:turbine` |
| Kotlin Test / kotlinx-coroutines-test | Unit testing | `org.jetbrains.kotlin:kotlin-test` / `org.jetbrains.kotlinx:kotlinx-coroutines-test` |

## Gradle plugins

| Plugin | Purpose | id |
|---|---|---|
| Android Application | Android app module support | `com.android.application` |
| Android Library | Declared, **not currently applied anywhere** | `com.android.library` |
| Kotlin Multiplatform | KMP compilation (Android + iOS targets) | `org.jetbrains.kotlin.multiplatform` |
| Compose Compiler | Kotlin compiler plugin for Compose | `org.jetbrains.kotlin.plugin.compose` |
| Compose Multiplatform | JetBrains Compose Multiplatform | `org.jetbrains.compose` |
| Kotlin Serialization | kotlinx.serialization compiler plugin | `org.jetbrains.kotlin.plugin.serialization` |
| KSP | Kotlin Symbol Processing (used by Room) | `com.google.devtools.ksp` |
| Room | Room schema export/validation | `androidx.room` |
| Google Services | Reads `google-services.json` into `BuildConfig` | `com.google.gms.google-services` |
| Firebase Crashlytics | Uploads ProGuard/R8 mapping file for symbolicated crashes | `com.google.firebase.crashlytics` |
| Kover | Code coverage reporting + `koverVerify` gate | `org.jetbrains.kotlinx.kover` |
| ktlint (jlleitschuh) | Kotlin formatting/style check | `org.jlleitschuh.gradle.ktlint` |
| Detekt | Kotlin static analysis (code smells) | `io.gitlab.arturbosch.detekt` |

## iOS CocoaPods (`iosApp/Podfile`)

| Library | Purpose | id |
|---|---|---|
| Firebase Core | Required base pod for all other Firebase iOS SDKs | `FirebaseCore` |
| Firebase Crashlytics | Native crash reporting on iOS | `FirebaseCrashlytics` |
| Google Sign-In | Google Sign-In iOS SDK | `GoogleSignIn` |

## See also

- [Home](Home) — project overview
- [Architecture](Architecture) — how these are wired via Koin/DI
- [CI/CD](CI-CD) — where `google-services.json`/`GoogleService-Info.plist` get materialized for these SDKs
