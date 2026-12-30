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

## 5. SSR-safe `reorder` Mode (`composePage()`)

1. Enable `privacyMode: 'standard'` in `instrumentation-client.ts` so the first-party `_ad_uid` cookie persists for SSR requests.
2. Read `_ad_uid` via `cookies()` from `next/headers` in your Server Component and call `composePage()` from `@askdepth/sdk/server`:

```tsx
import { cookies } from 'next/headers';
import { composePage } from '@askdepth/sdk/server';
import { BlockZone, BlockSlot } from '@askdepth/sdk/react';

export default async function HomePage() {
  const anonUserId = (await cookies()).get('_ad_uid')?.value;
  const layout = await composePage({ routeId: '/', anonUserId });

  return (
    <BlockZone routeId="/" mode="reorder" initialLayout={layout}>
      <BlockSlot blockType="HERO"><Hero /></BlockSlot>
      <BlockSlot blockType="GRID"><FeaturedGrid /></BlockSlot>
    </BlockZone>
  );
}
```

3. For signed-in users, pass `externalId: session.user.id` to `composePage()` and call `Askdepth.identify(user.id)` on the client.
4. Add `data-ad-pointer="<sku-or-id>"` on clickable product cards, then run `npx @askdepth/cli sync --url <your-app-url>`.
