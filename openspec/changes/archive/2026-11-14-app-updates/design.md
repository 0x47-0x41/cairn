# Design

## Context

Cairn is sandboxed and ad hoc signed (no Apple developer account). `scripts/release.sh` builds the release app, makes a DMG of it and attaches it to the GitHub release created by release-please. `CFBundleVersion` is the commit count, hence increasing. See proposal.md.

## Goals / Non-Goals

**Goals:** updates verified and installed by the app, with no service to host.

**Non-Goals:** delta updates; beta channel; setting to turn off checking (Sparkle offers it in its window); notarization.

## Decisions

- **Sparkle 2 via Swift Package Manager, `SPUStandardUpdaterController` created at launch.** Sparkle's standard interface, localized. "Check for Updates…" command after "About Cairn", disabled while a check is in progress (`canCheckForUpdates`).
- **Sandbox: installer XPC service (`SUEnableInstallerLauncherService`) and mach-lookup exceptions `<bundle id>-spks` / `-spki`.** No download service: the app already has `network.client`.
- **Appcast published as a release file; `SUFeedURL` = `https://github.com/0x47-0x41/cairn/releases/latest/download/appcast.xml`.** GitHub redirects to the latest release: nothing to host or commit. The appcast only contains the latest version, which is enough (Sparkle only offers the most recent).
- **The DMG is EdDSA-signed by `sign_update`**; the private key lives in the keychain (created once by `generate_keys`), the public key in `project.yml`.
- **Cairn Dev: updater not started and command absent** (`#if DEBUG`).
- **Automatic checking enabled by default** (`SUEnableAutomaticChecks`): no question on the second launch.

## Risks / Trade-offs

- [Ad hoc signed app] → Sparkle validates the update by its EdDSA signature; the signing identity changes with each build, which Sparkle accepts when the EdDSA key is the same. To confirm on the first real update.
- [Loss of the private key] → no update would be accepted any more by installed apps; export it (`generate_keys -x`) and store it somewhere safe.
- [Private repository] → the appcast and the DMG would be inaccessible; the repository must be public.
- [The version installed today does not have Sparkle] → the first version with Sparkle is still installed by hand.
