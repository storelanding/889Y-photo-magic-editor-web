# AI House & Interior Designer — website

Static website for the Android app **AI House & Interior Designer** on Google Play.
Plain HTML + CSS, no build step. Deploy the repository root as-is.

| File | Purpose |
|---|---|
| `index.html` | App landing page |
| `policies.html` | Privacy Policy |
| `terms.html` | Terms of Use |
| `app-ads.txt` | Authorised ad sellers |
| `404.html` | Not-found page |
| `assets/` | `style.css` and images |
| `site.json` | Metadata used to generate the site |

## Deploy

**Cloudflare Pages:** Workers & Pages → Create → Pages → Connect to Git → choose this repo. Framework preset **None**,
build command empty, output directory `/`. Add your domain under Custom domains.

**Vercel:** Add New → Project → import this repo. Framework **Other**, no build command, output directory `.`. Add your
domain under Settings → Domains.

## Store settings

- **app-ads.txt** must be reachable at `https://<your-domain>/app-ads.txt`, and that domain must match the developer
  website declared on Google Play.
- **Privacy Policy URL:** `https://<your-domain>/policies.html`
- **Data deletion URL** (Google Play › Data safety): `https://<your-domain>/policies.html#delete-data`

When a domain is known, add `siteUrl` to `site.json`, a `Sitemap:` line to `robots.txt` and a `sitemap.xml`.
