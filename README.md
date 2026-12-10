# The FOM-O-METER

A single-page interactive web piece about New York's "city that never sleeps" fear of missing out. It opens with a neon sign that lights up on load, then shows a live line of people, a ticket you can pull, and a day/night switch styled like an old theatre set.

**Live site:** https://yuval-harel.github.io/fomometer/

**Documentation:** https://yuval-harel.github.io/fomometer/documentation.html (every feature, animation, hover state and the version history, with screenshots and clips)

## How it's built
- One self-contained file: `index.html` (HTML, CSS and JavaScript, no build step).
- The neon glow is rendered with WebGL bloom.
- The big crowd uses PIXI.js (WebGL) and falls back to Canvas 2D.
- The line of people at the bottom is drawn on a WebGL canvas from a texture atlas.
- The animated parts sit on GPU-composited layers.

## Running it locally
Download `index.html` and open it in Chrome. It needs an internet connection to load PIXI.js from a CDN.
