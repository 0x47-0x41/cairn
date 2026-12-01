# Proposal

## Why

Before opening an article, you do not know whether it reads in one minute or a quarter of an hour: you have to skim it to decide whether to read it now or keep it for later. An estimated duration, visible in the list and in the header, helps sort at a glance.

## What Changes

- The article header shows, after the source and the date, the estimated reading time ("· 14 min read").
- Each list row shows, next to the source name, a stopwatch icon and the duration ("14 min"); the relative date stays alone on the right, so that the two numbers are not confused.
- The duration is computed from the article's readable text (full text if loaded, otherwise the feed content), at 230 words per minute, rounded to the minute, at least 1 minute. An article without text shows nothing.
- Label localized in French and English.

## Capabilities

### New Capabilities

### Modified Capabilities
- `article-reading`: addition of an "Estimated reading time" requirement.

## Impact

- `CairnCore/Sources/CairnCore/Library.swift`: `Library.readingMinutes(_:)`, a single pass over the HTML bytes, without allocation; it is called on every row render.
- `App/ContentView.swift` (list row), `App/ArticleDetailView.swift` (header), `App/Localizable.xcstrings` ("%lld min read").
- `CairnCore/Tests/CairnCoreTests/DigestTests.swift`: a test of the computation.
- No dependency added, no data model change.
- Out of scope: adjustable reading speed, estimation specific to scripts without spaces (Chinese, Japanese), caching of the result.
