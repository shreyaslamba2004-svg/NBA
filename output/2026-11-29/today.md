# NBA model · Sun 29 Nov 2026 (US date)

Updated **Mon 30 Nov, 12:51 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-11-29/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. AST over 11.5 (12+) | MIN @ SAC | draftkings | 14.80 | 13.50 | 8.07 | 12.4% | 6.3% | 7.4% | +9.7% | +83.3% | 0.2% |
| Ayo Dosunmu PA over 39.5 (40+) | MIN @ SAC | draftkings | 15.80 | 14.71 | 9.27 | 10.8% | 5.9% | 6.8% | +7.4% | +70.4% | 0.1% |
| Ayo Dosunmu PTS over 34.5 (35+) | MIN @ SAC | draftkings | 17.80 | 16.61 | 10.52 | 9.5% | 5.2% | 6.0% | +7.2% | +69.3% | 0.1% |
| Darius Acuff Jr. AST over 9.5 (10+) | MIN @ SAC | draftkings | 5.94 | 5.64 | 3.74 | 26.8% | 15.7% | 17.7% | +5.3% | +58.9% | 0.3% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| MIN @ SAC | Mon 30 Nov 13:00 | 119.6–109.2 | MIN 77% | 1.30 / 4.30 | SAC +10.5 | 228.5 | SAC +9.5 covers 47%; o217.5 73% |

### MIN @ SAC
Out: Zach LaVine (SAC), Jonathan Mogbo (SAC), Maxime Raynaud (SAC), Ben Simmons (SAC), LaMelo Ball (MIN), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN)

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 100% | 35.1<br><sub>32,34,30,35,37</sub> | 22.2<br><sub>6,19,23,16,27</sub> | 19.5 · 19.5<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>4,2,3,3,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>4,2,5,4,8</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.4<br><sub>2,1,4,4,4</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.3 | 2.5 | 31.7 |
| Jaden McDaniels | 100% | 34.6<br><sub>39,36,34,37,29</sub> | 20.2<br><sub>17,25,34,32,13</sub> | 19.5 · 19.5<br><sub>o 49% · u 51%</sub> | 6.1<br><sub>3,5,10,10,8</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.8<br><sub>1,4,6,5,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>4,1,4,4,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.4 | 0.8 | 1.9 | 30.1 |
| Jonathan Kuminga | 100% | 33.8<br><sub>35,37,26,32,40</sub> | 17.2<br><sub>23,16,15,7,19</sub> | 15.5 · 16.5<br><sub>o 51% · u 49%</sub> | 5.9<br><sub>3,4,5,5,6</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>3,2,4,1,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>2,2,1,0,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.6 | 2.0 | 26.2 |
| Rudy Gobert | 100% | 32.1<br><sub>35,32,27,32,35</sub> | 10.6<br><sub>9,7,7,9,13</sub> | 9.5 · 9.5<br><sub>o 50% · u 50%</sub> | 11.1<br><sub>7,11,6,7,5</sub> | 10.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>0,2,3,0,6</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.1 | 1.4 | 23.9 |
| Terrence Shannon Jr. | 100% | 31.0<br><sub>21,26,24,20,30</sub> | 18.0<br><sub>10,15,17,8,14</sub> | 16.5 · 16.5<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>4,5,1,2,6</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.0<br><sub>3,2,5,3,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>0,3,2,0,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.1 | 1.7 | 25.9 |
| Bones Hyland | 99% | 25.0<br><sub>15,16,16,17,28</sub> | 15.3<br><sub>6,7,14,9,16</sub> | 14.5 · 14.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>1,0,2,1,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>1,4,6,2,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>1,1,4,1,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.3 | 1.6 | 22.6 |
| Trey Lyles | 99% | 22.9<br><sub>16,12,24,23,23</sub> | 7.6<br><sub>8,3,9,9,5</sub> | 6.5 · 7.5<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>6,3,3,10,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>1,1,2,1,2</sub> |  | 1.1<br><sub>2,1,0,3,1</sub> |  | 0.7 | 0.3 | 0.8 | 14.0 |
| Joan Beringer | 98% | 17.4<br><sub>13,16,19,16,13</sub> | 5.9<br><sub>5,0,0,4,2</sub> |  | 5.9<br><sub>3,4,4,5,4</sub> |  | 0.5<br><sub>0,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.4 | 0.7 | 12.3 |
| Zyon Pullin | 52% | 9.1<br><sub>-,-,2,-,5</sub> | 3.4<br><sub>-,-,4,-,0</sub> |  | 1.2<br><sub>-,-,2,-,0</sub> |  | 1.2<br><sub>-,-,1,-,0</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.4 | 0.0 | 0.5 | 5.9 |
| Cody Williams | 48% | 7.9<br><sub>-,-,2,-,-</sub> | 0.1<br><sub>-,-,0,-,-</sub> |  | 1.0<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 1.5 |
| Isaiah Evans | 38% | 7.0<br><sub>-,-,2,-,-</sub> | 3.7<br><sub>-,-,2,-,-</sub> |  | 1.3<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 5.4 |
| Johni Broome | 38% | 6.6<br><sub>-,-,2,-,-</sub> | 2.5<br><sub>-,-,0,-,-</sub> |  | 1.7<br><sub>-,-,1,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.8 |

