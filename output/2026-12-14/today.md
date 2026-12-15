# NBA model · Mon 14 Dec 2026 (US date)

Updated **Tue 15 Dec, 01:23 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-14/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Green PTS under 13.5 | NOP @ LAL | pointsbetau | 2.10 | 1.99 | 1.74 | 57.3% | 48.1% | 50.3% | +5.6% | +20.4% | 1.3% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves PTS over 49.5 (50+) | NOP @ LAL | draftkings | 26.00 | 24.04 | 16.67 | 6.0% | 3.6% | 4.2% | +8.2% | +55.9% | 0.1% |
| Austin Reaves PRA over 59.5 (60+) | NOP @ LAL | draftkings | 18.20 | 16.86 | 11.77 | 8.5% | 5.1% | 5.9% | +7.9% | +54.7% | 0.1% |
| Austin Reaves PTS over 44.5 (45+) | NOP @ LAL | draftkings | 13.80 | 12.95 | 9.26 | 10.8% | 6.8% | 7.7% | +6.6% | +49.0% | 0.1% |
| Austin Reaves PRA over 54.5 (55+) | NOP @ LAL | draftkings | 10.00 | 9.52 | 7.02 | 14.2% | 9.3% | 10.5% | +5.0% | +42.4% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| NOP @ LAL | Tue 15 Dec 14:00 | 111.7–119.9 | NOP 29% | 3.50 / 1.40 | LAL -8.5 | 231.5 | LAL -7.5 covers 52%; o225.5 63% |

