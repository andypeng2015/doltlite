# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-25 18:18 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/51816581854)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 7.82s | 8.26s | 1.1× | 1.8% | **PASS** |
| Writes | 1.55s | 2.67s | 1.7× | 1.6% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.55s | 8.43s | 1.0× | 1.6% | **PASS** |
| Writes | 3.05s | 3.52s | 1.2× | 2.4% | **FAIL** |
| Autocommit writes | 659.25ms | 1.85s | 2.8× | 5.0% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.60s | 1.65s | 1.0× | 2.1% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.63s | 2.82s | 1.1× | 1.7% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.63s | 1.71s | 1.0× | 2.6% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.95s | 2.07s | 1.1× | 1.1% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 256.01ms | 436.67ms | 1.7× | 2.4% | **FAIL** |
| In-memory | Writes | textpk | 8 | 55 | 578.62ms | 1.04s | 1.8× | 1.4% | **FAIL** |
| In-memory | Writes | blobpk | 8 | 55 | 343.90ms | 597.58ms | 1.7× | 1.9% | **FAIL** |
| In-memory | Writes | compositepk | 8 | 55 | 368.76ms | 600.32ms | 1.6× | 0.8% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 1.80s | 1.71s | 1.0× | 2.0% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.91s | 2.89s | 1.0× | 1.4% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 1.80s | 1.75s | 1.0× | 1.6% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.03s | 2.09s | 1.0× | 1.0% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 748.41ms | 740.10ms | 1.0× | 3.0% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 877.59ms | 1.13s | 1.3× | 3.9% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 979.68ms | 991.27ms | 1.0× | 4.7% | **FAIL** |
| File-backed | Writes | compositepk | 8 | 55 | 445.92ms | 661.15ms | 1.5× | 1.4% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.62s | 1.67s | 1.0× | 2.4% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 2.59s | 2.84s | 1.1× | 1.4% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.71s | 1.76s | 1.0× | 2.4% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.98s | 2.08s | 1.1× | 1.4% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 173.40ms | 501.10ms | 2.9× | 3.9% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 186.77ms | 561.50ms | 3.0× | 5.5% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 221.51ms | 498.39ms | 2.2× | 6.9% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 77.57ms | 287.37ms | 3.7× | 5.0% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 16.54ms | 19.22ms | 1.2× | 2.1% | PASS |
| mem_reads | `oltp_range_select` | 6.83ms | 6.94ms | 1.0× | 2.2% | PASS |
| mem_reads | `oltp_sum_range` | 6.06ms | 6.82ms | 1.1× | 2.0% | PASS |
| mem_reads | `oltp_order_range` | 1.69ms | 1.75ms | 1.0× | 2.3% | PASS |
| mem_reads | `oltp_distinct_range` | 2.18ms | 2.24ms | 1.0× | 1.8% | PASS |
| mem_reads | `oltp_index_scan` | 2.48ms | 3.44ms | 1.4× | 2.1% | PASS |
| mem_reads | `select_random_points` | 8.50ms | 9.29ms | 1.1× | 2.9% | PASS |
| mem_reads | `select_random_ranges` | 2.08ms | 2.52ms | 1.2× | 1.8% | PASS |
| mem_reads | `covering_index_scan` | 2.30ms | 2.71ms | 1.2× | 3.2% | PASS |
| mem_reads | `groupby_scan` | 18.19ms | 18.78ms | 1.0× | 1.5% | PASS |
| mem_reads | `index_join` | 3.45ms | 4.65ms | 1.3× | 3.9% | PASS |
| mem_reads | `index_join_scan` | 2.34ms | 3.50ms | 1.5× | 5.7% | PASS |
| mem_reads | `types_table_scan` | 688.34ms | 710.24ms | 1.0× | 1.4% | PASS |
| mem_reads | `table_scan` | 780.72ms | 795.74ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_read_only` | 57.69ms | 62.95ms | 1.1× | 2.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 100.98ms | 154.00ms | 1.5× | 1.6% | PASS |
| mem_writes | `oltp_insert` | 8.57ms | 16.35ms | 1.9× | 1.8% | PASS |
| mem_writes | `oltp_update_index` | 30.65ms | 60.06ms | 2.0× | 2.6% | PASS |
| mem_writes | `oltp_update_non_index` | 21.57ms | 37.67ms | 1.7× | 2.3% | PASS |
| mem_writes | `oltp_delete_insert` | 25.83ms | 45.52ms | 1.8× | 2.5% | PASS |
| mem_writes | `oltp_write_only` | 13.08ms | 30.67ms | 2.3× | 2.7% | FAIL |
| mem_writes | `types_delete_insert` | 15.77ms | 24.65ms | 1.6× | 2.2% | PASS |
| mem_writes | `oltp_read_write` | 39.56ms | 67.75ms | 1.7× | 2.7% | PASS |
| file_reads | `oltp_point_select` | 69.12ms | 32.14ms | 0.5× | 1.7% | PASS |
| file_reads | `oltp_range_select` | 12.26ms | 8.26ms | 0.7× | 2.0% | PASS |
| file_reads | `oltp_sum_range` | 11.75ms | 8.28ms | 0.7× | 1.3% | PASS |
| file_reads | `oltp_order_range` | 2.31ms | 1.93ms | 0.8× | 1.7% | PASS |
| file_reads | `oltp_distinct_range` | 2.73ms | 2.37ms | 0.9× | 1.6% | PASS |
| file_reads | `oltp_index_scan` | 8.02ms | 4.68ms | 0.6× | 5.0% | PASS |
| file_reads | `select_random_points` | 13.15ms | 9.91ms | 0.8× | 2.1% | PASS |
| file_reads | `select_random_ranges` | 7.28ms | 3.83ms | 0.5× | 1.3% | PASS |
| file_reads | `covering_index_scan` | 8.11ms | 4.33ms | 0.5× | 1.6% | PASS |
| file_reads | `groupby_scan` | 18.96ms | 18.98ms | 1.0× | 2.0% | PASS |
| file_reads | `index_join` | 6.87ms | 6.63ms | 1.0× | 3.9% | PASS |
| file_reads | `index_join_scan` | 2.97ms | 3.70ms | 1.2× | 3.7% | PASS |
| file_reads | `types_table_scan` | 690.98ms | 712.12ms | 1.0× | 2.2% | PASS |
| file_reads | `table_scan` | 806.85ms | 807.98ms | 1.0× | 1.6% | PASS |
| file_reads | `oltp_read_only` | 137.76ms | 84.36ms | 0.6× | 2.1% | PASS |
| file_writes | `oltp_bulk_insert` | 145.11ms | 203.09ms | 1.4× | 2.1% | PASS |
| file_writes | `oltp_insert` | 19.75ms | 28.05ms | 1.4× | 1.6% | PASS |
| file_writes | `oltp_update_index` | 121.17ms | 108.78ms | 0.9× | 1.4% | PASS |
| file_writes | `oltp_update_non_index` | 100.82ms | 85.78ms | 0.9× | 2.7% | PASS |
| file_writes | `oltp_delete_insert` | 105.02ms | 94.28ms | 0.9× | 3.6% | PASS |
| file_writes | `oltp_write_only` | 81.15ms | 68.23ms | 0.8× | 3.8% | PASS |
| file_writes | `types_delete_insert` | 60.90ms | 48.46ms | 0.8× | 8.5% | PASS |
| file_writes | `oltp_read_write` | 114.50ms | 103.44ms | 0.9× | 3.4% | PASS |
| ac_reads | `oltp_point_select` | 34.20ms | 32.92ms | 1.0× | 2.4% | PASS |
| ac_reads | `oltp_range_select` | 9.00ms | 8.32ms | 0.9× | 2.4% | PASS |
| ac_reads | `oltp_sum_range` | 7.81ms | 7.99ms | 1.0× | 3.0% | PASS |
| ac_reads | `oltp_order_range` | 1.86ms | 1.87ms | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_distinct_range` | 2.36ms | 2.39ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_index_scan` | 4.49ms | 4.84ms | 1.1× | 3.0% | PASS |
| ac_reads | `select_random_points` | 9.93ms | 10.13ms | 1.0× | 3.7% | PASS |
| ac_reads | `select_random_ranges` | 3.90ms | 3.87ms | 1.0× | 1.5% | PASS |
| ac_reads | `covering_index_scan` | 4.63ms | 4.27ms | 0.9× | 2.3% | PASS |
| ac_reads | `groupby_scan` | 18.62ms | 18.94ms | 1.0× | 1.0% | PASS |
| ac_reads | `index_join` | 5.21ms | 6.86ms | 1.3× | 4.3% | PASS |
| ac_reads | `index_join_scan` | 2.69ms | 3.81ms | 1.4× | 4.6% | PASS |
| ac_reads | `types_table_scan` | 679.27ms | 707.87ms | 1.0× | 1.7% | PASS |
| ac_reads | `table_scan` | 753.05ms | 771.42ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_read_only` | 82.28ms | 81.34ms | 1.0× | 2.5% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.15ms | 50.96ms | 2.5× | 5.4% | PASS |
| ac_writes | `oltp_insert_ac` | 21.30ms | 60.89ms | 2.9× | 4.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 23.77ms | 71.84ms | 3.0× | 3.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.29ms | 56.89ms | 2.8× | 3.2% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 21.36ms | 63.98ms | 3.0× | 2.3% | PASS |
| ac_writes | `oltp_write_only_ac` | 21.68ms | 64.11ms | 3.0× | 4.1% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.25ms | 64.78ms | 3.2× | 4.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 24.60ms | 67.64ms | 2.7× | 3.7% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 36.59ms | 38.80ms | 1.1× | 2.1% | PASS |
| mem_reads | `oltp_range_select` | 17.84ms | 14.56ms | 0.8× | 2.3% | PASS |
| mem_reads | `oltp_sum_range` | 15.62ms | 13.93ms | 0.9× | 1.7% | PASS |
| mem_reads | `oltp_order_range` | 3.39ms | 3.24ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 4.36ms | 4.36ms | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 3.98ms | 6.28ms | 1.6× | 1.2% | PASS |
| mem_reads | `select_random_points` | 23.05ms | 21.43ms | 0.9× | 3.2% | PASS |
| mem_reads | `select_random_ranges` | 3.60ms | 5.40ms | 1.5× | 1.7% | PASS |
| mem_reads | `covering_index_scan` | 4.26ms | 4.96ms | 1.2× | 3.0% | PASS |
| mem_reads | `groupby_scan` | 35.15ms | 35.34ms | 1.0× | 0.7% | PASS |
| mem_reads | `index_join` | 10.95ms | 9.98ms | 0.9× | 2.2% | PASS |
| mem_reads | `index_join_scan` | 3.88ms | 5.66ms | 1.5× | 2.4% | PASS |
| mem_reads | `types_table_scan` | 1.16s | 1.23s | 1.1× | 4.4% | PASS |
| mem_reads | `table_scan` | 1.18s | 1.29s | 1.1× | 0.7% | PASS |
| mem_reads | `oltp_read_only` | 131.99ms | 136.70ms | 1.0× | 1.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 228.50ms | 367.30ms | 1.6× | 1.3% | PASS |
| mem_writes | `oltp_insert` | 17.40ms | 40.16ms | 2.3× | 1.1% | FAIL |
| mem_writes | `oltp_update_index` | 65.82ms | 152.53ms | 2.3× | 1.3% | FAIL |
| mem_writes | `oltp_update_non_index` | 47.24ms | 91.32ms | 1.9× | 2.2% | PASS |
| mem_writes | `oltp_delete_insert` | 51.81ms | 108.06ms | 2.1× | 1.5% | PASS |
| mem_writes | `oltp_write_only` | 27.04ms | 65.59ms | 2.4× | 1.6% | FAIL |
| mem_writes | `types_delete_insert` | 37.24ms | 58.10ms | 1.6× | 1.8% | PASS |
| mem_writes | `oltp_read_write` | 103.58ms | 153.19ms | 1.5× | 1.3% | PASS |
| file_reads | `oltp_point_select` | 106.75ms | 56.16ms | 0.5× | 1.1% | PASS |
| file_reads | `oltp_range_select` | 25.08ms | 16.17ms | 0.6× | 1.2% | PASS |
| file_reads | `oltp_sum_range` | 23.19ms | 15.77ms | 0.7× | 1.8% | PASS |
| file_reads | `oltp_order_range` | 4.28ms | 3.48ms | 0.8× | 1.4% | PASS |
| file_reads | `oltp_distinct_range` | 5.27ms | 4.59ms | 0.9× | 1.4% | PASS |
| file_reads | `oltp_index_scan` | 11.20ms | 8.09ms | 0.7× | 1.4% | PASS |
| file_reads | `select_random_points` | 31.38ms | 23.70ms | 0.8× | 2.8% | PASS |
| file_reads | `select_random_ranges` | 10.42ms | 7.03ms | 0.7× | 1.2% | PASS |
| file_reads | `covering_index_scan` | 11.37ms | 6.57ms | 0.6× | 1.0% | PASS |
| file_reads | `groupby_scan` | 35.74ms | 35.30ms | 1.0× | 1.0% | PASS |
| file_reads | `index_join` | 14.85ms | 10.89ms | 0.7× | 1.8% | PASS |
| file_reads | `index_join_scan` | 4.73ms | 5.81ms | 1.2× | 2.1% | PASS |
| file_reads | `types_table_scan` | 1.10s | 1.21s | 1.1× | 2.3% | PASS |
| file_reads | `table_scan` | 1.29s | 1.32s | 1.0× | 1.8% | PASS |
| file_reads | `oltp_read_only` | 243.76ms | 166.98ms | 0.7× | 1.5% | PASS |
| file_writes | `oltp_bulk_insert` | 251.88ms | 386.25ms | 1.5× | 1.2% | PASS |
| file_writes | `oltp_insert` | 24.76ms | 46.42ms | 1.9× | 0.9% | PASS |
| file_writes | `oltp_update_index` | 112.54ms | 163.83ms | 1.5× | 11.8% | PASS |
| file_writes | `oltp_update_non_index` | 105.12ms | 104.36ms | 1.0× | 8.7% | PASS |
| file_writes | `oltp_delete_insert` | 92.89ms | 121.53ms | 1.3× | 1.2% | PASS |
| file_writes | `oltp_write_only` | 67.46ms | 76.95ms | 1.1× | 9.5% | PASS |
| file_writes | `types_delete_insert` | 69.88ms | 65.30ms | 0.9× | 1.9% | PASS |
| file_writes | `oltp_read_write` | 153.06ms | 161.88ms | 1.1× | 5.8% | PASS |
| ac_reads | `oltp_point_select` | 57.27ms | 55.43ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_range_select` | 18.77ms | 15.96ms | 0.9× | 1.4% | PASS |
| ac_reads | `oltp_sum_range` | 17.15ms | 15.68ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_order_range` | 3.62ms | 3.44ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_distinct_range` | 4.65ms | 4.55ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_index_scan` | 6.33ms | 7.97ms | 1.3× | 1.4% | PASS |
| ac_reads | `select_random_points` | 23.69ms | 22.97ms | 1.0× | 1.4% | PASS |
| ac_reads | `select_random_ranges` | 5.68ms | 6.99ms | 1.2× | 1.4% | PASS |
| ac_reads | `covering_index_scan` | 6.68ms | 6.49ms | 1.0× | 1.6% | PASS |
| ac_reads | `groupby_scan` | 35.05ms | 35.31ms | 1.0× | 0.9% | PASS |
| ac_reads | `index_join` | 11.92ms | 10.42ms | 0.9× | 2.9% | PASS |
| ac_reads | `index_join_scan` | 4.21ms | 5.83ms | 1.4× | 2.4% | PASS |
| ac_reads | `types_table_scan` | 1.05s | 1.19s | 1.1× | 0.6% | PASS |
| ac_reads | `table_scan` | 1.18s | 1.29s | 1.1× | 0.6% | PASS |
| ac_reads | `oltp_read_only` | 167.18ms | 163.80ms | 1.0× | 1.2% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.00ms | 55.87ms | 2.7× | 3.3% | PASS |
| ac_writes | `oltp_insert_ac` | 23.84ms | 67.58ms | 2.8× | 5.4% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.37ms | 81.25ms | 3.3× | 4.0% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.29ms | 66.33ms | 3.3× | 6.2% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.42ms | 73.77ms | 3.1× | 7.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.40ms | 72.78ms | 3.1× | 5.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.76ms | 65.75ms | 3.0× | 8.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 28.68ms | 78.17ms | 2.7× | 2.9% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 23.79ms | 23.21ms | 1.0× | 3.2% | PASS |
| mem_reads | `oltp_range_select` | 9.97ms | 8.38ms | 0.8× | 2.6% | PASS |
| mem_reads | `oltp_sum_range` | 9.62ms | 8.36ms | 0.9× | 1.9% | PASS |
| mem_reads | `oltp_order_range` | 2.14ms | 1.99ms | 0.9× | 2.0% | PASS |
| mem_reads | `oltp_distinct_range` | 2.61ms | 2.46ms | 0.9× | 2.7% | PASS |
| mem_reads | `oltp_index_scan` | 2.59ms | 3.97ms | 1.5× | 2.6% | PASS |
| mem_reads | `select_random_points` | 15.71ms | 13.92ms | 0.9× | 4.5% | PASS |
| mem_reads | `select_random_ranges` | 2.33ms | 3.44ms | 1.5× | 2.8% | PASS |
| mem_reads | `covering_index_scan` | 2.37ms | 3.01ms | 1.3× | 4.2% | PASS |
| mem_reads | `groupby_scan` | 21.96ms | 21.08ms | 1.0× | 1.1% | PASS |
| mem_reads | `index_join` | 8.19ms | 6.08ms | 0.7× | 6.2% | PASS |
| mem_reads | `index_join_scan` | 2.76ms | 4.53ms | 1.6× | 4.6% | PASS |
| mem_reads | `types_table_scan` | 687.35ms | 736.50ms | 1.1× | 1.4% | PASS |
| mem_reads | `table_scan` | 766.82ms | 804.47ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_read_only` | 76.29ms | 72.65ms | 1.0× | 2.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 133.82ms | 205.25ms | 1.5× | 1.9% | PASS |
| mem_writes | `oltp_insert` | 10.42ms | 23.73ms | 2.3× | 1.3% | PASS |
| mem_writes | `oltp_update_index` | 42.35ms | 93.44ms | 2.2× | 1.9% | PASS |
| mem_writes | `oltp_update_non_index` | 32.58ms | 54.80ms | 1.7× | 1.7% | PASS |
| mem_writes | `oltp_delete_insert` | 31.95ms | 64.03ms | 2.0× | 3.2% | PASS |
| mem_writes | `oltp_write_only` | 17.28ms | 39.98ms | 2.3× | 1.9% | FAIL |
| mem_writes | `types_delete_insert` | 23.35ms | 33.85ms | 1.4× | 5.0% | PASS |
| mem_writes | `oltp_read_write` | 52.16ms | 82.51ms | 1.6× | 2.3% | PASS |
| file_reads | `oltp_point_select` | 72.90ms | 35.18ms | 0.5× | 1.6% | PASS |
| file_reads | `oltp_range_select` | 15.16ms | 9.48ms | 0.6× | 1.6% | PASS |
| file_reads | `oltp_sum_range` | 14.85ms | 9.63ms | 0.6× | 1.6% | PASS |
| file_reads | `oltp_order_range` | 2.77ms | 2.15ms | 0.8× | 1.4% | PASS |
| file_reads | `oltp_distinct_range` | 3.29ms | 2.62ms | 0.8× | 1.9% | PASS |
| file_reads | `oltp_index_scan` | 8.19ms | 5.23ms | 0.6× | 2.2% | PASS |
| file_reads | `select_random_points` | 20.12ms | 14.07ms | 0.7× | 2.5% | PASS |
| file_reads | `select_random_ranges` | 7.76ms | 4.87ms | 0.6× | 1.6% | PASS |
| file_reads | `covering_index_scan` | 8.29ms | 4.39ms | 0.5× | 3.5% | PASS |
| file_reads | `groupby_scan` | 22.43ms | 21.10ms | 0.9× | 1.4% | PASS |
| file_reads | `index_join` | 10.78ms | 6.49ms | 0.6× | 3.2% | PASS |
| file_reads | `index_join_scan` | 3.35ms | 4.26ms | 1.3× | 2.7% | PASS |
| file_reads | `types_table_scan` | 685.53ms | 726.85ms | 1.1× | 1.7% | PASS |
| file_reads | `table_scan` | 775.01ms | 810.61ms | 1.0× | 1.4% | PASS |
| file_reads | `oltp_read_only` | 149.54ms | 91.77ms | 0.6× | 1.3% | PASS |
| file_writes | `oltp_bulk_insert` | 200.20ms | 267.56ms | 1.3× | 3.6% | PASS |
| file_writes | `oltp_insert` | 19.16ms | 47.57ms | 2.5× | 2.9% | FAIL |
| file_writes | `oltp_update_index` | 141.16ms | 160.69ms | 1.1× | 5.0% | PASS |
| file_writes | `oltp_update_non_index` | 120.52ms | 108.78ms | 0.9× | 4.4% | PASS |
| file_writes | `oltp_delete_insert` | 141.15ms | 119.90ms | 0.8× | 1.0% | PASS |
| file_writes | `oltp_write_only` | 110.44ms | 88.54ms | 0.8× | 10.8% | PASS |
| file_writes | `types_delete_insert` | 106.19ms | 69.03ms | 0.7× | 8.3% | PASS |
| file_writes | `oltp_read_write` | 140.87ms | 129.19ms | 0.9× | 5.1% | PASS |
| ac_reads | `oltp_point_select` | 37.17ms | 34.55ms | 0.9× | 1.7% | PASS |
| ac_reads | `oltp_range_select` | 11.24ms | 9.63ms | 0.9× | 2.7% | PASS |
| ac_reads | `oltp_sum_range` | 12.15ms | 9.96ms | 0.8× | 3.4% | PASS |
| ac_reads | `oltp_order_range` | 2.53ms | 2.20ms | 0.9× | 2.3% | PASS |
| ac_reads | `oltp_distinct_range` | 2.98ms | 2.63ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_index_scan` | 4.78ms | 5.60ms | 1.2× | 1.8% | PASS |
| ac_reads | `select_random_points` | 15.90ms | 14.26ms | 0.9× | 5.1% | PASS |
| ac_reads | `select_random_ranges` | 3.87ms | 4.71ms | 1.2× | 2.4% | PASS |
| ac_reads | `covering_index_scan` | 4.15ms | 4.23ms | 1.0× | 2.7% | PASS |
| ac_reads | `groupby_scan` | 21.35ms | 20.65ms | 1.0× | 1.4% | PASS |
| ac_reads | `index_join` | 8.27ms | 6.37ms | 0.8× | 3.5% | PASS |
| ac_reads | `index_join_scan` | 2.86ms | 4.24ms | 1.5× | 3.0% | PASS |
| ac_reads | `types_table_scan` | 685.32ms | 724.46ms | 1.1× | 1.9% | PASS |
| ac_reads | `table_scan` | 792.98ms | 825.17ms | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_read_only` | 104.53ms | 93.35ms | 0.9× | 2.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 26.79ms | 50.61ms | 1.9× | 4.9% | PASS |
| ac_writes | `oltp_insert_ac` | 29.25ms | 62.59ms | 2.1× | 7.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 29.70ms | 70.21ms | 2.4× | 5.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 24.84ms | 58.54ms | 2.4× | 6.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 28.45ms | 62.90ms | 2.2× | 8.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 28.24ms | 63.55ms | 2.3× | 4.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.07ms | 59.83ms | 2.7× | 10.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 32.17ms | 70.16ms | 2.2× | 7.8% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.35ms | 25.62ms | 1.2× | 0.6% | PASS |
| mem_reads | `oltp_range_select` | 13.94ms | 14.27ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_sum_range` | 13.43ms | 13.63ms | 1.0× | 0.9% | PASS |
| mem_reads | `oltp_order_range` | 2.67ms | 2.75ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 3.35ms | 3.45ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.23ms | 4.29ms | 1.3× | 1.4% | PASS |
| mem_reads | `select_random_points` | 19.56ms | 23.12ms | 1.2× | 0.7% | PASS |
| mem_reads | `select_random_ranges` | 5.17ms | 6.01ms | 1.2× | 1.1% | PASS |
| mem_reads | `covering_index_scan` | 2.60ms | 2.90ms | 1.1× | 1.4% | PASS |
| mem_reads | `groupby_scan` | 25.53ms | 27.96ms | 1.1× | 0.3% | PASS |
| mem_reads | `index_join` | 5.82ms | 8.00ms | 1.4× | 1.1% | PASS |
| mem_reads | `index_join_scan` | 2.97ms | 4.63ms | 1.6× | 1.4% | PASS |
| mem_reads | `types_table_scan` | 804.93ms | 871.10ms | 1.1× | 0.8% | PASS |
| mem_reads | `table_scan` | 931.05ms | 950.20ms | 1.0× | 0.6% | PASS |
| mem_reads | `oltp_read_only` | 97.72ms | 109.08ms | 1.1× | 0.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 143.82ms | 200.85ms | 1.4× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 12.03ms | 21.47ms | 1.8× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 45.07ms | 86.42ms | 1.9× | 0.7% | PASS |
| mem_writes | `oltp_update_non_index` | 31.85ms | 55.15ms | 1.7× | 1.1% | PASS |
| mem_writes | `oltp_delete_insert` | 33.19ms | 62.98ms | 1.9× | 1.1% | PASS |
| mem_writes | `oltp_write_only` | 18.24ms | 38.65ms | 2.1× | 1.1% | PASS |
| mem_writes | `types_delete_insert` | 20.68ms | 33.64ms | 1.6× | 0.8% | PASS |
| mem_writes | `oltp_read_write` | 63.88ms | 101.16ms | 1.6× | 0.4% | PASS |
| file_reads | `oltp_point_select` | 42.89ms | 30.34ms | 0.7× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 15.84ms | 14.65ms | 0.9× | 0.8% | PASS |
| file_reads | `oltp_sum_range` | 15.18ms | 13.98ms | 0.9× | 0.8% | PASS |
| file_reads | `oltp_order_range` | 2.87ms | 2.78ms | 1.0× | 1.5% | PASS |
| file_reads | `oltp_distinct_range` | 3.55ms | 3.48ms | 1.0× | 1.3% | PASS |
| file_reads | `oltp_index_scan` | 5.41ms | 4.76ms | 0.9× | 1.4% | PASS |
| file_reads | `select_random_points` | 21.36ms | 23.03ms | 1.1× | 1.1% | PASS |
| file_reads | `select_random_ranges` | 7.37ms | 6.49ms | 0.9× | 1.0% | PASS |
| file_reads | `covering_index_scan` | 4.83ms | 3.43ms | 0.7× | 1.9% | PASS |
| file_reads | `groupby_scan` | 25.87ms | 28.10ms | 1.1× | 0.6% | PASS |
| file_reads | `index_join` | 7.04ms | 8.16ms | 1.2× | 0.9% | PASS |
| file_reads | `index_join_scan` | 3.22ms | 4.64ms | 1.4× | 1.7% | PASS |
| file_reads | `types_table_scan` | 811.36ms | 872.51ms | 1.1× | 1.0% | PASS |
| file_reads | `table_scan` | 937.98ms | 954.79ms | 1.0× | 2.3% | PASS |
| file_reads | `oltp_read_only` | 127.90ms | 116.51ms | 0.9× | 0.8% | PASS |
| file_writes | `oltp_bulk_insert` | 153.00ms | 212.21ms | 1.4× | 0.7% | PASS |
| file_writes | `oltp_insert` | 15.22ms | 26.21ms | 1.7× | 1.2% | PASS |
| file_writes | `oltp_update_index` | 57.47ms | 95.59ms | 1.7× | 1.5% | PASS |
| file_writes | `oltp_update_non_index` | 43.35ms | 63.74ms | 1.5× | 1.4% | PASS |
| file_writes | `oltp_delete_insert` | 45.85ms | 73.32ms | 1.6× | 1.8% | PASS |
| file_writes | `oltp_write_only` | 28.41ms | 45.70ms | 1.6× | 1.5% | PASS |
| file_writes | `types_delete_insert` | 28.44ms | 37.87ms | 1.3× | 1.6% | PASS |
| file_writes | `oltp_read_write` | 74.17ms | 106.51ms | 1.4× | 0.9% | PASS |
| ac_reads | `oltp_point_select` | 27.94ms | 29.89ms | 1.1× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 14.59ms | 14.73ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_sum_range` | 13.92ms | 14.04ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_order_range` | 2.71ms | 2.80ms | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_distinct_range` | 3.37ms | 3.46ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_index_scan` | 3.92ms | 4.64ms | 1.2× | 1.7% | PASS |
| ac_reads | `select_random_points` | 19.70ms | 22.92ms | 1.2× | 1.2% | PASS |
| ac_reads | `select_random_ranges` | 5.80ms | 6.33ms | 1.1× | 1.4% | PASS |
| ac_reads | `covering_index_scan` | 3.33ms | 3.27ms | 1.0× | 1.2% | PASS |
| ac_reads | `groupby_scan` | 25.51ms | 27.96ms | 1.1× | 0.4% | PASS |
| ac_reads | `index_join` | 6.27ms | 7.92ms | 1.3× | 0.9% | PASS |
| ac_reads | `index_join_scan` | 3.11ms | 4.55ms | 1.5× | 2.3% | PASS |
| ac_reads | `types_table_scan` | 804.99ms | 866.34ms | 1.1× | 0.7% | PASS |
| ac_reads | `table_scan` | 933.79ms | 952.27ms | 1.0× | 2.0% | PASS |
| ac_reads | `oltp_read_only` | 108.67ms | 116.29ms | 1.1× | 1.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.59ms | 26.65ms | 3.1× | 5.3% | PASS |
| ac_writes | `oltp_insert_ac` | 9.81ms | 37.89ms | 3.9× | 6.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.30ms | 42.09ms | 4.1× | 4.8% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.77ms | 31.73ms | 3.6× | 5.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.42ms | 37.73ms | 4.0× | 4.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.51ms | 37.25ms | 3.9× | 4.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.40ms | 32.13ms | 3.8× | 6.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 12.77ms | 41.90ms | 3.3× | 3.6% | PASS |

