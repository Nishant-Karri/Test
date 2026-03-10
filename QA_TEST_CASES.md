# QA Test Cases — nishant-test-nonprod-json-to-parquet

**Environment:** Non-Prod
**Date:** 2026-03-09
**Glue Job:** `nishant-test-nonprod-json-to-parquet`
**Last Run ID:** `jr_be493557ac9d66a901011c1cf1af61abb34e9e99f2100f93c09179ef628ad511`
**Script:** `s3://nishant-test-nonprod-glue-scripts/scripts/glue_json_to_parquet_v4.py`

---

## Summary

| Total | Passed | Failed |
|-------|--------|--------|
| 10    | 10     | 0      |

---

## Test Cases

### TC-01 — Glue Job Execution Status

| Field       | Detail |
|-------------|--------|
| **Objective** | Verify the Glue job completes without error |
| **Steps** | Start job via `aws glue start-job-run`, poll until terminal state |
| **Expected** | JobRunState = `SUCCEEDED` |
| **Actual** | JobRunState = `SUCCEEDED` |
| **Result** | ✅ PASS |

---

### TC-02 — Source Data Availability

| Field       | Detail |
|-------------|--------|
| **Objective** | Verify source JSON file exists in S3 before job execution |
| **Source Path** | `s3://nishant-test-nonprod-source-raw/raw/regression/sample_data_RT-01.json` |
| **Expected** | File present and non-empty |
| **Actual** | File present — 36.5 KiB |
| **Result** | ✅ PASS |

---

### TC-03 — Parquet Files Written to S3

| Field       | Detail |
|-------------|--------|
| **Objective** | Verify Parquet output files are written to the target S3 path |
| **Target Path** | `s3://nishant-test-nonprod-target-parquet/json_to_parquet/` |
| **Expected** | One or more `.snappy.parquet` files present |
| **Actual** | 40 part files present (20 per run × 2 runs), Snappy compression confirmed |
| **Result** | ✅ PASS |

---

### TC-04 — Parquet Table Row Count

| Field       | Detail |
|-------------|--------|
| **Objective** | Verify data is queryable from the Athena Parquet table |
| **Table** | `nishant_test_nonprod_db.json_to_parquet` |
| **Query** | `SELECT COUNT(*) FROM json_to_parquet` |
| **Expected** | Row count > 0 |
| **Actual** | 2,000 rows |
| **Result** | ✅ PASS |

---

### TC-05 — Iceberg Table Row Count

| Field       | Detail |
|-------------|--------|
| **Objective** | Verify data is populated in the Iceberg table |
| **Table** | `nishant_test_nonprod_db.json_to_parquet_iceberg` |
| **Query** | `SELECT COUNT(*) FROM json_to_parquet_iceberg` |
| **Expected** | Row count > 0 |
| **Actual** | 1,000 rows |
| **Result** | ✅ PASS |

---

### TC-06 — Null Check (id, name)

| Field       | Detail |
|-------------|--------|
| **Objective** | Verify no NULL values exist in required columns `id` and `name` |
| **Table** | `nishant_test_nonprod_db.json_to_parquet_iceberg` |
| **Query** | `SELECT COUNT(*) FROM json_to_parquet_iceberg WHERE id IS NULL OR name IS NULL` |
| **Expected** | 0 |
| **Actual** | 0 |
| **Result** | ✅ PASS |

---

### TC-07 — Duplicate Check (id)

| Field       | Detail |
|-------------|--------|
| **Objective** | Verify no duplicate `id` values in the Iceberg table |
| **Table** | `nishant_test_nonprod_db.json_to_parquet_iceberg` |
| **Query** | `SELECT id, COUNT(*) FROM json_to_parquet_iceberg GROUP BY id HAVING COUNT(*) > 1` |
| **Expected** | Empty result set |
| **Actual** | Empty result set — no duplicates |
| **Result** | ✅ PASS |

---

### TC-08 — Schema Validation

| Field       | Detail |
|-------------|--------|
| **Objective** | Verify both tables have the expected columns and data types |
| **Expected Schema** | `id VARCHAR`, `name VARCHAR` |
| **Parquet Table** | `id VARCHAR`, `name VARCHAR` ✅ |
| **Iceberg Table** | `id VARCHAR`, `name VARCHAR` ✅ |
| **Result** | ✅ PASS |

---

### TC-09 — Iceberg Metadata Integrity

| Field       | Detail |
|-------------|--------|
| **Objective** | Verify Iceberg metadata files (snapshot + manifest) are generated in the warehouse |
| **Warehouse Path** | `s3://nishant-test-nonprod-iceberg/json_to_parquet_iceberg/metadata/` |
| **Expected** | `metadata.json`, snapshot `.avro`, and manifest `.avro` files present |
| **Actual** | `00001-c84ce93c.metadata.json`, `snap-9076158952705182747-...avro`, `f1a16133-...m0.avro` all present |
| **Result** | ✅ PASS |

---

### TC-10 — Job Execution Time & Resource Usage

| Field       | Detail |
|-------------|--------|
| **Objective** | Verify the job completes within an acceptable time using expected DPU capacity |
| **Expected** | Execution time < 300 seconds, DPU = 2.0 |
| **Actual** | Execution time = 108 seconds, DPU = 2.0 |
| **Result** | ✅ PASS |

---

## Environment & Configuration

| Parameter | Value |
|-----------|-------|
| Athena Database | `nishant_test_nonprod_db` |
| Source S3 | `s3://nishant-test-nonprod-source-raw/raw/` |
| Target S3 (Parquet) | `s3://nishant-test-nonprod-target-parquet/json_to_parquet/` |
| Iceberg Warehouse | `s3://nishant-test-nonprod-iceberg/warehouse/` |
| Iceberg Data Path | `s3://nishant-test-nonprod-iceberg/json_to_parquet_iceberg/` |
| Glue Script S3 | `s3://nishant-test-nonprod-glue-scripts/scripts/glue_json_to_parquet_v4.py` |
| Datalake Format | Iceberg |
| Parquet Compression | Snappy |
| Job Bookmark | Enabled |
