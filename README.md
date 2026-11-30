# TTC Subway Delay Prediction (2014-2026)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DSerp/ttc-subway-delay-prediction/blob/main/ttc_subway_delays.ipynb)

Predicting whether a logged Toronto TTC subway incident will exceed **10 minutes** (`Min Delay > 10`, ~3.7-4.5% positive rate) using **PriorLabs TabPFN** (`tabpfn-client`), strictly causal operational/carryover features, external context (Toronto weather, Ontario holidays, downtown sports schedules), and validation-calibrated tiered alerting.

## Key Results (Held-Out 2026 Test Set, 5,000 Incidents)

All models share the exact same leak-free chronological split (Train: `<= Oct 2025`, Validation: `Nov-Dec 2025`, Test: uniform 5,000-row 2026 sample; `Min Gap` excluded due to post-incident leakage):

| Model | ROC-AUC | PR-AUC (AP) | Log Loss | Val-Tuned F1 | Prec @0.50 (Alerts) |
|---|---:|---:|---:|---:|---:|
| 1. Baseline TabPFN (20k, 15 feats) | 0.8827 | 0.2903 | 0.1231 | 0.3116 | 0.5000 (42) |
| 2. High-Effort Full History (243k, 38 feats) | 0.8937 | 0.3066 | **0.1177** | 0.3384 | 0.6250 (16) |
| 3. Weather + Holidays Modern (48k, 62 feats) | 0.8845 | 0.2943 | 0.1227 | 0.3195 | 0.5938 (32) |
| 4. Downtown Sports Events Modern (48k, 47 feats) | 0.8865 | 0.2991 | 0.1223 | 0.2955 | 0.5652 (46) |
| 5. Events + Causal Carryover Modern (48k, 57 feats) | 0.8921 | 0.2969 | 0.1203 | 0.3384 | 0.5476 (42) |
| 6. Blend: 60% High-Effort + 40% Events | 0.8953 | 0.3088 | 0.1184 | 0.3239 | 0.6071 (28) |
| **7. Blend: 60% High-Effort + 40% Events+Carryover** | 0.8963 | **0.3096** | 0.1178 | **0.3517** | **0.6471 (17)** |
| 8. Blend: 50% High + 25% Events + 25% Carryover | **0.8964** | 0.3089 | 0.1182 | 0.3368 | 0.6400 (25) |
| 9. Blend: 50% High + 30% Events + 20% Weather | 0.8949 | 0.3086 | 0.1188 | 0.3214 | 0.6296 (27) |

- **What helped most:** Full 2014-2025 training history with delay code text descriptions and causal rolling load (`High-Effort`), plus blending with a modern-regime model enriched with strictly causal completed-delay carryover (`end_ts = start_ts + Min Delay < t`) for lines, stations, and repeat-fault trainsets.
- **What didn't beat High-Effort standalone:** Weather + Ontario holidays and downtown sports schedules alone trailed the full-history model due to the smaller 2024-2025 window, though blending them with `High-Effort` improves both ranking and alerting precision.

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

1. Click the **Open in Colab** badge above (no Google Drive mount required - data loads directly from this repository).
2. Add your PriorLabs API key as a Colab Secret named `PRIOR_API_KEY` (or set the `PRIOR_API_KEY` environment variable).
3. Run all cells. *(Note: the full `High-Effort` TabPFN Thinking Mode fit on 243k rows takes ~20-45 minutes when training from scratch.)*
