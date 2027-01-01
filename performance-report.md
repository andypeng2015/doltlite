# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2027-01-01 19:03 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261220.41.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/53174565128)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.45s | 8.81s | 1.0× | 1.6% | **PASS** |
| Writes | 1.58s | 2.65s | 1.7× | 1.2% | **PASS** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.94s | 8.95s | 1.0× | 1.6% | **PASS** |
| Writes | 3.50s | 3.85s | 1.1× | 2.2% | **FAIL** |
| Autocommit writes | 741.48ms | 2.16s | 2.9× | 6.0% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 2.18s | 2.19s | 1.0× | 2.1% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.92s | 2.03s | 1.1× | 0.9% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.86s | 1.90s | 1.0× | 2.0% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 2.50s | 2.70s | 1.1× | 1.3% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 346.17ms | 574.34ms | 1.7× | 1.5% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 388.67ms | 660.41ms | 1.7× | 1.0% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 367.39ms | 626.76ms | 1.7× | 2.8% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 479.55ms | 793.41ms | 1.7× | 0.9% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 2.27s | 2.21s | 1.0× | 1.4% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.03s | 2.06s | 1.0× | 1.6% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.05s | 1.95s | 1.0× | 2.6% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.60s | 2.73s | 1.0× | 1.3% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 966.09ms | 935.99ms | 1.0× | 18.6% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 502.59ms | 727.51ms | 1.4× | 1.2% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 990.60ms | 1.01s | 1.0× | 3.2% | **FAIL** |
| File-backed | Writes | compositepk | 8 | 55 | 1.04s | 1.18s | 1.1× | 1.9% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 2.25s | 2.25s | 1.0× | 1.2% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.95s | 2.03s | 1.0× | 1.2% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.73s | 1.80s | 1.0× | 2.4% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 2.53s | 2.72s | 1.1× | 1.3% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 186.49ms | 661.10ms | 3.5× | 31.9% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 83.44ms | 293.28ms | 3.5× | 5.8% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 219.59ms | 496.85ms | 2.3× | 6.2% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 251.95ms | 711.29ms | 2.8× | 4.3% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.29ms | 22.40ms | 1.1× | 2.3% | PASS |
| mem_reads | `oltp_range_select` | 9.75ms | 8.99ms | 0.9× | 2.4% | PASS |
| mem_reads | `oltp_sum_range` | 8.32ms | 8.79ms | 1.1× | 2.2% | PASS |
| mem_reads | `oltp_order_range` | 2.23ms | 2.30ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 3.01ms | 3.17ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.21ms | 4.23ms | 1.3× | 1.3% | PASS |
| mem_reads | `select_random_points` | 10.05ms | 9.50ms | 0.9× | 3.6% | PASS |
| mem_reads | `select_random_ranges` | 2.76ms | 3.19ms | 1.2× | 1.9% | PASS |
| mem_reads | `covering_index_scan` | 3.32ms | 3.54ms | 1.1× | 2.1% | PASS |
| mem_reads | `groupby_scan` | 24.88ms | 27.30ms | 1.1× | 0.6% | PASS |
| mem_reads | `index_join` | 4.60ms | 6.18ms | 1.3× | 1.9% | PASS |
| mem_reads | `index_join_scan` | 2.89ms | 3.91ms | 1.4× | 2.7% | PASS |
| mem_reads | `types_table_scan` | 946.58ms | 962.49ms | 1.0× | 1.1% | PASS |
| mem_reads | `table_scan` | 1.05s | 1.03s | 1.0× | 3.1% | PASS |
| mem_reads | `oltp_read_only` | 84.54ms | 90.73ms | 1.1× | 2.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 133.69ms | 207.31ms | 1.6× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 11.70ms | 21.69ms | 1.9× | 0.6% | PASS |
| mem_writes | `oltp_update_index` | 41.44ms | 77.53ms | 1.9× | 2.9% | PASS |
| mem_writes | `oltp_update_non_index` | 29.32ms | 48.28ms | 1.6× | 1.8% | PASS |
| mem_writes | `oltp_delete_insert` | 36.51ms | 59.91ms | 1.6× | 1.6% | PASS |
| mem_writes | `oltp_write_only` | 19.37ms | 41.29ms | 2.1× | 1.4% | PASS |
| mem_writes | `types_delete_insert` | 20.98ms | 31.75ms | 1.5× | 1.5% | PASS |
| mem_writes | `oltp_read_write` | 53.17ms | 86.59ms | 1.6× | 2.5% | PASS |
| file_reads | `oltp_point_select` | 86.89ms | 38.25ms | 0.4× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 16.53ms | 10.63ms | 0.6× | 1.9% | PASS |
| file_reads | `oltp_sum_range` | 15.24ms | 10.51ms | 0.7× | 0.9% | PASS |
| file_reads | `oltp_order_range` | 3.04ms | 2.53ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_distinct_range` | 3.79ms | 3.35ms | 0.9× | 0.7% | PASS |
| file_reads | `oltp_index_scan` | 10.46ms | 6.01ms | 0.6× | 1.4% | PASS |
| file_reads | `select_random_points` | 16.70ms | 11.11ms | 0.7× | 2.1% | PASS |
| file_reads | `select_random_ranges` | 9.74ms | 4.87ms | 0.5× | 0.7% | PASS |
| file_reads | `covering_index_scan` | 10.74ms | 5.37ms | 0.5× | 1.0% | PASS |
| file_reads | `groupby_scan` | 25.60ms | 27.53ms | 1.1× | 0.9% | PASS |
| file_reads | `index_join` | 8.76ms | 7.77ms | 0.9× | 2.5% | PASS |
| file_reads | `index_join_scan` | 3.60ms | 4.11ms | 1.1× | 2.0% | PASS |
| file_reads | `types_table_scan` | 875.39ms | 943.42ms | 1.1× | 1.7% | PASS |
| file_reads | `table_scan` | 1.00s | 1.02s | 1.0× | 1.9% | PASS |
| file_reads | `oltp_read_only` | 182.52ms | 114.65ms | 0.6× | 1.5% | PASS |
| file_writes | `oltp_bulk_insert` | 184.23ms | 256.27ms | 1.4× | 7.6% | PASS |
| file_writes | `oltp_insert` | 29.79ms | 34.41ms | 1.2× | 7.2% | PASS |
| file_writes | `oltp_update_index` | 160.28ms | 144.30ms | 0.9× | 15.8% | PASS |
| file_writes | `oltp_update_non_index` | 117.70ms | 98.26ms | 0.8× | 9.3% | PASS |
| file_writes | `oltp_delete_insert` | 128.75ms | 114.41ms | 0.9× | 21.5% | PASS |
| file_writes | `oltp_write_only` | 103.52ms | 82.56ms | 0.8× | 24.0% | PASS |
| file_writes | `types_delete_insert` | 76.53ms | 65.88ms | 0.9× | 24.0% | PASS |
| file_writes | `oltp_read_write` | 165.29ms | 139.89ms | 0.8× | 24.5% | PASS |
| ac_reads | `oltp_point_select` | 42.15ms | 40.03ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_range_select` | 12.49ms | 10.98ms | 0.9× | 1.7% | PASS |
| ac_reads | `oltp_sum_range` | 11.04ms | 10.77ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_order_range` | 2.62ms | 2.53ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_distinct_range` | 3.35ms | 3.36ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_index_scan` | 5.69ms | 6.01ms | 1.1× | 0.9% | PASS |
| ac_reads | `select_random_points` | 11.74ms | 11.04ms | 0.9× | 2.6% | PASS |
| ac_reads | `select_random_ranges` | 5.01ms | 4.84ms | 1.0× | 0.8% | PASS |
| ac_reads | `covering_index_scan` | 5.89ms | 5.30ms | 0.9× | 1.0% | PASS |
| ac_reads | `groupby_scan` | 25.02ms | 27.46ms | 1.1× | 0.8% | PASS |
| ac_reads | `index_join` | 6.25ms | 7.75ms | 1.2× | 2.0% | PASS |
| ac_reads | `index_join_scan` | 3.21ms | 4.29ms | 1.3× | 2.9% | PASS |
| ac_reads | `types_table_scan` | 930.63ms | 956.61ms | 1.0× | 1.2% | PASS |
| ac_reads | `table_scan` | 1.07s | 1.04s | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_read_only` | 117.25ms | 115.26ms | 1.0× | 1.2% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 19.61ms | 70.75ms | 3.6× | 43.5% | PASS |
| ac_writes | `oltp_insert_ac` | 27.52ms | 112.52ms | 4.1× | 72.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 23.33ms | 97.34ms | 4.2× | 35.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 19.77ms | 62.39ms | 3.2× | 11.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.60ms | 74.14ms | 3.3× | 23.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.58ms | 74.23ms | 3.0× | 21.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.19ms | 72.57ms | 3.6× | 28.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 28.88ms | 97.16ms | 3.4× | 48.7% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.75ms | 24.43ms | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_range_select` | 12.34ms | 9.88ms | 0.8× | 0.9% | PASS |
| mem_reads | `oltp_sum_range` | 12.40ms | 9.62ms | 0.8× | 0.7% | PASS |
| mem_reads | `oltp_order_range` | 2.47ms | 2.28ms | 0.9× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 3.17ms | 3.01ms | 0.9× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 2.89ms | 4.46ms | 1.5× | 1.3% | PASS |
| mem_reads | `select_random_points` | 18.41ms | 16.80ms | 0.9× | 0.9% | PASS |
| mem_reads | `select_random_ranges` | 2.44ms | 3.75ms | 1.5× | 1.1% | PASS |
| mem_reads | `covering_index_scan` | 2.60ms | 3.05ms | 1.2× | 0.9% | PASS |
| mem_reads | `groupby_scan` | 24.53ms | 24.61ms | 1.0× | 0.5% | PASS |
| mem_reads | `index_join` | 9.67ms | 7.00ms | 0.7× | 1.3% | PASS |
| mem_reads | `index_join_scan` | 2.87ms | 4.90ms | 1.7× | 1.4% | PASS |
| mem_reads | `types_table_scan` | 796.27ms | 866.84ms | 1.1× | 0.7% | PASS |
| mem_reads | `table_scan` | 910.15ms | 954.94ms | 1.0× | 2.2% | PASS |
| mem_reads | `oltp_read_only` | 96.06ms | 92.47ms | 1.0× | 0.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 140.47ms | 218.11ms | 1.6× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 11.36ms | 25.20ms | 2.2× | 0.6% | PASS |
| mem_writes | `oltp_update_index` | 48.68ms | 106.27ms | 2.2× | 1.2% | PASS |
| mem_writes | `oltp_update_non_index` | 34.89ms | 61.44ms | 1.8× | 1.1% | PASS |
| mem_writes | `oltp_delete_insert` | 39.18ms | 72.23ms | 1.8× | 1.2% | PASS |
| mem_writes | `oltp_write_only` | 20.40ms | 43.05ms | 2.1× | 1.0% | PASS |
| mem_writes | `types_delete_insert` | 27.23ms | 36.95ms | 1.4× | 0.9% | PASS |
| mem_writes | `oltp_read_write` | 66.45ms | 97.18ms | 1.5× | 1.0% | PASS |
| file_reads | `oltp_point_select` | 46.65ms | 29.62ms | 0.6× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 14.52ms | 10.53ms | 0.7× | 1.4% | PASS |
| file_reads | `oltp_sum_range` | 14.64ms | 10.33ms | 0.7× | 1.6% | PASS |
| file_reads | `oltp_order_range` | 2.74ms | 2.41ms | 0.9× | 1.9% | PASS |
| file_reads | `oltp_distinct_range` | 3.44ms | 3.12ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_index_scan` | 5.13ms | 4.98ms | 1.0× | 1.6% | PASS |
| file_reads | `select_random_points` | 21.31ms | 17.73ms | 0.8× | 1.0% | PASS |
| file_reads | `select_random_ranges` | 4.62ms | 4.17ms | 0.9× | 2.0% | PASS |
| file_reads | `covering_index_scan` | 4.80ms | 3.59ms | 0.7× | 1.2% | PASS |
| file_reads | `groupby_scan` | 24.85ms | 24.89ms | 1.0× | 0.6% | PASS |
| file_reads | `index_join` | 11.04ms | 7.68ms | 0.7× | 3.5% | PASS |
| file_reads | `index_join_scan` | 3.17ms | 5.08ms | 1.6× | 2.5% | PASS |
| file_reads | `types_table_scan` | 803.68ms | 877.36ms | 1.1× | 1.7% | PASS |
| file_reads | `table_scan` | 935.42ms | 957.65ms | 1.0× | 2.9% | PASS |
| file_reads | `oltp_read_only` | 130.23ms | 100.53ms | 0.8× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 154.29ms | 228.61ms | 1.5× | 0.9% | PASS |
| file_writes | `oltp_insert` | 15.01ms | 30.06ms | 2.0× | 0.9% | PASS |
| file_writes | `oltp_update_index` | 65.43ms | 115.00ms | 1.8× | 1.2% | PASS |
| file_writes | `oltp_update_non_index` | 49.25ms | 70.07ms | 1.4× | 1.2% | PASS |
| file_writes | `oltp_delete_insert` | 57.31ms | 81.71ms | 1.4× | 1.0% | PASS |
| file_writes | `oltp_write_only` | 35.20ms | 51.08ms | 1.5× | 1.5% | PASS |
| file_writes | `types_delete_insert` | 43.26ms | 44.35ms | 1.0× | 2.1% | PASS |
| file_writes | `oltp_read_write` | 82.84ms | 106.63ms | 1.3× | 1.3% | PASS |
| ac_reads | `oltp_point_select` | 32.29ms | 29.60ms | 0.9× | 0.7% | PASS |
| ac_reads | `oltp_range_select` | 13.31ms | 10.42ms | 0.8× | 1.0% | PASS |
| ac_reads | `oltp_sum_range` | 13.35ms | 10.19ms | 0.8× | 1.2% | PASS |
| ac_reads | `oltp_order_range` | 2.63ms | 2.37ms | 0.9× | 1.0% | PASS |
| ac_reads | `oltp_distinct_range` | 3.30ms | 3.10ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_index_scan` | 3.86ms | 5.07ms | 1.3× | 1.5% | PASS |
| ac_reads | `select_random_points` | 20.58ms | 18.07ms | 0.9× | 1.1% | PASS |
| ac_reads | `select_random_ranges` | 3.31ms | 4.17ms | 1.3× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 3.39ms | 3.60ms | 1.1× | 1.3% | PASS |
| ac_reads | `groupby_scan` | 24.76ms | 24.88ms | 1.0× | 0.5% | PASS |
| ac_reads | `index_join` | 10.43ms | 7.21ms | 0.7× | 1.7% | PASS |
| ac_reads | `index_join_scan` | 3.06ms | 4.81ms | 1.6× | 2.9% | PASS |
| ac_reads | `types_table_scan` | 797.56ms | 863.56ms | 1.1× | 0.9% | PASS |
| ac_reads | `table_scan` | 914.21ms | 951.96ms | 1.0× | 2.0% | PASS |
| ac_reads | `oltp_read_only` | 101.16ms | 95.26ms | 0.9× | 0.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 9.29ms | 28.13ms | 3.0× | 6.5% | PASS |
| ac_writes | `oltp_insert_ac` | 10.32ms | 33.53ms | 3.2× | 5.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.82ms | 43.38ms | 4.0× | 6.0% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 9.45ms | 36.56ms | 3.9× | 9.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 10.23ms | 37.69ms | 3.7× | 5.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.10ms | 38.51ms | 3.8× | 3.7% | PASS |
| ac_writes | `types_delete_insert_ac` | 9.49ms | 33.63ms | 3.5× | 7.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.76ms | 41.87ms | 3.0× | 4.7% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 28.26ms | 25.84ms | 0.9× | 2.1% | PASS |
| mem_reads | `oltp_range_select` | 11.38ms | 9.37ms | 0.8× | 2.2% | PASS |
| mem_reads | `oltp_sum_range` | 10.79ms | 9.31ms | 0.9× | 1.9% | PASS |
| mem_reads | `oltp_order_range` | 2.32ms | 2.17ms | 0.9× | 1.7% | PASS |
| mem_reads | `oltp_distinct_range` | 2.86ms | 2.70ms | 0.9× | 2.0% | PASS |
| mem_reads | `oltp_index_scan` | 2.79ms | 4.66ms | 1.7× | 1.8% | PASS |
| mem_reads | `select_random_points` | 19.13ms | 16.07ms | 0.8× | 3.4% | PASS |
| mem_reads | `select_random_ranges` | 2.53ms | 3.73ms | 1.5× | 2.0% | PASS |
| mem_reads | `covering_index_scan` | 2.52ms | 3.58ms | 1.4× | 1.8% | PASS |
| mem_reads | `groupby_scan` | 22.28ms | 21.54ms | 1.0× | 1.5% | PASS |
| mem_reads | `index_join` | 8.01ms | 6.17ms | 0.8× | 4.6% | PASS |
| mem_reads | `index_join_scan` | 2.85ms | 4.64ms | 1.6× | 7.7% | PASS |
| mem_reads | `types_table_scan` | 756.11ms | 794.17ms | 1.1× | 1.6% | PASS |
| mem_reads | `table_scan` | 910.17ms | 922.63ms | 1.0× | 1.9% | PASS |
| mem_reads | `oltp_read_only` | 76.39ms | 72.64ms | 1.0× | 2.4% | PASS |
| mem_writes | `oltp_bulk_insert` | 140.98ms | 209.55ms | 1.5× | 1.6% | PASS |
| mem_writes | `oltp_insert` | 10.75ms | 24.25ms | 2.3× | 2.3% | PASS |
| mem_writes | `oltp_update_index` | 43.94ms | 96.65ms | 2.2× | 4.8% | PASS |
| mem_writes | `oltp_update_non_index` | 35.78ms | 58.78ms | 1.6× | 2.9% | PASS |
| mem_writes | `oltp_delete_insert` | 35.91ms | 72.89ms | 2.0× | 2.6% | PASS |
| mem_writes | `oltp_write_only` | 19.77ms | 45.31ms | 2.3× | 3.8% | PASS |
| mem_writes | `types_delete_insert` | 25.80ms | 36.62ms | 1.4× | 3.7% | PASS |
| mem_writes | `oltp_read_write` | 54.46ms | 82.72ms | 1.5× | 2.1% | PASS |
| file_reads | `oltp_point_select` | 79.65ms | 37.41ms | 0.5× | 2.7% | PASS |
| file_reads | `oltp_range_select` | 17.05ms | 10.46ms | 0.6× | 3.7% | PASS |
| file_reads | `oltp_sum_range` | 16.84ms | 10.50ms | 0.6× | 3.5% | PASS |
| file_reads | `oltp_order_range` | 2.89ms | 2.24ms | 0.8× | 2.4% | PASS |
| file_reads | `oltp_distinct_range` | 3.42ms | 2.76ms | 0.8× | 1.5% | PASS |
| file_reads | `oltp_index_scan` | 8.35ms | 5.77ms | 0.7× | 2.6% | PASS |
| file_reads | `select_random_points` | 23.01ms | 15.62ms | 0.7× | 4.7% | PASS |
| file_reads | `select_random_ranges` | 7.93ms | 5.05ms | 0.6× | 1.7% | PASS |
| file_reads | `covering_index_scan` | 8.59ms | 4.82ms | 0.6× | 2.5% | PASS |
| file_reads | `groupby_scan` | 23.04ms | 21.44ms | 0.9× | 1.7% | PASS |
| file_reads | `index_join` | 12.26ms | 7.89ms | 0.6× | 4.1% | PASS |
| file_reads | `index_join_scan` | 3.73ms | 4.78ms | 1.3× | 5.6% | PASS |
| file_reads | `types_table_scan` | 795.72ms | 827.43ms | 1.0× | 2.2% | PASS |
| file_reads | `table_scan` | 890.30ms | 904.52ms | 1.0× | 1.5% | PASS |
| file_reads | `oltp_read_only` | 153.82ms | 92.82ms | 0.6× | 3.6% | PASS |
| file_writes | `oltp_bulk_insert` | 199.12ms | 268.10ms | 1.3× | 3.6% | PASS |
| file_writes | `oltp_insert` | 19.12ms | 47.64ms | 2.5× | 2.2% | FAIL |
| file_writes | `oltp_update_index` | 140.48ms | 168.64ms | 1.2× | 1.8% | PASS |
| file_writes | `oltp_update_non_index` | 120.24ms | 110.41ms | 0.9× | 6.1% | PASS |
| file_writes | `oltp_delete_insert` | 150.30ms | 125.82ms | 0.8× | 4.2% | PASS |
| file_writes | `oltp_write_only` | 110.00ms | 88.47ms | 0.8× | 2.2% | PASS |
| file_writes | `types_delete_insert` | 101.67ms | 68.95ms | 0.7× | 2.9% | PASS |
| file_writes | `oltp_read_write` | 149.66ms | 128.53ms | 0.9× | 6.3% | PASS |
| ac_reads | `oltp_point_select` | 41.54ms | 36.63ms | 0.9× | 2.6% | PASS |
| ac_reads | `oltp_range_select` | 12.61ms | 10.00ms | 0.8× | 2.4% | PASS |
| ac_reads | `oltp_sum_range` | 11.63ms | 9.74ms | 0.8× | 3.9% | PASS |
| ac_reads | `oltp_order_range` | 2.27ms | 2.12ms | 0.9× | 3.8% | PASS |
| ac_reads | `oltp_distinct_range` | 2.84ms | 2.61ms | 0.9× | 2.4% | PASS |
| ac_reads | `oltp_index_scan` | 4.68ms | 5.49ms | 1.2× | 2.3% | PASS |
| ac_reads | `select_random_points` | 15.77ms | 13.96ms | 0.9× | 5.5% | PASS |
| ac_reads | `select_random_ranges` | 3.88ms | 4.71ms | 1.2× | 2.5% | PASS |
| ac_reads | `covering_index_scan` | 4.04ms | 4.12ms | 1.0× | 2.0% | PASS |
| ac_reads | `groupby_scan` | 21.30ms | 20.87ms | 1.0× | 2.2% | PASS |
| ac_reads | `index_join` | 8.58ms | 6.54ms | 0.8× | 3.6% | PASS |
| ac_reads | `index_join_scan` | 2.98ms | 4.25ms | 1.4× | 1.8% | PASS |
| ac_reads | `types_table_scan` | 690.45ms | 739.45ms | 1.1× | 1.6% | PASS |
| ac_reads | `table_scan` | 803.08ms | 842.68ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_read_only` | 104.94ms | 94.09ms | 0.9× | 2.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 26.75ms | 50.54ms | 1.9× | 6.1% | PASS |
| ac_writes | `oltp_insert_ac` | 29.23ms | 62.89ms | 2.2× | 6.8% | PASS |
| ac_writes | `oltp_update_index_ac` | 29.16ms | 69.50ms | 2.4× | 5.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 24.99ms | 56.56ms | 2.3× | 6.2% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 28.76ms | 65.01ms | 2.3× | 4.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 28.36ms | 66.67ms | 2.4× | 7.5% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.55ms | 58.79ms | 2.7× | 8.7% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.79ms | 66.89ms | 2.2× | 5.4% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.82ms | 32.38ms | 1.2× | 1.1% | PASS |
| mem_reads | `oltp_range_select` | 16.58ms | 18.60ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_sum_range` | 15.56ms | 17.82ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_order_range` | 3.30ms | 3.52ms | 1.1× | 1.8% | PASS |
| mem_reads | `oltp_distinct_range` | 4.17ms | 4.53ms | 1.1× | 1.9% | PASS |
| mem_reads | `oltp_index_scan` | 3.99ms | 5.02ms | 1.3× | 2.2% | PASS |
| mem_reads | `select_random_points` | 23.97ms | 28.54ms | 1.2× | 0.9% | PASS |
| mem_reads | `select_random_ranges` | 6.37ms | 7.39ms | 1.2× | 2.0% | PASS |
| mem_reads | `covering_index_scan` | 3.42ms | 3.57ms | 1.0× | 1.8% | PASS |
| mem_reads | `groupby_scan` | 35.49ms | 37.88ms | 1.1× | 0.8% | PASS |
| mem_reads | `index_join` | 7.05ms | 9.49ms | 1.3× | 1.3% | PASS |
| mem_reads | `index_join_scan` | 3.44ms | 5.11ms | 1.5× | 1.5% | PASS |
| mem_reads | `types_table_scan` | 1.03s | 1.14s | 1.1× | 0.4% | PASS |
| mem_reads | `table_scan` | 1.19s | 1.24s | 1.0× | 0.4% | PASS |
| mem_reads | `oltp_read_only` | 127.75ms | 145.43ms | 1.1× | 0.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 194.75ms | 273.18ms | 1.4× | 0.3% | PASS |
| mem_writes | `oltp_insert` | 15.94ms | 28.95ms | 1.8× | 1.2% | PASS |
| mem_writes | `oltp_update_index` | 56.78ms | 110.47ms | 1.9× | 0.9% | PASS |
| mem_writes | `oltp_update_non_index` | 40.92ms | 72.04ms | 1.8× | 1.1% | PASS |
| mem_writes | `oltp_delete_insert` | 41.48ms | 81.43ms | 2.0× | 0.7% | PASS |
| mem_writes | `oltp_write_only` | 22.30ms | 50.01ms | 2.2× | 0.9% | PASS |
| mem_writes | `types_delete_insert` | 26.44ms | 44.39ms | 1.7× | 0.9% | PASS |
| mem_writes | `oltp_read_write` | 80.94ms | 132.94ms | 1.6× | 0.7% | PASS |
| file_reads | `oltp_point_select` | 56.92ms | 38.80ms | 0.7× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 19.70ms | 19.50ms | 1.0× | 1.2% | PASS |
| file_reads | `oltp_sum_range` | 18.93ms | 18.61ms | 1.0× | 1.4% | PASS |
| file_reads | `oltp_order_range` | 3.69ms | 3.68ms | 1.0× | 1.6% | PASS |
| file_reads | `oltp_distinct_range` | 4.61ms | 4.68ms | 1.0× | 1.4% | PASS |
| file_reads | `oltp_index_scan` | 7.21ms | 6.09ms | 0.8× | 1.5% | PASS |
| file_reads | `select_random_points` | 27.73ms | 29.63ms | 1.1× | 0.9% | PASS |
| file_reads | `select_random_ranges` | 9.66ms | 8.20ms | 0.8× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 6.53ms | 4.53ms | 0.7× | 2.2% | PASS |
| file_reads | `groupby_scan` | 35.77ms | 37.98ms | 1.1× | 0.6% | PASS |
| file_reads | `index_join` | 8.97ms | 10.44ms | 1.2× | 1.3% | PASS |
| file_reads | `index_join_scan` | 3.90ms | 5.36ms | 1.4× | 1.8% | PASS |
| file_reads | `types_table_scan` | 1.04s | 1.14s | 1.1× | 0.4% | PASS |
| file_reads | `table_scan` | 1.19s | 1.24s | 1.0× | 0.4% | PASS |
| file_reads | `oltp_read_only` | 171.01ms | 155.54ms | 0.9× | 0.6% | PASS |
| file_writes | `oltp_bulk_insert` | 238.54ms | 333.79ms | 1.4× | 3.2% | PASS |
| file_writes | `oltp_insert` | 30.31ms | 44.48ms | 1.5× | 1.8% | PASS |
| file_writes | `oltp_update_index` | 163.15ms | 180.27ms | 1.1× | 2.0% | PASS |
| file_writes | `oltp_update_non_index` | 136.82ms | 122.13ms | 0.9× | 1.1% | PASS |
| file_writes | `oltp_delete_insert` | 137.58ms | 141.38ms | 1.0× | 2.0% | PASS |
| file_writes | `oltp_write_only` | 91.28ms | 98.33ms | 1.1× | 0.9% | PASS |
| file_writes | `types_delete_insert` | 90.08ms | 78.55ms | 0.9× | 3.8% | PASS |
| file_writes | `oltp_read_write` | 155.57ms | 179.72ms | 1.2× | 1.4% | PASS |
| ac_reads | `oltp_point_select` | 36.96ms | 38.65ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 17.57ms | 19.43ms | 1.1× | 1.2% | PASS |
| ac_reads | `oltp_sum_range` | 16.68ms | 18.54ms | 1.1× | 1.3% | PASS |
| ac_reads | `oltp_order_range` | 3.48ms | 3.68ms | 1.1× | 1.4% | PASS |
| ac_reads | `oltp_distinct_range` | 4.43ms | 4.68ms | 1.1× | 1.6% | PASS |
| ac_reads | `oltp_index_scan` | 5.39ms | 6.09ms | 1.1× | 1.6% | PASS |
| ac_reads | `select_random_points` | 26.06ms | 30.02ms | 1.2× | 0.9% | PASS |
| ac_reads | `select_random_ranges` | 7.72ms | 8.28ms | 1.1× | 1.4% | PASS |
| ac_reads | `covering_index_scan` | 4.55ms | 4.49ms | 1.0× | 2.3% | PASS |
| ac_reads | `groupby_scan` | 35.59ms | 38.04ms | 1.1× | 0.7% | PASS |
| ac_reads | `index_join` | 8.09ms | 10.46ms | 1.3× | 1.8% | PASS |
| ac_reads | `index_join_scan` | 3.77ms | 5.37ms | 1.4× | 2.0% | PASS |
| ac_reads | `types_table_scan` | 1.03s | 1.14s | 1.1× | 0.4% | PASS |
| ac_reads | `table_scan` | 1.19s | 1.24s | 1.0× | 0.4% | PASS |
| ac_reads | `oltp_read_only` | 140.34ms | 154.26ms | 1.1× | 0.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 29.60ms | 75.14ms | 2.5× | 3.1% | PASS |
| ac_writes | `oltp_insert_ac` | 31.66ms | 87.22ms | 2.8× | 4.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 32.79ms | 96.12ms | 2.9× | 3.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 29.33ms | 83.38ms | 2.8× | 4.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 31.17ms | 90.26ms | 2.9× | 5.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 31.80ms | 91.16ms | 2.9× | 4.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 29.74ms | 89.47ms | 3.0× | 3.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 35.86ms | 98.55ms | 2.7× | 4.2% | PASS |

