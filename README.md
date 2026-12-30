# squared away — a Fibonacci guide to cooking

Restored from the clean `v39` (`v22` UI + **1,000 world dishes**) baseline in `v51`, with:
- Tagline: **a Fibonacci guide to cooking**
- Inline favorite star next to the recipe title
- **Meal Planner** (Mifflin-St Jeor BMR/TDEE + 15/30/60/90-day `.ics` export with meals and on-hand supplies for Google, iPhone/iPad, and Windows)
- Top-bar **EN / DE** toggle with German block-chart rendering

- `v52`: Fixed calendar start-date bug, multi-line RFC 5545 folding, DTEND + Day 0 stock-up event, and direct download link.

- `v53`: Added nearest one-stop grocery store locator (GPS + Overpass/Maps fallback) and consolidated base-ingredients shopping list copy inside Local Sources.

- `v54`: Fixed Gmail/Google Calendar and Outlook calendar exports with UTC-formatted `.ics` timestamps plus Day 1 web quick-add links.

- `v55`: Full-page German translation via `applyFullPageLanguage()` (text nodes, placeholders, titles, recipe cards, written steps, base ingredients, and `<canvas>` block diagrams) with clean English restoration.

- `v56`: Hardened `#langToggleBtn` click binding, added `<option>`/`title`/`aria-label` restoration, and added a debounced `MutationObserver` so dynamically re-rendered recipe lists and cards stay in German when `DE` is active.

- `v57`: Added high-contrast styled scrollbar, dynamic top/bottom fade gradients, and a clickable `More below ↓` pill on the left sidebar recipe list whenever there is more content to scroll.

- `v58`: Trimmed tablet and phone headroom (`100dvh`, compact header/badges, hidden subtitle on <=1024px, tighter workspace padding) and kept the main workspace and recipe list filling the viewport without dead vertical space.

- `v59`: Fixed mobile and tablet headroom by hiding the floating `.training-tab-bar` spacer on `<=1024px`, switched to a stacked scrollable flex shell so the recipe list is always visible under the tab, and kept scroll cues synced.

## Program History
SquaredAway began as a Fibonacci-inspired cooking guide and portable recipe wiki (`v19`–`v35`), built around IndexedDB persistence, `<canvas>` block diagrams, `.zip` database import/export, and a curated catalog of 1,000 world dishes. As the project expanded through `v36`–`v50`, development decoupled My Fridge/Shelf from the recipe sidebar into a standalone workspace tab, added a Mifflin-St Jeor meal planner with 15-, 30-, 60-, and 90-day calendar exports, introduced an inline favorite star, added nearest-store grocery sourcing, and iterated on bidirectional English/German UI and block-chart translation.

After regressions in calendar formatting, language switching, and mobile/tablet viewport spacing, `v51` restored the clean `v39` baseline and `v52`–`v59` layered back the working fixes: RFC 5545-folded `.ics` exports with Day 0 stock-up reminders for Google/Gmail, Outlook, Apple, and Windows calendars; full-page EN/DE switching with canvas redraws; GPS/Overpass one-stop grocery lookups; high-contrast sidebar scroll cues; and responsive mobile/tablet layout adjustments that keep recipe lists visible without excess headroom.

## Credits & Inspiration
The visual block-diagram recipe card concept in SquaredAway is inspired by the work of **Michael Chu** and *Cooking for Engineers*, whose structured, tabular layout for representing ingredients alongside sequential cooking steps helped shape this app's `<canvas>` chart format.
