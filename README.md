# Dublin to Galway, with Garth in the middle

A single-page trip guide for a Garth Brooks road trip in Ireland, **28 May – 2 June 2027**:
fly into Dublin, rent a car, drive the Clare coast, the Burren, Galway, Connemara and the
Aran Islands, and see Garth at Pearse Stadium on **Sunday 30 May 2027, 18:00**.

Open `index.html` in a browser. There is no build step and no dependencies
(Google Fonts load from the web, with system fonts as a fallback).

## What is in the page

- Countdown to the concert
- Schematic route map with a highlight for each day
- Day-by-day plan (6 days, 5 nights)
- Concert-night plan
- Where to sleep, swap options and rain plans, driving tips
- A checklist whose ticks are saved in the browser (localStorage)
- Light and dark theme
- A round "GB" favicon (`favicon.svg`) and a touch icon (`apple-touch-icon.png`)

## Editing

Everything lives in `index.html`:

- Day cards: the `<article class="day">` blocks
- Map places, routes and coastline: the `places`, `routes`, `dayInfo` and `land` arrays in the script at the bottom
- Checklist items: the `items` array

## Publish with GitHub Pages

Repository settings, Pages, deploy from branch `master`, folder `/ (root)`.
Note that a public repo and Pages site make the trip dates public.

Opening hours, prices and timetables were checked in December 2026 and may change. Verify before you go.
