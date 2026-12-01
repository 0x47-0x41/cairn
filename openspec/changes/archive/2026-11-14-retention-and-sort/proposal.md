# Proposal

## Why

Unkept articles are deleted after 30 days, with no setting: too short for someone who reads in bursts, too long for someone who follows very active feeds. And the list is always sorted from newest to oldest, while some prefer reading in publication order.

## What Changes

- "Retain unkept articles" setting in the Subscriptions section: 7, 14 or 30 days, 2, 3 or 6 months, 1 year; 30 days by default (current behavior). It sets the purge at launch and the age beyond which a feed article is not imported.
- "Article Order" in the View menu: "Newest First" (default) or "Oldest First", for all article lists, kept between launches.
- Both settings are part of the backup.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `article-reading`: configurable purge duration; list order.
- `feed-fetching`: the maximum import age follows the setting.

## Impact

- `CairnCore`: `Retention.days` read from the preferences (key `articleRetentionDays`, 30 by default).
- `App/DigestViews.swift` (Settings), `App/CairnApp.swift` (menu), `App/ContentView.swift` (order), `App/Backups.swift` (backed-up keys).
