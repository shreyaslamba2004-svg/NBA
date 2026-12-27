# NBA model · Sat 26 Dec 2026 (US date)

Updated **Sun 27 Dec, 01:28 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-26/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brook Lopez PRA over 24.5 (25+) | MEM @ LAC | draftkings | 9.10 | 7.55 | 4.27 | 23.4% | 10.3% | 13.2% | +20.5% | +113.1% | 0.6% |
| Brook Lopez PRA over 29.5 (30+) | MEM @ LAC | draftkings | 19.80 | 16.92 | 10.01 | 10.0% | 4.7% | 5.9% | +17.0% | +97.8% | 0.2% |
| Brook Lopez PTS over 19.5 (20+) | MEM @ LAC | draftkings | 14.60 | 12.76 | 7.83 | 12.8% | 6.4% | 7.8% | +14.5% | +86.6% | 0.3% |
| Brook Lopez REB over 7.5 (8+) | MEM @ LAC | draftkings | 12.20 | 10.68 | 6.59 | 15.2% | 7.7% | 9.4% | +14.2% | +85.2% | 0.3% |
| Brook Lopez PTS over 14.5 (15+) | MEM @ LAC | draftkings | 5.04 | 4.59 | 3.03 | 33.0% | 18.5% | 21.8% | +9.9% | +66.3% | 0.6% |
| Baba Miller AST over 5.5 (6+) | MEM @ LAC | draftkings | 14.00 | 13.09 | 9.13 | 10.9% | 6.7% | 7.6% | +7.0% | +53.3% | 0.1% |
| Cameron Boozer AST over 7.5 (8+) | MEM @ LAC | draftkings | 20.20 | 19.01 | 13.47 | 7.4% | 4.6% | 5.3% | +6.2% | +50.0% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brook Lopez PRA over 19.5 (20+) | MEM @ LAC | draftkings | 3.81 | 3.41 | 2.18 | 45.8% | 24.5% | 29.3% | +11.8% | +74.6% | 1.1% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| MEM @ LAC | Sun 27 Dec 14:30 | 117.6–108.2 | MEM 75% | 1.34 / 3.95 | LAC +9.5 | 225.5 | LAC +9.5 covers 50%; o222.5 57% |

