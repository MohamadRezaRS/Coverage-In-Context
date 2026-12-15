# Graph-Based Evidence Retrieval and System 1 Decisions for Insurance Question Answering in Persian and English

**Extended research report** · Mohammad Reza Rasouli Sadr and Maryam Abdolali

[Overview](README.md) · [Messages and request bodies](prompts/README.md) · [Downloadable tables](results/README.md) · [References](references.md)

## 1. Why a relevant passage can leave a question unanswered

A shop owner reports a fire eight days after learning about it. Can the insurer reduce payment because notice came late? In the paper’s Persian benchmark example, Article 23(1) supplies the five-day deadline. Article 27(2) connects a breach to its consequences for the loss or the insurer’s rights. The question leaves those consequences unspecified [1].

This example separates two retrieval goals. Article 27(2) is the annotated primary passage. A search that finds it has identified the relevant consequence, but the answer model still needs Article 23(1) to establish whether the notice was late. Even with both provisions available, the model must recognize which facts the customer has left out.

| Evidence in the prompt for this example | Primary passage found | Complete set found | What the answer model can establish |
| --- | :---: | :---: | --- |
| Article 23(1) alone | No | No | Whether the deadline was missed |
| Article 27(2) alone | Yes | No | Which consequences matter to the decision |
| Both provisions | Yes | Yes | How the deadline and the missing facts interact |

The study asks three questions.

1. **RQ1.** How do primary passage retrieval, answer-model choice and question type relate to baseline accuracy?
2. **RQ2.** How do graph expansion, branch routing and evidence reranking change the evidence available, answer accuracy and prompt length?
3. **RQ3.** Can a model with lower baseline accuracy close the gap through better retrieval, and what does the complete set of model calls cost?

We compare the same 200 questions within each corpus. The systems use different amounts of context and computation. The additional tables in this report show the intermediate choices behind each configuration.

## 2. Research context

Retrieval-augmented generation [9] gives a model access to external evidence. Insurance question answering [10] adds a practical complication. The clause that names a benefit may rely on a definition, an exclusion and a separate table of values. This combination also appears in work on reasoning over tables and prose [11].

LegalBench-RAG evaluates retrieval of specific legal material [2]. NitiBench’s NitiLink adds referenced sections after retrieval [3], while StrucChunk incorporates cross-references before embedding [4]. Here the searchable item remains a prose passage. Once a passage ranks highly, reviewed links determine which other source items accompany it. Research on complementary evidence, sufficient context and evidence coverage [5, 6, 12] motivates scoring the whole collection separately from the answer.

The two System 1 decisions act at different points. A **router** chooses a search scope before retrieval, an application of metadata filtering [7]. A **selector** ranks groups of retrieved evidence before generation. Both score predefined choices [8]. Work on classification, reranking and legal inference [13–16] motivates evaluating these decisions in context. Following the system-level concern with latency in [17], we count the time and cost of additional calls alongside the final answer call.

Citation numbers follow the arXiv version. The [bibliography](references.md) maps each number to the IEEE-style version.

## 3. Corpora, benchmark and evaluation

### 3.1 Operational knowledge graphs

The Persian corpus contains regulations from the Central Insurance of Iran. The English corpus contains policy wordings from Etiqa Insurance Singapore. Both cover cargo, fire, health, liability, life, money, motor, personal accident and travel. Each corpus has its own graph and search index.

| Graph component | Persian | English | Combined |
| --- | ---: | ---: | ---: |
| Distinct insurance branches | 9 | 9 | **9** |
| Documents | 20 | 67 | 87 |
| Headings | 69 | 300 | 369 |
| Prose passages | 492 | 3,546 | 4,038 |
| Structured tables | 53 | 259 | 312 |
| Semantic entities | 742 | 3,431 | 4,173 |
| **Nodes** | **1,385** | **7,612** | **8,997** |
| **Relationships** | **3,532** | **20,122** | **23,654** |

