# NBA model · Sun 29 Nov 2026 (US date)

Updated **Mon 30 Nov, 12:21 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-11-29/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu PTS over 34.5 (35+) | MIN @ SAC | draftkings | 18.60 | 16.56 | 9.42 | 10.6% | 5.0% | 6.0% | +12.3% | +97.5% | 0.2% |
| Ayo Dosunmu PA over 39.5 (40+) | MIN @ SAC | draftkings | 15.80 | 14.25 | 8.32 | 12.0% | 5.9% | 7.0% | +10.9% | +89.8% | 0.2% |
| Ayo Dosunmu PRA over 44.5 (45+) | MIN @ SAC | draftkings | 14.40 | 13.30 | 8.19 | 12.2% | 6.5% | 7.5% | +8.4% | +75.8% | 0.2% |
| Ayo Dosunmu PTS over 29.5 (30+) | MIN @ SAC | draftkings | 8.20 | 7.59 | 4.71 | 21.2% | 11.4% | 13.2% | +8.1% | +74.3% | 0.3% |
| Ayo Dosunmu PA over 34.5 (35+) | MIN @ SAC | draftkings | 7.30 | 6.86 | 4.42 | 22.6% | 12.8% | 14.6% | +6.4% | +65.2% | 0.3% |
| Darius Acuff Jr. AST over 11.5 (12+) | MIN @ SAC | draftkings | 14.20 | 13.33 | 8.60 | 11.6% | 6.6% | 7.5% | +6.4% | +65.2% | 0.1% |
| Ayo Dosunmu PRA over 39.5 (40+) | MIN @ SAC | draftkings | 7.00 | 6.66 | 4.43 | 22.6% | 13.4% | 15.0% | +5.2% | +58.1% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| LAC @ GSW | Mon 30 Nov 12:30 | 108.9–112.7 | LAC 39% | 2.54 / 1.65 | GSW -3.5 | 221.5 | GSW -3.5 covers 51%; o215.5 63% |
| MIN @ SAC | Mon 30 Nov 13:00 | 119.6–109.2 | MIN 77% | 1.30 / 4.30 | SAC +10.5 | 228.5 | SAC +9.5 covers 47%; o218.5 71% |

