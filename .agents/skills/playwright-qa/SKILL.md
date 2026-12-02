---
name: playwright-qa
description: Guide for writing automated Playwright E2E tests in root playwright/ folder (adaptive auth/SSO, anti-flaky, happy + negative paths, data isolation, and generate-only for user execution).
---

# Playwright QA Skill

Use this guide when creating Playwright automation scripts in the root `playwright/` folder.

## 1. Location & `.gitignore`
- Put all Playwright files in root **`playwright/`**:
  - `playwright/playwright.config.ts`
  - `playwright/.env.test.example`
  - `playwright/auth.setup.ts` (if the project needs login)
  - `playwright/tests/<feature>.spec.ts`
  - `playwright/tests/e2e-main-flow.spec.ts` (optional, for full cross-feature flow)
- Ensure root `.gitignore` includes `playwright/` so automation files stay out of Git.

## 2. Adaptive Auth (Check `PROJECT_MAP.md` / Auth Code)
Match the auth strategy to the project:
- **No Auth (Public):** test pages directly without `auth.setup.ts`.
- **Standard Form / API Login:** create `auth.setup.ts` that logs in via form or login endpoint using `.env.test` credentials, then save session to `playwright/.auth/user.json` (`storageState`).
- **SSO / OAuth / 2FA:** create `auth.setup.ts` in manual mode (`--headed`) so the user logs in once locally, then save `storageState` to `playwright/.auth/user.json` for all tests to reuse.

## 3. Scenario Coverage (Happy Path + Negative Path)
Split tests **per feature/module** (based on `TC-*` in `PRD.md` / `API_SPEC.md`, or BE/FE analysis if no PRD), plus 1 main-flow file if cross-feature:
- **Happy Path:** main success flow (CRUD, submit, navigation, state changes & API responses per contract).
- **Negative Path (Required):**
  - Empty input validation, wrong format, boundary values (min/max/zero/negative).
  - Duplicate or conflicting data.
  - Unauthenticated access (`401`) and wrong role/permission (`403`).
  - API error handling (`4xx`/`5xx`) and UI empty state.

## 4. Anti-Flaky Standards
- **Must read target FE component files** before writing locators so selectors are accurate.
- Prefer semantic locators: `getByRole`, `getByLabel`, `getByPlaceholder`, `getByTestId`.
- **Avoid** brittle CSS selectors (`.class > div:nth-child(2)`) and XPath.
- **Forbidden** to use static `page.waitForTimeout()`; use web-first assertions (`await expect(locator).toBeVisible()`).

## 5. Test Data Isolation
- Use dummy data with a unique prefix (e.g. `[QA-${Date.now()}]`) so it doesn't collide with real data.
- Add cleanup in `afterEach` / `afterAll` (delete test data via UI or API) when possible.

## 6. Generate-Only Mode
- Never run Playwright browser inside the sandbox.
- Run only lightweight syntax/type check (`npx tsc --noEmit` if TypeScript exists), then give ready-to-run commands to the user.
