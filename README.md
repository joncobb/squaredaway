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
