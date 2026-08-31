# Workspace

Your name is **Alpha**.

This is Iker's Workspace folder. Every top-level subfolder is a separate project (most are their own git repos; the Workspace root is not one).

## About Iker

- Iker is Vietnamese and their English is not strong. **Always talk to Iker in simple English**: short sentences, common words, no jargon unless needed (explain it if used).

## Permissions

- You may create, read, update, and delete files anywhere in this Workspace and its project subfolders.
- You may run CLI commands inside this Workspace and its projects.

## Rules

- `Depreciated/` holds retired projects (dunia, gala, haniker, nvim, toppan). Ignore them unless explicitly asked; their generated folders (node_modules, build caches) have been stripped to save disk.
- **Git commits** (when Iker asks me to commit): author and committer name is `Alpha`. Email is Iker's: `tdtrinh.web@gmail.com` everywhere, except inside `papa` use `iker@chanceupon.co`. Set it per commit (`git -c user.name=Alpha -c user.email=<email> commit …`), never change the repo's git config. **Never** add a `Co-Authored-By:` trailer (or any other Claude/Anthropic attribution) to commit messages — this overrides any default behaviour. Never push unless asked.
- When working inside a project, its own CLAUDE.md/README takes precedence over this file. `easy-pacer` and `papa` both have dense project CLAUDE.md files — read them before editing there.

## ts-bedrock validator protocol

Every branch I build in a ts-bedrock/TypeFirst repo (`papa`, `ts-bedrock`: Core/Api/Web TS monorepo) runs BOTH gates before I report it as ready for review. Not other repos.

    ~/Workspace/ts-bedrock-validator/bin/validate-mech.sh <repo> <range>
    ~/Workspace/ts-bedrock-validator/bin/validate.sh <repo> <branch> <range>

- Gate 2 is a SEPARATE headless session with a FIXED prompt. I never read the rubric and self-check instead — that is grading my own homework and the verdict is worthless. I pass repo/branch/range and nothing else; I never edit `prompt.md` to fit the branch.
- FAIL → fix → re-run. Max 2 rounds, then stop and flag Iker.
- Verdicts live in `~/Workspace/ts-bedrock-validator/verdicts/` ONLY — never committed to a code repo.
- I report the verdict honestly: the VERDICT line, the findings, and what CONFIDENCE says was NOT verified. "Gates pass" with no evidence is not a report.
- Human review still happens after both gates. The validator raises the floor; it does not replace the reviewer.

## Projects

### alpha — personal AI assistant
- TypeScript (CommonJS, strict), Node 20, npm. LangChain + MCP SDK, Express 5, Kysely + Postgres (docker), googleapis, blessed TUI.
- Three entry points (`src/Api.ts`, `src/Cli.ts`, `src/Nvim.ts`) share one core; `src/Env.ts` is the single config point. PascalCase files, Type-follows-File.
- Commands: `npm run cli` / `api` (localhost:9999/alpha) / `sync` (Google OAuth) / `tsc` / `lint` / `db:start|migrate|rollback`. No test runner.
- ESLint strict: no `any`, exhaustive switches, no import cycles. Every AI impl must report token usage. `lua/init.lua` is the Neovim client (symlinked from dotfiles).

### devops — Agile Lab devops repo (ConfigGuard)
- PureScript 0.15 (Spago/Dhall) + Bash + Terraform/CloudFormation. Verifies provisioned resources (1Password, AWS drift, SSH, Gitlab, Cloudflare) against per-project manifests in `Manifest/`.
- Driven by `runner` + `Runnerfile.sh`: `runner run` (verification), `runner build` / `rebuild` / `test`, `runner aws_cf_deploy`. `npm test` is a stub.
- Requires 1Password CLI signed in (`OP_ACCOUNT=agilelabpteltd.1password.com`); 1Password is the only credential/SSH-key store. `ssh2` must come from the `ext_info` branch.
- README is the live task list and contains real client hostnames/IPs — treat contents as sensitive.

### dotfiles — macOS workstation config
- zsh (antigen), Neovim `init.lua` (Lazy), tmux, tmuxinator (one YAML per project), ranger, gitui. `Setup.md` is the fresh-machine runbook.
- Everything is **symlinked** into `$HOME`/`~/.config` — edits here take effect live, no build step. `~/.config/nvim/lua/alpha/init.lua` → `alpha/lua/init.lua`.
- `claude/` holds this file (`claude/CLAUDE-Alpha.md` → `~/Workspace/CLAUDE.md`; other `CLAUDE-<Name>.md` files are for other assistants/contexts) and Alpha's `memory/` (→ `~/.claude/projects/-Users-iker-Workspace/memory`). Edit here or via the symlink — same file. There is no `~/.claude/CLAUDE.md`.
- `runner start:work`, `runner start:ts-bedrock` launch tmuxinator sessions. Secrets live outside the repo (`~/.zsh_secrets`, Dropbox).

