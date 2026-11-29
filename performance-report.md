# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-11-29 19:42 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261122.9.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/46293219209)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.84s | 9.26s | 1.0× | 1.2% | **PASS** |
| Writes | 1.76s | 3.00s | 1.7× | 1.0% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 9.59s | 9.45s | 1.0× | 1.0% | **PASS** |
| Writes | 3.38s | 3.91s | 1.2× | 2.5% | **PASS** |
| Autocommit writes | 607.82ms | 1.95s | 3.2× | 8.5% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.99s | 2.12s | 1.1× | 1.3% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.85s | 2.87s | 1.0× | 2.1% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.06s | 2.22s | 1.1× | 0.9% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.93s | 2.05s | 1.1× | 1.0% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 346.15ms | 569.25ms | 1.6× | 1.5% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 601.18ms | 1.07s | 1.8× | 1.6% | **FAIL** |
| In-memory | Writes | blobpk | 8 | 55 | 439.45ms | 760.00ms | 1.7× | 0.7% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 369.69ms | 604.69ms | 1.6× | 0.7% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 2.21s | 2.18s | 1.0× | 1.0% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 3.05s | 2.93s | 1.0× | 1.6% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.29s | 2.27s | 1.0× | 0.6% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.03s | 2.08s | 1.0× | 1.2% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 829.23ms | 856.40ms | 1.0× | 7.8% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 961.60ms | 1.18s | 1.2× | 5.2% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.14s | 1.21s | 1.1× | 3.7% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 453.80ms | 672.54ms | 1.5× | 1.3% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 2.09s | 2.18s | 1.0× | 1.2% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 3.07s | 2.97s | 1.0× | 1.6% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.14s | 2.27s | 1.1× | 0.7% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.98s | 2.09s | 1.1× | 1.3% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 159.22ms | 551.83ms | 3.5× | 16.0% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 211.50ms | 627.20ms | 3.0× | 7.1% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 157.74ms | 480.37ms | 3.0× | 10.5% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 79.36ms | 295.09ms | 3.7× | 4.8% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 18.39ms | 21.64ms | 1.2× | 1.3% | PASS |
| mem_reads | `oltp_range_select` | 8.60ms | 8.72ms | 1.0× | 2.7% | PASS |
| mem_reads | `oltp_sum_range` | 7.30ms | 8.38ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_order_range` | 2.11ms | 2.24ms | 1.1× | 1.8% | PASS |
| mem_reads | `oltp_distinct_range` | 2.92ms | 3.10ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 3.02ms | 3.70ms | 1.2× | 1.3% | PASS |
| mem_reads | `select_random_points` | 8.21ms | 8.78ms | 1.1× | 2.4% | PASS |
| mem_reads | `select_random_ranges` | 2.51ms | 3.06ms | 1.2× | 1.5% | PASS |
| mem_reads | `covering_index_scan` | 3.26ms | 3.10ms | 1.0× | 1.2% | PASS |
| mem_reads | `groupby_scan` | 25.39ms | 27.03ms | 1.1× | 0.8% | PASS |
| mem_reads | `index_join` | 4.51ms | 5.88ms | 1.3× | 1.0% | PASS |
| mem_reads | `index_join_scan` | 2.66ms | 3.71ms | 1.4× | 1.9% | PASS |
| mem_reads | `types_table_scan` | 854.49ms | 923.54ms | 1.1× | 0.6% | PASS |
| mem_reads | `table_scan` | 966.63ms | 1.01s | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_read_only` | 83.81ms | 89.34ms | 1.1× | 1.5% | PASS |
| mem_writes | `oltp_bulk_insert` | 134.60ms | 204.21ms | 1.5× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 11.63ms | 21.47ms | 1.8× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 40.29ms | 76.75ms | 1.9× | 1.6% | PASS |
| mem_writes | `oltp_update_non_index` | 30.19ms | 49.30ms | 1.6× | 1.3% | PASS |
| mem_writes | `oltp_delete_insert` | 36.91ms | 60.65ms | 1.6× | 1.8% | PASS |
| mem_writes | `oltp_write_only` | 18.44ms | 39.56ms | 2.1× | 1.1% | PASS |
| mem_writes | `types_delete_insert` | 20.09ms | 30.47ms | 1.5× | 2.4% | PASS |
| mem_writes | `oltp_read_write` | 54.00ms | 86.85ms | 1.6× | 2.3% | PASS |
| file_reads | `oltp_point_select` | 87.90ms | 38.05ms | 0.4× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 16.41ms | 10.49ms | 0.6× | 2.3% | PASS |
| file_reads | `oltp_sum_range` | 15.14ms | 10.28ms | 0.7× | 1.9% | PASS |
| file_reads | `oltp_order_range` | 3.01ms | 2.50ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_distinct_range` | 3.76ms | 3.33ms | 0.9× | 0.9% | PASS |
| file_reads | `oltp_index_scan` | 10.39ms | 5.88ms | 0.6× | 1.1% | PASS |
| file_reads | `select_random_points` | 16.49ms | 10.68ms | 0.6× | 2.9% | PASS |
| file_reads | `select_random_ranges` | 9.52ms | 4.82ms | 0.5× | 0.7% | PASS |
| file_reads | `covering_index_scan` | 10.51ms | 5.19ms | 0.5× | 1.0% | PASS |
| file_reads | `groupby_scan` | 26.24ms | 27.28ms | 1.0× | 0.7% | PASS |
| file_reads | `index_join` | 8.49ms | 7.47ms | 0.9× | 1.1% | PASS |
| file_reads | `index_join_scan` | 3.53ms | 4.00ms | 1.1× | 1.2% | PASS |
| file_reads | `types_table_scan` | 854.70ms | 922.77ms | 1.1× | 0.6% | PASS |
| file_reads | `table_scan` | 968.52ms | 1.01s | 1.0× | 0.7% | PASS |
| file_reads | `oltp_read_only` | 177.25ms | 112.12ms | 0.6× | 0.8% | PASS |
| file_writes | `oltp_bulk_insert` | 170.45ms | 247.60ms | 1.5× | 4.1% | PASS |
| file_writes | `oltp_insert` | 21.02ms | 28.18ms | 1.3× | 10.0% | PASS |
| file_writes | `oltp_update_index` | 137.67ms | 128.07ms | 0.9× | 7.1% | PASS |
| file_writes | `oltp_update_non_index` | 108.66ms | 97.29ms | 0.9× | 8.5% | PASS |
| file_writes | `oltp_delete_insert` | 112.50ms | 107.94ms | 1.0× | 2.0% | PASS |
| file_writes | `oltp_write_only` | 81.89ms | 68.40ms | 0.8× | 2.4% | PASS |
| file_writes | `types_delete_insert` | 65.37ms | 50.53ms | 0.8× | 12.8% | PASS |
| file_writes | `oltp_read_write` | 131.67ms | 128.38ms | 1.0× | 22.6% | PASS |
| ac_reads | `oltp_point_select` | 40.27ms | 38.28ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_range_select` | 11.73ms | 10.55ms | 0.9× | 3.0% | PASS |
| ac_reads | `oltp_sum_range` | 10.50ms | 10.37ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_order_range` | 2.58ms | 2.51ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_distinct_range` | 3.30ms | 3.34ms | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_index_scan` | 5.59ms | 5.82ms | 1.0× | 1.2% | PASS |
| ac_reads | `select_random_points` | 10.86ms | 10.54ms | 1.0× | 0.7% | PASS |
| ac_reads | `select_random_ranges` | 4.94ms | 4.82ms | 1.0× | 0.9% | PASS |
| ac_reads | `covering_index_scan` | 5.86ms | 5.21ms | 0.9× | 1.2% | PASS |
| ac_reads | `groupby_scan` | 25.91ms | 27.35ms | 1.1× | 0.6% | PASS |
| ac_reads | `index_join` | 6.17ms | 7.54ms | 1.2× | 1.4% | PASS |
| ac_reads | `index_join_scan` | 3.16ms | 4.07ms | 1.3× | 1.9% | PASS |
| ac_reads | `types_table_scan` | 851.60ms | 923.66ms | 1.1× | 0.5% | PASS |
| ac_reads | `table_scan` | 990.39ms | 1.02s | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_read_only` | 114.10ms | 112.70ms | 1.0× | 2.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 17.02ms | 50.12ms | 2.9× | 13.0% | PASS |
| ac_writes | `oltp_insert_ac` | 19.64ms | 63.37ms | 3.2× | 11.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 20.24ms | 73.11ms | 3.6× | 8.3% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 18.70ms | 61.92ms | 3.3× | 16.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 20.90ms | 80.04ms | 3.8× | 29.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 20.72ms | 76.94ms | 3.7× | 25.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 17.76ms | 66.41ms | 3.7× | 21.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 24.24ms | 79.90ms | 3.3× | 15.2% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 37.84ms | 39.78ms | 1.1× | 2.7% | PASS |
| mem_reads | `oltp_range_select` | 17.70ms | 14.41ms | 0.8× | 2.5% | PASS |
| mem_reads | `oltp_sum_range` | 16.08ms | 14.01ms | 0.9× | 2.3% | PASS |
| mem_reads | `oltp_order_range` | 3.40ms | 3.32ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 4.41ms | 4.42ms | 1.0× | 0.9% | PASS |
| mem_reads | `oltp_index_scan` | 4.04ms | 6.42ms | 1.6× | 1.7% | PASS |
| mem_reads | `select_random_points` | 22.85ms | 21.30ms | 0.9× | 2.7% | PASS |
| mem_reads | `select_random_ranges` | 3.61ms | 5.46ms | 1.5× | 1.9% | PASS |
| mem_reads | `covering_index_scan` | 4.20ms | 4.89ms | 1.2× | 1.5% | PASS |
| mem_reads | `groupby_scan` | 35.16ms | 35.04ms | 1.0× | 1.2% | PASS |
| mem_reads | `index_join` | 10.98ms | 9.90ms | 0.9× | 2.4% | PASS |
| mem_reads | `index_join_scan` | 4.00ms | 5.60ms | 1.4× | 2.7% | PASS |
| mem_reads | `types_table_scan` | 1.19s | 1.23s | 1.0× | 2.8% | PASS |
| mem_reads | `table_scan` | 1.35s | 1.33s | 1.0× | 2.1% | PASS |
| mem_reads | `oltp_read_only` | 148.08ms | 143.87ms | 1.0× | 1.6% | PASS |
| mem_writes | `oltp_bulk_insert` | 233.91ms | 382.23ms | 1.6× | 1.2% | PASS |
| mem_writes | `oltp_insert` | 17.62ms | 40.65ms | 2.3× | 1.1% | FAIL |
| mem_writes | `oltp_update_index` | 68.80ms | 155.15ms | 2.3× | 2.3% | PASS |
| mem_writes | `oltp_update_non_index` | 51.05ms | 94.33ms | 1.8× | 2.6% | PASS |
| mem_writes | `oltp_delete_insert` | 57.23ms | 115.41ms | 2.0× | 1.7% | PASS |
| mem_writes | `oltp_write_only` | 29.70ms | 68.81ms | 2.3× | 2.2% | FAIL |
| mem_writes | `types_delete_insert` | 40.34ms | 60.22ms | 1.5× | 1.4% | PASS |
| mem_writes | `oltp_read_write` | 102.54ms | 153.43ms | 1.5× | 1.4% | PASS |
| file_reads | `oltp_point_select` | 108.25ms | 57.43ms | 0.5× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 25.72ms | 16.33ms | 0.6× | 1.6% | PASS |
| file_reads | `oltp_sum_range` | 23.87ms | 16.02ms | 0.7× | 1.9% | PASS |
| file_reads | `oltp_order_range` | 4.47ms | 3.60ms | 0.8× | 1.9% | PASS |
| file_reads | `oltp_distinct_range` | 5.58ms | 4.74ms | 0.8× | 1.8% | PASS |
| file_reads | `oltp_index_scan` | 11.38ms | 8.34ms | 0.7× | 1.5% | PASS |
| file_reads | `select_random_points` | 32.31ms | 23.89ms | 0.7× | 2.7% | PASS |
| file_reads | `select_random_ranges` | 10.66ms | 7.25ms | 0.7× | 0.7% | PASS |
| file_reads | `covering_index_scan` | 11.59ms | 6.76ms | 0.6× | 1.2% | PASS |
| file_reads | `groupby_scan` | 36.48ms | 35.35ms | 1.0× | 0.8% | PASS |
| file_reads | `index_join` | 15.72ms | 11.29ms | 0.7× | 1.8% | PASS |
| file_reads | `index_join_scan` | 4.94ms | 5.93ms | 1.2× | 2.3% | PASS |
| file_reads | `types_table_scan` | 1.16s | 1.23s | 1.1× | 2.2% | PASS |
| file_reads | `table_scan` | 1.35s | 1.33s | 1.0× | 1.5% | PASS |
| file_reads | `oltp_read_only` | 252.65ms | 171.23ms | 0.7× | 1.0% | PASS |
| file_writes | `oltp_bulk_insert` | 259.79ms | 398.35ms | 1.5× | 0.9% | PASS |
| file_writes | `oltp_insert` | 25.87ms | 48.04ms | 1.9× | 2.5% | PASS |
| file_writes | `oltp_update_index` | 135.04ms | 173.73ms | 1.3× | 7.9% | PASS |
| file_writes | `oltp_update_non_index` | 105.28ms | 109.83ms | 1.0× | 9.1% | PASS |
| file_writes | `oltp_delete_insert` | 100.51ms | 128.76ms | 1.3× | 1.5% | PASS |
| file_writes | `oltp_write_only` | 93.69ms | 81.11ms | 0.9× | 11.1% | PASS |
| file_writes | `types_delete_insert` | 75.69ms | 69.15ms | 0.9× | 1.7% | PASS |
| file_writes | `oltp_read_write` | 165.72ms | 168.57ms | 1.0× | 9.6% | PASS |
| ac_reads | `oltp_point_select` | 60.17ms | 57.56ms | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_range_select` | 20.48ms | 16.42ms | 0.8× | 1.8% | PASS |
| ac_reads | `oltp_sum_range` | 18.82ms | 16.11ms | 0.9× | 2.2% | PASS |
| ac_reads | `oltp_order_range` | 3.90ms | 3.57ms | 0.9× | 1.6% | PASS |
| ac_reads | `oltp_distinct_range` | 4.88ms | 4.70ms | 1.0× | 2.1% | PASS |
| ac_reads | `oltp_index_scan` | 6.74ms | 8.36ms | 1.2× | 1.3% | PASS |
| ac_reads | `select_random_points` | 26.55ms | 23.95ms | 0.9× | 2.8% | PASS |
| ac_reads | `select_random_ranges` | 5.98ms | 7.17ms | 1.2× | 0.9% | PASS |
| ac_reads | `covering_index_scan` | 6.99ms | 6.71ms | 1.0× | 1.2% | PASS |
| ac_reads | `groupby_scan` | 35.66ms | 35.39ms | 1.0× | 0.7% | PASS |
| ac_reads | `index_join` | 13.23ms | 11.22ms | 0.8× | 3.0% | PASS |
| ac_reads | `index_join_scan` | 4.39ms | 5.96ms | 1.4× | 2.2% | PASS |
| ac_reads | `types_table_scan` | 1.26s | 1.25s | 1.0× | 1.2% | PASS |
| ac_reads | `table_scan` | 1.42s | 1.35s | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_read_only` | 188.34ms | 174.57ms | 0.9× | 0.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.26ms | 60.86ms | 2.7× | 4.5% | PASS |
| ac_writes | `oltp_insert_ac` | 27.67ms | 73.78ms | 2.7× | 7.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.67ms | 88.52ms | 3.2× | 6.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 23.64ms | 71.44ms | 3.0× | 6.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 26.25ms | 81.12ms | 3.1× | 6.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 26.29ms | 81.22ms | 3.1× | 7.5% | PASS |
| ac_writes | `types_delete_insert_ac` | 24.38ms | 80.33ms | 3.3× | 10.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 33.34ms | 89.92ms | 2.7× | 8.9% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 26.58ms | 27.36ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_range_select` | 13.02ms | 10.52ms | 0.8× | 1.1% | PASS |
| mem_reads | `oltp_sum_range` | 11.76ms | 10.27ms | 0.9× | 0.8% | PASS |
| mem_reads | `oltp_order_range` | 2.68ms | 2.51ms | 0.9× | 1.0% | PASS |
| mem_reads | `oltp_distinct_range` | 3.46ms | 3.38ms | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 3.10ms | 4.42ms | 1.4× | 1.1% | PASS |
| mem_reads | `select_random_points` | 16.21ms | 15.43ms | 1.0× | 0.9% | PASS |
| mem_reads | `select_random_ranges` | 2.67ms | 4.08ms | 1.5× | 1.0% | PASS |
| mem_reads | `covering_index_scan` | 3.29ms | 3.33ms | 1.0× | 0.9% | PASS |
| mem_reads | `groupby_scan` | 27.70ms | 28.33ms | 1.0× | 0.8% | PASS |
| mem_reads | `index_join` | 8.39ms | 6.78ms | 0.8× | 1.2% | PASS |
| mem_reads | `index_join_scan` | 3.06ms | 4.46ms | 1.5× | 1.7% | PASS |
| mem_reads | `types_table_scan` | 864.35ms | 957.14ms | 1.1× | 0.5% | PASS |
| mem_reads | `table_scan` | 966.55ms | 1.04s | 1.1× | 0.4% | PASS |
| mem_reads | `oltp_read_only` | 104.56ms | 101.87ms | 1.0× | 0.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 177.84ms | 274.26ms | 1.5× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 13.96ms | 29.82ms | 2.1× | 0.6% | PASS |
| mem_writes | `oltp_update_index` | 49.13ms | 109.08ms | 2.2× | 0.6% | PASS |
| mem_writes | `oltp_update_non_index` | 36.91ms | 65.78ms | 1.8× | 0.7% | PASS |
| mem_writes | `oltp_delete_insert` | 40.35ms | 81.49ms | 2.0× | 0.6% | PASS |
| mem_writes | `oltp_write_only` | 21.67ms | 49.50ms | 2.3× | 0.7% | PASS |
| mem_writes | `types_delete_insert` | 28.75ms | 41.67ms | 1.4× | 0.8% | PASS |
| mem_writes | `oltp_read_write` | 70.85ms | 108.39ms | 1.5× | 0.5% | PASS |
| file_reads | `oltp_point_select` | 95.24ms | 44.23ms | 0.5× | 0.6% | PASS |
| file_reads | `oltp_range_select` | 20.79ms | 12.38ms | 0.6× | 0.7% | PASS |
| file_reads | `oltp_sum_range` | 19.33ms | 12.15ms | 0.6× | 0.8% | PASS |
| file_reads | `oltp_order_range` | 3.55ms | 2.79ms | 0.8× | 0.6% | PASS |
| file_reads | `oltp_distinct_range` | 4.33ms | 3.65ms | 0.8× | 0.8% | PASS |
| file_reads | `oltp_index_scan` | 10.27ms | 6.58ms | 0.6× | 0.7% | PASS |
| file_reads | `select_random_points` | 24.07ms | 17.46ms | 0.7× | 0.7% | PASS |
| file_reads | `select_random_ranges` | 9.62ms | 5.92ms | 0.6× | 0.6% | PASS |
| file_reads | `covering_index_scan` | 10.53ms | 5.52ms | 0.5× | 0.6% | PASS |
| file_reads | `groupby_scan` | 28.64ms | 28.63ms | 1.0× | 0.5% | PASS |
| file_reads | `index_join` | 12.78ms | 8.65ms | 0.7× | 0.9% | PASS |
| file_reads | `index_join_scan` | 4.01ms | 4.85ms | 1.2× | 1.2% | PASS |
| file_reads | `types_table_scan` | 873.44ms | 955.60ms | 1.1× | 0.6% | PASS |
| file_reads | `table_scan` | 973.72ms | 1.04s | 1.1× | 0.4% | PASS |
| file_reads | `oltp_read_only` | 204.47ms | 126.01ms | 0.6× | 0.5% | PASS |
| file_writes | `oltp_bulk_insert` | 242.90ms | 338.85ms | 1.4× | 2.3% | PASS |
| file_writes | `oltp_insert` | 31.22ms | 54.09ms | 1.7× | 4.6% | PASS |
| file_writes | `oltp_update_index` | 159.10ms | 188.74ms | 1.2× | 3.1% | PASS |
| file_writes | `oltp_update_non_index` | 134.62ms | 126.58ms | 0.9× | 2.4% | PASS |
| file_writes | `oltp_delete_insert` | 162.99ms | 149.31ms | 0.9× | 11.5% | PASS |
| file_writes | `oltp_write_only` | 116.41ms | 104.64ms | 0.9× | 8.4% | PASS |
| file_writes | `types_delete_insert` | 121.09ms | 82.37ms | 0.7× | 4.4% | PASS |
| file_writes | `oltp_read_write` | 168.53ms | 160.87ms | 1.0× | 2.1% | PASS |
| ac_reads | `oltp_point_select` | 47.93ms | 44.37ms | 0.9× | 0.7% | PASS |
| ac_reads | `oltp_range_select` | 15.87ms | 12.38ms | 0.8× | 0.7% | PASS |
| ac_reads | `oltp_sum_range` | 14.62ms | 12.14ms | 0.8× | 0.7% | PASS |
| ac_reads | `oltp_order_range` | 3.12ms | 2.78ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 3.86ms | 3.63ms | 0.9× | 0.6% | PASS |
| ac_reads | `oltp_index_scan` | 5.62ms | 6.58ms | 1.2× | 0.8% | PASS |
| ac_reads | `select_random_points` | 19.23ms | 17.47ms | 0.9× | 0.7% | PASS |
| ac_reads | `select_random_ranges` | 4.94ms | 5.93ms | 1.2× | 0.7% | PASS |
| ac_reads | `covering_index_scan` | 5.84ms | 5.52ms | 0.9× | 0.6% | PASS |
| ac_reads | `groupby_scan` | 28.21ms | 28.55ms | 1.0× | 0.6% | PASS |
| ac_reads | `index_join` | 10.45ms | 8.65ms | 0.8× | 0.8% | PASS |
| ac_reads | `index_join_scan` | 3.59ms | 4.83ms | 1.3× | 0.8% | PASS |
| ac_reads | `types_table_scan` | 873.16ms | 955.13ms | 1.1× | 0.5% | PASS |
| ac_reads | `table_scan` | 970.93ms | 1.04s | 1.1× | 0.4% | PASS |
| ac_reads | `oltp_read_only` | 136.02ms | 125.59ms | 0.9× | 0.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 17.57ms | 49.60ms | 2.8× | 14.4% | PASS |
| ac_writes | `oltp_insert_ac` | 19.77ms | 60.73ms | 3.1× | 10.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 20.83ms | 69.19ms | 3.3× | 10.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 17.25ms | 54.80ms | 3.2× | 11.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 20.14ms | 61.66ms | 3.1× | 6.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 19.33ms | 61.73ms | 3.2× | 8.7% | PASS |
| ac_writes | `types_delete_insert_ac` | 18.24ms | 57.13ms | 3.1× | 10.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 24.60ms | 65.51ms | 2.7× | 9.6% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.46ms | 25.62ms | 1.2× | 0.9% | PASS |
| mem_reads | `oltp_range_select` | 14.00ms | 14.12ms | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_sum_range` | 13.38ms | 13.56ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_order_range` | 2.65ms | 2.72ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 3.33ms | 3.42ms | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 3.18ms | 4.22ms | 1.3× | 1.2% | PASS |
| mem_reads | `select_random_points` | 19.27ms | 22.74ms | 1.2× | 1.0% | PASS |
| mem_reads | `select_random_ranges` | 5.11ms | 5.94ms | 1.2× | 1.0% | PASS |
| mem_reads | `covering_index_scan` | 2.58ms | 2.80ms | 1.1× | 1.4% | PASS |
| mem_reads | `groupby_scan` | 25.43ms | 27.72ms | 1.1× | 0.3% | PASS |
| mem_reads | `index_join` | 5.75ms | 7.76ms | 1.4× | 0.7% | PASS |
| mem_reads | `index_join_scan` | 2.90ms | 4.54ms | 1.6× | 1.5% | PASS |
| mem_reads | `types_table_scan` | 804.56ms | 860.69ms | 1.1× | 0.8% | PASS |
| mem_reads | `table_scan` | 908.40ms | 942.42ms | 1.0× | 2.4% | PASS |
| mem_reads | `oltp_read_only` | 102.50ms | 110.86ms | 1.1× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 143.47ms | 201.82ms | 1.4× | 0.4% | PASS |
| mem_writes | `oltp_insert` | 11.99ms | 21.92ms | 1.8× | 0.6% | PASS |
| mem_writes | `oltp_update_index` | 45.33ms | 86.74ms | 1.9× | 1.2% | PASS |
| mem_writes | `oltp_update_non_index` | 31.99ms | 55.78ms | 1.7× | 0.7% | PASS |
| mem_writes | `oltp_delete_insert` | 33.13ms | 63.15ms | 1.9× | 0.8% | PASS |
| mem_writes | `oltp_write_only` | 18.39ms | 39.39ms | 2.1× | 0.7% | PASS |
| mem_writes | `types_delete_insert` | 20.67ms | 33.79ms | 1.6× | 0.7% | PASS |
| mem_writes | `oltp_read_write` | 64.72ms | 102.08ms | 1.6× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 43.39ms | 30.67ms | 0.7× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 15.78ms | 14.48ms | 0.9× | 1.0% | PASS |
| file_reads | `oltp_sum_range` | 15.17ms | 13.97ms | 0.9× | 1.2% | PASS |
| file_reads | `oltp_order_range` | 2.84ms | 2.75ms | 1.0× | 1.4% | PASS |
| file_reads | `oltp_distinct_range` | 3.49ms | 3.45ms | 1.0× | 1.5% | PASS |
| file_reads | `oltp_index_scan` | 5.49ms | 4.84ms | 0.9× | 1.0% | PASS |
| file_reads | `select_random_points` | 21.58ms | 23.54ms | 1.1× | 1.0% | PASS |
| file_reads | `select_random_ranges` | 7.33ms | 6.42ms | 0.9× | 1.0% | PASS |
| file_reads | `covering_index_scan` | 4.81ms | 3.34ms | 0.7× | 1.9% | PASS |
| file_reads | `groupby_scan` | 25.72ms | 27.86ms | 1.1× | 0.6% | PASS |
| file_reads | `index_join` | 7.02ms | 8.11ms | 1.2× | 2.2% | PASS |
| file_reads | `index_join_scan` | 3.09ms | 4.51ms | 1.5× | 3.6% | PASS |
| file_reads | `types_table_scan` | 808.03ms | 866.96ms | 1.1× | 0.7% | PASS |
| file_reads | `table_scan` | 933.19ms | 949.15ms | 1.0× | 2.9% | PASS |
| file_reads | `oltp_read_only` | 128.20ms | 116.80ms | 0.9× | 1.2% | PASS |
| file_writes | `oltp_bulk_insert` | 153.94ms | 212.46ms | 1.4× | 0.6% | PASS |
| file_writes | `oltp_insert` | 15.24ms | 26.40ms | 1.7× | 0.9% | PASS |
| file_writes | `oltp_update_index` | 59.44ms | 98.03ms | 1.6× | 1.8% | PASS |
| file_writes | `oltp_update_non_index` | 43.94ms | 64.85ms | 1.5× | 1.5% | PASS |
| file_writes | `oltp_delete_insert` | 45.11ms | 71.64ms | 1.6× | 1.5% | PASS |
| file_writes | `oltp_write_only` | 28.95ms | 46.83ms | 1.6× | 1.5% | PASS |
| file_writes | `types_delete_insert` | 29.07ms | 40.00ms | 1.4× | 1.2% | PASS |
| file_writes | `oltp_read_write` | 78.11ms | 112.34ms | 1.4× | 1.1% | PASS |
| ac_reads | `oltp_point_select` | 29.11ms | 30.78ms | 1.1× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 14.96ms | 14.73ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_sum_range` | 14.58ms | 14.23ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_order_range` | 2.81ms | 2.83ms | 1.0× | 2.3% | PASS |
| ac_reads | `oltp_distinct_range` | 3.48ms | 3.54ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_index_scan` | 4.19ms | 4.92ms | 1.2× | 2.0% | PASS |
| ac_reads | `select_random_points` | 20.74ms | 24.17ms | 1.2× | 0.8% | PASS |
| ac_reads | `select_random_ranges` | 6.00ms | 6.60ms | 1.1× | 1.6% | PASS |
| ac_reads | `covering_index_scan` | 3.46ms | 3.51ms | 1.0× | 1.3% | PASS |
| ac_reads | `groupby_scan` | 25.84ms | 28.21ms | 1.1× | 0.5% | PASS |
| ac_reads | `index_join` | 6.51ms | 8.63ms | 1.3× | 2.0% | PASS |
| ac_reads | `index_join_scan` | 3.21ms | 4.73ms | 1.5× | 2.3% | PASS |
| ac_reads | `types_table_scan` | 813.79ms | 872.23ms | 1.1× | 2.0% | PASS |
| ac_reads | `table_scan` | 919.69ms | 953.71ms | 1.0× | 2.8% | PASS |
| ac_reads | `oltp_read_only` | 111.63ms | 116.89ms | 1.0× | 1.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.69ms | 28.57ms | 3.3× | 5.0% | PASS |
| ac_writes | `oltp_insert_ac` | 9.88ms | 36.97ms | 3.7× | 4.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.67ms | 42.94ms | 4.0× | 3.9% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.94ms | 32.24ms | 3.6× | 6.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.63ms | 38.39ms | 4.0× | 5.5% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.82ms | 39.03ms | 4.0× | 4.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.52ms | 33.27ms | 3.9× | 6.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.21ms | 43.68ms | 3.3× | 4.1% | PASS |

