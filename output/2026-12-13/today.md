# NBA model · Sun 13 Dec 2026 (US date)

Updated **Mon 14 Dec, 01:09 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-13/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Precious Achiuwa PTS over 11.5 (12+) | NOP @ SAC | draftkings | 2.84 | 2.67 | 3.44 | 29.0% | 39.8% | 37.4% | +6.2% | -17.5% | 0.8% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Saddiq Bey PRA over 29.5 (30+) | NOP @ SAC | draftkings | 8.60 | 8.10 | 5.73 | 17.4% | 10.9% | 12.3% | +6.1% | +50.0% | 0.2% |
| Jeremiah Fears PRA over 39.5 (40+) | NOP @ SAC | draftkings | 18.60 | 17.70 | 12.78 | 7.8% | 5.0% | 5.7% | +5.1% | +45.6% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| NOP @ SAC | Mon 14 Dec 13:00 | 115.6–112.6 | NOP 58% | 1.71 / 2.40 | SAC +3.5 | 228.5 | SAC +5.5 covers 57%; o231.5 43% |

### NOP @ SAC
Out: Jonathan Mogbo (SAC), Keegan Murray (SAC), Ben Simmons (SAC), Bennedict Mathurin (NOP), Karlo Matkovic (NOP), Jaron Pierre Jr. (NOP)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Precious Achiuwa PTS over 11.5 (12+) | NOP @ SAC | draftkings | 2.84 | 2.67 | 3.44 | 29.0% | 39.8% | 37.4% | +6.2% | -17.5% | 0.8% |
| Saddiq Bey PTS over 12.5 (13+) | NOP @ SAC | pointsbetau | 2.00 | 1.96 | 1.65 | 60.5% | 48.3% | 51.0% | +2.1% | +21.1% | 0.5% |
| Precious Achiuwa PTS under 10.5 | NOP @ SAC | pointsbetau | 1.90 | 1.88 | 1.55 | 64.5% | 50.1% | 53.3% | +1.4% | +22.6% | 0.4% |
| Zion Williamson PTS under 23.5 | NOP @ SAC | draftkings | 1.94 | 1.93 | 1.77 | 56.4% | 50.5% | 51.8% | +0.8% | +9.7% | 0.2% |

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson | 91% | 33.2<br><sub>-,38,35,32,39</sub> | 23.2<br><sub>-,34,18,29,31</sub> | 23.5 · 23.5<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>-,12,5,9,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>-,5,5,3,6</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 0.5<br><sub>-,2,0,2,1</sub> |  | 1.3 | 0.8 | 2.4 | 33.0 |
| Saddiq Bey | 99% | 30.0<br><sub>31,29,32,27,32</sub> | 15.1<br><sub>6,12,20,7,11</sub> | 12.5 · 12.5<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>7,3,4,3,5</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 2.6<br><sub>5,0,3,4,2</sub> |  | 2.1<br><sub>0,2,3,2,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.2 | 1.0 | 22.3 |
| Michael Porter Jr. | 96% | 30.0<br><sub>37,38,41,32,42</sub> | 17.3<br><sub>23,24,35,21,21</sub> | 19.5 · –<br><sub>o 44% · u 56%</sub> | 5.9<br><sub>7,8,6,6,13</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>3,5,2,1,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 2.5<br><sub>4,6,6,5,3</sub> | 3.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.3 | 1.8 | 25.3 |
| Jeremiah Fears | 99% | 29.9<br><sub>37,37,34,25,24</sub> | 16.6<br><sub>11,21,20,14,4</sub> | 14.5 · 14.5<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>2,3,7,4,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 5.3<br><sub>5,6,10,3,2</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.3<br><sub>1,0,0,2,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.3 | 0.5 | 2.5 | 26.1 |
| Jalen Green | 99% | 28.3<br><sub>-,-,-,28,31</sub> | 15.3<br><sub>-,-,-,19,12</sub> | 15.5 · 14.5<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>-,-,-,2,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>-,-,-,1,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>-,-,-,3,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.3 | 2.1 | 22.1 |
| Herbert Jones | 99% | 24.9<br><sub>32,-,-,15,29</sub> | 6.6<br><sub>2,-,-,3,3</sub> |  | 3.0<br><sub>5,-,-,3,3</sub> |  | 2.0<br><sub>2,-,-,1,1</sub> |  | 0.9<br><sub>0,-,-,1,1</sub> |  | 1.4 | 0.4 | 1.2 | 11.6 |
| Derik Queen | 99% | 21.3<br><sub>31,19,20,15,24</sub> | 11.1<br><sub>22,7,12,7,14</sub> | 10.5 · 10.5<br><sub>o 49% · u 51%</sub> | 6.5<br><sub>12,4,10,4,5</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>1,3,1,2,1</sub> |  | 0.5<br><sub>2,1,0,0,0</sub> |  | 1.0 | 1.0 | 2.0 | 19.9 |
| Yves Missi | 98% | 17.4<br><sub>12,-,17,13,20</sub> | 4.7<br><sub>2,-,2,2,7</sub> | 4.5 · 4.5<br><sub>o 50% · u 50%</sub> | 6.0<br><sub>5,-,9,5,5</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 0.9<br><sub>0,-,1,0,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.3 | 1.1 | 0.7 | 11.6 |
| Trendon Watford | 91% | 15.4<br><sub>24,22,18,18,14</sub> | 5.1<br><sub>10,7,2,3,4</sub> |  | 3.0<br><sub>3,6,4,5,0</sub> |  | 1.4<br><sub>1,2,1,2,0</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.5 | 0.4 | 0.9 | 9.5 |
| Bryce McGowens | 66% | 11.4<br><sub>11,34,31,15,-</sub> | 4.5<br><sub>3,18,22,10,-</sub> |  | 1.3<br><sub>3,2,6,1,-</sub> |  | 0.8<br><sub>1,2,3,0,-</sub> |  | 0.4<br><sub>0,4,3,2,-</sub> |  | 0.5 | 0.2 | 0.4 | 6.6 |
| DeAndre Jordan | 35% | 9.1<br><sub>-,26,-,-,-</sub> | 2.5<br><sub>-,3,-,-,-</sub> |  | 3.7<br><sub>-,11,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.4 | 0.5 | 6.8 |
| Terance Mann | 52% | 8.5<br><sub>-,-,-,5,-</sub> | 2.1<br><sub>-,-,-,2,-</sub> |  | 1.1<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.0 |

