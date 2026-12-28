# Model monitor (2026-12-28)

## Probability accuracy (lower logloss is better)

| market     | window      |   bets graded |   logloss model |   logloss market (no-vig) |   logloss blend |
|:-----------|:------------|--------------:|----------------:|--------------------------:|----------------:|
| game lines | last 7 days |          4440 |          0.6605 |                    0.6669 |          0.6669 |
| game lines | season      |         30617 |          0.6855 |                    0.6671 |          0.6671 |
| props      | last 7 days |         57630 |          0.5287 |                    0.5242 |          0.523  |
| props      | season      |        404874 |          0.5299 |                    0.5248 |          0.5239 |

## Best bets (EV ≥ 5%, odds ≤ 4) as listed in TODAY.md

CLV compares the price you'd have taken with the final no-vig market before tip. Consistently positive CLV is the best early sign of a real edge; ROI is noisy for months.

| market     | window      |   bets |   win % |   ROI % (1 unit each) |   avg CLV % |   beat closing % |
|:-----------|:------------|-------:|--------:|----------------------:|------------:|-----------------:|
| game lines | last 7 days |     13 |    53.8 |                  51.7 |         3.8 |             61.5 |
| props      | last 7 days |     52 |    38.5 |                  -4.3 |         1.2 |             50   |
| game lines | season      |    120 |    31.7 |                 -23.6 |        -1.3 |             33.3 |
| props      | season      |    243 |    39.9 |                   1.5 |         2.2 |             52.3 |

Blend weights refit from logged results: props 0.256, game_logged 0.0

## Weekly retrain

Safety check (model trained on past seasons, tested on this season): games 430, minutes MAE 4.22, pts MAE 4.34, margin MAE 11.27
Retrained on all games through 2026-12-28 and saved.
