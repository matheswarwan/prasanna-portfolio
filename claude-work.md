# Claude Work Log — Prasanna Portfolio

## What Was Built

### `index.html` (single-file portfolio)
A fully self-contained HTML/CSS/JS portfolio website for Prasanna Kalyanasundaram, SFMC Architect.

---

## Design Decisions

### Aesthetic Direction
- **Theme**: Dark editorial — near-black warm background with aged amber/gold accent
- **Palette**:
  - Background: `#090806` (near-black, warm undertone — not cold/blue)
  - Surface cards: `#100F0C`
  - Text: `#EDE8DE` (warm cream, not stark white)
  - Muted text: `#A09890`
  - Accent: `#C09040` / `#D4A84E` (burnished gold/amber — deliberately not blue, teal, or purple)
- **Typography**:
  - Display / headings: **Cormorant Garamond** (elegant editorial serif — feels hand-crafted, not AI-generated)
  - Labels / mono / chips: **Space Mono** (technical, clean)
- **Deliberate non-choices**: No Inter, no Roboto, no purple gradients, no generic blue

### Layout Structure
1. **Hero** — Full viewport, oversized name with italic gold second line, decorative "PK" monogram in background, availability pill, scroll hint
2. **About** — Two-column: bio text + stat cards on left; rounded-rectangle headshot placeholder on right (sticky on desktop)
3. **Skills** — 4 auto-fit grid groups with hoverable skill tags
4. **Work** — Bento grid (3 cols desktop / 2 cols tablet / 1 col mobile) with 6 project cards:
   - Card 1: Wide (2 cols) — SFMC Multi-Platform Integration Hub
   - Card 2: Tall (2 rows) — Intelligent Complaint Automation Engine (RPA + ML, $100K savings)
   - Card 3: Regular — Multi-Channel Campaign Engine
   - Card 4: Regular — SQL Segmentation Engine
   - Card 5: Regular — Preference & Data Capture Hub
   - Card 6: Wide (2 cols) — Global Email Governance & Compliance Framework
5. **Certifications** — 4 auto-fit cert cards (one per Salesforce cert)
6. **Footer** — Large name display + 3 large social links (LinkedIn, email, phone) that underline on hover

### Interactive Features
- **Custom cursor** (pointer devices only): amber dot + lagging ring; ring expands on hoverable elements
- **Grain texture overlay**: animated SVG noise at 3.8% opacity for depth/texture
- **Bento card glow**: mouse-tracking radial gradient inside each card on hover + top-edge amber line
- **Scroll reveal**: IntersectionObserver adds `.in-view` class; elements slide up with staggered `transition-delay`
- **Sticky nav**: transparent initially; frosts with `backdrop-filter: blur` + border on scroll
- **Skill tags**: amber hover state
- **Cert cards**: top-edge gradient line appears on hover
- **Footer links**: underline-from-left animation on hover

---

## Content Sourced From
- `docs/Prasanna_K_SFMC_Architect_14_years.pdf` — full resume
- Resume key data:
  - Name: Prasanna Kalyanasundaram
  - Role: SFMC Architect / Independent Contractor (Feb 2022 – present)
  - Previous: Solutions Architect @ TCS (Dec 2019 – Jan 2022)
  - Previous: BPM/RPA/ML Architect @ Cognizant & TCS (Sep 2010 – Nov 2019)
  - Education: Computer Science Engineering, Anna University (2006–2010)
  - Certifications: 4× Salesforce Marketing Cloud
  - Location: Vancouver, Canada
  - Email: prasannak1990@gmail.com
  - LinkedIn: linkedin.com/in/pkal1990/
  - Phone: +1 (236) 868-4443

---

## Headshot Placeholder
The headshot frame in the About section has a placeholder. To add a real photo:
1. Add image file to `assets/headshot.jpg` (or similar path)
2. In `index.html`, find the `<div class="headshot-frame">` block and uncomment:
   ```html
   <img src="assets/headshot.jpg" alt="Prasanna Kalyanasundaram" />
   ```
3. Remove or hide the `.headshot-placeholder` div

---

## Responsive Breakpoints
- **Mobile** (≤768px): 1-column bento, stacked nav hidden, stacked footer, about layout stacked
- **Tablet** (769–1024px): 2-column bento, wide/tall cards span both columns
- **Desktop** (≥1025px): 3-column bento, sticky photo column, full nav

---

## File Structure
```
Prasanna Portfolio/
├── index.html            ← Main portfolio (deploy this)
├── docs/
│   ├── design.md         ← Original design brief
│   └── Prasanna_K_SFMC_Architect_14_years.pdf
├── claude-work.md        ← This file
├── deployment-instructions.md
└── user-instructions.md
```
