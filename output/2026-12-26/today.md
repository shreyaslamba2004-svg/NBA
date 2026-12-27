# NBA model · Sat 26 Dec 2026 (US date)

Updated **Sun 27 Dec, 01:53 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-26/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keaton Wagler PTS under 15.5 | MEM @ LAC | tab | 1.95 | 1.81 | 1.53 | 65.5% | 52.3% | 55.3% | +7.9% | +27.9% | 2.0% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brook Lopez PRA over 24.5 (25+) | MEM @ LAC | draftkings | 8.80 | 7.39 | 4.25 | 23.5% | 10.6% | 13.5% | +19.2% | +107.3% | 0.6% |
| Brook Lopez PRA over 29.5 (30+) | MEM @ LAC | draftkings | 19.80 | 17.01 | 10.16 | 9.8% | 4.7% | 5.9% | +16.4% | +94.8% | 0.2% |
| Brook Lopez REB over 7.5 (8+) | MEM @ LAC | draftkings | 12.40 | 10.83 | 6.65 | 15.0% | 7.5% | 9.2% | +14.5% | +86.5% | 0.3% |
| Brook Lopez REB over 9.5 (10+) | MEM @ LAC | draftkings | 30.00 | 28.41 | 20.38 | 4.9% | 3.1% | 3.5% | +5.6% | +47.2% | 0.1% |
| Baba Miller PTS over 19.5 (20+) | MEM @ LAC | draftkings | 17.80 | 16.89 | 12.19 | 8.2% | 5.2% | 5.9% | +5.3% | +46.0% | 0.1% |
| Baba Miller AST over 5.5 (6+) | MEM @ LAC | draftkings | 14.00 | 13.32 | 9.65 | 10.4% | 6.7% | 7.5% | +5.1% | +45.1% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brook Lopez PRA over 19.5 (20+) | MEM @ LAC | draftkings | 3.78 | 3.37 | 2.15 | 46.5% | 24.7% | 29.7% | +12.1% | +75.9% | 1.1% |
| Brook Lopez PTS over 8.5 (9+) | MEM @ LAC | pointsbetau | 1.87 | 1.75 | 1.36 | 73.5% | 52.5% | 57.2% | +7.0% | +37.4% | 2.0% |
| Brook Lopez PTS over 9.5 (10+) | MEM @ LAC | sportsbet | 2.05 | 1.92 | 1.51 | 66.4% | 48.0% | 52.1% | +6.9% | +36.2% | 1.6% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| MEM @ LAC | Sun 27 Dec 14:30 | 117.1–108.2 | MEM 73% | 1.36 / 3.77 | LAC +8.5 | 224.5 | LAC +9.5 covers 52%; o222.5 56% |

