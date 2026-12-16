# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-16 21:09 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/49885963122)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.21s | 8.29s | 1.0× | 1.9% | **PASS** |
| Writes | 1.52s | 2.53s | 1.7× | 1.3% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.74s | 8.37s | 1.0× | 1.4% | **PASS** |
| Writes | 3.28s | 3.60s | 1.1× | 2.7% | **FAIL** |
| Autocommit writes | 571.25ms | 1.74s | 3.1× | 5.6% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.79s | 1.91s | 1.1× | 1.3% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.68s | 2.46s | 0.9× | 2.1% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.81s | 1.87s | 1.0× | 2.9% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.92s | 2.05s | 1.1× | 1.0% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 266.37ms | 447.61ms | 1.7× | 1.1% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 509.71ms | 829.72ms | 1.6× | 2.0% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 374.47ms | 649.57ms | 1.7× | 2.0% | **FAIL** |
| In-memory | Writes | compositepk | 8 | 55 | 368.16ms | 600.18ms | 1.6× | 0.8% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 1.87s | 1.93s | 1.0× | 1.2% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.94s | 2.52s | 0.9× | 1.2% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 1.92s | 1.85s | 1.0× | 2.0% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.01s | 2.08s | 1.0× | 1.0% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 350.55ms | 523.80ms | 1.5× | 1.3% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.47s | 1.37s | 0.9× | 15.6% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.03s | 1.06s | 1.0× | 5.5% | **FAIL** |
| File-backed | Writes | compositepk | 8 | 55 | 435.36ms | 643.38ms | 1.5× | 1.9% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.88s | 1.94s | 1.0× | 1.5% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 2.45s | 2.38s | 1.0× | 1.8% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.84s | 1.86s | 1.0× | 2.7% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.96s | 2.07s | 1.1× | 1.2% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 76.13ms | 286.62ms | 3.8× | 5.1% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 193.55ms | 658.30ms | 3.4× | 28.7% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 222.17ms | 506.71ms | 2.3× | 5.7% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 79.39ms | 291.19ms | 3.7× | 4.7% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 14.71ms | 17.32ms | 1.2× | 2.0% | PASS |
| mem_reads | `oltp_range_select` | 7.21ms | 7.50ms | 1.0× | 3.3% | PASS |
| mem_reads | `oltp_sum_range` | 6.39ms | 7.24ms | 1.1× | 3.1% | PASS |
| mem_reads | `oltp_order_range` | 1.93ms | 2.00ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 2.51ms | 2.67ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 2.61ms | 3.31ms | 1.3× | 1.7% | PASS |
| mem_reads | `select_random_points` | 7.59ms | 8.12ms | 1.1× | 3.4% | PASS |
| mem_reads | `select_random_ranges` | 2.14ms | 2.44ms | 1.1× | 3.7% | PASS |
| mem_reads | `covering_index_scan` | 2.56ms | 2.60ms | 1.0× | 0.8% | PASS |
| mem_reads | `groupby_scan` | 21.99ms | 23.68ms | 1.1× | 0.8% | PASS |
| mem_reads | `index_join` | 4.13ms | 5.63ms | 1.4× | 0.8% | PASS |
| mem_reads | `index_join_scan` | 2.34ms | 3.56ms | 1.5× | 2.3% | PASS |
| mem_reads | `types_table_scan` | 770.17ms | 828.50ms | 1.1× | 0.3% | PASS |
| mem_reads | `table_scan` | 880.49ms | 917.42ms | 1.0× | 0.5% | PASS |
| mem_reads | `oltp_read_only` | 68.01ms | 76.17ms | 1.1× | 0.6% | PASS |
| mem_writes | `oltp_bulk_insert` | 101.64ms | 156.01ms | 1.5× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 9.25ms | 16.64ms | 1.8× | 0.5% | PASS |
| mem_writes | `oltp_update_index` | 33.39ms | 65.31ms | 2.0× | 1.1% | PASS |
| mem_writes | `oltp_update_non_index` | 21.64ms | 38.81ms | 1.8× | 1.1% | PASS |
| mem_writes | `oltp_delete_insert` | 28.86ms | 46.70ms | 1.6× | 1.4% | PASS |
| mem_writes | `oltp_write_only` | 14.03ms | 29.65ms | 2.1× | 1.7% | PASS |
| mem_writes | `types_delete_insert` | 15.39ms | 24.35ms | 1.6× | 1.4% | PASS |
| mem_writes | `oltp_read_write` | 42.17ms | 70.16ms | 1.7× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 36.32ms | 22.27ms | 0.6× | 0.7% | PASS |
| file_reads | `oltp_range_select` | 10.05ms | 8.35ms | 0.8× | 1.4% | PASS |
| file_reads | `oltp_sum_range` | 9.59ms | 8.29ms | 0.9× | 1.0% | PASS |
| file_reads | `oltp_order_range` | 2.25ms | 2.14ms | 0.9× | 1.5% | PASS |
| file_reads | `oltp_distinct_range` | 2.89ms | 2.85ms | 1.0× | 1.8% | PASS |
| file_reads | `oltp_index_scan` | 5.09ms | 4.13ms | 0.8× | 1.5% | PASS |
| file_reads | `select_random_points` | 11.05ms | 9.77ms | 0.9× | 1.7% | PASS |
| file_reads | `select_random_ranges` | 4.42ms | 3.09ms | 0.7× | 1.6% | PASS |
| file_reads | `covering_index_scan` | 4.81ms | 3.15ms | 0.7× | 1.2% | PASS |
| file_reads | `groupby_scan` | 22.47ms | 23.66ms | 1.1× | 0.7% | PASS |
| file_reads | `index_join` | 5.43ms | 6.01ms | 1.1× | 1.0% | PASS |
| file_reads | `index_join_scan` | 2.68ms | 3.76ms | 1.4× | 1.7% | PASS |
| file_reads | `types_table_scan` | 772.27ms | 829.87ms | 1.1× | 0.4% | PASS |
| file_reads | `table_scan` | 877.70ms | 918.78ms | 1.0× | 0.6% | PASS |
| file_reads | `oltp_read_only` | 100.72ms | 84.36ms | 0.8× | 1.0% | PASS |
| file_writes | `oltp_bulk_insert` | 109.19ms | 164.93ms | 1.5× | 0.7% | PASS |
| file_writes | `oltp_insert` | 12.43ms | 19.03ms | 1.5× | 1.4% | PASS |
| file_writes | `oltp_update_index` | 46.10ms | 76.94ms | 1.7× | 1.0% | PASS |
| file_writes | `oltp_update_non_index` | 34.61ms | 51.74ms | 1.5× | 1.3% | PASS |
| file_writes | `oltp_delete_insert` | 41.99ms | 61.30ms | 1.5× | 1.3% | PASS |
| file_writes | `oltp_write_only` | 26.17ms | 38.94ms | 1.5× | 1.3% | PASS |
| file_writes | `types_delete_insert` | 24.01ms | 28.39ms | 1.2× | 1.5% | PASS |
| file_writes | `oltp_read_write` | 56.06ms | 82.52ms | 1.5× | 1.3% | PASS |
| ac_reads | `oltp_point_select` | 23.01ms | 23.23ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_range_select` | 9.30ms | 8.62ms | 0.9× | 1.4% | PASS |
| ac_reads | `oltp_sum_range` | 8.52ms | 8.39ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_order_range` | 2.13ms | 2.16ms | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_distinct_range` | 2.80ms | 2.87ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_index_scan` | 3.77ms | 4.23ms | 1.1× | 1.6% | PASS |
| ac_reads | `select_random_points` | 10.06ms | 10.03ms | 1.0× | 1.9% | PASS |
| ac_reads | `select_random_ranges` | 3.17ms | 3.13ms | 1.0× | 2.7% | PASS |
| ac_reads | `covering_index_scan` | 3.42ms | 3.33ms | 1.0× | 1.5% | PASS |
| ac_reads | `groupby_scan` | 22.08ms | 23.75ms | 1.1× | 0.6% | PASS |
| ac_reads | `index_join` | 4.84ms | 6.29ms | 1.3× | 1.9% | PASS |
| ac_reads | `index_join_scan` | 2.67ms | 3.85ms | 1.4× | 2.6% | PASS |
| ac_reads | `types_table_scan` | 804.81ms | 835.74ms | 1.0× | 1.6% | PASS |
| ac_reads | `table_scan` | 897.79ms | 920.99ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_read_only` | 80.41ms | 84.41ms | 1.0× | 0.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.46ms | 28.14ms | 3.3× | 6.1% | PASS |
| ac_writes | `oltp_insert_ac` | 9.52ms | 35.80ms | 3.8× | 4.8% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.36ms | 42.44ms | 4.1× | 3.8% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.60ms | 31.25ms | 3.6× | 5.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.44ms | 38.55ms | 4.1× | 5.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.46ms | 36.62ms | 3.9× | 4.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.39ms | 33.04ms | 3.9× | 5.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 11.91ms | 40.78ms | 3.4× | 3.9% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 34.12ms | 30.70ms | 0.9× | 2.2% | PASS |
| mem_reads | `oltp_range_select` | 16.46ms | 11.50ms | 0.7× | 2.1% | PASS |
| mem_reads | `oltp_sum_range` | 14.72ms | 11.36ms | 0.8× | 2.2% | PASS |
| mem_reads | `oltp_order_range` | 2.96ms | 2.66ms | 0.9× | 1.5% | PASS |
| mem_reads | `oltp_distinct_range` | 3.69ms | 3.48ms | 0.9× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.42ms | 5.20ms | 1.5× | 2.1% | PASS |
| mem_reads | `select_random_points` | 22.97ms | 17.71ms | 0.8× | 4.7% | PASS |
| mem_reads | `select_random_ranges` | 3.07ms | 4.37ms | 1.4× | 1.2% | PASS |
| mem_reads | `covering_index_scan` | 3.56ms | 4.06ms | 1.1× | 2.0% | PASS |
| mem_reads | `groupby_scan` | 29.63ms | 29.38ms | 1.0× | 0.7% | PASS |
| mem_reads | `index_join` | 10.99ms | 8.51ms | 0.8× | 2.6% | PASS |
| mem_reads | `index_join_scan` | 3.77ms | 5.26ms | 1.4× | 4.3% | PASS |
| mem_reads | `types_table_scan` | 1.15s | 1.07s | 0.9× | 0.9% | PASS |
| mem_reads | `table_scan` | 1.26s | 1.15s | 0.9× | 1.1% | PASS |
| mem_reads | `oltp_read_only` | 124.60ms | 108.56ms | 0.9× | 2.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 179.02ms | 281.16ms | 1.6× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 14.04ms | 31.32ms | 2.2× | 1.1% | PASS |
| mem_writes | `oltp_update_index` | 60.70ms | 125.33ms | 2.1× | 2.4% | PASS |
| mem_writes | `oltp_update_non_index` | 45.38ms | 73.22ms | 1.6× | 2.9% | PASS |
| mem_writes | `oltp_delete_insert` | 48.84ms | 90.47ms | 1.9× | 2.0% | PASS |
| mem_writes | `oltp_write_only` | 25.34ms | 53.88ms | 2.1× | 2.4% | PASS |
| mem_writes | `types_delete_insert` | 36.44ms | 48.15ms | 1.3× | 1.2% | PASS |
| mem_writes | `oltp_read_write` | 99.94ms | 126.20ms | 1.3× | 2.1% | PASS |
| file_reads | `oltp_point_select` | 104.18ms | 48.35ms | 0.5× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 24.62ms | 13.43ms | 0.5× | 1.4% | PASS |
| file_reads | `oltp_sum_range` | 22.34ms | 13.37ms | 0.6× | 2.1% | PASS |
| file_reads | `oltp_order_range` | 3.81ms | 2.84ms | 0.7× | 1.2% | PASS |
| file_reads | `oltp_distinct_range` | 4.58ms | 3.68ms | 0.8× | 0.7% | PASS |
| file_reads | `oltp_index_scan` | 10.71ms | 6.95ms | 0.6× | 1.5% | PASS |
| file_reads | `select_random_points` | 29.90ms | 19.68ms | 0.7× | 3.0% | PASS |
| file_reads | `select_random_ranges` | 9.95ms | 6.08ms | 0.6× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 10.86ms | 5.75ms | 0.5× | 1.2% | PASS |
| file_reads | `groupby_scan` | 30.38ms | 29.55ms | 1.0× | 0.9% | PASS |
| file_reads | `index_join` | 14.44ms | 9.22ms | 0.6× | 3.3% | PASS |
| file_reads | `index_join_scan` | 4.28ms | 5.23ms | 1.2× | 3.3% | PASS |
| file_reads | `types_table_scan` | 1.15s | 1.06s | 0.9× | 0.9% | PASS |
| file_reads | `table_scan` | 1.29s | 1.15s | 0.9× | 1.3% | PASS |
| file_reads | `oltp_read_only` | 236.10ms | 138.32ms | 0.6× | 1.2% | PASS |
| file_writes | `oltp_bulk_insert` | 266.31ms | 366.61ms | 1.4× | 6.5% | PASS |
| file_writes | `oltp_insert` | 37.46ms | 58.36ms | 1.6× | 15.8% | PASS |
| file_writes | `oltp_update_index` | 204.68ms | 221.77ms | 1.1× | 13.3% | PASS |
| file_writes | `oltp_update_non_index` | 190.77ms | 144.34ms | 0.8× | 22.7% | PASS |
| file_writes | `oltp_delete_insert` | 212.13ms | 167.38ms | 0.8× | 17.5% | PASS |
| file_writes | `oltp_write_only` | 191.43ms | 131.47ms | 0.7× | 29.1% | PASS |
| file_writes | `types_delete_insert` | 161.21ms | 101.29ms | 0.6× | 15.3% | PASS |
| file_writes | `oltp_read_write` | 201.21ms | 178.84ms | 0.9× | 9.9% | PASS |
| ac_reads | `oltp_point_select` | 52.68ms | 46.37ms | 0.9× | 1.6% | PASS |
| ac_reads | `oltp_range_select` | 19.08ms | 13.16ms | 0.7× | 1.9% | PASS |
| ac_reads | `oltp_sum_range` | 17.19ms | 13.09ms | 0.8× | 2.2% | PASS |
| ac_reads | `oltp_order_range` | 3.31ms | 2.83ms | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_distinct_range` | 4.03ms | 3.68ms | 0.9× | 0.8% | PASS |
| ac_reads | `oltp_index_scan` | 5.81ms | 6.78ms | 1.2× | 1.3% | PASS |
| ac_reads | `select_random_points` | 22.58ms | 18.71ms | 0.8× | 3.5% | PASS |
| ac_reads | `select_random_ranges` | 5.19ms | 6.01ms | 1.2× | 0.7% | PASS |
| ac_reads | `covering_index_scan` | 6.01ms | 5.67ms | 0.9× | 1.1% | PASS |
| ac_reads | `groupby_scan` | 29.50ms | 29.29ms | 1.0× | 0.7% | PASS |
| ac_reads | `index_join` | 11.51ms | 9.04ms | 0.8× | 1.8% | PASS |
| ac_reads | `index_join_scan` | 3.75ms | 5.08ms | 1.4× | 1.8% | PASS |
| ac_reads | `types_table_scan` | 1.03s | 1.02s | 1.0× | 4.3% | PASS |
| ac_reads | `table_scan` | 1.09s | 1.08s | 1.0× | 3.0% | PASS |
| ac_reads | `oltp_read_only` | 145.97ms | 129.23ms | 0.9× | 1.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.49ms | 62.75ms | 2.9× | 26.7% | PASS |
| ac_writes | `oltp_insert_ac` | 26.59ms | 74.27ms | 2.8× | 28.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.00ms | 94.56ms | 3.5× | 29.9% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.15ms | 85.25ms | 4.0× | 51.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.75ms | 79.23ms | 3.5× | 29.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 22.00ms | 74.59ms | 3.4× | 19.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.42ms | 90.40ms | 4.2× | 59.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.15ms | 97.24ms | 3.1× | 21.1% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.98ms | 24.21ms | 1.0× | 3.0% | PASS |
| mem_reads | `oltp_range_select` | 11.46ms | 9.31ms | 0.8× | 2.6% | PASS |
| mem_reads | `oltp_sum_range` | 10.89ms | 9.22ms | 0.8× | 2.8% | PASS |
| mem_reads | `oltp_order_range` | 2.25ms | 2.09ms | 0.9× | 1.7% | PASS |
| mem_reads | `oltp_distinct_range` | 2.76ms | 2.74ms | 1.0× | 1.8% | PASS |
| mem_reads | `oltp_index_scan` | 2.71ms | 4.50ms | 1.7× | 2.3% | PASS |
| mem_reads | `select_random_points` | 17.61ms | 15.34ms | 0.9× | 4.9% | PASS |
| mem_reads | `select_random_ranges` | 2.45ms | 3.65ms | 1.5× | 2.1% | PASS |
| mem_reads | `covering_index_scan` | 2.43ms | 3.50ms | 1.4× | 2.9% | PASS |
| mem_reads | `groupby_scan` | 22.52ms | 22.90ms | 1.0× | 1.5% | PASS |
| mem_reads | `index_join` | 8.56ms | 7.62ms | 0.9× | 4.7% | PASS |
| mem_reads | `index_join_scan` | 2.95ms | 5.14ms | 1.7× | 3.2% | PASS |
| mem_reads | `types_table_scan` | 787.83ms | 826.76ms | 1.0× | 2.9% | PASS |
| mem_reads | `table_scan` | 830.72ms | 860.14ms | 1.0× | 3.3% | PASS |
| mem_reads | `oltp_read_only` | 79.21ms | 76.59ms | 1.0× | 3.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 140.88ms | 213.84ms | 1.5× | 1.5% | PASS |
| mem_writes | `oltp_insert` | 11.06ms | 25.15ms | 2.3× | 1.4% | PASS |
| mem_writes | `oltp_update_index` | 46.16ms | 103.17ms | 2.2× | 1.4% | PASS |
| mem_writes | `oltp_update_non_index` | 36.16ms | 60.54ms | 1.7× | 1.9% | PASS |
| mem_writes | `oltp_delete_insert` | 35.92ms | 73.77ms | 2.1× | 2.3% | PASS |
| mem_writes | `oltp_write_only` | 19.49ms | 44.92ms | 2.3× | 3.2% | FAIL |
| mem_writes | `types_delete_insert` | 26.11ms | 37.93ms | 1.5× | 2.1% | PASS |
| mem_writes | `oltp_read_write` | 58.67ms | 90.26ms | 1.5× | 2.5% | PASS |
| file_reads | `oltp_point_select` | 79.94ms | 38.12ms | 0.5× | 1.8% | PASS |
| file_reads | `oltp_range_select` | 16.77ms | 10.41ms | 0.6× | 2.1% | PASS |
| file_reads | `oltp_sum_range` | 15.88ms | 10.12ms | 0.6× | 1.7% | PASS |
| file_reads | `oltp_order_range` | 2.87ms | 2.25ms | 0.8× | 1.7% | PASS |
| file_reads | `oltp_distinct_range` | 3.52ms | 3.03ms | 0.9× | 1.9% | PASS |
| file_reads | `oltp_index_scan` | 8.76ms | 6.05ms | 0.7× | 2.0% | PASS |
| file_reads | `select_random_points` | 21.43ms | 15.11ms | 0.7× | 3.5% | PASS |
| file_reads | `select_random_ranges` | 7.89ms | 5.02ms | 0.6× | 1.6% | PASS |
| file_reads | `covering_index_scan` | 8.61ms | 4.79ms | 0.6× | 1.9% | PASS |
| file_reads | `groupby_scan` | 23.19ms | 22.96ms | 1.0× | 1.5% | PASS |
| file_reads | `index_join` | 11.70ms | 7.80ms | 0.7× | 4.5% | PASS |
| file_reads | `index_join_scan` | 3.56ms | 4.56ms | 1.3× | 3.3% | PASS |
| file_reads | `types_table_scan` | 693.96ms | 747.33ms | 1.1× | 2.6% | PASS |
| file_reads | `table_scan` | 851.29ms | 871.02ms | 1.0× | 2.7% | PASS |
| file_reads | `oltp_read_only` | 168.10ms | 101.91ms | 0.6× | 2.1% | PASS |
| file_writes | `oltp_bulk_insert` | 205.32ms | 278.70ms | 1.4× | 4.6% | PASS |
| file_writes | `oltp_insert` | 18.97ms | 47.74ms | 2.5× | 5.9% | FAIL |
| file_writes | `oltp_update_index` | 150.83ms | 185.46ms | 1.2× | 4.0% | PASS |
| file_writes | `oltp_update_non_index` | 130.29ms | 118.45ms | 0.9× | 5.1% | PASS |
| file_writes | `oltp_delete_insert` | 150.63ms | 129.33ms | 0.9× | 6.3% | PASS |
| file_writes | `oltp_write_only` | 110.28ms | 88.92ms | 0.8× | 1.9% | PASS |
| file_writes | `types_delete_insert` | 105.34ms | 72.02ms | 0.7× | 8.4% | PASS |
| file_writes | `oltp_read_write` | 159.71ms | 139.11ms | 0.9× | 5.8% | PASS |
| ac_reads | `oltp_point_select` | 44.99ms | 39.26ms | 0.9× | 3.4% | PASS |
| ac_reads | `oltp_range_select` | 13.72ms | 10.53ms | 0.8× | 3.6% | PASS |
| ac_reads | `oltp_sum_range` | 12.96ms | 10.46ms | 0.8× | 3.5% | PASS |
| ac_reads | `oltp_order_range` | 2.60ms | 2.29ms | 0.9× | 2.0% | PASS |
| ac_reads | `oltp_distinct_range` | 3.25ms | 3.10ms | 1.0× | 2.1% | PASS |
| ac_reads | `oltp_index_scan` | 5.00ms | 5.86ms | 1.2× | 1.8% | PASS |
| ac_reads | `select_random_points` | 19.19ms | 15.60ms | 0.8× | 5.6% | PASS |
| ac_reads | `select_random_ranges` | 4.26ms | 5.02ms | 1.2× | 2.7% | PASS |
| ac_reads | `covering_index_scan` | 4.83ms | 4.78ms | 1.0× | 2.4% | PASS |
| ac_reads | `groupby_scan` | 23.35ms | 23.66ms | 1.0× | 2.7% | PASS |
| ac_reads | `index_join` | 10.32ms | 7.84ms | 0.8× | 6.6% | PASS |
| ac_reads | `index_join_scan` | 3.24ms | 4.50ms | 1.4× | 6.0% | PASS |
| ac_reads | `types_table_scan` | 720.44ms | 755.57ms | 1.0× | 1.9% | PASS |
| ac_reads | `table_scan` | 853.65ms | 868.80ms | 1.0× | 2.7% | PASS |
| ac_reads | `oltp_read_only` | 114.85ms | 100.88ms | 0.9× | 3.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 26.73ms | 51.44ms | 1.9× | 4.6% | PASS |
| ac_writes | `oltp_insert_ac` | 29.93ms | 65.39ms | 2.2× | 6.6% | PASS |
| ac_writes | `oltp_update_index_ac` | 29.66ms | 70.47ms | 2.4× | 5.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 24.56ms | 58.88ms | 2.4× | 7.2% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 28.97ms | 67.11ms | 2.3× | 5.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 28.24ms | 65.72ms | 2.3× | 5.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.91ms | 58.46ms | 2.7× | 9.1% | PASS |
| ac_writes | `oltp_read_write_ac` | 32.18ms | 69.22ms | 2.2× | 4.2% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.94ms | 25.29ms | 1.2× | 0.9% | PASS |
| mem_reads | `oltp_range_select` | 13.49ms | 13.93ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_sum_range` | 13.10ms | 13.44ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_order_range` | 2.60ms | 2.69ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 3.16ms | 3.35ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_index_scan` | 3.06ms | 4.02ms | 1.3× | 2.2% | PASS |
| mem_reads | `select_random_points` | 18.64ms | 22.07ms | 1.2× | 1.2% | PASS |
| mem_reads | `select_random_ranges` | 5.04ms | 5.86ms | 1.2× | 0.8% | PASS |
| mem_reads | `covering_index_scan` | 2.58ms | 2.76ms | 1.1× | 2.6% | PASS |
| mem_reads | `groupby_scan` | 25.27ms | 27.92ms | 1.1× | 0.5% | PASS |
| mem_reads | `index_join` | 5.66ms | 7.53ms | 1.3× | 0.9% | PASS |
| mem_reads | `index_join_scan` | 2.76ms | 4.35ms | 1.6× | 3.0% | PASS |
| mem_reads | `types_table_scan` | 799.01ms | 870.27ms | 1.1× | 0.6% | PASS |
| mem_reads | `table_scan` | 908.47ms | 941.31ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_read_only` | 94.60ms | 107.36ms | 1.1× | 0.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 143.80ms | 200.01ms | 1.4× | 0.4% | PASS |
| mem_writes | `oltp_insert` | 12.03ms | 21.38ms | 1.8× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 44.62ms | 86.26ms | 1.9× | 1.2% | PASS |
| mem_writes | `oltp_update_non_index` | 31.63ms | 54.78ms | 1.7× | 1.3% | PASS |
| mem_writes | `oltp_delete_insert` | 32.90ms | 62.78ms | 1.9× | 0.6% | PASS |
| mem_writes | `oltp_write_only` | 18.07ms | 38.63ms | 2.1× | 0.6% | PASS |
| mem_writes | `types_delete_insert` | 20.71ms | 34.16ms | 1.6× | 0.8% | PASS |
| mem_writes | `oltp_read_write` | 64.38ms | 102.17ms | 1.6× | 0.8% | PASS |
| file_reads | `oltp_point_select` | 43.17ms | 30.23ms | 0.7× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 15.90ms | 14.58ms | 0.9× | 0.7% | PASS |
| file_reads | `oltp_sum_range` | 15.32ms | 14.07ms | 0.9× | 0.8% | PASS |
| file_reads | `oltp_order_range` | 2.88ms | 2.77ms | 1.0× | 1.5% | PASS |
| file_reads | `oltp_distinct_range` | 3.56ms | 3.49ms | 1.0× | 1.2% | PASS |
| file_reads | `oltp_index_scan` | 5.53ms | 4.85ms | 0.9× | 1.5% | PASS |
| file_reads | `select_random_points` | 21.78ms | 23.70ms | 1.1× | 0.6% | PASS |
| file_reads | `select_random_ranges` | 7.38ms | 6.51ms | 0.9× | 1.1% | PASS |
| file_reads | `covering_index_scan` | 4.82ms | 3.36ms | 0.7× | 1.0% | PASS |
| file_reads | `groupby_scan` | 25.92ms | 28.11ms | 1.1× | 0.5% | PASS |
| file_reads | `index_join` | 7.07ms | 8.26ms | 1.2× | 1.3% | PASS |
| file_reads | `index_join_scan` | 3.24ms | 4.67ms | 1.4× | 1.6% | PASS |
| file_reads | `types_table_scan` | 806.87ms | 871.31ms | 1.1× | 0.8% | PASS |
| file_reads | `table_scan` | 915.58ms | 944.99ms | 1.0× | 1.7% | PASS |
| file_reads | `oltp_read_only` | 127.20ms | 115.25ms | 0.9× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 152.78ms | 211.43ms | 1.4× | 0.5% | PASS |
| file_writes | `oltp_insert` | 15.30ms | 26.48ms | 1.7× | 1.1% | PASS |
| file_writes | `oltp_update_index` | 56.44ms | 93.54ms | 1.7× | 1.5% | PASS |
| file_writes | `oltp_update_non_index` | 42.14ms | 62.09ms | 1.5× | 2.7% | PASS |
| file_writes | `oltp_delete_insert` | 42.92ms | 67.45ms | 1.6× | 2.2% | PASS |
| file_writes | `oltp_write_only` | 26.89ms | 42.63ms | 1.6× | 2.8% | PASS |
| file_writes | `types_delete_insert` | 27.89ms | 36.60ms | 1.3× | 2.2% | PASS |
| file_writes | `oltp_read_write` | 71.00ms | 103.16ms | 1.5× | 1.6% | PASS |
| ac_reads | `oltp_point_select` | 27.19ms | 29.00ms | 1.1× | 0.8% | PASS |
| ac_reads | `oltp_range_select` | 13.38ms | 14.18ms | 1.1× | 2.3% | PASS |
| ac_reads | `oltp_sum_range` | 13.06ms | 13.80ms | 1.1× | 3.0% | PASS |
| ac_reads | `oltp_order_range` | 2.66ms | 2.71ms | 1.0× | 2.0% | PASS |
| ac_reads | `oltp_distinct_range` | 3.36ms | 3.44ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_index_scan` | 4.01ms | 4.72ms | 1.2× | 1.1% | PASS |
| ac_reads | `select_random_points` | 19.98ms | 23.25ms | 1.2× | 1.0% | PASS |
| ac_reads | `select_random_ranges` | 5.92ms | 6.46ms | 1.1× | 0.9% | PASS |
| ac_reads | `covering_index_scan` | 3.36ms | 3.33ms | 1.0× | 1.2% | PASS |
| ac_reads | `groupby_scan` | 25.54ms | 27.87ms | 1.1× | 0.4% | PASS |
| ac_reads | `index_join` | 6.30ms | 8.06ms | 1.3× | 1.2% | PASS |
| ac_reads | `index_join_scan` | 3.14ms | 4.58ms | 1.5× | 1.6% | PASS |
| ac_reads | `types_table_scan` | 802.00ms | 869.33ms | 1.1× | 0.6% | PASS |
| ac_reads | `table_scan` | 925.41ms | 943.56ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_read_only` | 107.33ms | 115.44ms | 1.1× | 0.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.77ms | 28.28ms | 3.2× | 5.1% | PASS |
| ac_writes | `oltp_insert_ac` | 10.01ms | 37.31ms | 3.7× | 4.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.52ms | 42.57ms | 4.0× | 4.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.98ms | 30.65ms | 3.4× | 4.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.62ms | 36.91ms | 3.8× | 4.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.77ms | 38.16ms | 3.9× | 5.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.63ms | 33.80ms | 3.9× | 7.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.09ms | 43.51ms | 3.3× | 3.4% | PASS |

