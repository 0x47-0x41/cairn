## ADDED Requirements

### Requirement: Subscribe from a feed: link
The system SHALL open `feed:` links, in the form `feed:` followed by a full address or `feed://` followed by an address without a scheme, by showing "Add Subscription" pre-filled with the feed's address. The subscription MUST be added only after the user's confirmation, like a typed address.

#### Scenario: Link with a full address
- **WHEN** the user opens the link `feed:https://example.com/rss`
- **THEN** Cairn comes to the foreground and offers to add `https://example.com/rss`

#### Scenario: Link without a scheme
- **WHEN** the user opens the link `feed://example.com/rss`
- **THEN** Cairn offers to add `example.com/rss`, completed to https like a typed address
