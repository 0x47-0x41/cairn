# Tasks

## 1. Share an article

- [x] 1.1 Add `ShareLink` (title and link) to the reading pane toolbar, before "Open in browser". Make it unavailable without an http(s) link. Check on Mac and on the iPhone simulator that the share sheet opens with the title and the link.
- [x] 1.2 Add "Share" to an article's context menu (`ArticleMenuItems`). Check on Mac (right-click) and on iPhone (long press).
- [x] 1.3 Add the greyed-out button to `DisabledReaderToolbar`, in the same position. Check with a screenshot on Mac that the toolbar keeps the same layout with and without an article.

## 2. Verification

- [x] 2.1 Check that `openspec validate add-sharing --strict` passes and that the scenarios of the `sharing` spec are verified on Mac, iPhone and iPad.

## Workflow follow-up

- Archive the change once the PR is merged, creating the `sharing` spec and syncing `article-reading`.
