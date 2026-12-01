# Design

## Context

The engines share the `Summarizer` protocol (`CairnCore/Sources/CairnCore/Summarizer.swift`). `DigestSettings.summarizer()` (`App/DigestViews.swift`) picks the engine from `UserDefaults` and also returns its display name. The daily digest and the article summary both go through it, so an added engine serves both.

Cairn is sandboxed and ad hoc signed. The sandbox prevents two things: running `~/.local/bin/claude`, and letting that process read its login (in `~/.claude` and the keychain). A child launched by a sandboxed app inherits its sandbox. The SwiftData database and the settings live in `~/Library/Containers/<bundle id>/Data/…`. Outside the sandbox, the app no longer sees them.

## Goals / Non-Goals

**Goals:**
- Two Claude engines interchangeable with the two local engines, without touching the callers.
- No tools on the Claude Code side: the content of an article must not be able to trigger an action on the Mac.
- Leave the sandbox without losing data, with a way back to the previous version.

**Non-Goals:**
- Streaming the summary: the interface already waits for the full text.
- Reusing the plan's OAuth token directly from Cairn. Anthropic's terms forbid it, hence going through the CLI.
- Managing several API keys or several accounts.

## Decisions

**1. Claude Code: launch the CLI with `Process`, all tools turned off.**
Command: `claude -p --output-format json --tools "" --strict-mcp-config --disable-slash-commands --no-session-persistence --setting-sources ""`, plus `--model <m>` if a model is set. The prompt goes through stdin (no argument size limit). The working directory is an empty temporary folder.
- `--tools ""` and `--strict-mcp-config` with no config: no built-in tools and no MCP. This answers the "article that tries to hijack Claude Code" scenario.
- `--setting-sources ""`: neither the user's hooks nor settings apply (for example hooks that rewrite commands).
- No `--bare`: this mode skips reading the keychain and only accepts `ANTHROPIC_API_KEY`, so it would not work with the plan.
- `ANTHROPIC_API_KEY` is removed from the child's environment, so that it necessarily uses the signed-in account.
- We read the JSON response: `result` if `is_error` is false. Otherwise, a message that mentions login gives the "not signed in" error, and any other failure gives the error text. 300 s timeout, then `terminate()`.
- The CLI path is configurable. By default it is the first that exists among `~/.local/bin/claude`, `/opt/homebrew/bin/claude` and `/usr/local/bin/claude`. A GUI app does not inherit the shell's `PATH`.
- Rejected alternative: the Claude Agent SDK. It does not exist in Swift and would add Node or Python.

**2. Claude API: plain HTTP with `URLSession`.**
There is no official Anthropic SDK in Swift, so plain HTTP, modeled on `OllamaSummarizer`. The request: `POST https://api.anthropic.com/v1/messages` with the `x-api-key`, `anthropic-version: 2026-10-21` and `content-type: application/json` headers. The body contains `model`, `max_tokens: 16000` and a single `user` message.
- The model is configurable, `claude-haiku-5-5` by default (summarizing is a light task and the API is billed per token). The user can choose `claude-sonnet-5-5` or `claude-opus-5-5`.
- Server fallback on refusal: `anthropic-beta: server-side-fallback-2026-07-01` header and `fallbacks: "default"`. We check `stop_reason`: `refusal` becomes an explicit error.
- The text is the concatenation of the `type == "text"` blocks.
- HTTP errors match the Settings messages: 401 → invalid key, 402 → billing, 404 → model not found, 429 and 529 → limit reached or service overloaded, anything else → `httpStatus`.

**3. API key in the keychain, with `Credentials`.**
We reuse `Credentials.save/login/remove` with the host `api.anthropic.com` (service "Cairn — api.anthropic.com"). This is the same mechanism as site logins, with no new keychain code. The key never enters `UserDefaults`, so never `Backups.settingKeys`.

**4. Leaving the sandbox.**
- `project.yml`: we remove `app-sandbox`, `network.client`, `files.user-selected.read-write`, `files.bookmarks.app-scope` and the `mach-lookup` exception, which only make sense under the sandbox. We keep `cs.disable-library-validation`, needed for Sparkle with ad hoc signing. In the Info.plist, we remove `SUEnableInstallerLauncherService`.
- The database has an explicit location: `~/Library/Application Support/<bundle id>/default.store`. The default folder outside the sandbox would be `~/Library/Application Support/default.store`, shared with other apps and common to Cairn and Cairn Dev. The bundle id keeps the Dev/prod separation that containers provided. `CairnStore.container` takes an optional URL, and tests stay in memory.

**5. Carry-over from the container, at launch, before opening the database.**
A CairnCore function, testable with two temporary folders, does this: if the new database does not exist and `~/Library/Containers/<bundle id>/Data/Library/Application Support/default.store` exists, it copies `default.store`, `-wal` and `-shm`. It copies without moving: the old container stays intact, and a downgrade finds its data again.
For the settings: if `UserDefaults` does not yet have the `sandboxDataImported` key, we read `…/Containers/<bundle id>/Data/Library/Preferences/<bundle id>.plist` and copy over each absent key, then set `sandboxDataImported`. The backup folder bookmark is part of it. A security-scoped bookmark also resolves outside the sandbox (`startAccessingSecurityScopedResource` then returns false, which is not a problem).

**6. Settings.**
`DigestSettings.Engine` gains `claudeCode` and `claudeAPI`. As with Ollama, only the chosen engine's fields are shown:
- Claude Code: CLI path, model.
- Claude API: key `SecureField` (saved to the keychain on validation), model.

The two model menus are identical: Haiku (default), Sonnet, Opus. Claude Code stores the alias (`haiku`, `sonnet`, `opus`), the API the full identifier.

The section footer says that the content of summarized articles is sent to Anthropic. The display names are "Claude Code (<model>)" and "Claude API (<model>)". The new `UserDefaults` keys (CLI path, models) go in `Backups.settingKeys`.

## Risks / Trade-offs

- [Leaving the sandbox: Cairn can read everything in the user account] → This is an explicit user choice. Claude Code's tools stay turned off, so an article cannot trigger anything.
- [The JSON format or the CLI options change between versions] → If parsing fails, we show the raw message instead of failing silently. The options used are documented in `claude --help`.
- ["Not signed in" detection relies on the error text] → shortcut. At worst, the CLI's raw message is shown, which remains understandable.
- [The backup bookmark does not resolve outside the sandbox] → The Backup section already shows the folder as not found, and the user chooses it again.
- [Cost: Opus 5.5 remains selectable on the API, 40 times more expensive than Haiku 5.5] → Haiku is the default, and the model is configurable.
- [Articles go to Anthropic] → The warning is in Settings, and no Claude engine is chosen by default.

## Migration Plan

1. The non-sandboxed version ships with the usual release. Sparkle installs without the launcher service, since the app is no longer sandboxed.
2. At first launch, the carry-over copies the database and the settings.
3. Rollback: reinstall the previous version. It reads its container again, which was not touched, but loses what was done since.
4. Before the release, verify on Cairn Dev (`dev.cairn.Cairn.debug`, disposable data) that the carry-over works with a real container.
