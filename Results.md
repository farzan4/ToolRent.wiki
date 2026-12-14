# Experimental Results

## Milestone 4: Spatial Indexing & Booking Constraint Evaluation (2026-12-13)

- **Commit / Tag:** `d188eba1` (`v0.4-m4-spatial-sweep`) on `main`
- **Test & Sandbox Status:** `run_m4_sandbox_suite` reported `all_passed: True` and `spatial_parity: True`; `python -m pytest -q` passed `30 passed, 1 warning in 0.94s`.
- **Spatial Scaling Sweep Conditions:** `run_spatial_scaling_sweep` across `tool_counts = [50, 250, 1000]`, `center_lat = 33.7592`, `center_lon = -117.9897`, `radius_km = 10.0`, `iterations = 5` on temporary SQLite databases.

| Tools | Unindexed Matches | Indexed Matches | Unindexed Mean (ms) | Indexed Mean (ms) | Speedup Ratio |
| --- | --- | --- | --- | --- | --- |
| 50 | 50 | 50 | 0.057 | 0.058 | 0.993 |
| 250 | 66 | 66 | 0.096 | 0.096 | 1.001 |
| 1000 | 66 | 66 | 0.096 | 0.100 | 0.964 |

- **Key Observations:** Unindexed and indexed radius queries returned identical match counts (`all_rows_matched: True`) at every scale. At 50 to 1,000 rows in SQLite with 5 iterations, mean query times stayed under `0.100 ms` with speedup ratios near `1.0x` (`0.993`, `1.001`, `0.964`), where measurement variance and page/cache effects outweigh index pruning gains.
