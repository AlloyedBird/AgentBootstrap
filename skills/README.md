# Skills

Skills are reusable procedures that allow agents to perform
specialized tasks consistently across Acme Robotics.

Each skill contains instructions for completing a specific task
and may include additional resources, executable tools, and
reference materials.

## Directory Structure

    skills/
    ├── README.md
    ├── skill-creator/
    ├── software/
    │   ├── review/
    │   ├── formatting/
    │   └── architecture/
    ├── hardware/
    └── electrical/

## Available Skills

### Shared

[Skill Creator](skill-creator/SKILL.md) turns a natural-language request into a tested, registered skill.

### Software

| Skill | Description |
|-------|-------------|
| [Review](software/review/SKILL.md) | Review source code for defects, performance issues, and compliance with team standards. |
| [Formatting](software/formatting/SKILL.md) | Apply and verify team formatting conventions. |
| [Architecture](software/architecture/SKILL.md) | Design and evaluate software architecture, interfaces, and dependencies. |

### Hardware

[Hardware procedures](hardware/README.md) are pending.

### Electrical

[Electrical procedures](electrical/README.md) are pending.

## Skill Discovery

Before beginning a task:

1. Identify the technical domain and requested operation.
2. Check this document for applicable skills.
3. Read the corresponding `SKILL.md` in its entirety.
4. Load additional resources as required by the skill.

Multiple skills may be applicable to a single task.

Avoid loading unrelated skills or supporting resources.

### OpenCode V2 from a season checkout

A sibling is outside automatic ancestor discovery. From the season root, merge this example
into a local `opencode.json` or `opencode.jsonc` if desired. Preserve other settings and skill sources.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["../Bootstrap/skills"]
}
```

The path resolves from the active working directory. For launches elsewhere, use the absolute
skills directory visible to the process (for example `C:/Acme/Bootstrap/skills` on Windows).
Keep personal paths and OpenRouter credentials out of Git. Provider selection is separate.

Start a new session, initialize via the [instructions](../bootstrap_instructions.md), and ask
the agent to load `review` with the skill tool and identify its source and read-only rule.
Check that the path is Bootstrap's. Nested folders use the leaf ID, so a different source can
shadow a skill. A source-root Markdown file may also be scanned. Treat this index as navigation.
If the version, permissions or IDs differ, use the manual steps above with the exact file path.
If sibling reads are blocked, request access or the relevant files.

See [OpenCode skill discovery and IDs](https://opencode.ai/docs/skills/) and
[configuration](https://opencode.ai/docs/config/). Older clients may use a different schema.

## Skill Execution

When executing a skill:

- Follow the procedure defined in its `SKILL.md`.
- Consult relevant departmental knowledge and standards.
- Respect the current operating environment and permissions.
- Verify results using the methods defined by the skill.
- Report any failures, limitations, or unresolved issues.

If no applicable skill exists, proceed using available knowledge
and general engineering practices.

## Skill Structure

Each skill must reside within its own directory.

    skill-name/
    ├── SKILL.md
    ├── scripts/
    ├── references/
    └── templates/

| Resource | Required | Purpose |
|----------|----------|---------|
| `SKILL.md` | Yes | Skill instructions and execution procedure. |
| `scripts/` | No | Executable tools and automation. |
| `references/` | No | Supporting technical documentation. |
| `templates/` | No | Reusable files and output formats. |

## Creating Skills

All skills should:

- Perform a clearly defined task.
- Use lowercase, hyphen-separated directory names.
- Define when the skill should be used.
- Specify required inputs and prerequisites.
- Provide an explicit execution procedure.
- Define expected outputs and validation criteria.
- Account for platform-specific differences where applicable.
- Reference existing knowledge rather than duplicate it.

Register new skills in this document upon creation.
