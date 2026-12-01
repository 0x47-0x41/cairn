# Spec Delta

## ADDED Requirements

### Requirement: Watch a YouTube video
The system SHALL display, below the header of an article whose link is a YouTube video, an embedded video player, with an "Open on YouTube" button always visible. Playback MUST stop when the user changes article. The player MUST NOT load content outside YouTube's domains. An article whose link is not a YouTube video MUST NOT display a player.

#### Scenario: Video from a followed channel
- **GIVEN** an article whose link is `https://www.youtube.com/watch?v=nHz3mJpo9BE`
- **WHEN** the user opens this article
- **THEN** a player lets them watch this video below the header, above the article's content

#### Scenario: Short link
- **GIVEN** an article whose link is `https://youtu.be/nHz3mJpo9BE`
- **WHEN** the user opens this article
- **THEN** the player displays the same video

#### Scenario: Non-YouTube article
- **WHEN** the user opens an article whose link is not a YouTube video, or is a YouTube channel or playlist
- **THEN** no player is displayed

#### Scenario: Article change
- **GIVEN** a video playing
- **WHEN** the user selects another article
- **THEN** playback stops

#### Scenario: Embedding refused
- **GIVEN** a video whose owner forbids embedding
- **WHEN** the user opens the article
- **THEN** the player shows YouTube's refusal and the "Open on YouTube" button opens the video in the default browser

#### Scenario: Article content unchanged
- **WHEN** a video's article is displayed with its player
- **THEN** the article's content stays displayed without running any script or loading remote content other than images

## MODIFIED Requirements

### Requirement: Display an article
The system SHALL display the title, the source, the date and the feed-provided content of the selected article, formatted (rendered HTML). The content MUST be displayed without running any script or loading remote content other than images. For an article whose link is a YouTube video, the video stands in for content when the feed provides none.

#### Scenario: Selecting an article
- **WHEN** the user selects an article
- **THEN** its content is displayed in the reading pane

#### Scenario: Article without content
- **WHEN** the selected article has neither content nor summary in the feed, and its link is not a YouTube video
- **THEN** the pane indicates that no content is available and offers to open it in the browser

#### Scenario: YouTube video without content
- **WHEN** the selected article is a YouTube video whose feed provides neither content nor summary
- **THEN** the video player occupies the reading pane, with no missing-content message
