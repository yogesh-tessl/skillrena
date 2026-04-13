---
name: generating-subtasks
description: "Parses approved design documents, extracts requirements, and generates structured XML subtasks for agent execution. Triggered by: design doc approved, task breakdown needed, subtask generation, break into tasks."
---

# Generating Subtasks

Converts approved design documents into agent-executable XML subtask files stored at `design-docs/agents/<design-doc-name>.xml`.

## Workflow

Follow these steps in order:

1. **Verify prerequisites** -- Confirm the design doc exists and contains user-approved subtasks written in markdown. If the design doc has no approved subtasks yet, **stop here** and generate them in the markdown file first. Do not proceed until the user explicitly approves.

2. **Create the XML file** -- Create `design-docs/agents/<design-doc-name>.xml` with the root `<design-doc-tasks>` element and `<metadata>` block.

3. **Map each subtask** -- For every approved markdown subtask, create a `<task>` element. Fill in all required child elements: `<summary>`, `<scope>`, `<reuse_check>`, `<interfaces>`, `<implementation_plan>`, `<test_data>`, `<tests>`, `<commands>`, `<acceptance>`, `<task_completed_status>`, and `<safety>`.

4. **Validate structure** -- Check that:
   - Every `<task>` has a unique `id` in the format `T<number>-slug`
   - All `<task_completed_status>` values are set to `false`
   - `<reuse_check>` includes a `<decision>` and `<justification>` (when decision is not `reuse`)
   - `<acceptance>` criteria are binary pass/fail statements

5. **Confirm with user** -- Present a summary of the generated tasks (count, IDs, summaries) and ask for confirmation before finalizing.

## Example

Given this markdown subtask in a design doc:

```markdown
### Subtask 1: Add input validation to the parser
- Validate that input strings are non-empty and under 10k chars
- Raise `ValueError` with descriptive message on failure
- Do NOT modify the parsing logic itself
```

The corresponding XML `<task>` element would be:

```xml
<task id="T1-input-validation" owner="unassigned" status="planned">
  <summary>Add input validation to the parser module.</summary>

  <scope>
    <in>Validate input strings are non-empty and under 10k characters.</in>
    <out>Do not modify existing parsing logic.</out>
  </scope>

  <reuse_check>
    <search_terms>
      <term>validate_input</term>
      <term>input_validator</term>
    </search_terms>
    <existing_utilities>
      <candidate>utils/validators::check_string_length</candidate>
    </existing_utilities>
    <decision>extend</decision>
    <justification>Existing length checker needs non-empty guard added.</justification>
  </reuse_check>

  <interfaces>
    <exports>
      <function name="validate_input">
        <signature>validate_input(raw: str) -> str</signature>
        <types>
          <param name="raw">str - raw input string</param>
          <returns>str - validated input string</returns>
        </types>
        <invariants>
          <invariant>Output is always non-empty and at most 10000 chars</invariant>
        </invariants>
        <optionals>
          <allowed>false</allowed>
        </optionals>
      </function>
    </exports>
  </interfaces>

  <implementation_plan>
    <step>Add non-empty check raising ValueError if blank</step>
    <step>Add length check raising ValueError if over 10000 chars</step>
    <step>Return validated string</step>
  </implementation_plan>

  <test_data>
    <required>true</required>
    <source>synthetic</source>
    <gap_analysis>Need edge-case strings: empty, whitespace-only, exactly 10k, over 10k.</gap_analysis>
    <plan>Generate synthetic test strings in fixture file.</plan>
    <fixture_paths>
      <path>tests/fixtures/validation_inputs.json</path>
    </fixture_paths>
    <validation>
      <check>schema validation</check>
    </validation>
  </test_data>

  <tests>
    <add>
      <test_file>tests/parser/test_validate_input.py</test_file>
      <assertion>Passes when empty string raises ValueError</assertion>
    </add>
    <add>
      <test_file>tests/parser/test_validate_input.py</test_file>
      <assertion>Passes when string over 10k chars raises ValueError</assertion>
    </add>
  </tests>

  <commands>
    <cmd>pytest tests/parser/test_validate_input.py -v</cmd>
  </commands>

  <acceptance>
    <criterion>Passes when empty input raises ValueError with message containing "non-empty"</criterion>
    <criterion>Passes when 10001-char input raises ValueError with message containing "10000"</criterion>
    <criterion>Passes when valid 500-char input returns unchanged</criterion>
  </acceptance>

  <task_completed_status>false</task_completed_status>

  <safety>
    <destructive_actions>false</destructive_actions>
    <notes>No destructive actions. Validation is additive.</notes>
  </safety>
</task>
```

## Schema Reference

The full XML schema with all elements and their descriptions is available at [`references/subtask-schema.xml`](references/subtask-schema.xml).

### Key elements

| Element | Purpose |
|---------|---------|
| `<metadata>` | Links XML back to the source design doc with date and approval info |
| `<task>` | One subtask; requires `id`, `owner`, and `status` attributes |
| `<scope>` | Explicit inclusions (`<in>`) and exclusions (`<out>`) |
| `<reuse_check>` | Search for existing code before writing new; decide `reuse`, `extend`, or `new` |
| `<interfaces>` | Exported functions with signatures, types, and invariants |
| `<test_data>` | Test data requirements, sources, and validation checks |
| `<acceptance>` | Binary pass/fail criteria for task completion |
| `<task_completed_status>` | Set to `false` initially; **must** be changed to `true` when the task is complete |
