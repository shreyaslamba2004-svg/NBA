# NBA model · Sat 26 Dec 2026 (US date)

Updated **Sun 27 Dec, 02:08 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-26/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keaton Wagler PTS under 15.5 | MEM @ LAC | tab | 1.95 | 1.86 | 1.69 | 59.2% | 52.3% | 53.8% | +5.1% | +15.6% | 1.3% |
| Cameron Boozer PTS under 12.5 | MEM @ LAC | unibet | 2.00 | 1.90 | 1.60 | 62.7% | 49.6% | 52.6% | +5.1% | +25.4% | 1.3% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Baba Miller AST over 5.5 (6+) | MEM @ LAC | draftkings | 25.00 | 16.18 | 6.88 | 14.5% | 3.7% | 6.2% | +54.5% | +263.5% | 0.6% |
| Baba Miller PA over 24.5 (25+) | MEM @ LAC | draftkings | 24.00 | 19.88 | 11.22 | 8.9% | 3.9% | 5.0% | +20.7% | +114.0% | 0.2% |
| Baba Miller PRA over 29.5 (30+) | MEM @ LAC | draftkings | 18.40 | 15.55 | 9.06 | 11.0% | 5.1% | 6.4% | +18.2% | +103.1% | 0.3% |
| Brook Lopez REB over 7.5 (8+) | MEM @ LAC | draftkings | 12.80 | 11.03 | 6.62 | 15.1% | 7.3% | 9.1% | +16.1% | +93.4% | 0.3% |
| Brook Lopez AST over 3.5 (4+) | MEM @ LAC | draftkings | 13.00 | 11.21 | 6.73 | 14.9% | 7.2% | 8.9% | +16.0% | +93.3% | 0.3% |
| Baba Miller PTS over 19.5 (20+) | MEM @ LAC | draftkings | 17.20 | 15.11 | 9.36 | 10.7% | 5.4% | 6.6% | +13.9% | +83.7% | 0.2% |
| Yanic Konan Niederhauser REB over 9.5 (10+) | MEM @ LAC | draftkings | 11.80 | 10.57 | 6.79 | 14.7% | 7.9% | 9.5% | +11.6% | +73.8% | 0.3% |
| Yanic Konan Niederhauser REB over 7.5 (8+) | MEM @ LAC | draftkings | 5.00 | 4.64 | 3.19 | 31.4% | 18.7% | 21.6% | +7.8% | +56.8% | 0.5% |
| Brook Lopez REB over 9.5 (10+) | MEM @ LAC | draftkings | 30.00 | 28.33 | 20.11 | 5.0% | 3.1% | 3.5% | +6.0% | +49.2% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brook Lopez PTS over 8.5 (9+) | MEM @ LAC | pointsbetau | 1.87 | 1.78 | 1.44 | 69.4% | 52.3% | 56.2% | +5.0% | +29.8% | 1.4% |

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
| Keaton Wagler PTS under 15.5 | MEM @ LAC | tab | 1.95 | 1.86 | 1.69 | 59.2% | 52.3% | 53.8% | +5.1% | +15.6% | 1.3% |
| Cameron Boozer PTS under 12.5 | MEM @ LAC | unibet | 2.00 | 1.90 | 1.60 | 62.7% | 49.6% | 52.6% | +5.1% | +25.4% | 1.3% |
| Brook Lopez PTS over 9.5 (10+) | MEM @ LAC | sportsbet | 2.05 | 1.95 | 1.61 | 62.1% | 48.0% | 51.2% | +4.9% | +27.2% | 1.2% |
| Cam Spencer PTS under 16.5 | MEM @ LAC | draftkings | 1.89 | 1.85 | 1.65 | 60.8% | 51.9% | 53.9% | +2.1% | +15.1% | 0.6% |
| Brandon Ingram PTS under 18.5 | MEM @ LAC | betright | 2.00 | 1.99 | 1.73 | 57.7% | 48.1% | 50.3% | +0.5% | +15.4% | 0.1% |
| Brandon Ingram PTS under 19.5 | MEM @ LAC | pointsbetau | 1.87 | 1.86 | 1.59 | 62.9% | 51.1% | 53.8% | +0.5% | +17.5% | 0.1% |
| Cedric Coward PTS under 19.5 | MEM @ LAC | draftkings | 1.95 | 1.95 | 1.79 | 55.9% | 50.0% | 51.3% | +0.2% | +9.1% | 0.1% |
| Zach Edey PTS under 9.5 | MEM @ LAC | pointsbetau | 2.05 | 2.05 | 1.79 | 55.8% | 46.8% | 48.8% | +0.0% | +14.4% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.1–108.2 | MEM 73% | 1.36 / 3.77 | LAC +8.5 | 224.5 | LAC +9.5 covers 52%; o222.5 56% |
| Expected (weighted by chance each plays) | 117.4–108.2 | MEM 74% | 1.35 / 3.89 | LAC +9.5 | 225.5 | LAC +9.5 covers 51%; o222.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Lawson Lovering (MEM) | Day-To-Day | 70% | 6.1 | 1.8 | 1.4 | 0.3 | 0.0 | 0.2 | 0.1 | 0.5 | 3.6 | small |

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cam Spencer | 100% | 30.8<br><sub>32,27,36,34,32</sub> | 15.9<br><sub>20,25,11,14,21</sub> | 16.5 · 16.5<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>4,5,6,3,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 7.0<br><sub>11,3,7,7,11</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>3,2,1,3,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.2 | 0.2 | 2.2 | 26.6 |
| Cedric Coward | 100% | 30.5<br><sub>33,24,36,31,25</sub> | 19.8<br><sub>27,11,31,18,24</sub> | 19.5 · 19.5<br><sub>o 49% · u 51%</sub> | 7.5<br><sub>10,5,6,9,3</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>4,0,3,6,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>2,1,7,4,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.5 | 2.5 | 31.1 |
| Kris Murray | 100% | 23.7<br><sub>31,23,31,28,22</sub> | 5.4<br><sub>7,0,8,7,6</sub> | 5.5 · 5.5<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>6,2,6,7,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>2,0,1,6,2</sub> |  | 0.6<br><sub>1,0,2,1,2</sub> |  | 1.0 | 0.4 | 0.8 | 11.3 |
| Jaylen Wells | 100% | 23.6<br><sub>24,24,23,11,27</sub> | 9.7<br><sub>11,0,6,7,14</sub> | 8.5 · 8.5<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>5,4,5,2,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.4<br><sub>2,0,0,0,2</sub> |  | 1.4<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.7 | 0.1 | 0.7 | 14.2 |
| Cameron Boozer | 99% | 22.8<br><sub>-,-,-,20,21</sub> | 11.6<br><sub>-,-,-,11,9</sub> | 12.5 · 12.5<br><sub>o 47% · u 53%</sub> | 6.4<br><sub>-,-,-,6,5</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 3.9<br><sub>-,-,-,2,6</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.0<br><sub>-,-,-,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.6 | 0.5 | 2.2 | 21.8 |
| Zach Edey | 100% | 21.4<br><sub>26,19,25,15,22</sub> | 9.4<br><sub>6,9,6,11,9</sub> | 10.5 · 9.5<br><sub>o 45% · u 55%</sub> | 7.7<br><sub>6,6,8,8,5</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.2<br><sub>0,0,3,1,2</sub> |  | 0.0<br><sub>0,1,0,0,0</sub> |  | 0.5 | 1.0 | 1.3 | 18.2 |
| Jerami Grant | 99% | 21.3<br><sub>21,21,20,26,20</sub> | 10.7<br><sub>11,12,9,9,19</sub> | 10.5 · 10.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>0,1,2,4,4</sub> |  | 1.5<br><sub>3,2,0,2,1</sub> |  | 1.4<br><sub>1,0,1,3,5</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.5 | 0.4 | 1.0 | 14.5 |
| Scotty Pippen Jr. | 98% | 18.0<br><sub>12,18,15,17,22</sub> | 8.9<br><sub>3,12,5,0,20</sub> |  | 2.5<br><sub>4,1,2,3,3</sub> |  | 2.8<br><sub>2,2,0,2,4</sub> |  | 0.9<br><sub>1,1,1,0,2</sub> |  | 1.1 | 0.2 | 1.6 | 14.2 |
| Isaiah Stewart | 99% | 16.5<br><sub>20,21,22,21,12</sub> | 8.4<br><sub>11,3,14,12,9</sub> |  | 4.0<br><sub>5,4,5,5,5</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.5<br><sub>2,0,0,0,1</sub> |  | 0.2 | 0.8 | 0.9 | 13.1 |
| Javon Small | 99% | 16.4<br><sub>17,21,12,14,16</sub> | 7.6<br><sub>11,10,4,10,0</sub> |  | 2.5<br><sub>1,3,2,4,2</sub> |  | 3.3<br><sub>6,5,1,1,3</sub> |  | 0.9<br><sub>3,2,0,2,0</sub> |  | 0.6 | 0.1 | 1.2 | 13.4 |
| Taylor Hendricks | 98% | 15.3<br><sub>12,22,11,12,15</sub> | 6.4<br><sub>2,13,2,3,10</sub> |  | 3.0<br><sub>2,3,1,2,4</sub> |  | 0.7<br><sub>0,1,0,1,0</sub> |  | 0.7<br><sub>0,2,0,0,2</sub> |  | 0.6 | 0.4 | 0.7 | 10.2 |
| Olivier-Maxence Prosper | 67% | 8.7<br><sub>-,5,-,12,5</sub> | 4.2<br><sub>-,6,-,0,0</sub> |  | 1.6<br><sub>-,0,-,1,0</sub> |  | 0.5<br><sub>-,0,-,1,0</sub> |  | 0.3<br><sub>-,1,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 6.3 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram | 100% | 32.8<br><sub>26,9,30,24,36</sub> | 18.0<br><sub>12,5,22,6,11</sub> | 18.5 · 18.5<br><sub>o 46% · u 54%</sub> | 5.1<br><sub>4,4,3,3,3</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>1,3,2,0,6</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>1,0,3,1,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.7 | 3.0 | 27.2 |
| Max Strus | 99% | 32.4<br><sub>20,26,36,20,37</sub> | 11.8<br><sub>3,8,25,5,18</sub> |  | 5.6<br><sub>3,2,5,4,12</sub> |  | 3.4<br><sub>0,2,2,1,4</sub> |  | 2.4<br><sub>1,2,7,1,4</sub> |  | 0.9 | 0.2 | 1.6 | 20.8 |
| Aaron Gordon | 100% | 31.0<br><sub>-,-,-,23,32</sub> | 13.7<br><sub>-,-,-,13,19</sub> | 13.5 · 13.5<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>-,-,-,7,4</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>-,-,-,1,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.2<br><sub>-,-,-,0,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.6 | 1.7 | 22.7 |
| Keaton Wagler | 100% | 29.3<br><sub>26,24,28,31,-</sub> | 14.8<br><sub>14,20,9,7,-</sub> | 14.5 · 15.5<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>3,4,3,5,-</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.4<br><sub>2,1,2,2,-</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>1,3,1,0,-</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.2 | 2.0 | 22.4 |
| Baba Miller | 100% | 28.3<br><sub>16,31,26,23,27</sub> | 12.2<br><sub>4,7,15,7,11</sub> | 8.5 · 8.5<br><sub>o 57% · u 43%</sub> | 4.8<br><sub>2,5,9,5,6</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>1,3,3,4,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.8<br><sub>0,1,0,0,1</sub> | 0.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.9 | 1.7 | 20.4 |
| Brook Lopez | 99% | 25.6<br><sub>22,18,28,20,22</sub> | 11.9<br><sub>7,9,21,12,18</sub> | 8.5 · 9.5<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>3,2,8,0,7</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>0,2,1,1,3</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.7<br><sub>1,3,3,4,5</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.6 | 1.2 | 1.1 | 18.7 |
| Kobe Sanders | 96% | 25.1<br><sub>24,26,29,19,26</sub> | 9.0<br><sub>9,6,9,4,16</sub> | 8.5 · 8.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>3,2,0,1,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>2,0,2,2,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.4<br><sub>3,0,1,0,4</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.2 | 1.3 | 13.9 |
| Yanic Konan Niederhauser | 100% | 23.3<br><sub>-,20,-,20,15</sub> | 8.7<br><sub>-,9,-,10,8</sub> | 7.5 · 7.5<br><sub>o 52% · u 48%</sub> | 6.2<br><sub>-,7,-,6,5</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 0.8<br><sub>-,0,-,0,0</sub> |  | 0.3<br><sub>-,0,-,1,0</sub> | 0.5<br><sub>o 25% · u 75%</sub> | 0.6 | 1.3 | 1.6 | 15.7 |
| Jalen Pickett | 52% | 18.4<br><sub>-,12,-,23,17</sub> | 6.6<br><sub>-,8,-,5,6</sub> |  | 2.0<br><sub>-,1,-,0,0</sub> |  | 3.5<br><sub>-,3,-,5,5</sub> |  | 0.9<br><sub>-,2,-,1,0</sub> |  | 0.5 | 0.1 | 1.1 | 12.1 |
| Gradey Dick | 72% | 17.7<br><sub>9,18,17,19,13</sub> | 7.1<br><sub>9,5,5,2,5</sub> |  | 3.1<br><sub>2,0,6,11,3</sub> |  | 1.3<br><sub>0,0,2,3,3</sub> |  | 0.7<br><sub>1,1,1,0,1</sub> |  | 0.7 | 0.2 | 0.8 | 11.5 |
| Cam Christie | 64% | 12.3<br><sub>-,15,-,9,6</sub> | 4.4<br><sub>-,7,-,11,0</sub> |  | 1.7<br><sub>-,1,-,3,0</sub> |  | 1.0<br><sub>-,2,-,1,1</sub> |  | 0.5<br><sub>-,1,-,3,0</sub> |  | 0.5 | 0.1 | 0.7 | 7.2 |
| Zeke Nnaji | 38% | 11.2<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.5 | 0.6 | 6.6 |
| Nick Martinelli | 52% | 11.0<br><sub>3,11,-,9,-</sub> | 4.2<br><sub>0,4,-,6,-</sub> |  | 2.7<br><sub>1,5,-,1,-</sub> |  | 1.0<br><sub>0,3,-,0,-</sub> |  | 0.3<br><sub>0,0,-,0,-</sub> |  | 0.3 | 0.2 | 0.6 | 7.8 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-26/`._
