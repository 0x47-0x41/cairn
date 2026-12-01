# Spec Delta

## ADDED Requirements

### Requirement: Enlarge an image with Quick Look
The system SHALL open in Quick Look the image of an article that the user clicks, with the article's other images browsable from Quick Look. An image that is a link MUST keep link behavior. The article's content MUST stay displayed without running any script from the article.

#### Scenario: Click on an image
- **GIVEN** an article that contains three images
- **WHEN** the user clicks the second one
- **THEN** Quick Look opens on that image, and the arrows go to the first and the third

#### Scenario: Image in a link
- **WHEN** the user clicks an image that is a link
- **THEN** the link opens in the default browser, without Quick Look

#### Scenario: Image that cannot be loaded
- **GIVEN** an image of the article whose address no longer responds
- **WHEN** the user clicks another image
- **THEN** Quick Look opens on the clicked image, without the unavailable image

#### Scenario: Changing article
- **GIVEN** Quick Look displays an image of the article
- **WHEN** the user selects another article
- **THEN** Quick Look closes and the images downloaded for the previous article are erased

#### Scenario: Article without script
- **WHEN** an article containing images is displayed
- **THEN** no script provided by the feed runs, and clicking an image still works

