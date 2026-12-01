# Design

## Context

- Search (`Library.search`) filters with `localizedStandardContains` on the title, the raw HTML content, the note and the tag names. The searched text lives in `ContentView` (`searchText`) and is not passed to the reading pane.
- The content is rendered by `HTMLView` (`WebPage`) with `allowsContentJavaScript = false`. The WebKit documentation confirms that this setting blocks the content's scripts, not those the application runs via `callJavaScript`.
- List rows display the title (2 lines max) then a source/date line.

## Goals / Non-Goals

**Goals:** same matching rule everywhere; excerpts computed in Swift and tested; no article script re-enabled.

**Non-Goals:**
- Navigation between occurrences (⌘G).
- Highlighting in the note and tag editor.
- Searching in the rendered text rather than the raw HTML (current behavior unchanged).

## Decisions

### Matching: `range(of:options: [.caseInsensitive, .diacriticInsensitive])`
Used to find occurrences in the title and for the excerpt. It is the same rule as `localizedStandardContains` for the texts concerned, and it gives the positions, which `localizedStandardContains` does not.

### Excerpt: `Library.snippet(for:in:)` in CairnCore
If the title contains the term, no excerpt. Otherwise, first occurrence in the note, then the tags, then the content reduced to text (tags removed, common entities decoded, whitespace normalized). Returns ~40 characters before and ~80 after, cut on a space, with "…" at the cuts. Tested in `LibraryTests` (title, note, tag, HTML content, accents, cut).
- *Alternative: rendered text via `NSAttributedString(html:)`.* Rejected: slow, on the main thread, called for each row at each keystroke.

### Highlighting in SwiftUI: `AttributedString`
The row title, the excerpt and the article title get a yellow background on each occurrence (`Color.yellow.opacity(0.45)`, text unchanged), also readable on a selected blue row.

### Content highlighting: application script
After each load, and when the term changes, `HTMLView` calls `callJavaScript` with the term as an argument. The script removes the previous `<mark>` elements, walks the text nodes (`TreeWalker`), compares a folded version (`normalize('NFD')`, diacritics removed, lowercase) while keeping the position mapping with the original text, wraps each occurrence in `<mark>`, then scrolls the first one to the center. The page CSS styles `mark` like the SwiftUI highlighting.
- *Alternative: inserting the `<mark>` elements into the HTML on the Swift side.* Rejected: a word split by a tag or written as an entity (`&eacute;`) would not be found, and modifying the HTML outside text nodes risks breaking attributes.
- *Alternative: WebKit's `find`.* Rejected: only highlights the current occurrence.

### Passing the term
`ContentView` passes `searchText` to `ArticleDetailView`, then to `HTMLView`. An empty term removes the highlights without reloading the page.

## Risks / Trade-offs

- [Search covers the raw HTML: an article can be found through a word present only in the markup, with nothing to highlight] → Existing search behavior; the excerpt will then be empty, the row stays as today.
- [The script modifies the DOM at each keystroke] → Negligible cost for one article; old `<mark>` elements are removed before each pass.
- [Entity decoding in the excerpt only covers the most common ones] → An excerpt may show a rare entity as is; no effect on matching.
