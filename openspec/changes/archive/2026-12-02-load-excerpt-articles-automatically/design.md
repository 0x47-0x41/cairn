# Design

## Context

Full texts are already loaded after each refresh by `AppState.loadNewFullContent`, which takes its work list from `Library.articlesAwaitingFullContent`: articles of subscriptions set to "Always load full articles", published since the option was turned on, never attempted (`fullContentFetchedAt == nil`). `Library.isExcerpt` already tells whether the feed content is a short excerpt (under `excerptLength` = 500 characters of text); the summaries use it. See proposal.md for motivation.

## Goals / Non-Goals

**Goals:**
- Reuse the existing loader, its 3 downloads at a time, and its "one attempt" bookkeeping.

**Non-Goals:**
- A user setting for the behavior, its threshold or its window.
- Changing the "Full article" action.

## Decisions

- **Extend the work-list query, not the loader.** `articlesAwaitingFullContent` now also returns excerpt articles of subscriptions that do not load full texts. The loader, the queue and `recordFullContent` are untouched, so a failure sets `fullContentFetchedAt` and is not retried, as before.
- **Reuse `isExcerpt` and its 500-character threshold** rather than a second definition of "short": the list's summary and this feature then agree on what an excerpt is. A short article that is genuinely complete costs one download and, if extraction fails or is not better, keeps the feed content.
- **7-day window for excerpt articles only.** The first refresh after the update would otherwise download the whole backlog of every excerpt feed. Subscriptions set to always load keep their own cutoff (the date the option was turned on), with no window: their rule predates this change.
- **Exclude videos, podcasts and links that are not http(s).** Their pages hold no article text, so extraction would fail and cost a download each.
- **Alternative: turn "Always load full articles" on by default.** Rejected: it would download the page of every article of every feed, including those that are already complete.

## Risks / Trade-offs

- [A burst of downloads on the first refresh after the update] → the 7-day window and the existing 3-at-a-time limit.
- [An excerpt longer than 500 characters is not detected] → the manual "Full article" action; the threshold is shared with `isExcerpt`, so changing it later is one place.
- [The articles list is fetched in full to select the pending ones] → the predicate on `fullContentFetchedAt` narrows it in the store; the rest is filtered in memory, as the per-feed rule was.
