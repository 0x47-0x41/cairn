# Design

## Context

The sidebar lists "All articles" (`SidebarItem.all`) then the digests, the cairns and the subscriptions. `ContentView.visibleArticles` filters the query of all articles according to the chosen entry. See proposal.md.

## Goals / Non-Goals

**Goals:** a view of the day with no new model or setting.

**Non-Goals:** customizable views ("the last 7 days", rules); an "Unread" view (the filter already exists).

## Decisions

- **"Today" = published since the start of the local day (`Calendar.startOfDay`).** This is the date the list shows. Rejected alternative: the reception date, which the model does not store.
- **New `SidebarItem.today` case.** The rest (search, filter, order, selection memory) follows with no additional code, as for `.all`. Adding a case does not break decoding of the remembered selection.

## Risks / Trade-offs

- [The view does not change by itself at midnight] → it is recomputed at the next refresh or the next action; acceptable for a reading list.
