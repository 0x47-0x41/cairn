# Proposal

## Why

The images of an article (diagrams, screenshots, charts) are limited to the width of the reading column, often too small to read them. Today you have to open the article in the browser to enlarge them. Quick Look is the macOS way to view an image large, and to move on to the next ones.

## What Changes

- Clicking an image of the article opens it in Quick Look, large. The article's other images can be browsed there with the arrows.
- An image that is also a link keeps its link behavior: the click opens the link in the browser.
- Feed content stays script-free: the click is detected by an app script, isolated from the page, like the search highlighting.

## Capabilities

### New Capabilities

### Modified Capabilities
- `article-reading`: addition of an "Enlarge an image with Quick Look" requirement. "Display an article" does not change: no article script runs.

## Impact

- `App/HTMLView.swift`: a user script in the app's world and a message handler on the `WebPage`, and the display of Quick Look (`.quickLookPreview`).
- Download of the article's images to a temporary folder, erased when the article changes.
- `CairnCore`: a pure function that chooses the accepted image addresses and their file name, with its tests.
- No dependency added.
- Out of scope: saving or sharing an image from Cairn (Quick Look already offers to open it in Preview), videos.
