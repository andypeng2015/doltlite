# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-17 17:32 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/50094938625)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.99s | 9.05s | 1.0× | 2.3% | **PASS** |
| Writes | 1.74s | 2.98s | 1.7× | 1.6% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 9.45s | 9.18s | 1.0× | 1.6% | **PASS** |
| Writes | 3.42s | 3.91s | 1.1× | 2.5% | **PASS** |
| Autocommit writes | 672.05ms | 1.95s | 2.9× | 6.1% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.81s | 1.92s | 1.1× | 1.1% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.70s | 2.83s | 1.0× | 2.1% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.47s | 2.41s | 1.0× | 1.8% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 2.01s | 1.88s | 0.9× | 2.8% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 266.77ms | 450.21ms | 1.7× | 0.9% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 593.28ms | 1.06s | 1.8× | 1.7% | **FAIL** |
| In-memory | Writes | blobpk | 8 | 55 | 469.10ms | 790.66ms | 1.7× | 2.2% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 410.09ms | 678.84ms | 1.7× | 1.8% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 1.87s | 1.94s | 1.0× | 1.3% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.97s | 2.89s | 1.0× | 1.9% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.45s | 2.35s | 1.0× | 0.9% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.14s | 1.99s | 0.9× | 1.9% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 350.50ms | 527.07ms | 1.5× | 1.2% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 924.34ms | 1.17s | 1.3× | 3.4% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.16s | 1.21s | 1.0× | 10.6% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 984.43ms | 1.00s | 1.0× | 2.1% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.82s | 1.94s | 1.1× | 1.2% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 2.81s | 2.90s | 1.0× | 1.8% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.17s | 2.28s | 1.1× | 0.8% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.81s | 1.88s | 1.0× | 2.4% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 73.34ms | 277.55ms | 3.8× | 4.5% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 199.99ms | 594.84ms | 3.0× | 6.1% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 213.65ms | 572.76ms | 2.7× | 22.0% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 185.06ms | 505.56ms | 2.7× | 4.8% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 15.13ms | 17.75ms | 1.2× | 1.0% | PASS |
| mem_reads | `oltp_range_select` | 7.26ms | 7.70ms | 1.1× | 2.4% | PASS |
| mem_reads | `oltp_sum_range` | 6.88ms | 7.50ms | 1.1× | 1.8% | PASS |
| mem_reads | `oltp_order_range` | 1.91ms | 2.00ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 2.55ms | 2.71ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 2.56ms | 3.30ms | 1.3× | 2.4% | PASS |
| mem_reads | `select_random_points` | 7.72ms | 8.45ms | 1.1× | 2.6% | PASS |
| mem_reads | `select_random_ranges` | 2.15ms | 2.50ms | 1.2× | 2.4% | PASS |
| mem_reads | `covering_index_scan` | 2.56ms | 2.59ms | 1.0× | 0.9% | PASS |
| mem_reads | `groupby_scan` | 21.97ms | 23.73ms | 1.1× | 0.7% | PASS |
| mem_reads | `index_join` | 4.08ms | 5.56ms | 1.4× | 0.9% | PASS |
| mem_reads | `index_join_scan` | 2.26ms | 3.52ms | 1.6× | 2.5% | PASS |
| mem_reads | `types_table_scan` | 777.68ms | 834.27ms | 1.1× | 0.4% | PASS |
| mem_reads | `table_scan` | 889.35ms | 924.20ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_read_only` | 68.73ms | 76.65ms | 1.1× | 0.4% | PASS |
| mem_writes | `oltp_bulk_insert` | 102.18ms | 157.34ms | 1.5× | 0.4% | PASS |
| mem_writes | `oltp_insert` | 9.35ms | 17.01ms | 1.8× | 0.5% | PASS |
| mem_writes | `oltp_update_index` | 34.30ms | 67.05ms | 2.0× | 0.8% | PASS |
| mem_writes | `oltp_update_non_index` | 21.66ms | 39.00ms | 1.8× | 1.6% | PASS |
| mem_writes | `oltp_delete_insert` | 28.59ms | 46.22ms | 1.6× | 1.5% | PASS |
| mem_writes | `oltp_write_only` | 13.94ms | 29.51ms | 2.1× | 2.1% | PASS |
| mem_writes | `types_delete_insert` | 15.35ms | 24.47ms | 1.6× | 0.8% | PASS |
| mem_writes | `oltp_read_write` | 41.40ms | 69.60ms | 1.7× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 36.40ms | 22.26ms | 0.6× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 9.49ms | 8.20ms | 0.9× | 1.5% | PASS |
| file_reads | `oltp_sum_range` | 9.11ms | 8.06ms | 0.9× | 1.2% | PASS |
| file_reads | `oltp_order_range` | 2.21ms | 2.12ms | 1.0× | 1.5% | PASS |
| file_reads | `oltp_distinct_range` | 2.83ms | 2.78ms | 1.0× | 1.3% | PASS |
| file_reads | `oltp_index_scan` | 4.85ms | 3.79ms | 0.8× | 1.9% | PASS |
| file_reads | `select_random_points` | 10.35ms | 9.01ms | 0.9× | 2.1% | PASS |
| file_reads | `select_random_ranges` | 4.27ms | 2.92ms | 0.7× | 2.2% | PASS |
| file_reads | `covering_index_scan` | 4.76ms | 3.07ms | 0.6× | 0.7% | PASS |
| file_reads | `groupby_scan` | 22.72ms | 23.86ms | 1.1× | 1.0% | PASS |
| file_reads | `index_join` | 5.10ms | 5.67ms | 1.1× | 1.3% | PASS |
| file_reads | `index_join_scan` | 2.33ms | 3.15ms | 1.4× | 5.3% | PASS |
| file_reads | `types_table_scan` | 774.70ms | 833.71ms | 1.1× | 0.3% | PASS |
| file_reads | `table_scan` | 884.17ms | 927.36ms | 1.0× | 0.6% | PASS |
| file_reads | `oltp_read_only` | 101.41ms | 84.83ms | 0.8× | 1.1% | PASS |
| file_writes | `oltp_bulk_insert` | 110.39ms | 167.59ms | 1.5× | 0.6% | PASS |
| file_writes | `oltp_insert` | 12.77ms | 19.74ms | 1.5× | 1.3% | PASS |
| file_writes | `oltp_update_index` | 49.06ms | 81.98ms | 1.7× | 0.9% | PASS |
| file_writes | `oltp_update_non_index` | 33.95ms | 51.03ms | 1.5× | 1.9% | PASS |
| file_writes | `oltp_delete_insert` | 41.75ms | 61.83ms | 1.5× | 1.2% | PASS |
| file_writes | `oltp_write_only` | 25.44ms | 38.41ms | 1.5× | 1.2% | PASS |
| file_writes | `types_delete_insert` | 23.40ms | 27.70ms | 1.2× | 1.6% | PASS |
| file_writes | `oltp_read_write` | 53.75ms | 78.77ms | 1.5× | 1.2% | PASS |
| ac_reads | `oltp_point_select` | 22.37ms | 22.75ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_range_select` | 8.55ms | 8.41ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_sum_range` | 7.84ms | 8.05ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_order_range` | 2.08ms | 2.13ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_distinct_range` | 2.71ms | 2.79ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_index_scan` | 3.51ms | 3.88ms | 1.1× | 1.3% | PASS |
| ac_reads | `select_random_points` | 9.34ms | 9.39ms | 1.0× | 1.6% | PASS |
| ac_reads | `select_random_ranges` | 3.08ms | 3.06ms | 1.0× | 1.7% | PASS |
| ac_reads | `covering_index_scan` | 3.34ms | 3.11ms | 0.9× | 1.1% | PASS |
| ac_reads | `groupby_scan` | 22.40ms | 23.73ms | 1.1× | 0.6% | PASS |
| ac_reads | `index_join` | 4.75ms | 5.99ms | 1.3× | 1.1% | PASS |
| ac_reads | `index_join_scan` | 2.62ms | 3.74ms | 1.4× | 2.0% | PASS |
| ac_reads | `types_table_scan` | 774.56ms | 833.04ms | 1.1× | 0.2% | PASS |
| ac_reads | `table_scan` | 880.43ms | 922.71ms | 1.0× | 0.6% | PASS |
| ac_reads | `oltp_read_only` | 76.79ms | 82.40ms | 1.1× | 0.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.23ms | 27.60ms | 3.4× | 5.4% | PASS |
| ac_writes | `oltp_insert_ac` | 9.21ms | 34.62ms | 3.8× | 4.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 9.64ms | 40.18ms | 4.2× | 3.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.19ms | 29.37ms | 3.6× | 4.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.03ms | 36.59ms | 4.1× | 4.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.09ms | 35.02ms | 3.9× | 4.3% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.20ms | 32.06ms | 3.9× | 7.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 11.75ms | 42.12ms | 3.6× | 4.9% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 35.09ms | 39.28ms | 1.1× | 2.6% | PASS |
| mem_reads | `oltp_range_select` | 17.56ms | 14.47ms | 0.8× | 2.3% | PASS |
| mem_reads | `oltp_sum_range` | 15.33ms | 14.04ms | 0.9× | 2.1% | PASS |
| mem_reads | `oltp_order_range` | 3.40ms | 3.28ms | 1.0× | 1.8% | PASS |
| mem_reads | `oltp_distinct_range` | 4.35ms | 4.39ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.99ms | 6.45ms | 1.6× | 2.0% | PASS |
| mem_reads | `select_random_points` | 22.47ms | 21.07ms | 0.9× | 3.6% | PASS |
| mem_reads | `select_random_ranges` | 3.50ms | 5.32ms | 1.5× | 1.6% | PASS |
| mem_reads | `covering_index_scan` | 4.18ms | 4.69ms | 1.1× | 2.3% | PASS |
| mem_reads | `groupby_scan` | 34.95ms | 34.98ms | 1.0× | 1.1% | PASS |
| mem_reads | `index_join` | 10.48ms | 9.50ms | 0.9× | 2.6% | PASS |
| mem_reads | `index_join_scan` | 3.86ms | 5.40ms | 1.4× | 2.6% | PASS |
| mem_reads | `types_table_scan` | 1.12s | 1.21s | 1.1× | 1.3% | PASS |
| mem_reads | `table_scan` | 1.28s | 1.32s | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_read_only` | 142.40ms | 142.51ms | 1.0× | 2.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 233.65ms | 377.70ms | 1.6× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 17.58ms | 40.36ms | 2.3× | 1.1% | PASS |
| mem_writes | `oltp_update_index` | 67.52ms | 154.87ms | 2.3× | 2.5% | PASS |
| mem_writes | `oltp_update_non_index` | 49.18ms | 93.31ms | 1.9× | 2.1% | PASS |
| mem_writes | `oltp_delete_insert` | 54.67ms | 112.39ms | 2.1× | 1.6% | PASS |
| mem_writes | `oltp_write_only` | 28.27ms | 67.72ms | 2.4× | 1.5% | FAIL |
| mem_writes | `types_delete_insert` | 39.30ms | 59.87ms | 1.5× | 2.4% | PASS |
| mem_writes | `oltp_read_write` | 103.10ms | 154.62ms | 1.5× | 1.7% | PASS |
| file_reads | `oltp_point_select` | 106.67ms | 57.38ms | 0.5× | 1.8% | PASS |
| file_reads | `oltp_range_select` | 25.59ms | 16.45ms | 0.6× | 1.6% | PASS |
| file_reads | `oltp_sum_range` | 23.55ms | 16.07ms | 0.7× | 2.2% | PASS |
| file_reads | `oltp_order_range` | 4.36ms | 3.54ms | 0.8× | 2.0% | PASS |
| file_reads | `oltp_distinct_range` | 5.32ms | 4.67ms | 0.9× | 1.4% | PASS |
| file_reads | `oltp_index_scan` | 11.42ms | 8.53ms | 0.7× | 2.0% | PASS |
| file_reads | `select_random_points` | 31.26ms | 23.88ms | 0.8× | 2.8% | PASS |
| file_reads | `select_random_ranges` | 10.55ms | 7.15ms | 0.7× | 1.1% | PASS |
| file_reads | `covering_index_scan` | 11.48ms | 6.68ms | 0.6× | 2.0% | PASS |
| file_reads | `groupby_scan` | 36.25ms | 35.37ms | 1.0× | 0.9% | PASS |
| file_reads | `index_join` | 15.56ms | 11.10ms | 0.7× | 2.8% | PASS |
| file_reads | `index_join_scan` | 4.80ms | 5.79ms | 1.2× | 2.6% | PASS |
| file_reads | `types_table_scan` | 1.13s | 1.21s | 1.1× | 1.2% | PASS |
| file_reads | `table_scan` | 1.30s | 1.32s | 1.0× | 1.7% | PASS |
| file_reads | `oltp_read_only` | 251.41ms | 170.84ms | 0.7× | 1.9% | PASS |
| file_writes | `oltp_bulk_insert` | 258.85ms | 393.46ms | 1.5× | 1.2% | PASS |
| file_writes | `oltp_insert` | 25.92ms | 48.14ms | 1.9× | 2.4% | PASS |
| file_writes | `oltp_update_index` | 121.36ms | 171.97ms | 1.4× | 11.4% | PASS |
| file_writes | `oltp_update_non_index` | 100.76ms | 109.50ms | 1.1× | 6.6% | PASS |
| file_writes | `oltp_delete_insert` | 98.48ms | 127.36ms | 1.3× | 1.6% | PASS |
| file_writes | `oltp_write_only` | 89.50ms | 80.45ms | 0.9× | 11.4% | PASS |
| file_writes | `types_delete_insert` | 74.73ms | 69.14ms | 0.9× | 2.7% | PASS |
| file_writes | `oltp_read_write` | 154.74ms | 166.90ms | 1.1× | 4.1% | PASS |
| ac_reads | `oltp_point_select` | 59.90ms | 57.64ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_range_select` | 20.97ms | 16.32ms | 0.8× | 2.1% | PASS |
| ac_reads | `oltp_sum_range` | 18.68ms | 16.04ms | 0.9× | 1.8% | PASS |
| ac_reads | `oltp_order_range` | 3.89ms | 3.56ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_distinct_range` | 4.90ms | 4.71ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_index_scan` | 6.77ms | 8.56ms | 1.3× | 2.6% | PASS |
| ac_reads | `select_random_points` | 26.47ms | 23.92ms | 0.9× | 2.8% | PASS |
| ac_reads | `select_random_ranges` | 5.95ms | 7.17ms | 1.2× | 0.9% | PASS |
| ac_reads | `covering_index_scan` | 6.93ms | 6.72ms | 1.0× | 1.7% | PASS |
| ac_reads | `groupby_scan` | 35.71ms | 35.42ms | 1.0× | 1.0% | PASS |
| ac_reads | `index_join` | 12.75ms | 11.15ms | 0.9× | 1.8% | PASS |
| ac_reads | `index_join_scan` | 4.37ms | 5.84ms | 1.3× | 2.7% | PASS |
| ac_reads | `types_table_scan` | 1.12s | 1.21s | 1.1× | 1.3% | PASS |
| ac_reads | `table_scan` | 1.30s | 1.32s | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_read_only` | 178.88ms | 170.93ms | 1.0× | 2.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.43ms | 59.54ms | 2.7× | 6.6% | PASS |
| ac_writes | `oltp_insert_ac` | 25.41ms | 70.90ms | 2.8× | 7.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.56ms | 85.43ms | 3.2× | 5.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.31ms | 73.34ms | 3.3× | 9.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.78ms | 76.84ms | 3.1× | 5.3% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.50ms | 76.49ms | 3.1× | 5.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.18ms | 69.77ms | 3.1× | 6.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.82ms | 82.53ms | 2.6× | 6.0% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 28.03ms | 28.41ms | 1.0× | 2.2% | PASS |
| mem_reads | `oltp_range_select` | 14.08ms | 10.81ms | 0.8× | 2.9% | PASS |
| mem_reads | `oltp_sum_range` | 12.22ms | 10.54ms | 0.9× | 1.7% | PASS |
| mem_reads | `oltp_order_range` | 2.79ms | 2.56ms | 0.9× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 3.58ms | 3.42ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.22ms | 4.80ms | 1.5× | 1.5% | PASS |
| mem_reads | `select_random_points` | 17.20ms | 16.25ms | 0.9× | 3.9% | PASS |
| mem_reads | `select_random_ranges` | 2.76ms | 4.20ms | 1.5× | 1.3% | PASS |
| mem_reads | `covering_index_scan` | 3.30ms | 3.72ms | 1.1× | 2.5% | PASS |
| mem_reads | `groupby_scan` | 28.56ms | 28.61ms | 1.0× | 1.0% | PASS |
| mem_reads | `index_join` | 8.81ms | 7.45ms | 0.8× | 4.1% | PASS |
| mem_reads | `index_join_scan` | 3.26ms | 4.78ms | 1.5× | 4.0% | PASS |
| mem_reads | `types_table_scan` | 1.03s | 1.03s | 1.0× | 2.7% | PASS |
| mem_reads | `table_scan` | 1.20s | 1.15s | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_read_only` | 117.03ms | 108.32ms | 0.9× | 1.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 178.92ms | 277.53ms | 1.6× | 1.1% | PASS |
| mem_writes | `oltp_insert` | 14.19ms | 31.01ms | 2.2× | 1.2% | PASS |
| mem_writes | `oltp_update_index` | 52.49ms | 115.84ms | 2.2× | 2.6% | PASS |
| mem_writes | `oltp_update_non_index` | 39.80ms | 67.18ms | 1.7× | 2.4% | PASS |
| mem_writes | `oltp_delete_insert` | 42.17ms | 83.71ms | 2.0× | 1.2% | PASS |
| mem_writes | `oltp_write_only` | 23.37ms | 51.92ms | 2.2× | 2.4% | PASS |
| mem_writes | `types_delete_insert` | 32.70ms | 44.66ms | 1.4× | 2.1% | PASS |
| mem_writes | `oltp_read_write` | 85.45ms | 118.82ms | 1.4× | 2.5% | PASS |
| file_reads | `oltp_point_select` | 96.88ms | 45.00ms | 0.5× | 1.2% | PASS |
| file_reads | `oltp_range_select` | 21.48ms | 12.65ms | 0.6× | 1.5% | PASS |
| file_reads | `oltp_sum_range` | 19.72ms | 12.31ms | 0.6× | 0.9% | PASS |
| file_reads | `oltp_order_range` | 3.62ms | 2.80ms | 0.8× | 0.8% | PASS |
| file_reads | `oltp_distinct_range` | 4.39ms | 3.65ms | 0.8× | 0.9% | PASS |
| file_reads | `oltp_index_scan` | 10.34ms | 6.62ms | 0.6× | 0.8% | PASS |
| file_reads | `select_random_points` | 25.42ms | 18.08ms | 0.7× | 1.9% | PASS |
| file_reads | `select_random_ranges` | 9.67ms | 5.93ms | 0.6× | 0.6% | PASS |
| file_reads | `covering_index_scan` | 10.61ms | 5.57ms | 0.5× | 0.8% | PASS |
| file_reads | `groupby_scan` | 29.13ms | 28.75ms | 1.0× | 0.7% | PASS |
| file_reads | `index_join` | 13.26ms | 8.88ms | 0.7× | 1.0% | PASS |
| file_reads | `index_join_scan` | 4.04ms | 4.95ms | 1.2× | 1.3% | PASS |
| file_reads | `types_table_scan` | 913.28ms | 978.03ms | 1.1× | 2.4% | PASS |
| file_reads | `table_scan` | 1.09s | 1.09s | 1.0× | 2.9% | PASS |
| file_reads | `oltp_read_only` | 205.52ms | 126.30ms | 0.6× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 256.07ms | 339.39ms | 1.3× | 7.0% | PASS |
| file_writes | `oltp_insert` | 28.21ms | 54.65ms | 1.9× | 25.2% | PASS |
| file_writes | `oltp_update_index` | 154.17ms | 199.47ms | 1.3× | 11.4% | PASS |
| file_writes | `oltp_update_non_index` | 136.98ms | 128.38ms | 0.9× | 4.3% | PASS |
| file_writes | `oltp_delete_insert` | 167.86ms | 147.22ms | 0.9× | 9.7% | PASS |
| file_writes | `oltp_write_only` | 111.21ms | 98.97ms | 0.9× | 13.9% | PASS |
| file_writes | `types_delete_insert` | 120.00ms | 83.58ms | 0.7× | 15.7% | PASS |
| file_writes | `oltp_read_write` | 187.28ms | 160.38ms | 0.9× | 8.6% | PASS |
| ac_reads | `oltp_point_select` | 50.34ms | 45.17ms | 0.9× | 1.4% | PASS |
| ac_reads | `oltp_range_select` | 16.25ms | 12.52ms | 0.8× | 1.5% | PASS |
| ac_reads | `oltp_sum_range` | 14.77ms | 12.17ms | 0.8× | 0.6% | PASS |
| ac_reads | `oltp_order_range` | 3.18ms | 2.80ms | 0.9× | 0.8% | PASS |
| ac_reads | `oltp_distinct_range` | 3.94ms | 3.66ms | 0.9× | 0.8% | PASS |
| ac_reads | `oltp_index_scan` | 5.75ms | 6.67ms | 1.2× | 1.1% | PASS |
| ac_reads | `select_random_points` | 19.68ms | 17.55ms | 0.9× | 1.2% | PASS |
| ac_reads | `select_random_ranges` | 5.05ms | 5.96ms | 1.2× | 0.8% | PASS |
| ac_reads | `covering_index_scan` | 5.94ms | 5.59ms | 0.9× | 0.7% | PASS |
| ac_reads | `groupby_scan` | 28.88ms | 28.85ms | 1.0× | 0.6% | PASS |
| ac_reads | `index_join` | 10.98ms | 8.91ms | 0.8× | 1.4% | PASS |
| ac_reads | `index_join_scan` | 3.65ms | 4.92ms | 1.3× | 1.4% | PASS |
| ac_reads | `types_table_scan` | 882.09ms | 962.98ms | 1.1× | 1.3% | PASS |
| ac_reads | `table_scan` | 979.33ms | 1.04s | 1.1× | 0.4% | PASS |
| ac_reads | `oltp_read_only` | 135.75ms | 125.50ms | 0.9× | 0.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 24.45ms | 54.23ms | 2.2× | 28.2% | PASS |
| ac_writes | `oltp_insert_ac` | 27.08ms | 66.61ms | 2.5× | 18.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 28.24ms | 75.22ms | 2.7× | 14.3% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.40ms | 61.84ms | 2.8× | 26.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 27.56ms | 81.92ms | 3.0× | 23.5% | PASS |
| ac_writes | `oltp_write_only_ac` | 30.20ms | 84.34ms | 2.8× | 49.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.10ms | 65.45ms | 3.1× | 20.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 32.61ms | 83.15ms | 2.5× | 18.7% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.50ms | 23.24ms | 1.1× | 2.6% | PASS |
| mem_reads | `oltp_range_select` | 11.64ms | 11.86ms | 1.0× | 3.7% | PASS |
| mem_reads | `oltp_sum_range` | 10.19ms | 11.30ms | 1.1× | 3.6% | PASS |
| mem_reads | `oltp_order_range` | 2.26ms | 2.28ms | 1.0× | 3.3% | PASS |
| mem_reads | `oltp_distinct_range` | 2.70ms | 2.78ms | 1.0× | 2.5% | PASS |
| mem_reads | `oltp_index_scan` | 2.96ms | 3.77ms | 1.3× | 2.8% | PASS |
| mem_reads | `select_random_points` | 16.41ms | 18.96ms | 1.2× | 2.8% | PASS |
| mem_reads | `select_random_ranges` | 4.31ms | 4.84ms | 1.1× | 3.1% | PASS |
| mem_reads | `covering_index_scan` | 2.24ms | 2.32ms | 1.0× | 2.6% | PASS |
| mem_reads | `groupby_scan` | 20.87ms | 21.76ms | 1.0× | 1.8% | PASS |
| mem_reads | `index_join` | 4.73ms | 5.93ms | 1.3× | 2.8% | PASS |
| mem_reads | `index_join_scan` | 2.92ms | 4.53ms | 1.6× | 5.3% | PASS |
| mem_reads | `types_table_scan` | 756.49ms | 770.44ms | 1.0× | 3.1% | PASS |
| mem_reads | `table_scan` | 1.04s | 889.19ms | 0.9× | 3.0% | PASS |
| mem_reads | `oltp_read_only` | 103.31ms | 104.73ms | 1.0× | 1.6% | PASS |
| mem_writes | `oltp_bulk_insert` | 157.81ms | 227.96ms | 1.4× | 1.4% | PASS |
| mem_writes | `oltp_insert` | 12.15ms | 23.80ms | 2.0× | 1.3% | PASS |
| mem_writes | `oltp_update_index` | 48.74ms | 96.49ms | 2.0× | 2.7% | PASS |
| mem_writes | `oltp_update_non_index` | 36.75ms | 59.66ms | 1.6× | 2.2% | PASS |
| mem_writes | `oltp_delete_insert` | 35.02ms | 70.66ms | 2.0× | 1.6% | PASS |
| mem_writes | `oltp_write_only` | 20.83ms | 47.59ms | 2.3× | 2.9% | PASS |
| mem_writes | `types_delete_insert` | 24.05ms | 40.38ms | 1.7× | 1.6% | PASS |
| mem_writes | `oltp_read_write` | 74.73ms | 112.30ms | 1.5× | 1.9% | PASS |
| file_reads | `oltp_point_select` | 81.72ms | 43.19ms | 0.5× | 1.8% | PASS |
| file_reads | `oltp_range_select` | 19.61ms | 14.83ms | 0.8× | 2.1% | PASS |
| file_reads | `oltp_sum_range` | 17.84ms | 14.15ms | 0.8× | 1.7% | PASS |
| file_reads | `oltp_order_range` | 3.18ms | 2.68ms | 0.8× | 1.8% | PASS |
| file_reads | `oltp_distinct_range` | 3.67ms | 3.14ms | 0.9× | 1.6% | PASS |
| file_reads | `oltp_index_scan` | 9.49ms | 6.25ms | 0.7× | 1.9% | PASS |
| file_reads | `select_random_points` | 26.25ms | 24.73ms | 0.9× | 2.7% | PASS |
| file_reads | `select_random_ranges` | 10.77ms | 7.11ms | 0.7× | 2.2% | PASS |
| file_reads | `covering_index_scan` | 8.94ms | 4.94ms | 0.6× | 1.9% | PASS |
| file_reads | `groupby_scan` | 23.96ms | 23.99ms | 1.0× | 1.5% | PASS |
| file_reads | `index_join` | 8.86ms | 8.68ms | 1.0× | 4.2% | PASS |
| file_reads | `index_join_scan` | 3.83ms | 4.93ms | 1.3× | 6.6% | PASS |
| file_reads | `types_table_scan` | 873.96ms | 834.86ms | 1.0× | 2.4% | PASS |
| file_reads | `table_scan` | 886.05ms | 885.18ms | 1.0× | 4.2% | PASS |
| file_reads | `oltp_read_only` | 166.72ms | 114.58ms | 0.7× | 1.4% | PASS |
| file_writes | `oltp_bulk_insert` | 203.65ms | 264.33ms | 1.3× | 1.9% | PASS |
| file_writes | `oltp_insert` | 28.06ms | 41.15ms | 1.5× | 3.4% | PASS |
| file_writes | `oltp_update_index` | 153.42ms | 146.81ms | 1.0× | 1.2% | PASS |
| file_writes | `oltp_update_non_index` | 130.55ms | 106.64ms | 0.8× | 1.4% | PASS |
| file_writes | `oltp_delete_insert` | 129.75ms | 122.43ms | 0.9× | 2.2% | PASS |
| file_writes | `oltp_write_only` | 99.72ms | 93.69ms | 0.9× | 2.1% | PASS |
| file_writes | `types_delete_insert` | 88.78ms | 71.34ms | 0.8× | 2.5% | PASS |
| file_writes | `oltp_read_write` | 150.50ms | 157.41ms | 1.0× | 3.4% | PASS |
| ac_reads | `oltp_point_select` | 40.15ms | 40.13ms | 1.0× | 2.4% | PASS |
| ac_reads | `oltp_range_select` | 14.13ms | 13.33ms | 0.9× | 2.8% | PASS |
| ac_reads | `oltp_sum_range` | 12.42ms | 12.83ms | 1.0× | 2.5% | PASS |
| ac_reads | `oltp_order_range` | 2.42ms | 2.43ms | 1.0× | 2.6% | PASS |
| ac_reads | `oltp_distinct_range` | 2.95ms | 2.90ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_index_scan` | 5.20ms | 5.67ms | 1.1× | 1.5% | PASS |
| ac_reads | `select_random_points` | 18.85ms | 21.13ms | 1.1× | 2.9% | PASS |
| ac_reads | `select_random_ranges` | 6.55ms | 6.67ms | 1.0× | 2.1% | PASS |
| ac_reads | `covering_index_scan` | 4.44ms | 4.27ms | 1.0× | 4.0% | PASS |
| ac_reads | `groupby_scan` | 21.96ms | 22.72ms | 1.0× | 1.3% | PASS |
| ac_reads | `index_join` | 6.13ms | 7.10ms | 1.2× | 2.7% | PASS |
| ac_reads | `index_join_scan` | 3.15ms | 4.51ms | 1.4× | 4.2% | PASS |
| ac_reads | `types_table_scan` | 729.62ms | 766.43ms | 1.1× | 0.8% | PASS |
| ac_reads | `table_scan` | 829.37ms | 853.57ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_read_only` | 111.80ms | 112.56ms | 1.0× | 1.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.82ms | 53.73ms | 2.5× | 6.5% | PASS |
| ac_writes | `oltp_insert_ac` | 23.16ms | 62.38ms | 2.7× | 3.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.01ms | 68.54ms | 2.9× | 7.3% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.92ms | 56.67ms | 2.7× | 4.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.66ms | 64.59ms | 2.9× | 4.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.33ms | 66.48ms | 2.8× | 5.1% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.32ms | 61.06ms | 2.9× | 7.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.85ms | 72.12ms | 2.6× | 2.8% | PASS |

