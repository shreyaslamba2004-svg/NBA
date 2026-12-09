# NBA model · Tue 08 Dec 2026 (US date)

Updated **Wed 09 Dec, 01:14 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-08/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

_No long shots clear the edge threshold right now._

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| SAS @ MEM | Wed 09 Dec 13:30 | 115.2–104.5 | SAS 77% | 1.29 / 4.43 | MEM +10.5 | 219.5 | MEM +9.5 covers 47%; o218.5 53% |

### SAS @ MEM
Out: Cameron Boozer (MEM), Jerami Grant (MEM), GG Jackson (MEM), Ty Jerome (MEM), Tobias Harris (SAS), Luke Kornet (SAS)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward PTS under 17.5 | SAS @ MEM | tab | 1.95 | 1.91 | 1.60 | 62.4% | 49.3% | 52.2% | +1.9% | +21.8% | 0.5% |
| Devin Vassell PTS under 11.5 | SAS @ MEM | sportsbet | 1.96 | 1.93 | 1.83 | 54.6% | 51.1% | 51.9% | +1.8% | +7.1% | 0.5% |
| Dylan Harper PTS under 19.5 | SAS @ MEM | betright | 1.88 | 1.85 | 1.55 | 64.5% | 50.9% | 53.9% | +1.3% | +21.1% | 0.4% |
| Cedric Coward PTS under 16.5 | SAS @ MEM | pointsbetau | 2.00 | 1.98 | 1.75 | 57.2% | 48.5% | 50.4% | +0.9% | +14.3% | 0.2% |
| Cam Spencer PTS under 16.5 | SAS @ MEM | pointsbetau | 1.90 | 1.89 | 1.66 | 60.1% | 51.0% | 53.0% | +0.8% | +14.3% | 0.2% |

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Victor Wembanyama | 100% | 32.8<br><sub>35,31,-,35,36</sub> | 30.0<br><sub>25,40,-,34,40</sub> | 30.5 · 30.5<br><sub>o 50% · u 50%</sub> | 12.0<br><sub>16,10,-,11,6</sub> | 11.5<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>2,3,-,5,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.2<br><sub>2,1,-,3,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.3 | 4.2 | 2.7 | 45.2 |
| Stephon Castle | 100% | 31.8<br><sub>36,31,36,-,34</sub> | 17.8<br><sub>26,17,27,-,14</sub> | 16.5 · 15.5<br><sub>o 53% · u 47%</sub> | 5.5<br><sub>4,4,11,-,9</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 6.4<br><sub>9,9,8,-,4</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>4,3,5,-,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.4 | 2.8 | 29.7 |
| Dylan Harper | 100% | 30.9<br><sub>24,27,-,30,36</sub> | 17.7<br><sub>14,21,-,31,31</sub> | 19.5 · 19.5<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>4,5,-,4,3</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>3,6,-,4,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.3<br><sub>0,3,-,0,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.4 | 2.0 | 27.0 |
| Devin Vassell | 100% | 30.7<br><sub>35,23,36,32,32</sub> | 11.6<br><sub>5,8,17,17,7</sub> | 11.5 · 11.5<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>5,2,4,3,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>3,3,9,3,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>1,2,5,2,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.6 | 0.9 | 18.2 |
| De'Aaron Fox | 100% | 30.3<br><sub>30,26,34,33,34</sub> | 13.6<br><sub>12,2,17,19,19</sub> | 13.5 · 13.5<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>5,0,4,3,10</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 5.5<br><sub>2,3,5,5,13</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>0,0,1,2,1</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 1.2 | 0.4 | 2.2 | 23.1 |
| Julian Champagnie | 99% | 26.6<br><sub>31,30,35,28,21</sub> | 9.3<br><sub>7,14,27,0,6</sub> | 8.5 · 8.5<br><sub>o 53% · u 47%</sub> | 4.7<br><sub>4,10,5,5,2</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.5<br><sub>3,0,4,2,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.7<br><sub>1,2,7,0,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.6 | 0.8 | 15.5 |
| Keldon Johnson | 99% | 20.8<br><sub>19,21,21,18,21</sub> | 7.6<br><sub>3,9,16,2,8</sub> | 7.5 · 6.5<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>4,2,4,3,5</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>0,1,2,2,1</sub> |  | 0.5<br><sub>1,1,2,0,0</sub> | 0.5<br><sub>o 43% · u 57%</sub> | 0.6 | 0.2 | 1.0 | 13.5 |
| Carter Bryant | 98% | 14.6<br><sub>14,25,23,26,14</sub> | 4.7<br><sub>3,9,12,5,0</sub> |  | 2.8<br><sub>3,8,5,7,0</sub> |  | 0.8<br><sub>0,3,1,2,0</sub> |  | 0.6<br><sub>1,3,3,1,0</sub> |  | 0.4 | 0.4 | 0.6 | 8.2 |
| Harrison Barnes | 76% | 9.6<br><sub>3,5,12,13,-</sub> | 3.2<br><sub>0,6,4,4,-</sub> |  | 1.2<br><sub>0,0,3,0,-</sub> |  | 0.6<br><sub>0,1,1,1,-</sub> |  | 0.3<br><sub>0,2,1,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.9 |
| Jordan McLaughlin | 66% | 7.7<br><sub>-,5,8,12,-</sub> | 2.2<br><sub>-,0,0,4,-</sub> |  | 1.1<br><sub>-,1,1,0,-</sub> |  | 1.0<br><sub>-,2,0,1,-</sub> |  | 0.1<br><sub>-,0,0,0,-</sub> |  | 0.5 | 0.1 | 0.4 | 4.3 |
| Tarris Reed Jr. | 52% | 6.8<br><sub>-,6,9,-,-</sub> | 2.0<br><sub>-,0,0,-,-</sub> |  | 2.7<br><sub>-,1,3,-,-</sub> |  | 0.4<br><sub>-,0,0,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 5.0 |
| Maliq Brown | 58% | 6.4<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 1.8 |
| Ja'Kobi Gillespie | 58% | 5.9<br><sub>-,-,3,-,-</sub> | 2.3<br><sub>-,-,0,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |
| David Jones Garcia | 52% | 5.6<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.1 |

