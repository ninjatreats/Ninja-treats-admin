# Ninja Treats Admin — Installable Web App

## Deploy
Upload the contents of this folder to a static HTTPS host such as GitHub Pages or Netlify. Keep the folder structure intact:
- `index.html`
- `manifest.webmanifest`
- `sw.js`
- `icons/icon-192.png`
- `icons/icon-512.png`

The app must be served over HTTPS (or localhost) for PWA installation and offline caching. Opening `index.html` directly as a file will still let you use the editor, but will not enable installation.

## Install on Android
1. Open the deployed HTTPS website in Chrome on your phone.
2. Open Chrome's three-dot menu.
3. Tap **Install app** or **Add to Home screen**.
4. Confirm. The home-screen icon will be named **Ninja Treats Admin**.

The menu editor stores its working draft in that browser's local storage. Export `menu.json` and update your customer-menu repository to publish changes; this admin app does not directly sync with the live menu.
