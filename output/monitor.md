# Model monitor (2026-12-14)

## Probability accuracy (lower logloss is better)

| market     | window      |   bets graded |   logloss model |   logloss market (no-vig) |   logloss blend |
|:-----------|:------------|--------------:|----------------:|--------------------------:|----------------:|
| game lines | last 7 days |          2748 |          0.7021 |                    0.6782 |          0.6782 |
| game lines | season      |         22303 |          0.6956 |                    0.6654 |          0.6655 |
| props      | last 7 days |         37478 |          0.532  |                    0.5303 |          0.5289 |
| props      | season      |        294356 |          0.5312 |                    0.5257 |          0.5249 |

## Best bets (EV ≥ 5%, odds ≤ 4) as listed in TODAY.md

CLV compares the price you'd have taken with the final no-vig market before tip. Consistently positive CLV is the best early sign of a real edge; ROI is noisy for months.

| market     | window      |   bets |   win % |   ROI % (1 unit each) |   avg CLV % |   beat closing % |
|:-----------|:------------|-------:|--------:|----------------------:|------------:|-----------------:|
| game lines | last 7 days |      6 |    50   |                  -9   |         3.7 |             66.7 |
| props      | last 7 days |     16 |    25   |                 -39.7 |         2   |             50   |
| game lines | season      |     93 |    24.7 |                 -47.3 |        -2.3 |             28   |
| props      | season      |    143 |    42   |                   2.9 |         3.9 |             58   |

Blend weights refit from logged results: props 0.236, game_logged 0.0

## Weekly retrain

Safety check (model trained on past seasons, tested on this season): games 322, minutes MAE 4.24, pts MAE 4.37, margin MAE 11.32
Retrained on all games through 2026-12-14 and saved.
