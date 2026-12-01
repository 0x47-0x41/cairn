# Proposal

## Why

The article text size is fixed (15 px for the content), which tires reading on a large screen or from a distance. And the source icon on each row of the article list takes up space you may prefer to give to titles, yet it cannot be turned off.

## What Changes

- The View menu offers "Increase Text Size" (⌘+), "Decrease Text Size" (⌘−) and "Actual Size" (⌘0). The size applies to the whole reading pane: title, source and date line, content. It is bounded by a minimum and a maximum.
- The View menu offers an "Icons in the Article List" checkbox, checked by default. Unchecked, the article list rows no longer show the source icon. The sidebar and the article header keep their icons, and the blue unread dot stays.
- Both settings are kept from one launch to the next, on this Mac.
- No Settings window: the View menu is enough for two settings.

## Capabilities

### New Capabilities
<!-- None. -->

### Modified Capabilities
- `article-reading`: addition of a requirement for the reading pane text size, adjustable and kept.
- `feed-icons`: the icon on the article list rows can be turned off; the sidebar and the article header remain unchanged.

## Impact

- **Code**: `App/CairnApp.swift` (View menu commands); `App/ArticleDetailView.swift` (title and source line size); `App/HTMLView.swift` (content size); `App/ContentView.swift` (list row icon).
- **Data**: two local preferences (UserDefaults), no change to the model or to sync.
- **Dependencies**: none new.