</details>

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 37.1<br><sub>38,40,34,37,41</sub> | 26.1<br><sub>31,32,23,22,29</sub> | 25.5 · 25.5<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>6,2,3,3,8</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 7.3<br><sub>5,7,4,5,7</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>2,2,4,2,4</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.3 | 3.6 | 37.1 |
| De'Andre Hunter | 96% | 34.5<br><sub>30,36,35,37,37</sub> | 16.0<br><sub>4,7,9,26,25</sub> | 15.5 · 15.5<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>3,1,2,10,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>1,3,2,4,1</sub> |  | 2.0<br><sub>0,0,1,3,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.2 | 1.7 | 23.5 |
| Domantas Sabonis | 99% | 31.1<br><sub>31,16,33,30,29</sub> | 15.2<br><sub>14,6,21,8,5</sub> | 14.5 · 14.5<br><sub>o 49% · u 51%</sub> | 13.2<br><sub>19,7,11,13,13</sub> | 11.5<br><sub>o 56% · u 44%</sub> | 5.2<br><sub>3,2,6,4,1</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.3 | 2.5 | 33.5 |
| Zach LaVine | 88% | 29.4<br><sub>-,-,-,-,-</sub> | 17.6<br><sub>-,-,-,-,-</sub> | 15.5 · 15.5<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.7<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.6<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.8 | 0.3 | 2.0 | 23.4 |
| Precious Achiuwa | 99% | 22.0<br><sub>20,35,7,30,20</sub> | 9.4<br><sub>18,14,2,9,9</sub> | 9.5 · 10.5<br><sub>o 47% · u 53%</sub> | 6.2<br><sub>4,8,2,5,7</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>1,4,0,2,1</sub> |  | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.0 | 16.9 |
| Maxime Raynaud | 98% | 18.3<br><sub>-,-,11,15,19</sub> | 9.4<br><sub>-,-,6,4,11</sub> | 7.5 · 8.5<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>-,-,2,2,3</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>-,-,2,5,2</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.4 | 1.0 | 16.0 |
| Leaky Black | 97% | 16.8<br><sub>19,9,22,16,15</sub> | 4.1<br><sub>0,2,9,4,2</sub> |  | 2.9<br><sub>5,2,4,1,2</sub> |  | 1.2<br><sub>1,1,2,0,0</sub> |  | 0.5<br><sub>0,0,1,0,0</sub> |  | 1.1 | 0.5 | 0.4 | 8.1 |
| Malik Monk | 63% | 15.7<br><sub>27,-,-,-,12</sub> | 8.4<br><sub>15,-,-,-,4</sub> |  | 1.4<br><sub>3,-,-,-,1</sub> |  | 2.8<br><sub>1,-,-,-,1</sub> |  | 1.0<br><sub>3,-,-,-,0</sub> |  | 0.5 | 0.3 | 1.2 | 12.6 |
| Gabe Vincent | 88% | 14.3<br><sub>13,14,14,15,17</sub> | 5.6<br><sub>3,12,6,9,0</sub> |  | 1.1<br><sub>1,1,0,0,0</sub> |  | 1.4<br><sub>0,0,1,5,3</sub> |  | 0.8<br><sub>1,3,2,1,0</sub> |  | 0.6 | 0.1 | 0.7 | 8.1 |
| Emanuel Sharp | 99% | 13.9<br><sub>28,12,29,9,11</sub> | 4.9<br><sub>9,6,17,0,9</sub> |  | 1.1<br><sub>2,0,4,1,1</sub> |  | 0.8<br><sub>2,0,1,0,0</sub> |  | 0.6<br><sub>2,2,3,0,1</sub> |  | 0.7 | 0.2 | 0.6 | 6.8 |
| Dylan Cardwell | 76% | 11.2<br><sub>16,30,6,3,-</sub> | 3.1<br><sub>2,10,0,0,-</sub> |  | 4.3<br><sub>4,10,1,1,-</sub> |  | 0.7<br><sub>0,0,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.4 | 0.9 | 0.5 | 8.0 |
| Daeqwon Plowden | 58% | 9.7<br><sub>-,14,19,13,-</sub> | 3.6<br><sub>-,2,2,3,-</sub> |  | 1.1<br><sub>-,1,3,1,-</sub> |  | 0.5<br><sub>-,1,1,0,-</sub> |  | 0.5<br><sub>-,0,0,1,-</sub> |  | 0.3 | 0.1 | 0.3 | 5.2 |
| Alex Karaban | 47% | 6.6<br><sub>-,-,-,-,-</sub> | 1.1<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.4 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-13/`._
