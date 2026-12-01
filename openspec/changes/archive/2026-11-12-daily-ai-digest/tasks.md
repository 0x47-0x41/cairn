# Tasks

## 1. Model and logic in CairnCore

- [x] 1.1 Add the `Digest` model (`createdAt`, `text`, `items` JSON of `DigestItem` title/source/link, `engine`, default values) and register it in `CairnStore.container`; verify with a test that inserts and re-reads a `Digest` in memory (decoded items identical)
- [x] 1.2 Add `Digest.isDue(now:time:lastAttempt:calendar:)`; verify with tests: before the time → false, after the time with no attempt → true, attempt already made today (success or failure) → false, three days missed → true only once, time moved to the past → true
- [x] 1.3 Add `Library.digestArticles(context:now:)` (articles with `publishedAt` in the previous 24 h, newest to oldest); verify with a test with articles at 1 h, 23 h and 25 h
- [x] 1.4 Add `Library.digestPrompt(for:)` (instructions in French, source + title + excerpt of `plainText` truncated to ~200 characters, total budget ~6,000 characters, beyond that titles only then omission); verify with tests: a short article appears in full, 500 articles stay under the budget
- [x] 1.5 Add `Library.purgeDigests(context:olderThan:now:)`; verify with a test: with 7 days, an 8-day-old digest is deleted and a 6-day-old one stays

## 2. AI engines

- [x] 2.1 Add the `Summarizer` protocol and `OllamaSummarizer(baseURL:model:session:)` (`POST /api/generate`, `stream: false`, 300 s timeout, errors "Ollama server unreachable" and "model not found" via `CairnError`); verify with `StubProtocol` tests: response read, request body correct, 404 → model not found, connection refused → unreachable
- [x] 2.2 Add `AppleSummarizer` (`FoundationModels`: check `SystemLanguageModel.default.availability` with a French message per reason, then `LanguageModelSession.respond`); verify that `swift build` passes and that the translation of the unavailability reasons is covered by a test
- [x] 2.3 Verify that the sandboxed app reaches `http://localhost:11434`; if ATS blocks it, add `NSAllowsLocalNetworking` in `project.yml` (Info.plist properties) then regenerate the project; verify with a real Ollama digest launched from the app

## 3. Scheduling in the app

- [x] 3.1 Add `isDigesting` and `makeDigest()` to `AppState` (records `digestLastAttempt`, refreshes, selects, stops when there are no articles, picks the engine from the settings, inserts the `Digest`, purges, saves; error → `message`); verify by launching the app: a digest appears, and with Ollama stopped the "Ollama server unreachable" alert is shown with no digest saved
- [x] 3.2 Call `purgeDigests` in `launch()` and, after the first refresh, start the loop that checks `isDue` every minute; verify by launching the app after the set time (catch-up) then by setting the time one minute later (trigger while the app is open)
- [x] 3.3 Add the "Generate Digest Now" command to the menu, disabled during `isDigesting`; verify that it produces a digest even after an attempt today

## 4. Interface

- [x] 4.1 Add the `Settings` scene with `SettingsView` (time, engine, Ollama address and model disabled outside Ollama, retention 1…90 days) on `@AppStorage` with the design's default values; verify on screen via ⌘, that the settings persist after a relaunch
- [x] 4.2 Add `SidebarItem.digests` ("Daily digests"), the digest list (date + time, newest first) and `DigestView` (Markdown then links to the articles; empty state with the time of the next digest); verify on screen that a link opens the article in the browser and that the remembered selection tolerates the new entry
- [x] 4.4 Allow deleting a digest (trash button above the reading pane, like an article's actions, "Delete digest…" context menu and the Delete key in the list, with confirmation); verify in the app that after confirmation the digest disappears and the next one is shown, and that cancelling keeps it
- [x] 4.5 Add `OllamaSummarizer.installedModels()` (`GET /api/tags`, same errors as generation) and replace the Settings model field with a list of these models (refreshable, current model kept and marked "not installed" if missing, message if the server is unreachable); verify with a `StubProtocol` test and in the app that the list shows the models from `ollama list`
- [x] 4.6 Present retention like the time (label, numeric field + arrows, "days"), bounded to 1…90; verify in the app that an entry of 30 is kept and that 200 becomes 90
- [x] 4.7 Add a "Generate a digest" button on the right of the digest list column, like the article list buttons, disabled during a digest; verify in the app that it produces a digest at the top of the list and is disabled during generation
- [x] 4.8 Add `Library.search(_:in: [Digest])` and the search field of the digest list (same location and ⌘F as articles, cleared when the entry changes) and the highlighting (excerpt highlighted under each row via `Library.snippet(for:in: Digest)`, term highlighted in the displayed digest); verify with tests and in the app that a search filters the list and highlights the term
- [x] 4.3 Update the README (daily digest, engines, settings); verify that the section describes the actual default values

## 5. Integration

- [x] 5.1 Run `swift test` in `CairnCore` and the app build; verify that everything passes
- [x] 5.2 Walk through the scenarios of `specs/daily-digest/spec.md` in the app (Apple then Ollama); verify that each behaves as described

## Workflow follow-up

- Archive the change once validated (`/opsx:archive`).
