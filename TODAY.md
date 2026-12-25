# NBA model · Fri 25 Dec 2026 (US date)

Updated **Fri 25 Dec, 10:39 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-25/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| LAL to win | PHI @ LAL | draftkings | 1.96 | 1.42 | 1.57 | 63.7% | 70.3% | 70.3% | +38.0% | +25.1% | 2.0% |
| NYK to win | SAS @ NYK | draftkings | 2.79 | 2.41 | 2.47 | 40.4% | 41.4% | 41.4% | +15.6% | +12.8% | 2.0% |
| OKC to win | OKC @ MIN | draftkings | 2.77 | 2.48 | 2.00 | 50.0% | 40.2% | 40.2% | +11.5% | +38.6% | 1.6% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander PA over 59.5 (60+) | OKC @ MIN | draftkings | 26.00 | 20.20 | 10.40 | 9.6% | 3.6% | 5.0% | +28.8% | +149.9% | 0.3% |
| Shai Gilgeous-Alexander PTS over 54.5 (55+) | OKC @ MIN | draftkings | 31.00 | 24.57 | 12.98 | 7.7% | 3.0% | 4.1% | +26.3% | +138.9% | 0.2% |
| Shai Gilgeous-Alexander PR over 59.5 (60+) | OKC @ MIN | draftkings | 25.00 | 21.60 | 13.01 | 7.7% | 3.7% | 4.6% | +15.8% | +92.1% | 0.2% |
| Shai Gilgeous-Alexander AST over 9.5 (10+) | OKC @ MIN | draftkings | 15.80 | 13.76 | 8.41 | 11.9% | 5.9% | 7.3% | +14.8% | +87.9% | 0.2% |
| Shai Gilgeous-Alexander PR over 54.5 (55+) | OKC @ MIN | draftkings | 14.80 | 12.90 | 7.90 | 12.7% | 6.3% | 7.8% | +14.7% | +87.3% | 0.3% |
| Austin Reaves PA over 54.5 (55+) | PHI @ LAL | draftkings | 20.00 | 17.92 | 11.54 | 8.7% | 4.7% | 5.6% | +11.5% | +73.3% | 0.1% |
| Shai Gilgeous-Alexander AST over 7.5 (8+) | OKC @ MIN | draftkings | 5.57 | 5.14 | 3.48 | 28.7% | 16.8% | 19.5% | +8.5% | +59.8% | 0.5% |
| Austin Reaves PA over 49.5 (50+) | PHI @ LAL | draftkings | 10.50 | 9.77 | 6.75 | 14.8% | 8.9% | 10.2% | +7.5% | +55.6% | 0.2% |
| LaMelo Ball AST over 13.5 (14+) | OKC @ MIN | draftkings | 21.00 | 19.65 | 13.70 | 7.3% | 4.5% | 5.1% | +7.0% | +53.3% | 0.1% |
| Shai Gilgeous-Alexander PR over 49.5 (50+) | OKC @ MIN | draftkings | 7.50 | 7.05 | 4.97 | 20.1% | 12.5% | 14.2% | +6.5% | +51.0% | 0.2% |
| VJ Edgecombe AST over 7.5 (8+) | PHI @ LAL | draftkings | 11.20 | 10.56 | 7.51 | 13.3% | 8.3% | 9.5% | +6.0% | +49.2% | 0.1% |
| Ayo Dosunmu AST over 7.5 (8+) | OKC @ MIN | draftkings | 13.60 | 12.85 | 9.16 | 10.9% | 6.9% | 7.8% | +5.9% | +48.4% | 0.1% |
| Austin Reaves PR over 49.5 (50+) | PHI @ LAL | draftkings | 12.60 | 11.95 | 8.60 | 11.6% | 7.4% | 8.4% | +5.5% | +46.5% | 0.1% |
| Jaden McDaniels REB over 9.5 (10+) | OKC @ MIN | draftkings | 7.30 | 6.93 | 4.99 | 20.0% | 12.8% | 14.4% | +5.4% | +46.3% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander AST over 6.5 (7+) | OKC @ MIN | draftkings | 3.50 | 3.33 | 2.41 | 41.4% | 26.7% | 30.0% | +5.1% | +45.0% | 0.5% |

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| GSW to win | DEN @ GSW | draftkings | 2.60 | Stephen Curry | 43.0% | 51.4% | +24.9% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Adem Bona REB under 5.5 | PHI @ LAL | draftkings | 1.99 | 1.89 | 1.36 | 73.4% | 47.0% | 52.9% | +5.4% | +46.2% | 1.4% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| SAS @ NYK | Sat 26 Dec 04:00 | 110.9–107.1 | SAS 61% | 1.65 / 2.54 | NYK +4.5 | 217.5 | NYK +5.5 covers 54%; o212.5 61% |
| MIA @ BOS | Sat 26 Dec 06:30 | 112.1–118.7 | MIA 32% | 3.17 / 1.46 | BOS -6.5 | 230.5 | BOS -6.5 covers 51%; o226.5 59% |
| PHI @ LAL | Sat 26 Dec 09:00 | 108.1–113.1 | PHI 36% | 2.76 / 1.57 | LAL -5.5 | 220.5 | LAL +1.5 covers 67%; o219.5 53% |
| OKC @ MIN | Sat 26 Dec 12:00 | 113.7–113.2 | OKC 52% | 1.94 / 2.07 | MIN +1.5 | 226.5 | MIN -5.5 covers 34%; o223.5 57% |
| DEN @ GSW | Sat 26 Dec 14:30 | 117.1–114.8 | DEN 57% | 1.76 / 2.32 | GSW +2.5 | 231.5 | GSW +4.5 covers 55%; o234.5 44% |

### SAS @ NYK
Out: Mohamed Diawara (NYK), Miles McBride (NYK), Landry Shamet (NYK), De'Aaron Fox (SAS), Keldon Johnson (SAS)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.9–107.1 | SAS 61% | 1.65 / 2.54 | NYK +4.5 | 217.5 | NYK +5.5 covers 54%; o212.5 61% |
| Expected (weighted by chance each plays) | 110.8–107.4 | SAS 60% | 1.68 / 2.47 | NYK +3.5 | 218.5 | NYK +5.5 covers 55%; o212.5 62% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Maliq Brown (SAS) | Day-To-Day | 70% | 6.4 | 0.3 | 1.4 | 0.6 | 0.0 | 0.1 | 0.1 | 0.3 | 2.3 | small |
| Jordan Clarkson (NYK) | Questionable | 55% | 10.3 | 4.5 | 1.4 | 0.7 | 0.3 | 0.3 | 0.1 | 0.5 | 6.5 | small |

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Victor Wembanyama | 99% | 32.7<br><sub>31,27,34,35,-</sub> | 26.3<br><sub>39,26,28,27,-</sub> | 30.5 · –<br><sub>o 44% · u 56%</sub> | 12.0<br><sub>12,16,13,12,-</sub> | 11.5<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>1,3,3,1,-</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>2,2,3,0,-</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.1 | 3.1 | 2.4 | 41.2 |
| Stephon Castle | 99% | 31.8<br><sub>36,28,36,32,31</sub> | 16.5<br><sub>23,21,15,16,25</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>6,2,4,4,3</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 6.7<br><sub>14,8,10,9,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>3,0,2,2,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.4 | 2.8 | 27.9 |
| Devin Vassell | 99% | 30.9<br><sub>36,27,35,31,-</sub> | 12.1<br><sub>16,13,8,21,-</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>2,2,3,6,-</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>0,3,2,5,-</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>2,2,0,3,-</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.4 | 0.9 | 18.4 |
| Julian Champagnie | 99% | 29.6<br><sub>32,31,31,33,35</sub> | 10.0<br><sub>6,6,14,24,8</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>4,7,5,9,7</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>2,2,0,1,4</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>1,2,4,4,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.7 | 0.5 | 0.8 | 16.6 |
| Dylan Harper | 99% | 29.6<br><sub>-,32,32,34,32</sub> | 16.0<br><sub>-,17,25,13,30</sub> | 18.5 · –<br><sub>o 44% · u 56%</sub> | 4.4<br><sub>-,4,3,7,5</sub> | 5.5<br><sub>o 40% · u 60%</sub> | 4.4<br><sub>-,7,4,7,7</sub> | 5.5<br><sub>o 39% · u 61%</sub> | 1.1<br><sub>-,1,1,0,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.2 | 1.9 | 24.7 |
| Tobias Harris | 98% | 24.0<br><sub>22,-,23,-,26</sub> | 11.2<br><sub>11,-,10,-,16</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>6,-,12,-,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>2,-,1,-,2</sub> |  | 1.0<br><sub>1,-,0,-,3</sub> |  | 0.9 | 0.5 | 1.0 | 17.7 |
| Carter Bryant | 99% | 21.9<br><sub>26,28,20,30,27</sub> | 6.2<br><sub>5,10,3,5,19</sub> |  | 3.6<br><sub>3,2,0,7,8</sub> |  | 1.1<br><sub>3,0,2,2,1</sub> |  | 0.9<br><sub>1,2,1,1,4</sub> |  | 0.6 | 0.5 | 0.7 | 10.9 |
| Luke Kornet | 99% | 13.8<br><sub>-,-,12,13,22</sub> | 3.3<br><sub>-,-,4,0,6</sub> |  | 3.4<br><sub>-,-,4,3,5</sub> |  | 1.0<br><sub>-,-,0,0,3</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.3 | 0.5 | 0.5 | 7.8 |
| Jordan McLaughlin | 91% | 12.4<br><sub>15,17,12,8,14</sub> | 3.1<br><sub>5,4,0,0,4</sub> |  | 1.7<br><sub>1,6,2,3,1</sub> |  | 1.5<br><sub>4,2,0,1,1</sub> |  | 0.2<br><sub>1,0,0,0,1</sub> |  | 0.7 | 0.1 | 0.6 | 6.3 |
| Harrison Barnes | 84% | 11.0<br><sub>13,14,-,20,6</sub> | 3.4<br><sub>4,0,-,3,0</sub> |  | 1.3<br><sub>2,0,-,1,0</sub> |  | 0.6<br><sub>1,0,-,1,0</sub> |  | 0.4<br><sub>1,0,-,1,0</sub> |  | 0.2 | 0.1 | 0.3 | 5.3 |
| Tarris Reed Jr. | 88% | 8.7<br><sub>18,20,2,1,21</sub> | 2.2<br><sub>8,6,0,0,6</sub> |  | 2.8<br><sub>4,8,0,1,9</sub> |  | 0.3<br><sub>0,0,0,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.3 | 0.5 | 5.4 |
| Ja'Kobi Gillespie | 88% | 8.5<br><sub>11,11,3,4,15</sub> | 2.6<br><sub>0,3,0,0,2</sub> |  | 0.6<br><sub>1,0,0,0,1</sub> |  | 0.7<br><sub>2,0,0,0,1</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.3 | 0.1 | 0.2 | 3.9 |
| David Jones Garcia | 63% | 6.8<br><sub>-,2,-,1,10</sub> | 2.7<br><sub>-,0,-,0,2</sub> |  | 1.4<br><sub>-,1,-,0,4</sub> |  | 1.0<br><sub>-,0,-,0,3</sub> |  | 0.1<br><sub>-,0,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 5.0 |

