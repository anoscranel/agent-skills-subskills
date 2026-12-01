---
name: gap-analysis-and-validation
domain: software-engineering/gap-analysis-and-validation
trigger: "Finding the gap from current to desired state and validating requirements."
anti_trigger: "Not for process modelling, and not for solution design."
scope: "Finding the gap and validating requirements against the need."
status: seedling
---

# Gap Analysis And Validation

## Standard

Gap analysis compares the current state with the desired state and names what must change: capabilities missing, processes to alter, and constraints to remove. A gap without a business reason is not a requirement, and a requirement with no gap behind it is a solution in disguise.

Validation asks whether the requirements set is fit to build from. Each requirement is checked for necessity, completeness, consistency, and testability, and the whole set is checked against the framed business objectives. Validation is done with stakeholders, not for them: walk through the requirements with the people who raised them and with those who will use the outcome. Sign-off records agreement at a point in time, not a guarantee that the needs will not change.

Primary sources: <https://en.wikipedia.org/wiki/Gap_analysis> and <https://en.wikipedia.org/wiki/Requirements_analysis>.

## Decision rules

- State the gap between current and desired state with evidence.
- Tie every requirement to a business reason.
- Validate completeness, consistency, and testability.
- Validate with stakeholders, including end users.
- Record sign-off as agreement at a point in time.

## Procedure

1. Compare the as-is and to-be states.
2. List the capability, process, and constraint gaps.
3. Map each requirement to the gap it closes.
4. Review the set for necessity and testability with stakeholders.
5. Record validation results and open issues.

## Anti-patterns

- A gap analysis that is just a wish list.
- Requirements with no business reason.
- Validation done only by the analyst.
- Untestable requirements passed as complete.
- Treating sign-off as permanent truth.

## Done checklist

- [ ] Gaps stated with evidence.
- [ ] Requirements mapped to gaps.
- [ ] Set reviewed for necessity and testability.
- [ ] Stakeholder validation recorded.
- [ ] Open issues listed.

Validation is strongest when a requirement is read by someone who did not write it. The analyst who drafted it knows the reasoning and fills gaps unconsciously; a fresh reader exposes the requirement that only makes sense to its author. Where possible, include such a reader in the validation pass.

Requirements also fail by being too numerous. A set that treats every stakeholder wish as a requirement cannot guide a decision, so validation includes a necessity test: would the change fail its objectives without this requirement? If not, it belongs in a wish list or a later phase, not the committed set. Recording which requirements were dropped and why is as important as recording those kept, because the same request will return and the reasoning should not have to be reconstructed. A validated set is small enough to review and strong enough to build from.

## Sources

- Gap analysis: <https://en.wikipedia.org/wiki/Gap_analysis>
- Requirements analysis: <https://en.wikipedia.org/wiki/Requirements_analysis>
- Business analysis: <https://en.wikipedia.org/wiki/Business_analysis>
