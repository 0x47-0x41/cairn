# Design

## Context

"Add Subscription" is an alert in `ContentView` (field `newFeedURL`), which passes the address to `AppState.addFeed`: normalization (missing scheme → https), discovery, choice among several feeds. The app has a single window (`Window`). See proposal.md.

## Goals / Non-Goals

**Goals:** a `feed:` link leads to adding, without bypassing the confirmation or the discovery.

**Non-Goals:** Safari extension; `feeds:` scheme; subscribing without confirmation.

## Decisions

- **Two recognized forms.** `feed:https://x/rss` (full address after `feed:`) and `feed://x/rss` (the host follows, without a scheme); the second becomes `x/rss` and the existing normalization adds https. Pure function in `CairnCore`, tested.
- **`onOpenURL` on `ContentView` pre-fills the alert and opens it.** The user sees the address before subscribing. Alternative rejected: subscribing directly, without seeing what a link triggered.
- **`CFBundleURLTypes` in `project.yml`.** macOS registers the scheme when the app is installed; the user can choose Cairn as the default reader if they have several.

## Risks / Trade-offs

- [Another reader already installed remains the scheme's handler] → macOS chooses; Cairn imposes nothing.
