
# adv — Mobile App (PWA) Pack

This turns your existing website into an installable mobile app (PWA). Users can open it in Chrome (Android) and tap "Add to Home screen" to get an app-like icon and full-screen experience, even offline.

## What's inside
- `index_pwa.html` — your site with PWA hooks
- `manifest.json` — app metadata (name, icons, theme)
- `sw.js` — service worker for offline caching
- `icons/` — app icons in required sizes
- your original files: `index.html`, `style.css`, `script.js`

## How to use
1) **Quick test (local)**  
   - Open `index_pwa.html` directly. Some PWA features (like SW) require HTTPS or localhost.  
   - For a proper test, run a local server (e.g., `python -m http.server`) in this folder and open `http://localhost:8000/index_pwa.html`.

2) **Host online (HTTPS)**  
   - Upload all files to any static host (GitHub Pages, Netlify, Vercel, Firebase).  
   - Open the site on your phone → tap browser menu → **Add to Home screen**. The app name will be **adv**.

3) **Optional: Make `index_pwa.html` your default**  
   - Rename `index_pwa.html` to `index.html` **after** backing up the original.

## Android APK (optional, not included here)
If you want a Play‑Store‑ready APK/AAB, create an Android Studio project with a WebView that loads `index_pwa.html` (local assets) or your hosted URL. I can provide ready-to-paste code.