</details>

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 100% | 37.3<br><sub>35,36,40,33,37</sub> | 23.9<br><sub>36,18,21,12,22</sub> | 24.5 · 24.5<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>4,1,6,1,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.7<br><sub>6,12,8,4,9</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>6,2,2,0,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.3 | 4.0 | 35.3 |
| De'Andre Hunter | 100% | 36.6<br><sub>35,37,41,38,39</sub> | 15.8<br><sub>7,30,20,15,15</sub> | 14.5 · 14.5<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>1,6,6,7,7</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>4,2,2,8,3</sub> |  | 1.9<br><sub>1,5,2,1,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.3 | 1.8 | 23.4 |
| Keegan Murray | 100% | 36.1<br><sub>31,40,40,39,42</sub> | 13.7<br><sub>12,13,15,14,18</sub> | 14.5 · 14.5<br><sub>o 46% · u 54%</sub> | 5.5<br><sub>7,7,12,2,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>3,4,0,1,2</sub> |  | 1.5<br><sub>0,2,0,2,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 1.1 | 1.3 | 21.0 |
| Domantas Sabonis | 100% | 33.5<br><sub>24,38,32,30,37</sub> | 16.2<br><sub>8,19,15,20,27</sub> | 14.5 · 14.5<br><sub>o 51% · u 49%</sub> | 12.5<br><sub>13,16,17,12,10</sub> | 12.5<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>8,1,4,8,6</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 0.4<br><sub>0,1,0,0,1</sub> |  | 0.8 | 0.3 | 3.0 | 34.3 |
| Precious Achiuwa | 98% | 20.4<br><sub>8,-,22,10,17</sub> | 8.7<br><sub>0,-,5,9,11</sub> | 6.5 · 6.5<br><sub>o 53% · u 47%</sub> | 5.4<br><sub>0,-,7,3,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.1<br><sub>0,-,1,0,2</sub> |  | 0.3<br><sub>0,-,0,0,1</sub> |  | 0.8 | 0.7 | 1.0 | 15.2 |
| Emanuel Sharp | 99% | 19.3<br><sub>14,10,16,13,25</sub> | 6.5<br><sub>6,3,3,0,9</sub> | 6.5 · 6.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>2,0,0,1,2</sub> |  | 1.1<br><sub>1,1,0,2,3</sub> |  | 1.0<br><sub>1,1,1,0,3</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.2 | 0.7 | 9.3 |
| Malik Monk | 99% | 17.2<br><sub>20,12,10,16,13</sub> | 9.3<br><sub>8,2,3,15,5</sub> | 7.5 · 7.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>1,0,0,3,0</sub> |  | 3.2<br><sub>2,3,1,4,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.1<br><sub>2,0,0,4,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.5 | 0.3 | 1.3 | 14.3 |
| Leaky Black | 91% | 17.0<br><sub>17,19,4,13,20</sub> | 4.0<br><sub>3,0,2,3,3</sub> |  | 2.6<br><sub>0,3,0,3,4</sub> |  | 1.2<br><sub>2,1,0,3,2</sub> |  | 0.5<br><sub>1,0,0,1,1</sub> |  | 0.9 | 0.4 | 0.5 | 7.8 |
| Mason Plumlee | 100% | 15.0<br><sub>4,-,-,-,-</sub> | 4.2<br><sub>0,-,-,-,-</sub> |  | 5.0<br><sub>2,-,-,-,-</sub> |  | 1.4<br><sub>1,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.5 | 0.7 | 0.9 | 10.6 |
| Dylan Cardwell | 98% | 13.2<br><sub>12,10,6,11,9</sub> | 3.9<br><sub>6,0,0,0,0</sub> |  | 4.7<br><sub>4,4,1,7,3</sub> |  | 1.0<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.0 | 0.7 | 9.6 |
| Daeqwon Plowden | 58% | 9.7<br><sub>4,-,-,1,-</sub> | 3.6<br><sub>3,-,-,1,-</sub> |  | 1.0<br><sub>0,-,-,0,-</sub> |  | 0.5<br><sub>0,-,-,0,-</sub> |  | 0.4<br><sub>1,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 5.1 |
| Gabe Vincent | 64% | 9.0<br><sub>-,-,-,3,-</sub> | 2.8<br><sub>-,-,-,0,-</sub> |  | 0.8<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.4 |
| Alex Karaban | 63% | 8.5<br><sub>4,-,-,1,2</sub> | 1.6<br><sub>0,-,-,0,0</sub> |  | 1.2<br><sub>1,-,-,0,1</sub> |  | 0.4<br><sub>0,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 3.2 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-11-29/`._
