# Texture Atlas Generator (Browser Version)

Combine four textures into a single 2×2 texture atlas, right in the browser. Pick or drop your images, set the tile size, watch the atlas update live, and download it as a PNG. Nothing is uploaded anywhere: all processing happens locally on your machine.

![Screenshot of the Texture Atlas Generator showing four texture slots, tile size settings and a live atlas preview](screenshot.png)

**Live demo:** https://lwinterdev.github.io/textureatlasgenerator/

## Features

- Four texture slots in the same positions as the atlas (top left, top right, bottom left, bottom right)
- Pick files or drag and drop; dropping several images fills the slots in order
- Tile width and height set separately, with one-click presets for 64 to 2048 px
- Live preview with optional cell guides and a checkerboard to show transparency
- Inputs of any size are resized to the tile size; a "stretched" label warns when the aspect ratio changes
- Transparency (alpha) is preserved in the exported PNG
- Light and dark theme, follows the system setting
- Works on phone-width screens
- Opens with four sample textures loaded, so there is something to see right away

## How to use

1. Open `index.html` in a browser (double-click it, or visit the live demo).
2. Click a slot or drop an image on it. Repeat for all four.
3. Set the tile width and height, or click a preset.
4. Press **Download PNG**.

The output size is `(2 × tile width) × (2 × tile height)`. Download stays disabled until all four slots are filled.

## Run it locally

There is no build step and no dependencies, so opening the file is enough. If you prefer a local server:

```
python -m http.server 8000
```

then visit `http://localhost:8000/web/` from the project root.

## Publish it on GitHub Pages

GitHub Pages serves from the repository root or a `/docs` folder. Either copy `index.html` and `screenshot.png` into a `docs/` folder, or rename `web/` to `docs/`. Then go to **Settings → Pages**, choose "Deploy from a branch", select your branch and the `/docs` folder, and save. The page appears at `https://<username>.github.io/<repo>/` after a minute or so. Put that link in the "Live demo" line above.

## How it works

The whole app is one HTML file with plain JavaScript and no libraries.

- **Loading:** each file is decoded with `createImageBitmap`, which keeps the alpha channel.
- **Layout:** image `i` goes into column `i % 2` and row `floor(i / 2)`, the same row-major order as the C++ version.
- **Compositing:** a `<canvas>` of `2·tileW × 2·tileH` is cleared to transparent, and each image is drawn into its cell with `drawImage(bitmap, x, y, tileW, tileH)`. The browser does the resizing with high-quality smoothing.
- **Export:** `canvas.toBlob(..., 'image/png')` creates the file, which is saved through a temporary download link.
- **Preview:** the preview canvas is the real atlas, scaled by CSS. It switches to pixelated scaling when enlarged so textures stay sharp, and the guide lines are a separate overlay that never appears in the export.

## Limits and known differences

- Tiles are limited to 4096 px, so the atlas is at most 8192 × 8192. Larger canvases fail or use too much memory in many browsers.
- Resizing uses the browser's canvas smoothing, so results can differ very slightly from the C++ version, which uses stb.
- Images are stretched to the tile size, not cropped or letterboxed.
- No padding between tiles yet. If you use the atlas with mipmaps in a game engine, neighbouring textures can bleed into each other at lower mip levels.
- Developed and tested in Chromium. It uses standard APIs (`createImageBitmap`, canvas, `toBlob`), but it has not been checked in other browsers.

## Possible next steps

- Padding with edge extrusion to prevent bleeding
- A configurable grid instead of fixed 2×2
- Export a JSON file with each tile's UV coordinates
- Fit and crop modes besides stretching
