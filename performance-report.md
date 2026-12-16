# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-16 06:07 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/49718521836)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 10.10s | 10.34s | 1.0× | 1.7% | **PASS** |
| Writes | 2.06s | 3.58s | 1.7× | 1.6% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 10.97s | 10.58s | 1.0× | 1.9% | **PASS** |
| Writes | 3.30s | 4.20s | 1.3× | 2.1% | **PASS** |
| Autocommit writes | 796.88ms | 2.36s | 3.0× | 6.2% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.69s | 1.66s | 1.0× | 2.2% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.92s | 2.90s | 1.0× | 1.9% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.63s | 2.83s | 1.1× | 1.5% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 2.86s | 2.95s | 1.0× | 1.4% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 248.95ms | 430.00ms | 1.7× | 2.5% | **FAIL** |
| In-memory | Writes | textpk | 8 | 55 | 629.99ms | 1.10s | 1.7× | 1.8% | **FAIL** |
| In-memory | Writes | blobpk | 8 | 55 | 583.57ms | 1.03s | 1.8× | 1.2% | **FAIL** |
| In-memory | Writes | compositepk | 8 | 55 | 598.26ms | 1.02s | 1.7× | 1.4% | **FAIL** |
| File-backed | Reads | int | 15 | 55 | 1.86s | 1.72s | 0.9× | 2.2% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 3.27s | 3.02s | 0.9× | 1.8% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.79s | 2.86s | 1.0× | 1.5% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 3.05s | 2.99s | 1.0× | 1.7% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 713.83ms | 725.05ms | 1.0× | 4.0% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 989.55ms | 1.23s | 1.2× | 3.2% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 816.62ms | 1.13s | 1.4× | 1.6% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 780.80ms | 1.11s | 1.4× | 2.0% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.69s | 1.69s | 1.0× | 2.5% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 3.15s | 3.03s | 1.0× | 1.9% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.81s | 2.92s | 1.0× | 1.6% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 2.73s | 2.96s | 1.1× | 1.5% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 169.16ms | 474.40ms | 2.8× | 3.6% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 210.64ms | 620.46ms | 2.9× | 5.6% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 203.62ms | 602.48ms | 3.0× | 7.0% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 213.46ms | 666.96ms | 3.1× | 9.5% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 16.91ms | 19.43ms | 1.1× | 2.8% | PASS |
| mem_reads | `oltp_range_select` | 7.01ms | 7.16ms | 1.0× | 2.8% | PASS |
| mem_reads | `oltp_sum_range` | 6.33ms | 7.07ms | 1.1× | 1.9% | PASS |
| mem_reads | `oltp_order_range` | 1.74ms | 1.81ms | 1.0× | 1.6% | PASS |
| mem_reads | `oltp_distinct_range` | 2.29ms | 2.37ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_index_scan` | 2.63ms | 3.79ms | 1.4× | 2.2% | PASS |
| mem_reads | `select_random_points` | 9.33ms | 9.87ms | 1.1× | 2.7% | PASS |
| mem_reads | `select_random_ranges` | 2.17ms | 2.64ms | 1.2× | 1.7% | PASS |
| mem_reads | `covering_index_scan` | 2.42ms | 3.04ms | 1.3× | 1.9% | PASS |
| mem_reads | `groupby_scan` | 18.88ms | 19.63ms | 1.0× | 2.2% | PASS |
| mem_reads | `index_join` | 3.46ms | 5.80ms | 1.7× | 3.4% | PASS |
| mem_reads | `index_join_scan` | 2.52ms | 3.86ms | 1.5× | 3.0% | PASS |
| mem_reads | `types_table_scan` | 703.63ms | 708.73ms | 1.0× | 2.2% | PASS |
| mem_reads | `table_scan` | 850.65ms | 802.73ms | 0.9× | 3.1% | PASS |
| mem_reads | `oltp_read_only` | 55.47ms | 60.55ms | 1.1× | 2.1% | PASS |
| mem_writes | `oltp_bulk_insert` | 100.06ms | 154.29ms | 1.5× | 1.7% | PASS |
| mem_writes | `oltp_insert` | 8.55ms | 16.29ms | 1.9× | 2.0% | PASS |
| mem_writes | `oltp_update_index` | 30.77ms | 60.92ms | 2.0× | 2.1% | PASS |
| mem_writes | `oltp_update_non_index` | 20.81ms | 36.45ms | 1.8× | 2.9% | PASS |
| mem_writes | `oltp_delete_insert` | 24.57ms | 44.46ms | 1.8× | 2.2% | PASS |
| mem_writes | `oltp_write_only` | 12.60ms | 30.11ms | 2.4× | 2.8% | FAIL |
| mem_writes | `types_delete_insert` | 15.29ms | 23.99ms | 1.6× | 3.3% | PASS |
| mem_writes | `oltp_read_write` | 36.30ms | 63.49ms | 1.7× | 3.3% | PASS |
| file_reads | `oltp_point_select` | 66.34ms | 30.90ms | 0.5× | 1.5% | PASS |
| file_reads | `oltp_range_select` | 11.67ms | 7.77ms | 0.7× | 2.2% | PASS |
| file_reads | `oltp_sum_range` | 11.16ms | 7.79ms | 0.7× | 2.0% | PASS |
| file_reads | `oltp_order_range` | 2.25ms | 1.87ms | 0.8× | 1.9% | PASS |
| file_reads | `oltp_distinct_range` | 2.73ms | 2.34ms | 0.9× | 2.0% | PASS |
| file_reads | `oltp_index_scan` | 7.86ms | 4.55ms | 0.6× | 4.5% | PASS |
| file_reads | `select_random_points` | 12.92ms | 9.81ms | 0.8× | 3.6% | PASS |
| file_reads | `select_random_ranges` | 7.23ms | 3.87ms | 0.5× | 1.9% | PASS |
| file_reads | `covering_index_scan` | 8.19ms | 4.35ms | 0.5× | 3.9% | PASS |
| file_reads | `groupby_scan` | 18.63ms | 18.93ms | 1.0× | 2.5% | PASS |
| file_reads | `index_join` | 6.78ms | 6.34ms | 0.9× | 5.3% | PASS |
| file_reads | `index_join_scan` | 3.02ms | 3.76ms | 1.2× | 6.1% | PASS |
| file_reads | `types_table_scan` | 690.01ms | 709.35ms | 1.0× | 1.4% | PASS |
| file_reads | `table_scan` | 873.84ms | 825.32ms | 0.9× | 2.3% | PASS |
| file_reads | `oltp_read_only` | 135.06ms | 83.22ms | 0.6× | 2.1% | PASS |
| file_writes | `oltp_bulk_insert` | 140.70ms | 199.24ms | 1.4× | 3.5% | PASS |
| file_writes | `oltp_insert` | 19.83ms | 28.28ms | 1.4× | 1.6% | PASS |
| file_writes | `oltp_update_index` | 121.83ms | 109.91ms | 0.9× | 3.4% | PASS |
| file_writes | `oltp_update_non_index` | 101.32ms | 78.65ms | 0.8× | 5.2% | PASS |
| file_writes | `oltp_delete_insert` | 101.45ms | 96.01ms | 0.9× | 4.4% | PASS |
| file_writes | `oltp_write_only` | 71.76ms | 68.40ms | 1.0× | 7.9% | PASS |
| file_writes | `types_delete_insert` | 60.97ms | 45.88ms | 0.8× | 8.7% | PASS |
| file_writes | `oltp_read_write` | 95.96ms | 98.67ms | 1.0× | 3.6% | PASS |
| ac_reads | `oltp_point_select` | 30.86ms | 31.06ms | 1.0× | 2.5% | PASS |
| ac_reads | `oltp_range_select` | 8.35ms | 8.27ms | 1.0× | 3.1% | PASS |
| ac_reads | `oltp_sum_range` | 7.82ms | 8.12ms | 1.0× | 3.0% | PASS |
| ac_reads | `oltp_order_range` | 2.00ms | 1.95ms | 1.0× | 2.1% | PASS |
| ac_reads | `oltp_distinct_range` | 2.50ms | 2.44ms | 1.0× | 2.0% | PASS |
| ac_reads | `oltp_index_scan` | 4.88ms | 5.34ms | 1.1× | 2.4% | PASS |
| ac_reads | `select_random_points` | 11.08ms | 11.22ms | 1.0× | 3.7% | PASS |
| ac_reads | `select_random_ranges` | 4.15ms | 4.17ms | 1.0× | 1.5% | PASS |
| ac_reads | `covering_index_scan` | 4.97ms | 4.69ms | 0.9× | 2.7% | PASS |
| ac_reads | `groupby_scan` | 18.33ms | 18.72ms | 1.0× | 2.0% | PASS |
| ac_reads | `index_join` | 4.73ms | 5.94ms | 1.3× | 5.0% | PASS |
| ac_reads | `index_join_scan` | 2.57ms | 3.70ms | 1.4× | 3.8% | PASS |
| ac_reads | `types_table_scan` | 673.58ms | 698.29ms | 1.0× | 1.4% | PASS |
| ac_reads | `table_scan` | 821.09ms | 801.21ms | 1.0× | 3.5% | PASS |
| ac_reads | `oltp_read_only` | 88.96ms | 86.45ms | 1.0× | 2.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 19.31ms | 49.02ms | 2.5× | 3.5% | PASS |
| ac_writes | `oltp_insert_ac` | 21.45ms | 57.71ms | 2.7× | 3.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 22.29ms | 65.56ms | 2.9× | 3.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 19.49ms | 53.88ms | 2.8× | 3.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 21.41ms | 60.18ms | 2.8× | 4.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 21.78ms | 61.73ms | 2.8× | 3.3% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.52ms | 62.16ms | 3.2× | 5.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 23.92ms | 64.17ms | 2.7× | 3.1% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 38.18ms | 39.82ms | 1.0× | 2.7% | PASS |
| mem_reads | `oltp_range_select` | 18.65ms | 14.74ms | 0.8× | 1.8% | PASS |
| mem_reads | `oltp_sum_range` | 16.08ms | 14.31ms | 0.9× | 1.7% | PASS |
| mem_reads | `oltp_order_range` | 3.51ms | 3.35ms | 1.0× | 1.6% | PASS |
| mem_reads | `oltp_distinct_range` | 4.48ms | 4.46ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_index_scan` | 4.09ms | 6.51ms | 1.6× | 1.7% | PASS |
| mem_reads | `select_random_points` | 24.53ms | 21.62ms | 0.9× | 3.1% | PASS |
| mem_reads | `select_random_ranges` | 3.62ms | 5.44ms | 1.5× | 1.5% | PASS |
| mem_reads | `covering_index_scan` | 4.19ms | 4.84ms | 1.2× | 2.8% | PASS |
| mem_reads | `groupby_scan` | 35.16ms | 35.43ms | 1.0× | 0.6% | PASS |
| mem_reads | `index_join` | 11.16ms | 9.83ms | 0.9× | 3.1% | PASS |
| mem_reads | `index_join_scan` | 4.08ms | 5.70ms | 1.4× | 3.3% | PASS |
| mem_reads | `types_table_scan` | 1.21s | 1.24s | 1.0× | 1.9% | PASS |
| mem_reads | `table_scan` | 1.39s | 1.34s | 1.0× | 2.4% | PASS |
| mem_reads | `oltp_read_only` | 157.62ms | 147.27ms | 0.9× | 2.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 235.42ms | 387.99ms | 1.6× | 1.1% | PASS |
| mem_writes | `oltp_insert` | 18.08ms | 41.66ms | 2.3× | 1.3% | FAIL |
| mem_writes | `oltp_update_index` | 73.61ms | 164.03ms | 2.2× | 1.9% | PASS |
| mem_writes | `oltp_update_non_index` | 54.26ms | 96.74ms | 1.8× | 1.7% | PASS |
| mem_writes | `oltp_delete_insert` | 59.78ms | 118.09ms | 2.0× | 3.1% | PASS |
| mem_writes | `oltp_write_only` | 30.68ms | 70.51ms | 2.3× | 2.0% | PASS |
| mem_writes | `types_delete_insert` | 42.35ms | 61.71ms | 1.5× | 1.7% | PASS |
| mem_writes | `oltp_read_write` | 115.81ms | 161.56ms | 1.4× | 3.0% | PASS |
| file_reads | `oltp_point_select` | 112.10ms | 59.87ms | 0.5× | 1.2% | PASS |
| file_reads | `oltp_range_select` | 28.59ms | 17.66ms | 0.6× | 2.2% | PASS |
| file_reads | `oltp_sum_range` | 25.30ms | 17.16ms | 0.7× | 2.2% | PASS |
| file_reads | `oltp_order_range` | 4.76ms | 3.87ms | 0.8× | 3.5% | PASS |
| file_reads | `oltp_distinct_range` | 5.79ms | 4.99ms | 0.9× | 2.1% | PASS |
| file_reads | `oltp_index_scan` | 11.83ms | 8.76ms | 0.7× | 1.8% | PASS |
| file_reads | `select_random_points` | 35.53ms | 25.41ms | 0.7× | 2.4% | PASS |
| file_reads | `select_random_ranges` | 10.91ms | 7.50ms | 0.7× | 1.7% | PASS |
| file_reads | `covering_index_scan` | 12.02ms | 7.08ms | 0.6× | 1.2% | PASS |
| file_reads | `groupby_scan` | 36.89ms | 36.32ms | 1.0× | 1.0% | PASS |
| file_reads | `index_join` | 17.17ms | 12.48ms | 0.7× | 3.8% | PASS |
| file_reads | `index_join_scan` | 5.40ms | 6.96ms | 1.3× | 5.5% | PASS |
| file_reads | `types_table_scan` | 1.26s | 1.26s | 1.0× | 1.0% | PASS |
| file_reads | `table_scan` | 1.44s | 1.37s | 1.0× | 0.8% | PASS |
| file_reads | `oltp_read_only` | 269.30ms | 179.27ms | 0.7× | 1.1% | PASS |
| file_writes | `oltp_bulk_insert` | 261.12ms | 403.97ms | 1.5× | 1.0% | PASS |
| file_writes | `oltp_insert` | 27.00ms | 50.10ms | 1.9× | 1.9% | PASS |
| file_writes | `oltp_update_index` | 140.00ms | 185.64ms | 1.3× | 5.4% | PASS |
| file_writes | `oltp_update_non_index` | 105.12ms | 114.41ms | 1.1× | 10.8% | PASS |
| file_writes | `oltp_delete_insert` | 106.96ms | 137.29ms | 1.3× | 2.2% | PASS |
| file_writes | `oltp_write_only` | 90.12ms | 86.72ms | 1.0× | 7.3% | PASS |
| file_writes | `types_delete_insert` | 79.63ms | 72.34ms | 0.9× | 1.8% | PASS |
| file_writes | `oltp_read_write` | 179.59ms | 179.35ms | 1.0× | 4.3% | PASS |
| ac_reads | `oltp_point_select` | 64.13ms | 59.59ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_range_select` | 24.36ms | 18.25ms | 0.7× | 1.9% | PASS |
| ac_reads | `oltp_sum_range` | 20.83ms | 17.48ms | 0.8× | 1.9% | PASS |
| ac_reads | `oltp_order_range` | 4.45ms | 4.03ms | 0.9× | 2.6% | PASS |
| ac_reads | `oltp_distinct_range` | 5.69ms | 5.39ms | 0.9× | 3.0% | PASS |
| ac_reads | `oltp_index_scan` | 7.31ms | 9.12ms | 1.2× | 2.7% | PASS |
| ac_reads | `select_random_points` | 31.64ms | 26.64ms | 0.8× | 3.4% | PASS |
| ac_reads | `select_random_ranges` | 6.43ms | 7.72ms | 1.2× | 1.7% | PASS |
| ac_reads | `covering_index_scan` | 7.48ms | 7.13ms | 1.0× | 1.7% | PASS |
| ac_reads | `groupby_scan` | 36.53ms | 36.64ms | 1.0× | 1.2% | PASS |
| ac_reads | `index_join` | 14.53ms | 12.49ms | 0.9× | 3.1% | PASS |
| ac_reads | `index_join_scan` | 4.91ms | 7.06ms | 1.4× | 4.8% | PASS |
| ac_reads | `types_table_scan` | 1.27s | 1.27s | 1.0× | 1.0% | PASS |
| ac_reads | `table_scan` | 1.45s | 1.37s | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_read_only` | 200.85ms | 180.90ms | 0.9× | 1.2% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 23.64ms | 60.85ms | 2.6× | 5.3% | PASS |
| ac_writes | `oltp_insert_ac` | 26.12ms | 73.60ms | 2.8× | 5.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 28.24ms | 89.57ms | 3.2× | 6.3% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 23.74ms | 72.45ms | 3.1× | 5.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.90ms | 80.56ms | 3.1× | 5.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.41ms | 79.43ms | 3.1× | 3.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 23.52ms | 75.33ms | 3.2× | 8.8% | PASS |
| ac_writes | `oltp_read_write_ac` | 34.07ms | 88.68ms | 2.6× | 5.8% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 34.64ms | 37.92ms | 1.1× | 1.7% | PASS |
| mem_reads | `oltp_range_select` | 16.83ms | 13.90ms | 0.8× | 1.5% | PASS |
| mem_reads | `oltp_sum_range` | 15.12ms | 13.55ms | 0.9× | 1.6% | PASS |
| mem_reads | `oltp_order_range` | 3.36ms | 3.24ms | 1.0× | 0.6% | PASS |
| mem_reads | `oltp_distinct_range` | 4.31ms | 4.38ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.95ms | 6.21ms | 1.6× | 1.5% | PASS |
| mem_reads | `select_random_points` | 21.60ms | 20.79ms | 1.0× | 1.3% | PASS |
| mem_reads | `select_random_ranges` | 3.44ms | 5.30ms | 1.5× | 0.9% | PASS |
| mem_reads | `covering_index_scan` | 4.17ms | 4.65ms | 1.1× | 1.4% | PASS |
| mem_reads | `groupby_scan` | 34.48ms | 35.23ms | 1.0× | 0.9% | PASS |
| mem_reads | `index_join` | 10.26ms | 9.49ms | 0.9× | 2.3% | PASS |
| mem_reads | `index_join_scan` | 3.77ms | 5.36ms | 1.4× | 2.2% | PASS |
| mem_reads | `types_table_scan` | 1.08s | 1.22s | 1.1× | 1.7% | PASS |
| mem_reads | `table_scan` | 1.25s | 1.31s | 1.1× | 1.9% | PASS |
| mem_reads | `oltp_read_only` | 142.11ms | 139.81ms | 1.0× | 1.1% | PASS |
| mem_writes | `oltp_bulk_insert` | 238.20ms | 372.61ms | 1.6× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 18.14ms | 40.00ms | 2.2× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 63.51ms | 145.41ms | 2.3× | 1.2% | PASS |
| mem_writes | `oltp_update_non_index` | 46.62ms | 88.17ms | 1.9× | 1.7% | PASS |
| mem_writes | `oltp_delete_insert` | 52.38ms | 107.47ms | 2.1× | 1.2% | PASS |
| mem_writes | `oltp_write_only` | 27.46ms | 65.58ms | 2.4× | 1.3% | FAIL |
| mem_writes | `types_delete_insert` | 37.77ms | 57.00ms | 1.5× | 0.9% | PASS |
| mem_writes | `oltp_read_write` | 99.50ms | 151.35ms | 1.5× | 1.6% | PASS |
| file_reads | `oltp_point_select` | 106.46ms | 55.98ms | 0.5× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 24.82ms | 16.00ms | 0.6× | 1.3% | PASS |
| file_reads | `oltp_sum_range` | 22.81ms | 15.49ms | 0.7× | 1.9% | PASS |
| file_reads | `oltp_order_range` | 4.40ms | 3.57ms | 0.8× | 2.2% | PASS |
| file_reads | `oltp_distinct_range` | 5.38ms | 4.74ms | 0.9× | 1.8% | PASS |
| file_reads | `oltp_index_scan` | 11.23ms | 8.14ms | 0.7× | 1.6% | PASS |
| file_reads | `select_random_points` | 29.94ms | 23.12ms | 0.8× | 2.2% | PASS |
| file_reads | `select_random_ranges` | 10.39ms | 7.10ms | 0.7× | 1.4% | PASS |
| file_reads | `covering_index_scan` | 11.49ms | 6.63ms | 0.6× | 1.5% | PASS |
| file_reads | `groupby_scan` | 35.93ms | 35.68ms | 1.0× | 1.1% | PASS |
| file_reads | `index_join` | 14.69ms | 11.09ms | 0.8× | 2.1% | PASS |
| file_reads | `index_join_scan` | 4.82ms | 5.81ms | 1.2× | 1.5% | PASS |
| file_reads | `types_table_scan` | 1.06s | 1.20s | 1.1× | 1.1% | PASS |
| file_reads | `table_scan` | 1.20s | 1.30s | 1.1× | 1.2% | PASS |
| file_reads | `oltp_read_only` | 247.59ms | 166.54ms | 0.7× | 1.4% | PASS |
| file_writes | `oltp_bulk_insert` | 257.92ms | 387.64ms | 1.5× | 0.9% | PASS |
| file_writes | `oltp_insert` | 25.48ms | 47.84ms | 1.9× | 1.5% | PASS |
| file_writes | `oltp_update_index` | 99.50ms | 165.35ms | 1.7× | 1.7% | PASS |
| file_writes | `oltp_update_non_index` | 91.30ms | 104.09ms | 1.1× | 11.5% | PASS |
| file_writes | `oltp_delete_insert` | 88.77ms | 122.28ms | 1.4× | 1.2% | PASS |
| file_writes | `oltp_write_only` | 58.15ms | 76.82ms | 1.3× | 1.7% | PASS |
| file_writes | `types_delete_insert` | 63.77ms | 65.17ms | 1.0× | 2.2% | PASS |
| file_writes | `oltp_read_write` | 131.74ms | 159.63ms | 1.2× | 1.2% | PASS |
| ac_reads | `oltp_point_select` | 58.27ms | 55.65ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_range_select` | 20.30ms | 16.04ms | 0.8× | 2.0% | PASS |
| ac_reads | `oltp_sum_range` | 18.15ms | 15.59ms | 0.9× | 1.4% | PASS |
| ac_reads | `oltp_order_range` | 3.92ms | 3.56ms | 0.9× | 2.4% | PASS |
| ac_reads | `oltp_distinct_range` | 4.88ms | 4.71ms | 1.0× | 2.3% | PASS |
| ac_reads | `oltp_index_scan` | 6.70ms | 8.23ms | 1.2× | 1.1% | PASS |
| ac_reads | `select_random_points` | 25.03ms | 23.47ms | 0.9× | 1.7% | PASS |
| ac_reads | `select_random_ranges` | 5.83ms | 7.13ms | 1.2× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 6.85ms | 6.64ms | 1.0× | 2.0% | PASS |
| ac_reads | `groupby_scan` | 35.37ms | 35.55ms | 1.0× | 0.9% | PASS |
| ac_reads | `index_join` | 12.13ms | 10.98ms | 0.9× | 1.8% | PASS |
| ac_reads | `index_join_scan` | 4.37ms | 5.92ms | 1.4× | 1.9% | PASS |
| ac_reads | `types_table_scan` | 1.13s | 1.23s | 1.1× | 1.6% | PASS |
| ac_reads | `table_scan` | 1.30s | 1.33s | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_read_only` | 180.98ms | 169.19ms | 0.9× | 1.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.80ms | 60.81ms | 2.7× | 6.2% | PASS |
| ac_writes | `oltp_insert_ac` | 25.77ms | 74.88ms | 2.9× | 7.8% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.46ms | 84.28ms | 3.2× | 6.3% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.95ms | 69.78ms | 3.0× | 7.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.79ms | 79.83ms | 3.1× | 6.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.71ms | 77.18ms | 3.1× | 6.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.88ms | 71.10ms | 3.1× | 10.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 32.27ms | 84.62ms | 2.6× | 7.8% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 34.88ms | 41.59ms | 1.2× | 1.3% | PASS |
| mem_reads | `oltp_range_select` | 20.68ms | 21.66ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_sum_range` | 18.19ms | 20.87ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_order_range` | 3.64ms | 4.00ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 4.63ms | 5.16ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 4.52ms | 6.20ms | 1.4× | 1.8% | PASS |
| mem_reads | `select_random_points` | 25.95ms | 30.61ms | 1.2× | 1.8% | PASS |
| mem_reads | `select_random_ranges` | 7.58ms | 9.03ms | 1.2× | 1.9% | PASS |
| mem_reads | `covering_index_scan` | 4.20ms | 4.62ms | 1.1× | 2.3% | PASS |
| mem_reads | `groupby_scan` | 37.18ms | 40.70ms | 1.1× | 0.9% | PASS |
| mem_reads | `index_join` | 8.01ms | 10.86ms | 1.4× | 2.4% | PASS |
| mem_reads | `index_join_scan` | 4.25ms | 5.75ms | 1.4× | 2.6% | PASS |
| mem_reads | `types_table_scan` | 1.15s | 1.24s | 1.1× | 1.2% | PASS |
| mem_reads | `table_scan` | 1.38s | 1.33s | 1.0× | 0.7% | PASS |
| mem_reads | `oltp_read_only` | 161.32ms | 178.97ms | 1.1× | 1.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 243.36ms | 361.47ms | 1.5× | 1.2% | PASS |
| mem_writes | `oltp_insert` | 18.64ms | 36.44ms | 2.0× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 68.06ms | 136.77ms | 2.0× | 1.6% | PASS |
| mem_writes | `oltp_update_non_index` | 53.21ms | 91.02ms | 1.7× | 1.5% | PASS |
| mem_writes | `oltp_delete_insert` | 50.34ms | 103.14ms | 2.0× | 1.6% | PASS |
| mem_writes | `oltp_write_only` | 27.57ms | 63.84ms | 2.3× | 1.2% | FAIL |
| mem_writes | `types_delete_insert` | 33.36ms | 57.00ms | 1.7× | 1.6% | PASS |
| mem_writes | `oltp_read_write` | 103.72ms | 168.43ms | 1.6× | 1.3% | PASS |
| file_reads | `oltp_point_select` | 106.15ms | 60.97ms | 0.6× | 1.3% | PASS |
| file_reads | `oltp_range_select` | 29.23ms | 24.12ms | 0.8× | 1.9% | PASS |
| file_reads | `oltp_sum_range` | 26.00ms | 22.89ms | 0.9× | 1.2% | PASS |
| file_reads | `oltp_order_range` | 4.71ms | 4.33ms | 0.9× | 1.6% | PASS |
| file_reads | `oltp_distinct_range` | 5.68ms | 5.50ms | 1.0× | 1.7% | PASS |
| file_reads | `oltp_index_scan` | 12.09ms | 8.24ms | 0.7× | 1.2% | PASS |
| file_reads | `select_random_points` | 35.81ms | 34.41ms | 1.0× | 1.9% | PASS |
| file_reads | `select_random_ranges` | 15.33ms | 11.19ms | 0.7× | 1.2% | PASS |
| file_reads | `covering_index_scan` | 11.70ms | 6.59ms | 0.6× | 2.0% | PASS |
| file_reads | `groupby_scan` | 38.42ms | 41.05ms | 1.1× | 1.0% | PASS |
| file_reads | `index_join` | 12.40ms | 12.39ms | 1.0× | 2.4% | PASS |
| file_reads | `index_join_scan` | 5.15ms | 6.05ms | 1.2× | 2.9% | PASS |
| file_reads | `types_table_scan` | 1.10s | 1.22s | 1.1× | 2.0% | PASS |
| file_reads | `table_scan` | 1.37s | 1.32s | 1.0× | 1.9% | PASS |
| file_reads | `oltp_read_only` | 267.13ms | 207.68ms | 0.8× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 258.24ms | 376.91ms | 1.5× | 1.4% | PASS |
| file_writes | `oltp_insert` | 26.13ms | 43.19ms | 1.7× | 2.8% | PASS |
| file_writes | `oltp_update_index` | 99.53ms | 151.00ms | 1.5× | 1.9% | PASS |
| file_writes | `oltp_update_non_index` | 80.67ms | 105.02ms | 1.3× | 1.9% | PASS |
| file_writes | `oltp_delete_insert` | 79.43ms | 116.28ms | 1.5× | 3.0% | PASS |
| file_writes | `oltp_write_only` | 52.94ms | 74.61ms | 1.4× | 2.0% | PASS |
| file_writes | `types_delete_insert` | 50.88ms | 63.34ms | 1.2× | 1.7% | PASS |
| file_writes | `oltp_read_write` | 132.97ms | 181.00ms | 1.4× | 2.0% | PASS |
| ac_reads | `oltp_point_select` | 58.23ms | 61.45ms | 1.1× | 1.4% | PASS |
| ac_reads | `oltp_range_select` | 23.35ms | 23.72ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_sum_range` | 20.69ms | 23.16ms | 1.1× | 1.1% | PASS |
| ac_reads | `oltp_order_range` | 4.12ms | 4.32ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_distinct_range` | 5.12ms | 5.48ms | 1.1× | 1.5% | PASS |
| ac_reads | `oltp_index_scan` | 7.11ms | 8.31ms | 1.2× | 2.1% | PASS |
| ac_reads | `select_random_points` | 30.04ms | 34.63ms | 1.2× | 1.5% | PASS |
| ac_reads | `select_random_ranges` | 10.33ms | 11.34ms | 1.1× | 1.5% | PASS |
| ac_reads | `covering_index_scan` | 6.95ms | 6.51ms | 0.9× | 2.7% | PASS |
| ac_reads | `groupby_scan` | 37.66ms | 41.23ms | 1.1× | 1.1% | PASS |
| ac_reads | `index_join` | 9.74ms | 12.47ms | 1.3× | 2.3% | PASS |
| ac_reads | `index_join_scan` | 4.51ms | 6.04ms | 1.3× | 1.9% | PASS |
| ac_reads | `types_table_scan` | 1.09s | 1.22s | 1.1× | 1.4% | PASS |
| ac_reads | `table_scan` | 1.23s | 1.30s | 1.1× | 1.6% | PASS |
| ac_reads | `oltp_read_only` | 194.96ms | 209.66ms | 1.1× | 1.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 23.52ms | 65.71ms | 2.8× | 11.9% | PASS |
| ac_writes | `oltp_insert_ac` | 26.57ms | 85.99ms | 3.2× | 7.8% | PASS |
| ac_writes | `oltp_update_index_ac` | 29.46ms | 94.72ms | 3.2× | 9.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 24.80ms | 78.12ms | 3.2× | 11.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 26.05ms | 84.23ms | 3.2× | 9.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 26.21ms | 87.05ms | 3.3× | 9.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 24.14ms | 77.69ms | 3.2× | 9.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 32.71ms | 93.45ms | 2.9× | 8.0% | PASS |

