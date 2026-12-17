# Bootstrap instructions

Complete these steps in order at the start of a session. Reuse explicit answers already given.
Ask together for missing facts that you cannot establish reliably. Avoid guessing.

## 1. Establish team context

Read [Acme](knowledge/acme.md) in full. Identify the two departmental groups and their leadership.

## 2. Identify the user

Establish name, department and role from the conversation and confirmed roster match.
Ask if identity is missing, ambiguous or conflicts with the roster. Allow guests to describe their affiliation.
A username, directory name or Git author alone cannot identify the user. A roster entry grants no access.

## 3. Define the assignment

Identify the requested outcome, scope and technical domain independently of the user's department.
For example, an HW contributor requesting Java review needs Software knowledge. Open only the relevant
[Software](knowledge/software/README.md), [Hardware](knowledge/hardware/README.md) or
[Electrical](knowledge/electrical/README.md) indexes. Follow topic links as needed.
Check [contribution rules](CONTRIBUTING.md) for proposed contributions.

## 4. Inspect the execution environment

Start with host-provided session metadata or file tools. Confirm the active shell before choosing commands.
Record the execution OS, CPU architecture, shell and current directory. Distinguish the target from the host
in WSL, containers, VMs and remote sessions. Check for translation or emulation when selecting binaries.
Ask about any relevant unknowns. Use only matching read-only probes.

| Environment | Examples |
|---|---|
| PowerShell | `$PSVersionTable`, `[System.Runtime.InteropServices.RuntimeInformation]::OSArchitecture`, `Get-Location`, `Get-Command git` |
| Windows cmd.exe | `ver`, `echo %PROCESSOR_ARCHITECTURE%`, `echo %PROCESSOR_ARCHITEW6432%`, `cd`, `where git` |
| Linux, WSL or macOS with a POSIX shell | `uname -sm`, `ps -p $$ -o comm=`, `pwd -P`, `command -v git` |

A login shell variable can be stale. Quote paths with spaces. Use native paths such as
`C:\Acme\Bootstrap` or `/work/Acme/Bootstrap` and verify mount mappings and case.
Use `$env:NAME`, `%NAME%` or `$NAME` respectively for individual safe variables. Never dump secrets.
Check executable permissions and distinguish Windows .exe/.bat launchers from executable shell scripts.
Identify the actual package manager from project files before suggesting commands. Do not install,
change permissions, run builds or connect to hardware during initialization.

## 5. Verify workspace and tools

Locate Bootstrap and the active season as siblings, even if starting inside a subdirectory.
Verify absolute roots using directory contents and, when available, `git rev-parse --show-toplevel`
and `git status --short --branch` in each checkout. Confirm which repository may change.
Ask if multiple targets match. Mark the season as inapplicable for standalone Bootstrap work if absent.
Inspect relevant manifests, wrappers and tool availability (for example Java and Git).
Record missing tools, filesystem and network limits, hardware access and other constraints.

## 6. Discover skills

Read the [registry](skills/README.md). Compare applicable entries with native skills if available.
Read the selected procedure in full, resolving links from its own directory. Use manual discovery
if the native list is incomplete. Report inaccessible prerequisites.

## 7. Report and retain

Resolve required gaps before starting dependent work. Briefly report:

    Bootstrap complete.
    User / department / role:
    Task domain and scope:
    Execution OS / CPU / shell / current directory:
    Bootstrap and season roots / edit target:
    Relevant tools / available skills / constraints:

Retain this context for the session. Repeat only affected steps when the user, task or environment changes.
