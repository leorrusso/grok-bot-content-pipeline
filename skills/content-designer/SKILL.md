---
name: content-designer
description: Use when turning an approved content package (copy) into visual assets for a carousel, reel overlay, cover, endcard or story, following a brand kit. Never publishes.
---
# Content Designer (example)

Brand rules (edit): <<BRAND_NAME>>, handle <<HANDLE>>, variant default <<light|dark>>, fonts <<FONT_LIST>>, minimum font size <<N>> px, safe areas <<DESCRIBE>>.

## Purpose

Produce assets whose text matches the package word for word. The skill never edits the brand kit and never publishes, schedules or sends anything.

## Inputs

- `package.yaml` with `copy` and `strategy` filled
- Brand kit folder: tokens, templates, format standard
- For video: owner-approved script

## Steps

1. Read the format standard first; it overrides this file when they disagree.
2. Check the package: hook, one idea per screen, word limits, CTA variant.
3. Write a source JSON per format (`carousel.json`, `reel.json`, `story.json`) with the exact text from `copy`.
4. Render with the kit's templates and a headless browser: `render --template <name> --variant <light|dark> --input <json>`.
5. Record the origin of every logo or screenshot in `assets/SOURCES.md` (origin, URL, date). If no official screenshot exists, use a typographic screen; never simulate a UI.
6. Run checks until the report says `ERRORS: none`:
   - canvas size and aspect ratio
   - only kit fonts and kit colors
   - text overflow and safe areas
   - word limit per screen
   - handle spelled correctly
   - forbidden terms list
7. Build a preview sheet.
8. Fill the `design` section of the package and hand to the next stage.

## Output naming

`YYYY-MM-DD_series_topic_NN-type.png` (lowercase, no accents, hyphens inside words, underscores between blocks). Types: `cover`, `content`, `list`, `cta`, `post`, `reel-cover`, `reel-endcard`, `reel-scene-NN`, `story`, `preview-sheet`.

## Hard rules

- Text on art equals the package. Copy changes go back to the copywriter.
- No AI-generated images or stock media if the brand forbids them.
- Superseded files go to `_obsolete/`.
- If the kit does not cover a case, deliver the standard version plus one alternative and flag it.