</details>

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cam Spencer | 100% | 30.4<br><sub>28,26,27,28,32</sub> | 15.6<br><sub>16,6,21,10,24</sub> | 16.5 · 16.5<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>6,4,0,7,5</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 7.5<br><sub>4,6,7,5,7</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>2,1,1,2,5</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.9 | 0.2 | 1.9 | 26.8 |
| Cedric Coward | 100% | 29.8<br><sub>28,31,29,32,28</sub> | 16.2<br><sub>22,16,24,12,9</sub> | 17.5 · 16.5<br><sub>o 46% · u 54%</sub> | 7.5<br><sub>3,13,3,10,8</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>3,4,4,3,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>2,1,4,2,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.4 | 2.3 | 27.4 |
| Kris Murray | 100% | 27.0<br><sub>29,33,30,30,27</sub> | 6.8<br><sub>6,15,7,3,9</sub> | 6.5 · 6.5<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>6,1,7,7,7</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>2,3,3,0,4</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7<br><sub>0,1,1,0,1</sub> | 0.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.5 | 0.8 | 13.0 |
| Jaylen Wells | 100% | 27.0<br><sub>25,27,27,23,26</sub> | 11.2<br><sub>10,13,5,10,9</sub> | 10.5 · 9.5<br><sub>o 53% · u 47%</sub> | 3.5<br><sub>3,4,4,3,6</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>2,1,0,2,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>1,3,1,2,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.7 | 0.2 | 0.8 | 16.3 |
| Taylor Hendricks | 97% | 21.2<br><sub>20,23,23,22,18</sub> | 9.5<br><sub>7,14,13,12,8</sub> | 7.5 · 7.5<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>3,3,6,4,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>0,0,2,0,0</sub> |  | 1.1<br><sub>1,3,3,2,1</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 0.8 | 0.4 | 1.0 | 15.0 |
| Zach Edey | 100% | 20.8<br><sub>12,-,-,22,22</sub> | 9.6<br><sub>5,-,-,8,9</sub> | 9.5 · 9.5<br><sub>o 51% · u 49%</sub> | 7.4<br><sub>6,-,-,5,7</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>0,-,-,0,1</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.5 | 0.9 | 1.2 | 18.1 |
| Isaiah Stewart | 99% | 18.7<br><sub>-,19,23,18,21</sub> | 9.9<br><sub>-,14,9,6,13</sub> | 9.5 · 9.5<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>-,7,7,5,7</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.0<br><sub>-,0,0,0,2</sub> |  | 0.7<br><sub>-,2,1,0,0</sub> | 0.5<br><sub>o 54% · u 46%</sub> | 0.3 | 0.8 | 1.0 | 15.2 |
| Javon Small | 98% | 17.0<br><sub>17,15,15,16,8</sub> | 8.3<br><sub>19,2,4,4,6</sub> |  | 2.6<br><sub>1,1,5,3,3</sub> |  | 3.2<br><sub>2,2,4,1,1</sub> |  | 0.9<br><sub>3,0,0,1,0</sub> |  | 0.6 | 0.1 | 1.1 | 14.1 |
| Jahmai Mashack | 80% | 16.4<br><sub>-,19,12,16,23</sub> | 3.7<br><sub>-,3,0,5,0</sub> |  | 2.2<br><sub>-,2,3,4,4</sub> |  | 1.8<br><sub>-,2,0,3,0</sub> |  | 0.3<br><sub>-,0,0,1,0</sub> |  | 0.7 | 0.3 | 0.9 | 7.7 |
| Scotty Pippen Jr. | 98% | 15.5<br><sub>-,-,-,-,-</sub> | 8.1<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.9 | 0.2 | 1.5 | 13.0 |
| Olivier-Maxence Prosper | 80% | 14.0<br><sub>18,7,12,-,6</sub> | 6.9<br><sub>5,0,0,-,0</sub> |  | 2.9<br><sub>3,2,1,-,2</sub> |  | 0.8<br><sub>0,0,2,-,0</sub> |  | 0.6<br><sub>1,0,0,-,0</sub> |  | 0.5 | 0.1 | 0.6 | 10.6 |
| Quinten Post | 58% | 8.4<br><sub>14,-,-,-,2</sub> | 3.4<br><sub>4,-,-,-,0</sub> |  | 1.8<br><sub>5,-,-,-,1</sub> |  | 0.4<br><sub>2,-,-,-,0</sub> |  | 0.3<br><sub>1,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.4 | 5.6 |
| Lawson Lovering | 80% | 7.8<br><sub>20,13,14,3,2</sub> | 2.3<br><sub>2,1,2,2,0</sub> |  | 2.0<br><sub>3,2,3,0,1</sub> |  | 0.4<br><sub>1,0,1,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.5 | 4.7 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-08/`._
