# Keming Zhou — Life, Intelligence & Possibility
Astro / React / TypeScript static website, V1.0. Custom starter, not a copy of an official theme.

## Local start
Node 22 recommended. Unzip, enter this directory, run `npm install`, `npm run check`, `npm run dev`. Open the localhost URL printed by Astro (normally http://localhost:4321). Run `npm run build` and `npm run preview` for production preview.

## GitHub & Vercel
1. First run `npm install` to generate package-lock.json. Commit the lockfile (CI requires it). Do not commit private career archives, sensitive data or secrets.
2. Create a private GitHub repository, run `git init -b main`, `git add .`, `git commit -m "Initialize personal website"`, add your actual remote, push main. The included workflow checks types and builds on push/PR.
3. Import the repo in Vercel; select Astro, default build and dist output. Deploy. Production deployment follows main; feature branches get previews. Verify content before sharing the production URL. Configure required CI checks on main if available for your repository/plan; preview and CI can run in parallel. Practice with a branch changing a small heading, open a PR, review checks and preview, merge, inspect deployment history and rollback options.
4. Keep the repo private until the public content and source disclosure are approved.

## Content and design
`src/data/projects.ts`: project summaries, public skills and additional experience. `src/pages`: routes. `src/styles/global.css`: visual system. `src/components/Helix.astro`: original abstract orbital signature. `src/components/Roadmap.tsx`: local interactive teaching example (no actual model). Replace portrait placeholders with approved images in public/ and update templates. Current typography uses installed system serif/sans fallbacks; add licensed/self-hosted Cormorant Garamond and Manrope later if desired. No external image fetching.

## Before publication
Verify education/awards and metrics; review clinical project public disclosure and TrialPulse IP. No resume file, private archive, company identity, raw data or private email/phone included. Replace the portrait; confirm GitHub and LinkedIn public URLs. Confirm Dialectica Space URL, availability, privacy and external API limits before linking. TrialPulse launch is planned without a committed date; no waitlist collection. No backend or personal data collection is implemented.

## Verification status
Source prepared in a network-restricted environment; dependency installation and Astro build/check could not be executed here. First local install creates the lockfile; CI is not yet run. No remote repository or Vercel project has been created. Tailwind and MDX are deferred: custom CSS and typed data are sufficient for V1. Add them only when needed.
