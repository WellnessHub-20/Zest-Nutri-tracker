# Zest for Health Hub: nutrition tracker (prototype)

A clickable prototype of the personal nutrition tracker. It is one static file (`index.html`) with no build step and no outside requests. Data is sample data and resets when the page reloads.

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

## What this is not
This is a prototype. It has no accounts, payments or saved data. The nutrition numbers are samples, not values from the Canadian Nutrient File. It is not medical advice.
