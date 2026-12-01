# Spec Delta

## ADDED Requirements

### Requirement: Article text size
The system SHALL allow enlarging, reducing and resetting the reading pane's text size from the View menu (⌘+, ⌘−, ⌘0). The size MUST apply to the title, the source and date line and the content of the article, stay between a minimum and a maximum, and be kept from one launch to the next.

#### Scenario: Enlarge the text
- **WHEN** the user chooses "Increase Text Size" or presses ⌘+
- **THEN** the title, the source and date line and the content of the displayed article grow together

#### Scenario: Actual size
- **WHEN** the user chooses "Actual Size" or presses ⌘0
- **THEN** the reading pane returns to the default size

#### Scenario: Limit reached
- **WHEN** the maximum size is reached
- **THEN** "Increase Text Size" is unavailable and the size no longer changes (and likewise for "Decrease Text Size" at the minimum)

#### Scenario: Switching articles and relaunch
- **WHEN** the user has enlarged the text then displays another article or relaunches the application
- **THEN** the new article is displayed at the chosen size
