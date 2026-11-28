# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-11-28 19:14 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261122.9.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/46171909144)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.18s | 8.66s | 1.1× | 1.1% | **PASS** |
| Writes | 1.52s | 2.57s | 1.7× | 1.0% | **PASS** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.58s | 8.76s | 1.0× | 1.3% | **PASS** |
| Writes | 2.56s | 3.29s | 1.3× | 1.7% | **PASS** |
| Autocommit writes | 488.63ms | 1.58s | 3.2× | 4.8% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.82s | 1.92s | 1.1× | 1.2% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.95s | 2.04s | 1.0× | 1.2% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.44s | 2.62s | 1.1× | 1.1% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.97s | 2.07s | 1.0× | 0.9% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 269.61ms | 454.44ms | 1.7× | 1.0% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 388.95ms | 664.72ms | 1.7× | 1.1% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 479.61ms | 835.22ms | 1.7× | 1.0% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 378.68ms | 620.25ms | 1.6× | 0.9% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 1.88s | 1.94s | 1.0× | 1.0% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.01s | 2.04s | 1.0× | 1.3% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.64s | 2.70s | 1.0× | 1.6% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.05s | 2.09s | 1.0× | 1.1% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 343.36ms | 511.01ms | 1.5× | 1.3% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 512.62ms | 741.06ms | 1.4× | 1.7% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.25s | 1.36s | 1.1× | 3.5% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 457.26ms | 681.33ms | 1.5× | 1.4% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.83s | 1.94s | 1.1× | 1.2% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.95s | 2.05s | 1.1× | 1.5% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.58s | 2.71s | 1.0× | 1.3% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.99s | 2.08s | 1.0× | 1.1% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 77.61ms | 289.40ms | 3.7× | 5.3% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 83.34ms | 291.99ms | 3.5× | 5.1% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 248.29ms | 700.62ms | 2.8× | 4.4% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 79.39ms | 294.29ms | 3.7× | 4.5% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 15.66ms | 18.19ms | 1.2× | 0.9% | PASS |
| mem_reads | `oltp_range_select` | 7.87ms | 7.83ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_sum_range` | 7.38ms | 7.71ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_order_range` | 2.00ms | 2.08ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 2.64ms | 2.76ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_index_scan` | 2.74ms | 3.50ms | 1.3× | 1.3% | PASS |
| mem_reads | `select_random_points` | 8.60ms | 9.01ms | 1.0× | 1.5% | PASS |
| mem_reads | `select_random_ranges` | 2.31ms | 2.58ms | 1.1× | 1.6% | PASS |
| mem_reads | `covering_index_scan` | 2.57ms | 2.75ms | 1.1× | 1.3% | PASS |
| mem_reads | `groupby_scan` | 21.83ms | 23.66ms | 1.1× | 0.4% | PASS |
| mem_reads | `index_join` | 4.17ms | 5.80ms | 1.4× | 1.0% | PASS |
| mem_reads | `index_join_scan` | 2.36ms | 3.65ms | 1.5× | 1.6% | PASS |
| mem_reads | `types_table_scan` | 777.83ms | 832.66ms | 1.1× | 0.4% | PASS |
| mem_reads | `table_scan` | 891.59ms | 921.09ms | 1.0× | 0.7% | PASS |
| mem_reads | `oltp_read_only` | 70.85ms | 77.51ms | 1.1× | 0.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 102.22ms | 158.06ms | 1.5× | 0.3% | PASS |
| mem_writes | `oltp_insert` | 9.31ms | 16.91ms | 1.8× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 34.61ms | 67.15ms | 1.9× | 0.9% | PASS |
| mem_writes | `oltp_update_non_index` | 21.89ms | 39.24ms | 1.8× | 1.0% | PASS |
| mem_writes | `oltp_delete_insert` | 29.48ms | 47.45ms | 1.6× | 1.1% | PASS |
| mem_writes | `oltp_write_only` | 14.15ms | 29.76ms | 2.1× | 1.2% | PASS |
| mem_writes | `types_delete_insert` | 15.69ms | 24.73ms | 1.6× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 42.27ms | 71.14ms | 1.7× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 36.73ms | 22.59ms | 0.6× | 0.6% | PASS |
| file_reads | `oltp_range_select` | 10.11ms | 8.35ms | 0.8× | 0.9% | PASS |
| file_reads | `oltp_sum_range` | 9.51ms | 8.25ms | 0.9× | 1.0% | PASS |
| file_reads | `oltp_order_range` | 2.27ms | 2.14ms | 0.9× | 1.4% | PASS |
| file_reads | `oltp_distinct_range` | 2.88ms | 2.83ms | 1.0× | 2.5% | PASS |
| file_reads | `oltp_index_scan` | 5.04ms | 4.04ms | 0.8× | 1.1% | PASS |
| file_reads | `select_random_points` | 10.85ms | 9.50ms | 0.9× | 1.3% | PASS |
| file_reads | `select_random_ranges` | 4.35ms | 2.98ms | 0.7× | 1.8% | PASS |
| file_reads | `covering_index_scan` | 4.82ms | 3.09ms | 0.6× | 0.8% | PASS |
| file_reads | `groupby_scan` | 22.79ms | 23.84ms | 1.0× | 0.8% | PASS |
| file_reads | `index_join` | 5.47ms | 6.04ms | 1.1× | 1.0% | PASS |
| file_reads | `index_join_scan` | 2.71ms | 3.78ms | 1.4× | 1.4% | PASS |
| file_reads | `types_table_scan` | 777.20ms | 832.67ms | 1.1× | 0.3% | PASS |
| file_reads | `table_scan` | 882.52ms | 920.47ms | 1.0× | 0.7% | PASS |
| file_reads | `oltp_read_only` | 102.48ms | 86.06ms | 0.8× | 1.0% | PASS |
| file_writes | `oltp_bulk_insert` | 110.44ms | 167.38ms | 1.5× | 0.6% | PASS |
| file_writes | `oltp_insert` | 12.44ms | 19.08ms | 1.5× | 1.3% | PASS |
| file_writes | `oltp_update_index` | 45.99ms | 76.31ms | 1.7× | 1.4% | PASS |
| file_writes | `oltp_update_non_index` | 33.79ms | 49.73ms | 1.5× | 2.2% | PASS |
| file_writes | `oltp_delete_insert` | 39.74ms | 57.06ms | 1.4× | 1.0% | PASS |
| file_writes | `oltp_write_only` | 24.63ms | 36.85ms | 1.5× | 0.8% | PASS |
| file_writes | `types_delete_insert` | 22.98ms | 26.80ms | 1.2× | 1.7% | PASS |
| file_writes | `oltp_read_write` | 53.35ms | 77.80ms | 1.5× | 1.4% | PASS |
| ac_reads | `oltp_point_select` | 22.28ms | 22.59ms | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_range_select` | 8.59ms | 8.32ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_sum_range` | 7.98ms | 8.15ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_order_range` | 2.09ms | 2.11ms | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_distinct_range` | 2.77ms | 2.83ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_index_scan` | 3.69ms | 4.04ms | 1.1× | 1.6% | PASS |
| ac_reads | `select_random_points` | 9.89ms | 9.81ms | 1.0× | 2.1% | PASS |
| ac_reads | `select_random_ranges` | 3.13ms | 3.11ms | 1.0× | 2.1% | PASS |
| ac_reads | `covering_index_scan` | 3.42ms | 3.25ms | 1.0× | 2.0% | PASS |
| ac_reads | `groupby_scan` | 22.33ms | 23.82ms | 1.1× | 0.8% | PASS |
| ac_reads | `index_join` | 4.82ms | 6.13ms | 1.3× | 1.3% | PASS |
| ac_reads | `index_join_scan` | 2.63ms | 3.78ms | 1.4× | 3.0% | PASS |
| ac_reads | `types_table_scan` | 774.41ms | 831.26ms | 1.1× | 0.5% | PASS |
| ac_reads | `table_scan` | 884.50ms | 921.81ms | 1.0× | 0.6% | PASS |
| ac_reads | `oltp_read_only` | 79.57ms | 84.21ms | 1.1× | 1.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.45ms | 28.57ms | 3.4× | 6.8% | PASS |
| ac_writes | `oltp_insert_ac` | 9.46ms | 34.43ms | 3.6× | 6.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.32ms | 42.35ms | 4.1× | 2.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.86ms | 32.79ms | 3.7× | 5.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.38ms | 37.89ms | 4.0× | 4.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.57ms | 39.17ms | 3.7× | 4.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.44ms | 32.71ms | 3.9× | 6.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 12.13ms | 41.49ms | 3.4× | 4.1% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.48ms | 25.06ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_range_select` | 12.80ms | 10.13ms | 0.8× | 1.1% | PASS |
| mem_reads | `oltp_sum_range` | 12.89ms | 9.77ms | 0.8× | 1.0% | PASS |
| mem_reads | `oltp_order_range` | 2.51ms | 2.34ms | 0.9× | 0.8% | PASS |
| mem_reads | `oltp_distinct_range` | 3.19ms | 3.03ms | 0.9× | 0.9% | PASS |
| mem_reads | `oltp_index_scan` | 2.87ms | 4.68ms | 1.6× | 1.2% | PASS |
| mem_reads | `select_random_points` | 18.95ms | 17.31ms | 0.9× | 1.2% | PASS |
| mem_reads | `select_random_ranges` | 2.44ms | 3.79ms | 1.6× | 0.7% | PASS |
| mem_reads | `covering_index_scan` | 2.59ms | 3.09ms | 1.2× | 2.1% | PASS |
| mem_reads | `groupby_scan` | 24.63ms | 24.63ms | 1.0× | 0.5% | PASS |
| mem_reads | `index_join` | 9.62ms | 7.23ms | 0.8× | 2.2% | PASS |
| mem_reads | `index_join_scan` | 2.81ms | 4.79ms | 1.7× | 1.4% | PASS |
| mem_reads | `types_table_scan` | 808.04ms | 868.93ms | 1.1× | 1.2% | PASS |
| mem_reads | `table_scan` | 923.26ms | 965.26ms | 1.0× | 2.4% | PASS |
| mem_reads | `oltp_read_only` | 100.44ms | 94.89ms | 0.9× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 140.50ms | 217.90ms | 1.6× | 0.4% | PASS |
| mem_writes | `oltp_insert` | 11.21ms | 25.08ms | 2.2× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 48.41ms | 106.62ms | 2.2× | 0.9% | PASS |
| mem_writes | `oltp_update_non_index` | 33.96ms | 60.64ms | 1.8× | 1.2% | PASS |
| mem_writes | `oltp_delete_insert` | 38.81ms | 73.07ms | 1.9× | 0.9% | PASS |
| mem_writes | `oltp_write_only` | 20.29ms | 43.59ms | 2.1× | 1.2% | PASS |
| mem_writes | `types_delete_insert` | 27.40ms | 37.37ms | 1.4× | 1.8% | PASS |
| mem_writes | `oltp_read_write` | 68.37ms | 100.47ms | 1.5× | 1.7% | PASS |
| file_reads | `oltp_point_select` | 48.19ms | 30.44ms | 0.6× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 14.63ms | 10.61ms | 0.7× | 1.3% | PASS |
| file_reads | `oltp_sum_range` | 14.66ms | 10.29ms | 0.7× | 1.7% | PASS |
| file_reads | `oltp_order_range` | 2.74ms | 2.41ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_distinct_range` | 3.45ms | 3.11ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_index_scan` | 5.20ms | 5.00ms | 1.0× | 1.7% | PASS |
| file_reads | `select_random_points` | 21.30ms | 17.86ms | 0.8× | 1.2% | PASS |
| file_reads | `select_random_ranges` | 4.66ms | 4.11ms | 0.9× | 2.2% | PASS |
| file_reads | `covering_index_scan` | 4.83ms | 3.55ms | 0.7× | 1.1% | PASS |
| file_reads | `groupby_scan` | 24.69ms | 24.68ms | 1.0× | 0.6% | PASS |
| file_reads | `index_join` | 10.73ms | 7.47ms | 0.7× | 2.2% | PASS |
| file_reads | `index_join_scan` | 3.12ms | 4.93ms | 1.6× | 3.1% | PASS |
| file_reads | `types_table_scan` | 797.99ms | 862.64ms | 1.1× | 0.8% | PASS |
| file_reads | `table_scan` | 925.15ms | 953.47ms | 1.0× | 1.8% | PASS |
| file_reads | `oltp_read_only` | 127.43ms | 97.59ms | 0.8× | 1.1% | PASS |
| file_writes | `oltp_bulk_insert` | 154.10ms | 228.75ms | 1.5× | 0.7% | PASS |
| file_writes | `oltp_insert` | 15.00ms | 30.07ms | 2.0× | 1.7% | PASS |
| file_writes | `oltp_update_index` | 66.77ms | 118.06ms | 1.8× | 1.8% | PASS |
| file_writes | `oltp_update_non_index` | 51.07ms | 72.58ms | 1.4× | 2.0% | PASS |
| file_writes | `oltp_delete_insert` | 59.63ms | 84.98ms | 1.4× | 1.4% | PASS |
| file_writes | `oltp_write_only` | 35.95ms | 52.16ms | 1.5× | 2.4% | PASS |
| file_writes | `types_delete_insert` | 44.42ms | 44.80ms | 1.0× | 2.3% | PASS |
| file_writes | `oltp_read_write` | 85.69ms | 109.67ms | 1.3× | 1.4% | PASS |
| ac_reads | `oltp_point_select` | 32.72ms | 30.02ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_range_select` | 13.54ms | 10.54ms | 0.8× | 1.2% | PASS |
| ac_reads | `oltp_sum_range` | 13.27ms | 10.17ms | 0.8× | 1.5% | PASS |
| ac_reads | `oltp_order_range` | 2.66ms | 2.41ms | 0.9× | 1.6% | PASS |
| ac_reads | `oltp_distinct_range` | 3.32ms | 3.09ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_index_scan` | 3.84ms | 4.98ms | 1.3× | 2.2% | PASS |
| ac_reads | `select_random_points` | 20.50ms | 18.11ms | 0.9× | 1.7% | PASS |
| ac_reads | `select_random_ranges` | 3.36ms | 4.24ms | 1.3× | 2.3% | PASS |
| ac_reads | `covering_index_scan` | 3.43ms | 3.65ms | 1.1× | 1.7% | PASS |
| ac_reads | `groupby_scan` | 24.75ms | 24.81ms | 1.0× | 0.5% | PASS |
| ac_reads | `index_join` | 10.26ms | 7.29ms | 0.7× | 1.6% | PASS |
| ac_reads | `index_join_scan` | 3.05ms | 4.84ms | 1.6× | 2.4% | PASS |
| ac_reads | `types_table_scan` | 798.52ms | 865.10ms | 1.1× | 1.1% | PASS |
| ac_reads | `table_scan` | 905.41ms | 959.14ms | 1.1× | 1.2% | PASS |
| ac_reads | `oltp_read_only` | 107.45ms | 99.62ms | 0.9× | 1.5% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 9.23ms | 27.90ms | 3.0× | 4.8% | PASS |
| ac_writes | `oltp_insert_ac` | 10.37ms | 35.25ms | 3.4× | 4.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 11.07ms | 43.43ms | 3.9× | 4.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 9.00ms | 33.59ms | 3.7× | 5.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 10.26ms | 37.71ms | 3.7× | 5.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.09ms | 38.20ms | 3.8× | 4.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 9.50ms | 34.02ms | 3.6× | 7.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.83ms | 41.89ms | 3.0× | 5.5% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 31.41ms | 31.40ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_range_select` | 13.86ms | 12.20ms | 0.9× | 1.0% | PASS |
| mem_reads | `oltp_sum_range` | 13.21ms | 11.74ms | 0.9× | 1.1% | PASS |
| mem_reads | `oltp_order_range` | 2.96ms | 2.89ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 3.86ms | 3.87ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 3.57ms | 5.20ms | 1.5× | 1.7% | PASS |
| mem_reads | `select_random_points` | 20.55ms | 19.39ms | 0.9× | 0.7% | PASS |
| mem_reads | `select_random_ranges` | 2.88ms | 4.53ms | 1.6× | 1.9% | PASS |
| mem_reads | `covering_index_scan` | 3.42ms | 3.87ms | 1.1× | 1.7% | PASS |
| mem_reads | `groupby_scan` | 33.22ms | 33.12ms | 1.0× | 0.7% | PASS |
| mem_reads | `index_join` | 10.36ms | 8.32ms | 0.8× | 1.3% | PASS |
| mem_reads | `index_join_scan` | 3.17ms | 5.13ms | 1.6× | 1.5% | PASS |
| mem_reads | `types_table_scan` | 1.01s | 1.13s | 1.1× | 0.4% | PASS |
| mem_reads | `table_scan` | 1.17s | 1.23s | 1.1× | 0.6% | PASS |
| mem_reads | `oltp_read_only` | 121.03ms | 119.94ms | 1.0× | 0.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 186.66ms | 285.82ms | 1.5× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 15.21ms | 32.79ms | 2.2× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 56.94ms | 129.36ms | 2.3× | 1.1% | PASS |
| mem_writes | `oltp_update_non_index` | 40.45ms | 74.50ms | 1.8× | 1.3% | PASS |
| mem_writes | `oltp_delete_insert` | 45.73ms | 91.00ms | 2.0× | 1.0% | PASS |
| mem_writes | `oltp_write_only` | 23.43ms | 53.60ms | 2.3× | 1.2% | PASS |
| mem_writes | `types_delete_insert` | 31.80ms | 45.78ms | 1.4× | 1.0% | PASS |
| mem_writes | `oltp_read_write` | 79.40ms | 122.37ms | 1.5× | 1.0% | PASS |
| file_reads | `oltp_point_select` | 61.66ms | 37.77ms | 0.6× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 17.52ms | 13.23ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_sum_range` | 16.71ms | 12.75ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_order_range` | 3.42ms | 3.06ms | 0.9× | 1.6% | PASS |
| file_reads | `oltp_distinct_range` | 4.36ms | 4.09ms | 0.9× | 2.0% | PASS |
| file_reads | `oltp_index_scan` | 6.96ms | 6.24ms | 0.9× | 1.4% | PASS |
| file_reads | `select_random_points` | 24.76ms | 20.90ms | 0.8× | 2.0% | PASS |
| file_reads | `select_random_ranges` | 6.04ms | 5.38ms | 0.9× | 2.0% | PASS |
| file_reads | `covering_index_scan` | 6.70ms | 4.84ms | 0.7× | 1.8% | PASS |
| file_reads | `groupby_scan` | 34.25ms | 33.72ms | 1.0× | 1.3% | PASS |
| file_reads | `index_join` | 12.83ms | 9.73ms | 0.8× | 1.8% | PASS |
| file_reads | `index_join_scan` | 3.75ms | 5.58ms | 1.5× | 2.3% | PASS |
| file_reads | `types_table_scan` | 1.04s | 1.15s | 1.1× | 1.0% | PASS |
| file_reads | `table_scan` | 1.23s | 1.26s | 1.0× | 1.7% | PASS |
| file_reads | `oltp_read_only` | 166.94ms | 129.92ms | 0.8× | 1.2% | PASS |
| file_writes | `oltp_bulk_insert` | 259.86ms | 361.99ms | 1.4× | 2.6% | PASS |
| file_writes | `oltp_insert` | 41.30ms | 60.81ms | 1.5× | 5.5% | PASS |
| file_writes | `oltp_update_index` | 174.88ms | 220.81ms | 1.3× | 2.4% | PASS |
| file_writes | `oltp_update_non_index` | 154.18ms | 143.07ms | 0.9× | 3.1% | PASS |
| file_writes | `oltp_delete_insert` | 172.75ms | 171.19ms | 1.0× | 4.4% | PASS |
| file_writes | `oltp_write_only` | 130.15ms | 117.20ms | 0.9× | 3.4% | PASS |
| file_writes | `types_delete_insert` | 129.16ms | 93.58ms | 0.7× | 5.7% | PASS |
| file_writes | `oltp_read_write` | 187.12ms | 186.94ms | 1.0× | 3.6% | PASS |
| ac_reads | `oltp_point_select` | 41.64ms | 38.11ms | 0.9× | 1.7% | PASS |
| ac_reads | `oltp_range_select` | 15.38ms | 13.20ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_sum_range` | 14.64ms | 12.69ms | 0.9× | 1.7% | PASS |
| ac_reads | `oltp_order_range` | 3.21ms | 3.07ms | 1.0× | 2.1% | PASS |
| ac_reads | `oltp_distinct_range` | 4.11ms | 4.09ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_index_scan` | 4.96ms | 6.20ms | 1.2× | 1.1% | PASS |
| ac_reads | `select_random_points` | 22.66ms | 20.77ms | 0.9× | 1.2% | PASS |
| ac_reads | `select_random_ranges` | 4.08ms | 5.38ms | 1.3× | 1.5% | PASS |
| ac_reads | `covering_index_scan` | 4.64ms | 4.85ms | 1.0× | 1.0% | PASS |
| ac_reads | `groupby_scan` | 33.95ms | 33.54ms | 1.0× | 0.4% | PASS |
| ac_reads | `index_join` | 11.80ms | 9.78ms | 0.8× | 0.9% | PASS |
| ac_reads | `index_join_scan` | 3.53ms | 5.52ms | 1.6× | 1.8% | PASS |
| ac_reads | `types_table_scan` | 1.04s | 1.15s | 1.1× | 1.1% | PASS |
| ac_reads | `table_scan` | 1.23s | 1.26s | 1.0× | 2.3% | PASS |
| ac_reads | `oltp_read_only` | 138.67ms | 131.20ms | 0.9× | 0.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 29.44ms | 73.36ms | 2.5× | 4.4% | PASS |
| ac_writes | `oltp_insert_ac` | 31.28ms | 89.26ms | 2.9× | 4.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 31.50ms | 93.92ms | 3.0× | 2.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 28.86ms | 84.11ms | 2.9× | 6.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 30.96ms | 89.73ms | 2.9× | 4.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 30.64ms | 88.49ms | 2.9× | 3.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 29.96ms | 83.03ms | 2.8× | 5.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 35.65ms | 98.73ms | 2.8× | 6.3% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.34ms | 25.45ms | 1.2× | 0.9% | PASS |
| mem_reads | `oltp_range_select` | 13.86ms | 14.05ms | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_sum_range` | 13.38ms | 13.57ms | 1.0× | 0.7% | PASS |
| mem_reads | `oltp_order_range` | 2.64ms | 2.73ms | 1.0× | 0.9% | PASS |
| mem_reads | `oltp_distinct_range` | 3.32ms | 3.41ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.21ms | 4.27ms | 1.3× | 1.6% | PASS |
| mem_reads | `select_random_points` | 19.40ms | 23.06ms | 1.2× | 0.7% | PASS |
| mem_reads | `select_random_ranges` | 5.17ms | 6.04ms | 1.2× | 1.0% | PASS |
| mem_reads | `covering_index_scan` | 2.60ms | 2.90ms | 1.1× | 1.3% | PASS |
| mem_reads | `groupby_scan` | 25.61ms | 27.98ms | 1.1× | 0.5% | PASS |
| mem_reads | `index_join` | 5.77ms | 7.91ms | 1.4× | 0.8% | PASS |
| mem_reads | `index_join_scan` | 2.92ms | 4.49ms | 1.5× | 1.5% | PASS |
| mem_reads | `types_table_scan` | 800.53ms | 871.15ms | 1.1× | 0.5% | PASS |
| mem_reads | `table_scan` | 945.88ms | 948.74ms | 1.0× | 4.5% | PASS |
| mem_reads | `oltp_read_only` | 103.34ms | 111.12ms | 1.1× | 1.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 144.03ms | 203.32ms | 1.4× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 12.03ms | 22.10ms | 1.8× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 46.49ms | 90.87ms | 2.0× | 0.9% | PASS |
| mem_writes | `oltp_update_non_index` | 33.32ms | 57.86ms | 1.7× | 1.2% | PASS |
| mem_writes | `oltp_delete_insert` | 33.80ms | 64.91ms | 1.9× | 0.9% | PASS |
| mem_writes | `oltp_write_only` | 18.38ms | 39.33ms | 2.1× | 0.9% | PASS |
| mem_writes | `types_delete_insert` | 21.09ms | 34.66ms | 1.6× | 0.7% | PASS |
| mem_writes | `oltp_read_write` | 69.55ms | 107.19ms | 1.5× | 1.3% | PASS |
| file_reads | `oltp_point_select` | 44.57ms | 31.14ms | 0.7× | 0.7% | PASS |
| file_reads | `oltp_range_select` | 16.34ms | 14.76ms | 0.9× | 1.1% | PASS |
| file_reads | `oltp_sum_range` | 15.58ms | 14.20ms | 0.9× | 1.1% | PASS |
| file_reads | `oltp_order_range` | 2.88ms | 2.80ms | 1.0× | 1.7% | PASS |
| file_reads | `oltp_distinct_range` | 3.58ms | 3.52ms | 1.0× | 2.1% | PASS |
| file_reads | `oltp_index_scan` | 5.51ms | 4.86ms | 0.9× | 1.1% | PASS |
| file_reads | `select_random_points` | 21.63ms | 23.45ms | 1.1× | 0.8% | PASS |
| file_reads | `select_random_ranges` | 7.38ms | 6.48ms | 0.9× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 4.82ms | 3.33ms | 0.7× | 1.4% | PASS |
| file_reads | `groupby_scan` | 25.82ms | 28.04ms | 1.1× | 0.7% | PASS |
| file_reads | `index_join` | 7.03ms | 8.14ms | 1.2× | 1.5% | PASS |
| file_reads | `index_join_scan` | 3.24ms | 4.68ms | 1.4× | 1.5% | PASS |
| file_reads | `types_table_scan` | 814.87ms | 872.62ms | 1.1× | 0.9% | PASS |
| file_reads | `table_scan` | 945.53ms | 952.27ms | 1.0× | 4.6% | PASS |
| file_reads | `oltp_read_only` | 131.45ms | 118.04ms | 0.9× | 1.5% | PASS |
| file_writes | `oltp_bulk_insert` | 153.43ms | 212.70ms | 1.4× | 0.7% | PASS |
| file_writes | `oltp_insert` | 15.26ms | 26.40ms | 1.7× | 1.3% | PASS |
| file_writes | `oltp_update_index` | 59.44ms | 99.07ms | 1.7× | 1.9% | PASS |
| file_writes | `oltp_update_non_index` | 44.37ms | 66.22ms | 1.5× | 1.2% | PASS |
| file_writes | `oltp_delete_insert` | 45.89ms | 74.34ms | 1.6× | 1.5% | PASS |
| file_writes | `oltp_write_only` | 30.02ms | 48.22ms | 1.6× | 1.9% | PASS |
| file_writes | `types_delete_insert` | 29.73ms | 40.55ms | 1.4× | 1.7% | PASS |
| file_writes | `oltp_read_write` | 79.13ms | 113.84ms | 1.4× | 1.2% | PASS |
| ac_reads | `oltp_point_select` | 29.07ms | 30.84ms | 1.1× | 1.0% | PASS |
| ac_reads | `oltp_range_select` | 15.04ms | 14.79ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_sum_range` | 14.33ms | 14.24ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_order_range` | 2.81ms | 2.81ms | 1.0× | 2.4% | PASS |
| ac_reads | `oltp_distinct_range` | 3.46ms | 3.52ms | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_index_scan` | 4.20ms | 4.94ms | 1.2× | 1.5% | PASS |
| ac_reads | `select_random_points` | 20.66ms | 24.15ms | 1.2× | 0.9% | PASS |
| ac_reads | `select_random_ranges` | 6.03ms | 6.54ms | 1.1× | 1.1% | PASS |
| ac_reads | `covering_index_scan` | 3.39ms | 3.40ms | 1.0× | 1.5% | PASS |
| ac_reads | `groupby_scan` | 25.78ms | 28.04ms | 1.1× | 0.6% | PASS |
| ac_reads | `index_join` | 6.40ms | 8.26ms | 1.3× | 1.2% | PASS |
| ac_reads | `index_join_scan` | 3.17ms | 4.66ms | 1.5× | 1.5% | PASS |
| ac_reads | `types_table_scan` | 810.85ms | 869.20ms | 1.1× | 0.7% | PASS |
| ac_reads | `table_scan` | 939.61ms | 948.36ms | 1.0× | 2.8% | PASS |
| ac_reads | `oltp_read_only` | 109.46ms | 115.74ms | 1.1× | 0.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.74ms | 27.14ms | 3.1× | 4.3% | PASS |
| ac_writes | `oltp_insert_ac` | 9.83ms | 36.94ms | 3.8× | 4.8% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.48ms | 42.92ms | 4.1× | 3.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.89ms | 31.74ms | 3.6× | 4.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.62ms | 39.09ms | 4.1× | 2.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.79ms | 38.85ms | 4.0× | 2.7% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.54ms | 32.68ms | 3.8× | 8.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.49ms | 44.95ms | 3.3× | 5.1% | PASS |

