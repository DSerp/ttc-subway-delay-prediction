# TTC Subway Delay Prediction (2014-2026)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DSerp/ttc-subway-delay-prediction/blob/main/ttc_subway_delays.ipynb)

Predicts whether a logged TTC subway incident will cause a delay over 10 minutes (`Min Delay > 10`, about 4% of incidents) using TabPFN (`tabpfn-client`). Some experiments add Toronto weather, Ontario holidays and downtown sports schedules.

## Results (2026 test set, 5,000 incidents)

All models train to October 2025, validate on November-December 2025 and test on 5,000 random 2026 incidents. `Min Gap` is excluded since it's only known afterward.

| Model | ROC-AUC | PR-AUC (AP) | Log Loss | Val-Tuned F1 | Prec @0.50 (Alerts) |
|---|---:|---:|---:|---:|---:|
| 1. Baseline (20k, 15 feats) | 0.8827 | 0.2903 | 0.1231 | 0.3116 | 0.5000 (42) |
| 2. High-Effort (243k, 38 feats) | 0.8937 | 0.3066 | **0.1177** | **0.3384** | **0.6250 (16)** |
| 3. Weather+Holiday (48k, 62 feats) | 0.8845 | 0.2943 | 0.1227 | 0.3195 | 0.5938 (32) |
| 4. Downtown Events (48k, 47 feats) | 0.8865 | 0.2991 | 0.1223 | 0.2955 | 0.5652 (46) |
| 5. Events+Carryover (48k, 57 feats) | 0.8921 | 0.2969 | 0.1203 | **0.3384** | 0.5476 (42) |
| 6. Blend: 60% High-Effort + 40% Events | **0.8953** | **0.3088** | 0.1184 | 0.3239 | 0.6071 (28) |

- More history helped most: High-Effort (all 2014-2025 data) beat the baseline on every column in the table.
- Weather, holidays and events didn't beat High-Effort alone, likely because they only train on 2024-2025.
- Blending High-Effort with Events helped slightly, and the notebook uses the blend for its alert tiers. Earlier runs tried three other blends, all within 0.001 test PR-AUC of this one, so only the one with the best validation PR-AUC is kept.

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
2. Add your PriorLabs API key as a Colab Secret named `PRIOR_API_KEY` (or set the `PRIOR_API_KEY` environment variable).
3. Run all cells. Fitting the High-Effort model from scratch on 243k rows takes about 20-45 minutes.
