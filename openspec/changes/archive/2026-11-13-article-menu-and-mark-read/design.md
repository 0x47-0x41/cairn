# Design

## Context

An article's context menu is built by `ArticleMenuItems`. The menu bar commands (`CairnCommands`) have no access to the list's selection nor to the confirmations (remove from the cairn, open more than 10 articles, delete) that the list presents. See proposal.md for the motivation.

## Goals / Non-Goals

**Goals:**
- A single component for an article's context menu and the "Article" menu, so that they do not diverge.

**Non-Goals:**
- Shortcuts for Share, Copy link or Delete.
- Context menu for tags, which requires being able to rename or remove a tag everywhere: to be proposed separately.

## Decisions

- **`ArticleMenuItems` serves both menus.** Its shortcuts therefore also appear in the context menu, as in Mail. With an empty list, all its actions are grayed out and Share and Delete disappear.
- **The list publishes its selection through `focusedSceneValue(\.articleSelection)`**: the selected articles (the displayed article alone, or the selection) and the bindings of its confirmations. The "Article" menu (`ArticleCommands`) reads this value; the list keeps the confirmations. Without an article list (Digests), the value is absent and the menu is grayed out. Rejected alternative: passing the selection through `AppState`, which would have duplicated the view's state.
- **The menu receives the `ModelContext` explicitly** (`.modelContext`): `KeepButton` queries the cairns, and the commands are outside the window's container.
- **Shortcuts ⇧⌘L and ⇧⌘U**, those of Flag and Mark as Unread in Mail; **⌘↩** to open in the browser.
- **"Copy link" writes plain text** (`NSPasteboard`, one link per line), which pastes anywhere.
- **"Mark all as read" in the sidebar** walks the articles of the targeted subscriptions; grayed out via `unreadCount`, already computed for the badges.
- **Share without an icon in the menus** (`labelStyle(.titleOnly)`), like the other actions.

## Risks / Trade-offs

- [⌘↩ could conflict with a future shortcut] → no other use in the app today.
- [No automated UI test] → manual verification in the app, see tasks.md.
