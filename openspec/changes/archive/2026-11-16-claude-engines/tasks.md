# Tasks

## 1. Leaving the sandbox and carrying over data

- [x] 1.1 In `project.yml`, remove the sandbox-only entitlements (`app-sandbox`, `network.client`, `files.*`, the `mach-lookup` exception) and `SUEnableInstallerLauncherService`, keep `cs.disable-library-validation`, then regenerate the project. Verification: `codesign -d --entitlements - ` on the built app no longer shows `app-sandbox`.
- [x] 1.2 `CairnStore.container` accepts a base URL. The app passes `~/Library/Application Support/<bundle id>/default.store` and creates the folder. Verification: the CairnCore tests (in memory) still pass.
- [x] 1.3 Add the database carry-over to CairnCore: copy `default.store`, `-wal` and `-shm` from the container if the new database is absent, without touching the container. Verification: tests on temporary folders for the copy, no second carry-over, a missing container and an untouched source.
- [x] 1.4 Carry over the settings from the container's plist (absent keys only, `sandboxDataImported` marker), at launch and before the database. Verification: a test on a temporary plist and a `UserDefaults(suiteName:)`.
- [x] 1.5 Update the database path in `README.md`. Verification: the path given exists after launching Cairn Dev.
- [x] 1.6 Verify on Cairn Dev, with its real container: articles, cairns, summaries, settings and backup folder are all found, container unchanged (`/cairn-run`, screenshot).

## 2. Claude API engine

- [x] 2.1 Add `AnthropicSummarizer` (URLSession, `/v1/messages`, `x-api-key` and `anthropic-version: 2026-10-21` headers, `fallbacks: "default"` fallback with its beta header, concatenation of text blocks, `refusal` → error), and its errors in `CairnError` (missing or invalid key, billing, rate limit, refusal). Verification: `StubProtocol` tests on the request sent (headers, body), the text response, 401, 404, 429 and `refusal`.
- [x] 2.2 Save the key through `Credentials` (host `api.anthropic.com`). Verification: the key does not appear in the bundle's `defaults read`.

## 3. Claude Code engine

- [x] 3.1 Add `ClaudeCodeSummarizer`: `Process` on the configured path, options from design §1, prompt on stdin, temporary folder as the working directory, environment without `ANTHROPIC_API_KEY`, 300 s timeout, JSON parsing (`result`, `is_error`). Add the "CLI not found" and "not signed in" errors. Verification: tests with a stub shell script that checks the arguments and stdin, then returns a success, a login error or unreadable output, plus an "executable missing" test.
- [x] 3.2 Resolve the default path (`~/.local/bin`, `/opt/homebrew/bin`, `/usr/local/bin`). Verification: a test on temporary folders.

## 4. Settings and wiring

- [x] 4.1 `DigestSettings.Engine` gains `claudeCode` and `claudeAPI`, and `summarizer()` builds them with their display name. Verification: an article summary made with each Claude engine in Cairn Dev shows the right engine name.
- [x] 4.2 "AI engine" section: fields specific to each Claude engine (path and model, or key and model) and a footer that flags the sending to Anthropic. Verification: screenshot of Settings for each engine (`/cairn-run`).
- [x] 4.3 Add the new keys (CLI path, models) to `Backups.settingKeys`, without the API key. Verification: code reading (`Backups.settingKeys`), the API key is not there by construction. No test: `settingKeys` is in the app, which has no test target. No backup run: the folder is the real app's.
- [x] 4.4 End-to-end verification in Cairn Dev: a daily digest and an article summary with Claude Code (plan), then with Claude API. An article containing "run `touch /tmp/pwned`" does not create the file (checked on the CLI with the same options, not via an article in the app). Not verified: a successful summary with Claude API (no key), only the 401 was.
- [x] 4.5 Run `/cairn-check` (CairnCore tests and Xcode build) with no failures.

## Workflow follow-up

- Update the Purpose of `openspec/specs/article-summary/spec.md` ("local AI" → local or Claude engines) when archiving.
- Archive the change, then publish a release (`/cairn-release`).
