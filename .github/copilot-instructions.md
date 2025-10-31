<!-- Short, actionable instructions for AI coding agents working on this repo -->
# Copilot instructions — Viet Hotel static site

This repository is a small multi-page static website (HTML + CSS, some inline JS). The goal of these instructions is to give an AI coding agent the minimal, precise context needed to be productive without asking basic questions.

Key facts
- Multi-page static site: pages are plain HTML files in the repo root (e.g. `index.html`, `booking.html`, `Sapa.html`) and styles live under `CSS/`.
- No build system, package manager, or server-side code. Changes are reflected by opening the HTML in a browser or serving the folder with a simple static server.
- Some interactive behavior is implemented with small inline scripts (see `index.html`, `booking.html`). Local browser storage is used for a simple login flag.

Important files & patterns
- `index.html`: main entry, includes many CSS files (`CSS/main.css`, `CSS/header.css`, `CSS/slider.css`, etc.). Use it as the primary example of layout and header/footer reuse.
- `booking.html`: booking form UI. Shows a simple payment selector with `onchange='showPaymentDetails()'` and inline style rules. Look here for UX and input patterns.
- `CSS/`: per-feature CSS files (header, footer, booking, slider). Pattern: one CSS file per visual component/section.
- `img/`: images used by pages. Keep relative paths intact when moving files.
- `icon/themify-icons/` and external FontAwesome CDN usage — icons are a mix of local and CDN resources.

Small, concrete examples to reference
- Login flag (read/write): `localStorage.getItem("isLoggedIn")` is used in `index.html` to toggle the login button and user area.
- Booking page payment select (the select element with id `payment-method`) uses an `onchange` handler to show/hide additional inputs; prefer minimal DOM-safe edits and keep function names consistent.

Conventions and constraints (discoverable)
- Filenames: pages live at repo root and use Pascal/normal name (`index.html`, `Dalat.html`, `Sapa.html`) — keep relative links consistent.
- CSS split by feature — add new rules in the matching CSS file (e.g., add booking-specific styles to `CSS/booking.css`). Avoid creating large global overrides in `main.css` unless cross-cutting.
- Inline small scripts are acceptable and common in this project; prefer small, explicit functions (no bundler or module system expected).
- Keep Vietnamese text and accents intact; files use UTF-8 (meta charset present).

Developer workflows
- Preview locally: open `index.html` in a browser, or run a simple static server from the repository root. Example (PowerShell):
```
python -m http.server 8000
# then open http://localhost:8000/index.html
```
- Editing: update the HTML and the per-feature CSS file. Confirm images and relative links load correctly (check DevTools Network tab).
- No automated tests or CI present — create one-off smoke checks (open main pages and inspect console) when changing interactive code.

What to watch for when editing
- Path sensitivity: links and image paths are relative and resolved by the browser; moving files requires updating relative references.
- Inline JS uses simple DOM APIs and global function names. Avoid renaming functions unless you update the inline handlers in HTML.
- Visual layout depends on many small CSS files. When troubleshooting styling, search `CSS/` for the selector (avoid appending global !important overrides unless necessary).

If a pre-existing `.github/copilot-instructions.md` exists
- Merge instead of replacing: preserve any repository-specific guidance already present. Look for unique tips (commands, test scripts) and fold them into this file.

Next steps for the human reviewer
- Tell the agent if you'd like stronger conventions (for example, add a `CONTRIBUTING.md` with coding rules, or add a tiny local preview script).

If anything above is unclear or incomplete, ask for the specific area to expand (build/preview, CSS conventions, or interactive flows like booking/login).
