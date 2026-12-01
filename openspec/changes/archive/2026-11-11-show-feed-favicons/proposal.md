# Proposal

## Why

In the sidebar, the article list and the reading pane, sources are only told apart by their name as text. With twenty or so subscriptions, spotting at a glance where an article comes from is slow. The site icon (favicon) is the visual cue all feed readers use for this.

## What Changes

- Fetch the site icon of each subscription, the best one available: the one declared by the feed if there is one, otherwise the largest one declared by the site's home page, otherwise `/apple-touch-icon.png` then `/favicon.ico`. A nearly transparent icon is ignored.
- Keep the icon locally with the subscription, so that it is displayed offline and without downloading it again at each launch. Check it again periodically.
- Display the icon in a Liquid Glass circle, with a margin: before the subscription name in the sidebar, on the left of each row of the article list (same size on all rows), and before the source in the header of the displayed article.
- Display a generic icon when a subscription has no icon (not yet fetched, not found or unreadable).
- A kept article whose subscription is deleted keeps the icon of its source, as it already keeps its name.

## Capabilities

### New Capabilities
- `feed-icons`: fetching, keeping and displaying the site icon of each subscription, with a generic fallback icon.

### Modified Capabilities
<!-- None: the existing requirements (list subscriptions, list and display articles, keep an article) remain true; the icon is added without changing their behavior. -->

## Impact

- **Data**: two new optional properties on the subscription (icon and date of last check) and one on the article (icon of the kept source). Automatic lightweight SwiftData migration, schema still CloudKit-compatible.
- **Network**: up to two additional requests per subscription (home page, icon) during the check, not at every refresh.
- **Code**: `CairnCore` (reading the feed's icon fields, icon lookup and download, keeping it when a subscription is deleted); `App` (sidebar, article row, article header).
- **Dependencies**: none new.
