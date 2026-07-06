# Drivetrain Digest

A static car-news-and-reviews blog. No build step, no framework, no paid hosting required.

## What's here

- `index.html` — homepage with article grid
- `articles/` — 6 long-form articles (buying guides, comparisons, maintenance)
- `about.html`, `privacy.html`, `contact.html` — trust pages (privacy.html is required for AdSense)
- `css/style.css` — all styling
- `robots.txt`, `sitemap.xml`, `ads.txt` — SEO/ad plumbing (contain placeholder URLs, see below)

## 1. Deploy for free (GitHub Pages)

1. Create a free GitHub account if you don't have one: https://github.com/signup
2. Create a new **public** repository (any name — it becomes part of your free URL).
3. Upload this whole folder to that repository (drag-and-drop on github.com works, or `git push` if you're comfortable with git).
4. In the repo, go to **Settings > Pages**.
5. Under "Build and deployment", set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`. Save.
6. Wait ~1 minute. Your site will be live at:
   `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/`

That's it — no payment info needed anywhere in this flow.

## 2. Before going live, fill in these placeholders

- `privacy.html` — replace the `[FILL IN ...]` bracketed notes with your actual ad network name and date.
- `contact.html` — replace `[REPLACE WITH YOUR EMAIL ADDRESS...]` with a real contact email (required for AdSense trust review).
- `robots.txt` and `sitemap.xml` — replace `YOUR-USERNAME` and `YOUR-REPO` with your actual GitHub Pages URL from step 1.6 above.

## 3. Applying for ads (you need to do this part personally)

1. Sign up at https://www.google.com/adsense — this requires your real name, address, and payout details, so it has to be you, not an agent or teammate.
2. Add the site URL from step 1.6.
3. Once approved, AdSense gives you a snippet and an `ads.txt` line — paste the `ads.txt` line into `ads.txt` (replacing the placeholder), and paste the ad code into the `<div class="ad-slot">...</div>` spots in each article (there's one per article, mid-content).
4. Until approved, leave the `ad-slot` divs as-is — they're just visual placeholders and don't hurt anything.

## 4. Handing off to a team

This is a plain static site — no build tools, no dependencies, no framework lock-in. To hand off:

- Give them push access to the GitHub repo (Settings > Collaborators), or transfer repo ownership.
- Everything is editable directly in `.html` files — no compile step. Editing `articles/*.html` or `index.html` and pushing to `main` auto-redeploys via GitHub Pages within about a minute.
- Shared styling lives only in `css/style.css`.

## Notes on content

The 6 published articles are original, evergreen buying/ownership-advice content (not scraped, not thin/AI-filler spam) written to hold up over time without needing frequent updates. Keep new additions in that spirit — genuinely useful content is both what ad networks require for approval and what actually earns search traffic.
