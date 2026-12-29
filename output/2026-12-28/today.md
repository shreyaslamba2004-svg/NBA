# NBA model · Mon 28 Dec 2026 (US date)

Updated **Tue 29 Dec, 12:38 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-28/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Miles Bridges AST over 3.5 (4+) | GSW @ PHX | draftkings | 3.47 | 3.28 | 2.45 | 40.8% | 26.9% | 30.5% | +5.8% | +41.4% | 0.6% |
| Devin Booker PTS under 30.5 | GSW @ PHX | unibet | 1.92 | 1.83 | 1.55 | 64.6% | 51.4% | 54.8% | +5.1% | +23.8% | 1.4% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Williams PA over 29.5 (30+) | GSW @ PHX | draftkings | 19.80 | 15.62 | 8.86 | 11.3% | 4.7% | 6.4% | +26.7% | +123.4% | 0.4% |
| Brandon Williams PTS over 24.5 (25+) | GSW @ PHX | draftkings | 19.00 | 15.02 | 8.53 | 11.7% | 4.9% | 6.7% | +26.6% | +122.8% | 0.4% |
| Brandon Williams PRA over 34.5 (35+) | GSW @ PHX | draftkings | 23.00 | 18.18 | 10.33 | 9.7% | 4.1% | 5.5% | +26.5% | +122.6% | 0.3% |
| Brandon Williams PA over 24.5 (25+) | GSW @ PHX | draftkings | 9.00 | 7.28 | 4.26 | 23.5% | 10.4% | 13.7% | +23.6% | +111.2% | 0.7% |
| Brandon Williams PR over 29.5 (30+) | GSW @ PHX | draftkings | 21.00 | 17.18 | 10.19 | 9.8% | 4.5% | 5.8% | +22.3% | +106.0% | 0.3% |
| Will Richard REB over 5.5 (6+) | GSW @ PHX | draftkings | 10.90 | 9.14 | 5.61 | 17.8% | 8.6% | 10.9% | +19.3% | +94.4% | 0.5% |
| Brandon Williams PTS over 19.5 (20+) | GSW @ PHX | draftkings | 7.30 | 6.16 | 3.82 | 26.2% | 12.8% | 16.2% | +18.5% | +91.3% | 0.7% |
| Brandon Williams REB over 5.5 (6+) | GSW @ PHX | draftkings | 15.20 | 12.92 | 8.10 | 12.3% | 6.2% | 7.7% | +17.6% | +87.7% | 0.3% |
| Miles Bridges AST over 5.5 (6+) | GSW @ PHX | draftkings | 13.60 | 11.96 | 7.88 | 12.7% | 6.9% | 8.4% | +13.7% | +72.5% | 0.3% |
| Brandon Williams AST over 5.5 (6+) | GSW @ PHX | draftkings | 8.10 | 7.39 | 5.17 | 19.4% | 11.5% | 13.5% | +9.7% | +56.8% | 0.3% |
| Dejounte Murray AST over 7.5 (8+) | GSW @ PHX | draftkings | 15.00 | 13.85 | 9.89 | 10.1% | 6.2% | 7.2% | +8.4% | +51.6% | 0.1% |
| Devin Booker AST over 9.5 (10+) | GSW @ PHX | draftkings | 17.20 | 15.97 | 11.55 | 8.7% | 5.4% | 6.3% | +7.7% | +48.9% | 0.1% |
| Brandon Williams AST over 7.5 (8+) | GSW @ PHX | draftkings | 25.00 | 23.26 | 16.87 | 5.9% | 3.7% | 4.3% | +7.5% | +48.2% | 0.1% |
| Will Richard REB over 7.5 (8+) | GSW @ PHX | draftkings | 30.00 | 28.17 | 20.77 | 4.8% | 3.1% | 3.5% | +6.5% | +44.5% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Williams PA over 19.5 (20+) | GSW @ PHX | draftkings | 3.80 | 3.38 | 2.27 | 44.0% | 24.6% | 29.6% | +12.3% | +67.3% | 1.1% |
| Will Richard REB over 3.5 (4+) | GSW @ PHX | draftkings | 3.19 | 2.93 | 2.08 | 48.0% | 29.3% | 34.1% | +8.8% | +53.3% | 1.0% |
| Brandon Williams PTS over 14.5 (15+) | GSW @ PHX | draftkings | 2.93 | 2.73 | 1.98 | 50.4% | 31.9% | 36.6% | +7.3% | +47.6% | 0.9% |
| Brandon Williams PTS over 11.5 (12+) | GSW @ PHX | pointsbetau | 2.00 | 1.87 | 1.48 | 67.6% | 48.7% | 53.5% | +7.0% | +35.1% | 1.8% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| GSW @ PHX | Tue 29 Dec 13:00 | 107.4–112.9 | GSW 35% | 2.89 / 1.53 | PHX -5.5 | 220.5 | PHX -8.5 covers 42%; o219.5 51% |
| MIN @ DEN | Tue 29 Dec 14:30 | 113.0–119.5 | MIN 32% | 3.09 / 1.48 | DEN -6.5 | 232.5 | DEN -6.5 covers 51%; o230.5 54% |

