---
name: Causeway Bus Times
description: How long the JB ⇄ Singapore checkpoint buses take, right now and on a typical day.
colors:
  surface: "#1a1a19"
  tile: "#242422"
  ink: "#f0efec"
  ink-muted: "#c3c2b7"
  line: "#33322f"
  accent: "#3987e5"
  quick: "#3fbf8a"
  moderate: "#e3a33b"
  slow: "#f07a7a"
  today-dots: "#a183ee"
  now-line: "#8a8984"
  surface-light: "#fcfcfb"
  tile-light: "#f3f2ef"
  ink-light: "#0b0b0b"
  ink-muted-light: "#52514e"
  line-light: "#e7e6e2"
  accent-light: "#2a78d6"
  quick-light: "#11704c"
  moderate-light: "#8a5600"
  slow-light: "#bb2a2a"
  today-dots-light: "#7a4fd1"
typography:
  display:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, sans-serif"
    fontSize: "34px"
    fontWeight: 700
    lineHeight: 1.1
  headline:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, sans-serif"
    fontSize: "20px"
    fontWeight: 700
    lineHeight: 1.3
  title:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, sans-serif"
    fontSize: "18px"
    fontWeight: 700
  body:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, sans-serif"
    fontSize: "13px"
    fontWeight: 400
  caption:
    fontFamily: "system-ui, -apple-system, Segoe UI, Roboto, sans-serif"
    fontSize: "11px"
    fontWeight: 400
rounded:
  cell: "2px"
  tip: "8px"
  control: "10px"
  block: "12px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "12px"
  lg: "16px"
  xl: "20px"
  section: "32px"
components:
  segment:
    backgroundColor: "transparent"
    textColor: "{colors.ink-muted}"
    rounded: "{rounded.control}"
    height: "44px"
  segment-selected:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.surface}"
    rounded: "{rounded.control}"
    height: "44px"
  segment-track:
    backgroundColor: "{colors.tile}"
    rounded: "{rounded.block}"
    padding: "4px"
  day-button:
    backgroundColor: "{colors.tile}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
    height: "44px"
  day-button-selected:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.surface}"
    rounded: "{rounded.control}"
  hour-block:
    backgroundColor: "{colors.tile}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.block}"
    padding: "8px 8px 10px"
  select:
    backgroundColor: "{colors.tile}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
    padding: "0 12px"
    height: "44px"
  header-button:
    backgroundColor: "{colors.tile}"
    textColor: "{colors.ink-muted}"
    rounded: "{rounded.control}"
    height: "44px"
  chart-tooltip:
    backgroundColor: "{colors.tile}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.tip}"
    padding: "6px 9px"
---

# Design System: Causeway Bus Times

The V2 page in `web/` (plain HTML, CSS and JS, charts by uPlot). Values in the frontmatter are the dark theme, the default; keys ending `-light` are the light theme. The source of truth is the custom properties at the top of `web/app.css`; keep the two in step.

## Overview

**Creative North Star: "The Departure Board"**

The page is read like a transit board: a commuter glances at it on a phone, on the way to the berth, and needs one number. The biggest thing on screen is always a minute figure ("Bus every 6 min", "Ride across 12 min"), with the status word beside it. Everything else (charts, heatmap, data calendar) sits further down or folded away for the people who want depth.

The look is calm and flat: a warm near-black surface, slightly lighter tiles, one blue for data, and three status colours that carry meaning and nothing else. There is no decoration, no shadow, no imagery apart from the live traffic cameras. Text is short because people are on the move.

**Key Characteristics:**
- Dark by default, light kept as an option (theme button, remembered).
- Glance first, depth below: hour strip → cameras → planner → charts → folded detail.
- Colour encodes the ride band (Quick / Moderate / Slow) and is never the only cue.
- Flat tonal layers (surface → tile), no shadows.
- Phone-first: 375 px wide, 44 px touch targets, no sideways scroll.

## Colors

A neutral warm-grey base with one data blue and a traffic-light status trio.

### Primary
- **Data Blue** (`accent`): the median line and dots on charts, bars, the focus ring, complete days in the data calendar. One blue in both chart groups (950 is not given its own colour).

### Status
- **Quick Green** (`quick`): ride under 10 min.
- **Moderate Amber** (`moderate`): ride 10–25 min; also the holiday warning stripe.
- **Slow Red** (`slow`): ride over 25 min; also the "data is old" warning stripe.

