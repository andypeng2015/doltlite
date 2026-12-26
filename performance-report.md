# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-26 17:21 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/51970630127)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.68s | 9.12s | 1.1× | 1.6% | **PASS** |
| Writes | 1.72s | 2.94s | 1.7× | 1.6% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 9.60s | 9.40s | 1.0× | 1.7% | **PASS** |
| Writes | 3.90s | 4.24s | 1.1× | 2.6% | **PASS** |
| Autocommit writes | 812.54ms | 2.39s | 2.9× | 6.1% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 2.18s | 2.18s | 1.0× | 1.8% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.14s | 2.25s | 1.0× | 1.3% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.56s | 2.80s | 1.1× | 2.0% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.80s | 1.90s | 1.1× | 1.7% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 346.62ms | 575.50ms | 1.7× | 1.7% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 466.06ms | 793.09ms | 1.7× | 1.8% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 569.44ms | 1.02s | 1.8× | 1.6% | **FAIL** |
| In-memory | Writes | compositepk | 8 | 55 | 338.72ms | 557.21ms | 1.6× | 1.3% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 2.24s | 2.19s | 1.0× | 1.0% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.69s | 2.43s | 0.9× | 1.3% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.78s | 2.87s | 1.0× | 1.8% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 1.89s | 1.92s | 1.0× | 2.0% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 898.06ms | 900.49ms | 1.0× | 4.1% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.31s | 1.29s | 1.0× | 5.3% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 791.39ms | 1.11s | 1.4× | 2.0% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 894.68ms | 935.42ms | 1.0× | 2.1% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 2.11s | 2.20s | 1.0× | 1.3% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 2.42s | 2.37s | 1.0× | 1.1% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.60s | 2.85s | 1.1× | 2.3% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.81s | 1.91s | 1.1× | 2.0% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 182.32ms | 591.41ms | 3.2× | 35.7% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 153.82ms | 470.14ms | 3.1× | 7.0% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 195.94ms | 578.30ms | 3.0× | 4.3% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 280.47ms | 750.56ms | 2.7× | 4.1% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.30ms | 22.33ms | 1.1× | 2.8% | PASS |
| mem_reads | `oltp_range_select` | 9.42ms | 8.93ms | 0.9× | 1.4% | PASS |
| mem_reads | `oltp_sum_range` | 8.21ms | 8.74ms | 1.1× | 2.1% | PASS |
| mem_reads | `oltp_order_range` | 2.20ms | 2.30ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_distinct_range` | 2.95ms | 3.15ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 3.19ms | 4.14ms | 1.3× | 1.8% | PASS |
| mem_reads | `select_random_points` | 9.43ms | 9.48ms | 1.0× | 3.9% | PASS |
| mem_reads | `select_random_ranges` | 2.70ms | 3.20ms | 1.2× | 1.2% | PASS |
| mem_reads | `covering_index_scan` | 3.31ms | 3.58ms | 1.1× | 2.0% | PASS |
| mem_reads | `groupby_scan` | 24.90ms | 27.21ms | 1.1× | 1.1% | PASS |
| mem_reads | `index_join` | 4.57ms | 6.13ms | 1.3× | 2.4% | PASS |
| mem_reads | `index_join_scan` | 2.90ms | 3.83ms | 1.3× | 2.2% | PASS |
| mem_reads | `types_table_scan` | 898.94ms | 942.65ms | 1.0× | 1.6% | PASS |
| mem_reads | `table_scan` | 1.10s | 1.05s | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_read_only` | 85.74ms | 90.61ms | 1.1× | 1.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 134.16ms | 206.92ms | 1.5× | 1.2% | PASS |
| mem_writes | `oltp_insert` | 11.68ms | 21.68ms | 1.9× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 40.81ms | 78.03ms | 1.9× | 2.0% | PASS |
| mem_writes | `oltp_update_non_index` | 29.08ms | 48.50ms | 1.7× | 1.6% | PASS |
| mem_writes | `oltp_delete_insert` | 36.51ms | 60.21ms | 1.6× | 1.4% | PASS |
| mem_writes | `oltp_write_only` | 18.16ms | 39.39ms | 2.2× | 1.8% | PASS |
| mem_writes | `types_delete_insert` | 20.33ms | 31.09ms | 1.5× | 2.1% | PASS |
| mem_writes | `oltp_read_write` | 55.89ms | 89.69ms | 1.6× | 2.7% | PASS |
| file_reads | `oltp_point_select` | 87.82ms | 38.34ms | 0.4× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 16.59ms | 10.60ms | 0.6× | 1.5% | PASS |
| file_reads | `oltp_sum_range` | 15.09ms | 10.39ms | 0.7× | 2.0% | PASS |
| file_reads | `oltp_order_range` | 3.02ms | 2.51ms | 0.8× | 0.9% | PASS |
| file_reads | `oltp_distinct_range` | 3.77ms | 3.34ms | 0.9× | 0.9% | PASS |
| file_reads | `oltp_index_scan` | 10.37ms | 5.93ms | 0.6× | 1.0% | PASS |
| file_reads | `select_random_points` | 16.21ms | 10.80ms | 0.7× | 2.4% | PASS |
| file_reads | `select_random_ranges` | 9.64ms | 4.81ms | 0.5× | 0.7% | PASS |
| file_reads | `covering_index_scan` | 10.53ms | 5.22ms | 0.5× | 1.0% | PASS |
| file_reads | `groupby_scan` | 25.34ms | 27.30ms | 1.1× | 0.9% | PASS |
| file_reads | `index_join` | 8.45ms | 7.57ms | 0.9× | 1.5% | PASS |
| file_reads | `index_join_scan` | 3.56ms | 4.01ms | 1.1× | 1.9% | PASS |
| file_reads | `types_table_scan` | 864.79ms | 928.90ms | 1.1× | 0.8% | PASS |
| file_reads | `table_scan` | 984.68ms | 1.02s | 1.0× | 1.5% | PASS |
| file_reads | `oltp_read_only` | 179.96ms | 112.67ms | 0.6× | 1.2% | PASS |
| file_writes | `oltp_bulk_insert` | 181.19ms | 252.19ms | 1.4× | 2.1% | PASS |
| file_writes | `oltp_insert` | 24.80ms | 35.30ms | 1.4× | 3.9% | PASS |
| file_writes | `oltp_update_index` | 141.44ms | 136.51ms | 1.0× | 2.6% | PASS |
| file_writes | `oltp_update_non_index` | 116.11ms | 97.27ms | 0.8× | 4.3% | PASS |
| file_writes | `oltp_delete_insert` | 121.86ms | 111.11ms | 0.9× | 1.7% | PASS |
| file_writes | `oltp_write_only` | 102.19ms | 80.06ms | 0.8× | 15.5% | PASS |
| file_writes | `types_delete_insert` | 78.02ms | 57.99ms | 0.7× | 8.1% | PASS |
| file_writes | `oltp_read_write` | 132.45ms | 130.06ms | 1.0× | 4.5% | PASS |
| ac_reads | `oltp_point_select` | 40.45ms | 38.37ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_range_select` | 11.68ms | 10.55ms | 0.9× | 2.5% | PASS |
| ac_reads | `oltp_sum_range` | 10.29ms | 10.34ms | 1.0× | 2.0% | PASS |
| ac_reads | `oltp_order_range` | 2.56ms | 2.50ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_distinct_range` | 3.29ms | 3.33ms | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_index_scan` | 5.61ms | 5.87ms | 1.0× | 0.8% | PASS |
| ac_reads | `select_random_points` | 11.60ms | 10.71ms | 0.9× | 3.9% | PASS |
| ac_reads | `select_random_ranges` | 4.97ms | 4.82ms | 1.0× | 1.0% | PASS |
| ac_reads | `covering_index_scan` | 5.86ms | 5.25ms | 0.9× | 0.6% | PASS |
| ac_reads | `groupby_scan` | 24.92ms | 27.43ms | 1.1× | 0.8% | PASS |
| ac_reads | `index_join` | 6.14ms | 7.62ms | 1.2× | 1.3% | PASS |
| ac_reads | `index_join_scan` | 3.16ms | 4.07ms | 1.3× | 2.1% | PASS |
| ac_reads | `types_table_scan` | 880.06ms | 933.74ms | 1.1× | 2.1% | PASS |
| ac_reads | `table_scan` | 985.31ms | 1.02s | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_read_only` | 113.72ms | 113.10ms | 1.0× | 1.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.69ms | 55.79ms | 2.5× | 24.6% | PASS |
| ac_writes | `oltp_insert_ac` | 24.76ms | 76.00ms | 3.1× | 37.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 23.49ms | 83.44ms | 3.6× | 23.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.68ms | 70.52ms | 3.4× | 45.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 21.72ms | 93.95ms | 4.3× | 49.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.57ms | 73.86ms | 2.9× | 39.7% | PASS |
| ac_writes | `types_delete_insert_ac` | 18.78ms | 62.46ms | 3.3× | 34.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 24.62ms | 75.39ms | 3.1× | 29.5% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.45ms | 27.48ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_range_select` | 13.55ms | 10.59ms | 0.8× | 1.6% | PASS |
| mem_reads | `oltp_sum_range` | 12.20ms | 10.39ms | 0.9× | 1.0% | PASS |
| mem_reads | `oltp_order_range` | 2.74ms | 2.53ms | 0.9× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 3.52ms | 3.39ms | 1.0× | 0.9% | PASS |
| mem_reads | `oltp_index_scan` | 3.12ms | 4.46ms | 1.4× | 1.1% | PASS |
| mem_reads | `select_random_points` | 17.29ms | 15.84ms | 0.9× | 1.7% | PASS |
| mem_reads | `select_random_ranges` | 2.83ms | 4.12ms | 1.5× | 1.3% | PASS |
| mem_reads | `covering_index_scan` | 3.31ms | 3.38ms | 1.0× | 1.7% | PASS |
| mem_reads | `groupby_scan` | 28.14ms | 28.40ms | 1.0× | 0.8% | PASS |
| mem_reads | `index_join` | 8.72ms | 6.77ms | 0.8× | 1.2% | PASS |
| mem_reads | `index_join_scan` | 3.16ms | 4.48ms | 1.4× | 1.3% | PASS |
| mem_reads | `types_table_scan` | 882.78ms | 966.52ms | 1.1× | 0.5% | PASS |
| mem_reads | `table_scan` | 1.02s | 1.06s | 1.0× | 1.6% | PASS |
| mem_reads | `oltp_read_only` | 109.03ms | 102.64ms | 0.9× | 2.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 178.19ms | 278.33ms | 1.6× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 13.63ms | 30.39ms | 2.2× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 53.87ms | 118.11ms | 2.2× | 1.9% | PASS |
| mem_writes | `oltp_update_non_index` | 41.06ms | 70.41ms | 1.7× | 2.6% | PASS |
| mem_writes | `oltp_delete_insert` | 44.72ms | 86.28ms | 1.9× | 1.5% | PASS |
| mem_writes | `oltp_write_only` | 23.29ms | 51.92ms | 2.2× | 1.8% | PASS |
| mem_writes | `types_delete_insert` | 31.64ms | 44.24ms | 1.4× | 1.9% | PASS |
| mem_writes | `oltp_read_write` | 79.67ms | 113.39ms | 1.4× | 2.7% | PASS |
| file_reads | `oltp_point_select` | 98.37ms | 44.60ms | 0.5× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 21.98ms | 12.54ms | 0.6× | 2.0% | PASS |
| file_reads | `oltp_sum_range` | 20.13ms | 12.48ms | 0.6× | 1.3% | PASS |
| file_reads | `oltp_order_range` | 3.64ms | 2.80ms | 0.8× | 0.8% | PASS |
| file_reads | `oltp_distinct_range` | 4.46ms | 3.63ms | 0.8× | 0.7% | PASS |
| file_reads | `oltp_index_scan` | 10.42ms | 6.67ms | 0.6× | 0.9% | PASS |
| file_reads | `select_random_points` | 26.71ms | 18.31ms | 0.7× | 2.3% | PASS |
| file_reads | `select_random_ranges` | 9.84ms | 5.93ms | 0.6× | 0.7% | PASS |
| file_reads | `covering_index_scan` | 10.61ms | 5.60ms | 0.5× | 0.8% | PASS |
| file_reads | `groupby_scan` | 29.32ms | 28.80ms | 1.0× | 0.7% | PASS |
| file_reads | `index_join` | 13.96ms | 9.00ms | 0.6× | 2.6% | PASS |
| file_reads | `index_join_scan` | 4.18ms | 5.13ms | 1.2× | 2.6% | PASS |
| file_reads | `types_table_scan` | 1.06s | 1.04s | 1.0× | 3.3% | PASS |
| file_reads | `table_scan` | 1.16s | 1.11s | 1.0× | 2.6% | PASS |
| file_reads | `oltp_read_only` | 217.72ms | 128.34ms | 0.6× | 2.7% | PASS |
| file_writes | `oltp_bulk_insert` | 265.15ms | 358.23ms | 1.4× | 5.4% | PASS |
| file_writes | `oltp_insert` | 29.74ms | 57.16ms | 1.9× | 3.5% | PASS |
| file_writes | `oltp_update_index` | 183.52ms | 208.65ms | 1.1× | 7.0% | PASS |
| file_writes | `oltp_update_non_index` | 156.12ms | 136.98ms | 0.9× | 3.8% | PASS |
| file_writes | `oltp_delete_insert` | 195.06ms | 158.01ms | 0.8× | 3.8% | PASS |
| file_writes | `oltp_write_only` | 132.35ms | 110.60ms | 0.8× | 8.3% | PASS |
| file_writes | `types_delete_insert` | 156.69ms | 89.38ms | 0.6× | 11.4% | PASS |
| file_writes | `oltp_read_write` | 195.61ms | 173.05ms | 0.9× | 5.3% | PASS |
| ac_reads | `oltp_point_select` | 49.52ms | 44.15ms | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_range_select` | 16.61ms | 12.39ms | 0.7× | 1.2% | PASS |
| ac_reads | `oltp_sum_range` | 15.18ms | 12.43ms | 0.8× | 1.1% | PASS |
| ac_reads | `oltp_order_range` | 3.21ms | 2.80ms | 0.9× | 0.7% | PASS |
| ac_reads | `oltp_distinct_range` | 3.95ms | 3.62ms | 0.9× | 0.6% | PASS |
| ac_reads | `oltp_index_scan` | 5.74ms | 6.66ms | 1.2× | 0.9% | PASS |
| ac_reads | `select_random_points` | 20.71ms | 18.03ms | 0.9× | 1.6% | PASS |
| ac_reads | `select_random_ranges` | 5.11ms | 5.90ms | 1.2× | 0.8% | PASS |
| ac_reads | `covering_index_scan` | 5.89ms | 5.58ms | 0.9× | 0.6% | PASS |
| ac_reads | `groupby_scan` | 28.76ms | 28.75ms | 1.0× | 0.6% | PASS |
| ac_reads | `index_join` | 10.99ms | 8.74ms | 0.8× | 1.5% | PASS |
| ac_reads | `index_join_scan` | 3.70ms | 5.08ms | 1.4× | 2.0% | PASS |
| ac_reads | `types_table_scan` | 974.28ms | 1.00s | 1.0× | 4.2% | PASS |
| ac_reads | `table_scan` | 1.13s | 1.09s | 1.0× | 3.4% | PASS |
| ac_reads | `oltp_read_only` | 143.54ms | 128.66ms | 0.9× | 1.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 17.49ms | 46.05ms | 2.6× | 6.1% | PASS |
| ac_writes | `oltp_insert_ac` | 19.39ms | 55.34ms | 2.9× | 6.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 20.18ms | 67.76ms | 3.4× | 9.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 16.38ms | 52.52ms | 3.2× | 6.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 19.54ms | 61.29ms | 3.1× | 9.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 18.91ms | 63.94ms | 3.4× | 10.9% | PASS |
| ac_writes | `types_delete_insert_ac` | 17.58ms | 55.15ms | 3.1× | 6.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 24.36ms | 68.08ms | 2.8× | 7.1% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 34.40ms | 37.97ms | 1.1× | 2.5% | PASS |
| mem_reads | `oltp_range_select` | 16.68ms | 14.44ms | 0.9× | 1.4% | PASS |
| mem_reads | `oltp_sum_range` | 15.06ms | 13.75ms | 0.9× | 1.7% | PASS |
| mem_reads | `oltp_order_range` | 3.36ms | 3.29ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 4.26ms | 4.39ms | 1.0× | 1.6% | PASS |
| mem_reads | `oltp_index_scan` | 3.92ms | 6.05ms | 1.5× | 2.1% | PASS |
| mem_reads | `select_random_points` | 20.65ms | 20.45ms | 1.0× | 2.0% | PASS |
| mem_reads | `select_random_ranges` | 3.33ms | 5.26ms | 1.6× | 2.0% | PASS |
| mem_reads | `covering_index_scan` | 4.12ms | 4.56ms | 1.1× | 1.8% | PASS |
| mem_reads | `groupby_scan` | 33.76ms | 35.22ms | 1.0× | 1.0% | PASS |
| mem_reads | `index_join` | 10.14ms | 9.08ms | 0.9× | 3.4% | PASS |
| mem_reads | `index_join_scan` | 3.73ms | 5.50ms | 1.5× | 3.3% | PASS |
| mem_reads | `types_table_scan` | 1.05s | 1.20s | 1.1× | 2.0% | PASS |
| mem_reads | `table_scan` | 1.21s | 1.30s | 1.1× | 2.4% | PASS |
| mem_reads | `oltp_read_only` | 136.92ms | 140.12ms | 1.0× | 1.6% | PASS |
| mem_writes | `oltp_bulk_insert` | 232.91ms | 367.53ms | 1.6× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 17.88ms | 39.66ms | 2.2× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 62.81ms | 144.88ms | 2.3× | 1.7% | FAIL |
| mem_writes | `oltp_update_non_index` | 46.24ms | 88.11ms | 1.9× | 1.9% | PASS |
| mem_writes | `oltp_delete_insert` | 51.44ms | 107.12ms | 2.1× | 1.6% | PASS |
| mem_writes | `oltp_write_only` | 26.62ms | 64.00ms | 2.4× | 1.6% | FAIL |
| mem_writes | `types_delete_insert` | 36.48ms | 55.97ms | 1.5× | 2.0% | PASS |
| mem_writes | `oltp_read_write` | 95.06ms | 149.59ms | 1.6× | 2.1% | PASS |
| file_reads | `oltp_point_select` | 105.11ms | 55.70ms | 0.5× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 23.77ms | 16.16ms | 0.7× | 2.8% | PASS |
| file_reads | `oltp_sum_range` | 22.84ms | 15.68ms | 0.7× | 1.8% | PASS |
| file_reads | `oltp_order_range` | 4.19ms | 3.53ms | 0.8× | 2.2% | PASS |
| file_reads | `oltp_distinct_range` | 5.26ms | 4.69ms | 0.9× | 1.8% | PASS |
| file_reads | `oltp_index_scan` | 11.05ms | 8.16ms | 0.7× | 1.8% | PASS |
| file_reads | `select_random_points` | 29.95ms | 23.34ms | 0.8× | 3.0% | PASS |
| file_reads | `select_random_ranges` | 10.22ms | 7.04ms | 0.7× | 1.7% | PASS |
| file_reads | `covering_index_scan` | 11.29ms | 6.38ms | 0.6× | 1.5% | PASS |
| file_reads | `groupby_scan` | 34.93ms | 35.64ms | 1.0× | 1.4% | PASS |
| file_reads | `index_join` | 14.53ms | 10.86ms | 0.7× | 3.1% | PASS |
| file_reads | `index_join_scan` | 4.74ms | 5.72ms | 1.2× | 3.2% | PASS |
| file_reads | `types_table_scan` | 1.08s | 1.21s | 1.1× | 2.0% | PASS |
| file_reads | `table_scan` | 1.18s | 1.30s | 1.1× | 1.5% | PASS |
| file_reads | `oltp_read_only` | 242.03ms | 167.22ms | 0.7× | 1.9% | PASS |
| file_writes | `oltp_bulk_insert` | 251.71ms | 379.52ms | 1.5× | 0.9% | PASS |
| file_writes | `oltp_insert` | 25.33ms | 46.80ms | 1.8× | 1.5% | PASS |
| file_writes | `oltp_update_index` | 95.89ms | 161.54ms | 1.7× | 1.4% | PASS |
| file_writes | `oltp_update_non_index` | 87.30ms | 101.86ms | 1.2× | 10.9% | PASS |
| file_writes | `oltp_delete_insert` | 85.62ms | 120.45ms | 1.4× | 2.2% | PASS |
| file_writes | `oltp_write_only` | 57.51ms | 76.62ms | 1.3× | 2.1% | PASS |
| file_writes | `types_delete_insert` | 62.80ms | 64.93ms | 1.0× | 2.2% | PASS |
| file_writes | `oltp_read_write` | 125.22ms | 160.88ms | 1.3× | 2.0% | PASS |
| ac_reads | `oltp_point_select` | 56.85ms | 55.72ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_range_select` | 19.52ms | 16.34ms | 0.8× | 2.3% | PASS |
| ac_reads | `oltp_sum_range` | 17.65ms | 15.50ms | 0.9× | 3.2% | PASS |
| ac_reads | `oltp_order_range` | 3.68ms | 3.54ms | 1.0× | 2.9% | PASS |
| ac_reads | `oltp_distinct_range` | 4.75ms | 4.69ms | 1.0× | 2.0% | PASS |
| ac_reads | `oltp_index_scan` | 6.61ms | 8.23ms | 1.2× | 1.9% | PASS |
| ac_reads | `select_random_points` | 24.66ms | 23.37ms | 0.9× | 2.5% | PASS |
| ac_reads | `select_random_ranges` | 5.76ms | 7.07ms | 1.2× | 1.9% | PASS |
| ac_reads | `covering_index_scan` | 6.75ms | 6.54ms | 1.0× | 2.3% | PASS |
| ac_reads | `groupby_scan` | 34.65ms | 36.01ms | 1.0× | 2.2% | PASS |
| ac_reads | `index_join` | 11.90ms | 10.79ms | 0.9× | 2.7% | PASS |
| ac_reads | `index_join_scan` | 4.14ms | 5.80ms | 1.4× | 2.6% | PASS |
| ac_reads | `types_table_scan` | 1.04s | 1.19s | 1.1× | 0.8% | PASS |
| ac_reads | `table_scan` | 1.20s | 1.30s | 1.1× | 2.3% | PASS |
| ac_reads | `oltp_read_only` | 167.12ms | 165.62ms | 1.0× | 1.2% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.04ms | 57.30ms | 2.6× | 6.1% | PASS |
| ac_writes | `oltp_insert_ac` | 24.22ms | 72.23ms | 3.0× | 3.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.16ms | 83.48ms | 3.2× | 5.3% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.78ms | 65.91ms | 3.0× | 4.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.29ms | 75.01ms | 3.1× | 4.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.95ms | 74.02ms | 3.1× | 3.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.36ms | 68.80ms | 3.1× | 6.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.13ms | 81.56ms | 2.6× | 4.2% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.37ms | 23.38ms | 1.2× | 1.7% | PASS |
| mem_reads | `oltp_range_select` | 12.12ms | 13.17ms | 1.1× | 1.9% | PASS |
| mem_reads | `oltp_sum_range` | 11.68ms | 12.53ms | 1.1× | 2.4% | PASS |
| mem_reads | `oltp_order_range` | 2.37ms | 2.50ms | 1.1× | 2.8% | PASS |
| mem_reads | `oltp_distinct_range` | 2.87ms | 3.12ms | 1.1× | 2.1% | PASS |
| mem_reads | `oltp_index_scan` | 2.76ms | 3.60ms | 1.3× | 2.1% | PASS |
| mem_reads | `select_random_points` | 17.49ms | 20.94ms | 1.2× | 1.2% | PASS |
| mem_reads | `select_random_ranges` | 4.61ms | 5.47ms | 1.2× | 2.1% | PASS |
| mem_reads | `covering_index_scan` | 2.41ms | 2.60ms | 1.1× | 1.6% | PASS |
| mem_reads | `groupby_scan` | 23.54ms | 25.89ms | 1.1× | 0.4% | PASS |
| mem_reads | `index_join` | 5.35ms | 7.13ms | 1.3× | 1.3% | PASS |
| mem_reads | `index_join_scan` | 2.56ms | 4.12ms | 1.6× | 2.4% | PASS |
| mem_reads | `types_table_scan` | 744.17ms | 797.18ms | 1.1× | 0.7% | PASS |
| mem_reads | `table_scan` | 865.21ms | 875.24ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_read_only` | 87.36ms | 100.05ms | 1.1× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 133.41ms | 186.56ms | 1.4× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 11.18ms | 19.88ms | 1.8× | 0.6% | PASS |
| mem_writes | `oltp_update_index` | 41.26ms | 80.25ms | 1.9× | 1.8% | PASS |
| mem_writes | `oltp_update_non_index` | 28.73ms | 50.85ms | 1.8× | 1.2% | PASS |
| mem_writes | `oltp_delete_insert` | 30.30ms | 58.65ms | 1.9× | 1.8% | PASS |
| mem_writes | `oltp_write_only` | 16.70ms | 36.04ms | 2.2× | 2.9% | PASS |
| mem_writes | `types_delete_insert` | 19.49ms | 32.02ms | 1.6× | 1.4% | PASS |
| mem_writes | `oltp_read_write` | 57.67ms | 92.97ms | 1.6× | 0.8% | PASS |
| file_reads | `oltp_point_select` | 40.14ms | 27.82ms | 0.7× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 13.97ms | 13.58ms | 1.0× | 2.2% | PASS |
| file_reads | `oltp_sum_range` | 14.12ms | 13.20ms | 0.9× | 2.4% | PASS |
| file_reads | `oltp_order_range` | 2.67ms | 2.61ms | 1.0× | 2.4% | PASS |
| file_reads | `oltp_distinct_range` | 3.32ms | 3.28ms | 1.0× | 2.0% | PASS |
| file_reads | `oltp_index_scan` | 5.23ms | 4.58ms | 0.9× | 1.8% | PASS |
| file_reads | `select_random_points` | 20.14ms | 22.42ms | 1.1× | 1.6% | PASS |
| file_reads | `select_random_ranges` | 6.91ms | 6.07ms | 0.9× | 1.7% | PASS |
| file_reads | `covering_index_scan` | 4.55ms | 3.19ms | 0.7× | 2.7% | PASS |
| file_reads | `groupby_scan` | 23.94ms | 26.08ms | 1.1× | 0.5% | PASS |
| file_reads | `index_join` | 6.69ms | 7.84ms | 1.2× | 2.4% | PASS |
| file_reads | `index_join_scan` | 3.08ms | 4.54ms | 1.5× | 2.7% | PASS |
| file_reads | `types_table_scan` | 752.91ms | 797.73ms | 1.1× | 0.7% | PASS |
| file_reads | `table_scan` | 870.88ms | 877.30ms | 1.0× | 2.6% | PASS |
| file_reads | `oltp_read_only` | 117.80ms | 107.44ms | 0.9× | 0.8% | PASS |
| file_writes | `oltp_bulk_insert` | 184.81ms | 242.21ms | 1.3× | 0.9% | PASS |
| file_writes | `oltp_insert` | 26.89ms | 39.78ms | 1.5× | 2.1% | PASS |
| file_writes | `oltp_update_index` | 143.56ms | 145.78ms | 1.0× | 2.2% | PASS |
| file_writes | `oltp_update_non_index` | 119.88ms | 102.96ms | 0.9× | 0.9% | PASS |
| file_writes | `oltp_delete_insert` | 120.02ms | 115.02ms | 1.0× | 2.6% | PASS |
| file_writes | `oltp_write_only` | 88.29ms | 83.17ms | 0.9× | 1.4% | PASS |
| file_writes | `types_delete_insert` | 81.00ms | 64.76ms | 0.8× | 3.8% | PASS |
| file_writes | `oltp_read_write` | 130.23ms | 141.75ms | 1.1× | 2.0% | PASS |
| ac_reads | `oltp_point_select` | 25.79ms | 27.52ms | 1.1× | 1.1% | PASS |
| ac_reads | `oltp_range_select` | 12.92ms | 13.54ms | 1.0× | 2.7% | PASS |
| ac_reads | `oltp_sum_range` | 12.36ms | 13.00ms | 1.1× | 4.3% | PASS |
| ac_reads | `oltp_order_range` | 2.48ms | 2.56ms | 1.0× | 2.5% | PASS |
| ac_reads | `oltp_distinct_range` | 3.11ms | 3.22ms | 1.0× | 2.3% | PASS |
| ac_reads | `oltp_index_scan` | 3.64ms | 4.36ms | 1.2× | 3.4% | PASS |
| ac_reads | `select_random_points` | 18.02ms | 21.35ms | 1.2× | 2.0% | PASS |
| ac_reads | `select_random_ranges` | 5.32ms | 5.86ms | 1.1× | 1.6% | PASS |
| ac_reads | `covering_index_scan` | 3.13ms | 3.00ms | 1.0× | 1.2% | PASS |
| ac_reads | `groupby_scan` | 23.66ms | 25.95ms | 1.1× | 0.6% | PASS |
| ac_reads | `index_join` | 5.88ms | 7.55ms | 1.3× | 2.0% | PASS |
| ac_reads | `index_join_scan` | 2.75ms | 4.01ms | 1.5× | 5.0% | PASS |
| ac_reads | `types_table_scan` | 748.44ms | 797.88ms | 1.1× | 0.7% | PASS |
| ac_reads | `table_scan` | 842.06ms | 874.94ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_read_only` | 97.29ms | 106.62ms | 1.1× | 0.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 33.55ms | 83.86ms | 2.5× | 4.2% | PASS |
| ac_writes | `oltp_insert_ac` | 35.24ms | 94.52ms | 2.7× | 3.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 36.26ms | 99.49ms | 2.7× | 4.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 33.52ms | 90.17ms | 2.7× | 3.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 35.25ms | 95.93ms | 2.7× | 3.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 35.14ms | 94.37ms | 2.7× | 3.7% | PASS |
| ac_writes | `types_delete_insert_ac` | 33.32ms | 89.72ms | 2.7× | 4.7% | PASS |
| ac_writes | `oltp_read_write_ac` | 38.19ms | 102.51ms | 2.7× | 5.8% | PASS |

</details>

</details>

## Version-control latency

Wall time: 1m 22s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 50.01ms | 130.00ms | 38.5% | 1.6% | PASS |
| `status_dirty_many_tables` | 51.57ms | 130.00ms | 39.7% | 0.7% | PASS |
| `diff_regular_working_one_table` | 46.50ms | 120.00ms | 38.7% | 0.8% | PASS |
| `diff_regular_working_many_tables` | 53.58ms | 140.00ms | 38.3% | 0.7% | PASS |
| `diff_stat_working_many_tables` | 53.59ms | 140.00ms | 38.3% | 0.4% | PASS |
| `diff_schema_working_many_tables` | 53.93ms | 140.00ms | 38.5% | 0.5% | PASS |
| `branch_list_many_branches` | 13.59ms | 35.00ms | 38.8% | 0.7% | PASS |
| `branch_create_delete` | 21.56ms | 40.00ms | 53.9% | 1.1% | PASS |
| `checkout_branch_clean` | 88.38ms | 150.00ms | 58.9% | 0.9% | PASS |
| `merge_data_no_conflicts` | 26.23ms | 50.00ms | 52.5% | 1.4% | PASS |
| `merge_schema_no_conflicts` | 14.12ms | 35.00ms | 40.3% | 4.9% | PASS |
| `merge_data_conflicts` | 19.42ms | 180.00ms | 10.8% | 2.4% | PASS |
| `merge_data_conflicts_with_resolve` | 17.11ms | 180.00ms | 9.5% | 0.4% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
