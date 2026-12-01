# Proposal

## Why

Cairn automatically selects the first article of a sidebar entry when no article is remembered there. This choice mostly kept the toolbar from changing layout when the reading pane is empty. Since that pane keeps its buttons grayed out (requirement "Toolbar of the pane without an article"), it no longer has a reason to exist, and it displays an article the user did not choose.

## What Changes

- An entry without a remembered article (first launch, entry never opened, folder view) no longer displays any article: the pane says "No article selected", with its buttons grayed out.
- When the remembered article is no longer in the list ("Unread" filter, search, purge, deletion, unsubscription), no article is selected, instead of the first one.
- Unchanged: each entry remembers the article the user chose, and finds it again on return and on relaunch; an article displayed without a user click stays unread.
- Unchanged: "Daily digests" always displays the most recent digest when none is remembered.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `article-reading`: no default article selection; a remembered article missing from the list leaves no article; the requirements "Folder view" and "Read / unread state" no longer mention default selection.

## Impact

- `App/ContentView.swift`: an entry's displayed article and the reset of the memory when an entry is opened.
- No impact on `CairnCore`, the data or the daily digests.
