# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-29 19:03 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/52574955046)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 9.88s | 10.05s | 1.0× | 1.3% | **PASS** |
| Writes | 1.84s | 3.14s | 1.7× | 1.0% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 10.25s | 10.15s | 1.0× | 1.2% | **PASS** |
| Writes | 3.55s | 4.19s | 1.2× | 1.6% | **PASS** |
| Autocommit writes | 649.22ms | 2.01s | 3.1× | 5.4% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.84s | 1.94s | 1.1× | 1.0% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.63s | 2.47s | 0.9× | 2.9% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.86s | 2.96s | 1.0× | 1.3% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 2.55s | 2.68s | 1.0× | 0.8% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 281.66ms | 476.33ms | 1.7× | 0.7% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 479.10ms | 816.36ms | 1.7× | 2.3% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 598.86ms | 1.05s | 1.8× | 1.8% | **FAIL** |
| In-memory | Writes | compositepk | 8 | 55 | 475.57ms | 792.94ms | 1.7× | 0.7% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 1.88s | 1.94s | 1.0× | 1.0% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.62s | 2.50s | 1.0× | 1.8% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 3.07s | 3.01s | 1.0× | 1.1% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.68s | 2.71s | 1.0× | 0.8% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 345.07ms | 514.36ms | 1.5× | 1.5% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.27s | 1.31s | 1.0× | 8.1% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 833.29ms | 1.14s | 1.4× | 1.4% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.11s | 1.22s | 1.1× | 1.2% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.83s | 1.94s | 1.1× | 1.1% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 2.38s | 2.45s | 1.0× | 1.7% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 3.06s | 3.10s | 1.0× | 1.3% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 2.62s | 2.71s | 1.0× | 0.9% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 74.78ms | 280.18ms | 3.7× | 5.4% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 181.14ms | 551.25ms | 3.0× | 13.3% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 156.28ms | 504.62ms | 3.2× | 4.8% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 237.02ms | 673.80ms | 2.8× | 4.0% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 15.93ms | 18.44ms | 1.2× | 0.8% | PASS |
| mem_reads | `oltp_range_select` | 8.09ms | 8.02ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_sum_range` | 7.37ms | 7.75ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_order_range` | 2.00ms | 2.08ms | 1.0× | 1.6% | PASS |
| mem_reads | `oltp_distinct_range` | 2.64ms | 2.78ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 2.80ms | 3.52ms | 1.3× | 1.7% | PASS |
| mem_reads | `select_random_points` | 8.67ms | 9.03ms | 1.0× | 0.8% | PASS |
| mem_reads | `select_random_ranges` | 2.38ms | 2.63ms | 1.1× | 2.4% | PASS |
| mem_reads | `covering_index_scan` | 2.59ms | 2.75ms | 1.1× | 1.6% | PASS |
| mem_reads | `groupby_scan` | 21.97ms | 23.88ms | 1.1× | 0.6% | PASS |
| mem_reads | `index_join` | 4.26ms | 5.94ms | 1.4× | 1.0% | PASS |
| mem_reads | `index_join_scan` | 2.41ms | 3.72ms | 1.5× | 1.3% | PASS |
| mem_reads | `types_table_scan` | 782.95ms | 837.28ms | 1.1× | 0.3% | PASS |
| mem_reads | `table_scan` | 901.45ms | 932.90ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_read_only` | 72.21ms | 78.39ms | 1.1× | 1.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 103.18ms | 160.93ms | 1.6× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 9.51ms | 17.58ms | 1.8× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 36.73ms | 71.48ms | 1.9× | 0.5% | PASS |
| mem_writes | `oltp_update_non_index` | 23.40ms | 42.13ms | 1.8× | 0.9% | PASS |
| mem_writes | `oltp_delete_insert` | 31.66ms | 50.83ms | 1.6× | 0.7% | PASS |
| mem_writes | `oltp_write_only` | 15.46ms | 32.01ms | 2.1× | 0.7% | PASS |
| mem_writes | `types_delete_insert` | 16.38ms | 25.78ms | 1.6× | 0.8% | PASS |
| mem_writes | `oltp_read_write` | 45.34ms | 75.60ms | 1.7× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 37.06ms | 22.81ms | 0.6× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 10.18ms | 8.54ms | 0.8× | 1.0% | PASS |
| file_reads | `oltp_sum_range` | 9.55ms | 8.31ms | 0.9× | 0.9% | PASS |
| file_reads | `oltp_order_range` | 2.25ms | 2.18ms | 1.0× | 2.4% | PASS |
| file_reads | `oltp_distinct_range` | 2.91ms | 2.88ms | 1.0× | 2.3% | PASS |
| file_reads | `oltp_index_scan` | 5.09ms | 4.18ms | 0.8× | 1.4% | PASS |
| file_reads | `select_random_points` | 11.35ms | 9.95ms | 0.9× | 1.5% | PASS |
| file_reads | `select_random_ranges` | 4.47ms | 3.18ms | 0.7× | 2.0% | PASS |
| file_reads | `covering_index_scan` | 4.81ms | 3.25ms | 0.7× | 1.4% | PASS |
| file_reads | `groupby_scan` | 22.59ms | 24.00ms | 1.1× | 0.9% | PASS |
| file_reads | `index_join` | 5.54ms | 6.25ms | 1.1× | 0.8% | PASS |
| file_reads | `index_join_scan` | 2.75ms | 3.85ms | 1.4× | 2.4% | PASS |
| file_reads | `types_table_scan` | 778.59ms | 834.65ms | 1.1× | 0.2% | PASS |
| file_reads | `table_scan` | 885.09ms | 921.00ms | 1.0× | 0.5% | PASS |
| file_reads | `oltp_read_only` | 99.48ms | 84.19ms | 0.8× | 0.7% | PASS |
| file_writes | `oltp_bulk_insert` | 110.03ms | 165.81ms | 1.5× | 0.6% | PASS |
| file_writes | `oltp_insert` | 12.64ms | 19.41ms | 1.5× | 1.4% | PASS |
| file_writes | `oltp_update_index` | 47.02ms | 78.00ms | 1.7× | 1.5% | PASS |
| file_writes | `oltp_update_non_index` | 32.81ms | 49.56ms | 1.5× | 1.8% | PASS |
| file_writes | `oltp_delete_insert` | 40.06ms | 57.67ms | 1.4× | 1.5% | PASS |
| file_writes | `oltp_write_only` | 24.91ms | 37.37ms | 1.5× | 1.8% | PASS |
| file_writes | `types_delete_insert` | 23.13ms | 27.39ms | 1.2× | 2.1% | PASS |
| file_writes | `oltp_read_write` | 54.46ms | 79.16ms | 1.5× | 1.1% | PASS |
| ac_reads | `oltp_point_select` | 22.24ms | 22.56ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 8.54ms | 8.42ms | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_sum_range` | 8.02ms | 8.21ms | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_order_range` | 2.08ms | 2.12ms | 1.0× | 2.0% | PASS |
| ac_reads | `oltp_distinct_range` | 2.70ms | 2.80ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_index_scan` | 3.47ms | 3.86ms | 1.1× | 2.3% | PASS |
| ac_reads | `select_random_points` | 9.28ms | 9.41ms | 1.0× | 1.5% | PASS |
| ac_reads | `select_random_ranges` | 3.04ms | 3.00ms | 1.0× | 1.9% | PASS |
| ac_reads | `covering_index_scan` | 3.33ms | 3.12ms | 0.9× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 22.48ms | 23.71ms | 1.1× | 0.8% | PASS |
| ac_reads | `index_join` | 4.74ms | 6.02ms | 1.3× | 1.1% | PASS |
| ac_reads | `index_join_scan` | 2.51ms | 3.62ms | 1.4× | 3.4% | PASS |
| ac_reads | `types_table_scan` | 777.29ms | 832.52ms | 1.1× | 0.2% | PASS |
| ac_reads | `table_scan` | 886.58ms | 923.57ms | 1.0× | 0.4% | PASS |
| ac_reads | `oltp_read_only` | 78.57ms | 83.68ms | 1.1× | 0.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.30ms | 27.13ms | 3.3× | 5.4% | PASS |
| ac_writes | `oltp_insert_ac` | 9.35ms | 34.10ms | 3.6× | 5.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.10ms | 41.52ms | 4.1× | 5.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.48ms | 31.90ms | 3.8× | 5.0% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.20ms | 36.83ms | 4.0× | 5.5% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.31ms | 35.90ms | 3.9× | 5.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.26ms | 31.77ms | 3.8× | 9.1% | PASS |
| ac_writes | `oltp_read_write_ac` | 11.78ms | 41.02ms | 3.5× | 4.6% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 31.37ms | 30.55ms | 1.0× | 2.3% | PASS |
| mem_reads | `oltp_range_select` | 15.52ms | 11.11ms | 0.7× | 2.9% | PASS |
| mem_reads | `oltp_sum_range` | 13.86ms | 11.46ms | 0.8× | 2.9% | PASS |
| mem_reads | `oltp_order_range` | 2.98ms | 2.69ms | 0.9× | 2.7% | PASS |
| mem_reads | `oltp_distinct_range` | 3.76ms | 3.51ms | 0.9× | 2.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.32ms | 5.00ms | 1.5× | 2.5% | PASS |
| mem_reads | `select_random_points` | 19.29ms | 17.14ms | 0.9× | 3.1% | PASS |
| mem_reads | `select_random_ranges` | 3.14ms | 4.61ms | 1.5× | 2.2% | PASS |
| mem_reads | `covering_index_scan` | 3.56ms | 3.77ms | 1.1× | 4.0% | PASS |
| mem_reads | `groupby_scan` | 30.58ms | 30.46ms | 1.0× | 2.3% | PASS |
| mem_reads | `index_join` | 10.19ms | 7.77ms | 0.8× | 3.8% | PASS |
| mem_reads | `index_join_scan` | 3.48ms | 5.11ms | 1.5× | 3.5% | PASS |
| mem_reads | `types_table_scan` | 1.10s | 1.06s | 1.0× | 5.0% | PASS |
| mem_reads | `table_scan` | 1.27s | 1.16s | 0.9× | 3.2% | PASS |
| mem_reads | `oltp_read_only` | 116.10ms | 107.57ms | 0.9× | 3.6% | PASS |
| mem_writes | `oltp_bulk_insert` | 181.19ms | 284.08ms | 1.6× | 1.4% | PASS |
| mem_writes | `oltp_insert` | 14.47ms | 31.93ms | 2.2× | 1.2% | PASS |
| mem_writes | `oltp_update_index` | 54.98ms | 119.72ms | 2.2× | 2.7% | PASS |
| mem_writes | `oltp_update_non_index` | 42.45ms | 72.74ms | 1.7× | 2.9% | PASS |
| mem_writes | `oltp_delete_insert` | 46.55ms | 88.59ms | 1.9× | 2.4% | PASS |
| mem_writes | `oltp_write_only` | 24.67ms | 54.19ms | 2.2× | 2.2% | PASS |
| mem_writes | `types_delete_insert` | 33.52ms | 47.41ms | 1.4× | 2.3% | PASS |
| mem_writes | `oltp_read_write` | 81.27ms | 117.70ms | 1.4× | 2.2% | PASS |
| file_reads | `oltp_point_select` | 103.26ms | 46.32ms | 0.4× | 1.7% | PASS |
| file_reads | `oltp_range_select` | 23.34ms | 13.07ms | 0.6× | 3.2% | PASS |
| file_reads | `oltp_sum_range` | 21.45ms | 13.42ms | 0.6× | 2.6% | PASS |
| file_reads | `oltp_order_range` | 3.74ms | 2.85ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_distinct_range` | 4.63ms | 3.73ms | 0.8× | 2.0% | PASS |
| file_reads | `oltp_index_scan` | 10.53ms | 6.84ms | 0.6× | 1.7% | PASS |
| file_reads | `select_random_points` | 26.17ms | 18.45ms | 0.7× | 1.3% | PASS |
| file_reads | `select_random_ranges` | 10.10ms | 6.09ms | 0.6× | 1.3% | PASS |
| file_reads | `covering_index_scan` | 11.16ms | 5.95ms | 0.5× | 1.9% | PASS |
| file_reads | `groupby_scan` | 31.20ms | 30.28ms | 1.0× | 1.6% | PASS |
| file_reads | `index_join` | 14.20ms | 9.31ms | 0.7× | 1.8% | PASS |
| file_reads | `index_join_scan` | 4.28ms | 5.36ms | 1.2× | 3.5% | PASS |
| file_reads | `types_table_scan` | 1.00s | 1.05s | 1.0× | 5.0% | PASS |
| file_reads | `table_scan` | 1.12s | 1.15s | 1.0× | 3.0% | PASS |
| file_reads | `oltp_read_only` | 227.10ms | 137.30ms | 0.6× | 1.7% | PASS |
| file_writes | `oltp_bulk_insert` | 265.15ms | 365.94ms | 1.4× | 3.9% | PASS |
| file_writes | `oltp_insert` | 26.19ms | 56.70ms | 2.2× | 26.6% | PASS |
| file_writes | `oltp_update_index` | 188.92ms | 213.33ms | 1.1× | 9.4% | PASS |
| file_writes | `oltp_update_non_index` | 147.36ms | 138.87ms | 0.9× | 7.6% | PASS |
| file_writes | `oltp_delete_insert` | 187.09ms | 164.78ms | 0.9× | 8.6% | PASS |
| file_writes | `oltp_write_only` | 117.89ms | 112.48ms | 1.0× | 6.6% | PASS |
| file_writes | `types_delete_insert` | 150.70ms | 81.72ms | 0.5× | 11.5% | PASS |
| file_writes | `oltp_read_write` | 181.76ms | 176.67ms | 1.0× | 5.5% | PASS |
| ac_reads | `oltp_point_select` | 52.80ms | 46.33ms | 0.9× | 2.4% | PASS |
| ac_reads | `oltp_range_select` | 18.32ms | 13.05ms | 0.7× | 1.6% | PASS |
| ac_reads | `oltp_sum_range` | 16.16ms | 12.92ms | 0.8× | 1.3% | PASS |
| ac_reads | `oltp_order_range` | 3.34ms | 2.88ms | 0.9× | 1.7% | PASS |
| ac_reads | `oltp_distinct_range` | 4.18ms | 3.81ms | 0.9× | 1.5% | PASS |
| ac_reads | `oltp_index_scan` | 6.10ms | 7.09ms | 1.2× | 1.7% | PASS |
| ac_reads | `select_random_points` | 21.68ms | 18.88ms | 0.9× | 1.8% | PASS |
| ac_reads | `select_random_ranges` | 5.29ms | 6.17ms | 1.2× | 1.9% | PASS |
| ac_reads | `covering_index_scan` | 6.23ms | 5.97ms | 1.0× | 1.6% | PASS |
| ac_reads | `groupby_scan` | 30.51ms | 30.30ms | 1.0× | 1.8% | PASS |
| ac_reads | `index_join` | 11.63ms | 9.24ms | 0.8× | 1.6% | PASS |
| ac_reads | `index_join_scan` | 3.88ms | 5.30ms | 1.4× | 1.9% | PASS |
| ac_reads | `types_table_scan` | 980.24ms | 1.06s | 1.1× | 1.7% | PASS |
| ac_reads | `table_scan` | 1.07s | 1.10s | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_read_only` | 144.70ms | 128.79ms | 0.9× | 1.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.27ms | 53.68ms | 2.6× | 10.5% | PASS |
| ac_writes | `oltp_insert_ac` | 23.88ms | 63.02ms | 2.6× | 21.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.02ms | 78.24ms | 3.3× | 13.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 18.77ms | 66.33ms | 3.5× | 12.0% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.62ms | 73.92ms | 3.3× | 13.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 22.37ms | 70.83ms | 3.2× | 9.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.38ms | 67.39ms | 3.2× | 17.1% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.82ms | 77.85ms | 2.8× | 15.3% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 34.04ms | 35.47ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_range_select` | 16.59ms | 13.65ms | 0.8× | 0.9% | PASS |
| mem_reads | `oltp_sum_range` | 14.84ms | 13.22ms | 0.9× | 1.3% | PASS |
| mem_reads | `oltp_order_range` | 3.43ms | 3.47ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 4.38ms | 4.55ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.94ms | 5.84ms | 1.5× | 2.3% | PASS |
| mem_reads | `select_random_points` | 20.93ms | 19.86ms | 0.9× | 1.3% | PASS |
| mem_reads | `select_random_ranges` | 3.48ms | 5.25ms | 1.5× | 1.1% | PASS |
| mem_reads | `covering_index_scan` | 4.25ms | 4.53ms | 1.1× | 3.4% | PASS |
| mem_reads | `groupby_scan` | 36.08ms | 36.36ms | 1.0× | 0.7% | PASS |
| mem_reads | `index_join` | 10.78ms | 9.19ms | 0.9× | 2.5% | PASS |
| mem_reads | `index_join_scan` | 3.94ms | 5.65ms | 1.4× | 1.9% | PASS |
| mem_reads | `types_table_scan` | 1.15s | 1.26s | 1.1× | 1.4% | PASS |
| mem_reads | `table_scan` | 1.41s | 1.41s | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_read_only` | 145.29ms | 140.42ms | 1.0× | 1.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 234.10ms | 360.89ms | 1.5× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 18.57ms | 41.99ms | 2.3× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 69.94ms | 157.89ms | 2.3× | 2.1% | PASS |
| mem_writes | `oltp_update_non_index` | 51.49ms | 93.91ms | 1.8× | 1.7% | PASS |
| mem_writes | `oltp_delete_insert` | 55.40ms | 116.31ms | 2.1× | 1.7% | PASS |
| mem_writes | `oltp_write_only` | 28.91ms | 70.44ms | 2.4× | 2.1% | FAIL |
| mem_writes | `types_delete_insert` | 39.40ms | 58.94ms | 1.5× | 1.8% | PASS |
| mem_writes | `oltp_read_write` | 101.04ms | 149.07ms | 1.5× | 2.4% | PASS |
| file_reads | `oltp_point_select` | 125.30ms | 57.73ms | 0.5× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 27.55ms | 16.30ms | 0.6× | 1.8% | PASS |
| file_reads | `oltp_sum_range` | 25.54ms | 15.87ms | 0.6× | 1.0% | PASS |
| file_reads | `oltp_order_range` | 4.50ms | 3.78ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_distinct_range` | 5.49ms | 4.87ms | 0.9× | 1.1% | PASS |
| file_reads | `oltp_index_scan` | 13.17ms | 8.38ms | 0.6× | 1.1% | PASS |
| file_reads | `select_random_points` | 33.76ms | 23.78ms | 0.7× | 2.4% | PASS |
| file_reads | `select_random_ranges` | 12.35ms | 7.53ms | 0.6× | 0.7% | PASS |
| file_reads | `covering_index_scan` | 13.44ms | 6.99ms | 0.5× | 1.2% | PASS |
| file_reads | `groupby_scan` | 37.42ms | 36.73ms | 1.0× | 0.7% | PASS |
| file_reads | `index_join` | 15.90ms | 11.04ms | 0.7× | 2.3% | PASS |
| file_reads | `index_join_scan` | 5.12ms | 6.16ms | 1.2× | 2.0% | PASS |
| file_reads | `types_table_scan` | 1.16s | 1.27s | 1.1× | 1.7% | PASS |
| file_reads | `table_scan` | 1.31s | 1.37s | 1.0× | 0.9% | PASS |
| file_reads | `oltp_read_only` | 275.86ms | 172.42ms | 0.6× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 256.05ms | 371.89ms | 1.5× | 0.8% | PASS |
| file_writes | `oltp_insert` | 25.49ms | 48.63ms | 1.9× | 1.2% | PASS |
| file_writes | `oltp_update_index` | 104.24ms | 171.21ms | 1.6× | 1.4% | PASS |
| file_writes | `oltp_update_non_index` | 92.44ms | 107.05ms | 1.2× | 9.4% | PASS |
| file_writes | `oltp_delete_insert` | 90.39ms | 127.81ms | 1.4× | 0.8% | PASS |
| file_writes | `oltp_write_only` | 60.68ms | 81.70ms | 1.3× | 1.7% | PASS |
| file_writes | `types_delete_insert` | 68.08ms | 66.44ms | 1.0× | 1.3% | PASS |
| file_writes | `oltp_read_write` | 135.93ms | 161.72ms | 1.2× | 1.5% | PASS |
| ac_reads | `oltp_point_select` | 64.46ms | 58.83ms | 0.9× | 1.4% | PASS |
| ac_reads | `oltp_range_select` | 21.87ms | 16.38ms | 0.7× | 2.1% | PASS |
| ac_reads | `oltp_sum_range` | 19.71ms | 16.06ms | 0.8× | 1.1% | PASS |
| ac_reads | `oltp_order_range` | 4.02ms | 3.83ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_distinct_range` | 4.96ms | 4.91ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_index_scan` | 7.28ms | 8.55ms | 1.2× | 0.8% | PASS |
| ac_reads | `select_random_points` | 27.81ms | 24.24ms | 0.9× | 2.1% | PASS |
| ac_reads | `select_random_ranges` | 6.46ms | 7.66ms | 1.2× | 0.7% | PASS |
| ac_reads | `covering_index_scan` | 7.52ms | 7.05ms | 0.9× | 1.0% | PASS |
| ac_reads | `groupby_scan` | 36.96ms | 36.85ms | 1.0× | 0.6% | PASS |
| ac_reads | `index_join` | 13.96ms | 11.66ms | 0.8× | 2.6% | PASS |
| ac_reads | `index_join_scan` | 4.69ms | 6.51ms | 1.4× | 2.0% | PASS |
| ac_reads | `types_table_scan` | 1.27s | 1.31s | 1.0× | 2.7% | PASS |
| ac_reads | `table_scan` | 1.39s | 1.41s | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_read_only` | 187.03ms | 172.73ms | 0.9× | 0.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 17.03ms | 47.33ms | 2.8× | 3.8% | PASS |
| ac_writes | `oltp_insert_ac` | 19.26ms | 63.17ms | 3.3× | 5.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 20.67ms | 74.58ms | 3.6× | 4.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 16.84ms | 56.41ms | 3.3× | 6.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 19.51ms | 65.81ms | 3.4× | 4.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 18.98ms | 65.56ms | 3.5× | 4.9% | PASS |
| ac_writes | `types_delete_insert_ac` | 17.62ms | 59.13ms | 3.4× | 8.1% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.37ms | 72.61ms | 2.8× | 4.4% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.66ms | 32.23ms | 1.2× | 0.8% | PASS |
| mem_reads | `oltp_range_select` | 16.60ms | 18.46ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_sum_range` | 15.62ms | 17.61ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_order_range` | 3.25ms | 3.50ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 4.13ms | 4.49ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 3.95ms | 5.11ms | 1.3× | 1.8% | PASS |
| mem_reads | `select_random_points` | 23.50ms | 28.13ms | 1.2× | 0.6% | PASS |
| mem_reads | `select_random_ranges` | 6.27ms | 7.26ms | 1.2× | 0.6% | PASS |
| mem_reads | `covering_index_scan` | 3.32ms | 3.55ms | 1.1× | 0.8% | PASS |
| mem_reads | `groupby_scan` | 35.00ms | 37.06ms | 1.1× | 0.4% | PASS |
| mem_reads | `index_join` | 6.89ms | 9.43ms | 1.4× | 0.6% | PASS |
| mem_reads | `index_join_scan` | 3.39ms | 5.05ms | 1.5× | 1.0% | PASS |
| mem_reads | `types_table_scan` | 1.03s | 1.13s | 1.1× | 0.6% | PASS |
| mem_reads | `table_scan` | 1.24s | 1.23s | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_read_only` | 129.43ms | 144.77ms | 1.1× | 0.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 190.80ms | 270.97ms | 1.4× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 15.57ms | 28.73ms | 1.8× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 56.90ms | 112.67ms | 2.0× | 0.6% | PASS |
| mem_writes | `oltp_update_non_index` | 41.00ms | 72.27ms | 1.8× | 0.7% | PASS |
| mem_writes | `oltp_delete_insert` | 41.32ms | 81.82ms | 2.0× | 1.0% | PASS |
| mem_writes | `oltp_write_only` | 22.36ms | 50.29ms | 2.2× | 0.7% | PASS |
| mem_writes | `types_delete_insert` | 26.08ms | 43.49ms | 1.7× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 81.55ms | 132.70ms | 1.6× | 0.8% | PASS |
| file_reads | `oltp_point_select` | 56.66ms | 38.50ms | 0.7× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 19.91ms | 19.24ms | 1.0× | 0.8% | PASS |
| file_reads | `oltp_sum_range` | 18.98ms | 18.43ms | 1.0× | 0.7% | PASS |
| file_reads | `oltp_order_range` | 3.67ms | 3.64ms | 1.0× | 1.5% | PASS |
| file_reads | `oltp_distinct_range` | 4.58ms | 4.61ms | 1.0× | 0.8% | PASS |
| file_reads | `oltp_index_scan` | 7.24ms | 6.08ms | 0.8× | 1.2% | PASS |
| file_reads | `select_random_points` | 28.16ms | 29.86ms | 1.1× | 0.8% | PASS |
| file_reads | `select_random_ranges` | 9.60ms | 8.13ms | 0.8× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 6.49ms | 4.54ms | 0.7× | 1.5% | PASS |
| file_reads | `groupby_scan` | 35.74ms | 37.50ms | 1.0× | 0.6% | PASS |
| file_reads | `index_join` | 8.93ms | 10.46ms | 1.2× | 0.9% | PASS |
| file_reads | `index_join_scan` | 3.87ms | 5.35ms | 1.4× | 1.7% | PASS |
| file_reads | `types_table_scan` | 1.05s | 1.13s | 1.1× | 0.9% | PASS |
| file_reads | `table_scan` | 1.26s | 1.24s | 1.0× | 1.5% | PASS |
| file_reads | `oltp_read_only` | 172.01ms | 153.94ms | 0.9× | 0.7% | PASS |
| file_writes | `oltp_bulk_insert` | 249.26ms | 333.64ms | 1.3× | 2.8% | PASS |
| file_writes | `oltp_insert` | 32.37ms | 51.18ms | 1.6× | 2.2% | PASS |
| file_writes | `oltp_update_index` | 174.08ms | 186.69ms | 1.1× | 1.2% | PASS |
| file_writes | `oltp_update_non_index` | 144.72ms | 131.60ms | 0.9× | 0.8% | PASS |
| file_writes | `oltp_delete_insert` | 143.78ms | 146.96ms | 1.0× | 0.9% | PASS |
| file_writes | `oltp_write_only` | 104.54ms | 104.91ms | 1.0× | 0.9% | PASS |
| file_writes | `types_delete_insert` | 93.87ms | 82.47ms | 0.9× | 2.1% | PASS |
| file_writes | `oltp_read_write` | 163.81ms | 186.54ms | 1.1× | 1.1% | PASS |
| ac_reads | `oltp_point_select` | 36.85ms | 38.49ms | 1.0× | 0.6% | PASS |
| ac_reads | `oltp_range_select` | 17.74ms | 19.20ms | 1.1× | 0.5% | PASS |
| ac_reads | `oltp_sum_range` | 16.84ms | 18.38ms | 1.1× | 0.5% | PASS |
| ac_reads | `oltp_order_range` | 3.45ms | 3.64ms | 1.1× | 1.0% | PASS |
| ac_reads | `oltp_distinct_range` | 4.36ms | 4.60ms | 1.1× | 0.9% | PASS |
| ac_reads | `oltp_index_scan` | 5.32ms | 6.04ms | 1.1× | 1.1% | PASS |
| ac_reads | `select_random_points` | 25.53ms | 29.39ms | 1.2× | 0.8% | PASS |
| ac_reads | `select_random_ranges` | 7.57ms | 8.10ms | 1.1× | 1.0% | PASS |
| ac_reads | `covering_index_scan` | 4.54ms | 4.53ms | 1.0× | 1.0% | PASS |
| ac_reads | `groupby_scan` | 35.44ms | 37.40ms | 1.1× | 0.4% | PASS |
| ac_reads | `index_join` | 7.94ms | 10.41ms | 1.3× | 0.8% | PASS |
| ac_reads | `index_join_scan` | 3.71ms | 5.33ms | 1.4× | 1.0% | PASS |
| ac_reads | `types_table_scan` | 1.05s | 1.13s | 1.1× | 1.0% | PASS |
| ac_reads | `table_scan` | 1.26s | 1.24s | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_read_only` | 143.17ms | 154.05ms | 1.1× | 0.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 27.71ms | 70.45ms | 2.5× | 3.7% | PASS |
| ac_writes | `oltp_insert_ac` | 29.71ms | 84.70ms | 2.9× | 5.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 30.69ms | 92.81ms | 3.0× | 4.0% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 28.07ms | 79.59ms | 2.8× | 4.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 29.35ms | 87.24ms | 3.0× | 3.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 29.69ms | 85.55ms | 2.9× | 3.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 27.54ms | 79.53ms | 2.9× | 3.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 34.26ms | 93.93ms | 2.7× | 5.4% | PASS |

