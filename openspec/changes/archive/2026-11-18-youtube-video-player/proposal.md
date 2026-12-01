# Proposal

## Why

Since the fix to subscribing to YouTube channels, their videos arrive in Cairn, but a YouTube article has almost no content: you have to open it in the browser to watch the video. Cairn already knows how to play a podcast episode below the article header; the video deserves the same treatment.

## What Changes

- An article whose link is a YouTube video (`youtube.com/watch?v=ID`, `youtu.be/ID`) displays, below the header and above the content, an embedded video player (`youtube-nocookie.com` embed).
- An "Open on YouTube" button stays visible below the player: it is the way out when YouTube refuses to embed a video.
- Without content in the feed (the case of YouTube feeds), the video fills the reading pane and the "No content" message no longer appears.
- Playback stops when the user changes article.
- The article's content itself stays unchanged: still no script or remote content other than images.

## Capabilities

### New Capabilities

### Modified Capabilities
- `article-reading`: addition of a "Watch a YouTube video" requirement, next to "Listen to a podcast episode", and modification of "Display an article": the video stands in for content when the feed provides none, instead of the "No content" message.

## Impact

- `CairnCore`: a pure function that extracts the video identifier from an article link, with its tests.
- `App/`: a video player (new view around a `WebPage` with JavaScript enabled, limited to YouTube domains) inserted in `ArticleDetailView`, at the place where `EpisodePlayer` is displayed for audio.
- No dependency added, no change to the data model or the feed parser.
- Out of scope: Shorts, playlists, Vimeo and other platforms, resuming at a position, playback speed.
