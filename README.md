# Coverage in Context

**Graph-Based Evidence Retrieval and System 1 Decisions for Insurance Question Answering in Persian and English**

Mohammad Reza Rasouli Sadr and Maryam Abdolali<br>
Department of Mathematics and Computer Science, K. N. Toosi University of Technology

[Extended report](report.md) · [Pipeline prompts](prompts/README.md) · [Results and data dictionary](results/README.md) · [References](references.md)

An insurance question can turn on two provisions several pages apart. One sets a deadline. Another explains what happens if someone misses it. A retriever can find the second provision, earn credit for the primary passage, and still leave the answer model without the deadline.

We tested how often four retrieval pipelines supplied all the evidence needed for an answer. The benchmark contains **400 questions** across nine insurance branches, split evenly between Iranian regulations in Persian and Singaporean policy wordings in English.

![Complete Evidence Recall rises from 53% to 90% in Persian and from 32.5% to 68.5% in English. The largest gains occur between P1 and P2.](figures/complete-evidence.svg)

## What changed at each step?

![The four pipelines differ in search scope, number of passages, graph expansion and evidence selection.](figures/pipeline-paths.svg)

| Pipeline | Evidence supplied to the answer model | Persian Acc. | English Acc. |
| --- | --- | ---: | ---: |
| P1 · Baseline RAG | Ten standalone passages | 70.5% | 63.5% |
| P2 · Evidence-Expanded RAG | Five passages and their linked provisions and tables | 87.5% | 83.0% |
| P3 · Branch-Routed RAG | Five expanded passages after confidence-gated search | **93.0%** | 83.5% |
| P4 · Branch-Routed RAG with Evidence Reranking | Four intact evidence units selected from ten | **93.0%** | **89.5%** |

Each column holds the answer model fixed across 200 questions. GPT-6.1 Sol answers Persian questions and GLM-5.3 Flash answers English questions. [All 16 configurations](results/pipelines.csv) include DeepSeek V4 Flash in both corpora.

**Expansion produced the largest accuracy gain.** On human-written open questions, the P1 to P2 gain averaged 36 percentage points in Persian and 48 in English across the two answer models per corpus. Primary Passage Recall fell in both corpora during the same step.

**Routing reduced model-call cost.** Among the three graph-based pipelines, P3 cost the least for every model and corpus pair. P4 shortened the final answer prompt further, but the selector also had to read ten expanded units. That call raised total cost and estimated time.

## Explore the experiments

[Accuracy by question type](figures/answer-accuracy.svg) · [Evidence retention and prompt length](figures/retention.svg) · [Cost and accuracy](figures/cost-accuracy.svg)

- [Read the extended report](report.md) for the three research questions, the graph traversal rules, the benchmark and a worked example of evidence scoring.
- [Inspect the messages](prompts/README.md) to see how the models receive a question, choose a branch, rank evidence and return a structured answer.
- [Compare the retrieval settings](results/README.md) across query rewrites, rank fusion, confidence thresholds and retention cutoffs. The CSV files also separate question authorship, answer format, input tokens and model-call time.
- [Match citations across versions](references.md) using the arXiv and IEEE-style numbering for the same 27 works.

This companion provides aggregate results and reusable prompt templates. The implementation, source documents, question-level records and model responses remain private. The tables support analysis of the reported results. Repeating the experiments requires the underlying corpora, annotations, graphs and model access.
