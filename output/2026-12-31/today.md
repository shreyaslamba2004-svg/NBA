# NBA model · Thu 31 Dec 2026 (US date)

Updated **Fri 01 Jan, 12:52 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-31/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson PR over 49.5 (50+) | NYK @ PHX | draftkings | 22.00 | 19.01 | 12.22 | 8.2% | 4.2% | 5.3% | +15.6% | +80.1% | 0.2% |
| Jalen Brunson PR over 44.5 (45+) | NYK @ PHX | draftkings | 11.80 | 10.44 | 6.94 | 14.4% | 7.9% | 9.6% | +13.1% | +70.0% | 0.3% |
| Karl-Anthony Towns AST over 7.5 (8+) | NYK @ PHX | draftkings | 16.80 | 14.90 | 9.95 | 10.1% | 5.6% | 6.7% | +12.8% | +68.8% | 0.2% |
| Karl-Anthony Towns AST over 5.5 (6+) | NYK @ PHX | draftkings | 5.31 | 4.80 | 3.31 | 30.3% | 17.6% | 20.8% | +10.7% | +60.7% | 0.6% |
| Karl-Anthony Towns PA over 39.5 (40+) | NYK @ PHX | draftkings | 17.40 | 15.95 | 11.26 | 8.9% | 5.4% | 6.3% | +9.1% | +54.5% | 0.1% |
| Jalen Brunson AST over 9.5 (10+) | NYK @ PHX | draftkings | 10.10 | 9.26 | 6.54 | 15.3% | 9.2% | 10.8% | +9.0% | +54.4% | 0.2% |
| Karl-Anthony Towns PA over 34.5 (35+) | NYK @ PHX | draftkings | 8.00 | 7.54 | 5.60 | 17.8% | 11.7% | 13.3% | +6.1% | +42.8% | 0.2% |
| Jalen Brunson PR over 39.5 (40+) | NYK @ PHX | draftkings | 5.75 | 5.46 | 4.11 | 24.3% | 16.2% | 18.3% | +5.3% | +39.8% | 0.3% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| NYK @ PHX | Fri 01 Jan 13:00 | 108.8–106.3 | NYK 58% | 1.74 / 2.35 | PHX +2.5 | 214.5 | PHX +1.5 covers 46%; o215.5 49% |

