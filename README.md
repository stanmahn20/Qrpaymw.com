# QRPAYMW: restaurant QR table payments for Malawi

QRPAYMW (qrpaymw.com). A guest scans the QR on a table, sees the live bill, pays all of it, an equal share or just their own items with Airtel Money, TNM Mpamba or card through PayChangu. The restaurant sees the table update live. The platform team approves restaurants, watches payments and fixes stuck tables from an admin API.

This repository is the **backend and the guest pay page**. It follows `Restaurant_QR_Payments_Malawi_PRD_v2` and `Platform_Admin_UI_Specification`.

## What is built and tested

| Area | Status |
|---|---|
| Guest pay page (`/r/{slug}/t/{token}`): animated logo loader, welcome page, bill + tip + pay on one screen (pay all / split / my items), PayChangu redirect, result with scan-to-paid time, live updates | Built, browser-tested end to end |
| PayChangu Connect: connect link and callback, per-restaurant webhook secret, commission plans, connection health checks | Built against PayChangu's documentation, tested with the built-in simulator; **needs a real test connection** |
| Payments: pending record, unique `tx_ref`, PayChangu initiate, signed webhook, server-side verify, idempotency, reconcile job, late-success handling | Built, 20 tests |
| Restaurant API: floor, orders, void with reason, cash, tables and QR, menu, staff accounts, settings, reports + CSV, audit | Built, tested |
| Platform admin API: dashboard, restaurants and approval workflow, payments + re-verify, support lookup and emergency actions, tickets, reports + CSV, settings, admins, audit | Built, tested |
| Restaurant dashboard screens (`/staff`): live floor, orders, menu, tables and QR (with print sheet), reports, team, settings | Built, browser-tested |
| Platform admin screens (`/admin`): dashboard, restaurants and approval, payments and re-verify, support tools, reports, settings, admins and audit log | Built, browser-tested |
| Change password (both areas; signs other devices out) | Built, tested |
| SMS receipts, refunds, Chichewa strings, Google review prompt | Not built (V2 in the PRD) |

`npm test` runs 53 automated tests covering the rules below. Run them before every deploy.

## Quick start (local, no PayChangu account needed)

Requires Node 22.5 or newer. No `npm install` is needed: there are no dependencies.

```bash
npm run seed        # creates ./data/qrpaymw.db with the 21 Grill demo and prints each table's QR link
npm run dev         # http://localhost:8080 with the MOCK gateway
npm test
```

Demo accounts (password printed by `npm run seed`): `owner@`, `manager@`, `waiter@21grill.example`, and `admin@qrpaymw.example`. Open a printed table link. Open the table by adding items as the waiter (`POST /api/staff/tables/:id/items`), pay on the guest page, and complete the payment on the mock checkout page. The mock gateway behaves like PayChangu, including signed webhooks, and is **refused in production**.

## Deploying (pilot)

**Step-by-step for qrpaymw.com: see `DEPLOY.md`.** PayChangu confirmed that test and live API keys come straight from your account dashboard (test mode gives test keys, live mode gives live keys), so no integration request is needed. The summary below is the short version.

1. A small VPS or container host in a region with good latency to Malawi (one instance; see "Scaling" below). Put Caddy or nginx in front for HTTPS.
2. Copy `.env.example` to `.env` and set every value. Generate secrets with `node -e "console.log(require('crypto').randomBytes(32).toString('base64url'))"`. The server **refuses to start** in production with weak secrets, a non-https `BASE_URL` or mock mode.
3. `docker build -t qrpaymw .` then run with a volume on `/app/data` and the env file. Or `NODE_ENV=production npm start` under systemd.
4. Set `BOOTSTRAP_ADMIN_EMAIL` and `BOOTSTRAP_ADMIN_PASSWORD` (12+ characters) once to create the first platform admin, then remove them.
5. In the PayChangu dashboard set the webhook URL to `https://YOUR-DOMAIN/api/webhooks/paychangu` and put the webhook secret in `PAYCHANGU_WEBHOOK_SECRET`.
6. Schedule `npm run backup` (cron, hourly) and copy the files off the server. Practise a restore.
7. Do **not** run `npm run seed` in production (it refuses).

## Using the consoles

