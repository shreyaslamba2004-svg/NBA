# NBA model · Wed 30 Dec 2026 (US date)

Updated **Thu 31 Dec, 03:13 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-30/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Miles Bridges AST over 3.5 (4+) | PHI @ PHX | draftkings | 3.89 | 3.70 | 2.79 | 35.8% | 24.0% | 27.0% | +5.2% | +39.3% | 0.4% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trae Young AST over 13.5 (14+) | WAS @ TOR | draftkings | 14.00 | 11.00 | 6.20 | 16.1% | 6.7% | 9.1% | +27.3% | +125.6% | 0.5% |
| Trae Young AST over 15.5 (16+) | WAS @ TOR | draftkings | 28.00 | 22.42 | 12.93 | 7.7% | 3.3% | 4.5% | +24.9% | +116.5% | 0.2% |
| Devin Booker PTS over 49.5 (50+) | PHI @ PHX | draftkings | 27.00 | 22.47 | 13.65 | 7.3% | 3.5% | 4.5% | +20.2% | +97.8% | 0.2% |
| Devin Booker PA over 54.5 (55+) | PHI @ PHX | draftkings | 22.00 | 18.80 | 11.84 | 8.4% | 4.2% | 5.3% | +17.1% | +85.7% | 0.2% |
| Devin Booker PA over 49.5 (50+) | PHI @ PHX | draftkings | 12.40 | 10.71 | 6.87 | 14.6% | 7.5% | 9.3% | +15.8% | +80.6% | 0.4% |
| Brandon Williams PRA over 34.5 (35+) | HOU @ GSW | draftkings | 19.00 | 16.42 | 10.55 | 9.5% | 4.9% | 6.1% | +15.6% | +80.1% | 0.2% |
| Devin Booker PTS over 44.5 (45+) | PHI @ PHX | draftkings | 14.00 | 12.21 | 7.95 | 12.6% | 6.7% | 8.2% | +14.6% | +76.1% | 0.3% |
| Brandon Williams PRA over 29.5 (30+) | HOU @ GSW | draftkings | 9.00 | 7.87 | 5.15 | 19.4% | 10.4% | 12.7% | +14.3% | +74.9% | 0.4% |
| Brandon Williams PA over 29.5 (30+) | HOU @ GSW | draftkings | 15.60 | 13.70 | 8.99 | 11.1% | 6.0% | 7.3% | +14.0% | +73.5% | 0.2% |
| Miles Bridges AST over 5.5 (6+) | PHI @ PHX | draftkings | 16.00 | 14.29 | 9.66 | 10.4% | 5.8% | 7.0% | +11.9% | +65.7% | 0.2% |
| RJ Barrett PTS over 39.5 (40+) | WAS @ TOR | draftkings | 23.00 | 20.66 | 14.13 | 7.1% | 4.1% | 4.8% | +11.2% | +62.8% | 0.1% |
| Brandon Williams PA over 24.5 (25+) | HOU @ GSW | draftkings | 6.61 | 6.02 | 4.20 | 23.8% | 14.1% | 16.6% | +9.8% | +57.4% | 0.4% |
| Brandon Williams PTS over 29.5 (30+) | HOU @ GSW | draftkings | 30.00 | 28.01 | 20.38 | 4.9% | 3.1% | 3.6% | +7.2% | +47.2% | 0.1% |
| CHI to win | BOS @ CHI | sportsbet | 5.60 | 5.24 | 3.31 | 30.2% | 19.1% | 19.1% | +6.9% | +69.4% | 0.4% |
| Devin Booker PA over 44.5 (45+) | PHI @ PHX | draftkings | 6.11 | 5.73 | 4.22 | 23.7% | 15.3% | 17.4% | +6.6% | +44.8% | 0.3% |
| Kevin Durant PTS over 39.5 (40+) | HOU @ GSW | draftkings | 30.00 | 28.17 | 20.76 | 4.8% | 3.1% | 3.5% | +6.5% | +44.5% | 0.1% |
| Brandon Williams PRA over 24.5 (25+) | HOU @ GSW | draftkings | 4.03 | 3.79 | 2.81 | 35.6% | 23.2% | 26.4% | +6.2% | +43.4% | 0.5% |
| Gui Santos AST over 5.5 (6+) | HOU @ GSW | draftkings | 9.70 | 9.17 | 6.87 | 14.6% | 9.6% | 10.9% | +5.7% | +41.3% | 0.2% |
| Alex Sarr BLK over 3.5 (4+) | WAS @ TOR | draftkings | 6.80 | 6.44 | 4.82 | 20.7% | 13.7% | 15.5% | +5.6% | +41.0% | 0.2% |
| Kevin Durant PR over 39.5 (40+) | HOU @ GSW | draftkings | 13.00 | 12.33 | 9.28 | 10.8% | 7.2% | 8.1% | +5.4% | +40.1% | 0.1% |
| Devin Booker PTS over 39.5 (40+) | PHI @ PHX | draftkings | 6.56 | 6.24 | 4.71 | 21.2% | 14.2% | 16.0% | +5.2% | +39.3% | 0.2% |
| Brandon Williams AST over 5.5 (6+) | HOU @ GSW | draftkings | 7.70 | 7.33 | 5.56 | 18.0% | 12.1% | 13.6% | +5.0% | +38.6% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Marcus Smart 3PM under 1.5 | HOU @ GSW | draftkings | 2.11 | Tari Eason | 73.1% | 80.1% | +11.8% |
| Marcus Smart AST under 3.5 | HOU @ GSW | draftkings | 1.92 | Tari Eason | 74.0% | 78.2% | +7.4% |
| Trae Young AST over 9.5 (10+) | WAS @ TOR | draftkings | 2.92 | Kyshawn George | 53.8% | 48.8% | +6.1% |
| Marcus Smart RA under 6.5 | HOU @ GSW | draftkings | 1.73 | Tari Eason | 77.1% | 83.0% | +5.5% |
| Tyrese Maxey PA under 31.5 | PHI @ PHX | draftkings | 1.94 | Jaylen Brown | 63.4% | 75.0% | +5.2% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| NOP @ DET | Thu 31 Dec 11:00 | 106.7–115.0 | NOP 28% | 3.60 / 1.38 | DET -8.5 | 221.5 | DET -8.5 covers 50%; o219.5 54% |
| WAS @ TOR | Thu 31 Dec 11:30 | 105.4–110.9 | WAS 35% | 2.87 / 1.54 | TOR -5.5 | 216.5 | TOR -7.5 covers 45%; o218.5 45% |
| BOS @ CHI | Thu 31 Dec 12:00 | 117.8–110.5 | BOS 70% | 1.43 / 3.33 | CHI +7.5 | 227.5 | CHI +12.5 covers 64%; o226.5 53% |
| PHI @ PHX | Thu 31 Dec 13:00 | 110.7–112.7 | PHI 44% | 2.26 / 1.80 | PHX -2.5 | 223.5 | PHX -3.5 covers 46%; o220.5 56% |
| NYK @ UTA | Thu 31 Dec 13:00 | 116.9–110.7 | NYK 67% | 1.49 / 3.02 | UTA +6.5 | 227.5 | UTA +4.5 covers 45%; o225.5 54% |
| HOU @ GSW | Thu 31 Dec 14:00 | 114.1–108.9 | HOU 64% | 1.56 / 2.78 | GSW +5.5 | 222.5 | GSW +7.5 covers 56%; o221.5 53% |

### NOP @ DET
Out: John Collins (DET), Cade Cunningham (DET), Taurean Prince (DET), Jaron Pierre Jr. (NOP)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 106.7–115.0 | NOP 28% | 3.60 / 1.38 | DET -8.5 | 221.5 | DET -8.5 covers 50%; o219.5 54% |
| Expected (weighted by chance each plays) | 106.7–116.1 | NOP 25% | 3.96 / 1.34 | DET -9.5 | 222.5 | DET -8.5 covers 53%; o219.5 57% |
| if Saddiq Bey plays | 107.1–115.0 | NOP 29% | 3.46 / 1.41 | DET -7.5 | 221.5 | DET -8.5 covers 48%; o219.5 55% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tolu Smith (DET) | Questionable | 55% | 15.6 | 5.7 | 5.9 | 0.9 | 0.0 | 0.4 | 0.8 | 0.8 | 12.4 | small |
| Jalen Duren (DET) | Questionable | 55% | 19.0 | 11.4 | 6.9 | 1.6 | 0.1 | 0.5 | 1.0 | 1.4 | 19.9 | small |
| Saddiq Bey (NOP) | Questionable | 55% | 24.7 | 11.9 | 4.0 | 1.8 | 1.5 | 0.9 | 0.2 | 0.9 | 17.7 | full tables below |

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson | 98% | 35.3<br><sub>40,29,-,39,30</sub> | 21.5<br><sub>17,8,-,29,12</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 5.9<br><sub>4,3,-,4,3</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>3,0,-,4,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.4<br><sub>1,0,-,1,0</sub> |  | 1.3 | 0.8 | 2.9 | 30.6 |
| Jeremiah Fears | 99% | 33.6<br><sub>37,36,39,32,29</sub> | 15.7<br><sub>12,16,24,15,14</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 4.5<br><sub>3,3,5,5,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 5.0<br><sub>2,5,6,4,6</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.2<br><sub>2,0,2,0,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.4 | 0.5 | 2.9 | 25.2 |
| Michael Porter Jr. | 98% | 33.0<br><sub>30,31,28,32,25</sub> | 18.1<br><sub>12,11,11,19,10</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 6.8<br><sub>11,10,9,9,0</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>3,4,1,3,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 2.5<br><sub>0,2,1,1,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.3 | 1.9 | 27.0 |
| Jalen Green | 99% | 30.1<br><sub>32,34,35,19,27</sub> | 15.2<br><sub>15,16,19,11,14</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>5,4,0,1,1</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 2.9<br><sub>5,5,1,0,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>3,2,2,1,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.4 | 2.4 | 21.8 |
| Derik Queen | 99% | 21.4<br><sub>24,16,25,15,20</sub> | 9.7<br><sub>8,2,7,8,6</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 6.7<br><sub>10,4,6,5,9</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>1,3,3,2,5</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.9 | 1.0 | 2.0 | 18.8 |
| Herbert Jones | 99% | 20.3<br><sub>9,12,17,19,21</sub> | 5.1<br><sub>0,3,5,3,4</sub> |  | 2.2<br><sub>0,1,2,0,5</sub> |  | 1.3<br><sub>1,2,0,0,0</sub> |  | 0.6<br><sub>0,1,1,0,0</sub> |  | 1.2 | 0.4 | 0.9 | 8.6 |
| Trendon Watford | 98% | 16.4<br><sub>-,20,22,7,16</sub> | 5.0<br><sub>-,12,5,0,3</sub> |  | 3.1<br><sub>-,3,6,0,2</sub> |  | 1.2<br><sub>-,0,3,0,1</sub> |  | 0.3<br><sub>-,2,0,0,1</sub> |  | 0.5 | 0.4 | 0.9 | 9.4 |
| Yves Missi | 99% | 16.2<br><sub>19,23,19,17,6</sub> | 4.8<br><sub>9,7,2,6,2</sub> |  | 5.4<br><sub>9,6,6,6,2</sub> |  | 0.9<br><sub>1,0,4,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.1 | 0.8 | 11.0 |
| Bryce McGowens | 91% | 15.7<br><sub>23,14,23,18,7</sub> | 5.3<br><sub>13,2,9,0,0</sub> |  | 1.8<br><sub>3,3,1,2,0</sub> |  | 1.0<br><sub>3,1,1,0,0</sub> |  | 0.4<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.2 | 0.6 | 8.0 |
| Bennedict Mathurin | 84% | 14.0<br><sub>-,-,-,-,10</sub> | 6.1<br><sub>-,-,-,-,6</sub> |  | 2.2<br><sub>-,-,-,-,1</sub> |  | 1.0<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.4 | 0.1 | 1.0 | 9.2 |
| DeAndre Jordan | 58% | 13.2<br><sub>-,-,1,17,15</sub> | 3.2<br><sub>-,-,0,2,0</sub> |  | 4.8<br><sub>-,-,0,7,6</sub> |  | 0.7<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.3 | 0.5 | 0.7 | 8.6 |
| Karlo Matkovic | 64% | 9.5<br><sub>-,-,-,-,3</sub> | 3.3<br><sub>-,-,-,-,2</sub> |  | 2.3<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.4 | 0.4 | 6.1 |
| Terance Mann | 52% | 9.3<br><sub>10,-,-,-,8</sub> | 2.2<br><sub>2,-,-,-,6</sub> |  | 1.1<br><sub>1,-,-,-,1</sub> |  | 0.7<br><sub>0,-,-,-,1</sub> |  | 0.1<br><sub>0,-,-,-,2</sub> |  | 0.3 | 0.1 | 0.4 | 4.0 |

</details>

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 32.3<br><sub>31,36,21,37,29</sub> | 16.8<br><sub>23,21,10,9,9</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>1,5,4,4,0</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 5.3<br><sub>4,6,4,13,5</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>4,5,2,0,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.3 | 2.1 | 25.6 |
| Ausar Thompson | 99% | 31.2<br><sub>30,31,23,24,37</sub> | 13.5<br><sub>12,12,7,12,10</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 9.1<br><sub>8,5,8,3,15</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 6.1<br><sub>7,13,2,5,9</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 0.1<br><sub>0,0,1,0,0</sub> |  | 1.7 | 1.4 | 1.9 | 28.7 |
| Duncan Robinson | 99% | 31.2<br><sub>34,33,22,31,31</sub> | 15.9<br><sub>15,22,8,16,12</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>3,5,1,2,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>6,2,5,2,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>5,5,2,4,4</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.3 | 1.1 | 21.6 |
| Isaiah Joe | 99% | 30.2<br><sub>27,30,24,32,32</sub> | 16.6<br><sub>6,14,17,28,13</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>4,0,1,0,5</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 3.1<br><sub>1,8,2,3,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.1<br><sub>0,4,2,7,1</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.3 | 1.4 | 22.8 |
| Kevin Huerter | 99% | 29.1<br><sub>29,25,25,29,32</sub> | 13.1<br><sub>15,8,12,7,19</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>2,3,5,1,6</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.8<br><sub>6,2,7,3,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>3,0,2,1,4</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.7 | 1.4 | 20.7 |
| Paul Reed | 93% | 25.2<br><sub>18,21,16,21,26</sub> | 13.0<br><sub>4,12,10,8,15</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 8.4<br><sub>5,8,7,5,11</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>1,2,0,3,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.3<br><sub>0,0,0,0,1</sub> |  | 1.4 | 1.4 | 1.4 | 23.6 |
| Ronald Holland II | 99% | 20.4<br><sub>18,12,15,23,17</sub> | 9.8<br><sub>7,9,7,16,15</sub> |  | 4.4<br><sub>4,2,1,8,2</sub> |  | 1.6<br><sub>2,1,0,1,0</sub> |  | 0.7<br><sub>1,1,0,1,0</sub> |  | 1.0 | 0.6 | 1.0 | 15.8 |
| Ebuka Okorie | 91% | 14.1<br><sub>16,12,20,13,18</sub> | 7.1<br><sub>14,6,14,8,5</sub> |  | 1.2<br><sub>0,0,4,0,2</sub> |  | 1.3<br><sub>1,1,1,0,4</sub> |  | 0.5<br><sub>2,0,0,0,1</sub> |  | 0.6 | 0.1 | 0.8 | 9.6 |
| Javonte Green | 99% | 13.6<br><sub>7,9,21,7,5</sub> | 5.3<br><sub>3,6,0,3,2</sub> |  | 2.2<br><sub>0,0,1,0,0</sub> |  | 0.5<br><sub>0,1,0,0,1</sub> |  | 0.7<br><sub>0,2,0,0,0</sub> |  | 0.7 | 0.3 | 0.3 | 8.0 |
| Elijah Harkless | 48% | 10.9<br><sub>-,-,13,-,-</sub> | 3.8<br><sub>-,-,4,-,-</sub> |  | 1.3<br><sub>-,-,0,-,-</sub> |  | 2.3<br><sub>-,-,2,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.2 | 0.8 | 7.5 |
| Chaz Lanier | 58% | 9.4<br><sub>-,-,8,-,5</sub> | 3.5<br><sub>-,-,0,-,0</sub> |  | 0.8<br><sub>-,-,0,-,1</sub> |  | 0.5<br><sub>-,-,0,-,0</sub> |  | 0.5<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.1 | 0.2 | 4.8 |
| Isaac Jones | 48% | 8.6<br><sub>-,-,-,-,9</sub> | 2.9<br><sub>-,-,-,-,4</sub> |  | 2.5<br><sub>-,-,-,-,2</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.6 | 0.4 | 5.8 |