Both corpora cover the **same nine insurance branches**. The combined column counts each branch category once. The node totals include each graph’s own nine branch nodes, along with its documents, headings, passages, tables and entities.

We segmented articles and policy clauses at their source boundaries, preserving identifiers, hierarchy and original text. Schema-constrained extraction with Gemini 3.8 Flash proposed entities and legal relationships. Review checked the source spans, the direction of each relationship and qualifying conditions. Table review connected a table to its governing provision while retaining headers, cell structure and units.

Neo4j stores the graph. PostgreSQL with pgvector indexes the 4,038 prose passages for dense retrieval. Graph traversal brings the 312 structured tables into context through reviewed links. This design makes the quality of clause-to-table links especially important for numerical questions.

### 3.2 Benchmark design

Each corpus contributes 50 questions to each of four groups. The groups cross AI-written and human-written authorship with choice and open-answer formats. Questions, reference answers and acceptable evidence sets were checked against the sources. The two corpora contain independently grounded questions.

| Format | Task | What earns credit |
| --- | --- | --- |
| F1 | Basic coverage | Correct binary judgment |
| F2 | Exclusion or exception | Correct judgment about applicability |
| F3 | Coverage status | Correct label among five alternatives |
| F4 | Proposed amount or limit | Correct verification of the proposed value |
| F5 | Calculate an amount | Correct amount, units and required reasoning |
| F6 | Find a benefit or percentage | Correct value with governing qualifications |
| F7 | Explain a disputed decision | Application of the relevant rule and exceptions to the stated facts |

F1–F4 are choice questions. F5–F7 require open answers. In F3, the labels distinguish unconditional coverage, conditional coverage, exclusion, dependence on missing contract terms and insufficient incident information. The [answer instructions](prompts/answering.md) specify precedence when more than one fact is missing.

### 3.3 Scoring

- **Primary Passage Recall (PPR)** counts questions whose final context contains the annotated primary passage. **PPR@k** checks the first *k* ranked passages before expansion.
- **Complete Evidence Recall (CER)** counts questions whose final context contains every item in at least one acceptable evidence set. If two alternative sets are valid, recovering either suffices. This follows the complete-set approach in FEVER and Dhārā Bench [18, 19].
- **Answer Accuracy (Acc.)** counts full-credit answers. Choice responses are checked against the reference label. Open answers are assessed against the reference and a question-specific rubric. Partial answers, errors and abstentions receive zero.
- **Mean reciprocal rank (MRR)** averages the reciprocal of the primary passage’s rank, assigning zero to a miss.

Each corpus-level percentage point corresponds to two questions. Within a 50-question authorship and format group, one answer changes accuracy by two percentage points.

## 4. Retrieval pipelines

![P1 retrieves ten standalone passages. P2 expands five seeds. P3 adds a confidence gate. P4 expands ten routed seeds and retains four units.](figures/pipeline-paths.svg)

### 4.1 Baseline RAG (P1) and shared retrieval steps

**Query preparation.** Persian letter variants and half-spaces complicate matching [20]. We normalized the search text with Hazm [21] and retained the original English wording. We also tested query rewriting and formalization [22–24]. On Persian dense retrieval, GPT-6 Luna raised PPR@5 from 71.0% to 73.0% and added an estimated 4.791 seconds. DadmaTools V2 yielded 69.5%. On English dense retrieval, Luna moved PPR@5 from 56.5% to 57.0% and left PPR@10 unchanged. All four final pipelines omit rewriting. [Query experiment](results/query-variants.csv) · [Rewrite messages](prompts/rewrite.json)

**Candidate ranking.** We used BAAI/bge-m3 for Persian, informed by the cheRAGh benchmark [25], and text-embedding-3-small for English. Cosine similarity and BM25 produce separate lists. Reciprocal rank fusion [26] adds `1 / (k + rank)` for each list containing a passage. The [sweep from 10 to 100](results/fusion.csv) selected *k* = 10 by MRR in both corpora. Persian dense search alone had slightly higher PPR@10 than fusion before reranking.

