# RMAA Holdings — CEO Blog

This is the source for the RMAA Holdings CEO Blog, built with [Hugo](https://github.com/gohugoio/hugo) and deployed to [Vercel](https://vercel.com).

The site replaces the previous Blogger-hosted version at [ceo.rmaa.pk](https://ceo.rmaa.pk).

## Contents

- `content/post/` — the 5 posts (rewritten as Hugo markdown)
- `layouts/_default/` — base, list, and single templates
- `static/css/style.css` — site styling
- `hugo.toml` — Hugo configuration (baseURL `https://ceo.rmaa.pk/`)
- `vercel.json` — Vercel build config (`hugo --minify`, output dir `public`)

## Build locally

```bash
hugo --minify
```

The static site is generated into `public/`. To preview:

```bash
hugo server
```

## Deployment

The repo is connected to Vercel (framework: `hugo`). Importing the GitHub repo into Vercel will build with `hugo --minify` and publish the `public/` directory.

## Posts

1. Acoustics AI: Air-Gapped CNC Spindle Protection on ESP32-S3
2. Building a 100% AI K-Pop Group From Scratch
3. DOTNXS (.nxs): Single-File LLM & Dataset Archive in C++17 + Python
4. Launching DMCPS MCP Runner — Full File System & S3 Tool Runner on Apify Store
5. VectorVision: AI-Friendly Vector & 3D Scene Formats in C++20
