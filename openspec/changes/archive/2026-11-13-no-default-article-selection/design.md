# Design

## Context

In `App/ContentView.swift`, two places choose the first article:
- `displayedArticleID` returns the entry's remembered article if it is still in its articles, otherwise `visibleArticles.first`.
- `settleArticle()`, called at launch and at each entry change, replaces a remembered article that is no longer visible with the first visible one, and writes it into the memory.

The pane without an article already displays `ContentUnavailableView("No article selected")` with `DisabledReaderToolbar`. Digests go through `displayedDigest`, which is not concerned.

## Goals / Non-Goals

**Goals:**
- No more article chosen in place of the user, keeping the per-entry memory as is.

**Non-Goals:**
- Changing the default selection of daily digests (the most recent one stays displayed).
- Changing the format or persistence of `SelectionMemory`.

## Decisions

- **`displayedArticleID` returns `nil` without a remembered article** instead of `visibleArticles.first`. The pane then falls into its existing "No article selected" branch. No new view.
- **`settleArticle()` clears the memory instead of replacing it**: when an entry is opened, a remembered article that is no longer visible is forgotten (`nil`) rather than replaced by the first one. Rejected alternative: keeping the memory and only hiding the article; an article still present but filtered ("Unread") would then be displayed without being in the list, which `settleArticle` precisely avoided. The rule "not done while reading" remains: we only act when an entry is opened.
- **View of several subscriptions**: `multiFeedArticle` follows the same `displayedArticleID`, hence no default article either, without dedicated code.

## Risks / Trade-offs

- [Keyboard: without a selection, ↓ in the list must select the first article] → native `List` behavior; to check by hand.
- [A filtered remembered article is forgotten and not found again when the filter is removed] → same behavior as today, where it was replaced by the first one.
