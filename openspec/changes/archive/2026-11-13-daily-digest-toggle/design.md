# Design

## Context

A loop started by `AppState.launch()` checks `DigestSettings.isDue` every minute and calls `makeDigest()`; the first pass, right after the launch refresh, does the catch-up. On-demand generation calls `makeDigest(manual: true)` without going through `isDue`. The digest settings are `@AppStorage` values read by `DigestSettings`. See proposal.md for the motivation.

## Goals / Non-Goals

**Goals:**
- A single decision point for everything automatic.

**Non-Goals:**
- Stopping the scheduling loop when the setting is disabled: it only costs one setting read per minute.
- Hiding the "Daily digests" entry or on-demand generation (user's choice).

## Decisions

- **New `digestEnabled` key, true by default**, read as `defaults.object(forKey:) as? Bool ?? true`: existing installations keep the automatic digest without migration.
- **`DigestSettings.isDue` returns false when the key is false.** The set time and the launch catch-up both go through the loop, hence through `isDue`; manual generation does not and stays available. Since the loop rereads the setting every minute, re-enabling it after the time produces today's digest within the minute, without extra code, like a time change. Alternative rejected: a test in `makeDigest`, which would have required distinguishing the manual call.
- **Notifications**: they only concern automatic digests, so there are none when the setting is disabled, without touching `DigestNotifications`.
- **Settings: switch at the top of the Daily digest section; the time and the notification are greyed out (`.disabled`) rather than hidden.** The Settings window fits its content: hiding would change its height at every toggle. The retention duration stays active, it also applies to manual digests. The section footer text says no digest is produced automatically and that one can be generated from the list.
- **Pane without a digest**: "Automatic digest turned off." in place of "Next digest at …".

## Risks / Trade-offs

- [Re-enabling late in the day immediately produces a digest of the last 24 hours] → same rule as the launch catch-up and the time change, already in the spec.
- [No automated interface test] → checks in Cairn Dev, see tasks.md.
