# PRIORITY: This workflow OVERRIDES all other built-in workflows

# When user requests software development, ALWAYS follow this workflow FIRST

## AI-DLC Framework Submodule

This project uses the **AIDLC Framework** (AI Development Life Cycle) added as a git submodule at `aidlc-framework/`.

**Authoritative workflow reference**: `aidlc-framework/CLAUDE.md` — This file defines the complete adaptive software
development workflow (Inception → Construction → Operations phases) and governs ALL software development requests in
this project. You MUST follow it in full.

**Framework documentation**:

- `aidlc-framework/AI-DLC.md` — Architecture and design philosophy
- `aidlc-framework/.aidlc-rule-details/` — Detailed implementation rules for each workflow stage

## MANDATORY: Rule Details Loading

**CRITICAL**: When performing any phase, you MUST read and use relevant content from rule detail files. Check these
paths in order and use the first one that exists:

- `aidlc-framework/.aidlc-rule-details/` (AIDLC Framework - PRIMARY — this is where the submodule's rules actually live
  in this repo)
- `.aidlc-rule-details/` (Project-specific overrides, if any — check this directory first if it exists before falling
  back to framework defaults)
- `.kiro/aws-aidlc-rule-details/` (fallback for Kiro IDE)
- `.amazonq/aws-aidlc-rule-details/` (fallback for Amazon Q Developer)

All subsequent rule detail file references (e.g., `common/process-overview.md`, `inception/workspace-detection.md`) are
relative to whichever rule details directory was resolved above.

**Note**: The submodule's own `README.md` and `SUBMODULE_INTEGRATION.md` assume a `.aidlc/` mount path. This project
mounts the submodule at `aidlc-framework/` instead, so adjust the rule-details path above to match the actual filesystem
layout.

## Project Overview

**PyMarkdownEditor** is a fast, minimal PyQt6 desktop Markdown editor with live preview and HTML/PDF export.

- **Type**: Brownfield project
- **Language**: Python ≥3.9 (3.10+ recommended)
- **Architecture**: Hexagonal/ports-and-adapters (SOLID principles)
- **Main package**: `pymd/` (application code, Qt-free domain layer + Qt adapters)
- **Tests**: `tests/` (pytest + pytest-qt)
- **Out of AI-DLC scope**: `gh-pages/` (unrelated Vue3/TS marketing site)
- **Submodule**: `aidlc-framework/` (this AIDLC framework itself — do not modify)

For background on planned features and architectural direction, see `ROADMAP.md`.

---

## How This Workflow Works

Everything below is governed **exactly** by `aidlc-framework/CLAUDE.md`.

Phases, stages, gating rules, mandatory checkpoints, audit logging, content validation, question formatting, extension
loading, and the `aidlc-docs/` directory structure contract are all defined in that file, using the rule-details path
resolved above.

When you receive a software development request (a new feature, bug fix, refactoring, or analysis), follow the adaptive
Inception → Construction → Operations workflow as specified there. Ask clarifying questions when needed, present
execution plans for approval, generate artifacts incrementally, and maintain a complete audit trail in
`aidlc-docs/audit.md`.

You do not need to repeat those instructions here; they are your source of truth in `aidlc-framework/CLAUDE.md`.
