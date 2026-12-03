# Kizito Kayizzi — Portfolio

Live site: https://kizito32.github.io

A personal portfolio covering my experience, projects, and skills across software engineering, cloud, and test automation. It's a single self-contained page with a retro terminal look: the text types itself out with typewriter sounds as you scroll.

## Features

- Matrix-style rain background, scanlines, and cursor trail
- Typewriter animation that types each block of text in order, with synthesized key sounds (Web Audio API, no audio files)
- Scroll-triggered section reveals
- Responsive layout

Sound starts after your first click or key press, because browsers block audio until you interact with the page.

## Built with

- HTML, CSS, and vanilla JavaScript
- No frameworks, build step, or dependencies

## Run locally

Open `index.html` in a browser, or serve the folder:

```powershell
python -m http.server 8000
```

Then visit http://localhost:8000.

## Deployment

Hosted with GitHub Pages from the `main` branch (root). The entry point is `index.html`.

## Customising

- Content lives in the HTML sections of `index.html`.
- Typing speed: the `8` and `22` values in `enqueueTyping` (milliseconds per character).
- Typing volume: the gain values in `playTypingSound`.