</details>

<details><summary>if Saddiq Bey plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins (DET) | 99% | 32.3<br><sub>31,36,21,37,29</sub> | 16.9<br><sub>23,21,10,9,9</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>1,5,4,4,0</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 5.3<br><sub>4,6,4,13,5</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>4,5,2,0,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.3 | 2.1 | 25.7 |
| Ausar Thompson (DET) | 99% | 31.2<br><sub>30,31,23,24,37</sub> | 13.5<br><sub>12,12,7,12,10</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 9.1<br><sub>8,5,8,3,15</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 6.1<br><sub>7,13,2,5,9</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 0.1<br><sub>0,0,1,0,0</sub> |  | 1.8 | 1.4 | 1.9 | 28.7 |
| Duncan Robinson (DET) | 99% | 31.1<br><sub>34,33,22,31,31</sub> | 15.8<br><sub>15,22,8,16,12</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>3,5,1,2,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>6,2,5,2,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>5,5,2,4,4</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.3 | 1.1 | 21.6 |
| Isaiah Joe (DET) | 99% | 30.2<br><sub>27,30,24,32,32</sub> | 16.5<br><sub>6,14,17,28,13</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>4,0,1,0,5</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 3.1<br><sub>1,8,2,3,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.1<br><sub>0,4,2,7,1</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.3 | 0.3 | 1.4 | 22.7 |
| Kevin Huerter (DET) | 99% | 29.1<br><sub>29,25,25,29,32</sub> | 13.2<br><sub>15,8,12,7,19</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>2,3,5,1,6</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.8<br><sub>6,2,7,3,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>3,0,2,1,4</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.7 | 1.4 | 20.8 |
| Paul Reed (DET) | 93% | 25.1<br><sub>18,21,16,21,26</sub> | 13.0<br><sub>4,12,10,8,15</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 8.4<br><sub>5,8,7,5,11</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>1,2,0,3,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.3<br><sub>0,0,0,0,1</sub> |  | 1.4 | 1.4 | 1.4 | 23.5 |
| Ronald Holland II (DET) | 99% | 20.4<br><sub>18,12,15,23,17</sub> | 9.7<br><sub>7,9,7,16,15</sub> |  | 4.5<br><sub>4,2,1,8,2</sub> |  | 1.7<br><sub>2,1,0,1,0</sub> |  | 0.7<br><sub>1,1,0,1,0</sub> |  | 1.0 | 0.6 | 1.0 | 15.8 |
| Ebuka Okorie (DET) | 91% | 14.0<br><sub>16,12,20,13,18</sub> | 7.1<br><sub>14,6,14,8,5</sub> |  | 1.2<br><sub>0,0,4,0,2</sub> |  | 1.3<br><sub>1,1,1,0,4</sub> |  | 0.5<br><sub>2,0,0,0,1</sub> |  | 0.6 | 0.1 | 0.8 | 9.6 |
| Javonte Green (DET) | 99% | 13.6<br><sub>7,9,21,7,5</sub> | 5.3<br><sub>3,6,0,3,2</sub> |  | 2.2<br><sub>0,0,1,0,0</sub> |  | 0.5<br><sub>0,1,0,0,1</sub> |  | 0.7<br><sub>0,2,0,0,0</sub> |  | 0.7 | 0.3 | 0.3 | 8.0 |
| Elijah Harkless (DET) | 48% | 10.9<br><sub>-,-,13,-,-</sub> | 3.8<br><sub>-,-,4,-,-</sub> |  | 1.3<br><sub>-,-,0,-,-</sub> |  | 2.3<br><sub>-,-,2,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.2 | 0.8 | 7.5 |
| Chaz Lanier (DET) | 58% | 9.4<br><sub>-,-,8,-,5</sub> | 3.6<br><sub>-,-,0,-,0</sub> |  | 0.8<br><sub>-,-,0,-,1</sub> |  | 0.5<br><sub>-,-,0,-,0</sub> |  | 0.5<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.1 | 0.2 | 4.8 |
| Isaac Jones (DET) | 48% | 8.5<br><sub>-,-,-,-,9</sub> | 2.9<br><sub>-,-,-,-,4</sub> |  | 2.5<br><sub>-,-,-,-,2</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.6 | 0.4 | 5.8 |
| Zion Williamson (NOP) | 98% | 33.4<br><sub>40,29,-,39,30</sub> | 20.3<br><sub>17,8,-,29,12</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 5.6<br><sub>4,3,-,4,3</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>3,0,-,4,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.4<br><sub>1,0,-,1,0</sub> |  | 1.3 | 0.8 | 2.8 | 28.9 |
| Jeremiah Fears (NOP) | 99% | 31.1<br><sub>37,36,39,32,29</sub> | 14.3<br><sub>12,16,24,15,14</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 4.2<br><sub>3,3,5,5,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 4.6<br><sub>2,5,6,4,6</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.0<br><sub>2,0,2,0,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.4 | 0.5 | 2.8 | 23.1 |
| Michael Porter Jr. (NOP) | 98% | 31.0<br><sub>30,31,28,32,25</sub> | 16.5<br><sub>12,11,11,19,10</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>11,10,9,9,0</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>3,4,1,3,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 2.3<br><sub>0,2,1,1,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.4 | 1.8 | 24.8 |
| Jalen Green (NOP) | 99% | 27.8<br><sub>32,34,35,19,27</sub> | 13.8<br><sub>15,16,19,11,14</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>5,4,0,1,1</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 2.7<br><sub>5,5,1,0,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>3,2,2,1,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.3 | 2.1 | 19.7 |
| Saddiq Bey (NOP) | 100% | 24.7<br><sub>17,26,31,25,23</sub> | 11.9<br><sub>8,13,16,17,16</sub> | 10.5 · – | 4.0<br><sub>2,4,6,8,3</sub> | 3.5 | 1.8<br><sub>0,1,2,2,2</sub> | 1.5 | 1.5<br><sub>1,3,2,2,2</sub> | 1.5 | 0.9 | 0.2 | 0.9 | 17.7 |
| Derik Queen (NOP) | 99% | 19.6<br><sub>24,16,25,15,20</sub> | 8.9<br><sub>8,2,7,8,6</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 6.1<br><sub>10,4,6,5,9</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>1,3,3,2,5</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.9 | 0.9 | 1.9 | 17.2 |
| Herbert Jones (NOP) | 99% | 18.6<br><sub>9,12,17,19,21</sub> | 4.7<br><sub>0,3,5,3,4</sub> |  | 2.0<br><sub>0,1,2,0,5</sub> |  | 1.2<br><sub>1,2,0,0,0</sub> |  | 0.5<br><sub>0,1,1,0,0</sub> |  | 1.1 | 0.4 | 0.8 | 7.9 |
| Trendon Watford (NOP) | 98% | 14.7<br><sub>-,20,22,7,16</sub> | 4.5<br><sub>-,12,5,0,3</sub> |  | 2.9<br><sub>-,3,6,0,2</sub> |  | 1.2<br><sub>-,0,3,0,1</sub> |  | 0.2<br><sub>-,2,0,0,1</sub> |  | 0.4 | 0.3 | 0.9 | 8.6 |
| Yves Missi (NOP) | 99% | 13.1<br><sub>19,23,19,17,6</sub> | 3.9<br><sub>9,7,2,6,2</sub> |  | 4.3<br><sub>9,6,6,6,2</sub> |  | 0.7<br><sub>1,0,4,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.9 | 0.6 | 8.9 |
| Bryce McGowens (NOP) | 91% | 12.8<br><sub>23,14,23,18,7</sub> | 4.3<br><sub>13,2,9,0,0</sub> |  | 1.4<br><sub>3,3,1,2,0</sub> |  | 0.8<br><sub>3,1,1,0,0</sub> |  | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.5 | 6.6 |
| DeAndre Jordan (NOP) | 58% | 12.2<br><sub>-,-,1,17,15</sub> | 2.9<br><sub>-,-,0,2,0</sub> |  | 4.4<br><sub>-,-,0,7,6</sub> |  | 0.6<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.3 | 0.5 | 0.7 | 7.9 |
| Bennedict Mathurin (NOP) | 84% | 11.6<br><sub>-,-,-,-,10</sub> | 5.0<br><sub>-,-,-,-,6</sub> |  | 1.9<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,1</sub> |  | 0.3 | 0.1 | 0.8 | 7.7 |
| Terance Mann (NOP) | 52% | 7.9<br><sub>10,-,-,-,8</sub> | 2.0<br><sub>2,-,-,-,6</sub> |  | 0.9<br><sub>1,-,-,-,1</sub> |  | 0.7<br><sub>0,-,-,-,1</sub> |  | 0.1<br><sub>0,-,-,-,2</sub> |  | 0.3 | 0.1 | 0.3 | 3.6 |
| Karlo Matkovic (NOP) | 64% | 7.4<br><sub>-,-,-,-,3</sub> | 2.6<br><sub>-,-,-,-,2</sub> |  | 1.8<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.3 | 0.3 | 4.8 |

</details>


### WAS @ TOR
Out: Scottie Barnes (TOR), Trayce Jackson-Davis (TOR), Kawhi Leonard (TOR), Justin Champagnie (WAS), Draymond Green (WAS), Moses Moody (WAS), Kristaps Porzingis (WAS), Tristan Vukcevic (WAS), Jamir Watkins (WAS)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 105.4–110.9 | WAS 35% | 2.87 / 1.54 | TOR -5.5 | 216.5 | TOR -7.5 covers 45%; o218.5 45% |
| Expected (weighted by chance each plays) | 105.8–113.6 | WAS 30% | 3.39 / 1.42 | TOR -7.5 | 219.5 | TOR -7.5 covers 51%; o218.5 53% |
| if Immanuel Quickley plays | 104.9–113.8 | WAS 26% | 3.82 / 1.35 | TOR -8.5 | 218.5 | TOR -7.5 covers 54%; o218.5 50% |
| if Kyshawn George plays | 105.8–111.6 | WAS 34% | 2.92 / 1.52 | TOR -5.5 | 217.5 | TOR -7.5 covers 45%; o218.5 47% |
| if Will Riley plays | 105.5–111.3 | WAS 34% | 2.94 / 1.52 | TOR -6.5 | 216.5 | TOR -7.5 covers 46%; o218.5 46% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Immanuel Quickley (TOR) | Questionable | 55% | 31.4 | 20.0 | 3.9 | 7.6 | 2.5 | 1.2 | 0.1 | 1.9 | 31.6 | full tables below |
| Kyshawn George (WAS) | Questionable | 55% | 36.1 | 19.4 | 5.2 | 4.1 | 2.4 | 1.2 | 1.2 | 3.2 | 28.6 | full tables below |
| Nate Bittle (TOR) | Questionable | 55% | 11.0 | 4.3 | 2.5 | 0.6 | 0.5 | 0.3 | 0.7 | 0.5 | 7.4 | small |
| Will Riley (WAS) | Questionable | 55% | 28.4 | 11.9 | 3.2 | 1.9 | 1.3 | 0.9 | 0.3 | 1.6 | 17.0 | full tables below |

<details><summary>WAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Dybantsa | 99% | 38.2<br><sub>37,35,33,34,32</sub> | 21.8<br><sub>10,23,18,25,12</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 7.0<br><sub>9,6,5,3,4</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 4.1<br><sub>6,5,4,5,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>0,1,1,0,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.7 | 3.5 | 32.9 |
| Trae Young | 99% | 36.6<br><sub>37,34,33,34,34</sub> | 22.1<br><sub>21,12,19,13,24</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>3,4,3,5,5</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 10.2<br><sub>9,11,6,10,13</sub> | 7.5<br><sub>o 59% · u 41%</sub> | 2.6<br><sub>5,1,2,1,5</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.2 | 0.2 | 4.4 | 35.3 |
| Alex Sarr | 99% | 32.4<br><sub>28,27,31,32,31</sub> | 16.2<br><sub>11,12,9,24,6</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 7.5<br><sub>9,5,4,10,4</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 2.4<br><sub>2,1,2,0,1</sub> |  | 1.9<br><sub>2,2,3,4,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.9 | 2.3 | 1.8 | 26.1 |
| Bilal Coulibaly | 99% | 27.3<br><sub>17,26,25,19,20</sub> | 9.3<br><sub>2,8,15,0,2</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>2,2,6,1,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>1,0,2,4,2</sub> |  | 1.0<br><sub>0,1,3,0,0</sub> |  | 1.2 | 0.8 | 1.5 | 15.0 |
| Tre Johnson | 99% | 27.0<br><sub>-,13,24,23,18</sub> | 12.5<br><sub>-,3,15,13,7</sub> |  | 2.6<br><sub>-,2,3,2,2</sub> |  | 1.6<br><sub>-,0,3,2,1</sub> |  | 1.9<br><sub>-,1,3,3,1</sub> |  | 0.6 | 0.1 | 1.6 | 16.7 |
| Bub Carrington | 88% | 25.1<br><sub>15,4,6,23,26</sub> | 9.5<br><sub>8,0,0,9,14</sub> |  | 2.9<br><sub>2,1,1,2,4</sub> |  | 3.0<br><sub>0,0,0,5,2</sub> |  | 1.6<br><sub>2,0,0,3,4</sub> |  | 0.6 | 0.2 | 1.8 | 15.4 |
| Khris Middleton | 63% | 20.2<br><sub>13,6,9,-,-</sub> | 7.2<br><sub>2,0,0,-,-</sub> |  | 3.0<br><sub>3,1,1,-,-</sub> |  | 1.8<br><sub>0,0,0,-,-</sub> |  | 0.8<br><sub>0,0,0,-,-</sub> |  | 0.7 | 0.2 | 1.5 | 12.0 |
| John Ukomadu | 52% | 19.6<br><sub>-,-,-,17,14</sub> | 7.8<br><sub>-,-,-,7,8</sub> |  | 6.1<br><sub>-,-,-,6,9</sub> |  | 1.3<br><sub>-,-,-,1,1</sub> |  | 0.8<br><sub>-,-,-,0,2</sub> |  | 1.1 | 0.6 | 1.4 | 15.2 |
| Deandre Ayton | 52% | 18.6<br><sub>-,-,17,15,-</sub> | 6.2<br><sub>-,-,4,8,-</sub> |  | 6.0<br><sub>-,-,5,5,-</sub> |  | 0.9<br><sub>-,-,1,2,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.7 | 0.8 | 13.0 |
| Anthony Gill | 16% | 14.7<br><sub>-,-,-,-,-</sub> | 5.2<br><sub>-,-,-,-,-</sub> |  | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.3 | 0.8 | 8.6 |
| Tre Mann | 52% | 14.2<br><sub>3,-,-,-,9</sub> | 4.8<br><sub>3,-,-,-,3</sub> |  | 1.7<br><sub>0,-,-,-,1</sub> |  | 1.5<br><sub>0,-,-,-,1</sub> |  | 0.6<br><sub>1,-,-,-,1</sub> |  | 0.6 | 0.1 | 0.8 | 8.0 |
| Felix Okpara | 36% | 12.0<br><sub>-,-,-,2,-</sub> | 3.3<br><sub>-,-,-,0,-</sub> |  | 2.6<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.4 | 0.6 | 6.7 |

