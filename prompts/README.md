# Prompt and request guide

[Extended report](../report.md) · [Result tables](../results/README.md)

The answer models receive English instructions for both corpora. The question stays in its original language, and the system requests free-text fields in that language. The branch router and evidence selector receive typed Choice requests. Each JSON file contains a template with runtime fields in braces.

| Stage | When used | Messages and request bodies |
| --- | --- | --- |
| Choose search scope | P3 and P4 | [Branch definitions](routing.md) · [Persian](routing-fa.json) · [English](routing-en.json) |
| Select expanded evidence | P4 | [Unit layout and ranking rule](selection.md) · [Joint request](selection.json) |
| Generate the answer | P1–P4 | [System message, task instructions and both user templates](answering.md) |
| Ask a second classifier | Fallback experiment only | [Digit mapping](fallback.md) · [Chat messages](fallback.json) |
| Formalize the question | Query rewriting experiment only | [GPT-6 Luna messages](rewrite.json) |

## Assemble a request

1. Use the original English question or the Hazm-normalized Persian question as `{canonical_question}`. The question contains no reference answer or annotated evidence IDs.
2. In P3 and P4, submit the question to the corresponding router. Accept the predicted branch at confidence ≥ 0.95. Otherwise search all branches within that corpus.
3. In P4, replace `{question_and_ten_complete_evidence_unit_blocks}` with the question and all ten units. Keep repeated nodes across candidates while ranking. Deduplicate by source ID after selecting four units.
4. Choose the task instruction from the benchmark format, append it to the base system message after two newlines and construct the user message with the retrieved context. Preserve the literal JSON examples inside the instructions. Only the runtime fields are substitutions.
5. The answering runs used temperature 0 and a maximum of 4,096 output tokens. Citation numbers refer to the displayed excerpt order.

| Format | Required judgment | Instruction |
| --- | --- | --- |
| F1 | Basic coverage | `bool` |
| F2 | Exclusion or exception | `bool` |
| F3 | One of five coverage statuses | `choice_status` |
| F4 | Proposed amount or limit | `bool` |
| F5 | Calculation with units | `open_amount` |
| F6 | Value and qualifications | `open_value` |
| F7 | Disputed decision | `open_dispute` |

For F3, missing incident facts and missing contract terms are possible answers. Missing governing evidence calls for abstention. This distinction separates an incomplete scenario from a retrieval failure.

## Separate experiments

The final pipelines retain the original wording. The rewrite comparison used the original text as `{original_question}`. After an invalid response, the retry added the following sentence to the system message with one leading space.

> Return the entire rewritten question as plain text and copy each numeral verbatim.

The fallback experiment used the same nine definitions for GPT-6 Luna and Claude Haiku 5.5. The selected routing policy uses full-corpus search below the threshold and makes no second classification call.

## Verification

The answer-message builders reproduced the saved prompt hashes for all 400 inputs in each of the four pipelines. The displayed templates replace the per-question text and retrieved evidence with field names. The check covers message construction. It does not validate scoring or guarantee identical outputs from a new model run.
