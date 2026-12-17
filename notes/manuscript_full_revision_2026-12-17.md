# Full manuscript revision — 17 December 2026

Base: `0c84c5d` (condensed manuscript, preserved on `main`). Branch: `csur-full-manuscript-2026-12-17`.
Source of all results: `dnredson/promptsurvey@1b75eb6`, `supplemental/pqi_closure_2026-12-16/final_synthesis_2026-12-17/` (frozen corpus, extraction records, tables T0–T12, results.json). No new searches, extractions, classifications or experiments.

## What changed
- Abstract, introduction, contributions and conclusion rewritten around the final study-level results. Title preserved.
- Methodology: historical catalogue, bounded complementary OpenAlex search (495 occurrences, 316 records) and the exhaustive retrieval left unscreened (230,109 works; 228,711 residual). Eligibility table updated. New PRISMA figure with separate historical and incremental tracks (`figures/prisma_flow.tex`). New subsections on the role of language models, extraction, synthesis and the three sensitivity populations (859, 312, 285 CORE).
- Results by RQ replace the provisional, example-based sections: RQ1 (Fig. 4, Table 5), RQ2 (Tables 6–8), RQ3 (Table 9, populations and evidence status), RQ4 (Table 10), RQ5 (Table 11), RQ6 (Tables 12–13: stable conclusions and gap crossings). Each table reports 859/312/285 and, where available, blind paired readings by GPT and Claude.
- Technique-level results (81 techniques) kept separate from study-level results in every section.
- Threats to validity rewritten: coverage (unscreened residual, 48 externally cited works), records without final disposition (815), participation of language models, absence of human calibration, reader–stratum confounding.
- Removed superseded material: 53-study denominator, 2.14% false-negative bound, 1,309 first passes, 2,529 entities, 323-comparison validation design, exploratory 17-lead search, working selection figure.
- Unconfirmed hypotheses are listed as not supported (Section 11.1), not as findings. No PQI index or framework is presented.
- Bibliography: 33 corpus studies added from local OpenAlex metadata (authors, venue, year, DOI); research-archive entry added.

## Checks
- Compiled with Tectonic 0.17.0 (acmart from the Tectonic bundle; confirm with the ACM template v2.19 before submission): 31 pages, no undefined references or citations.
- All numbers in Tables 5, 6, 7, 9, 10, 11 and 13 compared automatically with `results.json` and `T7_reader_effect_same_studies.csv`: no difference. Evidence-status rows of Table 9 sum to the relational totals (496, 116, 108).
- Remaining warnings: minor overfull boxes inherited from the taxonomy section; BibTeX notes on missing optional fields (volume, pages) in several entries.

## Open before submission
- Author list and affiliations (`main.tex`).
- Bibliographic completeness of corpus entries (pages, volumes) and of technical-catalogue entries without authors.
- Supplement: `supplement/editorial_evidence_archive.tex` is unchanged and not compiled.
