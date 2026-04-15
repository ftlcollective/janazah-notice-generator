# Mayyit Notice Generator

A lightweight, client-side tool for generating Islamic funeral (Janazah) notice cards — no backend, no dependencies to install, runs entirely in the browser.

![Preview](preview.png)

---

## Features

- **Gregorian + Hijri date** — automatic Hijri conversion with an optional toggle
- **Relations builder** — add, edit, and remove family relations (W/O, S/O, D/O, etc.) with chip UI
- **Pick-up time toggle** — show/hide pick-up time section; optional "TIME CHANGE" banner
- **In Conjunction With** — optional partner organisation field
- **Editable footer** — enter your own contact details
- **Download as PNG** — high-resolution export (4× scale) via html2canvas
- **Zero build step** — single HTML file, open directly in any browser

---

## Quick Start

```bash
git clone https://github.com/ftlcollective/mayyit-notice-generator.git
cd mayyit-notice-generator
# Open index.html in your browser — no server required
open index.html
```

Or simply download `index.html` and open it locally.

---

## Customisation

### Adding your own artwork

The notice card uses CSS placeholder boxes in place of images. To add your own artwork:

1. Place your image files in the project folder.
2. In `index.html`, locate the placeholder elements and replace them with `<img>` tags:

| Placeholder | Suggested filename | Dimensions |
|---|---|---|
| `[ Header Image ]` | `header.png` | 420 × 120 px (approx.) |
| `Left Panel` | `left-panel.png` | 110 px wide, full height |
| Name frame background | `frame.png` | Width of right column |
| Section icons | `icon-home.png`, `icon-clock.png`, etc. | 16 × 16 px |

**Header example:**
```html
<!-- Replace this -->
<div class="img-placeholder">[ Header Image ]</div>

<!-- With this -->
<img src="header.png" alt="" style="width:100%;display:block;" />
```

### Colours and branding

All colours are defined in the `<style>` block at the top of `index.html`. Key variables:

- `.n-bar` — section heading bar background (`#444488`)
- `.n-footer` — footer background (`#333366`)
- `#notice` — card background (`#e8e8e8`)
- `.n-value.time-val` — time value box (`#555588`)

### Password gate

A password gate is **not included** in this template by default. If you need to restrict access, add your own authentication layer (e.g. a simple password prompt or a proper auth provider) before deploying.

---

## Project Structure

```
mayyit-notice-generator/
├── index.html        # Main app — form + live preview + download
└── README.md         # This file
```

Optional assets you can add:
```
├── header.png        # Header banner image
├── left-panel.png    # Left decorative panel
├── frame.png         # Name frame background
├── icon-home.png     # "Will Leave From" icon
├── icon-clock.png    # Time icons
├── icon-janazah.png  # Janazah section icon
└── icon-qabr.png     # "Proceeding To" icon
```

---

## Browser Support

Works in all modern browsers (Chrome, Firefox, Safari, Edge). The PNG download uses [html2canvas](https://html2canvas.hertzen.com/) loaded from CDN.

---

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you'd like to change.

---

## License

MIT License

Copyright (c) 2026 ftlcollective

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
