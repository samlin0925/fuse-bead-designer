# Fuse Bead Designer 拼豆設計工作台

[繁體中文](README.md) | **English**

A browser-based tool for designing fuse bead art (often called Perler or Hama beads): draw, convert images into patterns, highlight one color at a time while picking beads, and export printable patterns with a bead count. The whole tool is a single `index.html` — no install, no server, no account. Images are processed on your device and never uploaded.

- Author: Sam Lin (samlin0925@gmail.com)
- License: [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE)
- UI languages: Traditional Chinese (Taiwan), Simplified Chinese, English

---

## Quick start

1. Open `index.html` in a modern browser (Chrome, Edge, Safari or Firefox).
2. Pick a language at the top right. Your designs and settings are saved automatically in this browser.
3. Choose a color in the palette and place beads with the Pen, or click **Image to beads** to convert a picture.
4. Click **Export** to create a printable pattern, a finished-look preview, a board-by-board PDF, a shopping list or a project file.

### Publish on GitHub Pages

1. Push this repository to GitHub (keep `index.html` in the repository root).
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select your main branch and the `/ (root)` folder, then **Save**.
4. After a minute the site is live at `https://<your-username>.github.io/<repository-name>/`.
5. In `index.html`, replace the three `YOUR-USERNAME` placeholders in `<head>` with your GitHub username and upload `og-image.png` too, so links shared on Facebook or LINE show a title and preview image.

Any other static host (Netlify, Cloudflare Pages, a plain web server) works the same way: upload `index.html`.

---

## Layout (desktop, tablet and phone)

- **Top bar**: My designs, New design, undo/redo, the prominent **Image to beads** button, Export, language and About.
- **Options bar**: below the view switcher (above the toolbar on phones). It shows only what the current tool needs: brush size, mirror drawing, shape type and outline/filled, or selection actions.
- **Canvas**: a floating toolbar (vertical on the left on desktop and tablet, horizontal at the bottom on phones), with the current color on top — tap it to open the palette. Switch between Design, Pattern, Preview and Build above the canvas; zoom controls sit in a corner. An empty canvas shows a large "Turn a photo into a bead pattern" shortcut.
- **Four tabs**: fixed on the right on desktop and tablet; on phones they live at the bottom and slide up as a drawer (tap the tab again or the canvas to close).
  - **Colors**: current color, palette, add / import / export colors.
  - **Board**: shape, size, board seams, hanging hole and hardware, whole-design flip / rotate / shift.
  - **Materials**: total beads, count per color, stock quantities, copy list, CSV and pattern export.
  - **More**: grid and coordinates, pattern labels and style, reference image, history, project files, clear canvas, language, help, author and license.
- On phones, dialogs such as Image to beads become full-screen single columns with the Apply button pinned to the bottom.

---

## Features

### 0. New design and My designs
- The folder button opens **My designs**: every design saved in this browser, with a thumbnail, size and last-edited time. Open, duplicate or delete (delete asks twice). The design you are editing is saved automatically.
- **New design** lets you set a name, the board shape and size (same options as the Board tab) and whether to keep the current palette. Choose **Create blank** to start from an empty board, or **Start from image**. Your current design is saved to the library first.
- Importing a project file creates a new design instead of overwriting the one you are editing.

### 1. Palette (16 default colors, fully editable)
- 16 basic colors from the Perler range (P01 White, P18 Black, P05 Red, …), each with a name, brand code, HEX value and a pattern symbol.
- Built-in libraries of real, purchasable brand colors: Perler (117), Hama (89), Artkal (176) and MARD (221).
- Edit any color (picker or HEX), its name, code or symbol, or disable / delete it.
- Changes update the canvas, the pattern and the bead count immediately — no reconversion needed.
- Import / export palettes as JSON. When you replace the palette, existing beads move to the closest new color (CIEDE2000).

### 2. Board shape and size
- Shapes: square, circle, hexagon, heart, star, bear, cat, and a custom shape (toggle usable pegs with the Mask tool).
- Sizes: small 14×14, large 29×29, two boards 58×29, four boards 58×58, circle Ø15 / Ø29, hexagon 29, or any custom size from 4 to 200 pegs.
- Pegs outside the shape are hatched and can't hold beads; boards larger than 29 can show 29×29 seams.

