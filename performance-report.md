# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-27 18:03 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/52137702893)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 7.95s | 8.37s | 1.1× | 2.1% | **PASS** |
| Writes | 1.60s | 2.71s | 1.7× | 1.8% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.47s | 8.49s | 1.0× | 2.1% | **PASS** |
| Writes | 3.52s | 3.91s | 1.1× | 3.2% | **FAIL** |
| Autocommit writes | 934.21ms | 2.59s | 2.8× | 5.3% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.76s | 1.85s | 1.1× | 1.9% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.66s | 1.72s | 1.0× | 2.4% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.68s | 2.85s | 1.1× | 2.5% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.86s | 1.94s | 1.0× | 1.6% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 275.14ms | 471.49ms | 1.7× | 2.0% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 362.14ms | 610.76ms | 1.7× | 1.9% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 606.19ms | 1.04s | 1.7× | 2.0% | **FAIL** |
| In-memory | Writes | compositepk | 8 | 55 | 354.35ms | 581.62ms | 1.6× | 1.6% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 1.82s | 1.86s | 1.0× | 1.9% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 1.81s | 1.74s | 1.0× | 2.4% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.87s | 2.90s | 1.0× | 1.7% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 1.97s | 1.99s | 1.0× | 2.2% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 680.04ms | 739.38ms | 1.1× | 4.4% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.09s | 1.04s | 1.0× | 4.6% | **FAIL** |
| File-backed | Writes | blobpk | 8 | 55 | 832.62ms | 1.14s | 1.4× | 2.1% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 920.62ms | 990.60ms | 1.1× | 2.5% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.77s | 1.86s | 1.0× | 1.8% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.73s | 1.78s | 1.0× | 2.3% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.75s | 2.91s | 1.1× | 2.0% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.90s | 1.95s | 1.0× | 1.9% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 277.47ms | 759.96ms | 2.7× | 3.7% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 179.74ms | 477.71ms | 2.7× | 5.7% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 198.53ms | 588.09ms | 3.0× | 6.6% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 278.48ms | 761.68ms | 2.7× | 4.2% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 15.37ms | 18.01ms | 1.2× | 1.9% | PASS |
| mem_reads | `oltp_range_select` | 8.00ms | 7.80ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_sum_range` | 7.29ms | 7.56ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_order_range` | 1.93ms | 2.01ms | 1.0× | 2.0% | PASS |
| mem_reads | `oltp_distinct_range` | 2.56ms | 2.68ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_index_scan` | 2.70ms | 3.42ms | 1.3× | 2.0% | PASS |
| mem_reads | `select_random_points` | 8.48ms | 9.00ms | 1.1× | 1.8% | PASS |
| mem_reads | `select_random_ranges` | 2.35ms | 2.62ms | 1.1× | 3.5% | PASS |
| mem_reads | `covering_index_scan` | 2.52ms | 2.62ms | 1.0× | 2.2% | PASS |
| mem_reads | `groupby_scan` | 21.39ms | 23.08ms | 1.1× | 2.3% | PASS |
| mem_reads | `index_join` | 4.13ms | 5.68ms | 1.4× | 1.9% | PASS |
| mem_reads | `index_join_scan` | 2.37ms | 3.71ms | 1.6× | 2.8% | PASS |
| mem_reads | `types_table_scan` | 747.75ms | 801.35ms | 1.1× | 1.0% | PASS |
| mem_reads | `table_scan` | 861.21ms | 888.07ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_read_only` | 69.51ms | 76.02ms | 1.1× | 1.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 100.46ms | 159.22ms | 1.6× | 1.5% | PASS |
| mem_writes | `oltp_insert` | 9.34ms | 17.65ms | 1.9× | 2.6% | PASS |
| mem_writes | `oltp_update_index` | 35.38ms | 69.37ms | 2.0× | 2.0% | PASS |
| mem_writes | `oltp_update_non_index` | 23.05ms | 41.82ms | 1.8× | 2.0% | PASS |
| mem_writes | `oltp_delete_insert` | 30.83ms | 50.29ms | 1.6× | 2.0% | PASS |
| mem_writes | `oltp_write_only` | 15.39ms | 32.47ms | 2.1× | 1.7% | PASS |
| mem_writes | `types_delete_insert` | 16.27ms | 26.00ms | 1.6× | 2.1% | PASS |
| mem_writes | `oltp_read_write` | 44.41ms | 74.67ms | 1.7× | 1.9% | PASS |
| file_reads | `oltp_point_select` | 36.82ms | 22.27ms | 0.6× | 1.7% | PASS |
| file_reads | `oltp_range_select` | 10.60ms | 8.54ms | 0.8× | 2.0% | PASS |
| file_reads | `oltp_sum_range` | 9.93ms | 8.34ms | 0.8× | 1.9% | PASS |
| file_reads | `oltp_order_range` | 2.21ms | 2.16ms | 1.0× | 1.7% | PASS |
| file_reads | `oltp_distinct_range` | 2.90ms | 2.84ms | 1.0× | 1.7% | PASS |
| file_reads | `oltp_index_scan` | 5.17ms | 4.31ms | 0.8× | 2.7% | PASS |
| file_reads | `select_random_points` | 11.33ms | 9.92ms | 0.9× | 2.7% | PASS |
| file_reads | `select_random_ranges` | 4.52ms | 3.10ms | 0.7× | 2.5% | PASS |
| file_reads | `covering_index_scan` | 4.87ms | 3.42ms | 0.7× | 2.1% | PASS |
| file_reads | `groupby_scan` | 21.86ms | 23.31ms | 1.1× | 1.7% | PASS |
| file_reads | `index_join` | 5.51ms | 6.43ms | 1.2× | 2.5% | PASS |
| file_reads | `index_join_scan` | 2.72ms | 3.82ms | 1.4× | 5.0% | PASS |
| file_reads | `types_table_scan` | 753.40ms | 802.38ms | 1.1× | 0.6% | PASS |
| file_reads | `table_scan` | 847.30ms | 878.55ms | 1.0× | 0.8% | PASS |
| file_reads | `oltp_read_only` | 96.18ms | 81.03ms | 0.8× | 1.2% | PASS |
| file_writes | `oltp_bulk_insert` | 136.17ms | 198.57ms | 1.5× | 3.2% | PASS |
| file_writes | `oltp_insert` | 19.75ms | 28.46ms | 1.4× | 1.0% | PASS |
| file_writes | `oltp_update_index` | 115.28ms | 116.61ms | 1.0× | 4.4% | PASS |
| file_writes | `oltp_update_non_index` | 90.81ms | 78.75ms | 0.9× | 4.4% | PASS |
| file_writes | `oltp_delete_insert` | 100.63ms | 97.97ms | 1.0× | 3.3% | PASS |
| file_writes | `oltp_write_only` | 66.20ms | 66.68ms | 1.0× | 5.8% | PASS |
| file_writes | `types_delete_insert` | 55.11ms | 44.10ms | 0.8× | 8.9% | PASS |
| file_writes | `oltp_read_write` | 96.09ms | 108.24ms | 1.1× | 4.5% | PASS |
| ac_reads | `oltp_point_select` | 21.89ms | 22.13ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_range_select` | 9.03ms | 8.50ms | 0.9× | 1.8% | PASS |
| ac_reads | `oltp_sum_range` | 8.45ms | 8.35ms | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_order_range` | 2.09ms | 2.15ms | 1.0× | 2.7% | PASS |
| ac_reads | `oltp_distinct_range` | 2.76ms | 2.82ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_index_scan` | 3.81ms | 4.32ms | 1.1× | 2.8% | PASS |
| ac_reads | `select_random_points` | 9.93ms | 9.83ms | 1.0× | 3.1% | PASS |
| ac_reads | `select_random_ranges` | 3.25ms | 3.08ms | 0.9× | 3.2% | PASS |
| ac_reads | `covering_index_scan` | 3.46ms | 3.42ms | 1.0× | 2.4% | PASS |
| ac_reads | `groupby_scan` | 21.31ms | 22.90ms | 1.1× | 1.4% | PASS |
| ac_reads | `index_join` | 4.74ms | 6.29ms | 1.3× | 2.3% | PASS |
| ac_reads | `index_join_scan` | 2.50ms | 3.69ms | 1.5× | 4.4% | PASS |
| ac_reads | `types_table_scan` | 746.36ms | 796.91ms | 1.1× | 0.9% | PASS |
| ac_reads | `table_scan` | 850.84ms | 880.20ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_read_only` | 78.34ms | 81.49ms | 1.0× | 1.5% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 32.98ms | 84.54ms | 2.6× | 4.2% | PASS |
| ac_writes | `oltp_insert_ac` | 34.55ms | 95.01ms | 2.7× | 3.0% | PASS |
| ac_writes | `oltp_update_index_ac` | 36.06ms | 99.73ms | 2.8× | 2.9% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 33.30ms | 89.55ms | 2.7× | 3.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 34.92ms | 97.28ms | 2.8× | 3.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 35.02ms | 96.18ms | 2.7× | 3.9% | PASS |
| ac_writes | `types_delete_insert_ac` | 32.75ms | 96.34ms | 2.9× | 5.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 37.90ms | 101.34ms | 2.7× | 3.7% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 22.23ms | 22.05ms | 1.0× | 2.9% | PASS |
| mem_reads | `oltp_range_select` | 10.76ms | 8.56ms | 0.8× | 3.4% | PASS |
| mem_reads | `oltp_sum_range` | 10.24ms | 8.75ms | 0.9× | 4.1% | PASS |
| mem_reads | `oltp_order_range` | 2.21ms | 1.92ms | 0.9× | 2.3% | PASS |
| mem_reads | `oltp_distinct_range` | 2.71ms | 2.42ms | 0.9× | 2.3% | PASS |
| mem_reads | `oltp_index_scan` | 2.40ms | 3.67ms | 1.5× | 2.4% | PASS |
| mem_reads | `select_random_points` | 15.72ms | 13.71ms | 0.9× | 5.2% | PASS |
| mem_reads | `select_random_ranges` | 2.30ms | 3.31ms | 1.4× | 3.0% | PASS |
| mem_reads | `covering_index_scan` | 2.23ms | 2.64ms | 1.2× | 2.1% | PASS |
| mem_reads | `groupby_scan` | 21.67ms | 20.29ms | 0.9× | 2.2% | PASS |
| mem_reads | `index_join` | 7.80ms | 5.34ms | 0.7× | 2.6% | PASS |
| mem_reads | `index_join_scan` | 2.34ms | 4.32ms | 1.8× | 5.7% | PASS |
| mem_reads | `types_table_scan` | 686.59ms | 728.60ms | 1.1× | 1.1% | PASS |
| mem_reads | `table_scan` | 787.81ms | 819.66ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_read_only` | 79.14ms | 73.21ms | 0.9× | 1.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 134.79ms | 206.68ms | 1.5× | 1.8% | PASS |
| mem_writes | `oltp_insert` | 10.37ms | 23.61ms | 2.3× | 1.8% | PASS |
| mem_writes | `oltp_update_index` | 42.41ms | 91.86ms | 2.2× | 1.7% | PASS |
| mem_writes | `oltp_update_non_index` | 33.28ms | 55.62ms | 1.7× | 2.1% | PASS |
| mem_writes | `oltp_delete_insert` | 35.15ms | 67.55ms | 1.9× | 1.9% | PASS |
| mem_writes | `oltp_write_only` | 18.50ms | 41.27ms | 2.2× | 1.7% | PASS |
| mem_writes | `types_delete_insert` | 25.95ms | 36.02ms | 1.4× | 2.8% | PASS |
| mem_writes | `oltp_read_write` | 61.69ms | 88.16ms | 1.4× | 3.8% | PASS |
| file_reads | `oltp_point_select` | 75.82ms | 36.01ms | 0.5× | 1.8% | PASS |
| file_reads | `oltp_range_select` | 16.41ms | 10.11ms | 0.6× | 3.1% | PASS |
| file_reads | `oltp_sum_range` | 15.91ms | 10.00ms | 0.6× | 3.2% | PASS |
| file_reads | `oltp_order_range` | 2.95ms | 2.21ms | 0.8× | 2.1% | PASS |
| file_reads | `oltp_distinct_range` | 3.42ms | 2.65ms | 0.8× | 1.4% | PASS |
| file_reads | `oltp_index_scan` | 8.08ms | 5.35ms | 0.7× | 2.4% | PASS |
| file_reads | `select_random_points` | 20.63ms | 14.32ms | 0.7× | 3.6% | PASS |
| file_reads | `select_random_ranges` | 7.67ms | 4.74ms | 0.6× | 1.4% | PASS |
| file_reads | `covering_index_scan` | 8.12ms | 4.38ms | 0.5× | 3.8% | PASS |
| file_reads | `groupby_scan` | 22.08ms | 20.54ms | 0.9× | 2.4% | PASS |
| file_reads | `index_join` | 10.95ms | 6.83ms | 0.6× | 5.8% | PASS |
| file_reads | `index_join_scan` | 3.44ms | 4.46ms | 1.3× | 4.1% | PASS |
| file_reads | `types_table_scan` | 678.18ms | 718.80ms | 1.1× | 1.2% | PASS |
| file_reads | `table_scan` | 784.88ms | 809.52ms | 1.0× | 1.3% | PASS |
| file_reads | `oltp_read_only` | 151.85ms | 90.23ms | 0.6× | 1.6% | PASS |
| file_writes | `oltp_bulk_insert` | 217.76ms | 277.43ms | 1.3× | 8.1% | PASS |
| file_writes | `oltp_insert` | 19.89ms | 47.45ms | 2.4× | 9.5% | FAIL |
| file_writes | `oltp_update_index` | 152.85ms | 168.93ms | 1.1× | 4.2% | PASS |
| file_writes | `oltp_update_non_index` | 133.03ms | 112.18ms | 0.8× | 3.4% | PASS |
| file_writes | `oltp_delete_insert` | 166.91ms | 133.88ms | 0.8× | 4.1% | PASS |
| file_writes | `oltp_write_only` | 111.26ms | 97.89ms | 0.9× | 4.9% | PASS |
| file_writes | `types_delete_insert` | 132.86ms | 68.98ms | 0.5× | 7.4% | PASS |
| file_writes | `oltp_read_write` | 151.09ms | 138.13ms | 0.9× | 4.1% | PASS |
| ac_reads | `oltp_point_select` | 39.58ms | 34.92ms | 0.9× | 2.2% | PASS |
| ac_reads | `oltp_range_select` | 12.50ms | 9.71ms | 0.8× | 2.7% | PASS |
| ac_reads | `oltp_sum_range` | 12.16ms | 9.84ms | 0.8× | 3.0% | PASS |
| ac_reads | `oltp_order_range` | 2.50ms | 2.14ms | 0.9× | 2.1% | PASS |
| ac_reads | `oltp_distinct_range` | 3.04ms | 2.63ms | 0.9× | 1.7% | PASS |
| ac_reads | `oltp_index_scan` | 4.59ms | 5.38ms | 1.2× | 3.3% | PASS |
| ac_reads | `select_random_points` | 17.44ms | 14.85ms | 0.9× | 4.1% | PASS |
| ac_reads | `select_random_ranges` | 4.18ms | 4.74ms | 1.1× | 2.3% | PASS |
| ac_reads | `covering_index_scan` | 4.44ms | 4.40ms | 1.0× | 3.7% | PASS |
| ac_reads | `groupby_scan` | 21.96ms | 20.82ms | 0.9× | 1.3% | PASS |
| ac_reads | `index_join` | 9.38ms | 6.85ms | 0.7× | 4.4% | PASS |
| ac_reads | `index_join_scan` | 3.07ms | 4.44ms | 1.4× | 3.7% | PASS |
| ac_reads | `types_table_scan` | 684.49ms | 726.44ms | 1.1× | 1.0% | PASS |
| ac_reads | `table_scan` | 809.51ms | 836.53ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_read_only` | 105.34ms | 93.24ms | 0.9× | 1.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.68ms | 51.98ms | 2.4× | 6.0% | PASS |
| ac_writes | `oltp_insert_ac` | 22.87ms | 57.86ms | 2.5× | 5.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 22.89ms | 68.54ms | 3.0× | 7.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.31ms | 54.58ms | 2.7× | 5.0% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.71ms | 62.80ms | 2.8× | 6.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 22.34ms | 60.06ms | 2.7× | 4.3% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.96ms | 57.41ms | 2.7× | 6.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 25.98ms | 64.47ms | 2.5× | 5.4% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 35.07ms | 37.98ms | 1.1× | 2.5% | PASS |
| mem_reads | `oltp_range_select` | 16.52ms | 14.22ms | 0.9× | 2.8% | PASS |
| mem_reads | `oltp_sum_range` | 16.14ms | 13.89ms | 0.9× | 4.6% | PASS |
| mem_reads | `oltp_order_range` | 3.41ms | 3.27ms | 1.0× | 1.6% | PASS |
| mem_reads | `oltp_distinct_range` | 4.35ms | 4.40ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 3.96ms | 6.10ms | 1.5× | 2.0% | PASS |
| mem_reads | `select_random_points` | 21.97ms | 20.79ms | 0.9× | 3.8% | PASS |
| mem_reads | `select_random_ranges` | 3.55ms | 5.42ms | 1.5× | 3.1% | PASS |
| mem_reads | `covering_index_scan` | 4.19ms | 4.63ms | 1.1× | 2.5% | PASS |
| mem_reads | `groupby_scan` | 33.88ms | 35.59ms | 1.1× | 0.8% | PASS |
| mem_reads | `index_join` | 10.19ms | 9.21ms | 0.9× | 2.8% | PASS |
| mem_reads | `index_join_scan` | 3.82ms | 5.43ms | 1.4× | 1.7% | PASS |
| mem_reads | `types_table_scan` | 1.13s | 1.23s | 1.1× | 2.5% | PASS |
| mem_reads | `table_scan` | 1.25s | 1.32s | 1.1× | 2.7% | PASS |
| mem_reads | `oltp_read_only` | 139.25ms | 139.45ms | 1.0× | 1.4% | PASS |
| mem_writes | `oltp_bulk_insert` | 238.19ms | 372.24ms | 1.6× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 18.18ms | 40.23ms | 2.2× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 70.74ms | 154.34ms | 2.2× | 5.0% | PASS |
| mem_writes | `oltp_update_non_index` | 50.87ms | 91.33ms | 1.8× | 4.3% | PASS |
| mem_writes | `oltp_delete_insert` | 52.44ms | 108.22ms | 2.1× | 1.7% | PASS |
| mem_writes | `oltp_write_only` | 27.67ms | 65.40ms | 2.4× | 1.3% | FAIL |
| mem_writes | `types_delete_insert` | 38.03ms | 57.12ms | 1.5× | 2.3% | PASS |
| mem_writes | `oltp_read_write` | 110.06ms | 155.02ms | 1.4× | 4.1% | PASS |
| file_reads | `oltp_point_select` | 105.29ms | 55.53ms | 0.5× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 24.21ms | 16.07ms | 0.7× | 2.8% | PASS |
| file_reads | `oltp_sum_range` | 22.59ms | 15.68ms | 0.7× | 2.3% | PASS |
| file_reads | `oltp_order_range` | 4.11ms | 3.48ms | 0.8× | 2.1% | PASS |
| file_reads | `oltp_distinct_range` | 5.18ms | 4.66ms | 0.9× | 1.4% | PASS |
| file_reads | `oltp_index_scan` | 11.57ms | 8.35ms | 0.7× | 2.2% | PASS |
| file_reads | `select_random_points` | 32.89ms | 23.82ms | 0.7× | 3.9% | PASS |
| file_reads | `select_random_ranges` | 10.58ms | 7.17ms | 0.7× | 1.7% | PASS |
| file_reads | `covering_index_scan` | 11.22ms | 6.58ms | 0.6× | 1.0% | PASS |
| file_reads | `groupby_scan` | 35.31ms | 36.04ms | 1.0× | 1.0% | PASS |
| file_reads | `index_join` | 15.36ms | 11.22ms | 0.7× | 4.4% | PASS |
| file_reads | `index_join_scan` | 4.73ms | 5.75ms | 1.2× | 1.5% | PASS |
| file_reads | `types_table_scan` | 1.12s | 1.23s | 1.1× | 3.7% | PASS |
| file_reads | `table_scan` | 1.21s | 1.30s | 1.1× | 1.1% | PASS |
| file_reads | `oltp_read_only` | 259.79ms | 171.39ms | 0.7× | 1.5% | PASS |
| file_writes | `oltp_bulk_insert` | 257.87ms | 390.61ms | 1.5× | 1.2% | PASS |
| file_writes | `oltp_insert` | 25.39ms | 47.28ms | 1.9× | 1.5% | PASS |
| file_writes | `oltp_update_index` | 96.84ms | 161.38ms | 1.7× | 1.6% | PASS |
| file_writes | `oltp_update_non_index` | 90.88ms | 105.37ms | 1.2× | 7.4% | PASS |
| file_writes | `oltp_delete_insert` | 95.00ms | 127.32ms | 1.3× | 2.7% | PASS |
| file_writes | `oltp_write_only` | 59.09ms | 77.67ms | 1.3× | 2.2% | PASS |
| file_writes | `types_delete_insert` | 64.83ms | 65.23ms | 1.0× | 2.1% | PASS |
| file_writes | `oltp_read_write` | 142.74ms | 165.09ms | 1.2× | 3.2% | PASS |
| ac_reads | `oltp_point_select` | 61.51ms | 56.94ms | 0.9× | 3.1% | PASS |
| ac_reads | `oltp_range_select` | 19.86ms | 16.15ms | 0.8× | 2.0% | PASS |
| ac_reads | `oltp_sum_range` | 18.05ms | 15.57ms | 0.9× | 1.9% | PASS |
| ac_reads | `oltp_order_range` | 3.74ms | 3.48ms | 0.9× | 1.9% | PASS |
| ac_reads | `oltp_distinct_range` | 4.70ms | 4.64ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_index_scan` | 6.87ms | 8.38ms | 1.2× | 3.6% | PASS |
| ac_reads | `select_random_points` | 27.89ms | 23.89ms | 0.9× | 5.2% | PASS |
| ac_reads | `select_random_ranges` | 5.96ms | 7.15ms | 1.2× | 2.1% | PASS |
| ac_reads | `covering_index_scan` | 6.81ms | 6.61ms | 1.0× | 1.6% | PASS |
| ac_reads | `groupby_scan` | 34.92ms | 36.03ms | 1.0× | 1.0% | PASS |
| ac_reads | `index_join` | 13.12ms | 11.06ms | 0.8× | 4.0% | PASS |
| ac_reads | `index_join_scan` | 4.30ms | 5.73ms | 1.3× | 1.6% | PASS |
| ac_reads | `types_table_scan` | 1.15s | 1.24s | 1.1× | 2.0% | PASS |
| ac_reads | `table_scan` | 1.21s | 1.31s | 1.1× | 1.5% | PASS |
| ac_reads | `oltp_read_only` | 178.96ms | 167.01ms | 0.9× | 2.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.92ms | 58.55ms | 2.7× | 6.2% | PASS |
| ac_writes | `oltp_insert_ac` | 25.32ms | 74.12ms | 2.9× | 6.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.41ms | 82.74ms | 3.3× | 7.0% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.93ms | 66.79ms | 3.2× | 9.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.64ms | 77.20ms | 3.0× | 5.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.24ms | 76.19ms | 3.0× | 8.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.78ms | 69.06ms | 3.0× | 5.7% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.29ms | 83.43ms | 2.7× | 7.5% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.32ms | 24.42ms | 1.2× | 1.2% | PASS |
| mem_reads | `oltp_range_select` | 13.74ms | 13.57ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_sum_range` | 13.26ms | 13.13ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_order_range` | 2.56ms | 2.60ms | 1.0× | 2.4% | PASS |
| mem_reads | `oltp_distinct_range` | 3.18ms | 3.24ms | 1.0× | 1.7% | PASS |
| mem_reads | `oltp_index_scan` | 3.12ms | 4.16ms | 1.3× | 2.5% | PASS |
| mem_reads | `select_random_points` | 18.64ms | 22.06ms | 1.2× | 0.9% | PASS |
| mem_reads | `select_random_ranges` | 4.99ms | 5.82ms | 1.2× | 1.6% | PASS |
| mem_reads | `covering_index_scan` | 2.43ms | 2.78ms | 1.1× | 2.1% | PASS |
| mem_reads | `groupby_scan` | 24.47ms | 26.67ms | 1.1× | 0.3% | PASS |
| mem_reads | `index_join` | 5.57ms | 7.62ms | 1.4× | 1.5% | PASS |
| mem_reads | `index_join_scan` | 2.85ms | 4.46ms | 1.6× | 4.2% | PASS |
| mem_reads | `types_table_scan` | 772.17ms | 824.22ms | 1.1× | 1.4% | PASS |
| mem_reads | `table_scan` | 876.93ms | 884.16ms | 1.0× | 2.6% | PASS |
| mem_reads | `oltp_read_only` | 94.45ms | 102.72ms | 1.1× | 2.4% | PASS |
| mem_writes | `oltp_bulk_insert` | 134.72ms | 190.25ms | 1.4× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 11.35ms | 20.72ms | 1.8× | 1.4% | PASS |
| mem_writes | `oltp_update_index` | 44.81ms | 86.46ms | 1.9× | 1.7% | PASS |
| mem_writes | `oltp_update_non_index` | 31.00ms | 53.86ms | 1.7× | 1.6% | PASS |
| mem_writes | `oltp_delete_insert` | 31.95ms | 60.92ms | 1.9× | 1.9% | PASS |
| mem_writes | `oltp_write_only` | 17.88ms | 38.12ms | 2.1× | 2.1% | PASS |
| mem_writes | `types_delete_insert` | 20.39ms | 33.05ms | 1.6× | 1.3% | PASS |
| mem_writes | `oltp_read_write` | 62.25ms | 98.25ms | 1.6× | 1.8% | PASS |
| file_reads | `oltp_point_select` | 42.08ms | 29.31ms | 0.7× | 1.4% | PASS |
| file_reads | `oltp_range_select` | 16.12ms | 14.43ms | 0.9× | 2.0% | PASS |
| file_reads | `oltp_sum_range` | 15.63ms | 13.79ms | 0.9× | 1.9% | PASS |
| file_reads | `oltp_order_range` | 2.83ms | 2.78ms | 1.0× | 2.6% | PASS |
| file_reads | `oltp_distinct_range` | 3.54ms | 3.44ms | 1.0× | 2.8% | PASS |
| file_reads | `oltp_index_scan` | 5.62ms | 5.01ms | 0.9× | 2.8% | PASS |
| file_reads | `select_random_points` | 21.23ms | 23.38ms | 1.1× | 1.3% | PASS |
| file_reads | `select_random_ranges` | 7.36ms | 6.47ms | 0.9× | 1.9% | PASS |
| file_reads | `covering_index_scan` | 4.82ms | 3.54ms | 0.7× | 2.5% | PASS |
| file_reads | `groupby_scan` | 24.81ms | 26.93ms | 1.1× | 2.2% | PASS |
| file_reads | `index_join` | 6.88ms | 8.28ms | 1.2× | 3.4% | PASS |
| file_reads | `index_join_scan` | 3.28ms | 4.84ms | 1.5× | 3.7% | PASS |
| file_reads | `types_table_scan` | 778.97ms | 825.02ms | 1.1× | 1.8% | PASS |
| file_reads | `table_scan` | 912.78ms | 911.92ms | 1.0× | 3.7% | PASS |
| file_reads | `oltp_read_only` | 123.56ms | 111.84ms | 0.9× | 2.2% | PASS |
| file_writes | `oltp_bulk_insert` | 189.51ms | 260.66ms | 1.4× | 3.0% | PASS |
| file_writes | `oltp_insert` | 27.66ms | 41.87ms | 1.5× | 2.6% | PASS |
| file_writes | `oltp_update_index` | 149.67ms | 155.75ms | 1.0× | 2.4% | PASS |
| file_writes | `oltp_update_non_index` | 123.64ms | 108.38ms | 0.9× | 2.6% | PASS |
| file_writes | `oltp_delete_insert` | 123.16ms | 121.49ms | 1.0× | 2.1% | PASS |
| file_writes | `oltp_write_only` | 91.39ms | 87.34ms | 1.0× | 1.8% | PASS |
| file_writes | `types_delete_insert` | 80.42ms | 67.96ms | 0.8× | 2.8% | PASS |
| file_writes | `oltp_read_write` | 135.16ms | 147.15ms | 1.1× | 1.9% | PASS |
| ac_reads | `oltp_point_select` | 27.65ms | 29.50ms | 1.1× | 1.0% | PASS |
| ac_reads | `oltp_range_select` | 14.72ms | 14.11ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_sum_range` | 14.24ms | 13.58ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_order_range` | 2.63ms | 2.72ms | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_distinct_range` | 3.35ms | 3.38ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_index_scan` | 4.18ms | 4.92ms | 1.2× | 2.9% | PASS |
| ac_reads | `select_random_points` | 19.56ms | 22.81ms | 1.2× | 1.2% | PASS |
| ac_reads | `select_random_ranges` | 5.80ms | 6.34ms | 1.1× | 4.5% | PASS |
| ac_reads | `covering_index_scan` | 3.39ms | 3.47ms | 1.0× | 2.6% | PASS |
| ac_reads | `groupby_scan` | 24.17ms | 26.23ms | 1.1× | 0.9% | PASS |
| ac_reads | `index_join` | 6.24ms | 8.30ms | 1.3× | 2.4% | PASS |
| ac_reads | `index_join_scan` | 3.15ms | 4.81ms | 1.5× | 4.3% | PASS |
| ac_reads | `types_table_scan` | 770.20ms | 809.65ms | 1.1× | 1.9% | PASS |
| ac_reads | `table_scan` | 898.71ms | 888.80ms | 1.0× | 5.4% | PASS |
| ac_reads | `oltp_read_only` | 103.71ms | 110.06ms | 1.1× | 1.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 32.33ms | 82.23ms | 2.5× | 3.7% | PASS |
| ac_writes | `oltp_insert_ac` | 34.98ms | 94.46ms | 2.7× | 4.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 36.51ms | 103.30ms | 2.8× | 7.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 33.12ms | 90.45ms | 2.7× | 4.0% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 35.34ms | 96.08ms | 2.7× | 3.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 34.76ms | 96.71ms | 2.8× | 4.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 33.18ms | 92.36ms | 2.8× | 4.1% | PASS |
| ac_writes | `oltp_read_write_ac` | 38.26ms | 106.11ms | 2.8× | 5.5% | PASS |

</details>

</details>

## Version-control latency

Wall time: 1m 25s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 51.33ms | 130.00ms | 39.5% | 0.5% | PASS |
| `status_dirty_many_tables` | 54.32ms | 130.00ms | 41.8% | 0.8% | PASS |
| `diff_regular_working_one_table` | 48.77ms | 120.00ms | 40.6% | 1.3% | PASS |
| `diff_regular_working_many_tables` | 56.94ms | 140.00ms | 40.7% | 2.6% | PASS |
| `diff_stat_working_many_tables` | 56.86ms | 140.00ms | 40.6% | 0.8% | PASS |
| `diff_schema_working_many_tables` | 59.78ms | 140.00ms | 42.7% | 5.8% | PASS |
| `branch_list_many_branches` | 12.27ms | 35.00ms | 35.1% | 1.6% | PASS |
| `branch_create_delete` | 14.38ms | 40.00ms | 36.0% | 2.2% | PASS |
| `checkout_branch_clean` | 82.05ms | 150.00ms | 54.7% | 0.7% | PASS |
| `merge_data_no_conflicts` | 25.42ms | 50.00ms | 50.8% | 29.8% | PASS |
| `merge_schema_no_conflicts` | 13.00ms | 35.00ms | 37.2% | 1.9% | PASS |
| `merge_data_conflicts` | 17.57ms | 180.00ms | 9.8% | 0.9% | PASS |
| `merge_data_conflicts_with_resolve` | 17.52ms | 180.00ms | 9.7% | 0.9% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
