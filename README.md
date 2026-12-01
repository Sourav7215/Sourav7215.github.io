# Sourav Patra — Data Analyst Portfolio

A single-page portfolio site built with plain HTML, CSS and JavaScript (no build tools, no frameworks — works anywhere, including GitHub Pages).

## What's inside

```
index.html                 → the whole site (one page)
assets/css/style.css       → all styling
assets/js/script.js        → mobile nav + back-to-top behavior
assets/img/                → profile photo, dashboard screenshots, certificate images
assets/files/               → downloadable resume PDF
```

## How to deploy this to GitHub Pages (free hosting)

### Option A — using the GitHub website (no terminal needed)

1. Go to https://github.com/new and create a new repository.
   - Name it `portfolio` (or anything you like — if you name it `sourav7215.github.io` exactly, your site URL will be the shortest possible: `https://sourav7215.github.io`).
   - Keep it **Public**.
   - Don't initialize with a README (you already have one here).
2. On the new empty repo's page, click **"uploading an existing file"**.
3. Drag and drop *everything inside this `portfolio` folder* (index.html, the `assets` folder, this README) into the upload box. Make sure the folder structure is preserved (assets/css, assets/js, assets/img, assets/files should all be sub-folders of the repo root, not zipped).
4. Click **Commit changes**.
5. Go to the repo's **Settings** tab → **Pages** (left sidebar).
6. Under "Build and deployment" → Source, choose **Deploy from a branch**.
7. Under Branch, choose **main** and folder **/(root)**, then **Save**.
8. Wait 1–2 minutes, then refresh — GitHub will show your live URL at the top of the Pages settings, something like:
   `https://sourav7215.github.io/portfolio/`

### Option B — using Git from your computer (if you have Git installed)

```bash
# 1. Create a new repository on github.com first (see step 1 above), then:
cd path/to/portfolio
git init
git add .
git commit -m "Initial portfolio site"
git branch -M main
git remote add origin https://github.com/Sourav7215/portfolio.git
git push -u origin main
```

Then enable GitHub Pages the same way as steps 5–8 above.

## Updating the site later

- **Content changes** (text, links, new project): edit `index.html` directly — it's plain HTML, readable top to bottom, organized by section (Hero, About, Skills, Projects, Experience, Certifications, Contact).
- **Colors / fonts / spacing**: edit `assets/css/style.css` — all colors are defined once at the top under `:root` (e.g. `--teal`, `--amber`, `--coral`, `--ink`), so changing a value there updates it everywhere.
- **New project screenshot or certificate**: drop the image into `assets/img/`, then reference it with an `<img src="assets/img/your-file.png">` tag in the matching section of `index.html`.
- After any edit, commit and push (or re-upload via the GitHub website) — GitHub Pages redeploys automatically within a minute or two.

## Notes

- The site is fully responsive (desktop, tablet, mobile) and has a mobile hamburger menu.
- The "Download resume" button links to `assets/files/Sourav_Patra_Data_Analyst_Resume.pdf`. Replace that file (keep the same name, or update the link in `index.html`) whenever you update your resume.
- Fonts (Sora, Inter, JetBrains Mono) load from Google Fonts via a CDN link in `index.html` — no local font files needed.