### MEM @ LAC
Out: Bradley Beal (LAC), Darius Garland (LAC), Isaiah Jackson (LAC), GG Jackson (MEM), Ty Jerome (MEM)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.6–108.2 | MEM 75% | 1.34 / 3.95 | LAC +9.5 | 225.5 | LAC +9.5 covers 50%; o222.5 57% |
| Expected (weighted by chance each plays) | 117.7–108.0 | MEM 75% | 1.33 / 4.02 | LAC +9.5 | 225.5 | LAC +9.5 covers 49%; o222.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Lawson Lovering (MEM) | Day-To-Day | 70% | 5.8 | 1.8 | 1.4 | 0.3 | 0.0 | 0.2 | 0.1 | 0.4 | 3.5 | small |

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward | 99% | 29.5<br><sub>33,24,36,31,25</sub> | 19.1<br><sub>27,11,31,18,24</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 7.3<br><sub>10,5,6,9,3</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.7<br><sub>4,0,3,6,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>2,1,7,4,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.4 | 2.5 | 30.1 |
| Cam Spencer | 99% | 29.4<br><sub>32,27,36,34,32</sub> | 15.1<br><sub>20,25,11,14,21</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>4,5,6,3,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>11,3,7,7,11</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>3,2,1,3,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.2 | 2.1 | 25.2 |
| Cameron Boozer | 99% | 22.5<br><sub>-,-,-,20,21</sub> | 11.7<br><sub>-,-,-,11,9</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 6.3<br><sub>-,-,-,6,5</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 3.8<br><sub>-,-,-,2,6</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.0<br><sub>-,-,-,0,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.6 | 0.5 | 2.2 | 21.8 |
| Jaylen Wells | 99% | 22.3<br><sub>24,24,23,11,27</sub> | 9.5<br><sub>11,0,6,7,14</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>5,4,5,2,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.3<br><sub>2,0,0,0,2</sub> |  | 1.3<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.1 | 0.7 | 13.7 |
| Kris Murray | 98% | 21.7<br><sub>31,23,31,28,22</sub> | 5.0<br><sub>7,0,8,7,6</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>6,2,6,7,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>2,0,1,6,2</sub> |  | 0.5<br><sub>1,0,2,1,2</sub> |  | 0.9 | 0.4 | 0.7 | 10.4 |
| Jerami Grant | 99% | 21.3<br><sub>21,21,20,26,20</sub> | 11.0<br><sub>11,12,9,9,19</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>0,1,2,4,4</sub> |  | 1.5<br><sub>3,2,0,2,1</sub> |  | 1.4<br><sub>1,0,1,3,5</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.6 | 0.4 | 1.0 | 14.7 |
| Zach Edey | 98% | 20.2<br><sub>26,19,25,15,22</sub> | 9.2<br><sub>6,9,6,11,9</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 7.3<br><sub>6,6,8,8,5</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>0,0,3,1,2</sub> |  | 0.0<br><sub>0,1,0,0,0</sub> |  | 0.4 | 0.9 | 1.2 | 17.5 |
| Scotty Pippen Jr. | 98% | 17.6<br><sub>12,18,15,17,22</sub> | 8.8<br><sub>3,12,5,0,20</sub> |  | 2.4<br><sub>4,1,2,3,3</sub> |  | 2.8<br><sub>2,2,0,2,4</sub> |  | 0.9<br><sub>1,1,1,0,2</sub> |  | 1.1 | 0.2 | 1.6 | 14.0 |
| Javon Small | 99% | 16.1<br><sub>17,21,12,14,16</sub> | 7.8<br><sub>11,10,4,10,0</sub> |  | 2.5<br><sub>1,3,2,4,2</sub> |  | 3.3<br><sub>6,5,1,1,3</sub> |  | 0.9<br><sub>3,2,0,2,0</sub> |  | 0.6 | 0.1 | 1.2 | 13.6 |
| Isaiah Stewart | 99% | 16.1<br><sub>20,21,22,21,12</sub> | 8.4<br><sub>11,3,14,12,9</sub> |  | 3.9<br><sub>5,4,5,5,5</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.5<br><sub>2,0,0,0,1</sub> |  | 0.2 | 0.8 | 0.9 | 13.0 |
| Taylor Hendricks | 98% | 15.1<br><sub>12,22,11,12,15</sub> | 6.6<br><sub>2,13,2,3,10</sub> |  | 3.0<br><sub>2,3,1,2,4</sub> |  | 0.8<br><sub>0,1,0,1,0</sub> |  | 0.7<br><sub>0,2,0,0,2</sub> |  | 0.5 | 0.4 | 0.7 | 10.3 |
| Jahmai Mashack | 91% | 9.0<br><sub>12,16,11,-,-</sub> | 2.0<br><sub>4,3,0,-,-</sub> |  | 1.2<br><sub>2,2,1,-,-</sub> |  | 1.0<br><sub>1,1,2,-,-</sub> |  | 0.1<br><sub>0,1,0,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 4.3 |
| Olivier-Maxence Prosper | 67% | 8.5<br><sub>-,5,-,12,5</sub> | 4.2<br><sub>-,6,-,0,0</sub> |  | 1.6<br><sub>-,0,-,1,0</sub> |  | 0.5<br><sub>-,0,-,1,0</sub> |  | 0.3<br><sub>-,1,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 6.2 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram | 98% | 33.0<br><sub>26,9,30,24,36</sub> | 18.9<br><sub>12,5,22,6,11</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>4,4,3,3,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 4.1<br><sub>1,3,2,0,6</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>1,0,3,1,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.7 | 3.0 | 28.1 |
| Max Strus | 99% | 32.9<br><sub>20,26,36,20,37</sub> | 12.4<br><sub>3,8,25,5,18</sub> |  | 5.6<br><sub>3,2,5,4,12</sub> |  | 3.5<br><sub>0,2,2,1,4</sub> |  | 2.5<br><sub>1,2,7,1,4</sub> |  | 0.9 | 0.2 | 1.7 | 21.6 |
| Aaron Gordon | 99% | 31.0<br><sub>-,-,-,23,32</sub> | 14.0<br><sub>-,-,-,13,19</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 5.7<br><sub>-,-,-,7,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>-,-,-,1,5</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.2<br><sub>-,-,-,0,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.6 | 1.8 | 23.0 |
| Keaton Wagler | 99% | 26.7<br><sub>26,24,28,31,-</sub> | 13.8<br><sub>14,20,9,7,-</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>3,4,3,5,-</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>2,1,2,2,-</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.5<br><sub>1,3,1,0,-</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.2 | 1.8 | 20.7 |
| Brook Lopez | 99% | 26.1<br><sub>22,18,28,20,22</sub> | 12.6<br><sub>7,9,21,12,18</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>3,2,8,0,7</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>0,2,1,1,3</sub> |  | 1.7<br><sub>1,3,3,4,5</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.6 | 1.1 | 1.1 | 19.5 |
| Kobe Sanders | 96% | 25.7<br><sub>24,26,29,19,26</sub> | 9.7<br><sub>9,6,9,4,16</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>3,2,0,1,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>2,0,2,2,0</sub> |  | 1.4<br><sub>3,0,1,0,4</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.2 | 1.3 | 14.7 |
| Baba Miller | 86% | 25.1<br><sub>16,31,26,23,27</sub> | 11.2<br><sub>4,7,15,7,11</sub> | 8.5 · –<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>2,5,9,5,6</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>1,3,3,4,3</sub> |  | 0.7<br><sub>0,1,0,0,1</sub> | 0.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.8 | 1.5 | 18.5 |
| Jalen Pickett | 52% | 18.7<br><sub>-,12,-,23,17</sub> | 6.9<br><sub>-,8,-,5,6</sub> |  | 2.0<br><sub>-,1,-,0,0</sub> |  | 3.5<br><sub>-,3,-,5,5</sub> |  | 0.9<br><sub>-,2,-,1,0</sub> |  | 0.5 | 0.1 | 1.1 | 12.4 |
| Yanic Konan Niederhauser | 91% | 18.1<br><sub>-,20,-,20,15</sub> | 6.9<br><sub>-,9,-,10,8</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>-,7,-,6,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 0.6<br><sub>-,0,-,0,0</sub> |  | 0.2<br><sub>-,0,-,1,0</sub> |  | 0.5 | 1.0 | 1.2 | 12.2 |
| Gradey Dick | 72% | 17.9<br><sub>9,18,17,19,13</sub> | 7.4<br><sub>9,5,5,2,5</sub> |  | 3.2<br><sub>2,0,6,11,3</sub> |  | 1.3<br><sub>0,0,2,3,3</sub> |  | 0.8<br><sub>1,1,1,0,1</sub> |  | 0.7 | 0.2 | 0.8 | 11.9 |
| Cam Christie | 64% | 12.8<br><sub>-,15,-,9,6</sub> | 4.7<br><sub>-,7,-,11,0</sub> |  | 1.8<br><sub>-,1,-,3,0</sub> |  | 1.1<br><sub>-,2,-,1,1</sub> |  | 0.5<br><sub>-,1,-,3,0</sub> |  | 0.5 | 0.1 | 0.7 | 7.5 |
| Zeke Nnaji | 38% | 11.4<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.5 | 0.6 | 6.9 |
| Nick Martinelli | 52% | 11.2<br><sub>3,11,-,9,-</sub> | 4.4<br><sub>0,4,-,6,-</sub> |  | 2.7<br><sub>1,5,-,1,-</sub> |  | 1.0<br><sub>0,3,-,0,-</sub> |  | 0.3<br><sub>0,0,-,0,-</sub> |  | 0.3 | 0.2 | 0.6 | 8.1 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-26/`._
