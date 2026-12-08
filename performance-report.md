# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-08 23:05 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/48165901432)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 9.07s | 9.24s | 1.0× | 2.1% | **PASS** |
| Writes | 1.81s | 3.05s | 1.7× | 1.7% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 10.30s | 9.62s | 0.9× | 1.6% | **PASS** |
| Writes | 3.91s | 4.35s | 1.1× | 3.7% | **FAIL** |
| Autocommit writes | 708.89ms | 2.15s | 3.0× | 9.4% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 2.18s | 2.18s | 1.0× | 2.1% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.85s | 1.84s | 1.0× | 3.1% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.67s | 2.85s | 1.1× | 1.7% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 2.36s | 2.36s | 1.0× | 1.7% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 361.89ms | 597.82ms | 1.7× | 1.6% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 382.29ms | 649.00ms | 1.7× | 2.7% | **FAIL** |
| In-memory | Writes | blobpk | 8 | 55 | 601.92ms | 1.05s | 1.7× | 1.7% | **FAIL** |
| In-memory | Writes | compositepk | 8 | 55 | 458.98ms | 750.84ms | 1.6× | 1.4% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 2.35s | 2.23s | 1.0× | 1.6% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.22s | 1.99s | 0.9× | 2.5% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 3.00s | 2.94s | 1.0× | 1.7% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.74s | 2.46s | 0.9× | 1.1% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 865.44ms | 896.51ms | 1.0× | 3.8% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.15s | 1.15s | 1.0× | 5.3% | **FAIL** |
| File-backed | Writes | blobpk | 8 | 55 | 834.95ms | 1.15s | 1.4× | 2.1% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.06s | 1.15s | 1.1× | 3.4% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 2.09s | 2.19s | 1.0× | 1.1% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.83s | 1.86s | 1.0× | 2.9% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.73s | 2.90s | 1.1× | 2.0% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 2.57s | 2.45s | 1.0× | 1.0% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 155.43ms | 508.77ms | 3.3× | 15.2% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 193.38ms | 525.67ms | 2.7× | 7.1% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 199.70ms | 602.48ms | 3.0× | 7.6% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 160.38ms | 514.71ms | 3.2× | 13.7% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.78ms | 22.66ms | 1.1× | 2.6% | PASS |
| mem_reads | `oltp_range_select` | 9.66ms | 8.96ms | 0.9× | 2.1% | PASS |
| mem_reads | `oltp_sum_range` | 8.20ms | 8.68ms | 1.1× | 2.4% | PASS |
| mem_reads | `oltp_order_range` | 2.22ms | 2.30ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 3.02ms | 3.18ms | 1.1× | 0.9% | PASS |
| mem_reads | `oltp_index_scan` | 3.23ms | 4.13ms | 1.3× | 2.3% | PASS |
| mem_reads | `select_random_points` | 9.77ms | 9.40ms | 1.0× | 3.0% | PASS |
| mem_reads | `select_random_ranges` | 2.74ms | 3.21ms | 1.2× | 1.3% | PASS |
| mem_reads | `covering_index_scan` | 3.29ms | 3.41ms | 1.0× | 2.8% | PASS |
| mem_reads | `groupby_scan` | 24.98ms | 27.37ms | 1.1× | 0.7% | PASS |
| mem_reads | `index_join` | 4.66ms | 6.31ms | 1.4× | 3.5% | PASS |
| mem_reads | `index_join_scan` | 2.85ms | 4.13ms | 1.4× | 3.8% | PASS |
| mem_reads | `types_table_scan` | 861.04ms | 930.27ms | 1.1× | 1.5% | PASS |
| mem_reads | `table_scan` | 1.13s | 1.05s | 0.9× | 0.6% | PASS |
| mem_reads | `oltp_read_only` | 94.05ms | 96.67ms | 1.0× | 1.4% | PASS |
| mem_writes | `oltp_bulk_insert` | 135.40ms | 212.19ms | 1.6× | 1.3% | PASS |
| mem_writes | `oltp_insert` | 11.97ms | 22.44ms | 1.9× | 1.1% | PASS |
| mem_writes | `oltp_update_index` | 44.30ms | 85.24ms | 1.9× | 2.1% | PASS |
| mem_writes | `oltp_update_non_index` | 31.65ms | 51.29ms | 1.6× | 1.6% | PASS |
| mem_writes | `oltp_delete_insert` | 38.52ms | 63.36ms | 1.6× | 1.7% | PASS |
| mem_writes | `oltp_write_only` | 19.28ms | 40.68ms | 2.1× | 1.8% | PASS |
| mem_writes | `types_delete_insert` | 21.11ms | 31.55ms | 1.5× | 1.4% | PASS |
| mem_writes | `oltp_read_write` | 59.67ms | 91.06ms | 1.5× | 2.3% | PASS |
| file_reads | `oltp_point_select` | 88.89ms | 39.06ms | 0.4× | 1.9% | PASS |
| file_reads | `oltp_range_select` | 16.93ms | 10.84ms | 0.6× | 1.9% | PASS |
| file_reads | `oltp_sum_range` | 15.64ms | 10.70ms | 0.7× | 2.0% | PASS |
| file_reads | `oltp_order_range` | 3.09ms | 2.54ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_distinct_range` | 3.84ms | 3.40ms | 0.9× | 0.8% | PASS |
| file_reads | `oltp_index_scan` | 10.44ms | 6.17ms | 0.6× | 0.8% | PASS |
| file_reads | `select_random_points` | 16.64ms | 11.31ms | 0.7× | 1.6% | PASS |
| file_reads | `select_random_ranges` | 9.80ms | 5.03ms | 0.5× | 1.0% | PASS |
| file_reads | `covering_index_scan` | 10.75ms | 5.42ms | 0.5× | 1.4% | PASS |
| file_reads | `groupby_scan` | 25.63ms | 27.47ms | 1.1× | 0.9% | PASS |
| file_reads | `index_join` | 8.65ms | 7.85ms | 0.9× | 2.0% | PASS |
| file_reads | `index_join_scan` | 3.72ms | 4.31ms | 1.2× | 2.9% | PASS |
| file_reads | `types_table_scan` | 885.33ms | 942.98ms | 1.1× | 1.6% | PASS |
| file_reads | `table_scan` | 1.06s | 1.04s | 1.0× | 3.6% | PASS |
| file_reads | `oltp_read_only` | 184.15ms | 114.24ms | 0.6× | 2.7% | PASS |
| file_writes | `oltp_bulk_insert` | 180.10ms | 254.81ms | 1.4× | 1.6% | PASS |
| file_writes | `oltp_insert` | 27.79ms | 34.14ms | 1.2× | 5.0% | PASS |
| file_writes | `oltp_update_index` | 139.26ms | 136.55ms | 1.0× | 3.4% | PASS |
| file_writes | `oltp_update_non_index` | 110.80ms | 95.30ms | 0.9× | 2.5% | PASS |
| file_writes | `oltp_delete_insert` | 117.20ms | 110.92ms | 0.9× | 4.1% | PASS |
| file_writes | `oltp_write_only` | 89.55ms | 78.66ms | 0.9× | 5.4% | PASS |
| file_writes | `types_delete_insert` | 75.18ms | 57.93ms | 0.8× | 4.9% | PASS |
| file_writes | `oltp_read_write` | 125.55ms | 128.19ms | 1.0× | 3.4% | PASS |
| ac_reads | `oltp_point_select` | 40.13ms | 38.51ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_range_select` | 11.45ms | 10.66ms | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_sum_range` | 10.44ms | 10.45ms | 1.0× | 2.5% | PASS |
| ac_reads | `oltp_order_range` | 2.62ms | 2.54ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_distinct_range` | 3.36ms | 3.40ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_index_scan` | 5.69ms | 6.04ms | 1.1× | 1.4% | PASS |
| ac_reads | `select_random_points` | 11.43ms | 11.01ms | 1.0× | 1.9% | PASS |
| ac_reads | `select_random_ranges` | 5.09ms | 4.95ms | 1.0× | 1.1% | PASS |
| ac_reads | `covering_index_scan` | 5.91ms | 5.38ms | 0.9× | 1.0% | PASS |
| ac_reads | `groupby_scan` | 25.21ms | 27.52ms | 1.1× | 0.8% | PASS |
| ac_reads | `index_join` | 6.30ms | 7.86ms | 1.2× | 1.6% | PASS |
| ac_reads | `index_join_scan` | 3.25ms | 4.36ms | 1.3× | 2.7% | PASS |
| ac_reads | `types_table_scan` | 872.05ms | 931.15ms | 1.1× | 1.1% | PASS |
| ac_reads | `table_scan` | 977.24ms | 1.01s | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_read_only` | 110.23ms | 112.85ms | 1.0× | 0.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 16.61ms | 46.57ms | 2.8× | 15.3% | PASS |
| ac_writes | `oltp_insert_ac` | 20.69ms | 67.19ms | 3.2× | 21.6% | PASS |
| ac_writes | `oltp_update_index_ac` | 20.70ms | 77.57ms | 3.7× | 14.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 17.79ms | 57.95ms | 3.3× | 18.0% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 19.25ms | 68.85ms | 3.6× | 15.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 20.11ms | 65.19ms | 3.2× | 14.9% | PASS |
| ac_writes | `types_delete_insert_ac` | 17.74ms | 59.21ms | 3.3× | 25.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 22.54ms | 66.24ms | 2.9× | 9.8% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.53ms | 23.04ms | 0.9× | 2.8% | PASS |
| mem_reads | `oltp_range_select` | 11.37ms | 8.84ms | 0.8× | 3.3% | PASS |
| mem_reads | `oltp_sum_range` | 10.81ms | 8.91ms | 0.8× | 4.1% | PASS |
| mem_reads | `oltp_order_range` | 2.28ms | 1.99ms | 0.9× | 3.5% | PASS |
| mem_reads | `oltp_distinct_range` | 2.91ms | 2.54ms | 0.9× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 2.66ms | 4.28ms | 1.6× | 3.1% | PASS |
| mem_reads | `select_random_points` | 16.20ms | 13.75ms | 0.8× | 5.7% | PASS |
| mem_reads | `select_random_ranges` | 2.43ms | 3.44ms | 1.4× | 2.8% | PASS |
| mem_reads | `covering_index_scan` | 2.33ms | 2.88ms | 1.2× | 2.4% | PASS |
| mem_reads | `groupby_scan` | 22.45ms | 21.12ms | 0.9× | 1.7% | PASS |
| mem_reads | `index_join` | 7.99ms | 5.41ms | 0.7× | 3.0% | PASS |
| mem_reads | `index_join_scan` | 3.17ms | 5.02ms | 1.6× | 5.1% | PASS |
| mem_reads | `types_table_scan` | 755.29ms | 781.16ms | 1.0× | 3.0% | PASS |
| mem_reads | `table_scan` | 896.35ms | 884.11ms | 1.0× | 4.0% | PASS |
| mem_reads | `oltp_read_only` | 90.14ms | 76.93ms | 0.9× | 4.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 138.48ms | 215.25ms | 1.6× | 1.7% | PASS |
| mem_writes | `oltp_insert` | 10.39ms | 24.14ms | 2.3× | 1.6% | FAIL |
| mem_writes | `oltp_update_index` | 45.12ms | 99.20ms | 2.2× | 2.9% | PASS |
| mem_writes | `oltp_update_non_index` | 36.97ms | 60.89ms | 1.6× | 3.3% | PASS |
| mem_writes | `oltp_delete_insert` | 37.66ms | 73.90ms | 2.0× | 2.6% | PASS |
| mem_writes | `oltp_write_only` | 20.01ms | 44.57ms | 2.2× | 2.7% | PASS |
| mem_writes | `types_delete_insert` | 27.82ms | 38.44ms | 1.4× | 2.7% | PASS |
| mem_writes | `oltp_read_write` | 65.84ms | 92.63ms | 1.4× | 2.8% | PASS |
| file_reads | `oltp_point_select` | 80.67ms | 38.02ms | 0.5× | 2.1% | PASS |
| file_reads | `oltp_range_select` | 17.87ms | 10.79ms | 0.6× | 4.0% | PASS |
| file_reads | `oltp_sum_range` | 17.30ms | 10.64ms | 0.6× | 2.5% | PASS |
| file_reads | `oltp_order_range` | 3.19ms | 2.37ms | 0.7× | 2.9% | PASS |
| file_reads | `oltp_distinct_range` | 3.66ms | 2.80ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_index_scan` | 8.68ms | 5.92ms | 0.7× | 1.5% | PASS |
| file_reads | `select_random_points` | 23.75ms | 16.40ms | 0.7× | 4.6% | PASS |
| file_reads | `select_random_ranges` | 8.17ms | 5.10ms | 0.6× | 1.4% | PASS |
| file_reads | `covering_index_scan` | 8.56ms | 4.84ms | 0.6× | 3.3% | PASS |
| file_reads | `groupby_scan` | 23.08ms | 21.28ms | 0.9× | 2.1% | PASS |
| file_reads | `index_join` | 11.34ms | 7.04ms | 0.6× | 6.8% | PASS |
| file_reads | `index_join_scan` | 3.53ms | 4.63ms | 1.3× | 3.4% | PASS |
| file_reads | `types_table_scan` | 836.64ms | 826.34ms | 1.0× | 2.5% | PASS |
| file_reads | `table_scan` | 987.82ms | 931.44ms | 0.9× | 2.4% | PASS |
| file_reads | `oltp_read_only` | 181.58ms | 104.17ms | 0.6× | 2.4% | PASS |
| file_writes | `oltp_bulk_insert` | 213.47ms | 299.15ms | 1.4× | 3.6% | PASS |
| file_writes | `oltp_insert` | 19.90ms | 48.19ms | 2.4× | 11.0% | FAIL |
| file_writes | `oltp_update_index` | 171.82ms | 199.41ms | 1.2× | 5.1% | PASS |
| file_writes | `oltp_update_non_index` | 141.94ms | 122.51ms | 0.9× | 5.6% | PASS |
| file_writes | `oltp_delete_insert` | 176.53ms | 148.70ms | 0.8× | 4.4% | PASS |
| file_writes | `oltp_write_only` | 118.10ms | 107.57ms | 0.9× | 6.3% | PASS |
| file_writes | `types_delete_insert` | 141.08ms | 79.97ms | 0.6× | 11.0% | PASS |
| file_writes | `oltp_read_write` | 164.28ms | 148.82ms | 0.9× | 4.9% | PASS |
| ac_reads | `oltp_point_select` | 43.76ms | 37.90ms | 0.9× | 2.5% | PASS |
| ac_reads | `oltp_range_select` | 14.21ms | 10.44ms | 0.7× | 4.0% | PASS |
| ac_reads | `oltp_sum_range` | 14.06ms | 10.99ms | 0.8× | 4.3% | PASS |
| ac_reads | `oltp_order_range` | 2.82ms | 2.33ms | 0.8× | 2.0% | PASS |
| ac_reads | `oltp_distinct_range` | 3.37ms | 2.87ms | 0.9× | 2.8% | PASS |
| ac_reads | `oltp_index_scan` | 5.16ms | 6.11ms | 1.2× | 2.2% | PASS |
| ac_reads | `select_random_points` | 22.33ms | 17.48ms | 0.8× | 5.3% | PASS |
| ac_reads | `select_random_ranges` | 4.56ms | 5.15ms | 1.1× | 2.1% | PASS |
| ac_reads | `covering_index_scan` | 5.03ms | 4.99ms | 1.0× | 3.0% | PASS |
| ac_reads | `groupby_scan` | 24.64ms | 22.69ms | 0.9× | 1.7% | PASS |
| ac_reads | `index_join` | 11.41ms | 8.73ms | 0.8× | 6.3% | PASS |
| ac_reads | `index_join_scan` | 3.38ms | 5.12ms | 1.5× | 6.6% | PASS |
| ac_reads | `types_table_scan` | 718.16ms | 767.25ms | 1.1× | 2.9% | PASS |
| ac_reads | `table_scan` | 838.77ms | 857.02ms | 1.0× | 2.7% | PASS |
| ac_reads | `oltp_read_only` | 113.77ms | 97.78ms | 0.9× | 2.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.56ms | 54.82ms | 2.4× | 6.6% | PASS |
| ac_writes | `oltp_insert_ac` | 25.84ms | 69.61ms | 2.7× | 6.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.03ms | 77.92ms | 3.0× | 7.0% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.24ms | 59.14ms | 2.8× | 7.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.60ms | 63.89ms | 2.7× | 5.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.43ms | 64.82ms | 2.8× | 8.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 23.04ms | 64.29ms | 2.8× | 10.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.64ms | 71.18ms | 2.6× | 9.1% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 36.16ms | 38.45ms | 1.1× | 2.1% | PASS |
| mem_reads | `oltp_range_select` | 17.18ms | 14.23ms | 0.8× | 2.2% | PASS |
| mem_reads | `oltp_sum_range` | 15.67ms | 13.79ms | 0.9× | 1.3% | PASS |
| mem_reads | `oltp_order_range` | 3.41ms | 3.28ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_distinct_range` | 4.37ms | 4.41ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_index_scan` | 4.04ms | 6.39ms | 1.6× | 1.6% | PASS |
| mem_reads | `select_random_points` | 22.05ms | 20.85ms | 0.9× | 3.0% | PASS |
| mem_reads | `select_random_ranges` | 3.49ms | 5.36ms | 1.5× | 1.6% | PASS |
| mem_reads | `covering_index_scan` | 4.18ms | 4.73ms | 1.1× | 1.7% | PASS |
| mem_reads | `groupby_scan` | 34.53ms | 34.90ms | 1.0× | 0.9% | PASS |
| mem_reads | `index_join` | 10.54ms | 9.59ms | 0.9× | 2.7% | PASS |
| mem_reads | `index_join_scan` | 3.86ms | 5.52ms | 1.4× | 2.3% | PASS |
| mem_reads | `types_table_scan` | 1.10s | 1.22s | 1.1× | 2.2% | PASS |
| mem_reads | `table_scan` | 1.27s | 1.33s | 1.0× | 1.8% | PASS |
| mem_reads | `oltp_read_only` | 147.47ms | 143.59ms | 1.0× | 1.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 238.57ms | 374.03ms | 1.6× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 18.22ms | 40.62ms | 2.2× | 1.1% | PASS |
| mem_writes | `oltp_update_index` | 68.05ms | 152.96ms | 2.2× | 2.0% | PASS |
| mem_writes | `oltp_update_non_index` | 49.88ms | 91.40ms | 1.8× | 1.8% | PASS |
| mem_writes | `oltp_delete_insert` | 54.34ms | 112.83ms | 2.1× | 1.5% | PASS |
| mem_writes | `oltp_write_only` | 28.78ms | 67.71ms | 2.4× | 1.3% | FAIL |
| mem_writes | `types_delete_insert` | 39.32ms | 58.33ms | 1.5× | 2.0% | PASS |
| mem_writes | `oltp_read_write` | 104.76ms | 153.87ms | 1.5× | 2.5% | PASS |
| file_reads | `oltp_point_select` | 108.36ms | 56.88ms | 0.5× | 1.8% | PASS |
| file_reads | `oltp_range_select` | 25.46ms | 16.51ms | 0.6× | 1.6% | PASS |
| file_reads | `oltp_sum_range` | 23.96ms | 16.02ms | 0.7× | 1.7% | PASS |
| file_reads | `oltp_order_range` | 4.44ms | 3.58ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_distinct_range` | 5.37ms | 4.72ms | 0.9× | 2.2% | PASS |
| file_reads | `oltp_index_scan` | 11.34ms | 8.31ms | 0.7× | 1.7% | PASS |
| file_reads | `select_random_points` | 31.10ms | 23.60ms | 0.8× | 2.0% | PASS |
| file_reads | `select_random_ranges` | 10.50ms | 7.18ms | 0.7× | 0.9% | PASS |
| file_reads | `covering_index_scan` | 11.54ms | 6.69ms | 0.6× | 1.7% | PASS |
| file_reads | `groupby_scan` | 35.84ms | 35.36ms | 1.0× | 0.9% | PASS |
| file_reads | `index_join` | 15.11ms | 11.20ms | 0.7× | 2.5% | PASS |
| file_reads | `index_join_scan` | 4.89ms | 5.96ms | 1.2× | 1.8% | PASS |
| file_reads | `types_table_scan` | 1.15s | 1.24s | 1.1× | 2.2% | PASS |
| file_reads | `table_scan` | 1.32s | 1.34s | 1.0× | 1.0% | PASS |
| file_reads | `oltp_read_only` | 247.18ms | 168.40ms | 0.7× | 1.5% | PASS |
| file_writes | `oltp_bulk_insert` | 257.49ms | 387.50ms | 1.5× | 1.4% | PASS |
| file_writes | `oltp_insert` | 25.77ms | 47.91ms | 1.9× | 2.4% | PASS |
| file_writes | `oltp_update_index` | 101.13ms | 166.49ms | 1.6× | 1.7% | PASS |
| file_writes | `oltp_update_non_index` | 93.90ms | 105.29ms | 1.1× | 9.7% | PASS |
| file_writes | `oltp_delete_insert` | 90.58ms | 126.06ms | 1.4× | 2.1% | PASS |
| file_writes | `oltp_write_only` | 60.84ms | 80.23ms | 1.3× | 2.0% | PASS |
| file_writes | `types_delete_insert` | 67.35ms | 67.27ms | 1.0× | 2.1% | PASS |
| file_writes | `oltp_read_write` | 137.89ms | 165.98ms | 1.2× | 1.7% | PASS |
| ac_reads | `oltp_point_select` | 59.71ms | 56.59ms | 0.9× | 1.6% | PASS |
| ac_reads | `oltp_range_select` | 20.29ms | 16.41ms | 0.8× | 2.1% | PASS |
| ac_reads | `oltp_sum_range` | 18.40ms | 15.67ms | 0.9× | 2.0% | PASS |
| ac_reads | `oltp_order_range` | 3.95ms | 3.61ms | 0.9× | 1.6% | PASS |
| ac_reads | `oltp_distinct_range` | 4.86ms | 4.70ms | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_index_scan` | 6.81ms | 8.28ms | 1.2× | 1.3% | PASS |
| ac_reads | `select_random_points` | 26.76ms | 24.35ms | 0.9× | 4.1% | PASS |
| ac_reads | `select_random_ranges` | 5.99ms | 7.23ms | 1.2× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 7.16ms | 6.73ms | 0.9× | 2.2% | PASS |
| ac_reads | `groupby_scan` | 35.53ms | 35.40ms | 1.0× | 0.7% | PASS |
| ac_reads | `index_join` | 13.16ms | 11.46ms | 0.9× | 3.3% | PASS |
| ac_reads | `index_join_scan` | 4.26ms | 5.91ms | 1.4× | 2.2% | PASS |
| ac_reads | `types_table_scan` | 1.09s | 1.21s | 1.1× | 1.7% | PASS |
| ac_reads | `table_scan` | 1.25s | 1.32s | 1.1× | 2.0% | PASS |
| ac_reads | `oltp_read_only` | 186.99ms | 172.05ms | 0.9× | 1.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.58ms | 59.14ms | 2.7× | 7.2% | PASS |
| ac_writes | `oltp_insert_ac` | 25.80ms | 75.13ms | 2.9× | 8.0% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.20ms | 85.69ms | 3.3× | 6.9% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.10ms | 68.33ms | 3.1× | 9.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.24ms | 79.15ms | 3.1× | 8.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.18ms | 77.64ms | 3.2× | 6.1% | PASS |
| ac_writes | `types_delete_insert_ac` | 23.18ms | 76.29ms | 3.3× | 9.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.41ms | 81.11ms | 2.6× | 5.2% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.04ms | 30.31ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_range_select` | 17.02ms | 16.76ms | 1.0× | 1.8% | PASS |
| mem_reads | `oltp_sum_range` | 14.22ms | 16.22ms | 1.1× | 1.7% | PASS |
| mem_reads | `oltp_order_range` | 2.99ms | 3.13ms | 1.0× | 0.9% | PASS |
| mem_reads | `oltp_distinct_range` | 3.74ms | 4.07ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 3.74ms | 4.93ms | 1.3× | 1.7% | PASS |
| mem_reads | `select_random_points` | 21.22ms | 24.11ms | 1.1× | 1.7% | PASS |
| mem_reads | `select_random_ranges` | 5.97ms | 6.62ms | 1.1× | 1.6% | PASS |
| mem_reads | `covering_index_scan` | 3.29ms | 3.54ms | 1.1× | 3.0% | PASS |
| mem_reads | `groupby_scan` | 29.46ms | 33.03ms | 1.1× | 0.8% | PASS |
| mem_reads | `index_join` | 6.25ms | 8.48ms | 1.4× | 3.4% | PASS |
| mem_reads | `index_join_scan` | 3.35ms | 4.67ms | 1.4× | 1.9% | PASS |
| mem_reads | `types_table_scan` | 934.72ms | 993.42ms | 1.1× | 3.3% | PASS |
| mem_reads | `table_scan` | 1.16s | 1.08s | 0.9× | 3.9% | PASS |
| mem_reads | `oltp_read_only` | 121.45ms | 131.31ms | 1.1× | 1.5% | PASS |
| mem_writes | `oltp_bulk_insert` | 184.10ms | 264.40ms | 1.4× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 14.51ms | 27.47ms | 1.9× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 53.84ms | 102.72ms | 1.9× | 1.7% | PASS |
| mem_writes | `oltp_update_non_index` | 40.78ms | 66.87ms | 1.6× | 1.4% | PASS |
| mem_writes | `oltp_delete_insert` | 39.80ms | 78.05ms | 2.0× | 1.5% | PASS |
| mem_writes | `oltp_write_only` | 21.92ms | 48.49ms | 2.2× | 1.8% | PASS |
| mem_writes | `types_delete_insert` | 25.34ms | 40.80ms | 1.6× | 1.2% | PASS |
| mem_writes | `oltp_read_write` | 78.69ms | 122.05ms | 1.6× | 2.4% | PASS |
| file_reads | `oltp_point_select` | 95.39ms | 46.36ms | 0.5× | 1.1% | PASS |
| file_reads | `oltp_range_select` | 23.50ms | 18.15ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_sum_range` | 21.07ms | 17.77ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_order_range` | 3.75ms | 3.31ms | 0.9× | 0.8% | PASS |
| file_reads | `oltp_distinct_range` | 4.55ms | 4.25ms | 0.9× | 0.8% | PASS |
| file_reads | `oltp_index_scan` | 10.89ms | 6.59ms | 0.6× | 1.2% | PASS |
| file_reads | `select_random_points` | 28.23ms | 25.60ms | 0.9× | 1.6% | PASS |
| file_reads | `select_random_ranges` | 12.94ms | 8.34ms | 0.6× | 1.1% | PASS |
| file_reads | `covering_index_scan` | 10.70ms | 5.42ms | 0.5× | 1.1% | PASS |
| file_reads | `groupby_scan` | 30.32ms | 33.04ms | 1.1× | 0.7% | PASS |
| file_reads | `index_join` | 10.33ms | 9.68ms | 0.9× | 1.7% | PASS |
| file_reads | `index_join_scan` | 4.18ms | 4.93ms | 1.2× | 1.5% | PASS |
| file_reads | `types_table_scan` | 985.92ms | 1.00s | 1.0× | 2.1% | PASS |
| file_reads | `table_scan` | 1.27s | 1.11s | 0.9× | 0.6% | PASS |
| file_reads | `oltp_read_only` | 224.65ms | 158.85ms | 0.7× | 0.8% | PASS |
| file_writes | `oltp_bulk_insert` | 236.24ms | 324.90ms | 1.4× | 2.1% | PASS |
| file_writes | `oltp_insert` | 33.42ms | 45.23ms | 1.4× | 5.3% | PASS |
| file_writes | `oltp_update_index` | 167.17ms | 173.61ms | 1.0× | 6.0% | PASS |
| file_writes | `oltp_update_non_index` | 138.68ms | 120.02ms | 0.9× | 3.1% | PASS |
| file_writes | `oltp_delete_insert` | 136.67ms | 135.14ms | 1.0× | 2.0% | PASS |
| file_writes | `oltp_write_only` | 98.60ms | 95.57ms | 1.0× | 3.8% | PASS |
| file_writes | `types_delete_insert` | 88.93ms | 77.15ms | 0.9× | 5.6% | PASS |
| file_writes | `oltp_read_write` | 162.62ms | 176.76ms | 1.1× | 2.8% | PASS |
| ac_reads | `oltp_point_select` | 49.26ms | 47.88ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 19.03ms | 18.40ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_sum_range` | 16.62ms | 17.97ms | 1.1× | 1.0% | PASS |
| ac_reads | `oltp_order_range` | 3.33ms | 3.32ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_distinct_range` | 4.11ms | 4.26ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_index_scan` | 6.19ms | 6.59ms | 1.1× | 0.8% | PASS |
| ac_reads | `select_random_points` | 23.63ms | 25.60ms | 1.1× | 2.2% | PASS |
| ac_reads | `select_random_ranges` | 8.25ms | 8.35ms | 1.0× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 5.98ms | 5.41ms | 0.9× | 1.2% | PASS |
| ac_reads | `groupby_scan` | 29.80ms | 33.12ms | 1.1× | 0.8% | PASS |
| ac_reads | `index_join` | 7.87ms | 9.63ms | 1.2× | 1.0% | PASS |
| ac_reads | `index_join_scan` | 3.72ms | 4.98ms | 1.3× | 1.7% | PASS |
| ac_reads | `types_table_scan` | 992.56ms | 1.00s | 1.0× | 1.9% | PASS |
| ac_reads | `table_scan` | 1.25s | 1.10s | 0.9× | 1.9% | PASS |
| ac_reads | `oltp_read_only` | 157.73ms | 159.18ms | 1.0× | 0.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 17.93ms | 49.25ms | 2.7× | 14.1% | PASS |
| ac_writes | `oltp_insert_ac` | 20.03ms | 63.44ms | 3.2× | 9.0% | PASS |
| ac_writes | `oltp_update_index_ac` | 21.18ms | 71.58ms | 3.4× | 8.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 18.02ms | 60.24ms | 3.3× | 13.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 20.50ms | 67.04ms | 3.3× | 15.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 20.17ms | 68.83ms | 3.4× | 15.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 17.60ms | 62.47ms | 3.5× | 12.1% | PASS |
| ac_writes | `oltp_read_write_ac` | 24.95ms | 71.86ms | 2.9× | 14.2% | PASS |

</details>

</details>

## Version-control latency

Wall time: 2m 4s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 91.42ms | 130.00ms | 70.3% | 0.6% | PASS |
| `status_dirty_many_tables` | 94.30ms | 130.00ms | 72.5% | 0.6% | PASS |
| `diff_regular_working_one_table` | 86.57ms | 120.00ms | 72.1% | 0.5% | PASS |
| `diff_regular_working_many_tables` | 99.28ms | 140.00ms | 70.9% | 0.5% | PASS |
| `diff_stat_working_many_tables` | 99.32ms | 140.00ms | 70.9% | 0.6% | PASS |
| `diff_schema_working_many_tables` | 100.61ms | 140.00ms | 71.9% | 0.7% | PASS |
| `branch_list_many_branches` | 20.18ms | 35.00ms | 57.7% | 1.7% | PASS |
| `branch_create_delete` | 23.04ms | 40.00ms | 57.6% | 1.6% | PASS |
| `checkout_branch_clean` | 58.72ms | 150.00ms | 39.1% | 1.1% | PASS |
| `merge_data_no_conflicts` | 27.27ms | 50.00ms | 54.5% | 1.5% | PASS |
| `merge_schema_no_conflicts` | 19.48ms | 35.00ms | 55.7% | 1.9% | PASS |
| `merge_data_conflicts` | 29.57ms | 180.00ms | 16.4% | 1.3% | PASS |
| `merge_data_conflicts_with_resolve` | 29.26ms | 180.00ms | 16.3% | 1.6% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