</details>

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 99% | 38.0<br><sub>37,36,39,37,-</sub> | 26.1<br><sub>24,17,25,28,-</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>3,3,1,1,-</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 6.5<br><sub>6,3,12,4,-</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>2,1,1,2,-</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.2 | 2.6 | 35.8 |
| Mikal Bridges | 99% | 35.8<br><sub>38,41,32,35,36</sub> | 14.2<br><sub>16,30,5,18,14</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>7,3,1,5,6</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 3.6<br><sub>4,3,3,4,5</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>4,6,1,4,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.5 | 1.2 | 21.8 |
| OG Anunoby | 99% | 35.6<br><sub>26,31,34,33,34</sub> | 16.3<br><sub>21,17,20,10,15</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>8,5,10,2,5</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>1,3,2,2,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.2<br><sub>7,4,2,1,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.4 | 0.7 | 1.5 | 24.1 |
| Karl-Anthony Towns | 99% | 35.4<br><sub>31,28,36,33,36</sub> | 21.8<br><sub>15,17,16,23,22</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 13.3<br><sub>15,13,11,15,19</sub> | 12.5<br><sub>o 53% · u 47%</sub> | 4.2<br><sub>1,2,4,4,6</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>0,0,1,2,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.7 | 2.8 | 39.3 |
| Josh Hart | 99% | 34.7<br><sub>32,27,35,32,35</sub> | 10.2<br><sub>2,4,18,5,9</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 7.4<br><sub>5,7,4,7,8</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 4.8<br><sub>1,9,2,8,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.5<br><sub>0,0,5,1,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.2 | 0.3 | 1.7 | 22.4 |
| Jose Alvarado | 88% | 18.2<br><sub>6,-,1,17,29</sub> | 6.4<br><sub>0,-,0,8,10</sub> |  | 2.1<br><sub>0,-,0,1,3</sub> |  | 2.5<br><sub>0,-,0,1,5</sub> |  | 0.9<br><sub>0,-,0,2,2</sub> |  | 0.8 | 0.2 | 0.9 | 11.0 |
| Tyler Kolek | 84% | 17.0<br><sub>17,12,9,17,20</sub> | 5.9<br><sub>11,3,2,6,13</sub> |  | 2.1<br><sub>1,2,0,2,1</sub> |  | 3.8<br><sub>4,4,3,4,2</sub> |  | 0.7<br><sub>1,0,0,2,3</sub> |  | 0.5 | 0.1 | 0.9 | 11.8 |
| Dalton Knecht | 67% | 12.6<br><sub>-,4,12,17,17</sub> | 4.3<br><sub>-,0,7,3,3</sub> |  | 2.0<br><sub>-,0,1,3,3</sub> |  | 0.6<br><sub>-,1,0,0,0</sub> |  | 0.6<br><sub>-,0,1,1,1</sub> |  | 0.2 | 0.2 | 0.4 | 6.9 |
| James Wiseman | 88% | 12.0<br><sub>6,17,12,15,12</sub> | 4.1<br><sub>1,6,4,4,2</sub> |  | 3.8<br><sub>3,6,6,8,2</sub> |  | 0.5<br><sub>0,2,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.5 | 0.7 | 8.4 |
| Andre Drummond | 52% | 11.8<br><sub>12,-,-,-,-</sub> | 3.6<br><sub>2,-,-,-,-</sub> |  | 4.9<br><sub>5,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.5 | 0.6 | 9.1 |
| Pacome Dadiet | 64% | 11.1<br><sub>-,2,-,4,14</sub> | 4.1<br><sub>-,0,-,0,12</sub> |  | 1.5<br><sub>-,0,-,0,0</sub> |  | 0.7<br><sub>-,0,-,0,1</sub> |  | 0.5<br><sub>-,0,-,0,3</sub> |  | 0.3 | 0.1 | 0.3 | 6.2 |
| Jaden Akins | 48% | 7.2<br><sub>-,-,-,-,6</sub> | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 1.0 |
| Tyler Nickel | 67% | 6.1<br><sub>-,-,1,-,-</sub> | 2.6<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.1 | 0.1 | 0.2 | 3.2 |

</details>


### MIA @ BOS
<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bam Adebayo | 99% | 36.5<br><sub>35,38,36,34,36</sub> | 20.2<br><sub>30,30,18,30,24</sub> | 17.5 · –<br><sub>o 53% · u 47%</sub> | 9.0<br><sub>7,5,10,15,8</sub> | 9.5<br><sub>o 44% · u 56%</sub> | 3.3<br><sub>1,1,4,2,0</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>2,2,2,2,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.7 | 1.7 | 32.5 |
| Davion Mitchell | 88% | 35.6<br><sub>35,37,-,32,33</sub> | 13.8<br><sub>10,16,-,9,14</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>4,6,-,4,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 8.0<br><sub>14,10,-,9,9</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>2,1,-,0,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.3 | 2.6 | 24.8 |
| Giannis Antetokounmpo | 93% | 34.2<br><sub>33,34,32,33,29</sub> | 25.4<br><sub>28,12,30,33,24</sub> | 26.5 · –<br><sub>o 48% · u 52%</sub> | 12.6<br><sub>13,20,14,10,9</sub> | 12.5<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>10,3,6,6,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 0.5<br><sub>0,0,0,1,1</sub> | 0.5<br><sub>o 42% · u 58%</sub> | 0.9 | 1.1 | 3.3 | 43.0 |
| Pelle Larsson | 98% | 29.1<br><sub>28,30,26,30,33</sub> | 10.9<br><sub>7,8,18,8,20</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>2,4,3,4,10</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>3,5,3,0,2</sub> |  | 1.1<br><sub>0,2,1,1,2</sub> |  | 0.8 | 0.2 | 1.8 | 17.2 |
| Klay Thompson | 98% | 26.7<br><sub>28,22,27,27,30</sub> | 13.1<br><sub>14,11,14,11,18</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>3,2,4,2,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.8<br><sub>3,2,1,1,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>4,3,4,3,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.6 | 0.5 | 0.9 | 17.1 |
| Andrew Wiggins | 67% | 19.2<br><sub>18,16,-,-,18</sub> | 7.0<br><sub>6,3,-,-,5</sub> |  | 2.5<br><sub>3,2,-,-,1</sub> |  | 1.1<br><sub>0,0,-,-,3</sub> |  | 0.9<br><sub>0,1,-,-,1</sub> |  | 0.5 | 0.4 | 0.8 | 10.7 |
| Ryan Conwell | 99% | 17.9<br><sub>20,27,20,24,15</sub> | 6.6<br><sub>9,14,9,3,3</sub> |  | 1.5<br><sub>0,0,2,0,1</sub> |  | 1.1<br><sub>2,1,3,0,4</sub> |  | 1.0<br><sub>2,4,3,1,1</sub> |  | 0.5 | 0.1 | 0.8 | 9.2 |
| Nikola Jovic | 91% | 16.3<br><sub>16,9,23,25,22</sub> | 5.8<br><sub>15,6,5,15,10</sub> |  | 2.8<br><sub>2,0,5,4,2</sub> |  | 1.9<br><sub>0,1,4,5,4</sub> |  | 0.7<br><sub>4,2,1,3,2</sub> |  | 0.4 | 0.2 | 0.8 | 10.5 |
| Bobby Portis | 99% | 15.3<br><sub>15,16,14,19,19</sub> | 6.4<br><sub>3,6,2,6,8</sub> |  | 4.0<br><sub>4,4,2,9,4</sub> |  | 0.8<br><sub>0,1,2,1,1</sub> |  | 0.9<br><sub>1,2,0,1,2</sub> |  | 0.4 | 0.2 | 0.5 | 11.2 |
| Tim Hardaway Jr. | 48% | 9.7<br><sub>-,-,19,16,-</sub> | 4.0<br><sub>-,-,14,4,-</sub> |  | 1.1<br><sub>-,-,5,2,-</sub> |  | 0.4<br><sub>-,-,1,1,-</sub> |  | 0.5<br><sub>-,-,2,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.5 |
| Dru Smith | 52% | 8.7<br><sub>13,10,26,-,-</sub> | 2.3<br><sub>3,0,4,-,-</sub> |  | 1.3<br><sub>2,1,2,-,-</sub> |  | 1.1<br><sub>0,4,4,-,-</sub> |  | 0.1<br><sub>1,0,0,-,-</sub> |  | 0.6 | 0.1 | 0.4 | 4.7 |
| Myron Gardner | 64% | 8.5<br><sub>-,-,13,-,5</sub> | 2.8<br><sub>-,-,3,-,2</sub> |  | 1.9<br><sub>-,-,2,-,2</sub> |  | 0.5<br><sub>-,-,1,-,0</sub> |  | 0.2<br><sub>-,-,1,-,0</sub> |  | 0.2 | 0.2 | 0.4 | 5.2 |
| Simone Fontecchio | 38% | 7.3<br><sub>-,-,2,-,-</sub> | 3.3<br><sub>-,-,0,-,-</sub> |  | 1.3<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.0 |
| Keshad Johnson | 52% | 6.0<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.3 |
| Nick Richards | 38% | 5.5<br><sub>-,-,1,-,-</sub> | 2.2<br><sub>-,-,0,-,-</sub> |  | 1.7<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 4.2 |
| Vladislav Goldin | 38% | 5.3<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.4 | 0.4 | 3.5 |
| Tre Donaldson | 43% | 5.3<br><sub>-,-,2,-,-</sub> | 2.5<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.1 | 0.1 | 0.5 | 3.1 |

