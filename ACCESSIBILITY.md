# Accessibility Conformance Report

**Product:** Supermarket (Friedman Economic Games, Proposal 8), West Texas A&M University, Paul and Virginia Engler College of Business
**Version:** Experiment lab, commit `54d578f` (the published page matched this commit when tested)
**Report date:** 2026-12-20
**Assessment:** The activity meets every WCAG 2.2 and WCAG 2.1 Level A and AA criterion tested except one: **4.1.3 Status Messages (Level AA)**. Two messages that appear while the student types are not announced: "Unapplied edits…" under the settings form (which also pauses a running comparison), and the shopper inspector's range error. The assessment covers the whole page, including every disclosure, a completed comparison, the twelve-seed trials, the shopper inspector, invalid settings and a guided question. It does not cover the course platform or external hosting.

## Methods and limits

- Read the source (`index.html`, `styles.css`, `js/app.js`, `js/view.js`, `js/lab-view.js`, `assets/cob-brand.css`) against the W3C WCAG 2.1 and 2.2 Recommendations. Checked HTML structure, unique IDs, ARIA references, accessible names, roles, states and live regions, scripting a check for duplicate IDs and for `aria-labelledby`, `aria-describedby`, `aria-controls` and `for` references with no target.
- Used the published page in a Chromium-based browser. Reached every state: each scenario preset, Step, Run and Pause, Finish comparison through to drained stores, the twelve-seed trials to completion, every disclosure, the shopper inspector with a valid and an out-of-range ID, an invalid settings submission, typed edits during a finished comparison, and a guided question answered and checked.
- Walked the page with the Tab key from the skip link round to the skip link with every disclosure open, recording each focus stop and its computed outline. Pressed Finish comparison, Run twelve-seed comparison, Apply and restart (with invalid values) and Check answer from the keyboard, and recorded where focus landed and what the status region announced.
- Checked reflow at 320 CSS pixels with every disclosure open after a finished comparison and seed trials, 200% root text size at 1,280 pixels, and the WCAG 1.4.12 text-spacing overrides at 320 pixels, scripting a search for content wider than the viewport and for clipped text.
- Measured contrast with the WCAG relative-luminance formula, from computed colours of every visible text element on the live page (each distinct foreground and background pair) and from the stylesheets for states that appear only after an action (hover, pressed, invalid, disabled).
- No screen reader, speech-input software, forced-colours mode, physical phone or student testing was performed. Axe or a similar automated checker was not run.

## WCAG 2.1 conformance

Related criteria share a row when the evidence applies to all of them. Supports means the assessment found no failure. Not Applicable means the activity has no relevant content or action.

