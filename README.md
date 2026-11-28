# Show Papi (`showpapi-site`)

Official website for the **Show Papi** children's picture-book series by **Peter Joseph Batista (Papi)**, live at [https://showpapi.com](https://showpapi.com).

## Tech Stack & Deployment
- **Framework:** Astro (`^7.0.0`, `"type": "module"`)
- **Hosting & CI/CD:** GitHub Pages — pushing to `main` or running the deployment workflow manually builds with `npm run build` (`astro build`) and deploys `dist/`.
- **DNS & SSL:** Managed by Cloudflare with universal edge SSL and a 301 redirect from `www.showpapi.com` to `https://showpapi.com`.

## Repository Structure
```text
showpapi-site/
├── docs/
│   ├── Show_Papi_Art_Bible_v2.1.md       # Previous Art Bible revision
│   └── Show_Papi_Art_Bible_v3.0.md       # Finalized brand, 2D style, scale & production specs
├── public/
│   └── images/                           # Static assets served at /images/...
│       ├── abcs-cover.png                # Book 1 cover ("I'll Show Papi… I Know My ABCs")
│       ├── show-papi-logo.png            # Official transparent RGBA cloud emblem logo
│       ├── Show_Papi_Master_Standing_Lineup_Transparent.png  # 2048×2048 RGBA scale lineup
│       ├── papi-character.png            # Transparent RGBA standalone Papi portrait
│       ├── sophia-character.png          # Standalone Sophia character portrait
│       └── gabi-character.png            # Standalone Gabi character portrait
├── src/
│   └── pages/
│       └── index.astro                   # Main homepage
└── package.json
```

## Locked Art Bible v3.0

The complete visual system is documented in [`docs/Show_Papi_Art_Bible_v3.0.md`](docs/Show_Papi_Art_Bible_v3.0.md).

All series artwork uses warm, authentic flat 2D linework and smooth cel-shading with no 3D rendering, painterly or airbrushed gradients, individual hair-strand noise, or paper/fabric grain. Master character, lineup, and logo assets remain transparent RGBA assets; print pages and covers use Production Cream as the full canvas and bleed color.

The recurring character tags are `@Papi`, `@Sophia`, and `@Gabi`. Papi is the full-frame adult anchor, Sophia stands at roughly half Papi's height, and Gabi stands at roughly one-third Papi's height. Standing characters share one ground plane and maintain locked wardrobe, proportion, facial, and scale specifications.

### Locked Color Palette

| Role | Name | Hex | RGB |
| :--- | :--- | :--- | :--- |
| Primary Blue | Warm Sky Blue | `#3A7CA5` | `(58, 124, 165)` |
| Sunny Yellow | Soft Sun Yellow | `#F4C430` | `(244, 196, 48)` |
| Coral / Warm Red | Soft Coral | `#E07A5F` | `(224, 122, 95)` |
| Fresh Green | Soft Sage | `#81B29A` | `(129, 178, 154)` |
| Background Canvas | Production Cream | `#F7EFDD` | `(247, 239, 221)` |
| Shadow / Neutral | Warm Taupe | `#A89F91` | `(168, 159, 145)` |
| Text / Dark | Deep Charcoal | `#2C3E50` | `(44, 62, 80)` |

## Local Development
```bash
npm install
npm run dev      # Starts local dev server at http://localhost:4321
npm run build    # Builds production site to ./dist
```

## Copyright
`Copyright © 2008, 2026 by Peter Joseph Batista. All rights reserved.`