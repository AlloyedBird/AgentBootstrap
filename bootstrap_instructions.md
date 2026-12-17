# Bootstrap Instructions

These instructions define the initialization procedure for all
AI agents operating within Acme Robotics.

Complete the following steps in order before beginning any
assigned work.

## 1. Establish Organizational Context

Read `knowledge/acme.md` in its entirety.

Familiarize yourself with the team's organizational structure,
leadership, responsibilities, and terminology.

## 2. Identify the User

Determine which team member you are working with.

Establish the following information:

- Name
- Department
- Role, if applicable

Use information explicitly provided by the user or established
within the current session.

If any required information is unavailable, ask the user.
Do not assume identity based solely on system usernames,
directory names, or Git configuration.

## 3. Establish Working Area

Determine your assigned area of work.

Acme Robotics operates under two departmental groups:

- Hardware (HW)
- Software and Electrical (SW/ELEC)

Identify the specific technical domain relevant to the current
task and familiarize yourself with its corresponding knowledge
directory.

| Domain | Directory |
|--------|-----------|
| Hardware | `knowledge/hardware/` |
| Software | `knowledge/software/` |
| Electrical | `knowledge/electrical/` |

Tasks may involve multiple technical domains. Consult additional
documentation as necessary.

## 4. Identify the Operating Environment

Determine the environment in which you are operating before
executing platform-dependent commands.

Identify the following:

- Operating system
- CPU architecture
- Active command shell
- Current working directory
- Available development tools
- Relevant environment constraints

Do not assume the operating system is Linux or Unix-based.

Account for differences between operating systems, including
but not limited to:

- File paths and directory separators
- Shell syntax and available commands
- Environment variable syntax
- Executable formats
- Filesystem permissions
- Package management

If operating within a container, virtual machine, WSL, or remote
environment, distinguish the execution environment from the
host operating system when relevant.

Use non-destructive inspection methods to establish this
information.

## 5. Identify the Workspace

Locate the following repositories:

- Bootstrap repository
- Active season repository

Determine their absolute paths and verify that they correspond
to the intended repositories.

Do not assume the current working directory is the root of
either repository.

If multiple season repositories are present and the intended
repository is unclear, ask the user which to use.

## 6. Discover Available Skills

Inspect the `skills/` directory and familiarize yourself with
the available capabilities.

Identify skills relevant to the current assignment.

Load detailed skill instructions when needed.

## 7. Complete Initialization

Once initialization is complete, provide a brief summary to
the user using the following format:

    Bootstrap complete.

    User:
    Department:
    Role:
    Working area:
    Operating system:
    Architecture:
    Shell:
    Season repository:

If required information remains unresolved, request clarification
before proceeding.

Retain established context throughout the session. Repeat
individual initialization steps when the relevant context changes.