| SC | Criterion | Level | Status | Evidence |
|----|------|-------|--------|-------|
| 1.1.1 | Non-text Content | A | Supports | The seal has alternative text. Each lane-workload chart is an image with a title and a description that gives its scales and points to the workload table and the store cards for the values. Each time-breakdown bar is an image named with its four component values. Workload meters, bar segments and legend swatches are hidden; the same values are written beside them or in the tables. |
| 1.2.1–1.2.5 | Time-based media | A, AA | Not Applicable | No audio or video. |
| 1.3.1–1.3.3 | Structure, sequence and cues | A | Supports | Landmarks, a labelled section navigation, one `h1`, section `h2`s, store and decision `h3`s and lane `h4`s; ordered lists for waiting baskets; description lists for each shopper's ledger; captioned tables with row and column headers; a fieldset with the question as its legend for guided answers. Reading order matches the visual order. Instructions refer to labels and lane numbers, not position or colour alone. |
| 1.3.4 | Orientation | AA | Supports | No orientation lock. |
| 1.3.5 | Input purpose | AA | Not Applicable | No personal information fields. |
| 1.4.1 | Use of Color | A | Supports | Chart lanes differ in dash pattern and are labelled "Lane 1" to "Lane 4" in the legend. Time-breakdown segments alternate solid and striped fills, and the legend names each. The express lane has a dashed border and says "express ≤10". The inspected basket is outlined and bold; the chosen lane is bold and says "· chosen". Pressed scenario buttons have a heavier border and an underline bar as well as a tint, and expose `aria-pressed`. |
| 1.4.2 | Audio Control | A | Not Applicable | No audio. |
| 1.4.3 | Contrast | AA | Supports | Every text pair passes; the lowest enabled pair is 5.33 to 1 (masthead college line). See measured pairs below. |
| 1.4.4 | Resize Text | AA | Supports | At 200% root text size the content wraps, no controls overlap, and nothing outside the scrolling tables overflows. The chart SVG text scales with browser zoom rather than with root text size. |
| 1.4.5 | Images of Text | AA | Supports | Live text throughout, including chart labels. The seal identifies the institution. |
| 1.4.10 | Reflow | AA | Supports | At 320 CSS pixels the page does not scroll horizontally with every disclosure open. The five data tables scroll inside their own keyboard-focusable, labelled regions, which the criterion allows for data tables. The workload charts scale to fit; at 320 pixels their text renders at about 6 pixels, but every value is also in the workload history table and the store cards. |
| 1.4.11 | Non-text Contrast | AA | Supports | Field and button borders 4.54 to 1, invalid-field border 7.33, focus outline 13.02 or more, pressed-button bar 11.72, checkbox and radio fill 14.17, express-lane border 14.17, basket borders 7.00, chart lines 6.26 or more against white, workload meter fills 5.79 or more. The time-breakdown bars' segments contrast with the bar background but not always with each other (travel and wait 1.41 to 1; wait and service 1.34 to 1.91), so their boundaries are hard to see for some low-vision users. They are not needed to read a value: each bar is preceded by its total, segments alternate solid and striped fills, and the "Read all time components" link beside them leads to the table with every component mean. Card borders are decorative. Disabled controls are exempt. |
| 1.4.12 | Text Spacing | AA | Supports | With line height 1.5, paragraph spacing 2 em, letter spacing 0.12 em and word spacing 0.16 em at 320 pixels, nothing was clipped or overflowed. |
| 1.4.13 | Hover or Focus | AA | Supports | No content appears on hover or focus. |
| 2.1.1–2.1.2 | Keyboard and traps | A | Supports | Every control is a native button, link, number field, checkbox, radio or disclosure, reachable with Tab and operable from the keyboard. The table regions take focus so they can be scrolled from the keyboard. Focus moves past the last project link back to the browser and the skip link. No traps. |
| 2.1.4 | Character shortcuts | A | Not Applicable | No single-character shortcuts. |
| 2.2.1 | Timing Adjustable | A | Not Applicable | No time limits. |
| 2.2.2 | Pause, Stop, Hide | A | Supports | Run and Finish comparison update the page only after the student starts them, and the same button then reads Pause. Hiding the page pauses both, and the seed trials have Stop. Reduced-motion preferences also suppress transitions. |
| 2.3.1 | Flashes | A | Supports | No flashing content. |
| 2.4.1–2.4.3 | Bypass, title and focus order | A | Supports | A skip link is the first focusable item and becomes visible on focus; a section navigation follows it, and its links move focus to the target headings (the fourth also opens the seed-trial panel). The page title names the activity. Tab order follows the visual order. Actions that disable the focused control move focus deliberately: Finish comparison moves focus to Pause, then to the run status when the stores drain; Step on the last tick moves to the run status; Run twelve-seed comparison moves to Stop, then to the trial status when all twelve finish; Previous, Next and Follow latest move to the shopper ID field; an invalid Apply focuses the first invalid field. |
| 2.4.4 | Link Purpose | A | Supports | Section links, "Jump to comparison results", "Read all time components" and the project-notes links name their destinations. |
| 2.4.5 | Multiple Ways | AA | Not Applicable | A single page; the section navigation is an extra aid. |
| 2.4.6–2.4.7 | Headings, labels and focus | AA | Supports | Descriptive headings and labels. Every focusable element, including headings and status paragraphs that receive focus from a script, shows a 3-pixel maroon outline. |
| 2.5.1–2.5.2 | Gestures and cancellation | A | Supports | Single-pointer clicks only, activated on release by native controls. |
| 2.5.3 | Label in Name | A | Supports | No control has an `aria-label`; every name is its visible text or label. |
| 2.5.4 | Motion Actuation | A | Not Applicable | No device motion commands. |
| 3.1.1 | Page language | A | Supports | Root language is English. |
| 3.1.2 | Language of parts | AA | Not Applicable | English throughout. |
| 3.2.1–3.2.2 | Focus and input | A | Supports | Focus never changes context. Editing a setting stages it ("Edits are staged. Apply them…") rather than restarting. Only buttons restart the comparison (the scenario presets, the guided questions, Apply and restart, Restart and Restore defaults), and each restart is announced. Typing a shopper ID changes only the cards beside it. |
| 3.2.3–3.2.4 | Consistency | AA | Supports | One page with consistent controls and terms. |
| 3.3.1–3.3.2 | Errors and labels | A | Supports | Every field has a visible label, and the range and express fields are also described by their help text. An invalid Apply marks each field `aria-invalid`, writes its message under it (linked with `aria-describedby`), announces that the settings were not applied, and focuses the first invalid field. An out-of-range shopper ID is marked and described in the same way. |
| 3.3.3 | Error Suggestion | AA | Supports | Messages give the remedy: "Use a value from 0 to 30.", "Enter a finite whole number.", "Choose an admitted shopper from 1 to 101." |
| 3.3.4 | Error Prevention | AA | Not Applicable | No legal, financial or stored-data transactions. Edits are staged until Apply. |
| 4.1.1 | Parsing | A | Supports | No duplicate IDs, including the generated store, decision and table content; every `aria-labelledby`, `aria-describedby`, `aria-controls` and `label for` target exists. Retained for WCAG 2.1 only. |
| 4.1.2 | Name, Role, Value | A | Supports | Native controls throughout. Scenario and guided-question buttons expose `aria-pressed`; the progress bar is labelled and its label states the count; disclosures use `details` and `summary`. |
| 4.1.3 | Status Messages | AA | Does Not Support | One polite, atomic status region announces scenario loads, restarts, Step, Run, Pause, completion, invalid settings and downloads; the seed-trial status and the guided-question feedback are status regions too. **Two messages are not announced:** (1) typing in any setting writes "Unapplied edits. Apply and restart, or Restart to discard these edits." under the form, disables Step, Run and Finish, and pauses a running comparison, but `#draft-status` has no live role and nothing else is announced; (2) typing a shopper ID outside the admitted range writes "Choose an admitted shopper from 1 to N." in `#inspector-error`, which describes the field but is not a live region, so a screen reader is not told while the student types. To reproduce: change the Random seed by one digit and inspect `#draft-status`; nothing reaches `#announcement`. Giving both elements `role="status"` (and writing their text only when it changes, so repeated keystrokes do not repeat the message) would fix it. |

