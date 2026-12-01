# Design

## Context

`FeedParser` turns the FeedKit feed into `ParsedItem`; `Library.ingest` creates the `Article`s. The reader (`ArticleDetailView`) displays a native header then the content in a `WebPage` without JavaScript, whose CSP only allows images. See proposal.md.

## Goals / Non-Goals

**Goals:** listen to an episode in Cairn, with the system controls.

**Non-Goals:** background playback from one article to the next, queue, resuming at the last position, playback speed, offline download, video; audio of password-protected feeds.

## Decisions

- **`AVPlayerView` (AVKit) in `inline` style, in the native header.** The system controls, without touching the page's CSP. Rejected alternative: an `<audio>` tag in the page, which required opening the CSP to media.
- **First audio kept**: type `audio/*`, or, without a type, a common audio extension (mp3, m4a, aac, ogg, opus, wav).
- **Episode identifier: id, else link, else audio address**, so as not to discard episodes without a link.
- **Playback stops when the article changes**: the player belongs to the article's view.

## Risks / Trade-offs

- [Articles already imported] → they do not have the audio (import never modifies an existing article); following episodes do.
