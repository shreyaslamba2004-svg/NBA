# NBA model · Sun 13 Dec 2026 (US date)

Updated **Mon 14 Dec, 10:29 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-13/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| LAC to win | LAC @ SAS | draftkings | 3.84 | 3.37 | 3.79 | 26.4% | 29.7% | 29.7% | +13.9% | +1.2% | 1.2% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tobias Harris REB over 7.5 (8+) | LAC @ SAS | draftkings | 13.80 | 11.78 | 6.92 | 14.4% | 6.8% | 8.5% | +17.2% | +99.5% | 0.3% |
| Tobias Harris REB over 5.5 (6+) | LAC @ SAS | draftkings | 4.81 | 4.39 | 2.91 | 34.3% | 19.4% | 22.8% | +9.5% | +65.1% | 0.6% |
| Victor Wembanyama AST over 5.5 (6+) | LAC @ SAS | draftkings | 6.63 | 6.12 | 4.16 | 24.1% | 14.1% | 16.3% | +8.2% | +59.4% | 0.4% |
| Victor Wembanyama AST over 7.5 (8+) | LAC @ SAS | draftkings | 21.00 | 19.61 | 13.59 | 7.4% | 4.5% | 5.1% | +7.1% | +54.5% | 0.1% |
| Domantas Sabonis REB over 19.5 (20+) | NOP @ SAC | draftkings | 15.80 | 14.81 | 10.37 | 9.6% | 5.9% | 6.8% | +6.7% | +52.4% | 0.1% |
| Victor Wembanyama BLK over 5.5 (6+) | LAC @ SAS | draftkings | 10.80 | 10.22 | 7.31 | 13.7% | 8.6% | 9.8% | +5.6% | +47.7% | 0.1% |
| Domantas Sabonis REB over 17.5 (18+) | NOP @ SAC | draftkings | 8.50 | 8.08 | 5.84 | 17.1% | 11.0% | 12.4% | +5.1% | +45.6% | 0.2% |
| Victor Wembanyama BLK over 4.5 (5+) | LAC @ SAS | draftkings | 5.69 | 5.42 | 3.92 | 25.5% | 16.4% | 18.5% | +5.1% | +45.2% | 0.3% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| LAC @ SAS | Mon 14 Dec 11:00 | 105.8–114.7 | LAC 26% | 3.79 / 1.36 | SAS -8.5 | 220.5 | SAS -8.5 covers 51%; o219.5 52% |
| NOP @ SAC | Mon 14 Dec 13:00 | 115.3–111.9 | NOP 59% | 1.69 / 2.45 | SAC +3.5 | 227.5 | SAC +4.5 covers 53%; o230.5 42% |

