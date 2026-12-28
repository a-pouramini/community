# محتوای تحریریه | Editorial content

Use [article.md](article.md) in `articles/` and [project.md](project.md) in `projects/`. Save the entry as `<slug>.md`, replace `YYYY-MM-DD` with a quoted date, and keep the filename stable after publication.

- Article `kind`: `article`, `tutorial`, `review`, `comparison`.
- Project `kind`: `project`, `assistant`, `technology`, `skill`, `tool`, `plugin`, `profile`, `experiment`. Use `documentation-reviewed` or `tested` only with supporting evidence.
- Optional common fields include `updated` (quoted date), `featured` (boolean), and `related` (bare article or project slugs). Each source is an object with `label` and `url`.
- An optional `cover` has `image` and `alt` fields. Put approved images in `assets/uploads/` and reference them as `../assets/uploads/<filename>`.
- Optional project links `officialSite` and `repository` are full URLs. Use `license` only when verified.

The public site's existing Astro content schemas validate these entries. Review and merge the Community PR before updating the website's pinned Community commit.
