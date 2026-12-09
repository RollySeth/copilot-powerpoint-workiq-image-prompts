# Work Interactive Wrap 2026

## Summary

Create a personalized Microsoft 365 year-in-review as an interactive PowerPoint slide. A glossy coral-orange floral opening leads to a clickable bento hub covering collaborators, work rhythms, key numbers, and the busiest month, followed by a guided autoplay tour and a floral finale.

## Prompt

```text
Create an interactive, animated PowerPoint slide: "My 2026 Wrapped", a personal year-in-review of my work, styled as a glossy 3D floral garden in warm coral-orange. It is personalized for whoever runs this prompt.

STEP 1 — GET THE DATA FIRST (Work IQ). Do not design until this is done.
- My name: read MY first name (preferred or given name) from my Microsoft 365 profile. Use the first name only. Never hard-code a name or reuse a name from an example.
Use the full calendar-year reporting window January 1, 2026 00:00 inclusive to January 1, 2027 00:00 exclusive, in my Microsoft 365 profile's timezone. If run before the end of 2026, retrieve only through the current date/time and label the result "2026 year to date" with the actual cutoff. Never invent future activity: the current month is month-to-date and later months are "Not yet elapsed" in the data preview, not zero activity. If run after 2026, do not include any 2027 activity.
Count real items from my Microsoft 365 within that reporting window:
- Meetings: count my calendar events I accepted or organized (exclude cancelled, declined, all-day and private). Also total hours, and the count per month.
- Focus time: total hours per month of my focus/blocked calendar time.
- Emails sent: count my Sent Items, total and per month.
- Teams messages: count the messages I sent in chats and channels, total and per month.
- Files: count the Word, Excel and PowerPoint files I created in OneDrive/SharePoint, and how many of them are decks.
- Most-opened file: the file I opened or edited most often this year.
- Top 3 collaborators: the people who appear most across my meetings, chats, emails and co-edited files.
- Busiest month: the month with the most meetings + emails + messages combined. Busiest weekday: the weekday with the most meetings.
- Retrieve each elapsed month separately with explicit start-inclusive/end-exclusive date bounds; do not rely on one broad "my 2026 work" search or a recent/relevance-ranked summary. For each countable source, follow every continuation/page available. If a month is truncated, split it into smaller date windows where supported and deduplicate by stable source item IDs. Count sent messages, not search snippets or entire conversation threads; count recurring meeting occurrences, not only the series master.
- Before designing, build a January-to-December coverage table for calendar, focus time, Sent Items, Teams and created files. Record each source/month's count or hours, queried range, coverage status (complete, partial, unavailable, month-to-date or not yet elapsed), and source references. Zero is valid only when retrieval establishes a complete window with no qualifying items. No search matches alone do not prove zero activity.
- Retry missing elapsed months with targeted monthly queries and any available source-specific retrieval. If Work IQ only exposes a limited search sample, does not support exhaustive enumeration, or history/permissions/retention prevent access, explicitly mark that source/month partial or unavailable. Never claim exhaustive annual counts from sampled search results or imply that more prompting can bypass access limits.
- Reconcile aggregate totals with the deduplicated monthly totals. Rank the busiest month only when the compared months have comparable source coverage; otherwise say "Busiest observed month" and disclose the covered months. Do not rank unknown months as zero. Label most-opened file and collaborator rankings as observed/partial when activity telemetry or source coverage is incomplete.
- The rhythm chart must retain all 12 month positions, January through December, with two distinct series and a legend for each toggle. Use actual monthly values only; visually distinguish unavailable/partial and future months from measured zero, and explain them in the data preview. Do not silently drop months or repeat a few months' data to fill the chart.
If a count is partial (for example, limited history), use what you found and label it honestly ("312+ files").
If a stat truly can't be counted, DROP it and swap in another stat that has real data. Never show "Not available", "Soon", "Pending", "[Month]" or any placeholder in the story cards. Honest coverage statuses and missing-data explanations are required in the data preview; never replace unknown data with fabricated values.
List my first name, final numbers, actual reporting cutoff, covered months, and any source/history limits in your reply so I can check them. Do not describe the result as a complete January-to-December year unless coverage supports that claim.

STEP 2 — VISUALS (image generation + image editing)
- Hero background (ONE single image, no seams or vertical lines):
- Color: a warm coral-orange gradient, NOT pink. Top #F9A18D (soft peach-coral) → middle #F98E80 → bottom #F86F73 (warm coral), with a soft light glow behind the title area.
- Flower style: big, glossy, inflated 3D blooms with smooth open petals and bright yellow-orange stamens, like soft glossy balloons. Mix of red and purple poppy-like blooms, cobalt-blue blooms, lime-green blooms and translucent frosted-glass white blooms. No clay texture, no tight roses, no daisies.
- Composition: flowers loosely frame the left and right edges, larger at the bottom corners and smaller toward the top, with a little green foliage. Leave the center 56% open and airy, never a dense wall of flowers.
- Bottom row: 5 single-stem flowers standing in a row along the bottom center, evenly spaced: purple bluebell, green-white rose, blue tulip, orange lily, red rose. They are part of the background image, in the same glossy style.
- Story flowers, in the same glossy style: purple bluebell (crew), blue tulip (rhythm), green-white rose (numbers), red rose (highlight).
- Use image editing to REMOVE THE BACKGROUND and export each one as a transparent PNG.
- Before placing a flower, check that all 4 corners of the image are fully transparent. If you see any white or colored box, halo or border, remove the background again. Never place a flower that sits on a white rectangle.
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
- Inside a detail card:
- 64px padding.
- The flower takes the left 38% of the card, at about 85% of the card's height, vertically centered.
- The text block takes the right 62% and is vertically centered in the card.
- Type sizes: headline 80px thin; insight line 30px; stat numbers 64px; labels 22px.
- Stat chips sit in a 2×2 grid that fills the width of the text block. Each chip is at least 170px tall, with 24px padding, 20px gaps and 20px rounded corners. The number and label are stacked with space between them, never cramped.
- Collaborator bars: each row is at least 64px tall, with 28px gaps between rows. The name is 26px, the bar is 20px thick with rounded ends, and the value is 22px. The rows fill the width of the text block.
- Footnotes are 18px and sit 24px below the content.
- Keep the same proportions everywhere. Never squeeze, flatten or stretch any card, bar, chip or button.

STEP 5 — LAYOUT (interactive slide skill)
- Opening (hero background): Microsoft logo, then "<First name>, it's your 2026." / "Your year at work, in bloom." / a dark "Open my Wrapped" button. All text stays inside the center 56%, above the bottom flower row. This is the actual first screen, not the bento hub. Do not put a "Preview data" pill under the main button; use the bottom-right info control specified in Step 9.
- Hub (warm white background #FFF8F4): a soft coral "<First name>, it's your 2026." header bar with a "See the finale" button, then a 3-column bento grid that fills the content area. Every tile shows its real data inside the tile:
- Your crew (mint #CFE8DF, tall left): bluebell, with the 3 collaborator names as small white pill tags beside the blooms
- Your rhythm (mint, top middle): mini monthly bar chart (coral-orange vs blue bars), the peak month labeled, and a small "Meetings vs focus / Email vs Teams" toggle
- By the numbers (coral-orange #F7A27E, right column): 3 big stats with labels
- Busiest month (peach #F9C8B0, bottom middle): month name, red rose, most-opened file chip
Tile layout: the title and text sit in the left 60% of the tile. The flower sits in the right 40%, anchored to the bottom-right, about 70% of the tile's height. The flower NEVER overlaps any text.
NO icons, outlined circles, arrows or buttons next to the tile titles. Instead, the whole tile is clickable: on hover it lifts 4px with a slightly deeper shadow, and the cursor shows a pointer.
- Detail view (opens from a tile, same card color as its tile, sized and laid out as in Step 4): flower on the left. On the right: headline, one-line insight using the real number, then the chart, bars or stat chips.
Headlines: "Your 2026 crew", "Room to think", "Chats and inboxes", "A year of showing up", "<Busiest month> was yours".
- Finale (hero background): "That was your 2026, <First name>." / "Here's to what blooms next." / a dark "Replay my Wrapped" button. Use the same bottom-right info control, not a separate "Preview data" pill.

STEP 6 — TEXT SAFETY
- Headlines are one line, auto-sized to fit (use the largest size that fits, minimum 40px). Never clip or wrap them, and never let them overlap the flowers. Long first names shrink the font size to fit instead of wrapping.
- Every card's text must fit inside its padding, with no overflow.

STEP 7 — AUTOPLAY (play/pause button)
- Playing is ON by default after "Open my Wrapped".
- Use explicit opening, hub, detail, data-preview and finale states, with one active tour scheduler. On initial load, show the opening screen and wait for "Open my Wrapped" or Play; do not advance before user interaction.
- "Back to Wrapped" (including the return action from the data preview) and "Replay my Wrapped" MUST both restart at the opening hero screen showing "<First name>, it's your 2026." and "Your year at work, in bloom." They must never jump directly to the hub, a detail card or the previous tour position.
- Both return buttons use the same restart behavior: cancel pending timers/transitions, reset the tour index, chart toggle and progress, close any detail/preview, and render the opening screen immediately while preserving the existing play/pause and mute settings. Do not refetch data, regenerate assets or create another audio instance.
- If Play is ON when either return button is clicked, hold the opening screen visibly for 3 seconds, then automatically go to the hub and run the tour below without another click. If Play is OFF, remain on the opening screen until Play or "Open my Wrapped" is clicked. Play on the opening starts/resumes its 3-second hold; pausing freezes its remaining time. "Open my Wrapped" starts playback and goes directly to the hub.
- Tour: hub (2s) → open Your crew (hold 5s) → close back to the hub (1s) → open Your rhythm, Meetings vs focus (5s) → switch the toggle to Email vs Teams (4s) → close → open By the numbers (5s) → close → open Busiest month (5s) → close → finale.
- Opening zooms the tile out to fill the content area. Closing shrinks it back into its tile. Each transition takes 600ms with ease-in-out.
- Pause freezes the tour. Play resumes from the same point. Clicking any tile also opens it by hand.
- Opening the data preview suspends tour advancement without changing the remembered play/pause setting. Its "Back to Wrapped" action follows the opening-screen restart behavior above. Cancel stale callbacks so rapid return/replay clicks cannot skip the opening, change screens unexpectedly or run overlapping tours.

STEP 8 — SOUND
- A warm, uplifting ambient music loop: soft piano and marimba over a gentle pad, about 80 BPM, major key, light reverb, a 2s fade-in, played at 35% volume.
- A soft chime when a tile opens and a gentle whoosh when it closes.
- Music starts on the "Open my Wrapped" click. The sound button mutes or unmutes and shows a clear on/off icon.

STEP 9 — CONTROLS AND STYLE
- Controls row on EVERY screen, including opening and finale (bottom-right, as in Step 4), ordered left to right: "Back to Wrapped" pill (detail and data-preview views only, 56px tall), info button, sound button, play/pause button. The three icon buttons are matching dark circles, 56px, with white icons centered, equal spacing and a shared baseline. Keep the row within the frame's right and bottom safe margins.
- Replace every "Preview data" pill/link, including any per-tile links, with the single info icon in that controls row. Its visible symbol is a clear lowercase "i" with accessible name and hover/focus tooltip "Preview data"; it must be keyboard-operable. Keep it separate from the primary "Open my Wrapped" and "Replay my Wrapped" buttons.
- The info button opens the data preview showing my name, the reporting cutoff, source numbers, source references and the January-to-December coverage table from Step 1, including missing-history explanations and partial-count labels. Keep the preview readable and scrollable if needed, without overflowing the fixed frame.
- Segoe UI, thin large headlines, rounded cards with soft shadows.
- Overall palette is warm coral-orange, peach and mint. Avoid pink or magenta tones anywhere.
- Before finishing, check every screen: the logo is square, every screen fills the frame with no empty bottom band, detail cards match the hub grid size, no card, chip or bar looks squeezed, no flower has a white box, no text is clipped or covered, and there are no stray icons or circles.
- Verify "Back to Wrapped" from both a detail and the data preview, and "Replay my Wrapped" from the finale, with Play both ON and OFF. Each must show the personalized opening first; only Play ON advances automatically after its 3-second hold. Check pause/resume during that hold and rapid repeated return/replay clicks. Verify the info icon appears beside sound and play on the opening and finale, no old preview pills remain, and all 12 months and honest coverage statuses appear in the data preview.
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
| 1.2 | December 8, 2026 | Restart return/replay at the personalized opening with play-aware advance; move data preview to a shared info icon; require monthly retrieval, January-to-December coverage auditing and honest year-to-date limits. |
| 1.1 | December 8, 2026 | Add fixed-frame proportions, matched hub and detail sizing, larger logo and controls, and detailed spacing and visual checks. |
| 1.0 | December 6, 2026 | Initial release with the interactive floral Wrapped prompt. |

## Instructions

1. Open Copilot in PowerPoint and submit the complete prompt as an interactive slide creation request.
2. Let Work IQ retrieve the signed-in user's first name and real 2026 activity before designing the slide.
3. Review the returned name, numbers, actual reporting cutoff, January-to-December source coverage table, and any partial-count labels. Future dates and inaccessible history must not be presented as measured zero activity.
4. Run the generated slide in Slide Show mode and select "Open my Wrapped".
5. Check the autoplay tour, tile navigation, chart toggle, play/pause, sound, and bottom-right "Preview data" info icon. With Play on and off, confirm both "Back to Wrapped" and "Replay my Wrapped" show the personalized opening first, advancing after 3 seconds only when Play is on.
6. Review every screen for transparent flower backgrounds, correct logo proportions, readable text, and non-overlapping layouts.
7. Review all personal and organizational information before sharing the generated slide or a recording.

## Prerequisites

- Copilot in PowerPoint with the 'create interactive slide' skill available.
- Work IQ access to the signed-in user's Microsoft 365 profile and relevant calendar, email, Teams, OneDrive, and SharePoint data.
- Image generation and image editing capabilities, including transparent PNG export.

## Disclaimer

**THIS CODE IS PROVIDED _AS IS_ WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESS OR IMPLIED, INCLUDING ANY IMPLIED WARRANTIES OF FITNESS FOR A PARTICULAR PURPOSE, MERCHANTABILITY, OR NON-INFRINGEMENT.**
