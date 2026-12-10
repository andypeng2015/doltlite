# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-10 01:45 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261207.23.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/48438196742)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.48s | 8.80s | 1.0× | 1.9% | **PASS** |
| Writes | 1.61s | 2.74s | 1.7× | 1.3% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.92s | 8.85s | 1.0× | 1.2% | **PASS** |
| Writes | 3.29s | 3.75s | 1.1× | 2.5% | **FAIL** |
| Autocommit writes | 613.46ms | 1.80s | 2.9× | 5.4% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 2.38s | 2.65s | 1.1× | 1.3% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.52s | 2.39s | 0.9× | 1.3% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.66s | 1.73s | 1.0× | 2.6% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.92s | 2.03s | 1.1× | 1.9% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 429.74ms | 745.56ms | 1.7× | 1.1% | **FAIL** |
| In-memory | Writes | textpk | 8 | 55 | 481.92ms | 819.27ms | 1.7× | 1.9% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 341.72ms | 586.91ms | 1.7× | 2.1% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 358.79ms | 585.25ms | 1.6× | 1.2% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 2.60s | 2.71s | 1.0× | 1.3% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.49s | 2.33s | 0.9× | 1.3% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 1.83s | 1.76s | 1.0× | 2.1% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.00s | 2.06s | 1.0× | 0.7% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 580.86ms | 813.93ms | 1.4× | 1.3% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.31s | 1.29s | 1.0× | 4.8% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 956.69ms | 987.00ms | 1.0× | 5.7% | **FAIL** |
| File-backed | Writes | compositepk | 8 | 55 | 441.07ms | 654.85ms | 1.5× | 1.1% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 2.45s | 2.71s | 1.1× | 1.6% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 2.55s | 2.40s | 0.9× | 1.0% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.64s | 1.69s | 1.0× | 2.9% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.93s | 2.05s | 1.1× | 1.4% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 175.76ms | 546.73ms | 3.1× | 3.3% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 167.34ms | 511.63ms | 3.1× | 10.7% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 194.72ms | 467.33ms | 2.4× | 6.0% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 75.63ms | 278.25ms | 3.7× | 5.1% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 23.38ms | 29.56ms | 1.3× | 2.3% | PASS |
| mem_reads | `oltp_range_select` | 10.49ms | 11.48ms | 1.1× | 1.6% | PASS |
| mem_reads | `oltp_sum_range` | 9.09ms | 11.13ms | 1.2× | 1.5% | PASS |
| mem_reads | `oltp_order_range` | 2.61ms | 2.91ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 3.55ms | 4.01ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.72ms | 5.08ms | 1.4× | 1.8% | PASS |
| mem_reads | `select_random_points` | 9.46ms | 10.72ms | 1.1× | 2.3% | PASS |
| mem_reads | `select_random_ranges` | 2.81ms | 3.91ms | 1.4× | 2.8% | PASS |
| mem_reads | `covering_index_scan` | 4.15ms | 4.14ms | 1.0× | 1.3% | PASS |
| mem_reads | `groupby_scan` | 30.13ms | 33.39ms | 1.1× | 0.7% | PASS |
| mem_reads | `index_join` | 5.81ms | 7.85ms | 1.4× | 1.2% | PASS |
| mem_reads | `index_join_scan` | 3.16ms | 4.47ms | 1.4× | 3.3% | PASS |
| mem_reads | `types_table_scan` | 1.02s | 1.15s | 1.1× | 0.4% | PASS |
| mem_reads | `table_scan` | 1.14s | 1.25s | 1.1× | 0.5% | PASS |
| mem_reads | `oltp_read_only` | 103.52ms | 120.44ms | 1.2× | 1.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 176.65ms | 275.07ms | 1.6× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 14.89ms | 28.23ms | 1.9× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 49.39ms | 98.71ms | 2.0× | 1.0% | PASS |
| mem_writes | `oltp_update_non_index` | 33.67ms | 62.54ms | 1.9× | 1.4% | PASS |
| mem_writes | `oltp_delete_insert` | 42.95ms | 76.17ms | 1.8× | 1.4% | PASS |
| mem_writes | `oltp_write_only` | 21.29ms | 48.97ms | 2.3× | 1.1% | FAIL |
| mem_writes | `types_delete_insert` | 24.54ms | 40.71ms | 1.7× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 66.37ms | 115.18ms | 1.7× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 91.86ms | 47.45ms | 0.5× | 1.3% | PASS |
| file_reads | `oltp_range_select` | 17.70ms | 13.46ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_sum_range` | 16.39ms | 13.28ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_order_range` | 3.46ms | 3.19ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_distinct_range` | 4.41ms | 4.32ms | 1.0× | 1.1% | PASS |
| file_reads | `oltp_index_scan` | 10.80ms | 7.28ms | 0.7× | 1.4% | PASS |
| file_reads | `select_random_points` | 16.81ms | 12.91ms | 0.8× | 2.3% | PASS |
| file_reads | `select_random_ranges` | 9.69ms | 5.79ms | 0.6× | 1.1% | PASS |
| file_reads | `covering_index_scan` | 11.06ms | 6.17ms | 0.6× | 1.1% | PASS |
| file_reads | `groupby_scan` | 31.02ms | 33.69ms | 1.1× | 0.8% | PASS |
| file_reads | `index_join` | 9.66ms | 9.30ms | 1.0× | 1.3% | PASS |
| file_reads | `index_join_scan` | 4.13ms | 4.81ms | 1.2× | 2.3% | PASS |
| file_reads | `types_table_scan` | 1.03s | 1.15s | 1.1× | 0.6% | PASS |
| file_reads | `table_scan` | 1.15s | 1.25s | 1.1× | 0.6% | PASS |
| file_reads | `oltp_read_only` | 203.73ms | 147.25ms | 0.7× | 0.8% | PASS |
| file_writes | `oltp_bulk_insert` | 188.63ms | 283.23ms | 1.5× | 1.4% | PASS |
| file_writes | `oltp_insert` | 21.35ms | 31.52ms | 1.5× | 1.5% | PASS |
| file_writes | `oltp_update_index` | 74.47ms | 111.42ms | 1.5× | 1.3% | PASS |
| file_writes | `oltp_update_non_index` | 56.93ms | 75.21ms | 1.3× | 1.4% | PASS |
| file_writes | `oltp_delete_insert` | 65.87ms | 88.44ms | 1.3× | 1.3% | PASS |
| file_writes | `oltp_write_only` | 43.54ms | 57.33ms | 1.3× | 2.1% | PASS |
| file_writes | `types_delete_insert` | 39.51ms | 43.40ms | 1.1× | 1.3% | PASS |
| file_writes | `oltp_read_write` | 90.57ms | 123.38ms | 1.4× | 1.0% | PASS |
| ac_reads | `oltp_point_select` | 45.73ms | 47.53ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_range_select` | 13.14ms | 13.55ms | 1.0× | 2.0% | PASS |
| ac_reads | `oltp_sum_range` | 11.73ms | 13.20ms | 1.1× | 1.7% | PASS |
| ac_reads | `oltp_order_range` | 2.99ms | 3.20ms | 1.1× | 1.9% | PASS |
| ac_reads | `oltp_distinct_range` | 3.91ms | 4.32ms | 1.1× | 1.3% | PASS |
| ac_reads | `oltp_index_scan` | 6.16ms | 7.31ms | 1.2× | 1.7% | PASS |
| ac_reads | `select_random_points` | 12.02ms | 12.88ms | 1.1× | 3.1% | PASS |
| ac_reads | `select_random_ranges` | 5.15ms | 5.82ms | 1.1× | 1.6% | PASS |
| ac_reads | `covering_index_scan` | 6.47ms | 6.22ms | 1.0× | 1.4% | PASS |
| ac_reads | `groupby_scan` | 30.56ms | 33.79ms | 1.1× | 0.7% | PASS |
| ac_reads | `index_join` | 7.22ms | 9.39ms | 1.3× | 1.7% | PASS |
| ac_reads | `index_join_scan` | 3.64ms | 4.86ms | 1.3× | 1.7% | PASS |
| ac_reads | `types_table_scan` | 1.02s | 1.15s | 1.1× | 0.4% | PASS |
| ac_reads | `table_scan` | 1.14s | 1.24s | 1.1× | 0.6% | PASS |
| ac_reads | `oltp_read_only` | 136.33ms | 147.55ms | 1.1× | 1.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.32ms | 56.18ms | 2.8× | 6.2% | PASS |
| ac_writes | `oltp_insert_ac` | 21.92ms | 67.89ms | 3.1× | 3.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 23.68ms | 78.31ms | 3.3× | 1.9% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.24ms | 63.09ms | 3.1× | 6.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 21.73ms | 71.27ms | 3.3× | 3.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 21.89ms | 70.74ms | 3.2× | 2.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.44ms | 62.35ms | 3.2× | 3.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.56ms | 76.90ms | 2.9× | 2.9% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.57ms | 28.29ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_range_select` | 14.52ms | 10.96ms | 0.8× | 2.3% | PASS |
| mem_reads | `oltp_sum_range` | 13.09ms | 11.02ms | 0.8× | 1.9% | PASS |
| mem_reads | `oltp_order_range` | 2.81ms | 2.62ms | 0.9× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 3.60ms | 3.46ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.25ms | 4.92ms | 1.5× | 1.3% | PASS |
| mem_reads | `select_random_points` | 18.73ms | 16.68ms | 0.9× | 2.4% | PASS |
| mem_reads | `select_random_ranges` | 2.94ms | 4.29ms | 1.5× | 1.1% | PASS |
| mem_reads | `covering_index_scan` | 3.32ms | 3.86ms | 1.2× | 2.7% | PASS |
| mem_reads | `groupby_scan` | 28.58ms | 29.16ms | 1.0× | 0.8% | PASS |
| mem_reads | `index_join` | 9.60ms | 8.10ms | 0.8× | 2.0% | PASS |
| mem_reads | `index_join_scan` | 3.45ms | 5.03ms | 1.5× | 1.0% | PASS |
| mem_reads | `types_table_scan` | 1.01s | 1.02s | 1.0× | 4.1% | PASS |
| mem_reads | `table_scan` | 1.25s | 1.13s | 0.9× | 0.8% | PASS |
| mem_reads | `oltp_read_only` | 119.68ms | 108.02ms | 0.9× | 2.2% | PASS |
| mem_writes | `oltp_bulk_insert` | 179.86ms | 283.22ms | 1.6× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 13.95ms | 31.36ms | 2.2× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 58.48ms | 126.19ms | 2.2× | 2.4% | PASS |
| mem_writes | `oltp_update_non_index` | 42.72ms | 73.49ms | 1.7× | 2.2% | PASS |
| mem_writes | `oltp_delete_insert` | 45.66ms | 88.80ms | 1.9× | 1.6% | PASS |
| mem_writes | `oltp_write_only` | 23.26ms | 52.23ms | 2.2× | 1.1% | PASS |
| mem_writes | `types_delete_insert` | 33.14ms | 46.06ms | 1.4× | 2.2% | PASS |
| mem_writes | `oltp_read_write` | 84.84ms | 117.92ms | 1.4× | 3.8% | PASS |
| file_reads | `oltp_point_select` | 98.63ms | 45.11ms | 0.5× | 1.1% | PASS |
| file_reads | `oltp_range_select` | 22.82ms | 12.77ms | 0.6× | 1.5% | PASS |
| file_reads | `oltp_sum_range` | 21.24ms | 12.98ms | 0.6× | 1.3% | PASS |
| file_reads | `oltp_order_range` | 3.74ms | 2.85ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_distinct_range` | 4.56ms | 3.70ms | 0.8× | 0.9% | PASS |
| file_reads | `oltp_index_scan` | 10.49ms | 6.81ms | 0.6× | 0.9% | PASS |
| file_reads | `select_random_points` | 27.29ms | 18.61ms | 0.7× | 1.6% | PASS |
| file_reads | `select_random_ranges` | 9.88ms | 6.02ms | 0.6× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 10.66ms | 5.68ms | 0.5× | 0.9% | PASS |
| file_reads | `groupby_scan` | 29.78ms | 29.41ms | 1.0× | 0.7% | PASS |
| file_reads | `index_join` | 13.48ms | 8.85ms | 0.7× | 1.8% | PASS |
| file_reads | `index_join_scan` | 4.28ms | 5.08ms | 1.2× | 2.4% | PASS |
| file_reads | `types_table_scan` | 910.59ms | 978.66ms | 1.1× | 2.6% | PASS |
| file_reads | `table_scan` | 1.11s | 1.07s | 1.0× | 4.0% | PASS |
| file_reads | `oltp_read_only` | 214.72ms | 128.86ms | 0.6× | 1.6% | PASS |
| file_writes | `oltp_bulk_insert` | 262.21ms | 355.45ms | 1.4× | 5.2% | PASS |
| file_writes | `oltp_insert` | 33.85ms | 56.22ms | 1.7× | 4.3% | PASS |
| file_writes | `oltp_update_index` | 193.83ms | 212.83ms | 1.1× | 6.7% | PASS |
| file_writes | `oltp_update_non_index` | 157.28ms | 138.64ms | 0.9× | 3.2% | PASS |
| file_writes | `oltp_delete_insert` | 200.84ms | 160.59ms | 0.8× | 9.9% | PASS |
| file_writes | `oltp_write_only` | 129.18ms | 109.95ms | 0.9× | 3.5% | PASS |
| file_writes | `types_delete_insert` | 151.74ms | 88.33ms | 0.6× | 5.3% | PASS |
| file_writes | `oltp_read_write` | 185.47ms | 170.40ms | 0.9× | 3.0% | PASS |
| ac_reads | `oltp_point_select` | 50.48ms | 45.06ms | 0.9× | 1.0% | PASS |
| ac_reads | `oltp_range_select` | 17.51ms | 12.71ms | 0.7× | 1.6% | PASS |
| ac_reads | `oltp_sum_range` | 15.72ms | 12.70ms | 0.8× | 1.1% | PASS |
| ac_reads | `oltp_order_range` | 3.28ms | 2.86ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 4.03ms | 3.69ms | 0.9× | 0.6% | PASS |
| ac_reads | `oltp_index_scan` | 5.85ms | 6.79ms | 1.2× | 0.9% | PASS |
| ac_reads | `select_random_points` | 21.57ms | 18.36ms | 0.9× | 1.9% | PASS |
| ac_reads | `select_random_ranges` | 5.21ms | 5.99ms | 1.2× | 0.9% | PASS |
| ac_reads | `covering_index_scan` | 5.98ms | 5.67ms | 0.9× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 29.12ms | 29.38ms | 1.0× | 0.7% | PASS |
| ac_reads | `index_join` | 11.25ms | 8.90ms | 0.8× | 1.5% | PASS |
| ac_reads | `index_join_scan` | 3.83ms | 5.07ms | 1.3× | 0.9% | PASS |
| ac_reads | `types_table_scan` | 938.44ms | 979.89ms | 1.0× | 2.9% | PASS |
| ac_reads | `table_scan` | 1.28s | 1.13s | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_read_only` | 154.15ms | 131.64ms | 0.9× | 1.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 18.83ms | 50.15ms | 2.7× | 8.6% | PASS |
| ac_writes | `oltp_insert_ac` | 21.47ms | 66.13ms | 3.1× | 23.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 21.70ms | 74.75ms | 3.4× | 9.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 17.85ms | 57.80ms | 3.2× | 10.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 21.30ms | 69.39ms | 3.3× | 14.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 20.46ms | 65.56ms | 3.2× | 13.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.73ms | 58.87ms | 3.0× | 11.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.00ms | 68.98ms | 2.7× | 10.2% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.85ms | 20.78ms | 1.0× | 4.8% | PASS |
| mem_reads | `oltp_range_select` | 9.21ms | 8.08ms | 0.9× | 4.7% | PASS |
| mem_reads | `oltp_sum_range` | 9.15ms | 8.08ms | 0.9× | 1.8% | PASS |
| mem_reads | `oltp_order_range` | 2.03ms | 1.92ms | 0.9× | 1.8% | PASS |
| mem_reads | `oltp_distinct_range` | 2.46ms | 2.33ms | 0.9× | 1.9% | PASS |
| mem_reads | `oltp_index_scan` | 2.32ms | 3.65ms | 1.6× | 2.6% | PASS |
| mem_reads | `select_random_points` | 13.99ms | 12.93ms | 0.9× | 5.5% | PASS |
| mem_reads | `select_random_ranges` | 2.15ms | 3.24ms | 1.5× | 3.0% | PASS |
| mem_reads | `covering_index_scan` | 2.24ms | 2.47ms | 1.1× | 1.7% | PASS |
| mem_reads | `groupby_scan` | 20.09ms | 19.71ms | 1.0× | 2.5% | PASS |
| mem_reads | `index_join` | 7.41ms | 5.29ms | 0.7× | 3.4% | PASS |
| mem_reads | `index_join_scan` | 2.05ms | 4.10ms | 2.0× | 3.8% | PASS |
| mem_reads | `types_table_scan` | 674.60ms | 718.67ms | 1.1× | 1.4% | PASS |
| mem_reads | `table_scan` | 807.44ms | 844.09ms | 1.0× | 1.9% | PASS |
| mem_reads | `oltp_read_only` | 82.79ms | 73.96ms | 0.9× | 4.5% | PASS |
| mem_writes | `oltp_bulk_insert` | 132.88ms | 202.66ms | 1.5× | 1.6% | PASS |
| mem_writes | `oltp_insert` | 10.36ms | 22.92ms | 2.2× | 1.2% | PASS |
| mem_writes | `oltp_update_index` | 38.73ms | 86.00ms | 2.2× | 2.7% | PASS |
| mem_writes | `oltp_update_non_index` | 30.82ms | 53.46ms | 1.7× | 2.1% | PASS |
| mem_writes | `oltp_delete_insert` | 31.38ms | 63.61ms | 2.0× | 1.7% | PASS |
| mem_writes | `oltp_write_only` | 18.20ms | 41.44ms | 2.3× | 2.4% | PASS |
| mem_writes | `types_delete_insert` | 24.70ms | 35.07ms | 1.4× | 2.1% | PASS |
| mem_writes | `oltp_read_write` | 54.65ms | 81.75ms | 1.5× | 3.1% | PASS |
| file_reads | `oltp_point_select` | 73.56ms | 35.26ms | 0.5× | 2.6% | PASS |
| file_reads | `oltp_range_select` | 15.98ms | 9.92ms | 0.6× | 2.4% | PASS |
| file_reads | `oltp_sum_range` | 14.37ms | 9.28ms | 0.6× | 2.1% | PASS |
| file_reads | `oltp_order_range` | 2.62ms | 2.03ms | 0.8× | 1.4% | PASS |
| file_reads | `oltp_distinct_range` | 3.08ms | 2.50ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_index_scan` | 7.80ms | 5.00ms | 0.6× | 1.6% | PASS |
| file_reads | `select_random_points` | 19.32ms | 13.46ms | 0.7× | 2.9% | PASS |
| file_reads | `select_random_ranges` | 7.50ms | 4.72ms | 0.6× | 1.2% | PASS |
| file_reads | `covering_index_scan` | 8.49ms | 4.77ms | 0.6× | 2.9% | PASS |
| file_reads | `groupby_scan` | 23.30ms | 21.57ms | 0.9× | 3.1% | PASS |
| file_reads | `index_join` | 12.70ms | 7.80ms | 0.6× | 8.0% | PASS |
| file_reads | `index_join_scan` | 3.57ms | 4.47ms | 1.3× | 9.3% | PASS |
| file_reads | `types_table_scan` | 721.77ms | 753.95ms | 1.0× | 1.8% | PASS |
| file_reads | `table_scan` | 770.49ms | 794.09ms | 1.0× | 2.1% | PASS |
| file_reads | `oltp_read_only` | 143.41ms | 88.02ms | 0.6× | 0.8% | PASS |
| file_writes | `oltp_bulk_insert` | 199.83ms | 264.41ms | 1.3× | 4.1% | PASS |
| file_writes | `oltp_insert` | 19.17ms | 47.38ms | 2.5× | 6.6% | FAIL |
| file_writes | `oltp_update_index` | 139.83ms | 150.91ms | 1.1× | 3.3% | PASS |
| file_writes | `oltp_update_non_index` | 120.31ms | 108.43ms | 0.9× | 6.5% | PASS |
| file_writes | `oltp_delete_insert` | 141.28ms | 125.40ms | 0.9× | 5.0% | PASS |
| file_writes | `oltp_write_only` | 101.33ms | 94.59ms | 0.9× | 6.3% | PASS |
| file_writes | `types_delete_insert` | 103.05ms | 66.54ms | 0.6× | 9.2% | PASS |
| file_writes | `oltp_read_write` | 131.89ms | 129.34ms | 1.0× | 3.9% | PASS |
| ac_reads | `oltp_point_select` | 38.70ms | 35.36ms | 0.9× | 2.5% | PASS |
| ac_reads | `oltp_range_select` | 10.97ms | 9.42ms | 0.9× | 3.2% | PASS |
| ac_reads | `oltp_sum_range` | 10.41ms | 9.19ms | 0.9× | 1.5% | PASS |
| ac_reads | `oltp_order_range` | 2.43ms | 2.13ms | 0.9× | 2.0% | PASS |
| ac_reads | `oltp_distinct_range` | 2.96ms | 2.70ms | 0.9× | 2.9% | PASS |
| ac_reads | `oltp_index_scan` | 4.74ms | 5.61ms | 1.2× | 2.9% | PASS |
| ac_reads | `select_random_points` | 17.98ms | 14.90ms | 0.8× | 10.9% | PASS |
| ac_reads | `select_random_ranges` | 4.35ms | 5.12ms | 1.2× | 4.1% | PASS |
| ac_reads | `covering_index_scan` | 4.05ms | 4.27ms | 1.1× | 3.2% | PASS |
| ac_reads | `groupby_scan` | 20.31ms | 19.70ms | 1.0× | 1.3% | PASS |
| ac_reads | `index_join` | 8.02ms | 6.08ms | 0.8× | 3.0% | PASS |
| ac_reads | `index_join_scan` | 2.75ms | 4.05ms | 1.5× | 1.7% | PASS |
| ac_reads | `types_table_scan` | 665.34ms | 705.18ms | 1.1× | 0.9% | PASS |
| ac_reads | `table_scan` | 749.93ms | 780.64ms | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_read_only` | 96.69ms | 88.73ms | 0.9× | 3.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 23.32ms | 47.62ms | 2.0× | 5.2% | PASS |
| ac_writes | `oltp_insert_ac` | 26.10ms | 56.41ms | 2.2× | 3.6% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.91ms | 63.25ms | 2.4× | 5.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.13ms | 53.40ms | 2.7× | 4.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.53ms | 58.01ms | 2.3× | 6.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.93ms | 61.20ms | 2.5× | 9.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.46ms | 63.70ms | 3.0× | 12.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.36ms | 63.73ms | 2.3× | 6.7% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.59ms | 23.64ms | 1.2× | 0.9% | PASS |
| mem_reads | `oltp_range_select` | 11.89ms | 13.44ms | 1.1× | 3.0% | PASS |
| mem_reads | `oltp_sum_range` | 11.85ms | 12.98ms | 1.1× | 4.0% | PASS |
| mem_reads | `oltp_order_range` | 2.45ms | 2.62ms | 1.1× | 1.7% | PASS |
| mem_reads | `oltp_distinct_range` | 2.95ms | 3.29ms | 1.1× | 1.6% | PASS |
| mem_reads | `oltp_index_scan` | 2.84ms | 3.65ms | 1.3× | 2.0% | PASS |
| mem_reads | `select_random_points` | 17.50ms | 21.00ms | 1.2× | 2.0% | PASS |
| mem_reads | `select_random_ranges` | 4.75ms | 5.56ms | 1.2× | 2.0% | PASS |
| mem_reads | `covering_index_scan` | 2.57ms | 2.67ms | 1.0× | 2.7% | PASS |
| mem_reads | `groupby_scan` | 25.32ms | 27.69ms | 1.1× | 0.4% | PASS |
| mem_reads | `index_join` | 5.60ms | 7.43ms | 1.3× | 1.1% | PASS |
| mem_reads | `index_join_scan` | 2.63ms | 4.14ms | 1.6× | 2.9% | PASS |
| mem_reads | `types_table_scan` | 795.82ms | 860.27ms | 1.1× | 0.6% | PASS |
| mem_reads | `table_scan` | 921.16ms | 938.04ms | 1.0× | 1.9% | PASS |
| mem_reads | `oltp_read_only` | 94.45ms | 107.05ms | 1.1× | 0.6% | PASS |
| mem_writes | `oltp_bulk_insert` | 142.76ms | 198.13ms | 1.4× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 11.88ms | 20.90ms | 1.8× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 44.10ms | 84.82ms | 1.9× | 1.2% | PASS |
| mem_writes | `oltp_update_non_index` | 31.21ms | 54.48ms | 1.7× | 1.1% | PASS |
| mem_writes | `oltp_delete_insert` | 31.50ms | 60.72ms | 1.9× | 1.1% | PASS |
| mem_writes | `oltp_write_only` | 16.76ms | 36.55ms | 2.2× | 2.1% | PASS |
| mem_writes | `types_delete_insert` | 20.03ms | 32.90ms | 1.6× | 1.2% | PASS |
| mem_writes | `oltp_read_write` | 60.54ms | 96.73ms | 1.6× | 1.4% | PASS |
| file_reads | `oltp_point_select` | 41.88ms | 29.03ms | 0.7× | 0.7% | PASS |
| file_reads | `oltp_range_select` | 15.43ms | 14.39ms | 0.9× | 0.4% | PASS |
| file_reads | `oltp_sum_range` | 14.93ms | 13.88ms | 0.9× | 0.6% | PASS |
| file_reads | `oltp_order_range` | 2.83ms | 2.74ms | 1.0× | 1.2% | PASS |
| file_reads | `oltp_distinct_range` | 3.47ms | 3.44ms | 1.0× | 1.0% | PASS |
| file_reads | `oltp_index_scan` | 5.36ms | 4.72ms | 0.9× | 1.1% | PASS |
| file_reads | `select_random_points` | 21.32ms | 23.11ms | 1.1× | 0.5% | PASS |
| file_reads | `select_random_ranges` | 7.04ms | 6.11ms | 0.9× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 4.74ms | 3.08ms | 0.7× | 0.6% | PASS |
| file_reads | `groupby_scan` | 25.57ms | 27.77ms | 1.1× | 0.6% | PASS |
| file_reads | `index_join` | 6.96ms | 8.02ms | 1.2× | 0.5% | PASS |
| file_reads | `index_join_scan` | 2.81ms | 4.23ms | 1.5× | 2.1% | PASS |
| file_reads | `types_table_scan` | 798.93ms | 862.22ms | 1.1× | 0.5% | PASS |
| file_reads | `table_scan` | 921.50ms | 938.82ms | 1.0× | 0.9% | PASS |
| file_reads | `oltp_read_only` | 124.02ms | 114.11ms | 0.9× | 0.8% | PASS |
| file_writes | `oltp_bulk_insert` | 151.90ms | 210.11ms | 1.4× | 0.7% | PASS |
| file_writes | `oltp_insert` | 15.22ms | 26.01ms | 1.7× | 1.8% | PASS |
| file_writes | `oltp_update_index` | 57.71ms | 96.37ms | 1.7× | 1.2% | PASS |
| file_writes | `oltp_update_non_index` | 43.44ms | 64.25ms | 1.5× | 1.0% | PASS |
| file_writes | `oltp_delete_insert` | 44.72ms | 71.76ms | 1.6× | 0.7% | PASS |
| file_writes | `oltp_write_only` | 28.54ms | 45.97ms | 1.6× | 1.1% | PASS |
| file_writes | `types_delete_insert` | 28.02ms | 36.80ms | 1.3× | 2.0% | PASS |
| file_writes | `oltp_read_write` | 71.52ms | 103.57ms | 1.4× | 1.4% | PASS |
| ac_reads | `oltp_point_select` | 27.10ms | 28.95ms | 1.1× | 1.1% | PASS |
| ac_reads | `oltp_range_select` | 13.25ms | 14.08ms | 1.1× | 3.1% | PASS |
| ac_reads | `oltp_sum_range` | 12.57ms | 13.58ms | 1.1× | 2.3% | PASS |
| ac_reads | `oltp_order_range` | 2.51ms | 2.66ms | 1.1× | 2.4% | PASS |
| ac_reads | `oltp_distinct_range` | 3.15ms | 3.37ms | 1.1× | 2.3% | PASS |
| ac_reads | `oltp_index_scan` | 3.67ms | 4.28ms | 1.2× | 2.4% | PASS |
| ac_reads | `select_random_points` | 19.83ms | 23.14ms | 1.2× | 0.6% | PASS |
| ac_reads | `select_random_ranges` | 5.85ms | 6.42ms | 1.1× | 0.8% | PASS |
| ac_reads | `covering_index_scan` | 3.27ms | 3.10ms | 0.9× | 1.2% | PASS |
| ac_reads | `groupby_scan` | 25.43ms | 27.80ms | 1.1× | 0.4% | PASS |
| ac_reads | `index_join` | 5.94ms | 7.59ms | 1.3× | 1.4% | PASS |
| ac_reads | `index_join_scan` | 3.04ms | 4.49ms | 1.5× | 3.1% | PASS |
| ac_reads | `types_table_scan` | 798.67ms | 859.61ms | 1.1× | 0.5% | PASS |
| ac_reads | `table_scan` | 903.37ms | 938.12ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_read_only` | 101.67ms | 112.84ms | 1.1× | 0.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.46ms | 27.44ms | 3.2× | 5.4% | PASS |
| ac_writes | `oltp_insert_ac` | 9.43ms | 34.23ms | 3.6× | 4.0% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.02ms | 40.37ms | 4.0× | 4.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.63ms | 30.52ms | 3.5× | 5.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.22ms | 36.47ms | 4.0× | 5.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.35ms | 37.81ms | 4.0× | 3.7% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.29ms | 31.52ms | 3.8× | 7.8% | PASS |
| ac_writes | `oltp_read_write_ac` | 12.22ms | 39.91ms | 3.3× | 4.8% | PASS |

