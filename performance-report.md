# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-24 18:15 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/51627287720)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.09s | 8.07s | 1.0× | 2.2% | **PASS** |
| Writes | 1.49s | 2.55s | 1.7× | 2.2% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.90s | 8.33s | 0.9× | 2.0% | **PASS** |
| Writes | 3.94s | 4.12s | 1.0× | 3.8% | **FAIL** |
| Autocommit writes | 821.88ms | 2.25s | 2.7× | 4.7% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.84s | 1.80s | 1.0× | 2.0% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.79s | 1.80s | 1.0× | 3.1% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.41s | 2.59s | 1.1× | 1.5% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 2.04s | 1.89s | 0.9× | 2.8% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 280.83ms | 483.83ms | 1.7× | 2.6% | **FAIL** |
| In-memory | Writes | textpk | 8 | 55 | 372.81ms | 645.48ms | 1.7× | 3.5% | **FAIL** |
| In-memory | Writes | blobpk | 8 | 55 | 466.17ms | 804.17ms | 1.7× | 1.0% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 372.69ms | 613.28ms | 1.6× | 2.1% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 1.92s | 1.78s | 0.9× | 1.8% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.00s | 1.88s | 0.9× | 2.0% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.82s | 2.77s | 1.0× | 1.9% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.15s | 1.90s | 0.9× | 2.8% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 744.67ms | 761.62ms | 1.0× | 3.6% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.10s | 1.07s | 1.0× | 4.4% | **FAIL** |
| File-backed | Writes | blobpk | 8 | 55 | 1.20s | 1.34s | 1.1× | 3.9% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 898.85ms | 943.96ms | 1.1× | 3.9% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.67s | 1.68s | 1.0× | 2.4% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 2.05s | 2.00s | 1.0× | 2.0% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.76s | 2.78s | 1.0× | 1.7% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.90s | 1.84s | 1.0× | 3.3% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 172.04ms | 494.99ms | 2.9× | 4.7% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 179.32ms | 474.94ms | 2.6× | 5.3% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 268.77ms | 759.25ms | 2.8× | 4.6% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 201.74ms | 517.91ms | 2.6× | 4.6% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 17.36ms | 19.71ms | 1.1× | 1.7% | PASS |
| mem_reads | `oltp_range_select` | 7.30ms | 7.33ms | 1.0× | 2.3% | PASS |
| mem_reads | `oltp_sum_range` | 6.61ms | 7.21ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_order_range` | 1.78ms | 1.84ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_distinct_range` | 2.18ms | 2.24ms | 1.0× | 2.0% | PASS |
| mem_reads | `oltp_index_scan` | 2.51ms | 3.63ms | 1.4× | 2.9% | PASS |
| mem_reads | `select_random_points` | 8.75ms | 9.34ms | 1.1× | 2.9% | PASS |
| mem_reads | `select_random_ranges` | 2.12ms | 2.56ms | 1.2× | 2.0% | PASS |
| mem_reads | `covering_index_scan` | 2.32ms | 2.78ms | 1.2× | 4.9% | PASS |
| mem_reads | `groupby_scan` | 18.55ms | 19.12ms | 1.0× | 1.8% | PASS |
| mem_reads | `index_join` | 3.70ms | 6.30ms | 1.7× | 4.5% | PASS |
| mem_reads | `index_join_scan` | 2.66ms | 4.15ms | 1.6× | 4.3% | PASS |
| mem_reads | `types_table_scan` | 764.73ms | 774.35ms | 1.0× | 1.1% | PASS |
| mem_reads | `table_scan` | 930.74ms | 866.77ms | 0.9× | 0.9% | PASS |
| mem_reads | `oltp_read_only` | 67.46ms | 69.31ms | 1.0× | 2.5% | PASS |
| mem_writes | `oltp_bulk_insert` | 106.05ms | 165.71ms | 1.6× | 1.2% | PASS |
| mem_writes | `oltp_insert` | 9.37ms | 18.42ms | 2.0× | 1.6% | PASS |
| mem_writes | `oltp_update_index` | 35.52ms | 72.67ms | 2.0× | 2.6% | PASS |
| mem_writes | `oltp_update_non_index` | 24.55ms | 41.46ms | 1.7× | 2.3% | PASS |
| mem_writes | `oltp_delete_insert` | 28.24ms | 51.33ms | 1.8× | 2.8% | PASS |
| mem_writes | `oltp_write_only` | 14.51ms | 33.87ms | 2.3× | 3.5% | FAIL |
| mem_writes | `types_delete_insert` | 16.67ms | 26.41ms | 1.6× | 2.7% | PASS |
| mem_writes | `oltp_read_write` | 45.92ms | 73.96ms | 1.6× | 4.7% | PASS |
| file_reads | `oltp_point_select` | 72.16ms | 33.95ms | 0.5× | 1.3% | PASS |
| file_reads | `oltp_range_select` | 13.12ms | 8.89ms | 0.7× | 2.1% | PASS |
| file_reads | `oltp_sum_range` | 12.12ms | 8.44ms | 0.7× | 2.2% | PASS |
| file_reads | `oltp_order_range` | 2.39ms | 1.98ms | 0.8× | 1.6% | PASS |
| file_reads | `oltp_distinct_range` | 2.87ms | 2.45ms | 0.9× | 1.8% | PASS |
| file_reads | `oltp_index_scan` | 8.42ms | 5.24ms | 0.6× | 2.0% | PASS |
| file_reads | `select_random_points` | 14.97ms | 11.00ms | 0.7× | 3.3% | PASS |
| file_reads | `select_random_ranges` | 7.68ms | 4.04ms | 0.5× | 1.2% | PASS |
| file_reads | `covering_index_scan` | 8.69ms | 4.64ms | 0.5× | 1.8% | PASS |
| file_reads | `groupby_scan` | 19.73ms | 19.80ms | 1.0× | 1.4% | PASS |
| file_reads | `index_join` | 7.41ms | 7.13ms | 1.0× | 3.0% | PASS |
| file_reads | `index_join_scan` | 3.52ms | 4.47ms | 1.3× | 5.1% | PASS |
| file_reads | `types_table_scan` | 730.26ms | 754.54ms | 1.0× | 1.8% | PASS |
| file_reads | `table_scan` | 867.84ms | 819.78ms | 0.9× | 2.6% | PASS |
| file_reads | `oltp_read_only` | 147.39ms | 92.12ms | 0.6× | 1.3% | PASS |
| file_writes | `oltp_bulk_insert` | 141.07ms | 207.64ms | 1.5× | 4.0% | PASS |
| file_writes | `oltp_insert` | 19.71ms | 27.95ms | 1.4× | 0.8% | PASS |
| file_writes | `oltp_update_index` | 121.35ms | 116.16ms | 1.0× | 1.5% | PASS |
| file_writes | `oltp_update_non_index` | 100.98ms | 87.64ms | 0.9× | 0.6% | PASS |
| file_writes | `oltp_delete_insert` | 108.98ms | 98.64ms | 0.9× | 5.7% | PASS |
| file_writes | `oltp_write_only` | 81.20ms | 68.44ms | 0.8× | 3.2% | PASS |
| file_writes | `types_delete_insert` | 60.71ms | 46.91ms | 0.8× | 7.7% | PASS |
| file_writes | `oltp_read_write` | 110.67ms | 108.25ms | 1.0× | 8.1% | PASS |
| ac_reads | `oltp_point_select` | 33.81ms | 32.44ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_range_select` | 8.92ms | 8.27ms | 0.9× | 2.6% | PASS |
| ac_reads | `oltp_sum_range` | 8.25ms | 8.13ms | 1.0× | 2.0% | PASS |
| ac_reads | `oltp_order_range` | 1.90ms | 1.87ms | 1.0× | 2.3% | PASS |
| ac_reads | `oltp_distinct_range` | 2.44ms | 2.37ms | 1.0× | 3.0% | PASS |
| ac_reads | `oltp_index_scan` | 4.74ms | 5.06ms | 1.1× | 4.2% | PASS |
| ac_reads | `select_random_points` | 10.09ms | 10.05ms | 1.0× | 2.7% | PASS |
| ac_reads | `select_random_ranges` | 3.88ms | 3.85ms | 1.0× | 2.4% | PASS |
| ac_reads | `covering_index_scan` | 4.60ms | 4.28ms | 0.9× | 3.0% | PASS |
| ac_reads | `groupby_scan` | 18.29ms | 18.79ms | 1.0× | 2.0% | PASS |
| ac_reads | `index_join` | 5.07ms | 6.47ms | 1.3× | 4.4% | PASS |
| ac_reads | `index_join_scan` | 2.76ms | 3.89ms | 1.4× | 4.4% | PASS |
| ac_reads | `types_table_scan` | 712.54ms | 725.66ms | 1.0× | 2.1% | PASS |
| ac_reads | `table_scan` | 771.26ms | 771.99ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_read_only` | 78.21ms | 78.71ms | 1.0× | 0.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 19.95ms | 50.53ms | 2.5× | 4.3% | PASS |
| ac_writes | `oltp_insert_ac` | 21.34ms | 61.33ms | 2.9× | 4.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 22.56ms | 67.15ms | 3.0× | 4.8% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 19.80ms | 55.00ms | 2.8× | 5.2% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 21.55ms | 63.58ms | 3.0× | 4.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 21.85ms | 64.74ms | 3.0× | 5.1% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.95ms | 64.34ms | 3.2× | 5.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 25.04ms | 68.31ms | 2.7× | 3.9% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.65ms | 23.02ms | 0.9× | 5.2% | PASS |
| mem_reads | `oltp_range_select` | 11.02ms | 8.54ms | 0.8× | 4.9% | PASS |
| mem_reads | `oltp_sum_range` | 11.00ms | 8.87ms | 0.8× | 3.1% | PASS |
| mem_reads | `oltp_order_range` | 2.33ms | 2.04ms | 0.9× | 2.7% | PASS |
| mem_reads | `oltp_distinct_range` | 2.93ms | 2.57ms | 0.9× | 2.7% | PASS |
| mem_reads | `oltp_index_scan` | 2.58ms | 4.26ms | 1.7× | 2.8% | PASS |
| mem_reads | `select_random_points` | 18.66ms | 14.86ms | 0.8× | 2.1% | PASS |
| mem_reads | `select_random_ranges` | 2.49ms | 3.48ms | 1.4× | 1.7% | PASS |
| mem_reads | `covering_index_scan` | 2.34ms | 3.20ms | 1.4× | 3.9% | PASS |
| mem_reads | `groupby_scan` | 22.72ms | 21.09ms | 0.9× | 1.4% | PASS |
| mem_reads | `index_join` | 8.50ms | 6.98ms | 0.8× | 5.5% | PASS |
| mem_reads | `index_join_scan` | 2.99ms | 4.84ms | 1.6× | 4.1% | PASS |
| mem_reads | `types_table_scan` | 716.95ms | 752.98ms | 1.1× | 3.1% | PASS |
| mem_reads | `table_scan` | 866.21ms | 865.80ms | 1.0× | 2.1% | PASS |
| mem_reads | `oltp_read_only` | 95.38ms | 79.74ms | 0.8× | 8.2% | PASS |
| mem_writes | `oltp_bulk_insert` | 138.57ms | 218.74ms | 1.6× | 1.4% | PASS |
| mem_writes | `oltp_insert` | 10.75ms | 25.18ms | 2.3× | 2.4% | FAIL |
| mem_writes | `oltp_update_index` | 46.40ms | 103.95ms | 2.2× | 5.2% | PASS |
| mem_writes | `oltp_update_non_index` | 36.20ms | 59.44ms | 1.6× | 4.6% | PASS |
| mem_writes | `oltp_delete_insert` | 37.69ms | 72.56ms | 1.9× | 4.4% | PASS |
| mem_writes | `oltp_write_only` | 19.32ms | 43.01ms | 2.2× | 3.8% | PASS |
| mem_writes | `types_delete_insert` | 26.04ms | 36.87ms | 1.4× | 3.1% | PASS |
| mem_writes | `oltp_read_write` | 57.84ms | 85.74ms | 1.5× | 2.4% | PASS |
| file_reads | `oltp_point_select` | 77.49ms | 36.09ms | 0.5× | 1.7% | PASS |
| file_reads | `oltp_range_select` | 17.08ms | 10.10ms | 0.6× | 3.1% | PASS |
| file_reads | `oltp_sum_range` | 16.65ms | 10.27ms | 0.6× | 3.4% | PASS |
| file_reads | `oltp_order_range` | 3.12ms | 2.31ms | 0.7× | 2.3% | PASS |
| file_reads | `oltp_distinct_range` | 3.61ms | 2.79ms | 0.8× | 1.9% | PASS |
| file_reads | `oltp_index_scan` | 8.70ms | 5.91ms | 0.7× | 1.6% | PASS |
| file_reads | `select_random_points` | 24.46ms | 16.17ms | 0.7× | 4.4% | PASS |
| file_reads | `select_random_ranges` | 8.05ms | 5.00ms | 0.6× | 2.0% | PASS |
| file_reads | `covering_index_scan` | 8.44ms | 4.75ms | 0.6× | 1.9% | PASS |
| file_reads | `groupby_scan` | 23.55ms | 21.25ms | 0.9× | 1.6% | PASS |
| file_reads | `index_join` | 11.80ms | 7.56ms | 0.6× | 2.6% | PASS |
| file_reads | `index_join_scan` | 3.58ms | 4.54ms | 1.3× | 4.9% | PASS |
| file_reads | `types_table_scan` | 700.71ms | 738.09ms | 1.1× | 1.2% | PASS |
| file_reads | `table_scan` | 929.18ms | 920.70ms | 1.0× | 1.8% | PASS |
| file_reads | `oltp_read_only` | 163.88ms | 95.84ms | 0.6× | 2.9% | PASS |
| file_writes | `oltp_bulk_insert` | 214.45ms | 283.24ms | 1.3× | 3.7% | PASS |
| file_writes | `oltp_insert` | 19.94ms | 48.06ms | 2.4× | 2.1% | FAIL |
| file_writes | `oltp_update_index` | 161.58ms | 179.35ms | 1.1× | 5.3% | PASS |
| file_writes | `oltp_update_non_index` | 134.70ms | 118.53ms | 0.9× | 5.2% | PASS |
| file_writes | `oltp_delete_insert` | 171.88ms | 138.81ms | 0.8× | 3.3% | PASS |
| file_writes | `oltp_write_only` | 114.47ms | 89.10ms | 0.8× | 3.7% | PASS |
| file_writes | `types_delete_insert` | 131.82ms | 74.31ms | 0.6× | 8.2% | PASS |
| file_writes | `oltp_read_write` | 153.94ms | 135.43ms | 0.9× | 6.3% | PASS |
| ac_reads | `oltp_point_select` | 43.74ms | 38.11ms | 0.9× | 2.8% | PASS |
| ac_reads | `oltp_range_select` | 13.68ms | 10.28ms | 0.8× | 2.6% | PASS |
| ac_reads | `oltp_sum_range` | 13.08ms | 10.24ms | 0.8× | 1.8% | PASS |
| ac_reads | `oltp_order_range` | 2.74ms | 2.30ms | 0.8× | 1.6% | PASS |
| ac_reads | `oltp_distinct_range` | 3.26ms | 2.78ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_index_scan` | 4.93ms | 5.81ms | 1.2× | 1.5% | PASS |
| ac_reads | `select_random_points` | 17.41ms | 14.73ms | 0.8× | 3.8% | PASS |
| ac_reads | `select_random_ranges` | 4.20ms | 4.82ms | 1.1× | 2.0% | PASS |
| ac_reads | `covering_index_scan` | 4.55ms | 4.53ms | 1.0× | 2.8% | PASS |
| ac_reads | `groupby_scan` | 22.71ms | 20.80ms | 0.9× | 1.8% | PASS |
| ac_reads | `index_join` | 9.96ms | 7.54ms | 0.8× | 2.4% | PASS |
| ac_reads | `index_join_scan` | 3.20ms | 4.59ms | 1.4× | 3.4% | PASS |
| ac_reads | `types_table_scan` | 798.04ms | 807.09ms | 1.0× | 2.0% | PASS |
| ac_reads | `table_scan` | 982.69ms | 964.10ms | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_read_only` | 130.74ms | 105.58ms | 0.8× | 2.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.82ms | 50.91ms | 2.4× | 4.3% | PASS |
| ac_writes | `oltp_insert_ac` | 22.92ms | 57.77ms | 2.5× | 6.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 23.34ms | 67.00ms | 2.9× | 3.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.19ms | 54.22ms | 2.7× | 5.2% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.16ms | 62.17ms | 2.7× | 5.5% | PASS |
| ac_writes | `oltp_write_only_ac` | 21.69ms | 60.25ms | 2.8× | 5.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.04ms | 56.44ms | 2.7× | 9.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.15ms | 66.19ms | 2.5× | 6.1% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 36.16ms | 33.79ms | 0.9× | 4.3% | PASS |
| mem_reads | `oltp_range_select` | 15.76ms | 13.14ms | 0.8× | 1.8% | PASS |
| mem_reads | `oltp_sum_range` | 14.44ms | 12.34ms | 0.9× | 1.5% | PASS |
| mem_reads | `oltp_order_range` | 3.07ms | 2.99ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 4.02ms | 4.01ms | 1.0× | 0.9% | PASS |
| mem_reads | `oltp_index_scan` | 3.81ms | 5.82ms | 1.5× | 1.5% | PASS |
| mem_reads | `select_random_points` | 24.64ms | 22.22ms | 0.9× | 2.3% | PASS |
| mem_reads | `select_random_ranges` | 2.90ms | 4.59ms | 1.6× | 1.8% | PASS |
| mem_reads | `covering_index_scan` | 3.41ms | 3.83ms | 1.1× | 2.1% | PASS |
| mem_reads | `groupby_scan` | 33.24ms | 33.16ms | 1.0× | 0.8% | PASS |
| mem_reads | `index_join` | 10.25ms | 8.12ms | 0.8× | 1.2% | PASS |
| mem_reads | `index_join_scan` | 3.17ms | 5.09ms | 1.6× | 1.5% | PASS |
| mem_reads | `types_table_scan` | 1.00s | 1.11s | 1.1× | 0.5% | PASS |
| mem_reads | `table_scan` | 1.14s | 1.21s | 1.1× | 0.5% | PASS |
| mem_reads | `oltp_read_only` | 115.20ms | 114.85ms | 1.0× | 0.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 181.45ms | 276.53ms | 1.5× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 14.81ms | 31.46ms | 2.1× | 0.5% | PASS |
| mem_writes | `oltp_update_index` | 54.64ms | 120.94ms | 2.2× | 1.2% | PASS |
| mem_writes | `oltp_update_non_index` | 39.35ms | 71.84ms | 1.8× | 0.8% | PASS |
| mem_writes | `oltp_delete_insert` | 44.31ms | 86.64ms | 2.0× | 1.0% | PASS |
| mem_writes | `oltp_write_only` | 22.98ms | 51.77ms | 2.3× | 1.1% | PASS |
| mem_writes | `types_delete_insert` | 31.34ms | 45.22ms | 1.4× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 77.31ms | 119.77ms | 1.5× | 1.2% | PASS |
| file_reads | `oltp_point_select` | 58.85ms | 36.55ms | 0.6× | 1.2% | PASS |
| file_reads | `oltp_range_select` | 16.72ms | 12.79ms | 0.8× | 1.6% | PASS |
| file_reads | `oltp_sum_range` | 16.07ms | 12.42ms | 0.8× | 2.2% | PASS |
| file_reads | `oltp_order_range` | 3.30ms | 2.98ms | 0.9× | 1.4% | PASS |
| file_reads | `oltp_distinct_range` | 4.21ms | 3.96ms | 0.9× | 1.8% | PASS |
| file_reads | `oltp_index_scan` | 6.94ms | 6.25ms | 0.9× | 3.0% | PASS |
| file_reads | `select_random_points` | 24.90ms | 20.85ms | 0.8× | 1.9% | PASS |
| file_reads | `select_random_ranges` | 6.01ms | 5.40ms | 0.9× | 2.3% | PASS |
| file_reads | `covering_index_scan` | 6.75ms | 4.92ms | 0.7× | 2.0% | PASS |
| file_reads | `groupby_scan` | 34.28ms | 33.61ms | 1.0× | 1.0% | PASS |
| file_reads | `index_join` | 12.77ms | 9.84ms | 0.8× | 3.2% | PASS |
| file_reads | `index_join_scan` | 3.69ms | 5.56ms | 1.5× | 2.1% | PASS |
| file_reads | `types_table_scan` | 1.12s | 1.18s | 1.1× | 1.9% | PASS |
| file_reads | `table_scan` | 1.34s | 1.30s | 1.0× | 0.8% | PASS |
| file_reads | `oltp_read_only` | 172.12ms | 133.41ms | 0.8× | 0.7% | PASS |
| file_writes | `oltp_bulk_insert` | 261.03ms | 365.47ms | 1.4× | 2.9% | PASS |
| file_writes | `oltp_insert` | 29.86ms | 59.57ms | 2.0× | 2.7% | PASS |
| file_writes | `oltp_update_index` | 165.10ms | 213.63ms | 1.3× | 4.5% | PASS |
| file_writes | `oltp_update_non_index` | 144.38ms | 136.84ms | 0.9× | 4.4% | PASS |
| file_writes | `oltp_delete_insert` | 166.06ms | 167.00ms | 1.0× | 2.9% | PASS |
| file_writes | `oltp_write_only` | 121.55ms | 114.95ms | 0.9× | 3.3% | PASS |
| file_writes | `types_delete_insert` | 120.80ms | 93.03ms | 0.8× | 6.1% | PASS |
| file_writes | `oltp_read_write` | 187.39ms | 193.89ms | 1.0× | 5.3% | PASS |
| ac_reads | `oltp_point_select` | 43.26ms | 39.09ms | 0.9× | 1.4% | PASS |
| ac_reads | `oltp_range_select` | 15.69ms | 13.42ms | 0.9× | 1.4% | PASS |
| ac_reads | `oltp_sum_range` | 15.12ms | 13.01ms | 0.9× | 1.8% | PASS |
| ac_reads | `oltp_order_range` | 3.27ms | 3.11ms | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_distinct_range` | 4.16ms | 4.11ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_index_scan` | 5.08ms | 6.34ms | 1.2× | 2.2% | PASS |
| ac_reads | `select_random_points` | 23.87ms | 21.57ms | 0.9× | 2.0% | PASS |
| ac_reads | `select_random_ranges` | 4.11ms | 5.47ms | 1.3× | 1.8% | PASS |
| ac_reads | `covering_index_scan` | 4.71ms | 4.95ms | 1.1× | 1.7% | PASS |
| ac_reads | `groupby_scan` | 34.47ms | 33.90ms | 1.0× | 1.0% | PASS |
| ac_reads | `index_join` | 12.21ms | 9.94ms | 0.8× | 2.5% | PASS |
| ac_reads | `index_join_scan` | 3.61ms | 5.62ms | 1.6× | 1.7% | PASS |
| ac_reads | `types_table_scan` | 1.12s | 1.18s | 1.1× | 1.3% | PASS |
| ac_reads | `table_scan` | 1.33s | 1.30s | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_read_only` | 146.24ms | 135.09ms | 0.9× | 1.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 32.25ms | 81.20ms | 2.5× | 6.1% | PASS |
| ac_writes | `oltp_insert_ac` | 33.67ms | 95.91ms | 2.8× | 3.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 34.54ms | 105.73ms | 3.1× | 4.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 31.56ms | 90.27ms | 2.9× | 5.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 34.85ms | 99.75ms | 2.9× | 3.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 32.60ms | 97.11ms | 3.0× | 4.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 31.42ms | 88.05ms | 2.8× | 7.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 37.89ms | 101.24ms | 2.7× | 4.3% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 22.78ms | 25.12ms | 1.1× | 3.0% | PASS |
| mem_reads | `oltp_range_select` | 12.66ms | 12.20ms | 1.0× | 1.6% | PASS |
| mem_reads | `oltp_sum_range` | 11.54ms | 11.95ms | 1.0× | 2.2% | PASS |
| mem_reads | `oltp_order_range` | 2.35ms | 2.33ms | 1.0× | 1.6% | PASS |
| mem_reads | `oltp_distinct_range` | 2.90ms | 2.90ms | 1.0× | 2.5% | PASS |
| mem_reads | `oltp_index_scan` | 3.28ms | 4.65ms | 1.4× | 2.9% | PASS |
| mem_reads | `select_random_points` | 18.96ms | 20.84ms | 1.1× | 3.5% | PASS |
| mem_reads | `select_random_ranges` | 4.74ms | 5.28ms | 1.1× | 1.7% | PASS |
| mem_reads | `covering_index_scan` | 2.53ms | 3.34ms | 1.3× | 3.6% | PASS |
| mem_reads | `groupby_scan` | 23.16ms | 23.67ms | 1.0× | 1.1% | PASS |
| mem_reads | `index_join` | 5.34ms | 8.61ms | 1.6× | 3.4% | PASS |
| mem_reads | `index_join_scan` | 3.35ms | 5.33ms | 1.6× | 4.2% | PASS |
| mem_reads | `types_table_scan` | 813.96ms | 782.25ms | 1.0× | 2.8% | PASS |
| mem_reads | `table_scan` | 1.02s | 884.16ms | 0.9× | 2.2% | PASS |
| mem_reads | `oltp_read_only` | 90.74ms | 93.17ms | 1.0× | 2.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 143.81ms | 207.81ms | 1.4× | 2.0% | PASS |
| mem_writes | `oltp_insert` | 11.19ms | 22.25ms | 2.0× | 1.7% | PASS |
| mem_writes | `oltp_update_index` | 44.73ms | 88.47ms | 2.0× | 2.7% | PASS |
| mem_writes | `oltp_update_non_index` | 33.36ms | 55.48ms | 1.7× | 2.4% | PASS |
| mem_writes | `oltp_delete_insert` | 31.09ms | 62.59ms | 2.0× | 2.2% | PASS |
| mem_writes | `oltp_write_only` | 17.12ms | 39.10ms | 2.3× | 1.7% | PASS |
| mem_writes | `types_delete_insert` | 21.56ms | 34.70ms | 1.6× | 2.1% | PASS |
| mem_writes | `oltp_read_write` | 69.83ms | 102.88ms | 1.5× | 3.4% | PASS |
| file_reads | `oltp_point_select` | 79.33ms | 40.13ms | 0.5× | 1.9% | PASS |
| file_reads | `oltp_range_select` | 18.57ms | 13.74ms | 0.7× | 1.8% | PASS |
| file_reads | `oltp_sum_range` | 17.55ms | 13.75ms | 0.8× | 1.9% | PASS |
| file_reads | `oltp_order_range` | 3.09ms | 2.60ms | 0.8× | 1.6% | PASS |
| file_reads | `oltp_distinct_range` | 3.63ms | 3.12ms | 0.9× | 2.3% | PASS |
| file_reads | `oltp_index_scan` | 9.29ms | 5.93ms | 0.6× | 2.9% | PASS |
| file_reads | `select_random_points` | 25.27ms | 22.78ms | 0.9× | 4.2% | PASS |
| file_reads | `select_random_ranges` | 10.37ms | 6.81ms | 0.7× | 3.2% | PASS |
| file_reads | `covering_index_scan` | 8.79ms | 4.77ms | 0.5× | 2.8% | PASS |
| file_reads | `groupby_scan` | 24.00ms | 24.00ms | 1.0× | 1.8% | PASS |
| file_reads | `index_join` | 8.74ms | 8.22ms | 0.9× | 5.1% | PASS |
| file_reads | `index_join_scan` | 3.62ms | 4.22ms | 1.2× | 5.0% | PASS |
| file_reads | `types_table_scan` | 776.67ms | 762.28ms | 1.0× | 4.9% | PASS |
| file_reads | `table_scan` | 997.36ms | 875.22ms | 0.9× | 3.6% | PASS |
| file_reads | `oltp_read_only` | 168.45ms | 114.15ms | 0.7× | 2.2% | PASS |
| file_writes | `oltp_bulk_insert` | 189.98ms | 249.91ms | 1.3× | 3.7% | PASS |
| file_writes | `oltp_insert` | 19.37ms | 28.49ms | 1.5× | 2.3% | PASS |
| file_writes | `oltp_update_index` | 147.79ms | 149.53ms | 1.0× | 4.2% | PASS |
| file_writes | `oltp_update_non_index` | 120.72ms | 100.53ms | 0.8× | 5.4% | PASS |
| file_writes | `oltp_delete_insert` | 120.77ms | 109.58ms | 0.9× | 1.4% | PASS |
| file_writes | `oltp_write_only` | 80.78ms | 88.46ms | 1.1× | 1.6% | PASS |
| file_writes | `types_delete_insert` | 79.08ms | 68.95ms | 0.9× | 4.3% | PASS |
| file_writes | `oltp_read_write` | 140.36ms | 148.51ms | 1.1× | 5.4% | PASS |
| ac_reads | `oltp_point_select` | 40.01ms | 38.74ms | 1.0× | 3.3% | PASS |
| ac_reads | `oltp_range_select` | 13.99ms | 13.13ms | 0.9× | 3.4% | PASS |
| ac_reads | `oltp_sum_range` | 13.30ms | 13.21ms | 1.0× | 3.3% | PASS |
| ac_reads | `oltp_order_range` | 2.66ms | 2.53ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_distinct_range` | 3.19ms | 3.06ms | 1.0× | 3.3% | PASS |
| ac_reads | `oltp_index_scan` | 5.67ms | 6.05ms | 1.1× | 2.9% | PASS |
| ac_reads | `select_random_points` | 19.95ms | 21.51ms | 1.1× | 3.9% | PASS |
| ac_reads | `select_random_ranges` | 6.86ms | 6.86ms | 1.0× | 1.9% | PASS |
| ac_reads | `covering_index_scan` | 5.11ms | 4.83ms | 0.9× | 2.1% | PASS |
| ac_reads | `groupby_scan` | 23.56ms | 24.12ms | 1.0× | 1.6% | PASS |
| ac_reads | `index_join` | 6.80ms | 8.35ms | 1.2× | 6.0% | PASS |
| ac_reads | `index_join_scan` | 3.28ms | 4.26ms | 1.3× | 7.1% | PASS |
| ac_reads | `types_table_scan` | 757.92ms | 752.51ms | 1.0× | 4.1% | PASS |
| ac_reads | `table_scan` | 880.24ms | 833.63ms | 0.9× | 4.8% | PASS |
| ac_reads | `oltp_read_only` | 113.38ms | 110.36ms | 1.0× | 2.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.08ms | 52.67ms | 2.4× | 3.7% | PASS |
| ac_writes | `oltp_insert_ac` | 26.15ms | 65.62ms | 2.5× | 3.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.75ms | 72.50ms | 2.6× | 6.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.73ms | 59.22ms | 2.7× | 1.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.77ms | 68.38ms | 2.8× | 4.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.48ms | 67.66ms | 2.7× | 4.5% | PASS |
| ac_writes | `types_delete_insert_ac` | 25.68ms | 58.38ms | 2.3× | 9.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 28.10ms | 73.49ms | 2.6× | 5.4% | PASS |

