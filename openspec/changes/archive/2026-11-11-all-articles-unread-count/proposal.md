# Proposal

## Why

The sidebar shows the number of unread articles of each subscription, but not the total. To know whether anything is left to read, you have to go through the counters one by one or open "All articles".

## What Changes

- The "All articles" entry of the sidebar shows the number of unread articles of its list, like the subscriptions.
- This number counts all the unread articles of the list, including kept articles whose subscription was deleted. It can therefore exceed the sum of the subscriptions' counters.
- The "Unread" filter does not change the counter.
- No counter is added on "Cairn" or on the tags.

## Capabilities

### New Capabilities
<!-- None. -->

### Modified Capabilities
- `article-reading`: addition of a requirement on the "All articles" unread counter. The "List subscriptions" requirement of `feed-subscriptions` is unchanged.

## Impact

- **Code**: `App/SidebarView.swift` (counter on the "All articles" entry).
- **Data**: no model change.
- **Dependencies**: none new.
