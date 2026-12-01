# Tasks

## 1. Logic in CairnCore

- [x] 1.1 Add `Library.neighbor(of:in:offset:)` and verify with tests: next, previous, first with no current article, nil at the start and at the end, empty list (`swift test --only-use-versions-from-resolved-file`)
- [x] 1.2 Add `Library.lastUsedCairn(context:)` and verify with tests: cairn of the article with the greatest `keptAt`, first by name with no kept article, nil with no cairn

## 2. List keys

- [x] 2.1 In `ArticleListView`, handle `j`, `k` (selection, scrolling, sound at the end) and `s` (keep in `lastUsedCairn` or remove via `KeepButton.unkeep`) next to Space and N, ignored in selection mode; verify that the build passes
- [x] 2.2 Verify in Cairn Dev with `cairn-run`: `k` advances and `j` goes back while marking read, sound at the end, `s` keeps in the last cairn then removes, confirmation for an annotated article, nothing in selection mode
