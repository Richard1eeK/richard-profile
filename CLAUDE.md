# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Richard's personal profile website — a single-page site targeting school/institution HR recruiters. The core message:

> Richard 是一名优秀英语教师，并且具备 AI 时代教师所需要的教育创新和工具化能力。

**Primary identity**: English teacher (not developer/product manager). AI and vibecoding are capability enhancers, not a career pivot.

## Commands

```bash
# Preview locally
python3 -m http.server 8753           # then open http://localhost:8753
# or: npx serve .

# Screenshot (Microsoft Edge — no Chrome installed)
EDGE="/Applications/Microsoft Edge.app/Contents/MacOS/Microsoft Edge"
"$EDGE" --headless=new --disable-gpu --hide-scrollbars \
  --virtual-time-budget=8000 --window-size=1280,5200 \
  --screenshot=.preview/full.png "http://localhost:8753/index.html"

# Reduce-motion screenshot (stat numbers settle instantly)
"$EDGE" --headless=new --disable-gpu --hide-scrollbars \
  --force-prefers-reduced-motion --window-size=1280,900 \
  --screenshot=.preview/stats.png "http://localhost:8753/index.html"

# Mobile screenshot (@2x, 390px viewport)
"$EDGE" --headless=new --disable-gpu --hide-scrollbars \
  --force-device-scale-factor=2 --window-size=390,8000 \
  --screenshot=.preview/mobile.png "http://localhost:8753/index.html"

# Deploy to Vercel (after git push — zero config needed)
# Vercel auto-detects static site: Framework → Other, Output → .

# Crop tall screenshots for section review
ffmpeg -y -i .preview/full.png -vf "crop=1280:H:0:Y" .preview/band.png
```

## Architecture

### Tech Stack

Single `index.html` + hand-written CSS + vanilla JS. Zero build step, zero framework, zero runtime dependencies (beyond Google Fonts CDN). Deployable anywhere as static files. Currently deployed from `master` branch to Vercel.

### File Roles

| File | Purpose |
|---|---|
| `index.html` | All page structure. Inline SVG icons (no icon library). Section order must match the narrative (人设先行). |
| `assets/css/styles.css` | Full design system as CSS custom properties. No preprocessor. |
| `assets/js/main.js` | All interactions in one IIFE. Respects `prefers-reduced-motion`. |
| `assets/img/` | Avatar, favicon, project screenshots, redacted proof screenshots. **Original unredacted images never go in git.** |

### Design System (CSS Custom Properties)

Defined in `:root` in `styles.css`. Key tokens:

- **`--ground`** (`#FBF8F3` warm off-white) — page background
- **`--ground-2`** (`#F4EEE3` warm sand) — alternating section background (`.section--sand`)
- **`--accent`** (`#1F7A6B` deep teal-green) — primary brand color
- **`--accent-soft`** (`#E3F1ED`) — tinted badge/chip background
- **`--ink`** (`#26211B`) / **`--ink-2`** (`#4A4339`) — text hierarchy (warm, never pure black)
- **`--muted`** (`#877C6B`) — secondary text, captions
- **`--hairline`** (`#E7DFD1`) — borders, dividers
- **`--font-en`**: Plus Jakarta Sans → PingFang SC → Noto Sans SC → system-ui
- **`--font-cn`**: PingFang SC → Noto Sans SC → Plus Jakarta Sans → sans-serif

Spacing is an 8pt rhythm (`--s-1` through `--s-8`). Shadows are warm-tinted (never pure-black `rgba`). Radiuses: `--r-sm` (10px), `--r-md` (16px), `--r-lg` (22px), `--r-pill` (999px).

The design recipe is **Warm Humanist** (from the web-design-engineer skill recipe catalog), adapted to be professional-restrained rather than playful. No emoji, no gradients, no neon, no Inter/Roboto.

### CSS Class Conventions

- **Layout**: `.wrap` (max-width + centered + padding), `.section` / `.section--sand` / `.section--tight`
- **Eyebrow**: `.eyebrow` — uppercase English label + teal line before every section title
- **Cards**: `.teach-card`, `.stat-card`, `.ai-card`, `.proj-card`, `.quote`, `.contact-card` — all follow `border: 1px solid var(--hairline); border-radius: var(--r-md); box-shadow: var(--sh-1)` pattern
- **Buttons**: `.btn--primary` (teal fill), `.btn--ghost` (teal outline on white), `.btn--onaccent` (white on teal), `.btn--outline-light` (white outline on teal)
- **State modifiers**: `.scrolled` (nav), `.open` (menu/lightbox), `.in` (reveal animation), `.show` (back-to-top)
- **Staggered reveal**: `.reveal` for scroll-triggered fade-in; `.reveal.d1` through `.d3` add CSS transition-delays (80ms/160ms/240ms)

### JS Interaction Patterns

All in `assets/js/main.js`, wrapped in an IIFE. Key patterns:

