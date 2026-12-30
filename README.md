# squared away — a Fibonacci guide to cooking

A local-first, offline-capable dark-mode recipe wiki and meal-planning app rendered on HTML5 `<canvas>` and hosted as a static site on GitHub Pages (`https://joncobb.github.io/squaredaway/`).

No accounts, no backend servers, and no tracking. Every visitor gets their own private copy stored in their browser's IndexedDB (`SquaredAwayWikiDB`) and `localStorage`.

---

## Features Added Since First Conception (through `v38`)

### 1. 1,000-Recipe World Database
* Expanded from the original baking and classic starters (103 recipes) to **1,000 built-in world dishes** spanning 18 cuisines: **Italian, Mexican, Chinese, Japanese, Korean, Thai, Indian, Mediterranean, Greek, French, German, Polish, Spanish, Moroccan, Middle Eastern, American, Caribbean, and Vietnamese** (plus Baking & Classics).
* Built around common fridge and pantry staples (proteins, vegetables, starches, aromatics, and sauces) so meal planning matches easily against what you already have on hand.
* Every recipe includes structured `origin`, `diet` markers, `kcalPerServing`, `defaultServings`, `tags`, `prep`, `ingredients` (with clean `query` terms), Fibonacci `steps` blocks, and written `directions`.
* **Restore DB** button in the sidebar re-seeds all 1,000 built-in recipes anytime without wiping custom cards with unique IDs.

### 2. Fibonacci Block-Chart Canvas & Training Guide
* Interactive HTML5 `<canvas>` diagram mapping **rows (ingredients)** left-to-right across **5 time-flow columns**: `Col 1 (prep)`, `Col 2 (mix)`, `Col 3 (combine)`, `Col 4 (fold/top)`, and `Col 5 (cook/bake)`.
* Tall blocks span multiple rows to visually show ingredients joining together at each stage.
* **Click-to-zoom** full-screen diagram modal (`Esc` or click anywhere to close), plus **Download PNG** and print-friendly stylesheet (`@media print`).
* Sticky top **Training: How the Block Chart Works** tab toggling a 4-card guide explaining rows, columns, spans, and editing.

### 3. Visual Guided Form, Step-Grid Editor & Raw JSON
* Switch seamlessly between **Guided Form** and **Raw JSON** inside the **Edit Card** tab:
  * **Dish metadata:** Title, ID/slug, origin category (with `+ Custom origin...`), comma-separated tags, kcal/serving, default servings, diet checkboxes, prep steps, and directions.
  * **Ingredient rows:** Add/remove quantity, unit/description, and local search query.
  * **Visual Step-Grid Editor (`#edStepsList`):** Customize Fibonacci canvas blocks by selecting column (`Col 1`–`Col 5`), start row, row span, and label (supports `\n` for line breaks), with a live **Preview on Canvas** button before saving.
  * **Per-card images:** Upload a local JPG/PNG photo (auto-resized to max `480px` JPEG Data URL and saved offline inside IndexedDB and `.zip` backups), link an optional external `photoUrl`, or clear back to the default dish icon.
  * Full **Edit Card**, **Duplicate as New Card**, and permanent **Delete** support.

### 4. Dish Icons & Hero Banner
* Lightweight inline SVG **basic-shape dish icons** for every recipe category (burgers/sandwiches, pizza/flatbread, tacos/wraps, steaming bowls/soups/stews, salads, pasta/noodles, brownies/bread/cookies, fish/seafood, eggs/shakshuka, steaks/cuts/dumplings).
* Shown next to every recipe in the sidebar and scaled up inside the top dish header whenever no custom JPG/PNG photo is attached.

### 5. MyFridge / Shelf Matcher (Off by Default)
* Dedicated **My Fridge/Shelf** tab with a semantic `<form>` for:
  * **In My Fridge:** Protein, Vegetable, and Starch (comma separated).
  * **Toppings & Sauces:** Toppings, sauces, and fats.
  * **On My Shelf (Dry & Baking):** One-tap checkboxes for Sugar, Flour, Baking Powder, Baking Soda, Salt, Black Pepper, Vanilla Extract, Cocoa Powder, Chocolate Chips, and Oats, plus an **Other shelf ingredients** field.
