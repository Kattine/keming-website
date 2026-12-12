# Website Skeleton v1.0 — Life, Intelligence & Possibility

## Objective
Show what I have built. Share what I believe. Invite what comes next.
Two main narratives: achievements and aspirations. Target visitors include recruiters, research and industry colleagues, and potential collaborators. Interactive demos are supporting evidence, not the main narrative.

## Sitemap
- `/` identity, education, selected metrics, TrialPulse featured product, four selected projects, aspirations.
- `/experience/` public professional profile: education, awards, sanitized contributions, additional projects, expertise and categorized technology table. No public resume download.
- `/work/` TrialPulse and four detailed works.
- `/work/trialpulse/` independent product in development; planned public demo, no date or waitlist capture.
- `/work/clinical-ai/` collaborative project contributions; no employer identity or proprietary details.
- `/work/dialectica/` model evaluation, onboarding, simulated 10 × 3 roadmap. Real HF link pending verification.
- `/work/hcd-kd/` research contributions and award; benchmark numbers pending original experimental verification.
- `/work/classiq/` proposed product concepts and teacher oversight.
- `/about/` personal photos, mission, interests including embodied intelligence as an emerging area.
- Deferred: Journal, independent exploration pages, additional detail pages.

## Design
Editorial typography, airy margins, white/ivory, lavender, pale blue and sage. Original orbital line artwork as signature motif; not a literal DNA model. Avoid stock art and generic technical logo walls. Personal photos replace typographic placeholders. Refine actual spacing, contrast, portrait composition and typography after browser review. Suggested final type pairing: Cormorant Garamond and Manrope; currently system fallbacks. CSS tokens and responsive layouts provided.

## Public information boundaries
Do not publish private master CV, personal phone, proprietary clinical material, unverified claims, or TrialPulse source/data requiring IP review. Distinguish contributed, proposed, implemented, tested and exploratory. Keep personal projects independent in presentation; don't imply institutional ownership or employment. Confirm source evidence before launch.

## Engineering and delivery
Astro static output, React islands, TypeScript, CSS variables, GitHub Actions CI, Vercel Git-based CD. First install creates npm lockfile; CI uses npm ci, Astro check and build. Feature branch → PR → checks and Vercel preview → review → merge → production. No database, custom API or account system. Add Tailwind/MDX only if needed. Initial repo private; review public site contents before first shared deployment.

## Acceptance criteria
All nine routes load, no broken internal links, desktop/mobile layout, accessible keyboard navigation, functional local roadmap reset/toggles, no private files in bundle, verified public text, successful check/build and CI, Vercel preview then production. Real demo link and photos are outstanding. Current environment cannot install dependencies, so verification remains pending.