### 3. Hanging hole and building helpers
- Hanging hole: none, single (top center) or custom positions, shown as a metal ring on the canvas and the pattern.
- Hardware hints: keyring, lobster clasp, ball chain, eye pin or strap, plus a reminder to get jump rings.
- Grid lines, 5×5 / 10×10 section lines and A1 / B2 coordinates (the hovered row and column light up).
- Single-color highlight: click the eye icon on a palette color or any row in the materials list to show only that color.

### 4. History (undo / redo)
- `Ctrl/Cmd + Z` to undo, `Ctrl/Cmd + Shift + Z` or `Ctrl + Y` to redo, up to 150 steps.
- Covers drawing, erasing, filling, shapes, selections, image conversion, palette edits, board shape / size, holes and whole-design transforms.
- Click any entry in the history list (More tab) to jump back to it.

### 5. Image to beads
**Image sources**
- Choose a file, or drag an image or an image link in.
- **Image URL**: paste an `https://…` link and press Load or Enter. This only works for sites that allow cross-origin access (CORS); otherwise a message explains why and suggests copying the image and pasting it instead.
- **Clipboard**: press Ctrl/Cmd + V anywhere in the dialog (or paste an image onto the canvas to open the dialog). On phones, tap the paste box and long-press → Paste. Images copied from web pages and image URLs both work.

**Pixel art 1:1**
- When the image is pixel art (including pixel art scaled up by a whole number), an **Import 1:1** button appears: one pixel becomes one bead, with no styling or dithering.

**Choose the area to keep (crop)**
- Drag inside the box to move it, drag a corner to resize, or drag outside to draw a new box.
- **Lock to board ratio** is on by default, so the result is never stretched. **Center & fill** takes the largest centered area; **Whole image** keeps everything.
- The preview follows the crop live, and the reference image only shows the cropped area.

The conversion has three steps:

**1. Image**
- **Board shape & size**: the same options as the Board tab, changeable live while converting (shape, preset boards, custom width / height, or "Match image ratio"). The preview updates instantly and shows the real size (with 5 mm beads) and how many 29×29 boards you need. The canvas isn't touched until you click **Apply to canvas**, and the board change and conversion form a single undo step.
- **Automatic image-type detection**: cartoons and line art turn on **Keep black outlines** and switch to block sampling (the main color of each peg), so outlines don't blend into muddy browns and greys. Flat illustrations also use block sampling; photos keep averaged sampling.
- Background removal and line detection work at several times the board resolution, while thin outlines still exist, so the background can't leak into enclosed areas such as eye whites or a pale mouth.
- With Small-board clarity turned off, cartoons on small boards (under 40 pegs) show a hint suggesting a bigger board, with a one-click button.
- Fit mode, contrast, saturation, and removal of the background touching the edges (handles uneven backgrounds such as gradient skies).
- **Small-board clarity**: turns on automatically for cartoons and illustrations on boards up to 40 beads wide, and can be toggled by hand. Lines are thinned to one bead wide, redundant inner lines between two clearly different colors are dropped, and small high-contrast features (eyes, cheeks, noses) are guaranteed at least one bead and protected from smoothing and cleanup. A character stays recognizable even at 16×16 or 22×22: fewer beads, and easy enough for kids.
- **Style (make it cute)**: Original, Cute cartoon, Soft pastel or Bright pop. Uses classic image processing only — **no AI**, no paid service, nothing uploaded:
  - Kuwahara edge-preserving smoothing turns noisy photo textures into clean color blocks while keeping outlines;
  - block sampling keeps small details such as eyes as solid shapes;
  - per-style saturation, brightness or pastel adjustments.
- **Dark outline**: adds a ring of the darkest available color around the subject (use with background removal).
- **Smooth blocks**: replaces isolated single beads with the most common surrounding color.

**2. Which colors** (only real, purchasable brand colors)
- Color source: My stock, current palette, Perler, Hama, Artkal or MARD. Search by code or name, select all / none, tick individual colors.
- **My stock**: the colors you actually own. Tick colors in a brand library and click **Add to My stock**. Stock is saved in this browser for next time and included in project files.
- **Lock output to My stock colors**: the result uses only colors in your stock; the setting is remembered.

