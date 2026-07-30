# CI/CD

## Workflows

| Workflow | Trigger | Purpose |
|---|---|---|
| `ci.yml` | `pull_request` → `develop`/`main` | Build + test + lint gate for every PR |
| `firebase.yml` | `workflow_dispatch` (manual only, see caveat below) | Signed release AAB → Firebase App Distribution (internal testers) |
| `testflight.yml` | `workflow_dispatch` (manual only, see caveat below) | Signed iOS build → TestFlight via Fastlane |
| `firebase-trigger.yml` / `testflight-trigger.yml` | `schedule` | Meant to own the daily cron and dispatch the two workflows above against `develop`|
| `retest.yml` | `issue_comment` | Lets a maintainer comment `/retest` (or `retest`) on a PR to re-run its failed CI jobs |

## `ci.yml` — the PR gate

Runs on every PR targeting `develop` or `main`. Jobs (all gated by a final `finish` job that fails if any of them failed/cancelled):

- **`android-build`** — `./gradlew :composeApp:assembleDebug`
- **`android-test`** — `testDebugUnitTest`, then `koverHtmlReport` + `koverVerify`, uploads the HTML coverage report as an artifact
- **`ios-build`** — `pod install` + `xcodebuild build` (Debug, unsigned, simulator destination)
- **`ios-test`** — `./gradlew :composeApp:iosSimulatorArm64Test` (no CocoaPods/Xcode involved — this task doesn't need `GoogleService-Info.plist`, only Android's `google-services.json`, since Gradle eagerly evaluates the whole build script's `android {}` block regardless of which platform's task is invoked)
- **`static-analysis`** — `ktlintCheck`, `detekt`, `:composeApp:lintDebug`, uploads all three HTML reports as artifacts

## `retest.yml` — comment trigger

Comment `/retest` on a PR to re-run only the failed jobs of the latest `ci.yml` run for that PR's head commit — no need to push an empty commit or use the GitHub UI's rerun button.

## `firebase.yml` and `testflight.yml` - release pipelines:

Both check out `develop` explicitly and build **signed release** artifacts:

- `firebase.yml` → `./gradlew :composeApp:bundleRelease` (real `isMinifyEnabled`/R8, real `google-services.json`, real signing config) → uploads to Firebase App Distribution's `internal-testers` group. This is also where Crashlytics' `uploadCrashlyticsMappingFileRelease` task runs automatically, since it hooks into `bundleRelease`.
- `testflight.yml` → `pod install` + `fastlane beta` (match-based code signing, App Store Connect API key) → TestFlight.

Both currently only have `workflow_dispatch` as their trigger *on `develop`* — the `schedule:` block was intentionally removed from develop's copies. See below for why, and why that alone isn't enough.

## `firebase-trigger.yml` and `testflight-trigger.yml` - daily schedule triggers

Thin trigger workflows that live on main solely to own the daily schedule: cron — GitHub Actions only fires scheduled events from the default branch's copy of a workflow file, so these just dispatch the real firebase.yml/testflight.yml against develop (gh workflow run <workflow> --ref develop) instead of containing any build logic. Both are pinned to 08:00 UTC (= 09:00 Lisbon during WEST/summer).