## ADDED Requirements

### Requirement: Duplicates across subscriptions
The system SHALL create as read a new article whose link, once normalized, is already that of an existing article of another subscription. The normalization MUST ignore the http/https scheme, the host case, a `www.` prefix, the fragment, the trailing slash and the `utm_*` parameters. An article without a link MUST NOT be considered a duplicate.

#### Scenario: Same article via two subscriptions
- **GIVEN** the "Blog" subscription contains an unread article with link `https://example.fr/post`
- **WHEN** the "Aggregator" subscription receives an article with link `http://www.example.fr/post/?utm_source=rss`
- **THEN** that article is saved in "Aggregator", already read, and the unread count of "All articles" does not change

#### Scenario: Duplicates in the same refresh
- **WHEN** two subscriptions bring the same unknown link during the same refresh
- **THEN** the first article saved is unread and the second is read

#### Scenario: Article without a link
- **WHEN** two subscriptions each bring an article without a link
- **THEN** both are saved unread