</details>

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 35.4<br><sub>38,-,40,30,36</sub> | 28.4<br><sub>36,-,36,35,35</sub> | 28.5 · –<br><sub>o 49% · u 51%</sub> | 9.2<br><sub>6,-,7,6,9</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 6.9<br><sub>11,-,6,11,4</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 3.3<br><sub>5,-,4,7,4</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.5 | 3.2 | 44.6 |
| Derrick White | 98% | 30.8<br><sub>36,31,-,27,36</sub> | 15.1<br><sub>22,23,-,11,16</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>0,4,-,6,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>4,9,-,5,7</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>3,3,-,3,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.8 | 1.3 | 24.0 |
| Paul George | 84% | 29.6<br><sub>-,25,-,22,32</sub> | 18.1<br><sub>-,10,-,23,30</sub> | 19.5 · –<br><sub>o 46% · u 54%</sub> | 4.9<br><sub>-,3,-,1,4</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 3.6<br><sub>-,6,-,1,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>-,2,-,5,6</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.4 | 0.3 | 2.2 | 26.7 |
| Payton Pritchard | 88% | 28.0<br><sub>-,-,-,31,31</sub> | 14.2<br><sub>-,-,-,16,12</sub> | 15.5 · –<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>-,-,-,2,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 4.4<br><sub>-,-,-,6,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>-,-,-,2,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.7 | 0.1 | 1.2 | 21.5 |
| Neemias Queta | 99% | 21.8<br><sub>-,27,28,12,-</sub> | 10.1<br><sub>-,17,18,2,-</sub> | 10.5 · –<br><sub>o 45% · u 55%</sub> | 7.4<br><sub>-,7,11,5,-</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>-,4,6,3,-</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.2<br><sub>-,1,0,0,-</sub> |  | 0.5 | 0.9 | 1.3 | 19.5 |
| Sam Hauser | 99% | 18.1<br><sub>30,22,34,24,13</sub> | 7.3<br><sub>16,14,13,14,3</sub> |  | 2.7<br><sub>3,1,4,3,0</sub> |  | 1.2<br><sub>3,4,1,1,4</sub> |  | 1.2<br><sub>4,4,3,3,1</sub> |  | 0.4 | 0.2 | 0.4 | 11.2 |
| Mitchell Robinson | 99% | 18.1<br><sub>28,-,20,18,26</sub> | 5.6<br><sub>7,-,9,4,12</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 6.9<br><sub>7,-,5,7,11</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 0.8<br><sub>0,-,2,0,4</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.6 | 1.2 | 0.8 | 13.2 |
| Baylor Scheierman | 84% | 17.9<br><sub>30,26,30,-,18</sub> | 7.0<br><sub>12,25,14,-,2</sub> | 5.5 · –<br><sub>o 55% · u 45%</sub> | 4.2<br><sub>5,14,7,-,9</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>3,5,2,-,1</sub> |  | 1.0<br><sub>4,5,2,-,0</sub> |  | 0.7 | 0.1 | 0.7 | 12.9 |
| Jordan Walsh | 93% | 12.9<br><sub>13,18,25,17,19</sub> | 4.5<br><sub>5,11,12,8,2</sub> |  | 2.5<br><sub>3,5,4,1,4</sub> |  | 0.6<br><sub>1,0,0,1,1</sub> |  | 0.5<br><sub>1,3,2,2,0</sub> |  | 0.5 | 0.2 | 0.4 | 7.6 |
| Luka Garza | 71% | 12.4<br><sub>17,21,-,18,20</sub> | 5.7<br><sub>2,20,-,10,6</sub> |  | 2.8<br><sub>3,1,-,5,3</sub> |  | 1.0<br><sub>1,3,-,5,0</sub> |  | 0.6<br><sub>0,3,-,2,2</sub> |  | 0.3 | 0.3 | 0.5 | 9.5 |
| Hugo Gonzalez | 91% | 11.7<br><sub>17,28,11,29,9</sub> | 3.8<br><sub>3,6,0,15,0</sub> |  | 2.6<br><sub>6,8,2,3,5</sub> |  | 0.7<br><sub>0,2,0,2,0</sub> |  | 0.4<br><sub>0,0,0,2,0</sub> |  | 0.4 | 0.3 | 0.5 | 7.0 |
| Mike Conley | 52% | 8.1<br><sub>15,10,28,-,-</sub> | 3.2<br><sub>6,0,12,-,-</sub> |  | 0.9<br><sub>1,1,4,-,-</sub> |  | 1.7<br><sub>5,5,8,-,-</sub> |  | 0.3<br><sub>2,0,0,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 5.8 |
| Devin Carter | 63% | 6.9<br><sub>-,4,6,-,-</sub> | 3.2<br><sub>-,0,0,-,-</sub> |  | 1.4<br><sub>-,2,2,-,-</sub> |  | 1.1<br><sub>-,3,0,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.7 |
| Ron Harper Jr. | 63% | 6.9<br><sub>13,20,17,12,-</sub> | 2.8<br><sub>6,6,5,6,-</sub> |  | 0.9<br><sub>1,2,1,1,-</sub> |  | 0.4<br><sub>0,1,2,0,-</sub> |  | 0.3<br><sub>2,2,1,2,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.1 |
| Chris Cenac Jr. | 26% | 5.8<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.4 | 4.0 |
| Dillon Mitchell | 48% | 5.7<br><sub>-,6,-,-,-</sub> | 2.2<br><sub>-,2,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 2.9 |

</details>


