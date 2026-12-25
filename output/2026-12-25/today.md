# NBA model · Fri 25 Dec 2026 (US date)

Updated **Sat 26 Dec, 04:10 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-25/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| DEN @ GSW | player points | Brandin Podziemski projected 20.7 pts vs DraftKings line 15.5 | minutes 36 vs 33 this season; scoring 0.58/min vs 0.52 this season, 0.49 last season; teammates out: III, Melton, Moody, Porzingis (~104 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Josh Hart PTS over 8.5 (9+) | SAS @ NYK | pointsbetau | 2.00 | 1.90 | 1.60 | 62.6% | 49.5% | 52.5% | +5.0% | +25.2% | 1.2% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander PTS over 49.5 (50+) | OKC @ MIN | draftkings | 20.00 | 16.56 | 9.32 | 10.7% | 4.7% | 6.0% | +20.8% | +114.6% | 0.3% |
| Shai Gilgeous-Alexander PR over 54.5 (55+) | OKC @ MIN | draftkings | 17.60 | 15.43 | 9.53 | 10.5% | 5.3% | 6.5% | +14.1% | +84.7% | 0.2% |
| Rudy Gobert AST over 5.5 (6+) | OKC @ MIN | draftkings | 20.80 | 18.62 | 11.94 | 8.4% | 4.5% | 5.4% | +11.7% | +74.2% | 0.1% |
| Shai Gilgeous-Alexander PTS over 44.5 (45+) | OKC @ MIN | draftkings | 9.60 | 8.72 | 5.75 | 17.4% | 9.7% | 11.5% | +10.1% | +67.1% | 0.3% |
| Ayo Dosunmu AST over 7.5 (8+) | OKC @ MIN | draftkings | 14.60 | 13.30 | 8.82 | 11.3% | 6.4% | 7.5% | +9.8% | +65.6% | 0.2% |
| Karl-Anthony Towns PRA over 54.5 (55+) | SAS @ NYK | draftkings | 17.80 | 16.53 | 11.35 | 8.8% | 5.2% | 6.0% | +7.8% | +56.8% | 0.1% |
| Shai Gilgeous-Alexander PR over 49.5 (50+) | OKC @ MIN | draftkings | 9.10 | 8.46 | 5.83 | 17.1% | 10.3% | 11.8% | +7.6% | +56.0% | 0.2% |
| Austin Reaves PA over 54.5 (55+) | PHI @ LAL | draftkings | 19.80 | 18.42 | 12.73 | 7.9% | 4.7% | 5.4% | +7.5% | +55.6% | 0.1% |
| Shai Gilgeous-Alexander AST over 9.5 (10+) | OKC @ MIN | draftkings | 15.60 | 14.53 | 10.06 | 9.9% | 6.0% | 6.9% | +7.4% | +55.1% | 0.1% |
| Rudy Gobert PRA over 39.5 (40+) | OKC @ MIN | draftkings | 19.20 | 17.95 | 12.55 | 8.0% | 4.9% | 5.6% | +6.9% | +53.0% | 0.1% |
| Karl-Anthony Towns PRA over 49.5 (50+) | SAS @ NYK | draftkings | 9.40 | 8.86 | 6.28 | 15.9% | 9.9% | 11.3% | +6.2% | +49.6% | 0.2% |
| Jalen Brunson AST over 9.5 (10+) | SAS @ NYK | draftkings | 8.60 | 8.11 | 5.77 | 17.3% | 10.9% | 12.3% | +6.0% | +49.0% | 0.2% |
| Jaden McDaniels REB over 9.5 (10+) | OKC @ MIN | draftkings | 7.50 | 7.10 | 5.09 | 19.6% | 12.5% | 14.1% | +5.6% | +47.3% | 0.2% |
| Jalen Brunson AST over 11.5 (12+) | SAS @ NYK | draftkings | 22.00 | 20.83 | 14.99 | 6.7% | 4.2% | 4.8% | +5.5% | +46.8% | 0.1% |
| Shai Gilgeous-Alexander AST over 7.5 (8+) | OKC @ MIN | draftkings | 5.67 | 5.38 | 3.88 | 25.8% | 16.5% | 18.6% | +5.3% | +46.0% | 0.3% |
| VJ Edgecombe AST over 7.5 (8+) | PHI @ LAL | draftkings | 11.00 | 10.46 | 7.57 | 13.2% | 8.5% | 9.6% | +5.2% | +45.3% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Klay Thompson 3PM under 3.5 | MIA @ BOS | draftkings | 1.81 | 1.71 | 1.23 | 81.5% | 51.5% | 58.3% | +5.7% | +47.8% | 1.8% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| SAS @ NYK | Sat 26 Dec 04:00 | 111.2–107.1 | SAS 62% | 1.63 / 2.60 | NYK +4.5 | 218.5 | NYK +4.5 covers 50%; o211.5 64% |
| MIA @ BOS | Sat 26 Dec 06:30 | 111.6–118.2 | MIA 32% | 3.16 / 1.46 | BOS -6.5 | 229.5 | BOS -6.5 covers 51%; o226.5 57% |
| PHI @ LAL | Sat 26 Dec 09:00 | 107.7–113.8 | PHI 33% | 2.99 / 1.50 | LAL -6.5 | 221.5 | LAL -1.5 covers 64%; o219.5 54% |
| OKC @ MIN | Sat 26 Dec 12:00 | 113.0–111.6 | OKC 54% | 1.85 / 2.18 | MIN +1.5 | 224.5 | MIN -4.5 covers 34%; o223.5 52% |
| DEN @ GSW | Sat 26 Dec 14:30 | 117.7–114.9 | DEN 58% | 1.73 / 2.38 | GSW +3.5 | 232.5 | GSW +4.5 covers 54%; o235.5 44% |

### SAS @ NYK
Out: Mohamed Diawara (NYK), Miles McBride (NYK), Landry Shamet (NYK), De'Aaron Fox (SAS), Keldon Johnson (SAS)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Josh Hart PTS over 8.5 (9+) | SAS @ NYK | pointsbetau | 2.00 | 1.90 | 1.60 | 62.6% | 49.5% | 52.5% | +5.0% | +25.2% | 1.2% |
| Dylan Harper PTS under 18.5 | SAS @ NYK | betright | 1.85 | 1.82 | 1.51 | 66.4% | 51.6% | 55.0% | +1.5% | +22.7% | 0.4% |
| Victor Wembanyama PTS under 29.5 | SAS @ NYK | draftkings | 1.93 | 1.90 | 1.57 | 63.7% | 49.3% | 52.5% | +1.2% | +22.7% | 0.3% |
| Jalen Brunson PTS under 25.5 | SAS @ NYK | betright | 1.95 | 1.93 | 1.81 | 55.1% | 50.7% | 51.7% | +1.0% | +7.6% | 0.2% |
| Dylan Harper RA under 9.5 | SAS @ NYK | draftkings | 2.08 | 2.08 | 1.69 | 59.3% | 45.0% | 48.2% | +0.2% | +23.3% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.2–107.1 | SAS 62% | 1.63 / 2.60 | NYK +4.5 | 218.5 | NYK +4.5 covers 50%; o211.5 64% |
| Expected (weighted by chance each plays) | 111.1–107.1 | SAS 61% | 1.63 / 2.58 | NYK +4.5 | 218.5 | NYK +4.5 covers 51%; o211.5 64% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Maliq Brown (SAS) | Day-To-Day | 70% | 6.3 | 0.3 | 1.4 | 0.7 | 0.0 | 0.1 | 0.2 | 0.3 | 2.4 | small |

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Victor Wembanyama | 99% | 32.8<br><sub>27,34,35,-,34</sub> | 27.1<br><sub>26,28,27,-,25</sub> | 29.5 · 29.5<br><sub>o 47% · u 53%</sub> | 11.8<br><sub>16,13,12,-,16</sub> | 12.5<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>3,3,1,-,0</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>2,3,0,-,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.1 | 3.1 | 2.4 | 41.8 |
| Stephon Castle | 99% | 31.9<br><sub>28,36,32,31,33</sub> | 16.8<br><sub>21,15,16,25,14</sub> | 15.5 · 15.5<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>2,4,4,3,1</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 6.9<br><sub>8,10,9,6,7</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>0,2,2,4,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.0 | 0.4 | 2.8 | 28.4 |
| Devin Vassell | 99% | 31.2<br><sub>27,35,31,-,32</sub> | 12.0<br><sub>13,8,21,-,5</sub> | 11.5 · 11.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>2,3,6,-,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>3,2,5,-,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>2,0,3,-,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.4 | 0.9 | 18.4 |
| Dylan Harper | 99% | 30.3<br><sub>32,32,34,32,35</sub> | 16.5<br><sub>17,25,13,30,21</sub> | 18.5 · 18.5<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>4,3,7,5,8</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 4.5<br><sub>7,4,7,7,2</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>1,1,0,2,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.8 | 0.2 | 1.9 | 25.6 |
| Julian Champagnie | 99% | 29.7<br><sub>31,31,33,35,32</sub> | 10.2<br><sub>6,14,24,8,11</sub> | 9.5 · 9.5<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>7,5,9,7,7</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>2,0,1,4,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>2,4,4,2,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.5 | 0.8 | 16.8 |
| Tobias Harris | 98% | 23.3<br><sub>-,23,-,26,23</sub> | 10.5<br><sub>-,10,-,16,5</sub> | 9.5 · 9.5<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>-,12,-,3,8</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>-,1,-,2,4</sub> |  | 1.0<br><sub>-,0,-,3,0</sub> |  | 0.9 | 0.4 | 1.0 | 17.1 |
| Carter Bryant | 99% | 19.4<br><sub>28,20,30,27,17</sub> | 5.6<br><sub>10,3,5,19,8</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>2,0,7,8,1</sub> |  | 1.0<br><sub>0,2,2,1,0</sub> |  | 0.8<br><sub>2,1,1,4,1</sub> |  | 0.6 | 0.4 | 0.7 | 9.7 |
| Luke Kornet | 99% | 11.0<br><sub>-,12,13,22,4</sub> | 2.6<br><sub>-,4,0,6,0</sub> |  | 2.7<br><sub>-,4,3,5,1</sub> |  | 0.8<br><sub>-,0,0,3,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.4 | 0.3 | 6.2 |
| Harrison Barnes | 88% | 9.8<br><sub>14,-,20,6,3</sub> | 3.0<br><sub>0,-,3,0,0</sub> |  | 1.1<br><sub>0,-,1,0,1</sub> |  | 0.6<br><sub>0,-,1,0,0</sub> |  | 0.3<br><sub>0,-,1,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.7 |
| Ja'Kobi Gillespie | 88% | 9.5<br><sub>11,3,4,15,13</sub> | 2.8<br><sub>3,0,0,2,2</sub> |  | 0.8<br><sub>0,0,0,1,0</sub> |  | 0.8<br><sub>0,0,0,1,2</sub> |  | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.4 | 0.1 | 0.3 | 4.3 |
| Jordan McLaughlin | 91% | 9.1<br><sub>17,12,8,14,4</sub> | 2.2<br><sub>4,0,0,4,0</sub> |  | 1.2<br><sub>6,2,3,1,0</sub> |  | 1.1<br><sub>2,0,1,1,2</sub> |  | 0.1<br><sub>0,0,0,1,0</sub> |  | 0.5 | 0.1 | 0.4 | 4.6 |
| Tarris Reed Jr. | 91% | 8.9<br><sub>20,2,1,21,10</sub> | 2.4<br><sub>6,0,0,6,3</sub> |  | 2.8<br><sub>8,0,1,9,1</sub> |  | 0.3<br><sub>0,0,0,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.4 | 0.5 | 5.5 |
| David Jones Garcia | 63% | 6.4<br><sub>2,-,1,10,-</sub> | 2.5<br><sub>0,-,0,2,-</sub> |  | 1.3<br><sub>1,-,0,4,-</sub> |  | 0.9<br><sub>0,-,0,3,-</sub> |  | 0.1<br><sub>0,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.8 |

</details>

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 99% | 37.7<br><sub>36,39,37,-,38</sub> | 25.7<br><sub>17,25,28,-,29</sub> | 25.5 · 25.5<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>3,1,1,-,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 6.7<br><sub>3,12,4,-,7</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 2.5<br><sub>1,1,2,-,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.2 | 2.6 | 35.5 |
| Mikal Bridges | 99% | 36.1<br><sub>41,32,35,36,40</sub> | 14.7<br><sub>30,5,18,14,27</sub> | 12.5 · 12.5<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>3,1,5,6,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>3,3,4,5,4</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 2.0<br><sub>6,1,4,2,7</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.5 | 1.2 | 22.1 |
| Karl-Anthony Towns | 99% | 35.2<br><sub>28,36,33,36,38</sub> | 21.3<br><sub>17,16,23,22,22</sub> | 18.5 · 18.5<br><sub>o 49% · u 51%</sub> | 13.2<br><sub>13,11,15,19,15</sub> | 12.5<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>2,4,4,6,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>0,1,2,2,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.7 | 2.7 | 38.8 |
| Josh Hart | 99% | 35.1<br><sub>27,35,32,35,41</sub> | 10.6<br><sub>4,18,5,9,11</sub> | 8.5 · 8.5<br><sub>o 52% · u 48%</sub> | 7.4<br><sub>7,4,7,8,7</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>9,2,8,4,9</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>0,5,1,2,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.3 | 0.2 | 1.7 | 23.1 |
| OG Anunoby | 99% | 34.7<br><sub>31,34,33,34,31</sub> | 15.7<br><sub>17,20,10,15,12</sub> | 14.5 · 14.5<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>5,10,2,5,4</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>3,2,2,3,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 2.2<br><sub>4,2,1,3,2</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.2 | 0.7 | 1.4 | 23.3 |
| Jose Alvarado | 88% | 16.1<br><sub>-,1,17,29,16</sub> | 5.7<br><sub>-,0,8,10,6</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>-,0,1,3,1</sub> |  | 2.1<br><sub>-,0,1,5,0</sub> |  | 0.8<br><sub>-,0,2,2,2</sub> |  | 0.7 | 0.1 | 0.8 | 9.6 |
| Tyler Kolek | 88% | 14.1<br><sub>12,9,17,20,10</sub> | 4.9<br><sub>3,2,6,13,0</sub> | 4.5 · –<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>2,0,2,1,2</sub> |  | 3.1<br><sub>4,3,4,2,2</sub> |  | 0.5<br><sub>0,0,2,3,0</sub> |  | 0.4 | 0.1 | 0.7 | 9.8 |
| Pacome Dadiet | 67% | 11.7<br><sub>2,-,4,14,17</sub> | 3.9<br><sub>0,-,0,12,2</sub> |  | 1.6<br><sub>0,-,0,0,1</sub> |  | 0.7<br><sub>0,-,0,1,1</sub> |  | 0.4<br><sub>0,-,0,3,0</sub> |  | 0.3 | 0.1 | 0.3 | 6.1 |
| James Wiseman | 88% | 11.3<br><sub>17,12,15,12,8</sub> | 3.9<br><sub>6,4,4,2,5</sub> |  | 3.6<br><sub>6,6,8,2,2</sub> |  | 0.5<br><sub>2,0,1,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.4 | 0.7 | 8.0 |
| Andre Drummond | 58% | 9.5<br><sub>-,-,-,-,2</sub> | 2.9<br><sub>-,-,-,-,0</sub> |  | 3.8<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.3 | 0.5 | 7.2 |
| Dalton Knecht | 58% | 9.5<br><sub>4,12,17,17,-</sub> | 3.4<br><sub>0,7,3,3,-</sub> |  | 1.5<br><sub>0,1,3,3,-</sub> |  | 0.4<br><sub>1,0,0,0,-</sub> |  | 0.4<br><sub>0,1,1,1,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.4 |
| Jordan Clarkson | 71% | 9.4<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.0 |
| Jaden Akins | 38% | 6.6<br><sub>-,-,-,6,-</sub> | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 0.9 |
| Tyler Nickel | 67% | 5.7<br><sub>-,1,-,-,-</sub> | 2.5<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.1 | 0.1 | 0.2 | 3.1 |

</details>


### MIA @ BOS
<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bam Adebayo | 99% | 34.9<br><sub>38,36,34,36,28</sub> | 19.0<br><sub>30,18,30,24,4</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 8.6<br><sub>5,10,15,8,6</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>1,4,2,0,7</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.3<br><sub>2,2,2,0,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.6 | 1.6 | 30.9 |
| Davion Mitchell | 88% | 34.6<br><sub>37,-,32,33,32</sub> | 13.1<br><sub>16,-,9,14,12</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>6,-,4,3,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 7.8<br><sub>10,-,9,9,9</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>1,-,0,1,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.2 | 2.4 | 23.7 |
| Giannis Antetokounmpo | 96% | 33.1<br><sub>34,32,33,29,25</sub> | 25.1<br><sub>12,30,33,24,28</sub> | 26.5 · –<br><sub>o 46% · u 54%</sub> | 12.2<br><sub>20,14,10,9,9</sub> | 11.5<br><sub>o 54% · u 46%</sub> | 4.9<br><sub>3,6,6,4,3</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 0.6<br><sub>0,0,1,1,2</sub> | 0.5<br><sub>o 43% · u 57%</sub> | 0.9 | 1.0 | 3.1 | 42.1 |
| Pelle Larsson | 98% | 27.3<br><sub>30,26,30,33,24</sub> | 10.5<br><sub>8,18,8,20,11</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>4,3,4,10,0</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.6<br><sub>5,3,0,2,4</sub> |  | 1.0<br><sub>2,1,1,2,2</sub> |  | 0.7 | 0.2 | 1.6 | 16.3 |
| Klay Thompson | 98% | 25.0<br><sub>22,27,27,30,23</sub> | 12.3<br><sub>11,14,11,18,14</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>2,4,2,1,3</sub> |  | 1.7<br><sub>2,1,1,2,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>3,4,3,4,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 0.5 | 0.5 | 0.9 | 16.1 |
| Andrew Wiggins | 72% | 17.9<br><sub>16,-,-,18,14</sub> | 6.6<br><sub>3,-,-,5,7</sub> |  | 2.3<br><sub>2,-,-,1,1</sub> |  | 1.1<br><sub>0,-,-,3,1</sub> |  | 0.8<br><sub>1,-,-,1,1</sub> |  | 0.5 | 0.4 | 0.8 | 9.9 |
| Ryan Conwell | 99% | 17.3<br><sub>27,20,24,15,13</sub> | 6.6<br><sub>14,9,3,3,8</sub> |  | 1.4<br><sub>0,2,0,1,1</sub> |  | 1.1<br><sub>1,3,0,4,0</sub> |  | 1.0<br><sub>4,3,1,1,2</sub> |  | 0.6 | 0.1 | 0.8 | 9.1 |
| Nikola Jovic | 91% | 15.3<br><sub>9,23,25,22,17</sub> | 5.4<br><sub>6,5,15,10,4</sub> |  | 2.6<br><sub>0,5,4,2,2</sub> |  | 1.6<br><sub>1,4,5,4,0</sub> |  | 0.7<br><sub>2,1,3,2,1</sub> |  | 0.4 | 0.2 | 0.8 | 9.7 |
| Bobby Portis | 99% | 15.3<br><sub>16,14,19,19,16</sub> | 6.3<br><sub>6,2,6,8,2</sub> |  | 4.0<br><sub>4,2,9,4,4</sub> |  | 0.7<br><sub>1,2,1,1,1</sub> |  | 0.8<br><sub>2,0,1,2,0</sub> |  | 0.4 | 0.2 | 0.6 | 11.1 |
| Tim Hardaway Jr. | 52% | 11.9<br><sub>-,19,16,-,10</sub> | 5.3<br><sub>-,14,4,-,13</sub> |  | 1.3<br><sub>-,5,2,-,2</sub> |  | 0.5<br><sub>-,1,1,-,1</sub> |  | 0.7<br><sub>-,2,0,-,3</sub> |  | 0.2 | 0.1 | 0.4 | 7.1 |
| Myron Gardner | 67% | 11.4<br><sub>-,13,-,5,16</sub> | 3.7<br><sub>-,3,-,2,5</sub> |  | 2.5<br><sub>-,2,-,2,2</sub> |  | 0.7<br><sub>-,1,-,0,1</sub> |  | 0.4<br><sub>-,1,-,0,1</sub> |  | 0.3 | 0.2 | 0.5 | 6.9 |
| Dru Smith | 58% | 9.4<br><sub>10,26,-,-,7</sub> | 2.4<br><sub>0,4,-,-,0</sub> |  | 1.3<br><sub>1,2,-,-,0</sub> |  | 1.3<br><sub>4,4,-,-,2</sub> |  | 0.1<br><sub>0,0,-,-,0</sub> |  | 0.7 | 0.1 | 0.5 | 5.0 |
| Simone Fontecchio | 52% | 7.6<br><sub>-,2,-,-,7</sub> | 3.3<br><sub>-,0,-,-,0</sub> |  | 1.3<br><sub>-,0,-,-,2</sub> |  | 0.5<br><sub>-,0,-,-,0</sub> |  | 0.4<br><sub>-,0,-,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 5.1 |
| Keshad Johnson | 52% | 6.0<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.3 |
| Nick Richards | 52% | 5.9<br><sub>-,1,-,-,7</sub> | 2.7<br><sub>-,0,-,-,2</sub> |  | 1.8<br><sub>-,0,-,-,2</sub> |  | 0.2<br><sub>-,0,-,-,0</sub> |  | 0.1<br><sub>-,0,-,-,0</sub> |  | 0.1 | 0.2 | 0.4 | 4.7 |
| Vladislav Goldin | 30% | 5.3<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.4 | 0.4 | 3.6 |
| Tre Donaldson | 43% | 5.2<br><sub>-,2,-,-,-</sub> | 2.6<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.1 | 0.1 | 0.5 | 3.2 |

</details>

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 35.5<br><sub>-,40,30,36,41</sub> | 28.1<br><sub>-,36,35,35,26</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 8.9<br><sub>-,7,6,9,6</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 7.0<br><sub>-,6,11,4,4</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 3.4<br><sub>-,4,7,4,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.5 | 3.2 | 44.0 |
| Derrick White | 98% | 31.0<br><sub>31,-,27,36,38</sub> | 14.9<br><sub>23,-,11,16,15</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>4,-,6,5,9</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>9,-,5,7,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.3<br><sub>3,-,3,3,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.8 | 1.3 | 24.0 |
| Paul George | 88% | 30.9<br><sub>25,-,22,32,43</sub> | 18.9<br><sub>10,-,23,30,21</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>3,-,1,4,3</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 3.6<br><sub>6,-,1,2,1</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>2,-,5,6,3</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.5 | 0.3 | 2.2 | 27.4 |
| Payton Pritchard | 88% | 27.5<br><sub>-,-,31,31,30</sub> | 14.0<br><sub>-,-,16,12,11</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>-,-,2,2,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>-,-,6,4,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>-,-,2,2,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.7 | 0.1 | 1.1 | 21.1 |
| Neemias Queta | 99% | 23.1<br><sub>27,28,12,-,27</sub> | 10.8<br><sub>17,18,2,-,17</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 8.3<br><sub>7,11,5,-,16</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>4,6,3,-,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.4<br><sub>1,0,0,-,3</sub> | 0.5<br><sub>o 33% · u 67%</sub> | 0.5 | 1.0 | 1.4 | 21.3 |
| Baylor Scheierman | 88% | 20.8<br><sub>26,30,-,18,28</sub> | 7.8<br><sub>25,14,-,2,6</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>14,7,-,9,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>5,2,-,1,1</sub> |  | 1.2<br><sub>5,2,-,0,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.8 | 0.1 | 0.8 | 14.3 |
| Mitchell Robinson | 99% | 19.1<br><sub>-,20,18,26,24</sub> | 5.6<br><sub>-,9,4,12,4</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 7.4<br><sub>-,5,7,11,11</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 0.7<br><sub>-,2,0,4,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.7 | 1.2 | 0.8 | 13.7 |
| Sam Hauser | 99% | 17.7<br><sub>22,34,24,13,16</sub> | 6.9<br><sub>14,13,14,3,0</sub> | 5.5 · –<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>1,4,3,0,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>4,1,1,4,2</sub> |  | 1.2<br><sub>4,3,3,1,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.4 | 0.1 | 0.4 | 10.7 |
| Jordan Walsh | 96% | 13.7<br><sub>18,25,17,19,15</sub> | 5.0<br><sub>11,12,8,2,7</sub> |  | 2.8<br><sub>5,4,1,4,6</sub> |  | 0.7<br><sub>0,0,1,1,2</sub> |  | 0.6<br><sub>3,2,2,0,1</sub> |  | 0.5 | 0.2 | 0.4 | 8.4 |
| Luka Garza | 63% | 10.0<br><sub>21,-,18,20,-</sub> | 4.6<br><sub>20,-,10,6,-</sub> |  | 2.3<br><sub>1,-,5,3,-</sub> |  | 0.8<br><sub>3,-,5,0,-</sub> |  | 0.4<br><sub>3,-,2,2,-</sub> |  | 0.2 | 0.3 | 0.4 | 7.7 |
| Hugo Gonzalez | 91% | 10.0<br><sub>28,11,29,9,4</sub> | 3.2<br><sub>6,0,15,0,0</sub> |  | 2.1<br><sub>8,2,3,5,0</sub> |  | 0.6<br><sub>2,0,2,0,0</sub> |  | 0.3<br><sub>0,0,2,0,0</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Mike Conley | 48% | 7.7<br><sub>10,28,-,-,-</sub> | 2.9<br><sub>0,12,-,-,-</sub> |  | 0.9<br><sub>1,4,-,-,-</sub> |  | 1.6<br><sub>5,8,-,-,-</sub> |  | 0.3<br><sub>0,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 5.4 |
| Ron Harper Jr. | 52% | 6.9<br><sub>20,17,12,-,-</sub> | 2.8<br><sub>6,5,6,-,-</sub> |  | 0.9<br><sub>2,1,1,-,-</sub> |  | 0.4<br><sub>1,2,0,-,-</sub> |  | 0.3<br><sub>2,1,2,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.1 |
| Devin Carter | 63% | 6.8<br><sub>4,6,-,-,-</sub> | 3.1<br><sub>0,0,-,-,-</sub> |  | 1.4<br><sub>2,2,-,-,-</sub> |  | 1.0<br><sub>3,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 5.5 |
| Chris Cenac Jr. | 23% | 5.7<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.4 | 4.1 |
| Dillon Mitchell | 48% | 5.6<br><sub>6,-,-,-,-</sub> | 2.2<br><sub>2,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>1,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 2.8 |

</details>


### PHI @ LAL
Out: Luka Doncic (LAL), Joel Embiid (PHI), Ariel Hukporti (PHI)

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 98% | 34.1<br><sub>34,31,33,36,31</sub> | 21.8<br><sub>29,15,31,18,17</sub> | 25.5 · –<br><sub>o 44% · u 56%</sub> | 3.2<br><sub>1,3,2,1,6</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 5.4<br><sub>2,2,4,3,2</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>0,1,5,1,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.4 | 2.3 | 30.5 |
| VJ Edgecombe | 99% | 33.0<br><sub>38,34,40,37,29</sub> | 13.2<br><sub>9,5,16,9,7</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 5.1<br><sub>5,3,5,7,1</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>6,4,4,5,3</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.6<br><sub>0,1,3,0,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.4 | 0.4 | 1.8 | 23.1 |
| LeBron James | 92% | 32.3<br><sub>33,29,38,34,-</sub> | 17.1<br><sub>16,14,21,21,-</sub> | 19.5 · –<br><sub>o 45% · u 55%</sub> | 5.9<br><sub>4,1,7,5,-</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 6.1<br><sub>5,6,6,9,-</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>3,2,3,5,-</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.4 | 2.7 | 29.1 |
| Jaylen Brown | 99% | 30.2<br><sub>-,-,25,32,31</sub> | 19.7<br><sub>-,-,6,25,20</sub> | 22.5 · –<br><sub>o 46% · u 54%</sub> | 5.1<br><sub>-,-,3,3,5</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>-,-,2,2,6</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>-,-,0,1,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.4 | 2.7 | 28.6 |
| Dean Wade | 91% | 21.8<br><sub>-,-,23,21,23</sub> | 4.1<br><sub>-,-,3,6,6</sub> | 3.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>-,-,5,1,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>-,-,4,1,2</sub> |  | 0.6<br><sub>-,-,1,2,2</sub> |  | 0.7 | 0.3 | 0.5 | 8.8 |
| Kentavious Caldwell-Pope | 99% | 20.5<br><sub>30,25,16,22,20</sub> | 5.0<br><sub>11,6,0,3,5</sub> |  | 2.1<br><sub>2,2,1,3,4</sub> |  | 1.4<br><sub>2,1,2,1,1</sub> |  | 0.6<br><sub>3,0,0,1,1</sub> |  | 0.8 | 0.2 | 0.7 | 8.4 |
| Anfernee Simons | 99% | 19.4<br><sub>24,20,12,14,26</sub> | 8.4<br><sub>9,8,2,5,12</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>2,1,1,0,2</sub> |  | 1.3<br><sub>0,1,0,0,2</sub> |  | 1.3<br><sub>3,2,0,1,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.5 | 0.1 | 0.9 | 11.4 |
| Dominick Barlow | 91% | 15.6<br><sub>14,14,18,14,13</sub> | 5.4<br><sub>6,6,2,4,4</sub> |  | 3.3<br><sub>2,2,4,2,1</sub> |  | 0.7<br><sub>1,0,0,0,0</sub> |  | 0.1<br><sub>0,1,0,0,0</sub> |  | 0.7 | 0.5 | 0.5 | 9.4 |
| Adem Bona | 92% | 15.6<br><sub>8,14,4,25,19</sub> | 4.0<br><sub>2,2,0,4,8</sub> | 5.5 · –<br><sub>o 45% · u 55%</sub> | 4.2<br><sub>6,3,0,3,5</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 0.6<br><sub>0,1,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.7 | 0.8 | 8.8 |
| Jabari Walker | 98% | 12.7<br><sub>7,9,-,6,20</sub> | 4.6<br><sub>0,3,-,1,9</sub> |  | 3.2<br><sub>3,1,-,1,1</sub> |  | 0.6<br><sub>1,0,-,0,0</sub> |  | 0.3<br><sub>0,1,-,0,2</sub> |  | 0.4 | 0.1 | 0.5 | 8.4 |
| Justin Edwards | 63% | 7.8<br><sub>9,12,-,-,7</sub> | 3.0<br><sub>0,6,-,-,5</sub> |  | 1.0<br><sub>0,0,-,-,2</sub> |  | 0.4<br><sub>1,1,-,-,1</sub> |  | 0.3<br><sub>0,2,-,-,1</sub> |  | 0.3 | 0.1 | 0.3 | 4.4 |
| Rayan Rupert | 58% | 7.4<br><sub>-,-,-,-,5</sub> | 2.8<br><sub>-,-,-,-,2</sub> |  | 1.5<br><sub>-,-,-,-,1</sub> |  | 0.6<br><sub>-,-,-,-,1</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.4 | 4.9 |
| Labaron Philon Jr. | 63% | 6.7<br><sub>3,14,-,-,7</sub> | 3.0<br><sub>2,7,-,-,0</sub> |  | 0.8<br><sub>0,0,-,-,0</sub> |  | 0.9<br><sub>0,2,-,-,2</sub> |  | 0.1<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 4.6 |
| Tacko Fall | 67% | 6.3<br><sub>5,2,-,-,8</sub> | 2.0<br><sub>2,0,-,-,2</sub> |  | 1.8<br><sub>2,0,-,-,0</sub> |  | 0.2<br><sub>0,0,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.2 | 0.5 | 0.4 | 4.0 |
| Caleb Love | 63% | 5.8<br><sub>-,9,-,-,-</sub> | 2.3<br><sub>-,3,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,1,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.5 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves | 99% | 36.8<br><sub>39,38,36,37,27</sub> | 29.5<br><sub>35,35,27,16,18</sub> | 28.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>10,7,4,2,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 6.7<br><sub>4,8,8,6,4</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>5,6,4,0,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.4 | 3.6 | 40.8 |
| Walker Kessler | 99% | 31.9<br><sub>34,30,35,34,25</sub> | 12.3<br><sub>7,12,12,17,5</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 12.1<br><sub>12,8,13,20,4</sub> | 11.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>4,3,0,3,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.7 | 2.2 | 1.7 | 26.7 |
| Quentin Grimes | 99% | 29.8<br><sub>32,31,37,20,22</sub> | 14.2<br><sub>14,9,25,3,4</sub> | 17.5 · –<br><sub>o 45% · u 55%</sub> | 3.5<br><sub>4,2,3,3,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.5<br><sub>1,3,7,0,2</sub> | 4.5<br><sub>o 38% · u 62%</sub> | 1.8<br><sub>3,3,2,0,0</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.7 | 0.3 | 1.9 | 21.3 |
| Jake LaRavia | 99% | 27.6<br><sub>28,34,37,33,18</sub> | 8.8<br><sub>6,11,13,9,4</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 4.3<br><sub>4,2,2,5,3</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>4,3,1,1,0</sub> |  | 1.0<br><sub>0,2,2,1,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 1.2 | 0.6 | 1.2 | 15.3 |
| Ziaire Williams | 99% | 21.5<br><sub>13,20,32,23,18</sub> | 8.9<br><sub>3,3,14,5,16</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>3,1,6,3,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>0,0,3,1,0</sub> |  | 1.2<br><sub>1,1,3,1,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.3 | 0.9 | 12.9 |
| Matisse Thybulle | 99% | 21.0<br><sub>25,6,-,23,16</sub> | 6.3<br><sub>0,0,-,3,0</sub> | 6.5 · –<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>4,0,-,1,4</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.2<br><sub>2,0,-,3,0</sub> |  | 0.9<br><sub>0,0,-,1,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.8 | 0.6 | 0.9 | 10.0 |
| Collin Sexton | 99% | 17.7<br><sub>11,17,23,12,13</sub> | 11.9<br><sub>6,8,14,10,10</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>1,3,2,1,0</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 2.5<br><sub>1,2,4,1,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>0,1,0,2,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.6 | 0.2 | 1.7 | 16.4 |
| Sandro Mamukelashvili | 99% | 17.4<br><sub>17,9,19,11,16</sub> | 8.0<br><sub>4,0,6,5,7</sub> |  | 3.6<br><sub>0,2,6,2,6</sub> |  | 1.3<br><sub>3,1,2,0,0</sub> |  | 0.9<br><sub>0,0,0,1,2</sub> |  | 0.5 | 0.4 | 0.7 | 13.0 |
| Adou Thiero | 86% | 12.5<br><sub>8,19,-,-,16</sub> | 4.0<br><sub>4,11,-,-,3</sub> |  | 2.6<br><sub>1,1,-,-,6</sub> |  | 0.9<br><sub>0,1,-,-,1</sub> |  | 0.1<br><sub>0,0,-,-,0</sub> |  | 0.5 | 0.5 | 0.7 | 7.5 |
| Cameron Carr | 52% | 11.6<br><sub>-,-,8,-,12</sub> | 5.7<br><sub>-,-,3,-,11</sub> |  | 1.7<br><sub>-,-,2,-,2</sub> |  | 0.6<br><sub>-,-,0,-,1</sub> |  | 0.8<br><sub>-,-,1,-,3</sub> |  | 0.3 | 0.1 | 0.7 | 8.0 |
| Jarred Vanderbilt | 72% | 11.6<br><sub>-,-,11,11,11</sub> | 2.5<br><sub>-,-,0,2,0</sub> |  | 3.5<br><sub>-,-,5,4,6</sub> |  | 1.0<br><sub>-,-,1,1,2</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.6 | 0.2 | 0.5 | 7.1 |
| Carson Cooper | 35% | 9.1<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.6 | 7.2 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Arthur Kaluma | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Jaden Hardy | 38% | 8.0<br><sub>-,-,-,-,6</sub> | 4.8<br><sub>-,-,-,-,6</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> |  | 0.6<br><sub>-,-,-,-,2</sub> |  | 0.2 | 0.1 | 0.7 | 6.5 |
| Kevon Looney | 38% | 8.0<br><sub>-,-,-,-,7</sub> | 1.7<br><sub>-,-,-,-,2</sub> |  | 3.1<br><sub>-,-,-,-,3</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 5.4 |
| Bronny James | 48% | 7.7<br><sub>-,-,-,-,9</sub> | 2.6<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.5 | 3.0 |
| Chris Manon | 52% | 5.7<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.1 |

</details>


### OKC @ MIN
Out: Joan Beringer (MIN), Anthony Edwards (MIN), Bones Hyland (MIN), Terrence Shannon Jr. (MIN), Chet Holmgren (OKC), Ajay Mitchell (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Jaylin Williams (OKC)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 113.0–111.6 | OKC 54% | 1.85 / 2.18 | MIN +1.5 | 224.5 | MIN -4.5 covers 34%; o223.5 52% |
| Expected (weighted by chance each plays) | 112.6–112.1 | OKC 52% | 1.93 / 2.07 | MIN +1.5 | 224.5 | MIN -4.5 covers 37%; o223.5 53% |
| if Donte DiVincenzo plays | 113.0–111.6 | OKC 54% | 1.85 / 2.18 | MIN +1.5 | 224.5 | MIN -4.5 covers 34%; o223.5 52% |
| if Jonathan Kuminga plays | 112.5–112.7 | OKC 50% | 2.02 / 1.98 | MIN +0.5 | 225.5 | MIN -4.5 covers 38%; o223.5 54% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donte DiVincenzo (MIN) | Questionable | 55% | 21.7 | 9.3 | 2.6 | 2.6 | 1.7 | 0.8 | 0.3 | 1.2 | 14.5 | full tables below |
| Jonathan Kuminga (MIN) | Questionable | 55% | 35.5 | 17.0 | 6.6 | 2.8 | 1.6 | 0.9 | 0.6 | 2.3 | 26.4 | full tables below |

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 36.1<br><sub>30,35,38,36,35</sub> | 33.2<br><sub>27,20,34,31,20</sub> | 31.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>5,2,6,2,4</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 5.9<br><sub>5,4,6,4,4</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 1.8<br><sub>2,2,0,1,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.3 | 0.9 | 2.7 | 43.5 |
| Jared McCain | 99% | 32.2<br><sub>29,31,30,31,34</sub> | 17.3<br><sub>16,23,25,15,22</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>1,1,2,4,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>1,5,1,2,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>2,4,5,2,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.2 | 1.5 | 22.5 |
| Isaiah Hartenstein | 86% | 30.1<br><sub>-,30,30,34,32</sub> | 10.0<br><sub>-,11,10,19,13</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 11.0<br><sub>-,5,16,12,11</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>-,4,3,2,6</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 0.2<br><sub>-,1,0,2,1</sub> |  | 1.1 | 0.9 | 1.9 | 25.1 |
| Kenrich Williams | 99% | 29.5<br><sub>29,30,28,26,32</sub> | 11.1<br><sub>6,12,14,14,10</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>3,4,2,2,8</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>3,3,2,0,5</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>0,1,2,2,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.3 | 0.9 | 18.4 |
| Aday Mara | 88% | 28.1<br><sub>31,26,25,30,31</sub> | 13.1<br><sub>21,6,12,16,25</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 8.4<br><sub>8,4,7,7,7</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>2,1,2,6,7</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 2.1 | 1.9 | 24.4 |
| Bennett Stirtz | 99% | 25.4<br><sub>24,26,29,25,24</sub> | 9.7<br><sub>6,7,13,5,10</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>3,3,2,2,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>4,0,5,3,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>2,1,3,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.2 | 0.7 | 14.3 |
| Nique Clifford | 91% | 19.8<br><sub>23,8,24,20,23</sub> | 6.2<br><sub>11,0,9,12,6</sub> |  | 3.1<br><sub>7,2,3,1,2</sub> |  | 1.2<br><sub>1,0,0,2,1</sub> |  | 0.5<br><sub>1,0,1,2,0</sub> |  | 0.7 | 0.3 | 0.8 | 10.5 |
| Alex Caruso | 52% | 19.8<br><sub>8,-,-,-,-</sub> | 7.8<br><sub>4,-,-,-,-</sub> | 8.5 · –<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>3,-,-,-,-</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>1,-,-,-,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.0<br><sub>0,-,-,-,-</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.4 | 1.0 | 12.9 |
| Nikola Topic | 91% | 14.4<br><sub>14,22,18,17,13</sub> | 4.9<br><sub>6,15,3,5,2</sub> |  | 1.8<br><sub>3,2,2,2,4</sub> |  | 2.2<br><sub>2,1,3,3,2</sub> |  | 0.3<br><sub>0,1,0,1,0</sub> |  | 0.5 | 0.1 | 1.4 | 9.0 |
| Josh Dix | 80% | 13.5<br><sub>3,-,14,16,11</sub> | 3.2<br><sub>0,-,0,0,0</sub> |  | 1.6<br><sub>0,-,1,5,0</sub> |  | 0.8<br><sub>0,-,0,2,1</sub> |  | 0.3<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.2 | 0.4 | 5.6 |
| Micah Peavy | 98% | 11.9<br><sub>-,-,-,-,4</sub> | 3.0<br><sub>-,-,-,-,0</sub> |  | 2.4<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.2 | 0.3 | 5.9 |
| Brooks Barnhizer | 63% | 7.0<br><sub>3,1,6,4,-</sub> | 2.1<br><sub>0,0,0,0,-</sub> |  | 1.7<br><sub>1,0,3,1,-</sub> |  | 0.4<br><sub>0,0,1,0,-</sub> |  | 0.1<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |

</details>

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels | 93% | 38.3<br><sub>39,39,39,32,36</sub> | 21.6<br><sub>21,15,24,13,9</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 7.2<br><sub>13,5,8,4,6</sub> | 5.5<br><sub>o 58% · u 42%</sub> | 4.2<br><sub>7,4,4,0,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>2,1,2,1,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.3 | 1.0 | 3.1 | 33.0 |
| Ayo Dosunmu | 99% | 37.5<br><sub>36,42,39,24,36</sub> | 21.9<br><sub>18,28,16,7,14</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>4,10,4,2,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.8<br><sub>2,3,4,1,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>2,1,2,1,0</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.2 | 0.4 | 2.8 | 31.3 |
| Rudy Gobert | 96% | 36.0<br><sub>36,18,40,36,40</sub> | 13.0<br><sub>9,5,13,13,23</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 12.7<br><sub>12,5,10,14,18</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>2,3,1,6,3</sub> | 1.5<br><sub>o 65% · u 35%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.3 | 1.7 | 28.7 |
| LaMelo Ball | 99% | 35.5<br><sub>30,39,32,35,31</sub> | 23.8<br><sub>29,22,28,39,11</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>4,5,3,4,5</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 8.4<br><sub>7,17,8,7,8</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>7,5,2,6,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.4 | 0.3 | 4.0 | 37.4 |
| Trey Lyles | 99% | 29.3<br><sub>18,26,17,22,20</sub> | 11.8<br><sub>11,21,2,7,8</sub> |  | 6.8<br><sub>4,7,4,5,3</sub> |  | 1.8<br><sub>0,2,4,1,0</sub> |  | 2.0<br><sub>2,4,0,1,2</sub> |  | 0.7 | 0.5 | 1.1 | 20.3 |
| Jaylen Clark | 88% | 22.7<br><sub>-,17,11,17,14</sub> | 7.8<br><sub>-,5,5,4,0</sub> |  | 3.2<br><sub>-,0,4,0,5</sub> |  | 1.4<br><sub>-,3,0,1,1</sub> |  | 1.1<br><sub>-,1,0,0,0</sub> |  | 1.1 | 0.2 | 0.8 | 12.4 |
| Zyon Pullin | 91% | 18.6<br><sub>15,18,3,19,5</sub> | 7.2<br><sub>4,2,0,7,0</sub> |  | 2.2<br><sub>1,2,0,1,2</sub> |  | 2.9<br><sub>3,2,1,4,3</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.2 | 0.9 | 12.2 |
| Cody Williams | 36% | 11.4<br><sub>-,-,-,-,-</sub> | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 2.7 |
| Johni Broome | 72% | 11.3<br><sub>4,5,3,2,-</sub> | 3.7<br><sub>0,2,0,0,-</sub> |  | 3.0<br><sub>0,3,1,1,-</sub> |  | 0.6<br><sub>0,0,0,0,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 0.4 | 0.3 | 0.6 | 7.3 |
| Isaiah Evans | 30% | 10.0<br><sub>-,-,-,-,-</sub> | 9.5<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 12.2 |
| Rocco Zikarsky | 43% | 9.7<br><sub>-,-,-,-,3</sub> | 3.1<br><sub>-,-,-,-,0</sub> |  | 2.9<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.8 | 0.5 | 6.5 |

</details>

<details><summary>if Donte DiVincenzo plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels (MIN) | 93% | 38.3<br><sub>39,39,39,32,36</sub> | 20.7<br><sub>21,15,24,13,9</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 7.2<br><sub>13,5,8,4,6</sub> | 5.5<br><sub>o 58% · u 42%</sub> | 4.2<br><sub>7,4,4,0,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>2,1,2,1,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.3 | 1.1 | 3.1 | 32.1 |
| Ayo Dosunmu (MIN) | 99% | 37.5<br><sub>36,42,39,24,36</sub> | 21.0<br><sub>18,28,16,7,14</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>4,10,4,2,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.8<br><sub>2,3,4,1,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>2,1,2,1,0</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.2 | 0.4 | 2.8 | 30.3 |
| Rudy Gobert (MIN) | 96% | 36.0<br><sub>36,18,40,36,40</sub> | 12.5<br><sub>9,5,13,13,23</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 12.7<br><sub>12,5,10,14,18</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>2,3,1,6,3</sub> | 1.5<br><sub>o 65% · u 35%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.3 | 1.7 | 28.2 |
| LaMelo Ball (MIN) | 99% | 35.5<br><sub>30,39,32,35,31</sub> | 22.8<br><sub>29,22,28,39,11</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>4,5,3,4,5</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 8.4<br><sub>7,17,8,7,8</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>7,5,2,6,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.4 | 0.3 | 4.1 | 36.4 |
| Trey Lyles (MIN) | 99% | 29.3<br><sub>18,26,17,22,20</sub> | 11.3<br><sub>11,21,2,7,8</sub> |  | 6.8<br><sub>4,7,4,5,3</sub> |  | 1.7<br><sub>0,2,4,1,0</sub> |  | 2.0<br><sub>2,4,0,1,2</sub> |  | 0.7 | 0.4 | 1.1 | 19.9 |
| Jaylen Clark (MIN) | 88% | 22.8<br><sub>-,17,11,17,14</sub> | 7.5<br><sub>-,5,5,4,0</sub> |  | 3.2<br><sub>-,0,4,0,5</sub> |  | 1.4<br><sub>-,3,0,1,1</sub> |  | 1.0<br><sub>-,1,0,0,0</sub> |  | 1.0 | 0.2 | 0.8 | 12.1 |
| Donte DiVincenzo (MIN) | 100% | 21.7 | 9.3 |  | 2.6 |  | 2.6 |  | 1.7 |  | 0.8 | 0.3 | 1.2 | 14.5 |
| Zyon Pullin (MIN) | 91% | 18.6<br><sub>15,18,3,19,5</sub> | 6.8<br><sub>4,2,0,7,0</sub> |  | 2.2<br><sub>1,2,0,1,2</sub> |  | 2.9<br><sub>3,2,1,4,3</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.2 | 0.9 | 11.9 |
| Cody Williams (MIN) | 36% | 11.5<br><sub>-,-,-,-,-</sub> | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 2.7 |
| Johni Broome (MIN) | 72% | 11.2<br><sub>4,5,3,2,-</sub> | 3.5<br><sub>0,2,0,0,-</sub> |  | 3.0<br><sub>0,3,1,1,-</sub> |  | 0.6<br><sub>0,0,0,0,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 0.4 | 0.3 | 0.6 | 7.0 |
| Isaiah Evans (MIN) | 30% | 9.9<br><sub>-,-,-,-,-</sub> | 8.9<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 11.6 |
| Rocco Zikarsky (MIN) | 43% | 9.7<br><sub>-,-,-,-,3</sub> | 3.0<br><sub>-,-,-,-,0</sub> |  | 2.9<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.8 | 0.5 | 6.4 |
| Shai Gilgeous-Alexander (OKC) | 99% | 36.1<br><sub>30,35,38,36,35</sub> | 33.2<br><sub>27,20,34,31,20</sub> | 31.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>5,2,6,2,4</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 5.8<br><sub>5,4,6,4,4</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 1.8<br><sub>2,2,0,1,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.3 | 0.9 | 2.6 | 43.4 |
| Jared McCain (OKC) | 99% | 32.2<br><sub>29,31,30,31,34</sub> | 17.4<br><sub>16,23,25,15,22</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>1,1,2,4,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>1,5,1,2,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>2,4,5,2,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.2 | 1.5 | 22.5 |
| Isaiah Hartenstein (OKC) | 86% | 30.1<br><sub>-,30,30,34,32</sub> | 10.0<br><sub>-,11,10,19,13</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 11.0<br><sub>-,5,16,12,11</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>-,4,3,2,6</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 0.2<br><sub>-,1,0,2,1</sub> |  | 1.1 | 0.9 | 1.9 | 25.0 |
| Kenrich Williams (OKC) | 99% | 29.5<br><sub>29,30,28,26,32</sub> | 11.2<br><sub>6,12,14,14,10</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>3,4,2,2,8</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>3,3,2,0,5</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>0,1,2,2,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.3 | 0.9 | 18.4 |
| Aday Mara (OKC) | 88% | 28.2<br><sub>31,26,25,30,31</sub> | 13.1<br><sub>21,6,12,16,25</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 8.4<br><sub>8,4,7,7,7</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>2,1,2,6,7</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 2.1 | 1.8 | 24.4 |
| Bennett Stirtz (OKC) | 99% | 25.4<br><sub>24,26,29,25,24</sub> | 9.7<br><sub>6,7,13,5,10</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>3,3,2,2,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>4,0,5,3,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>2,1,3,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.2 | 0.7 | 14.3 |
| Nique Clifford (OKC) | 91% | 19.8<br><sub>23,8,24,20,23</sub> | 6.2<br><sub>11,0,9,12,6</sub> |  | 3.0<br><sub>7,2,3,1,2</sub> |  | 1.2<br><sub>1,0,0,2,1</sub> |  | 0.5<br><sub>1,0,1,2,0</sub> |  | 0.7 | 0.3 | 0.8 | 10.4 |
| Alex Caruso (OKC) | 52% | 19.7<br><sub>8,-,-,-,-</sub> | 7.7<br><sub>4,-,-,-,-</sub> | 8.5 · –<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>3,-,-,-,-</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>1,-,-,-,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.0<br><sub>0,-,-,-,-</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.4 | 1.0 | 12.7 |
| Nikola Topic (OKC) | 91% | 14.5<br><sub>14,22,18,17,13</sub> | 5.0<br><sub>6,15,3,5,2</sub> |  | 1.8<br><sub>3,2,2,2,4</sub> |  | 2.2<br><sub>2,1,3,3,2</sub> |  | 0.3<br><sub>0,1,0,1,0</sub> |  | 0.5 | 0.1 | 1.4 | 9.0 |
| Josh Dix (OKC) | 80% | 13.6<br><sub>3,-,14,16,11</sub> | 3.3<br><sub>0,-,0,0,0</sub> |  | 1.6<br><sub>0,-,1,5,0</sub> |  | 0.8<br><sub>0,-,0,2,1</sub> |  | 0.3<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.2 | 0.4 | 5.6 |
| Micah Peavy (OKC) | 98% | 11.9<br><sub>-,-,-,-,4</sub> | 3.0<br><sub>-,-,-,-,0</sub> |  | 2.4<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.2 | 0.3 | 5.8 |
| Brooks Barnhizer (OKC) | 63% | 7.1<br><sub>3,1,6,4,-</sub> | 2.1<br><sub>0,0,0,0,-</sub> |  | 1.7<br><sub>1,0,3,1,-</sub> |  | 0.4<br><sub>0,0,1,0,-</sub> |  | 0.1<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |

</details>

<details><summary>if Jonathan Kuminga plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels (MIN) | 93% | 37.1<br><sub>39,39,39,32,36</sub> | 19.2<br><sub>21,15,24,13,9</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 6.9<br><sub>13,5,8,4,6</sub> | 5.5<br><sub>o 58% · u 42%</sub> | 3.9<br><sub>7,4,4,0,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>2,1,2,1,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 1.0 | 2.4 | 30.0 |
| Ayo Dosunmu (MIN) | 99% | 37.0<br><sub>36,42,39,24,36</sub> | 20.4<br><sub>18,28,16,7,14</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>4,10,4,2,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.5<br><sub>2,3,4,1,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>2,1,2,1,0</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.2 | 0.4 | 2.3 | 29.2 |
| Jonathan Kuminga (MIN) | 100% | 35.5<br><sub>29,34,37,29,37</sub> | 17.0<br><sub>7,18,20,7,23</sub> | 15.5 · – | 6.6<br><sub>3,5,7,6,8</sub> | 5.5 | 2.8<br><sub>1,2,1,3,2</sub> | 2.5 | 1.6<br><sub>1,3,3,0,2</sub> | 1.5 | 0.9 | 0.6 | 2.3 | 26.4 |
| Rudy Gobert (MIN) | 96% | 35.3<br><sub>36,18,40,36,40</sub> | 12.1<br><sub>9,5,13,13,23</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 12.4<br><sub>12,5,10,14,18</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 2.8<br><sub>2,3,1,6,3</sub> | 1.5<br><sub>o 65% · u 35%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.3 | 1.5 | 27.2 |
| LaMelo Ball (MIN) | 99% | 34.5<br><sub>30,39,32,35,31</sub> | 22.3<br><sub>29,22,28,39,11</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>4,5,3,4,5</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 7.8<br><sub>7,17,8,7,8</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>7,5,2,6,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.3 | 0.3 | 3.4 | 35.1 |
| Trey Lyles (MIN) | 99% | 23.5<br><sub>18,26,17,22,20</sub> | 8.9<br><sub>11,21,2,7,8</sub> |  | 5.4<br><sub>4,7,4,5,3</sub> |  | 1.3<br><sub>0,2,4,1,0</sub> |  | 1.4<br><sub>2,4,0,1,2</sub> |  | 0.5 | 0.4 | 0.8 | 15.6 |
| Jaylen Clark (MIN) | 88% | 17.9<br><sub>-,17,11,17,14</sub> | 5.7<br><sub>-,5,5,4,0</sub> |  | 2.5<br><sub>-,0,4,0,5</sub> |  | 1.0<br><sub>-,3,0,1,1</sub> |  | 0.7<br><sub>-,1,0,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 9.2 |
| Zyon Pullin (MIN) | 91% | 15.0<br><sub>15,18,3,19,5</sub> | 5.8<br><sub>4,2,0,7,0</sub> |  | 1.8<br><sub>1,2,0,1,2</sub> |  | 2.2<br><sub>3,2,1,4,3</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.7 | 9.8 |
| Cody Williams (MIN) | 36% | 7.6<br><sub>-,-,-,-,-</sub> | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 1.8 |
| Rocco Zikarsky (MIN) | 43% | 7.3<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>-,-,-,-,0</sub> |  | 2.2<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.1 | 0.6 | 0.4 | 5.1 |
| Johni Broome (MIN) | 72% | 6.7<br><sub>4,5,3,2,-</sub> | 2.3<br><sub>0,2,0,0,-</sub> |  | 1.8<br><sub>0,3,1,1,-</sub> |  | 0.3<br><sub>0,0,0,0,-</sub> |  | 0.1<br><sub>0,0,0,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.5 |
| Isaiah Evans (MIN) | 30% | 6.4<br><sub>-,-,-,-,-</sub> | 6.2<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 7.9 |
| Shai Gilgeous-Alexander (OKC) | 99% | 36.1<br><sub>30,35,38,36,35</sub> | 33.2<br><sub>27,20,34,31,20</sub> | 31.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>5,2,6,2,4</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 5.8<br><sub>5,4,6,4,4</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 1.8<br><sub>2,2,0,1,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.3 | 0.9 | 2.6 | 43.5 |
| Jared McCain (OKC) | 99% | 32.3<br><sub>29,31,30,31,34</sub> | 17.4<br><sub>16,23,25,15,22</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>1,1,2,4,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>1,5,1,2,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>2,4,5,2,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.2 | 1.5 | 22.6 |
| Isaiah Hartenstein (OKC) | 86% | 30.1<br><sub>-,30,30,34,32</sub> | 9.9<br><sub>-,11,10,19,13</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 11.1<br><sub>-,5,16,12,11</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>-,4,3,2,6</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 0.2<br><sub>-,1,0,2,1</sub> |  | 1.1 | 0.9 | 1.9 | 25.0 |
| Kenrich Williams (OKC) | 99% | 29.5<br><sub>29,30,28,26,32</sub> | 11.1<br><sub>6,12,14,14,10</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>3,4,2,2,8</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>3,3,2,0,5</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>0,1,2,2,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.3 | 0.9 | 18.4 |
| Aday Mara (OKC) | 88% | 28.2<br><sub>31,26,25,30,31</sub> | 13.1<br><sub>21,6,12,16,25</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 8.4<br><sub>8,4,7,7,7</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>2,1,2,6,7</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 2.1 | 1.9 | 24.5 |
| Bennett Stirtz (OKC) | 99% | 25.3<br><sub>24,26,29,25,24</sub> | 9.7<br><sub>6,7,13,5,10</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>3,3,2,2,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>4,0,5,3,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>2,1,3,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.2 | 0.7 | 14.3 |
| Nique Clifford (OKC) | 91% | 19.8<br><sub>23,8,24,20,23</sub> | 6.2<br><sub>11,0,9,12,6</sub> |  | 3.0<br><sub>7,2,3,1,2</sub> |  | 1.2<br><sub>1,0,0,2,1</sub> |  | 0.5<br><sub>1,0,1,2,0</sub> |  | 0.7 | 0.3 | 0.8 | 10.5 |
| Alex Caruso (OKC) | 52% | 19.7<br><sub>8,-,-,-,-</sub> | 7.8<br><sub>4,-,-,-,-</sub> | 8.5 · –<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>3,-,-,-,-</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>1,-,-,-,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.0<br><sub>0,-,-,-,-</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.5 | 1.0 | 12.8 |
| Nikola Topic (OKC) | 91% | 14.3<br><sub>14,22,18,17,13</sub> | 4.8<br><sub>6,15,3,5,2</sub> |  | 1.8<br><sub>3,2,2,2,4</sub> |  | 2.2<br><sub>2,1,3,3,2</sub> |  | 0.3<br><sub>0,1,0,1,0</sub> |  | 0.5 | 0.1 | 1.4 | 8.9 |
| Josh Dix (OKC) | 80% | 13.5<br><sub>3,-,14,16,11</sub> | 3.2<br><sub>0,-,0,0,0</sub> |  | 1.6<br><sub>0,-,1,5,0</sub> |  | 0.8<br><sub>0,-,0,2,1</sub> |  | 0.3<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.2 | 0.4 | 5.6 |
| Micah Peavy (OKC) | 98% | 11.9<br><sub>-,-,-,-,4</sub> | 3.0<br><sub>-,-,-,-,0</sub> |  | 2.4<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.2 | 0.3 | 5.8 |
| Brooks Barnhizer (OKC) | 63% | 7.0<br><sub>3,1,6,4,-</sub> | 2.1<br><sub>0,0,0,0,-</sub> |  | 1.6<br><sub>1,0,3,1,-</sub> |  | 0.4<br><sub>0,0,1,0,-</sub> |  | 0.1<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |

</details>


### DEN @ GSW
Out: Jimmy Butler III (GSW), De'Anthony Melton (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW), Trevon Brazile (DEN), DeMar DeRozan (DEN), Spencer Jones (DEN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray AST under 6.5 | DEN @ GSW | draftkings | 2.02 | 2.02 | 1.64 | 61.1% | 46.3% | 49.6% | +0.2% | +23.5% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.7–114.9 | DEN 58% | 1.73 / 2.38 | GSW +3.5 | 232.5 | GSW +4.5 covers 54%; o235.5 44% |
| Expected (weighted by chance each plays) | 117.0–116.1 | DEN 53% | 1.90 / 2.12 | GSW +1.5 | 232.5 | GSW +4.5 covers 59%; o235.5 44% |
| if Stephen Curry plays | 116.7–117.0 | DEN 49% | 2.03 / 1.97 | GSW +0.5 | 233.5 | GSW +4.5 covers 63%; o235.5 46% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephen Curry (GSW) | Questionable | 55% | 31.0 | 25.5 | 4.2 | 4.8 | 4.0 | 1.0 | 0.3 | 2.3 | 34.5 | full tables below |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic | 99% | 34.5<br><sub>34,39,37,29,30</sub> | 22.9<br><sub>30,29,18,13,14</sub> | 24.5 · –<br><sub>o 46% · u 54%</sub> | 10.0<br><sub>5,11,4,8,6</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 9.5<br><sub>6,9,7,12,10</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>1,2,1,1,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.5 | 0.7 | 3.3 | 42.4 |
| Jamal Murray | 99% | 34.3<br><sub>33,39,39,26,30</sub> | 22.8<br><sub>20,33,29,15,39</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>2,5,7,3,7</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 5.9<br><sub>2,10,10,5,7</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>2,4,3,1,8</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.6 | 2.4 | 32.9 |
| Christian Braun | 99% | 29.0<br><sub>32,33,33,19,18</sub> | 11.2<br><sub>9,6,9,4,9</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>7,3,5,4,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.4<br><sub>1,3,4,1,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>1,0,2,0,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.3 | 1.0 | 17.5 |
| Rui Hachimura | 99% | 28.8<br><sub>-,-,33,22,30</sub> | 13.8<br><sub>-,-,9,23,12</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>-,-,6,4,6</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>-,-,0,2,0</sub> |  | 1.9<br><sub>-,-,1,4,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.8 | 0.3 | 0.9 | 20.2 |
| Cameron Johnson | 99% | 25.3<br><sub>26,27,29,20,20</sub> | 11.8<br><sub>9,8,14,12,11</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>3,3,5,3,5</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.3<br><sub>2,1,0,1,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.8<br><sub>1,2,2,2,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.9 | 0.2 | 0.9 | 17.3 |
| Derrick Jones Jr. | 99% | 22.9<br><sub>-,-,21,18,23</sub> | 9.0<br><sub>-,-,12,9,12</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>-,-,3,11,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.0<br><sub>-,-,1,0,1</sub> |  | 1.0<br><sub>-,-,2,1,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.9 | 0.7 | 0.9 | 13.8 |
| Kris Dunn | 99% | 18.8<br><sub>-,-,16,20,20</sub> | 5.2<br><sub>-,-,5,4,11</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>-,-,1,3,2</sub> |  | 2.9<br><sub>-,-,2,7,5</sub> |  | 0.7<br><sub>-,-,1,1,3</sub> |  | 1.6 | 0.3 | 0.9 | 10.8 |
| Julian Strawther | 96% | 16.6<br><sub>16,22,9,17,21</sub> | 8.9<br><sub>10,10,0,13,15</sub> |  | 2.4<br><sub>1,1,2,3,6</sub> |  | 1.4<br><sub>4,2,1,1,2</sub> |  | 1.2<br><sub>0,2,0,1,3</sub> |  | 0.6 | 0.1 | 0.9 | 12.7 |
| Marvin Bagley III | 99% | 14.7<br><sub>14,20,11,19,14</sub> | 7.1<br><sub>10,6,6,13,2</sub> |  | 3.9<br><sub>1,5,2,6,3</sub> |  | 0.9<br><sub>2,0,0,1,1</sub> |  | 0.3<br><sub>2,0,0,0,0</sub> |  | 0.5 | 0.4 | 0.7 | 11.9 |
| Ryan Nembhard | 80% | 8.4<br><sub>15,9,-,9,5</sub> | 2.8<br><sub>5,0,-,2,1</sub> |  | 0.9<br><sub>2,2,-,0,1</sub> |  | 1.7<br><sub>3,2,-,4,0</sub> |  | 0.1<br><sub>1,0,-,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 5.5 |
| Cam Whitmore | 67% | 8.0<br><sub>-,-,-,-,-</sub> | 4.3<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.2 |
| Bryce Hopkins | 52% | 7.5<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.0 |
| Tyus Jones | 58% | 6.6<br><sub>-,-,-,5,3</sub> | 1.7<br><sub>-,-,-,0,1</sub> |  | 0.6<br><sub>-,-,-,2,0</sub> |  | 1.1<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.5 |
| Alpha Diallo | 58% | 6.5<br><sub>-,-,-,9,5</sub> | 2.4<br><sub>-,-,-,3,3</sub> |  | 1.1<br><sub>-,-,-,2,1</sub> |  | 0.5<br><sub>-,-,-,0,1</sub> |  | 0.1<br><sub>-,-,-,1,1</sub> |  | 0.2 | 0.2 | 0.4 | 3.9 |
| DaRon Holmes II | 58% | 6.0<br><sub>-,-,-,-,4</sub> | 2.8<br><sub>-,-,-,-,2</sub> |  | 1.2<br><sub>-,-,-,-,2</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.1 | 0.1 | 0.3 | 4.4 |

</details>

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 99% | 35.6<br><sub>31,37,34,33,37</sub> | 20.7<br><sub>26,14,15,29,24</sub> | 15.5 · –<br><sub>o 54% · u 46%</sub> | 5.4<br><sub>4,6,5,4,5</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 5.3<br><sub>4,4,3,11,1</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 2.9<br><sub>2,2,3,7,5</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.2 | 2.0 | 31.4 |
| Yaxel Lendeborg | 99% | 34.1<br><sub>29,29,34,33,34</sub> | 20.5<br><sub>15,6,26,13,9</sub> | 19.5 · –<br><sub>o 46% · u 54%</sub> | 7.3<br><sub>5,2,6,4,10</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 5.3<br><sub>4,6,4,6,8</sub> | 4.5<br><sub>o 44% · u 55%</sub> | 1.8<br><sub>1,0,2,1,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.7 | 2.8 | 33.1 |
| Draymond Green | 54% | 28.7<br><sub>25,-,-,-,31</sub> | 6.7<br><sub>0,-,-,-,4</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 5.1<br><sub>2,-,-,-,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 6.3<br><sub>5,-,-,-,8</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 0.8<br><sub>0,-,-,-,0</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.6 | 2.6 | 18.1 |
| Gui Santos | 99% | 25.5<br><sub>25,27,24,27,23</sub> | 11.8<br><sub>16,12,2,18,2</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>2,4,5,3,1</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 3.0<br><sub>2,2,3,3,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>2,0,0,4,0</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 0.8 | 0.3 | 1.4 | 19.2 |
| Charles Bassey | 99% | 22.0<br><sub>19,24,29,30,16</sub> | 10.7<br><sub>4,8,13,13,12</sub> |  | 8.1<br><sub>6,4,13,13,5</sub> |  | 1.5<br><sub>2,4,3,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 1.2 | 20.2 |
| Brandon Williams | 98% | 19.9<br><sub>17,18,19,16,16</sub> | 12.9<br><sub>11,12,11,4,17</sub> |  | 2.4<br><sub>3,0,3,1,1</sub> |  | 3.2<br><sub>1,2,2,3,2</sub> |  | 0.9<br><sub>1,0,0,0,2</sub> |  | 0.8 | 0.3 | 1.6 | 18.5 |
| Will Richard | 88% | 19.5<br><sub>21,13,16,25,11</sub> | 6.4<br><sub>6,12,3,15,0</sub> |  | 2.5<br><sub>3,1,6,2,0</sub> |  | 1.3<br><sub>0,1,0,1,0</sub> |  | 0.8<br><sub>0,4,1,1,0</sub> |  | 0.9 | 0.2 | 0.7 | 10.2 |
| Gary Payton II | 98% | 17.6<br><sub>17,24,19,13,13</sub> | 7.7<br><sub>4,18,11,4,4</sub> |  | 3.2<br><sub>4,3,7,3,5</sub> |  | 1.7<br><sub>1,3,5,1,1</sub> |  | 0.5<br><sub>0,2,1,0,0</sub> |  | 0.9 | 0.2 | 0.8 | 12.6 |
| Georges Niang | 99% | 17.6<br><sub>14,14,17,15,16</sub> | 7.7<br><sub>2,2,2,11,5</sub> |  | 2.5<br><sub>3,1,1,2,4</sub> |  | 1.4<br><sub>0,3,3,3,2</sub> |  | 1.2<br><sub>0,0,0,1,1</sub> |  | 0.3 | 0.1 | 0.8 | 11.6 |
| Al Horford | 99% | 17.3<br><sub>15,22,18,-,13</sub> | 6.1<br><sub>5,9,2,-,0</sub> |  | 3.6<br><sub>0,6,3,-,1</sub> |  | 1.9<br><sub>1,4,1,-,0</sub> |  | 0.9<br><sub>1,3,0,-,0</sub> |  | 0.4 | 0.8 | 0.5 | 11.7 |
| LJ Cryer | 52% | 14.0<br><sub>15,-,-,15,-</sub> | 7.1<br><sub>10,-,-,5,-</sub> |  | 1.3<br><sub>4,-,-,2,-</sub> |  | 1.4<br><sub>0,-,-,1,-</sub> |  | 1.2<br><sub>2,-,-,1,-</sub> |  | 0.3 | 0.1 | 0.6 | 9.8 |
| Graham Ike | 58% | 12.0<br><sub>6,-,-,18,-</sub> | 5.0<br><sub>1,-,-,4,-</sub> |  | 2.7<br><sub>1,-,-,2,-</sub> |  | 1.6<br><sub>2,-,-,4,-</sub> |  | 0.3<br><sub>0,-,-,0,-</sub> |  | 0.5 | 0.4 | 0.6 | 9.3 |
| Malevy Leons | 48% | 9.4<br><sub>7,-,-,14,-</sub> | 3.0<br><sub>6,-,-,2,-</sub> |  | 1.8<br><sub>0,-,-,3,-</sub> |  | 0.7<br><sub>1,-,-,0,-</sub> |  | 0.1<br><sub>1,-,-,0,-</sub> |  | 0.4 | 0.4 | 0.4 | 5.5 |

</details>

<details><summary>if Stephen Curry plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic (DEN) | 99% | 34.5<br><sub>34,39,37,29,30</sub> | 22.8<br><sub>30,29,18,13,14</sub> | 24.5 · –<br><sub>o 46% · u 54%</sub> | 10.0<br><sub>5,11,4,8,6</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 9.5<br><sub>6,9,7,12,10</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>1,2,1,1,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.4 | 0.7 | 3.3 | 42.3 |
| Jamal Murray (DEN) | 99% | 34.3<br><sub>33,39,39,26,30</sub> | 22.7<br><sub>20,33,29,15,39</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>2,5,7,3,7</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 6.0<br><sub>2,10,10,5,7</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>2,4,3,1,8</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.6 | 2.4 | 32.8 |
| Christian Braun (DEN) | 99% | 28.9<br><sub>32,33,33,19,18</sub> | 11.0<br><sub>9,6,9,4,9</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>7,3,5,4,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.4<br><sub>1,3,4,1,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1<br><sub>1,0,2,0,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.3 | 1.0 | 17.3 |
| Rui Hachimura (DEN) | 99% | 28.7<br><sub>-,-,33,22,30</sub> | 13.6<br><sub>-,-,9,23,12</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>-,-,6,4,6</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>-,-,0,2,0</sub> |  | 1.9<br><sub>-,-,1,4,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.8 | 0.3 | 1.0 | 19.9 |
| Cameron Johnson (DEN) | 99% | 25.3<br><sub>26,27,29,20,20</sub> | 11.7<br><sub>9,8,14,12,11</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>3,3,5,3,5</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.3<br><sub>2,1,0,1,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.8<br><sub>1,2,2,2,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.9 | 0.2 | 0.9 | 17.2 |
| Derrick Jones Jr. (DEN) | 99% | 22.9<br><sub>-,-,21,18,23</sub> | 8.9<br><sub>-,-,12,9,12</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>-,-,3,11,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.0<br><sub>-,-,1,0,1</sub> |  | 1.0<br><sub>-,-,2,1,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.9 | 0.7 | 0.9 | 13.8 |
| Kris Dunn (DEN) | 99% | 18.9<br><sub>-,-,16,20,20</sub> | 5.2<br><sub>-,-,5,4,11</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>-,-,1,3,2</sub> |  | 2.9<br><sub>-,-,2,7,5</sub> |  | 0.7<br><sub>-,-,1,1,3</sub> |  | 1.6 | 0.2 | 0.9 | 10.8 |
| Julian Strawther (DEN) | 96% | 16.6<br><sub>16,22,9,17,21</sub> | 8.8<br><sub>10,10,0,13,15</sub> |  | 2.4<br><sub>1,1,2,3,6</sub> |  | 1.4<br><sub>4,2,1,1,2</sub> |  | 1.2<br><sub>0,2,0,1,3</sub> |  | 0.6 | 0.1 | 0.9 | 12.5 |
| Marvin Bagley III (DEN) | 99% | 14.7<br><sub>14,20,11,19,14</sub> | 7.1<br><sub>10,6,6,13,2</sub> |  | 3.9<br><sub>1,5,2,6,3</sub> |  | 0.9<br><sub>2,0,0,1,1</sub> |  | 0.3<br><sub>2,0,0,0,0</sub> |  | 0.5 | 0.5 | 0.7 | 11.9 |
| Ryan Nembhard (DEN) | 80% | 8.5<br><sub>15,9,-,9,5</sub> | 2.9<br><sub>5,0,-,2,1</sub> |  | 0.9<br><sub>2,2,-,0,1</sub> |  | 1.7<br><sub>3,2,-,4,0</sub> |  | 0.1<br><sub>1,0,-,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 5.5 |
| Cam Whitmore (DEN) | 67% | 8.1<br><sub>-,-,-,-,-</sub> | 4.3<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.3 |
| Bryce Hopkins (DEN) | 52% | 7.6<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.1 |
| Alpha Diallo (DEN) | 58% | 6.5<br><sub>-,-,-,9,5</sub> | 2.4<br><sub>-,-,-,3,3</sub> |  | 1.1<br><sub>-,-,-,2,1</sub> |  | 0.5<br><sub>-,-,-,0,1</sub> |  | 0.1<br><sub>-,-,-,1,1</sub> |  | 0.2 | 0.2 | 0.3 | 4.0 |
| Tyus Jones (DEN) | 58% | 6.5<br><sub>-,-,-,5,3</sub> | 1.6<br><sub>-,-,-,0,1</sub> |  | 0.6<br><sub>-,-,-,2,0</sub> |  | 1.1<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.4 |
| DaRon Holmes II (DEN) | 58% | 6.0<br><sub>-,-,-,-,4</sub> | 2.7<br><sub>-,-,-,-,2</sub> |  | 1.2<br><sub>-,-,-,-,2</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.1 | 0.1 | 0.3 | 4.3 |
| Brandin Podziemski (GSW) | 99% | 34.4<br><sub>31,37,34,33,37</sub> | 17.8<br><sub>26,14,15,29,24</sub> | 15.5 · –<br><sub>o 54% · u 46%</sub> | 5.3<br><sub>4,6,5,4,5</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 4.4<br><sub>4,4,3,11,1</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 2.7<br><sub>2,2,3,7,5</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.2 | 1.6 | 27.5 |
| Yaxel Lendeborg (GSW) | 99% | 32.9<br><sub>29,29,34,33,34</sub> | 17.8<br><sub>15,6,26,13,9</sub> | 19.5 · –<br><sub>o 46% · u 54%</sub> | 7.1<br><sub>5,2,6,4,10</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 4.9<br><sub>4,6,4,6,8</sub> | 4.5<br><sub>o 44% · u 55%</sub> | 1.6<br><sub>1,0,2,1,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.7 | 2.3 | 29.8 |
| Stephen Curry (GSW) | 100% | 31.0<br><sub>-,34,31,-,31</sub> | 25.5<br><sub>-,19,31,-,32</sub> | 26.5 · – | 4.2<br><sub>-,7,2,-,10</sub> | 3.5 | 4.8<br><sub>-,7,6,-,3</sub> | 4.5 | 4.0<br><sub>-,2,6,-,5</sub> | 4.5 | 1.0 | 0.3 | 2.3 | 34.5 |
| Draymond Green (GSW) | 54% | 26.1<br><sub>25,-,-,-,31</sub> | 5.8<br><sub>0,-,-,-,4</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>2,-,-,-,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 5.7<br><sub>5,-,-,-,8</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 0.7<br><sub>0,-,-,-,0</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 0.9 | 0.6 | 2.1 | 16.2 |
| Gui Santos (GSW) | 99% | 22.6<br><sub>25,27,24,27,23</sub> | 9.6<br><sub>16,12,2,18,2</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 4.0<br><sub>2,4,5,3,1</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.5<br><sub>2,2,3,3,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>2,0,0,4,0</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 0.8 | 0.3 | 1.2 | 16.0 |
| Charles Bassey (GSW) | 99% | 19.2<br><sub>19,24,29,30,16</sub> | 9.1<br><sub>4,8,13,13,12</sub> |  | 7.0<br><sub>6,4,13,13,5</sub> |  | 1.2<br><sub>2,4,3,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.8 | 1.0 | 17.2 |
| Brandon Williams (GSW) | 98% | 16.9<br><sub>17,18,19,16,16</sub> | 10.5<br><sub>11,12,11,4,17</sub> |  | 2.1<br><sub>3,0,3,1,1</sub> |  | 2.4<br><sub>1,2,2,3,2</sub> |  | 0.7<br><sub>1,0,0,0,2</sub> |  | 0.7 | 0.3 | 1.3 | 14.9 |
| Will Richard (GSW) | 88% | 15.1<br><sub>21,13,16,25,11</sub> | 4.7<br><sub>6,12,3,15,0</sub> |  | 1.9<br><sub>3,1,6,2,0</sub> |  | 0.9<br><sub>0,1,0,1,0</sub> |  | 0.5<br><sub>0,4,1,1,0</sub> |  | 0.7 | 0.1 | 0.5 | 7.5 |
| Georges Niang (GSW) | 99% | 15.0<br><sub>14,14,17,15,16</sub> | 6.2<br><sub>2,2,2,11,5</sub> |  | 2.1<br><sub>3,1,1,2,4</sub> |  | 1.2<br><sub>0,3,3,3,2</sub> |  | 0.9<br><sub>0,0,0,1,1</sub> |  | 0.3 | 0.1 | 0.7 | 9.4 |
| Al Horford (GSW) | 99% | 14.9<br><sub>15,22,18,-,13</sub> | 5.0<br><sub>5,9,2,-,0</sub> |  | 3.1<br><sub>0,6,3,-,1</sub> |  | 1.6<br><sub>1,4,1,-,0</sub> |  | 0.7<br><sub>1,3,0,-,0</sub> |  | 0.3 | 0.7 | 0.4 | 9.8 |
| Gary Payton II (GSW) | 98% | 14.7<br><sub>17,24,19,13,13</sub> | 5.9<br><sub>4,18,11,4,4</sub> |  | 2.8<br><sub>4,3,7,3,5</sub> |  | 1.3<br><sub>1,3,5,1,1</sub> |  | 0.4<br><sub>0,2,1,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 10.1 |
| LJ Cryer (GSW) | 52% | 9.2<br><sub>15,-,-,15,-</sub> | 4.6<br><sub>10,-,-,5,-</sub> |  | 0.9<br><sub>4,-,-,2,-</sub> |  | 0.9<br><sub>0,-,-,1,-</sub> |  | 0.6<br><sub>2,-,-,1,-</sub> |  | 0.2 | 0.0 | 0.4 | 6.4 |
| Graham Ike (GSW) | 58% | 7.9<br><sub>6,-,-,18,-</sub> | 3.2<br><sub>1,-,-,4,-</sub> |  | 1.8<br><sub>1,-,-,2,-</sub> |  | 1.1<br><sub>2,-,-,4,-</sub> |  | 0.1<br><sub>0,-,-,0,-</sub> |  | 0.3 | 0.3 | 0.4 | 6.1 |
| Malevy Leons (GSW) | 48% | 7.0<br><sub>7,-,-,14,-</sub> | 2.1<br><sub>6,-,-,2,-</sub> |  | 1.4<br><sub>0,-,-,3,-</sub> |  | 0.5<br><sub>1,-,-,0,-</sub> |  | 0.1<br><sub>1,-,-,0,-</sub> |  | 0.3 | 0.3 | 0.3 | 4.0 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-25/`._