</details>

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett | 99% | 35.2<br><sub>36,33,29,38,36</sub> | 25.3<br><sub>16,9,19,28,27</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 6.4<br><sub>9,5,3,9,4</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 5.6<br><sub>4,3,3,5,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>0,1,2,1,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.3 | 3.2 | 37.3 |
| Ja'Kobe Walter | 99% | 31.7<br><sub>32,31,21,37,21</sub> | 13.1<br><sub>17,5,5,5,9</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>3,5,0,1,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>2,2,0,3,0</sub> |  | 2.0<br><sub>3,1,1,1,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.4 | 0.2 | 1.1 | 19.4 |
| Collin Murray-Boyles | 91% | 29.8<br><sub>31,35,25,27,30</sub> | 15.9<br><sub>20,22,14,12,14</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 7.6<br><sub>8,11,6,9,13</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>6,4,4,2,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 0.6<br><sub>0,1,1,1,0</sub> | 0.5<br><sub>o 43% · u 57%</sub> | 2.3 | 1.4 | 2.1 | 26.9 |
| Jakob Poeltl | 99% | 27.6<br><sub>-,-,-,24,29</sub> | 14.4<br><sub>-,-,-,5,20</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 9.0<br><sub>-,-,-,9,9</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>-,-,-,0,4</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 1.1 | 1.1 | 1.6 | 25.9 |
| Jamal Shead | 99% | 27.3<br><sub>27,33,23,17,25</sub> | 10.3<br><sub>11,8,14,0,2</sub> |  | 2.4<br><sub>0,5,2,2,3</sub> |  | 7.1<br><sub>5,4,4,4,5</sub> |  | 0.9<br><sub>1,0,1,0,0</sub> |  | 1.2 | 0.2 | 2.0 | 19.8 |
| Allen Graves | 99% | 26.5<br><sub>30,24,29,29,18</sub> | 7.9<br><sub>4,2,3,9,2</sub> |  | 5.7<br><sub>6,4,8,7,5</sub> |  | 1.1<br><sub>1,0,1,0,0</sub> |  | 0.8<br><sub>0,0,0,1,0</sub> |  | 1.0 | 0.4 | 0.8 | 14.8 |
| Jamison Battle | 67% | 25.1<br><sub>22,24,-,-,22</sub> | 12.1<br><sub>10,11,-,-,5</sub> |  | 4.4<br><sub>6,3,-,-,5</sub> |  | 1.0<br><sub>1,0,-,-,0</sub> |  | 2.2<br><sub>2,3,-,-,1</sub> |  | 0.6 | 0.1 | 0.8 | 17.5 |
| Alijah Martin | 97% | 19.3<br><sub>15,16,22,15,17</sub> | 7.2<br><sub>6,3,11,0,6</sub> |  | 3.0<br><sub>5,4,3,1,2</sub> |  | 1.4<br><sub>1,0,1,1,1</sub> |  | 0.8<br><sub>1,1,2,0,2</sub> |  | 0.8 | 0.1 | 1.1 | 11.7 |
| Tyreke Key | 47% | 14.7<br><sub>-,-,18,-,-</sub> | 4.1<br><sub>-,-,3,-,-</sub> |  | 1.9<br><sub>-,-,2,-,-</sub> |  | 1.1<br><sub>-,-,1,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.9 | 0.2 | 0.9 | 7.0 |
| Malachi Smith | 91% | 12.9<br><sub>6,4,15,11,3</sub> | 4.2<br><sub>0,0,3,4,0</sub> |  | 1.7<br><sub>0,0,2,0,0</sub> |  | 1.7<br><sub>0,0,4,1,0</sub> |  | 0.4<br><sub>0,0,1,0,0</sub> |  | 0.6 | 0.1 | 0.5 | 7.6 |
| Kyle Anderson | 58% | 11.5<br><sub>-,-,12,-,3</sub> | 3.4<br><sub>-,-,0,-,0</sub> |  | 2.1<br><sub>-,-,1,-,0</sub> |  | 2.1<br><sub>-,-,2,-,0</sub> |  | 0.0<br><sub>-,-,0,-,0</sub> |  | 0.5 | 0.4 | 0.6 | 7.5 |
| Jaden Bradley | 58% | 9.7<br><sub>-,-,-,-,3</sub> | 3.1<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 5.9 |
| Kevin McCullar Jr. | 11% | 9.2<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 5.9 |

</details>

<details><summary>if Immanuel Quickley plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett (TOR) | 99% | 33.2<br><sub>36,33,29,38,36</sub> | 22.8<br><sub>16,9,19,28,27</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 5.9<br><sub>9,5,3,9,4</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 4.7<br><sub>4,3,3,5,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>0,1,2,1,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.3 | 2.6 | 33.4 |
| Immanuel Quickley (TOR) | 100% | 31.4<br><sub>29,35,21,35,30</sub> | 20.0<br><sub>18,40,12,17,23</sub> | 19.5 · – | 3.9<br><sub>1,3,4,5,4</sub> | 3.5 | 7.6<br><sub>7,6,4,6,10</sub> | 7.5 | 2.5<br><sub>4,4,2,0,3</sub> | 2.5 | 1.2 | 0.1 | 1.9 | 31.6 |
| Ja'Kobe Walter (TOR) | 99% | 28.9<br><sub>32,31,21,37,21</sub> | 10.9<br><sub>17,5,5,5,9</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>3,5,0,1,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>2,2,0,3,0</sub> |  | 1.8<br><sub>3,1,1,1,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.2 | 0.9 | 16.6 |
| Collin Murray-Boyles (TOR) | 91% | 27.6<br><sub>31,35,25,27,30</sub> | 14.1<br><sub>20,22,14,12,14</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 7.0<br><sub>8,11,6,9,13</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 2.9<br><sub>6,4,4,2,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 0.5<br><sub>0,1,1,1,0</sub> | 0.5<br><sub>o 43% · u 57%</sub> | 2.1 | 1.4 | 1.8 | 24.0 |
| Jakob Poeltl (TOR) | 99% | 25.9<br><sub>-,-,-,24,29</sub> | 13.4<br><sub>-,-,-,5,20</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 8.6<br><sub>-,-,-,9,9</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>-,-,-,0,4</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 1.0 | 1.0 | 1.4 | 24.2 |
| Jamal Shead (TOR) | 99% | 23.1<br><sub>27,33,23,17,25</sub> | 7.8<br><sub>11,8,14,0,2</sub> |  | 2.0<br><sub>0,5,2,2,3</sub> |  | 5.9<br><sub>5,4,4,4,5</sub> |  | 0.7<br><sub>1,0,1,0,0</sub> |  | 1.0 | 0.2 | 1.6 | 15.8 |
| Jamison Battle (TOR) | 67% | 22.7<br><sub>22,24,-,-,22</sub> | 10.7<br><sub>10,11,-,-,5</sub> |  | 4.0<br><sub>6,3,-,-,5</sub> |  | 0.9<br><sub>1,0,-,-,0</sub> |  | 1.9<br><sub>2,3,-,-,1</sub> |  | 0.6 | 0.1 | 0.7 | 15.5 |
| Allen Graves (TOR) | 99% | 22.1<br><sub>30,24,29,29,18</sub> | 6.7<br><sub>4,2,3,9,2</sub> |  | 4.8<br><sub>6,4,8,7,5</sub> |  | 0.9<br><sub>1,0,1,0,0</sub> |  | 0.7<br><sub>0,0,0,1,0</sub> |  | 0.9 | 0.3 | 0.7 | 12.3 |
| Alijah Martin (TOR) | 97% | 15.8<br><sub>15,16,22,15,17</sub> | 5.8<br><sub>6,3,11,0,6</sub> |  | 2.5<br><sub>5,4,3,1,2</sub> |  | 1.1<br><sub>1,0,1,1,1</sub> |  | 0.6<br><sub>1,1,2,0,2</sub> |  | 0.6 | 0.1 | 0.9 | 9.3 |
| Tyreke Key (TOR) | 47% | 11.5<br><sub>-,-,18,-,-</sub> | 3.2<br><sub>-,-,3,-,-</sub> |  | 1.5<br><sub>-,-,2,-,-</sub> |  | 0.8<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.8 | 0.2 | 0.7 | 5.6 |
| Malachi Smith (TOR) | 91% | 9.7<br><sub>6,4,15,11,3</sub> | 3.4<br><sub>0,0,3,4,0</sub> |  | 1.3<br><sub>0,0,2,0,0</sub> |  | 1.2<br><sub>0,0,4,1,0</sub> |  | 0.2<br><sub>0,0,1,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 5.9 |
| Kyle Anderson (TOR) | 58% | 7.8<br><sub>-,-,12,-,3</sub> | 2.4<br><sub>-,-,0,-,0</sub> |  | 1.5<br><sub>-,-,1,-,0</sub> |  | 1.5<br><sub>-,-,2,-,0</sub> |  | 0.0<br><sub>-,-,0,-,0</sub> |  | 0.4 | 0.2 | 0.4 | 5.4 |
| Kevin McCullar Jr. (TOR) | 11% | 6.7<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.5 |
| Jaden Bradley (TOR) | 58% | 6.5<br><sub>-,-,-,-,3</sub> | 2.3<br><sub>-,-,-,-,0</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 4.1 |
| AJ Dybantsa (WAS) | 99% | 38.1<br><sub>37,35,33,34,32</sub> | 21.8<br><sub>10,23,18,25,12</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 7.0<br><sub>9,6,5,3,4</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 4.1<br><sub>6,5,4,5,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>0,1,1,0,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.7 | 3.5 | 32.9 |
| Trae Young (WAS) | 99% | 36.7<br><sub>37,34,33,34,34</sub> | 21.9<br><sub>21,12,19,13,24</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>3,4,3,5,5</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 10.2<br><sub>9,11,6,10,13</sub> | 7.5<br><sub>o 59% · u 41%</sub> | 2.6<br><sub>5,1,2,1,5</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.2 | 0.2 | 4.4 | 35.2 |
| Alex Sarr (WAS) | 99% | 32.5<br><sub>28,27,31,32,31</sub> | 16.2<br><sub>11,12,9,24,6</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 7.5<br><sub>9,5,4,10,4</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 2.4<br><sub>2,1,2,0,1</sub> |  | 1.9<br><sub>2,2,3,4,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.9 | 2.3 | 1.8 | 26.1 |
| Bilal Coulibaly (WAS) | 99% | 27.3<br><sub>17,26,25,19,20</sub> | 9.2<br><sub>2,8,15,0,2</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>2,2,6,1,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>1,0,2,4,2</sub> |  | 1.0<br><sub>0,1,3,0,0</sub> |  | 1.2 | 0.8 | 1.6 | 14.9 |
| Tre Johnson (WAS) | 99% | 27.1<br><sub>-,13,24,23,18</sub> | 12.4<br><sub>-,3,15,13,7</sub> |  | 2.6<br><sub>-,2,3,2,2</sub> |  | 1.6<br><sub>-,0,3,2,1</sub> |  | 1.9<br><sub>-,1,3,3,1</sub> |  | 0.6 | 0.1 | 1.6 | 16.7 |
| Bub Carrington (WAS) | 88% | 25.1<br><sub>15,4,6,23,26</sub> | 9.4<br><sub>8,0,0,9,14</sub> |  | 2.9<br><sub>2,1,1,2,4</sub> |  | 3.0<br><sub>0,0,0,5,2</sub> |  | 1.6<br><sub>2,0,0,3,4</sub> |  | 0.6 | 0.2 | 1.8 | 15.4 |
| Khris Middleton (WAS) | 63% | 20.3<br><sub>13,6,9,-,-</sub> | 7.3<br><sub>2,0,0,-,-</sub> |  | 3.0<br><sub>3,1,1,-,-</sub> |  | 1.8<br><sub>0,0,0,-,-</sub> |  | 0.8<br><sub>0,0,0,-,-</sub> |  | 0.7 | 0.2 | 1.5 | 12.1 |
| John Ukomadu (WAS) | 52% | 19.6<br><sub>-,-,-,17,14</sub> | 7.7<br><sub>-,-,-,7,8</sub> |  | 6.1<br><sub>-,-,-,6,9</sub> |  | 1.2<br><sub>-,-,-,1,1</sub> |  | 0.8<br><sub>-,-,-,0,2</sub> |  | 1.1 | 0.6 | 1.4 | 15.0 |
| Deandre Ayton (WAS) | 52% | 18.7<br><sub>-,-,17,15,-</sub> | 6.2<br><sub>-,-,4,8,-</sub> |  | 6.0<br><sub>-,-,5,5,-</sub> |  | 0.9<br><sub>-,-,1,2,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.7 | 0.8 | 13.1 |
| Anthony Gill (WAS) | 16% | 14.7<br><sub>-,-,-,-,-</sub> | 5.3<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.3 | 0.8 | 8.7 |
| Tre Mann (WAS) | 52% | 14.1<br><sub>3,-,-,-,9</sub> | 4.8<br><sub>3,-,-,-,3</sub> |  | 1.7<br><sub>0,-,-,-,1</sub> |  | 1.6<br><sub>0,-,-,-,1</sub> |  | 0.6<br><sub>1,-,-,-,1</sub> |  | 0.6 | 0.1 | 0.8 | 8.0 |
| Felix Okpara (WAS) | 36% | 12.1<br><sub>-,-,-,2,-</sub> | 3.2<br><sub>-,-,-,0,-</sub> |  | 2.7<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.4 | 0.6 | 6.6 |

</details>

