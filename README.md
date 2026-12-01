<p align="center"><img src="docs/icon.png" width="128" alt="Cairn icon"></p>

# Cairn

A feed reader for your daily reading.

Gather your sources, skim what's new and keep the stones worth keeping, one cairn at a time.

## Requirements

- macOS 27 or later (Xcode 27)
- Xcode (first launch done: `sudo xcodebuild -runFirstLaunch`)
- [XcodeGen](https://github.com/yonaskolb/XcodeGen): `brew install xcodegen`

## Structure

- `CairnCore/`: Swift package with all the logic (SwiftData models, feed reading, OPML, retention, search) and its tests.
- `App/`: the SwiftUI Mac app (views and commands only).
- `project.yml`: Xcode project description. `Cairn.xcodeproj` is generated and not versioned.

## Languages

The app follows the macOS language: French, otherwise English. English is the default and the language of the code; the
French translations live in `App/Localizable.xcstrings` and `CairnCore/Sources/CairnCore/Localizable.xcstrings`. A new
visible string is written in English, then translated in the catalog.

## Commands

```sh
# Logic tests (the flag stops SwiftPM from rewriting Package.resolved without Sparkle)
cd CairnCore && swift test --only-use-versions-from-resolved-file && cd ..

# Generate the Xcode project, then build the app
xcodegen
xcodebuild -scheme Cairn -destination 'platform=macOS' -derivedDataPath build build

# Run the app
open "build/Build/Products/Debug/Cairn Dev.app"
```

To work in Xcode: `xcodegen && open Cairn.xcodeproj`.

The Debug build is called "Cairn Dev" (orange icon): it is a separate app from the installed one, with its own library
and settings, and both can run at the same time. To get your subscriptions into it, export them as OPML from Cairn and
import them in Cairn Dev.

Data is stored locally in
`~/Library/Application Support/dev.cairn.Cairn/default.store`
(`dev.cairn.Cairn.debug` for Cairn Dev).

Earlier versions of Cairn (with App Sandbox) kept it in
`~/Library/Containers/dev.cairn.Cairn/Data/`. On first launch, Cairn copies it over (articles, settings) without touching
that folder: you can delete it once everything is in place.

## Installation

Download the `.dmg` from [Releases](https://github.com/0x47-0x41/cairn/releases) and drag Cairn into Applications.
The app is not notarized by Apple: on first launch, macOS blocks it. Unblock it with

```sh
xattr -dr com.apple.quarantine /Applications/Cairn.app
```

After that, Cairn updates itself: it checks daily for a new release (with [Sparkle](https://sparkle-project.org)), and
"Check for Updates…" in the Cairn menu does it right away.

## Releasing

Commits follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `feat!:`).
On every push to `main`, release-please opens or updates a release PR (version + `CHANGELOG.md`).
Merging it creates the `vX.Y.Z` tag and the GitHub Release. Then, locally:

```sh
git pull && git checkout vX.Y.Z && scripts/release.sh   # Release build, DMG, attached to the release
```

The script also attaches `appcast.xml` to the release: it is the file Sparkle reads to offer the update. The DMG is signed
there with the EdDSA key kept in the publishing Mac's keychain: without that key, installed apps refuse any update.
Keep a copy somewhere safe (`generate_keys -x <file>`, a tool shipped with Sparkle).

## Subscriptions

"Add Subscription" (⌘N) accepts a feed address or just a site's (`example.com` is enough): Cairn looks for the feeds the
page declares, then the usual locations (`/feed`, `/rss`, `/atom.xml`…). If it finds several (articles, comments,
podcast…), it lets you choose. OPML import and export are in the File menu.

## Full article

When a feed only gives an excerpt, the "Full Article" button in the article bar downloads its page and keeps the main text
(without menus, ads or comments), using Firefox's Reader View extractor
([Readability.js](https://github.com/mozilla/readability), Apache 2.0). The text is kept with the article; the same button
goes back to the feed's content. In a subscription's menu, "Always load full articles" does it for every new article. The
article's site is contacted like a browser would, but without cookies, and none of its scripts run.
AI summaries use the full article when it is loaded.

## Daily digest

Every day at the set time (8 am by default), while the app is open, Cairn refreshes the subscriptions and has a local AI
summarize the articles published in the previous 24 hours. If the app was closed at that time, the digest is made at the
next launch. Digests appear in the "Daily digests" sidebar entry and are kept for 7 days by default. "View > Generate
Digest Now" runs it by hand. With "Notify me when the digest is ready" (Settings), a notification announces a digest made
while Cairn is not in the foreground; clicking it opens that digest.

Settings (⌘,): time, retention (1 to 90 days) and engine:

- **Apple** (default): the model built into the Mac, which needs Apple Intelligence turned on.
- **Ollama**: a local server (`http://localhost:11434` by default). Pick the model from the list installed on that server; install one with `ollama pull <model>`, then refresh the list.

Apple's model reads about 4,000 tokens: on busy days, only the first articles get an excerpt, the following ones only
contribute their title.

## Dependencies

Dependabot (`.github/dependabot.yml`) checks the `CairnCore` Swift packages weekly and opens a pull request for each new
version. Before merging: `cd CairnCore && swift test --only-use-versions-from-resolved-file`, then build the app.
