# NBA model · Thu 10 Dec 2026 (US date)

Updated **Fri 11 Dec, 02:38 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-10/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Derrick Jones Jr. PTS over 8.5 (9+) | HOU @ LAC | pointsbetau | 2.05 | 1.94 | 1.68 | 59.5% | 49.3% | 51.6% | +5.7% | +22.1% | 1.4% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant AST over 7.5 (8+) | HOU @ LAC | draftkings | 18.20 | 15.65 | 9.31 | 10.7% | 5.1% | 6.4% | +16.3% | +95.5% | 0.2% |
| Kevin Durant PA over 39.5 (40+) | HOU @ LAC | draftkings | 20.60 | 18.15 | 11.25 | 8.9% | 4.5% | 5.5% | +13.6% | +83.2% | 0.2% |
| Kevin Durant PRA over 44.5 (45+) | HOU @ LAC | draftkings | 16.00 | 14.27 | 9.05 | 11.1% | 5.8% | 7.0% | +12.1% | +76.8% | 0.2% |
| Kevin Durant PA over 34.5 (35+) | HOU @ LAC | draftkings | 9.30 | 8.51 | 5.66 | 17.7% | 10.1% | 11.8% | +9.3% | +64.3% | 0.3% |
| Kevin Durant PTS over 34.5 (35+) | HOU @ LAC | draftkings | 19.00 | 17.39 | 11.60 | 8.6% | 4.9% | 5.8% | +9.2% | +63.8% | 0.1% |
| Kevin Durant AST over 5.5 (6+) | HOU @ LAC | draftkings | 5.21 | 4.83 | 3.30 | 30.3% | 17.9% | 20.7% | +7.9% | +58.0% | 0.5% |
| Kevin Durant PRA over 39.5 (40+) | HOU @ LAC | draftkings | 7.50 | 6.95 | 4.76 | 21.0% | 12.5% | 14.4% | +7.8% | +57.7% | 0.3% |
| Amen Thompson AST over 7.5 (8+) | HOU @ LAC | draftkings | 19.80 | 18.59 | 13.08 | 7.6% | 4.7% | 5.4% | +6.4% | +51.4% | 0.1% |
| Kevin Durant PR over 39.5 (40+) | HOU @ LAC | draftkings | 13.80 | 13.05 | 9.32 | 10.7% | 6.8% | 7.7% | +5.7% | +48.0% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kris Dunn PTS over 5.5 (6+) | HOU @ LAC | draftkings | 2.37 | 2.22 | 2.11 | 47.3% | 44.4% | 45.0% | +6.7% | +12.1% | 1.2% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| HOU @ LAC | Fri 11 Dec 14:30 | 113.6–108.5 | HOU 64% | 1.56 / 2.79 | LAC +5.5 | 221.5 | LAC +9.5 covers 62%; o220.5 53% |

