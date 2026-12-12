# NBA model · Sat 12 Dec 2026 (US date)

Updated **Sat 12 Dec, 09:02 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-12/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trae Young AST over 15.5 (16+) | CHA @ WAS | draftkings | 22.00 | 19.01 | 11.39 | 8.8% | 4.2% | 5.3% | +15.8% | +93.1% | 0.2% |
| Jalen Johnson STL over 2.5 (3+) | ATL @ POR | draftkings | 9.30 | 8.17 | 5.04 | 19.8% | 10.1% | 12.2% | +13.8% | +84.4% | 0.4% |
| Trae Young AST over 13.5 (14+) | CHA @ WAS | draftkings | 10.00 | 8.83 | 5.50 | 18.2% | 9.3% | 11.3% | +13.3% | +82.0% | 0.4% |
| Alex Sarr BLK over 2.5 (3+) | CHA @ WAS | draftkings | 9.80 | 8.76 | 5.59 | 17.9% | 9.5% | 11.4% | +11.8% | +75.5% | 0.3% |
| Devin Booker AST over 9.5 (10+) | MIN @ PHX | draftkings | 17.80 | 16.05 | 10.37 | 9.6% | 5.2% | 6.2% | +10.9% | +71.6% | 0.2% |
| Dyson Daniels STL over 4.5 (5+) | ATL @ POR | draftkings | 8.50 | 7.67 | 4.97 | 20.1% | 11.0% | 13.0% | +10.8% | +70.9% | 0.4% |
| Dyson Daniels STL over 5.5 (6+) | ATL @ POR | draftkings | 16.20 | 14.66 | 9.55 | 10.5% | 5.8% | 6.8% | +10.5% | +69.6% | 0.2% |
| Donovan Clingan REB over 17.5 (18+) | ATL @ POR | draftkings | 11.60 | 10.55 | 6.94 | 14.4% | 8.1% | 9.5% | +10.0% | +67.2% | 0.2% |
| Donovan Clingan REB over 19.5 (20+) | ATL @ POR | draftkings | 21.00 | 19.19 | 12.76 | 7.8% | 4.5% | 5.2% | +9.4% | +64.5% | 0.1% |
| Jalen Johnson STL over 3.5 (4+) | ATL @ POR | draftkings | 21.00 | 19.27 | 12.90 | 7.8% | 4.5% | 5.2% | +9.0% | +62.8% | 0.1% |
| Franz Wagner PTS over 39.5 (40+) | ORL @ PHI | draftkings | 16.60 | 15.36 | 10.45 | 9.6% | 5.6% | 6.5% | +8.1% | +58.9% | 0.1% |
| Joel Embiid PA over 44.5 (45+) | ORL @ PHI | draftkings | 23.00 | 21.32 | 14.56 | 6.9% | 4.1% | 4.7% | +7.9% | +57.9% | 0.1% |
| Devin Booker AST over 7.5 (8+) | MIN @ PHX | draftkings | 6.29 | 5.85 | 4.02 | 24.9% | 14.9% | 17.1% | +7.6% | +56.5% | 0.4% |
| Bam Adebayo AST over 5.5 (6+) | NYK @ MIA | draftkings | 7.40 | 6.89 | 4.76 | 21.0% | 12.6% | 14.5% | +7.3% | +55.5% | 0.3% |
| Anthony Davis AST over 5.5 (6+) | CHA @ WAS | draftkings | 10.80 | 10.12 | 7.08 | 14.1% | 8.6% | 9.9% | +6.7% | +52.6% | 0.2% |
| Tyrese Maxey AST over 9.5 (10+) | ORL @ PHI | draftkings | 18.80 | 17.61 | 12.32 | 8.1% | 5.0% | 5.7% | +6.7% | +52.5% | 0.1% |
| Robert Williams III REB over 13.5 (14+) | ATL @ POR | draftkings | 19.20 | 18.02 | 12.62 | 7.9% | 4.9% | 5.5% | +6.6% | +52.2% | 0.1% |
| Franz Wagner PTS over 44.5 (45+) | ORL @ PHI | draftkings | 31.00 | 29.24 | 20.76 | 4.8% | 3.0% | 3.4% | +6.0% | +49.3% | 0.1% |
| Alex Sarr BLK over 3.5 (4+) | CHA @ WAS | draftkings | 22.00 | 20.79 | 14.85 | 6.7% | 4.2% | 4.8% | +5.7% | +48.2% | 0.1% |
| Dyson Daniels STL over 3.5 (4+) | ATL @ POR | draftkings | 4.22 | 4.00 | 2.86 | 35.0% | 22.1% | 25.0% | +5.6% | +47.6% | 0.4% |
| Nikola Jokic AST over 15.5 (16+) | DEN @ UTA | draftkings | 18.20 | 17.24 | 12.36 | 8.1% | 5.1% | 5.8% | +5.5% | +47.3% | 0.1% |
| Onyeka Okongwu STL over 2.5 (3+) | ATL @ POR | draftkings | 8.50 | 8.06 | 5.79 | 17.3% | 11.0% | 12.4% | +5.4% | +46.9% | 0.2% |
| Tyrese Maxey AST over 7.5 (8+) | ORL @ PHI | draftkings | 6.52 | 6.20 | 4.48 | 22.3% | 14.3% | 16.1% | +5.1% | +45.7% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Johnson STL over 1.5 (2+) | ATL @ POR | draftkings | 3.50 | 3.29 | 2.32 | 43.1% | 26.7% | 30.4% | +6.3% | +51.0% | 0.6% |
| Alex Sarr BLK over 1.5 (2+) | CHA @ WAS | draftkings | 3.66 | 3.46 | 2.45 | 40.8% | 25.5% | 28.9% | +5.9% | +49.2% | 0.6% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| MIL @ MEM | Sun 13 Dec 09:00 | 108.1–116.4 | MIL 28% | 3.61 / 1.38 | MEM -8.5 | 224.5 | MEM -9.5 covers 47%; o226.5 45% |
| CHA @ WAS | Sun 13 Dec 11:00 | 113.5–109.8 | CHA 61% | 1.65 / 2.54 | WAS +3.5 | 223.5 | WAS -1.5 covers 36%; o217.5 62% |
| ORL @ PHI | Sun 13 Dec 11:30 | 111.5–111.3 | ORL 51% | 1.96 / 2.04 | PHI +0.5 | 222.5 | PHI -3.5 covers 40%; o215.5 65% |
| GSW @ CLE | Sun 13 Dec 12:00 | 114.7–116.6 | GSW 45% | 2.24 / 1.80 | CLE -2.5 | 231.5 | CLE -3.5 covers 46%; o233.5 45% |
| NYK @ MIA | Sun 13 Dec 12:30 | 114.8–114.9 | NYK 50% | 2.00 / 2.00 | MIA +0.5 | 229.5 | MIA -2.5 covers 44%; o223.5 63% |
| MIN @ PHX | Sun 13 Dec 13:00 | 113.6–113.3 | MIN 51% | 1.95 / 2.05 | PHX +0.5 | 226.5 | PHX +2.5 covers 55%; o215.5 73% |
| DEN @ UTA | Sun 13 Dec 13:30 | 119.0–115.3 | DEN 60% | 1.66 / 2.51 | UTA +3.5 | 234.5 | UTA +5.5 covers 55%; o236.5 45% |
| ATL @ POR | Sun 13 Dec 14:00 | 112.3–112.7 | ATL 49% | 2.03 / 1.97 | POR +0.5 | 224.5 | POR -1.5 covers 48%; o228.5 42% |

