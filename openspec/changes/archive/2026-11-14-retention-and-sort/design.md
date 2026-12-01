# Design

## Context

`Retention.days` (30) in `CairnCore` sets the purge (`Library.purge`, at launch) and the maximum age at import (`Library.ingest`). The displayed list (`ContentView.visibleArticles`) follows the order of the queries: publication descending, or keep date descending for a cairn. See proposal.md.

## Goals / Non-Goals

**Goals:** two simple settings, without touching the `Library` signatures.

**Non-Goals:** "Never purge" (the database would grow endlessly); sorting by source or by title; a per-view order.

## Decisions

- **`Retention.days` reads `UserDefaults` (key `articleRetentionDays`, 30 by default).** `ingest` and `purge` already use it: nothing else changes, and the tests keep 30 days. Alternative rejected: passing the duration as a parameter of `refreshAll`, `ingest` and `purge`, more diff for the same result.
- **Settings: "Retain unkept articles" `Picker`** in the Subscriptions section (values 7, 14, 30, 60, 90, 180, 365). The section footer reminds that kept articles are never deleted.
- **Order: `oldestFirst` key**, `Picker` in the View menu; `visibleArticles` is reversed when it is true, which covers cairns (keep date) as well as feeds (publication date). The next unread follows the displayed order.
- **Backup:** both keys join `BackupSettings.settingKeys`.

## Risks / Trade-offs

- [Shortening the duration deletes articles at the next launch, without confirmation] → that is the purpose of the setting; the section footer says so.
