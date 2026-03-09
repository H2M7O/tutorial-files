# CLAUDE.md — Tutorial Files Codebase Guide

## Overview

This repository is a collection of standalone front-end web UI and animation tutorials. Each tutorial demonstrates a specific CSS/JavaScript technique and is entirely self-contained. There is no build system, no package manager, and no server-side code — all files open directly in a browser.

## Repository Structure

Each tutorial lives in its own directory. Most consist of a single `.html` file with inline CSS and JavaScript. The exception is `InlineWebsite`, which separates concerns into three files.

```
tutorial-files/
├── 01 Slide Toogle Animation/    # jQuery slideToggle() show/hide
├── 02 Gradient Background Animation/ # CSS @keyframes gradient shift
├── audioAnimation/               # CSS @keyframes audio visualizer bars
├── BookCoverAnimation/           # Book cover flip (image assets included)
├── Button3D/                     # Pure CSS 3D press effect
├── CenterAlignText/              # CSS centering techniques
├── InlineWebsite/                # Multi-page SPA with separate CSS/JS files
├── MenuButton/                   # Animated hamburger menu button
├── NavMarker/                    # Scroll-activated nav active state
├── ParallaxScrolling/            # CSS background-attachment parallax
├── ScrollActivatedAnimation/     # CSS 3D transform revealed on scroll
├── ScrollIntro/                  # Scroll-triggered intro disappear effect
├── ScrollNav/                    # Navigation that reacts to scroll position
├── SectionVideoBackground/       # Full-section video background
├── SideNav/                      # Slide-in side navigation panel
├── slideDownPage/                # Page slide-down reveal
├── textAnimation/                # Fly-in letter animation
├── Tooltip/                      # CSS/JS tooltip component
├── VideoBg/                      # Full-page video background
└── README.md
```

## Technology Stack

- **HTML5** — standard doctype, UTF-8 charset, responsive viewport meta tag
- **CSS3** — transitions, transforms, `@keyframes` animations, `background-attachment: fixed` parallax
- **jQuery** — loaded from Google CDN (mix of v2.1.3 and v3.1.0); used for DOM selection, event binding, and simple animations
- **No build tools** — no npm, webpack, babel, or any compilation step
- **No frameworks** — no React, Vue, Angular, etc.

## Code Conventions

### HTML
- `<!DOCTYPE html>` declaration on line 1
- `<meta charset="utf-8">` and `<meta name="viewport" content="width=device-width, initial-scale=1">` always present in `<head>`
- CSS goes in a `<style type="text/css">` block inside `<head>`
- jQuery CDN `<script>` tag placed just before the closing `</body>` tag
- Inline JS in a `<script type="text/javascript">` block after the jQuery include
- HTML comments mark end of major structural elements: `<!-- end of container -->`

### CSS
- Universal reset: `* { margin: 0; padding: 0; }`
- Font stack typically: `Open Sans, Arial, sans-serif` or `Roboto, Open Sans, Arial, sans-serif`
- State toggling done by adding/removing CSS classes (e.g. `.hidden`, `.active`, `.active-nav`) — not inline style manipulation
- Transitions written with `transition: property duration easing` shorthand
- Vendor prefixes (`-webkit-`, `-moz-`) included for older compatibility in some files but not all

### JavaScript
- All JS is wrapped in an **IIFE**: `(function() { ... })();`
- Variables declared at the top of the IIFE with `var`, comma-separated
- jQuery objects cached in variables: `var navLinks = $('nav ul li a')`
- Event listeners attached with `.on('eventName', handler)`
- `e.preventDefault()` called on anchor click handlers
- `$(document)` used for scroll event listeners (not `$(window)`)

### File/Directory Naming
- Directories use **PascalCase** (e.g. `SideNav`, `BookCoverAnimation`)
- HTML files use **camelCase** matching their directory concept (e.g. `sidenav.html`, `bookCover.html`)
- Two early tutorials use a numbered prefix with spaces: `01 Slide Toogle Animation`, `02 Gradient Background Animation`
- Note: "Toogle" in the first directory name is a typo in the original — preserve it as-is

### Multi-File Tutorials
The `InlineWebsite` tutorial is the only one with separate files:
- `inlineWebsite.html` — markup only
- `inlineSiteStyle.css` — all styles (linked via `<link>`)
- `inlineSiteScript.js` — all JS (loaded at bottom of body)
- `InlineProjectInfo.txt` — tutorial notes
- `ContactFinishedToUpload.psd` — design asset

## Adding a New Tutorial

1. Create a new **PascalCase** directory: `mkdir MyNewEffect/`
2. Create a single `myNewEffect.html` file inside it
3. Use the standard HTML boilerplate (see any existing file as a template):
   - UTF-8 meta, viewport meta, title
   - `<style type="text/css">` with `* { margin: 0; padding: 0; }` reset
   - jQuery CDN script tag before `</body>`
   - Inline JS in IIFE after jQuery
4. If the tutorial needs images, place them directly in the tutorial directory alongside the HTML file
5. No separate CSS or JS files unless the tutorial specifically demonstrates multi-file structure

## Common Patterns Reference

| Pattern | Where to see it |
|---|---|
| Scroll-activated class toggle | `ScrollActivatedAnimation/scrollAnim.html`, `NavMarker/navMarker.html` |
| CSS-only animation (`@keyframes`) | `audioAnimation/audioAnim.html`, `02 Gradient Background Animation/Bg-Gradient.html` |
| Slide-in panel with `translate3d` | `SideNav/sidenav.html` |
| jQuery `slideToggle()` | `01 Slide Toogle Animation/slideToggle.html` |
| Page transition with fade overlay | `InlineWebsite/inlineSiteScript.js` |
| Pure CSS 3D effect (no JS) | `Button3D/btnFinished.html` |
| Parallax via `background-position` | `ParallaxScrolling/parallaxScrolling.html` |
| Fly-in with `transform` + `opacity` | `textAnimation/flyInText.html` |

## Development Workflow

There is no build or test step. To work on a tutorial:

1. Open the `.html` file directly in a browser (`file://` protocol works)
2. Edit HTML/CSS/JS inline and refresh the browser
3. For tutorials with image/video assets, keep assets in the same directory as the HTML file

## What to Avoid

- Do not introduce `npm`, `node_modules`, or any build tooling — these are intentionally dependency-free
- Do not use ES6 modules, `import`/`export`, or `const`/`let` — the codebase uses ES5 `var` throughout
- Do not add a CSS preprocessor (Sass, Less) — plain CSS only
- Do not replace jQuery with vanilla JS unless the tutorial specifically calls for it
- Do not add a linter or formatter config — there is no CI/CD pipeline
