# adamite-web

The website for [Adamite](https://github.com/lutvzn/adamite): a landing page and docs, built with [Astro](https://astro.build) and [Starlight](https://starlight.astro.build) and served by Cloudflare Workers.

Every page is prerendered, so there is no Worker script or Astro adapter. Cloudflare serves `dist/` as [static assets](https://developers.cloudflare.com/workers/static-assets/).

## Develop

```bash
pnpm install
pnpm dev       # local server (docs search only works in preview)
pnpm check     # types
pnpm preview   # production build in the Workers runtime
```

| Path | Purpose |
|------|---------|
| `src/pages/index.astro` | Landing page |
| `src/content/docs/docs/` | Docs, served at `/docs/` |
| `astro.config.mjs` | Docs sidebar and site settings |
| `public/_headers` | Security and cache headers |
| `wrangler.jsonc` | Cloudflare Workers settings |

The docs describe the configs in the Adamite repo. When those change, update the pages here.

## Deploy

```bash
pnpm wrangler login   # once
pnpm run deploy       # "pnpm deploy" is a different, built-in command
```

To deploy on every push instead, connect the repo under **Workers & Pages** in the Cloudflare dashboard, with `pnpm build` as the build command and `pnpm wrangler deploy` as the deploy command.

Once the site has an address, set `site` in `astro.config.mjs` to turn on canonical links and the sitemap.
