# Proposal

## Why

A kept article can only be found by opening Cairn and searching in its cairn. Spotlight is where you search on a Mac: finding your kept articles there, by title, note or tag, makes the cairn useful beyond the app.

## What Changes

- Kept articles are indexed in Spotlight: title, source, note, tags and cairn name, with the source's icon.
- The index follows changes (keep, removal, note, tags, cairn, restore, purge), shortly after the save.
- Choosing a result opens Cairn on the article, in its cairn.
- Unkept articles are not indexed. No setting: the index is local to the Mac.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `cairn`: kept articles in Spotlight.

## Impact

- New `App/Spotlight.swift` (Core Spotlight), `App/AppState.swift` (update after save), `App/ContentView.swift` (opening a result).
