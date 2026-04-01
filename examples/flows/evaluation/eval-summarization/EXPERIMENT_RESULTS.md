# Experiment Results

This experiment compares the performance of four prompting techniques on the summarization evaluation task. The evaluation dimensions include `Coherence`, `Consistency`, `Fluency`, and `Relevance`, together with overall task success rate.

## Results Summary

The model used in this experiment is `gpt-4.1`.

The maximum score is `5` for `Coherence`, `Consistency`, and `Relevance`, and `3` for `Fluency`.

## Overall Score in Prior Work

The original [G-Eval paper](https://aclanthology.org/2023.emnlp-main.153/) reports summarization quality along `Coherence`, `Consistency`, `Fluency`, and `Relevance`, but does not define a single official `overall score` formula for combining the four dimensions. In later work, at least two aggregation strategies appear:

1. `Raw average` over the four original dimension scores.

   This approach directly averages the reported `Coherence`, `Consistency`, `Fluency`, and `Relevance` scores, even though `Fluency` is on a `1-3` scale while the other dimensions are on a `1-5` scale.

   - [So et al., 2024](https://formative.jmir.org/2024/1/e58418) explicitly state that the overall G-Eval score is the average of the four dimension scores, yielding a maximum possible score of `4.5`.
   - [Lu et al., 2025](https://aclanthology.org/2025.emnlp-main.1030.pdf) report `Ave.` / `overall average` together with `Coh.`, `Con.`, `Rel.`, and `Flu.`; from the table values, this is the arithmetic mean of the four raw scores.

2. `Normalize first`, then aggregate on a common scale.

   This approach first maps the dimensions to a shared range, then averages or otherwise combines them. It is motivated by the fact that G-Eval uses mixed scales across dimensions.

   - [Shu et al., 2024](https://arxiv.org/pdf/2311.09204.pdf) remap G-Eval scores to `0-1` before aggregating them with assistant evaluators, explicitly noting the scale mismatch, including `Fluency` being on `1-3` while other dimensions use `1-5`.
   - [Lee et al., 2025](https://aclanthology.org/2025.emnlp-main.796.pdf) normalize G-Eval and human scores to a common `0-1` range for direct comparison in their case study, and also remap G-Eval Likert-scale outputs when comparing evaluator agreement across different output formats.

These papers support that both strategies are used in follow-up work. There does not appear to be a single community-standard formula for computing a G-Eval `overall score`.

## Overall Scores Reported Here

For completeness, this report includes both aggregation methods:

- `Overall Score (Raw Average)`: `(Coherence + Consistency + Fluency + Relevance) / 4`
- `Overall Score (Normalized)`: normalize each dimension to `0~1` first, then average the four normalized values

To make the dimensions comparable, `Overall Score (Normalized)` uses:

- `Coherence / Consistency / Relevance`: `(score - 1) / (5 - 1)`
- `Fluency`: `(score - 1) / (3 - 1)`

| Technique | Coherence | Consistency | Fluency | Relevance | Overall Score (Raw Average) | Overall Score (Normalized) | Success |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Chain of Density (CoD) | 4.1333 | 4.1288 | 2.9621 | 4.3985 | 3.9057 | 0.8491 | 33/33 (100%) |
| Chain of Verification (CoVe) | 4.9606 | 4.8121 | 3.0000 | 4.5773 | 4.3375 | 0.9594 | 33/33 (100%) |
| Recursive Meta Prompting (RMP) | 4.9985 | 4.8989 | 3.0000 | 4.7879 | **4.4213** | **0.9803** | 33/33 (100%) |
| Tree of Thought (ToT) | 5.0000 | 4.8000 | 3.0000 | 4.6182 | 4.3545 | 0.9636 | 33/33 (100%) |

## Experiment Artifacts

- Data file: `data.jsonl`
- Evaluation prompts:
  - `prompts/coherence.jinja2`
  - `prompts/consistency.jinja2`
  - `prompts/fluency.jinja2`
  - `prompts/relevance.jinja2`
