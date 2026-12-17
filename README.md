<p align="center">
  <img src="screenshots/icon.png" alt="BoxFit 3D" width="80" />
</p>

<h1 align="center">BoxFit 3D</h1>

<p align="center">
  3D cartonization and EU PPWR fleet optimizer for e-commerce warehouses and 3PL fulfillment centers.
</p>

> **Showcase repository.** Source code, datasets, and private development history are not published.

## Why it exists

Packers usually pick a carton by eye. The result is oversized boxes, dimensional (DIM) weight surcharges from carriers, wasted cardboard, and parcels that are mostly air. From 2030 the EU Packaging and Packaging Waste Regulation (Regulation (EU) 2025/40) caps the empty space in e-commerce packaging at 50%, so a habit that used to cost money now also becomes a compliance problem.

BoxFit 3D moves that decision from the packer to a deterministic engine. For every order it computes a physically valid 3D layout, chooses the cheapest compliant carton, shows the packer how to load it step by step, and logs the shipment in an auditable compliance register. A fleet audit replays historical orders to show which carton sizes the warehouse is missing and which ones it never uses.

The project was built as a team hackathon entry. It runs fully locally, without external AI services, cloud databases, or third-party scripts.

## Preview

Every preview below uses demo data and public sample orders, and carries an embedded diagonal watermark. Images are published for portfolio review only and may not be copied, cropped, redistributed, or reused without written permission.

<p align="center">
  <img src="screenshots/desktop-fleet-audit-dark.png" alt="Fleet audit with projected savings, PPWR fail rate and a recommended new carton size" width="860" />
</p>

<p align="center">
  <img src="screenshots/desktop-pack-station-dark.png" alt="Pack station with the 3D loading view, Article 24 workflow and manual versus BoxFit comparison" width="860" />
</p>

<p align="center">
  <img src="screenshots/mobile-scanner.png" alt="Handheld scanner start screen with QR scanning and scenario shortcuts" width="200" />
  &nbsp;&nbsp;
  <img src="screenshots/mobile-tight-fit-3d.png" alt="Handheld step-by-step 3D packing guide" width="200" />
  &nbsp;&nbsp;
  <img src="screenshots/mobile-fast-pick.png" alt="Handheld fast pick screen with the shelf location" width="200" />
  &nbsp;&nbsp;
  <img src="screenshots/mobile-ppwr-violation.png" alt="Handheld PPWR violation with cost of the wrong carton and a carton request" width="200" />
</p>

<p align="center">
  <img src="screenshots/desktop-fleet-audit-charts-light.png" alt="Fleet audit charts and carton requests from the floor in the light theme" width="860" />
</p>

<p align="center">
  <img src="screenshots/desktop-pack-station-light.png" alt="Pack station in the light theme" width="420" />
  &nbsp;
  <img src="screenshots/desktop-catalog-dark.png" alt="Catalog of products, cartons and carrier tariffs" width="420" />
</p>

## Key features

- **3D packing engine:** An extreme-point solver places items with all six orthogonal rotations (or upright only), requires at least 65% base support for stacked items, respects per-SKU crush limits and fragile stacking rules, places long rigid items diagonally on the floor, separates incompatible goods such as chemicals and food, and splits orders across several cartons when nothing fits.
- **Cost-aware carton choice:** Every candidate carton and poly mailer is priced with carrier DIM divisors, weight tiers, fuel surcharges, oversize and length-plus-girth fees, and cardboard cost. The engine prefers PPWR-compliant containers and then the lowest total cost, and compares the result with a deterministic model of manual box selection.
- **EU PPWR compliance workflow:** The 50% empty-space rule is checked before a parcel is sealed. When no carton can comply, the packer chooses between an Article 24 exception for fragile goods and a procurement request for a tailored carton, previewed in 3D. Shipments, exceptions, and requests are stored for market surveillance audits and exported as a formula-injection-safe CSV or a print-ready HTML dossier.
- **Fleet audit:** Replays 300 built-in orders or an uploaded CSV of up to 25,000 rows in a worker thread, clusters high-void orders with log-dimension k-means, recommends up to two complementary carton sizes, flags cartons no order used, and projects monthly savings, PPWR fail rate, average empty space, and cardboard saved.
- **Pack station:** Animated bottom-up loading sequence with exploded and X-ray views, hover sync between the 3D model and the step list, and a manual picker versus BoxFit comparison for every order.
- **Handheld terminal:** Any smartphone becomes a warehouse scanner over HTTPS with QR and barcode scanning. The screen adapts to the result: a 3D step guide for tight fits, a large shelf location for fast picks, a cost breakdown with a carton request for violations, and a recorded Article 24 exception for fragile goods.
- **Catalog and tariffs:** Full CRUD for products (dimensions, weight, fragile, upright-only, compressible, crush limit, compatibility group), the carton and mailer fleet, and carrier rate cards.

## Architecture and security

- **Monorepo with a pure engine:** npm workspaces split shared types, a dependency-free TypeScript packing engine, an Express REST API, a React client, and an end-to-end test suite. The engine has no runtime dependencies, so the same rules run in the API, in worker threads, and in tests.
- **Storage:** PostgreSQL, either embedded (PGlite, no installation needed) or an external server, with per-tenant composite keys, transactions for multi-step writes, idempotency keys on create routes, and crash recovery for the embedded database.
- **Authentication and access control:** scrypt password hashes with per-user salt, HMAC-SHA256 session tokens in `HttpOnly; SameSite=Lax` cookies, role-based access (packer, manager, admin) on every route, per-tenant hashed API keys, and a tenant filter on every query. Login is rate limited and returns the same message for unknown users and wrong passwords.
- **Input and output hardening:** Zod validation on all mutating routes, parameterized SQL only, CSV formula-injection protection (CWE-1236), HTML escaping in reports, upload and body size limits, Helmet headers, a CORS allowlist, and no stack traces in error responses.
- **Accessibility and privacy:** Light and dark themes checked against WCAG 2.1 AA with axe-core, keyboard shortcuts, and all assets (font and QR library included) served from the same origin with no CDNs, cookies for tracking, or analytics.
- **Automated verification:** **219 automated tests**: 73 engine tests for physics invariants and pricing, 109 API tests for validation, RBAC, tenant isolation and security, and 37 Selenium WebDriver end-to-end tests with axe-core accessibility checks in both themes. Engine and API load benchmarks are included.

## Stack and tools

| Layer | Technologies |
|---|---|
| Packing engine | TypeScript, extreme-point 3D bin packing, log-dimension k-means |
| Front end | React 18, Vite, Tailwind CSS (OKLCH light and dark themes), Three.js via React Three Fiber, Recharts, `html5-qrcode` |
| API | Node.js, Express, Zod, Helmet, worker threads |
| Database | PostgreSQL, PGlite (embedded) or `pg` pool |
| Security | scrypt, HMAC-SHA256 session tokens, RBAC, per-tenant API keys, rate limiting |
| Quality & testing | Vitest, Supertest, Selenium WebDriver, axe-core (219 tests), engine and API load benchmarks |

## Data

The product catalog and audit orders are derived from the Olist Brazilian E-Commerce Public Dataset (CC BY-NC-SA 4.0). Carton dimensions, carrier rate cards, and the manual-packing baseline are illustrative. The engine runs live on any catalog or uploaded order file.

## Privacy

BoxFit 3D is self-hosted and does not contact third-party services. Details are in [PRIVACY.md](PRIVACY.md).

## License

Copyright (c) 2026 Dimitrije Jović and the BoxFit 3D team. All rights reserved. See [LICENSE](LICENSE).
