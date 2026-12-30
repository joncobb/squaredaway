# squared away — a Fibonacci guide to cooking · A Portable CookBook

Rebuilt cleanly on the working `v22` front-end architecture and expanded with all **1,000 world dish recipes** (`v50`).

## What's Included
* **1,000 World Recipes:** Seeded into IndexedDB (`SquaredAwayWikiDB`) with automatic fallback to `SEED_RECIPES`.
* **Fibonacci Block Chart & Spiral Canvas:** Interactive `<canvas>` diagram, click-to-zoom modal, PNG export, and **Training** guide.
* **Favorites Star & Tab:** Upper-edge **☆ Favorite / ★ Favorite** toggle and a **Favorites** tab.
* **Base Ingredients Tab:** Aggregates all base ingredients across the active database.
* **My Fridge/Shelf Tab:** Optional `<form>` to enter fridge proteins/vegetables/starches, toppings/sauces, and shelf staples to match against the database without ever hiding or narrowing the Recipes sidebar.
* **Save Standalone App (SquaredAway):** Downloads a self-contained `SquaredAway.html` snapshot, alongside **Export DB (.zip)** and **Import DB (.zip)**.

## `v50` Update
- Header and `<title>` simplified to **a Fibonacci guide to cooking**.
- Upgraded typography, contrast, spacing, and added a 3-step decision-flow strip (`1 Pick or Filter → 2 Check Block Chart / Steps → 3 Match Fridge or Shop`) with a one-click **Surprise Me** picker.

## `v50` Update
- Added a **Meal Planner** tab using the **Mifflin-St Jeor** equation (age, gender, weight, height, activity level, and goal) to calculate Basal Metabolic Rate (BMR), Total Daily Energy Expenditure (TDEE), and recommended daily calorie intake.
- Generates a 4-slot daily meal plan (**Breakfast, Lunch, Dinner, Snack**) from the 1,000-recipe database with one-click recipe opening and calorie scaling.

## `v50` Update
- Moved the favorite star (`#favStarBtn`) inline right next to the active recipe title (`#activeTitle`) so clicking it saves/removes the recipe in Favorites.

## `v50` Update
- Added a **15-Day Calendar Export** prompt inside **Meal Planner** for **Google Calendar**, **iPhone/iPad (Apple Calendar)**, and **Windows Calendar / Outlook**.
- Generates standard RFC 5545 `.ics` files (plus a Google Calendar Day 1 quick-add link) containing a stock-up reminder event and 15 daily events with complete scaled recipes (ingredients, prep, directions) and a consolidated on-hand ingredient checklist.

## `v50` Update
- Added **30-day**, **60-day**, and **90-day** calendar export options alongside **15-day** inside **Meal Planner** for Google Calendar, iPhone/iPad (Apple Calendar), and Windows Calendar / Outlook.
- Updated meal plan descriptions and UI notes to clarify that recipes are flexible meals for **any time of the day** (breakfast, lunch, or dinner) to help you stay on goal for your diet.

## `v50` Update
- Added a top-bar **EN / DE** language switch button (`#langToggleBtn`) to toggle the UI between English and German, persisted in `localStorage` (`squared_away_lang`).

## `v50` Update
- Switching to **DE** now translates recipe ingredients, step labels, prep notes, and directions into German and immediately redraws the active Fibonacci block chart, written recipe, and base ingredients list (with automatic English restoration when switching back to **EN**).

## `v50` Update
- Added bidirectional **EN ↔ DE** card snapshots (`recipe.translations.en` and `recipe.translations.de`) so every recipe card—including newly added or edited cards—automatically generates and persists its German or English counterpart on save and on page reload.
- Updated block-diagram rendering and language switching to redraw titles, origins, prep rows, ingredient lines, and step blocks in the selected language.

## `v50` Update
- Expanded the **EN / DE** translator to cover all remaining UI controls, `<option>` dropdowns, `title`/`aria-label` attributes, search placeholders, `<title>`, and bidirectional recipe/block-diagram translations.

## `v50` Update
- Fixed the **German (`DE`) block-diagram translation** by escaping the regex character class in `translatePhraseBidirectional()` and wiring live translation directly into `drawRecipeCard()` so prep rows, ingredients, and step blocks on the `<canvas>` chart always render in German when `DE` is active.

## `v50` Update
- Fixed RFC 5545 line folding (75-byte limit) in `.ics` calendar exports so Google Calendar, Apple Calendar (iPhone/iPad), and Windows Calendar / Outlook import all 15/30/60/90-day meals and on-hand supply checklists without truncation.
- Updated the Day 0 stock-up reminder and copied checklist to use the selected plan length (`plan.length`) and added a direct download link inside the modal preview.
