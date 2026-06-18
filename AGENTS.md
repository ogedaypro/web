# web

## Cursor Cloud specific instructions

This repository is a **static website** (plain HTML/CSS/JS, no build step) deployed to GitHub Pages via `.github/workflows/static.yml`. The site root is the repo root; `index.html` is the entry point.

- There are **no dependencies to install**, no package manager, and **no lint/test/build commands**. The update script is intentionally a no-op.
- To run it for development, serve the repo root with any static file server, e.g. `python3 -m http.server 8000` (then open `http://localhost:8000/index.html`).
- Gotcha: `index.html` contains a JavaScript snippet that force-redirects `http://` to `https://`. Plain `http://localhost` will redirect and fail. To view it locally without editing source, serve over HTTPS (self-signed cert) and open the `https://` URL directly, or navigate straight to an `https://` URL.
- The bottom toast notification (`notyf`) and the web fonts load from external CDNs (`jsdelivr`, Google Fonts); these may not render if outbound network access is restricted. The core page (banners + card grid) renders fully without them.
