# Requirements: Clerk Contact Report Generator

## Functional Requirements
- Windows GUI using PyQt + PyQtDarkTheme
- User selects CSV file and output directory
- Generates PDF and DOCX reports per the provided specification
- If output files exist, prompt user to delete or back up (backup inside output dir, increment filename if needed)
- Documentation folder with system design, recommendations, report specs, and change requests
- Button to open documentation folder
- Button to submit change requests (multiline input, timestamped, appended to file)
- Settings dialog for default output/backup locations (overridable per run)
- All data/settings/logs stored in app folder for portability
- No internet required; runs from USB drive
- Distributed as a single-file executable (PyInstaller)

## Non-Functional Requirements
- Platform: Windows 10/11, Python 3.9+
- Dependencies: PyQt, PyQtDarkTheme, reportlab, python-docx, etc. (bundled for offline use)
- Performance: Handles large CSVs efficiently
- Robustness: Graceful error handling
- Extensibility: Modular code for easy updates

## Verification
- Test all user flows: report generation, output/backup handling, documentation access, change request submission
- Confirm PDF output matches specification
- Confirm DOCX output is as close as possible to PDF (document limitations in README if not)
- Validate documentation folder and change request file creation/updates
- Confirm app runs fully from USB with no internet or external dependencies

## Attachments
- [pdf_report_specification.md](../.github/requirements/pdf_report_specification.md)
- [sample_data.csv](../sample_data.csv)
