# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-22 18:20 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/51117804714)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.13s | 8.28s | 1.0× | 2.4% | **PASS** |
| Writes | 1.54s | 2.62s | 1.7× | 2.3% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.85s | 8.57s | 1.0× | 2.2% | **PASS** |
| Writes | 3.65s | 3.93s | 1.1× | 3.6% | **FAIL** |
| Autocommit writes | 808.42ms | 2.16s | 2.7× | 7.1% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 2.46s | 2.68s | 1.1× | 1.4% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.98s | 1.96s | 1.0× | 2.8% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.74s | 1.79s | 1.0× | 2.5% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.94s | 1.85s | 1.0× | 3.0% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 439.61ms | 761.10ms | 1.7× | 1.9% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 375.37ms | 644.69ms | 1.7× | 2.6% | **FAIL** |
| In-memory | Writes | blobpk | 8 | 55 | 355.29ms | 607.18ms | 1.7× | 2.3% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 374.50ms | 611.33ms | 1.6× | 2.8% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 2.72s | 2.75s | 1.0× | 1.6% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.23s | 2.04s | 0.9× | 2.1% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 1.99s | 1.92s | 1.0× | 3.2% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 1.92s | 1.85s | 1.0× | 2.6% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 596.47ms | 830.43ms | 1.4× | 1.4% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.14s | 1.11s | 1.0× | 3.9% | **FAIL** |
| File-backed | Writes | blobpk | 8 | 55 | 1.04s | 1.06s | 1.0× | 4.9% | **FAIL** |
| File-backed | Writes | compositepk | 8 | 55 | 878.81ms | 935.07ms | 1.1× | 5.1% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 2.67s | 2.78s | 1.0× | 1.6% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 2.21s | 2.13s | 1.0× | 1.6% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.02s | 2.02s | 1.0× | 3.0% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.82s | 1.87s | 1.0× | 2.8% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 191.08ms | 599.69ms | 3.1× | 6.3% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 185.73ms | 496.18ms | 2.7× | 4.6% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 225.83ms | 526.48ms | 2.3× | 8.9% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 205.78ms | 533.92ms | 2.6× | 7.9% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.61ms | 29.54ms | 1.2× | 1.7% | PASS |
| mem_reads | `oltp_range_select` | 11.28ms | 11.58ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_sum_range` | 9.48ms | 11.17ms | 1.2× | 1.4% | PASS |
| mem_reads | `oltp_order_range` | 2.68ms | 2.91ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 3.64ms | 4.02ms | 1.1× | 0.9% | PASS |
| mem_reads | `oltp_index_scan` | 3.88ms | 5.17ms | 1.3× | 1.7% | PASS |
| mem_reads | `select_random_points` | 10.21ms | 10.75ms | 1.1× | 2.4% | PASS |
| mem_reads | `select_random_ranges` | 3.05ms | 3.93ms | 1.3× | 1.3% | PASS |
| mem_reads | `covering_index_scan` | 4.17ms | 4.24ms | 1.0× | 2.0% | PASS |
| mem_reads | `groupby_scan` | 30.23ms | 33.89ms | 1.1× | 0.9% | PASS |
| mem_reads | `index_join` | 5.82ms | 8.14ms | 1.4× | 2.9% | PASS |
| mem_reads | `index_join_scan` | 3.33ms | 4.35ms | 1.3× | 2.1% | PASS |
| mem_reads | `types_table_scan` | 1.05s | 1.17s | 1.1× | 1.3% | PASS |
| mem_reads | `table_scan` | 1.19s | 1.27s | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_read_only` | 109.17ms | 121.79ms | 1.1× | 1.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 176.14ms | 277.42ms | 1.6× | 1.2% | PASS |
| mem_writes | `oltp_insert` | 15.16ms | 28.71ms | 1.9× | 1.8% | PASS |
| mem_writes | `oltp_update_index` | 51.24ms | 103.64ms | 2.0× | 1.6% | PASS |
| mem_writes | `oltp_update_non_index` | 35.74ms | 64.51ms | 1.8× | 2.3% | PASS |
| mem_writes | `oltp_delete_insert` | 44.68ms | 78.57ms | 1.8× | 2.0% | PASS |
| mem_writes | `oltp_write_only` | 21.99ms | 50.30ms | 2.3× | 2.6% | PASS |
| mem_writes | `types_delete_insert` | 24.69ms | 41.16ms | 1.7× | 1.4% | PASS |
| mem_writes | `oltp_read_write` | 69.97ms | 116.79ms | 1.7× | 2.8% | PASS |
| file_reads | `oltp_point_select` | 93.98ms | 47.51ms | 0.5× | 0.7% | PASS |
| file_reads | `oltp_range_select` | 18.97ms | 13.61ms | 0.7× | 2.1% | PASS |
| file_reads | `oltp_sum_range` | 17.30ms | 13.25ms | 0.8× | 1.6% | PASS |
| file_reads | `oltp_order_range` | 3.62ms | 3.20ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_distinct_range` | 4.60ms | 4.31ms | 0.9× | 2.2% | PASS |
| file_reads | `oltp_index_scan` | 11.24ms | 7.36ms | 0.7× | 2.2% | PASS |
| file_reads | `select_random_points` | 18.38ms | 12.97ms | 0.7× | 2.9% | PASS |
| file_reads | `select_random_ranges` | 10.07ms | 5.77ms | 0.6× | 1.3% | PASS |
| file_reads | `covering_index_scan` | 11.30ms | 6.34ms | 0.6× | 1.7% | PASS |
| file_reads | `groupby_scan` | 31.59ms | 34.41ms | 1.1× | 1.0% | PASS |
| file_reads | `index_join` | 10.11ms | 9.54ms | 0.9× | 2.8% | PASS |
| file_reads | `index_join_scan` | 4.33ms | 4.75ms | 1.1× | 2.3% | PASS |
| file_reads | `types_table_scan` | 1.06s | 1.17s | 1.1× | 1.2% | PASS |
| file_reads | `table_scan` | 1.21s | 1.27s | 1.0× | 1.5% | PASS |
| file_reads | `oltp_read_only` | 213.25ms | 148.48ms | 0.7× | 1.1% | PASS |
| file_writes | `oltp_bulk_insert` | 190.15ms | 286.55ms | 1.5× | 0.9% | PASS |
| file_writes | `oltp_insert` | 21.95ms | 31.84ms | 1.5× | 1.9% | PASS |
| file_writes | `oltp_update_index` | 77.68ms | 115.10ms | 1.5× | 1.5% | PASS |
| file_writes | `oltp_update_non_index` | 59.07ms | 77.06ms | 1.3× | 1.3% | PASS |
| file_writes | `oltp_delete_insert` | 67.28ms | 90.58ms | 1.3× | 1.3% | PASS |
| file_writes | `oltp_write_only` | 45.27ms | 58.81ms | 1.3× | 1.3% | PASS |
| file_writes | `types_delete_insert` | 40.29ms | 44.65ms | 1.1× | 1.5% | PASS |
| file_writes | `oltp_read_write` | 94.78ms | 125.85ms | 1.3× | 1.4% | PASS |
| ac_reads | `oltp_point_select` | 47.20ms | 47.96ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_range_select` | 14.37ms | 13.63ms | 0.9× | 1.7% | PASS |
| ac_reads | `oltp_sum_range` | 12.49ms | 13.31ms | 1.1× | 2.2% | PASS |
| ac_reads | `oltp_order_range` | 3.14ms | 3.19ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_distinct_range` | 4.11ms | 4.31ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_index_scan` | 6.50ms | 7.31ms | 1.1× | 1.6% | PASS |
| ac_reads | `select_random_points` | 13.01ms | 12.79ms | 1.0× | 2.5% | PASS |
| ac_reads | `select_random_ranges` | 5.47ms | 5.77ms | 1.1× | 0.8% | PASS |
| ac_reads | `covering_index_scan` | 6.97ms | 6.39ms | 0.9× | 1.9% | PASS |
| ac_reads | `groupby_scan` | 30.92ms | 34.38ms | 1.1× | 0.8% | PASS |
| ac_reads | `index_join` | 7.74ms | 9.76ms | 1.3× | 2.6% | PASS |
| ac_reads | `index_join_scan` | 3.80ms | 4.87ms | 1.3× | 2.7% | PASS |
| ac_reads | `types_table_scan` | 1.10s | 1.19s | 1.1× | 0.8% | PASS |
| ac_reads | `table_scan` | 1.27s | 1.29s | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_read_only` | 145.76ms | 150.12ms | 1.0× | 0.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.07ms | 60.76ms | 2.9× | 5.2% | PASS |
| ac_writes | `oltp_insert_ac` | 23.35ms | 74.70ms | 3.2× | 4.4% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.57ms | 86.03ms | 3.4× | 4.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.69ms | 68.98ms | 3.0× | 6.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.82ms | 78.81ms | 3.3× | 7.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.44ms | 78.55ms | 3.2× | 7.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.97ms | 67.99ms | 3.2× | 8.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.17ms | 83.87ms | 2.9× | 6.2% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 23.38ms | 23.20ms | 1.0× | 3.5% | PASS |
| mem_reads | `oltp_range_select` | 10.37ms | 8.51ms | 0.8× | 3.4% | PASS |
| mem_reads | `oltp_sum_range` | 10.72ms | 8.67ms | 0.8× | 2.3% | PASS |
| mem_reads | `oltp_order_range` | 2.20ms | 1.98ms | 0.9× | 2.0% | PASS |
| mem_reads | `oltp_distinct_range` | 2.79ms | 2.44ms | 0.9× | 2.2% | PASS |
| mem_reads | `oltp_index_scan` | 2.46ms | 3.89ms | 1.6× | 2.8% | PASS |
| mem_reads | `select_random_points` | 17.93ms | 15.11ms | 0.8× | 3.4% | PASS |
| mem_reads | `select_random_ranges` | 2.57ms | 3.60ms | 1.4× | 2.4% | PASS |
| mem_reads | `covering_index_scan` | 2.39ms | 3.23ms | 1.4× | 2.6% | PASS |
| mem_reads | `groupby_scan` | 22.91ms | 21.29ms | 0.9× | 1.1% | PASS |
| mem_reads | `index_join` | 8.68ms | 6.71ms | 0.8× | 5.9% | PASS |
| mem_reads | `index_join_scan` | 3.00ms | 4.75ms | 1.6× | 4.6% | PASS |
| mem_reads | `types_table_scan` | 791.78ms | 803.86ms | 1.0× | 2.5% | PASS |
| mem_reads | `table_scan` | 967.63ms | 957.34ms | 1.0× | 3.5% | PASS |
| mem_reads | `oltp_read_only` | 115.26ms | 94.27ms | 0.8× | 3.4% | PASS |
| mem_writes | `oltp_bulk_insert` | 142.95ms | 226.85ms | 1.6× | 1.9% | PASS |
| mem_writes | `oltp_insert` | 10.56ms | 24.38ms | 2.3× | 1.8% | FAIL |
| mem_writes | `oltp_update_index` | 43.41ms | 94.81ms | 2.2× | 2.4% | PASS |
| mem_writes | `oltp_update_non_index` | 34.20ms | 58.15ms | 1.7× | 2.9% | PASS |
| mem_writes | `oltp_delete_insert` | 35.97ms | 69.28ms | 1.9× | 2.3% | PASS |
| mem_writes | `oltp_write_only` | 19.67ms | 43.04ms | 2.2× | 3.2% | PASS |
| mem_writes | `types_delete_insert` | 26.87ms | 37.42ms | 1.4× | 2.8% | PASS |
| mem_writes | `oltp_read_write` | 61.72ms | 90.77ms | 1.5× | 6.2% | PASS |
| file_reads | `oltp_point_select` | 81.10ms | 38.52ms | 0.5× | 2.1% | PASS |
| file_reads | `oltp_range_select` | 17.04ms | 10.28ms | 0.6× | 2.6% | PASS |
| file_reads | `oltp_sum_range` | 16.53ms | 10.35ms | 0.6× | 2.1% | PASS |
| file_reads | `oltp_order_range` | 3.03ms | 2.29ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_distinct_range` | 3.60ms | 2.81ms | 0.8× | 1.5% | PASS |
| file_reads | `oltp_index_scan` | 8.56ms | 5.99ms | 0.7× | 1.9% | PASS |
| file_reads | `select_random_points` | 23.12ms | 15.77ms | 0.7× | 5.0% | PASS |
| file_reads | `select_random_ranges` | 8.13ms | 5.07ms | 0.6× | 1.7% | PASS |
| file_reads | `covering_index_scan` | 8.54ms | 4.89ms | 0.6× | 2.6% | PASS |
| file_reads | `groupby_scan` | 23.74ms | 21.77ms | 0.9× | 1.3% | PASS |
| file_reads | `index_join` | 11.77ms | 7.80ms | 0.7× | 2.6% | PASS |
| file_reads | `index_join_scan` | 3.55ms | 4.61ms | 1.3× | 1.6% | PASS |
| file_reads | `types_table_scan` | 841.44ms | 847.10ms | 1.0× | 3.3% | PASS |
| file_reads | `table_scan` | 993.39ms | 957.89ms | 1.0× | 2.2% | PASS |
| file_reads | `oltp_read_only` | 187.98ms | 109.21ms | 0.6× | 2.3% | PASS |
| file_writes | `oltp_bulk_insert` | 220.67ms | 296.67ms | 1.3× | 3.5% | PASS |
| file_writes | `oltp_insert` | 19.89ms | 48.15ms | 2.4× | 4.6% | FAIL |
| file_writes | `oltp_update_index` | 171.72ms | 192.48ms | 1.1× | 4.0% | PASS |
| file_writes | `oltp_update_non_index` | 141.87ms | 120.20ms | 0.8× | 3.9% | PASS |
| file_writes | `oltp_delete_insert` | 172.71ms | 142.28ms | 0.8× | 3.6% | PASS |
| file_writes | `oltp_write_only` | 113.69ms | 91.87ms | 0.8× | 2.2% | PASS |
| file_writes | `types_delete_insert` | 133.81ms | 73.87ms | 0.6× | 10.2% | PASS |
| file_writes | `oltp_read_write` | 164.53ms | 145.31ms | 0.9× | 5.8% | PASS |
| ac_reads | `oltp_point_select` | 44.89ms | 39.05ms | 0.9× | 3.9% | PASS |
| ac_reads | `oltp_range_select` | 14.31ms | 10.64ms | 0.7× | 2.6% | PASS |
| ac_reads | `oltp_sum_range` | 13.70ms | 10.68ms | 0.8× | 3.1% | PASS |
| ac_reads | `oltp_order_range` | 2.73ms | 2.30ms | 0.8× | 1.3% | PASS |
| ac_reads | `oltp_distinct_range` | 3.24ms | 2.77ms | 0.9× | 1.5% | PASS |
| ac_reads | `oltp_index_scan` | 5.08ms | 6.04ms | 1.2× | 2.5% | PASS |
| ac_reads | `select_random_points` | 21.34ms | 16.98ms | 0.8× | 6.1% | PASS |
| ac_reads | `select_random_ranges` | 4.65ms | 5.25ms | 1.1× | 1.4% | PASS |
| ac_reads | `covering_index_scan` | 4.84ms | 4.87ms | 1.0× | 1.6% | PASS |
| ac_reads | `groupby_scan` | 23.86ms | 22.11ms | 0.9× | 1.5% | PASS |
| ac_reads | `index_join` | 10.70ms | 8.38ms | 0.8× | 3.7% | PASS |
| ac_reads | `index_join_scan` | 3.40ms | 5.08ms | 1.5× | 4.1% | PASS |
| ac_reads | `types_table_scan` | 863.25ms | 873.05ms | 1.0× | 1.3% | PASS |
| ac_reads | `table_scan` | 1.05s | 1.00s | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_read_only` | 142.50ms | 118.11ms | 0.8× | 1.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.06ms | 53.01ms | 2.4× | 3.4% | PASS |
| ac_writes | `oltp_insert_ac` | 23.53ms | 61.18ms | 2.6× | 4.8% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.15ms | 68.41ms | 2.8× | 4.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.04ms | 57.83ms | 2.7× | 5.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.22ms | 64.91ms | 2.8× | 4.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.05ms | 64.44ms | 2.8× | 4.3% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.99ms | 60.18ms | 2.7× | 7.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.68ms | 66.22ms | 2.5× | 4.9% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.61ms | 25.32ms | 0.9× | 2.5% | PASS |
| mem_reads | `oltp_range_select` | 11.96ms | 9.59ms | 0.8× | 3.0% | PASS |
| mem_reads | `oltp_sum_range` | 11.28ms | 9.56ms | 0.8× | 1.6% | PASS |
| mem_reads | `oltp_order_range` | 2.30ms | 2.12ms | 0.9× | 1.5% | PASS |
| mem_reads | `oltp_distinct_range` | 2.85ms | 2.62ms | 0.9× | 1.7% | PASS |
| mem_reads | `oltp_index_scan` | 2.75ms | 4.65ms | 1.7× | 1.8% | PASS |
| mem_reads | `select_random_points` | 19.99ms | 16.64ms | 0.8× | 2.7% | PASS |
| mem_reads | `select_random_ranges` | 2.55ms | 3.81ms | 1.5× | 1.8% | PASS |
| mem_reads | `covering_index_scan` | 2.55ms | 3.60ms | 1.4× | 2.4% | PASS |
| mem_reads | `groupby_scan` | 23.00ms | 22.02ms | 1.0× | 1.0% | PASS |
| mem_reads | `index_join` | 8.78ms | 7.92ms | 0.9× | 3.9% | PASS |
| mem_reads | `index_join_scan` | 3.00ms | 5.18ms | 1.7× | 5.0% | PASS |
| mem_reads | `types_table_scan` | 713.36ms | 748.68ms | 1.0× | 2.5% | PASS |
| mem_reads | `table_scan` | 824.01ms | 852.59ms | 1.0× | 2.8% | PASS |
| mem_reads | `oltp_read_only` | 88.78ms | 77.60ms | 0.9× | 3.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 139.57ms | 213.22ms | 1.5× | 1.2% | PASS |
| mem_writes | `oltp_insert` | 10.79ms | 24.65ms | 2.3× | 1.5% | PASS |
| mem_writes | `oltp_update_index` | 41.38ms | 91.15ms | 2.2× | 3.3% | PASS |
| mem_writes | `oltp_update_non_index` | 31.81ms | 54.27ms | 1.7× | 3.1% | PASS |
| mem_writes | `oltp_delete_insert` | 32.55ms | 65.44ms | 2.0× | 2.3% | PASS |
| mem_writes | `oltp_write_only` | 17.66ms | 40.22ms | 2.3× | 2.2% | PASS |
| mem_writes | `types_delete_insert` | 24.10ms | 33.88ms | 1.4× | 2.0% | PASS |
| mem_writes | `oltp_read_write` | 57.43ms | 84.36ms | 1.5× | 3.8% | PASS |
| file_reads | `oltp_point_select` | 79.95ms | 38.12ms | 0.5× | 2.1% | PASS |
| file_reads | `oltp_range_select` | 16.79ms | 10.26ms | 0.6× | 3.2% | PASS |
| file_reads | `oltp_sum_range` | 16.19ms | 10.37ms | 0.6× | 3.8% | PASS |
| file_reads | `oltp_order_range` | 2.84ms | 2.18ms | 0.8× | 2.4% | PASS |
| file_reads | `oltp_distinct_range` | 3.47ms | 2.76ms | 0.8× | 3.0% | PASS |
| file_reads | `oltp_index_scan` | 8.38ms | 5.70ms | 0.7× | 4.1% | PASS |
| file_reads | `select_random_points` | 21.61ms | 15.31ms | 0.7× | 5.1% | PASS |
| file_reads | `select_random_ranges` | 7.80ms | 4.93ms | 0.6× | 1.9% | PASS |
| file_reads | `covering_index_scan` | 8.21ms | 4.71ms | 0.6× | 1.7% | PASS |
| file_reads | `groupby_scan` | 22.01ms | 20.44ms | 0.9× | 1.5% | PASS |
| file_reads | `index_join` | 11.94ms | 7.75ms | 0.6× | 7.0% | PASS |
| file_reads | `index_join_scan` | 3.69ms | 4.78ms | 1.3× | 7.6% | PASS |
| file_reads | `types_table_scan` | 763.68ms | 813.08ms | 1.1× | 3.9% | PASS |
| file_reads | `table_scan` | 852.92ms | 876.46ms | 1.0× | 1.9% | PASS |
| file_reads | `oltp_read_only` | 166.34ms | 99.28ms | 0.6× | 3.2% | PASS |
| file_writes | `oltp_bulk_insert` | 201.07ms | 277.85ms | 1.4× | 3.5% | PASS |
| file_writes | `oltp_insert` | 19.01ms | 47.60ms | 2.5× | 4.8% | FAIL |
| file_writes | `oltp_update_index` | 150.27ms | 178.65ms | 1.2× | 6.1% | PASS |
| file_writes | `oltp_update_non_index` | 130.16ms | 118.23ms | 0.9× | 6.3% | PASS |
| file_writes | `oltp_delete_insert` | 150.71ms | 129.08ms | 0.9× | 3.1% | PASS |
| file_writes | `oltp_write_only` | 113.61ms | 91.94ms | 0.8× | 5.0% | PASS |
| file_writes | `types_delete_insert` | 111.11ms | 69.17ms | 0.6× | 6.3% | PASS |
| file_writes | `oltp_read_write` | 160.35ms | 145.75ms | 0.9× | 3.4% | PASS |
| ac_reads | `oltp_point_select` | 45.80ms | 39.28ms | 0.9× | 2.5% | PASS |
| ac_reads | `oltp_range_select` | 13.00ms | 10.16ms | 0.8× | 4.0% | PASS |
| ac_reads | `oltp_sum_range` | 12.10ms | 10.02ms | 0.8× | 2.5% | PASS |
| ac_reads | `oltp_order_range` | 2.54ms | 2.23ms | 0.9× | 2.0% | PASS |
| ac_reads | `oltp_distinct_range` | 3.07ms | 2.71ms | 0.9× | 1.6% | PASS |
| ac_reads | `oltp_index_scan` | 4.79ms | 5.74ms | 1.2× | 3.0% | PASS |
| ac_reads | `select_random_points` | 18.25ms | 15.09ms | 0.8× | 5.9% | PASS |
| ac_reads | `select_random_ranges` | 4.24ms | 4.97ms | 1.2× | 1.7% | PASS |
| ac_reads | `covering_index_scan` | 4.77ms | 4.67ms | 1.0× | 2.7% | PASS |
| ac_reads | `groupby_scan` | 22.32ms | 21.17ms | 0.9× | 2.4% | PASS |
| ac_reads | `index_join` | 10.00ms | 7.85ms | 0.8× | 6.5% | PASS |
| ac_reads | `index_join_scan` | 3.39ms | 5.16ms | 1.5× | 8.1% | PASS |
| ac_reads | `types_table_scan` | 828.51ms | 856.62ms | 1.0× | 4.1% | PASS |
| ac_reads | `table_scan` | 928.30ms | 928.78ms | 1.0× | 3.4% | PASS |
| ac_reads | `oltp_read_only` | 123.62ms | 105.27ms | 0.9× | 3.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 26.90ms | 53.22ms | 2.0× | 8.6% | PASS |
| ac_writes | `oltp_insert_ac` | 29.78ms | 67.16ms | 2.3× | 8.8% | PASS |
| ac_writes | `oltp_update_index_ac` | 29.99ms | 74.36ms | 2.5× | 8.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 25.07ms | 60.68ms | 2.4× | 7.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 29.46ms | 67.14ms | 2.3× | 9.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 28.70ms | 68.85ms | 2.4× | 12.3% | PASS |
| ac_writes | `types_delete_insert_ac` | 23.45ms | 62.57ms | 2.7× | 11.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 32.47ms | 72.50ms | 2.2× | 9.4% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.89ms | 24.10ms | 1.1× | 3.0% | PASS |
| mem_reads | `oltp_range_select` | 11.98ms | 11.90ms | 1.0× | 2.2% | PASS |
| mem_reads | `oltp_sum_range` | 10.74ms | 11.47ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_order_range` | 2.34ms | 2.30ms | 1.0× | 1.6% | PASS |
| mem_reads | `oltp_distinct_range` | 2.91ms | 2.84ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_index_scan` | 3.03ms | 4.00ms | 1.3× | 3.1% | PASS |
| mem_reads | `select_random_points` | 17.84ms | 19.85ms | 1.1× | 3.5% | PASS |
| mem_reads | `select_random_ranges` | 4.80ms | 5.28ms | 1.1× | 1.8% | PASS |
| mem_reads | `covering_index_scan` | 2.43ms | 3.15ms | 1.3× | 3.8% | PASS |
| mem_reads | `groupby_scan` | 22.98ms | 23.44ms | 1.0× | 0.9% | PASS |
| mem_reads | `index_join` | 5.01ms | 6.91ms | 1.4× | 4.5% | PASS |
| mem_reads | `index_join_scan` | 2.92ms | 4.53ms | 1.6× | 4.3% | PASS |
| mem_reads | `types_table_scan` | 713.45ms | 749.79ms | 1.1× | 2.6% | PASS |
| mem_reads | `table_scan` | 1.03s | 887.08ms | 0.9× | 3.3% | PASS |
| mem_reads | `oltp_read_only` | 92.01ms | 92.11ms | 1.0× | 3.1% | PASS |
| mem_writes | `oltp_bulk_insert` | 142.81ms | 204.80ms | 1.4× | 1.5% | PASS |
| mem_writes | `oltp_insert` | 11.09ms | 21.59ms | 1.9× | 2.8% | PASS |
| mem_writes | `oltp_update_index` | 44.80ms | 88.58ms | 2.0× | 3.0% | PASS |
| mem_writes | `oltp_update_non_index` | 34.97ms | 56.03ms | 1.6× | 2.9% | PASS |
| mem_writes | `oltp_delete_insert` | 34.11ms | 67.09ms | 2.0× | 2.8% | PASS |
| mem_writes | `oltp_write_only` | 18.55ms | 41.75ms | 2.3× | 1.8% | PASS |
| mem_writes | `types_delete_insert` | 21.79ms | 35.64ms | 1.6× | 2.1% | PASS |
| mem_writes | `oltp_read_write` | 66.38ms | 95.84ms | 1.4× | 3.7% | PASS |
| file_reads | `oltp_point_select` | 76.50ms | 39.42ms | 0.5× | 2.1% | PASS |
| file_reads | `oltp_range_select` | 17.66ms | 13.26ms | 0.8× | 2.8% | PASS |
| file_reads | `oltp_sum_range` | 16.15ms | 12.78ms | 0.8× | 2.1% | PASS |
| file_reads | `oltp_order_range` | 2.88ms | 2.42ms | 0.8× | 2.4% | PASS |
| file_reads | `oltp_distinct_range` | 3.40ms | 2.94ms | 0.9× | 2.2% | PASS |
| file_reads | `oltp_index_scan` | 8.68ms | 5.55ms | 0.6× | 3.5% | PASS |
| file_reads | `select_random_points` | 23.38ms | 21.15ms | 0.9× | 4.2% | PASS |
| file_reads | `select_random_ranges` | 10.46ms | 6.80ms | 0.7× | 2.9% | PASS |
| file_reads | `covering_index_scan` | 8.60ms | 4.67ms | 0.5× | 2.6% | PASS |
| file_reads | `groupby_scan` | 23.38ms | 23.37ms | 1.0× | 1.7% | PASS |
| file_reads | `index_join` | 8.14ms | 7.77ms | 1.0× | 3.8% | PASS |
| file_reads | `index_join_scan` | 3.43ms | 4.19ms | 1.2× | 4.2% | PASS |
| file_reads | `types_table_scan` | 707.55ms | 745.91ms | 1.1× | 2.0% | PASS |
| file_reads | `table_scan` | 839.05ms | 848.80ms | 1.0× | 3.6% | PASS |
| file_reads | `oltp_read_only` | 170.14ms | 113.69ms | 0.7× | 2.5% | PASS |
| file_writes | `oltp_bulk_insert` | 194.37ms | 257.99ms | 1.3× | 3.3% | PASS |
| file_writes | `oltp_insert` | 19.36ms | 35.63ms | 1.8× | 13.2% | PASS |
| file_writes | `oltp_update_index` | 148.72ms | 149.10ms | 1.0× | 5.1% | PASS |
| file_writes | `oltp_update_non_index` | 120.43ms | 98.68ms | 0.8× | 1.1% | PASS |
| file_writes | `oltp_delete_insert` | 120.48ms | 109.21ms | 0.9× | 2.9% | PASS |
| file_writes | `oltp_write_only` | 83.29ms | 85.71ms | 1.0× | 5.0% | PASS |
| file_writes | `types_delete_insert` | 70.25ms | 68.39ms | 1.0× | 10.7% | PASS |
| file_writes | `oltp_read_write` | 121.91ms | 130.36ms | 1.1× | 5.5% | PASS |
| ac_reads | `oltp_point_select` | 38.14ms | 37.63ms | 1.0× | 3.2% | PASS |
| ac_reads | `oltp_range_select` | 13.66ms | 12.88ms | 0.9× | 3.3% | PASS |
| ac_reads | `oltp_sum_range` | 11.79ms | 12.44ms | 1.1× | 3.0% | PASS |
| ac_reads | `oltp_order_range` | 2.53ms | 2.40ms | 0.9× | 2.8% | PASS |
| ac_reads | `oltp_distinct_range` | 3.10ms | 2.95ms | 1.0× | 2.6% | PASS |
| ac_reads | `oltp_index_scan` | 5.41ms | 5.75ms | 1.1× | 2.8% | PASS |
| ac_reads | `select_random_points` | 18.70ms | 20.22ms | 1.1× | 2.7% | PASS |
| ac_reads | `select_random_ranges` | 6.33ms | 6.46ms | 1.0× | 1.7% | PASS |
| ac_reads | `covering_index_scan` | 4.21ms | 3.96ms | 0.9× | 2.3% | PASS |
| ac_reads | `groupby_scan` | 22.33ms | 22.86ms | 1.0× | 1.6% | PASS |
| ac_reads | `index_join` | 6.42ms | 7.79ms | 1.2× | 4.5% | PASS |
| ac_reads | `index_join_scan` | 3.35ms | 4.46ms | 1.3× | 4.9% | PASS |
| ac_reads | `types_table_scan` | 715.56ms | 751.13ms | 1.0× | 2.3% | PASS |
| ac_reads | `table_scan` | 848.53ms | 864.74ms | 1.0× | 3.0% | PASS |
| ac_reads | `oltp_read_only` | 116.87ms | 112.90ms | 1.0× | 2.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.43ms | 56.84ms | 2.5× | 9.8% | PASS |
| ac_writes | `oltp_insert_ac` | 26.66ms | 67.33ms | 2.5× | 5.6% | PASS |
| ac_writes | `oltp_update_index_ac` | 28.20ms | 75.55ms | 2.7× | 8.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.22ms | 61.24ms | 2.8× | 6.2% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.87ms | 69.54ms | 2.7× | 11.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.70ms | 69.95ms | 2.7× | 7.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 26.39ms | 58.53ms | 2.2× | 8.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 28.31ms | 74.94ms | 2.6× | 4.3% | PASS |

</details>

</details>

## Version-control latency

Wall time: 1m 23s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 55.41ms | 130.00ms | 42.6% | 0.6% | PASS |
| `status_dirty_many_tables` | 58.59ms | 130.00ms | 45.1% | 0.6% | PASS |
| `diff_regular_working_one_table` | 53.05ms | 120.00ms | 44.2% | 0.6% | PASS |
| `diff_regular_working_many_tables` | 61.48ms | 140.00ms | 43.9% | 0.6% | PASS |
| `diff_stat_working_many_tables` | 60.77ms | 140.00ms | 43.4% | 0.5% | PASS |
| `diff_schema_working_many_tables` | 61.32ms | 140.00ms | 43.8% | 0.7% | PASS |
| `branch_list_many_branches` | 12.75ms | 35.00ms | 36.4% | 1.2% | PASS |
| `branch_create_delete` | 14.29ms | 40.00ms | 35.7% | 1.6% | PASS |
| `checkout_branch_clean` | 36.57ms | 150.00ms | 24.4% | 1.3% | PASS |
| `merge_data_no_conflicts` | 16.59ms | 50.00ms | 33.2% | 1.5% | PASS |
| `merge_schema_no_conflicts` | 12.56ms | 35.00ms | 35.9% | 1.5% | PASS |
| `merge_data_conflicts` | 18.84ms | 180.00ms | 10.5% | 1.3% | PASS |
| `merge_data_conflicts_with_resolve` | 18.67ms | 180.00ms | 10.4% | 1.0% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