BAAI/bge-reranker-v2-m3 reranks up to 25 fused candidates. P1 sends the ten highest-ranked passages to the answer model.

| Ranking stage | FA PPR@5 | FA PPR@10 | FA MRR | EN PPR@5 | EN PPR@10 | EN MRR |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Dense | 71.0% | 83.0% | .516 | 56.5% | 66.5% | .430 |
| BM25 | 50.5% | 62.0% | .383 | 42.0% | 50.5% | .333 |
| Fusion | 70.5% | 82.0% | .529 | 59.0% | 70.5% | .461 |
| Fusion and cross-encoder | 79.5% | 88.5% | .562 | 65.5% | 75.0% | .463 |

### 4.2 Evidence-Expanded RAG (P2)

P2 expands the five highest-ranked passages from full-corpus search. Each seed and its linked material form one evidence unit. The traversal has specific stopping rules.

1. Collect nested prose through `CONTAINS` and follow `CONTINUES_WITH` in either direction. Track visited IDs to prevent cycles.
2. Include each immediate prose parent. Stop at that parent to avoid bringing unrelated siblings into the context.
3. Follow one hop in either direction along `EXCLUDES`, `EXCEPTION_TO`, `REQUIRES_CONDITION`, `LIMITS`, `DEFINES`, `REFERENCES`, `AMENDS`, `MODIFIES`, `COVERS`, `APPLIES_TO`, `REQUIRES`, `EXEMPTS` and `PROHIBITS`. A provision reached this way ends that policy-link traversal.
4. Resolve mentioned entities through definitions and include reviewed table links. Combine the results by source ID, placing the seeds first.

**Why the cutoff matters.** With five standalone passages, PPR was 79.5% in Persian and 65.5% in English. Expanding those five raised the figures to 86.0% and 68.5%. P1 starts with ten passages, so P2 still trails P1 on primary passage recovery. The answer model gains access to complementary provisions even when the primary passage drops out.

### 4.3 Branch-Routed RAG (P3)

P3 selects a search scope before running the P2 procedure. We evaluated [five System 1 models](results/routers.csv) on both corpora. Standalone accuracy measures the branch label on all 200 questions. Accepted accuracy measures only predictions meeting the gate. A router can perform well on the latter by deferring difficult questions.

| Selected router | Correct overall | Accepted at ≥ 0.95 | Correct among accepted | Full-corpus searches |
| --- | ---: | ---: | ---: | ---: |
| Persian · Gemini Decision 1 | 191/200 | 175 | 173/175 | 25 |
| English · SubQ Snap 1.2 | 174/200 | 149 | 140/149 | 51 |

The Persian model with the highest standalone score, pplx-decider-v1.3, answered 192 correctly but accepted only 156 predictions. With Luna handling uncertain cases, Gemini tied for the best combined Persian accuracy while requiring the fewest second calls. SubQ did the same in English. We then compared a second prediction with searching all branches.

| Low-confidence action at 0.95 | FA PPR@5 | FA PPR@10 | EN PPR@5 | EN PPR@10 |
| --- | ---: | ---: | ---: | ---: |
| Ask Luna for a branch | 84.5% | 90.5% | 63.0% | 72.0% |
| Search the full corpus | 87.0% | 93.0% | 67.0% | 76.0% |

These are seed rankings before expansion. Full-corpus fallback kept the reference branch available on 198 Persian and 191 English questions. A confident routing error can still remove the relevant passage before ranking. [Threshold and fallback comparisons](results/routing.csv) · [Router requests](prompts/routing.md)

### 4.4 Branch-Routed RAG with Evidence Reranking (P4)

P4 uses the P3 gate, then expands ten ranked seeds independently. The selector evaluates each group as an intact unit, related to joint evidence retrieval [27]. A single SubQ Snap 1.2 Choice request presents all ten units. The model chooses which is most useful. We sort the resulting choice probabilities, break ties by original rank and retain four units. Shared nodes remain visible during selection and appear once in the final prompt.

![Retaining a fifth unit instead of four adds 0.5 percentage points of complete evidence recall in each corpus while increasing prompt length.](figures/retention.svg)

