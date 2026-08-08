# Copilot instructions — fdtechdotnet.github.io

> Canonical AI instructions. `CLAUDE.md` / `AGENTS.md` point here — update this file, never fork it.

## What this is

GitHub Pages site. Eleventy + Nunjucks. `.nojekyll` present, so Pages serves the
built output directly.

## Commands

```bash
cd github-repo/fdtechdotnet.github.io
npm start      # eleventy --serve
npm run build  # eleventy
```

Only these two. No lint, test, or clean script.

## Layout

- `.eleventy.js` — config.
- `src/` — `index.njk`, `projects.njk`, `_includes/`, `_data/`, `assets/`.
- `docs/` — published output, generated, never hand-edited.
- Front Matter CMS: `.frontmatter/`, `frontmatter.json`.

## Known state — being rebuilt

- `gulpfile.js` exists but **no npm script runs it.** Wire it up or delete it.
- Dependencies are well behind: Eleventy 1.x, Gulp 4, Luxon 2, and deprecated
  `node-sass` installed alongside `sass`. Expect to upgrade, not build on this.

Don't copy patterns from here into other repos without checking them against
`fdtechdotnet-static-website`, which is on a newer stack. Shared styling belongs
in `fdtechdotnet-css`, not copied between siblings.

## Brand

Tokens only, no hardcoded hex, logo unmodified. Navy `#17203A`, blue `#2F6FED`,
silver `#C7CED6`, white `#FFFFFF`. Saira headings, Montserrat body. Full rules
and assets: workspace `brand-resources/` and `.claude/skills/fdtechdotnet/`.
