# Design

## Context

`ArticleListView` displays the filtered list (`visibleArticles`) with a selection bound to `ContentView`: setting a single selection remembers the article and marks it read. See proposal.md.

## Goals / Non-Goals

**Goals:** a single keyboard gesture, with no conflict with typing.

**Non-Goals:** moving on to the next subscription when the list has no more unread (NetNewsWire); j/k shortcuts (the arrows exist); a menu command (a key without a modifier in a menu would steal typing in notes and search).

## Decisions

- **`Library.nextUnread(after:in:)`** in `CairnCore`: first unread after the current index, then from the start, excluding the current article; tested.
- **`.onKeyPress(keys: [.space, "n"])` on the `List`**: only applies when the list has focus, so neither in the article (WebKit scrolls) nor in a field. Ignored in selection mode. It sets the selection through the same `Binding` as a click, hence the read marking and the per-entry memory.
- **Scrolling**: `ScrollViewReader` around the `List`, `scrollTo(id)` to the opened article.
- **Nothing to read**: `NSSound.beep()`.

## Risks / Trade-offs

- [Does an article opened under the "Unread" filter disappear from the list?] → no: `settleArticle` does not remove the current article while reading (existing behavior).
