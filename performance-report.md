# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-15 08:24 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/49483334923)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 7.93s | 7.93s | 1.0× | 2.4% | **PASS** |
| Writes | 1.53s | 2.58s | 1.7× | 2.2% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.64s | 8.04s | 0.9× | 1.9% | **PASS** |
| Writes | 4.00s | 4.09s | 1.0× | 4.1% | **PASS** |
| Autocommit writes | 781.07ms | 2.09s | 2.7× | 5.6% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.61s | 1.67s | 1.0× | 2.4% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.30s | 2.30s | 1.0× | 2.3% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.16s | 2.19s | 1.0× | 2.1% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.86s | 1.78s | 1.0× | 2.7% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 261.60ms | 443.15ms | 1.7× | 2.2% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 474.12ms | 798.14ms | 1.7× | 2.0% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 445.53ms | 761.61ms | 1.7× | 1.8% | **FAIL** |
| In-memory | Writes | compositepk | 8 | 55 | 346.44ms | 574.92ms | 1.7× | 2.3% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 1.75s | 1.69s | 1.0× | 2.3% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.47s | 2.34s | 0.9× | 1.4% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.24s | 2.14s | 1.0× | 1.8% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.18s | 1.86s | 0.9× | 2.5% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 725.46ms | 708.39ms | 1.0× | 3.9% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.30s | 1.28s | 1.0× | 4.0% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.10s | 1.16s | 1.1× | 4.0% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 877.67ms | 935.09ms | 1.1× | 5.3% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.63s | 1.67s | 1.0× | 2.6% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 2.35s | 2.35s | 1.0× | 1.9% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.16s | 2.19s | 1.0× | 2.0% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.79s | 1.78s | 1.0× | 2.7% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 170.94ms | 491.47ms | 2.9× | 4.4% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 187.70ms | 570.81ms | 3.0× | 19.4% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 224.76ms | 515.51ms | 2.3× | 5.4% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 197.65ms | 508.59ms | 2.6× | 5.6% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 15.27ms | 17.22ms | 1.1× | 2.5% | PASS |
| mem_reads | `oltp_range_select` | 6.20ms | 6.43ms | 1.0× | 3.3% | PASS |
| mem_reads | `oltp_sum_range` | 5.89ms | 6.58ms | 1.1× | 3.4% | PASS |
| mem_reads | `oltp_order_range` | 1.69ms | 1.74ms | 1.0× | 2.6% | PASS |
| mem_reads | `oltp_distinct_range` | 2.26ms | 2.32ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 2.58ms | 3.33ms | 1.3× | 2.5% | PASS |
| mem_reads | `select_random_points` | 8.67ms | 9.26ms | 1.1× | 3.8% | PASS |
| mem_reads | `select_random_ranges` | 2.21ms | 2.69ms | 1.2× | 1.5% | PASS |
| mem_reads | `covering_index_scan` | 2.48ms | 2.60ms | 1.1× | 1.8% | PASS |
| mem_reads | `groupby_scan` | 19.50ms | 20.26ms | 1.0× | 1.1% | PASS |
| mem_reads | `index_join` | 3.70ms | 5.14ms | 1.4× | 2.4% | PASS |
| mem_reads | `index_join_scan` | 2.52ms | 3.87ms | 1.5× | 3.2% | PASS |
| mem_reads | `types_table_scan` | 693.03ms | 716.97ms | 1.0× | 1.2% | PASS |
| mem_reads | `table_scan` | 786.24ms | 805.08ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_read_only` | 58.96ms | 63.61ms | 1.1× | 2.2% | PASS |
| mem_writes | `oltp_bulk_insert` | 104.15ms | 158.87ms | 1.5× | 1.4% | PASS |
| mem_writes | `oltp_insert` | 8.89ms | 16.98ms | 1.9× | 2.2% | PASS |
| mem_writes | `oltp_update_index` | 30.86ms | 59.66ms | 1.9× | 1.9% | PASS |
| mem_writes | `oltp_update_non_index` | 22.10ms | 38.03ms | 1.7× | 2.4% | PASS |
| mem_writes | `oltp_delete_insert` | 27.39ms | 47.31ms | 1.7× | 2.4% | PASS |
| mem_writes | `oltp_write_only` | 13.82ms | 31.62ms | 2.3× | 2.2% | PASS |
| mem_writes | `types_delete_insert` | 16.22ms | 25.42ms | 1.6× | 2.0% | PASS |
| mem_writes | `oltp_read_write` | 38.16ms | 65.27ms | 1.7× | 2.7% | PASS |
| file_reads | `oltp_point_select` | 68.98ms | 32.46ms | 0.5× | 2.1% | PASS |
| file_reads | `oltp_range_select` | 12.77ms | 8.49ms | 0.7× | 2.0% | PASS |
| file_reads | `oltp_sum_range` | 13.14ms | 9.28ms | 0.7× | 2.6% | PASS |
| file_reads | `oltp_order_range` | 2.57ms | 2.11ms | 0.8× | 2.3% | PASS |
| file_reads | `oltp_distinct_range` | 3.10ms | 2.66ms | 0.9× | 3.1% | PASS |
| file_reads | `oltp_index_scan` | 8.76ms | 5.38ms | 0.6× | 3.0% | PASS |
| file_reads | `select_random_points` | 13.82ms | 10.35ms | 0.7× | 2.5% | PASS |
| file_reads | `select_random_ranges` | 7.74ms | 4.04ms | 0.5× | 1.8% | PASS |
| file_reads | `covering_index_scan` | 8.19ms | 4.26ms | 0.5× | 3.0% | PASS |
| file_reads | `groupby_scan` | 19.20ms | 19.48ms | 1.0× | 1.6% | PASS |
| file_reads | `index_join` | 6.79ms | 5.74ms | 0.8× | 6.5% | PASS |
| file_reads | `index_join_scan` | 3.06ms | 3.88ms | 1.3× | 5.3% | PASS |
| file_reads | `types_table_scan` | 681.25ms | 706.52ms | 1.0× | 1.6% | PASS |
| file_reads | `table_scan` | 772.95ms | 791.98ms | 1.0× | 1.4% | PASS |
| file_reads | `oltp_read_only` | 130.53ms | 80.97ms | 0.6× | 2.2% | PASS |
| file_writes | `oltp_bulk_insert` | 139.86ms | 197.74ms | 1.4× | 1.4% | PASS |
| file_writes | `oltp_insert` | 19.67ms | 28.05ms | 1.4× | 1.3% | PASS |
| file_writes | `oltp_update_index` | 120.89ms | 108.15ms | 0.9× | 3.7% | PASS |
| file_writes | `oltp_update_non_index` | 100.47ms | 81.33ms | 0.8× | 4.3% | PASS |
| file_writes | `oltp_delete_insert` | 103.32ms | 91.94ms | 0.9× | 4.2% | PASS |
| file_writes | `oltp_write_only` | 80.49ms | 63.13ms | 0.8× | 4.3% | PASS |
| file_writes | `types_delete_insert` | 60.45ms | 39.82ms | 0.7× | 4.5% | PASS |
| file_writes | `oltp_read_write` | 100.31ms | 98.22ms | 1.0× | 0.3% | PASS |
| ac_reads | `oltp_point_select` | 32.23ms | 31.47ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_range_select` | 8.08ms | 7.89ms | 1.0× | 3.0% | PASS |
| ac_reads | `oltp_sum_range` | 7.70ms | 7.81ms | 1.0× | 2.5% | PASS |
| ac_reads | `oltp_order_range` | 1.97ms | 1.89ms | 1.0× | 2.6% | PASS |
| ac_reads | `oltp_distinct_range` | 2.40ms | 2.37ms | 1.0× | 2.1% | PASS |
| ac_reads | `oltp_index_scan` | 4.36ms | 4.57ms | 1.0× | 5.0% | PASS |
| ac_reads | `select_random_points` | 9.40ms | 9.69ms | 1.0× | 3.3% | PASS |
| ac_reads | `select_random_ranges` | 3.78ms | 3.83ms | 1.0× | 2.4% | PASS |
| ac_reads | `covering_index_scan` | 4.09ms | 3.79ms | 0.9× | 3.1% | PASS |
| ac_reads | `groupby_scan` | 18.26ms | 19.08ms | 1.0× | 2.6% | PASS |
| ac_reads | `index_join` | 4.73ms | 5.70ms | 1.2× | 3.1% | PASS |
| ac_reads | `index_join_scan` | 2.64ms | 3.74ms | 1.4× | 3.1% | PASS |
| ac_reads | `types_table_scan` | 672.74ms | 694.51ms | 1.0× | 1.4% | PASS |
| ac_reads | `table_scan` | 774.87ms | 789.34ms | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_read_only` | 83.30ms | 81.93ms | 1.0× | 2.1% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 19.63ms | 49.72ms | 2.5× | 4.2% | PASS |
| ac_writes | `oltp_insert_ac` | 22.07ms | 61.90ms | 2.8× | 4.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 22.87ms | 68.83ms | 3.0× | 3.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.00ms | 56.46ms | 2.8× | 4.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 21.48ms | 62.11ms | 2.9× | 4.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 21.41ms | 63.32ms | 3.0× | 3.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.79ms | 62.75ms | 3.2× | 4.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 23.69ms | 66.38ms | 2.8× | 4.3% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 29.64ms | 28.85ms | 1.0× | 2.8% | PASS |
| mem_reads | `oltp_range_select` | 15.66ms | 11.09ms | 0.7× | 2.8% | PASS |
| mem_reads | `oltp_sum_range` | 13.97ms | 10.97ms | 0.8× | 1.7% | PASS |
| mem_reads | `oltp_order_range` | 2.93ms | 2.60ms | 0.9× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 3.63ms | 3.42ms | 0.9× | 0.9% | PASS |
| mem_reads | `oltp_index_scan` | 3.23ms | 4.82ms | 1.5× | 1.7% | PASS |
| mem_reads | `select_random_points` | 19.37ms | 16.53ms | 0.9× | 5.1% | PASS |
| mem_reads | `select_random_ranges` | 2.91ms | 4.26ms | 1.5× | 1.3% | PASS |
| mem_reads | `covering_index_scan` | 3.31ms | 3.67ms | 1.1× | 2.6% | PASS |
| mem_reads | `groupby_scan` | 28.82ms | 28.60ms | 1.0× | 1.2% | PASS |
| mem_reads | `index_join` | 9.46ms | 7.67ms | 0.8× | 4.1% | PASS |
| mem_reads | `index_join_scan` | 3.31ms | 4.78ms | 1.4× | 3.5% | PASS |
| mem_reads | `types_table_scan` | 935.50ms | 985.08ms | 1.1× | 2.3% | PASS |
| mem_reads | `table_scan` | 1.12s | 1.08s | 1.0× | 3.1% | PASS |
| mem_reads | `oltp_read_only` | 113.80ms | 104.00ms | 0.9× | 2.2% | PASS |
| mem_writes | `oltp_bulk_insert` | 178.98ms | 277.49ms | 1.6× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 13.73ms | 30.28ms | 2.2× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 55.27ms | 119.52ms | 2.2× | 2.2% | PASS |
| mem_writes | `oltp_update_non_index` | 42.41ms | 71.40ms | 1.7× | 2.4% | PASS |
| mem_writes | `oltp_delete_insert` | 46.94ms | 88.93ms | 1.9× | 1.3% | PASS |
| mem_writes | `oltp_write_only` | 23.76ms | 51.94ms | 2.2× | 1.7% | PASS |
| mem_writes | `types_delete_insert` | 32.30ms | 44.07ms | 1.4× | 2.2% | PASS |
| mem_writes | `oltp_read_write` | 80.73ms | 114.52ms | 1.4× | 2.9% | PASS |
| file_reads | `oltp_point_select` | 98.34ms | 45.10ms | 0.5× | 1.2% | PASS |
| file_reads | `oltp_range_select` | 22.94ms | 12.78ms | 0.6× | 2.0% | PASS |
| file_reads | `oltp_sum_range` | 20.98ms | 12.72ms | 0.6× | 1.4% | PASS |
| file_reads | `oltp_order_range` | 3.68ms | 2.82ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_distinct_range` | 4.45ms | 3.65ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_index_scan` | 10.34ms | 6.73ms | 0.7× | 1.1% | PASS |
| file_reads | `select_random_points` | 26.52ms | 18.25ms | 0.7× | 3.1% | PASS |
| file_reads | `select_random_ranges` | 9.83ms | 5.94ms | 0.6× | 0.9% | PASS |
| file_reads | `covering_index_scan` | 10.60ms | 5.62ms | 0.5× | 1.2% | PASS |
| file_reads | `groupby_scan` | 29.44ms | 28.81ms | 1.0× | 0.9% | PASS |
| file_reads | `index_join` | 13.34ms | 8.93ms | 0.7× | 1.6% | PASS |
| file_reads | `index_join_scan` | 4.14ms | 5.07ms | 1.2× | 2.1% | PASS |
| file_reads | `types_table_scan` | 918.82ms | 979.76ms | 1.1× | 1.6% | PASS |
| file_reads | `table_scan` | 1.09s | 1.08s | 1.0× | 3.4% | PASS |
| file_reads | `oltp_read_only` | 215.31ms | 129.23ms | 0.6× | 1.5% | PASS |
| file_writes | `oltp_bulk_insert` | 266.10ms | 354.20ms | 1.3× | 5.7% | PASS |
| file_writes | `oltp_insert` | 33.81ms | 55.74ms | 1.6× | 4.2% | PASS |
| file_writes | `oltp_update_index` | 181.50ms | 207.25ms | 1.1× | 4.8% | PASS |
| file_writes | `oltp_update_non_index` | 157.04ms | 136.59ms | 0.9× | 2.7% | PASS |
| file_writes | `oltp_delete_insert` | 192.02ms | 159.16ms | 0.8× | 2.4% | PASS |
| file_writes | `oltp_write_only` | 130.48ms | 111.03ms | 0.9× | 4.0% | PASS |
| file_writes | `types_delete_insert` | 151.82ms | 88.47ms | 0.6× | 3.9% | PASS |
| file_writes | `oltp_read_write` | 187.17ms | 171.05ms | 0.9× | 3.9% | PASS |
| ac_reads | `oltp_point_select` | 51.38ms | 45.42ms | 0.9× | 1.9% | PASS |
| ac_reads | `oltp_range_select` | 17.30ms | 12.83ms | 0.7× | 2.2% | PASS |
| ac_reads | `oltp_sum_range` | 16.46ms | 12.93ms | 0.8× | 1.9% | PASS |
| ac_reads | `oltp_order_range` | 3.24ms | 2.82ms | 0.9× | 0.7% | PASS |
| ac_reads | `oltp_distinct_range` | 3.99ms | 3.66ms | 0.9× | 0.7% | PASS |
| ac_reads | `oltp_index_scan` | 5.74ms | 6.73ms | 1.2× | 1.2% | PASS |
| ac_reads | `select_random_points` | 21.64ms | 18.16ms | 0.8× | 3.1% | PASS |
| ac_reads | `select_random_ranges` | 5.16ms | 5.95ms | 1.2× | 1.0% | PASS |
| ac_reads | `covering_index_scan` | 5.93ms | 5.60ms | 0.9× | 1.2% | PASS |
| ac_reads | `groupby_scan` | 29.05ms | 28.95ms | 1.0× | 1.1% | PASS |
| ac_reads | `index_join` | 11.21ms | 9.01ms | 0.8× | 2.2% | PASS |
| ac_reads | `index_join_scan` | 3.70ms | 5.16ms | 1.4× | 2.5% | PASS |
| ac_reads | `types_table_scan` | 945.24ms | 991.46ms | 1.0× | 2.6% | PASS |
| ac_reads | `table_scan` | 1.08s | 1.07s | 1.0× | 2.7% | PASS |
| ac_reads | `oltp_read_only` | 148.88ms | 130.47ms | 0.9× | 1.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 19.55ms | 53.52ms | 2.7× | 12.8% | PASS |
| ac_writes | `oltp_insert_ac` | 24.41ms | 72.95ms | 3.0× | 31.8% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.75ms | 86.86ms | 3.2× | 18.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 19.40ms | 70.49ms | 3.6× | 20.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.26ms | 73.47ms | 3.2× | 19.5% | PASS |
| ac_writes | `oltp_write_only_ac` | 22.57ms | 68.68ms | 3.0× | 19.3% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.27ms | 66.86ms | 3.1× | 22.8% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.50ms | 77.98ms | 2.6× | 17.6% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 29.18ms | 27.66ms | 0.9× | 1.9% | PASS |
| mem_reads | `oltp_range_select` | 11.88ms | 9.82ms | 0.8× | 2.1% | PASS |
| mem_reads | `oltp_sum_range` | 11.69ms | 9.85ms | 0.8× | 3.1% | PASS |
| mem_reads | `oltp_order_range` | 2.58ms | 2.39ms | 0.9× | 2.4% | PASS |
| mem_reads | `oltp_distinct_range` | 3.16ms | 2.91ms | 0.9× | 2.3% | PASS |
| mem_reads | `oltp_index_scan` | 3.12ms | 4.98ms | 1.6× | 2.8% | PASS |
| mem_reads | `select_random_points` | 19.28ms | 16.45ms | 0.9× | 1.7% | PASS |
| mem_reads | `select_random_ranges` | 2.79ms | 4.12ms | 1.5× | 1.6% | PASS |
| mem_reads | `covering_index_scan` | 2.81ms | 3.87ms | 1.4× | 2.1% | PASS |
| mem_reads | `groupby_scan` | 25.96ms | 24.93ms | 1.0× | 1.2% | PASS |
| mem_reads | `index_join` | 9.53ms | 8.56ms | 0.9× | 2.8% | PASS |
| mem_reads | `index_join_scan` | 3.50ms | 5.85ms | 1.7× | 4.5% | PASS |
| mem_reads | `types_table_scan` | 903.55ms | 943.29ms | 1.0× | 1.1% | PASS |
| mem_reads | `table_scan` | 1.02s | 1.03s | 1.0× | 2.0% | PASS |
| mem_reads | `oltp_read_only` | 106.56ms | 93.67ms | 0.9× | 2.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 163.38ms | 252.47ms | 1.5× | 1.3% | PASS |
| mem_writes | `oltp_insert` | 12.88ms | 29.73ms | 2.3× | 1.0% | FAIL |
| mem_writes | `oltp_update_index` | 56.97ms | 122.22ms | 2.1× | 2.9% | PASS |
| mem_writes | `oltp_update_non_index` | 41.85ms | 68.62ms | 1.6× | 2.3% | PASS |
| mem_writes | `oltp_delete_insert` | 42.00ms | 85.08ms | 2.0× | 1.5% | PASS |
| mem_writes | `oltp_write_only` | 22.86ms | 52.22ms | 2.3× | 1.7% | PASS |
| mem_writes | `types_delete_insert` | 30.78ms | 44.08ms | 1.4× | 1.9% | PASS |
| mem_writes | `oltp_read_write` | 74.82ms | 107.19ms | 1.4× | 2.8% | PASS |
| file_reads | `oltp_point_select` | 92.78ms | 43.61ms | 0.5× | 1.8% | PASS |
| file_reads | `oltp_range_select` | 18.41ms | 11.39ms | 0.6× | 2.0% | PASS |
| file_reads | `oltp_sum_range` | 18.76ms | 11.88ms | 0.6× | 1.9% | PASS |
| file_reads | `oltp_order_range` | 3.39ms | 2.58ms | 0.8× | 1.8% | PASS |
| file_reads | `oltp_distinct_range` | 3.98ms | 3.19ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_index_scan` | 9.88ms | 6.62ms | 0.7× | 1.8% | PASS |
| file_reads | `select_random_points` | 24.37ms | 17.00ms | 0.7× | 2.7% | PASS |
| file_reads | `select_random_ranges` | 8.97ms | 5.71ms | 0.6× | 1.7% | PASS |
| file_reads | `covering_index_scan` | 9.66ms | 5.40ms | 0.6× | 1.4% | PASS |
| file_reads | `groupby_scan` | 26.18ms | 24.26ms | 0.9× | 1.3% | PASS |
| file_reads | `index_join` | 12.95ms | 8.50ms | 0.7× | 2.6% | PASS |
| file_reads | `index_join_scan` | 3.87ms | 5.04ms | 1.3× | 3.0% | PASS |
| file_reads | `types_table_scan` | 843.65ms | 894.72ms | 1.1× | 1.9% | PASS |
| file_reads | `table_scan` | 977.42ms | 995.58ms | 1.0× | 1.7% | PASS |
| file_reads | `oltp_read_only` | 180.72ms | 107.89ms | 0.6× | 2.2% | PASS |
| file_writes | `oltp_bulk_insert` | 228.95ms | 310.71ms | 1.4× | 3.6% | PASS |
| file_writes | `oltp_insert` | 23.56ms | 52.37ms | 2.2× | 8.9% | PASS |
| file_writes | `oltp_update_index` | 155.10ms | 195.50ms | 1.3× | 3.1% | PASS |
| file_writes | `oltp_update_non_index` | 134.66ms | 128.60ms | 1.0× | 3.6% | PASS |
| file_writes | `oltp_delete_insert` | 161.62ms | 143.62ms | 0.9× | 3.5% | PASS |
| file_writes | `oltp_write_only` | 113.89ms | 99.22ms | 0.9× | 5.6% | PASS |
| file_writes | `types_delete_insert` | 116.99ms | 79.40ms | 0.7× | 5.7% | PASS |
| file_writes | `oltp_read_write` | 160.99ms | 148.98ms | 0.9× | 4.4% | PASS |
| ac_reads | `oltp_point_select` | 47.84ms | 42.36ms | 0.9× | 2.5% | PASS |
| ac_reads | `oltp_range_select` | 14.54ms | 11.63ms | 0.8× | 2.6% | PASS |
| ac_reads | `oltp_sum_range` | 13.83ms | 11.47ms | 0.8× | 2.2% | PASS |
| ac_reads | `oltp_order_range` | 2.97ms | 2.56ms | 0.9× | 1.4% | PASS |
| ac_reads | `oltp_distinct_range` | 3.57ms | 3.14ms | 0.9× | 1.4% | PASS |
| ac_reads | `oltp_index_scan` | 5.70ms | 6.54ms | 1.1× | 1.9% | PASS |
| ac_reads | `select_random_points` | 20.89ms | 17.76ms | 0.9× | 4.1% | PASS |
| ac_reads | `select_random_ranges` | 4.89ms | 5.66ms | 1.2× | 1.8% | PASS |
| ac_reads | `covering_index_scan` | 5.60ms | 5.51ms | 1.0× | 1.9% | PASS |
| ac_reads | `groupby_scan` | 26.16ms | 24.74ms | 0.9× | 1.3% | PASS |
| ac_reads | `index_join` | 11.10ms | 8.62ms | 0.8× | 2.8% | PASS |
| ac_reads | `index_join_scan` | 3.52ms | 4.96ms | 1.4× | 3.6% | PASS |
| ac_reads | `types_table_scan` | 852.86ms | 901.37ms | 1.1× | 1.4% | PASS |
| ac_reads | `table_scan` | 1.01s | 1.03s | 1.0× | 2.0% | PASS |
| ac_reads | `oltp_read_only` | 138.03ms | 117.57ms | 0.9× | 2.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 27.00ms | 52.30ms | 1.9× | 3.5% | PASS |
| ac_writes | `oltp_insert_ac` | 29.83ms | 64.24ms | 2.2× | 5.8% | PASS |
| ac_writes | `oltp_update_index_ac` | 30.41ms | 74.12ms | 2.4× | 4.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 25.31ms | 59.33ms | 2.3× | 6.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 29.29ms | 68.91ms | 2.4× | 6.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 28.38ms | 66.62ms | 2.3× | 5.1% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.30ms | 58.81ms | 2.6× | 3.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 32.25ms | 71.17ms | 2.2× | 6.6% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.66ms | 22.41ms | 1.1× | 2.9% | PASS |
| mem_reads | `oltp_range_select` | 10.24ms | 11.08ms | 1.1× | 4.9% | PASS |
| mem_reads | `oltp_sum_range` | 10.13ms | 10.93ms | 1.1× | 3.2% | PASS |
| mem_reads | `oltp_order_range` | 2.21ms | 2.23ms | 1.0× | 2.1% | PASS |
| mem_reads | `oltp_distinct_range` | 2.64ms | 2.69ms | 1.0× | 2.4% | PASS |
| mem_reads | `oltp_index_scan` | 2.63ms | 3.38ms | 1.3× | 2.1% | PASS |
| mem_reads | `select_random_points` | 14.58ms | 17.57ms | 1.2× | 3.1% | PASS |
| mem_reads | `select_random_ranges` | 4.15ms | 4.75ms | 1.1× | 3.0% | PASS |
| mem_reads | `covering_index_scan` | 2.26ms | 2.28ms | 1.0× | 2.3% | PASS |
| mem_reads | `groupby_scan` | 21.16ms | 22.09ms | 1.0× | 2.7% | PASS |
| mem_reads | `index_join` | 4.74ms | 5.96ms | 1.3× | 2.6% | PASS |
| mem_reads | `index_join_scan` | 2.46ms | 4.15ms | 1.7× | 9.2% | PASS |
| mem_reads | `types_table_scan` | 727.34ms | 753.92ms | 1.0× | 2.2% | PASS |
| mem_reads | `table_scan` | 947.49ms | 829.22ms | 0.9× | 3.1% | PASS |
| mem_reads | `oltp_read_only` | 89.41ms | 91.50ms | 1.0× | 2.5% | PASS |
| mem_writes | `oltp_bulk_insert` | 137.23ms | 195.94ms | 1.4× | 1.9% | PASS |
| mem_writes | `oltp_insert` | 10.80ms | 21.62ms | 2.0× | 1.8% | PASS |
| mem_writes | `oltp_update_index` | 42.72ms | 84.38ms | 2.0× | 2.6% | PASS |
| mem_writes | `oltp_update_non_index` | 32.66ms | 53.07ms | 1.6× | 3.0% | PASS |
| mem_writes | `oltp_delete_insert` | 30.02ms | 60.17ms | 2.0× | 2.3% | PASS |
| mem_writes | `oltp_write_only` | 16.82ms | 37.99ms | 2.3× | 2.1% | PASS |
| mem_writes | `types_delete_insert` | 20.28ms | 32.78ms | 1.6× | 2.8% | PASS |
| mem_writes | `oltp_read_write` | 55.91ms | 88.97ms | 1.6× | 2.3% | PASS |
| file_reads | `oltp_point_select` | 75.05ms | 38.28ms | 0.5× | 3.5% | PASS |
| file_reads | `oltp_range_select` | 17.35ms | 13.29ms | 0.8× | 2.0% | PASS |
| file_reads | `oltp_sum_range` | 16.17ms | 12.92ms | 0.8× | 2.3% | PASS |
| file_reads | `oltp_order_range` | 2.93ms | 2.47ms | 0.8× | 1.5% | PASS |
| file_reads | `oltp_distinct_range` | 3.38ms | 2.90ms | 0.9× | 2.6% | PASS |
| file_reads | `oltp_index_scan` | 8.46ms | 4.94ms | 0.6× | 2.5% | PASS |
| file_reads | `select_random_points` | 21.91ms | 19.93ms | 0.9× | 3.3% | PASS |
| file_reads | `select_random_ranges` | 9.79ms | 6.42ms | 0.7× | 1.9% | PASS |
| file_reads | `covering_index_scan` | 8.02ms | 4.38ms | 0.5× | 3.9% | PASS |
| file_reads | `groupby_scan` | 21.99ms | 22.22ms | 1.0× | 1.2% | PASS |
| file_reads | `index_join` | 7.79ms | 6.61ms | 0.8× | 2.9% | PASS |
| file_reads | `index_join_scan` | 3.30ms | 4.10ms | 1.2× | 3.5% | PASS |
| file_reads | `types_table_scan` | 782.98ms | 748.39ms | 1.0× | 2.7% | PASS |
| file_reads | `table_scan` | 1.03s | 860.77ms | 0.8× | 1.4% | PASS |
| file_reads | `oltp_read_only` | 170.84ms | 115.76ms | 0.7× | 1.9% | PASS |
| file_writes | `oltp_bulk_insert` | 189.38ms | 250.49ms | 1.3× | 2.0% | PASS |
| file_writes | `oltp_insert` | 19.41ms | 35.70ms | 1.8× | 8.4% | PASS |
| file_writes | `oltp_update_index` | 145.73ms | 148.92ms | 1.0× | 3.5% | PASS |
| file_writes | `oltp_update_non_index` | 120.25ms | 98.80ms | 0.8× | 7.4% | PASS |
| file_writes | `oltp_delete_insert` | 120.45ms | 116.31ms | 1.0× | 4.8% | PASS |
| file_writes | `oltp_write_only` | 89.77ms | 87.94ms | 1.0× | 5.9% | PASS |
| file_writes | `types_delete_insert` | 72.55ms | 66.60ms | 0.9× | 7.1% | PASS |
| file_writes | `oltp_read_write` | 120.13ms | 130.33ms | 1.1× | 3.6% | PASS |
| ac_reads | `oltp_point_select` | 37.32ms | 36.89ms | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_range_select` | 13.29ms | 12.78ms | 1.0× | 3.7% | PASS |
| ac_reads | `oltp_sum_range` | 12.36ms | 12.52ms | 1.0× | 2.7% | PASS |
| ac_reads | `oltp_order_range` | 2.42ms | 2.39ms | 1.0× | 2.6% | PASS |
| ac_reads | `oltp_distinct_range` | 3.01ms | 2.90ms | 1.0× | 2.4% | PASS |
| ac_reads | `oltp_index_scan` | 5.33ms | 5.73ms | 1.1× | 2.2% | PASS |
| ac_reads | `select_random_points` | 19.57ms | 20.26ms | 1.0× | 2.7% | PASS |
| ac_reads | `select_random_ranges` | 6.37ms | 6.46ms | 1.0× | 3.2% | PASS |
| ac_reads | `covering_index_scan` | 4.15ms | 3.86ms | 0.9× | 2.8% | PASS |
| ac_reads | `groupby_scan` | 21.73ms | 22.77ms | 1.0× | 2.0% | PASS |
| ac_reads | `index_join` | 5.96ms | 6.93ms | 1.2× | 4.3% | PASS |
| ac_reads | `index_join_scan` | 3.20ms | 4.38ms | 1.4× | 5.2% | PASS |
| ac_reads | `types_table_scan` | 699.90ms | 722.00ms | 1.0× | 2.1% | PASS |
| ac_reads | `table_scan` | 841.52ms | 812.50ms | 1.0× | 3.3% | PASS |
| ac_reads | `oltp_read_only` | 110.81ms | 108.83ms | 1.0× | 1.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.57ms | 50.44ms | 2.3× | 4.7% | PASS |
| ac_writes | `oltp_insert_ac` | 25.76ms | 66.24ms | 2.6× | 8.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.10ms | 70.14ms | 2.6× | 5.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.20ms | 61.40ms | 2.9× | 5.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.21ms | 66.42ms | 2.7× | 7.3% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.70ms | 64.58ms | 2.6× | 4.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 25.29ms | 57.33ms | 2.3× | 10.7% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.83ms | 72.05ms | 2.6× | 4.9% | PASS |

</details>

</details>

## Version-control latency

Wall time: 2m 0s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 90.39ms | 130.00ms | 69.5% | 0.4% | PASS |
| `status_dirty_many_tables` | 93.46ms | 130.00ms | 71.9% | 0.3% | PASS |
| `diff_regular_working_one_table` | 85.88ms | 120.00ms | 71.6% | 0.4% | PASS |
| `diff_regular_working_many_tables` | 98.54ms | 140.00ms | 70.4% | 0.4% | PASS |
| `diff_stat_working_many_tables` | 98.57ms | 140.00ms | 70.4% | 0.3% | PASS |
| `diff_schema_working_many_tables` | 99.42ms | 140.00ms | 71.0% | 0.4% | PASS |
| `branch_list_many_branches` | 18.80ms | 35.00ms | 53.7% | 1.1% | PASS |
| `branch_create_delete` | 21.07ms | 40.00ms | 52.7% | 1.2% | PASS |
| `checkout_branch_clean` | 56.10ms | 150.00ms | 37.4% | 0.7% | PASS |
| `merge_data_no_conflicts` | 25.28ms | 50.00ms | 50.6% | 1.6% | PASS |
| `merge_schema_no_conflicts` | 18.06ms | 35.00ms | 51.6% | 1.2% | PASS |
| `merge_data_conflicts` | 27.99ms | 180.00ms | 15.6% | 0.9% | PASS |
| `merge_data_conflicts_with_resolve` | 28.05ms | 180.00ms | 15.6% | 0.8% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
