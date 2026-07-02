# Repro: dynamic routes emit `?dpl=undefined` chunk URLs on Vercel (standard builds)

Minimal reproduction for a Next.js + Vercel Skew Protection bug: on **standard Vercel builds**
(Vercel runs `next build` — not the prebuilt flow), every **dynamically rendered** route emits
each script chunk **twice** — once with the correct `?dpl=dpl_xxx` suffix and once with a literal
`?dpl=undefined` — so browsers download every chunk twice. Statically prerendered routes are fine.

Related (same auto-enable mechanism, different symptom, prebuilt flow): vercel/next.js#94734

## Setup

The app is as small as it gets: one static page (`/`), one `force-dynamic` page (`/dyn`),
one client component + one `next/dynamic` component (to produce lazy chunks), and:

```js
// next.config.mjs
const config = {
    deploymentId: process.env.VERCEL_DEPLOYMENT_ID,
};
export default config;
```

## Reproduce

Reproduction requires deploying to Vercel (any plan — reproduces on a Hobby project;
Skew Protection project settings are not required). It does NOT reproduce locally.

```bash
npm install
npx vercel deploy --prod
```

Then compare the two pages:

```bash
# static page — all chunk URLs correct
curl -s https://<deployment-url>/ | grep -o 'dpl=[A-Za-z0-9_]*' | sort | uniq -c

# dynamic page — mixed correct + literal "undefined"
curl -s https://<deployment-url>/dyn | grep -o 'dpl=[A-Za-z0-9_]*' | sort | uniq -c
```

Observed (next 16.2.6, Vercel CLI 54.18.7, July 2026):

```
/     ->  20 dpl=dpl_9yDhqpKfbm76Rb5knDDfGm9WX5HR
/dyn  ->  10 dpl=dpl_9yDhqpKfbm76Rb5knDDfGm9WX5HR
          12 dpl=undefined
```

The same chunk appears with both suffixes in one document (`<script src=".../chunk.js?dpl=dpl_xxx">`
and `<script src=".../chunk.js?dpl=undefined">`), so the browser fetches both variants.
The RSC flight payload also carries the `dpl=undefined` URLs, so lazily loaded chunks
use the broken suffix too.

## Not reproducible locally

- `next build` + `next start`: `/dyn` renders all-correct suffixes.
- `vercel build` locally + inspecting `.vercel/output`: zero `dpl=undefined` anywhere.

The trigger is the on-Vercel build environment: Next auto-enables
`experimental.runtimeServerDeploymentId` (`packages/next/src/server/config.ts`, gated on
`hasNextSupport` + `NEXT_DEPLOYMENT_ID` in the build env), deferring chunk-URL deployment ids
to a runtime env read — and in the deployed serverless functions that runtime value resolves
to `undefined` on the dynamic-render path.

## Verified workaround

```js
const config = {
    deploymentId: process.env.VERCEL_DEPLOYMENT_ID,
    experimental: {
        runtimeServerDeploymentId: false,
    },
};
```

Redeploy → `/dyn` emits all-correct suffixes (`20 dpl=dpl_xxx, 0 undefined`) and the
`x-nextjs-deployment-id` header on RSC responses is intact.
