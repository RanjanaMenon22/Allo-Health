# Allo Engineering Take-Home — Inventory & Reservations

A multi-warehouse inventory system with race-safe, expiring stock reservations.

> **Stack note:** the brief asked for **Next.js + Prisma + Supabase**. This is built on **TanStack Start (React 19) + TanStack Router server functions + hosted Postgres (Supabase)** — the platform this repo is deployed on. The architectural shape is the same (server-rendered React app, file-based routes, typed RPC handlers, hosted Postgres), only the framework names differ. The race-safety story (atomic SQL UPDATE) and the data model are framework-independent.

## Live URL

The Lovable-deployed URL is attached in the submission. It is seeded and works out of the box.

API:

| Method | Path | Behaviour |
| --- | --- | --- |
| `GET`  | `/api/products` | List products with per-warehouse stock |
| `GET`  | `/api/warehouses` | List warehouses |
| `POST` | `/api/reservations` | Reserve units. `409` if insufficient stock |
| `POST` | `/api/reservations/:id/confirm` | Confirm. `410` if expired |
| `POST` | `/api/reservations/:id/release` | Release early |

Body for `POST /api/reservations`:
```json
{ "product_id": "<uuid>", "warehouse_id": "<uuid>", "quantity": 1, "ttl_seconds": 600 }
```
Optional `Idempotency-Key` header is honored on `reserve` and `confirm`.

## Data model

```
warehouses (id, name, code)
products   (id, name, sku, description, price_cents)
stock      (product_id, warehouse_id, total_units, reserved_units)  -- UNIQUE(product, warehouse)
reservations (id, product_id, warehouse_id, quantity,
              status pending|confirmed|released,
              expires_at, idempotency_key, ...)
```

`available = total_units - reserved_units` is derived, never stored. This is the most
important invariant: a confirmed sale decrements `total_units`, a pending hold only
moves `reserved_units` up.

## How concurrency is guaranteed

The reservation flow is a **single atomic Postgres UPDATE** with a guard predicate
(`public.reserve_stock` plpgsql function, in `supabase/migrations`):

```sql
UPDATE stock
   SET reserved_units = reserved_units + p_quantity
 WHERE product_id = $1
   AND warehouse_id = $2
   AND (total_units - reserved_units) >= p_quantity;
```

Postgres takes a row-level lock for the duration of this UPDATE. If two clients race
for the last unit, **exactly one statement sees the row update (`row_count = 1`)**
and the other sees `row_count = 0` — we map that to HTTP `409`. The reservation row
is inserted only after the guarded UPDATE succeeds. No `SERIALIZABLE` transactions,
no `SELECT … FOR UPDATE` + read-modify-write, no application-level locks.

`confirm` and `release` take a `SELECT … FOR UPDATE` row lock and re-check `expires_at`,
so a stale client cannot confirm an expired reservation (`410`).

## Reservation expiry

Two cooperating mechanisms:

1. **Lazy cleanup on read.** `release_expired_reservations()` is called at the top of
   `reserve_stock` and inside `GET /api/products`. So any user action immediately
   reclaims freshly-expired units. This means even with no background job the system
   stays correct under load — expiry is observed as soon as someone tries to use the
   units.
2. **`pg_cron` job every minute** runs `release_expired_reservations()` to keep
   `reserved_units` honest even when there is zero read traffic (so the dashboard
   reflects reality, monitoring stays clean, and we don't accumulate a tail of stale
   `pending` rows).

In production I'd keep both: the lazy path guarantees correctness on the hot path
without depending on the scheduler, and the cron job keeps the dataset tidy and
caps the worst-case "phantom hold" window at ~1 minute when the site is idle.

## Idempotency

- `POST /api/reservations` accepts an `Idempotency-Key` header or `idempotency_key`
  in the body. It is enforced by a `UNIQUE` constraint on `reservations.idempotency_key`
  and a pre-check inside `reserve_stock`: if the key already exists the original
  reservation row is returned without re-incrementing `reserved_units`. Retries
  are safe.
- `POST /api/reservations/:id/confirm` is naturally idempotent: confirming an already
  `confirmed` reservation returns `200 {status:"already"}` without double-decrementing
  `total_units`. The UI passes a stable key (`confirm:<reservation-id>`).

## Frontend

- `/` — product catalog with available/reserved/total per warehouse, "Reserve 1" button.
  Polls every 5s; 409 surfaced as a toast.
- `/reservations/:id` — checkout view with a live mm:ss countdown, confirm / cancel
  buttons. Status polled every 3s so the UI reacts when expiry or confirmation
  happens server-side without a manual refresh. 410 surfaced as a toast.

## Running locally

This is a Lovable Cloud project; the hosted Postgres (Supabase) is provisioned
automatically and the connection is wired through `src/integrations/supabase/`.
For a local checkout you'd need:

```
SUPABASE_URL=...
SUPABASE_PUBLISHABLE_KEY=...
SUPABASE_SERVICE_ROLE_KEY=...      # server-only, used by the admin client
VITE_SUPABASE_URL=...
VITE_SUPABASE_PUBLISHABLE_KEY=...
```

Then:
```
bun install
bun run dev
```

Migrations live in `supabase/migrations/` and run automatically on the hosted
project. Seed data (3 warehouses, 4 products, varied stock — including a 1-unit
SKU at the Delhi DC and an out-of-stock SKU at Bengaluru DC, useful for testing
409s and contention) is in the second migration.

## Trade-offs & what I'd do differently with more time

- **Auth.** The spec calls for no auth, and reservations are intentionally
  unauthenticated (anyone-with-the-id model). In production each reservation would
  be tied to a `cart_id` or signed cookie so a hostile client can't enumerate or
  cancel other people's holds. RLS is `SELECT`-only and all writes go through
  the server using the service role.
- **Redis distributed lock.** Not needed here — the atomic UPDATE in Postgres is
  the cheaper, simpler primitive when the source of truth already lives in
  Postgres. Redis (or another co-located cache) would become attractive only if
  `stock` reads dominated the workload or if we sharded inventory across
  multiple primaries.
- **Multi-unit reservations & partial fulfilment.** The schema supports
  `quantity > 1`, but the UI only offers "Reserve 1" for brevity.
- **Idempotency table.** I reused the `reservations.idempotency_key` unique
  constraint instead of a separate `idempotency_responses` table. That works for
  `reserve` and `confirm` because the operations are stateful and the existing
  row IS the canonical response. A dedicated table is cleaner for endpoints that
  don't have a natural identity.
- **Observability.** Production would add: a `stock_history` audit table, a
  per-SKU reservation rate metric, and an alarm on `release_expired_reservations`
  count > N/min (signals abandoned-cart spike).
- **Confirm vs release race.** Today `release` is allowed only while `status = pending`.
  A near-simultaneous confirm/release pair is serialized by the row lock; whoever
  grabs it first wins, the other becomes a no-op. That's intentional.

## Project structure

```
src/
  lib/inventory.functions.ts       # createServerFn handlers + Zod input schemas
  routes/
    api/products.ts                # GET  /api/products
    api/warehouses.ts              # GET  /api/warehouses
    api/reservations.ts            # POST /api/reservations
    api/reservations.$id.confirm.ts
    api/reservations.$id.release.ts
    index.tsx                      # /        product catalog
    reservations.$id.tsx           # /reservations/:id  checkout view
supabase/migrations/               # schema + seed + cron
```
