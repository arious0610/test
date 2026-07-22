# test

This branch adds a simple Progressive Web App (PWA) "Accumulative Timer" that can be installed to an iPhone Home Screen and will persist accumulated seconds between opens.

Files added on branch `timer-pwa`:

- `index.html` — single-file PWA timer implementation.
- `manifest.json` — minimal web app manifest (icons are referenced but not included).

Usage

1. Open the `index.html` on GitHub Pages or raw file URL in Mobile Safari.
2. Tap Share → Add to Home Screen to install as a standalone app.

Notes

- The PWA does not run JavaScript while iOS suspends the browser; the app stores a start timestamp so accumulated time catches up when reopened.
- If you want automatic deployment to GitHub Pages, merge this branch to `main` (or configure Pages to serve from this branch) and enable Pages in repository Settings.
