# NBA model · Mon 21 Dec 2026 (US date)

Updated **Tue 22 Dec, 02:38 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-21/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Max Strus PTS over 10.5 (11+) | DEN @ LAC | sportsbet | 2.05 | 1.94 | 1.73 | 57.8% | 49.8% | 51.6% | +5.8% | +18.4% | 1.4% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Baba Miller PTS over 19.5 (20+) | DEN @ LAC | draftkings | 30.00 | 22.42 | 11.02 | 9.1% | 3.1% | 4.5% | +33.8% | +172.1% | 0.3% |
| Baba Miller PRA over 24.5 (25+) | DEN @ LAC | draftkings | 11.20 | 8.84 | 4.66 | 21.5% | 8.3% | 11.3% | +26.7% | +140.5% | 0.7% |
| Baba Miller PRA over 29.5 (30+) | DEN @ LAC | draftkings | 25.00 | 20.58 | 11.47 | 8.7% | 3.7% | 4.9% | +21.6% | +117.9% | 0.2% |
| Baba Miller AST over 5.5 (6+) | DEN @ LAC | draftkings | 17.20 | 14.62 | 8.59 | 11.7% | 5.4% | 6.8% | +17.6% | +100.3% | 0.3% |
| Baba Miller PR over 24.5 (25+) | DEN @ LAC | draftkings | 18.20 | 15.67 | 9.41 | 10.6% | 5.1% | 6.4% | +16.1% | +93.5% | 0.2% |
| Baba Miller PR over 19.5 (20+) | DEN @ LAC | draftkings | 7.00 | 6.11 | 3.74 | 26.7% | 13.4% | 16.4% | +14.6% | +86.9% | 0.6% |
| Max Strus AST over 5.5 (6+) | DEN @ LAC | draftkings | 10.20 | 8.97 | 5.57 | 18.0% | 9.2% | 11.2% | +13.7% | +83.2% | 0.4% |
| Brandon Ingram AST over 7.5 (8+) | DEN @ LAC | draftkings | 14.60 | 12.99 | 8.23 | 12.2% | 6.4% | 7.7% | +12.4% | +77.5% | 0.2% |
| LAC to win | DEN @ LAC | unibet | 5.10 | 4.72 | 3.67 | 27.2% | 21.2% | 21.2% | +8.1% | +38.8% | 0.5% |
| Baba Miller STL over 1.5 (2+) | DEN @ LAC | draftkings | 6.98 | 6.51 | 4.53 | 22.1% | 13.4% | 15.3% | +7.2% | +54.1% | 0.3% |
| Brandon Ingram AST over 5.5 (6+) | DEN @ LAC | draftkings | 4.68 | 4.40 | 3.11 | 32.1% | 20.0% | 22.7% | +6.3% | +50.3% | 0.4% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Baba Miller PTS over 9.5 (10+) | DEN @ LAC | draftkings | 2.91 | 2.60 | 1.67 | 60.0% | 32.1% | 38.4% | +11.8% | +74.7% | 1.6% |
| Baba Miller PA over 9.5 (10+) | DEN @ LAC | draftkings | 1.92 | 1.80 | 1.26 | 79.4% | 48.7% | 55.7% | +6.7% | +52.2% | 1.8% |
| Baba Miller PR over 14.5 (15+) | DEN @ LAC | draftkings | 2.71 | 2.56 | 1.83 | 54.7% | 34.5% | 39.1% | +5.8% | +48.1% | 0.9% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| DEN @ LAC | Tue 22 Dec 14:30 | 118.7–110.1 | DEN 73% | 1.37 / 3.67 | LAC +8.5 | 228.5 | LAC +10.5 covers 56%; o229.5 48% |

