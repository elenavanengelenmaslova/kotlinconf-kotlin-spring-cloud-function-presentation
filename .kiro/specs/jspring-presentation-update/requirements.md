# Requirements Document

## Introduction

This feature adapts the existing Slidev presentation "Clean Architecture for Serverless: Business Logic You Can Take Anywhere" (originally delivered at KotlinConf) for an upcoming J-Spring presentation. The presentation source is a single Slidev markdown file (`slides.md`) using `@slidev/cli ^51.5.0`, the default theme, and a light color schema. Slide assets live in the `/public` directory and are referenced from markdown with root-relative paths (for example `/MeAndBook.jpg`).

The adaptation covers five areas:

1. Replacing the current title slide with a J-Spring-branded title screen supplied via PowerPoint, and adding the PowerPoint-supplied J-Spring closing screen as a new final slide.
2. Defining a repeatable workflow for importing/converting PowerPoint slides into the Slidev deck.
3. Reworking the "about me" introduction slide to remove the book photo and become a text-only "about me" slide (no photo) with updated talking points (Creative Track Awards win in the AWS 10,000 AIdeas Competition, AWS Community Builder, AWS as a hobby vs Azure at work).
4. Updating the QR codes on the Q&A slide so they point to the presenter's website and her Medium clean-architecture article.
5. Rebranding the example-code greeting string on the "AWS Lambda Code Examples" slide from "Hello KotlinConf 2025!" to "Hello J-Spring 2026!" so the demo code matches the J-Spring event.

J-Spring branding is intentionally limited to the title and closing slides (the "bookends"). The content slides between them — code blocks with line highlighting, animated F1/business-logic slides, and architecture diagrams — are already visually dense, so no J-Spring frame, footer, header, or branding band is applied to them. The single exception is the example-code greeting string described in area 5 above: this is a text/string change inside an existing code block on a content slide, not a J-Spring frame, footer, header, or branding band, and the slide is otherwise unchanged.

This is a content and presentation task. Requirements focus on slide content, visual layout, asset handling, and the PowerPoint-to-Slidev conversion workflow rather than runtime software correctness. Throughout, the existing presenter notes and overall talk flow are preserved wherever a slide is not explicitly changed.

> **Confirmed scope decisions** (resolved during review):
> - **A1 (confirmed)** — The J-Spring title and closing screens are imported as full-bleed image files exported from PowerPoint and placed in the Public_Directory (image-based, not recreated as native Slidev markdown). J-Spring branding applies only to these two bookend slides; no branding overlay, frame, footer, header, or band is applied to any content slide.
> - **A2 (confirmed)** — The AWS prize is the "Creative Track Awards", won in the "AWS 10,000 AIdeas Competition". These exact names are used on the Intro_Slide, the timing is conveyed as recent ("last month"), and no monetary prize amount is asserted.
> - **A3 (resolved — N/A)** — No image is used on the Intro_Slide. The Intro_Slide becomes text-only, so no KotlinConf speaking image is selected. The available `/public/KotlinConfStart.png` and `/public/KotlinConfEnd.png` files are KotlinConf's own branded opening/closing screens rather than photos of the presenter speaking, and the only personal photo (`/MeAndBook.jpg`) is removed.
> - The QR codes remain on the existing QA_Slide, which keeps its current light background for readability. The QR codes are not merged onto the dark J-Spring closing screen.
> - The J-Spring closing screen is a separate final slide positioned after the existing QA_Slide, so the QA_Slide is second-to-last and the J-Spring closing image is the very last slide.

