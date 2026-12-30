# squared away — a Fibonacci guide to cooking (`v33`)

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

## Standalone App Naming & Icon (`v33`)
- Renamed the offline export button to **Save Standalone App (SquaredAway)**, saving as `SquaredAway.html`.
- Added `hands-apple.png` as the favicon and `apple-touch-icon` (and inlined it into exported `SquaredAway.html` files) with `short_name` set to `SquaredAway` in `manifest.json`.

## My Fridge/Shelf Form (`v33`)
- Renamed the tab to **My Fridge/Shelf** and wrapped all fridge/shelf inputs inside a semantic `<form id="kitchenForm">` with a **See What I Can Make** submit button.

## First-Use Local Profile & One-Stop Store (`v33`)
- Prompts new visitors once with a **Save Your Local Profile** modal (stored strictly in `localStorage`) for optional name, local city/ZIP, preferred one-stop store (**Walmart, Target, Instacart, Kroger, Publix**), default calorie goal, and default diet filter.
- Reopen anytime from the **Profile** button in the top bar.
- Added a **One-Stop Shopping** banner inside **Local Sources** to find the nearest preferred store, jump straight to its search, and copy the full recipe shopping list so all ingredients can be bought from one place.

## MyFridge Starting Point (`v33`)
- Added a **🧊 MyFridge — What Can I Make?** button directly under the Recipes sidebar controls (with a live database match badge) that opens a quick matcher modal synced with your inventory.
- Promoted **My Fridge/Shelf** to the first workspace tab so visitors can start there and see what they can make from the active database.

## Show All + MyFridge Narrowing (`v33`)
- Every recipe in the sidebar now displays a live MyFridge match percentage badge and ranks best-matches first when inventory items are entered.
- Added **All Recipes (MyFridge Off)** toggle + threshold selector (`All + Rank`, `25%+`, `50%+`, `75%+`, `100%`) in the Recipes column, and set **Show All Recipes (Rank by MyFridge)** as the default in **My Fridge/Shelf**.

## 1,000 World Recipes Database (`v33`)
- Expanded the built-in `SEED_RECIPES` database from 103 to **1,000 world dishes** built around common fridge and pantry staples so **MyFridge** meal planning immediately matches against a rich global catalog.

## Favorites Star, Last-Loaded Dish & MyFridge Off by Default (`v33`)
- Added a **☆ Favorite** star button pinned to the upper edge of the screen to toggle favorites on the active dish.
- Added a **Favorites** tab to browse and open saved favorite dishes.
- Starts on the **Block Chart** tab with the last-loaded dish, and keeps **MyFridge** off by default until you fill out the form and click **See What I Can Make**.

## MyFridge Off-Switch Fix (`v33`)
- Added an explicit `myFridgeEnabled` state (always `false` on load even when `localStorage` has saved fridge items).
- Added **Show All Recipes (Turn Off MyFridge)** inside the **My Fridge/Shelf** form and ensured **Clear All** also resets the filter.
