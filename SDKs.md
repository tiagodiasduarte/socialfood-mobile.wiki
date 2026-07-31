# SDKs

All third-party libraries and plugins used in the project, grouped by how they're declared. Versions live in `gradle/libs.versions.toml` (Gradle) or `iosApp/Podfile` (CocoaPods) — not repeated here since they change independently of this page.

## Gradle libraries

| Library | Purpose | id |
|---|---|---|
| Activity Compose | Compose integration for Android `Activity` | `androidx.activity:activity-compose` |
| Coil | Async image loading | `io.coil-kt.coil3:coil-compose` <br> `io.coil-kt.coil3:coil-network-ktor3` |
| Compose Material Icons Extended | Extended Material icon set | `org.jetbrains.compose.material:material-icons-extended` |
| Compose Multiplatform | Shared UI toolkit (Android + iOS) | `org.jetbrains.compose.*` |
| Core SplashScreen | Android 12+ native splash screen API | `androidx.core:core-splashscreen` |
| Credentials <br> Credentials Play Services Auth | Android Credential Manager (Google Sign-In) | `androidx.credentials:credentials` <br> `androidx.credentials:credentials-play-services-auth` |
| DataStore Preferences | `SettingsRepository` backing store on Android | `androidx.datastore:datastore-preferences` |
| Firebase Analytics | Declared, **not currently instrumented/used** | `com.google.firebase:firebase-analytics` |
| Firebase BOM | Version alignment for all Firebase artifacts | `com.google.firebase:firebase-bom` |
| Firebase Crashlytics | Native crash reporting (both platforms) | `com.google.firebase:firebase-crashlytics` |
| Google Identity (googleid) | Google Sign-In identity token handling | `com.google.android.libraries.identity.googleid:googleid` |
| Koin (core/compose-viewmodel) | Dependency injection | `io.insert-koin:koin-core` <br> `io.insert-koin:koin-compose-viewmodel-navigation` |
| Kotlin Test / kotlinx-coroutines-test | Unit testing | `org.jetbrains.kotlin:kotlin-test` <br> `org.jetbrains.kotlinx:kotlinx-coroutines-test` |
| kotlinx.serialization JSON | JSON parsing + `@Serializable` navigation routes | `org.jetbrains.kotlinx:kotlinx-serialization-json` |
| Ktor Client | HTTP client (OkHttp engine on Android, Darwin on iOS) | `io.ktor:ktor-client-*` |
| Lifecycle Runtime/ViewModel Compose | Lifecycle-aware state collection in Composables | `org.jetbrains.androidx.lifecycle:lifecycle-runtime-compose` <br> `org.jetbrains.androidx.lifecycle:lifecycle-viewmodel-compose` |
| Navigation 3 UI / ViewModel-Navigation3 | Navigation graph + ViewModel scoping | `org.jetbrains.androidx.navigation3:navigation3-ui` <br> `org.jetbrains.androidx.lifecycle:lifecycle-viewmodel-navigation3` |
| Paging | Paginated lists (Guides, Authors) | `androidx.paging:paging-common` <br> `androidx.paging:paging-compose` <br> `androidx.paging:paging-testing` |
| Room | Local cache/persistence | `androidx.room:room-compiler` <br> `androidx.room:room-paging` <br> `androidx.room:room-runtime` |
| SQLite Bundled | Room's bundled SQLite driver | `androidx.sqlite:sqlite-bundled` |
| Turbine | Flow testing | `app.cash.turbine:turbine` |

## Gradle plugins

| Plugin | Purpose | id |
|---|---|---|
| Android Application | Android app module support | `com.android.application` |
| Android Library | Declared, **not currently applied anywhere** | `com.android.library` |
| Compose Compiler | Kotlin compiler plugin for Compose | `org.jetbrains.kotlin.plugin.compose` |
| Compose Multiplatform | JetBrains Compose Multiplatform | `org.jetbrains.compose` |
| Detekt | Kotlin static analysis (code smells) | `io.gitlab.arturbosch.detekt` |
| Firebase Crashlytics | Uploads ProGuard/R8 mapping file for symbolicated crashes | `com.google.firebase.crashlytics` |
| Google Services | Reads `google-services.json` into `BuildConfig` | `com.google.gms.google-services` |
| Kotlin Multiplatform | KMP compilation (Android + iOS targets) | `org.jetbrains.kotlin.multiplatform` |
| Kotlin Serialization | kotlinx.serialization compiler plugin | `org.jetbrains.kotlin.plugin.serialization` |
| Kover | Code coverage reporting + `koverVerify` gate | `org.jetbrains.kotlinx.kover` |
| KSP | Kotlin Symbol Processing (used by Room) | `com.google.devtools.ksp` |
| ktlint (jlleitschuh) | Kotlin formatting/style check | `org.jlleitschuh.gradle.ktlint` |
| Room | Room schema export/validation | `androidx.room` |

## iOS CocoaPods (`iosApp/Podfile`)

| Library | Purpose | id |
|---|---|---|
| Firebase Core | Required base pod for all other Firebase iOS SDKs | `FirebaseCore` |
| Firebase Crashlytics | Native crash reporting on iOS | `FirebaseCrashlytics` |
| Google Sign-In | Google Sign-In iOS SDK | `GoogleSignIn` |
