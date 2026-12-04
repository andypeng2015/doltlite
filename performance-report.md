# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-04 19:50 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/47395734556)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.66s | 9.18s | 1.1× | 2.1% | **PASS** |
| Writes | 1.80s | 3.13s | 1.7× | 1.5% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 9.61s | 9.44s | 1.0× | 1.8% | **PASS** |
| Writes | 3.44s | 4.04s | 1.2× | 3.7% | **PASS** |
| Autocommit writes | 808.73ms | 2.34s | 2.9× | 7.0% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.63s | 1.66s | 1.0× | 3.5% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.51s | 2.79s | 1.1× | 1.9% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.68s | 2.87s | 1.1× | 1.2% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.84s | 1.86s | 1.0× | 2.9% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 269.55ms | 460.15ms | 1.7× | 2.7% | **FAIL** |
| In-memory | Writes | textpk | 8 | 55 | 567.25ms | 1.03s | 1.8× | 1.1% | **FAIL** |
| In-memory | Writes | blobpk | 8 | 55 | 605.42ms | 1.05s | 1.7× | 1.2% | **FAIL** |
| In-memory | Writes | compositepk | 8 | 55 | 359.41ms | 596.55ms | 1.7× | 1.7% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 1.81s | 1.72s | 1.0× | 1.7% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.74s | 2.85s | 1.0× | 1.2% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 3.03s | 2.97s | 1.0× | 2.4% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.03s | 1.90s | 0.9× | 2.3% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 751.11ms | 746.10ms | 1.0× | 3.8% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 899.47ms | 1.15s | 1.3× | 4.7% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 876.60ms | 1.18s | 1.4× | 3.5% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 911.65ms | 962.92ms | 1.1× | 4.1% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.74s | 1.75s | 1.0× | 2.8% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 2.61s | 2.85s | 1.1× | 1.8% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.81s | 2.95s | 1.0× | 1.6% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.89s | 1.89s | 1.0× | 2.1% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 251.09ms | 699.06ms | 2.8× | 24.1% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 198.47ms | 594.74ms | 3.0× | 6.9% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 155.03ms | 511.30ms | 3.3× | 6.7% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 204.14ms | 535.47ms | 2.6× | 5.4% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 16.07ms | 18.61ms | 1.2× | 3.6% | PASS |
| mem_reads | `oltp_range_select` | 6.31ms | 6.47ms | 1.0× | 3.2% | PASS |
| mem_reads | `oltp_sum_range` | 5.91ms | 6.52ms | 1.1× | 2.8% | PASS |
| mem_reads | `oltp_order_range` | 1.67ms | 1.69ms | 1.0× | 2.2% | PASS |
| mem_reads | `oltp_distinct_range` | 2.21ms | 2.27ms | 1.0× | 2.3% | PASS |
| mem_reads | `oltp_index_scan` | 2.40ms | 3.07ms | 1.3× | 3.6% | PASS |
| mem_reads | `select_random_points` | 7.66ms | 8.34ms | 1.1× | 3.5% | PASS |
| mem_reads | `select_random_ranges` | 1.95ms | 2.44ms | 1.3× | 4.2% | PASS |
| mem_reads | `covering_index_scan` | 2.24ms | 2.38ms | 1.1× | 4.0% | PASS |
| mem_reads | `groupby_scan` | 17.83ms | 18.58ms | 1.0× | 1.4% | PASS |
| mem_reads | `index_join` | 3.54ms | 5.06ms | 1.4× | 11.7% | PASS |
| mem_reads | `index_join_scan` | 2.48ms | 3.85ms | 1.6× | 3.8% | PASS |
| mem_reads | `types_table_scan` | 695.23ms | 720.37ms | 1.0× | 2.0% | PASS |
| mem_reads | `table_scan` | 807.03ms | 801.98ms | 1.0× | 4.0% | PASS |
| mem_reads | `oltp_read_only` | 58.99ms | 63.26ms | 1.1× | 3.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 104.11ms | 161.25ms | 1.5× | 1.1% | PASS |
| mem_writes | `oltp_insert` | 8.76ms | 16.68ms | 1.9× | 1.8% | PASS |
| mem_writes | `oltp_update_index` | 31.33ms | 60.36ms | 1.9× | 3.0% | PASS |
| mem_writes | `oltp_update_non_index` | 23.05ms | 39.09ms | 1.7× | 3.5% | PASS |
| mem_writes | `oltp_delete_insert` | 28.34ms | 51.12ms | 1.8× | 2.5% | PASS |
| mem_writes | `oltp_write_only` | 14.44ms | 33.88ms | 2.3× | 2.8% | FAIL |
| mem_writes | `types_delete_insert` | 17.23ms | 27.42ms | 1.6× | 2.3% | PASS |
| mem_writes | `oltp_read_write` | 42.30ms | 70.36ms | 1.7× | 3.6% | PASS |
| file_reads | `oltp_point_select` | 68.22ms | 31.71ms | 0.5× | 1.4% | PASS |
| file_reads | `oltp_range_select` | 12.14ms | 8.06ms | 0.7× | 2.2% | PASS |
| file_reads | `oltp_sum_range` | 11.68ms | 8.16ms | 0.7× | 1.2% | PASS |
| file_reads | `oltp_order_range` | 2.30ms | 1.93ms | 0.8× | 2.0% | PASS |
| file_reads | `oltp_distinct_range` | 2.81ms | 2.41ms | 0.9× | 1.7% | PASS |
| file_reads | `oltp_index_scan` | 8.37ms | 5.22ms | 0.6× | 1.9% | PASS |
| file_reads | `select_random_points` | 13.72ms | 10.10ms | 0.7× | 3.2% | PASS |
| file_reads | `select_random_ranges` | 7.39ms | 3.88ms | 0.5× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 8.25ms | 4.09ms | 0.5× | 5.8% | PASS |
| file_reads | `groupby_scan` | 19.53ms | 19.72ms | 1.0× | 1.4% | PASS |
| file_reads | `index_join` | 6.86ms | 5.78ms | 0.8× | 5.1% | PASS |
| file_reads | `index_join_scan` | 3.11ms | 3.74ms | 1.2× | 2.0% | PASS |
| file_reads | `types_table_scan` | 702.71ms | 726.32ms | 1.0× | 1.0% | PASS |
| file_reads | `table_scan` | 800.59ms | 805.51ms | 1.0× | 1.5% | PASS |
| file_reads | `oltp_read_only` | 137.48ms | 85.04ms | 0.6× | 1.7% | PASS |
| file_writes | `oltp_bulk_insert` | 146.42ms | 208.29ms | 1.4× | 3.7% | PASS |
| file_writes | `oltp_insert` | 19.78ms | 28.16ms | 1.4× | 3.6% | PASS |
| file_writes | `oltp_update_index` | 121.81ms | 109.21ms | 0.9× | 3.8% | PASS |
| file_writes | `oltp_update_non_index` | 100.90ms | 87.48ms | 0.9× | 3.6% | PASS |
| file_writes | `oltp_delete_insert` | 106.43ms | 98.12ms | 0.9× | 4.6% | PASS |
| file_writes | `oltp_write_only` | 82.97ms | 68.41ms | 0.8× | 3.2% | PASS |
| file_writes | `types_delete_insert` | 62.22ms | 47.78ms | 0.8× | 10.2% | PASS |
| file_writes | `oltp_read_write` | 110.57ms | 98.65ms | 0.9× | 4.9% | PASS |
| ac_reads | `oltp_point_select` | 32.34ms | 31.67ms | 1.0× | 2.8% | PASS |
| ac_reads | `oltp_range_select` | 7.94ms | 7.65ms | 1.0× | 3.2% | PASS |
| ac_reads | `oltp_sum_range` | 7.52ms | 7.83ms | 1.0× | 2.8% | PASS |
| ac_reads | `oltp_order_range` | 1.81ms | 1.81ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_distinct_range` | 2.34ms | 2.35ms | 1.0× | 2.7% | PASS |
| ac_reads | `oltp_index_scan` | 4.04ms | 4.32ms | 1.1× | 2.3% | PASS |
| ac_reads | `select_random_points` | 8.99ms | 9.37ms | 1.0× | 4.6% | PASS |
| ac_reads | `select_random_ranges` | 3.77ms | 3.81ms | 1.0× | 3.1% | PASS |
| ac_reads | `covering_index_scan` | 4.62ms | 4.23ms | 0.9× | 2.9% | PASS |
| ac_reads | `groupby_scan` | 18.71ms | 19.49ms | 1.0× | 1.8% | PASS |
| ac_reads | `index_join` | 4.76ms | 5.75ms | 1.2× | 3.1% | PASS |
| ac_reads | `index_join_scan` | 2.57ms | 3.67ms | 1.4× | 5.3% | PASS |
| ac_reads | `types_table_scan` | 709.49ms | 733.75ms | 1.0× | 1.2% | PASS |
| ac_reads | `table_scan` | 842.38ms | 823.46ms | 1.0× | 2.6% | PASS |
| ac_reads | `oltp_read_only` | 90.82ms | 87.66ms | 1.0× | 2.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 40.79ms | 99.40ms | 2.4× | 32.3% | PASS |
| ac_writes | `oltp_insert_ac` | 26.08ms | 76.87ms | 2.9× | 11.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.56ms | 87.14ms | 3.5× | 23.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 27.68ms | 72.86ms | 2.6× | 17.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 28.83ms | 74.33ms | 2.6× | 22.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 29.78ms | 89.02ms | 3.0× | 26.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 34.18ms | 101.23ms | 3.0× | 42.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 39.19ms | 98.21ms | 2.5× | 25.1% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 33.21ms | 38.29ms | 1.2× | 1.7% | PASS |
| mem_reads | `oltp_range_select` | 15.37ms | 14.04ms | 0.9× | 1.9% | PASS |
| mem_reads | `oltp_sum_range` | 14.12ms | 13.63ms | 1.0× | 2.1% | PASS |
| mem_reads | `oltp_order_range` | 3.16ms | 3.25ms | 1.0× | 2.2% | PASS |
| mem_reads | `oltp_distinct_range` | 4.13ms | 4.38ms | 1.1× | 1.6% | PASS |
| mem_reads | `oltp_index_scan` | 3.84ms | 6.01ms | 1.6× | 1.9% | PASS |
| mem_reads | `select_random_points` | 20.03ms | 20.48ms | 1.0× | 2.7% | PASS |
| mem_reads | `select_random_ranges` | 3.25ms | 5.25ms | 1.6× | 1.9% | PASS |
| mem_reads | `covering_index_scan` | 4.19ms | 4.38ms | 1.0× | 1.5% | PASS |
| mem_reads | `groupby_scan` | 33.74ms | 34.95ms | 1.0× | 0.8% | PASS |
| mem_reads | `index_join` | 9.89ms | 8.79ms | 0.9× | 2.1% | PASS |
| mem_reads | `index_join_scan` | 3.57ms | 5.31ms | 1.5× | 2.4% | PASS |
| mem_reads | `types_table_scan` | 1.05s | 1.19s | 1.1× | 0.5% | PASS |
| mem_reads | `table_scan` | 1.18s | 1.30s | 1.1× | 0.5% | PASS |
| mem_reads | `oltp_read_only` | 132.36ms | 139.34ms | 1.1× | 0.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 234.24ms | 373.37ms | 1.6× | 1.1% | PASS |
| mem_writes | `oltp_insert` | 17.44ms | 39.45ms | 2.3× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 62.23ms | 146.24ms | 2.4× | 1.0% | FAIL |
| mem_writes | `oltp_update_non_index` | 45.49ms | 89.83ms | 2.0× | 1.5% | PASS |
| mem_writes | `oltp_delete_insert` | 51.73ms | 107.76ms | 2.1× | 1.1% | PASS |
| mem_writes | `oltp_write_only` | 26.47ms | 64.94ms | 2.5× | 1.2% | FAIL |
| mem_writes | `types_delete_insert` | 36.78ms | 57.51ms | 1.6× | 1.5% | PASS |
| mem_writes | `oltp_read_write` | 92.87ms | 148.86ms | 1.6× | 1.5% | PASS |
| file_reads | `oltp_point_select` | 103.56ms | 56.73ms | 0.5× | 1.1% | PASS |
| file_reads | `oltp_range_select` | 23.09ms | 16.36ms | 0.7× | 1.6% | PASS |
| file_reads | `oltp_sum_range` | 21.77ms | 16.02ms | 0.7× | 1.4% | PASS |
| file_reads | `oltp_order_range` | 4.00ms | 3.53ms | 0.9× | 1.5% | PASS |
| file_reads | `oltp_distinct_range` | 5.03ms | 4.68ms | 0.9× | 1.4% | PASS |
| file_reads | `oltp_index_scan` | 10.92ms | 8.35ms | 0.8× | 1.2% | PASS |
| file_reads | `select_random_points` | 28.95ms | 23.75ms | 0.8× | 2.4% | PASS |
| file_reads | `select_random_ranges` | 10.25ms | 7.17ms | 0.7× | 1.2% | PASS |
| file_reads | `covering_index_scan` | 11.12ms | 6.75ms | 0.6× | 0.9% | PASS |
| file_reads | `groupby_scan` | 34.98ms | 35.50ms | 1.0× | 0.8% | PASS |
| file_reads | `index_join` | 14.24ms | 10.97ms | 0.8× | 1.6% | PASS |
| file_reads | `index_join_scan` | 4.66ms | 5.82ms | 1.3× | 2.6% | PASS |
| file_reads | `types_table_scan` | 1.05s | 1.19s | 1.1× | 0.6% | PASS |
| file_reads | `table_scan` | 1.18s | 1.30s | 1.1× | 0.8% | PASS |
| file_reads | `oltp_read_only` | 237.88ms | 167.11ms | 0.7× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 259.10ms | 390.17ms | 1.5× | 1.1% | PASS |
| file_writes | `oltp_insert` | 25.12ms | 47.34ms | 1.9× | 1.3% | PASS |
| file_writes | `oltp_update_index` | 117.07ms | 168.66ms | 1.4× | 13.0% | PASS |
| file_writes | `oltp_update_non_index` | 94.11ms | 107.05ms | 1.1× | 10.5% | PASS |
| file_writes | `oltp_delete_insert` | 93.25ms | 125.14ms | 1.3× | 1.8% | PASS |
| file_writes | `oltp_write_only` | 86.72ms | 78.81ms | 0.9× | 11.4% | PASS |
| file_writes | `types_delete_insert` | 72.33ms | 66.65ms | 0.9× | 2.5% | PASS |
| file_writes | `oltp_read_write` | 151.76ms | 163.71ms | 1.1× | 7.0% | PASS |
| ac_reads | `oltp_point_select` | 57.58ms | 56.70ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_range_select` | 19.29ms | 16.37ms | 0.8× | 2.4% | PASS |
| ac_reads | `oltp_sum_range` | 17.70ms | 16.03ms | 0.9× | 2.8% | PASS |
| ac_reads | `oltp_order_range` | 3.64ms | 3.53ms | 1.0× | 2.7% | PASS |
| ac_reads | `oltp_distinct_range` | 4.69ms | 4.70ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_index_scan` | 6.40ms | 8.32ms | 1.3× | 1.5% | PASS |
| ac_reads | `select_random_points` | 25.27ms | 23.82ms | 0.9× | 3.1% | PASS |
| ac_reads | `select_random_ranges` | 5.78ms | 7.21ms | 1.2× | 2.2% | PASS |
| ac_reads | `covering_index_scan` | 6.56ms | 6.76ms | 1.0× | 3.0% | PASS |
| ac_reads | `groupby_scan` | 34.75ms | 35.54ms | 1.0× | 0.9% | PASS |
| ac_reads | `index_join` | 12.06ms | 11.01ms | 0.9× | 2.8% | PASS |
| ac_reads | `index_join_scan` | 4.22ms | 5.80ms | 1.4× | 1.8% | PASS |
| ac_reads | `types_table_scan` | 1.05s | 1.20s | 1.1× | 0.7% | PASS |
| ac_reads | `table_scan` | 1.19s | 1.29s | 1.1× | 0.8% | PASS |
| ac_reads | `oltp_read_only` | 170.68ms | 166.61ms | 1.0× | 1.1% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.14ms | 59.76ms | 2.7× | 7.0% | PASS |
| ac_writes | `oltp_insert_ac` | 24.68ms | 70.25ms | 2.8× | 6.8% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.47ms | 86.00ms | 3.2× | 7.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.41ms | 68.40ms | 3.1× | 7.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.52ms | 77.56ms | 3.2× | 6.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.12ms | 77.55ms | 3.2× | 5.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 23.11ms | 72.34ms | 3.1× | 8.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.02ms | 82.87ms | 2.7× | 4.7% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 35.91ms | 35.87ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_range_select` | 17.12ms | 13.62ms | 0.8× | 1.3% | PASS |
| mem_reads | `oltp_sum_range` | 16.09ms | 13.61ms | 0.8× | 2.0% | PASS |
| mem_reads | `oltp_order_range` | 3.62ms | 3.28ms | 0.9× | 0.9% | PASS |
| mem_reads | `oltp_distinct_range` | 4.55ms | 4.35ms | 1.0× | 0.9% | PASS |
| mem_reads | `oltp_index_scan` | 3.95ms | 5.73ms | 1.5× | 1.9% | PASS |
| mem_reads | `select_random_points` | 21.49ms | 20.00ms | 0.9× | 1.2% | PASS |
| mem_reads | `select_random_ranges` | 3.50ms | 5.29ms | 1.5× | 0.9% | PASS |
| mem_reads | `covering_index_scan` | 4.24ms | 4.62ms | 1.1× | 1.4% | PASS |
| mem_reads | `groupby_scan` | 36.48ms | 36.35ms | 1.0× | 0.6% | PASS |
| mem_reads | `index_join` | 10.79ms | 9.32ms | 0.9× | 1.9% | PASS |
| mem_reads | `index_join_scan` | 3.86ms | 5.64ms | 1.5× | 1.2% | PASS |
| mem_reads | `types_table_scan` | 1.12s | 1.24s | 1.1× | 0.9% | PASS |
| mem_reads | `table_scan` | 1.26s | 1.34s | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_read_only` | 136.96ms | 131.35ms | 1.0× | 0.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 234.09ms | 357.03ms | 1.5× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 18.29ms | 40.85ms | 2.2× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 66.04ms | 151.77ms | 2.3× | 1.1% | PASS |
| mem_writes | `oltp_update_non_index` | 48.45ms | 90.01ms | 1.9× | 0.9% | PASS |
| mem_writes | `oltp_delete_insert` | 52.79ms | 111.31ms | 2.1× | 1.2% | PASS |
| mem_writes | `oltp_write_only` | 28.61ms | 73.10ms | 2.6× | 3.1% | FAIL |
| mem_writes | `types_delete_insert` | 42.60ms | 61.68ms | 1.4× | 3.8% | PASS |
| mem_writes | `oltp_read_write` | 114.55ms | 159.35ms | 1.4× | 1.5% | PASS |
| file_reads | `oltp_point_select` | 129.90ms | 59.50ms | 0.5× | 2.0% | PASS |
| file_reads | `oltp_range_select` | 29.23ms | 16.72ms | 0.6× | 2.7% | PASS |
| file_reads | `oltp_sum_range` | 27.02ms | 16.41ms | 0.6× | 3.1% | PASS |
| file_reads | `oltp_order_range` | 4.72ms | 3.60ms | 0.8× | 1.6% | PASS |
| file_reads | `oltp_distinct_range` | 5.77ms | 4.68ms | 0.8× | 3.1% | PASS |
| file_reads | `oltp_index_scan` | 13.60ms | 8.62ms | 0.6× | 2.9% | PASS |
| file_reads | `select_random_points` | 36.27ms | 24.38ms | 0.7× | 4.9% | PASS |
| file_reads | `select_random_ranges` | 12.64ms | 7.73ms | 0.6× | 2.0% | PASS |
| file_reads | `covering_index_scan` | 13.90ms | 7.20ms | 0.5× | 2.4% | PASS |
| file_reads | `groupby_scan` | 38.77ms | 37.14ms | 1.0× | 1.7% | PASS |
| file_reads | `index_join` | 17.46ms | 11.72ms | 0.7× | 5.1% | PASS |
| file_reads | `index_join_scan` | 5.26ms | 6.67ms | 1.3× | 4.0% | PASS |
| file_reads | `types_table_scan` | 1.13s | 1.24s | 1.1× | 0.6% | PASS |
| file_reads | `table_scan` | 1.28s | 1.36s | 1.1× | 1.4% | PASS |
| file_reads | `oltp_read_only` | 278.53ms | 165.97ms | 0.6× | 1.7% | PASS |
| file_writes | `oltp_bulk_insert` | 258.19ms | 378.44ms | 1.5× | 1.1% | PASS |
| file_writes | `oltp_insert` | 27.30ms | 50.23ms | 1.8× | 3.1% | PASS |
| file_writes | `oltp_update_index` | 112.75ms | 183.27ms | 1.6× | 8.0% | PASS |
| file_writes | `oltp_update_non_index` | 91.65ms | 112.36ms | 1.2× | 4.8% | PASS |
| file_writes | `oltp_delete_insert` | 98.69ms | 135.15ms | 1.4× | 2.8% | PASS |
| file_writes | `oltp_write_only` | 64.61ms | 85.42ms | 1.3× | 3.4% | PASS |
| file_writes | `types_delete_insert` | 73.06ms | 68.88ms | 0.9× | 4.0% | PASS |
| file_writes | `oltp_read_write` | 150.35ms | 170.70ms | 1.1× | 3.7% | PASS |
| ac_reads | `oltp_point_select` | 68.38ms | 59.55ms | 0.9× | 2.3% | PASS |
| ac_reads | `oltp_range_select` | 22.89ms | 16.80ms | 0.7× | 2.0% | PASS |
| ac_reads | `oltp_sum_range` | 20.63ms | 16.34ms | 0.8× | 2.5% | PASS |
| ac_reads | `oltp_order_range` | 3.93ms | 3.53ms | 0.9× | 1.5% | PASS |
| ac_reads | `oltp_distinct_range` | 4.84ms | 4.60ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_index_scan` | 6.95ms | 8.11ms | 1.2× | 2.2% | PASS |
| ac_reads | `select_random_points` | 24.49ms | 22.49ms | 0.9× | 1.9% | PASS |
| ac_reads | `select_random_ranges` | 6.37ms | 7.47ms | 1.2× | 1.4% | PASS |
| ac_reads | `covering_index_scan` | 7.47ms | 6.93ms | 0.9× | 1.2% | PASS |
| ac_reads | `groupby_scan` | 36.80ms | 36.57ms | 1.0× | 0.7% | PASS |
| ac_reads | `index_join` | 12.85ms | 10.75ms | 0.8× | 1.9% | PASS |
| ac_reads | `index_join_scan` | 4.50ms | 6.08ms | 1.4× | 2.3% | PASS |
| ac_reads | `types_table_scan` | 1.13s | 1.23s | 1.1× | 0.8% | PASS |
| ac_reads | `table_scan` | 1.27s | 1.35s | 1.1× | 1.1% | PASS |
| ac_reads | `oltp_read_only` | 180.29ms | 164.09ms | 0.9× | 1.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 17.38ms | 49.86ms | 2.9× | 7.1% | PASS |
| ac_writes | `oltp_insert_ac` | 20.42ms | 67.99ms | 3.3× | 10.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 21.13ms | 79.08ms | 3.7× | 6.8% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 16.52ms | 55.50ms | 3.4× | 6.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 18.58ms | 64.35ms | 3.5× | 2.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 18.32ms | 63.54ms | 3.5× | 2.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 16.82ms | 55.27ms | 3.3× | 3.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 25.87ms | 75.71ms | 2.9× | 9.0% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.26ms | 23.94ms | 1.1× | 2.9% | PASS |
| mem_reads | `oltp_range_select` | 11.83ms | 12.02ms | 1.0× | 2.7% | PASS |
| mem_reads | `oltp_sum_range` | 10.56ms | 11.63ms | 1.1× | 2.8% | PASS |
| mem_reads | `oltp_order_range` | 2.27ms | 2.29ms | 1.0× | 2.0% | PASS |
| mem_reads | `oltp_distinct_range` | 2.85ms | 2.87ms | 1.0× | 2.4% | PASS |
| mem_reads | `oltp_index_scan` | 3.05ms | 3.87ms | 1.3× | 3.5% | PASS |
| mem_reads | `select_random_points` | 16.85ms | 19.21ms | 1.1× | 3.4% | PASS |
| mem_reads | `select_random_ranges` | 4.60ms | 5.13ms | 1.1× | 2.3% | PASS |
| mem_reads | `covering_index_scan` | 2.42ms | 2.83ms | 1.2× | 6.8% | PASS |
| mem_reads | `groupby_scan` | 23.28ms | 23.94ms | 1.0× | 1.7% | PASS |
| mem_reads | `index_join` | 5.13ms | 7.81ms | 1.5× | 4.2% | PASS |
| mem_reads | `index_join_scan` | 3.26ms | 4.99ms | 1.5× | 2.5% | PASS |
| mem_reads | `types_table_scan` | 813.73ms | 807.28ms | 1.0× | 4.2% | PASS |
| mem_reads | `table_scan` | 834.18ms | 842.77ms | 1.0× | 2.9% | PASS |
| mem_reads | `oltp_read_only` | 86.36ms | 91.05ms | 1.1× | 3.2% | PASS |
| mem_writes | `oltp_bulk_insert` | 145.75ms | 207.85ms | 1.4× | 1.4% | PASS |
| mem_writes | `oltp_insert` | 11.29ms | 22.47ms | 2.0× | 1.4% | PASS |
| mem_writes | `oltp_update_index` | 43.01ms | 82.70ms | 1.9× | 2.1% | PASS |
| mem_writes | `oltp_update_non_index` | 32.91ms | 54.36ms | 1.7× | 1.6% | PASS |
| mem_writes | `oltp_delete_insert` | 31.60ms | 64.48ms | 2.0× | 1.6% | PASS |
| mem_writes | `oltp_write_only` | 17.93ms | 40.88ms | 2.3× | 1.9% | PASS |
| mem_writes | `types_delete_insert` | 20.76ms | 33.98ms | 1.6× | 3.6% | PASS |
| mem_writes | `oltp_read_write` | 56.17ms | 89.82ms | 1.6× | 1.8% | PASS |
| file_reads | `oltp_point_select` | 74.92ms | 38.58ms | 0.5× | 2.3% | PASS |
| file_reads | `oltp_range_select` | 17.08ms | 13.20ms | 0.8× | 1.8% | PASS |
| file_reads | `oltp_sum_range` | 16.12ms | 13.01ms | 0.8× | 2.1% | PASS |
| file_reads | `oltp_order_range` | 3.01ms | 2.54ms | 0.8× | 1.6% | PASS |
| file_reads | `oltp_distinct_range` | 3.59ms | 3.05ms | 0.8× | 1.9% | PASS |
| file_reads | `oltp_index_scan` | 9.47ms | 6.21ms | 0.7× | 2.6% | PASS |
| file_reads | `select_random_points` | 23.57ms | 21.57ms | 0.9× | 2.7% | PASS |
| file_reads | `select_random_ranges` | 10.02ms | 6.58ms | 0.7× | 1.3% | PASS |
| file_reads | `covering_index_scan` | 8.37ms | 4.32ms | 0.5× | 4.8% | PASS |
| file_reads | `groupby_scan` | 23.03ms | 23.23ms | 1.0× | 1.5% | PASS |
| file_reads | `index_join` | 8.18ms | 7.24ms | 0.9× | 5.8% | PASS |
| file_reads | `index_join_scan` | 3.63ms | 4.37ms | 1.2× | 3.1% | PASS |
| file_reads | `types_table_scan` | 772.17ms | 778.26ms | 1.0× | 2.8% | PASS |
| file_reads | `table_scan` | 889.65ms | 863.25ms | 1.0× | 3.8% | PASS |
| file_reads | `oltp_read_only` | 171.20ms | 116.12ms | 0.7× | 1.8% | PASS |
| file_writes | `oltp_bulk_insert` | 199.79ms | 262.12ms | 1.3× | 3.4% | PASS |
| file_writes | `oltp_insert` | 19.32ms | 37.80ms | 2.0× | 16.5% | PASS |
| file_writes | `oltp_update_index` | 149.35ms | 148.72ms | 1.0× | 5.8% | PASS |
| file_writes | `oltp_update_non_index` | 122.84ms | 103.58ms | 0.8× | 2.5% | PASS |
| file_writes | `oltp_delete_insert` | 120.58ms | 109.43ms | 0.9× | 2.2% | PASS |
| file_writes | `oltp_write_only` | 89.52ms | 87.73ms | 1.0× | 10.0% | PASS |
| file_writes | `types_delete_insert` | 79.13ms | 68.96ms | 0.9× | 3.2% | PASS |
| file_writes | `oltp_read_write` | 131.13ms | 144.59ms | 1.1× | 4.8% | PASS |
| ac_reads | `oltp_point_select` | 40.89ms | 40.21ms | 1.0× | 2.4% | PASS |
| ac_reads | `oltp_range_select` | 14.83ms | 13.71ms | 0.9× | 1.9% | PASS |
| ac_reads | `oltp_sum_range` | 12.30ms | 13.06ms | 1.1× | 2.1% | PASS |
| ac_reads | `oltp_order_range` | 2.52ms | 2.50ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_distinct_range` | 3.03ms | 2.98ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_index_scan` | 4.82ms | 5.21ms | 1.1× | 2.6% | PASS |
| ac_reads | `select_random_points` | 18.87ms | 20.30ms | 1.1× | 3.8% | PASS |
| ac_reads | `select_random_ranges` | 6.84ms | 6.83ms | 1.0× | 1.5% | PASS |
| ac_reads | `covering_index_scan` | 4.93ms | 4.72ms | 1.0× | 3.0% | PASS |
| ac_reads | `groupby_scan` | 23.08ms | 23.53ms | 1.0× | 1.0% | PASS |
| ac_reads | `index_join` | 6.59ms | 8.08ms | 1.2× | 1.6% | PASS |
| ac_reads | `index_join_scan` | 3.27ms | 4.36ms | 1.3× | 4.0% | PASS |
| ac_reads | `types_table_scan` | 737.96ms | 763.72ms | 1.0× | 3.3% | PASS |
| ac_reads | `table_scan` | 886.94ms | 864.80ms | 1.0× | 3.9% | PASS |
| ac_reads | `oltp_read_only` | 122.60ms | 118.44ms | 1.0× | 2.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.27ms | 55.84ms | 2.5× | 7.0% | PASS |
| ac_writes | `oltp_insert_ac` | 26.28ms | 67.34ms | 2.6× | 5.8% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.50ms | 73.61ms | 2.7× | 6.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.64ms | 61.54ms | 2.8× | 4.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.78ms | 67.41ms | 2.7× | 5.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.56ms | 71.16ms | 2.8× | 5.1% | PASS |
| ac_writes | `types_delete_insert_ac` | 27.57ms | 62.51ms | 2.3× | 9.8% | PASS |
| ac_writes | `oltp_read_write_ac` | 28.54ms | 76.08ms | 2.7× | 4.8% | PASS |

