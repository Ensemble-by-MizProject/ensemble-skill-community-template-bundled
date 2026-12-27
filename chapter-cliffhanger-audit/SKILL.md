---
name: chapter-cliffhanger-audit
version: 1.0.0
author: your-github-handle
category: craft
subcategory: pacing-and-structure
description: Evaluate chapter endings for momentum, emotional resonance, and earned hooks without relying on artificial fake-outs.
tags: [pacing, endings, revision]
fandom: Original Fiction
---

# Chapter Cliffhanger Audit

Query `ensemble://project/summary`, the target chapter via `get_chapter`, and the opening of the next chapter (if drafted) before evaluating an ending. Judge each closing beat by how cleanly it pulls readers forward into the story already in progress.

## 1. Ending Function Check

- Classify the current ending: plot revelation, emotional turn, unresolved question, quiet landing, or direct danger hook.
- Verify that the closing image or line changes what the reader expects from the next chapter.
- Note whether the chapter stops at its sharpest moment or lingers past the turn with redundant recap.

## 2. Earned Hooks vs. Fake-Outs

- Flag abrupt cutaways that withhold information purely for shock when the viewpoint character already knows the answer.
- Confirm that stakes introduced in the closing paragraph were seeded earlier in the chapter or previous chapters.
- If the draft is a slow or reflective chapter, validate whether a resonant quiet closing serves the arc better than a forced cliffhanger.

## 3. Chapter-to-Chapter Transition

- Check that the first paragraph of the following chapter acknowledges the emotional momentum or unanswered question left by the ending.
- Suggest up to three distinct closing cuts (tighter trim, sharper last line, or alternate scene-break placement) without rewriting the author's voice.

## 4. Boundaries & Workspace Hygiene

- Record agreed ending notes in planning files via `write_agentic_file` only when requested, and stop if `Ask before write` or `Read-only` mode blocks the action.
- Leave chapter HTML free of inline `style` or `dir` attributes; keep visual scene-break formatting scoped inside `#workskin` via `set_workskin_css`.
- Tailor suggestions to the author's genre, tone, and chapter cadence rather than forcing high-drama hooks on every ending.
