# SKYFORM — Drone Show Studio

A self-contained virtual drone light show for the browser. No npm installation, server, account, API keys or internet connection is required. This is a visual simulation, not flight-control software.

## Run

1. Extract the ZIP into a folder.
2. Open `index.html` in Chrome, Edge, Firefox or Safari.
3. Upload a photo (PNG/JPEG/WebP recommended), or keep the built-in demo.
4. Use Replay to start the show, or Jump to image reveal to inspect the formation.

If your browser restricts local files, open a terminal in the extracted `skyform-optimized` folder and run `python -m http.server 8000` (Windows: `py -m http.server 8000` if needed), then visit `http://localhost:8000`.

## Show timeline (at 1×)

| Time | Formation |
|---|---|
| 0–6 s | Staggered drone takeoff |
| 6–12 s | Animated wave |
| 12–18 s | Rotating sphere |
| 18–24 s | Swirling image transformation |
| 24–32 s | Original-color image reveal |
| 32–38 s | Fireworks finale |

## Controls

- Choose 5,000–100,000 virtual drones. Start at 5,000 on older hardware; higher counts improve image detail but can lower frame rate.
- Drag to orbit; scroll to zoom. Reset camera or Jump to image reveal for a front-on view.
- Adjust speed, glow, cinematic camera, fireworks, ambient synthesized audio and looping.
- Use play/pause, replay, timeline scrubbing, chapter buttons and fullscreen. Space toggles playback when not focused on a control.
- Your photo is decoded and sampled locally. No image is sent to a server. Transparency is composited on a dark background.

## Source files

- `index.html`: interface and controls
- `style.css`: responsive dark studio design
- `app.js`: WebGL shaders, Canvas 2D fallback, image sampling, 3D projection, animation, audio and interactions

Native JavaScript and WebGL/Canvas are used instead of React or Three.js to make the project runnable offline without dependencies. The image is a sampled point formation, so exact photographic detail depends on density, viewport and the source image. It is not a literal flight path plan and does not implement collision avoidance.

## Verification

JavaScript syntax checked with Node. A headless Chromium browser was tested using the page's embedded HTML, CSS and JavaScript because the environment blocked navigation to local URLs. The Canvas fallback successfully rendered a test image and responded to upload, image reveal and drone count changes without page errors. The optimized Canvas fast-raster benchmark at 100,000 drones, in a 1200 × 850 headless browser viewport, reported the following sampled frame rates: takeoff 54 FPS, wave 58.8 FPS, orbit 60 FPS, transformation 60 FPS, image reveal 60 FPS, finale 60 FPS. All samples reported 100,000 drones; the finale sample also included 1,600 fireworks particles. No JavaScript errors were recorded. The full raw results are in `benchmark.json`. The stationary image reveal reuses its rendered frame. These are test-environment measurements, not guaranteed rates on physical devices. Hardware WebGL and direct local-file launch were not verified in this environment.
