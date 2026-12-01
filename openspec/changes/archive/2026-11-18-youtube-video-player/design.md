# Design

## Context

An article's content is rendered by `HTMLView` in a `WebPage` where JavaScript is disabled, with a `default-src 'none'` CSP; the "Display an article" spec requires loading only images. A YouTube embed needs JavaScript and an `iframe`, which is incompatible with this page. `ArticleDetailView` already displays, below the header, a native player for podcast audio (`EpisodePlayer`) above the web view: this is the model to follow. See proposal.md for the motivation.

## Goals / Non-Goals

**Goals:**
- Watch a YouTube video without leaving Cairn, without weakening the isolation of feed content.

**Non-Goals:**
- Detecting YouTube's error 150/153 on the app side, handling Shorts, playlists, or other platforms.

## Decisions

- **Separate player, no iframe in the content.** A second `WebPage` (`VideoPlayer`), inserted like `EpisodePlayer`, loads the embed URL `https://www.youtube-nocookie.com/embed/<ID>`. The article's content, the CSP and the `dropsScriptsAndIframes` test do not change. Alternative rejected: injecting the iframe into the article's HTML, which would force enabling JavaScript for all feed content and opening the CSP.
- **Identifier extraction in CairnCore**: `Library.youtubeVideoID(in link: String?) -> String?`, a pure testable function. Accepts `youtube.com`/`www.`/`m.` with `/watch?v=ID` and `youtu.be/ID`; the identifier must match `[A-Za-z0-9_-]{11}`, which avoids injecting anything else into the embed URL. The rest (channel, playlist, Shorts) returns nil.
- **Isolation of the player's `WebPage`**: JavaScript enabled (necessary), non-persistent data store like `HTMLView`, and a `NavigationDeciding` that only allows the hosts `youtube-nocookie.com` and `youtube.com`; any clicked link opens in the browser, everything else is cancelled. Inline playback allowed, full screen left to the YouTube player.
- **Stop when another article is selected**: the view is recreated per article identifier (`.id(videoID)`), so the old `WebPage` is destroyed and playback stops, like `dismantleNSView` for audio.
- **Fallback without detection**: the embedding error occurs inside YouTube's iframe, out of the app's reach without the IFrame API. An "Open on YouTube" button is therefore always displayed below the player, in addition to the toolbar's "Open in browser" button.
- **The video stands in for content**: when `Library.displayedContent` is nil and there is a video, `ArticleDetailView` does not display `ContentUnavailableView` and the player is no longer capped in height (it keeps its 16/9 ratio over the pane width). With content, the 360 pt cap stays. `displayedContent` itself does not change: it also feeds quotes, progress and the summary, which have nothing to read in a video.
- **No setting**: "Open in browser" remains an explicit user action and does not replace the player.

## Risks / Trade-offs

- [YouTube refuses the embed without a referrer (error 153), observed in Cairn Dev] → the embed request sends `Referer: https://www.youtube-nocookie.com/`, which fixes the error. Fallback if this stops working: a minimal HTML page with `baseURL` `youtube-nocookie.com`.
- [JavaScript enabled in a web view, with third-party content] → domains limited by the navigation decider, non-persistent store, no access to feed content.
- [Consumption and tracking] → `youtube-nocookie.com` and non-persistent store; traffic to YouTube only occurs if the user opens the article.
- [Automatically opened articles load the player] → it does not start playback until the user clicks (no autoplay).
