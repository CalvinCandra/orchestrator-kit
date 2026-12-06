---
name: folder-architecture
description: Enforce clean MVC/OOP backend and modular frontend folder architecture, distinguishing REST API vs Monolith across any tech stack. Use when scaffolding projects, creating features, or reviewing BE/FE folder structure.
---

# Folder Architecture (REST API vs Monolith)

Adapt folder names to the project's framework conventions (Laravel, Express, NestJS, FastAPI, Go, React, Vue, Next, Blade, etc.), but **always preserve the separation of responsibilities** below.

## 1. Identify Architecture Mode

Check `.agents/docs/PRD.md` or `.agents/docs/PROJECT_MAP.md` first:
- **REST API:** Backend serves JSON endpoints; Frontend consumes them via `services/`. Requires `.agents/docs/API_SPEC.md`.
- **Monolith:** Backend renders server-side views (`views/`) directly (or Inertia/SSR); no separate REST API contract required.

---

## 2. Backend Architecture (MVC / OOP)

Applies to **both REST API and Monolith**. Use encapsulated classes/modules, Dependency Injection, and Single Responsibility (one main class/responsibility per file; split files > ~200 lines).

### Core Layers (Every Folder Has a Clear Role)
1. **`routes/`** (or framework router/module): Thin endpoint/URL registration only, bound to controllers.
2. **`controllers/`**: Read HTTP requests, trigger validation, call `services/`, and return response/view. **Never** put DB queries or business logic here.
3. **`services/`**: Business logic, domain calculations, and transaction orchestration.
4. **`repositories/`** (or `models/` / `db/`): Data access and parameterized DB queries only.
5. **`helpers/`**: Shared, reusable functions/utilities used repeatedly across modules (e.g., date/currency formatters, string/pagination/file helpers).
6. **Supporting (as needed):** `middleware/`, `config/`, `types/`.

### Mode Difference (BE)
- **REST API:**
  - Must follow `.agents/docs/API_SPEC.md` (method, path, payload, status codes, error shape).
  - Use the stack's idiomatic request/response layer for contracts (e.g., `Requests/` & `Resources/` in Laravel, `dto/` in NestJS/TS, `schemas/` in FastAPI — never force one framework's folder name onto another).
- **Monolith:**
  - No separate REST API contract needed.
  - Presentation layer renders **`views/`** (e.g., Blade, EJS, Jinja, Twig) from controllers.

---

## 3. Frontend Architecture (Modular)

Keep `views/` thin: pages should only compose components and call `logic/`. Never scatter raw HTTP calls or heavy logic inside UI components.

### Core Folders
1. **Root Theme / Primary Colors** (e.g., `theme/`, `styles/tokens.*`, or root CSS variables/config): Central source for primary/secondary colors, typography, spacing, and design tokens.
2. **`assets/`**: Logos, images, icons, fonts, and static files.
3. **`components/`** (split by role):
   - **`components/layout/`**: App shell & structural layouts (Navbar, Sidebar, Footer, Header, AuthLayout).
   - **`components/ui/`**: Reusable UI primitives used repeatedly (Button, Input, Modal, Card, Table, Badge, Toast). Never put API calls here.
   - **`components/<feature>/`** (or domain folders): Feature-specific components as needed.
4. **`views/`** (or `pages/`): Thin page/screen files that assemble `components/` and call `logic/`.
5. **`logic/`** (or `hooks/` / `composables/` matching stack): Page state, event handlers, form logic, and derived data so `views/` stays clean.
6. **`services/`** *(REST API only)*: All HTTP communication (`axios`, `fetch`, `ApiClient`) with the backend. **Strictly forbidden** to write `fetch()` or `axios` directly inside `views/` or `components/`. *(In server-rendered Monolith, omit `services/` unless client-side async endpoints exist.)*
7. **Supporting (as needed):** `routes/` (or `router/`), `store/` (global state), `helpers/` (or `utils/`).

---

## 4. Architecture Checklist

- [ ] Mode (`REST API` or `Monolith`) is clear and matched.
- [ ] BE separates `routes`, `controllers`, `services`, `repositories`/`models`, and `helpers` (plus `views` for Monolith, or `API_SPEC.md` + stack-idiomatic request/response layer for REST API).
- [ ] FE has root theme/colors, `assets/`, `components/layout/`, `components/ui/`, `views/`, `logic/` (or `hooks`/`composables`), and `services/` (for REST API).
- [ ] No business logic or SQL in BE controllers; no `axios`/`fetch` in FE `views/` or `components/`.
