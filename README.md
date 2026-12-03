# TTC Subway Delay Prediction (2014-2026)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DSerp/ttc-subway-delay-prediction/blob/main/ttc_subway_delays.ipynb)

Predicts whether a logged TTC subway incident will cause a delay over 10 minutes (`Min Delay > 10`, about 4% of incidents) using TabPFN (`tabpfn-client`). Some experiments add Toronto weather, Ontario holidays and downtown sports schedules.

## Results (2026 test set, 5,000 incidents)

All models train to October 2025, validate on November-December 2025 and test on 5,000 random 2026 incidents. `Min Gap` is excluded since it's only known afterward.

| Model | ROC-AUC | PR-AUC (AP) | Log Loss | Val-Tuned F1 | Prec @0.50 (Alerts) |
|---|---:|---:|---:|---:|---:|
| 1. Baseline (20k, 13 feats) | 0.8860 | 0.2945 | 0.1217 | 0.3199 | 0.5250 (40) |
| 2. High-Effort (243k, 24 feats) | **0.9074** | **0.3405** | **0.1125** | **0.3793** | 0.6078 (51) |
| 3. Weather+Holiday (48k, 34 feats) | 0.8938 | 0.3043 | 0.1190 | 0.3039 | 0.5538 (65) |
| 4. Downtown Events (48k, 28 feats) | 0.8900 | 0.2964 | 0.1206 | 0.2852 | 0.5484 (62) |
| 5. Events+Carryover (48k, 35 feats) | 0.8886 | 0.2910 | 0.1225 | 0.2504 | **0.6207 (58)** |
| 6. Blend: 60% High-Effort + 40% Events | 0.9004 | 0.3285 | 0.1153 | 0.3721 | 0.6078 (51) |

- More history plus normalized categoricals helped most: High-Effort (all 2014–2025 data) was best on ROC-AUC, PR-AUC (0.341 vs. 0.324 previously), Log Loss, and Val-Tuned F1 (0.379).
- Normalizing `Station` (2,233 → 79 canonical stations, handling 2025–2026 renames like `TMU` → `DUNDAS` and `CEDARVALE` → `EGLINTON WEST`), `Line` (97 → 7), `Bound` (9 → 5), `Vehicle` (`fleet_type` + trainset carryover IDs), and `Code`/`code_description` cleaned up high-cardinality fragmentation. Replacing 79-level `Station` inside TabPFN with 14-zone `station_zone` (`<= 30` categories) plus physical line topology (`station_pos`, `stops_from_core`, `station_is_terminus`) ensures TabPFN treats station zones as true categoricals rather than ordinal numbers.
- Weather+Holiday was the best of the three 2024–2025 models (PR-AUC 0.304).
- The blend didn't beat High-Effort, so the notebook's alert tiers use High-Effort (best validation PR-AUC). Its High Alert tier flags 1.2% of 2026 incidents with a 56.7% hit rate (Watch + High Alert catch 47.3% of delays over 10 minutes).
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
