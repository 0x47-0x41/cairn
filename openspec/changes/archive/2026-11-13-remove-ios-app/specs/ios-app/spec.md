# Spec Delta

## REMOVED Requirements

### Requirement: Universal iPhone and iPad app
**Reason**: Cairn is focusing on the Mac app; the iOS app requires a paid Apple Developer account for lasting use.
**Migration**: Use the Mac app. Subscriptions remain exportable as OPML (File > Export OPML…).

### Requirement: Device-specific data
**Reason**: No more iOS app, so no more per-device library to distinguish.
**Migration**: None; the Mac library is not touched.

### Requirement: Layout depending on the device
**Reason**: No more iPhone or iPad to lay out.
**Migration**: None.

### Requirement: Return to the list after "unread" on iPhone
**Reason**: Behavior specific to the compact width of the iPhone.
**Migration**: None; on Mac the article stays displayed.

### Requirement: Commands accessible without a menu bar
**Reason**: The Mac keeps these commands in the menu bar.
**Migration**: None.

### Requirement: Keyboard shortcuts on iPad
**Reason**: No more iPad app; the shortcuts remain on Mac.
**Migration**: None.

### Requirement: Settings on iOS
**Reason**: The Mac Settings remain the only presentation.
**Migration**: None.

### Requirement: Lifecycle on iOS
**Reason**: The Mac lifecycle is covered by `app-lifecycle`.
**Migration**: None.

### Requirement: Ollama engine on the local network
**Reason**: Specific to iOS local network access; on Mac, the Ollama address remains configurable.
**Migration**: None.

### Requirement: Background refresh on iOS
**Reason**: iOS background tasks removed; the Mac refreshes as long as the app runs.
**Migration**: None.

### Requirement: Daily digest in the background on iOS
**Reason**: iOS background tasks removed; the Mac's background digest (window closed) is unchanged.
**Migration**: None.
