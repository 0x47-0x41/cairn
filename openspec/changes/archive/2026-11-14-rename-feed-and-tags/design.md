# Design

## Context

A subscription's title is set when it is added (`Library.addFeed`); `ingest` no longer touches it, and each article copies the title into `sourceTitle`. Tags are global (`Tag.key` is case- and accent-insensitive), displayed under each cairn that carries them. The sidebar already has a name alert (`Naming`) for folders and cairns. See proposal.md.

## Goals / Non-Goals

**Goals:** reuse the existing name alert and name rules.

**Non-Goals:** going back to the feed's original title (clearing the field is enough to refuse it; the user can retype a title); renaming several subscriptions at once; a tag limited to a single cairn.

## Decisions

- **`Library.rename(_ feed:to:)`**: trimmed title, empty refused (`CairnError.emptyFeedName`), copied into the `sourceTitle` of the subscription's articles so the rows follow.
- **`Library.rename(_ tag:to:context:) -> Tag`**: empty name refused (`emptyTagName`). If another tag has the same key, the renamed tag's articles receive the other tag, then the renamed tag is deleted: this is the merge; the function returns the tag that remains, to update the selection.
- **`Library.delete(_ tag:context:)`**: `context.delete`, the relationship empties itself (`nullify`).
- **Sidebar**: `Naming` gains `.feed` and `.tag`; "Rename…" in the menu of a single subscription and of a tag. A tag's alert specifies that the renaming applies to all cairns and that an existing name merges. If the selected tag is renamed, the selection follows its new key; if it is deleted, it goes back to "All articles".

## Risks / Trade-offs

- [Irreversible merge] → announced in the name alert; no undo, like renaming a folder.
