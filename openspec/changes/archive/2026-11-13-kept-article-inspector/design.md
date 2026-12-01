# Design

## Context

`ArticleDetailView` stacks the article (`HTMLView`) and then, if the article is kept, a `Divider` and `KeptEditor` (note in a `TextEditor`, tags in a `TagFlowLayout` of tinted capsules, add field, suggestions). The reading pane toolbar is `ReaderToolbar`, shared by the article, the multi-selection and the empty pane (`ReaderToolbar.empty`) to keep the same layout. Cairns are chosen through `KeepButton` (a menu when there are several). See proposal.md for the motivation.

## Goals / Non-Goals

**Goals:**
- A standard SwiftUI inspector (`.inspector`), with no hand-made styling.
- A toolbar that keeps its layout in all states of the pane.

**Non-Goals:**
- AppKit token field (`NSTokenField`): rejected by the user in favor of capsules.
- Inspector for a multi-selection (shared notes) or for a daily digest.
- Changing the model: the note stays a single text (`Article.note`), only the label becomes "Notes".

## Decisions

- **`.inspector(isPresented:)` on `ArticleDetailView`**, with `.inspectorColumnWidth(min: 220, ideal: 260, max: 360)`. It therefore only exists when an article is being read: with a multi-selection or no article, there is no inspector, and its button is disabled. Rejected alternative: attaching it to the whole `NavigationSplitView`, which would also show it for daily digests.
- **State in `@AppStorage("inspectorShown")`, true by default**: notes stay visible as today, and the user's choice is kept.
- **Visibility independent of the kept state**: the inspector neither opens nor closes when going from a kept article to one that is not, otherwise the article's width would change while browsing the list. An unkept article shows `ContentUnavailableView` ("Article not kept", "Keep it to add notes and tags to it.") with `KeepButton`.
- **Content as a `Form` with `.formStyle(.grouped)`**:
  - "Information" section: `Picker` of cairns when there are several (it calls `Library.keep(_:in:)`, which moves with note and tags), otherwise a `LabeledContent` of the name; `LabeledContent("Kept on")` with `keptAt`.
  - "Notes" section: `TextEditor` with no added background, minimum height of a few lines, accessibility label "Personal notes".
  - "Tags" section: existing `TagFlowLayout`, capsules in `.fill.tertiary` with primary text (instead of the 20% accent tint), `xmark.circle.fill` remove button in secondary; "Add a tag" field in `.roundedBorder`; suggestions as today.
- **Toolbar button**: `Toggle` "Inspector" with the `sidebar.trailing` symbol, last in `ReaderToolbar`, after Open in browser, separated by a `ToolbarSpacer`. It reads and writes the same `inspectorShown` key. Disabled in `ReaderToolbar` when `articles.count != 1` and in `ReaderToolbar.empty`.
- **View menu: homemade "Show / Hide inspector" command (⌃⌘I)** on the same key as the button. Found at implementation: `InspectorCommands()` shows "Inspecteur Show" (in the French locale), half-translated; the homemade command keeps its standard shortcut.
- **The bottom pane is removed**, along with its `Divider`.

## Risks / Trade-offs

- [Inspector and three-column `NavigationSplitView`: the window may lack width] → the inspector collapses by itself when space is lacking; verify at the window's minimum width.
- [No automated UI test] → screenshots in Cairn Dev, in light and dark.
