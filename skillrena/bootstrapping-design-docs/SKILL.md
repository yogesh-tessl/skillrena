---
name: bootstrapping-design-docs
description: "Creates design document infrastructure — templates, workflows, and a project-specific design doc skill — for a repository. Use when setting up design docs for a new project, bootstrapping an RFC process, creating a technical design template system, or when the user mentions 'bootstrapping-design-docs', 'design document template', 'RFC setup', or 'technical design process'."
---

> Run `$activate-memories` first if you have not already to get project context.

## Objective

1. Create a `design-docs/` workspace (templates + active docs + index) if it does not exist. If it already exists, ask the user how to proceed.
2. Create a **project-specific** design doc template (`base-design-doc.md` by default, or a named variant).
3. Generate a **project-specific** design-doc skill (`{DESIGN_DOC_SKILL_NAME}`, default: `creating-design-doc`) with explicit specs, mandatory test-data plans, and guardrails against agent failure modes.
4. Support repeated runs for additional template variants without breaking existing docs.

This is a **joint user-agent process**: ask targeted questions when unsure; do not finalize without user review.

## Workflow

### Step 1: Scan the repo

Run `$activating-memories` if not already done, then scan for:
- Languages, frameworks, build files
- CI entrypoints and test commands
- DB/migrations tooling
- Style rules and existing conventions

### Step 2: Ask targeted questions

Follow the protocol in [references/questioning-protocol.md](references/questioning-protocol.md). Ask only what the scan cannot answer. Max 10 questions, each tagged `[blocking]`, `[important]`, or `[optional]`.

### Step 3: Resolve agent config directory

Use the existing agent config directory, or create one:

| Agent | Directory |
|---|---|
| Claude Code | `.claude/` |
| Cursor | `.cursor/` |
| Aider | `.aider/` |
| Codex | `.codex/` |
| Copilot | `.copilot/` |

### Step 4: Create folder structure and files

```bash
mkdir -p design-docs/active design-docs/agents
mkdir -p .{AGENT_NAME}/skills/{DESIGN_DOC_SKILL_NAME}/templates
```

Create these files (never overwrite without timestamped backup):

| File | Purpose |
|---|---|
| `design-docs/README.md` | How design docs are written, reviewed, and used |
| `.{AGENT_NAME}/skills/{DESIGN_DOC_SKILL_NAME}/SKILL.md` | The generated design-doc skill |
| `.{AGENT_NAME}/skills/{DESIGN_DOC_SKILL_NAME}/templates/README.md` | Template index |
| `.{AGENT_NAME}/skills/{DESIGN_DOC_SKILL_NAME}/templates/base.md` | Base template with guardrails |
| `.{AGENT_NAME}/skills/{DESIGN_DOC_SKILL_NAME}/templates/<variant>.md` | Project-specific variants |

Templates are bundled with the skill (not in `design-docs/`) per progressive disclosure.

### Step 5: Show Template Delta Preview

Before writing, show the user which variants, defaults, and guardrails will be applied. Resolve all `[blocking]` items first.

### Step 6: Write files and confirm

Write all files. Confirm the user can see diffs and is satisfied.

## Base Template Structure

The `base.md` template must include these sections:

1. Identity and lifecycle
2. Context
3. Problem
4. Goals / Non-goals
5. Requirements (FRs / NFRs)
6. Constraints and invariants (DB + test integrity)
7. Proposed design (architecture, contracts, schemas, idempotency)
8. Common utilities to use / to create
9. Interface contracts (explicit signatures; Optional/None requires justification)
10. Alternatives considered (>=2 plus "do nothing")
11. Test data acquisition plan (mandatory for external I/O / ETL)
12. Testing and verification strategy (commands + CI gates)
13. Rollout / migration / ops
14. Open questions
15. Subtasks

**Example `base.md` skeleton:**

```markdown
# {DESIGN_DOC_TITLE}

**Status**: Draft | In Review | Approved | Implemented
**Author**: {AUTHOR}
**Date**: {DATE}

## Context
<!-- What exists today and why this doc is needed -->

## Problem
<!-- Specific problem statement -->

## Goals / Non-goals
- **Goal**: ...
- **Non-goal**: ...

## Requirements
### Functional
- FR-1: ...

### Non-functional
- NFR-1: ...

## Proposed Design
<!-- Architecture diagram, contracts, schemas -->

## Interface Contracts
<!-- Explicit signatures. Optional/None requires justification. -->

## Alternatives Considered
| Option | Pros | Cons | Decision |
|--------|------|------|----------|
| Do nothing | ... | ... | ... |
| Option A | ... | ... | ... |

## Test Data Acquisition Plan
<!-- Mandatory for external I/O / ETL work -->

## Testing Strategy
<!-- Commands, CI gates, test integrity rules -->

## Subtasks

### T1: {Task Title}
- **Summary**: One sentence objective
- **Scope**: What's in / out
- **Acceptance**: Binary pass/fail criteria
- **Status**: [ ] Not started
```

## Engineering Guardrails

Include these verbatim in the generated design-doc skill:

- **Reuse-first**: Search existing utilities before creating new ones; record the decision per task.
- **No destructive shortcuts**: Never delete dev/prod data to pass tests; destructive actions require confirmation.
- **Test integrity**: Mock boundaries only; prefer record/replay; never change tests without spec change approval.
- **Signature discipline**: Explicit types/invariants; Optional/None requires justification and handling strategy.
- **Alternatives requirement**: Evaluate >=2 alternatives + "do nothing".
- **Uncertainty protocol**: Ask `[blocking]` questions when unsure; do not proceed.

## Output Format

Design docs are written in **markdown** (human-readable). Agent-executable subtasks use XML in `design-docs/agents/`.

## Completion Checklist

- [ ] `design-docs/` exists with README, `active/`, and `agents/`
- [ ] `{DESIGN_DOC_SKILL_NAME}` name confirmed with user
- [ ] Skill exists at `.{AGENT_NAME}/skills/{DESIGN_DOC_SKILL_NAME}/SKILL.md`
- [ ] `base.md` includes guardrails and subtask format
- [ ] At least one project-specific variant with repo-specific test commands
- [ ] Workflow: subtasks in main doc -> user approval -> XML in `agents/`

## Edge Cases

- **No config directory found**: Create one for the current agent.
- **Scan finds nothing**: Ask user for stack/commands explicitly.
- **Conflicting conventions**: Note in template as "resolve before use".
- **Overwriting existing templates**: Create timestamped backup first.
