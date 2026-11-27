# Show Papi (`showpapi-site`)

Official website for the **Show Papi** children's picture-book series by **Peter Joseph Batista (Papi)**, live at [https://showpapi.com](https://showpapi.com).

## Tech Stack & Deployment
- **Framework:** Astro (`^7.0.0`, `"type": "module"`)
- **Hosting & CI/CD:** Cloudflare Pages (`showpapi-site.pages.dev`) — pushing to `main` automatically runs `npm run build` (`astro build`) and deploys `dist/`.
- **DNS & SSL:** Managed by Cloudflare with universal edge SSL and a 301 redirect from `www.showpapi.com` to `https://showpapi.com`.

## Repository Structure
```text
showpapi-site/
├── docs/
│   ├── Show_Papi_Art_Bible_v2.1.md       # Locked brand, color, scale & prompt specs
│   └── Show_Papi_Art_Bible_v2.1.pdf      # Printable PDF reference of Art Bible v2.1
├── public/
│   └── images/                           # Static assets served at /images/...
│       ├── abcs-cover.png                # Book 1 cover ("I'll Show Papi… I Know My ABCs")
│       ├── show-papi-logo.png            # Official transparent RGBA cloud emblem logo
│       ├── Show_Papi_Master_Standing_Lineup_Transparent.png  # 2048×2048 RGBA scale lineup
│       ├── Show_Papi_Master_Standing_Lineup_Transparent.svg  # 2048×2048 RGBA SVG lineup
│       ├── papi-character.png            # Transparent RGBA standalone Papi portrait
│       ├── sophia-character.png          # Standalone Sophia character portrait
│       ├── gabi-character.png            # Standalone Gabi character portrait
│       └── og-cover.png                  # Open Graph social share card (1200×630 px)
├── src/
│   └── pages/
│       └── index.astro                   # Main homepage
└── package.json
```

## Locked Art Bible v2.1 Color Palette

| Role | Name | Hex |
| :--- | :--- | :--- |
| Primary Blue | Warm Sky Blue | `#3A7CA5` |
| Sunny Yellow | Soft Sun Yellow | `#F4C430` |
| Coral / Warm Red | Soft Coral | `#E07A5F` |
| Fresh Green | Soft Sage | `#81B29A` |
| Background Canvas | Production Cream | `#F7EFDD` |
| Shadow / Neutral | Warm Taupe | `#A89F91` |
| Text / Dark | Deep Charcoal | `#2C3E50` |

## Local Development
```bash
npm install
npm run dev      # Starts local dev server at http://localhost:4321
npm run build    # Builds production site to ./dist
```

## Copyright
`Copyright © 2008, 2026 by Peter Joseph Batista. All rights reserved.`