### NOP @ LAL
Out: Luka Doncic (LAL), Bennedict Mathurin (NOP), Karlo Matkovic (NOP), Jaron Pierre Jr. (NOP)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Green PTS under 13.5 | NOP @ LAL | pointsbetau | 2.10 | 1.99 | 1.74 | 57.3% | 48.1% | 50.3% | +5.6% | +20.4% | 1.3% |
| Michael Porter Jr. PTS under 20.5 | NOP @ LAL | draftkings | 1.93 | 1.90 | 1.74 | 57.6% | 51.3% | 52.8% | +1.6% | +10.9% | 0.4% |
| Collin Sexton PTS under 14.5 | NOP @ LAL | draftkings | 1.94 | 1.91 | 1.68 | 59.6% | 50.0% | 52.3% | +1.6% | +15.8% | 0.4% |
| Saddiq Bey PTS over 10.5 (11+) | NOP @ LAL | sportsbet | 1.90 | 1.88 | 1.64 | 60.8% | 51.0% | 53.3% | +1.4% | +15.6% | 0.4% |
| Zion Williamson PTS under 21.5 | NOP @ LAL | sportsbet | 1.96 | 1.94 | 1.73 | 57.9% | 49.6% | 51.5% | +1.1% | +13.5% | 0.3% |
| Yves Missi PTS over 4.5 (5+) | NOP @ LAL | pointsbetau | 2.05 | 2.04 | 1.89 | 52.9% | 47.9% | 49.1% | +0.6% | +8.5% | 0.1% |

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Michael Porter Jr. | 97% | 34.4<br><sub>-,-,-,42,34</sub> | 20.0<br><sub>-,-,-,21,28</sub> | 20.5 · 20.5<br><sub>o 47% · u 53%</sub> | 6.7<br><sub>-,-,-,13,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>-,-,-,2,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.7<br><sub>-,-,-,3,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.3 | 2.4 | 28.8 |
| Zion Williamson | 93% | 32.8<br><sub>38,35,32,39,35</sub> | 20.9<br><sub>34,18,29,31,23</sub> | 21.5 · 21.5<br><sub>o 48% · u 52%</sub> | 5.6<br><sub>12,5,9,5,3</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>5,5,3,6,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.5<br><sub>2,0,2,1,0</sub> |  | 1.4 | 0.7 | 2.7 | 29.8 |
| Jeremiah Fears | 99% | 28.9<br><sub>37,34,25,24,23</sub> | 14.2<br><sub>21,20,14,4,12</sub> | 13.5 · 13.5<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>3,7,4,2,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 4.9<br><sub>6,10,3,2,4</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.2<br><sub>0,0,2,0,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.3 | 0.4 | 2.6 | 23.0 |
| Jalen Green | 99% | 27.4<br><sub>-,-,28,31,26</sub> | 13.2<br><sub>-,-,19,12,4</sub> | 14.5 · 14.5<br><sub>o 46% · u 54%</sub> | 3.3<br><sub>-,-,2,4,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.8<br><sub>-,-,1,4,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.5<br><sub>-,-,3,2,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.2 | 2.1 | 19.3 |
| Saddiq Bey | 99% | 27.2<br><sub>29,32,27,32,16</sub> | 12.9<br><sub>12,20,7,11,7</sub> | 10.5 · 10.5<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>3,4,3,5,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>0,3,4,2,2</sub> |  | 1.7<br><sub>2,3,2,3,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.2 | 1.0 | 19.1 |
| Herbert Jones | 99% | 23.5<br><sub>-,-,15,29,24</sub> | 6.8<br><sub>-,-,3,3,8</sub> |  | 2.7<br><sub>-,-,3,3,3</sub> |  | 1.9<br><sub>-,-,1,1,1</sub> |  | 0.8<br><sub>-,-,1,1,1</sub> |  | 1.3 | 0.3 | 1.1 | 11.4 |
| Derik Queen | 99% | 22.3<br><sub>19,20,15,24,28</sub> | 11.1<br><sub>7,12,7,14,14</sub> | 9.5 · 9.5<br><sub>o 51% · u 49%</sub> | 6.8<br><sub>4,10,4,5,10</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>3,1,2,1,5</sub> |  | 0.4<br><sub>1,0,0,0,0</sub> |  | 1.0 | 0.8 | 2.2 | 20.0 |
| Yves Missi | 98% | 18.2<br><sub>-,17,13,20,19</sub> | 5.3<br><sub>-,2,2,7,8</sub> | 4.5 · 4.5<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>-,9,5,5,10</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 0.9<br><sub>-,1,0,0,2</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.8 | 12.5 |
| Bryce McGowens | 71% | 17.3<br><sub>34,31,15,-,23</sub> | 6.5<br><sub>18,22,10,-,13</sub> |  | 1.9<br><sub>2,6,1,-,2</sub> |  | 1.1<br><sub>2,3,0,-,3</sub> |  | 0.7<br><sub>4,3,2,-,2</sub> |  | 0.8 | 0.2 | 0.7 | 9.5 |
| Trendon Watford | 93% | 13.5<br><sub>22,18,18,14,11</sub> | 4.3<br><sub>7,2,3,4,5</sub> |  | 2.6<br><sub>6,4,5,0,3</sub> |  | 1.1<br><sub>2,1,2,0,1</sub> |  | 0.2<br><sub>1,0,0,0,1</sub> |  | 0.4 | 0.3 | 0.9 | 8.1 |
| DeAndre Jordan | 26% | 9.2<br><sub>26,-,-,-,-</sub> | 2.4<br><sub>3,-,-,-,-</sub> |  | 3.6<br><sub>11,-,-,-,-</sub> |  | 0.5<br><sub>1,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 6.5 |
| Terance Mann | 48% | 8.1<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.9 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves | 99% | 37.5<br><sub>37,40,38,39,35</sub> | 29.9<br><sub>27,18,19,26,34</sub> | 29.5 · 29.5<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>8,0,4,5,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 6.7<br><sub>6,4,4,6,7</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>3,3,2,2,0</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.5 | 4.0 | 41.0 |
| Walker Kessler | 99% | 33.3<br><sub>35,32,32,33,35</sub> | 14.7<br><sub>11,10,11,6,12</sub> | 13.5 · 13.5<br><sub>o 51% · u 49%</sub> | 13.4<br><sub>16,12,10,11,12</sub> | 12.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>2,1,0,6,4</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.0 | 2.3 | 2.0 | 30.5 |
| Quentin Grimes | 99% | 33.0<br><sub>24,22,32,21,39</sub> | 17.2<br><sub>7,6,14,14,24</sub> | 17.5 · 17.5<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>1,1,2,1,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.1<br><sub>0,4,4,2,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>1,1,2,2,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.4 | 2.2 | 24.8 |
| Jake LaRavia | 99% | 25.7<br><sub>26,25,19,21,24</sub> | 7.2<br><sub>5,5,2,11,2</sub> | 7.5 · 6.5<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>6,7,4,2,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>2,2,2,1,3</sub> |  | 0.7<br><sub>1,1,0,2,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 1.3 | 0.6 | 1.1 | 14.2 |
| Matisse Thybulle | 99% | 25.0<br><sub>23,22,11,25,26</sub> | 8.2<br><sub>3,14,2,3,10</sub> | 6.5 · 7.5<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>2,4,1,3,5</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>0,0,0,2,3</sub> |  | 1.3<br><sub>1,2,0,1,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 2.2 | 0.8 | 1.2 | 12.8 |
| Ziaire Williams | 99% | 22.5<br><sub>20,17,25,26,21</sub> | 9.9<br><sub>5,7,20,17,5</sub> | 8.5 · 8.5<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>4,5,4,3,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>0,0,1,2,0</sub> |  | 1.4<br><sub>1,1,5,5,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.3 | 1.1 | 14.3 |
| Collin Sexton | 99% | 20.2<br><sub>15,10,12,11,20</sub> | 13.8<br><sub>6,2,9,7,16</sub> | 14.5 · 14.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>2,2,3,1,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.7<br><sub>1,0,2,0,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.4<br><sub>0,0,0,1,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.2 | 1.9 | 18.7 |
| Sandro Mamukelashvili | 99% | 19.4<br><sub>16,28,17,14,17</sub> | 9.4<br><sub>1,17,7,6,10</sub> | 9.5 · 9.5<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>2,6,2,6,1</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>2,2,1,0,0</sub> |  | 1.1<br><sub>0,5,1,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.7 | 0.5 | 0.8 | 15.4 |
| Jarred Vanderbilt | 76% | 11.7<br><sub>9,8,9,9,-</sub> | 2.8<br><sub>0,0,0,0,-</sub> |  | 3.4<br><sub>1,3,3,0,-</sub> |  | 1.0<br><sub>0,0,0,1,-</sub> |  | 0.1<br><sub>0,0,0,0,-</sub> |  | 0.6 | 0.2 | 0.5 | 7.2 |
| Carson Cooper | 48% | 11.6<br><sub>-,-,-,-,13</sub> | 3.8<br><sub>-,-,-,-,4</sub> |  | 3.7<br><sub>-,-,-,-,4</sub> |  | 1.9<br><sub>-,-,-,-,4</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.3 | 0.7 | 9.4 |
| Cameron Carr | 38% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.2 |
| Kevon Looney | 16% | 8.6<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 3.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.3 | 5.9 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Arthur Kaluma | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Adou Thiero | 63% | 8.4<br><sub>-,-,6,4,9</sub> | 2.5<br><sub>-,-,0,0,2</sub> |  | 2.0<br><sub>-,-,0,1,2</sub> |  | 0.7<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.3 | 0.5 | 5.2 |
| Jaden Hardy | 23% | 7.6<br><sub>-,-,-,-,-</sub> | 4.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.7 |
| Chris Manon | 52% | 6.3<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 3.5 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-14/`._