1. **`prefers-reduced-motion` gate**: Checked once at init. When true, all animations are skipped (reveal elements get `.in` immediately, count-up shows final value, ring sets final stroke offset).
2. **`IntersectionObserver`**: Used for scroll-reveal (`.reveal` elements) and metrics trigger (`.stat-grid`). Each observer disconnects after firing to save resources.
3. **Count-up animation**: `data-count="N"` with `data-suf="%"` on `<span>`. Uses `requestAnimationFrame` with cubic-out easing over 1400ms. Ring progress uses `data-ring="80"` with SVG `stroke-dashoffset` transition.
4. **Lightbox**: `<button class="thumb" data-full="path/to/large.jpg">` triggers it. Body scroll locked during open. Close via button, backdrop click, or Escape.
5. **Mobile nav**: Toggle adds `.open` to `#navLinks` and `.menu-open` to `#nav`. Links auto-close menu on click.
6. **Back-to-top**: Shown after 600px scroll. Uses `window.scrollTo({behavior:'smooth'})` (or `'auto'` if reduced-motion).

### Section Order (不可随意调换)

The narrative is **人设先行 (Educator Story First)**: `#home` → `#about` → `#teaching` (core, heaviest) → `#ai` → `#projects` → `#proof` → `#more` → `#contact`. Teaching (`#teaching`) is the centerpiece — it must stay prominent with the 4-stat metrics grid directly after the EF card. The "other experience" (`#more`) section uses `.section--tight` to keep its visual weight low — it's a supporting sidebar, not a main pillar.

### Section Background Alternation

White (`var(--ground)`) and sand (`var(--ground-2)`) alternate: Hero (white) → About (white) → **Teaching (sand)** → AI (white) → **Projects (sand)** → Proof (white) → **More (sand)** → Contact (white). This rhythm reduces visual fatigue on long scrolls.

## Design Decisions (settled, do not revert)

- **Narrative**: Option B "Educator Story First" — lead with teaching philosophy, not project gallery
- **Language**: Chinese primary, English elements where natural for an English teacher
- **No Tailwind**: Hand-written CSS with CSS custom properties. The design recipe (Warm Humanist) is instantiated in `styles.css` — don't swap in Tailwind or a different framework
- **No emoji**: Per web-design-engineer skill rules and Warm Humanist recipe
- **No pixel/fun aesthetic**: User explicitly rejected this (was originally considered but vetoed)
- **No dark mode**: Light-only, keeps the site simple for HR scanning
- **Phone number not public**: Only email (l15720947134@163.com) and GitHub (Richard1eeK) on site
- **Privacy**: Testimonials use quote-card transposition + redacted screenshots in lightbox. Original unredacted images never enter git
- **Profile photo**: 4:5 portrait, `object-position: center 38%` (face and raised-fist gesture framed)
- **No `scrollIntoView`**: Per web-design-engineer skill rule (breaks iframe previews)

## Content Pillars

1. **英语教师专业能力** — EF experience, Small Stars young-learner teaching, classroom management, outcomes
2. **AI 增强教学能力** — 6 concrete scenarios (not generic tags): lesson prep, materials design, exercise generation, classroom activities, feedback analysis, personalized support
3. **教学工具作品** — framed as "I build tools for teaching", not "I can code"
4. **工作成果与证据** — real data (续课率 80%+, +23%, 92%, 200+), real screenshots, real testimonials

## Portfolio Projects

| Project | Description | Tech | GitHub |
|---------|-------------|------|--------|
| ClassTeachingGames (Shell Cup Game) | Classroom vocabulary review game, Stardew Valley pixel art style, 37 categories, 1,500+ flashcards | Python, Pygame | [Richard1eeK/ClassTeachingGames](https://github.com/Richard1eeK/ClassTeachingGames) |
| Vocab App | AI-powered IELTS vocabulary lookup and review | Next.js 16, React 19, Tailwind v4, DeepSeek API | [Richard1eeK/Synomym-Dics](https://github.com/Richard1eeK/Synomym-Dics) |
| PictureGet | Chrome extension for extracting teaching media (design phase — no screenshot yet) | Chrome MV3, TypeScript | — |

## Richard's Profile (ground truth)

- **Name**: 李梓安 / Richard Li (site main visual uses "Richard")
- **Role**: English teacher for young learners (EF Education First, 2024.04–2025.04)
- **Education**: 全日制本科 · 商务英语专业 · 学士 · 2023.07 毕业 (no overseas background)
- **Job target**: Shenzhen English teacher (young learners), 7,000–10,000 RMB/month
- **Credentials**: TEM-4 良好, Cambridge TKT:YL (highlighted), 普通话二级甲等, C1 driving licence
- **Contact on site**: email l15720947134@163.com + GitHub Richard1eeK (phone private)
- **Git identity**: Richard1eeK / ausrichard0402@gmail.com
- **GitHub repo**: [Richard1eeK/richard-profile](https://github.com/Richard1eeK/richard-profile)
