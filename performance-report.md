# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-11 04:22 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/48700965976)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 9.83s | 10.69s | 1.1× | 1.2% | **PASS** |
| Writes | 1.98s | 3.45s | 1.7× | 0.9% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 10.59s | 10.91s | 1.0× | 1.1% | **PASS** |
| Writes | 3.71s | 4.49s | 1.2× | 1.8% | **PASS** |
| Autocommit writes | 891.66ms | 2.56s | 2.9× | 5.2% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 2.33s | 2.45s | 1.1× | 0.8% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.57s | 2.80s | 1.1× | 1.3% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.41s | 2.59s | 1.1× | 0.9% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 2.52s | 2.86s | 1.1× | 1.2% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 348.61ms | 597.75ms | 1.7× | 0.7% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 585.61ms | 1.04s | 1.8× | 1.4% | **FAIL** |
| In-memory | Writes | blobpk | 8 | 55 | 468.49ms | 815.19ms | 1.7× | 0.9% | **FAIL** |
| In-memory | Writes | compositepk | 8 | 55 | 581.48ms | 989.20ms | 1.7× | 1.0% | **FAIL** |
| File-backed | Reads | int | 15 | 55 | 2.44s | 2.48s | 1.0× | 0.9% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.81s | 2.86s | 1.0× | 1.7% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.57s | 2.65s | 1.0× | 1.3% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.76s | 2.92s | 1.1× | 1.1% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 850.12ms | 925.62ms | 1.1× | 2.1% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 916.12ms | 1.16s | 1.3× | 3.2% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.19s | 1.33s | 1.1× | 2.3% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 760.58ms | 1.08s | 1.4× | 1.5% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 2.31s | 2.44s | 1.1× | 0.8% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 2.66s | 2.86s | 1.1× | 1.7% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.50s | 2.64s | 1.1× | 1.2% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 2.61s | 2.92s | 1.1× | 1.1% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 241.52ms | 673.91ms | 2.8× | 4.5% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 194.05ms | 565.75ms | 2.9× | 5.9% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 264.99ms | 735.46ms | 2.8× | 4.9% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 191.10ms | 583.01ms | 3.1× | 5.6% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.01ms | 23.61ms | 1.1× | 0.7% | PASS |
| mem_reads | `oltp_range_select` | 9.54ms | 10.03ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_sum_range` | 8.61ms | 9.58ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_order_range` | 2.44ms | 2.59ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_distinct_range` | 3.28ms | 3.55ms | 1.1× | 0.6% | PASS |
| mem_reads | `oltp_index_scan` | 3.42ms | 4.32ms | 1.3× | 0.9% | PASS |
| mem_reads | `select_random_points` | 9.81ms | 10.31ms | 1.1× | 1.0% | PASS |
| mem_reads | `select_random_ranges` | 2.74ms | 3.27ms | 1.2× | 1.3% | PASS |
| mem_reads | `covering_index_scan` | 3.31ms | 3.45ms | 1.0× | 1.5% | PASS |
| mem_reads | `groupby_scan` | 29.87ms | 31.42ms | 1.1× | 0.5% | PASS |
| mem_reads | `index_join` | 5.00ms | 7.08ms | 1.4× | 1.1% | PASS |
| mem_reads | `index_join_scan` | 2.76ms | 4.07ms | 1.5× | 0.9% | PASS |
| mem_reads | `types_table_scan` | 995.31ms | 1.07s | 1.1× | 0.8% | PASS |
| mem_reads | `table_scan` | 1.14s | 1.17s | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_read_only` | 90.17ms | 100.48ms | 1.1× | 0.4% | PASS |
| mem_writes | `oltp_bulk_insert` | 134.62ms | 209.50ms | 1.6× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 12.19ms | 22.48ms | 1.8× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 43.04ms | 84.67ms | 2.0× | 1.4% | PASS |
| mem_writes | `oltp_update_non_index` | 28.04ms | 51.27ms | 1.8× | 0.7% | PASS |
| mem_writes | `oltp_delete_insert` | 37.70ms | 62.67ms | 1.7× | 0.6% | PASS |
| mem_writes | `oltp_write_only` | 18.19ms | 40.22ms | 2.2× | 0.6% | PASS |
| mem_writes | `types_delete_insert` | 19.92ms | 32.24ms | 1.6× | 0.8% | PASS |
| mem_writes | `oltp_read_write` | 54.91ms | 94.70ms | 1.7× | 1.1% | PASS |
| file_reads | `oltp_point_select` | 48.83ms | 29.43ms | 0.6× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 12.68ms | 10.80ms | 0.9× | 0.5% | PASS |
| file_reads | `oltp_sum_range` | 11.78ms | 10.31ms | 0.9× | 1.0% | PASS |
| file_reads | `oltp_order_range` | 2.81ms | 2.71ms | 1.0× | 0.7% | PASS |
| file_reads | `oltp_distinct_range` | 3.68ms | 3.67ms | 1.0× | 0.7% | PASS |
| file_reads | `oltp_index_scan` | 6.53ms | 5.18ms | 0.8× | 1.1% | PASS |
| file_reads | `select_random_points` | 13.04ms | 11.23ms | 0.9× | 0.9% | PASS |
| file_reads | `select_random_ranges` | 5.74ms | 3.92ms | 0.7× | 1.1% | PASS |
| file_reads | `covering_index_scan` | 6.43ms | 4.32ms | 0.7× | 1.3% | PASS |
| file_reads | `groupby_scan` | 30.10ms | 31.38ms | 1.0× | 0.6% | PASS |
| file_reads | `index_join` | 6.88ms | 7.76ms | 1.1× | 1.1% | PASS |
| file_reads | `index_join_scan` | 3.20ms | 4.27ms | 1.3× | 0.9% | PASS |
| file_reads | `types_table_scan` | 992.65ms | 1.07s | 1.1× | 0.5% | PASS |
| file_reads | `table_scan` | 1.16s | 1.17s | 1.0× | 1.2% | PASS |
| file_reads | `oltp_read_only` | 134.18ms | 110.83ms | 0.8× | 0.5% | PASS |
| file_writes | `oltp_bulk_insert` | 176.20ms | 258.03ms | 1.5× | 2.4% | PASS |
| file_writes | `oltp_insert` | 20.25ms | 28.72ms | 1.4× | 1.4% | PASS |
| file_writes | `oltp_update_index` | 140.17ms | 148.44ms | 1.1× | 2.0% | PASS |
| file_writes | `oltp_update_non_index` | 110.73ms | 101.30ms | 0.9× | 2.3% | PASS |
| file_writes | `oltp_delete_insert` | 120.90ms | 109.32ms | 0.9× | 1.4% | PASS |
| file_writes | `oltp_write_only` | 90.23ms | 78.82ms | 0.9× | 8.6% | PASS |
| file_writes | `types_delete_insert` | 69.96ms | 59.93ms | 0.9× | 1.2% | PASS |
| file_writes | `oltp_read_write` | 121.69ms | 141.06ms | 1.2× | 4.0% | PASS |
| ac_reads | `oltp_point_select` | 29.73ms | 29.57ms | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_range_select` | 10.73ms | 10.85ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_sum_range` | 10.19ms | 10.43ms | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_order_range` | 2.64ms | 2.73ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_distinct_range` | 3.52ms | 3.68ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_index_scan` | 4.67ms | 5.13ms | 1.1× | 1.5% | PASS |
| ac_reads | `select_random_points` | 11.22ms | 11.18ms | 1.0× | 0.9% | PASS |
| ac_reads | `select_random_ranges` | 3.78ms | 3.91ms | 1.0× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 4.41ms | 4.17ms | 0.9× | 0.7% | PASS |
| ac_reads | `groupby_scan` | 30.06ms | 31.40ms | 1.0× | 0.5% | PASS |
| ac_reads | `index_join` | 5.89ms | 7.74ms | 1.3× | 1.0% | PASS |
| ac_reads | `index_join_scan` | 3.02ms | 4.22ms | 1.4× | 1.3% | PASS |
| ac_reads | `types_table_scan` | 974.47ms | 1.06s | 1.1× | 0.5% | PASS |
| ac_reads | `table_scan` | 1.11s | 1.15s | 1.0× | 0.2% | PASS |
| ac_reads | `oltp_read_only` | 102.76ms | 109.25ms | 1.1× | 0.5% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 27.57ms | 71.34ms | 2.6× | 3.3% | PASS |
| ac_writes | `oltp_insert_ac` | 30.33ms | 84.77ms | 2.8× | 5.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 32.96ms | 93.80ms | 2.8× | 4.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 27.84ms | 78.77ms | 2.8× | 3.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 29.62ms | 88.80ms | 3.0× | 4.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 29.32ms | 85.68ms | 2.9× | 4.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 30.81ms | 79.59ms | 2.6× | 7.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 33.05ms | 91.17ms | 2.8× | 4.4% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 34.96ms | 38.15ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_range_select` | 17.06ms | 14.23ms | 0.8× | 2.3% | PASS |
| mem_reads | `oltp_sum_range` | 15.13ms | 13.82ms | 0.9× | 1.7% | PASS |
| mem_reads | `oltp_order_range` | 3.36ms | 3.24ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 4.33ms | 4.34ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.95ms | 6.12ms | 1.5× | 1.2% | PASS |
| mem_reads | `select_random_points` | 21.55ms | 20.77ms | 1.0× | 2.7% | PASS |
| mem_reads | `select_random_ranges` | 3.46ms | 5.29ms | 1.5× | 1.6% | PASS |
| mem_reads | `covering_index_scan` | 4.19ms | 4.49ms | 1.1× | 1.2% | PASS |
| mem_reads | `groupby_scan` | 34.62ms | 34.91ms | 1.0× | 0.9% | PASS |
| mem_reads | `index_join` | 10.49ms | 9.13ms | 0.9× | 2.8% | PASS |
| mem_reads | `index_join_scan` | 3.76ms | 5.36ms | 1.4× | 2.4% | PASS |
| mem_reads | `types_table_scan` | 1.07s | 1.20s | 1.1× | 0.6% | PASS |
| mem_reads | `table_scan` | 1.21s | 1.30s | 1.1× | 0.6% | PASS |
| mem_reads | `oltp_read_only` | 139.96ms | 139.24ms | 1.0× | 1.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 235.19ms | 375.97ms | 1.6× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 17.60ms | 39.93ms | 2.3× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 65.43ms | 150.03ms | 2.3× | 1.5% | PASS |
| mem_writes | `oltp_update_non_index` | 47.58ms | 91.61ms | 1.9× | 1.8% | PASS |
| mem_writes | `oltp_delete_insert` | 54.65ms | 110.05ms | 2.0× | 1.3% | PASS |
| mem_writes | `oltp_write_only` | 27.98ms | 66.11ms | 2.4× | 1.4% | FAIL |
| mem_writes | `types_delete_insert` | 38.12ms | 59.11ms | 1.6× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 99.05ms | 151.51ms | 1.5× | 2.1% | PASS |
| file_reads | `oltp_point_select` | 105.13ms | 56.23ms | 0.5× | 1.3% | PASS |
| file_reads | `oltp_range_select` | 24.77ms | 16.40ms | 0.7× | 3.4% | PASS |
| file_reads | `oltp_sum_range` | 23.23ms | 16.12ms | 0.7× | 3.0% | PASS |
| file_reads | `oltp_order_range` | 4.40ms | 3.65ms | 0.8× | 3.8% | PASS |
| file_reads | `oltp_distinct_range` | 5.54ms | 4.78ms | 0.9× | 4.4% | PASS |
| file_reads | `oltp_index_scan` | 11.24ms | 8.38ms | 0.7× | 1.9% | PASS |
| file_reads | `select_random_points` | 30.62ms | 24.27ms | 0.8× | 1.7% | PASS |
| file_reads | `select_random_ranges` | 10.52ms | 7.14ms | 0.7× | 1.2% | PASS |
| file_reads | `covering_index_scan` | 11.42ms | 6.69ms | 0.6× | 1.4% | PASS |
| file_reads | `groupby_scan` | 36.01ms | 35.36ms | 1.0× | 1.1% | PASS |
| file_reads | `index_join` | 14.86ms | 11.10ms | 0.7× | 2.7% | PASS |
| file_reads | `index_join_scan` | 4.85ms | 5.85ms | 1.2× | 2.6% | PASS |
| file_reads | `types_table_scan` | 1.06s | 1.20s | 1.1× | 0.6% | PASS |
| file_reads | `table_scan` | 1.21s | 1.30s | 1.1× | 0.6% | PASS |
| file_reads | `oltp_read_only` | 245.91ms | 167.47ms | 0.7× | 1.4% | PASS |
| file_writes | `oltp_bulk_insert` | 260.69ms | 394.40ms | 1.5× | 1.0% | PASS |
| file_writes | `oltp_insert` | 25.35ms | 47.81ms | 1.9× | 1.0% | PASS |
| file_writes | `oltp_update_index` | 120.77ms | 170.47ms | 1.4× | 11.9% | PASS |
| file_writes | `oltp_update_non_index` | 102.43ms | 108.60ms | 1.1× | 4.4% | PASS |
| file_writes | `oltp_delete_insert` | 96.97ms | 125.63ms | 1.3× | 1.8% | PASS |
| file_writes | `oltp_write_only` | 89.84ms | 79.27ms | 0.9× | 13.6% | PASS |
| file_writes | `types_delete_insert` | 71.96ms | 67.63ms | 0.9× | 2.0% | PASS |
| file_writes | `oltp_read_write` | 148.10ms | 164.31ms | 1.1× | 5.3% | PASS |
| ac_reads | `oltp_point_select` | 58.72ms | 56.37ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_range_select` | 20.23ms | 16.30ms | 0.8× | 1.8% | PASS |
| ac_reads | `oltp_sum_range` | 18.45ms | 16.04ms | 0.9× | 1.7% | PASS |
| ac_reads | `oltp_order_range` | 3.95ms | 3.56ms | 0.9× | 4.0% | PASS |
| ac_reads | `oltp_distinct_range` | 4.88ms | 4.71ms | 1.0× | 3.2% | PASS |
| ac_reads | `oltp_index_scan` | 6.64ms | 8.29ms | 1.2× | 1.7% | PASS |
| ac_reads | `select_random_points` | 25.23ms | 24.21ms | 1.0× | 2.7% | PASS |
| ac_reads | `select_random_ranges` | 5.96ms | 7.18ms | 1.2× | 1.4% | PASS |
| ac_reads | `covering_index_scan` | 6.97ms | 6.70ms | 1.0× | 2.2% | PASS |
| ac_reads | `groupby_scan` | 35.67ms | 35.67ms | 1.0× | 1.3% | PASS |
| ac_reads | `index_join` | 12.65ms | 11.02ms | 0.9× | 2.4% | PASS |
| ac_reads | `index_join_scan` | 4.37ms | 5.80ms | 1.3× | 2.8% | PASS |
| ac_reads | `types_table_scan` | 1.07s | 1.20s | 1.1× | 0.5% | PASS |
| ac_reads | `table_scan` | 1.21s | 1.30s | 1.1× | 0.7% | PASS |
| ac_reads | `oltp_read_only` | 174.81ms | 167.52ms | 1.0× | 1.1% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.09ms | 57.45ms | 2.6× | 6.1% | PASS |
| ac_writes | `oltp_insert_ac` | 24.57ms | 68.91ms | 2.8× | 6.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.69ms | 82.39ms | 3.2× | 5.3% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.81ms | 65.67ms | 3.0× | 8.0% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.11ms | 73.67ms | 3.1× | 5.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.66ms | 73.34ms | 3.1× | 7.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.51ms | 64.39ms | 3.0× | 5.7% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.61ms | 79.93ms | 2.6× | 4.0% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 30.45ms | 30.42ms | 1.0× | 0.9% | PASS |
| mem_reads | `oltp_range_select` | 13.37ms | 11.84ms | 0.9× | 0.8% | PASS |
| mem_reads | `oltp_sum_range` | 12.77ms | 11.38ms | 0.9× | 0.9% | PASS |
| mem_reads | `oltp_order_range` | 2.96ms | 2.91ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 3.85ms | 3.89ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_index_scan` | 3.54ms | 5.19ms | 1.5× | 1.4% | PASS |
| mem_reads | `select_random_points` | 20.16ms | 18.98ms | 0.9× | 0.9% | PASS |
| mem_reads | `select_random_ranges` | 2.86ms | 4.53ms | 1.6× | 1.6% | PASS |
| mem_reads | `covering_index_scan` | 3.35ms | 3.87ms | 1.2× | 1.6% | PASS |
| mem_reads | `groupby_scan` | 32.76ms | 32.61ms | 1.0× | 0.5% | PASS |
| mem_reads | `index_join` | 10.38ms | 8.63ms | 0.8× | 1.5% | PASS |
| mem_reads | `index_join_scan` | 3.14ms | 5.14ms | 1.6× | 1.6% | PASS |
| mem_reads | `types_table_scan` | 998.32ms | 1.11s | 1.1× | 0.4% | PASS |
| mem_reads | `table_scan` | 1.16s | 1.22s | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_read_only` | 115.26ms | 114.96ms | 1.0× | 0.4% | PASS |
| mem_writes | `oltp_bulk_insert` | 182.94ms | 278.80ms | 1.5× | 0.4% | PASS |
| mem_writes | `oltp_insert` | 14.94ms | 32.09ms | 2.1× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 55.06ms | 124.55ms | 2.3× | 0.9% | PASS |
| mem_writes | `oltp_update_non_index` | 39.20ms | 72.17ms | 1.8× | 0.6% | PASS |
| mem_writes | `oltp_delete_insert` | 44.54ms | 88.73ms | 2.0× | 0.9% | PASS |
| mem_writes | `oltp_write_only` | 23.04ms | 53.29ms | 2.3× | 0.9% | FAIL |
| mem_writes | `types_delete_insert` | 30.98ms | 44.99ms | 1.5× | 0.7% | PASS |
| mem_writes | `oltp_read_write` | 77.80ms | 120.57ms | 1.5× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 61.38ms | 37.43ms | 0.6× | 0.7% | PASS |
| file_reads | `oltp_range_select` | 17.04ms | 12.96ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_sum_range` | 16.42ms | 12.53ms | 0.8× | 1.7% | PASS |
| file_reads | `oltp_order_range` | 3.34ms | 3.02ms | 0.9× | 1.9% | PASS |
| file_reads | `oltp_distinct_range` | 4.22ms | 3.98ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_index_scan` | 6.76ms | 6.08ms | 0.9× | 1.4% | PASS |
| file_reads | `select_random_points` | 24.02ms | 20.27ms | 0.8× | 1.3% | PASS |
| file_reads | `select_random_ranges` | 5.89ms | 5.28ms | 0.9× | 1.6% | PASS |
| file_reads | `covering_index_scan` | 6.48ms | 4.71ms | 0.7× | 1.6% | PASS |
| file_reads | `groupby_scan` | 33.33ms | 32.96ms | 1.0× | 1.0% | PASS |
| file_reads | `index_join` | 12.35ms | 9.45ms | 0.8× | 1.3% | PASS |
| file_reads | `index_join_scan` | 3.60ms | 5.39ms | 1.5× | 2.1% | PASS |
| file_reads | `types_table_scan` | 1.02s | 1.13s | 1.1× | 0.7% | PASS |
| file_reads | `table_scan` | 1.19s | 1.24s | 1.0× | 0.8% | PASS |
| file_reads | `oltp_read_only` | 169.09ms | 131.18ms | 0.8× | 1.0% | PASS |
| file_writes | `oltp_bulk_insert` | 259.55ms | 358.10ms | 1.4× | 1.7% | PASS |
| file_writes | `oltp_insert` | 30.24ms | 58.97ms | 2.0× | 0.9% | PASS |
| file_writes | `oltp_update_index` | 165.12ms | 221.99ms | 1.3× | 6.0% | PASS |
| file_writes | `oltp_update_non_index` | 146.78ms | 135.86ms | 0.9× | 4.1% | PASS |
| file_writes | `oltp_delete_insert` | 161.57ms | 159.68ms | 1.0× | 1.3% | PASS |
| file_writes | `oltp_write_only` | 121.07ms | 113.04ms | 0.9× | 3.2% | PASS |
| file_writes | `types_delete_insert` | 118.76ms | 92.66ms | 0.8× | 1.4% | PASS |
| file_writes | `oltp_read_write` | 183.39ms | 186.90ms | 1.0× | 3.0% | PASS |
| ac_reads | `oltp_point_select` | 41.01ms | 37.46ms | 0.9× | 1.0% | PASS |
| ac_reads | `oltp_range_select` | 14.77ms | 12.84ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_sum_range` | 14.20ms | 12.45ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_order_range` | 3.12ms | 2.98ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_distinct_range` | 4.01ms | 3.97ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_index_scan` | 4.86ms | 6.08ms | 1.3× | 1.2% | PASS |
| ac_reads | `select_random_points` | 22.00ms | 20.15ms | 0.9× | 0.8% | PASS |
| ac_reads | `select_random_ranges` | 4.00ms | 5.26ms | 1.3× | 1.5% | PASS |
| ac_reads | `covering_index_scan` | 4.54ms | 4.76ms | 1.0× | 1.2% | PASS |
| ac_reads | `groupby_scan` | 33.48ms | 33.14ms | 1.0× | 0.8% | PASS |
| ac_reads | `index_join` | 11.72ms | 9.62ms | 0.8× | 1.3% | PASS |
| ac_reads | `index_join_scan` | 3.50ms | 5.49ms | 1.6× | 1.4% | PASS |
| ac_reads | `types_table_scan` | 1.01s | 1.12s | 1.1× | 0.5% | PASS |
| ac_reads | `table_scan` | 1.20s | 1.24s | 1.0× | 2.3% | PASS |
| ac_reads | `oltp_read_only` | 131.97ms | 125.73ms | 1.0× | 0.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 30.98ms | 76.25ms | 2.5× | 3.7% | PASS |
| ac_writes | `oltp_insert_ac` | 33.15ms | 91.84ms | 2.8× | 3.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 34.61ms | 103.02ms | 3.0× | 3.9% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 30.89ms | 86.65ms | 2.8× | 5.0% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 33.08ms | 94.34ms | 2.9× | 4.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 32.60ms | 93.83ms | 2.9× | 5.5% | PASS |
| ac_writes | `types_delete_insert_ac` | 32.00ms | 86.61ms | 2.7× | 5.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 37.69ms | 102.92ms | 2.7× | 6.5% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 33.18ms | 40.80ms | 1.2× | 1.2% | PASS |
| mem_reads | `oltp_range_select` | 19.58ms | 21.62ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_sum_range` | 17.50ms | 20.68ms | 1.2× | 1.1% | PASS |
| mem_reads | `oltp_order_range` | 3.56ms | 3.97ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 4.56ms | 5.08ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 4.38ms | 6.00ms | 1.4× | 1.8% | PASS |
| mem_reads | `select_random_points` | 25.09ms | 30.68ms | 1.2× | 1.1% | PASS |
| mem_reads | `select_random_ranges` | 7.46ms | 8.94ms | 1.2× | 1.6% | PASS |
| mem_reads | `covering_index_scan` | 4.17ms | 4.27ms | 1.0× | 1.9% | PASS |
| mem_reads | `groupby_scan` | 36.45ms | 40.32ms | 1.1× | 0.9% | PASS |
| mem_reads | `index_join` | 7.87ms | 10.37ms | 1.3× | 1.3% | PASS |
| mem_reads | `index_join_scan` | 3.84ms | 5.50ms | 1.4× | 1.6% | PASS |
| mem_reads | `types_table_scan` | 1.04s | 1.20s | 1.2× | 0.3% | PASS |
| mem_reads | `table_scan` | 1.17s | 1.29s | 1.1× | 0.5% | PASS |
| mem_reads | `oltp_read_only` | 148.19ms | 172.85ms | 1.2× | 1.2% | PASS |
| mem_writes | `oltp_bulk_insert` | 242.78ms | 356.42ms | 1.5× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 18.58ms | 36.02ms | 1.9× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 64.91ms | 129.47ms | 2.0× | 1.0% | PASS |
| mem_writes | `oltp_update_non_index` | 49.51ms | 87.00ms | 1.8× | 0.9% | PASS |
| mem_writes | `oltp_delete_insert` | 48.10ms | 99.09ms | 2.1× | 1.1% | PASS |
| mem_writes | `oltp_write_only` | 26.23ms | 61.16ms | 2.3× | 1.2% | FAIL |
| mem_writes | `types_delete_insert` | 31.82ms | 54.93ms | 1.7× | 0.8% | PASS |
| mem_writes | `oltp_read_write` | 99.53ms | 165.11ms | 1.7× | 1.3% | PASS |
| file_reads | `oltp_point_select` | 102.26ms | 58.88ms | 0.6× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 27.09ms | 23.56ms | 0.9× | 1.4% | PASS |
| file_reads | `oltp_sum_range` | 25.11ms | 22.78ms | 0.9× | 1.1% | PASS |
| file_reads | `oltp_order_range` | 4.56ms | 4.25ms | 0.9× | 0.8% | PASS |
| file_reads | `oltp_distinct_range` | 5.65ms | 5.40ms | 1.0× | 1.1% | PASS |
| file_reads | `oltp_index_scan` | 11.88ms | 8.18ms | 0.7× | 1.1% | PASS |
| file_reads | `select_random_points` | 34.82ms | 34.15ms | 1.0× | 1.3% | PASS |
| file_reads | `select_random_ranges` | 15.22ms | 11.18ms | 0.7× | 1.4% | PASS |
| file_reads | `covering_index_scan` | 11.48ms | 6.40ms | 0.6× | 1.6% | PASS |
| file_reads | `groupby_scan` | 37.84ms | 40.60ms | 1.1× | 1.1% | PASS |
| file_reads | `index_join` | 12.23ms | 12.25ms | 1.0× | 1.2% | PASS |
| file_reads | `index_join_scan` | 4.90ms | 5.90ms | 1.2× | 2.0% | PASS |
| file_reads | `types_table_scan` | 1.04s | 1.20s | 1.2× | 0.4% | PASS |
| file_reads | `table_scan` | 1.18s | 1.29s | 1.1× | 0.6% | PASS |
| file_reads | `oltp_read_only` | 254.22ms | 200.98ms | 0.8× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 256.05ms | 369.94ms | 1.4× | 1.0% | PASS |
| file_writes | `oltp_insert` | 25.83ms | 42.39ms | 1.6× | 1.5% | PASS |
| file_writes | `oltp_update_index` | 96.22ms | 144.80ms | 1.5× | 1.3% | PASS |
| file_writes | `oltp_update_non_index` | 76.86ms | 100.84ms | 1.3× | 1.6% | PASS |
| file_writes | `oltp_delete_insert` | 76.03ms | 111.94ms | 1.5× | 1.3% | PASS |
| file_writes | `oltp_write_only` | 51.87ms | 72.21ms | 1.4× | 1.8% | PASS |
| file_writes | `types_delete_insert` | 49.68ms | 61.93ms | 1.2× | 1.8% | PASS |
| file_writes | `oltp_read_write` | 128.05ms | 175.84ms | 1.4× | 1.5% | PASS |
| ac_reads | `oltp_point_select` | 55.66ms | 58.95ms | 1.1× | 1.1% | PASS |
| ac_reads | `oltp_range_select` | 22.05ms | 23.49ms | 1.1× | 1.3% | PASS |
| ac_reads | `oltp_sum_range` | 20.16ms | 22.79ms | 1.1× | 1.1% | PASS |
| ac_reads | `oltp_order_range` | 4.02ms | 4.27ms | 1.1× | 1.6% | PASS |
| ac_reads | `oltp_distinct_range` | 5.05ms | 5.41ms | 1.1× | 1.2% | PASS |
| ac_reads | `oltp_index_scan` | 6.93ms | 8.24ms | 1.2× | 1.7% | PASS |
| ac_reads | `select_random_points` | 28.51ms | 34.06ms | 1.2× | 0.9% | PASS |
| ac_reads | `select_random_ranges` | 10.11ms | 11.20ms | 1.1× | 1.1% | PASS |
| ac_reads | `covering_index_scan` | 6.64ms | 6.44ms | 1.0× | 1.5% | PASS |
| ac_reads | `groupby_scan` | 37.14ms | 40.70ms | 1.1× | 0.9% | PASS |
| ac_reads | `index_join` | 9.49ms | 12.22ms | 1.3× | 1.3% | PASS |
| ac_reads | `index_join_scan` | 4.35ms | 5.97ms | 1.4× | 1.7% | PASS |
| ac_reads | `types_table_scan` | 1.04s | 1.20s | 1.2× | 0.6% | PASS |
| ac_reads | `table_scan` | 1.18s | 1.29s | 1.1× | 0.6% | PASS |
| ac_reads | `oltp_read_only` | 183.85ms | 201.02ms | 1.1× | 1.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.42ms | 57.81ms | 2.7× | 5.3% | PASS |
| ac_writes | `oltp_insert_ac` | 23.77ms | 73.62ms | 3.1× | 5.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.11ms | 84.20ms | 3.4× | 5.0% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.61ms | 67.46ms | 3.0× | 7.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.95ms | 75.27ms | 3.3× | 4.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.46ms | 75.19ms | 3.2× | 6.3% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.82ms | 66.71ms | 3.2× | 7.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.96ms | 82.76ms | 2.7× | 5.4% | PASS |