* **Recipes sidebar launcher:** **MyFridge — What Can I Make?** button with a live match badge opening a synced quick-matcher modal.
* **Explicit off-by-default state (`myFridgeEnabled`):** Starts `false` on every load so all 1,000 recipes remain visible until you submit **See What I Can Make**.
* Live sidebar match-percentage pills, **All Recipes (MyFridge Off)** narrowing toggle (`All + Rank`, `25%+`, `50%+`, `75%+`, `100%`), **Show All Recipes (Turn Off MyFridge)** reset button, and **Clear All**.
* Automatically persists fridge/shelf entries in `localStorage` (`squared_away_kitchen`).

### 6. Dynamic Base Ingredients (Master Pantry)
* **Base Ingredients** tab automatically aggregates and normalizes every ingredient across all recipes in the active database.
* Updates live whenever any card is added, edited, duplicated, deleted, or imported.
* Filter by ingredient or recipe name, sort by **Most Used First**, **A – Z**, or **Single-Dish Only**, click any dish chip to open its block chart, or **Copy List** to the clipboard.

### 7. Favorites & Last-Loaded Dish
* Upper-edge **☆ Favorite / ★ Favorite** star button pinned at the top right of the screen to toggle favorites for the active dish.
* Dedicated **Favorites** tab to browse, open, or remove saved dishes.
* Automatically remembers the last-loaded recipe (`squared_away_last_recipe_id`) and opens straight to its **Block Chart** on reload.

### 8. Local Profile, Calorie Scaling & One-Stop Sourcing
* **First-Use Local Profile modal** (reopenable anytime via **Profile** in the top bar) saving optional name, local city/ZIP, preferred one-stop store (**Walmart, Target, Instacart, Kroger, Publix**), default meal calorie goal, and default diet filter in `localStorage`.
* **Calorie-goal scaling bar:** Set a target meal calorie goal (kcal) and estimated kcal/serving, then click **Fit to Goal** to automatically rescale all ingredient quantities and block-chart amounts.
* **One-Stop Shopping banner** inside **Local Sources:** Find your nearest preferred store on Google Maps, jump directly to its search, and copy the full recipe shopping list so all ingredients can be bought from one place—plus per-ingredient links for Maps, Instacart, Target, and Walmart and a **Use GPS** anchor button.

### 9. Full-Screen Responsive Layout & Themes
* Locked `100vh × 100vw` no-scroll desktop app shell with independent sidebar scrolling and tabbed workspace panes (**Block Chart, Favorites, Recipe Steps, Local Sources, Base Ingredients, My Fridge/Shelf, Edit Card**).
* **Tablet (`769px–1024px`):** Compact side-by-side layout.
* **Phone (`≤768px`):** `100dvh` layout with a slide-out **☰ Recipes** drawer, dark backdrop, and horizontally scrollable tab/action bars.
* Four built-in dark themes: **Dark Forest**, **Dark Blueprint**, **Dark Plum**, and **Dark Charcoal**.

### 10. Portable `.zip` Database & Standalone Offline App (`SquaredAway.html`)
* **Export DB (.zip) / Import DB (.zip):** Pure-JS ZIP writer/reader exporting all recipes, theme, calorie goal, and metadata (`database.json` + `meta.json`). Importing populates the local wiki while preserving this device's saved local grocery location.
* **Save Standalone App (SquaredAway):** One-click download of a self-contained `SquaredAway.html` file with your current recipes, theme, location, calorie goal, `bg-kitchen.png`, and `hands-apple.png` embedded as base64 data URLs—runs offline from `file://` on any device.
* **PWA & App Icon:** `manifest.json` configured with `short_name: "SquaredAway"`, and `hands-apple.png` set as the favicon and `apple-touch-icon` (and inlined into exported standalone files).