### LAC @ GSW
Out: Jimmy Butler III (GSW), Stephen Curry (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW), Bradley Beal (LAC), Yanic Konan Niederhauser (LAC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Gui Santos PTS under 8.5 | LAC @ GSW | tab | 1.95 | 1.90 | 1.55 | 64.5% | 50.0% | 52.6% | +2.7% | +25.9% | 0.7% |
| Brandon Ingram PTS under 19.5 | LAC @ GSW | betright | 1.92 | 1.90 | 1.57 | 63.6% | 50.1% | 52.5% | +0.8% | +21.9% | 0.2% |
| Yaxel Lendeborg PTS under 19.5 | LAC @ GSW | tab | 1.95 | 1.94 | 1.71 | 58.4% | 50.0% | 51.6% | +0.7% | +14.1% | 0.2% |

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland | 100% | 32.1<br><sub>35,32,34,29,32</sub> | 19.4<br><sub>23,16,26,12,19</sub> | 18.5 · 18.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>0,1,1,3,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 6.9<br><sub>5,2,8,4,9</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>3,2,4,2,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.2 | 3.5 | 28.9 |
| Rui Hachimura | 100% | 30.8<br><sub>32,29,29,37,38</sub> | 14.2<br><sub>17,19,19,14,14</sub> | 13.5 · 13.5<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>7,8,3,12,7</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>2,1,3,5,4</sub> |  | 2.0<br><sub>2,4,2,1,4</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.8 | 0.3 | 1.4 | 21.2 |
| Brandon Ingram | 100% | 29.6<br><sub>-,-,27,26,32</sub> | 17.8<br><sub>-,-,16,18,15</sub> | 19.5 · 19.5<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>-,-,7,5,5</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 3.4<br><sub>-,-,4,4,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>-,-,0,2,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.5 | 2.4 | 26.3 |
| Derrick Jones Jr. | 100% | 26.1<br><sub>27,26,23,23,29</sub> | 9.0<br><sub>8,4,7,4,12</sub> | 7.5 · 7.5<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>2,7,4,2,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>1,1,3,1,0</sub> |  | 1.1<br><sub>0,1,1,0,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.9 | 0.7 | 1.0 | 14.1 |
| Brook Lopez | 100% | 25.4<br><sub>27,25,21,18,28</sub> | 12.4<br><sub>23,21,3,6,17</sub> | 10.5 · 10.5<br><sub>o 52% · u 48%</sub> | 5.0<br><sub>3,6,4,3,6</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>4,0,1,1,1</sub> |  | 1.5<br><sub>5,1,1,1,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.7 | 1.0 | 1.2 | 19.1 |
| Max Strus | 98% | 23.1<br><sub>32,29,26,21,23</sub> | 8.3<br><sub>18,5,8,0,9</sub> | 7.5 · 7.5<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>5,6,0,6,6</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>4,3,2,0,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>5,1,1,0,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.7 | 0.1 | 1.1 | 14.5 |
| Kris Dunn | 99% | 22.4<br><sub>20,19,23,22,22</sub> | 6.0<br><sub>6,3,9,12,2</sub> | 4.5 · 4.5<br><sub>o 54% · u 46%</sub> | 3.3<br><sub>2,4,5,6,7</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 3.6<br><sub>2,5,4,4,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.6<br><sub>1,1,0,0,0</sub> |  | 1.5 | 0.3 | 1.1 | 13.0 |
| Keaton Wagler | 99% | 17.8<br><sub>17,19,17,21,14</sub> | 8.1<br><sub>7,7,2,12,5</sub> | 8.5 · 7.5<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>5,7,1,2,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>2,3,2,0,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9<br><sub>1,1,0,0,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.6 | 0.1 | 1.4 | 12.8 |
| Isaiah Jackson | 98% | 13.1<br><sub>9,4,18,7,10</sub> | 5.7<br><sub>6,0,6,4,9</sub> |  | 3.8<br><sub>4,0,6,1,5</sub> |  | 1.1<br><sub>2,0,2,0,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.7 | 0.8 | 10.7 |
| Kobe Sanders | 98% | 11.5<br><sub>14,19,12,5,3</sub> | 4.3<br><sub>0,9,6,0,0</sub> |  | 1.3<br><sub>1,3,0,0,0</sub> |  | 1.1<br><sub>1,1,0,0,0</sub> |  | 0.5<br><sub>0,3,2,0,0</sub> |  | 0.5 | 0.1 | 0.6 | 6.7 |
| Gradey Dick | 64% | 9.5<br><sub>13,16,-,5,-</sub> | 3.9<br><sub>2,6,-,2,-</sub> |  | 1.5<br><sub>2,5,-,2,-</sub> |  | 0.5<br><sub>1,2,-,0,-</sub> |  | 0.3<br><sub>0,0,-,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.9 |
| Baba Miller | 71% | 7.6<br><sub>1,3,1,5,-</sub> | 3.7<br><sub>0,1,0,9,-</sub> |  | 1.2<br><sub>0,0,0,1,-</sub> |  | 0.9<br><sub>0,1,0,1,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.8 |
| Jalen Pickett | 52% | 6.1<br><sub>1,-,-,-,-</sub> | 2.2<br><sub>0,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |
| Blake Wesley | 52% | 6.1<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.0 |

</details>

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 100% | 32.6<br><sub>29,32,38,32,35</sub> | 16.9<br><sub>10,15,18,13,16</sub> | 15.5 · 15.5<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>3,3,7,2,4</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 3.9<br><sub>4,2,2,6,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>0,0,4,3,3</sub> | 2.5<br><sub>o 46% · u 53%</sub> | 1.1 | 0.3 | 1.7 | 25.7 |
| Yaxel Lendeborg | 100% | 32.0<br><sub>30,33,34,31,30</sub> | 18.9<br><sub>13,11,12,15,18</sub> | 19.5 · 19.5<br><sub>o 48% · u 52%</sub> | 7.3<br><sub>5,8,8,8,7</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>4,7,3,2,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>0,1,1,0,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.7 | 2.8 | 29.8 |
| Draymond Green | 100% | 25.7<br><sub>23,-,27,26,27</sub> | 5.9<br><sub>3,-,9,6,3</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>1,-,6,4,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 5.6<br><sub>2,-,3,11,2</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 0.7<br><sub>1,-,3,2,0</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.6 | 2.2 | 16.5 |
| De'Anthony Melton | 100% | 25.5<br><sub>19,25,27,27,27</sub> | 12.3<br><sub>0,9,2,24,17</sub> | 12.5 · 11.5<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>2,1,3,4,7</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>2,5,7,7,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>0,1,0,8,5</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.5 | 0.5 | 2.0 | 19.6 |
| Charles Bassey | 100% | 21.0<br><sub>22,25,26,22,23</sub> | 10.6<br><sub>10,16,13,10,12</sub> | 10.5 · 10.5<br><sub>o 50% · u 50%</sub> | 7.8<br><sub>8,13,9,7,5</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 1.1<br><sub>0,1,3,1,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.4 | 19.6 |
| Will Richard | 99% | 19.6<br><sub>27,27,17,17,22</sub> | 6.5<br><sub>20,15,3,3,2</sub> | 6.5 · 6.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>0,5,2,2,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.2<br><sub>3,0,2,1,2</sub> |  | 0.8<br><sub>1,1,1,1,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 1.0 | 0.2 | 0.8 | 10.0 |
| Al Horford | 99% | 17.0<br><sub>-,17,18,13,20</sub> | 5.5<br><sub>-,3,7,2,6</sub> | 5.5 · 5.5<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>-,2,3,2,9</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>-,2,2,2,4</sub> |  | 0.8<br><sub>-,0,1,0,2</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 0.5 | 0.7 | 0.6 | 11.1 |
| Gui Santos | 97% | 16.1<br><sub>17,23,23,24,8</sub> | 7.5<br><sub>6,8,13,22,5</sub> | 8.5 · 8.5<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>6,3,5,3,2</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 1.6<br><sub>6,0,3,1,0</sub> |  | 0.7<br><sub>0,0,3,2,1</sub> |  | 0.6 | 0.2 | 1.1 | 12.4 |
| Gary Payton II | 91% | 15.6<br><sub>16,24,13,17,17</sub> | 6.9<br><sub>8,2,8,9,7</sub> |  | 2.8<br><sub>8,1,1,3,3</sub> |  | 1.2<br><sub>2,1,0,1,2</sub> |  | 0.5<br><sub>2,0,0,1,1</sub> |  | 0.9 | 0.2 | 0.7 | 10.9 |
| Brandon Williams | 91% | 15.5<br><sub>-,-,-,13,13</sub> | 9.8<br><sub>-,-,-,14,6</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>-,-,-,2,2</sub> |  | 2.6<br><sub>-,-,-,3,2</sub> |  | 0.5<br><sub>-,-,-,0,1</sub> |  | 0.6 | 0.3 | 1.3 | 14.3 |
| Georges Niang | 98% | 15.3<br><sub>14,15,8,19,14</sub> | 6.7<br><sub>11,5,0,11,0</sub> |  | 2.3<br><sub>1,2,1,3,0</sub> |  | 1.0<br><sub>1,0,0,2,0</sub> |  | 1.0<br><sub>2,1,0,3,0</sub> |  | 0.3 | 0.1 | 0.7 | 10.0 |
| LJ Cryer | 76% | 8.4<br><sub>19,12,11,-,2</sub> | 4.3<br><sub>9,9,3,-,2</sub> |  | 0.8<br><sub>0,0,0,-,0</sub> |  | 0.9<br><sub>2,1,2,-,0</sub> |  | 0.6<br><sub>3,1,1,-,0</sub> |  | 0.2 | 0.0 | 0.4 | 6.0 |
| Graham Ike | 72% | 7.1<br><sub>15,4,-,-,-</sub> | 3.4<br><sub>2,5,-,-,-</sub> |  | 1.7<br><sub>2,0,-,-,-</sub> |  | 0.8<br><sub>2,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 5.8 |
| Malevy Leons | 63% | 6.0<br><sub>7,4,-,-,2</sub> | 1.8<br><sub>2,0,-,-,0</sub> |  | 1.1<br><sub>1,2,-,-,0</sub> |  | 0.4<br><sub>0,1,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 3.3 |

</details>


### MIN @ SAC
Out: Zach LaVine (SAC), Jonathan Mogbo (SAC), Maxime Raynaud (SAC), Ben Simmons (SAC), LaMelo Ball (MIN), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Malik Monk PTS over 7.5 (8+) | MIN @ SAC | sportsbet | 1.93 | 1.90 | 1.61 | 62.2% | 50.4% | 52.5% | +1.2% | +19.7% | 0.3% |
| Ayo Dosunmu PTS over 19.5 (20+) | MIN @ SAC | draftkings | 1.94 | 1.93 | 1.68 | 59.6% | 50.0% | 51.7% | +0.5% | +15.8% | 0.1% |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 99% | 35.4<br><sub>32,34,30,35,37</sub> | 22.7<br><sub>6,19,23,16,27</sub> | 19.5 · 19.5<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>4,2,3,3,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 5.1<br><sub>4,2,5,4,8</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>2,1,4,4,4</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.3 | 2.5 | 32.3 |
| Jaden McDaniels | 99% | 35.1<br><sub>39,36,34,37,29</sub> | 20.9<br><sub>17,25,34,32,13</sub> | 19.5 · 19.5<br><sub>o 50% · u 50%</sub> | 6.1<br><sub>3,5,10,10,8</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>1,4,6,5,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>4,1,4,4,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.4 | 0.9 | 1.9 | 31.0 |
| Jonathan Kuminga | 91% | 34.0<br><sub>35,37,26,32,40</sub> | 17.3<br><sub>23,16,15,7,19</sub> | 15.5 · 16.5<br><sub>o 51% · u 49%</sub> | 6.0<br><sub>3,4,5,5,6</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>3,2,4,1,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>2,2,1,0,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.6 | 2.0 | 26.4 |
| Rudy Gobert | 99% | 32.6<br><sub>35,32,27,32,35</sub> | 10.9<br><sub>9,7,7,9,13</sub> | 9.5 · 9.5<br><sub>o 51% · u 49%</sub> | 11.3<br><sub>7,11,6,7,5</sub> | 10.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>0,2,3,0,6</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.2 | 1.5 | 24.4 |
| Terrence Shannon Jr. | 98% | 28.6<br><sub>21,26,24,20,30</sub> | 17.3<br><sub>10,15,17,8,14</sub> | 16.5 · 16.5<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>4,5,1,2,6</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 3.7<br><sub>3,2,5,3,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>0,3,2,0,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.7 | 0.1 | 1.6 | 24.5 |
| Bones Hyland | 99% | 25.6<br><sub>15,16,16,17,28</sub> | 15.7<br><sub>6,7,14,9,16</sub> | 14.5 · 14.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>1,0,2,1,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>1,4,6,2,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>1,1,4,1,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.3 | 1.6 | 23.1 |
| Trey Lyles | 99% | 23.3<br><sub>16,12,24,23,23</sub> | 7.9<br><sub>8,3,9,9,5</sub> | 7.5 · 7.5<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>6,3,3,10,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>1,1,2,1,2</sub> |  | 1.1<br><sub>2,1,0,3,1</sub> |  | 0.7 | 0.3 | 0.8 | 14.4 |
| Joan Beringer | 98% | 17.5<br><sub>13,16,19,16,13</sub> | 6.0<br><sub>5,0,0,4,2</sub> |  | 6.0<br><sub>3,4,4,5,4</sub> |  | 0.5<br><sub>0,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.4 | 0.7 | 12.4 |
| Zyon Pullin | 52% | 9.5<br><sub>-,-,2,-,5</sub> | 3.5<br><sub>-,-,4,-,0</sub> |  | 1.3<br><sub>-,-,2,-,0</sub> |  | 1.3<br><sub>-,-,1,-,0</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.4 | 0.1 | 0.5 | 6.1 |
| Cody Williams | 48% | 8.2<br><sub>-,-,2,-,-</sub> | 0.1<br><sub>-,-,0,-,-</sub> |  | 1.1<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 1.5 |
| Isaiah Evans | 38% | 7.3<br><sub>-,-,2,-,-</sub> | 3.8<br><sub>-,-,2,-,-</sub> |  | 1.3<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 5.6 |
| Johni Broome | 38% | 6.8<br><sub>-,-,2,-,-</sub> | 2.5<br><sub>-,-,0,-,-</sub> |  | 1.8<br><sub>-,-,1,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.8 |

</details>

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 37.6<br><sub>35,36,40,33,37</sub> | 25.0<br><sub>36,18,21,12,22</sub> | 24.5 · 24.5<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>4,1,6,1,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 7.6<br><sub>6,12,8,4,9</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>6,2,2,0,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.3 | 4.0 | 36.4 |
| De'Andre Hunter | 91% | 36.6<br><sub>35,37,41,38,39</sub> | 15.9<br><sub>7,30,20,15,15</sub> | 14.5 · 14.5<br><sub>o 52% · u 48%</sub> | 5.2<br><sub>1,6,6,7,7</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>4,2,2,8,3</sub> |  | 1.9<br><sub>1,5,2,1,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.3 | 1.8 | 23.6 |
| Keegan Murray | 98% | 36.3<br><sub>31,40,40,39,42</sub> | 14.1<br><sub>12,13,15,14,18</sub> | 14.5 · 14.5<br><sub>o 47% · u 53%</sub> | 5.6<br><sub>7,7,12,2,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>3,4,0,1,2</sub> |  | 1.5<br><sub>0,2,0,2,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 1.1 | 1.3 | 21.5 |
| Domantas Sabonis | 99% | 34.0<br><sub>24,38,32,30,37</sub> | 16.8<br><sub>8,19,15,20,27</sub> | 14.5 · 14.5<br><sub>o 52% · u 48%</sub> | 12.6<br><sub>13,16,17,12,10</sub> | 12.5<br><sub>o 48% · u 52%</sub> | 5.6<br><sub>8,1,4,8,6</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 0.4<br><sub>0,1,0,0,1</sub> |  | 0.8 | 0.3 | 3.0 | 35.0 |
| Precious Achiuwa | 98% | 21.2<br><sub>8,-,22,10,17</sub> | 9.1<br><sub>0,-,5,9,11</sub> | 6.5 · 6.5<br><sub>o 54% · u 46%</sub> | 5.6<br><sub>0,-,7,3,4</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>0,-,1,0,2</sub> |  | 0.3<br><sub>0,-,0,0,1</sub> |  | 0.8 | 0.8 | 1.1 | 15.8 |
| Emanuel Sharp | 99% | 20.2<br><sub>14,10,16,13,25</sub> | 6.9<br><sub>6,3,3,0,9</sub> | 6.5 · 6.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>2,0,0,1,2</sub> |  | 1.2<br><sub>1,1,0,2,3</sub> |  | 1.1<br><sub>1,1,1,0,3</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.2 | 0.7 | 9.8 |
| Malik Monk | 99% | 17.8<br><sub>20,12,10,16,13</sub> | 10.0<br><sub>8,2,3,15,5</sub> | 7.5 · 7.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>1,0,0,3,0</sub> |  | 3.3<br><sub>2,3,1,4,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>2,0,0,4,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.5 | 0.3 | 1.4 | 15.1 |
| Leaky Black | 91% | 17.7<br><sub>17,19,4,13,20</sub> | 4.3<br><sub>3,0,2,3,3</sub> |  | 2.7<br><sub>0,3,0,3,4</sub> |  | 1.2<br><sub>2,1,0,3,2</sub> |  | 0.5<br><sub>1,0,0,1,1</sub> |  | 0.9 | 0.5 | 0.5 | 8.3 |
| Dylan Cardwell | 98% | 13.9<br><sub>12,10,6,11,9</sub> | 4.0<br><sub>6,0,0,0,0</sub> |  | 5.0<br><sub>4,4,1,7,3</sub> |  | 1.1<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 0.7 | 10.2 |
| Daeqwon Plowden | 58% | 10.9<br><sub>4,-,-,1,-</sub> | 4.1<br><sub>3,-,-,1,-</sub> |  | 1.2<br><sub>0,-,-,0,-</sub> |  | 0.5<br><sub>0,-,-,0,-</sub> |  | 0.5<br><sub>1,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.8 |
| Alex Karaban | 63% | 9.4<br><sub>4,-,-,1,2</sub> | 1.7<br><sub>0,-,-,0,0</sub> |  | 1.4<br><sub>1,-,-,0,1</sub> |  | 0.5<br><sub>0,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 3.5 |
| Gabe Vincent | 64% | 9.3<br><sub>-,-,-,3,-</sub> | 2.9<br><sub>-,-,-,0,-</sub> |  | 0.9<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.6 |
| Mason Plumlee | 36% | 7.4<br><sub>4,-,-,-,-</sub> | 2.1<br><sub>0,-,-,-,-</sub> |  | 2.5<br><sub>2,-,-,-,-</sub> |  | 0.7<br><sub>1,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.5 | 5.3 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-11-29/`._
