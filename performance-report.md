# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-23 18:23 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/51386080097)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 9.99s | 10.09s | 1.0× | 1.5% | **PASS** |
| Writes | 1.91s | 3.23s | 1.7× | 1.8% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 10.37s | 10.16s | 1.0× | 1.4% | **PASS** |
| Writes | 4.08s | 4.49s | 1.1× | 5.2% | **PASS** |
| Autocommit writes | 917.27ms | 2.88s | 3.1× | 13.6% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 2.40s | 2.46s | 1.0× | 1.1% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.67s | 2.43s | 0.9× | 2.0% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.67s | 2.85s | 1.1× | 1.7% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 2.25s | 2.34s | 1.0× | 2.2% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 355.12ms | 611.51ms | 1.7× | 0.9% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 491.13ms | 822.12ms | 1.7× | 2.5% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 595.51ms | 1.04s | 1.8× | 2.0% | **FAIL** |
| In-memory | Writes | compositepk | 8 | 55 | 463.72ms | 753.19ms | 1.6× | 1.8% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 2.46s | 2.49s | 1.0× | 1.2% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.54s | 2.38s | 0.9× | 1.5% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.91s | 2.91s | 1.0× | 1.4% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.45s | 2.38s | 1.0× | 1.4% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 846.33ms | 935.37ms | 1.1× | 2.8% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.37s | 1.32s | 1.0× | 7.7% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 832.69ms | 1.14s | 1.4× | 1.7% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.03s | 1.10s | 1.1× | 10.1% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 2.36s | 2.46s | 1.0× | 1.0% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 2.72s | 2.50s | 0.9× | 1.7% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.77s | 2.92s | 1.1× | 1.5% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 2.30s | 2.39s | 1.0× | 1.0% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 245.31ms | 683.45ms | 2.8× | 3.5% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 204.45ms | 625.17ms | 3.1× | 26.5% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 204.83ms | 616.96ms | 3.0× | 6.5% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 262.69ms | 957.08ms | 3.6× | 52.0% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.89ms | 23.62ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_range_select` | 9.51ms | 10.07ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_sum_range` | 8.58ms | 9.59ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_order_range` | 2.45ms | 2.62ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 3.30ms | 3.55ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.42ms | 4.29ms | 1.3× | 1.4% | PASS |
| mem_reads | `select_random_points` | 9.74ms | 10.28ms | 1.1× | 1.2% | PASS |
| mem_reads | `select_random_ranges` | 2.72ms | 3.26ms | 1.2× | 1.4% | PASS |
| mem_reads | `covering_index_scan` | 3.31ms | 3.37ms | 1.0× | 1.6% | PASS |
| mem_reads | `groupby_scan` | 29.71ms | 31.25ms | 1.1× | 0.5% | PASS |
| mem_reads | `index_join` | 5.00ms | 6.97ms | 1.4× | 1.1% | PASS |
| mem_reads | `index_join_scan` | 2.75ms | 4.04ms | 1.5× | 0.8% | PASS |
| mem_reads | `types_table_scan` | 979.64ms | 1.05s | 1.1× | 0.6% | PASS |
| mem_reads | `table_scan` | 1.22s | 1.19s | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_read_only` | 94.45ms | 103.22ms | 1.1× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 136.15ms | 213.24ms | 1.6× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 12.36ms | 23.17ms | 1.9× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 45.16ms | 89.72ms | 2.0× | 1.2% | PASS |
| mem_writes | `oltp_update_non_index` | 29.30ms | 53.09ms | 1.8× | 1.4% | PASS |
| mem_writes | `oltp_delete_insert` | 38.29ms | 63.99ms | 1.7× | 1.1% | PASS |
| mem_writes | `oltp_write_only` | 18.23ms | 40.41ms | 2.2× | 0.8% | PASS |
| mem_writes | `types_delete_insert` | 20.27ms | 32.65ms | 1.6× | 0.6% | PASS |
| mem_writes | `oltp_read_write` | 55.35ms | 95.25ms | 1.7× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 48.69ms | 29.42ms | 0.6× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 12.71ms | 10.93ms | 0.9× | 1.1% | PASS |
| file_reads | `oltp_sum_range` | 11.99ms | 10.48ms | 0.9× | 1.2% | PASS |
| file_reads | `oltp_order_range` | 2.86ms | 2.77ms | 1.0× | 1.5% | PASS |
| file_reads | `oltp_distinct_range` | 3.74ms | 3.70ms | 1.0× | 0.9% | PASS |
| file_reads | `oltp_index_scan` | 6.74ms | 5.35ms | 0.8× | 1.7% | PASS |
| file_reads | `select_random_points` | 13.61ms | 11.54ms | 0.8× | 1.5% | PASS |
| file_reads | `select_random_ranges` | 5.76ms | 3.98ms | 0.7× | 1.2% | PASS |
| file_reads | `covering_index_scan` | 6.42ms | 4.34ms | 0.7× | 1.0% | PASS |
| file_reads | `groupby_scan` | 30.48ms | 31.53ms | 1.0× | 0.8% | PASS |
| file_reads | `index_join` | 6.84ms | 7.76ms | 1.1× | 1.6% | PASS |
| file_reads | `index_join_scan` | 3.20ms | 4.26ms | 1.3× | 1.8% | PASS |
| file_reads | `types_table_scan` | 988.34ms | 1.06s | 1.1× | 0.6% | PASS |
| file_reads | `table_scan` | 1.18s | 1.19s | 1.0× | 2.3% | PASS |
| file_reads | `oltp_read_only` | 136.20ms | 112.84ms | 0.8× | 1.3% | PASS |
| file_writes | `oltp_bulk_insert` | 179.88ms | 258.79ms | 1.4× | 2.4% | PASS |
| file_writes | `oltp_insert` | 20.15ms | 28.70ms | 1.4× | 1.1% | PASS |
| file_writes | `oltp_update_index` | 131.14ms | 146.78ms | 1.1× | 3.1% | PASS |
| file_writes | `oltp_update_non_index` | 112.98ms | 101.04ms | 0.9× | 2.5% | PASS |
| file_writes | `oltp_delete_insert` | 121.28ms | 113.79ms | 0.9× | 1.7% | PASS |
| file_writes | `oltp_write_only` | 90.28ms | 86.90ms | 1.0× | 6.0% | PASS |
| file_writes | `types_delete_insert` | 69.93ms | 60.72ms | 0.9× | 4.7% | PASS |
| file_writes | `oltp_read_write` | 120.67ms | 138.63ms | 1.1× | 3.0% | PASS |
| ac_reads | `oltp_point_select` | 29.58ms | 29.46ms | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_range_select` | 10.68ms | 10.92ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_sum_range` | 10.05ms | 10.41ms | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_order_range` | 2.64ms | 2.74ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_distinct_range` | 3.54ms | 3.73ms | 1.1× | 1.3% | PASS |
| ac_reads | `oltp_index_scan` | 4.82ms | 5.31ms | 1.1× | 1.0% | PASS |
| ac_reads | `select_random_points` | 11.71ms | 11.51ms | 1.0× | 0.9% | PASS |
| ac_reads | `select_random_ranges` | 3.99ms | 4.08ms | 1.0× | 1.0% | PASS |
| ac_reads | `covering_index_scan` | 4.60ms | 4.46ms | 1.0× | 1.5% | PASS |
| ac_reads | `groupby_scan` | 31.01ms | 32.32ms | 1.0× | 0.7% | PASS |
| ac_reads | `index_join` | 5.95ms | 7.82ms | 1.3× | 1.6% | PASS |
| ac_reads | `index_join_scan` | 3.04ms | 4.27ms | 1.4× | 1.2% | PASS |
| ac_reads | `types_table_scan` | 984.00ms | 1.06s | 1.1× | 0.4% | PASS |
| ac_reads | `table_scan` | 1.15s | 1.17s | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_read_only` | 104.94ms | 110.19ms | 1.0× | 1.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 28.06ms | 72.80ms | 2.6× | 3.1% | PASS |
| ac_writes | `oltp_insert_ac` | 30.32ms | 85.01ms | 2.8× | 3.6% | PASS |
| ac_writes | `oltp_update_index_ac` | 33.04ms | 91.57ms | 2.8× | 2.3% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 27.91ms | 78.26ms | 2.8× | 3.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 30.41ms | 90.71ms | 3.0× | 4.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 30.68ms | 88.22ms | 2.9× | 2.7% | PASS |
| ac_writes | `types_delete_insert_ac` | 31.23ms | 83.13ms | 2.7× | 10.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 33.65ms | 93.74ms | 2.8× | 4.1% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 28.47ms | 28.29ms | 1.0× | 5.2% | PASS |
| mem_reads | `oltp_range_select` | 14.61ms | 10.99ms | 0.8× | 5.1% | PASS |
| mem_reads | `oltp_sum_range` | 13.28ms | 10.92ms | 0.8× | 3.6% | PASS |
| mem_reads | `oltp_order_range` | 3.00ms | 2.64ms | 0.9× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 3.70ms | 3.44ms | 0.9× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.24ms | 4.86ms | 1.5× | 2.1% | PASS |
| mem_reads | `select_random_points` | 18.32ms | 16.46ms | 0.9× | 2.0% | PASS |
| mem_reads | `select_random_ranges` | 2.93ms | 4.27ms | 1.5× | 1.4% | PASS |
| mem_reads | `covering_index_scan` | 3.34ms | 3.84ms | 1.1× | 4.2% | PASS |
| mem_reads | `groupby_scan` | 29.36ms | 28.95ms | 1.0× | 0.9% | PASS |
| mem_reads | `index_join` | 9.56ms | 7.90ms | 0.8× | 3.2% | PASS |
| mem_reads | `index_join_scan` | 3.37ms | 5.14ms | 1.5× | 2.9% | PASS |
| mem_reads | `types_table_scan` | 1.17s | 1.07s | 0.9× | 0.6% | PASS |
| mem_reads | `table_scan` | 1.24s | 1.13s | 0.9× | 1.7% | PASS |
| mem_reads | `oltp_read_only` | 120.31ms | 106.98ms | 0.9× | 1.6% | PASS |
| mem_writes | `oltp_bulk_insert` | 181.02ms | 281.07ms | 1.6× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 14.21ms | 32.14ms | 2.3× | 1.5% | PASS |
| mem_writes | `oltp_update_index` | 57.30ms | 123.54ms | 2.2× | 2.8% | PASS |
| mem_writes | `oltp_update_non_index` | 44.09ms | 73.67ms | 1.7× | 2.8% | PASS |
| mem_writes | `oltp_delete_insert` | 47.97ms | 91.31ms | 1.9× | 2.3% | PASS |
| mem_writes | `oltp_write_only` | 24.48ms | 54.80ms | 2.2× | 2.6% | PASS |
| mem_writes | `types_delete_insert` | 33.48ms | 46.42ms | 1.4× | 2.1% | PASS |
| mem_writes | `oltp_read_write` | 88.58ms | 119.17ms | 1.3× | 3.0% | PASS |
| file_reads | `oltp_point_select` | 102.20ms | 46.43ms | 0.5× | 1.5% | PASS |
| file_reads | `oltp_range_select` | 23.39ms | 13.28ms | 0.6× | 2.5% | PASS |
| file_reads | `oltp_sum_range` | 21.68ms | 13.10ms | 0.6× | 1.5% | PASS |
| file_reads | `oltp_order_range` | 3.83ms | 2.83ms | 0.7× | 1.5% | PASS |
| file_reads | `oltp_distinct_range` | 4.61ms | 3.69ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_index_scan` | 10.56ms | 6.97ms | 0.7× | 1.2% | PASS |
| file_reads | `select_random_points` | 28.71ms | 19.34ms | 0.7× | 5.8% | PASS |
| file_reads | `select_random_ranges` | 9.92ms | 6.02ms | 0.6× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 10.67ms | 5.70ms | 0.5× | 0.8% | PASS |
| file_reads | `groupby_scan` | 30.16ms | 29.11ms | 1.0× | 1.1% | PASS |
| file_reads | `index_join` | 13.94ms | 9.07ms | 0.7× | 2.1% | PASS |
| file_reads | `index_join_scan` | 4.18ms | 5.23ms | 1.3× | 3.0% | PASS |
| file_reads | `types_table_scan` | 1.04s | 1.03s | 1.0× | 3.2% | PASS |
| file_reads | `table_scan` | 1.03s | 1.07s | 1.0× | 2.6% | PASS |
| file_reads | `oltp_read_only` | 209.53ms | 127.91ms | 0.6× | 0.7% | PASS |
| file_writes | `oltp_bulk_insert` | 272.11ms | 359.66ms | 1.3× | 7.1% | PASS |
| file_writes | `oltp_insert` | 31.72ms | 64.56ms | 2.0× | 13.8% | PASS |
| file_writes | `oltp_update_index` | 194.65ms | 205.94ms | 1.1× | 8.3% | PASS |
| file_writes | `oltp_update_non_index` | 162.15ms | 136.71ms | 0.8× | 12.6% | PASS |
| file_writes | `oltp_delete_insert` | 206.98ms | 158.47ms | 0.8× | 9.4% | PASS |
| file_writes | `oltp_write_only` | 138.84ms | 113.97ms | 0.8× | 7.1% | PASS |
| file_writes | `types_delete_insert` | 158.56ms | 92.38ms | 0.6× | 5.7% | PASS |
| file_writes | `oltp_read_write` | 206.44ms | 183.34ms | 0.9× | 3.4% | PASS |
| ac_reads | `oltp_point_select` | 51.52ms | 45.66ms | 0.9× | 2.1% | PASS |
| ac_reads | `oltp_range_select` | 17.72ms | 12.96ms | 0.7× | 3.0% | PASS |
| ac_reads | `oltp_sum_range` | 16.46ms | 13.02ms | 0.8× | 1.8% | PASS |
| ac_reads | `oltp_order_range` | 3.35ms | 2.83ms | 0.8× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 4.07ms | 3.66ms | 0.9× | 1.0% | PASS |
| ac_reads | `oltp_index_scan` | 5.85ms | 6.87ms | 1.2× | 0.9% | PASS |
| ac_reads | `select_random_points` | 22.84ms | 19.06ms | 0.8× | 2.6% | PASS |
| ac_reads | `select_random_ranges` | 5.25ms | 6.00ms | 1.1× | 0.9% | PASS |
| ac_reads | `covering_index_scan` | 5.96ms | 5.71ms | 1.0× | 1.1% | PASS |
| ac_reads | `groupby_scan` | 29.61ms | 29.13ms | 1.0× | 1.3% | PASS |
| ac_reads | `index_join` | 11.49ms | 9.08ms | 0.8× | 2.5% | PASS |
| ac_reads | `index_join_scan` | 3.76ms | 5.27ms | 1.4× | 2.8% | PASS |
| ac_reads | `types_table_scan` | 1.10s | 1.05s | 1.0× | 1.9% | PASS |
| ac_reads | `table_scan` | 1.28s | 1.15s | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_read_only` | 157.85ms | 134.22ms | 0.9× | 1.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.59ms | 60.87ms | 2.7× | 28.5% | PASS |
| ac_writes | `oltp_insert_ac` | 24.19ms | 75.89ms | 3.1× | 28.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.50ms | 94.58ms | 3.7× | 39.3% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.31ms | 67.89ms | 3.3× | 24.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.19ms | 81.48ms | 3.7× | 16.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.61ms | 78.24ms | 3.1× | 24.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 23.13ms | 79.84ms | 3.5× | 28.8% | PASS |
| ac_writes | `oltp_read_write_ac` | 40.93ms | 86.37ms | 2.1× | 24.7% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 36.60ms | 39.01ms | 1.1× | 2.5% | PASS |
| mem_reads | `oltp_range_select` | 17.10ms | 14.15ms | 0.8× | 2.9% | PASS |
| mem_reads | `oltp_sum_range` | 15.20ms | 13.69ms | 0.9× | 2.1% | PASS |
| mem_reads | `oltp_order_range` | 3.39ms | 3.22ms | 0.9× | 0.9% | PASS |
| mem_reads | `oltp_distinct_range` | 4.41ms | 4.34ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 4.01ms | 6.30ms | 1.6× | 1.9% | PASS |
| mem_reads | `select_random_points` | 21.77ms | 21.02ms | 1.0× | 2.8% | PASS |
| mem_reads | `select_random_ranges` | 3.46ms | 5.37ms | 1.6× | 1.2% | PASS |
| mem_reads | `covering_index_scan` | 4.19ms | 4.78ms | 1.1× | 1.6% | PASS |
| mem_reads | `groupby_scan` | 34.48ms | 34.92ms | 1.0× | 0.8% | PASS |
| mem_reads | `index_join` | 10.33ms | 9.58ms | 0.9× | 3.2% | PASS |
| mem_reads | `index_join_scan` | 3.72ms | 5.41ms | 1.5× | 1.4% | PASS |
| mem_reads | `types_table_scan` | 1.10s | 1.22s | 1.1× | 1.7% | PASS |
| mem_reads | `table_scan` | 1.27s | 1.33s | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_read_only` | 145.26ms | 140.80ms | 1.0× | 1.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 239.53ms | 376.58ms | 1.6× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 18.33ms | 40.73ms | 2.2× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 66.74ms | 150.05ms | 2.2× | 1.9% | PASS |
| mem_writes | `oltp_update_non_index` | 48.36ms | 89.56ms | 1.9× | 1.9% | PASS |
| mem_writes | `oltp_delete_insert` | 53.48ms | 110.01ms | 2.1× | 2.2% | PASS |
| mem_writes | `oltp_write_only` | 28.41ms | 66.61ms | 2.3× | 2.1% | FAIL |
| mem_writes | `types_delete_insert` | 39.48ms | 57.99ms | 1.5× | 2.4% | PASS |
| mem_writes | `oltp_read_write` | 101.19ms | 153.01ms | 1.5× | 2.6% | PASS |
| file_reads | `oltp_point_select` | 106.81ms | 56.69ms | 0.5× | 1.2% | PASS |
| file_reads | `oltp_range_select` | 24.53ms | 16.02ms | 0.7× | 2.1% | PASS |
| file_reads | `oltp_sum_range` | 23.02ms | 15.66ms | 0.7× | 1.7% | PASS |
| file_reads | `oltp_order_range` | 4.28ms | 3.49ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_distinct_range` | 5.31ms | 4.62ms | 0.9× | 1.4% | PASS |
| file_reads | `oltp_index_scan` | 11.41ms | 8.20ms | 0.7× | 1.8% | PASS |
| file_reads | `select_random_points` | 31.06ms | 23.93ms | 0.8× | 2.5% | PASS |
| file_reads | `select_random_ranges` | 10.49ms | 7.18ms | 0.7× | 0.9% | PASS |
| file_reads | `covering_index_scan` | 11.53ms | 6.63ms | 0.6× | 1.2% | PASS |
| file_reads | `groupby_scan` | 35.66ms | 35.33ms | 1.0× | 0.7% | PASS |
| file_reads | `index_join` | 14.91ms | 10.95ms | 0.7× | 2.5% | PASS |
| file_reads | `index_join_scan` | 4.78ms | 5.80ms | 1.2× | 2.1% | PASS |
| file_reads | `types_table_scan` | 1.10s | 1.21s | 1.1× | 1.6% | PASS |
| file_reads | `table_scan` | 1.27s | 1.33s | 1.0× | 1.3% | PASS |
| file_reads | `oltp_read_only` | 254.25ms | 169.12ms | 0.7× | 1.3% | PASS |
| file_writes | `oltp_bulk_insert` | 258.94ms | 390.11ms | 1.5× | 0.9% | PASS |
| file_writes | `oltp_insert` | 25.88ms | 48.34ms | 1.9× | 1.7% | PASS |
| file_writes | `oltp_update_index` | 101.13ms | 165.56ms | 1.6× | 1.1% | PASS |
| file_writes | `oltp_update_non_index` | 92.20ms | 104.62ms | 1.1× | 11.3% | PASS |
| file_writes | `oltp_delete_insert` | 90.79ms | 125.30ms | 1.4× | 1.8% | PASS |
| file_writes | `oltp_write_only` | 60.03ms | 78.25ms | 1.3× | 2.1% | PASS |
| file_writes | `types_delete_insert` | 66.85ms | 66.55ms | 1.0× | 1.9% | PASS |
| file_writes | `oltp_read_write` | 136.87ms | 164.40ms | 1.2× | 1.7% | PASS |
| ac_reads | `oltp_point_select` | 59.83ms | 57.29ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_range_select` | 19.70ms | 16.02ms | 0.8× | 1.5% | PASS |
| ac_reads | `oltp_sum_range` | 18.11ms | 15.60ms | 0.9× | 2.0% | PASS |
| ac_reads | `oltp_order_range` | 3.79ms | 3.47ms | 0.9× | 1.4% | PASS |
| ac_reads | `oltp_distinct_range` | 4.83ms | 4.62ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_index_scan` | 6.70ms | 8.24ms | 1.2× | 1.3% | PASS |
| ac_reads | `select_random_points` | 25.62ms | 23.62ms | 0.9× | 3.1% | PASS |
| ac_reads | `select_random_ranges` | 5.87ms | 7.16ms | 1.2× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 7.02ms | 6.63ms | 0.9× | 1.4% | PASS |
| ac_reads | `groupby_scan` | 35.09ms | 35.20ms | 1.0× | 0.7% | PASS |
| ac_reads | `index_join` | 12.61ms | 11.01ms | 0.9× | 1.9% | PASS |
| ac_reads | `index_join_scan` | 4.31ms | 5.77ms | 1.3× | 1.9% | PASS |
| ac_reads | `types_table_scan` | 1.11s | 1.22s | 1.1× | 1.5% | PASS |
| ac_reads | `table_scan` | 1.27s | 1.33s | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_read_only` | 179.44ms | 167.87ms | 0.9× | 1.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 23.03ms | 59.80ms | 2.6× | 5.3% | PASS |
| ac_writes | `oltp_insert_ac` | 25.88ms | 80.42ms | 3.1× | 7.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.65ms | 87.97ms | 3.3× | 7.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.81ms | 71.44ms | 3.1× | 6.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.84ms | 78.90ms | 3.1× | 4.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.68ms | 79.62ms | 3.1× | 6.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 23.82ms | 73.31ms | 3.1× | 9.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.12ms | 85.49ms | 2.7× | 3.9% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.10ms | 30.49ms | 1.1× | 3.0% | PASS |
| mem_reads | `oltp_range_select` | 16.36ms | 16.55ms | 1.0× | 2.7% | PASS |
| mem_reads | `oltp_sum_range` | 14.51ms | 16.28ms | 1.1× | 2.8% | PASS |
| mem_reads | `oltp_order_range` | 2.95ms | 3.12ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_distinct_range` | 3.75ms | 3.99ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 3.71ms | 4.84ms | 1.3× | 2.3% | PASS |
| mem_reads | `select_random_points` | 21.12ms | 23.66ms | 1.1× | 2.7% | PASS |
| mem_reads | `select_random_ranges` | 5.89ms | 6.65ms | 1.1× | 1.5% | PASS |
| mem_reads | `covering_index_scan` | 3.48ms | 3.85ms | 1.1× | 3.4% | PASS |
| mem_reads | `groupby_scan` | 29.68ms | 32.65ms | 1.1× | 1.1% | PASS |
| mem_reads | `index_join` | 6.25ms | 8.19ms | 1.3× | 2.5% | PASS |
| mem_reads | `index_join_scan` | 3.40ms | 4.68ms | 1.4× | 2.2% | PASS |
| mem_reads | `types_table_scan` | 892.16ms | 983.87ms | 1.1× | 1.1% | PASS |
| mem_reads | `table_scan` | 1.10s | 1.07s | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_read_only` | 119.58ms | 130.56ms | 1.1× | 2.1% | PASS |
| mem_writes | `oltp_bulk_insert` | 184.00ms | 263.83ms | 1.4× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 14.46ms | 27.39ms | 1.9× | 1.1% | PASS |
| mem_writes | `oltp_update_index` | 54.31ms | 102.83ms | 1.9× | 1.5% | PASS |
| mem_writes | `oltp_update_non_index` | 41.99ms | 67.53ms | 1.6× | 1.9% | PASS |
| mem_writes | `oltp_delete_insert` | 39.99ms | 77.83ms | 1.9× | 1.8% | PASS |
| mem_writes | `oltp_write_only` | 22.36ms | 48.54ms | 2.2× | 2.0% | PASS |
| mem_writes | `types_delete_insert` | 26.54ms | 41.58ms | 1.6× | 1.8% | PASS |
| mem_writes | `oltp_read_write` | 80.07ms | 123.66ms | 1.5× | 2.1% | PASS |
| file_reads | `oltp_point_select` | 95.47ms | 46.95ms | 0.5× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 23.70ms | 18.23ms | 0.8× | 1.4% | PASS |
| file_reads | `oltp_sum_range` | 21.33ms | 17.79ms | 0.8× | 1.6% | PASS |
| file_reads | `oltp_order_range` | 3.82ms | 3.35ms | 0.9× | 0.8% | PASS |
| file_reads | `oltp_distinct_range` | 4.61ms | 4.22ms | 0.9× | 1.4% | PASS |
| file_reads | `oltp_index_scan` | 10.91ms | 6.77ms | 0.6× | 1.3% | PASS |
| file_reads | `select_random_points` | 28.70ms | 25.63ms | 0.9× | 2.0% | PASS |
| file_reads | `select_random_ranges` | 13.13ms | 8.47ms | 0.6× | 1.0% | PASS |
| file_reads | `covering_index_scan` | 10.65ms | 5.47ms | 0.5× | 1.4% | PASS |
| file_reads | `groupby_scan` | 30.64ms | 32.73ms | 1.1× | 1.1% | PASS |
| file_reads | `index_join` | 10.31ms | 9.74ms | 0.9× | 1.4% | PASS |
| file_reads | `index_join_scan` | 4.16ms | 4.97ms | 1.2× | 1.5% | PASS |
| file_reads | `types_table_scan` | 888.60ms | 976.78ms | 1.1× | 1.0% | PASS |
| file_reads | `table_scan` | 1.09s | 1.07s | 1.0× | 2.3% | PASS |
| file_reads | `oltp_read_only` | 219.19ms | 154.55ms | 0.7× | 1.0% | PASS |
| file_writes | `oltp_bulk_insert` | 237.99ms | 317.14ms | 1.3× | 3.5% | PASS |
| file_writes | `oltp_insert` | 29.26ms | 47.49ms | 1.6× | 56.7% | PASS |
| file_writes | `oltp_update_index` | 160.40ms | 161.32ms | 1.0× | 9.7% | PASS |
| file_writes | `oltp_update_non_index` | 130.47ms | 111.35ms | 0.9× | 6.1% | PASS |
| file_writes | `oltp_delete_insert` | 141.38ms | 125.60ms | 0.9× | 16.2% | PASS |
| file_writes | `oltp_write_only` | 94.28ms | 92.20ms | 1.0× | 13.1% | PASS |
| file_writes | `types_delete_insert` | 80.10ms | 73.78ms | 0.9× | 10.5% | PASS |
| file_writes | `oltp_read_write` | 153.86ms | 169.14ms | 1.1× | 6.5% | PASS |
| ac_reads | `oltp_point_select` | 47.39ms | 46.78ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_range_select` | 18.83ms | 18.18ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_sum_range` | 16.57ms | 17.80ms | 1.1× | 1.9% | PASS |
| ac_reads | `oltp_order_range` | 3.36ms | 3.33ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_distinct_range` | 4.14ms | 4.21ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_index_scan` | 6.25ms | 6.70ms | 1.1× | 1.0% | PASS |
| ac_reads | `select_random_points` | 23.31ms | 25.49ms | 1.1× | 2.6% | PASS |
| ac_reads | `select_random_ranges` | 8.27ms | 8.43ms | 1.0× | 0.9% | PASS |
| ac_reads | `covering_index_scan` | 5.92ms | 5.42ms | 0.9× | 0.7% | PASS |
| ac_reads | `groupby_scan` | 29.94ms | 32.76ms | 1.1× | 0.7% | PASS |
| ac_reads | `index_join` | 7.85ms | 9.66ms | 1.2× | 1.3% | PASS |
| ac_reads | `index_join_scan` | 3.70ms | 4.93ms | 1.3× | 2.0% | PASS |
| ac_reads | `types_table_scan` | 892.71ms | 978.42ms | 1.1× | 1.0% | PASS |
| ac_reads | `table_scan` | 1.08s | 1.07s | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_read_only` | 152.23ms | 154.81ms | 1.0× | 1.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.60ms | 70.25ms | 3.1× | 47.7% | PASS |
| ac_writes | `oltp_insert_ac` | 27.79ms | 118.88ms | 4.3× | 42.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 44.67ms | 157.68ms | 3.5× | 59.9% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 28.89ms | 124.13ms | 4.3× | 54.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 26.41ms | 122.56ms | 4.6× | 49.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 34.86ms | 113.74ms | 3.3× | 56.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 29.27ms | 81.52ms | 2.8× | 50.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 48.21ms | 168.33ms | 3.5× | 85.2% | PASS |

</details>

</details>

## Version-control latency

Wall time: 1m 43s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 66.33ms | 130.00ms | 51.0% | 1.2% | PASS |
| `status_dirty_many_tables` | 69.53ms | 130.00ms | 53.5% | 1.2% | PASS |
| `diff_regular_working_one_table` | 62.16ms | 120.00ms | 51.8% | 1.2% | PASS |
| `diff_regular_working_many_tables` | 73.05ms | 140.00ms | 52.2% | 1.1% | PASS |
| `diff_stat_working_many_tables` | 73.16ms | 140.00ms | 52.3% | 1.0% | PASS |
| `diff_schema_working_many_tables` | 74.15ms | 140.00ms | 53.0% | 0.9% | PASS |
| `branch_list_many_branches` | 15.74ms | 35.00ms | 45.0% | 2.3% | PASS |
| `branch_create_delete` | 17.75ms | 40.00ms | 44.4% | 2.1% | PASS |
| `checkout_branch_clean` | 89.89ms | 150.00ms | 59.9% | 2.8% | PASS |
| `merge_data_no_conflicts` | 28.63ms | 50.00ms | 57.3% | 3.5% | PASS |
| `merge_schema_no_conflicts` | 15.84ms | 35.00ms | 45.2% | 2.1% | PASS |
| `merge_data_conflicts` | 22.63ms | 180.00ms | 12.6% | 1.9% | PASS |
| `merge_data_conflicts_with_resolve` | 22.67ms | 180.00ms | 12.6% | 1.6% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
