---
name: PSYC 1000U Final Exam Study Guide
description: Four lecture chapters set as colour-banded psychology paperbacks, read as a calm book page.
colors:
  memory-ink: "#c2410c"
  memory-text-light: "#b23c0b"
  memory-text-dark: "#ff9a6b"
  personality-ink: "#2f7d4f"
  personality-text-light: "#2a7047"
  personality-text-dark: "#7fd0a0"
  disorders-ink: "#b8326a"
  disorders-text-light: "#a82d60"
  disorders-text-dark: "#f38bb5"
  social-ink: "#2c5ea8"
  social-text-light: "#2c5ea8"
  social-text-dark: "#8fb3f2"
  paper: "#ffffff"
  paper-dark: "#141518"
  ink: "#17181b"
  ink-dark: "#ebe9e4"
  muted: "#585b63"
  muted-dark: "#a6a9b0"
  rule: "#dedfe3"
  rule-dark: "#2d3036"
  cover-text: "#ffffff"
typography:
  cover-numeral:
    fontFamily: "Cabin, Gill Sans, Gill Sans MT, Calibri, sans-serif"
    fontSize: "128px"
    fontWeight: 700
    lineHeight: 0.78
    letterSpacing: "-0.03em"
  chapter-title:
    fontFamily: "Cabin, Gill Sans, Gill Sans MT, Calibri, sans-serif"
    fontSize: "clamp(44px, 6vw, 84px)"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.015em"
  section-title:
    fontFamily: "Cabin, Gill Sans, Gill Sans MT, Calibri, sans-serif"
    fontSize: "32px"
    fontWeight: 700
    lineHeight: 1.12
    letterSpacing: "-0.01em"
  subsection:
    fontFamily: "Cabin, Gill Sans, Gill Sans MT, Calibri, sans-serif"
    fontSize: "21px"
    fontWeight: 700
    lineHeight: 1.25
  minor-heading:
    fontFamily: "Cabin, Gill Sans, Gill Sans MT, Calibri, sans-serif"
    fontSize: "18px"
    fontWeight: 700
  cover-meta:
    fontFamily: "Cabin, Gill Sans, Gill Sans MT, Calibri, sans-serif"
    fontSize: "15px"
    fontWeight: 600
    lineHeight: 1.5
    letterSpacing: "0.02em"
  spine:
    fontFamily: "Cabin, Gill Sans, Gill Sans MT, Calibri, sans-serif"
    fontSize: "15px"
    fontWeight: 600
  margin-label:
    fontFamily: "Cabin, Gill Sans, Gill Sans MT, Calibri, sans-serif"
    fontSize: "14px"
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: "0.04em"
  body:
    fontFamily: "Atkinson Hyperlegible, system-ui, -apple-system, Segoe UI, Roboto, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.6
    fontFeature: "\"tnum\""
  small:
    fontFamily: "Atkinson Hyperlegible, system-ui, -apple-system, Segoe UI, Roboto, sans-serif"
    fontSize: "15px"
    fontWeight: 400
spacing:
  page-gutter: "64px"
  page-gutter-phone: "18px"
  column-gap: "48px"
  contents-width: "300px"
  margin-gutter: "6.5rem"
  section-gap: "48px"
  note-gap: "24px"
components:
  spine-tab:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    typography: "{typography.spine}"
    padding: "0 22px"
    height: "56px"
  spine-tab-active:
    backgroundColor: "{colors.memory-ink}"
    textColor: "{colors.cover-text}"
  cover-band:
    backgroundColor: "{colors.memory-ink}"
    textColor: "{colors.cover-text}"
    typography: "{typography.cover-meta}"
    padding: "20px 64px 16px"
    height: "150px"
  sections-button:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.paper}"
    padding: "0 20px"
    height: "48px"
---

# Design System: PSYC 1000U Final Exam Study Guide

## Overview

**Creative North Star: "The Colour-Banded Paperback"**

Each chapter opens like the cover of a mid-century psychology paperback: a flat band of one chapter ink, a giant chapter numeral, a white title band closed by a thick ink rule, then a numbered contents page. Past the cover, the page goes quiet. Notes read as a book page in a hyperlegible face, and the world is carried by the margin, the contents numerals and a pale wash of the chapter ink, never by containers.

The page is a single static HTML file assembled from chapter fragments: every `<section class="chapter">` becomes a spine tab automatically. A fifth section, the Practice quiz (`id="quiz"`), is the last spine tab: the final exam practice questions with instant marking, per-section scores and progress saved in `localStorage`.

It refuses the docs-site look: no sidebar of rounded callout boxes, no side-stripe alerts, no cards with shadows in the reading column.

