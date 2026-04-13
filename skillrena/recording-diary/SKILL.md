---
name: recording-diary
description: "Records session learnings, key decisions, open questions, and action items before context compaction. Captures gotchas, workarounds, and dead ends so future sessions start informed. Use when the user says 'save progress', 'remember this', 'wrap up', 'session summary', 'before context window fills up', or before ending a long session."
---

<quick_start>
- Before compaction or session end, write a diary entry to `./.{AGENT_NAME}/skills/memories/` via the `$writing-memories` skill (the shared memory-writing skill that handles file creation in the memories directory).
</quick_start>

<workflow>
1. **Check directory**: Run `ls ./.{AGENT_NAME}/skills/memories/` to verify the memories directory exists. If missing, run `mkdir -p ./.{AGENT_NAME}/skills/memories/`.
2. **Write diary**: Create `diary_{YYYY-MM-DD_HH-MM}.md` (e.g. `diary_2025-06-14_09-32.md`) in the memories directory using the diary template below. Populate only sections where you learned something — leave empty sections out.
3. **Check count**: Run `ls ./.{AGENT_NAME}/skills/memories/diary_*.md | wc -l` to count existing diary entries.
4. **Consolidate if needed**: If count exceeds 5, follow the consolidation procedure below.
</workflow>

<templates>
<diary>
Gotchas:
-
Workarounds:
-
Useful commands:
-
Dead ends:
-
Project quirks:
-
Open questions:
-
Action items:
-
Key decisions:
-
</diary>
</templates>

<consolidation>
When more than 5 diary entries exist:
1. Read all `diary_*.md` files in the memories directory.
2. Merge high-signal items into `diary-consolidated.md`, grouping by template section.
3. **Validate before deleting**: Confirm every item from the individual entries is either present in `diary-consolidated.md` or intentionally dropped (low-signal/duplicate). List any dropped items and the reason.
4. Only after validation passes, delete the individual `diary_*.md` files (keep `diary-consolidated.md`).
</consolidation>

<decision_points>
- Nothing new learned -> skip the diary.
- Many related notes -> consolidate immediately.
</decision_points>

<failure_modes>
- Time format unclear: use `date +%Y-%m-%d_%H-%M` for consistent timestamps.
- Memory dir missing: create it with `mkdir -p` before writing.
</failure_modes>
