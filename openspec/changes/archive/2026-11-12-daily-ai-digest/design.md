# Design

## Context

See proposal.md (Why) and specs/daily-digest/spec.md. The app is a macOS 27 RSS client in SwiftUI + SwiftData (CloudKit-compatible schema, but no iCloud container today). The business logic lives in `CairnCore` (`Library`, tested by `LibraryTests` with `StubProtocol` for the network); `AppState` orchestrates launch, refresh and error messages. Per-Mac settings are in `UserDefaults` (`@AppStorage`, cf. `TextScale`). The app is sandboxed with `network.client`.

## Goals / Non-Goals

**Goals:**
- Logic (selection, prompt, due time, purge, Ollama engine) in `CairnCore`, testable without a real AI.
- No new dependency.

**Non-Goals:**
- Running while the app is closed (no login item / LaunchAgent).
- System notification when the digest is ready.
- Digest per folder or per cairn; text streaming; remote engines (Claude, OpenAI).
- Syncing digests between Macs.

## Decisions

**`Digest` model (SwiftData).** Fields: `createdAt: Date`, `text: String` (Markdown produced by the engine), `items: Data` (JSON `[DigestItem]`: title, source, link), `engine: String`. Default values everywhere, like the other models. Articles are copied rather than linked: they are purged at 30 days independently, and a many-to-many relationship adds nothing here. Added to `CairnStore.container` (automatic lightweight migration: new entity).

**Due time computed, not stored in the database.** `UserDefaults["digestLastAttempt"]` holds the date of the last attempt (success, no articles or failure). Pure function in `CairnCore`: `Digest.isDue(now:, time:, lastAttempt:, calendar:) -> Bool` = "today's set time has passed and `lastAttempt` is earlier than it". This covers catch-up, missed days (a single digest) and a change of the set time. Alternative rejected: look in the database for a `Digest` from today — it does not mark failures or days without articles, so it would retry in a loop.

**Scheduling: check every minute.** A `Task` started by `AppState.launch()` after the first refresh loops `while true { if due { await makeDigest() }; try await Task.sleep(for: .seconds(60)) }`. Simpler and more robust than sleeping until the exact time (sleep, time zone or set-time changes). Negligible cost.

**Production (`AppState.makeDigest()`).** `isDigesting` guard (disables the command). Records the attempt, calls `refresh()`, selects the articles with `publishedAt` in `(now − 24 h, now]` via `Library.digestArticles(context:now:)`, and stops without calling the AI if the list is empty. Otherwise builds the prompt, calls the engine, inserts the `Digest`, purges, saves. Error → `message` (existing alert).

**Engines: minimal protocol.** `protocol Summarizer { func summarize(_ prompt: String) async throws -> String }` in `CairnCore`.
- `AppleSummarizer`: `FoundationModels` — checks `SystemLanguageModel.default.availability` and translates each unavailability reason into a French message, then `LanguageModelSession(instructions:).respond(to:)`.
- `OllamaSummarizer(baseURL:, model:, session: URLSession)`: `POST {baseURL}/api/generate` with `{"model", "prompt", "stream": false}`, reads `response`. Errors: connection refused → "Ollama server unreachable", HTTP 404 → "model not found". `URLSession` injectable for tests with `StubProtocol`.
Alternative rejected: a single engine. The user wants Apple by default and Ollama as an option.

**Prompt.** Instructions: "Summarize the following articles in French, group related topics, in Markdown, without making things up." Then one line per article: source, title, excerpt (`Library.plainText` of the content, truncated). The Apple model's budget is small (context window of a few thousand tokens): the excerpt is limited to ~200 characters and the total prompt to ~6,000 characters (4,096-token window, response included); beyond that, the remaining articles contribute only source and title, then are omitted from the prompt (but stay in the displayed list). Same prompt for Ollama, to keep a single path. The article list displayed under the digest is built by the code, not by the model: links are always right.

**Settings.** `@AppStorage`: `digestTime` (minutes since midnight, default 480), `digestEngine` (`apple` | `ollama`), `ollamaURL` (default `http://localhost:11434`), `ollamaModel` (default `llama3.2`), `digestRetentionDays` (default 7, 1…90). New scene `Settings { SettingsView() }` (⌘, provided by SwiftUI): `DatePicker(.hourAndMinute)`, an engine `Picker`, a `TextField` for the address and a `Picker` of installed models (`GET /api/tags`, re-read by `.task(id:)` on engine + address, and by a Refresh button) disabled outside Ollama; the retention as `TextField(value:format: .number)` + `Stepper` without a label, like the `DatePicker` time field.

**Purge.** `Library.purgeDigests(context:, olderThan days:, now:)` on `createdAt`, called at launch (next to `purge`) and after each digest.

**Display.** `SidebarItem.digests` (a "Daily digests" row under "All articles"). In `ContentView`, when this entry is selected, the middle column lists the `Digest`s (`@Query` sorted by `createdAt` descending, date + time label) and the detail shows `DigestView`: `Text(AttributedString(markdown:))` of the text, then the `DigestItem`s as `Link`s. Empty: "Next digest at HH:MM". The "Generate Digest Now" command is added to the View menu next to "Refresh".

## Risks / Trade-offs

- [Apple model context window] → prompt bounded by characters; very busy days are summarized mostly by titles. Ollama does not benefit from a larger budget (shortcut, to widen if needed).
- [ATS blocks `http://localhost`] → check at implementation; verified: the sandboxed app reaches `http://localhost` without an ATS exception.
- [Mac asleep at the scheduled time] → the loop detects the due time in the first minute after wake.
- [Slow Ollama response] → `URLRequest` timeout raised to 300 s; the command stays disabled during that time.
- [If CloudKit is enabled later] → each Mac would produce its own digest, duplicated by sync. Out of scope today.

## Migration Plan

New SwiftData entity: automatic lightweight migration, nothing to do. Rollback: removing `Digest` from the container deletes the entity.
