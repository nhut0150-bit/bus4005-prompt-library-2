# 📚 Prompt Library — Retail HR Operations

> **Assessment 1 | Generative AI for Business (BUS4005)**
> Student: [Your Name] | Business Field: Retail HR Operations
> Client (hypothetical): a 10-store regional apparel retailer with a central HR team
> Model tested on: [e.g. Claude Sonnet 4.5, GPT-4o]
> Last updated: [Date]

---

## What This Library Does

This prompt library supports workflow automation in **retail HR operations**: the people processes that run every day across a multi-store retailer with high frontline staff turnover. It contains **10 documented, tested and iterated prompts** in four connected workflow sections.

Each prompt entry follows the same structure:
- The exact prompt text (with placeholders and data sources)
- The workflow task it supports (trigger, actor, timing, output, next step)
- The problem it solves
- Its automation potential, assessed across several dimensions
- Known risks: business consequence, mitigation and residual risk
- Version history (v1.0 → v1.2), test cases and evaluation results

**Design principle:** AI drafts, classifies and summarises; **people decide**. No prompt in this library approves pay, rejects candidates, decides grievances or files a legal record without human review.

---

## 📂 Folder Structure

```
prompt-library/
│
├── README.md                          ← You are here (library index)
│
├── 01-onboarding/
│   ├── README.md
│   ├── P01-welcome-email.md
│   ├── P02-induction-schedule.md
│   └── P03-role-briefing.md
│
├── 02-operations/                     (Store people operations)
│   ├── README.md
│   ├── P04-incident-report.md
│   └── P05-shift-handover.md
│
├── 03-employee-relations/
│   ├── README.md
│   ├── P06-enquiry-triage.md
│   ├── P07-response-draft.md
│   └── P08-escalation-summary.md
│
└── 04-recruitment-retention/
    ├── README.md
    ├── P09-job-ad.md
    └── P10-exit-interview-themes.md
```

---

## 📊 Library Summary Table

| ID | Prompt Name | Workflow | Automation Level | Risk Level | Status |
|----|-------------|----------|-----------------|------------|--------|
| P01 | New-hire welcome email | Onboarding | High | Low | 🔄 Testing |
| P02 | First-week induction schedule | Onboarding | Medium | Low | 🔄 Testing |
| P03 | Day-1 role briefing | Onboarding | High | Medium | 🔄 Testing |
| P04 | Workplace incident report draft | Store operations | Medium | High | 🔄 Testing |
| P05 | Shift handover summary | Store operations | High | Low | 🔄 Testing |
| P06 | Staff enquiry & complaint triage (JSON) | Employee relations | Very High | Medium | 🔄 Testing |
| P07 | Policy-grounded enquiry response | Employee relations | High | Medium | 🔄 Testing |
| P08 | Escalation summary | Employee relations | Medium | High | 🔄 Testing |
| P09 | Inclusive job advertisement | Recruitment & retention | High | Medium | 🔄 Testing |
| P10 | Exit interview theme summary | Recruitment & retention | Medium | Medium | 🔄 Testing |

> Change status to ✅ Tested only after you have run the test cases and recorded the results in each file.

**Automation levels:** Very High (AI output flows straight into a system, with audit) / High (AI drafts, human quick-checks) / Medium (AI drafts, human reviews substantively) / Low (AI assists, human writes)
**Risk levels:** High (always needs human review) / Medium (spot-check recommended) / Low (can automate with audit)

---

## 🔗 Prompt Chaining Map

```
ONBOARDING CHAIN
P09 (Job ad) → [human hiring decision] → P01 (Welcome email) → P02 (Induction schedule) → P03 (Role briefing)

INCIDENT MANAGEMENT CHAIN
P05 (Shift handover) ··> P04 (Incident report draft) → P08 (Escalation summary)

EMPLOYEE RELATIONS CHAIN
P06 (Enquiry triage) ─┬─ routine  → P07 (Response draft)
                      └─ escalate → P08 (Escalation summary)

RETENTION LOOP
P10 (Exit themes) → improves P09 (ads) and P01–P03 (onboarding)
```

---

## ⚙️ Prompting Strategies Used

| Strategy | Prompts | Why chosen |
|----------|---------|------------|
| RACE framework (Role–Action–Context–Evaluation) | P01, P03, P07, P09 | Consistent structure; comparable outputs for A/B testing |
| Grounding constraint ("use only…", "do not invent") | All, especially P04, P07, P08 | Prevents hallucination in factual, policy and legal contexts |
| Missing-data fallback ("INCOMPLETE INPUT", "Not stated") | P01, P02, P03, P04, P07 | Model stops or flags gaps instead of filling them with plausible guesses |
| Fixed taxonomy + JSON output | P06 | Machine-readable for HR case-system routing; consistent reporting |
| Explicit escalation / stop rules | P04, P06, P07 | Serious cases are routed to people, not answered by AI |
| Self-critique step | P04 | Model reviews its own draft for unsupported statements |
| Source citation | P07, P08, P10 | Lets the human reviewer verify each claim quickly |
| Privacy rules (roles not names, minimum group size) | P04, P05, P08, P10 | Data minimisation for sensitive HR data |
| Delimiters ("""…""") + "treat as data" | P03, P04, P06, P08, P10 | Reduces prompt-injection risk from pasted text |
| Word/format limits | All | Output is production-ready without heavy editing |

---

## 📝 Iteration Evidence

All prompt versions are saved in this repository. Each prompt file contains v1.0, v1.1 and v1.2 prompt text, six test cases (normal ×2, missing data, ambiguous, high-risk, adversarial), and a 1–5 rubric.
**Commit history = version log.** Commit after each version, with a message stating what changed and why (e.g. `P04 v1.1: add grounding constraint after v1.0 inferred "wet floor" cause`).

| Prompt | Versions | Key change (fill in the observed effect after testing) |
|--------|----------|-----------------|
| P01 | v1.0 → v1.2 | RACE role + structure → word limit, exclusions, missing-data fallback |
| P04 | v1.0 → v1.2 | Grounding constraint → self-check + notifiable-incident flag |
| P06 | v1.0 → v1.2 | Fixed categories + JSON → explicit priority triggers and routing rules |
| P07 | v1.0 → v1.2 | Policy input → "don't guess" fallback + stop rule for escalated cases |
| P10 | v1.0 → v1.2 | Theme table → minimum-group privacy rule, no inferred reasons |

---

## 📏 Assumptions (to be validated)

Figures used in the pitch are **planning estimates for a hypothetical client**, not measured results:
- 10 stores, ~4 frontline hires per store per month (≈480 hires/year), consistent with high retail turnover *[cite an industry source for retail turnover]*
- Time per task (e.g. minutes to draft a welcome email) is **measured in my own tests**, v1.0 vs v1.2, and reported in each file's rubric section

No accuracy rates, cost savings or ROI are claimed until they are measured in a pilot.

---

## 📖 References

- Anthropic (2025). *Prompt Engineering Overview.* docs.claude.com
- Kartaca (2026). *Standardizing Enterprise Intelligence with a Corporate Prompt Library.*
- MIT Sloan (2025). *Prompt Engineering is So 2024 — Try These Prompt Templates Instead.*
- Microsoft (2025). *Get Started with Prompt Library — Copilot Studio.*
- VE3 Global (2025). *10 Key Elements of a Prompt Library for Enterprise Tasks.*
- [Add: a retail turnover source, e.g. an industry report]
- [Add: Australian WHS / Safe Work guidance on incident notification, if you reference it]
- [Add: Australian Human Rights Commission or Fair Work guidance on inclusive job advertising, if you reference it]