---

## Deploying to GitHub Pages

1. Unzip the latest release (`squared-away-git-v38.zip`) so all 9 files sit flat at the repository root:
   * `index.html`, `sw.js`, `manifest.json`, `README.md`, `bg-kitchen.png`, `hands-apple.png`, `LICENSE`, `.gitignore`, `.nojekyll`
2. Upload and commit them to the `main` branch of `https://github.com/joncobb/squaredaway`.
3. After GitHub Pages finishes deploying (~1 minute), hard-refresh `https://joncobb.github.io/squaredaway/` (`Ctrl+Shift+R` / `Cmd+Shift+R`) so the `squared-away-v38` Service Worker replaces any older cached version.

## Local Storage & Data Keys
* **IndexedDB:** `SquaredAwayWikiDB` (`recipes` store)
* **`localStorage`:** `squared_away_loc`, `squared_away_pref_store`, `squared_away_theme`, `squared_away_profile`, `squared_away_profile_seen`, `squared_away_kitchen`, `squared_away_favorites`, `squared_away_last_recipe_id`, `squared_away_deleted_ids`

## Version History (Key Milestones)
* `v1–v12`: Core dark-mode Fibonacci `<canvas>` cooking wiki, click-to-zoom, pure-JS `.zip` DB export/import, origin/diet filters, calorie scaling, and initial 103-recipe catalog.
* `v13–v16`: Guided Form editor, visual Fibonacci step-grid editor, and clean `v16` rewrite fixing `#editorOriginSelect` crash + **Restore DB** button.
* `v17–v22`: Sticky **Training** tab, basic-shape SVG dish icons, offline per-card image upload (`imageData`) / `photoUrl`, full-screen no-scroll shell, and responsive phone/tablet layouts.
* `v23–v27`: Dynamic **Base Ingredients** tab, standalone **Save Standalone App (SquaredAway)** (`SquaredAway.html` with `hands-apple.png` icon), and **My Fridge/Shelf** form.
* `v28–v38`: First-use local profile + **One-Stop Shopping** banner, **MyFridge** sidebar launcher, 1,000 world recipes, upper-edge **Favorite** star + **Favorites** tab, last-loaded dish startup, and explicit `myFridgeEnabled` off-by-default fix.

## `v38` Update
- **MyFridge** is strictly optional: on every load, all filters reset to **All Recipes** and `myFridgeEnabled` starts `false` so all 1,000 recipes are always visible by default.

## `v38` Update
- Decoupled the Recipes sidebar from **MyFridge** completely so all recipes in the database are always shown.
- **MyFridge** now acts strictly as a tab/page launcher that opens the **My Fridge/Shelf** matcher form to see what you can make against the database.

## `v38` Update
- Completely removed the `MyFridge (Optional)` button from the Recipes sidebar and its quick modal so the sidebar is strictly for browsing all 1,000 recipes.
- Added a live `Showing X of 1000 recipes` counter right above the sidebar list.
- **My Fridge/Shelf** remains in the main workspace tab bar to match what you have against the database.
- Switched `sw.js` to a **network-first** strategy for HTML pages so new GitHub Pages uploads appear immediately instead of getting stuck on stale cache.

## `v38` Update
- Replaced `dark-mode grid wiki & portable .zip DB` tagline with **A Portable CookBook**.
- Added IndexedDB fallback in `init()` so recipes still load from `SEED_RECIPES` even if IndexedDB is blocked or fails.

## `v38` Update
- Restored **a Fibonacci guide to cooking — A Portable CookBook** in the header and `<title>` while keeping the Fibonacci spiral canvas (`drawSpiral()` / `#spiralCanvas`) intact.
- Confirmed all **1,000 world dish recipes** in `SEED_RECIPES`.
- **My Fridge/Shelf** remains strictly a workspace tab for building a filter against needed ingredients, with no sidebar button or automatic narrowing.