</details>

</details>

## Version-control latency

Wall time: 1m 26s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 54.70ms | 130.00ms | 42.1% | 0.4% | PASS |
| `status_dirty_many_tables` | 56.77ms | 130.00ms | 43.7% | 0.4% | PASS |
| `diff_regular_working_one_table` | 52.52ms | 120.00ms | 43.8% | 1.0% | PASS |
| `diff_regular_working_many_tables` | 58.80ms | 140.00ms | 42.0% | 0.4% | PASS |
| `diff_stat_working_many_tables` | 58.73ms | 140.00ms | 42.0% | 0.5% | PASS |
| `diff_schema_working_many_tables` | 59.26ms | 140.00ms | 42.3% | 0.4% | PASS |
| `branch_list_many_branches` | 12.55ms | 35.00ms | 35.9% | 0.6% | PASS |
| `branch_create_delete` | 14.29ms | 40.00ms | 35.7% | 1.4% | PASS |
| `checkout_branch_clean` | 94.09ms | 150.00ms | 62.7% | 10.9% | PASS |
| `merge_data_no_conflicts` | 24.34ms | 50.00ms | 48.7% | 11.2% | PASS |
| `merge_schema_no_conflicts` | 12.39ms | 35.00ms | 35.4% | 2.2% | PASS |
| `merge_data_conflicts` | 18.70ms | 180.00ms | 10.4% | 1.8% | PASS |
| `merge_data_conflicts_with_resolve` | 18.42ms | 180.00ms | 10.2% | 1.0% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
