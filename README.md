# Level Up 66 — free installable web app

## Included
- `index.html`: full app
- `manifest.json`: installable app metadata
- `sw.js`: offline caching service worker
- `icon.svg`: app icon

## Put it online for free
A Progressive Web App needs to be served from HTTPS (or localhost). An HTML file opened directly from Files cannot install the service worker.

### Option A: GitHub Pages
1. Create a free GitHub account if you don't have one.
2. Create a public repository named `level-up-66`.
3. Upload all four files in this folder to the repository root. Rename `level-up-66.html` to `index.html` if needed (the included file is already `index.html`).
4. In the repository, open Settings → Pages.
5. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
6. Wait for the Pages URL to appear.
7. On your iPhone, open that URL in Safari → Share → Add to Home Screen.

### Option B: Netlify Drop
1. Open https://app.netlify.com/drop in a browser.
2. Sign in if prompted.
3. Upload the whole folder (or a ZIP of its contents).
4. Open the HTTPS site URL on your iPhone in Safari → Share → Add to Home Screen.

## Data and privacy
Your progress is stored in local browser storage on your device. Use Progress → Export my data to create a backup. Import backup restores a previous JSON export. There is no account, backend, subscription, or ad service in this version. Data does not automatically sync between devices.

## Notes
- This is an original hobby project inspired by the general idea of gamified self-improvement; it does not copy the linked app's code or branding.
- It is a web app/PWA, not an App Store-published native iOS app.
