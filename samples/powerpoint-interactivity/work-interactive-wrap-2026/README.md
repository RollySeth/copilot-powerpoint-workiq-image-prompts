# Work Interactive Wrap 2026

## Summary

Create a personalized Microsoft 365 year-in-review as an interactive PowerPoint slide. A glossy coral-orange floral opening leads to a clickable bento hub covering collaborators, work rhythms, supported numbers or achievements, and a standout month, followed by a guided autoplay tour and a floral finale.

## Sample output

<img width="740" height="419" alt="Opening screen" src="https://github.com/user-attachments/assets/c6f13b02-88bc-4f0f-85f6-dd316044ed51" />

<img width="744" height="417" alt="Finale screen" src="https://github.com/user-attachments/assets/e625d4bd-c61f-4634-a048-5b0a8b5c8b81" />

## Prompt

```text
Create an interactive, animated PowerPoint slide experience called "My 2026 Wrapped". Retrieve my work data and build the experience inside this PowerPoint conversation.

DESIGN DIRECTION
A premium, airy year-in-review—not a dashboard of work-item lists.
Glossy sculptural flowers, warm coral hero screens, soft mint/peach cards, thin expressive headlines and very little visible text.
Keep the design consistent while adapting only the facts to the signed-in user.

1 — RETRIEVE MY 2026 DATA

Read my preferred first name from my Microsoft 365 profile. Never hard-code sample names.

Research January 1–December 31, 2026, stopping at today if the year is unfinished. Record the actual reporting cutoff.

Search each elapsed month with explicit date bounds across accessible meetings/calendar, email, Teams and documents—not only decks. Check earlier months before doing deeper research on November/December. Use discovered projects and collaborators for targeted follow-up searches.

Where available, use authorized Graph records, date filters and continuation pages for counts. Search results are evidence samples, not exhaustive analytics. Never claim direct Graph enumeration unless the tools actually provide it.

A capped result is not the month's total. Follow supported pagination; otherwise record the limitation and continue to other months. Do not spend the whole effort enumerating January.

Seek:
- Three supported collaborators and what we worked on.
- Meaningful achievements across the elapsed year.
- Reliable, interesting statistics where genuinely obtainable.
- One to three standout months and a representative file.

Only use annual totals, "top", "busiest" or "most-opened" claims when supported by appropriate coverage. Otherwise use accurately scoped figures or a verified highlight. Do not invent counts, infer attendance from invitations or treat missing results as zero.

Keep research coverage internal. Display no empty months, coverage grids, "No data" entries or unavailable metrics. Proceed with usable evidence instead of blocking the entire design over missing statistics.

2 — GENERATE THE ORIGINAL GLOSSY FLOWERS

Invoke IMAGE GENERATION to create one seamless hero background and matching story-flower assets. Then invoke image editing/background removal on EVERY standalone story-flower asset before placing it.

Do not draw replacement flowers with SVG, CSS, Canvas, shapes, emoji or clip art. If image generation is unavailable, state that explicitly rather than silently changing the artwork.

Flower style: big, glossy, inflated 3D blooms with smooth open petals and bright yellow-orange stamens, like soft glossy balloons. Mix of red and purple poppy-like blooms, cobalt-blue blooms, lime-green blooms and translucent frosted-glass white blooms. No clay texture, no tight roses, no daisies.

Hero background:
- Warm coral-orange gradient: #F9A18D at top → #F98E80 in the middle → #F86F73 at bottom.
- Soft warm glow behind the title.
- Tall, loosely arranged flowers climb the left and right edges, with larger blooms at the bottom corners.
- Include green stems and leaves. Keep the central 56% open and airy.
- Five smaller single-stem flowers along the bottom center: purple bluebell, green-white rose, blue tulip, orange lily, red rose.
- Keep this bottom row below the text and main button.
- Generate no text, logo or controls inside the image.

Story assets:
Purple bluebell for crew; blue tulip for rhythm; green-white rose for numbers; red rose for the month highlight.
Match their glossy material, lighting and organic shapes to the hero.
Generate each story flower on a flat backdrop that exactly matches its tile color (bluebell and tulip on #CFE8DF, red rose on #F9C8B0, green-white rose on #F7A27E), then remove that background for true alpha.

Background removal (complete BEFORE placement):
Run a removal/editing tool on each story flower; requesting "transparent" during generation is not enough. Export RGBA PNG and verify all four corner pixels have alpha = 0. Embed with no fill, border or backing shape, and never flatten to white or JPEG. Render the hub and every detail card and confirm the tile color shows around each flower and through gaps between stems and leaves. If any flower fails, omit it rather than place it with a box. If removal is unavailable, say so.

Use a crop of the hero's right edge for header decoration, kept away from the logo and title.
Reuse the SAME hero image on opening and finale. No additional flower stickers on those screens.

3 — CLEAN VISUAL SYSTEM

Fixed 1920×1080, 16:9. Scale the entire composition uniformly.

Palette:
Warm white #FFF8F4, mint #CFE8DF, peach #F9C8B0 and coral-orange #F7A27E.
Segoe UI, thin large headlines, dark warm-brown text, rounded cards, subtle shadows.

Use a small, correctly proportioned Microsoft logo/wordmark. Four equal squares: #F25022, #7FBA00, #00A4EF, #FFB900; wordmark #5E5E5E. Always place it on a compact white rounded chip with a soft shadow. Do not stretch it or repeat it inside content cards.

Every screen must feel composed and spacious, not packed with labels and footnotes.

4 — OPENING AND FINALE

Opening:
Generated floral hero, small Microsoft logo chip at top center.
Large headline: "It's your 2026."
My first name on a separate line below.
"Your year at work, in bloom."
Dark rounded "Open my Wrapped" button.

Finale:
SAME floral hero.
Large headline: "That was your 2026."
My first name below.
"Here's to what blooms next."
Dark rounded "Replay my Wrapped" button.

Keep all central content clear of flowers.
No Preview data pills beneath the main buttons.
Opening waits for Open or Play on initial load.

5 — RESTORE THE CLEAN BENTO HUB

Warm-white background with 80px outer margins.

A slim rounded peach-coral header banner with subtle floral imagery on the right edge only:
small Microsoft logo chip on the left, "It's your 2026." and a dark "See the finale" button.
Keep the banner understated.

Below it, a three-column bento:
- Left: tall mint "Your crew".
- Middle top: mint "Your rhythm".
- Middle bottom: peach month-highlight tile.
- Right: tall coral-orange "By the numbers".

Keep approximately 24px gutters, consistent rounded corners and soft shadows.

Your crew:
One graceful bluebell illustration and up to THREE small white collaborator name pills beside the blooms.
One optional short subtitle about the supported collaboration.
No large additional slogan, five-name list or work descriptions.
Do not claim they are ranked unless the evidence supports it.

Your rhythm:
One short, clear takeaway grounded in real evidence.
Use a small supported comparison if available; otherwise one concise highlight.
No task list, paragraph, 12-month grid or coverage timeline.

By the numbers:
Up to three large supported figures with short labels and generous vertical spacing.
If suitable figures are unavailable, preserve the spacious composition using one specific achievement headline and one short supporting line—not a list of document titles.

Month highlight:
A prominent supported month name, one short takeaway, a small relevant file chip if useful, and the red rose on the right.
Use "A month to remember" unless a busiest-month ranking is defensible.

LAYOUT SAFETY
For text-and-flower tiles, reserve the left 60% for text and right 40% for artwork, allowing an internal gap within the available width.
Flower stays bottom-right, at most 70% of tile height.
The crew tile instead uses its central flower with separated name pills.

Headings must fit their allocated text area. If long, use a shorter heading; do not extend it behind the flower.
Shorten file display titles to readable aliases, keeping full titles in the info preview.
Never hide overflow to conceal content, cover text with artwork or stretch the tile.

Whole tiles are clickable, with a gentle 4px hover lift. No extra arrows or circles beside headings.

6 — RESTORE THE EARLIER RECAP WORDING

Use clean, personal, curiosity-led language—not meeting minutes, task inventories or elaborate flower metaphors.

Keep hub titles simple: "Your crew", "Your rhythm", "By the numbers" and "A month to remember".
Let names, figures and one brief teaser carry the content. Do not add a second oversized slogan to each tile.

Use the earlier detail-headline style:
- "Your 2026 crew"
- "Room to think"
- "Chats and inboxes"
- "A year of showing up"
- "<Month> was yours"

Choose the headline that fits the evidence. These are treatments for the existing cards, not instructions to add more cards.

Each expanded detail has one short, natural supporting sentence that reveals an interesting fact.
For example, compare two communication channels only when the evidence supports the comparison; explain why a month stood out using its actual achievement.

Do not copy example names, months, numbers or claims.
Do not invent late-night edits, attendance, impact, personality traits or working habits.
Avoid generic slogans such as "Three partners in bloom" or "A beat that keeps moving".
Keep literal project/file titles and source detail mainly in the info preview.
Do not repeat the same achievement across cards.

7 — EXPANDED DETAILS

Use one generous rounded card occupying the full hub content region.
Large transparent flower on the left; spacious editorial text on the right.
One small section label, one large headline, one short insight, then only the necessary names, figures or highlight chips.

Use 64px padding and a 48px gap; divide the remaining width 38% artwork / 62% text.
Keep all content within those columns.

Zoom from the tile's own position to the hub grid's exact bounds, not from the slide's top-left. Other tiles must be fully faded out once the card is open, so none peek out.
Preserve the shared header and bottom controls. No duplicate logo.

Clicking warm-white space OUTSIDE a detail returns to the complete hub and pauses autoplay.
Clicks inside cards or on controls must not dismiss them.
This is a local close—not a restart to the opening.

8 — LATEST BOTTOM-RIGHT CONTROLS

A consistent row on every screen:
"Back to Wrapped", info, sound, play/pause.
Show the Back to Wrapped pill on hub, details and finale; omit it on the opening.
Icon buttons are matching dark 56px circles with centered white symbols and equal spacing.
Use a clear lowercase "i", speaker/mute symbol and play/pause symbol.
Keep the row below the content region, clear of text and primary buttons.

Remove ALL separate Preview data buttons, pills and per-tile links. The shared info icon is the only data-preview entry point.

Info is a TRUE TOGGLE:
- Click once to open the source-data preview.
- Click the SAME icon again to hide it and restore the exact underlying screen/card.
- Keep the icon visible and clickable above the preview.
- Escape or an outside click also dismisses it.
- Handle only the topmost dismissal; no click-through.
- Accessible label: "Preview data" when closed, "Hide data" when open.

Preview only the facts actually used, source links, reporting cutoff and necessary scope qualifications.
No empty rows, unavailable metrics or monthly coverage ledger.
Constrain the preview to the content region with internal scrolling.

Opening info suspends the tour and saves remaining time. Closing resumes that time only if Play is on.

9 — AUTOPLAY, RESTART AND SOUND

Use one tour scheduler.
"Open my Wrapped" turns Play on and enters the hub.

Tour:
hub 6s → crew 5s → hub 5s → rhythm 5s → hub 5s → numbers/highlight 5s → hub 5s → month highlight 5s → hub 5s → finale.

Transitions: 600ms ease-in-out within the content region.
Pause freezes progress; Play resumes it. Tiles also open manually.

The explicit "Back to Wrapped" and "Replay my Wrapped" buttons BOTH restart at the personalized OPENING—not directly at the hub.
Preserve play/pause and mute:
- Play ON: visibly hold the opening for 3 seconds, then automatically enter the hub and tour.
- Play OFF: stay on the opening until Open or Play.

Cancel stale timers and transitions on repeated clicks.
Do not refetch data, regenerate assets or duplicate audio on replay.

Where supported, use a soft uplifting piano/marimba ambient loop at low volume. Start only after interaction. Provide functional mute/unmute. Mute button mutes all music & sound effects in the slide.

FINAL CHECK
Verify generated floral assets, original glossy style, clean bento spacing, collaborator pills, concise recap wording and no text/image overlap.
Verify the Microsoft logo is clearly readable on its white chip in the banner and on the opening.
Verify every story flower in the rendered hub and details: tile color visible all around it, with no white rectangles, matte, halos or unprocessed originals.
Test info open/close, outside-click return to hub, pause/resume and opening-first Back/Replay.
Confirm there are no separate Preview data pills.
No fabricated statistics, empty-month visuals or work-item lists.
Full-bleed backgrounds can stay opaque.
Keep image sizes small enough so the insert doesn't time out.
Briefly report actual data coverage and the image-generation/editing tools used.
```

