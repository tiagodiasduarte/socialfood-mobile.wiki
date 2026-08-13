## Given-When-Then

Every test function follows this structure:

- **Name**: `` `given <context> when <action> then <expected outcome>` `` — no commas inside the backticked name, they break Kotlin/Native (iOS) compilation.
- **Body**: labelled `// Given`, `// When`, `// Then` comment blocks

```kotlin
@Test
fun `given a failing sign in when sign in is called then state is Unknown error`() = runTestWithMainDispatcher {
    // Given
    val vm = createViewModel(Result.Failure(DataError.Network(Exception("test error"))))

    vm.state.test {
        assertEquals(SignInUiState.Idle, awaitItem())

        // When
        vm.onSignIn("user@test.com", "password")

        // Then
        assertEquals(SignInUiState.Loading, awaitItem())
        assertEquals(SignInUiState.Error(ErrorCode.NETWORK), awaitItem())
    }
}
```

Use cases and repositories return `core.Result<T>` — `Success(data)` or `Failure(DataError)`. `DataError` is `Known` (structured backend error carrying an `ErrorCode`), `Unknown` (unparsed HTTP error), or `Network` (connectivity/IO failure). UI state stores the `ErrorCode`, not a resolved string, so tests stay on plain JVM without needing Robolectric.

## Coroutines

- Use `runTest` (from `kotlinx-coroutines-test`) for straightforward suspend-function tests.
- For ViewModel tests that need `Dispatchers.Main`, use the project's own `runTestWithMainDispatcher` helper instead of manually calling `Dispatchers.setMain`/`resetMain`:

```kotlin
fun runTestWithMainDispatcher(
    dispatcher: TestDispatcher = StandardTestDispatcher(),
    testBody: suspend TestScope.() -> Unit
) = runTest(dispatcher) {
    Dispatchers.setMain(dispatcher)
    try {
        testBody()
    } finally {
        Dispatchers.resetMain()
    }
}
```

## Flow/state assertions: Turbine

UI state flows are asserted with [Turbine](https://github.com/cashapp/turbine)'s `.test { }` block and `awaitItem()`, not manual `.value` snapshots — see the example above. This correctly captures every emitted state in order, including ones a naive `.value` read after a suspend call could miss.

## Random test data

Incidental test values (strings, emails, URLs, enums, domain models) are generated with `Random.nextX()` helpers instead of hardcoded literals, so tests don't accidentally depend on a specific value and intent stays clear (only what's asserted needs to be set explicitly). All generators live in `composeApp/src/commonTest/kotlin/pt/socialfood/random/` — check there before hardcoding a value or writing a new one.

```kotlin
// random/RandomPrimitives.kt
fun Random.nextString(length: Int = 8): String = ...
fun Random.nextEmail(): String = "${nextString(6)}@${nextString(5)}.com"
fun Random.nextUrl(): String = "https://${nextString(6)}.com/${nextString(6)}"
inline fun <reified T : Enum<T>> Random.nextEnum(): T = ...
fun <T> Random.nextList(size: Int = nextInt(1, 4), generator: Random.(index: Int) -> T): List<T> = ...
fun <T> Random.nextNullable(chance: Double = 0.5, generator: Random.() -> T): T? = ...
```

Domain-model generators build on these, e.g. `Random.nextRestaurant()`, `Random.nextGuide()`, `Random.nextGuideSuggestions()` — usage:

```kotlin
val restaurant = Random.nextRestaurant(rating = 4.5) // override only what the test cares about
```

## Fakes over mocks

Hand-rolled `Fake<Dependency>` classes, not a mocking library. Two flavors, depending on which layer is being faked:

- **Api-layer fakes** (below the `Result`/exception boundary — real APIs throw) use a `shouldThrow: Boolean = false` constructor param and throw `kotlinx.io.IOException`, which `safeApiCall`/`toDataError()` maps to `DataError.Network`:
  ```kotlin
  class FakeAuthorsApi(
      private val shouldThrow: Boolean = false,
      private val items: List<AuthorResponse> = listOf(...),
      private val total: Int = 25,
  ) : AuthorsApi {
      override suspend fun findAuthors(page: Int, limit: Int, query: String?): PagedResponse<AuthorResponse> {
          if (shouldThrow) throw IOException("test error")
          ...
      }
  }
  ```
- **Repository-layer fakes** (above the boundary — real repositories already catch and return `Result`) are parameterized directly with the `Result` to return, no `shouldThrow` needed:
  ```kotlin
  class FakeAuthRepository(
      private val loginResult: Result<String>,
      private val logoutResult: Result<Boolean> = Result.Success(true),
      private val registerResult: Result<Unit> = Result.Success(Unit),
  ) : AuthRepository {
      override suspend fun login(email: String, password: String): Result<String> = loginResult
      ...
  }
  ```

Some Api/Dao fakes also track call counts (`findAuthorsCallCount`, `lastFindAuthorsPage`) as public `var ... private set` properties, for tests that need to assert *how* a dependency was called, not just what it returns.

All fakes live in `composeApp/src/commonTest/kotlin/pt/socialfood/fakes/`, shared across every test file in the module — check there before writing a new one, it likely already exists.

## Lint before you commit

Tests alone aren't enough to pass CI — run ktlint and detekt alongside them before committing:

```bash
./gradlew ktlintCheck detekt :composeApp:testDebugUnitTest
```

This mirrors CI's Static Analysis job (`ktlintCheck detekt :composeApp:lintDebug`, see the [CI/CD wiki page](https://github.com/tiagodiasduarte/socialfood-mobile/wiki/CI-CD)). Pre-existing violations not worth fixing yet are tracked in `composeApp/ktlint-baseline.xml` and `composeApp/config/detekt/baseline.xml` — an edit that shifts line numbers in a baselined file needs the corresponding baseline entry updated, or the ktlint baseline regenerated via `./gradlew ktlintGenerateBaseline` if the drift is large. Note `@Composable` functions are exempt from ktlint's function-naming rule (PascalCase is intentional), via `ktlint_function_naming_ignore_when_annotated_with = Composable` in `.editorconfig`.
