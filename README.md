# Live to Learn — Costa Rica Study Abroad

Single-page landing site for Live to Learn’s inaugural 2027 Costa Rica program (Cotter High School cohort).

**Live site:** https://sam-dev-site.github.io/live-to-learn/

## Edit the site

1. Open `index.html` in any text editor — all copy lives there.
2. Swap images in the `images/` folder (keep filenames the same, or update paths in `index.html`).
3. Commit and push to `main`. GitHub Pages redeploys in about a minute.

## Deploy (GitHub Pages)

1. Open **https://github.com/sam-dev-site/live-to-learn/settings/pages**
2. Under **Build and deployment → Source**, choose **GitHub Actions** (not “Deploy from a branch” unless you prefer that).
3. After the **Deploy to GitHub Pages** workflow runs once (push to `main` triggers it), the site is live at **https://sam-dev-site.github.io/live-to-learn/**

If you see a 404, Pages is not enabled yet or the workflow has not finished (check the **Actions** tab).

## Future custom domain

When a domain is registered (e.g. `livetolearn.com`), add a `CNAME` file at the repo root with that hostname and point DNS to GitHub Pages.
