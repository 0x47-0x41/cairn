# Proposal

## Why

An audit of the menus found three gaps compared with RSS readers and Mail: you cannot mark a subscription or a folder as read without opening it, copying an article's link requires going through the share sheet, and actions on an article have no keyboard shortcut for lack of a menu in the menu bar.

## What Changes

- The context menu of a subscription (or several) and that of a folder offer "Mark all as read", grayed out when nothing is unread.
- The context menu of an article offers "Copy link" ("Copy links" for several articles, one per line).
- An "Article" menu in the menu bar mirrors the actions of an article's context menu, on the displayed article or the selection, with shortcuts: Keep ⇧⌘L, Mark as read / unread ⇧⌘U (like Mail), Open in browser ⌘↩. Without a displayed article list, its actions are grayed out.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `article-reading`: mark a subscription or a folder as read from the sidebar; "Article" menu and its shortcuts.
- `sharing`: copy the link of one or several articles.

## Impact

- `App/SidebarView.swift`: "Mark all as read" in the menus of a subscription and of a folder.
- `App/ArticleDetailView.swift`: `ArticleMenuItems` gains "Copy link" and shortcuts, and also serves the "Article" menu (`ArticleCommands`, `ArticleSelection`).
- `App/ContentView.swift`: the article list publishes its selection for the menu.
- `App/CairnApp.swift`: the "Article" menu.
- No impact on `CairnCore` or the data.
