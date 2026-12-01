# Proposal

## Why

In multiple selection, the reading pane toolbar displays Keep, Mark and Open in Browser, but greyed out. The same actions, active, are in a floating bar under the list, which covers the last visible row. The user sees buttons at the top that seem to refuse the selection, while the real command is at the bottom.

## What Changes

- In multiple selection and in selection mode, the actions on the selection move into the reading pane toolbar, in the same places as for a single article. Keep, Mark as read or unread and Open in Browser are active; Full Article, Summarize and Share stay greyed out.
- **BREAKING** (behavior): the action bar under the list disappears. Deleting articles without a subscription remains available through the context menu and the Delete key.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `article-reading`: the actions of a selection are in the reading pane toolbar instead of under the list, and the buttons of the pane without an article are active for a selection.

## Impact

- `App/ArticleDetailView.swift`: active toolbar of the multiple selection pane, with its confirmations.
- `App/ContentView.swift`: removal of the action bar under the list.
- No impact on `CairnCore`, the data or the shortcuts.
