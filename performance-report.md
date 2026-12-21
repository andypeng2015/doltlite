# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-21 20:49 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/50878923105)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.38s | 8.57s | 1.0× | 1.6% | **PASS** |
| Writes | 1.67s | 2.81s | 1.7× | 1.4% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 9.39s | 8.86s | 0.9× | 1.1% | **PASS** |
| Writes | 4.56s | 4.46s | 1.0× | 12.7% | **PASS** |
| Autocommit writes | 858.19ms | 2.85s | 3.3× | 29.3% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.62s | 1.65s | 1.0× | 3.4% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.18s | 2.26s | 1.0× | 1.5% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.11s | 2.25s | 1.1× | 1.5% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 2.48s | 2.40s | 1.0× | 1.4% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 264.02ms | 455.49ms | 1.7× | 3.3% | **FAIL** |
| In-memory | Writes | textpk | 8 | 55 | 458.46ms | 785.29ms | 1.7× | 1.3% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 451.52ms | 774.53ms | 1.7× | 1.2% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 500.10ms | 799.23ms | 1.6× | 1.8% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 1.85s | 1.73s | 0.9× | 2.4% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.41s | 2.32s | 1.0× | 0.9% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.34s | 2.31s | 1.0× | 1.1% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.79s | 2.51s | 0.9× | 1.1% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 720.54ms | 733.60ms | 1.0× | 3.0% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.34s | 1.26s | 0.9× | 10.9% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.18s | 1.21s | 1.0× | 14.2% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.32s | 1.26s | 1.0× | 30.8% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.79s | 1.77s | 1.0× | 2.5% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 2.26s | 2.31s | 1.0× | 0.9% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.22s | 2.33s | 1.0× | 0.9% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 2.61s | 2.49s | 1.0× | 1.3% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 170.45ms | 481.09ms | 2.8× | 4.1% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 194.87ms | 624.84ms | 3.2× | 20.9% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 245.23ms | 758.00ms | 3.1× | 38.1% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 247.65ms | 985.49ms | 4.0× | 62.3% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 15.52ms | 17.77ms | 1.1× | 3.4% | PASS |
| mem_reads | `oltp_range_select` | 6.37ms | 6.46ms | 1.0× | 4.6% | PASS |
| mem_reads | `oltp_sum_range` | 5.82ms | 6.49ms | 1.1× | 2.9% | PASS |
| mem_reads | `oltp_order_range` | 1.64ms | 1.70ms | 1.0× | 3.4% | PASS |
| mem_reads | `oltp_distinct_range` | 2.19ms | 2.19ms | 1.0× | 1.9% | PASS |
| mem_reads | `oltp_index_scan` | 2.48ms | 3.15ms | 1.3× | 4.4% | PASS |
| mem_reads | `select_random_points` | 8.21ms | 8.76ms | 1.1× | 5.7% | PASS |
| mem_reads | `select_random_ranges` | 2.11ms | 2.52ms | 1.2× | 2.5% | PASS |
| mem_reads | `covering_index_scan` | 2.32ms | 2.45ms | 1.1× | 4.3% | PASS |
| mem_reads | `groupby_scan` | 18.56ms | 19.29ms | 1.0× | 1.6% | PASS |
| mem_reads | `index_join` | 3.56ms | 4.95ms | 1.4× | 5.2% | PASS |
| mem_reads | `index_join_scan` | 2.40ms | 3.79ms | 1.6× | 4.6% | PASS |
| mem_reads | `types_table_scan` | 686.84ms | 708.18ms | 1.0× | 1.3% | PASS |
| mem_reads | `table_scan` | 798.61ms | 794.47ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_read_only` | 61.90ms | 65.63ms | 1.1× | 4.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 102.03ms | 158.42ms | 1.6× | 2.3% | PASS |
| mem_writes | `oltp_insert` | 8.89ms | 17.44ms | 2.0× | 1.6% | PASS |
| mem_writes | `oltp_update_index` | 32.39ms | 64.66ms | 2.0× | 3.2% | PASS |
| mem_writes | `oltp_update_non_index` | 22.79ms | 39.28ms | 1.7× | 3.4% | PASS |
| mem_writes | `oltp_delete_insert` | 27.31ms | 48.08ms | 1.8× | 3.6% | PASS |
| mem_writes | `oltp_write_only` | 13.97ms | 32.95ms | 2.4× | 2.9% | FAIL |
| mem_writes | `types_delete_insert` | 16.28ms | 26.63ms | 1.6× | 3.3% | PASS |
| mem_writes | `oltp_read_write` | 40.36ms | 68.03ms | 1.7× | 4.8% | PASS |
| file_reads | `oltp_point_select` | 68.82ms | 32.20ms | 0.5× | 2.6% | PASS |
| file_reads | `oltp_range_select` | 12.40ms | 8.09ms | 0.7× | 3.5% | PASS |
| file_reads | `oltp_sum_range` | 11.45ms | 8.03ms | 0.7× | 2.4% | PASS |
| file_reads | `oltp_order_range` | 2.30ms | 1.92ms | 0.8× | 2.5% | PASS |
| file_reads | `oltp_distinct_range` | 2.90ms | 2.49ms | 0.9× | 1.1% | PASS |
| file_reads | `oltp_index_scan` | 8.54ms | 5.33ms | 0.6× | 2.0% | PASS |
| file_reads | `select_random_points` | 14.04ms | 10.30ms | 0.7× | 3.9% | PASS |
| file_reads | `select_random_ranges` | 7.81ms | 4.11ms | 0.5× | 1.3% | PASS |
| file_reads | `covering_index_scan` | 8.62ms | 4.65ms | 0.5× | 2.7% | PASS |
| file_reads | `groupby_scan` | 19.88ms | 20.09ms | 1.0× | 1.1% | PASS |
| file_reads | `index_join` | 7.18ms | 6.80ms | 0.9× | 4.6% | PASS |
| file_reads | `index_join_scan` | 3.16ms | 3.86ms | 1.2× | 4.6% | PASS |
| file_reads | `types_table_scan` | 711.60ms | 730.41ms | 1.0× | 0.9% | PASS |
| file_reads | `table_scan` | 834.74ms | 805.70ms | 1.0× | 2.4% | PASS |
| file_reads | `oltp_read_only` | 139.75ms | 85.57ms | 0.6× | 2.3% | PASS |
| file_writes | `oltp_bulk_insert` | 140.72ms | 206.54ms | 1.5× | 2.4% | PASS |
| file_writes | `oltp_insert` | 19.73ms | 28.04ms | 1.4× | 0.9% | PASS |
| file_writes | `oltp_update_index` | 122.08ms | 110.39ms | 0.9× | 1.9% | PASS |
| file_writes | `oltp_update_non_index` | 100.93ms | 78.47ms | 0.8× | 0.7% | PASS |
| file_writes | `oltp_delete_insert` | 101.33ms | 97.54ms | 1.0× | 4.3% | PASS |
| file_writes | `oltp_write_only` | 72.03ms | 68.30ms | 0.9× | 3.5% | PASS |
| file_writes | `types_delete_insert` | 62.46ms | 45.72ms | 0.7× | 11.1% | PASS |
| file_writes | `oltp_read_write` | 101.26ms | 98.59ms | 1.0× | 4.3% | PASS |
| ac_reads | `oltp_point_select` | 34.12ms | 32.70ms | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_range_select` | 9.13ms | 8.48ms | 0.9× | 3.5% | PASS |
| ac_reads | `oltp_sum_range` | 8.83ms | 8.65ms | 1.0× | 2.5% | PASS |
| ac_reads | `oltp_order_range` | 2.03ms | 1.99ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_distinct_range` | 2.58ms | 2.52ms | 1.0× | 2.6% | PASS |
| ac_reads | `oltp_index_scan` | 4.95ms | 5.38ms | 1.1× | 2.4% | PASS |
| ac_reads | `select_random_points` | 10.57ms | 10.38ms | 1.0× | 3.4% | PASS |
| ac_reads | `select_random_ranges` | 4.11ms | 4.02ms | 1.0× | 2.0% | PASS |
| ac_reads | `covering_index_scan` | 4.89ms | 4.53ms | 0.9× | 2.9% | PASS |
| ac_reads | `groupby_scan` | 19.17ms | 19.90ms | 1.0× | 1.9% | PASS |
| ac_reads | `index_join` | 5.36ms | 7.14ms | 1.3× | 5.7% | PASS |
| ac_reads | `index_join_scan` | 2.97ms | 4.35ms | 1.5× | 7.3% | PASS |
| ac_reads | `types_table_scan` | 725.87ms | 735.79ms | 1.0× | 2.0% | PASS |
| ac_reads | `table_scan` | 859.01ms | 829.89ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_read_only` | 93.88ms | 89.39ms | 1.0× | 2.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 19.32ms | 48.87ms | 2.5× | 4.5% | PASS |
| ac_writes | `oltp_insert_ac` | 21.32ms | 58.69ms | 2.8× | 4.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 22.67ms | 66.43ms | 2.9× | 3.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 19.80ms | 53.54ms | 2.7× | 3.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 21.07ms | 61.05ms | 2.9× | 3.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 21.17ms | 62.11ms | 2.9× | 4.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.90ms | 62.30ms | 3.1× | 4.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 25.21ms | 68.12ms | 2.7× | 4.8% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.87ms | 27.90ms | 1.0× | 1.6% | PASS |
| mem_reads | `oltp_range_select` | 14.49ms | 10.82ms | 0.7× | 2.2% | PASS |
| mem_reads | `oltp_sum_range` | 12.49ms | 10.76ms | 0.9× | 1.5% | PASS |
| mem_reads | `oltp_order_range` | 2.81ms | 2.56ms | 0.9× | 1.8% | PASS |
| mem_reads | `oltp_distinct_range` | 3.58ms | 3.38ms | 0.9× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 3.16ms | 4.58ms | 1.4× | 1.6% | PASS |
| mem_reads | `select_random_points` | 17.65ms | 16.10ms | 0.9× | 1.4% | PASS |
| mem_reads | `select_random_ranges` | 2.86ms | 4.19ms | 1.5× | 1.2% | PASS |
| mem_reads | `covering_index_scan` | 3.29ms | 3.54ms | 1.1× | 1.9% | PASS |
| mem_reads | `groupby_scan` | 28.53ms | 28.52ms | 1.0× | 0.5% | PASS |
| mem_reads | `index_join` | 9.01ms | 6.97ms | 0.8× | 2.5% | PASS |
| mem_reads | `index_join_scan` | 3.17ms | 4.70ms | 1.5× | 2.1% | PASS |
| mem_reads | `types_table_scan` | 900.96ms | 974.90ms | 1.1× | 0.8% | PASS |
| mem_reads | `table_scan` | 1.04s | 1.06s | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_read_only` | 110.39ms | 102.98ms | 0.9× | 1.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 178.06ms | 278.35ms | 1.6× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 13.61ms | 30.01ms | 2.2× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 52.27ms | 115.43ms | 2.2× | 1.3% | PASS |
| mem_writes | `oltp_update_non_index` | 39.43ms | 69.35ms | 1.8× | 1.4% | PASS |
| mem_writes | `oltp_delete_insert` | 43.93ms | 85.04ms | 1.9× | 1.5% | PASS |
| mem_writes | `oltp_write_only` | 22.89ms | 51.15ms | 2.2× | 1.3% | PASS |
| mem_writes | `types_delete_insert` | 31.35ms | 43.98ms | 1.4× | 1.3% | PASS |
| mem_writes | `oltp_read_write` | 76.92ms | 111.97ms | 1.5× | 1.7% | PASS |
| file_reads | `oltp_point_select` | 97.25ms | 44.59ms | 0.5× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 22.10ms | 12.60ms | 0.6× | 0.8% | PASS |
| file_reads | `oltp_sum_range` | 20.20ms | 12.60ms | 0.6× | 0.8% | PASS |
| file_reads | `oltp_order_range` | 3.71ms | 2.81ms | 0.8× | 1.0% | PASS |
| file_reads | `oltp_distinct_range` | 4.50ms | 3.63ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_index_scan` | 10.37ms | 6.69ms | 0.6× | 0.8% | PASS |
| file_reads | `select_random_points` | 25.48ms | 17.98ms | 0.7× | 1.2% | PASS |
| file_reads | `select_random_ranges` | 9.77ms | 5.92ms | 0.6× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 10.57ms | 5.64ms | 0.5× | 0.9% | PASS |
| file_reads | `groupby_scan` | 29.62ms | 28.78ms | 1.0× | 0.9% | PASS |
| file_reads | `index_join` | 13.40ms | 8.82ms | 0.7× | 1.0% | PASS |
| file_reads | `index_join_scan` | 4.10ms | 5.04ms | 1.2× | 0.8% | PASS |
| file_reads | `types_table_scan` | 901.11ms | 974.80ms | 1.1× | 1.0% | PASS |
| file_reads | `table_scan` | 1.04s | 1.06s | 1.0× | 1.0% | PASS |
| file_reads | `oltp_read_only` | 213.13ms | 127.15ms | 0.6× | 0.7% | PASS |
| file_writes | `oltp_bulk_insert` | 289.54ms | 366.41ms | 1.3× | 6.8% | PASS |
| file_writes | `oltp_insert` | 27.75ms | 55.34ms | 2.0× | 19.9% | PASS |
| file_writes | `oltp_update_index` | 217.41ms | 198.86ms | 0.9× | 21.1% | PASS |
| file_writes | `oltp_update_non_index` | 150.21ms | 128.85ms | 0.9× | 8.3% | PASS |
| file_writes | `oltp_delete_insert` | 191.49ms | 148.80ms | 0.8× | 10.5% | PASS |
| file_writes | `oltp_write_only` | 126.95ms | 108.11ms | 0.9× | 11.2% | PASS |
| file_writes | `types_delete_insert` | 156.00ms | 88.58ms | 0.6× | 14.0% | PASS |
| file_writes | `oltp_read_write` | 182.39ms | 169.67ms | 0.9× | 7.2% | PASS |
| ac_reads | `oltp_point_select` | 49.47ms | 44.53ms | 0.9× | 0.8% | PASS |
| ac_reads | `oltp_range_select` | 17.03ms | 12.55ms | 0.7× | 1.2% | PASS |
| ac_reads | `oltp_sum_range` | 15.46ms | 12.58ms | 0.8× | 1.2% | PASS |
| ac_reads | `oltp_order_range` | 3.28ms | 2.82ms | 0.9× | 0.7% | PASS |
| ac_reads | `oltp_distinct_range` | 4.02ms | 3.64ms | 0.9× | 0.7% | PASS |
| ac_reads | `oltp_index_scan` | 5.76ms | 6.71ms | 1.2× | 0.8% | PASS |
| ac_reads | `select_random_points` | 20.94ms | 18.13ms | 0.9× | 1.3% | PASS |
| ac_reads | `select_random_ranges` | 5.17ms | 5.91ms | 1.1× | 0.7% | PASS |
| ac_reads | `covering_index_scan` | 5.89ms | 5.63ms | 1.0× | 0.8% | PASS |
| ac_reads | `groupby_scan` | 28.99ms | 28.75ms | 1.0× | 0.9% | PASS |
| ac_reads | `index_join` | 11.05ms | 8.78ms | 0.8× | 1.2% | PASS |
| ac_reads | `index_join_scan` | 3.68ms | 5.02ms | 1.4× | 0.6% | PASS |
| ac_reads | `types_table_scan` | 900.22ms | 972.72ms | 1.1× | 1.0% | PASS |
| ac_reads | `table_scan` | 1.05s | 1.06s | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_read_only` | 142.60ms | 126.97ms | 0.9× | 1.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.02ms | 56.90ms | 2.6× | 16.1% | PASS |
| ac_writes | `oltp_insert_ac` | 26.78ms | 85.84ms | 3.2× | 39.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.06ms | 90.03ms | 3.3× | 30.8% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.92ms | 79.44ms | 3.5× | 31.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.57ms | 78.06ms | 3.3× | 19.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.38ms | 80.60ms | 3.4× | 22.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.95ms | 72.77ms | 3.5× | 19.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 28.19ms | 81.20ms | 2.9× | 16.4% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.16ms | 27.95ms | 1.0× | 2.1% | PASS |
| mem_reads | `oltp_range_select` | 13.48ms | 10.72ms | 0.8× | 1.6% | PASS |
| mem_reads | `oltp_sum_range` | 12.09ms | 10.52ms | 0.9× | 1.5% | PASS |
| mem_reads | `oltp_order_range` | 2.75ms | 2.60ms | 0.9× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 3.52ms | 3.45ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 3.19ms | 4.68ms | 1.5× | 2.4% | PASS |
| mem_reads | `select_random_points` | 16.88ms | 15.81ms | 0.9× | 1.9% | PASS |
| mem_reads | `select_random_ranges` | 2.75ms | 4.21ms | 1.5× | 1.1% | PASS |
| mem_reads | `covering_index_scan` | 3.30ms | 3.54ms | 1.1× | 2.1% | PASS |
| mem_reads | `groupby_scan` | 27.86ms | 28.28ms | 1.0× | 0.6% | PASS |
| mem_reads | `index_join` | 8.63ms | 7.02ms | 0.8× | 2.4% | PASS |
| mem_reads | `index_join_scan` | 3.10ms | 4.61ms | 1.5× | 1.2% | PASS |
| mem_reads | `types_table_scan` | 878.22ms | 970.24ms | 1.1× | 0.8% | PASS |
| mem_reads | `table_scan` | 995.14ms | 1.06s | 1.1× | 0.7% | PASS |
| mem_reads | `oltp_read_only` | 107.02ms | 103.36ms | 1.0× | 1.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 179.39ms | 275.78ms | 1.5× | 1.1% | PASS |
| mem_writes | `oltp_insert` | 14.01ms | 30.43ms | 2.2× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 51.28ms | 112.62ms | 2.2× | 1.4% | PASS |
| mem_writes | `oltp_update_non_index` | 38.44ms | 67.17ms | 1.7× | 1.1% | PASS |
| mem_writes | `oltp_delete_insert` | 41.75ms | 84.05ms | 2.0× | 1.0% | PASS |
| mem_writes | `oltp_write_only` | 22.50ms | 50.93ms | 2.3× | 1.3% | PASS |
| mem_writes | `types_delete_insert` | 29.89ms | 42.85ms | 1.4× | 1.4% | PASS |
| mem_writes | `oltp_read_write` | 74.26ms | 110.71ms | 1.5× | 1.4% | PASS |
| file_reads | `oltp_point_select` | 96.09ms | 44.26ms | 0.5× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 21.01ms | 12.47ms | 0.6× | 1.4% | PASS |
| file_reads | `oltp_sum_range` | 19.48ms | 12.27ms | 0.6× | 1.2% | PASS |
| file_reads | `oltp_order_range` | 3.58ms | 2.85ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_distinct_range` | 4.33ms | 3.68ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_index_scan` | 10.31ms | 6.60ms | 0.6× | 1.1% | PASS |
| file_reads | `select_random_points` | 24.46ms | 17.63ms | 0.7× | 1.6% | PASS |
| file_reads | `select_random_ranges` | 9.63ms | 5.92ms | 0.6× | 0.6% | PASS |
| file_reads | `covering_index_scan` | 10.48ms | 5.57ms | 0.5× | 0.9% | PASS |
| file_reads | `groupby_scan` | 28.82ms | 28.61ms | 1.0× | 1.0% | PASS |
| file_reads | `index_join` | 12.93ms | 8.70ms | 0.7× | 1.2% | PASS |
| file_reads | `index_join_scan` | 4.03ms | 4.96ms | 1.2× | 1.2% | PASS |
| file_reads | `types_table_scan` | 884.67ms | 969.19ms | 1.1× | 0.9% | PASS |
| file_reads | `table_scan` | 999.20ms | 1.06s | 1.1× | 0.7% | PASS |
| file_reads | `oltp_read_only` | 207.32ms | 127.34ms | 0.6× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 240.21ms | 331.81ms | 1.4× | 3.4% | PASS |
| file_writes | `oltp_insert` | 27.72ms | 48.67ms | 1.8× | 13.2% | PASS |
| file_writes | `oltp_update_index` | 157.05ms | 198.83ms | 1.3× | 9.1% | PASS |
| file_writes | `oltp_update_non_index` | 146.37ms | 127.52ms | 0.9× | 15.8% | PASS |
| file_writes | `oltp_delete_insert` | 161.47ms | 142.65ms | 0.9× | 13.6% | PASS |
| file_writes | `oltp_write_only` | 122.90ms | 108.69ms | 0.9× | 16.1% | PASS |
| file_writes | `types_delete_insert` | 121.88ms | 79.50ms | 0.7× | 14.7% | PASS |
| file_writes | `oltp_read_write` | 197.96ms | 171.03ms | 0.9× | 22.1% | PASS |
| ac_reads | `oltp_point_select` | 48.74ms | 44.34ms | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_range_select` | 16.40ms | 12.53ms | 0.8× | 1.3% | PASS |
| ac_reads | `oltp_sum_range` | 15.13ms | 12.35ms | 0.8× | 1.2% | PASS |
| ac_reads | `oltp_order_range` | 3.19ms | 2.86ms | 0.9× | 1.0% | PASS |
| ac_reads | `oltp_distinct_range` | 3.94ms | 3.70ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_index_scan` | 5.75ms | 6.63ms | 1.2× | 0.8% | PASS |
| ac_reads | `select_random_points` | 19.91ms | 17.69ms | 0.9× | 1.2% | PASS |
| ac_reads | `select_random_ranges` | 5.01ms | 5.93ms | 1.2× | 0.7% | PASS |
| ac_reads | `covering_index_scan` | 5.88ms | 5.56ms | 0.9× | 0.8% | PASS |
| ac_reads | `groupby_scan` | 28.53ms | 28.56ms | 1.0× | 0.7% | PASS |
| ac_reads | `index_join` | 10.72ms | 8.77ms | 0.8× | 1.2% | PASS |
| ac_reads | `index_join_scan` | 3.64ms | 4.96ms | 1.4× | 1.3% | PASS |
| ac_reads | `types_table_scan` | 895.18ms | 977.30ms | 1.1× | 0.7% | PASS |
| ac_reads | `table_scan` | 1.02s | 1.07s | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_read_only` | 139.32ms | 127.59ms | 0.9× | 0.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 37.91ms | 93.22ms | 2.5× | 59.6% | PASS |
| ac_writes | `oltp_insert_ac` | 32.41ms | 129.70ms | 4.0× | 45.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 31.91ms | 89.10ms | 2.8× | 25.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 25.83ms | 85.22ms | 3.3× | 37.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 29.83ms | 105.47ms | 3.5× | 38.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 27.86ms | 79.59ms | 2.9× | 20.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 23.32ms | 77.84ms | 3.3× | 27.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 36.15ms | 97.86ms | 2.7× | 39.4% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 29.36ms | 31.63ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_range_select` | 17.63ms | 16.81ms | 1.0× | 0.9% | PASS |
| mem_reads | `oltp_sum_range` | 15.06ms | 16.28ms | 1.1× | 0.7% | PASS |
| mem_reads | `oltp_order_range` | 3.05ms | 3.14ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 3.80ms | 4.01ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.92ms | 5.01ms | 1.3× | 3.3% | PASS |
| mem_reads | `select_random_points` | 22.61ms | 24.41ms | 1.1× | 3.9% | PASS |
| mem_reads | `select_random_ranges` | 6.21ms | 6.72ms | 1.1× | 1.2% | PASS |
| mem_reads | `covering_index_scan` | 3.35ms | 3.66ms | 1.1× | 4.3% | PASS |
| mem_reads | `groupby_scan` | 30.12ms | 32.79ms | 1.1× | 0.9% | PASS |
| mem_reads | `index_join` | 6.74ms | 9.12ms | 1.4× | 2.6% | PASS |
| mem_reads | `index_join_scan` | 3.85ms | 5.02ms | 1.3× | 2.0% | PASS |
| mem_reads | `types_table_scan` | 954.13ms | 1.00s | 1.1× | 2.1% | PASS |
| mem_reads | `table_scan` | 1.25s | 1.11s | 0.9× | 1.6% | PASS |
| mem_reads | `oltp_read_only` | 130.22ms | 135.74ms | 1.0× | 1.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 184.19ms | 272.12ms | 1.5× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 14.86ms | 27.92ms | 1.9× | 1.3% | PASS |
| mem_writes | `oltp_update_index` | 60.74ms | 112.03ms | 1.8× | 3.0% | PASS |
| mem_writes | `oltp_update_non_index` | 47.35ms | 73.51ms | 1.6× | 1.6% | PASS |
| mem_writes | `oltp_delete_insert` | 48.24ms | 86.04ms | 1.8× | 1.7% | PASS |
| mem_writes | `oltp_write_only` | 25.63ms | 52.32ms | 2.0× | 1.9% | PASS |
| mem_writes | `types_delete_insert` | 28.13ms | 44.26ms | 1.6× | 1.9% | PASS |
| mem_writes | `oltp_read_write` | 90.95ms | 131.04ms | 1.4× | 2.5% | PASS |
| file_reads | `oltp_point_select` | 98.42ms | 49.01ms | 0.5× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 24.77ms | 18.49ms | 0.7× | 1.8% | PASS |
| file_reads | `oltp_sum_range` | 21.94ms | 17.95ms | 0.8× | 1.5% | PASS |
| file_reads | `oltp_order_range` | 3.89ms | 3.36ms | 0.9× | 1.1% | PASS |
| file_reads | `oltp_distinct_range` | 4.67ms | 4.22ms | 0.9× | 1.1% | PASS |
| file_reads | `oltp_index_scan` | 11.43ms | 7.01ms | 0.6× | 1.1% | PASS |
| file_reads | `select_random_points` | 31.36ms | 27.92ms | 0.9× | 2.5% | PASS |
| file_reads | `select_random_ranges` | 13.48ms | 8.65ms | 0.6× | 0.9% | PASS |
| file_reads | `covering_index_scan` | 11.01ms | 5.62ms | 0.5× | 1.5% | PASS |
| file_reads | `groupby_scan` | 31.00ms | 33.02ms | 1.1× | 0.8% | PASS |
| file_reads | `index_join` | 11.04ms | 10.62ms | 1.0× | 3.2% | PASS |
| file_reads | `index_join_scan` | 4.86ms | 5.61ms | 1.2× | 7.2% | PASS |
| file_reads | `types_table_scan` | 1.02s | 1.03s | 1.0× | 0.8% | PASS |
| file_reads | `table_scan` | 1.28s | 1.12s | 0.9× | 0.7% | PASS |
| file_reads | `oltp_read_only` | 224.66ms | 157.42ms | 0.7× | 1.1% | PASS |
| file_writes | `oltp_bulk_insert` | 274.14ms | 335.20ms | 1.2× | 12.1% | PASS |
| file_writes | `oltp_insert` | 37.97ms | 47.69ms | 1.3× | 48.0% | PASS |
| file_writes | `oltp_update_index` | 170.27ms | 185.98ms | 1.1× | 13.2% | PASS |
| file_writes | `oltp_update_non_index` | 196.93ms | 168.23ms | 0.9× | 35.9% | PASS |
| file_writes | `oltp_delete_insert` | 186.97ms | 138.11ms | 0.7× | 25.7% | PASS |
| file_writes | `oltp_write_only` | 123.52ms | 111.47ms | 0.9× | 39.8% | PASS |
| file_writes | `types_delete_insert` | 125.69ms | 87.52ms | 0.7× | 53.0% | PASS |
| file_writes | `oltp_read_write` | 204.75ms | 181.30ms | 0.9× | 25.7% | PASS |
| ac_reads | `oltp_point_select` | 48.21ms | 46.82ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_range_select` | 19.17ms | 18.33ms | 1.0× | 2.4% | PASS |
| ac_reads | `oltp_sum_range` | 17.06ms | 18.08ms | 1.1× | 1.5% | PASS |
| ac_reads | `oltp_order_range` | 3.41ms | 3.34ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_distinct_range` | 4.17ms | 4.22ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_index_scan` | 6.49ms | 6.89ms | 1.1× | 2.3% | PASS |
| ac_reads | `select_random_points` | 24.27ms | 26.46ms | 1.1× | 2.9% | PASS |
| ac_reads | `select_random_ranges` | 8.41ms | 8.53ms | 1.0× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 6.06ms | 5.63ms | 0.9× | 1.1% | PASS |
| ac_reads | `groupby_scan` | 30.35ms | 32.87ms | 1.1× | 0.8% | PASS |
| ac_reads | `index_join` | 8.20ms | 10.29ms | 1.3× | 3.3% | PASS |
| ac_reads | `index_join_scan` | 3.90ms | 5.22ms | 1.3× | 4.1% | PASS |
| ac_reads | `types_table_scan` | 996.29ms | 1.02s | 1.0× | 1.3% | PASS |
| ac_reads | `table_scan` | 1.27s | 1.12s | 0.9× | 0.7% | PASS |
| ac_reads | `oltp_read_only` | 162.07ms | 161.96ms | 1.0× | 1.1% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.84ms | 124.39ms | 5.7× | 72.0% | PASS |
| ac_writes | `oltp_insert_ac` | 29.89ms | 126.67ms | 4.2× | 71.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 43.31ms | 170.21ms | 3.9× | 61.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 23.86ms | 77.13ms | 3.2× | 36.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 41.85ms | 141.68ms | 3.4× | 59.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 27.69ms | 101.61ms | 3.7× | 56.9% | PASS |
| ac_writes | `types_delete_insert_ac` | 28.80ms | 104.30ms | 3.6× | 63.1% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.42ms | 139.51ms | 4.6× | 64.9% | PASS |

