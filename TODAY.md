# NBA model · Wed 02 Dec 2026 (US date)

Updated **Thu 03 Dec, 02:34 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-02/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brook Lopez PTS over 11.5 (12+) | MIN @ LAC | tab | 2.00 | 1.89 | 1.72 | 58.2% | 51.4% | 52.9% | +5.9% | +16.5% | 1.5% |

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
| MIN @ LAC | Thu 03 Dec 14:30 | 111.7–110.2 | MIN 54% | 1.85 / 2.17 | LAC +1.5 | 221.5 | LAC +4.5 covers 58%; o221.5 50% |

### MIN @ LAC
Out: Bradley Beal (LAC), Rui Hachimura (LAC), Brandon Ingram (LAC), Yanic Konan Niederhauser (LAC), LaMelo Ball (MIN), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN), Rudy Gobert (MIN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brook Lopez PTS over 11.5 (12+) | MIN @ LAC | tab | 2.00 | 1.89 | 1.72 | 58.2% | 51.4% | 52.9% | +5.9% | +16.5% | 1.5% |
| Derrick Jones Jr. PTS over 9.5 (10+) | MIN @ LAC | pointsbetau | 2.05 | 1.96 | 1.67 | 59.9% | 48.5% | 51.0% | +4.5% | +22.9% | 1.1% |
| Keaton Wagler PTS under 10.5 | MIN @ LAC | tab | 1.95 | 1.93 | 1.71 | 58.5% | 50.0% | 51.8% | +1.2% | +14.1% | 0.3% |
| Bones Hyland PTS over 13.5 (14+) | MIN @ LAC | tab | 1.95 | 1.95 | 1.80 | 55.4% | 50.1% | 51.2% | +0.0% | +8.2% | 0.0% |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 100% | 36.1<br><sub>30,35,37,38,37</sub> | 20.6<br><sub>23,16,27,34,6</sub> | 19.5 · 19.5<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>3,3,4,6,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>5,4,8,6,0</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>4,4,4,4,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.3 | 2.7 | 29.7 |
| Jaden McDaniels | 100% | 35.1<br><sub>34,37,29,29,30</sub> | 18.9<br><sub>34,32,13,6,17</sub> | 17.5 · 17.5<br><sub>o 51% · u 49%</sub> | 6.1<br><sub>10,10,8,3,7</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 3.7<br><sub>6,5,2,2,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>4,4,1,0,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.8 | 2.2 | 28.8 |
| Jonathan Kuminga | 100% | 34.7<br><sub>26,32,40,32,35</sub> | 16.9<br><sub>15,7,19,14,20</sub> | 15.5 · 15.5<br><sub>o 50% · u 50%</sub> | 6.3<br><sub>5,5,6,5,7</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>4,1,1,3,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>1,0,1,2,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.6 | 2.3 | 26.3 |
| Terrence Shannon Jr. | 100% | 32.8<br><sub>24,20,30,30,29</sub> | 17.6<br><sub>17,8,14,12,17</sub> | 16.5 · 16.5<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>1,2,6,4,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>5,3,4,4,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>2,0,0,1,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.1 | 2.0 | 25.4 |
| Bones Hyland | 99% | 26.6<br><sub>16,17,28,24,22</sub> | 15.4<br><sub>14,9,16,15,16</sub> | 14.5 · 14.5<br><sub>o 51% · u 49%</sub> | 2.8<br><sub>2,1,4,4,5</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>6,2,4,4,8</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>4,1,4,3,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.4 | 1.9 | 23.1 |
| Joan Beringer | 100% | 25.3<br><sub>19,16,13,22,18</sub> | 7.9<br><sub>0,4,2,4,8</sub> | 8.5 · 7.5<br><sub>o 48% · u 52%</sub> | 8.5<br><sub>4,5,4,6,7</sub> | 9.5<br><sub>o 43% · u 57%</sub> | 0.8<br><sub>0,1,0,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.1 | 1.0 | 17.2 |
| Trey Lyles | 99% | 25.2<br><sub>24,23,23,21,24</sub> | 8.2<br><sub>9,9,5,9,11</sub> | 8.5 · 8.5<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>3,10,3,6,9</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>2,1,2,2,3</sub> |  | 1.2<br><sub>0,3,1,1,3</sub> |  | 0.7 | 0.3 | 0.8 | 15.6 |
| Zyon Pullin | 67% | 16.2<br><sub>2,-,5,19,13</sub> | 5.6<br><sub>4,-,0,7,5</sub> |  | 2.1<br><sub>2,-,0,4,1</sub> |  | 2.2<br><sub>1,-,0,3,2</sub> |  | 0.3<br><sub>0,-,0,0,1</sub> |  | 0.6 | 0.1 | 0.8 | 9.9 |
| Cody Williams | 52% | 10.0<br><sub>2,-,-,-,4</sub> | 0.2<br><sub>0,-,-,-,0</sub> |  | 1.4<br><sub>0,-,-,-,0</sub> |  | 0.4<br><sub>0,-,-,-,0</sub> |  | 0.0<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 1.9 |
| Rocco Zikarsky | 35% | 9.1<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.8 | 0.5 | 6.2 |
| Isaiah Evans | 35% | 8.7<br><sub>2,-,-,-,-</sub> | 3.6<br><sub>2,-,-,-,-</sub> |  | 1.8<br><sub>0,-,-,-,-</sub> |  | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 6.0 |
| Johni Broome | 30% | 8.1<br><sub>2,-,-,-,-</sub> | 2.7<br><sub>0,-,-,-,-</sub> |  | 1.9<br><sub>1,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.3 | 5.2 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland | 100% | 34.2<br><sub>34,29,32,34,33</sub> | 23.4<br><sub>26,12,19,10,28</sub> | 21.5 · 21.5<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>1,3,3,1,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 6.9<br><sub>8,4,9,8,7</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>4,2,3,1,5</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.3 | 3.5 | 33.1 |
| Max Strus | 100% | 31.4<br><sub>26,21,23,25,30</sub> | 11.7<br><sub>8,0,9,12,3</sub> | 10.5 · 10.5<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>0,6,6,3,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>2,0,3,4,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.9<br><sub>1,0,3,4,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.2 | 1.3 | 19.9 |
| Derrick Jones Jr. | 100% | 30.0<br><sub>23,23,29,26,28</sub> | 11.5<br><sub>7,4,12,16,11</sub> | 9.5 · 8.5<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>4,2,3,7,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.3<br><sub>3,1,0,2,0</sub> |  | 1.2<br><sub>1,0,1,1,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.0 | 0.9 | 1.1 | 17.1 |
| Brook Lopez | 100% | 27.3<br><sub>21,18,28,28,15</sub> | 13.6<br><sub>3,6,17,14,6</sub> | 11.5 · 11.5<br><sub>o 53% · u 47%</sub> | 5.2<br><sub>4,3,6,6,4</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>1,1,1,3,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>1,1,2,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.7 | 1.3 | 1.3 | 20.7 |
| Kris Dunn | 99% | 26.4<br><sub>23,22,22,21,24</sub> | 7.0<br><sub>9,12,2,9,2</sub> | 5.5 · 5.5<br><sub>o 55% · u 45%</sub> | 4.1<br><sub>5,6,7,2,7</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.5<br><sub>4,4,4,3,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 0.7<br><sub>0,0,0,1,0</sub> |  | 1.7 | 0.3 | 1.3 | 14.7 |
| Kobe Sanders | 100% | 25.4<br><sub>12,5,3,6,-</sub> | 9.5<br><sub>6,0,0,0,-</sub> | 9.5 · 8.5<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>0,0,0,2,-</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>0,0,0,0,-</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.3<br><sub>2,0,0,0,-</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.2 | 1.3 | 14.8 |
| Keaton Wagler | 99% | 21.7<br><sub>17,21,14,19,15</sub> | 10.2<br><sub>2,12,5,4,9</sub> | 10.5 · 10.5<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>1,2,4,2,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.4<br><sub>2,0,0,4,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0<br><sub>0,0,0,0,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.7 | 0.2 | 1.6 | 15.8 |
| Isaiah Jackson | 99% | 21.0<br><sub>18,7,10,17,17</sub> | 8.9<br><sub>6,4,9,11,10</sub> |  | 6.1<br><sub>6,1,5,4,6</sub> |  | 1.6<br><sub>2,0,1,2,0</sub> |  | 0.2<br><sub>0,0,0,1,0</sub> |  | 1.0 | 1.2 | 1.4 | 16.6 |
| Gradey Dick | 52% | 16.3<br><sub>-,5,-,-,-</sub> | 6.6<br><sub>-,2,-,-,-</sub> |  | 2.6<br><sub>-,2,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.6 | 0.1 | 0.8 | 10.1 |
| Baba Miller | 66% | 14.0<br><sub>1,5,-,-,12</sub> | 6.3<br><sub>0,9,-,-,0</sub> |  | 2.2<br><sub>0,1,-,-,2</sub> |  | 1.4<br><sub>0,1,-,-,1</sub> |  | 0.3<br><sub>0,0,-,-,0</sub> |  | 0.5 | 0.3 | 0.8 | 10.0 |
| Nick Martinelli | 52% | 11.9<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.7 | 7.3 |
| Cam Christie | 71% | 11.3<br><sub>-,5,-,-,-</sub> | 3.9<br><sub>-,0,-,-,-</sub> |  | 1.7<br><sub>-,1,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 6.3 |
| Jalen Pickett | 38% | 9.7<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.8 |
| Blake Wesley | 52% | 9.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.7 | 6.1 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-02/`._
