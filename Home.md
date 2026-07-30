# SocialFood Mobile Wiki

Welcome! SocialFood is a Kotlin Multiplatform (KMP) app targeting **Android** and **iOS**, using Compose Multiplatform for a shared UI. The backend API is at `api.socialfood.pt`.

## Wiki pages

- [Architecture](Architecture) — Clean Architecture layers, data flow, Result type, DI, navigation
- [CI/CD](CI-CD) — workflows, composite actions, release pipelines, known issues
- [SDKs](SDKs) — table of all Gradle libraries/plugins and CocoaPods used
- [Testing Conventions](Testing-Conventions) — Given-When-Then, fakes, Turbine, coroutine test helpers
- [Git Conventions](Git-Conventions) — branch naming, commit/PR title format, PR description template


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