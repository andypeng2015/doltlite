# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-28 21:43 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/52376829164)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.64s | 8.87s | 1.0× | 1.6% | **PASS** |
| Writes | 1.65s | 2.77s | 1.7× | 1.4% | **PASS** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 9.42s | 9.06s | 1.0× | 1.3% | **PASS** |
| Writes | 3.69s | 3.97s | 1.1× | 6.7% | **PASS** |
| Autocommit writes | 881.01ms | 2.86s | 3.3× | 36.7% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.98s | 2.12s | 1.1× | 1.4% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.92s | 2.01s | 1.0× | 1.5% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.20s | 2.29s | 1.0× | 2.1% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 2.54s | 2.44s | 1.0× | 2.0% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 334.41ms | 562.98ms | 1.7× | 1.3% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 375.76ms | 637.63ms | 1.7× | 0.9% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 457.59ms | 783.04ms | 1.7× | 1.5% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 483.70ms | 784.65ms | 1.6× | 2.4% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 2.19s | 2.18s | 1.0× | 1.0% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 1.97s | 2.02s | 1.0× | 1.4% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.49s | 2.37s | 1.0× | 1.3% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.76s | 2.49s | 0.9× | 1.4% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 814.87ms | 838.24ms | 1.0× | 5.7% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 485.93ms | 700.31ms | 1.4× | 1.6% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.18s | 1.22s | 1.0× | 8.2% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.22s | 1.21s | 1.0× | 17.0% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 2.05s | 2.17s | 1.1× | 1.0% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.95s | 2.03s | 1.0× | 1.5% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.27s | 2.35s | 1.0× | 1.6% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 2.60s | 2.49s | 1.0× | 1.4% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 195.26ms | 666.28ms | 3.4× | 35.8% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 82.33ms | 289.32ms | 3.5× | 4.5% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 348.58ms | 1.01s | 2.9× | 51.8% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 254.84ms | 896.89ms | 3.5× | 52.1% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 18.89ms | 21.78ms | 1.2× | 1.5% | PASS |
| mem_reads | `oltp_range_select` | 8.87ms | 8.84ms | 1.0× | 2.3% | PASS |
| mem_reads | `oltp_sum_range` | 7.38ms | 8.46ms | 1.1× | 1.7% | PASS |
| mem_reads | `oltp_order_range` | 2.13ms | 2.25ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 2.90ms | 3.10ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.03ms | 3.75ms | 1.2× | 1.7% | PASS |
| mem_reads | `select_random_points` | 8.13ms | 8.81ms | 1.1× | 1.8% | PASS |
| mem_reads | `select_random_ranges` | 2.52ms | 3.12ms | 1.2× | 1.9% | PASS |
| mem_reads | `covering_index_scan` | 3.27ms | 3.10ms | 0.9× | 1.2% | PASS |
| mem_reads | `groupby_scan` | 24.36ms | 27.07ms | 1.1× | 0.7% | PASS |
| mem_reads | `index_join` | 4.55ms | 5.94ms | 1.3× | 1.0% | PASS |
| mem_reads | `index_join_scan` | 2.68ms | 3.88ms | 1.4× | 2.1% | PASS |
| mem_reads | `types_table_scan` | 848.72ms | 922.10ms | 1.1× | 0.4% | PASS |
| mem_reads | `table_scan` | 963.64ms | 1.01s | 1.0× | 0.4% | PASS |
| mem_reads | `oltp_read_only` | 79.87ms | 89.04ms | 1.1× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 135.32ms | 206.17ms | 1.5× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 11.72ms | 21.46ms | 1.8× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 39.27ms | 76.01ms | 1.9× | 1.1% | PASS |
| mem_writes | `oltp_update_non_index` | 27.46ms | 47.37ms | 1.7× | 1.4% | PASS |
| mem_writes | `oltp_delete_insert` | 34.12ms | 58.30ms | 1.7× | 1.2% | PASS |
| mem_writes | `oltp_write_only` | 17.24ms | 38.29ms | 2.2× | 1.5% | PASS |
| mem_writes | `types_delete_insert` | 19.12ms | 30.14ms | 1.6× | 1.4% | PASS |
| mem_writes | `oltp_read_write` | 50.16ms | 85.25ms | 1.7× | 1.8% | PASS |
| file_reads | `oltp_point_select` | 86.66ms | 38.07ms | 0.4× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 16.08ms | 10.51ms | 0.7× | 1.0% | PASS |
| file_reads | `oltp_sum_range` | 14.66ms | 10.26ms | 0.7× | 0.8% | PASS |
| file_reads | `oltp_order_range` | 2.98ms | 2.51ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_distinct_range` | 3.75ms | 3.32ms | 0.9× | 0.9% | PASS |
| file_reads | `oltp_index_scan` | 10.23ms | 5.84ms | 0.6× | 1.4% | PASS |
| file_reads | `select_random_points` | 15.69ms | 10.63ms | 0.7× | 1.5% | PASS |
| file_reads | `select_random_ranges` | 9.60ms | 4.82ms | 0.5× | 1.0% | PASS |
| file_reads | `covering_index_scan` | 10.56ms | 5.17ms | 0.5× | 1.2% | PASS |
| file_reads | `groupby_scan` | 25.32ms | 27.23ms | 1.1× | 0.6% | PASS |
| file_reads | `index_join` | 8.47ms | 7.54ms | 0.9× | 1.5% | PASS |
| file_reads | `index_join_scan` | 3.52ms | 4.16ms | 1.2× | 2.4% | PASS |
| file_reads | `types_table_scan` | 848.17ms | 921.52ms | 1.1× | 0.6% | PASS |
| file_reads | `table_scan` | 960.56ms | 1.01s | 1.1× | 0.8% | PASS |
| file_reads | `oltp_read_only` | 177.96ms | 112.06ms | 0.6× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 174.45ms | 249.81ms | 1.4× | 3.6% | PASS |
| file_writes | `oltp_insert` | 21.54ms | 28.39ms | 1.3× | 6.9% | PASS |
| file_writes | `oltp_update_index` | 131.41ms | 120.56ms | 0.9× | 2.3% | PASS |
| file_writes | `oltp_update_non_index` | 106.28ms | 95.49ms | 0.9× | 5.0% | PASS |
| file_writes | `oltp_delete_insert` | 111.25ms | 106.38ms | 1.0× | 6.4% | PASS |
| file_writes | `oltp_write_only` | 81.13ms | 68.81ms | 0.8× | 7.5% | PASS |
| file_writes | `types_delete_insert` | 67.96ms | 50.09ms | 0.7× | 8.5% | PASS |
| file_writes | `oltp_read_write` | 120.84ms | 118.71ms | 1.0× | 4.4% | PASS |
| ac_reads | `oltp_point_select` | 39.70ms | 38.07ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_range_select` | 11.37ms | 10.53ms | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_sum_range` | 9.99ms | 10.29ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_order_range` | 2.56ms | 2.50ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_distinct_range` | 3.28ms | 3.32ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_index_scan` | 5.52ms | 5.86ms | 1.1× | 1.2% | PASS |
| ac_reads | `select_random_points` | 10.94ms | 10.66ms | 1.0× | 1.4% | PASS |
| ac_reads | `select_random_ranges` | 4.91ms | 4.83ms | 1.0× | 1.1% | PASS |
| ac_reads | `covering_index_scan` | 5.81ms | 5.18ms | 0.9× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 24.78ms | 27.24ms | 1.1× | 0.7% | PASS |
| ac_reads | `index_join` | 6.09ms | 7.58ms | 1.2× | 1.2% | PASS |
| ac_reads | `index_join_scan` | 3.11ms | 4.15ms | 1.3× | 1.7% | PASS |
| ac_reads | `types_table_scan` | 848.07ms | 921.00ms | 1.1× | 0.8% | PASS |
| ac_reads | `table_scan` | 960.12ms | 1.01s | 1.1× | 0.5% | PASS |
| ac_reads | `oltp_read_only` | 110.10ms | 112.27ms | 1.0× | 1.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 25.23ms | 72.13ms | 2.9× | 36.5% | PASS |
| ac_writes | `oltp_insert_ac` | 23.11ms | 92.22ms | 4.0× | 45.0% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.04ms | 87.15ms | 3.5× | 19.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.93ms | 65.65ms | 3.0× | 35.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.56ms | 86.30ms | 3.5× | 36.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 26.55ms | 85.28ms | 3.2× | 23.5% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.84ms | 83.33ms | 4.0× | 36.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 28.00ms | 94.22ms | 3.4× | 28.9% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.40ms | 24.04ms | 1.0× | 1.6% | PASS |
| mem_reads | `oltp_range_select` | 12.08ms | 9.57ms | 0.8× | 1.6% | PASS |
| mem_reads | `oltp_sum_range` | 12.29ms | 9.53ms | 0.8× | 1.3% | PASS |
| mem_reads | `oltp_order_range` | 2.46ms | 2.29ms | 0.9× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 3.08ms | 2.94ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 2.68ms | 3.95ms | 1.5× | 3.5% | PASS |
| mem_reads | `select_random_points` | 16.88ms | 15.57ms | 0.9× | 2.6% | PASS |
| mem_reads | `select_random_ranges` | 2.33ms | 3.42ms | 1.5× | 3.8% | PASS |
| mem_reads | `covering_index_scan` | 2.58ms | 2.83ms | 1.1× | 1.5% | PASS |
| mem_reads | `groupby_scan` | 23.91ms | 24.25ms | 1.0× | 0.8% | PASS |
| mem_reads | `index_join` | 9.18ms | 6.66ms | 0.7× | 1.4% | PASS |
| mem_reads | `index_join_scan` | 2.60ms | 4.56ms | 1.8× | 3.5% | PASS |
| mem_reads | `types_table_scan` | 789.49ms | 858.79ms | 1.1× | 0.9% | PASS |
| mem_reads | `table_scan` | 924.65ms | 948.28ms | 1.0× | 2.4% | PASS |
| mem_reads | `oltp_read_only` | 94.82ms | 91.17ms | 1.0× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 139.16ms | 215.75ms | 1.6× | 0.3% | PASS |
| mem_writes | `oltp_insert` | 11.17ms | 24.70ms | 2.2× | 0.6% | PASS |
| mem_writes | `oltp_update_index` | 46.52ms | 100.02ms | 2.2× | 0.7% | PASS |
| mem_writes | `oltp_update_non_index` | 31.81ms | 57.24ms | 1.8× | 1.9% | PASS |
| mem_writes | `oltp_delete_insert` | 37.03ms | 68.57ms | 1.9× | 1.2% | PASS |
| mem_writes | `oltp_write_only` | 19.16ms | 40.79ms | 2.1× | 1.7% | PASS |
| mem_writes | `types_delete_insert` | 26.28ms | 35.93ms | 1.4× | 0.9% | PASS |
| mem_writes | `oltp_read_write` | 64.62ms | 94.63ms | 1.5× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 45.96ms | 28.69ms | 0.6× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 14.03ms | 10.09ms | 0.7× | 1.4% | PASS |
| file_reads | `oltp_sum_range` | 13.79ms | 9.79ms | 0.7× | 1.6% | PASS |
| file_reads | `oltp_order_range` | 2.67ms | 2.29ms | 0.9× | 0.9% | PASS |
| file_reads | `oltp_distinct_range` | 3.34ms | 3.00ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_index_scan` | 5.01ms | 4.61ms | 0.9× | 2.1% | PASS |
| file_reads | `select_random_points` | 20.24ms | 16.65ms | 0.8× | 1.9% | PASS |
| file_reads | `select_random_ranges` | 4.54ms | 3.97ms | 0.9× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 4.76ms | 3.36ms | 0.7× | 1.1% | PASS |
| file_reads | `groupby_scan` | 24.40ms | 24.42ms | 1.0× | 0.6% | PASS |
| file_reads | `index_join` | 10.45ms | 7.10ms | 0.7× | 1.8% | PASS |
| file_reads | `index_join_scan` | 3.02ms | 4.79ms | 1.6× | 3.2% | PASS |
| file_reads | `types_table_scan` | 794.38ms | 859.92ms | 1.1× | 0.7% | PASS |
| file_reads | `table_scan` | 898.71ms | 945.89ms | 1.1× | 2.0% | PASS |
| file_reads | `oltp_read_only` | 122.20ms | 95.56ms | 0.8× | 1.0% | PASS |
| file_writes | `oltp_bulk_insert` | 152.26ms | 224.12ms | 1.5× | 0.7% | PASS |
| file_writes | `oltp_insert` | 14.81ms | 29.56ms | 2.0× | 1.7% | PASS |
| file_writes | `oltp_update_index` | 62.81ms | 110.19ms | 1.8× | 1.4% | PASS |
| file_writes | `oltp_update_non_index` | 46.90ms | 66.73ms | 1.4× | 1.9% | PASS |
| file_writes | `oltp_delete_insert` | 55.23ms | 78.28ms | 1.4× | 1.5% | PASS |
| file_writes | `oltp_write_only` | 33.15ms | 48.44ms | 1.5× | 1.5% | PASS |
| file_writes | `types_delete_insert` | 41.85ms | 41.59ms | 1.0× | 2.3% | PASS |
| file_writes | `oltp_read_write` | 78.92ms | 101.39ms | 1.3× | 1.8% | PASS |
| ac_reads | `oltp_point_select` | 31.71ms | 29.14ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 12.50ms | 10.06ms | 0.8× | 1.6% | PASS |
| ac_reads | `oltp_sum_range` | 12.64ms | 9.82ms | 0.8× | 2.3% | PASS |
| ac_reads | `oltp_order_range` | 2.55ms | 2.29ms | 0.9× | 1.8% | PASS |
| ac_reads | `oltp_distinct_range` | 3.23ms | 3.02ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_index_scan` | 3.64ms | 4.60ms | 1.3× | 2.0% | PASS |
| ac_reads | `select_random_points` | 19.38ms | 17.27ms | 0.9× | 1.5% | PASS |
| ac_reads | `select_random_ranges` | 3.26ms | 4.14ms | 1.3× | 1.9% | PASS |
| ac_reads | `covering_index_scan` | 3.35ms | 3.55ms | 1.1× | 1.5% | PASS |
| ac_reads | `groupby_scan` | 24.58ms | 24.64ms | 1.0× | 0.4% | PASS |
| ac_reads | `index_join` | 10.37ms | 7.40ms | 0.7× | 2.4% | PASS |
| ac_reads | `index_join_scan` | 3.05ms | 4.79ms | 1.6× | 2.6% | PASS |
| ac_reads | `types_table_scan` | 786.48ms | 860.24ms | 1.1× | 0.7% | PASS |
| ac_reads | `table_scan` | 927.68ms | 947.83ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_read_only` | 104.52ms | 97.31ms | 0.9× | 1.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 9.17ms | 28.29ms | 3.1× | 6.5% | PASS |
| ac_writes | `oltp_insert_ac` | 10.56ms | 34.30ms | 3.2× | 4.0% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.67ms | 42.49ms | 4.0× | 3.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.97ms | 32.69ms | 3.6× | 4.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 10.17ms | 38.68ms | 3.8× | 3.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.10ms | 38.28ms | 3.8× | 4.5% | PASS |
| ac_writes | `types_delete_insert_ac` | 9.36ms | 33.66ms | 3.6× | 6.8% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.33ms | 40.94ms | 3.1× | 4.4% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.95ms | 27.79ms | 1.0× | 1.9% | PASS |
| mem_reads | `oltp_range_select` | 14.22ms | 10.80ms | 0.8× | 3.5% | PASS |
| mem_reads | `oltp_sum_range` | 12.66ms | 10.78ms | 0.9× | 2.8% | PASS |
| mem_reads | `oltp_order_range` | 2.85ms | 2.59ms | 0.9× | 2.2% | PASS |
| mem_reads | `oltp_distinct_range` | 3.57ms | 3.46ms | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 3.20ms | 4.80ms | 1.5× | 2.1% | PASS |
| mem_reads | `select_random_points` | 17.53ms | 16.29ms | 0.9× | 1.8% | PASS |
| mem_reads | `select_random_ranges` | 2.71ms | 4.18ms | 1.5× | 1.0% | PASS |
| mem_reads | `covering_index_scan` | 3.29ms | 3.56ms | 1.1× | 6.0% | PASS |
| mem_reads | `groupby_scan` | 28.06ms | 28.47ms | 1.0× | 0.9% | PASS |
| mem_reads | `index_join` | 8.87ms | 7.29ms | 0.8× | 4.8% | PASS |
| mem_reads | `index_join_scan` | 3.18ms | 4.76ms | 1.5× | 1.4% | PASS |
| mem_reads | `types_table_scan` | 925.62ms | 990.28ms | 1.1× | 3.0% | PASS |
| mem_reads | `table_scan` | 1.04s | 1.07s | 1.0× | 4.5% | PASS |
| mem_reads | `oltp_read_only` | 109.72ms | 104.57ms | 1.0× | 1.6% | PASS |
| mem_writes | `oltp_bulk_insert` | 178.77ms | 276.66ms | 1.5× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 14.17ms | 31.14ms | 2.2× | 1.2% | PASS |
| mem_writes | `oltp_update_index` | 51.60ms | 113.56ms | 2.2× | 1.5% | PASS |
| mem_writes | `oltp_update_non_index` | 39.13ms | 68.04ms | 1.7× | 1.7% | PASS |
| mem_writes | `oltp_delete_insert` | 42.81ms | 86.34ms | 2.0× | 2.1% | PASS |
| mem_writes | `oltp_write_only` | 22.97ms | 51.49ms | 2.2× | 1.4% | PASS |
| mem_writes | `types_delete_insert` | 30.30ms | 43.04ms | 1.4× | 1.9% | PASS |
| mem_writes | `oltp_read_write` | 77.84ms | 112.77ms | 1.4× | 1.5% | PASS |
| file_reads | `oltp_point_select` | 98.63ms | 45.32ms | 0.5× | 1.2% | PASS |
| file_reads | `oltp_range_select` | 21.71ms | 12.54ms | 0.6× | 2.2% | PASS |
| file_reads | `oltp_sum_range` | 20.15ms | 12.43ms | 0.6× | 1.6% | PASS |
| file_reads | `oltp_order_range` | 3.63ms | 2.80ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_distinct_range` | 4.40ms | 3.66ms | 0.8× | 0.9% | PASS |
| file_reads | `oltp_index_scan` | 10.38ms | 6.64ms | 0.6× | 1.1% | PASS |
| file_reads | `select_random_points` | 25.74ms | 18.01ms | 0.7× | 1.8% | PASS |
| file_reads | `select_random_ranges` | 9.68ms | 5.96ms | 0.6× | 0.6% | PASS |
| file_reads | `covering_index_scan` | 10.61ms | 5.60ms | 0.5× | 0.8% | PASS |
| file_reads | `groupby_scan` | 29.50ms | 28.94ms | 1.0× | 1.0% | PASS |
| file_reads | `index_join` | 13.35ms | 8.86ms | 0.7× | 2.3% | PASS |
| file_reads | `index_join_scan` | 4.05ms | 4.95ms | 1.2× | 1.4% | PASS |
| file_reads | `types_table_scan` | 919.39ms | 982.82ms | 1.1× | 2.5% | PASS |
| file_reads | `table_scan` | 1.10s | 1.10s | 1.0× | 3.5% | PASS |
| file_reads | `oltp_read_only` | 223.56ms | 133.72ms | 0.6× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 250.10ms | 343.14ms | 1.4× | 5.6% | PASS |
| file_writes | `oltp_insert` | 28.11ms | 54.92ms | 2.0× | 23.8% | PASS |
| file_writes | `oltp_update_index` | 161.16ms | 205.05ms | 1.3× | 7.9% | PASS |
| file_writes | `oltp_update_non_index` | 140.03ms | 130.67ms | 0.9× | 4.3% | PASS |
| file_writes | `oltp_delete_insert` | 169.21ms | 149.49ms | 0.9× | 3.1% | PASS |
| file_writes | `oltp_write_only` | 123.31ms | 99.27ms | 0.8× | 15.2% | PASS |
| file_writes | `types_delete_insert` | 124.58ms | 79.53ms | 0.6× | 17.1% | PASS |
| file_writes | `oltp_read_write` | 180.58ms | 161.65ms | 0.9× | 8.4% | PASS |
| ac_reads | `oltp_point_select` | 49.98ms | 45.19ms | 0.9× | 1.6% | PASS |
| ac_reads | `oltp_range_select` | 16.44ms | 12.51ms | 0.8× | 1.7% | PASS |
| ac_reads | `oltp_sum_range` | 15.16ms | 12.32ms | 0.8× | 1.9% | PASS |
| ac_reads | `oltp_order_range` | 3.17ms | 2.79ms | 0.9× | 1.0% | PASS |
| ac_reads | `oltp_distinct_range` | 3.91ms | 3.66ms | 0.9× | 0.8% | PASS |
| ac_reads | `oltp_index_scan` | 5.74ms | 6.60ms | 1.1× | 1.1% | PASS |
| ac_reads | `select_random_points` | 20.94ms | 18.09ms | 0.9× | 2.5% | PASS |
| ac_reads | `select_random_ranges` | 5.08ms | 6.03ms | 1.2× | 0.8% | PASS |
| ac_reads | `covering_index_scan` | 5.99ms | 5.70ms | 1.0× | 1.1% | PASS |
| ac_reads | `groupby_scan` | 29.13ms | 28.95ms | 1.0× | 0.6% | PASS |
| ac_reads | `index_join` | 11.02ms | 8.93ms | 0.8× | 1.6% | PASS |
| ac_reads | `index_join_scan` | 3.68ms | 5.04ms | 1.4× | 1.6% | PASS |
| ac_reads | `types_table_scan` | 920.54ms | 995.14ms | 1.1× | 2.1% | PASS |
| ac_reads | `table_scan` | 1.03s | 1.07s | 1.0× | 2.5% | PASS |
| ac_reads | `oltp_read_only` | 143.32ms | 128.41ms | 0.9× | 2.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 45.55ms | 163.55ms | 3.6× | 62.4% | PASS |
| ac_writes | `oltp_insert_ac` | 59.95ms | 133.88ms | 2.2× | 47.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 49.88ms | 141.15ms | 2.8× | 63.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 32.53ms | 111.11ms | 3.4× | 49.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 30.91ms | 106.01ms | 3.4× | 29.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 39.16ms | 120.68ms | 3.1× | 66.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 42.70ms | 104.92ms | 2.5× | 54.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 47.92ms | 130.75ms | 2.7× | 39.6% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 28.43ms | 30.91ms | 1.1× | 1.9% | PASS |
| mem_reads | `oltp_range_select` | 17.14ms | 16.82ms | 1.0× | 2.6% | PASS |
| mem_reads | `oltp_sum_range` | 14.43ms | 16.13ms | 1.1× | 2.0% | PASS |
| mem_reads | `oltp_order_range` | 3.03ms | 3.15ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 3.79ms | 4.03ms | 1.1× | 0.9% | PASS |
| mem_reads | `oltp_index_scan` | 3.77ms | 5.01ms | 1.3× | 2.2% | PASS |
| mem_reads | `select_random_points` | 21.43ms | 23.85ms | 1.1× | 3.7% | PASS |
| mem_reads | `select_random_ranges` | 6.02ms | 6.64ms | 1.1× | 1.3% | PASS |
| mem_reads | `covering_index_scan` | 3.34ms | 3.73ms | 1.1× | 2.5% | PASS |
| mem_reads | `groupby_scan` | 29.77ms | 32.65ms | 1.1× | 0.7% | PASS |
| mem_reads | `index_join` | 6.42ms | 8.97ms | 1.4× | 2.2% | PASS |
| mem_reads | `index_join_scan` | 3.69ms | 5.00ms | 1.4× | 5.0% | PASS |
| mem_reads | `types_table_scan` | 991.07ms | 1.02s | 1.0× | 2.1% | PASS |
| mem_reads | `table_scan` | 1.27s | 1.13s | 0.9× | 0.9% | PASS |
| mem_reads | `oltp_read_only` | 131.97ms | 138.28ms | 1.0× | 0.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 183.97ms | 271.95ms | 1.5× | 1.2% | PASS |
| mem_writes | `oltp_insert` | 14.98ms | 28.18ms | 1.9× | 2.4% | PASS |
| mem_writes | `oltp_update_index` | 61.07ms | 112.63ms | 1.8× | 3.6% | PASS |
| mem_writes | `oltp_update_non_index` | 44.33ms | 69.56ms | 1.6× | 2.7% | PASS |
| mem_writes | `oltp_delete_insert` | 41.60ms | 80.89ms | 1.9× | 2.6% | PASS |
| mem_writes | `oltp_write_only` | 24.06ms | 50.74ms | 2.1× | 2.3% | PASS |
| mem_writes | `types_delete_insert` | 27.70ms | 43.46ms | 1.6× | 1.7% | PASS |
| mem_writes | `oltp_read_write` | 86.00ms | 127.25ms | 1.5× | 2.2% | PASS |
| file_reads | `oltp_point_select` | 97.11ms | 48.07ms | 0.5× | 1.5% | PASS |
| file_reads | `oltp_range_select` | 24.45ms | 18.51ms | 0.8× | 2.0% | PASS |
| file_reads | `oltp_sum_range` | 22.07ms | 17.99ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_order_range` | 3.83ms | 3.34ms | 0.9× | 1.1% | PASS |
| file_reads | `oltp_distinct_range` | 4.64ms | 4.22ms | 0.9× | 1.0% | PASS |
| file_reads | `oltp_index_scan` | 11.10ms | 6.83ms | 0.6× | 1.5% | PASS |
| file_reads | `select_random_points` | 29.56ms | 26.12ms | 0.9× | 3.3% | PASS |
| file_reads | `select_random_ranges` | 13.38ms | 8.52ms | 0.6× | 1.0% | PASS |
| file_reads | `covering_index_scan` | 10.77ms | 5.49ms | 0.5× | 1.3% | PASS |
| file_reads | `groupby_scan` | 30.88ms | 32.88ms | 1.1× | 1.4% | PASS |
| file_reads | `index_join` | 10.66ms | 10.06ms | 0.9× | 2.7% | PASS |
| file_reads | `index_join_scan` | 4.28ms | 5.23ms | 1.2× | 3.0% | PASS |
| file_reads | `types_table_scan` | 1.01s | 1.03s | 1.0× | 0.8% | PASS |
| file_reads | `table_scan` | 1.26s | 1.12s | 0.9× | 1.3% | PASS |
| file_reads | `oltp_read_only` | 223.85ms | 156.56ms | 0.7× | 1.5% | PASS |
| file_writes | `oltp_bulk_insert` | 255.34ms | 335.84ms | 1.3× | 10.8% | PASS |
| file_writes | `oltp_insert` | 32.55ms | 54.49ms | 1.7× | 59.5% | PASS |
| file_writes | `oltp_update_index` | 182.71ms | 178.21ms | 1.0× | 12.0% | PASS |
| file_writes | `oltp_update_non_index` | 144.88ms | 124.47ms | 0.9× | 10.5% | PASS |
| file_writes | `oltp_delete_insert` | 207.46ms | 152.36ms | 0.7× | 40.2% | PASS |
| file_writes | `oltp_write_only` | 116.66ms | 99.34ms | 0.9× | 29.4% | PASS |
| file_writes | `types_delete_insert` | 94.20ms | 86.94ms | 0.9× | 17.9% | PASS |
| file_writes | `oltp_read_write` | 181.22ms | 177.74ms | 1.0× | 16.2% | PASS |
| ac_reads | `oltp_point_select` | 49.22ms | 47.77ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_range_select` | 19.51ms | 18.57ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_sum_range` | 16.91ms | 18.03ms | 1.1× | 0.9% | PASS |
| ac_reads | `oltp_order_range` | 3.40ms | 3.35ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_distinct_range` | 4.18ms | 4.23ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_index_scan` | 6.45ms | 6.93ms | 1.1× | 1.2% | PASS |
| ac_reads | `select_random_points` | 25.45ms | 27.23ms | 1.1× | 2.6% | PASS |
| ac_reads | `select_random_ranges` | 8.42ms | 8.52ms | 1.0× | 1.0% | PASS |
| ac_reads | `covering_index_scan` | 5.98ms | 5.48ms | 0.9× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 30.14ms | 32.92ms | 1.1× | 0.6% | PASS |
| ac_reads | `index_join` | 8.05ms | 10.00ms | 1.2× | 1.9% | PASS |
| ac_reads | `index_join_scan` | 3.80ms | 5.26ms | 1.4× | 2.2% | PASS |
| ac_reads | `types_table_scan` | 998.79ms | 1.02s | 1.0× | 1.4% | PASS |
| ac_reads | `table_scan` | 1.26s | 1.12s | 0.9× | 2.0% | PASS |
| ac_reads | `oltp_read_only` | 159.25ms | 159.19ms | 1.0× | 1.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 27.94ms | 98.45ms | 3.5× | 66.8% | PASS |
| ac_writes | `oltp_insert_ac` | 29.67ms | 124.34ms | 4.2× | 65.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 72.75ms | 157.52ms | 2.2× | 69.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 24.61ms | 112.14ms | 4.6× | 59.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.26ms | 89.82ms | 3.7× | 44.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 21.93ms | 107.59ms | 4.9× | 36.9% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.36ms | 66.53ms | 3.3× | 41.1% | PASS |
| ac_writes | `oltp_read_write_ac` | 33.32ms | 140.51ms | 4.2× | 41.1% | PASS |

</details>

</details>

## Version-control latency

Wall time: 2m 0s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 90.39ms | 130.00ms | 69.5% | 0.5% | PASS |
| `status_dirty_many_tables` | 93.49ms | 130.00ms | 71.9% | 0.4% | PASS |
| `diff_regular_working_one_table` | 85.69ms | 120.00ms | 71.4% | 0.5% | PASS |
| `diff_regular_working_many_tables` | 98.27ms | 140.00ms | 70.2% | 0.4% | PASS |
| `diff_stat_working_many_tables` | 98.46ms | 140.00ms | 70.3% | 0.4% | PASS |
| `diff_schema_working_many_tables` | 99.13ms | 140.00ms | 70.8% | 0.5% | PASS |
| `branch_list_many_branches` | 18.75ms | 35.00ms | 53.6% | 1.2% | PASS |
| `branch_create_delete` | 20.91ms | 40.00ms | 52.3% | 0.9% | PASS |
| `checkout_branch_clean` | 55.79ms | 150.00ms | 37.2% | 0.7% | PASS |
| `merge_data_no_conflicts` | 24.94ms | 50.00ms | 49.9% | 1.3% | PASS |
| `merge_schema_no_conflicts` | 17.71ms | 35.00ms | 50.6% | 0.8% | PASS |
| `merge_data_conflicts` | 27.71ms | 180.00ms | 15.4% | 0.7% | PASS |
| `merge_data_conflicts_with_resolve` | 27.59ms | 180.00ms | 15.3% | 0.5% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
