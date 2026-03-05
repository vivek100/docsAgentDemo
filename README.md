# docsAgentDemo

Demo output repository for generated Fern documentation projects across agent versions.

## Progress

### Agent0
- Created the initial generated Fern docs files and structure baseline.
- Established the first working output that later versions build on.

### Agent0.1
- Fixed Fern `docs.yml` compatibility issues (latest schema alignment).
- Fixed YAML/frontmatter parsing issues in MDX pages (quoted fields with `:` / `&`).
- Updated Fern config to use latest/local CLI mode (`version: "*"`) instead of old pinned version.
- Applied additional stability fixes from validation and preview runs.

## TODO (Current Open Issues In Fix)

- Generated docs styling is still generic and needs a stronger default design system.
- Brand capture is not yet reliably pulling the correct logo and visual cues from landing/docs pages.
- API Reference generation is not fully automated from `generators.yml` in all scaffolds.
- AI defaults are not consistently enabled in generated docs config (for example `ai-search`, `ai-examples`, and page AI actions).
- Placeholder screenshot markdown links like `![...](#)` can break Fern preview publish (`EISDIR`) and must be sanitized during generation.
