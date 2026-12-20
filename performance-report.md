# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-20 16:58 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/50643406352)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 9.93s | 10.45s | 1.1× | 1.4% | **PASS** |
| Writes | 1.91s | 3.27s | 1.7× | 1.1% | **PASS** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 10.70s | 10.62s | 1.0× | 1.1% | **PASS** |
| Writes | 3.95s | 4.55s | 1.2× | 3.2% | **PASS** |
| Autocommit writes | 820.98ms | 2.42s | 2.9× | 6.2% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.98s | 2.12s | 1.1× | 1.0% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.48s | 2.67s | 1.1× | 3.3% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.73s | 2.86s | 1.0× | 1.5% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 2.74s | 2.79s | 1.0× | 1.1% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 330.08ms | 560.18ms | 1.7× | 1.0% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 483.79ms | 841.48ms | 1.7× | 2.5% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 604.71ms | 1.05s | 1.7× | 1.4% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 490.85ms | 819.97ms | 1.7× | 0.7% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 2.20s | 2.18s | 1.0× | 0.8% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.62s | 2.70s | 1.0× | 3.4% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 3.00s | 2.92s | 1.0× | 1.4% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.88s | 2.82s | 1.0× | 0.7% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 855.46ms | 880.71ms | 1.0× | 3.2% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.20s | 1.31s | 1.1× | 3.6% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 839.36ms | 1.15s | 1.4× | 1.8% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.06s | 1.20s | 1.1× | 3.2% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 2.06s | 2.18s | 1.1× | 0.9% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 2.48s | 2.65s | 1.1× | 3.3% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.62s | 2.86s | 1.1× | 1.8% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 2.77s | 2.81s | 1.0× | 0.8% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 149.91ms | 501.72ms | 3.3× | 15.5% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 227.26ms | 631.98ms | 2.8× | 5.7% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 194.11ms | 572.39ms | 2.9× | 4.8% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 249.71ms | 712.86ms | 2.9× | 6.2% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 18.52ms | 21.76ms | 1.2× | 1.5% | PASS |
| mem_reads | `oltp_range_select` | 8.53ms | 8.69ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_sum_range` | 7.19ms | 8.44ms | 1.2× | 1.1% | PASS |
| mem_reads | `oltp_order_range` | 2.10ms | 2.23ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_distinct_range` | 2.90ms | 3.07ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 3.01ms | 3.66ms | 1.2× | 1.1% | PASS |
| mem_reads | `select_random_points` | 8.08ms | 8.61ms | 1.1× | 0.8% | PASS |
| mem_reads | `select_random_ranges` | 2.47ms | 3.01ms | 1.2× | 0.9% | PASS |
| mem_reads | `covering_index_scan` | 3.27ms | 3.13ms | 1.0× | 1.3% | PASS |
| mem_reads | `groupby_scan` | 24.19ms | 26.96ms | 1.1× | 0.6% | PASS |
| mem_reads | `index_join` | 4.50ms | 6.00ms | 1.3× | 1.4% | PASS |
| mem_reads | `index_join_scan` | 2.70ms | 3.88ms | 1.4× | 2.8% | PASS |
| mem_reads | `types_table_scan` | 855.07ms | 923.89ms | 1.1× | 0.6% | PASS |
| mem_reads | `table_scan` | 957.21ms | 1.01s | 1.1× | 0.5% | PASS |
| mem_reads | `oltp_read_only` | 79.35ms | 88.60ms | 1.1× | 1.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 133.83ms | 205.57ms | 1.5× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 11.63ms | 21.44ms | 1.8× | 0.6% | PASS |
| mem_writes | `oltp_update_index` | 39.05ms | 75.31ms | 1.9× | 1.0% | PASS |
| mem_writes | `oltp_update_non_index` | 27.52ms | 47.73ms | 1.7× | 1.4% | PASS |
| mem_writes | `oltp_delete_insert` | 33.82ms | 57.93ms | 1.7× | 1.0% | PASS |
| mem_writes | `oltp_write_only` | 16.76ms | 37.65ms | 2.2× | 0.7% | PASS |
| mem_writes | `types_delete_insert` | 18.59ms | 29.93ms | 1.6× | 1.0% | PASS |
| mem_writes | `oltp_read_write` | 48.88ms | 84.62ms | 1.7× | 0.6% | PASS |
| file_reads | `oltp_point_select` | 86.43ms | 38.15ms | 0.4× | 0.7% | PASS |
| file_reads | `oltp_range_select` | 15.63ms | 10.48ms | 0.7× | 0.8% | PASS |
| file_reads | `oltp_sum_range` | 14.63ms | 10.39ms | 0.7× | 0.9% | PASS |
| file_reads | `oltp_order_range` | 2.99ms | 2.51ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_distinct_range` | 3.73ms | 3.34ms | 0.9× | 0.8% | PASS |
| file_reads | `oltp_index_scan` | 10.18ms | 5.85ms | 0.6× | 0.8% | PASS |
| file_reads | `select_random_points` | 15.49ms | 10.75ms | 0.7× | 0.7% | PASS |
| file_reads | `select_random_ranges` | 9.53ms | 4.85ms | 0.5× | 0.7% | PASS |
| file_reads | `covering_index_scan` | 10.51ms | 5.23ms | 0.5× | 1.0% | PASS |
| file_reads | `groupby_scan` | 25.06ms | 27.23ms | 1.1× | 0.8% | PASS |
| file_reads | `index_join` | 8.40ms | 7.48ms | 0.9× | 0.8% | PASS |
| file_reads | `index_join_scan` | 3.49ms | 4.00ms | 1.1× | 0.8% | PASS |
| file_reads | `types_table_scan` | 853.19ms | 922.74ms | 1.1× | 0.5% | PASS |
| file_reads | `table_scan` | 960.94ms | 1.01s | 1.1× | 0.5% | PASS |
| file_reads | `oltp_read_only` | 178.77ms | 113.00ms | 0.6× | 0.7% | PASS |
| file_writes | `oltp_bulk_insert` | 178.22ms | 250.69ms | 1.4× | 3.5% | PASS |
| file_writes | `oltp_insert` | 27.80ms | 33.04ms | 1.2× | 5.2% | PASS |
| file_writes | `oltp_update_index` | 137.22ms | 133.91ms | 1.0× | 2.6% | PASS |
| file_writes | `oltp_update_non_index` | 111.49ms | 94.89ms | 0.9× | 3.2% | PASS |
| file_writes | `oltp_delete_insert` | 117.15ms | 109.85ms | 0.9× | 2.1% | PASS |
| file_writes | `oltp_write_only` | 88.70ms | 78.16ms | 0.9× | 3.1% | PASS |
| file_writes | `types_delete_insert` | 74.25ms | 55.96ms | 0.8× | 7.4% | PASS |
| file_writes | `oltp_read_write` | 120.63ms | 124.21ms | 1.0× | 3.1% | PASS |
| ac_reads | `oltp_point_select` | 39.49ms | 38.26ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 11.14ms | 10.50ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_sum_range` | 9.85ms | 10.37ms | 1.1× | 1.1% | PASS |
| ac_reads | `oltp_order_range` | 2.53ms | 2.51ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 3.26ms | 3.33ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_index_scan` | 5.57ms | 5.85ms | 1.1× | 0.8% | PASS |
| ac_reads | `select_random_points` | 10.99ms | 10.80ms | 1.0× | 1.1% | PASS |
| ac_reads | `select_random_ranges` | 4.92ms | 4.85ms | 1.0× | 0.6% | PASS |
| ac_reads | `covering_index_scan` | 5.87ms | 5.25ms | 0.9× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 24.72ms | 27.31ms | 1.1× | 0.9% | PASS |
| ac_reads | `index_join` | 6.14ms | 7.63ms | 1.2× | 1.3% | PASS |
| ac_reads | `index_join_scan` | 3.13ms | 4.07ms | 1.3× | 1.1% | PASS |
| ac_reads | `types_table_scan` | 861.41ms | 928.71ms | 1.1× | 0.6% | PASS |
| ac_reads | `table_scan` | 959.24ms | 1.01s | 1.1× | 0.5% | PASS |
| ac_reads | `oltp_read_only` | 108.84ms | 112.13ms | 1.0× | 0.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 17.32ms | 47.25ms | 2.7× | 15.1% | PASS |
| ac_writes | `oltp_insert_ac` | 18.76ms | 58.83ms | 3.1× | 11.8% | PASS |
| ac_writes | `oltp_update_index_ac` | 20.85ms | 75.99ms | 3.6× | 14.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 16.84ms | 59.83ms | 3.6× | 15.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 18.43ms | 67.74ms | 3.7× | 23.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 18.72ms | 63.85ms | 3.4× | 15.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 16.38ms | 56.26ms | 3.4× | 15.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 22.62ms | 71.98ms | 3.2× | 17.5% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 31.50ms | 31.26ms | 1.0× | 2.2% | PASS |
| mem_reads | `oltp_range_select` | 14.22ms | 12.40ms | 0.9× | 3.7% | PASS |
| mem_reads | `oltp_sum_range` | 13.50ms | 11.54ms | 0.9× | 3.3% | PASS |
| mem_reads | `oltp_order_range` | 3.00ms | 2.93ms | 1.0× | 3.9% | PASS |
| mem_reads | `oltp_distinct_range` | 3.94ms | 3.91ms | 1.0× | 4.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.54ms | 5.03ms | 1.4× | 5.3% | PASS |
| mem_reads | `select_random_points` | 20.89ms | 19.23ms | 0.9× | 3.0% | PASS |
| mem_reads | `select_random_ranges` | 3.05ms | 4.57ms | 1.5× | 4.0% | PASS |
| mem_reads | `covering_index_scan` | 3.48ms | 3.70ms | 1.1× | 3.7% | PASS |
| mem_reads | `groupby_scan` | 33.87ms | 32.97ms | 1.0× | 1.7% | PASS |
| mem_reads | `index_join` | 10.89ms | 8.19ms | 0.8× | 5.2% | PASS |
| mem_reads | `index_join_scan` | 3.31ms | 5.24ms | 1.6× | 3.1% | PASS |
| mem_reads | `types_table_scan` | 1.03s | 1.15s | 1.1× | 1.8% | PASS |
| mem_reads | `table_scan` | 1.19s | 1.26s | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_read_only` | 121.38ms | 120.31ms | 1.0× | 2.4% | PASS |
| mem_writes | `oltp_bulk_insert` | 188.79ms | 295.98ms | 1.6× | 2.0% | PASS |
| mem_writes | `oltp_insert` | 14.81ms | 32.79ms | 2.2× | 2.9% | PASS |
| mem_writes | `oltp_update_index` | 56.55ms | 124.81ms | 2.2× | 2.8% | PASS |
| mem_writes | `oltp_update_non_index` | 40.31ms | 73.72ms | 1.8× | 2.7% | PASS |
| mem_writes | `oltp_delete_insert` | 45.88ms | 88.34ms | 1.9× | 2.5% | PASS |
| mem_writes | `oltp_write_only` | 23.88ms | 53.46ms | 2.2× | 2.4% | PASS |
| mem_writes | `types_delete_insert` | 33.20ms | 47.02ms | 1.4× | 1.8% | PASS |
| mem_writes | `oltp_read_write` | 80.36ms | 125.37ms | 1.6× | 2.1% | PASS |
| file_reads | `oltp_point_select` | 62.79ms | 38.86ms | 0.6× | 2.7% | PASS |
| file_reads | `oltp_range_select` | 17.69ms | 13.27ms | 0.7× | 3.3% | PASS |
| file_reads | `oltp_sum_range` | 17.13ms | 12.71ms | 0.7× | 2.7% | PASS |
| file_reads | `oltp_order_range` | 3.47ms | 3.12ms | 0.9× | 3.4% | PASS |
| file_reads | `oltp_distinct_range` | 4.42ms | 4.13ms | 0.9× | 4.3% | PASS |
| file_reads | `oltp_index_scan` | 6.73ms | 6.17ms | 0.9× | 3.5% | PASS |
| file_reads | `select_random_points` | 24.96ms | 20.82ms | 0.8× | 3.4% | PASS |
| file_reads | `select_random_ranges` | 6.13ms | 5.36ms | 0.9× | 3.7% | PASS |
| file_reads | `covering_index_scan` | 6.63ms | 4.69ms | 0.7× | 3.5% | PASS |
| file_reads | `groupby_scan` | 34.23ms | 33.00ms | 1.0× | 1.9% | PASS |
| file_reads | `index_join` | 12.59ms | 9.30ms | 0.7× | 5.3% | PASS |
| file_reads | `index_join_scan` | 3.76ms | 5.56ms | 1.5× | 4.5% | PASS |
| file_reads | `types_table_scan` | 1.05s | 1.16s | 1.1× | 1.9% | PASS |
| file_reads | `table_scan` | 1.20s | 1.25s | 1.0× | 1.5% | PASS |
| file_reads | `oltp_read_only` | 164.79ms | 130.04ms | 0.8× | 1.7% | PASS |
| file_writes | `oltp_bulk_insert` | 270.73ms | 368.65ms | 1.4× | 3.8% | PASS |
| file_writes | `oltp_insert` | 26.69ms | 58.70ms | 2.2× | 10.7% | PASS |
| file_writes | `oltp_update_index` | 167.58ms | 215.08ms | 1.3× | 2.7% | PASS |
| file_writes | `oltp_update_non_index` | 137.21ms | 139.29ms | 1.0× | 3.3% | PASS |
| file_writes | `oltp_delete_insert` | 173.26ms | 159.86ms | 0.9× | 3.3% | PASS |
| file_writes | `oltp_write_only` | 112.12ms | 109.09ms | 1.0× | 1.2% | PASS |
| file_writes | `types_delete_insert` | 137.53ms | 83.41ms | 0.6× | 7.6% | PASS |
| file_writes | `oltp_read_write` | 172.14ms | 179.66ms | 1.0× | 5.6% | PASS |
| ac_reads | `oltp_point_select` | 41.68ms | 37.87ms | 0.9× | 3.1% | PASS |
| ac_reads | `oltp_range_select` | 15.81ms | 13.35ms | 0.8× | 3.4% | PASS |
| ac_reads | `oltp_sum_range` | 14.96ms | 12.61ms | 0.8× | 3.0% | PASS |
| ac_reads | `oltp_order_range` | 3.28ms | 3.10ms | 0.9× | 3.5% | PASS |
| ac_reads | `oltp_distinct_range` | 4.19ms | 4.08ms | 1.0× | 3.3% | PASS |
| ac_reads | `oltp_index_scan` | 4.93ms | 6.01ms | 1.2× | 3.3% | PASS |
| ac_reads | `select_random_points` | 23.00ms | 20.12ms | 0.9× | 2.0% | PASS |
| ac_reads | `select_random_ranges` | 4.42ms | 5.51ms | 1.2× | 4.5% | PASS |
| ac_reads | `covering_index_scan` | 4.60ms | 4.78ms | 1.0× | 4.8% | PASS |
| ac_reads | `groupby_scan` | 33.84ms | 32.77ms | 1.0× | 1.3% | PASS |
| ac_reads | `index_join` | 12.06ms | 9.34ms | 0.8× | 3.6% | PASS |
| ac_reads | `index_join_scan` | 3.60ms | 5.62ms | 1.6× | 4.1% | PASS |
| ac_reads | `types_table_scan` | 1.01s | 1.14s | 1.1× | 1.8% | PASS |
| ac_reads | `table_scan` | 1.17s | 1.24s | 1.1× | 1.7% | PASS |
| ac_reads | `oltp_read_only` | 133.84ms | 126.39ms | 0.9× | 2.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 26.84ms | 68.24ms | 2.5× | 6.1% | PASS |
| ac_writes | `oltp_insert_ac` | 28.73ms | 76.85ms | 2.7× | 4.0% | PASS |
| ac_writes | `oltp_update_index_ac` | 29.62ms | 87.94ms | 3.0× | 7.8% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 25.99ms | 73.94ms | 2.8× | 5.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 28.30ms | 79.85ms | 2.8× | 6.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 27.77ms | 82.11ms | 3.0× | 3.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 26.92ms | 76.23ms | 2.8× | 6.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 33.10ms | 86.82ms | 2.6× | 5.2% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 34.48ms | 37.98ms | 1.1× | 2.1% | PASS |
| mem_reads | `oltp_range_select` | 16.52ms | 14.01ms | 0.8× | 2.4% | PASS |
| mem_reads | `oltp_sum_range` | 14.79ms | 13.32ms | 0.9× | 1.5% | PASS |
| mem_reads | `oltp_order_range` | 3.27ms | 3.20ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 4.29ms | 4.36ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_index_scan` | 4.04ms | 6.32ms | 1.6× | 1.0% | PASS |
| mem_reads | `select_random_points` | 23.72ms | 21.00ms | 0.9× | 3.3% | PASS |
| mem_reads | `select_random_ranges` | 3.58ms | 5.38ms | 1.5× | 1.3% | PASS |
| mem_reads | `covering_index_scan` | 4.16ms | 4.51ms | 1.1× | 2.0% | PASS |
| mem_reads | `groupby_scan` | 34.13ms | 34.64ms | 1.0× | 0.7% | PASS |
| mem_reads | `index_join` | 10.33ms | 9.04ms | 0.9× | 2.5% | PASS |
| mem_reads | `index_join_scan` | 3.81ms | 5.29ms | 1.4× | 2.2% | PASS |
| mem_reads | `types_table_scan` | 1.12s | 1.22s | 1.1× | 1.4% | PASS |
| mem_reads | `table_scan` | 1.30s | 1.34s | 1.0× | 0.6% | PASS |
| mem_reads | `oltp_read_only` | 151.92ms | 143.76ms | 0.9× | 1.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 238.09ms | 376.35ms | 1.6× | 1.1% | PASS |
| mem_writes | `oltp_insert` | 18.43ms | 40.78ms | 2.2× | 1.1% | PASS |
| mem_writes | `oltp_update_index` | 68.12ms | 150.24ms | 2.2× | 1.7% | PASS |
| mem_writes | `oltp_update_non_index` | 50.29ms | 90.64ms | 1.8× | 2.2% | PASS |
| mem_writes | `oltp_delete_insert` | 55.01ms | 110.27ms | 2.0× | 1.3% | PASS |
| mem_writes | `oltp_write_only` | 29.14ms | 66.76ms | 2.3× | 1.4% | PASS |
| mem_writes | `types_delete_insert` | 39.68ms | 57.94ms | 1.5× | 1.4% | PASS |
| mem_writes | `oltp_read_write` | 105.95ms | 152.49ms | 1.4× | 1.9% | PASS |
| file_reads | `oltp_point_select` | 108.99ms | 56.61ms | 0.5× | 1.1% | PASS |
| file_reads | `oltp_range_select` | 25.68ms | 16.19ms | 0.6× | 1.4% | PASS |
| file_reads | `oltp_sum_range` | 23.82ms | 15.73ms | 0.7× | 1.3% | PASS |
| file_reads | `oltp_order_range` | 4.31ms | 3.50ms | 0.8× | 1.6% | PASS |
| file_reads | `oltp_distinct_range` | 5.29ms | 4.63ms | 0.9× | 1.5% | PASS |
| file_reads | `oltp_index_scan` | 11.49ms | 8.26ms | 0.7× | 1.5% | PASS |
| file_reads | `select_random_points` | 32.90ms | 24.02ms | 0.7× | 2.7% | PASS |
| file_reads | `select_random_ranges` | 10.61ms | 7.15ms | 0.7× | 1.0% | PASS |
| file_reads | `covering_index_scan` | 11.73ms | 6.66ms | 0.6× | 2.0% | PASS |
| file_reads | `groupby_scan` | 36.07ms | 35.38ms | 1.0× | 0.7% | PASS |
| file_reads | `index_join` | 15.62ms | 11.08ms | 0.7× | 2.6% | PASS |
| file_reads | `index_join_scan` | 5.04ms | 5.81ms | 1.2× | 2.0% | PASS |
| file_reads | `types_table_scan` | 1.15s | 1.23s | 1.1× | 1.2% | PASS |
| file_reads | `table_scan` | 1.30s | 1.33s | 1.0× | 0.9% | PASS |
| file_reads | `oltp_read_only` | 253.43ms | 169.14ms | 0.7× | 1.1% | PASS |
| file_writes | `oltp_bulk_insert` | 258.30ms | 392.48ms | 1.5× | 1.1% | PASS |
| file_writes | `oltp_insert` | 25.95ms | 47.98ms | 1.8× | 1.8% | PASS |
| file_writes | `oltp_update_index` | 102.20ms | 168.31ms | 1.6× | 2.4% | PASS |
| file_writes | `oltp_update_non_index` | 92.84ms | 106.27ms | 1.1× | 10.3% | PASS |
| file_writes | `oltp_delete_insert` | 90.71ms | 125.28ms | 1.4× | 1.7% | PASS |
| file_writes | `oltp_write_only` | 60.86ms | 79.17ms | 1.3× | 1.8% | PASS |
| file_writes | `types_delete_insert` | 66.79ms | 66.76ms | 1.0× | 1.8% | PASS |
| file_writes | `oltp_read_write` | 141.70ms | 167.52ms | 1.2× | 2.0% | PASS |
| ac_reads | `oltp_point_select` | 60.27ms | 56.77ms | 0.9× | 1.8% | PASS |
| ac_reads | `oltp_range_select` | 20.63ms | 16.24ms | 0.8× | 2.4% | PASS |
| ac_reads | `oltp_sum_range` | 18.63ms | 15.77ms | 0.8× | 1.3% | PASS |
| ac_reads | `oltp_order_range` | 3.81ms | 3.50ms | 0.9× | 1.4% | PASS |
| ac_reads | `oltp_distinct_range` | 4.82ms | 4.65ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_index_scan` | 6.88ms | 8.23ms | 1.2× | 2.0% | PASS |
| ac_reads | `select_random_points` | 26.33ms | 24.09ms | 0.9× | 4.0% | PASS |
| ac_reads | `select_random_ranges` | 5.80ms | 7.12ms | 1.2× | 1.3% | PASS |
| ac_reads | `covering_index_scan` | 6.91ms | 6.60ms | 1.0× | 2.6% | PASS |
| ac_reads | `groupby_scan` | 35.05ms | 35.27ms | 1.0× | 0.8% | PASS |
| ac_reads | `index_join` | 12.22ms | 10.91ms | 0.9× | 2.1% | PASS |
| ac_reads | `index_join_scan` | 4.45ms | 5.77ms | 1.3× | 3.6% | PASS |
| ac_reads | `types_table_scan` | 1.07s | 1.21s | 1.1× | 3.1% | PASS |
| ac_reads | `table_scan` | 1.17s | 1.29s | 1.1× | 0.5% | PASS |
| ac_reads | `oltp_read_only` | 171.08ms | 164.82ms | 1.0× | 1.2% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.30ms | 57.19ms | 2.6× | 3.7% | PASS |
| ac_writes | `oltp_insert_ac` | 24.39ms | 71.01ms | 2.9× | 5.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.07ms | 80.90ms | 3.2× | 3.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.51ms | 66.16ms | 3.1× | 5.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.10ms | 74.34ms | 3.1× | 5.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.99ms | 72.33ms | 3.0× | 4.5% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.29ms | 68.80ms | 3.1× | 7.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.46ms | 81.67ms | 2.7× | 4.6% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 28.94ms | 33.30ms | 1.2× | 1.1% | PASS |
| mem_reads | `oltp_range_select` | 16.50ms | 18.85ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_sum_range` | 16.12ms | 18.06ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_order_range` | 3.39ms | 3.62ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 4.33ms | 4.62ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 4.11ms | 5.36ms | 1.3× | 1.7% | PASS |
| mem_reads | `select_random_points` | 24.93ms | 29.55ms | 1.2× | 0.8% | PASS |
| mem_reads | `select_random_ranges` | 6.55ms | 7.54ms | 1.2× | 0.9% | PASS |
| mem_reads | `covering_index_scan` | 3.47ms | 3.82ms | 1.1× | 1.4% | PASS |
| mem_reads | `groupby_scan` | 36.22ms | 38.41ms | 1.1× | 0.4% | PASS |
| mem_reads | `index_join` | 7.12ms | 10.01ms | 1.4× | 1.1% | PASS |
| mem_reads | `index_join_scan` | 3.53ms | 5.21ms | 1.5× | 2.0% | PASS |
| mem_reads | `types_table_scan` | 1.10s | 1.17s | 1.1× | 0.9% | PASS |
| mem_reads | `table_scan` | 1.35s | 1.29s | 1.0× | 1.6% | PASS |
| mem_reads | `oltp_read_only` | 133.98ms | 149.36ms | 1.1× | 0.5% | PASS |
| mem_writes | `oltp_bulk_insert` | 196.91ms | 280.54ms | 1.4× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 16.11ms | 29.72ms | 1.8× | 0.6% | PASS |
| mem_writes | `oltp_update_index` | 58.94ms | 117.23ms | 2.0× | 0.7% | PASS |
| mem_writes | `oltp_update_non_index` | 42.07ms | 74.28ms | 1.8× | 0.8% | PASS |
| mem_writes | `oltp_delete_insert` | 42.51ms | 83.95ms | 2.0× | 0.7% | PASS |
| mem_writes | `oltp_write_only` | 22.85ms | 51.77ms | 2.3× | 0.7% | PASS |
| mem_writes | `types_delete_insert` | 26.86ms | 44.95ms | 1.7× | 0.8% | PASS |
| mem_writes | `oltp_read_write` | 84.58ms | 137.53ms | 1.6× | 0.8% | PASS |
| file_reads | `oltp_point_select` | 58.17ms | 39.61ms | 0.7× | 0.6% | PASS |
| file_reads | `oltp_range_select` | 20.48ms | 19.76ms | 1.0× | 0.6% | PASS |
| file_reads | `oltp_sum_range` | 19.75ms | 18.90ms | 1.0× | 0.8% | PASS |
| file_reads | `oltp_order_range` | 3.75ms | 3.73ms | 1.0× | 0.9% | PASS |
| file_reads | `oltp_distinct_range` | 4.69ms | 4.74ms | 1.0× | 0.5% | PASS |
| file_reads | `oltp_index_scan` | 7.40ms | 6.21ms | 0.8× | 0.7% | PASS |
| file_reads | `select_random_points` | 28.64ms | 30.41ms | 1.1× | 0.7% | PASS |
| file_reads | `select_random_ranges` | 9.80ms | 8.31ms | 0.8× | 0.7% | PASS |
| file_reads | `covering_index_scan` | 6.75ms | 4.71ms | 0.7× | 1.3% | PASS |
| file_reads | `groupby_scan` | 36.89ms | 38.60ms | 1.0× | 0.4% | PASS |
| file_reads | `index_join` | 9.25ms | 10.92ms | 1.2× | 0.8% | PASS |
| file_reads | `index_join_scan` | 3.98ms | 5.44ms | 1.4× | 1.1% | PASS |
| file_reads | `types_table_scan` | 1.10s | 1.17s | 1.1× | 1.2% | PASS |
| file_reads | `table_scan` | 1.39s | 1.30s | 0.9× | 1.6% | PASS |
| file_reads | `oltp_read_only` | 181.93ms | 161.24ms | 0.9× | 0.4% | PASS |
| file_writes | `oltp_bulk_insert` | 246.53ms | 339.93ms | 1.4× | 1.8% | PASS |
| file_writes | `oltp_insert` | 30.18ms | 43.43ms | 1.4× | 7.6% | PASS |
| file_writes | `oltp_update_index` | 169.06ms | 188.20ms | 1.1× | 3.2% | PASS |
| file_writes | `oltp_update_non_index` | 135.81ms | 122.71ms | 0.9× | 3.3% | PASS |
| file_writes | `oltp_delete_insert` | 130.87ms | 142.73ms | 1.1× | 3.7% | PASS |
| file_writes | `oltp_write_only` | 100.34ms | 99.61ms | 1.0× | 8.9% | PASS |
| file_writes | `types_delete_insert` | 81.30ms | 79.92ms | 1.0× | 2.9% | PASS |
| file_writes | `oltp_read_write` | 161.37ms | 182.00ms | 1.1× | 2.4% | PASS |
| ac_reads | `oltp_point_select` | 38.37ms | 39.97ms | 1.0× | 0.6% | PASS |
| ac_reads | `oltp_range_select` | 17.77ms | 19.83ms | 1.1× | 1.6% | PASS |
| ac_reads | `oltp_sum_range` | 18.05ms | 19.06ms | 1.1× | 0.8% | PASS |
| ac_reads | `oltp_order_range` | 3.58ms | 3.75ms | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_distinct_range` | 4.49ms | 4.72ms | 1.1× | 0.6% | PASS |
| ac_reads | `oltp_index_scan` | 5.50ms | 6.24ms | 1.1× | 1.1% | PASS |
| ac_reads | `select_random_points` | 26.38ms | 30.32ms | 1.1× | 0.7% | PASS |
| ac_reads | `select_random_ranges` | 7.82ms | 8.30ms | 1.1× | 0.8% | PASS |
| ac_reads | `covering_index_scan` | 4.65ms | 4.70ms | 1.0× | 1.1% | PASS |
| ac_reads | `groupby_scan` | 36.54ms | 38.56ms | 1.1× | 0.5% | PASS |
| ac_reads | `index_join` | 8.16ms | 10.82ms | 1.3× | 0.9% | PASS |
| ac_reads | `index_join_scan` | 3.85ms | 5.45ms | 1.4× | 0.8% | PASS |
| ac_reads | `types_table_scan` | 1.09s | 1.17s | 1.1× | 1.2% | PASS |
| ac_reads | `table_scan` | 1.35s | 1.29s | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_read_only` | 148.91ms | 159.31ms | 1.1× | 0.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 28.61ms | 73.57ms | 2.6× | 5.2% | PASS |
| ac_writes | `oltp_insert_ac` | 31.11ms | 88.29ms | 2.8× | 6.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 32.87ms | 96.68ms | 2.9× | 6.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 29.80ms | 84.32ms | 2.8× | 6.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 30.91ms | 90.95ms | 2.9× | 6.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 31.44ms | 92.08ms | 2.9× | 6.7% | PASS |
| ac_writes | `types_delete_insert_ac` | 28.96ms | 88.40ms | 3.1× | 5.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 36.01ms | 98.55ms | 2.7× | 4.6% | PASS |