</details>

</details>

## Version-control latency

Wall time: 1m 37s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 61.76ms | 130.00ms | 47.5% | 1.0% | PASS |
| `status_dirty_many_tables` | 64.44ms | 130.00ms | 49.6% | 1.1% | PASS |
| `diff_regular_working_one_table` | 58.98ms | 120.00ms | 49.2% | 1.3% | PASS |
| `diff_regular_working_many_tables` | 66.16ms | 140.00ms | 47.3% | 0.8% | PASS |
| `diff_stat_working_many_tables` | 66.96ms | 140.00ms | 47.8% | 1.1% | PASS |
| `diff_schema_working_many_tables` | 66.59ms | 140.00ms | 47.6% | 1.3% | PASS |
| `branch_list_many_branches` | 15.42ms | 35.00ms | 44.1% | 2.6% | PASS |
| `branch_create_delete` | 17.26ms | 40.00ms | 43.2% | 1.7% | PASS |
| `checkout_branch_clean` | 89.04ms | 150.00ms | 59.4% | 0.7% | PASS |
| `merge_data_no_conflicts` | 26.30ms | 50.00ms | 52.6% | 9.2% | PASS |
| `merge_schema_no_conflicts` | 15.43ms | 35.00ms | 44.1% | 1.2% | PASS |
| `merge_data_conflicts` | 21.93ms | 180.00ms | 12.2% | 1.1% | PASS |
| `merge_data_conflicts_with_resolve` | 21.94ms | 180.00ms | 12.2% | 1.6% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
