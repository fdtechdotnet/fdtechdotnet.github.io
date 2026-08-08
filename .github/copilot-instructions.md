# Copilot instructions — fdtechdotnet.github.io

> **Canonical AI instructions for this repository.**
> Every AI coding assistant reads this file. Tool-specific files (`CLAUDE.md`,
> `AGENTS.md`, `.cursorrules`, etc.) are pointers to it and must not restate its
> content. Update this file; never fork it.

## What this is

GitHub Pages site for Fullstack-Dev Technology. Eleventy with Nunjucks templates.

`.nojekyll` is present, so GitHub Pages serves the built output directly rather
than running Jekyll over it.

## Commands

```bash
cd github-repo/fdtechdotnet.github.io
npm install
npm start      # eleventy --serve
npm run build  # eleventy
```

There are only these two scripts. There is no lint, test, or clean script.

## Layout

- `.eleventy.js` — Eleventy configuration.
- `src/` — source. `index.njk` and `projects.njk` at the root, plus `_includes/`
  for templates, `_data/` for global data, and `assets/`.
- `docs/` — build output published by GitHub Pages. **Generated; never edit by
  hand.**
- Front Matter CMS config in `.frontmatter/` and `frontmatter.json`.

## Known state

This repository is dated relative to the rest of the workspace and is being
rebuilt. Two things to be aware of before working in it:

- A `gulpfile.js` exists but **no npm script runs it**. Either wire it up or
  remove it; right now it is dead weight that implies a pipeline that does not
  run.
- Dependencies are several major versions behind — Eleventy 1.x, Gulp 4,
  Luxon 2, and `node-sass`, which is deprecated in favour of `sass` (also
  present, so both are installed). Expect to upgrade rather than build on this
  as-is.

Do not copy patterns from here into other repositories without checking them
against `fdtechdotnet-static-website`, which is on a newer stack.

## Relationship to the static website

This repository and `fdtechdotnet-static-website` share an approach and will
drift further apart if changes are copied between them by hand. Before adding
shared styling or layout here, consider whether it belongs in `fdtechdotnet-css`
instead. Never reach across sibling repositories with relative paths.

## Brand

Templates and styles follow the Fullstack-Dev Technology brand system — tokens
for color and type, no hardcoded hex values, logo assets used unmodified from
source. Assets and full rules live in the parent workspace under
`brand-resources/` and `.claude/skills/fdtechdotnet/`.

Colors: navy `#17203A`, blue `#2F6FED`, silver `#C7CED6`, white `#FFFFFF`.
Type: Saira for headings, Montserrat for body.
