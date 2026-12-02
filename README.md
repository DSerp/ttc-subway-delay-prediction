# TTC Subway Delay Prediction (2014-2026)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DSerp/ttc-subway-delay-prediction/blob/main/ttc_subway_delays.ipynb)

Predicts whether a logged TTC subway incident will cause a delay over 10 minutes (`Min Delay > 10`, about 4% of incidents) using TabPFN (`tabpfn-client`). Some experiments add Toronto weather, Ontario holidays and downtown sports schedules.

## Results (2026 test set, 5,000 incidents)

All models train to October 2025, validate on November-December 2025 and test on 5,000 random 2026 incidents. `Min Gap` is excluded since it's only known afterward.

| Model | ROC-AUC | PR-AUC (AP) | Log Loss | Val-Tuned F1 | Prec @0.50 (Alerts) |
|---|---:|---:|---:|---:|---:|
| 1. Baseline (20k, 9 feats) | 0.8828 | 0.2878 | 0.1232 | 0.3189 | 0.4894 (47) |
| 2. High-Effort (243k, 19 feats) | **0.9064** | **0.3244** | **0.1134** | **0.3673** | **0.6923 (13)** |
| 3. Weather+Holiday (48k, 29 feats) | 0.9022 | 0.3208 | 0.1175 | 0.3471 | 0.5833 (48) |
| 4. Downtown Events (48k, 23 feats) | 0.8937 | 0.3001 | 0.1184 | 0.3288 | 0.5946 (37) |
| 5. Events+Carryover (48k, 30 feats) | 0.8842 | 0.2883 | 0.1231 | 0.2936 | 0.5714 (42) |
| 6. Blend: 60% High-Effort + 40% Events | 0.9035 | 0.3196 | 0.1146 | 0.3644 | 0.6429 (14) |

- More history helped most: High-Effort (all 2014-2025 data) was best on every column.
- Weather+Holiday came close using only 2024-2025 data. Adding carryover to Events made it worse in this run.
- The blend didn't beat High-Effort, so the notebook's alert tiers use High-Effort (best validation PR-AUC). Its High Alert tier flags 1.2% of 2026 incidents, and 53% of those run over 10 minutes.
- With 186 long delays in the test set, PR-AUC gaps of about 0.01 could be noise.

## Repository Structure

```text
ttc-subway-delay-prediction/
├── README.md
├── ttc_subway_delays.ipynb                # Self-contained Colab notebook
└── data/
    ├── ttc_subway_delay_combined.csv.gz   # Combined 2014-2026 TTC subway delays (270,282 rows)
    ├── code_descriptions.csv              # Merged legacy + 2025+ TTC delay code descriptions (212 codes)
    ├── toronto_weather_hourly_2024_2026.csv   # Open-Meteo hourly Toronto weather
    └── toronto_downtown_games_2024_2026.csv   # Rogers Centre & Scotiabank Arena home games
```

## Quick Start in Colab

1. Click the **Open in Colab** badge above. Data loads directly from this repository. The notebook mounts your Google Drive to save trained models in `MyDrive/ttc_subway_delay_data`, so later runs can reload them instead of refitting.
2. Add your Prior Labs API key as a Colab Secret named `PRIOR_API_KEY` (or set the `PRIOR_API_KEY` environment variable).
3. Run all cells. Fitting the High-Effort model from scratch on 243k rows took about 30 minutes in the last run. The default CPU runtime is enough, since TabPFN fits on Prior Labs' servers.