</details>

</details>

## Version-control latency

Wall time: 1m 30s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 57.52ms | 130.00ms | 44.2% | 2.0% | PASS |
| `status_dirty_many_tables` | 59.22ms | 130.00ms | 45.6% | 1.3% | PASS |
| `diff_regular_working_one_table` | 54.64ms | 120.00ms | 45.5% | 1.3% | PASS |
| `diff_regular_working_many_tables` | 60.95ms | 140.00ms | 43.5% | 0.8% | PASS |
| `diff_stat_working_many_tables` | 61.06ms | 140.00ms | 43.6% | 1.1% | PASS |
| `diff_schema_working_many_tables` | 61.30ms | 140.00ms | 43.8% | 0.9% | PASS |
| `branch_list_many_branches` | 13.54ms | 35.00ms | 38.7% | 1.8% | PASS |
| `branch_create_delete` | 15.52ms | 40.00ms | 38.8% | 2.2% | PASS |
| `checkout_branch_clean` | 85.27ms | 150.00ms | 56.8% | 5.3% | PASS |
| `merge_data_no_conflicts` | 26.21ms | 50.00ms | 52.4% | 2.0% | PASS |
| `merge_schema_no_conflicts` | 13.13ms | 35.00ms | 37.5% | 2.4% | PASS |
| `merge_data_conflicts` | 19.61ms | 180.00ms | 10.9% | 2.1% | PASS |
| `merge_data_conflicts_with_resolve` | 19.96ms | 180.00ms | 11.1% | 1.0% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
