# NBA model · Sat 12 Dec 2026 (US date)

Updated **Sun 13 Dec, 01:35 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-12/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Johnson STL over 2.5 (3+) | ATL @ POR | draftkings | 8.90 | 7.99 | 5.12 | 19.5% | 10.5% | 12.5% | +11.5% | +73.9% | 0.4% |
| Robert Williams III REB over 11.5 (12+) | ATL @ POR | draftkings | 11.60 | 10.60 | 7.05 | 14.2% | 8.1% | 9.4% | +9.4% | +64.6% | 0.2% |
| Onyeka Okongwu STL over 2.5 (3+) | ATL @ POR | draftkings | 9.50 | 8.70 | 5.81 | 17.2% | 9.8% | 11.5% | +9.1% | +63.4% | 0.3% |
| Robert Williams III REB over 13.5 (14+) | ATL @ POR | draftkings | 23.00 | 21.14 | 14.19 | 7.0% | 4.1% | 4.7% | +8.8% | +62.1% | 0.1% |
| Jalen Johnson STL over 3.5 (4+) | ATL @ POR | draftkings | 21.00 | 19.61 | 13.58 | 7.4% | 4.5% | 5.1% | +7.2% | +54.7% | 0.1% |
| Nikola Jokic AST over 15.5 (16+) | DEN @ UTA | draftkings | 19.00 | 17.73 | 12.31 | 8.1% | 4.9% | 5.6% | +7.1% | +54.4% | 0.1% |
| Ja Morant PRA over 44.5 (45+) | ATL @ POR | draftkings | 16.00 | 15.02 | 10.54 | 9.5% | 5.8% | 6.7% | +6.5% | +51.8% | 0.1% |
| Ja Morant PA over 39.5 (40+) | ATL @ POR | draftkings | 14.20 | 13.37 | 9.45 | 10.6% | 6.6% | 7.5% | +6.2% | +50.3% | 0.1% |
| Brice Sensabaugh PTS over 19.5 (20+) | DEN @ UTA | draftkings | 11.00 | 10.45 | 7.51 | 13.3% | 8.5% | 9.6% | +5.3% | +46.4% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray STL over 1.5 (2+) | DEN @ UTA | draftkings | 2.70 | 2.16 | 2.96 | 33.8% | 50.0% | 46.3% | +25.1% | -8.8% | 2.0% |
| Jalen Johnson STL over 1.5 (2+) | ATL @ POR | draftkings | 3.37 | 3.19 | 2.29 | 43.7% | 27.7% | 31.3% | +5.5% | +47.3% | 0.6% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| DEN @ UTA | Sun 13 Dec 13:30 | 118.5–116.7 | DEN 55% | 1.82 / 2.22 | UTA +2.5 | 235.5 | UTA +5.5 covers 60%; o236.5 47% |
| ATL @ POR | Sun 13 Dec 14:00 | 112.6–112.3 | ATL 51% | 1.96 / 2.05 | POR +0.5 | 224.5 | POR -1.5 covers 46%; o227.5 44% |