</details>

</details>

## Version-control latency

Wall time: 2m 3s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 91.14ms | 130.00ms | 70.1% | 0.7% | PASS |
| `status_dirty_many_tables` | 95.10ms | 130.00ms | 73.2% | 0.8% | PASS |
| `diff_regular_working_one_table` | 86.41ms | 120.00ms | 72.0% | 0.5% | PASS |
| `diff_regular_working_many_tables` | 99.28ms | 140.00ms | 70.9% | 0.4% | PASS |
| `diff_stat_working_many_tables` | 99.20ms | 140.00ms | 70.9% | 0.5% | PASS |
| `diff_schema_working_many_tables` | 100.14ms | 140.00ms | 71.5% | 0.4% | PASS |
| `branch_list_many_branches` | 20.48ms | 35.00ms | 58.5% | 1.5% | PASS |
| `branch_create_delete` | 22.94ms | 40.00ms | 57.4% | 1.2% | PASS |
| `checkout_branch_clean` | 58.33ms | 150.00ms | 38.9% | 1.0% | PASS |
| `merge_data_no_conflicts` | 25.91ms | 50.00ms | 51.8% | 1.7% | PASS |
| `merge_schema_no_conflicts` | 18.29ms | 35.00ms | 52.3% | 1.8% | PASS |
| `merge_data_conflicts` | 28.13ms | 180.00ms | 15.6% | 1.3% | PASS |
| `merge_data_conflicts_with_resolve` | 28.06ms | 180.00ms | 15.6% | 0.9% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
