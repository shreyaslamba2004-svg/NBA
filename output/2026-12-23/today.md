# NBA model · Wed 23 Dec 2026 (US date)

Updated **Thu 24 Dec, 02:29 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-23/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| LAC to win | GSW @ LAC | draftkings | 2.80 | 2.60 | 2.48 | 40.3% | 38.4% | 38.4% | +7.5% | +12.8% | 1.1% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brook Lopez PRA over 24.5 (25+) | GSW @ LAC | draftkings | 8.10 | 7.26 | 4.67 | 21.4% | 11.5% | 13.8% | +11.5% | +73.5% | 0.4% |
| Brook Lopez PRA over 29.5 (30+) | GSW @ LAC | draftkings | 18.00 | 16.45 | 10.94 | 9.1% | 5.2% | 6.1% | +9.5% | +64.5% | 0.1% |
| Brook Lopez PTS over 19.5 (20+) | GSW @ LAC | draftkings | 13.20 | 12.20 | 8.30 | 12.0% | 7.1% | 8.2% | +8.3% | +59.1% | 0.2% |
| Brook Lopez PTS over 14.5 (15+) | GSW @ LAC | draftkings | 4.79 | 4.53 | 3.23 | 30.9% | 19.5% | 22.1% | +5.8% | +48.1% | 0.4% |
| Darius Garland AST over 11.5 (12+) | GSW @ LAC | draftkings | 10.40 | 9.85 | 7.07 | 14.1% | 9.0% | 10.2% | +5.6% | +47.1% | 0.1% |
| Baba Miller PA over 24.5 (25+) | GSW @ LAC | draftkings | 22.00 | 20.83 | 14.96 | 6.7% | 4.2% | 4.8% | +5.6% | +47.1% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brook Lopez PRA over 19.5 (20+) | GSW @ LAC | draftkings | 3.58 | 3.34 | 2.33 | 42.9% | 26.1% | 29.9% | +7.1% | +53.7% | 0.7% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| GSW @ LAC | Thu 24 Dec 14:30 | 114.8–111.5 | GSW 60% | 1.67 / 2.48 | LAC +3.5 | 226.5 | LAC +5.5 covers 55%; o229.5 43% |

