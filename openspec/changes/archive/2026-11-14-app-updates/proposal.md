# Proposal

## Why

Each new version of Cairn is installed by hand: download the release's DMG, replace the app. Versions get missed, and fixes arrive late.

## What Changes

- Cairn embeds Sparkle 2: it checks for updates automatically (once a day) and offers "Check for Updates…" in the Cairn menu.
- An update found is shown with Sparkle's standard window; once installed, Cairn restarts on the new version.
- Each release publishes, next to the DMG, a signed (EdDSA) `appcast.xml`; the app reads `releases/latest/download/appcast.xml` of the GitHub repository, which must be public.
- Cairn Dev never updates itself (it would be replaced by the release app).

## Capabilities

### New Capabilities

- `app-updates`: app updates through Sparkle.

### Modified Capabilities

None.

## Impact

- `project.yml`: Sparkle package, `SUFeedURL`, `SUPublicEDKey`, `SUEnableInstallerLauncherService`, `SUEnableAutomaticChecks` keys, sandbox mach-lookup exceptions.
- `App/CairnApp.swift`: Sparkle controller and menu command.
- `scripts/release.sh`: DMG signing and `appcast.xml` attached to the release.
- EdDSA private key in the keychain of the release machine (to be backed up).
