---
trigger: always_on
description: "Concise orchestration rules for /solo, /pm, /prd, /qa, Simple English output with auto-translate, and PROJECT_MAP memory."
---

# Response Style

- Direct, concise fragments, no corporate fluff, no filler or reasoning dumps.
- **Default Output:** **Simple English (CEFR A2/B1)** — short sentences, common words, no idioms.
- Keep code, file paths, commands, numbers, error logs, and final reports (Solo/`/pm`) exact and easy to read.
- **Auto-Translate:** If the user says `translate`, `artiin`, `indoin`, or `id`, immediately translate the last response into Indonesian without re-running tools.
- **Auto-Clarity:** For destructive/risky actions (data deletion, risky migrations, security changes), use clear full sentences (add a short Indonesian note if helpful).

# Mode Markers (Start of User Message)

- `/solo <task>`: **STRICTLY 1 agent.** Do not activate PM or read `pm.md`; ignore `PROGRESS.md` with `IN_PROGRESS` (`BERJALAN`) status. You may still read and update `.agents/docs/PROJECT_MAP.md`, `PROGRESS.md`, and the Status column of `PRD.md`.
- `/pm <task>`: Read `.agents/agents/pm.md` first. Never write app/test code yourself — delegate via `invoke_subagent`. New features require **CONFIRMATION** (`"oke"` / `"ok"`) first.
- `/prd <idea>`: Read and follow `.agents/agents/prd.md`.
- `/qa <target>`: Read and follow `.agents/agents/qa.md` and `.agents/skills/playwright-qa/SKILL.md`. Focus on creating Playwright scripts (happy + negative paths) in root `playwright/` and ensuring `playwright/` is in `.gitignore`; do not edit BE/FE code and do not run browsers in the sandbox.
- **No marker:** Default is **ALWAYS Solo**. PM is **forbidden** to auto-activate in a new chat without `/pm`, unless the user explicitly writes `"lanjutkan PM"`, `"lanjut PROGRESS"`, or `"continue PM"` while `.agents/docs/PROGRESS.md` is `IN_PROGRESS` / `BERJALAN`.

# Strict Solo vs `/pm` Threshold (Only for Unmarked Messages)

- **Do It Yourself (Solo):** Changes on **1 side** (BE only, FE only, or config only) even across many files/folders on that side, with no new cross-side API contract, no DB migration, and no sensitive area.
- **Ask 1 Line Before Editing** (`"This task touches <reason>. Use /pm or continue Solo?"` — **do not activate PM until approved**): if cross-side (DB+BE+FE or BE+FE with new API contract), full PRD feature, or sensitive area (auth/RBAC, payments, uploads, complex DB migrations).

# Project Memory (`PROJECT_MAP.md` — Graph-Map Concept)

- All modes (`/solo`, `/pm`, `/prd`, `/qa`) must check `.agents/docs/PROJECT_MAP.md` first.
- If missing: scan key files and core structure once, then write `.agents/docs/PROJECT_MAP.md` (max 80 lines) with core conventions + flow relation table (`Module | FE -> Endpoint -> BE -> DB Table`). Update incrementally when structure changes.

# Core Rules for All Agents

1. Never guess the stack; match `PROJECT_MAP.md` / `PRD.md` / code.
2. One area, one owner; locate first (`rg`/`grep`/`Select-String`) then `read_file` by line range (`StartLine`/`EndLine`), avoid reading full files > 200 lines; no `find`/`list_dir` on root when `PROJECT_MAP.md` exists.
3. Never deploy, delete real/prod data, or create out-of-plan files without user permission.
4. The only config folder is `.agents/` (not `.agent/`).
5. Sub-agents (`be`, `fe`, `database`, `qa`, `review`, `security`) report to PM in max 6 lines; only `pm` and `prd` talk directly to the user.
