# sotoonlabs.github.io

The SOTOON Labs website: one static page served by GitHub Pages. Plain HTML and CSS, no framework, no build step, no JavaScript.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole page: Home, Services, Projects, Our Approach, Contact |
| `css/styles.css` | All styling. Colours, spacing and type sizes are set once at the top (`:root`) |
| `assets/logo.svg` | The SOTOON Labs logo (header and browser tab icon), cropped from the master logo file |
| `CNAME` | The custom domain, `sotoonlabs.com` |
| `assets/logo-512.png`, `assets/apple-touch-icon.png` | PNG copies of the logo (search results, phone home screens) |
| `assets/og-image.png` | The 1200 x 630 picture shown when the site is shared on LinkedIn and other sites |
| `robots.txt`, `sitemap.xml` | Let search engines crawl the site and find its one page. Update `lastmod` in the sitemap when the content changes |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are, without a Jekyll build |

## Edit the site

1. Change the text in `index.html` (each section is a `<section>` with an `id` that the navigation links to).
2. Open `index.html` in a browser to check it. No server or install is needed.
3. Publish as described under Deploy (one commit replaces the old version). GitHub Pages updates in a minute or two.

Writing rules: short sentences, no em dashes, no claims that cannot be backed up, no client names, product names or personal details.

Layout rule: every block of text starts on the same left edge (`.container`). Do not indent sections or put labels in a side column.

## Search and sharing

The `<head>` of `index.html` holds the title, description, canonical address, sharing tags (Open Graph) and the Organization / WebSite structured data (JSON-LD), with the official LinkedIn and GitHub links in `sameAs`. Keep them in step with the page text when it changes.

## Add a project or case study

The Projects section is a short paragraph naming the areas of work. To add a named project later, add a paragraph or a short `<h3>` + `<p>` under it, in the same `.container` so it keeps the left edge.

For a project that needs its own page, create `projects/<name>.html` (copy the `<head>`, header and footer from `index.html`, and link the stylesheet and logo as `../css/styles.css` and `../assets/logo.svg`), then link to it from the Projects section.

## Deploy

GitHub Pages publishes the `main` branch from the repository root (Settings > Pages). Nothing else is needed.

Only the current version is kept: each update replaces the history with one new commit (author "SOTOON Labs"), so earlier versions are not available in the repository:

```bash
git checkout --orphan new && git add -A && git commit -m "SOTOON Labs website"
git branch -D main && git branch -m main && git push --force origin main
```

## Domain

The site is served at https://sotoonlabs.com/. The `CNAME` file sets this domain; keep it in every version.
