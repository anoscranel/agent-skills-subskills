---
name: process-modelling
domain: software-engineering/process-modelling
trigger: "Describing current and future processes to locate where a change must land."
anti_trigger: "Not for software architecture, and not for task sequencing."
scope: "Describing as-is and to-be processes."
status: seedling
---

# Process Modelling

## Standard

Process modelling makes the work visible. An as-is model records how work actually happens today, including the workarounds people use; a to-be model describes how it should happen after the change. The gap between them shows what the change must alter, and it is the bridge from a business need to specific requirements.

The discipline is fidelity. An as-is model drawn from policy rather than observation misrepresents the real process and misdirects the change. Model at a level of detail that answers the question: a high-level flow for scoping, a detailed BPMN-style model for automation. Name the activities, decision points, actors, and hand-offs, and mark where data or responsibility crosses a boundary. The model is validated with the people who do the work.

Primary sources: <https://en.wikipedia.org/wiki/Business_process_modeling> and <https://en.wikipedia.org/wiki/BPMN>.

## Decision rules

- Model the as-is process from observation, not only from policy.
- Capture workarounds, since they reveal real constraints.
- Keep detail proportionate to the question.
- Name activities, decisions, actors, and hand-offs explicitly.
- Validate the model with the people who perform the work.

## Procedure

1. Set the scope and level of detail for the model.
2. Observe and interview the people doing the work.
3. Draw the as-is flow with actors and hand-offs.
4. Draft the to-be flow and mark the points that change.
5. Validate both models with the practitioners.

## Anti-patterns

- Drawing the as-is process from the handbook alone.
- Ignoring workarounds that people rely on.
- Modelling at a detail the question does not need.
- Anonymous boxes with no named actor or hand-off.
- A model no practitioner has validated.

## Done checklist

- [ ] As-is model based on observed work.
- [ ] Workarounds captured.
- [ ] Actors and hand-offs named.
- [ ] To-be model marks the changes.
- [ ] Both models validated with practitioners.

Models are approximations, and a useful model states what it leaves out. Mark the boundaries of the process, the points where it hands off to another process, and the exceptions that were deliberately not modelled. A model that pretends to be complete invites false confidence in the gap derived from it.

The to-be model is a proposal, not a fact. It should be tested against the same constraints that shaped the as-is process: the approvals that cannot be skipped, the systems that must be kept, and the hand-offs where information is lost. A future process that ignores these constraints looks elegant on paper and fails in practice. Where a change removes a step, the analyst asks what that step was actually doing, since even a workaround often carries a real control the new process must preserve.

## Sources

- Business process modelling: <https://en.wikipedia.org/wiki/Business_process_modeling>
- BPMN: <https://en.wikipedia.org/wiki/BPMN>
- Gap analysis: <https://en.wikipedia.org/wiki/Gap_analysis>