### MIL @ MEM
Out: Cameron Boozer (MEM), GG Jackson (MEM), Ty Jerome (MEM), Kasparas Jakucionis (MIL), Kam Jones (MIL), Kyle Kuzma (MIL), Myles Turner (MIL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cam Spencer PTS under 16.5 | MIL @ MEM | draftkings | 1.98 | 1.98 | 1.61 | 62.1% | 47.2% | 50.5% | +0.1% | +23.1% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 108.1–116.4 | MIL 28% | 3.61 / 1.38 | MEM -8.5 | 224.5 | MEM -9.5 covers 47%; o226.5 45% |
| Expected (weighted by chance each plays) | 108.1–116.3 | MIL 28% | 3.53 / 1.40 | MEM -8.5 | 224.5 | MEM -9.5 covers 46%; o226.5 45% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Gary Trent Jr. (MIL) | Questionable | 55% | 11.4 | 4.9 | 0.8 | 0.5 | 0.7 | 0.4 | 0.1 | 0.4 | 6.2 | small |

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro | 99% | 34.6<br><sub>-,32,35,30,38</sub> | 22.8<br><sub>-,19,19,20,25</sub> | 21.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>-,3,5,4,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 5.1<br><sub>-,6,7,3,7</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.8<br><sub>-,2,3,4,5</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.3 | 2.9 | 32.6 |
| Jaime Jaquez Jr. | 99% | 29.3<br><sub>-,-,21,25,32</sub> | 15.5<br><sub>-,-,4,19,20</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 5.4<br><sub>-,-,3,8,7</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>-,-,3,3,5</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>-,-,0,1,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.3 | 2.0 | 24.6 |
| Kel'el Ware | 99% | 27.8<br><sub>31,29,30,32,28</sub> | 12.4<br><sub>30,20,18,8,9</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 9.6<br><sub>13,11,13,9,10</sub> | 9.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>1,5,2,1,1</sub> |  | 1.1<br><sub>2,2,0,0,3</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.9 | 1.8 | 1.6 | 23.8 |
| Ryan Rollins | 99% | 27.3<br><sub>38,34,33,29,17</sub> | 14.0<br><sub>28,21,13,12,4</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>4,7,0,5,1</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.7<br><sub>6,8,6,5,2</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>7,5,3,2,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.4 | 2.4 | 22.8 |
| Brayden Burries | 99% | 26.0<br><sub>37,15,19,22,26</sub> | 12.3<br><sub>20,7,10,7,13</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 5.9<br><sub>7,5,9,3,8</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 3.0<br><sub>5,3,1,5,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.1<br><sub>1,0,1,1,1</sub> |  | 0.9 | 0.2 | 1.7 | 21.3 |
| Pete Nance | 98% | 22.1<br><sub>28,19,18,13,22</sub> | 6.7<br><sub>9,7,8,5,10</sub> |  | 3.7<br><sub>4,5,5,2,3</sub> |  | 1.6<br><sub>3,3,2,0,1</sub> |  | 0.9<br><sub>1,1,2,1,2</sub> |  | 0.5 | 0.5 | 0.8 | 12.1 |
| Nate Ament | 98% | 21.1<br><sub>20,16,10,16,25</sub> | 6.8<br><sub>2,0,0,2,19</sub> | 8.5 · –<br><sub>o 43% · u 57%</sub> | 3.6<br><sub>7,2,1,0,5</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 0.9<br><sub>1,1,0,1,2</sub> |  | 0.6<br><sub>0,0,0,0,1</sub> |  | 0.6 | 0.4 | 1.1 | 11.4 |
| Ousmane Dieng | 80% | 18.1<br><sub>28,31,23,26,11</sub> | 7.2<br><sub>13,17,7,9,4</sub> | 8.5 · –<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>9,7,3,6,1</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>9,7,4,6,1</sub> | 3.5<br><sub>o 37% · u 63%</sub> | 0.8<br><sub>3,3,1,1,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.5 | 0.3 | 1.0 | 12.8 |
| AJ Green | 91% | 17.8<br><sub>24,23,20,17,15</sub> | 6.8<br><sub>5,17,12,13,5</sub> |  | 1.8<br><sub>2,3,4,2,1</sub> |  | 1.2<br><sub>3,2,2,1,1</sub> |  | 1.3<br><sub>1,5,4,4,1</sub> |  | 0.3 | 0.1 | 0.6 | 9.8 |
| Cormac Ryan | 48% | 16.8<br><sub>-,-,-,-,-</sub> | 7.8<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.3 | 1.1 | 10.9 |
| Jericho Sims | 38% | 11.7<br><sub>-,-,-,7,-</sub> | 2.7<br><sub>-,-,-,1,-</sub> |  | 3.0<br><sub>-,-,-,1,-</sub> |  | 0.9<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.2 | 0.6 | 6.5 |
| Caris LeVert | 52% | 10.3<br><sub>-,16,-,4,-</sub> | 3.5<br><sub>-,6,-,0,-</sub> |  | 1.3<br><sub>-,1,-,0,-</sub> |  | 1.0<br><sub>-,1,-,0,-</sub> |  | 0.2<br><sub>-,0,-,0,-</sub> |  | 0.4 | 0.3 | 0.5 | 5.8 |

</details>

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward | 99% | 28.6<br><sub>31,29,32,28,34</sub> | 18.1<br><sub>16,24,12,9,17</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 7.6<br><sub>13,3,10,8,8</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>4,4,3,2,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>1,4,2,1,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.6 | 2.1 | 29.6 |
| Cam Spencer | 99% | 28.3<br><sub>26,27,28,32,37</sub> | 15.4<br><sub>6,21,10,24,15</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>4,0,7,5,6</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 7.6<br><sub>6,7,5,7,6</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>1,1,2,5,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.2 | 1.7 | 26.6 |
| Jaylen Wells | 99% | 25.3<br><sub>27,27,23,26,26</sub> | 12.3<br><sub>13,5,10,9,7</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>4,4,3,6,4</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.7<br><sub>1,0,2,1,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>3,1,2,2,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.2 | 0.8 | 17.4 |
| Taylor Hendricks | 97% | 22.6<br><sub>23,23,22,18,28</sub> | 11.3<br><sub>14,13,12,8,10</sub> |  | 4.9<br><sub>3,6,4,5,7</sub> |  | 1.3<br><sub>0,2,0,0,2</sub> |  | 1.4<br><sub>3,3,2,1,0</sub> |  | 0.9 | 0.6 | 1.1 | 17.5 |
| Kris Murray | 97% | 21.9<br><sub>33,30,30,27,23</sub> | 6.1<br><sub>15,7,3,9,5</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>1,7,7,7,1</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>3,3,0,4,1</sub> |  | 0.5<br><sub>1,1,0,1,1</sub> |  | 1.1 | 0.5 | 0.7 | 11.3 |
| Zach Edey | 96% | 19.0<br><sub>-,-,22,22,19</sub> | 8.7<br><sub>-,-,8,9,5</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 8.0<br><sub>-,-,5,7,11</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 1.0<br><sub>-,-,0,1,1</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.5 | 1.1 | 1.2 | 17.7 |
| Scotty Pippen Jr. | 98% | 18.8<br><sub>-,-,-,-,19</sub> | 10.0<br><sub>-,-,-,-,11</sub> |  | 2.7<br><sub>-,-,-,-,1</sub> |  | 3.8<br><sub>-,-,-,-,1</sub> |  | 0.9<br><sub>-,-,-,-,2</sub> |  | 1.2 | 0.3 | 1.6 | 16.5 |
| Jerami Grant | 99% | 18.0<br><sub>-,-,-,-,-</sub> | 9.9<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.5 | 0.9 | 13.2 |
| Isaiah Stewart | 99% | 17.9<br><sub>19,23,18,21,20</sub> | 9.1<br><sub>14,9,6,13,8</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>7,7,5,7,6</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 0.9<br><sub>0,0,0,2,0</sub> |  | 0.5<br><sub>2,1,0,0,0</sub> |  | 0.4 | 0.9 | 0.9 | 14.6 |
| Javon Small | 98% | 15.0<br><sub>15,15,16,8,11</sub> | 7.3<br><sub>2,4,4,6,5</sub> |  | 2.5<br><sub>1,5,3,3,3</sub> |  | 3.3<br><sub>2,4,1,1,3</sub> |  | 0.8<br><sub>0,0,1,0,1</sub> |  | 0.6 | 0.1 | 0.9 | 13.1 |
| Olivier-Maxence Prosper | 86% | 13.6<br><sub>7,12,-,6,12</sub> | 7.3<br><sub>0,0,-,0,8</sub> |  | 2.8<br><sub>2,1,-,2,1</sub> |  | 0.9<br><sub>0,2,-,0,0</sub> |  | 0.6<br><sub>0,0,-,0,1</sub> |  | 0.5 | 0.2 | 0.6 | 11.0 |
| Jahmai Mashack | 86% | 12.6<br><sub>19,12,16,23,11</sub> | 3.1<br><sub>3,0,5,0,0</sub> |  | 1.7<br><sub>2,3,4,4,2</sub> |  | 1.6<br><sub>2,0,3,0,2</sub> |  | 0.2<br><sub>0,0,1,0,0</sub> |  | 0.7 | 0.3 | 0.7 | 6.4 |
| Quinten Post | 64% | 6.3<br><sub>-,-,-,2,1</sub> | 2.6<br><sub>-,-,-,0,0</sub> |  | 1.6<br><sub>-,-,-,1,1</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.5 |
| Lawson Lovering | 80% | 6.1<br><sub>13,14,3,2,-</sub> | 1.9<br><sub>1,2,2,0,-</sub> |  | 1.6<br><sub>2,3,0,1,-</sub> |  | 0.3<br><sub>0,1,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.2 | 0.4 | 3.9 |

</details>


### CHA @ WAS
Out: Justin Champagnie (WAS), Tristan Vukcevic (WAS), Jamir Watkins (WAS), PJ Hall (CHA), Kon Knueppel (CHA), Liam McNeeley (CHA), Hannes Steinbach (CHA)

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid | 99% | 32.8<br><sub>38,29,32,40,36</sub> | 19.1<br><sub>27,16,9,24,22</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 8.4<br><sub>4,10,3,14,8</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>2,4,1,1,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>1,2,1,3,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.8 | 2.1 | 30.1 |
| Brandon Miller | 99% | 31.3<br><sub>33,32,35,29,32</sub> | 20.6<br><sub>4,24,12,18,11</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>1,3,3,4,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>3,6,3,2,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.0<br><sub>0,2,2,2,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.6 | 2.2 | 28.5 |
| Moussa Diabate | 91% | 30.2<br><sub>-,30,31,31,36</sub> | 10.1<br><sub>-,7,10,19,15</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 10.7<br><sub>-,7,9,11,9</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>-,6,3,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.0<br><sub>-,0,0,0,0</sub> |  | 1.1 | 0.9 | 1.4 | 23.4 |
| Grayson Allen | 98% | 28.3<br><sub>26,26,27,35,34</sub> | 14.2<br><sub>16,11,10,13,15</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>1,3,9,4,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>2,3,3,3,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.4<br><sub>2,3,2,2,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.2 | 1.6 | 21.0 |
| Coby White | 99% | 27.2<br><sub>31,31,30,31,33</sub> | 20.2<br><sub>37,32,25,20,21</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>3,2,3,2,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>4,2,4,3,9</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>5,7,4,4,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.2 | 2.3 | 28.0 |
| Grant Williams | 96% | 20.0<br><sub>22,23,23,19,19</sub> | 7.6<br><sub>7,9,13,0,11</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>4,4,4,4,0</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>1,0,1,1,0</sub> |  | 1.1<br><sub>2,1,3,0,3</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.6 | 0.4 | 0.8 | 12.5 |
| Dennis Schroder | 72% | 17.3<br><sub>-,-,-,16,15</sub> | 6.2<br><sub>-,-,-,8,1</sub> | 5.5 · –<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>-,-,-,2,0</sub> |  | 2.9<br><sub>-,-,-,1,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.5<br><sub>-,-,-,1,0</sub> |  | 0.7 | 0.1 | 1.3 | 11.1 |
| Sion James | 99% | 17.1<br><sub>23,17,13,13,15</sub> | 4.3<br><sub>2,1,6,4,3</sub> |  | 2.8<br><sub>2,2,6,2,4</sub> |  | 1.7<br><sub>4,0,1,0,0</sub> |  | 0.4<br><sub>0,0,0,0,1</sub> |  | 0.6 | 0.1 | 0.5 | 8.8 |
| Ryan Kalkbrenner | 99% | 15.7<br><sub>26,18,16,11,13</sub> | 4.6<br><sub>8,6,4,0,2</sub> |  | 4.7<br><sub>6,5,4,2,5</sub> |  | 1.0<br><sub>1,3,2,2,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.6 | 10.3 |
| Royce O'Neale | 52% | 14.0<br><sub>7,-,-,-,-</sub> | 4.2<br><sub>0,-,-,-,-</sub> |  | 2.5<br><sub>2,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.4 | 7.5 |
| Christian Anderson | 98% | 13.2<br><sub>17,23,22,9,7</sub> | 5.2<br><sub>5,7,4,3,2</sub> |  | 1.5<br><sub>2,3,5,0,0</sub> |  | 2.2<br><sub>8,6,3,0,0</sub> |  | 0.7<br><sub>1,1,0,1,0</sub> |  | 0.4 | 0.2 | 0.8 | 8.9 |
| Tidjane Salaun | 67% | 8.5<br><sub>-,11,11,5,-</sub> | 3.2<br><sub>-,2,6,2,-</sub> |  | 2.1<br><sub>-,6,1,2,-</sub> |  | 0.4<br><sub>-,0,1,0,-</sub> |  | 0.3<br><sub>-,0,1,0,-</sub> |  | 0.2 | 0.2 | 0.3 | 5.7 |

</details>

<details><summary>WAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Anthony Davis | 99% | 36.3<br><sub>-,38,37,40,33</sub> | 22.9<br><sub>-,20,19,37,15</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 10.9<br><sub>-,10,14,16,14</sub> | 10.5<br><sub>o 53% · u 47%</sub> | 3.4<br><sub>-,7,4,4,7</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.7<br><sub>-,0,0,0,0</sub> | 0.5<br><sub>o 48% · u 52%</sub> | 1.1 | 1.7 | 2.1 | 37.1 |
| AJ Dybantsa | 99% | 36.1<br><sub>36,33,35,35,35</sub> | 17.4<br><sub>16,17,25,22,16</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 7.6<br><sub>6,6,14,8,10</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>3,4,3,2,2</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.3<br><sub>2,2,1,2,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.5 | 2.0 | 28.2 |
| Kyshawn George | 99% | 35.1<br><sub>30,33,30,38,36</sub> | 17.3<br><sub>13,13,28,19,17</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>5,4,6,3,8</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>4,5,7,5,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>0,1,5,4,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 1.0 | 2.1 | 26.5 |
| Trae Young | 99% | 34.3<br><sub>31,31,30,35,33</sub> | 18.1<br><sub>19,26,12,15,26</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>3,2,2,2,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 10.1<br><sub>7,7,10,12,12</sub> | 8.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>4,5,3,2,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.2 | 2.5 | 30.9 |
| Alex Sarr | 99% | 26.3<br><sub>29,21,29,19,29</sub> | 10.2<br><sub>9,9,4,2,6</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>4,5,6,5,5</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>1,0,2,2,2</sub> |  | 1.1<br><sub>1,1,1,0,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.7 | 1.4 | 1.1 | 17.8 |
| Bilal Coulibaly | 99% | 23.1<br><sub>27,26,19,24,23</sub> | 7.0<br><sub>15,0,0,7,5</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>4,3,1,3,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>1,1,2,0,1</sub> |  | 0.7<br><sub>4,0,0,1,1</sub> |  | 0.9 | 0.7 | 0.8 | 11.7 |
| Tre Johnson | 98% | 17.4<br><sub>15,15,24,15,20</sub> | 7.2<br><sub>7,6,22,0,11</sub> |  | 1.6<br><sub>2,1,1,1,1</sub> |  | 0.8<br><sub>3,0,1,0,0</sub> |  | 1.1<br><sub>1,1,6,0,3</sub> |  | 0.5 | 0.1 | 0.7 | 9.6 |
| Will Riley | 96% | 13.9<br><sub>17,16,21,22,15</sub> | 5.5<br><sub>6,2,7,10,5</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>2,2,2,2,2</sub> |  | 1.0<br><sub>0,0,2,2,1</sub> |  | 0.5<br><sub>0,0,1,1,1</sub> |  | 0.5 | 0.1 | 0.6 | 8.2 |
| Khris Middleton | 91% | 13.8<br><sub>9,16,3,12,16</sub> | 4.2<br><sub>0,6,0,3,5</sub> |  | 1.8<br><sub>0,1,1,2,3</sub> |  | 1.1<br><sub>1,0,1,0,2</sub> |  | 0.4<br><sub>0,2,0,1,0</sub> |  | 0.4 | 0.1 | 0.8 | 7.2 |
| Deandre Ayton | 76% | 9.7<br><sub>21,10,10,-,-</sub> | 2.8<br><sub>4,4,4,-,-</sub> |  | 2.7<br><sub>7,2,2,-,-</sub> |  | 0.4<br><sub>0,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 5.8 |
| Bub Carrington | 48% | 9.6<br><sub>14,-,-,-,-</sub> | 3.2<br><sub>0,-,-,-,-</sub> |  | 1.1<br><sub>2,-,-,-,-</sub> |  | 1.2<br><sub>2,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.5 |
| John Ukomadu | 35% | 8.7<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.8 |
| Anthony Gill | 38% | 6.9<br><sub>4,-,-,-,-</sub> | 2.4<br><sub>0,-,-,-,-</sub> |  | 1.1<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |
| Tre Mann | 52% | 5.7<br><sub>9,-,2,-,-</sub> | 2.3<br><sub>2,-,0,-,-</sub> |  | 0.8<br><sub>2,-,0,-,-</sub> |  | 0.7<br><sub>0,-,0,-,-</sub> |  | 0.1<br><sub>0,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.7 |

</details>


### ORL @ PHI
Out: Jaylen Brown (PHI), Ariel Hukporti (PHI), Dean Wade (PHI), Paolo Banchero (ORL), Colin Castleton (ORL), Jonathan Isaac (ORL), Noah Penda (ORL)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.5–111.3 | ORL 51% | 1.96 / 2.04 | PHI +0.5 | 222.5 | PHI -3.5 covers 40%; o215.5 65% |
| Expected (weighted by chance each plays) | 111.3–111.5 | ORL 50% | 2.01 / 1.99 | PHI +0.5 | 222.5 | PHI -3.5 covers 41%; o215.5 65% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Alex Morales (ORL) | Questionable | 55% | 6.2 | 1.5 | 1.1 | 0.5 | 0.0 | 0.2 | 0.1 | 0.3 | 3.0 | small |

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Franz Wagner | 99% | 36.5<br><sub>30,37,37,37,38</sub> | 26.1<br><sub>23,31,26,37,21</sub> | 24.5 · –<br><sub>o 49% · u 51%</sub> | 6.6<br><sub>4,6,12,7,5</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 6.7<br><sub>6,7,6,7,7</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>1,1,1,2,0</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 1.1 | 0.5 | 3.0 | 39.3 |
| Desmond Bane | 99% | 34.4<br><sub>29,34,36,35,34</sub> | 18.2<br><sub>7,27,22,20,19</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>3,6,2,3,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 3.2<br><sub>5,2,2,3,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 3.0<br><sub>1,4,7,3,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.5 | 1.9 | 25.5 |
| Wendell Carter Jr. | 99% | 31.8<br><sub>27,38,35,27,31</sub> | 12.0<br><sub>17,11,7,13,18</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 8.1<br><sub>7,10,9,7,11</sub> | 8.5<br><sub>o 46% · u 53%</sub> | 2.2<br><sub>4,2,2,2,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8<br><sub>2,0,0,1,0</sub> | 0.5<br><sub>o 53% · u 47%</sub> | 0.7 | 0.8 | 1.3 | 22.3 |
| Anthony Black | 99% | 29.3<br><sub>-,19,32,30,25</sub> | 12.2<br><sub>-,7,11,8,5</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>-,2,8,8,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>-,5,8,3,6</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>-,0,0,0,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.3 | 0.7 | 2.1 | 20.6 |
| Tristan da Silva | 96% | 27.5<br><sub>27,29,31,30,28</sub> | 11.5<br><sub>22,9,23,14,5</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>4,4,8,3,1</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>2,2,1,1,0</sub> |  | 2.0<br><sub>6,3,7,4,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.3 | 0.9 | 16.7 |
| Jalen Suggs | 98% | 26.6<br><sub>28,33,23,27,21</sub> | 10.6<br><sub>11,11,4,13,3</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>8,8,3,5,6</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 4.1<br><sub>11,6,4,1,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>2,3,1,1,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.5 | 2.3 | 18.8 |
| Goga Bitadze | 98% | 19.8<br><sub>33,25,18,29,26</sub> | 5.8<br><sub>4,4,5,8,6</sub> | 7.5 · –<br><sub>o 43% · u 57%</sub> | 6.3<br><sub>11,9,1,9,9</sub> | 7.5<br><sub>o 42% · u 58%</sub> | 1.3<br><sub>1,2,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.3 | 0.8 | 13.4 |
| Kevin Porter Jr. | 72% | 19.2<br><sub>-,-,13,14,22</sub> | 9.8<br><sub>-,-,0,5,24</sub> |  | 3.7<br><sub>-,-,5,4,5</sub> |  | 3.8<br><sub>-,-,3,2,3</sub> |  | 0.7<br><sub>-,-,0,0,3</sub> |  | 1.1 | 0.2 | 1.5 | 17.3 |
| Nikola Vucevic | 88% | 12.7<br><sub>26,19,15,8,10</sub> | 4.9<br><sub>15,3,6,0,0</sub> |  | 3.4<br><sub>9,5,1,2,3</sub> |  | 1.2<br><sub>2,1,0,0,0</sub> |  | 0.5<br><sub>1,1,0,0,0</sub> |  | 0.2 | 0.3 | 0.5 | 9.5 |
| Jevon Carter | 86% | 8.6<br><sub>26,6,-,1,6</sub> | 3.1<br><sub>17,5,-,0,0</sub> |  | 0.9<br><sub>5,1,-,0,0</sub> |  | 0.8<br><sub>3,2,-,0,0</sub> |  | 0.4<br><sub>5,1,-,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.8 |
| Jase Richardson | 52% | 7.3<br><sub>4,-,-,1,-</sub> | 2.6<br><sub>0,-,-,0,-</sub> |  | 0.8<br><sub>0,-,-,0,-</sub> |  | 0.7<br><sub>0,-,-,0,-</sub> |  | 0.2<br><sub>0,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.1 |
| Jamal Cain | 52% | 7.0<br><sub>6,-,-,1,-</sub> | 2.6<br><sub>0,-,-,0,-</sub> |  | 1.3<br><sub>1,-,-,0,-</sub> |  | 0.3<br><sub>0,-,-,0,-</sub> |  | 0.2<br><sub>0,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.2 |

</details>

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 96% | 36.5<br><sub>26,38,33,40,33</sub> | 23.8<br><sub>17,29,26,15,19</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>2,2,11,4,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 5.6<br><sub>7,4,7,4,4</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.4<br><sub>2,2,1,0,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.4 | 0.5 | 2.3 | 33.0 |
| VJ Edgecombe | 98% | 34.9<br><sub>31,34,32,36,30</sub> | 14.1<br><sub>14,11,26,15,7</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 5.4<br><sub>4,6,3,6,3</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 4.4<br><sub>7,6,4,6,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>1,1,5,2,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.5 | 0.5 | 1.5 | 23.9 |
| LeBron James | 99% | 34.4<br><sub>-,38,-,36,32</sub> | 18.8<br><sub>-,20,-,28,12</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>-,7,-,4,8</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>-,7,-,4,4</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>-,2,-,5,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.6 | 2.6 | 31.7 |
| Joel Embiid | 99% | 32.6<br><sub>-,35,-,35,27</sub> | 23.4<br><sub>-,14,-,24,14</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 8.4<br><sub>-,11,-,7,8</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>-,9,-,9,2</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.0<br><sub>-,0,-,2,0</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 0.9 | 1.4 | 3.0 | 36.5 |
| Kentavious Caldwell-Pope | 99% | 24.7<br><sub>25,21,34,24,25</sub> | 5.8<br><sub>14,8,6,4,3</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>2,4,4,0,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.5<br><sub>4,0,0,0,1</sub> |  | 0.9<br><sub>2,1,2,1,1</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 0.9 | 0.3 | 0.7 | 9.7 |
| Anfernee Simons | 99% | 24.0<br><sub>18,20,23,20,28</sub> | 10.0<br><sub>9,0,13,0,6</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>1,1,0,0,3</sub> |  | 1.5<br><sub>0,1,1,2,1</sub> |  | 1.8<br><sub>3,0,3,0,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.6 | 0.1 | 0.8 | 13.4 |
| Dominick Barlow | 72% | 21.0<br><sub>-,30,-,25,23</sub> | 7.1<br><sub>-,16,-,8,12</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>-,9,-,5,5</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 0.9<br><sub>-,1,-,0,2</sub> |  | 0.1<br><sub>-,0,-,0,0</sub> |  | 0.8 | 0.9 | 0.7 | 12.6 |
| Jabari Walker | 98% | 13.8<br><sub>23,10,24,12,9</sub> | 4.9<br><sub>6,5,6,4,0</sub> |  | 3.5<br><sub>5,3,7,4,2</sub> |  | 0.7<br><sub>0,0,1,0,0</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.2 | 0.5 | 9.1 |
| Adem Bona | 98% | 13.5<br><sub>27,10,27,13,13</sub> | 3.5<br><sub>8,0,14,0,6</sub> |  | 3.7<br><sub>7,4,15,2,3</sub> |  | 0.6<br><sub>2,0,3,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.7 | 7.7 |
| Justin Edwards | 64% | 8.7<br><sub>12,-,30,-,5</sub> | 3.4<br><sub>3,-,14,-,2</sub> |  | 1.1<br><sub>2,-,4,-,1</sub> |  | 0.5<br><sub>0,-,0,-,0</sub> |  | 0.3<br><sub>0,-,3,-,0</sub> |  | 0.4 | 0.1 | 0.3 | 4.9 |
| Labaron Philon Jr. | 71% | 8.5<br><sub>21,4,15,-,9</sub> | 3.5<br><sub>8,0,6,-,10</sub> |  | 1.0<br><sub>2,0,3,-,1</sub> |  | 0.9<br><sub>2,0,3,-,0</sub> |  | 0.2<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 5.4 |
| Rayan Rupert | 52% | 7.7<br><sub>27,-,4,-,-</sub> | 2.7<br><sub>10,-,0,-,-</sub> |  | 1.5<br><sub>7,-,3,-,-</sub> |  | 0.5<br><sub>1,-,1,-,-</sub> |  | 0.2<br><sub>1,-,0,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.7 |
| Tacko Fall | 63% | 7.3<br><sub>14,-,14,-,7</sub> | 2.3<br><sub>2,-,8,-,2</sub> |  | 2.0<br><sub>2,-,4,-,3</sub> |  | 0.2<br><sub>0,-,1,-,0</sub> |  | 0.0<br><sub>0,-,0,-,0</sub> |  | 0.2 | 0.6 | 0.4 | 4.5 |
| Caleb Love | 52% | 5.9<br><sub>16,-,3,-,-</sub> | 2.8<br><sub>2,-,0,-,-</sub> |  | 0.7<br><sub>1,-,1,-,-</sub> |  | 0.4<br><sub>0,-,0,-,-</sub> |  | 0.2<br><sub>0,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |

</details>


### GSW @ CLE
Out: Norchad Omier (CLE), Nae'Qwan Tomlin (CLE), Jimmy Butler III (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 114.7–116.6 | GSW 45% | 2.24 / 1.80 | CLE -2.5 | 231.5 | CLE -3.5 covers 46%; o233.5 45% |
| Expected (weighted by chance each plays) | 114.3–116.5 | GSW 44% | 2.27 / 1.79 | CLE -2.5 | 230.5 | CLE -3.5 covers 47%; o233.5 44% |
| if Draymond Green plays | 114.7–116.3 | GSW 46% | 2.20 / 1.84 | CLE -2.5 | 230.5 | CLE -3.5 covers 45%; o233.5 44% |
| if De'Anthony Melton plays | 114.5–116.2 | GSW 45% | 2.23 / 1.82 | CLE -2.5 | 230.5 | CLE -3.5 covers 46%; o233.5 44% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Draymond Green (GSW) | Questionable | 55% | 26.0 | 6.0 | 4.8 | 5.4 | 0.7 | 0.9 | 0.6 | 2.0 | 16.1 | full tables below |
| De'Anthony Melton (GSW) | Questionable | 55% | 24.2 | 10.0 | 3.7 | 3.3 | 1.7 | 1.5 | 0.5 | 1.6 | 17.0 | full tables below |
| Charles Bassey (GSW) | Questionable | 55% | 20.0 | 8.8 | 7.6 | 1.0 | 0.0 | 0.5 | 1.0 | 1.2 | 17.4 | small |
| Meleek Thomas (CLE) | Questionable | 55% | 17.4 | 8.2 | 2.0 | 1.4 | 1.2 | 0.9 | 0.2 | 0.8 | 11.6 | small |

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 98% | 35.2<br><sub>35,34,36,37,33</sub> | 17.1<br><sub>16,24,21,12,23</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 5.4<br><sub>4,2,3,9,7</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 4.2<br><sub>4,2,5,1,7</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>3,5,3,3,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.2 | 0.3 | 1.6 | 26.7 |
| Yaxel Lendeborg | 99% | 34.0<br><sub>30,38,34,26,33</sub> | 18.9<br><sub>18,26,22,8,25</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 7.5<br><sub>7,8,8,9,9</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>2,6,3,4,8</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>1,3,4,0,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.6 | 3.1 | 30.5 |
| Stephen Curry | 98% | 29.8<br><sub>-,-,-,31,27</sub> | 25.1<br><sub>-,-,-,47,23</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>-,-,-,2,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 4.8<br><sub>-,-,-,3,6</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>-,-,-,9,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.3 | 2.4 | 33.5 |
| Gui Santos | 98% | 25.3<br><sub>8,17,25,22,24</sub> | 10.5<br><sub>5,4,9,13,16</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 4.8<br><sub>2,0,5,8,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.7<br><sub>0,2,3,1,6</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.3<br><sub>1,0,1,2,4</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 1.0 | 0.3 | 1.3 | 17.9 |
| Georges Niang | 99% | 23.7<br><sub>14,20,14,25,24</sub> | 9.1<br><sub>0,9,5,2,9</sub> |  | 3.2<br><sub>0,4,0,4,3</sub> |  | 1.5<br><sub>0,2,0,0,4</sub> |  | 1.7<br><sub>0,3,1,0,1</sub> |  | 0.6 | 0.2 | 0.9 | 13.9 |
| Will Richard | 99% | 20.2<br><sub>22,9,12,9,18</sub> | 5.7<br><sub>2,3,0,0,2</sub> |  | 2.5<br><sub>2,2,4,0,4</sub> |  | 1.3<br><sub>2,1,2,3,0</sub> |  | 0.7<br><sub>0,1,0,0,0</sub> |  | 1.0 | 0.2 | 0.6 | 9.5 |
| Brandon Williams | 96% | 20.0<br><sub>13,14,18,15,18</sub> | 11.9<br><sub>6,9,15,13,12</sub> |  | 2.6<br><sub>2,3,4,1,3</sub> |  | 3.1<br><sub>2,5,2,1,2</sub> |  | 0.7<br><sub>1,1,1,0,1</sub> |  | 0.8 | 0.4 | 1.4 | 17.7 |
| Al Horford | 99% | 19.1<br><sub>20,16,16,7,22</sub> | 5.8<br><sub>6,2,5,0,12</sub> |  | 4.3<br><sub>9,7,5,3,4</sub> |  | 2.0<br><sub>4,1,3,0,4</sub> |  | 0.9<br><sub>2,0,1,0,4</sub> |  | 0.5 | 0.9 | 0.5 | 12.1 |
| Gary Payton II | 96% | 17.2<br><sub>17,12,14,-,14</sub> | 6.2<br><sub>7,2,6,-,0</sub> |  | 3.0<br><sub>3,1,2,-,3</sub> |  | 1.3<br><sub>2,1,0,-,1</sub> |  | 0.5<br><sub>1,0,0,-,0</sub> |  | 0.9 | 0.3 | 0.6 | 10.4 |
| LJ Cryer | 58% | 13.5<br><sub>2,-,-,-,3</sub> | 6.1<br><sub>2,-,-,-,6</sub> |  | 1.2<br><sub>0,-,-,-,0</sub> |  | 1.4<br><sub>0,-,-,-,0</sub> |  | 1.0<br><sub>0,-,-,-,2</sub> |  | 0.3 | 0.1 | 0.6 | 8.7 |
| Graham Ike | 80% | 11.7<br><sub>-,-,-,2,-</sub> | 4.5<br><sub>-,-,-,0,-</sub> |  | 2.7<br><sub>-,-,-,1,-</sub> |  | 1.1<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.4 | 0.5 | 8.3 |
| Malevy Leons | 52% | 10.2<br><sub>2,-,-,-,3</sub> | 2.5<br><sub>0,-,-,-,0</sub> |  | 1.9<br><sub>0,-,-,-,2</sub> |  | 0.6<br><sub>0,-,-,-,2</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.4 | 0.3 | 0.4 | 5.1 |

</details>

<details><summary>CLE players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell | 99% | 35.4<br><sub>35,36,36,37,29</sub> | 25.4<br><sub>27,27,22,31,20</sub> | 24.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>4,1,6,5,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 5.6<br><sub>9,3,4,8,3</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.6<br><sub>2,1,2,4,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.7 | 0.4 | 3.0 | 35.8 |
| James Harden | 99% | 35.1<br><sub>34,-,32,35,26</sub> | 19.1<br><sub>20,-,19,12,20</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>4,-,5,5,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 7.2<br><sub>9,-,9,5,4</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 2.6<br><sub>2,-,4,4,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.4 | 3.5 | 31.1 |
| Jarrett Allen | 96% | 29.9<br><sub>33,32,32,32,24</sub> | 13.7<br><sub>21,9,22,14,7</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 9.1<br><sub>11,12,12,9,4</sub> | 9.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>2,3,1,4,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.2 | 1.4 | 24.7 |
| Evan Mobley | 98% | 29.7<br><sub>-,-,-,-,25</sub> | 14.7<br><sub>-,-,-,-,2</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 7.6<br><sub>-,-,-,-,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>-,-,-,-,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.8 | 1.2 | 1.7 | 25.3 |
| Peyton Watson | 96% | 28.1<br><sub>27,28,28,31,22</sub> | 12.6<br><sub>11,17,18,18,2</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>2,2,4,4,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>1,3,2,0,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4<br><sub>2,1,1,4,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.9 | 1.2 | 1.6 | 19.2 |
| Jaylon Tyson | 98% | 25.6<br><sub>25,31,28,24,29</sub> | 9.3<br><sub>4,10,4,3,10</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>4,6,5,1,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>3,2,3,0,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4<br><sub>0,2,0,1,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.8 | 0.3 | 1.5 | 15.6 |
| Sam Merrill | 99% | 22.4<br><sub>20,29,23,26,18</sub> | 8.1<br><sub>3,20,14,5,4</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>1,5,3,0,1</sub> |  | 1.9<br><sub>2,3,2,5,1</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.5<br><sub>1,6,2,1,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.7 | 0.1 | 0.6 | 12.1 |
| Tyrese Proctor | 98% | 21.6<br><sub>17,19,21,20,27</sub> | 8.3<br><sub>10,2,2,8,6</sub> |  | 2.7<br><sub>0,1,1,2,4</sub> |  | 2.3<br><sub>1,3,2,1,1</sub> |  | 1.1<br><sub>1,0,0,1,0</sub> |  | 0.7 | 0.1 | 1.1 | 13.3 |
| Mario Hezonja | 88% | 14.4<br><sub>11,15,-,11,15</sub> | 6.1<br><sub>3,7,-,7,4</sub> |  | 3.9<br><sub>2,4,-,2,5</sub> |  | 1.2<br><sub>1,2,-,0,1</sub> |  | 0.7<br><sub>1,1,-,0,0</sub> |  | 0.4 | 0.1 | 0.7 | 11.2 |
| Thomas Bryant | 72% | 11.6<br><sub>12,16,16,16,-</sub> | 5.4<br><sub>2,4,7,6,-</sub> |  | 3.3<br><sub>4,7,6,3,-</sub> |  | 0.5<br><sub>0,0,0,0,-</sub> |  | 0.6<br><sub>0,0,1,1,-</sub> |  | 0.3 | 0.3 | 0.5 | 9.2 |
| Craig Porter Jr. | 36% | 7.4<br><sub>-,8,3,1,-</sub> | 1.7<br><sub>-,0,0,0,-</sub> |  | 1.4<br><sub>-,2,1,0,-</sub> |  | 1.3<br><sub>-,0,1,0,-</sub> |  | 0.1<br><sub>-,0,0,0,-</sub> |  | 0.4 | 0.2 | 0.5 | 4.4 |
| Zack Austin | 67% | 7.3<br><sub>-,-,3,4,9</sub> | 2.7<br><sub>-,-,3,0,6</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.5<br><sub>-,-,0,1,0</sub> |  | 0.2<br><sub>-,-,1,0,1</sub> |  | 0.3 | 0.1 | 0.4 | 3.4 |

</details>

<details><summary>if De'Anthony Melton plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell (CLE) | 99% | 35.5<br><sub>35,36,36,37,29</sub> | 25.3<br><sub>27,27,22,31,20</sub> | 24.5 · –<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>4,1,6,5,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 5.6<br><sub>9,3,4,8,3</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.6<br><sub>2,1,2,4,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.7 | 0.4 | 3.0 | 35.6 |
| James Harden (CLE) | 99% | 35.1<br><sub>34,-,32,35,26</sub> | 19.1<br><sub>20,-,19,12,20</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>4,-,5,5,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 7.2<br><sub>9,-,9,5,4</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 2.6<br><sub>2,-,4,4,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.5 | 3.5 | 31.1 |
| Jarrett Allen (CLE) | 96% | 29.9<br><sub>33,32,32,32,24</sub> | 13.7<br><sub>21,9,22,14,7</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 9.1<br><sub>11,12,12,9,4</sub> | 9.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>2,3,1,4,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.2 | 1.4 | 24.7 |
| Evan Mobley (CLE) | 98% | 29.7<br><sub>-,-,-,-,25</sub> | 14.6<br><sub>-,-,-,-,2</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 7.5<br><sub>-,-,-,-,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>-,-,-,-,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.8 | 1.2 | 1.7 | 25.2 |
| Peyton Watson (CLE) | 96% | 28.1<br><sub>27,28,28,31,22</sub> | 12.5<br><sub>11,17,18,18,2</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>2,2,4,4,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>1,3,2,0,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4<br><sub>2,1,1,4,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.9 | 1.2 | 1.6 | 19.1 |
| Jaylon Tyson (CLE) | 98% | 25.5<br><sub>25,31,28,24,29</sub> | 9.2<br><sub>4,10,4,3,10</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>4,6,5,1,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>3,2,3,0,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4<br><sub>0,2,0,1,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.8 | 0.3 | 1.4 | 15.5 |
| Sam Merrill (CLE) | 99% | 22.5<br><sub>20,29,23,26,18</sub> | 8.1<br><sub>3,20,14,5,4</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>1,5,3,0,1</sub> |  | 1.9<br><sub>2,3,2,5,1</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.5<br><sub>1,6,2,1,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.7 | 0.1 | 0.6 | 12.2 |
| Tyrese Proctor (CLE) | 98% | 21.7<br><sub>17,19,21,20,27</sub> | 8.3<br><sub>10,2,2,8,6</sub> |  | 2.7<br><sub>0,1,1,2,4</sub> |  | 2.4<br><sub>1,3,2,1,1</sub> |  | 1.1<br><sub>1,0,0,1,0</sub> |  | 0.7 | 0.1 | 1.1 | 13.4 |
| Mario Hezonja (CLE) | 88% | 14.4<br><sub>11,15,-,11,15</sub> | 6.1<br><sub>3,7,-,7,4</sub> |  | 3.8<br><sub>2,4,-,2,5</sub> |  | 1.2<br><sub>1,2,-,0,1</sub> |  | 0.7<br><sub>1,1,-,0,0</sub> |  | 0.4 | 0.1 | 0.8 | 11.2 |
| Thomas Bryant (CLE) | 72% | 11.7<br><sub>12,16,16,16,-</sub> | 5.4<br><sub>2,4,7,6,-</sub> |  | 3.4<br><sub>4,7,6,3,-</sub> |  | 0.5<br><sub>0,0,0,0,-</sub> |  | 0.6<br><sub>0,0,1,1,-</sub> |  | 0.3 | 0.3 | 0.5 | 9.3 |
| Craig Porter Jr. (CLE) | 36% | 7.5<br><sub>-,8,3,1,-</sub> | 1.8<br><sub>-,0,0,0,-</sub> |  | 1.4<br><sub>-,2,1,0,-</sub> |  | 1.3<br><sub>-,0,1,0,-</sub> |  | 0.1<br><sub>-,0,0,0,-</sub> |  | 0.4 | 0.2 | 0.5 | 4.5 |
| Zack Austin (CLE) | 67% | 7.4<br><sub>-,-,3,4,9</sub> | 2.7<br><sub>-,-,3,0,6</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.5<br><sub>-,-,0,1,0</sub> |  | 0.2<br><sub>-,-,1,0,1</sub> |  | 0.3 | 0.1 | 0.4 | 3.4 |
| Brandin Podziemski (GSW) | 98% | 34.5<br><sub>35,34,36,37,33</sub> | 16.2<br><sub>16,24,21,12,23</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>4,2,3,9,7</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 4.0<br><sub>4,2,5,1,7</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>3,5,3,3,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.2 | 0.3 | 1.5 | 25.5 |
| Yaxel Lendeborg (GSW) | 99% | 33.5<br><sub>30,38,34,26,33</sub> | 18.4<br><sub>18,26,22,8,25</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 7.6<br><sub>7,8,8,9,9</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>2,6,3,4,8</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>1,3,4,0,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.6 | 2.8 | 29.9 |
| Stephen Curry (GSW) | 98% | 28.7<br><sub>-,-,-,31,27</sub> | 23.8<br><sub>-,-,-,47,23</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>-,-,-,2,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 4.5<br><sub>-,-,-,3,6</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>-,-,-,9,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.3 | 2.2 | 31.7 |
| De'Anthony Melton (GSW) | 100% | 24.2<br><sub>27,30,24,22,-</sub> | 10.0<br><sub>17,3,13,6,-</sub> |  | 3.7<br><sub>7,6,1,5,-</sub> |  | 3.3<br><sub>3,9,3,3,-</sub> |  | 1.7<br><sub>5,1,1,0,-</sub> |  | 1.5 | 0.5 | 1.6 | 17.0 |
| Gui Santos (GSW) | 98% | 22.4<br><sub>8,17,25,22,24</sub> | 9.2<br><sub>5,4,9,13,16</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 4.2<br><sub>2,0,5,8,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.3<br><sub>0,2,3,1,6</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.1<br><sub>1,0,1,2,4</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 0.9 | 0.3 | 1.2 | 15.7 |
| Georges Niang (GSW) | 99% | 20.7<br><sub>14,20,14,25,24</sub> | 8.0<br><sub>0,9,5,2,9</sub> |  | 2.9<br><sub>0,4,0,4,3</sub> |  | 1.3<br><sub>0,2,0,0,4</sub> |  | 1.4<br><sub>0,3,1,0,1</sub> |  | 0.5 | 0.2 | 0.8 | 12.1 |
| Al Horford (GSW) | 99% | 17.7<br><sub>20,16,16,7,22</sub> | 5.3<br><sub>6,2,5,0,12</sub> |  | 4.0<br><sub>9,7,5,3,4</sub> |  | 1.8<br><sub>4,1,3,0,4</sub> |  | 0.8<br><sub>2,0,1,0,4</sub> |  | 0.5 | 0.8 | 0.5 | 11.1 |
| Brandon Williams (GSW) | 96% | 17.0<br><sub>13,14,18,15,18</sub> | 10.0<br><sub>6,9,15,13,12</sub> |  | 2.3<br><sub>2,3,4,1,3</sub> |  | 2.7<br><sub>2,5,2,1,2</sub> |  | 0.6<br><sub>1,1,1,0,1</sub> |  | 0.7 | 0.3 | 1.2 | 14.9 |
| Will Richard (GSW) | 99% | 16.8<br><sub>22,9,12,9,18</sub> | 4.7<br><sub>2,3,0,0,2</sub> |  | 2.1<br><sub>2,2,4,0,4</sub> |  | 1.0<br><sub>2,1,2,3,0</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.8 | 0.2 | 0.5 | 7.9 |
| Gary Payton II (GSW) | 96% | 14.6<br><sub>17,12,14,-,14</sub> | 5.5<br><sub>7,2,6,-,0</sub> |  | 2.6<br><sub>3,1,2,-,3</sub> |  | 1.0<br><sub>2,1,0,-,1</sub> |  | 0.4<br><sub>1,0,0,-,0</sub> |  | 0.8 | 0.2 | 0.6 | 9.1 |
| LJ Cryer (GSW) | 58% | 9.3<br><sub>2,-,-,-,3</sub> | 4.4<br><sub>2,-,-,-,6</sub> |  | 0.8<br><sub>0,-,-,-,0</sub> |  | 0.9<br><sub>0,-,-,-,0</sub> |  | 0.6<br><sub>0,-,-,-,2</sub> |  | 0.2 | 0.0 | 0.4 | 6.1 |
| Graham Ike (GSW) | 80% | 8.5<br><sub>-,-,-,2,-</sub> | 3.4<br><sub>-,-,-,0,-</sub> |  | 2.0<br><sub>-,-,-,1,-</sub> |  | 0.8<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.3 | 0.4 | 6.2 |
| Malevy Leons (GSW) | 52% | 7.2<br><sub>2,-,-,-,3</sub> | 1.9<br><sub>0,-,-,-,0</sub> |  | 1.4<br><sub>0,-,-,-,2</sub> |  | 0.4<br><sub>0,-,-,-,2</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 3.7 |

</details>

<details><summary>if Draymond Green plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell (CLE) | 99% | 35.5<br><sub>35,36,36,37,29</sub> | 25.4<br><sub>27,27,22,31,20</sub> | 24.5 · –<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>4,1,6,5,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 5.6<br><sub>9,3,4,8,3</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.6<br><sub>2,1,2,4,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.7 | 0.4 | 3.1 | 35.8 |
| James Harden (CLE) | 99% | 35.1<br><sub>34,-,32,35,26</sub> | 19.1<br><sub>20,-,19,12,20</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>4,-,5,5,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>9,-,9,5,4</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 2.6<br><sub>2,-,4,4,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.5 | 3.5 | 31.0 |
| Jarrett Allen (CLE) | 96% | 30.0<br><sub>33,32,32,32,24</sub> | 13.7<br><sub>21,9,22,14,7</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 9.1<br><sub>11,12,12,9,4</sub> | 9.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>2,3,1,4,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.2 | 1.4 | 24.7 |
| Evan Mobley (CLE) | 98% | 29.6<br><sub>-,-,-,-,25</sub> | 14.6<br><sub>-,-,-,-,2</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 7.5<br><sub>-,-,-,-,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>-,-,-,-,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.8 | 1.2 | 1.7 | 25.2 |
| Peyton Watson (CLE) | 96% | 28.0<br><sub>27,28,28,31,22</sub> | 12.5<br><sub>11,17,18,18,2</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>2,2,4,4,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>1,3,2,0,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4<br><sub>2,1,1,4,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.9 | 1.2 | 1.6 | 19.1 |
| Jaylon Tyson (CLE) | 98% | 25.5<br><sub>25,31,28,24,29</sub> | 9.2<br><sub>4,10,4,3,10</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>4,6,5,1,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>3,2,3,0,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4<br><sub>0,2,0,1,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.8 | 0.3 | 1.5 | 15.6 |
| Sam Merrill (CLE) | 99% | 22.5<br><sub>20,29,23,26,18</sub> | 8.1<br><sub>3,20,14,5,4</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>1,5,3,0,1</sub> |  | 1.9<br><sub>2,3,2,5,1</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.5<br><sub>1,6,2,1,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.7 | 0.1 | 0.6 | 12.2 |
| Tyrese Proctor (CLE) | 98% | 21.6<br><sub>17,19,21,20,27</sub> | 8.2<br><sub>10,2,2,8,6</sub> |  | 2.7<br><sub>0,1,1,2,4</sub> |  | 2.4<br><sub>1,3,2,1,1</sub> |  | 1.1<br><sub>1,0,0,1,0</sub> |  | 0.7 | 0.1 | 1.1 | 13.3 |
| Mario Hezonja (CLE) | 88% | 14.4<br><sub>11,15,-,11,15</sub> | 6.1<br><sub>3,7,-,7,4</sub> |  | 3.9<br><sub>2,4,-,2,5</sub> |  | 1.2<br><sub>1,2,-,0,1</sub> |  | 0.7<br><sub>1,1,-,0,0</sub> |  | 0.4 | 0.1 | 0.8 | 11.2 |
| Thomas Bryant (CLE) | 72% | 11.6<br><sub>12,16,16,16,-</sub> | 5.4<br><sub>2,4,7,6,-</sub> |  | 3.3<br><sub>4,7,6,3,-</sub> |  | 0.5<br><sub>0,0,0,0,-</sub> |  | 0.5<br><sub>0,0,1,1,-</sub> |  | 0.3 | 0.4 | 0.5 | 9.2 |
| Craig Porter Jr. (CLE) | 36% | 7.4<br><sub>-,8,3,1,-</sub> | 1.8<br><sub>-,0,0,0,-</sub> |  | 1.4<br><sub>-,2,1,0,-</sub> |  | 1.3<br><sub>-,0,1,0,-</sub> |  | 0.1<br><sub>-,0,0,0,-</sub> |  | 0.4 | 0.2 | 0.5 | 4.5 |
| Zack Austin (CLE) | 67% | 7.3<br><sub>-,-,3,4,9</sub> | 2.7<br><sub>-,-,3,0,6</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.5<br><sub>-,-,0,1,0</sub> |  | 0.2<br><sub>-,-,1,0,1</sub> |  | 0.3 | 0.1 | 0.4 | 3.4 |
| Brandin Podziemski (GSW) | 98% | 34.9<br><sub>35,34,36,37,33</sub> | 17.2<br><sub>16,24,21,12,23</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>4,2,3,9,7</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 3.9<br><sub>4,2,5,1,7</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>3,5,3,3,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.2 | 0.3 | 1.6 | 26.3 |
| Yaxel Lendeborg (GSW) | 99% | 33.2<br><sub>30,38,34,26,33</sub> | 18.7<br><sub>18,26,22,8,25</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 7.4<br><sub>7,8,8,9,9</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>2,6,3,4,8</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>1,3,4,0,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.6 | 2.7 | 29.9 |
| Stephen Curry (GSW) | 98% | 28.7<br><sub>-,-,-,31,27</sub> | 24.4<br><sub>-,-,-,47,23</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>-,-,-,2,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 4.3<br><sub>-,-,-,3,6</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>-,-,-,9,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.3 | 2.2 | 32.1 |
| Draymond Green (GSW) | 100% | 26.0<br><sub>27,26,24,26,-</sub> | 6.0<br><sub>3,6,7,5,-</sub> | 5.5 · – | 4.8<br><sub>5,5,0,10,-</sub> | 4.5 | 5.4<br><sub>2,2,1,9,-</sub> | 5.5 | 0.7<br><sub>0,2,1,0,-</sub> | 0.5 | 0.9 | 0.6 | 2.0 | 16.1 |
| Gui Santos (GSW) | 98% | 21.8<br><sub>8,17,25,22,24</sub> | 9.3<br><sub>5,4,9,13,16</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>2,0,5,8,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.3<br><sub>0,2,3,1,6</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.1<br><sub>1,0,1,2,4</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 0.8 | 0.3 | 1.1 | 15.6 |
| Georges Niang (GSW) | 99% | 19.9<br><sub>14,20,14,25,24</sub> | 7.9<br><sub>0,9,5,2,9</sub> |  | 2.7<br><sub>0,4,0,4,3</sub> |  | 1.2<br><sub>0,2,0,0,4</sub> |  | 1.4<br><sub>0,3,1,0,1</sub> |  | 0.5 | 0.2 | 0.8 | 11.8 |
| Brandon Williams (GSW) | 96% | 17.6<br><sub>13,14,18,15,18</sub> | 10.7<br><sub>6,9,15,13,12</sub> |  | 2.2<br><sub>2,3,4,1,3</sub> |  | 2.6<br><sub>2,5,2,1,2</sub> |  | 0.6<br><sub>1,1,1,0,1</sub> |  | 0.7 | 0.3 | 1.3 | 15.6 |
| Will Richard (GSW) | 99% | 17.5<br><sub>22,9,12,9,18</sub> | 5.0<br><sub>2,3,0,0,2</sub> |  | 2.1<br><sub>2,2,4,0,4</sub> |  | 1.0<br><sub>2,1,2,3,0</sub> |  | 0.6<br><sub>0,1,0,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 8.2 |
| Al Horford (GSW) | 99% | 17.4<br><sub>20,16,16,7,22</sub> | 5.6<br><sub>6,2,5,0,12</sub> |  | 3.9<br><sub>9,7,5,3,4</sub> |  | 1.7<br><sub>4,1,3,0,4</sub> |  | 0.9<br><sub>2,0,1,0,4</sub> |  | 0.4 | 0.8 | 0.5 | 11.2 |
| Gary Payton II (GSW) | 96% | 15.1<br><sub>17,12,14,-,14</sub> | 5.9<br><sub>7,2,6,-,0</sub> |  | 2.6<br><sub>3,1,2,-,3</sub> |  | 1.0<br><sub>2,1,0,-,1</sub> |  | 0.4<br><sub>1,0,0,-,0</sub> |  | 0.8 | 0.2 | 0.6 | 9.5 |
| LJ Cryer (GSW) | 58% | 10.0<br><sub>2,-,-,-,3</sub> | 4.8<br><sub>2,-,-,-,6</sub> |  | 0.9<br><sub>0,-,-,-,0</sub> |  | 1.0<br><sub>0,-,-,-,0</sub> |  | 0.7<br><sub>0,-,-,-,2</sub> |  | 0.2 | 0.0 | 0.4 | 6.7 |
| Graham Ike (GSW) | 80% | 8.2<br><sub>-,-,-,2,-</sub> | 3.4<br><sub>-,-,-,0,-</sub> |  | 2.0<br><sub>-,-,-,1,-</sub> |  | 0.8<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.3 | 0.4 | 6.1 |
| Malevy Leons (GSW) | 52% | 6.9<br><sub>2,-,-,-,3</sub> | 1.9<br><sub>0,-,-,-,0</sub> |  | 1.4<br><sub>0,-,-,-,2</sub> |  | 0.4<br><sub>0,-,-,-,2</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 3.6 |

</details>


### NYK @ MIA
Out: Jordan Clarkson (NYK), Miles McBride (NYK)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bam Adebayo AST over 3.5 (4+) | NYK @ MIA | draftkings | 2.33 | 2.32 | 1.89 | 52.9% | 40.3% | 43.1% | +0.4% | +23.3% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 114.8–114.9 | NYK 50% | 2.00 / 2.00 | MIA +0.5 | 229.5 | MIA -2.5 covers 44%; o223.5 63% |
| Expected (weighted by chance each plays) | 115.0–114.4 | NYK 52% | 1.93 / 2.07 | MIA +1.5 | 229.5 | MIA -2.5 covers 42%; o223.5 62% |
| if OG Anunoby plays | 115.7–113.9 | NYK 55% | 1.81 / 2.23 | MIA +2.5 | 229.5 | MIA -2.5 covers 39%; o223.5 63% |
| if Pelle Larsson plays | 113.4–116.6 | NYK 41% | 2.44 / 1.69 | MIA -3.5 | 229.5 | MIA -2.5 covers 53%; o223.5 63% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| OG Anunoby (NYK) | Questionable | 55% | 33.1 | 17.7 | 5.5 | 2.0 | 2.0 | 1.4 | 0.9 | 1.6 | 25.2 | full tables below |
| Pelle Larsson (MIA) | Doubtful | 20% | 25.7 | 10.0 | 2.8 | 2.7 | 0.9 | 0.7 | 0.2 | 1.5 | 15.5 | full tables below |

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 99% | 37.0<br><sub>31,35,38,38,37</sub> | 31.1<br><sub>20,27,13,37,22</sub> | 26.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>2,4,3,3,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 6.8<br><sub>3,6,9,7,5</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>1,1,1,3,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.2 | 2.6 | 41.1 |
| Karl-Anthony Towns | 99% | 35.3<br><sub>33,32,-,33,38</sub> | 22.2<br><sub>27,23,-,20,33</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 13.5<br><sub>11,13,-,13,10</sub> | 12.5<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>4,7,-,2,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>2,2,-,1,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.8 | 3.1 | 40.3 |
| Josh Hart | 99% | 33.2<br><sub>-,-,35,34,27</sub> | 10.9<br><sub>-,-,17,15,11</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 7.3<br><sub>-,-,5,8,2</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 5.0<br><sub>-,-,3,4,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>-,-,5,3,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.3 | 1.6 | 23.1 |
| Mikal Bridges | 99% | 33.1<br><sub>29,37,35,31,33</sub> | 14.2<br><sub>6,22,16,11,20</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>2,4,3,2,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>5,7,2,8,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>0,2,4,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.5 | 1.2 | 21.3 |
| Landry Shamet | 99% | 32.9<br><sub>28,28,28,34,35</sub> | 13.2<br><sub>9,7,11,15,15</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>0,5,3,2,7</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>0,5,3,2,1</sub> |  | 2.4<br><sub>2,2,2,3,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.2 | 1.0 | 18.0 |
| Mohamed Diawara | 88% | 15.0<br><sub>4,18,18,21,12</sub> | 5.2<br><sub>0,7,12,5,3</sub> |  | 2.5<br><sub>0,3,3,2,4</sub> |  | 1.4<br><sub>0,2,1,0,1</sub> |  | 0.7<br><sub>0,1,4,1,1</sub> |  | 0.3 | 0.2 | 0.7 | 9.1 |
| Jose Alvarado | 96% | 14.6<br><sub>15,12,10,9,11</sub> | 5.8<br><sub>3,7,0,0,5</sub> |  | 1.7<br><sub>2,2,1,0,0</sub> |  | 2.2<br><sub>3,1,2,0,2</sub> |  | 0.8<br><sub>1,1,0,0,1</sub> |  | 0.7 | 0.1 | 0.9 | 9.7 |
| Andre Drummond | 99% | 13.6<br><sub>-,-,-,13,10</sub> | 4.2<br><sub>-,-,-,6,0</sub> |  | 6.0<br><sub>-,-,-,5,1</sub> |  | 0.8<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.5 | 0.8 | 10.9 |
| Tyler Kolek | 52% | 12.6<br><sub>9,10,-,-,-</sub> | 4.4<br><sub>2,2,-,-,-</sub> |  | 1.6<br><sub>1,0,-,-,-</sub> |  | 3.1<br><sub>3,3,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.7 | 9.1 |
| Pacome Dadiet | 63% | 12.3<br><sub>19,5,-,-,4</sub> | 4.7<br><sub>8,0,-,-,0</sub> |  | 1.9<br><sub>1,1,-,-,0</sub> |  | 0.9<br><sub>3,0,-,-,0</sub> |  | 0.5<br><sub>2,0,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 7.4 |
| James Wiseman | 64% | 10.1<br><sub>15,13,19,2,-</sub> | 3.6<br><sub>5,2,6,0,-</sub> |  | 3.4<br><sub>9,3,3,1,-</sub> |  | 0.4<br><sub>0,0,1,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.1 | 0.5 | 0.7 | 7.4 |
| Jaden Akins | 30% | 7.7<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 1.0 |
| Dalton Knecht | 52% | 7.7<br><sub>-,-,-,-,3</sub> | 3.0<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.1 | 0.2 | 4.8 |
| Tyler Nickel | 63% | 6.9<br><sub>-,-,-,6,-</sub> | 2.7<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.3 |

</details>

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Davion Mitchell | 99% | 37.1<br><sub>37,37,37,34,24</sub> | 14.8<br><sub>14,16,16,11,7</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>1,2,2,2,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 8.2<br><sub>9,9,12,8,5</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>1,3,2,1,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.3 | 2.5 | 25.9 |
| Bam Adebayo | 99% | 36.2<br><sub>38,36,35,34,23</sub> | 19.8<br><sub>19,8,23,20,20</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 9.6<br><sub>9,10,13,1,11</sub> | 8.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>3,5,9,1,6</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>2,0,2,1,3</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.3 | 0.7 | 1.7 | 33.3 |
| Giannis Antetokounmpo | 84% | 34.7<br><sub>32,32,34,-,27</sub> | 27.1<br><sub>36,27,29,-,21</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 12.6<br><sub>9,9,13,-,4</sub> | 12.5<br><sub>o 46% · u 54%</sub> | 5.3<br><sub>4,5,3,-,7</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 0.5<br><sub>0,2,1,-,0</sub> | 0.5<br><sub>o 39% · u 61%</sub> | 1.0 | 1.1 | 3.0 | 44.9 |
| Klay Thompson | 96% | 27.5<br><sub>30,28,29,19,23</sub> | 14.1<br><sub>17,27,18,6,12</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>3,3,4,1,4</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 2.0<br><sub>1,1,1,4,5</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.7<br><sub>3,7,3,0,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 0.5 | 0.5 | 1.1 | 18.3 |
| Andrew Wiggins | 99% | 25.3<br><sub>22,23,18,21,22</sub> | 10.1<br><sub>9,5,8,10,12</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>2,4,1,5,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.7<br><sub>2,1,0,2,3</sub> |  | 1.4<br><sub>1,1,1,2,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.6 | 0.8 | 0.9 | 15.1 |
| Ryan Conwell | 98% | 23.4<br><sub>18,23,27,20,19</sub> | 8.9<br><sub>6,4,13,8,19</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>2,5,2,3,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>3,2,3,1,1</sub> |  | 1.5<br><sub>2,0,3,2,5</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.2 | 1.0 | 12.6 |
| Bobby Portis | 99% | 18.8<br><sub>18,17,14,17,21</sub> | 8.2<br><sub>8,2,8,11,10</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>9,5,8,6,5</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 0.9<br><sub>0,1,1,0,0</sub> |  | 1.1<br><sub>2,0,2,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.5 | 0.2 | 0.6 | 14.2 |
| Dru Smith | 52% | 13.8<br><sub>-,-,-,3,23</sub> | 3.8<br><sub>-,-,-,0,6</sub> |  | 1.9<br><sub>-,-,-,0,4</sub> |  | 2.0<br><sub>-,-,-,0,6</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.9 | 0.2 | 0.7 | 7.7 |
| Nikola Jovic | 67% | 13.7<br><sub>-,5,13,27,13</sub> | 4.9<br><sub>-,1,0,12,8</sub> |  | 2.5<br><sub>-,2,1,5,2</sub> |  | 1.6<br><sub>-,0,3,9,3</sub> |  | 0.6<br><sub>-,0,0,2,2</sub> |  | 0.3 | 0.3 | 0.7 | 9.0 |
| Tim Hardaway Jr. | 38% | 13.0<br><sub>4,-,-,-,-</sub> | 4.9<br><sub>0,-,-,-,-</sub> |  | 1.3<br><sub>0,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 6.8 |
| Simone Fontecchio | 58% | 11.6<br><sub>-,-,-,17,8</sub> | 5.0<br><sub>-,-,-,10,6</sub> |  | 2.0<br><sub>-,-,-,3,0</sub> |  | 0.8<br><sub>-,-,-,1,1</sub> |  | 0.7<br><sub>-,-,-,2,2</sub> |  | 0.3 | 0.1 | 0.4 | 7.7 |
| Myron Gardner | 91% | 11.4<br><sub>10,10,15,15,3</sub> | 3.8<br><sub>3,2,10,6,0</sub> |  | 2.5<br><sub>1,2,0,4,0</sub> |  | 0.8<br><sub>0,0,0,0,0</sub> |  | 0.4<br><sub>1,0,2,0,0</sub> |  | 0.3 | 0.3 | 0.4 | 7.0 |
| Keshad Johnson | 58% | 7.1<br><sub>-,-,-,-,6</sub> | 2.7<br><sub>-,-,-,-,0</sub> |  | 1.5<br><sub>-,-,-,-,2</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 4.6 |
| Vladislav Goldin | 38% | 6.6<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.6 | 0.4 | 4.2 |
| Nick Richards | 52% | 6.6<br><sub>-,-,-,4,7</sub> | 2.6<br><sub>-,-,-,2,8</sub> |  | 2.1<br><sub>-,-,-,2,3</sub> |  | 0.2<br><sub>-,-,-,0,1</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.1 | 0.3 | 0.4 | 4.9 |
| Tre Donaldson | 52% | 5.7<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.8 | 3.0 |

</details>

<details><summary>if OG Anunoby plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Davion Mitchell (MIA) | 99% | 37.0<br><sub>37,37,37,34,24</sub> | 14.7<br><sub>14,16,16,11,7</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>1,2,2,2,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 8.2<br><sub>9,9,12,8,5</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>1,3,2,1,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.3 | 2.5 | 25.8 |
| Bam Adebayo (MIA) | 99% | 36.1<br><sub>38,36,35,34,23</sub> | 19.6<br><sub>19,8,23,20,20</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 9.5<br><sub>9,10,13,1,11</sub> | 8.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>3,5,9,1,6</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>2,0,2,1,3</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.3 | 0.7 | 1.7 | 33.1 |
| Giannis Antetokounmpo (MIA) | 84% | 34.6<br><sub>32,32,34,-,27</sub> | 27.0<br><sub>36,27,29,-,21</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 12.5<br><sub>9,9,13,-,4</sub> | 12.5<br><sub>o 46% · u 54%</sub> | 5.3<br><sub>4,5,3,-,7</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 0.5<br><sub>0,2,1,-,0</sub> | 0.5<br><sub>o 39% · u 61%</sub> | 1.0 | 1.1 | 3.0 | 44.8 |
| Klay Thompson (MIA) | 96% | 27.5<br><sub>30,28,29,19,23</sub> | 14.0<br><sub>17,27,18,6,12</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>3,3,4,1,4</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 2.0<br><sub>1,1,1,4,5</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.7<br><sub>3,7,3,0,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 0.5 | 0.5 | 1.1 | 18.2 |
| Andrew Wiggins (MIA) | 99% | 25.3<br><sub>22,23,18,21,22</sub> | 10.0<br><sub>9,5,8,10,12</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>2,4,1,5,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.7<br><sub>2,1,0,2,3</sub> |  | 1.4<br><sub>1,1,1,2,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.6 | 0.8 | 0.9 | 15.0 |
| Ryan Conwell (MIA) | 98% | 23.5<br><sub>18,23,27,20,19</sub> | 8.9<br><sub>6,4,13,8,19</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>2,5,2,3,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>3,2,3,1,1</sub> |  | 1.5<br><sub>2,0,3,2,5</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.2 | 0.9 | 12.7 |
| Bobby Portis (MIA) | 99% | 18.8<br><sub>18,17,14,17,21</sub> | 8.2<br><sub>8,2,8,11,10</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>9,5,8,6,5</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 0.9<br><sub>0,1,1,0,0</sub> |  | 1.1<br><sub>2,0,2,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.5 | 0.2 | 0.6 | 14.1 |
| Dru Smith (MIA) | 52% | 13.8<br><sub>-,-,-,3,23</sub> | 3.8<br><sub>-,-,-,0,6</sub> |  | 1.9<br><sub>-,-,-,0,4</sub> |  | 2.0<br><sub>-,-,-,0,6</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.9 | 0.2 | 0.7 | 7.7 |
| Nikola Jovic (MIA) | 67% | 13.6<br><sub>-,5,13,27,13</sub> | 4.7<br><sub>-,1,0,12,8</sub> |  | 2.5<br><sub>-,2,1,5,2</sub> |  | 1.6<br><sub>-,0,3,9,3</sub> |  | 0.6<br><sub>-,0,0,2,2</sub> |  | 0.3 | 0.3 | 0.7 | 8.8 |
| Tim Hardaway Jr. (MIA) | 38% | 12.8<br><sub>4,-,-,-,-</sub> | 4.8<br><sub>0,-,-,-,-</sub> |  | 1.3<br><sub>0,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 6.7 |
| Simone Fontecchio (MIA) | 58% | 11.5<br><sub>-,-,-,17,8</sub> | 5.0<br><sub>-,-,-,10,6</sub> |  | 1.9<br><sub>-,-,-,3,0</sub> |  | 0.8<br><sub>-,-,-,1,1</sub> |  | 0.7<br><sub>-,-,-,2,2</sub> |  | 0.3 | 0.1 | 0.4 | 7.7 |
| Myron Gardner (MIA) | 91% | 11.3<br><sub>10,10,15,15,3</sub> | 3.7<br><sub>3,2,10,6,0</sub> |  | 2.5<br><sub>1,2,0,4,0</sub> |  | 0.8<br><sub>0,0,0,0,0</sub> |  | 0.4<br><sub>1,0,2,0,0</sub> |  | 0.3 | 0.3 | 0.4 | 7.0 |
| Keshad Johnson (MIA) | 58% | 7.0<br><sub>-,-,-,-,6</sub> | 2.7<br><sub>-,-,-,-,0</sub> |  | 1.5<br><sub>-,-,-,-,2</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 4.5 |
| Vladislav Goldin (MIA) | 38% | 6.6<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.5 | 0.4 | 4.2 |
| Nick Richards (MIA) | 52% | 6.6<br><sub>-,-,-,4,7</sub> | 2.5<br><sub>-,-,-,2,8</sub> |  | 2.1<br><sub>-,-,-,2,3</sub> |  | 0.2<br><sub>-,-,-,0,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.1 | 0.3 | 0.5 | 4.9 |
| Tre Donaldson (MIA) | 52% | 5.9<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.8 | 3.0 |
| Jalen Brunson (NYK) | 99% | 34.7<br><sub>31,35,38,38,37</sub> | 26.8<br><sub>20,27,13,37,22</sub> | 26.5 · –<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>2,4,3,3,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 6.5<br><sub>3,6,9,7,5</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>1,1,1,3,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.2 | 2.5 | 36.2 |
| OG Anunoby (NYK) | 100% | 33.1<br><sub>32,35,37,-,-</sub> | 17.7<br><sub>10,17,20,-,-</sub> | 16.5 · – | 5.5<br><sub>5,1,12,-,-</sub> | 5.5 | 2.0<br><sub>1,1,7,-,-</sub> | 2.5 | 2.0<br><sub>0,1,3,-,-</sub> | 1.5 | 1.4 | 0.9 | 1.6 | 25.2 |
| Karl-Anthony Towns (NYK) | 99% | 33.1<br><sub>33,32,-,33,38</sub> | 20.3<br><sub>27,23,-,20,33</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 12.8<br><sub>11,13,-,13,10</sub> | 12.5<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>4,7,-,2,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.7<br><sub>2,2,-,1,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.8 | 2.9 | 37.4 |
| Josh Hart (NYK) | 99% | 30.6<br><sub>-,-,35,34,27</sub> | 9.9<br><sub>-,-,17,15,11</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 6.8<br><sub>-,-,5,8,2</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 4.7<br><sub>-,-,3,4,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.3<br><sub>-,-,5,3,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.3 | 1.5 | 21.3 |
| Mikal Bridges (NYK) | 99% | 30.2<br><sub>29,37,35,31,33</sub> | 12.4<br><sub>6,22,16,11,20</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>2,4,3,2,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>5,7,2,8,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>0,2,4,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.5 | 1.1 | 18.9 |
| Landry Shamet (NYK) | 99% | 29.5<br><sub>28,28,28,34,35</sub> | 11.5<br><sub>9,7,11,15,15</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>0,5,3,2,7</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>0,5,3,2,1</sub> |  | 2.1<br><sub>2,2,2,3,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.1 | 0.9 | 15.8 |
| Jose Alvarado (NYK) | 96% | 12.3<br><sub>15,12,10,9,11</sub> | 4.8<br><sub>3,7,0,0,5</sub> |  | 1.4<br><sub>2,2,1,0,0</sub> |  | 2.0<br><sub>3,1,2,0,2</sub> |  | 0.6<br><sub>1,1,0,0,1</sub> |  | 0.6 | 0.1 | 0.7 | 8.2 |
| Andre Drummond (NYK) | 99% | 11.9<br><sub>-,-,-,13,10</sub> | 3.6<br><sub>-,-,-,6,0</sub> |  | 5.2<br><sub>-,-,-,5,1</sub> |  | 0.7<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.4 | 0.7 | 9.6 |
| Mohamed Diawara (NYK) | 88% | 11.5<br><sub>4,18,18,21,12</sub> | 4.2<br><sub>0,7,12,5,3</sub> |  | 2.0<br><sub>0,3,3,2,4</sub> |  | 1.1<br><sub>0,2,1,0,1</sub> |  | 0.5<br><sub>0,1,4,1,1</sub> |  | 0.3 | 0.2 | 0.5 | 7.3 |
| Tyler Kolek (NYK) | 52% | 8.3<br><sub>9,10,-,-,-</sub> | 3.0<br><sub>2,2,-,-,-</sub> |  | 1.1<br><sub>1,0,-,-,-</sub> |  | 2.3<br><sub>3,3,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.5 |
| Pacome Dadiet (NYK) | 63% | 7.4<br><sub>19,5,-,-,4</sub> | 3.0<br><sub>8,0,-,-,0</sub> |  | 1.1<br><sub>1,1,-,-,0</sub> |  | 0.6<br><sub>3,0,-,-,0</sub> |  | 0.2<br><sub>2,0,-,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.7 |
| James Wiseman (NYK) | 64% | 7.1<br><sub>15,13,19,2,-</sub> | 2.6<br><sub>5,2,6,0,-</sub> |  | 2.4<br><sub>9,3,3,1,-</sub> |  | 0.3<br><sub>0,0,1,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.1 | 0.3 | 0.5 | 5.3 |
| Jaden Akins (NYK) | 30% | 6.7<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.4 | 0.9 |
| Dalton Knecht (NYK) | 52% | 5.8<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>-,-,-,-,0</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.1 | 0.2 | 4.0 |
| Tyler Nickel (NYK) | 63% | 5.7<br><sub>-,-,-,6,-</sub> | 2.4<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.1 | 0.2 | 0.3 | 3.0 |

</details>

<details><summary>if Pelle Larsson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Davion Mitchell (MIA) | 99% | 35.5<br><sub>37,37,37,34,24</sub> | 14.6<br><sub>14,16,16,11,7</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>1,2,2,2,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 8.0<br><sub>9,9,12,8,5</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>1,3,2,1,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.3 | 2.4 | 25.3 |
| Bam Adebayo (MIA) | 99% | 34.9<br><sub>38,36,35,34,23</sub> | 19.6<br><sub>19,8,23,20,20</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 9.2<br><sub>9,10,13,1,11</sub> | 8.5<br><sub>o 54% · u 46%</sub> | 3.8<br><sub>3,5,9,1,6</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>2,0,2,1,3</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.2 | 0.8 | 1.7 | 32.7 |
| Giannis Antetokounmpo (MIA) | 84% | 33.1<br><sub>32,32,34,-,27</sub> | 26.5<br><sub>36,27,29,-,21</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 12.0<br><sub>9,9,13,-,4</sub> | 12.5<br><sub>o 46% · u 54%</sub> | 5.0<br><sub>4,5,3,-,7</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 0.5<br><sub>0,2,1,-,0</sub> | 0.5<br><sub>o 39% · u 61%</sub> | 1.0 | 1.1 | 2.9 | 43.5 |
| Pelle Larsson (MIA) | 100% | 25.7<br><sub>30,29,17,29,23</sub> | 10.0<br><sub>12,13,0,14,10</sub> |  | 2.8<br><sub>4,1,1,6,1</sub> |  | 2.7<br><sub>5,3,2,2,1</sub> |  | 0.9<br><sub>2,1,0,0,0</sub> |  | 0.7 | 0.2 | 1.5 | 15.5 |
| Klay Thompson (MIA) | 96% | 24.2<br><sub>30,28,29,19,23</sub> | 12.8<br><sub>17,27,18,6,12</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>3,3,4,1,4</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.9<br><sub>1,1,1,4,5</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.3<br><sub>3,7,3,0,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 0.5 | 0.4 | 1.0 | 16.6 |
| Andrew Wiggins (MIA) | 99% | 21.8<br><sub>22,23,18,21,22</sub> | 8.7<br><sub>9,5,8,10,12</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>2,4,1,5,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>2,1,0,2,3</sub> |  | 1.2<br><sub>1,1,1,2,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.6 | 0.7 | 0.8 | 13.0 |
| Ryan Conwell (MIA) | 98% | 19.2<br><sub>18,23,27,20,19</sub> | 7.5<br><sub>6,4,13,8,19</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>2,5,2,3,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.3<br><sub>3,2,3,1,1</sub> |  | 1.1<br><sub>2,0,3,2,5</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.6 | 0.2 | 0.8 | 10.7 |
| Bobby Portis (MIA) | 99% | 16.3<br><sub>18,17,14,17,21</sub> | 7.4<br><sub>8,2,8,11,10</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>9,5,8,6,5</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 0.8<br><sub>0,1,1,0,0</sub> |  | 0.9<br><sub>2,0,2,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.4 | 0.2 | 0.6 | 12.6 |
| Nikola Jovic (MIA) | 67% | 12.1<br><sub>-,5,13,27,13</sub> | 4.4<br><sub>-,1,0,12,8</sub> |  | 2.2<br><sub>-,2,1,5,2</sub> |  | 1.5<br><sub>-,0,3,9,3</sub> |  | 0.5<br><sub>-,0,0,2,2</sub> |  | 0.3 | 0.3 | 0.6 | 8.1 |
| Dru Smith (MIA) | 52% | 10.2<br><sub>-,-,-,3,23</sub> | 2.9<br><sub>-,-,-,0,6</sub> |  | 1.4<br><sub>-,-,-,0,4</sub> |  | 1.5<br><sub>-,-,-,0,6</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.7 | 0.2 | 0.5 | 5.9 |
| Simone Fontecchio (MIA) | 58% | 9.3<br><sub>-,-,-,17,8</sub> | 4.3<br><sub>-,-,-,10,6</sub> |  | 1.6<br><sub>-,-,-,3,0</sub> |  | 0.6<br><sub>-,-,-,1,1</sub> |  | 0.5<br><sub>-,-,-,2,2</sub> |  | 0.3 | 0.1 | 0.3 | 6.5 |
| Tim Hardaway Jr. (MIA) | 38% | 8.0<br><sub>4,-,-,-,-</sub> | 3.3<br><sub>0,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.4 |
| Myron Gardner (MIA) | 91% | 7.9<br><sub>10,10,15,15,3</sub> | 2.7<br><sub>3,2,10,6,0</sub> |  | 1.7<br><sub>1,2,0,4,0</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.2<br><sub>1,0,2,0,0</sub> |  | 0.2 | 0.2 | 0.3 | 5.0 |
| Keshad Johnson (MIA) | 58% | 6.0<br><sub>-,-,-,-,6</sub> | 2.5<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,2</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.1 |
| Nick Richards (MIA) | 52% | 5.8<br><sub>-,-,-,4,7</sub> | 2.4<br><sub>-,-,-,2,8</sub> |  | 1.9<br><sub>-,-,-,2,3</sub> |  | 0.2<br><sub>-,-,-,0,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.1 | 0.3 | 0.4 | 4.5 |
| Tre Donaldson (MIA) | 52% | 5.3<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.9 | 3.0 |
| Vladislav Goldin (MIA) | 38% | 5.3<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.4 | 0.3 | 3.7 |
| Jalen Brunson (NYK) | 99% | 37.0<br><sub>31,35,38,38,37</sub> | 31.0<br><sub>20,27,13,37,22</sub> | 26.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>2,4,3,3,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 6.7<br><sub>3,6,9,7,5</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>1,1,1,3,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.2 | 2.6 | 41.0 |
| Karl-Anthony Towns (NYK) | 99% | 35.2<br><sub>33,32,-,33,38</sub> | 22.1<br><sub>27,23,-,20,33</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 13.6<br><sub>11,13,-,13,10</sub> | 12.5<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>4,7,-,2,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>2,2,-,1,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.8 | 3.1 | 40.3 |
| Josh Hart (NYK) | 99% | 33.2<br><sub>-,-,35,34,27</sub> | 10.8<br><sub>-,-,17,15,11</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 7.3<br><sub>-,-,5,8,2</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 5.0<br><sub>-,-,3,4,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>-,-,5,3,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.3 | 1.6 | 23.0 |
| Mikal Bridges (NYK) | 99% | 33.1<br><sub>29,37,35,31,33</sub> | 14.1<br><sub>6,22,16,11,20</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>2,4,3,2,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>5,7,2,8,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>0,2,4,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.5 | 1.2 | 21.1 |
| Landry Shamet (NYK) | 99% | 32.9<br><sub>28,28,28,34,35</sub> | 13.1<br><sub>9,7,11,15,15</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>0,5,3,2,7</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>0,5,3,2,1</sub> |  | 2.4<br><sub>2,2,2,3,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.2 | 1.0 | 17.9 |
| Mohamed Diawara (NYK) | 88% | 15.0<br><sub>4,18,18,21,12</sub> | 5.2<br><sub>0,7,12,5,3</sub> |  | 2.5<br><sub>0,3,3,2,4</sub> |  | 1.4<br><sub>0,2,1,0,1</sub> |  | 0.7<br><sub>0,1,4,1,1</sub> |  | 0.3 | 0.2 | 0.7 | 9.1 |
| Jose Alvarado (NYK) | 96% | 14.7<br><sub>15,12,10,9,11</sub> | 5.7<br><sub>3,7,0,0,5</sub> |  | 1.7<br><sub>2,2,1,0,0</sub> |  | 2.2<br><sub>3,1,2,0,2</sub> |  | 0.8<br><sub>1,1,0,0,1</sub> |  | 0.7 | 0.1 | 0.9 | 9.7 |
| Andre Drummond (NYK) | 99% | 13.6<br><sub>-,-,-,13,10</sub> | 4.2<br><sub>-,-,-,6,0</sub> |  | 6.0<br><sub>-,-,-,5,1</sub> |  | 0.8<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.5 | 0.8 | 10.9 |
| Tyler Kolek (NYK) | 52% | 12.6<br><sub>9,10,-,-,-</sub> | 4.4<br><sub>2,2,-,-,-</sub> |  | 1.6<br><sub>1,0,-,-,-</sub> |  | 3.1<br><sub>3,3,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.7 | 9.2 |
| Pacome Dadiet (NYK) | 63% | 12.2<br><sub>19,5,-,-,4</sub> | 4.6<br><sub>8,0,-,-,0</sub> |  | 1.8<br><sub>1,1,-,-,0</sub> |  | 0.9<br><sub>3,0,-,-,0</sub> |  | 0.5<br><sub>2,0,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 7.3 |
| James Wiseman (NYK) | 64% | 10.3<br><sub>15,13,19,2,-</sub> | 3.6<br><sub>5,2,6,0,-</sub> |  | 3.5<br><sub>9,3,3,1,-</sub> |  | 0.4<br><sub>0,0,1,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.1 | 0.5 | 0.7 | 7.4 |
| Dalton Knecht (NYK) | 52% | 7.8<br><sub>-,-,-,-,3</sub> | 3.0<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.8 |
| Jaden Akins (NYK) | 30% | 7.6<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 0.9 |
| Tyler Nickel (NYK) | 63% | 7.0<br><sub>-,-,-,6,-</sub> | 2.7<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.3 |

</details>


### MIN @ PHX
Out: Mark Williams (PHX), LaMelo Ball (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 113.6–113.3 | MIN 51% | 1.95 / 2.05 | PHX +0.5 | 226.5 | PHX +2.5 covers 55%; o215.5 73% |
| Expected (weighted by chance each plays) | 113.8–113.0 | MIN 52% | 1.91 / 2.10 | PHX +1.5 | 226.5 | PHX +2.5 covers 54%; o215.5 72% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Joan Beringer (MIN) | Questionable | 55% | 18.2 | 6.3 | 6.1 | 0.7 | 0.0 | 0.6 | 1.4 | 0.7 | 13.2 | small |
| Luke Kennard (PHX) | Doubtful | 20% | 14.5 | 5.3 | 1.7 | 1.2 | 0.6 | 0.4 | 0.1 | 0.5 | 8.2 | small |
| Jaylen Clark (MIN) | Questionable | 55% | 12.8 | 4.0 | 1.7 | 0.7 | 0.4 | 0.8 | 0.1 | 0.5 | 6.4 | small |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels | 84% | 36.1<br><sub>29,30,37,-,39</sub> | 18.4<br><sub>6,17,11,-,7</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 6.6<br><sub>3,7,12,-,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 3.9<br><sub>2,2,7,-,7</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>0,3,1,-,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.6 | 0.8 | 2.3 | 28.8 |
| Ayo Dosunmu | 99% | 35.9<br><sub>38,37,29,34,35</sub> | 19.8<br><sub>34,6,10,10,21</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>6,4,2,2,5</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.1<br><sub>6,0,2,3,2</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 2.2<br><sub>4,0,0,2,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4 | 0.3 | 2.4 | 28.5 |
| Jonathan Kuminga | 96% | 34.1<br><sub>32,35,34,38,28</sub> | 16.2<br><sub>14,20,16,21,9</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 6.1<br><sub>5,7,9,5,4</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.8<br><sub>3,4,4,3,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.3<br><sub>2,2,2,1,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.6 | 2.0 | 25.2 |
| Rudy Gobert | 88% | 32.9<br><sub>26,29,-,32,36</sub> | 11.0<br><sub>15,13,-,9,11</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 11.5<br><sub>11,12,-,7,13</sub> | 10.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>2,3,-,2,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.9 | 1.1 | 1.5 | 24.7 |
| Terrence Shannon Jr. | 99% | 31.8<br><sub>30,29,30,36,24</sub> | 17.5<br><sub>12,17,21,18,13</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>4,1,2,2,0</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.3<br><sub>4,2,1,5,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.7<br><sub>1,3,3,2,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.1 | 1.9 | 24.7 |
| Trey Lyles | 99% | 26.6<br><sub>21,24,20,36,23</sub> | 8.8<br><sub>9,11,5,17,10</sub> |  | 6.1<br><sub>6,9,3,10,7</sub> |  | 1.5<br><sub>2,3,0,0,1</sub> |  | 1.2<br><sub>1,3,1,3,2</sub> |  | 0.7 | 0.4 | 0.8 | 16.4 |
| Bones Hyland | 99% | 26.6<br><sub>24,22,25,28,25</sub> | 17.3<br><sub>15,16,32,17,21</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>4,5,2,5,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>4,8,3,4,1</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.8<br><sub>3,3,8,3,6</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.3 | 2.2 | 24.6 |
| Zyon Pullin | 84% | 16.5<br><sub>19,13,16,9,17</sub> | 6.6<br><sub>7,5,8,3,12</sub> |  | 2.2<br><sub>4,1,2,1,3</sub> |  | 1.7<br><sub>3,2,3,0,1</sub> |  | 0.3<br><sub>0,1,0,0,0</sub> |  | 0.5 | 0.1 | 0.9 | 10.6 |
| Johni Broome | 43% | 9.7<br><sub>-,-,-,-,12</sub> | 3.4<br><sub>-,-,-,-,2</sub> |  | 2.7<br><sub>-,-,-,-,5</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.2 | 0.4 | 6.7 |
| Cody Williams | 52% | 9.3<br><sub>-,4,9,10,-</sub> | 0.8<br><sub>-,0,0,2,-</sub> |  | 1.1<br><sub>-,0,2,0,-</sub> |  | 0.4<br><sub>-,0,0,1,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.2 | 0.4 | 2.2 |
| Isaiah Evans | 23% | 6.6<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.5 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 37.3<br><sub>35,36,35,35,39</sub> | 26.8<br><sub>23,13,31,31,19</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>4,2,5,0,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 5.8<br><sub>2,6,4,5,7</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.1<br><sub>2,2,3,1,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.9 | 0.3 | 3.3 | 36.4 |
| Dillon Brooks | 99% | 32.7<br><sub>28,31,27,36,36</sub> | 18.2<br><sub>13,25,20,32,33</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>2,4,3,2,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>1,0,2,0,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.0<br><sub>2,3,2,3,5</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.9 | 0.2 | 1.8 | 24.4 |
| Miles Bridges | 99% | 29.5<br><sub>31,32,28,27,25</sub> | 13.4<br><sub>14,18,13,13,11</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 6.3<br><sub>7,6,4,8,3</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>1,4,4,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>2,2,1,3,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.5 | 1.2 | 22.5 |
| Collin Gillespie | 99% | 27.0<br><sub>28,18,29,32,27</sub> | 10.5<br><sub>10,5,17,12,3</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>6,1,8,6,0</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>5,0,4,8,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>2,1,3,3,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.2 | 1.5 | 17.9 |
| Dejounte Murray | 98% | 25.6<br><sub>-,-,-,-,18</sub> | 12.4<br><sub>-,-,-,-,12</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>-,-,-,-,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 4.2<br><sub>-,-,-,-,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.0<br><sub>-,-,-,-,1</sub> |  | 1.3 | 0.3 | 2.3 | 20.9 |
| Oso Ighodaro | 99% | 22.6<br><sub>27,26,20,19,19</sub> | 6.3<br><sub>10,6,4,4,3</sub> |  | 5.1<br><sub>6,7,2,3,4</sub> |  | 2.6<br><sub>5,1,3,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.7 | 1.2 | 14.0 |
| Khaman Maluach | 99% | 21.9<br><sub>21,13,26,25,28</sub> | 8.1<br><sub>7,5,11,10,4</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 6.9<br><sub>7,9,11,7,9</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 0.8<br><sub>0,0,0,3,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.2 | 1.2 | 15.8 |
| Jordan Goodwin | 99% | 21.8<br><sub>22,17,27,16,24</sub> | 8.0<br><sub>13,0,5,0,14</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>4,2,7,4,8</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 2.1<br><sub>3,1,7,1,0</sub> |  | 1.1<br><sub>3,0,1,0,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.2 | 0.9 | 14.9 |
| Ryan Dunn | 99% | 15.9<br><sub>11,13,12,19,20</sub> | 4.3<br><sub>0,0,10,2,5</sub> |  | 3.8<br><sub>2,2,7,2,6</sub> |  | 1.0<br><sub>2,2,0,1,1</sub> |  | 0.4<br><sub>0,0,2,0,1</sub> |  | 0.6 | 0.4 | 0.6 | 9.0 |
| Pat Spencer | 58% | 7.0<br><sub>-,-,2,-,1</sub> | 2.5<br><sub>-,-,0,-,0</sub> |  | 1.0<br><sub>-,-,0,-,0</sub> |  | 1.2<br><sub>-,-,0,-,0</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 4.7 |
| Jamaree Bouyea | 58% | 6.8<br><sub>-,-,3,12,1</sub> | 2.7<br><sub>-,-,0,0,0</sub> |  | 0.9<br><sub>-,-,0,1,0</sub> |  | 1.0<br><sub>-,-,0,1,0</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.5 |
| Rasheer Fleming | 58% | 6.7<br><sub>-,-,2,2,1</sub> | 2.5<br><sub>-,-,0,2,0</sub> |  | 1.2<br><sub>-,-,1,0,0</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.3 | 0.2 | 0.3 | 4.0 |
| Drew Timme | 3% | 6.5 | 2.6 |  | 1.1 |  | 0.5 |  | 0.2 |  | 0.2 | 0.1 | 0.4 | 4.2 |
| Koa Peat | 63% | 6.2<br><sub>-,-,2,2,1</sub> | 3.1<br><sub>-,-,0,2,0</sub> |  | 1.3<br><sub>-,-,1,0,0</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.2 | 0.3 | 0.3 | 4.7 |
| Duop Reath | 52% | 5.7<br><sub>-,-,2,2,-</sub> | 2.4<br><sub>-,-,0,2,-</sub> |  | 1.3<br><sub>-,-,1,3,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.0 |

</details>


### DEN @ UTA
Out: Josh Green (UTA), Jaren Jackson Jr. (UTA), Bryce Hopkins (DEN), Spencer Jones (DEN), Cam Whitmore (DEN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 119.0–115.3 | DEN 60% | 1.66 / 2.51 | UTA +3.5 | 234.5 | UTA +5.5 covers 55%; o236.5 45% |
| Expected (weighted by chance each plays) | 118.6–116.1 | DEN 57% | 1.75 / 2.34 | UTA +2.5 | 234.5 | UTA +5.5 covers 58%; o236.5 46% |
| if Jusuf Nurkic plays | 118.5–116.4 | DEN 56% | 1.79 / 2.26 | UTA +2.5 | 234.5 | UTA +5.5 covers 59%; o236.5 46% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jusuf Nurkic (UTA) | Questionable | 55% | 21.7 | 9.0 | 8.6 | 5.2 | 0.5 | 0.9 | 0.5 | 1.7 | 22.8 | full tables below |
| Svi Mykhailiuk (UTA) | Questionable | 55% | 17.8 | 7.2 | 2.2 | 1.6 | 1.2 | 0.5 | 0.1 | 0.7 | 10.9 | small |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic | 99% | 36.6<br><sub>39,36,39,35,32</sub> | 25.6<br><sub>24,28,18,30,18</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 11.4<br><sub>8,18,13,13,4</sub> | 11.5<br><sub>o 52% · u 48%</sub> | 10.0<br><sub>4,5,11,10,7</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>1,2,1,2,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.6 | 0.9 | 3.3 | 47.0 |
| Jamal Murray | 99% | 35.6<br><sub>34,-,36,31,37</sub> | 25.8<br><sub>18,-,39,15,17</sub> | 24.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>3,-,3,3,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 5.4<br><sub>4,-,3,6,7</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>0,-,7,1,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.7 | 2.1 | 35.3 |
| Christian Braun | 99% | 32.5<br><sub>31,-,34,34,30</sub> | 12.8<br><sub>11,-,7,7,10</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>5,-,5,2,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>4,-,2,2,4</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>1,-,0,1,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.4 | 0.9 | 20.1 |
| Cameron Johnson | 99% | 28.6<br><sub>27,36,31,18,21</sub> | 12.3<br><sub>10,18,11,3,13</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>3,3,3,3,1</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 2.3<br><sub>3,1,3,2,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.9<br><sub>2,1,3,1,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.3 | 1.0 | 18.1 |
| Aaron Gordon | 99% | 28.1<br><sub>31,-,21,31,18</sub> | 11.5<br><sub>13,-,3,9,2</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 5.0<br><sub>5,-,2,7,3</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>0,-,2,4,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0<br><sub>1,-,1,1,0</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 0.7 | 0.5 | 1.0 | 19.1 |
| DeMar DeRozan | 98% | 21.0<br><sub>21,-,10,30,23</sub> | 10.9<br><sub>6,-,6,19,15</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>2,-,0,5,2</sub> |  | 2.2<br><sub>2,-,0,2,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.3<br><sub>0,-,0,0,0</sub> |  | 0.8 | 0.2 | 1.0 | 15.4 |
| Trevon Brazile | 99% | 16.9<br><sub>8,28,16,17,20</sub> | 5.0<br><sub>2,7,5,5,15</sub> |  | 4.0<br><sub>4,11,2,2,1</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.4<br><sub>0,1,1,1,1</sub> |  | 0.5 | 0.5 | 0.6 | 9.5 |
| Julian Strawther | 88% | 16.2<br><sub>17,28,17,14,23</sub> | 7.7<br><sub>12,16,4,7,17</sub> | 8.5 · –<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>1,1,4,6,5</sub> |  | 1.2<br><sub>2,4,1,2,2</sub> |  | 1.0<br><sub>1,4,0,2,3</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.5 | 0.1 | 0.7 | 11.2 |
| Marvin Bagley III | 99% | 14.1<br><sub>9,27,8,13,12</sub> | 6.6<br><sub>7,5,2,9,5</sub> |  | 4.1<br><sub>3,7,2,4,3</sub> |  | 0.7<br><sub>1,1,1,0,0</sub> |  | 0.3<br><sub>1,0,0,1,1</sub> |  | 0.3 | 0.5 | 0.5 | 11.4 |
| Ryan Nembhard | 80% | 12.0<br><sub>11,35,15,17,11</sub> | 4.4<br><sub>2,9,4,11,0</sub> |  | 1.4<br><sub>1,3,1,1,2</sub> |  | 2.1<br><sub>2,8,2,3,2</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.4 | 0.2 | 0.8 | 7.8 |
| Tyus Jones | 58% | 8.0<br><sub>-,11,-,-,4</sub> | 1.9<br><sub>-,2,-,-,0</sub> |  | 0.7<br><sub>-,0,-,-,0</sub> |  | 1.4<br><sub>-,3,-,-,0</sub> |  | 0.1<br><sub>-,0,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.0 |
| Alpha Diallo | 58% | 7.2<br><sub>-,9,9,-,4</sub> | 2.3<br><sub>-,2,2,-,2</sub> |  | 1.2<br><sub>-,0,2,-,1</sub> |  | 0.5<br><sub>-,0,1,-,0</sub> |  | 0.1<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 3.9 |
| Zeke Nnaji | 52% | 7.0<br><sub>-,3,4,-,4</sub> | 2.3<br><sub>-,0,2,-,3</sub> |  | 1.5<br><sub>-,0,1,-,0</sub> |  | 0.4<br><sub>-,1,0,-,0</sub> |  | 0.1<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.3 | 0.3 | 4.2 |

</details>

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 36.0<br><sub>39,40,40,36,36</sub> | 20.6<br><sub>32,18,19,22,26</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>3,4,3,5,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 7.0<br><sub>5,5,3,7,13</sub> | 7.5<br><sub>o 42% · u 58%</sub> | 2.5<br><sub>7,2,1,1,4</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.2 | 3.1 | 31.6 |
| Darryn Peterson | 99% | 33.5<br><sub>33,40,37,30,34</sub> | 16.5<br><sub>19,19,22,21,6</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>3,5,2,1,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.6<br><sub>2,4,3,6,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>2,2,1,2,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.9 | 2.1 | 25.7 |
| Ace Bailey | 99% | 33.5<br><sub>34,34,38,32,36</sub> | 15.4<br><sub>18,26,13,23,14</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>6,6,8,5,2</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>3,0,4,2,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 2.1<br><sub>4,3,1,2,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.9 | 1.6 | 23.4 |
| Lauri Markkanen | 98% | 31.9<br><sub>-,-,-,-,29</sub> | 20.5<br><sub>-,-,-,-,24</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 6.6<br><sub>-,-,-,-,5</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.5 | 1.5 | 29.2 |
| Brice Sensabaugh | 99% | 25.7<br><sub>26,34,28,34,24</sub> | 14.2<br><sub>12,18,12,19,13</sub> |  | 3.9<br><sub>1,4,0,4,3</sub> |  | 2.5<br><sub>3,6,3,0,3</sub> |  | 2.2<br><sub>2,4,2,3,3</sub> |  | 0.8 | 0.2 | 1.5 | 20.5 |
| Jaxson Hayes | 96% | 24.4<br><sub>20,28,25,26,26</sub> | 9.7<br><sub>1,6,16,18,19</sub> |  | 6.7<br><sub>6,10,10,9,2</sub> |  | 1.8<br><sub>2,3,3,2,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.0 | 1.0 | 18.1 |
| Cam Thomas | 93% | 17.2<br><sub>-,16,19,14,18</sub> | 8.8<br><sub>-,5,17,4,8</sub> |  | 1.9<br><sub>-,1,0,2,4</sub> |  | 2.2<br><sub>-,2,2,3,3</sub> |  | 0.9<br><sub>-,1,2,1,0</sub> |  | 0.4 | 0.1 | 0.9 | 12.9 |
| Isaiah Collier | 48% | 15.1<br><sub>-,-,-,18,-</sub> | 6.6<br><sub>-,-,-,11,-</sub> |  | 2.2<br><sub>-,-,-,4,-</sub> |  | 4.1<br><sub>-,-,-,5,-</sub> |  | 0.4<br><sub>-,-,-,2,-</sub> |  | 0.6 | 0.2 | 1.1 | 12.8 |
| Josh Okogie | 99% | 14.4<br><sub>20,16,17,13,6</sub> | 3.5<br><sub>8,3,5,2,0</sub> |  | 2.1<br><sub>2,2,3,0,0</sub> |  | 0.9<br><sub>0,1,1,3,0</sub> |  | 0.3<br><sub>1,1,1,0,0</sub> |  | 0.8 | 0.2 | 0.5 | 6.5 |
| Kyle Filipowski | 88% | 13.5<br><sub>14,9,13,16,8</sub> | 6.7<br><sub>4,8,0,10,2</sub> |  | 4.3<br><sub>7,5,4,7,2</sub> |  | 1.6<br><sub>2,0,0,0,0</sub> |  | 0.5<br><sub>0,1,0,1,0</sub> |  | 0.5 | 0.3 | 0.8 | 12.5 |
| Mo Bamba | 58% | 13.3<br><sub>4,-,-,3,-</sub> | 4.2<br><sub>2,-,-,0,-</sub> |  | 4.6<br><sub>2,-,-,0,-</sub> |  | 0.7<br><sub>0,-,-,0,-</sub> |  | 0.2<br><sub>0,-,-,0,-</sub> |  | 0.3 | 0.8 | 0.5 | 9.5 |

</details>

<details><summary>if Jusuf Nurkic plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic (DEN) | 99% | 36.6<br><sub>39,36,39,35,32</sub> | 25.5<br><sub>24,28,18,30,18</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 11.4<br><sub>8,18,13,13,4</sub> | 11.5<br><sub>o 52% · u 48%</sub> | 10.0<br><sub>4,5,11,10,7</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>1,2,1,2,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.6 | 0.8 | 3.3 | 46.9 |
| Jamal Murray (DEN) | 99% | 35.6<br><sub>34,-,36,31,37</sub> | 25.7<br><sub>18,-,39,15,17</sub> | 24.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>3,-,3,3,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 5.4<br><sub>4,-,3,6,7</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>0,-,7,1,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.7 | 2.1 | 35.2 |
| Christian Braun (DEN) | 99% | 32.5<br><sub>31,-,34,34,30</sub> | 12.8<br><sub>11,-,7,7,10</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>5,-,5,2,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>4,-,2,2,4</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>1,-,0,1,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.4 | 0.9 | 20.1 |
| Cameron Johnson (DEN) | 99% | 28.7<br><sub>27,36,31,18,21</sub> | 12.3<br><sub>10,18,11,3,13</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>3,3,3,3,1</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 2.2<br><sub>3,1,3,2,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.9<br><sub>2,1,3,1,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.3 | 1.0 | 18.0 |
| Aaron Gordon (DEN) | 99% | 28.0<br><sub>31,-,21,31,18</sub> | 11.4<br><sub>13,-,3,9,2</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 5.0<br><sub>5,-,2,7,3</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>0,-,2,4,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0<br><sub>1,-,1,1,0</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 0.7 | 0.5 | 1.0 | 19.1 |
| DeMar DeRozan (DEN) | 98% | 21.1<br><sub>21,-,10,30,23</sub> | 11.0<br><sub>6,-,6,19,15</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>2,-,0,5,2</sub> |  | 2.2<br><sub>2,-,0,2,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.3<br><sub>0,-,0,0,0</sub> |  | 0.8 | 0.2 | 1.0 | 15.4 |
| Trevon Brazile (DEN) | 99% | 16.9<br><sub>8,28,16,17,20</sub> | 5.0<br><sub>2,7,5,5,15</sub> |  | 4.0<br><sub>4,11,2,2,1</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.4<br><sub>0,1,1,1,1</sub> |  | 0.5 | 0.6 | 0.6 | 9.6 |
| Julian Strawther (DEN) | 88% | 16.2<br><sub>17,28,17,14,23</sub> | 7.7<br><sub>12,16,4,7,17</sub> | 8.5 · –<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>1,1,4,6,5</sub> |  | 1.2<br><sub>2,4,1,2,2</sub> |  | 1.0<br><sub>1,4,0,2,3</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.5 | 0.1 | 0.8 | 11.2 |
| Marvin Bagley III (DEN) | 99% | 14.1<br><sub>9,27,8,13,12</sub> | 6.6<br><sub>7,5,2,9,5</sub> |  | 4.1<br><sub>3,7,2,4,3</sub> |  | 0.7<br><sub>1,1,1,0,0</sub> |  | 0.3<br><sub>1,0,0,1,1</sub> |  | 0.3 | 0.5 | 0.5 | 11.4 |
| Ryan Nembhard (DEN) | 80% | 12.0<br><sub>11,35,15,17,11</sub> | 4.3<br><sub>2,9,4,11,0</sub> |  | 1.3<br><sub>1,3,1,1,2</sub> |  | 2.0<br><sub>2,8,2,3,2</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.4 | 0.2 | 0.8 | 7.7 |
| Tyus Jones (DEN) | 58% | 8.1<br><sub>-,11,-,-,4</sub> | 1.9<br><sub>-,2,-,-,0</sub> |  | 0.7<br><sub>-,0,-,-,0</sub> |  | 1.4<br><sub>-,3,-,-,0</sub> |  | 0.1<br><sub>-,0,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.0 |
| Zeke Nnaji (DEN) | 52% | 7.1<br><sub>-,3,4,-,4</sub> | 2.4<br><sub>-,0,2,-,3</sub> |  | 1.5<br><sub>-,0,1,-,0</sub> |  | 0.4<br><sub>-,1,0,-,0</sub> |  | 0.1<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.3 | 0.3 | 4.3 |
| Alpha Diallo (DEN) | 58% | 7.0<br><sub>-,9,9,-,4</sub> | 2.2<br><sub>-,2,2,-,2</sub> |  | 1.2<br><sub>-,0,2,-,1</sub> |  | 0.5<br><sub>-,0,1,-,0</sub> |  | 0.1<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 3.8 |
| Keyonte George (UTA) | 99% | 34.8<br><sub>39,40,40,36,36</sub> | 19.6<br><sub>32,18,19,22,26</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>3,4,3,5,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 6.7<br><sub>5,5,3,7,13</sub> | 7.5<br><sub>o 42% · u 58%</sub> | 2.4<br><sub>7,2,1,1,4</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.2 | 2.8 | 30.1 |
| Darryn Peterson (UTA) | 99% | 32.1<br><sub>33,40,37,30,34</sub> | 15.4<br><sub>19,19,22,21,6</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>3,5,2,1,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.3<br><sub>2,4,3,6,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>2,2,1,2,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.8 | 1.9 | 24.0 |
| Ace Bailey (UTA) | 99% | 31.5<br><sub>34,34,38,32,36</sub> | 14.8<br><sub>18,26,13,23,14</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>6,6,8,5,2</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>3,0,4,2,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.9<br><sub>4,3,1,2,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.8 | 1.4 | 22.0 |
| Lauri Markkanen (UTA) | 98% | 31.1<br><sub>-,-,-,-,29</sub> | 19.9<br><sub>-,-,-,-,24</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 6.4<br><sub>-,-,-,-,5</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.4 | 1.4 | 28.2 |
| Brice Sensabaugh (UTA) | 99% | 22.8<br><sub>26,34,28,34,24</sub> | 12.9<br><sub>12,18,12,19,13</sub> |  | 3.3<br><sub>1,4,0,4,3</sub> |  | 2.0<br><sub>3,6,3,0,3</sub> |  | 2.0<br><sub>2,4,2,3,3</sub> |  | 0.7 | 0.2 | 1.3 | 18.2 |
| Jaxson Hayes (UTA) | 96% | 22.0<br><sub>20,28,25,26,26</sub> | 9.1<br><sub>1,6,16,18,19</sub> |  | 5.9<br><sub>6,10,10,9,2</sub> |  | 1.5<br><sub>2,3,3,2,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 0.9 | 16.4 |
| Jusuf Nurkic (UTA) | 100% | 21.7<br><sub>21,20,22,19,22</sub> | 9.0<br><sub>10,9,5,6,8</sub> | 7.5 · – | 8.6<br><sub>13,7,4,8,11</sub> | 8.5 | 5.2<br><sub>13,9,2,7,6</sub> | 6.5 | 0.5<br><sub>2,1,0,0,0</sub> | 0.5 | 0.9 | 0.5 | 1.7 | 22.8 |
| Cam Thomas (UTA) | 93% | 16.0<br><sub>-,16,19,14,18</sub> | 8.3<br><sub>-,5,17,4,8</sub> |  | 1.7<br><sub>-,1,0,2,4</sub> |  | 2.0<br><sub>-,2,2,3,3</sub> |  | 0.8<br><sub>-,1,2,1,0</sub> |  | 0.4 | 0.1 | 1.0 | 12.1 |
| Isaiah Collier (UTA) | 48% | 12.3<br><sub>-,-,-,18,-</sub> | 5.7<br><sub>-,-,-,11,-</sub> |  | 1.7<br><sub>-,-,-,4,-</sub> |  | 3.2<br><sub>-,-,-,5,-</sub> |  | 0.3<br><sub>-,-,-,2,-</sub> |  | 0.5 | 0.1 | 1.0 | 10.6 |
| Kyle Filipowski (UTA) | 88% | 11.7<br><sub>14,9,13,16,8</sub> | 5.8<br><sub>4,8,0,10,2</sub> |  | 3.7<br><sub>7,5,4,7,2</sub> |  | 1.3<br><sub>2,0,0,0,0</sub> |  | 0.4<br><sub>0,1,0,1,0</sub> |  | 0.5 | 0.2 | 0.7 | 10.8 |
| Josh Okogie (UTA) | 99% | 11.3<br><sub>20,16,17,13,6</sub> | 2.9<br><sub>8,3,5,2,0</sub> |  | 1.6<br><sub>2,2,3,0,0</sub> |  | 0.7<br><sub>0,1,1,3,0</sub> |  | 0.2<br><sub>1,1,1,0,0</sub> |  | 0.6 | 0.2 | 0.4 | 5.1 |
| Mo Bamba (UTA) | 58% | 9.3<br><sub>4,-,-,3,-</sub> | 3.0<br><sub>2,-,-,0,-</sub> |  | 3.2<br><sub>2,-,-,0,-</sub> |  | 0.5<br><sub>0,-,-,0,-</sub> |  | 0.1<br><sub>0,-,-,0,-</sub> |  | 0.2 | 0.6 | 0.4 | 6.8 |

</details>


### ATL @ POR
Out: Jrue Holiday (POR), Vit Krejci (POR), Shaedon Sharpe (POR), Luguentz Dort (ATL), Mouhamed Gueye (ATL), CJ McCollum (ATL), Asa Newell (ATL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels STL over 2.5 (3+) | ATL @ POR | draftkings | 2.28 | 2.26 | 1.81 | 55.3% | 41.0% | 44.2% | +0.8% | +26.1% | 0.1% |
| Dyson Daniels 3PM over 0.5 (1+) | ATL @ POR | draftkings | 2.46 | 2.45 | 1.99 | 50.3% | 38.0% | 40.8% | +0.2% | +23.8% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.3–112.7 | ATL 49% | 2.03 / 1.97 | POR +0.5 | 224.5 | POR -1.5 covers 48%; o228.5 42% |
| Expected (weighted by chance each plays) | 112.2–112.6 | ATL 50% | 2.01 / 1.99 | POR +0.5 | 224.5 | POR -1.5 covers 47%; o228.5 41% |
| if Damian Lillard plays | 112.4–114.1 | ATL 45% | 2.21 / 1.83 | POR -2.5 | 226.5 | POR -1.5 covers 52%; o228.5 45% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Wilson (ATL) | Questionable | 55% | 10.2 | 3.8 | 1.8 | 0.8 | 0.3 | 0.3 | 0.1 | 0.5 | 6.4 | small |
| Damian Lillard (POR) | Doubtful | 20% | 28.2 | 17.9 | 3.1 | 4.2 | 2.3 | 0.8 | 0.2 | 2.3 | 25.2 | full tables below |
| Rafael Castro (ATL) | Doubtful | 20% | 8.6 | 3.6 | 1.6 | 0.8 | 0.2 | 0.3 | 0.2 | 0.4 | 5.9 | small |

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Johnson | 99% | 36.9<br><sub>29,37,34,34,37</sub> | 22.9<br><sub>26,29,26,23,14</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 9.6<br><sub>12,9,8,9,7</sub> | 9.5<br><sub>o 49% · u 51%</sub> | 6.3<br><sub>7,7,4,6,4</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>1,2,1,0,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.5 | 0.5 | 3.5 | 38.8 |
| Dyson Daniels | 99% | 36.2<br><sub>29,35,36,38,36</sub> | 11.8<br><sub>17,0,16,17,11</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 8.2<br><sub>9,10,7,10,10</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 5.5<br><sub>6,5,6,3,4</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 0.7<br><sub>4,0,0,1,0</sub> | 0.5<br><sub>o 41% · u 59%</sub> | 3.0 | 0.5 | 1.9 | 25.5 |
| Nickeil Alexander-Walker | 99% | 35.3<br><sub>27,31,32,31,36</sub> | 21.0<br><sub>19,17,9,21,20</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>2,2,2,3,6</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>2,3,3,2,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.9<br><sub>3,2,0,3,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.3 | 0.5 | 2.3 | 27.8 |
| Onyeka Okongwu | 99% | 34.7<br><sub>27,34,31,28,37</sub> | 15.4<br><sub>11,15,11,10,19</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 8.7<br><sub>8,10,3,4,14</sub> | 7.5<br><sub>o 57% · u 43%</sub> | 2.8<br><sub>5,2,1,2,8</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>2,1,1,0,5</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4 | 1.1 | 1.8 | 26.8 |
| Aaron Wiggins | 99% | 31.5<br><sub>22,21,26,31,34</sub> | 16.3<br><sub>15,11,16,18,16</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>1,3,4,7,0</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>4,1,1,3,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>3,2,3,2,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.3 | 0.4 | 1.7 | 22.4 |
| Kingston Flemings | 88% | 28.2<br><sub>30,21,25,31,25</sub> | 8.7<br><sub>4,2,11,4,5</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 3.4<br><sub>2,4,5,6,0</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 4.2<br><sub>7,3,4,9,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 0.7<br><sub>0,0,0,0,1</sub> |  | 1.0 | 0.3 | 2.2 | 16.2 |
| Corey Kispert | 91% | 19.7<br><sub>19,14,15,19,24</sub> | 9.8<br><sub>12,3,16,7,11</sub> |  | 3.0<br><sub>10,0,2,6,8</sub> |  | 1.3<br><sub>3,1,0,1,0</sub> |  | 1.4<br><sub>2,1,4,1,1</sub> |  | 0.3 | 0.2 | 0.8 | 14.1 |
| Zuby Ejiofor | 93% | 15.6<br><sub>21,14,17,20,11</sub> | 5.0<br><sub>10,6,7,2,1</sub> |  | 3.4<br><sub>5,5,5,4,1</sub> |  | 1.3<br><sub>1,1,4,3,0</sub> |  | 0.4<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.3 | 0.7 | 9.6 |
| Jock Landale | 48% | 14.0<br><sub>-,-,-,4,-</sub> | 6.3<br><sub>-,-,-,2,-</sub> |  | 3.5<br><sub>-,-,-,0,-</sub> |  | 1.1<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.4 | 0.7 | 10.9 |
| RayJ Dennis | 38% | 8.9<br><sub>4,-,-,-,-</sub> | 3.4<br><sub>0,-,-,-,-</sub> |  | 1.3<br><sub>0,-,-,-,-</sub> |  | 1.3<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.6 | 6.0 |
| Dorian Finney-Smith | 35% | 7.0<br><sub>4,-,-,-,-</sub> | 1.7<br><sub>2,-,-,-,-</sub> |  | 1.1<br><sub>1,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.2 |

</details>

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija | 91% | 34.5<br><sub>15,35,33,39,33</sub> | 25.0<br><sub>7,20,27,23,27</sub> | 26.5 · –<br><sub>o 46% · u 53%</sub> | 7.5<br><sub>7,15,8,9,9</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 6.4<br><sub>0,7,10,5,4</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>0,0,3,4,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.6 | 4.3 | 38.9 |
| Toumani Camara | 99% | 34.2<br><sub>33,38,34,37,32</sub> | 13.5<br><sub>6,26,18,5,17</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 5.0<br><sub>5,4,8,6,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>1,0,1,3,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>0,6,4,1,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.7 | 1.6 | 20.5 |
| Ja Morant | 76% | 31.8<br><sub>28,29,26,33,32</sub> | 21.6<br><sub>24,12,14,26,12</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>3,4,1,3,3</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 6.5<br><sub>10,3,4,1,0</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>2,1,2,4,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.3 | 3.8 | 31.6 |
| Scoot Henderson | 99% | 30.5<br><sub>34,28,33,34,21</sub> | 15.7<br><sub>20,11,26,15,9</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>5,3,3,3,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 3.5<br><sub>4,2,2,3,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>2,0,4,3,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.0 | 0.3 | 2.7 | 22.3 |
| Donovan Clingan | 99% | 30.4<br><sub>36,35,31,28,27</sub> | 12.8<br><sub>11,17,13,12,6</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 12.7<br><sub>13,13,14,6,10</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>2,3,1,2,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1<br><sub>2,0,0,2,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.7 | 2.2 | 1.6 | 28.3 |
| Sidy Cissoko | 99% | 28.0<br><sub>36,25,28,21,27</sub> | 8.5<br><sub>18,4,2,2,14</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>6,3,4,4,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>0,1,2,3,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>2,0,0,0,4</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.5 | 1.4 | 14.2 |
| Robert Williams III | 88% | 18.2<br><sub>-,-,-,17,19</sub> | 6.3<br><sub>-,-,-,0,3</sub> | 6.5 · –<br><sub>o 45% · u 55%</sub> | 7.7<br><sub>-,-,-,10,10</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 1.3<br><sub>-,-,-,1,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.6 | 1.4 | 0.9 | 15.4 |
| Chris Youngblood | 96% | 13.4<br><sub>-,-,8,8,14</sub> | 5.6<br><sub>-,-,0,5,0</sub> |  | 1.6<br><sub>-,-,2,0,2</sub> |  | 0.8<br><sub>-,-,0,0,0</sub> |  | 0.8<br><sub>-,-,0,1,0</sub> |  | 0.4 | 0.2 | 0.7 | 8.1 |
| Micah Potter | 86% | 12.6<br><sub>17,12,16,10,16</sub> | 4.8<br><sub>6,0,3,0,2</sub> |  | 3.5<br><sub>5,4,5,2,5</sub> |  | 0.9<br><sub>2,0,3,1,2</sub> |  | 0.5<br><sub>2,0,0,0,0</sub> |  | 0.3 | 0.3 | 0.7 | 9.3 |
| Jayson Kent | 76% | 12.1<br><sub>-,-,6,7,8</sub> | 4.2<br><sub>-,-,3,0,3</sub> |  | 1.6<br><sub>-,-,2,0,1</sub> |  | 0.5<br><sub>-,-,0,0,0</sub> |  | 0.5<br><sub>-,-,1,0,1</sub> |  | 0.5 | 0.1 | 0.5 | 6.3 |
| Branden Carlson | 80% | 8.1<br><sub>8,9,-,2,5</sub> | 2.4<br><sub>0,4,-,0,0</sub> |  | 2.1<br><sub>2,2,-,1,2</sub> |  | 0.4<br><sub>1,0,-,0,1</sub> |  | 0.1<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.4 | 0.5 | 4.9 |
| Yang Hansen | 64% | 7.6<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.7 | 5.3 |
| John Tonje | 63% | 6.6<br><sub>-,-,-,2,5</sub> | 2.6<br><sub>-,-,-,0,2</sub> |  | 1.4<br><sub>-,-,-,0,1</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.2 | 0.1 | 0.4 | 4.5 |

</details>

<details><summary>if Damian Lillard plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Johnson (ATL) | 99% | 36.9<br><sub>29,37,34,34,37</sub> | 22.9<br><sub>26,29,26,23,14</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 9.6<br><sub>12,9,8,9,7</sub> | 9.5<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>7,7,4,6,4</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>1,2,1,0,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.5 | 0.5 | 3.5 | 38.8 |
| Dyson Daniels (ATL) | 99% | 36.3<br><sub>29,35,36,38,36</sub> | 11.8<br><sub>17,0,16,17,11</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 8.2<br><sub>9,10,7,10,10</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 5.5<br><sub>6,5,6,3,4</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 0.7<br><sub>4,0,0,1,0</sub> | 0.5<br><sub>o 41% · u 59%</sub> | 3.0 | 0.5 | 2.0 | 25.5 |
| Nickeil Alexander-Walker (ATL) | 99% | 35.3<br><sub>27,31,32,31,36</sub> | 20.9<br><sub>19,17,9,21,20</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>2,2,2,3,6</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>2,3,3,2,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 3.0<br><sub>3,2,0,3,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.3 | 0.5 | 2.3 | 27.7 |
| Onyeka Okongwu (ATL) | 99% | 34.6<br><sub>27,34,31,28,37</sub> | 15.3<br><sub>11,15,11,10,19</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 8.7<br><sub>8,10,3,4,14</sub> | 7.5<br><sub>o 57% · u 43%</sub> | 2.8<br><sub>5,2,1,2,8</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>2,1,1,0,5</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4 | 1.1 | 1.8 | 26.7 |
| Aaron Wiggins (ATL) | 99% | 31.5<br><sub>22,21,26,31,34</sub> | 16.4<br><sub>15,11,16,18,16</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>1,3,4,7,0</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>4,1,1,3,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>3,2,3,2,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.3 | 0.4 | 1.7 | 22.4 |
| Kingston Flemings (ATL) | 88% | 28.2<br><sub>30,21,25,31,25</sub> | 8.7<br><sub>4,2,11,4,5</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 3.4<br><sub>2,4,5,6,0</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 4.2<br><sub>7,3,4,9,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 0.7<br><sub>0,0,0,0,1</sub> |  | 1.0 | 0.3 | 2.2 | 16.3 |
| Corey Kispert (ATL) | 91% | 19.7<br><sub>19,14,15,19,24</sub> | 9.8<br><sub>12,3,16,7,11</sub> |  | 3.0<br><sub>10,0,2,6,8</sub> |  | 1.3<br><sub>3,1,0,1,0</sub> |  | 1.4<br><sub>2,1,4,1,1</sub> |  | 0.3 | 0.2 | 0.8 | 14.1 |
| Zuby Ejiofor (ATL) | 93% | 15.6<br><sub>21,14,17,20,11</sub> | 4.9<br><sub>10,6,7,2,1</sub> |  | 3.4<br><sub>5,5,5,4,1</sub> |  | 1.3<br><sub>1,1,4,3,0</sub> |  | 0.4<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.3 | 0.7 | 9.6 |
| Jock Landale (ATL) | 48% | 14.1<br><sub>-,-,-,4,-</sub> | 6.4<br><sub>-,-,-,2,-</sub> |  | 3.5<br><sub>-,-,-,0,-</sub> |  | 1.2<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.4 | 0.7 | 11.1 |
| RayJ Dennis (ATL) | 38% | 8.8<br><sub>4,-,-,-,-</sub> | 3.4<br><sub>0,-,-,-,-</sub> |  | 1.2<br><sub>0,-,-,-,-</sub> |  | 1.3<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 6.0 |
| Dorian Finney-Smith (ATL) | 35% | 6.9<br><sub>4,-,-,-,-</sub> | 1.6<br><sub>2,-,-,-,-</sub> |  | 1.1<br><sub>1,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.1 |
| Deni Avdija (POR) | 91% | 32.2<br><sub>15,35,33,39,33</sub> | 22.6<br><sub>7,20,27,23,27</sub> | 26.5 · –<br><sub>o 46% · u 53%</sub> | 7.1<br><sub>7,15,8,9,9</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>0,7,10,5,4</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>0,0,3,4,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.6 | 3.9 | 35.6 |
| Toumani Camara (POR) | 99% | 31.7<br><sub>33,38,34,37,32</sub> | 12.3<br><sub>6,26,18,5,17</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 4.8<br><sub>5,4,8,6,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>1,0,1,3,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>0,6,4,1,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.6 | 1.4 | 18.8 |
| Ja Morant (POR) | 76% | 29.4<br><sub>28,29,26,33,32</sub> | 18.8<br><sub>24,12,14,26,12</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>3,4,1,3,3</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 6.0<br><sub>10,3,4,1,0</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>2,1,2,4,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.3 | 3.5 | 28.0 |
| Damian Lillard (POR) | 100% | 28.2<br><sub>-,-,-,-,-</sub> | 17.9<br><sub>-,-,-,-,-</sub> |  | 3.1<br><sub>-,-,-,-,-</sub> |  | 4.2<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.2 | 2.3 | 25.2 |
| Donovan Clingan (POR) | 99% | 27.9<br><sub>36,35,31,28,27</sub> | 11.5<br><sub>11,17,13,12,6</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 12.0<br><sub>13,13,14,6,10</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>2,3,1,2,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0<br><sub>2,0,0,2,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.6 | 2.0 | 1.4 | 25.9 |
| Scoot Henderson (POR) | 99% | 26.1<br><sub>34,28,33,34,21</sub> | 12.9<br><sub>20,11,26,15,9</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>5,3,3,3,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.8<br><sub>4,2,2,3,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>2,0,4,3,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.3 | 2.2 | 18.4 |
| Sidy Cissoko (POR) | 99% | 24.5<br><sub>36,25,28,21,27</sub> | 7.2<br><sub>18,4,2,2,14</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>6,3,4,4,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>0,1,2,3,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.0<br><sub>2,0,0,0,4</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.5 | 1.1 | 12.0 |
| Robert Williams III (POR) | 88% | 16.4<br><sub>-,-,-,17,19</sub> | 5.6<br><sub>-,-,-,0,3</sub> | 6.5 · –<br><sub>o 45% · u 55%</sub> | 6.9<br><sub>-,-,-,10,10</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>-,-,-,1,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.5 | 1.2 | 0.8 | 13.6 |
| Micah Potter (POR) | 86% | 11.0<br><sub>17,12,16,10,16</sub> | 4.3<br><sub>6,0,3,0,2</sub> |  | 3.1<br><sub>5,4,5,2,5</sub> |  | 0.8<br><sub>2,0,3,1,2</sub> |  | 0.4<br><sub>2,0,0,0,0</sub> |  | 0.3 | 0.3 | 0.6 | 8.2 |
| Chris Youngblood (POR) | 96% | 9.8<br><sub>-,-,8,8,14</sub> | 3.9<br><sub>-,-,0,5,0</sub> |  | 1.2<br><sub>-,-,2,0,2</sub> |  | 0.6<br><sub>-,-,0,0,0</sub> |  | 0.5<br><sub>-,-,0,1,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.7 |
| Jayson Kent (POR) | 76% | 7.5<br><sub>-,-,6,7,8</sub> | 2.6<br><sub>-,-,3,0,3</sub> |  | 1.0<br><sub>-,-,2,0,1</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.2<br><sub>-,-,1,0,1</sub> |  | 0.3 | 0.1 | 0.3 | 3.9 |
| Branden Carlson (POR) | 80% | 6.0<br><sub>8,9,-,2,5</sub> | 1.8<br><sub>0,4,-,0,0</sub> |  | 1.6<br><sub>2,2,-,1,2</sub> |  | 0.3<br><sub>1,0,-,0,1</sub> |  | 0.1<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.3 | 0.4 | 3.7 |
| Yang Hansen (POR) | 64% | 5.8<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.5 | 4.3 |
| John Tonje (POR) | 63% | 5.7<br><sub>-,-,-,2,5</sub> | 2.6<br><sub>-,-,-,0,2</sub> |  | 1.2<br><sub>-,-,-,0,1</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.2 | 0.1 | 0.4 | 4.3 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-12/`._
