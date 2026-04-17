# Instructions for Prasanna

## Preview the site locally

Open `index.html` directly in any browser — no server needed:
```
double-click index.html
```
Or in Terminal:
```bash
open "/Users/matheswarankanagarajan/Desktop/SideQuest/Prasanna Portfolio/index.html"
```

---

## Add your headshot

1. Get a portrait photo of yourself (professional, good lighting)
2. Create an `assets/` folder next to `index.html`
3. Save your photo as `assets/headshot.jpg`
4. Open `index.html` and find this comment block (~line 390):
   ```html
   <!-- Replace src with your actual photo path -->
   <!-- <img src="assets/headshot.jpg" alt="Prasanna Kalyanasundaram" /> -->
   ```
5. Remove the `<!--` and `-->` to uncomment the `<img>` tag
6. Delete the `<div class="headshot-placeholder">...</div>` block below it

---

## Customize content

All content is in `index.html`. Use Find (Cmd+F) to locate sections:

- **Hero tagline** → search `"Open to new engagements"` (change availability status)
- **About bio** → search `"14 years of industry experience"` (first paragraph)
- **Project cards** → search `class="card col-2"` for wide cards, `class="card"` for regular ones
- **Footer contact** → search `"footer-links"` for the social/contact links

---

## Things you might want to change

1. **Availability status** — The green dot in the hero says "Open to new engagements." Change or remove this when you're not available.

2. **LinkedIn URL** — Verify `linkedin.com/in/pkal1990/` is your current LinkedIn handle. It appears in the footer.

3. **Color accent** — The amber/gold (`#C09040`) runs throughout. If you ever want a different accent color, find-replace `#C09040` with your preferred color, and also update `#D4A84E` (lighter variant) and the rgba values in the `:root` variables block.

4. **Add more projects** — Copy any `.card` element in the work section and paste it. Use `col-2` class for a wide card, `row-2` for a tall one, or no extra class for a regular size.

---

## Deploy to Cloudflare Pages

See `deployment-instructions.md` for full details. The short version:

1. Go to [dash.cloudflare.com](https://dash.cloudflare.com) → Pages
2. Create project → Upload assets → drag your project folder
3. Done — live in seconds at `<name>.pages.dev`

---

## Font rendering note

The site uses Google Fonts (Cormorant Garamond + Space Mono). These load from the internet — so preview needs an internet connection to look correct. On Cloudflare, they'll always load fine for visitors.

---

## Questions / changes

If you want to:
- **Add a PDF resume download button** — easy to add to the hero section
- **Add a blog or writing section** — can be done as a new section with article cards
- **Change the color scheme entirely** — all colors are CSS variables at the top of the `<style>` block; change `:root` values
- **Add Google Analytics / Plausible** — paste the tracking snippet just before `</head>`

Just ask Claude Code to make any of these changes.
