# Development Guide — Conventions and AI-Assisted Workflow

> Status: PROPOSED · v0.1 · 2026-12-04
> Applies to human developers and AI coding tools alike. If an AI environment is used, §5 applies. **D-16 answered (2026-12-05): option (a)** — conventional Git repository + an AI coding assistant; Google AI Studio is not used, so the AI Studio checks of §5.3 are not applied (`OPEN_QUESTIONS.md`, *Answered decisions*).

## 1. Workflow
1. Pick **one task** from the current phase file (`phases/PHASE_0X.md`, IDs like `P3-07`).
2. Create a branch `p3-07-short-name`.
3. Implement only that task's scope, plus its tests and doc updates.
4. Run locally: `pnpm typecheck && pnpm lint && pnpm test && pnpm test:int`.
5. Open a PR using the template (task ID, what changed, BR-IDs covered, test evidence, migration notes).
6. CI green + review → merge → tick the task in the phase file.

## 2. Coding conventions (backend)
- **Module boundaries:** import other modules only via `modules/<name>/index.ts`. Never write another module's tables.
- **Services** take `(tx, input, actor)`; are pure of Express; return domain objects; throw typed `DomainError(code, details)`.
- **Mutations** run in `withTransaction`. Status changes use guarded updates (`WHERE status = $expected`).
- **Money:** only `packages/money` types (`Money`, `bigint`). No `number` for amounts; no floats; no `toFixed`. JSON boundary uses strings.
- **Ledger:** only `ledger.post()` via a named posting-rule builder. Never insert ledger rows directly.
- **Time:** inject `clock.now()`. No `new Date()` in business logic.
- **IDs:** `ids.newId()` (UUIDv7).
- **Validation:** zod schemas from `packages/contracts` at the route edge. `.strict()` objects.
- **Errors:** never leak stack traces or SQL to clients; log with `requestId`.
- **Logging:** no PII; use the logger's redaction.
- **Dependencies:** adding a runtime dependency needs a one-line justification in the PR. Prefer the existing stack.

## 3. Coding conventions (frontend)
- Logical CSS only (`I18N_RTL_GUIDE.md` §3.2). Semantic tokens only.
- Every user-visible string goes through i18n; Arabic first.
- Server state through TanStack Query hooks generated per contract; no ad-hoc `fetch`.
- Prices only via `<Price>`; money input only via `<MoneyInput>`.
- Every data view implements loading/empty/error/offline states (`DESIGN_SYSTEM.md` §3).

## 4. Database changes
- Edit Drizzle schema → `pnpm db:generate` → **read the SQL** → add hand-written SQL migration for triggers/constraints if needed → `pnpm db:migrate` → tests.
- Never edit a merged migration. Never use `drizzle-kit push` against shared databases.
- Migrations touching `ledger_*`, `payouts`, `refunds`, `cod_*`, `inventory_*` require a second reviewer.

## 5. Working with AI coding tools (including Google AI Studio)

### 5.1 Ground rules
1. **One task per session.** Give the tool the task ID and its acceptance criteria, not "build the checkout".
2. **Always provide context files** in the prompt: the task block from the phase file, the relevant sections of `DATABASE_DESIGN.md` / topic doc, the module's `index.ts`, and the existing files to modify.
3. **List files allowed to change.** Anything else must stay untouched. Reject outputs that rewrite unrelated files.
4. **Never paste secrets**, real customer data, or production config into an AI tool.
5. **Tests first or alongside.** The output must include tests that fail without the change.
6. **Human review is mandatory** for: migrations, ledger/finance/COD code, auth/permissions, file upload handling.
7. **No invented integrations.** If the tool proposes calling a payment/courier/SMS API, reject it unless the API is listed as Verified in `EXTERNAL_DEPENDENCIES.md`.
8. **Keep exports runnable.** Code must run with standard commands (`pnpm install`, `pnpm dev`, `pnpm test`) outside the AI environment.

### 5.2 Prompt template

```
ROLE: You are implementing task <ID> in the Souq Al-Sham monorepo.
READ FIRST (provided below): <phase task block>, <doc sections>, <existing files>.
SCOPE: Only change/create these files: <list>. Do not modify any other file.
RULES:
- TypeScript strict. Money = bigint minor units via packages/money; never floats.
- Use Tailwind logical utilities only (ms/me/ps/pe/start/end); all strings via i18n (ar first).
- Mutations inside withTransaction; guarded status updates; idempotency where specified.
- Do not add dependencies unless listed: <allowed deps>.
- Do not call any external API not listed as verified.
DELIVERABLES:
1. Code changes (full file contents for each file in scope).
2. Tests: <test names / BR-IDs to cover>.
3. Commands to run: pnpm typecheck && pnpm lint && pnpm test && pnpm test:int
4. A short note listing assumptions and anything left undone.
ACCEPTANCE: <copied acceptance criteria>.
```

### 5.3 Google AI Studio specifics **[VERIFY current capabilities before relying on them]** · *(2026-12-05) AI Studio is not used (D-16 = (a)): the first two items are not applied in the current workflow; the last two rules still apply to any AI environment.*
- Check (Phase 0) whether the current AI Studio build environment can: run a Node/Express server, connect to PostgreSQL, run migrations and Vitest, and export a project that runs unchanged locally. Record the result in `EXTERNAL_DEPENDENCIES.md` (new item EXT-DEV-01).
- If any of these is missing: use AI Studio only for **isolated front-end components** (inside `packages/ui` or a single page), then copy them into the repo through a normal PR with tests. Backend, migrations and finance code are developed in a conventional environment.
- Never let an AI environment regenerate whole apps on top of existing working code. Changes enter through PRs into the Git repository, which is the source of truth.
- After every import from an AI environment, run the full CI locally before opening the PR.

## 6. Definition of Done (task)
- [ ] Scope limited to the task; unrelated files untouched
- [ ] Types, lint, unit, integration tests green locally and in CI
- [ ] New/changed BR-IDs covered by named tests
- [ ] i18n keys in ar/en/tr; RTL checked for UI work
- [ ] Docs updated (topic doc, `DATABASE_DESIGN.md`, API catalogue) if behaviour/schema changed
- [ ] Migration reviewed (if any); second reviewer for finance/inventory tables
- [ ] Phase file task ticked with PR link
