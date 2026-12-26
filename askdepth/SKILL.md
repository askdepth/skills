---
name: askdepth
description: Instrument Next.js (App Router) and Vite/React storefronts with @askdepth/sdk and @askdepth/cli (zero-dep telemetry, BlockZone/BlockSlot, addToCart, conversion, first-party /_ad proxy, GDPR Tier 1/2 privacy, and SSR-safe SEO rules). Use when installing, auditing, or instrumenting an Askdepth storefront or verifying events in BigQuery askdepth_lakehouse.sdk_events.
---

# Askdepth Integration Skill (`@askdepth/sdk` + `@askdepth/cli`)

Use this skill to integrate **`@askdepth/sdk`** and **`@askdepth/cli`** into a storefront cleanly, with zero CLS and full SSR/SEO preservation.

> **Legacy cleanup:** If you encounter old v0.x packages (`@askdepth/react`, `@askdepth/core`, `@askdepth/replay`, `@askdepth/contracts`, `withAskdepth`, `ad_bw_*`, `ad_dep_*`), remove them completely before installing `@askdepth/sdk`.

---

## 1. Architecture at a Glance

| Piece | Role |
| :--- | :--- |
| **`@askdepth/sdk`** | Zero-dep browser SDK (~7.7 KB gzip). Emits `page_rendered`, `block_viewed`, `block_clicked`, `pointer_clicked`, `add_to_cart`, `conversion`, `dismiss`, and `rum`. |
| **`@askdepth/cli`** | One-shot setup CLI (`askdepth init`, `askdepth scan`). Not a runtime dependency. |
| **`NEXT_PUBLIC_ASKDEPTH_KEY`** | Publishable project key (`ad_pk_...`). Safe in browser bundles; managed in **Settings → Integrations**. |
| **`/_ad/:path*`** | First-party rewrite proxy to `https://in.askdepth.com/:path*`. |

---

## 2. Quick Setup (CLI)

```bash
npx @askdepth/cli init
npx @askdepth/cli scan
```

- `askdepth init` detects Next.js/Vite, runs device authorization (`/app/cli/device?code=...`), writes `NEXT_PUBLIC_ASKDEPTH_KEY`, creates `instrumentation-client.ts`, adds the `/_ad/:path*` rewrite, waits for `live-ping`, and prints a scan summary.
- `askdepth scan [--cwd <path>] [--json]` finds `<BlockZone>`, `<BlockSlot>`, `addToCart`, and `conversion` candidates without touching code.

For manual Next.js App Router details, see [references/nextjs.md](references/nextjs.md).

---

## 3. Instrumenting Blocks (`<BlockZone>` & `<BlockSlot>`)

### Exact Imports
```ts
import { BlockZone, BlockSlot } from '@askdepth/sdk/react';
import { Askdepth } from '@askdepth/sdk';
```

### Exact Props
- **`<BlockZone routeId={string} mode?="observe">`**
  - In `observe` mode renders only a React Context Provider (zero extra DOM nodes, **0 CLS**).
  - Sets `request_id` and persists 7-day attribution for downstream `/products/*` and `/checkout`.
- **`<BlockSlot blockType={BlockTypeName} pointerIds?={string[]} variantKey?={string} tenantId?={string} row?={number} col?={number} className?={string}>`**
  - Valid `blockType` values: `'HERO'` (`1`), `'CAROUSEL'` (`2`), `'GRID'` (`3`), `'CARD'` (`4`), `'PROMO'` (`5`), `'SOCIAL'` (`6`), `'CATEGORY'` (`7`), `'EDITORIAL'` (`8`), `'CUSTOM_GENERIC'` (`63`).
  - Automatically tracks:
    - `block_viewed` (`action = 1`, when dwell time >= 1000 ms)
    - `block_clicked` (`action = 2`)
    - `pointer_clicked` (`action = 3`, on elements with `data-ad-pointer="<sku-or-id>"`)
    - `dismiss` (`action = 5`, on elements with `data-ad-dismiss`)

### Example (Homepage)
```tsx
<BlockZone routeId="/">
  <BlockSlot blockType="HERO" pointerIds={['summer-sale']} row={0} col={0}>
    <HeroCarousel />
  </BlockSlot>

  <BlockSlot blockType="GRID" pointerIds={products.map((p) => p.sku ?? p.id)} row={1} col={0}>
    <ProductGrid products={products} />
  </BlockSlot>
</BlockZone>
```

---

## 4. Commerce Actions (`ADD_TO_CART` & `CONVERSION`)

```ts
import { Askdepth } from '@askdepth/sdk';

// Call inside the real Add to Cart click/submit handler (action = 6):
Askdepth.addToCart(product.sku ?? product.id);

// Call on order completion (action = 4):
Askdepth.conversion({
  revenue: order.total,
  currency: 'USD',
  orderId: order.id,
  pointerId: firstItemSku,
});
```

---

## 5. Rules: What NOT to Wrap & SEO Safety

- **Do NOT wrap:** `Header`, `Footer`, `Navbar`, `Sidebar`, modals/dialogs, providers, or `components/ui/*`.

### Server / Client Component Boundary (Next.js App Router)
- `<BlockZone>` and `<BlockSlot>` are Client Components from `@askdepth/sdk/react` (shipped with `'use client';`).
- If a `page.tsx` is a Server Component, import and render `<BlockZone>` / `<BlockSlot>` directly around server-rendered JSX — do **NOT** add `'use client'` to entire `page.tsx` files, and never hide initial HTML behind loading spinners.
- For consistent SSR/client `data-ad-block-id` hashes before Remote Config arrives, pass `tenantId` consistently (via `<BlockSlot tenantId={...}>` or `Askdepth.init({ tenantId: process.env.NEXT_PUBLIC_ASKDEPTH_TENANT_ID })`) if your tenant ID is known at build/SSR time.
- Start with the **3–5 primary business sections** per route and run typecheck after editing.

---

## 6. Sync Catalog Snapshot (Required for `reorder`)

After adding `<BlockZone>` and `<BlockSlot>` and starting the dev server, sync the rendered blocks so `hor-inference-service` and Valkey know every `block_id` and `pointer_id`:

```bash
# Preview extracted blocks first (no API call)
npx @askdepth/cli sync --url http://localhost:3000 --dry-run

# Sync to Askdepth (opens 1-click browser approval if --token is omitted)
npx @askdepth/cli sync --url http://localhost:3000
```

Never ask the user to hand-craft `curl` payloads or copy tokens from DevTools.

---

## 7. Verification

See [references/verification.md](references/verification.md) for the Network (`/_ad/v1/config`, `/_ad/v1/collect`), BigQuery (`askdepth_lakehouse.sdk_events`), and Live-Ping checks.
