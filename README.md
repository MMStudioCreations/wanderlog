# Lodestamp — Your Personal Travel Journal

> "Your world, mapped."

A free, browser-based travel journal. Pin visited places and dream destinations
on a Mapbox-powered interactive world map.

[Open the App](https://lodestamp.pages.dev/app.html) · [View Landing Page](https://lodestamp.pages.dev)

## Features

- Interactive Mapbox map (streets, satellite, outdoors)
- Geocoder: search any business, landmark, or city
- Visited (gold) and Dream Trip (teal) pin modes
- Auto-fills city/country via reverse geocoding on click
- Scrapbook sidebar: searchable cards with notes and dates
- Local-first: no backend, no account, no data leaves your browser
- 3 map style modes: Streets · Satellite · Outdoors

## Tech Stack

- Mapbox GL JS v2.15.0
- @mapbox/mapbox-gl-geocoder v5.0.1
- Vanilla JS + CSS custom properties
- Cloudflare Pages (hosting)

## Project Structure

```
lodestamp/
├── index.html       ← Marketing landing page (CRO-optimized, JSON-LD schema)
├── app.html         ← The Lodestamp application
├── robots.txt       ← AI crawler access (GPTBot, ClaudeBot, PerplexityBot, etc.)
├── llms.txt         ← AI context file for citation optimization
├── sitemap.xml      ← XML sitemap for both pages
├── _redirects       ← Cloudflare Pages routing
├── _headers         ← Cloudflare Pages security headers
└── README.md        ← This file
```

## Local Development

Open `index.html` or `app.html` directly in any browser. No build step required.

For a local server:

```bash
npx serve .
# or
python3 -m http.server 3000
```

## Deployment (Cloudflare Pages)

```bash
# First time
npx wrangler pages project create lodestamp
npx wrangler pages deploy . --project-name lodestamp

# Updates
git push origin main
# Cloudflare auto-deploys on push if connected via dashboard
```

Connect via Cloudflare Dashboard:
- dash.cloudflare.com → Pages → lodestamp → Settings → Builds & Deployments
- Connect GitHub → BigSlendr/wanderlog → main branch
- Build command: *(leave empty — static site)*
- Build output: `/` (root)

## Launch Checklist

### Pre-Launch
- [ ] Connect GitHub repo to Cloudflare Pages dashboard
- [ ] Verify custom domain (optional)
- [ ] Test all 3 map styles on mobile
- [ ] Test geocoder search on iOS Safari
- [ ] Verify localStorage persistence across page refresh
- [ ] Run Lighthouse audit (target: 95+ Performance, 100 Accessibility)
- [ ] Submit sitemap to Google Search Console
- [ ] Submit sitemap to Bing Webmaster Tools

### Launch Day
- [ ] Post to r/solotravel — "Built a free travel journal with no account required"
- [ ] Post to r/webdev — "I built a Mapbox travel journal in vanilla JS"
- [ ] Post to r/digitalnomad — framed around bucket list use case
- [ ] Tweet/X thread: problem → solution → demo GIF
- [ ] Submit to Product Hunt (schedule for Tuesday–Thursday 12:01am PST)
- [ ] Post on LinkedIn: founder story angle (By MAM Studio)
- [ ] Add to personal portfolio on bymamstudio.com

### Post-Launch
- [ ] Monitor Cloudflare Analytics for traffic
- [ ] Check Google Search Console for indexing
- [ ] Test AI citation: search "free travel journal no account" in ChatGPT, Perplexity
- [ ] Gather feedback from first 10 users

## Built By

[By MAM Studio](https://bymamstudio.com) — brand architecture & web systems.

## License

MIT
