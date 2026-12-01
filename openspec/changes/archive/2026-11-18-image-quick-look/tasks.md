# Tasks

## 1. Image addresses

- [x] 1.1 Add `Library.quickLookImages(_:)` in CairnCore and check with tests: `https:` and `data:image` kept in order, `http:`, `javascript:` and `file:` rejected, duplicates removed, limit of 50, safe file names with the extension of the MIME type or the address (`swift test --only-use-versions-from-resolved-file`)

## 2. Quick Look in the reader

- [x] 2.1 In `HTMLView`, add the user script (`.defaultClient` world) and the message handler, download the images into the temporary folder and open `.quickLookPreview`; erase the folder when the article changes; check that the build passes
- [x] 2.2 Check in Cairn Dev with `cairn-run`: a click on an image opens Quick Look on it, the arrows go to the others, an image-link opens the browser, changing article closes Quick Look and empties the temporary folder