**3. How many colors**
- Analyzes color richness and detail and suggests a deliberately small number of colors (simple 4–8, illustration / pet 8–14, detailed 14–24; fewer for cute styles), with one-click Clean / Suggested / Detailed.
- Or set "Up to N colors" with the slider, or choose no limit.
- Method: cluster in CIELAB space, then snap each cluster to the closest real color you ticked, so the result never exceeds N colors.
- Clusters are weighted by the square root of their area, so small but important colors (eye whites, a mouth) aren't swallowed by large areas; when keeping outlines, the darkest color is reserved for lines and pupils.
- **Missing-color suggestions**: if part of the image has no close match among your colors, the tool suggests which brand color to add (for example a pale cream) — one click adds it and reconverts. If the color limit is the real problem, it offers "+2 colors".
- **Drop stray colors**: colors with fewer than 3 beads merge into a close color, so you buy fewer colors.
- Optional Floyd–Steinberg dithering. All color matching uses CIEDE2000 (ΔE00).
- The preview lists the brand colors used and their counts; they are added to your palette when you apply.

### 6. Export and share
Tick **Mirror the output** at the top of the Export dialog to flip patterns, previews and PDFs left to right — useful when working or ironing from the back, or for designs with text.

| Type | Format | Contents |
| --- | --- | --- |
| Bead pattern | PNG | Color code / symbol / number in each bead, color or high-contrast black & white, coordinates on all sides, section lines, materials table |
| Finished preview | PNG / JPG | Unironed (round beads) or ironed (flat) look on white, wood, dark or transparent backgrounds |
| Board-by-board print | PDF | Page 1 is an overview with the materials list, then one page per 29×29 board at 1:1 actual size (midi 5 mm or mini 2.6 mm, A4 or Letter), with a 50 mm scale bar and per-board bead counts |
| Shopping list | CSV | Brand, code, name, HEX, beads, buy (+10%), in stock and short (opens directly in Excel) |
| Project file | JSON | Pattern, board settings, holes, palette, My stock, build progress, optionally the last 30 history steps |
| Palette | JSON | Name, brand, code, HEX, symbol, enabled |

Exported images carry a footer: "Made with Fuse Bead Designer · by Sam Lin · CC BY 4.0". JSON files include `generator`, `author` and `license` fields, and the copied materials list ends with the product name.

### 6-1. Drawing and selection tools
- **Brush size**: 1×1, 2×2, 3×3 (`[` and `]`).
- **Mirror drawing**: left–right, top–bottom or 4-way, for the Pen, Eraser, Fill and Shapes; guide lines appear on the canvas.
- **Shapes** (U): line, rectangle, ellipse, outline or filled; hold Shift for squares, circles or horizontal / vertical / 45° lines.
- **Select** (S): drag to select, drag inside to move; copy / cut / paste (Ctrl/⌘ + C / X / V), Delete, flip horizontally or vertically, rotate 90°, arrow keys nudge by one peg, Ctrl/⌘ + A selects all. Pasting an image onto the canvas opens Image to beads.
- **Whole design** (Board tab): flip, rotate 90° and shift by one peg. Asymmetric board shapes (heart, star, …) become custom shapes when flipped or rotated, so no beads are cut off.
- The Hole and Mask tools live in the Board tab's hole and shape sections to keep the toolbar short (shortcuts O and M still work).
- **Shortcuts & tips** (More tab, or press `?`) lists every shortcut.

### 7. Build mode
- Switch to **Build** above the canvas, tap beads to mark them done (drag to mark several); done beads fade with a check mark.
- **Row by row** highlights one row and shows how many beads are left; **Row done** checks the whole row and moves to the next. Use ↑ / ↓ on a keyboard.
- A progress bar shows beads done and the percentage, and tells you when it's time to iron.
- Progress is saved in this browser and in project files; reset it with one click (undoable).

### 8. Mirror view
- The mirror button in the canvas corner flips the display left to right without changing the design; coordinates still refer to the original columns.

### 9. Replace and merge colors
- In the color editor, **Replace all with** swaps every bead of one color for another.
- **Merge similar** lists color pairs below a ΔE00 threshold (less-used colors merge into more-used ones); untick any pair, then merge in one step.
- **Remove unused** clears palette colors that aren't on the board. All undoable.

