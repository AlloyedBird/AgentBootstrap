---
name: formatting
description: Apply Acme Java formatting and documentation standards to a requested selection, diff or file set.
---

# Software formatting

Use for style or documentation cleanup. For a read-only assessment, use [review](../review/SKILL.md).

## Inputs and prerequisites

Confirm the target checkout, editable range and requested output. Read the
[Java standard](../../../knowledge/software/formatting.md). Inspect the initial diff, applicable
EditorConfig files, IDE profiles, build tasks and formatter versions. Identify generated code and user edits.

## Procedure

1. Limit edits to the requested scope. Flag conflicts with enforced configuration before applying
   incompatible changes. Prefer existing scoped tools or manual edits. Avoid new dependencies.
2. Apply the standard. Resolve imports against actual usage, including static members and Javadoc.
   Check control flow when adding braces, especially nested conditionals with an else branch.
3. Preserve behavior, meaningful comments, literal contents and external bindings. Correct stale
   documentation only when supported by code. Leave renames outside scope, especially names used
   by configuration, reflection or callers, unless authorized and verified. Avoid unrelated refactoring.

## Validation and output

Inspect the diff against the starting state for changed expressions, bindings, strings, comment loss
and out-of-scope churn. Check whitespace and the final newline. Run relevant existing style checks,
compilation or tests when available and permitted. Report modified paths, checks and outcomes,
skipped validation, unresolved conflicts and any naming issues left for separate work.
