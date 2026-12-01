# Proposal

## Why

Local models (Apple Intelligence, Ollama) give mediocre summaries. The user has a Claude Team plan and wants to use it for summaries, and also to be able to go through an Anthropic API key.

## What Changes

- Two new AI engines in Settings, in addition to Apple Intelligence and Ollama:
  - **Claude Code**: Cairn launches the `claude` CLI installed on the Mac, non-interactively and with no tools at all. The summary goes through the account signed in to Claude Code (the Team plan), with no key to enter.
  - **Claude (API)**: Cairn calls Anthropic's Messages API with an API key entered in Settings and kept in the macOS keychain. It is billed per use, outside the plan.
- For these two engines, the content of articles goes to Anthropic. Settings say so, and these engines are never chosen by default.
- **BREAKING (technical)**: Cairn leaves the App Sandbox. A sandboxed app can neither launch `~/.local/bin/claude` nor let it read its login. At first launch outside the sandbox, Cairn carries over its database, settings and backup folder from the old container, without deleting anything.
- The sandbox-specific Sparkle config (installer launcher, mach-lookup exceptions) is removed.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `daily-digest`: "AI engine choice" goes from two to four engines, and the rule "the content is not sent to any other service" becomes specific to local engines. "Summary failure" adds the Claude-specific causes.
- `article-summary`: "Summarize the displayed article" names the four engines.
- `app-lifecycle`: new requirement, carry over the data from the old sandbox container at first launch.

## Impact

- `CairnCore/Sources/CairnCore/Summarizer.swift`: `ClaudeCodeSummarizer` (Process) and `AnthropicSummarizer` (URLSession), with tests on stubs.
- `CairnCore/Sources/CairnCore/CairnError.swift`: new errors (CLI not found, CLI not signed in, missing or invalid key, quota, refusal).
- `CairnCore/Sources/CairnCore/Models.swift`: explicit database location outside the container.
- `App/DigestViews.swift`: engine choice, Claude settings, notice that content is sent to Anthropic.
- `App/Credentials.swift`: API key storage.
- `App/Backups.swift`: new backed-up setting keys (never the API key).
- `project.yml` / `App/Cairn.entitlements`: sandbox removed, Sparkle config simplified.
- Migration at launch (`App/CairnApp.swift` or `AppState`), and `README.md` (database path).