### NYK @ PHX
Out: Dillon Brooks (PHX), Dejounte Murray (PHX), Mark Williams (PHX), OG Anunoby (NYK), Mohamed Diawara (NYK), Miles McBride (NYK), Landry Shamet (NYK)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson PTS over 25.5 (26+) | NYK @ PHX | pointsbetau | 1.95 | 1.87 | 1.71 | 58.6% | 51.6% | 53.4% | +4.3% | +14.5% | 1.1% |
| Luke Kennard PTS over 7.5 (8+) | NYK @ PHX | draftkings | 2.30 | 2.26 | 2.49 | 40.2% | 45.7% | 44.3% | +1.8% | -7.6% | 0.4% |
| Khaman Maluach PTS over 7.5 (8+) | NYK @ PHX | pointsbetau | 2.10 | 2.07 | 2.17 | 46.2% | 49.1% | 48.4% | +1.6% | -3.1% | 0.4% |
| Devin Booker PTS under 28.5 | NYK @ PHX | betright | 1.94 | 1.92 | 1.79 | 55.9% | 50.7% | 52.0% | +1.1% | +8.7% | 0.3% |
| Karl-Anthony Towns AST over 3.5 (4+) | NYK @ PHX | draftkings | 1.96 | 1.94 | 1.60 | 62.6% | 47.6% | 51.5% | +1.0% | +22.9% | 0.3% |
| Pacome Dadiet AST over 1.5 (2+) | NYK @ PHX | draftkings | 2.70 | 2.69 | 2.24 | 44.7% | 34.7% | 37.2% | +0.5% | +20.6% | 0.1% |
| Jose Alvarado PTS under 7.5 | NYK @ PHX | pointsbetau | 2.00 | 1.99 | 1.75 | 57.1% | 47.9% | 50.2% | +0.4% | +14.2% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 108.8–106.3 | NYK 58% | 1.74 / 2.35 | PHX +2.5 | 214.5 | PHX +1.5 covers 46%; o215.5 49% |
| Expected (weighted by chance each plays) | 108.8–106.2 | NYK 58% | 1.73 / 2.37 | PHX +2.5 | 214.5 | PHX +1.5 covers 46%; o215.5 49% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Nickel (NYK) | Day-To-Day | 70% | 8.0 | 2.9 | 0.3 | 0.6 | 0.2 | 0.3 | 0.2 | 0.3 | 3.7 | small |

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 100% | 37.8<br><sub>-,38,38,36,39</sub> | 29.4<br><sub>-,29,32,27,23</sub> | 26.5 · 25.5<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>-,2,7,3,4</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 6.6<br><sub>-,7,5,7,6</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.5<br><sub>-,2,1,1,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.2 | 3.1 | 39.3 |
| Mikal Bridges | 100% | 36.6<br><sub>36,40,38,36,33</sub> | 15.9<br><sub>14,27,0,27,14</sub> | 15.5 · 14.5<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>6,1,6,0,1</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>5,4,5,2,0</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>2,7,0,3,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.5 | 1.5 | 23.1 |
| Karl-Anthony Towns | 100% | 35.5<br><sub>36,38,35,35,37</sub> | 21.7<br><sub>22,22,15,24,20</sub> | 20.5 · 19.5<br><sub>o 50% · u 50%</sub> | 13.1<br><sub>19,15,11,13,13</sub> | 12.5<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>6,3,2,4,8</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>2,0,1,2,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.7 | 3.0 | 39.3 |
| Josh Hart | 100% | 35.4<br><sub>35,41,33,35,35</sub> | 11.1<br><sub>9,11,17,3,15</sub> | 9.5 · 9.5<br><sub>o 52% · u 48%</sub> | 7.4<br><sub>8,7,10,11,7</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>4,9,3,6,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>2,1,3,1,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.4 | 0.3 | 1.8 | 23.8 |
| Pacome Dadiet | 100% | 25.0<br><sub>14,17,10,6,3</sub> | 8.6<br><sub>12,2,4,2,0</sub> | 6.5 · –<br><sub>o 55% · u 45%</sub> | 3.1<br><sub>0,1,1,1,0</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>1,1,0,0,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.2<br><sub>3,0,0,0,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.7 | 0.3 | 0.8 | 13.2 |
| Jose Alvarado | 91% | 20.5<br><sub>29,16,24,16,13</sub> | 7.4<br><sub>10,6,9,7,2</sub> | 7.5 · 7.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>3,1,3,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>5,0,1,4,5</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.1<br><sub>2,2,1,1,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.2 | 1.0 | 12.4 |
| Jordan Clarkson | 88% | 17.3<br><sub>-,-,15,14,10</sub> | 7.6<br><sub>-,-,4,3,5</sub> |  | 2.2<br><sub>-,-,2,2,2</sub> |  | 1.2<br><sub>-,-,0,2,0</sub> |  | 0.7<br><sub>-,-,0,1,1</sub> |  | 0.5 | 0.1 | 1.0 | 11.0 |
| Tyler Kolek | 67% | 15.6<br><sub>20,10,2,1,-</sub> | 5.3<br><sub>13,0,0,0,-</sub> |  | 2.0<br><sub>1,2,1,0,-</sub> |  | 3.4<br><sub>2,2,1,0,-</sub> |  | 0.6<br><sub>3,0,0,0,-</sub> |  | 0.5 | 0.1 | 0.8 | 10.8 |
| Dalton Knecht | 52% | 14.4<br><sub>17,-,-,1,-</sub> | 5.1<br><sub>3,-,-,0,-</sub> |  | 2.2<br><sub>3,-,-,0,-</sub> |  | 0.7<br><sub>0,-,-,0,-</sub> |  | 0.7<br><sub>1,-,-,0,-</sub> |  | 0.3 | 0.2 | 0.5 | 7.9 |
| James Wiseman | 91% | 14.3<br><sub>12,8,10,13,8</sub> | 4.7<br><sub>2,5,2,2,6</sub> |  | 4.4<br><sub>2,2,2,5,2</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.6 | 0.8 | 9.7 |
| Andre Drummond | 38% | 13.7<br><sub>-,2,-,-,-</sub> | 3.9<br><sub>-,0,-,-,-</sub> |  | 5.8<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.5 | 0.6 | 0.7 | 10.5 |
| Jaden Akins | 38% | 8.8<br><sub>6,-,-,-,-</sub> | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 1.2 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 100% | 37.0<br><sub>37,28,38,39,38</sub> | 28.3<br><sub>40,26,31,32,36</sub> | 29.5 · 28.5<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>4,2,5,1,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 5.5<br><sub>7,1,4,4,6</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.5<br><sub>3,2,4,5,5</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.3 | 3.3 | 37.1 |
| Miles Bridges | 100% | 34.6<br><sub>38,27,38,35,40</sub> | 18.2<br><sub>23,8,16,21,33</sub> | 17.5 · 16.5<br><sub>o 49% · u 51%</sub> | 6.5<br><sub>4,4,5,8,6</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>1,0,4,2,6</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>3,0,2,1,6</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.8 | 0.5 | 1.4 | 27.7 |
| Collin Gillespie | 100% | 30.3<br><sub>-,-,27,17,27</sub> | 13.4<br><sub>-,-,14,11,19</sub> | 13.5 · 12.5<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>-,-,3,0,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 4.5<br><sub>-,-,5,2,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.6<br><sub>-,-,4,2,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.2 | 1.7 | 21.6 |
| Jordan Goodwin | 99% | 25.9<br><sub>24,24,26,23,27</sub> | 9.4<br><sub>9,6,16,1,3</sub> |  | 5.0<br><sub>6,3,3,5,7</sub> |  | 2.6<br><sub>2,2,2,3,1</sub> |  | 1.6<br><sub>2,2,3,0,1</sub> |  | 1.2 | 0.3 | 0.8 | 17.0 |
| Ryan Dunn | 100% | 24.8<br><sub>18,21,23,29,20</sub> | 6.3<br><sub>4,6,7,14,3</sub> | 5.5 · 5.5<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>1,5,5,7,5</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.5<br><sub>0,0,2,3,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7<br><sub>0,0,1,1,1</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 1.0 | 0.5 | 0.8 | 13.1 |
| Khaman Maluach | 100% | 24.0<br><sub>23,17,18,29,19</sub> | 7.7<br><sub>2,4,10,2,2</sub> | 6.5 · 7.5<br><sub>o 48% · u 52%</sub> | 7.5<br><sub>7,4,6,9,8</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 0.9<br><sub>1,0,0,2,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.1 | 1.2 | 16.1 |
| Oso Ighodaro | 99% | 23.0<br><sub>23,27,29,18,13</sub> | 5.6<br><sub>4,4,4,4,4</sub> | 4.5 · –<br><sub>o 52% · u 48%</sub> | 4.9<br><sub>9,4,1,3,6</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>3,3,2,1,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.7 | 1.0 | 12.8 |
| Luke Kennard | 99% | 19.8<br><sub>18,13,15,15,21</sub> | 7.2<br><sub>12,0,2,2,9</sub> | 6.5 · 5.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>2,1,2,1,1</sub> |  | 1.6<br><sub>2,1,0,2,1</sub> |  | 1.1<br><sub>2,0,0,0,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.5 | 0.1 | 0.7 | 10.8 |
| Jamaree Bouyea | 63% | 12.2<br><sub>15,31,-,2,-</sub> | 4.4<br><sub>6,11,-,0,-</sub> |  | 1.5<br><sub>1,4,-,0,-</sub> |  | 1.9<br><sub>4,2,-,0,-</sub> |  | 0.2<br><sub>0,1,-,0,-</sub> |  | 0.5 | 0.2 | 0.6 | 7.7 |
| Rasheer Fleming | 91% | 11.2<br><sub>13,22,4,5,6</sub> | 3.4<br><sub>1,7,0,0,0</sub> |  | 2.1<br><sub>5,5,1,1,2</sub> |  | 0.3<br><sub>0,1,0,0,0</sub> |  | 0.4<br><sub>0,1,0,0,0</sub> |  | 0.4 | 0.2 | 0.4 | 5.8 |
| Drew Timme | 88% | 11.0<br><sub>-,-,-,-,9</sub> | 3.9<br><sub>-,-,-,-,5</sub> |  | 1.9<br><sub>-,-,-,-,2</sub> |  | 0.8<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,1</sub> |  | 0.3 | 0.1 | 0.6 | 6.6 |
| Pat Spencer | 47% | 7.8<br><sub>-,9,-,-,-</sub> | 2.8<br><sub>-,7,-,-,-</sub> |  | 1.0<br><sub>-,1,-,-,-</sub> |  | 1.3<br><sub>-,1,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.2 |
| Duop Reath | 48% | 6.6<br><sub>-,4,-,-,-</sub> | 2.5<br><sub>-,0,-,-,-</sub> |  | 1.3<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.1 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-31/`._
