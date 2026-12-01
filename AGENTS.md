# ShopLedger

## Stack
- Node.js, CommonJS, Express 4, and body-parser; `server.js` serves static files from `public/` and mounts API routers.
- Browser client: HTML, CSS, and JavaScript in `public/`.
- Persistence: `lib/store.js` reads and writes `data/db.json` as JSON.
- Configuration: `config.js` contains the port, shop details, tax settings, inventory settings, and coupons.

## Module map
### routes/
- `routes/customers.js` — customer/settlement listing and Khata settlement endpoint.
- `routes/orders.js` — order listing, lookup, creation, and cancellation endpoints.
- `routes/products.js` — product listing and active coupon endpoint.
- `routes/reports.js` — dashboard, GST reconciliation, pricing preview, and admin export endpoints.
### lib/
- `lib/coupons.js` — coupon normalization, lookup, validation, discount calculation, and active listing.
- `lib/dates.js` — current date, normalized date keys, and fiscal year calculation.
- `lib/inventory.js` — product lookup, sellable stock, stock checks, stock updates, and summary.
- `lib/invoice.js` — invoice figure calculation and printable HTML rendering.
- `lib/ledger.js` — customer lookup/listing, Khata order debit/reversal, and settlement recording.
- `lib/orders.js` — order add/get/cancel/list operations.
- `lib/pricing.js` — subtotal, coupon discount, and checkout totals with line GST breakdowns.
- `lib/reports.js` — dashboard summary and invoice-versus-ledger GST reconciliation.
- `lib/store.js` — JSON database read/write and audit log append.
- `lib/tax.js` — item GST rate/slab lookup and CGST/SGST split.

## Commands
- Start the app: `npm start` (runs `node server.js`).
- Run tests: `node --test` (the package's current `npm test` script is a placeholder that exits with an error).

## Rules
1. Write characterization tests before changing behaviour.
2. Change only the module(s) the ticket is about.
3. Tests never read or write `data/db.json`; they use in-memory data.
4. Add no dependencies.
5. Make the smallest fix that works.

## Current ticket
- Invoice total and GST breakdown do not match what the customer was billed.
- Allowed files: `lib/invoice.js` (`lib/tax.js` only if truly needed).
- Checkout totals are computed in `lib/pricing.js`; `lib/tax.js` resolves HSN rates for checkout. `lib/invoice.js` currently recalculates invoice figures separately.
