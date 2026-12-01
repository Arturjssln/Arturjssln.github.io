# Handoff: interactive interview intro slide

Notes for whoever continues work on the `/intro` slide. This file is excluded from the Jekyll build in `_config.yml`.

## To run it

```bash
cd intro && python3 -m http.server 8000   # open http://localhost:8000
```

## What this is

A one-screen interactive page Artur shares during job interviews to introduce himself. His photo is in the centre, four themes sit around it, and each theme has a second level of smaller bubbles. Clicking a bubble opens a page to talk through. The current content is tuned for a Machine Learning Engineer interview, so industry experience, full-stack work and LLM projects are given as much room as research. The page never names the employer, because the site is public.

## Current design

- **Centre:** photo that tilts toward the cursor, name and a one-line tagline under it.
- **Four themes** on an inner circle, each with its own colour: Education (rose), Research (lemon), Industry (mint), Personal projects (sky).
- **Second level**, outside each theme:
  - Education, Industry and Personal projects have three or fewer items, so they are fanned on the 45° diagonal with a text label next to each bubble (degree and years, company, position and dates, project name).
  - Research has 13 items packed as a honeycomb cluster. Names appear in a dark label under the bubble on hover.
- **Education bubbles** carry small logo badges (EPFL, NTU, Max Planck, University of Freiburg).
- **Background:** muted indigo. Artur rejected the original cobalt and a light three-sector version.
- Below 900px wide or 600px high the page switches to a stacked list.

## Pages

- **Theme pages:** `#education` (timeline), `#research` (four numbers, theme keywords, highlights, list of all papers), `#industry` (Midokura and Ouay side by side, theme keywords), `#personal` (three projects with keyword tags).
- **Item pages:** `#midokura`, `#ouay`, `#tell`, `#finflux`, `#pathly`.
- **Research papers:**
  - First-author papers have their own page with tabs: `#sam4d`, `#dense-eval`, `#geometry-matters`, `#morpheus`, `#novum`.
  - Published ones open on the real poster (Morpheus, NOVUM).
  - Papers under review open on the manuscript PDF embedded in the page (SAM4D, Geometry Matters, dense correspondence evaluation).
  - All other papers open their arXiv page in a new tab. The Scaling paper has no arXiv entry and opens the PDF on the site.
- Keyboard on a page: Esc goes up one level, left and right arrows move between siblings.

## How the code is organised

Everything is in `intro/index.html`: plain HTML, CSS and JavaScript, no build step. Content is data at the top of the `<script>`:

- `GROUPS`: the four themes.
- `ITEMS`: one object per page. `theme:true` marks a theme page, `s` is the theme an item belongs to, `s:'paper'` marks a research paper. A paper with `href` opens that link instead of a page. `posterImg` is a real poster, `paper` is a manuscript PDF.
- `WORKS`: the research bubbles and the list on the Research page, as item ids or `{name, sub, thumb, href}` for papers without a page.
- `MOONS`: the second-level bubbles per theme, with optional `label`, `note`, `years` and `logos`.

Functions: `measure()` lays out the overview (fans, honeycomb via `cells()`, label placement), `focusPl()` handles hover, `stage()` and `pane()` build the visual of a page, `show()` renders a page, `route()` maps the URL hash.

Assets: `intro/img/` (photo, thumbnails `t-*`, logos `l-*`, figures, screenshots, posters) and `intro/papers/` (manuscripts).

## Things to keep in mind

- **Manuscripts are public.** `intro/papers/` holds three papers under review, including a CVPR review copy marked confidential. Artur chose to publish them. Remove them from the repository if that changes.
- **Do not invent facts.** Content comes from Artur's CV for this role, `_includes/publications.md`, and what he said in the session.
- **Constraints:** static page, one screen with no scrolling at 1280x720 and larger, `prefers-reduced-motion` respected.

## Open points

- The Midokura page lists "Data pipelines, containers and CI/CD", which is not in the CV used for this role.
- The Research page only says "Workshop organisation". The site lists workshops at ICCV 2023, ECCV 2024 and ICCV 2025; the CV lists the first two. Check before naming venues on the page.
- The SAM4D page still says a student runs the experiments, while Artur is listed as first author.
- The CV says "ML Researcher" at Midokura; the slide says "AI/ML researcher" at his request.
- FinFlux evaluation numbers were removed from the page. They came from a synthetic dataset.
- Posters are still missing for SAM4D and Geometry Matters. The dense-correspondence poster is a temporary one.
