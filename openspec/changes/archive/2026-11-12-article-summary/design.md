# Design

## Context

See proposal.md (Why) and `specs/article-summary/spec.md`. Current state, observed in the code:

- `Summarizer` (CairnCore) has two implementations, `AppleSummarizer` (FoundationModels, one `LanguageModelSession` per call) and `OllamaSummarizer` (`POST /api/generate`, 300 s timeout). Their errors are already messages in French (`CairnError.summarizerUnavailable`, server unreachable, model missing).
- `DigestSettings.summarizer()` (App) returns the chosen engine and its displayed name ("Apple" or "Ollama (model)"). The settings have an "AI engine" section distinct from the "Daily digest" section.
- `Library.digestPrompt(for:)` bounds the prompt to 6,000 characters (`digestPromptBudget`) to fit in the 4,096 tokens of Apple's model, and `Library.plainText(_:)` extracts the text of an HTML content.
- `AppState.makeDigest` carries the generation state of the daily digest (`isDigesting`) and its error message (`message`, displayed as an alert).
- `ArticleDetailView` displays the header (title, source, date), a `Divider`, then `HTMLView` (or "No content"), and its toolbar (`KeepButton`, "Mark as unread", "Open in browser").
- `DigestView.markdownLine(_:)` (private) renders the Markdown of a summary line by line (bold subheadings, inline Markdown).
- `Library.ingest` never rewrites an already-known article: its content does not change after its first ingestion.

## Goals / Non-Goals

**Goals:**
- Reuse the engines, the settings and the Markdown rendering of the daily digest; no new dependency.
- A generation that survives switching articles and does not block reading.

**Non-Goals:**
- Downloading the article's page, summarizing several articles, summarizing automatically, searching in summaries.
- Cancelling a generation in progress.

## Decisions

**Summary stored on `Article`.** Three optional properties: `summary: String?`, `summaryDate: Date?`, `summaryEngine: String?`. Optional properties with a default are a lightweight migration that SwiftData does by itself, and remain compatible with the CloudKit schema (rules at the top of `Models.swift`). The summary follows the article without any code: purge and deletion take it along, a kept article keeps it. Since `ingest` does not rewrite the content, the summary cannot become stale.
Alternative rejected: a `@Model ArticleSummary` linked to the article. It would need a relationship, a delete rule and one more query for a single text.

**Prompt in CairnCore.** `Library.articleSummaryPrompt(for:)`: instructions (summarize in French, in Markdown, in a few sentences or bullets, stay factual, invent nothing), the title, then the plain text of the content (`plainText`) cut so that the prompt does not exceed `digestPromptBudget`. `Library.isExcerpt(_:)` is true when this plain text is under 500 characters: the box then displays "Summary of the excerpt provided by the feed". Both functions are pure and tested without an engine.

**Generation state in `AppState`.** `summarizing: Set<PersistentIdentifier>` and `summaryErrors: [PersistentIdentifier: String]`, not persisted, and `func summarize(_ article: Article) async`. The method refuses an article already in progress, clears its error, calls `DigestSettings.summarizer()` then the engine, and writes `summary`, `summaryDate` and `summaryEngine` to the article only on success: a failure keeps the previous summary and fills `summaryErrors`. The view launches the method in a `Task` detached from its lifecycle (not `.task`), so that switching articles does not cancel the generation; the result goes to the original article, found by its reference. Several articles can be summarized in parallel.
Alternative rejected: a local state in `ArticleDetailView`. It is lost when switching articles, and the result could no longer be attached.
Unlike the daily digest, the error is displayed in the box and not in an alert: it concerns a specific article and must stay visible when coming back to it.

**Interface.**
- Toolbar: a "Summarize" button (`text.append`, the daily digests' icon), after "Open in browser". It is disabled without content or during generation, and is named "Regenerate summary" when the article has one.
- Box: a `GroupBox` between the header and the content, displayed only if there is a summary, a generation or an error. It contains:
  - a header line "Summary · date · engine" with a borderless "Regenerate" button;
  - the text, rendered by the same code as the daily digests: `markdownLine` moves out of `DigestView` into a shared function, called without a search term;
  - a `ProgressView` during generation;
  - the error, if there is one;
  - the excerpt notice, when the feed's content is short.
- The box's height is bounded (internal scrolling beyond), so that the article's content stays visible.
- Settings: the "AI engine" section gets a section footer stating that this engine is used for daily digests and article summaries.

## Risks / Trade-offs

- [Long article and Apple's model limited to 4,096 tokens] → the text is cut to the budget. The summary then covers the beginning of the article, like the daily digest which cuts its excerpts. Acceptable for a first version.
- [Feed content reduced to an excerpt] → the summary adds almost nothing over the excerpt. The notice flags it, and downloading the page is out of scope.
- [Long generation with Ollama, up to 300 s] → progress stays visible, reading is not blocked and you can switch articles. There is no cancellation.
- [Apple Intelligence and parallel calls] → one session per call. A possible failure is displayed like the other errors.

## Migration Plan

Automatic lightweight SwiftData migration (three optional properties added to `Article`). No rollback to plan: an earlier version of the app ignores these columns.
