# Changelog

## Unreleased

- Honor the selected file type when importing invoices and receipts. A customer
  invoice no longer needs specific words to keep its sales amount and buyer,
  and a reference in a supplier invoice or receipt cannot reverse its direction.
- Include the test package, helper, smoke script and three synthetic fixtures
  in the source distribution. CI checks test discovery from a fresh extraction.
- Choose CSV encoding, number format and column headers in the import form.
  Changing the file or settings clears the previous preview.
- Share Swedish and English header aliases between preview and direct parsing.
  Preserve quoted descriptions and reject duplicate column names.
- Report rows with missing or surplus cells so an unquoted decimal comma
  cannot silently change an amount. Reject commits with no valid rows.
- Return the workspace revision captured with the displayed preview. Reject
  an outdated commit if another tab has changed the import.

## 0.2.0 release candidate - 2026-07-12

- Added exact minor-unit accounting types and fail-closed posting gates.
- Replaced live JSON persistence with revisioned SQLite transactions.
- Added explicit legacy migration, verified backup, and atomic restore commands.
- Added byte-preserving import previews, duplicate review, and explainable matching.
- Blocked approval when original source evidence is unavailable and added an add-only attachment recovery flow.
- Added localhost Host/session/origin protections and immutable review history.
- Added privacy-safe immutable JSON/CSV/SIE 4I downloads.
- Added an accessible, responsive, provenance-first review workflow.

Release remains blocked on the qualified accounting review and official synthetic SIE validation recorded in `docs/release-checklist.md`.
