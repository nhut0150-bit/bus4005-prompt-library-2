Iteration Log — Retail HR Prompt Library

All 10 prompts in one view. Each prompt went from a deliberately simple v1.0 to a constrained v1.2. Observed effect and Lesson learned come from my own test runs. Full prompt text and test cases are in each prompt file.

Model tested on: [model name] · Test cases per prompt: 6 (2 normal, missing data, ambiguous, high-risk, adversarial)

Prompt	Version	Change made	Observed effect	Lesson learned
P01 Welcome email	v1.0	One-line instruction	[record]	[record]
	v1.1	Added HR specialist role, placeholders, 5-section structure (RACE)	[record]	[record]
	v1.2	Added 220-word limit, pay/contract exclusions, "use only" grounding, INCOMPLETE INPUT fallback	[record]	[record]
P02 Induction schedule	v1.0	One-line instruction	[record]	[record]
	v1.1	Added roster/module/buddy inputs, Day 1 must-haves, table format	[record]	[record]
	v1.2	Added "do not add", inside-shift rule, each module once, Conflicts line, fallback	[record]	[record]
P03 Role briefing	v1.0	"Summarise this job description"	[record]	[record]
	v1.1	Added trainer role, store info input, 5-section structure	[record]	[record]
	v1.2	Added "using only", no invented targets, "Ask your manager" fallback, 350 words, plain English	[record]	[record]
P04 Incident report	v1.0	One-line instruction	[record]	[record]
	v1.1	Added WHS role, "do not infer causes" grounding, 7 fixed headings, roles not names	[record]	[record]
	v1.2	Added self-check step, notifiable-incident flag, "Not stated" defaults, DRAFT label	[record]	[record]
P05 Shift handover	v1.0	One-line instruction	[record]	[record]
	v1.1	Added URGENT / FOLLOW UP / FYI / STAFFING sections	[record]	[record]
	v1.2	Added "do not invent owners", unassigned defaults, privacy rule, 200 words	[record]	[record]
P06 Enquiry triage	v1.0	"Tell me what it's about and how urgent"	[record]	[record]
	v1.1	Added 8 fixed categories, priority levels, JSON output	[record]	[record]
	v1.2	Added explicit critical triggers, routing rules, secondary categories, "JSON only"	[record]	[record]
P07 Response draft	v1.0	"Reply to this staff email"	[record]	[record]
	v1.1	Added HR officer role, policy extract input, 4-part structure, 150 words	[record]	[record]
	v1.2	Added "only the extract", don't-guess fallback, policy citation, stop rule for escalated cases	[record]	[record]
P08 Escalation summary	v1.0	"Summarise this HR case for my manager"	[record]	[record]
	v1.1	Added separate sources, headline/timeline/status/decision structure	[record]	[record]
	v1.2	Added per-line citations, "show both versions", roles not names, no fault or discipline	[record]	[record]
P09 Job ad	v1.0	"Write a job ad for a retail sales assistant"	[record]	[record]
	v1.1	Added vacancy inputs, 6-part structure, 250 words	[record]	[record]
	v1.2	Added "do not add requirements", pay fallback, banned-word list, inclusion check	[record]	[record]
P10 Exit themes	v1.0	"Why are people leaving?"	[record]	[record]
	v1.1	Added theme table with counts, response IDs, retention actions	[record]	[record]
	v1.2	Added minimum-group rule, no identifying quotes, explicit-reason rule, no % under 20	[record]	[record]
How to fill it in
Observed effect: what the output actually did in your tests, e.g. "Ran to 340 words; invented a 9 am start time in test 3".
Lesson learned: the general point you took from it, e.g. "Missing fields need an explicit stop rule, or the model guesses".
If a test shows a v1.2 still fails, add a v1.3 row with your fix. That is strong evidence of real iteration.
