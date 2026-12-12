# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Browser-based Point of Sale (POS) system for a pizza shop. Built with vanilla JavaScript (ES6 modules), HTML5, and CSS3 — no frameworks, no bundler, no build step. Offline-first PWA; order data persists in LocalStorage with optional cloud backup to Firebase.

## Running & Tooling

There is **no build, lint, or test setup** (no `package.json`). Source files are served as-is.

- **Run locally:** must be served over HTTP — ES modules and the service worker do not work from `file://`. From the repo root:
  ```
  python3 -m http.server 8000      # then open http://localhost:8000
  ```
- **Deploy:** GitHub Pages. All asset paths in `service-worker.js` and HTML are **relative** (`./…`) for this reason — keep them relative.
- **Generate a sales report** (`tools/`, Python via `uv`):
  ```
  cd tools && uv run python generate_report.py ../backups/<file.json>
  ```
  Reads a backup dump (`{ orders: [...], orderCounter: N }`) and emits a self-contained, print-to-PDF HTML financial statement. Supports `--from`/`--to YYYY-MM-DD` and `-o output.html`.

## Project Structure

```
pizza-shop/
  ├── index.html              → Main UI shell; all screens (take-order, ongoing, history, settings, analytics, achievements) + inline SW registration
  ├── main.js                 → App orchestrator (menu loading, screen routing, order form, settings/backup actions, render coordination)
  ├── style.css               → All styles (mobile-first, CSS variables)
  ├── service-worker.js       → PWA caching (cache-first assets, network-first menu.json)
  ├── manifest.json           → PWA manifest
  ├── backup.html             → Standalone Backup Manager page (load/download cloud backups by UID)
  │
  ├── js/
  │   ├── firebase.js         → Firebase config + anonymous auth + Cloud Storage backup
  │   ├── analytics.js        → Metrics + pie/bar chart generation
  │   ├── achievements.js     → Achievement definitions + progress tracking (gamification)
  │   ├── orderList.js        → Order/history rendering, popups, pagination
  │   ├── addItemsPopup.js    → "Add items to existing order" popup
  │   ├── backup-page.js      → Logic for backup.html
  │   ├── core/               → EventBus.js (singleton pub/sub), EventTypes.js (order:* constants)
  │   ├── models/Order.js     → Order data model (factory, (de)serialize, status helpers)
  │   ├── repositories/       → OrderRepository.js (abstract), LocalStorageOrderRepository.js
  │   └── services/OrderService.js → Business logic (CRUD, status, item ops, queries)
  │
  ├── data/menu.json          → Menu catalog (categories: pizza, quesadilla)
  ├── tools/generate_report.py → Backup → HTML report (run via uv)
  └── images/                 → icons/, pizza/, quesadilla/
```

## Architecture

**Layering:** `main.js` (UI) → `OrderService` (logic) → `OrderRepository` (storage). `OrderService` is constructed with an injected repository, so the storage backend is swappable; `LocalStorageOrderRepository` is the only implementation today.

**Event flow:** every mutation in `OrderService` emits an event on the `EventBus` singleton (`order:created`, `order:served`, `order:paid`, `order:completed`, etc. — see `js/core/EventTypes.js`). UI re-renders are driven by subscribing to these events, not by return values. `EventBus.emit` is async and awaits all handlers.

**Data flow:** User Action → main.js → OrderService → Repository → LocalStorage → EventBus → listeners re-render UI.

### Conventions and gotchas (read before editing)

- **Order status is derived, not stored as a single field.** An order is *completed* only when `served && paid`; *ongoing* otherwise. `getOrders()` returns ongoing, `getServedOrders()` returns completed (reversed). Don't add a separate `status` field — use the `served`/`paid` flags and `Order.isCompleted()`/`isOngoing()`.
- **`OrderService` reaches into the repository directly** for status/item updates: it mutates objects from `repository.orders` in place and calls `repository._saveToStorage()`. Follow this existing pattern rather than introducing new repository methods piecemeal.
- **LocalStorage keys are string literals duplicated across files.** Orders live under `pizzaShopOrders` (shape `{ orders, orderCounter }`), defined independently in both `LocalStorageOrderRepository.js` (`STORAGE_KEY`) and `firebase.js` (`ORDERS_KEY`) — keep them identical. Other keys: `pizzaShopLayoutColumns`, `pizzaShopOrdersFilter`, `pizzaShopBackupUid`, `pizzaShopLastBackup`.
- **Service worker caching is manual.** When you add/rename a JS module, image, or other static asset, add it to `STATIC_ASSETS` in `service-worker.js` **and** bump `CACHE_VERSION` (currently `v13`) — otherwise offline clients keep serving stale files. The list is currently not exhaustive (e.g. `achievements.js`, `addItemsPopup.js` are not pre-cached); add what you touch.
- **Firebase is loaded via CDN compat scripts** in `index.html` (global `firebase` object), not npm. `firebase.js` reads the global. Backups are written to Cloud Storage at `backups/{uid}/{timestamp}.json` using anonymous auth — this replaced single-document Firestore backups, which hit the 1MB/doc limit. `firebase.service_account.json` and `.env` are git-ignored.
- **`orderSource`** is `"pizza-shop"` (default), `"steak-shop"`, or `"grab"`; it drives the order-list filter buttons.
- **Prices are integers in Thai Baht (฿)**, summed across items via `parseInt`. There are no decimals.

## UI Conventions

- Mobile-first, but primarily used on a large POS screen or tablet.
- Touch-friendly: prefer selection (buttons, cards) over typing.
- Use CSS variables for color/spacing; orange primary is `#D35400`.
- Clear hierarchy with cards, modals, tabs; icons (SVG/emoji) for visual cues.

## Future Plans

- Firestore (or similar) live storage for multi-device sync + accounts.
- Refactor toward a component-based architecture using native Web Components.
- Expanded PWA features (push notifications).
