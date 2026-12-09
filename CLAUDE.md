# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Arian Niakan's personal portfolio, a static site served by GitHub Pages at https://arianniakan.github.io/ (repo `arianniakan/arianniakan.github.io`). There is no build step, package manager, linter or test suite: it is hand-written `index.html`, `css/style.css` and `js/script.js`.

## Running it

```bash
python3 -m http.server 8934
```

Then open http://localhost:8934. The `cv-site` entry in `.claude/launch.json` does the same thing for `preview_start`.

## Deploying (important)

- GitHub Pages builds from the `main` branch only. Anything pushed to `main` goes live within about a minute, so never push to `main` without the owner's explicit say-so ("push and deploy"). Work-in-progress belongs on a separate branch.
- Check a deploy with `gh api repos/arianniakan/arianniakan.github.io/pages/builds/latest --jq '.status'`.
- `assets/linkedin-banner.png` is intentionally untracked. Do not commit it.
- `.gitignore` excludes `PROJECT_SUMMARY*.md`. Those are local notes about other projects (e.g. the Agentic PR Reviewer) and are not part of this site.
- Commits end with `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>`.

## Architecture

**Single page, section anchors.** `index.html` holds all content. Sections are `#research`, `#play` (games), `#teaching`, `#work` (software), `#engineering`, `#index` (skills) and `#contact`, plus a hero, a contents nav and a letter. Nav links carry `data-nav`, and `js/script.js` uses an IntersectionObserver on those targets to set the active link. The desktop nav, the mobile drawer and the contents list all point at the same ids, so renaming an id means updating all three.

**CSS is layered by theme, not rewritten.** `css/style.css` (1500 lines) is cumulative. The first ~980 lines are the original editorial theme, and the "CATALOGUE THEME" block after it overrides tokens (`:root` is redeclared) and restyles hero, cards and sections. Rules in the later block win by order, so editing an early rule may have no visible effect. Check the later block first when a style does not apply. Dark-themed overlays (Konami game, Press Start) and `.reveal` scroll animations live in the early part.

**JS (`js/script.js`, no dependencies)** is one file of independent features, separated by `// ----------` comments:
- scroll progress bar, active-nav observer, mobile nav toggle
- click-burst particles. The selector list names the clickable classes, so new button classes must be added there to get the effect.
- "Press Start" shmup scene (`#pressStartBtn`), which uses sprites from `assets/ship-sprites/` and `assets/Enemy1/`
- Konami code (↑↑↓↓←→←→BA) opening a hidden mini-game in `#konamiOverlay`

**Assets and the CV.** `assets/Arian_Niakan_CV.pdf` is linked from the masthead, mobile nav and contact section. `assets/cv-print.html` is the A4 print source of the CV, with its own inline styles and Google Fonts. The PDF is a checked-in artifact, so regenerate it when the CV content changes. Keep the CV, `index.html` and the LinkedIn text consistent when facts change (job dates, titles).

## Content rules

The owner wants plain-fact wording: do not invent claims, metrics, roles or dates. Verify anything new against existing text in `index.html` or the CV.

## Open work

A full restyle (VHS-cassette "J-card" hero, game cards with stripes taken from each game's art, dark theme, Dela Gothic One / Zen Kaku Gothic New / DotGothic16) exists on the unmerged branch `restyle-vhs-night`. It adds `css/manual.css`, loaded after `style.css`, so it can be dropped by deleting that file and its `<link>`. It is not deployed. Do not merge it to `main` without being asked.