</details>

</details>

## Version-control latency

Wall time: 1m 32s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 58.31ms | 130.00ms | 44.9% | 1.2% | PASS |
| `status_dirty_many_tables` | 60.26ms | 130.00ms | 46.4% | 0.7% | PASS |
| `diff_regular_working_one_table` | 55.59ms | 120.00ms | 46.3% | 0.6% | PASS |
| `diff_regular_working_many_tables` | 64.86ms | 140.00ms | 46.3% | 2.1% | PASS |
| `diff_stat_working_many_tables` | 64.86ms | 140.00ms | 46.3% | 1.5% | PASS |
| `diff_schema_working_many_tables` | 63.85ms | 140.00ms | 45.6% | 1.7% | PASS |
| `branch_list_many_branches` | 13.48ms | 35.00ms | 38.5% | 1.2% | PASS |
| `branch_create_delete` | 15.23ms | 40.00ms | 38.1% | 1.3% | PASS |
| `checkout_branch_clean` | 98.64ms | 150.00ms | 65.8% | 12.1% | PASS |
| `merge_data_no_conflicts` | 26.64ms | 50.00ms | 53.3% | 1.6% | PASS |
| `merge_schema_no_conflicts` | 13.78ms | 35.00ms | 39.4% | 3.0% | PASS |
| `merge_data_conflicts` | 19.33ms | 180.00ms | 10.7% | 1.6% | PASS |
| `merge_data_conflicts_with_resolve` | 20.38ms | 180.00ms | 11.3% | 2.2% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
