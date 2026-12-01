# Design

## Context

The OPML export goes through `Library.exportOPML` (data) and `OPMLDocument` + `fileExporter` (app). The articles of a cairn are displayed by decreasing keep date. See proposal.md.

## Goals / Non-Goals

**Goals:** a Markdown file readable as is, produced by `CairnCore` so it can be tested.

**Non-Goals:** HTML or PDF export; full article content; export of a single tag or of several cairns at once; reimport.

## Decisions

- **`Library.markdown(for:now:)` returns a `String`.** Dates in French (`fr_FR`), like the interface. Title brackets escaped so as not to break the link.
- **`OPMLDocument` becomes `ExportDocument`, which accepts OPML and Markdown.** A single document type for both exports; the `fileExporter`'s `contentType` chooses the extension. Rejected alternative: a second, identical document type.

## Risks / Trade-offs

- [A title or note containing Markdown is interpreted by the reader] → acceptable: it is user or feed text, readable even if poorly rendered.
