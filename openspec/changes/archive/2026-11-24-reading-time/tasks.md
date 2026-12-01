# Tasks

## 1. Computation in CairnCore

- [x] 1.1 Add `Library.readingMinutes(_:)` (230 words per minute, minimum 1, `nil` without text, a single pass over the bytes); verify with a test: empty text, short text, 2,300 words give 10 minutes (`swift test`)

## 2. Display

- [x] 2.1 Show "· N min read" in the `ArticleDetailView` header and add "%lld min read" (fr: "%lld min de lecture") to `Localizable.xcstrings`; verify that the build passes
- [x] 2.2 Show the `timer` icon and "N min" after the source in the `ContentView` row, the relative date staying alone on the right; verify in Cairn Dev with `cairn-run`: consistent duration between the list and the header, nothing for an article without text, smooth list
