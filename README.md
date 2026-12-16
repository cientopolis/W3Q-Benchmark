# W3Q-Benchmark Results

W3Q-Benchmark evaluates text-to-SPARQL over real-estate data from the Province of Buenos Aires, Argentina. It contains 100 questions, reference queries, and gold answers. 

This README explains how to interpret the evaluation outputs. Each question is identified by an ID such as `Q001`; use that ID to connect its generated query, validation record, GraphDB response, and comparison with the gold answer.

## Benchmark files and result files

The benchmark questions were originally written in Spanish. `benchmark_metadata.json` contains those questions and maps each one to its reference query. `benchmark_metadata_en.json` provides English translations for accessibility; the translated questions are not used as evaluation inputs. The reference query files are in `queries/`, and their gold answers are in the root `answers/` directory.

The benchmark also defines shared interpretation rules in `premisas_metodologicas.md` (original Spanish). `methodological_premises.md` is the English translation, provided for accessibility and not currently used as the evaluation source.

The queries were executed in GraphDB with OWL2-RL reasoning enabled and the GeoSPARQL plugin installed. The RDF graphs supplied with the benchmark were loaded into that GraphDB repository.

Each model has a directory under `results/`. Within a model directory:

- `queries/<Q>.rq` contains the query generated for that question.
- `metrics/<Q>.json` records generation and local validation, including the status `VALID`, `INVALID`, or `ERROR`.
- `answers/<Q>.json` contains the GraphDB response and its execution `category` (`ok`, `empty`, `syntax_error`, or `execution_error`), when available. It also includes `generation_status` where supplied.
- `evaluation.json` contains per-question evaluation results, a `summary` of final statuses, and a `pipeline_summary` grouped by stage.

In short, compare `results/<model>/answers/<Q>.json` with the gold answer in the root `answers/<Q>.json`. Use the same question ID to inspect the generated query and validation record.


## Final status for each question

Each question appears in exactly one final status in `summary`:

| Status | Meaning |
| --- | --- |
| `GENERATION_ERROR` | Generation failure. For example, a model process may stop after an HTTP 500 response from Ollama. An error message may suggest a cause, but does not confirm it. |
| `INVALID_QUERY` | The query failed local validation, and GraphDB returned no rows to compare with the gold answer. If GraphDB does return rows despite the validation failure, they are compared with the gold answer. |
| `EXEC_ERROR` | GraphDB report a syntax or execution error. |
| `NO_RESULT` | A query that ran without error but returned zero rows. |
| `WRONG_RESULT` | The query returned rows, but they did not fully match the gold answer. |
| `OK` | The result matched the gold answer exactly on the first generation attempt. |
| `OK_AFTER_RETRY` | The result matched the gold answer exactly after more than one generation attempt. |

## Reading `pipeline_summary`

The per-question fields report separate outcomes at different stages:

- `metrics/<Q>.json:status` (also copied to `generation_status` in answer files) is the local status: `VALID`, `INVALID`, or `ERROR`.
- `answers/<Q>.json:category` is the GraphDB execution outcome: `ok`, `empty`, `syntax_error`, or `execution_error`.

The summary counters mean:

- `questions_with_nonempty_gold`: questions included in evaluation. Questions with empty gold answers are excluded from the average.
- `invalid_generations`: generated queries whose local status is `INVALID`.
- `invalid_queries_without_nonempty_result`: locally invalid queries with no rows to compare, including empty results, execution errors, or missing responses.
- `invalid_queries_with_nonempty_result`: locally invalid queries whose non-empty results were compared with the gold answer.
- `generation_errors`: questions where generation failed before validation.
- `validated_queries`: queries that passed local validation and were eligible for execution.
- `validated_query_outcomes`: outcomes for locally valid queries, broken down into execution errors, empty results, wrong results, correct results, or missing responses.
- `invalid_query_nonempty_outcomes`: non-empty results from locally invalid queries, broken down into exact matches and incorrect or partial results.

For each model, these counters should add up to the number of questions with non-empty gold answers:

`invalid_queries_without_nonempty_result` + `invalid_queries_with_nonempty_result` + `generation_errors` + `validated_queries`

`validated_query_outcomes` describes only locally valid queries. `summary` is the mutually exclusive final-status count; `pipeline_summary` is a stage-by-stage view, so its counters should not be added to `summary`.

## License

This benchmark is licensed under the Creative Commons
Attribution 4.0 International License (CC BY 4.0).

https://creativecommons.org/licenses/by/4.0/