> **Open items to confirm during review** (each is captured as an assumption in the relevant requirement and marked with `[ASSUMPTION]`):
> - **A4** — Whether the existing QR images and target URLs (`/public/website-qr.png` → `elenavanengelenmaslova.github.io`, `/public/MediumCleanArchitectureArticle.png` → `qrco.de/bekJvR`) are still correct, or whether new QR images and/or URLs are required.
> - **A5** — The filenames the presenter will use for the new J-Spring title and closing image assets in `/public`.
> - **A6** — Whether the "Hello KotlinConf 2025!" greeting string appears on any slide other than the "AWS Lambda Code Examples" slide; the current search of `slides.md` finds it only on that slide, so the rebrand defined in Requirement 8 is expected to apply to a single occurrence.

## Glossary

- **Deck**: The Slidev presentation defined in `slides.md` and rendered by `@slidev/cli`.
- **Slidev**: The markdown-based presentation tool (`@slidev/cli ^51.5.0`) that renders the Deck.
- **Slide_Author**: The person editing `slides.md` and managing assets (the presenter, Elena van Engelen-Maslova).
- **Title_Slide**: The first slide of the Deck, shown when the presentation opens.
- **Closing_Slide**: A new final slide added after the existing Q&A slide, sourced from the PowerPoint closing screen.
- **Intro_Slide**: The "about me" slide currently titled "Hi, I'm Elena van Engelen 👋".
- **QA_Slide**: The existing content slide titled "❓ Q&A" that displays QR codes; after the changes it is the second-to-last slide, immediately before the Closing_Slide.
- **Content_Slide**: Any slide between the Title_Slide and the Closing_Slide, including code blocks with line highlighting, animated F1/business-logic slides, and architecture diagrams.
- **Lambda_Code_Slide**: The Content_Slide titled "AWS Lambda Code Examples" that contains the Kotlin code block with the `.withBody("Hello KotlinConf 2025!")` greeting string.
- **PowerPoint_Source**: The externally supplied PowerPoint file containing the new J-Spring title screen and closing screen.
- **Imported_Asset**: An image file derived from a PowerPoint screen and placed in `/public` for use by the Deck.
- **Public_Directory**: The `/public` folder whose files are served at root-relative paths (for example `/cover.jpeg`).
- **Conversion_Workflow**: The documented, repeatable steps for turning a PowerPoint screen into a Slidev slide.
- **Presenter_Notes**: The Slidev speaker notes contained in `<!-- ... -->` blocks within each slide.
- **Full_Bleed_Slide**: A slide whose imported image fills the entire slide area, used to reproduce a PowerPoint screen faithfully.

## Requirements

### Requirement 1: Replace the Title Slide with the J-Spring Title Screen

**User Story:** As the Slide_Author, I want the Deck to open with the J-Spring-branded title screen from the PowerPoint_Source, so that the presentation is correctly branded for the J-Spring event.

#### Acceptance Criteria

1. WHEN the Deck is opened, THE Deck SHALL display the J-Spring-branded title screen as the first slide.
2. THE Deck SHALL render the J-Spring title screen in place of the previous title slide titled "Clean Architecture for Serverless: Business Logic You Can Take Anywhere".
3. THE Title_Slide SHALL display the J-Spring title Imported_Asset as a Full_Bleed_Slide so that the screen matches the PowerPoint_Source layout.
4. THE Title_Slide SHALL retain the Slidev frontmatter fields required by Slidev for the first slide, including the `title` field updated to the J-Spring presentation title.
5. THE Title_Slide SHALL preserve the existing Presenter_Notes of the original title slide unless the Slide_Author provides replacement notes.
6. IF the J-Spring title Imported_Asset is not present in the Public_Directory, THEN THE Deck SHALL reference the expected asset path so that the Slide_Author can identify the missing file. `[ASSUMPTION A5]`

### Requirement 2: Add the J-Spring Closing Screen as the Final Slide

**User Story:** As the Slide_Author, I want the J-Spring-branded closing screen from the PowerPoint_Source added as the last slide, so that the presentation ends with correct J-Spring branding.

#### Acceptance Criteria

