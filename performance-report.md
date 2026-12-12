# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-12 04:16 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/48920798563)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 9.17s | 9.66s | 1.1× | 2.0% | **PASS** |
| Writes | 1.84s | 3.14s | 1.7× | 1.6% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 9.50s | 9.58s | 1.0× | 1.2% | **PASS** |
| Writes | 3.36s | 3.99s | 1.2× | 2.0% | **FAIL** |
| Autocommit writes | 678.90ms | 2.07s | 3.0× | 7.0% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 2.02s | 2.14s | 1.1× | 2.1% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.07s | 1.98s | 1.0× | 2.9% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.55s | 2.82s | 1.1× | 2.3% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 2.53s | 2.73s | 1.1× | 1.1% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 342.51ms | 573.03ms | 1.7× | 1.6% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 376.43ms | 664.08ms | 1.8× | 2.5% | **FAIL** |
| In-memory | Writes | blobpk | 8 | 55 | 607.22ms | 1.06s | 1.7× | 2.3% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 513.91ms | 844.00ms | 1.6× | 1.0% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 2.23s | 2.19s | 1.0× | 1.0% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 1.82s | 1.76s | 1.0× | 1.1% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.78s | 2.87s | 1.0× | 1.7% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.67s | 2.77s | 1.0× | 1.1% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 865.46ms | 890.53ms | 1.0× | 2.8% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.04s | 1.03s | 1.0× | 1.8% | **FAIL** |
| File-backed | Writes | blobpk | 8 | 55 | 823.76ms | 1.14s | 1.4× | 2.1% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 626.18ms | 929.72ms | 1.5× | 1.4% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 2.06s | 2.18s | 1.1× | 1.1% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.67s | 1.72s | 1.0× | 1.3% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.73s | 2.91s | 1.1× | 2.1% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 2.60s | 2.77s | 1.1× | 1.4% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 165.75ms | 539.21ms | 3.3× | 17.3% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 168.80ms | 449.05ms | 2.7× | 4.1% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 203.47ms | 599.74ms | 2.9× | 6.5% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 140.87ms | 477.41ms | 3.4× | 7.1% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 18.94ms | 22.31ms | 1.2× | 2.1% | PASS |
| mem_reads | `oltp_range_select` | 9.05ms | 8.94ms | 1.0× | 2.5% | PASS |
| mem_reads | `oltp_sum_range` | 7.75ms | 8.61ms | 1.1× | 2.5% | PASS |
| mem_reads | `oltp_order_range` | 2.16ms | 2.28ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_distinct_range` | 2.95ms | 3.13ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.09ms | 3.97ms | 1.3× | 2.6% | PASS |
| mem_reads | `select_random_points` | 9.09ms | 9.35ms | 1.0× | 3.2% | PASS |
| mem_reads | `select_random_ranges` | 2.57ms | 3.13ms | 1.2× | 2.0% | PASS |
| mem_reads | `covering_index_scan` | 3.27ms | 3.29ms | 1.0× | 3.4% | PASS |
| mem_reads | `groupby_scan` | 24.58ms | 27.14ms | 1.1× | 0.5% | PASS |
| mem_reads | `index_join` | 4.56ms | 6.21ms | 1.4× | 2.9% | PASS |
| mem_reads | `index_join_scan` | 2.78ms | 3.92ms | 1.4× | 2.9% | PASS |
| mem_reads | `types_table_scan` | 867.43ms | 927.73ms | 1.1× | 1.7% | PASS |
| mem_reads | `table_scan` | 979.25ms | 1.02s | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_read_only` | 82.54ms | 90.56ms | 1.1× | 1.4% | PASS |
| mem_writes | `oltp_bulk_insert` | 134.31ms | 204.80ms | 1.5× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 11.64ms | 21.58ms | 1.9× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 40.95ms | 79.66ms | 1.9× | 1.5% | PASS |
| mem_writes | `oltp_update_non_index` | 29.23ms | 49.36ms | 1.7× | 2.3% | PASS |
| mem_writes | `oltp_delete_insert` | 35.40ms | 60.35ms | 1.7× | 1.4% | PASS |
| mem_writes | `oltp_write_only` | 17.69ms | 39.15ms | 2.2× | 1.6% | PASS |
| mem_writes | `types_delete_insert` | 19.64ms | 30.74ms | 1.6× | 2.2% | PASS |
| mem_writes | `oltp_read_write` | 53.66ms | 87.38ms | 1.6× | 2.8% | PASS |
| file_reads | `oltp_point_select` | 87.15ms | 38.10ms | 0.4× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 16.15ms | 10.58ms | 0.7× | 1.2% | PASS |
| file_reads | `oltp_sum_range` | 14.90ms | 10.41ms | 0.7× | 1.1% | PASS |
| file_reads | `oltp_order_range` | 2.98ms | 2.51ms | 0.8× | 0.9% | PASS |
| file_reads | `oltp_distinct_range` | 3.75ms | 3.33ms | 0.9× | 0.8% | PASS |
| file_reads | `oltp_index_scan` | 10.28ms | 5.94ms | 0.6× | 1.2% | PASS |
| file_reads | `select_random_points` | 15.93ms | 10.74ms | 0.7× | 1.9% | PASS |
| file_reads | `select_random_ranges` | 9.57ms | 4.82ms | 0.5× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 10.58ms | 5.26ms | 0.5× | 1.0% | PASS |
| file_reads | `groupby_scan` | 25.33ms | 27.38ms | 1.1× | 0.7% | PASS |
| file_reads | `index_join` | 8.52ms | 7.62ms | 0.9× | 1.5% | PASS |
| file_reads | `index_join_scan` | 3.56ms | 4.15ms | 1.2× | 1.6% | PASS |
| file_reads | `types_table_scan` | 868.63ms | 931.10ms | 1.1× | 0.8% | PASS |
| file_reads | `table_scan` | 969.09ms | 1.01s | 1.0× | 1.6% | PASS |
| file_reads | `oltp_read_only` | 180.84ms | 113.19ms | 0.6× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 180.13ms | 252.09ms | 1.4× | 3.0% | PASS |
| file_writes | `oltp_insert` | 27.81ms | 32.38ms | 1.2× | 0.7% | PASS |
| file_writes | `oltp_update_index` | 137.34ms | 136.48ms | 1.0× | 1.6% | PASS |
| file_writes | `oltp_update_non_index` | 111.47ms | 96.30ms | 0.9× | 3.0% | PASS |
| file_writes | `oltp_delete_insert` | 118.68ms | 110.52ms | 0.9× | 2.6% | PASS |
| file_writes | `oltp_write_only` | 88.73ms | 78.33ms | 0.9× | 3.8% | PASS |
| file_writes | `types_delete_insert` | 76.53ms | 56.25ms | 0.7× | 7.0% | PASS |
| file_writes | `oltp_read_write` | 124.77ms | 128.16ms | 1.0× | 2.7% | PASS |
| ac_reads | `oltp_point_select` | 39.32ms | 37.89ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 11.32ms | 10.61ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_sum_range` | 10.14ms | 10.40ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_order_range` | 2.54ms | 2.50ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_distinct_range` | 3.27ms | 3.33ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_index_scan` | 5.61ms | 5.93ms | 1.1× | 1.1% | PASS |
| ac_reads | `select_random_points` | 11.21ms | 10.72ms | 1.0× | 1.3% | PASS |
| ac_reads | `select_random_ranges` | 4.85ms | 4.83ms | 1.0× | 0.9% | PASS |
| ac_reads | `covering_index_scan` | 5.81ms | 5.21ms | 0.9× | 1.1% | PASS |
| ac_reads | `groupby_scan` | 24.80ms | 27.35ms | 1.1× | 0.7% | PASS |
| ac_reads | `index_join` | 6.14ms | 7.65ms | 1.2× | 1.3% | PASS |
| ac_reads | `index_join_scan` | 3.15ms | 4.16ms | 1.3× | 2.6% | PASS |
| ac_reads | `types_table_scan` | 852.30ms | 923.58ms | 1.1× | 0.7% | PASS |
| ac_reads | `table_scan` | 972.44ms | 1.01s | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_read_only` | 111.28ms | 112.35ms | 1.0× | 1.1% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.45ms | 66.62ms | 3.0× | 26.9% | PASS |
| ac_writes | `oltp_insert_ac` | 20.82ms | 68.52ms | 3.3× | 28.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 21.74ms | 76.40ms | 3.5× | 15.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 17.95ms | 59.74ms | 3.3× | 11.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 20.13ms | 67.02ms | 3.3× | 14.5% | PASS |
| ac_writes | `oltp_write_only_ac` | 20.20ms | 67.41ms | 3.3× | 19.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 18.16ms | 62.14ms | 3.4× | 26.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 24.31ms | 71.35ms | 2.9× | 7.7% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.94ms | 21.31ms | 1.0× | 4.8% | PASS |
| mem_reads | `oltp_range_select` | 9.58ms | 8.15ms | 0.9× | 4.2% | PASS |
| mem_reads | `oltp_sum_range` | 9.22ms | 8.13ms | 0.9× | 5.2% | PASS |
| mem_reads | `oltp_order_range` | 2.19ms | 1.95ms | 0.9× | 2.9% | PASS |
| mem_reads | `oltp_distinct_range` | 2.72ms | 2.43ms | 0.9× | 2.0% | PASS |
| mem_reads | `oltp_index_scan` | 2.65ms | 4.24ms | 1.6× | 2.7% | PASS |
| mem_reads | `select_random_points` | 15.88ms | 14.07ms | 0.9× | 2.8% | PASS |
| mem_reads | `select_random_ranges` | 2.41ms | 3.40ms | 1.4× | 3.1% | PASS |
| mem_reads | `covering_index_scan` | 2.24ms | 3.00ms | 1.3× | 2.9% | PASS |
| mem_reads | `groupby_scan` | 22.24ms | 20.70ms | 0.9× | 1.5% | PASS |
| mem_reads | `index_join` | 8.30ms | 6.64ms | 0.8× | 4.0% | PASS |
| mem_reads | `index_join_scan` | 3.28ms | 5.49ms | 1.7× | 3.8% | PASS |
| mem_reads | `types_table_scan` | 846.73ms | 836.72ms | 1.0× | 1.0% | PASS |
| mem_reads | `table_scan` | 1.02s | 963.30ms | 0.9× | 1.0% | PASS |
| mem_reads | `oltp_read_only` | 100.32ms | 82.64ms | 0.8× | 3.2% | PASS |
| mem_writes | `oltp_bulk_insert` | 137.54ms | 223.01ms | 1.6× | 1.4% | PASS |
| mem_writes | `oltp_insert` | 10.91ms | 26.25ms | 2.4× | 2.8% | FAIL |
| mem_writes | `oltp_update_index` | 52.24ms | 111.56ms | 2.1× | 1.9% | PASS |
| mem_writes | `oltp_update_non_index` | 39.01ms | 62.83ms | 1.6× | 2.7% | PASS |
| mem_writes | `oltp_delete_insert` | 37.38ms | 74.17ms | 2.0× | 2.2% | PASS |
| mem_writes | `oltp_write_only` | 19.93ms | 45.28ms | 2.3× | 3.1% | PASS |
| mem_writes | `types_delete_insert` | 24.61ms | 35.51ms | 1.4× | 2.8% | PASS |
| mem_writes | `oltp_read_write` | 54.80ms | 85.47ms | 1.6× | 1.3% | PASS |
| file_reads | `oltp_point_select` | 76.54ms | 37.19ms | 0.5× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 15.37ms | 9.51ms | 0.6× | 1.4% | PASS |
| file_reads | `oltp_sum_range` | 14.84ms | 9.35ms | 0.6× | 0.9% | PASS |
| file_reads | `oltp_order_range` | 2.77ms | 2.05ms | 0.7× | 1.0% | PASS |
| file_reads | `oltp_distinct_range` | 3.26ms | 2.52ms | 0.8× | 0.8% | PASS |
| file_reads | `oltp_index_scan` | 7.84ms | 5.07ms | 0.6× | 1.1% | PASS |
| file_reads | `select_random_points` | 19.68ms | 14.10ms | 0.7× | 1.6% | PASS |
| file_reads | `select_random_ranges` | 7.82ms | 4.81ms | 0.6× | 1.2% | PASS |
| file_reads | `covering_index_scan` | 7.82ms | 4.02ms | 0.5× | 1.2% | PASS |
| file_reads | `groupby_scan` | 21.53ms | 19.80ms | 0.9× | 1.4% | PASS |
| file_reads | `index_join` | 10.55ms | 6.25ms | 0.6× | 2.9% | PASS |
| file_reads | `index_join_scan` | 3.53ms | 4.48ms | 1.3× | 1.3% | PASS |
| file_reads | `types_table_scan` | 671.12ms | 706.37ms | 1.1× | 1.1% | PASS |
| file_reads | `table_scan` | 818.17ms | 842.63ms | 1.0× | 0.9% | PASS |
| file_reads | `oltp_read_only` | 143.95ms | 88.59ms | 0.6× | 0.7% | PASS |
| file_writes | `oltp_bulk_insert` | 200.14ms | 268.58ms | 1.3× | 3.2% | PASS |
| file_writes | `oltp_insert` | 19.87ms | 47.81ms | 2.4× | 1.3% | FAIL |
| file_writes | `oltp_update_index` | 151.36ms | 169.86ms | 1.1× | 0.7% | PASS |
| file_writes | `oltp_update_non_index` | 131.00ms | 108.81ms | 0.8× | 1.5% | PASS |
| file_writes | `oltp_delete_insert` | 161.53ms | 128.72ms | 0.8× | 0.8% | PASS |
| file_writes | `oltp_write_only` | 111.20ms | 95.11ms | 0.9× | 3.5% | PASS |
| file_writes | `types_delete_insert` | 124.11ms | 69.02ms | 0.6× | 9.2% | PASS |
| file_writes | `oltp_read_write` | 141.43ms | 138.15ms | 1.0× | 2.1% | PASS |
| ac_reads | `oltp_point_select` | 37.66ms | 35.12ms | 0.9× | 1.5% | PASS |
| ac_reads | `oltp_range_select` | 11.61ms | 9.42ms | 0.8× | 1.4% | PASS |
| ac_reads | `oltp_sum_range` | 11.17ms | 9.29ms | 0.8× | 1.3% | PASS |
| ac_reads | `oltp_order_range` | 2.36ms | 2.06ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_distinct_range` | 2.88ms | 2.54ms | 0.9× | 1.8% | PASS |
| ac_reads | `oltp_index_scan` | 4.18ms | 5.10ms | 1.2× | 1.0% | PASS |
| ac_reads | `select_random_points` | 15.74ms | 14.07ms | 0.9× | 1.5% | PASS |
| ac_reads | `select_random_ranges` | 3.93ms | 4.57ms | 1.2× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 4.02ms | 4.03ms | 1.0× | 1.8% | PASS |
| ac_reads | `groupby_scan` | 20.81ms | 19.73ms | 0.9× | 0.9% | PASS |
| ac_reads | `index_join` | 8.46ms | 6.20ms | 0.7× | 2.1% | PASS |
| ac_reads | `index_join_scan` | 2.87ms | 4.15ms | 1.4× | 1.1% | PASS |
| ac_reads | `types_table_scan` | 682.67ms | 722.71ms | 1.1× | 1.0% | PASS |
| ac_reads | `table_scan` | 767.40ms | 790.90ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_read_only` | 97.25ms | 89.04ms | 0.9× | 1.1% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 19.91ms | 47.62ms | 2.4× | 4.0% | PASS |
| ac_writes | `oltp_insert_ac` | 21.58ms | 57.12ms | 2.6× | 7.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 21.62ms | 62.85ms | 2.9× | 3.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 19.02ms | 52.55ms | 2.8× | 6.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 21.37ms | 58.15ms | 2.7× | 4.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 20.66ms | 56.80ms | 2.7× | 3.5% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.99ms | 52.89ms | 2.6× | 5.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 24.65ms | 61.07ms | 2.5× | 3.3% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 39.59ms | 40.80ms | 1.0× | 2.3% | PASS |
| mem_reads | `oltp_range_select` | 18.41ms | 15.28ms | 0.8× | 1.4% | PASS |
| mem_reads | `oltp_sum_range` | 16.27ms | 14.47ms | 0.9× | 2.0% | PASS |
| mem_reads | `oltp_order_range` | 3.49ms | 3.37ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_distinct_range` | 4.43ms | 4.51ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_index_scan` | 4.09ms | 6.51ms | 1.6× | 2.3% | PASS |
| mem_reads | `select_random_points` | 23.24ms | 21.42ms | 0.9× | 3.6% | PASS |
| mem_reads | `select_random_ranges` | 3.57ms | 5.47ms | 1.5× | 3.4% | PASS |
| mem_reads | `covering_index_scan` | 4.18ms | 4.54ms | 1.1× | 2.4% | PASS |
| mem_reads | `groupby_scan` | 34.74ms | 34.77ms | 1.0× | 1.1% | PASS |
| mem_reads | `index_join` | 10.23ms | 9.18ms | 0.9× | 3.4% | PASS |
| mem_reads | `index_join_scan` | 3.70ms | 5.49ms | 1.5× | 2.5% | PASS |
| mem_reads | `types_table_scan` | 1.04s | 1.19s | 1.1× | 0.8% | PASS |
| mem_reads | `table_scan` | 1.21s | 1.32s | 1.1× | 2.6% | PASS |
| mem_reads | `oltp_read_only` | 140.91ms | 140.98ms | 1.0× | 2.1% | PASS |
| mem_writes | `oltp_bulk_insert` | 239.72ms | 380.48ms | 1.6× | 1.4% | PASS |
| mem_writes | `oltp_insert` | 18.54ms | 41.35ms | 2.2× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 68.63ms | 153.09ms | 2.2× | 1.8% | PASS |
| mem_writes | `oltp_update_non_index` | 51.07ms | 91.58ms | 1.8× | 2.6% | PASS |
| mem_writes | `oltp_delete_insert` | 56.12ms | 112.23ms | 2.0× | 2.5% | PASS |
| mem_writes | `oltp_write_only` | 30.06ms | 68.52ms | 2.3× | 3.4% | PASS |
| mem_writes | `types_delete_insert` | 39.57ms | 59.12ms | 1.5× | 2.2% | PASS |
| mem_writes | `oltp_read_write` | 103.51ms | 156.13ms | 1.5× | 3.4% | PASS |
| file_reads | `oltp_point_select` | 106.62ms | 57.29ms | 0.5× | 1.8% | PASS |
| file_reads | `oltp_range_select` | 24.96ms | 16.34ms | 0.7× | 2.0% | PASS |
| file_reads | `oltp_sum_range` | 22.68ms | 15.75ms | 0.7× | 2.1% | PASS |
| file_reads | `oltp_order_range` | 4.27ms | 3.54ms | 0.8× | 1.6% | PASS |
| file_reads | `oltp_distinct_range` | 5.39ms | 4.76ms | 0.9× | 1.6% | PASS |
| file_reads | `oltp_index_scan` | 11.77ms | 8.68ms | 0.7× | 1.9% | PASS |
| file_reads | `select_random_points` | 34.98ms | 25.73ms | 0.7× | 2.7% | PASS |
| file_reads | `select_random_ranges` | 10.84ms | 7.46ms | 0.7× | 1.3% | PASS |
| file_reads | `covering_index_scan` | 11.98ms | 6.91ms | 0.6× | 1.7% | PASS |
| file_reads | `groupby_scan` | 36.95ms | 35.70ms | 1.0× | 1.0% | PASS |
| file_reads | `index_join` | 14.97ms | 11.09ms | 0.7× | 3.4% | PASS |
| file_reads | `index_join_scan` | 4.89ms | 5.92ms | 1.2× | 2.5% | PASS |
| file_reads | `types_table_scan` | 1.05s | 1.20s | 1.1× | 1.2% | PASS |
| file_reads | `table_scan` | 1.20s | 1.30s | 1.1× | 1.5% | PASS |
| file_reads | `oltp_read_only` | 240.86ms | 168.22ms | 0.7× | 1.4% | PASS |
| file_writes | `oltp_bulk_insert` | 258.60ms | 389.24ms | 1.5× | 1.2% | PASS |
| file_writes | `oltp_insert` | 25.37ms | 48.07ms | 1.9× | 2.1% | PASS |
| file_writes | `oltp_update_index` | 102.29ms | 167.09ms | 1.6× | 2.0% | PASS |
| file_writes | `oltp_update_non_index` | 94.15ms | 105.22ms | 1.1× | 10.8% | PASS |
| file_writes | `oltp_delete_insert` | 89.23ms | 124.78ms | 1.4× | 2.4% | PASS |
| file_writes | `oltp_write_only` | 59.05ms | 78.04ms | 1.3× | 1.8% | PASS |
| file_writes | `types_delete_insert` | 64.79ms | 66.00ms | 1.0× | 2.5% | PASS |
| file_writes | `oltp_read_write` | 130.28ms | 165.26ms | 1.3× | 2.0% | PASS |
| ac_reads | `oltp_point_select` | 58.34ms | 56.89ms | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_range_select` | 19.28ms | 16.45ms | 0.9× | 2.6% | PASS |
| ac_reads | `oltp_sum_range` | 17.24ms | 15.79ms | 0.9× | 2.3% | PASS |
| ac_reads | `oltp_order_range` | 3.64ms | 3.52ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_distinct_range` | 4.69ms | 4.70ms | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_index_scan` | 6.40ms | 8.23ms | 1.3× | 1.8% | PASS |
| ac_reads | `select_random_points` | 24.85ms | 24.16ms | 1.0× | 3.0% | PASS |
| ac_reads | `select_random_ranges` | 5.87ms | 7.25ms | 1.2× | 2.1% | PASS |
| ac_reads | `covering_index_scan` | 6.82ms | 6.71ms | 1.0× | 2.4% | PASS |
| ac_reads | `groupby_scan` | 35.57ms | 35.38ms | 1.0× | 1.1% | PASS |
| ac_reads | `index_join` | 11.97ms | 10.90ms | 0.9× | 2.5% | PASS |
| ac_reads | `index_join_scan` | 4.34ms | 5.94ms | 1.4× | 2.9% | PASS |
| ac_reads | `types_table_scan` | 1.07s | 1.20s | 1.1× | 1.7% | PASS |
| ac_reads | `table_scan` | 1.27s | 1.34s | 1.1× | 0.9% | PASS |
| ac_reads | `oltp_read_only` | 187.45ms | 174.50ms | 0.9× | 2.1% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 23.68ms | 61.04ms | 2.6× | 4.2% | PASS |
| ac_writes | `oltp_insert_ac` | 26.73ms | 75.80ms | 2.8× | 7.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.99ms | 85.99ms | 3.3× | 5.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.80ms | 68.57ms | 3.1× | 5.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.54ms | 77.44ms | 3.0× | 7.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.86ms | 78.34ms | 3.0× | 7.1% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.84ms | 68.68ms | 3.0× | 6.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.03ms | 83.89ms | 2.7× | 6.9% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 29.85ms | 35.01ms | 1.2× | 1.2% | PASS |
| mem_reads | `oltp_range_select` | 16.43ms | 17.94ms | 1.1× | 0.9% | PASS |
| mem_reads | `oltp_sum_range` | 15.68ms | 17.38ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_order_range` | 3.14ms | 3.41ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 3.96ms | 4.32ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.96ms | 5.47ms | 1.4× | 1.2% | PASS |
| mem_reads | `select_random_points` | 23.86ms | 29.18ms | 1.2× | 1.4% | PASS |
| mem_reads | `select_random_ranges` | 6.65ms | 7.91ms | 1.2× | 0.8% | PASS |
| mem_reads | `covering_index_scan` | 3.60ms | 3.92ms | 1.1× | 1.3% | PASS |
| mem_reads | `groupby_scan` | 32.98ms | 35.38ms | 1.1× | 0.6% | PASS |
| mem_reads | `index_join` | 6.86ms | 9.81ms | 1.4× | 1.1% | PASS |
| mem_reads | `index_join_scan` | 3.33ms | 5.07ms | 1.5× | 1.0% | PASS |
| mem_reads | `types_table_scan` | 1.02s | 1.14s | 1.1× | 0.7% | PASS |
| mem_reads | `table_scan` | 1.23s | 1.26s | 1.0× | 0.6% | PASS |
| mem_reads | `oltp_read_only` | 133.28ms | 148.33ms | 1.1× | 0.6% | PASS |
| mem_writes | `oltp_bulk_insert` | 208.44ms | 293.19ms | 1.4× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 16.30ms | 30.44ms | 1.9× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 60.49ms | 119.50ms | 2.0× | 1.3% | PASS |
| mem_writes | `oltp_update_non_index` | 44.52ms | 75.17ms | 1.7× | 1.0% | PASS |
| mem_writes | `oltp_delete_insert` | 43.10ms | 86.87ms | 2.0× | 1.1% | PASS |
| mem_writes | `oltp_write_only` | 23.09ms | 51.95ms | 2.2× | 0.9% | PASS |
| mem_writes | `types_delete_insert` | 27.96ms | 46.58ms | 1.7× | 1.0% | PASS |
| mem_writes | `oltp_read_write` | 90.01ms | 140.30ms | 1.6× | 1.0% | PASS |
| file_reads | `oltp_point_select` | 58.75ms | 43.21ms | 0.7× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 19.74ms | 19.08ms | 1.0× | 1.6% | PASS |
| file_reads | `oltp_sum_range` | 19.07ms | 18.55ms | 1.0× | 1.0% | PASS |
| file_reads | `oltp_order_range` | 3.54ms | 3.64ms | 1.0× | 4.6% | PASS |
| file_reads | `oltp_distinct_range` | 4.43ms | 4.54ms | 1.0× | 2.1% | PASS |
| file_reads | `oltp_index_scan` | 7.13ms | 6.50ms | 0.9× | 1.2% | PASS |
| file_reads | `select_random_points` | 28.06ms | 30.89ms | 1.1× | 1.2% | PASS |
| file_reads | `select_random_ranges` | 10.00ms | 8.95ms | 0.9× | 1.0% | PASS |
| file_reads | `covering_index_scan` | 6.62ms | 4.74ms | 0.7× | 1.1% | PASS |
| file_reads | `groupby_scan` | 33.79ms | 35.77ms | 1.1× | 1.1% | PASS |
| file_reads | `index_join` | 8.91ms | 10.72ms | 1.2× | 2.0% | PASS |
| file_reads | `index_join_scan` | 3.85ms | 5.38ms | 1.4× | 2.1% | PASS |
| file_reads | `types_table_scan` | 1.04s | 1.15s | 1.1× | 0.5% | PASS |
| file_reads | `table_scan` | 1.24s | 1.27s | 1.0× | 0.6% | PASS |
| file_reads | `oltp_read_only` | 176.99ms | 161.98ms | 0.9× | 0.4% | PASS |
| file_writes | `oltp_bulk_insert` | 221.82ms | 306.08ms | 1.4× | 0.9% | PASS |
| file_writes | `oltp_insert` | 21.48ms | 36.49ms | 1.7× | 1.4% | PASS |
| file_writes | `oltp_update_index` | 79.00ms | 133.48ms | 1.7× | 1.4% | PASS |
| file_writes | `oltp_update_non_index` | 61.07ms | 86.36ms | 1.4× | 1.2% | PASS |
| file_writes | `oltp_delete_insert` | 60.38ms | 99.11ms | 1.6× | 1.5% | PASS |
| file_writes | `oltp_write_only` | 37.95ms | 62.92ms | 1.7× | 2.1% | PASS |
| file_writes | `types_delete_insert` | 38.67ms | 53.64ms | 1.4× | 1.4% | PASS |
| file_writes | `oltp_read_write` | 105.79ms | 151.64ms | 1.4× | 1.2% | PASS |
| ac_reads | `oltp_point_select` | 39.70ms | 43.52ms | 1.1× | 1.4% | PASS |
| ac_reads | `oltp_range_select` | 17.71ms | 19.07ms | 1.1× | 1.0% | PASS |
| ac_reads | `oltp_sum_range` | 16.99ms | 18.51ms | 1.1× | 0.9% | PASS |
| ac_reads | `oltp_order_range` | 3.38ms | 3.63ms | 1.1× | 3.7% | PASS |
| ac_reads | `oltp_distinct_range` | 4.21ms | 4.54ms | 1.1× | 2.8% | PASS |
| ac_reads | `oltp_index_scan` | 5.29ms | 6.50ms | 1.2× | 1.3% | PASS |
| ac_reads | `select_random_points` | 25.50ms | 30.79ms | 1.2× | 1.5% | PASS |
| ac_reads | `select_random_ranges` | 7.94ms | 8.91ms | 1.1× | 1.4% | PASS |
| ac_reads | `covering_index_scan` | 4.83ms | 4.77ms | 1.0× | 2.0% | PASS |
| ac_reads | `groupby_scan` | 33.40ms | 35.84ms | 1.1× | 0.9% | PASS |
| ac_reads | `index_join` | 7.92ms | 10.74ms | 1.4× | 1.4% | PASS |
| ac_reads | `index_join_scan` | 3.64ms | 5.34ms | 1.5× | 2.2% | PASS |
| ac_reads | `types_table_scan` | 1.04s | 1.14s | 1.1× | 0.8% | PASS |
| ac_reads | `table_scan` | 1.25s | 1.27s | 1.0× | 0.6% | PASS |
| ac_reads | `oltp_read_only` | 148.77ms | 162.27ms | 1.1× | 0.5% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 15.64ms | 44.84ms | 2.9× | 7.1% | PASS |
| ac_writes | `oltp_insert_ac` | 16.79ms | 59.88ms | 3.6× | 7.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 18.99ms | 70.14ms | 3.7× | 6.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 15.99ms | 54.11ms | 3.4× | 7.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 17.77ms | 62.73ms | 3.5× | 6.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 17.73ms | 62.44ms | 3.5× | 7.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 16.36ms | 54.75ms | 3.3× | 8.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 21.60ms | 68.52ms | 3.2× | 6.3% | PASS |

</details>

</details>

## Version-control latency

Wall time: 1m 21s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 54.56ms | 130.00ms | 42.0% | 0.6% | PASS |
| `status_dirty_many_tables` | 57.13ms | 130.00ms | 43.9% | 0.4% | PASS |
| `diff_regular_working_one_table` | 51.47ms | 120.00ms | 42.9% | 0.6% | PASS |
| `diff_regular_working_many_tables` | 59.48ms | 140.00ms | 42.5% | 0.5% | PASS |
| `diff_stat_working_many_tables` | 59.51ms | 140.00ms | 42.5% | 0.5% | PASS |
| `diff_schema_working_many_tables` | 59.91ms | 140.00ms | 42.8% | 0.6% | PASS |
| `branch_list_many_branches` | 12.72ms | 35.00ms | 36.3% | 1.2% | PASS |
| `branch_create_delete` | 13.95ms | 40.00ms | 34.9% | 1.0% | PASS |
| `checkout_branch_clean` | 36.29ms | 150.00ms | 24.2% | 2.3% | PASS |
| `merge_data_no_conflicts` | 16.06ms | 50.00ms | 32.1% | 1.4% | PASS |
| `merge_schema_no_conflicts` | 12.12ms | 35.00ms | 34.6% | 1.5% | PASS |
| `merge_data_conflicts` | 18.25ms | 180.00ms | 10.1% | 0.8% | PASS |
| `merge_data_conflicts_with_resolve` | 18.06ms | 180.00ms | 10.0% | 0.7% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
