# AGENTS.md

Use this file to coordinate work across repositories opened alongside `manifests-hub`. It governs which repo plays which role; it does not replace a template's skills or a project's local instructions.

## Vocabulary and repository map

- **hub** (or **workspace** in user shorthand) — `manifests-hub`, this coordination folder. The workspace roots are the folders actually open; they need not match the `manifests-hub.code-workspace` preset.
- **manifest repo** (or **template**) — a repository that publishes a reusable agent manifest. Known templates are **coding** (`manifest-template`), **workbench** (`manifest-template-workbench`), and **integrated** (`manifest-integrated`).
- **target** (or **target repo**) — the project receiving a manifest or its updates for the current task. It may already contain an `AGENTS.md` and a manifest of its own. There need not be a target project open.

## Choose the write destination

Use the user's request and the open roots to identify the source template(s) and destination. Folder order is not a role assignment. If the selection or migration direction is ambiguous, ask which repo should receive which template before writing.

- **Apply or sync:** Read from the selected template and use its apply or sync skill when available. Scope edits to the target, preserving project-specific content. All open templates, including `integrated`, are read-only unless the user explicitly requests a template edit.
- **Migrate a target between templates:** The old template explains what the target has; the new template defines what it is adopting. Both templates are references. Make the transition in the target, carrying forward local decisions and customizations. Use the new template's migration or apply guidance where it covers the transition; do not assume an ordinary sync converts layouts.
- **Develop `integrated`:** For synthesis work, `coding` and `workbench` are read-only references and `integrated` is the write destination. This is the original workflow for the supplied preset, not a fallback when a target is missing. Change a source template (for example, to backport an idea) only on explicit request.
- **Maintain the hub:** Edit the hub when the request concerns its coordination rules, documentation, or workspace configuration. Keep apply and sync skills in the manifest repos; do not duplicate them here.

## Scope of `AGENTS.md`

This file governs cross-repo roles and write boundaries. Each repo's `AGENTS.md` governs work **inside that repo**. Consult a source template's instructions to understand its conventions and locate its skills; they do not govern sibling repos or require following every open template's routing tree. When editing a target, follow its own applicable instructions and use the selected template's skill for the requested operation.

## General conventions

- Read only the files needed for the current task; do not bulk-read manifest directories across all repos.
- Do not hard-wrap Markdown prose: write each paragraph on one line and never reflow existing text you did not change.
