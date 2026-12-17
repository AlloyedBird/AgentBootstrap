---
name: skill-creator
description: Create or extend a reusable Bootstrap skill from a natural-language request in any department.
---

# Skill creator

Use when asked to teach agents a repeatable operation. For a one-time task, use the existing
[registry](../README.md) instead. Start with the request, intended users, example input,
expected result, permitted effects and access to the target Bootstrap checkout.

## Procedure

1. Extract the trigger, exclusions, prerequisites, inputs, output and a checkable success condition.
   Ask only about gaps that affect scope or safety. Separate the requester's department from the domain.
2. Compare the registry and actual SKILL.md files for equivalent triggers, outputs and IDs.
   Reuse an equivalent skill. Extend a close match when appropriate. For distinct operations,
   explain the boundary. Never overwrite an unrelated skill.
3. Choose a domain directory for specialist work or the skills root for shared work.
   Use a unique lowercase hyphenated ID matching `^[a-z0-9]+(-[a-z0-9]+)*$` (1–64 characters).
   Place SKILL.md directly in its own named directory, outside any other skill.
4. Fill the [skill template](templates/skill.md) in the destination. Replace every marker.
   Link relevant knowledge relative to the new file. Document one realistic trigger and the expected
   deliverable. Add scripts, references or templates only for demonstrated needs. Link and test each.
5. Add a relative link and distinct trigger to the registry in the same change.
   Update affected navigation. Keep examples free of secrets and personal configuration.

## Validation and output

Parse the YAML header with an available parser, check name, description, uniqueness, links and
filename case. If a parser is unavailable, report manual inspection separately. Follow the
[test template](templates/test.md) in a scratch copy. Correct failures and rerun. Remove only
your temporary fixtures. Do not add runtime dependencies just for validation.

Report paths, classification, overlap decision, example invocation, checks, limitations and remaining
human decisions. Follow [contribution rules](../../CONTRIBUTING.md) including human review.
Creation does not authorize deployment, publication or changes to access controls.