</details>

</details>

## Version-control latency

Wall time: 1m 25s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 56.34ms | 130.00ms | 43.3% | 0.4% | PASS |
| `status_dirty_many_tables` | 59.22ms | 130.00ms | 45.6% | 0.4% | PASS |
| `diff_regular_working_one_table` | 53.47ms | 120.00ms | 44.6% | 0.6% | PASS |
| `diff_regular_working_many_tables` | 62.00ms | 140.00ms | 44.3% | 0.4% | PASS |
| `diff_stat_working_many_tables` | 62.07ms | 140.00ms | 44.3% | 0.4% | PASS |
| `diff_schema_working_many_tables` | 62.39ms | 140.00ms | 44.6% | 0.4% | PASS |
| `branch_list_many_branches` | 13.51ms | 35.00ms | 38.6% | 0.9% | PASS |
| `branch_create_delete` | 14.91ms | 40.00ms | 37.3% | 1.0% | PASS |
| `checkout_branch_clean` | 37.67ms | 150.00ms | 25.1% | 1.0% | PASS |
| `merge_data_no_conflicts` | 17.33ms | 50.00ms | 34.7% | 1.3% | PASS |
| `merge_schema_no_conflicts` | 13.08ms | 35.00ms | 37.4% | 1.3% | PASS |
| `merge_data_conflicts` | 19.27ms | 180.00ms | 10.7% | 0.9% | PASS |
| `merge_data_conflicts_with_resolve` | 19.36ms | 180.00ms | 10.8% | 0.8% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