**Key Characteristics:**
- One flat cover ink per chapter, owning spine, cover band, contents numerals, in-class tint and exam-tip marker.
- White stock and near-black ink in light; warm off-white ink on near-black stock in dark.
- Cabin for every structural voice; Atkinson Hyperlegible for reading text.
- Provenance (Slide / In class / Exam tip / Try it) always visible, set in the margin on wide screens.
- Square everywhere: no radii, no decorative shadows.

## Colors

Four saturated cover inks on plain stock; everything else is neutral, and the ink is scoped to its own chapter.

### Primary (chapter inks)
- **Memory Orange** (#c2410c): Ch. 8 cover band, spine chip, contents numerals, tint source. Text variant #b23c0b light, #ff9a6b dark.
- **Personality Green** (#2f7d4f): Ch. 14. Text variant #2a7047 light, #7fd0a0 dark.
- **Disorders Cerise** (#b8326a): Chs. 15–16. Text variant #a82d60 light, #f38bb5 dark.
- **Social Blue** (#2c5ea8): Ch. 13, and the page default when no chapter is in scope. Text variant #2c5ea8 light, #8fb3f2 dark.

- **Quiz Graphite** (#4b4f58): the Practice quiz cover, spine and summary. Text variant #4b4f58 light, #c3c7cf dark. Inside the quiz, each section takes its own chapter ink.

### Answer states (quiz only)
- **Right** (#1d7a46 light, #74d49d dark) and **Wrong** (#b42318 light, #ff8f85 dark): marked option fills, feedback rule, question dots and score bars. Always paired with a text label (“Your answer”, “Correct answer”, “Not quite”), never colour alone.

Each chapter sets `--c` (the flat ink, used for fills and rules) and `--c-text` (the `light-dark()` text variant, used for any ink-coloured type, links and focus rings).

### Neutral
- **Paper** (#ffffff / #141518 dark): the page ground.
- **Ink** (#17181b / #ebe9e4 dark): body text, spine-bar rules, the Sections button fill.
- **Muted** (#585b63 / #a6a9b0 dark): summaries, captions, contents entries, "Slide" and "Try it" labels.
- **Rule** (#dedfe3 / #2d3036 dark): hairlines between articles, table rows, figure keylines.
- **In-class tint**: `color-mix(in srgb, var(--c) 9%, var(--bg))` in light, 13% in dark. Derived, never a fixed hex.

### Named Rules
**The One Ink Per Chapter Rule.** A chapter uses only its own ink; no chapter borrows another's, and no fifth accent is introduced for UI. The quiz’s graphite and its right/wrong pair are the only exceptions, and they never appear in the notes.

**The Two-Variant Rule.** Fills and rules use the flat ink `--c`; type set in the ink always uses `--c-text`, so it holds AA on both grounds. Never set text in the flat ink on the dark ground.

**The White-On-Ink Rule.** Anything filled with the chapter ink (cover band, active spine, pyramid apex) carries #ffffff type, in both themes.

## Typography

**Display / Label Font:** Cabin (self-hosted, weights 500–700), fallback Gill Sans, Calibri. The Johnston/Gill humanist paperback-cover voice: spines, cover numerals, titles, headings, margin labels, table headers, buttons.
**Body Font:** Atkinson Hyperlegible (self-hosted, 400 and 700, roman and italic), fallback system-ui. Set with tabular numerals page-wide.

### Hierarchy
- **Cover numeral** (700, 128px, 0.78, -0.03em; 64px on phone): chapter number bottom-right of the cover band, decorative and `aria-hidden`.
- **Chapter title** (700, clamp 44–84px, 1.0, -0.015em): the H1 in the white title band.
- **Section title** (700, 32px, 1.12, -0.01em; 27px on phone): article H2 with its two-digit section numeral in `--c-text`, matching the contents list: inline before the title below 1180px, hung in the margin column (20px, right of the label gutter) from 1180px up. Never stacked above the heading.
- **Subsection** (700, 21px, 1.25) and **minor heading** (700, 18px).
- **Body** (400, 17px, 1.6, measure 68ch): all notes.
- **Small** (400, 15px): captions, tables, contents entries, legend, notes.
- **Margin label** (600, 14px, 1.4, +0.04em): provenance labels.
- **Cover meta / spine** (600, 15px; meta +0.02em, 13px on phone): lecture and exam line, spine tabs.

## Layout

- Sticky spine bar (56px; tabs 48px on phone), then per chapter: full-bleed cover band (min 150px), title band, then a two-column grid of a 300px sticky contents column and a reading column, 48px apart, inside 64px page gutters, max 1440px.
- At 1180px and up a 6.5rem margin gutter opens left of the reading column for provenance labels (right-aligned, 22px clear of the text), and the title band splits into summary (72ch) plus legend and exam-tips index.
- At 900px and below: single column, 18px gutters, cover stacks (meta under numeral), contents collapses into a Show/Hide box, a fixed "Sections" button appears bottom-right while the contents are out of view, multi-column grids drop to one column, wide tables scroll with a sticky first column.
- Rhythm: 48px between articles (hairline divider), 24px between notes, 12px paragraph spacing. Articles cap at 68ch + 40px.
- Every article is deep-linkable (`scroll-margin-top: 72px`). Print hides chrome and puts each chapter on its own page.

## Elevation & Depth

Flat. Depth is tonal (ink tint behind in-class notes) and structural (rules), never cast.

**Shadow Vocabulary:**
- `0 0 0 1px var(--line)`: a keyline around slide figures, not a shadow.
- `0 6px 18px rgb(0 0 0 / .25)`: the floating phone "Sections" button only, the one element that sits above content.
- Figure lightbox: `rgb(10 12 16 / .92)` scrim.

**The Flat Stock Rule.** Nothing in the reading column casts a shadow.

## Shapes

Square corners everywhere; no `border-radius` is used. Form language is the bookbinder's: the 10px ink rule under the title band (8px on phone), 3px ink top rules on exam tips, cards, flow steps and table headers, 1px ink rules framing spine tabs, 1px hairlines between articles and rows, a 1px dashed muted rule above "Try it" activities. Markers are 10px filled ink squares (exam tips, contents tip flags) and the 14x26px ink chip on each spine.

## Components

### Spine bar
The one index always in view. Course name, then one tab per chapter: ink chip, chapter number in bold, name. Tabs separated by 1px ink rules; hover fills with the chapter tint; the selected tab fills with the chapter ink, white text and a white chip. Focus uses the global 2px `--c-text` outline at 2px offset.

### Cover band and title band
Full-bleed ink band with the lecture and exam line bottom-left and the cover numeral bottom-right, followed by the white title band (H1, muted summary, legend, "Exam tips in this chapter" index) closed by the thick ink rule.

### Contents
"Contents" heading, entries numbered `01`, `02`… in bold Cabin `--c-text`; muted entry text, ink on hover, ink and bold for the current section; a 10px ink square flags sections holding exam tips. Sticky on desktop; a bordered Show/Hide disclosure on phone.

### Provenance notes (signature)
Labels are CSS pseudo-content, never markup, so the content stays word for word:
- **Slide**: plain flow, muted label.
- **In class**: block on the chapter tint (14px 20px padding), label in `--c-text`.
- **Exam tip**: 3px ink top rule plus a 10px filled ink square, label in `--c-text`; terms inside revert to body ink.
- **Try it**: 1px dashed muted top rule, muted label.

### Content devices
Cards (3px ink top rule, no box), two- and three-up grids, tables (Cabin 14px headers over a 2px ink rule), flow steps joined by CSS chevrons, a centered pyramid on tint with an ink apex, video transcripts in `<details>` between hairlines, key terms bold in `--c-text`.

### Figures
Slide images on a white ground with a 1px keyline, max 440px tall, zoom-in cursor, opening a full-screen lightbox with a white Close button (44px min height). Captions 15px muted, 62ch, naming the slide number.

### Practice quiz
Two columns like a chapter: a sticky “Sections & scores” rail (each section an ink chip, name, right/total and a right/wrong bar; Retry my mistakes; Reset) and the question sheet (section line in `--c-text`, numbered 40px question dots, the stem in the body face at 21px, options as full-width ruled rows with a 32px letter box). Picking an answer locks the options, marks right and wrong with fill plus label, and reveals feedback under a 3px right/wrong rule: verdict, your pick, why the pick is wrong (when the notes define it), why the key’s answer is right, and a link to the notes section. Finishing a section shows a 64px score, the missed questions and retry buttons. On phones the rail collapses behind a bordered toggle that shows the overall score.

## Do's and Don'ts

### Do:
- **Do** scope every chapter's colour through `--c` and `--c-text` on the chapter section, so a new chapter needs one line.
- **Do** add new chapters as a `<section class="chapter" id data-title>` before the quiz section; it becomes a spine tab automatically.
- **Do** take quiz answers only from the course answer key, and explanations only from the notes on this page.
- **Do** mark provenance with the `.slide`, `.lec`, `.tip`, `.activity` classes and let the CSS write the label.
- **Do** keep reading text at 17px/1.6 Atkinson Hyperlegible within 68ch.
- **Do** keep slide figures on a white ground in dark mode; they are white source rasters.

### Don't:
- **Don't** put rounded callout boxes, side-stripe borders or shadowed cards in the reading column.
- **Don't** use a chapter's ink in another chapter or add a UI accent outside the four inks.
- **Don't** set ink-coloured text with the flat `--c`; use `--c-text`.
- **Don't** round corners.
- **Don't** add label text such as "Exam tip" into note content; the label is pseudo-content.
