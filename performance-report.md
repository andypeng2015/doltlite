# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-03 13:20 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/47100423384)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.04s | 8.53s | 1.1× | 2.1% | **PASS** |
| Writes | 1.59s | 2.72s | 1.7× | 1.9% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.70s | 8.65s | 1.0× | 1.9% | **PASS** |
| Writes | 3.73s | 4.03s | 1.1× | 3.6% | **FAIL** |
| Autocommit writes | 721.78ms | 2.06s | 2.9× | 7.1% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 2.48s | 2.69s | 1.1× | 1.7% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.73s | 1.78s | 1.0× | 2.5% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.15s | 2.29s | 1.1× | 1.5% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.68s | 1.77s | 1.1× | 2.6% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 437.72ms | 764.49ms | 1.7× | 1.5% | **FAIL** |
| In-memory | Writes | textpk | 8 | 55 | 351.31ms | 605.57ms | 1.7× | 2.0% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 458.32ms | 783.71ms | 1.7× | 1.9% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 344.22ms | 563.07ms | 1.6× | 2.2% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 2.64s | 2.73s | 1.0× | 1.4% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 1.87s | 1.81s | 1.0× | 2.2% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.33s | 2.30s | 1.0× | 1.1% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 1.86s | 1.81s | 1.0× | 2.3% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 612.01ms | 845.48ms | 1.4× | 1.8% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.09s | 1.06s | 1.0× | 5.1% | **FAIL** |
| File-backed | Writes | blobpk | 8 | 55 | 1.15s | 1.22s | 1.1× | 3.6% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 873.87ms | 900.83ms | 1.0× | 4.2% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 2.53s | 2.79s | 1.1× | 1.4% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 2.01s | 1.93s | 1.0× | 2.7% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.19s | 2.30s | 1.1× | 1.3% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.77s | 1.83s | 1.0× | 2.4% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 188.82ms | 602.76ms | 3.2× | 7.7% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 177.52ms | 472.54ms | 2.7× | 6.4% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 157.71ms | 480.28ms | 3.0× | 9.6% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 197.73ms | 503.94ms | 2.5× | 4.6% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.35ms | 30.31ms | 1.2× | 2.2% | PASS |
| mem_reads | `oltp_range_select` | 11.45ms | 11.79ms | 1.0× | 2.2% | PASS |
| mem_reads | `oltp_sum_range` | 9.55ms | 11.28ms | 1.2× | 1.7% | PASS |
| mem_reads | `oltp_order_range` | 2.71ms | 2.96ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 3.65ms | 4.09ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.87ms | 5.31ms | 1.4× | 2.0% | PASS |
| mem_reads | `select_random_points` | 10.22ms | 11.20ms | 1.1× | 2.1% | PASS |
| mem_reads | `select_random_ranges` | 3.07ms | 4.01ms | 1.3× | 1.5% | PASS |
| mem_reads | `covering_index_scan` | 4.28ms | 4.67ms | 1.1× | 2.9% | PASS |
| mem_reads | `groupby_scan` | 30.93ms | 33.67ms | 1.1× | 0.9% | PASS |
| mem_reads | `index_join` | 5.76ms | 8.21ms | 1.4× | 3.1% | PASS |
| mem_reads | `index_join_scan` | 3.24ms | 4.67ms | 1.4× | 1.7% | PASS |
| mem_reads | `types_table_scan` | 1.05s | 1.17s | 1.1× | 1.4% | PASS |
| mem_reads | `table_scan` | 1.21s | 1.27s | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_read_only` | 106.07ms | 121.27ms | 1.1× | 1.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 175.80ms | 276.91ms | 1.6× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 14.96ms | 28.56ms | 1.9× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 50.24ms | 102.26ms | 2.0× | 1.5% | PASS |
| mem_writes | `oltp_update_non_index` | 34.95ms | 64.83ms | 1.9× | 1.9% | PASS |
| mem_writes | `oltp_delete_insert` | 44.55ms | 80.11ms | 1.8× | 1.6% | PASS |
| mem_writes | `oltp_write_only` | 22.15ms | 51.25ms | 2.3× | 1.7% | FAIL |
| mem_writes | `types_delete_insert` | 24.38ms | 41.57ms | 1.7× | 1.2% | PASS |
| mem_writes | `oltp_read_write` | 70.69ms | 118.98ms | 1.7× | 2.3% | PASS |
| file_reads | `oltp_point_select` | 93.84ms | 47.98ms | 0.5× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 18.51ms | 13.64ms | 0.7× | 1.6% | PASS |
| file_reads | `oltp_sum_range` | 16.63ms | 13.30ms | 0.8× | 1.5% | PASS |
| file_reads | `oltp_order_range` | 3.54ms | 3.26ms | 0.9× | 2.4% | PASS |
| file_reads | `oltp_distinct_range` | 4.52ms | 4.38ms | 1.0× | 2.1% | PASS |
| file_reads | `oltp_index_scan` | 11.12ms | 7.41ms | 0.7× | 1.2% | PASS |
| file_reads | `select_random_points` | 17.42ms | 12.89ms | 0.7× | 1.9% | PASS |
| file_reads | `select_random_ranges` | 10.06ms | 5.82ms | 0.6× | 1.4% | PASS |
| file_reads | `covering_index_scan` | 11.39ms | 6.34ms | 0.6× | 1.6% | PASS |
| file_reads | `groupby_scan` | 31.56ms | 33.71ms | 1.1× | 0.9% | PASS |
| file_reads | `index_join` | 9.81ms | 9.57ms | 1.0× | 1.8% | PASS |
| file_reads | `index_join_scan` | 4.18ms | 4.92ms | 1.2× | 1.3% | PASS |
| file_reads | `types_table_scan` | 1.03s | 1.16s | 1.1× | 0.8% | PASS |
| file_reads | `table_scan` | 1.17s | 1.26s | 1.1× | 0.9% | PASS |
| file_reads | `oltp_read_only` | 204.98ms | 147.05ms | 0.7× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 192.09ms | 286.52ms | 1.5× | 1.4% | PASS |
| file_writes | `oltp_insert` | 21.89ms | 31.96ms | 1.5× | 2.2% | PASS |
| file_writes | `oltp_update_index` | 80.91ms | 118.97ms | 1.5× | 1.5% | PASS |
| file_writes | `oltp_update_non_index` | 60.20ms | 79.11ms | 1.3× | 2.0% | PASS |
| file_writes | `oltp_delete_insert` | 69.41ms | 93.56ms | 1.3× | 1.6% | PASS |
| file_writes | `oltp_write_only` | 46.65ms | 60.50ms | 1.3× | 1.7% | PASS |
| file_writes | `types_delete_insert` | 40.93ms | 45.09ms | 1.1× | 2.5% | PASS |
| file_writes | `oltp_read_write` | 99.94ms | 129.76ms | 1.3× | 1.9% | PASS |
| ac_reads | `oltp_point_select` | 47.36ms | 48.44ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_range_select` | 13.96ms | 13.63ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_sum_range` | 12.38ms | 13.46ms | 1.1× | 2.1% | PASS |
| ac_reads | `oltp_order_range` | 3.14ms | 3.25ms | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_distinct_range` | 4.11ms | 4.38ms | 1.1× | 2.2% | PASS |
| ac_reads | `oltp_index_scan` | 6.53ms | 7.34ms | 1.1× | 1.1% | PASS |
| ac_reads | `select_random_points` | 12.87ms | 13.05ms | 1.0× | 1.7% | PASS |
| ac_reads | `select_random_ranges` | 5.56ms | 5.82ms | 1.0× | 1.1% | PASS |
| ac_reads | `covering_index_scan` | 6.84ms | 6.38ms | 0.9× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 31.12ms | 33.87ms | 1.1× | 0.8% | PASS |
| ac_reads | `index_join` | 7.44ms | 9.60ms | 1.3× | 1.6% | PASS |
| ac_reads | `index_join_scan` | 3.68ms | 4.95ms | 1.3× | 1.9% | PASS |
| ac_reads | `types_table_scan` | 1.04s | 1.19s | 1.1× | 0.6% | PASS |
| ac_reads | `table_scan` | 1.19s | 1.28s | 1.1× | 1.9% | PASS |
| ac_reads | `oltp_read_only` | 142.63ms | 149.00ms | 1.0× | 1.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.22ms | 62.53ms | 2.9× | 7.8% | PASS |
| ac_writes | `oltp_insert_ac` | 22.91ms | 73.20ms | 3.2× | 8.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.55ms | 85.82ms | 3.4× | 5.8% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.16ms | 68.18ms | 3.2× | 7.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.80ms | 78.12ms | 3.4× | 6.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.10ms | 79.29ms | 3.3× | 8.7% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.44ms | 71.53ms | 3.3× | 9.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.64ms | 84.09ms | 2.8× | 7.0% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 23.39ms | 22.73ms | 1.0× | 3.0% | PASS |
| mem_reads | `oltp_range_select` | 11.43ms | 8.80ms | 0.8× | 3.7% | PASS |
| mem_reads | `oltp_sum_range` | 10.85ms | 8.76ms | 0.8× | 2.8% | PASS |
| mem_reads | `oltp_order_range` | 2.29ms | 2.01ms | 0.9× | 1.9% | PASS |
| mem_reads | `oltp_distinct_range` | 2.85ms | 2.53ms | 0.9× | 1.3% | PASS |
| mem_reads | `oltp_index_scan` | 2.67ms | 4.31ms | 1.6× | 2.5% | PASS |
| mem_reads | `select_random_points` | 17.23ms | 14.94ms | 0.9× | 4.3% | PASS |
| mem_reads | `select_random_ranges` | 2.53ms | 3.54ms | 1.4× | 2.2% | PASS |
| mem_reads | `covering_index_scan` | 2.36ms | 3.12ms | 1.3× | 4.8% | PASS |
| mem_reads | `groupby_scan` | 22.95ms | 21.40ms | 0.9× | 2.2% | PASS |
| mem_reads | `index_join` | 8.69ms | 7.18ms | 0.8× | 4.4% | PASS |
| mem_reads | `index_join_scan` | 2.99ms | 4.85ms | 1.6× | 3.0% | PASS |
| mem_reads | `types_table_scan` | 720.30ms | 755.78ms | 1.0× | 1.7% | PASS |
| mem_reads | `table_scan` | 821.06ms | 845.50ms | 1.0× | 1.8% | PASS |
| mem_reads | `oltp_read_only` | 82.01ms | 76.03ms | 0.9× | 2.1% | PASS |
| mem_writes | `oltp_bulk_insert` | 135.23ms | 209.43ms | 1.5× | 1.9% | PASS |
| mem_writes | `oltp_insert` | 10.21ms | 23.16ms | 2.3× | 1.9% | PASS |
| mem_writes | `oltp_update_index` | 41.40ms | 90.96ms | 2.2× | 2.1% | PASS |
| mem_writes | `oltp_update_non_index` | 31.69ms | 56.06ms | 1.8× | 2.7% | PASS |
| mem_writes | `oltp_delete_insert` | 33.92ms | 66.48ms | 2.0× | 1.9% | PASS |
| mem_writes | `oltp_write_only` | 17.85ms | 40.23ms | 2.3× | 2.5% | PASS |
| mem_writes | `types_delete_insert` | 24.40ms | 34.59ms | 1.4× | 3.2% | PASS |
| mem_writes | `oltp_read_write` | 56.62ms | 84.66ms | 1.5× | 1.8% | PASS |
| file_reads | `oltp_point_select` | 76.23ms | 36.24ms | 0.5× | 2.3% | PASS |
| file_reads | `oltp_range_select` | 16.64ms | 10.13ms | 0.6× | 2.4% | PASS |
| file_reads | `oltp_sum_range` | 16.26ms | 10.24ms | 0.6× | 2.2% | PASS |
| file_reads | `oltp_order_range` | 2.96ms | 2.22ms | 0.8× | 1.8% | PASS |
| file_reads | `oltp_distinct_range` | 3.60ms | 2.75ms | 0.8× | 1.7% | PASS |
| file_reads | `oltp_index_scan` | 8.44ms | 5.89ms | 0.7× | 1.5% | PASS |
| file_reads | `select_random_points` | 24.44ms | 16.59ms | 0.7× | 3.7% | PASS |
| file_reads | `select_random_ranges` | 8.01ms | 5.04ms | 0.6× | 2.1% | PASS |
| file_reads | `covering_index_scan` | 8.59ms | 4.88ms | 0.6× | 2.2% | PASS |
| file_reads | `groupby_scan` | 24.57ms | 22.19ms | 0.9× | 1.5% | PASS |
| file_reads | `index_join` | 12.34ms | 8.02ms | 0.7× | 3.7% | PASS |
| file_reads | `index_join_scan` | 3.60ms | 4.78ms | 1.3× | 2.6% | PASS |
| file_reads | `types_table_scan` | 721.81ms | 763.48ms | 1.1× | 1.9% | PASS |
| file_reads | `table_scan` | 795.85ms | 825.46ms | 1.0× | 1.9% | PASS |
| file_reads | `oltp_read_only` | 150.02ms | 91.17ms | 0.6× | 2.2% | PASS |
| file_writes | `oltp_bulk_insert` | 215.53ms | 278.76ms | 1.3× | 5.0% | PASS |
| file_writes | `oltp_insert` | 19.90ms | 47.81ms | 2.4× | 2.3% | FAIL |
| file_writes | `oltp_update_index` | 154.86ms | 173.31ms | 1.1× | 7.3% | PASS |
| file_writes | `oltp_update_non_index` | 131.63ms | 117.41ms | 0.9× | 4.3% | PASS |
| file_writes | `oltp_delete_insert` | 165.96ms | 137.90ms | 0.8× | 5.1% | PASS |
| file_writes | `oltp_write_only` | 111.56ms | 88.74ms | 0.8× | 4.6% | PASS |
| file_writes | `types_delete_insert` | 131.25ms | 73.62ms | 0.6× | 10.8% | PASS |
| file_writes | `oltp_read_write` | 160.80ms | 137.78ms | 0.9× | 5.8% | PASS |
| ac_reads | `oltp_point_select` | 41.87ms | 37.02ms | 0.9× | 3.2% | PASS |
| ac_reads | `oltp_range_select` | 13.62ms | 10.31ms | 0.8× | 2.7% | PASS |
| ac_reads | `oltp_sum_range` | 13.77ms | 10.69ms | 0.8× | 3.7% | PASS |
| ac_reads | `oltp_order_range` | 2.74ms | 2.30ms | 0.8× | 1.7% | PASS |
| ac_reads | `oltp_distinct_range` | 3.27ms | 2.78ms | 0.8× | 2.2% | PASS |
| ac_reads | `oltp_index_scan` | 4.96ms | 5.90ms | 1.2× | 1.6% | PASS |
| ac_reads | `select_random_points` | 18.23ms | 15.45ms | 0.8× | 2.8% | PASS |
| ac_reads | `select_random_ranges` | 4.44ms | 5.00ms | 1.1× | 1.6% | PASS |
| ac_reads | `covering_index_scan` | 4.61ms | 4.67ms | 1.0× | 2.4% | PASS |
| ac_reads | `groupby_scan` | 22.39ms | 20.54ms | 0.9× | 1.9% | PASS |
| ac_reads | `index_join` | 9.74ms | 7.60ms | 0.8× | 3.7% | PASS |
| ac_reads | `index_join_scan` | 3.22ms | 4.64ms | 1.4× | 2.4% | PASS |
| ac_reads | `types_table_scan` | 783.55ms | 784.69ms | 1.0× | 2.8% | PASS |
| ac_reads | `table_scan` | 967.25ms | 917.43ms | 0.9× | 2.7% | PASS |
| ac_reads | `oltp_read_only` | 118.40ms | 100.05ms | 0.8× | 3.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.40ms | 47.69ms | 2.3× | 3.0% | PASS |
| ac_writes | `oltp_insert_ac` | 22.55ms | 57.80ms | 2.6× | 7.4% | PASS |
| ac_writes | `oltp_update_index_ac` | 23.09ms | 67.04ms | 2.9× | 7.3% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 19.99ms | 54.61ms | 2.7× | 6.2% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.83ms | 63.14ms | 2.8× | 6.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 21.67ms | 60.57ms | 2.8× | 5.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.90ms | 56.66ms | 2.7× | 8.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.09ms | 65.02ms | 2.5× | 5.5% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.84ms | 28.93ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_range_select` | 13.58ms | 11.16ms | 0.8× | 1.5% | PASS |
| mem_reads | `oltp_sum_range` | 12.15ms | 10.85ms | 0.9× | 1.2% | PASS |
| mem_reads | `oltp_order_range` | 2.72ms | 2.55ms | 0.9× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 3.54ms | 3.43ms | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 3.25ms | 5.05ms | 1.6× | 1.9% | PASS |
| mem_reads | `select_random_points` | 20.15ms | 17.83ms | 0.9× | 1.7% | PASS |
| mem_reads | `select_random_ranges` | 2.79ms | 4.32ms | 1.6× | 1.0% | PASS |
| mem_reads | `covering_index_scan` | 3.32ms | 3.83ms | 1.2× | 2.5% | PASS |
| mem_reads | `groupby_scan` | 28.20ms | 28.51ms | 1.0× | 0.8% | PASS |
| mem_reads | `index_join` | 8.94ms | 7.58ms | 0.8× | 2.9% | PASS |
| mem_reads | `index_join_scan` | 3.37ms | 5.06ms | 1.5× | 5.4% | PASS |
| mem_reads | `types_table_scan` | 905.75ms | 990.04ms | 1.1× | 1.8% | PASS |
| mem_reads | `table_scan` | 998.21ms | 1.06s | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_read_only` | 111.87ms | 106.06ms | 0.9× | 2.5% | PASS |
| mem_writes | `oltp_bulk_insert` | 178.12ms | 275.92ms | 1.5× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 14.17ms | 30.52ms | 2.2× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 51.55ms | 114.87ms | 2.2× | 1.4% | PASS |
| mem_writes | `oltp_update_non_index` | 39.48ms | 68.55ms | 1.7× | 2.7% | PASS |
| mem_writes | `oltp_delete_insert` | 42.37ms | 84.66ms | 2.0× | 1.7% | PASS |
| mem_writes | `oltp_write_only` | 22.86ms | 51.54ms | 2.3× | 2.3% | PASS |
| mem_writes | `types_delete_insert` | 30.61ms | 42.93ms | 1.4× | 2.2% | PASS |
| mem_writes | `oltp_read_write` | 79.15ms | 114.71ms | 1.4× | 3.8% | PASS |
| file_reads | `oltp_point_select` | 99.05ms | 45.93ms | 0.5× | 1.7% | PASS |
| file_reads | `oltp_range_select` | 21.32ms | 12.63ms | 0.6× | 2.3% | PASS |
| file_reads | `oltp_sum_range` | 19.88ms | 12.32ms | 0.6× | 2.5% | PASS |
| file_reads | `oltp_order_range` | 3.58ms | 2.79ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_distinct_range` | 4.33ms | 3.62ms | 0.8× | 0.8% | PASS |
| file_reads | `oltp_index_scan` | 10.35ms | 6.63ms | 0.6× | 1.1% | PASS |
| file_reads | `select_random_points` | 24.42ms | 17.83ms | 0.7× | 1.6% | PASS |
| file_reads | `select_random_ranges` | 9.62ms | 5.95ms | 0.6× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 10.54ms | 5.57ms | 0.5× | 0.5% | PASS |
| file_reads | `groupby_scan` | 29.18ms | 28.69ms | 1.0× | 1.0% | PASS |
| file_reads | `index_join` | 13.55ms | 8.79ms | 0.6× | 3.7% | PASS |
| file_reads | `index_join_scan` | 4.37ms | 5.02ms | 1.1× | 4.8% | PASS |
| file_reads | `types_table_scan` | 885.55ms | 969.23ms | 1.1× | 0.9% | PASS |
| file_reads | `table_scan` | 983.81ms | 1.05s | 1.1× | 0.8% | PASS |
| file_reads | `oltp_read_only` | 205.79ms | 126.48ms | 0.6× | 0.7% | PASS |
| file_writes | `oltp_bulk_insert` | 245.72ms | 344.96ms | 1.4× | 4.5% | PASS |
| file_writes | `oltp_insert` | 31.14ms | 54.23ms | 1.7× | 5.9% | PASS |
| file_writes | `oltp_update_index` | 162.73ms | 193.63ms | 1.2× | 3.4% | PASS |
| file_writes | `oltp_update_non_index` | 136.28ms | 126.88ms | 0.9× | 2.2% | PASS |
| file_writes | `oltp_delete_insert` | 162.96ms | 151.42ms | 0.9× | 2.8% | PASS |
| file_writes | `oltp_write_only` | 118.45ms | 105.08ms | 0.9× | 3.8% | PASS |
| file_writes | `types_delete_insert` | 123.09ms | 83.03ms | 0.7× | 5.8% | PASS |
| file_writes | `oltp_read_write` | 168.59ms | 164.67ms | 1.0× | 2.3% | PASS |
| ac_reads | `oltp_point_select` | 48.61ms | 44.95ms | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_range_select` | 16.56ms | 12.61ms | 0.8× | 1.9% | PASS |
| ac_reads | `oltp_sum_range` | 15.34ms | 12.48ms | 0.8× | 2.7% | PASS |
| ac_reads | `oltp_order_range` | 3.15ms | 2.79ms | 0.9× | 0.8% | PASS |
| ac_reads | `oltp_distinct_range` | 3.90ms | 3.64ms | 0.9× | 0.8% | PASS |
| ac_reads | `oltp_index_scan` | 5.80ms | 6.78ms | 1.2× | 1.5% | PASS |
| ac_reads | `select_random_points` | 22.72ms | 18.82ms | 0.8× | 3.9% | PASS |
| ac_reads | `select_random_ranges` | 5.08ms | 5.98ms | 1.2× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 6.01ms | 5.64ms | 0.9× | 1.6% | PASS |
| ac_reads | `groupby_scan` | 29.05ms | 28.83ms | 1.0× | 0.8% | PASS |
| ac_reads | `index_join` | 11.38ms | 8.97ms | 0.8× | 2.6% | PASS |
| ac_reads | `index_join_scan` | 3.67ms | 5.01ms | 1.4× | 2.4% | PASS |
| ac_reads | `types_table_scan` | 892.09ms | 969.26ms | 1.1× | 1.1% | PASS |
| ac_reads | `table_scan` | 988.39ms | 1.05s | 1.1× | 0.7% | PASS |
| ac_reads | `oltp_read_only` | 138.85ms | 126.95ms | 0.9× | 1.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 17.67ms | 46.94ms | 2.7× | 9.5% | PASS |
| ac_writes | `oltp_insert_ac` | 20.09ms | 62.82ms | 3.1× | 9.0% | PASS |
| ac_writes | `oltp_update_index_ac` | 20.39ms | 65.76ms | 3.2× | 6.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 16.97ms | 56.16ms | 3.3× | 11.2% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 20.17ms | 61.68ms | 3.1× | 11.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 19.41ms | 62.01ms | 3.2× | 10.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 18.16ms | 57.43ms | 3.2× | 9.8% | PASS |
| ac_writes | `oltp_read_write_ac` | 24.85ms | 67.48ms | 2.7× | 8.2% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.54ms | 22.69ms | 1.2× | 2.4% | PASS |
| mem_reads | `oltp_range_select` | 10.74ms | 11.04ms | 1.0× | 3.0% | PASS |
| mem_reads | `oltp_sum_range` | 9.83ms | 10.80ms | 1.1× | 2.6% | PASS |
| mem_reads | `oltp_order_range` | 2.15ms | 2.16ms | 1.0× | 2.6% | PASS |
| mem_reads | `oltp_distinct_range` | 2.74ms | 2.76ms | 1.0× | 2.7% | PASS |
| mem_reads | `oltp_index_scan` | 2.83ms | 3.51ms | 1.2× | 2.8% | PASS |
| mem_reads | `select_random_points` | 15.35ms | 18.22ms | 1.2× | 2.6% | PASS |
| mem_reads | `select_random_ranges` | 4.25ms | 4.85ms | 1.1× | 2.3% | PASS |
| mem_reads | `covering_index_scan` | 2.28ms | 2.35ms | 1.0× | 2.6% | PASS |
| mem_reads | `groupby_scan` | 21.37ms | 22.49ms | 1.1× | 1.8% | PASS |
| mem_reads | `index_join` | 4.77ms | 5.89ms | 1.2× | 2.7% | PASS |
| mem_reads | `index_join_scan` | 2.78ms | 4.34ms | 1.6× | 5.0% | PASS |
| mem_reads | `types_table_scan` | 697.21ms | 744.68ms | 1.1× | 1.8% | PASS |
| mem_reads | `table_scan` | 801.28ms | 824.63ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_read_only` | 80.63ms | 87.57ms | 1.1× | 2.2% | PASS |
| mem_writes | `oltp_bulk_insert` | 141.28ms | 198.39ms | 1.4× | 1.3% | PASS |
| mem_writes | `oltp_insert` | 11.00ms | 21.17ms | 1.9× | 1.4% | PASS |
| mem_writes | `oltp_update_index` | 41.21ms | 77.85ms | 1.9× | 2.4% | PASS |
| mem_writes | `oltp_update_non_index` | 30.95ms | 51.17ms | 1.7× | 2.3% | PASS |
| mem_writes | `oltp_delete_insert` | 29.36ms | 58.55ms | 2.0× | 2.2% | PASS |
| mem_writes | `oltp_write_only` | 16.72ms | 37.35ms | 2.2× | 2.5% | PASS |
| mem_writes | `types_delete_insert` | 19.93ms | 32.93ms | 1.7× | 3.2% | PASS |
| mem_writes | `oltp_read_write` | 53.77ms | 85.67ms | 1.6× | 2.1% | PASS |
| file_reads | `oltp_point_select` | 71.06ms | 36.20ms | 0.5× | 1.4% | PASS |
| file_reads | `oltp_range_select` | 16.93ms | 12.71ms | 0.8× | 2.1% | PASS |
| file_reads | `oltp_sum_range` | 15.78ms | 12.48ms | 0.8× | 2.7% | PASS |
| file_reads | `oltp_order_range` | 2.85ms | 2.39ms | 0.8× | 2.4% | PASS |
| file_reads | `oltp_distinct_range` | 3.31ms | 2.87ms | 0.9× | 2.1% | PASS |
| file_reads | `oltp_index_scan` | 8.40ms | 5.20ms | 0.6× | 3.2% | PASS |
| file_reads | `select_random_points` | 21.60ms | 19.37ms | 0.9× | 2.9% | PASS |
| file_reads | `select_random_ranges` | 9.95ms | 6.53ms | 0.7× | 2.3% | PASS |
| file_reads | `covering_index_scan` | 8.01ms | 4.09ms | 0.5× | 4.1% | PASS |
| file_reads | `groupby_scan` | 22.01ms | 22.24ms | 1.0× | 2.1% | PASS |
| file_reads | `index_join` | 7.94ms | 7.28ms | 0.9× | 4.2% | PASS |
| file_reads | `index_join_scan` | 3.45ms | 4.14ms | 1.2× | 3.6% | PASS |
| file_reads | `types_table_scan` | 696.20ms | 731.87ms | 1.1× | 2.0% | PASS |
| file_reads | `table_scan` | 823.83ms | 841.38ms | 1.0× | 1.2% | PASS |
| file_reads | `oltp_read_only` | 151.67ms | 103.67ms | 0.7× | 1.9% | PASS |
| file_writes | `oltp_bulk_insert` | 190.36ms | 249.35ms | 1.3× | 2.9% | PASS |
| file_writes | `oltp_insert` | 19.66ms | 29.22ms | 1.5× | 11.0% | PASS |
| file_writes | `oltp_update_index` | 141.21ms | 136.52ms | 1.0× | 3.9% | PASS |
| file_writes | `oltp_update_non_index` | 121.31ms | 98.95ms | 0.8× | 2.0% | PASS |
| file_writes | `oltp_delete_insert` | 120.80ms | 109.17ms | 0.9× | 6.3% | PASS |
| file_writes | `oltp_write_only` | 84.66ms | 82.84ms | 1.0× | 4.6% | PASS |
| file_writes | `types_delete_insert` | 75.05ms | 65.75ms | 0.9× | 4.4% | PASS |
| file_writes | `oltp_read_write` | 120.83ms | 129.03ms | 1.1× | 1.2% | PASS |
| ac_reads | `oltp_point_select` | 36.48ms | 36.50ms | 1.0× | 2.6% | PASS |
| ac_reads | `oltp_range_select` | 13.45ms | 12.92ms | 1.0× | 2.4% | PASS |
| ac_reads | `oltp_sum_range` | 12.34ms | 12.65ms | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_order_range` | 2.52ms | 2.43ms | 1.0× | 2.5% | PASS |
| ac_reads | `oltp_distinct_range` | 3.11ms | 3.00ms | 1.0× | 2.0% | PASS |
| ac_reads | `oltp_index_scan` | 4.97ms | 5.46ms | 1.1× | 3.0% | PASS |
| ac_reads | `select_random_points` | 18.33ms | 19.86ms | 1.1× | 2.6% | PASS |
| ac_reads | `select_random_ranges` | 6.47ms | 6.67ms | 1.0× | 2.2% | PASS |
| ac_reads | `covering_index_scan` | 4.53ms | 4.28ms | 0.9× | 3.6% | PASS |
| ac_reads | `groupby_scan` | 22.04ms | 22.95ms | 1.0× | 1.8% | PASS |
| ac_reads | `index_join` | 6.36ms | 7.36ms | 1.2× | 4.2% | PASS |
| ac_reads | `index_join_scan` | 3.19ms | 4.27ms | 1.3× | 3.0% | PASS |
| ac_reads | `types_table_scan` | 717.10ms | 753.20ms | 1.1× | 1.3% | PASS |
| ac_reads | `table_scan` | 810.14ms | 835.13ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_read_only` | 107.01ms | 108.07ms | 1.0× | 1.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.65ms | 51.53ms | 2.4× | 3.2% | PASS |
| ac_writes | `oltp_insert_ac` | 25.33ms | 63.27ms | 2.5× | 3.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.87ms | 70.14ms | 2.6× | 4.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.43ms | 58.88ms | 2.7× | 4.0% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.70ms | 66.44ms | 2.7× | 5.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.88ms | 65.63ms | 2.6× | 5.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 25.41ms | 58.84ms | 2.3× | 12.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.46ms | 69.20ms | 2.5× | 5.0% | PASS |

</details>

</details>

## Version-control latency

Wall time: 1m 25s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 54.25ms | 130.00ms | 41.7% | 0.4% | PASS |
| `status_dirty_many_tables` | 56.02ms | 130.00ms | 43.1% | 0.3% | PASS |
| `diff_regular_working_one_table` | 51.69ms | 120.00ms | 43.1% | 0.4% | PASS |
| `diff_regular_working_many_tables` | 58.16ms | 140.00ms | 41.5% | 0.3% | PASS |
| `diff_stat_working_many_tables` | 58.24ms | 140.00ms | 41.6% | 0.3% | PASS |
| `diff_schema_working_many_tables` | 58.57ms | 140.00ms | 41.8% | 0.3% | PASS |
| `branch_list_many_branches` | 12.61ms | 35.00ms | 36.0% | 0.6% | PASS |
| `branch_create_delete` | 14.22ms | 40.00ms | 35.6% | 0.7% | PASS |
| `checkout_branch_clean` | 99.34ms | 150.00ms | 66.2% | 13.9% | PASS |
| `merge_data_no_conflicts` | 23.06ms | 50.00ms | 46.1% | 8.6% | PASS |
| `merge_schema_no_conflicts` | 12.27ms | 35.00ms | 35.1% | 1.2% | PASS |
| `merge_data_conflicts` | 18.18ms | 180.00ms | 10.1% | 0.6% | PASS |
| `merge_data_conflicts_with_resolve` | 18.11ms | 180.00ms | 10.1% | 0.4% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
