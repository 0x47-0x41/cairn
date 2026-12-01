# Proposal

## Why

With dozens of articles a day, skimming the list takes time. A daily digest written by an AI, ready every day at a chosen time, gives the essentials of what is new at a glance, without leaving Cairn and without sending the articles to a remote service.

## What Changes

- New daily digest: every day, at an adjustable time (8 am by default), Cairn refreshes the subscriptions then has a local AI summarize the articles published in the previous 24 hours.
- Two engines to choose from, both local: Apple Foundation Models (on device, default) or Ollama (local server, adjustable URL and model).
- Catch-up: if the app was closed at the scheduled time, the digest is produced at the next launch. No background process while the app is closed.
- New "Daily digests" entry in the sidebar: the list of digests, newest to oldest; each digest shows its text and the links to the summarized articles.
- "Generate Digest Now" command to run it again by hand (after a failure, for example).
- Retention: digests older than N days are deleted; N is 7 by default and adjustable.
- New Settings window (⌘,) for the time, the engine, Ollama and the retention period.

## Capabilities

### New Capabilities
- `daily-digest`: scheduled production of the daily digest by a local AI, engine choice, display, manual regeneration and retention of digests.

### Modified Capabilities
_None._ The purge of articles (30 days) and the refresh do not change; the digest reuses the existing refresh.

## Impact

- `CairnCore`: new SwiftData model `Digest` (added to the `ModelContainer`), selection of the day's articles, prompt construction, digest purge, engine protocol with Apple (`FoundationModels` framework) and Ollama (`URLSession`, HTTP API `/api/generate`) implementations. No new dependency.
- App: scheduling in `AppState`, `Settings` scene, `SidebarItem.digests` entry and digest view, menu command.
- Network: HTTP calls to `localhost` for Ollama (`network.client` entitlement already present; local-network ATS exception to be checked).
- Settings stored per Mac (`UserDefaults`), like the text size.
