Risk Analysis — Retail HR Prompt Library

Library-level view of the main AI risks across all 10 prompts. Per-prompt risk tables are in each prompt file. Likelihood and impact are my assessment (Low / Medium / High), to be reviewed after pilot testing.

1. Risk register
#	Risk	Prompts most affected	Likelihood	Impact	Business consequence	Controls (prompt + system)	Residual risk	Owner
R1	Hallucination: model invents facts (times, causes, policies, pay)	P01–P05, P07, P08	Medium	High	Wrong information to staff; liability in legal records; entitlement disputes	"Use only… do not invent" grounding; INCOMPLETE INPUT / "Not stated" fallbacks; P04 self-check; human review before use	Medium	Reviewer of each output
R2	Missed serious case: harassment, injury or safety issue classified as routine	P04, P06	Medium	High	Delayed response; regulatory breach; harm to staff	Explicit critical/notifiable triggers; highest-priority rule; P07 stop rule; weekly audit of low-priority sample	Medium (indirect wording can still be missed)	ER specialist / WHS officer
R3	Privacy breach: personal or health data processed or exposed	P04–P06, P08, P10	Medium	High	Breach of privacy obligations; loss of staff trust	Roles not names; no health details in summaries; minimum group size (P10); approved enterprise AI tool; access and retention controls	Medium (needs system controls, not just prompts)	HR data owner
R4	Bias and discrimination in hiring or employee relations	P06, P08, P09, P10	Low–Medium	High	Discrimination complaints; smaller talent pool; reputational damage	No AI screening, ranking or decisions on people; banned-word list and inclusion check (P09); "show both versions" (P08)	Low–Medium	Recruitment coordinator / HR manager
R5	Over-reliance: staff approve outputs without reading them	All, especially P04, P08	Medium	Medium–High	Errors reach staff or records unnoticed	DRAFT labels; source citations for fast checking; monthly sample audits; training	Medium	HR manager
R6	Prompt injection: instructions hidden in staff text change behaviour	P03, P04, P06, P08, P10	Low	Medium	Wrong routing or content	Triple-quote delimiters; "treat as data" rule; adversarial test cases	Low	Library maintainer
R7	Outdated inputs: old policy, job description or roster used	P02, P03, P07	Medium	Medium	Confident but wrong answers	Pull inputs from controlled sources only; version dates on outputs; regenerate when sources change	Medium	HR document owner
R8	Output format failure: invalid JSON or broken structure	P06	Low	Medium	Ticket fails to route	Schema validation + retry; failures go to a manual queue	Low	HR systems admin
2. Automation boundaries (what AI will never do)
Approve pay, leave or entitlements
Screen, score, rank or reject candidates
Decide grievances, discipline or fault
File an incident report or decide whether it is notifiable
Send any message to staff without human review (except internal routing in P06)
3. Human-in-the-loop by risk level
Risk level	Prompts	Human control
High	P04, P08	Every output reviewed and approved line by line
Medium	P03, P06, P07, P09, P10	Reviewed before use; P06 critical/high cases read same day; sample audits
Low	P01, P02, P05	Quick fact check before sending
4. Limitations of this analysis
Ratings are judgements from design and small-scale testing, not production data.
A prompt instruction is not a complete control: privacy, access, validation and audit also need system-level measures.
Testing used fictional data; real staff language may be more varied than the test cases.
5. Review

Re-rate each risk after the pilot using audit results (errors found, missed serious cases, privacy incidents).
