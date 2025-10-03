# Appisoul Web

A modern, fast landing page scaffolded with Tailwind (CDN) to keep this repo light. You can drop it onto any static host (S3/CloudFront, Netlify, Vercel static) or serve via Nginx.

## Quick start

Open `web/index.html` in a browser or serve locally.

```bash
python3 -m http.server -d web 5173
# then open http://localhost:5173
```

## Customize
- Replace hero and showcase images.
- Update brand colors in the Tailwind config block in `index.html`.
- Edit copy for features, pricing, and FAQ.
- Swap the favicon in `web/img/favicon.svg` and add `web/img/og.png`.

## Production hardening (optional)
- Replace Tailwind CDN with a build step and purge.
- Add analytics (`defer`) and CSP headers.
- Optimize images and serve from a CDN.
