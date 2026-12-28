# محتوای تحریریه | Editorial content

Use [article.md](article.md) in `articles/` and [project.md](project.md) in `projects/`. Save the entry as `<slug>.md`, replace `YYYY-MM-DD` with a quoted date, and keep the filename stable after publication.

- Article `kind`: `article`, `tutorial`, `review`, `comparison`.
- Project `kind`: `project`, `assistant`, `technology`, `skill`, `tool`, `plugin`, `profile`, `experiment`. Use `documentation-reviewed` or `tested` only with supporting evidence.
- Optional common fields include `updated` (quoted date), `featured` (boolean), and `related` (bare article or project slugs). Each source is an object with `label` and `url`.
- An optional `cover` has `image` and `alt` fields. Put approved images in `assets/uploads/` and reference them as `../assets/uploads/<filename>`.
- Optional project links `officialSite` and `repository` are full URLs. Use `license` only when verified.

The public site's existing Astro content schemas validate these entries. Review and merge the Community PR before updating the website's pinned Community commit.

## Public catalog metadata

Use [resource.md](resource.md) directly in `assistants/`, `tools/`, `skills/`, `plugins/` or `technologies/`, and [creator.md](creator.md) in `creators/`. Keep editorial project introductions in `projects/` and articles, tutorials, reviews and comparisons in `articles/`. The folder identifies the content type. Use `category` for grouping, `domains` for application areas and `tags` for keywords. A creator's `creatorType` is `individual`, `team` or `organization`.

- Optional `catalogId` preserves an existing identifier during a reviewed import. Keep existing Markdown filenames and public slugs.
- Use `officialSite`, `repository`, `sources` and `related` for links, citations and related slugs. `editorialUrl` can link an existing article or project introduction. `creator` is an approved public profile slug and `attribution` can credit a maker without a profile.
- Use `resource` for a repository-relative path or a versioned source URL. Put an Agent Skills `SKILL.md` in its own folder and link to it from the flat catalog record. Keep MCP descriptors in `mcp-servers/` and link to them from the relevant descriptive record. Link to OpenAPI documents separately. Execution settings and credentials stay outside these descriptive records.
- Publish creator details only with consent. Keep evidence of consent private.