### DEN @ UTA
Out: Josh Green (UTA), Jaren Jackson Jr. (UTA), Bryce Hopkins (DEN), Spencer Jones (DEN), Cam Whitmore (DEN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jusuf Nurkic PTS over 6.5 (7+) | DEN @ UTA | draftkings | 1.84 | 1.81 | 1.52 | 65.6% | 52.1% | 55.2% | +1.5% | +20.8% | 0.4% |
| Brice Sensabaugh PTS over 9.5 (10+) | DEN @ UTA | neds | 1.88 | 1.85 | 1.57 | 63.7% | 51.2% | 54.0% | +1.3% | +19.6% | 0.4% |
| DeMar DeRozan PTS under 10.5 | DEN @ UTA | betright | 2.00 | 1.98 | 1.89 | 53.0% | 49.7% | 50.4% | +0.9% | +6.0% | 0.2% |
| Aaron Gordon PTS under 10.5 | DEN @ UTA | pointsbetau | 2.05 | 2.03 | 2.07 | 48.2% | 49.5% | 49.2% | +0.9% | -1.1% | 0.2% |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic | 99% | 36.6<br><sub>39,36,39,35,32</sub> | 25.7<br><sub>24,28,18,30,18</sub> | 24.5 · 25.5<br><sub>o 48% · u 52%</sub> | 11.4<br><sub>8,18,13,13,4</sub> | 11.5<br><sub>o 52% · u 48%</sub> | 10.0<br><sub>4,5,11,10,7</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>1,2,1,2,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.6 | 0.8 | 3.2 | 47.1 |
| Jamal Murray | 99% | 35.6<br><sub>34,-,36,31,37</sub> | 25.8<br><sub>18,-,39,15,17</sub> | 25.5 · 25.5<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>3,-,3,3,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.4<br><sub>4,-,3,6,7</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>0,-,7,1,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.7 | 2.1 | 35.4 |
| Christian Braun | 99% | 32.5<br><sub>31,-,34,34,30</sub> | 12.8<br><sub>11,-,7,7,10</sub> | 11.5 · 11.5<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>5,-,5,2,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>4,-,2,2,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>1,-,0,1,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.3 | 0.4 | 0.9 | 20.1 |
| Cameron Johnson | 99% | 28.6<br><sub>27,36,31,18,21</sub> | 12.4<br><sub>10,18,11,3,13</sub> | 11.5 · 11.5<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>3,3,3,3,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.3<br><sub>3,1,3,2,0</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.9<br><sub>2,1,3,1,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.3 | 1.0 | 18.1 |
| Aaron Gordon | 99% | 28.0<br><sub>31,-,21,31,18</sub> | 11.4<br><sub>13,-,3,9,2</sub> | 10.5 · 10.5<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>5,-,2,7,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>0,-,2,4,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0<br><sub>1,-,1,1,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.7 | 0.5 | 1.0 | 19.1 |
| DeMar DeRozan | 98% | 21.1<br><sub>21,-,10,30,23</sub> | 10.9<br><sub>6,-,6,19,15</sub> | 10.5 · 10.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,-,0,5,2</sub> |  | 2.2<br><sub>2,-,0,2,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.3<br><sub>0,-,0,0,0</sub> |  | 0.8 | 0.2 | 1.0 | 15.4 |
| Trevon Brazile | 99% | 16.9<br><sub>8,28,16,17,20</sub> | 5.0<br><sub>2,7,5,5,15</sub> |  | 4.0<br><sub>4,11,2,2,1</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.4<br><sub>0,1,1,1,1</sub> |  | 0.5 | 0.5 | 0.6 | 9.6 |
| Julian Strawther | 88% | 16.3<br><sub>17,28,17,14,23</sub> | 7.7<br><sub>12,16,4,7,17</sub> | 7.5 · 7.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>1,1,4,6,5</sub> |  | 1.2<br><sub>2,4,1,2,2</sub> |  | 1.0<br><sub>1,4,0,2,3</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.5 | 0.1 | 0.7 | 11.2 |
| Marvin Bagley III | 99% | 14.2<br><sub>9,27,8,13,12</sub> | 6.7<br><sub>7,5,2,9,5</sub> |  | 4.1<br><sub>3,7,2,4,3</sub> |  | 0.7<br><sub>1,1,1,0,0</sub> |  | 0.3<br><sub>1,0,0,1,1</sub> |  | 0.3 | 0.5 | 0.5 | 11.5 |
| Ryan Nembhard | 80% | 12.1<br><sub>11,35,15,17,11</sub> | 4.4<br><sub>2,9,4,11,0</sub> |  | 1.4<br><sub>1,3,1,1,2</sub> |  | 2.1<br><sub>2,8,2,3,2</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.4 | 0.2 | 0.8 | 7.8 |
| Tyus Jones | 58% | 8.0<br><sub>-,11,-,-,4</sub> | 1.9<br><sub>-,2,-,-,0</sub> |  | 0.7<br><sub>-,0,-,-,0</sub> |  | 1.4<br><sub>-,3,-,-,0</sub> |  | 0.1<br><sub>-,0,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.0 |
| Zeke Nnaji | 52% | 7.1<br><sub>-,3,4,-,4</sub> | 2.4<br><sub>-,0,2,-,3</sub> |  | 1.6<br><sub>-,0,1,-,0</sub> |  | 0.4<br><sub>-,1,0,-,0</sub> |  | 0.1<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.3 | 0.4 | 4.3 |
| Alpha Diallo | 58% | 7.0<br><sub>-,9,9,-,4</sub> | 2.2<br><sub>-,2,2,-,2</sub> |  | 1.1<br><sub>-,0,2,-,1</sub> |  | 0.5<br><sub>-,0,1,-,0</sub> |  | 0.1<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 3.8 |

</details>

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 33.6<br><sub>39,40,40,36,36</sub> | 18.9<br><sub>32,18,19,22,26</sub> | 18.5 · 18.5<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>3,4,3,5,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 6.4<br><sub>5,5,3,7,13</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>7,2,1,1,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.2 | 2.7 | 29.2 |
| Darryn Peterson | 99% | 31.0<br><sub>33,40,37,30,34</sub> | 15.1<br><sub>19,19,22,21,6</sub> | 15.5 · 15.5<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>3,5,2,1,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.2<br><sub>2,4,3,6,5</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>2,2,1,2,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.8 | 1.8 | 23.6 |
| Ace Bailey | 99% | 30.1<br><sub>34,34,38,32,36</sub> | 13.7<br><sub>18,26,13,23,14</sub> | 14.5 · 14.5<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>6,6,8,5,2</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>3,0,4,2,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>4,3,1,2,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.8 | 1.4 | 20.7 |
| Lauri Markkanen | 98% | 29.9<br><sub>-,-,-,-,29</sub> | 19.0<br><sub>-,-,-,-,24</sub> | 18.5 · 18.5<br><sub>o 50% · u 50%</sub> | 6.2<br><sub>-,-,-,-,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.4 | 1.4 | 27.0 |
| Brice Sensabaugh | 99% | 21.8<br><sub>26,34,28,34,24</sub> | 12.5<br><sub>12,18,12,19,13</sub> | 9.5 · 9.5<br><sub>o 54% · u 46%</sub> | 3.2<br><sub>1,4,0,4,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>3,6,3,0,3</sub> |  | 1.8<br><sub>2,4,2,3,3</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.6 | 0.2 | 1.3 | 17.7 |
| Jusuf Nurkic | 93% | 21.3<br><sub>21,20,22,19,22</sub> | 9.0<br><sub>10,9,5,6,8</sub> | 6.5 · 6.5<br><sub>o 55% · u 45%</sub> | 8.6<br><sub>13,7,4,8,11</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 5.1<br><sub>13,9,2,7,6</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 0.5<br><sub>2,1,0,0,0</sub> | 0.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.5 | 1.8 | 22.7 |
| Jaxson Hayes | 96% | 21.1<br><sub>20,28,25,26,26</sub> | 8.7<br><sub>1,6,16,18,19</sub> | 8.5 · 8.5<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>6,10,10,9,2</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.4<br><sub>2,3,3,2,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 0.9 | 15.8 |
| Svi Mykhailiuk | 63% | 16.1<br><sub>-,-,-,-,-</sub> | 6.8<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 10.1 |
| Cam Thomas | 93% | 15.3<br><sub>-,16,19,14,18</sub> | 8.2<br><sub>-,5,17,4,8</sub> |  | 1.7<br><sub>-,1,0,2,4</sub> |  | 2.0<br><sub>-,2,2,3,3</sub> |  | 0.8<br><sub>-,1,2,1,0</sub> |  | 0.3 | 0.1 | 0.9 | 11.9 |
| Isaiah Collier | 48% | 11.3<br><sub>-,-,-,18,-</sub> | 5.2<br><sub>-,-,-,11,-</sub> |  | 1.6<br><sub>-,-,-,4,-</sub> |  | 3.0<br><sub>-,-,-,5,-</sub> |  | 0.2<br><sub>-,-,-,2,-</sub> |  | 0.5 | 0.1 | 0.9 | 9.8 |
| Kyle Filipowski | 88% | 11.2<br><sub>14,9,13,16,8</sub> | 5.8<br><sub>4,8,0,10,2</sub> |  | 3.7<br><sub>7,5,4,7,2</sub> |  | 1.3<br><sub>2,0,0,0,0</sub> |  | 0.4<br><sub>0,1,0,1,0</sub> |  | 0.5 | 0.2 | 0.7 | 10.7 |
| Josh Okogie | 99% | 10.9<br><sub>20,16,17,13,6</sub> | 2.8<br><sub>8,3,5,2,0</sub> |  | 1.6<br><sub>2,2,3,0,0</sub> |  | 0.7<br><sub>0,1,1,3,0</sub> |  | 0.2<br><sub>1,1,1,0,0</sub> |  | 0.6 | 0.2 | 0.4 | 5.0 |
| Mo Bamba | 58% | 8.4<br><sub>4,-,-,3,-</sub> | 2.8<br><sub>2,-,-,0,-</sub> |  | 2.9<br><sub>2,-,-,0,-</sub> |  | 0.4<br><sub>0,-,-,0,-</sub> |  | 0.1<br><sub>0,-,-,0,-</sub> |  | 0.2 | 0.5 | 0.3 | 6.2 |

</details>


### ATL @ POR
Out: Jrue Holiday (POR), Vit Krejci (POR), Damian Lillard (POR), Shaedon Sharpe (POR), Luguentz Dort (ATL), Mouhamed Gueye (ATL), CJ McCollum (ATL), Asa Newell (ATL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija PTS under 25.5 | ATL @ POR | draftkings | 1.93 | 1.87 | 1.57 | 63.7% | 50.4% | 53.4% | +2.8% | +22.7% | 0.8% |
| Toumani Camara PTS under 12.5 | ATL @ POR | pointsbetau | 2.05 | 2.00 | 1.79 | 55.7% | 48.3% | 50.0% | +2.5% | +14.2% | 0.6% |
| Nickeil Alexander-Walker PTS under 20.5 | ATL @ POR | betright | 1.94 | 1.94 | 1.86 | 53.9% | 50.9% | 51.6% | +0.2% | +4.7% | 0.1% |

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Johnson | 100% | 36.7<br><sub>29,37,34,34,37</sub> | 22.7<br><sub>26,29,26,23,14</sub> | 22.5 · 21.5<br><sub>o 51% · u 49%</sub> | 9.7<br><sub>12,9,8,9,7</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 6.2<br><sub>7,7,4,6,4</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>1,2,1,0,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.5 | 0.5 | 3.5 | 38.5 |
| Dyson Daniels | 100% | 36.0<br><sub>29,35,36,38,36</sub> | 11.8<br><sub>17,0,16,17,11</sub> | 10.5 · 10.5<br><sub>o 53% · u 47%</sub> | 8.2<br><sub>9,10,7,10,10</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 5.3<br><sub>6,5,6,3,4</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 0.7<br><sub>4,0,0,1,0</sub> | 0.5<br><sub>o 42% · u 58%</sub> | 3.0 | 0.5 | 2.0 | 25.2 |
| Nickeil Alexander-Walker | 100% | 34.9<br><sub>27,31,32,31,36</sub> | 20.7<br><sub>19,17,9,21,20</sub> | 19.5 · 20.5<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>2,2,2,3,6</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.2<br><sub>2,3,3,2,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>3,2,0,3,1</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.3 | 0.5 | 2.3 | 27.4 |
| Onyeka Okongwu | 100% | 34.5<br><sub>27,34,31,28,37</sub> | 15.4<br><sub>11,15,11,10,19</sub> | 14.5 · 13.5<br><sub>o 53% · u 47%</sub> | 8.6<br><sub>8,10,3,4,14</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.7<br><sub>5,2,1,2,8</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>2,1,1,0,5</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4 | 1.1 | 1.8 | 26.8 |
| Aaron Wiggins | 99% | 30.3<br><sub>22,21,26,31,34</sub> | 15.6<br><sub>15,11,16,18,16</sub> | 14.5 · 14.5<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>1,3,4,7,0</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>4,1,1,3,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.4<br><sub>3,2,3,2,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.4 | 1.6 | 21.4 |
| Kingston Flemings | 100% | 27.4<br><sub>30,21,25,31,25</sub> | 8.3<br><sub>4,2,11,4,5</sub> | 7.5 · 7.5<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>2,4,5,6,0</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 4.1<br><sub>7,3,4,9,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 0.6<br><sub>0,0,0,0,1</sub> | 0.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.3 | 2.2 | 15.7 |
| Corey Kispert | 91% | 17.7<br><sub>19,14,15,19,24</sub> | 8.8<br><sub>12,3,16,7,11</sub> | 10.5 · 9.5<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>10,0,2,6,8</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.2<br><sub>3,1,0,1,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.3<br><sub>2,1,4,1,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.3 | 0.2 | 0.8 | 12.7 |
| Zuby Ejiofor | 93% | 14.1<br><sub>21,14,17,20,11</sub> | 4.5<br><sub>10,6,7,2,1</sub> |  | 3.0<br><sub>5,5,5,4,1</sub> |  | 1.2<br><sub>1,1,4,3,0</sub> |  | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.5 | 0.3 | 0.6 | 8.7 |
| Jock Landale | 48% | 12.3<br><sub>-,-,-,4,-</sub> | 5.7<br><sub>-,-,-,2,-</sub> |  | 3.1<br><sub>-,-,-,0,-</sub> |  | 1.0<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.3 | 0.6 | 9.8 |
| Jalen Wilson | 26% | 9.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.0 |
| RayJ Dennis | 38% | 7.9<br><sub>4,-,-,-,-</sub> | 3.3<br><sub>0,-,-,-,-</sub> |  | 1.1<br><sub>0,-,-,-,-</sub> |  | 1.2<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.6 |
| Dorian Finney-Smith | 35% | 6.3<br><sub>4,-,-,-,-</sub> | 1.5<br><sub>2,-,-,-,-</sub> |  | 1.0<br><sub>1,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 2.9 |

</details>

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija | 100% | 33.5<br><sub>15,35,33,39,33</sub> | 23.5<br><sub>7,20,27,23,27</sub> | 25.5 · 25.5<br><sub>o 47% · u 53%</sub> | 7.3<br><sub>7,15,8,9,9</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 6.1<br><sub>0,7,10,5,4</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>0,0,3,4,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.6 | 4.1 | 36.9 |
| Toumani Camara | 100% | 32.8<br><sub>33,38,34,37,32</sub> | 12.4<br><sub>6,26,18,5,17</sub> | 12.5 · 13.5<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>5,4,8,6,4</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>1,0,1,3,3</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>0,6,4,1,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.6 | 1.6 | 19.1 |
| Ja Morant | 100% | 31.3<br><sub>28,29,26,33,32</sub> | 20.4<br><sub>24,12,14,26,12</sub> | 19.5 · 18.5<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>3,4,1,3,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 6.5<br><sub>10,3,4,1,0</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>2,1,2,4,0</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.4 | 3.8 | 30.4 |
| Donovan Clingan | 100% | 29.1<br><sub>36,35,31,28,27</sub> | 11.8<br><sub>11,17,13,12,6</sub> | 11.5 · 12.5<br><sub>o 50% · u 50%</sub> | 12.2<br><sub>13,13,14,6,10</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>2,3,1,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0<br><sub>2,0,0,2,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.7 | 2.1 | 1.5 | 26.6 |
| Scoot Henderson | 99% | 28.8<br><sub>34,28,33,34,21</sub> | 14.2<br><sub>20,11,26,15,9</sub> | 14.5 · 14.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>5,3,3,3,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 3.2<br><sub>4,2,2,3,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>2,0,4,3,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.9 | 0.3 | 2.5 | 20.4 |
| Sidy Cissoko | 99% | 26.4<br><sub>36,25,28,21,27</sub> | 7.8<br><sub>18,4,2,2,14</sub> | 8.5 · 7.5<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>6,3,4,4,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>0,1,2,3,3</sub> |  | 1.1<br><sub>2,0,0,0,4</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.5 | 1.3 | 13.2 |
| Jayson Kent | 100% | 18.5<br><sub>-,-,6,7,8</sub> | 6.5<br><sub>-,-,3,0,3</sub> |  | 2.5<br><sub>-,-,2,0,1</sub> |  | 0.8<br><sub>-,-,0,0,0</sub> |  | 0.9<br><sub>-,-,1,0,1</sub> |  | 0.7 | 0.2 | 0.8 | 9.8 |
| Robert Williams III | 88% | 17.3<br><sub>-,-,-,17,19</sub> | 5.7<br><sub>-,-,-,0,3</sub> | 6.5 · 6.5<br><sub>o 44% · u 56%</sub> | 7.3<br><sub>-,-,-,10,10</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.6 | 1.3 | 0.8 | 14.2 |
| Chris Youngblood | 96% | 12.4<br><sub>-,-,8,8,14</sub> | 5.2<br><sub>-,-,0,5,0</sub> |  | 1.6<br><sub>-,-,2,0,2</sub> |  | 0.8<br><sub>-,-,0,0,0</sub> |  | 0.7<br><sub>-,-,0,1,0</sub> |  | 0.3 | 0.1 | 0.7 | 7.5 |
| Micah Potter | 86% | 12.1<br><sub>17,12,16,10,16</sub> | 4.5<br><sub>6,0,3,0,2</sub> |  | 3.4<br><sub>5,4,5,2,5</sub> |  | 0.9<br><sub>2,0,3,1,2</sub> |  | 0.5<br><sub>2,0,0,0,0</sub> |  | 0.3 | 0.3 | 0.6 | 8.8 |
| Branden Carlson | 80% | 7.1<br><sub>8,9,-,2,5</sub> | 2.0<br><sub>0,4,-,0,0</sub> |  | 1.8<br><sub>2,2,-,1,2</sub> |  | 0.3<br><sub>1,0,-,0,1</sub> |  | 0.1<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.3 | 0.4 | 4.2 |
| Yang Hansen | 64% | 6.8<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.6 | 4.9 |
| John Tonje | 63% | 6.0<br><sub>-,-,-,2,5</sub> | 2.4<br><sub>-,-,-,0,2</sub> |  | 1.2<br><sub>-,-,-,0,1</sub> |  | 0.5<br><sub>-,-,-,0,0</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.2 | 0.1 | 0.4 | 4.2 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-12/`._
