# Welcome to [Slidev](https://github.com/slidevjs/slidev)!

To start the slide show:

- `npm install`
- `npm run dev`
- visit http://localhost:3030

Edit the [slides.md](./slides.md) to see the changes.

Learn more about Slidev on [documentations](https://sli.dev/).

## Converting a PowerPoint slide into a Slidev slide

The J-Spring title and closing screens are supplied as PowerPoint slides. Rather than re-author them in markdown, import each one as a **full-bleed image**. This keeps the original design intact and is a repeatable process for future updates.

### 1. Export the PowerPoint slide as a PNG

- In PowerPoint: `File → Export → Change File Type → PNG`, or `Save As → PNG` and choose **"Just this slide"**.
- Prefer **PNG over JPG** — it keeps text and logos crisp and the edges lossless.
- Use the **Widescreen 16:9** slide size (PowerPoint's default, 13.333in × 7.5in) and export at roughly **1920×1080**. This matches the deck's 16:9 canvas so the image renders without distortion or letterboxing. If your slide is the older 4:3 size, switch it to Widescreen before exporting.

### 2. Place the export in `/public`

- Drop the PNG into the [`/public`](./public) directory. Files there are served from the site root.
- Reference it from [slides.md](./slides.md) with a **root-relative path**, e.g. `image: /JSpringTitle.png`.

### 3. Render it full-bleed

Use the built-in `image` layout in the slide's frontmatter:

```yaml
---
layout: image
image: /JSpringTitle.png
backgroundSize: contain
---
```

- `layout: image` makes the referenced image the full-slide background.
- `backgroundSize: contain` shows the **entire** image with no cropping — preferred for a designed PowerPoint screen where nothing near the edges should be clipped.
- Use `backgroundSize: cover` **only** if you intentionally want an edge-to-edge fill and accept that the edges may be cropped.

### Bookend assets

Image-based import is the **confirmed approach** for the two J-Spring "bookend" slides (the title and closing screens). The expected filenames in `/public` are:

- `JSpringTitle.png` — the opening title slide.
- `JSpringClosing.png` — the final closing slide.

(Filenames may be adjusted; if you choose different names, update the matching `image:` paths in `slides.md`.)
