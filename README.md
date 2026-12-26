# Flashcard PWA — GitHub Pages

## Publish for free
1. Sign in to https://github.com and create a new **Public** repository, e.g. `flashcard`.
2. Unzip this project on your device/computer.
3. Upload the contents directly to the repository root (index.html, app.js, manifest.json, sw.js, icon-192.png, icon-512.png). Do not upload the ZIP alone.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**; select branch `main` and folder `/ (root)`, then Save.
6. Wait for deployment. Your site will be at `https://YOUR-USERNAME.github.io/flashcard/` (replace username and repository name).

## Add to Android home screen
1. Open the published HTTPS address in Chrome.
2. Open the ⋮ menu and tap **Install app** or **Add to Home screen**.
3. Confirm. The Flashcard icon will appear on the home screen.

## Add to iPhone home screen
1. Open the published HTTPS address in Safari.
2. Tap Share → **Add to Home Screen** → Add.

## Offline use
Open the published site while online at least once and allow it to load. The service worker caches the app files; vocabulary is saved locally in the browser. Offline support depends on the browser retaining its cache and local storage.

## Important
GitHub Pages hosts the static app; it does not synchronize vocabulary across devices. Use **Export backup** and **Import data** to move vocabulary between devices.
