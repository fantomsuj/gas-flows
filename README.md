# The Geography of American Gas

An explainer on why the United States — the world's largest natural gas producer — still imports billions of cubic feet a day from Canada.

A single-page editorial visualization with an interactive D3 map of North American gas flows.

## Deploy to GitHub Pages

This site is fully static — no build step. Three ways to deploy:

### Option 1: Repository root (simplest)

1. Create a new GitHub repo (e.g. `gas-flows`).
2. Drop `index.html` and `.nojekyll` at the root of the repo.
3. `git add . && git commit -m "initial" && git push`
4. In the repo settings → **Pages** → set **Source** to `Deploy from a branch`, **Branch** to `main`, folder to `/ (root)`. Save.
5. Wait ~30 seconds. Site will be live at `https://<username>.github.io/<repo-name>/`.

### Option 2: `docs/` folder

If you want to keep other files in the repo:

1. Move `index.html` and `.nojekyll` into a `docs/` folder.
2. Pages settings → Source = `main`, folder = `/docs`. Save.

### Option 3: User/organization site

Name the repo `<username>.github.io` and push `index.html` + `.nojekyll` to the root of `main`. Lives at `https://<username>.github.io/`.

## Why `.nojekyll`?

GitHub Pages runs Jekyll by default and skips files/folders starting with `_` or `.`. The empty `.nojekyll` file tells Pages to serve all files as-is. Necessary if you ever add anything starting with an underscore.

## Files

- `index.html` — the entire visualization (CSS, JS, content all inline)
- `.nojekyll` — disables Jekyll processing
- `README.md` — this file (Pages won't render it; just for the repo)

## Dependencies

All loaded from CDNs at runtime — no install needed:

- D3.js v7
- TopoJSON v3
- Google Fonts (Fraunces, JetBrains Mono, Inter Tight)
- world-atlas + us-atlas TopoJSON data (jsdelivr CDN)

If you're deploying somewhere with a strict CSP or no internet egress at runtime, you'll need to vendor those locally.

## Sources

All figures from the U.S. Energy Information Administration (EIA), U.S. Department of Energy, Argonne National Laboratory, and the Massachusetts Department of Public Utilities. Full citations are in the footnotes section of the page.