### GSW @ LAC
Out: Bradley Beal (LAC), Isaiah Jackson (LAC), Keaton Wagler (LAC), Jimmy Butler III (GSW), De'Anthony Melton (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephen Curry PTS under 26.5 | GSW @ LAC | draftkings | 1.91 | 1.87 | 1.60 | 62.5% | 50.9% | 53.5% | +2.2% | +19.2% | 0.6% |
| Yaxel Lendeborg PTS under 17.5 | GSW @ LAC | sportsbet | 2.00 | 1.96 | 1.65 | 60.6% | 48.3% | 51.1% | +2.1% | +21.3% | 0.5% |
| Darius Garland PTS over 19.5 (20+) | GSW @ LAC | draftkings | 2.02 | 2.02 | 2.04 | 49.0% | 49.8% | 49.6% | +0.2% | -1.1% | 0.1% |

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 100% | 32.0<br><sub>30,31,37,34,33</sub> | 15.5<br><sub>4,26,14,15,29</sub> | 15.5 · 14.5<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>6,4,6,5,4</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 4.1<br><sub>5,4,4,3,11</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>1,2,2,3,7</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.2 | 1.8 | 24.3 |
| Yaxel Lendeborg | 100% | 30.3<br><sub>33,29,29,34,33</sub> | 16.5<br><sub>12,15,6,26,13</sub> | 17.5 · 17.5<br><sub>o 48% · u 52%</sub> | 6.5<br><sub>8,5,2,6,4</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>3,4,6,4,6</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.5<br><sub>2,1,0,2,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.6 | 2.5 | 27.1 |
| Stephen Curry | 100% | 29.0<br><sub>33,-,34,31,-</sub> | 24.5<br><sub>40,-,19,31,-</sub> | 26.5 · 25.5<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>4,-,7,2,-</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>3,-,7,6,-</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.1<br><sub>8,-,2,6,-</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.3 | 2.5 | 32.6 |
| Gui Santos | 100% | 24.1<br><sub>22,25,27,24,27</sub> | 10.1<br><sub>6,16,12,2,18</sub> | 9.5 · 9.5<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>2,2,4,5,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.5<br><sub>3,2,2,3,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>0,2,0,0,4</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.8 | 0.3 | 1.4 | 16.9 |
| Draymond Green | 100% | 23.3<br><sub>32,25,-,-,-</sub> | 5.1<br><sub>10,0,-,-,-</sub> | 4.5 · 4.5<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>4,2,-,-,-</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>7,5,-,-,-</sub> | 6.5<br><sub>o 41% · u 59%</sub> | 0.6<br><sub>1,0,-,-,-</sub> | 0.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.5 | 2.2 | 14.2 |
| Charles Bassey | 99% | 21.8<br><sub>15,19,24,29,30</sub> | 10.1<br><sub>5,4,8,13,13</sub> |  | 8.1<br><sub>2,6,4,13,13</sub> |  | 1.4<br><sub>1,2,4,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 1.3 | 19.6 |
| Will Richard | 86% | 17.3<br><sub>-,21,13,16,25</sub> | 5.2<br><sub>-,6,12,3,15</sub> |  | 2.2<br><sub>-,3,1,6,2</sub> |  | 1.0<br><sub>-,0,1,0,1</sub> |  | 0.6<br><sub>-,0,4,1,1</sub> |  | 0.8 | 0.2 | 0.7 | 8.5 |
| Brandon Williams | 98% | 16.5<br><sub>15,17,18,19,16</sub> | 9.9<br><sub>22,11,12,11,4</sub> |  | 2.0<br><sub>1,3,0,3,1</sub> |  | 2.3<br><sub>0,1,2,2,3</sub> |  | 0.7<br><sub>3,1,0,0,0</sub> |  | 0.7 | 0.3 | 1.4 | 14.2 |
| Gary Payton II | 98% | 15.1<br><sub>14,17,24,19,13</sub> | 5.9<br><sub>4,4,18,11,4</sub> |  | 2.8<br><sub>1,4,3,7,3</sub> |  | 1.3<br><sub>3,1,3,5,1</sub> |  | 0.4<br><sub>0,0,2,1,0</sub> |  | 0.8 | 0.2 | 0.8 | 9.9 |
| Georges Niang | 99% | 14.3<br><sub>16,14,14,17,15</sub> | 5.7<br><sub>7,2,2,2,11</sub> |  | 2.0<br><sub>1,3,1,1,2</sub> |  | 1.1<br><sub>2,0,3,3,3</sub> |  | 0.8<br><sub>1,0,0,0,1</sub> |  | 0.3 | 0.1 | 0.7 | 8.8 |
| Al Horford | 99% | 13.1<br><sub>5,15,22,18,-</sub> | 4.2<br><sub>0,5,9,2,-</sub> |  | 2.8<br><sub>0,0,6,3,-</sub> |  | 1.4<br><sub>0,1,4,1,-</sub> |  | 0.5<br><sub>0,1,3,0,-</sub> |  | 0.3 | 0.6 | 0.4 | 8.5 |
| LJ Cryer | 52% | 11.6<br><sub>-,15,-,-,15</sub> | 5.5<br><sub>-,10,-,-,5</sub> |  | 1.0<br><sub>-,4,-,-,2</sub> |  | 1.1<br><sub>-,0,-,-,1</sub> |  | 0.9<br><sub>-,2,-,-,1</sub> |  | 0.3 | 0.1 | 0.5 | 7.7 |
| Graham Ike | 64% | 8.5<br><sub>-,6,-,-,18</sub> | 3.3<br><sub>-,1,-,-,4</sub> |  | 1.9<br><sub>-,1,-,-,2</sub> |  | 1.2<br><sub>-,2,-,-,4</sub> |  | 0.1<br><sub>-,0,-,-,0</sub> |  | 0.3 | 0.3 | 0.5 | 6.4 |
| Malevy Leons | 52% | 7.2<br><sub>-,7,-,-,14</sub> | 2.2<br><sub>-,6,-,-,2</sub> |  | 1.4<br><sub>-,0,-,-,3</sub> |  | 0.5<br><sub>-,1,-,-,0</sub> |  | 0.1<br><sub>-,1,-,-,0</sub> |  | 0.3 | 0.3 | 0.3 | 4.2 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland | 100% | 33.6<br><sub>38,23,27,37,-</sub> | 20.3<br><sub>28,10,16,18,-</sub> | 18.5 · 18.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>4,1,2,3,-</sub> |  | 8.0<br><sub>7,6,7,13,-</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>1,2,2,1,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.2 | 3.5 | 30.9 |
| Brandon Ingram | 100% | 30.6<br><sub>41,26,9,30,24</sub> | 18.2<br><sub>22,12,5,22,6</sub> | 19.5 · 19.5<br><sub>o 46% · u 54%</sub> | 5.0<br><sub>6,4,4,3,3</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 3.9<br><sub>6,1,3,2,0</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>1,1,0,3,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.7 | 2.7 | 27.1 |
| Aaron Gordon | 100% | 28.2<br><sub>-,-,-,-,23</sub> | 11.7<br><sub>-,-,-,-,13</sub> | 13.5 · 13.5<br><sub>o 45% · u 55%</sub> | 5.4<br><sub>-,-,-,-,7</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.9 | 0.5 | 1.4 | 19.8 |
| Max Strus | 99% | 27.9<br><sub>24,20,26,36,20</sub> | 9.5<br><sub>3,3,8,25,5</sub> | 9.5 · 9.5<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>9,3,2,5,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>1,0,2,2,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>1,1,2,7,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.7 | 0.1 | 1.3 | 16.8 |
| Baba Miller | 100% | 26.6<br><sub>-,16,31,26,23</sub> | 11.6<br><sub>-,4,7,15,7</sub> | 8.5 · –<br><sub>o 56% · u 44%</sub> | 4.6<br><sub>-,2,5,9,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>-,1,3,3,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7<br><sub>-,0,1,0,0</sub> |  | 1.0 | 0.7 | 1.7 | 19.1 |
| Brook Lopez | 99% | 25.8<br><sub>27,22,18,28,20</sub> | 12.3<br><sub>0,7,9,21,12</sub> | 9.5 · 10.5<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>2,3,2,8,0</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.8<br><sub>2,0,2,1,1</sub> | 1.5<br><sub>o 44% · u 55%</sub> | 1.6<br><sub>0,1,3,3,4</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.7 | 1.0 | 1.1 | 19.0 |
| Yanic Konan Niederhauser | 100% | 25.3<br><sub>-,-,20,-,20</sub> | 9.1<br><sub>-,-,9,-,10</sub> | 7.5 · –<br><sub>o 57% · u 43%</sub> | 6.3<br><sub>-,-,7,-,6</sub> |  | 0.8<br><sub>-,-,0,-,0</sub> |  | 0.3<br><sub>-,-,0,-,1</sub> |  | 0.6 | 1.3 | 1.7 | 16.1 |
| Kobe Sanders | 96% | 22.5<br><sub>14,24,26,29,19</sub> | 8.1<br><sub>6,9,6,9,4</sub> | 7.5 · 8.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>3,3,2,0,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>1,2,0,2,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.2<br><sub>2,3,0,1,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.2 | 1.1 | 12.4 |
| Gradey Dick | 67% | 17.7<br><sub>-,9,18,17,19</sub> | 7.2<br><sub>-,9,5,5,2</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>-,2,0,6,11</sub> |  | 1.1<br><sub>-,0,0,2,3</sub> |  | 0.7<br><sub>-,1,1,1,0</sub> |  | 0.7 | 0.1 | 0.8 | 11.5 |
| Jalen Pickett | 48% | 16.7<br><sub>-,-,12,-,23</sub> | 5.7<br><sub>-,-,8,-,5</sub> |  | 2.0<br><sub>-,-,1,-,0</sub> |  | 2.9<br><sub>-,-,3,-,5</sub> |  | 0.8<br><sub>-,-,2,-,1</sub> |  | 0.4 | 0.1 | 0.9 | 10.5 |
| Cam Christie | 58% | 11.4<br><sub>-,-,15,-,9</sub> | 4.5<br><sub>-,-,7,-,11</sub> |  | 1.6<br><sub>-,-,1,-,3</sub> |  | 0.9<br><sub>-,-,2,-,1</sub> |  | 0.4<br><sub>-,-,1,-,3</sub> |  | 0.5 | 0.1 | 0.6 | 7.0 |
| Nick Martinelli | 63% | 11.2<br><sub>-,3,11,-,9</sub> | 4.5<br><sub>-,0,4,-,6</sub> |  | 2.7<br><sub>-,1,5,-,1</sub> |  | 0.9<br><sub>-,0,3,-,0</sub> |  | 0.3<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.2 | 0.6 | 8.2 |
| Zeke Nnaji | 47% | 9.8<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.4 | 0.5 | 5.9 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-23/`._
