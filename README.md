# Urban Roti Purchase Register

Daily supplier purchases, summaries, vendor and stock masters. Data is stored in PocketBase on the NAS, not in this repository.

## Publish
1. Upload all files to the root of the repository.
2. Settings > Pages > Deploy from a branch > `main` / `(root)` > Save.
3. Open `https://YOUR-USERNAME.github.io/REPO-NAME/`.

## Files
`index.html` (app), `sw.js` (service worker), `manifest.webmanifest` and icons (phone install). Keep them all in the same folder.

## Requirements
- PocketBase reachable over HTTPS at the address in `NAS` (top of the script in `index.html`).
- Collection `purchase_records` with all five API rules set to `@request.auth.id != ""`.
- `users` Create rule locked to superusers.

Never commit passwords, API keys or database backups.

## Common sign-in
On GitHub Pages this app sends people who are not signed in to the common sign-in page (`PORTAL` at the top of the script in `index.html`). Opened directly from the NAS it keeps its own sign-in page.
