# How to run

Last checked: 28 Dec 2026 (by reading the code; not run)

## 1. Tools

- Node.js 20.9+. Check: `node -v`
- pnpm 9. Install: `npm install -g pnpm@9` or `corepack enable`

## 2. Install and start

```bash
git clone git@github.com:zonaetmunna/tailwind-palette-generator-app.git
cd tailwind-palette-generator-app
pnpm install
pnpm dev
```

Open:

- http://localhost:3000 (Bangla, the default locale, no prefix)
- http://localhost:3000/en (English)

No `.env` file, database or seed is needed. The whole app runs in the browser.

## 3. Production build

```bash
pnpm build
pnpm start
```

## Where to change things

- Shade math: `src/shared/hooks/use-palette-generator.ts`
- Contrast check: `src/shared/hooks/use-accessibility.ts`
- Export formats: `src/shared/hooks/use-palette-export.ts`
- Text: `dictionary/en.json`, `dictionary/bn.json`
- Default language: `src/i18n/options.ts` (`defaultLocale`)

## Troubleshooting

- `pnpm lint` fails with "unknown command" or similar: the script calls `next lint`, which Next.js 16 removed. There is no ESLint config in the repo yet. To lint, add an ESLint config and change the script to `eslint .`.
