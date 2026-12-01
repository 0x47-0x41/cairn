# Tasks

## 1. Setting and scheduling

- [x] 1.1 Add the `digestEnabled` key to `DigestSettings` (true by default) and make `isDue` return false when it is false; check in Cairn Dev that with the setting disabled and a time already passed with no attempt today, no digest is produced within the minute nor at launch
- [x] 1.2 Check that "Generate a digest" still produces a digest when the setting is disabled
- [x] 1.3 Check that re-enabling the setting after the time, with no attempt that day, produces today's digest within the minute

## 2. Interface

- [x] 2.1 Add the "Automatic digest" switch at the top of the Daily digest section of `SettingsView`, grey out the time and "Notify me when the digest is ready" when it is disabled, adapt the section footer; check on a screenshot that the window keeps its height and that retention stays editable
- [x] 2.2 Display "Automatic digest turned off." in the pane without a digest (`DigestDetail`) when the setting is disabled, and check on a screenshot

## 3. Integration

- [x] 3.1 Build the app (`xcodebuild -scheme Cairn -destination 'platform=macOS' -derivedDataPath build build`) and check `BUILD SUCCEEDED`
