# ClassDesk

A lightweight, single-file classroom roster, fee collection, and finance handover tracker built for EC members.

## Features

- **Roster & Items Management**: Create, edit, and delete fee items (with per-item pricing), add students individually, or bulk-import rosters with auto-roll and duplicate detection (plus Undo for the last import).
- **Payment Tracking**: Toggle `Paid` / `Unpaid` status, switch payment methods between `Cash` and `KPay`, filter by status/method, and search by roll number or name.
- **Name & Theme in Settings**: Set the active EC name directly inside the **Name & Theme** card in Settings (shown in Activity and Finance logs) and toggle between Dark and Light themes.
- **Finance & Handover**: Track target, collected, remaining, KPay/Cash breakdowns, collector (EC) summaries, reconciliation checks, and CSV/JSON exports.
- **Room & Cloudflare Sync**: Share room invite links (`#room=CODE`), switch or generate rooms, work offline with `localStorage`, or connect a Cloudflare Worker + token for polling sync.

## Quick Start

1. Open `ClassDesk_v3.html` (or `index.html`) in any modern browser, or serve it with a static web server.
2. Open **Settings** (`gear icon`) to enter your **EC Name** and toggle **Dark/Light** theme, then click **Save**.
3. Add or bulk-import students on the **Roster** tab and start marking payments.

## Cloudflare Sync (Optional)

In **Settings → Cloudflare Sync**:

- **Worker URL**: Your Cloudflare Worker endpoint (e.g. `https://classdesk-sync.example.workers.dev`).
- **Token**: Your `SYNC_TOKEN` sent via `X-Sync-Token`.
- **Poll (sec)**: Polling interval while the tab is visible (default `8`, range `3–120`).

If left blank or set to **Use Local Only**, all data stays in browser `localStorage` per room code.

## Data & Exports

- **Handover CSV**: Per-item summary of pricing, counts, KPay/Cash totals, collected/remaining amounts, and last reconciliation check.
- **Activity CSV**: Timestamped log of EC actions (`Time, EC, Item, Action`).
- **JSON Backup**: Full room state export for backup or migration.