* **Restaurant dashboard:** `https://YOUR-DOMAIN/staff`. Owner sees everything, manager everything except Team, waiter only the floor and order entry (no money totals, no reports). The floor and open table update live.
* **Platform admin:** `https://YOUR-DOMAIN/admin` (separate login and cookie). Approve a restaurant, set its PayChangu credentials (Restaurants, open a restaurant, Set credentials), run the check, then Go live. Use Support to look up a stuck table by "21 Grill 7", a QR link or a TB- reference.
* **QR codes** are drawn in the browser by `public/assets/qr.js`, a small dependency-free encoder (byte mode, error correction M, up to 213 bytes). It was verified by decoding codes of every size with OpenCV. Tables & QR has Download (SVG, print-ready), Copy link and Print all QR cards (browser print or Save as PDF).
* Browsers tested: Chromium. Check Safari on iPhone and Chrome on a cheap Android before the pilot.
* There is no "forgot password" email yet: an owner/admin resets a person by creating a new account, until an email provider is chosen.

## How a payment works

1. Guest taps Pay. The server computes the amount itself (the client only says *what*: all, an equal share, or item ids), creates a `pending` payment with a new unguessable `tx_ref`, soft-locks the chosen items (5 minutes), and calls PayChangu `POST /payment`. The secret key never leaves the server.
2. The guest is redirected to PayChangu's hosted page. Card numbers and PINs never touch us.
3. PayChangu sends a webhook and redirects the guest to `/pay/return/{paymentId}`.
4. The server **never trusts either**. It checks the webhook `Signature` (HMAC-SHA256 of the raw body, constant-time compare), stores the event once, then calls `GET /verify-payment/{tx_ref}` and requires: same `tx_ref`, currency `MWK`, amount exactly equal to what we asked for, status `success`. Only then is the payment credited, in one database transaction (payment status, item marks, lock release, table close).
5. A mismatch is **not** credited: the payment stays pending with a `flag` and appears in the admin dashboard.
6. A background job re-verifies payments pending more than 2 minutes and gives up on abandoned ones after 30 minutes. If PayChangu later reports success for a payment we gave up on, it is **still credited** (the money was taken).

Rules enforced and tested: remaining = total - credited payments; duplicate webhooks never double-credit; two guests paying the full balance at once never over-credit (the excess is recorded and flagged for refund); a payment arriving after the table was force-closed is recorded and flagged; every state change writes an audit entry.

**Equal split.** Each payer says how many people are *still paying, including themselves*. Their share is `ceil(remaining / people_left)`, so the last payer owes exactly what is left and the table always balances.

## Security model

* Passwords: scrypt with per-user salt. Login timing does not reveal which emails exist. Per-IP and per-account rate limits.
* Sessions: signed, HttpOnly, SameSite=Strict cookies (Secure behind https). Staff idle timeout 4 h; **admin idle timeout 30 min**. The user is re-checked in the database on every request, so deactivating someone cuts them off immediately.
* Two separate areas: `/api/admin/*` accepts only `platform_admin` sessions; restaurant staff can never reach it and admins cannot use staff routes. Every restaurant query is scoped to the caller's restaurant (tested).
* Roles: waiters cannot see reports or money totals, QR links, staff or audit. Managers cannot manage staff. Only owners and managers can mark cash or close a table.
* QR links use 128-bit random tokens. Regenerating revokes the old token immediately (old links show "no longer active"). Pausing a restaurant makes every QR link return "unavailable".
* PayChangu tokens and webhook secrets are stored AES-256-GCM encrypted, are never returned by any endpoint and never appear in the audit log or logs.
* CSRF: same-origin check, JSON-only bodies, SameSite=Strict. CSP forbids inline scripts. Body size cap 100 KB. No stack traces in errors.
* Platform commission and revenue never appear in any restaurant endpoint (tested).

## API overview

Guest (no login): `GET /api/g/:slug/:token`, `POST …/pay`, `GET …/payments/:txRef`, `GET …/stream` (server-sent events).
Provider: `POST /api/webhooks/paychangu`, `GET /pay/return/:paymentId`.
Restaurant (`/api/staff/*`, cookie `tb_staff`): `login`, `logout`, `me`, `floor`, `stream`, `tables/:id`, `tables/:id/items`, `items/:id/void`, `tables/:id/mark-paid`, `tables/:id/close`, `tables`, `tables/:id/regenerate-qr`, `menu`, `reports`, `reports.csv`, `payments`, `audit`, `users`, `settings`.
Platform admin (`/api/admin/*`, cookie `tb_admin`): `login`, `dashboard`, `restaurants` (+ `:id`, `:id/status`, `:id/paychangu`, `:id/paychangu/check`, `:id/regenerate-qr`), `payments` (+ `:id`, `:id/reverify`), `support/lookup`, `support/orders/:id/{force-close,mark-paid,unlock}`, `support/tables/:id/regenerate-qr`, `tickets`, `reports`, `reports.csv`, `settings`, `admins`, `audit`.
Public: `POST /api/apply` (restaurant sign-up into the approval queue).

