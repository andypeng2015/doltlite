# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-06 19:39 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/47683019036)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.89s | 9.37s | 1.1× | 1.9% | **PASS** |
| Writes | 1.77s | 2.99s | 1.7× | 1.7% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 9.53s | 9.50s | 1.0× | 1.3% | **PASS** |
| Writes | 3.79s | 4.18s | 1.1× | 3.4% | **FAIL** |
| Autocommit writes | 720.37ms | 2.21s | 3.1× | 9.6% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 2.17s | 2.17s | 1.0× | 1.8% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.89s | 2.04s | 1.1× | 3.0% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.61s | 2.82s | 1.1× | 1.7% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 2.22s | 2.34s | 1.1× | 1.7% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 350.55ms | 577.94ms | 1.6× | 1.8% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 362.12ms | 618.17ms | 1.7× | 1.8% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 600.80ms | 1.05s | 1.7× | 1.0% | **FAIL** |
| In-memory | Writes | compositepk | 8 | 55 | 452.65ms | 741.98ms | 1.6× | 1.7% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 2.34s | 2.22s | 0.9× | 1.2% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 1.96s | 2.05s | 1.0× | 1.8% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.80s | 2.87s | 1.0× | 1.3% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.44s | 2.37s | 1.0× | 1.2% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 838.73ms | 860.61ms | 1.0× | 8.0% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.07s | 1.05s | 1.0× | 5.1% | **FAIL** |
| File-backed | Writes | blobpk | 8 | 55 | 828.30ms | 1.14s | 1.4× | 2.2% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.05s | 1.13s | 1.1× | 2.9% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 2.13s | 2.20s | 1.0× | 1.2% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.67s | 1.94s | 1.2× | 2.2% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.89s | 2.95s | 1.0× | 1.5% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 2.28s | 2.37s | 1.0× | 1.3% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 167.56ms | 577.94ms | 3.4× | 26.2% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 176.85ms | 471.68ms | 2.7× | 5.1% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 211.34ms | 620.42ms | 2.9× | 8.3% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 164.61ms | 541.16ms | 3.3× | 18.5% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.94ms | 22.38ms | 1.1× | 2.2% | PASS |
| mem_reads | `oltp_range_select` | 9.61ms | 8.93ms | 0.9× | 1.8% | PASS |
| mem_reads | `oltp_sum_range` | 7.99ms | 8.65ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_order_range` | 2.19ms | 2.33ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_distinct_range` | 2.99ms | 3.16ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 3.14ms | 3.97ms | 1.3× | 1.9% | PASS |
| mem_reads | `select_random_points` | 8.87ms | 8.96ms | 1.0× | 3.6% | PASS |
| mem_reads | `select_random_ranges` | 2.66ms | 3.14ms | 1.2× | 1.4% | PASS |
| mem_reads | `covering_index_scan` | 3.28ms | 3.33ms | 1.0× | 3.2% | PASS |
| mem_reads | `groupby_scan` | 24.77ms | 27.20ms | 1.1× | 0.9% | PASS |
| mem_reads | `index_join` | 4.53ms | 6.01ms | 1.3× | 2.0% | PASS |
| mem_reads | `index_join_scan` | 2.70ms | 3.82ms | 1.4× | 2.3% | PASS |
| mem_reads | `types_table_scan` | 893.65ms | 935.96ms | 1.0× | 1.8% | PASS |
| mem_reads | `table_scan` | 1.10s | 1.04s | 0.9× | 0.8% | PASS |
| mem_reads | `oltp_read_only` | 84.01ms | 90.83ms | 1.1× | 2.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 134.83ms | 205.58ms | 1.5× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 11.75ms | 21.74ms | 1.9× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 42.22ms | 80.87ms | 1.9× | 2.4% | PASS |
| mem_writes | `oltp_update_non_index` | 30.29ms | 49.74ms | 1.6× | 2.1% | PASS |
| mem_writes | `oltp_delete_insert` | 37.07ms | 60.82ms | 1.6× | 1.6% | PASS |
| mem_writes | `oltp_write_only` | 18.53ms | 39.73ms | 2.1× | 1.8% | PASS |
| mem_writes | `types_delete_insert` | 20.35ms | 31.08ms | 1.5× | 1.8% | PASS |
| mem_writes | `oltp_read_write` | 55.51ms | 88.38ms | 1.6× | 3.3% | PASS |
| file_reads | `oltp_point_select` | 88.33ms | 38.73ms | 0.4× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 16.77ms | 10.68ms | 0.6× | 1.5% | PASS |
| file_reads | `oltp_sum_range` | 15.19ms | 10.49ms | 0.7× | 1.8% | PASS |
| file_reads | `oltp_order_range` | 3.03ms | 2.54ms | 0.8× | 0.8% | PASS |
| file_reads | `oltp_distinct_range` | 3.78ms | 3.38ms | 0.9× | 0.9% | PASS |
| file_reads | `oltp_index_scan` | 10.34ms | 5.97ms | 0.6× | 0.7% | PASS |
| file_reads | `select_random_points` | 16.02ms | 10.89ms | 0.7× | 1.5% | PASS |
| file_reads | `select_random_ranges` | 9.60ms | 4.85ms | 0.5× | 0.7% | PASS |
| file_reads | `covering_index_scan` | 10.60ms | 5.30ms | 0.5× | 0.8% | PASS |
| file_reads | `groupby_scan` | 25.55ms | 27.50ms | 1.1× | 0.8% | PASS |
| file_reads | `index_join` | 8.57ms | 7.61ms | 0.9× | 1.4% | PASS |
| file_reads | `index_join_scan` | 3.58ms | 4.06ms | 1.1× | 1.5% | PASS |
| file_reads | `types_table_scan` | 899.20ms | 940.58ms | 1.0× | 1.6% | PASS |
| file_reads | `table_scan` | 1.05s | 1.03s | 1.0× | 3.8% | PASS |
| file_reads | `oltp_read_only` | 181.88ms | 114.42ms | 0.6× | 1.2% | PASS |
| file_writes | `oltp_bulk_insert` | 174.97ms | 247.71ms | 1.4× | 3.4% | PASS |
| file_writes | `oltp_insert` | 20.14ms | 28.46ms | 1.4× | 10.5% | PASS |
| file_writes | `oltp_update_index` | 137.48ms | 128.97ms | 0.9× | 5.6% | PASS |
| file_writes | `oltp_update_non_index` | 107.53ms | 97.33ms | 0.9× | 3.4% | PASS |
| file_writes | `oltp_delete_insert` | 110.97ms | 107.94ms | 1.0× | 3.0% | PASS |
| file_writes | `oltp_write_only` | 90.44ms | 74.62ms | 0.8× | 21.2% | PASS |
| file_writes | `types_delete_insert` | 67.07ms | 50.09ms | 0.7× | 12.9% | PASS |
| file_writes | `oltp_read_write` | 130.13ms | 125.49ms | 1.0× | 11.6% | PASS |
| ac_reads | `oltp_point_select` | 40.34ms | 38.81ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_range_select` | 11.81ms | 10.62ms | 0.9× | 1.8% | PASS |
| ac_reads | `oltp_sum_range` | 10.39ms | 10.47ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_order_range` | 2.59ms | 2.54ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 3.31ms | 3.38ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_index_scan` | 5.62ms | 6.00ms | 1.1× | 0.8% | PASS |
| ac_reads | `select_random_points` | 11.36ms | 10.86ms | 1.0× | 2.7% | PASS |
| ac_reads | `select_random_ranges` | 5.01ms | 4.87ms | 1.0× | 1.0% | PASS |
| ac_reads | `covering_index_scan` | 6.00ms | 5.33ms | 0.9× | 1.2% | PASS |
| ac_reads | `groupby_scan` | 25.16ms | 27.55ms | 1.1× | 0.7% | PASS |
| ac_reads | `index_join` | 6.24ms | 7.75ms | 1.2× | 1.5% | PASS |
| ac_reads | `index_join_scan` | 3.18ms | 4.15ms | 1.3× | 1.6% | PASS |
| ac_reads | `types_table_scan` | 866.80ms | 928.82ms | 1.1× | 1.2% | PASS |
| ac_reads | `table_scan` | 1.02s | 1.02s | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_read_only` | 115.98ms | 114.94ms | 1.0× | 1.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 18.82ms | 54.70ms | 2.9× | 29.5% | PASS |
| ac_writes | `oltp_insert_ac` | 20.78ms | 83.40ms | 4.0× | 34.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 23.12ms | 79.42ms | 3.4× | 18.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 19.72ms | 70.10ms | 3.6× | 31.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.74ms | 80.32ms | 3.5× | 36.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 19.72ms | 67.75ms | 3.4× | 13.9% | PASS |
| ac_writes | `types_delete_insert_ac` | 18.01ms | 68.33ms | 3.8× | 22.8% | PASS |
| ac_writes | `oltp_read_write_ac` | 24.64ms | 73.92ms | 3.0× | 11.6% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.93ms | 21.74ms | 1.0× | 3.8% | PASS |
| mem_reads | `oltp_range_select` | 10.75ms | 8.36ms | 0.8× | 4.9% | PASS |
| mem_reads | `oltp_sum_range` | 10.61ms | 8.84ms | 0.8× | 2.3% | PASS |
| mem_reads | `oltp_order_range` | 2.23ms | 1.94ms | 0.9× | 2.5% | PASS |
| mem_reads | `oltp_distinct_range` | 2.74ms | 2.42ms | 0.9× | 2.1% | PASS |
| mem_reads | `oltp_index_scan` | 2.47ms | 3.61ms | 1.5× | 5.6% | PASS |
| mem_reads | `select_random_points` | 14.78ms | 12.98ms | 0.9× | 5.7% | PASS |
| mem_reads | `select_random_ranges` | 2.31ms | 3.31ms | 1.4× | 2.5% | PASS |
| mem_reads | `covering_index_scan` | 2.37ms | 2.71ms | 1.1× | 2.6% | PASS |
| mem_reads | `groupby_scan` | 22.14ms | 20.84ms | 0.9× | 2.1% | PASS |
| mem_reads | `index_join` | 7.86ms | 5.50ms | 0.7× | 4.9% | PASS |
| mem_reads | `index_join_scan` | 2.60ms | 4.37ms | 1.7× | 7.5% | PASS |
| mem_reads | `types_table_scan` | 716.43ms | 850.35ms | 1.2× | 3.0% | PASS |
| mem_reads | `table_scan` | 979.35ms | 1.02s | 1.0× | 2.1% | PASS |
| mem_reads | `oltp_read_only` | 87.78ms | 76.16ms | 0.9× | 3.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 140.51ms | 218.75ms | 1.6× | 1.6% | PASS |
| mem_writes | `oltp_insert` | 10.38ms | 23.85ms | 2.3× | 1.2% | PASS |
| mem_writes | `oltp_update_index` | 40.72ms | 88.11ms | 2.2× | 1.8% | PASS |
| mem_writes | `oltp_update_non_index` | 31.06ms | 53.80ms | 1.7× | 1.8% | PASS |
| mem_writes | `oltp_delete_insert` | 34.82ms | 66.48ms | 1.9× | 2.0% | PASS |
| mem_writes | `oltp_write_only` | 19.18ms | 42.77ms | 2.2× | 4.8% | PASS |
| mem_writes | `types_delete_insert` | 26.40ms | 37.16ms | 1.4× | 2.1% | PASS |
| mem_writes | `oltp_read_write` | 59.06ms | 87.25ms | 1.5× | 1.1% | PASS |
| file_reads | `oltp_point_select` | 75.66ms | 35.70ms | 0.5× | 1.8% | PASS |
| file_reads | `oltp_range_select` | 16.70ms | 10.00ms | 0.6× | 2.4% | PASS |
| file_reads | `oltp_sum_range` | 16.21ms | 10.17ms | 0.6× | 2.6% | PASS |
| file_reads | `oltp_order_range` | 2.96ms | 2.26ms | 0.8× | 1.8% | PASS |
| file_reads | `oltp_distinct_range` | 3.52ms | 2.73ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_index_scan` | 8.03ms | 5.42ms | 0.7× | 2.8% | PASS |
| file_reads | `select_random_points` | 21.20ms | 14.75ms | 0.7× | 3.2% | PASS |
| file_reads | `select_random_ranges` | 7.71ms | 4.89ms | 0.6× | 1.3% | PASS |
| file_reads | `covering_index_scan` | 8.03ms | 4.62ms | 0.6× | 1.3% | PASS |
| file_reads | `groupby_scan` | 22.60ms | 20.56ms | 0.9× | 1.3% | PASS |
| file_reads | `index_join` | 10.81ms | 6.76ms | 0.6× | 5.9% | PASS |
| file_reads | `index_join_scan` | 3.30ms | 4.27ms | 1.3× | 2.5% | PASS |
| file_reads | `types_table_scan` | 742.72ms | 873.12ms | 1.2× | 1.6% | PASS |
| file_reads | `table_scan` | 867.82ms | 962.75ms | 1.1× | 4.2% | PASS |
| file_reads | `oltp_read_only` | 148.06ms | 90.08ms | 0.6× | 1.1% | PASS |
| file_writes | `oltp_bulk_insert` | 210.04ms | 280.14ms | 1.3× | 2.9% | PASS |
| file_writes | `oltp_insert` | 19.86ms | 47.66ms | 2.4× | 9.1% | FAIL |
| file_writes | `oltp_update_index` | 151.51ms | 171.24ms | 1.1× | 4.0% | PASS |
| file_writes | `oltp_update_non_index` | 131.20ms | 108.82ms | 0.8× | 7.6% | PASS |
| file_writes | `oltp_delete_insert` | 170.86ms | 138.32ms | 0.8× | 6.3% | PASS |
| file_writes | `oltp_write_only` | 111.53ms | 98.26ms | 0.9× | 0.5% | PASS |
| file_writes | `types_delete_insert` | 130.48ms | 69.12ms | 0.5× | 7.3% | PASS |
| file_writes | `oltp_read_write` | 144.95ms | 138.17ms | 1.0× | 3.9% | PASS |
| ac_reads | `oltp_point_select` | 38.59ms | 35.08ms | 0.9× | 2.2% | PASS |
| ac_reads | `oltp_range_select` | 12.27ms | 9.61ms | 0.8× | 1.9% | PASS |
| ac_reads | `oltp_sum_range` | 11.75ms | 9.63ms | 0.8× | 2.8% | PASS |
| ac_reads | `oltp_order_range` | 2.44ms | 2.10ms | 0.9× | 2.1% | PASS |
| ac_reads | `oltp_distinct_range` | 3.05ms | 2.62ms | 0.9× | 1.9% | PASS |
| ac_reads | `oltp_index_scan` | 4.68ms | 5.56ms | 1.2× | 1.5% | PASS |
| ac_reads | `select_random_points` | 18.91ms | 15.32ms | 0.8× | 3.7% | PASS |
| ac_reads | `select_random_ranges` | 4.44ms | 5.10ms | 1.1× | 2.6% | PASS |
| ac_reads | `covering_index_scan` | 4.62ms | 4.73ms | 1.0× | 2.3% | PASS |
| ac_reads | `groupby_scan` | 21.99ms | 20.44ms | 0.9× | 2.7% | PASS |
| ac_reads | `index_join` | 9.12ms | 6.83ms | 0.7× | 4.2% | PASS |
| ac_reads | `index_join_scan` | 2.92ms | 4.27ms | 1.5× | 2.2% | PASS |
| ac_reads | `types_table_scan` | 671.63ms | 823.85ms | 1.2× | 0.5% | PASS |
| ac_reads | `table_scan` | 769.86ms | 910.12ms | 1.2× | 0.8% | PASS |
| ac_reads | `oltp_read_only` | 98.45ms | 89.38ms | 0.9× | 1.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.72ms | 49.81ms | 2.4× | 3.8% | PASS |
| ac_writes | `oltp_insert_ac` | 22.42ms | 56.85ms | 2.5× | 4.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 22.59ms | 65.99ms | 2.9× | 5.8% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.03ms | 54.17ms | 2.7× | 4.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.45ms | 63.89ms | 2.8× | 5.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 21.64ms | 59.80ms | 2.8× | 5.5% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.06ms | 55.03ms | 2.6× | 5.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 25.95ms | 66.14ms | 2.5× | 5.0% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 38.79ms | 40.17ms | 1.0× | 1.7% | PASS |
| mem_reads | `oltp_range_select` | 17.86ms | 14.60ms | 0.8× | 1.3% | PASS |
| mem_reads | `oltp_sum_range` | 15.93ms | 14.09ms | 0.9× | 1.8% | PASS |
| mem_reads | `oltp_order_range` | 3.44ms | 3.30ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 4.37ms | 4.45ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 4.13ms | 6.50ms | 1.6× | 1.7% | PASS |
| mem_reads | `select_random_points` | 24.41ms | 22.18ms | 0.9× | 2.2% | PASS |
| mem_reads | `select_random_ranges` | 3.55ms | 5.45ms | 1.5× | 1.2% | PASS |
| mem_reads | `covering_index_scan` | 4.22ms | 4.83ms | 1.1× | 1.9% | PASS |
| mem_reads | `groupby_scan` | 34.37ms | 35.39ms | 1.0× | 0.9% | PASS |
| mem_reads | `index_join` | 10.49ms | 9.88ms | 0.9× | 1.6% | PASS |
| mem_reads | `index_join_scan` | 3.82ms | 5.59ms | 1.5× | 1.2% | PASS |
| mem_reads | `types_table_scan` | 1.13s | 1.22s | 1.1× | 2.3% | PASS |
| mem_reads | `table_scan` | 1.18s | 1.29s | 1.1× | 1.8% | PASS |
| mem_reads | `oltp_read_only` | 135.88ms | 139.48ms | 1.0× | 2.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 238.91ms | 373.05ms | 1.6× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 18.16ms | 40.48ms | 2.2× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 65.40ms | 149.01ms | 2.3× | 0.8% | PASS |
| mem_writes | `oltp_update_non_index` | 50.91ms | 92.14ms | 1.8× | 2.3% | PASS |
| mem_writes | `oltp_delete_insert` | 57.02ms | 114.44ms | 2.0× | 1.6% | PASS |
| mem_writes | `oltp_write_only` | 28.25ms | 66.54ms | 2.4× | 1.0% | FAIL |
| mem_writes | `types_delete_insert` | 38.64ms | 58.19ms | 1.5× | 1.0% | PASS |
| mem_writes | `oltp_read_write` | 103.51ms | 153.67ms | 1.5× | 1.9% | PASS |
| file_reads | `oltp_point_select` | 107.32ms | 57.06ms | 0.5× | 1.3% | PASS |
| file_reads | `oltp_range_select` | 24.09ms | 16.09ms | 0.7× | 1.8% | PASS |
| file_reads | `oltp_sum_range` | 22.49ms | 15.55ms | 0.7× | 2.0% | PASS |
| file_reads | `oltp_order_range` | 4.25ms | 3.50ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_distinct_range` | 5.23ms | 4.69ms | 0.9× | 1.2% | PASS |
| file_reads | `oltp_index_scan` | 11.33ms | 8.23ms | 0.7× | 1.3% | PASS |
| file_reads | `select_random_points` | 31.11ms | 23.84ms | 0.8× | 1.7% | PASS |
| file_reads | `select_random_ranges` | 10.61ms | 7.21ms | 0.7× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 11.62ms | 6.63ms | 0.6× | 1.1% | PASS |
| file_reads | `groupby_scan` | 35.49ms | 35.63ms | 1.0× | 1.0% | PASS |
| file_reads | `index_join` | 15.04ms | 10.89ms | 0.7× | 1.9% | PASS |
| file_reads | `index_join_scan` | 4.78ms | 5.74ms | 1.2× | 2.2% | PASS |
| file_reads | `types_table_scan` | 1.08s | 1.21s | 1.1× | 1.9% | PASS |
| file_reads | `table_scan` | 1.19s | 1.30s | 1.1× | 1.6% | PASS |
| file_reads | `oltp_read_only` | 239.03ms | 165.93ms | 0.7× | 1.1% | PASS |
| file_writes | `oltp_bulk_insert` | 257.63ms | 385.81ms | 1.5× | 1.1% | PASS |
| file_writes | `oltp_insert` | 25.59ms | 47.32ms | 1.8× | 1.8% | PASS |
| file_writes | `oltp_update_index` | 103.14ms | 169.04ms | 1.6× | 2.0% | PASS |
| file_writes | `oltp_update_non_index` | 93.77ms | 105.39ms | 1.1× | 9.4% | PASS |
| file_writes | `oltp_delete_insert` | 89.43ms | 124.24ms | 1.4× | 1.7% | PASS |
| file_writes | `oltp_write_only` | 59.15ms | 77.98ms | 1.3× | 2.5% | PASS |
| file_writes | `types_delete_insert` | 65.84ms | 66.41ms | 1.0× | 2.5% | PASS |
| file_writes | `oltp_read_write` | 133.75ms | 161.15ms | 1.2× | 2.5% | PASS |
| ac_reads | `oltp_point_select` | 59.11ms | 57.11ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_range_select` | 19.68ms | 16.11ms | 0.8× | 2.0% | PASS |
| ac_reads | `oltp_sum_range` | 17.90ms | 15.77ms | 0.9× | 2.2% | PASS |
| ac_reads | `oltp_order_range` | 3.91ms | 3.56ms | 0.9× | 1.6% | PASS |
| ac_reads | `oltp_distinct_range` | 4.94ms | 4.78ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_index_scan` | 6.83ms | 8.49ms | 1.2× | 1.7% | PASS |
| ac_reads | `select_random_points` | 26.62ms | 24.13ms | 0.9× | 3.9% | PASS |
| ac_reads | `select_random_ranges` | 5.94ms | 7.25ms | 1.2× | 1.1% | PASS |
| ac_reads | `covering_index_scan` | 6.99ms | 6.67ms | 1.0× | 1.4% | PASS |
| ac_reads | `groupby_scan` | 35.28ms | 35.92ms | 1.0× | 0.8% | PASS |
| ac_reads | `index_join` | 12.78ms | 11.25ms | 0.9× | 1.9% | PASS |
| ac_reads | `index_join_scan` | 4.30ms | 5.91ms | 1.4× | 1.5% | PASS |
| ac_reads | `types_table_scan` | 1.18s | 1.24s | 1.1× | 1.0% | PASS |
| ac_reads | `table_scan` | 1.33s | 1.34s | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_read_only` | 184.21ms | 172.77ms | 0.9× | 1.2% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 25.02ms | 64.08ms | 2.6× | 8.9% | PASS |
| ac_writes | `oltp_insert_ac` | 26.66ms | 77.79ms | 2.9× | 7.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.50ms | 88.21ms | 3.2× | 6.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.95ms | 70.93ms | 3.1× | 8.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 26.81ms | 78.34ms | 2.9× | 9.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.81ms | 78.98ms | 3.1× | 7.3% | PASS |
| ac_writes | `types_delete_insert_ac` | 24.53ms | 75.73ms | 3.1× | 11.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 32.05ms | 86.36ms | 2.7× | 7.4% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 28.35ms | 30.61ms | 1.1× | 2.3% | PASS |
| mem_reads | `oltp_range_select` | 17.32ms | 17.17ms | 1.0× | 0.7% | PASS |
| mem_reads | `oltp_sum_range` | 14.77ms | 16.50ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_order_range` | 3.03ms | 3.16ms | 1.0× | 0.6% | PASS |
| mem_reads | `oltp_distinct_range` | 3.79ms | 4.04ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.83ms | 5.12ms | 1.3× | 1.7% | PASS |
| mem_reads | `select_random_points` | 22.45ms | 24.19ms | 1.1× | 1.9% | PASS |
| mem_reads | `select_random_ranges` | 6.07ms | 6.68ms | 1.1× | 1.2% | PASS |
| mem_reads | `covering_index_scan` | 3.34ms | 3.79ms | 1.1× | 2.4% | PASS |
| mem_reads | `groupby_scan` | 29.80ms | 33.16ms | 1.1× | 1.1% | PASS |
| mem_reads | `index_join` | 6.45ms | 8.77ms | 1.4× | 3.8% | PASS |
| mem_reads | `index_join_scan` | 3.75ms | 4.83ms | 1.3× | 1.9% | PASS |
| mem_reads | `types_table_scan` | 925.84ms | 997.31ms | 1.1× | 3.0% | PASS |
| mem_reads | `table_scan` | 1.03s | 1.05s | 1.0× | 2.6% | PASS |
| mem_reads | `oltp_read_only` | 115.45ms | 129.09ms | 1.1× | 1.6% | PASS |
| mem_writes | `oltp_bulk_insert` | 183.70ms | 262.26ms | 1.4× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 14.46ms | 27.33ms | 1.9× | 0.6% | PASS |
| mem_writes | `oltp_update_index` | 53.43ms | 101.15ms | 1.9× | 1.8% | PASS |
| mem_writes | `oltp_update_non_index` | 40.01ms | 65.76ms | 1.6× | 1.7% | PASS |
| mem_writes | `oltp_delete_insert` | 38.53ms | 75.36ms | 2.0× | 1.3% | PASS |
| mem_writes | `oltp_write_only` | 22.39ms | 48.42ms | 2.2× | 2.1% | PASS |
| mem_writes | `types_delete_insert` | 25.35ms | 41.07ms | 1.6× | 2.2% | PASS |
| mem_writes | `oltp_read_write` | 74.76ms | 120.61ms | 1.6× | 1.9% | PASS |
| file_reads | `oltp_point_select` | 93.86ms | 46.01ms | 0.5× | 1.1% | PASS |
| file_reads | `oltp_range_select` | 23.05ms | 18.12ms | 0.8× | 1.7% | PASS |
| file_reads | `oltp_sum_range` | 21.00ms | 17.72ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_order_range` | 3.77ms | 3.34ms | 0.9× | 1.0% | PASS |
| file_reads | `oltp_distinct_range` | 4.59ms | 4.22ms | 0.9× | 1.1% | PASS |
| file_reads | `oltp_index_scan` | 10.85ms | 6.63ms | 0.6× | 1.2% | PASS |
| file_reads | `select_random_points` | 27.68ms | 25.14ms | 0.9× | 2.3% | PASS |
| file_reads | `select_random_ranges` | 12.98ms | 8.40ms | 0.6× | 1.1% | PASS |
| file_reads | `covering_index_scan` | 10.57ms | 5.36ms | 0.5× | 1.3% | PASS |
| file_reads | `groupby_scan` | 30.41ms | 33.09ms | 1.1× | 1.1% | PASS |
| file_reads | `index_join` | 10.35ms | 9.69ms | 0.9× | 2.4% | PASS |
| file_reads | `index_join_scan` | 4.12ms | 4.95ms | 1.2× | 2.0% | PASS |
| file_reads | `types_table_scan` | 870.63ms | 967.83ms | 1.1× | 1.2% | PASS |
| file_reads | `table_scan` | 1.10s | 1.07s | 1.0× | 5.1% | PASS |
| file_reads | `oltp_read_only` | 220.30ms | 154.02ms | 0.7× | 1.3% | PASS |
| file_writes | `oltp_bulk_insert` | 236.20ms | 318.05ms | 1.3× | 2.6% | PASS |
| file_writes | `oltp_insert` | 33.54ms | 45.42ms | 1.4× | 7.7% | PASS |
| file_writes | `oltp_update_index` | 164.30ms | 171.53ms | 1.0× | 4.3% | PASS |
| file_writes | `oltp_update_non_index` | 138.71ms | 119.38ms | 0.9× | 3.1% | PASS |
| file_writes | `oltp_delete_insert` | 134.13ms | 133.78ms | 1.0× | 1.8% | PASS |
| file_writes | `oltp_write_only` | 98.73ms | 95.38ms | 1.0× | 2.7% | PASS |
| file_writes | `types_delete_insert` | 88.34ms | 75.26ms | 0.9× | 6.5% | PASS |
| file_writes | `oltp_read_write` | 154.68ms | 169.11ms | 1.1× | 2.5% | PASS |
| ac_reads | `oltp_point_select` | 47.13ms | 46.03ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_range_select` | 18.36ms | 18.20ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_sum_range` | 16.14ms | 17.88ms | 1.1× | 1.5% | PASS |
| ac_reads | `oltp_order_range` | 3.35ms | 3.33ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_distinct_range` | 4.14ms | 4.22ms | 1.0× | 0.6% | PASS |
| ac_reads | `oltp_index_scan` | 6.34ms | 6.73ms | 1.1× | 1.2% | PASS |
| ac_reads | `select_random_points` | 24.15ms | 25.77ms | 1.1× | 2.1% | PASS |
| ac_reads | `select_random_ranges` | 8.33ms | 8.51ms | 1.0× | 0.9% | PASS |
| ac_reads | `covering_index_scan` | 6.08ms | 5.50ms | 0.9× | 2.1% | PASS |
| ac_reads | `groupby_scan` | 30.33ms | 33.44ms | 1.1× | 0.9% | PASS |
| ac_reads | `index_join` | 8.08ms | 9.84ms | 1.2× | 2.4% | PASS |
| ac_reads | `index_join_scan` | 3.72ms | 5.01ms | 1.3× | 2.7% | PASS |
| ac_reads | `types_table_scan` | 879.81ms | 973.28ms | 1.1× | 0.8% | PASS |
| ac_reads | `table_scan` | 1.08s | 1.06s | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_read_only` | 146.26ms | 152.88ms | 1.0× | 1.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 17.91ms | 49.57ms | 2.8× | 20.8% | PASS |
| ac_writes | `oltp_insert_ac` | 19.35ms | 65.12ms | 3.4× | 16.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 23.04ms | 85.59ms | 3.7× | 31.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 19.46ms | 75.78ms | 3.9× | 35.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 20.29ms | 65.86ms | 3.2× | 9.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 21.31ms | 70.08ms | 3.3× | 27.9% | PASS |
| ac_writes | `types_delete_insert_ac` | 17.90ms | 59.88ms | 3.3× | 12.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 25.35ms | 69.27ms | 2.7× | 8.5% | PASS |

</details>

</details>

## Version-control latency

Wall time: 1m 32s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 57.74ms | 130.00ms | 44.4% | 1.9% | PASS |
| `status_dirty_many_tables` | 59.72ms | 130.00ms | 45.9% | 1.5% | PASS |
| `diff_regular_working_one_table` | 54.77ms | 120.00ms | 45.6% | 1.2% | PASS |
| `diff_regular_working_many_tables` | 61.71ms | 140.00ms | 44.1% | 0.8% | PASS |
| `diff_stat_working_many_tables` | 61.68ms | 140.00ms | 44.1% | 1.2% | PASS |
| `diff_schema_working_many_tables` | 60.70ms | 140.00ms | 43.4% | 1.3% | PASS |
| `branch_list_many_branches` | 13.94ms | 35.00ms | 39.8% | 2.0% | PASS |
| `branch_create_delete` | 16.28ms | 40.00ms | 40.7% | 2.0% | PASS |
| `checkout_branch_clean` | 89.37ms | 150.00ms | 59.6% | 10.0% | PASS |
| `merge_data_no_conflicts` | 24.79ms | 50.00ms | 49.6% | 3.1% | PASS |
| `merge_schema_no_conflicts` | 14.92ms | 35.00ms | 42.6% | 2.4% | PASS |
| `merge_data_conflicts` | 21.62ms | 180.00ms | 12.0% | 2.3% | PASS |
| `merge_data_conflicts_with_resolve` | 22.07ms | 180.00ms | 12.3% | 0.7% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
