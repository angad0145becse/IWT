# Lab 20 Journal: Debugging and Validating the College Portal

When I first opened `initial-drafts/lab-20-draft.html` in Chrome and ran it through DevTools and the W3C validator, several layout and markup faults showed up immediately. The page looked misaligned on smaller screens, internal links did nothing, and heading formatting spilled straight into paragraph copy.

## Walkthrough of Issues Found and Fixed

1. **Missing HTML5 Document Setup:** The draft started with a bare `<html>` tag and omitted the doctype, `lang` attribute, character encoding, and viewport tag. In `lab-20.html`, I added `<!DOCTYPE html>`, set `<html lang="en">`, and included `<meta charset="UTF-8">` with `<meta name="viewport" content="width=device-width, initial-scale=1.0">` so browsers render in standards mode across screens.
2. **Broken CSS Rules and Rigid Floats:** Inspecting the Styles pane on `initial-drafts/lab-20-draft.html` flagged a struck-through `background-colr: #f5f7fa` typo on `body` and a missing semicolon after `padding: 1.5rem` on `header`. Worse, `body` was pinned to `width: 960px` and `.card` used `width: 520px; float: left;`, which broke wrapping and forced horizontal scrolling. In `lab-20.html`, I fixed the property spelling to `background-color`, restored the semicolon, added `* { box-sizing: border-box; }`, converted `header` to a wrapping Flexbox bar, and placed `.card` blocks inside a fluid `<main>` with `max-width: 900px`.
3. **Broken Navigation Links:** Clicking "Admissions" did nothing because the link pointed to `#admisssions` (with three s's) instead of `#admissions`, while "Departments" pointed to a non-existent `departments_old.html`. I updated `<nav aria-label="Primary Navigation">` in `lab-20.html` so every link targets a real section ID (`#admissions`, `#departments`, `#official-link`), and added `rel="noopener noreferrer"` on the external `chitkara.edu.in` `.btn-link` button.
4. **Unclosed Tags and Non-Semantic Wrapper:** In the `#admissions` card, both `<h2>` and `<p>` were left unclosed, causing bold heading styles to bleed down the block. I closed every tag properly, replaced the generic `<div>` wrapper around the cards with `<main>`, and added a `<footer>` at the bottom.

After these edits, re-running DevTools and validating `lab-20.html` showed zero CSS warnings, working in-page navigation, and clean wrapping down to mobile widths.
