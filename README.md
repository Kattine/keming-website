# Keming Zhou — Life, Intelligence & Possibility

Personal website built with Astro, React and TypeScript. Static output; no private resume or custom backend.

## Local development
Use the project's `.nvmrc` (Node 24) and committed lockfile. `nvm use`, `npm ci`, `npm run check`, `npm run build`, `npm run dev`. Open the localhost URL printed by Astro. Use `npm run preview` for a production build preview.

## Structure
`src/data/projects.ts` holds public project and internship summaries. `src/pages/` contains routes. `src/styles/global.css` defines the visual identity. React components in `src/components/` implement local educational examples and an interactive constellation; they do not call AI services. The live Dialectica app opens externally. Portraits are placeholders; add only approved public media.

## Delivery
Use feature branches and pull requests, validate CI, review preview and merge to main. Vercel is planned, not yet verified. Keep GitHub private until history and content have been reviewed for public disclosure. Do not commit private archives, credentials or sensitive project screenshots. Static output does not by itself prove security. Audit findings are tracked separately; do not force downgrade dependencies.
