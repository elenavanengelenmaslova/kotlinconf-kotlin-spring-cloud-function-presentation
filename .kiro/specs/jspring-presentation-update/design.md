# Design Document

## Overview

This design adapts the existing Slidev deck `slides.md` — originally delivered at KotlinConf as *"Clean Architecture for Serverless: Business Logic You Can Take Anywhere"* — for an upcoming **J-Spring** presentation. The work is a content/presentation change, not a software change: it edits a single Markdown file, adds a small number of image assets to `/public`, and documents a repeatable PowerPoint-to-Slidev conversion workflow.

The deck is rendered by `@slidev/cli ^51.5.0` (see `package.json`) using the `default` theme, `colorSchema: light`, `canvasWidth: 800`, and the `shiki`/`nord` highlighter. Assets live in `/public` and are referenced from `slides.md` with root-relative paths (for example `/Scaling.png`).

The adaptation touches exactly four slides, adds one, and makes one small in-code string change on a content slide:

1. **Title slide** — replaced by a full-bleed J-Spring title image exported from PowerPoint.
2. **Intro ("about me") slide** — book photo removed, slide becomes **text-only** (no image), talking points updated.
3. **Q&A slide** — QR codes confirmed/updated to point at the website and the Medium clean-architecture article.
4. **Closing slide** — a new, separate final slide added after the Q&A slide, showing a full-bleed J-Spring closing image.
5. **AWS Lambda Code Examples slide** — example greeting string rebranded from `"Hello KotlinConf 2025!"` to `"Hello J-Spring 2026!"` (trailing exclamation kept); slide otherwise unchanged (layout, code, syntax highlighting, line-highlight directive, and presenter notes preserved).

In addition to those bookend/intro/Q&A changes, the example-code greeting string on the **"AWS Lambda Code Examples"** content slide is rebranded from `"Hello KotlinConf 2025!"` to `"Hello J-Spring 2026!"`. This is a localized string edit inside an existing Kotlin code block — it updates the demo text so it matches the J-Spring event — **not** J-Spring branding (no frame, footer, header, or band is added). It is the **one permitted content-slide edit**; the slide is otherwise unchanged.

J-Spring branding is deliberately confined to the two "bookend" slides (title and closing). Every content slide between them is preserved exactly as-is — no frame, footer, header, or branding band is added — because those slides (code with line highlighting, animated F1/business-logic slides, architecture diagrams) are already visually dense. The sole exception is the greeting-string rebrand described above, which is an in-code text change rather than branding.

Because the title and closing screens are supplied as PowerPoint exports rather than recreated natively, they are imported as **full-bleed images** using Slidev's `image` layout. This reproduces the PowerPoint design faithfully without re-implementing it in Markdown/HTML.

### Goals

- Open with the J-Spring title screen; end with the J-Spring closing screen.
- Keep all content slides, their order, frontmatter, and presenter notes untouched.
- Update the intro and Q&A slide content as specified, staying within the default theme and light schema.
- Document a repeatable conversion workflow so the author can re-import PowerPoint screens later.
- Keep the deck rendering cleanly with `slidev` and referencing only assets that exist in `/public`.

### Non-Goals

- No theme change, no global headmatter restructuring (other than the `title` field).
- No branding applied to content slides.
- No re-authoring of the PowerPoint screens as native Slidev markdown.
- No merging of QR codes onto the dark closing screen.

## Architecture

### Source structure

The deck is a single-file Slidev Markdown document. Slides are separated by `---` fences; the first block is the **headmatter** (deck-wide config), and each subsequent slide may carry its own **frontmatter**.

```mermaid
flowchart TD
    A["Headmatter<br/>(theme, colorSchema, canvasWidth, title)"] --> B["Slide 1: Title<br/>(REPLACED → full-bleed image)"]
    B --> C["Content slides 2..N-1<br/>(UNCHANGED — except AWS Lambda Code Examples slide:<br/>greeting string rebranded; intro & Q&A edited in place)"]
    C --> D["Q&A slide<br/>(EDITED: QR targets, stays light bg)"]
    D --> E["Closing slide<br/>(NEW: full-bleed image, very last)"]

    style B fill:#cde4ff
    style C fill:#f8cecc
    style D fill:#fff2cc
    style E fill:#d5e8d4
```

