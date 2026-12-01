# Spec Delta

## Purpose

Defines what differs when Cairn runs on iPhone and iPad: installation, device-specific data, layout, access to commands without a menu bar, settings, lifecycle and daily digest. The other requirements apply on iOS as on Mac, except the Mac-specific gestures (right-click, ⌘-click, Dock, ⌘Q) replaced by the standard iOS gestures.

## ADDED Requirements

### Requirement: Universal iPhone and iPad app
The system SHALL provide an iOS app that installs and runs on iPhone and iPad, with the same features as the Mac app: subscriptions and folders, reading, search, cairns and tags, article summaries and daily digests, OPML import and export.

#### Scenario: Installation on iPhone
- **WHEN** the user builds and installs the app from Xcode on their iPhone
- **THEN** Cairn launches and allows adding a subscription and reading its articles

#### Scenario: Installation on iPad
- **WHEN** the user builds and installs the app from Xcode on their iPad
- **THEN** Cairn launches with the same empty library, ready to receive subscriptions

### Requirement: Device-specific data
The system SHALL keep the library (subscriptions, articles, cairns, tags, summaries) and settings on the device, without synchronization with another device. OPML import and export MUST allow transferring subscriptions between devices.

#### Scenario: No synchronization
- **GIVEN** the user keeps an article in a cairn on their Mac
- **WHEN** they open Cairn on their iPhone
- **THEN** the article does not appear in the iPhone's cairn

#### Scenario: Transferring subscriptions through OPML
- **GIVEN** the user has exported their subscriptions as OPML from their Mac to a location accessible to the iPhone (iCloud Drive, AirDrop, Files)
- **WHEN** they import that file into Cairn on the iPhone
- **THEN** the subscriptions are created on the iPhone, organized in their folders

### Requirement: Layout depending on the device
The system SHALL display on iPad the sidebar, the list and the reading pane side by side, and on iPhone (or in a narrow window on iPad) a stacked navigation: sidebar, then list, then article, with a way back to the previous screen.

#### Scenario: iPad in landscape
- **WHEN** the user opens Cairn on an iPad in landscape
- **THEN** the article list and the selected article are visible at the same time

#### Scenario: iPhone
- **GIVEN** the user displays "All articles" on iPhone
- **WHEN** they tap an article
- **THEN** the article is displayed full screen, marked as read, with a button to go back to the list

### Requirement: Return to the list after "unread" on iPhone
The system SHALL, in compact width (iPhone, or iPad in a narrow window), return to the list the article came from when the user marks the displayed article as unread. In regular width, the article MUST stay displayed.

#### Scenario: Unread on iPhone
- **GIVEN** the user is reading an article of a subscription on iPhone
- **WHEN** they tap "Mark as unread"
- **THEN** the list of that subscription is displayed and the article appears there as unread

#### Scenario: Unread on iPad
- **GIVEN** the user is reading an article on iPad in landscape
- **WHEN** they tap "Mark as unread"
- **THEN** the article stays displayed and appears as unread in the list next to it

### Requirement: Commands accessible without a menu bar
The system SHALL make accessible from the interface, without a keyboard, the commands that the Mac places in the menu bar: add a subscription, import and export OPML, refresh, generate the digest now, open Settings.

#### Scenario: OPML import on iPhone
- **WHEN** the user chooses "Import OPML…" from the sidebar
- **THEN** the system file picker opens and the chosen file is imported

#### Scenario: Refresh by pulling the list
- **WHEN** the user pulls the article list down
- **THEN** all subscriptions are refreshed, as with the Refresh command

### Requirement: Keyboard shortcuts on iPad
The system SHALL accept on iPad with a keyboard the same shortcuts as on Mac to add a subscription (⌘N), refresh (⌘R), search (⌘F) and adjust the text size (⌘+, ⌘−, ⌘0).

#### Scenario: Refresh with the keyboard
- **GIVEN** a keyboard is connected to the iPad
- **WHEN** the user presses ⌘R
- **THEN** all subscriptions are refreshed

### Requirement: Settings on iOS
The system SHALL present Settings in a sheet that groups the digest settings (time, engine, Ollama address and model, retention) and the display preferences that the Mac puts in the View menu: reading pane text size and icons in the article list.

#### Scenario: Changing the text size on iPhone
- **WHEN** the user enlarges the text in Settings then opens an article
- **THEN** the article is displayed with the chosen size, kept at the next launch

### Requirement: Lifecycle on iOS
The system SHALL save pending changes when the app goes to the background, so that no change is lost if the system terminates it afterwards. Startup work MUST be done only once per launch, not at every return to the foreground.

#### Scenario: App closed by the system
- **GIVEN** the user has just kept an article in a cairn
- **WHEN** they leave the app and iOS terminates it in the background
- **THEN** the article is still kept at the next launch

#### Scenario: Return to the foreground
- **GIVEN** the app has started then gone to the background
- **WHEN** the user returns to the app
- **THEN** no purge is relaunched

### Requirement: Daily digest in the foreground
The system SHALL produce the daily digest on iOS only when the app is in the foreground: at launch or on return to the app if the set time has passed and no digest has been attempted that day, or at the set time if the app is open at that moment.

#### Scenario: Time passed while the app was in the background
- **GIVEN** the digest time is 8:00 and the app has been in the background since the day before
- **WHEN** the user returns to the app at 9:00
- **THEN** the day's digest is produced

#### Scenario: No digest in the background
- **GIVEN** the app is in the background
- **WHEN** the digest time arrives
- **THEN** no digest is produced until the user returns to the app

### Requirement: Ollama engine on the local network
The system SHALL allow using an Ollama server on the local network over HTTP (for example `http://192.168.1.10:11434`). On the first connection, iOS MUST ask for permission to access the local network; if it is denied, the system displays the existing "Ollama server unreachable" message.

#### Scenario: Ollama server on the Mac
- **GIVEN** Ollama runs on a Mac on the same network and listens on all interfaces
- **WHEN** the user sets that Mac's address in the iPhone's Settings and accepts local network access
- **THEN** the list of installed models is displayed and article summarization works

#### Scenario: Apple Intelligence unavailable on the device
- **GIVEN** the chosen engine is Apple's and the iPhone does not support Apple Intelligence
- **WHEN** the user requests a summary
- **THEN** a message explains that this device does not support Apple Intelligence and suggests Ollama
