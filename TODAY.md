# NBA model · Sat 12 Dec 2026 (US date)

Updated **Sun 13 Dec, 02:11 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-12/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ja Morant PTS over 34.5 (35+) | ATL @ POR | draftkings | 20.60 | 18.25 | 11.41 | 8.8% | 4.5% | 5.5% | +13.0% | +80.6% | 0.2% |
| Ja Morant PA over 39.5 (40+) | ATL @ POR | draftkings | 14.00 | 12.41 | 7.77 | 12.9% | 6.7% | 8.1% | +12.9% | +80.2% | 0.2% |
| Robert Williams III REB over 11.5 (12+) | ATL @ POR | draftkings | 10.80 | 9.59 | 6.03 | 16.6% | 8.6% | 10.4% | +12.6% | +79.0% | 0.3% |
| Ja Morant PRA over 44.5 (45+) | ATL @ POR | draftkings | 15.20 | 13.59 | 8.64 | 11.6% | 6.2% | 7.4% | +11.9% | +75.9% | 0.2% |
| Robert Williams III REB over 13.5 (14+) | ATL @ POR | draftkings | 21.00 | 18.76 | 11.94 | 8.4% | 4.5% | 5.3% | +11.9% | +75.8% | 0.1% |
| Jalen Johnson STL over 2.5 (3+) | ATL @ POR | draftkings | 8.70 | 7.81 | 5.01 | 20.0% | 10.7% | 12.8% | +11.4% | +73.6% | 0.4% |
| Onyeka Okongwu STL over 2.5 (3+) | ATL @ POR | draftkings | 9.20 | 8.45 | 5.65 | 17.7% | 10.2% | 11.8% | +9.0% | +62.7% | 0.3% |
| Ja Morant PTS over 29.5 (30+) | ATL @ POR | draftkings | 9.00 | 8.33 | 5.68 | 17.6% | 10.4% | 12.0% | +8.0% | +58.4% | 0.2% |
| Robert Williams III REB over 9.5 (10+) | ATL @ POR | draftkings | 5.23 | 4.88 | 3.39 | 29.5% | 17.9% | 20.5% | +7.1% | +54.5% | 0.4% |
| Jalen Johnson STL over 3.5 (4+) | ATL @ POR | draftkings | 20.40 | 19.16 | 13.44 | 7.4% | 4.6% | 5.2% | +6.5% | +51.8% | 0.1% |
| Ja Morant PRA over 39.5 (40+) | ATL @ POR | draftkings | 7.10 | 6.70 | 4.75 | 21.1% | 13.2% | 14.9% | +6.0% | +49.6% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| ATL @ POR | Sun 13 Dec 14:00 | 112.6–112.3 | ATL 51% | 1.96 / 2.05 | POR +0.5 | 224.5 | POR -1.5 covers 46%; o227.5 44% |