## Additional WCAG 2.2 criteria

| SC | Criterion | Level | Status | Evidence |
|----|------|-------|--------|-------|
| 2.4.11 | Focus Not Obscured | AA | Supports | No sticky headers or overlays. |
| 2.5.7 | Dragging Movements | AA | Not Applicable | No dragging. |
| 2.5.8 | Target Size | AA | Supports | Buttons, fields, summaries, section links, results links and project links are at least 44 CSS pixels tall. The express checkbox and answer radios are 19 pixels inside 44-pixel labels. |
| 3.2.6 | Consistent Help | A | Not Applicable | No repeated help mechanism. |
| 3.3.7 | Redundant Entry | A | Not Applicable | Settings carry over between runs; nothing is asked for again. |
| 3.3.8 | Accessible Authentication | AA | Not Applicable | No authentication. |

## ADA Title II

The U.S. Department of Justice's April 2024 Title II rule adopts WCAG 2.1 Level AA as the technical standard for state and local government web content. This activity meets every criterion of that standard tested except 4.1.3 Status Messages, described above.

## Other observations

These are not failures but were noticed during the audit.

- The scenario-button group `#presets` has an `aria-label` but no role, so browsers ignore the name "Comparison scenarios". `role="group"` would expose it.
- At 320 pixels the lane-workload charts' text is about 6 pixels tall. The history table carries the same values, but students on phones may not realise that without opening it.

