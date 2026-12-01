# Tasks

## 1. Model and prompt in CairnCore

- [x] 1.1 Add the optional properties `summary`, `summaryDate`, `summaryEngine` to `Article`; verify that the app opens on the existing store (lightweight migration) with its articles intact (same number of articles in the store before and after)
- [x] 1.2 Add `Library.articleSummaryPrompt(for:)` (instructions, title, plain text cut to the 6,000-character budget) and `Library.isExcerpt(_:)` (plain text of fewer than 500 characters); verify with tests: the prompt contains the title and the text without HTML tags, does not exceed the budget for a very long content, and `isExcerpt` is true for a short excerpt and false for a long article

## 2. Generation

- [x] 2.1 Add `summarizing`, `summaryErrors` and `summarize(_:)` to `AppState` (refused if already in progress, written to the article only on success, error kept otherwise); verify with a test using a fake `Summarizer` if `AppState` is testable, otherwise in the app at task 3.2

## 3. Interface

- [x] 3.1 Move `markdownLine` out of `DigestView` into a shared function, without changing the rendering of daily digests; verify in the app that a daily digest displays as before (subheadings and bullets)
- [x] 3.2 Add the "Summarize" / "Regenerate summary" button to the `ArticleDetailView` toolbar and the summary box (header date · engine, Regenerate, progress, error, excerpt notice, bounded height); verify in the app with Ollama: an article is summarized, switching articles during generation then coming back shows the summary on the right article, the button is disabled on an article without content, and the position of the list buttons does not move between an article, a multiple selection and a daily digest
- [x] 3.3 Verify in the app the failure and the retention: with a wrong Ollama address, "Regenerate" displays the error in the box and keeps the previous summary; after relaunching the app, the article's summary is displayed without a new call (wrong Ollama address still in place, no error)
- [x] 3.4 Add the footer of the "AI engine" settings section (engine used for daily digests and article summaries); verify in the settings window

## 4. Integration

- [x] 4.1 Run `swift test` and build the app; verify that everything passes, then put the original Ollama address back and remove the article summaries created for the tests

## 5. Feedback

- [x] 5.1 Delete and hide an article's summary (hiding kept from one article to the next); verified in the app: hiding reduces the box to its header and stays active on the next article, deleting erases the summary from the store and brings back "Summarize"
- [x] 5.2 Display Markdown lists as bullets (indented per level) in article and daily summaries; verified in the app on an Apple Intelligence summary
- [x] 5.3 Test with Apple Intelligence; verified: summary produced, engine "Apple" displayed

## Workflow follow-up

- Archive the change once validated (`/opsx:archive`).
