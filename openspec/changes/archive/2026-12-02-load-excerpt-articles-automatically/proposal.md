# Proposal

## Why

Many feeds only provide the first lines of an article. Reading them meant opening each one and choosing "Full article", and the automatic load existed only as a per-subscription option the user had to know about and turn on. The reader should simply show the full text when the feed does not.

This change was implemented before being specified; it records the behavior and its decisions.

## What Changes

- After each refresh, the full text is fetched for articles of any subscription whose feed content is only an excerpt (under 500 characters of text), without user action.
- Only recent articles qualify (published in the last 7 days) and only web articles: no audio episode, no YouTube video, and an http or https link.
- An article is attempted once. A failure leaves the feed content in place and is not retried automatically; the manual "Full article" action remains the way to retry, and to load older articles or articles whose feed gives a long but truncated text.
- Subscriptions set to "Always load full articles" keep their existing rule (every article published since the option was turned on).

## Capabilities

### New Capabilities

### Modified Capabilities
- `full-article`: addition of an "Automatic full article for excerpts" requirement.

## Impact

- `CairnCore/Sources/CairnCore/Library.swift`: `Library.articlesAwaitingFullContent(context:now:)` selects the articles; it reuses `Library.isExcerpt`. The loader in `App/AppState.swift` (`loadNewFullContent`, already run after each refresh) is unchanged.
- `CairnCore/Tests/CairnCoreTests/ArticleExtractorTests.swift`: a new test for the excerpt rule; the existing selection test now gives the unflagged subscription a full-length article.
- No dependency added, no data model change.
- Out of scope: a setting to turn the behavior off, a configurable threshold or window, retrying failures.
