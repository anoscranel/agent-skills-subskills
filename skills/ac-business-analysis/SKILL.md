---
name: ac-business-analysis
description: 'Analysing a business to define what a change must deliver before anyone designs or builds it: stakeholder analysis, elicitation, requirements analysis and specification, process modelling, gap analysis, requirements validation and traceability, and solution evaluation. It owns discovering and structuring what the business needs; it never designs the solution and never substitutes a feature list for an analysed need. Use when asking "business analysis", "requirements elicitation", "gather requirements", "stakeholder analysis", "process modelling", "as-is to-be", "gap analysis", "requirements traceability", "validate requirements". Not for writing the spec of a decided feature (ac-spec-writing), not for deciding what product to build (ac-product-management), not for modelling the code domain (ac-domain-modeling), not for breaking a spec into tasks (ac-task-planning).'
license: MIT
metadata:
  domain: software-engineering
  status: seedling
---

# Business analysis

## Overview

Business analysis is the disciplined work of understanding a business and defining what a change must deliver, before anyone designs or builds the solution. It sits upstream of specification and implementation: product-management decides what product to pursue, spec-writing documents a decided feature, domain-modeling structures the code, and task-planning breaks work down. Business analysis asks a different question — what does the business actually need, who needs it, and how will we know the change delivered it.

The craft spans understanding the current state, finding the gaps to a desired state, eliciting requirements from stakeholders, analysing and structuring those requirements, and validating that they are complete and testable. Its failures are characteristic: requirements captured as a feature list instead of a need, silent stakeholders, an as-is process nobody actually follows, and requirements that cannot be traced to a business reason.

Primary sources: <https://en.wikipedia.org/wiki/Business_analysis> and <https://en.wikipedia.org/wiki/Requirements_analysis>.

## When to use

- When a change is proposed and the real business need has not been established.
- When eliciting requirements from several stakeholders with different interests.
- When modelling current and future processes to find where a change must land.
- When requirements must be validated, prioritised, and traced to their source.

## When NOT to use

- For writing the specification of an already-decided feature (use ac-spec-writing).
- For deciding what product to build (use ac-product-management).
- For modelling the software domain for code (use ac-domain-modeling).
- For slicing an approved spec into tasks (use ac-task-planning).

## Subskill Index

| Leaf | Domain segment | Scope (one line) |
|---|---|---|
| `subskills/business-analysis-framing.md` | `software-engineering/business-analysis-framing` | Defining the change, its scope, and the business need. |
| `subskills/stakeholder-analysis.md` | `software-engineering/stakeholder-analysis` | Finding and engaging the people who affect or are affected by the change. |
| `subskills/requirements-elicitation.md` | `software-engineering/requirements-elicitation` | Drawing requirements out of people and sources. |
| `subskills/requirements-analysis.md` | `software-engineering/requirements-analysis` | Structuring, classifying, and resolving requirements. |
| `subskills/process-modelling.md` | `software-engineering/process-modelling` | Describing as-is and to-be processes. |
| `subskills/gap-analysis-and-validation.md` | `software-engineering/gap-analysis-and-validation` | Finding the gap and validating requirements against the need. |
| `subskills/traceability-and-solution-evaluation.md` | `software-engineering/traceability-and-solution-evaluation` | Tracing requirements and checking the delivered solution. |

## Status and honest limits

Business analysis improves the odds that a change addresses the real need; it does not guarantee the solution works or that stakeholders agree. Requirements are models of what people said at a point in time, not the truth, and they change as the business learns. A perfect requirements set cannot rescue a change that should not happen. Nothing here designs a solution, and a business case built only on stated preference is weak evidence. The record must name whose interests are represented and whose are not.
