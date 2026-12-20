# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Single-page personal portfolio, hosted on GitHub Pages. Plain HTML, CSS and vanilla JavaScript with Bootstrap 5; there is no package manager, build step, linter or test suite. Bootstrap and Bootstrap Icons load from the jsDelivr CDN at versions pinned in `index.html`.

To preview locally, serve the repository root:

```
python3 -m http.server 8000
```

## Architecture

All content lives in `index.html`. The points below span several files or places.

**Language.** Page copy, including `aria-label`s and the labels set in `script.js`, is in Polish. The README, code comments, identifiers and commit messages are in English.

**Theming.** Light/dark mode uses Bootstrap's `data-bs-theme` attribute on `<html>`, in two parts that share the `portfolio-theme` localStorage key:
- An inline script in `<head>` sets the theme before the stylesheets load, from the stored value or else the system preference. Keep it inline and ahead of the CSS to avoid a flash of the wrong theme.
- `script.js` handles the toggle button, its icon and its label.

In `styles.css`, use Bootstrap's `--bs-*` variables for neutral colors and `--accent` (defined in `:root`) for the brand color, so that rules work in both themes.

**NSFW link confirmation.** The NudeScroll project link opens `#nsfwConfirmationModal` instead of navigating. The confirm button's handler in `script.js` opens a hardcoded URL, so a URL change must be made both there and in the link's `href`.

**Project cards.** `.project-card` is `position: relative` and has one `stretched-link` that makes the whole card clickable. `.open-source-card` has several links, so it deliberately uses no `stretched-link`.

**Sections.** Each section has an `id` that the navbar links to and a numbered eyebrow (`01 / Umiejętności`, `02 / Projekty`, …). When adding, removing or reordering sections, update the navbar and the numbering.

**`script.js`** looks up elements by `id` and, apart from the modal, does not check that they exist. Removing or renaming `themeToggle`, `themeIcon` or `currentYear` in the HTML breaks the script.