## Measured contrast

Ratios use WCAG relative luminance. The minimum is 4.5 to 1 for ordinary text, 3 to 1 for large text and for the non-text indicators at the end of the table.

| Element | Foreground | Background | Ratio | Result |
|---------|-----------|-----------|-------|--------|
| Page text and intro | #2a2a2a | #f7f5f1 | 13.18 | Pass |
| Card, table and chart text | #2a2a2a | #ffffff | 14.35 | Pass |
| Table headers | #2a2a2a | #f7f5f6 | 13.22 | Pass |
| Notice and seed-trial card text | #2a2a2a | #fffaf4 | 13.83 | Pass |
| Scenario description | #2a2a2a | #f5edf0 | 12.48 | Pass |
| Metric labels and values | #2a2a2a | #fcfafb | 13.81 | Pass |
| Title, eyebrows, page | #5c0025 | #f7f5f1 | 13.02 | Pass |
| Eyebrows and summaries, seed-trial card | #5c0025 | #fffaf4 | 13.65 | Pass |
| Links, button text, summaries | #5c0025 | #ffffff | 14.17 | Pass |
| Button text, hover and pressed | #5c0025 | #f1e7eb | 11.72 | Pass |
| Primary button, hero note, policy-change metric | #ffffff | #5c0025 | 14.17 | Pass |
| Hero-note eyebrow | #f2d9e2 | #5c0025 | 10.66 | Pass |
| Policy-change metric note | #f9e9ef | #5c0025 | 12.10 | Pass |
| Help text | #595959 | #ffffff | 7.00 | Pass |
| Help text, seed-trial card | #595959 | #fffaf4 | 6.75 | Pass |
| Metric notes | #595959 | #fcfafb | 6.74 | Pass |
| Error text | #9a3400 | #ffffff | 7.33 | Pass |
| Disabled button text (exempt) | #595959 | #eeeeee | 6.04 | Pass |
| Masthead university | #2a2a2a | #ffffff | 14.35 | Pass |
| Masthead college | #6b6b6b | #ffffff | 5.33 | Pass |
| Field and button borders | #767676 | #ffffff | 4.54 | Pass |
| Invalid-field border | #9a3400 | #ffffff | 7.33 | Pass |
| Focus outline (lowest background) | #5c0025 | #f7f5f1 | 13.02 | Pass |
| Pressed-button bar | #5c0025 | #f1e7eb | 11.72 | Pass |
| Express-lane border and inspected-basket outline | #5c0025 | #ffffff | 14.17 | Pass |
| Basket borders | #595959 | #ffffff | 7.00 | Pass |
| Chart lane 1 | #5c0025 | #ffffff | 14.17 | Pass |
| Chart lane 2 | #1a5a9e | #ffffff | 7.00 | Pass |
| Chart lane 3 | #1d6b35 | #ffffff | 6.55 | Pass |
| Chart lane 4 | #9a4a00 | #ffffff | 6.26 | Pass |
| Chart gridlines | #767676 | #ffffff | 4.54 | Pass |
| Workload meter, baseline | #5c0025 | #eee8eb | 11.73 | Pass |
| Workload meter, experiment | #1a5a9e | #eee8eb | 5.79 | Pass |
| Time bar border | #8b7f84 | #ffffff | 3.84 | Pass |
| Time bar, search segment against bar | #5c0025 | #ece8e5 | 11.64 | Pass |
| Time bar, wait segment against bar | #b26528 | #ece8e5 | 3.60 | Pass |
| Time bar, travel against wait (not required; values in the linked table) | #436480 / #7196b5 | #b26528 | 1.41–1.42 | Below 3 |
| Time bar, wait against service (not required; values in the linked table) | #b26528 | #365443 / #769582 | 1.34–1.91 | Below 3 |
| Card borders (decorative) | #ae9ca4 | #ffffff | 2.60 | Not required |
