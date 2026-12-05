# shop-app (mobile PWA) - v3.0.2

Live: https://ahmed0galal.github.io/shop-app/
Repo: ahmed0galal/shop-app, branch main, (APP_VER 3.0.2, service worker cache shop-v17).

Files
- index.html: the whole app (UI, logic, SQLite via sql.js, Arabic RTL). Single file.
- sw.js: service worker (network-first pages, offline cache, update bar).
- manifest.webmanifest: PWA install info.
- Not attached (unchanged, in repo): sql-wasm.js, sql-wasm.wasm, icons.

Data rules
- Data stays on the phone (browser storage). Migrations are additive only.
- Backup: share or download a file from the app.

Changes by version (newest first)
- 3.0.2: app name is now Veto (title, header, manifest) and new hanger-with-V icon on a teal badge.
- 3.0.0: new look. Big sell button, big touch targets, clearer home (today sales, 4 big jobs, alerts for customer balances / low stock / no backup), bigger Arabic text, stronger contrast, sticky "complete sale" bar, discount/seller folded away. Logic and data unchanged.
- 2.2.4: share-backup falls back to download when the phone denies sharing; all errors in Arabic.
- 2.2.3: reliable update path (network-first page, update bar).
- 2.2.2: live camera barcode scanner; fixed grayscale decode.
- 2.2.1: fixed raw HTML text showing in lists.
- 2.2.0: base of this series.
- 2.1.5: in-app dialogs instead of prompt/confirm, purchase form fix, suggestions, bidi text.
- 2.1.4: phone optional, returns button fix, backup warning, date format, error bar dismiss.
- 2.1.3: customer phone optional.
- 2.1.2: settings/import PIN gate, damaged-record salvage.
- 2.1.1: hardening and extras.
- 2.1.0: keyboard, home page, desktop parity.
- 2.0: full parity with desktop v19.
Note: PIN restrictions do nothing until a manager PIN is set.
