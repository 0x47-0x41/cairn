# Proposal

## Why

Search filters the list, but nothing shows where the term appears: for an article found through its content, its note or a tag, you cannot see why it is in the results, and once the article is open, you have to reread the text to find the passage.

## What Changes

- During a search, the term is highlighted in the title of each row of the list.
- When the term is not in the title, the row displays a short excerpt around its first occurrence in the content, the note or the tags, with the term highlighted (like Mail).
- In the displayed article, all occurrences are highlighted in the title and the content, and the article scrolls to the first one.
- Highlighting follows the same rule as search: ignoring case and accents.
- With no search in progress, the list and the article are displayed as today.
- Article scripts stay disabled: the highlighting of the content is done by the application itself.

## Capabilities

### New Capabilities
<!-- None. -->

### Modified Capabilities
- `article-reading`: addition of a requirement to highlight the searched term in the list and in the displayed article. The "Search the current list" requirement is unchanged.

## Impact

- **Code**: `CairnCore` (`Library`: excerpt around the first occurrence, tested); `App/ContentView.swift` (list row, term passed to the article); `App/ArticleDetailView.swift` (highlighted title); `App/HTMLView.swift` (highlighting and scrolling in the content).
- **Security**: the highlighting script is the application's own, run in its own JavaScript world; the current policy (no article script, no remote content other than images) does not change.
- **Dependencies**: none new.
