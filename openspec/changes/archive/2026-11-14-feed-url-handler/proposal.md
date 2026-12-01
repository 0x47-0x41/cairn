# Proposal

## Why

Sites and browsers offer `feed:` links ("Subscribe"). Today they open nothing in Cairn: you have to copy the address and paste it into "Add Subscription".

## What Changes

- Cairn declares itself as an application for the `feed:` scheme.
- Opening a `feed:https://…` or `feed://…` link brings Cairn to the foreground with "Add Subscription" pre-filled with the address; the user confirms, and the usual feed discovery applies.
- No Safari extension.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `feed-subscriptions`: subscribing from a `feed:` link.

## Impact

- `project.yml` (`CFBundleURLTypes`), `CairnCore` (`Library.address(fromFeedLink:)`, tested), `App/ContentView.swift` (`onOpenURL`).