</details>

</details>

## Version-control latency

Wall time: 1m 40s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 61.69ms | 130.00ms | 47.5% | 0.8% | PASS |
| `status_dirty_many_tables` | 63.78ms | 130.00ms | 49.1% | 1.0% | PASS |
| `diff_regular_working_one_table` | 57.50ms | 120.00ms | 47.9% | 0.8% | PASS |
| `diff_regular_working_many_tables` | 66.50ms | 140.00ms | 47.5% | 1.1% | PASS |
| `diff_stat_working_many_tables` | 66.13ms | 140.00ms | 47.2% | 1.0% | PASS |
| `diff_schema_working_many_tables` | 66.36ms | 140.00ms | 47.4% | 0.7% | PASS |
| `branch_list_many_branches` | 14.53ms | 35.00ms | 41.5% | 2.5% | PASS |
| `branch_create_delete` | 24.43ms | 40.00ms | 61.1% | 1.5% | PASS |
| `checkout_branch_clean` | 96.45ms | 150.00ms | 64.3% | 0.6% | PASS |
| `merge_data_no_conflicts` | 30.44ms | 50.00ms | 60.9% | 1.7% | PASS |
| `merge_schema_no_conflicts` | 15.86ms | 35.00ms | 45.3% | 1.3% | PASS |
| `merge_data_conflicts` | 20.68ms | 180.00ms | 11.5% | 1.2% | PASS |
| `merge_data_conflicts_with_resolve` | 20.96ms | 180.00ms | 11.6% | 1.3% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