### PHI @ LAL
Out: Luka Doncic (LAL), Joel Embiid (PHI), Ariel Hukporti (PHI)

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 98% | 34.6<br><sub>33,34,31,33,36</sub> | 22.4<br><sub>19,29,15,31,18</sub> | 25.5 · –<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>4,1,3,2,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 5.4<br><sub>4,2,2,4,3</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>0,0,1,5,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.5 | 2.3 | 30.9 |
| VJ Edgecombe | 99% | 33.7<br><sub>30,38,34,40,37</sub> | 13.7<br><sub>7,9,5,16,9</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>3,5,3,5,7</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>3,6,4,4,5</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.5<br><sub>1,0,1,3,0</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.6 | 0.4 | 1.7 | 23.7 |
| LeBron James | 92% | 32.5<br><sub>32,33,29,38,34</sub> | 17.6<br><sub>12,16,14,21,21</sub> | 19.5 · –<br><sub>o 46% · u 54%</sub> | 6.0<br><sub>8,4,1,7,5</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 5.9<br><sub>4,5,6,6,9</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>1,3,2,3,5</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.4 | 2.8 | 29.5 |
| Jaylen Brown | 99% | 31.1<br><sub>-,-,-,25,32</sub> | 20.5<br><sub>-,-,-,6,25</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>-,-,-,3,3</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>-,-,-,2,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>-,-,-,0,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.4 | 2.8 | 29.5 |
| Dean Wade | 88% | 22.0<br><sub>-,-,-,23,21</sub> | 4.2<br><sub>-,-,-,3,6</sub> | 3.5 · –<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>-,-,-,5,1</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>-,-,-,4,1</sub> |  | 0.6<br><sub>-,-,-,1,2</sub> |  | 0.8 | 0.3 | 0.5 | 9.0 |
| Kentavious Caldwell-Pope | 99% | 20.8<br><sub>25,30,25,16,22</sub> | 5.1<br><sub>3,11,6,0,3</sub> |  | 2.0<br><sub>1,2,2,1,3</sub> |  | 1.4<br><sub>1,2,1,2,1</sub> |  | 0.6<br><sub>1,3,0,0,1</sub> |  | 0.8 | 0.2 | 0.7 | 8.4 |
| Anfernee Simons | 99% | 17.6<br><sub>28,24,20,12,14</sub> | 7.7<br><sub>6,9,8,2,5</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 1.5<br><sub>3,2,1,1,0</sub> |  | 1.2<br><sub>1,0,1,0,0</sub> |  | 1.2<br><sub>0,3,2,0,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.4 | 0.1 | 0.7 | 10.3 |
| Dominick Barlow | 88% | 16.0<br><sub>23,14,14,18,14</sub> | 5.6<br><sub>12,6,6,2,4</sub> |  | 3.5<br><sub>5,2,2,4,2</sub> |  | 0.6<br><sub>2,1,0,0,0</sub> |  | 0.1<br><sub>0,0,1,0,0</sub> |  | 0.6 | 0.6 | 0.6 | 9.7 |
| Adem Bona | 92% | 15.0<br><sub>13,8,14,4,25</sub> | 3.9<br><sub>6,2,2,0,4</sub> | 5.5 · –<br><sub>o 44% · u 56%</sub> | 4.1<br><sub>3,6,3,0,3</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 0.6<br><sub>1,0,1,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.7 | 0.8 | 8.5 |
| Jabari Walker | 98% | 8.9<br><sub>9,7,9,-,6</sub> | 3.3<br><sub>0,0,3,-,1</sub> |  | 2.4<br><sub>2,3,1,-,1</sub> |  | 0.4<br><sub>0,1,0,-,0</sub> |  | 0.2<br><sub>0,0,1,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 6.1 |
| Justin Edwards | 52% | 7.1<br><sub>5,9,12,-,-</sub> | 2.9<br><sub>2,0,6,-,-</sub> |  | 0.9<br><sub>1,0,0,-,-</sub> |  | 0.4<br><sub>0,1,1,-,-</sub> |  | 0.2<br><sub>0,0,2,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Rayan Rupert | 52% | 6.8<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.5 |
| Labaron Philon Jr. | 58% | 6.6<br><sub>9,3,14,-,-</sub> | 3.1<br><sub>10,2,7,-,-</sub> |  | 0.7<br><sub>1,0,0,-,-</sub> |  | 0.8<br><sub>0,0,2,-,-</sub> |  | 0.2<br><sub>0,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.7 |
| Tacko Fall | 63% | 5.9<br><sub>7,5,2,-,-</sub> | 2.0<br><sub>2,2,0,-,-</sub> |  | 1.7<br><sub>3,2,0,-,-</sub> |  | 0.2<br><sub>0,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.1 | 0.6 | 0.4 | 3.9 |
| Caleb Love | 63% | 5.8<br><sub>-,-,9,-,-</sub> | 2.4<br><sub>-,-,3,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.5 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves | 99% | 37.4<br><sub>36,39,38,36,37</sub> | 29.9<br><sub>31,35,35,27,16</sub> | 28.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>3,10,7,4,2</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 6.9<br><sub>10,4,8,8,6</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>1,5,6,4,0</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.5 | 3.6 | 41.6 |
| Walker Kessler | 99% | 33.4<br><sub>34,34,30,35,34</sub> | 13.3<br><sub>10,7,12,12,17</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 12.9<br><sub>10,12,8,13,20</sub> | 11.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>2,4,3,0,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.3 | 1.9 | 28.8 |
| Quentin Grimes | 99% | 30.8<br><sub>40,32,31,37,20</sub> | 15.1<br><sub>19,14,9,25,3</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>8,4,2,3,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>5,1,3,7,0</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>5,3,3,2,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.7 | 0.3 | 2.0 | 22.4 |
| Jake LaRavia | 99% | 30.3<br><sub>29,28,34,37,33</sub> | 9.8<br><sub>15,6,11,13,9</sub> | 7.5 · –<br><sub>o 55% · u 45%</sub> | 4.8<br><sub>8,4,2,2,5</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>3,4,3,1,1</sub> |  | 1.1<br><sub>2,0,2,2,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.4 | 0.6 | 1.3 | 17.1 |
| Matisse Thybulle | 99% | 23.1<br><sub>27,25,6,-,23</sub> | 7.0<br><sub>9,0,0,-,3</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>2,4,0,-,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.3<br><sub>0,2,0,-,3</sub> |  | 1.1<br><sub>1,0,0,-,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 2.2 | 0.7 | 0.9 | 11.1 |
| Ziaire Williams | 99% | 22.6<br><sub>17,13,20,32,23</sub> | 8.8<br><sub>4,3,3,14,5</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>3,3,1,6,3</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.5<br><sub>3,0,0,3,1</sub> |  | 1.3<br><sub>0,1,1,3,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.3 | 1.0 | 13.1 |
| Collin Sexton | 99% | 18.7<br><sub>18,11,17,23,12</sub> | 12.2<br><sub>9,6,8,14,10</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>1,1,3,2,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 2.7<br><sub>4,1,2,4,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>3,0,1,0,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.7 | 0.2 | 1.7 | 17.1 |
| Sandro Mamukelashvili | 99% | 17.0<br><sub>22,17,9,19,11</sub> | 7.8<br><sub>9,4,0,6,5</sub> |  | 3.5<br><sub>3,0,2,6,2</sub> |  | 1.4<br><sub>1,3,1,2,0</sub> |  | 0.9<br><sub>0,0,0,0,1</sub> |  | 0.5 | 0.4 | 0.7 | 12.7 |
| Jarred Vanderbilt | 67% | 11.7<br><sub>4,-,-,11,11</sub> | 2.5<br><sub>2,-,-,0,2</sub> |  | 3.4<br><sub>3,-,-,5,4</sub> |  | 1.0<br><sub>0,-,-,1,1</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.7 | 0.2 | 0.5 | 6.9 |
| Adou Thiero | 80% | 10.2<br><sub>11,8,19,-,-</sub> | 3.2<br><sub>3,4,11,-,-</sub> |  | 1.9<br><sub>1,1,1,-,-</sub> |  | 0.8<br><sub>1,0,1,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.4 | 0.5 | 0.6 | 5.9 |
| Carson Cooper | 35% | 9.8<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 2.9<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.6 | 7.5 |
| Cameron Carr | 38% | 8.9<br><sub>-,-,-,8,-</sub> | 4.0<br><sub>-,-,-,3,-</sub> |  | 1.2<br><sub>-,-,-,2,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.8 |
| AK Okereke | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Arthur Kaluma | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Kevon Looney | 8% | 7.6<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.0 |
| Jaden Hardy | 8% | 6.4<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.5 | 4.5 |
| Chris Manon | 52% | 5.8<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.2 | 3.2 |
| Bronny James | 30% | 5.4<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 2.3 |

</details>