Restaurant status flow, enforced server-side: `pending → approved → live → paused / churned`, with a reason required for pause, churn and reject.

## PayChangu Connect (how restaurants are paid and how commission works)

Confirmed from PayChangu's developer documentation:

* **Charging for a restaurant:** `POST /payment` with the restaurant's Connect access token as the Bearer credential. The restaurant receives the funds in its own PayChangu wallet; the platform's commission is split off automatically.
* **Commission is fixed per Connect app**, set once when the app is created in the PayChangu dashboard. It is *not* sent with each payment. To give restaurants different commissions, create **one Connect app per plan** and list them in `PAYCHANGU_CONNECT_APPS`. A restaurant is connected through the app for its plan (admin screen: restaurant, "Start PayChangu connection", choose the plan). Once connected, the commission is shown as fixed by the plan and cannot be edited in our admin screen. Changing it means reconnecting on another plan.
* **Connecting:** the server calls `POST /connect/authorize-link` (client id, redirect URI `https://YOUR-DOMAIN/connect/callback`, scope, mode, and a per-restaurant webhook URL and secret), the owner approves on PayChangu, and PayChangu sends them back to our callback with an access token. We prove the token works with `GET /connect/user`, store it encrypted, and adopt the plan's commission. The link must be opened in the same browser that started it (a short-lived cookie ties the two together).
* **Webhooks:** each connection gets its own secret and URL (`/api/webhooks/paychangu/{restaurantId}`). Signature check is HMAC-SHA256 of the raw body. If PayChangu's payload does not carry our `tx_ref`, we match by PayChangu's own reference (learned during verification) or by an exact amount through the restaurant URL. Every webhook is still verified with `GET /verify-payment/{tx_ref}` before anything is credited.
* **Verification rule:** status success, same `tx_ref`, currency MWK, and amount **at least** what we asked for (PayChangu's rule). A lower amount is held for review; a higher amount is credited for what we asked and flagged.
* **Redirects:** `callback_url` (success) and `return_url` (cancel or failure) both point to `/pay/return/{id}`; any status in the URL is ignored and the gateway is asked.
* **Connection health:** `GET /connect/user` is checked hourly and from the admin screen. If a restaurant revokes access in PayChangu, the connection shows as lost on the admin dashboard and the event is logged.
* **Retries:** PayChangu retries a webhook three times, 30 minutes apart, if we do not return 200. Our reconcile job re-checks pending payments after 45 seconds, so a lost webhook costs seconds, not half an hour.
* **Not built yet:** card refunds (`POST /charge-card/refund/`, by charge id) and mobile-money refunds.

Still to confirm with PayChangu (not in their public documentation): fee percentages and who bears them, minimum and maximum amounts, whether tips inside the amount are allowed, checkout-link lifetime, settlement speed, webhook source IPs, API rate limits, access-token expiry and refresh, and the exact name of the parameter that carries the token back to our callback (we accept `access_token` or `token`; the callback page lists the parameter names it received if neither is present). Technical contact published by PayChangu: hie@paychangu.com.

## Checkout time

The product's headline number is **scan to paid in 30 seconds or less**. Each guest's phone measures the time from opening the page to tapping Pay and sends it with the payment; the server adds the time until PayChangu confirms. The result appears on the guest's receipt ("Scanned to paid in N s"), on the restaurant dashboard (median and share under 30 seconds), in reports and on the admin dashboard. The guest flow is: logo animation, welcome page, one tap on "See my bill", one tap on Pay (bill, tip and pay on one screen), then PayChangu's page.

## Scaling and known limits

* **SQLite (WAL), single process.** Right for a 3–5 restaurant pilot and tested. Schema and queries are plain SQL; moving to PostgreSQL later means swapping `src/db.js`. Rate limits and live-update subscribers are in memory, so run **one instance** until those are moved to Redis/Postgres.
* Self-signup passwords and temporary admin passwords have no email delivery yet (no email provider chosen).
* Tips are charged together with the bill and recorded separately; how they reach staff is a business decision still open.
* Legal items from the PRD (licensing, data protection, tax, terms) are not code and still need a Malawian lawyer.

## Layout

```
src/config.js      environment + production safety checks
src/db.js          SQLite schema (migrations by user_version)
src/core.js        bills, locks, payments, settlement, reconcile, audit  <- the money logic
src/gateway.js     PayChangu client (live) and local mock
src/auth.js        sessions, roles
src/routes/        public (guest, webhook, signup), staff, admin
public/            guest page (guest.html), restaurant console (staff.html), admin console (admin.html), assets/ (ui.js, qr.js, css)
test/              53 tests (npm test)
scripts/backup.js  verified online backup
```