### LAC @ SAS
Out: De'Aaron Fox (SAS), Dylan Harper (SAS), Keldon Johnson (SAS), Bradley Beal (LAC), Yanic Konan Niederhauser (LAC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Vassell PTS under 15.5 | LAC @ SAS | sportsbet | 1.96 | 1.90 | 1.67 | 59.8% | 50.7% | 52.7% | +3.5% | +17.2% | 0.9% |
| Stephon Castle PTS under 21.5 | LAC @ SAS | pointsbetau | 2.00 | 1.95 | 1.76 | 57.0% | 49.8% | 51.4% | +2.8% | +13.9% | 0.7% |
| Julian Champagnie PTS under 11.5 | LAC @ SAS | sportsbet | 2.00 | 1.97 | 1.81 | 55.3% | 49.6% | 50.9% | +1.8% | +10.7% | 0.4% |
| Derrick Jones Jr. PTS under 8.5 | LAC @ SAS | tab | 2.00 | 1.97 | 2.11 | 47.3% | 51.8% | 50.8% | +1.5% | -5.3% | 0.4% |
| Brook Lopez PTS over 9.5 (10+) | LAC @ SAS | draftkings | 1.93 | 1.91 | 1.79 | 56.0% | 51.3% | 52.4% | +1.3% | +8.3% | 0.3% |
| Darius Garland PTS under 18.5 | LAC @ SAS | tab | 1.95 | 1.93 | 1.75 | 57.2% | 50.3% | 51.9% | +1.2% | +11.7% | 0.3% |
| Victor Wembanyama AST over 3.5 (4+) | LAC @ SAS | draftkings | 2.23 | 2.21 | 1.77 | 56.5% | 42.1% | 45.3% | +1.1% | +26.0% | 0.2% |
| Devin Vassell PTS under 16.5 | LAC @ SAS | pointsbetau | 1.83 | 1.83 | 1.53 | 65.5% | 51.4% | 54.6% | +0.1% | +20.2% | 0.0% |

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram | 98% | 33.7<br><sub>30,34,-,37,35</sub> | 19.8<br><sub>8,18,-,35,18</sub> | 19.5 · 20.5<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>7,6,-,4,4</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>4,9,-,4,8</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.5<br><sub>0,4,-,2,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.6 | 2.7 | 29.7 |
| Darius Garland | 99% | 31.3<br><sub>34,33,20,32,34</sub> | 18.1<br><sub>10,28,8,16,22</sub> | 17.5 · 18.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>1,2,3,2,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 6.3<br><sub>8,7,8,7,7</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>1,5,1,1,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.2 | 2.9 | 26.9 |
| Rui Hachimura | 99% | 29.1<br><sub>33,32,-,24,30</sub> | 12.8<br><sub>19,17,-,7,16</sub> | 11.5 · 12.5<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>7,2,-,2,11</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>2,1,-,0,0</sub> |  | 1.6<br><sub>3,3,-,1,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.3 | 1.0 | 19.4 |
| Derrick Jones Jr. | 99% | 26.5<br><sub>26,28,33,30,25</sub> | 9.4<br><sub>16,11,27,9,6</sub> | 7.5 · 8.5<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>7,3,7,5,6</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.2<br><sub>2,0,0,1,3</sub> |  | 1.0<br><sub>1,0,4,0,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.0 | 0.7 | 0.9 | 14.7 |
| Brook Lopez | 99% | 23.4<br><sub>28,15,29,26,23</sub> | 11.2<br><sub>14,6,26,1,7</sub> | 9.5 · 9.5<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>6,4,11,7,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>3,2,2,1,1</sub> |  | 1.3<br><sub>1,2,4,0,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.8 | 0.9 | 17.4 |
| Max Strus | 99% | 22.5<br><sub>25,30,28,24,21</sub> | 6.9<br><sub>12,3,3,10,5</sub> | 6.5 · 6.5<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>3,5,5,4,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>4,4,3,5,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>4,1,1,1,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.6 | 0.1 | 0.9 | 12.9 |
| Kris Dunn | 99% | 19.6<br><sub>21,24,28,21,15</sub> | 4.9<br><sub>9,2,5,5,0</sub> |  | 3.0<br><sub>2,7,2,6,3</sub> |  | 2.6<br><sub>3,1,4,2,4</sub> |  | 0.4<br><sub>1,0,0,1,0</sub> |  | 1.2 | 0.2 | 0.8 | 10.6 |
| Keaton Wagler | 99% | 18.0<br><sub>19,15,29,17,16</sub> | 8.9<br><sub>4,9,29,9,10</sub> | 8.5 · 8.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>2,2,3,1,8</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>4,1,4,1,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9<br><sub>0,1,4,0,1</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 0.5 | 0.2 | 1.4 | 13.6 |
| Kobe Sanders | 88% | 14.5<br><sub>6,-,30,7,14</sub> | 5.0<br><sub>0,-,7,2,6</sub> |  | 1.7<br><sub>2,-,5,1,1</sub> |  | 1.1<br><sub>0,-,2,0,0</sub> |  | 0.6<br><sub>0,-,1,0,2</sub> |  | 0.6 | 0.1 | 0.6 | 7.9 |
| Isaiah Jackson | 99% | 13.4<br><sub>17,17,14,22,11</sub> | 6.0<br><sub>11,10,11,10,7</sub> | 6.5 · 6.5<br><sub>o 45% · u 55%</sub> | 3.9<br><sub>4,6,5,4,3</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.0<br><sub>2,0,2,1,0</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.6 | 0.7 | 10.9 |
| Baba Miller | 66% | 11.6<br><sub>-,12,18,-,14</sub> | 5.3<br><sub>-,0,4,-,16</sub> |  | 1.8<br><sub>-,2,6,-,2</sub> |  | 1.1<br><sub>-,1,2,-,0</sub> |  | 0.2<br><sub>-,0,1,-,0</sub> |  | 0.4 | 0.2 | 0.6 | 8.3 |
| Gradey Dick | 48% | 9.4<br><sub>-,-,11,-,-</sub> | 3.4<br><sub>-,-,2,-,-</sub> |  | 1.5<br><sub>-,-,2,-,-</sub> |  | 0.5<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 5.3 |
| Jalen Pickett | 26% | 6.1<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |
| Blake Wesley | 52% | 5.7<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.7 |

