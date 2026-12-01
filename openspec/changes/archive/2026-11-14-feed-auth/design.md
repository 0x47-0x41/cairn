# Design

## Context

All requests go through `FeedFetcher.download` (feeds, discovery, full page, icons). Adding a subscription is an alert in `ContentView` that calls `AppState.addFeed`; errors go into the message alert. See proposal.md.

## Goals / Non-Goals

**Goals:** read a feed protected by HTTP Basic, without storing a secret anywhere other than the keychain.

**Non-Goals:** OAuth, tokens, session cookies; different credentials for two feeds of the same site; credentials in the backup or in the address.

## Decisions

- **`Authorization: Basic` header added by `FeedFetcher` when the host has credentials.** `FeedFetcher` receives `credentials: (host) -> (user, password)?`, empty by default: `CairnCore` does not touch the keychain and is tested with a function. Rejected alternative: `URLCredentialStorage` and authentication challenges, which require the server's exact *realm*.
- **Keychain: generic password, service "Cairn — <host>".** An Internet password for the host risked landing on another app's item and prompting for keychain access on every refresh.
- **Prompt when adding on a 401 error**, then retry with the same address; "Credentials…" on a subscription for later, followed by a refresh.

## Risks / Trade-offs

- [The app is ad hoc signed: after each update, macOS asks once per site to allow access to the keychain item] → this is what keeps the password reserved for Cairn; an item open to all apps would avoid the prompt but expose the password.
- [A site over http sends the credentials in clear] → that is the site's choice; the alert text says so.
- [A redirect to another host would send the credentials to that site] → a request delegate removes the header when the host changes.
