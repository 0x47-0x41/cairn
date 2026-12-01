## ADDED Requirements

### Requirement: Listen to a podcast episode
The system SHALL keep, at import, the audio file attached to an article (RSS enclosure, Atom "enclosure" link, JSON Feed attachment) and display the system audio player under that article's header. Playback MUST stop when the user changes article. An article without audio MUST NOT display a player.

#### Scenario: Episode with audio
- **GIVEN** a feed with an article attaching `episode.mp3` of type `audio/mpeg`
- **WHEN** the user opens that article
- **THEN** a player allows listening to `episode.mp3`

#### Scenario: Article without audio
- **WHEN** the user opens an article without an attached audio file
- **THEN** no player is displayed
