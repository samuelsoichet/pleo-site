# PLEO — Landing Page

> "When your superpowers are fading."

## What is this?

Placeholder landing page for PLEO (myeolp.com) — the end-of-life preferences app.

## Deploy

1. Push to GitHub
2. Connect repo to Vercel
3. Add custom domain: myeolp.com
4. DNS: Point A record to Vercel (76.76.21.21) + CNAME www to cname.vercel-dns.com

## Tech

- Plain HTML + Tailwind CDN (no build step)
- Google Fonts (Nunito + DM Sans)
- Security headers via vercel.json

## TODO

- [ ] Connect email signup to real backend (Supabase or n8n webhook)
- [ ] Add PLEO character illustration (replace SVG placeholder)
- [ ] OG image
- [ ] Favicon
- [ ] Connect myeolp.com domain in GoDaddy
