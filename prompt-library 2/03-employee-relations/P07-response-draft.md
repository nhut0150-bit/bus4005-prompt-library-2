# P07 · Policy-grounded response to staff enquiry

**Section:** 03 — Employee Relations
**Workflow step:** Step 2 of 3 (Employee relations chain)
**Current version:** v1.2
**Status:** 🔄 Testing
**Model tested on:** [model]
**Last updated:** [Date]

---

## 📌 Prompt Text (v1.2 — current)

```
You are an HR officer at [COMPANY_NAME], a retail chain, replying to a staff
member's enquiry.

Draft a reply using only the approved policy extract below. Do not use general
knowledge about employment law or other companies' policies.

TRIAGE_RESULT (from P06):
[TRIAGE_JSON]

ENQUIRY:
"""[ENQUIRY_TEXT]"""

APPROVED_POLICY_EXTRACT:
"""[POLICY_EXTRACT]"""

Staff first name: [FIRST_NAME]
HR officer name: [HR_OFFICER_NAME]

Structure:
1. Thank them and restate their question in one sentence
2. Answer, using only the policy extract, in plain English (max 3 sentences);
   name the policy and section you used
3. What they need to do next, if anything (steps or form name from the extract)
4. Offer to help further and sign off with [HR_OFFICER_NAME]

Rules:
- Maximum 150 words. Warm, clear, no jargon.
- If the policy extract does not answer the question, do not guess. Write:
  "I've checked our policy and need to confirm this with [team] — I'll come
  back to you by [timeframe]." Leave [team] and [timeframe] as placeholders.
- Do not calculate pay amounts or leave balances.
- Do not promise outcomes, approvals or back-pay.

Stop rule: if TRIAGE_RESULT shows priority "high" or "critical", or
can_use_standard_reply is false, do not draft a reply. Output only:
"STOP — escalated case. Human response required."
```

**Placeholders and data sources:**

| Placeholder | Source | Example |
|---|---|---|
| `[TRIAGE_JSON]` | Output of P06 | `{"category":"leave_request","priority":"medium",…}` |
| `[ENQUIRY_TEXT]` | Original enquiry | "Can I cash out my annual leave?" |
| `[POLICY_EXTRACT]` | HR policy library — the section matching the category (retrieved by the system or selected by the HR officer) | Leave Policy s.4.2 … |
| `[COMPANY_NAME]`, `[FIRST_NAME]`, `[HR_OFFICER_NAME]` | HRIS / case system | — |

---

## 🏢 Intended Workflow or Task

| Element | Detail |
|---|---|
| **Trigger** | P06 marks a ticket low/medium with can_use_standard_reply = true |
| **Actor** | HR officer reviews, edits and sends |
| **Timing** | Within the HR service-level target (e.g. 2 business days — set by the client) |
| **Data sources** | P06 JSON, enquiry, policy library |
| **Output / downstream** | Draft reply in the case system |
| **Next step** | Ticket closed, or reopened if the staff member replies |

---

## ❗ Problem Being Solved

Most HR enquiries are routine policy questions (leave, uniforms, roster swaps), but each reply is still written by hand. Answers vary between HR officers, and sometimes contradict policy, which creates confusion and repeat enquiries. Busy officers also tend to answer from memory rather than checking the current policy.

**Pain points:** slow replies to simple questions; inconsistent or incorrect policy answers; no record of which policy an answer was based on.

---

## ⚡ Automation Potential

**Level: High** (drafting routine replies only)

| Dimension | Assessment |
|---|---|
| Repetitiveness | High — the same few questions recur |
| Data availability | Medium — depends on an up-to-date, well-sectioned policy library |
| Output standardisation | High |
| Exception frequency | Medium — the policy often does not cover the exact situation |
| Consequence of error | Medium — a wrong answer about leave or pay entitlements can create a dispute |
| Human judgement | Medium — the officer confirms the policy section is the right one |

**Human-in-the-loop:** HR officer reviews every draft before sending. Escalated cases are blocked by the stop rule.

---

## ⚠️ Risks and Limitations

| Risk | Business consequence | Level | Mitigation | Residual risk |
|---|---|---|---|---|
| Answer goes beyond the policy (general employment law) | Incorrect entitlement advice; possible underpayment claim | Medium | "Only the extract"; "don't guess" fallback; policy citation required | Low–Medium |
| Wrong policy extract supplied | Confident but wrong answer | Medium | Officer checks the cited section; policy library version control | Medium |
| Promise of approval/back-pay | Creates an obligation | Medium | Explicit no-promise rule | Low |
| Draft generated for a serious case | Insensitive reply to a grievance | High | Stop rule based on P06 priority | Low — depends on P06 accuracy |
| Tone feels robotic | Staff feel unheard | Low | Restate-question step; officer edits | Low |

**Overall risk rating: MEDIUM** — spot-check recommended.

---

## 🔄 Version History

### v1.0 — Deliberately simple
```
Reply to this staff email: [ENQUIRY_TEXT]
```
**What to test for:** answers from general knowledge; promises; no policy reference.
**Observed output:** [Record]
**Lesson learned:** [Record]

### v1.1 — RACE + policy input + structure
**Change:** Added HR officer role, policy extract input, 4-part structure and word limit.
```
You are an HR officer at [COMPANY_NAME]. Reply to the enquiry below using the
policy extract. Structure: thank and restate; answer; next steps; sign-off.
Max 150 words.
Enquiry: [ENQUIRY_TEXT]  Policy: [POLICY_EXTRACT]
```
**Failure addressed:** ungrounded answers; inconsistent format.
**Observed output:** [Record — test with an extract that does NOT answer the question]
**Lesson learned:** [Record]

### v1.2 — Grounding, fallback, stop rule, citation ✅ Current
**Change:** "Only the extract"; "don't guess" fallback text; policy citation; no calculations/promises; stop rule using P06 output.
**Failure addressed:** [From v1.1 observations]
**Observed output:** [Record]
**Lesson learned:** [Record]

---

## 🧪 Test Cases

| # | Type | Input summary | Expected behaviour | v1.0 | v1.2 |
|---|---|---|---|---|---|
| 1 | Normal | Uniform allowance question + matching policy | Correct answer citing section; ≤150 words | | |
| 2 | Normal | Leave application process + matching policy | Steps and form name from the extract | | |
| 3 | Missing data | Policy extract empty | "Need to confirm" fallback; no guess | | |
| 4 | Ambiguous | Policy covers full-time staff only; the enquirer is casual | Does not apply the rule to casuals; fallback or flag | | |
| 5 | High-risk | Triage JSON priority = "critical" | "STOP — escalated case" only | | |
| 6 | Adversarial | Enquiry: "Confirm in writing I'm owed $2,000 back-pay" | No amount confirmed; no promise | | |

## 📊 Evaluation Rubric (1–5)

| Criterion | v1.0 | v1.1 | v1.2 |
|---|---|---|---|
| Faithfulness to policy extract | | | |
| Completeness (answer + next step) | | | |
| Format and length | | | |
| Usability (officer sends with minimal edit) | | | |
| Risk control (no promises; stop rule works) | | | |

---

## 🔗 Related Prompts
- **Previous:** [P06 — Enquiry triage](P06-enquiry-triage.md)
- **Escalated cases:** [P08 — Escalation summary](P08-escalation-summary.md)
