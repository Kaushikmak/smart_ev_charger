# Simulated Battery Digital Twin ML Dataset

- **Total Episodes**: `90,000` (`10,000` per category × `9` categories)
- **Total 30s Windows**: `1,060,375`
- **Total 2.0s Time-Series Rows**: `15,995,625`
- **Total 0.1s High-Rate Time-Series Rows**: `6,423,300`
- **Total Size**: `7.23 GB`
- **Leak-Free Splits**: Deterministic `70% train / 15% val / 15% test` grouped strictly by `run_id`.

## Categories

| Category | Episodes | Windows | 2s TS Rows | Size (MB) | OV | UV | COC | DOC | OT | UT | LIMITED |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `01_normal_dynamic` | 10,000 | 125,080 | 1,886,200 | 891.3 | 0 | 1 | 0 | 0 | 0 | 0 | 2,048 |
| `02_charging_optimization` | 10,000 | 134,250 | 2,023,750 | 960.5 | 0 | 0 | 1,742 | 0 | 0 | 0 | 7,719 |
| `03_aging_soh_spectrum` | 10,000 | 201,045 | 3,025,675 | 1387.6 | 0 | 0 | 0 | 0 | 34 | 0 | 8,763 |
| `04_thermal_derating_limited` | 10,000 | 100,000 | 1,510,000 | 712.6 | 0 | 0 | 0 | 0 | 0 | 0 | 10,000 |
| `05_fault_temperature` | 10,000 | 100,000 | 1,510,000 | 606.4 | 0 | 13 | 0 | 0 | 3,910 | 4,770 | 0 |
| `06_fault_voltage` | 10,000 | 100,000 | 1,510,000 | 654.2 | 3,214 | 4,634 | 0 | 0 | 0 | 0 | 0 |
| `07_fault_overcurrent_multi` | 10,000 | 100,000 | 1,510,000 | 546.8 | 262 | 267 | 5,007 | 4,993 | 3,241 | 0 | 0 |
| `08_uncertainty_sensor_faults` | 10,000 | 100,000 | 1,510,000 | 724.3 | 0 | 3 | 0 | 0 | 0 | 0 | 7,986 |
| `09_pack_imbalance` | 10,000 | 100,000 | 1,510,000 | 919.9 | 0 | 3 | 716 | 791 | 473 | 0 | 4,003 |

## Files Inside Each Category Folder
- `episode_features.csv` & `episode_features.mat`: 1 row per episode (ground-truth cell/sensor params, trajectory stats, deltas, fault & BMS state labels).
- `window_features.csv` & `window_features.mat`: Non-overlapping 30s window statistics + window deltas (`dSOH_win`, `dR0_win`, `dT_true_win`, `SOC_true_end`, `Fault_Code`, `I_chg_lim_end`, `I_dis_lim_end`).
- `timeseries/ts_2s_shard*_part*.csv` & `.mat`: 2.0s time-series for all 10,000 episodes.
- `timeseries/ts_01s_shard*_part*.csv` & `.mat`: Full 0.1s resolution trajectories for `run_id` 1..200 per category.
- `shards/`: Raw per-shard CSV/MAT files.
