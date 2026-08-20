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
override suspend fun delete(id: String): Result<Unit> {
    return safeApiCall { guideApi.delete(id) }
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

`Throwable.toDataError()` maps exceptions into `DataError`:

- `Known` — backend error with an `ErrorCode`
- `Unknown` — unparsed HTTP error
- `Network` — connectivity/IO failure

ViewModels only ever see `DataError`, never raw exceptions or HTTP codes.

**Surfacing errors in the UI:** UI state stores an `ErrorCode`, not a message — the string is resolved in Compose via `stringResource(errorCode.stringResource())`.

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

- `platformModule` — `expect val`, actual implementation per platform (`androidMain`/`iosMain`)
- `networkModule` — Ktor `HttpClient`, API classes
- `repositoryModule` — repository implementations
- `useCaseModule` — use case implementations
- `viewModelModule` — ViewModels; ones that need an ID are registered as `factory { (id: String) -> SomeViewModel(get(), id) }` and retrieved with `parametersOf(id)`

## Platform-specific code (`expect`/`actual`)

`commonMain` declares `expect` for anything that needs a platform capability (sign-in, photo picking, app version info, DI wiring, etc.), with `androidMain`/`iosMain` providing the `actual` implementation.

**Bridge/delegate pattern:** whenever Kotlin needs to call a native-only SDK on iOS, it defines `interface XDelegate` + `object XBridge { var delegate: XDelegate? }`; Swift implements the delegate and wires it in `iOSApp.swift`'s `init()`.

## Navigation

JetBrains Navigation 3 (`androidx.navigation3`). Routes are `@Serializable` objects/data classes implementing the `Route` sealed interface (`presentation/navigation/Route.kt`) — pure declarative destination markers, no logic. `NavigationRoot` hosts a `NavDisplay` with bottom-tab navigation; the bottom bar hides when the back stack depth > 1. The auth flow (Splash → SignIn/SignUp → ValidateCode → Home) is handled outside `NavigationRoot`, directly in `App.kt`.

## Session & Auth

`SessionManager` holds an access token + refresh token pair, persisted via `SettingsRepository` (encrypted DataStore entry on Android, Keychain on iOS). `KtorHttpClient` installs Ktor's `Auth`/`bearer` plugin instead of manually injecting the header: `loadTokens` reads the current pair from `SessionManager` on every request, and on a 401 `refreshTokens` calls `POST auth/refresh`, saves the new pair, and transparently retries the original request — a session expiring mid-use no longer force-logs-out the user.

Only a failed refresh itself (the `auth/refresh` call coming back 401/403, meaning the refresh token is invalid or revoked) calls `sessionManager.clear()`, which emits an `unauthorizedEvent` that `App.kt` observes to redirect to the login screen — this remains the single funnel point for "the user is definitely logged out," rather than being handled ad-hoc per screen. A network failure while refreshing just fails that attempt without touching the session, so the next request can retry.