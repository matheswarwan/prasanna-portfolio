# Deployment Instructions — Prasanna Portfolio

## Cloudflare Pages (Recommended)

The portfolio is a **single static HTML file** — no build step required. Cloudflare Pages hosts it for free.

### Option A: Deploy via Cloudflare Dashboard (easiest)

1. Go to [dash.cloudflare.com](https://dash.cloudflare.com) → **Pages** → **Create a project**
2. Choose **"Upload assets"** (direct upload, no Git required)
3. Drag and drop the entire **`Prasanna Portfolio`** folder (or just `index.html` if you haven't added other assets yet)
4. Click **Deploy site**
5. Your site is live at `https://<project-name>.pages.dev`

### Option B: Deploy via Git (recommended for ongoing updates)

1. Create a GitHub repository (public or private)
2. Push the project folder:
   ```bash
   cd "/Users/matheswarankanagarajan/Desktop/SideQuest/Prasanna Portfolio"
   git init
   git add index.html
   git commit -m "Initial portfolio"
   git remote add origin https://github.com/YOUR_USERNAME/prasanna-portfolio.git
   git push -u origin main
   ```
3. In Cloudflare Pages dashboard → **Create a project** → **Connect to Git**
4. Select your repository
5. Build settings:
   - **Framework preset**: None
   - **Build command**: *(leave empty)*
   - **Build output directory**: `/` (or `.`)
6. Click **Save and Deploy**

Future updates: just `git push` — Cloudflare auto-deploys on every push.

### Option C: Wrangler CLI

```bash
npm install -g wrangler
wrangler login
wrangler pages deploy . --project-name prasanna-portfolio
```

---

## Custom Domain (optional)

1. In Cloudflare Pages → your project → **Custom domains**
2. Add your domain (e.g., `prasanna.dev` or `prasannak.com`)
3. If your domain is registered with Cloudflare, DNS is set automatically
4. If external registrar: add a CNAME record pointing to `<project>.pages.dev`
5. SSL/HTTPS is automatic — Cloudflare issues a certificate

---

## Adding a Headshot

Before deploying, optionally add your photo:

1. Create an `assets/` folder next to `index.html`
2. Add your headshot as `assets/headshot.jpg` (or `.webp` for better compression)
3. In `index.html`, find this block and uncomment the `<img>` tag:
   ```html
   <!-- <img src="assets/headshot.jpg" alt="Prasanna Kalyanasundaram" /> -->
   ```
4. Remove or delete the `.headshot-placeholder` div below it
5. Recommended image: portrait orientation, at least 600×800px, face clearly visible at top

---

## Performance Notes

- **Fonts**: Loaded from Google Fonts CDN — first load has a tiny FOUT; acceptable for a portfolio
- **No dependencies**: Zero npm packages, zero build tools, zero JavaScript frameworks
- **Lighthouse score**: Expected 90+ across all metrics
- **File size**: ~15–20KB HTML (before any images)

---

## Updating Content

Everything lives in `index.html`. Key areas to update:

| What to change | Search for in HTML |
|---|---|
| Your tagline / availability | `.hero-eyebrow` text |
| Bio paragraphs | `.about-body p` elements |
| Project cards | `.card` elements in the bento section |
| Certifications | `.cert-card` elements |
| Contact links | Footer `<a>` tags |
| Social links | Footer `<nav class="footer-links">` |