</details>

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Victor Wembanyama | 99% | 35.0<br><sub>-,35,36,35,39</sub> | 36.1<br><sub>-,34,40,35,30</sub> | 30.5 · 31.5<br><sub>o 52% · u 48%</sub> | 12.8<br><sub>-,11,6,14,14</sub> | 12.5<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>-,5,2,1,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>-,3,3,4,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.3 | 3.3 | 3.1 | 53.0 |
| Stephon Castle | 99% | 34.3<br><sub>36,-,34,32,36</sub> | 21.1<br><sub>27,-,14,20,15</sub> | 21.5 · 22.5<br><sub>o 47% · u 53%</sub> | 5.7<br><sub>11,-,9,4,5</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 8.2<br><sub>8,-,4,4,5</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>5,-,3,2,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.4 | 3.6 | 35.1 |
| Devin Vassell | 99% | 33.6<br><sub>36,32,32,35,32</sub> | 14.7<br><sub>17,17,7,16,13</sub> | 15.5 · 15.5<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>4,3,2,3,6</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 3.8<br><sub>9,3,2,5,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>5,2,1,3,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4 | 0.6 | 1.1 | 22.8 |
| Julian Champagnie | 99% | 30.8<br><sub>35,28,21,32,30</sub> | 11.4<br><sub>27,0,6,6,5</sub> | 12.5 · 11.5<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>5,5,2,7,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>4,2,2,2,3</sub> |  | 2.2<br><sub>7,0,2,2,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.6 | 0.9 | 18.9 |
| Tobias Harris | 96% | 23.0 | 11.8 | 9.5 · 9.5<br><sub>o 53% · u 47%</sub> | 4.7 | 3.5<br><sub>o 51% · u 49%</sub> | 1.7 |  | 0.9 | 0.5<br><sub>o 62% · u 38%</sub> | 0.9 | 0.5 | 1.1 | 18.3 |
| Carter Bryant | 98% | 20.0<br><sub>23,26,14,17,22</sub> | 5.8<br><sub>12,5,0,0,7</sub> |  | 3.7<br><sub>5,7,0,2,3</sub> |  | 1.3<br><sub>1,2,0,1,0</sub> |  | 0.9<br><sub>3,1,0,0,1</sub> |  | 0.4 | 0.6 | 0.8 | 10.8 |
| Luke Kornet | 99% | 16.0<br><sub>23,13,12,-,-</sub> | 4.4<br><sub>5,4,4,-,-</sub> |  | 4.6<br><sub>3,3,2,-,-</sub> |  | 1.4<br><sub>2,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.4 | 0.6 | 0.5 | 10.4 |
| Harrison Barnes | 88% | 15.9<br><sub>12,13,-,11,14</sub> | 5.2<br><sub>4,4,-,0,0</sub> |  | 2.0<br><sub>3,0,-,2,2</sub> |  | 1.1<br><sub>1,1,-,3,0</sub> |  | 0.7<br><sub>1,0,-,0,0</sub> |  | 0.4 | 0.1 | 0.5 | 8.3 |
| Jordan McLaughlin | 76% | 13.9<br><sub>8,12,-,11,6</sub> | 4.0<br><sub>0,4,-,8,0</sub> |  | 1.8<br><sub>1,0,-,1,1</sub> |  | 1.8<br><sub>0,1,-,0,0</sub> |  | 0.4<br><sub>0,0,-,2,0</sub> |  | 0.8 | 0.1 | 0.6 | 7.6 |
| Tarris Reed Jr. | 63% | 9.8<br><sub>9,-,-,11,9</sub> | 2.4<br><sub>0,-,-,0,0</sub> |  | 3.9<br><sub>3,-,-,6,2</sub> |  | 0.5<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.4 | 0.7 | 6.7 |
| Ja'Kobi Gillespie | 52% | 8.4<br><sub>3,-,-,-,-</sub> | 2.8<br><sub>0,-,-,-,-</sub> |  | 1.1<br><sub>0,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.6 |
| David Jones Garcia | 52% | 6.8<br><sub>-,-,-,1,-</sub> | 2.6<br><sub>-,-,-,0,-</sub> |  | 1.3<br><sub>-,-,-,2,-</sub> |  | 1.0<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.1 | 0.5 | 4.9 |

</details>


