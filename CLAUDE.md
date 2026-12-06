# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal website and online resume (https://sinkovec.github.io): Nuxt 4 (SPA, `ssr: false`), Tailwind CSS, Nuxt Content, Nuxt Image/Icon. Deployed to GitHub Pages on every push to `main` via `.github/workflows/deploy.yaml` (`yarn run build --preset=github_pages`, Node 24). Uses Yarn 1 (`yarn.lock`); Renovate handles dependency updates.

## Commands

- `yarn dev` — dev server on http://localhost:3000
- `yarn build` / `yarn generate` / `yarn preview` — production build, static generation, preview
- `yarn lint` — ESLint (flat config in `eslint.config.mjs`, with Prettier via `eslint-plugin-prettier`)
- Type checking runs during build (`typescript.typeCheck: true`); `vue-tsc` is available.
- No test suite exists.

## Architecture

- Nuxt 4 `app/` directory layout: `app/pages`, `app/components`, `app/layouts`, `app/assets`.
- **Resume content is data-driven:** `data/resume.yaml`, `data/letter.yaml`, `data/projects.yaml` live at the repo root and are imported directly by components in `app/components/resume/` (`Resume.vue`, `Letter.vue`, `Projects.vue`) via `@modyfi/vite-plugin-yaml`. Edit the YAML to change resume/letter/project text; components only render it.
- **Two layouts:** `default` (site chrome with header/footer/navigation) and `resume` (fixed-width A4 paper layout, `width=1024` viewport, print-friendly). Resume/letter/projects pages opt in with `definePageMeta({ layout: 'resume' })`.
- **Blog:** `content.config.ts` defines a `blog` collection (type `page`, source `**/*.md`, requires a `date` frontmatter field). Rendered by `app/pages/blog/[...slug].vue` and `app/pages/blog/index.vue` with components in `app/components/blog/`. There is currently no `content/` directory, so add markdown there to create posts.
- Navigation components are in `app/components/navigation/`.
- `.nuxtignore` excludes `pages/letter.vue` and `pages/projects.vue` (relative to `app/`), so those routes are currently not registered.