</details>

</details>

## Version-control latency

Wall time: 2m 1s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 90.66ms | 130.00ms | 69.7% | 0.5% | PASS |
| `status_dirty_many_tables` | 94.01ms | 130.00ms | 72.3% | 0.6% | PASS |
| `diff_regular_working_one_table` | 85.70ms | 120.00ms | 71.4% | 0.5% | PASS |
| `diff_regular_working_many_tables` | 98.87ms | 140.00ms | 70.6% | 0.6% | PASS |
| `diff_stat_working_many_tables` | 98.85ms | 140.00ms | 70.6% | 0.4% | PASS |
| `diff_schema_working_many_tables` | 99.55ms | 140.00ms | 71.1% | 0.5% | PASS |
| `branch_list_many_branches` | 18.87ms | 35.00ms | 53.9% | 1.5% | PASS |
| `branch_create_delete` | 21.09ms | 40.00ms | 52.7% | 1.5% | PASS |
| `checkout_branch_clean` | 56.52ms | 150.00ms | 37.7% | 1.3% | PASS |
| `merge_data_no_conflicts` | 25.71ms | 50.00ms | 51.4% | 1.3% | PASS |
| `merge_schema_no_conflicts` | 18.59ms | 35.00ms | 53.1% | 1.7% | PASS |
| `merge_data_conflicts` | 28.12ms | 180.00ms | 15.6% | 0.8% | PASS |
| `merge_data_conflicts_with_resolve` | 28.14ms | 180.00ms | 15.6% | 0.9% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
