# Results and measurement definitions

[Extended report](../report.md) · [Prompt templates](../prompts/README.md)

All CSV files are UTF-8. FA denotes the Persian regulations corpus and EN the English policy corpus. Each contains 200 questions. Columns ending in `_pct` use a 0–100 scale, except relative prompt length, which can exceed 100. A change from 53.0 to 81.5 is a gain of 28.5 percentage points.

## Answering and model calls

| File | One row per | How to use it |
| --- | --- | --- |
| [pipelines.csv](pipelines.csv) | Corpus, pipeline and answer model | Main PPR, CER, correct count and accuracy. Retrieval scores repeat for the two models sharing one context. |
| [baseline.csv](baseline.csv) | Corpus and baseline answer model | All six P1 models. Choice and open columns cover 100 questions each. The two open authorship columns cover 50 each. |
| [subgroups.csv](subgroups.csv) | Corpus, pipeline, model, authorship and format | The four groups partition each 200-question run. Sum correct counts across the four groups to reconstruct the overall score. |
| [model-calls.csv](model-calls.csv) | Corpus, pipeline and answer model | Join to the main table on all three fields. Input tokens cover the answer request. Cost includes the decision calls used in that pipeline. |

The overall results follow the main four-pipeline table in both paper versions. The subgroup counts and timing breakdowns come from the corresponding experiment summaries. The question counts repeat across models and pipelines because all configurations use the same benchmark.

**Example.** For English P4 with GLM-5.3 Flash, the four correct counts are 47 and 45 for the two choice groups, then 44 and 43 for open answers. Their sum is 179 out of 200, or 89.5%. The same configuration costs an estimated $3.972 per thousand model-call sequences.

## Retrieval and routing

| File | What varies | Measurement |
| --- | --- | --- |
| [query-variants.csv](query-variants.csv) | Original, formalized and rewritten questions | Primary passage recall at ranks 5 and 10 for dense search and BM25 separately. Time and cost cover rewriting only. |
| [fusion.csv](fusion.csv) | Dense, BM25 and ten fusion constants | Pre-cross-encoder PPR@5, PPR@10, mean reciprocal rank and local search time in milliseconds. |
| [routers.csv](routers.csv) | Five decision models on each corpus | Overall correct count, mean call time in seconds, number accepted at confidence ≥ 0.95 and accuracy within the accepted subset. |
| [routing.csv](routing.csv) | Confidence threshold and fallback policy | Search scope coverage, post-cross-encoder PPR@5, PPR@10 and MRR before expansion. The primary models are Gemini Decision 1 for FA and SubQ Snap 1.2 for EN. |
| [retention.csv](retention.csv) | Candidate pool and retained evidence units | PPR, CER, mean unique node count and relative prompt length in characters. The first-two control takes the first two units in the original order. |

Scope coverage counts questions whose reference branch remains searchable. Full-corpus fallback always includes the branch but may still rank its passages poorly. A fallback count includes every question below the gate, even when the fallback makes no additional model call.

The retention labels read from candidate count to retained count. P4 is **10 to 4**. Cutoffs reuse a ranking within each candidate pool. Relative prompt length uses the P3 mean of 23,212 characters for FA and 54,962 for EN. Token counts depend on the answering model’s tokenizer.

## Timing conventions

The `combined_s` field adds `pre_answer_s` and `answer_s`. P3 uses mean routing time. P4 adds median selector time to that mean. These estimates exclude embedding, search, graph traversal, local processing and cross-encoder time. The `usd_per_1000` field uses the study’s recorded pricing and cache behavior. It is an estimate for the experiment configuration.
