---
name: requirements-analysis
domain: software-engineering/requirements-analysis
trigger: "Structuring, classifying, and resolving the requirements gathered."
anti_trigger: "Not for eliciting requirements, and not for writing the spec."
scope: "Structuring, classifying, and resolving requirements."
status: seedling
---

# Requirements Analysis

## Standard

Elicitation produces a pile of raw statements; analysis turns it into a structured, usable set. The analyst classifies each requirement as functional, quality, or constraint, and separates business, stakeholder, and solution requirements. Conflicts between stakeholders are surfaced rather than averaged away, and vague statements are refined until they are testable.

Prioritisation follows the business objectives from framing, not the loudest voice. Each requirement is checked for completeness, consistency, and feasibility, and the assumptions behind it are written down. The output is a coherent requirements set that a spec-writer can turn into a document, with the reasoning preserved so a later change can be traced back to why a requirement existed.

Primary sources: <https://en.wikipedia.org/wiki/Requirements_analysis> and <https://en.wikipedia.org/wiki/Requirements_traceability>.

## Decision rules

- Classify each requirement by type and level.
- Refine vague statements until they are testable.
- Surface and resolve conflicts using the business objectives.
- Prioritise against the objectives, not stakeholder volume.
- Record assumptions and the reasoning behind each requirement.

## Procedure

1. Group raw statements by type and subject area.
2. Rewrite each so it is clear, complete, and verifiable.
3. Find conflicts and gaps; return to stakeholders to resolve them.
4. Prioritise against the stated business objectives.
5. Record assumptions and decisions with the requirements set.

## Anti-patterns

- Averaging conflicting requirements into a vague compromise.
- Prioritising by who asked loudest.
- Requirements that cannot be tested.
- Solutions chosen during analysis without justification.
- Assumptions left unstated.

## Done checklist

- [ ] Requirements classified by type and level.
- [ ] Each requirement testable.
- [ ] Conflicts resolved with recorded rationale.
- [ ] Priorities tied to objectives.
- [ ] Assumptions documented.

Priorities are rarely stable. A requirement ranked low at framing can become critical when a constraint changes, so the priority and its reason are recorded together. Reviewing the reasoning, not just the rank, lets the analyst adjust when the business changes instead of defending a stale ordering.

Quality requirements deserve the same treatment as functional ones. Performance, security, accessibility, and reliability are requirements, not afterthoughts, and they are often where a stakeholder's real concern hides. Each is stated as a measurable constraint with a threshold, so it can be verified. A system that works correctly but is unusable under load has missed a requirement just as surely as one that computes the wrong result, and the analysis that omitted the constraint has left the spec-writer nothing to specify.

## Sources

- Requirements analysis: <https://en.wikipedia.org/wiki/Requirements_analysis>
- Requirements traceability: <https://en.wikipedia.org/wiki/Requirements_traceability>
- Requirements elicitation: <https://en.wikipedia.org/wiki/Requirements_elicitation>