</details>

</details>

## Version-control latency

Wall time: 2m 3s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 91.57ms | 130.00ms | 70.4% | 0.5% | PASS |
| `status_dirty_many_tables` | 95.13ms | 130.00ms | 73.2% | 0.4% | PASS |
| `diff_regular_working_one_table` | 87.09ms | 120.00ms | 72.6% | 0.4% | PASS |
| `diff_regular_working_many_tables` | 100.26ms | 140.00ms | 71.6% | 0.5% | PASS |
| `diff_stat_working_many_tables` | 99.90ms | 140.00ms | 71.4% | 0.5% | PASS |
| `diff_schema_working_many_tables` | 100.96ms | 140.00ms | 72.1% | 0.6% | PASS |
| `branch_list_many_branches` | 19.41ms | 35.00ms | 55.5% | 1.2% | PASS |
| `branch_create_delete` | 21.70ms | 40.00ms | 54.3% | 1.4% | PASS |
| `checkout_branch_clean` | 57.70ms | 150.00ms | 38.5% | 0.9% | PASS |
| `merge_data_no_conflicts` | 26.63ms | 50.00ms | 53.3% | 2.5% | PASS |
| `merge_schema_no_conflicts` | 18.75ms | 35.00ms | 53.6% | 1.7% | PASS |
| `merge_data_conflicts` | 28.75ms | 180.00ms | 16.0% | 0.9% | PASS |
| `merge_data_conflicts_with_resolve` | 28.97ms | 180.00ms | 16.1% | 1.0% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