| Candidate pool → retained | FA PPR | FA CER | FA length | EN PPR | EN CER | EN length |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| P3 original five | 92.5% | 88.0% | 100% | 72.0% | 65.0% | 100% |
| 5 → 4 | 92.5% | 88.0% | 92.1% | 71.0% | 64.0% | 84.0% |
| 10 → 5 | 95.0% | 90.5% | 105.5% | 76.5% | 69.0% | 93.3% |
| **10 → 4** | **95.0%** | **90.0%** | **95.3%** | **76.5%** | **68.5%** | **76.0%** |
| 10 → 3 | 94.5% | 89.5% | 77.7% | 74.0% | 65.0% | 59.9% |

Length uses characters relative to P3, averaging 23,212 characters in Persian and 54,962 in English. Moving from five to four retained units in the ten-candidate pool preserved PPR and lost one complete evidence set per corpus. Going down to three cost seven more complete sets in English. The [full cutoff comparison](results/retention.csv) reuses one ranking per candidate pool. Only the selected P4 configuration went through the final four-way answer comparison. [Evidence-selection request](prompts/selection.md)

## 5. Results

The answer models returned JSON containing an answer, citations, justification and an abstention flag. We used temperature 0 and a maximum output length of 4,096 tokens. All 2,400 baseline responses passed JSON parsing. The same held for the 800 responses per pipeline across the models carried forward. Parsing checks assess format only.

### 5.1 RQ1 · Baseline answer accuracy by model and question type

| P1 answer model | FA overall | FA choice | FA open | EN overall | EN choice | EN open |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| GPT-6.1 Sol | **70.5%** | 87% | 54% | 62.5% | 74% | 51% |
| Grok 4.7 | 66.0% | 82% | 50% | 63.0% | 70% | 56% |
| GPT-6.1 Terra | 66.0% | 79% | 53% | 62.5% | 70% | 55% |
| GPT-6 Luna | 65.0% | 79% | 51% | 61.0% | 69% | 53% |
| GLM-5.3 Flash | 64.0% | 75% | 53% | **63.5%** | 72% | 55% |
| DeepSeek V4 Flash | 60.5% | 73% | 48% | 62.0% | 74% | 50% |

Persian overall accuracy spanned ten percentage points across models. English accuracy spanned 2.5 points. We carried forward the overall leader in each corpus and DeepSeek V4 Flash, which had the lowest open-answer accuracy in both. The English overall leader differed from the open-answer leader. [Full baseline results](results/baseline.csv)

The baseline retriever also performed differently by authorship. PPR@10 reached 93% on AI-written and 84% on human-written Persian questions. In English the corresponding figures were 83% and 67%. On English open answers GLM scored 80% on AI-written questions and 30% on human-written questions. The difference in question wording is one possible explanation. These groups also differ in content and difficulty.

### 5.2 RQ2 · Effects of expansion, routing and reranking

![Complete Evidence Recall across the four pipelines for Persian and English](figures/complete-evidence.svg)

Each row below represents 200 questions. PPR and CER describe the evidence shared by both answer models. Accuracy depends on the model receiving it.

| Corpus | Pipeline | PPR | CER | Sol (FA) or GLM (EN) Acc. | DeepSeek Acc. |
| --- | --- | ---: | ---: | ---: | ---: |
| Persian | P1 | 88.5% | 53.0% | 70.5% | 60.5% |
| Persian | P2 | 86.0% | 81.5% | 87.5% | 78.5% |
| Persian | P3 | 92.5% | 88.0% | 93.0% | 80.0% |
| Persian | P4 | 95.0% | 90.0% | 93.0% | 84.0% |
| English | P1 | 75.0% | 32.5% | 63.5% | 62.0% |
| English | P2 | 68.5% | 60.5% | 83.0% | 80.0% |
| English | P3 | 72.0% | 65.0% | 83.5% | 83.0% |
| English | P4 | 76.5% | 68.5% | 89.5% | 88.0% |

