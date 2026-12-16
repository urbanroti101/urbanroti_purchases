# Urban Roti Purchase Register

Daily supplier purchases, vendor and stock masters, and purchase summaries.
Data is stored in PocketBase, not in this repository.

## Files
- `index.html` – the app
- `manifest.json`, `icon.png` – home screen icon

## Publish with GitHub Pages
1. Upload all files to the root of the repository.
2. Settings > Pages > Source: Deploy from a branch > `main` / `(root)` > Save.
3. Open `https://<username>.github.io/<repository>/`.

## Server
- On `github.io` the app connects to `https://urbanroti.synology.me:8443` (see `PB_URL` in `index.html`).
- When served from PocketBase's `pb_public`, it uses the same server.
- PocketBase needs a `purchase_records` collection (`key`: text, unique; `data`: JSON) with all API rules set to `@request.auth.id != ""`.

Never commit passwords, API keys or database backups.
