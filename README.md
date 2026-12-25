# PIGSKIN — Football with Dice (Offline Android PWA)

This folder is a **100% offline-ready Progressive Web App (PWA)** with zero external dependencies. It includes:
- Full play-by-play engine, live field SVG, tick monitor, down & distance tracker, and box score
- All **32 NFL teams** (2026 Week 15 bell-curve balanced traits) + 2 rulebook sample clubs
- Unified Play Call dropdown in both **Auto-Roll** and **Physical Dice** modes
- Solid white dropdown menus and modals
- Checkbox player/unit trait editor with **Clear all**, **Show all trait effects**, and **↺ Defaults**
- Built-in **Light / Dark theme toggle**, Android **Install App** button, and **one-tap update banner**
- Direct link to the **[Full 12-Page Rulebook (PDF)](./PIGSKIN_Football_with_Dice.pdf)** inside the **Quick Rules** tab

## Quick Links
- **Live Android App:** https://kdcogar.github.io/pigskin-football-dice/
- **Full Rulebook (PDF):** https://kdcogar.github.io/pigskin-football-dice/PIGSKIN_Football_with_Dice.pdf

---

## 1. Host It Online (Free HTTPS — Required for PWA Install)

Pick any free option:

### Easiest: **Netlify Drop**
1. Go to `https://app.netlify.com/drop`.
2. Drag and drop the **`pigskin-pwa` folder** (unzipped) onto the page.
3. Netlify gives you a free HTTPS URL (e.g., `https://random-name.netlify.app`) you can bookmark or share with your son.

### Best for Frequent Tweaks: **GitHub Pages**
1. Create a free GitHub repository and upload the contents of `pigskin-pwa/` (`index.html`, `styles.css`, `manifest.json`, `sw.js`, `icons/`).
2. Open **Settings → Pages → Build and deployment → Source: Deploy from a branch (`main` / root)**.
3. GitHub gives you a permanent HTTPS URL (e.g., `https://yourname.github.io/pigskin/`).

### Alternative: **Cloudflare Pages**
Upload the `pigskin-pwa/` folder directly in the Cloudflare Pages dashboard (free HTTPS, fast global CDN).

---

## 2. Install on Android

1. Open your HTTPS link in **Chrome on Android**.
2. Tap **Install App** in the top bar (or open Chrome's **⋮ Menu → Install app / Add to Home screen**).
3. Launch **PIGSKIN** from your home screen — it opens full-screen, works **completely offline**, and keeps saved games and custom teams on the device.

---

## 3. Making Tweaks & Updates Later

**Yes — updating is super easy and does NOT erase saved games or custom teams** (those live in `localStorage`, separate from the app cache).

1. Edit `index.html` or `styles.css` (or replace them with an updated copy).
2. **Important:** Open `sw.js` and bump the version on line 3:
   ```js
   const CACHE_NAME = "pigskin-pwa-v1"; // change to "pigskin-pwa-v2", "v3", etc.
   ```
3. Re-upload the folder to Netlify Drop / Cloudflare Pages, or push to your GitHub Pages branch.
4. Next time you or your son open PIGSKIN while connected to Wi-Fi/data, a dark banner appears at the bottom:
   **`Update available for PIGSKIN — [Reload]`**
   Tap **Reload** and you're instantly on the new version.

---

## Backups
- **Saved Custom Teams (`Save Preset`)** and in-progress games stay on each phone's browser storage.
- Use **Export JSON** on the **Teams & Traits** tab to back up any custom team or share it between devices via **Import Team JSON**.
