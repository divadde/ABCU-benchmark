# Column Disambiguation — v1.1 hard

Given a masked column, propose a clear name and explain what its values mean in the context of the table. The evaluation set contains **64 targets in 35 Snowflake tables** across 12 domains.

For example, `IP_CORE.column_1` (item `sf-09a65c59`) contains codes for first-level administrative subdivisions. A useful answer explains that a code such as `NY` identifies a region within a country and distinguishes the code from the full region name in `REGION`. The reference name is `region_subdivision_code`, with `region_code` among its aliases.

## Using the benchmark

1. Read [inputs.jsonl](inputs.jsonl), one JSON object per line. Keep `item_id` for alignment and pass only `task_input` to the model. It includes the masked name, data type, table name, sibling columns and 20 sample rows. The sample can show fewer columns than the schema.
2. Collect a name and a short explanation for each target. Keep the two outputs separate.
3. Join predictions to [gold.jsonl](gold.jsonl) by `item_id`. Compare the name with `gt.clear_name` and `gt.aliases`, and the explanation with `gt.explanation`. Report naming and explanation quality separately. Several items can come from the same table.

## Source tables

[Snowflake source tables on Google Drive](https://drive.google.com/drive/folders/1cglln0RnzwuEbh2Oy7FKh_Z6airowEDr?hl=it) (35 CSV files, access by request)

Look up `task_input.table_name` in the [table index](table_index.csv). The `drive_path` column gives the path to `data.csv` relative to the linked folder. Seven extracts are truncated, as indicated by `truncated`. [sources.json](sources.json) lists the Snowflake database, schema and table for each extract.

The CSV headers contain the original names. For the masked task, use [inputs.jsonl](inputs.jsonl) directly. If you also profile a source table, mask all target headers before exposing the table to the model.

## Construction and provenance

The [selection policy](policy.json) specifies ambiguity thresholds, sampling quotas and exclusions. Of 1,538 candidates in the source report, the final set contains 18 abbreviations and 46 generic, ambiguous names. The policy's target of 500 was a sampling goal. A human reviewer approved or edited each retained reference.

For the hard task, each selected column received a table-specific placeholder such as `column_1`. All selected names in a table were replaced together, including in sibling lists and sample-row keys.

## Contamination screening with Luna

To check whether prior knowledge of the source tables could influence the results, we asked Luna (`gpt-5.6-luna`) to list each table's column names using only the source and table identifiers. We compared its predictions with the actual schema. Each target inherited its table's probe result. A `clean` result means the probe detected no sign of prior familiarity with that schema. It cannot rule out prior exposure to the data.

Of the 64 targets in v1.1 hard, 53 were marked `clean`, 3 were flagged as `suspect`, and 8 were marked `unprobed` because the probe yielded no usable result.

For a **clean-only evaluation**, keep only records where `meta.probe_by_model.luna` is `clean` in [gold.jsonl](gold.jsonl). Match their `item_id` values to [inputs.jsonl](inputs.jsonl). This selects **53 targets across 30 tables**.
