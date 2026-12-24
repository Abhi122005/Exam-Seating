# AI Agent & Contributor Guidance (AGENTS.md)

Guidelines, architecture rules, patterns for AI assistants (Antigravity, Claude, Copilot) and devs.

---

## 🧹 Branch hygiene (required)

Delete merged branches in same task that merges them.

- **Before creating branch/PR**, sweep stale ones:
  ```bash
  git fetch --all --prune
  gh pr list --state all --head <branch> --json number,state   # MERGED -> candidate
  git ls-remote --heads origin <branch> | wc -l                # 0 -> remote already gone
  ```
- **After PR merges**, delete both immediately:
  ```bash
  git push origin --delete <branch>
  git branch -d <branch>
  ```
  Or `--delete-branch` on `gh pr merge`.
- **Squash merges break ancestry checks.** `git merge-base --is-ancestor <branch> origin/main` returns false even when work landed; `git cherry` unreliable for multi-commit squashes. Verify by content:
  ```bash
  git diff origin/main <branch> -- <files-the-branch-authored>   # empty = in main
  ```
- **Never delete**: `main`, branch with `OPEN` PR (repo requires review before merge), or branch whose content differs from `main`. Unsure: ask first.

---

## 🛠️ Package Manager & Workspace Rules

- **Package manager:** always `pnpm` for JS/TS.
  - `packageManager` pins `pnpm@11.21.0`; `engines` pins Node 24, pnpm 11. Enforced by Corepack + CI.
  - Workspace run: `pnpm --filter web <command>`
  - Add deps: `pnpm --filter web add <pkg>`
  - Install: `pnpm install` (`pnpm install --no-frozen-lockfile` if modifying `package.json`).
- **Monorepo:**
  - `apps/web`: Next.js 15, **API routes only** (no React pages, zero client framework JS) + `@vercel/blob`. UI: hand-rolled static HTML/CSS/vanilla JS in `apps/web/public/` (one self-contained page per route, each <14 KB raw to fit first TCP window uncompressed). Served via root + catch-all route handlers (`src/app/route.ts`, `src/app/[...slug]/route.ts`) with `force-static` + `generateStaticParams`. Plain `fetch` REST routes; no tRPC, React Query, client data libs.
  - `services/parser`: Python 3.14 + FastAPI + `pdfplumber`, Ruff lint (`pyproject.toml`).
  - **IMPORTANT:** `apps/web/public/**/*.html` in `.prettierignore` on purpose: Prettier inflates 40-60%, blows <14 KB budget. Never format them.

---

## 🔒 Security & Architecture Directives

1. **Zero Database Cost Guarantee:**
   - NO database (Postgres, Prisma, Supabase, Redis).
   - Auth MUST remain master-password HTTP-only session cookie (`lib/admin-session.ts`).
   - Seating data MUST stay in private Vercel Blobs or local filesystem fallback (`lib/blob.ts`).

2. **Dual-Mode Local Fallbacks:**
   - Every cloud service MUST keep working local fallback:
     - Storage: `lib/blob.ts` must fall back to `.local_data/` when `BLOB_READ_WRITE_TOKEN` missing.
     - PDF Parser: `/api/admin/publish` must fall back to local mock parser if Python backend offline.
     - Cron: `/api/cron/cleanup` must bypass `CRON_SECRET` check in `NODE_ENV === 'development'`.
   - Never break local zero-config dev when changing storage or API routes.

3. **Client-Side Lexicographic Matching:**
   - Seating search MUST run client-side via range comparison (`regNo >= roll_from && regNo <= roll_to`).
   - DO NOT expand ranges into per-student rows in backend JSON.

---

## 🧪 Verification Commands

Before completing task or committing, run:

```bash
# 1. Verify Next.js build compilation
$env:SFW_SHIM_ACTIVE="1"
pnpm --filter web build

# 2. Verify Python parser syntax + lint
python -m py_compile services/parser/main.py services/parser/pdf_parser.py
pnpm lint:python

# 3. Run the full gate (lint, typecheck, boundaries, test) before pushing
pnpm lint && pnpm typecheck && pnpm --filter web lint:boundaries && pnpm test
```

## 📦 Module Boundaries

`src/lib/` = deep modules: each `.ts` file is entry point; future subfolders private. Route handlers import only via entry points. Enforced by `pnpm lint:boundaries` (dependency-cruiser). See [src/lib/README.md](./apps/web/src/lib/README.md).

