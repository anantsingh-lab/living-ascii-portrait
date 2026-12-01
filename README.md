# ASCII Portrait — Turning Pixels Into Personality

An interactive, animated ASCII portrait in a single HTML file. Drop in any photo and it turns into a living, colour ASCII artwork: glyphs fly in and assemble, the eyes follow your cursor, they blink, and clicks send ripples across the face.

No build step, no dependencies, no server. Your photo is processed locally in the browser and never uploaded.

## Quick start

1. Open `index.html` in a modern browser (Chrome, Edge, Firefox, Safari).
2. Click **Create Your Portrait** and pick a photo, or drag-and-drop one anywhere on the page.
3. No photo handy? Click **Explore Experience** for a built-in demo face.

Optional: serve it locally instead of opening the file directly.

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Features

- **Photo to colour ASCII** — each cell is sampled from the image and mapped to a character by brightness, keeping the photo's colour.
- **Intro assembly** — glyphs start scattered as binary and symbols, then converge and settle into the portrait. Press `R` to replay.
- **Gaze tracking** — the iris shifts toward your cursor; when the cursor is idle the eyes wander on their own.
- **Blinking** — an eyelid sweeps down using skin colour sampled from the cheek, with random pauses and occasional double blinks.
- **Ripples** — click or tap to send a ring across the portrait that displaces and brightens the glyphs.
- **Depth and breathing** — subtle parallax driven by brightness, plus a slow breathing wave and glyph shimmer.
- **Auto-levels + shadow lift** — dark photos are stretched automatically so faces and shadows stay readable (adjust with *Shadow lift* in Tune).
- **Face focus** — after calibration the view zooms to head and shoulders; press `F` for the full photo.
- **Dark / Paper themes**, scanlines and vignette.
- **Tune panel** — live sliders for cell size, contrast, brightness, colour, ripple, gaze, scanlines and shimmer.
- **Export PNG** of the current frame.

## Controls

| Action | Key | Button |
| --- | --- | --- |
| Replay intro | `R` | Replay |
| Calibrate eyes + chin | `C` | Calibrate |
| Face focus (zoom to head + shoulders) | `F` | Focus |
| Debug overlay | `D` | Debug |
| Dark / Paper theme | `T` | Dark / Paper |
| Export PNG | `S` | Export PNG |
| Cancel calibration | `Esc` | — |

The top bar has **Workspace** (hide or show the dock for a clean view), **Controls** (open the Tune panel) and **Upload Photo**.

## Calibration (needed for blinking and gaze)

The app cannot know where the eyes are in an arbitrary photo, so you tell it once:

1. Press `C` (or click **Calibrate**).
2. Click the centre of the **left eye** (as it appears on screen).
3. Click the centre of the **right eye**.
4. Click the tip of the **chin**.

The two eye points set the position, size and tilt of the eye regions, and the chin sets the face height used to size them. Turn on **Debug** (`D`) to see the green eye ellipses and adjust until they sit well over the eyes. If your browser supports the experimental `FaceDetector` API (some Chromium builds), the face is detected automatically and you only need to fine-tune.

## How it works

1. **Fit** — the photo is drawn into an offscreen canvas at the viewport size, and its pixels are read once.
2. **Grid** — the canvas is divided into square cells. For each cell, four sample points are averaged to get its colour and luminance.
3. **Glyph choice** — luminance is mapped onto a character ramp (`.`, `:`, `+`, `*`, `#`, `@` …). In Paper mode the mapping is inverted so dark areas get dense glyphs.
4. **Per-frame effects** — each frame, every cell can be moved and recoloured: intro flight, parallax, breathing, ripples, shimmer.
5. **Eyes** — only the cells inside the eye ellipses are re-sampled each frame, from a position shifted toward the gaze direction (iris movement), or painted with the eyelid colour during a blink.
6. **Overlay** — scanlines and a vignette are drawn on top.

Everything is plain Canvas 2D in one script; the code is organised in labelled sections (layout and sampling, calibration geometry, eyes, renderer, loading, UI).

## Customising

All the main knobs are in the `S` state object at the top of the script:

- `cell` — character size in px (smaller means more detail and more CPU).
- `contrast`, `bright`, `color` — tonal mapping and colour strength.
- `ripple`, `gaze`, `scan`, `shimmer` — effect strengths.

To change the look of the ASCII, edit `RAMP` (dark-to-bright glyph ramp) or `GL` (intro glyphs). Theme colours are CSS variables at the top of the `<style>` block.

## Tips

- Front-facing, well-lit portraits with clearly visible eyes work best.
- If it feels slow on a weak device, raise the **Cell size** in Tune (11–13 is much lighter).
- Photos with transparent backgrounds render only the opaque area.

## Privacy

Photos are read with the browser's File API and drawn to a canvas. Nothing is sent over the network.

## Browser support

Any recent browser with Canvas 2D and pointer events. Touch works: tap for ripples and the eyes follow your finger.
