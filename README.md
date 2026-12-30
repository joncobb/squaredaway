# squared away — a Fibonacci guide to cooking (`v26`)

Clean, full rewrite fixing the `v13`–`v15` crash where a removed origin dropdown (`editorOriginSelect`) threw a `null` TypeError and stopped the recipe database from rendering.

## Included
- **103 recipes** with `origin` categories, `diet` markers, `kcalPerServing`, and `defaultServings`
- **Click-to-zoom** HTML5 `<canvas>` Fibonacci grid diagram
- **Guided Form + Visual Step-Grid Editor + Raw JSON** tabs
- **Search by origin** (box + quick chips + dropdown), **diet filter**, and **calorie-goal scaling**
- **Local-location-preserving `.zip` DB export/import** (default anchor: Hiram, GA)
- **One-click `Restore DB`** button in the sidebar

- Sticky top **Training** tab explaining how the Fibonacci block chart works
- Per-dish illustrated header banner above every recipe card

- Live dish photo lookup for the `180x112` thumbnail slot (fitted with `object-fit: cover`) with automatic offline canvas fallback

- Removed stalled live CORS image fetch; added instant local dish illustration + per-card offline image upload (`imageData`) and optional `photoUrl` inside Guided Form

- Full-screen `100vh` app-shell layout with zero page scrolling; inner tabs switch between **Block Chart**, **Recipe Steps**, **Local Sources**, and **Edit Card**

- Added inline SVG basic-shape dish icons for every recipe in the sidebar list and dish header banner

- Default dish header now shows the custom basic-shape SVG icon whenever no jpg/png photo is attached; user-uploaded/linked photos automatically replace it
- Responsive phone (`<=768px` slide-out **☰ Recipes** drawer, `100dvh` layout, horizontal tab bar) and tablet (`769px–1024px` compact sidebar) layouts

- Added dynamic **Base Ingredients** tab that aggregates every ingredient across all recipes and automatically updates what each ingredient can be used for whenever a card is added, edited, deleted, or imported

## Save Standalone Offline App (`index.html`)
- Click **Save App (index.html)** in the top bar to download a single, self-contained `index.html` file with your current recipes, theme, location, calorie goal, and embedded graphics (`bg-kitchen.png` & `hands-apple.png`).
- Double-click that downloaded `index.html` on any phone, tablet, or computer—it opens and runs offline with no web server needed.

## Fridge & Shelf Matcher
- Added a **Fridge & Shelf** tab to enter your current **protein, vegetable, starch, toppings, sauces** and check off shelf staples (**sugar, flour, baking powder, baking soda, salt, pepper, vanilla, cocoa, chocolate chips, oats, plus other ingredients**).
- Filters all recipes live by match percentage (`Any Match`, `50%+`, `75%+`, or `100% Ready Now`) and lists what each dish is missing.

## Standalone App Naming & Icon (`v26`)
- Renamed the offline export button to **Save Standalone App (SquaredAway)**, saving as `SquaredAway.html`.
- Added `hands-apple.png` as the favicon and `apple-touch-icon` (and inlined it into exported `SquaredAway.html` files) with `short_name` set to `SquaredAway` in `manifest.json`.