### NOP @ SAC
Out: Jonathan Mogbo (SAC), Keegan Murray (SAC), Ben Simmons (SAC), Jaron Pierre Jr. (NOP)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 115.3–111.9 | NOP 59% | 1.69 / 2.45 | SAC +3.5 | 227.5 | SAC +4.5 covers 53%; o230.5 42% |
| Expected (weighted by chance each plays) | 115.4–112.0 | NOP 59% | 1.69 / 2.44 | SAC +3.5 | 227.5 | SAC +4.5 covers 53%; o230.5 43% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bennedict Mathurin (NOP) | Questionable | 55% | 9.9 | 4.7 | 1.7 | 0.8 | 0.3 | 0.3 | 0.1 | 0.6 | 7.1 | small |

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson | 91% | 32.6<br><sub>-,38,35,32,39</sub> | 23.0<br><sub>-,34,18,29,31</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 6.0<br><sub>-,12,5,9,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.7<br><sub>-,5,5,3,6</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 0.5<br><sub>-,2,0,2,1</sub> |  | 1.3 | 0.8 | 2.2 | 32.8 |
| Saddiq Bey | 99% | 29.6<br><sub>31,29,32,27,32</sub> | 14.8<br><sub>6,12,20,7,11</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>7,3,4,3,5</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>5,0,3,4,2</sub> |  | 2.1<br><sub>0,2,3,2,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.2 | 1.0 | 21.9 |
| Michael Porter Jr. | 96% | 29.4<br><sub>37,38,41,32,42</sub> | 17.4<br><sub>23,24,35,21,21</sub> | 19.5 · –<br><sub>o 44% · u 56%</sub> | 5.6<br><sub>7,8,6,6,13</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>3,5,2,1,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.6<br><sub>4,6,6,5,3</sub> | 3.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.3 | 1.8 | 25.1 |
| Jeremiah Fears | 99% | 29.1<br><sub>37,37,34,25,24</sub> | 16.4<br><sub>11,21,20,14,4</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 4.1<br><sub>2,3,7,4,2</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.2<br><sub>5,6,10,3,2</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 1.3<br><sub>1,0,0,2,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.5 | 2.4 | 25.7 |
| Jalen Green | 99% | 27.1<br><sub>-,-,-,28,31</sub> | 14.6<br><sub>-,-,-,19,12</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>-,-,-,2,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>-,-,-,1,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>-,-,-,3,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.3 | 1.9 | 21.1 |
| Herbert Jones | 99% | 23.9<br><sub>32,-,-,15,29</sub> | 6.5<br><sub>2,-,-,3,3</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>5,-,-,3,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>2,-,-,1,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9<br><sub>0,-,-,1,1</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.3 | 0.4 | 1.2 | 11.3 |
| Derik Queen | 99% | 20.5<br><sub>31,19,20,15,24</sub> | 10.8<br><sub>22,7,12,7,14</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 6.2<br><sub>12,4,10,4,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>1,3,1,2,1</sub> |  | 0.4<br><sub>2,1,0,0,0</sub> |  | 0.9 | 1.0 | 1.9 | 19.3 |
| Yves Missi | 98% | 16.7<br><sub>12,-,17,13,20</sub> | 4.6<br><sub>2,-,2,2,7</sub> | 4.5 · –<br><sub>o 49% · u 51%</sub> | 5.7<br><sub>5,-,9,5,5</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 0.9<br><sub>0,-,1,0,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.3 | 1.1 | 0.7 | 11.2 |
| Trendon Watford | 91% | 14.8<br><sub>24,22,18,18,14</sub> | 5.0<br><sub>10,7,2,3,4</sub> |  | 2.9<br><sub>3,6,4,5,0</sub> |  | 1.4<br><sub>1,2,1,2,0</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.5 | 0.4 | 0.9 | 9.2 |
| Bryce McGowens | 66% | 11.0<br><sub>11,34,31,15,-</sub> | 4.3<br><sub>3,18,22,10,-</sub> |  | 1.3<br><sub>3,2,6,1,-</sub> |  | 0.7<br><sub>1,2,3,0,-</sub> |  | 0.4<br><sub>0,4,3,2,-</sub> |  | 0.5 | 0.2 | 0.3 | 6.3 |
| Karlo Matkovic | 62% | 8.9<br><sub>4,10,-,-,-</sub> | 2.9<br><sub>0,1,-,-,-</sub> |  | 2.0<br><sub>0,3,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.3 | 0.4 | 0.4 | 5.3 |
| DeAndre Jordan | 35% | 8.5<br><sub>-,26,-,-,-</sub> | 2.4<br><sub>-,3,-,-,-</sub> |  | 3.5<br><sub>-,11,-,-,-</sub> |  | 0.4<br><sub>-,1,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.4 | 0.4 | 6.3 |
| Terance Mann | 52% | 8.0<br><sub>-,-,-,5,-</sub> | 2.1<br><sub>-,-,-,2,-</sub> |  | 1.1<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.8 |

