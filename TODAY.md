# NBA model · Tue 01 Dec 2026 (US date)

Updated **Wed 02 Dec, 03:05 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-01/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| MIN to win | MIN @ POR | draftkings | 2.50 | 2.25 | 2.10 | 47.5% | 44.4% | 44.4% | +11.1% | +18.8% | 1.8% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ja Morant PTS over 34.5 (35+) | MIN @ POR | draftkings | 25.00 | 22.27 | 13.90 | 7.2% | 3.7% | 4.5% | +12.3% | +79.9% | 0.1% |
| Ja Morant PTS over 29.5 (30+) | MIN @ POR | draftkings | 11.60 | 10.46 | 6.69 | 14.9% | 8.1% | 9.6% | +10.9% | +73.4% | 0.3% |
| Donovan Clingan BLK over 4.5 (5+) | MIN @ POR | draftkings | 11.40 | 10.78 | 7.61 | 13.1% | 8.2% | 9.3% | +5.8% | +49.9% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| MIN @ POR | Wed 02 Dec 15:00 | 113.0–114.0 | MIN 48% | 2.10 / 1.91 | POR -1.5 | 226.5 | POR -4.5 covers 40%; o220.5 63% |

### MIN @ POR
Out: Vit Krejci (POR), Damian Lillard (POR), Shaedon Sharpe (POR), Robert Williams III (POR), Chris Youngblood (POR), LaMelo Ball (MIN), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jrue Holiday PTS over 13.5 (14+) | MIN @ POR | pointsbetau | 1.95 | 1.94 | 1.74 | 57.4% | 49.9% | 51.5% | +0.6% | +12.1% | 0.2% |
| Bones Hyland PTS under 13.5 | MIN @ POR | pointsbetau | 1.90 | 1.90 | 1.73 | 57.7% | 51.3% | 52.7% | +0.2% | +9.7% | 0.1% |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 100% | 36.0<br><sub>34,30,35,37,38</sub> | 21.0<br><sub>19,23,16,27,34</sub> | 19.5 · 19.5<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>2,3,3,4,6</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 4.4<br><sub>2,5,4,8,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>1,4,4,4,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.5 | 0.4 | 2.8 | 29.9 |
| Jaden McDaniels | 100% | 35.0<br><sub>36,34,37,29,29</sub> | 18.2<br><sub>25,34,32,13,6</sub> | 17.5 · 16.5<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>5,10,10,8,3</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>4,6,5,2,2</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.4<br><sub>1,4,4,1,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.5 | 1.0 | 2.1 | 27.4 |
| Jonathan Kuminga | 100% | 33.5<br><sub>37,26,32,40,32</sub> | 15.9<br><sub>16,15,7,19,14</sub> | 13.5 · 14.5<br><sub>o 53% · u 47%</sub> | 5.6<br><sub>4,5,5,6,5</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>2,4,1,1,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>2,1,0,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.7 | 2.1 | 24.1 |
| Rudy Gobert | 100% | 31.7<br><sub>32,27,32,35,26</sub> | 10.8<br><sub>7,7,9,13,15</sub> | 9.5 · 9.5<br><sub>o 51% · u 49%</sub> | 10.4<br><sub>11,6,7,5,11</sub> | 9.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>2,3,0,6,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.2 | 1.5 | 23.4 |
| Terrence Shannon Jr. | 100% | 31.5<br><sub>26,24,20,30,30</sub> | 16.1<br><sub>15,17,8,14,12</sub> | 14.5 · 14.5<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>5,1,2,6,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.5<br><sub>2,5,3,4,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>3,2,0,0,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.1 | 1.9 | 23.5 |
| Bones Hyland | 99% | 22.9<br><sub>16,16,17,28,24</sub> | 13.2<br><sub>7,14,9,16,15</sub> | 13.5 · 13.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>0,2,1,4,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 3.8<br><sub>4,6,2,4,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>1,4,1,4,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.3 | 1.8 | 19.4 |
| Trey Lyles | 99% | 21.5<br><sub>12,24,23,23,21</sub> | 6.9<br><sub>3,9,9,5,9</sub> | 6.5 · 7.5<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>3,3,10,3,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.2<br><sub>1,2,1,2,2</sub> |  | 0.9<br><sub>1,0,3,1,1</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 0.6 | 0.3 | 0.7 | 12.7 |
| Joan Beringer | 98% | 17.5<br><sub>16,19,16,13,22</sub> | 5.4<br><sub>0,0,4,2,4</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 5.6<br><sub>4,4,5,4,6</sub> |  | 0.6<br><sub>0,0,1,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.6 | 0.7 | 11.6 |
| Zyon Pullin | 63% | 14.7<br><sub>-,2,-,5,19</sub> | 5.4<br><sub>-,4,-,0,7</sub> |  | 2.1<br><sub>-,2,-,0,4</sub> |  | 1.9<br><sub>-,1,-,0,3</sub> |  | 0.2<br><sub>-,0,-,0,0</sub> |  | 0.6 | 0.1 | 0.8 | 9.4 |
| Cody Williams | 38% | 7.0<br><sub>-,2,-,-,-</sub> | 0.1<br><sub>-,0,-,-,-</sub> |  | 1.0<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 1.4 |
| Rocco Zikarsky | 35% | 6.8<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.6 | 0.4 | 4.8 |
| Isaiah Evans | 38% | 6.0<br><sub>-,2,-,-,-</sub> | 2.6<br><sub>-,2,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.1 |
| Johni Broome | 36% | 5.7<br><sub>-,2,-,-,-</sub> | 2.2<br><sub>-,0,-,-,-</sub> |  | 1.4<br><sub>-,1,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.0 |

