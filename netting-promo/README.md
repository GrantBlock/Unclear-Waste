# netting-promo

Promo site for Netting OS at netting.dev, deployed as a Cloudflare Worker (static assets).

- `public/` is the site: `index.html` plus fonts in `public/assets/`.
- `wrangler.jsonc` names the Worker `netting-promo` and attaches `netting.dev` and `www.netting.dev` as custom domains.

## Deploy

```
cd netting-promo
npx wrangler login
npx wrangler deploy
```

Keep Cloudflare Access on both domains until the page is approved for the public.
