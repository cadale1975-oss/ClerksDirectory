# Project Plan: Clerk Contact Report Generator

## Overview
A portable, offline-capable Python (PyQt + PyQtDarkTheme) Windows GUI application for generating Master Clerk Contact List reports (PDF/DOCX) from a user-selected CSV, managing output/backup directories, and providing documentation and change request features. The app is designed to run from a USB drive with no internet connection.

## Key Features
- Windows GUI (PyQt + PyQtDarkTheme)
- User selects CSV and output directory
- Generates PDF and DOCX reports per provided specification
- Handles output/backup directory management with user prompts
- Documentation and change request management via GUI
- All data/settings stored in app folder for portability
- Distributed as a single-file executable (PyInstaller)

## Documentation Structure
- Each documentation type (requirements, recommendations, report specs, change requests) is a separate Markdown file in `system_documentation/`.
- README includes summary, usage, limitations, and attachment list.

## Attachments
- [pdf_report_specification.md](../.github/requirements/pdf_report_specification.md)
- [sample_data.csv](../sample_data.csv)

## Next Steps
- Review requirements and report specification
- Make any desired adjustments to the report specification
- Implementation will not begin until explicitly requested
