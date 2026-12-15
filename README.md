# torinwiebelt.github.io
Personal website, portfolio, and technical blog.

## Local development

Use Node.js 22.23.4 or newer and npm 9.6.5 or newer. From the repository directory:

```sh
npm ci
npm run dev -- --background
```

Open the URL printed by Astro (normally `http://localhost:4321`). Manage the background server with:

```sh
npm run astro -- dev status
npm run astro -- dev logs
npm run astro -- dev stop
```

Build and preview the production site with:

```sh
npm run build
npm run preview
```

Stop the preview with Ctrl+C. Build output is written to the ignored `dist/` directory.

## Updating the site

- Edit profile information, social links, and portfolio entries in `src/data/site.ts`.
- Edit the homepage introduction in `src/pages/index.astro`.
- Shared navigation and metadata live in `src/layouts/SiteLayout.astro`.
- The responsive dark theme lives in `src/styles/global.css`.

## Writing a blog post

Add a Markdown file to `src/content/blog/`, using `first-post.md` as a draft template:

```yaml
---
title: 'Your post title'
description: 'A short summary for the blog index and page metadata.'
pubDate: 2026-12-15
draft: true
---
```

Write the post below the frontmatter. Update the publication date and set `draft: false` when ready to publish. Drafts are excluded from the homepage, blog index, and generated routes, including in local development. The filename determines the URL: `rendering-notes.md` becomes `/blog/rendering-notes/`.

Published posts appear newest first. `pubDate` controls the displayed date and order; it does not schedule publication. A build is required for changes to appear on GitHub Pages.

## Deployment

The workflow in `.github/workflows/deploy.yml` builds and deploys pushes to `main`. It can also be run manually from GitHub Actions. The repository's Pages source must be set to **GitHub Actions**.

Production URL: <https://torinwiebelt.github.io/>.
