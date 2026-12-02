# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-02 08:41 UTC
>
> Commit: [`5fb9dd8656357052aa7d23f23bdc74b94435352b`](https://github.com/dolthub/doltlite/commit/5fb9dd8656357052aa7d23f23bdc74b94435352b)
>
> Runner: ubuntu26 20261122.9.1
>
> [GitHub Actions run](https://github.com/andypeng2015/doltlite/actions/runs/46830257010)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class.

### In-memory

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 9.84s | 10.16s | 1.0× | 1.3% | **PASS** |
| Writes | 1.91s | 3.25s | 1.7× | 1.1% | **FAIL** |

### File-backed

| Operation | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---:|---:|---:|---:|---|
| Reads | 10.59s | 10.31s | 1.0× | 1.1% | **PASS** |
| Writes | 4.14s | 4.58s | 1.1× | 3.6% | **PASS** |
| Autocommit writes | 866.61ms | 2.62s | 3.0× | 9.0% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.9× for a section average. Durable autocommit writes use 6.0× and 5.0× ceilings respectively.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | SQLite median total | DoltLite median total | Ratio | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 2.15s | 2.17s | 1.0× | 2.2% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 2.62s | 2.42s | 0.9× | 1.8% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 2.55s | 2.69s | 1.1× | 1.0% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 2.52s | 2.88s | 1.1× | 1.4% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 348.02ms | 581.60ms | 1.7× | 1.6% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 494.60ms | 831.48ms | 1.7× | 1.7% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 488.16ms | 851.23ms | 1.7× | 1.1% | **FAIL** |
| In-memory | Writes | compositepk | 8 | 55 | 575.18ms | 987.17ms | 1.7× | 0.9% | **FAIL** |
| File-backed | Reads | int | 15 | 55 | 2.23s | 2.18s | 1.0× | 1.4% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 2.86s | 2.46s | 0.9× | 0.8% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 2.64s | 2.70s | 1.0× | 1.1% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 2.87s | 2.97s | 1.0× | 1.2% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 880.53ms | 867.22ms | 1.0× | 11.3% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.25s | 1.27s | 1.0× | 5.1% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.25s | 1.35s | 1.1× | 2.9% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 756.17ms | 1.09s | 1.4× | 1.6% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 2.10s | 2.19s | 1.0× | 1.2% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 2.73s | 2.48s | 0.9× | 1.1% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 2.59s | 2.72s | 1.0× | 1.2% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 2.65s | 2.96s | 1.1× | 1.4% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 262.01ms | 825.75ms | 3.2× | 52.8% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 166.10ms | 510.85ms | 3.1× | 13.2% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 250.30ms | 707.42ms | 2.8× | 6.8% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 188.20ms | 573.41ms | 3.0× | 6.1% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.69ms | 22.46ms | 1.1× | 2.5% | PASS |
| mem_reads | `oltp_range_select` | 9.47ms | 8.99ms | 0.9× | 4.0% | PASS |
| mem_reads | `oltp_sum_range` | 8.06ms | 8.77ms | 1.1× | 2.7% | PASS |
| mem_reads | `oltp_order_range` | 2.20ms | 2.31ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 2.99ms | 3.16ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 3.15ms | 4.17ms | 1.3× | 2.2% | PASS |
| mem_reads | `select_random_points` | 9.37ms | 9.47ms | 1.0× | 2.2% | PASS |
| mem_reads | `select_random_ranges` | 2.69ms | 3.21ms | 1.2× | 1.5% | PASS |
| mem_reads | `covering_index_scan` | 3.28ms | 3.39ms | 1.0× | 2.4% | PASS |
| mem_reads | `groupby_scan` | 24.79ms | 27.24ms | 1.1× | 1.0% | PASS |
| mem_reads | `index_join` | 4.52ms | 6.19ms | 1.4× | 2.5% | PASS |
| mem_reads | `index_join_scan` | 2.73ms | 3.92ms | 1.4× | 2.4% | PASS |
| mem_reads | `types_table_scan` | 885.66ms | 936.81ms | 1.1× | 1.2% | PASS |
| mem_reads | `table_scan` | 1.09s | 1.04s | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_read_only` | 84.32ms | 91.22ms | 1.1× | 1.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 134.84ms | 204.51ms | 1.5× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 11.73ms | 21.79ms | 1.9× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 43.16ms | 84.56ms | 2.0× | 1.6% | PASS |
| mem_writes | `oltp_update_non_index` | 30.86ms | 51.55ms | 1.7× | 1.6% | PASS |
| mem_writes | `oltp_delete_insert` | 35.88ms | 60.46ms | 1.7× | 1.6% | PASS |
| mem_writes | `oltp_write_only` | 18.18ms | 39.48ms | 2.2× | 1.9% | PASS |
| mem_writes | `types_delete_insert` | 19.88ms | 30.80ms | 1.5× | 2.1% | PASS |
| mem_writes | `oltp_read_write` | 53.51ms | 88.44ms | 1.7× | 3.0% | PASS |
| file_reads | `oltp_point_select` | 87.85ms | 38.10ms | 0.4× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 16.33ms | 10.52ms | 0.6× | 2.7% | PASS |
| file_reads | `oltp_sum_range` | 14.50ms | 10.29ms | 0.7× | 1.4% | PASS |
| file_reads | `oltp_order_range` | 2.92ms | 2.52ms | 0.9× | 2.6% | PASS |
| file_reads | `oltp_distinct_range` | 3.74ms | 3.34ms | 0.9× | 1.5% | PASS |
| file_reads | `oltp_index_scan` | 10.17ms | 5.84ms | 0.6× | 1.4% | PASS |
| file_reads | `select_random_points` | 15.79ms | 10.63ms | 0.7× | 2.4% | PASS |
| file_reads | `select_random_ranges` | 9.59ms | 4.84ms | 0.5× | 1.1% | PASS |
| file_reads | `covering_index_scan` | 10.49ms | 5.25ms | 0.5× | 0.9% | PASS |
| file_reads | `groupby_scan` | 25.07ms | 27.28ms | 1.1× | 0.6% | PASS |
| file_reads | `index_join` | 8.38ms | 7.48ms | 0.9× | 1.5% | PASS |
| file_reads | `index_join_scan` | 3.49ms | 4.01ms | 1.1× | 2.3% | PASS |
| file_reads | `types_table_scan` | 850.32ms | 922.29ms | 1.1× | 0.5% | PASS |
| file_reads | `table_scan` | 982.48ms | 1.02s | 1.0× | 2.0% | PASS |
| file_reads | `oltp_read_only` | 185.60ms | 114.81ms | 0.6× | 0.7% | PASS |
| file_writes | `oltp_bulk_insert` | 188.25ms | 254.85ms | 1.4× | 12.2% | PASS |
| file_writes | `oltp_insert` | 28.51ms | 32.92ms | 1.2× | 31.4% | PASS |
| file_writes | `oltp_update_index` | 135.63ms | 128.28ms | 0.9× | 11.9% | PASS |
| file_writes | `oltp_update_non_index` | 119.39ms | 93.43ms | 0.8× | 10.8% | PASS |
| file_writes | `oltp_delete_insert` | 119.93ms | 107.51ms | 0.9× | 11.3% | PASS |
| file_writes | `oltp_write_only` | 89.01ms | 72.15ms | 0.8× | 11.4% | PASS |
| file_writes | `types_delete_insert` | 65.78ms | 50.39ms | 0.8× | 10.9% | PASS |
| file_writes | `oltp_read_write` | 134.03ms | 127.68ms | 1.0× | 7.1% | PASS |
| ac_reads | `oltp_point_select` | 41.25ms | 39.27ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_range_select` | 12.02ms | 10.77ms | 0.9× | 1.5% | PASS |
| ac_reads | `oltp_sum_range` | 10.71ms | 10.57ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_order_range` | 2.59ms | 2.53ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_distinct_range` | 3.32ms | 3.36ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_index_scan` | 5.68ms | 6.00ms | 1.1× | 1.2% | PASS |
| ac_reads | `select_random_points` | 11.05ms | 10.59ms | 1.0× | 1.6% | PASS |
| ac_reads | `select_random_ranges` | 4.93ms | 4.84ms | 1.0× | 0.8% | PASS |
| ac_reads | `covering_index_scan` | 5.82ms | 5.23ms | 0.9× | 1.0% | PASS |
| ac_reads | `groupby_scan` | 24.76ms | 27.34ms | 1.1× | 0.8% | PASS |
| ac_reads | `index_join` | 6.08ms | 7.51ms | 1.2× | 1.4% | PASS |
| ac_reads | `index_join_scan` | 3.10ms | 4.02ms | 1.3× | 2.6% | PASS |
| ac_reads | `types_table_scan` | 855.92ms | 923.87ms | 1.1× | 0.9% | PASS |
| ac_reads | `table_scan` | 995.94ms | 1.02s | 1.0× | 2.8% | PASS |
| ac_reads | `oltp_read_only` | 117.58ms | 115.06ms | 1.0× | 1.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 23.53ms | 85.64ms | 3.6× | 65.5% | PASS |
| ac_writes | `oltp_insert_ac` | 32.15ms | 123.81ms | 3.9× | 40.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 33.11ms | 112.89ms | 3.4× | 32.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 50.42ms | 115.78ms | 2.3× | 62.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 27.36ms | 99.77ms | 3.6× | 53.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 31.05ms | 98.61ms | 3.2× | 50.3% | PASS |
| ac_writes | `types_delete_insert_ac` | 23.15ms | 79.02ms | 3.4× | 51.8% | PASS |
| ac_writes | `oltp_read_write_ac` | 41.23ms | 110.23ms | 2.7× | 55.7% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 31.68ms | 29.40ms | 0.9× | 1.8% | PASS |
| mem_reads | `oltp_range_select` | 15.72ms | 11.37ms | 0.7× | 2.1% | PASS |
| mem_reads | `oltp_sum_range` | 13.79ms | 11.23ms | 0.8× | 1.9% | PASS |
| mem_reads | `oltp_order_range` | 2.88ms | 2.62ms | 0.9× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 3.65ms | 3.46ms | 0.9× | 1.5% | PASS |
| mem_reads | `oltp_index_scan` | 3.29ms | 5.02ms | 1.5× | 1.8% | PASS |
| mem_reads | `select_random_points` | 20.58ms | 17.30ms | 0.8× | 2.8% | PASS |
| mem_reads | `select_random_ranges` | 2.94ms | 4.29ms | 1.5× | 1.1% | PASS |
| mem_reads | `covering_index_scan` | 3.35ms | 3.91ms | 1.2× | 2.0% | PASS |
| mem_reads | `groupby_scan` | 29.34ms | 28.98ms | 1.0× | 0.6% | PASS |
| mem_reads | `index_join` | 9.43ms | 7.92ms | 0.8× | 2.1% | PASS |
| mem_reads | `index_join_scan` | 3.29ms | 4.94ms | 1.5× | 2.5% | PASS |
| mem_reads | `types_table_scan` | 1.10s | 1.04s | 1.0× | 0.9% | PASS |
| mem_reads | `table_scan` | 1.25s | 1.14s | 0.9× | 0.6% | PASS |
| mem_reads | `oltp_read_only` | 126.74ms | 110.85ms | 0.9× | 1.2% | PASS |
| mem_writes | `oltp_bulk_insert` | 179.66ms | 283.12ms | 1.6× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 13.90ms | 31.30ms | 2.3× | 1.1% | PASS |
| mem_writes | `oltp_update_index` | 59.33ms | 127.33ms | 2.1× | 2.0% | PASS |
| mem_writes | `oltp_update_non_index` | 46.29ms | 76.32ms | 1.6× | 1.8% | PASS |
| mem_writes | `oltp_delete_insert` | 48.27ms | 92.86ms | 1.9× | 1.8% | PASS |
| mem_writes | `oltp_write_only` | 24.87ms | 54.84ms | 2.2× | 1.8% | PASS |
| mem_writes | `types_delete_insert` | 33.31ms | 46.22ms | 1.4× | 1.5% | PASS |
| mem_writes | `oltp_read_write` | 88.98ms | 119.49ms | 1.3× | 1.6% | PASS |
| file_reads | `oltp_point_select` | 100.92ms | 45.57ms | 0.5× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 23.69ms | 12.98ms | 0.5× | 1.5% | PASS |
| file_reads | `oltp_sum_range` | 20.92ms | 12.76ms | 0.6× | 1.4% | PASS |
| file_reads | `oltp_order_range` | 3.66ms | 2.80ms | 0.8× | 0.7% | PASS |
| file_reads | `oltp_distinct_range` | 4.47ms | 3.64ms | 0.8× | 0.7% | PASS |
| file_reads | `oltp_index_scan` | 10.41ms | 6.67ms | 0.6× | 0.8% | PASS |
| file_reads | `select_random_points` | 27.58ms | 18.58ms | 0.7× | 2.3% | PASS |
| file_reads | `select_random_ranges` | 9.82ms | 5.93ms | 0.6× | 0.6% | PASS |
| file_reads | `covering_index_scan` | 10.67ms | 5.61ms | 0.5× | 0.8% | PASS |
| file_reads | `groupby_scan` | 30.05ms | 29.13ms | 1.0× | 0.9% | PASS |
| file_reads | `index_join` | 13.56ms | 8.89ms | 0.7× | 0.7% | PASS |
| file_reads | `index_join_scan` | 4.13ms | 5.10ms | 1.2× | 1.4% | PASS |
| file_reads | `types_table_scan` | 1.10s | 1.04s | 0.9× | 0.9% | PASS |
| file_reads | `table_scan` | 1.27s | 1.13s | 0.9× | 0.7% | PASS |
| file_reads | `oltp_read_only` | 224.57ms | 132.38ms | 0.6× | 0.8% | PASS |
| file_writes | `oltp_bulk_insert` | 258.04ms | 350.75ms | 1.4× | 3.8% | PASS |
| file_writes | `oltp_insert` | 25.76ms | 53.86ms | 2.1× | 5.8% | PASS |
| file_writes | `oltp_update_index` | 177.43ms | 205.31ms | 1.2× | 8.2% | PASS |
| file_writes | `oltp_update_non_index` | 146.02ms | 133.05ms | 0.9× | 4.0% | PASS |
| file_writes | `oltp_delete_insert` | 182.49ms | 159.00ms | 0.9× | 1.4% | PASS |
| file_writes | `oltp_write_only` | 119.90ms | 108.86ms | 0.9× | 6.4% | PASS |
| file_writes | `types_delete_insert` | 149.21ms | 81.50ms | 0.5× | 12.7% | PASS |
| file_writes | `oltp_read_write` | 190.50ms | 177.78ms | 0.9× | 4.5% | PASS |
| ac_reads | `oltp_point_select` | 53.69ms | 45.97ms | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_range_select` | 18.77ms | 13.04ms | 0.7× | 1.3% | PASS |
| ac_reads | `oltp_sum_range` | 16.68ms | 13.01ms | 0.8× | 1.1% | PASS |
| ac_reads | `oltp_order_range` | 3.27ms | 2.81ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 4.04ms | 3.65ms | 0.9× | 0.7% | PASS |
| ac_reads | `oltp_index_scan` | 5.84ms | 6.75ms | 1.2× | 1.0% | PASS |
| ac_reads | `select_random_points` | 23.47ms | 19.18ms | 0.8× | 2.6% | PASS |
| ac_reads | `select_random_ranges` | 5.20ms | 5.98ms | 1.2× | 1.1% | PASS |
| ac_reads | `covering_index_scan` | 5.98ms | 5.65ms | 0.9× | 1.1% | PASS |
| ac_reads | `groupby_scan` | 29.70ms | 29.29ms | 1.0× | 0.8% | PASS |
| ac_reads | `index_join` | 11.60ms | 9.13ms | 0.8× | 1.6% | PASS |
| ac_reads | `index_join_scan` | 3.74ms | 5.20ms | 1.4× | 1.5% | PASS |
| ac_reads | `types_table_scan` | 1.11s | 1.05s | 0.9× | 0.9% | PASS |
| ac_reads | `table_scan` | 1.28s | 1.13s | 0.9× | 0.7% | PASS |
| ac_reads | `oltp_read_only` | 155.24ms | 131.49ms | 0.8× | 1.1% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 18.35ms | 47.50ms | 2.6× | 10.7% | PASS |
| ac_writes | `oltp_insert_ac` | 20.79ms | 59.48ms | 2.9× | 6.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 21.75ms | 78.33ms | 3.6× | 24.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 16.99ms | 58.54ms | 3.4× | 9.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.58ms | 66.91ms | 3.0× | 18.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 21.07ms | 69.71ms | 3.3× | 17.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 18.57ms | 59.27ms | 3.2× | 10.7% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.01ms | 71.11ms | 2.7× | 15.7% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 32.56ms | 32.01ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_range_select` | 14.01ms | 12.33ms | 0.9× | 0.9% | PASS |
| mem_reads | `oltp_sum_range` | 13.54ms | 11.90ms | 0.9× | 1.0% | PASS |
| mem_reads | `oltp_order_range` | 2.99ms | 2.95ms | 1.0× | 0.9% | PASS |
| mem_reads | `oltp_distinct_range` | 3.88ms | 3.92ms | 1.0× | 0.7% | PASS |
| mem_reads | `oltp_index_scan` | 3.64ms | 5.44ms | 1.5× | 1.4% | PASS |
| mem_reads | `select_random_points` | 21.06ms | 19.82ms | 0.9× | 0.8% | PASS |
| mem_reads | `select_random_ranges` | 2.93ms | 4.68ms | 1.6× | 1.5% | PASS |
| mem_reads | `covering_index_scan` | 3.44ms | 4.07ms | 1.2× | 1.2% | PASS |
| mem_reads | `groupby_scan` | 33.77ms | 33.54ms | 1.0× | 0.4% | PASS |
| mem_reads | `index_join` | 10.63ms | 8.96ms | 0.8× | 1.9% | PASS |
| mem_reads | `index_join_scan` | 3.21ms | 5.26ms | 1.6× | 1.3% | PASS |
| mem_reads | `types_table_scan` | 1.05s | 1.16s | 1.1× | 0.9% | PASS |
| mem_reads | `table_scan` | 1.23s | 1.27s | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_read_only` | 121.68ms | 120.36ms | 1.0× | 1.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 187.04ms | 287.44ms | 1.5× | 0.4% | PASS |
| mem_writes | `oltp_insert` | 15.30ms | 32.94ms | 2.2× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 57.31ms | 130.20ms | 2.3× | 1.1% | PASS |
| mem_writes | `oltp_update_non_index` | 41.09ms | 75.23ms | 1.8× | 1.1% | PASS |
| mem_writes | `oltp_delete_insert` | 47.42ms | 95.18ms | 2.0× | 0.8% | PASS |
| mem_writes | `oltp_write_only` | 24.45ms | 56.83ms | 2.3× | 1.1% | FAIL |
| mem_writes | `types_delete_insert` | 32.98ms | 47.52ms | 1.4× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 82.56ms | 125.89ms | 1.5× | 1.4% | PASS |
| file_reads | `oltp_point_select` | 61.72ms | 37.92ms | 0.6× | 1.1% | PASS |
| file_reads | `oltp_range_select` | 17.27ms | 13.19ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_sum_range` | 16.64ms | 12.73ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_order_range` | 3.41ms | 3.10ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_distinct_range` | 4.32ms | 4.08ms | 0.9× | 1.0% | PASS |
| file_reads | `oltp_index_scan` | 6.97ms | 6.26ms | 0.9× | 0.9% | PASS |
| file_reads | `select_random_points` | 25.19ms | 20.95ms | 0.8× | 1.6% | PASS |
| file_reads | `select_random_ranges` | 6.06ms | 5.42ms | 0.9× | 0.9% | PASS |
| file_reads | `covering_index_scan` | 6.72ms | 4.89ms | 0.7× | 1.2% | PASS |
| file_reads | `groupby_scan` | 34.48ms | 33.77ms | 1.0× | 0.4% | PASS |
| file_reads | `index_join` | 13.04ms | 9.93ms | 0.8× | 1.7% | PASS |
| file_reads | `index_join_scan` | 3.76ms | 5.61ms | 1.5× | 1.7% | PASS |
| file_reads | `types_table_scan` | 1.05s | 1.16s | 1.1× | 1.2% | PASS |
| file_reads | `table_scan` | 1.22s | 1.26s | 1.0× | 1.3% | PASS |
| file_reads | `oltp_read_only` | 162.65ms | 128.42ms | 0.8× | 0.7% | PASS |
| file_writes | `oltp_bulk_insert` | 260.90ms | 360.86ms | 1.4× | 3.2% | PASS |
| file_writes | `oltp_insert` | 41.19ms | 60.90ms | 1.5× | 4.6% | PASS |
| file_writes | `oltp_update_index` | 174.83ms | 221.83ms | 1.3× | 2.7% | PASS |
| file_writes | `oltp_update_non_index` | 154.02ms | 143.03ms | 0.9× | 1.8% | PASS |
| file_writes | `oltp_delete_insert` | 174.16ms | 169.50ms | 1.0× | 3.3% | PASS |
| file_writes | `oltp_write_only` | 129.13ms | 117.20ms | 0.9× | 2.2% | PASS |
| file_writes | `types_delete_insert` | 131.01ms | 93.32ms | 0.7× | 3.1% | PASS |
| file_writes | `oltp_read_write` | 188.98ms | 187.34ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_point_select` | 41.78ms | 38.10ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_range_select` | 15.16ms | 13.20ms | 0.9× | 0.8% | PASS |
| ac_reads | `oltp_sum_range` | 14.64ms | 12.77ms | 0.9× | 0.8% | PASS |
| ac_reads | `oltp_order_range` | 3.21ms | 3.06ms | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_distinct_range` | 4.12ms | 4.07ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_index_scan` | 5.00ms | 6.26ms | 1.3× | 1.4% | PASS |
| ac_reads | `select_random_points` | 22.96ms | 20.87ms | 0.9× | 1.1% | PASS |
| ac_reads | `select_random_ranges` | 4.09ms | 5.42ms | 1.3× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 4.67ms | 4.88ms | 1.0× | 1.2% | PASS |
| ac_reads | `groupby_scan` | 34.01ms | 33.70ms | 1.0× | 0.4% | PASS |
| ac_reads | `index_join` | 11.79ms | 9.72ms | 0.8× | 1.0% | PASS |
| ac_reads | `index_join_scan` | 3.56ms | 5.59ms | 1.6× | 1.2% | PASS |
| ac_reads | `types_table_scan` | 1.08s | 1.17s | 1.1× | 1.8% | PASS |
| ac_reads | `table_scan` | 1.21s | 1.26s | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_read_only` | 137.96ms | 130.71ms | 0.9× | 1.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 30.17ms | 75.81ms | 2.5× | 5.7% | PASS |
| ac_writes | `oltp_insert_ac` | 31.27ms | 88.59ms | 2.8× | 6.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 32.18ms | 96.35ms | 3.0× | 7.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 29.06ms | 81.92ms | 2.8× | 6.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 31.23ms | 90.96ms | 2.9× | 9.3% | PASS |
| ac_writes | `oltp_write_only_ac` | 31.20ms | 92.42ms | 3.0× | 7.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 29.48ms | 84.39ms | 2.9× | 6.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 35.70ms | 96.97ms | 2.7× | 6.3% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 32.00ms | 40.23ms | 1.3× | 1.5% | PASS |
| mem_reads | `oltp_range_select` | 18.74ms | 21.98ms | 1.2× | 1.4% | PASS |
| mem_reads | `oltp_sum_range` | 17.06ms | 21.11ms | 1.2× | 1.4% | PASS |
| mem_reads | `oltp_order_range` | 3.50ms | 4.17ms | 1.2× | 1.5% | PASS |
| mem_reads | `oltp_distinct_range` | 4.49ms | 5.31ms | 1.2× | 0.9% | PASS |
| mem_reads | `oltp_index_scan` | 4.28ms | 5.92ms | 1.4× | 1.5% | PASS |
| mem_reads | `select_random_points` | 24.40ms | 30.25ms | 1.2× | 1.2% | PASS |
| mem_reads | `select_random_ranges` | 7.33ms | 8.85ms | 1.2× | 1.1% | PASS |
| mem_reads | `covering_index_scan` | 4.16ms | 4.37ms | 1.0× | 1.7% | PASS |
| mem_reads | `groupby_scan` | 36.44ms | 41.56ms | 1.1× | 0.7% | PASS |
| mem_reads | `index_join` | 7.83ms | 10.39ms | 1.3× | 1.9% | PASS |
| mem_reads | `index_join_scan` | 3.82ms | 5.46ms | 1.4× | 2.9% | PASS |
| mem_reads | `types_table_scan` | 1.04s | 1.20s | 1.2× | 0.3% | PASS |
| mem_reads | `table_scan` | 1.17s | 1.30s | 1.1× | 0.5% | PASS |
| mem_reads | `oltp_read_only` | 147.02ms | 178.78ms | 1.2× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 243.00ms | 355.49ms | 1.5× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 18.44ms | 35.77ms | 1.9× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 63.62ms | 128.69ms | 2.0× | 0.8% | PASS |
| mem_writes | `oltp_update_non_index` | 48.58ms | 87.13ms | 1.8× | 0.7% | PASS |
| mem_writes | `oltp_delete_insert` | 47.28ms | 98.54ms | 2.1× | 0.8% | PASS |
| mem_writes | `oltp_write_only` | 25.56ms | 61.01ms | 2.4× | 0.8% | FAIL |
| mem_writes | `types_delete_insert` | 31.17ms | 55.31ms | 1.8× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 97.52ms | 165.24ms | 1.7× | 1.2% | PASS |
| file_reads | `oltp_point_select` | 100.89ms | 58.73ms | 0.6× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 26.00ms | 23.99ms | 0.9× | 1.7% | PASS |
| file_reads | `oltp_sum_range` | 24.35ms | 23.35ms | 1.0× | 1.5% | PASS |
| file_reads | `oltp_order_range` | 4.32ms | 4.45ms | 1.0× | 1.1% | PASS |
| file_reads | `oltp_distinct_range` | 5.36ms | 5.59ms | 1.0× | 1.1% | PASS |
| file_reads | `oltp_index_scan` | 11.23ms | 7.95ms | 0.7× | 1.2% | PASS |
| file_reads | `select_random_points` | 32.98ms | 33.65ms | 1.0× | 1.1% | PASS |
| file_reads | `select_random_ranges` | 14.56ms | 10.98ms | 0.8× | 1.2% | PASS |
| file_reads | `covering_index_scan` | 11.06ms | 6.28ms | 0.6× | 1.1% | PASS |
| file_reads | `groupby_scan` | 37.62ms | 41.91ms | 1.1× | 1.2% | PASS |
| file_reads | `index_join` | 11.84ms | 11.96ms | 1.0× | 1.3% | PASS |
| file_reads | `index_join_scan` | 4.72ms | 5.82ms | 1.2× | 2.3% | PASS |
| file_reads | `types_table_scan` | 1.04s | 1.20s | 1.2× | 0.6% | PASS |
| file_reads | `table_scan` | 1.28s | 1.32s | 1.0× | 6.9% | PASS |
| file_reads | `oltp_read_only` | 261.25ms | 209.24ms | 0.8× | 1.1% | PASS |
| file_writes | `oltp_bulk_insert` | 256.18ms | 369.63ms | 1.4× | 1.1% | PASS |
| file_writes | `oltp_insert` | 25.47ms | 42.52ms | 1.7× | 1.5% | PASS |
| file_writes | `oltp_update_index` | 96.78ms | 147.36ms | 1.5× | 2.9% | PASS |
| file_writes | `oltp_update_non_index` | 77.12ms | 101.77ms | 1.3× | 1.3% | PASS |
| file_writes | `oltp_delete_insert` | 77.93ms | 116.21ms | 1.5× | 2.0% | PASS |
| file_writes | `oltp_write_only` | 49.74ms | 71.79ms | 1.4× | 1.8% | PASS |
| file_writes | `types_delete_insert` | 49.04ms | 62.30ms | 1.3× | 1.8% | PASS |
| file_writes | `oltp_read_write` | 123.92ms | 176.14ms | 1.4× | 1.1% | PASS |
| ac_reads | `oltp_point_select` | 54.77ms | 58.66ms | 1.1× | 1.2% | PASS |
| ac_reads | `oltp_range_select` | 21.66ms | 24.04ms | 1.1× | 1.0% | PASS |
| ac_reads | `oltp_sum_range` | 19.70ms | 23.36ms | 1.2× | 1.4% | PASS |
| ac_reads | `oltp_order_range` | 4.00ms | 4.46ms | 1.1× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 5.03ms | 5.65ms | 1.1× | 1.1% | PASS |
| ac_reads | `oltp_index_scan` | 6.91ms | 8.09ms | 1.2× | 1.8% | PASS |
| ac_reads | `select_random_points` | 28.03ms | 33.83ms | 1.2× | 1.5% | PASS |
| ac_reads | `select_random_ranges` | 9.92ms | 11.00ms | 1.1× | 1.0% | PASS |
| ac_reads | `covering_index_scan` | 6.66ms | 6.43ms | 1.0× | 1.5% | PASS |
| ac_reads | `groupby_scan` | 37.35ms | 42.07ms | 1.1× | 0.8% | PASS |
| ac_reads | `index_join` | 9.43ms | 12.05ms | 1.3× | 1.6% | PASS |
| ac_reads | `index_join_scan` | 4.28ms | 5.78ms | 1.3× | 1.4% | PASS |
| ac_reads | `types_table_scan` | 1.04s | 1.20s | 1.2× | 0.7% | PASS |
| ac_reads | `table_scan` | 1.22s | 1.31s | 1.1× | 3.8% | PASS |
| ac_reads | `oltp_read_only` | 186.51ms | 208.54ms | 1.1× | 1.5% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.65ms | 56.05ms | 2.7× | 5.8% | PASS |
| ac_writes | `oltp_insert_ac` | 23.70ms | 72.83ms | 3.1× | 6.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.60ms | 83.42ms | 3.4× | 5.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.05ms | 65.76ms | 3.0× | 6.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.48ms | 74.42ms | 3.2× | 6.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.80ms | 74.32ms | 3.1× | 5.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.60ms | 64.93ms | 3.2× | 8.7% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.31ms | 81.68ms | 2.8× | 6.1% | PASS |

</details>

</details>

## Version-control latency

Wall time: 1m 47s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 67.72ms | 130.00ms | 52.1% | 0.4% | PASS |
| `status_dirty_many_tables` | 70.60ms | 130.00ms | 54.3% | 0.4% | PASS |
| `diff_regular_working_one_table` | 63.60ms | 120.00ms | 53.0% | 0.3% | PASS |
| `diff_regular_working_many_tables` | 73.88ms | 140.00ms | 52.8% | 0.5% | PASS |
| `diff_stat_working_many_tables` | 74.28ms | 140.00ms | 53.1% | 0.5% | PASS |
| `diff_schema_working_many_tables` | 75.04ms | 140.00ms | 53.6% | 0.6% | PASS |
| `branch_list_many_branches` | 15.68ms | 35.00ms | 44.8% | 1.0% | PASS |
| `branch_create_delete` | 17.58ms | 40.00ms | 43.9% | 1.8% | PASS |
| `checkout_branch_clean` | 92.11ms | 150.00ms | 61.4% | 3.0% | PASS |
| `merge_data_no_conflicts` | 29.81ms | 50.00ms | 59.6% | 11.8% | PASS |
| `merge_schema_no_conflicts` | 15.54ms | 35.00ms | 44.4% | 1.6% | PASS |
| `merge_data_conflicts` | 23.18ms | 180.00ms | 12.9% | 1.1% | PASS |
| `merge_data_conflicts_with_resolve` | 23.34ms | 180.00ms | 13.0% | 0.9% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
