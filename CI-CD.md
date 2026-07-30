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

## `retest.yml` — `/retest` comment trigger

Comment `retest` or `/retest` on a PR to re-run only the failed jobs of the latest `ci.yml` run for that PR's head commit — no need to push an empty commit or use the GitHub UI's rerun button.

## Release pipelines: `firebase.yml` and `testflight.yml`

Both check out `develop` explicitly and build **signed release** artifacts:

- `firebase.yml` → `./gradlew :composeApp:bundleRelease` (real `isMinifyEnabled`/R8, real `google-services.json`, real signing config) → uploads to Firebase App Distribution's `internal-testers` group. This is also where Crashlytics' `uploadCrashlyticsMappingFileRelease` task runs automatically, since it hooks into `bundleRelease`.
- `testflight.yml` → `pod install` + `fastlane beta` (match-based code signing, App Store Connect API key) → TestFlight.

Both currently only have `workflow_dispatch` as their trigger *on `develop`* — the `schedule:` block was intentionally removed from develop's copies. See below for why, and why that alone isn't enough.

## Why there's a trigger-workflow split (and why it's currently incomplete)

**The constraint**: GitHub Actions only ever fires a `schedule:` event using the workflow file version from the repo's **default branch** (`main`) — never from whatever ref a `checkout` step inside the job uses. Since `firebase.yml`/`testflight.yml` build from `develop` but `main` is the default branch, a `schedule:` block on develop's copy of these files is silently ignored; only main's copy is ever consulted for scheduling purposes.

**The design**: keep `main` release-only (per [Git Conventions](Git-Conventions) — it should only receive merges from `develop`, not ad-hoc CI fixes) by splitting the schedule out into two thin workflows that live only on `main`:

`develop`'s `firebase.yml`/`testflight.yml` keep `workflow_dispatch` only; the cron itself is owned entirely by these two trigger files on `main`, which then dispatch the real (evolving) workflow against `develop`.

### `firebase-trigger.yml`

```yaml
name: Trigger Firebase Build

on:
  schedule:
    - cron: '0 8 * * *'  # 08:00 UTC (09:00 Lisbon/WEST summer)

permissions:
  actions: write

jobs:
  trigger:
    runs-on: ubuntu-latest
    steps:
      - name: Dispatch firebase.yml on develop
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: gh workflow run firebase.yml --ref develop
```

### `testflight-trigger.yml`

```yaml
name: Trigger TestFlight Build

on:
  schedule:
    - cron: '0 8 * * *'  # 08:00 UTC (09:00 Lisbon/WEST summer)

permissions:
  actions: write

jobs:
  trigger:
    runs-on: ubuntu-latest
    steps:
      - name: Dispatch testflight.yml on develop
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: gh workflow run testflight.yml --ref develop
```

Both are pinned to 08:00 UTC (= 09:00 Lisbon during WEST/summer). GitHub Actions cron has no timezone support, so this will read as 8 AM Lisbon once WET (winter, UTC+0) starts — flip both crons to `0 9 * * *` around the clock change if they should stay pinned to 9 AM year-round.
