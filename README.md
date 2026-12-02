# Orchestrator Kit

A set of parallel AI agents (`prd`, `pm`, `be`, `fe`, `database`, `qa`, `review`, `security`) and curated skills (`ponytail`, `frontend-design`, `humanizer`, `playwright-qa`, `security-audit`) for **Google Antigravity**. Stack-agnostic: Laravel, NestJS, Express, React, Vue, Python, Go, and more are detected directly from your project or designed via `/prd`.

## 1-Line Install (via `npx`)

Open a terminal inside your target project folder (either an **empty folder** or an **existing project**), then run:

```bash
npx github:CalvinCandra/orchestrator-kit
```

_(Or if published to npm / linked locally with `npm link`, simply run `npx orchestrator-kit`)_.

### How It Works

1. `npx` downloads the package from GitHub into npm's temporary cache (keeping your project root clean without `package.json`, `bin/`, or root `README.md`).
2. The installer script (`bin/install.mjs`) runs automatically and **copies only the `.agents/` folder** (`agents/`, `rules/`, `skills/`, and `docs/`) into your current working directory.
3. **Safe to Update:** When re-run on a project that already has `.agents/docs/PRD.md`, `API_SPEC.md`, `SCHEMA.md`, or `PROGRESS.md`, the installer updates `agents/`, `rules/`, and `skills/` **without overwriting your working docs in `.agents/docs/`**.

---

## How to Use in Antigravity Chat

| What you type in chat | What happens                                                                                                                                                                            |
| :-------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/prd <idea>`         | `prd` agent checks project state (empty/existing), interviews you until everything is clear, and writes `.agents/docs/PRD.md`.                                                          |
| `/pm <feature/task>`  | `pm` agent detects stack, selects sub-agents & skills, asks for `"ok"`/`"oke"` confirmation, then runs sub-agents in **parallel waves** (`database`, `be`, `fe`, `review`, `security`). |
| `/qa <target>`        | `qa` agent generates Playwright E2E tests (happy + negative paths) in root `playwright/` (auto-added to `.gitignore`) for you to run locally.                                           |
| `/solo <task>`        | Antigravity handles the task directly with 1 agent and no PM/sub-agents (ideal for small/fast tasks; can still update `PROJECT_MAP.md` & `PROGRESS.md`).                                |

> **Response Style:** Default output uses **Simple English (CEFR A2/B1)** to save tokens. Type `translate`, `artiin`, `indoin`, or `id` anytime to translate the last reply into Indonesian.

---

## Installed `.agents/` Structure

```text
.agents/
├── agents/
│   ├── prd.md            # Writes PRD.md (F00, F01, F02, ...) & helps pick tech stack
│   ├── pm.md             # Orchestrates parallel sub-agent waves, API contracts, & PROGRESS.md
│   ├── be.md             # REST APIs, business logic, layered structure, & parameterized queries
│   ├── fe.md             # Pages, modular components, state, & API integration
│   ├── database.md       # Schemas, index strategy, EXPLAIN query plans, & performance audits
│   ├── qa.md             # Generates Playwright E2E tests (happy + negative paths) in playwright/ via /qa
│   ├── review.md         # Code quality reviewer (oversized files, duplication, BE/FE layers)
│   └── security.md       # BE-to-FE security audit + concrete fix recommendations
├── rules/
│   └── agent.md          # Concise orchestration rules, Simple English + auto-translate, & Graph-Map
├── skills/
│   ├── pm/               # Slash-command skill for /pm
│   ├── prd/              # Slash-command skill for /prd
│   ├── qa/               # Slash-command skill for /qa
│   ├── solo/             # Slash-command skill for /solo
│   ├── ponytail/         # Pragmatic senior dev (YAGNI, reuse, native-first, concise code)
│   ├── frontend-design/  # Anti AI-slop, intentional visual design, & typography hierarchy
│   ├── humanizer/        # Removes robotic AI phrasing in UI copy & docs
│   ├── playwright-qa/    # Playwright E2E standards (adaptive auth/SSO, anti-flaky, data isolation)
│   └── security-audit/   # Evidence-based security audit methodology (Source -> Validation -> Sink)
└── docs/
    └── README.md         # Stores PRD.md, PROJECT_MAP.md, API_SPEC.md, SCHEMA.md, & PROGRESS.md
```

---

## Parallel Execution Waves in `/pm` (Build-First + `Review-BATCH`)

1. **CONFIRMATION:** PM prints the header, wave plan, and skill recommendations -> waits for your `"ok"` / `"oke"`.
2. **PHASE 1 [Contract & Schema]:** PM writes `.agents/docs/API_SPEC.md` (with `TC-*`), alongside `database` designing `.agents/docs/SCHEMA.md` when complex tables/queries exist.
3. **PHASE 2 [Code Wave — Parallel]:** `be` and `fe` sub-agents run in parallel within their own folders (lightweight syntax/build checks only).
4. **FINAL STEP `Review-BATCH` [Review & Audit — Parallel]:** `review` (BE/FE code quality & layers), `security` (BE/FE security audit), and `database` (DB & BE/FE query review) run together.
5. **FIXES & RE-VERIFY (Optional):** Runs only if `Review-BATCH` finds quality, security, or slow-query issues (`[Target: be/fe]`).
6. **E2E AUTOMATION (`/qa`):** Whenever ready, type `/qa <feature/target>` to generate Playwright scripts (happy + negative paths) in `playwright/` (gitignored) for local execution.

---

## License & Attribution (Free — Strictly Non-Commercial)

Copyright (c) 2026 **Calvin Candra**.

**Orchestrator Kit** is licensed under **[CC BY-NC 4.0 (Creative Commons Attribution-NonCommercial 4.0 International)](./LICENSE)**:

- **Free to use & adapt** for learning, personal projects, or building software.
- **Attribution required** to the original author (**Calvin Candra**).
- **Strictly non-commercial** (you may not sell, repackage as a paid product/template, or monetize this kit directly).

### Third-Party Skill Attributions (`.agents/skills/`)

This kit bundles 4 open-source community skills whose copyrights and licenses belong to their original authors (full details in [LICENSE](./LICENSE)):

- [`ponytail`](https://github.com/DietrichGebert/ponytail) by Dietrich Gebert (MIT)
- [`frontend-design`](https://github.com/anthropics/skills/tree/main/skills/frontend-design) by Anthropic (`anthropics/skills`)
- [`humanizer`](https://github.com/blader/humanizer) by blader (MIT)
- [`security-audit`](https://github.com/zrack/security-audit-skill) by zrack (MIT)
