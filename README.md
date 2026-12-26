<p align="center">
  <img src="docs/assets/readme/banner.svg" width="100%" alt="Tech Stack Standard: one platform, one job: Netlify, Supabase, Railway">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/vite-%5E5.0.0-D747FF?style=flat-square&labelColor=0b0d16" alt="Vite ^5.0.0">
  <img src="https://img.shields.io/badge/react-%5E18.2.0-D747FF?style=flat-square&labelColor=0b0d16" alt="React ^18.2.0">
  <img src="https://img.shields.io/badge/typescript-%5E5.0.0-D747FF?style=flat-square&labelColor=0b0d16" alt="TypeScript ^5.0.0">
  <img src="https://img.shields.io/badge/express-%5E4.18.2-D747FF?style=flat-square&labelColor=0b0d16" alt="Express ^4.18.2">
  <img src="https://img.shields.io/badge/supabase--js-%5E2.43.0-D747FF?style=flat-square&labelColor=0b0d16" alt="supabase-js ^2.43.0">
  <img src="https://img.shields.io/badge/CI-node%2020-D747FF?style=flat-square&labelColor=0b0d16" alt="CI on Node 20">
</p>

An opinionated engineering standard for a modern product stack, plus a minimal npm-workspaces skeleton that follows it:

- Vite + React + TypeScript
- Supabase
- Railway
- Netlify
- Netlify Functions (small helpers only)

<p align="center">
  <img src="docs/assets/readme/demo.webp" width="960" alt="Terminal replay: npm install, npm run build producing the Vite bundle, then the Express API answering GET /health with status ok">
  <br>
  <sub>⟁ transmission replay · real output from this repo on Node 22.18.0 / npm 10.9.3, replayed line by line · the API's hardcoded port 3001 was remapped to 4371 with a <code>-r</code> preload for capture; no source was changed</sub>
</p>

<p align="center">
  <a href="#-one-platform-one-job">Core principle</a> ·
  <a href="#-the-golden-path">Golden path</a> ·
  <a href="#-whats-in-the-repo">Repo contents</a> ·
  <a href="#-run-the-skeleton">Run it</a> ·
  <a href="#-the-standard-in-brief">Standard</a> ·
  <a href="#-anti-patterns-to-ban">Anti-patterns</a> ·
  <a href="#-adopt-it">Adopt it</a>
</p>

<p align="center"><img src="docs/assets/readme/divider.svg" width="100%" alt=""></p>

## <img src="docs/assets/readme/sigil-01.svg" height="28" align="absmiddle" alt=""> One platform, one job

| Platform | Its one job |
|---|---|
| **Netlify** | static frontend hosting, previews, redirects |
| **Supabase** | Postgres, Auth, Storage, Realtime, RLS |
| **Railway** | real backend services, workers, webhooks, cron, privileged logic |
| **Netlify Functions** | tiny site-adjacent helpers only |

[`docs/architecture.md`](docs/architecture.md) expands each row: Netlify also covers branch previews, redirects/rewrites and forms, and must **not** be the primary backend. Supabase is the application data platform and identity source of truth. Railway is the main execution layer for backend logic (API services, background workers, webhook handlers, scheduled jobs, queues/retries, privileged business logic).

## <img src="docs/assets/readme/sigil-02.svg" height="28" align="absmiddle" alt=""> The golden path

```text
Browser -> Railway API -> Supabase
```

Avoid splitting core backend logic across Railway and Netlify Functions.

<p align="center">
  <img src="docs/assets/readme/specimen-03-golden-path.png" width="900" alt="Diagram: Browser (Vite + React on Netlify) to Railway API (Express) to Supabase, with Netlify Functions as a dashed side path for tiny helpers only">
  <br>
  <sub>specimen 03 · decoded from <code>docs/architecture.md</code> and <code>docs/decision-matrix.md</code></sub>
</p>

**Where a request should go** (from [`docs/decision-matrix.md`](docs/decision-matrix.md)):

| Route | Use it when |
|---|---|
| Supabase directly from the client | simple CRUD · user-scoped data · RLS is correctly applied · no privileged secrets required |
| Railway API | money or payments · secrets · multiple systems · retries, queues, cron · auditability required |
| Netlify Functions | tiny · site-adjacent · not core logic |

Bad pattern: mixing all three randomly from the client.

<p align="center"><img src="docs/assets/readme/divider.svg" width="100%" alt=""></p>

## <img src="docs/assets/readme/sigil-03.svg" height="28" align="absmiddle" alt=""> What's in the repo

**The standard (docs)**

