# Repository Guidelines

## Project Structure & Module Organization
This repository contains two standalone prototypes: `full-struct.html` houses the complete tier editor (sidebar, drag targets, and bulk actions) and `split-with-modal.html` demonstrates a lighter workflow that relies on modal detail panes. Both files inline their CSS and JavaScript and import TailwindCSS, Font Awesome, and Inter through CDNs. Keep future experiments at the repo root for parity, and store any shared images or JSON fixtures inside a top-level `assets/` folder to keep paths predictable.

## Build, Test, and Development Commands
- `python3 -m http.server 4173` – launches a zero-config static server so both HTML files can be previewed under `http://localhost:4173`.
- `npx serve .` – Node-based alternative with gzip and directory listings for quick sharing.
- `npx prettier --write "*.html"` – normalizes indentation and attribute wrapping; use `--check` in pre-commit or CI to block drift.
Use the same CDN pattern for new Tailwind plugins or scripts, and document any bundler you add, along with the updated commands.

## Coding Style & Naming Conventions
Use four-space indentation inside `<head>` and `<body>`, keep attributes on a single line until they exceed roughly 100 characters, and group utility classes in the order layout -> spacing -> color to mirror the current files. Reserve IDs for truly unique nodes (e.g., `library-list`) and use kebab-case class names for custom hooks. Inline scripts should stay modular: declare shared state first, helper functions second, and DOM wiring last. If you split logic into external files, mirror the same order and run Prettier before committing.

## Testing Guidelines
Validation is manual. Before pushing, smoke-test both HTML entries in Chrome and Firefox plus a 375px responsive preset to confirm drag/drop, filters, modals, and keyboard navigation continue to work. Watch the console for errors, confirm the Tailwind CDN loads while offline (expect a clear failure message if not), and note any new manual test cases directly in your pull request.

## Commit & Pull Request Guidelines
History currently uses short imperative subjects (e.g., `first commit`); keep summaries under 72 characters, then add optional body lines explaining the user impact and testing performed. Each PR should link its issue, describe the UX change, attach before/after screenshots or GIFs (dragging tiers, modal flows), and call out new dependencies or configuration tweaks. Request at least one review before merging and wait for lint/format jobs (Prettier, HTML validation) to succeed or be waived explicitly.
