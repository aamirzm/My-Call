# My Call

A mobile-first night-out planning, alcohol tracking and reflection web app. No framework, account, backend or paid API is needed.

## Publish on GitHub Pages

1. Create a repository named `my-call` on GitHub. A public repository works on GitHub Free.
2. Upload the contents of this folder (not the containing folder or ZIP) to the root of the repository and commit to `main`.
3. Open Settings → Pages. Under Build and deployment, choose **Deploy from a branch**, **main**, and **/ (root)**. Save.
4. When Pages has deployed, open `https://YOUR-USERNAME.github.io/my-call/` (substitute your actual username and repository name). GitHub displays the published URL in Settings → Pages.
5. On iPhone, open the website in Safari, tap Share, and choose Add to Home Screen. On Android, open in Chrome and look for Install app or Add to Home screen. The exact menu varies by device.

Official setup: https://docs.github.com/en/pages/quickstart

## Files

- `index.html` — layout and accessibility markup.
- `style.css` — mobile-responsive theme.
- `app.js` — plans, timers, tracking, checklists, history, local storage and export.
- `manifest.webmanifest` — app name, icons and install settings.
- `sw.js` — offline app-shell cache; bump CACHE version when changing assets.
- `icon-192.png`, `icon-512.png` — home-screen icons.
- `.nojekyll` — optional empty file disabling Jekyll processing.

## Local testing

Run `python3 -m http.server 8000` from this directory, then open `http://localhost:8000`. No npm install or build required. A service worker requires HTTPS or localhost. Offline loading is available after a successful initial online visit and cache installation. Reload after deployment; close all old tabs if the service worker update is waiting.

## Privacy and safety

GitHub Pages serves a public website. The app does not send your drink logs or reflections to a server; they are stored locally in the current browser, not encrypted by the app, and may be cleared or lost. Never commit exported JSON, personal notes or private information to the repository. A different origin, browser or device will have separate data. Export is a readable JSON backup, not an import or synchronization feature.

The app's reminders are on-screen and may vibrate on supported devices while active. They are not reliable background alarms, even after installation. Use your phone's Clock app for cutoff and departure reminders. Drink counts are self-reported standard drinks, not estimates of sobriety or safety. This app does not provide a medical diagnosis or treatment. If someone shows signs of alcohol poisoning, call emergency services.
