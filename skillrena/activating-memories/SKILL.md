---
name: activating-memories
description: "Reads .memory SKILL.md files from .{AGENT_NAME}/skills/memories/ at session start and applies project context (conventions, commands, structure). Triggers onboarding via references/onboarding-guide.md for new projects. Use when starting a new coding session, initializing a project, setting up a session, or when the user says 'activate', 'project memory', 'remember project', or 'start working on [project]'."
---

<quick_start>
1) Check `./.{AGENT_NAME}/skills/memories/` for memory skill folders.
   - Each memory is a skill file at `./.{AGENT_NAME}/skills/memories/<name>/SKILL.md`.
   - Example baseline set:
     - `project-overview/SKILL.md`
     - `suggested-commands/SKILL.md`
     - `style-and-conventions/SKILL.md`
     - `task-completion-checklist/SKILL.md`
2) If empty or missing, read `references/onboarding-guide.md` and execute onboarding.
3) Otherwise, read each memory file and apply its context to the current session.
4) If you learn new info, update the relevant `<name>/SKILL.md` using the `$writing-memories` skill (invoked as `$writing-memories` to persist new facts to the correct memory file).
</quick_start>

<example>
Reading and applying a memory:
```
# 1. Read the style memory
cat .claude/skills/memories/style-and-conventions/SKILL.md
# Contents: "Use 2-space indent. Prefer const over let. Run `npm run lint` before committing."

# 2. Apply: enforce 2-space indent, use const, run lint before commits for this session.
```
</example>

<decision_points>
- Memories missing/empty -> read `references/onboarding-guide.md` and run onboarding.
- Memories present -> read all memory SKILL.md files, apply context, proceed with user task.
</decision_points>

<onboarding_validation>
After onboarding completes, verify:
- At least 2-3 memory files exist under `./.{AGENT_NAME}/skills/memories/` (e.g. `project-overview/SKILL.md`, `style-and-conventions/SKILL.md`).
- Each created memory contains concrete, repo-specific facts (not placeholder text).
- If validation fails, re-run the relevant onboarding step or prompt the user for missing context.
</onboarding_validation>

<quality_checklist>
- Each memory should be dense with high-signal, repo-specific facts.
- Prefer concrete evidence (paths, filenames, commands) over vague summaries.
- If a memory is sparse, expand it by scanning the repo and updating it.
</quality_checklist>

<failure_modes>
- `AGENT_NAME` unclear: list directories under `.` and choose the active one (e.g. `.codex/` or `.claude/`).
</failure_modes>
