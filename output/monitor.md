# Model monitor (2026-12-15)

## Probability accuracy (lower logloss is better)

| market     | window      |   bets graded |   logloss model |   logloss market (no-vig) |   logloss blend |
|:-----------|:------------|--------------:|----------------:|--------------------------:|----------------:|
| game lines | last 7 days |          2468 |          0.711  |                    0.6868 |          0.6868 |
| game lines | season      |         22303 |          0.6956 |                    0.6654 |          0.6655 |
| props      | last 7 days |         34164 |          0.531  |                    0.5289 |          0.5276 |
| props      | season      |        294356 |          0.5312 |                    0.5257 |          0.5249 |

## Best bets (EV ≥ 5%, odds ≤ 4) as listed in TODAY.md

CLV compares the price you'd have taken with the final no-vig market before tip. Consistently positive CLV is the best early sign of a real edge; ROI is noisy for months.

| market     | window      |   bets |   win % |   ROI % (1 unit each) |   avg CLV % |   beat closing % |
|:-----------|:------------|-------:|--------:|----------------------:|------------:|-----------------:|
| game lines | last 7 days |      3 |    33.3 |                 -34.3 |         5.8 |             66.7 |
| props      | last 7 days |     13 |    23.1 |                 -40   |         2.1 |             46.2 |
| game lines | season      |     93 |    24.7 |                 -47.3 |        -2.3 |             28   |
| props      | season      |    143 |    42   |                   2.9 |         3.9 |             58   |

Blend weights refit from logged results: props 0.236, game_logged 0.0

## Weekly retrain

Safety check (model trained on past seasons, tested on this season): games 322, minutes MAE 4.24, pts MAE 4.37, margin MAE 11.32
Retrained on all games through 2026-12-15 and saved.