<details><summary>if Kyshawn George plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett (TOR) | 99% | 35.2<br><sub>36,33,29,38,36</sub> | 25.4<br><sub>16,9,19,28,27</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 6.4<br><sub>9,5,3,9,4</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 5.6<br><sub>4,3,3,5,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>0,1,2,1,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.3 | 3.2 | 37.4 |
| Ja'Kobe Walter (TOR) | 99% | 31.7<br><sub>32,31,21,37,21</sub> | 13.1<br><sub>17,5,5,5,9</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>3,5,0,1,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>2,2,0,3,0</sub> |  | 2.0<br><sub>3,1,1,1,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.4 | 0.2 | 1.1 | 19.4 |
| Collin Murray-Boyles (TOR) | 91% | 29.9<br><sub>31,35,25,27,30</sub> | 16.0<br><sub>20,22,14,12,14</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 7.6<br><sub>8,11,6,9,13</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>6,4,4,2,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 0.6<br><sub>0,1,1,1,0</sub> | 0.5<br><sub>o 43% · u 57%</sub> | 2.3 | 1.4 | 2.1 | 27.0 |
| Jakob Poeltl (TOR) | 99% | 27.5<br><sub>-,-,-,24,29</sub> | 14.4<br><sub>-,-,-,5,20</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 9.0<br><sub>-,-,-,9,9</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>-,-,-,0,4</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 1.1 | 1.1 | 1.6 | 26.0 |
| Jamal Shead (TOR) | 99% | 27.3<br><sub>27,33,23,17,25</sub> | 10.3<br><sub>11,8,14,0,2</sub> |  | 2.4<br><sub>0,5,2,2,3</sub> |  | 7.1<br><sub>5,4,4,4,5</sub> |  | 0.9<br><sub>1,0,1,0,0</sub> |  | 1.2 | 0.2 | 2.0 | 19.8 |
| Allen Graves (TOR) | 99% | 26.5<br><sub>30,24,29,29,18</sub> | 7.9<br><sub>4,2,3,9,2</sub> |  | 5.7<br><sub>6,4,8,7,5</sub> |  | 1.1<br><sub>1,0,1,0,0</sub> |  | 0.8<br><sub>0,0,0,1,0</sub> |  | 1.1 | 0.4 | 0.8 | 14.8 |
| Jamison Battle (TOR) | 67% | 25.0<br><sub>22,24,-,-,22</sub> | 12.0<br><sub>10,11,-,-,5</sub> |  | 4.4<br><sub>6,3,-,-,5</sub> |  | 1.0<br><sub>1,0,-,-,0</sub> |  | 2.1<br><sub>2,3,-,-,1</sub> |  | 0.6 | 0.1 | 0.8 | 17.4 |
| Alijah Martin (TOR) | 97% | 19.4<br><sub>15,16,22,15,17</sub> | 7.3<br><sub>6,3,11,0,6</sub> |  | 3.0<br><sub>5,4,3,1,2</sub> |  | 1.4<br><sub>1,0,1,1,1</sub> |  | 0.8<br><sub>1,1,2,0,2</sub> |  | 0.8 | 0.1 | 1.1 | 11.8 |
| Tyreke Key (TOR) | 47% | 14.7<br><sub>-,-,18,-,-</sub> | 4.1<br><sub>-,-,3,-,-</sub> |  | 1.8<br><sub>-,-,2,-,-</sub> |  | 1.1<br><sub>-,-,1,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.9 | 0.2 | 0.9 | 7.1 |
| Malachi Smith (TOR) | 91% | 12.9<br><sub>6,4,15,11,3</sub> | 4.2<br><sub>0,0,3,4,0</sub> |  | 1.7<br><sub>0,0,2,0,0</sub> |  | 1.7<br><sub>0,0,4,1,0</sub> |  | 0.4<br><sub>0,0,1,0,0</sub> |  | 0.6 | 0.1 | 0.5 | 7.6 |
| Kyle Anderson (TOR) | 58% | 11.5<br><sub>-,-,12,-,3</sub> | 3.4<br><sub>-,-,0,-,0</sub> |  | 2.1<br><sub>-,-,1,-,0</sub> |  | 2.1<br><sub>-,-,2,-,0</sub> |  | 0.0<br><sub>-,-,0,-,0</sub> |  | 0.5 | 0.4 | 0.6 | 7.6 |
| Jaden Bradley (TOR) | 58% | 9.7<br><sub>-,-,-,-,3</sub> | 3.2<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 5.9 |
| Kevin McCullar Jr. (TOR) | 11% | 9.2<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 5.9 |
| AJ Dybantsa (WAS) | 99% | 37.2<br><sub>37,35,33,34,32</sub> | 19.5<br><sub>10,23,18,25,12</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 6.9<br><sub>9,6,5,3,4</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>6,5,4,5,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.2<br><sub>0,1,1,0,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.7 | 3.2 | 30.1 |
| Trae Young (WAS) | 99% | 36.5<br><sub>37,34,33,34,34</sub> | 20.2<br><sub>21,12,19,13,24</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>3,4,3,5,5</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 9.7<br><sub>9,11,6,10,13</sub> | 7.5<br><sub>o 59% · u 41%</sub> | 2.5<br><sub>5,1,2,1,5</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.3 | 0.2 | 3.9 | 32.9 |
| Kyshawn George (WAS) | 100% | 36.1<br><sub>33,37,35,-,-</sub> | 19.4<br><sub>18,23,26,-,-</sub> | 16.5 · – | 5.2<br><sub>3,5,2,-,-</sub> | 4.5 | 4.1<br><sub>1,3,5,-,-</sub> | 3.5 | 2.4<br><sub>3,2,3,-,-</sub> | 2.5 | 1.2 | 1.2 | 3.2 | 28.6 |
| Alex Sarr (WAS) | 99% | 31.5<br><sub>28,27,31,32,31</sub> | 13.0<br><sub>11,12,9,24,6</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 7.4<br><sub>9,5,4,10,4</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>2,1,2,0,1</sub> |  | 1.6<br><sub>2,2,3,4,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 2.3 | 1.5 | 22.4 |
| Bilal Coulibaly (WAS) | 99% | 25.3<br><sub>17,26,25,19,20</sub> | 7.8<br><sub>2,8,15,0,2</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>2,2,6,1,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>1,0,2,4,2</sub> |  | 0.8<br><sub>0,1,3,0,0</sub> |  | 1.1 | 0.8 | 1.2 | 12.9 |
| Tre Johnson (WAS) | 99% | 22.2<br><sub>-,13,24,23,18</sub> | 9.4<br><sub>-,3,15,13,7</sub> |  | 2.1<br><sub>-,2,3,2,2</sub> |  | 1.2<br><sub>-,0,3,2,1</sub> |  | 1.5<br><sub>-,1,3,3,1</sub> |  | 0.5 | 0.1 | 1.2 | 12.8 |
| Bub Carrington (WAS) | 88% | 21.9<br><sub>15,4,6,23,26</sub> | 7.6<br><sub>8,0,0,9,14</sub> |  | 2.5<br><sub>2,1,1,2,4</sub> |  | 2.4<br><sub>0,0,0,5,2</sub> |  | 1.2<br><sub>2,0,0,3,4</sub> |  | 0.6 | 0.2 | 1.4 | 12.6 |
| Khris Middleton (WAS) | 63% | 16.4<br><sub>13,6,9,-,-</sub> | 5.3<br><sub>2,0,0,-,-</sub> |  | 2.5<br><sub>3,1,1,-,-</sub> |  | 1.3<br><sub>0,0,0,-,-</sub> |  | 0.5<br><sub>0,0,0,-,-</sub> |  | 0.6 | 0.1 | 1.2 | 9.1 |
| John Ukomadu (WAS) | 52% | 15.5<br><sub>-,-,-,17,14</sub> | 5.7<br><sub>-,-,-,7,8</sub> |  | 4.5<br><sub>-,-,-,6,9</sub> |  | 0.9<br><sub>-,-,-,1,1</sub> |  | 0.5<br><sub>-,-,-,0,2</sub> |  | 0.9 | 0.5 | 1.0 | 11.1 |
| Deandre Ayton (WAS) | 52% | 15.3<br><sub>-,-,17,15,-</sub> | 4.9<br><sub>-,-,4,8,-</sub> |  | 4.8<br><sub>-,-,5,5,-</sub> |  | 0.7<br><sub>-,-,1,2,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.6 | 0.7 | 10.3 |
| Anthony Gill (WAS) | 16% | 11.5<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.6 | 6.6 |
| Tre Mann (WAS) | 52% | 9.6<br><sub>3,-,-,-,9</sub> | 3.4<br><sub>3,-,-,-,3</sub> |  | 1.1<br><sub>0,-,-,-,1</sub> |  | 1.0<br><sub>0,-,-,-,1</sub> |  | 0.3<br><sub>1,-,-,-,1</sub> |  | 0.4 | 0.1 | 0.6 | 5.5 |
| Felix Okpara (WAS) | 36% | 7.7<br><sub>-,-,-,2,-</sub> | 2.5<br><sub>-,-,-,0,-</sub> |  | 1.6<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.4 | 4.5 |

</details>

<details><summary>if Will Riley plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett (TOR) | 99% | 35.1<br><sub>36,33,29,38,36</sub> | 25.5<br><sub>16,9,19,28,27</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 6.4<br><sub>9,5,3,9,4</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 5.6<br><sub>4,3,3,5,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>0,1,2,1,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.3 | 3.2 | 37.5 |
| Ja'Kobe Walter (TOR) | 99% | 31.8<br><sub>32,31,21,37,21</sub> | 13.1<br><sub>17,5,5,5,9</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>3,5,0,1,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>2,2,0,3,0</sub> |  | 2.0<br><sub>3,1,1,1,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.4 | 0.2 | 1.1 | 19.5 |
| Collin Murray-Boyles (TOR) | 91% | 29.9<br><sub>31,35,25,27,30</sub> | 15.9<br><sub>20,22,14,12,14</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 7.6<br><sub>8,11,6,9,13</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>6,4,4,2,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 0.6<br><sub>0,1,1,1,0</sub> | 0.5<br><sub>o 43% · u 57%</sub> | 2.3 | 1.5 | 2.1 | 26.9 |
| Jakob Poeltl (TOR) | 99% | 27.5<br><sub>-,-,-,24,29</sub> | 14.4<br><sub>-,-,-,5,20</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 9.0<br><sub>-,-,-,9,9</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>-,-,-,0,4</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 1.1 | 1.1 | 1.6 | 25.9 |
| Jamal Shead (TOR) | 99% | 27.4<br><sub>27,33,23,17,25</sub> | 10.3<br><sub>11,8,14,0,2</sub> |  | 2.4<br><sub>0,5,2,2,3</sub> |  | 7.1<br><sub>5,4,4,4,5</sub> |  | 0.9<br><sub>1,0,1,0,0</sub> |  | 1.2 | 0.2 | 2.0 | 19.8 |
| Allen Graves (TOR) | 99% | 26.5<br><sub>30,24,29,29,18</sub> | 7.9<br><sub>4,2,3,9,2</sub> |  | 5.7<br><sub>6,4,8,7,5</sub> |  | 1.1<br><sub>1,0,1,0,0</sub> |  | 0.8<br><sub>0,0,0,1,0</sub> |  | 1.0 | 0.4 | 0.8 | 14.8 |
| Jamison Battle (TOR) | 67% | 25.0<br><sub>22,24,-,-,22</sub> | 12.1<br><sub>10,11,-,-,5</sub> |  | 4.3<br><sub>6,3,-,-,5</sub> |  | 1.0<br><sub>1,0,-,-,0</sub> |  | 2.2<br><sub>2,3,-,-,1</sub> |  | 0.6 | 0.1 | 0.8 | 17.4 |
| Alijah Martin (TOR) | 97% | 19.4<br><sub>15,16,22,15,17</sub> | 7.3<br><sub>6,3,11,0,6</sub> |  | 3.1<br><sub>5,4,3,1,2</sub> |  | 1.4<br><sub>1,0,1,1,1</sub> |  | 0.8<br><sub>1,1,2,0,2</sub> |  | 0.8 | 0.1 | 1.1 | 11.8 |
| Tyreke Key (TOR) | 47% | 14.7<br><sub>-,-,18,-,-</sub> | 4.0<br><sub>-,-,3,-,-</sub> |  | 1.9<br><sub>-,-,2,-,-</sub> |  | 1.1<br><sub>-,-,1,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.9 | 0.2 | 0.9 | 7.1 |
| Malachi Smith (TOR) | 91% | 12.9<br><sub>6,4,15,11,3</sub> | 4.2<br><sub>0,0,3,4,0</sub> |  | 1.7<br><sub>0,0,2,0,0</sub> |  | 1.7<br><sub>0,0,4,1,0</sub> |  | 0.4<br><sub>0,0,1,0,0</sub> |  | 0.6 | 0.1 | 0.5 | 7.6 |
| Kyle Anderson (TOR) | 58% | 11.5<br><sub>-,-,12,-,3</sub> | 3.3<br><sub>-,-,0,-,0</sub> |  | 2.1<br><sub>-,-,1,-,0</sub> |  | 2.1<br><sub>-,-,2,-,0</sub> |  | 0.0<br><sub>-,-,0,-,0</sub> |  | 0.6 | 0.4 | 0.6 | 7.5 |
| Jaden Bradley (TOR) | 58% | 9.6<br><sub>-,-,-,-,3</sub> | 3.1<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 5.9 |
| Kevin McCullar Jr. (TOR) | 11% | 8.9<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 5.7 |
| AJ Dybantsa (WAS) | 99% | 37.7<br><sub>37,35,33,34,32</sub> | 20.7<br><sub>10,23,18,25,12</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 7.1<br><sub>9,6,5,3,4</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>6,5,4,5,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>0,1,1,0,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.7 | 3.5 | 31.6 |
| Trae Young (WAS) | 99% | 36.1<br><sub>37,34,33,34,34</sub> | 21.3<br><sub>21,12,19,13,24</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>3,4,3,5,5</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 10.0<br><sub>9,11,6,10,13</sub> | 7.5<br><sub>o 59% · u 41%</sub> | 2.6<br><sub>5,1,2,1,5</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.2 | 0.2 | 4.2 | 34.3 |
| Alex Sarr (WAS) | 99% | 32.1<br><sub>28,27,31,32,31</sub> | 14.8<br><sub>11,12,9,24,6</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 7.4<br><sub>9,5,4,10,4</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>2,1,2,0,1</sub> |  | 1.8<br><sub>2,2,3,4,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.9 | 2.4 | 1.7 | 24.4 |
| Will Riley (WAS) | 100% | 28.4<br><sub>22,26,26,42,22</sub> | 11.9<br><sub>4,13,6,24,6</sub> |  | 3.2<br><sub>1,4,1,9,2</sub> |  | 1.9<br><sub>0,2,3,2,3</sub> |  | 1.3<br><sub>0,1,1,4,1</sub> |  | 0.9 | 0.3 | 1.6 | 17.0 |
| Bilal Coulibaly (WAS) | 99% | 25.4<br><sub>17,26,25,19,20</sub> | 8.0<br><sub>2,8,15,0,2</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>2,2,6,1,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>1,0,2,4,2</sub> |  | 0.8<br><sub>0,1,3,0,0</sub> |  | 1.1 | 0.8 | 1.3 | 13.2 |
| Tre Johnson (WAS) | 99% | 23.4<br><sub>-,13,24,23,18</sub> | 10.3<br><sub>-,3,15,13,7</sub> |  | 2.3<br><sub>-,2,3,2,2</sub> |  | 1.4<br><sub>-,0,3,2,1</sub> |  | 1.6<br><sub>-,1,3,3,1</sub> |  | 0.5 | 0.1 | 1.4 | 13.9 |
| Bub Carrington (WAS) | 88% | 21.9<br><sub>15,4,6,23,26</sub> | 8.2<br><sub>8,0,0,9,14</sub> |  | 2.5<br><sub>2,1,1,2,4</sub> |  | 2.6<br><sub>0,0,0,5,2</sub> |  | 1.3<br><sub>2,0,0,3,4</sub> |  | 0.6 | 0.2 | 1.5 | 13.3 |
| Khris Middleton (WAS) | 63% | 17.6<br><sub>13,6,9,-,-</sub> | 5.9<br><sub>2,0,0,-,-</sub> |  | 2.7<br><sub>3,1,1,-,-</sub> |  | 1.5<br><sub>0,0,0,-,-</sub> |  | 0.6<br><sub>0,0,0,-,-</sub> |  | 0.6 | 0.1 | 1.3 | 10.1 |
| Deandre Ayton (WAS) | 52% | 16.0<br><sub>-,-,17,15,-</sub> | 5.3<br><sub>-,-,4,8,-</sub> |  | 5.2<br><sub>-,-,5,5,-</sub> |  | 0.7<br><sub>-,-,1,2,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.6 | 0.8 | 11.2 |
| John Ukomadu (WAS) | 52% | 15.4<br><sub>-,-,-,17,14</sub> | 5.7<br><sub>-,-,-,7,8</sub> |  | 4.7<br><sub>-,-,-,6,9</sub> |  | 0.9<br><sub>-,-,-,1,1</sub> |  | 0.5<br><sub>-,-,-,0,2</sub> |  | 0.9 | 0.6 | 1.1 | 11.4 |
| Anthony Gill (WAS) | 16% | 13.9<br><sub>-,-,-,-,-</sub> | 5.0<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.7 | 8.3 |
| Tre Mann (WAS) | 52% | 10.9<br><sub>3,-,-,-,9</sub> | 4.0<br><sub>3,-,-,-,3</sub> |  | 1.4<br><sub>0,-,-,-,1</sub> |  | 1.2<br><sub>0,-,-,-,1</sub> |  | 0.4<br><sub>1,-,-,-,1</sub> |  | 0.5 | 0.1 | 0.6 | 6.6 |
| Felix Okpara (WAS) | 36% | 9.4<br><sub>-,-,-,2,-</sub> | 2.8<br><sub>-,-,-,0,-</sub> |  | 2.0<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.3 | 0.5 | 5.4 |

