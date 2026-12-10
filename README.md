# Zest for Health Hub: nutrition tracker (prototype)

A personal wellness and healthy-baking tracker. It is one static file (`index.html`) with no build step and no server. Your data is saved in your own browser (see "Saving your data" below).

## Put it online with GitHub Pages
1. Create a new repository on GitHub (for example `zest-tracker`). On the Free plan, GitHub Pages needs a **public** repository, so anyone can read this code. Do not add passwords or API keys.
2. Upload `index.html`, `.nojekyll` and `README.md` to the repository root.
3. In the repository, go to **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. After a minute or two the site appears at `https://YOUR-USER-NAME.github.io/zest-tracker/`.

## Use your own address (optional)
1. In **Settings > Pages**, enter a custom domain such as `tracker.zestforhealth.ca`.
2. At your domain provider, add a `CNAME` record for `tracker` that points to `YOUR-USER-NAME.github.io`.
3. Wait for DNS to update, then tick **Enforce HTTPS**.

GitHub's documentation covers the current steps: https://docs.github.com/en/pages

## Change the look
All colours, fonts and corner sizes are in one block at the top of the `<style>` section, between the lines marked `THEME`:
The values come from the zestforhealth.ca theme:
- Colours: `--brand` teal #3fc8a8 (buttons, active tab), `--deep` #084d49 (links and outlines), `--accent` amber #a55e00 (highlights), `--ink` #073231 (text), `--bg1`/`--bg2` (page gradient), `--surf` (cards).
- Font: Playfair Display, loaded from Google Fonts, with Georgia as the fallback. `--font` sets the body text and `--font-data` sets tables and form boxes. If tables feel hard to read, set `--font-data` to a plainer font such as `system-ui, sans-serif`.
- Corners: `--r` (cards), `--r-sm` (inputs), `--r-pill` (buttons and tags).
- Logo: the header image is loaded from your website builder's address. If that address ever changes, save the logo file into the repository and update the two `src`/`href` lines that point to it.

## What is inside
- **Today:** a Nutrition Reads hub. It shows one featured read a day from the Wellness Blog, topic chips (Balanced Snacking, Nutrition Labels, Meal Timing, Everyday Baking & Ingredients), a "Fresh picks" strip, light links into Recipes, Foods and Allergens, and a short list of places to explore on zestforhealth.ca.
- **Recipes:** build, edit, scale, print, import and download recipes. Allergens and diet tags come from the ingredients.
- **Foods:** add, edit and delete your own foods with allergens and nutrition per 100 g.
- **Adjust:** swap or change ingredients and see what shifts.
- **Settings:** weight unit, download a backup, restore from a backup, start fresh.

## Adding new blog posts to the Today hub
Open `index.html` and find the block marked `YOUR ARTICLES`. Copy one article entry, paste it at the top, and change the title, link (`u`), date (`d`), category (`k`), topics, summary (`s`), image and image description. Optional: `mins` (reading time, for example `"4"`) and `take` (a longer takeaway shown on the featured card). Topic names must match the chips exactly. Save the file and upload it to GitHub again.

## Saving your data
Everything is saved in the browser on the device you use. It does not sync between devices and it is lost if you clear your browser data, so use **Settings > Download backup** regularly. **Restore from backup** puts everything back.

## Importing a recipe
On **Recipes**, choose **Import recipe**, then pick a file or paste the recipe.
- Works with plain text lines such as `300 g whole wheat flour`, CSV files (an ingredient column and a grams column), and recipe files downloaded from this app (**Download recipe**).
- Each line is matched to a food in your list. Check the preview, fix anything marked, and choose **Create recipe**.
- Amounts in cups, spoons or millilitres are marked **Needs grams**, because the weight depends on the ingredient.
- Excel (.xlsx), Word, PDF and photo files cannot be read. Save a spreadsheet as CSV, or copy the ingredient list and paste it.

## Parked (hidden, still in the file)
The movement, strength, water and sleep trackers, the reorder sheet (now in the costing wireframe), the calorie and macro food diary, the daily targets, pricing and costing, package labels, and the sign-up and subscription screens.

## What this is not
It has no accounts or payments. The sample nutrition numbers are examples, not values from the Canadian Nutrient File. It is not medical advice.
