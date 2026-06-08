# Assets

Shared diagrams, source files, and exported images for the AgentOps repository.

## Layout

- `diagrams/` — Mermaid sources and any exported PNG/SVG.
- (future) `images/` — photos, screenshots, presentation assets.
- (future) `templates/` — reusable doc templates referenced from multiple folders.

## Mermaid

Most diagrams in this repository are inline Mermaid in the relevant Markdown file — that's intentional, so a reader sees the picture next to the prose. Use this folder for diagrams shared across multiple documents, or for diagrams that need a higher-resolution PNG export.

## Contributing assets

When adding an image, prefer:

- Mermaid source over raster.
- SVG over PNG when raster is needed.
- Smallest size that's still legible — large binaries bloat the repo.
- Consistent naming: `kebab-case-description.svg`.

Anything sensitive — customer screenshots, internal dashboards with real data — does not belong here. Redact or recreate.
