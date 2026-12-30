# squared away — a Fibonacci guide to cooking · A Portable CookBook

Rebuilt cleanly on the working `v22` front-end architecture and expanded with all **1,000 world dish recipes** (`v42`).

## What's Included
* **1,000 World Recipes:** Seeded into IndexedDB (`SquaredAwayWikiDB`) with automatic fallback to `SEED_RECIPES`.
* **Fibonacci Block Chart & Spiral Canvas:** Interactive `<canvas>` diagram, click-to-zoom modal, PNG export, and **Training** guide.
* **Favorites Star & Tab:** Upper-edge **☆ Favorite / ★ Favorite** toggle and a **Favorites** tab.
* **Base Ingredients Tab:** Aggregates all base ingredients across the active database.
* **My Fridge/Shelf Tab:** Optional `<form>` to enter fridge proteins/vegetables/starches, toppings/sauces, and shelf staples to match against the database without ever hiding or narrowing the Recipes sidebar.
* **Save Standalone App (SquaredAway):** Downloads a self-contained `SquaredAway.html` snapshot, alongside **Export DB (.zip)** and **Import DB (.zip)**.

## `v42` Update
- Header and `<title>` simplified to **a Fibonacci guide to cooking**.
- Upgraded typography, contrast, spacing, and added a 3-step decision-flow strip (`1 Pick or Filter → 2 Check Block Chart / Steps → 3 Match Fridge or Shop`) with a one-click **Surprise Me** picker.

## `v42` Update
- Added a **Meal Planner** tab using the **Mifflin-St Jeor** equation (age, gender, weight, height, activity level, and goal) to calculate Basal Metabolic Rate (BMR), Total Daily Energy Expenditure (TDEE), and recommended daily calorie intake.
- Generates a 4-slot daily meal plan (**Breakfast, Lunch, Dinner, Snack**) from the 1,000-recipe database with one-click recipe opening and calorie scaling.

## `v42` Update
- Moved the favorite star (`#favStarBtn`) inline right next to the active recipe title (`#activeTitle`) so clicking it saves/removes the recipe in Favorites.
