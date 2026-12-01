# Proposal

## Why

Browsing the list by keyboard is today only possible with Space and N, which jump to the next unread. You can neither go back to the previous article, nor move forward from one read article to the next, nor keep an article without leaving the keyboard for the ⇧⌘L menu. `j`, `k` and `s` are the shortcuts of feed readers (Google Reader, Feedbin, NetNewsWire), on a single key.

## What Changes

- `k` opens the next article of the list (lower), `j` the previous one (higher), like a click: the article is displayed, marked as read, and the list scrolls to it. At the end of the list, the alert sound plays and nothing changes.
- `s` keeps the displayed article, or removes it if it is already kept (with the usual confirmation if it has a note or tags). With several cairns, it keeps it in the last used cairn, that of the most recently kept article.
- Like Space and N, these keys act when the list has focus, and not in selection mode.

## Capabilities

### New Capabilities

### Modified Capabilities
- `article-reading`: addition of the "Next and previous article by keyboard" and "Keep by keyboard" requirements. Existing requirements do not change.

## Impact

- `CairnCore`: two pure functions (neighboring article in a list, last used cairn), with their tests.
- `App/ContentView.swift`: `ArticleListView` handles `j`, `k` and `s` next to Space and N.
- No dependency, no change to the data model: the last cairn is deduced from `keptAt`.
- Out of scope: shortcuts in the article itself, customizable shortcuts, keys for Read later or Mark.
