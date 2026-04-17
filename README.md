# Prasanna Kalyanasundaram — Portfolio

A sleek, dark editorial portfolio website for **Prasanna Kalyanasundaram**, SFMC Architect & Solutions Engineer with 14 years of industry experience.

**Live site →** [prasanna-portfolio.pages.dev](https://prasanna-portfolio.pages.dev) *(update once deployed)*

---

## Design

- **Aesthetic:** Dark editorial — near-black warm background with burnished amber/gold accent
- **Typography:** Cormorant Garamond (display) · Space Mono (labels & mono)
- **Color palette:** `#090806` bg · `#C09040` accent · `#EDE8DE` text
- **No:** blue gradients, Inter font, purple-on-white, or any generic AI slop

## Features

- Bento-box work section — uneven 3-column grid on desktop, 1-column on mobile
- Mouse-tracking radial glow on every project card
- Animated grain texture overlay for depth
- Custom lagging cursor (pointer devices)
- Scroll-reveal animations with staggered delays
- Sticky frosted-glass navigation
- Two-column About layout with headshot placeholder
- Minimal footer with large underline-on-hover social links
- Zero dependencies — single HTML file, no build step

## Sections

| Section | Content |
|---|---|
| Hero | Name, role, availability status, pills |
| About | Bio, stats (14 yrs, 6+ SFMC, $100K+ savings, 4× certified), headshot |
| Skills | SFMC, Dev & Scripting, Platforms & Integrations, Compliance |
| Work | 6 project cards — SFMC integration, RPA+ML engine, campaigns, SQL, Cloud Pages, compliance |
| Certifications | 4 Salesforce Marketing Cloud credentials |
| Footer | LinkedIn, email, phone |

## Usage

No build tools. Open directly in a browser:

```bash
open index.html
```

### Add a headshot

1. Create an `assets/` folder and add `assets/headshot.jpg`
2. In `index.html`, uncomment the `<img>` tag inside `.headshot-frame`
3. Remove the `.headshot-placeholder` div

### Deploy to Cloudflare Pages

See [`deployment-instructions.md`](deployment-instructions.md) for full details.

**Quick deploy:**
```bash
npx wrangler pages deploy . --project-name prasanna-portfolio
```

## Tech Stack

- Pure HTML5 / CSS3 / Vanilla JS
- Google Fonts (Cormorant Garamond + Space Mono)
- IntersectionObserver API for scroll reveal
- CSS custom properties for theming
- CSS Grid for bento layout

## File Structure

```
├── index.html                  ← Entire site
├── README.md
├── deployment-instructions.md  ← Cloudflare Pages how-to
├── user-instructions.md        ← Content editing guide
├── claude-work.md              ← Design decisions log
└── docs/
    ├── design.md               ← Original design brief
    └── Prasanna_K_SFMC_Architect_14_years.pdf
```

---

*Built with [Claude Code](https://claude.ai/claude-code)*
