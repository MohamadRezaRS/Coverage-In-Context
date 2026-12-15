# Evidence reranking · P4

## P4 evidence-selection request

For each query, build ten evidence units independently. Each contains one seed and its complete expansion. The `state` begins with `Question:\n{canonical_question}\n\n`, followed by ten blocks separated by two newlines. Each block begins:

```text
=== Evidence Unit {unit_number} (seed: {seed_id}, nodes: {node_count}) ===

[{node_id}]
{complete_source_text_or_serialized_table}
```

Within each unit, all node blocks are separated by two newlines. Units can overlap; overlap is retained in the selection request and removed when forming the answerer context. The exact typed request is:

```json
{
  "model": "subq-snap-1.2",
  "state": "{question_and_ten_complete_evidence_unit_blocks}",
  "questions": {
    "best_unit": {
      "type": "choice",
      "instructions": "You are selecting the single most essential legal evidence unit for answering the user's question. Evaluate each numbered evidence unit's relevance, legal applicability, and completeness for answering the question.",
      "criteria": {
        "unit_1": "Evidence Unit 1 is the most essential unit for answering the question.",
        "unit_2": "Evidence Unit 2 is the most essential unit for answering the question.",
        "unit_3": "Evidence Unit 3 is the most essential unit for answering the question.",
        "unit_4": "Evidence Unit 4 is the most essential unit for answering the question.",
        "unit_5": "Evidence Unit 5 is the most essential unit for answering the question.",
        "unit_6": "Evidence Unit 6 is the most essential unit for answering the question.",
        "unit_7": "Evidence Unit 7 is the most essential unit for answering the question.",
        "unit_8": "Evidence Unit 8 is the most essential unit for answering the question.",
        "unit_9": "Evidence Unit 9 is the most essential unit for answering the question.",
        "unit_10": "Evidence Unit 10 is the most essential unit for answering the question."
      }
    }
  }
}
```

P4 submits one joint Choice request per question. The ten returned probabilities are sorted in descending order, with original unit order used to resolve ties. The four highest-ranked expanded units form the answerer context after duplicate source nodes are removed.
