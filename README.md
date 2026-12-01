# Kanvas — Photo Editor

A free, Photoshop-style photo editor that runs entirely in the browser. It has layers, selections, retouching, colour grading and AI tools. It works on phones and computers, in English and Bahasa Melayu.

Photos never leave the user's device. The only thing sent anywhere is the written prompt for AI image generation.

> **Bahasa Melayu:** Kanvas ialah penyunting foto percuma gaya Photoshop yang berjalan terus dalam pelayar. Ia ada lapisan, pilihan, retus, gred warna dan alat AI, untuk telefon dan komputer. Foto pengguna tidak dimuat naik ke mana-mana.

## Features

**Editing workspace**
- Layers: blend modes, opacity, show/hide, lock, rename, drag to reorder, duplicate, merge down, merge visible, flatten
- Undo/redo with a clickable History panel
- Zoom and pan (mouse wheel, trackpad, pinch, Space + drag), grid and rule-of-thirds guides
- Free transform: scale, rotate, flip, with numeric input
- Open, drag-and-drop, or paste images; save and reopen layered projects (`.kanvas.json`); export PNG/JPG/WebP with quality and scale

**Tools**
- Move (auto-select, align), rectangle/ellipse select, lasso, magic wand
  - Add, subtract and intersect selection modes
  - Feather, invert
- Crop with aspect ratios and a rule-of-thirds overlay
- Brush, eraser, spot healing, clone stamp, dodge/burn
  - Size, hardness, opacity, flow; pen pressure
- Paint bucket, gradient (linear/radial), text (Google Fonts, outline, shadow, background box), shapes, eyedropper

**Adjustments & looks**
- Exposure, brightness, contrast, highlights, shadows, whites, blacks
- Temperature, tint, vibrance, saturation, hue
- Clarity, sharpen, fade, vignette, grain, split toning, levels, live histogram
- 17 one-tap looks with intensity (Cinematic, Golden hour, Vintage, B&W, Food and more)
- Filters: Gaussian/motion blur, sharpen, pixelate, posterise, threshold, noise, invert, greyscale, sepia, emboss, find edges

**AI**
- **Generate image** from text, with style presets and sizes. Uses [Pollinations.ai](https://pollinations.ai).
- **Remove background**, **blur background** (portrait mode) and **select subject**. These run on the user's device with U²-Net (no upload). For plain studio backdrops there is also a colour-based fallback.
- **Describe your edit**: type "warmer and brighter" or "hitam putih" and the sliders are set for you.
- **Auto enhance**: automatic levels, exposure and white balance.

## Publish it on GitHub Pages

1. Put these files in the repository (this folder is the website; no build step is needed).
2. On GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute the editor is live at `https://<your-username>.github.io/<repository-name>/`.

### Turn on reliable AI image generation (recommended)

Without a key, Pollinations' anonymous tier allows about one image every 45 seconds per visitor and adds a small logo. It may also refuse requests from some websites.

For a public site:

1. Create a free account at <https://enter.pollinations.ai>.
2. Create a **publishable key** (starts with `pk_`).
3. Paste it into `js/config.js`:

```js
window.KANVAS_CONFIG = {
  pollinationsKey: 'pk_your_key_here',
  pollinationsModel: '',
};
```

A publishable key is designed to be visible in website code. Never put a secret key (`sk_`) in this file. Visitors can also paste their own key under **AI → Generator settings**; it is stored only in their browser.

## Project structure

```
index.html            page layout
css/app.css           styles (desktop + phone)
js/config.js          site settings (AI key)
js/i18n.js            English / Bahasa Melayu text
js/core.js            document, layers, selections, history
js/view.js            canvas view, zoom, touch gestures
js/adjust.js          adjustments, looks, filters, healing
js/tools.js           tools and free transform
js/ai.js              AI generation, background removal, smart edit
js/ui.js              panels, options bar, dialogs
js/app.js             menus, shortcuts, file handling
vendor/onnxruntime/   on-device AI runtime (ONNX Runtime Web)
models/u2netp.onnx    subject-detection model (4.6 MB)
build.mjs             optional: builds a single-file dist/index.html
```

To make a single self-contained page, run `node build.mjs`. The result is in `dist/`; keep `dist/vendor` and `dist/models` next to it.

## Keyboard shortcuts

| Key | Action | Key | Action |
|---|---|---|---|
| V | Move | Ctrl+Z / Ctrl+Shift+Z | Undo / redo |
| M | Rectangle/ellipse select | Ctrl+T | Free transform |
| L | Lasso | Ctrl+J | Layer via copy |
| W | Magic wand | Ctrl+A / Ctrl+D | Select all / deselect |
| C | Crop | Ctrl+Shift+I | Invert selection |
| B | Brush | Ctrl+E | Merge down |
| E | Eraser | Ctrl+S | Save project |
| J | Spot healing | Ctrl+Shift+S | Export |
| S | Clone stamp | Ctrl+0 / Ctrl+1 | Fit / 100% |
| O | Dodge / burn | [ and ] | Brush size |
| G | Bucket / gradient | X / D | Swap / reset colours |
| T | Text | Space + drag | Pan |
| U | Shapes | ? | All shortcuts |

## Privacy

Images are opened, edited and exported locally in the browser. Background removal and subject selection run on-device. AI image generation sends only the prompt text to Pollinations.ai.

## Credits and licences

- Kanvas: MIT licence (see `LICENSE`)
- [ONNX Runtime Web](https://github.com/microsoft/onnxruntime) (MIT): on-device AI runtime, in `vendor/onnxruntime/`
- [U²-Net](https://github.com/xuebinqin/U-2-Net) small model `u2netp` (Apache-2.0), ONNX export from [BritishWerewolf/U-2-Netp](https://huggingface.co/BritishWerewolf/U-2-Netp)
- [Pollinations.ai](https://pollinations.ai): text-to-image service
- Fonts from Google Fonts (SIL Open Font License)

See `THIRD_PARTY_NOTICES.md` for details.
