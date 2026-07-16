# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed (Branding — Full-Bleed App Icon)

- Updated master `pagex-icon-ios.svg` to a **full-bleed, opaque border plate** (edge-to-edge) so iOS applies its own squircle mask with no light/dark-mode bleed through the corners, replacing the earlier inset glow stroke
- Regenerated every derived raster from the updated master so the favicon, PWA install, and iOS Home Screen tile all reflect the new full-bleed border: `apple-touch-icon.png` (180×180), `icon-192.png`, `icon-512.png`, `icon-maskable.png` (tile inset to the inner 80% Android safe zone on a `#0a0e14` bleed), `favicon-16x16.png`, `favicon-32x32.png`, and multi-resolution `favicon.ico` (16/32/48). Verified against a simulated iOS superellipse mask — the border survives on all four sides
- The SVG favicon (`index.html`) and the manifest SVG icon entry now reference `pagex-icon-ios.svg` directly, making the vector favicon consistent with the bordered PNG tiles
- Removed the redundant `icon.svg` — the transparent in-app header logo continues to use `icon-mark.svg`, and the bordered favicon/PWA/Home Screen icons now come from `pagex-icon-ios.svg`
- Service worker cache key rotated (`pagex-v10`) so returning users pick up the refreshed icons

### Added (Branding — iOS App Icon)

- New PAGE•X app icon (`pagex-icon-ios.svg`) — an iOS-style squircle with transparent rounded corners — is now the source of truth for the favicon, PWA, and iOS Home Screen icon
- Generated PNG assets from the master icon: `icon-192.png`, `icon-512.png`, `icon-maskable.png` (safe-zone padded for Android adaptive masks), `apple-touch-icon.png` (180×180, flattened on `#0a0e14` so iOS renders a seamless tile), and `favicon-16x16.png` / `favicon-32x32.png` / `favicon.ico`
- `<link rel="icon">` PNG + `.ico` fallbacks added alongside the SVG favicon for broad browser support

### Fixed (Branding — iOS App Icon)

- **Home Screen bottom border was clipped.** The composited icon had been rasterized from a headless-browser render that shifted the artwork upward, so the bottom of the glowing border fell outside the tile and never appeared on the iOS Home Screen. The icon is now reconstructed deterministically (embedded mark + the master's exact vector glow, body gradient, and border layers) with verified top/bottom symmetry, and `apple-touch-icon.png` is inset to ~92% on a matching gradient bleed so the **complete border on all four sides** survives the iOS squircle mask (verified against a simulated iOS superellipse mask)
- **In-app header logo is now border-free.** Added `icon-mark.svg` — the PAGE•X document-stack mark isolated onto full transparency (tile, glow, and border removed) — and the in-app header (`index.html`) uses it, so the app logo shows no frame while the favicon, PWA, and Home Screen icons keep the complete bordered tile
- Earlier assets were rasterized from only the embedded raster inside `pagex-icon-ios.svg`, which dropped the master's vector cyan glow and border layers; all bordered assets are now rebuilt from the full composite
- Service worker cache key rotated (`pagex-v9`) so returning users pick up the corrected icons

### Changed (Branding — iOS App Icon)

- Refreshed the master `pagex-icon-ios.svg` artwork and regenerated every derived asset from it — `icon-192.png`, `icon-512.png`, `icon-maskable.png`, `apple-touch-icon.png`, `favicon-16x16.png`, `favicon-32x32.png`, and `favicon.ico` — so the favicon, PWA install, iOS Home Screen tile, and in-app header logo all reflect the updated mark
- The in-app header logo uses the optimized transparent mark (`icon-mark.svg`) so the brand mark is consistent everywhere
- `manifest.json` — added a `maskable` icon entry
- Service worker cache key rotated (`pagex-v7`) so returning users pick up the new icons; favicon and touch-icon remain in the precache list

### Added (v1.1 — Pagination & Design)

- **Smart Breaks** — page cuts snap to the nearest whitespace row (per-row ink-density analysis of the source) so text lines are never sliced in half; toggleable, on by default
- **Live cut preview** — dashed extraction lines with `CUT n` chips overlay the uploaded image, updating live as page size, margins, overlap, and smart breaks change
- Keyboard accessibility: option cards, toggle switches, and the upload zone are focusable and operable via Enter/Space; toggles expose `role="switch"` + `aria-checked`; `Escape` closes the menu; visible `:focus-visible` outlines
- VASEY/AI design features: slash-motif section labels, gradient wordmark, HUD corner brackets on the upload zone, live status readout strip, blueprint grid backdrop

### Changed (v1.1)

- Unified slice geometry into a single `computeSlices()` engine consumed by the processor, the page-count estimate, and the preview overlay — the estimate now always matches the real output
- PDF re-pagination: mixed page sizes are normalized to a common width when stitching, total stitch height is capped inside browser canvas limits, and the stitched canvas feeds the pipeline directly (no PNG data-URL round trip)
- App version bumped to v1.1; service worker cache key rotated (`pagex-v5`)

### Fixed (v1.1)

- Page-count estimate previously used different overlap math than processing and could disagree with the generated document
- Uploaded file names are now HTML-escaped before rendering in the preview card
- Page-number footer no longer renders off-canvas when Safe Margins is disabled

### Changed

- `CLAUDE.md` — Rewritten with expanded security standards (auth, input validation, supply chain, production hardening), CI/CD deployment specs (Vercel + GitHub Pages), project structure template, and README spec
- `README.md` — Added centered logo, shields.io badge row (CI, deploy, license, live demo), tech stack table, live demo link, icon assets in project structure

### Fixed

- CI workflow reliability: corrected `actions/checkout` from invalid `v6` to supported `v4` in CI and Pages workflows
- PWA install/runtime stability: removed cross-origin CDN URLs from service worker pre-cache list to prevent install failures
- Runtime dependency loading: switched browser script CDNs to stable jsDelivr package URLs and aligned PDF worker path

### Added

- `index.html` — Core web application with image/PDF/DOCX pagination
- `manifest.json` — PWA manifest for installability
- `sw.js` — Service worker for offline caching
- Repository scaffolding with full project structure
- `CLAUDE.md` — AI assistant conventions and project standards
- `CHANGELOG.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`
- `tasks/` directory for task tracking (`todo.md`, `lessons.md`)
- `.editorconfig` and `.gitignore`
- GitHub Actions CI workflow for markdown linting
- Expanded `README.md` with project overview, tech stack, and usage instructions
- `docs/MANIFEST.md` — file manifest

### Fixed (Historical)

- CSS custom properties: replaced EN DASH (U+2013) with correct double hyphens in all declarations and var() references
- Removed markdown code fence artifacts from HTML template
- Fixed broken docx library link in README (`dolanminda` → `dolanmiu`)
- Added `.lycheeignore` to prevent CI failures on owner-controlled external sites
- Markdownlint CI failure: moved inline config to `.markdownlint-cli2.jsonc` file (inline `config` parameter not supported)
- Node.js 20 deprecation warnings: upgraded `markdownlint-cli2-action` v19 → v22

### Added (CI/Deployment)

- `.markdownlint-cli2.jsonc` — external markdownlint configuration
- `.github/workflows/deploy-pages.yml` — GitHub Pages deployment workflow
- `vercel.json` — Vercel static site deployment configuration
