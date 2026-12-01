# Design

## Context

`App/` is shared by two XcodeGen targets (`Cairn` macOS, `Cairn iOS`). The differences go through `#if os(iOS)` / `#if os(macOS)` in 10 files; `BackgroundRefresh.swift` is entirely iOS. `CairnCore` contains nothing iOS-specific. See proposal.md for the motivation.

## Goals / Non-Goals

**Goals:**
- A single macOS target, without platform conditional code in `App/`.
- Strictly identical Mac behavior (build, data, app identifier).

**Non-Goals:**
- Refactoring or simplifying the Mac code beyond what the removal of iOS makes dead.
- Rewriting the git history, `CHANGELOG.md` or the archived changes.

## Decisions

- **Deletion rather than `git revert`**: the iOS app (#6) was followed by commits touching the same code (#8, #11). Reverting would also undo Mac features. We remove the iOS code by hand, file by file.
- **Keep the macOS branch, remove the guards**: for each `#if os(macOS) A #else B #endif`, we keep `A` without a directive; for `#if os(iOS) … #endif`, we delete the block. Keeping useless guards would suggest that another platform exists.
- **Code that became dead**: what only existed for iOS is deleted with it (`BackgroundRefresh`, `AppState.runInBackground`, the `inBackground: true` path of `makeDigest` if it has no Mac caller left, the iPad sharing wrappers, the `horizontalSizeClass` environment). What is still used by the Mac stays, even if it was introduced with iOS (e.g. the shared add-subscription form, the Display section of Settings).
- **`Config/`**: `Signing.xcconfig` only serves the iOS target; it is deleted along with the `.gitignore` entry for `Local.xcconfig`. The local file `Config/Local.xcconfig` (unversioned, contains the team identifier) is pointed out to the user rather than deleted outright.
- **`ios-app` spec**: all its requirements become REMOVED; after archiving, the empty `openspec/specs/ios-app` folder is deleted.

## Risks / Trade-offs

- [An `#else` branch actually contained code useful to the Mac] → review each block, then macOS build and app launch.
- [The `CairnCore` tests do not cover `App/`] → manual verification: add a subscription, read, share, full article, summary, Settings.
- [The generated Xcode project keeps the old iOS scheme] → `xcodegen` regenerates `Cairn.xcodeproj` (unversioned).

## Migration Plan

No data migration. People who installed the iOS app keep it until it expires; their subscriptions remain exportable as OPML from the app as long as it runs. Rollback: `git revert` of this change's commit.
