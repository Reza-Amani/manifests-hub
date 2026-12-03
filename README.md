# manifests-hub

Open this hub alongside manifest templates and, optionally, a target project. The hub tells agents which repo to read from and which one to change. Apply and sync skills stay in the templates that publish them; using a template does not require the hub.

## Repositories and shorthand

- **hub** or **workspace** means this folder, `manifests-hub`.
- A **manifest repo** is a reusable template. The known templates are **coding**, **workbench**, and **integrated**:
  - **coding** (`manifest-template`): https://github.com/Reza-Amani/manifest-template
  - **workbench** (`manifest-template-workbench`): https://github.com/Reza-Amani/manifest-template-workbench
  - **integrated** (`manifest-integrated`): https://github.com/Reza-Amani/manifest-integrated
- The **target** is the project you want to change. It can be a new project or one that already uses a manifest.

## Work on a target project

Open the hub folder in Cursor, then use **File → Add Folder to Workspace** to add the template and your target as separate roots. For a migration, add the old template too if you want it available for comparison. You can save this combination as a separate workspace without changing the supplied preset.

- **Apply:** “Apply `coding` to `my-app`.” The coding template supplies the starting manifest; `my-app` receives it.
- **Sync:** “Sync the latest `workbench` changes into `my-app`, keeping its local flows.” The template supplies updates; the target keeps its project-specific content.
- **Migrate:** “Migrate `my-app` from `coding` to `workbench`.” Only `my-app` changes. Neither the old nor the new template is the write destination.

For these tasks, templates are read-only unless you explicitly ask to edit one. The hub's [agent instructions](AGENTS.md) govern that boundary. Each template's `AGENTS.md` is local to that template; the target's own instructions apply to edits in the target.

## Develop the integrated template

Open [manifests-hub.code-workspace](manifests-hub.code-workspace) for the original four-folder setup: the hub and all three templates, with no target project. In this workflow, draw ideas from `coding` and `workbench` and write them to `integrated`. The goal is a single `.manifest/` for solo projects that keeps coding light and supports workbench flows. Backports to a source template are explicit requests, not part of synthesis.

## License

MIT. See [LICENSE](LICENSE).

## Status

Coordination docs only. No application code yet.