| Path | What it holds |
|---|---|
| `README.md` | overview (this file) |
| [`docs/architecture.md`](docs/architecture.md) | architecture standard: platform responsibilities, golden path |
| [`docs/build-standard.md`](docs/build-standard.md) | engineering rules: monorepo layout, type safety, API, database, frontend, release |
| [`docs/decision-matrix.md`](docs/decision-matrix.md) | when to use Supabase vs Railway vs Netlify Functions |
| [`docs/pr-checklist.md`](docs/pr-checklist.md) | PR and release checklist |
| [`docs/AGENTS.MD`](docs/AGENTS.MD) | engineering rules for AI coding agents (Codex / ChatGPT): coding rules, completion standard, validation commands, testing and security checks, MVP vs phased build modes, final response format |

**Templates**

| Path | What it holds |
|---|---|
| [`templates/.env.example`](templates/.env.example) | env naming standard |
| [`templates/netlify.toml`](templates/netlify.toml) | starter Netlify config (`npm run build`, publish `dist`) |
| [`templates/24mvp`](templates/24mvp) | "24-Hour MVP Mode" prompt: smallest production-deployable version, RLS from day one, must build before done |
| [`.github/workflows/ci.yml`](.github/workflows/ci.yml) | starter CI pipeline: Node 20, `npm install`, `npm run build --if-present` on PRs and pushes to `main` |

