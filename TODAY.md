# NBA model · Mon 30 Nov 2026 (US date)

Updated **Tue 01 Dec, 02:11 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-11-30/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Derik Queen AST over 5.5 (6+) | NOP @ SAC | draftkings | 16.40 | 14.12 | 8.32 | 12.0% | 5.7% | 7.1% | +16.1% | +97.2% | 0.3% |
| Derik Queen PA over 24.5 (25+) | NOP @ SAC | draftkings | 9.90 | 9.08 | 6.01 | 16.6% | 9.4% | 11.0% | +9.0% | +64.6% | 0.2% |
| Zion Williamson AST over 5.5 (6+) | NOP @ SAC | draftkings | 8.20 | 7.72 | 5.38 | 18.6% | 11.4% | 13.0% | +6.3% | +52.4% | 0.2% |
| Derik Queen PA over 29.5 (30+) | NOP @ SAC | draftkings | 23.00 | 21.69 | 15.20 | 6.6% | 4.1% | 4.6% | +6.1% | +51.3% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| NOP @ SAC | Tue 01 Dec 14:00 | 114.4–113.2 | NOP 53% | 1.89 / 2.12 | SAC +1.5 | 227.5 | SAC +1.5 covers 50%; o232.5 39% |

### NOP @ SAC
Out: Zach LaVine (SAC), Jonathan Mogbo (SAC), Maxime Raynaud (SAC), Ben Simmons (SAC), Herbert Jones (NOP), Yves Missi (NOP), Trey Murphy III (NOP), Dejounte Murray (NOP)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keegan Murray PTS under 13.5 | NOP @ SAC | pointsbetau | 1.95 | 1.94 | 1.71 | 58.3% | 49.6% | 51.5% | +0.5% | +13.9% | 0.1% |

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jeremiah Fears | 99% | 35.0<br><sub>38,34,40,28,37</sub> | 19.6<br><sub>22,29,7,11,11</sub> | 18.5 · 18.5<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>7,5,7,1,2</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 6.3<br><sub>5,4,11,4,5</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>3,2,0,0,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.7 | 0.5 | 3.1 | 30.8 |
| Zion Williamson | 88% | 34.7<br><sub>37,-,40,31,-</sub> | 23.8<br><sub>22,-,25,25,-</sub> | 24.5 · 23.5<br><sub>o 49% · u 51%</sub> | 6.1<br><sub>6,-,4,7,-</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>7,-,0,5,-</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 0.2<br><sub>0,-,0,0,-</sub> |  | 1.5 | 0.6 | 2.4 | 33.6 |
| Saddiq Bey | 99% | 34.1<br><sub>37,32,40,25,31</sub> | 16.8<br><sub>21,2,21,8,6</sub> | 15.5 · 17.5<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>6,5,4,6,7</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>3,2,3,3,5</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>4,0,2,0,0</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.0 | 0.2 | 1.1 | 25.2 |
| Derik Queen | 99% | 28.9<br><sub>18,35,21,16,31</sub> | 14.6<br><sub>11,15,11,11,22</sub> | 12.5 · 13.5<br><sub>o 52% · u 48%</sub> | 8.7<br><sub>7,15,9,8,12</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 3.2<br><sub>3,0,2,2,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.6<br><sub>0,0,0,0,2</sub> |  | 1.3 | 1.0 | 2.3 | 26.4 |
| Jordan Poole | 91% | 28.0<br><sub>13,31,27,23,24</sub> | 16.1<br><sub>6,25,28,16,23</sub> | 13.5 · 14.5<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>0,3,0,5,1</sub> |  | 3.6<br><sub>1,2,3,2,0</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 2.7<br><sub>2,3,6,3,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.9 | 0.3 | 1.6 | 22.3 |
| Trendon Watford | 88% | 23.7<br><sub>-,-,-,18,24</sub> | 8.2<br><sub>-,-,-,0,10</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>-,-,-,6,3</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>-,-,-,3,1</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.8 | 0.5 | 1.3 | 15.1 |
| Bennedict Mathurin | 98% | 18.4<br><sub>-,-,-,-,-</sub> | 8.2<br><sub>-,-,-,-,-</sub> |  | 3.1<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 1.0 | 12.8 |
| Jaron Pierre Jr. | 72% | 18.1<br><sub>4,25,-,-,-</sub> | 7.5<br><sub>3,6,-,-,-</sub> |  | 2.6<br><sub>2,5,-,-,-</sub> |  | 1.4<br><sub>0,0,-,-,-</sub> |  | 1.1<br><sub>1,2,-,-,-</sub> |  | 0.6 | 0.2 | 0.7 | 11.4 |
| Karlo Matkovic | 84% | 18.0<br><sub>8,15,13,-,4</sub> | 6.1<br><sub>0,3,5,-,0</sub> |  | 3.9<br><sub>2,3,4,-,0</sub> |  | 1.0<br><sub>0,0,1,-,0</sub> |  | 0.7<br><sub>0,1,1,-,0</sub> |  | 0.6 | 0.7 | 0.6 | 11.0 |
| Bryce McGowens | 67% | 14.6<br><sub>-,-,6,-,11</sub> | 4.8<br><sub>-,-,2,-,3</sub> |  | 1.8<br><sub>-,-,1,-,3</sub> |  | 1.0<br><sub>-,-,1,-,1</sub> |  | 0.4<br><sub>-,-,0,-,0</sub> |  | 0.7 | 0.2 | 0.5 | 7.6 |
| DeAndre Jordan | 30% | 14.1<br><sub>-,-,-,-,-</sub> | 4.2<br><sub>-,-,-,-,-</sub> |  | 5.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.6 | 0.6 | 10.5 |
| AJ Johnson | 38% | 11.1<br><sub>-,8,-,-,-</sub> | 3.4<br><sub>-,0,-,-,-</sub> |  | 1.3<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.5 |

