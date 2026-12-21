# Model monitor (2026-12-21)

## Probability accuracy (lower logloss is better)

| market     | window      |   bets graded |   logloss model |   logloss market (no-vig) |   logloss blend |
|:-----------|:------------|--------------:|----------------:|--------------------------:|----------------:|
| game lines | last 7 days |          4262 |          0.6485 |                    0.6668 |          0.6668 |
| game lines | season      |         26453 |          0.6885 |                    0.6661 |          0.6661 |
| props      | last 7 days |         58549 |          0.5266 |                    0.5211 |          0.5205 |
| props      | season      |        351401 |          0.5304 |                    0.5249 |          0.5242 |

## Best bets (EV ≥ 5%, odds ≤ 4) as listed in TODAY.md

CLV compares the price you'd have taken with the final no-vig market before tip. Consistently positive CLV is the best early sign of a real edge; ROI is noisy for months.

| market     | window      |   bets |   win % |   ROI % (1 unit each) |   avg CLV % |   beat closing % |
|:-----------|:------------|-------:|--------:|----------------------:|------------:|-----------------:|
| game lines | last 7 days |     16 |    50   |                  43.6 |         2.9 |             50   |
| props      | last 7 days |     62 |    33.9 |                  -0.7 |        -0.7 |             40.3 |
| game lines | season      |    108 |    28.7 |                 -33.3 |        -1.7 |             30.6 |
| props      | season      |    204 |    39.7 |                   2.3 |         2.5 |             52.5 |

Blend weights refit from logged results: props 0.226, game_logged 0.0

## Weekly retrain

Safety check (model trained on past seasons, tested on this season): games 377, minutes MAE 4.22, pts MAE 4.35, margin MAE 11.03
Retrained on all games through 2026-12-21 and saved.
