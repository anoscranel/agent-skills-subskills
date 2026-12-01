---
name: traceability-and-solution-evaluation
domain: software-engineering/traceability-and-solution-evaluation
trigger: "Tracing requirements to their source and evaluating the delivered solution."
anti_trigger: "Not for testing the software, and not for writing the spec."
scope: "Tracing requirements and checking the delivered solution."
status: seedling
---

# Traceability And Solution Evaluation

## Standard

Traceability links each requirement back to the stakeholder need it came from and forward to the design, build, and test artefacts that satisfy it. The links let an analyst answer the questions that arrive later: why does this requirement exist, what breaks if it changes, and does the delivered solution cover what was asked? A requirement with no source is an orphan; a requirement with no implementation is a gap.

Solution evaluation checks whether the change delivered the business outcome, not only whether it was built to specification. It compares the success measures from framing against observed results and records where the solution fell short and why. Evaluation closes the loop: a shortfall may reveal a missed requirement, a changed business need, or a solution that was correct but no longer sufficient.

Primary sources: <https://en.wikipedia.org/wiki/Requirements_traceability> and <https://en.wikipedia.org/wiki/Business_analysis>.

## Decision rules

- Link each requirement to its source need and forward to implementation.
- Check for orphan requirements and unimplemented needs.
- Assess the delivered solution against the framed success measures.
- Distinguish a missed requirement from a changed need.
- Record shortfalls with their causes.

## Procedure

1. Build a traceability matrix from need to requirement to artefact.
2. Review links for orphans and gaps after each change.
3. Measure the delivered outcome against the success criteria.
4. Investigate shortfalls with stakeholders.
5. Feed findings into the next analysis cycle.

## Anti-patterns

- A traceability matrix that is filled in once and forgotten.
- Requirements with no source or no implementation.
- Declaring success because the build matched the spec.
- Blaming stakeholders for a need that changed.
- No evaluation after delivery.

## Done checklist

- [ ] Trace links from need to artefact recorded.
- [ ] Orphans and gaps checked after changes.
- [ ] Outcome measured against success criteria.
- [ ] Shortfalls investigated with causes.
- [ ] Findings fed back.

Traceability has a cost, and it should be proportionate. A small change with a handful of requirements needs a light link; a regulated change with hundreds needs a disciplined matrix. Deciding the level up front avoids both a pointless bureaucracy and a gap that can no longer be audited.

Evaluation must include the people whose needs framing described. A solution can meet every written requirement and still fail the business because the requirements captured the wrong need, and only the stakeholders can say which happened. The analyst compares the measured outcome to the framed success criteria, asks each group whether the original problem is gone, and records the difference. Where the need has genuinely changed, that is a finding about the business, not a defect in the original analysis, and it belongs in the record.

## Sources

- Requirements traceability: <https://en.wikipedia.org/wiki/Requirements_traceability>
- Business analysis: <https://en.wikipedia.org/wiki/Business_analysis>
- Gap analysis: <https://en.wikipedia.org/wiki/Gap_analysis>
