# Abdul Rehman — SDET / QA Automation Engineer

A single-page, static-first portfolio built with React, TypeScript, and Vite. The implementation follows the portfolio book's guidance to avoid an unnecessary backend, database, authentication system, CMS, or contact API for a single-owner portfolio.

## Production

- Live site: https://mani-portfolio-umair-sqas-projects.vercel.app
- Source: https://github.com/umair-sqa/mani-portfolio
- Production branch: `main`
- Hosting: Vercel, linked to this GitHub repository. Pushes to `main` trigger a production deployment.

## Local development

Requires Node.js 22 or a compatible supported version.

```bash
npm install
npm run dev
```

## Production build

```bash
npm run build
npm run preview
```

## Content workflow

This is a Git-backed static content workflow; there is no owner login, database, CMS, or server-side content API.

- Edit `src/content.ts` to update project summaries, documented testing contributions, skill names, and skill categories.
- Edit `src/main.tsx` to change page sections, layout, navigation, or interactions.
- Edit `src/styles.css` to update the design tokens, typography, spacing, breakpoints, and component styles.
- Edit `index.html` to update the page title, description, canonical URL, and social metadata.
- Commit and push approved changes to `main`; Vercel builds and deploys the updated site.

Keep project facts, personal contributions, credentials, dates, and outcomes evidence-based. Add detailed case studies only when the actual context, personal role, team contributions, decisions, outcomes, supporting evidence, and permission to publish are confirmed.

## Features

- Responsive one-page profile, experience, education, projects, skills, and contact sections.
- Expandable project contributions and functional skill filters.
- Keyboard-operable navigation and disclosures, visible focus indicators, and reduced-motion support.
- Subtle orbital illustration motion, gentle floating UI accents, and one-time scroll-triggered section reveals. Motion uses CSS transforms/opacity, respects `prefers-reduced-motion`, and does not add an animation dependency.
- Email `mailto:` contact action and a copy-email control. No form submission is simulated or represented as email delivery.
- Canonical, Open Graph, Twitter summary, robots, sitemap, and SVG favicon metadata/assets.

## Scope and privacy decisions

- Portfolio facts and project descriptions are based on the supplied résumé. It states **nearly four years** of QA experience.
- No unverified performance metrics, certifications, testimonials, job-availability claims, or external project URLs are published.
- Project summaries intentionally remain limited to résumé-supported facts; detailed case-study context and outcomes were not supplied.
- The résumé PDF is not published as a download because it contains a phone number and other personal contact details. The site exposes only the email address used as its contact route.
- No analytics, tracking scripts, contact form, user accounts, database, or third-party embed is included.
- Typography currently loads DM Sans, DM Mono, and Manrope from Google Fonts. This is an external font request; switch to system fonts if self-hosted/third-party-free delivery is preferred.

## Verification status — 4 December 2026

**Verified**
- Vercel production build completed successfully from GitHub `main`.
- Vercel reported no dependency audit vulnerabilities during that build (this is not a comprehensive security audit).
- Production HTML, compiled JavaScript, and CSS returned HTTP 200 when checked.
- GitHub source and the production deployment point to the same repository and branch.

**Not yet verified**
- Manual browser testing at narrow mobile (320–375 px), tablet, laptop, and wide desktop.
- Screenshot-based visual regression and spacing/overlap review.
- Measured text/non-text contrast against WCAG 2.2 AA targets.
- Full keyboard, zoom, and screen-reader review.
- Automated end-to-end/browser tests, Lighthouse/performance review, and external SEO/social-preview validation.
- Full secret-history/security review and independent beginner review.

Do not describe this site as WCAG-conformant, independently security-audited, or fully QA-validated until those checks have been run and recorded.

## Design and delivery notes

The visual direction uses an editorial layout, restrained sage/cream/charcoal palette, typography hierarchy, original CSS illustration, responsive layouts, and reduced-motion handling. The visual system has implementation-level focus and responsive rules, but visual inspection and contrast measurements remain outstanding.
