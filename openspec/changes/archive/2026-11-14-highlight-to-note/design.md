# Design

## Context

The reading pane displays the article in a SwiftUI `WebView`/`WebPage` (`App/HTMLView.swift`) with the feed's JavaScript disabled; the app already runs its own script in `.defaultClient` to highlight the searched term. The note is `Article.note` (free text, edited in `KeptEditor`, saved with no action). Keeping goes through `Library.keep(_:in:)`; `KeepButton` already applies the "one cairn: direct, several: menu" rule.

## Goals / Non-Goals

**Goals:**
- One gesture to send the selection into the note, by keyboard or mouse.

**Non-Goals:**
- Persistent highlighting, anchoring passages in the article, a highlight list separate from the note.
- Quoting from the multi-selection view or from the AI summary.

## Decisions

- **Read the selection with an app script**: `page.callJavaScript("return window.getSelection().toString()", contentWorld: .defaultClient)`, like `highlightScript`. The feed's JS stays disabled. Rejected alternative: copying through the clipboard (erases the user's).
- **Formatting in CairnCore**: `Library.appendQuote(_ passage: String, to note: String) -> String` — passage trimmed (spaces, blank lines at the edges), each line prefixed with `> `, blank line before if the note is not empty. Pure function, tested in `CairnCoreTests`; an empty passage returns the note unchanged.
- **Edit menu rather than Article menu**: the Article menu mirrors exactly the context menu of a list row (`article-reading` spec); "Highlight" acts on a text selection, like Copy, so it goes in `CommandGroup(after: .textEditing)` next to "Search". ⇧⌘H is not used in the app.
- **Link menu and reader through a `FocusedValue`**: `HTMLView` publishes (via `focusedSceneValue`) an async action that returns the current selection; `ArticleDetailView` wraps it with the displayed article and the cairns. No new global state in `AppState`.
- **Disabling**: knowing whether there is a selection takes a JS round trip. The Edit menu stays enabled as soon as an article is displayed; without a selection, the action does nothing (system beep). Disabling according to the selection is deferred, if `WebPage` exposes an observable selection state.
- **No text context menu (fallback applied)**: the only API, `webViewContextMenu` (SwiftUI WebKit), replaces the whole native menu — verified in Cairn Dev: Copy, Search and the link actions disappear. "Highlight" therefore stays in the Edit menu with ⇧⌘H.
- **Keep first**: one cairn → `Library.keep` in that cairn; several → submenu of cairns, and ⇧⌘H does nothing on an unkept article (no implicit choice of cairn).

## Risks / Trade-offs

- [No "Highlight" on right-click] → Accepted: the Edit menu and ⇧⌘H cover the gesture; to revisit if WebKit allows adding an item to the native menu.
- [The selected text loses its formatting (links, bold)] → Accepted: the note is free text.
- [A selection outside the article (SwiftUI title, summary) is not read] → Accepted: only the selection in the `WebView` counts.
