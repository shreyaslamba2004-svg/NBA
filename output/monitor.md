# Model monitor (2026-12-01)

## Probability accuracy (lower logloss is better)

| market     | window      |   bets graded |   logloss model |   logloss market (no-vig) |   logloss blend |
|:-----------|:------------|--------------:|----------------:|--------------------------:|----------------:|
| game lines | last 7 days |          3524 |          0.724  |                    0.6822 |          0.6822 |
| game lines | season      |         16599 |          0.6968 |                    0.6592 |          0.6592 |
| props      | last 7 days |         47908 |          0.5293 |                    0.5276 |          0.5262 |
| props      | season      |        218654 |          0.5303 |                    0.5244 |          0.5237 |

## Best bets (EV ≥ 5%, odds ≤ 4) as listed in TODAY.md

CLV compares the price you'd have taken with the final no-vig market before tip. Consistently positive CLV is the best early sign of a real edge; ROI is noisy for months.

| market     | window      |   bets |   win % |   ROI % (1 unit each) |   avg CLV % |   beat closing % |
|:-----------|:------------|-------:|--------:|----------------------:|------------:|-----------------:|
| game lines | last 7 days |      7 |    57.1 |                  11   |         4.7 |             71.4 |
| props      | last 7 days |     12 |    75   |                  61.7 |         3.1 |             75   |
| game lines | season      |     79 |    20.3 |                 -56.6 |        -3   |             24.1 |
| props      | season      |    104 |    42.3 |                   7.5 |         5.2 |             65.4 |

Blend weights refit from logged results: props 0.218, game_logged 0.0

## Weekly retrain

Safety check (model trained on past seasons, tested on this season): games 248, minutes MAE 4.29, pts MAE 4.36, margin MAE 11.40
Retrained on all games through 2026-12-01 and saved.