1. THE Deck SHALL include the J-Spring closing screen as the Closing_Slide positioned as the very last slide, immediately after the existing QA_Slide.
2. WHEN the Deck reaches its final slide, THE Deck SHALL display the J-Spring closing screen.
3. THE Closing_Slide SHALL display the J-Spring closing Imported_Asset as a Full_Bleed_Slide so that the screen matches the PowerPoint_Source layout.
4. THE Deck SHALL retain the existing QA_Slide and all slides preceding it in their current order, with the QA_Slide positioned second-to-last immediately before the Closing_Slide.
5. THE Closing_Slide SHALL NOT contain any QR codes or links, which remain on the QA_Slide.
6. IF the J-Spring closing Imported_Asset is not present in the Public_Directory, THEN THE Deck SHALL reference the expected asset path so that the Slide_Author can identify the missing file. `[ASSUMPTION A5]`

### Requirement 3: Define the PowerPoint-to-Slidev Conversion Workflow

**User Story:** As the Slide_Author, I want documented steps for converting PowerPoint screens into Slidev slides, so that I can import the supplied title and closing screens and repeat the process for future updates.

#### Acceptance Criteria

1. THE Conversion_Workflow SHALL document how to export a PowerPoint screen as an image file suitable for Full_Bleed_Slide use.
2. THE Conversion_Workflow SHALL specify that each exported image is placed in the Public_Directory and referenced from `slides.md` using a root-relative path.
3. THE Conversion_Workflow SHALL specify the Slidev slide construct used to render a Full_Bleed_Slide, including the frontmatter required to make the image fill the slide.
4. THE Conversion_Workflow SHALL document the image-based import path (PowerPoint screen exported as an image and placed in the Public_Directory) as the confirmed approach for the J-Spring title and closing screens.
5. THE Conversion_Workflow SHALL specify the recommended image format and an aspect ratio consistent with the Deck so that imported screens render without distortion.
6. THE Conversion_Workflow SHALL document how the Slide_Author provides the PowerPoint screen assets, including the expected filenames in the Public_Directory. `[ASSUMPTION A5]`

### Requirement 4: Rework the Introduction Slide Content

**User Story:** As the Slide_Author, I want the Intro_Slide updated to remove the book photo and present my current achievements and roles as a text-only slide, so that the audience sees an accurate and current introduction.

#### Acceptance Criteria

1. THE Intro_Slide SHALL exclude the book photo currently referenced as `/MeAndBook.jpg`.
2. THE Intro_Slide SHALL NOT display any photo or image, using a text-only layout, and SHALL use the full slide width for the talking points without overflowing the slide area.
3. THE Intro_Slide SHALL state that the Slide_Author is a Senior Software Engineer specializing in Kotlin and cloud-native solutions.
4. THE Intro_Slide SHALL state that the Slide_Author is a Lead Engineer at AZL (Life & Pensions – NN Group) working with Azure at the day job.
5. THE Intro_Slide SHALL convey that the Slide_Author uses AWS as a hobby, distinct from Azure at work.
6. THE Intro_Slide SHALL state that the Slide_Author recently won the "Creative Track Awards" in the "AWS 10,000 AIdeas Competition", conveying the timing as "last month", and SHALL NOT assert a monetary prize amount.
7. THE Intro_Slide SHALL state that the Slide_Author is an AWS Community Builder in the Serverless category.
8. THE Intro_Slide SHALL retain the slide heading greeting "Hi, I'm Elena van Engelen 👋" unless the Slide_Author provides a replacement heading.
9. THE Intro_Slide SHALL present its content using the default theme and light color schema consistent with the rest of the Deck.

### Requirement 5: Update the Q&A Slide QR Codes

**User Story:** As the Slide_Author, I want the QA_Slide QR codes to point to my website and my Medium clean-architecture article, so that the audience can reach the correct resources.

#### Acceptance Criteria

