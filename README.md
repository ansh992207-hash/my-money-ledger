# My Money Ledger — Personal PWA

## Files
- `index.html`: application
- `manifest.webmanifest`: installable app details
- `sw.js`: offline cache
- `icon-192.png`, `icon-512.png`: home-screen icons

## Publish free with GitHub Pages
1. Sign in to GitHub and create a **public** repository named `my-money-ledger`.
2. Upload all five files from this folder to the repository root (not the ZIP itself).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select branch `main` and folder `/(root)`, then Save.
6. Wait for the Pages URL to appear. It will look like `https://YOUR-USERNAME.github.io/my-money-ledger/`.
7. Open the URL in Chrome on your Android phone and let it load fully.
8. Chrome menu **⋮ → Add to Home screen** or **Install app**. Name it `My Money Ledger`.
9. Launch it from the new icon. While online, open it once so offline files are cached. Then test airplane mode.

## Storage and privacy
Transactions use IndexedDB in the current browser profile on this device. Hosting publishes only the app code, not your transaction data. Export JSON backups regularly. Import replaces current records. Never commit personal JSON/CSV backups to the public repository. Clearing Chrome site data, changing browser profile or uninstalling can remove local records; back up first.

## Accounting logic
- Regular purchases and Party spending are expenses in their purpose category.
- Transfers to/from another account change cash but are not income/expenses.
- Lending reduces cash and creates a receivable; repayment received increases cash and reduces receivable.
- Borrowed cash received increases cash and payable; repayment reduces cash and payable.
- A purchase paid directly by a lender counts as an expense and payable, without reducing cash again.
- Personal savings spending and reimbursement are separate from income/expense totals.
