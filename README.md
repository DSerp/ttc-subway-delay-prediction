# TTC Subway Delay Prediction (2022-2026)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DSerp/ttc-subway-delay-prediction/blob/main/ttc_subway_delays.ipynb)

Predicts whether a logged TTC subway incident will cause a delay over 10 minutes (`Min Delay > 10`, about 5.6% of post-COVID incidents across 2022–2026 on Lines 1, 2 and 4; 4.1% in 2026) using TabPFN (`tabpfn-client`). Experiments compare core features, low-cardinality normalized context and recent counts, hourly Toronto weather, Ontario holidays, downtown sports schedules, and recently ended delay carryover.

## Results (2026 test set, 5,000 incidents)

All models share one split on post-COVID data (`2022-01-01` onward, excluding closed Line 3 SRT): train on 2022–October 2025 (`88,631` rows; Baseline uses latest 20k), validate on November–December 2025 (`4,000` rows), and test on 5,000 random 2026 incidents. `Min Gap` is excluded since it's only known afterward.

| Model | ROC-AUC | PR-AUC (AP) | Log Loss | Val-Tuned F1 | Prec @0.50 (Alerts) |
|---|---:|---:|---:|---:|---:|
| 1. Baseline (20k, 16 feats) | 0.9078 | 0.3201 | 0.1261 | 0.3750 | **0.5455** (33) |
| 2. High-Effort (89k, 25 feats) | 0.9104 | 0.3363 | 0.1186 | 0.3738 | 0.5227 (44) |
| 3. Weather+Holiday (89k, 35 feats) | 0.9086 | 0.3331 | 0.1192 | **0.4060** | 0.5238 (42) |
| 4. Downtown Events (89k, 29 feats) | 0.9107 | **0.3397** | 0.1186 | 0.3610 | 0.5000 (50) |
| 5. Events+Carryover (89k, 36 feats) | **0.9116** | 0.3384 | **0.1184** | 0.3693 | 0.5263 (38) |

- Keeping every categorical column at `<= 30` unique values for TabPFN (`station_zone`: 13, `code_category`: 20, `code_dept`: 7, `Line`: 6, `location_type`: 5, `Bound`: 5, `fleet_type`: 5, `code_group`: 5) while encoding physical station topology (`station_pos`, `stops_from_core`, `station_is_terminus`) and strictly causal per-code severity (`code_hist_major_rate`, `code_hist_mean_delay`, `code_hist_log_count` from delays already ended before `t`) lifts all five models above `0.907` ROC-AUC and `0.320` PR-AUC.
- **Downtown Events** achieved the highest 2026 test PR-AUC (`0.340`), while **Events+Carryover** led on ROC-AUC (`0.912`) and Log Loss (`0.1184`) with `0.338` PR-AUC.
- **Weather+Holiday** achieved the highest Val-Tuned F1 (`0.406`), and **High-Effort** led on validation PR-AUC so it drives the notebook's alert tiers: High Alert flags `1.16%` of 2026 incidents with a `53.4%` hit rate (`31/58`, vs. `4.2%` base rate), and Watch + High Alert together capture `38.1%` of delays over 10 minutes.
- With 210 long delays in the test set, PR-AUC gaps under `0.01` among the four 89k-row thinking models are within sampling noise.

## Repository Structure

```text
ttc-subway-delay-prediction/
├── README.md
├── ttc_subway_delays.ipynb                # Self-contained Colab notebook
└── data/
    ├── ttc_subway_delay_2022_2026.csv.gz      # Post-COVID 2022-2026 TTC subway delays, Lines 1/2/4 (115,260 rows)
    ├── toronto_weather_hourly_2022_2026.csv   # Open-Meteo hourly Toronto weather (2022-2026)
    ├── toronto_downtown_games_2022_2026.csv   # Rogers Centre & Scotiabank Arena home games (2022-2026)
    ├── code_descriptions.csv                  # Merged legacy + 2025+ TTC delay code descriptions (212 codes)
    ├── ttc_subway_delay_combined.csv.gz       # Full 2014-2026 archive (270,282 rows)
    ├── toronto_weather_hourly_2024_2026.csv   # 2024-2026 hourly weather archive
    └── toronto_downtown_games_2024_2026.csv   # 2024-2026 downtown games archive
```

## Quick Start in Colab

1. Click the **Open in Colab** badge above. Data loads directly from this repository. The notebook mounts your Google Drive to save trained models in `MyDrive/ttc_subway_delay_data`, so later runs can reload them instead of refitting.
2. Add your Prior Labs API key as a Colab Secret named `PRIOR_API_KEY` (or set the `PRIOR_API_KEY` environment variable).
3. Run all cells. Fitting the High-Effort model from scratch on 89k rows took about 25 minutes in the last run. The default CPU runtime is enough, since TabPFN fits on Prior Labs' servers.
