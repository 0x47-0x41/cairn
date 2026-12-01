# Proposal

## Why

To send an article to someone or pass it to another app (Notes, Messages, Mail), you currently have to open it in the browser and then share it from there. The system Share button should be available directly in Cairn.

## What Changes

- "Share" action on an article, in the reading pane toolbar and in its context menu. It opens the system share sheet with the article's title and link.
- The corresponding greyed-out button joins the reading buttons displayed when the pane has no article.
- Mac, iPhone and iPad.
- No share extension: you cannot subscribe to or keep a page from Safari.

## Capabilities

### New Capabilities

- `sharing`: share a Cairn article to other apps.

### Modified Capabilities

- `article-reading`: the list of greyed-out buttons of the pane without an article includes "Share".

## Impact

- `App/ArticleDetailView.swift`: `ShareLink` in the toolbar, and a greyed-out button in `DisabledReaderToolbar`.
- Article context menu (`ArticleMenuItems`).
- No new target or dependency, and no data change.
