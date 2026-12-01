# Spec Delta

## Purpose

Show Cairn in the system language: in French when macOS is in French, in English in all other cases.

## ADDED Requirements

### Requirement: Interface language follows the system
The system SHALL show all interface texts (menus, buttons, help texts, alerts, settings, notifications, error messages, Markdown export) in French when French is the system's first preferred language among those the app supports, and in English otherwise. The app MUST NOT offer its own language setting: the macOS per-app language (System Settings › Language & Region › Applications) applies.

#### Scenario: System in French
- **GIVEN** the primary macOS language is French
- **WHEN** the user launches Cairn
- **THEN** the interface is in French

#### Scenario: System in English
- **GIVEN** the primary macOS language is English
- **WHEN** the user launches Cairn
- **THEN** the interface is in English

#### Scenario: Unsupported language
- **GIVEN** the primary macOS language is German, with no French before English in the preferred languages list
- **WHEN** the user launches Cairn
- **THEN** the interface is in English

#### Scenario: Language chosen for the app only
- **GIVEN** macOS is in English and the user has chosen French for Cairn in the system settings
- **WHEN** they relaunch Cairn
- **THEN** the interface is in French

### Requirement: Plurals and numbers translated
The system SHALL agree the texts that contain a number (selected articles, new articles, unread) according to the plural rules of the displayed language.

#### Scenario: One or several articles
- **WHEN** the user selects one article, then three
- **THEN** the interface shows "1 article sélectionné" then "3 articles sélectionnés" in French, "1 article selected" then "3 articles selected" in English

### Requirement: User data not translated
The system MUST NOT translate or rename data already saved: names of cairns, folders and tags, subscription titles, summaries and digests already produced.

#### Scenario: Language change
- **GIVEN** a cairn named "Lectures" and a summary produced in French
- **WHEN** the user relaunches Cairn with the system in English
- **THEN** the cairn is still named "Lectures" and the summary stays in French