</details>


### BOS @ CHI
Out: Jalen Smith (CHI)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nic Claxton PTS under 9.5 | BOS @ CHI | draftkings | 1.88 | 1.87 | 1.55 | 64.4% | 49.6% | 53.4% | +0.6% | +21.4% | 0.2% |
| Neemias Queta PA under 14.5 | BOS @ CHI | draftkings | 1.84 | 1.84 | 1.54 | 65.0% | 50.8% | 54.4% | +0.2% | +19.6% | 0.1% |
| Nic Claxton PA under 11.5 | BOS @ CHI | draftkings | 1.87 | 1.87 | 1.57 | 63.9% | 50.0% | 53.5% | +0.1% | +19.4% | 0.0% |
| Paul George 3PM under 2.5 | BOS @ CHI | draftkings | 2.31 | 2.31 | 1.94 | 51.6% | 40.5% | 43.3% | +0.0% | +19.1% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.8–110.5 | BOS 70% | 1.43 / 3.33 | CHI +7.5 | 227.5 | CHI +12.5 covers 64%; o226.5 53% |
| Expected (weighted by chance each plays) | 118.0–110.8 | BOS 70% | 1.43 / 3.31 | CHI +7.5 | 228.5 | CHI +12.5 covers 65%; o226.5 55% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Carter (BOS) | Questionable | 55% | 6.9 | 3.2 | 1.4 | 1.1 | 0.2 | 0.3 | 0.1 | 0.5 | 5.7 | small |

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 33.5<br><sub>30,36,41,30,34</sub> | 27.2<br><sub>35,35,26,30,22</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 7.6<br><sub>6,9,6,4,4</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 6.4<br><sub>11,4,4,9,7</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>7,4,2,5,2</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.5 | 3.0 | 41.1 |
| Derrick White | 98% | 29.6<br><sub>27,36,38,23,33</sub> | 13.7<br><sub>11,16,15,20,12</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>6,5,9,6,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>5,7,6,2,7</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>3,3,1,2,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.8 | 1.2 | 22.1 |
| Paul George | 91% | 29.5<br><sub>22,32,43,25,35</sub> | 17.3<br><sub>23,30,21,6,20</sub> | 18.5 · –<br><sub>o 46% · u 54%</sub> | 4.7<br><sub>1,4,3,3,8</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>1,2,1,2,6</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>5,6,3,2,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.7 | 0.4 | 1.9 | 25.2 |
| Payton Pritchard | 91% | 28.2<br><sub>31,31,30,27,34</sub> | 14.2<br><sub>16,12,11,19,28</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>2,2,4,2,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 4.2<br><sub>6,4,2,6,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>2,2,1,3,7</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.1 | 1.2 | 21.4 |
| Neemias Queta | 99% | 22.8<br><sub>12,-,27,28,23</sub> | 10.8<br><sub>2,-,17,15,16</sub> | 12.5 · –<br><sub>o 44% · u 56%</sub> | 7.9<br><sub>5,-,16,9,7</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>3,-,2,3,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.3<br><sub>0,-,3,1,0</sub> |  | 0.6 | 1.1 | 1.4 | 20.7 |
| Baylor Scheierman | 91% | 19.1<br><sub>-,18,28,16,16</sub> | 7.2<br><sub>-,2,6,13,7</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>-,9,4,4,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>-,1,1,1,4</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>-,0,2,3,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.8 | 0.1 | 0.7 | 13.1 |
| Mitchell Robinson | 99% | 18.9<br><sub>18,26,24,14,20</sub> | 5.4<br><sub>4,12,4,0,10</sub> | 5.5 · –<br><sub>o 46% · u 54%</sub> | 7.3<br><sub>7,11,11,6,6</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 0.8<br><sub>0,4,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.0 | 0.7 | 13.4 |
| Sam Hauser | 99% | 18.1<br><sub>24,13,16,15,17</sub> | 6.5<br><sub>14,3,0,3,6</sub> |  | 2.6<br><sub>3,0,2,1,2</sub> |  | 1.1<br><sub>1,4,2,0,1</sub> |  | 1.2<br><sub>3,1,0,1,2</sub> |  | 0.5 | 0.2 | 0.3 | 10.2 |
| Jordan Walsh | 96% | 15.2<br><sub>17,19,15,19,18</sub> | 5.5<br><sub>8,2,7,10,8</sub> |  | 3.1<br><sub>1,4,6,7,3</sub> |  | 0.7<br><sub>1,1,2,1,1</sub> |  | 0.7<br><sub>2,0,1,2,2</sub> |  | 0.6 | 0.3 | 0.3 | 9.3 |
| Luka Garza | 71% | 10.2<br><sub>18,20,-,7,5</sub> | 5.0<br><sub>10,6,-,10,3</sub> |  | 2.3<br><sub>5,3,-,5,1</sub> |  | 0.9<br><sub>5,0,-,1,1</sub> |  | 0.5<br><sub>2,2,-,1,1</sub> |  | 0.3 | 0.3 | 0.4 | 8.2 |
| Hugo Gonzalez | 96% | 9.3<br><sub>29,9,4,12,5</sub> | 2.9<br><sub>15,0,0,3,2</sub> |  | 1.9<br><sub>3,5,0,0,1</sub> |  | 0.5<br><sub>2,0,0,0,0</sub> |  | 0.2<br><sub>2,0,0,1,0</sub> |  | 0.4 | 0.2 | 0.4 | 5.3 |
| Mike Conley | 48% | 8.6<br><sub>-,-,-,7,-</sub> | 3.0<br><sub>-,-,-,0,-</sub> |  | 1.0<br><sub>-,-,-,1,-</sub> |  | 1.8<br><sub>-,-,-,2,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.1 | 0.4 | 5.9 |
| Ron Harper Jr. | 52% | 6.9<br><sub>12,-,-,7,-</sub> | 2.7<br><sub>6,-,-,0,-</sub> |  | 0.9<br><sub>1,-,-,1,-</sub> |  | 0.4<br><sub>0,-,-,1,-</sub> |  | 0.3<br><sub>2,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.0 |
| Chris Cenac Jr. | 38% | 6.1<br><sub>-,-,-,5,-</sub> | 2.6<br><sub>-,-,-,2,-</sub> |  | 1.9<br><sub>-,-,-,2,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.9 |
| Dillon Mitchell | 52% | 6.0<br><sub>-,-,-,7,-</sub> | 5.0<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,3,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.1 | 0.2 | 0.4 | 6.8 |
| Amari Williams | 35% | 5.3<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 3.5 |

</details>

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Norman Powell | 99% | 28.2<br><sub>26,36,23,31,27</sub> | 18.2<br><sub>16,40,12,21,17</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>4,2,0,1,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>0,3,4,0,0</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 2.0<br><sub>2,3,2,1,3</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.8 | 0.2 | 1.9 | 22.7 |
| Josh Giddey | 99% | 27.8<br><sub>24,35,23,32,30</sub> | 10.7<br><sub>2,14,5,11,15</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>4,10,7,8,11</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 7.6<br><sub>6,14,7,9,12</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.3<br><sub>0,2,1,0,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.4 | 2.6 | 24.9 |
| Matas Buzelis | 99% | 26.8<br><sub>25,31,22,27,32</sub> | 13.3<br><sub>19,14,12,15,14</sub> | 14.5 · –<br><sub>o 45% · u 55%</sub> | 5.0<br><sub>3,8,4,7,10</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>0,4,2,6,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>3,2,2,1,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.5 | 0.9 | 1.8 | 20.2 |
| Isaac Okoro | 99% | 22.7<br><sub>24,25,21,27,22</sub> | 7.5<br><sub>2,3,12,3,6</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>4,3,1,1,0</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>0,1,1,1,2</sub> |  | 0.9<br><sub>0,1,2,1,0</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 0.6 | 0.3 | 0.7 | 11.2 |
| Nic Claxton | 99% | 22.1<br><sub>22,32,20,35,27</sub> | 8.5<br><sub>6,17,9,18,12</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 5.6<br><sub>4,9,9,15,10</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>1,3,3,1,5</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.8 | 1.0 | 15.9 |
| Caleb Wilson | 98% | 21.1<br><sub>-,-,-,22,19</sub> | 10.8<br><sub>-,-,-,8,8</sub> |  | 4.0<br><sub>-,-,-,4,4</sub> |  | 1.4<br><sub>-,-,-,2,2</sub> |  | 1.2<br><sub>-,-,-,0,2</sub> |  | 0.8 | 0.6 | 1.6 | 16.2 |
| Tre Jones | 99% | 19.6<br><sub>21,20,22,24,21</sub> | 11.3<br><sub>23,12,15,15,13</sub> |  | 2.3<br><sub>1,5,2,5,1</sub> |  | 3.9<br><sub>5,4,6,4,2</sub> |  | 0.4<br><sub>1,1,0,0,1</sub> |  | 0.7 | 0.1 | 1.3 | 17.5 |
| Buddy Hield | 98% | 17.1<br><sub>18,13,20,17,23</sub> | 8.0<br><sub>3,0,25,8,12</sub> |  | 2.3<br><sub>4,2,4,1,1</sub> |  | 1.6<br><sub>3,2,3,1,3</sub> |  | 1.4<br><sub>1,0,7,2,3</sub> |  | 0.6 | 0.2 | 0.9 | 11.9 |
| Zach Collins | 76% | 12.8<br><sub>16,5,21,12,18</sub> | 4.8<br><sub>6,2,11,0,6</sub> |  | 3.3<br><sub>1,2,3,5,4</sub> |  | 1.3<br><sub>0,0,3,3,2</sub> |  | 0.5<br><sub>2,0,3,0,2</sub> |  | 0.3 | 0.3 | 0.6 | 9.4 |
| Patrick Williams | 98% | 12.7<br><sub>27,18,-,-,6</sub> | 4.7<br><sub>8,9,-,-,6</sub> |  | 2.0<br><sub>6,4,-,-,1</sub> |  | 0.9<br><sub>5,0,-,-,1</sub> |  | 0.6<br><sub>2,3,-,-,2</sub> |  | 0.4 | 0.2 | 0.6 | 7.5 |
| Noa Essengue | 99% | 12.0<br><sub>-,14,-,12,16</sub> | 5.2<br><sub>-,9,-,7,2</sub> |  | 2.3<br><sub>-,5,-,2,1</sub> |  | 0.6<br><sub>-,0,-,0,0</sub> |  | 0.5<br><sub>-,1,-,0,0</sub> |  | 0.4 | 0.2 | 0.6 | 8.0 |
| Leonard Miller | 52% | 9.1<br><sub>21,9,20,-,-</sub> | 4.5<br><sub>15,2,14,-,-</sub> |  | 2.3<br><sub>4,2,7,-,-</sub> |  | 0.6<br><sub>2,1,0,-,-</sub> |  | 0.3<br><sub>1,0,1,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 7.4 |
| Jaylin Sellers | 88% | 8.1<br><sub>-,-,21,-,-</sub> | 3.8<br><sub>-,-,11,-,-</sub> |  | 0.8<br><sub>-,-,2,-,-</sub> |  | 1.2<br><sub>-,-,3,-,-</sub> |  | 0.4<br><sub>-,-,2,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 5.8 |
| Jordan Hawkins | 72% | 7.8<br><sub>10,-,7,-,-</sub> | 3.5<br><sub>4,-,7,-,-</sub> |  | 0.9<br><sub>0,-,2,-,-</sub> |  | 0.6<br><sub>1,-,2,-,-</sub> |  | 0.4<br><sub>0,-,1,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.0 |
| Tobe Awaka | 52% | 6.9<br><sub>-,-,7,-,-</sub> | 2.2<br><sub>-,-,6,-,-</sub> |  | 2.2<br><sub>-,-,2,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.4 | 0.3 | 4.8 |
| Dailyn Swain | 52% | 6.2<br><sub>8,-,8,-,-</sub> | 2.4<br><sub>3,-,2,-,-</sub> |  | 0.8<br><sub>0,-,0,-,-</sub> |  | 1.0<br><sub>1,-,2,-,-</sub> |  | 0.1<br><sub>0,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 4.2 |

</details>


