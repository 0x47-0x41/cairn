# Design

## Context

`AppState.refresh` calls `Library.refreshAll`, which ingests each feed. The existing notifications (today's digest) go through `DigestNotifications`: shared authorization, the digest identifier in `userInfo`, click passed to `AppState.digestToOpen`. See proposal.md.

## Goals / Non-Goals

**Goals:** one notification per chosen subscription that has something new, leading to that subscription.

**Non-Goals:** keyword filter; grouping into a single notification; notifications per folder; quiet hours (macOS's Focus mode takes care of it).

## Decisions

- **`refreshAll` returns, per subscription, the number of articles added** (`[Feed: Int]`, without the zeros). `ingest` already computes it; the app decides what to notify. `@discardableResult` keeps the existing calls working.
- **Body: the title of the most recent article added when there is one, otherwise "N new articles" followed by that title.** The most recent is taken among the subscription's articles by publication date.
- **Click: the subscription's identifier in `userInfo` (key `feed`)**, passed to `AppState.feedToOpen`; `ContentView` selects the subscription, as for a digest.
- **Authorization requested when enabling the option**, in case the user had turned off the badge (the only other trigger of the request).

## Risks / Trade-offs

- [Notifications denied in System Settings] → nothing is posted; the option stays checked with no effect, as for the digest.
