# Tasks

## 1. Digest attempt counted only when the engine has worked

- [x] 1.1 In `AppState.makeDigest()`, record `digestLastAttempt` after the call to the engine (success or ordinary failure), no longer before; do not record it when the work is cancelled or the engine is unavailable because of the background. Check with a test (DigestTests) that a cancellation leaves the digest due
- [x] 1.2 Check on Mac that the manual digest and the automatic digest behave as before (a single attempt per day, message on failure)

## 2. "Digest ready" notification (Mac and iOS)

- [x] 2.1 Add `DigestSettings.notifyKey` and the "Notify me when the digest is ready" switch in the Daily digest section of Settings, with a permission request on activation and return to off if refused; check both cases on the iPhone simulator and on Mac
- [x] 2.2 Send the local notification from `makeDigest()` for a successful automatic digest when the app is not active; check on Mac, window closed, with a digest time set to the next minute
- [x] 2.3 Notification delegate: tapping the notification opens "Daily digests" on that digest (and reopens the window on Mac); check on Mac and on iPhone

## 3. iOS background

- [x] 3.1 Add in `project.yml` (iOS target) `UIBackgroundModes: [fetch, processing]` and `BGTaskSchedulerPermittedIdentifiers: [dev.cairn.refresh, dev.cairn.digest]`, regenerate with XcodeGen and check the keys in the produced Info.plist
- [x] 3.2 Declare `.backgroundTask(.appRefresh("dev.cairn.refresh"))` to refresh (every hour) and `.backgroundTask(.processingTask("dev.cairn.digest"))` for the digest (from its time); reschedule them when going to the background and at the end of each task. Check on the simulator with `e -l objc -- (void)[[BGTaskScheduler sharedScheduler] _simulateLaunchForTaskWithIdentifier:@"dev.cairn.refresh"]` in the debugger
- [x] 3.3 Measure on a real iPhone whether Apple's engine responds within the task; depending on the result, confirm that the attempt is not counted and that the digest is produced on return to the app
- [x] 3.4 Update the README (iPhone and iPad section: "best effort" background digest, iOS background refresh setting) and check the rendering

## 4. Overall verification

- [x] 4.1 Install on iPhone and iPad, set the digest a few minutes later, put the app in the background, and check the digest and the notification; note the result in the PR
- [x] 4.2 `openspec validate add-background-digest --strict` passes

## Workflow follow-up

- Archive the change once the PR is merged, with sync of the `daily-digest` and `ios-app` specs.