### PHI @ PHX
Out: Dillon Brooks (PHX), Mark Williams (PHX), Ariel Hukporti (PHI)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Miles Bridges AST over 2.5 (3+) | PHI @ PHX | draftkings | 2.15 | 2.13 | 1.76 | 56.9% | 43.6% | 47.0% | +1.0% | +22.4% | 0.2% |
| Khaman Maluach PTS under 8.5 | PHI @ PHX | draftkings | 1.88 | 1.87 | 1.55 | 64.7% | 49.8% | 53.6% | +0.6% | +21.5% | 0.2% |
| Khaman Maluach PRA under 17.5 | PHI @ PHX | draftkings | 1.86 | 1.86 | 1.55 | 64.4% | 50.2% | 53.8% | +0.2% | +20.0% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.7–112.7 | PHI 44% | 2.26 / 1.80 | PHX -2.5 | 223.5 | PHX -3.5 covers 46%; o220.5 56% |
| Expected (weighted by chance each plays) | 111.3–112.5 | PHI 47% | 2.14 / 1.87 | PHX -1.5 | 223.5 | PHX -3.5 covers 44%; o220.5 57% |
| if Jaylen Brown plays | 111.6–112.5 | PHI 48% | 2.10 / 1.91 | PHX -1.5 | 223.5 | PHX -3.5 covers 43%; o220.5 58% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaylen Brown (PHI) | Day-To-Day | 70% | 28.5 | 17.6 | 4.9 | 3.0 | 1.4 | 0.9 | 0.3 | 2.2 | 25.4 | full tables below |

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 98% | 34.0<br><sub>36,31,37,39,23</sub> | 24.0<br><sub>18,17,29,39,18</sub> | 26.5 · –<br><sub>o 42% · u 58%</sub> | 3.4<br><sub>1,6,4,5,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 5.2<br><sub>3,2,4,8,9</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>1,0,2,7,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.5 | 2.1 | 32.6 |
| VJ Edgecombe | 99% | 32.8<br><sub>37,29,31,37,30</sub> | 13.4<br><sub>9,7,21,16,16</sub> | 14.5 · –<br><sub>o 45% · u 55%</sub> | 5.0<br><sub>7,1,6,5,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 4.3<br><sub>5,3,4,4,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>0,1,1,4,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.3 | 0.4 | 1.6 | 22.7 |
| LeBron James | 99% | 31.3<br><sub>34,-,32,-,23</sub> | 17.5<br><sub>21,-,24,-,16</sub> |  | 5.9<br><sub>5,-,12,-,10</sub> |  | 6.2<br><sub>9,-,6,-,11</sub> |  | 1.6<br><sub>5,-,2,-,3</sub> |  | 1.1 | 0.4 | 2.6 | 29.6 |
| Joel Embiid | 99% | 30.4<br><sub>-,-,-,31,28</sub> | 22.2<br><sub>-,-,-,16,18</sub> |  | 8.1<br><sub>-,-,-,10,11</sub> |  | 4.2<br><sub>-,-,-,4,1</sub> |  | 0.9<br><sub>-,-,-,1,0</sub> |  | 0.8 | 0.9 | 2.8 | 34.5 |
| Anfernee Simons | 99% | 20.9<br><sub>14,26,18,20,26</sub> | 9.1<br><sub>5,12,9,17,5</sub> |  | 1.8<br><sub>0,2,1,4,2</sub> |  | 1.4<br><sub>0,2,4,1,3</sub> |  | 1.6<br><sub>1,2,3,5,1</sub> |  | 0.5 | 0.1 | 0.8 | 12.4 |
| Dominick Barlow | 93% | 20.3<br><sub>14,13,23,26,29</sub> | 7.1<br><sub>4,4,10,6,22</sub> |  | 3.9<br><sub>2,1,4,4,3</sub> |  | 0.8<br><sub>0,0,0,1,2</sub> |  | 0.2<br><sub>0,0,0,0,2</sub> |  | 0.8 | 0.7 | 0.8 | 11.8 |
| Dean Wade | 93% | 19.9<br><sub>21,23,22,21,15</sub> | 3.7<br><sub>6,6,5,5,6</sub> |  | 3.1<br><sub>1,5,4,3,2</sub> |  | 1.1<br><sub>1,2,3,0,0</sub> |  | 0.5<br><sub>2,2,1,1,2</sub> |  | 0.7 | 0.3 | 0.4 | 8.0 |
| Kentavious Caldwell-Pope | 99% | 18.1<br><sub>22,20,17,21,9</sub> | 4.3<br><sub>3,5,6,6,0</sub> |  | 1.7<br><sub>3,4,3,1,0</sub> |  | 1.1<br><sub>1,1,0,1,0</sub> |  | 0.5<br><sub>1,1,2,1,0</sub> |  | 0.7 | 0.2 | 0.6 | 7.1 |
| Adem Bona | 99% | 14.6<br><sub>25,19,17,14,18</sub> | 3.7<br><sub>4,8,4,2,5</sub> |  | 4.2<br><sub>3,5,2,5,13</sub> |  | 0.5<br><sub>0,0,1,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.8 | 0.7 | 8.5 |
| Jabari Walker | 84% | 11.6<br><sub>6,20,5,-,12</sub> | 4.1<br><sub>1,9,0,-,6</sub> |  | 2.9<br><sub>1,1,3,-,3</sub> |  | 0.6<br><sub>0,0,1,-,0</sub> |  | 0.3<br><sub>0,2,0,-,2</sub> |  | 0.3 | 0.1 | 0.5 | 7.6 |
| Labaron Philon Jr. | 64% | 9.5<br><sub>-,7,4,-,15</sub> | 3.9<br><sub>-,0,0,-,7</sub> |  | 1.0<br><sub>-,0,0,-,1</sub> |  | 1.2<br><sub>-,2,1,-,3</sub> |  | 0.2<br><sub>-,0,0,-,1</sub> |  | 0.3 | 0.1 | 0.6 | 6.1 |
| Justin Edwards | 63% | 8.6<br><sub>-,7,4,-,11</sub> | 3.5<br><sub>-,5,0,-,9</sub> |  | 1.1<br><sub>-,2,1,-,1</sub> |  | 0.5<br><sub>-,1,0,-,0</sub> |  | 0.3<br><sub>-,1,0,-,1</sub> |  | 0.3 | 0.1 | 0.4 | 5.1 |
| Rayan Rupert | 58% | 6.8<br><sub>-,5,-,-,-</sub> | 2.5<br><sub>-,2,-,-,-</sub> |  | 1.4<br><sub>-,1,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.4 |
| Tacko Fall | 63% | 6.3<br><sub>-,8,4,-,-</sub> | 2.2<br><sub>-,2,6,-,-</sub> |  | 1.8<br><sub>-,0,3,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.1 | 0.5 | 0.4 | 4.3 |
| Caleb Love | 63% | 6.0<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.6 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 36.3<br><sub>39,37,28,38,39</sub> | 30.8<br><sub>35,40,26,31,32</sub> | 29.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>9,4,2,5,1</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 5.6<br><sub>5,7,1,4,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.6<br><sub>1,3,2,4,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.8 | 0.3 | 3.1 | 40.3 |
| Miles Bridges | 99% | 33.0<br><sub>38,38,27,38,35</sub> | 16.8<br><sub>19,23,8,16,21</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 6.6<br><sub>6,4,4,5,8</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>1,1,0,4,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>2,3,0,2,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.5 | 1.4 | 26.4 |
| Dejounte Murray | 99% | 27.1<br><sub>32,31,17,22,30</sub> | 14.1<br><sub>15,18,3,9,23</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>3,5,2,0,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.3<br><sub>5,5,3,1,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>1,0,1,1,3</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.2 | 0.2 | 2.7 | 22.9 |
| Collin Gillespie | 99% | 24.7<br><sub>-,-,-,27,17</sub> | 10.9<br><sub>-,-,-,14,11</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>-,-,-,3,0</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.7<br><sub>-,-,-,5,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>-,-,-,4,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.1 | 1.3 | 18.1 |
| Ryan Dunn | 99% | 22.6<br><sub>20,18,21,23,29</sub> | 6.5<br><sub>2,4,6,7,14</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>6,1,5,5,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.5<br><sub>2,0,0,2,3</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.7<br><sub>0,0,0,1,1</sub> | 0.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.5 | 0.7 | 12.9 |
| Oso Ighodaro | 99% | 22.4<br><sub>25,23,27,29,18</sub> | 5.5<br><sub>6,4,4,4,4</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>7,9,4,1,3</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>2,3,3,2,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.7 | 1.1 | 12.8 |
| Jordan Goodwin | 99% | 22.1<br><sub>20,24,24,26,23</sub> | 8.5<br><sub>12,9,6,16,1</sub> | 8.5 · –<br><sub>o 45% · u 55%</sub> | 4.6<br><sub>2,6,3,3,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>2,2,2,2,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.4<br><sub>4,2,2,3,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.2 | 0.8 | 15.4 |
| Khaman Maluach | 99% | 22.0<br><sub>22,23,17,18,29</sub> | 7.5<br><sub>4,2,4,10,2</sub> | 8.5 · –<br><sub>o 45% · u 55%</sub> | 7.3<br><sub>6,7,4,6,9</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 0.8<br><sub>1,1,0,0,2</sub> | 1.5<br><sub>o 30% · u 70%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.2 | 1.2 | 15.7 |
| Luke Kennard | 99% | 15.8<br><sub>14,18,13,15,15</sub> | 5.8<br><sub>2,12,0,2,2</sub> |  | 1.8<br><sub>2,2,1,2,1</sub> |  | 1.3<br><sub>0,2,1,0,2</sub> |  | 0.8<br><sub>0,2,0,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 9.0 |
| Jamaree Bouyea | 72% | 9.1<br><sub>16,15,31,-,2</sub> | 3.7<br><sub>5,6,11,-,0</sub> |  | 1.2<br><sub>0,1,4,-,0</sub> |  | 1.4<br><sub>0,4,2,-,0</sub> |  | 0.2<br><sub>1,0,1,-,0</sub> |  | 0.3 | 0.2 | 0.5 | 6.3 |
| Rasheer Fleming | 91% | 8.6<br><sub>14,13,22,4,5</sub> | 3.0<br><sub>5,1,7,0,0</sub> |  | 1.7<br><sub>4,5,5,1,1</sub> |  | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.3<br><sub>1,0,1,0,0</sub> |  | 0.3 | 0.2 | 0.4 | 4.9 |
| Pat Spencer | 52% | 6.4<br><sub>-,-,9,-,-</sub> | 2.6<br><sub>-,-,7,-,-</sub> |  | 1.0<br><sub>-,-,1,-,-</sub> |  | 1.1<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.7 |
| Drew Timme | 80% | 6.1<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 4.1 |
| Duop Reath | 48% | 5.6<br><sub>-,-,4,-,-</sub> | 2.3<br><sub>-,-,0,-,-</sub> |  | 1.2<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.7 |

</details>

<details><summary>if Jaylen Brown plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey (PHI) | 98% | 32.3<br><sub>36,31,37,39,23</sub> | 21.0<br><sub>18,17,29,39,18</sub> | 26.5 · –<br><sub>o 42% · u 58%</sub> | 3.2<br><sub>1,6,4,5,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 4.9<br><sub>3,2,4,8,9</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>1,0,2,7,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.5 | 1.9 | 29.1 |
| VJ Edgecombe (PHI) | 99% | 30.8<br><sub>37,29,31,37,30</sub> | 11.9<br><sub>9,7,21,16,16</sub> | 14.5 · –<br><sub>o 45% · u 55%</sub> | 4.7<br><sub>7,1,6,5,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 4.0<br><sub>5,3,4,4,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>0,1,1,4,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.3 | 0.4 | 1.4 | 20.6 |
| LeBron James (PHI) | 99% | 29.2<br><sub>34,-,32,-,23</sub> | 15.3<br><sub>21,-,24,-,16</sub> |  | 5.6<br><sub>5,-,12,-,10</sub> |  | 5.6<br><sub>9,-,6,-,11</sub> |  | 1.4<br><sub>5,-,2,-,3</sub> |  | 1.0 | 0.4 | 2.3 | 26.5 |
| Joel Embiid (PHI) | 99% | 28.9<br><sub>-,-,-,31,28</sub> | 19.8<br><sub>-,-,-,16,18</sub> |  | 7.6<br><sub>-,-,-,10,11</sub> |  | 3.9<br><sub>-,-,-,4,1</sub> |  | 0.8<br><sub>-,-,-,1,0</sub> |  | 0.7 | 0.8 | 2.6 | 31.4 |
| Jaylen Brown (PHI) | 100% | 28.5<br><sub>32,31,26,31,-</sub> | 17.6<br><sub>25,20,12,12,-</sub> | 20.5 · – | 4.9<br><sub>3,5,3,8,-</sub> | 5.5 | 3.0<br><sub>2,6,3,1,-</sub> | 3.5 | 1.4<br><sub>1,2,0,0,-</sub> | 1.5 | 0.9 | 0.3 | 2.2 | 25.4 |
| Dean Wade (PHI) | 93% | 18.2<br><sub>21,23,22,21,15</sub> | 3.5<br><sub>6,6,5,5,6</sub> |  | 3.0<br><sub>1,5,4,3,2</sub> |  | 1.0<br><sub>1,2,3,0,0</sub> |  | 0.4<br><sub>2,2,1,1,2</sub> |  | 0.6 | 0.3 | 0.3 | 7.5 |
| Anfernee Simons (PHI) | 99% | 18.1<br><sub>14,26,18,20,26</sub> | 7.6<br><sub>5,12,9,17,5</sub> |  | 1.6<br><sub>0,2,1,4,2</sub> |  | 1.2<br><sub>0,2,4,1,3</sub> |  | 1.2<br><sub>1,2,3,5,1</sub> |  | 0.4 | 0.1 | 0.6 | 10.4 |
| Dominick Barlow (PHI) | 93% | 17.2<br><sub>14,13,23,26,29</sub> | 5.8<br><sub>4,4,10,6,22</sub> |  | 3.2<br><sub>2,1,4,4,3</sub> |  | 0.7<br><sub>0,0,0,1,2</sub> |  | 0.2<br><sub>0,0,0,0,2</sub> |  | 0.7 | 0.6 | 0.7 | 9.8 |
| Kentavious Caldwell-Pope (PHI) | 99% | 15.7<br><sub>22,20,17,21,9</sub> | 3.6<br><sub>3,5,6,6,0</sub> |  | 1.5<br><sub>3,4,3,1,0</sub> |  | 1.0<br><sub>1,1,0,1,0</sub> |  | 0.4<br><sub>1,1,2,1,0</sub> |  | 0.6 | 0.2 | 0.4 | 6.0 |
| Adem Bona (PHI) | 99% | 12.6<br><sub>25,19,17,14,18</sub> | 3.3<br><sub>4,8,4,2,5</sub> |  | 3.6<br><sub>3,5,2,5,13</sub> |  | 0.5<br><sub>0,0,1,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.7 | 0.6 | 7.4 |
| Jabari Walker (PHI) | 84% | 9.9<br><sub>6,20,5,-,12</sub> | 3.7<br><sub>1,9,0,-,6</sub> |  | 2.5<br><sub>1,1,3,-,3</sub> |  | 0.5<br><sub>0,0,1,-,0</sub> |  | 0.2<br><sub>0,2,0,-,2</sub> |  | 0.3 | 0.1 | 0.4 | 6.7 |
| Justin Edwards (PHI) | 63% | 7.8<br><sub>-,7,4,-,11</sub> | 3.4<br><sub>-,5,0,-,9</sub> |  | 1.0<br><sub>-,2,1,-,1</sub> |  | 0.5<br><sub>-,1,0,-,0</sub> |  | 0.3<br><sub>-,1,0,-,1</sub> |  | 0.3 | 0.1 | 0.3 | 4.9 |
| Labaron Philon Jr. (PHI) | 64% | 7.7<br><sub>-,7,4,-,15</sub> | 3.4<br><sub>-,0,0,-,7</sub> |  | 0.9<br><sub>-,0,0,-,1</sub> |  | 1.1<br><sub>-,2,1,-,3</sub> |  | 0.2<br><sub>-,0,0,-,1</sub> |  | 0.2 | 0.1 | 0.5 | 5.3 |
| Rayan Rupert (PHI) | 58% | 6.3<br><sub>-,5,-,-,-</sub> | 2.3<br><sub>-,2,-,-,-</sub> |  | 1.4<br><sub>-,1,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.2 |
| Tacko Fall (PHI) | 63% | 6.0<br><sub>-,8,4,-,-</sub> | 2.3<br><sub>-,2,6,-,-</sub> |  | 1.8<br><sub>-,0,3,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.1 | 0.5 | 0.4 | 4.3 |
| Caleb Love (PHI) | 63% | 5.9<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.7 |
| Devin Booker (PHX) | 99% | 36.3<br><sub>39,37,28,38,39</sub> | 30.9<br><sub>35,40,26,31,32</sub> | 29.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>9,4,2,5,1</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 5.6<br><sub>5,7,1,4,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.6<br><sub>1,3,2,4,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.8 | 0.3 | 3.1 | 40.3 |
| Miles Bridges (PHX) | 99% | 33.0<br><sub>38,38,27,38,35</sub> | 16.8<br><sub>19,23,8,16,21</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 6.7<br><sub>6,4,4,5,8</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>1,1,0,4,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>2,3,0,2,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.5 | 1.4 | 26.5 |
| Dejounte Murray (PHX) | 99% | 27.1<br><sub>32,31,17,22,30</sub> | 14.1<br><sub>15,18,3,9,23</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>3,5,2,0,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.4<br><sub>5,5,3,1,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>1,0,1,1,3</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.2 | 2.7 | 22.9 |
| Collin Gillespie (PHX) | 99% | 24.7<br><sub>-,-,-,27,17</sub> | 11.0<br><sub>-,-,-,14,11</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>-,-,-,3,0</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.7<br><sub>-,-,-,5,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>-,-,-,4,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.1 | 1.3 | 18.2 |
| Ryan Dunn (PHX) | 99% | 22.5<br><sub>20,18,21,23,29</sub> | 6.5<br><sub>2,4,6,7,14</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>6,1,5,5,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.5<br><sub>2,0,0,2,3</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.7<br><sub>0,0,0,1,1</sub> | 0.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.4 | 0.7 | 12.8 |
| Oso Ighodaro (PHX) | 99% | 22.5<br><sub>25,23,27,29,18</sub> | 5.6<br><sub>6,4,4,4,4</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>7,9,4,1,3</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.4<br><sub>2,3,3,2,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.7 | 1.1 | 12.9 |
| Jordan Goodwin (PHX) | 99% | 22.1<br><sub>20,24,24,26,23</sub> | 8.5<br><sub>12,9,6,16,1</sub> | 8.5 · –<br><sub>o 45% · u 55%</sub> | 4.6<br><sub>2,6,3,3,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>2,2,2,2,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.4<br><sub>4,2,2,3,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.2 | 0.8 | 15.4 |
| Khaman Maluach (PHX) | 99% | 22.1<br><sub>22,23,17,18,29</sub> | 7.5<br><sub>4,2,4,10,2</sub> | 8.5 · –<br><sub>o 45% · u 55%</sub> | 7.4<br><sub>6,7,4,6,9</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 0.9<br><sub>1,1,0,0,2</sub> | 1.5<br><sub>o 30% · u 70%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.2 | 1.2 | 15.8 |
| Luke Kennard (PHX) | 99% | 15.7<br><sub>14,18,13,15,15</sub> | 5.8<br><sub>2,12,0,2,2</sub> |  | 1.8<br><sub>2,2,1,2,1</sub> |  | 1.3<br><sub>0,2,1,0,2</sub> |  | 0.8<br><sub>0,2,0,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 8.9 |
| Jamaree Bouyea (PHX) | 72% | 9.1<br><sub>16,15,31,-,2</sub> | 3.7<br><sub>5,6,11,-,0</sub> |  | 1.2<br><sub>0,1,4,-,0</sub> |  | 1.4<br><sub>0,4,2,-,0</sub> |  | 0.2<br><sub>1,0,1,-,0</sub> |  | 0.3 | 0.2 | 0.5 | 6.3 |
| Rasheer Fleming (PHX) | 91% | 8.7<br><sub>14,13,22,4,5</sub> | 3.0<br><sub>5,1,7,0,0</sub> |  | 1.7<br><sub>4,5,5,1,1</sub> |  | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.3<br><sub>1,0,1,0,0</sub> |  | 0.3 | 0.2 | 0.4 | 5.0 |
| Pat Spencer (PHX) | 52% | 6.3<br><sub>-,-,9,-,-</sub> | 2.5<br><sub>-,-,7,-,-</sub> |  | 1.0<br><sub>-,-,1,-,-</sub> |  | 1.1<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.6 |
| Drew Timme (PHX) | 80% | 6.1<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.0 |
| Duop Reath (PHX) | 48% | 5.6<br><sub>-,-,4,-,-</sub> | 2.3<br><sub>-,-,0,-,-</sub> |  | 1.2<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.8 |

