# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-08 00:41 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/47941506624)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.37s | 9.00s | 1.1× | 1.3% | **PASS** |
| Writes | 1.63s | 2.79s | 1.7× | 1.4% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.67s | 8.84s | 1.0× | 1.5% | **PASS** |
| Writes | 2.80s | 3.49s | 1.2× | 1.8% | **PASS** |
| Autocommit writes | 637.54ms | 1.97s | 3.1× | 5.9% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.82s | 1.93s | 1.1× | 1.2% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.12s | 2.26s | 1.1× | 1.6% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.50s | 2.78s | 1.1× | 1.7% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.93s | 2.04s | 1.1× | 0.8% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 280.41ms | 474.42ms | 1.7× | 0.9% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 412.51ms | 709.07ms | 1.7× | 1.6% | **FAIL** |
| In-memory | Writes | blobpk | 8 | 55 | 583.32ms | 1.02s | 1.8× | 1.4% | **FAIL** |
| In-memory | Writes | compositepk | 8 | 55 | 354.91ms | 582.18ms | 1.6× | 1.4% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 1.89s | 1.94s | 1.0× | 1.5% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.06s | 2.02s | 1.0× | 2.0% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.72s | 2.83s | 1.0× | 1.6% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.00s | 2.05s | 1.0× | 1.3% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 340.78ms | 505.88ms | 1.5× | 1.5% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.21s | 1.23s | 1.0× | 3.0% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 810.59ms | 1.12s | 1.4× | 1.9% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 436.33ms | 637.52ms | 1.5× | 1.6% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.83s | 1.93s | 1.1× | 1.2% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 2.09s | 2.16s | 1.0× | 2.2% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.62s | 2.85s | 1.1× | 1.8% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.96s | 2.06s | 1.0× | 1.4% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 83.49ms | 314.43ms | 3.8× | 4.7% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 277.85ms | 767.35ms | 2.8× | 5.9% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 196.10ms | 590.36ms | 3.0× | 6.1% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 80.10ms | 297.09ms | 3.7× | 5.7% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 16.04ms | 18.52ms | 1.2× | 1.3% | PASS |
| mem_reads | `oltp_range_select` | 8.24ms | 8.03ms | 1.0× | 1.7% | PASS |
| mem_reads | `oltp_sum_range` | 7.59ms | 7.91ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_order_range` | 2.04ms | 2.10ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 2.67ms | 2.79ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_index_scan` | 2.81ms | 3.52ms | 1.3× | 0.8% | PASS |
| mem_reads | `select_random_points` | 8.59ms | 8.98ms | 1.0× | 1.4% | PASS |
| mem_reads | `select_random_ranges` | 2.34ms | 2.58ms | 1.1× | 2.1% | PASS |
| mem_reads | `covering_index_scan` | 2.59ms | 2.66ms | 1.0× | 0.9% | PASS |
| mem_reads | `groupby_scan` | 21.93ms | 23.72ms | 1.1× | 0.5% | PASS |
| mem_reads | `index_join` | 4.25ms | 5.86ms | 1.4× | 0.8% | PASS |
| mem_reads | `index_join_scan` | 2.42ms | 3.76ms | 1.6× | 1.9% | PASS |
| mem_reads | `types_table_scan` | 777.10ms | 831.63ms | 1.1× | 0.2% | PASS |
| mem_reads | `table_scan` | 890.61ms | 924.59ms | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_read_only` | 72.86ms | 79.06ms | 1.1× | 0.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 102.87ms | 160.96ms | 1.6× | 0.4% | PASS |
| mem_writes | `oltp_insert` | 9.50ms | 17.51ms | 1.8× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 36.02ms | 70.32ms | 2.0× | 0.8% | PASS |
| mem_writes | `oltp_update_non_index` | 23.01ms | 41.42ms | 1.8× | 0.9% | PASS |
| mem_writes | `oltp_delete_insert` | 31.31ms | 50.07ms | 1.6× | 0.7% | PASS |
| mem_writes | `oltp_write_only` | 15.34ms | 31.62ms | 2.1× | 0.9% | PASS |
| mem_writes | `types_delete_insert` | 16.18ms | 25.46ms | 1.6× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 46.19ms | 77.05ms | 1.7× | 1.1% | PASS |
| file_reads | `oltp_point_select` | 38.00ms | 23.28ms | 0.6× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 10.56ms | 8.64ms | 0.8× | 1.5% | PASS |
| file_reads | `oltp_sum_range` | 9.76ms | 8.44ms | 0.9× | 0.8% | PASS |
| file_reads | `oltp_order_range` | 2.29ms | 2.19ms | 1.0× | 2.5% | PASS |
| file_reads | `oltp_distinct_range` | 2.94ms | 2.89ms | 1.0× | 1.5% | PASS |
| file_reads | `oltp_index_scan` | 5.16ms | 4.24ms | 0.8× | 1.9% | PASS |
| file_reads | `select_random_points` | 11.38ms | 9.93ms | 0.9× | 1.9% | PASS |
| file_reads | `select_random_ranges` | 4.48ms | 3.12ms | 0.7× | 2.1% | PASS |
| file_reads | `covering_index_scan` | 4.87ms | 3.24ms | 0.7× | 1.6% | PASS |
| file_reads | `groupby_scan` | 22.59ms | 23.81ms | 1.1× | 1.1% | PASS |
| file_reads | `index_join` | 5.52ms | 6.20ms | 1.1× | 0.9% | PASS |
| file_reads | `index_join_scan` | 2.75ms | 3.84ms | 1.4× | 2.3% | PASS |
| file_reads | `types_table_scan` | 781.12ms | 834.74ms | 1.1× | 0.4% | PASS |
| file_reads | `table_scan` | 892.45ms | 924.32ms | 1.0× | 0.5% | PASS |
| file_reads | `oltp_read_only` | 98.97ms | 83.67ms | 0.8× | 0.6% | PASS |
| file_writes | `oltp_bulk_insert` | 109.41ms | 164.72ms | 1.5× | 0.7% | PASS |
| file_writes | `oltp_insert` | 12.82ms | 18.93ms | 1.5× | 1.8% | PASS |
| file_writes | `oltp_update_index` | 44.80ms | 75.29ms | 1.7× | 2.1% | PASS |
| file_writes | `oltp_update_non_index` | 32.27ms | 48.21ms | 1.5× | 1.7% | PASS |
| file_writes | `oltp_delete_insert` | 39.60ms | 56.94ms | 1.4× | 1.2% | PASS |
| file_writes | `oltp_write_only` | 24.93ms | 36.12ms | 1.4× | 4.0% | PASS |
| file_writes | `types_delete_insert` | 22.95ms | 27.09ms | 1.2× | 1.3% | PASS |
| file_writes | `oltp_read_write` | 53.99ms | 78.56ms | 1.5× | 0.8% | PASS |
| ac_reads | `oltp_point_select` | 22.24ms | 22.63ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_range_select` | 8.63ms | 8.41ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_sum_range` | 7.93ms | 8.17ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_order_range` | 2.07ms | 2.11ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_distinct_range` | 2.78ms | 2.84ms | 1.0× | 2.0% | PASS |
| ac_reads | `oltp_index_scan` | 3.66ms | 4.03ms | 1.1× | 1.9% | PASS |
| ac_reads | `select_random_points` | 9.88ms | 9.87ms | 1.0× | 1.6% | PASS |
| ac_reads | `select_random_ranges` | 3.06ms | 3.02ms | 1.0× | 2.6% | PASS |
| ac_reads | `covering_index_scan` | 3.35ms | 3.12ms | 0.9× | 0.8% | PASS |
| ac_reads | `groupby_scan` | 22.50ms | 23.65ms | 1.1× | 0.7% | PASS |
| ac_reads | `index_join` | 4.78ms | 6.04ms | 1.3× | 1.1% | PASS |
| ac_reads | `index_join_scan` | 2.61ms | 3.73ms | 1.4× | 1.7% | PASS |
| ac_reads | `types_table_scan` | 775.53ms | 829.92ms | 1.1× | 0.3% | PASS |
| ac_reads | `table_scan` | 886.09ms | 920.70ms | 1.0× | 0.4% | PASS |
| ac_reads | `oltp_read_only` | 78.60ms | 83.64ms | 1.1× | 0.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.92ms | 30.43ms | 3.4× | 4.7% | PASS |
| ac_writes | `oltp_insert_ac` | 10.56ms | 38.03ms | 3.6× | 4.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 11.35ms | 46.03ms | 4.1× | 2.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 9.08ms | 34.72ms | 3.8× | 5.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 10.36ms | 41.09ms | 4.0× | 3.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 11.39ms | 43.78ms | 3.8× | 8.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 9.01ms | 35.65ms | 4.0× | 6.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 12.82ms | 44.70ms | 3.5× | 3.3% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 29.53ms | 28.28ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_range_select` | 14.30ms | 11.27ms | 0.8× | 1.1% | PASS |
| mem_reads | `oltp_sum_range` | 14.38ms | 10.92ms | 0.8× | 1.6% | PASS |
| mem_reads | `oltp_order_range` | 2.72ms | 2.57ms | 0.9× | 1.5% | PASS |
| mem_reads | `oltp_distinct_range` | 3.47ms | 3.32ms | 1.0× | 1.6% | PASS |
| mem_reads | `oltp_index_scan` | 3.19ms | 5.21ms | 1.6× | 1.5% | PASS |
| mem_reads | `select_random_points` | 21.75ms | 19.37ms | 0.9× | 2.6% | PASS |
| mem_reads | `select_random_ranges` | 2.58ms | 4.03ms | 1.6× | 2.1% | PASS |
| mem_reads | `covering_index_scan` | 2.71ms | 3.31ms | 1.2× | 3.2% | PASS |
| mem_reads | `groupby_scan` | 23.95ms | 23.83ms | 1.0× | 1.4% | PASS |
| mem_reads | `index_join` | 9.85ms | 7.26ms | 0.7× | 3.1% | PASS |
| mem_reads | `index_join_scan` | 2.87ms | 5.08ms | 1.8× | 3.5% | PASS |
| mem_reads | `types_table_scan` | 848.66ms | 925.29ms | 1.1× | 3.1% | PASS |
| mem_reads | `table_scan` | 1.02s | 1.10s | 1.1× | 6.3% | PASS |
| mem_reads | `oltp_read_only` | 119.55ms | 106.59ms | 0.9× | 1.2% | PASS |
| mem_writes | `oltp_bulk_insert` | 147.83ms | 233.36ms | 1.6× | 1.6% | PASS |
| mem_writes | `oltp_insert` | 12.12ms | 28.08ms | 2.3× | 1.6% | FAIL |
| mem_writes | `oltp_update_index` | 56.79ms | 124.98ms | 2.2× | 1.6% | PASS |
| mem_writes | `oltp_update_non_index` | 40.97ms | 70.06ms | 1.7× | 1.8% | PASS |
| mem_writes | `oltp_delete_insert` | 41.23ms | 77.57ms | 1.9× | 2.4% | PASS |
| mem_writes | `oltp_write_only` | 20.96ms | 44.12ms | 2.1× | 2.7% | PASS |
| mem_writes | `types_delete_insert` | 28.04ms | 36.55ms | 1.3× | 1.3% | PASS |
| mem_writes | `oltp_read_write` | 64.58ms | 94.35ms | 1.5× | 1.2% | PASS |
| file_reads | `oltp_point_select` | 44.95ms | 28.36ms | 0.6× | 1.1% | PASS |
| file_reads | `oltp_range_select` | 14.43ms | 10.28ms | 0.7× | 1.4% | PASS |
| file_reads | `oltp_sum_range` | 14.43ms | 9.95ms | 0.7× | 1.0% | PASS |
| file_reads | `oltp_order_range` | 2.68ms | 2.33ms | 0.9× | 2.7% | PASS |
| file_reads | `oltp_distinct_range` | 3.42ms | 3.04ms | 0.9× | 2.6% | PASS |
| file_reads | `oltp_index_scan` | 5.28ms | 5.17ms | 1.0× | 2.5% | PASS |
| file_reads | `select_random_points` | 21.42ms | 17.80ms | 0.8× | 2.0% | PASS |
| file_reads | `select_random_ranges` | 4.68ms | 4.22ms | 0.9× | 1.4% | PASS |
| file_reads | `covering_index_scan` | 4.90ms | 3.82ms | 0.8× | 1.4% | PASS |
| file_reads | `groupby_scan` | 25.34ms | 25.41ms | 1.0× | 1.4% | PASS |
| file_reads | `index_join` | 11.59ms | 8.15ms | 0.7× | 2.5% | PASS |
| file_reads | `index_join_scan` | 3.21ms | 5.06ms | 1.6× | 3.9% | PASS |
| file_reads | `types_table_scan` | 765.68ms | 825.54ms | 1.1× | 2.2% | PASS |
| file_reads | `table_scan` | 985.84ms | 958.76ms | 1.0× | 5.8% | PASS |
| file_reads | `oltp_read_only` | 153.26ms | 113.41ms | 0.7× | 1.5% | PASS |
| file_writes | `oltp_bulk_insert` | 234.28ms | 314.78ms | 1.3× | 2.3% | PASS |
| file_writes | `oltp_insert` | 29.11ms | 56.20ms | 1.9× | 3.9% | PASS |
| file_writes | `oltp_update_index` | 175.22ms | 212.70ms | 1.2× | 4.5% | PASS |
| file_writes | `oltp_update_non_index` | 142.79ms | 131.24ms | 0.9× | 3.6% | PASS |
| file_writes | `oltp_delete_insert` | 177.47ms | 146.71ms | 0.8× | 1.3% | PASS |
| file_writes | `oltp_write_only` | 120.94ms | 104.38ms | 0.9× | 1.7% | PASS |
| file_writes | `types_delete_insert` | 143.24ms | 86.21ms | 0.6× | 7.9% | PASS |
| file_writes | `oltp_read_write` | 191.94ms | 178.43ms | 0.9× | 1.8% | PASS |
| ac_reads | `oltp_point_select` | 39.41ms | 34.44ms | 0.9× | 1.4% | PASS |
| ac_reads | `oltp_range_select` | 15.67ms | 12.01ms | 0.8× | 1.8% | PASS |
| ac_reads | `oltp_sum_range` | 15.77ms | 11.70ms | 0.7× | 1.1% | PASS |
| ac_reads | `oltp_order_range` | 2.92ms | 2.65ms | 0.9× | 2.3% | PASS |
| ac_reads | `oltp_distinct_range` | 3.61ms | 3.40ms | 0.9× | 1.7% | PASS |
| ac_reads | `oltp_index_scan` | 4.33ms | 5.75ms | 1.3× | 1.9% | PASS |
| ac_reads | `select_random_points` | 24.53ms | 20.55ms | 0.8× | 1.9% | PASS |
| ac_reads | `select_random_ranges` | 3.57ms | 4.64ms | 1.3× | 2.5% | PASS |
| ac_reads | `covering_index_scan` | 3.79ms | 4.19ms | 1.1× | 2.2% | PASS |
| ac_reads | `groupby_scan` | 26.27ms | 26.33ms | 1.0× | 1.9% | PASS |
| ac_reads | `index_join` | 11.01ms | 8.10ms | 0.7× | 2.6% | PASS |
| ac_reads | `index_join_scan` | 3.10ms | 5.31ms | 1.7× | 5.5% | PASS |
| ac_reads | `types_table_scan` | 841.16ms | 914.54ms | 1.1× | 3.6% | PASS |
| ac_reads | `table_scan` | 981.37ms | 1.00s | 1.0× | 6.3% | PASS |
| ac_reads | `oltp_read_only` | 113.13ms | 101.91ms | 0.9× | 2.2% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 32.63ms | 82.00ms | 2.5× | 5.0% | PASS |
| ac_writes | `oltp_insert_ac` | 34.08ms | 90.81ms | 2.7× | 7.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 34.64ms | 101.82ms | 2.9× | 5.9% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 33.20ms | 92.27ms | 2.8× | 5.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 35.72ms | 98.88ms | 2.8× | 5.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 35.09ms | 102.31ms | 2.9× | 8.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 32.94ms | 93.72ms | 2.8× | 8.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 39.54ms | 105.55ms | 2.7× | 5.8% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 32.68ms | 37.33ms | 1.1× | 1.6% | PASS |
| mem_reads | `oltp_range_select` | 15.63ms | 14.04ms | 0.9× | 2.4% | PASS |
| mem_reads | `oltp_sum_range` | 13.97ms | 13.42ms | 1.0× | 1.9% | PASS |
| mem_reads | `oltp_order_range` | 3.19ms | 3.18ms | 1.0× | 1.7% | PASS |
| mem_reads | `oltp_distinct_range` | 4.15ms | 4.35ms | 1.0× | 2.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.84ms | 5.90ms | 1.5× | 1.6% | PASS |
| mem_reads | `select_random_points` | 20.24ms | 20.39ms | 1.0× | 2.5% | PASS |
| mem_reads | `select_random_ranges` | 3.21ms | 5.21ms | 1.6× | 1.5% | PASS |
| mem_reads | `covering_index_scan` | 4.11ms | 4.31ms | 1.1× | 1.8% | PASS |
| mem_reads | `groupby_scan` | 34.02ms | 34.70ms | 1.0× | 0.8% | PASS |
| mem_reads | `index_join` | 10.03ms | 9.08ms | 0.9× | 2.9% | PASS |
| mem_reads | `index_join_scan` | 3.61ms | 5.24ms | 1.4× | 2.4% | PASS |
| mem_reads | `types_table_scan` | 1.05s | 1.19s | 1.1× | 0.9% | PASS |
| mem_reads | `table_scan` | 1.16s | 1.29s | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_read_only` | 132.76ms | 137.82ms | 1.0× | 1.2% | PASS |
| mem_writes | `oltp_bulk_insert` | 232.95ms | 365.70ms | 1.6× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 17.78ms | 39.40ms | 2.2× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 63.55ms | 144.43ms | 2.3× | 1.9% | PASS |
| mem_writes | `oltp_update_non_index` | 48.07ms | 89.21ms | 1.9× | 2.1% | PASS |
| mem_writes | `oltp_delete_insert` | 53.91ms | 110.21ms | 2.0× | 1.4% | PASS |
| mem_writes | `oltp_write_only` | 28.26ms | 66.44ms | 2.4× | 1.4% | FAIL |
| mem_writes | `types_delete_insert` | 38.75ms | 57.03ms | 1.5× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 100.04ms | 150.18ms | 1.5× | 1.5% | PASS |
| file_reads | `oltp_point_select` | 103.79ms | 55.57ms | 0.5× | 1.7% | PASS |
| file_reads | `oltp_range_select` | 22.98ms | 16.25ms | 0.7× | 2.0% | PASS |
| file_reads | `oltp_sum_range` | 21.68ms | 15.49ms | 0.7× | 3.2% | PASS |
| file_reads | `oltp_order_range` | 3.99ms | 3.46ms | 0.9× | 1.1% | PASS |
| file_reads | `oltp_distinct_range` | 5.17ms | 4.63ms | 0.9× | 1.4% | PASS |
| file_reads | `oltp_index_scan` | 10.84ms | 8.15ms | 0.8× | 1.6% | PASS |
| file_reads | `select_random_points` | 28.77ms | 23.47ms | 0.8× | 3.0% | PASS |
| file_reads | `select_random_ranges` | 10.07ms | 7.04ms | 0.7× | 1.1% | PASS |
| file_reads | `covering_index_scan` | 11.03ms | 6.54ms | 0.6× | 1.5% | PASS |
| file_reads | `groupby_scan` | 35.76ms | 35.35ms | 1.0× | 1.1% | PASS |
| file_reads | `index_join` | 14.17ms | 10.89ms | 0.8× | 2.3% | PASS |
| file_reads | `index_join_scan` | 4.62ms | 5.72ms | 1.2× | 1.9% | PASS |
| file_reads | `types_table_scan` | 1.04s | 1.19s | 1.1× | 0.4% | PASS |
| file_reads | `table_scan` | 1.16s | 1.28s | 1.1× | 0.5% | PASS |
| file_reads | `oltp_read_only` | 238.83ms | 165.21ms | 0.7× | 1.9% | PASS |
| file_writes | `oltp_bulk_insert` | 252.00ms | 380.03ms | 1.5× | 1.2% | PASS |
| file_writes | `oltp_insert` | 25.02ms | 47.16ms | 1.9× | 1.4% | PASS |
| file_writes | `oltp_update_index` | 96.48ms | 161.82ms | 1.7× | 2.0% | PASS |
| file_writes | `oltp_update_non_index` | 95.48ms | 103.38ms | 1.1× | 10.5% | PASS |
| file_writes | `oltp_delete_insert` | 87.95ms | 122.68ms | 1.4× | 1.2% | PASS |
| file_writes | `oltp_write_only` | 57.36ms | 76.74ms | 1.3× | 2.2% | PASS |
| file_writes | `types_delete_insert` | 64.36ms | 65.54ms | 1.0× | 1.8% | PASS |
| file_writes | `oltp_read_write` | 131.94ms | 160.07ms | 1.2× | 2.2% | PASS |
| ac_reads | `oltp_point_select` | 58.02ms | 55.82ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_range_select` | 19.76ms | 16.20ms | 0.8× | 2.6% | PASS |
| ac_reads | `oltp_sum_range` | 17.63ms | 15.61ms | 0.9× | 2.6% | PASS |
| ac_reads | `oltp_order_range` | 3.72ms | 3.47ms | 0.9× | 1.7% | PASS |
| ac_reads | `oltp_distinct_range` | 4.74ms | 4.63ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_index_scan` | 6.38ms | 8.15ms | 1.3× | 2.6% | PASS |
| ac_reads | `select_random_points` | 25.48ms | 23.30ms | 0.9× | 3.5% | PASS |
| ac_reads | `select_random_ranges` | 5.70ms | 7.06ms | 1.2× | 1.8% | PASS |
| ac_reads | `covering_index_scan` | 6.60ms | 6.57ms | 1.0× | 3.5% | PASS |
| ac_reads | `groupby_scan` | 34.95ms | 35.25ms | 1.0× | 1.3% | PASS |
| ac_reads | `index_join` | 12.01ms | 10.88ms | 0.9× | 3.3% | PASS |
| ac_reads | `index_join_scan` | 4.33ms | 5.77ms | 1.3× | 2.7% | PASS |
| ac_reads | `types_table_scan` | 1.06s | 1.20s | 1.1× | 1.1% | PASS |
| ac_reads | `table_scan` | 1.19s | 1.29s | 1.1× | 1.6% | PASS |
| ac_reads | `oltp_read_only` | 172.02ms | 165.50ms | 1.0× | 1.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.02ms | 58.41ms | 2.7× | 4.0% | PASS |
| ac_writes | `oltp_insert_ac` | 24.64ms | 75.69ms | 3.1× | 5.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.00ms | 83.87ms | 3.2× | 6.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.78ms | 66.83ms | 3.1× | 5.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.95ms | 77.94ms | 3.1× | 6.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.76ms | 74.90ms | 3.2× | 5.5% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.86ms | 70.09ms | 3.1× | 7.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.07ms | 82.62ms | 2.7× | 6.2% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.93ms | 25.07ms | 1.2× | 0.6% | PASS |
| mem_reads | `oltp_range_select` | 13.57ms | 13.93ms | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_sum_range` | 13.03ms | 13.37ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_order_range` | 2.58ms | 2.68ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 3.25ms | 3.37ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.13ms | 4.17ms | 1.3× | 1.2% | PASS |
| mem_reads | `select_random_points` | 19.02ms | 22.43ms | 1.2× | 0.6% | PASS |
| mem_reads | `select_random_ranges` | 5.07ms | 5.88ms | 1.2× | 0.8% | PASS |
| mem_reads | `covering_index_scan` | 2.59ms | 2.84ms | 1.1× | 1.3% | PASS |
| mem_reads | `groupby_scan` | 25.34ms | 27.71ms | 1.1× | 0.3% | PASS |
| mem_reads | `index_join` | 5.75ms | 7.75ms | 1.3× | 0.9% | PASS |
| mem_reads | `index_join_scan` | 2.89ms | 4.48ms | 1.6× | 1.9% | PASS |
| mem_reads | `types_table_scan` | 790.38ms | 860.72ms | 1.1× | 0.7% | PASS |
| mem_reads | `table_scan` | 925.00ms | 939.85ms | 1.0× | 0.7% | PASS |
| mem_reads | `oltp_read_only` | 94.01ms | 107.30ms | 1.1× | 0.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 143.09ms | 199.01ms | 1.4× | 0.4% | PASS |
| mem_writes | `oltp_insert` | 11.95ms | 21.07ms | 1.8× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 41.95ms | 81.92ms | 2.0× | 1.4% | PASS |
| mem_writes | `oltp_update_non_index` | 30.02ms | 53.19ms | 1.8× | 1.5% | PASS |
| mem_writes | `oltp_delete_insert` | 31.47ms | 60.35ms | 1.9× | 1.6% | PASS |
| mem_writes | `oltp_write_only` | 16.12ms | 36.26ms | 2.2× | 2.2% | PASS |
| mem_writes | `types_delete_insert` | 19.89ms | 32.84ms | 1.7× | 1.5% | PASS |
| mem_writes | `oltp_read_write` | 60.41ms | 97.53ms | 1.6× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 42.20ms | 29.21ms | 0.7× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 15.03ms | 14.25ms | 0.9× | 2.7% | PASS |
| file_reads | `oltp_sum_range` | 14.57ms | 13.80ms | 0.9× | 1.6% | PASS |
| file_reads | `oltp_order_range` | 2.72ms | 2.70ms | 1.0× | 1.9% | PASS |
| file_reads | `oltp_distinct_range` | 3.49ms | 3.44ms | 1.0× | 1.0% | PASS |
| file_reads | `oltp_index_scan` | 5.21ms | 4.35ms | 0.8× | 1.7% | PASS |
| file_reads | `select_random_points` | 20.57ms | 22.30ms | 1.1× | 1.6% | PASS |
| file_reads | `select_random_ranges` | 7.02ms | 6.10ms | 0.9× | 1.6% | PASS |
| file_reads | `covering_index_scan` | 4.78ms | 3.09ms | 0.6× | 0.8% | PASS |
| file_reads | `groupby_scan` | 25.55ms | 27.82ms | 1.1× | 0.4% | PASS |
| file_reads | `index_join` | 6.63ms | 7.56ms | 1.1× | 0.9% | PASS |
| file_reads | `index_join_scan` | 2.79ms | 3.91ms | 1.4× | 3.7% | PASS |
| file_reads | `types_table_scan` | 799.15ms | 859.66ms | 1.1× | 0.6% | PASS |
| file_reads | `table_scan` | 923.10ms | 939.10ms | 1.0× | 1.3% | PASS |
| file_reads | `oltp_read_only` | 123.55ms | 113.84ms | 0.9× | 0.5% | PASS |
| file_writes | `oltp_bulk_insert` | 151.17ms | 206.71ms | 1.4× | 0.6% | PASS |
| file_writes | `oltp_insert` | 14.97ms | 25.43ms | 1.7× | 1.2% | PASS |
| file_writes | `oltp_update_index` | 55.95ms | 91.43ms | 1.6× | 1.4% | PASS |
| file_writes | `oltp_update_non_index` | 42.08ms | 61.52ms | 1.5× | 2.2% | PASS |
| file_writes | `oltp_delete_insert` | 43.19ms | 67.40ms | 1.6× | 1.7% | PASS |
| file_writes | `oltp_write_only` | 27.39ms | 42.95ms | 1.6× | 2.1% | PASS |
| file_writes | `types_delete_insert` | 27.84ms | 36.53ms | 1.3× | 1.8% | PASS |
| file_writes | `oltp_read_write` | 73.73ms | 105.55ms | 1.4× | 1.6% | PASS |
| ac_reads | `oltp_point_select` | 27.93ms | 29.67ms | 1.1× | 0.8% | PASS |
| ac_reads | `oltp_range_select` | 14.17ms | 14.40ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_sum_range` | 13.37ms | 13.87ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_order_range` | 2.68ms | 2.73ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_distinct_range` | 3.21ms | 3.39ms | 1.1× | 2.4% | PASS |
| ac_reads | `oltp_index_scan` | 3.93ms | 4.58ms | 1.2× | 1.9% | PASS |
| ac_reads | `select_random_points` | 19.86ms | 23.12ms | 1.2× | 0.8% | PASS |
| ac_reads | `select_random_ranges` | 5.86ms | 6.39ms | 1.1× | 1.1% | PASS |
| ac_reads | `covering_index_scan` | 3.33ms | 3.21ms | 1.0× | 2.4% | PASS |
| ac_reads | `groupby_scan` | 25.38ms | 27.75ms | 1.1× | 0.5% | PASS |
| ac_reads | `index_join` | 5.93ms | 7.63ms | 1.3× | 1.4% | PASS |
| ac_reads | `index_join_scan` | 2.79ms | 4.20ms | 1.5× | 3.6% | PASS |
| ac_reads | `types_table_scan` | 801.79ms | 860.01ms | 1.1× | 0.6% | PASS |
| ac_reads | `table_scan` | 927.51ms | 941.85ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_read_only` | 106.14ms | 114.75ms | 1.1× | 0.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.91ms | 28.05ms | 3.1× | 5.4% | PASS |
| ac_writes | `oltp_insert_ac` | 9.82ms | 36.74ms | 3.7× | 4.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.73ms | 42.34ms | 3.9× | 4.8% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 9.07ms | 32.60ms | 3.6× | 6.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.70ms | 39.12ms | 4.0× | 5.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.76ms | 38.58ms | 4.0× | 4.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.99ms | 35.60ms | 4.0× | 7.7% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.10ms | 44.06ms | 3.4× | 6.2% | PASS |

</details>

</details>

## Version-control latency

Wall time: 1m 24s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 56.53ms | 130.00ms | 43.5% | 0.5% | PASS |
| `status_dirty_many_tables` | 58.83ms | 130.00ms | 45.3% | 0.4% | PASS |
| `diff_regular_working_one_table` | 53.25ms | 120.00ms | 44.4% | 0.4% | PASS |
| `diff_regular_working_many_tables` | 61.99ms | 140.00ms | 44.3% | 0.3% | PASS |
| `diff_stat_working_many_tables` | 61.66ms | 140.00ms | 44.0% | 0.4% | PASS |
| `diff_schema_working_many_tables` | 62.27ms | 140.00ms | 44.5% | 0.5% | PASS |
| `branch_list_many_branches` | 13.43ms | 35.00ms | 38.4% | 1.2% | PASS |
| `branch_create_delete` | 15.02ms | 40.00ms | 37.5% | 0.8% | PASS |
| `checkout_branch_clean` | 37.60ms | 150.00ms | 25.1% | 0.9% | PASS |
| `merge_data_no_conflicts` | 16.91ms | 50.00ms | 33.8% | 1.2% | PASS |
| `merge_schema_no_conflicts` | 13.07ms | 35.00ms | 37.4% | 1.2% | PASS |
| `merge_data_conflicts` | 19.12ms | 180.00ms | 10.6% | 0.9% | PASS |
| `merge_data_conflicts_with_resolve` | 19.01ms | 180.00ms | 10.6% | 0.7% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
