# CI/CD

> ⚠️ **Known issue as of 2026-07-30**: the nightly Firebase/TestFlight builds are currently broken. See [Known issue: nightly builds](#known-issue-nightly-builds-are-currently-broken) below before relying on them.

## Workflows

| Workflow | Trigger | Purpose |
|---|---|---|
| `ci.yml` | `pull_request` → `develop`/`main` | Build + test + lint gate for every PR |
| `firebase.yml` | `workflow_dispatch` (manual only, see caveat below) | Signed release AAB → Firebase App Distribution (internal testers) |
| `testflight.yml` | `workflow_dispatch` (manual only, see caveat below) | Signed iOS build → TestFlight via Fastlane |
| `firebase-trigger.yml` / `testflight-trigger.yml` | `schedule` | Meant to own the nightly cron and dispatch the two workflows above against `develop` — **not fully deployed, see below** |
| `retest.yml` | `issue_comment` | Lets a maintainer comment `/retest` (or `retest`) on a PR to re-run its failed CI jobs |

## `ci.yml` — the PR gate

Runs on every PR targeting `develop` or `main`. Jobs (all gated by a final `finish` job that fails if any of them failed/cancelled):

- **`android-build`** — `./gradlew :composeApp:assembleDebug`
- **`android-test`** — `testDebugUnitTest`, then `koverHtmlReport` + `koverVerify` (Kover line-coverage gate on `commonMain`/`commonTest`, currently `minBound(19%)`), uploads the HTML coverage report as an artifact
- **`ios-build`** — `pod install` + `xcodebuild build` (Debug, unsigned, simulator destination)
- **`ios-test`** — `./gradlew :composeApp:iosSimulatorArm64Test` (no CocoaPods/Xcode involved — this task doesn't need `GoogleService-Info.plist`, only Android's `google-services.json`, since Gradle eagerly evaluates the whole build script's `android {}` block regardless of which platform's task is invoked)
- **`static-analysis`** — `ktlintCheck`, `detekt`, `:composeApp:lintDebug`, uploads all three HTML reports as artifacts

A `concurrency` group cancels superseded runs on the same PR/ref automatically.

### Composite actions used across workflows

- **`setup-java`** — Temurin 21, Gradle cache enabled
- **`setup-google-services`** — writes `composeApp/google-services.json` from secret `GOOGLE_SERVICES_JSON_BASE64`
- **`setup-google-service-info-plist`** — writes `iosApp/iosApp/GoogleService-Info.plist` from secret `GOOGLE_SERVICE_INFO_PLIST_BASE64`
- **`set-build-date`** / **`set-commit-hash`** — export `BUILD_DATE`/`COMMIT_HASH` to `$GITHUB_ENV` (available to every later step in that job automatically, no need to re-declare per step)

Both `google-services.json` and `GoogleService-Info.plist` are gitignored; tracked `.example` placeholders exist for local dev onboarding (`composeApp/google-services.json.example`, `iosApp/iosApp/GoogleService-Info.plist.example`).

## `retest.yml` — `/retest` comment trigger

Comment `retest` or `/retest` on a PR (must be authored by an OWNER/MEMBER/COLLABORATOR) to re-run only the failed jobs of the latest `ci.yml` run for that PR's head commit — no need to push an empty commit or use the GitHub UI's rerun button.

## Release pipelines: `firebase.yml` and `testflight.yml`

Both check out `develop` explicitly and build **signed release** artifacts:

- `firebase.yml` → `./gradlew :composeApp:bundleRelease` (real `isMinifyEnabled`/R8, real `google-services.json`, real signing config) → uploads to Firebase App Distribution's `internal-testers` group. This is also where Crashlytics' `uploadCrashlyticsMappingFileRelease` task runs automatically, since it hooks into `bundleRelease`.
- `testflight.yml` → `pod install` + `fastlane beta` (match-based code signing, App Store Connect API key) → TestFlight.

Both currently only have `workflow_dispatch` as their trigger *on `develop`* — the `schedule:` block was intentionally removed from develop's copies. See below for why, and why that alone isn't enough.

## Why there's a trigger-workflow split (and why it's currently incomplete)

**The constraint**: GitHub Actions only ever fires a `schedule:` event using the workflow file version from the repo's **default branch** (`main`) — never from whatever ref a `checkout` step inside the job uses. Since `firebase.yml`/`testflight.yml` build from `develop` but `main` is the default branch, a `schedule:` block on develop's copy of these files is silently ignored; only main's copy is ever consulted for scheduling purposes.

**The design**: keep `main` release-only (per [Git Conventions](Git-Conventions) — it should only receive merges from `develop`, not ad-hoc CI fixes) by splitting the schedule out into two thin workflows that live only on `main`:

```yaml
# firebase-trigger.yml (meant to live on main)
on:
  schedule:
    - cron: '0 8 * * *'   # 09:00 Lisbon (WEST/summer) — cron has no timezone support
jobs:
  trigger:
    steps:
      - run: gh workflow run firebase.yml --ref develop
```

`develop`'s `firebase.yml`/`testflight.yml` keep `workflow_dispatch` only; the cron itself is owned entirely by these two trigger files on `main`, which then dispatch the real (evolving) workflow against `develop`.

### Known issue: nightly builds are currently broken {#known-issue-nightly-builds-are-currently-broken}

**This design was never fully deployed.** What actually landed:

- ✅ `develop`'s `firebase.yml`/`testflight.yml` had `schedule:` removed (PR #123, merged).
- ❌ `firebase-trigger.yml`/`testflight-trigger.yml` were supposed to land on `main` via PR #124 — **that PR was closed without merging**. Its branch (`chore/add-nightly-schedule-triggers`) still exists, unmerged.
- Consequence: `main`'s `firebase.yml`/`testflight.yml` still have their **original, pre-fix** `schedule:` blocks — including the original `Set BUILD_NAME` step (a stale variable name from before the `BUILD_DATE` naming was standardized), which never actually exports `BUILD_DATE`. Since `schedule:` always reads from `main`, **the 09:00/10:00 UTC nightly builds have been failing the whole time**, unaffected by any of the fixes described above.
- As a side effect of an unrelated branch merge, `develop` also ended up with copies of `firebase-trigger.yml`/`testflight-trigger.yml` — but these do nothing there, since `develop` isn't the default branch.

**To actually fix this**: merge (or recreate) `chore/add-nightly-schedule-triggers` into `main` — outside the normal `develop → main` release flow, since these two files are CI-infrastructure that intentionally lives only on `main` and shouldn't wait for a release.

## See also

- [Home](Home) — project overview, build commands
- [Architecture](Architecture) — code layers, DI, navigation
- [Git Conventions](Git-Conventions) — branch/commit/PR conventions, why `main` only gets release merges
