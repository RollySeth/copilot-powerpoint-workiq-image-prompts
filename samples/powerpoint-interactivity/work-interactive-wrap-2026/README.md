# Work Interactive Wrap 2026

## Summary

Create a personalized Microsoft 365 year-in-review as an interactive PowerPoint slide. A glossy coral-orange floral opening leads to a clickable bento hub covering collaborators, work rhythms, key numbers, and the busiest month, followed by a guided autoplay tour and a floral finale.

## Prompt

```text
Create an interactive, animated PowerPoint slide: "My 2026 Wrapped", a personal year-in-review of my work, styled as a glossy 3D floral garden in warm coral-orange. It is personalized for whoever runs this prompt.

STEP 1 — GET THE DATA FIRST (Work IQ). Do not design until this is done.
- My name: read MY first name (preferred or given name) from my Microsoft 365 profile. Use the first name only. Never hard-code a name or reuse a name from an example.
Count real items from my Microsoft 365 for Jan 1 to today, 2026:
- Meetings: count my calendar events I accepted or organized (exclude cancelled, declined, all-day and private). Also total hours, and the count per month.
- Focus time: total hours per month of my focus/blocked calendar time.
- Emails sent: count my Sent Items, total and per month.
- Teams messages: count the messages I sent in chats and channels, total and per month.
- Files: count the Word, Excel and PowerPoint files I created in OneDrive/SharePoint, and how many of them are decks.
- Most-opened file: the file I opened or edited most often this year.
- Top 3 collaborators: the people who appear most across my meetings, chats, emails and co-edited files.
- Busiest month: the month with the most meetings + emails + messages combined. Busiest weekday: the weekday with the most meetings.
If a count is partial (for example, limited history), use what you found and label it honestly ("312+ files").
If a stat truly can't be counted, DROP it and swap in another stat that has real data. Never show "Not available", "Soon", "Pending", "[Month]" or any placeholder on the slide.
List my first name and the final numbers in your reply so I can check them.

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
- The logo is a perfect square, 22×22px, with its proportions locked. Never stretch or squish it.
- The "Microsoft" wordmark sits to the right of the logo in Segoe UI Semibold, 18px, gray #737373, vertically centered with the logo, 8px gap.
- Place the logo and wordmark at the top center of every screen.

STEP 4 — LAYOUT (interactive slide skill), 16:9
- Opening (hero background): Microsoft logo, then "<First name>, it's your 2026." (e.g. "Rolly, it's your 2026.") / "Your year at work, in bloom." / a dark "Open my Wrapped" button / a small "Preview data" pill. All text stays inside the center 56%, above the bottom flower row.
- Hub (warm white background #FFF8F4): a soft coral "<First name>, it's your 2026." header bar with a "See the finale" button, then a 3-column bento grid. Every tile shows its real data inside the tile:
  - Your crew (mint #CFE8DF, tall left): bluebell, with the 3 collaborator names as small white pill tags beside the blooms
  - Your rhythm (mint, top middle): mini monthly bar chart (coral-orange vs blue bars), the peak month labeled, and a small "Meetings vs focus / Email vs Teams" toggle
  - By the numbers (coral-orange #F7A27E, right column): 3 big stats with labels
  - Busiest month (peach #F9C8B0, bottom middle): month name, red rose, most-opened file chip
  Tile layout: the title and text sit in the left 60% of the tile. The flower sits in the right 40%, anchored to the bottom-right, about 70% of the tile's height. The flower NEVER overlaps any text.
  NO icons, outlined circles, arrows or buttons next to the tile titles. Instead, the whole tile is clickable: on hover it lifts 4px with a slightly deeper shadow, and the cursor shows a pointer.
- Detail view (opens from a tile, same card color as its tile): the flower on the left at about 80% of the card's height, vertically centered, about 35% of the width. On the right: headline, one-line insight using the real number, then the chart or stat chips.
  Headlines: "Your 2026 crew", "Room to think", "Chats and inboxes", "A year of showing up", "<Busiest month> was yours".
- Finale (hero background): "That was your 2026, <First name>." / "Here's to what blooms next." / a dark "Replay my Wrapped" button / a "Preview data" pill.

STEP 5 — TEXT SAFETY
- Headlines are one line, auto-sized to fit (use the largest size that fits, minimum 40px). Never clip or wrap them, and never let them overlap the flowers. Long first names shrink the font size to fit instead of wrapping.
- Keep 48px padding inside every card. Every card's text must fit, with no overflow.

STEP 6 — AUTOPLAY (play/pause button)
- Playing is ON by default after "Open my Wrapped".
- Tour: hub (2s) → open Your crew (hold 5s) → close back to the hub (1s) → open Your rhythm, Meetings vs focus (5s) → switch the toggle to Email vs Teams (4s) → close → open By the numbers (5s) → close → open Busiest month (5s) → close → finale.
- Opening zooms the tile out to fill the card. Closing shrinks it back into its tile. Each transition takes 600ms with ease-in-out.
- Pause freezes the tour. Play resumes from the same point. Clicking any tile also opens it by hand.

STEP 7 — SOUND
- A warm, uplifting ambient music loop: soft piano and marimba over a gentle pad, about 80 BPM, major key, light reverb, a 2s fade-in, played at 35% volume.
- A soft chime when a tile opens and a gentle whoosh when it closes.
- Music starts on the "Open my Wrapped" click. The sound button mutes or unmutes and shows a clear on/off icon.

STEP 8 — CONTROLS AND STYLE
- Bottom-right row: "Back to Wrapped" pill (detail views only), sound button, play/pause button (dark circles, 44px, white icons centered).
- A "Preview data" link on each tile shows my name and the source numbers.
- Segoe UI, thin large headlines, rounded cards with soft shadows.
- Overall palette is warm coral-orange, peach and mint. Avoid pink or magenta tones anywhere.
- Before finishing, check every screen: the logo is square, no flower has a white box, no text is clipped or covered, and there are no stray icons or circles.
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
| 1.0 | December 6, 2026 | Initial release with the interactive floral Wrapped prompt. |

## Instructions

1. Open Copilot in PowerPoint and submit the complete prompt as an interactive slide creation request.
2. Let Work IQ retrieve the signed-in user's first name and real 2026 activity before designing the slide.
3. Review the returned name, numbers, source coverage, and any partial-count labels.
4. Run the generated slide in Slide Show mode and select "Open my Wrapped".
5. Check the autoplay tour, tile navigation, chart toggle, play/pause, sound, replay, and "Preview data" controls.
6. Review every screen for transparent flower backgrounds, correct logo proportions, readable text, and non-overlapping layouts.
7. Review all personal and organizational information before sharing the generated slide or a recording.

## Prerequisites

- Copilot in PowerPoint with the 'create interactive slide' skill available.
- Work IQ access to the signed-in user's Microsoft 365 profile and relevant calendar, email, Teams, OneDrive, and SharePoint data.
- Image generation and image editing capabilities, including transparent PNG export.

## Disclaimer

**THIS CODE IS PROVIDED _AS IS_ WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESS OR IMPLIED, INCLUDING ANY IMPLIED WARRANTIES OF FITNESS FOR A PARTICULAR PURPOSE, MERCHANTABILITY, OR NON-INFRINGEMENT.**
