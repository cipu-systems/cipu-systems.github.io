# cipu-systems.github.io

The CIPU website, served by GitHub Pages at https://cipu-systems.github.io. One static page
(`index.html`, `style.css`), no build step. It loads IBM Plex Sans and IBM Plex Mono from
Google Fonts and falls back to system fonts without them.

`downloads/` holds the runtime package that the page's Download button and install commands
point to. The runtime is licensed under the PolyForm Noncommercial License 1.0.0 (the LICENSE
file inside the wheel).

## Preview

    python3 -m http.server 8000      # then open http://localhost:8000

## Release a new runtime version

In the cipu repository:

    uv run pytest -q
    uv build --wheel --out-dir dist

Then here:

1. Copy `dist/cipu-<version>-py3-none-any.whl` into `downloads/`.
2. In `index.html`, replace the old file name everywhere (Download button, install commands,
   terminal) and the SHA-256 (`shasum -a 256 downloads/cipu-<version>-py3-none-any.whl`).
3. Update the "Updated" date in the footer, commit and push. Pages redeploys in a minute or two.

Keep older wheels in `downloads/` if anyone may still install them by URL.

## Where the numbers come from

The measured numbers on the page come from the cipu repository: `research/viability/PLAN.md`
(stage 1, stage 1b, E7), `docs/DESIGN.md` (Part 4, node runtime), `configs/calibration/`, and the
fleet benchmark's 22 Dec H100 run. When those change, update the page.

When you change `style.css`, bump the `?v=` number on its link in `index.html`. GitHub Pages
lets browsers cache files for 10 minutes, and without the bump a visitor can get the new page
with the old stylesheet.

`.nojekyll` tells GitHub Pages to serve the files as they are, without running Jekyll.