</details>

</details>

## Version-control latency

Wall time: 2m 1s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 90.72ms | 130.00ms | 69.8% | 0.5% | PASS |
| `status_dirty_many_tables` | 93.85ms | 130.00ms | 72.2% | 0.4% | PASS |
| `diff_regular_working_one_table` | 85.77ms | 120.00ms | 71.5% | 0.4% | PASS |
| `diff_regular_working_many_tables` | 98.66ms | 140.00ms | 70.5% | 0.3% | PASS |
| `diff_stat_working_many_tables` | 98.73ms | 140.00ms | 70.5% | 0.4% | PASS |
| `diff_schema_working_many_tables` | 99.38ms | 140.00ms | 71.0% | 0.3% | PASS |
| `branch_list_many_branches` | 18.98ms | 35.00ms | 54.2% | 1.5% | PASS |
| `branch_create_delete` | 21.21ms | 40.00ms | 53.0% | 1.1% | PASS |
| `checkout_branch_clean` | 56.25ms | 150.00ms | 37.5% | 0.9% | PASS |
| `merge_data_no_conflicts` | 25.12ms | 50.00ms | 50.2% | 1.1% | PASS |
| `merge_schema_no_conflicts` | 18.04ms | 35.00ms | 51.6% | 1.3% | PASS |
| `merge_data_conflicts` | 27.79ms | 180.00ms | 15.4% | 0.7% | PASS |
| `merge_data_conflicts_with_resolve` | 28.03ms | 180.00ms | 15.6% | 1.1% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
