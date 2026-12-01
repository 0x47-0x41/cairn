# Proposal

## Why

Reading your feeds with the keyboard is the core gesture of a feed reader: moving to the next unread article without aiming at the list with the mouse. Cairn only has the list's arrows, which stop on every article, read or not.

## What Changes

- In the article list, Space or N opens the next unread article of the displayed list, after the current article; past the last one, the search resumes at the top. The list scrolls to it and it is marked as read, like a click.
- With no unread article, an alert sound signals that there is nothing to read.
- Unchanged: in the article, Space scrolls the page (WebKit); in a text field, Space types a space.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `article-reading`: go to the next unread with the keyboard.

## Impact

- `CairnCore`: `Library.nextUnread(after:in:)`, tested.
- `App/ContentView.swift`: key in `ArticleListView`, list scrolling.
