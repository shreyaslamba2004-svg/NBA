# Model monitor (2026-12-07)

## Probability accuracy (lower logloss is better)

| market     | window      |   bets graded |   logloss model |   logloss market (no-vig) |   logloss blend |
|:-----------|:------------|--------------:|----------------:|--------------------------:|----------------:|
| game lines | last 7 days |          3234 |          0.6763 |                    0.677  |          0.677  |
| game lines | season      |         19717 |          0.6937 |                    0.6627 |          0.6627 |
| props      | last 7 days |         42313 |          0.5346 |                    0.53   |          0.529  |
| props      | season      |        259281 |          0.531  |                    0.5251 |          0.5244 |

## Best bets (EV ≥ 5%, odds ≤ 4) as listed in TODAY.md

CLV compares the price you'd have taken with the final no-vig market before tip. Consistently positive CLV is the best early sign of a real edge; ROI is noisy for months.

| market     | window      |   bets |   win % |   ROI % (1 unit each) |   avg CLV % |   beat closing % |
|:-----------|:------------|-------:|--------:|----------------------:|------------:|-----------------:|
| game lines | last 7 days |     11 |    54.5 |                  16.1 |         0.5 |             45.5 |
| props      | last 7 days |     26 |    50   |                   6.1 |        -0.1 |             34.6 |
| game lines | season      |     90 |    24.4 |                 -47.7 |        -2.6 |             26.7 |
| props      | season      |    130 |    43.8 |                   7.2 |         4.1 |             59.2 |

Blend weights refit from logged results: props 0.224, game_logged 0.0

## Weekly retrain

Safety check (model trained on past seasons, tested on this season): games 288, minutes MAE 4.27, pts MAE 4.37, margin MAE 11.11
Retrained on all games through 2026-12-07 and saved.