</details>

</details>

## Version-control latency

Wall time: 2m 4s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 91.16ms | 130.00ms | 70.1% | 0.3% | PASS |
| `status_dirty_many_tables` | 95.25ms | 130.00ms | 73.3% | 0.5% | PASS |
| `diff_regular_working_one_table` | 87.05ms | 120.00ms | 72.5% | 0.4% | PASS |
| `diff_regular_working_many_tables` | 100.75ms | 140.00ms | 72.0% | 0.3% | PASS |
| `diff_stat_working_many_tables` | 100.43ms | 140.00ms | 71.7% | 0.5% | PASS |
| `diff_schema_working_many_tables` | 101.43ms | 140.00ms | 72.5% | 0.4% | PASS |
| `branch_list_many_branches` | 20.26ms | 35.00ms | 57.9% | 1.6% | PASS |
| `branch_create_delete` | 22.27ms | 40.00ms | 55.7% | 1.5% | PASS |
| `checkout_branch_clean` | 57.85ms | 150.00ms | 38.6% | 1.0% | PASS |
| `merge_data_no_conflicts` | 26.21ms | 50.00ms | 52.4% | 1.3% | PASS |
| `merge_schema_no_conflicts` | 18.95ms | 35.00ms | 54.1% | 1.5% | PASS |
| `merge_data_conflicts` | 29.51ms | 180.00ms | 16.4% | 1.4% | PASS |
| `merge_data_conflicts_with_resolve` | 29.65ms | 180.00ms | 16.5% | 1.1% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