### OKC @ MIN
Out: Joan Beringer (MIN), Anthony Edwards (MIN), Bones Hyland (MIN), Terrence Shannon Jr. (MIN), Chet Holmgren (OKC), Ajay Mitchell (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Jaylin Williams (OKC)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 113.7–113.2 | OKC 52% | 1.94 / 2.07 | MIN +1.5 | 226.5 | MIN -5.5 covers 34%; o223.5 57% |
| Expected (weighted by chance each plays) | 113.5–113.5 | OKC 50% | 2.00 / 2.00 | MIN +0.5 | 227.5 | MIN -5.5 covers 36%; o223.5 58% |
| if Donte DiVincenzo plays | 113.7–113.2 | OKC 52% | 1.94 / 2.07 | MIN +1.5 | 226.5 | MIN -5.5 covers 34%; o223.5 57% |
| if Jonathan Kuminga plays | 113.5–114.0 | OKC 49% | 2.05 / 1.95 | MIN +0.5 | 227.5 | MIN -5.5 covers 36%; o223.5 59% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donte DiVincenzo (MIN) | Questionable | 55% | 21.7 | 9.4 | 2.7 | 2.6 | 1.7 | 0.8 | 0.3 | 1.2 | 14.6 | full tables below |
| Jonathan Kuminga (MIN) | Questionable | 55% | 34.7 | 16.4 | 6.3 | 2.8 | 1.6 | 0.8 | 0.6 | 2.3 | 25.5 | full tables below |

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 36.5<br><sub>36,30,35,38,36</sub> | 34.5<br><sub>32,27,20,34,31</sub> | 32.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>1,5,2,6,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 6.2<br><sub>4,5,4,6,4</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 1.8<br><sub>0,2,2,0,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.4 | 0.9 | 2.7 | 45.0 |
| Jared McCain | 99% | 31.5<br><sub>30,29,31,30,31</sub> | 16.8<br><sub>17,16,23,25,15</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>2,1,1,2,4</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.9<br><sub>3,1,5,1,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>4,2,4,5,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.8 | 0.2 | 1.4 | 21.8 |
| Isaiah Hartenstein | 80% | 30.1<br><sub>-,-,30,30,34</sub> | 9.9<br><sub>-,-,11,10,19</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 10.6<br><sub>-,-,5,16,12</sub> | 11.5<br><sub>o 44% · u 56%</sub> | 3.9<br><sub>-,-,4,3,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 0.1<br><sub>-,-,1,0,2</sub> |  | 1.1 | 0.9 | 2.0 | 24.5 |
| Aday Mara | 88% | 27.6<br><sub>33,31,26,25,30</sub> | 12.3<br><sub>17,21,6,12,16</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 8.3<br><sub>12,8,4,7,7</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>4,2,1,2,6</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.9 | 1.9 | 23.1 |
| Kenrich Williams | 99% | 27.1<br><sub>25,29,30,28,26</sub> | 10.5<br><sub>6,6,12,14,14</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>6,3,4,2,2</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>2,3,3,2,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.4<br><sub>1,0,1,2,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.3 | 0.9 | 17.0 |
| Bennett Stirtz | 99% | 25.9<br><sub>24,24,26,29,25</sub> | 9.5<br><sub>11,6,7,13,5</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 2.5<br><sub>3,3,3,2,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.0<br><sub>1,4,0,5,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>3,2,1,3,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.2 | 0.8 | 14.1 |
| Alex Caruso | 52% | 20.5<br><sub>30,8,-,-,-</sub> | 8.0<br><sub>11,4,-,-,-</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>7,3,-,-,-</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>4,1,-,-,-</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.0<br><sub>1,0,-,-,-</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.2 | 0.5 | 1.0 | 13.2 |
| Nique Clifford | 91% | 17.8<br><sub>3,23,8,24,20</sub> | 5.8<br><sub>0,11,0,9,12</sub> |  | 2.8<br><sub>0,7,2,3,1</sub> |  | 1.1<br><sub>0,1,0,0,2</sub> |  | 0.5<br><sub>0,1,0,1,2</sub> |  | 0.6 | 0.2 | 0.8 | 9.7 |
| Nikola Topic | 91% | 16.0<br><sub>9,14,22,18,17</sub> | 5.7<br><sub>4,6,15,3,5</sub> |  | 2.0<br><sub>1,3,2,2,2</sub> |  | 2.5<br><sub>0,2,1,3,3</sub> |  | 0.4<br><sub>0,0,1,0,1</sub> |  | 0.6 | 0.1 | 1.5 | 10.1 |
| Josh Dix | 72% | 14.9<br><sub>-,3,-,14,16</sub> | 3.1<br><sub>-,0,-,0,0</sub> |  | 1.9<br><sub>-,0,-,1,5</sub> |  | 0.9<br><sub>-,0,-,0,2</sub> |  | 0.3<br><sub>-,0,-,0,0</sub> |  | 0.4 | 0.2 | 0.5 | 5.9 |
| Micah Peavy | 98% | 13.5<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.4 | 6.9 |
| Brooks Barnhizer | 76% | 7.3<br><sub>-,3,1,6,4</sub> | 2.2<br><sub>-,0,0,0,0</sub> |  | 1.7<br><sub>-,1,0,3,1</sub> |  | 0.5<br><sub>-,0,0,1,0</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.4 |

</details>

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels | 91% | 38.2<br><sub>30,39,39,39,32</sub> | 22.1<br><sub>11,21,15,24,13</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 7.3<br><sub>4,13,5,8,4</sub> | 5.5<br><sub>o 58% · u 42%</sub> | 4.4<br><sub>4,7,4,4,0</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.1<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.4 | 1.0 | 3.3 | 33.8 |
| Ayo Dosunmu | 99% | 37.2<br><sub>36,36,42,39,24</sub> | 21.9<br><sub>23,18,28,16,7</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>2,4,10,4,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.7<br><sub>8,2,3,4,1</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>4,2,1,2,1</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.2 | 0.4 | 2.9 | 31.2 |
| LaMelo Ball | 99% | 35.9<br><sub>-,30,39,32,35</sub> | 24.4<br><sub>-,29,22,28,39</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>-,4,5,3,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 8.6<br><sub>-,7,17,8,7</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>-,7,5,2,6</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.4 | 0.3 | 4.1 | 38.4 |
| Rudy Gobert | 93% | 34.9<br><sub>35,36,18,40,36</sub> | 12.2<br><sub>12,9,5,13,13</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 12.2<br><sub>9,12,5,10,14</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>6,2,3,1,6</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.3 | 1.6 | 27.1 |
| Trey Lyles | 99% | 29.7<br><sub>29,18,26,17,22</sub> | 12.1<br><sub>2,11,21,2,7</sub> |  | 7.1<br><sub>6,4,7,4,5</sub> |  | 1.9<br><sub>0,0,2,4,1</sub> |  | 1.9<br><sub>0,2,4,0,1</sub> |  | 0.7 | 0.5 | 1.2 | 21.0 |
| Jaylen Clark | 88% | 23.2<br><sub>-,-,17,11,17</sub> | 7.9<br><sub>-,-,5,5,4</sub> |  | 3.1<br><sub>-,-,0,4,0</sub> |  | 1.4<br><sub>-,-,3,0,1</sub> |  | 1.1<br><sub>-,-,1,0,0</sub> |  | 1.1 | 0.2 | 0.8 | 12.4 |
| Zyon Pullin | 91% | 22.1<br><sub>25,15,18,3,19</sub> | 8.6<br><sub>25,4,2,0,7</sub> |  | 2.5<br><sub>1,1,2,0,1</sub> |  | 3.3<br><sub>4,3,2,1,4</sub> |  | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.7 | 0.3 | 1.0 | 14.4 |
| Johni Broome | 72% | 11.8<br><sub>13,4,5,3,2</sub> | 4.0<br><sub>5,0,2,0,0</sub> |  | 3.1<br><sub>3,0,3,1,1</sub> |  | 0.7<br><sub>0,0,0,0,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.3 | 0.7 | 7.8 |
| Cody Williams | 38% | 11.6<br><sub>2,-,-,-,-</sub> | 1.1<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 2.9 |
| Isaiah Evans | 35% | 9.8<br><sub>2,-,-,-,-</sub> | 9.6<br><sub>0,-,-,-,-</sub> |  | 2.0<br><sub>0,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 12.2 |
| Rocco Zikarsky | 23% | 8.4<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.8 | 0.4 | 5.6 |

</details>

<details><summary>if Donte DiVincenzo plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels (MIN) | 91% | 38.3<br><sub>30,39,39,39,32</sub> | 21.2<br><sub>11,21,15,24,13</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 7.3<br><sub>4,13,5,8,4</sub> | 5.5<br><sub>o 58% · u 42%</sub> | 4.4<br><sub>4,7,4,4,0</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.1<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.4 | 1.1 | 3.3 | 32.8 |
| Ayo Dosunmu (MIN) | 99% | 37.1<br><sub>36,36,42,39,24</sub> | 21.0<br><sub>23,18,28,16,7</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>2,4,10,4,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.7<br><sub>8,2,3,4,1</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.5<br><sub>4,2,1,2,1</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.2 | 0.4 | 3.0 | 30.3 |
| LaMelo Ball (MIN) | 99% | 36.0<br><sub>-,30,39,32,35</sub> | 23.4<br><sub>-,29,22,28,39</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>-,4,5,3,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 8.6<br><sub>-,7,17,8,7</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>-,7,5,2,6</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.4 | 0.3 | 4.2 | 37.4 |
| Rudy Gobert (MIN) | 93% | 35.0<br><sub>35,36,18,40,36</sub> | 11.8<br><sub>12,9,5,13,13</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 12.2<br><sub>9,12,5,10,14</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>6,2,3,1,6</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.3 | 1.6 | 26.7 |
| Trey Lyles (MIN) | 99% | 29.7<br><sub>29,18,26,17,22</sub> | 11.7<br><sub>2,11,21,2,7</sub> |  | 7.1<br><sub>6,4,7,4,5</sub> |  | 1.9<br><sub>0,0,2,4,1</sub> |  | 1.9<br><sub>0,2,4,0,1</sub> |  | 0.7 | 0.5 | 1.2 | 20.6 |
| Jaylen Clark (MIN) | 88% | 23.2<br><sub>-,-,17,11,17</sub> | 7.6<br><sub>-,-,5,5,4</sub> |  | 3.1<br><sub>-,-,0,4,0</sub> |  | 1.4<br><sub>-,-,3,0,1</sub> |  | 1.1<br><sub>-,-,1,0,0</sub> |  | 1.1 | 0.2 | 0.8 | 12.1 |
| Zyon Pullin (MIN) | 91% | 22.0<br><sub>25,15,18,3,19</sub> | 8.2<br><sub>25,4,2,0,7</sub> |  | 2.5<br><sub>1,1,2,0,1</sub> |  | 3.3<br><sub>4,3,2,1,4</sub> |  | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.7 | 0.3 | 1.0 | 14.0 |
| Donte DiVincenzo (MIN) | 100% | 21.7 | 9.4 |  | 2.7 |  | 2.6 |  | 1.7 |  | 0.8 | 0.3 | 1.2 | 14.6 |
| Johni Broome (MIN) | 72% | 11.9<br><sub>13,4,5,3,2</sub> | 3.9<br><sub>5,0,2,0,0</sub> |  | 3.1<br><sub>3,0,3,1,1</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.3 | 0.7 | 7.7 |
| Cody Williams (MIN) | 38% | 11.4<br><sub>2,-,-,-,-</sub> | 1.1<br><sub>0,-,-,-,-</sub> |  | 1.3<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 2.8 |
| Isaiah Evans (MIN) | 35% | 9.7<br><sub>2,-,-,-,-</sub> | 9.1<br><sub>0,-,-,-,-</sub> |  | 2.1<br><sub>0,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 11.8 |
| Rocco Zikarsky (MIN) | 23% | 8.4<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.7 | 0.4 | 5.4 |
| Shai Gilgeous-Alexander (OKC) | 99% | 36.5<br><sub>36,30,35,38,36</sub> | 34.6<br><sub>32,27,20,34,31</sub> | 32.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>1,5,2,6,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 6.2<br><sub>4,5,4,6,4</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 1.8<br><sub>0,2,2,0,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.4 | 0.9 | 2.7 | 45.1 |
| Jared McCain (OKC) | 99% | 31.5<br><sub>30,29,31,30,31</sub> | 16.8<br><sub>17,16,23,25,15</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>2,1,1,2,4</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.9<br><sub>3,1,5,1,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>4,2,4,5,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.8 | 0.2 | 1.4 | 21.7 |
| Isaiah Hartenstein (OKC) | 80% | 30.1<br><sub>-,-,30,30,34</sub> | 10.0<br><sub>-,-,11,10,19</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 10.6<br><sub>-,-,5,16,12</sub> | 11.5<br><sub>o 44% · u 56%</sub> | 3.9<br><sub>-,-,4,3,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 0.1<br><sub>-,-,1,0,2</sub> |  | 1.1 | 0.9 | 2.0 | 24.5 |
| Aday Mara (OKC) | 88% | 27.5<br><sub>33,31,26,25,30</sub> | 12.2<br><sub>17,21,6,12,16</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 8.2<br><sub>12,8,4,7,7</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>4,2,1,2,6</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.9 | 1.9 | 23.0 |
| Kenrich Williams (OKC) | 99% | 27.1<br><sub>25,29,30,28,26</sub> | 10.5<br><sub>6,6,12,14,14</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>6,3,4,2,2</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>2,3,3,2,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.4<br><sub>1,0,1,2,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.3 | 0.9 | 17.0 |
| Bennett Stirtz (OKC) | 99% | 25.9<br><sub>24,24,26,29,25</sub> | 9.5<br><sub>11,6,7,13,5</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 2.5<br><sub>3,3,3,2,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.0<br><sub>1,4,0,5,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>3,2,1,3,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.2 | 0.8 | 14.0 |
| Alex Caruso (OKC) | 52% | 20.5<br><sub>30,8,-,-,-</sub> | 8.0<br><sub>11,4,-,-,-</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>7,3,-,-,-</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>4,1,-,-,-</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.0<br><sub>1,0,-,-,-</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.5 | 1.0 | 13.1 |
| Nique Clifford (OKC) | 91% | 17.9<br><sub>3,23,8,24,20</sub> | 5.8<br><sub>0,11,0,9,12</sub> |  | 2.8<br><sub>0,7,2,3,1</sub> |  | 1.1<br><sub>0,1,0,0,2</sub> |  | 0.5<br><sub>0,1,0,1,2</sub> |  | 0.6 | 0.2 | 0.8 | 9.7 |
| Nikola Topic (OKC) | 91% | 16.0<br><sub>9,14,22,18,17</sub> | 5.7<br><sub>4,6,15,3,5</sub> |  | 1.9<br><sub>1,3,2,2,2</sub> |  | 2.5<br><sub>0,2,1,3,3</sub> |  | 0.4<br><sub>0,0,1,0,1</sub> |  | 0.6 | 0.1 | 1.4 | 10.1 |
| Josh Dix (OKC) | 72% | 15.0<br><sub>-,3,-,14,16</sub> | 3.1<br><sub>-,0,-,0,0</sub> |  | 1.9<br><sub>-,0,-,1,5</sub> |  | 0.9<br><sub>-,0,-,0,2</sub> |  | 0.3<br><sub>-,0,-,0,0</sub> |  | 0.4 | 0.2 | 0.5 | 5.9 |
| Micah Peavy (OKC) | 98% | 13.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.4 | 7.0 |
| Brooks Barnhizer (OKC) | 76% | 7.3<br><sub>-,3,1,6,4</sub> | 2.2<br><sub>-,0,0,0,0</sub> |  | 1.7<br><sub>-,1,0,3,1</sub> |  | 0.5<br><sub>-,0,0,1,0</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.4 |

</details>

<details><summary>if Jonathan Kuminga plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels (MIN) | 91% | 36.9<br><sub>30,39,39,39,32</sub> | 20.0<br><sub>11,21,15,24,13</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 7.0<br><sub>4,13,5,8,4</sub> | 5.5<br><sub>o 58% · u 42%</sub> | 4.1<br><sub>4,7,4,4,0</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.3 | 1.0 | 2.6 | 31.0 |
| Ayo Dosunmu (MIN) | 99% | 36.5<br><sub>36,36,42,39,24</sub> | 20.4<br><sub>23,18,28,16,7</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>2,4,10,4,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.4<br><sub>8,2,3,4,1</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>4,2,1,2,1</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.1 | 0.4 | 2.4 | 29.3 |
| LaMelo Ball (MIN) | 99% | 35.2<br><sub>-,30,39,32,35</sub> | 22.7<br><sub>-,29,22,28,39</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>-,4,5,3,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 8.0<br><sub>-,7,17,8,7</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>-,7,5,2,6</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.4 | 0.3 | 3.5 | 36.0 |
| Jonathan Kuminga (MIN) | 100% | 34.7<br><sub>35,29,34,37,29</sub> | 16.4<br><sub>25,7,18,20,7</sub> | 15.5 · – | 6.3<br><sub>6,3,5,7,6</sub> | 5.5 | 2.8<br><sub>2,1,2,1,3</sub> | 2.5 | 1.6<br><sub>5,1,3,3,0</sub> | 1.5 | 0.8 | 0.6 | 2.3 | 25.5 |
| Rudy Gobert (MIN) | 93% | 34.3<br><sub>35,36,18,40,36</sub> | 11.2<br><sub>12,9,5,13,13</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 11.9<br><sub>9,12,5,10,14</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>6,2,3,1,6</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.2 | 1.4 | 25.6 |
| Trey Lyles (MIN) | 99% | 24.3<br><sub>29,18,26,17,22</sub> | 9.2<br><sub>2,11,21,2,7</sub> |  | 5.8<br><sub>6,4,7,4,5</sub> |  | 1.4<br><sub>0,0,2,4,1</sub> |  | 1.4<br><sub>0,2,4,0,1</sub> |  | 0.5 | 0.4 | 0.8 | 16.4 |
| Jaylen Clark (MIN) | 88% | 18.7<br><sub>-,-,17,11,17</sub> | 6.2<br><sub>-,-,5,5,4</sub> |  | 2.5<br><sub>-,-,0,4,0</sub> |  | 1.1<br><sub>-,-,3,0,1</sub> |  | 0.8<br><sub>-,-,1,0,0</sub> |  | 0.9 | 0.2 | 0.5 | 9.7 |
| Zyon Pullin (MIN) | 91% | 17.8<br><sub>25,15,18,3,19</sub> | 6.9<br><sub>25,4,2,0,7</sub> |  | 2.1<br><sub>1,1,2,0,1</sub> |  | 2.5<br><sub>4,3,2,1,4</sub> |  | 0.2<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.2 | 0.8 | 11.5 |
| Cody Williams (MIN) | 38% | 7.8<br><sub>2,-,-,-,-</sub> | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 2.0 |
| Rocco Zikarsky (MIN) | 23% | 7.1<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.6 | 0.4 | 4.9 |
| Johni Broome (MIN) | 72% | 7.0<br><sub>13,4,5,3,2</sub> | 2.5<br><sub>5,0,2,0,0</sub> |  | 1.9<br><sub>3,0,3,1,1</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.2 | 0.4 | 4.8 |
| Isaiah Evans (MIN) | 35% | 6.4<br><sub>2,-,-,-,-</sub> | 6.4<br><sub>0,-,-,-,-</sub> |  | 1.3<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 8.1 |
| Shai Gilgeous-Alexander (OKC) | 99% | 36.5<br><sub>36,30,35,38,36</sub> | 34.5<br><sub>32,27,20,34,31</sub> | 32.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>1,5,2,6,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 6.2<br><sub>4,5,4,6,4</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 1.8<br><sub>0,2,2,0,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.4 | 0.9 | 2.7 | 45.1 |
| Jared McCain (OKC) | 99% | 31.4<br><sub>30,29,31,30,31</sub> | 16.7<br><sub>17,16,23,25,15</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>2,1,1,2,4</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.9<br><sub>3,1,5,1,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>4,2,4,5,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.8 | 0.2 | 1.4 | 21.7 |
| Isaiah Hartenstein (OKC) | 80% | 30.1<br><sub>-,-,30,30,34</sub> | 10.0<br><sub>-,-,11,10,19</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 10.7<br><sub>-,-,5,16,12</sub> | 11.5<br><sub>o 44% · u 56%</sub> | 3.9<br><sub>-,-,4,3,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 0.1<br><sub>-,-,1,0,2</sub> |  | 1.1 | 0.9 | 2.0 | 24.5 |
| Aday Mara (OKC) | 88% | 27.5<br><sub>33,31,26,25,30</sub> | 12.2<br><sub>17,21,6,12,16</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 8.2<br><sub>12,8,4,7,7</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>4,2,1,2,6</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.9 | 1.9 | 23.0 |
| Kenrich Williams (OKC) | 99% | 27.1<br><sub>25,29,30,28,26</sub> | 10.5<br><sub>6,6,12,14,14</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>6,3,4,2,2</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>2,3,3,2,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.4<br><sub>1,0,1,2,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.3 | 0.9 | 17.0 |
| Bennett Stirtz (OKC) | 99% | 25.9<br><sub>24,24,26,29,25</sub> | 9.5<br><sub>11,6,7,13,5</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 2.5<br><sub>3,3,3,2,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.0<br><sub>1,4,0,5,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>3,2,1,3,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.2 | 0.8 | 14.1 |
| Alex Caruso (OKC) | 52% | 20.5<br><sub>30,8,-,-,-</sub> | 8.0<br><sub>11,4,-,-,-</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>7,3,-,-,-</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>4,1,-,-,-</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.0<br><sub>1,0,-,-,-</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.5 | 1.0 | 13.2 |
| Nique Clifford (OKC) | 91% | 17.8<br><sub>3,23,8,24,20</sub> | 5.8<br><sub>0,11,0,9,12</sub> |  | 2.8<br><sub>0,7,2,3,1</sub> |  | 1.1<br><sub>0,1,0,0,2</sub> |  | 0.5<br><sub>0,1,0,1,2</sub> |  | 0.7 | 0.2 | 0.8 | 9.7 |
| Nikola Topic (OKC) | 91% | 16.0<br><sub>9,14,22,18,17</sub> | 5.7<br><sub>4,6,15,3,5</sub> |  | 1.9<br><sub>1,3,2,2,2</sub> |  | 2.5<br><sub>0,2,1,3,3</sub> |  | 0.4<br><sub>0,0,1,0,1</sub> |  | 0.6 | 0.1 | 1.4 | 10.1 |
| Josh Dix (OKC) | 72% | 14.8<br><sub>-,3,-,14,16</sub> | 3.1<br><sub>-,0,-,0,0</sub> |  | 1.9<br><sub>-,0,-,1,5</sub> |  | 0.9<br><sub>-,0,-,0,2</sub> |  | 0.3<br><sub>-,0,-,0,0</sub> |  | 0.4 | 0.2 | 0.5 | 5.8 |
| Micah Peavy (OKC) | 98% | 13.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.4 | 6.9 |
| Brooks Barnhizer (OKC) | 76% | 7.3<br><sub>-,3,1,6,4</sub> | 2.2<br><sub>-,0,0,0,0</sub> |  | 1.7<br><sub>-,1,0,3,1</sub> |  | 0.5<br><sub>-,0,0,1,0</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.4 |

</details>


### DEN @ GSW
Out: Jimmy Butler III (GSW), De'Anthony Melton (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW), Trevon Brazile (DEN), DeMar DeRozan (DEN), Spencer Jones (DEN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.1–114.8 | DEN 57% | 1.76 / 2.32 | GSW +2.5 | 231.5 | GSW +4.5 covers 55%; o234.5 44% |
| Expected (weighted by chance each plays) | 116.4–115.8 | DEN 52% | 1.92 / 2.08 | GSW +1.5 | 231.5 | GSW +4.5 covers 60%; o234.5 44% |
| if Stephen Curry plays | 116.0–116.6 | DEN 49% | 2.06 / 1.94 | GSW +0.5 | 232.5 | GSW +4.5 covers 64%; o234.5 46% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephen Curry (GSW) | Questionable | 55% | 30.6 | 24.8 | 3.9 | 4.8 | 4.0 | 1.0 | 0.3 | 2.4 | 33.5 | full tables below |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 34.9<br><sub>32,33,39,39,26</sub> | 22.8<br><sub>31,20,33,29,15</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>5,2,5,7,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 6.0<br><sub>4,2,10,10,5</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>5,2,4,3,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.7 | 2.4 | 33.0 |
| Nikola Jokic | 99% | 34.8<br><sub>30,34,39,37,29</sub> | 23.1<br><sub>19,30,29,18,13</sub> | 23.5 · –<br><sub>o 49% · u 51%</sub> | 10.2<br><sub>5,5,11,4,8</sub> | 10.5<br><sub>o 52% · u 48%</sub> | 9.5<br><sub>10,6,9,7,12</sub> | 8.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>0,1,2,1,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.4 | 0.7 | 3.5 | 42.8 |
| Christian Braun | 99% | 30.1<br><sub>29,32,33,33,19</sub> | 11.4<br><sub>19,9,6,9,4</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>2,7,3,5,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.5<br><sub>2,1,3,4,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>3,1,0,2,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.4 | 1.0 | 18.0 |
| Rui Hachimura | 99% | 27.9<br><sub>-,-,-,33,22</sub> | 13.4<br><sub>-,-,-,9,23</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>-,-,-,6,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>-,-,-,0,2</sub> |  | 1.9<br><sub>-,-,-,1,4</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.8 | 0.3 | 1.1 | 19.7 |
| Cameron Johnson | 99% | 26.1<br><sub>23,26,27,29,20</sub> | 12.3<br><sub>13,9,8,14,12</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>5,3,3,5,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.3<br><sub>8,2,1,0,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>2,1,2,2,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.3 | 1.0 | 18.0 |
| Derrick Jones Jr. | 99% | 21.6<br><sub>-,-,-,21,18</sub> | 8.7<br><sub>-,-,-,12,9</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>-,-,-,3,11</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.0<br><sub>-,-,-,1,0</sub> |  | 0.9<br><sub>-,-,-,2,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.9 | 0.7 | 0.9 | 13.3 |
| Kris Dunn | 99% | 18.4<br><sub>-,-,-,16,20</sub> | 4.8<br><sub>-,-,-,5,4</sub> | 5.5 · –<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>-,-,-,1,3</sub> |  | 2.8<br><sub>-,-,-,2,7</sub> |  | 0.4<br><sub>-,-,-,1,1</sub> |  | 1.4 | 0.3 | 0.9 | 10.3 |
| Julian Strawther | 93% | 15.0<br><sub>16,16,22,9,17</sub> | 7.9<br><sub>17,10,10,0,13</sub> |  | 2.0<br><sub>5,1,1,2,3</sub> |  | 1.3<br><sub>1,4,2,1,1</sub> |  | 1.0<br><sub>2,0,2,0,1</sub> |  | 0.5 | 0.1 | 0.9 | 11.2 |
| Marvin Bagley III | 99% | 14.9<br><sub>15,14,20,11,19</sub> | 7.4<br><sub>8,10,6,6,13</sub> |  | 4.0<br><sub>2,1,5,2,6</sub> |  | 0.8<br><sub>0,2,0,0,1</sub> |  | 0.4<br><sub>0,2,0,0,0</sub> |  | 0.4 | 0.4 | 0.7 | 12.2 |
| Ryan Nembhard | 76% | 9.4<br><sub>16,15,9,-,9</sub> | 3.1<br><sub>5,5,0,-,2</sub> |  | 1.0<br><sub>0,2,2,-,0</sub> |  | 2.0<br><sub>3,3,2,-,4</sub> |  | 0.2<br><sub>1,1,0,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 6.1 |
| Cam Whitmore | 67% | 7.8<br><sub>-,-,-,-,-</sub> | 4.2<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.1 |
| Bryce Hopkins | 52% | 7.4<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.0 |
| Alpha Diallo | 52% | 6.5<br><sub>3,-,-,-,9</sub> | 2.4<br><sub>0,-,-,-,3</sub> |  | 1.1<br><sub>1,-,-,-,2</sub> |  | 0.5<br><sub>0,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 3.9 |
| Tyus Jones | 52% | 6.5<br><sub>3,-,-,-,5</sub> | 1.7<br><sub>0,-,-,-,0</sub> |  | 0.6<br><sub>0,-,-,-,2</sub> |  | 1.2<br><sub>0,-,-,-,1</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.5 |
| DaRon Holmes II | 52% | 5.8<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 4.1 |

</details>

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 99% | 35.0<br><sub>30,31,37,34,33</sub> | 19.7<br><sub>4,26,14,15,29</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 5.4<br><sub>6,4,6,5,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 5.3<br><sub>5,4,4,3,11</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 2.7<br><sub>1,2,2,3,7</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.3 | 2.0 | 30.3 |
| Yaxel Lendeborg | 99% | 34.0<br><sub>33,29,29,34,33</sub> | 20.4<br><sub>12,15,6,26,13</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 7.1<br><sub>8,5,2,6,4</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 5.1<br><sub>3,4,6,4,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>2,1,0,2,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.8 | 2.8 | 32.6 |
| Charles Bassey | 99% | 25.8<br><sub>15,19,24,29,30</sub> | 12.3<br><sub>5,4,8,13,13</sub> |  | 9.6<br><sub>2,6,4,13,13</sub> |  | 1.9<br><sub>1,2,4,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.0 | 1.5 | 23.8 |
| Gui Santos | 99% | 25.7<br><sub>22,25,27,24,27</sub> | 11.9<br><sub>6,16,12,2,18</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 4.5<br><sub>2,2,4,5,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 3.1<br><sub>3,2,2,3,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>0,2,0,0,4</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 0.8 | 0.3 | 1.4 | 19.5 |
| Draymond Green | 48% | 24.2<br><sub>32,25,-,-,-</sub> | 5.8<br><sub>10,0,-,-,-</sub> | 4.5 · –<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>4,2,-,-,-</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 5.3<br><sub>7,5,-,-,-</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 0.7<br><sub>1,0,-,-,-</sub> | 0.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.6 | 2.3 | 15.5 |
| Will Richard | 86% | 22.1<br><sub>-,21,13,16,25</sub> | 7.3<br><sub>-,6,12,3,15</sub> |  | 2.8<br><sub>-,3,1,6,2</sub> |  | 1.5<br><sub>-,0,1,0,1</sub> |  | 0.9<br><sub>-,0,4,1,1</sub> |  | 1.0 | 0.2 | 0.8 | 11.7 |
| Brandon Williams | 98% | 19.9<br><sub>15,17,18,19,16</sub> | 12.5<br><sub>22,11,12,11,4</sub> |  | 2.5<br><sub>1,3,0,3,1</sub> |  | 3.2<br><sub>0,1,2,2,3</sub> |  | 0.8<br><sub>3,1,0,0,0</sub> |  | 0.8 | 0.3 | 1.6 | 18.2 |
| Gary Payton II | 98% | 18.2<br><sub>14,17,24,19,13</sub> | 7.8<br><sub>4,4,18,11,4</sub> |  | 3.3<br><sub>1,4,3,7,3</sub> |  | 1.8<br><sub>3,1,3,5,1</sub> |  | 0.6<br><sub>0,0,2,1,0</sub> |  | 1.0 | 0.2 | 0.8 | 12.9 |
| Al Horford | 99% | 17.6<br><sub>5,15,22,18,-</sub> | 5.9<br><sub>0,5,9,2,-</sub> |  | 3.8<br><sub>0,0,6,3,-</sub> |  | 2.1<br><sub>0,1,4,1,-</sub> |  | 0.9<br><sub>0,1,3,0,-</sub> |  | 0.4 | 0.8 | 0.5 | 11.8 |
| Georges Niang | 99% | 17.5<br><sub>16,14,14,17,15</sub> | 7.5<br><sub>7,2,2,2,11</sub> |  | 2.4<br><sub>1,3,1,1,2</sub> |  | 1.4<br><sub>2,0,3,3,3</sub> |  | 1.2<br><sub>1,0,0,0,1</sub> |  | 0.3 | 0.1 | 0.8 | 11.4 |
| LJ Cryer | 52% | 15.4<br><sub>-,15,-,-,15</sub> | 7.8<br><sub>-,10,-,-,5</sub> |  | 1.4<br><sub>-,4,-,-,2</sub> |  | 1.6<br><sub>-,0,-,-,1</sub> |  | 1.4<br><sub>-,2,-,-,1</sub> |  | 0.3 | 0.1 | 0.6 | 10.7 |
| Graham Ike | 64% | 12.9<br><sub>-,6,-,-,18</sub> | 5.3<br><sub>-,1,-,-,4</sub> |  | 2.9<br><sub>-,1,-,-,2</sub> |  | 1.7<br><sub>-,2,-,-,4</sub> |  | 0.3<br><sub>-,0,-,-,0</sub> |  | 0.5 | 0.5 | 0.7 | 9.9 |
| Malevy Leons | 52% | 10.2<br><sub>-,7,-,-,14</sub> | 3.2<br><sub>-,6,-,-,2</sub> |  | 1.9<br><sub>-,0,-,-,3</sub> |  | 0.7<br><sub>-,1,-,-,0</sub> |  | 0.1<br><sub>-,1,-,-,0</sub> |  | 0.4 | 0.4 | 0.4 | 5.9 |

</details>

<details><summary>if Stephen Curry plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic (DEN) | 99% | 34.8<br><sub>30,34,39,37,29</sub> | 23.0<br><sub>19,30,29,18,13</sub> | 23.5 · –<br><sub>o 49% · u 51%</sub> | 10.2<br><sub>5,5,11,4,8</sub> | 10.5<br><sub>o 52% · u 48%</sub> | 9.5<br><sub>10,6,9,7,12</sub> | 8.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>0,1,2,1,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.4 | 0.8 | 3.5 | 42.8 |
| Jamal Murray (DEN) | 99% | 34.8<br><sub>32,33,39,39,26</sub> | 22.7<br><sub>31,20,33,29,15</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>5,2,5,7,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 6.0<br><sub>4,2,10,10,5</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>5,2,4,3,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.7 | 2.4 | 33.0 |
| Christian Braun (DEN) | 99% | 30.1<br><sub>29,32,33,33,19</sub> | 11.4<br><sub>19,9,6,9,4</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>2,7,3,5,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.5<br><sub>2,1,3,4,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>3,1,0,2,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.4 | 1.1 | 18.0 |
| Rui Hachimura (DEN) | 99% | 28.0<br><sub>-,-,-,33,22</sub> | 13.4<br><sub>-,-,-,9,23</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>-,-,-,6,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>-,-,-,0,2</sub> |  | 1.9<br><sub>-,-,-,1,4</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.8 | 0.3 | 1.1 | 19.7 |
| Cameron Johnson (DEN) | 99% | 26.1<br><sub>23,26,27,29,20</sub> | 12.2<br><sub>13,9,8,14,12</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>5,3,3,5,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.3<br><sub>8,2,1,0,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>2,1,2,2,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.9 | 0.3 | 1.0 | 17.8 |
| Derrick Jones Jr. (DEN) | 99% | 21.6<br><sub>-,-,-,21,18</sub> | 8.7<br><sub>-,-,-,12,9</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>-,-,-,3,11</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.0<br><sub>-,-,-,1,0</sub> |  | 0.9<br><sub>-,-,-,2,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.8 | 0.7 | 0.9 | 13.2 |
| Kris Dunn (DEN) | 99% | 18.3<br><sub>-,-,-,16,20</sub> | 4.7<br><sub>-,-,-,5,4</sub> | 5.5 · –<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>-,-,-,1,3</sub> |  | 2.8<br><sub>-,-,-,2,7</sub> |  | 0.4<br><sub>-,-,-,1,1</sub> |  | 1.4 | 0.3 | 0.9 | 10.2 |
| Marvin Bagley III (DEN) | 99% | 14.9<br><sub>15,14,20,11,19</sub> | 7.4<br><sub>8,10,6,6,13</sub> |  | 4.0<br><sub>2,1,5,2,6</sub> |  | 0.8<br><sub>0,2,0,0,1</sub> |  | 0.4<br><sub>0,2,0,0,0</sub> |  | 0.4 | 0.4 | 0.7 | 12.2 |
| Julian Strawther (DEN) | 93% | 14.9<br><sub>16,16,22,9,17</sub> | 7.8<br><sub>17,10,10,0,13</sub> |  | 2.0<br><sub>5,1,1,2,3</sub> |  | 1.3<br><sub>1,4,2,1,1</sub> |  | 1.0<br><sub>2,0,2,0,1</sub> |  | 0.5 | 0.1 | 0.9 | 11.1 |
| Ryan Nembhard (DEN) | 76% | 9.4<br><sub>16,15,9,-,9</sub> | 3.1<br><sub>5,5,0,-,2</sub> |  | 1.0<br><sub>0,2,2,-,0</sub> |  | 2.0<br><sub>3,3,2,-,4</sub> |  | 0.2<br><sub>1,1,0,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 6.2 |
| Cam Whitmore (DEN) | 67% | 7.9<br><sub>-,-,-,-,-</sub> | 4.2<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.1 |
| Bryce Hopkins (DEN) | 52% | 7.4<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.0 |
| Tyus Jones (DEN) | 52% | 6.6<br><sub>3,-,-,-,5</sub> | 1.7<br><sub>0,-,-,-,0</sub> |  | 0.6<br><sub>0,-,-,-,2</sub> |  | 1.2<br><sub>0,-,-,-,1</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.5 |
| Alpha Diallo (DEN) | 52% | 6.5<br><sub>3,-,-,-,9</sub> | 2.3<br><sub>0,-,-,-,3</sub> |  | 1.1<br><sub>1,-,-,-,2</sub> |  | 0.5<br><sub>0,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 3.8 |
| DaRon Holmes II (DEN) | 52% | 5.7<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 4.1 |
| Brandin Podziemski (GSW) | 99% | 34.0<br><sub>30,31,37,34,33</sub> | 17.3<br><sub>4,26,14,15,29</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 5.3<br><sub>6,4,6,5,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 4.4<br><sub>5,4,4,3,11</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 2.5<br><sub>1,2,2,3,7</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.3 | 1.6 | 27.0 |
| Yaxel Lendeborg (GSW) | 99% | 32.7<br><sub>33,29,29,34,33</sub> | 17.5<br><sub>12,15,6,26,13</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 7.0<br><sub>8,5,2,6,4</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 4.6<br><sub>3,4,6,4,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>2,1,0,2,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.8 | 2.4 | 29.1 |
| Stephen Curry (GSW) | 100% | 30.6<br><sub>33,-,34,31,-</sub> | 24.8<br><sub>40,-,19,31,-</sub> | 26.5 · – | 3.9<br><sub>4,-,7,2,-</sub> | 3.5 | 4.8<br><sub>3,-,7,6,-</sub> | 4.5 | 4.0<br><sub>8,-,2,6,-</sub> | 4.5 | 1.0 | 0.3 | 2.4 | 33.5 |
| Charles Bassey (GSW) | 99% | 23.3<br><sub>15,19,24,29,30</sub> | 10.7<br><sub>5,4,8,13,13</sub> |  | 8.6<br><sub>2,6,4,13,13</sub> |  | 1.6<br><sub>1,2,4,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 1.3 | 20.9 |
| Gui Santos (GSW) | 99% | 23.2<br><sub>22,25,27,24,27</sub> | 10.1<br><sub>6,16,12,2,18</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 4.1<br><sub>2,2,4,5,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 2.6<br><sub>3,2,2,3,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>0,2,0,0,4</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 0.7 | 0.3 | 1.2 | 16.7 |
| Draymond Green (GSW) | 48% | 22.2<br><sub>32,25,-,-,-</sub> | 5.0<br><sub>10,0,-,-,-</sub> | 4.5 · –<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>4,2,-,-,-</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>7,5,-,-,-</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 0.6<br><sub>1,0,-,-,-</sub> | 0.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.5 | 1.9 | 13.8 |
| Will Richard (GSW) | 86% | 18.0<br><sub>-,21,13,16,25</sub> | 5.6<br><sub>-,6,12,3,15</sub> |  | 2.3<br><sub>-,3,1,6,2</sub> |  | 1.1<br><sub>-,0,1,0,1</sub> |  | 0.7<br><sub>-,0,4,1,1</sub> |  | 0.8 | 0.2 | 0.6 | 9.1 |
| Brandon Williams (GSW) | 98% | 16.8<br><sub>15,17,18,19,16</sub> | 9.9<br><sub>22,11,12,11,4</sub> |  | 2.1<br><sub>1,3,0,3,1</sub> |  | 2.4<br><sub>0,1,2,2,3</sub> |  | 0.7<br><sub>3,1,0,0,0</sub> |  | 0.6 | 0.3 | 1.3 | 14.4 |
| Gary Payton II (GSW) | 98% | 15.2<br><sub>14,17,24,19,13</sub> | 6.0<br><sub>4,4,18,11,4</sub> |  | 2.8<br><sub>1,4,3,7,3</sub> |  | 1.4<br><sub>3,1,3,5,1</sub> |  | 0.5<br><sub>0,0,2,1,0</sub> |  | 0.8 | 0.2 | 0.6 | 10.2 |
| Georges Niang (GSW) | 99% | 14.7<br><sub>16,14,14,17,15</sub> | 6.1<br><sub>7,2,2,2,11</sub> |  | 2.0<br><sub>1,3,1,1,2</sub> |  | 1.1<br><sub>2,0,3,3,3</sub> |  | 0.9<br><sub>1,0,0,0,1</sub> |  | 0.3 | 0.1 | 0.6 | 9.2 |
| Al Horford (GSW) | 99% | 13.8<br><sub>5,15,22,18,-</sub> | 4.3<br><sub>0,5,9,2,-</sub> |  | 3.0<br><sub>0,0,6,3,-</sub> |  | 1.6<br><sub>0,1,4,1,-</sub> |  | 0.6<br><sub>0,1,3,0,-</sub> |  | 0.3 | 0.7 | 0.3 | 8.9 |
| LJ Cryer (GSW) | 52% | 11.9<br><sub>-,15,-,-,15</sub> | 6.0<br><sub>-,10,-,-,5</sub> |  | 1.1<br><sub>-,4,-,-,2</sub> |  | 1.2<br><sub>-,0,-,-,1</sub> |  | 0.9<br><sub>-,2,-,-,1</sub> |  | 0.3 | 0.1 | 0.5 | 8.3 |
| Graham Ike (GSW) | 64% | 9.2<br><sub>-,6,-,-,18</sub> | 3.7<br><sub>-,1,-,-,4</sub> |  | 2.1<br><sub>-,1,-,-,2</sub> |  | 1.2<br><sub>-,2,-,-,4</sub> |  | 0.2<br><sub>-,0,-,-,0</sub> |  | 0.4 | 0.3 | 0.5 | 7.0 |
| Malevy Leons (GSW) | 52% | 7.7<br><sub>-,7,-,-,14</sub> | 2.4<br><sub>-,6,-,-,2</sub> |  | 1.5<br><sub>-,0,-,-,3</sub> |  | 0.6<br><sub>-,1,-,-,0</sub> |  | 0.1<br><sub>-,1,-,-,0</sub> |  | 0.3 | 0.3 | 0.3 | 4.4 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-25/`._