### HOU @ LAC
Out: Bradley Beal (LAC), Yanic Konan Niederhauser (LAC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Derrick Jones Jr. PTS over 8.5 (9+) | HOU @ LAC | pointsbetau | 2.05 | 1.94 | 1.68 | 59.5% | 49.3% | 51.6% | +5.7% | +22.1% | 1.4% |
| Brandon Ingram PTS under 20.5 | HOU @ LAC | draftkings | 1.92 | 1.91 | 1.64 | 60.9% | 50.0% | 52.4% | +0.5% | +16.7% | 0.1% |
| Alperen Sengun PTS over 20.5 (21+) | HOU @ LAC | pointsbetau | 1.95 | 1.95 | 1.84 | 54.4% | 50.4% | 51.3% | +0.2% | +6.3% | 0.0% |

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Alperen Sengun | 98% | 36.0<br><sub>32,31,36,39,37</sub> | 22.6<br><sub>23,21,27,19,35</sub> | 20.5 · 20.5<br><sub>o 51% · u 49%</sub> | 9.7<br><sub>11,7,3,10,12</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 7.2<br><sub>11,4,8,8,8</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 0.9<br><sub>3,0,1,0,1</sub> |  | 1.3 | 0.9 | 3.1 | 39.5 |
| Kevin Durant | 99% | 35.7<br><sub>33,25,32,39,30</sub> | 21.8<br><sub>20,16,15,23,15</sub> | 19.5 · 20.5<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>10,2,4,6,1</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 4.5<br><sub>2,4,0,9,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>1,1,2,3,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.7 | 3.1 | 31.9 |
| Amen Thompson | 96% | 35.5<br><sub>36,26,39,36,31</sub> | 16.8<br><sub>18,20,22,18,11</sub> | 16.5 · 16.5<br><sub>o 48% · u 52%</sub> | 7.0<br><sub>10,5,6,2,7</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>4,5,2,1,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 0.4<br><sub>0,0,2,1,0</sub> |  | 1.5 | 0.7 | 2.2 | 27.9 |
| Jabari Smith Jr. | 99% | 33.8<br><sub>32,27,36,24,36</sub> | 14.9<br><sub>13,17,18,14,20</sub> | 13.5 · 13.5<br><sub>o 52% · u 48%</sub> | 6.7<br><sub>4,6,11,4,6</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>1,0,2,0,3</sub> |  | 2.0<br><sub>2,4,2,2,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.7 | 0.7 | 1.3 | 23.6 |
| Fred VanVleet | 80% | 31.3<br><sub>34,23,32,-,24</sub> | 12.7<br><sub>13,13,9,-,9</sub> | 11.5 · 12.5<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>3,3,1,-,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 5.4<br><sub>6,3,10,-,8</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>3,3,2,-,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.3 | 0.4 | 1.4 | 21.0 |
| Marcus Smart | 88% | 22.3<br><sub>18,21,25,28,25</sub> | 6.8<br><sub>4,6,2,11,2</sub> | 6.5 · 6.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>3,3,1,2,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.6<br><sub>3,6,5,4,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.9<br><sub>0,2,0,0,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.1 | 0.3 | 1.6 | 11.7 |
| Tari Eason | 99% | 20.9<br><sub>15,23,14,26,19</sub> | 8.3<br><sub>7,15,2,13,8</sub> | 7.5 · 7.5<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>2,4,4,11,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.4<br><sub>0,4,2,3,0</sub> |  | 0.9<br><sub>1,3,0,0,1</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 1.0 | 0.5 | 1.1 | 14.8 |
| Reed Sheppard | 98% | 19.0<br><sub>15,19,16,21,24</sub> | 8.5<br><sub>7,9,13,12,18</sub> | 8.5 · 7.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>1,3,1,1,2</sub> |  | 2.3<br><sub>1,6,0,1,3</sub> |  | 1.5<br><sub>1,2,3,2,4</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.4 | 1.0 | 12.7 |
| Steven Adams | 64% | 12.4<br><sub>16,-,-,16,9</sub> | 3.4<br><sub>6,-,-,1,3</sub> |  | 4.5<br><sub>7,-,-,3,2</sub> |  | 0.8<br><sub>1,-,-,1,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.3 | 0.6 | 8.7 |
| Bogdan Bogdanovic | 64% | 9.2<br><sub>10,13,-,12,-</sub> | 3.4<br><sub>5,2,-,8,-</sub> |  | 1.1<br><sub>0,3,-,1,-</sub> |  | 0.8<br><sub>1,2,-,0,-</sub> |  | 0.4<br><sub>1,0,-,2,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.3 |
| Clint Capela | 43% | 8.8<br><sub>-,8,12,-,-</sub> | 2.5<br><sub>-,2,2,-,-</sub> |  | 3.2<br><sub>-,3,4,-,-</sub> |  | 0.7<br><sub>-,2,1,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.4 | 0.4 | 6.4 |
| Quadir Copeland | 2% | 8.1 | 3.3 |  | 1.4 |  | 0.7 |  | 0.2 |  | 0.3 | 0.2 | 0.4 | 5.4 |
| Oscar Tshiebwe | 64% | 7.2<br><sub>-,7,-,-,-</sub> | 3.0<br><sub>-,0,-,-,-</sub> |  | 3.1<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 6.6 |
| Isaiah Crawford | 52% | 5.8<br><sub>-,5,-,-,2</sub> | 2.0<br><sub>-,2,-,-,0</sub> |  | 1.2<br><sub>-,2,-,-,0</sub> |  | 0.3<br><sub>-,0,-,-,0</sub> |  | 0.1<br><sub>-,0,-,-,0</sub> |  | 0.2 | 0.1 | 0.2 | 3.6 |
| Julian Phillips | 3% | 5.4 | 1.8 |  | 0.6 |  | 0.3 |  | 0.1 |  | 0.2 | 0.1 | 0.2 | 2.7 |
| Jae'Sean Tate | 52% | 5.4<br><sub>-,4,-,-,2</sub> | 1.8<br><sub>-,2,-,-,0</sub> |  | 1.2<br><sub>-,0,-,-,0</sub> |  | 0.4<br><sub>-,0,-,-,0</sub> |  | 0.0<br><sub>-,0,-,-,0</sub> |  | 0.2 | 0.1 | 0.2 | 3.4 |
| Bruce Thornton | 52% | 5.4<br><sub>-,6,-,-,2</sub> | 2.5<br><sub>-,6,-,-,0</sub> |  | 0.2<br><sub>-,0,-,-,0</sub> |  | 0.3<br><sub>-,0,-,-,0</sub> |  | 0.2<br><sub>-,2,-,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 3.1 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram | 98% | 33.0<br><sub>32,30,34,-,37</sub> | 19.3<br><sub>15,8,18,-,35</sub> | 20.5 · 20.5<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>5,7,6,-,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 4.2<br><sub>3,4,9,-,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.5<br><sub>0,0,4,-,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.8 | 2.6 | 28.8 |
| Darius Garland | 99% | 30.3<br><sub>32,34,33,20,32</sub> | 18.2<br><sub>19,10,28,8,16</sub> | 17.5 · 17.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>3,1,2,3,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 6.5<br><sub>9,8,7,8,7</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>3,1,5,1,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.2 | 2.9 | 27.2 |
| Rui Hachimura | 99% | 28.6<br><sub>38,33,32,-,24</sub> | 13.1<br><sub>14,19,17,-,7</sub> | 12.5 · 12.5<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>7,7,2,-,2</sub> | 5.5<br><sub>o 40% · u 60%</sub> | 1.5<br><sub>4,2,1,-,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>4,3,3,-,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.3 | 1.0 | 19.0 |
| Derrick Jones Jr. | 99% | 27.1<br><sub>29,26,28,33,30</sub> | 10.3<br><sub>12,16,11,27,9</sub> | 8.5 · 8.5<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>3,7,3,7,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.2<br><sub>0,2,0,0,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.1<br><sub>1,1,0,4,0</sub> |  | 1.2 | 0.8 | 1.0 | 15.3 |
| Brook Lopez | 99% | 23.6<br><sub>28,28,15,29,26</sub> | 11.8<br><sub>17,14,6,26,1</sub> | 9.5 · 10.5<br><sub>o 54% · u 46%</sub> | 4.7<br><sub>6,6,4,11,7</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>1,3,2,2,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>2,1,2,4,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.9 | 1.1 | 18.2 |
| Max Strus | 99% | 23.5<br><sub>23,25,30,28,24</sub> | 7.4<br><sub>9,12,3,3,10</sub> | 7.5 · 7.5<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>6,3,5,5,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>3,4,4,3,5</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>3,4,1,1,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.7 | 0.2 | 1.0 | 13.7 |
| Kris Dunn | 99% | 21.8<br><sub>22,21,24,28,21</sub> | 5.8<br><sub>2,9,2,5,5</sub> | 4.5 · 4.5<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>7,2,7,2,6</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.0<br><sub>4,3,1,4,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.5<br><sub>0,1,0,0,1</sub> |  | 1.4 | 0.3 | 1.0 | 12.0 |
| Keaton Wagler | 99% | 18.5<br><sub>14,19,15,29,17</sub> | 9.4<br><sub>5,4,9,29,9</sub> | 8.5 · 8.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>4,2,2,3,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>0,4,1,4,1</sub> |  | 0.9<br><sub>0,0,1,4,0</sub> |  | 0.5 | 0.1 | 1.5 | 14.0 |
| Isaiah Jackson | 99% | 14.9<br><sub>10,17,17,14,22</sub> | 6.7<br><sub>9,11,10,11,10</sub> |  | 4.3<br><sub>5,4,6,5,4</sub> |  | 1.2<br><sub>1,2,0,2,1</sub> |  | 0.1<br><sub>0,1,0,0,0</sub> |  | 0.8 | 0.8 | 0.8 | 12.2 |
| Kobe Sanders | 88% | 12.4<br><sub>3,6,-,30,7</sub> | 4.5<br><sub>0,0,-,7,2</sub> |  | 1.4<br><sub>0,2,-,5,1</sub> |  | 1.0<br><sub>0,0,-,2,0</sub> |  | 0.5<br><sub>0,0,-,1,0</sub> |  | 0.5 | 0.1 | 0.6 | 6.9 |
| Gradey Dick | 52% | 9.1<br><sub>-,-,-,11,-</sub> | 3.7<br><sub>-,-,-,2,-</sub> |  | 1.4<br><sub>-,-,-,2,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.5 |
| Baba Miller | 58% | 8.2<br><sub>-,-,12,18,-</sub> | 3.7<br><sub>-,-,0,4,-</sub> |  | 1.3<br><sub>-,-,2,6,-</sub> |  | 0.9<br><sub>-,-,1,2,-</sub> |  | 0.2<br><sub>-,-,0,1,-</sub> |  | 0.3 | 0.2 | 0.5 | 5.8 |
| Jalen Pickett | 35% | 6.0<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.7 |
| Blake Wesley | 52% | 5.5<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.4 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-10/`._