**Expansion.** From P1 to P2, the net number of questions with complete evidence rose by 57 in Persian and 56 in English. Primary passage hits fell by five and thirteen. All four model and corpus pairs gained at least 17 percentage points in accuracy. The largest changes occurred on human-written open answers.

![Accuracy across four question groups. From P1 to P2, human-written open-answer accuracy rises from 40% to 78% for Persian Sol and from 30% to 82% for English GLM.](figures/answer-accuracy.svg)

| Human-written open answers | P1 | P2 | P3 | P4 | P1 to P2 gain |
| --- | ---: | ---: | ---: | ---: | ---: |
| Persian · Sol | 20/50 | 39/50 | 43/50 | 42/50 | +38 pp |
| Persian · DeepSeek | 18/50 | 35/50 | 38/50 | 39/50 | +34 pp |
| English · GLM | 15/50 | 41/50 | 40/50 | 43/50 | +52 pp |
| English · DeepSeek | 14/50 | 36/50 | 37/50 | 41/50 | +44 pp |

Averaging these gains across answer models gives 36 percentage points in Persian and 48 in English. The aggregate gains conceal some regressions. On AI-written Persian choice questions, DeepSeek fell from 42 to 41 correct answers after expansion. [All 64 subgroup results](results/subgroups.csv)

**Routing.** P3 recovered 13 more complete sets in Persian and nine more in English than P2, while supplying fewer unique nodes per question. Sol gained 11 correct Persian answers. GLM gained one correct English answer. This difference illustrates why retrieval and answer scores need separate reporting.

**Reranking.** P4 reduced the mean number of unique nodes from 11.07 to 9.66 in Persian and 19.05 to 15.28 in English. GLM gained 12 correct answers overall. Seven of those net gains came from human-written choice questions, where the count rose from 38 to 45. Sol stayed at 186 correct Persian answers overall. Its gain of one AI-written open answer offset a loss of one human-written open answer.

English P4 supplied a complete annotated evidence set for 137 questions, while GLM earned full credit on 179. At least 42 full-credit answers therefore occurred without a complete annotated set. The aggregate counts cannot distinguish alternative sufficient passages, model knowledge or a correct choice made with incomplete support. Answer accuracy alone cannot establish grounding.

### 5.3 RQ3 · Can better retrieval compensate for lower baseline accuracy?

The comparison pairs DeepSeek on P4 with the baseline leader on P2 in each corpus. The answer model and retrieval configuration both change. The comparison measures the systems a reader might choose between.

![Compared with P2 Sol, P4 DeepSeek loses 3.5 accuracy points in Persian and costs 88.1% less. Compared with P2 GLM, it gains 5 points in English and costs 9.2% more. Estimated model-call time falls in both corpora.](figures/p2-vs-p4.svg)

| Corpus and system | Choice /100 | Open /100 | Overall /200 | USD per 1,000 | Estimated seconds per question |
| --- | ---: | ---: | ---: | ---: | ---: |
| Persian · P2 Sol | 91 | 84 | 175 | $26.809 | 8.156 |
| Persian · P4 DeepSeek | 87 | 81 | 168 | $3.192 | 4.868 |
| English · P2 GLM | 83 | 83 | 166 | $3.786 | 4.785 |
| English · P4 DeepSeek | 94 | 82 | 176 | $4.133 | 4.417 |

In Persian, DeepSeek finished seven answers behind Sol while reducing model-call cost by 88.1% and estimated time by 40.3%. In English, DeepSeek finished ten answers ahead at 9.2% higher cost and 7.7% lower estimated time. The English advantage came from eleven additional correct choices, offset by one fewer correct open answer. A workload dominated by open questions would give a different reason to choose between these systems.

### 5.4 Model-call cost and latency

![P3 has the lowest cost among the graph-based pipelines. P4 costs more and raises English GLM accuracy by six points while Persian Sol stays at 93%.](figures/cost-accuracy.svg)

The next table holds the answer model fixed within each corpus. Token counts are rounded means for the final answering request. Cost includes the router and selector where applicable.

