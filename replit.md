# TensorDojo

Learn how LLMs work by manipulating them: 80 interactive lessons across 10 tracks, stored on the device, with no account.

## Run & Operate

- `pnpm --filter @workspace/tensor-dojo run dev` — TensorDojo Vite app (port 5173, or `$PORT`)
- `pnpm --filter @workspace/api-server run dev` — optional health-only API stub (port 5000); the lesson app does not call it
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- The lesson app has no required env. `DATABASE_URL` is only for the unused API stub's Drizzle schema.

## Stack

- The product is the Vite + React SPA in `artifacts/tensor-dojo`. The Express API and Postgres schema below are an unused stub.
- pnpm workspaces, Node.js 24, TypeScript 5.9
- API stub: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `artifacts/tensor-dojo/` — the Tensor Dojo web app (Vite + React + MDX): 80 lessons in 10 tracks under `src/content/lessons/<slug>/lesson.mdx`. Reading order is `TRACKS` in `src/lib/lessons-meta.ts`. Interactives are registered per lesson in `src/lib/lesson-manifest.ts`.
- Theme source of truth: `artifacts/tensor-dojo/src/index.css` — RGB-triplet CSS tokens on `:root` / `:root.dark`. Prose is Atkinson Hyperlegible; labels and readouts are IBM Plex Mono. Fonts load in `index.html`. `--accent` marks controls the reader can move; `--accent-2` marks navigation and progress.

## Architecture decisions

_Populate as you build — non-obvious choices a reader couldn't infer from the code (3-5 bullets)._

## Product

_Describe the high-level user-facing capabilities of this app once they exist._

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- Tensor Dojo theme: append `?theme=dark|light` to any app URL to force a theme for that load without persisting it (used for screenshots/sharing; bootstrap script in `index.html`)
- `.lesson-body` spacing: element `margin: 0` resets outspecific the `> * + *` rhythm rule — direct-child `margin-top` rules at the end of the lesson-body block in `index.css` restore it; keep new element resets consistent with that pattern

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
