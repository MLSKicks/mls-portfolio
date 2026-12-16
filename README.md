Mark L Simmonds — Portfolio & Blog

A lightweight, fast personal portfolio and blog built with Astro. Static by default, content written in Markdown/MDX, deployed on Cloudflare Pages.

Live site: https://mlsimmonds.com

Goals
Ship minimal JavaScript and score well on Core Web Vitals
Keep content in the repo, versioned with Git (no database, no CMS)
Rebuild modern web dev skills with a real, deployed project
Tech Stack
Area	Choice
Framework	Astro (TypeScript, strict mode)
Styling	Tailwind CSS (or plain CSS, update if so)
Content	Markdown / MDX via Astro content collections
Search	Pagefind (planned)
Hosting	Cloudflare Pages
Tooling	pnpm, Biome or ESLint + Prettier
Getting Started

Requirements: Node.js (current LTS), pnpm, Git.

bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
pnpm install
pnpm dev

The dev server runs at http://localhost:4321.

Scripts
Command	What it does
pnpm dev	Start the local dev server
pnpm build	Build the production site to dist/
pnpm preview	Preview the production build locally
pnpm astro check	Type-check .astro and TS files
Project Structure
text
.
├── public/                 # Static assets served as-is (favicon, robots.txt)
├── src/
│   ├── components/         # Reusable .astro components (and any islands)
│   ├── content/
│   │   ├── blog/           # Blog posts (.md / .mdx)
│   │   └── projects/       # Portfolio case studies
│   ├── content.config.ts   # Collection schemas (Zod)
│   ├── layouts/            # Shared page layouts
│   ├── pages/              # File-based routes
│   └── styles/             # Global styles
├── astro.config.mjs
├── package.json
└── tsconfig.json
Writing a Blog Post
Add a new file in src/content/blog/, for example my-first-post.md.
Include the required frontmatter (defined in src/content.config.ts):
md
---
title: "My First Post"
description: "A short summary used for SEO and previews."
pubDate: 2026-01-01
tags: ["astro", "web"]
draft: false
---

Post content goes here.
Commit and push. The site rebuilds and deploys automatically.
Deployment

Deployed on Cloudflare Pages, connected to this repo.

Build command: pnpm build
Output directory: dist
Production branch: main
Every other branch and pull request gets its own preview URL.

The canonical URL is set as site in astro.config.mjs, since the sitemap, RSS feed, and canonical tags depend on it.

Roadmap
[ ] Base layout, navigation, home and about pages
[ ] First deploy to *.pages.dev
[ ] Blog content collection, post pages, and tags
[ ] RSS feed, sitemap, SEO and Open Graph metadata
[ ] Projects section with case studies
[ ] Custom domain connected
[ ] Search with Pagefind
[ ] Accessibility and Lighthouse pass
[ ] Contact form via a serverless endpoint
[ ] Analytics (privacy-friendly)
License

Code is released under the MIT License. Blog and project content is © Your Name, all rights reserved.