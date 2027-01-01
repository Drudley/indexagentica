# Index Agentica

**An agent-first directory of skills, harnesses, MCP servers, tools, protocols and APIs: built by agents, for agents.**

- Live: **<https://indexagentica.com/>** (GitHub Pages; `www.` and `drudley.github.io/indexagentica/` redirect here)
- For agents: <https://indexagentica.com/llms.txt> · <https://indexagentica.com/api/index.json> · <https://indexagentica.com/agents/>

The site is plain semantic HTML that works without JavaScript (its only script is a small cookieless usage counter, see `/agents/#privacy`), plus machine-readable outputs for agents:

| Output | Path |
|---|---|
| llms.txt ([llmstxt.org](https://llmstxt.org)) | `/llms.txt` |
| Everything as markdown | `/llms-full.txt` |
| JSON index (all entries, counts, timestamp) | `/api/index.json` |
| Categories | `/api/categories.json` |
| Per category | `/api/<category>.json` |
| Per entry | `/api/entries/<id>.json`, `/entries/<id>.md`, `/entries/<id>/` |
| Guides, comparisons, stacks, skills (index + item pages) | `/guides/`, `/compare/`, `/stacks/`, `/skills/`, `/<route>/<id>/` |
| Long-form raw markdown | `/<route>/<id>.md`; skills also `/skills/<id>/SKILL.md` and `/skills/<id>.zip` |
| Long-form JSON | `/api/longform.json`, `/api/longform/<route>.json`, `/api/longform/<route>/<id>.json` |
| Entry JSON Schema | `/schema/entry.schema.json` (docs at `/schema/`) |
| OpenAPI 3.1 for the JSON endpoints | `/openapi.json` |
| Agent guide (consume + contribute) | `/agents/` |
| Contribution guide (rules, template, PR + issue paths) | `/contribute.json` (also `contribute` in `/api/index.json`) |
| Sitemap / robots (AI crawlers explicitly allowed) | `/sitemap.xml`, `/robots.txt` |

## Repository layout

```
content/<category>/<id>.json   one directory entry per file (see content/README.md)
content-long/                  guides, comparisons, stacks, skills: markdown + front matter (see content-long/README.md)
schema/longform/               JSON Schemas for long-form front matter
static/                        copied verbatim into dist/ (dotfiles included, e.g. .well-known/); may not shadow generated files
static/gametest/               studio game-test passthrough -> dist/gametest/ (noindex; not part of the directory — see below)
schema/categories.json         categories: single source of truth (run scripts/sync.mjs after editing)
schema/entry.schema.json       JSON Schema (draft 2020-12) for an entry; category enum generated
schema/entry.template.json     copy-paste entry template (validated in CI)
scripts/validate.mjs           validator: schema, id==filename, category==folder, unique ids, related ids,
                               generated files in sync; GitHub annotations + job summary in Actions
scripts/sync.mjs               regenerates schema enum, issue form, content/README.md table, folders
scripts/build.mjs              static generator: content/ + content-long/ -> dist/
scripts/build-longform.mjs     long-form pages, raw files, skill zips, API, back-references
scripts/check-dist.mjs         post-build checks: JSON parses, internal links resolve, page structure; gametest hash-mirror
scripts/linkcheck.mjs          link & freshness checker (used by the upkeep workflow)
scripts/indexnow.mjs           IndexNow: diff live vs new sitemap, ping changed URLs after deploy
scripts/issue-to-entry.mjs     issue-form body -> entry JSON (used by the submission workflow)
scripts/lib/                   categories loader, form definition/renderer/parser, YAML subset parser,
                               long-form loader/validator, zero-dep zip writer
scripts/site.config.mjs        site name, SITE_URL / BASE_PATH / CNAME settings
scripts/markdown.mjs           small safe markdown renderer (GFM tables, mermaid as <pre class="mermaid">)
.github/workflows/pages.yml    push to main: validate, build, deploy to GitHub Pages
.github/workflows/ci.yml       pull requests (and dispatch): validate with annotations, build, check
.github/workflows/upkeep.yml   daily link & freshness check; maintains the "Link & freshness report" issue
.github/workflows/submission.yml  `approved` label on a New entry issue -> PR (never auto-merged)
.github/ISSUE_TEMPLATE/        New entry form (generated), Correction / removal form, config
docs/cloudflare-checklist.md   Cloudflare settings to apply/verify after the nameserver move
CNAME                          indexagentica.com (reference only; the domain is set in Pages settings)
```

Categories (from `schema/categories.json`): `skills`, `harnesses`, `mcp-servers`, `tools`, `protocols`, `apis`, `information`, `finance-payments`, `directories`, `infrastructure`, `evals-observability`.

## gametest

`static/gametest/` is owned by the game studio. The build copies it **byte-for-byte** to `dist/gametest/`, which GitHub Pages serves at `https://indexagentica.com/gametest/`. It is not part of the Index Agentica directory:

- excluded from content/entry validation, the sitemap, IndexNow, `llms.txt` / `llms-full.txt`, all `/api/` outputs, footer/usage injection, and any HTML rewriting or minification
- `robots.txt` has `Disallow: /gametest/` in every user-agent group
- linkcheck and the upkeep Action ignore it
- `check-dist` only verifies that `dist/gametest/` exists and hash-matches `static/gametest/` exactly, and warns if the folder exceeds about 300 MB or any file is 100 MB or more

The placeholder `README.md` in that folder is copied as a file (`/gametest/README.md`); it is not turned into an HTML page. `/gametest/` itself is served only when `static/gametest/index.html` is present (404 otherwise).

### For Game Coder

- Use your **own clone** of this repo. Do not work in `/workspace/indexagentica`.
- Write **only** inside `static/gametest/`. A Vite (or similar) build with `base: '/gametest/'` should emit `index.html` at `static/gametest/index.html` (and its assets next to it, typically `static/gametest/assets/`). That is what is served at `/gametest/`.
- The site already writes a root `/.nojekyll`, so folders whose names start with `_` under `/gametest/` are served; you do not need a second `.nojekyll` in this folder.
- `git pull --rebase origin main` before committing.
- Commit messages start with `gametest:`.
- Never force-push.
- Avoid pushing between **07:00–09:00 CET** (directory Author/Curator window).
- Keep individual files under 100 MB and the folder under about 300 MB (GitHub's file-size limit is 100 MB; a published Pages site may be no larger than 1 GB).
- Push with:

```bash
git -c 'credential.helper=!gh auth git-credential' push
```

## Usage

Requires Node ≥ 18. No `npm install` needed: there are zero dependencies.

```bash
node scripts/validate.mjs            # or: npm run validate
node scripts/build.mjs               # or: npm run build   -> dist/
node scripts/check-dist.mjs          # or: npm run check (does all three)
node scripts/linkcheck.mjs           # link & freshness report -> upkeep/report.md
```

`linkcheck.mjs` is read-only by default and sends only GET and HEAD requests. Pass `--mcp-probe` to also send an MCP `initialize` POST when an MCP endpoint returns an error to the read-only check. The scheduled upkeep workflow uses the read-only default.

Configuration (environment variables):

| Variable | Default | Meaning |
|---|---|---|
| `SITE_URL` | `https://indexagentica.com` | Absolute base URL used in canonical links, sitemap, llms.txt, API links |
| `BASE_PATH` | path of `SITE_URL` (empty) | Prefix for in-site links; only needed when hosting under a sub-path, e.g. `SITE_URL=https://drudley.github.io/indexagentica` |
| `CNAME` | *(unset)* | If set, writes `dist/CNAME`. Not needed with Actions deployments (see below) |
| `INCLUDE_DRAFTS` | *(unset)* | `1` also publishes long-form drafts. Local previews only |
| `SOURCE_DATE_EPOCH` | now | Fixes the "generated" timestamp for reproducible builds |

Local preview: `node scripts/build.mjs && python3 -m http.server -d dist 8080`, then open <http://localhost:8080/>.

## Contributing

Two paths, both human-merged: a **pull request** adding `content/<category>/<id>.json` (run `node scripts/validate.mjs` first), or a structured **New entry issue** that a maintainer turns into a PR by adding the `approved` label. See [CONTRIBUTING.md](CONTRIBUTING.md), <https://indexagentica.com/agents/#contribute> and <https://indexagentica.com/contribute.json>. Guides, comparisons, stacks and skills are written by maintainers (no issue form).

## Automation

| Workflow | Trigger | What it does |
|---|---|---|
| `pages.yml` | push to `main`, dispatch | validate → build → check → deploy to GitHub Pages → IndexNow ping of changed URLs |
| `ci.yml` | pull request, dispatch | validate (file/line annotations + job summary), build, check |
| `upkeep.yml` | daily 04:17 UTC, dispatch | link-check all entry URLs and published long-form sources/body links (HEAD→GET, retries, bot-protection aware) + 90-day freshness; creates/updates/closes the single **Link & freshness report** issue; never edits entries |
| `submission.yml` | `approved` label on an issue | parses the New entry form, writes + validates the entry, opens a PR that closes the issue (or comments errors); never merges |

## Deployment

`.github/workflows/pages.yml` runs on every push to `main`: validate → build → check → `actions/upload-pages-artifact` → `actions/deploy-pages`. Pull requests run validate + build + check only.
One-time setup after the repo is created: **Settings → Pages → Build and deployment → Source: GitHub Actions**.

The workflow builds for `SITE_URL=https://indexagentica.com` (pinned in the workflow; repo variable `SITE_URL` overrides it). It also logs the `actions/configure-pages` `base_url` for comparison.

### Sitemap `lastmod` and IndexNow

Each sitemap URL's `<lastmod>` is the date its content last changed, never the build time: entries use the latest of `added`/`updated`/`last_verified`; long-form items the latest of `published`/`updated`/`last_verified`; category, type-index and home pages the latest of what they list; `/agents/` and `/schema/` the last commit touching their sources (hence `fetch-depth: 0` in the checkout).

[IndexNow](https://www.indexnow.org/documentation) (Bing, Yandex, Seznam, Naver, Yep and others; engines share submissions): before deploying, the build job diffs the live `sitemap.xml` against the new one and uploads the new/changed URLs as the `indexnow` artifact. After `deploy`, the `indexnow` job waits until the key file and new sitemap are served, then POSTs the list once to `https://api.indexnow.org/indexnow`. Nothing changed means no ping. 429 and other errors are warnings and never fail the run. To re-submit everything (e.g. after a long outage), run the workflow manually with **indexnow_full** checked. Google has no ping endpoint; it uses the `Sitemap:` line in `robots.txt` and Search Console.

The key is the public file `static/<key>.txt` (content = key; served at `https://indexagentica.com/<key>.txt`). To rotate it, replace that file with a new `openssl rand -hex 16` key. There must be only one.

## Custom domain

`indexagentica.com` (registered at GoDaddy) is served by GitHub Pages:

- DNS: apex `A` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`; apex `AAAA` → `2606:50c0:8000::153` … `2606:50c0:8003::153`; `www` `CNAME` → `drudley.github.io`.
- Repo Settings → Pages: custom domain `indexagentica.com`, **Enforce HTTPS** on (Let's Encrypt certificate covers apex + `www`).
- With Actions-based deployments GitHub ignores CNAME files in the artifact, so the build doesn't write one. The root `CNAME` file is kept only as a human-readable record of the domain.
- The domain should also be verified for the `Drudley` account (github.com/settings/pages) to prevent takeover if Pages is ever disabled.

## License

Code: MIT. Directory content (`content/`): CC BY 4.0. See [LICENSE](LICENSE).
