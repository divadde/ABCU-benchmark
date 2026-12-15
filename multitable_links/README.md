# Multi-Table Link Prediction

Can an equality join on **one column from each of two tables** connect records about the same entity? For example, `financial` contains a direct link from `account.district_id` to `district.A1`. The pair `account.district_id` and `client.district_id` also links records by district, even though neither column is the district table's primary key.

| Database | Tables | Columns | Labeled pairs | R1 positives | R2 positives |
| --- | ---: | ---: | ---: | ---: | ---: |
| Mutagenesis | 3 | 14 | 49 | 3 | 3 |
| Financial | 8 | 54 | 330 | 8 | 15 |
| IMDb | 7 | 21 | 83 | 6 | 10 |
| Carcinogenesis | 6 | 23 | 192 | 13 | 47 |
| **Total** | **24** | **112** | **654** | **30** | **75** |

## Using the benchmark

- [inputs.json](inputs.json) maps each database, table and column to its sample values as strings. Each column has 20 values, except for the 12-row `sbond_3` table. Samples come from the frozen retrieval inputs. Treat them as column samples without assuming row alignment.
- [pairs.csv](pairs.csv) lists the 654 pairs for classification. Each row gives the database and two `table.column` identifiers. The order of the endpoints is immaterial. For open retrieval, start from the schemas in `inputs.json` and hold out the pair list.
- [labels.csv](labels.csv) adds the reference category and sampling origin to each pair. [links_gold.json](links_gold.json) lists the positives by database. Keep both files and the [DDL snapshot](ctu_ddl_snapshot.json) out of model inputs.

**R1** measures recovery of the 30 declared foreign keys. In `links_gold.json`, `direct_relations` lists each foreign key first and its referenced column second. **R2** includes all R1 links plus the 45 additional `semantic_links`. Count a direct link only once.

| Category | Pairs | Interpretation |
| --- | ---: | --- |
| `direct_relation` | 30 | One column references the other table's key. |
| `shared_domain` | 45 | Both columns refer to the same entity domain. |
| `needs_other_columns` | 3 | The join requires another column, such as a bank identifier alongside an account number. |
| `incompatible` | 576 | Equality does not establish an entity link. |

For a fixed-pair evaluation, compute precision, recall and F1 on the 654 pairs and specify R1 or R2. For open retrieval, report coverage of the known positives. **Unlabeled pairs are unknown.** Review any newly retrieved pairs before counting them as false positives.

## How we built the reference

We verified the 30 direct relations against the foreign-key constraints in the [CTU Relational Learning Repository](https://relational.fel.cvut.cz/). We then selected 242 candidates from the initial retrieval stage and a stratified sample of 160 pairs below the similarity threshold of 0.60, with 40 pairs sampled per database.

Two LLMs produced preliminary annotations using the same guidelines. The three cases in which they disagreed underwent further evaluation.

We then added 252 previously unseen pairs from three retrieval variants. Each variant combined sample values with column names, draft descriptions or verified descriptions. All 252 pairs were classified as incompatible.

**Human data analysts conducted the final review of the annotations.** They verified that the 45 additional shared-domain links were semantically valid. Together with the 30 direct relations in R1, these links bring the R2 reference to 75 known positives.

## Source tables

[CTU source tables on Google Drive](https://drive.google.com/drive/folders/1eHO_mzyRP64ClDaicDvLZJbtlzVqvm_C?hl=it) (24 CSV files, access by request)

For full-table statistics, open the database folder and select `<table>.csv`. The folders for `mutagenesis`, `financial`, `imdb` and `carcinogenesis` are `mutagen`, `financial`, `IMDb_ijs` and `Carcinogenesis`, respectively. [sources.json](sources.json) records the CTU database names, row counts and SHA-256 hashes of the CSV files used in the experiments.

The archived tables differ in places from the CTU schema. In Financial, the local district key is `A1` (DDL name `district_id`) and `client` uses `birth_number` in place of separate gender and birth-date fields. The Mutagenesis `atom` and `bond` extracts each have 1,000 rows. A fresh export can therefore produce different overlap statistics.
