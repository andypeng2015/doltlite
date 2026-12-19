# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-19 16:38 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/50502715474)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 9.26s | 9.68s | 1.0× | 1.5% | **PASS** |
| Writes | 1.88s | 3.18s | 1.7× | 1.6% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 10.12s | 9.89s | 1.0× | 1.4% | **PASS** |
| Writes | 3.99s | 4.39s | 1.1× | 5.7% | **PASS** |
| Autocommit writes | 822.30ms | 2.55s | 3.1× | 18.9% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 2.21s | 2.20s | 1.0× | 1.3% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.16s | 2.25s | 1.0× | 1.5% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.33s | 2.35s | 1.0× | 2.0% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 2.57s | 2.87s | 1.1× | 1.4% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 355.81ms | 592.94ms | 1.7× | 1.8% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 462.20ms | 787.03ms | 1.7× | 1.2% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 457.23ms | 780.12ms | 1.7× | 1.6% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 600.30ms | 1.02s | 1.7× | 1.8% | **FAIL** |
| File-backed | Reads | int | 15 | 55 | 2.21s | 2.19s | 1.0× | 0.9% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.41s | 2.31s | 1.0× | 1.1% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.53s | 2.43s | 1.0× | 2.6% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.97s | 2.97s | 1.0× | 1.7% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 829.90ms | 851.61ms | 1.0× | 6.2% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.29s | 1.26s | 1.0× | 13.4% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.10s | 1.18s | 1.1× | 5.2% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 773.96ms | 1.09s | 1.4× | 1.6% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 2.07s | 2.19s | 1.1× | 1.0% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 2.29s | 2.32s | 1.0× | 1.1% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.28s | 2.36s | 1.0× | 1.6% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 2.90s | 2.99s | 1.0× | 2.0% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 210.22ms | 725.78ms | 3.5× | 38.1% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 200.75ms | 656.37ms | 3.3× | 30.4% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 205.30ms | 540.42ms | 2.6× | 16.3% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 206.03ms | 626.08ms | 3.0× | 6.1% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.50ms | 23.22ms | 1.1× | 1.6% | PASS |
| mem_reads | `oltp_range_select` | 10.03ms | 9.14ms | 0.9× | 1.3% | PASS |
| mem_reads | `oltp_sum_range` | 8.31ms | 8.72ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_order_range` | 2.21ms | 2.30ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 2.99ms | 3.19ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 3.23ms | 4.22ms | 1.3× | 1.5% | PASS |
| mem_reads | `select_random_points` | 9.94ms | 9.48ms | 1.0× | 4.8% | PASS |
| mem_reads | `select_random_ranges` | 2.77ms | 3.17ms | 1.1× | 1.1% | PASS |
| mem_reads | `covering_index_scan` | 3.38ms | 3.61ms | 1.1× | 1.8% | PASS |
| mem_reads | `groupby_scan` | 25.13ms | 27.35ms | 1.1× | 0.6% | PASS |
| mem_reads | `index_join` | 4.74ms | 6.75ms | 1.4× | 1.9% | PASS |
| mem_reads | `index_join_scan` | 3.08ms | 4.10ms | 1.3× | 2.4% | PASS |
| mem_reads | `types_table_scan` | 927.36ms | 955.32ms | 1.0× | 1.4% | PASS |
| mem_reads | `table_scan` | 1.09s | 1.05s | 1.0× | 0.9% | PASS |
| mem_reads | `oltp_read_only` | 91.15ms | 93.75ms | 1.0× | 1.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 134.47ms | 208.90ms | 1.6× | 1.3% | PASS |
| mem_writes | `oltp_insert` | 11.98ms | 22.17ms | 1.9× | 1.4% | PASS |
| mem_writes | `oltp_update_index` | 44.22ms | 85.23ms | 1.9× | 1.6% | PASS |
| mem_writes | `oltp_update_non_index` | 31.34ms | 51.01ms | 1.6× | 1.8% | PASS |
| mem_writes | `oltp_delete_insert` | 38.73ms | 63.41ms | 1.6× | 1.8% | PASS |
| mem_writes | `oltp_write_only` | 19.48ms | 41.36ms | 2.1× | 2.0% | PASS |
| mem_writes | `types_delete_insert` | 20.67ms | 31.93ms | 1.5× | 2.0% | PASS |
| mem_writes | `oltp_read_write` | 54.92ms | 88.93ms | 1.6× | 2.2% | PASS |
| file_reads | `oltp_point_select` | 87.28ms | 38.29ms | 0.4× | 0.6% | PASS |
| file_reads | `oltp_range_select` | 16.37ms | 10.62ms | 0.6× | 1.4% | PASS |
| file_reads | `oltp_sum_range` | 14.85ms | 10.31ms | 0.7× | 1.0% | PASS |
| file_reads | `oltp_order_range` | 2.96ms | 2.52ms | 0.9× | 0.8% | PASS |
| file_reads | `oltp_distinct_range` | 3.72ms | 3.36ms | 0.9× | 0.9% | PASS |
| file_reads | `oltp_index_scan` | 10.12ms | 5.90ms | 0.6× | 1.4% | PASS |
| file_reads | `select_random_points` | 15.65ms | 10.65ms | 0.7× | 1.3% | PASS |
| file_reads | `select_random_ranges` | 9.61ms | 4.81ms | 0.5× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 10.48ms | 5.26ms | 0.5× | 0.8% | PASS |
| file_reads | `groupby_scan` | 25.26ms | 27.28ms | 1.1× | 0.7% | PASS |
| file_reads | `index_join` | 8.42ms | 7.57ms | 0.9× | 1.7% | PASS |
| file_reads | `index_join_scan` | 3.58ms | 4.05ms | 1.1× | 1.9% | PASS |
| file_reads | `types_table_scan` | 856.82ms | 928.82ms | 1.1× | 0.8% | PASS |
| file_reads | `table_scan` | 964.82ms | 1.01s | 1.1× | 0.7% | PASS |
| file_reads | `oltp_read_only` | 178.66ms | 112.85ms | 0.6× | 1.5% | PASS |
| file_writes | `oltp_bulk_insert` | 179.67ms | 249.44ms | 1.4× | 5.6% | PASS |
| file_writes | `oltp_insert` | 19.75ms | 28.00ms | 1.4× | 7.6% | PASS |
| file_writes | `oltp_update_index` | 130.90ms | 126.15ms | 1.0× | 5.0% | PASS |
| file_writes | `oltp_update_non_index` | 108.56ms | 96.91ms | 0.9× | 6.5% | PASS |
| file_writes | `oltp_delete_insert` | 112.33ms | 107.82ms | 1.0× | 5.8% | PASS |
| file_writes | `oltp_write_only` | 89.53ms | 73.69ms | 0.8× | 4.8% | PASS |
| file_writes | `types_delete_insert` | 68.20ms | 50.41ms | 0.7× | 11.9% | PASS |
| file_writes | `oltp_read_write` | 120.96ms | 119.20ms | 1.0× | 13.9% | PASS |
| ac_reads | `oltp_point_select` | 39.77ms | 38.13ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_range_select` | 11.15ms | 10.49ms | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_sum_range` | 10.01ms | 10.25ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_order_range` | 2.55ms | 2.50ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_distinct_range` | 3.27ms | 3.36ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_index_scan` | 5.54ms | 5.84ms | 1.1× | 1.0% | PASS |
| ac_reads | `select_random_points` | 10.93ms | 10.63ms | 1.0× | 0.9% | PASS |
| ac_reads | `select_random_ranges` | 4.94ms | 4.80ms | 1.0× | 0.9% | PASS |
| ac_reads | `covering_index_scan` | 5.80ms | 5.21ms | 0.9× | 0.8% | PASS |
| ac_reads | `groupby_scan` | 24.86ms | 27.35ms | 1.1× | 0.6% | PASS |
| ac_reads | `index_join` | 6.12ms | 7.48ms | 1.2× | 1.2% | PASS |
| ac_reads | `index_join_scan` | 3.13ms | 4.16ms | 1.3× | 2.2% | PASS |
| ac_reads | `types_table_scan` | 850.24ms | 926.85ms | 1.1× | 0.7% | PASS |
| ac_reads | `table_scan` | 976.66ms | 1.02s | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_read_only` | 111.01ms | 112.66ms | 1.0× | 1.2% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 28.70ms | 74.82ms | 2.6× | 32.3% | PASS |
| ac_writes | `oltp_insert_ac` | 23.67ms | 73.71ms | 3.1× | 36.6% | PASS |
| ac_writes | `oltp_update_index_ac` | 28.71ms | 129.31ms | 4.5× | 43.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 19.49ms | 63.56ms | 3.3× | 37.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.67ms | 79.01ms | 3.3× | 34.3% | PASS |
| ac_writes | `oltp_write_only_ac` | 31.47ms | 94.42ms | 3.0× | 46.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.64ms | 111.66ms | 5.2× | 56.8% | PASS |
| ac_writes | `oltp_read_write_ac` | 32.88ms | 99.29ms | 3.0× | 38.8% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 28.96ms | 28.08ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_range_select` | 14.33ms | 10.84ms | 0.8× | 1.7% | PASS |
| mem_reads | `oltp_sum_range` | 12.87ms | 10.86ms | 0.8× | 2.1% | PASS |
| mem_reads | `oltp_order_range` | 2.77ms | 2.57ms | 0.9× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 3.58ms | 3.41ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.15ms | 4.54ms | 1.4× | 2.2% | PASS |
| mem_reads | `select_random_points` | 17.39ms | 16.22ms | 0.9× | 1.5% | PASS |
| mem_reads | `select_random_ranges` | 2.88ms | 4.22ms | 1.5× | 1.3% | PASS |
| mem_reads | `covering_index_scan` | 3.31ms | 3.62ms | 1.1× | 2.9% | PASS |
| mem_reads | `groupby_scan` | 29.21ms | 28.90ms | 1.0× | 0.8% | PASS |
| mem_reads | `index_join` | 9.47ms | 7.88ms | 0.8× | 2.4% | PASS |
| mem_reads | `index_join_scan` | 3.23ms | 4.71ms | 1.5× | 1.9% | PASS |
| mem_reads | `types_table_scan` | 905.82ms | 971.04ms | 1.1× | 1.6% | PASS |
| mem_reads | `table_scan` | 1.01s | 1.05s | 1.0× | 0.7% | PASS |
| mem_reads | `oltp_read_only` | 109.36ms | 102.98ms | 0.9× | 0.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 177.75ms | 276.67ms | 1.6× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 13.58ms | 29.71ms | 2.2× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 52.16ms | 115.59ms | 2.2× | 0.9% | PASS |
| mem_writes | `oltp_update_non_index` | 39.76ms | 70.07ms | 1.8× | 1.2% | PASS |
| mem_writes | `oltp_delete_insert` | 44.18ms | 85.41ms | 1.9× | 1.2% | PASS |
| mem_writes | `oltp_write_only` | 22.94ms | 51.29ms | 2.2× | 1.3% | PASS |
| mem_writes | `types_delete_insert` | 31.40ms | 44.28ms | 1.4× | 1.3% | PASS |
| mem_writes | `oltp_read_write` | 80.44ms | 114.02ms | 1.4× | 1.6% | PASS |
| file_reads | `oltp_point_select` | 98.57ms | 45.04ms | 0.5× | 1.5% | PASS |
| file_reads | `oltp_range_select` | 22.50ms | 12.71ms | 0.6× | 1.1% | PASS |
| file_reads | `oltp_sum_range` | 20.72ms | 12.77ms | 0.6× | 1.2% | PASS |
| file_reads | `oltp_order_range` | 3.71ms | 2.82ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_distinct_range` | 4.50ms | 3.67ms | 0.8× | 1.0% | PASS |
| file_reads | `oltp_index_scan` | 10.33ms | 6.74ms | 0.7× | 1.4% | PASS |
| file_reads | `select_random_points` | 26.06ms | 18.29ms | 0.7× | 1.3% | PASS |
| file_reads | `select_random_ranges` | 9.82ms | 5.94ms | 0.6× | 0.9% | PASS |
| file_reads | `covering_index_scan` | 10.60ms | 5.62ms | 0.5× | 1.0% | PASS |
| file_reads | `groupby_scan` | 29.29ms | 28.72ms | 1.0× | 0.7% | PASS |
| file_reads | `index_join` | 13.43ms | 8.83ms | 0.7× | 1.4% | PASS |
| file_reads | `index_join_scan` | 4.13ms | 5.04ms | 1.2× | 1.0% | PASS |
| file_reads | `types_table_scan` | 897.73ms | 967.13ms | 1.1× | 0.9% | PASS |
| file_reads | `table_scan` | 1.05s | 1.06s | 1.0× | 2.8% | PASS |
| file_reads | `oltp_read_only` | 209.70ms | 127.59ms | 0.6× | 2.0% | PASS |
| file_writes | `oltp_bulk_insert` | 282.34ms | 360.07ms | 1.3× | 10.7% | PASS |
| file_writes | `oltp_insert` | 26.95ms | 54.09ms | 2.0× | 16.7% | PASS |
| file_writes | `oltp_update_index` | 189.07ms | 200.03ms | 1.1× | 19.4% | PASS |
| file_writes | `oltp_update_non_index` | 142.69ms | 129.24ms | 0.9× | 8.9% | PASS |
| file_writes | `oltp_delete_insert` | 182.57ms | 152.31ms | 0.8× | 12.3% | PASS |
| file_writes | `oltp_write_only` | 121.67ms | 108.73ms | 0.9× | 8.8% | PASS |
| file_writes | `types_delete_insert` | 151.18ms | 87.13ms | 0.6× | 18.9% | PASS |
| file_writes | `oltp_read_write` | 191.72ms | 172.92ms | 0.9× | 14.5% | PASS |
| ac_reads | `oltp_point_select` | 49.54ms | 44.53ms | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_range_select` | 17.23ms | 12.57ms | 0.7× | 1.5% | PASS |
| ac_reads | `oltp_sum_range` | 15.40ms | 12.52ms | 0.8× | 0.6% | PASS |
| ac_reads | `oltp_order_range` | 3.25ms | 2.81ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 4.03ms | 3.65ms | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_index_scan` | 5.75ms | 6.71ms | 1.2× | 1.1% | PASS |
| ac_reads | `select_random_points` | 20.60ms | 18.03ms | 0.9× | 1.0% | PASS |
| ac_reads | `select_random_ranges` | 5.20ms | 5.94ms | 1.1× | 0.7% | PASS |
| ac_reads | `covering_index_scan` | 5.92ms | 5.63ms | 1.0× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 29.00ms | 28.77ms | 1.0× | 0.7% | PASS |
| ac_reads | `index_join` | 11.13ms | 8.84ms | 0.8× | 1.1% | PASS |
| ac_reads | `index_join_scan` | 3.72ms | 4.99ms | 1.3× | 1.1% | PASS |
| ac_reads | `types_table_scan` | 950.48ms | 989.50ms | 1.0× | 2.1% | PASS |
| ac_reads | `table_scan` | 1.02s | 1.05s | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_read_only` | 145.03ms | 127.67ms | 0.9× | 2.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.44ms | 55.18ms | 2.7× | 19.9% | PASS |
| ac_writes | `oltp_insert_ac` | 25.28ms | 74.43ms | 2.9× | 28.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 31.76ms | 116.29ms | 3.7× | 43.9% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 26.69ms | 99.47ms | 3.7× | 57.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 26.56ms | 90.25ms | 3.4× | 39.3% | PASS |
| ac_writes | `oltp_write_only_ac` | 20.80ms | 73.52ms | 3.5× | 16.1% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.08ms | 65.79ms | 3.3× | 22.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.14ms | 81.45ms | 2.8× | 32.2% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 28.93ms | 28.63ms | 1.0× | 2.1% | PASS |
| mem_reads | `oltp_range_select` | 15.16ms | 11.05ms | 0.7× | 2.5% | PASS |
| mem_reads | `oltp_sum_range` | 13.31ms | 10.92ms | 0.8× | 1.9% | PASS |
| mem_reads | `oltp_order_range` | 2.90ms | 2.63ms | 0.9× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 3.65ms | 3.51ms | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 3.30ms | 5.09ms | 1.5× | 1.5% | PASS |
| mem_reads | `select_random_points` | 20.11ms | 17.47ms | 0.9× | 2.0% | PASS |
| mem_reads | `select_random_ranges` | 2.90ms | 4.40ms | 1.5× | 2.0% | PASS |
| mem_reads | `covering_index_scan` | 3.33ms | 3.93ms | 1.2× | 1.5% | PASS |
| mem_reads | `groupby_scan` | 28.77ms | 29.40ms | 1.0× | 0.6% | PASS |
| mem_reads | `index_join` | 9.84ms | 8.31ms | 0.8× | 3.2% | PASS |
| mem_reads | `index_join_scan` | 3.27ms | 5.08ms | 1.6× | 2.1% | PASS |
| mem_reads | `types_table_scan` | 1.01s | 1.03s | 1.0× | 3.1% | PASS |
| mem_reads | `table_scan` | 1.07s | 1.08s | 1.0× | 3.1% | PASS |
| mem_reads | `oltp_read_only` | 114.97ms | 105.81ms | 0.9× | 2.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 178.58ms | 277.30ms | 1.6× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 14.07ms | 30.66ms | 2.2× | 1.4% | PASS |
| mem_writes | `oltp_update_index` | 54.12ms | 118.14ms | 2.2× | 1.4% | PASS |
| mem_writes | `oltp_update_non_index` | 38.21ms | 66.23ms | 1.7× | 1.6% | PASS |
| mem_writes | `oltp_delete_insert` | 41.60ms | 82.68ms | 2.0× | 1.8% | PASS |
| mem_writes | `oltp_write_only` | 22.08ms | 49.97ms | 2.3× | 1.6% | PASS |
| mem_writes | `types_delete_insert` | 30.11ms | 42.37ms | 1.4× | 1.8% | PASS |
| mem_writes | `oltp_read_write` | 78.45ms | 112.78ms | 1.4× | 2.1% | PASS |
| file_reads | `oltp_point_select` | 89.48ms | 44.74ms | 0.5× | 3.2% | PASS |
| file_reads | `oltp_range_select` | 22.70ms | 12.95ms | 0.6× | 2.8% | PASS |
| file_reads | `oltp_sum_range` | 20.94ms | 12.95ms | 0.6× | 2.3% | PASS |
| file_reads | `oltp_order_range` | 3.68ms | 2.84ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_distinct_range` | 4.42ms | 3.73ms | 0.8× | 1.0% | PASS |
| file_reads | `oltp_index_scan` | 9.89ms | 6.75ms | 0.7× | 4.2% | PASS |
| file_reads | `select_random_points` | 26.52ms | 18.73ms | 0.7× | 2.6% | PASS |
| file_reads | `select_random_ranges` | 8.94ms | 5.99ms | 0.7× | 3.1% | PASS |
| file_reads | `covering_index_scan` | 9.83ms | 5.59ms | 0.6× | 2.3% | PASS |
| file_reads | `groupby_scan` | 29.63ms | 29.52ms | 1.0× | 1.0% | PASS |
| file_reads | `index_join` | 13.51ms | 9.05ms | 0.7× | 2.8% | PASS |
| file_reads | `index_join_scan` | 4.17ms | 5.17ms | 1.2× | 1.6% | PASS |
| file_reads | `types_table_scan` | 1.03s | 1.04s | 1.0× | 2.6% | PASS |
| file_reads | `table_scan` | 1.04s | 1.10s | 1.1× | 2.2% | PASS |
| file_reads | `oltp_read_only` | 209.87ms | 129.69ms | 0.6× | 2.8% | PASS |
| file_writes | `oltp_bulk_insert` | 239.95ms | 338.05ms | 1.4× | 4.9% | PASS |
| file_writes | `oltp_insert` | 28.71ms | 50.38ms | 1.8× | 14.2% | PASS |
| file_writes | `oltp_update_index` | 155.02ms | 191.90ms | 1.2× | 2.2% | PASS |
| file_writes | `oltp_update_non_index` | 128.82ms | 126.08ms | 1.0× | 1.1% | PASS |
| file_writes | `oltp_delete_insert` | 155.25ms | 142.22ms | 0.9× | 2.6% | PASS |
| file_writes | `oltp_write_only` | 113.62ms | 98.37ms | 0.9× | 5.5% | PASS |
| file_writes | `types_delete_insert` | 111.66ms | 78.83ms | 0.7× | 12.2% | PASS |
| file_writes | `oltp_read_write` | 167.96ms | 155.72ms | 0.9× | 7.1% | PASS |
| ac_reads | `oltp_point_select` | 47.85ms | 44.03ms | 0.9× | 2.7% | PASS |
| ac_reads | `oltp_range_select` | 16.71ms | 12.51ms | 0.7× | 1.7% | PASS |
| ac_reads | `oltp_sum_range` | 15.28ms | 12.33ms | 0.8× | 1.8% | PASS |
| ac_reads | `oltp_order_range` | 3.15ms | 2.82ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_distinct_range` | 3.88ms | 3.68ms | 0.9× | 0.8% | PASS |
| ac_reads | `oltp_index_scan` | 5.68ms | 6.60ms | 1.2× | 2.2% | PASS |
| ac_reads | `select_random_points` | 19.41ms | 17.50ms | 0.9× | 1.6% | PASS |
| ac_reads | `select_random_ranges` | 4.94ms | 5.89ms | 1.2× | 2.4% | PASS |
| ac_reads | `covering_index_scan` | 5.89ms | 5.54ms | 0.9× | 3.1% | PASS |
| ac_reads | `groupby_scan` | 28.47ms | 29.22ms | 1.0× | 0.8% | PASS |
| ac_reads | `index_join` | 10.53ms | 8.65ms | 0.8× | 1.2% | PASS |
| ac_reads | `index_join_scan` | 3.68ms | 4.91ms | 1.3× | 1.4% | PASS |
| ac_reads | `types_table_scan` | 897.65ms | 978.45ms | 1.1× | 1.6% | PASS |
| ac_reads | `table_scan` | 1.07s | 1.10s | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_read_only` | 142.12ms | 128.09ms | 0.9× | 1.5% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 24.72ms | 52.74ms | 2.1× | 17.1% | PASS |
| ac_writes | `oltp_insert_ac` | 27.05ms | 68.80ms | 2.5× | 15.6% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.72ms | 80.81ms | 2.9× | 17.8% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.29ms | 61.19ms | 2.7× | 13.2% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 26.88ms | 71.15ms | 2.6× | 14.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.90ms | 66.35ms | 2.6× | 17.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.20ms | 60.47ms | 3.0× | 12.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.52ms | 78.90ms | 2.6× | 24.4% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 32.47ms | 40.11ms | 1.2× | 2.1% | PASS |
| mem_reads | `oltp_range_select` | 19.28ms | 21.22ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_sum_range` | 17.73ms | 20.63ms | 1.2× | 0.9% | PASS |
| mem_reads | `oltp_order_range` | 3.75ms | 4.28ms | 1.1× | 2.5% | PASS |
| mem_reads | `oltp_distinct_range` | 4.73ms | 5.33ms | 1.1× | 1.7% | PASS |
| mem_reads | `oltp_index_scan` | 4.40ms | 6.01ms | 1.4× | 2.3% | PASS |
| mem_reads | `select_random_points` | 25.67ms | 30.86ms | 1.2× | 1.3% | PASS |
| mem_reads | `select_random_ranges` | 7.62ms | 8.97ms | 1.2× | 1.2% | PASS |
| mem_reads | `covering_index_scan` | 4.14ms | 4.25ms | 1.0× | 2.0% | PASS |
| mem_reads | `groupby_scan` | 36.89ms | 40.80ms | 1.1× | 0.8% | PASS |
| mem_reads | `index_join` | 8.01ms | 10.38ms | 1.3× | 1.9% | PASS |
| mem_reads | `index_join_scan` | 3.94ms | 5.51ms | 1.4× | 2.3% | PASS |
| mem_reads | `types_table_scan` | 1.04s | 1.20s | 1.1× | 0.6% | PASS |
| mem_reads | `table_scan` | 1.20s | 1.30s | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_read_only` | 156.57ms | 176.11ms | 1.1× | 1.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 240.08ms | 357.11ms | 1.5× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 18.60ms | 36.66ms | 2.0× | 1.2% | PASS |
| mem_writes | `oltp_update_index` | 67.46ms | 134.68ms | 2.0× | 1.7% | PASS |
| mem_writes | `oltp_update_non_index` | 52.54ms | 90.08ms | 1.7× | 1.8% | PASS |
| mem_writes | `oltp_delete_insert` | 51.22ms | 104.99ms | 2.0× | 1.6% | PASS |
| mem_writes | `oltp_write_only` | 27.46ms | 63.96ms | 2.3× | 1.9% | FAIL |
| mem_writes | `types_delete_insert` | 33.31ms | 56.70ms | 1.7× | 2.3% | PASS |
| mem_writes | `oltp_read_write` | 109.62ms | 172.90ms | 1.6× | 2.5% | PASS |
| file_reads | `oltp_point_select` | 105.82ms | 60.12ms | 0.6× | 1.4% | PASS |
| file_reads | `oltp_range_select` | 30.51ms | 24.58ms | 0.8× | 2.0% | PASS |
| file_reads | `oltp_sum_range` | 27.63ms | 23.63ms | 0.9× | 1.5% | PASS |
| file_reads | `oltp_order_range` | 5.11ms | 4.69ms | 0.9× | 2.5% | PASS |
| file_reads | `oltp_distinct_range` | 6.39ms | 6.00ms | 0.9× | 2.8% | PASS |
| file_reads | `oltp_index_scan` | 11.91ms | 8.00ms | 0.7× | 1.2% | PASS |
| file_reads | `select_random_points` | 36.23ms | 34.44ms | 1.0× | 1.3% | PASS |
| file_reads | `select_random_ranges` | 15.50ms | 11.02ms | 0.7× | 1.3% | PASS |
| file_reads | `covering_index_scan` | 11.94ms | 6.30ms | 0.5× | 1.7% | PASS |
| file_reads | `groupby_scan` | 38.62ms | 41.28ms | 1.1× | 0.8% | PASS |
| file_reads | `index_join` | 12.59ms | 12.11ms | 1.0× | 2.0% | PASS |
| file_reads | `index_join_scan` | 5.24ms | 5.95ms | 1.1× | 3.4% | PASS |
| file_reads | `types_table_scan` | 1.07s | 1.21s | 1.1× | 1.8% | PASS |
| file_reads | `table_scan` | 1.32s | 1.32s | 1.0× | 3.5% | PASS |
| file_reads | `oltp_read_only` | 264.97ms | 204.38ms | 0.8× | 1.4% | PASS |
| file_writes | `oltp_bulk_insert` | 252.89ms | 365.96ms | 1.4× | 0.8% | PASS |
| file_writes | `oltp_insert` | 25.78ms | 42.08ms | 1.6× | 1.5% | PASS |
| file_writes | `oltp_update_index` | 97.78ms | 145.68ms | 1.5× | 1.5% | PASS |
| file_writes | `oltp_update_non_index` | 78.32ms | 101.63ms | 1.3× | 1.6% | PASS |
| file_writes | `oltp_delete_insert` | 79.33ms | 114.89ms | 1.4× | 2.2% | PASS |
| file_writes | `oltp_write_only` | 53.44ms | 73.93ms | 1.4× | 1.6% | PASS |
| file_writes | `types_delete_insert` | 51.18ms | 62.59ms | 1.2× | 1.9% | PASS |
| file_writes | `oltp_read_write` | 135.24ms | 182.79ms | 1.4× | 1.7% | PASS |
| ac_reads | `oltp_point_select` | 55.80ms | 58.26ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_range_select` | 24.18ms | 24.40ms | 1.0× | 2.3% | PASS |
| ac_reads | `oltp_sum_range` | 21.97ms | 23.84ms | 1.1× | 2.0% | PASS |
| ac_reads | `oltp_order_range` | 4.77ms | 4.88ms | 1.0× | 4.6% | PASS |
| ac_reads | `oltp_distinct_range` | 5.69ms | 5.89ms | 1.0× | 2.8% | PASS |
| ac_reads | `oltp_index_scan` | 7.12ms | 8.05ms | 1.1× | 1.5% | PASS |
| ac_reads | `select_random_points` | 30.35ms | 34.60ms | 1.1× | 2.9% | PASS |
| ac_reads | `select_random_ranges` | 10.69ms | 11.10ms | 1.0× | 1.4% | PASS |
| ac_reads | `covering_index_scan` | 6.87ms | 6.30ms | 0.9× | 2.1% | PASS |
| ac_reads | `groupby_scan` | 38.41ms | 41.99ms | 1.1× | 1.2% | PASS |
| ac_reads | `index_join` | 9.96ms | 12.35ms | 1.2× | 1.9% | PASS |
| ac_reads | `index_join_scan` | 4.90ms | 6.10ms | 1.2× | 3.7% | PASS |
| ac_reads | `types_table_scan` | 1.09s | 1.22s | 1.1× | 3.4% | PASS |
| ac_reads | `table_scan` | 1.38s | 1.33s | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_read_only` | 197.98ms | 206.22ms | 1.0× | 1.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 23.74ms | 61.31ms | 2.6× | 6.9% | PASS |
| ac_writes | `oltp_insert_ac` | 25.21ms | 81.33ms | 3.2× | 6.0% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.32ms | 89.92ms | 3.3× | 6.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.43ms | 70.34ms | 3.1× | 4.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.66ms | 81.85ms | 3.3× | 5.5% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.35ms | 80.77ms | 3.2× | 6.1% | PASS |
| ac_writes | `types_delete_insert_ac` | 23.04ms | 71.20ms | 3.1× | 7.8% | PASS |
| ac_writes | `oltp_read_write_ac` | 34.28ms | 89.34ms | 2.6× | 4.3% | PASS |

</details>

</details>

## Version-control latency

Wall time: 1m 49s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 69.73ms | 130.00ms | 53.6% | 0.8% | PASS |
| `status_dirty_many_tables` | 73.16ms | 130.00ms | 56.3% | 1.1% | PASS |
| `diff_regular_working_one_table` | 65.39ms | 120.00ms | 54.5% | 0.7% | PASS |
| `diff_regular_working_many_tables` | 76.87ms | 140.00ms | 54.9% | 0.7% | PASS |
| `diff_stat_working_many_tables` | 76.58ms | 140.00ms | 54.7% | 0.5% | PASS |
| `diff_schema_working_many_tables` | 77.13ms | 140.00ms | 55.1% | 0.6% | PASS |
| `branch_list_many_branches` | 16.21ms | 35.00ms | 46.3% | 1.4% | PASS |
| `branch_create_delete` | 19.11ms | 40.00ms | 47.8% | 1.7% | PASS |
| `checkout_branch_clean` | 105.33ms | 150.00ms | 70.2% | 0.9% | PASS |
| `merge_data_no_conflicts` | 31.30ms | 50.00ms | 62.6% | 1.4% | PASS |
| `merge_schema_no_conflicts` | 17.01ms | 35.00ms | 48.6% | 1.7% | PASS |
| `merge_data_conflicts` | 23.82ms | 180.00ms | 13.2% | 1.6% | PASS |
| `merge_data_conflicts_with_resolve` | 23.70ms | 180.00ms | 13.2% | 1.3% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
