# Virtual Band — Unplugged PWA

This is the installable web-app package for the current Virtual Band songbook prototype.
It uses no paid services, external libraries, or subscriptions.

## Important
A service worker and home-screen installation require the app to be served from an HTTPS website
(or localhost during development). Opening `index.html` directly from the iPhone Files preview
does not install the app and may not enable offline caching.

## Free deployment using GitHub Pages
1. Sign in to GitHub or create a free account.
2. Create a new public repository, for example `virtual-band`.
3. Upload all four files in this folder to the repository's root:
   - `index.html`
   - `manifest.webmanifest`
   - `service-worker.js`
   - `icon.svg`
4. In the repository, open **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. Open the HTTPS address it gives you.

## Install on iPhone or iPad
1. Open the published HTTPS address in Safari.
2. Tap Share.
3. Choose **Add to Home Screen**.
4. Enable **Open as Web App** if that option appears, then tap Add.
5. Launch Virtual Band from the new Home Screen icon.

## Current functions
- Singer profile (male/female and voice classification)
- Expanding setlist
- Acoustic guitar, piano and ukulele selection
- Original key, recommended key and performance/singing key fields
- Guitar capo
- Lyrics and performance notes
- iPad, iPhone and glasses-style display previews
- Previous/next song navigation
- Local setlist storage
- JSON export/import backup
- Offline app shell after first successful online load

## Current limitations
- Data is stored in the browser on that device. Use Export setlist backup to move or protect it.
- This version does not yet calculate vocal keys, transpose chord charts, scroll lyrics hands-free,
  connect to smart glasses, or play backing audio.
- The glasses view is a layout preview, not a connection to a glasses device.