Bands are on the rounded minutes and are the same for every hour and both directions. Status colours reach ≥ 5.4:1 contrast against the tile in both themes.

### Chart overlays
- **Band blue** (`--band`, accent at 22% / 16% light): the P25–P75 "usually" band.
- **Best green / Worst red** (`--best`, `--worst`, translucent): shaded best and worst hours behind a chart.
- **Hour grey** (`--hourband`, 18% grey): the selected hour.
- **Now line** (`now-line`): dotted vertical line labelled "now HH:MM".
- **Today purple** (`today-dots`): today's individual trips as dots.

### Neutral
- **Board Black** (`surface`): page background, sticky bar background.
- **Tile Grey** (`tile`): blocks, tiles, segmented-control track, inputs, tooltips.
- **Chalk** (`ink`): main text; also the fill of a selected segment or day.
- **Muted Chalk** (`ink-muted`): secondary text, notes, axis labels, unselected controls.
- **Rule** (`line`): borders, chart grid, dividers.

### Named Rules
**The Word Beside The Colour Rule.** Quick / Moderate / Slow colour always comes with its word (status line, heatmap key, tap caption). Colour alone never carries the meaning.

**The Clear Of The Bands Rule.** Chart line and dot colours must stay clearly apart from the green and red best/worst bands. That is why the lines are blue and today's dots are purple, not orange or green.

**The Tokens Only Rule.** Every colour is a custom property in `app.css`; `app.js` reads chart colours from those same properties (`getComputedStyle`), so a theme switch repaints charts. Never hard-code a colour in JS.

## Typography

**Font:** the system UI stack (`system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`). No web fonts: nothing to download on a phone data plan.

**Character:** plain and native; hierarchy comes from size and weight, not from a second family.

### Hierarchy
- **Display** (700, 34px, line-height 1.1; 40px in the full-width Typical block): the one big minute figure per block. Always tabular numbers.
- **Headline** (700, 20px, 1.3): page title only.
- **Title** (700, 18px): section headings (Now and next 3 hours, Live cameras, Plan your day). Sub-headings 15px / 600 in muted ink.
- **Body** (400, 16px, 1.5): base size; controls inherit it.
- **Label** (13–14px): notes, legends, tooltips, status words (650), block hour labels (14px / 650).
- **Caption** (11–12px): "from N days", heatmap and calendar labels.

### Named Rules
**The Tabular Numbers Rule.** Minute figures use `font-variant-numeric: tabular-nums` so blocks and tiles line up.

**The Short Words Rule.** Labels are a few words ("Bus every", "Ride across", "N days · rough"). Explanations go in the folded "How to read this", never in the main flow.

## Layout

A single column, `max-width: 760px`, centred, 16px side padding, built for 375 px phones first.

- **Order (fixed):** header (title, updated time, Share, theme) → sticky bar (direction, bus) → warning lines → hour strip → How to read this → live cameras → Plan your day (days, hour, data calendar, Typical block, tabs, charts) → footer.
- **Sticky bar:** direction and bus toggles stay at the top while scrolling.
- **Hour strip:** 4 equal columns (`repeat(4, minmax(0, 1fr))`, 6px gap), about 81px each at 375px. Now + the next 3 hours.
- **Day buttons:** 7 equal columns, 4px gap.
- **Cameras:** auto-fit columns of at least 260px (one column on a phone, two on wider screens).
- **Heatmap:** 76px label column + 21 hour columns (05–01h), 2px gap.
- **Spacing rhythm:** 4 / 8 / 12 / 16 / 20 / 32px; 32px above section headings, 16–20px between groups inside a section.
- **Charts:** full width, resize with the container; hour ticks every 2 h, every 4 h under 520px.

## Elevation & Depth

Flat. Depth is tonal only: the page is `surface`, anything you can read or tap sits on `tile`, separated by `line` borders where needed. No `box-shadow` anywhere. The camera viewer is the one overlay: a full-screen dialog on 50% black, so the page shows through.

### Named Rules
**The Flat Board Rule.** No shadows, gradients or glows. The only gradient is the diagonal half-fill that marks a partly collected day in the data calendar.

## Shapes