</details>

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 37.2<br><sub>38,40,34,37,41</sub> | 26.2<br><sub>31,32,23,22,29</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>6,2,3,3,8</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 7.4<br><sub>5,7,4,5,7</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>2,2,4,2,4</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.3 | 3.6 | 37.3 |
| De'Andre Hunter | 96% | 34.5<br><sub>30,36,35,37,37</sub> | 16.0<br><sub>4,7,9,26,25</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>3,1,2,10,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>1,3,2,4,1</sub> |  | 2.0<br><sub>0,0,1,3,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.9 | 0.2 | 1.8 | 23.4 |
| Domantas Sabonis | 99% | 31.0<br><sub>31,16,33,30,29</sub> | 15.1<br><sub>14,6,21,8,5</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 13.1<br><sub>19,7,11,13,13</sub> | 11.5<br><sub>o 55% · u 45%</sub> | 5.2<br><sub>3,2,6,4,1</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.3 | 2.5 | 33.4 |
| Zach LaVine | 88% | 29.5<br><sub>-,-,-,-,-</sub> | 17.7<br><sub>-,-,-,-,-</sub> | 14.5 · –<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.6<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.6<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 0.8 | 0.3 | 2.0 | 23.4 |
| Precious Achiuwa | 99% | 22.0<br><sub>20,35,7,30,20</sub> | 9.4<br><sub>18,14,2,9,9</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>4,8,2,5,7</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>1,4,0,2,1</sub> |  | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.0 | 17.0 |
| Maxime Raynaud | 98% | 18.4<br><sub>-,-,11,15,19</sub> | 9.5<br><sub>-,-,6,4,11</sub> |  | 5.3<br><sub>-,-,2,2,3</sub> |  | 1.4<br><sub>-,-,2,5,2</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.4 | 1.0 | 16.1 |
| Leaky Black | 97% | 16.6<br><sub>19,9,22,16,15</sub> | 4.0<br><sub>0,2,9,4,2</sub> |  | 2.8<br><sub>5,2,4,1,2</sub> |  | 1.2<br><sub>1,1,2,0,0</sub> |  | 0.5<br><sub>0,0,1,0,0</sub> |  | 1.1 | 0.5 | 0.4 | 8.0 |
| Malik Monk | 63% | 15.7<br><sub>27,-,-,-,12</sub> | 8.3<br><sub>15,-,-,-,4</sub> |  | 1.4<br><sub>3,-,-,-,1</sub> |  | 2.8<br><sub>1,-,-,-,1</sub> |  | 1.0<br><sub>3,-,-,-,0</sub> |  | 0.5 | 0.3 | 1.2 | 12.5 |
| Gabe Vincent | 88% | 14.2<br><sub>13,14,14,15,17</sub> | 5.5<br><sub>3,12,6,9,0</sub> |  | 1.1<br><sub>1,1,0,0,0</sub> |  | 1.4<br><sub>0,0,1,5,3</sub> |  | 0.8<br><sub>1,3,2,1,0</sub> |  | 0.5 | 0.1 | 0.7 | 8.0 |
| Emanuel Sharp | 99% | 13.9<br><sub>28,12,29,9,11</sub> | 4.9<br><sub>9,6,17,0,9</sub> |  | 1.1<br><sub>2,0,4,1,1</sub> |  | 0.8<br><sub>2,0,1,0,0</sub> |  | 0.7<br><sub>2,2,3,0,1</sub> |  | 0.7 | 0.2 | 0.6 | 6.8 |
| Dylan Cardwell | 76% | 11.2<br><sub>16,30,6,3,-</sub> | 3.0<br><sub>2,10,0,0,-</sub> |  | 4.2<br><sub>4,10,1,1,-</sub> |  | 0.7<br><sub>0,0,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.4 | 0.9 | 0.5 | 7.9 |
| Daeqwon Plowden | 58% | 9.7<br><sub>-,14,19,13,-</sub> | 3.6<br><sub>-,2,2,3,-</sub> |  | 1.1<br><sub>-,1,3,1,-</sub> |  | 0.5<br><sub>-,1,1,0,-</sub> |  | 0.5<br><sub>-,0,0,1,-</sub> |  | 0.3 | 0.1 | 0.3 | 5.1 |
| Alex Karaban | 47% | 6.7<br><sub>-,-,-,-,-</sub> | 1.1<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.5 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-13/`._
