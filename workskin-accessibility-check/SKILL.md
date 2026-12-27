---
name: workskin-accessibility-check
version: 1.0.0
author: your-github-handle
category: publishing
subcategory: html-and-accessibility
description: Review Archive of Our Own chapter HTML and Work Skin CSS for readable contrast, semantic structure, and mobile usability in Ensemble.
tags: [workskin, accessibility, ao3-html]
fandom: Original Fiction
---

# Workskin Accessibility Check

Read `ensemble://project/summary`, the current chapter HTML via `get_chapter`, and active Work Skin CSS before auditing styling or layout choices. Check how prose reads both with the Work Skin enabled and with Creator's Style hidden.

## 1. Styling Scope & Fallbacks

- Keep all visual styling inside the Work Skin stylesheet via `set_workskin_css` scoped under `#workskin`.
- Never place inline `style` or `dir` attributes inside chapter HTML, since AO3 strips unsafe markup and inline overrides break reader skins.
- Confirm that text remains readable and logically ordered when a reader turns off custom styles or uses screen-reader navigation.

## 2. Readability & Contrast

- Check foreground-to-background contrast for headings, callout boxes, chat transcripts, letters, and footnotes in both light and dark reader themes.
- Keep body text at a comfortable size with generous line height, avoiding walls of small uppercase or tightly tracked text.
- Avoid conveying meaning solely through color (such as speaker identity in a text exchange); pair color cues with names, timestamps, or labels.

## 3. Semantic HTML & Screen Readers

- Reserve headings for document structure rather than visual sizing, and avoid empty paragraphs used solely as spacing gaps.
- Encourage clear descriptive text for image descriptions and scene-break labels instead of decorative symbol strings that read poorly aloud.
- Flag fixed pixel widths or horizontal layouts that may overflow on narrow mobile screens.

## 4. Boundaries & Workspace Hygiene

- Propose CSS or markup adjustments clearly before applying changes, and respect `Ask before write` or `Read-only` denials without retrying.
- Keep edits minimal so the author's intended aesthetic stays intact while improving readability for every reader.