Soft rectangles. Radius grows with the size of the thing: 2px heatmap cells, 3px legend swatches, 5px calendar cells, 8px tooltips and warning lines, 10px buttons, inputs and camera images, 12px hour blocks and the segmented track. Borders are 1px `line`; the hour block has a 4px coloured top edge in its status colour; a warning line has a 4px left stripe.

## Components

### Segmented toggles (direction, bus)
Character: the main switch, pill-in-a-track.
- **Track:** `tile`, 12px radius, 4px padding, buttons share the width equally.
- **Unselected:** transparent, muted ink, 44px tall (52px for direction, with a 12px sub-line naming the stops).
- **Selected:** inverted (ink background, surface text, 600 weight). State is `aria-pressed`.

### Hour block (signature)
Character: one departure-board tile per hour.
- `tile` background, 12px radius, 4px top edge in the status colour (line colour when there is no status).
- Inside, top to bottom: hour label, source ("live" / "usually"), lead label, big number + "min", secondary line ("Ride across 12 min" + status word), days count.
- **Lead:** "Bus every" where the bus gap is shown for that bus and direction; otherwise "Ride across". The same lead for all 4 blocks of a bus.
- **Rough** (fewer than 3 days): dashed top edge, big number and status at 55% opacity, "N days · rough".
- **Tap:** sets the planner to today and that hour, switches to the ride tab and scrolls to the chart.
- **Wide variant:** the Typical block under the hour picker: full width, 40px number, 14px secondary text.

### Day buttons and hour select
- Day buttons: `tile`, 1px `line` border, 10px radius, 44px; selected is inverted like the segments.
- Hour select: native `<select>`, `tile` background, 1px border, 10px radius, 44px tall.

### Tabs (Waiting at the berth / Ride across Causeway)
Underline tabs: equal width, muted text; selected has ink text, 600 weight and a 3px ink underline.

### Header buttons (Share, theme)
`tile` background, 1px `line` border, 10px radius, 44 × 64px minimum, muted text at 14px.

### Warning line
A `tile` strip with a 4px left stripe: amber for holiday today / tomorrow / last day off, red for "data is N min old". Hidden when not needed.

### Charts (uPlot)
- Median line 2px `accent`; P25–P75 band behind it; best/worst hours and the selected hour as full-height shaded columns; dotted now line with a "now HH:MM" label.
- Median dots coloured by status band with a 2px surface-coloured ring; median value printed above each point (11px).
- Today's trips as purple dots with a surface ring.
- Axes and grid in muted ink / line, 12px, no tick marks. No zoom or drag.
- Tap tooltip: `tile`, 1px border, 8px radius, 13px, max 240px wide, kept inside the chart.
- Legend: 12px swatches (3px-tall line swatch for the median).

### Heatmap and data calendar
- Heatmap: 16px-tall cells, 2px radius, in the status colours, with a Quick / Moderate / Slow key; the selected cell has a 2px ink outline.
- Data calendar: 7-column week grid of square cells: complete = blue fill, partial = diagonal half-fill, missing = dashed outline, no data = tile; today outlined; ★ marks a public holiday.

### Folded detail
Native `<details>`: muted 14px summary, at least 32px tall. Used for How to read this, More detail and the data calendar. Charts inside are drawn when the fold opens.

### Camera images and viewer
16:9 images, 10px radius, caption underneath in muted 13px; tap opens a full-screen dialog with +, −, Reset and ✕ buttons (dark #222, 44px), pinch, wheel and drag to pan.

## Do's and Don'ts

### Do:
- **Do** lead every block with one big minute number, with its status word beside it.
- **Do** keep every touch target at least 44px tall.
- **Do** add colours as tokens in both theme blocks of `app.css`, and check them in dark and light at 375px width.
- **Do** keep text phone-short; put explanations in a fold.
- **Do** show how many days a typical figure rests on, and mark it rough under 3.
- **Do** respect `prefers-reduced-motion` (transitions are already switched off by it); keep motion to 150ms colour changes.

### Don't:
- **Don't** use colour as the only signal for Quick / Moderate / Slow.
- **Don't** use green, red or orange for chart lines or dots: they clash with the best/worst bands.
- **Don't** add shadows, gradients, web fonts or decorative images.
- **Don't** add alarming banners; a warning is one short line with a coloured stripe.
- **Don't** add chart zoom or drag; tap shows a tooltip, nothing else.
- **Don't** hard-code colours in JS; read them from the CSS tokens.
