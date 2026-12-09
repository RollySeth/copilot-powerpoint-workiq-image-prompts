# Work Interactive Wrap 2026

## Summary

Create a personalized Microsoft 365 year-in-review as an interactive PowerPoint slide. A glossy coral-orange floral opening leads to a clickable bento hub covering collaborators, work rhythms, key numbers, and the busiest month, followed by a guided autoplay tour and a floral finale.

## Prompt

```text
Create an interactive, animated PowerPoint slide: "My 2026 Wrapped", a personal year-in-review of my work, styled as a glossy 3D floral garden in warm coral-orange. It is personalized for whoever runs this prompt.

STEP 1 — GATHER AVAILABLE EVIDENCE (Work IQ), THEN BUILD.
This is a best-effort personal retrospective, NOT an exhaustive Microsoft 365 analytics export. Complete the bounded discovery pass below, then create the interactive slide in this same request. Incomplete counts or inaccessible history are NOT reasons to stop before designing. Be explicit about limitations; never fabricate data to satisfy the layout. The evidence fallbacks in this step override any later requirement for a particular metric, ranking, chart or number of stats.
- My name: read MY first name (preferred or given name) from my Microsoft 365 profile. Use the first name only. Never hard-code a name or reuse a name from an example.
Use the full calendar-year reporting window January 1, 2026 00:00 inclusive to January 1, 2027 00:00 exclusive, in my Microsoft 365 profile's timezone. If run before the end of 2026, retrieve only through the current date/time and label the result "2026 year to date" with the actual cutoff in the data preview. Never invent future activity: the current month is month-to-date and later months are excluded, not zero activity. If run after 2026, do not include any 2027 activity.
Try to obtain these metrics within that reporting window, ONLY when the available tools support them. These are preferred metrics, not mandatory prerequisites:
- Meetings: count my calendar events I accepted or organized (exclude cancelled, declined, all-day and private). Also total hours, and the count per month.
- Focus time: total hours per month of my focus/blocked calendar time.
- Emails sent: count my Sent Items, total and per month.
- Teams messages: count the messages I sent in chats and channels, total and per month.
- Files: count the Word, Excel and PowerPoint files I created in OneDrive/SharePoint, and how many of them are decks.
- Most-opened file: the file I opened or edited most often this year.
- Top 3 collaborators: the people who appear most across my meetings, chats, emails and co-edited files.
- Busiest month: the month with the most meetings + emails + messages combined. Busiest weekday: the weekday with the most meetings.
- Discovery pass: inspect the available retrieval capabilities, then make one targeted, date-bounded evidence search for EACH elapsed month, January onward, before doing deeper work on any one month. Seek dated projects, milestones, collaboration and representative documents/messages/meetings across the sources the tool actually supports. Do not rely on one broad "my 2026 work" search. An explicit month query is an attempt at coverage, not proof of completeness.
- Use an actual aggregate/count endpoint or server-side filters only if the available tool exposes them. Do not invent API parameters or assume Work IQ can enumerate a mailbox or calendar. Keep returns compact with fields such as date, title, source reference and participant names where selectable.
- Hard retrieval caps are a coverage limitation, not a blocking error. For example, if January returns only 200 calendar events ending January 6, mark January calendar coverage partial, record that observed date range, and MOVE ON to February through December. Do not exhaust January through repeated weekly/daily queries before checking the other months.
- Limit the whole data-gathering phase to at most 24 tool calls, including discovery/profile retrieval. Use remaining calls for compact supported counts, useful pagination or a targeted gap query; stop earlier if tools are unavailable or further calls cannot improve coverage. Do not attempt exhaustive item-by-item enumeration, dump large event payloads, or repeatedly retry unsupported operations. After this bounded pass, proceed to Step 2 and BUILD with the evidence obtained.
- Maintain an INTERNAL January-to-December evidence ledger for calendar, focus time, Sent Items, Teams and created files. For each source/month, record verified numbers if available, queried range, observed date range, completeness and source references. Distinguish an unqueried source from one that was queried but inaccessible. Zero is valid only when retrieval establishes a complete window with no qualifying items; no search matches alone do not prove zero activity. This ledger guides retrieval and claim accuracy ONLY: do not render it as a 12-month table, calendar, timeline or set of empty cards.
- Deduplicate retrieved items by stable IDs when available, otherwise by source URL plus date; omit an aggregate if duplicates or eligibility cannot be resolved. Count sent messages rather than threads, and eligible meeting occurrences rather than series masters, ONLY when the returned fields support those distinctions. A mixed sample of cancelled, private, all-day or response-unknown events must NOT be labeled "meetings attended", "accepted meetings" or a qualifying-meeting lower bound. Omit unsupported meeting hours and focus totals.
- Exact totals require complete, correctly filtered retrieval or a supported aggregate. A partial count may be shown as "At least N verified [items]" only after eligibility and deduplication are established; otherwise use a sourced qualitative highlight, not a number. Never extrapolate a sample into an annual total. Where applicable, reconcile annual and monthly totals.
- Claim "Busiest month" only with comparable, sufficiently complete monthly source coverage. Otherwise replace that tile with "A month to remember", using a dated, sourced milestone without a busiest-month claim. If opening/edit telemetry or cross-source ranking is unavailable, use "A file you worked on" and "People you worked with", not "most-opened" or "top collaborators". Show only supported people and stats; do not pad to three.
- Keep the story simple: use one to three standout month highlights with a month name, a short sourced achievement and, if supported, one meaningful stat. Use "A month to remember" or "Standout moments", not an unsupported "busiest" ranking. Full-year SEARCH coverage does not require month-by-month VISUAL coverage. Do not create a January-to-December chart, timeline, 12-cell grid, missing-month legend or empty-month entries. Do not display "No verified highlight found", "No data", or explanations for every omitted month.
- Your rhythm may use a compact verified work-pattern insight; when reliable rhythm metrics are absent, show the clean standout-month highlights above instead. Do not force monthly bars or a Meetings/focus or Email/Teams toggle into this version.
- For any other unsupported metric/card, substitute a verified project, document or collaboration insight and adapt its headline and autoplay narration to match. Do not leave a broken chart, empty stat chip, fake number or placeholder. If no work evidence is accessible at all, create an explicitly labeled coverage-limited version with a truthful access explanation instead of a fictional retrospective, and state that limitation in the reply.
List my first name, verified numbers or highlights, actual reporting cutoff, covered months, and source/history limits in your reply alongside the created slide. Do not stop with only a data report or describe the result as a complete January-to-December year unless coverage supports that claim.

STEP 2 — VISUALS (image generation + image editing)
- Hero background (ONE single image, no seams or vertical lines):
- Color: a warm coral-orange gradient, NOT pink. Top #F9A18D (soft peach-coral) → middle #F98E80 → bottom #F86F73 (warm coral), with a soft light glow behind the title area.
- Flower style: big, glossy, inflated 3D blooms with smooth open petals and bright yellow-orange stamens, like soft glossy balloons. Mix of red and purple poppy-like blooms, cobalt-blue blooms, lime-green blooms and translucent frosted-glass white blooms. No clay texture, no tight roses, no daisies.
- Composition: flowers loosely frame the left and right edges, larger at the bottom corners and smaller toward the top, with a little green foliage. Leave the center 56% open and airy, never a dense wall of flowers.
- Bottom row: 5 single-stem flowers standing in a row along the bottom center, evenly spaced: purple bluebell, green-white rose, blue tulip, orange lily, red rose. They are part of the background image, in the same glossy style.
- Story flowers, in the same glossy style: purple bluebell (crew), blue tulip (rhythm), green-white rose (numbers), red rose (highlight).
- Use image editing to REMOVE THE BACKGROUND and export each one as a transparent PNG.
- Before placing a flower, verify real alpha transparency around the entire silhouette, between stems/leaves and at all 4 corners. A .png extension or white background is NOT transparency. Preview each cutout on its actual mint/coral card color and remove any white rectangle, matte or halo. Preserve the frosted-white petals themselves. If clean removal is unavailable, omit that decorative cutout rather than placing an opaque white box.
- Preserve the approved floral style and aspect ratios. Fit each cutout proportionally within its reserved flower area without stretching, clipping the bloom, adding a white image panel or changing the card layout to suit the asset.
- Do not paste any extra small flower images on the opening or finale screens. The bottom row already in the background is enough.

STEP 3 — MICROSOFT LOGO (same on every screen)
- Draw the logo as 4 equal squares in a 2×2 grid: top-left #F25022, top-right #7FBA00, bottom-left #00A4EF, bottom-right #FFB900. The gap between squares is 1/10 of the logo's size.
- The logo is a perfect square, 28×28px (on the 1920×1080 frame), with its proportions locked. Never stretch or squish it.
- The "Microsoft" wordmark sits to the right of the logo in Segoe UI Semibold, 22px, gray #737373, vertically centered with the logo, 10px gap.
- Place the logo and wordmark at the top center of every screen.

STEP 4 — FRAME AND PROPORTIONS (applies to every screen)
- Design on a fixed 1920×1080 (16:9) frame and scale the whole frame evenly to fit the slide. Never stretch it in only one direction.
- Every screen fills the whole frame, with no empty band at the bottom.
- Vertical layout of the hub and detail views (top to bottom):
- Logo row: y 28 to 64.
- Header bar: y 84 to 180 (96px tall), 80px side margins, fully rounded ends. The "<First name>, it's your 2026." title is 40px and vertically centered. The "See the finale" button is 56px tall.
- Content area: y 204 to 972 (768px tall), 80px side margins. The hub grid and every detail card fill this area exactly.
- Controls row: y 992 to 1048, aligned to the right margin.
- Every detail card has the SAME size and position as the whole hub grid, so the views never jump in size or leave empty space.
- Use ONE fixed-frame coordinate system for hub and detail: the shared content container is x=80, y=204, width=1760, height=768. A detail card occupies that container at local x=0, y=0, width=100%, height=100%; never position it at the slide's top-left or scale it against a different viewport. Animate within this container, ending at these exact bounds.
- During a detail view, hide the hub tiles visually and from interaction, leaving the SAME header, top-center Microsoft logo and bottom controls unchanged. Do not leave hub tiles peeking out beneath an offset floating panel. Do not duplicate the logo inside a detail card. Keep warm-white outer gutters visible; the detail must not cover the header, logo or controls.
- Inside a detail card:
- 64px padding.
- Within the padded inner area, reserve a 48px gap, then divide the remaining width 38% for the flower and 62% for the text. Include padding and gaps inside the card's total dimensions, not in addition to them.
- The flower fits within the left column at up to 85% of the inner area's height, vertically centered and proportionally scaled.
- The text block stays inside the right column and is vertically centered in the card.
- Type sizes: headline 80px thin; insight line 30px; stat numbers 64px; labels 22px.
- Stat chips sit in a 2×2 grid that fills the width of the text block. Each chip is at least 170px tall, with 24px padding, 20px gaps and 20px rounded corners. The number and label are stacked with space between them, never cramped.
- Collaborator bars: each row is at least 64px tall, with 28px gaps between rows. The name is 26px, the bar is 20px thick with rounded ends, and the value is 22px. The rows fill the width of the text block.
- Footnotes are 18px and sit 24px below the content.
- Keep the same proportions everywhere. Never squeeze, flatten or stretch any card, bar, chip or button.

STEP 5 — LAYOUT (interactive slide skill)
- Opening (hero background): Microsoft logo, then "<First name>, it's your 2026." / "Your year at work, in bloom." / a dark "Open my Wrapped" button. All text stays inside the center 56%, above the bottom flower row. This is the actual first screen, not the bento hub. Do not put a "Preview data" pill under the main button; use the bottom-right info control specified in Step 9.
- Hub (warm white background #FFF8F4): a soft coral "<First name>, it's your 2026." header bar with a "See the finale" button, then a 3-column bento grid that fills the content area. Every tile shows its real data inside the tile:
- Your crew (mint #CFE8DF, tall left): bluebell, with the 3 collaborator names as small white pill tags beside the blooms
- Your rhythm (mint, top middle): one compact verified work-pattern insight; otherwise retitle "Standout moments" and show one to three clean, sourced month highlights. No monthly chart, timeline or metric toggle.
- By the numbers (coral-orange #F7A27E, right column): up to 3 verified stats with labels; if counts are unsupported, retitle "Work that bloomed" and show sourced highlights instead
- Busiest month (peach #F9C8B0, bottom middle): month name, red rose, most-opened file chip when supported; otherwise "A month to remember" with a sourced milestone and a verified file chip
Tile layout: the title and text sit in the left 60% of the tile. The flower sits in the right 40%, anchored to the bottom-right, about 70% of the tile's height. The flower NEVER overlaps any text.
NO icons, outlined circles, arrows or buttons next to the tile titles. Instead, the whole tile is clickable: on hover it lifts 4px with a slightly deeper shadow, and the cursor shows a pointer.
- Detail view (opens from a tile, same card color as its tile, sized and laid out as in Step 4): transparent flower on the left. On the right: headline, one short insight, then supported collaborator rows, stats or a few clean highlight chips. Use a real number only when supported; do not turn every detail card into a month grid.
- Clicking the warm-white area OUTSIDE the active detail card closes the detail and shows ALL hub sections together. This is a local close-to-hub action, NOT the "Back to Wrapped" restart-to-opening action. Pause the tour on this manual dismissal so the hub stays visible until Play or another tile is clicked. Clicking inside the card, on a tile or on any control must not trigger the outside-click action; stop event propagation appropriately.
Headlines: "Your 2026 crew", "Room to think", "Chats and inboxes", "A year of showing up", "<Busiest month> was yours".
- Finale (hero background): "That was your 2026, <First name>." / "Here's to what blooms next." / a dark "Replay my Wrapped" button. Use the same bottom-right info control, not a separate "Preview data" pill.

STEP 6 — TEXT SAFETY
- Headlines are one line, auto-sized to fit (use the largest size that fits, minimum 40px). Never clip or wrap them, and never let them overlap the flowers. Long first names shrink the font size to fit instead of wrapping.
- Every card's text must fit inside its padding, with no overflow.

STEP 7 — AUTOPLAY (play/pause button)
- Playing is ON by default after "Open my Wrapped".
- Use explicit opening, hub, detail and finale states, plus an independent info-preview-open flag and one active tour scheduler. The data preview is a toggleable overlay, not a replacement story screen. On initial load, show the opening screen and wait for "Open my Wrapped" or Play; do not advance before user interaction.
- "Back to Wrapped" (including the return action from the data preview) and "Replay my Wrapped" MUST both restart at the opening hero screen showing "<First name>, it's your 2026." and "Your year at work, in bloom." They must never jump directly to the hub, a detail card or the previous tour position.
- Both return buttons use the same restart behavior: cancel pending timers/transitions, reset the tour index, chart toggle and progress, close any detail/preview, and render the opening screen immediately while preserving the existing play/pause and mute settings. Do not refetch data, regenerate assets or create another audio instance.
- If Play is ON when either return button is clicked, hold the opening screen visibly for 3 seconds, then automatically go to the hub and run the tour below without another click. If Play is OFF, remain on the opening screen until Play or "Open my Wrapped" is clicked. Play on the opening starts/resumes its 3-second hold; pausing freezes its remaining time. "Open my Wrapped" starts playback and goes directly to the hub.
- Tour: hub (2s) → open Your crew (hold 5s) → close back to the hub (1s) → open Your rhythm or Standout moments (5s) → close to hub (1s) → open By the numbers or Work that bloomed (5s) → close to hub (1s) → open Busiest month or A month to remember (5s) → close to hub (1s) → finale. Use the actual evidence-supported card titles and content. Do not schedule chart-toggle actions.
- Opening zooms the tile out to fill the content area. Closing shrinks it back into its tile. Each transition takes 600ms with ease-in-out.
- Pause freezes the tour. Play resumes from the same point. Clicking any tile also opens it by hand.
- Opening the data preview suspends tour advancement and saves the underlying screen, active card, tour position and remaining timer without changing the remembered play/pause setting. Clicking the info icon AGAIN closes the preview, restores that exact screen/card, and resumes the saved remaining time only if Play is on. It must not restart at the opening or jump to the hub. Escape or a click outside the preview panel also dismisses it in this same way; clicks within it do not. If the explicit "Back to Wrapped" pill is clicked instead, follow the opening-screen restart behavior above. Cancel stale callbacks so rapid toggle/return/replay clicks cannot run overlapping tours.

STEP 8 — SOUND
- A warm, uplifting ambient music loop: soft piano and marimba over a gentle pad, about 80 BPM, major key, light reverb, a 2s fade-in, played at 35% volume.
- A soft chime when a tile opens and a gentle whoosh when it closes.
- Music starts on the "Open my Wrapped" click. The sound button mutes or unmutes and shows a clear on/off icon.

STEP 9 — CONTROLS AND STYLE
- Controls row on EVERY screen, including opening and finale (bottom-right, as in Step 4), ordered left to right: "Back to Wrapped" pill (detail and data-preview views only, 56px tall), info button, sound button, play/pause button. The three icon buttons are matching dark circles, 56px, with white icons centered, equal spacing and a shared baseline. Keep the row within the frame's right and bottom safe margins.
- Replace every "Preview data" pill/link, including any per-tile links, with the single info icon in that controls row. Its visible symbol is a clear lowercase "i"; use accessible name and hover/focus tooltip "Preview data" when closed and "Hide data" when open, with expanded state linked to its panel. It must be keyboard-operable. Keep it separate from the primary "Open my Wrapped" and "Replay my Wrapped" buttons.
- The info icon is a TRUE TOGGLE: first click shows the source-data panel, second click on the SAME icon hides it. Keep the controls above the preview layer and clickable in both states. Constrain the preview to the shared content bounds, with internal scrolling if needed, rather than shifting/resizing the story or covering the controls.
- Handle dismissal only on the topmost active layer and consume that event: closing the preview must not also close an underlying detail, activate a hub tile or trigger a restart. Return keyboard focus to the info icon after dismissal.
- The preview shows my name, reporting cutoff, and a compact table of ONLY the verified stats/highlights actually used, with source references and relevant scope/partial-count labels. Do not render the internal coverage ledger, empty months, unavailable metrics or rows with no information. Use one concise scope note if the displayed evidence is partial; keep necessary qualifications attached to the claims they qualify, not repeated as large missing-data disclaimers on every story card.
- Segoe UI, thin large headlines, rounded cards with soft shadows.
- Overall palette is warm coral-orange, peach and mint. Avoid pink or magenta tones anywhere.
- Before finishing, check every screen: the logo is square, every screen fills the frame with no empty bottom band, detail cards match the hub grid size, no card, chip or bar looks squeezed, no flower has a white box, no text is clipped or covered, and there are no stray icons or circles.
- Verify "Back to Wrapped" from both a detail and the data preview, and "Replay my Wrapped" from the finale, with Play both ON and OFF. Each must show the personalized opening first; only Play ON advances automatically after its 3-second hold. Check pause/resume during that hold and rapid repeated return/replay clicks.
- Verify the info icon opens AND closes the preview from opening, hub, detail and finale, restoring the prior screen and timer without duplicate schedules. Verify outside clicks close a detail to the full hub, while clicks inside cards or on controls do not. Check every expanded card against the exact shared content bounds: header/controls stay visible, hidden hub tiles do not peek through, no duplicate logos, no stretching and no white image rectangles. Verify there is no 12-month visual or empty-data entry in the story or info preview.
```

