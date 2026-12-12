# Keming Zhou — Life, Intelligence & Possibility

**[Visit the live website →](https://keming-website.vercel.app/)**

A personal website exploring the intersection of life, intelligence, and technology through research, engineering, interactive AI applications, and creative expression.

## Technology

- Astro, React and TypeScript
- Static site generation
- Responsive editorial design
- Interactive SVG and React components
- GitHub Actions CI/CD
- Vercel hosting and preview deployments

## Local development

Use Node.js 24 LTS and the committed dependency lockfile.

```bash
nvm use
npm ci
npm run check
npm run build
npm run dev
```

Use `npm run preview` to preview the production build locally.

## Structure

- `src/data/projects.ts` — Public project and internship summaries.
- `src/pages/` — Website pages and routes.
- `src/styles/global.css` — Visual identity and responsive layouts.
- `src/components/` — Interactive educational examples and constellation visualization.
- `public/images/` — Approved personal photography and original campus photography.

The live Dialectica application is hosted externally on Hugging Face.

## Delivery

Development follows a feature-branch and pull-request workflow with automated dependency security checks, type checking, production builds, and Vercel preview deployments.

Merging approved changes into `main` triggers production deployment.

## Privacy & Maintenance

The website does not host private resumes, confidential research archives, or proprietary project materials.

Dependency security findings are reviewed regularly. Repository visibility remains restricted pending a review of historical content.

Original photography by Keming Zhou.

---

*Life. Intelligence. Possibility.*
