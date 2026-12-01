---
name: business-analysis-framing
domain: software-engineering/business-analysis-framing
trigger: "Framing a change and defining the business need before analysis begins."
anti_trigger: "Not for elicitation, and not for product discovery."
scope: "Defining the change, its scope, and the business need."
status: seedling
---

# Business Analysis Framing

## Standard

Business analysis starts with the problem the business wants solved, not the solution someone proposed. A change is framed as a business need: the gap between the current situation and a desired one, together with the reason the gap matters. The stated solution is treated as one stakeholder’s hypothesis, not the requirement.

Framing sets boundaries. It names the business objectives the change must serve, the scope in and out, the constraints that cannot move, and the measures that would show success. It also names who decided the change is worth analysing and what decision this analysis will inform. A framed change is one that an analyst can investigate without constantly returning to ask what the question is.

Primary sources: <https://en.wikipedia.org/wiki/Business_analysis> and <https://en.wikipedia.org/wiki/Requirements_analysis>.

## Decision rules

- Start from the business need, treating a proposed solution as a hypothesis to test.
- State the objectives and the measures that would show the need is met.
- Set the scope in and out, and name the fixed constraints.
- Name the decision this analysis informs and who owns it.
- Reject a framing that is only a feature list with no business reason.

## Procedure

1. Ask why the change is wanted and what problem it solves.
2. State the business need in one sentence with its success measure.
3. List the objectives, scope boundaries, and constraints.
4. Identify the sponsor and the decision the work will inform.
5. Check the framing with the sponsor before detailed analysis.

## Anti-patterns

- Accepting the proposed solution as the requirement.
- A change with no measurable success criterion.
- No scope boundary, so analysis sprawls.
- Skipping the question of who owns the decision.
- Framing stated preferences as a business need.

## Done checklist

- [ ] Business need stated with success measure.
- [ ] Objectives and scope boundaries recorded.
- [ ] Constraints named.
- [ ] Sponsor and decision identified.
- [ ] Framing confirmed before elicitation.

The framing is also the reference point for later scope decisions. When a stakeholder proposes work that lies outside the analysed need, the question is answered against the framing rather than reopened by whoever argues hardest. A short, agreed frame prevents a long argument about what the change was meant to be.

The business need is not the same as a request for a system. A sponsor may ask for a new tool when the actual need is a shorter approval cycle, and building the tool without testing that assumption commits resources to a hypothesis. The analyst tests the need by asking what would happen if nothing changed, what the cost of the current situation is, and what evidence would show the situation had improved. Where the need cannot be stated in these terms, the analysis is premature and the sponsor needs to do more work before committing.

## Sources

- Business analysis: <https://en.wikipedia.org/wiki/Business_analysis>
- Requirements analysis: <https://en.wikipedia.org/wiki/Requirements_analysis>
- Gap analysis: <https://en.wikipedia.org/wiki/Gap_analysis>