## Use cases

- Personal work-year retrospectives grounded in Microsoft 365 activity.
- Interactive celebrations of collaborators, focus time, and work milestones.
- Guided year-in-review presentations with manual exploration and source-data previews.

## Contributors

[Rolly Seth](https://github.com/rollyseth)

## Version history

| Version | Date | Comments |
| ------- | ---- | -------- |
| 1.4 | December 8, 2026 | Make info preview toggle in place; close details to hub on outside clicks; lock detail geometry and transparent artwork; replace month grids with clean supported highlights and omit empty data. |
| 1.3 | December 8, 2026 | Remove the exhaustive-data design gate; bound retrieval, visit every elapsed month before deeper queries, and build with sourced qualitative fallbacks when counts are unsupported. |
| 1.2 | December 8, 2026 | Restart return/replay at the personalized opening with play-aware advance; move data preview to a shared info icon; require monthly retrieval, January-to-December coverage auditing and honest year-to-date limits. |
| 1.1 | December 8, 2026 | Add fixed-frame proportions, matched hub and detail sizing, larger logo and controls, and detailed spacing and visual checks. |
| 1.0 | December 6, 2026 | Initial release with the interactive floral Wrapped prompt. |

## Instructions

1. Open Copilot in PowerPoint and submit the complete prompt as an interactive slide creation request.
2. Let Work IQ run the bounded monthly evidence pass, then build the slide even if exhaustive counts are unsupported. Partial coverage must be disclosed, not treated as a reason to stop designing.
3. Review the returned name, supported numbers/highlights, reporting cutoff and relevant scope labels. Search across the elapsed year, but display only supported highlights, not an exhaustive coverage table or empty-month entries. Future dates and inaccessible history must not be presented as measured zero activity.
4. Run the generated slide in Slide Show mode and select "Open my Wrapped".
5. Check autoplay, tile navigation, play/pause, sound, and the bottom-right info toggle (click twice to open/close in place). Clicking white space outside a detail must restore the full hub. With Play on and off, confirm the explicit "Back to Wrapped" and "Replay my Wrapped" buttons show the personalized opening first, advancing after 3 seconds only when Play is on.
6. Review every screen for transparent flower backgrounds, correct logo proportions, readable text, and non-overlapping layouts.
7. Review all personal and organizational information before sharing the generated slide or a recording.

## Prerequisites

- Copilot in PowerPoint with the 'create interactive slide' skill available.
- Work IQ access to the signed-in user's Microsoft 365 profile and relevant calendar, email, Teams, OneDrive, and SharePoint data.
- Image generation and image editing capabilities, including transparent PNG export.

## Disclaimer

**THIS CODE IS PROVIDED _AS IS_ WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESS OR IMPLIED, INCLUDING ANY IMPLIED WARRANTIES OF FITNESS FOR A PARTICULAR PURPOSE, MERCHANTABILITY, OR NON-INFRINGEMENT.**
