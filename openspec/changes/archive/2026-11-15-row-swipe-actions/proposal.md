# Proposal

## Why

Sorting the list today takes a right click or a shortcut per article. A trackpad swipe on the row, as in Mail, is enough for the most frequent gestures: marking as read and setting aside.

## What Changes

- Swipe right on an article row: "Mark as read" or "Mark as unread".
- Swipe left: "Read later" (or "Remove from Read later") and, when possible without choosing a cairn, "Keep" or "Remove from cairn".
- "Keep" is only offered if there is only one cairn; "Remove from cairn" is offered for a kept article, whatever the number of cairns, with the same confirmation as elsewhere when it has notes or tags. With several cairns, keeping stays in the context menu and the toolbar.
- The swipe acts on the swiped row alone, without changing the selection or marking the article read.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `article-reading`: swipe actions on the rows of the article list.

## Impact

- `App/ContentView.swift`: `.swipeActions` on the list rows.
- Reuses `ReadLaterButton`, `KeepButton` (or its logic) and `unkeepConfirmation` from `App/ArticleDetailView.swift`.
