# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

A plain static website (no build step, no framework, no package manager). Three files:

- `index.html` — page markup, written in Russian
- `style.css` — stylesheet (currently empty)
- `script.js` — client-side JavaScript (currently empty)

## Running locally

Open `index.html` directly in a browser, or serve it with any static file server:

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

No compilation, bundling, or dependency installation required.
