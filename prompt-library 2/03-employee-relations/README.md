# 03 — Employee Relations

Central HR service desk: staff enquiries, complaints and escalations.

| ID | Prompt | Automation | Risk |
|----|--------|-----------|------|
| [P06](P06-enquiry-triage.md) | Staff enquiry & complaint triage (JSON) | Very High | Medium |
| [P07](P07-response-draft.md) | Policy-grounded enquiry response | High | Medium |
| [P08](P08-escalation-summary.md) | Escalation summary | Medium | High |

**Chain:** P06 → routine → P07 (HR officer sends) · P06 → escalate → P08 (ER specialist → decision-maker).
**Human control:** all critical/high cases read by a person the same day; P07 has a stop rule; P08 verified line-by-line.
