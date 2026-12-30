# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-30 18:49 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/52799805335)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 10.43s | 11.25s | 1.1× | 1.5% | **PASS** |
| Writes | 2.21s | 3.83s | 1.7× | 1.3% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 11.29s | 11.47s | 1.0× | 1.4% | **PASS** |
| Writes | 3.11s | 4.20s | 1.4× | 1.7% | **PASS** |
| Autocommit writes | 786.40ms | 2.39s | 3.0× | 6.1% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 2.39s | 2.66s | 1.1× | 1.4% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.90s | 2.90s | 1.0× | 1.9% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.59s | 2.82s | 1.1× | 1.5% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 2.54s | 2.87s | 1.1× | 1.3% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 428.28ms | 746.38ms | 1.7× | 1.1% | **FAIL** |
| In-memory | Writes | textpk | 8 | 55 | 607.71ms | 1.06s | 1.8× | 1.7% | **FAIL** |
| In-memory | Writes | blobpk | 8 | 55 | 591.92ms | 1.03s | 1.7× | 1.6% | **FAIL** |
| In-memory | Writes | compositepk | 8 | 55 | 582.27ms | 992.56ms | 1.7× | 1.0% | **FAIL** |
| File-backed | Reads | int | 15 | 55 | 2.62s | 2.72s | 1.0× | 1.4% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 3.03s | 2.92s | 1.0× | 1.5% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.86s | 2.90s | 1.0× | 1.3% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.78s | 2.94s | 1.1× | 1.4% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 591.43ms | 815.35ms | 1.4× | 1.7% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 942.47ms | 1.17s | 1.2× | 4.2% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 816.73ms | 1.13s | 1.4× | 1.9% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 757.39ms | 1.08s | 1.4× | 1.4% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 2.47s | 2.72s | 1.1× | 1.4% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 2.84s | 2.91s | 1.0× | 1.9% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.68s | 2.88s | 1.1× | 1.6% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 2.65s | 2.94s | 1.1× | 1.2% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 196.49ms | 607.23ms | 3.1× | 8.0% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 208.72ms | 618.03ms | 3.0× | 6.3% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 193.80ms | 576.98ms | 3.0× | 5.0% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 187.39ms | 582.81ms | 3.1× | 5.8% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 23.46ms | 30.02ms | 1.3× | 1.7% | PASS |
| mem_reads | `oltp_range_select` | 10.97ms | 11.64ms | 1.1× | 2.1% | PASS |
| mem_reads | `oltp_sum_range` | 9.34ms | 11.15ms | 1.2× | 1.5% | PASS |
| mem_reads | `oltp_order_range` | 2.65ms | 2.88ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 3.58ms | 4.00ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.75ms | 5.11ms | 1.4× | 2.0% | PASS |
| mem_reads | `select_random_points` | 9.43ms | 10.76ms | 1.1× | 2.3% | PASS |
| mem_reads | `select_random_ranges` | 2.85ms | 3.90ms | 1.4× | 2.4% | PASS |
| mem_reads | `covering_index_scan` | 4.16ms | 4.18ms | 1.0× | 1.3% | PASS |
| mem_reads | `groupby_scan` | 30.71ms | 33.70ms | 1.1× | 0.7% | PASS |
| mem_reads | `index_join` | 5.81ms | 7.77ms | 1.3× | 1.0% | PASS |
| mem_reads | `index_join_scan` | 3.22ms | 4.36ms | 1.4× | 2.7% | PASS |
| mem_reads | `types_table_scan` | 1.03s | 1.16s | 1.1× | 0.5% | PASS |
| mem_reads | `table_scan` | 1.15s | 1.26s | 1.1× | 0.6% | PASS |
| mem_reads | `oltp_read_only` | 103.97ms | 119.77ms | 1.2× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 175.26ms | 275.56ms | 1.6× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 14.87ms | 28.25ms | 1.9× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 48.75ms | 98.63ms | 2.0× | 1.3% | PASS |
| mem_writes | `oltp_update_non_index` | 33.72ms | 62.36ms | 1.8× | 1.0% | PASS |
| mem_writes | `oltp_delete_insert` | 43.11ms | 76.64ms | 1.8× | 1.1% | PASS |
| mem_writes | `oltp_write_only` | 21.17ms | 49.04ms | 2.3× | 1.1% | FAIL |
| mem_writes | `types_delete_insert` | 24.37ms | 40.99ms | 1.7× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 67.02ms | 114.91ms | 1.7× | 1.3% | PASS |
| file_reads | `oltp_point_select` | 91.78ms | 47.28ms | 0.5× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 18.22ms | 13.53ms | 0.7× | 2.4% | PASS |
| file_reads | `oltp_sum_range` | 17.23ms | 13.14ms | 0.8× | 1.8% | PASS |
| file_reads | `oltp_order_range` | 3.48ms | 3.14ms | 0.9× | 2.0% | PASS |
| file_reads | `oltp_distinct_range` | 4.47ms | 4.26ms | 1.0× | 1.2% | PASS |
| file_reads | `oltp_index_scan` | 10.95ms | 7.22ms | 0.7× | 1.3% | PASS |
| file_reads | `select_random_points` | 17.48ms | 12.57ms | 0.7× | 2.5% | PASS |
| file_reads | `select_random_ranges` | 9.85ms | 5.75ms | 0.6× | 1.4% | PASS |
| file_reads | `covering_index_scan` | 11.31ms | 6.23ms | 0.6× | 1.7% | PASS |
| file_reads | `groupby_scan` | 31.88ms | 34.20ms | 1.1× | 0.8% | PASS |
| file_reads | `index_join` | 9.68ms | 9.22ms | 1.0× | 1.5% | PASS |
| file_reads | `index_join_scan` | 4.18ms | 4.68ms | 1.1× | 1.7% | PASS |
| file_reads | `types_table_scan` | 1.03s | 1.16s | 1.1× | 0.6% | PASS |
| file_reads | `table_scan` | 1.15s | 1.25s | 1.1× | 0.6% | PASS |
| file_reads | `oltp_read_only` | 204.32ms | 146.32ms | 0.7× | 0.8% | PASS |
| file_writes | `oltp_bulk_insert` | 188.98ms | 284.61ms | 1.5× | 0.9% | PASS |
| file_writes | `oltp_insert` | 21.73ms | 31.43ms | 1.4× | 1.8% | PASS |
| file_writes | `oltp_update_index` | 76.40ms | 112.26ms | 1.5× | 1.4% | PASS |
| file_writes | `oltp_update_non_index` | 58.40ms | 74.81ms | 1.3× | 1.4% | PASS |
| file_writes | `oltp_delete_insert` | 67.47ms | 88.44ms | 1.3× | 1.9% | PASS |
| file_writes | `oltp_write_only` | 45.03ms | 57.10ms | 1.3× | 2.0% | PASS |
| file_writes | `types_delete_insert` | 40.19ms | 43.79ms | 1.1× | 1.7% | PASS |
| file_writes | `oltp_read_write` | 93.23ms | 122.91ms | 1.3× | 1.9% | PASS |
| ac_reads | `oltp_point_select` | 45.71ms | 47.22ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_range_select` | 13.48ms | 13.60ms | 1.0× | 2.0% | PASS |
| ac_reads | `oltp_sum_range` | 12.09ms | 13.17ms | 1.1× | 2.0% | PASS |
| ac_reads | `oltp_order_range` | 2.99ms | 3.17ms | 1.1× | 1.4% | PASS |
| ac_reads | `oltp_distinct_range` | 3.93ms | 4.26ms | 1.1× | 1.4% | PASS |
| ac_reads | `oltp_index_scan` | 6.17ms | 7.16ms | 1.2× | 1.2% | PASS |
| ac_reads | `select_random_points` | 12.28ms | 12.64ms | 1.0× | 2.8% | PASS |
| ac_reads | `select_random_ranges` | 5.21ms | 5.74ms | 1.1× | 2.1% | PASS |
| ac_reads | `covering_index_scan` | 6.49ms | 6.27ms | 1.0× | 1.6% | PASS |
| ac_reads | `groupby_scan` | 31.24ms | 34.18ms | 1.1× | 0.9% | PASS |
| ac_reads | `index_join` | 7.18ms | 9.29ms | 1.3× | 1.9% | PASS |
| ac_reads | `index_join_scan` | 3.63ms | 4.70ms | 1.3× | 1.6% | PASS |
| ac_reads | `types_table_scan` | 1.03s | 1.16s | 1.1× | 0.5% | PASS |
| ac_reads | `table_scan` | 1.15s | 1.25s | 1.1× | 0.6% | PASS |
| ac_reads | `oltp_read_only` | 136.85ms | 146.49ms | 1.1× | 1.1% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.40ms | 60.42ms | 2.7× | 7.6% | PASS |
| ac_writes | `oltp_insert_ac` | 24.14ms | 75.53ms | 3.1× | 8.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.54ms | 87.00ms | 3.3× | 4.9% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.56ms | 69.75ms | 3.1× | 9.0% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.72ms | 80.55ms | 3.3× | 7.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.11ms | 77.79ms | 3.1× | 7.7% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.90ms | 71.02ms | 3.2× | 9.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.12ms | 85.16ms | 2.9× | 9.0% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 38.95ms | 40.12ms | 1.0× | 3.5% | PASS |
| mem_reads | `oltp_range_select` | 17.54ms | 14.46ms | 0.8× | 1.8% | PASS |
| mem_reads | `oltp_sum_range` | 15.50ms | 13.87ms | 0.9× | 2.1% | PASS |
| mem_reads | `oltp_order_range` | 3.37ms | 3.29ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 4.33ms | 4.41ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_index_scan` | 4.01ms | 6.32ms | 1.6× | 1.9% | PASS |
| mem_reads | `select_random_points` | 23.48ms | 21.30ms | 0.9× | 3.3% | PASS |
| mem_reads | `select_random_ranges` | 3.61ms | 5.33ms | 1.5× | 2.2% | PASS |
| mem_reads | `covering_index_scan` | 4.22ms | 4.88ms | 1.2× | 1.6% | PASS |
| mem_reads | `groupby_scan` | 34.98ms | 35.51ms | 1.0× | 1.2% | PASS |
| mem_reads | `index_join` | 10.69ms | 9.59ms | 0.9× | 2.0% | PASS |
| mem_reads | `index_join_scan` | 3.88ms | 5.38ms | 1.4× | 2.9% | PASS |
| mem_reads | `types_table_scan` | 1.19s | 1.23s | 1.0× | 1.7% | PASS |
| mem_reads | `table_scan` | 1.41s | 1.35s | 1.0× | 0.7% | PASS |
| mem_reads | `oltp_read_only` | 146.88ms | 144.36ms | 1.0× | 2.2% | PASS |
| mem_writes | `oltp_bulk_insert` | 235.59ms | 374.82ms | 1.6× | 1.3% | PASS |
| mem_writes | `oltp_insert` | 17.70ms | 40.50ms | 2.3× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 66.64ms | 152.58ms | 2.3× | 1.6% | PASS |
| mem_writes | `oltp_update_non_index` | 50.09ms | 93.44ms | 1.9× | 2.0% | PASS |
| mem_writes | `oltp_delete_insert` | 55.77ms | 112.04ms | 2.0× | 1.5% | PASS |
| mem_writes | `oltp_write_only` | 29.09ms | 68.12ms | 2.3× | 1.9% | FAIL |
| mem_writes | `types_delete_insert` | 40.51ms | 60.52ms | 1.5× | 1.9% | PASS |
| mem_writes | `oltp_read_write` | 112.30ms | 162.25ms | 1.4× | 2.0% | PASS |
| file_reads | `oltp_point_select` | 109.85ms | 58.38ms | 0.5× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 26.32ms | 16.75ms | 0.6× | 1.3% | PASS |
| file_reads | `oltp_sum_range` | 24.39ms | 16.57ms | 0.7× | 1.5% | PASS |
| file_reads | `oltp_order_range` | 4.41ms | 3.60ms | 0.8× | 1.4% | PASS |
| file_reads | `oltp_distinct_range` | 5.46ms | 4.71ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_index_scan` | 11.58ms | 8.51ms | 0.7× | 1.5% | PASS |
| file_reads | `select_random_points` | 31.02ms | 24.07ms | 0.8× | 2.5% | PASS |
| file_reads | `select_random_ranges` | 10.54ms | 7.19ms | 0.7× | 1.4% | PASS |
| file_reads | `covering_index_scan` | 11.69ms | 6.79ms | 0.6× | 1.6% | PASS |
| file_reads | `groupby_scan` | 36.17ms | 35.91ms | 1.0× | 0.7% | PASS |
| file_reads | `index_join` | 15.89ms | 11.47ms | 0.7× | 2.9% | PASS |
| file_reads | `index_join_scan` | 4.85ms | 5.90ms | 1.2× | 3.5% | PASS |
| file_reads | `types_table_scan` | 1.14s | 1.22s | 1.1× | 2.4% | PASS |
| file_reads | `table_scan` | 1.35s | 1.33s | 1.0× | 1.9% | PASS |
| file_reads | `oltp_read_only` | 252.42ms | 172.81ms | 0.7× | 1.6% | PASS |
| file_writes | `oltp_bulk_insert` | 259.65ms | 393.54ms | 1.5× | 0.9% | PASS |
| file_writes | `oltp_insert` | 26.17ms | 48.47ms | 1.9× | 1.8% | PASS |
| file_writes | `oltp_update_index` | 141.75ms | 175.86ms | 1.2× | 6.6% | PASS |
| file_writes | `oltp_update_non_index` | 101.13ms | 109.05ms | 1.1× | 8.8% | PASS |
| file_writes | `oltp_delete_insert` | 97.78ms | 125.97ms | 1.3× | 1.7% | PASS |
| file_writes | `oltp_write_only` | 90.09ms | 80.24ms | 0.9× | 9.9% | PASS |
| file_writes | `types_delete_insert` | 74.07ms | 68.26ms | 0.9× | 1.9% | PASS |
| file_writes | `oltp_read_write` | 151.82ms | 167.79ms | 1.1× | 6.9% | PASS |
| ac_reads | `oltp_point_select` | 60.55ms | 57.35ms | 0.9× | 1.8% | PASS |
| ac_reads | `oltp_range_select` | 20.61ms | 16.52ms | 0.8× | 2.1% | PASS |
| ac_reads | `oltp_sum_range` | 18.56ms | 16.16ms | 0.9× | 2.7% | PASS |
| ac_reads | `oltp_order_range` | 3.93ms | 3.59ms | 0.9× | 1.6% | PASS |
| ac_reads | `oltp_distinct_range` | 4.92ms | 4.74ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_index_scan` | 6.86ms | 8.46ms | 1.2× | 1.7% | PASS |
| ac_reads | `select_random_points` | 26.50ms | 23.99ms | 0.9× | 2.9% | PASS |
| ac_reads | `select_random_ranges` | 6.01ms | 7.21ms | 1.2× | 1.4% | PASS |
| ac_reads | `covering_index_scan` | 7.02ms | 6.78ms | 1.0× | 1.9% | PASS |
| ac_reads | `groupby_scan` | 35.43ms | 35.95ms | 1.0× | 1.1% | PASS |
| ac_reads | `index_join` | 13.10ms | 11.32ms | 0.9× | 3.4% | PASS |
| ac_reads | `index_join_scan` | 4.36ms | 5.91ms | 1.4× | 3.0% | PASS |
| ac_reads | `types_table_scan` | 1.18s | 1.22s | 1.0× | 3.9% | PASS |
| ac_reads | `table_scan` | 1.26s | 1.31s | 1.0× | 3.9% | PASS |
| ac_reads | `oltp_read_only` | 181.74ms | 172.82ms | 1.0× | 1.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 23.23ms | 61.56ms | 2.6× | 7.0% | PASS |
| ac_writes | `oltp_insert_ac` | 26.52ms | 76.03ms | 2.9× | 7.6% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.65ms | 89.64ms | 3.2× | 5.9% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.98ms | 71.56ms | 3.1× | 6.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 26.20ms | 80.87ms | 3.1× | 5.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 26.30ms | 80.56ms | 3.1× | 6.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 24.09ms | 71.77ms | 3.0× | 10.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.74ms | 86.05ms | 2.7× | 5.8% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 35.96ms | 38.15ms | 1.1× | 1.9% | PASS |
| mem_reads | `oltp_range_select` | 16.79ms | 14.09ms | 0.8× | 1.8% | PASS |
| mem_reads | `oltp_sum_range` | 15.19ms | 13.43ms | 0.9× | 1.5% | PASS |
| mem_reads | `oltp_order_range` | 3.33ms | 3.26ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 4.28ms | 4.38ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 4.00ms | 6.12ms | 1.5× | 2.0% | PASS |
| mem_reads | `select_random_points` | 22.34ms | 20.37ms | 0.9× | 2.0% | PASS |
| mem_reads | `select_random_ranges` | 3.46ms | 5.30ms | 1.5× | 1.4% | PASS |
| mem_reads | `covering_index_scan` | 4.16ms | 4.67ms | 1.1× | 1.5% | PASS |
| mem_reads | `groupby_scan` | 34.54ms | 34.71ms | 1.0× | 0.7% | PASS |
| mem_reads | `index_join` | 10.46ms | 9.31ms | 0.9× | 2.0% | PASS |
| mem_reads | `index_join_scan` | 3.82ms | 5.21ms | 1.4× | 2.2% | PASS |
| mem_reads | `types_table_scan` | 1.07s | 1.21s | 1.1× | 1.0% | PASS |
| mem_reads | `table_scan` | 1.22s | 1.31s | 1.1× | 0.9% | PASS |
| mem_reads | `oltp_read_only` | 140.74ms | 140.56ms | 1.0× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 237.98ms | 372.57ms | 1.6× | 1.1% | PASS |
| mem_writes | `oltp_insert` | 18.19ms | 40.34ms | 2.2× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 65.41ms | 147.00ms | 2.2× | 1.8% | PASS |
| mem_writes | `oltp_update_non_index` | 48.85ms | 89.20ms | 1.8× | 1.9% | PASS |
| mem_writes | `oltp_delete_insert` | 53.12ms | 108.53ms | 2.0× | 1.8% | PASS |
| mem_writes | `oltp_write_only` | 27.85ms | 65.45ms | 2.4× | 1.5% | FAIL |
| mem_writes | `types_delete_insert` | 39.31ms | 58.08ms | 1.5× | 1.4% | PASS |
| mem_writes | `oltp_read_write` | 101.21ms | 150.10ms | 1.5× | 2.0% | PASS |
| file_reads | `oltp_point_select` | 106.40ms | 56.64ms | 0.5× | 1.1% | PASS |
| file_reads | `oltp_range_select` | 24.42ms | 16.10ms | 0.7× | 2.1% | PASS |
| file_reads | `oltp_sum_range` | 22.95ms | 15.55ms | 0.7× | 1.7% | PASS |
| file_reads | `oltp_order_range` | 4.21ms | 3.51ms | 0.8× | 1.0% | PASS |
| file_reads | `oltp_distinct_range` | 5.20ms | 4.64ms | 0.9× | 1.8% | PASS |
| file_reads | `oltp_index_scan` | 11.30ms | 8.25ms | 0.7× | 1.3% | PASS |
| file_reads | `select_random_points` | 30.55ms | 23.21ms | 0.8× | 2.5% | PASS |
| file_reads | `select_random_ranges` | 10.47ms | 7.21ms | 0.7× | 1.2% | PASS |
| file_reads | `covering_index_scan` | 11.43ms | 6.70ms | 0.6× | 1.3% | PASS |
| file_reads | `groupby_scan` | 35.74ms | 35.12ms | 1.0× | 0.8% | PASS |
| file_reads | `index_join` | 14.92ms | 10.85ms | 0.7× | 2.7% | PASS |
| file_reads | `index_join_scan` | 4.79ms | 5.59ms | 1.2× | 2.2% | PASS |
| file_reads | `types_table_scan` | 1.09s | 1.22s | 1.1× | 1.0% | PASS |
| file_reads | `table_scan` | 1.24s | 1.32s | 1.1× | 1.1% | PASS |
| file_reads | `oltp_read_only` | 248.22ms | 168.95ms | 0.7× | 1.2% | PASS |
| file_writes | `oltp_bulk_insert` | 257.21ms | 387.04ms | 1.5× | 0.9% | PASS |
| file_writes | `oltp_insert` | 25.42ms | 47.75ms | 1.9× | 1.0% | PASS |
| file_writes | `oltp_update_index` | 99.07ms | 162.98ms | 1.6× | 1.6% | PASS |
| file_writes | `oltp_update_non_index` | 86.40ms | 103.77ms | 1.2× | 8.7% | PASS |
| file_writes | `oltp_delete_insert` | 89.60ms | 123.65ms | 1.4× | 2.0% | PASS |
| file_writes | `oltp_write_only` | 58.91ms | 77.90ms | 1.3× | 2.0% | PASS |
| file_writes | `types_delete_insert` | 66.00ms | 66.12ms | 1.0× | 1.7% | PASS |
| file_writes | `oltp_read_write` | 134.12ms | 162.81ms | 1.2× | 2.0% | PASS |
| ac_reads | `oltp_point_select` | 59.37ms | 56.50ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_range_select` | 19.92ms | 16.06ms | 0.8× | 1.7% | PASS |
| ac_reads | `oltp_sum_range` | 18.10ms | 15.61ms | 0.9× | 1.7% | PASS |
| ac_reads | `oltp_order_range` | 3.71ms | 3.51ms | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_distinct_range` | 4.68ms | 4.64ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_index_scan` | 6.67ms | 8.17ms | 1.2× | 1.6% | PASS |
| ac_reads | `select_random_points` | 25.39ms | 23.34ms | 0.9× | 3.0% | PASS |
| ac_reads | `select_random_ranges` | 5.84ms | 7.17ms | 1.2× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 6.86ms | 6.65ms | 1.0× | 2.3% | PASS |
| ac_reads | `groupby_scan` | 35.23ms | 35.16ms | 1.0× | 0.9% | PASS |
| ac_reads | `index_join` | 12.52ms | 10.76ms | 0.9× | 2.3% | PASS |
| ac_reads | `index_join_scan` | 4.31ms | 5.56ms | 1.3× | 1.6% | PASS |
| ac_reads | `types_table_scan` | 1.08s | 1.21s | 1.1× | 0.8% | PASS |
| ac_reads | `table_scan` | 1.23s | 1.31s | 1.1× | 1.0% | PASS |
| ac_reads | `oltp_read_only` | 175.35ms | 168.40ms | 1.0× | 1.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.46ms | 56.80ms | 2.6× | 3.0% | PASS |
| ac_writes | `oltp_insert_ac` | 24.37ms | 72.75ms | 3.0× | 5.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.07ms | 82.33ms | 3.3× | 4.9% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.15ms | 66.06ms | 3.1× | 5.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.89ms | 74.38ms | 3.1× | 4.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.68ms | 75.80ms | 3.1× | 4.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.38ms | 67.85ms | 3.0× | 10.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.80ms | 81.03ms | 2.6× | 5.6% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 32.77ms | 41.06ms | 1.3× | 1.6% | PASS |
| mem_reads | `oltp_range_select` | 19.41ms | 21.56ms | 1.1× | 2.0% | PASS |
| mem_reads | `oltp_sum_range` | 17.45ms | 20.66ms | 1.2× | 1.3% | PASS |
| mem_reads | `oltp_order_range` | 3.64ms | 3.98ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 4.62ms | 5.16ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_index_scan` | 4.40ms | 6.01ms | 1.4× | 1.9% | PASS |
| mem_reads | `select_random_points` | 25.43ms | 30.74ms | 1.2× | 1.5% | PASS |
| mem_reads | `select_random_ranges` | 7.53ms | 9.05ms | 1.2× | 1.3% | PASS |
| mem_reads | `covering_index_scan` | 4.17ms | 4.28ms | 1.0× | 1.7% | PASS |
| mem_reads | `groupby_scan` | 36.45ms | 40.43ms | 1.1× | 0.9% | PASS |
| mem_reads | `index_join` | 7.91ms | 10.49ms | 1.3× | 1.2% | PASS |
| mem_reads | `index_join_scan` | 3.99ms | 5.53ms | 1.4× | 1.5% | PASS |
| mem_reads | `types_table_scan` | 1.04s | 1.20s | 1.2× | 0.5% | PASS |
| mem_reads | `table_scan` | 1.18s | 1.30s | 1.1× | 0.4% | PASS |
| mem_reads | `oltp_read_only` | 151.25ms | 175.04ms | 1.2× | 1.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 243.47ms | 356.86ms | 1.5× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 18.53ms | 36.05ms | 1.9× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 64.66ms | 130.76ms | 2.0× | 1.6% | PASS |
| mem_writes | `oltp_update_non_index` | 49.39ms | 87.45ms | 1.8× | 1.0% | PASS |
| mem_writes | `oltp_delete_insert` | 48.20ms | 98.94ms | 2.1× | 0.9% | PASS |
| mem_writes | `oltp_write_only` | 26.10ms | 61.43ms | 2.4× | 1.0% | FAIL |
| mem_writes | `types_delete_insert` | 31.87ms | 55.40ms | 1.7× | 1.6% | PASS |
| mem_writes | `oltp_read_write` | 100.05ms | 165.66ms | 1.7× | 1.1% | PASS |
| file_reads | `oltp_point_select` | 102.11ms | 59.26ms | 0.6× | 1.1% | PASS |
| file_reads | `oltp_range_select` | 26.46ms | 23.48ms | 0.9× | 1.8% | PASS |
| file_reads | `oltp_sum_range` | 25.02ms | 22.87ms | 0.9× | 1.8% | PASS |
| file_reads | `oltp_order_range` | 4.54ms | 4.26ms | 0.9× | 2.0% | PASS |
| file_reads | `oltp_distinct_range` | 5.51ms | 5.44ms | 1.0× | 1.4% | PASS |
| file_reads | `oltp_index_scan` | 11.42ms | 8.21ms | 0.7× | 1.1% | PASS |
| file_reads | `select_random_points` | 34.29ms | 34.16ms | 1.0× | 2.0% | PASS |
| file_reads | `select_random_ranges` | 14.96ms | 11.25ms | 0.8× | 1.4% | PASS |
| file_reads | `covering_index_scan` | 11.16ms | 6.42ms | 0.6× | 1.2% | PASS |
| file_reads | `groupby_scan` | 37.87ms | 40.59ms | 1.1× | 1.2% | PASS |
| file_reads | `index_join` | 12.07ms | 12.34ms | 1.0× | 1.7% | PASS |
| file_reads | `index_join_scan` | 4.97ms | 5.88ms | 1.2× | 1.5% | PASS |
| file_reads | `types_table_scan` | 1.05s | 1.20s | 1.1× | 0.6% | PASS |
| file_reads | `table_scan` | 1.19s | 1.30s | 1.1× | 0.9% | PASS |
| file_reads | `oltp_read_only` | 256.35ms | 203.18ms | 0.8× | 1.3% | PASS |
| file_writes | `oltp_bulk_insert` | 257.23ms | 368.99ms | 1.4× | 1.0% | PASS |
| file_writes | `oltp_insert` | 25.64ms | 42.39ms | 1.7× | 1.7% | PASS |
| file_writes | `oltp_update_index` | 95.10ms | 145.75ms | 1.5× | 1.4% | PASS |
| file_writes | `oltp_update_non_index` | 76.15ms | 100.71ms | 1.3× | 1.2% | PASS |
| file_writes | `oltp_delete_insert` | 75.79ms | 111.69ms | 1.5× | 1.3% | PASS |
| file_writes | `oltp_write_only` | 50.48ms | 72.15ms | 1.4× | 1.7% | PASS |
| file_writes | `types_delete_insert` | 49.45ms | 62.62ms | 1.3× | 1.8% | PASS |
| file_writes | `oltp_read_write` | 127.54ms | 178.50ms | 1.4× | 1.5% | PASS |
| ac_reads | `oltp_point_select` | 56.02ms | 59.23ms | 1.1× | 1.1% | PASS |
| ac_reads | `oltp_range_select` | 22.14ms | 23.46ms | 1.1× | 1.2% | PASS |
| ac_reads | `oltp_sum_range` | 20.30ms | 22.93ms | 1.1× | 0.8% | PASS |
| ac_reads | `oltp_order_range` | 4.07ms | 4.26ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_distinct_range` | 5.07ms | 5.45ms | 1.1× | 0.9% | PASS |
| ac_reads | `oltp_index_scan` | 7.03ms | 8.24ms | 1.2× | 1.3% | PASS |
| ac_reads | `select_random_points` | 28.87ms | 34.13ms | 1.2× | 1.5% | PASS |
| ac_reads | `select_random_ranges` | 10.20ms | 11.23ms | 1.1× | 1.3% | PASS |
| ac_reads | `covering_index_scan` | 6.74ms | 6.41ms | 1.0× | 1.3% | PASS |
| ac_reads | `groupby_scan` | 37.23ms | 40.61ms | 1.1× | 0.9% | PASS |
| ac_reads | `index_join` | 9.59ms | 12.32ms | 1.3× | 1.2% | PASS |
| ac_reads | `index_join_scan` | 4.45ms | 5.86ms | 1.3× | 1.8% | PASS |
| ac_reads | `types_table_scan` | 1.05s | 1.20s | 1.1× | 0.7% | PASS |
| ac_reads | `table_scan` | 1.19s | 1.30s | 1.1× | 0.6% | PASS |
| ac_reads | `oltp_read_only` | 189.94ms | 204.83ms | 1.1× | 1.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.49ms | 57.74ms | 2.8× | 5.7% | PASS |
| ac_writes | `oltp_insert_ac` | 22.95ms | 72.23ms | 3.1× | 5.8% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.24ms | 84.03ms | 3.3× | 4.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.75ms | 66.95ms | 2.9× | 6.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.21ms | 75.65ms | 3.4× | 4.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.98ms | 76.55ms | 3.2× | 6.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.31ms | 66.14ms | 3.3× | 6.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.46ms | 83.51ms | 2.8× | 5.3% | PASS |

</details>

</details>

## Version-control latency

Wall time: 2m 5s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 91.64ms | 130.00ms | 70.5% | 0.7% | PASS |
| `status_dirty_many_tables` | 94.94ms | 130.00ms | 73.0% | 0.5% | PASS |
| `diff_regular_working_one_table` | 87.03ms | 120.00ms | 72.5% | 0.3% | PASS |
| `diff_regular_working_many_tables` | 100.40ms | 140.00ms | 71.7% | 0.4% | PASS |
| `diff_stat_working_many_tables` | 100.63ms | 140.00ms | 71.9% | 0.5% | PASS |
| `diff_schema_working_many_tables` | 101.74ms | 140.00ms | 72.7% | 0.4% | PASS |
| `branch_list_many_branches` | 20.27ms | 35.00ms | 57.9% | 1.7% | PASS |
| `branch_create_delete` | 23.15ms | 40.00ms | 57.9% | 1.7% | PASS |
| `checkout_branch_clean` | 58.69ms | 150.00ms | 39.1% | 0.7% | PASS |
| `merge_data_no_conflicts` | 27.30ms | 50.00ms | 54.6% | 1.3% | PASS |
| `merge_schema_no_conflicts` | 19.68ms | 35.00ms | 56.2% | 1.5% | PASS |
| `merge_data_conflicts` | 29.91ms | 180.00ms | 16.6% | 1.1% | PASS |
| `merge_data_conflicts_with_resolve` | 29.88ms | 180.00ms | 16.6% | 1.2% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
