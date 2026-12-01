# Design

## Context

`ArticleListView` already handles Space and N with `list.onKeyPress(keys:)` when the list has focus, selecting the article like a click (the remembered selection marks it read) and scrolling with `ScrollViewProxy`. `Library.nextUnread(after:in:)` carries the logic, tested in CairnCore. "Keep" goes through `Library.keep(_:in:)` and `KeepButton.unkeep(_:confirming:)`, whose confirmation (`unkeepConfirmation`) is already wired to the list. See proposal.md for the motivation.

## Goals / Non-Goals

**Goals:**
- Reuse the path of Space and N, and that of the Keep button, with no new data.

**Non-Goals:**
- Keys active when the focus is in the article (the web view keeps its own keys, as for Space).

## Decisions

- **Pure logic in CairnCore**: `Library.neighbor(of:in:offset:)` returns the article at `offset` (+1 or −1) from the current article in the list, the first when there is no current article (whatever the direction), nil at the end. `Library.lastUsedCairn(context:)` returns the cairn of the article with the greatest `keptAt`, otherwise the first cairn by name. Testable without an interface, like `nextUnread`.
- **`k` goes down, `j` goes up**: user's choice, the inverse of the vim convention; `k` calls `neighbor` with +1, `j` with −1.
- **A single key handler**: `onKeyPress(keys: [.space, "n", "j", "k", "s"])` with a `switch` on the key. `j`/`k` select and scroll like `openNextUnread`, and sound at the end of the list.
- **The last cairn is deduced, with no stored setting**: `keptAt` is already set each time something is kept; the most recently kept article designates the cairn. Alternative rejected: remembering the last cairn in `@AppStorage`, which duplicates information already there and goes stale when a cairn is deleted.
- **`s` acts on the single displayed article**: with several articles selected, the key is ignored (the Article menu and ⇧⌘L remain for a selection). Removal goes through `KeepButton.unkeep`, hence the same confirmation.
- **Keys without modifier, only when the list has focus**: no conflict with the search field or the note, which have focus when typing in them.

## Risks / Trade-offs

- [The last used cairn surprises if the most recently kept article was moved by hand to another cairn] → `keep(_:in:)` does not change `keptAt` during a move, so the retained cairn stays the one where something was last kept; behavior documented in the spec by "the most recently kept article".
- [Non-QWERTY/AZERTY keyboard] → `j`, `k`, `s` are at the same characters; `onKeyPress` compares the produced character, not the position.