---

## 🧰 DX Tooling

- **CI (`.github/workflows/ci.yml`)**: lint, typecheck, test, web build, Ruff + Python syntax, PR title convention; runs on PRs and pushes to `main`. Mirrors pre-commit gates.
  - **Admin bypass**: usernames in repo variable `CI_ADMINS` (comma-separated) can skip CI with `[skip ci]` in commit message or PR title. Non-admins cannot; empty/missing `CI_ADMINS` = no bypass. Other escape: GitHub "allow admins to bypass required checks" branch-protection setting.
- **Pre-commit** (Husky + lint-staged): auto-format + eslint-fix staged web files; Ruff fix+format staged `.py` via `scripts/lint-staged-py.mjs`. Installed by `pnpm install` (husky prepare); reinstall: `pnpm run prepare`. Fast by design; typecheck/test/build in CI only. Ruff not on PATH: Python hook warns, skips; enable with `pip install -r services/parser/requirements-dev.txt`. Hook: `.husky/pre-commit`; test: `pnpm exec lint-staged`.
- **Format:** Prettier (`.prettierrc.json`). `pnpm format` writes, `pnpm format:check` verifies. Python: Ruff (`pnpm format:python`).
- **Lint:** ESLint flat config + `eslint-config-next` (`eslint.config.mjs`): `pnpm lint`. Python: Ruff (`pnpm lint:python`).
- **Typecheck:** `pnpm typecheck` (tsc --noEmit). `next build` also type-checks API/lib.
- **Tests:** `pnpm test`. Vitest (`apps/web/src/**/*.test.ts`, `apps/web/public/seating.test.ts`): release gate, seating compaction, gzip storage seam, client seating module, exam cleanup.
- **Local parser:** `pnpm dev:parser` (uvicorn :8000); `pnpm dev:all` = web + parser. `pnpm lint:python` and pre-commit need Ruff on PATH (e.g. activated parser venv with `requirements-dev.txt`).
- **Browser automation** (Puppeteer, Playwright, Lighthouse, screenshots): always Chrome/Chromium. NOT Edge (Puppeteer headless/CDP bugs). Use `C:/Program Files/Google/Chrome/Application/chrome.exe` or system `chromium`; neither found: install Chromium first.
- Node 24 + pnpm 11 also in `.nvmrc` (24); editor defaults in `.editorconfig`.
- **Enable GitHub auto-merge (requested by sebin-gg):** Settings → General → Pull Requests → "Allow auto-merge". Repo has `allow_auto_merge: false`, so `gh pr merge --auto` always fails. Once on, Dependabot workflow can gate PRs and GitHub auto squash-merges green ones: no clicks, less dep drift, CI still gates. Recommended for every AI-agent run; ask repo admin to enable if off. After enabling, other AI agents also restore Dependabot workflow merge step (now wait-only) to `gh pr merge --auto --squash --delete-branch "$PR_URL"`. Do NOT use plain `gh pr merge`.

---

## 🔁 Handover (Owner Unreachable)

Owner: **Abhi122005**. If CEC maintainer can't reach owner, **fork and redeploy**; don't wait for access:

- Fork → redeploy `apps/web` on Vercel, `services/parser` on Render (or any host).
- All config via env vars; set fresh secrets (`ADMIN_PASSWORD`, `BLOB_READ_WRITE_TOKEN`, `CRON_SECRET`, `PARSER_SERVICE_URL`, `BACKEND_SHARED_SECRET`). Nothing sensitive in repo.
- Set repo variable `CI_ADMINS` on fork to keep `[skip ci]` bypass.
- Old exam blobs stay in original Vercel account; republish PDFs on fork.
- Zero-database guarantee and `.local_data/` fallback unchanged. MIT license permits reuse.
- Rationale: `docs/adr/0001-fork-and-redeploy-handover.md`.

## 📝 Commit Conventions

Concise conventional commits:

- `feat: ...` new features
- `fix: ...` bug fixes
- `docs: ...` documentation
- `refactor: ...` architecture improvements

PR titles MUST use same prefixes (CI `pr-title` check).

## 🔀 Pull Request Merge Policy

After finishing PR work, agents MUST:

1. Push branch; wait for code reviews and all CI checks.
2. Merge only when every required review approved and every check green.
3. Never merge with failing, pending, or missing checks; never self-merge past review requests.
4. Changes requested: fix on same branch, re-verify before merge.
