---
name: Next.js Patterns
description: "Use when building or reviewing Next.js applications. Covers App Router, Server Components, Server Actions, data fetching, caching, ISR, work after the response, and Proxy (formerly middleware)."
---

# Next.js Patterns

The App Router defaults to Server Components -- code runs on the server unless you opt in to the client. Understand the boundary and you control performance. Checked against Next.js 16; on an older version, read its own docs.

## App Router Fundamentals

- **`app/` directory** uses file-system routing. `page.tsx` renders a route, `layout.tsx` wraps children, `loading.tsx` provides Suspense fallbacks.
- **Server Components by default.** Add `'use client'` only when you need browser APIs, state, or event handlers.
- **Push `'use client'` as low as possible.** Keep parent layouts as Server Components; wrap only the interactive leaf.

## Server Actions

- Define with `'use server'` directive at the top of a function or file.
- Use for form submissions, mutations, and revalidation -- replaces API routes for many use cases.
- After a mutation, refresh cached data: `updateTag(tag)` when people must see their own change at once, `revalidateTag(tag, 'max')` when the next visitor may still see the old version while the new one is made, or `revalidatePath()`. `revalidateTag` with only the tag is deprecated.
- Anybody can call a Server Action. Check who it is, what they may do, and their input (e.g. with Zod) inside each one.

## Data Fetching & Caching

- **`fetch()` isn't cached unless you ask:** `{ cache: 'force-cache' }` or `{ next: { revalidate: 60 } }`, which renews it in the background (ISR). A page without request data can still be built once and stay the same.
- **With `cacheComponents: true`** (what `create-next-app` recommends), put `'use cache'` and `cacheLife()` on what may be reused. Never on data of one person. What needs the request (cookies, headers, `searchParams`) goes in a component inside `<Suspense>`, or the build can fail.
- **`cookies()`, `headers()`, `params` and `searchParams` are async:** `await` them.

## Work After the Response

Nobody should wait at a payment for something you only measure. Invented example, in a Server Action:

```ts
import { after } from 'next/server'

const visitId = (await cookies()).get('visit')?.value
if (mayMeasure) after(async () => { // what this person allows, decided in one place
  try { await saveVisit(orderId, visitId) } catch { console.error('visit not saved', { orderId }) } // not the raw error: it can hold personal data
})
redirect(paymentUrl) // the work above still runs
```

Check that your host supports `after`: a Node.js server and Docker do. It is best effort: it isn't tried again, and it's lost if the server stops. Use it for measuring. Emails, orders and payments go in a background job.

## Proxy (Formerly Middleware)

- Since Next.js 16 the file is `proxy.ts`, and `middleware.ts` is deprecated. It runs on Node.js before the route, for redirects, rewrites and headers.
- **Keep it light,** and never make it the only check of who somebody is: a changed `matcher` can leave a Server Action uncovered.

## Route Organization

- **Route groups** `(name)` organize code without affecting URLs.
- **Parallel routes** `@slot` and **intercepting routes** `(.)` for modals and complex layouts.
- **API routes** via `route.ts` for webhooks and external integrations.

## Common Pitfalls

| Pitfall | Fix |
|---|---|
| Adding `'use client'` to entire pages | Move interactivity to leaf components; keep page as Server Component |
| Missing `loading.tsx` causing layout shifts | Add `loading.tsx` or `<Suspense>` boundaries for async content |
| Large client bundles from barrel exports | Import directly from module paths, not `index.ts` |

## Attribution
**Original** -- Datatide, MIT licensed. See also [vercel-labs/next-skills](https://github.com/vercel-labs/next-skills) for official Next.js skills.