</details>

</details>

## Version-control latency

Wall time: 1m 43s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 67.43ms | 130.00ms | 51.9% | 0.2% | PASS |
| `status_dirty_many_tables` | 70.05ms | 130.00ms | 53.9% | 0.3% | PASS |
| `diff_regular_working_one_table` | 63.52ms | 120.00ms | 52.9% | 0.3% | PASS |
| `diff_regular_working_many_tables` | 73.41ms | 140.00ms | 52.4% | 0.2% | PASS |
| `diff_stat_working_many_tables` | 73.51ms | 140.00ms | 52.5% | 0.2% | PASS |
| `diff_schema_working_many_tables` | 74.04ms | 140.00ms | 52.9% | 0.3% | PASS |
| `branch_list_many_branches` | 15.23ms | 35.00ms | 43.5% | 0.8% | PASS |
| `branch_create_delete` | 22.62ms | 40.00ms | 56.5% | 5.7% | PASS |
| `checkout_branch_clean` | 98.23ms | 150.00ms | 65.5% | 5.9% | PASS |
| `merge_data_no_conflicts` | 28.29ms | 50.00ms | 56.6% | 2.4% | PASS |
| `merge_schema_no_conflicts` | 14.96ms | 35.00ms | 42.7% | 1.0% | PASS |
| `merge_data_conflicts` | 22.53ms | 180.00ms | 12.5% | 0.7% | PASS |
| `merge_data_conflicts_with_resolve` | 22.51ms | 180.00ms | 12.5% | 0.6% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
