# Questioning Protocol

Ask only questions that materially influence template contents. Max 10 questions total.

## Question Tags

- `[blocking]` — must answer before generating templates
- `[important]` — significantly improves quality / reduces rework
- `[optional]` — preference-level; safe defaults exist

Each question includes a one-line "why" tying it to a template section or guardrail.

## Triggered Questions (ask only what scan reveals)

| Scan Finding | Question |
|---|---|
| Migrations tooling | DB reset/backfill/rollback/testing policy? |
| HTTP/WS dependencies | Record/replay + fixture storage constraints? |
| Monorepo structure | Where do templates live? How do commands differ? |
| No tests/CI | What canonical verification commands should be used? |

## Common Questions (ask only what you cannot infer)

1. `[blocking]` **Template variants** — "Which templates? (e.g., `feature`, `etl_http_ws`, `db_migration`, `refactor`)" — determines bundled templates.
2. `[blocking]` **Test integrity policy** — "Mock rules? (mock boundaries only / record-replay / never mock core transforms)" — populates guardrails.
3. `[blocking]` **Data capture constraints** — "Store captured payloads under `tests/fixtures/`? Size/PII constraints?" — populates test-data plan.
4. `[blocking]` **Destructive actions boundary** — "Allowed DB reset patterns in tests? (transactions/temp schema/containers)" — prevents unsafe agent behavior.
5. `[important]` **Type discipline** — "Stance on Optional/None? (forbid unless justified?)" — shapes interface contracts.
6. `[important]` **Review workflow** — "Stop at preview for approval, or write files and review diffs?" — controls collaboration flow.

## Template Delta Preview

Before writing files, show the user:
- Which variants will be created
- Repo-specific defaults baked in
- Tightened guardrails from project norms
- Any unresolved `[blocking]` items

Stop and resolve all `[blocking]` items before proceeding.