1. THE QA_Slide SHALL display a QR code that links to the Slide_Author's personal website.
2. THE QA_Slide SHALL display a QR code that links to the Slide_Author's Medium clean-architecture article.
3. WHERE the existing QR images and target URLs remain correct, THE QA_Slide SHALL continue to use `/website-qr.png` linking to `https://elenavanengelenmaslova.github.io/` and `/MediumCleanArchitectureArticle.png` linking to the Medium clean-architecture article. `[ASSUMPTION A4]`
4. IF the Slide_Author provides a new QR image or URL for either resource, THEN THE QA_Slide SHALL reference the provided image and link to the provided URL.
5. THE QA_Slide SHALL display, beneath each QR code, a text label and a clickable link matching the QR code target.
6. THE QA_Slide SHALL retain its current light background with readable text and links, and SHALL NOT be merged onto the dark J-Spring closing screen.
7. THE QA_Slide SHALL preserve its existing heading "❓ Q&A" and the existing invitation text unless the Slide_Author provides replacements.

### Requirement 6: Preserve Unchanged Slides, Flow, and Presenter Notes

**User Story:** As the Slide_Author, I want all slides not explicitly changed to remain intact, so that the established talk flow and speaker notes are preserved.

#### Acceptance Criteria

1. THE Deck SHALL preserve the content, order, and frontmatter of every slide that is not the Title_Slide, the Intro_Slide, the QA_Slide, or the new Closing_Slide.
2. THE Deck SHALL preserve the Presenter_Notes of every slide whose visible content is unchanged.
3. WHEN a changed slide retains presenter talking points that are still accurate, THE Deck SHALL keep those Presenter_Notes.
4. THE Deck SHALL continue to render successfully with `@slidev/cli` using the existing default theme and light color schema after all changes are applied.
5. THE Deck SHALL continue to reference only assets that exist in the Public_Directory so that no slide displays a broken image.
6. WHERE a Content_Slide is the Lambda_Code_Slide, THE Deck SHALL permit exactly one change to that slide — the example-code greeting string rebrand defined in Requirement 8 — and SHALL otherwise preserve that slide's layout, code block, syntax highlighting, and Presenter_Notes.

### Requirement 7: Limit J-Spring Branding to the Bookend Slides

**User Story:** As the Slide_Author, I want J-Spring branding to appear only on the title and closing slides, so that the dense content slides stay uncluttered and readable.

#### Acceptance Criteria

1. THE Deck SHALL apply J-Spring branding only to the Title_Slide and the Closing_Slide.
2. THE Deck SHALL NOT add any J-Spring frame, footer, header, or branding band to any Content_Slide.
3. THE Deck SHALL preserve the existing visual layout and available slide area of every Content_Slide, including code blocks with line highlighting, animated F1/business-logic slides, and architecture diagrams.
4. THE Deck SHALL treat the example-code greeting string rebrand defined in Requirement 8 as a text/string change inside an existing code block rather than J-Spring branding, so that no J-Spring frame, footer, header, or branding band is added to the Lambda_Code_Slide.

### Requirement 8: Rebrand the Example Code Greeting

**User Story:** As the Slide_Author, I want the demo/example code greeting rebranded from KotlinConf to J-Spring, so that the example matches the J-Spring event.

#### Acceptance Criteria

1. THE Deck SHALL replace the example code string "Hello KotlinConf 2025!" with "Hello J-Spring 2026!" on the Lambda_Code_Slide.
2. THE Deck SHALL preserve the surrounding code block, its syntax highlighting, and the rest of the Lambda_Code_Slide unchanged apart from the greeting string.
3. THE Deck SHALL preserve the trailing exclamation mark in the greeting string so that the rebranded string matches the existing code style.
4. THE Deck SHALL preserve the Presenter_Notes of the Lambda_Code_Slide.
5. WHERE any other slide contains the same "Hello KotlinConf 2025!" string, THE Deck SHALL apply the same replacement to "Hello J-Spring 2026!". `[ASSUMPTION A6]`
