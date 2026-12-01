# Proposal

## Why

The daily digest gives an overview of the day. But faced with a long article, you still have to read all of it to know whether it is worth it. Cairn already knows how to have a local AI (Apple Intelligence or Ollama) summarize text: it can do the same for the article being read, on demand.

## What Changes

- A "Summarize" button in the article toolbar has the displayed article summarized, with the engine chosen in the daily digest settings.
- The summary is displayed in a box at the top of the article, with its date and the engine used. The box shows progress during generation and a message in case of failure. A "Regenerate" button redoes the summary.
- The source is the content provided by the feed. When this content is short (a simple excerpt), the box says so ("Summary of the excerpt provided by the feed").
- The summary is kept with the article: coming back to the article does not rerun the AI. It follows the article: kept with it in a cairn, deleted with it on purge.
- Out of scope: searching in these summaries, summarizing several selected articles, summarizing automatically, fetching the full page from the site.

## Capabilities

### New Capabilities
- `article-summary`: on-demand summary of an article by the local AI, its display in the reading pane and its retention with the article.

### Modified Capabilities
_None._ The engine and its settings stay those of `daily-digest`, with no requirement change. The display of an article (`article-reading`) does not change: the box is added above the content.

## Impact

- `CairnCore`: an optional field on `Article` (summary text, date and engine), a lightweight addition with no manual migration; a function that builds an article's prompt (plain text of the content, bounded for Apple's model), tested without UI.
- App: "Summarize" button and summary box in `ArticleDetailView`, reusing `DigestSettings.summarizer()`.
- No new dependency.
