# AJDominic — Official Artist Website

Live site: [ajdominic.com](https://ajdominic.com) *(update once domain is connected)*

---

## Stack

Pure HTML + Tailwind CSS (CDN). No build step. No dependencies.

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire website |
| `1.webp` | Hero image (high-res) |
| `.nojekyll` | Tells GitHub Pages to skip Jekyll |

## Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Under **Source**, select **Deploy from a branch**
4. Choose branch: `main` (or `master`) · folder: `/ (root)`
5. Click **Save**
6. Your site will be live at `https://<your-username>.github.io/<repo-name>/`

### Custom Domain (optional)
1. In **Settings → Pages → Custom domain**, enter your domain (e.g. `ajdominic.com`)
2. At your DNS provider, add:
   - `A` records pointing to GitHub's IPs:
     ```
     185.199.108.153
     185.199.109.153
     185.199.110.153
     185.199.111.153
     ```
   - Or a `CNAME` record: `www` → `<your-username>.github.io`
3. Check **Enforce HTTPS** once DNS propagates (~24 hrs)

## Local Preview

Just open `index.html` directly in any browser — no server needed.
