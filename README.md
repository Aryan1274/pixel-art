# ✨ Animated Pixel & ASCII Portrait

Turn any photo into a **living, breathing portrait** made of glowing ASCII characters, numbers, binary, hexadecimal, alphabets, or solid pixels — complete with 3D intro animations, eye-tracking, blinking, hair wind physics, and interactive mouse + scroll waves.

Plain HTML + CSS + JavaScript on a `<canvas>`. No libraries, no build step, no install, no backend required, and **your photo never leaves your computer**.

> Based on [pranjal-samaiya/animated-ASCII-portrait](https://github.com/pranjal-samaiya/animated-ASCII-portrait) (original by [@aiwithaarzoo](https://github.com/aiwithaarzoo/animated-ASCII-portrait)), extended with a live **Portrait Studio** UI, **3D Sphere Boom** & multi-intro animations, **Binary / Hex / Numbers / Pixel** modes, **Scroll-reactive ongoing effects**, and **Crop / Zoom / Aspect Ratio** controls.

---

## 🚀 Quick Start (Run Locally)

### Option 1: Direct Open
Double-click **`index.html`** to open it in Chrome, Edge, Firefox, or Safari.

### Option 2: Local HTTP Server (Recommended)
Run a quick local server from this folder:
```bash
python -m http.server 8000
```
Then open **`http://localhost:8000`** in your browser.

---

## 🎨 Features & Studio Controls

You can configure everything on the **Start Screen** before choosing a photo, or adjust it live anytime using the **Tune** button in the floating bottom toolbar.

### 1. Intro Animations (5 Modes)
- **Face Decode (Default):** Camera zooms out from the eyes while characters scramble and decode from the face outward.
- **Matrix Rain:** Characters fall from the top like digital rain and lock into your portrait.
- **Spiral Vortex:** Pixels swirl inward from a vortex and settle into place.
- **Laser Scan:** A glowing scanline sweeps top-to-bottom to reveal the image.
- **3D Sphere Boom:** All pixels gather from around the screen into a rotating **3D sphere**, spin on their axis with perspective depth, and boom/disperse into the final portrait.

### 2. Ongoing Motion (Mouse + Scroll Interactive)
- **Living Breeze (Default):** Subtle breathing, hair strands swaying in the wind, cursor spotlight/ripples, and click ripples.
- **Ocean Waves:** Continuous flowing waves across the portrait; scrolling the mouse wheel boosts wave height and speed.
- **Pulse & Orbit:** Radial energy rings pulsing from the cursor/center; scrolling fires shockwaves.
- **Cyber Glitch:** Horizontal slice glitches and character flickers; scrolling triggers glitch bursts.

### 3. Pixel Styles (6 Modes)
- **Classic ASCII** (` .:-~=+*?!7%8@0`)
- **Numbers (0–9)** (` .:;1723546908`)
- **Binary (0 / 1)** (` .01`)
- **Hexadecimal (0–F)** (` .:0123456789ABCDEF`)
- **Alphabets (A–Z)** (` .:acemnosuvwxzBDGHKMQRW`)
- **Normal Pixels** (solid colored pixel blocks)

### 4. Pixel Quantity (Density Presets)
- **Default (Original):** Balanced original character grid (`CHAR_SIZE = 9.5`, max `130` rows)
- **Low (Chunky):** Larger retro blocks
- **Medium (Sharp):** Finer facial detail
- **High (Ultra):** Maximum character/pixel resolution

### 5. Crop, Zoom & Aspect Ratio
- **Aspect Ratios:** `Original`, `1:1`, `3:4`, `4:5`, `16:9`, `9:16`
- **Zoom (`1.0x – 3.0x`) + Pan Horizontal / Vertical:** Frame distant photos closer around the face without pre-editing the image.

---

## 👁️ Calibrate Eyes & Chin (Blinking + Eye-Tracking)

1. Load or drop any photo onto the page.
2. Press **`C`** (or click **Calibrate** in the bottom toolbar).
3. Click **left eye center**, **right eye center**, and **bottom of the chin**.
4. Blinking and cursor-following eyes turn on immediately, and the calibrated coordinates are copied to your clipboard.

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
|---|---|
| `C` | Calibrate eyes & chin |
| `R` | Replay intro animation |
| `T` | Toggle Dark / Paper theme |
| `D` | Toggle debug overlay (photo + green calibration shapes) |
| `S` | Export current frame as PNG |
| `Esc` | Cancel calibration |
| `Mouse Wheel` | Trigger scroll waves / glitch bursts |

---

## 🔒 Make a Photo Permanent (Optional)

If you want `index.html` to open directly to a specific portrait without picking a file every time (requires [Node.js](https://nodejs.org)):

1. Place your photo in this folder (e.g. `my-photo.jpg`).
2. Run:
   ```bash
   node tools/embed-photo.js my-photo.jpg
   ```
   This creates `my-portrait.js` (git-ignored so your photo stays private).
3. Press `C` in the browser to calibrate, then paste the generated `eyes` and `face` settings into `my-portrait.js`.

---

## 📁 Project Files

| File | Description |
|---|---|
| `index.html` | Main page, start screen options, floating toolbar, and Tune drawer |
| `style.css` | Responsive dark/paper theme styling and glassmorphic controls |
| `animated-ascii.js` | Canvas rendering engine, 3D Sphere Boom, pixel styles, crop/zoom, and physics |
| `portrait.js` | Default portrait configuration |
| `tools/embed-photo.js` | Optional Node.js script to embed a local photo into `my-portrait.js` |

---

## 📄 License

[MIT](LICENSE) — free to use, modify, and share.
