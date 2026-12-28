# Tailwind Palette Generator

What it is: a web tool that makes a full Tailwind color scale (50 to 950) from one base color, checks contrast, and exports it.

Live: https://tailwind-palette-generator-nextjs.vercel.app

## Purpose

Designers and developers often have one brand color and need a full set of shades for Tailwind. This tool builds the shades, shows which text/background pairs pass WCAG contrast, and gives files you can paste into a project.

As a portfolio piece it shows a clean client-side tool with i18n (Bangla and English), color math, and a feature-module folder layout.

## Status

Active, deployed (Vercel).

- Works: pick a base color (picker or hex input), vibrancy and hue-shift sliders, random color, shade list with copy, preview strip, accessibility (contrast) check, usage examples, export as JSON / CSS variables / Tailwind config / SCSS, dark and light theme, Bangla (default) and English.
- Everything runs in the browser. There is no backend, no database, no login.
- Some folders are empty placeholders for later: `src/modules/auth`, `src/modules/product`, `src/lib/auth.ts`, `src/lib/permissions.ts`, `src/config/*.ts`, `src/shared/api/http.ts`.
- No tests, no CI.

## Stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 3, shadcn/ui (Radix), next-intl, next-themes, react-colorful, sonner.

## Folder structure

```
src/app/[locale]/          layout and the one page (locale in the URL)
src/modules/palette/       the generator page and its sections
src/shared/hooks/          color logic: shades, HSL/hex, contrast, export, hex check
src/shared/components/     shadcn/ui, language switcher, custom UI
src/i18n/                  next-intl routing (bn default, en)
src/proxy.ts               next-intl locale routing (Next.js 16 name for middleware)
dictionary/                translations: bn.json, en.json
```

## Prerequisites

- Node.js 20.9 or newer (Next.js 16 needs it).
- pnpm 9 (the lockfile is pnpm v9).

## Setup and run

```bash
git clone git@github.com:zonaetmunna/tailwind-palette-generator-app.git
cd tailwind-palette-generator-app
pnpm install
pnpm dev
```

Open http://localhost:3000 (Bangla). English is at http://localhost:3000/en.

No env file, database or seed is needed.

Full steps: [docs/how-to-run.md](docs/how-to-run.md).

## Environment variables

None. The app reads no environment variables.

## Tests, lint, build

| Command | What it does |
|---|---|
| `pnpm build` | production build |
| `pnpm start` | run the build on port 3000 |
| `pnpm lint` | runs `next lint`; Next.js 16 removed this command, so it fails (see how-to-run) |

There are no tests.

## Deploy

Deployed on Vercel from GitHub. Default Next.js settings, no env vars.

## Docs

- [docs/how-to-run.md](docs/how-to-run.md)