### ATL @ POR
Out: Jrue Holiday (POR), Vit Krejci (POR), Damian Lillard (POR), Shaedon Sharpe (POR), Luguentz Dort (ATL), Mouhamed Gueye (ATL), CJ McCollum (ATL), Asa Newell (ATL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Corey Kispert PTS under 9.5 | ATL @ POR | betright | 2.00 | 1.96 | 1.69 | 59.2% | 48.8% | 51.1% | +2.2% | +18.3% | 0.5% |
| Nickeil Alexander-Walker PTS under 20.5 | ATL @ POR | betright | 1.94 | 1.94 | 1.87 | 53.6% | 50.9% | 51.5% | +0.1% | +4.1% | 0.0% |

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Johnson | 99% | 36.8<br><sub>29,37,34,34,37</sub> | 22.7<br><sub>26,29,26,23,14</sub> | 22.5 · 21.5<br><sub>o 51% · u 49%</sub> | 9.6<br><sub>12,9,8,9,7</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 6.2<br><sub>7,7,4,6,4</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>1,2,1,0,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.5 | 0.5 | 3.5 | 38.5 |
| Dyson Daniels | 99% | 36.3<br><sub>29,35,36,38,36</sub> | 11.8<br><sub>17,0,16,17,11</sub> | 10.5 · 10.5<br><sub>o 53% · u 47%</sub> | 8.2<br><sub>9,10,7,10,10</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 5.4<br><sub>6,5,6,3,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 0.7<br><sub>4,0,0,1,0</sub> | 0.5<br><sub>o 42% · u 58%</sub> | 3.0 | 0.5 | 2.0 | 25.4 |
| Nickeil Alexander-Walker | 99% | 35.0<br><sub>27,31,32,31,36</sub> | 20.8<br><sub>19,17,9,21,20</sub> | 19.5 · 20.5<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>2,2,2,3,6</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>2,3,3,2,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>3,2,0,3,1</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.3 | 0.5 | 2.3 | 27.5 |
| Onyeka Okongwu | 99% | 34.5<br><sub>27,34,31,28,37</sub> | 15.6<br><sub>11,15,11,10,19</sub> | 14.5 · 13.5<br><sub>o 53% · u 47%</sub> | 8.6<br><sub>8,10,3,4,14</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.7<br><sub>5,2,1,2,8</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>2,1,1,0,5</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.4 | 1.1 | 1.7 | 26.9 |
| Aaron Wiggins | 99% | 30.8<br><sub>22,21,26,31,34</sub> | 15.9<br><sub>15,11,16,18,16</sub> | 14.5 · 14.5<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>1,3,4,7,0</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>4,1,1,3,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.5<br><sub>3,2,3,2,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.4 | 1.7 | 21.8 |
| Kingston Flemings | 88% | 27.0<br><sub>30,21,25,31,25</sub> | 8.3<br><sub>4,2,11,4,5</sub> | 7.5 · 7.5<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>2,4,5,6,0</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 4.0<br><sub>7,3,4,9,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 0.6<br><sub>0,0,0,0,1</sub> | 0.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.3 | 2.1 | 15.5 |
| Corey Kispert | 91% | 18.4<br><sub>19,14,15,19,24</sub> | 9.1<br><sub>12,3,16,7,11</sub> | 10.5 · 9.5<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>10,0,2,6,8</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.2<br><sub>3,1,0,1,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>2,1,4,1,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.3 | 0.2 | 0.8 | 13.2 |
| Zuby Ejiofor | 93% | 14.9<br><sub>21,14,17,20,11</sub> | 4.7<br><sub>10,6,7,2,1</sub> |  | 3.2<br><sub>5,5,5,4,1</sub> |  | 1.2<br><sub>1,1,4,3,0</sub> |  | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.5 | 0.3 | 0.6 | 9.1 |
| Jock Landale | 48% | 13.6<br><sub>-,-,-,4,-</sub> | 6.3<br><sub>-,-,-,2,-</sub> |  | 3.4<br><sub>-,-,-,0,-</sub> |  | 1.1<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.4 | 0.7 | 10.8 |
| Jalen Wilson | 26% | 10.1<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.4 |
| RayJ Dennis | 38% | 8.4<br><sub>4,-,-,-,-</sub> | 3.4<br><sub>0,-,-,-,-</sub> |  | 1.2<br><sub>0,-,-,-,-</sub> |  | 1.3<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 5.9 |
| Dorian Finney-Smith | 35% | 6.6<br><sub>4,-,-,-,-</sub> | 1.6<br><sub>2,-,-,-,-</sub> |  | 1.0<br><sub>1,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.0 |

</details>

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija | 91% | 34.5<br><sub>15,35,33,39,33</sub> | 24.9<br><sub>7,20,27,23,27</sub> | 25.5 · 25.5<br><sub>o 48% · u 52%</sub> | 7.5<br><sub>7,15,8,9,9</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 6.4<br><sub>0,7,10,5,4</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>0,0,3,4,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.6 | 4.2 | 38.8 |
| Toumani Camara | 99% | 34.0<br><sub>33,38,34,37,32</sub> | 13.4<br><sub>6,26,18,5,17</sub> | 12.5 · 13.5<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>5,4,8,6,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>1,0,1,3,3</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>0,6,4,1,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.3 | 0.6 | 1.7 | 20.4 |
| Ja Morant | 76% | 31.8<br><sub>28,29,26,33,32</sub> | 21.4<br><sub>24,12,14,26,12</sub> | 19.5 · 18.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>3,4,1,3,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 6.4<br><sub>10,3,4,1,0</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>2,1,2,4,0</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.3 | 3.8 | 31.4 |
| Scoot Henderson | 99% | 30.6<br><sub>34,28,33,34,21</sub> | 15.7<br><sub>20,11,26,15,9</sub> | 14.5 · 14.5<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>5,3,3,3,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 3.5<br><sub>4,2,2,3,3</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.9<br><sub>2,0,4,3,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.3 | 2.7 | 22.4 |
| Donovan Clingan | 99% | 30.4<br><sub>36,35,31,28,27</sub> | 12.7<br><sub>11,17,13,12,6</sub> | 11.5 · 12.5<br><sub>o 51% · u 49%</sub> | 12.8<br><sub>13,13,14,6,10</sub> | 11.5<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>2,3,1,2,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>2,0,0,2,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.7 | 2.2 | 1.6 | 28.3 |
| Sidy Cissoko | 99% | 28.0<br><sub>36,25,28,21,27</sub> | 8.5<br><sub>18,4,2,2,14</sub> | 6.5 · 7.5<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>6,3,4,4,2</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 2.1<br><sub>0,1,2,3,3</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.2<br><sub>2,0,0,0,4</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.5 | 1.4 | 14.2 |
| Robert Williams III | 88% | 18.2<br><sub>-,-,-,17,19</sub> | 6.3<br><sub>-,-,-,0,3</sub> | 6.5 · 6.5<br><sub>o 45% · u 55%</sub> | 7.7<br><sub>-,-,-,10,10</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.6 | 1.3 | 0.9 | 15.3 |
| Chris Youngblood | 96% | 13.4<br><sub>-,-,8,8,14</sub> | 5.6<br><sub>-,-,0,5,0</sub> |  | 1.6<br><sub>-,-,2,0,2</sub> |  | 0.8<br><sub>-,-,0,0,0</sub> |  | 0.8<br><sub>-,-,0,1,0</sub> |  | 0.4 | 0.2 | 0.7 | 8.0 |
| Micah Potter | 86% | 12.6<br><sub>17,12,16,10,16</sub> | 4.8<br><sub>6,0,3,0,2</sub> |  | 3.5<br><sub>5,4,5,2,5</sub> |  | 0.9<br><sub>2,0,3,1,2</sub> |  | 0.5<br><sub>2,0,0,0,0</sub> |  | 0.3 | 0.3 | 0.7 | 9.2 |
| Jayson Kent | 76% | 12.2<br><sub>-,-,6,7,8</sub> | 4.2<br><sub>-,-,3,0,3</sub> |  | 1.7<br><sub>-,-,2,0,1</sub> |  | 0.5<br><sub>-,-,0,0,0</sub> |  | 0.5<br><sub>-,-,1,0,1</sub> |  | 0.4 | 0.1 | 0.5 | 6.4 |
| Branden Carlson | 80% | 8.1<br><sub>8,9,-,2,5</sub> | 2.4<br><sub>0,4,-,0,0</sub> |  | 2.1<br><sub>2,2,-,1,2</sub> |  | 0.4<br><sub>1,0,-,0,1</sub> |  | 0.1<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.4 | 0.5 | 4.8 |
| Yang Hansen | 64% | 7.5<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.7 | 5.3 |
| John Tonje | 63% | 6.6<br><sub>-,-,-,2,5</sub> | 2.6<br><sub>-,-,-,0,2</sub> |  | 1.3<br><sub>-,-,-,0,1</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.2 | 0.1 | 0.4 | 4.5 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-12/`._