### GSW @ PHX
Out: Dillon Brooks (PHX), Drew Timme (PHX), Mark Williams (PHX), Jimmy Butler III (GSW), Stephen Curry (GSW), Draymond Green (GSW), Al Horford (GSW), De'Anthony Melton (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker PTS under 30.5 | GSW @ PHX | unibet | 1.92 | 1.83 | 1.55 | 64.6% | 51.4% | 54.8% | +5.1% | +23.8% | 1.4% |
| Charles Bassey PTS under 11.5 | GSW @ PHX | pointsbetau | 2.00 | 1.92 | 1.68 | 59.5% | 49.6% | 52.1% | +4.3% | +19.1% | 1.1% |
| Khaman Maluach PTS under 8.5 | GSW @ PHX | tab | 1.95 | 1.90 | 1.72 | 58.1% | 50.7% | 52.6% | +2.7% | +13.4% | 0.7% |
| Ryan Dunn PTS over 4.5 (5+) | GSW @ PHX | draftkings | 1.93 | 1.88 | 1.58 | 63.2% | 49.9% | 53.3% | +2.7% | +21.8% | 0.7% |
| Miles Bridges AST over 2.5 (3+) | GSW @ PHX | draftkings | 1.97 | 1.95 | 1.62 | 61.7% | 47.6% | 51.2% | +1.0% | +21.5% | 0.2% |
| Gary Payton II PTS over 7.5 (8+) | GSW @ PHX | tab | 1.95 | 1.94 | 1.61 | 61.9% | 48.0% | 51.5% | +0.6% | +20.9% | 0.2% |
| Charles Bassey PR under 21.5 | GSW @ PHX | draftkings | 1.87 | 1.86 | 1.55 | 64.4% | 50.0% | 53.7% | +0.3% | +20.3% | 0.1% |
| Gui Santos PTS over 10.5 (11+) | GSW @ PHX | draftkings | 1.90 | 1.90 | 1.71 | 58.6% | 50.7% | 52.8% | +0.3% | +11.5% | 0.1% |

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 100% | 34.3<br><sub>34,33,37,34,36</sub> | 19.4<br><sub>15,29,24,16,12</sub> | 17.5 · 17.5<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>5,4,5,5,3</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 4.8<br><sub>3,11,1,3,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.8<br><sub>3,7,5,3,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.2 | 2.4 | 29.4 |
| Yaxel Lendeborg | 100% | 34.0<br><sub>34,33,34,36,34</sub> | 19.3<br><sub>26,13,9,15,28</sub> | 18.5 · 18.5<br><sub>o 50% · u 50%</sub> | 7.0<br><sub>6,4,10,7,11</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 5.4<br><sub>4,6,8,8,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.7<br><sub>2,1,1,1,4</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.6 | 3.1 | 31.8 |
| Gui Santos | 100% | 28.8<br><sub>24,27,23,30,30</sub> | 12.4<br><sub>2,18,2,17,14</sub> | 10.5 · 10.5<br><sub>o 53% · u 47%</sub> | 5.0<br><sub>5,3,1,6,10</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>3,3,2,3,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.4<br><sub>0,4,0,1,4</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.9 | 0.4 | 1.9 | 20.7 |
| Will Richard | 100% | 28.0<br><sub>16,25,11,14,12</sub> | 8.0<br><sub>3,15,0,0,0</sub> | 7.5 · 7.5<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>6,2,0,2,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>0,1,0,2,3</sub> |  | 1.1<br><sub>1,1,0,0,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.3 | 0.3 | 1.2 | 13.5 |
| Brandon Williams | 98% | 24.5<br><sub>19,16,16,20,16</sub> | 15.6<br><sub>11,4,17,9,7</sub> | 11.5 · 11.5<br><sub>o 54% · u 46%</sub> | 3.2<br><sub>3,1,1,4,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 3.7<br><sub>2,3,2,3,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.1<br><sub>0,0,2,0,0</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.4 | 2.0 | 22.5 |
| Gary Payton II | 98% | 24.0<br><sub>19,13,13,14,21</sub> | 9.6<br><sub>11,4,4,4,4</sub> |  | 4.6<br><sub>7,3,5,5,5</sub> |  | 2.3<br><sub>5,1,1,1,4</sub> |  | 0.8<br><sub>1,0,0,0,0</sub> |  | 1.2 | 0.3 | 1.2 | 16.5 |
| Charles Bassey | 100% | 23.5<br><sub>29,30,16,5,6</sub> | 11.0<br><sub>13,13,12,2,2</sub> | 12.5 · 11.5<br><sub>o 48% · u 52%</sub> | 8.4<br><sub>13,13,5,2,2</sub> | 9.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>3,2,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.4 | 20.9 |
| Georges Niang | 99% | 21.5<br><sub>17,15,16,12,11</sub> | 8.3<br><sub>2,11,5,7,4</sub> |  | 3.0<br><sub>1,2,4,0,1</sub> |  | 1.7<br><sub>3,3,2,2,0</sub> |  | 1.2<br><sub>0,1,1,1,0</sub> |  | 0.5 | 0.2 | 1.2 | 12.9 |
| LJ Cryer | 38% | 17.4<br><sub>-,15,-,-,-</sub> | 7.9<br><sub>-,5,-,-,-</sub> |  | 1.7<br><sub>-,2,-,-,-</sub> |  | 1.7<br><sub>-,1,-,-,-</sub> |  | 1.5<br><sub>-,1,-,-,-</sub> |  | 0.5 | 0.1 | 0.9 | 11.3 |
| Graham Ike | 58% | 15.6<br><sub>-,18,-,-,-</sub> | 5.5<br><sub>-,4,-,-,-</sub> |  | 3.5<br><sub>-,2,-,-,-</sub> |  | 1.9<br><sub>-,4,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.6 | 0.5 | 0.8 | 10.9 |
| Malevy Leons | 38% | 13.5<br><sub>-,14,-,-,-</sub> | 3.7<br><sub>-,2,-,-,-</sub> |  | 2.6<br><sub>-,3,-,-,-</sub> |  | 0.9<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.6 | 0.5 | 0.6 | 7.2 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 100% | 35.9<br><sub>36,39,37,28,38</sub> | 27.6<br><sub>34,35,40,26,31</sub> | 29.5 · 30.5<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>7,9,4,2,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 5.7<br><sub>6,5,7,1,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.4<br><sub>6,1,3,2,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.3 | 3.1 | 37.0 |
| Miles Bridges | 100% | 32.9<br><sub>34,38,38,27,38</sub> | 18.1<br><sub>26,19,23,8,16</sub> | 17.5 · 17.5<br><sub>o 50% · u 50%</sub> | 6.6<br><sub>5,6,4,4,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 3.3<br><sub>2,1,1,0,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>3,2,3,0,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.4 | 1.4 | 28.0 |
| Collin Gillespie | 99% | 27.1<br><sub>-,-,-,-,27</sub> | 12.1<br><sub>-,-,-,-,14</sub> | 10.5 · 10.5<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>-,-,-,-,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 4.3<br><sub>-,-,-,-,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>-,-,-,-,4</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.1 | 1.6 | 20.0 |
| Dejounte Murray | 100% | 27.0<br><sub>27,32,31,17,22</sub> | 13.1<br><sub>9,15,18,3,9</sub> | 12.5 · 12.5<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>4,3,5,2,0</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 4.4<br><sub>3,5,5,3,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>1,1,0,1,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.4 | 0.2 | 2.6 | 21.6 |
| Oso Ighodaro | 99% | 24.9<br><sub>16,25,23,27,29</sub> | 6.8<br><sub>2,6,4,4,4</sub> | 5.5 · 5.5<br><sub>o 52% · u 48%</sub> | 5.5<br><sub>3,7,9,4,1</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.9<br><sub>0,2,3,3,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.4 | 15.2 |
| Jordan Goodwin | 99% | 22.6<br><sub>24,20,24,24,26</sub> | 8.9<br><sub>6,12,9,6,16</sub> | 8.5 · 8.5<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>3,2,6,3,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>1,2,2,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>0,4,2,2,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.3 | 0.2 | 0.8 | 15.8 |
| Ryan Dunn | 100% | 22.5<br><sub>24,20,18,21,23</sub> | 6.1<br><sub>5,2,4,6,7</sub> | 4.5 · 4.5<br><sub>o 53% · u 47%</sub> | 5.0<br><sub>7,6,1,5,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>1,2,0,0,2</sub> |  | 0.7<br><sub>1,0,0,0,1</sub> |  | 0.9 | 0.5 | 0.8 | 12.6 |
| Khaman Maluach | 100% | 21.6<br><sub>31,22,23,17,18</sub> | 8.2<br><sub>14,4,2,4,10</sub> | 8.5 · 8.5<br><sub>o 47% · u 53%</sub> | 7.1<br><sub>12,6,7,4,6</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 0.8<br><sub>1,1,1,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.1 | 1.2 | 16.1 |
| Luke Kennard | 99% | 16.1<br><sub>-,14,18,13,15</sub> | 6.2<br><sub>-,2,12,0,2</sub> |  | 1.7<br><sub>-,2,2,1,2</sub> |  | 1.4<br><sub>-,0,2,1,0</sub> |  | 0.8<br><sub>-,0,2,0,0</sub> |  | 0.5 | 0.1 | 0.6 | 9.3 |
| Jamaree Bouyea | 67% | 11.2<br><sub>21,16,15,31,-</sub> | 4.3<br><sub>10,5,6,11,-</sub> |  | 1.4<br><sub>1,0,1,4,-</sub> |  | 1.7<br><sub>5,0,4,2,-</sub> |  | 0.2<br><sub>1,1,0,1,-</sub> |  | 0.5 | 0.2 | 0.7 | 7.3 |
| Rasheer Fleming | 91% | 9.2<br><sub>18,14,13,22,4</sub> | 3.3<br><sub>7,5,1,7,0</sub> |  | 1.9<br><sub>4,4,5,5,1</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.3<br><sub>1,1,0,1,0</sub> |  | 0.4 | 0.2 | 0.5 | 5.4 |
| Pat Spencer | 52% | 6.5<br><sub>-,-,-,9,-</sub> | 2.7<br><sub>-,-,-,7,-</sub> |  | 0.9<br><sub>-,-,-,1,-</sub> |  | 1.1<br><sub>-,-,-,1,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.7 |