| Corpus and model | Pipeline | Input tokens | Before answering (s) | Answer (s) | Combined (s) | USD per 1,000 |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Persian · Sol | P1 | 3,880 | 0.000 | 7.750 | 7.750 | $10.399 |
| Persian · Sol | P2 | 12,255 | 0.000 | 8.156 | 8.156 | $26.809 |
| Persian · Sol | P3 | 10,192 | 0.487 | 8.084 | 8.571 | $22.863 |
| Persian · Sol | P4 | 9,930 | 1.752 | 7.947 | 9.699 | $23.881 |
| English · GLM | P1 | 4,866 | 0.000 | 4.074 | 4.074 | $0.905 |
| English · GLM | P2 | 24,069 | 0.000 | 4.785 | 4.785 | $3.786 |
| English · GLM | P3 | 17,166 | 0.353 | 4.533 | 4.886 | $2.780 |
| English · GLM | P4 | 13,305 | 1.463 | 4.152 | 5.615 | $3.972 |

![DeepSeek V4 Flash across P1–P4. P3 has the lowest graph-based model-call cost in both corpora. P4 reaches 84% accuracy in Persian and 88% in English, with routing and selection adding 1.752 and 1.463 seconds respectively.](figures/deepseek-model-calls.svg)

With DeepSeek V4 Flash, P4 gained four percentage points over P3 in Persian and five in English. Answer generation was faster in both corpora, but the additional selection call increased estimated model-call time by 0.729 seconds in Persian and 0.955 seconds in English.

P3 had the lowest model-call cost among the graph-based pipelines for every model and corpus pair. P4 reduced the length of the final prompt but paid for a separate ranking request over ten expanded units. Token caching also mattered. In Persian, DeepSeek’s P4 answering call cost more than P3’s despite a shorter prompt because fewer tokens received cache discounts.

**Timing method.** P3 adds the mean branch-call time. P4 also adds the median selection time, 1.265 seconds in Persian and 1.110 in English. The selection timer included rate-limit waits and retries, which inflated the mean. Adding stage summaries to estimated answering time produces an estimate of model-call time. Normalization, embedding, local search, cross-encoder ranking and graph traversal are outside that estimate. A zero in the first two pipelines means there is no routing or selection call.

**Cost method.** Estimates use the recorded rates, token counts and applicable cache discounts for the evaluated calls. They exclude graph construction, review, hosting and maintenance. [All model-call estimates](results/model-calls.csv)

## 6. Interpretation and limitations

- **Evidence budget.** P2 changes the seed count and adds graph evidence. P4 changes the candidate pool and retention rule. A fixed-pool comparison at matched prompt lengths would help isolate each change.
- **Routing errors.** Some questions describe a benefit shared by several product families. Searching the wrong branch can hide the relevant provision. The 0.95 threshold was selected on this benchmark and needs evaluation on new documents.
- **Ranking stability.** Choice probabilities describe competition among the displayed units. They do not measure each unit’s independent sufficiency. Candidate order and overlap may affect the ranking.
- **Generalization.** The corpora differ in jurisdiction, document type, scope and embedding model. The selected answer models also differ. Between-corpus differences cannot be attributed to language alone.
- **Evaluation.** The benchmark informed model and pipeline selection. Results are descriptive, with no independent held-out replication. Open-answer grading depends on question-specific judgments. Inter-grader agreement remains unmeasured.

## 7. Conclusion

In both corpora, expansion delivered the largest gain in answer accuracy even as the primary passage appeared less often. Routing preserved more complete evidence at lower model-call cost than expansion alone. The value of the final selection call depended on the system. Persian Sol achieved 93% with either P3 or P4, making P3 the less expensive route to that score. English GLM gained six percentage points with P4 at an additional $1.192 per thousand questions. Reporting evidence completeness, accuracy and cost together makes those choices visible.

[References](references.md) · [Results and measurement definitions](results/README.md) · [Prompt templates](prompts/README.md)
