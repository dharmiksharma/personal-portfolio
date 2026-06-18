# Portfolio Website — Project Docs (for Antigravity)

> Fill in the [bracketed] parts, then paste this whole doc into Antigravity and say:
> "Read this document. Don't start coding yet — summarize what you understood, list any missing details, then propose a build plan."

## 1. PRD — Product Requirements

- **App name:** [Your Name] Portfolio
- **One-line idea:** A single-page personal portfolio showcasing who I am, what I've built, and how to reach me.
- **Target users:** Recruiters, clients, collaborators
- **Problem solved:** No single, professional place to show my work and skills
- **Main features:** Hero intro, About, 3 project highlights, skills list, contact footer
- **User roles:** Visitor only — no accounts
- **User story:** As a visitor, I want to quickly understand who you are and see your work, so I can decide whether to contact you
- **Success metric:** Loads fast, looks professional, easy to find contact info
- **MVP scope:** One responsive scrolling page with the sections above
- **Not in v1:** Blog, CMS, login, payments, multiple pages

## 2. TRD — Technical Requirements

- **Frontend:** HTML/CSS/JS (or React, Antigravity's default) — single page, no routing
- **Backend:** None — fully static
- **Database:** None
- **Auth:** None
- **APIs:** None (contact via mailto or a simple form)
- **AI tools:** Nano Banana for hero/project images instead of placeholders
- **Deployment:** Static hosting (Vercel/Netlify/GitHub Pages)
- **Performance:** Optimized images, mobile-first, fast load

## 3. App Flow

- Single scrolling page: Hero → About → Projects → Skills → Contact
- Top nav anchors smooth-scroll to each section
- Project "View" buttons open links in a new tab
- Contact button opens mail client or shows a small form with a success message
- No login, signup, or payment flow needed

## 4. UI/UX Design Brief

- **Style:** Modern, clean, dark theme with one bold accent color
- **Typography:** Clean sans-serif (e.g. Inter), bolder weight for headings
- **Components:** Rounded cards with subtle shadow for project items
- **Layout:** Centered container, generous spacing, mobile-first stacking
- **Desktop vs mobile:** Side-by-side hero on desktop, stacked/centered on mobile
- **Inspiration:** [add links to portfolios you like, if any]

## 5. Backend Schema

Not applicable — static site, no database or accounts.

## 6. Implementation Plan

1. **Setup** — scaffold single-page project, basic file structure
2. **Structure** — empty section containers (hero/about/projects/skills/contact)
3. **Styling** — apply colors, typography, spacing from the design brief
4. **Visuals** — generate real hero/project images instead of placeholders
5. **Interactivity** — smooth-scroll nav, hover states, contact form
6. **Responsive check** — test mobile/tablet/desktop in browser
7. **Polish & deploy** — final review, push to static hosting
