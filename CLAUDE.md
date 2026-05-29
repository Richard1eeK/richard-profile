# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Richard's personal profile website — a single-page site targeting school/institution HR recruiters. The core message:

> Richard 是一名优秀英语教师，并且具备 AI 时代教师所需要的教育创新和工具化能力。

**Primary identity**: English teacher (not developer/product manager). AI and vibecoding are capability enhancers, not a career pivot.

## Design Decisions Already Made

- **Narrative structure**: Option B "Educator Story First" (人设先行) — lead with teaching philosophy and personal story, then teaching cases and AI tools
- **Target audience**: School/institution HR in China — must be scannable in ~30 seconds
- **Language**: Chinese primary, English elements where natural for an English teacher's site

## Content Pillars

1. **英语教师专业能力** — EF Education First experience, young learner teaching (High Flyer / Bright Spark / Small Stars), classroom management, student outcomes
2. **AI 增强教学能力** — AI-powered lesson prep, materials design, exercise generation, feedback analysis
3. **Vibecoding 教学工具作品** — framed as "I build tools for teaching", not "I can code"
4. **工作成果与证据** — projects, screenshots, data, real classroom impact

## Portfolio Projects

| Project | Description | Tech | GitHub |
|---------|-------------|------|--------|
| ClassTeachingGames (Shell Cup Game) | Classroom vocabulary review game, Stardew Valley pixel art style, 37 categories, 1,500+ flashcards | Python, Pygame | Richard1eeK/ClassTeachingGames |
| Vocab App | AI-powered IELTS vocabulary lookup and review | Next.js 16, React 19, Tailwind v4, DeepSeek API | Richard1eeK/Synomym-Dics |
| PictureGet | Chrome extension for extracting teaching media | Chrome MV3, TypeScript (design phase) | — |

## Tech Stack

Single `index.html` + hand-written CSS (`assets/css/styles.css`, design tokens as CSS custom properties) + vanilla JS (`assets/js/main.js`). No build step, no framework, no Tailwind. Deployable to Vercel as a static site. Design system: **Warm Humanist** (warm off-white ground `#FBF8F3`, deep teal-green accent `#1F7A6B`), fonts Plus Jakarta Sans (EN) + Noto Sans SC (CN).

## Richard's Profile

- **Name**: 李梓安 / Richard Li (site uses "Richard" for the main visual)
- **Role**: English teacher for young learners (EF Education First, 2024.04–2025.04)
- **Education**: 全日制本科 · 商务英语专业 · 学士 · 2023.07 毕业 (no overseas background — earlier "University of Melbourne" entry was incorrect)
- **Job target**: Shenzhen English teacher (young learners), expected 7,000–10,000 RMB/month
- **Credentials**: TEM-4 良好, Cambridge TKT:YL (highlighted), 普通话二级甲等, C1 driving licence
- **Contact (public on site)**: email l15720947134@163.com + GitHub Richard1eeK (phone number kept private)
- **Git**: Richard1eeK / ausrichard0402@gmail.com