</details>


### NYK @ UTA
Out: Josh Green (UTA), Jusuf Nurkic (UTA), Darryn Peterson (UTA), Mohamed Diawara (NYK), Miles McBride (NYK)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Svi Mykhailiuk 3PM under 1.5 | NYK @ UTA | draftkings | 1.98 | 1.97 | 1.64 | 61.1% | 47.2% | 50.8% | +0.5% | +21.1% | 0.1% |
| Karl-Anthony Towns PR under 33.5 | NYK @ UTA | draftkings | 1.94 | 1.94 | 1.63 | 61.5% | 48.1% | 51.5% | +0.1% | +19.4% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 116.9–110.7 | NYK 67% | 1.49 / 3.02 | UTA +6.5 | 227.5 | UTA +4.5 covers 45%; o225.5 54% |
| Expected (weighted by chance each plays) | 116.8–110.8 | NYK 66% | 1.50 / 2.99 | UTA +6.5 | 227.5 | UTA +4.5 covers 45%; o225.5 54% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Nickel (NYK) | Day-To-Day | 70% | 5.6 | 2.5 | 0.2 | 0.4 | 0.2 | 0.2 | 0.1 | 0.3 | 3.1 | small |

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 99% | 33.8<br><sub>37,-,38,38,36</sub> | 27.0<br><sub>28,-,29,32,27</sub> | 27.5 · –<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>1,-,2,7,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 6.2<br><sub>4,-,7,5,7</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>2,-,2,1,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.2 | 2.2 | 36.2 |
| Mikal Bridges | 99% | 31.8<br><sub>35,36,40,38,36</sub> | 15.1<br><sub>18,14,27,0,27</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>5,6,1,6,0</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>4,5,4,5,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 2.0<br><sub>4,2,7,0,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.6 | 1.1 | 22.0 |
| Karl-Anthony Towns | 99% | 31.0<br><sub>33,36,38,35,35</sub> | 19.5<br><sub>23,22,22,15,24</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 12.1<br><sub>15,19,15,11,13</sub> | 12.5<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>4,6,3,2,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>2,2,0,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.7 | 2.4 | 35.7 |
| Josh Hart | 99% | 30.6<br><sub>32,35,41,33,35</sub> | 9.9<br><sub>5,9,11,17,3</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 6.9<br><sub>7,8,7,10,11</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 4.8<br><sub>8,4,9,3,6</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.3<br><sub>1,2,1,3,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.3 | 0.3 | 1.3 | 21.6 |
| OG Anunoby | 99% | 30.0<br><sub>33,34,31,36,26</sub> | 15.1<br><sub>10,15,12,8,14</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>2,5,4,6,2</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 2.1<br><sub>2,3,3,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 2.0<br><sub>1,3,2,0,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.4 | 0.8 | 1.3 | 21.9 |
| Landry Shamet | 78% | 25.6<br><sub>-,-,-,-,23</sub> | 10.1<br><sub>-,-,-,-,6</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.6<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.8 | 0.2 | 0.8 | 13.9 |
| Jose Alvarado | 91% | 15.8<br><sub>17,29,16,24,16</sub> | 6.3<br><sub>8,10,6,9,7</sub> |  | 1.8<br><sub>1,3,1,3,2</sub> |  | 2.2<br><sub>1,5,0,1,4</sub> |  | 0.9<br><sub>2,2,2,1,1</sub> |  | 0.7 | 0.1 | 0.8 | 10.3 |
| Jordan Clarkson | 86% | 13.4<br><sub>-,-,-,15,14</sub> | 6.5<br><sub>-,-,-,4,3</sub> |  | 1.8<br><sub>-,-,-,2,2</sub> |  | 1.0<br><sub>-,-,-,0,2</sub> |  | 0.5<br><sub>-,-,-,0,1</sub> |  | 0.5 | 0.1 | 0.7 | 9.3 |
| James Wiseman | 91% | 11.7<br><sub>15,12,8,10,13</sub> | 3.9<br><sub>4,2,5,2,2</sub> |  | 3.8<br><sub>8,2,2,2,5</sub> |  | 0.5<br><sub>1,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.5 | 0.7 | 8.2 |
| Pacome Dadiet | 80% | 9.1<br><sub>4,14,17,10,6</sub> | 3.7<br><sub>0,12,2,4,2</sub> |  | 1.2<br><sub>0,0,1,1,1</sub> |  | 0.6<br><sub>0,1,1,0,0</sub> |  | 0.4<br><sub>0,3,0,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 5.5 |
| Tyler Kolek | 91% | 8.9<br><sub>17,20,10,2,1</sub> | 3.5<br><sub>6,13,0,0,0</sub> |  | 1.2<br><sub>2,1,2,1,0</sub> |  | 2.2<br><sub>4,2,2,1,0</sub> |  | 0.3<br><sub>2,3,0,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 6.8 |
| Andre Drummond | 48% | 8.2<br><sub>-,-,2,-,-</sub> | 2.4<br><sub>-,-,0,-,-</sub> |  | 3.5<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 6.4 |
| Dalton Knecht | 58% | 7.4<br><sub>17,17,-,-,1</sub> | 3.2<br><sub>3,3,-,-,0</sub> |  | 1.2<br><sub>3,3,-,-,0</sub> |  | 0.4<br><sub>0,0,-,-,0</sub> |  | 0.3<br><sub>1,1,-,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.8 |
| Jaden Akins | 38% | 5.7<br><sub>-,6,-,-,-</sub> | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 0.8 |

</details>

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 35.1<br><sub>27,36,37,35,38</sub> | 18.8<br><sub>9,21,17,17,21</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>1,6,6,3,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 7.9<br><sub>5,12,17,8,14</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>0,2,1,2,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.2 | 3.2 | 30.3 |
| Lauri Markkanen | 99% | 34.8<br><sub>27,35,40,37,38</sub> | 19.7<br><sub>13,20,30,19,25</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 6.7<br><sub>4,9,5,8,4</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>3,2,1,2,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 2.8<br><sub>3,3,7,3,6</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 0.8 | 0.6 | 1.6 | 28.2 |
| Ace Bailey | 99% | 31.7<br><sub>30,34,31,33,32</sub> | 14.9<br><sub>18,24,22,13,19</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>3,4,3,9,6</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>5,0,1,2,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>3,5,2,1,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.7 | 1.4 | 21.6 |
| Jaxson Hayes | 98% | 23.6<br><sub>18,28,20,26,27</sub> | 8.9<br><sub>1,19,11,12,10</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 6.2<br><sub>5,7,6,6,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>0,5,1,1,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.0 | 1.0 | 16.6 |
| Jaren Jackson Jr. | 98% | 23.2<br><sub>17,21,19,22,21</sub> | 13.2<br><sub>17,10,8,15,7</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>2,7,5,4,7</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>0,2,1,1,5</sub> |  | 1.2<br><sub>1,0,0,2,1</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 0.8 | 1.0 | 1.7 | 19.7 |
| Svi Mykhailiuk | 91% | 22.3<br><sub>18,22,22,21,28</sub> | 7.5<br><sub>6,3,6,6,10</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>0,3,1,0,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.7<br><sub>0,3,3,0,1</sub> |  | 1.3<br><sub>2,1,2,2,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.5 | 0.1 | 0.8 | 11.3 |
| Cam Thomas | 98% | 18.9<br><sub>23,12,13,24,24</sub> | 10.7<br><sub>19,5,16,18,18</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>4,1,4,2,2</sub> |  | 2.9<br><sub>5,0,1,5,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>3,1,2,2,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.5 | 0.1 | 1.2 | 15.7 |
| Brice Sensabaugh | 99% | 18.4<br><sub>21,19,24,21,10</sub> | 9.6<br><sub>20,9,8,7,0</sub> | 6.5 · –<br><sub>o 55% · u 45%</sub> | 2.9<br><sub>1,2,2,1,2</sub> |  | 1.3<br><sub>3,0,0,3,0</sub> |  | 1.4<br><sub>3,1,2,1,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.5 | 0.2 | 1.0 | 13.8 |
| Isaiah Collier | 63% | 13.6<br><sub>21,-,-,6,10</sub> | 5.4<br><sub>8,-,-,4,7</sub> |  | 1.8<br><sub>2,-,-,1,2</sub> |  | 3.4<br><sub>1,-,-,1,4</sub> |  | 0.3<br><sub>2,-,-,0,0</sub> |  | 0.5 | 0.2 | 1.1 | 10.6 |
| Josh Okogie | 99% | 13.0<br><sub>13,14,17,15,10</sub> | 3.4<br><sub>9,0,3,3,5</sub> |  | 2.2<br><sub>4,4,3,5,4</sub> |  | 0.8<br><sub>0,0,1,1,1</sub> |  | 0.3<br><sub>1,0,1,1,1</sub> |  | 0.6 | 0.2 | 0.5 | 6.4 |
| Mo Bamba | 36% | 11.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 3.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.7 | 0.5 | 7.8 |
| Kyle Filipowski | 52% | 9.4<br><sub>-,-,-,-,4</sub> | 4.7<br><sub>-,-,-,-,0</sub> |  | 3.0<br><sub>-,-,-,-,1</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.6 | 8.6 |

</details>


### HOU @ GSW
Out: Jimmy Butler III (GSW), Stephen Curry (GSW), Anthony Davis (GSW), De'Anthony Melton (GSW)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 114.1–108.9 | HOU 64% | 1.56 / 2.78 | GSW +5.5 | 222.5 | GSW +7.5 covers 56%; o221.5 53% |
| Expected (weighted by chance each plays) | 114.6–108.9 | HOU 66% | 1.52 / 2.91 | GSW +5.5 | 223.5 | GSW +7.5 covers 55%; o221.5 54% |
| if Tari Eason plays | 114.8–108.5 | HOU 67% | 1.49 / 3.04 | GSW +6.5 | 223.5 | GSW +7.5 covers 53%; o221.5 53% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Will Richard (GSW) | Questionable | 55% | 19.8 | 6.1 | 2.4 | 1.3 | 0.7 | 0.9 | 0.2 | 0.7 | 9.8 | small |
| Tari Eason (HOU) | Day-To-Day | 70% | 23.2 | 10.2 | 5.5 | 1.6 | 1.1 | 1.3 | 0.7 | 1.2 | 17.1 | full tables below |

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant | 99% | 36.1<br><sub>29,35,30,36,33</sub> | 22.8<br><sub>16,21,26,18,16</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>1,1,6,4,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>3,2,3,3,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>0,1,3,0,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.7 | 2.9 | 32.3 |
| Alperen Sengun | 91% | 35.8<br><sub>34,36,32,40,38</sub> | 23.1<br><sub>25,26,27,36,28</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 9.4<br><sub>5,10,11,18,8</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 7.0<br><sub>7,7,7,4,6</sub> | 7.5<br><sub>o 42% · u 58%</sub> | 0.9<br><sub>1,2,1,1,1</sub> |  | 1.2 | 0.8 | 3.2 | 39.5 |
| Amen Thompson | 98% | 35.0<br><sub>32,31,30,32,37</sub> | 16.5<br><sub>16,4,20,11,15</sub> | 16.5 · –<br><sub>o 45% · u 55%</sub> | 7.1<br><sub>5,8,4,10,8</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 4.0<br><sub>4,1,3,2,8</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 0.7<br><sub>1,1,2,0,0</sub> |  | 1.3 | 0.6 | 1.9 | 27.6 |
| Jabari Smith Jr. | 99% | 32.1<br><sub>29,12,-,29,33</sub> | 14.8<br><sub>13,6,-,13,13</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 6.3<br><sub>6,4,-,3,5</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.7<br><sub>1,1,-,1,0</sub> |  | 2.1<br><sub>1,0,-,2,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.8 | 1.2 | 22.8 |
| Fred VanVleet | 91% | 31.9<br><sub>27,34,24,31,30</sub> | 11.7<br><sub>9,22,2,8,8</sub> |  | 2.8<br><sub>3,3,3,0,2</sub> |  | 5.3<br><sub>7,3,2,5,3</sub> |  | 2.1<br><sub>1,6,0,2,2</sub> |  | 1.6 | 0.4 | 1.3 | 19.8 |
| Marcus Smart | 98% | 21.0<br><sub>23,21,29,16,16</sub> | 7.0<br><sub>22,4,16,0,6</sub> | 9.5 · –<br><sub>o 42% · u 58%</sub> | 2.2<br><sub>0,6,5,1,0</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>3,2,3,2,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.0<br><sub>4,0,4,0,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.4 | 1.4 | 11.7 |
| Reed Sheppard | 99% | 20.0<br><sub>21,20,17,16,23</sub> | 8.7<br><sub>12,6,3,4,23</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>1,2,2,1,1</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 2.1<br><sub>1,3,3,0,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>1,2,1,0,7</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.3 | 0.4 | 0.9 | 12.7 |
| Steven Adams | 67% | 13.8<br><sub>-,-,13,6,13</sub> | 3.3<br><sub>-,-,2,1,2</sub> |  | 5.0<br><sub>-,-,4,2,3</sub> |  | 0.8<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.4 | 0.7 | 9.1 |
| Clint Capela | 58% | 11.0<br><sub>14,10,-,-,4</sub> | 2.7<br><sub>2,4,-,-,0</sub> |  | 4.0<br><sub>5,9,-,-,2</sub> |  | 0.7<br><sub>0,0,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.4 | 0.6 | 0.5 | 7.5 |
| Bogdan Bogdanovic | 63% | 9.4<br><sub>-,6,13,5,-</sub> | 3.2<br><sub>-,0,3,0,-</sub> |  | 1.1<br><sub>-,0,3,0,-</sub> |  | 0.9<br><sub>-,0,3,1,-</sub> |  | 0.4<br><sub>-,0,1,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.2 |
| Isaiah Crawford | 76% | 9.0<br><sub>3,-,5,1,11</sub> | 2.6<br><sub>0,-,0,0,0</sub> |  | 1.8<br><sub>2,-,2,1,0</sub> |  | 0.5<br><sub>0,-,0,0,0</sub> |  | 0.2<br><sub>0,-,0,0,0</sub> |  | 0.3 | 0.2 | 0.3 | 4.9 |
| Jae'Sean Tate | 83% | 6.9<br><sub>3,6,5,1,4</sub> | 2.3<br><sub>1,0,4,0,2</sub> |  | 1.7<br><sub>2,5,1,0,3</sub> |  | 0.6<br><sub>1,1,0,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.6 |
| Oscar Tshiebwe | 52% | 6.9<br><sub>-,-,-,1,-</sub> | 2.6<br><sub>-,-,-,0,-</sub> |  | 2.7<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.8 |
| Quadir Copeland | 80% | 6.8<br><sub>-,-,5,-,-</sub> | 2.7<br><sub>-,-,3,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,1,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.2 | 0.6 | 3.6 |
| Julian Phillips | 67% | 6.4<br><sub>-,-,3,-,-</sub> | 2.3<br><sub>-,-,3,-,-</sub> |  | 0.9<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,1,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.5 |
| Bruce Thornton | 63% | 6.4<br><sub>-,-,5,-,-</sub> | 3.2<br><sub>-,-,3,-,-</sub> |  | 0.5<br><sub>-,-,1,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,1,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.0 |

