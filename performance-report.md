# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-13 03:35 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/49050906500)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 9.03s | 9.38s | 1.0× | 1.7% | **PASS** |
| Writes | 1.78s | 3.05s | 1.7× | 1.4% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 9.61s | 9.56s | 1.0× | 1.3% | **PASS** |
| Writes | 3.39s | 3.99s | 1.2× | 4.2% | **PASS** |
| Autocommit writes | 685.09ms | 2.10s | 3.1× | 8.1% | **FAIL** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 2.21s | 2.19s | 1.0× | 1.8% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.78s | 2.85s | 1.0× | 1.9% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.11s | 2.27s | 1.1× | 2.0% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.94s | 2.06s | 1.1× | 1.0% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 345.19ms | 576.12ms | 1.7× | 1.9% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 593.91ms | 1.07s | 1.8× | 1.5% | **FAIL** |
| In-memory | Writes | blobpk | 8 | 55 | 464.49ms | 789.59ms | 1.7× | 1.4% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 373.35ms | 614.99ms | 1.6× | 0.8% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 2.22s | 2.19s | 1.0× | 0.9% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.92s | 2.89s | 1.0× | 1.6% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.43s | 2.41s | 1.0× | 1.8% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.04s | 2.08s | 1.0× | 1.1% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 812.68ms | 852.64ms | 1.0× | 5.8% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 928.68ms | 1.17s | 1.3× | 3.7% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.19s | 1.29s | 1.1× | 10.7% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 458.11ms | 677.44ms | 1.5× | 1.6% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 2.09s | 2.19s | 1.1× | 1.0% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 2.63s | 2.86s | 1.1× | 1.8% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.16s | 2.29s | 1.1× | 1.2% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 2.00s | 2.08s | 1.0× | 1.2% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 157.46ms | 522.89ms | 3.3× | 14.1% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 190.77ms | 564.54ms | 3.0× | 6.4% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 256.95ms | 720.37ms | 2.8× | 64.5% | **FAIL** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 79.90ms | 296.92ms | 3.7× | 5.0% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 18.95ms | 21.99ms | 1.2× | 2.1% | PASS |
| mem_reads | `oltp_range_select` | 9.14ms | 8.82ms | 1.0× | 3.8% | PASS |
| mem_reads | `oltp_sum_range` | 8.23ms | 8.70ms | 1.1× | 3.1% | PASS |
| mem_reads | `oltp_order_range` | 2.19ms | 2.30ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 2.96ms | 3.17ms | 1.1× | 0.9% | PASS |
| mem_reads | `oltp_index_scan` | 3.08ms | 3.92ms | 1.3× | 1.8% | PASS |
| mem_reads | `select_random_points` | 8.61ms | 8.93ms | 1.0× | 2.2% | PASS |
| mem_reads | `select_random_ranges` | 2.65ms | 3.13ms | 1.2× | 1.8% | PASS |
| mem_reads | `covering_index_scan` | 3.27ms | 3.30ms | 1.0× | 1.8% | PASS |
| mem_reads | `groupby_scan` | 24.99ms | 27.44ms | 1.1× | 1.0% | PASS |
| mem_reads | `index_join` | 4.62ms | 6.59ms | 1.4× | 2.3% | PASS |
| mem_reads | `index_join_scan` | 2.88ms | 3.87ms | 1.3× | 3.4% | PASS |
| mem_reads | `types_table_scan` | 939.38ms | 957.05ms | 1.0× | 1.0% | PASS |
| mem_reads | `table_scan` | 1.09s | 1.04s | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_read_only` | 85.04ms | 90.91ms | 1.1× | 2.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 134.64ms | 206.68ms | 1.5× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 11.73ms | 21.85ms | 1.9× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 41.58ms | 79.61ms | 1.9× | 2.1% | PASS |
| mem_writes | `oltp_update_non_index` | 29.66ms | 49.58ms | 1.7× | 2.1% | PASS |
| mem_writes | `oltp_delete_insert` | 36.35ms | 61.06ms | 1.7× | 2.2% | PASS |
| mem_writes | `oltp_write_only` | 18.34ms | 39.14ms | 2.1× | 1.4% | PASS |
| mem_writes | `types_delete_insert` | 19.67ms | 30.45ms | 1.5× | 1.9% | PASS |
| mem_writes | `oltp_read_write` | 53.23ms | 87.75ms | 1.6× | 1.9% | PASS |
| file_reads | `oltp_point_select` | 86.94ms | 37.95ms | 0.4× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 16.24ms | 10.53ms | 0.6× | 1.1% | PASS |
| file_reads | `oltp_sum_range` | 14.87ms | 10.31ms | 0.7× | 1.2% | PASS |
| file_reads | `oltp_order_range` | 3.00ms | 2.52ms | 0.8× | 1.0% | PASS |
| file_reads | `oltp_distinct_range` | 3.75ms | 3.38ms | 0.9× | 0.9% | PASS |
| file_reads | `oltp_index_scan` | 10.25ms | 5.91ms | 0.6× | 0.8% | PASS |
| file_reads | `select_random_points` | 16.05ms | 10.83ms | 0.7× | 0.9% | PASS |
| file_reads | `select_random_ranges` | 9.62ms | 4.84ms | 0.5× | 0.9% | PASS |
| file_reads | `covering_index_scan` | 10.56ms | 5.26ms | 0.5× | 0.7% | PASS |
| file_reads | `groupby_scan` | 25.60ms | 27.52ms | 1.1× | 0.9% | PASS |
| file_reads | `index_join` | 8.47ms | 7.56ms | 0.9× | 1.1% | PASS |
| file_reads | `index_join_scan` | 3.52ms | 4.02ms | 1.1× | 1.3% | PASS |
| file_reads | `types_table_scan` | 851.90ms | 925.38ms | 1.1× | 0.7% | PASS |
| file_reads | `table_scan` | 976.64ms | 1.02s | 1.0× | 0.9% | PASS |
| file_reads | `oltp_read_only` | 178.75ms | 113.08ms | 0.6× | 1.0% | PASS |
| file_writes | `oltp_bulk_insert` | 169.80ms | 248.52ms | 1.5× | 2.2% | PASS |
| file_writes | `oltp_insert` | 19.64ms | 28.01ms | 1.4× | 4.5% | PASS |
| file_writes | `oltp_update_index` | 130.86ms | 127.99ms | 1.0× | 7.2% | PASS |
| file_writes | `oltp_update_non_index` | 100.68ms | 97.01ms | 1.0× | 7.4% | PASS |
| file_writes | `oltp_delete_insert` | 110.91ms | 107.63ms | 1.0× | 3.9% | PASS |
| file_writes | `oltp_write_only` | 90.40ms | 74.25ms | 0.8× | 16.0% | PASS |
| file_writes | `types_delete_insert` | 70.10ms | 49.73ms | 0.7× | 8.4% | PASS |
| file_writes | `oltp_read_write` | 120.28ms | 119.51ms | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_point_select` | 39.41ms | 37.99ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 11.27ms | 10.50ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_sum_range` | 10.03ms | 10.26ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_order_range` | 2.56ms | 2.51ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_distinct_range` | 3.29ms | 3.37ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_index_scan` | 5.57ms | 5.88ms | 1.1× | 0.8% | PASS |
| ac_reads | `select_random_points` | 11.00ms | 10.65ms | 1.0× | 1.0% | PASS |
| ac_reads | `select_random_ranges` | 4.90ms | 4.82ms | 1.0× | 0.8% | PASS |
| ac_reads | `covering_index_scan` | 5.89ms | 5.23ms | 0.9× | 0.7% | PASS |
| ac_reads | `groupby_scan` | 25.04ms | 27.49ms | 1.1× | 1.0% | PASS |
| ac_reads | `index_join` | 6.11ms | 7.58ms | 1.2× | 1.1% | PASS |
| ac_reads | `index_join_scan` | 3.11ms | 4.02ms | 1.3× | 1.4% | PASS |
| ac_reads | `types_table_scan` | 864.66ms | 930.36ms | 1.1× | 1.0% | PASS |
| ac_reads | `table_scan` | 983.79ms | 1.02s | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_read_only` | 111.79ms | 113.40ms | 1.0× | 1.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 17.77ms | 51.05ms | 2.9× | 13.1% | PASS |
| ac_writes | `oltp_insert_ac` | 19.33ms | 63.51ms | 3.3× | 23.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 21.20ms | 74.88ms | 3.5× | 13.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 17.02ms | 58.53ms | 3.4× | 8.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 19.64ms | 69.62ms | 3.5× | 14.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 19.25ms | 69.22ms | 3.6× | 15.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 17.74ms | 60.77ms | 3.4× | 23.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 25.53ms | 75.31ms | 2.9× | 12.5% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 36.35ms | 39.17ms | 1.1× | 3.0% | PASS |
| mem_reads | `oltp_range_select` | 17.72ms | 14.82ms | 0.8× | 2.5% | PASS |
| mem_reads | `oltp_sum_range` | 15.60ms | 14.27ms | 0.9× | 2.3% | PASS |
| mem_reads | `oltp_order_range` | 3.40ms | 3.31ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 4.29ms | 4.42ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.97ms | 6.23ms | 1.6× | 1.9% | PASS |
| mem_reads | `select_random_points` | 23.12ms | 21.50ms | 0.9× | 2.9% | PASS |
| mem_reads | `select_random_ranges` | 3.55ms | 5.34ms | 1.5× | 1.8% | PASS |
| mem_reads | `covering_index_scan` | 4.18ms | 4.72ms | 1.1× | 3.1% | PASS |
| mem_reads | `groupby_scan` | 35.35ms | 35.54ms | 1.0× | 0.7% | PASS |
| mem_reads | `index_join` | 10.81ms | 10.05ms | 0.9× | 3.6% | PASS |
| mem_reads | `index_join_scan` | 3.86ms | 5.68ms | 1.5× | 4.2% | PASS |
| mem_reads | `types_table_scan` | 1.14s | 1.22s | 1.1× | 0.7% | PASS |
| mem_reads | `table_scan` | 1.32s | 1.32s | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_read_only` | 145.15ms | 143.49ms | 1.0× | 1.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 234.64ms | 381.76ms | 1.6× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 17.59ms | 40.59ms | 2.3× | 0.8% | FAIL |
| mem_writes | `oltp_update_index` | 65.69ms | 153.59ms | 2.3× | 1.3% | FAIL |
| mem_writes | `oltp_update_non_index` | 49.15ms | 93.43ms | 1.9× | 2.3% | PASS |
| mem_writes | `oltp_delete_insert` | 54.15ms | 111.21ms | 2.1× | 1.1% | PASS |
| mem_writes | `oltp_write_only` | 27.91ms | 67.39ms | 2.4× | 1.7% | FAIL |
| mem_writes | `types_delete_insert` | 39.77ms | 60.94ms | 1.5× | 2.0% | PASS |
| mem_writes | `oltp_read_write` | 105.02ms | 156.61ms | 1.5× | 2.5% | PASS |
| file_reads | `oltp_point_select` | 106.66ms | 57.10ms | 0.5× | 1.6% | PASS |
| file_reads | `oltp_range_select` | 25.17ms | 16.78ms | 0.7× | 1.1% | PASS |
| file_reads | `oltp_sum_range` | 23.26ms | 16.29ms | 0.7× | 1.6% | PASS |
| file_reads | `oltp_order_range` | 4.35ms | 3.55ms | 0.8× | 1.7% | PASS |
| file_reads | `oltp_distinct_range` | 5.32ms | 4.69ms | 0.9× | 1.4% | PASS |
| file_reads | `oltp_index_scan` | 11.39ms | 8.40ms | 0.7× | 1.6% | PASS |
| file_reads | `select_random_points` | 31.99ms | 24.34ms | 0.8× | 2.8% | PASS |
| file_reads | `select_random_ranges` | 10.61ms | 7.24ms | 0.7× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 11.55ms | 6.77ms | 0.6× | 1.7% | PASS |
| file_reads | `groupby_scan` | 36.06ms | 35.63ms | 1.0× | 0.8% | PASS |
| file_reads | `index_join` | 15.24ms | 11.29ms | 0.7× | 2.8% | PASS |
| file_reads | `index_join_scan` | 4.84ms | 5.88ms | 1.2× | 2.6% | PASS |
| file_reads | `types_table_scan` | 1.08s | 1.21s | 1.1× | 2.2% | PASS |
| file_reads | `table_scan` | 1.30s | 1.32s | 1.0× | 2.9% | PASS |
| file_reads | `oltp_read_only` | 252.38ms | 171.04ms | 0.7× | 1.2% | PASS |
| file_writes | `oltp_bulk_insert` | 258.86ms | 396.73ms | 1.5× | 0.9% | PASS |
| file_writes | `oltp_insert` | 25.79ms | 48.24ms | 1.9× | 1.6% | PASS |
| file_writes | `oltp_update_index` | 135.18ms | 175.97ms | 1.3× | 9.4% | PASS |
| file_writes | `oltp_update_non_index` | 99.69ms | 110.17ms | 1.1× | 9.0% | PASS |
| file_writes | `oltp_delete_insert` | 96.86ms | 126.72ms | 1.3× | 1.5% | PASS |
| file_writes | `oltp_write_only` | 89.96ms | 80.63ms | 0.9× | 11.4% | PASS |
| file_writes | `types_delete_insert` | 73.83ms | 68.35ms | 0.9× | 2.1% | PASS |
| file_writes | `oltp_read_write` | 148.50ms | 164.76ms | 1.1× | 5.4% | PASS |
| ac_reads | `oltp_point_select` | 58.95ms | 56.85ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_range_select` | 20.32ms | 16.90ms | 0.8× | 2.1% | PASS |
| ac_reads | `oltp_sum_range` | 17.99ms | 16.33ms | 0.9× | 2.1% | PASS |
| ac_reads | `oltp_order_range` | 3.75ms | 3.55ms | 0.9× | 1.8% | PASS |
| ac_reads | `oltp_distinct_range` | 4.63ms | 4.67ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_index_scan` | 6.32ms | 8.19ms | 1.3× | 2.0% | PASS |
| ac_reads | `select_random_points` | 26.19ms | 24.38ms | 0.9× | 3.4% | PASS |
| ac_reads | `select_random_ranges` | 5.84ms | 7.20ms | 1.2× | 1.6% | PASS |
| ac_reads | `covering_index_scan` | 6.49ms | 6.52ms | 1.0× | 1.9% | PASS |
| ac_reads | `groupby_scan` | 35.08ms | 36.36ms | 1.0× | 0.8% | PASS |
| ac_reads | `index_join` | 12.17ms | 11.13ms | 0.9× | 3.0% | PASS |
| ac_reads | `index_join_scan` | 4.19ms | 6.14ms | 1.5× | 3.1% | PASS |
| ac_reads | `types_table_scan` | 1.05s | 1.20s | 1.1× | 0.6% | PASS |
| ac_reads | `table_scan` | 1.20s | 1.29s | 1.1× | 0.9% | PASS |
| ac_reads | `oltp_read_only` | 174.12ms | 168.41ms | 1.0× | 1.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.44ms | 56.76ms | 2.6× | 6.2% | PASS |
| ac_writes | `oltp_insert_ac` | 23.60ms | 68.78ms | 2.9× | 7.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.57ms | 81.33ms | 3.2× | 6.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.65ms | 66.84ms | 3.1× | 7.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.22ms | 74.27ms | 3.1× | 6.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 22.97ms | 72.33ms | 3.1× | 4.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.58ms | 65.17ms | 3.0× | 5.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.75ms | 79.06ms | 2.7× | 4.3% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 28.29ms | 28.79ms | 1.0× | 2.4% | PASS |
| mem_reads | `oltp_range_select` | 13.64ms | 11.15ms | 0.8× | 2.1% | PASS |
| mem_reads | `oltp_sum_range` | 12.49ms | 11.05ms | 0.9× | 2.2% | PASS |
| mem_reads | `oltp_order_range` | 2.81ms | 2.59ms | 0.9× | 1.9% | PASS |
| mem_reads | `oltp_distinct_range` | 3.73ms | 3.64ms | 1.0× | 1.7% | PASS |
| mem_reads | `oltp_index_scan` | 3.33ms | 4.93ms | 1.5× | 3.1% | PASS |
| mem_reads | `select_random_points` | 18.26ms | 17.45ms | 1.0× | 3.4% | PASS |
| mem_reads | `select_random_ranges` | 2.92ms | 4.47ms | 1.5× | 2.0% | PASS |
| mem_reads | `covering_index_scan` | 3.48ms | 3.77ms | 1.1× | 1.7% | PASS |
| mem_reads | `groupby_scan` | 30.56ms | 30.90ms | 1.0× | 2.0% | PASS |
| mem_reads | `index_join` | 8.88ms | 7.28ms | 0.8× | 3.0% | PASS |
| mem_reads | `index_join_scan` | 3.24ms | 5.29ms | 1.6× | 4.0% | PASS |
| mem_reads | `types_table_scan` | 882.56ms | 981.27ms | 1.1× | 1.3% | PASS |
| mem_reads | `table_scan` | 985.67ms | 1.05s | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_read_only` | 108.95ms | 105.77ms | 1.0× | 1.1% | PASS |
| mem_writes | `oltp_bulk_insert` | 184.56ms | 283.84ms | 1.5× | 1.3% | PASS |
| mem_writes | `oltp_insert` | 14.52ms | 31.62ms | 2.2× | 1.4% | PASS |
| mem_writes | `oltp_update_index` | 53.39ms | 115.20ms | 2.2× | 1.4% | PASS |
| mem_writes | `oltp_update_non_index` | 40.17ms | 68.25ms | 1.7× | 1.5% | PASS |
| mem_writes | `oltp_delete_insert` | 42.84ms | 84.83ms | 2.0× | 1.6% | PASS |
| mem_writes | `oltp_write_only` | 23.09ms | 51.29ms | 2.2× | 1.6% | PASS |
| mem_writes | `types_delete_insert` | 30.65ms | 42.79ms | 1.4× | 1.6% | PASS |
| mem_writes | `oltp_read_write` | 75.26ms | 111.78ms | 1.5× | 1.2% | PASS |
| file_reads | `oltp_point_select` | 98.16ms | 44.98ms | 0.5× | 1.8% | PASS |
| file_reads | `oltp_range_select` | 21.48ms | 12.76ms | 0.6× | 1.8% | PASS |
| file_reads | `oltp_sum_range` | 19.80ms | 12.44ms | 0.6× | 0.9% | PASS |
| file_reads | `oltp_order_range` | 3.64ms | 2.83ms | 0.8× | 1.7% | PASS |
| file_reads | `oltp_distinct_range` | 4.44ms | 3.67ms | 0.8× | 1.4% | PASS |
| file_reads | `oltp_index_scan` | 10.37ms | 6.72ms | 0.6× | 1.2% | PASS |
| file_reads | `select_random_points` | 24.82ms | 18.31ms | 0.7× | 1.7% | PASS |
| file_reads | `select_random_ranges` | 10.06ms | 6.19ms | 0.6× | 2.4% | PASS |
| file_reads | `covering_index_scan` | 10.89ms | 5.81ms | 0.5× | 2.2% | PASS |
| file_reads | `groupby_scan` | 30.40ms | 29.96ms | 1.0× | 1.9% | PASS |
| file_reads | `index_join` | 13.46ms | 9.09ms | 0.7× | 3.2% | PASS |
| file_reads | `index_join_scan` | 4.20ms | 5.21ms | 1.2× | 2.1% | PASS |
| file_reads | `types_table_scan` | 941.23ms | 1.03s | 1.1× | 1.5% | PASS |
| file_reads | `table_scan` | 1.02s | 1.08s | 1.1× | 1.5% | PASS |
| file_reads | `oltp_read_only` | 219.68ms | 133.69ms | 0.6× | 1.8% | PASS |
| file_writes | `oltp_bulk_insert` | 264.74ms | 376.52ms | 1.4× | 25.8% | PASS |
| file_writes | `oltp_insert` | 35.38ms | 61.84ms | 1.7× | 27.1% | PASS |
| file_writes | `oltp_update_index` | 166.98ms | 212.23ms | 1.3× | 16.4% | PASS |
| file_writes | `oltp_update_non_index` | 138.81ms | 129.02ms | 0.9× | 11.1% | PASS |
| file_writes | `oltp_delete_insert` | 167.06ms | 151.22ms | 0.9× | 8.2% | PASS |
| file_writes | `oltp_write_only` | 118.39ms | 106.72ms | 0.9× | 4.0% | PASS |
| file_writes | `types_delete_insert` | 123.46ms | 83.54ms | 0.7× | 10.3% | PASS |
| file_writes | `oltp_read_write` | 172.61ms | 166.45ms | 1.0× | 7.2% | PASS |
| ac_reads | `oltp_point_select` | 48.74ms | 44.32ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_range_select` | 16.42ms | 12.48ms | 0.8× | 1.2% | PASS |
| ac_reads | `oltp_sum_range` | 15.16ms | 12.35ms | 0.8× | 1.1% | PASS |
| ac_reads | `oltp_order_range` | 3.21ms | 2.80ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_distinct_range` | 3.94ms | 3.65ms | 0.9× | 0.6% | PASS |
| ac_reads | `oltp_index_scan` | 5.75ms | 6.65ms | 1.2× | 1.2% | PASS |
| ac_reads | `select_random_points` | 19.99ms | 17.85ms | 0.9× | 1.6% | PASS |
| ac_reads | `select_random_ranges` | 5.09ms | 6.00ms | 1.2× | 1.1% | PASS |
| ac_reads | `covering_index_scan` | 5.97ms | 5.63ms | 0.9× | 0.8% | PASS |
| ac_reads | `groupby_scan` | 28.68ms | 28.68ms | 1.0× | 0.8% | PASS |
| ac_reads | `index_join` | 10.89ms | 8.83ms | 0.8× | 1.2% | PASS |
| ac_reads | `index_join_scan` | 3.73ms | 5.13ms | 1.4× | 1.8% | PASS |
| ac_reads | `types_table_scan` | 876.10ms | 962.48ms | 1.1× | 0.8% | PASS |
| ac_reads | `table_scan` | 977.39ms | 1.05s | 1.1× | 0.8% | PASS |
| ac_reads | `oltp_read_only` | 138.90ms | 126.94ms | 0.9× | 1.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 41.87ms | 267.08ms | 6.4× | 79.2% | FAIL |
| ac_writes | `oltp_insert_ac` | 61.32ms | 64.59ms | 1.1× | 73.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 21.72ms | 75.83ms | 3.5× | 88.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 18.63ms | 57.34ms | 3.1× | 55.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 49.34ms | 67.66ms | 1.4× | 78.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 19.57ms | 64.59ms | 3.3× | 18.9% | PASS |
| ac_writes | `types_delete_insert_ac` | 18.44ms | 56.37ms | 3.1× | 14.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.06ms | 66.89ms | 2.6× | 29.4% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.66ms | 25.79ms | 1.2× | 0.5% | PASS |
| mem_reads | `oltp_range_select` | 14.13ms | 14.20ms | 1.0× | 0.9% | PASS |
| mem_reads | `oltp_sum_range` | 13.43ms | 13.57ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_order_range` | 2.66ms | 2.73ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 3.32ms | 3.41ms | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 3.21ms | 4.27ms | 1.3× | 1.3% | PASS |
| mem_reads | `select_random_points` | 19.81ms | 23.27ms | 1.2× | 0.8% | PASS |
| mem_reads | `select_random_ranges` | 5.14ms | 5.96ms | 1.2× | 1.2% | PASS |
| mem_reads | `covering_index_scan` | 2.58ms | 2.90ms | 1.1× | 1.5% | PASS |
| mem_reads | `groupby_scan` | 25.49ms | 27.80ms | 1.1× | 0.4% | PASS |
| mem_reads | `index_join` | 5.76ms | 7.85ms | 1.4× | 0.9% | PASS |
| mem_reads | `index_join_scan` | 2.94ms | 4.56ms | 1.6× | 1.4% | PASS |
| mem_reads | `types_table_scan` | 798.63ms | 862.34ms | 1.1× | 0.9% | PASS |
| mem_reads | `table_scan` | 916.09ms | 950.93ms | 1.0× | 1.7% | PASS |
| mem_reads | `oltp_read_only` | 104.54ms | 111.07ms | 1.1× | 1.5% | PASS |
| mem_writes | `oltp_bulk_insert` | 143.79ms | 202.80ms | 1.4× | 0.4% | PASS |
| mem_writes | `oltp_insert` | 12.07ms | 22.06ms | 1.8× | 0.6% | PASS |
| mem_writes | `oltp_update_index` | 47.45ms | 93.34ms | 2.0× | 1.5% | PASS |
| mem_writes | `oltp_update_non_index` | 33.38ms | 58.18ms | 1.7× | 0.6% | PASS |
| mem_writes | `oltp_delete_insert` | 33.82ms | 64.77ms | 1.9× | 0.8% | PASS |
| mem_writes | `oltp_write_only` | 18.32ms | 39.05ms | 2.1× | 0.7% | PASS |
| mem_writes | `types_delete_insert` | 20.71ms | 33.82ms | 1.6× | 0.8% | PASS |
| mem_writes | `oltp_read_write` | 63.82ms | 100.98ms | 1.6× | 1.1% | PASS |
| file_reads | `oltp_point_select` | 42.98ms | 30.13ms | 0.7× | 0.7% | PASS |
| file_reads | `oltp_range_select` | 15.64ms | 14.41ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_sum_range` | 15.02ms | 13.90ms | 0.9× | 1.1% | PASS |
| file_reads | `oltp_order_range` | 2.81ms | 2.75ms | 1.0× | 1.1% | PASS |
| file_reads | `oltp_distinct_range` | 3.44ms | 3.42ms | 1.0× | 1.1% | PASS |
| file_reads | `oltp_index_scan` | 5.40ms | 4.63ms | 0.9× | 1.2% | PASS |
| file_reads | `select_random_points` | 21.76ms | 23.61ms | 1.1× | 0.7% | PASS |
| file_reads | `select_random_ranges` | 7.30ms | 6.37ms | 0.9× | 0.6% | PASS |
| file_reads | `covering_index_scan` | 4.79ms | 3.29ms | 0.7× | 1.2% | PASS |
| file_reads | `groupby_scan` | 25.65ms | 27.97ms | 1.1× | 0.6% | PASS |
| file_reads | `index_join` | 7.02ms | 8.09ms | 1.2× | 1.7% | PASS |
| file_reads | `index_join_scan` | 3.22ms | 4.65ms | 1.4× | 1.3% | PASS |
| file_reads | `types_table_scan` | 811.44ms | 864.71ms | 1.1× | 1.2% | PASS |
| file_reads | `table_scan` | 941.50ms | 951.03ms | 1.0× | 4.6% | PASS |
| file_reads | `oltp_read_only` | 127.65ms | 116.42ms | 0.9× | 0.6% | PASS |
| file_writes | `oltp_bulk_insert` | 153.01ms | 211.69ms | 1.4× | 0.6% | PASS |
| file_writes | `oltp_insert` | 15.50ms | 26.44ms | 1.7× | 1.7% | PASS |
| file_writes | `oltp_update_index` | 59.56ms | 98.05ms | 1.6× | 1.9% | PASS |
| file_writes | `oltp_update_non_index` | 45.16ms | 66.34ms | 1.5× | 1.8% | PASS |
| file_writes | `oltp_delete_insert` | 46.18ms | 74.19ms | 1.6× | 1.3% | PASS |
| file_writes | `oltp_write_only` | 29.41ms | 47.06ms | 1.6× | 1.2% | PASS |
| file_writes | `types_delete_insert` | 29.18ms | 40.13ms | 1.4× | 2.1% | PASS |
| file_writes | `oltp_read_write` | 80.11ms | 113.54ms | 1.4× | 1.5% | PASS |
| ac_reads | `oltp_point_select` | 29.05ms | 30.87ms | 1.1× | 1.0% | PASS |
| ac_reads | `oltp_range_select` | 15.03ms | 14.73ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_sum_range` | 14.41ms | 14.14ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_order_range` | 2.80ms | 2.80ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_distinct_range` | 3.44ms | 3.49ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_index_scan` | 4.16ms | 4.85ms | 1.2× | 1.6% | PASS |
| ac_reads | `select_random_points` | 20.79ms | 24.27ms | 1.2× | 1.0% | PASS |
| ac_reads | `select_random_ranges` | 5.98ms | 6.58ms | 1.1× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 3.41ms | 3.45ms | 1.0× | 1.8% | PASS |
| ac_reads | `groupby_scan` | 25.58ms | 27.89ms | 1.1× | 0.4% | PASS |
| ac_reads | `index_join` | 6.36ms | 8.22ms | 1.3× | 1.3% | PASS |
| ac_reads | `index_join_scan` | 3.18ms | 4.69ms | 1.5× | 1.5% | PASS |
| ac_reads | `types_table_scan` | 811.22ms | 868.15ms | 1.1× | 0.7% | PASS |
| ac_reads | `table_scan` | 939.98ms | 950.90ms | 1.0× | 3.6% | PASS |
| ac_reads | `oltp_read_only` | 114.07ms | 118.32ms | 1.0× | 0.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.75ms | 28.16ms | 3.2× | 4.9% | PASS |
| ac_writes | `oltp_insert_ac` | 10.01ms | 38.06ms | 3.8× | 6.0% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.92ms | 44.42ms | 4.1× | 3.9% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.96ms | 32.86ms | 3.7× | 5.2% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.61ms | 38.14ms | 4.0× | 4.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.85ms | 38.42ms | 3.9× | 5.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.55ms | 33.32ms | 3.9× | 5.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.26ms | 43.55ms | 3.3× | 3.5% | PASS |

</details>

</details>

## Version-control latency

Wall time: 1m 22s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 56.07ms | 130.00ms | 43.1% | 0.4% | PASS |
| `status_dirty_many_tables` | 58.73ms | 130.00ms | 45.2% | 0.5% | PASS |
| `diff_regular_working_one_table` | 52.78ms | 120.00ms | 44.0% | 0.7% | PASS |
| `diff_regular_working_many_tables` | 60.91ms | 140.00ms | 43.5% | 0.6% | PASS |
| `diff_stat_working_many_tables` | 61.15ms | 140.00ms | 43.7% | 0.5% | PASS |
| `diff_schema_working_many_tables` | 61.69ms | 140.00ms | 44.1% | 0.6% | PASS |
| `branch_list_many_branches` | 12.67ms | 35.00ms | 36.2% | 1.1% | PASS |
| `branch_create_delete` | 14.25ms | 40.00ms | 35.6% | 0.9% | PASS |
| `checkout_branch_clean` | 37.22ms | 150.00ms | 24.8% | 2.5% | PASS |
| `merge_data_no_conflicts` | 16.61ms | 50.00ms | 33.2% | 1.1% | PASS |
| `merge_schema_no_conflicts` | 12.56ms | 35.00ms | 35.9% | 1.2% | PASS |
| `merge_data_conflicts` | 18.55ms | 180.00ms | 10.3% | 0.7% | PASS |
| `merge_data_conflicts_with_resolve` | 18.63ms | 180.00ms | 10.3% | 0.8% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