### 10. Reference image
- After converting an image, the (cropped) source is kept. The image button in the canvas corner overlays it semi-transparently for touch-ups; set the opacity in the More tab.
- You can also load a separate tracing image. The reference stays in this browser only.

### 11. Stock quantities and shopping list
- In the Materials tab, **My stock quantities** records roughly how many beads you have per color; the materials list flags "short N" and totals the shortfall.
- **Finished: deduct beads used** subtracts this design's bead counts from your stock (undoable).
- **Download CSV shopping list** lists beads per color, suggested amount to buy, stock and shortfall.

---

## Keyboard shortcuts

| Keys | Action |
| --- | --- |
| `B` / `E` / `G` / `I` | Pen / Eraser / Fill / Picker |
| `S` / `U` | Select / Shapes |
| `H` / `O` / `M` | Pan / Hole / Mask |
| `[` / `]` | Smaller / bigger brush |
| `Ctrl/⌘+A`, `Ctrl/⌘+C/X/V`, `Delete`, arrow keys | Select all, copy / cut / paste, delete, nudge the selection |
| `?` | Shortcuts & tips |
| `Space + drag`, right / middle mouse drag | Pan |
| Mouse wheel, `+` / `-`, `0` | Zoom, fit |
| `Esc` | Clear highlight and selection |
| `↑` / `↓` (Build mode) | Previous / next row |
| `Ctrl/Cmd + Z`, `Ctrl/Cmd + Shift + Z`, `Ctrl + Y` | Undo, redo |

On phones and tablets: pinch to zoom and pan, or use the Pan tool.

---

## File formats

Project file (`*.fusebead.json`), example structure:

```json
{
  "format": "fuse-bead-project",
  "version": 1,
  "generator": "拼豆設計工作台 Fuse Bead Designer",
  "author": "Sam Lin",
  "license": "CC BY 4.0",
  "title": "My bead design",
  "state": {
    "W": 29, "H": 29,
    "shape": "square",
    "mask": null,
    "grid": [-1, 5, 5, "...one color id per peg, -1 = empty"],
    "palette": [{ "id": 5, "name": "Red", "brand": "Perler", "code": "P05", "hex": "#F01820", "symbol": "◆", "enabled": true }],
    "holes": { "mode": "single", "cells": [] },
    "hw": "keyring",
    "board": true
  },
  "stock": [{ "brand": "Perler", "code": "P05", "name": "Red", "hex": "#F01820", "qty": 500 }],
  "done": { "W": 29, "H": 29, "idx": [] },
  "history": { "undo": [], "redo": [] }
}
```

Palette files (`format: "fuse-bead-palette"`) contain a `colors` array with the same fields as `palette` above (without `id`).

---

## Localization

All UI text lives in the `DICT` array inside `index.html`, one row per string:

```js
['key', '繁體中文（台灣）', '简体中文', 'English'],
```

To add a language, add its code to `LANGS`, append a translation to every `DICT` row, and add an option to the language `<select>`. Static HTML text is marked with `data-i` (text), `data-ia` (aria-label), `data-it` (title) and `data-ip` (placeholder).

---

## Technical notes

- Plain HTML, CSS and JavaScript in one file — no framework, no build step. Fonts load from Google Fonts (system fonts are used offline).
- HTML5 `<canvas>` renders the board, patterns and previews, drawing only the visible area and supporting high-DPI screens.
- Color: sRGB → CIELAB (D65), matching with CIEDE2000; color reduction uses area-weighted k-means++ in Lab space with a fixed random seed for stable results.
- The PDF is written directly by the page (no library), with pages rendered at 200 dpi.
- History uses snapshots; designs, stock and preferences are stored in the browser's `localStorage` (export a project file to move devices or back up).

---

## License and attribution

This work is licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)** — see [LICENSE](LICENSE). You are free to:

- **Share** — copy and redistribute the material in any medium or format;
- **Adapt** — remix, transform and build upon the material, for any purpose, including commercially.

The one condition is **attribution**: credit Sam Lin as the original author, link to the license, and indicate if changes were made. Example:

> Based on Fuse Bead Designer by Sam Lin (samlin0925@gmail.com), licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)

Third-party data and trademarks are listed in [NOTICE.md](NOTICE.md).
