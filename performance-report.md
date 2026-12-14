# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-14 02:49 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/49190287651)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.25s | 8.51s | 1.0× | 1.6% | **PASS** |
| Writes | 1.63s | 2.72s | 1.7× | 1.5% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 9.23s | 8.76s | 0.9× | 1.2% | **PASS** |
| Writes | 4.14s | 4.17s | 1.0× | 5.8% | **FAIL** |
| Autocommit writes | 892.89ms | 2.65s | 3.0× | 20.1% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.97s | 2.13s | 1.1× | 1.3% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.56s | 2.41s | 0.9× | 2.8% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.56s | 1.65s | 1.1× | 2.5% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 2.16s | 2.32s | 1.1× | 1.4% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 343.46ms | 574.68ms | 1.7× | 1.3% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 501.76ms | 834.48ms | 1.7× | 1.8% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 328.29ms | 569.53ms | 1.7× | 1.5% | **FAIL** |
| In-memory | Writes | compositepk | 8 | 55 | 460.87ms | 741.02ms | 1.6× | 1.6% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 2.18s | 2.18s | 1.0× | 1.1% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.89s | 2.49s | 0.9× | 1.4% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 1.77s | 1.72s | 1.0× | 1.3% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.38s | 2.37s | 1.0× | 1.1% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 797.72ms | 834.61ms | 1.0× | 3.7% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.39s | 1.31s | 0.9× | 16.2% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 949.69ms | 965.48ms | 1.0× | 4.1% | **FAIL** |
| File-backed | Writes | compositepk | 8 | 55 | 1.01s | 1.06s | 1.1× | 8.2% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 2.04s | 2.19s | 1.1× | 0.9% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 2.59s | 2.43s | 0.9× | 1.5% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.65s | 1.71s | 1.0× | 1.7% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 2.23s | 2.37s | 1.1× | 1.1% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 152.00ms | 499.89ms | 3.3× | 10.6% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 329.26ms | 1.03s | 3.1× | 61.3% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 189.73ms | 438.37ms | 2.3× | 4.5% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 221.89ms | 688.94ms | 3.1× | 30.1% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 18.42ms | 21.85ms | 1.2× | 1.2% | PASS |
| mem_reads | `oltp_range_select` | 8.58ms | 8.82ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_sum_range` | 7.41ms | 8.57ms | 1.2× | 1.3% | PASS |
| mem_reads | `oltp_order_range` | 2.11ms | 2.25ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 2.92ms | 3.12ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.10ms | 3.96ms | 1.3× | 2.7% | PASS |
| mem_reads | `select_random_points` | 8.46ms | 8.96ms | 1.1× | 1.8% | PASS |
| mem_reads | `select_random_ranges` | 2.57ms | 3.14ms | 1.2× | 1.3% | PASS |
| mem_reads | `covering_index_scan` | 3.27ms | 3.17ms | 1.0× | 1.5% | PASS |
| mem_reads | `groupby_scan` | 24.56ms | 27.41ms | 1.1× | 0.9% | PASS |
| mem_reads | `index_join` | 4.53ms | 5.99ms | 1.3× | 1.7% | PASS |
| mem_reads | `index_join_scan` | 2.65ms | 3.73ms | 1.4× | 1.3% | PASS |
| mem_reads | `types_table_scan` | 847.96ms | 925.98ms | 1.1× | 0.5% | PASS |
| mem_reads | `table_scan` | 952.69ms | 1.01s | 1.1× | 0.3% | PASS |
| mem_reads | `oltp_read_only` | 78.46ms | 89.12ms | 1.1× | 0.5% | PASS |
| mem_writes | `oltp_bulk_insert` | 135.88ms | 206.54ms | 1.5× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 11.65ms | 21.59ms | 1.9× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 39.40ms | 76.96ms | 2.0× | 1.4% | PASS |
| mem_writes | `oltp_update_non_index` | 28.35ms | 48.38ms | 1.7× | 1.9% | PASS |
| mem_writes | `oltp_delete_insert` | 36.74ms | 62.24ms | 1.7× | 1.2% | PASS |
| mem_writes | `oltp_write_only` | 18.46ms | 40.60ms | 2.2× | 0.9% | PASS |
| mem_writes | `types_delete_insert` | 19.14ms | 30.34ms | 1.6× | 1.4% | PASS |
| mem_writes | `oltp_read_write` | 53.85ms | 88.03ms | 1.6× | 2.0% | PASS |
| file_reads | `oltp_point_select` | 86.95ms | 38.18ms | 0.4× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 15.76ms | 10.58ms | 0.7× | 1.8% | PASS |
| file_reads | `oltp_sum_range` | 14.78ms | 10.41ms | 0.7× | 1.1% | PASS |
| file_reads | `oltp_order_range` | 2.98ms | 2.53ms | 0.8× | 1.6% | PASS |
| file_reads | `oltp_distinct_range` | 3.75ms | 3.37ms | 0.9× | 0.8% | PASS |
| file_reads | `oltp_index_scan` | 10.24ms | 5.96ms | 0.6× | 1.1% | PASS |
| file_reads | `select_random_points` | 15.69ms | 10.84ms | 0.7× | 1.2% | PASS |
| file_reads | `select_random_ranges` | 9.53ms | 4.87ms | 0.5× | 1.1% | PASS |
| file_reads | `covering_index_scan` | 10.51ms | 5.27ms | 0.5× | 1.5% | PASS |
| file_reads | `groupby_scan` | 25.28ms | 27.62ms | 1.1× | 0.6% | PASS |
| file_reads | `index_join` | 8.38ms | 7.42ms | 0.9× | 1.0% | PASS |
| file_reads | `index_join_scan` | 3.50ms | 4.06ms | 1.2× | 1.9% | PASS |
| file_reads | `types_table_scan` | 848.28ms | 924.80ms | 1.1× | 0.5% | PASS |
| file_reads | `table_scan` | 952.42ms | 1.01s | 1.1× | 0.4% | PASS |
| file_reads | `oltp_read_only` | 175.94ms | 112.08ms | 0.6× | 0.6% | PASS |
| file_writes | `oltp_bulk_insert` | 169.71ms | 246.99ms | 1.5× | 0.8% | PASS |
| file_writes | `oltp_insert` | 19.60ms | 27.98ms | 1.4× | 1.8% | PASS |
| file_writes | `oltp_update_index` | 134.47ms | 122.66ms | 0.9× | 2.0% | PASS |
| file_writes | `oltp_update_non_index` | 103.01ms | 94.07ms | 0.9× | 5.3% | PASS |
| file_writes | `oltp_delete_insert` | 110.30ms | 106.82ms | 1.0× | 3.6% | PASS |
| file_writes | `oltp_write_only` | 80.57ms | 68.58ms | 0.9× | 4.3% | PASS |
| file_writes | `types_delete_insert` | 60.21ms | 49.67ms | 0.8× | 6.2% | PASS |
| file_writes | `oltp_read_write` | 119.84ms | 117.84ms | 1.0× | 3.7% | PASS |
| ac_reads | `oltp_point_select` | 39.16ms | 38.06ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_range_select` | 11.16ms | 10.54ms | 0.9× | 1.0% | PASS |
| ac_reads | `oltp_sum_range` | 10.02ms | 10.36ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_order_range` | 2.54ms | 2.51ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_distinct_range` | 3.26ms | 3.35ms | 1.0× | 0.6% | PASS |
| ac_reads | `oltp_index_scan` | 5.55ms | 5.87ms | 1.1× | 1.2% | PASS |
| ac_reads | `select_random_points` | 10.95ms | 10.74ms | 1.0× | 0.7% | PASS |
| ac_reads | `select_random_ranges` | 4.92ms | 4.88ms | 1.0× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 5.86ms | 5.26ms | 0.9× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 24.97ms | 27.65ms | 1.1× | 0.7% | PASS |
| ac_reads | `index_join` | 6.17ms | 7.66ms | 1.2× | 0.9% | PASS |
| ac_reads | `index_join_scan` | 3.14ms | 4.12ms | 1.3× | 1.5% | PASS |
| ac_reads | `types_table_scan` | 846.34ms | 925.12ms | 1.1× | 0.4% | PASS |
| ac_reads | `table_scan` | 957.21ms | 1.02s | 1.1× | 0.4% | PASS |
| ac_reads | `oltp_read_only` | 111.74ms | 113.73ms | 1.0× | 0.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 16.84ms | 48.40ms | 2.9× | 11.9% | PASS |
| ac_writes | `oltp_insert_ac` | 18.88ms | 63.60ms | 3.4× | 10.8% | PASS |
| ac_writes | `oltp_update_index_ac` | 21.18ms | 72.10ms | 3.4× | 13.0% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 17.20ms | 55.75ms | 3.2× | 7.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 19.58ms | 64.89ms | 3.3× | 10.3% | PASS |
| ac_writes | `oltp_write_only_ac` | 18.31ms | 64.76ms | 3.5× | 10.5% | PASS |
| ac_writes | `types_delete_insert_ac` | 17.33ms | 61.39ms | 3.5× | 11.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 22.68ms | 68.99ms | 3.0× | 10.4% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 35.23ms | 31.28ms | 0.9× | 2.0% | PASS |
| mem_reads | `oltp_range_select` | 17.05ms | 11.75ms | 0.7× | 1.5% | PASS |
| mem_reads | `oltp_sum_range` | 14.88ms | 11.90ms | 0.8× | 2.1% | PASS |
| mem_reads | `oltp_order_range` | 2.96ms | 2.68ms | 0.9× | 1.5% | PASS |
| mem_reads | `oltp_distinct_range` | 3.66ms | 3.47ms | 0.9× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.28ms | 5.01ms | 1.5× | 3.1% | PASS |
| mem_reads | `select_random_points` | 19.97ms | 17.22ms | 0.9× | 4.3% | PASS |
| mem_reads | `select_random_ranges` | 3.00ms | 4.36ms | 1.5× | 1.8% | PASS |
| mem_reads | `covering_index_scan` | 3.38ms | 4.10ms | 1.2× | 3.5% | PASS |
| mem_reads | `groupby_scan` | 29.73ms | 29.22ms | 1.0× | 1.2% | PASS |
| mem_reads | `index_join` | 10.45ms | 8.71ms | 0.8× | 5.3% | PASS |
| mem_reads | `index_join_scan` | 3.70ms | 5.60ms | 1.5× | 3.8% | PASS |
| mem_reads | `types_table_scan` | 1.11s | 1.05s | 0.9× | 2.8% | PASS |
| mem_reads | `table_scan` | 1.18s | 1.11s | 0.9× | 2.8% | PASS |
| mem_reads | `oltp_read_only` | 126.81ms | 110.55ms | 0.9× | 2.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 178.44ms | 286.56ms | 1.6× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 13.98ms | 31.48ms | 2.3× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 59.02ms | 125.44ms | 2.1× | 1.9% | PASS |
| mem_writes | `oltp_update_non_index` | 46.63ms | 75.41ms | 1.6× | 1.9% | PASS |
| mem_writes | `oltp_delete_insert` | 48.30ms | 92.55ms | 1.9× | 1.1% | PASS |
| mem_writes | `oltp_write_only` | 25.39ms | 54.70ms | 2.2× | 1.7% | PASS |
| mem_writes | `types_delete_insert` | 35.30ms | 47.18ms | 1.3× | 1.8% | PASS |
| mem_writes | `oltp_read_write` | 94.69ms | 121.17ms | 1.3× | 2.5% | PASS |
| file_reads | `oltp_point_select` | 97.90ms | 44.79ms | 0.5× | 1.1% | PASS |
| file_reads | `oltp_range_select` | 22.91ms | 12.66ms | 0.6× | 2.4% | PASS |
| file_reads | `oltp_sum_range` | 20.45ms | 12.62ms | 0.6× | 1.7% | PASS |
| file_reads | `oltp_order_range` | 3.68ms | 2.85ms | 0.8× | 0.9% | PASS |
| file_reads | `oltp_distinct_range` | 4.46ms | 3.69ms | 0.8× | 1.4% | PASS |
| file_reads | `oltp_index_scan` | 10.41ms | 6.72ms | 0.6× | 1.1% | PASS |
| file_reads | `select_random_points` | 26.73ms | 18.35ms | 0.7× | 3.3% | PASS |
| file_reads | `select_random_ranges` | 9.87ms | 6.00ms | 0.6× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 10.70ms | 5.71ms | 0.5× | 1.3% | PASS |
| file_reads | `groupby_scan` | 30.42ms | 29.30ms | 1.0× | 1.0% | PASS |
| file_reads | `index_join` | 14.51ms | 9.35ms | 0.6× | 2.5% | PASS |
| file_reads | `index_join_scan` | 4.25ms | 5.41ms | 1.3× | 2.2% | PASS |
| file_reads | `types_table_scan` | 1.13s | 1.06s | 0.9× | 1.5% | PASS |
| file_reads | `table_scan` | 1.28s | 1.14s | 0.9× | 1.4% | PASS |
| file_reads | `oltp_read_only` | 220.70ms | 131.82ms | 0.6× | 1.9% | PASS |
| file_writes | `oltp_bulk_insert` | 267.33ms | 359.04ms | 1.3× | 10.4% | PASS |
| file_writes | `oltp_insert` | 28.02ms | 56.88ms | 2.0× | 26.2% | PASS |
| file_writes | `oltp_update_index` | 219.10ms | 206.42ms | 0.9× | 16.5% | PASS |
| file_writes | `oltp_update_non_index` | 180.55ms | 138.86ms | 0.8× | 24.8% | PASS |
| file_writes | `oltp_delete_insert` | 192.17ms | 159.06ms | 0.8× | 9.1% | PASS |
| file_writes | `oltp_write_only` | 140.13ms | 111.20ms | 0.8× | 15.9% | PASS |
| file_writes | `types_delete_insert` | 160.28ms | 99.03ms | 0.6× | 20.0% | PASS |
| file_writes | `oltp_read_write` | 198.20ms | 176.39ms | 0.9× | 12.3% | PASS |
| ac_reads | `oltp_point_select` | 51.00ms | 45.33ms | 0.9× | 1.9% | PASS |
| ac_reads | `oltp_range_select` | 17.84ms | 12.69ms | 0.7× | 2.0% | PASS |
| ac_reads | `oltp_sum_range` | 16.15ms | 12.97ms | 0.8× | 1.8% | PASS |
| ac_reads | `oltp_order_range` | 3.28ms | 2.86ms | 0.9× | 1.0% | PASS |
| ac_reads | `oltp_distinct_range` | 4.02ms | 3.70ms | 0.9× | 0.8% | PASS |
| ac_reads | `oltp_index_scan` | 5.86ms | 6.79ms | 1.2× | 0.9% | PASS |
| ac_reads | `select_random_points` | 22.80ms | 19.05ms | 0.8× | 2.3% | PASS |
| ac_reads | `select_random_ranges` | 5.23ms | 6.00ms | 1.1× | 0.8% | PASS |
| ac_reads | `covering_index_scan` | 5.96ms | 5.68ms | 1.0× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 29.33ms | 28.99ms | 1.0× | 0.8% | PASS |
| ac_reads | `index_join` | 11.19ms | 8.90ms | 0.8× | 1.3% | PASS |
| ac_reads | `index_join_scan` | 3.71ms | 5.14ms | 1.4× | 1.5% | PASS |
| ac_reads | `types_table_scan` | 1.01s | 1.02s | 1.0× | 4.4% | PASS |
| ac_reads | `table_scan` | 1.25s | 1.13s | 0.9× | 2.2% | PASS |
| ac_reads | `oltp_read_only` | 152.25ms | 132.52ms | 0.9× | 2.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 38.93ms | 96.72ms | 2.5× | 63.2% | PASS |
| ac_writes | `oltp_insert_ac` | 32.48ms | 139.60ms | 4.3× | 64.8% | PASS |
| ac_writes | `oltp_update_index_ac` | 38.27ms | 136.78ms | 3.6× | 41.3% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 32.93ms | 135.50ms | 4.1× | 59.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 63.87ms | 165.68ms | 2.6× | 59.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 47.26ms | 125.04ms | 2.6× | 64.3% | PASS |
| ac_writes | `types_delete_insert_ac` | 32.99ms | 105.86ms | 3.2× | 64.8% | PASS |
| ac_writes | `oltp_read_write_ac` | 42.53ms | 121.28ms | 2.9× | 48.8% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.49ms | 20.73ms | 1.1× | 3.0% | PASS |
| mem_reads | `oltp_range_select` | 8.97ms | 8.14ms | 0.9× | 3.7% | PASS |
| mem_reads | `oltp_sum_range` | 8.42ms | 7.95ms | 0.9× | 4.2% | PASS |
| mem_reads | `oltp_order_range` | 2.00ms | 1.89ms | 0.9× | 2.5% | PASS |
| mem_reads | `oltp_distinct_range` | 2.53ms | 2.39ms | 0.9× | 2.9% | PASS |
| mem_reads | `oltp_index_scan` | 2.19ms | 3.40ms | 1.6× | 2.7% | PASS |
| mem_reads | `select_random_points` | 12.71ms | 12.28ms | 1.0× | 7.9% | PASS |
| mem_reads | `select_random_ranges` | 1.96ms | 3.17ms | 1.6× | 2.6% | PASS |
| mem_reads | `covering_index_scan` | 2.29ms | 2.56ms | 1.1× | 1.6% | PASS |
| mem_reads | `groupby_scan` | 19.80ms | 19.68ms | 1.0× | 1.2% | PASS |
| mem_reads | `index_join` | 6.84ms | 5.17ms | 0.8× | 1.9% | PASS |
| mem_reads | `index_join_scan` | 2.00ms | 4.04ms | 2.0× | 1.7% | PASS |
| mem_reads | `types_table_scan` | 662.65ms | 703.47ms | 1.1× | 1.1% | PASS |
| mem_reads | `table_scan` | 741.27ms | 787.91ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_read_only` | 70.42ms | 68.57ms | 1.0× | 0.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 132.14ms | 200.26ms | 1.5× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 10.20ms | 22.96ms | 2.3× | 1.2% | PASS |
| mem_writes | `oltp_update_index` | 38.02ms | 84.88ms | 2.2× | 1.7% | PASS |
| mem_writes | `oltp_update_non_index` | 28.65ms | 51.17ms | 1.8× | 1.6% | PASS |
| mem_writes | `oltp_delete_insert` | 30.20ms | 61.41ms | 2.0× | 1.5% | PASS |
| mem_writes | `oltp_write_only` | 16.48ms | 38.22ms | 2.3× | 2.5% | FAIL |
| mem_writes | `types_delete_insert` | 22.87ms | 32.58ms | 1.4× | 1.7% | PASS |
| mem_writes | `oltp_read_write` | 49.73ms | 78.05ms | 1.6× | 1.0% | PASS |
| file_reads | `oltp_point_select` | 72.03ms | 34.19ms | 0.5× | 1.7% | PASS |
| file_reads | `oltp_range_select` | 15.02ms | 9.46ms | 0.6× | 1.7% | PASS |
| file_reads | `oltp_sum_range` | 14.76ms | 9.46ms | 0.6× | 2.0% | PASS |
| file_reads | `oltp_order_range` | 2.72ms | 2.11ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_distinct_range` | 3.14ms | 2.57ms | 0.8× | 0.9% | PASS |
| file_reads | `oltp_index_scan` | 8.04ms | 5.09ms | 0.6× | 1.3% | PASS |
| file_reads | `select_random_points` | 19.60ms | 13.86ms | 0.7× | 1.8% | PASS |
| file_reads | `select_random_ranges` | 7.60ms | 4.76ms | 0.6× | 0.7% | PASS |
| file_reads | `covering_index_scan` | 8.19ms | 4.21ms | 0.5× | 1.3% | PASS |
| file_reads | `groupby_scan` | 21.75ms | 20.55ms | 0.9× | 1.2% | PASS |
| file_reads | `index_join` | 10.53ms | 6.19ms | 0.6× | 3.6% | PASS |
| file_reads | `index_join_scan` | 3.25ms | 4.17ms | 1.3× | 1.4% | PASS |
| file_reads | `types_table_scan` | 681.66ms | 718.34ms | 1.1× | 1.2% | PASS |
| file_reads | `table_scan` | 751.24ms | 794.16ms | 1.1× | 1.4% | PASS |
| file_reads | `oltp_read_only` | 146.05ms | 90.42ms | 0.6× | 1.2% | PASS |
| file_writes | `oltp_bulk_insert` | 199.73ms | 264.37ms | 1.3× | 2.8% | PASS |
| file_writes | `oltp_insert` | 19.18ms | 45.47ms | 2.4× | 6.9% | FAIL |
| file_writes | `oltp_update_index` | 139.55ms | 154.46ms | 1.1× | 4.1% | PASS |
| file_writes | `oltp_update_non_index` | 120.46ms | 108.74ms | 0.9× | 4.2% | PASS |
| file_writes | `oltp_delete_insert` | 140.99ms | 119.55ms | 0.8× | 1.2% | PASS |
| file_writes | `oltp_write_only` | 96.65ms | 84.76ms | 0.9× | 4.1% | PASS |
| file_writes | `types_delete_insert` | 101.92ms | 65.44ms | 0.6× | 7.1% | PASS |
| file_writes | `oltp_read_write` | 131.22ms | 122.68ms | 0.9× | 4.8% | PASS |
| ac_reads | `oltp_point_select` | 36.41ms | 33.94ms | 0.9× | 1.6% | PASS |
| ac_reads | `oltp_range_select` | 10.69ms | 9.20ms | 0.9× | 1.7% | PASS |
| ac_reads | `oltp_sum_range` | 10.47ms | 9.22ms | 0.9× | 1.9% | PASS |
| ac_reads | `oltp_order_range` | 2.19ms | 2.04ms | 0.9× | 1.9% | PASS |
| ac_reads | `oltp_distinct_range` | 2.69ms | 2.51ms | 0.9× | 1.7% | PASS |
| ac_reads | `oltp_index_scan` | 4.21ms | 5.14ms | 1.2× | 1.6% | PASS |
| ac_reads | `select_random_points` | 15.21ms | 14.00ms | 0.9× | 2.4% | PASS |
| ac_reads | `select_random_ranges` | 3.85ms | 4.69ms | 1.2× | 2.5% | PASS |
| ac_reads | `covering_index_scan` | 3.99ms | 4.09ms | 1.0× | 1.3% | PASS |
| ac_reads | `groupby_scan` | 20.62ms | 20.01ms | 1.0× | 2.3% | PASS |
| ac_reads | `index_join` | 8.00ms | 6.11ms | 0.8× | 2.3% | PASS |
| ac_reads | `index_join_scan` | 2.73ms | 4.10ms | 1.5× | 2.0% | PASS |
| ac_reads | `types_table_scan` | 669.26ms | 705.37ms | 1.1× | 1.3% | PASS |
| ac_reads | `table_scan` | 763.19ms | 799.82ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_read_only` | 94.29ms | 87.98ms | 0.9× | 0.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.96ms | 45.40ms | 2.0× | 4.1% | PASS |
| ac_writes | `oltp_insert_ac` | 25.79ms | 55.41ms | 2.1× | 5.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.40ms | 60.73ms | 2.4× | 4.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 19.76ms | 50.58ms | 2.6× | 3.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.28ms | 57.67ms | 2.3× | 5.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.17ms | 56.44ms | 2.3× | 5.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.65ms | 50.99ms | 2.6× | 4.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.73ms | 61.16ms | 2.3× | 4.5% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.43ms | 30.05ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_range_select` | 16.70ms | 16.54ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_sum_range` | 14.32ms | 15.88ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_order_range` | 3.00ms | 3.14ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_distinct_range` | 3.78ms | 4.01ms | 1.1× | 0.9% | PASS |
| mem_reads | `oltp_index_scan` | 3.71ms | 4.70ms | 1.3× | 2.3% | PASS |
| mem_reads | `select_random_points` | 21.56ms | 23.45ms | 1.1× | 1.8% | PASS |
| mem_reads | `select_random_ranges` | 5.94ms | 6.57ms | 1.1× | 1.0% | PASS |
| mem_reads | `covering_index_scan` | 3.30ms | 3.37ms | 1.0× | 2.6% | PASS |
| mem_reads | `groupby_scan` | 29.69ms | 32.85ms | 1.1× | 0.7% | PASS |
| mem_reads | `index_join` | 6.30ms | 7.88ms | 1.2× | 1.6% | PASS |
| mem_reads | `index_join_scan` | 3.35ms | 4.57ms | 1.4× | 1.5% | PASS |
| mem_reads | `types_table_scan` | 869.93ms | 971.56ms | 1.1× | 1.0% | PASS |
| mem_reads | `table_scan` | 1.03s | 1.07s | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_read_only` | 118.35ms | 129.00ms | 1.1× | 1.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 184.16ms | 261.73ms | 1.4× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 14.48ms | 27.36ms | 1.9× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 53.81ms | 100.12ms | 1.9× | 1.6% | PASS |
| mem_writes | `oltp_update_non_index` | 41.50ms | 66.28ms | 1.6× | 2.1% | PASS |
| mem_writes | `oltp_delete_insert` | 40.09ms | 76.02ms | 1.9× | 1.6% | PASS |
| mem_writes | `oltp_write_only` | 22.17ms | 47.62ms | 2.1× | 1.5% | PASS |
| mem_writes | `types_delete_insert` | 26.48ms | 40.99ms | 1.5× | 1.8% | PASS |
| mem_writes | `oltp_read_write` | 78.20ms | 120.90ms | 1.5× | 2.1% | PASS |
| file_reads | `oltp_point_select` | 94.93ms | 46.24ms | 0.5× | 1.1% | PASS |
| file_reads | `oltp_range_select` | 23.61ms | 18.17ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_sum_range` | 21.09ms | 17.66ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_order_range` | 3.78ms | 3.36ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_distinct_range` | 4.60ms | 4.22ms | 0.9× | 0.9% | PASS |
| file_reads | `oltp_index_scan` | 10.86ms | 6.68ms | 0.6× | 0.8% | PASS |
| file_reads | `select_random_points` | 28.02ms | 25.12ms | 0.9× | 1.1% | PASS |
| file_reads | `select_random_ranges` | 13.05ms | 8.37ms | 0.6× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 10.61ms | 5.42ms | 0.5× | 0.9% | PASS |
| file_reads | `groupby_scan` | 30.57ms | 32.98ms | 1.1× | 1.0% | PASS |
| file_reads | `index_join` | 10.35ms | 9.57ms | 0.9× | 1.0% | PASS |
| file_reads | `index_join_scan` | 4.18ms | 4.88ms | 1.2× | 1.5% | PASS |
| file_reads | `types_table_scan` | 878.90ms | 970.58ms | 1.1× | 0.8% | PASS |
| file_reads | `table_scan` | 1.03s | 1.07s | 1.0× | 1.2% | PASS |
| file_reads | `oltp_read_only` | 218.75ms | 153.49ms | 0.7× | 1.2% | PASS |
| file_writes | `oltp_bulk_insert` | 230.09ms | 307.66ms | 1.3× | 4.1% | PASS |
| file_writes | `oltp_insert` | 28.35ms | 38.12ms | 1.3× | 16.0% | PASS |
| file_writes | `oltp_update_index` | 150.43ms | 158.72ms | 1.1× | 1.7% | PASS |
| file_writes | `oltp_update_non_index` | 130.83ms | 109.00ms | 0.8× | 9.5% | PASS |
| file_writes | `oltp_delete_insert` | 130.07ms | 119.03ms | 0.9× | 5.2% | PASS |
| file_writes | `oltp_write_only` | 106.69ms | 90.02ms | 0.8× | 23.0% | PASS |
| file_writes | `types_delete_insert` | 79.66ms | 70.68ms | 0.9× | 8.4% | PASS |
| file_writes | `oltp_read_write` | 152.51ms | 167.11ms | 1.1× | 8.0% | PASS |
| ac_reads | `oltp_point_select` | 47.11ms | 46.14ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_range_select` | 18.58ms | 18.15ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_sum_range` | 16.31ms | 17.61ms | 1.1× | 1.1% | PASS |
| ac_reads | `oltp_order_range` | 3.37ms | 3.35ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_distinct_range` | 4.14ms | 4.24ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_index_scan` | 6.25ms | 6.71ms | 1.1× | 0.9% | PASS |
| ac_reads | `select_random_points` | 22.97ms | 25.11ms | 1.1× | 1.4% | PASS |
| ac_reads | `select_random_ranges` | 8.32ms | 8.39ms | 1.0× | 1.0% | PASS |
| ac_reads | `covering_index_scan` | 5.96ms | 5.45ms | 0.9× | 0.7% | PASS |
| ac_reads | `groupby_scan` | 30.01ms | 33.05ms | 1.1× | 0.9% | PASS |
| ac_reads | `index_join` | 7.98ms | 9.63ms | 1.2× | 1.1% | PASS |
| ac_reads | `index_join_scan` | 3.76ms | 4.93ms | 1.3× | 1.2% | PASS |
| ac_reads | `types_table_scan` | 873.72ms | 966.96ms | 1.1× | 1.1% | PASS |
| ac_reads | `table_scan` | 1.03s | 1.07s | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_read_only` | 150.01ms | 154.03ms | 1.0× | 1.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.43ms | 57.18ms | 2.7× | 28.8% | PASS |
| ac_writes | `oltp_insert_ac` | 28.54ms | 89.42ms | 3.1× | 27.8% | PASS |
| ac_writes | `oltp_update_index_ac` | 36.10ms | 103.65ms | 2.9× | 34.0% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.09ms | 77.80ms | 3.5× | 28.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.57ms | 93.01ms | 3.8× | 31.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.91ms | 90.09ms | 3.6× | 27.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 32.22ms | 72.21ms | 2.2× | 47.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 32.02ms | 105.58ms | 3.3× | 33.4% | PASS |