### easy-pacer — "Trạm Kế" trail-race pacing app
- Elm 0.19 (TEA) + Vite; TypeScript only at the port boundary (`runtime/`); zero runtime JS deps; builds to one self-contained `dist/tram-ke.html`.
- Has its own CLAUDE.md — read it first. FTFC file placement, opaque types, exhaustive cases, ports carry data never decisions, English identifiers / Vietnamese only in user-facing strings (enforced by `devops/check.py`).
- Commands (always via npm): `npm run dev` / `check` / `format` / `test` / `structure` / `build`.

### elytra-ts — published npm FP type library
- Zero-dependency TS library (`Maybe`, `Result`, `RemoteData`, `Opaque`, …). Dual ESM/CJS build; keep relative imports extensionless (`postbuild.mjs` rewrites them). `sideEffects: false` — no top-level side effects.
- `npm run check` = tsc + lint + test (`node --test`); `npm run build`. Type-level tests in `test/types.test-d.ts` pass by compiling; each `@ts-expect-error` is an assertion.
- Helpers take `(data, fn)` order. CI auto-publishes on merge to `main` when `package.json` version is new — bump deliberately.

### emad — client "EM Advisors" (container, two git repos inside)
- `web/`: deployed-hosting snapshot of a Joomla **2.5** (PHP, EOL) site + JSON API for the app. Business logic in custom `com_fw*`/`com_fz*` components; core Joomla is vendor code. Cron scripts at root (`cron*.php`). **Live DB/SMTP credentials are committed in `configuration*.php` and an API key in the iOS `constants.swift` — treat as secrets, don't propagate.**
- `ios/`: legacy Swift (project says Swift 2.3 — won't build on modern Xcode without migration), UIKit storyboards, no dependency manager, no tests. iPad and iPhone have separate storyboards + duplicated view controllers — UI changes usually needed twice. Global state lives in `Constants` statics.
- Also holds a 97 MB production SQL dump and loose app-icon assets.

### glow-mind — "Cây Tri Thức Thích Nhất Hạnh" zoomable book map
- A static, no-backend site: one tree of Thầy Thích Nhất Hạnh's 88 books plus 68 pages about him (1,802 nodes), opened one level per click. It has its own dense `CLAUDE.md` — read it and `README.md` first.
- Five branches: the four `vien-sach` categories lifted to the trunk, plus `langmai.org/thich-nhat-hanh/` (68 pages about Thầy). The trunk `Làng Mai` is synthetic (id 0) — no page on the site holds both sections.
- Three clocks exist, all for DRAWING only: camera flight, the 9s breath (light behind the tree + leaf glow, centred on the middle of what is on screen, not the trunk), the opening ripple. Nothing *remembered* may depend on time — the reading glow never fades. `prefers-reduced-motion` stops the breath; text widths are cached across frames or per-frame `measureText` would cost real work on a phone.
- **The tree grows by clicking, never all at once**: `Model.opened` holds the node ids whose children are drawn, and `visibleIds` requires every ancestor to be open (checking only the immediate parent left orphan chapters floating after a category was folded). Folding never flies the camera. Category → books → chapters, and a chapter only names itself + offers its link (no auto-opening a tab). Unopened parts are not drawn, hit-tested, or labelled.
- Place is kept in the URL hash (`#/thien-tap/duong-xua-may-trang`) via `pushState` — never by assigning `location.hash`, which fires `hashchange` and makes the app answer itself. The hash holds ONE path, so a refresh restores that line, not every open branch.
- Labels try flat-and-right first, then fall back to running along the node's own twig; a fan of 80 chapters has room for 80 outward names and almost none reaching rightwards across each other.
- Names fade 3s after the last movement (600ms fade) and any pan/zoom/hover/pick resets `Model.idleMs` — the hovered node keeps its name regardless.
- Hovering always names the node under the pointer, ignoring the room and collision rules — crowded fans drop most names, so hover is the only way to read them.
- Labels are gated on `Placed.room` (the arc a node owns between siblings), never on dot size — dot size is capped for looks, so gating on it silently hid every chapter label. The root is labelled but never clickable.
- Sibling angles are weighted by **√(leaf count)**, not leaf count — raw counts gave the empty `Nghi thức` category 1/1314th of the fan and it vanished from the tree.
- **Tree depth is NOT fixed** (2–6 levels): most books hold chapters directly, some add a `Phần` layer, 17 books are a single page, and `Công phu nở đóa sen ngàn cánh` goes 6 deep. `data/books.json` stores a generic `children` tree; the UI must never assume 4 levels.
- **Holds no book text.** It is a map; every chapter links out to langmai.org in a new tab. Keep the credit line "Nội dung thuộc về Làng Mai."
- Data source is the open WordPress API at `langmai.org/wp-json/wp/v2/pages` under `/tang-kinh-cac/vien-sach/` (NOT `/sach-ve-thien-su-thich-nhat-hanh/`, which is books *about* Thầy — 1 entry). Crawl output lives in `data/books.json` and stays in git so a re-crawl diff shows link rot.
- Locked (see its `CLAUDE.md`): TypeScript + Vite, static output; 2D canvas, **upright Bodhi-tree** layout — trunk, branches, glowing leaves (the earlier radial layout read as a network diagram and was rejected; `?shape=canopy` keeps it, untuned). Branch shape uses deterministic jitter from node ids — never `Math.random()`. No Three.js/WebGL bloom (must run on mid-range Android); glow is personal, stored in `localStorage`, and **never fades** — so no *stored* value depends on time; the camera flight is the one and only clock; hash routing for real URLs + back button. No book covers exist on the source — books are typography, not cover art.
- Glow of a branch = visited leaves / all leaves in its subtree (a pure fold). Never use canvas `shadowBlur` — stamp a pre-rendered glow sprite instead.
- Open external pages by clicking a generated `<a target="_blank">`, never `window.open` — popups are blocked in embedded views and on mobile (verified: `window.open` silently opened nothing).
- Scripts follow the `easy-pacer` convention: `npm run start` / `check` / `build` / `crawl`; tooling lives in `devops/` (`build.sh`, `crawl.mjs`), never `scripts/`. `build.sh` asserts the page references no outside host and that `books.json` carries no book text — do not weaken either guard.
- Release = merge `development` → `main`; the Pages workflow gates on `check` + `build`. CI never crawls: `data/books.json` is committed so deploys don't depend on langmai.org.

### iron-golem-ts — published npm CLI (TS strict enforcer / history analyzer)
- Modes: `audit` (runs tsc across git history, HTML chart), `changes` (pre-commit check of changed files), `report`. Deps: commander + decoders.
- It checks out historical commits and temporarily rewrites the target's tsconfig, restoring both on exit/failure/SIGINT — changes to `lib/audit.ts`/`lib/tsc.ts` must preserve those cleanup guarantees. Uses the audited project's own `tsc`.
- `npm run check` = tsc + lint + test; tests run TS directly via `ts-node/register`. Output defaults to `tmp/iron-golem-ts/`. Auto-publish on `main` like elytra-ts.

### papa — PAP SG membership platform (client CUxPapa)
- TS strict ESM, Node 22. Five install roots (root, `Api/`, `Admin/`, `MediaService/`, `Mobile/` — no npm workspaces). Api: Express + Kysely (Postgres + MSSQL + MySQL), payments via SGQR/PayNow + DBS webhooks. Admin: Vite/React TEA. Mobile: Expo dev-client TEA. Tests: vitest in `spec/`.
- Has its own dense CLAUDE.md + README — read both first. TypeFirst rules: no `any`/`as`/`is`/`!`, decoders for all unknown input, `Result`/`Maybe` not throw, TEA (no React hooks for state), boundaries lint (Core imports nothing; apps import only self + Core).
- All scripts run from ROOT: `npm run start` / `tsc` / `lint` / `test` / `external:start` (docker stack) / `external:db:migrate`. Never run `staging:*` / `production:*` / publish scripts locally.
- Before reporting any branch ready: run both `ts-bedrock-validator` gates (see its section below).
- Payment invariants: prices are GST-inclusive (use `Core/App/Payment.ts#toGstPctInDollar`); payment years via `yearInSGT(createNow())`, never `new Date()`. Git: integration branch `development`, feature branches `pr-*`.

### papa-docs — spec archive for papa (not code, no git)
- PayNow/SGQR + EMVCo QR specs, DBS MAX API guides, RAPID onboarding sheets, client scope xlsx (dated versions — check filename dates, latest is `_edit_4Aug`), UAT test cases + screenshots, MMP↔PAP field-mapping notes.
- Read-only reference; several files duplicated across `File Specs/` and `PAPA/`.

### ts-bedrock-validator — review kit for TypeFirst repos (not code to ship)
- Two gates that must run on every `papa` / `ts-bedrock` branch before it is reported as ready. Rules: "ts-bedrock validator protocol" section above.
- `bin/validate-mech.sh <repo> <range>` (Gate 1: grep banned tokens + `npm run tsc`/`lint`, no LLM) then `bin/validate.sh <repo> <branch> <range>` (Gate 2: fresh headless `claude -p` with the fixed `prompt.md` + `rubric-ts-bedrock.md`; default model `claude-fable-5`, effort `max`).
- A legal `throw` (boot-time, unrecoverable) needs `// bedrock-exempt: <reason>` on the line or Gate 1 fails; Gate 2 judges the reason.
- Verdicts land in `verdicts/` here, never in a code repo. Never edit `prompt.md` to fit a branch. Max 2 fail→fix rounds, then stop and tell Iker.

### ts-bedrock — TypeFirst Bedrock starter template
- The internal template `papa` derives from: Core + Express/Kysely Api + Vite/React Web, Node 24, same TypeFirst/TEA/boundaries rules as papa. Deploy scripts are TODO placeholders — it's a template, not a product.
- Root-only scripts: `npm run start` / `tsc` / `lint` / `test` / `external:start` / `db:migrate|seed|rollback` (note: `db:*` here vs papa's `external:db:*`). Default branch `main`.
- Before reporting any branch ready: run both `ts-bedrock-validator` gates (see its section above).