</details>

</details>

## Version-control latency

Wall time: 1m 53s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 68.70ms | 130.00ms | 52.8% | 0.4% | PASS |
| `status_dirty_many_tables` | 71.43ms | 130.00ms | 54.9% | 0.5% | PASS |
| `diff_regular_working_one_table` | 64.51ms | 120.00ms | 53.8% | 0.4% | PASS |
| `diff_regular_working_many_tables` | 74.77ms | 140.00ms | 53.4% | 0.5% | PASS |
| `diff_stat_working_many_tables` | 74.80ms | 140.00ms | 53.4% | 0.4% | PASS |
| `diff_schema_working_many_tables` | 75.53ms | 140.00ms | 53.9% | 0.5% | PASS |
| `branch_list_many_branches` | 16.93ms | 35.00ms | 48.4% | 2.4% | PASS |
| `branch_create_delete` | 24.82ms | 40.00ms | 62.1% | 11.7% | PASS |
| `checkout_branch_clean` | 113.48ms | 150.00ms | 75.7% | 12.1% | PASS |
| `merge_data_no_conflicts` | 30.77ms | 50.00ms | 61.5% | 8.7% | PASS |
| `merge_schema_no_conflicts` | 15.87ms | 35.00ms | 45.3% | 3.9% | PASS |
| `merge_data_conflicts` | 23.17ms | 180.00ms | 12.9% | 1.8% | PASS |
| `merge_data_conflicts_with_resolve` | 23.50ms | 180.00ms | 13.1% | 1.5% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
