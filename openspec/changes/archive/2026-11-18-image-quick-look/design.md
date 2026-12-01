# Design

## Context

`HTMLView` displays the content in a `WebPage` with the page's JavaScript disabled and a CSP that only allows `https:` and `data:` images. The app already runs its own scripts (highlighting, quotes) in the `.defaultClient` world via `callJavaScript`, isolated from the page's scripts. The web view does not give the URL of an image under the click: `WebView.ActivatedElementInfo` only exposes `linkURL` (checked against the macOS 27.2 SDK). See proposal.md for the motivation.

## Goals / Non-Goals

**Goals:**
- Native Quick Look, without weakening the isolation of feed content.

**Non-Goals:**
- Images outside the displayed content (feed icon, video player), `http:` images (already blocked by the CSP).

## Decisions

- **Click detection by an app script, injected after each load**: the click listener on `img` (outside `a`) is run by `page.callJavaScript` in the `.defaultClient` world, like the highlighting, after each `page.load`. It sends to a `WKScriptMessageHandler` (registered in the same world on the configuration's `userContentController`) the index of the clicked image and the list of the `currentSrc` of the page's images. The page itself stays without JavaScript. Verified in Cairn Dev: the message arrives. A `WKUserScript` was not retained: I could not establish whether it runs when `allowsContentJavaScript` is false. Rejected alternative: a "Quick Look" context menu (`webViewContextMenu`), impossible without the image URL, and which replaces the whole default menu.
- **Accepted addresses, in pure logic**: `Library.quickLookImages(_ sources:)` (CairnCore) keeps `https:` and `data:image/…` addresses in order, without duplicates, at most 50, and gives them a safe file name (`01.png`, the extension taken from the MIME type or the address, `img` otherwise). The addresses come from the feed: never used as a path.
- **Download before display**: Quick Look only displays local files. Images are downloaded with an ephemeral session (no cookies, like `ArticleExtractor`), 20 MB at most each, the clicked image first then the others, in a temporary folder specific to the view (`FileManager.temporaryDirectory/Cairn-QuickLook/<UUID>`). An image that fails is omitted.
- **Display through SwiftUI's `.quickLookPreview($url, in: urls)`** on `HTMLView`: Quick Look opens on the clicked image with the others for browsing. Rejected alternative: a hand-driven `QLPreviewPanel`, which requires entering the AppKit responder chain.
- **Cleanup**: the folder is erased when the displayed content changes (new article) and when the view disappears; `.quickLookPreview` closes when its URL becomes nil.

## Risks / Trade-offs

- [The message handler receives data from a feed page] → only the app's script, in its own world, can write on this channel; the message is still validated (index within bounds, addresses filtered by `quickLookImages`).
- [Heavy or numerous images] → limit of 50 images and 20 MB per image; the clicked image is downloaded first so that Quick Look opens quickly.
- [`srcset` or lazily loaded images] → `currentSrc` gives the source actually displayed.
- [The click in the web view could also select text] → the script does not block the event, selection stays possible.
- [An image whose source changes after loading (lazy loading) is not seen by the click listener] → the listener reads `currentSrc` at the time of the click, not at load.