### MEM @ LAC
Out: Bradley Beal (LAC), Darius Garland (LAC), Isaiah Jackson (LAC), GG Jackson (MEM), Ty Jerome (MEM), Jahmai Mashack (MEM)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keaton Wagler PTS under 15.5 | MEM @ LAC | tab | 1.95 | 1.81 | 1.53 | 65.5% | 52.3% | 55.3% | +7.9% | +27.9% | 2.0% |
| Cameron Boozer PTS under 12.5 | MEM @ LAC | unibet | 2.00 | 1.91 | 1.62 | 61.6% | 49.6% | 52.3% | +4.6% | +23.2% | 1.2% |
| Cam Spencer PTS under 16.5 | MEM @ LAC | draftkings | 1.89 | 1.85 | 1.64 | 61.0% | 51.9% | 54.0% | +2.1% | +15.4% | 0.6% |
| Jerami Grant PTS over 10.5 (11+) | MEM @ LAC | draftkings | 2.02 | 1.98 | 2.15 | 46.6% | 51.7% | 50.5% | +2.1% | -5.9% | 0.5% |
| Baba Miller PTS over 8.5 (9+) | MEM @ LAC | unibet | 1.85 | 1.82 | 1.56 | 64.2% | 52.3% | 55.0% | +2.0% | +19.0% | 0.6% |
| Jerami Grant PTS over 11.5 (12+) | MEM @ LAC | draftkings | 2.34 | 2.30 | 2.53 | 39.5% | 44.6% | 43.5% | +1.7% | -7.5% | 0.3% |
| Zach Edey PTS under 9.5 | MEM @ LAC | pointsbetau | 2.05 | 2.02 | 1.70 | 59.0% | 46.8% | 49.5% | +1.5% | +20.8% | 0.4% |
| Keaton Wagler PTS under 14.5 | MEM @ LAC | pointsbetau | 2.00 | 1.97 | 1.67 | 60.0% | 47.9% | 50.6% | +1.3% | +20.0% | 0.3% |
| Cedric Coward PTS under 19.5 | MEM @ LAC | draftkings | 1.95 | 1.95 | 1.80 | 55.6% | 50.0% | 51.3% | +0.1% | +8.6% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.1–108.2 | MEM 73% | 1.36 / 3.77 | LAC +8.5 | 224.5 | LAC +9.5 covers 52%; o222.5 56% |
| Expected (weighted by chance each plays) | 117.4–108.2 | MEM 74% | 1.35 / 3.89 | LAC +9.5 | 225.5 | LAC +9.5 covers 51%; o222.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Lawson Lovering (MEM) | Day-To-Day | 70% | 6.0 | 1.8 | 1.4 | 0.4 | 0.0 | 0.2 | 0.1 | 0.4 | 3.6 | small |

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cam Spencer | 99% | 30.4<br><sub>32,27,36,34,32</sub> | 15.8<br><sub>20,25,11,14,21</sub> | 16.5 · 16.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>4,5,6,3,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 7.0<br><sub>11,3,7,7,11</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>3,2,1,3,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.2 | 0.2 | 2.1 | 26.3 |
| Cedric Coward | 99% | 30.3<br><sub>33,24,36,31,25</sub> | 20.0<br><sub>27,11,31,18,24</sub> | 19.5 · 19.5<br><sub>o 49% · u 51%</sub> | 7.4<br><sub>10,5,6,9,3</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>4,0,3,6,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>2,1,7,4,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.5 | 2.5 | 31.1 |
| Cameron Boozer | 99% | 22.9<br><sub>-,-,-,20,21</sub> | 11.7<br><sub>-,-,-,11,9</sub> | 12.5 · 12.5<br><sub>o 48% · u 52%</sub> | 6.4<br><sub>-,-,-,6,5</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 3.8<br><sub>-,-,-,2,6</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.0<br><sub>-,-,-,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.6 | 0.5 | 2.2 | 21.9 |
| Kris Murray | 98% | 22.8<br><sub>31,23,31,28,22</sub> | 5.2<br><sub>7,0,8,7,6</sub> | 5.5 · 5.5<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>6,2,6,7,1</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>2,0,1,6,2</sub> |  | 0.5<br><sub>1,0,2,1,2</sub> |  | 0.9 | 0.4 | 0.8 | 10.9 |
| Jaylen Wells | 99% | 22.6<br><sub>24,24,23,11,27</sub> | 9.3<br><sub>11,0,6,7,14</sub> | 8.5 · 8.5<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>5,4,5,2,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.3<br><sub>2,0,0,0,2</sub> |  | 1.3<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.6 | 0.1 | 0.7 | 13.6 |
| Jerami Grant | 99% | 21.4<br><sub>21,21,20,26,20</sub> | 10.9<br><sub>11,12,9,9,19</sub> | 10.5 · 10.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>0,1,2,4,4</sub> |  | 1.5<br><sub>3,2,0,2,1</sub> |  | 1.4<br><sub>1,0,1,3,5</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.4 | 1.0 | 14.7 |
| Zach Edey | 98% | 20.3<br><sub>26,19,25,15,22</sub> | 9.0<br><sub>6,9,6,11,9</sub> | 10.5 · 9.5<br><sub>o 44% · u 56%</sub> | 7.3<br><sub>6,6,8,8,5</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.1<br><sub>0,0,3,1,2</sub> |  | 0.0<br><sub>0,1,0,0,0</sub> |  | 0.5 | 0.9 | 1.2 | 17.4 |
| Scotty Pippen Jr. | 98% | 18.1<br><sub>12,18,15,17,22</sub> | 8.9<br><sub>3,12,5,0,20</sub> |  | 2.5<br><sub>4,1,2,3,3</sub> |  | 2.8<br><sub>2,2,0,2,4</sub> |  | 0.9<br><sub>1,1,1,0,2</sub> |  | 1.1 | 0.2 | 1.6 | 14.2 |
| Javon Small | 99% | 16.5<br><sub>17,21,12,14,16</sub> | 7.8<br><sub>11,10,4,10,0</sub> |  | 2.5<br><sub>1,3,2,4,2</sub> |  | 3.3<br><sub>6,5,1,1,3</sub> |  | 0.9<br><sub>3,2,0,2,0</sub> |  | 0.6 | 0.1 | 1.2 | 13.6 |
| Isaiah Stewart | 99% | 16.5<br><sub>20,21,22,21,12</sub> | 8.5<br><sub>11,3,14,12,9</sub> |  | 4.0<br><sub>5,4,5,5,5</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.5<br><sub>2,0,0,0,1</sub> |  | 0.2 | 0.8 | 0.9 | 13.1 |
| Taylor Hendricks | 98% | 15.3<br><sub>12,22,11,12,15</sub> | 6.4<br><sub>2,13,2,3,10</sub> |  | 3.0<br><sub>2,3,1,2,4</sub> |  | 0.7<br><sub>0,1,0,1,0</sub> |  | 0.7<br><sub>0,2,0,0,2</sub> |  | 0.6 | 0.4 | 0.7 | 10.2 |
| Olivier-Maxence Prosper | 67% | 8.6<br><sub>-,5,-,12,5</sub> | 4.2<br><sub>-,6,-,0,0</sub> |  | 1.6<br><sub>-,0,-,1,0</sub> |  | 0.5<br><sub>-,0,-,1,0</sub> |  | 0.3<br><sub>-,1,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 6.3 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram | 98% | 32.9<br><sub>26,9,30,24,36</sub> | 18.8<br><sub>12,5,22,6,11</sub> | 18.5 · 18.5<br><sub>o 47% · u 53%</sub> | 5.1<br><sub>4,4,3,3,3</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>1,3,2,0,6</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>1,0,3,1,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.7 | 2.9 | 28.0 |
| Max Strus | 99% | 32.9<br><sub>20,26,36,20,37</sub> | 12.4<br><sub>3,8,25,5,18</sub> |  | 5.6<br><sub>3,2,5,4,12</sub> |  | 3.5<br><sub>0,2,2,1,4</sub> |  | 2.5<br><sub>1,2,7,1,4</sub> |  | 0.9 | 0.2 | 1.7 | 21.6 |
| Aaron Gordon | 99% | 31.0<br><sub>-,-,-,23,32</sub> | 14.1<br><sub>-,-,-,13,19</sub> | 13.5 · 13.5<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>-,-,-,7,4</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>-,-,-,1,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.3<br><sub>-,-,-,0,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.6 | 1.7 | 23.2 |
| Keaton Wagler | 99% | 26.7<br><sub>26,24,28,31,-</sub> | 13.8<br><sub>14,20,9,7,-</sub> | 14.5 · 15.5<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>3,4,3,5,-</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>2,1,2,2,-</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.5<br><sub>1,3,1,0,-</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.2 | 1.8 | 20.8 |
| Brook Lopez | 99% | 26.1<br><sub>22,18,28,20,22</sub> | 12.6<br><sub>7,9,21,12,18</sub> | 8.5 · 9.5<br><sub>o 52% · u 48%</sub> | 4.9<br><sub>3,2,8,0,7</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>0,2,1,1,3</sub> |  | 1.8<br><sub>1,3,3,4,5</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.6 | 1.2 | 1.1 | 19.6 |
| Kobe Sanders | 96% | 25.8<br><sub>24,26,29,19,26</sub> | 9.7<br><sub>9,6,9,4,16</sub> | 8.5 · 8.5<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>3,2,0,1,4</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>2,0,2,2,0</sub> |  | 1.4<br><sub>3,0,1,0,4</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.2 | 1.3 | 14.7 |
| Baba Miller | 86% | 25.0<br><sub>16,31,26,23,27</sub> | 11.2<br><sub>4,7,15,7,11</sub> | 8.5 · 8.5<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>2,5,9,5,6</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>1,3,3,4,3</sub> |  | 0.7<br><sub>0,1,0,0,1</sub> | 0.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.8 | 1.5 | 18.4 |
| Jalen Pickett | 52% | 18.6<br><sub>-,12,-,23,17</sub> | 6.9<br><sub>-,8,-,5,6</sub> |  | 2.0<br><sub>-,1,-,0,0</sub> |  | 3.4<br><sub>-,3,-,5,5</sub> |  | 0.9<br><sub>-,2,-,1,0</sub> |  | 0.5 | 0.1 | 1.1 | 12.3 |
| Yanic Konan Niederhauser | 91% | 18.1<br><sub>-,20,-,20,15</sub> | 6.9<br><sub>-,9,-,10,8</sub> | 7.5 · 7.5<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>-,7,-,6,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 0.6<br><sub>-,0,-,0,0</sub> |  | 0.2<br><sub>-,0,-,1,0</sub> |  | 0.5 | 1.0 | 1.2 | 12.2 |
| Gradey Dick | 72% | 17.9<br><sub>9,18,17,19,13</sub> | 7.4<br><sub>9,5,5,2,5</sub> |  | 3.2<br><sub>2,0,6,11,3</sub> |  | 1.3<br><sub>0,0,2,3,3</sub> |  | 0.8<br><sub>1,1,1,0,1</sub> |  | 0.7 | 0.2 | 0.8 | 11.9 |
| Cam Christie | 64% | 12.8<br><sub>-,15,-,9,6</sub> | 4.7<br><sub>-,7,-,11,0</sub> |  | 1.8<br><sub>-,1,-,3,0</sub> |  | 1.1<br><sub>-,2,-,1,1</sub> |  | 0.5<br><sub>-,1,-,3,0</sub> |  | 0.5 | 0.1 | 0.7 | 7.5 |
| Zeke Nnaji | 38% | 11.5<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.6 | 0.6 | 6.8 |
| Nick Martinelli | 52% | 11.3<br><sub>3,11,-,9,-</sub> | 4.3<br><sub>0,4,-,6,-</sub> |  | 2.8<br><sub>1,5,-,1,-</sub> |  | 1.0<br><sub>0,3,-,0,-</sub> |  | 0.3<br><sub>0,0,-,0,-</sub> |  | 0.3 | 0.2 | 0.6 | 8.1 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-26/`._
