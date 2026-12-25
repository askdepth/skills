# Next.js App Router Reference (`@askdepth/sdk`)

## 1. `next.config.{ts,mjs,js}`

Add the first-party rewrite at the top of `rewrites()`:

```js
async rewrites() {
  return [
    { source: '/_ad/:path*', destination: 'https://in.askdepth.com/:path*' },
  ];
}
```

## 2. `instrumentation-client.ts` (or `src/instrumentation-client.ts`)

> **Important:** Always pass `key: process.env.NEXT_PUBLIC_ASKDEPTH_KEY` as a static literal member expression so Next.js Turbopack/Webpack inlines it into the browser bundle.

```ts
import { Askdepth } from '@askdepth/sdk';
import { onRouterTransitionStart } from '@askdepth/sdk/next';

Askdepth.init({
  endpoint: '/_ad',
  key: process.env.NEXT_PUBLIC_ASKDEPTH_KEY,
});

export { onRouterTransitionStart };
```

## 3. Environment Variable

```env
NEXT_PUBLIC_ASKDEPTH_KEY=ad_pk_...
```

Put it in `.env.local` (or `.env` for local-only dev apps). Never put server secrets in `NEXT_PUBLIC_*`.

## 4. Server / Client Component Boundary

- `<BlockZone>` and `<BlockSlot>` are Client Components from `@askdepth/sdk/react`.
- You can render them inside a Server Component `page.tsx` around server-rendered children without adding `'use client'` to the page itself.
- `<BlockZone>` in `observe` mode adds zero extra DOM elements (`0 CLS`).
