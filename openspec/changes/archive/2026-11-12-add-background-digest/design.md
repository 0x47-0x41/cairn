# Design

## Context

- `AppState.launch()` starts a loop that checks `DigestSettings.isDue` every minute then calls `makeDigest()`. This function records the attempt (`digestLastAttempt`) even before refreshing, whatever the result.
- On Mac, the app keeps running with its window closed (`AppDelegate`), so the loop is enough to produce the digest. Only the notification is missing.
- On iOS, the app is suspended in the background, and the loop stops with it.
- The two engines have different constraints. Ollama is an HTTP call, feasible in the background within the allotted time. Apple's model (FoundationModels) is not guaranteed outside the foreground.

## Goals / Non-Goals

**Goals:**
- Reuse `refresh()` and `makeDigest()` as is from an iOS background task.
- A single notification per automatic digest, with a deep link to that digest.

**Non-Goals:**
- Launching Cairn at login on Mac, or producing the digest when the app is quit.
- Notifying new articles: only the daily digest triggers a notification.
- Remote (push) notifications or a server: everything stays on the device.

## Decisions

1. **Two iOS tasks on the `WindowGroup`.** `.backgroundTask(.appRefresh("dev.cairn.refresh"))` refreshes the subscriptions, about every hour. `.backgroundTask(.processingTask("dev.cairn.digest"))` produces the digest: it refreshes, summarizes if due, saves. Both are rescheduled when going to the background and at the end of each task. The digest task starts at the earliest at the set time (immediately if due), with network required but without requiring charging.
   - *Why not a single refresh:* it lasts about 30 s, and Apple's model is much slower in the background than in the foreground. Measured on iPad: 11 s in the foreground, more than 25 s in the background for 4 articles, so cut off. On iPhone: 26 s, just barely.
   - *Trade-off:* iOS launches a processing task when the device is idle. The digest therefore often arrives a little after the set time, not to the minute.
2. **A background attempt only counts if the engine could actually work.** `makeDigest()` will no longer record the attempt first: it will record it after the call to the engine, whether it succeeds or fails for a "normal" reason (Ollama unreachable, model error). An unavailability linked to the background does not record it: Apple's model refused outside the foreground, or allotted time expired. The catch-up on return to the app then takes care of it.
   - *Alternative:* force Ollama in the background and always defer Apple's model. It is simpler, but it would assume Apple's behavior without verifying it.
3. **Local notification (`UNUserNotificationCenter`), sent by `makeDigest()` when three conditions are met:** the digest is not manual, it succeeded, and the scene is not active (Mac: `NSApp.isActive == false`; iOS: `scenePhase != .active`). The title is "Your daily digest is ready", the body takes the first useful line of the digest, and `userInfo` contains the digest identifier.
4. **Deep link:** the notification delegate records the identifier in `AppState`. `ContentView` then selects the "Daily digests" entry and the digest, as the per-entry remembered selection already does. On Mac, the action also reopens the window (`openWindow(id: "main")`).
5. **`DigestSettings.notifyKey` setting, off by default.** The permission request (`requestAuthorization(options: [.alert, .sound])`) only happens when the user turns the switch on, not at launch.

## Risks / Trade-offs

- **[Risk]** iOS grants background time depending on app usage, and sometimes none at all. → The catch-up on return to the app stays in place, and the spec promises no time.
- **[Risk]** Even a processing task can expire on a very long prompt. → `expirationHandler` cancels the task without recording the attempt, and the digest is redone in the foreground.
- **[Risk]** The SwiftData save in the background can be interrupted. → Save before finishing the task, as the switch to `.background` already does.
- **[Trade-off]** No notification when the app is in the foreground, so as not to duplicate the digests list that updates.

## Migration Plan

- No data migration: the setting is off by default and the `digestLastAttempt` key does not change.
- Rollback: removing the background task is enough to return to the current behavior.

## Open Questions

- Resolved: FoundationModels responds in the background, but too slowly for a refresh (see decision 1).
