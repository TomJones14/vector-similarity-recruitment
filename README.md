# Vector Similarity Player Recruitment Model

Finding players who statistically resemble a club-chosen benchmark, and testing which similarity method best matches the judgement of professional recruitment staff.

This was my MSc project (Data Analytics in Football, Sports Data Campus, grade: 100%). I built it for a Championship club's 2026/27 recruitment window and validated it against blind rankings from the club's recruitment staff.

**Full write-up:** [report/player_similarity_report.pdf](report/player_similarity_report.pdf)

---

## The problem

Recruitment staff can't watch every player in every league. The club named a benchmark player for each position, describing the type of player they wanted. The task was to narrow thousands of players down to a short, credible list of statistically similar players, which scouts could then assess on video.

| Position | Benchmark |
|---|---|
| Centre back (CB) | Marc Guéhi |
| Full back (FB) | Achraf Hakimi |
| Defensive midfielder (6) | Carlos Baleba |
| Central / attacking midfielder (8/10) | Kevin De Bruyne |
| Wide player (WM) | Jérémy Doku |
| Centre forward (CF) | Erling Haaland |

## How it works

1. **Data:** Wyscout player-season data covering 26 competitions over six seasons.
2. **Cleaning:** seasons split across clubs are combined using minutes-weighted averages, and players are mapped to six positional profiles. Goalkeepers are excluded.
3. **Minutes threshold:** the minimum minutes needed scales with league strength (500 minutes in the Premier League, 900 in the Championship, and higher in weaker leagues).
4. **Recency weighting:** recent seasons count more (40%, 25%, 15%, 10%, 6%, 4%), so each player gets one weighted profile per position.
5. **Feature groups:** each position has role-specific metric groups, such as *Progressive Distribution* for a CB or *Box Involvement* for a WM. Features are z-scored within position.
6. **Benchmark weighting:** groups where the benchmark player stands out most get the most weight.
7. **Similarity scoring:** three methods score every player against the benchmark:
   - Euclidean distance: overall closeness in magnitude
   - Cosine similarity: the same statistical shape, whatever the volume
   - KNN with Manhattan distance: robust to one extreme metric
8. **Validation:** the top 20 players per position went to the club's recruitment staff with all model scores removed, and they ranked them blind. The Spearman rank correlation between each method and the staff rankings was then measured.
9. **Optimised blend:** a grid search finds, for each position, the weighting of the three methods that best matches the staff rankings.

## Results

| Position | Euclidean | Cosine | KNN | Best blend (Euc / Cos / KNN) | Spearman ρ |
|---|---|---|---|---|---|
| CB | -0.29 | -0.28 | -0.14 | 0.43 / 0 / 0.57 | -0.11 |
| FB | **0.28** | 0.10 | 0.08 | 0.98 / 0 / 0.02 | 0.29 |
| 6 | -0.10 | -0.07 | **0.24** | 0 / 0 / 1 | 0.24 |
| 8/10 | -0.26 | -0.19 | -0.34 | 0.07 / 0.90 / 0.03 | -0.14 |
| WM | 0.31 | **0.33** | -0.04 | 0.04 / 0.95 / 0.01 | **0.38** |
| CF | **0.32** | 0.19 | 0.16 | 0.57 / 0.20 / 0.23 | 0.36 |

**Key findings**

- **No single method won in every position.** Euclidean was best for full backs, KNN for the 6, and cosine for the wide player and 8/10. One fixed method would be the wrong choice for most roles.
- **Cosine similarity suits elite benchmarks.** For De Bruyne and Doku, cosine finds players with the same statistical shape without penalising them for lower overall output.
- **CB and 8/10 disagreed with the scouts.** The staff valued qualities that event data doesn't capture well, so the model is a first-stage screening tool to narrow the pool, not a replacement for scouting.

## Example outputs

Each radar chart compares the benchmark player with the two most similar players found by the model.

| | |
|---|---|
| ![CB](images/radar_CB.png) | ![FB](images/radar_FB.png) |
| ![6](images/radar_6.png) | ![8/10](images/radar_810.png) |
| ![WM](images/radar_WM.png) | ![CF](images/radar_CF.png) |

## Limitations

- The validation sample is small (20 players per position, one club), so the correlations are noisy.
- The results depend on the club's choice of benchmark and its recruitment preferences.
- Market value and contract filters were applied manually, outside the model.
- Event data misses off-ball and physical qualities. Adding tracking and physical data is the obvious next step.

## Repository structure

```
notebooks/player_similarity_pipeline.ipynb   Python pipeline: cleaning, weighting, similarity, validation
R/plot_radar_charts.Rmd                      Radar chart visualisations
report/player_similarity_report.pdf          Full write-up
images/                                      Radar charts used above
data/                                        Input data (not included, see data/README.md)
outputs/                                     Generated scores and shortlists (not committed)
```

## Running it

```bash
pip install -r requirements.txt
# add the input files described in data/README.md
jupyter notebook notebooks/player_similarity_pipeline.ipynb
```

The R radar charts need `tidyverse` and `fmsb`, and read the CSVs the notebook writes to `outputs/`.

## Data note

The raw data is licensed from Wyscout, and the blind rankings are confidential to the club, so neither is included. Final transfer recommendations are not published.
