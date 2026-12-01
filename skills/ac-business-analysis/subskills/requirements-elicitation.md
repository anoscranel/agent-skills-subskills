---
name: requirements-elicitation
domain: software-engineering/requirements-elicitation
trigger: "Drawing requirements out of stakeholders and existing sources."
anti_trigger: "Not for analysing the requirements, and not for stakeholder mapping."
scope: "Drawing requirements out of people and sources."
status: seedling
---

# Requirements Elicitation

## Standard

Elicitation is the disciplined extraction of requirements from people, documents, and observation. People rarely state requirements cleanly on the first ask, so the analyst uses several techniques: interviews, workshops, observation, document study, and prototypes. No single technique reveals everything, and relying on what stakeholders say in a meeting misses what they actually do.

The core skill is separating what a stakeholder asks for from the need behind it. A request for a specific report is often a need to see a status quickly; the need can be met many ways. The analyst asks why, checks the answer against observed behaviour, and records the requirement with its source so a later reader knows who asked and on what evidence. Silence from a stakeholder is a gap, not consent.

Primary sources: <https://en.wikipedia.org/wiki/Requirements_elicitation> and <https://en.wikipedia.org/wiki/Requirements_analysis>.

## Decision rules

- Use several techniques; do not rely on interviews alone.
- Separate the stated request from the underlying need.
- Ask why and check stated behaviour against observed behaviour.
- Record each requirement with its source and the evidence behind it.
- Treat missing stakeholders as a gap to close, not consent.

## Procedure

1. Plan which techniques suit the stakeholders and the question.
2. Prepare open questions tied to the framed need.
3. Run interviews, workshops, and observation; study existing documents.
4. Probe each request for the reason behind it.
5. Record each requirement with its source and confidence.

## Anti-patterns

- Accepting the first stated request as the requirement.
- Interviewing only the easiest stakeholders.
- Confusing a proposed solution with the need.
- Requirements with no source recorded.
- Assuming silence means agreement.

## Done checklist

- [ ] Multiple techniques used.
- [ ] Requests traced to underlying needs.
- [ ] Stated and observed behaviour compared.
- [ ] Requirements recorded with sources.
- [ ] Missing stakeholders identified.

Elicitation is a conversation, not an extraction. People reveal requirements as they talk about concrete incidents, so asking for an example is often more productive than asking for a requirement. The analyst listens for the story behind the statement and checks that the same need appears in what the person actually does.

Group elicitation carries a particular risk: the most confident voice defines the requirement while the quiet experts stay silent. The analyst counters this with a round of individual input before the group discussion, so each person records their view independently, then surfaces differences in the workshop. This is not a courtesy to introverts. The person who knows the exception that breaks the process is often the one least likely to contradict a manager in a room, and that exception is exactly what the analysis needs to find.

## Sources

- Requirements elicitation: <https://en.wikipedia.org/wiki/Requirements_elicitation>
- Requirements analysis: <https://en.wikipedia.org/wiki/Requirements_analysis>
- Stakeholder analysis: <https://en.wikipedia.org/wiki/Stakeholder_analysis>
