# Tasks

## 1. Selection of the articles to load

- [x] 1.1 Extend `Library.articlesAwaitingFullContent` to return recent excerpt articles of subscriptions not set to load full texts, excluding audio, YouTube and non-http links, and verify `swift test` passes
- [x] 1.2 Cover it in `ArticleExtractorTests`: an excerpt is selected, a long article and an article older than 7 days are not, a failed attempt is not selected again; give the unflagged subscription of the existing selection test a full-length article, and verify the suite passes

## 2. Verification

- [x] 2.1 Run the `cairn-check` skill (CairnCore tests and Xcode build) and verify it reports 170 tests passing and `BUILD SUCCEEDED`

## Workflow follow-up

- Archive the change, which merges the requirement into `openspec/specs/full-article`.
- Check in Cairn Dev that a feed giving excerpts shows full texts after a refresh (not done when this change was written).
