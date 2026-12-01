# Proposal

## Why

The three reading pane toolbars (one article, a selection, no article) were merged into one, so they can no longer get out of sync. This merge changes two visible behaviors, to be recorded in the spec: one contradicts it (Share active with a single article checked), the other completes it (the Mark button of a single article toggles).

## What Changes

- When exactly one article is selected in selection mode, "Share" is active and shares that article. With several articles, it stays grayed out.
- For a single displayed article, the "Mark" button toggles as for a selection: "Mark as read" if the article is unread, otherwise "Mark as unread". Before, it always offered "Mark as unread".

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `article-reading`: "Pane toolbar without an article" (Share active with a single article selected) and "Read / unread state" (set a displayed article back to read from the toolbar).

## Impact

- `App/ArticleDetailView.swift`: a single `ReaderToolbar` component for the three pane states.
- Delivered in the same commit, with no effect on the requirements: the native highlight of checked rows in selection mode, the unread dot and article links in the accent color, article code in the system monospaced font, and the removal of the list rebuild on every article arrival (the height bug it worked around no longer reproduces).
- No impact on `CairnCore` or the data.
