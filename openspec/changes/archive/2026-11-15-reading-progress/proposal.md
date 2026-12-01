# Proposal

## Why

In a long article, nothing shows where you are: the macOS scroll bar is hidden unless you scroll. A progress bar gives the remaining length at a glance.

## What Changes

- A thin progress bar under the article header, above the summary, that follows the scrolling: empty at the top of the article, full at the bottom.
- Absent when the article fits entirely in the pane.
- Nothing is remembered: on reopening the article, reading starts at the top, as today.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `article-reading`: reading progress bar in the reading pane.

## Impact

- `App/HTMLView.swift`: reading of the `WebView` scroll geometry.
- `App/ArticleDetailView.swift`: display of the bar on the separator under the header.
- No model change, no additional JavaScript.
