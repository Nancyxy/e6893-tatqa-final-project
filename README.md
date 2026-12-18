# Auditable Numerical Reasoning over Financial Reports

Xinyu Zhang · xz3490 · Yuxi Liu · yl6084 · EECS E6893 Final Project

## Project video

[Watch the final presentation on YouTube](https://youtu.be/EATyz6TyNug)

## Research question

This project studies whether deterministic execution improves numerical answers over financial tables and narrative text when the model's evidence selection, arithmetic formula and output scale are held fixed.

## Experimental design

| Arm | Method | Final answer |
|---|---|---|
| A | Direct model response | Model-generated numerical answer and scale |
| B | Evidence bindings and arithmetic formula | Model-generated answer following the plan |
| C | Bounded Decimal execution | Result of the unchanged B formula, values and scale |

C−B isolates execution conditional on B's plan. B−A captures the combined effect of evidence and plan prompting. C−A measures the overall difference. C uses no additional model call and performs no semantic repair. Incorrect line items, years, formulas or scales can remain incorrect after execution.

## Data and sampling

The data source is the official TAT-QA release, pinned to commit `870accc41953dcde885aabeb963d94aabdc0fbc3`. The arithmetic development pool contains 718 questions; the released arithmetic test pool contains 699. The experiment uses 25 development questions and a fixed sample of 200 test questions, stratified by syntactic operator family and scale, with seed 6893. Sample IDs, allocation counts and input hashes are recorded in the data manifests. The optional all-699 analysis overlaps the 200-question sample and is not an independent dataset.

Both model arms receive the same full indexed table and paragraphs. Inference inputs contain only the question and report context. Gold answers, derivations, scale labels, facts and mappings are isolated from the prompts and used for post-inference evaluation.

## Model and implementation

The fixed snapshot is `gpt-5.4-mini-2026-03-17`, with temperature 0, reasoning effort `none` and strict JSON schemas. B produces evidence, formula, answer and scale in that order. Model identifiers, parameters, prompt versions and source hashes are recorded with each run. A/B request order is seeded per question.

The executor supports numeric literals, named evidence variables, parentheses, arithmetic operators and unary signs. It uses 50-digit Decimal arithmetic and bounded AST interpretation; function calls, imports, attributes, indexing and exponentiation are rejected. Reference matching is an audit diagnostic and does not modify C's answer.

## Evaluation

The primary metric is the unchanged official TAT-QA exact-match score. First-attempt model failures and execution failures count as incorrect. Recovered responses are retained separately. Paired question bootstrap intervals use 10,000 replicates; context-cluster intervals provide a sensitivity analysis for questions sharing a report. B−A, C−B and C−A are also summarized with exact McNemar tests.

Latency includes model requests and transport retry waiting. C's pipeline latency includes B's model request plus execution; execution-only time is recorded separately. Token usage, conservative cost accounting, hardware and software versions accompany the saved traces.

## Completed results

| Condition | Correct / 200 | Official exact match |
|---|---:|---:|
| A: Direct | 93 | 46.5% |
| B: Evidence and plan | 114 | 57.0% |
| C: Same-plan execution | 161 | 80.5% |

The primary C−B gain is 23.5 percentage points, with paired 95% confidence interval [17.5, 29.5] and context-cluster sensitivity interval [17.9, 29.1]. There are 47 improvements, no regressions and 153 unchanged cases. Two execution failures remain incorrect. The complete 25-question development run is retained separately; no all-699 inference experiment was performed.

An exploratory diagnostic compares C with the decimal resolution in B's original JSON answer. Of 47 gains, 36 are compatible with nearest rounding, three with truncation, and eight with neither rule. Numerical compatibility does not establish the model's internal error cause. The 50-case descriptive trace notes are model-assisted and stored separately from the unfilled human-review worksheet; no independent reviewer agreement is claimed.

## Software and reproducibility

The implementation uses Python, NumPy, pandas, SciPy, Matplotlib and jsonschema. Dependency specifications are retained in the requirements files. `run_project.py` is the experiment entry point; `Experiments.ipynb` contains the analysis and provenance views. Saved cases, official scores, paired comparisons, figures and an offline trace dashboard are produced from the inference records. The test suite uses mocked network responses. Hand-written executor fixtures are explicitly labeled synthetic and are excluded from benchmark statistics.

Saved-run analysis is reproducible without model access:

```sh
python run_project.py analyze --run-dir outputs/test
python -m financial_qa.diagnostics outputs/test
python report/build_figures.py
```

`outputs/test/analysis/dashboard.html` is a standalone offline replay of the saved test traces. `report/report.tex` is the IEEE conference-format manuscript source and uses the standard IEEEtran class. The report's figures are generated from recorded outputs. Reproducing paid inference additionally requires runtime credentials and an explicit budget; credentials are not included.

## References

F. Zhu et al., “TAT-QA: A Question Answering Benchmark on a Hybrid of Tabular and Textual Content in Finance,” ACL-IJCNLP, 2021, pp. 3277–3287. https://aclanthology.org/2021.acl-long.254/

TAT-QA source and evaluator: https://github.com/NExTplusplus/TAT-QA

OpenAI model specification: https://developers.openai.com/api/docs/models/gpt-5.4-mini

L. Gao et al., “PAL: Program-aided Language Models,” ICML, 2023. https://proceedings.mlr.press/v202/gao23f.html

W. Chen et al., “Program of Thoughts Prompting: Disentangling Computation from Reasoning for Numerical Reasoning Tasks,” TMLR, 2023. https://arxiv.org/abs/2211.12588

Dataset attribution and software licenses are retained in `THIRD_PARTY_NOTICES.md` and the license files.
