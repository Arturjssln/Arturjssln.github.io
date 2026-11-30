# Handoff: interactive interview intro slide

This document hands the `/intro` slide over to a new Claude Code session. Read it fully before changing anything.

## To start

```bash
git fetch origin && git checkout intro-slide
cd intro && python3 -m http.server 8000   # open http://localhost:8000
```

Suggested first prompt in Claude Code:

> Read intro/HANDOFF.md, then do the redesign described under "Requested changes". Show me a screenshot at 1440x900 and 1280x720 before committing.

## What this is

A one-screen interactive page Artur shares during job interviews to introduce himself. His face is in the centre and his work is arranged around it. Clicking an item opens a detail view with a visual and a short explanation, so he can talk through it.

Artur's requirements, in his words over the session:

- One slide only. A second view appears only when he clicks an item.
- His face in the middle, reacting to the mouse.
- Simple, not much movement.
- Each paper should show its conference poster (placeholders for now).
- Each personal project should show a visual (screenshot), the tech stack, and a very short "how it works".
- Easy to go through while talking.

## Current state (commit 6685e43 on `intro-slide`)

- `intro/index.html`: the whole page. Plain HTML, CSS and JavaScript in one file, no build step, no framework.
- `intro/img/`: 28 images, resized copies of files under `assets/` (photo, paper figures, app screenshots, icons). Thumbnails are `t-*.webp`.
- The branch is pushed but not merged. The live site is unchanged. After a merge the page would be served at `https://artur.jesslen.ch/intro/`.
- `intro/HANDOFF.md` is excluded from the Jekyll build in `_config.yml`.

### How the page works

All content is data at the top of the `<script>`:

- `GROUPS`: the four categories, each with the angles and ring (inner or outer) of its items.
- `ITEMS`: one object per item. Fields: `id`, `g` (group), `name`, `sub`, `thumb` or `glyph`, `title`, `authors`, `meta`, `sum`, `steps`, `tags`, `links`, plus one visual: `figs` (paper figures), `poster`, `facts`, `shots` (browser screenshots), `phones` (phone screenshots) or `mock`.
- `PUBS`: the full publication list shown on the PhD page.

Functions:

- `measure()` computes the centre, the photo radius and the two ellipses. Below 900px wide or 600px high it switches to a stacked list (`.stack` on `<html>`).
- `place(t)` positions the items on the ellipses, with a slow ±2.2° drift.
- `frame()` tilts the photo toward the cursor or the hovered item.
- `stage(it)` builds the visual for a detail view, and `show(id)` renders the detail view.
- `route()` maps the URL hash to a view: `#overview`, or an item id such as `#finflux`.
- Keyboard in a detail view: Esc goes back, left and right arrows move within the group.

## Requested changes (not done yet)

Artur asked for these in his last message. None of them is implemented.

1. **Change the colours.** The cobalt blue background is painful to look at. He wants something easier on the eyes.
2. **Drop the sun-and-planets look.** He wants clear demarcation between the parts, so the categories are obvious at a glance.
3. **Rebalance the profile.** Research takes too much space, so he reads as a pure researcher. The slide should show a balanced profile across industry, academia and personal projects. Research must be much more condensed.

### Proposed design (planned, not built or shown to Artur)

Treat this as a starting point and confirm it with him.

- **Three sectors around the face**, each a flat colour field with white gaps between them: Industry on the left, Personal projects on the right, Academia below. The dividers form a Y that meets behind the photo. This replaces the ellipses and the drift.
- **Seven cards in total instead of sixteen planets:**
  - Industry: Midokura (Sony Group), Ouay.
  - Academia: Research (PhD, University of Freiburg), Education (EPFL BSc and MSc Robotics).
  - Personal projects: Tell, FinFlux, Pathly Maps.
- **Research becomes one card.** Its detail page holds everything: four key numbers, three research themes, and a dense clickable list of all papers and ongoing work. The existing paper detail pages stay, one level down, with a "Back to research" button.
- **Soft light palette.** Suggested: peach field `#FFDCCB` with accent `#E8552D` for Industry, lavender `#DFD8FB` with `#5B45D6` for Academia, mint `#CFF0DE` with `#0E8F5B` for Personal projects, ink `#1D1B2E`, white cards. Use darker accent shades for small text on the fields.
- **Name plate under the photo** (name, one-line tagline, languages), since the top-left corner now belongs to a sector. The tagline should read as a balanced profile, for example "Machine learning, 3D computer vision and product building. Based in Zürich."
- **Detail pages** keep their structure but take the light palette: sector tint as background, dark text.
- Keep the photo tilt. Remove the orbit drift and the connecting line.

Layout risk: with a Y split, the side columns and the bottom row compete for space on short screens. Check 1280x720 and 1440x900. Compute the divider slope from the measured card positions, and hide the tag chips on cards when the window is short.

## Content sources and facts

Content came from Artur's CVs, his website repo and earlier conversations. Do not invent facts about him.

- Publications, authors, venues and links: `_includes/publications.md`.
- Reviewing, awards and workshops: `_includes/services.md`.
- Personal projects: `personal-projects.md`, plus the private repos `Arturjssln/LanguageTeacher` (Tell) and `Arturjssln/MyFinanceApp` (FinFlux).

### Things Artur should confirm

- **Review count.** His CV says 70+ papers reviewed. The lists in `_includes/services.md` add up to about 52. The page says 70+.
- **Geometry Matters status.** The site lists it as an arXiv 2026 preprint. The page says "Preprint 2026, under review".
- **"How it works" steps** for NOVUM, the CVPR 2024 pose paper, OOD-CV-v2, CNS-Bench and SAM4D were written partly from general knowledge of the papers, not from his own wording.
- **BSc field of study** is unknown. The page only says "BSc, EPFL".
- **Midokura job title and dates** are unknown and not shown.
- **Fact cards** for Midokura and Ouay are framings of CV lines (for example "<16 MB device memory", "2 years part-time").
- **FinFlux numbers** (71–77% automatic categorisation on 2,637 transactions, 102/102 questions, 132/132 injection tests) come from `docs/ai/RESULTS.md` in the FinFlux repo. The agent was tested on a synthetic dataset, so he should present them with that caveat.
- **Tell** has an evaluation harness, but most results are not measured yet. Do not add accuracy claims.

### Assets that are missing

- **Conference posters.** Every paper has a "Poster" tab with a placeholder. Artur will supply the files.
- **Tell screenshots.** The Tell page shows a drawn mock-up with a sample German answer. Real screenshots could be captured by running the app.
- **Head-turning sprite sheet.** An earlier personal-site prototype used a 100-frame sprite sheet of his face (`sheet.jpg`) for real gaze tracking. It is not in this repo. `assets/videos/banner_video.mp4` is a snow scene, not that clip. The page tilts a still photo instead.

## Decisions already made

- The Smart home and train display item was removed after Artur seemed unsure about it.
- Hand-pose master's thesis is folded into the EPFL item.
- The earlier drawn cartoon face was replaced by his photo.
- He does not want paper titles in motivation letters. That rule is for letters only and does not apply to this slide.

## Constraints

- Keep it a static page with no build step, so GitHub Pages serves it as is.
- It must fit one screen with no scrolling at 1280x720 and larger. Narrower or shorter windows fall back to the stacked list.
- Respect `prefers-reduced-motion`.
- Images referenced by the page must live under `intro/img/`.

## Preview link

A private preview of the current version also exists as a Claude artifact. It is a copy and will not follow changes made in this repo, so treat the branch as the source of truth.
