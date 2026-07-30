# Testing Conventions

## Given-When-Then

Every test function follows this structure:

- **Name**: `` `given <context> when <action> then <expected outcome>` ``
- **Body**: labelled `// Given`, `// When`, `// Then` comment blocks

```kotlin
@Test
fun `given an empty email when sign in is called then state is InvalidCredentials error`() = runTestWithMainDispatcher {
    // Given
    val vm = createViewModel(Result.Success("token"))

    vm.state.test {
        assertEquals(SignInUiState.Idle, awaitItem())

        // When
        vm.onSignIn("", "password")

        // Then
        val state = awaitItem()
        assertIs<SignInUiState.Error>(state)
        assertEquals(ErrorEntity.InvalidCredentials, state.error)
    }
}
```
(real example, from `SignInViewModelTest.kt`)

## Coroutines

- Use `runTest` (from `kotlinx-coroutines-test`) for straightforward suspend-function tests.
- For ViewModel tests that need `Dispatchers.Main` set (most of them — Compose state collection relies on it), use the project's own `runTestWithMainDispatcher` helper (`pt.socialfood.runner.runTestWithMainDispatcher`) instead of manually calling `Dispatchers.setMain`/`resetMain`:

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

## Fakes over mocks

Hand-rolled `Fake<Dependency>` classes, not a mocking library. Two flavors, depending on which layer is being faked:

- **Api-layer fakes** (below the `Result`/exception boundary — real APIs throw) use a `shouldThrow: Boolean = false` constructor param:
  ```kotlin
  class FakeAuthorsApi(
      private val shouldThrow: Boolean = false,
      private val items: List<AuthorResponse> = listOf(...),
      private val total: Int = 25,
  ) : AuthorsApi {
      override suspend fun findAuthors(page: Int, limit: Int, query: String?): PagedResponse<AuthorResponse> {
          if (shouldThrow) throw RuntimeException("test error")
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

All fakes live in `composeApp/src/commonTest/kotlin/pt/socialfood/fakes/` (currently 50+ of them), shared across every test file in the module — check there before writing a new one, it likely already exists.

## File layout

Test files live under `commonTest`, mirroring the production package path exactly — e.g. `presentation/sign_in/SignInViewModel.kt` → `presentation/sign_in/SignInViewModelTest.kt`.

## See also

- [Home](Home) — project overview
- [Architecture](Architecture) — layers being tested (use cases, repositories, ViewModels)
- [Git Conventions](Git-Conventions) — branch/commit/PR conventions