</details>


### MIN @ DEN
Out: Trevon Brazile (DEN), Spencer Jones (DEN), Joan Beringer (MIN), Jaylen Clark (MIN), Anthony Edwards (MIN), Bones Hyland (MIN), Jonathan Kuminga (MIN), Terrence Shannon Jr. (MIN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 113.0–119.5 | MIN 32% | 3.09 / 1.48 | DEN -6.5 | 232.5 | DEN -6.5 covers 51%; o230.5 54% |
| Expected (weighted by chance each plays) | 112.7–119.7 | MIN 32% | 3.17 / 1.46 | DEN -7.5 | 232.5 | DEN -6.5 covers 52%; o230.5 54% |
| if Rui Hachimura plays | 112.1–120.2 | MIN 29% | 3.50 / 1.40 | DEN -8.5 | 232.5 | DEN -6.5 covers 55%; o230.5 54% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Rui Hachimura (DEN) | Doubtful | 20% | 27.5 | 11.9 | 4.9 | 1.1 | 1.5 | 0.8 | 0.3 | 0.9 | 17.8 | full tables below |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels | 96% | 35.7<br><sub>39,32,36,36,33</sub> | 19.5<br><sub>24,13,9,22,22</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 6.1<br><sub>8,4,6,5,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 4.0<br><sub>4,0,2,3,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>2,1,0,2,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.7 | 2.2 | 29.6 |
| Ayo Dosunmu | 99% | 35.5<br><sub>39,24,36,35,34</sub> | 19.3<br><sub>16,7,14,18,8</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>4,2,2,7,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.6<br><sub>4,1,6,4,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>2,1,0,3,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.2 | 0.5 | 2.2 | 28.1 |
| Rudy Gobert | 96% | 33.5<br><sub>40,36,40,33,36</sub> | 12.2<br><sub>13,13,23,10,17</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 11.4<br><sub>10,14,18,13,14</sub> | 10.5<br><sub>o 55% · u 45%</sub> | 2.7<br><sub>1,6,3,5,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.0 | 1.6 | 26.2 |
| LaMelo Ball | 99% | 33.3<br><sub>32,35,31,35,32</sub> | 22.9<br><sub>28,39,11,21,15</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>3,4,5,6,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 7.6<br><sub>8,7,8,4,6</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.3<br><sub>2,6,1,3,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.2 | 3.4 | 35.5 |
| Trey Lyles | 99% | 28.0<br><sub>17,22,20,27,23</sub> | 10.8<br><sub>2,7,8,9,5</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 6.5<br><sub>4,5,3,6,11</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>4,1,0,3,2</sub> |  | 1.6<br><sub>0,1,2,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.7 | 0.5 | 0.9 | 19.1 |
| Donte DiVincenzo | 96% | 26.5<br><sub>-,-,-,24,-</sub> | 12.2<br><sub>-,-,-,13,-</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>-,-,-,0,-</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 3.2<br><sub>-,-,-,3,-</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 2.2<br><sub>-,-,-,4,-</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.3 | 1.4 | 18.8 |
| Zyon Pullin | 96% | 20.0<br><sub>3,19,5,24,18</sub> | 7.8<br><sub>0,7,0,9,4</sub> |  | 2.4<br><sub>0,1,2,1,2</sub> |  | 3.0<br><sub>1,4,3,1,4</sub> |  | 0.2<br><sub>0,0,0,1,0</sub> |  | 0.6 | 0.1 | 1.0 | 13.1 |
| Cody Williams | 48% | 15.1<br><sub>-,-,-,-,16</sub> | 4.2<br><sub>-,-,-,-,11</sub> |  | 2.0<br><sub>-,-,-,-,3</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,3</sub> |  | 0.5 | 0.3 | 0.6 | 6.9 |
| Isaiah Evans | 43% | 14.1<br><sub>-,-,-,-,18</sub> | 5.7<br><sub>-,-,-,-,7</sub> |  | 2.4<br><sub>-,-,-,-,5</sub> |  | 1.0<br><sub>-,-,-,-,2</sub> |  | 0.7<br><sub>-,-,-,-,1</sub> |  | 0.5 | 0.5 | 0.5 | 9.0 |
| Johni Broome | 86% | 12.9<br><sub>3,2,-,10,12</sub> | 4.1<br><sub>0,0,-,2,4</sub> |  | 3.6<br><sub>1,1,-,4,1</sub> |  | 0.7<br><sub>0,0,-,2,0</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.5 | 0.5 | 0.5 | 8.4 |
| Rocco Zikarsky | 43% | 8.3<br><sub>-,-,3,-,-</sub> | 2.7<br><sub>-,-,0,-,-</sub> |  | 2.7<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.6 | 0.4 | 5.8 |

</details>

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 36.4<br><sub>39,26,30,37,37</sub> | 27.1<br><sub>29,15,39,27,38</sub> | 26.5 · –<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>7,3,7,3,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.6<br><sub>10,5,7,7,3</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>3,1,8,5,4</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.2 | 0.7 | 2.4 | 37.2 |
| Nikola Jokic | 99% | 35.9<br><sub>37,29,30,36,30</sub> | 25.5<br><sub>18,13,14,22,24</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 10.6<br><sub>4,8,6,14,7</sub> | 11.5<br><sub>o 43% · u 57%</sub> | 9.4<br><sub>7,12,10,14,12</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>1,1,2,0,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.5 | 0.9 | 3.4 | 45.5 |
| Christian Braun | 99% | 29.9<br><sub>33,19,18,30,20</sub> | 10.8<br><sub>9,4,9,13,9</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>5,4,2,3,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>4,1,2,0,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.1<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.4 | 1.0 | 17.1 |
| Cameron Johnson | 99% | 29.3<br><sub>29,20,20,32,28</sub> | 12.7<br><sub>14,12,11,15,6</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>5,3,5,5,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>0,1,4,2,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.7<br><sub>2,2,1,1,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.1 | 0.4 | 1.0 | 18.5 |
| Derrick Jones Jr. | 99% | 28.9<br><sub>21,18,23,33,29</sub> | 10.1<br><sub>12,9,12,10,7</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>3,11,4,8,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.0<br><sub>1,0,1,0,0</sub> |  | 1.0<br><sub>2,1,1,1,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.2 | 1.0 | 1.0 | 15.9 |
| Kris Dunn | 99% | 23.9<br><sub>16,20,20,26,26</sub> | 5.5<br><sub>5,4,11,0,4</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>1,3,2,1,8</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 3.2<br><sub>2,7,5,3,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.6<br><sub>1,1,3,0,0</sub> |  | 1.9 | 0.3 | 0.9 | 12.1 |
| Julian Strawther | 96% | 22.1<br><sub>9,17,21,25,25</sub> | 11.7<br><sub>0,13,15,19,18</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>2,3,6,3,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>1,1,2,2,3</sub> |  | 1.5<br><sub>0,1,3,2,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.2 | 1.2 | 16.5 |
| Marvin Bagley III | 99% | 15.9<br><sub>11,19,14,12,15</sub> | 7.2<br><sub>6,13,2,6,6</sub> |  | 4.3<br><sub>2,6,3,3,5</sub> |  | 0.7<br><sub>0,1,1,1,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.6 | 0.6 | 12.2 |
| Bryce Hopkins | 64% | 14.4<br><sub>-,-,-,9,14</sub> | 4.4<br><sub>-,-,-,4,4</sub> |  | 3.2<br><sub>-,-,-,5,7</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.2 | 0.7 | 8.1 |
| Ryan Nembhard | 67% | 10.9<br><sub>-,9,5,-,4</sub> | 3.7<br><sub>-,2,1,-,7</sub> |  | 1.2<br><sub>-,0,1,-,0</sub> |  | 1.9<br><sub>-,4,0,-,1</sub> |  | 0.2<br><sub>-,0,0,-,1</sub> |  | 0.4 | 0.1 | 0.7 | 6.9 |
| Tyus Jones | 58% | 8.4<br><sub>-,5,3,-,3</sub> | 2.1<br><sub>-,0,1,-,0</sub> |  | 0.9<br><sub>-,2,0,-,0</sub> |  | 1.2<br><sub>-,1,0,-,0</sub> |  | 0.1<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Cam Whitmore | 63% | 7.9<br><sub>-,-,-,-,3</sub> | 4.0<br><sub>-,-,-,-,2</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 5.7 |
| Alpha Diallo | 58% | 7.8<br><sub>-,9,5,-,3</sub> | 2.6<br><sub>-,3,3,-,0</sub> |  | 1.1<br><sub>-,2,1,-,0</sub> |  | 0.5<br><sub>-,0,1,-,0</sub> |  | 0.2<br><sub>-,1,1,-,0</sub> |  | 0.2 | 0.2 | 0.4 | 4.2 |
| DaRon Holmes II | 58% | 6.7<br><sub>-,-,4,-,3</sub> | 2.6<br><sub>-,-,2,-,0</sub> |  | 1.2<br><sub>-,-,2,-,1</sub> |  | 0.4<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.1 | 0.2 | 0.3 | 4.3 |

</details>

<details><summary>if Rui Hachimura plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray (DEN) | 99% | 34.7<br><sub>39,26,30,37,37</sub> | 25.7<br><sub>29,15,39,27,38</sub> | 26.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>7,3,7,3,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.5<br><sub>10,5,7,7,3</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>3,1,8,5,4</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.7 | 2.2 | 35.4 |
| Nikola Jokic (DEN) | 99% | 34.2<br><sub>37,29,30,36,30</sub> | 24.4<br><sub>18,13,14,22,24</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 10.2<br><sub>4,8,6,14,7</sub> | 11.5<br><sub>o 43% · u 57%</sub> | 9.2<br><sub>7,12,10,14,12</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>1,1,2,0,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.4 | 0.9 | 3.4 | 43.8 |
| Christian Braun (DEN) | 99% | 27.8<br><sub>33,19,18,30,20</sub> | 10.1<br><sub>9,4,9,13,9</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>5,4,2,3,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>4,1,2,0,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.4 | 0.9 | 16.0 |
| Rui Hachimura (DEN) | 100% | 27.5<br><sub>33,22,30,-,-</sub> | 11.9<br><sub>9,23,12,-,-</sub> |  | 4.9<br><sub>6,4,6,-,-</sub> |  | 1.1<br><sub>0,2,0,-,-</sub> |  | 1.5<br><sub>1,4,2,-,-</sub> |  | 0.8 | 0.3 | 0.9 | 17.8 |
| Cameron Johnson (DEN) | 99% | 26.9<br><sub>29,20,20,32,28</sub> | 11.2<br><sub>14,12,11,15,6</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>5,3,5,5,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>0,1,4,2,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.5<br><sub>2,2,1,1,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.0 | 0.3 | 0.9 | 16.7 |
| Derrick Jones Jr. (DEN) | 99% | 26.0<br><sub>21,18,23,33,29</sub> | 9.1<br><sub>12,9,12,10,7</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>3,11,4,8,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.0<br><sub>1,0,1,0,0</sub> |  | 0.9<br><sub>2,1,1,1,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.1 | 0.9 | 0.9 | 14.4 |
| Kris Dunn (DEN) | 99% | 21.4<br><sub>16,20,20,26,26</sub> | 5.0<br><sub>5,4,11,0,4</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>1,3,2,1,8</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 3.0<br><sub>2,7,5,3,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.5<br><sub>1,1,3,0,0</sub> |  | 1.8 | 0.3 | 0.9 | 11.1 |
| Julian Strawther (DEN) | 96% | 19.7<br><sub>9,17,21,25,25</sub> | 10.3<br><sub>0,13,15,19,18</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>2,3,6,3,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>1,1,2,2,3</sub> |  | 1.2<br><sub>0,1,3,2,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.6 | 0.1 | 1.0 | 14.6 |
| Marvin Bagley III (DEN) | 99% | 14.5<br><sub>11,19,14,12,15</sub> | 6.8<br><sub>6,13,2,6,6</sub> |  | 3.9<br><sub>2,6,3,3,5</sub> |  | 0.7<br><sub>0,1,1,1,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.6 | 11.4 |
| Bryce Hopkins (DEN) | 64% | 11.9<br><sub>-,-,-,9,14</sub> | 3.9<br><sub>-,-,-,4,4</sub> |  | 2.7<br><sub>-,-,-,5,7</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.2 | 0.6 | 6.9 |
| Ryan Nembhard (DEN) | 67% | 7.6<br><sub>-,9,5,-,4</sub> | 2.8<br><sub>-,2,1,-,7</sub> |  | 0.8<br><sub>-,0,1,-,0</sub> |  | 1.4<br><sub>-,4,0,-,1</sub> |  | 0.1<br><sub>-,0,0,-,1</sub> |  | 0.3 | 0.1 | 0.5 | 5.0 |
| Tyus Jones (DEN) | 58% | 6.9<br><sub>-,5,3,-,3</sub> | 1.9<br><sub>-,0,1,-,0</sub> |  | 0.7<br><sub>-,2,0,-,0</sub> |  | 1.1<br><sub>-,1,0,-,0</sub> |  | 0.1<br><sub>-,0,0,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 3.7 |
| Cam Whitmore (DEN) | 63% | 6.8<br><sub>-,-,-,-,3</sub> | 3.7<br><sub>-,-,-,-,2</sub> |  | 1.2<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 5.3 |
| Alpha Diallo (DEN) | 58% | 6.3<br><sub>-,9,5,-,3</sub> | 2.2<br><sub>-,3,3,-,0</sub> |  | 1.0<br><sub>-,2,1,-,0</sub> |  | 0.4<br><sub>-,0,1,-,0</sub> |  | 0.1<br><sub>-,1,1,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 3.6 |
| DaRon Holmes II (DEN) | 58% | 6.0<br><sub>-,-,4,-,3</sub> | 2.6<br><sub>-,-,2,-,0</sub> |  | 1.2<br><sub>-,-,2,-,1</sub> |  | 0.4<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.1 | 0.1 | 0.3 | 4.2 |
| Jaden McDaniels (MIN) | 96% | 35.6<br><sub>39,32,36,36,33</sub> | 19.4<br><sub>24,13,9,22,22</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 6.1<br><sub>8,4,6,5,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 4.0<br><sub>4,0,2,3,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>2,1,0,2,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.7 | 2.2 | 29.5 |
| Ayo Dosunmu (MIN) | 99% | 35.5<br><sub>39,24,36,35,34</sub> | 19.2<br><sub>16,7,14,18,8</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>4,2,2,7,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.5<br><sub>4,1,6,4,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>2,1,0,3,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.2 | 0.5 | 2.2 | 28.1 |
| LaMelo Ball (MIN) | 99% | 33.4<br><sub>32,35,31,35,32</sub> | 22.9<br><sub>28,39,11,21,15</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>3,4,5,6,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 7.7<br><sub>8,7,8,4,6</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.3<br><sub>2,6,1,3,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.2 | 3.4 | 35.5 |
| Rudy Gobert (MIN) | 96% | 33.4<br><sub>40,36,40,33,36</sub> | 12.1<br><sub>13,13,23,10,17</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 11.3<br><sub>10,14,18,13,14</sub> | 10.5<br><sub>o 55% · u 45%</sub> | 2.7<br><sub>1,6,3,5,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.0 | 1.6 | 26.2 |
| Trey Lyles (MIN) | 99% | 28.0<br><sub>17,22,20,27,23</sub> | 10.7<br><sub>2,7,8,9,5</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 6.5<br><sub>4,5,3,6,11</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>4,1,0,3,2</sub> |  | 1.6<br><sub>0,1,2,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.7 | 0.5 | 0.9 | 19.1 |
| Donte DiVincenzo (MIN) | 96% | 26.5<br><sub>-,-,-,24,-</sub> | 12.1<br><sub>-,-,-,13,-</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>-,-,-,0,-</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 3.2<br><sub>-,-,-,3,-</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 2.2<br><sub>-,-,-,4,-</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.3 | 1.4 | 18.7 |
| Zyon Pullin (MIN) | 96% | 20.1<br><sub>3,19,5,24,18</sub> | 7.8<br><sub>0,7,0,9,4</sub> |  | 2.4<br><sub>0,1,2,1,2</sub> |  | 3.0<br><sub>1,4,3,1,4</sub> |  | 0.2<br><sub>0,0,0,1,0</sub> |  | 0.6 | 0.1 | 1.0 | 13.1 |
| Cody Williams (MIN) | 48% | 15.2<br><sub>-,-,-,-,16</sub> | 4.1<br><sub>-,-,-,-,11</sub> |  | 2.0<br><sub>-,-,-,-,3</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,3</sub> |  | 0.5 | 0.3 | 0.6 | 6.9 |
| Isaiah Evans (MIN) | 43% | 14.2<br><sub>-,-,-,-,18</sub> | 5.7<br><sub>-,-,-,-,7</sub> |  | 2.3<br><sub>-,-,-,-,5</sub> |  | 0.9<br><sub>-,-,-,-,2</sub> |  | 0.7<br><sub>-,-,-,-,1</sub> |  | 0.5 | 0.5 | 0.5 | 9.0 |
| Johni Broome (MIN) | 86% | 13.0<br><sub>3,2,-,10,12</sub> | 4.1<br><sub>0,0,-,2,4</sub> |  | 3.6<br><sub>1,1,-,4,1</sub> |  | 0.7<br><sub>0,0,-,2,0</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.5 | 0.5 | 0.5 | 8.4 |
| Rocco Zikarsky (MIN) | 43% | 8.2<br><sub>-,-,3,-,-</sub> | 2.6<br><sub>-,-,0,-,-</sub> |  | 2.6<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.6 | 0.4 | 5.7 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-28/`._
