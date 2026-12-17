# Skills

Skills are reusable procedures that allow agents to perform
specialized tasks consistently across Acme Robotics.

Each skill contains instructions for completing a specific task
and may include additional resources, executable tools, and
reference materials.

## Directory Structure

    skills/
    ├── README.md
    ├── software/
    │   ├── review/
    │   ├── formatting/
    │   └── architecture/
    ├── hardware/
    └── electrical/

## Available Skills

### Software

| Skill | Description |
|-------|-------------|
| [Review](software/review/SKILL.md) | Review source code for defects, performance issues, and compliance with team standards. |
| [Formatting](software/formatting/SKILL.md) | Apply and verify team formatting conventions. |
| [Architecture](software/architecture/SKILL.md) | Design and evaluate software architecture, interfaces, and dependencies. |

### Hardware

No skills currently available.

### Electrical

No skills currently available.

## Skill Discovery

Before beginning a task:

1. Identify the technical domain and requested operation.
2. Check this document for applicable skills.
3. Read the corresponding `SKILL.md` in its entirety.
4. Load additional resources as required by the skill.

Multiple skills may be applicable to a single task.

Avoid loading unrelated skills or supporting resources.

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
