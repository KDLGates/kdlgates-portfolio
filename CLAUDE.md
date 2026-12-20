# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Personal portfolio and resume site for Kristopher Gates, hosted on GitHub Pages at www.kdlgates.com (configured via CNAME).

## Architecture

This is a **zero-build static site** — no bundler, no framework, no package manager. The entire site is plain HTML + inline CSS.

- `index.html` — Main portfolio page: a side rail (name, title, status, nav) beside experience, projects, skills, education and contact
- `DESIGN.md` — The design system: tokens, type, color, layout and component rules
- `resume.html` — Single-page resume with print-optimized `@media print` stylesheet and PDF download link
- `Kristopher_Gates_Resume.pdf` — Downloadable resume PDF
- `CNAME` — GitHub Pages custom domain config (`www.kdlgates.com`)

## Development

No build step. Open HTML files directly in a browser or use the local dev server on port 8080 (port 8000 is reserved for other local services):

```
npx serve -l tcp://0.0.0.0:8080
```

There are no tests, linters, or CI pipelines.

## Design System

`DESIGN.md` is the source of truth (a copy is saved in Claude as the Design System "kdlgates.com design system"): tokens, type scale, color rules, the side rail layout and components. In short:

- **Fonts**: Hanken Grotesk (everything), Spline Sans Mono (dates, tags, meta)
- **Colors**: deep teal ground `#12262A`, surface `#18323A`, dark teal `#1A7C77` for the primary button, brighter teal `#5CC2B8` for the title, monogram, status dot and marks, `#7FCFC6` for links
- **Rail**: sticky only when the window is at least 760px tall, so it never gets its own scrollbar
- **No** gradients, glows, emoji or fade-in animations

`resume.html` includes a full `@media print` block that overrides to white background with dark text for clean PDF output. The `@page` rule is set to letter size with zero margins.

## Key Conventions

- All CSS is inline in `<style>` tags (no external stylesheets)
- No JavaScript. Motion is limited to 150ms color changes on hover and focus; no keyframe animations
- Mobile responsiveness via `@media (max-width: 900px)` on `index.html`: the side rail becomes a top block, nav goes horizontal, grids collapse to one column
- The KG monogram (`.monogram` on `index.html`, `nav .logo` on `resume.html`) links to `/`
