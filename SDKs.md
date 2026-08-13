All third-party libraries and plugins used in the project, grouped by how they're declared. Versions live in `gradle/libs.versions.toml` (Gradle) or `iosApp/Podfile` (CocoaPods) — not repeated here since they change independently of this page.

## Gradle (libraries + plugins)

| Library | Purpose | id |
|---|---|---|
| Activity Compose | Android `Activity` integration for Compose | `androidx.activity:activity-compose` |
| Coil | Async image loading | `io.coil-kt.coil3:*` |
| Compose | Shared UI toolkit (Android + iOS) | `org.jetbrains.compose.*` |
| Core SplashScreen | Android 12+ native splash screen API | `androidx.core:core-splashscreen` |
| Credentials <br> Play Services Auth | Android Credential Manager (Google Sign-In) | `androidx.credentials:credentials` <br> `androidx.credentials:credentials-play-services-auth` |
| DataStore Preferences | `SettingsRepository` backing store on Android | `androidx.datastore:datastore-preferences` |
| Detekt | Kotlin static analysis (code smells) | `io.gitlab.arturbosch.detekt` |
| Firebase Analytics | Usage analytics (Android only) | `com.google.firebase:firebase-analytics` |
| Firebase Crashlytics | Native crash reporting (both platforms) | `com.google.firebase:firebase-crashlytics` <br> `com.google.firebase.crashlytics` |
| Google Identity (googleid) | Google Sign-In identity token handling | `com.google.android.libraries.identity.googleid:googleid` |
| Google Services | Reads `google-services.json` into `BuildConfig` | `com.google.gms.google-services` |
| Koin | Dependency injection | `io.insert-koin:*` |
| Kotlin Serialization | JSON parsing + `@Serializable` navigation routes | `org.jetbrains.kotlin.plugin.serialization` <br> `org.jetbrains.kotlinx:kotlinx-serialization-json` |
| Kotlin Test / kotlinx-coroutines-test | Unit testing | `org.jetbrains.kotlin:kotlin-test` <br> `org.jetbrains.kotlinx:kotlinx-coroutines-test` |
| Kover | Code coverage reporting + `koverVerify` gate | `org.jetbrains.kotlinx.kover` |
| KSP | Kotlin Symbol Processing (used by Room) | `com.google.devtools.ksp` |
| ktlint | Kotlin formatting/style check | `org.jlleitschuh.gradle.ktlint` |
| Ktor Client | HTTP client (OkHttp engine on Android, Darwin on iOS) | `io.ktor:ktor-client-*` |
| Lifecycle (Compose) | `collectAsStateWithLifecycle`, ViewModel Compose integration | `org.jetbrains.androidx.lifecycle:lifecycle-runtime-compose` <br> `org.jetbrains.androidx.lifecycle:lifecycle-viewmodel-compose` |
| Navigation 3 | Navigation graph + ViewModel scoping | `org.jetbrains.androidx.navigation3:navigation3-ui` <br> `org.jetbrains.androidx.lifecycle:lifecycle-viewmodel-navigation3` |
| Paging | Paginated lists (Guides, Authors) | `androidx.paging:*` |
| Room | Local cache/persistence | `androidx.room:*` |
| SQLite Bundled | Room's bundled SQLite driver | `androidx.sqlite:sqlite-bundled` |
| Turbine | Flow testing | `app.cash.turbine:turbine` |

## iOS CocoaPods (`iosApp/Podfile`)

| Library | Purpose | id |
|---|---|---|
| Firebase Core | Required base pod for all other Firebase iOS SDKs | `FirebaseCore` |
| Firebase Crashlytics | Native crash reporting on iOS | `FirebaseCrashlytics` |
| Google Sign-In | Google Sign-In iOS SDK | `GoogleSignIn` |