</details>

</details>

## Version-control latency

Wall time: 2m 3s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 90.94ms | 130.00ms | 70.0% | 0.4% | PASS |
| `status_dirty_many_tables` | 94.56ms | 130.00ms | 72.7% | 0.4% | PASS |
| `diff_regular_working_one_table` | 86.56ms | 120.00ms | 72.1% | 0.5% | PASS |
| `diff_regular_working_many_tables` | 100.08ms | 140.00ms | 71.5% | 0.5% | PASS |
| `diff_stat_working_many_tables` | 99.57ms | 140.00ms | 71.1% | 0.6% | PASS |
| `diff_schema_working_many_tables` | 100.56ms | 140.00ms | 71.8% | 0.4% | PASS |
| `branch_list_many_branches` | 19.47ms | 35.00ms | 55.6% | 1.2% | PASS |
| `branch_create_delete` | 21.74ms | 40.00ms | 54.3% | 1.9% | PASS |
| `checkout_branch_clean` | 57.47ms | 150.00ms | 38.3% | 1.3% | PASS |
| `merge_data_no_conflicts` | 25.45ms | 50.00ms | 50.9% | 1.4% | PASS |
| `merge_schema_no_conflicts` | 19.32ms | 35.00ms | 55.2% | 1.7% | PASS |
| `merge_data_conflicts` | 29.34ms | 180.00ms | 16.3% | 1.2% | PASS |
| `merge_data_conflicts_with_resolve` | 28.76ms | 180.00ms | 16.0% | 1.6% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
