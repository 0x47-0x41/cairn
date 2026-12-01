# Tasks

## 1. Video identifier

- [x] 1.1 Add `Library.youtubeVideoID(in:)` to CairnCore and verify with tests: `watch?v=`, `youtu.be/`, `m.youtube.com`, links with extra parameters, then nil for a channel, a playlist, a Shorts, another domain and a malformed identifier (`swift test` in CairnCore)

## 2. Player in the app

- [x] 2.1 Create `App/VideoPlayer.swift`: a non-persistent `WebPage` with JavaScript enabled that loads the `youtube-nocookie.com` embed, a navigation decider limited to YouTube domains (clicked links opened in the browser), and the "Open on YouTube" button below; verify that the build passes
- [x] 2.2 Insert the player in `ArticleDetailView`, below the header and above the content view, recreated per video identifier; verify that an article without a YouTube link displays no player
- [x] 2.3 Verify in Cairn Dev with `cairn-run`: Nicolas Martignole's video plays, switching articles stops the sound, the "Open on YouTube" button opens the browser, and a non-embeddable video shows YouTube's refusal (if error 153 appears wrongly, apply the `baseURL` fallback from design.md)

## 3. The video as content

- [x] 3.1 In `ArticleDetailView`, do not display "No content" when the article is a video without content, and let the player fill the width of the pane; verify in Cairn Dev that Nicolas Martignole's video is displayed with no missing-content message and that an article with neither content nor video still displays it
