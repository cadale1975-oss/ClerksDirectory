

# Workspace-specific Copilot Instructions (Clerks Directory)

## Project Overview
This project delivers a portable, offline-capable Python (PyQt + PyQtDarkTheme) Windows GUI application for generating Master Clerk Contact List reports (PDF/DOCX) from a user-selected CSV, managing output/backup directories, and providing documentation and change request features. The app is designed to run from a USB drive with no internet connection.

---

## Checklist for Implementation

- [x] **Verify copilot-instructions.md exists in .github**

- [ ] **Clarify Project Requirements**
	- Confirm project type: Python, PyQt, PyQtDarkTheme, portable Windows GUI app.
	- Confirm all requirements, user flows, and technical constraints as described in the latest plan (see system_documentation/ and temp/temp).
	- The PDF report specification (system_documentation/pdf_report_specification.md) is the single source of truth for all report layout, including the Table of Contents (TOC) at the top of the document.

- [ ] **Scaffold the Project**
	- Ensure requirements are confirmed.
	- Use projectType parameter for setup if available.
	- Run scaffolding in the current directory.
	- If no projectType, consult documentation or create structure manually.

- [ ] **Implement Core Features**
	- PyQt + PyQtDarkTheme GUI with modern dark interface.
	- CSV file picker and validation (required columns).
	- Output directory picker.
	- Output file handling: prompt to delete or back up existing PDF/DOCX; backup directory is always inside output dir; increment filename if needed.
	- Report generation: generate both PDF and DOCX per system_documentation/pdf_report_specification.md (including TOC and layout). If DOCX cannot match PDF layout, document limitations in README.
	- Completion notification with output location.

- [ ] **Implement Documentation & Change Request Features**
	- Create system_documentation/ folder in app directory for specs, recommendations, and report requirements.
	- Add GUI button to open documentation folder in Windows Explorer.
	- Add "Submit Change Request" button: multiline input, appends request (with timestamp) to change_requests.txt in documentation folder.
	- Add settings dialog for default output/backup locations (overridable per run).

- [ ] **Install Required Extensions**
	- Only install extensions specified by get_project_setup_info.

- [ ] **Compile the Project**
	- Install all dependencies (PyQt, PyQtDarkTheme, reportlab, python-docx, etc.).
	- Bundle all dependencies for offline use (PyInstaller single-file Windows executable).
	- Run diagnostics and resolve issues.
	- Check markdown files for relevant compile/run instructions.

- [ ] **Create and Run Task**
	- Use create_and_run_task if required (see VS Code docs).

- [ ] **Launch the Project**
	- Prompt user for debug mode; launch only if confirmed.

- [ ] **Ensure Documentation is Complete**
	- README.md and copilot-instructions.md must exist and be up to date.
	- system_documentation/pdf_report_specification.md must include the TOC and all authoritative layout details.
	- Document any DOCX layout limitations in README.
	- Remove all HTML comments from copilot-instructions.md before finalizing.

---

## Execution Guidelines

### Progress Tracking
- Use available tools to track progress through this checklist.
- Mark each step complete and add a summary.
- Read current todo list status before starting each new step.

### Communication Rules
- Avoid verbose explanations or printing full command outputs.
- If a step is skipped, state that briefly (e.g. "No extensions needed").
- Do not explain project structure unless asked.
- Keep explanations concise and focused.

### Development Rules
- Use '.' as the working directory unless user specifies otherwise.
- Avoid adding media or external links unless explicitly requested.
- Use placeholders only with a note that they should be replaced.
- Use VS Code API tool only for VS Code extension projects.
- Once the project is created, it is already opened in Visual Studio Code—do not suggest commands to open this project in Visual Studio again.
- If the project setup information has additional rules, follow them strictly.

### Folder Creation Rules
- Always use the current directory as the project root.
- If running terminal commands, use the '.' argument to ensure the current working directory is used.
- Do not create a new folder unless the user explicitly requests it (besides .vscode for tasks.json).
- If scaffolding commands mention the folder name is not correct, inform the user to create a new folder and reopen it in VS Code.

### Extension Installation Rules
- Only install extensions specified by get_project_setup_info. Do not install any others.

### Project Content Rules
- If project details are not specified, assume a "Hello World" project as a starting point.
- Avoid adding links or integrations not explicitly required.
- Avoid generating media unless explicitly requested.
- If using media placeholders, note that they should be replaced with actual assets later.
- Ensure all generated components serve a clear purpose within the user's workflow.
- If a feature is assumed but not confirmed, prompt for clarification before including it.
- For VS Code extensions, use the VS Code API tool for relevant references and samples.

### Task Completion Rules
- Task is complete when:
	- Project is scaffolded and compiled without errors
	- copilot-instructions.md exists in .github
	- README.md is up to date
	- User is provided clear instructions to debug/launch the project

---

Work through each checklist item systematically.
Keep communication concise and focused.
Follow development best practices.