</details>

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 99% | 35.9<br><sub>33,37,34,36,31</sub> | 19.7<br><sub>29,24,16,12,15</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>4,5,5,3,0</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>11,1,3,4,1</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>7,5,3,2,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.2 | 2.1 | 29.0 |
| Yaxel Lendeborg | 99% | 34.7<br><sub>33,34,36,34,32</sub> | 19.5<br><sub>13,9,15,28,16</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 6.6<br><sub>4,10,7,11,4</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>6,8,8,4,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>1,1,1,4,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.7 | 3.0 | 31.2 |
| Gui Santos | 99% | 29.6<br><sub>27,23,30,30,28</sub> | 12.5<br><sub>18,2,17,14,5</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>3,1,6,10,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>3,2,3,2,8</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>4,0,1,4,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.4 | 1.6 | 20.8 |
| Brandon Williams | 98% | 24.5<br><sub>16,16,20,16,22</sub> | 16.1<br><sub>4,17,9,7,34</sub> | 12.5 · –<br><sub>o 54% · u 46%</sub> | 3.0<br><sub>1,1,4,3,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>3,2,3,3,5</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.1<br><sub>0,2,0,0,3</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0 | 0.4 | 1.9 | 22.7 |
| Charles Bassey | 99% | 23.3<br><sub>30,16,5,6,30</sub> | 10.2<br><sub>13,12,2,2,6</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 7.9<br><sub>13,5,2,2,12</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>2,0,0,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 1.2 | 19.5 |
| Gary Payton II | 98% | 21.8<br><sub>13,13,14,21,16</sub> | 8.9<br><sub>4,4,4,4,6</sub> |  | 3.8<br><sub>3,5,5,5,2</sub> |  | 2.0<br><sub>1,1,1,4,1</sub> |  | 0.7<br><sub>0,0,0,0,0</sub> |  | 1.2 | 0.2 | 0.9 | 14.8 |
| Georges Niang | 99% | 21.4<br><sub>15,16,12,11,24</sub> | 8.5<br><sub>11,5,7,4,17</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>2,4,0,1,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>3,2,2,0,0</sub> |  | 1.3<br><sub>1,1,1,0,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.4 | 0.2 | 1.0 | 12.8 |
| Al Horford | 99% | 20.0<br><sub>-,13,24,17,-</sub> | 6.3<br><sub>-,0,12,3,-</sub> |  | 3.9<br><sub>-,1,7,2,-</sub> |  | 2.0<br><sub>-,0,2,1,-</sub> |  | 1.0<br><sub>-,0,2,1,-</sub> |  | 0.5 | 0.8 | 0.5 | 12.2 |
| LJ Cryer | 52% | 17.4<br><sub>15,-,-,-,6</sub> | 8.3<br><sub>5,-,-,-,0</sub> |  | 1.4<br><sub>2,-,-,-,1</sub> |  | 1.8<br><sub>1,-,-,-,2</sub> |  | 1.5<br><sub>1,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 11.5 |
| Malevy Leons | 48% | 15.5<br><sub>14,-,-,-,21</sub> | 3.3<br><sub>2,-,-,-,0</sub> |  | 2.9<br><sub>3,-,-,-,4</sub> |  | 0.9<br><sub>0,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.8 | 0.5 | 0.6 | 7.1 |
| Graham Ike | 63% | 15.3<br><sub>18,-,-,-,16</sub> | 5.7<br><sub>4,-,-,-,4</sub> |  | 3.4<br><sub>2,-,-,-,5</sub> |  | 2.1<br><sub>4,-,-,-,3</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.6 | 0.5 | 0.7 | 11.1 |

</details>

<details><summary>if Tari Eason plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 99% | 35.8<br><sub>33,37,34,36,31</sub> | 19.7<br><sub>29,24,16,12,15</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>4,5,5,3,0</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>11,1,3,4,1</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>7,5,3,2,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.2 | 2.1 | 29.0 |
| Yaxel Lendeborg (GSW) | 99% | 34.7<br><sub>33,34,36,34,32</sub> | 19.6<br><sub>13,9,15,28,16</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 6.6<br><sub>4,10,7,11,4</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>6,8,8,4,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>1,1,1,4,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.7 | 3.0 | 31.2 |
| Gui Santos (GSW) | 99% | 29.6<br><sub>27,23,30,30,28</sub> | 12.6<br><sub>18,2,17,14,5</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>3,1,6,10,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>3,2,3,2,8</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>4,0,1,4,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.4 | 1.6 | 20.8 |
| Brandon Williams (GSW) | 98% | 24.4<br><sub>16,16,20,16,22</sub> | 16.0<br><sub>4,17,9,7,34</sub> | 12.5 · –<br><sub>o 54% · u 46%</sub> | 3.0<br><sub>1,1,4,3,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>3,2,3,3,5</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.1<br><sub>0,2,0,0,3</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0 | 0.3 | 1.9 | 22.6 |
| Charles Bassey (GSW) | 99% | 23.4<br><sub>30,16,5,6,30</sub> | 10.1<br><sub>13,12,2,2,6</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 7.9<br><sub>13,5,2,2,12</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>2,0,0,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 1.2 | 19.5 |
| Gary Payton II (GSW) | 98% | 21.8<br><sub>13,13,14,21,16</sub> | 8.9<br><sub>4,4,4,4,6</sub> |  | 3.8<br><sub>3,5,5,5,2</sub> |  | 2.1<br><sub>1,1,1,4,1</sub> |  | 0.7<br><sub>0,0,0,0,0</sub> |  | 1.2 | 0.2 | 0.9 | 14.8 |
| Georges Niang (GSW) | 99% | 21.5<br><sub>15,16,12,11,24</sub> | 8.5<br><sub>11,5,7,4,17</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>2,4,0,1,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>3,2,2,0,0</sub> |  | 1.3<br><sub>1,1,1,0,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.4 | 0.2 | 1.0 | 12.9 |
| Al Horford (GSW) | 99% | 19.9<br><sub>-,13,24,17,-</sub> | 6.3<br><sub>-,0,12,3,-</sub> |  | 3.9<br><sub>-,1,7,2,-</sub> |  | 2.0<br><sub>-,0,2,1,-</sub> |  | 1.0<br><sub>-,0,2,1,-</sub> |  | 0.5 | 0.8 | 0.5 | 12.2 |
| LJ Cryer (GSW) | 52% | 17.3<br><sub>15,-,-,-,6</sub> | 8.3<br><sub>5,-,-,-,0</sub> |  | 1.4<br><sub>2,-,-,-,1</sub> |  | 1.8<br><sub>1,-,-,-,2</sub> |  | 1.5<br><sub>1,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 11.5 |
| Malevy Leons (GSW) | 48% | 15.5<br><sub>14,-,-,-,21</sub> | 3.4<br><sub>2,-,-,-,0</sub> |  | 2.8<br><sub>3,-,-,-,4</sub> |  | 0.9<br><sub>0,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.8 | 0.5 | 0.6 | 7.1 |
| Graham Ike (GSW) | 63% | 15.3<br><sub>18,-,-,-,16</sub> | 5.7<br><sub>4,-,-,-,4</sub> |  | 3.4<br><sub>2,-,-,-,5</sub> |  | 2.1<br><sub>4,-,-,-,3</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.6 | 0.5 | 0.7 | 11.1 |
| Kevin Durant (HOU) | 99% | 34.3<br><sub>29,35,30,36,33</sub> | 22.3<br><sub>16,21,26,18,16</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>1,1,6,4,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>3,2,3,3,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>0,1,3,0,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.8 | 0.7 | 2.7 | 31.5 |
| Alperen Sengun (HOU) | 91% | 34.2<br><sub>34,36,32,40,38</sub> | 22.0<br><sub>25,26,27,36,28</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 9.1<br><sub>5,10,11,18,8</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 6.9<br><sub>7,7,7,4,6</sub> | 7.5<br><sub>o 42% · u 58%</sub> | 0.8<br><sub>1,2,1,1,1</sub> |  | 1.2 | 0.8 | 3.0 | 38.0 |
| Amen Thompson (HOU) | 98% | 32.9<br><sub>32,31,30,32,37</sub> | 15.5<br><sub>16,4,20,11,15</sub> | 16.5 · –<br><sub>o 45% · u 55%</sub> | 6.7<br><sub>5,8,4,10,8</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>4,1,3,2,8</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 0.6<br><sub>1,1,2,0,0</sub> |  | 1.2 | 0.5 | 1.8 | 26.1 |
| Jabari Smith Jr. (HOU) | 99% | 29.7<br><sub>29,12,-,29,33</sub> | 13.4<br><sub>13,6,-,13,13</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 5.9<br><sub>6,4,-,3,5</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>1,1,-,1,0</sub> |  | 1.9<br><sub>1,0,-,2,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.7 | 1.1 | 21.0 |
| Fred VanVleet (HOU) | 91% | 29.6<br><sub>27,34,24,31,30</sub> | 10.9<br><sub>9,22,2,8,8</sub> |  | 2.6<br><sub>3,3,3,0,2</sub> |  | 5.2<br><sub>7,3,2,5,3</sub> |  | 2.0<br><sub>1,6,0,2,2</sub> |  | 1.4 | 0.4 | 1.3 | 18.7 |
| Tari Eason (HOU) | 100% | 23.2<br><sub>26,28,28,25,-</sub> | 10.2<br><sub>15,13,12,11,-</sub> | 10.5 · – | 5.5<br><sub>7,3,7,7,-</sub> | 5.5 | 1.6<br><sub>2,2,1,1,-</sub> |  | 1.1<br><sub>3,3,3,0,-</sub> | 1.5 | 1.3 | 0.7 | 1.2 | 17.1 |
| Marcus Smart (HOU) | 98% | 18.4<br><sub>23,21,29,16,16</sub> | 6.0<br><sub>22,4,16,0,6</sub> | 9.5 · –<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>0,6,5,1,0</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>3,2,3,2,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.8<br><sub>4,0,4,0,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.8 | 0.3 | 1.2 | 10.2 |
| Reed Sheppard (HOU) | 99% | 18.2<br><sub>21,20,17,16,23</sub> | 8.2<br><sub>12,6,3,4,23</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>1,2,2,1,1</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 2.0<br><sub>1,3,3,0,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>1,2,1,0,7</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.3 | 0.8 | 11.9 |
| Steven Adams (HOU) | 67% | 12.9<br><sub>-,-,13,6,13</sub> | 3.3<br><sub>-,-,2,1,2</sub> |  | 4.7<br><sub>-,-,4,2,3</sub> |  | 0.8<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.4 | 0.7 | 8.8 |
| Clint Capela (HOU) | 58% | 8.1<br><sub>14,10,-,-,4</sub> | 2.2<br><sub>2,4,-,-,0</sub> |  | 3.0<br><sub>5,9,-,-,2</sub> |  | 0.6<br><sub>0,0,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.5 | 0.3 | 5.8 |
| Bogdan Bogdanovic (HOU) | 63% | 7.2<br><sub>-,6,13,5,-</sub> | 2.7<br><sub>-,0,3,0,-</sub> |  | 0.9<br><sub>-,0,3,0,-</sub> |  | 0.8<br><sub>-,0,3,1,-</sub> |  | 0.3<br><sub>-,0,1,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.3 |
| Isaiah Crawford (HOU) | 76% | 7.1<br><sub>3,-,5,1,11</sub> | 2.2<br><sub>0,-,0,0,0</sub> |  | 1.4<br><sub>2,-,2,1,0</sub> |  | 0.4<br><sub>0,-,0,0,0</sub> |  | 0.1<br><sub>0,-,0,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.0 |
| Jae'Sean Tate (HOU) | 83% | 6.1<br><sub>3,6,5,1,4</sub> | 2.2<br><sub>1,0,4,0,2</sub> |  | 1.6<br><sub>2,5,1,0,3</sub> |  | 0.6<br><sub>1,1,0,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.3 |
| Oscar Tshiebwe (HOU) | 52% | 6.1<br><sub>-,-,-,1,-</sub> | 2.4<br><sub>-,-,-,0,-</sub> |  | 2.5<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.4 |
| Quadir Copeland (HOU) | 80% | 5.9<br><sub>-,-,5,-,-</sub> | 2.5<br><sub>-,-,3,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,1,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.2 | 0.6 | 3.4 |
| Julian Phillips (HOU) | 67% | 5.8<br><sub>-,-,3,-,-</sub> | 2.2<br><sub>-,-,3,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,1,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.4 |
| Bruce Thornton (HOU) | 63% | 5.8<br><sub>-,-,5,-,-</sub> | 3.1<br><sub>-,-,3,-,-</sub> |  | 0.4<br><sub>-,-,1,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,1,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-30/`._
