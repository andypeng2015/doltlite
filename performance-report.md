# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-18 17:23 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/50331639522)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.24s | 8.54s | 1.0× | 1.9% | **PASS** |
| Writes | 1.59s | 2.68s | 1.7× | 1.8% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.83s | 8.62s | 1.0× | 1.4% | **PASS** |
| Writes | 3.82s | 4.03s | 1.1× | 3.4% | **PASS** |
| Autocommit writes | 754.90ms | 2.32s | 3.1× | 13.5% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.79s | 1.92s | 1.1× | 1.5% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.07s | 2.00s | 1.0× | 2.3% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.23s | 2.31s | 1.0× | 1.8% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 2.15s | 2.31s | 1.1× | 1.5% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 255.25ms | 433.77ms | 1.7× | 1.2% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 420.39ms | 715.69ms | 1.7× | 2.7% | **FAIL** |
| In-memory | Writes | blobpk | 8 | 55 | 452.92ms | 778.18ms | 1.7× | 2.0% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 457.28ms | 748.22ms | 1.6× | 1.3% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 1.85s | 1.93s | 1.0× | 1.3% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.07s | 1.93s | 0.9× | 2.2% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.50s | 2.38s | 1.0× | 1.3% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.41s | 2.37s | 1.0× | 1.1% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 317.62ms | 475.08ms | 1.5× | 2.0% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.21s | 1.18s | 1.0× | 3.4% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.25s | 1.25s | 1.0× | 19.0% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.04s | 1.12s | 1.1× | 3.6% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.90s | 1.96s | 1.0× | 1.6% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.96s | 1.91s | 1.0× | 2.9% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.26s | 2.36s | 1.0× | 1.0% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 2.18s | 2.35s | 1.1× | 0.9% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 73.83ms | 275.60ms | 3.7× | 4.9% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 190.59ms | 502.74ms | 2.6× | 4.7% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 266.78ms | 841.15ms | 3.2× | 41.5% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 223.70ms | 700.89ms | 3.1× | 28.6% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 15.62ms | 18.18ms | 1.2× | 0.9% | PASS |
| mem_reads | `oltp_range_select` | 7.86ms | 7.84ms | 1.0× | 1.7% | PASS |
| mem_reads | `oltp_sum_range` | 7.15ms | 7.60ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_order_range` | 1.97ms | 2.04ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_distinct_range` | 2.56ms | 2.71ms | 1.1× | 2.5% | PASS |
| mem_reads | `oltp_index_scan` | 2.43ms | 3.01ms | 1.2× | 2.5% | PASS |
| mem_reads | `select_random_points` | 6.78ms | 6.98ms | 1.0× | 2.2% | PASS |
| mem_reads | `select_random_ranges` | 1.78ms | 2.25ms | 1.3× | 2.0% | PASS |
| mem_reads | `covering_index_scan` | 2.54ms | 2.52ms | 1.0× | 0.7% | PASS |
| mem_reads | `groupby_scan` | 21.50ms | 23.56ms | 1.1× | 0.5% | PASS |
| mem_reads | `index_join` | 3.91ms | 5.34ms | 1.4× | 1.5% | PASS |
| mem_reads | `index_join_scan` | 2.08ms | 2.89ms | 1.4× | 5.8% | PASS |
| mem_reads | `types_table_scan` | 770.33ms | 829.52ms | 1.1× | 0.2% | PASS |
| mem_reads | `table_scan` | 875.21ms | 926.61ms | 1.1× | 0.7% | PASS |
| mem_reads | `oltp_read_only` | 65.69ms | 74.77ms | 1.1× | 0.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 101.34ms | 154.11ms | 1.5× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 9.13ms | 16.35ms | 1.8× | 0.5% | PASS |
| mem_writes | `oltp_update_index` | 31.17ms | 61.82ms | 2.0× | 1.2% | PASS |
| mem_writes | `oltp_update_non_index` | 20.52ms | 37.62ms | 1.8× | 1.8% | PASS |
| mem_writes | `oltp_delete_insert` | 26.75ms | 44.17ms | 1.7× | 1.2% | PASS |
| mem_writes | `oltp_write_only` | 12.52ms | 28.32ms | 2.3× | 1.8% | PASS |
| mem_writes | `types_delete_insert` | 14.74ms | 24.22ms | 1.6× | 2.6% | PASS |
| mem_writes | `oltp_read_write` | 39.08ms | 67.17ms | 1.7× | 0.7% | PASS |
| file_reads | `oltp_point_select` | 35.26ms | 21.15ms | 0.6× | 1.4% | PASS |
| file_reads | `oltp_range_select` | 8.69ms | 7.87ms | 0.9× | 5.1% | PASS |
| file_reads | `oltp_sum_range` | 8.39ms | 7.62ms | 0.9× | 2.8% | PASS |
| file_reads | `oltp_order_range` | 1.97ms | 1.98ms | 1.0× | 1.3% | PASS |
| file_reads | `oltp_distinct_range` | 2.61ms | 2.67ms | 1.0× | 0.9% | PASS |
| file_reads | `oltp_index_scan` | 4.59ms | 3.51ms | 0.8× | 2.1% | PASS |
| file_reads | `select_random_points` | 9.26ms | 8.05ms | 0.9× | 3.6% | PASS |
| file_reads | `select_random_ranges` | 3.90ms | 2.71ms | 0.7× | 2.0% | PASS |
| file_reads | `covering_index_scan` | 4.71ms | 2.99ms | 0.6× | 0.5% | PASS |
| file_reads | `groupby_scan` | 22.03ms | 23.88ms | 1.1× | 1.2% | PASS |
| file_reads | `index_join` | 4.97ms | 5.41ms | 1.1× | 0.8% | PASS |
| file_reads | `index_join_scan` | 2.27ms | 2.77ms | 1.2× | 1.4% | PASS |
| file_reads | `types_table_scan` | 771.16ms | 829.05ms | 1.1× | 0.3% | PASS |
| file_reads | `table_scan` | 875.74ms | 932.65ms | 1.1× | 1.0% | PASS |
| file_reads | `oltp_read_only` | 95.54ms | 81.63ms | 0.9× | 0.6% | PASS |
| file_writes | `oltp_bulk_insert` | 107.31ms | 159.31ms | 1.5× | 0.6% | PASS |
| file_writes | `oltp_insert` | 12.08ms | 18.47ms | 1.5× | 1.7% | PASS |
| file_writes | `oltp_update_index` | 42.63ms | 70.60ms | 1.7× | 1.9% | PASS |
| file_writes | `oltp_update_non_index` | 29.21ms | 44.51ms | 1.5× | 2.9% | PASS |
| file_writes | `oltp_delete_insert` | 35.29ms | 51.69ms | 1.5× | 2.0% | PASS |
| file_writes | `oltp_write_only` | 21.44ms | 33.24ms | 1.6× | 2.5% | PASS |
| file_writes | `types_delete_insert` | 21.36ms | 25.26ms | 1.2× | 2.8% | PASS |
| file_writes | `oltp_read_write` | 48.29ms | 72.02ms | 1.5× | 1.6% | PASS |
| ac_reads | `oltp_point_select` | 20.76ms | 20.96ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_range_select` | 6.91ms | 7.81ms | 1.1× | 3.7% | PASS |
| ac_reads | `oltp_sum_range` | 6.51ms | 7.48ms | 1.1× | 3.2% | PASS |
| ac_reads | `oltp_order_range` | 1.96ms | 2.05ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_distinct_range` | 2.65ms | 2.76ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_index_scan` | 3.45ms | 3.77ms | 1.1× | 2.2% | PASS |
| ac_reads | `select_random_points` | 9.25ms | 9.33ms | 1.0× | 1.7% | PASS |
| ac_reads | `select_random_ranges` | 2.99ms | 3.01ms | 1.0× | 1.9% | PASS |
| ac_reads | `covering_index_scan` | 3.35ms | 3.11ms | 0.9× | 1.1% | PASS |
| ac_reads | `groupby_scan` | 22.43ms | 23.72ms | 1.1× | 0.9% | PASS |
| ac_reads | `index_join` | 4.74ms | 5.99ms | 1.3× | 1.1% | PASS |
| ac_reads | `index_join_scan` | 2.60ms | 3.71ms | 1.4× | 1.1% | PASS |
| ac_reads | `types_table_scan` | 778.18ms | 835.07ms | 1.1× | 0.4% | PASS |
| ac_reads | `table_scan` | 956.75ms | 947.28ms | 1.0× | 7.9% | PASS |
| ac_reads | `oltp_read_only` | 78.53ms | 83.78ms | 1.1× | 0.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.34ms | 27.66ms | 3.3× | 4.1% | PASS |
| ac_writes | `oltp_insert_ac` | 9.31ms | 34.93ms | 3.8× | 5.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 9.86ms | 39.58ms | 4.0× | 4.8% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.45ms | 30.61ms | 3.6× | 6.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.22ms | 36.39ms | 3.9× | 5.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.26ms | 36.23ms | 3.9× | 4.7% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.21ms | 30.86ms | 3.8× | 7.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 11.16ms | 39.34ms | 3.5× | 4.4% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 30.49ms | 27.32ms | 0.9× | 2.1% | PASS |
| mem_reads | `oltp_range_select` | 13.79ms | 10.74ms | 0.8× | 2.1% | PASS |
| mem_reads | `oltp_sum_range` | 13.31ms | 10.84ms | 0.8× | 2.7% | PASS |
| mem_reads | `oltp_order_range` | 2.67ms | 2.48ms | 0.9× | 2.3% | PASS |
| mem_reads | `oltp_distinct_range` | 3.20ms | 2.97ms | 0.9× | 2.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.02ms | 5.19ms | 1.7× | 2.0% | PASS |
| mem_reads | `select_random_points` | 23.09ms | 18.55ms | 0.8× | 3.7% | PASS |
| mem_reads | `select_random_ranges` | 2.93ms | 4.23ms | 1.4× | 2.3% | PASS |
| mem_reads | `covering_index_scan` | 2.64ms | 3.85ms | 1.5× | 3.2% | PASS |
| mem_reads | `groupby_scan` | 25.08ms | 24.86ms | 1.0× | 1.7% | PASS |
| mem_reads | `index_join` | 9.45ms | 7.73ms | 0.8× | 4.5% | PASS |
| mem_reads | `index_join_scan` | 3.24ms | 5.24ms | 1.6× | 4.1% | PASS |
| mem_reads | `types_table_scan` | 835.84ms | 839.98ms | 1.0× | 3.1% | PASS |
| mem_reads | `table_scan` | 999.29ms | 954.80ms | 1.0× | 2.2% | PASS |
| mem_reads | `oltp_read_only` | 101.44ms | 85.20ms | 0.8× | 5.1% | PASS |
| mem_writes | `oltp_bulk_insert` | 143.17ms | 230.23ms | 1.6× | 1.1% | PASS |
| mem_writes | `oltp_insert` | 11.13ms | 26.78ms | 2.4× | 2.4% | FAIL |
| mem_writes | `oltp_update_index` | 52.84ms | 116.06ms | 2.2× | 4.8% | PASS |
| mem_writes | `oltp_update_non_index` | 39.55ms | 64.09ms | 1.6× | 2.7% | PASS |
| mem_writes | `oltp_delete_insert` | 40.74ms | 80.66ms | 2.0× | 3.7% | PASS |
| mem_writes | `oltp_write_only` | 22.30ms | 49.74ms | 2.2× | 3.2% | PASS |
| mem_writes | `types_delete_insert` | 30.13ms | 42.31ms | 1.4× | 2.5% | PASS |
| mem_writes | `oltp_read_write` | 80.53ms | 105.82ms | 1.3× | 2.7% | PASS |
| file_reads | `oltp_point_select` | 86.38ms | 41.38ms | 0.5× | 1.5% | PASS |
| file_reads | `oltp_range_select` | 18.89ms | 11.42ms | 0.6× | 2.4% | PASS |
| file_reads | `oltp_sum_range` | 18.67ms | 11.66ms | 0.6× | 3.5% | PASS |
| file_reads | `oltp_order_range` | 3.15ms | 2.37ms | 0.8× | 2.1% | PASS |
| file_reads | `oltp_distinct_range` | 3.66ms | 2.94ms | 0.8× | 1.7% | PASS |
| file_reads | `oltp_index_scan` | 8.62ms | 6.21ms | 0.7× | 2.2% | PASS |
| file_reads | `select_random_points` | 24.83ms | 17.31ms | 0.7× | 2.8% | PASS |
| file_reads | `select_random_ranges` | 8.25ms | 5.33ms | 0.6× | 2.2% | PASS |
| file_reads | `covering_index_scan` | 8.74ms | 5.13ms | 0.6× | 2.3% | PASS |
| file_reads | `groupby_scan` | 24.19ms | 23.60ms | 1.0× | 1.5% | PASS |
| file_reads | `index_join` | 13.50ms | 8.78ms | 0.7× | 6.5% | PASS |
| file_reads | `index_join_scan` | 3.78ms | 5.13ms | 1.4× | 7.3% | PASS |
| file_reads | `types_table_scan` | 759.49ms | 791.02ms | 1.0× | 2.2% | PASS |
| file_reads | `table_scan` | 906.15ms | 894.31ms | 1.0× | 2.8% | PASS |
| file_reads | `oltp_read_only` | 184.03ms | 108.01ms | 0.6× | 2.2% | PASS |
| file_writes | `oltp_bulk_insert` | 229.00ms | 311.39ms | 1.4× | 3.4% | PASS |
| file_writes | `oltp_insert` | 29.66ms | 54.38ms | 1.8× | 4.5% | PASS |
| file_writes | `oltp_update_index` | 177.86ms | 197.66ms | 1.1× | 4.4% | PASS |
| file_writes | `oltp_update_non_index` | 151.29ms | 129.51ms | 0.9× | 2.6% | PASS |
| file_writes | `oltp_delete_insert` | 186.04ms | 150.19ms | 0.8× | 3.5% | PASS |
| file_writes | `oltp_write_only` | 125.75ms | 103.65ms | 0.8× | 2.0% | PASS |
| file_writes | `types_delete_insert` | 146.39ms | 83.96ms | 0.6× | 5.1% | PASS |
| file_writes | `oltp_read_write` | 166.62ms | 149.51ms | 0.9× | 2.4% | PASS |
| ac_reads | `oltp_point_select` | 43.73ms | 39.15ms | 0.9× | 1.9% | PASS |
| ac_reads | `oltp_range_select` | 14.52ms | 11.00ms | 0.8× | 3.8% | PASS |
| ac_reads | `oltp_sum_range` | 13.74ms | 10.89ms | 0.8× | 2.9% | PASS |
| ac_reads | `oltp_order_range` | 2.76ms | 2.34ms | 0.8× | 1.3% | PASS |
| ac_reads | `oltp_distinct_range` | 3.31ms | 2.92ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_index_scan` | 5.02ms | 6.06ms | 1.2× | 1.9% | PASS |
| ac_reads | `select_random_points` | 19.97ms | 16.37ms | 0.8× | 4.7% | PASS |
| ac_reads | `select_random_ranges` | 4.50ms | 5.21ms | 1.2× | 1.5% | PASS |
| ac_reads | `covering_index_scan` | 4.85ms | 4.88ms | 1.0× | 3.2% | PASS |
| ac_reads | `groupby_scan` | 23.79ms | 23.32ms | 1.0× | 1.4% | PASS |
| ac_reads | `index_join` | 10.66ms | 8.34ms | 0.8× | 7.1% | PASS |
| ac_reads | `index_join_scan` | 3.34ms | 5.07ms | 1.5× | 6.1% | PASS |
| ac_reads | `types_table_scan` | 746.19ms | 775.39ms | 1.0× | 2.3% | PASS |
| ac_reads | `table_scan` | 935.88ms | 896.14ms | 1.0× | 3.3% | PASS |
| ac_reads | `oltp_read_only` | 126.22ms | 107.53ms | 0.9× | 3.2% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.44ms | 53.43ms | 2.4× | 5.4% | PASS |
| ac_writes | `oltp_insert_ac` | 24.02ms | 60.81ms | 2.5× | 4.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.35ms | 68.90ms | 2.8× | 4.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.42ms | 57.77ms | 2.7× | 4.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.61ms | 65.67ms | 2.8× | 5.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.39ms | 65.55ms | 2.8× | 4.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.86ms | 59.35ms | 2.6× | 8.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 28.52ms | 71.26ms | 2.5× | 4.9% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 28.95ms | 29.18ms | 1.0× | 1.6% | PASS |
| mem_reads | `oltp_range_select` | 14.52ms | 10.97ms | 0.8× | 1.8% | PASS |
| mem_reads | `oltp_sum_range` | 12.94ms | 10.73ms | 0.8× | 2.8% | PASS |
| mem_reads | `oltp_order_range` | 2.80ms | 2.60ms | 0.9× | 1.6% | PASS |
| mem_reads | `oltp_distinct_range` | 3.54ms | 3.44ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 3.23ms | 4.88ms | 1.5× | 1.5% | PASS |
| mem_reads | `select_random_points` | 17.98ms | 16.38ms | 0.9× | 2.5% | PASS |
| mem_reads | `select_random_ranges` | 2.81ms | 4.29ms | 1.5× | 1.8% | PASS |
| mem_reads | `covering_index_scan` | 3.30ms | 3.90ms | 1.2× | 1.6% | PASS |
| mem_reads | `groupby_scan` | 28.27ms | 28.52ms | 1.0× | 0.7% | PASS |
| mem_reads | `index_join` | 8.77ms | 7.27ms | 0.8× | 3.9% | PASS |
| mem_reads | `index_join_scan` | 3.22ms | 4.90ms | 1.5× | 3.2% | PASS |
| mem_reads | `types_table_scan` | 975.33ms | 1.01s | 1.0× | 3.1% | PASS |
| mem_reads | `table_scan` | 1.01s | 1.06s | 1.1× | 3.2% | PASS |
| mem_reads | `oltp_read_only` | 109.54ms | 104.42ms | 1.0× | 2.1% | PASS |
| mem_writes | `oltp_bulk_insert` | 178.91ms | 274.27ms | 1.5× | 1.1% | PASS |
| mem_writes | `oltp_insert` | 14.01ms | 30.71ms | 2.2× | 1.4% | PASS |
| mem_writes | `oltp_update_index` | 53.21ms | 116.78ms | 2.2× | 2.1% | PASS |
| mem_writes | `oltp_update_non_index` | 38.83ms | 67.85ms | 1.7× | 2.4% | PASS |
| mem_writes | `oltp_delete_insert` | 42.10ms | 83.99ms | 2.0× | 1.9% | PASS |
| mem_writes | `oltp_write_only` | 23.33ms | 52.18ms | 2.2× | 2.3% | PASS |
| mem_writes | `types_delete_insert` | 30.24ms | 42.84ms | 1.4× | 1.9% | PASS |
| mem_writes | `oltp_read_write` | 72.28ms | 109.55ms | 1.5× | 2.3% | PASS |
| file_reads | `oltp_point_select` | 95.40ms | 44.49ms | 0.5× | 0.7% | PASS |
| file_reads | `oltp_range_select` | 21.02ms | 12.54ms | 0.6× | 2.0% | PASS |
| file_reads | `oltp_sum_range` | 19.47ms | 12.20ms | 0.6× | 1.3% | PASS |
| file_reads | `oltp_order_range` | 3.48ms | 2.80ms | 0.8× | 1.7% | PASS |
| file_reads | `oltp_distinct_range` | 4.29ms | 3.64ms | 0.8× | 1.8% | PASS |
| file_reads | `oltp_index_scan` | 10.15ms | 6.64ms | 0.7× | 1.1% | PASS |
| file_reads | `select_random_points` | 24.09ms | 17.52ms | 0.7× | 1.5% | PASS |
| file_reads | `select_random_ranges` | 9.62ms | 5.93ms | 0.6× | 1.1% | PASS |
| file_reads | `covering_index_scan` | 10.41ms | 5.57ms | 0.5× | 0.9% | PASS |
| file_reads | `groupby_scan` | 28.58ms | 28.51ms | 1.0× | 0.7% | PASS |
| file_reads | `index_join` | 12.48ms | 8.71ms | 0.7× | 1.3% | PASS |
| file_reads | `index_join_scan` | 3.98ms | 4.95ms | 1.2× | 1.2% | PASS |
| file_reads | `types_table_scan` | 922.37ms | 985.37ms | 1.1× | 3.7% | PASS |
| file_reads | `table_scan` | 1.12s | 1.11s | 1.0× | 2.9% | PASS |
| file_reads | `oltp_read_only` | 215.68ms | 129.41ms | 0.6× | 1.4% | PASS |
| file_writes | `oltp_bulk_insert` | 265.02ms | 349.81ms | 1.3× | 10.5% | PASS |
| file_writes | `oltp_insert` | 27.05ms | 55.69ms | 2.1× | 11.0% | PASS |
| file_writes | `oltp_update_index` | 160.29ms | 198.91ms | 1.2× | 5.9% | PASS |
| file_writes | `oltp_update_non_index` | 154.40ms | 139.59ms | 0.9× | 21.4% | PASS |
| file_writes | `oltp_delete_insert` | 179.36ms | 151.22ms | 0.8× | 23.1% | PASS |
| file_writes | `oltp_write_only` | 123.02ms | 101.31ms | 0.8× | 21.3% | PASS |
| file_writes | `types_delete_insert` | 129.74ms | 81.08ms | 0.6× | 16.8% | PASS |
| file_writes | `oltp_read_write` | 209.93ms | 175.96ms | 0.8× | 23.0% | PASS |
| ac_reads | `oltp_point_select` | 49.70ms | 45.27ms | 0.9× | 1.5% | PASS |
| ac_reads | `oltp_range_select` | 16.62ms | 12.54ms | 0.8× | 1.2% | PASS |
| ac_reads | `oltp_sum_range` | 15.23ms | 12.42ms | 0.8× | 1.0% | PASS |
| ac_reads | `oltp_order_range` | 3.20ms | 2.82ms | 0.9× | 0.8% | PASS |
| ac_reads | `oltp_distinct_range` | 3.94ms | 3.67ms | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_index_scan` | 5.75ms | 6.70ms | 1.2× | 0.5% | PASS |
| ac_reads | `select_random_points` | 20.70ms | 18.10ms | 0.9× | 1.6% | PASS |
| ac_reads | `select_random_ranges` | 5.01ms | 5.97ms | 1.2× | 0.9% | PASS |
| ac_reads | `covering_index_scan` | 5.90ms | 5.59ms | 0.9× | 0.8% | PASS |
| ac_reads | `groupby_scan` | 28.74ms | 28.71ms | 1.0× | 0.7% | PASS |
| ac_reads | `index_join` | 11.17ms | 9.05ms | 0.8× | 1.7% | PASS |
| ac_reads | `index_join_scan` | 3.67ms | 5.08ms | 1.4× | 1.3% | PASS |
| ac_reads | `types_table_scan` | 979.79ms | 1.03s | 1.1× | 4.0% | PASS |
| ac_reads | `table_scan` | 978.28ms | 1.04s | 1.1× | 0.5% | PASS |
| ac_reads | `oltp_read_only` | 136.38ms | 126.45ms | 0.9× | 0.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 37.10ms | 71.85ms | 1.9× | 49.5% | PASS |
| ac_writes | `oltp_insert_ac` | 31.40ms | 80.12ms | 2.6× | 30.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 30.79ms | 106.05ms | 3.4× | 32.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 30.03ms | 79.07ms | 2.6× | 41.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 33.48ms | 107.09ms | 3.2× | 41.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 31.36ms | 85.62ms | 2.7× | 36.3% | PASS |
| ac_writes | `types_delete_insert_ac` | 27.79ms | 149.06ms | 5.4× | 73.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 44.83ms | 162.29ms | 3.6× | 57.3% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.67ms | 29.32ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_range_select` | 15.37ms | 16.35ms | 1.1× | 2.1% | PASS |
| mem_reads | `oltp_sum_range` | 13.43ms | 15.81ms | 1.2× | 1.4% | PASS |
| mem_reads | `oltp_order_range` | 2.91ms | 3.10ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_distinct_range` | 3.73ms | 3.98ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 3.60ms | 4.48ms | 1.2× | 2.2% | PASS |
| mem_reads | `select_random_points` | 20.03ms | 23.27ms | 1.2× | 1.5% | PASS |
| mem_reads | `select_random_ranges` | 5.80ms | 6.52ms | 1.1× | 0.8% | PASS |
| mem_reads | `covering_index_scan` | 3.29ms | 3.42ms | 1.0× | 1.8% | PASS |
| mem_reads | `groupby_scan` | 29.23ms | 32.64ms | 1.1× | 1.0% | PASS |
| mem_reads | `index_join` | 6.24ms | 7.98ms | 1.3× | 2.1% | PASS |
| mem_reads | `index_join_scan` | 3.25ms | 4.57ms | 1.4× | 1.5% | PASS |
| mem_reads | `types_table_scan` | 869.58ms | 971.02ms | 1.1× | 0.5% | PASS |
| mem_reads | `table_scan` | 1.03s | 1.06s | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_read_only` | 116.86ms | 128.90ms | 1.1× | 1.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 183.84ms | 262.93ms | 1.4× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 14.50ms | 27.31ms | 1.9× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 53.33ms | 102.07ms | 1.9× | 1.4% | PASS |
| mem_writes | `oltp_update_non_index` | 40.63ms | 66.64ms | 1.6× | 1.2% | PASS |
| mem_writes | `oltp_delete_insert` | 39.44ms | 77.37ms | 2.0× | 1.3% | PASS |
| mem_writes | `oltp_write_only` | 21.65ms | 48.12ms | 2.2× | 1.0% | PASS |
| mem_writes | `types_delete_insert` | 25.93ms | 41.27ms | 1.6× | 2.2% | PASS |
| mem_writes | `oltp_read_write` | 77.97ms | 122.50ms | 1.6× | 3.0% | PASS |
| file_reads | `oltp_point_select` | 94.64ms | 46.19ms | 0.5× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 23.09ms | 18.12ms | 0.8× | 1.4% | PASS |
| file_reads | `oltp_sum_range` | 21.14ms | 17.68ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_order_range` | 3.73ms | 3.34ms | 0.9× | 0.9% | PASS |
| file_reads | `oltp_distinct_range` | 4.56ms | 4.21ms | 0.9× | 1.4% | PASS |
| file_reads | `oltp_index_scan` | 10.79ms | 6.56ms | 0.6× | 1.1% | PASS |
| file_reads | `select_random_points` | 27.68ms | 25.03ms | 0.9× | 1.1% | PASS |
| file_reads | `select_random_ranges` | 12.91ms | 8.28ms | 0.6× | 1.1% | PASS |
| file_reads | `covering_index_scan` | 10.47ms | 5.38ms | 0.5× | 0.9% | PASS |
| file_reads | `groupby_scan` | 30.12ms | 32.83ms | 1.1× | 0.7% | PASS |
| file_reads | `index_join` | 10.18ms | 9.56ms | 0.9× | 0.9% | PASS |
| file_reads | `index_join_scan` | 4.12ms | 4.92ms | 1.2× | 0.9% | PASS |
| file_reads | `types_table_scan` | 883.61ms | 970.57ms | 1.1× | 1.5% | PASS |
| file_reads | `table_scan` | 1.05s | 1.06s | 1.0× | 2.9% | PASS |
| file_reads | `oltp_read_only` | 218.16ms | 153.62ms | 0.7× | 1.3% | PASS |
| file_writes | `oltp_bulk_insert` | 235.24ms | 318.35ms | 1.4× | 3.0% | PASS |
| file_writes | `oltp_insert` | 33.60ms | 45.44ms | 1.4× | 6.6% | PASS |
| file_writes | `oltp_update_index` | 163.63ms | 169.31ms | 1.0× | 1.7% | PASS |
| file_writes | `oltp_update_non_index` | 136.70ms | 117.58ms | 0.9× | 2.4% | PASS |
| file_writes | `oltp_delete_insert` | 133.18ms | 131.87ms | 1.0× | 1.9% | PASS |
| file_writes | `oltp_write_only` | 98.84ms | 93.48ms | 0.9× | 4.2% | PASS |
| file_writes | `types_delete_insert` | 88.27ms | 75.16ms | 0.9× | 4.9% | PASS |
| file_writes | `oltp_read_write` | 153.62ms | 167.40ms | 1.1× | 4.3% | PASS |
| ac_reads | `oltp_point_select` | 47.50ms | 46.45ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_range_select` | 18.33ms | 18.23ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_sum_range` | 16.29ms | 17.70ms | 1.1× | 1.0% | PASS |
| ac_reads | `oltp_order_range` | 3.34ms | 3.35ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 4.14ms | 4.21ms | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_index_scan` | 6.20ms | 6.61ms | 1.1× | 1.0% | PASS |
| ac_reads | `select_random_points` | 23.02ms | 25.34ms | 1.1× | 1.2% | PASS |
| ac_reads | `select_random_ranges` | 8.27ms | 8.31ms | 1.0× | 0.7% | PASS |
| ac_reads | `covering_index_scan` | 5.93ms | 5.40ms | 0.9× | 0.8% | PASS |
| ac_reads | `groupby_scan` | 29.80ms | 32.90ms | 1.1× | 0.9% | PASS |
| ac_reads | `index_join` | 7.95ms | 9.64ms | 1.2× | 1.3% | PASS |
| ac_reads | `index_join_scan` | 3.69ms | 4.90ms | 1.3× | 0.8% | PASS |
| ac_reads | `types_table_scan` | 864.74ms | 965.51ms | 1.1× | 0.8% | PASS |
| ac_reads | `table_scan` | 997.16ms | 1.05s | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_read_only` | 145.80ms | 152.00ms | 1.0× | 0.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.99ms | 63.81ms | 2.9× | 26.4% | PASS |
| ac_writes | `oltp_insert_ac` | 28.75ms | 89.48ms | 3.1× | 34.6% | PASS |
| ac_writes | `oltp_update_index_ac` | 32.41ms | 112.99ms | 3.5× | 40.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.41ms | 76.06ms | 3.4× | 27.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.34ms | 85.44ms | 3.7× | 18.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 31.08ms | 86.61ms | 2.8× | 42.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 27.47ms | 81.61ms | 3.0× | 30.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 36.24ms | 104.88ms | 2.9× | 19.9% | PASS |

</details>

</details>

## Version-control latency

Wall time: 1m 23s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 55.29ms | 130.00ms | 42.5% | 0.8% | PASS |
| `status_dirty_many_tables` | 57.51ms | 130.00ms | 44.2% | 0.6% | PASS |
| `diff_regular_working_one_table` | 53.19ms | 120.00ms | 44.3% | 0.8% | PASS |
| `diff_regular_working_many_tables` | 61.64ms | 140.00ms | 44.0% | 0.6% | PASS |
| `diff_stat_working_many_tables` | 61.08ms | 140.00ms | 43.6% | 0.6% | PASS |
| `diff_schema_working_many_tables` | 61.57ms | 140.00ms | 44.0% | 0.5% | PASS |
| `branch_list_many_branches` | 12.70ms | 35.00ms | 36.3% | 1.1% | PASS |
| `branch_create_delete` | 13.80ms | 40.00ms | 34.5% | 0.9% | PASS |
| `checkout_branch_clean` | 36.36ms | 150.00ms | 24.2% | 3.0% | PASS |
| `merge_data_no_conflicts` | 16.43ms | 50.00ms | 32.9% | 1.2% | PASS |
| `merge_schema_no_conflicts` | 12.47ms | 35.00ms | 35.6% | 1.9% | PASS |
| `merge_data_conflicts` | 18.31ms | 180.00ms | 10.2% | 1.0% | PASS |
| `merge_data_conflicts_with_resolve` | 18.32ms | 180.00ms | 10.2% | 1.0% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
