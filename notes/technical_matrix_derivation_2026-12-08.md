# Technical matrix derivation — 2026-12-08

Source: `dnredson/promptsurvey@af40497c0abe7b8f664df413852125bd85040608`, `technical_evidence_v1/frozen/{classification,matrix_dimension,matrix_family}.csv`.

Count unique technique IDs in each intersection of family and dimension assignments. U denotes techniques without a dimension assignment, not an additional dimension. Total column and row use distinct IDs, not sums. Multi-label intersections do not imply every family is applied to every dimension in the actual procedure. 81 distinct IDs; 74 dimension-assigned; 7 unassigned; 81 dimension links; 88 family links. Empirical evaluator-reliability code: 11; not assessed: 70. No new evidence collection or reclassification.

Family	INPUT_SPEC	CONTEXT_RETRIEVAL	PROCESS_AGENT	OUTPUT_RESPONSE	CONVERSATION	OPERATIONAL	NO_DIMENSION	TOTAL
Deterministic / execution	0	2	7	7	3	12	0	30
Lexical / reference	0	0	0	1	0	0	0	1
Semantic metric	0	0	0	1	0	0	0	1
Learned evaluator	0	1	0	2	0	0	0	2
Human evaluation	0	0	1	2	0	0	0	3
LLM-as-a-Judge	4	2	3	14	5	0	1	28
Multi-judge / ensemble	0	0	0	0	0	0	2	2
Adversarial / perturbation	1	0	1	1	0	0	0	2
Trace-aware	0	0	4	0	0	0	0	4
Statistical reliability	0	1	0	3	1	0	4	8
Hybrid / multi-metric	1	3	2	3	1	0	0	7
Distinct techniques	6	7	17	30	9	12	7	81
