# My Money Ledger — repaired PWA

Upload the contents of this folder (not the ZIP itself) to the root of your GitHub Pages repository, replacing the existing files. Required files: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, and `icon-512.png`.

GitHub Pages: repository Settings → Pages → Deploy from a branch → `main` → `/(root)` → Save.

After publishing, open the site in Chrome on Android. To clear the old broken cached version: Chrome → Settings → Site settings → All sites → select your GitHub Pages site → Clear & reset. Then reopen the site while online and use Chrome menu → Add to Home screen / Install app.

Transactions are stored locally in IndexedDB on this device/browser. Export JSON backups regularly. Never commit private JSON/CSV backups to a public repository.
