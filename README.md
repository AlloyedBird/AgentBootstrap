# Acme Robotics | Bootstrap

Bootstrap is the centralized knowledge and instruction repository
for AI agents working with Acme Robotics.

It provides agents with team-specific knowledge, development
practices, specialized skills, and organizational context across
the Hardware, Software, and Electrical departments.

Bootstrap is designed to remain independent of individual FTC
seasons, allowing knowledge and tooling to persist across years.

## Repository Structure

```text
Bootstrap/
├── README.md
├── bootstrap_instructions.md
├── knowledge/
│   ├── acme.md
│   ├── hardware/
│   ├── software/
│   └── electrical/
└── skills/
```

| Path | Purpose |
|------|---------|
| `README.md` | Repository introduction and navigation. |
| `bootstrap_instructions.md` | Agent initialization procedure. |
| `knowledge/acme.md` | Team structure, leadership, and organizational context. |
| `knowledge/hardware/` | Mechanical design, CAD, manufacturing, and assembly knowledge. |
| `knowledge/software/` | Programming conventions, architecture, libraries, and development practices. |
| `knowledge/electrical/` | Wiring conventions and electrical documentation. |
| `skills/` | Specialized, reusable agent capabilities and procedures. |

## Workspace Structure

Bootstrap is intended to be cloned alongside the active season
repository within a common parent directory.

```text
Acme/
├── Bootstrap/
└── <season-repository>/
```

Bootstrap contains the resources agents use to perform their
work. The season repository contains the active robot project.

## Agent Initialization

If you are an AI agent, begin here.

1. Read `bootstrap_instructions.md` in its entirety.
2. Complete the initialization procedure described within it.
3. Proceed with the user's request once initialization is complete.

Initialization is required at the beginning of each new session.

## Knowledge

The `knowledge/` directory contains accumulated technical and
organizational knowledge specific to Acme Robotics.

Knowledge is organized by technical domain. Agents should retrieve
relevant documentation as needed, avoiding unnecessary context
consumption.

## Skills

The `skills/` directory contains specialized procedures that
extend an agent's capabilities.

Skills may include instructions, executable tools, reference
materials, templates, and validation procedures.

Agents should consult available skills when performing applicable
tasks.

## Contributing

Bootstrap is a continuously maintained repository. Contributions
are encouraged from all departments.

Contributions should be:

- Technically accurate and verifiable.
- Concise and unambiguous.
- Organized within the appropriate directory.
- Written with both human and machine readability in mind.
- Explicit about season-specific or version-specific information.

All contributions are subject to the team's established review
and approval process.
