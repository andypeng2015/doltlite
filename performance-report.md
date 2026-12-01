# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-01 00:17 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261122.9.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/46530919302)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.66s | 9.09s | 1.0× | 1.9% | **PASS** |
| Writes | 1.75s | 2.97s | 1.7× | 1.7% | **PASS** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 9.74s | 9.39s | 1.0× | 1.6% | **PASS** |
| Writes | 4.03s | 4.31s | 1.1× | 4.3% | **FAIL** |
| Autocommit writes | 847.82ms | 2.57s | 3.0× | 8.1% | **FAIL** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 2.62s | 2.75s | 1.1× | 2.2% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.14s | 2.25s | 1.1× | 1.3% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.76s | 1.79s | 1.0× | 2.4% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 2.15s | 2.30s | 1.1× | 2.1% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 455.00ms | 798.63ms | 1.8× | 1.8% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 459.78ms | 792.07ms | 1.7× | 1.0% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 378.53ms | 641.37ms | 1.7× | 2.5% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 459.27ms | 739.53ms | 1.6× | 1.7% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 2.71s | 2.75s | 1.0× | 2.0% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.36s | 2.30s | 1.0× | 0.9% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.00s | 1.91s | 1.0× | 2.2% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.67s | 2.43s | 0.9× | 1.5% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 616.06ms | 849.18ms | 1.4× | 2.0% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.30s | 1.29s | 1.0× | 2.0% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 987.04ms | 1.01s | 1.0× | 4.6% | **FAIL** |
| File-backed | Writes | compositepk | 8 | 55 | 1.13s | 1.17s | 1.0× | 13.0% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 2.52s | 2.74s | 1.1× | 2.2% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 2.21s | 2.30s | 1.0× | 0.8% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.66s | 1.72s | 1.0× | 2.4% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 2.29s | 2.38s | 1.0× | 1.6% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 182.97ms | 577.36ms | 3.2× | 6.0% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 161.97ms | 504.14ms | 3.1× | 10.4% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 207.81ms | 465.77ms | 2.2× | 5.0% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 295.06ms | 1.02s | 3.5× | 60.9% | **FAIL** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.84ms | 31.13ms | 1.2× | 2.2% | PASS |
| mem_reads | `oltp_range_select` | 11.64ms | 11.97ms | 1.0× | 3.2% | PASS |
| mem_reads | `oltp_sum_range` | 10.05ms | 11.54ms | 1.1× | 2.9% | PASS |
| mem_reads | `oltp_order_range` | 2.76ms | 3.00ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 3.73ms | 4.12ms | 1.1× | 1.6% | PASS |
| mem_reads | `oltp_index_scan` | 3.91ms | 5.28ms | 1.4× | 2.5% | PASS |
| mem_reads | `select_random_points` | 10.11ms | 11.10ms | 1.1× | 4.2% | PASS |
| mem_reads | `select_random_ranges` | 3.17ms | 4.04ms | 1.3× | 2.2% | PASS |
| mem_reads | `covering_index_scan` | 4.30ms | 4.67ms | 1.1× | 2.5% | PASS |
| mem_reads | `groupby_scan` | 31.09ms | 33.96ms | 1.1× | 0.7% | PASS |
| mem_reads | `index_join` | 5.89ms | 8.46ms | 1.4× | 2.8% | PASS |
| mem_reads | `index_join_scan` | 3.34ms | 4.58ms | 1.4× | 2.2% | PASS |
| mem_reads | `types_table_scan` | 1.10s | 1.18s | 1.1× | 0.8% | PASS |
| mem_reads | `table_scan` | 1.29s | 1.30s | 1.0× | 0.6% | PASS |
| mem_reads | `oltp_read_only` | 118.69ms | 129.34ms | 1.1× | 1.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 175.12ms | 284.47ms | 1.6× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 15.75ms | 29.72ms | 1.9× | 1.9% | PASS |
| mem_writes | `oltp_update_index` | 55.20ms | 114.04ms | 2.1× | 2.7% | PASS |
| mem_writes | `oltp_update_non_index` | 36.94ms | 67.48ms | 1.8× | 1.3% | PASS |
| mem_writes | `oltp_delete_insert` | 47.09ms | 83.43ms | 1.8× | 1.7% | PASS |
| mem_writes | `oltp_write_only` | 23.26ms | 52.96ms | 2.3× | 1.9% | PASS |
| mem_writes | `types_delete_insert` | 25.48ms | 43.00ms | 1.7× | 1.8% | PASS |
| mem_writes | `oltp_read_write` | 76.16ms | 123.53ms | 1.6× | 2.0% | PASS |
| file_reads | `oltp_point_select` | 95.09ms | 48.76ms | 0.5× | 1.4% | PASS |
| file_reads | `oltp_range_select` | 18.79ms | 13.81ms | 0.7× | 2.7% | PASS |
| file_reads | `oltp_sum_range` | 17.26ms | 13.28ms | 0.8× | 3.0% | PASS |
| file_reads | `oltp_order_range` | 3.60ms | 3.30ms | 0.9× | 2.9% | PASS |
| file_reads | `oltp_distinct_range` | 4.71ms | 4.51ms | 1.0× | 2.2% | PASS |
| file_reads | `oltp_index_scan` | 11.09ms | 7.38ms | 0.7× | 1.9% | PASS |
| file_reads | `select_random_points` | 17.69ms | 12.99ms | 0.7× | 3.5% | PASS |
| file_reads | `select_random_ranges` | 10.12ms | 5.88ms | 0.6× | 1.8% | PASS |
| file_reads | `covering_index_scan` | 11.58ms | 6.38ms | 0.6× | 2.0% | PASS |
| file_reads | `groupby_scan` | 31.87ms | 34.15ms | 1.1× | 1.2% | PASS |
| file_reads | `index_join` | 9.98ms | 9.67ms | 1.0× | 2.1% | PASS |
| file_reads | `index_join_scan` | 4.36ms | 4.97ms | 1.1× | 2.8% | PASS |
| file_reads | `types_table_scan` | 1.06s | 1.17s | 1.1× | 1.2% | PASS |
| file_reads | `table_scan` | 1.21s | 1.27s | 1.1× | 1.7% | PASS |
| file_reads | `oltp_read_only` | 211.07ms | 148.71ms | 0.7× | 1.5% | PASS |
| file_writes | `oltp_bulk_insert` | 190.81ms | 286.68ms | 1.5× | 1.4% | PASS |
| file_writes | `oltp_insert` | 21.73ms | 32.10ms | 1.5× | 1.2% | PASS |
| file_writes | `oltp_update_index` | 80.29ms | 118.17ms | 1.5× | 1.6% | PASS |
| file_writes | `oltp_update_non_index` | 61.87ms | 79.61ms | 1.3× | 2.0% | PASS |
| file_writes | `oltp_delete_insert` | 70.86ms | 95.24ms | 1.3× | 2.4% | PASS |
| file_writes | `oltp_write_only` | 47.72ms | 61.45ms | 1.3× | 2.9% | PASS |
| file_writes | `types_delete_insert` | 42.70ms | 46.45ms | 1.1× | 1.9% | PASS |
| file_writes | `oltp_read_write` | 100.07ms | 129.48ms | 1.3× | 3.1% | PASS |
| ac_reads | `oltp_point_select` | 47.35ms | 48.20ms | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_range_select` | 14.56ms | 13.91ms | 1.0× | 2.7% | PASS |
| ac_reads | `oltp_sum_range` | 12.86ms | 13.44ms | 1.0× | 2.9% | PASS |
| ac_reads | `oltp_order_range` | 3.41ms | 3.40ms | 1.0× | 2.3% | PASS |
| ac_reads | `oltp_distinct_range` | 4.44ms | 4.57ms | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_index_scan` | 6.58ms | 7.42ms | 1.1× | 2.6% | PASS |
| ac_reads | `select_random_points` | 13.56ms | 12.99ms | 1.0× | 3.5% | PASS |
| ac_reads | `select_random_ranges` | 5.59ms | 5.88ms | 1.1× | 1.4% | PASS |
| ac_reads | `covering_index_scan` | 6.87ms | 6.38ms | 0.9× | 2.1% | PASS |
| ac_reads | `groupby_scan` | 31.45ms | 34.18ms | 1.1× | 1.1% | PASS |
| ac_reads | `index_join` | 7.55ms | 9.56ms | 1.3× | 3.0% | PASS |
| ac_reads | `index_join_scan` | 3.89ms | 5.01ms | 1.3× | 4.2% | PASS |
| ac_reads | `types_table_scan` | 1.04s | 1.16s | 1.1× | 0.6% | PASS |
| ac_reads | `table_scan` | 1.18s | 1.26s | 1.1× | 1.5% | PASS |
| ac_reads | `oltp_read_only` | 143.77ms | 149.94ms | 1.0× | 1.5% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.33ms | 57.77ms | 2.7× | 7.1% | PASS |
| ac_writes | `oltp_insert_ac` | 22.42ms | 71.65ms | 3.2× | 3.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.39ms | 84.42ms | 3.3× | 7.0% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.56ms | 65.75ms | 3.2× | 4.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.48ms | 76.45ms | 3.4× | 8.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.31ms | 75.11ms | 3.2× | 5.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.69ms | 65.42ms | 3.3× | 6.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.80ms | 80.80ms | 2.9× | 4.6% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.61ms | 28.95ms | 1.0× | 1.7% | PASS |
| mem_reads | `oltp_range_select` | 13.79ms | 11.27ms | 0.8× | 1.3% | PASS |
| mem_reads | `oltp_sum_range` | 12.53ms | 11.21ms | 0.9× | 1.2% | PASS |
| mem_reads | `oltp_order_range` | 2.83ms | 2.58ms | 0.9× | 1.5% | PASS |
| mem_reads | `oltp_distinct_range` | 3.60ms | 3.42ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 3.16ms | 4.74ms | 1.5× | 1.1% | PASS |
| mem_reads | `select_random_points` | 17.68ms | 16.90ms | 1.0× | 1.8% | PASS |
| mem_reads | `select_random_ranges` | 2.82ms | 4.29ms | 1.5× | 1.4% | PASS |
| mem_reads | `covering_index_scan` | 3.31ms | 3.60ms | 1.1× | 1.4% | PASS |
| mem_reads | `groupby_scan` | 28.62ms | 28.62ms | 1.0× | 0.7% | PASS |
| mem_reads | `index_join` | 8.92ms | 7.27ms | 0.8× | 1.6% | PASS |
| mem_reads | `index_join_scan` | 3.20ms | 5.10ms | 1.6× | 1.8% | PASS |
| mem_reads | `types_table_scan` | 887.62ms | 964.55ms | 1.1× | 0.6% | PASS |
| mem_reads | `table_scan` | 1.01s | 1.05s | 1.0× | 0.7% | PASS |
| mem_reads | `oltp_read_only` | 109.68ms | 104.76ms | 1.0× | 1.2% | PASS |
| mem_writes | `oltp_bulk_insert` | 178.71ms | 278.41ms | 1.6× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 13.66ms | 30.19ms | 2.2× | 0.6% | PASS |
| mem_writes | `oltp_update_index` | 53.02ms | 117.80ms | 2.2× | 1.1% | PASS |
| mem_writes | `oltp_update_non_index` | 39.97ms | 70.52ms | 1.8× | 1.2% | PASS |
| mem_writes | `oltp_delete_insert` | 44.25ms | 85.92ms | 1.9× | 1.2% | PASS |
| mem_writes | `oltp_write_only` | 22.90ms | 51.71ms | 2.3× | 1.0% | PASS |
| mem_writes | `types_delete_insert` | 31.35ms | 44.31ms | 1.4× | 1.4% | PASS |
| mem_writes | `oltp_read_write` | 75.92ms | 113.23ms | 1.5× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 97.17ms | 45.30ms | 0.5× | 0.7% | PASS |
| file_reads | `oltp_range_select` | 21.68ms | 12.69ms | 0.6× | 1.1% | PASS |
| file_reads | `oltp_sum_range` | 20.02ms | 12.73ms | 0.6× | 0.9% | PASS |
| file_reads | `oltp_order_range` | 3.73ms | 2.83ms | 0.8× | 0.9% | PASS |
| file_reads | `oltp_distinct_range` | 4.52ms | 3.67ms | 0.8× | 0.8% | PASS |
| file_reads | `oltp_index_scan` | 10.40ms | 6.85ms | 0.7× | 0.9% | PASS |
| file_reads | `select_random_points` | 25.48ms | 18.74ms | 0.7× | 1.6% | PASS |
| file_reads | `select_random_ranges` | 9.77ms | 6.06ms | 0.6× | 0.6% | PASS |
| file_reads | `covering_index_scan` | 10.57ms | 5.69ms | 0.5× | 0.8% | PASS |
| file_reads | `groupby_scan` | 29.60ms | 28.90ms | 1.0× | 0.5% | PASS |
| file_reads | `index_join` | 13.28ms | 9.04ms | 0.7× | 1.6% | PASS |
| file_reads | `index_join_scan` | 4.12ms | 5.09ms | 1.2× | 1.5% | PASS |
| file_reads | `types_table_scan` | 888.50ms | 965.12ms | 1.1× | 0.8% | PASS |
| file_reads | `table_scan` | 1.01s | 1.05s | 1.0× | 0.6% | PASS |
| file_reads | `oltp_read_only` | 210.34ms | 127.86ms | 0.6× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 265.23ms | 357.70ms | 1.3× | 2.9% | PASS |
| file_writes | `oltp_insert` | 29.80ms | 57.19ms | 1.9× | 5.0% | PASS |
| file_writes | `oltp_update_index` | 182.54ms | 206.69ms | 1.1× | 3.1% | PASS |
| file_writes | `oltp_update_non_index` | 155.10ms | 136.66ms | 0.9× | 0.9% | PASS |
| file_writes | `oltp_delete_insert` | 193.93ms | 157.73ms | 0.8× | 0.9% | PASS |
| file_writes | `oltp_write_only` | 130.37ms | 109.92ms | 0.8× | 0.7% | PASS |
| file_writes | `types_delete_insert` | 153.76ms | 88.81ms | 0.6× | 10.8% | PASS |
| file_writes | `oltp_read_write` | 185.19ms | 170.84ms | 0.9× | 1.0% | PASS |
| ac_reads | `oltp_point_select` | 49.29ms | 45.21ms | 0.9× | 0.7% | PASS |
| ac_reads | `oltp_range_select` | 16.99ms | 12.73ms | 0.7× | 1.1% | PASS |
| ac_reads | `oltp_sum_range` | 15.46ms | 12.76ms | 0.8× | 1.1% | PASS |
| ac_reads | `oltp_order_range` | 3.34ms | 2.83ms | 0.8× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 4.07ms | 3.67ms | 0.9× | 0.8% | PASS |
| ac_reads | `oltp_index_scan` | 5.76ms | 6.83ms | 1.2× | 0.7% | PASS |
| ac_reads | `select_random_points` | 20.90ms | 18.74ms | 0.9× | 1.0% | PASS |
| ac_reads | `select_random_ranges` | 5.12ms | 6.04ms | 1.2× | 0.7% | PASS |
| ac_reads | `covering_index_scan` | 5.87ms | 5.68ms | 1.0× | 0.8% | PASS |
| ac_reads | `groupby_scan` | 29.25ms | 28.90ms | 1.0× | 0.7% | PASS |
| ac_reads | `index_join` | 11.08ms | 9.03ms | 0.8× | 1.5% | PASS |
| ac_reads | `index_join_scan` | 3.71ms | 5.15ms | 1.4× | 2.1% | PASS |
| ac_reads | `types_table_scan` | 888.15ms | 965.54ms | 1.1× | 0.6% | PASS |
| ac_reads | `table_scan` | 1.01s | 1.05s | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_read_only` | 141.30ms | 128.16ms | 0.9× | 0.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 18.29ms | 48.76ms | 2.7× | 9.3% | PASS |
| ac_writes | `oltp_insert_ac` | 20.61ms | 64.45ms | 3.1× | 12.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 20.75ms | 70.58ms | 3.4× | 8.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 17.43ms | 57.75ms | 3.3× | 8.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 20.61ms | 65.27ms | 3.2× | 11.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 20.07ms | 66.53ms | 3.3× | 14.9% | PASS |
| ac_writes | `types_delete_insert_ac` | 18.77ms | 59.93ms | 3.2× | 11.7% | PASS |
| ac_writes | `oltp_read_write_ac` | 25.42ms | 70.86ms | 2.8× | 5.6% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.09ms | 23.62ms | 0.9× | 2.3% | PASS |
| mem_reads | `oltp_range_select` | 10.96ms | 8.73ms | 0.8× | 2.8% | PASS |
| mem_reads | `oltp_sum_range` | 10.00ms | 8.68ms | 0.9× | 2.4% | PASS |
| mem_reads | `oltp_order_range` | 2.16ms | 2.02ms | 0.9× | 2.3% | PASS |
| mem_reads | `oltp_distinct_range` | 2.64ms | 2.47ms | 0.9× | 1.3% | PASS |
| mem_reads | `oltp_index_scan` | 2.56ms | 4.34ms | 1.7× | 1.8% | PASS |
| mem_reads | `select_random_points` | 18.27ms | 15.55ms | 0.9× | 3.4% | PASS |
| mem_reads | `select_random_ranges` | 2.39ms | 3.50ms | 1.5× | 2.4% | PASS |
| mem_reads | `covering_index_scan` | 2.41ms | 3.33ms | 1.4× | 3.7% | PASS |
| mem_reads | `groupby_scan` | 22.56ms | 21.57ms | 1.0× | 1.0% | PASS |
| mem_reads | `index_join` | 9.25ms | 8.29ms | 0.9× | 4.3% | PASS |
| mem_reads | `index_join_scan` | 3.21ms | 5.61ms | 1.7× | 4.0% | PASS |
| mem_reads | `types_table_scan` | 724.57ms | 755.58ms | 1.0× | 2.9% | PASS |
| mem_reads | `table_scan` | 839.90ms | 848.28ms | 1.0× | 2.6% | PASS |
| mem_reads | `oltp_read_only` | 81.82ms | 74.34ms | 0.9× | 2.1% | PASS |
| mem_writes | `oltp_bulk_insert` | 133.86ms | 205.29ms | 1.5× | 1.2% | PASS |
| mem_writes | `oltp_insert` | 10.84ms | 24.63ms | 2.3× | 1.5% | PASS |
| mem_writes | `oltp_update_index` | 46.57ms | 102.79ms | 2.2× | 5.7% | PASS |
| mem_writes | `oltp_update_non_index` | 35.08ms | 57.58ms | 1.6× | 2.7% | PASS |
| mem_writes | `oltp_delete_insert` | 37.88ms | 75.80ms | 2.0× | 3.1% | PASS |
| mem_writes | `oltp_write_only` | 20.87ms | 46.98ms | 2.3× | 2.3% | PASS |
| mem_writes | `types_delete_insert` | 26.29ms | 36.70ms | 1.4× | 2.1% | PASS |
| mem_writes | `oltp_read_write` | 67.14ms | 91.61ms | 1.4× | 5.1% | PASS |
| file_reads | `oltp_point_select` | 80.85ms | 38.16ms | 0.5× | 1.6% | PASS |
| file_reads | `oltp_range_select` | 17.19ms | 10.20ms | 0.6× | 2.5% | PASS |
| file_reads | `oltp_sum_range` | 15.42ms | 9.63ms | 0.6× | 3.1% | PASS |
| file_reads | `oltp_order_range` | 2.72ms | 2.15ms | 0.8× | 2.2% | PASS |
| file_reads | `oltp_distinct_range` | 3.42ms | 2.77ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_index_scan` | 9.07ms | 6.10ms | 0.7× | 1.4% | PASS |
| file_reads | `select_random_points` | 23.76ms | 16.51ms | 0.7× | 2.8% | PASS |
| file_reads | `select_random_ranges` | 8.11ms | 5.14ms | 0.6× | 1.3% | PASS |
| file_reads | `covering_index_scan` | 8.02ms | 4.47ms | 0.6× | 1.2% | PASS |
| file_reads | `groupby_scan` | 21.66ms | 20.22ms | 0.9× | 1.1% | PASS |
| file_reads | `index_join` | 11.34ms | 7.36ms | 0.6× | 3.3% | PASS |
| file_reads | `index_join_scan` | 3.39ms | 4.44ms | 1.3× | 3.2% | PASS |
| file_reads | `types_table_scan` | 772.62ms | 819.97ms | 1.1× | 2.0% | PASS |
| file_reads | `table_scan` | 861.20ms | 866.69ms | 1.0× | 3.3% | PASS |
| file_reads | `oltp_read_only` | 156.43ms | 94.21ms | 0.6× | 3.1% | PASS |
| file_writes | `oltp_bulk_insert` | 190.06ms | 258.31ms | 1.4× | 4.7% | PASS |
| file_writes | `oltp_insert` | 19.02ms | 47.27ms | 2.5× | 3.1% | FAIL |
| file_writes | `oltp_update_index` | 140.17ms | 168.14ms | 1.2× | 4.1% | PASS |
| file_writes | `oltp_update_non_index` | 120.36ms | 108.28ms | 0.9× | 4.5% | PASS |
| file_writes | `oltp_delete_insert` | 150.15ms | 128.81ms | 0.9× | 7.0% | PASS |
| file_writes | `oltp_write_only` | 109.80ms | 88.55ms | 0.8× | 5.0% | PASS |
| file_writes | `types_delete_insert` | 106.76ms | 69.15ms | 0.6× | 5.7% | PASS |
| file_writes | `oltp_read_write` | 150.71ms | 137.77ms | 0.9× | 4.5% | PASS |
| ac_reads | `oltp_point_select` | 39.14ms | 35.43ms | 0.9× | 3.1% | PASS |
| ac_reads | `oltp_range_select` | 11.97ms | 9.61ms | 0.8× | 2.9% | PASS |
| ac_reads | `oltp_sum_range` | 11.88ms | 9.77ms | 0.8× | 2.4% | PASS |
| ac_reads | `oltp_order_range` | 2.43ms | 2.14ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_distinct_range` | 2.93ms | 2.61ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_index_scan` | 4.71ms | 5.59ms | 1.2× | 2.4% | PASS |
| ac_reads | `select_random_points` | 17.52ms | 14.50ms | 0.8× | 4.2% | PASS |
| ac_reads | `select_random_ranges` | 4.19ms | 4.86ms | 1.2× | 1.5% | PASS |
| ac_reads | `covering_index_scan` | 4.88ms | 4.71ms | 1.0× | 2.3% | PASS |
| ac_reads | `groupby_scan` | 21.65ms | 20.45ms | 0.9× | 1.3% | PASS |
| ac_reads | `index_join` | 9.88ms | 7.68ms | 0.8× | 4.2% | PASS |
| ac_reads | `index_join_scan` | 3.13ms | 4.54ms | 1.4× | 4.5% | PASS |
| ac_reads | `types_table_scan` | 666.47ms | 703.56ms | 1.1× | 0.9% | PASS |
| ac_reads | `table_scan` | 754.41ms | 796.59ms | 1.1× | 1.1% | PASS |
| ac_reads | `oltp_read_only` | 105.39ms | 93.56ms | 0.9× | 2.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 25.48ms | 47.28ms | 1.9× | 4.9% | PASS |
| ac_writes | `oltp_insert_ac` | 27.42ms | 58.77ms | 2.1× | 5.0% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.64ms | 66.57ms | 2.4× | 3.9% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 23.23ms | 54.71ms | 2.4× | 8.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 27.40ms | 61.13ms | 2.2× | 6.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 26.73ms | 61.63ms | 2.3× | 6.9% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.09ms | 51.97ms | 2.6× | 4.7% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.84ms | 63.70ms | 2.1× | 4.2% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.99ms | 29.95ms | 1.1× | 2.0% | PASS |
| mem_reads | `oltp_range_select` | 16.60ms | 16.35ms | 1.0× | 2.4% | PASS |
| mem_reads | `oltp_sum_range` | 13.47ms | 15.64ms | 1.2× | 2.7% | PASS |
| mem_reads | `oltp_order_range` | 2.94ms | 3.07ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 3.71ms | 3.95ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 3.60ms | 4.40ms | 1.2× | 2.1% | PASS |
| mem_reads | `select_random_points` | 20.06ms | 22.91ms | 1.1× | 2.3% | PASS |
| mem_reads | `select_random_ranges` | 5.92ms | 6.61ms | 1.1× | 1.5% | PASS |
| mem_reads | `covering_index_scan` | 3.32ms | 3.55ms | 1.1× | 2.4% | PASS |
| mem_reads | `groupby_scan` | 29.19ms | 32.55ms | 1.1× | 1.3% | PASS |
| mem_reads | `index_join` | 6.22ms | 7.93ms | 1.3× | 1.2% | PASS |
| mem_reads | `index_join_scan` | 3.27ms | 4.85ms | 1.5× | 2.4% | PASS |
| mem_reads | `types_table_scan` | 870.16ms | 967.35ms | 1.1× | 1.1% | PASS |
| mem_reads | `table_scan` | 1.02s | 1.05s | 1.0× | 2.7% | PASS |
| mem_reads | `oltp_read_only` | 119.76ms | 129.47ms | 1.1× | 2.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 184.94ms | 261.31ms | 1.4× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 14.53ms | 26.99ms | 1.9× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 52.96ms | 99.63ms | 1.9× | 1.6% | PASS |
| mem_writes | `oltp_update_non_index` | 41.21ms | 66.16ms | 1.6× | 1.9% | PASS |
| mem_writes | `oltp_delete_insert` | 40.64ms | 77.22ms | 1.9× | 1.6% | PASS |
| mem_writes | `oltp_write_only` | 21.93ms | 47.71ms | 2.2× | 2.3% | PASS |
| mem_writes | `types_delete_insert` | 26.74ms | 41.28ms | 1.5× | 2.3% | PASS |
| mem_writes | `oltp_read_write` | 76.32ms | 119.23ms | 1.6× | 1.8% | PASS |
| file_reads | `oltp_point_select` | 94.99ms | 46.62ms | 0.5× | 1.2% | PASS |
| file_reads | `oltp_range_select` | 23.50ms | 18.10ms | 0.8× | 1.8% | PASS |
| file_reads | `oltp_sum_range` | 21.23ms | 17.70ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_order_range` | 3.76ms | 3.32ms | 0.9× | 1.4% | PASS |
| file_reads | `oltp_distinct_range` | 4.59ms | 4.20ms | 0.9× | 1.0% | PASS |
| file_reads | `oltp_index_scan` | 10.99ms | 6.63ms | 0.6× | 1.5% | PASS |
| file_reads | `select_random_points` | 28.86ms | 25.45ms | 0.9× | 2.7% | PASS |
| file_reads | `select_random_ranges` | 13.13ms | 8.40ms | 0.6× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 10.67ms | 5.47ms | 0.5× | 1.4% | PASS |
| file_reads | `groupby_scan` | 30.53ms | 33.03ms | 1.1× | 0.9% | PASS |
| file_reads | `index_join` | 10.36ms | 9.61ms | 0.9× | 1.7% | PASS |
| file_reads | `index_join_scan` | 4.20ms | 5.05ms | 1.2× | 2.7% | PASS |
| file_reads | `types_table_scan` | 941.53ms | 998.75ms | 1.1× | 2.7% | PASS |
| file_reads | `table_scan` | 1.25s | 1.10s | 0.9× | 1.7% | PASS |
| file_reads | `oltp_read_only` | 219.21ms | 153.80ms | 0.7× | 1.8% | PASS |
| file_writes | `oltp_bulk_insert` | 252.71ms | 325.92ms | 1.3× | 16.4% | PASS |
| file_writes | `oltp_insert` | 37.46ms | 46.13ms | 1.2× | 18.6% | PASS |
| file_writes | `oltp_update_index` | 169.32ms | 171.29ms | 1.0× | 5.0% | PASS |
| file_writes | `oltp_update_non_index` | 153.65ms | 124.90ms | 0.8× | 20.7% | PASS |
| file_writes | `oltp_delete_insert` | 143.15ms | 139.84ms | 1.0× | 13.0% | PASS |
| file_writes | `oltp_write_only` | 112.27ms | 97.42ms | 0.9× | 12.5% | PASS |
| file_writes | `types_delete_insert` | 90.33ms | 82.90ms | 0.9× | 13.0% | PASS |
| file_writes | `oltp_read_write` | 167.84ms | 179.04ms | 1.1× | 11.9% | PASS |
| ac_reads | `oltp_point_select` | 49.03ms | 47.41ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_range_select` | 19.11ms | 18.31ms | 1.0× | 2.3% | PASS |
| ac_reads | `oltp_sum_range` | 16.77ms | 17.83ms | 1.1× | 1.7% | PASS |
| ac_reads | `oltp_order_range` | 3.38ms | 3.33ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 4.16ms | 4.22ms | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_index_scan` | 6.44ms | 6.75ms | 1.0× | 2.3% | PASS |
| ac_reads | `select_random_points` | 24.47ms | 26.09ms | 1.1× | 2.7% | PASS |
| ac_reads | `select_random_ranges` | 8.34ms | 8.40ms | 1.0× | 1.1% | PASS |
| ac_reads | `covering_index_scan` | 5.90ms | 5.44ms | 0.9× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 29.69ms | 32.89ms | 1.1× | 1.1% | PASS |
| ac_reads | `index_join` | 7.94ms | 9.64ms | 1.2× | 1.2% | PASS |
| ac_reads | `index_join_scan` | 3.70ms | 5.05ms | 1.4× | 2.6% | PASS |
| ac_reads | `types_table_scan` | 933.85ms | 988.47ms | 1.1× | 2.3% | PASS |
| ac_reads | `table_scan` | 1.02s | 1.05s | 1.0× | 2.6% | PASS |
| ac_reads | `oltp_read_only` | 150.78ms | 154.97ms | 1.0× | 1.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 62.56ms | 157.02ms | 2.5× | 78.0% | PASS |
| ac_writes | `oltp_insert_ac` | 26.80ms | 92.21ms | 3.4× | 61.0% | PASS |
| ac_writes | `oltp_update_index_ac` | 62.34ms | 187.51ms | 3.0× | 70.8% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 27.27ms | 180.65ms | 6.6× | 60.8% | FAIL |
| ac_writes | `oltp_delete_insert_ac` | 33.42ms | 138.82ms | 4.2× | 68.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 26.86ms | 88.19ms | 3.3× | 54.5% | PASS |
| ac_writes | `types_delete_insert_ac` | 25.45ms | 81.22ms | 3.2× | 41.1% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.36ms | 95.13ms | 3.1× | 27.0% | PASS |

</details>

</details>

## Version-control latency

Wall time: 1m 26s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 54.98ms | 130.00ms | 42.3% | 1.3% | PASS |
| `status_dirty_many_tables` | 57.92ms | 130.00ms | 44.6% | 1.7% | PASS |
| `diff_regular_working_one_table` | 53.89ms | 120.00ms | 44.9% | 2.2% | PASS |
| `diff_regular_working_many_tables` | 62.05ms | 140.00ms | 44.3% | 2.0% | PASS |
| `diff_stat_working_many_tables` | 59.70ms | 140.00ms | 42.6% | 1.5% | PASS |
| `diff_schema_working_many_tables` | 59.59ms | 140.00ms | 42.6% | 1.0% | PASS |
| `branch_list_many_branches` | 12.93ms | 35.00ms | 37.0% | 1.2% | PASS |
| `branch_create_delete` | 14.98ms | 40.00ms | 37.4% | 1.8% | PASS |
| `checkout_branch_clean` | 82.27ms | 150.00ms | 54.8% | 1.1% | PASS |
| `merge_data_no_conflicts` | 26.18ms | 50.00ms | 52.4% | 1.7% | PASS |
| `merge_schema_no_conflicts` | 12.80ms | 35.00ms | 36.6% | 2.7% | PASS |
| `merge_data_conflicts` | 18.78ms | 180.00ms | 10.4% | 2.2% | PASS |
| `merge_data_conflicts_with_resolve` | 18.52ms | 180.00ms | 10.3% | 1.8% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
