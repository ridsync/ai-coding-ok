# AGENTS.md

## Cursor Cloud specific instructions

### Project overview
- **ai-coding-ok**: A Next.js 14 (App Router) frontend-only application for an AI Coding Education platform (Korean). All data is mock/hardcoded — no backend, no database, no external APIs.

### Key commands
| Task | Command |
|------|---------|
| Dev server | `npm run dev` (port 3000) |
| Build | `npm run build` (outputs to `dist/`) |
| Lint | `npm run lint` |

### Caveats
- The project originally shipped without an ESLint config or `eslint` as a devDependency. The `.eslintrc.json`, `eslint`, and `eslint-config-next@14.2.31` were added during environment setup to make `npm run lint` work.
- `next.config.mjs` sets `typescript.ignoreBuildErrors: true` and `eslint.ignoreDuringBuilds: true`, so builds will succeed even with type/lint errors.
- Tailwind CSS v4 is used with `@tailwindcss/postcss`; there is no `tailwind.config.js`.
- No `.env` file is needed — the only `process.env` usage is `NODE_ENV`.
- No test framework is installed (no jest, vitest, etc.), so there are no automated tests to run.
