# Copilot / AI agent instructions — Pr-ctica-Taller-Responsive

This is a small static repository of HTML/CSS exercises (root files like `Ex1.html`, `ex1.css`, `Ex2.html`, ...). There are no build tools, package managers or test runners. Use these notes to be immediately productive editing and previewing files.

1) Big picture
- Purpose: a set of standalone responsive exercises. Each `ExN.html` is an exercise page and the matching CSS is `exN.css` (note case differences across files). There is no JS or server-side code.
- Layout: HTML files use standard head/meta tags (see `Ex1.html` for the canonical head: DOCTYPE, `lang="en"`, `meta viewport`). CSS is plain stylesheet files in the repo root.

2) How to run / preview locally
- No build step. Open files directly in a browser or run a static server.
- Recommended quick options (PowerShell):

  - Open file in default browser:
    Start-Process .\Ex1.html

  - Run a local static server (serves files from repository root):
    python -m http.server 8000
    # or if Python launcher: py -3 -m http.server 8000

  - In VS Code, use the Live Server extension and open `Ex1.html`.

3) Project-specific gotchas and conventions
- File name case matters: HTML files are named `Ex1.html` (capital E) while CSS files are `ex1.css` (lowercase). Match the exact filename in links.
- Several HTML files use absolute-root paths for stylesheets (for example `Ex1.html` contains `<link rel="stylesheet" href="/ex1.css">`). When editing, prefer relative paths (`href="ex1.css"`) unless you intentionally want a server-root path.
- Many CSS files are currently empty. Before adding styles, check the corresponding HTML file for the classes used. Example: `Ex1.html` uses `class="nav_bar"` and `class="nav_links"` in the header — style those selectors when implementing the exercise UI.

4) Editing patterns and examples
- Preserve the top-level HTML structure: keep `<!DOCTYPE html>`, `html[lang]`, and the `meta viewport` tag. These are present across exercises.
- Example safe change request you can apply without asking: "Replace `/ex1.css` with `ex1.css` in `Ex1.html` and create a minimal mobile-first rule in `ex1.css` that sets `box-sizing: border-box` and a base font-size." If you make this change, update only the linked href and add a few CSS rules in `ex1.css`.
- When adding new files, follow the existing pattern: `ExN.html` (HTML) and `exN.css` (stylesheet). Keep both files in the repo root.

5) What not to assume
- There is no package.json, no bundler config, no CI config. Do not attempt to run npm/yarn commands or add build steps unless the user asks.
- There are no automated tests to run in this repo. Manual visual verification via a browser is the primary validation.

6) Helpful quick checks for PRs
- Verify that HTML file links to the correct CSS filename (exact case and relative path).
- Open the modified `Ex*.html` in the browser or Live Server and confirm responsive behavior for narrow and wide viewports.
- Avoid renaming many files in a single change — keep diffs small and focused so the student can review.

If anything in these instructions is unclear or you want the agent to follow a stricter rule-set (for example, always convert absolute `/` hrefs to relative ones), tell me which rule to make authoritative and I will update this file.