## Use cases

- Personal work-year retrospectives grounded in Microsoft 365 activity.
- Interactive celebrations of collaborators, focus time, and work milestones.
- Guided year-in-review presentations with manual exploration and source-data previews.

## Contributors

[Rolly Seth](https://github.com/rollyseth)

## Instructions

### Option 1: Paste the prompt

1. Open Copilot in PowerPoint.
2. Paste the complete prompt above and let it run.
3. Play and test the generated experience directly on the slide in the PowerPoint editor.

### Option 2: Use a custom skill

1. Download [SKILL.md](https://raw.githubusercontent.com/RollySeth/copilot-powerpoint-workiq-image-prompts/main/samples/powerpoint-interactivity/work-interactive-wrap-2026/SKILL.md) (save the file if it opens in your browser). It contains the same prompt.
2. Open custom skills in Copilot in PowerPoint and add a skill. Import the file if supported, or copy its `name`, `description` and body into the corresponding fields, then save.
3. Select the skill and ask: "Create My 2026 Wrapped." Let it run, then play and test directly on the slide in the PowerPoint editor.

## Prerequisites

- Copilot in PowerPoint (which has 'create interactive slide' built in skill and custom skill support).
- Work IQ access to the signed-in user's Microsoft 365 profile and relevant calendar, email, Teams, OneDrive, and SharePoint data.
- Image generation and image editing capabilities, including transparent PNG export.

## Disclaimer

**THIS CODE IS PROVIDED _AS IS_ WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESS OR IMPLIED, INCLUDING ANY IMPLIED WARRANTIES OF FITNESS FOR A PARTICULAR PURPOSE, MERCHANTABILITY, OR NON-INFRINGEMENT.**
