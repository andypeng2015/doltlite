# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-05 19:51 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/47552915961)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 9.12s | 9.98s | 1.1× | 1.6% | **PASS** |
| Writes | 1.84s | 3.18s | 1.7× | 1.2% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 9.85s | 10.16s | 1.0× | 1.3% | **PASS** |
| Writes | 3.57s | 4.20s | 1.2× | 2.0% | **PASS** |
| Autocommit writes | 761.09ms | 2.28s | 3.0× | 6.4% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 2.39s | 2.66s | 1.1× | 1.5% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.53s | 2.78s | 1.1× | 1.4% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.03s | 2.22s | 1.1× | 1.9% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 2.17s | 2.32s | 1.1× | 1.8% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 426.65ms | 750.16ms | 1.8× | 1.2% | **FAIL** |
| In-memory | Writes | textpk | 8 | 55 | 572.07ms | 1.03s | 1.8× | 1.1% | **FAIL** |
| In-memory | Writes | blobpk | 8 | 55 | 390.51ms | 672.47ms | 1.7× | 1.5% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 452.28ms | 730.70ms | 1.6× | 1.0% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 2.62s | 2.72s | 1.0× | 1.7% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.76s | 2.85s | 1.0× | 1.4% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.13s | 2.24s | 1.1× | 2.0% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.35s | 2.35s | 1.0× | 1.0% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 586.29ms | 821.33ms | 1.4× | 1.6% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 899.24ms | 1.15s | 1.3× | 2.7% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.05s | 1.12s | 1.1× | 2.2% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.04s | 1.11s | 1.1× | 3.1% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 2.47s | 2.72s | 1.1× | 1.5% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 2.61s | 2.85s | 1.1× | 1.7% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.07s | 2.23s | 1.1× | 2.1% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 2.19s | 2.34s | 1.1× | 0.9% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 185.31ms | 578.89ms | 3.1× | 6.4% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 189.02ms | 568.38ms | 3.0× | 5.2% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 230.44ms | 636.89ms | 2.8× | 5.9% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 156.31ms | 497.24ms | 3.2× | 11.5% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 23.91ms | 29.68ms | 1.2× | 2.0% | PASS |
| mem_reads | `oltp_range_select` | 10.97ms | 11.52ms | 1.0× | 1.6% | PASS |
| mem_reads | `oltp_sum_range` | 9.25ms | 11.16ms | 1.2× | 1.6% | PASS |
| mem_reads | `oltp_order_range` | 2.67ms | 2.93ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 3.61ms | 4.06ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_index_scan` | 3.78ms | 5.18ms | 1.4× | 1.7% | PASS |
| mem_reads | `select_random_points` | 9.51ms | 10.74ms | 1.1× | 2.1% | PASS |
| mem_reads | `select_random_ranges` | 2.92ms | 3.92ms | 1.3× | 1.5% | PASS |
| mem_reads | `covering_index_scan` | 4.16ms | 4.19ms | 1.0× | 1.6% | PASS |
| mem_reads | `groupby_scan` | 30.36ms | 33.79ms | 1.1× | 0.7% | PASS |
| mem_reads | `index_join` | 5.75ms | 7.86ms | 1.4× | 1.1% | PASS |
| mem_reads | `index_join_scan` | 3.21ms | 4.41ms | 1.4× | 2.4% | PASS |
| mem_reads | `types_table_scan` | 1.03s | 1.16s | 1.1× | 0.5% | PASS |
| mem_reads | `table_scan` | 1.15s | 1.25s | 1.1× | 0.4% | PASS |
| mem_reads | `oltp_read_only` | 104.26ms | 121.16ms | 1.2× | 1.1% | PASS |
| mem_writes | `oltp_bulk_insert` | 175.21ms | 276.11ms | 1.6× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 14.80ms | 28.32ms | 1.9× | 0.6% | PASS |
| mem_writes | `oltp_update_index` | 48.61ms | 99.20ms | 2.0× | 1.1% | PASS |
| mem_writes | `oltp_update_non_index` | 33.47ms | 63.18ms | 1.9× | 1.9% | PASS |
| mem_writes | `oltp_delete_insert` | 42.85ms | 76.85ms | 1.8× | 1.3% | PASS |
| mem_writes | `oltp_write_only` | 21.10ms | 49.55ms | 2.3× | 1.2% | FAIL |
| mem_writes | `types_delete_insert` | 23.88ms | 40.85ms | 1.7× | 1.3% | PASS |
| mem_writes | `oltp_read_write` | 66.73ms | 116.10ms | 1.7× | 1.3% | PASS |
| file_reads | `oltp_point_select` | 92.37ms | 47.60ms | 0.5× | 1.2% | PASS |
| file_reads | `oltp_range_select` | 17.93ms | 13.55ms | 0.8× | 1.7% | PASS |
| file_reads | `oltp_sum_range` | 16.69ms | 13.31ms | 0.8× | 1.9% | PASS |
| file_reads | `oltp_order_range` | 3.51ms | 3.20ms | 0.9× | 2.7% | PASS |
| file_reads | `oltp_distinct_range` | 4.47ms | 4.34ms | 1.0× | 1.7% | PASS |
| file_reads | `oltp_index_scan` | 10.89ms | 7.34ms | 0.7× | 2.0% | PASS |
| file_reads | `select_random_points` | 17.12ms | 12.71ms | 0.7× | 2.0% | PASS |
| file_reads | `select_random_ranges` | 9.89ms | 5.75ms | 0.6× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 11.18ms | 6.28ms | 0.6× | 1.9% | PASS |
| file_reads | `groupby_scan` | 31.33ms | 34.17ms | 1.1× | 0.7% | PASS |
| file_reads | `index_join` | 9.78ms | 9.53ms | 1.0× | 1.6% | PASS |
| file_reads | `index_join_scan` | 4.17ms | 4.83ms | 1.2× | 2.1% | PASS |
| file_reads | `types_table_scan` | 1.03s | 1.16s | 1.1× | 0.5% | PASS |
| file_reads | `table_scan` | 1.15s | 1.25s | 1.1× | 0.6% | PASS |
| file_reads | `oltp_read_only` | 206.11ms | 147.76ms | 0.7× | 0.7% | PASS |
| file_writes | `oltp_bulk_insert` | 188.17ms | 284.76ms | 1.5× | 0.8% | PASS |
| file_writes | `oltp_insert` | 21.66ms | 31.81ms | 1.5× | 2.0% | PASS |
| file_writes | `oltp_update_index` | 76.07ms | 113.24ms | 1.5× | 1.5% | PASS |
| file_writes | `oltp_update_non_index` | 57.58ms | 75.98ms | 1.3× | 1.4% | PASS |
| file_writes | `oltp_delete_insert` | 66.31ms | 89.73ms | 1.4× | 1.7% | PASS |
| file_writes | `oltp_write_only` | 44.61ms | 57.77ms | 1.3× | 1.9% | PASS |
| file_writes | `types_delete_insert` | 39.86ms | 43.93ms | 1.1× | 1.9% | PASS |
| file_writes | `oltp_read_write` | 92.03ms | 124.11ms | 1.3× | 1.4% | PASS |
| ac_reads | `oltp_point_select` | 45.95ms | 47.68ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_range_select` | 13.71ms | 13.54ms | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_sum_range` | 11.98ms | 13.23ms | 1.1× | 1.2% | PASS |
| ac_reads | `oltp_order_range` | 3.11ms | 3.21ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_distinct_range` | 4.05ms | 4.35ms | 1.1× | 1.4% | PASS |
| ac_reads | `oltp_index_scan` | 6.45ms | 7.46ms | 1.2× | 2.0% | PASS |
| ac_reads | `select_random_points` | 12.54ms | 12.83ms | 1.0× | 2.2% | PASS |
| ac_reads | `select_random_ranges` | 5.31ms | 5.79ms | 1.1× | 1.5% | PASS |
| ac_reads | `covering_index_scan` | 6.61ms | 6.28ms | 1.0× | 1.7% | PASS |
| ac_reads | `groupby_scan` | 30.83ms | 34.17ms | 1.1× | 0.9% | PASS |
| ac_reads | `index_join` | 7.27ms | 9.54ms | 1.3× | 2.1% | PASS |
| ac_reads | `index_join_scan` | 3.64ms | 4.85ms | 1.3× | 2.0% | PASS |
| ac_reads | `types_table_scan` | 1.03s | 1.16s | 1.1× | 0.4% | PASS |
| ac_reads | `table_scan` | 1.15s | 1.25s | 1.1× | 0.4% | PASS |
| ac_reads | `oltp_read_only` | 138.25ms | 148.27ms | 1.1× | 1.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.04ms | 59.32ms | 2.8× | 8.4% | PASS |
| ac_writes | `oltp_insert_ac` | 23.34ms | 72.56ms | 3.1× | 6.0% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.63ms | 84.28ms | 3.4× | 5.9% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.56ms | 64.87ms | 3.0× | 6.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.53ms | 74.79ms | 3.3× | 5.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 22.75ms | 73.21ms | 3.2× | 7.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.80ms | 68.52ms | 3.3× | 6.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 28.65ms | 81.34ms | 2.8× | 5.4% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 33.73ms | 38.27ms | 1.1× | 1.7% | PASS |
| mem_reads | `oltp_range_select` | 15.96ms | 14.27ms | 0.9× | 1.5% | PASS |
| mem_reads | `oltp_sum_range` | 14.28ms | 13.64ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_order_range` | 3.24ms | 3.25ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 4.21ms | 4.36ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 3.88ms | 6.06ms | 1.6× | 1.1% | PASS |
| mem_reads | `select_random_points` | 20.53ms | 20.43ms | 1.0× | 1.8% | PASS |
| mem_reads | `select_random_ranges` | 3.35ms | 5.26ms | 1.6× | 1.8% | PASS |
| mem_reads | `covering_index_scan` | 4.18ms | 4.43ms | 1.1× | 1.5% | PASS |
| mem_reads | `groupby_scan` | 34.18ms | 34.74ms | 1.0× | 0.9% | PASS |
| mem_reads | `index_join` | 10.01ms | 8.87ms | 0.9× | 1.8% | PASS |
| mem_reads | `index_join_scan` | 3.70ms | 5.38ms | 1.5× | 2.3% | PASS |
| mem_reads | `types_table_scan` | 1.06s | 1.19s | 1.1× | 0.7% | PASS |
| mem_reads | `table_scan` | 1.19s | 1.29s | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_read_only` | 134.76ms | 139.01ms | 1.0× | 1.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 234.67ms | 373.91ms | 1.6× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 17.44ms | 39.64ms | 2.3× | 1.1% | PASS |
| mem_writes | `oltp_update_index` | 62.91ms | 146.52ms | 2.3× | 0.8% | FAIL |
| mem_writes | `oltp_update_non_index` | 46.07ms | 90.33ms | 2.0× | 1.4% | PASS |
| mem_writes | `oltp_delete_insert` | 52.25ms | 107.97ms | 2.1× | 0.9% | PASS |
| mem_writes | `oltp_write_only` | 26.87ms | 65.17ms | 2.4× | 1.5% | FAIL |
| mem_writes | `types_delete_insert` | 37.02ms | 57.69ms | 1.6× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 94.84ms | 149.31ms | 1.6× | 1.7% | PASS |
| file_reads | `oltp_point_select` | 104.16ms | 56.98ms | 0.5× | 1.2% | PASS |
| file_reads | `oltp_range_select` | 23.96ms | 16.45ms | 0.7× | 2.0% | PASS |
| file_reads | `oltp_sum_range` | 22.77ms | 16.04ms | 0.7× | 2.4% | PASS |
| file_reads | `oltp_order_range` | 4.29ms | 3.54ms | 0.8× | 1.5% | PASS |
| file_reads | `oltp_distinct_range` | 5.26ms | 4.68ms | 0.9× | 1.4% | PASS |
| file_reads | `oltp_index_scan` | 11.29ms | 8.39ms | 0.7× | 1.8% | PASS |
| file_reads | `select_random_points` | 30.17ms | 23.97ms | 0.8× | 2.4% | PASS |
| file_reads | `select_random_ranges` | 10.51ms | 7.19ms | 0.7× | 1.0% | PASS |
| file_reads | `covering_index_scan` | 11.44ms | 6.74ms | 0.6× | 1.1% | PASS |
| file_reads | `groupby_scan` | 35.46ms | 35.21ms | 1.0× | 0.9% | PASS |
| file_reads | `index_join` | 14.95ms | 11.06ms | 0.7× | 1.4% | PASS |
| file_reads | `index_join_scan` | 4.81ms | 5.88ms | 1.2× | 1.6% | PASS |
| file_reads | `types_table_scan` | 1.05s | 1.20s | 1.1× | 0.7% | PASS |
| file_reads | `table_scan` | 1.19s | 1.29s | 1.1× | 0.9% | PASS |
| file_reads | `oltp_read_only` | 238.71ms | 166.41ms | 0.7× | 1.1% | PASS |
| file_writes | `oltp_bulk_insert` | 258.25ms | 390.00ms | 1.5× | 1.1% | PASS |
| file_writes | `oltp_insert` | 25.15ms | 47.38ms | 1.9× | 1.5% | PASS |
| file_writes | `oltp_update_index` | 109.04ms | 169.19ms | 1.6× | 4.9% | PASS |
| file_writes | `oltp_update_non_index` | 108.44ms | 107.47ms | 1.0× | 10.3% | PASS |
| file_writes | `oltp_delete_insert` | 94.47ms | 125.28ms | 1.3× | 1.5% | PASS |
| file_writes | `oltp_write_only` | 81.70ms | 79.20ms | 1.0× | 14.6% | PASS |
| file_writes | `types_delete_insert` | 70.44ms | 66.48ms | 0.9× | 1.3% | PASS |
| file_writes | `oltp_read_write` | 151.74ms | 163.09ms | 1.1× | 3.9% | PASS |
| ac_reads | `oltp_point_select` | 57.35ms | 57.13ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_range_select` | 19.06ms | 16.52ms | 0.9× | 2.0% | PASS |
| ac_reads | `oltp_sum_range` | 17.63ms | 16.02ms | 0.9× | 1.7% | PASS |
| ac_reads | `oltp_order_range` | 3.74ms | 3.54ms | 0.9× | 1.9% | PASS |
| ac_reads | `oltp_distinct_range` | 4.70ms | 4.67ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_index_scan` | 6.49ms | 8.40ms | 1.3× | 1.9% | PASS |
| ac_reads | `select_random_points` | 24.68ms | 23.91ms | 1.0× | 3.3% | PASS |
| ac_reads | `select_random_ranges` | 5.80ms | 7.21ms | 1.2× | 1.6% | PASS |
| ac_reads | `covering_index_scan` | 6.64ms | 6.75ms | 1.0× | 2.0% | PASS |
| ac_reads | `groupby_scan` | 35.02ms | 35.23ms | 1.0× | 0.9% | PASS |
| ac_reads | `index_join` | 12.09ms | 11.04ms | 0.9× | 2.5% | PASS |
| ac_reads | `index_join_scan` | 4.23ms | 5.87ms | 1.4× | 1.8% | PASS |
| ac_reads | `types_table_scan` | 1.05s | 1.19s | 1.1× | 0.9% | PASS |
| ac_reads | `table_scan` | 1.19s | 1.29s | 1.1× | 0.8% | PASS |
| ac_reads | `oltp_read_only` | 170.63ms | 167.63ms | 1.0× | 1.5% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.67ms | 57.37ms | 2.6× | 5.8% | PASS |
| ac_writes | `oltp_insert_ac` | 24.06ms | 68.78ms | 2.9× | 4.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.22ms | 81.86ms | 3.4× | 5.3% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.21ms | 65.56ms | 3.2× | 4.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.14ms | 73.42ms | 3.2× | 4.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.16ms | 73.33ms | 3.2× | 5.1% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.93ms | 67.14ms | 3.1× | 8.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.63ms | 80.93ms | 2.6× | 6.0% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.78ms | 25.25ms | 1.0× | 2.6% | PASS |
| mem_reads | `oltp_range_select` | 10.78ms | 9.97ms | 0.9× | 5.2% | PASS |
| mem_reads | `oltp_sum_range` | 9.52ms | 9.45ms | 1.0× | 1.9% | PASS |
| mem_reads | `oltp_order_range` | 2.36ms | 2.38ms | 1.0× | 1.9% | PASS |
| mem_reads | `oltp_distinct_range` | 3.14ms | 3.23ms | 1.0× | 1.7% | PASS |
| mem_reads | `oltp_index_scan` | 2.86ms | 4.03ms | 1.4× | 2.9% | PASS |
| mem_reads | `select_random_points` | 16.34ms | 15.29ms | 0.9× | 2.3% | PASS |
| mem_reads | `select_random_ranges` | 2.25ms | 3.61ms | 1.6× | 2.2% | PASS |
| mem_reads | `covering_index_scan` | 2.84ms | 2.96ms | 1.0× | 1.1% | PASS |
| mem_reads | `groupby_scan` | 27.32ms | 27.56ms | 1.0× | 1.3% | PASS |
| mem_reads | `index_join` | 8.34ms | 6.68ms | 0.8× | 2.7% | PASS |
| mem_reads | `index_join_scan` | 2.51ms | 3.90ms | 1.6× | 3.7% | PASS |
| mem_reads | `types_table_scan` | 850.64ms | 960.01ms | 1.1× | 0.3% | PASS |
| mem_reads | `table_scan` | 971.62ms | 1.04s | 1.1× | 0.6% | PASS |
| mem_reads | `oltp_read_only` | 97.47ms | 98.03ms | 1.0× | 0.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 155.54ms | 235.68ms | 1.5× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 12.60ms | 26.30ms | 2.1× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 45.00ms | 99.39ms | 2.2× | 1.5% | PASS |
| mem_writes | `oltp_update_non_index` | 31.64ms | 58.98ms | 1.9× | 1.8% | PASS |
| mem_writes | `oltp_delete_insert` | 36.62ms | 72.50ms | 2.0× | 2.5% | PASS |
| mem_writes | `oltp_write_only` | 19.27ms | 43.38ms | 2.3× | 2.5% | PASS |
| mem_writes | `types_delete_insert` | 26.41ms | 37.97ms | 1.4× | 1.5% | PASS |
| mem_writes | `oltp_read_write` | 63.44ms | 98.27ms | 1.5× | 1.1% | PASS |
| file_reads | `oltp_point_select` | 49.79ms | 30.40ms | 0.6× | 1.1% | PASS |
| file_reads | `oltp_range_select` | 13.38ms | 10.73ms | 0.8× | 3.1% | PASS |
| file_reads | `oltp_sum_range` | 12.56ms | 10.24ms | 0.8× | 2.4% | PASS |
| file_reads | `oltp_order_range` | 2.77ms | 2.56ms | 0.9× | 3.3% | PASS |
| file_reads | `oltp_distinct_range` | 3.54ms | 3.40ms | 1.0× | 1.3% | PASS |
| file_reads | `oltp_index_scan` | 5.52ms | 4.73ms | 0.9× | 2.1% | PASS |
| file_reads | `select_random_points` | 19.72ms | 16.40ms | 0.8× | 2.0% | PASS |
| file_reads | `select_random_ranges` | 4.92ms | 4.27ms | 0.9× | 2.0% | PASS |
| file_reads | `covering_index_scan` | 5.44ms | 3.67ms | 0.7× | 2.1% | PASS |
| file_reads | `groupby_scan` | 27.71ms | 27.68ms | 1.0× | 1.4% | PASS |
| file_reads | `index_join` | 9.97ms | 7.28ms | 0.7× | 2.4% | PASS |
| file_reads | `index_join_scan` | 2.90ms | 4.40ms | 1.5× | 3.9% | PASS |
| file_reads | `types_table_scan` | 856.58ms | 962.18ms | 1.1× | 0.4% | PASS |
| file_reads | `table_scan` | 976.97ms | 1.04s | 1.1× | 0.4% | PASS |
| file_reads | `oltp_read_only` | 133.25ms | 105.63ms | 0.8× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 222.83ms | 303.40ms | 1.4× | 4.1% | PASS |
| file_writes | `oltp_insert` | 25.77ms | 52.00ms | 2.0× | 2.9% | PASS |
| file_writes | `oltp_update_index` | 150.90ms | 179.52ms | 1.2× | 2.2% | PASS |
| file_writes | `oltp_update_non_index` | 125.53ms | 119.54ms | 1.0× | 2.0% | PASS |
| file_writes | `oltp_delete_insert` | 150.71ms | 139.52ms | 0.9× | 2.1% | PASS |
| file_writes | `oltp_write_only` | 107.86ms | 97.70ms | 0.9× | 1.4% | PASS |
| file_writes | `types_delete_insert` | 114.50ms | 76.20ms | 0.7× | 3.5% | PASS |
| file_writes | `oltp_read_write` | 154.36ms | 153.95ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_point_select` | 33.06ms | 30.35ms | 0.9× | 1.7% | PASS |
| ac_reads | `oltp_range_select` | 12.38ms | 10.74ms | 0.9× | 2.4% | PASS |
| ac_reads | `oltp_sum_range` | 11.17ms | 10.28ms | 0.9× | 3.5% | PASS |
| ac_reads | `oltp_order_range` | 2.62ms | 2.57ms | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_distinct_range` | 3.40ms | 3.38ms | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_index_scan` | 3.85ms | 4.71ms | 1.2× | 3.3% | PASS |
| ac_reads | `select_random_points` | 17.40ms | 16.27ms | 0.9× | 3.0% | PASS |
| ac_reads | `select_random_ranges` | 3.30ms | 4.34ms | 1.3× | 1.4% | PASS |
| ac_reads | `covering_index_scan` | 3.74ms | 3.65ms | 1.0× | 1.3% | PASS |
| ac_reads | `groupby_scan` | 27.85ms | 27.70ms | 1.0× | 1.3% | PASS |
| ac_reads | `index_join` | 9.38ms | 7.24ms | 0.8× | 2.1% | PASS |
| ac_reads | `index_join_scan` | 2.87ms | 4.44ms | 1.5× | 2.8% | PASS |
| ac_reads | `types_table_scan` | 854.49ms | 960.70ms | 1.1× | 0.4% | PASS |
| ac_reads | `table_scan` | 975.21ms | 1.04s | 1.1× | 0.5% | PASS |
| ac_reads | `oltp_read_only` | 109.60ms | 105.60ms | 1.0× | 0.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 28.19ms | 69.78ms | 2.5× | 5.3% | PASS |
| ac_writes | `oltp_insert_ac` | 27.52ms | 75.87ms | 2.8× | 4.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.54ms | 81.20ms | 2.9× | 3.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 25.66ms | 72.08ms | 2.8× | 8.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 28.95ms | 81.18ms | 2.8× | 6.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 29.82ms | 85.30ms | 2.9× | 5.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 28.91ms | 81.15ms | 2.8× | 8.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 33.85ms | 90.33ms | 2.7× | 6.8% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.92ms | 29.46ms | 1.1× | 1.8% | PASS |
| mem_reads | `oltp_range_select` | 16.09ms | 16.33ms | 1.0× | 2.7% | PASS |
| mem_reads | `oltp_sum_range` | 13.75ms | 15.79ms | 1.1× | 1.8% | PASS |
| mem_reads | `oltp_order_range` | 2.93ms | 3.10ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 3.74ms | 3.98ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.67ms | 4.64ms | 1.3× | 2.5% | PASS |
| mem_reads | `select_random_points` | 20.45ms | 23.40ms | 1.1× | 2.2% | PASS |
| mem_reads | `select_random_ranges` | 5.88ms | 6.52ms | 1.1× | 1.4% | PASS |
| mem_reads | `covering_index_scan` | 3.29ms | 3.31ms | 1.0× | 3.3% | PASS |
| mem_reads | `groupby_scan` | 29.38ms | 32.55ms | 1.1× | 0.9% | PASS |
| mem_reads | `index_join` | 6.25ms | 7.86ms | 1.3× | 1.6% | PASS |
| mem_reads | `index_join_scan` | 3.40ms | 4.55ms | 1.3× | 1.9% | PASS |
| mem_reads | `types_table_scan` | 883.43ms | 978.30ms | 1.1× | 1.4% | PASS |
| mem_reads | `table_scan` | 1.03s | 1.06s | 1.0× | 2.4% | PASS |
| mem_reads | `oltp_read_only` | 116.60ms | 128.41ms | 1.1× | 1.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 183.59ms | 259.85ms | 1.4× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 14.44ms | 26.82ms | 1.9× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 51.83ms | 97.40ms | 1.9× | 1.2% | PASS |
| mem_writes | `oltp_update_non_index` | 39.80ms | 64.64ms | 1.6× | 1.0% | PASS |
| mem_writes | `oltp_delete_insert` | 38.38ms | 74.72ms | 1.9× | 0.8% | PASS |
| mem_writes | `oltp_write_only` | 21.20ms | 46.63ms | 2.2× | 1.0% | PASS |
| mem_writes | `types_delete_insert` | 25.10ms | 40.24ms | 1.6× | 1.2% | PASS |
| mem_writes | `oltp_read_write` | 77.94ms | 120.39ms | 1.5× | 1.8% | PASS |
| file_reads | `oltp_point_select` | 94.36ms | 46.13ms | 0.5× | 1.1% | PASS |
| file_reads | `oltp_range_select` | 23.13ms | 18.14ms | 0.8× | 1.0% | PASS |
| file_reads | `oltp_sum_range` | 20.99ms | 17.59ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_order_range` | 3.74ms | 3.32ms | 0.9× | 1.0% | PASS |
| file_reads | `oltp_distinct_range` | 4.56ms | 4.20ms | 0.9× | 1.0% | PASS |
| file_reads | `oltp_index_scan` | 10.83ms | 6.61ms | 0.6× | 0.8% | PASS |
| file_reads | `select_random_points` | 27.89ms | 25.22ms | 0.9× | 1.2% | PASS |
| file_reads | `select_random_ranges` | 12.89ms | 8.38ms | 0.7× | 0.9% | PASS |
| file_reads | `covering_index_scan` | 10.56ms | 5.39ms | 0.5× | 1.1% | PASS |
| file_reads | `groupby_scan` | 30.05ms | 32.63ms | 1.1× | 1.0% | PASS |
| file_reads | `index_join` | 10.20ms | 9.49ms | 0.9× | 1.2% | PASS |
| file_reads | `index_join_scan` | 4.09ms | 4.83ms | 1.2× | 0.9% | PASS |
| file_reads | `types_table_scan` | 868.29ms | 962.18ms | 1.1× | 0.8% | PASS |
| file_reads | `table_scan` | 1.01s | 1.05s | 1.0× | 1.8% | PASS |
| file_reads | `oltp_read_only` | 213.41ms | 152.12ms | 0.7× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 234.24ms | 315.80ms | 1.3× | 2.0% | PASS |
| file_writes | `oltp_insert` | 31.71ms | 44.94ms | 1.4× | 3.5% | PASS |
| file_writes | `oltp_update_index` | 162.06ms | 163.62ms | 1.0× | 2.6% | PASS |
| file_writes | `oltp_update_non_index` | 136.78ms | 117.36ms | 0.9× | 2.3% | PASS |
| file_writes | `oltp_delete_insert` | 133.20ms | 131.78ms | 1.0× | 4.3% | PASS |
| file_writes | `oltp_write_only` | 96.93ms | 94.73ms | 1.0× | 4.1% | PASS |
| file_writes | `types_delete_insert` | 88.22ms | 73.31ms | 0.8× | 4.8% | PASS |
| file_writes | `oltp_read_write` | 152.59ms | 165.74ms | 1.1× | 2.6% | PASS |
| ac_reads | `oltp_point_select` | 46.99ms | 45.90ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 18.25ms | 18.12ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_sum_range` | 16.13ms | 17.53ms | 1.1× | 0.6% | PASS |
| ac_reads | `oltp_order_range` | 3.32ms | 3.33ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 4.11ms | 4.20ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_index_scan` | 6.16ms | 6.57ms | 1.1× | 0.8% | PASS |
| ac_reads | `select_random_points` | 22.61ms | 25.02ms | 1.1× | 0.7% | PASS |
| ac_reads | `select_random_ranges` | 8.24ms | 8.37ms | 1.0× | 1.1% | PASS |
| ac_reads | `covering_index_scan` | 5.87ms | 5.36ms | 0.9× | 0.8% | PASS |
| ac_reads | `groupby_scan` | 29.52ms | 32.65ms | 1.1× | 0.9% | PASS |
| ac_reads | `index_join` | 7.85ms | 9.55ms | 1.2× | 0.9% | PASS |
| ac_reads | `index_join_scan` | 3.70ms | 4.88ms | 1.3× | 1.3% | PASS |
| ac_reads | `types_table_scan` | 869.68ms | 963.06ms | 1.1× | 1.2% | PASS |
| ac_reads | `table_scan` | 1.00s | 1.05s | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_read_only` | 145.39ms | 151.88ms | 1.0× | 0.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 18.00ms | 49.91ms | 2.8× | 14.5% | PASS |
| ac_writes | `oltp_insert_ac` | 19.40ms | 64.35ms | 3.3× | 11.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 20.91ms | 69.77ms | 3.3× | 11.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 17.30ms | 57.21ms | 3.3× | 10.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 18.91ms | 61.81ms | 3.3× | 7.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 19.36ms | 65.20ms | 3.4× | 12.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 17.60ms | 57.12ms | 3.2× | 12.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 24.84ms | 71.84ms | 2.9× | 7.0% | PASS |

</details>

</details>

## Version-control latency

Wall time: 1m 33s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 58.78ms | 130.00ms | 45.2% | 1.4% | PASS |
| `status_dirty_many_tables` | 61.09ms | 130.00ms | 47.0% | 1.0% | PASS |
| `diff_regular_working_one_table` | 56.36ms | 120.00ms | 47.0% | 1.0% | PASS |
| `diff_regular_working_many_tables` | 62.30ms | 140.00ms | 44.5% | 1.1% | PASS |
| `diff_stat_working_many_tables` | 63.33ms | 140.00ms | 45.2% | 1.1% | PASS |
| `diff_schema_working_many_tables` | 63.11ms | 140.00ms | 45.1% | 1.1% | PASS |
| `branch_list_many_branches` | 13.85ms | 35.00ms | 39.6% | 1.4% | PASS |
| `branch_create_delete` | 15.78ms | 40.00ms | 39.4% | 2.1% | PASS |
| `checkout_branch_clean` | 97.99ms | 150.00ms | 65.3% | 9.1% | PASS |
| `merge_data_no_conflicts` | 24.98ms | 50.00ms | 50.0% | 2.4% | PASS |
| `merge_schema_no_conflicts` | 14.17ms | 35.00ms | 40.5% | 2.7% | PASS |
| `merge_data_conflicts` | 19.82ms | 180.00ms | 11.0% | 1.3% | PASS |
| `merge_data_conflicts_with_resolve` | 20.15ms | 180.00ms | 11.2% | 0.9% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