### DEN @ LAC
Out: Bradley Beal (LAC), Darius Garland (LAC), Isaiah Jackson (LAC), Trevon Brazile (DEN), Bryce Hopkins (DEN), Cam Whitmore (DEN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Max Strus PTS over 10.5 (11+) | DEN @ LAC | sportsbet | 2.05 | 1.94 | 1.73 | 57.8% | 49.8% | 51.6% | +5.8% | +18.4% | 1.4% |
| Rui Hachimura PTS under 13.5 | DEN @ LAC | tab | 1.80 | 1.78 | 1.49 | 67.3% | 53.0% | 56.3% | +1.3% | +21.1% | 0.4% |
| Kobe Sanders PTS over 9.5 (10+) | DEN @ LAC | draftkings | 2.05 | 2.03 | 1.73 | 57.9% | 46.9% | 49.4% | +1.2% | +18.6% | 0.3% |
| Brook Lopez PTS over 11.5 (12+) | DEN @ LAC | draftkings | 1.95 | 1.93 | 1.69 | 59.1% | 49.5% | 51.7% | +0.9% | +15.3% | 0.2% |
| Keaton Wagler PTS under 15.5 | DEN @ LAC | sportsbet | 1.93 | 1.91 | 1.59 | 62.9% | 49.3% | 52.4% | +0.9% | +21.2% | 0.2% |
| Rui Hachimura PTS under 12.5 | DEN @ LAC | draftkings | 1.96 | 1.95 | 1.64 | 60.9% | 48.5% | 51.3% | +0.7% | +19.4% | 0.2% |
| Kobe Sanders PTS over 8.5 (9+) | DEN @ LAC | ladbrokes_au | 1.82 | 1.82 | 1.52 | 65.9% | 51.9% | 55.1% | +0.2% | +19.9% | 0.1% |
| Rui Hachimura 3PM under 1.5 | DEN @ LAC | draftkings | 2.41 | 2.41 | 1.95 | 51.2% | 38.8% | 41.6% | +0.2% | +23.3% | 0.0% |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 33.6<br><sub>37,32,33,39,39</sub> | 22.9<br><sub>17,31,20,33,29</sub> | 24.5 · 24.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>2,5,2,5,7</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.7<br><sub>7,4,2,10,10</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>1,5,2,4,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.6 | 2.4 | 32.7 |
| Nikola Jokic | 99% | 33.5<br><sub>32,30,34,39,37</sub> | 23.8<br><sub>18,19,30,29,18</sub> | 24.5 · 24.5<br><sub>o 49% · u 51%</sub> | 10.5<br><sub>4,5,5,11,4</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 9.2<br><sub>7,10,6,9,7</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>2,0,1,2,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.3 | 0.7 | 3.5 | 43.4 |
| Christian Braun | 99% | 28.5<br><sub>30,29,32,33,33</sub> | 10.6<br><sub>10,19,9,6,9</sub> | 11.5 · 11.5<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>4,2,7,3,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>4,2,1,3,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1<br><sub>1,3,1,0,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.3 | 1.0 | 16.9 |
| Rui Hachimura | 99% | 27.5<br><sub>-,-,-,-,33</sub> | 11.7<br><sub>-,-,-,-,9</sub> | 12.5 · 13.5<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>-,-,-,-,6</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>-,-,-,-,0</sub> |  | 1.6<br><sub>-,-,-,-,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.3 | 0.9 | 17.9 |
| Cameron Johnson | 99% | 26.1<br><sub>21,23,26,27,29</sub> | 12.1<br><sub>13,13,9,8,14</sub> | 11.5 · 12.5<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>1,5,3,3,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>0,8,2,1,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>3,2,1,2,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.2 | 0.9 | 17.7 |
| Derrick Jones Jr. | 99% | 21.4<br><sub>-,-,-,-,21</sub> | 8.0<br><sub>-,-,-,-,12</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>-,-,-,-,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.0<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 0.8 | 0.6 | 0.8 | 12.4 |
| DeMar DeRozan | 98% | 17.7<br><sub>23,21,22,21,13</sub> | 9.0<br><sub>15,9,17,12,4</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>2,1,4,4,4</sub> |  | 2.1<br><sub>3,4,1,4,1</sub> |  | 0.2<br><sub>0,0,1,0,0</sub> |  | 0.6 | 0.2 | 0.9 | 13.1 |
| Kris Dunn | 99% | 16.4<br><sub>-,-,-,-,16</sub> | 4.4<br><sub>-,-,-,-,5</sub> | 3.5 · –<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>-,-,-,-,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.4<br><sub>-,-,-,-,1</sub> |  | 1.1 | 0.2 | 0.9 | 9.0 |
| Marvin Bagley III | 99% | 13.0<br><sub>12,15,14,20,11</sub> | 6.5<br><sub>5,8,10,6,6</sub> |  | 3.6<br><sub>3,2,1,5,2</sub> |  | 0.7<br><sub>0,0,2,0,0</sub> |  | 0.3<br><sub>1,0,2,0,0</sub> |  | 0.4 | 0.4 | 0.6 | 10.7 |
| Julian Strawther | 91% | 12.8<br><sub>23,16,16,22,9</sub> | 6.5<br><sub>17,17,10,10,0</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>5,5,1,1,2</sub> |  | 1.1<br><sub>2,1,4,2,1</sub> |  | 0.8<br><sub>3,2,0,2,0</sub> |  | 0.4 | 0.1 | 0.7 | 9.4 |
| Spencer Jones | 72% | 9.3<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.3 |
| Ryan Nembhard | 67% | 7.9<br><sub>11,16,15,9,-</sub> | 2.7<br><sub>0,5,5,0,-</sub> |  | 0.8<br><sub>2,0,2,2,-</sub> |  | 1.6<br><sub>2,3,3,2,-</sub> |  | 0.2<br><sub>0,1,1,0,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.1 |
| Tyus Jones | 48% | 6.2<br><sub>4,3,-,-,-</sub> | 1.8<br><sub>0,0,-,-,-</sub> |  | 0.6<br><sub>0,0,-,-,-</sub> |  | 1.1<br><sub>0,0,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.4 |
| Alpha Diallo | 47% | 6.1<br><sub>4,3,-,-,-</sub> | 2.2<br><sub>2,0,-,-,-</sub> |  | 1.1<br><sub>1,1,-,-,-</sub> |  | 0.5<br><sub>0,0,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Max Strus | 99% | 31.9<br><sub>21,24,20,26,36</sub> | 12.3<br><sub>5,3,3,8,25</sub> | 9.5 · 10.5<br><sub>o 53% · u 47%</sub> | 5.1<br><sub>4,9,3,2,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>1,1,0,2,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.4<br><sub>1,1,1,2,7</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.8 | 0.1 | 1.5 | 21.1 |
| Brandon Ingram | 98% | 31.3<br><sub>35,41,26,9,30</sub> | 19.6<br><sub>18,22,12,5,22</sub> | 16.5 · 16.5<br><sub>o 53% · u 47%</sub> | 4.9<br><sub>4,6,4,4,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>8,6,1,3,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.5<br><sub>2,1,1,0,3</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.8 | 0.7 | 2.7 | 29.2 |
| Aaron Gordon | 99% | 28.8<br><sub>18,26,27,-,-</sub> | 13.0<br><sub>2,5,8,-,-</sub> | 13.5 · 12.5<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>3,4,8,-,-</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>5,3,2,-,-</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>0,1,0,-,-</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.5 | 1.4 | 21.4 |
| Kobe Sanders | 93% | 28.8<br><sub>14,14,24,26,29</sub> | 11.2<br><sub>6,6,9,6,9</sub> | 8.5 · 9.5<br><sub>o 55% · u 45%</sub> | 3.2<br><sub>1,3,3,2,0</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.6<br><sub>0,1,2,0,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>2,2,3,0,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.2 | 1.3 | 17.1 |
| Keaton Wagler | 99% | 28.5<br><sub>16,17,26,24,28</sub> | 14.2<br><sub>10,7,14,20,9</sub> | 15.5 · 15.5<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>8,2,3,4,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>1,3,2,1,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>1,1,1,3,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.1 | 1.8 | 21.9 |
| Brook Lopez | 99% | 27.4<br><sub>23,27,22,18,28</sub> | 13.7<br><sub>7,0,7,9,21</sub> | 11.5 · 11.5<br><sub>o 52% · u 48%</sub> | 5.3<br><sub>2,2,3,2,8</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>1,2,0,2,1</sub> |  | 1.8<br><sub>0,0,1,3,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.6 | 0.9 | 1.1 | 21.2 |
| Baba Miller | 72% | 26.1<br><sub>14,-,16,31,26</sub> | 11.6<br><sub>16,-,4,7,15</sub> |  | 4.4<br><sub>2,-,2,5,9</sub> |  | 3.1<br><sub>0,-,1,3,3</sub> |  | 0.7<br><sub>0,-,0,1,0</sub> |  | 0.9 | 0.6 | 1.3 | 19.1 |
| Yanic Konan Niederhauser | 88% | 20.7<br><sub>-,-,-,20,-</sub> | 7.0<br><sub>-,-,-,9,-</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 5.2<br><sub>-,-,-,7,-</sub> |  | 0.8<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.6 | 1.1 | 1.4 | 13.0 |
| Gradey Dick | 63% | 19.4<br><sub>-,-,9,18,17</sub> | 8.4<br><sub>-,-,9,5,5</sub> |  | 3.0<br><sub>-,-,2,0,6</sub> |  | 1.2<br><sub>-,-,0,0,2</sub> |  | 0.8<br><sub>-,-,1,1,1</sub> |  | 0.7 | 0.1 | 0.8 | 12.6 |
| Cam Christie | 52% | 14.9<br><sub>-,-,-,15,-</sub> | 5.4<br><sub>-,-,-,7,-</sub> |  | 2.0<br><sub>-,-,-,1,-</sub> |  | 1.2<br><sub>-,-,-,2,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.6 | 0.1 | 0.8 | 8.7 |
| Jalen Pickett | 38% | 14.1<br><sub>-,-,-,12,-</sub> | 5.3<br><sub>-,-,-,8,-</sub> |  | 1.8<br><sub>-,-,-,1,-</sub> |  | 2.5<br><sub>-,-,-,3,-</sub> |  | 0.7<br><sub>-,-,-,2,-</sub> |  | 0.4 | 0.1 | 0.8 | 9.6 |
| Zeke Nnaji | 52% | 14.0<br><sub>-,-,-,-,-</sub> | 5.0<br><sub>-,-,-,-,-</sub> |  | 3.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.6 | 0.6 | 8.7 |
| Nick Martinelli | 52% | 12.3<br><sub>-,-,3,11,-</sub> | 4.9<br><sub>-,-,0,4,-</sub> |  | 3.3<br><sub>-,-,1,5,-</sub> |  | 1.3<br><sub>-,-,0,3,-</sub> |  | 0.4<br><sub>-,-,0,0,-</sub> |  | 0.4 | 0.2 | 0.7 | 9.4 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-21/`._