> [!NOTE]
> The previous README listed `templates/repo-structure.txt` (suggested monorepo structure). That file is not in the repo. The suggested layout lives in [`docs/build-standard.md`](docs/build-standard.md) and is reproduced under [Monorepo layout](#monorepo-layout) below.

**The workspace skeleton** (npm workspaces `apps/*`, `packages/*`)

| Path | Package | What it is today |
|---|---|---|
| `apps/web` | `@stack/web` | Vite + React app that renders `Stack Web Ready`; `src/lib/supabase.ts` creates a browser client from `VITE_PUBLIC_SUPABASE_*` |
| `apps/api` | `@stack/api` | Express server with `GET /health` → `{"status":"ok"}` on port 3001; `src/supabase.js` creates a service-role client |
| `packages/supabase` | `@stack/supabase` | shared `createClient` from `SUPABASE_URL` + `SUPABASE_ANON_KEY` |
| `packages/types` | `@stack/types` | manifest only (depends on `zod`); no `index.ts` yet |

## <img src="docs/assets/readme/sigil-04.svg" height="28" align="absmiddle" alt=""> Run the skeleton

```bash
npm install
npm run build        # builds every workspace that has a build script (today: @stack/web)
npm run dev:web      # vite dev server for apps/web
npm run dev:api      # node apps/api/src/index.js -> http://localhost:3001
curl localhost:3001/health   # {"status":"ok"}
```

| Root script | Runs |
|---|---|
| `dev:web` | `npm run dev --workspace @stack/web` (`vite`) |
| `dev:api` | `npm run dev --workspace @stack/api` (`node src/index.js`) |
| `build` | `npm run build --workspaces --if-present` |
| `typecheck` | `npm run typecheck --workspaces --if-present` |

<table>
  <tr>
    <td width="50%"><img src="docs/assets/readme/specimen-01-web.png" alt="apps/web running in the browser, showing the heading Stack Web Ready"></td>
    <td width="50%"><img src="docs/assets/readme/specimen-02-build-health.png" alt="Terminal: npm install, npm run build output from vite, and curl of the API health endpoint returning status ok"></td>
  </tr>
  <tr>
    <td><sub>specimen 01 · <code>apps/web</code> served by <code>vite</code> (port 4370 for capture) · no Supabase keys set</sub></td>
    <td><sub>specimen 02 · real build and <code>/health</code> output, rendered as a terminal</sub></td>
  </tr>
</table>

**Environment** (names from [`templates/.env.example`](templates/.env.example) and the code; never commit values):

| Variable | Read by | Notes |
|---|---|---|
| `VITE_PUBLIC_SUPABASE_URL` | `apps/web/src/lib/supabase.ts` | exposed to the browser |
| `VITE_PUBLIC_SUPABASE_ANON_KEY` | `apps/web/src/lib/supabase.ts` | exposed to the browser; protected by RLS |
| `SUPABASE_URL` | `apps/api/src/supabase.js`, `packages/supabase` | server side |
| `SUPABASE_SERVICE_ROLE_KEY` | `apps/api/src/supabase.js` | server only, never in the browser |
| `SUPABASE_ANON_KEY` | `packages/supabase` | not in `.env.example` |
| `DATABASE_URL` | none yet | listed in `.env.example` |
| `JWT_SECRET` | none yet | listed in `.env.example` |

> [!WARNING]
> **Skeleton limits, checked against the code:**
> - `npm run typecheck` exits 0 but checks nothing: no workspace defines a `typecheck` script and there is no `tsconfig.json`.
> - The API port is hardcoded to `3001` in `apps/api/src/index.js`; there is no `PORT` variable.
> - `apps/web/src/lib/supabase.ts` and `apps/api/src/supabase.js` import `@supabase/supabase-js`, but only `@stack/supabase` declares it; it resolves today through workspace hoisting. Neither client file is imported by the running app or API yet.
> - There is no `.gitignore`, so `node_modules/`, `apps/web/dist/` and `package-lock.json` show up as untracked after install. No tests or lint step are present.

<p align="center"><img src="docs/assets/readme/divider.svg" width="100%" alt=""></p>

## <img src="docs/assets/readme/sigil-05.svg" height="28" align="absmiddle" alt=""> The standard in brief

**Frontend**
- Vite + React + TypeScript
- feature-based folders
- route-level code splitting
- shared API client layer
- runtime form validation

**Backend**
- Railway hosts the primary API
- server validates all writes
- payments, webhooks, cron, queues, and privileged actions stay server-side

**Data and auth**
- Supabase is source of truth
- all user-facing tables use RLS
- all schema changes go through migrations
- service role keys never touch the browser

**Functions.** Use Netlify Functions only if all of this is true:
- tiny
- site-adjacent
- not core business logic
- not worth a permanent API route

<details>
<summary><b>Build standard details</b> (from <code>docs/build-standard.md</code>)</summary>

#### Monorepo layout

```text
/apps
  /web
  /api
/packages
  /ui
  /types
  /config
  /supabase
  /utils
/supabase
  /migrations
  /seed
/netlify
  /functions
```

This repo currently ships `apps/web`, `apps/api`, `packages/supabase` and `packages/types` from that layout.

**Type safety:** TypeScript everywhere · shared schemas for request/response validation · generated DB types from Supabase · env vars validated on startup · request payloads validated at API boundaries.

**API:** route namespace `/v1` · required `/health` endpoint · structured error shape · request IDs in logs · idempotency for critical writes · signature verification for webhooks · server-side validation for every mutation.

**Database:** migration-only schema changes · constraints first, not just app logic · indexes for real query paths · foreign keys where appropriate · clear ownership and delete behavior for every table.

**Frontend:** feature-first folders · one API layer, not random fetch calls everywhere · route-based code splitting · separate server state from UI state · forms use shared validation schemas · design primitives live in a shared package.

**Release:** every schema-affecting PR should include migration, generated types update, backend changes, frontend changes, and rollout notes if needed.

</details>

<details>
<summary><b>PR checklist</b> (from <code>docs/pr-checklist.md</code>)</summary>

- **Architecture:** platform boundaries respected
- **Security:** no secrets exposed · RLS enforced
- **Data:** migration included if needed
- **API:** validation present
- **Frontend:** clean structure
- **Release:** env changes noted

</details>

## <img src="docs/assets/readme/sigil-06.svg" height="28" align="absmiddle" alt=""> Anti-patterns to ban

- exposing `SUPABASE_SERVICE_ROLE_KEY` to client code
- putting important backend logic in both Railway and Netlify Functions
- no migration history
- direct browser writes to tables without RLS
- duplicated validation logic
- env var naming chaos
- frontend orchestrating multi-step server workflows

<p align="center"><img src="docs/assets/readme/divider.svg" width="100%" alt=""></p>

## <img src="docs/assets/readme/sigil-07.svg" height="28" align="absmiddle" alt=""> Adopt it

1. Fork or copy it into your GitHub account
2. Adjust the standards to your actual app and team
3. Keep it as the source of truth for architecture decisions
4. Link it from your main product repos

For AI-assisted work, point your coding agent at [`docs/AGENTS.MD`](docs/AGENTS.MD) and, for a one-day build, [`templates/24mvp`](templates/24mvp).

**Where it can go next.** Turn this into:
- an internal playbook repo
- a public engineering standard repo
- or a template monorepo with `/apps/web`, `/apps/api`, and `/packages/*` (the skeleton above is the start of this)

## License and citation

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25665755.svg)](https://doi.org/10.5281/zenodo.25665755)

MIT, see [`LICENSE`](LICENSE). To cite this work, use [`CITATION.cff`](CITATION.cff) or the "Cite this repository" button on GitHub. The banner embeds subsets of the Major Mono Display and JetBrains Mono fonts, which keep their own [SIL Open Font License](https://openfontlicense.org).

<p align="center"><sub>⟁ end of transmission · builde7b0b</sub></p>
