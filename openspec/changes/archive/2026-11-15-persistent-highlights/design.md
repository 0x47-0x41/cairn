# Design

## Context

`HTMLView` loads the article into a `WebPage` (feed JS disabled) and already runs the app script `highlightScript` in `.defaultClient` for search: it wraps occurrences in `<mark data-cairn>`, but only inside a single text node. "Highlight" (`QuoteAction`, `QuoteButtons`) appends the selection to `Article.note` via `Library.appendQuote`. The reader toolbar (`ReaderToolbar`) keeps the same layout in all states (one article, several, none), with `DisabledReadingButtons` for the states without a single article.

## Goals / Non-Goals

**Goals:**
- Highlighting derived from the note, recomputed at every note change.

**Non-Goals:**
- Storing anchors (position, before/after context): rejected, it would be a second source of truth and a migration.
- Telling two identical occurrences of a passage apart: we take the first.
- Floating button near the selection, text context menu (see the `highlight-to-note` archive).

## Decisions

- **Extraction in CairnCore**: `Library.quotes(in note: String) -> [String]` — each block of consecutive lines starting with `>` (optional space after) yields a passage, lines joined by a space. Pure and tested; it is the inverse of `appendQuote` (a round trip `appendQuote` → `quotes` returns the passage, whitespace normalized).
- **A second script, `.defaultClient` world**: `quoteScript` receives the list of passages. It removes its old marks (`mark[data-cairn-quote]`), walks the text nodes, builds a single folded text (case, accents like search, without any whitespace: the line breaks of the selection between two blocks do not exist in text nodes) with, for each folded character, its node and offset, then looks for each folded passage. For the range found, it wraps the piece of each text node crossed in its own `<mark>`: `surroundContents` fails on a range that cuts through elements. No scrolling, unlike search.
- **Distinct attribute**: `data-cairn-quote` (own color, e.g. pale blue, adapted to dark mode) so that the search cleanup (`mark[data-cairn]`) does not touch quotes, and vice versa. Fixed order at each pass: remove quotes, highlight search, put quotes back. Search only looks inside one text node and quote marks cut it: without this order, "pseudo-standard web" was no longer found when "web" begins a quote (seen in Cairn Dev). Scrolling to the search only happens when the search changes.
- **Feeding**: `HTMLView` gains `var quotes: [String] = []`; `ArticleDetailView` passes `Library.quotes(in: article.note)`. The scripts run after loading and on `.onChange` of the search or the quotes — thus at every keystroke in the note when the quotes change; the cost is one DOM walk, negligible for an article.
- **Toolbar button**: `QuoteButtons` takes a label with the `highlighter` symbol and `.help`, to serve in the Edit menu and in `ReaderToolbar` (the cairn menu becomes a toolbar `Menu`). Placed in the reading group of `ArticleDetailView`, after "Summarize"; `DisabledReadingButtons` receives the same grayed-out button so the layout does not move. ⇧⌘H shortcut only on the menu command, to avoid declaring it twice.
- **Hint**: a secondary `Text` overlaid on the `TextEditor` of `KeptEditor` when `article.note.isEmpty`, without intercepting clicks (`allowsHitTesting(false)`). `TextEditor` has no `prompt`.

## Risks / Trade-offs

- [A short passage repeated in the article is highlighted at its first occurrence, maybe not the quoted one] → Accepted; quotes are usually long enough to be unique.
- [A hand-edited quote no longer matches] → It is simply not highlighted.
- [The article text changes (switch from the feed to the full article)] → The script runs at each load; a passage absent from the new version is not highlighted.
- [Comparing without whitespace can make "for mat" match "format"] → Negligible for a passage of a few words.
- [A change of the search and of the note at the same instant can interleave the three passes] → At worst, the search is not highlighted until the next change.
