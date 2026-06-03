# Implementation Plan: J-Spring Presentation Update

## Overview

This is a content/presentation change to a single Slidev Markdown file (`slides.md`) plus a small number of image assets in `/public`. There is no application code and no property-based testing — the design's Testing Strategy explicitly omits Correctness Properties because correctness here is visual/render correctness and asset existence.

The plan edits three slides (title, intro, Q&A) and appends one new slide (closing), and also applies a one-line greeting-string rebrand on the AWS Lambda Code Examples content slide — the single permitted content-slide edit. It documents the PowerPoint-to-Slidev conversion workflow and verifies the deck via an asset-existence check and `npm run build`. The greeting rebrand changes the Kotlin string `"Hello KotlinConf 2025!"` to `"Hello J-Spring 2026!"`; this is a string inside existing code, not J-Spring branding (Requirements 6.6, 7.4), and the slide is otherwise unchanged. Edits to `slides.md` are localized string replacements and are sequenced so they build on one another and end with verification that wires the whole deck together. The two remaining open assumptions (A4–A5) are surfaced as explicit author-action checklist items, because confirming/replacing the QR targets and exporting/naming the two J-Spring images cannot be done by a coding agent. (A2 and A3 were resolved during review: the prize is the "Creative Track Awards" won in the "AWS 10,000 AIdeas Competition", and the intro slide is now text-only with no image — so they are no longer author actions.)

Ordering invariant maintained throughout: `Title (bookend) → [existing content slides, order preserved] → Q&A → Closing (bookend)`.

## Tasks

- [x] 1. Resolve open assumptions and provide assets (author actions)
  - These items are performed by the Slide_Author, not the coding agent; the markdown edits below proceed using the assumed defaults until these are confirmed.
  - [x] 1.1 Confirm or replace the Q&A QR targets (A4)
    - Confirm `/website-qr.png` → `https://elenavanengelenmaslova.github.io/` and `/MediumCleanArchitectureArticle.png` → `https://qrco.de/bekJvR` are still correct, or supply new QR image filenames and/or URLs for the swap path in task 2.4
    - _Requirements: 5.3, 5.4_
    - _Design: Open Assumptions A4; Component 4 (Q&A slide)_
  - [x] 1.2 Export and name the two J-Spring bookend images (A5)
    - Export the J-Spring title and closing screens from the PowerPoint_Source as PNG at 16:9 (~1920×1080) and drop them into `/public` using the agreed filenames (placeholders `JSpringTitle.png` and `JSpringClosing.png`); rename references in `slides.md` if different names are chosen
    - _Requirements: 1.6, 2.6, 3.6_
    - _Design: Open Assumptions A5; Asset inventory (assets to be added); Component 6 (Conversion Workflow)_

