# Design

## Context

- The content is rendered by `HTMLView` with fixed CSS (`font-size: 15px`). The page is reloaded by `.task(id: html)`.
- The header of `ArticleDetailView` uses `.title2.bold()` for the title and the default font for the source line; the header icon (`SourceIcon` without a fixed size) follows the size of the text it accompanies.
- The list rows (`ArticleListView`) display `SourceIcon(side: SourceIcon.articleRowSide)`.
- macOS does not apply Dynamic Type to SwiftUI text fonts: `.dynamicTypeSize` is not enough to enlarge the header.

## Goals / Non-Goals

**Goals:** a single scale value for the whole reading pane; native menu commands with shortcuts and disabled state at the limits.

**Non-Goals:**
- Text size of the article list or the sidebar.
- Size of the note and tag editor (they keep the system size).
- Settings window.

## Decisions

### One scale stored in `@AppStorage`
`@AppStorage("articleTextScale")` (Double, default 1.0) and `@AppStorage("showListIcons")` (Bool, default true), read by the commands and by the views. `@AppStorage` is observed everywhere it is read: the change from the menu updates the views without extra shared state.
- *Alternative: `AppState` property.* Rejected: it would have to be persisted by hand; `@AppStorage` already does it.

### Bounded regular steps
Steps of 0.1 between 0.8 and 2.0 (that is 12 px to 30 px for the content), rounded to the tenth: ⌘+ then ⌘− returns exactly to the starting size and the limits are reached exactly. The commands are disabled at the limits, "Actual Size" at 1.0.
- *Alternative: multiplicative steps (×1.1).* Rejected: going up and down does not pass through the same values, and the limits do not land exactly.

### Applying the scale
- **Content**: the CSS base size becomes `15 × scale` px; the loading task's identifier includes the scale to reload the page when it changes.
- **Header**: explicit system fonts multiplied by the scale (title 17 pt × scale bold, source line 13 pt × scale), the sizes of `.title2` and `.body` on macOS. The header icon follows the font, so the scale.
- *Alternative: WebView zoom (`pageZoom`).* Rejected: it does not cover the SwiftUI header, and two different mechanisms risk not growing at the same pace.

### List icons
The row only inserts `SourceIcon` if `showListIcons` is true. The unread dot stays at the start of the row.

## Risks / Trade-offs

- [Reloading the page at each step puts the article's scroll back at the top] → Acceptable for an occasional setting; to revisit with a CSS update without reload if it is annoying.
- [The base sizes 17 pt and 13 pt reproduce the current macOS styles; if the system changes them, the header at scale 1 differs slightly] → Minimal gap, no functional effect.

## Migration Plan

None: with no saved preference, scale 1.0 and icons displayed, i.e. the current behavior.