</details>

</details>

## Version-control latency

Wall time: 1m 26s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 54.88ms | 130.00ms | 42.2% | 1.0% | PASS |
| `status_dirty_many_tables` | 57.29ms | 130.00ms | 44.1% | 1.2% | PASS |
| `diff_regular_working_one_table` | 54.42ms | 120.00ms | 45.3% | 0.9% | PASS |
| `diff_regular_working_many_tables` | 62.68ms | 140.00ms | 44.8% | 1.6% | PASS |
| `diff_stat_working_many_tables` | 61.59ms | 140.00ms | 44.0% | 1.6% | PASS |
| `diff_schema_working_many_tables` | 59.83ms | 140.00ms | 42.7% | 1.4% | PASS |
| `branch_list_many_branches` | 13.06ms | 35.00ms | 37.3% | 1.7% | PASS |
| `branch_create_delete` | 14.34ms | 40.00ms | 35.8% | 1.2% | PASS |
| `checkout_branch_clean` | 82.83ms | 150.00ms | 55.2% | 0.4% | PASS |
| `merge_data_no_conflicts` | 25.83ms | 50.00ms | 51.7% | 2.8% | PASS |
| `merge_schema_no_conflicts` | 12.35ms | 35.00ms | 35.3% | 1.1% | PASS |
| `merge_data_conflicts` | 18.44ms | 180.00ms | 10.2% | 1.5% | PASS |
| `merge_data_conflicts_with_resolve` | 18.28ms | 180.00ms | 10.2% | 1.0% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