- [x] 2. Edit `slides.md` (bookends + intro + Q&A + Lambda code greeting)
  - [x] 2.1 Convert slide 1 into a full-bleed J-Spring title image slide
    - In the first `---` headmatter block, add `layout: image`, `image: /JSpringTitle.png`, and `backgroundSize: contain`
    - Remove the title-slide-specific `background: cover.jpeg` and `class: text-center` (now superseded by `layout: image`)
    - Update the `title:` field to the J-Spring presentation title
    - Remove the `# Clean Architecture for Serverless...` heading and the `<div>Elena van Engelen - Maslova</div>` body so the image carries the title design
    - Preserve the original title-slide Presenter_Notes (`Wow! what a great crowd! ...`)
    - Keep `/JSpringTitle.png` referenced even if the asset is not yet present, so the missing file is identifiable
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6_
    - _Design: Component 1 (Headmatter), Component 2 (Title slide)_

  - [x] 2.2 Append the new full-bleed J-Spring closing slide as the very last slide
    - Add a new `---`-separated slide after the existing Q&A slide using `layout: image`, `image: /JSpringClosing.png`, `backgroundSize: contain`
    - Image only — no QR codes or links on this slide
    - Add a short closing Presenter_Note
    - Ensure ordering: Q&A becomes second-to-last, closing is last; keep `/JSpringClosing.png` referenced even if the asset is not yet present
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.6_
    - _Design: Component 5 (Closing slide)_

  - [x] 2.3 Rework the intro ("Hi, I'm Elena van Engelen 👋") slide as text-only
    - Remove the `<img src="/MeAndBook.jpg" ...>` block
    - Do NOT add any image — the slide is text-only. Note that `/KotlinConfStart.png` and `/KotlinConfEnd.png` are KotlinConf's own branded start/end screens (not presenter photos), so they are not used here
    - Drop the two-column flex layout; use a single-column / full-width bullet list (`<v-clicks>`) using the default theme / light schema, sized to fit without overflowing the slide area
    - Set the talking-point bullets to: Senior Software Engineer (Kotlin / cloud-native); Lead Engineer at AZL (Life & Pensions – NN Group) working with Azure at the day job; AWS as a hobby (distinct from Azure at work); recently won the "Creative Track Awards" in the "AWS 10,000 AIdeas Competition" (phrase timing as "last month"; do NOT assert a monetary prize amount); AWS Community Builder in the Serverless category
    - Remove any `<exact name TBC>` placeholder and do NOT include any "married with children" point
    - Keep the greeting heading "Hi, I'm Elena van Engelen 👋"
    - Replace the now-inaccurate book-photo Presenter_Note with notes consistent with the new text-only content
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7, 4.8, 4.9, 6.3_
    - _Design: Component 3 (Intro slide — now text-only)_

  - [x] 2.4 Confirm or swap the Q&A slide QR codes
    - Reuse path (A4 = existing assets/URLs correct): leave `/website-qr.png` → website and `/MediumCleanArchitectureArticle.png` → Medium article unchanged
    - Swap path (A4 = change needed): replace the relevant `<img src>`, its matching `<a href>`, and the visible link text together as one unit
    - Keep the light background, the "❓ Q&A" heading, the invitation text, and a text label + clickable link beneath each QR matching its target; do not merge onto the dark closing screen
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5, 5.6, 5.7_
    - _Design: Component 4 (Q&A slide)_

  - [x] 2.5 Rebrand the AWS Lambda Code Examples greeting string
    - On the "AWS Lambda Code Examples" slide, replace the single line `.withBody("Hello KotlinConf 2025!")` with `.withBody("Hello J-Spring 2026!")`
    - Change only the quoted string; keep the trailing exclamation mark
    - Preserve the code fence and its ` ```kotlin {all|2,8} ` line-highlight directive, all other code lines, the syntax highlighting, the slide layout, and the slide's presenter notes
    - This is the single permitted content-slide edit and is NOT a branding band
    - _Requirements: 8.1, 8.2, 8.3, 8.4, 8.5, 6.6, 7.4_
    - _Design: Component 7 (AWS Lambda Code Examples slide — example greeting rebrand)_

- [x] 3. Checkpoint - confirm the five `slides.md` edits (title, closing, intro, Q&A, lambda greeting) are localized and the deck still parses
  - Ensure all tests pass, ask the user if questions arise.

- [x] 4. Document the PowerPoint-to-Slidev conversion workflow
  - [x] 4.1 Add a lightweight conversion-workflow section to `README.md`
    - Document exporting a PowerPoint screen as PNG (Widescreen 16:9, ~1920×1080) suitable for full-bleed use
    - Document placing the export in `/public` and referencing it with a root-relative path in `slides.md`
    - Document rendering full-bleed via `layout: image` + `backgroundSize: contain` (note `cover` only if intentional edge-to-edge fill with cropping is wanted)
    - State image-based import is the confirmed approach for the bookends and note the expected filenames `JSpringTitle.png` / `JSpringClosing.png` (A5)
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6_
    - _Design: Component 6 (Conversion Workflow); Aspect ratio guidance_

- [x] 5. Verify the deck
  - [x] 5.1 Run an asset-existence check across `slides.md`
    - Confirm every `image:` / `src=` path referenced in `slides.md` resolves to a file in `/public`
    - Confirm `/MeAndBook.jpg` is no longer referenced and the intro slide references NO image (text-only) — there is no `src=` / `image:` on the intro slide; the KotlinConf PNGs (`/KotlinConfStart.png`, `/KotlinConfEnd.png`) are simply unused
    - Flag the two new bookend placeholders (`/JSpringTitle.png`, `/JSpringClosing.png`) if not yet added — expected pre-talk gap, not a build failure
    - _Requirements: 1.6, 2.6, 4.1, 4.2, 6.5_
    - _Design: Testing Strategy §1 (Asset-existence checks); Asset inventory_

  - [x] 5.2 Run `npm run build` to confirm the deck compiles and slides parse
    - Confirm the production build succeeds with the existing default theme and light color schema
    - Confirm slide ordering from the build output: title first, Q&A second-to-last, closing last
    - _Requirements: 1.1, 2.1, 2.4, 6.4_
    - _Design: Testing Strategy §2 (Build / render verification)_

  - [x] 5.3 Diff `slides.md` for a structural / regression check
    - Confirm edits are confined to the headmatter `title`/title-slide frontmatter, the intro slide, the Q&A slide (only if A4 swap), the appended closing slide, and the one-line greeting change on the AWS Lambda Code Examples slide (`.withBody("Hello KotlinConf 2025!")` → `.withBody("Hello J-Spring 2026!")`), which is the single permitted content-slide edit
    - Confirm `"Hello KotlinConf 2025!"` no longer appears anywhere in `slides.md` and `"Hello J-Spring 2026!"` is present
    - Confirm no other content-slide bodies, frontmatter, or Presenter_Notes changed, and no J-Spring frame/footer/header/band was added to any content slide (the Lambda_Code_Slide greeting is a string-only change, not branding)
    - _Requirements: 6.1, 6.2, 6.6, 7.1, 7.2, 7.3, 7.4, 8.1, 8.5_
    - _Design: Testing Strategy §3 (Structural / regression checks)_

  - [x] 5.4 Manual visual inspection via `npm run dev` (author-performed)
    - Do NOT launch the dev server from automation; the author runs `npm run dev` manually and visually verifies:
      - Slide 1 shows the J-Spring title image full-bleed with no leftover "Clean Architecture..." heading
      - Intro slide is text-only (no image), shows the new full-width talking points without overflow, and uses the correct award wording ("Creative Track Awards" / "AWS 10,000 AIdeas Competition", "last month", no monetary amount)
      - Q&A slide keeps its light background, both QR codes, labels, and clickable links pointing at the correct targets
      - The AWS Lambda Code Examples slide shows `"Hello J-Spring 2026!"` (not "Hello KotlinConf 2025!"), with its code block, line highlighting, and the rest of the slide otherwise unchanged
      - Last slide shows the J-Spring closing image full-bleed with no QR codes
      - All content slides between the bookends are unchanged (content, order, animations, code highlighting); ordering is title first, Q&A second-to-last, closing last
    - _Requirements: 1.1, 1.2, 1.3, 2.2, 2.3, 2.5, 4.1, 4.2, 5.6, 6.1, 7.3, 8.1_
    - _Design: Testing Strategy §2 (visual inspection) and §4 (Bookend fit check)_

- [x] 6. Final checkpoint - confirm the deck builds and bookends are accounted for
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are not implemented by the coding agent: 1.1–1.2 are author decisions/asset provisioning (A4–A5), and 5.4 is a manual, long-running dev-server inspection the author runs.
- Each editing sub-task references granular acceptance criteria and the specific design component it implements for traceability.
- Property-based tests do not apply — the design intentionally omits a Correctness Properties section; verification relies on asset-existence checks, a production build, and visual inspection.
- The deck still compiles before the two J-Spring images are added; the empty bookends are the expected "missing asset" signal (Requirements 1.6, 2.6) and must be resolved before the talk.
- All `slides.md` edits target the same file, so they are scheduled in separate waves below to avoid conflicting writes.

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1", "1.2", "4.1"] },
    { "id": 1, "tasks": ["2.1"] },
    { "id": 2, "tasks": ["2.2"] },
    { "id": 3, "tasks": ["2.3"] },
    { "id": 4, "tasks": ["2.4"] },
    { "id": 5, "tasks": ["2.5"] },
    { "id": 6, "tasks": ["5.1", "5.2", "5.3"] },
    { "id": 7, "tasks": ["5.4"] }
  ]
}
```
