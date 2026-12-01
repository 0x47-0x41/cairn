# Proposal

## Why

Some feeds are protected by a username and password (private feeds, intranet, paid services, self-hosted). Cairn cannot read them: adding fails with "HTTP error 401".

## What Changes

- When a server asks for authentication while adding a subscription, Cairn asks for a username and password, then retries.
- "Credentials…" in a subscription's context menu, to enter, change or remove them (empty username).
- Credentials are stored in the macOS keychain, per site (host), and sent as HTTP Basic authentication with each request to that site (feed, full page, icon).
- A 401 error reads "This site requires a username and password."
- Credentials are not part of the backup.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `feed-subscriptions`: subscriptions to protected feeds.

## Impact

- `CairnCore`: `FeedFetcher` receives a function that supplies a host's credentials; message for `httpStatus(401)`.
- New `App/Credentials.swift` (keychain), `App/AppState.swift`, `App/ContentView.swift` (alert), `App/SidebarView.swift` (menu).