### Edit strategy

All changes are localized string edits to `slides.md` plus new asset files in `/public`. The ordering invariant is:

`Title (bookend) → [all existing content slides, order preserved] → Q&A → Closing (bookend)`

The Q&A slide remains the **second-to-last** slide; the new Closing slide is appended as the **very last** slide. No existing slide is reordered or removed (only the title slide's *content* is swapped, keeping its position as slide 1).

Edits to `slides.md` are confined to: the headmatter `title` / title-slide frontmatter, the intro slide, the Q&A slide, the appended closing slide, **and one localized one-line string replacement on the "AWS Lambda Code Examples" content slide** (`.withBody("Hello KotlinConf 2025!")` → `.withBody("Hello J-Spring 2026!")`). That greeting-string rebrand is the single permitted content-slide edit — a string inside existing code, not J-Spring branding — and the slide is otherwise untouched.

### Full-bleed image rendering approach

Slidev's built-in `image` layout renders an image as the entire slide background. The relevant frontmatter (confirmed against the Slidev layouts documentation, [sli.dev/builtin/layouts](https://sli.dev/builtin/layouts)) is:

```yaml
---
layout: image
image: /JSpringTitle.png
backgroundSize: contain
---
```

- `layout: image` makes the referenced image the full-slide background.
- `backgroundSize` maps to the CSS `background-size` property. Default is `cover`.

**`cover` vs `contain` tradeoff** (this is the key visual decision for the bookends):

| Option | Behavior | Risk |
|--------|----------|------|
| `cover` (default) | Image scales to fill the whole slide; aspect ratio preserved but **edges are cropped** if aspect ratios differ. | A PowerPoint screen with text/logos near the edges can get clipped. |
| `contain` | Image scales so the **entire image is visible**; aspect ratio preserved, no cropping. | If the exported image's aspect ratio doesn't match the slide, **letterbox bars** appear on the sides/top-bottom. |

Because a PowerPoint title/closing screen is a designed layout where nothing should be cropped, **the design recommends `backgroundSize: contain`** and that the exported PNG be produced at an aspect ratio matching the deck so the letterboxing is negligible. See the aspect-ratio guidance under the Conversion Workflow.

### Aspect ratio guidance

The deck sets `canvasWidth: 800`. Slidev's default aspect ratio is **16:9**, so the rendered canvas behaves as 800×450 logical units. To avoid both cropping (`cover`) and letterboxing (`contain`), the PowerPoint screens should be exported at a **16:9** aspect ratio. PowerPoint's default *Widescreen* slide size is already 16:9 (13.333in × 7.5in), so a standard export matches. A practical export resolution that is crisp on projectors and high-DPI displays is **1920×1080** (16:9). If the PowerPoint uses the older 4:3 size, either change it to Widescreen before exporting or accept letterboxing with `contain`.

## Components and Interfaces

In a presentation deck the "components" are slides, their frontmatter, and the assets they reference. The "interfaces" are the root-relative asset paths and the Slidev frontmatter contract.

### Component 1: Headmatter (deck-wide config)

- **Location:** top block of `slides.md`.
- **Change:** update only the `title` field from `'Clean Architecture for Serverless: Business Logic You Can Take Anywhere'` to the J-Spring presentation title. All other headmatter fields (`theme: default`, `colorSchema: light`, `canvasWidth: 800`, highlighter config, transitions) are preserved. (Requirement 1.4, 6.4)
- **Note:** the current headmatter also doubles as the title slide's frontmatter and contains `background: cover.jpeg` and `class: text-center`. Because the title slide is becoming a full-bleed image, the title-slide-specific rendering is handled by adding `layout: image` and `image:`/`backgroundSize` here. See Component 2.

### Component 2: Title slide (bookend — REPLACED)

- **Interface:** `image: /JSpringTitle.png` (placeholder filename, Assumption A5).
- **Construct:** `layout: image` with `backgroundSize: contain`.
- **Content:** the existing `# Clean Architecture...` heading and the `<div>Elena van Engelen - Maslova</div>` are removed because the image carries the title design. (Requirement 1.1, 1.2, 1.3)
- **Frontmatter:** retains the Slidev fields required for slide 1 and the updated `title`. (Requirement 1.4)
- **Presenter notes:** the original title-slide notes (`Wow! what a great crowd! ...`) are preserved unless the author supplies replacements. (Requirement 1.5)
- **Missing-asset behavior:** if `/JSpringTitle.png` is absent, the deck still references the expected path so the author can see exactly which file to drop in. (Requirement 1.6, A5)

Resulting first block (illustrative):

```yaml
---
theme: default
colorSchema: light
layout: image
image: /JSpringTitle.png
backgroundSize: contain
highlighter: shiki
shiki:
  theme: nord
canvasWidth: 800
lineNumbers: true
drawings:
  persist: false
transition: slide-up
css: unocss
title: 'J-Spring 2025 — Clean Architecture for Serverless: Business Logic You Can Take Anywhere'
---

<!--
Wow! what a great crowd! Thank you for being here!
next slide
-->
```

> Note: the original `background: cover.jpeg` and `class: text-center` are removed from the title slide because `layout: image` + `image:` now defines the slide's appearance. The exact J-Spring title wording for the `title:` field is for the author to finalize; the design keeps the talk subtitle so deck metadata stays meaningful.

### Component 3: Intro / "about me" slide (EDITED in place — now TEXT-ONLY)

- **Current state:** heading `# Hi, I'm Elena van Engelen 👋`, a `flex` row with a bullet `<ul>` on the left and `/MeAndBook.jpg` on the right, wrapped in `<v-clicks>`.
- **Changes:**
  - Remove the `<img src="/MeAndBook.jpg" ...>` block. (Requirement 4.1)
  - **The intro slide has no image at all — it becomes text-only.** Note that `/KotlinConfStart.png` and `/KotlinConfEnd.png` are KotlinConf's own branded opening/closing screens (1920×1080), **not** photos of the presenter speaking, so they are not used here. The only personal photo (`/MeAndBook.jpg`) is removed, leaving the slide with no image. (Requirement 4.2)
  - **Drop the two-column flex layout** (bullets left, image right). Use a **single-column / full-width text layout** so the bullets use the full slide width without overflowing. Keep the default theme and light schema. (Requirement 4.2, 4.9)
  - Update talking points to include: Senior Software Engineer (Kotlin / cloud-native), Lead Engineer at AZL (Life & Pensions – NN Group, Azure at the day job), AWS as a hobby (distinct from Azure at work), the "Creative Track Awards" win in the "AWS 10,000 AIdeas Competition" (timing "last month", no monetary prize amount asserted), and AWS Community Builder (Serverless). (Requirements 4.3, 4.4, 4.5, 4.6, 4.7)
  - Keep the existing greeting heading. (Requirement 4.8)
- **Interface:** no image reference remains on this slide; only text content using the default theme / light schema. (Requirement 4.9)
- **Presenter notes:** the current "looking very happy the book is finally finished" note refers to the book photo and is no longer accurate; it should be replaced with notes consistent with the new text-only content (this is a changed slide, so notes may change per Requirement 6.3).

Illustrative edited body:

```html
# Hi, I'm Elena van Engelen 👋

<v-clicks>

<ul class="text-left text-lg leading-relaxed text-slate-700 space-y-4 pt-6 w-full">
  <li><strong>Senior Software Engineer</strong> specializing in Kotlin and cloud-native solutions.</li>
  <li><strong>Lead Engineer</strong> at <strong>AZL (Life & Pensions – NN Group)</strong> — Azure at the day job.</li>
  <li><strong>AWS</strong> as a hobby ☁️ (distinct from Azure at work).</li>
  <li>Recently won the <strong>Creative Track Awards</strong> in the <strong>AWS 10,000 AIdeas Competition</strong> 🏆 (last month).</li>
  <li><strong>AWS Community Builder</strong> in the Serverless category.</li>
</ul>

</v-clicks>
```

> The slide is text-only and uses the full slide width, so there is no image column to balance and no risk of an oversized photo pushing content off-slide. The award is referenced by its exact names — "Creative Track Awards" and the "AWS 10,000 AIdeas Competition" — with the timing conveyed verbally as "last month" and no monetary prize amount asserted (Requirements 4.6, 4.2).

### Component 4: Q&A slide (EDITED in place)

- **Current state:** heading `# ❓ Q&A`, invitation text, and a two-column flex of two QR blocks — `/website-qr.png` → `https://elenavanengelenmaslova.github.io/` and `/MediumCleanArchitectureArticle.png` → `https://qrco.de/bekJvR`, each with a label and a clickable link. Slide frontmatter `class: flex flex-col items-center justify-start h-[100vh] pt-8 space-y-4 px-8`.
- **Changes (two supported paths, gated on Assumption A4):**
  - **Reuse path (A4 = existing assets/URLs are correct):** no change to images or URLs is required; the slide already satisfies Requirements 5.1, 5.2, 5.3, 5.5. The slide stays as-is functionally.
  - **Swap path (A4 = new image or URL needed):** replace the relevant `<img src>` with the author-supplied QR image filename and update the matching `<a href>` and visible link text to the provided URL. (Requirement 5.4)
- **Invariants preserved either way:**
  - Keeps its current light background and readable text/links; it is **not** merged onto the dark closing screen. (Requirement 5.6)
  - Keeps the `❓ Q&A` heading and invitation text unless the author supplies replacements. (Requirement 5.7)
  - Each QR keeps a text label and a clickable link matching the QR target. (Requirement 5.5)
  - Stays the second-to-last slide, immediately before the new Closing slide. (Requirement 2.4)

### Component 5: Closing slide (bookend — NEW, appended last)

- **Interface:** `image: /JSpringClosing.png` (placeholder filename, Assumption A5).
- **Construct:** a new slide separated by `---`, using `layout: image` + `backgroundSize: contain`, appended after the Q&A slide. (Requirement 2.1, 2.2, 2.3)
- **Content:** image only — no QR codes or links (those stay on the Q&A slide). (Requirement 2.5)
- **Missing-asset behavior:** if `/JSpringClosing.png` is absent, the deck references the expected path so the author can identify the missing file. (Requirement 2.6, A5)

Illustrative appended slide:

```yaml
---
layout: image
image: /JSpringClosing.png
backgroundSize: contain
---

<!--
Thank you! Closing / J-Spring branding.
-->
```

### Component 6: Conversion Workflow (documentation artifact)

The repeatable PowerPoint-to-Slidev workflow (Requirement 3) is documented in this design and summarized in the deck/README context. Steps:

1. **Export the PowerPoint screen as an image.** In PowerPoint: *File → Export → Change File Type → PNG*, or *Save As* and choose PNG, selecting "Just this slide". PNG is recommended over JPG for crisp text/logos and lossless edges. (Requirement 3.1, 3.5)
2. **Match the deck aspect ratio.** Ensure the PowerPoint slide size is *Widescreen (16:9)* before export so the PNG matches the deck's 16:9 canvas; export at ~1920×1080. (Requirement 3.5)
3. **Place the file in `/public`.** Use the agreed filenames (`JSpringTitle.png`, `JSpringClosing.png` as placeholders, A5). (Requirement 3.2, 3.6)
4. **Reference it with a root-relative path** in `slides.md` (`image: /JSpringTitle.png`). (Requirement 3.2)
5. **Render it full-bleed** using the `image` layout with `backgroundSize: contain` (use `cover` only if you intentionally want edge-to-edge fill and accept cropping). (Requirement 3.3)
6. **Image-based import is the confirmed approach** for the J-Spring title and closing screens (not native re-authoring). (Requirement 3.4)

### Component 7: AWS Lambda Code Examples slide — example greeting rebrand (EDITED in place)

- **Location:** the `Lambda_Code_Slide` titled **"AWS Lambda Code Examples"** — specifically the slide containing the Kotlin code block annotated with the `` ```kotlin {all|2,8} `` line-highlight directive.
- **Current state:** the code block contains the line `.withBody("Hello KotlinConf 2025!")`.
- **Change:** a single-line, in-string replacement of `.withBody("Hello KotlinConf 2025!")` with `.withBody("Hello J-Spring 2026!")`. (Requirements 8.1, 8.3)
- **Preserved exactly:**
  - The trailing exclamation mark inside the quoted string (`...2026!"`), matching the existing code style. (Requirement 8.3)
  - The code fence and its `` ```kotlin {all|2,8} `` highlight directive — the `{all|2,8}` line-highlight annotation and the language tag are untouched. (Requirements 8.2, 6.6, 7.4)
  - The `shiki`/`nord` syntax highlighting and the rest of the code block (all other lines unchanged). (Requirement 8.2)
  - The slide's layout and Presenter_Notes (`- 2 mins`). (Requirements 8.4, 6.6)
- **Branding boundary:** this is a text/string change inside an existing code block, **not** J-Spring branding. No J-Spring frame, footer, header, or branding band is added to the slide. (Requirement 7.4)
- **Scope:** per the `slides.md` search the `"Hello KotlinConf 2025!"` string occurs **exactly once** (Assumption A6), so this is a single replacement. WHERE the same string were to appear on any other slide, the identical replacement would apply. (Requirement 8.5)

## Data Models

There is no runtime data model. The "data" of this feature is the slide configuration and the asset inventory.

### Slide frontmatter model (full-bleed image slide)

| Field | Type | Value | Purpose |
|-------|------|-------|---------|
| `layout` | string | `image` | Render image as full-slide background |
| `image` | string (root-relative path) | `/JSpringTitle.png`, `/JSpringClosing.png` | The PowerPoint export to display |
| `backgroundSize` | string | `contain` (recommended) / `cover` | Fit policy: no-crop vs fill |

### Asset inventory

**Existing assets referenced after the change (already in `/public`):**

| Asset | Used by | Status |
|-------|---------|--------|
| `/website-qr.png` | Q&A slide | Exists |
| `/MediumCleanArchitectureArticle.png` | Q&A slide | Exists |
| All content-slide images (`Scaling.png`, `ServerlessEvents.png`, `SpringCloudFunction.png`, `SolutionDesign.png`, `CleanArch.png`, `TerraformCDK.png`, `AwsLambda.png`, `AzureFunctions.png`, `BusinessLogic.png`, `Arrow*.png`, `F1Car.jpg`, `cover.jpeg`, etc.) | Unchanged content slides | Exist — must remain referenced |

> The intro slide no longer references any image, so `/KotlinConfStart.png` and `/KotlinConfEnd.png` are **not** used by the deck. They are KotlinConf's own branded opening/closing screens and simply remain as unused files in `/public` (harmless).

**Assets to be added by the author before a clean build (placeholders, A5):**

| Asset | Used by | Status |
|-------|---------|--------|
| `/JSpringTitle.png` | Title slide (bookend) | **MISSING — author must export from PowerPoint and drop into `/public`** |
| `/JSpringClosing.png` | Closing slide (bookend) | **MISSING — author must export from PowerPoint and drop into `/public`** |

**Assets no longer referenced after the change:**

| Asset | Was used by | Note |
|-------|-------------|------|
| `/MeAndBook.jpg` | Intro slide | No longer referenced; file may stay in `/public` (harmless) or be removed by the author. |

> Until `/JSpringTitle.png` and `/JSpringClosing.png` are added, the title and closing slides will render with a broken/empty background. The deck still *compiles*, but the bookends will look empty — this is the expected "missing asset" signal (Requirements 1.6, 2.6) and must be resolved before the talk.

## Error Handling

Because this is a static deck, "errors" are render-time and asset-resolution issues rather than exceptions.

- **Missing bookend asset (`/JSpringTitle.png` / `/JSpringClosing.png`):** The slide renders with an empty/blank background instead of failing the build. Mitigation: the design keeps the expected path explicit so the gap is obvious; the asset inventory flags both as must-add before the talk. (Requirements 1.6, 2.6)
- **Aspect-ratio mismatch on a bookend image:** With `cover`, content near the image edges can be cropped; with `contain`, letterbox bars can appear. Mitigation: export at 16:9 (~1920×1080) and use `backgroundSize: contain`. (Requirement 3.5)
- **Intro slide overflow:** Adding too many talking points could push content past the slide area. Mitigation: the slide is text-only with a single-column, full-width bullet list (no image column to balance), and bullets are kept concise so they fit without overflow. (Requirement 4.2)
- **Broken content-slide image / accidental edit:** Any change outside the four targeted slides risks breaking a content slide. Mitigation: edits are localized string replacements; verification diffs the file and visually checks the unchanged slides. (Requirements 6.1, 6.5)
- **Greeting-string edit alters the code fence or highlight directive:** Editing the `.withBody("Hello KotlinConf 2025!")` line could accidentally change the `` ```kotlin {all|2,8} `` fence/highlight directive or shift the highlighted line numbers. Mitigation: perform a pure in-string replacement that touches only the quoted text (`"Hello KotlinConf 2025!"` → `"Hello J-Spring 2026!"`), leaving the `` ```kotlin {all|2,8} `` directive and all surrounding lines intact. (Requirements 8.1, 8.2, 6.6, 7.4)
- **Frontmatter syntax error:** A malformed `---` fence or YAML key would break parsing for that slide or shift slide boundaries. Mitigation: run `slidev build` and confirm slide count and parsing succeed. (Requirement 6.4)
- **Q&A QR mismatch (A4):** If a QR image and its visible link/label drift apart, the audience is sent to the wrong place. Mitigation: when swapping, update the image, the `<a href>`, and the visible link text together as one unit. (Requirements 5.4, 5.5)

## Testing Strategy

Property-based testing does **not** apply to this feature. The work is UI/presentation content and asset configuration — there are no pure functions or universal "for all inputs" properties to assert. Correctness here is **visual/render correctness** and **asset existence**, verified by building/serving the deck and inspecting it. Accordingly, the Correctness Properties section is intentionally omitted, and verification relies on render checks, asset-existence checks, and structural diffs.

### 1. Asset-existence checks (automated, fast)

- Confirm every `image:`/`src=` path referenced in `slides.md` resolves to a file in `/public`.
- Explicitly confirm the two new bookend assets (`/JSpringTitle.png`, `/JSpringClosing.png`) exist before declaring the deck "build-clean"; if absent, flag them (expected pre-talk gap per Requirements 1.6, 2.6).
- Confirm `/MeAndBook.jpg` is no longer referenced (Requirement 4.1).
- Confirm the intro slide references **no image** (text-only) — there is no `src=`/`image:` on the intro slide (Requirement 4.2).

### 2. Build / render verification

- Run a production build to confirm the deck compiles and slides parse:
  ```bash
  npm run build
  ```
- For visual inspection, the author runs the dev server manually (long-running, must not be launched by automation):
  ```bash
  npm run dev
  ```
  Then visually verify:
  - **Slide 1** shows the J-Spring title image full-bleed, with no leftover "Clean Architecture..." heading. (Requirements 1.1, 1.2, 1.3)
  - **Intro slide** is text-only (no image), shows the new full-width talking points with no overflow, and uses the correct award wording ("Creative Track Awards" / "AWS 10,000 AIdeas Competition", "last month", no monetary amount). (Requirement 4.x)
  - **Q&A slide** keeps its light background, both QR codes, labels, and clickable links pointing at the correct targets. (Requirement 5.x)
  - **AWS Lambda Code Examples slide** shows the rebranded greeting `Hello J-Spring 2026!` in the Kotlin code block, with the code highlighting and line-highlight annotation unchanged. (Requirements 8.1, 8.3)
  - **Last slide** shows the J-Spring closing image full-bleed, with no QR codes. (Requirements 2.x)
  - **All content slides** between the bookends are unchanged (same content, order, animations, code highlighting). (Requirements 6.x, 7.x)

### 3. Structural / regression checks

- Diff `slides.md` to confirm edits are confined to: the headmatter `title`/title-slide frontmatter, the intro slide, the Q&A slide (only if A4 swap), the appended closing slide, and the one-line greeting string change on the AWS Lambda Code Examples slide (`.withBody("Hello KotlinConf 2025!")` → `.withBody("Hello J-Spring 2026!")`). No other slide bodies, frontmatter, or presenter notes change. (Requirements 6.1, 6.2, 6.3, 6.6)
- Confirm the greeting rebrand applied cleanly: `"Hello KotlinConf 2025!"` no longer appears anywhere in `slides.md`, and `"Hello J-Spring 2026!"` is present. (Requirements 8.1, 8.5)
- Confirm slide ordering: Title is first, Q&A is second-to-last, Closing is last. (Requirements 2.1, 2.4)
- Confirm no J-Spring branding markup (frame/footer/header/band) was added to any content slide — including the Lambda_Code_Slide, whose only change is the in-code greeting string. (Requirements 7.1, 7.2, 7.3, 7.4)

### 4. Bookend fit check

- With the real exported images in place, verify on a 16:9 display that `backgroundSize: contain` shows the full PowerPoint design without cropping and with negligible letterboxing. If letterboxing is visible, re-export at 16:9 or switch to `cover` if the author prefers edge-to-edge fill. (Requirement 3.5)

## Open Assumptions

These are carried from the requirements and are resolved either by author confirmation or by the design supporting both paths. A2 and A3 have been resolved during review; A4, A5, and A6 remain open.

| ID | Assumption | How the design handles it |
|----|-----------|----------------------------|
| **A2 (RESOLVED)** | Exact AWS prize name. | **Confirmed:** the prize is the **"Creative Track Awards"**, won in the **"AWS 10,000 AIdeas Competition"**. The intro slide uses these exact names, conveys the timing as "last month", and does **not** assert a monetary prize amount. (Requirement 4.6) |
| **A3 (RESOLVED — N/A)** | Which image to use on the intro slide. | **No image is used.** The intro slide is now text-only, so no KotlinConf image is selected. `/KotlinConfStart.png` and `/KotlinConfEnd.png` are KotlinConf's own branded screens (not presenter photos) and remain unused; `/MeAndBook.jpg` is removed. (Requirement 4.2) |
| **A4** | Whether existing Q&A QR images/URLs are still correct. | Design specifies two paths: **reuse** (no change — existing assets/URLs already satisfy the requirements) and **swap** (replace image + `<a href>` + visible text together). (Requirements 5.3, 5.4) |
| **A5** | Filenames for the new J-Spring title/closing images in `/public`. | Design uses placeholder filenames `/JSpringTitle.png` and `/JSpringClosing.png`, flags both as must-add in the asset inventory, and documents the export-and-drop step in the conversion workflow. Author confirms/renames as needed. (Requirements 1.6, 2.6, 3.6) |
| **A6** | Whether the `"Hello KotlinConf 2025!"` greeting string appears anywhere other than the AWS Lambda Code Examples slide. | The current `slides.md` search finds the string **exactly once** (on the AWS Lambda Code Examples slide), so the rebrand is expected to be a single replacement. WHERE the same string is found on any other slide, the identical replacement to `"Hello J-Spring 2026!"` applies. (Requirements 8.1, 8.5) |
