# Ladder Leap — Install on Android & iPhone

This folder is a complete **Progressive Web App (PWA)** package for **Ladder Leap** (starring Milo the Mouse).

## Included Files
- `index.html` — Self-contained game with iOS & Android standalone meta tags and offline Service Worker registration
- `manifest.webmanifest` — App name, portrait orientation, theme colors, and icon manifest
- `sw.js` — Offline-first Service Worker for instant loading after install
- `icons/icon-192.png` & `icons/icon-512.png` — Android home screen & splash icons
- `icons/apple-touch-icon-180.png` — iPhone / iPad home screen icon

## Step 1: Host the folder over HTTPS
Browsers require HTTPS to install a PWA. Upload the contents of this folder to any free static host:
- **Netlify Drop**: Drag and drop this folder onto https://app.netlify.com/drop
- **GitHub Pages / Vercel / Cloudflare Pages**: Deploy this folder as a static site

## Step 2: Install on your phone
- **Android (Chrome)**: Open your hosted URL, tap the **⋮ menu** (or the install banner), and choose **Install app** or **Add to Home screen**.
- **iPhone (Safari)**: Open your hosted URL in **Safari**, tap the **Share** button (`□↑`), and choose **Add to Home Screen**.
