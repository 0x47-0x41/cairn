# Design

## Context

The list row is in `ContentView` (source, then relative date on the right); the header is in `ArticleDetailView`. `Library.readableContent` already gives the full text or, failing that, the feed's. See proposal.md for the motivation.

## Goals / Non-Goals

**Goals:**
- A pure computation in CairnCore, testable, light enough to be called on every row render.

**Non-Goals:**
- Adjustable reading speed, caching, estimation specific to scripts without spaces.

## Decisions

- **Text source**: `Library.readableContent`, like the summaries, so the time follows the full text when it is loaded.
- **Single-pass counting**: `Library.readingMinutes` walks the UTF-8 bytes of the HTML, ignores what is between `<` and `>` and counts word starts, without allocation. Alternative rejected: `plainText(...)` (regex and sixteen entity replacements over the whole HTML), tried first and which made the app very slow, the list calling it for every row on every render.
- **230 words per minute**, rounded to the nearest minute, at least 1; `nil` without a word, to show nothing.
- **Placement in the list**: on the left, after the source, with the `timer` icon (2 pt gap), and the relative date alone on the right: on the right, the two numbers ("14 min" and "1 hour ago") were confused. The duration has a higher display priority than the source, which is truncated first.
- **Header**: suffix of the "source · date" text, label `"%lld min read"` in `Localizable.xcstrings`.

## Risks / Trade-offs

- [An entity like `&nbsp;` counts as part of a word] → negligible difference at the minute scale, noted in a comment (`shortcut:`).
- [The computation is redone on every row render] → a linear pass without allocation; to cache on the article if the list slows down again.
- [Scripts without spaces] → a Chinese or Japanese article is heavily underestimated; out of scope.
