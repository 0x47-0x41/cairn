# Design

## Context

The reading pane for a multiple selection (`ArticleSelectionView`) displayed `DisabledReaderToolbar`, which greys out all the buttons. The selection actions were in `SelectionActions`, a floating capsule in a `safeAreaInset` under the article list. See proposal.md for the motivation.

## Goals / Non-Goals

**Goals:**
- Keep the same pane toolbar layout, whether it displays an article, a selection or no article.

**Non-Goals:**
- Changing the location of the search field, the Refresh button or the pane toolbar. These ideas were tried then abandoned: with the sidebar hidden, the search field disappeared and Refresh moved into the overflow menu.
- Changing the native behavior of ⇧-click in the list.

## Decisions

- **A toolbar specific to `ArticleSelectionView`, instead of `DisabledReaderToolbar`.** It reuses the six reading buttons in the same order. `KeepButton`, mark read/unread and open in the browser are active, and inactive with no article selected. The confirmations (`unkeepConfirmation`, `openConfirmation`) are carried by this pane. `DisabledReaderToolbar` remains used when no article is selected.
- **No Delete button in the toolbar.** Deletion only concerns articles without a subscription, a rare case; a button that only appears in that case would make the toolbar move. It stays in `ArticleMenuItems` (context menu) and `onDeleteCommand` (Delete key) of the list.
- **Removal of `SelectionActions` and its `safeAreaInset`.** Nothing covers the list anymore.

## Risks / Trade-offs

- [Deleting articles without a subscription no longer has a visible button] → context menu and Delete key, as for a single article.
- [No automated interface test] → manual verification on screenshots of the running app, see tasks.md.
