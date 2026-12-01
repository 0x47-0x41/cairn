# Proposal

## Why

Some subscriptions publish rarely but matter (a friend's blog, security announcements, a version release). We want to know without opening Cairn, without being disturbed by chatty feeds.

## What Changes

- "Notify of new articles" in the context menu of subscriptions (one or several), off by default.
- After a refresh, each notified subscription that received articles posts a notification: the subscription's name, and the article's title or the number of articles. A click opens the subscription.
- Nothing is notified when a subscription is added (its articles are not "new").
- The setting is part of the backup.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `feed-fetching`: notification of new articles per subscription.
- `backup`: the notification setting is backed up and restored.

## Impact

- `CairnCore`: `Feed.notifiesNewArticles` (default `false`, CloudKit-compatible), `Library.refreshAll` returns the added articles per subscription, `Backup.FeedEntry.notifiesNewArticles` (optional to read old backups).
- `App/SidebarView.swift` (menu), `App/AppState.swift` (notifications after refresh), `App/DigestNotifications.swift` (content and click), `App/ContentView.swift` (opening the subscription).
