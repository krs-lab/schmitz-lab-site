# Schmitz Lab Website

Source codes for the website of the **Schmitz Lab** at the University of Delaware. We study Clp proteases and proteostasis in mycobacteria using structural biology, biochemistry, and molecular microbiology. Alongside the bench work, we are expanding our computational and bioinformatics effort, by combining structure prediction, structural comparison, and experimental validation to generate and test hypotheses about protein function.

**Live site:** https://krs-lab.github.io/schmitz-lab-site/

## Built with

- [Hugo](https://gohugo.io/) static site generator, extended edition, pinned to v0.123.7 in the deploy workflow
- Custom theme: `themes/schmitz-lab-theme`
- SCSS for styling (`assets/scss`)
- Hosted on GitHub Pages, deployed with GitHub Actions (`.github/workflows`)

## Run locally

1. Install [Hugo extended](https://gohugo.io/installation/) v0.123.7, the same version the deploy workflow uses, so local and live builds match.
2. Clone the repo and start the dev server:

   ```bash
   git clone https://github.com/krs-lab/schmitz-lab-site.git
   cd schmitz-lab-site
   hugo server
   ```

3. Open http://localhost:1313/schmitz-lab-site/. The page reloads as you edit. If port 1313 is in use, use the address Hugo prints in the terminal.

To check that the site builds without errors (output goes to `public/`, which is not what gets deployed):

```bash
hugo
```

Use `hugo server` for previewing changes, since a plain build points links at the live site.

## Deployment

Pushing to the `main` branch triggers the "Deploy Hugo site to Pages" workflow (`.github/workflows`), which builds the site with Hugo (`--gc --minify`) and publishes it to GitHub Pages. Changes usually appear within a few minutes.

## Adding publication

Edit `content/publications/_index.md` and copy an existing entry. To put it on the research timeline, give the `<li>` two attributes:

```html
<li data-arc="ndegron" data-date="2026-11">
```

- `data-arc` is the thread: `rtk`, `clpxp`, `adep`, `ndegron`, `legionella` or `collab`. Leave it off to keep the paper in the list but off the timeline.
- `data-date` is `YYYY-MM` (the publication month).

The timeline builds itself from these entries, and its range extends to the newest year automatically. To add a new thread, add a row to `THREADS` in `layouts/shortcodes/research-arc.html` and a `--arc-<key>` colour in `assets/scss/main.scss`.

## Adding or updating photo

Photos live in `static/images/people/`. Each person's photo is set by the `photo:` line of their entry in `content/people/_index.md`. Do not edit anything in `public/`, because it is build output, is not tracked by Git, and is regenerated on every build.

**Update an existing photo** (keep the same filename):

```
cp public/images/people/Buehler.jpg static/images/people/Buehler.jpg
git add static/images/people/Buehler.jpg
git commit -m "Update student photo"
git push
```

**Add a photo for someone who has the placeholder:**

1. Copy the image into `static/images/people/` (e.g. `Lastname.jpg`).
2. In `content/people/_index.md`, change that person's `photo: "placeholder.png"` to `photo: "Lastname.jpg"`.
3. Commit and push both files:

```
git add static/images/people/Lastname.jpg content/people/_index.md
git commit -m "Add Lastname photo"
git push
```

## Google Search Console / SEO

The site is registered in Google Search Console as a URL-prefix property:
`https://krs-lab.github.io/schmitz-lab-site/`

### Ownership verification
- Method: HTML file
- File: `static/google34d9585bbb78f36d.html`
- **Do not delete this file.** Removing it un-verifies the property.
- Hugo copies `static/` to the site root, so the file is served at
  `https://krs-lab.github.io/schmitz-lab-site/google34d9585bbb78f36d.html`

### How it was set up
1. Add a property in Search Console (https://search.google.com/search-console) using the URL prefix above (keep the trailing slash).
2. Choose the **HTML file** verification method and download the file.
3. Put the file in `static/`, commit, and push.
4. Wait for the GitHub Pages deploy, open the file's URL to confirm it loads, then click **Verify**.

### Requesting indexing
1. In Search Console, paste a page URL into the top search bar and let it inspect.
2. Click **Request indexing**.
3. Repeat for the homepage and the main pages (`/research/`, `/people/`, `/publications/`, `/resources/`). Do this again after major new pages are added.

### Sitemap
- Hugo generates it automatically at `https://krs-lab.github.io/schmitz-lab-site/sitemap.xml`
- Submit `sitemap.xml` under **Sitemaps** in Search Console.

### Checking indexing status
- Google search: `site:krs-lab.github.io/schmitz-lab-site`
- Search Console: **Pages** report shows what is indexed and why anything is excluded.

### Tips
- Indexing can take a few days to a few weeks.
- Inbound links help (UD department page, PI profile, Google Scholar, ORCID).
- Keep a descriptive `<title>` and `<meta name="description">` on each page.

## Contact

Karl R. Schmitz, PhD, schmitzk@udel.edu  
Departments of Biological Sciences and Department of Chemistry & Biochemistry, University of Delaware, Newark, DE 19716

