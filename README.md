# squared away — a Fibonacci guide to cooking

A local-first, dark-mode recipe wiki that draws architectural grid-flow recipe cards on HTML5 `<canvas>`, paired with a full written recipe below every diagram.

## What's Included
- `index.html` — Dark-mode Canvas Fibonacci grid wiki with spelled-out recipes below the diagram, IndexedDB persistence, `.zip` database export/import, and local ingredient sourcing links.
- `bg-kitchen.png` — Cozy dark-mode bakery & kitchen food wallpaper pattern.
- `hands-apple.png` — Top-bar graphic of hands holding a fresh red apple.
- `manifest.json` — PWA install metadata.
- `sw.js` — Offline service worker (`squared-away-v15`).

## Quick Start
1. Unzip the `squared-away` folder.
2. Open `index.html` directly, or serve the folder locally (`python3 -m http.server 8080`) to enable offline PWA installation on phones and tablets.

## Included Cuisines & Diet Categories (103 Recipes)
- **Baking & Classics:** Espresso Brownies, Classic Chocolate Chip Cookies, Banana Bread
- **American:** Classic Cheeseburger, Baked Mac and Cheese
- **Chinese:** Kung Pao Chicken, Classic Fried Rice
- **Indian:** Butter Chicken, Chana Masala
- **Mexican:** Carne Asada Tacos, Classic Guacamole
- **German:** Classic Schnitzel, Warm German Potato Salad
- **Italian:** Spaghetti alla Carbonara, Margherita Pizza
- **French:** Boeuf Bourguignon, French Onion Soup
- **Russian:** Beef Stroganoff, Classic Beet Borscht
- **Polish:** Potato & Cheese Pierogi, Polish Hunter's Stew (Bigos)
- **Swedish:** Swedish Meatballs (Köttbullar), Gravlax Dill Sauce & Crisp Toast

## Calorie & Serving Goal Adjustment
- Set your **Meal goal (kcal)** (defaults to 650 kcal) and **Est. kcal / serving**, then click **Fit to Goal** to rescale ingredients, the `<canvas>` diagram, and the written instructions automatically.

## Dish Origin Categories
- The sidebar groups all recipes by **origin category** (Baking & Classics, American, Chinese, Indian, Mexican, German, Italian, French, Russian, Polish, Swedish, plus any custom origins you add).
- Use the **Origin dropdown** in the sidebar to filter, or pick/add an origin category in the **Wiki Editor** when creating or editing a card.

## Local Ingredient Locator on Import
- Importing a `.zip` database from someone else **preserves your own saved city, state, ZIP, or GPS coordinates** so ingredient sourcing links always search locally to your device rather than the exporter's location.

## Search by Dish Origin
- Use the **Search by origin** box in the sidebar to type any cuisine/origin (including custom imported ones), tap the quick-filter chips, or pick from the dropdown.

## Editing & Deleting Any Card
- Click **Edit Card** in the toolbar (or **+ New Card** in the sidebar) to open and focus the Wiki Editor for the active or new card.
- Click **Delete** to remove any card—custom or built-in, even the last remaining card. Deleted built-in cards stay deleted across reloads.

## Diet Characteristic Markers (80 Added Dishes)
- Every recipe now includes a `diet` array of markers (e.g., `vegan`, `vegetarian`, `lacto-ovo-vegetarian`, `pescatarian`, `omnivore`, `high-protein`, `low-carb`, `gluten-free`, `whole-food`, `raw-vegan`, `carnivore`, `flexitarian`).
- Added **10 dishes per category** across Vegan, Vegetarian, Pescatarian, Omnivore, High-Protein, Low-Carb / Keto, Gluten-Free, and Whole-Food / Mediterranean.
- Filter the sidebar with the **All Diets** dropdown or click any diet badge under a recipe title.

## Guided Form & JSON Wiki Editor
- Edit any card's title, origin category (or custom origin), tags, diet checkboxes, calories/servings, prep, directions, and ingredient rows directly in **Guided Form**, or switch to **Raw JSON**.
- Use **Duplicate as New Card** to fork any recipe into a new editable card.

## Visual Step-Grid Editor
- Inside **Guided Form**, add, edit, or remove Fibonacci canvas blocks using column (`Col 1`–`Col 5`), start row, row span, and label fields (use `\n` for line breaks), and click **Preview on Canvas** before saving.

## Database Recovery (`v15`)
- Added a **Restore DB** button next to **+ New Card** in the sidebar to re-seed all 103 built-in recipes into IndexedDB anytime (clearing any stuck deleted-ID filters without wiping custom cards).
