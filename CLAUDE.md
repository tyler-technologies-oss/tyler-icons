# CLAUDE.md

`@tylertech/tyler-icons` is a tree-shakable SVG icon library for Tyler Forge. The source of truth is the `svg/` folder (one icon per file). Everything else is generated at build time.

## Adding a new icon

An icon PR touches three things, and nothing else (see #97 for one icon, #95 for a batch):

1. `svg/<icon_name>.svg`
2. `scripts/keywords.json`: one entry per icon
3. `.changeset/<name>.md`: a changeset

### 1. The SVG file

**Naming:** use `snake_case`, and the filename becomes the icon name. `svg/ai_sparkle_outline.svg` → registry name `ai_sparkle_outline` → export `tylIconAiSparkleOutline`. Follow the existing suffixes: the solid icon usually has **no suffix** and the outlined variant gets `_outline` (e.g. `star_four_points` / `star_four_points_outline`, ~2,000 `_outline` icons). `_alt` is for alternates. `_filled` is rare (6 icons), so avoid it unless the base name is taken. Check `ls svg | grep <word>` first so the name doesn't collide with an existing one.

**Format:** every icon uses a 24×24 viewBox and inherits color. A clean icon looks like this (`svg/circle_dotted.svg`):

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
  <path d="..."/>
</svg>
```

Rules:
- `viewBox="0 0 24 24"` is required. Set the artboard to 24×24 in the design tool.
- No `width` / `height` attributes. svgo strips them, but the viewBox must exist.
- **No hardcoded colors**: no `fill="#17191b"`, no `fill="none"` on the root `<svg>`, no `style`/`class`. Icons are colored by `fill: currentColor` from `<forge-icon>`, and a hardcoded fill blocks theming.
- Prefer plain filled `<path>` elements. In Figma, use **Outline stroke** + **Flatten** before exporting so strokes become fills.
- No strokes or masks: no icon in the library uses them. If an export arrives with them (e.g. a Figma "inside" stroke, which exports as a stroke clipped by a `<mask>`), re-export it with Outline stroke + Flatten. You can also convert it in code with Skia path ops (Python `skia-pathops`: stroke the path, intersect with the mask shape, union the rest). Then pixel-diff the result against the original. `svg/ai_sparkle_outline.svg` was converted this way.
- `<clipPath>` / `<mask>` with `fill="#fff"` inside `<defs>` is OK. That is mask/clip geometry, not the icon color.
- No `xlink`, `<use>`, `<image>`, or embedded raster data.

Raw Figma exports usually break several of these rules (`width/height`, `fill="none"`, `#17191b` fills). Always clean them up.

### 2. Keywords

Add an entry to `scripts/keywords.json`, which is a JSON array. Placement doesn't matter; appending before the closing `]` is fine. Mind the trailing commas.

```json
  {
    "name": "icon_name",
    "keywords": ["keyword one", "keyword two", "..."]
  }
```

`name` must match the SVG filename exactly (without `.svg`). Aim for roughly 10–15 keywords covering what it depicts and what it's used for. Icons without an entry still build, but they get `"keywords": []` in the metadata and won't turn up in search.

### 3. Changeset

Create `.changeset/<kebab-name>.md`. New icons are a **minor** bump:

```md
---
"@tylertech/tyler-icons": minor
---

feat: add icon_name icon
```

For a batch, list each icon as a bullet with a short description (see the RMS icons in CHANGELOG.md). You can also run `npm run changeset` interactively. Don't edit `CHANGELOG.md` or the `package.json` version by hand. The release workflow does that through the "chore: release" PR.

### 4. Verify

```bash
npm run build   # svgo (rewrites svg/ in place) → svg-to-ts → tsc → metadata
npm start       # build + demo site to eyeball the icon
```

After building:
- `git status` should show only your new/changed SVGs, `keywords.json` and the changeset. svgo may reformat your SVG; commit that optimized version.
- **Run `npm run optimize:svg` a second time and confirm `git status` shows no new changes.** CI runs the build and fails with "The project is dirty!" if svgo modifies any tracked file. svgo isn't always idempotent: a freshly converted or hand-edited path can change again on the second pass. Re-run it until it stops changing, then commit.
- `grep tylIconYourName tyler-icons.d.ts` should find the export.
- Check the icon at small sizes and in a non-black color to confirm it inherits `currentColor`.

## Generated files: never commit

`tyler-icons.mjs`, `tyler-icons.d.ts`, `tyler-icons-metadata.json` and `dist/` are gitignored build output. Don't edit them by hand.

## Commits & PRs

- Conventional commits are enforced by commitlint (husky `commit-msg` hook): `feat: add <icon_name> icon`, `fix: ...`, `chore: ...`.
- Branch off `main`. CI builds the PR; merging to `main` opens/updates the changesets release PR, which publishes to npm and the CDN.
- Don't commit unrelated `package-lock.json` churn.

## Useful scripts

| Script | What it does |
| --- | --- |
| `npm run build` | Full build (optimize → TS constants → compile → metadata) |
| `npm run optimize:svg` | svgo over `svg/` using `svgo.config.mjs` (in place) |
| `npm run generate:metadata` | Rebuild `tyler-icons-metadata.json` from `svg/` + `scripts/keywords.json` |
| `npm start` | Build and serve the demo site |
| `npm run changeset` | Create a changeset interactively |
