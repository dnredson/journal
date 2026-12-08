# Practical evaluation methods — preliminary technical evidence catalogue

Access date: 2026-12-07. Purpose: complementary documentation mapping, not an extension of the peer-reviewed study denominator. Sources were identified through targeted web searches of official documentation; this is an exploratory, non-exhaustive inventory. Versions and implementation details require verification before final citation. No tools were executed and no comparative performance or reliability was established.

## Selection and extraction rules

Select a publicly documented technique that explicitly assesses an LLM-system property or its evaluator. Record tool, metric identifier, version or commit, official URL, access date, required inputs/reference, scoring procedure, output scale, proposed PQI dimension/property/method family, limitations, and any independently verified research validation. Keep the original method paper distinct from each implementation. Distinguish documented capabilities, vendor demonstrations, independent empirical checks, and peer-reviewed validation. Do not infer empirical evaluator reliability, cross-stage integration, or lifecycle integration from feature availability. Use the v2.1 codebook vocabulary; record unmapped properties explicitly. Do not count tools, metrics, or documentation as additional primary studies. Avoid claiming a technique lacks a scientific publication until checked.

## Initial leads and proposed mappings

| Tool | Documented technique | Proposed mapping | Official source | Qualification |
|---|---|---|---|---|
| DeepEval | Answer Relevancy | OUTPUT_RESPONSE / RELEVANCE_HELPFULNESS / LLM_JUDGE | https://deepeval.com/docs/metrics-answer-relevancy | Relevance is not factual correctness |
| DeepEval | Contextual Relevancy | CONTEXT_RETRIEVAL / RETRIEVAL_RELEVANCE / LLM_JUDGE | https://deepeval.com/docs/metrics-contextual-relevancy | Reference-free judgment; not recall |
| DeepEval | Faithfulness, Contextual Recall, G-Eval, DAG, QAG | OUTPUT_RESPONSE or CONTEXT_RETRIEVAL as appropriate; LLM_JUDGE or HYBRID_MULTI_METRIC depending on implementation | https://deepeval.com/docs/metrics-introduction | Distinguish framework, metric and underlying algorithm; check original research citations |
| DeepEval | ConversationalGEval and turn-level contextual metrics | CONVERSATION or CONTEXT_RETRIEVAL depending on evaluated object | https://deepeval.com/guides/guides-multi-turn-evaluation-metrics | Multi-turn data alone does not prove state retention |
| Ragas | Faithfulness, Answer Correctness, Context Precision, Agent Goal Accuracy | OUTPUT_RESPONSE, CONTEXT_RETRIEVAL, PROCESS_AGENT or CONVERSATION depending on metric and protocol | https://docs.ragas.io/en/latest/concepts/metrics/available_metrics/ | Research-backed framework; map individual implementation and version |
| Promptfoo | Assertions; LLM rubric; red teaming | DETERMINISTIC_EXECUTION, LLM_JUDGE, ADVERSARIAL_PERTURBATION; target dimension depends on test | https://www.promptfoo.dev/docs/configuration/expected-outputs/ ; https://www.promptfoo.dev/docs/red-team/configuration/ | Prompt variants alone do not establish direct input-quality measurement |
| OpenAI | Evaluation best practices; graders | DETERMINISTIC_EXECUTION, LEXICAL_REFERENCE, HUMAN_EVAL, LLM_JUDGE depending on procedure | https://developers.openai.com/api/docs/guides/evaluation-best-practices ; https://developers.openai.com/api/docs/guides/graders | Public guidance, not evidence of ChatGPT internal runtime; hosted Evals lifecycle must be checked separately |
| Opik | PromptUncertaintyJudge | INPUT_SPEC / CLARITY_AMBIGUITY / LLM_JUDGE | https://www.comet.com/docs/opik/evaluation/metrics/prompt_diagnostics | Judge uncertainty is not calibrated correctness |
| Opik | LLMJuriesJudge | MULTI_JUDGE_ENSEMBLE | https://www.comet.com/docs/opik/evaluation/metrics/llm_juries | Averaging is not evidence of independence or reliability |
| TruLens | RAG Triad | CONTEXT_RETRIEVAL + OUTPUT_RESPONSE | https://www.trulens.org/getting_started/core_concepts/ | Separate co-reporting from explicit cross-stage analysis |
| LangSmith | Human, heuristic, model-graded and pairwise evaluators | HUMAN_EVAL, DETERMINISTIC_EXECUTION, LLM_JUDGE | https://docs.langchain.com/langsmith/evaluation-types | Pairwise comparison is a protocol, not a family |
| Arize Phoenix | Trace/span evaluation; code and model judges | TRACE_AWARE, DETERMINISTIC_EXECUTION, LLM_JUDGE | https://github.com/Arize-ai/phoenix/blob/main/docs/phoenix/evaluation/llm-evals.mdx | Tracing alone does not establish measured quality |
| Microsoft Foundry | Tool Call Accuracy, Groundedness, Document Retrieval | PROCESS_AGENT / TOOL_USE_CORRECTNESS; OUTPUT_RESPONSE / FACTUALITY_FAITHFULNESS; CONTEXT_RETRIEVAL | https://learn.microsoft.com/en-us/azure/ai-foundry/concepts/evaluation-metrics-built-in ; https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/agent-evaluators | Verify evaluator variants and reference requirements |

## Next steps

Verify exact metric formulas, reference requirements and version identifiers from official sources, link original scientific papers where available, and extract any independent comparative evidence without duplicating the academic corpus. Additional candidates to investigate include Google Vertex AI evaluation, AWS Bedrock evaluation, MLflow, Giskard, NVIDIA NeMo evaluators and benchmark harnesses. Treat these as leads, not verified capabilities. Produce a compact practice-oriented matrix for RQ2 and a supplementary metric catalogue; keep manuscript page budget near 30 pages. No new scientific screening round is authorized by this note.

## Supplementary technical mapping

The [technical evidence mapping, checkpoint 01](https://github.com/dnredson/promptsurvey/tree/46f67b84323c43eaf6090dc5eebe06576276bbe0/technical_evidence_v1) provides the registered protocol, search log, source-backed catalogue, PQI matrices, implementation crosswalk, validation records, and draft subsection. The checkpoint describes partial coverage and keeps a separate denominator for technical evidence.

## Frozen technical mapping — 2026-12-08

The exploratory inventory above is retained for provenance and superseded by the [frozen catalogue of 81 techniques](https://github.com/dnredson/promptsurvey/tree/af40497c0abe7b8f664df413852125bd85040608/technical_evidence_v1/frozen). See the [closure report](https://github.com/dnredson/promptsurvey/blob/af40497c0abe7b8f664df413852125bd85040608/technical_evidence_v1/frozen/README.md) for the bounded zero-yield passes and documentary limitations. No additional discovery is planned for this snapshot. The academic denominator and PRISMA accounting remain separate. Use the frozen matrices for manuscript synthesis rather than the preliminary leads above.
