# Design

## Context

The reading pane had three separately written toolbars: that of an article (`ArticleDetailView`), that of a selection (`ArticleSelectionView`) and that of an empty pane (`DisabledReaderToolbar`). Adding a button to one without the others made the toolbar layout change. See proposal.md for the motivation.

## Goals / Non-Goals

**Goals:**
- A single definition of the reader buttons, in the same order for the three states.

**Non-Goals:**
- Changing the order or icons of the buttons.

## Decisions

- **`ReaderToolbar<Reading>`, generic over the reading buttons.** Full article and Summarize depend on the state of a single article (loading in progress, existing summary): `ArticleDetailView` passes them as a `@ViewBuilder`. For a selection or an empty pane, an initializer without this parameter puts in `DisabledReadingButtons` (the two buttons grayed out). `ReaderToolbar.empty` replaces `DisabledReaderToolbar`.
- **A single logic for Mark, whatever the number of articles**: "read" if at least one is unread, otherwise "unread". For a single article, this is what makes the button toggle. Rejected alternative: keeping an "always unread" special case for a single article, which did not allow setting it back to read.
- **Share follows the number of articles**: `ShareButton` for one article, grayed-out button otherwise. A single article checked in selection mode therefore has Share active. Rejected alternative: a parameter to gray out Share in selection mode, which would have kept a useless exception.
- **Open in browser goes through `OpenInBrowser.open`** in all three cases, grayed out when no article has a web link. The confirmations (`unkeepConfirmation`, `openConfirmation`) stay carried by each pane, since a toolbar cannot present them.

## Risks / Trade-offs

- [A single article's Mark button changes icon after a click] → this is Mail's behavior, and the tooltip indicates the action.
- [No automated UI testing] → manual verification in the app, see tasks.md.
