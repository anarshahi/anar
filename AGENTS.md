# AGENTS.md

## Cursor Cloud specific instructions

This repository contains a single self-contained HTML file (`tetris.html`) — a Neon Tetris browser game with no build system, package manager, or backend.

### Running the application

Serve it with any static HTTP server:

```
python3 -m http.server 8080
```

Then open `http://localhost:8080/tetris.html` in a browser.

### Notes

- No lint, build, or test tooling exists in this repo. The entire application is vanilla HTML/CSS/JS in one file.
- The game loads Google Fonts from CDN (`Orbitron`, `Rajdhani`). It works without network access but falls back to default fonts.
- Audio uses the Web Audio API; no external audio files are needed.
