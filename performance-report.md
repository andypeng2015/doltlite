# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-31 18:54 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/53008142434)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.21s | 8.80s | 1.1× | 1.4% | **PASS** |
| Writes | 1.62s | 2.75s | 1.7× | 0.9% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 8.69s | 9.00s | 1.0× | 1.6% | **PASS** |
| Writes | 2.77s | 3.51s | 1.3× | 1.7% | **PASS** |
| Autocommit writes | 621.64ms | 1.92s | 3.1× | 5.3% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.80s | 1.92s | 1.1× | 1.1% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.95s | 2.02s | 1.0× | 2.5% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.86s | 1.99s | 1.1× | 1.1% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 2.58s | 2.88s | 1.1× | 1.6% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 265.75ms | 448.44ms | 1.7× | 1.0% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 405.77ms | 692.04ms | 1.7× | 1.8% | **FAIL** |
| In-memory | Writes | blobpk | 8 | 55 | 369.73ms | 624.80ms | 1.7× | 0.7% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 578.11ms | 986.10ms | 1.7× | 0.9% | **FAIL** |
| File-backed | Reads | int | 15 | 55 | 1.88s | 1.94s | 1.0× | 1.1% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.05s | 2.09s | 1.0× | 2.7% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.00s | 2.04s | 1.0× | 1.3% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.76s | 2.93s | 1.1× | 1.6% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 346.58ms | 520.54ms | 1.5× | 1.2% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.18s | 1.19s | 1.0× | 4.3% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 484.55ms | 720.39ms | 1.5× | 1.9% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 762.82ms | 1.08s | 1.4× | 1.4% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.86s | 1.95s | 1.0× | 1.3% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.97s | 2.02s | 1.0× | 2.7% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.98s | 2.05s | 1.0× | 1.5% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 2.60s | 2.93s | 1.1× | 1.2% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 77.16ms | 292.66ms | 3.8× | 4.9% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 267.21ms | 724.53ms | 2.7× | 5.6% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 90.66ms | 318.44ms | 3.5× | 5.7% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 186.61ms | 583.29ms | 3.1× | 5.3% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 15.53ms | 18.04ms | 1.2× | 1.1% | PASS |
| mem_reads | `oltp_range_select` | 7.81ms | 7.85ms | 1.0× | 1.7% | PASS |
| mem_reads | `oltp_sum_range` | 7.12ms | 7.60ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_order_range` | 1.97ms | 2.05ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 2.63ms | 2.74ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 2.73ms | 3.41ms | 1.2× | 2.0% | PASS |
| mem_reads | `select_random_points` | 8.43ms | 8.85ms | 1.1× | 1.3% | PASS |
| mem_reads | `select_random_ranges` | 2.32ms | 2.57ms | 1.1× | 2.0% | PASS |
| mem_reads | `covering_index_scan` | 2.56ms | 2.64ms | 1.0× | 1.0% | PASS |
| mem_reads | `groupby_scan` | 21.91ms | 23.71ms | 1.1× | 0.6% | PASS |
| mem_reads | `index_join` | 4.18ms | 5.73ms | 1.4× | 1.1% | PASS |
| mem_reads | `index_join_scan` | 2.33ms | 3.58ms | 1.5× | 2.3% | PASS |
| mem_reads | `types_table_scan` | 774.51ms | 830.68ms | 1.1× | 0.3% | PASS |
| mem_reads | `table_scan` | 881.12ms | 921.47ms | 1.0× | 0.5% | PASS |
| mem_reads | `oltp_read_only` | 67.89ms | 76.17ms | 1.1× | 0.5% | PASS |
| mem_writes | `oltp_bulk_insert` | 102.30ms | 156.42ms | 1.5× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 9.23ms | 16.48ms | 1.8× | 0.6% | PASS |
| mem_writes | `oltp_update_index` | 33.99ms | 66.23ms | 1.9× | 0.6% | PASS |
| mem_writes | `oltp_update_non_index` | 21.83ms | 39.18ms | 1.8× | 0.8% | PASS |
| mem_writes | `oltp_delete_insert` | 28.12ms | 46.05ms | 1.6× | 1.8% | PASS |
| mem_writes | `oltp_write_only` | 13.38ms | 28.88ms | 2.2× | 2.4% | PASS |
| mem_writes | `types_delete_insert` | 15.10ms | 24.39ms | 1.6× | 1.9% | PASS |
| mem_writes | `oltp_read_write` | 41.80ms | 70.80ms | 1.7× | 1.3% | PASS |
| file_reads | `oltp_point_select` | 36.49ms | 22.40ms | 0.6× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 10.04ms | 8.49ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_sum_range` | 9.56ms | 8.31ms | 0.9× | 1.0% | PASS |
| file_reads | `oltp_order_range` | 2.22ms | 2.16ms | 1.0× | 1.6% | PASS |
| file_reads | `oltp_distinct_range` | 2.89ms | 2.85ms | 1.0× | 2.4% | PASS |
| file_reads | `oltp_index_scan` | 5.02ms | 4.05ms | 0.8× | 1.8% | PASS |
| file_reads | `select_random_points` | 10.90ms | 9.54ms | 0.9× | 1.2% | PASS |
| file_reads | `select_random_ranges` | 4.35ms | 3.03ms | 0.7× | 2.1% | PASS |
| file_reads | `covering_index_scan` | 4.78ms | 3.11ms | 0.7× | 0.9% | PASS |
| file_reads | `groupby_scan` | 22.77ms | 23.74ms | 1.0× | 0.8% | PASS |
| file_reads | `index_join` | 5.44ms | 6.02ms | 1.1× | 1.1% | PASS |
| file_reads | `index_join_scan` | 2.67ms | 3.66ms | 1.4× | 2.3% | PASS |
| file_reads | `types_table_scan` | 776.48ms | 831.95ms | 1.1× | 0.3% | PASS |
| file_reads | `table_scan` | 884.49ms | 923.32ms | 1.0× | 0.8% | PASS |
| file_reads | `oltp_read_only` | 100.41ms | 84.64ms | 0.8× | 1.1% | PASS |
| file_writes | `oltp_bulk_insert` | 110.87ms | 167.99ms | 1.5× | 0.7% | PASS |
| file_writes | `oltp_insert` | 12.71ms | 19.79ms | 1.6× | 1.1% | PASS |
| file_writes | `oltp_update_index` | 47.40ms | 80.00ms | 1.7× | 1.3% | PASS |
| file_writes | `oltp_update_non_index` | 33.37ms | 50.19ms | 1.5× | 1.8% | PASS |
| file_writes | `oltp_delete_insert` | 41.02ms | 59.94ms | 1.5× | 1.1% | PASS |
| file_writes | `oltp_write_only` | 24.66ms | 37.19ms | 1.5× | 1.6% | PASS |
| file_writes | `types_delete_insert` | 22.89ms | 26.82ms | 1.2× | 1.5% | PASS |
| file_writes | `oltp_read_write` | 53.67ms | 78.61ms | 1.5× | 0.9% | PASS |
| ac_reads | `oltp_point_select` | 22.38ms | 22.66ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 8.47ms | 8.37ms | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_sum_range` | 7.86ms | 8.11ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_order_range` | 2.06ms | 2.11ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_distinct_range` | 2.72ms | 2.80ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_index_scan` | 3.49ms | 3.91ms | 1.1× | 1.6% | PASS |
| ac_reads | `select_random_points` | 9.20ms | 9.35ms | 1.0× | 1.9% | PASS |
| ac_reads | `select_random_ranges` | 2.99ms | 2.97ms | 1.0× | 2.1% | PASS |
| ac_reads | `covering_index_scan` | 3.33ms | 3.11ms | 0.9× | 0.8% | PASS |
| ac_reads | `groupby_scan` | 22.57ms | 23.77ms | 1.1× | 0.8% | PASS |
| ac_reads | `index_join` | 4.69ms | 5.97ms | 1.3× | 1.4% | PASS |
| ac_reads | `index_join_scan` | 2.61ms | 3.72ms | 1.4× | 2.0% | PASS |
| ac_reads | `types_table_scan` | 780.95ms | 837.01ms | 1.1× | 0.3% | PASS |
| ac_reads | `table_scan` | 903.00ms | 931.29ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_read_only` | 81.14ms | 85.07ms | 1.0× | 1.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.55ms | 28.90ms | 3.4× | 6.2% | PASS |
| ac_writes | `oltp_insert_ac` | 9.60ms | 36.29ms | 3.8× | 4.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.48ms | 43.21ms | 4.1× | 4.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.65ms | 32.11ms | 3.7× | 4.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.55ms | 38.85ms | 4.1× | 4.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.52ms | 37.91ms | 4.0× | 4.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.45ms | 32.84ms | 3.9× | 5.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 12.36ms | 42.56ms | 3.4× | 6.2% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 26.74ms | 25.68ms | 1.0× | 2.0% | PASS |
| mem_reads | `oltp_range_select` | 13.60ms | 10.74ms | 0.8× | 2.9% | PASS |
| mem_reads | `oltp_sum_range` | 13.69ms | 10.40ms | 0.8× | 2.7% | PASS |
| mem_reads | `oltp_order_range` | 2.59ms | 2.43ms | 0.9× | 3.7% | PASS |
| mem_reads | `oltp_distinct_range` | 3.27ms | 3.10ms | 0.9× | 1.9% | PASS |
| mem_reads | `oltp_index_scan` | 2.98ms | 4.65ms | 1.6× | 2.1% | PASS |
| mem_reads | `select_random_points` | 19.21ms | 17.62ms | 0.9× | 2.5% | PASS |
| mem_reads | `select_random_ranges` | 2.48ms | 3.81ms | 1.5× | 1.7% | PASS |
| mem_reads | `covering_index_scan` | 2.56ms | 3.19ms | 1.2× | 2.5% | PASS |
| mem_reads | `groupby_scan` | 24.56ms | 24.64ms | 1.0× | 1.8% | PASS |
| mem_reads | `index_join` | 10.25ms | 7.51ms | 0.7× | 2.7% | PASS |
| mem_reads | `index_join_scan` | 2.96ms | 5.15ms | 1.7× | 2.8% | PASS |
| mem_reads | `types_table_scan` | 799.39ms | 862.35ms | 1.1× | 1.9% | PASS |
| mem_reads | `table_scan` | 928.08ms | 941.35ms | 1.0× | 3.9% | PASS |
| mem_reads | `oltp_read_only` | 101.63ms | 95.32ms | 0.9× | 1.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 138.14ms | 217.18ms | 1.6× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 11.38ms | 26.46ms | 2.3× | 1.9% | FAIL |
| mem_writes | `oltp_update_index` | 51.09ms | 113.41ms | 2.2× | 1.7% | PASS |
| mem_writes | `oltp_update_non_index` | 37.56ms | 65.03ms | 1.7× | 2.6% | PASS |
| mem_writes | `oltp_delete_insert` | 41.37ms | 77.68ms | 1.9× | 1.5% | PASS |
| mem_writes | `oltp_write_only` | 22.28ms | 46.58ms | 2.1× | 1.7% | PASS |
| mem_writes | `types_delete_insert` | 30.46ms | 40.16ms | 1.3× | 2.7% | PASS |
| mem_writes | `oltp_read_write` | 73.49ms | 105.54ms | 1.4× | 2.4% | PASS |
| file_reads | `oltp_point_select` | 49.53ms | 31.35ms | 0.6× | 2.7% | PASS |
| file_reads | `oltp_range_select` | 16.23ms | 11.21ms | 0.7× | 1.7% | PASS |
| file_reads | `oltp_sum_range` | 16.32ms | 11.07ms | 0.7× | 2.8% | PASS |
| file_reads | `oltp_order_range` | 3.00ms | 2.57ms | 0.9× | 1.7% | PASS |
| file_reads | `oltp_distinct_range` | 3.66ms | 3.27ms | 0.9× | 2.6% | PASS |
| file_reads | `oltp_index_scan` | 5.69ms | 5.45ms | 1.0× | 2.9% | PASS |
| file_reads | `select_random_points` | 23.05ms | 18.64ms | 0.8× | 2.2% | PASS |
| file_reads | `select_random_ranges` | 5.04ms | 4.50ms | 0.9× | 3.0% | PASS |
| file_reads | `covering_index_scan` | 5.09ms | 4.03ms | 0.8× | 3.0% | PASS |
| file_reads | `groupby_scan` | 25.71ms | 25.55ms | 1.0× | 2.3% | PASS |
| file_reads | `index_join` | 11.52ms | 8.18ms | 0.7× | 3.3% | PASS |
| file_reads | `index_join_scan` | 3.26ms | 5.37ms | 1.6× | 4.2% | PASS |
| file_reads | `types_table_scan` | 825.52ms | 887.53ms | 1.1× | 2.4% | PASS |
| file_reads | `table_scan` | 925.81ms | 970.49ms | 1.0× | 3.4% | PASS |
| file_reads | `oltp_read_only` | 129.47ms | 101.36ms | 0.8× | 1.7% | PASS |
| file_writes | `oltp_bulk_insert` | 230.26ms | 302.57ms | 1.3× | 4.3% | PASS |
| file_writes | `oltp_insert` | 28.26ms | 53.52ms | 1.9× | 3.5% | PASS |
| file_writes | `oltp_update_index` | 167.44ms | 197.65ms | 1.2× | 4.0% | PASS |
| file_writes | `oltp_update_non_index` | 140.01ms | 127.41ms | 0.9× | 4.5% | PASS |
| file_writes | `oltp_delete_insert` | 176.01ms | 150.59ms | 0.9× | 4.2% | PASS |
| file_writes | `oltp_write_only` | 120.84ms | 104.70ms | 0.9× | 4.6% | PASS |
| file_writes | `types_delete_insert` | 143.05ms | 86.67ms | 0.6× | 5.6% | PASS |
| file_writes | `oltp_read_write` | 169.94ms | 165.10ms | 1.0× | 3.0% | PASS |
| ac_reads | `oltp_point_select` | 33.81ms | 30.42ms | 0.9× | 2.3% | PASS |
| ac_reads | `oltp_range_select` | 14.12ms | 11.08ms | 0.8× | 2.2% | PASS |
| ac_reads | `oltp_sum_range` | 13.86ms | 10.55ms | 0.8× | 2.1% | PASS |
| ac_reads | `oltp_order_range` | 2.67ms | 2.46ms | 0.9× | 2.9% | PASS |
| ac_reads | `oltp_distinct_range` | 3.41ms | 3.25ms | 1.0× | 2.9% | PASS |
| ac_reads | `oltp_index_scan` | 4.05ms | 5.39ms | 1.3× | 2.8% | PASS |
| ac_reads | `select_random_points` | 21.40ms | 18.62ms | 0.9× | 2.7% | PASS |
| ac_reads | `select_random_ranges` | 3.39ms | 4.39ms | 1.3× | 2.5% | PASS |
| ac_reads | `covering_index_scan` | 3.61ms | 4.08ms | 1.1× | 2.8% | PASS |
| ac_reads | `groupby_scan` | 24.52ms | 24.67ms | 1.0× | 1.9% | PASS |
| ac_reads | `index_join` | 11.27ms | 8.45ms | 0.7× | 2.9% | PASS |
| ac_reads | `index_join_scan` | 3.24ms | 5.28ms | 1.6× | 5.3% | PASS |
| ac_reads | `types_table_scan` | 798.50ms | 853.97ms | 1.1× | 2.5% | PASS |
| ac_reads | `table_scan` | 930.31ms | 937.44ms | 1.0× | 3.8% | PASS |
| ac_reads | `oltp_read_only` | 102.46ms | 95.69ms | 0.9× | 1.5% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 31.64ms | 78.59ms | 2.5× | 4.2% | PASS |
| ac_writes | `oltp_insert_ac` | 33.46ms | 87.77ms | 2.6× | 6.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 35.32ms | 97.71ms | 2.8× | 5.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 30.18ms | 87.71ms | 2.9× | 6.0% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 33.17ms | 91.69ms | 2.8× | 5.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 32.21ms | 90.95ms | 2.8× | 6.1% | PASS |
| ac_writes | `types_delete_insert_ac` | 32.72ms | 90.19ms | 2.8× | 6.7% | PASS |
| ac_writes | `oltp_read_write_ac` | 38.51ms | 99.92ms | 2.6× | 4.6% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 23.98ms | 24.35ms | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_range_select` | 11.45ms | 9.75ms | 0.9× | 1.1% | PASS |
| mem_reads | `oltp_sum_range` | 11.44ms | 9.50ms | 0.8× | 1.2% | PASS |
| mem_reads | `oltp_order_range` | 2.39ms | 2.28ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 3.05ms | 3.00ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 2.87ms | 4.45ms | 1.6× | 1.3% | PASS |
| mem_reads | `select_random_points` | 17.47ms | 16.70ms | 1.0× | 1.1% | PASS |
| mem_reads | `select_random_ranges` | 2.29ms | 3.72ms | 1.6× | 1.3% | PASS |
| mem_reads | `covering_index_scan` | 2.59ms | 2.92ms | 1.1× | 1.8% | PASS |
| mem_reads | `groupby_scan` | 23.91ms | 24.45ms | 1.0× | 0.4% | PASS |
| mem_reads | `index_join` | 9.43ms | 6.94ms | 0.7× | 1.3% | PASS |
| mem_reads | `index_join_scan` | 2.72ms | 4.68ms | 1.7× | 1.1% | PASS |
| mem_reads | `types_table_scan` | 786.13ms | 852.10ms | 1.1× | 0.2% | PASS |
| mem_reads | `table_scan` | 877.22ms | 938.88ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_read_only` | 87.93ms | 87.09ms | 1.0× | 0.6% | PASS |
| mem_writes | `oltp_bulk_insert` | 136.71ms | 207.43ms | 1.5× | 0.4% | PASS |
| mem_writes | `oltp_insert` | 11.30ms | 23.82ms | 2.1× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 44.83ms | 96.68ms | 2.2× | 1.0% | PASS |
| mem_writes | `oltp_update_non_index` | 31.76ms | 55.74ms | 1.8× | 0.9% | PASS |
| mem_writes | `oltp_delete_insert` | 36.48ms | 68.62ms | 1.9× | 0.6% | PASS |
| mem_writes | `oltp_write_only` | 19.35ms | 41.28ms | 2.1× | 1.0% | PASS |
| mem_writes | `types_delete_insert` | 25.60ms | 35.71ms | 1.4× | 0.8% | PASS |
| mem_writes | `oltp_read_write` | 63.70ms | 95.51ms | 1.5× | 0.7% | PASS |
| file_reads | `oltp_point_select` | 45.82ms | 28.74ms | 0.6× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 13.32ms | 10.12ms | 0.8× | 0.9% | PASS |
| file_reads | `oltp_sum_range` | 13.47ms | 10.04ms | 0.7× | 1.0% | PASS |
| file_reads | `oltp_order_range` | 2.66ms | 2.40ms | 0.9× | 1.4% | PASS |
| file_reads | `oltp_distinct_range` | 3.32ms | 3.12ms | 0.9× | 1.2% | PASS |
| file_reads | `oltp_index_scan` | 5.18ms | 5.09ms | 1.0× | 1.8% | PASS |
| file_reads | `select_random_points` | 21.32ms | 18.33ms | 0.9× | 1.3% | PASS |
| file_reads | `select_random_ranges` | 4.56ms | 4.28ms | 0.9× | 1.4% | PASS |
| file_reads | `covering_index_scan` | 4.86ms | 3.83ms | 0.8× | 1.5% | PASS |
| file_reads | `groupby_scan` | 24.39ms | 24.91ms | 1.0× | 0.3% | PASS |
| file_reads | `index_join` | 10.82ms | 7.71ms | 0.7× | 3.8% | PASS |
| file_reads | `index_join_scan` | 3.07ms | 5.02ms | 1.6× | 2.7% | PASS |
| file_reads | `types_table_scan` | 799.11ms | 860.12ms | 1.1× | 0.5% | PASS |
| file_reads | `table_scan` | 920.75ms | 958.41ms | 1.0× | 1.5% | PASS |
| file_reads | `oltp_read_only` | 128.05ms | 100.18ms | 0.8× | 1.0% | PASS |
| file_writes | `oltp_bulk_insert` | 150.33ms | 221.66ms | 1.5× | 0.7% | PASS |
| file_writes | `oltp_insert` | 15.15ms | 30.09ms | 2.0× | 1.9% | PASS |
| file_writes | `oltp_update_index` | 61.50ms | 112.43ms | 1.8× | 2.2% | PASS |
| file_writes | `oltp_update_non_index` | 46.45ms | 68.41ms | 1.5× | 2.3% | PASS |
| file_writes | `oltp_delete_insert` | 53.33ms | 81.62ms | 1.5× | 1.7% | PASS |
| file_writes | `oltp_write_only` | 33.94ms | 51.54ms | 1.5× | 1.8% | PASS |
| file_writes | `types_delete_insert` | 38.99ms | 43.24ms | 1.1× | 1.9% | PASS |
| file_writes | `oltp_read_write` | 84.86ms | 111.41ms | 1.3× | 1.7% | PASS |
| ac_reads | `oltp_point_select` | 32.54ms | 30.37ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 12.79ms | 10.50ms | 0.8× | 1.1% | PASS |
| ac_reads | `oltp_sum_range` | 12.79ms | 10.26ms | 0.8× | 1.3% | PASS |
| ac_reads | `oltp_order_range` | 2.62ms | 2.42ms | 0.9× | 2.1% | PASS |
| ac_reads | `oltp_distinct_range` | 3.22ms | 3.09ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_index_scan` | 3.90ms | 5.18ms | 1.3× | 1.9% | PASS |
| ac_reads | `select_random_points` | 20.37ms | 18.62ms | 0.9× | 1.6% | PASS |
| ac_reads | `select_random_ranges` | 3.23ms | 4.24ms | 1.3× | 1.5% | PASS |
| ac_reads | `covering_index_scan` | 3.49ms | 3.78ms | 1.1× | 1.4% | PASS |
| ac_reads | `groupby_scan` | 24.25ms | 24.89ms | 1.0× | 0.6% | PASS |
| ac_reads | `index_join` | 10.65ms | 8.01ms | 0.8× | 2.9% | PASS |
| ac_reads | `index_join_scan` | 3.08ms | 4.97ms | 1.6× | 3.2% | PASS |
| ac_reads | `types_table_scan` | 815.39ms | 872.59ms | 1.1× | 1.6% | PASS |
| ac_reads | `table_scan` | 923.46ms | 954.76ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_read_only` | 104.08ms | 98.56ms | 0.9× | 1.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 10.19ms | 29.32ms | 2.9× | 5.8% | PASS |
| ac_writes | `oltp_insert_ac` | 11.31ms | 40.12ms | 3.5× | 5.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 11.85ms | 46.00ms | 3.9× | 5.0% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 10.17ms | 38.72ms | 3.8× | 7.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 11.25ms | 41.16ms | 3.7× | 5.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.89ms | 41.35ms | 3.8× | 7.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 10.39ms | 36.93ms | 3.6× | 8.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 14.61ms | 44.85ms | 3.1× | 4.9% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 33.90ms | 40.82ms | 1.2× | 1.7% | PASS |
| mem_reads | `oltp_range_select` | 18.55ms | 21.31ms | 1.1× | 2.7% | PASS |
| mem_reads | `oltp_sum_range` | 16.95ms | 20.59ms | 1.2× | 1.0% | PASS |
| mem_reads | `oltp_order_range` | 3.49ms | 3.96ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 4.49ms | 5.10ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 4.31ms | 5.88ms | 1.4× | 2.2% | PASS |
| mem_reads | `select_random_points` | 24.98ms | 30.49ms | 1.2× | 1.9% | PASS |
| mem_reads | `select_random_ranges` | 7.60ms | 8.95ms | 1.2× | 1.6% | PASS |
| mem_reads | `covering_index_scan` | 4.17ms | 4.29ms | 1.0× | 1.8% | PASS |
| mem_reads | `groupby_scan` | 36.34ms | 41.09ms | 1.1× | 0.9% | PASS |
| mem_reads | `index_join` | 7.90ms | 10.44ms | 1.3× | 1.5% | PASS |
| mem_reads | `index_join_scan` | 4.01ms | 5.46ms | 1.4× | 2.0% | PASS |
| mem_reads | `types_table_scan` | 1.04s | 1.20s | 1.2× | 0.5% | PASS |
| mem_reads | `table_scan` | 1.22s | 1.30s | 1.1× | 1.8% | PASS |
| mem_reads | `oltp_read_only` | 153.56ms | 175.31ms | 1.1× | 1.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 244.51ms | 359.91ms | 1.5× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 18.71ms | 36.25ms | 1.9× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 64.11ms | 128.18ms | 2.0× | 0.9% | PASS |
| mem_writes | `oltp_update_non_index` | 48.43ms | 86.34ms | 1.8× | 1.0% | PASS |
| mem_writes | `oltp_delete_insert` | 47.42ms | 97.58ms | 2.1× | 0.9% | PASS |
| mem_writes | `oltp_write_only` | 25.66ms | 60.37ms | 2.4× | 0.8% | FAIL |
| mem_writes | `types_delete_insert` | 31.91ms | 54.22ms | 1.7× | 1.3% | PASS |
| mem_writes | `oltp_read_write` | 97.34ms | 163.25ms | 1.7× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 101.20ms | 58.81ms | 0.6× | 1.1% | PASS |
| file_reads | `oltp_range_select` | 25.52ms | 23.39ms | 0.9× | 1.1% | PASS |
| file_reads | `oltp_sum_range` | 24.29ms | 22.77ms | 0.9× | 1.6% | PASS |
| file_reads | `oltp_order_range` | 4.45ms | 4.28ms | 1.0× | 1.8% | PASS |
| file_reads | `oltp_distinct_range` | 5.59ms | 5.48ms | 1.0× | 1.7% | PASS |
| file_reads | `oltp_index_scan` | 11.63ms | 8.18ms | 0.7× | 1.6% | PASS |
| file_reads | `select_random_points` | 35.07ms | 34.24ms | 1.0× | 2.3% | PASS |
| file_reads | `select_random_ranges` | 14.95ms | 11.07ms | 0.7× | 1.3% | PASS |
| file_reads | `covering_index_scan` | 11.20ms | 6.34ms | 0.6× | 1.7% | PASS |
| file_reads | `groupby_scan` | 37.58ms | 41.64ms | 1.1× | 1.6% | PASS |
| file_reads | `index_join` | 11.98ms | 12.16ms | 1.0× | 1.6% | PASS |
| file_reads | `index_join_scan` | 5.01ms | 6.03ms | 1.2× | 2.7% | PASS |
| file_reads | `types_table_scan` | 1.05s | 1.20s | 1.1× | 1.0% | PASS |
| file_reads | `table_scan` | 1.17s | 1.29s | 1.1× | 0.5% | PASS |
| file_reads | `oltp_read_only` | 252.13ms | 201.69ms | 0.8× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 257.42ms | 369.97ms | 1.4× | 0.8% | PASS |
| file_writes | `oltp_insert` | 25.49ms | 42.17ms | 1.7× | 1.4% | PASS |
| file_writes | `oltp_update_index` | 94.70ms | 144.22ms | 1.5× | 1.6% | PASS |
| file_writes | `oltp_update_non_index` | 75.51ms | 100.13ms | 1.3× | 1.4% | PASS |
| file_writes | `oltp_delete_insert` | 76.19ms | 112.88ms | 1.5× | 1.5% | PASS |
| file_writes | `oltp_write_only` | 51.62ms | 72.77ms | 1.4× | 2.3% | PASS |
| file_writes | `types_delete_insert` | 49.82ms | 62.73ms | 1.3× | 1.6% | PASS |
| file_writes | `oltp_read_write` | 132.07ms | 177.98ms | 1.3× | 1.3% | PASS |
| ac_reads | `oltp_point_select` | 55.56ms | 58.40ms | 1.1× | 1.9% | PASS |
| ac_reads | `oltp_range_select` | 20.98ms | 23.41ms | 1.1× | 1.7% | PASS |
| ac_reads | `oltp_sum_range` | 19.37ms | 22.74ms | 1.2× | 1.2% | PASS |
| ac_reads | `oltp_order_range` | 3.85ms | 4.26ms | 1.1× | 1.9% | PASS |
| ac_reads | `oltp_distinct_range` | 4.90ms | 5.38ms | 1.1× | 1.4% | PASS |
| ac_reads | `oltp_index_scan` | 6.59ms | 7.94ms | 1.2× | 1.1% | PASS |
| ac_reads | `select_random_points` | 27.46ms | 34.00ms | 1.2× | 1.3% | PASS |
| ac_reads | `select_random_ranges` | 9.70ms | 10.95ms | 1.1× | 1.1% | PASS |
| ac_reads | `covering_index_scan` | 6.51ms | 6.23ms | 1.0× | 1.2% | PASS |
| ac_reads | `groupby_scan` | 36.58ms | 41.38ms | 1.1× | 1.0% | PASS |
| ac_reads | `index_join` | 9.31ms | 11.97ms | 1.3× | 1.4% | PASS |
| ac_reads | `index_join_scan` | 4.25ms | 5.86ms | 1.4× | 1.6% | PASS |
| ac_reads | `types_table_scan` | 1.04s | 1.20s | 1.2× | 0.7% | PASS |
| ac_reads | `table_scan` | 1.17s | 1.29s | 1.1× | 0.8% | PASS |
| ac_reads | `oltp_read_only` | 181.39ms | 201.76ms | 1.1× | 0.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.29ms | 56.38ms | 2.8× | 4.5% | PASS |
| ac_writes | `oltp_insert_ac` | 22.45ms | 73.31ms | 3.3× | 4.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.96ms | 83.28ms | 3.3× | 5.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.97ms | 65.29ms | 3.1× | 5.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.23ms | 75.20ms | 3.4× | 4.5% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.27ms | 75.56ms | 3.1× | 7.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.30ms | 68.52ms | 3.4× | 6.8% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.15ms | 85.76ms | 2.8× | 6.8% | PASS |

</details>

</details>

## Version-control latency

Wall time: 1m 43s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 67.44ms | 130.00ms | 51.9% | 0.3% | PASS |
| `status_dirty_many_tables` | 69.93ms | 130.00ms | 53.8% | 0.3% | PASS |
| `diff_regular_working_one_table` | 63.55ms | 120.00ms | 53.0% | 0.2% | PASS |
| `diff_regular_working_many_tables` | 73.55ms | 140.00ms | 52.5% | 0.2% | PASS |
| `diff_stat_working_many_tables` | 73.51ms | 140.00ms | 52.5% | 0.2% | PASS |
| `diff_schema_working_many_tables` | 74.15ms | 140.00ms | 53.0% | 0.2% | PASS |
| `branch_list_many_branches` | 15.29ms | 35.00ms | 43.7% | 1.2% | PASS |
| `branch_create_delete` | 22.82ms | 40.00ms | 57.0% | 2.4% | PASS |
| `checkout_branch_clean` | 99.46ms | 150.00ms | 66.3% | 5.1% | PASS |
| `merge_data_no_conflicts` | 28.50ms | 50.00ms | 57.0% | 2.9% | PASS |
| `merge_schema_no_conflicts` | 14.92ms | 35.00ms | 42.6% | 1.0% | PASS |
| `merge_data_conflicts` | 22.52ms | 180.00ms | 12.5% | 0.6% | PASS |
| `merge_data_conflicts_with_resolve` | 22.63ms | 180.00ms | 12.6% | 0.7% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
