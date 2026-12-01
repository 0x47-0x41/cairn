# Design

## Context

Kept articles are in SwiftData; `AppState` saves the main context (`save()` and autosave). A cairn's view is the `SidebarItem.cairn` entry, the displayed article is that of `SelectionMemory.articles`. See proposal.md.

## Goals / Non-Goals

**Goals:** find a kept article from Spotlight and open it in Cairn.

**Non-Goals:** indexing unkept articles or the full text; activation setting; incremental update.

## Decisions

- **Full reindex, after each save, only if the kept articles changed.** We listen to `ModelContext.didSave`, wait 2 s (saves arrive in bursts), compute a fingerprint of the indexed fields and replace the whole index if it changed. A few hundred articles: simple and with no state to synchronize. Rejected alternative: tracking each keep, removal, note and tag, at the risk of forgetting one.
- **Spotlight identifier = the article's link.** It survives a restore (unlike the SwiftData identifier) and is enough to find the kept article.
- **Opening through the app delegate (`application(_:continue:)`)**, which passes the link to `AppState`; `ContentView` selects the cairn and the article, like opening a digest from a notification. SwiftUI's `onContinueUserActivity` is not called for a `Window` scene.

## Risks / Trade-offs

- [Two kept articles with the same link] → a single result; rare (two subscriptions to the same site).
- [Cairn Dev and Cairn each have their own index] → normal, different app identifiers.
