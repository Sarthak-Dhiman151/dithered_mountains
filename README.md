# Climbing into dither

A quiet, interactive 3D mountain lake rendered entirely through a pixel-dithering shader. Drift through moonlight, leave ripples on the water, light up a ridge, and slide the sky toward dawn. There's nothing to finish.

Built with [Three.js](https://threejs.org/) and custom GLSL shaders in a single `index.html` file, with no build step and no dependencies to install.

## Features

- **Dithered rendering:** every surface passes through a final dither shader, giving the scene a limited-palette pixel look.
- **Time of day:** a vertical slider blends from moonlit night to dawn.
- **Interactive water:** move over the lake to create ripples.
- **Mountain lighting:** click or tap a mountain to illuminate its ridge.
- **Pixel size:** switch between 2x, 3x and 4x pixel scale.
- **Ambient audio:** generated with Web Audio, and only started after you opt in.
- **Accessibility:** full keyboard controls, screen-reader labels, and a "stillness mode" that reduces motion.
- **Responsive:** works with mouse, touch and keyboard.


## Controls

| Input | Action |
| --- | --- |
| Drag | Orbit the landscape |
| Scroll / pinch, or `+` / `-` | Zoom |
| Move over water, or `Space` | Leave a ripple |
| Click a mountain, or `Enter` | Light a ridge |
| Time slider | Moonlight to dawn |
| Arrow keys | Look around |
| `R` | Reset view |
| `M` | Toggle sound |
| `?` | Open the guide |

## Tech

- Three.js 0.160 (WebGL, custom `ShaderMaterial`s)
- Vanilla JavaScript, HTML and CSS
- Web Audio API
- Tailwind CSS (browser build) for utilities
