---
name: architecture
description: Design or evaluate robot software boundaries, interfaces and integration plans before significant changes.
---

# Software architecture

Use for a design request, a subsystem integration or a proposed structural change.
Start with the [Software index](../../../knowledge/software/README.md), the target checkout,
the requested behavior and known constraints. If source is unavailable, label the design provisional.

## Procedure

1. Gather requirements, success criteria, lifecycle constraints, failure cases and expected growth.
   Separate verified constraints from assumptions. Ask about unknowns that change the decision.
2. Trace one representative operation through existing entry points, subsystem responsibilities,
   dependencies, hardware access and outputs. Map state ownership, update order and shutdown.
3. Compare keeping the current structure with the smallest viable change. Describe interface inputs,
   outputs, units, error contracts, data flow, dependency direction and ownership of mutable state.
   Identify where hardware can be substituted for testing and who controls actuator writes.
4. Evaluate timing, blocking, allocation, stale inputs, partial initialization, recovery and safe stop.
   Weigh extensibility against complexity, student maintainability and integration costs.
5. Recommend a design and present an ordered plan **before substantial edits**. Include affected
   callers, migration steps, tests, integration checkpoints and rollback. Implement only within
   an authorized change request. Preserve working conventions unless evidence justifies a departure.

## Validation and output

Walk through normal operation, failure and interruption against each acceptance criterion.
Identify unowned state, dependency cycles, competing writes and untested assumptions.
Return the current flow, options and tradeoffs, recommendation, implementation plan and open questions.
Separate proposed tests from results and identify what needs hardware. Do not impose a framework.