</details>

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 37.5<br><sub>36,40,33,37,38</sub> | 26.9<br><sub>18,21,12,22,31</sub> | 26.5 · 25.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>1,6,1,4,6</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 7.7<br><sub>12,8,4,9,5</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>2,2,0,3,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.3 | 4.0 | 38.2 |
| De'Andre Hunter | 91% | 34.8<br><sub>37,41,38,39,30</sub> | 16.3<br><sub>30,20,15,15,4</sub> | 16.5 · 15.5<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>6,6,7,7,3</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>2,2,8,3,1</sub> |  | 2.1<br><sub>5,2,1,3,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.8 | 0.3 | 1.7 | 23.9 |
| Domantas Sabonis | 99% | 33.2<br><sub>38,32,30,37,31</sub> | 16.9<br><sub>19,15,20,27,14</sub> | 15.5 · 15.5<br><sub>o 51% · u 49%</sub> | 14.0<br><sub>16,17,12,10,19</sub> | 12.5<br><sub>o 54% · u 46%</sub> | 5.8<br><sub>1,4,8,6,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 0.3<br><sub>1,0,0,1,0</sub> |  | 0.8 | 0.3 | 2.8 | 36.8 |
| Keegan Murray | 98% | 32.9<br><sub>40,40,39,42,18</sub> | 13.1<br><sub>13,15,14,18,2</sub> | 14.5 · 13.5<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>7,12,2,4,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>4,0,1,2,0</sub> |  | 1.6<br><sub>2,0,2,2,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 1.1 | 1.1 | 20.3 |
| Emanuel Sharp | 99% | 22.1<br><sub>10,16,13,25,28</sub> | 7.1<br><sub>3,3,0,9,9</sub> | 7.5 · 7.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>0,0,1,2,2</sub> |  | 1.4<br><sub>1,0,2,3,2</sub> |  | 1.2<br><sub>1,1,0,3,2</sub> |  | 0.9 | 0.2 | 0.9 | 10.3 |
| Malik Monk | 99% | 21.6<br><sub>12,10,16,13,27</sub> | 11.8<br><sub>2,3,15,5,15</sub> | 10.5 · 10.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>0,0,3,0,3</sub> |  | 4.0<br><sub>3,1,4,4,1</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>0,0,4,0,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.7 | 0.4 | 1.8 | 17.7 |
| Precious Achiuwa | 99% | 20.9<br><sub>-,22,10,17,20</sub> | 9.7<br><sub>-,5,9,11,18</sub> | 8.5 · 7.5<br><sub>o 51% · u 49%</sub> | 5.8<br><sub>-,7,3,4,4</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.2<br><sub>-,1,0,2,1</sub> |  | 0.3<br><sub>-,0,0,1,1</sub> |  | 0.8 | 0.8 | 1.0 | 16.7 |
| Leaky Black | 93% | 18.3<br><sub>19,4,13,20,19</sub> | 4.3<br><sub>0,2,3,3,0</sub> |  | 3.4<br><sub>3,0,3,4,5</sub> |  | 1.3<br><sub>1,0,3,2,1</sub> |  | 0.6<br><sub>0,0,1,1,0</sub> |  | 0.9 | 0.5 | 0.5 | 9.0 |
| Dylan Cardwell | 98% | 15.4<br><sub>10,6,11,9,16</sub> | 4.5<br><sub>0,0,0,0,2</sub> |  | 5.7<br><sub>4,1,7,3,4</sub> |  | 1.1<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.4 | 0.8 | 11.3 |
| Gabe Vincent | 71% | 13.5<br><sub>-,-,3,-,13</sub> | 4.1<br><sub>-,-,0,-,3</sub> |  | 1.3<br><sub>-,-,0,-,1</sub> |  | 1.1<br><sub>-,-,0,-,0</sub> |  | 0.6<br><sub>-,-,0,-,1</sub> |  | 0.5 | 0.2 | 0.5 | 6.6 |
| Daeqwon Plowden | 52% | 9.9<br><sub>-,-,1,-,-</sub> | 4.2<br><sub>-,-,1,-,-</sub> |  | 1.1<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 5.9 |
| Alex Karaban | 52% | 8.0<br><sub>-,-,1,2,-</sub> | 1.5<br><sub>-,-,0,0,-</sub> |  | 1.4<br><sub>-,-,0,1,-</sub> |  | 0.4<br><sub>-,-,0,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.3 |
| Mason Plumlee | 30% | 7.2<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 5.2 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-11-30/`._
