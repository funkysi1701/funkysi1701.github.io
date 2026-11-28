# Agent onboarding — funkysi1701.com (Hugo blog)

Portable guide for AI agents (Cursor, Copilot, Claude Code, etc.). **Start here for the AI tool map:** [`docs/AI_CONTEXT.md`](docs/AI_CONTEXT.md). Cursor rules are path-scoped under [`.cursor/rules/`](.cursor/rules/); slim Copilot guidance in [`.github/copilot-instructions.md`](.github/copilot-instructions.md). Backlog: Azure Boards Feature **2996** ([`azure-devops-stories.mdc`](.cursor/rules/azure-devops-stories.mdc)); personal skill `azure-boards`.

**Site:** https://www.funkysi1701.com

## Quick start

| Task | Command |
|------|---------|
| Local dev server | `hugo server -D` → http://localhost:1313 |
| Production build | `hugo --minify --environment production` |
| Docker dev | `docker-compose up` (Hugo version from `.env`) |
| Install test deps | `npm ci` |
| E2E tests | `npm test` (set `BASE_URL` for non-production targets) |
| Playwright smoke | `npm run test:smoke` (needs a local Hugo server; set `BASE_URL`) |
| Playwright browser | `npx playwright install chromium` |
| Playwright tuning | Optional `PLAYWRIGHT_WORKERS`, `PLAYWRIGHT_RETRIES`, timeouts, `PLAYWRIGHT_MAX_FAILURES` — see README Testing and the header in `playwright.config.ts` |
| Meta validation (titles + descriptions) | `npm run check:meta` |
| Meta title check only | `npm run check:meta:titles` |
| Meta description check only | `npm run check:meta:descriptions` |
| Preview description fixes (dry-run) | `npm run check:meta:fix` — apply fixes with `python scripts/normalize_meta_descriptions.py --root .` |
| Playwright `// spec:` headers | `npm run check:spec-headers` |
| SWA config validation | `npm run check:swa-config` |
| Parkrun results update | `pip install -r scripts/requirements-parkrun.txt` then `python scripts/update_parkrun_results.py` |
| 30-day issue schedule (dry-run) | Actions → **30-day issue schedule** → Run workflow (`dry_run`); impl in [repo-automation](https://github.com/funkysi1701/repo-automation) |
| Blog post idea (dry-run) | `GH_TOKEN=$(gh auth token) DRY_RUN=true node scripts/blog-post-idea/run.mjs` |
| Tech debt scan (dry-run) | Actions → **Tech debt scan** → Run workflow (`dry_run`); impl in [repo-automation](https://github.com/funkysi1701/repo-automation) |
| Home popular links refresh (dry-run) | `CLOUDFLARE_API_TOKEN=... CLOUDFLARE_ACCOUNT_TAG=... CLOUDFLARE_SITE_TAG=... DRY_RUN=true node scripts/home-popular/run.mjs` |

After changing `package.json` or `package-lock.json`, run `npm ci` before `npm test` (matches GitHub Actions).

## What not to edit

- **`public/`** — Hugo build output; never commit as source of truth.
- **Parkrun generated block** in `content/parkrun.md` between `<!-- BEGIN PARKRUN_GENERATED -->` and `<!-- END PARKRUN_GENERATED -->` — produced by `scripts/update_parkrun_results.py`. Edit content below the markers by hand; optional row suppressions in `data/parkrun_suppress.json`.
- **Secrets** — no API keys, deploy tokens, or credentials in `.env`, `config/`, or front matter. Azure Static Web Apps deploy token lives only in GitHub Actions secrets.
- **Vendored theme** — `themes/hugo-theme-bootstrap/` is a **frozen fork of hugo-theme-bootstrap v0.65.1** (copied Jan 2022). Production Hugo does not run theme npm/webpack; CSS/JS are committed artefacts under the theme `assets/`. Prefer site overrides in root `layouts/`, `assets/`, and `static/`. Do not rebase onto upstream v1 (Hugo Pipes + UI rewrite; does not build on this site’s Hugo 0.165).
- **Duplicate Lite Analytics** — do not embed `lite.js` in Hugo while Cloudflare Zaraz injects it (double-count). See [`README.md`](README.md#analytics-cloudflare-zaraz).
- **Referral query strings** — do not branch on-page CTAs on `?ref=dailydev`; same HTML as the clean URL. Publishing/promotion checklist (daily.dev, evergreen-first): [`CONTRIBUTING.md`](CONTRIBUTING.md#publishing-and-promotion).

## Cursor context

**`.cursorignore`** keeps Cursor Agent indexing off generated and vendored paths (`public/`, `node_modules/`, `themes/hugo-theme-bootstrap/`, Playwright/coverage artefacts). It affects Cursor only — not git or Hugo. The theme tree is a frozen v0.65.1 fork; new template work belongs in root `layouts/`, `assets/`, and `static/`.

### Cursor hooks

Committed at [`.cursor/hooks.json`](.cursor/hooks.json); details in [`.cursor/hooks/README.md`](.cursor/hooks/README.md). In a **trusted** workspace, Cursor loads these automatically (also for cloud agents). They are opt-in per machine: trust the folder, or disable under **Cursor Settings → Hooks** / remove the project hooks entry if you do not want them.

| Hook | Behaviour |
|------|-----------|
| `sessionStart` | Clears edit state; short reminder to use `docs/AI_CONTEXT.md` / OpenSpec |
| `afterFileEdit` / `postToolUse` (`Write`\|`StrReplace`) | If the edited file is under `content/posts/**/*.md`, runs meta title/description checks for **that file only** (Python; timeout 30s) |
| `afterFileEdit` | Records edited paths; scans new text for secret-like patterns (Node) |
| `beforeShellExecution` | Asks before force-push, `reset --hard`, `git clean -f`, recursive deletes of core paths |
| `stop` | One follow-up if docs/security/tech-debt gaps look relevant (`loop_limit: 1`) |

On meta failure, the hook prints a clear report and (for `postToolUse`) injects `additional_context` so the agent can fix `title` (production HTML `<title>` 50–60 = front matter usually 32–42 + ` - Funky Si's Blog`) / `description` (110–160). Non-post edits skip the meta check. Hugo layout smoke builds are **not** hooked yet (kept out to avoid slowing every edit).

Requires **Python 3.11+** and **Node.js** on `PATH`. Manual meta equivalent: `python scripts/check_meta_titles.py --root . --files <path>` (and the descriptions script).

**Project skills** under [`.cursor/skills/`](.cursor/skills/) package recurring maintenance workflows (read the skill when the task matches; they link to path-scoped rules instead of duplicating them):

| Skill | Use when |
|-------|----------|
| [`update-parkrun`](.cursor/skills/update-parkrun/SKILL.md) | Refreshing parkrun results via the scraper |
| [`fix-post-meta`](.cursor/skills/fix-post-meta/SKILL.md) | Checking or normalizing post title/description lengths |
| [`playwright-test-healer`](.cursor/skills/playwright-test-healer/SKILL.md) | Debugging and fixing failing Playwright E2E tests |

OpenSpec skills (`openspec-*`) live in the same directory for change proposal/apply/archive flows.

### Work tracking (Azure Boards)

Product / engineering backlog is Azure Boards under Feature **[2996](https://dev.azure.com/funkysi1701/My%20GitHub%20Projects/_workitems/edit/2996)** (`funkysi1701` / **My GitHub Projects**), not GitHub Issues. Link PRs with `AB#{id}` in the description. Some automation (e.g. 30-day schedule, tech debt scan) may still open GitHub issues — promote intentional build work into Boards when you take it on.

## Source of truth

- **Content:** `content/` (posts under `content/posts/YYYY/`, pages at `content/` root).
- **Config:** `config/_default/` plus `config/development/`, `config/staging/`, `config/production/` when environment-specific.
- **Templates & assets:** `layouts/`, `assets/`, `static/`.
- **Routing / headers:** `staticwebapp.config.json` (copied into `public/` on deploy). Validate with `npm run check:swa-config` after edits (SchemaStore schema + required security headers including CSP). Do not use SPA `navigationFallback` → `/index.html`; missing routes must hit `responseOverrides["404"]` → `/404.html`.

## Blog post guardrails

Posts (`content/posts/**/*.md`) use TOML front matter in `+++` fences. **Always create posts with `draft = false`.** Do not hide work in progress with Hugo `draft = true`. “Draft” here means the post is on `feature/*` or `develop` and can be reviewed on the private preview **https://blog-dev.funkysi1701.com** before it goes live on production (`www.funkysi1701.com` via `main`). blog-dev builds also pass `--buildFuture`, so a future `date` previews there but not on blog-test or production.

When reviewing or polishing a post draft, always answer these three questions explicitly:

- **Authorship check:** Does this read like Simon wrote it, or like AI?
- **Developer takeaway:** What will fellow developers learn or do differently after reading?
- **CTA check:** Is there a clear call to action (comments, next step, newsletter, contact, etc.)?

CI enforces:

- **`title`:** production HTML `<title>` (`{front matter title} - Funky Si's Blog`) **50–60** characters (inclusive); front matter is usually **32–42**. Hugo appends the site title in `layouts/partials/head/title.html`.
- **`description`:** 110–160 characters (inclusive)

British English (`locale = 'en-gb'`). One top-level Markdown heading per page where that matches site structure. Meaningful images need descriptive alt text.

After bulk-editing post front matter, run **`npm run check:meta`** before opening a PR.

## CI map

| Check | Where | Notes |
|-------|-------|-------|
| Playwright smoke | **GitHub Actions** — `playwright-smoke.yml` on all PRs | `ubuntu-latest` + local Hugo; `BASE_URL=http://127.0.0.1:1313`; `@smoke` subset (homepage, 404, sitemap, head SEO meta); Chromium headless shell + browser cache; job timeout 15 minutes |
| Playwright E2E (full) | **GitHub Actions** — `swa-deploy-nonprod.yml` (blog-dev after dev SWA deploy on **`develop`** / **`feature/*`**) and `playwright.yml` (**`main`** pushes + PRs into **`main`**) | `BASE_URL`: blog-dev for non-prod deploys and for **PRs into `main`** (undeployed UI); production for **`main`** pushes / `workflow_dispatch` |
| Node on ARC (`k8s`) | Self-hosted workflows that call `actions/setup-node` | Run [`.github/actions/install-libatomic`](.github/actions/install-libatomic) first — Node 25+ linux-x64 needs `libatomic.so.1` or setup-node exits 127 |
| Playwright `// spec:` headers | **GitHub Actions** — `spec-headers.yml` (paths under `tests/`); also before E2E in reusable Playwright | Local: `npm run check:spec-headers` |
| SWA config validation | **GitHub Actions** — `swa-config.yml` (paths under `staticwebapp.config.json` / validator) | Local: `npm run check:swa-config`; schema in `scripts/schemas/staticwebapp.config.schema.json` |
| Page coverage / Codecov | GitHub Actions (Playwright workflows) | `scripts/generate-page-coverage.js`; informational per `codecov.yml` |
| Hugo production build | **GitHub Actions** | `hugo-build.yml` — PRs and pushes to `main`/`develop`; catches template/render errors before deploy |
| Meta title / description length | **GitHub Actions** | `meta-title-length.yml` (rendered production `<title>` 50–60), `meta-description-length.yml` |
| Azure SWA deploy | GitHub Actions | `azure-static-web-apps-victorious-pebble-0b8f90e03.yml` (prod), `swa-deploy-nonprod.yml` (dev/test orchestrator). Nonprod wires branch gates and secrets into `reusable-hugo-swa-deploy.yml` (Hugo Docker build/upload; no npm cache on that job); blog-dev ∥ blog-test on **`develop`**, then Playwright ∥ SEO on blog-dev. Concurrency cancels superseded runs per ref. **blog-dev** (`hugo_environment: development`) adds `--buildFuture`; blog-test and production do not |
| Broken links | GitHub Actions | `link.yml` — monthly + manual; crawls from production homepage |
| Parkrun scrape PR | GitHub Actions | `parkrun-update.yml` — PR to `develop` when scrape succeeds |
| develop → main PR | GitHub Actions | `auto-pr.yml` |
| SEO crawl (Signal Diff) | GitHub Actions | `swa-deploy-nonprod.yml` (blog-dev after deploy) and production SWA workflow; manual `seo-check.yml` |
| Pa11y nightly | GitHub Actions | `pa11y-nightly.yml` — builds `pa11y-scanner` on `ubuntu-latest` → GHCR, then full sitemap on ARC; hard per-page timeouts + 90m budget; infra/incomplete scans fail the job. Image-only refresh: `pa11y-image.yml` |
| 30-day issue schedule | GitHub Actions | `issue-schedule.yml` — Mondays 09:00 UTC + manual; [repo-automation](https://github.com/funkysi1701/repo-automation) `@v1`; each week slots ≥1 `[Content Suggestion]` when open |
| Blog post idea | GitHub Actions | `blog-post-idea.yml` — Wednesdays 09:00 UTC + manual; opens one `[Content Suggestion]` issue via GitHub Models (skips near-duplicates of posts/closed suggestions from the last 90 days) |
| Tech debt scan | GitHub Actions | `tech-debt-scan.yml` — Fridays 09:00 UTC + manual; [repo-automation](https://github.com/funkysi1701/repo-automation) `@v1` + [`.github/tech-debt-hotspots.txt`](.github/tech-debt-hotspots.txt) |
| Home popular refresh | GitHub Actions | `home-popular-update.yml` — Mondays 06:30 UTC + manual; Cloudflare Web Analytics top pages → `data/home_popular.toml` PR into `develop` |

## Branches and deploy

| Branch | Target |
|--------|--------|
| **`main`** | Production — GHA → Azure SWA (`www.funkysi1701.com`) |
| **`develop`** | Integration — GHA → SWA dev + test (`blog-dev`, `blog-test`) |
| **`feature/*`** | GHA → SWA dev only (`https://blog-dev.funkysi1701.com` — review unpublished posts here) |

There is no `dev` branch; use **`develop`**. `.github/workflows/auto-pr.yml` can open or refresh a develop → main PR. New posts use `draft = false`; “draft” means blog-dev review, not Hugo `draft = true`.

## Scope

Make the smallest change that satisfies the task. Do not refactor unrelated code or add dependencies without clear need.

## Further reading

| Path | Purpose |
|------|---------|
| [`docs/AI_CONTEXT.md`](docs/AI_CONTEXT.md) | AI entry point — tool map, OpenSpec, anti-patterns |
| [`.cursor/rules/funkysi1701-blog-core.mdc`](.cursor/rules/funkysi1701-blog-core.mdc) | Always-applied Cursor entry (slim; links AI_CONTEXT) |
| [`.cursor/rules/content-posts.mdc`](.cursor/rules/content-posts.mdc) | Content/posts — front matter, SEO lengths, alt text |
| [`.cursor/rules/playwright-tests.mdc`](.cursor/rules/playwright-tests.mdc) | Playwright — `BASE_URL`, `// spec:`, CI gates |
| [`.cursor/rules/hugo-layouts.mdc`](.cursor/rules/hugo-layouts.mdc) | Hugo templates — theme overrides, build verification |
| [`.cursor/rules/parkrun-generated.mdc`](.cursor/rules/parkrun-generated.mdc) | parkrun generated block and update script |
| [`.cursor/hooks.json`](.cursor/hooks.json) · [`.cursor/hooks/README.md`](.cursor/hooks/README.md) | Cursor hooks (meta, shell guard, stop checklist) |
| [`.cursor/skills/`](.cursor/skills/) | Cursor project skills (parkrun, meta, Playwright healer, OpenSpec) |
| [`openspec/config.yaml`](openspec/config.yaml) | OpenSpec project context for medium/large changes |
| [`.github/copilot-instructions.md`](.github/copilot-instructions.md) | Slim always-on Copilot edit guidance |
| [`.github/issue-schedule-prompt.md`](.github/issue-schedule-prompt.md) | Prompt for weekly 30-day issue schedule ([repo-automation](https://github.com/funkysi1701/repo-automation)) |
| [`scripts/blog-post-idea/README.md`](scripts/blog-post-idea/README.md) | Weekly blog post idea → content-suggestion issue (GitHub Models) |
| [`.github/tech-debt-prompt.md`](.github/tech-debt-prompt.md) | Prompt for weekly tech-debt scan ([repo-automation](https://github.com/funkysi1701/repo-automation)) |
| [`scripts/home-popular/README.md`](scripts/home-popular/README.md) | Weekly Cloudflare top-pages refresh of the home Popular strip data |
| [`README.md`](README.md) | Human-oriented setup, testing, deploy, and Zaraz analytics inventory |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | PR checklist, branch workflow, merge readiness |
| [`specs/funkysi1701-test-plan.md`](specs/funkysi1701-test-plan.md) | E2E scenario plan (`// spec:` comments in `tests/`) |
| [`.cursor/mcp.json`](.cursor/mcp.json) | Cursor MCP: `@playwright/mcp` (browser/console) + `playwright-test` (test runs) |
| [`.vscode/mcp.json`](.vscode/mcp.json) | VS Code / Copilot Playwright Test MCP (`run-test-mcp-server`) |
