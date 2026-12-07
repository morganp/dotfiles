# Global instructions (all projects)

Personal preferences. Applies to every project.

## Delegation
Delegate when work splits into separable pieces, such as independent research paths or broad searches whose raw output would flood the main context. Hand off a narrow brief and expect a compact result back. Do small or tightly coupled edits directly.

## Style
Do not use em dashes in comments or generated text.

## OpenSCAD
When creating reusable OpenSCAD shapes, add them to the shared library:
- Repo: https://github.com/morganp/OpenSCAD_interesting_shapes
- Local source: `~/Code/3d-print-models/libraries/OpenSCAD_interesting_shapes/`
- Installed library: `~/Documents/OpenSCAD/libraries/interesting-shapes/`
- Follow that project's CLAUDE.md workflow: add module to `interesting_shapes.scad`, example file, rendered PNG, README docs.

## Todos
Persist project todos to `todo.md` (or existing `TODO.md` / `TASKS.md`) in the project root, not session-scoped task tools. Check for an existing file first; update in place.

## Version control
Tag releases and 3D models with Semantic Versioning 2.0.0 (https://semver.org).

## Rust GUI
Use egui/eframe as the default toolkit for new Rust desktop apps (viewers, analysis tools). Use GPUI only for Herdr itself or its mods. Do not propose other toolkits unless asked.
