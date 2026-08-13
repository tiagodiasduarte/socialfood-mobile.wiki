SocialFood follows Clean Architecture across three layers shared between Android and iOS:

```
data/          – API clients (Ktor), repository implementations, local cache (Room), network models
domain/        – Repository interfaces, use cases, domain models, DataError/ErrorCode
presentation/  – Screens, ViewModels, UI state classes, navigation
mapper/        – Network model → domain model converters
core/          – Result type, cross-cutting utilities (AppVersion, etc.)
di/            – Koin module definitions
```

## Data flow

```
Screen → ViewModel → UseCase → RepositoryImpl → Api (Ktor) / Dao (Room) → backend / local cache
```

- **Screen** (Composable) collects state from a **ViewModel** and forwards user actions to it.
- **ViewModel** calls one or more **UseCases**, maps the result into UI state.
- **UseCase** is a thin orchestration layer over a **Repository interface** — most are literally a one-line `invoke` delegating straight through (see `GetGuideByIdUseCaseImpl` below). Some coordinate multiple repositories or add logic (e.g. paging setup, cache-then-network merge).
- **RepositoryImpl** talks to the network (`Api`, Ktor) and/or local cache (`Dao`, Room), converts network models to domain models via `mapper/`, and is the **only** place exceptions get caught and converted — nothing throws across a layer boundary above this.

## The `Result` type

`core/Result.kt`:

```kotlin
sealed class Result<out T> {
    data class Success<T>(val data: T) : Result<T>()
    data class Failure(val error: DataError) : Result<Nothing>()
}
```

Every use case and repository method returns `Result<T>`, never throws. Repositories wrap the call in `safeApiCall` (`domain/error/SafeApiCall.kt`) instead of a manual `try`/`catch`:

```kotlin
// GuidesRepositoryImpl.kt
override suspend fun delete(id: String): Result<Boolean> {
    return safeApiCall {
        guideApi.delete(id)
        true
    }
}
```

```kotlin
// domain/error/SafeApiCall.kt
suspend fun <T> safeApiCall(call: suspend () -> T): Result<T> = try {
    Result.Success(call())
} catch (e: ResponseException) {
    Result.Failure(e.toDataError())
} catch (e: IOException) {
    Result.Failure(e.toDataError())
}
```

`Throwable.toDataError()` (`data/network/extensions/ThrowableExceptions.kt`) maps Ktor/network exceptions into `DataError` (`domain/error/DataError.kt`), a sealed class with three variants: `Known` (structured backend error carrying an `ErrorCode`), `Unknown` (unparsed HTTP error), and `Network` (connectivity/IO failure). ViewModels never need to know about HTTP status codes or Ktor exception types — just `DataError`.

**Surfacing errors in the UI:** resolve error copy in Compose, not the ViewModel. UI state stores an `ErrorCode` (via `DataError.toErrorCode()`) and the string is resolved at render time with `stringResource(errorCode.stringResource())` (`presentation/error/DataErrorMessages.kt`). This keeps ViewModel tests on plain JVM without needing Robolectric, since no Android resource APIs are touched outside `@Composable` scope.

## Use case pattern

Every use case is split into an interface + an `Impl`, e.g. `GetGuideByIdUseCase` / `GetGuideByIdUseCaseImpl`:

```kotlin
class GetGuideByIdUseCaseImpl(
    private val repository: GuidesRepository,
) : GetGuideByIdUseCase {
    override suspend operator fun invoke(id: String): Result<Guide> = repository.findById(id)
}
```

Same convention applies to repositories (`GuidesRepository` interface, `GuidesRepositoryImpl` in `data/repository/`). This keeps `domain/` free of any Ktor/Room/platform-specific imports — only `data/` knows about those.

## Dependency Injection (Koin)

All wiring lives in `di/Koin.kt`, split into five modules:

- `platformModule` — `expect val`, actual implementation per platform (`androidMain`/`iosMain`), binds `SettingsRepository` (Jetpack DataStore on Android, `NSUserDefaults` on iOS)
- `networkModule` — Ktor `HttpClient`, API classes
- `repositoryModule` — repository implementations
- `useCaseModule` — use case implementations
- `viewModelModule` — ViewModels; ones that need an ID are registered as `factory { (id: String) -> SomeViewModel(get(), id) }` and retrieved with `parametersOf(id)`

## Platform-specific code (`expect`/`actual`)

`androidMain`/`iosMain` implement:
- `GoogleSignInLauncher` — platform sign-in UI. On iOS this uses a **bridge/delegate pattern**: Kotlin defines `interface XDelegate` + `object XBridge { var delegate: XDelegate? }`; Swift implements the delegate and wires it in `iOSApp.swift`'s `init()`. The same pattern is used anywhere Kotlin needs to call a native-only SDK (see `CrashReportingBridge` in the Crashlytics work, now removed, or `ImagePickerLauncher`).
- `ImagePickerLauncher` / `ImageBitmapDecoder` — photo picking
- `AppVersion` — version string/build date, backed by `BuildConfig` on Android and `NSBundle.mainBundle.infoDictionary` on iOS
- `platformModule` (Koin) — see above

Photo uploads use a separate `S3HttpClient` (unsigned requests), distinct from the main `KtorHttpClient` which attaches auth headers and handles 401s.

## Navigation

JetBrains Navigation 3 (`androidx.navigation3`). Routes are `@Serializable` objects/data classes implementing the `Route` sealed interface (`presentation/navigation/Route.kt`) — pure declarative destination markers, no logic. `NavigationRoot` hosts a `NavDisplay` with bottom-tab navigation; the bottom bar hides when the back stack depth > 1. The auth flow (Splash → SignIn/SignUp → ValidateCode → Home) is handled outside `NavigationRoot`, directly in `App.kt`.

## Session & Auth

`SessionManager` stores the JWT via `SettingsRepository`. On a 401 response, `KtorHttpClient` calls `sessionManager.clear()`, which emits an `unauthorizedEvent` that `App.kt` observes to redirect to the login screen — this is how a session expiring mid-use anywhere in the app funnels back to a single redirect point rather than being handled ad-hoc per screen.