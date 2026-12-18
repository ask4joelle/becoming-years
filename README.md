# The Becoming Years — iPhone planner app

## Included
- Installable Progressive Web App (PWA)
- Dashboard, daily tasks/check-in, calendar notes, goals, savings tracker, money priorities, family plans
- Offline shell after first load
- JSON export/import backup

## Important privacy and sharing notes
This starter version stores entries in the browser on the device using local storage. Sharing the hosted app URL lets others install their own copy, but it does NOT synchronize entries between people or devices. Do not enter highly sensitive information. For shared live family planning, add an authenticated cloud database before using it that way.

## Publish it (free option: GitHub Pages)
1. On a computer, sign in to GitHub and create a new public repository named `becoming-years`.
2. Unzip this folder. Upload **all five files** (`index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`) to the repository's root.
3. In the repository, open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. Your URL will look like `https://YOUR-USERNAME.github.io/becoming-years/`.
6. Open that URL in Safari on your iPhone. Tap Share → Add to Home Screen → Add.
7. Share the same URL with family. They can install their own copy.

## Updating
Edit and upload the changed files to the same repository. The service worker cache may take a refresh/reopen to update. Increment the cache name in `sw.js` when releasing a major update.

## iPhone install checklist
- Use Safari (not an in-app browser).
- The site must be served over HTTPS.
- Tap the Share icon → Add to Home Screen.
- Enable “Open as Web App” if that option appears.
