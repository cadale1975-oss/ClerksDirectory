# PDF Report Layout Specification

See the authoritative version in `.github/requirements/pdf_report_specification.md`.

---

(You may edit this file to propose or track changes to the report specification. The application will use the latest version in this folder for implementation.)

## Table of Contents (TOC)

At the top of the first page, immediately under the report name, include a Table of Contents listing all county names in the order they appear in the report (sorted by CountyNumber, then name as in the spec). Each county name in the TOC is a clickable link:

- **PDF output:** Each county name is a clickable internal link (PDF bookmark) that jumps to the corresponding county page.
- **DOCX output:** Each county name is a Word hyperlink/bookmark that jumps to the corresponding county section.
- The TOC uses the same font, size, and spacing as the rest of the report (no special formatting).
- The TOC is included in both PDF and DOCX outputs.

---

## Attachments
- [Original PDF Report Specification](../.github/requirements/pdf_report_specification.md)
- [sample_data.csv](../sample_data.csv)