</details>

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija | 100% | 33.1<br><sub>36,30,36,37,15</sub> | 23.4<br><sub>20,31,33,26,7</sub> | 23.5 · 22.5<br><sub>o 51% · u 49%</sub> | 6.8<br><sub>9,3,12,7,7</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 5.5<br><sub>5,7,7,7,0</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>2,5,5,0,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.9 | 0.6 | 3.4 | 35.7 |
| Toumani Camara | 100% | 32.5<br><sub>35,29,31,31,33</sub> | 11.1<br><sub>6,5,8,20,6</sub> | 10.5 · 10.5<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>5,5,4,8,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>0,3,2,2,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>1,1,1,4,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.6 | 1.3 | 17.5 |
| Jrue Holiday | 99% | 32.5<br><sub>31,28,32,34,34</sub> | 15.6<br><sub>13,18,11,12,20</sub> | 13.5 · 13.5<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>9,2,6,4,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 4.9<br><sub>7,5,7,6,0</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>1,4,3,2,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.2 | 0.3 | 2.4 | 25.1 |
| Sidy Cissoko | 100% | 31.2<br><sub>23,24,30,30,36</sub> | 8.9<br><sub>11,5,16,4,18</sub> | 8.5 · 8.5<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>2,4,4,3,6</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>1,0,2,2,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.3<br><sub>3,1,4,0,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.6 | 1.2 | 15.0 |
| Donovan Clingan | 100% | 30.8<br><sub>31,29,21,31,36</sub> | 12.2<br><sub>22,15,5,10,11</sub> | 11.5 · 11.5<br><sub>o 49% · u 51%</sub> | 12.0<br><sub>13,18,8,12,13</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>4,5,2,2,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.1<br><sub>3,1,0,1,2</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 0.7 | 2.5 | 1.4 | 26.8 |
| Scoot Henderson | 99% | 30.1<br><sub>23,26,23,31,34</sub> | 14.5<br><sub>3,17,10,18,20</sub> | 13.5 · 12.5<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>1,3,5,6,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.9<br><sub>1,3,1,7,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>0,3,1,2,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.3 | 2.3 | 20.8 |
| Ja Morant | 100% | 29.9<br><sub>-,-,-,-,28</sub> | 20.5<br><sub>-,-,-,-,24</sub> | 17.5 · 17.5<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 6.6<br><sub>-,-,-,-,10</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.3 | 3.6 | 30.8 |
| Micah Potter | 63% | 13.6<br><sub>-,3,-,13,17</sub> | 5.4<br><sub>-,0,-,11,6</sub> |  | 3.7<br><sub>-,0,-,4,5</sub> |  | 0.7<br><sub>-,0,-,0,2</sub> |  | 0.6<br><sub>-,0,-,2,2</sub> |  | 0.3 | 0.3 | 0.6 | 9.9 |
| Jayson Kent | 67% | 12.1<br><sub>3,14,6,15,-</sub> | 3.9<br><sub>0,9,0,3,-</sub> |  | 1.7<br><sub>1,2,3,2,-</sub> |  | 0.5<br><sub>0,1,0,0,-</sub> |  | 0.5<br><sub>0,3,0,1,-</sub> |  | 0.5 | 0.1 | 0.5 | 6.0 |
| Branden Carlson | 84% | 8.9<br><sub>9,6,-,1,8</sub> | 2.4<br><sub>2,0,-,0,0</sub> |  | 2.1<br><sub>1,3,-,0,2</sub> |  | 0.4<br><sub>0,0,-,0,1</sub> |  | 0.1<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.4 | 0.4 | 4.9 |
| John Tonje | 52% | 6.8<br><sub>-,3,-,1,-</sub> | 2.7<br><sub>-,2,-,0,-</sub> |  | 1.4<br><sub>-,0,-,0,-</sub> |  | 0.7<br><sub>-,1,-,0,-</sub> |  | 0.2<br><sub>-,0,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.8 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-01/`._
