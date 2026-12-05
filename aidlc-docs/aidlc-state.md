# AI-DLC State Tracking

## Project Information

- **Project Type**: Brownfield
- **Start Date**: 2026-09-26
- **Current Stage**: INCEPTION - Reverse Engineering

## Workspace State

- **Existing Code**: Yes
- **Programming Languages**: Python (3.9+), PyQt6, Markdown rendering
- **Build System**: setuptools (pyproject.toml), pip, PyInstaller
- **Project Structure**: Single-package desktop application with layered/hexagonal architecture (domain/services/ui
  layers)
- **Reverse Engineering Needed**: Yes (no prior reverse-engineering artifacts found)
- **Workspace Root**: /home/clinton/PycharmProjects/PyMarkdownEditor
- **Assets Found**: `pymd/` (application package), `tests/` (pytest suite), `gh-pages/` (separate marketing site, out of
  scope for AI-DLC Python workflow), `aidlc-framework/` (git submodule)

## Code Location Rules

- **Application Code**: Workspace root (NEVER in aidlc-docs/)
- **Documentation**: aidlc-docs/ only
- **Structure patterns**: See code-generation.md Critical Rules (in aidlc-framework/.aidlc-rule-details/)

## Extension Configuration

| Extension              | Enabled | Enforcement | Decided At                      |
|------------------------|---------|-------------|---------------------------------|
| Security Baseline      | Pending | TBD         | Requirements Analysis (pending) |
| Property-Based Testing | Pending | TBD         | Requirements Analysis (pending) |

*Note: Both extensions were reset to pending state (2026-09-26) because Requirements Analysis has never executed. They
will be properly opted into or out of during the Requirements Analysis stage.*

## Stage Progress

### INCEPTION PHASE

- [x] Workspace Detection (COMPLETED 2026-09-26)
- [x] Reverse Engineering (COMPLETED 2026-09-27 — artifacts in `aidlc-docs/inception/reverse-engineering/`)
- [ ] Requirements Analysis (NOT STARTED)
- [ ] User Stories (NOT STARTED)
- [ ] Workflow Planning (NOT STARTED)
- [ ] Application Design (NOT STARTED)
- ~~Units Generation~~ (SKIP — to be determined during Workflow Planning)

### CONSTRUCTION PHASE

- [ ] Functional Design (NOT STARTED)
- [ ] NFR Requirements (NOT STARTED)
- [ ] NFR Design (NOT STARTED)
- [ ] Infrastructure Design (NOT STARTED)
- [ ] Code Generation (NOT STARTED)
- [ ] Build and Test (NOT STARTED)

### OPERATIONS PHASE

- [ ] Operations (PLACEHOLDER)
