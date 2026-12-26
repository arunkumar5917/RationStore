# Ration Store Stock Management System

A responsive, browser-based inventory management app for ration shops. It uses plain HTML, CSS and JavaScript, with browser `localStorage` for persistent data on the current device/browser.

## Run (with SQLite Backend)

```bash
python3 server.py
```

Then open **http://127.0.0.1:8000/** in your browser. All data for all 5 stores, items, transactions, and closed-month history is saved permanently to `data/ration_store.db` (SQLite, no extra packages required).

### API endpoints

- `GET /api/health` — database health and row counts
- `GET /api/data` — fetch all 5 stores, items, transactions, and closed-month history
- `PUT /api/data` — atomically save all data to SQLite
- `PATCH /api/active-store` — persist the selected store
- `GET /api/backup` — download full JSON backup directly from SQLite

*(Opening `index.html` directly still works offline using browser `localStorage`.)*

## Android app

- **Ready-to-install APK:** `downloads/ration-store.apk` (also downloadable from `/download.html` or `http://<computer-ip>:8000/downloads/ration-store.apk`). Copy it to the phone and tap to install. Enable "Install unknown apps" for the file manager/browser if Android asks.
- The app runs fully offline with all 5 stores bundled inside, or connect it to this server via **⋮ → Server URL** (`http://<computer-ip>:8000`).
- `downloads/ration-store-android-project.zip` is the Android Studio **source project** — it is not installable on a phone.

## Features

- Stock IN and OUT with item, supplier/beneficiary, quantity, unit, rate, calculated total, date/time and invoice/receipt reference.
- Automatic balance calculation and prevention of stock issues beyond available balance.
- Edit and delete transactions with confirmation; reports and balances recalculate automatically.
- Dashboard totals, low-stock alerts and recent activity.
- Date and item filters, item-wise stock/value report, Excel-compatible CSV export.
- Print report or choose **Save as PDF** in the browser print dialog.
- JSON backup export and restore.
- Responsive desktop and mobile layout.

## Data structure

`localStorage` key: `rationShopData_v1`

```json
{
  "items": [
    {"id":"unique-id","name":"Rice","unit":"kg","opening":100,"low":10}
  ],
  "transactions": [
    {
      "id":"unique-id","type":"IN","itemId":"unique-id",
      "itemName":"Rice","unit":"kg","party":"Supplier",
      "qty":50,"rate":42,"total":2100,
      "date":"2026-12-26T09:00","ref":"INV-001"
    }
  ]
}
```

For `type`, use `IN` for receipts and `OUT` for issues. Stock balance is calculated as opening stock + all IN quantities − all OUT quantities. Transaction totals are quantity × rate.

## Important notes

- Data is stored locally in the browser profile on this device. It is not automatically synchronized between devices or users. Export backups regularly.
- CSV files open in Excel and other spreadsheet applications. PDF output is generated through the browser's print dialog.
- This is a standalone starter system, not a multi-user or legally certified government ration/PDS integration. For deployment across multiple shop computers, add a secure backend, authentication, database backups and audit logging.
- Opening stock is locked after an item is created to preserve historical balance integrity. Correct opening stock before recording transactions, or use a separate adjustment transaction feature in a future extension.
