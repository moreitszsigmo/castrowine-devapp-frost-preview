# Castro Wine demo

A small, unofficial wine-shop experiment. This repository is separate from the live Castro Wine website.

## Local development
```bash
npm install
npm run dev
```

## Current demo
- Bottle library with search and status filters
- Add/edit bottle workflow
- Image selection preview
- Draft/publish toggle
- Browser-local demo data (localStorage)

AI copy generation is currently a clearly labelled placeholder. No API keys or production services are connected yet.

## Deployment direction
Static frontend on Cloudflare Pages; AI and persistent data will be added through a separate Cloudflare Worker and D1 database after the UI is reviewed.
