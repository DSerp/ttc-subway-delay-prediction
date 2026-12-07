# TTC Subway Delay Prediction (2022-2026)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DSerp/ttc-subway-delay-prediction/blob/main/ttc_subway_delays.ipynb)

Predicts whether a logged TTC subway incident will cause a delay over 10 minutes (`Min Delay > 10`, about 5.6% of post-COVID incidents across 2022–2026 on Lines 1, 2 and 4; 4.1% in 2026) using TabPFN (`tabpfn-client`). Experiments compare core features, normalized context and recent counts, hourly Toronto weather, Ontario holidays, downtown sports schedules, and recently ended delay carryover.

## Results (2026 test set, 5,000 incidents)

All models share one split on post-COVID data (`2022-01-01` onward, excluding closed Line 3 SRT): train on 2022–October 2025 (`88,631` rows; Baseline uses latest 20k), validate on November–December 2025 (`4,000` rows), and test on 5,000 random 2026 incidents. `Min Gap` is excluded since it's only known afterward.

| Model | ROC-AUC | PR-AUC (AP) | Log Loss | Val-Tuned F1 | Prec @0.50 (Alerts) |
|---|---:|---:|---:|---:|---:|
| 1. Baseline (20k, 13 feats) | 0.8854 | 0.3029 | 0.1306 | 0.3427 | **0.5909** (44) |
| 2. High-Effort (89k, 24 feats) | **0.8978** | 0.3264 | **0.1246** | **0.3879** | 0.5333 (45) |
| 3. Weather+Holiday (89k, 34 feats) | 0.8930 | 0.3130 | 0.1276 | 0.3421 | 0.5556 (45) |
| 4. Downtown Events (89k, 28 feats) | 0.8914 | 0.3066 | 0.1289 | 0.3427 | 0.5500 (40) |
| 5. Events+Carryover (89k, 35 feats) | 0.8966 | **0.3288** | 0.1256 | 0.3665 | **0.5909** (44) |
| 6. Blend: 60% High-Effort + 40% Events | 0.8951 | 0.3197 | 0.1262 | 0.3860 | 0.5455 (44) |

- With complete 2022–2026 weather and downtown game schedules across all `88,631` training rows, **Events+Carryover** achieved the highest 2026 test PR-AUC (`0.329`) and tied for highest precision at `0.50` (`59.1%` over 44 alerts).
- **High-Effort** led on ROC-AUC (`0.898`), Log Loss (`0.125`), Val-Tuned F1 (`0.388`), and validation PR-AUC, so it drives the alert tiers (`0.326` test PR-AUC).
- Normalizing `Station` into 74 canonical values (handling 2025–2026 renames like `TMU` → `DUNDAS` and `CEDARVALE` → `EGLINTON WEST`), `Line` (6), `Bound` (5), `Vehicle` (`fleet_type` + trainset carryover IDs), and `Code`/`code_description` eliminates high-cardinality fragmentation. Replacing 74-level `Station` inside TabPFN with 13-zone `station_zone` (`<= 30` categories) plus physical line topology (`station_pos`, `stops_from_core`, `station_is_terminus`) ensures TabPFN treats station zones as true categoricals rather than ordinal numbers.
- The notebook's High Alert tier flags `1.54%` of 2026 incidents with a `53.2%` hit rate (`41/77`, vs. `4.2%` base rate); Watch + High Alert together catch `45.7%` of delays over 10 minutes.
- With 210 long delays in the test set, PR-AUC gaps of about 0.01 could be noise.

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
3. Run all cells. Fitting the High-Effort model from scratch on 89k rows took about 30 minutes in the last run. The default CPU runtime is enough, since TabPFN fits on Prior Labs' servers.
