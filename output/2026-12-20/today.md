# NBA model · Sun 20 Dec 2026 (US date)

Updated **Mon 21 Dec, 09:43 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-20/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| SAS @ NOP | player points | Stephon Castle projected 21.6 pts vs DraftKings line 16.5 | minutes 34 vs 32 this season; scoring 0.63/min vs 0.56 this season, 0.55 last season; teammates out: Fox, Harris, Johnson (~73 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander AST over 7.5 (8+) | OKC @ ATL | draftkings | 3.86 | 3.62 | 2.58 | 38.7% | 24.2% | 27.6% | +6.7% | +49.5% | 0.6% |
| Bam Adebayo PTS over 19.5 (20+) | SAC @ MIA | draftkings | 2.10 | 1.98 | 1.94 | 51.4% | 50.3% | 50.5% | +6.2% | +8.0% | 1.4% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Aday Mara REB over 15.5 (16+) | OKC @ ATL | draftkings | 23.00 | 17.89 | 9.49 | 10.5% | 4.1% | 5.6% | +28.6% | +142.3% | 0.3% |
| Aday Mara REB over 13.5 (14+) | OKC @ ATL | draftkings | 11.40 | 9.02 | 4.89 | 20.5% | 8.2% | 11.1% | +26.5% | +133.3% | 0.6% |
| Victor Wembanyama AST over 5.5 (6+) | SAS @ NOP | draftkings | 11.00 | 9.33 | 5.58 | 17.9% | 8.5% | 10.7% | +17.9% | +97.2% | 0.4% |
| Corey Kispert REB over 7.5 (8+) | OKC @ ATL | draftkings | 15.60 | 13.25 | 7.94 | 12.6% | 6.0% | 7.5% | +17.7% | +96.4% | 0.3% |
| Shai Gilgeous-Alexander AST over 9.5 (10+) | OKC @ ATL | draftkings | 10.20 | 8.80 | 5.40 | 18.5% | 9.2% | 11.4% | +16.0% | +88.9% | 0.4% |
| Bam Adebayo PRA over 44.5 (45+) | SAC @ MIA | draftkings | 12.20 | 10.54 | 6.48 | 15.4% | 7.7% | 9.5% | +15.8% | +88.2% | 0.4% |
| Brayden Burries AST over 7.5 (8+) | GSW @ MIL | draftkings | 21.00 | 18.21 | 11.31 | 8.8% | 4.5% | 5.5% | +15.2% | +85.7% | 0.2% |
| Zuby Ejiofor REB over 9.5 (10+) | OKC @ ATL | draftkings | 20.80 | 18.12 | 11.28 | 8.9% | 4.5% | 5.5% | +14.9% | +84.4% | 0.2% |
| Shai Gilgeous-Alexander AST over 11.5 (12+) | OKC @ ATL | draftkings | 25.00 | 21.83 | 13.71 | 7.3% | 3.7% | 4.6% | +14.4% | +82.4% | 0.1% |
| Brayden Burries REB over 9.5 (10+) | GSW @ MIL | draftkings | 11.20 | 9.78 | 6.14 | 16.3% | 8.3% | 10.2% | +14.4% | +82.3% | 0.4% |
| Zuby Ejiofor REB over 7.5 (8+) | OKC @ ATL | draftkings | 8.30 | 7.28 | 4.59 | 21.8% | 11.3% | 13.7% | +14.1% | +80.8% | 0.5% |
| Brayden Burries AST over 5.5 (6+) | GSW @ MIL | draftkings | 6.77 | 5.96 | 3.78 | 26.4% | 13.8% | 16.8% | +13.6% | +79.0% | 0.6% |
| Bam Adebayo PRA over 49.5 (50+) | SAC @ MIA | draftkings | 22.00 | 19.49 | 12.51 | 8.0% | 4.2% | 5.1% | +12.9% | +75.9% | 0.1% |
| Zion Williamson PA over 39.5 (40+) | SAS @ NOP | draftkings | 16.20 | 14.35 | 9.22 | 10.8% | 5.8% | 7.0% | +12.9% | +75.7% | 0.2% |
| Bam Adebayo REB over 13.5 (14+) | SAC @ MIA | draftkings | 11.60 | 10.33 | 6.69 | 14.9% | 8.1% | 9.7% | +12.3% | +73.4% | 0.3% |
| Zion Williamson PRA over 44.5 (45+) | SAS @ NOP | draftkings | 12.00 | 10.71 | 6.97 | 14.3% | 7.8% | 9.3% | +12.0% | +72.2% | 0.3% |
| Jusuf Nurkic PRA over 34.5 (35+) | UTA @ CLE | draftkings | 13.40 | 12.00 | 7.86 | 12.7% | 7.0% | 8.3% | +11.6% | +70.5% | 0.2% |
| Jusuf Nurkic REB over 13.5 (14+) | UTA @ CLE | draftkings | 8.90 | 8.00 | 5.27 | 19.0% | 10.5% | 12.5% | +11.3% | +68.9% | 0.4% |
| Jusuf Nurkic REB over 15.5 (16+) | UTA @ CLE | draftkings | 17.00 | 15.31 | 10.15 | 9.9% | 5.5% | 6.5% | +10.9% | +67.5% | 0.2% |
| Jeremiah Fears PRA over 34.5 (35+) | SAS @ NOP | draftkings | 12.20 | 11.01 | 7.32 | 13.7% | 7.7% | 9.1% | +10.7% | +66.7% | 0.2% |
| Bam Adebayo PR over 44.5 (45+) | SAC @ MIA | draftkings | 19.80 | 17.89 | 11.89 | 8.4% | 4.7% | 5.6% | +10.7% | +66.5% | 0.1% |
| Bam Adebayo PA over 34.5 (35+) | SAC @ MIA | draftkings | 12.40 | 11.21 | 7.47 | 13.4% | 7.5% | 8.9% | +10.6% | +66.1% | 0.2% |
| Jaren Jackson Jr. PRA over 29.5 (30+) | UTA @ CLE | draftkings | 10.90 | 9.85 | 6.56 | 15.2% | 8.6% | 10.2% | +10.6% | +66.1% | 0.3% |
| Zion Williamson PTS over 39.5 (40+) | SAS @ NOP | draftkings | 29.00 | 26.25 | 17.55 | 5.7% | 3.2% | 3.8% | +10.4% | +65.2% | 0.1% |
| Jeremiah Fears PA over 29.5 (30+) | SAS @ NOP | draftkings | 13.20 | 11.98 | 8.02 | 12.5% | 7.1% | 8.3% | +10.2% | +64.6% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bam Adebayo REB over 10.5 (11+) | SAC @ MIA | draftkings | 3.78 | 3.57 | 2.60 | 38.5% | 24.7% | 28.0% | +5.8% | +45.6% | 0.5% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Aday Mara REB over 9.5 (10+) | OKC @ ATL | draftkings | 2.88 | 2.66 | 1.84 | 54.5% | 32.5% | 37.6% | +8.4% | +56.9% | 1.1% |
| Zuby Ejiofor REB over 5.5 (6+) | OKC @ ATL | draftkings | 3.25 | 3.07 | 2.23 | 44.8% | 28.8% | 32.5% | +5.7% | +45.5% | 0.6% |
| Victor Wembanyama AST over 3.5 (4+) | SAS @ NOP | draftkings | 2.97 | 2.81 | 2.05 | 48.8% | 31.5% | 35.6% | +5.6% | +45.0% | 0.7% |
| Aday Mara RA over 10.5 (11+) | OKC @ ATL | draftkings | 2.04 | 1.94 | 1.42 | 70.2% | 45.9% | 51.6% | +5.3% | +43.3% | 1.3% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| UTA @ CLE | Mon 21 Dec 10:00 | 115.5–122.9 | UTA 30% | 3.34 / 1.43 | CLE -7.5 | 238.5 | CLE -8.5 covers 47%; o236.5 54% |
| SAC @ MIA | Mon 21 Dec 10:00 | 109.1–123.5 | SAC 16% | 6.44 / 1.18 | MIA -14.5 | 232.5 | MIA -14.5 covers 50%; o232.5 50% |
| OKC @ ATL | Mon 21 Dec 11:00 | 113.3–109.8 | OKC 59% | 1.68 / 2.46 | ATL +3.5 | 223.5 | ATL +1.5 covers 44%; o229.5 37% |
| SAS @ NOP | Mon 21 Dec 11:00 | 118.5–108.9 | SAS 75% | 1.34 / 3.95 | NOP +9.5 | 227.5 | NOP +10.5 covers 52%; o225.5 54% |
| DET @ BOS | Mon 21 Dec 12:00 | 107.1–112.6 | DET 35% | 2.87 / 1.53 | BOS -5.5 | 219.5 | BOS -9.5 covers 39%; o214.5 61% |
| GSW @ MIL | Mon 21 Dec 12:00 | 117.1–112.6 | GSW 63% | 1.60 / 2.68 | MIL +4.5 | 229.5 | MIL +3.5 covers 46%; o232.5 43% |
| IND @ LAC | Mon 21 Dec 14:00 | 111.5–110.8 | IND 52% | 1.93 / 2.08 | LAC +1.5 | 222.5 | LAC +4.5 covers 60%; o225.5 43% |

### UTA @ CLE
Out: Nae'Qwan Tomlin (CLE), Josh Green (UTA), Darryn Peterson (UTA)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jarrett Allen PTS under 12.5 | UTA @ CLE | tab | 2.00 | 1.95 | 1.89 | 53.0% | 50.9% | 51.4% | +2.8% | +5.9% | 0.7% |
| Peyton Watson PTS over 9.5 (10+) | UTA @ CLE | pointsbetau | 1.95 | 1.91 | 1.64 | 60.9% | 49.8% | 52.4% | +2.3% | +18.8% | 0.6% |
| Evan Mobley PTS under 16.5 | UTA @ CLE | tab | 1.95 | 1.92 | 1.79 | 55.9% | 51.0% | 52.1% | +1.8% | +9.2% | 0.5% |
| Ace Bailey PTS under 12.5 | UTA @ CLE | pointsbetau | 2.05 | 2.03 | 1.94 | 51.6% | 48.5% | 49.2% | +0.9% | +5.7% | 0.2% |
| Jusuf Nurkic REB over 8.5 (9+) | UTA @ CLE | draftkings | 2.08 | 2.06 | 1.67 | 59.9% | 44.9% | 48.5% | +0.8% | +24.6% | 0.2% |

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 100% | 33.6<br><sub>36,32,38,28,27</sub> | 19.2<br><sub>26,12,25,17,9</sub> | 18.5 · 19.5<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>4,2,2,2,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 6.2<br><sub>13,8,8,2,5</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>4,0,3,4,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.2 | 2.9 | 28.9 |
| Lauri Markkanen | 100% | 30.3<br><sub>29,23,35,26,27</sub> | 18.3<br><sub>24,9,19,11,13</sub> | 18.5 · 18.5<br><sub>o 51% · u 49%</sub> | 5.8<br><sub>5,4,5,6,4</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>0,2,0,2,3</sub> |  | 2.5<br><sub>3,0,4,3,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.4 | 1.5 | 25.9 |
| Ace Bailey | 100% | 30.0<br><sub>36,18,33,30,30</sub> | 13.1<br><sub>14,8,17,14,18</sub> | 12.5 · 12.5<br><sub>o 46% · u 54%</sub> | 4.5<br><sub>2,3,3,1,3</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>1,0,2,1,5</sub> |  | 1.8<br><sub>2,0,3,1,3</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.7 | 1.4 | 19.6 |
| Jusuf Nurkic | 100% | 24.4<br><sub>22,25,21,22,26</sub> | 9.4<br><sub>8,15,2,6,9</sub> | 6.5 · 6.5<br><sub>o 51% · u 49%</sub> | 9.9<br><sub>11,11,9,5,12</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>6,6,6,2,8</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 0.5<br><sub>0,1,0,0,1</sub> |  | 1.1 | 0.5 | 2.0 | 24.6 |
| Jaren Jackson Jr. | 100% | 23.2<br><sub>-,-,17,16,17</sub> | 14.8<br><sub>-,-,13,12,17</sub> | 11.5 · 11.5<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>-,-,4,1,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>-,-,2,1,0</sub> |  | 1.1<br><sub>-,-,1,1,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.0 | 0.9 | 1.9 | 20.8 |
| Brice Sensabaugh | 99% | 22.5<br><sub>24,30,22,25,21</sub> | 12.3<br><sub>13,35,6,13,20</sub> | 11.5 · 10.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>3,9,6,13,1</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>3,0,0,0,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>3,6,1,1,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.7 | 0.2 | 1.5 | 17.5 |
| Jaxson Hayes | 98% | 19.4<br><sub>26,19,21,16,18</sub> | 7.4<br><sub>19,5,16,2,1</sub> | 7.5 · 6.5<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>2,9,3,2,5</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 1.2<br><sub>4,1,2,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.7 | 0.9 | 13.5 |
| Svi Mykhailiuk | 86% | 19.2<br><sub>-,18,25,21,18</sub> | 6.7<br><sub>-,9,6,3,6</sub> | 6.5 · 6.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>-,0,1,1,0</sub> |  | 1.5<br><sub>-,1,2,2,0</sub> |  | 1.1<br><sub>-,3,0,1,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.5 | 0.1 | 0.7 | 10.1 |
| Cam Thomas | 97% | 16.7<br><sub>18,9,12,16,23</sub> | 9.0<br><sub>8,7,10,7,19</sub> |  | 1.7<br><sub>4,1,2,2,4</sub> |  | 2.7<br><sub>3,1,2,7,5</sub> |  | 0.9<br><sub>0,1,2,0,3</sub> |  | 0.4 | 0.1 | 1.0 | 13.4 |
| Isaiah Collier | 63% | 15.0<br><sub>-,10,-,16,21</sub> | 6.1<br><sub>-,3,-,5,8</sub> |  | 1.9<br><sub>-,1,-,1,2</sub> |  | 3.7<br><sub>-,5,-,4,1</sub> |  | 0.3<br><sub>-,1,-,0,2</sub> |  | 0.6 | 0.1 | 1.3 | 11.7 |
| Josh Okogie | 99% | 12.3<br><sub>6,14,6,11,13</sub> | 3.5<br><sub>0,0,0,5,9</sub> |  | 1.7<br><sub>0,2,1,2,4</sub> |  | 0.8<br><sub>0,3,2,0,0</sub> |  | 0.3<br><sub>0,0,0,1,1</sub> |  | 0.7 | 0.2 | 0.5 | 6.0 |
| Kyle Filipowski | 63% | 9.2<br><sub>8,5,-,7,-</sub> | 4.5<br><sub>2,7,-,1,-</sub> |  | 2.9<br><sub>2,1,-,0,-</sub> |  | 1.0<br><sub>0,1,-,0,-</sub> |  | 0.3<br><sub>0,1,-,0,-</sub> |  | 0.3 | 0.2 | 0.6 | 8.4 |
| Mo Bamba | 52% | 9.1<br><sub>-,5,-,6,-</sub> | 2.9<br><sub>-,2,-,0,-</sub> |  | 2.9<br><sub>-,1,-,0,-</sub> |  | 0.4<br><sub>-,1,-,0,-</sub> |  | 0.1<br><sub>-,0,-,0,-</sub> |  | 0.2 | 0.5 | 0.4 | 6.1 |

</details>

<details><summary>CLE players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell | 100% | 34.2<br><sub>29,37,36,34,35</sub> | 27.7<br><sub>20,38,23,18,26</sub> | 25.5 · 25.5<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>5,4,6,3,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.4<br><sub>3,4,7,7,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 3.2<br><sub>2,6,2,3,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.6 | 0.4 | 2.5 | 37.5 |
| James Harden | 100% | 34.0<br><sub>26,37,36,33,36</sub> | 21.2<br><sub>20,16,24,26,13</sub> | 19.5 · 19.5<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>5,3,5,4,7</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 7.2<br><sub>4,9,9,7,7</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 3.0<br><sub>2,3,3,4,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.6 | 3.0 | 32.9 |
| Evan Mobley | 100% | 31.7<br><sub>25,36,35,35,29</sub> | 16.4<br><sub>2,25,12,24,12</sub> | 16.5 · 16.5<br><sub>o 47% · u 53%</sub> | 8.4<br><sub>6,10,8,12,6</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>1,4,4,2,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>0,1,2,3,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.9 | 1.4 | 1.6 | 28.5 |
| Jarrett Allen | 100% | 28.2<br><sub>24,24,32,28,28</sub> | 12.8<br><sub>7,4,15,14,12</sub> | 12.5 · 12.5<br><sub>o 49% · u 51%</sub> | 8.4<br><sub>4,3,12,7,7</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>1,0,2,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.3 | 1.2 | 23.2 |
| Sam Merrill | 100% | 27.1<br><sub>18,28,30,30,32</sub> | 10.1<br><sub>4,6,12,12,6</sub> | 9.5 · 9.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>1,4,2,3,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.4<br><sub>1,2,2,2,5</sub> |  | 1.9<br><sub>0,0,4,4,2</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.2 | 0.7 | 15.3 |
| Peyton Watson | 98% | 24.7<br><sub>22,31,21,18,30</sub> | 11.8<br><sub>2,7,10,7,17</sub> | 9.5 · 9.5<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>4,4,2,4,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>1,4,0,1,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.2<br><sub>0,0,0,1,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 1.1 | 1.2 | 17.5 |
| Meleek Thomas | 98% | 19.2<br><sub>-,21,17,18,23</sub> | 10.0<br><sub>-,6,13,8,16</sub> | 9.5 · 9.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>-,3,2,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>-,2,1,0,2</sub> |  | 1.5<br><sub>-,0,2,2,3</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.2 | 0.9 | 13.9 |
| Thomas Bryant | 66% | 13.5<br><sub>-,-,-,15,13</sub> | 6.6<br><sub>-,-,-,5,5</sub> |  | 3.9<br><sub>-,-,-,2,2</sub> |  | 0.7<br><sub>-,-,-,2,0</sub> |  | 0.7<br><sub>-,-,-,1,0</sub> |  | 0.4 | 0.4 | 0.5 | 11.2 |
| Jaylon Tyson | 67% | 12.4<br><sub>29,-,13,3,-</sub> | 4.9<br><sub>10,-,0,0,-</sub> |  | 2.0<br><sub>3,-,0,0,-</sub> |  | 1.1<br><sub>2,-,0,0,-</sub> |  | 0.6<br><sub>2,-,0,0,-</sub> |  | 0.4 | 0.2 | 0.6 | 8.1 |
| Craig Porter Jr. | 64% | 11.4<br><sub>-,-,-,17,14</sub> | 3.3<br><sub>-,-,-,11,2</sub> |  | 2.3<br><sub>-,-,-,3,2</sub> |  | 2.1<br><sub>-,-,-,3,2</sub> |  | 0.1<br><sub>-,-,-,1,0</sub> |  | 0.6 | 0.4 | 0.6 | 7.7 |
| Mario Hezonja | 52% | 7.9<br><sub>15,-,-,3,-</sub> | 3.7<br><sub>4,-,-,3,-</sub> |  | 2.3<br><sub>5,-,-,0,-</sub> |  | 0.7<br><sub>1,-,-,0,-</sub> |  | 0.3<br><sub>0,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 6.7 |
| Tyrese Proctor | 76% | 7.9<br><sub>27,6,5,3,-</sub> | 3.4<br><sub>6,0,0,0,-</sub> |  | 1.1<br><sub>4,0,1,2,-</sub> |  | 0.9<br><sub>1,0,0,0,-</sub> |  | 0.3<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.4 |
| Norchad Omier | 66% | 7.7<br><sub>17,15,15,3,-</sub> | 2.5<br><sub>8,2,4,2,-</sub> |  | 2.7<br><sub>9,5,5,0,-</sub> |  | 0.8<br><sub>1,2,0,1,-</sub> |  | 0.1<br><sub>1,0,0,0,-</sub> |  | 0.2 | 0.2 | 0.3 | 6.0 |

</details>


### SAC @ MIA
Out: Keshad Johnson (MIA), Andrew Wiggins (MIA), Jonathan Mogbo (SAC), Keegan Murray (SAC), Ben Simmons (SAC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bam Adebayo PTS over 19.5 (20+) | SAC @ MIA | draftkings | 2.10 | 1.98 | 1.94 | 51.4% | 50.3% | 50.5% | +6.2% | +8.0% | 1.4% |
| Precious Achiuwa PTS over 10.5 (11+) | SAC @ MIA | tab | 1.95 | 1.93 | 1.73 | 57.6% | 50.0% | 51.8% | +1.1% | +12.5% | 0.3% |
| Bam Adebayo REB over 8.5 (9+) | SAC @ MIA | draftkings | 2.05 | 2.04 | 1.68 | 59.7% | 45.8% | 49.1% | +0.6% | +22.3% | 0.1% |
| Davion Mitchell PTS over 14.5 (15+) | SAC @ MIA | draftkings | 2.15 | 2.14 | 2.19 | 45.6% | 47.1% | 46.8% | +0.5% | -1.9% | 0.1% |
| Klay Thompson PTS under 14.5 | SAC @ MIA | tab | 1.90 | 1.90 | 1.77 | 56.4% | 51.5% | 52.6% | +0.0% | +7.2% | 0.0% |

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 100% | 37.6<br><sub>37,41,38,34,37</sub> | 24.7<br><sub>22,29,36,10,20</sub> | 24.5 · 24.5<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>3,8,5,3,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 7.2<br><sub>5,7,5,7,11</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 3.0<br><sub>2,4,7,0,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.3 | 3.2 | 35.8 |
| De'Andre Hunter | 100% | 35.3<br><sub>37,37,34,33,36</sub> | 15.3<br><sub>26,25,14,14,12</sub> | 14.5 · 14.5<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>10,4,2,7,6</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>4,1,1,1,3</sub> |  | 2.1<br><sub>3,3,3,4,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.8 | 0.3 | 1.9 | 23.0 |
| Zach LaVine | 100% | 32.5<br><sub>-,-,32,29,27</sub> | 18.9<br><sub>-,-,20,14,24</sub> | 17.5 · 17.5<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>-,-,8,3,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>-,-,3,2,0</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>-,-,3,4,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.3 | 1.9 | 25.2 |
| Domantas Sabonis | 100% | 30.9<br><sub>30,29,19,21,37</sub> | 13.7<br><sub>8,5,6,12,22</sub> | 12.5 · 12.5<br><sub>o 49% · u 51%</sub> | 13.3<br><sub>13,13,7,10,19</sub> | 11.5<br><sub>o 54% · u 46%</sub> | 4.6<br><sub>4,1,1,2,3</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.4 | 2.7 | 31.6 |
| Precious Achiuwa | 100% | 28.9<br><sub>30,20,25,17,37</sub> | 12.3<br><sub>9,9,8,12,21</sub> | 10.5 · 10.5<br><sub>o 52% · u 48%</sub> | 8.1<br><sub>5,7,6,8,11</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>2,1,0,1,2</sub> |  | 0.4<br><sub>0,0,0,0,1</sub> |  | 1.0 | 0.8 | 1.4 | 22.1 |
| Maxime Raynaud | 98% | 18.2<br><sub>15,19,24,23,11</sub> | 7.8<br><sub>4,11,16,10,6</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>2,3,6,9,4</sub> |  | 1.2<br><sub>5,2,5,0,2</sub> |  | 0.3<br><sub>0,0,2,0,0</sub> |  | 0.4 | 0.3 | 1.1 | 14.4 |
| Leaky Black | 98% | 17.2<br><sub>16,15,19,3,20</sub> | 3.6<br><sub>4,2,1,0,8</sub> |  | 3.0<br><sub>1,2,4,1,4</sub> |  | 1.4<br><sub>0,0,4,1,1</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.5 | 0.5 | 8.0 |
| Emanuel Sharp | 99% | 15.5<br><sub>9,11,19,19,13</sub> | 4.7<br><sub>0,9,2,7,3</sub> |  | 1.4<br><sub>1,1,1,1,4</sub> |  | 0.8<br><sub>0,0,1,1,0</sub> |  | 0.6<br><sub>0,1,0,1,1</sub> |  | 0.6 | 0.2 | 0.6 | 6.9 |
| Malik Monk | 80% | 14.9<br><sub>-,12,8,19,11</sub> | 7.4<br><sub>-,4,0,12,7</sub> |  | 1.4<br><sub>-,1,0,2,2</sub> |  | 2.4<br><sub>-,1,0,2,3</sub> |  | 1.0<br><sub>-,0,0,1,1</sub> |  | 0.4 | 0.2 | 1.1 | 11.2 |
| Gabe Vincent | 93% | 13.5<br><sub>15,17,15,16,11</sub> | 4.5<br><sub>9,0,0,8,0</sub> |  | 1.1<br><sub>0,0,4,0,0</sub> |  | 1.3<br><sub>5,3,1,2,2</sub> |  | 0.6<br><sub>1,0,0,1,0</sub> |  | 0.5 | 0.1 | 0.6 | 6.9 |
| Dylan Cardwell | 67% | 9.9<br><sub>3,-,5,4,-</sub> | 2.5<br><sub>0,-,2,0,-</sub> |  | 3.7<br><sub>1,-,0,1,-</sub> |  | 0.5<br><sub>0,-,0,0,-</sub> |  | 0.0<br><sub>0,-,0,0,-</sub> |  | 0.3 | 0.7 | 0.5 | 6.7 |
| Daeqwon Plowden | 58% | 9.7<br><sub>13,-,2,7,-</sub> | 3.4<br><sub>3,-,5,3,-</sub> |  | 1.1<br><sub>1,-,1,0,-</sub> |  | 0.5<br><sub>0,-,0,1,-</sub> |  | 0.4<br><sub>1,-,0,1,-</sub> |  | 0.3 | 0.1 | 0.3 | 5.0 |

</details>

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Davion Mitchell | 100% | 35.2<br><sub>24,38,35,37,-</sub> | 14.6<br><sub>7,15,10,16,-</sub> | 13.5 · 13.5<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>3,1,4,6,-</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 9.0<br><sub>5,7,14,10,-</sub> | 7.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>1,1,2,1,-</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.3 | 2.4 | 26.6 |
| Bam Adebayo | 100% | 34.2<br><sub>23,31,35,38,36</sub> | 20.8<br><sub>20,11,30,30,18</sub> | 18.5 · 19.5<br><sub>o 51% · u 49%</sub> | 9.7<br><sub>11,14,7,5,10</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>6,2,1,1,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>3,0,2,2,2</sub> | 0.5<br><sub>o 68% · u 32%</sub> | 1.4 | 0.8 | 1.5 | 34.3 |
| Giannis Antetokounmpo | 100% | 32.4<br><sub>27,33,33,34,32</sub> | 27.4<br><sub>21,23,28,12,30</sub> | 28.5 · 28.5<br><sub>o 49% · u 51%</sub> | 12.3<br><sub>4,16,13,20,14</sub> | 12.5<br><sub>o 47% · u 53%</sub> | 5.7<br><sub>7,7,10,3,6</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 0.4<br><sub>0,1,0,0,0</sub> |  | 1.0 | 1.2 | 2.9 | 45.4 |
| Pelle Larsson | 100% | 27.7<br><sub>23,-,28,30,26</sub> | 11.2<br><sub>10,-,7,8,18</sub> | 10.5 · 10.5<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>1,-,2,4,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.2<br><sub>1,-,3,5,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0<br><sub>0,-,0,2,1</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 0.9 | 0.2 | 1.6 | 17.8 |
| Klay Thompson | 100% | 25.6<br><sub>23,22,28,22,27</sub> | 14.4<br><sub>12,15,14,11,14</sub> | 13.5 · 14.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>4,1,3,2,4</sub> |  | 2.0<br><sub>5,0,3,2,1</sub> |  | 2.9<br><sub>4,3,4,3,4</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 0.5 | 0.6 | 0.9 | 18.8 |
| Ryan Conwell | 98% | 21.8<br><sub>19,28,20,27,20</sub> | 9.2<br><sub>19,17,9,14,9</sub> | 8.5 · 8.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>0,4,0,0,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.5<br><sub>1,0,2,1,3</sub> |  | 1.6<br><sub>5,4,2,4,3</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.1 | 1.0 | 12.8 |
| Nikola Jovic | 88% | 17.2<br><sub>13,17,16,9,23</sub> | 6.7<br><sub>8,6,15,6,5</sub> |  | 3.1<br><sub>2,4,2,0,5</sub> |  | 2.3<br><sub>3,1,0,1,4</sub> |  | 0.9<br><sub>2,2,4,2,1</sub> |  | 0.5 | 0.4 | 0.8 | 12.1 |
| Bobby Portis | 99% | 16.6<br><sub>21,15,15,16,14</sub> | 7.2<br><sub>10,12,3,6,2</sub> | 7.5 · 7.5<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>5,7,4,4,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.0<br><sub>0,0,0,1,2</sub> |  | 1.0<br><sub>2,4,1,2,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.5 | 0.3 | 0.6 | 12.8 |
| Dru Smith | 72% | 14.5<br><sub>23,10,13,10,26</sub> | 4.0<br><sub>6,0,3,0,4</sub> |  | 2.1<br><sub>4,1,2,1,2</sub> |  | 2.2<br><sub>6,0,0,4,4</sub> |  | 0.3<br><sub>0,0,1,0,0</sub> |  | 1.1 | 0.3 | 0.7 | 8.4 |
| Myron Gardner | 67% | 14.0<br><sub>3,27,-,-,13</sub> | 4.4<br><sub>0,0,-,-,3</sub> |  | 3.1<br><sub>0,7,-,-,2</sub> |  | 1.1<br><sub>0,3,-,-,1</sub> |  | 0.5<br><sub>0,0,-,-,1</sub> |  | 0.5 | 0.4 | 0.6 | 8.6 |
| Tim Hardaway Jr. | 43% | 13.3<br><sub>-,-,-,-,19</sub> | 5.6<br><sub>-,-,-,-,14</sub> |  | 1.5<br><sub>-,-,-,-,5</sub> |  | 0.7<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> |  | 0.3 | 0.1 | 0.4 | 7.8 |
| Simone Fontecchio | 52% | 11.1<br><sub>8,-,-,-,2</sub> | 5.3<br><sub>6,-,-,-,0</sub> |  | 1.9<br><sub>0,-,-,-,0</sub> |  | 0.8<br><sub>1,-,-,-,0</sub> |  | 0.8<br><sub>2,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 8.2 |
| Nick Richards | 52% | 6.2<br><sub>7,-,-,-,1</sub> | 2.7<br><sub>8,-,-,-,0</sub> |  | 2.2<br><sub>3,-,-,-,0</sub> |  | 0.3<br><sub>1,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.1 | 0.3 | 0.4 | 5.2 |
| Tre Donaldson | 48% | 5.4<br><sub>-,-,-,-,2</sub> | 2.7<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.1 | 0.6 | 3.3 |

</details>


### OKC @ ATL
Out: Mouhamed Gueye (ATL), Jalen Johnson (ATL), CJ McCollum (ATL), Asa Newell (ATL), Aaron Wiggins (ATL), Alex Caruso (OKC), Chet Holmgren (OKC), Ajay Mitchell (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Jaylin Williams (OKC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander AST over 5.5 (6+) | OKC @ ATL | draftkings | 1.82 | 1.82 | 1.52 | 65.9% | 51.6% | 55.0% | +0.1% | +19.9% | 0.0% |
| Aday Mara PRA over 22.5 (23+) | OKC @ ATL | draftkings | 1.86 | 1.86 | 1.55 | 64.6% | 50.4% | 53.7% | +0.1% | +20.2% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 113.3–109.8 | OKC 59% | 1.68 / 2.46 | ATL +3.5 | 223.5 | ATL +1.5 covers 44%; o229.5 37% |
| Expected (weighted by chance each plays) | 113.3–109.9 | OKC 59% | 1.68 / 2.46 | ATL +3.5 | 223.5 | ATL +1.5 covers 44%; o229.5 37% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Rafael Castro (ATL) | Doubtful | 20% | 8.6 | 3.6 | 1.6 | 0.8 | 0.2 | 0.3 | 0.2 | 0.4 | 5.9 | small |

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 36.9<br><sub>38,33,36,30,35</sub> | 32.8<br><sub>23,25,32,27,20</sub> | 31.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>5,9,1,5,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 6.9<br><sub>13,2,4,5,4</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>1,3,0,2,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.4 | 0.8 | 3.2 | 44.2 |
| Jared McCain | 99% | 33.2<br><sub>33,34,30,29,31</sub> | 18.2<br><sub>21,20,17,16,23</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>3,1,2,1,1</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 2.2<br><sub>3,1,3,1,5</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 2.7<br><sub>4,2,4,2,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.2 | 1.6 | 23.4 |
| Isaiah Hartenstein | 67% | 30.3<br><sub>30,29,-,-,30</sub> | 9.9<br><sub>8,10,-,-,11</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 12.3<br><sub>13,12,-,-,5</sub> | 10.5<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>0,2,-,-,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 0.1<br><sub>0,0,-,-,1</sub> |  | 1.2 | 0.8 | 2.2 | 26.4 |
| Kenrich Williams | 99% | 30.3<br><sub>27,24,25,29,30</sub> | 11.8<br><sub>9,8,6,6,12</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 5.3<br><sub>6,5,6,3,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>1,1,2,3,3</sub> |  | 1.7<br><sub>3,2,1,0,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.3 | 1.2 | 19.5 |
| Aday Mara | 80% | 29.9<br><sub>26,25,33,31,26</sub> | 13.2<br><sub>14,10,17,21,6</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 10.3<br><sub>14,12,12,8,4</sub> | 7.5<br><sub>o 59% · u 41%</sub> | 2.9<br><sub>1,2,4,2,1</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.9 | 2.2 | 26.4 |
| Bennett Stirtz | 99% | 27.8<br><sub>10,23,24,24,26</sub> | 11.4<br><sub>12,20,11,6,7</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>1,3,3,3,3</sub> |  | 2.0<br><sub>0,1,1,4,0</sub> |  | 2.0<br><sub>4,3,3,2,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.2 | 0.9 | 16.1 |
| Nikola Topic | 88% | 20.1<br><sub>-,1,9,14,22</sub> | 7.3<br><sub>-,0,4,6,15</sub> |  | 2.3<br><sub>-,0,1,3,2</sub> |  | 3.2<br><sub>-,1,0,2,1</sub> |  | 0.5<br><sub>-,0,0,0,1</sub> |  | 0.7 | 0.1 | 1.8 | 12.8 |
| Nique Clifford | 88% | 17.8<br><sub>-,8,3,23,8</sub> | 5.7<br><sub>-,0,0,11,0</sub> |  | 2.9<br><sub>-,1,0,7,2</sub> |  | 1.2<br><sub>-,0,0,1,0</sub> |  | 0.5<br><sub>-,0,0,1,0</sub> |  | 0.7 | 0.2 | 0.8 | 9.8 |
| Micah Peavy | 98% | 17.4<br><sub>10,1,-,-,-</sub> | 4.6<br><sub>0,0,-,-,-</sub> |  | 3.4<br><sub>2,0,-,-,-</sub> |  | 0.7<br><sub>1,0,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.7 | 0.3 | 0.5 | 8.7 |
| Josh Dix | 63% | 16.2<br><sub>-,-,-,3,-</sub> | 4.5<br><sub>-,-,-,0,-</sub> |  | 1.9<br><sub>-,-,-,0,-</sub> |  | 1.1<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.2 | 0.4 | 7.4 |
| Brooks Barnhizer | 64% | 10.9<br><sub>-,1,-,3,1</sub> | 3.1<br><sub>-,0,-,0,0</sub> |  | 2.5<br><sub>-,1,-,1,0</sub> |  | 0.6<br><sub>-,0,-,0,0</sub> |  | 0.1<br><sub>-,0,-,0,0</sub> |  | 0.4 | 0.2 | 0.4 | 6.2 |

</details>

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nickeil Alexander-Walker | 99% | 35.3<br><sub>36,34,31,33,32</sub> | 24.0<br><sub>20,24,15,32,24</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>6,3,1,4,7</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>4,2,3,4,6</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>1,3,3,5,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.5 | 2.7 | 31.5 |
| Dyson Daniels | 99% | 35.2<br><sub>36,27,30,35,33</sub> | 12.6<br><sub>11,2,7,12,8</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 8.8<br><sub>10,4,15,11,9</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 6.2<br><sub>4,3,11,8,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 0.6<br><sub>0,0,0,0,0</sub> |  | 2.2 | 0.4 | 1.9 | 27.6 |
| Onyeka Okongwu | 99% | 33.3<br><sub>37,25,28,29,26</sub> | 16.4<br><sub>19,22,18,17,9</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 8.9<br><sub>14,5,5,8,8</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>8,3,2,2,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>5,2,4,3,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.9 | 1.0 | 1.8 | 28.5 |
| Kingston Flemings | 91% | 33.0<br><sub>25,39,34,35,33</sub> | 11.8<br><sub>5,16,18,19,12</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>0,4,2,6,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 6.0<br><sub>3,17,6,3,6</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 0.9<br><sub>1,0,0,2,2</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.9 | 0.3 | 2.8 | 21.8 |
| Luguentz Dort | 99% | 31.3<br><sub>-,-,29,33,30</sub> | 11.8<br><sub>-,-,5,11,6</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>-,-,3,5,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>-,-,1,4,0</sub> |  | 1.9<br><sub>-,-,1,0,2</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.3 | 1.3 | 17.4 |
| Corey Kispert | 96% | 29.0<br><sub>24,20,19,25,31</sub> | 15.8<br><sub>11,10,7,16,15</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>8,8,2,4,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>0,1,1,2,5</sub> |  | 2.7<br><sub>1,2,1,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.4 | 0.2 | 1.5 | 22.9 |
| Zuby Ejiofor | 97% | 22.9<br><sub>11,27,19,20,18</sub> | 8.5<br><sub>1,13,7,9,8</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>1,8,4,8,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>0,0,0,1,1</sub> |  | 0.9<br><sub>0,2,0,2,1</sub> |  | 0.4 | 0.4 | 1.1 | 15.6 |
| Jock Landale | 67% | 20.1<br><sub>-,23,11,19,22</sub> | 9.2<br><sub>-,19,7,4,9</sub> |  | 5.5<br><sub>-,8,3,5,5</sub> |  | 1.8<br><sub>-,2,0,1,4</sub> |  | 0.9<br><sub>-,5,1,0,0</sub> |  | 0.4 | 0.5 | 1.1 | 16.5 |
| RayJ Dennis | 52% | 12.3<br><sub>-,-,4,-,9</sub> | 5.2<br><sub>-,-,4,-,5</sub> |  | 1.9<br><sub>-,-,1,-,0</sub> |  | 2.0<br><sub>-,-,0,-,1</sub> |  | 0.6<br><sub>-,-,0,-,1</sub> |  | 0.4 | 0.2 | 0.9 | 9.1 |
| Jalen Wilson | 52% | 12.3<br><sub>-,-,3,-,6</sub> | 5.1<br><sub>-,-,0,-,3</sub> |  | 2.1<br><sub>-,-,0,-,1</sub> |  | 0.9<br><sub>-,-,0,-,0</sub> |  | 0.5<br><sub>-,-,0,-,1</sub> |  | 0.3 | 0.1 | 0.7 | 8.0 |
| Dorian Finney-Smith | 36% | 9.8<br><sub>-,-,4,-,-</sub> | 2.5<br><sub>-,-,0,-,-</sub> |  | 1.6<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 4.7 |

</details>


### SAS @ NOP
Out: Bennedict Mathurin (NOP), Karlo Matkovic (NOP), Jaron Pierre Jr. (NOP), Trendon Watford (NOP), De'Aaron Fox (SAS), Tobias Harris (SAS), Keldon Johnson (SAS)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle PA over 25.5 (26+) | SAS @ NOP | draftkings | 1.91 | 1.90 | 1.58 | 63.3% | 49.2% | 52.5% | +0.2% | +20.8% | 0.1% |

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle | 99% | 34.4<br><sub>36,40,36,28,36</sub> | 21.6<br><sub>15,17,23,21,15</sub> | 16.5 · –<br><sub>o 56% · u 44%</sub> | 5.6<br><sub>5,6,6,2,4</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 8.1<br><sub>5,6,14,8,10</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>3,1,3,0,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.2 | 0.5 | 3.4 | 35.3 |
| Victor Wembanyama | 99% | 33.9<br><sub>39,39,31,27,34</sub> | 33.6<br><sub>30,46,39,26,28</sub> | 30.5 · –<br><sub>o 51% · u 49%</sub> | 13.9<br><sub>14,15,12,16,13</sub> | 12.5<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>1,8,1,3,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.4<br><sub>2,2,2,2,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.3 | 4.1 | 2.7 | 51.2 |
| Devin Vassell | 99% | 33.4<br><sub>32,38,36,27,35</sub> | 13.8<br><sub>13,12,16,13,8</sub> | 11.5 · –<br><sub>o 54% · u 46%</sub> | 4.3<br><sub>6,5,2,2,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 3.3<br><sub>3,1,0,3,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 2.1<br><sub>3,2,2,2,0</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.3 | 0.6 | 1.1 | 21.4 |
| Julian Champagnie | 99% | 31.4<br><sub>30,30,32,31,31</sub> | 11.0<br><sub>5,2,6,6,14</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 5.8<br><sub>5,4,4,7,5</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>3,0,2,2,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>1,0,1,2,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.7 | 0.8 | 18.8 |
| Dylan Harper | 99% | 31.4<br><sub>32,-,-,32,32</sub> | 19.6<br><sub>11,-,-,17,25</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>4,-,-,4,3</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 4.9<br><sub>7,-,-,7,4</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.2<br><sub>0,-,-,1,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.3 | 2.2 | 29.7 |
| Carter Bryant | 99% | 23.4<br><sub>22,31,26,28,20</sub> | 6.8<br><sub>7,6,5,10,3</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>3,6,3,2,0</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>0,2,3,0,2</sub> |  | 1.0<br><sub>1,1,1,2,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.6 | 0.7 | 0.8 | 12.3 |
| Harrison Barnes | 71% | 15.0<br><sub>14,19,13,14,-</sub> | 4.8<br><sub>0,4,4,0,-</sub> |  | 1.8<br><sub>2,2,2,0,-</sub> |  | 1.0<br><sub>0,1,1,0,-</sub> |  | 0.6<br><sub>0,0,1,0,-</sub> |  | 0.4 | 0.2 | 0.5 | 7.7 |
| Luke Kornet | 99% | 14.6<br><sub>-,11,-,-,12</sub> | 3.6<br><sub>-,0,-,-,4</sub> |  | 4.2<br><sub>-,0,-,-,4</sub> |  | 1.2<br><sub>-,1,-,-,0</sub> |  | 0.0<br><sub>-,0,-,-,0</sub> |  | 0.3 | 0.7 | 0.4 | 9.0 |
| Jordan McLaughlin | 88% | 14.3<br><sub>6,15,15,17,12</sub> | 3.7<br><sub>0,1,5,4,0</sub> |  | 2.1<br><sub>1,2,1,6,2</sub> |  | 2.0<br><sub>0,3,4,2,0</sub> |  | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 7.8 |
| Tarris Reed Jr. | 86% | 10.1<br><sub>9,3,18,20,2</sub> | 2.8<br><sub>0,0,8,6,0</sub> |  | 3.9<br><sub>2,1,4,8,0</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.5 | 0.6 | 7.1 |
| Ja'Kobi Gillespie | 76% | 9.1<br><sub>-,24,11,11,3</sub> | 3.0<br><sub>-,17,0,3,0</sub> |  | 0.9<br><sub>-,1,1,0,0</sub> |  | 0.9<br><sub>-,2,2,0,0</sub> |  | 0.4<br><sub>-,5,0,1,0</sub> |  | 0.4 | 0.1 | 0.3 | 4.7 |
| David Jones Garcia | 52% | 7.1<br><sub>-,-,-,2,-</sub> | 2.6<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,1,-</sub> |  | 1.1<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.1 | 0.4 | 5.1 |

</details>

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson | 96% | 35.5<br><sub>39,35,34,36,36</sub> | 23.3<br><sub>31,23,24,28,20</sub> | 20.5 · –<br><sub>o 53% · u 47%</sub> | 6.3<br><sub>5,3,5,5,6</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>6,3,3,2,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 0.5<br><sub>1,0,2,0,0</sub> | 0.5<br><sub>o 35% · u 65%</sub> | 1.2 | 0.8 | 2.5 | 33.3 |
| Michael Porter Jr. | 98% | 35.2<br><sub>42,34,33,31,31</sub> | 18.2<br><sub>21,28,13,15,24</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 6.7<br><sub>13,7,2,5,6</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>2,1,1,1,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 2.8<br><sub>3,3,3,3,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.4 | 1.7 | 27.1 |
| Jeremiah Fears | 99% | 31.9<br><sub>24,23,30,29,34</sub> | 15.3<br><sub>4,12,14,12,8</sub> | 12.5 · –<br><sub>o 54% · u 46%</sub> | 4.7<br><sub>2,5,1,5,7</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.3<br><sub>2,4,5,5,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.2<br><sub>0,2,2,1,0</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 1.2 | 0.5 | 2.4 | 25.2 |
| Jalen Green | 99% | 30.5<br><sub>31,26,30,29,34</sub> | 15.3<br><sub>12,4,21,18,23</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>4,3,6,2,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 3.3<br><sub>4,2,4,6,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>2,0,0,3,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.3 | 1.9 | 22.9 |
| Saddiq Bey | 99% | 27.8<br><sub>32,16,23,24,23</sub> | 12.6<br><sub>11,7,5,15,16</sub> |  | 4.4<br><sub>5,3,3,5,3</sub> |  | 2.2<br><sub>2,2,1,1,2</sub> |  | 1.8<br><sub>3,1,1,2,2</sub> |  | 0.8 | 0.2 | 0.8 | 19.2 |
| Herbert Jones | 99% | 23.8<br><sub>29,24,18,29,22</sub> | 6.5<br><sub>3,8,0,9,3</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>3,3,1,3,0</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>1,1,1,0,0</sub> |  | 0.8<br><sub>1,1,0,1,1</sub> |  | 1.2 | 0.3 | 1.0 | 11.1 |
| Derik Queen | 99% | 21.6<br><sub>24,28,24,18,16</sub> | 10.6<br><sub>14,14,14,6,4</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 6.6<br><sub>5,10,7,5,5</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>1,5,3,1,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.8 | 1.8 | 19.5 |
| Yves Missi | 99% | 19.1<br><sub>20,19,17,20,19</sub> | 5.8<br><sub>7,8,6,4,9</sub> | 4.5 · –<br><sub>o 49% · u 51%</sub> | 6.3<br><sub>5,10,8,1,4</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>0,2,1,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.9 | 0.7 | 13.3 |
| Bryce McGowens | 84% | 14.0<br><sub>-,23,17,7,-</sub> | 5.0<br><sub>-,13,2,0,-</sub> |  | 1.6<br><sub>-,2,1,1,-</sub> |  | 1.0<br><sub>-,3,0,2,-</sub> |  | 0.5<br><sub>-,2,0,0,-</sub> |  | 0.5 | 0.1 | 0.4 | 7.6 |
| DeAndre Jordan | 38% | 12.5<br><sub>-,-,-,-,7</sub> | 3.2<br><sub>-,-,-,-,1</sub> |  | 4.5<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,1</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.4 | 0.6 | 8.5 |
| Terance Mann | 48% | 8.8<br><sub>-,-,-,-,6</sub> | 2.1<br><sub>-,-,-,-,0</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.9 |

</details>


### DET @ BOS
Out: Devin Carter (BOS), Cade Cunningham (DET), Jalen Duren (DET), Taurean Prince (DET)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 107.1–112.6 | DET 35% | 2.87 / 1.53 | BOS -5.5 | 219.5 | BOS -9.5 covers 39%; o214.5 61% |
| Expected (weighted by chance each plays) | 106.4–112.9 | DET 32% | 3.11 / 1.47 | BOS -6.5 | 219.5 | BOS -9.5 covers 41%; o214.5 60% |
| if Neemias Queta plays | 105.9–113.0 | DET 31% | 3.25 / 1.44 | BOS -7.5 | 218.5 | BOS -9.5 covers 43%; o214.5 59% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Paul Reed (DET) | Questionable | 55% | 18.9 | 8.9 | 5.3 | 1.4 | 0.2 | 0.9 | 0.7 | 1.1 | 15.6 | small |
| Javonte Green (DET) | Questionable | 55% | 12.2 | 4.6 | 2.0 | 0.3 | 0.5 | 0.6 | 0.2 | 0.3 | 7.0 | small |
| Amari Williams (BOS) | Questionable | 55% | 5.4 | 1.4 | 1.5 | 0.3 | 0.0 | 0.1 | 0.3 | 0.4 | 3.2 | small |
| Neemias Queta (BOS) | Questionable | 55% | 22.0 | 9.9 | 7.0 | 1.9 | 0.2 | 0.6 | 1.0 | 1.4 | 18.8 | full tables below |

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 33.8<br><sub>28,33,35,31,36</sub> | 16.1<br><sub>20,23,21,14,15</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>1,2,2,5,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 4.4<br><sub>6,4,3,5,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>4,5,5,2,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.2 | 2.1 | 24.0 |
| Ausar Thompson | 99% | 31.3<br><sub>29,30,32,28,31</sub> | 12.0<br><sub>12,9,12,12,18</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 8.5<br><sub>11,8,9,11,13</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 4.7<br><sub>7,2,6,5,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.5 | 1.1 | 2.0 | 25.2 |
| Duncan Robinson | 99% | 30.8<br><sub>30,32,32,30,29</sub> | 14.0<br><sub>15,18,10,17,11</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>2,3,3,3,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>2,2,2,4,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 2.5<br><sub>3,3,1,3,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.2 | 1.2 | 18.8 |
| Isaiah Joe | 98% | 30.1<br><sub>31,32,35,-,31</sub> | 14.6<br><sub>12,5,15,-,13</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>5,3,4,-,0</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>8,4,7,-,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>2,1,3,-,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.1 | 0.2 | 1.2 | 20.2 |
| Kevin Huerter | 99% | 28.6<br><sub>31,25,19,22,34</sub> | 11.6<br><sub>9,10,8,10,17</sub> |  | 3.5<br><sub>7,1,1,3,2</sub> |  | 2.9<br><sub>3,2,3,3,6</sub> |  | 1.5<br><sub>1,2,0,1,3</sub> |  | 0.9 | 0.5 | 1.5 | 18.0 |
| John Collins | 99% | 28.0<br><sub>24,33,18,30,30</sub> | 13.9<br><sub>18,19,8,15,13</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>4,9,1,5,13</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>1,2,2,2,3</sub> |  | 1.5<br><sub>4,2,0,3,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.7 | 0.7 | 1.7 | 21.2 |
| Ronald Holland II | 99% | 18.1<br><sub>19,19,16,21,16</sub> | 7.6<br><sub>8,5,9,11,11</sub> |  | 3.6<br><sub>1,5,3,3,2</sub> |  | 1.4<br><sub>2,2,0,2,3</sub> |  | 0.6<br><sub>0,0,0,1,1</sub> |  | 0.7 | 0.3 | 1.0 | 12.5 |
| Tolu Smith | 86% | 16.7<br><sub>24,21,25,16,18</sub> | 5.6<br><sub>11,6,4,0,9</sub> |  | 5.3<br><sub>10,8,9,6,5</sub> |  | 0.9<br><sub>0,4,3,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 0.8 | 11.8 |
| Ebuka Okorie | 80% | 13.1<br><sub>20,15,15,19,12</sub> | 5.9<br><sub>5,13,10,4,8</sub> |  | 1.0<br><sub>1,1,0,0,1</sub> |  | 1.1<br><sub>2,1,0,2,2</sub> |  | 0.4<br><sub>0,0,0,0,1</sub> |  | 0.5 | 0.1 | 0.7 | 8.0 |
| Elijah Harkless | 52% | 11.0<br><sub>-,-,-,2,-</sub> | 3.8<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,0,-</sub> |  | 2.2<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.1 | 0.8 | 7.3 |
| Chaz Lanier | 72% | 11.0<br><sub>4,-,10,23,3</sub> | 3.7<br><sub>0,-,5,14,3</sub> |  | 0.9<br><sub>1,-,0,1,0</sub> |  | 0.5<br><sub>0,-,0,3,0</sub> |  | 0.5<br><sub>0,-,1,4,1</sub> |  | 0.2 | 0.1 | 0.2 | 5.0 |

</details>

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 36.9<br><sub>41,38,-,40,30</sub> | 27.6<br><sub>14,36,-,36,35</sub> | 26.5 · –<br><sub>o 50% · u 50%</sub> | 9.0<br><sub>18,6,-,7,6</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 6.5<br><sub>7,11,-,6,11</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>0,5,-,4,7</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.6 | 3.4 | 43.2 |
| Derrick White | 97% | 32.8<br><sub>36,36,31,-,27</sub> | 15.2<br><sub>19,22,23,-,11</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>4,0,4,-,6</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>2,4,9,-,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>4,3,3,-,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.9 | 1.4 | 23.6 |
| Paul George | 76% | 31.4<br><sub>37,-,25,-,22</sub> | 18.1<br><sub>22,-,10,-,23</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>6,-,3,-,1</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>5,-,6,-,1</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>4,-,2,-,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.6 | 0.4 | 2.3 | 26.4 |
| Payton Pritchard | 84% | 30.5<br><sub>27,-,-,-,31</sub> | 14.8<br><sub>7,-,-,-,16</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>1,-,-,-,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>2,-,-,-,6</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>1,-,-,-,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.7 | 0.1 | 1.4 | 22.0 |
| Sam Hauser | 99% | 24.5<br><sub>13,30,22,34,24</sub> | 8.6<br><sub>2,16,14,13,14</sub> |  | 3.5<br><sub>3,3,1,4,3</sub> |  | 1.2<br><sub>0,3,4,1,1</sub> |  | 1.6<br><sub>0,4,4,3,3</sub> |  | 0.6 | 0.2 | 0.4 | 13.2 |
| Baylor Scheierman | 76% | 23.7<br><sub>28,30,26,30,-</sub> | 8.4<br><sub>14,12,25,14,-</sub> |  | 5.0<br><sub>10,5,14,7,-</sub> |  | 1.8<br><sub>2,3,5,2,-</sub> |  | 1.3<br><sub>4,4,5,2,-</sub> |  | 0.9 | 0.1 | 1.0 | 15.2 |
| Mitchell Robinson | 99% | 21.0<br><sub>26,28,-,20,18</sub> | 5.6<br><sub>6,7,-,9,4</sub> |  | 7.1<br><sub>6,7,-,5,7</sub> |  | 0.7<br><sub>0,0,-,2,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.8 | 1.1 | 0.8 | 13.4 |
| Hugo Gonzalez | 91% | 19.5<br><sub>-,17,28,11,29</sub> | 5.6<br><sub>-,3,6,0,15</sub> |  | 3.8<br><sub>-,6,8,2,3</sub> |  | 0.9<br><sub>-,0,2,0,2</sub> |  | 0.6<br><sub>-,0,0,0,2</sub> |  | 0.7 | 0.4 | 0.8 | 10.2 |
| Luka Garza | 67% | 16.1<br><sub>-,17,21,-,18</sub> | 7.0<br><sub>-,2,20,-,10</sub> |  | 3.3<br><sub>-,3,1,-,5</sub> |  | 1.3<br><sub>-,1,3,-,5</sub> |  | 0.7<br><sub>-,0,3,-,2</sub> |  | 0.4 | 0.5 | 0.7 | 11.6 |
| Jordan Walsh | 91% | 15.6<br><sub>9,13,18,25,17</sub> | 5.1<br><sub>3,5,11,12,8</sub> |  | 2.7<br><sub>0,3,5,4,1</sub> |  | 0.6<br><sub>1,1,0,0,1</sub> |  | 0.6<br><sub>1,1,3,2,2</sub> |  | 0.6 | 0.3 | 0.4 | 8.4 |
| Mike Conley | 58% | 13.6<br><sub>-,15,10,28,-</sub> | 4.3<br><sub>-,6,0,12,-</sub> |  | 1.5<br><sub>-,1,1,4,-</sub> |  | 2.3<br><sub>-,5,5,8,-</sub> |  | 0.6<br><sub>-,2,0,0,-</sub> |  | 0.7 | 0.1 | 0.6 | 8.1 |
| Ron Harper Jr. | 76% | 11.3<br><sub>-,13,20,17,12</sub> | 3.7<br><sub>-,6,6,5,6</sub> |  | 1.3<br><sub>-,1,2,1,1</sub> |  | 0.6<br><sub>-,0,1,2,0</sub> |  | 0.5<br><sub>-,2,2,1,2</sub> |  | 0.5 | 0.2 | 0.3 | 5.5 |
| Chris Cenac Jr. | 26% | 7.8<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.2 |

</details>

<details><summary>if Neemias Queta plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | 99% | 36.1<br><sub>41,38,-,40,30</sub> | 26.8<br><sub>14,36,-,36,35</sub> | 26.5 · –<br><sub>o 50% · u 50%</sub> | 8.7<br><sub>18,6,-,7,6</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 6.3<br><sub>7,11,-,6,11</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>0,5,-,4,7</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.6 | 3.2 | 41.9 |
| Derrick White (BOS) | 97% | 31.5<br><sub>36,36,31,-,27</sub> | 14.5<br><sub>19,22,23,-,11</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>4,0,4,-,6</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>2,4,9,-,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>4,3,3,-,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.8 | 1.4 | 22.7 |
| Paul George (BOS) | 76% | 29.7<br><sub>37,-,25,-,22</sub> | 16.8<br><sub>22,-,10,-,23</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>6,-,3,-,1</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>5,-,6,-,1</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>4,-,2,-,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.5 | 0.4 | 2.2 | 24.8 |
| Payton Pritchard (BOS) | 84% | 28.7<br><sub>27,-,-,-,31</sub> | 13.8<br><sub>7,-,-,-,16</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>1,-,-,-,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>2,-,-,-,6</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>1,-,-,-,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.7 | 0.1 | 1.3 | 20.9 |
| Sam Hauser (BOS) | 99% | 22.1<br><sub>13,30,22,34,24</sub> | 7.9<br><sub>2,16,14,13,14</sub> |  | 3.1<br><sub>3,3,1,4,3</sub> |  | 1.1<br><sub>0,3,4,1,1</sub> |  | 1.5<br><sub>0,4,4,3,3</sub> |  | 0.5 | 0.2 | 0.4 | 12.2 |
| Neemias Queta (BOS) | 100% | 22.0<br><sub>22,-,27,28,12</sub> | 9.9<br><sub>7,-,17,18,2</sub> | 8.5 · – | 7.0<br><sub>5,-,7,11,5</sub> | 6.5 | 1.9<br><sub>3,-,4,6,3</sub> |  | 0.2<br><sub>1,-,1,0,0</sub> | 0.5 | 0.6 | 1.0 | 1.4 | 18.8 |
| Baylor Scheierman (BOS) | 76% | 21.6<br><sub>28,30,26,30,-</sub> | 7.6<br><sub>14,12,25,14,-</sub> |  | 4.5<br><sub>10,5,14,7,-</sub> |  | 1.7<br><sub>2,3,5,2,-</sub> |  | 1.2<br><sub>4,4,5,2,-</sub> |  | 0.8 | 0.1 | 1.0 | 13.8 |
| Mitchell Robinson (BOS) | 99% | 18.4<br><sub>26,28,-,20,18</sub> | 4.9<br><sub>6,7,-,9,4</sub> |  | 6.2<br><sub>6,7,-,5,7</sub> |  | 0.6<br><sub>0,0,-,2,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.7 | 1.0 | 0.7 | 11.7 |
| Hugo Gonzalez (BOS) | 91% | 17.1<br><sub>-,17,28,11,29</sub> | 4.9<br><sub>-,3,6,0,15</sub> |  | 3.4<br><sub>-,6,8,2,3</sub> |  | 0.8<br><sub>-,0,2,0,2</sub> |  | 0.5<br><sub>-,0,0,0,2</sub> |  | 0.6 | 0.4 | 0.7 | 9.1 |
| Jordan Walsh (BOS) | 91% | 14.2<br><sub>9,13,18,25,17</sub> | 4.8<br><sub>3,5,11,12,8</sub> |  | 2.6<br><sub>0,3,5,4,1</sub> |  | 0.5<br><sub>1,1,0,0,1</sub> |  | 0.6<br><sub>1,1,3,2,2</sub> |  | 0.5 | 0.3 | 0.4 | 7.9 |
| Luka Garza (BOS) | 67% | 13.5<br><sub>-,17,21,-,18</sub> | 6.2<br><sub>-,2,20,-,10</sub> |  | 2.8<br><sub>-,3,1,-,5</sub> |  | 1.1<br><sub>-,1,3,-,5</sub> |  | 0.6<br><sub>-,0,3,-,2</sub> |  | 0.4 | 0.4 | 0.6 | 10.1 |
| Mike Conley (BOS) | 58% | 9.9<br><sub>-,15,10,28,-</sub> | 3.2<br><sub>-,6,0,12,-</sub> |  | 1.1<br><sub>-,1,1,4,-</sub> |  | 1.8<br><sub>-,5,5,8,-</sub> |  | 0.3<br><sub>-,2,0,0,-</sub> |  | 0.5 | 0.1 | 0.5 | 6.2 |
| Ron Harper Jr. (BOS) | 76% | 9.9<br><sub>-,13,20,17,12</sub> | 3.5<br><sub>-,6,6,5,6</sub> |  | 1.2<br><sub>-,1,2,1,1</sub> |  | 0.5<br><sub>-,0,1,2,0</sub> |  | 0.4<br><sub>-,2,2,1,2</sub> |  | 0.4 | 0.2 | 0.3 | 5.2 |
| Chris Cenac Jr. (BOS) | 26% | 6.6<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 4.5 |
| Daniss Jenkins (DET) | 99% | 33.8<br><sub>28,33,35,31,36</sub> | 16.0<br><sub>20,23,21,14,15</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>1,2,2,5,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 4.4<br><sub>6,4,3,5,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>4,5,5,2,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.2 | 2.1 | 23.9 |
| Ausar Thompson (DET) | 99% | 31.4<br><sub>29,30,32,28,31</sub> | 11.9<br><sub>12,9,12,12,18</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 8.5<br><sub>11,8,9,11,13</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 4.8<br><sub>7,2,6,5,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.5 | 1.0 | 2.0 | 25.2 |
| Duncan Robinson (DET) | 99% | 30.7<br><sub>30,32,32,30,29</sub> | 13.9<br><sub>15,18,10,17,11</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>2,3,3,3,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>2,2,2,4,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 2.5<br><sub>3,3,1,3,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.2 | 1.1 | 18.7 |
| Isaiah Joe (DET) | 98% | 30.2<br><sub>31,32,35,-,31</sub> | 14.6<br><sub>12,5,15,-,13</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>5,3,4,-,0</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>8,4,7,-,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>2,1,3,-,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.1 | 0.2 | 1.2 | 20.2 |
| Kevin Huerter (DET) | 99% | 28.6<br><sub>31,25,19,22,34</sub> | 11.5<br><sub>9,10,8,10,17</sub> |  | 3.5<br><sub>7,1,1,3,2</sub> |  | 2.9<br><sub>3,2,3,3,6</sub> |  | 1.5<br><sub>1,2,0,1,3</sub> |  | 0.9 | 0.5 | 1.5 | 17.9 |
| John Collins (DET) | 99% | 28.0<br><sub>24,33,18,30,30</sub> | 13.8<br><sub>18,19,8,15,13</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>4,9,1,5,13</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>1,2,2,2,3</sub> |  | 1.5<br><sub>4,2,0,3,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.7 | 0.7 | 1.7 | 21.1 |
| Ronald Holland II (DET) | 99% | 18.2<br><sub>19,19,16,21,16</sub> | 7.5<br><sub>8,5,9,11,11</sub> |  | 3.6<br><sub>1,5,3,3,2</sub> |  | 1.4<br><sub>2,2,0,2,3</sub> |  | 0.6<br><sub>0,0,0,1,1</sub> |  | 0.7 | 0.3 | 1.0 | 12.5 |
| Tolu Smith (DET) | 86% | 16.6<br><sub>24,21,25,16,18</sub> | 5.5<br><sub>11,6,4,0,9</sub> |  | 5.3<br><sub>10,8,9,6,5</sub> |  | 0.9<br><sub>0,4,3,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 0.8 | 11.7 |
| Ebuka Okorie (DET) | 80% | 13.2<br><sub>20,15,15,19,12</sub> | 5.9<br><sub>5,13,10,4,8</sub> |  | 1.0<br><sub>1,1,0,0,1</sub> |  | 1.1<br><sub>2,1,0,2,2</sub> |  | 0.4<br><sub>0,0,0,0,1</sub> |  | 0.5 | 0.1 | 0.8 | 8.1 |
| Elijah Harkless (DET) | 52% | 10.9<br><sub>-,-,-,2,-</sub> | 3.7<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,0,-</sub> |  | 2.2<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.1 | 0.8 | 7.3 |
| Chaz Lanier (DET) | 72% | 10.9<br><sub>4,-,10,23,3</sub> | 3.6<br><sub>0,-,5,14,3</sub> |  | 0.8<br><sub>1,-,0,1,0</sub> |  | 0.5<br><sub>0,-,0,3,0</sub> |  | 0.5<br><sub>0,-,1,4,1</sub> |  | 0.2 | 0.1 | 0.2 | 5.0 |

</details>


### GSW @ MIL
Out: Nate Ament (MIL), Jaime Jaquez Jr. (MIL), Kam Jones (MIL), Caris LeVert (MIL), Myles Turner (MIL), Jimmy Butler III (GSW), Draymond Green (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kyle Kuzma 3PM over 1.5 (2+) | GSW @ MIL | draftkings | 2.07 | 2.07 | 1.70 | 58.9% | 45.1% | 48.4% | +0.2% | +22.0% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.1–112.6 | GSW 63% | 1.60 / 2.68 | MIL +4.5 | 229.5 | MIL +3.5 covers 46%; o232.5 43% |
| Expected (weighted by chance each plays) | 119.1–113.5 | GSW 66% | 1.52 / 2.92 | MIL +5.5 | 232.5 | MIL +3.5 covers 43%; o232.5 49% |
| if De'Anthony Melton plays | 118.8–113.1 | GSW 66% | 1.52 / 2.92 | MIL +5.5 | 231.5 | MIL +3.5 covers 43%; o232.5 48% |
| if Stephen Curry plays | 119.6–113.4 | GSW 67% | 1.49 / 3.04 | MIL +6.5 | 232.5 | MIL +3.5 covers 42%; o232.5 51% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| De'Anthony Melton (GSW) | Questionable | 55% | 24.9 | 12.0 | 3.8 | 3.5 | 2.1 | 1.7 | 0.6 | 2.0 | 19.4 | full tables below |
| Stephen Curry (GSW) | Questionable | 55% | 31.9 | 28.5 | 4.0 | 5.3 | 4.8 | 1.0 | 0.4 | 2.6 | 37.8 | full tables below |

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 99% | 35.3<br><sub>33,37,30,31,37</sub> | 20.5<br><sub>23,24,4,26,14</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>7,6,6,4,6</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 5.3<br><sub>7,6,5,4,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>3,4,1,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.3 | 0.3 | 2.2 | 31.5 |
| Yaxel Lendeborg | 99% | 33.6<br><sub>33,36,33,29,29</sub> | 20.5<br><sub>25,27,12,15,6</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 7.5<br><sub>9,7,8,5,2</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 5.5<br><sub>8,9,3,4,6</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>0,3,2,1,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.8 | 3.3 | 33.4 |
| Gui Santos | 92% | 27.3<br><sub>24,25,22,25,27</sub> | 13.0<br><sub>16,6,6,16,12</sub> |  | 5.0<br><sub>1,1,2,2,4</sub> |  | 3.4<br><sub>6,4,3,2,2</sub> |  | 1.4<br><sub>4,0,0,2,0</sub> |  | 1.0 | 0.4 | 1.7 | 21.3 |
| Gary Payton II | 98% | 23.7<br><sub>14,10,14,17,24</sub> | 9.8<br><sub>0,0,4,4,18</sub> |  | 4.0<br><sub>3,4,1,4,3</sub> |  | 2.2<br><sub>1,2,3,1,3</sub> |  | 0.8<br><sub>0,0,0,0,2</sub> |  | 1.3 | 0.4 | 1.0 | 16.1 |
| Charles Bassey | 99% | 22.9<br><sub>21,24,15,19,24</sub> | 11.2<br><sub>14,12,5,4,8</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 8.3<br><sub>9,7,2,6,4</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 1.5<br><sub>0,3,1,2,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.1 | 1.4 | 21.1 |
| Will Richard | 72% | 22.3<br><sub>18,-,-,21,13</sub> | 6.9<br><sub>2,-,-,6,12</sub> |  | 2.8<br><sub>4,-,-,3,1</sub> |  | 1.6<br><sub>0,-,-,0,1</sub> |  | 0.9<br><sub>0,-,-,0,4</sub> |  | 1.1 | 0.2 | 0.7 | 11.4 |
| Brandon Williams | 98% | 22.2<br><sub>18,13,15,17,18</sub> | 15.3<br><sub>12,2,22,11,12</sub> |  | 2.8<br><sub>3,0,1,3,0</sub> |  | 3.5<br><sub>2,0,0,1,2</sub> |  | 0.9<br><sub>1,0,3,1,0</sub> |  | 0.8 | 0.4 | 1.6 | 21.6 |
| Georges Niang | 99% | 21.6<br><sub>24,18,16,14,14</sub> | 9.1<br><sub>9,6,7,2,2</sub> |  | 3.1<br><sub>3,2,1,3,1</sub> |  | 1.6<br><sub>4,0,2,0,3</sub> |  | 1.4<br><sub>1,2,1,0,0</sub> |  | 0.5 | 0.2 | 1.0 | 13.8 |
| Al Horford | 99% | 19.9<br><sub>22,21,5,15,22</sub> | 6.6<br><sub>12,5,0,5,9</sub> |  | 4.5<br><sub>4,4,0,0,6</sub> |  | 2.5<br><sub>4,2,0,1,4</sub> |  | 1.0<br><sub>4,1,0,1,3</sub> |  | 0.5 | 0.8 | 0.6 | 13.6 |
| LJ Cryer | 52% | 15.9<br><sub>3,-,-,15,-</sub> | 7.7<br><sub>6,-,-,10,-</sub> |  | 1.4<br><sub>0,-,-,4,-</sub> |  | 1.6<br><sub>0,-,-,0,-</sub> |  | 1.3<br><sub>2,-,-,2,-</sub> |  | 0.5 | 0.1 | 0.7 | 10.6 |
| Graham Ike | 67% | 12.4<br><sub>-,2,-,6,-</sub> | 5.0<br><sub>-,0,-,1,-</sub> |  | 2.8<br><sub>-,0,-,1,-</sub> |  | 1.4<br><sub>-,0,-,2,-</sub> |  | 0.3<br><sub>-,0,-,0,-</sub> |  | 0.4 | 0.6 | 0.6 | 9.3 |
| Malevy Leons | 48% | 11.3<br><sub>3,-,-,7,-</sub> | 3.4<br><sub>0,-,-,6,-</sub> |  | 2.2<br><sub>2,-,-,0,-</sub> |  | 0.8<br><sub>2,-,-,1,-</sub> |  | 0.1<br><sub>0,-,-,1,-</sub> |  | 0.5 | 0.4 | 0.5 | 6.3 |

</details>

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro | 76% | 33.0<br><sub>38,32,27,28,-</sub> | 20.1<br><sub>25,17,8,15,-</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>5,1,2,2,-</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 5.1<br><sub>7,4,5,1,-</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>5,3,2,3,-</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.3 | 2.9 | 29.4 |
| Kyle Kuzma | 99% | 30.8<br><sub>26,-,-,-,34</sub> | 16.2<br><sub>10,-,-,-,17</sub> | 12.5 · –<br><sub>o 55% · u 45%</sub> | 5.2<br><sub>2,-,-,-,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 3.2<br><sub>2,-,-,-,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>1,-,-,-,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.5 | 2.0 | 24.5 |
| Kel'el Ware | 99% | 30.7<br><sub>28,27,32,28,36</sub> | 14.6<br><sub>9,13,12,7,27</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 10.0<br><sub>10,9,8,9,8</sub> | 9.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>1,0,3,3,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.2<br><sub>3,1,2,0,1</sub> |  | 1.0 | 1.2 | 1.7 | 26.4 |
| Brayden Burries | 99% | 30.5<br><sub>26,25,25,27,38</sub> | 15.2<br><sub>13,14,21,18,16</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 6.6<br><sub>8,1,6,3,8</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>2,4,4,6,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>1,2,3,1,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.2 | 1.8 | 26.0 |
| Ryan Rollins | 99% | 30.2<br><sub>17,20,32,23,33</sub> | 15.6<br><sub>4,5,24,16,19</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>1,2,3,3,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 5.2<br><sub>2,2,4,4,7</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>0,1,1,1,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.4 | 0.4 | 2.9 | 25.3 |
| Pete Nance | 98% | 23.5<br><sub>22,29,26,30,16</sub> | 7.0<br><sub>10,12,3,7,2</sub> |  | 3.6<br><sub>3,3,1,5,2</sub> |  | 1.8<br><sub>1,3,2,0,1</sub> |  | 1.1<br><sub>2,4,1,2,0</sub> |  | 0.6 | 0.4 | 0.8 | 12.5 |
| Ousmane Dieng | 91% | 20.9<br><sub>11,17,16,27,18</sub> | 7.8<br><sub>4,2,4,12,2</sub> | 8.5 · –<br><sub>o 44% · u 56%</sub> | 3.3<br><sub>1,1,2,5,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>1,5,4,4,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.0<br><sub>1,0,0,2,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.6 | 0.3 | 1.4 | 14.5 |
| AJ Green | 96% | 19.8<br><sub>15,15,22,16,21</sub> | 7.6<br><sub>5,6,10,8,6</sub> |  | 2.0<br><sub>1,1,2,5,1</sub> |  | 1.5<br><sub>1,2,1,1,3</sub> |  | 1.5<br><sub>1,2,2,2,2</sub> |  | 0.4 | 0.1 | 0.7 | 11.1 |
| Gary Trent Jr. | 52% | 18.5<br><sub>-,-,-,12,25</sub> | 8.1<br><sub>-,-,-,12,16</sub> |  | 1.3<br><sub>-,-,-,0,1</sub> |  | 1.0<br><sub>-,-,-,2,2</sub> |  | 1.4<br><sub>-,-,-,3,3</sub> |  | 0.7 | 0.1 | 0.7 | 10.4 |
| Kasparas Jakucionis | 80% | 16.7<br><sub>-,-,-,-,19</sub> | 7.4<br><sub>-,-,-,-,8</sub> |  | 2.4<br><sub>-,-,-,-,3</sub> |  | 3.0<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.1 | 1.3 | 12.8 |
| Jericho Sims | 52% | 14.1<br><sub>-,12,3,21,-</sub> | 3.1<br><sub>-,2,0,4,-</sub> |  | 3.7<br><sub>-,6,0,7,-</sub> |  | 1.2<br><sub>-,1,0,3,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.2 | 0.8 | 7.9 |
| Cormac Ryan | 58% | 11.5<br><sub>-,5,-,7,-</sub> | 5.5<br><sub>-,6,-,7,-</sub> |  | 1.4<br><sub>-,2,-,0,-</sub> |  | 0.9<br><sub>-,1,-,0,-</sub> |  | 0.7<br><sub>-,2,-,2,-</sub> |  | 0.5 | 0.1 | 0.8 | 7.8 |

</details>

<details><summary>if De'Anthony Melton plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 99% | 34.9<br><sub>33,37,30,31,37</sub> | 19.4<br><sub>23,24,4,26,14</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 5.5<br><sub>7,6,6,4,6</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 4.8<br><sub>7,6,5,4,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>3,4,1,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.3 | 2.0 | 29.8 |
| Yaxel Lendeborg (GSW) | 99% | 32.9<br><sub>33,36,33,29,29</sub> | 19.8<br><sub>25,27,12,15,6</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 7.3<br><sub>9,7,8,5,2</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 5.2<br><sub>8,9,3,4,6</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.7<br><sub>0,3,2,1,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.7 | 3.1 | 32.3 |
| Gui Santos (GSW) | 92% | 25.4<br><sub>24,25,22,25,27</sub> | 11.9<br><sub>16,6,6,16,12</sub> |  | 4.6<br><sub>1,1,2,2,4</sub> |  | 3.1<br><sub>6,4,3,2,2</sub> |  | 1.2<br><sub>4,0,0,2,0</sub> |  | 0.9 | 0.4 | 1.5 | 19.5 |
| De'Anthony Melton (GSW) | 100% | 24.9<br><sub>-,24,25,-,-</sub> | 12.0<br><sub>-,10,19,-,-</sub> | 9.5 · – | 3.8<br><sub>-,3,2,-,-</sub> | 3.5 | 3.5<br><sub>-,3,2,-,-</sub> |  | 2.1<br><sub>-,2,5,-,-</sub> | 1.5 | 1.7 | 0.6 | 2.0 | 19.4 |
| Charles Bassey (GSW) | 99% | 21.1<br><sub>21,24,15,19,24</sub> | 10.3<br><sub>14,12,5,4,8</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 7.7<br><sub>9,7,2,6,4</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>0,3,1,2,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.0 | 1.3 | 19.4 |
| Gary Payton II (GSW) | 98% | 20.6<br><sub>14,10,14,17,24</sub> | 8.3<br><sub>0,0,4,4,18</sub> |  | 3.6<br><sub>3,4,1,4,3</sub> |  | 1.9<br><sub>1,2,3,1,3</sub> |  | 0.7<br><sub>0,0,0,0,2</sub> |  | 1.1 | 0.4 | 0.9 | 13.8 |
| Will Richard (GSW) | 72% | 19.5<br><sub>18,-,-,21,13</sub> | 6.1<br><sub>2,-,-,6,12</sub> |  | 2.5<br><sub>4,-,-,3,1</sub> |  | 1.4<br><sub>0,-,-,0,1</sub> |  | 0.8<br><sub>0,-,-,0,4</sub> |  | 1.0 | 0.2 | 0.6 | 10.0 |
| Brandon Williams (GSW) | 98% | 19.0<br><sub>18,13,15,17,18</sub> | 12.7<br><sub>12,2,22,11,12</sub> |  | 2.3<br><sub>3,0,1,3,0</sub> |  | 3.0<br><sub>2,0,0,1,2</sub> |  | 0.8<br><sub>1,0,3,1,0</sub> |  | 0.7 | 0.4 | 1.5 | 17.9 |
| Georges Niang (GSW) | 99% | 18.8<br><sub>24,18,16,14,14</sub> | 7.8<br><sub>9,6,7,2,2</sub> |  | 2.7<br><sub>3,2,1,3,1</sub> |  | 1.4<br><sub>4,0,2,0,3</sub> |  | 1.2<br><sub>1,2,1,0,0</sub> |  | 0.4 | 0.2 | 0.9 | 12.0 |
| Al Horford (GSW) | 99% | 17.7<br><sub>22,21,5,15,22</sub> | 5.9<br><sub>12,5,0,5,9</sub> |  | 4.1<br><sub>4,4,0,0,6</sub> |  | 2.2<br><sub>4,2,0,1,4</sub> |  | 0.8<br><sub>4,1,0,1,3</sub> |  | 0.4 | 0.8 | 0.5 | 12.2 |
| LJ Cryer (GSW) | 52% | 12.8<br><sub>3,-,-,15,-</sub> | 6.7<br><sub>6,-,-,10,-</sub> |  | 1.1<br><sub>0,-,-,4,-</sub> |  | 1.4<br><sub>0,-,-,0,-</sub> |  | 1.1<br><sub>2,-,-,2,-</sub> |  | 0.4 | 0.1 | 0.5 | 9.2 |
| Graham Ike (GSW) | 67% | 9.5<br><sub>-,2,-,6,-</sub> | 4.0<br><sub>-,0,-,1,-</sub> |  | 2.2<br><sub>-,0,-,1,-</sub> |  | 1.1<br><sub>-,0,-,2,-</sub> |  | 0.2<br><sub>-,0,-,0,-</sub> |  | 0.3 | 0.4 | 0.5 | 7.3 |
| Malevy Leons (GSW) | 48% | 8.3<br><sub>3,-,-,7,-</sub> | 2.6<br><sub>0,-,-,6,-</sub> |  | 1.6<br><sub>2,-,-,0,-</sub> |  | 0.6<br><sub>2,-,-,1,-</sub> |  | 0.1<br><sub>0,-,-,1,-</sub> |  | 0.4 | 0.3 | 0.4 | 4.8 |
| Tyler Herro (MIL) | 76% | 33.0<br><sub>38,32,27,28,-</sub> | 20.1<br><sub>25,17,8,15,-</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>5,1,2,2,-</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 5.0<br><sub>7,4,5,1,-</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>5,3,2,3,-</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.3 | 2.9 | 29.3 |
| Kyle Kuzma (MIL) | 99% | 30.8<br><sub>26,-,-,-,34</sub> | 16.3<br><sub>10,-,-,-,17</sub> | 12.5 · –<br><sub>o 55% · u 45%</sub> | 5.2<br><sub>2,-,-,-,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>2,-,-,-,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>1,-,-,-,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.5 | 2.0 | 24.6 |
| Kel'el Ware (MIL) | 99% | 30.7<br><sub>28,27,32,28,36</sub> | 14.4<br><sub>9,13,12,7,27</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 10.0<br><sub>10,9,8,9,8</sub> | 9.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>1,0,3,3,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.2<br><sub>3,1,2,0,1</sub> |  | 1.0 | 1.2 | 1.7 | 26.3 |
| Brayden Burries (MIL) | 99% | 30.6<br><sub>26,25,25,27,38</sub> | 15.2<br><sub>13,14,21,18,16</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 6.7<br><sub>8,1,6,3,8</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>2,4,4,6,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>1,2,3,1,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.2 | 1.8 | 26.1 |
| Ryan Rollins (MIL) | 99% | 30.1<br><sub>17,20,32,23,33</sub> | 15.7<br><sub>4,5,24,16,19</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>1,2,3,3,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 5.3<br><sub>2,2,4,4,7</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>0,1,1,1,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.4 | 0.4 | 2.9 | 25.4 |
| Pete Nance (MIL) | 98% | 23.5<br><sub>22,29,26,30,16</sub> | 7.0<br><sub>10,12,3,7,2</sub> |  | 3.6<br><sub>3,3,1,5,2</sub> |  | 1.8<br><sub>1,3,2,0,1</sub> |  | 1.1<br><sub>2,4,1,2,0</sub> |  | 0.6 | 0.4 | 0.8 | 12.4 |
| Ousmane Dieng (MIL) | 91% | 20.9<br><sub>11,17,16,27,18</sub> | 7.8<br><sub>4,2,4,12,2</sub> | 8.5 · –<br><sub>o 44% · u 56%</sub> | 3.3<br><sub>1,1,2,5,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>1,5,4,4,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.0<br><sub>1,0,0,2,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.6 | 0.3 | 1.3 | 14.6 |
| AJ Green (MIL) | 96% | 19.6<br><sub>15,15,22,16,21</sub> | 7.6<br><sub>5,6,10,8,6</sub> |  | 1.9<br><sub>1,1,2,5,1</sub> |  | 1.5<br><sub>1,2,1,1,3</sub> |  | 1.5<br><sub>1,2,2,2,2</sub> |  | 0.4 | 0.1 | 0.7 | 11.0 |
| Gary Trent Jr. (MIL) | 52% | 18.4<br><sub>-,-,-,12,25</sub> | 8.1<br><sub>-,-,-,12,16</sub> |  | 1.3<br><sub>-,-,-,0,1</sub> |  | 1.0<br><sub>-,-,-,2,2</sub> |  | 1.4<br><sub>-,-,-,3,3</sub> |  | 0.7 | 0.1 | 0.7 | 10.4 |
| Kasparas Jakucionis (MIL) | 80% | 16.8<br><sub>-,-,-,-,19</sub> | 7.5<br><sub>-,-,-,-,8</sub> |  | 2.4<br><sub>-,-,-,-,3</sub> |  | 3.0<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.1 | 1.3 | 12.9 |
| Jericho Sims (MIL) | 52% | 14.2<br><sub>-,12,3,21,-</sub> | 3.1<br><sub>-,2,0,4,-</sub> |  | 3.7<br><sub>-,6,0,7,-</sub> |  | 1.1<br><sub>-,1,0,3,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.2 | 0.7 | 7.9 |
| Cormac Ryan (MIL) | 58% | 11.6<br><sub>-,5,-,7,-</sub> | 5.6<br><sub>-,6,-,7,-</sub> |  | 1.4<br><sub>-,2,-,0,-</sub> |  | 0.9<br><sub>-,1,-,0,-</sub> |  | 0.7<br><sub>-,2,-,2,-</sub> |  | 0.5 | 0.1 | 0.8 | 8.0 |

</details>

<details><summary>if Stephen Curry plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 99% | 35.8<br><sub>33,37,30,31,37</sub> | 18.1<br><sub>23,24,4,26,14</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 5.6<br><sub>7,6,6,4,6</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 4.7<br><sub>7,6,5,4,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>3,4,1,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.3 | 0.3 | 1.9 | 28.4 |
| Yaxel Lendeborg (GSW) | 99% | 33.2<br><sub>33,36,33,29,29</sub> | 18.1<br><sub>25,27,12,15,6</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 7.5<br><sub>9,7,8,5,2</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 5.0<br><sub>8,9,3,4,6</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>0,3,2,1,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.7 | 2.9 | 30.5 |
| Stephen Curry (GSW) | 100% | 31.9<br><sub>27,30,33,-,34</sub> | 28.5<br><sub>23,24,40,-,19</sub> | 25.5 · – | 4.0<br><sub>1,4,4,-,7</sub> | 3.5 | 5.3<br><sub>6,2,3,-,7</sub> | 4.5 | 4.8<br><sub>6,3,8,-,2</sub> | 4.5 | 1.0 | 0.4 | 2.6 | 37.8 |
| Gui Santos (GSW) | 92% | 25.0<br><sub>24,25,22,25,27</sub> | 11.0<br><sub>16,6,6,16,12</sub> |  | 4.5<br><sub>1,1,2,2,4</sub> |  | 3.0<br><sub>6,4,3,2,2</sub> |  | 1.2<br><sub>4,0,0,2,0</sub> |  | 0.9 | 0.4 | 1.4 | 18.5 |
| Charles Bassey (GSW) | 99% | 20.8<br><sub>21,24,15,19,24</sub> | 9.4<br><sub>14,12,5,4,8</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 7.6<br><sub>9,7,2,6,4</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>0,3,1,2,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.0 | 1.2 | 18.4 |
| Gary Payton II (GSW) | 98% | 19.1<br><sub>14,10,14,17,24</sub> | 7.0<br><sub>0,0,4,4,18</sub> |  | 3.4<br><sub>3,4,1,4,3</sub> |  | 1.7<br><sub>1,2,3,1,3</sub> |  | 0.6<br><sub>0,0,0,0,2</sub> |  | 1.0 | 0.3 | 0.7 | 12.1 |
| Brandon Williams (GSW) | 98% | 18.0<br><sub>18,13,15,17,18</sub> | 11.0<br><sub>12,2,22,11,12</sub> |  | 2.2<br><sub>3,0,1,3,0</sub> |  | 2.8<br><sub>2,0,0,1,2</sub> |  | 0.7<br><sub>1,0,3,1,0</sub> |  | 0.6 | 0.3 | 1.3 | 16.0 |
| Will Richard (GSW) | 72% | 17.8<br><sub>18,-,-,21,13</sub> | 5.0<br><sub>2,-,-,6,12</sub> |  | 2.3<br><sub>4,-,-,3,1</sub> |  | 1.2<br><sub>0,-,-,0,1</sub> |  | 0.6<br><sub>0,-,-,0,4</sub> |  | 0.9 | 0.2 | 0.6 | 8.5 |
| Georges Niang (GSW) | 99% | 17.5<br><sub>24,18,16,14,14</sub> | 6.6<br><sub>9,6,7,2,2</sub> |  | 2.6<br><sub>3,2,1,3,1</sub> |  | 1.3<br><sub>4,0,2,0,3</sub> |  | 1.0<br><sub>1,2,1,0,0</sub> |  | 0.4 | 0.2 | 0.8 | 10.5 |
| Al Horford (GSW) | 99% | 17.1<br><sub>22,21,5,15,22</sub> | 5.1<br><sub>12,5,0,5,9</sub> |  | 3.9<br><sub>4,4,0,0,6</sub> |  | 2.0<br><sub>4,2,0,1,4</sub> |  | 0.7<br><sub>4,1,0,1,3</sub> |  | 0.4 | 0.7 | 0.5 | 11.1 |
| LJ Cryer (GSW) | 52% | 11.8<br><sub>3,-,-,15,-</sub> | 5.6<br><sub>6,-,-,10,-</sub> |  | 1.1<br><sub>0,-,-,4,-</sub> |  | 1.2<br><sub>0,-,-,0,-</sub> |  | 0.9<br><sub>2,-,-,2,-</sub> |  | 0.3 | 0.0 | 0.5 | 7.8 |
| Graham Ike (GSW) | 67% | 8.9<br><sub>-,2,-,6,-</sub> | 3.5<br><sub>-,0,-,1,-</sub> |  | 2.0<br><sub>-,0,-,1,-</sub> |  | 1.0<br><sub>-,0,-,2,-</sub> |  | 0.2<br><sub>-,0,-,0,-</sub> |  | 0.3 | 0.4 | 0.5 | 6.5 |
| Malevy Leons (GSW) | 48% | 7.7<br><sub>3,-,-,7,-</sub> | 2.2<br><sub>0,-,-,6,-</sub> |  | 1.5<br><sub>2,-,-,0,-</sub> |  | 0.6<br><sub>2,-,-,1,-</sub> |  | 0.1<br><sub>0,-,-,1,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.3 |
| Tyler Herro (MIL) | 76% | 33.0<br><sub>38,32,27,28,-</sub> | 20.1<br><sub>25,17,8,15,-</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>5,1,2,2,-</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 5.0<br><sub>7,4,5,1,-</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>5,3,2,3,-</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.3 | 2.9 | 29.3 |
| Kyle Kuzma (MIL) | 99% | 30.8<br><sub>26,-,-,-,34</sub> | 16.2<br><sub>10,-,-,-,17</sub> | 12.5 · –<br><sub>o 55% · u 45%</sub> | 5.2<br><sub>2,-,-,-,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>2,-,-,-,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>1,-,-,-,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.5 | 2.0 | 24.5 |
| Kel'el Ware (MIL) | 99% | 30.7<br><sub>28,27,32,28,36</sub> | 14.5<br><sub>9,13,12,7,27</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 9.9<br><sub>10,9,8,9,8</sub> | 9.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>1,0,3,3,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.2<br><sub>3,1,2,0,1</sub> |  | 1.0 | 1.2 | 1.7 | 26.4 |
| Brayden Burries (MIL) | 99% | 30.5<br><sub>26,25,25,27,38</sub> | 15.3<br><sub>13,14,21,18,16</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 6.6<br><sub>8,1,6,3,8</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>2,4,4,6,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>1,2,3,1,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.2 | 1.8 | 26.1 |
| Ryan Rollins (MIL) | 99% | 30.2<br><sub>17,20,32,23,33</sub> | 15.7<br><sub>4,5,24,16,19</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>1,2,3,3,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 5.3<br><sub>2,2,4,4,7</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>0,1,1,1,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.4 | 0.4 | 2.9 | 25.4 |
| Pete Nance (MIL) | 98% | 23.4<br><sub>22,29,26,30,16</sub> | 7.0<br><sub>10,12,3,7,2</sub> |  | 3.6<br><sub>3,3,1,5,2</sub> |  | 1.9<br><sub>1,3,2,0,1</sub> |  | 1.1<br><sub>2,4,1,2,0</sub> |  | 0.6 | 0.4 | 0.8 | 12.5 |
| Ousmane Dieng (MIL) | 91% | 20.9<br><sub>11,17,16,27,18</sub> | 7.8<br><sub>4,2,4,12,2</sub> | 8.5 · –<br><sub>o 44% · u 56%</sub> | 3.3<br><sub>1,1,2,5,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>1,5,4,4,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.0<br><sub>1,0,0,2,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.6 | 0.3 | 1.3 | 14.6 |
| AJ Green (MIL) | 96% | 19.6<br><sub>15,15,22,16,21</sub> | 7.6<br><sub>5,6,10,8,6</sub> |  | 1.9<br><sub>1,1,2,5,1</sub> |  | 1.5<br><sub>1,2,1,1,3</sub> |  | 1.5<br><sub>1,2,2,2,2</sub> |  | 0.4 | 0.1 | 0.7 | 11.0 |
| Gary Trent Jr. (MIL) | 52% | 18.5<br><sub>-,-,-,12,25</sub> | 8.1<br><sub>-,-,-,12,16</sub> |  | 1.2<br><sub>-,-,-,0,1</sub> |  | 1.0<br><sub>-,-,-,2,2</sub> |  | 1.4<br><sub>-,-,-,3,3</sub> |  | 0.7 | 0.1 | 0.7 | 10.4 |
| Kasparas Jakucionis (MIL) | 80% | 16.9<br><sub>-,-,-,-,19</sub> | 7.6<br><sub>-,-,-,-,8</sub> |  | 2.4<br><sub>-,-,-,-,3</sub> |  | 3.0<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.1 | 1.3 | 13.0 |
| Jericho Sims (MIL) | 52% | 14.1<br><sub>-,12,3,21,-</sub> | 3.1<br><sub>-,2,0,4,-</sub> |  | 3.8<br><sub>-,6,0,7,-</sub> |  | 1.1<br><sub>-,1,0,3,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.2 | 0.8 | 8.0 |
| Cormac Ryan (MIL) | 58% | 11.6<br><sub>-,5,-,7,-</sub> | 5.6<br><sub>-,6,-,7,-</sub> |  | 1.4<br><sub>-,2,-,0,-</sub> |  | 0.9<br><sub>-,1,-,0,-</sub> |  | 0.7<br><sub>-,2,-,2,-</sub> |  | 0.5 | 0.1 | 0.8 | 7.9 |

</details>


### IND @ LAC
Out: Bradley Beal (LAC), Aaron Gordon (LAC), Yanic Konan Niederhauser (LAC), Tyrese Haliburton (IND), Quenton Jackson (IND), Ben Sheppard (IND)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kobe Sanders 3PM under 1.5 | IND @ LAC | draftkings | 2.07 | 2.06 | 1.68 | 59.7% | 45.1% | 48.6% | +0.6% | +23.6% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.5–110.8 | IND 52% | 1.93 / 2.08 | LAC +1.5 | 222.5 | LAC +4.5 covers 60%; o225.5 43% |
| Expected (weighted by chance each plays) | 112.0–111.1 | IND 52% | 1.92 / 2.09 | LAC +1.5 | 222.5 | LAC +4.5 covers 60%; o225.5 44% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Johnny Furphy (IND) | Questionable | 55% | 10.9 | 2.7 | 2.7 | 1.0 | 0.2 | 0.4 | 0.1 | 0.6 | 6.4 | small |
| Braden Smith (IND) | Questionable | 55% | 12.5 | 3.5 | 1.4 | 2.5 | 0.3 | 0.7 | 0.1 | 0.9 | 7.4 | small |

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 98% | 34.6<br><sub>27,28,38,29,37</sub> | 14.5<br><sub>5,4,11,8,10</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>2,3,3,2,5</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 8.4<br><sub>6,4,10,6,9</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>1,0,3,0,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.1 | 2.8 | 26.0 |
| Pascal Siakam | 98% | 33.1<br><sub>25,28,30,23,36</sub> | 22.6<br><sub>22,20,19,14,18</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>1,6,5,2,1</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>4,3,3,2,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>3,4,2,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.4 | 2.0 | 32.7 |
| Aaron Nesmith | 96% | 32.8<br><sub>30,33,34,23,33</sub> | 14.9<br><sub>17,10,32,13,22</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>2,6,6,1,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.6<br><sub>4,4,3,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>2,2,6,3,3</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.4 | 1.8 | 21.8 |
| Kelly Oubre Jr. | 98% | 29.6<br><sub>32,33,31,30,24</sub> | 13.7<br><sub>16,14,8,33,9</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>5,7,4,2,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>1,0,2,1,0</sub> |  | 1.7<br><sub>4,2,2,8,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.6 | 1.3 | 19.6 |
| Ivica Zubac | 98% | 29.1<br><sub>24,32,36,24,28</sub> | 13.8<br><sub>16,14,28,7,16</sub> | 14.5 · –<br><sub>o 44% · u 56%</sub> | 11.6<br><sub>12,13,16,8,10</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>4,1,3,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 1.8 | 27.7 |
| Obi Toppin | 98% | 21.4<br><sub>24,20,18,24,21</sub> | 10.8<br><sub>13,9,9,15,9</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>6,5,4,4,1</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>1,0,3,2,2</sub> |  | 1.4<br><sub>2,1,1,3,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.2 | 1.1 | 17.1 |
| Jalen Slawson | 98% | 19.3<br><sub>4,9,14,21,27</sub> | 5.8<br><sub>3,3,5,5,8</sub> |  | 4.5<br><sub>1,0,2,7,9</sub> |  | 2.4<br><sub>0,2,0,4,4</sub> |  | 0.5<br><sub>0,1,1,1,1</sub> |  | 1.0 | 0.8 | 0.9 | 12.8 |
| T.J. McConnell | 91% | 17.9<br><sub>17,15,18,16,16</sub> | 8.7<br><sub>5,4,8,8,6</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>1,1,3,3,1</sub> |  | 5.2<br><sub>6,4,2,7,3</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 0.2<br><sub>1,0,0,0,0</sub> |  | 1.2 | 0.2 | 1.5 | 16.3 |
| Jay Huff | 88% | 13.0<br><sub>3,16,2,10,10</sub> | 5.6<br><sub>0,13,0,5,0</sub> |  | 2.6<br><sub>2,5,0,3,1</sub> |  | 0.9<br><sub>1,1,0,0,1</sub> |  | 0.6<br><sub>0,3,0,0,0</sub> |  | 0.3 | 0.7 | 0.6 | 9.1 |
| Jarace Walker | 64% | 12.9<br><sub>8,-,-,10,1</sub> | 5.1<br><sub>1,-,-,6,0</sub> |  | 3.0<br><sub>3,-,-,2,0</sub> |  | 1.5<br><sub>0,-,-,2,0</sub> |  | 0.5<br><sub>0,-,-,0,0</sub> |  | 0.5 | 0.2 | 0.7 | 9.7 |
| Kobe Brown | 72% | 11.7<br><sub>-,-,-,-,1</sub> | 3.9<br><sub>-,-,-,-,2</sub> |  | 2.2<br><sub>-,-,-,-,1</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 7.1 |
| Larry Nance Jr. | 67% | 11.3<br><sub>19,-,10,10,-</sub> | 3.6<br><sub>7,-,0,2,-</sub> |  | 2.5<br><sub>4,-,0,1,-</sub> |  | 0.8<br><sub>1,-,2,1,-</sub> |  | 0.4<br><sub>1,-,0,0,-</sub> |  | 0.5 | 0.2 | 0.5 | 6.9 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland | 99% | 33.8<br><sub>32,34,38,23,27</sub> | 22.1<br><sub>16,22,28,10,16</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 2.8<br><sub>2,1,4,1,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 7.3<br><sub>7,7,7,6,7</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>1,3,1,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.3 | 3.6 | 32.1 |
| Brandon Ingram | 92% | 32.6<br><sub>37,35,41,26,9</sub> | 20.4<br><sub>35,18,22,12,5</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 5.7<br><sub>4,4,6,4,4</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>4,8,6,1,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.6<br><sub>2,2,1,1,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.8 | 2.7 | 30.3 |
| Max Strus | 99% | 29.3<br><sub>24,21,24,20,26</sub> | 9.4<br><sub>10,5,3,3,8</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 5.1<br><sub>4,4,9,3,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>5,1,1,0,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>1,1,1,1,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.7 | 0.2 | 1.2 | 17.3 |
| Brook Lopez | 99% | 27.9<br><sub>26,23,27,22,18</sub> | 12.3<br><sub>1,7,0,7,9</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 5.5<br><sub>7,2,2,3,2</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>1,1,2,0,2</sub> |  | 1.7<br><sub>0,0,0,1,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.7 | 1.3 | 1.1 | 19.7 |
| Keaton Wagler | 99% | 27.4<br><sub>17,16,17,26,24</sub> | 14.2<br><sub>9,10,7,14,20</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>1,8,2,3,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>1,1,3,2,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>0,1,1,1,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.2 | 1.9 | 21.5 |
| Kobe Sanders | 91% | 25.6<br><sub>7,14,14,24,26</sub> | 8.8<br><sub>2,6,6,9,6</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>1,1,3,3,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>0,0,1,2,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>0,2,2,3,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.2 | 1.1 | 14.0 |
| Baba Miller | 67% | 23.4<br><sub>-,14,-,16,31</sub> | 9.8<br><sub>-,16,-,4,7</sub> |  | 3.9<br><sub>-,2,-,2,5</sub> |  | 2.4<br><sub>-,0,-,1,3</sub> |  | 0.6<br><sub>-,0,-,0,1</sub> |  | 0.8 | 0.7 | 1.2 | 16.0 |
| Isaiah Jackson | 92% | 19.3<br><sub>22,11,25,17,3</sub> | 8.1<br><sub>10,7,6,4,2</sub> |  | 5.9<br><sub>4,3,6,7,0</sub> |  | 1.6<br><sub>1,0,2,3,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.1 | 1.0 | 15.6 |
| Gradey Dick | 58% | 18.5<br><sub>-,-,-,9,18</sub> | 7.7<br><sub>-,-,-,9,5</sub> |  | 2.9<br><sub>-,-,-,2,0</sub> |  | 0.9<br><sub>-,-,-,0,0</sub> |  | 0.7<br><sub>-,-,-,1,1</sub> |  | 0.7 | 0.2 | 0.8 | 11.5 |
| Cam Christie | 58% | 14.9<br><sub>-,-,-,-,15</sub> | 5.0<br><sub>-,-,-,-,7</sub> |  | 2.1<br><sub>-,-,-,-,1</sub> |  | 1.1<br><sub>-,-,-,-,2</sub> |  | 0.5<br><sub>-,-,-,-,1</sub> |  | 0.6 | 0.2 | 0.7 | 8.3 |
| Jalen Pickett | 38% | 14.2<br><sub>-,-,-,-,12</sub> | 5.1<br><sub>-,-,-,-,8</sub> |  | 1.9<br><sub>-,-,-,-,1</sub> |  | 2.2<br><sub>-,-,-,-,3</sub> |  | 0.6<br><sub>-,-,-,-,2</sub> |  | 0.4 | 0.1 | 0.7 | 9.1 |
| Nick Martinelli | 63% | 13.1<br><sub>-,-,-,3,11</sub> | 5.1<br><sub>-,-,-,0,4</sub> |  | 3.7<br><sub>-,-,-,1,5</sub> |  | 1.5<br><sub>-,-,-,0,3</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.3 | 0.7 | 10.3 |
| Zeke Nnaji | 52% | 12.4<br><sub>4,3,-,-,-</sub> | 4.0<br><sub>3,2,-,-,-</sub> |  | 2.8<br><sub>0,0,-,-,-</sub> |  | 0.7<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.5 | 0.7 | 0.5 | 7.5 |
| Blake Wesley | 52% | 11.4<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.8 | 7.0 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-20/`._
