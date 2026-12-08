# Shubhashish Studio — Production Website

> **23 Years of Wedding & Portrait Photography** (`https://shubhashishstudio.com/`)  
> Clean, pre-built static production bundle ready for direct Hostinger Git deployment (`public_html`).

---

## Repository Structure

```text
.
├── .htaccess               # Apache SPA rewrite, gzip compression & cache headers
├── index.html              # Production entry point with Open Graph & SEO metadata
├── robots.txt              # Search crawler policy & sitemap pointer
├── sitemap.xml             # XML sitemap
├── logo.png                # Brand logo & social preview image
├── favicon.png             # Browser favicon
├── apple-touch-icon.png    # iOS home screen icon
├── assets/
│   ├── index-DwpAmbz7.css  # Compiled production stylesheet
│   └── index-OOK_sU3f.js   # Compiled production bundle
└── images/
    └── portfolio/          # 36 optimized WebP portfolio photographs (engagement, maternity, portrait, prewedding, wedding)
```

---

## Deploying on Hostinger (Git Integration)
1. In **hPanel → Advanced → Git**, connect this repository (`main` branch).
2. Set the deployment directory to `public_html` (leave blank if deploying straight to root `public_html`).
3. Click **Deploy** — `.htaccess` automatically handles client-side routing, GZIP compression, and long-term asset caching.
