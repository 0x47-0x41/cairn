# Proposal

## Why

The daily digest is produced automatically every day, with no way to stop it: a user who does not use it still pays one call to the AI engine per day, local or Ollama, and sees their digest list fill up.

## What Changes

- An "Automatic digest" switch in the Daily digest section of Settings, enabled by default (current behavior).
- Disabled: no digest is produced automatically, neither at the set time nor as a catch-up at launch, hence no "digest ready" notification.
- Unchanged when it is disabled: on-demand generation ("Generate a digest" button, "Generate Digest Now" menu), the "Daily digests" sidebar entry, the digests already produced and their retention.
- When disabled, the digest time and the notification switch are greyed out in Settings, and the empty digests pane no longer announces a time for the next digest.
- Re-enabled after the set time, with no attempt that day, today's digest is produced right away, as when the time is moved earlier.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `daily-digest`: new automatic digest switch; the set time and the launch catch-up only apply when it is enabled; Settings and the pane without a digest reflect its state.

## Impact

- `App/DigestViews.swift`: setting key and default value (`DigestSettings`), switch and greying out in `SettingsView`, empty pane text (`DigestDetail`).
- `App/AppState.swift`: no change expected, the scheduling loop going through `DigestSettings.isDue`.
- No impact on `CairnCore`, the data or manual generation.
