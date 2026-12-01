# Proposal

## Why

Podcasts are RSS feeds where each episode attaches an audio file. Cairn imports them, but only shows the text: it is impossible to listen to the episode without going through another app.

## What Changes

- At import, Cairn keeps the audio file attached to an article (RSS `enclosure`, Atom link `rel="enclosure"`, JSON Feed attachment), when its type is audio or, without a type, when its extension is.
- An article with audio displays, under its header, the system player (playback, position, volume). Playback stops when the article changes.
- An episode without an identifier or link is recognized by the address of its audio.
- The audio address is part of the backup.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `article-reading`: listen to a podcast episode.

## Impact

- `CairnCore`: `ParsedItem.audioURL`, `Article.audioURL` (optional, CloudKit-compatible), reading of the three formats, `Backup.ArticleEntry.audioURL`; tests.
- New `App/EpisodePlayer.swift` (`AVPlayerView`), `App/ArticleDetailView.swift`.
