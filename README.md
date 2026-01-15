# hayat01sh1da.github.io

Static blog powered by GitHub Pages + Jekyll.

## Quick start

1. Install dependencies once:
    ```bash
    bundle install
    ```
2. Run a preview server with hot reload:
    ```bash
    bundle exec jekyll serve
    ```
3. Visit http://localhost:4000 to inspect the site.

## Writing posts

- Duplicate `_posts/2026-01-16-welcome-to-the-lab.md` and rename it using `YYYY-MM-DD-title.md`.
- Update the front matter (`title`, `description`, `tags`) and write using Markdown.
- Commit + push to the `master` branch—GitHub Pages rebuilds automatically.

## Project layout

```
├── _config.yml         # Global site settings, navigation, plugins
├── _layouts/           # HTML templates for pages and posts
├── _includes/          # Reusable snippets (e.g., post cards)
├── _posts/             # Markdown blog posts
├── assets/css/main.css # Custom styling
├── index.md            # Homepage with hero + recent posts
└── about.md            # About page
```

## Deployment

Push to `master` and wait for GitHub Pages to finish building (usually <1 min). The site will be live at https://hayat01sh1da.github.io.
