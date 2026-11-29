# NBA model · Sun 29 Nov 2026 (US date)

Updated **Mon 30 Nov, 04:12 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-11-29/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija AST over 11.5 (12+) | NOP @ POR | draftkings | 17.80 | 15.11 | 7.80 | 12.8% | 5.2% | 6.6% | +17.9% | +128.3% | 0.3% |
| Deni Avdija AST over 9.5 (10+) | NOP @ POR | draftkings | 6.86 | 6.19 | 3.63 | 27.6% | 13.6% | 16.2% | +10.8% | +89.1% | 0.5% |
| Scottie Barnes AST over 11.5 (12+) | DEN @ TOR | draftkings | 17.40 | 15.82 | 9.42 | 10.6% | 5.4% | 6.3% | +10.0% | +84.7% | 0.1% |
| Deni Avdija PRA over 59.5 (60+) | NOP @ POR | draftkings | 19.00 | 17.51 | 10.78 | 9.3% | 4.9% | 5.7% | +8.5% | +76.3% | 0.1% |
| Darius Acuff Jr. AST over 11.5 (12+) | MIN @ SAC | draftkings | 17.00 | 15.72 | 9.74 | 10.3% | 5.5% | 6.4% | +8.1% | +74.5% | 0.1% |
| Deni Avdija PA over 54.5 (55+) | NOP @ POR | draftkings | 27.00 | 25.06 | 15.64 | 6.4% | 3.5% | 4.0% | +7.8% | +72.7% | 0.1% |
| Devin Booker AST over 9.5 (10+) | PHX @ UTA | draftkings | 13.40 | 12.64 | 8.22 | 12.2% | 7.0% | 7.9% | +6.1% | +63.1% | 0.1% |
| Deni Avdija PTS over 44.5 (45+) | NOP @ POR | draftkings | 24.00 | 22.68 | 14.79 | 6.8% | 3.9% | 4.4% | +5.9% | +62.2% | 0.1% |
| Donovan Clingan PTS over 24.5 (25+) | NOP @ POR | draftkings | 24.00 | 22.68 | 14.88 | 6.7% | 3.9% | 4.4% | +5.7% | +61.2% | 0.1% |
| Donovan Clingan AST over 5.5 (6+) | NOP @ POR | draftkings | 17.00 | 16.08 | 10.56 | 9.5% | 5.5% | 6.2% | +5.7% | +61.0% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| SAC to win | MIN @ SAC | draftkings | 3.96 | Rudy Gobert | 27.9% | 23.3% | +7.5% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keaton Wagler AST over 2.5 (3+) | LAC @ GSW | draftkings | 2.40 | 2.13 | 3.04 | 32.9% | 49.9% | 46.8% | +12.4% | -21.1% | 2.0% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| LAL @ MEM | Mon 30 Nov 08:00 | 117.6–114.1 | LAL 60% | 1.67 / 2.49 | MEM +3.5 | 231.5 | MEM +4.5 covers 52%; o230.5 52% |
| BOS @ SAS | Mon 30 Nov 08:00 | 106.4–110.0 | BOS 40% | 2.49 / 1.67 | SAS -3.5 | 216.5 | SAS -4.5 covers 48%; o214.5 54% |
| PHX @ UTA | Mon 30 Nov 09:00 | 119.3–114.2 | PHX 64% | 1.56 / 2.79 | UTA +5.5 | 233.5 | UTA +4.5 covers 48%; o221.5 74% |
| MIA @ CLE | Mon 30 Nov 07:30 | 121.0–122.0 | MIA 47% | 2.11 / 1.90 | CLE -1.5 | 242.5 | CLE +1.5 covers 56%; o240.5 56% |
| ORL @ DET | Mon 30 Nov 10:00 | 105.7–110.8 | ORL 36% | 2.77 / 1.56 | DET -5.5 | 216.5 | DET -4.5 covers 52%; o204.5 74% |
| ATL @ NYK | Mon 30 Nov 10:00 | 108.1–112.1 | ATL 39% | 2.58 / 1.63 | NYK -4.5 | 219.5 | NYK -5.5 covers 46%; o217.5 55% |
| DEN @ TOR | Mon 30 Nov 10:00 | 115.1–108.8 | DEN 67% | 1.49 / 3.04 | TOR +6.5 | 223.5 | TOR +2.5 covers 38%; o223.5 51% |
| NOP @ POR | Mon 30 Nov 10:00 | 108.1–117.1 | NOP 26% | 3.86 / 1.35 | POR -9.5 | 225.5 | POR -10.5 covers 46%; o228.5 43% |
| LAC @ GSW | Mon 30 Nov 12:30 | 108.9–111.6 | LAC 42% | 2.37 / 1.73 | GSW -2.5 | 220.5 | GSW -3.5 covers 48%; o215.5 60% |
| MIN @ SAC | Mon 30 Nov 13:00 | 118.5–110.1 | MIN 72% | 1.39 / 3.58 | SAC +8.5 | 228.5 | SAC +9.5 covers 53%; o220.5 66% |

### LAL @ MEM
Out: Cameron Boozer (MEM), Zach Edey (MEM), Jerami Grant (MEM), GG Jackson (MEM), Scotty Pippen Jr. (MEM)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.6–114.1 | LAL 60% | 1.67 / 2.49 | MEM +3.5 | 231.5 | MEM +4.5 covers 52%; o230.5 52% |
| Expected (weighted by chance each plays) | 117.7–114.2 | LAL 60% | 1.67 / 2.48 | MEM +3.5 | 231.5 | MEM +4.5 covers 52%; o230.5 53% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Isaiah Stewart (MEM) | Questionable | 55% | 18.3 | 8.7 | 3.8 | 0.8 | 0.6 | 0.4 | 0.8 | 0.9 | 13.4 | small |

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic | 99% | 35.3<br><sub>42,37,36,33,39</sub> | 32.6<br><sub>36,29,25,28,31</sub> | 33.5 · –<br><sub>o 49% · u 51%</sub> | 6.6<br><sub>6,5,4,4,6</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 7.6<br><sub>7,7,8,8,8</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>5,2,2,3,1</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.8 | 0.5 | 4.2 | 46.8 |
| Austin Reaves | 98% | 33.6<br><sub>-,-,-,-,36</sub> | 21.4<br><sub>-,-,-,-,21</sub> | 22.5 · –<br><sub>o 46% · u 54%</sub> | 4.2<br><sub>-,-,-,-,8</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>-,-,-,-,1</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>-,-,-,-,5</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.0 | 0.5 | 3.0 | 30.3 |
| Walker Kessler | 99% | 29.1<br><sub>-,31,30,36,35</sub> | 11.8<br><sub>-,10,15,10,10</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 11.1<br><sub>-,11,7,12,13</sub> | 10.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>-,1,2,0,4</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.1<br><sub>-,0,1,0,0</sub> |  | 0.9 | 2.2 | 1.6 | 24.6 |
| Quentin Grimes | 99% | 26.3<br><sub>42,35,35,30,26</sub> | 10.7<br><sub>47,20,13,9,9</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>6,7,5,3,0</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>3,4,7,8,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4<br><sub>10,4,1,1,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.3 | 1.4 | 16.5 |
| Jake LaRavia | 98% | 24.6<br><sub>23,30,24,37,34</sub> | 6.5<br><sub>4,4,6,15,10</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 4.2<br><sub>5,6,3,10,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>2,2,0,1,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.6<br><sub>0,0,1,1,2</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.6 | 1.1 | 12.2 |
| Matisse Thybulle | 99% | 20.0<br><sub>31,21,27,27,21</sub> | 5.7<br><sub>7,2,14,14,0</sub> | 6.5 · –<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>6,1,1,4,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0<br><sub>0,3,1,0,2</sub> |  | 0.9<br><sub>2,0,4,2,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.9 | 0.7 | 0.7 | 9.0 |
| Ziaire Williams | 98% | 17.1<br><sub>24,18,28,19,16</sub> | 6.3<br><sub>0,7,5,9,0</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>1,2,0,4,2</sub> |  | 1.0<br><sub>1,0,1,0,3</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.7<br><sub>0,1,1,2,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.9 | 0.2 | 0.7 | 9.3 |
| Collin Sexton | 99% | 16.8<br><sub>25,20,18,23,15</sub> | 9.9<br><sub>10,12,10,12,12</sub> |  | 1.8<br><sub>4,0,1,2,4</sub> |  | 2.1<br><sub>3,1,4,4,0</sub> |  | 0.9<br><sub>1,1,0,2,1</sub> |  | 0.7 | 0.2 | 1.4 | 13.8 |
| Sandro Mamukelashvili | 99% | 15.6<br><sub>23,21,20,13,13</sub> | 6.5<br><sub>3,6,9,2,3</sub> |  | 3.5<br><sub>3,3,9,4,4</sub> |  | 1.1<br><sub>2,0,2,2,0</sub> |  | 0.7<br><sub>0,0,0,0,1</sub> |  | 0.6 | 0.4 | 0.7 | 11.2 |
| Arthur Kaluma | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.1 |
| AK Okereke | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Jarred Vanderbilt | 91% | 7.9<br><sub>14,12,10,12,6</sub> | 1.9<br><sub>4,0,4,1,0</sub> |  | 2.3<br><sub>7,5,4,2,1</sub> |  | 0.7<br><sub>0,3,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.2 | 0.4 | 4.9 |
| Kevon Looney | 35% | 6.7<br><sub>17,-,-,-,-</sub> | 1.5<br><sub>4,-,-,-,-</sub> |  | 2.5<br><sub>8,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.6 |
| Carson Cooper | 48% | 6.1<br><sub>18,2,-,-,-</sub> | 1.9<br><sub>3,2,-,-,-</sub> |  | 1.9<br><sub>4,1,-,-,-</sub> |  | 0.4<br><sub>2,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 4.2 |
| Cameron Carr | 64% | 6.0<br><sub>-,2,12,10,-</sub> | 2.7<br><sub>-,5,5,9,-</sub> |  | 0.8<br><sub>-,0,1,0,-</sub> |  | 0.4<br><sub>-,1,0,0,-</sub> |  | 0.2<br><sub>-,1,1,1,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |
| Jaden Hardy | 38% | 5.8<br><sub>-,2,-,-,-</sub> | 3.6<br><sub>-,0,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.0 | 0.4 | 4.7 |
| Adou Thiero | 52% | 5.8<br><sub>6,6,-,-,-</sub> | 2.1<br><sub>0,0,-,-,-</sub> |  | 1.4<br><sub>0,1,-,-,-</sub> |  | 0.5<br><sub>1,1,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.0 |
| Chris Manon | 52% | 5.3<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.1 |

</details>

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward | 99% | 31.1<br><sub>25,30,30,26,28</sub> | 18.3<br><sub>19,23,16,14,22</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 7.5<br><sub>4,7,9,10,3</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>4,2,3,1,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>5,4,0,0,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2 | 0.4 | 2.3 | 29.1 |
| Ty Jerome | 98% | 30.2<br><sub>-,27,29,25,27</sub> | 23.5<br><sub>-,18,29,17,18</sub> | 21.5 · –<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>-,4,4,5,1</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 5.6<br><sub>-,6,3,7,3</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>-,3,7,1,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.2 | 2.8 | 32.4 |
| Jaylen Wells | 99% | 28.4<br><sub>24,25,20,27,25</sub> | 12.6<br><sub>22,8,8,19,10</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>7,1,2,6,3</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.4<br><sub>0,0,0,1,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.8<br><sub>4,0,2,3,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.1 | 1.0 | 17.4 |
| Kris Murray | 93% | 27.6<br><sub>4,12,32,32,29</sub> | 6.8<br><sub>0,7,9,8,6</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>1,0,3,4,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>0,0,1,3,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.7<br><sub>0,1,1,0,0</sub> | 0.5<br><sub>o 53% · u 47%</sub> | 1.4 | 0.5 | 0.9 | 12.3 |
| Cam Spencer | 99% | 27.0<br><sub>27,30,21,24,28</sub> | 13.3<br><sub>9,9,24,16,16</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>2,5,1,0,6</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 6.4<br><sub>11,5,5,4,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>1,0,3,2,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.2 | 1.7 | 22.8 |
| Taylor Hendricks | 93% | 25.1<br><sub>20,27,24,25,20</sub> | 10.6<br><sub>11,5,3,5,7</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>1,7,4,0,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>1,2,1,1,0</sub> |  | 1.2<br><sub>0,0,1,0,1</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.5 | 1.2 | 16.7 |
| Javon Small | 98% | 22.4<br><sub>25,-,19,17,17</sub> | 10.8<br><sub>14,-,3,8,19</sub> |  | 3.2<br><sub>7,-,3,2,1</sub> |  | 4.2<br><sub>7,-,5,1,2</sub> |  | 1.4<br><sub>2,-,0,2,3</sub> |  | 0.9 | 0.2 | 1.6 | 18.1 |
| Olivier-Maxence Prosper | 91% | 21.2<br><sub>24,23,19,19,18</sub> | 10.5<br><sub>16,7,6,9,5</sub> |  | 4.0<br><sub>5,6,3,4,3</sub> |  | 1.0<br><sub>1,0,0,2,0</sub> |  | 1.0<br><sub>1,0,0,1,1</sub> |  | 0.8 | 0.2 | 1.0 | 15.5 |
| Quinten Post | 88% | 15.3<br><sub>10,-,3,14,14</sub> | 6.1<br><sub>5,-,0,0,4</sub> |  | 3.2<br><sub>1,-,0,4,5</sub> |  | 0.6<br><sub>0,-,0,0,2</sub> |  | 0.7<br><sub>0,-,0,0,1</sub> |  | 0.4 | 0.2 | 0.6 | 10.0 |
| Lawson Lovering | 52% | 15.0<br><sub>-,-,-,-,20</sub> | 3.9<br><sub>-,-,-,-,2</sub> |  | 3.8<br><sub>-,-,-,-,3</sub> |  | 0.9<br><sub>-,-,-,-,1</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.7 | 0.4 | 0.9 | 8.6 |
| Jahmai Mashack | 58% | 13.9<br><sub>26,22,-,4,-</sub> | 3.6<br><sub>0,0,-,0,-</sub> |  | 1.8<br><sub>3,2,-,0,-</sub> |  | 1.6<br><sub>4,1,-,0,-</sub> |  | 0.2<br><sub>0,0,-,0,-</sub> |  | 0.6 | 0.2 | 0.9 | 7.0 |

</details>


### BOS @ SAS
Out: Tobias Harris (SAS), Devin Carter (BOS)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 106.4–110.0 | BOS 40% | 2.49 / 1.67 | SAS -3.5 | 216.5 | SAS -4.5 covers 48%; o214.5 54% |
| Expected (weighted by chance each plays) | 106.5–109.8 | BOS 41% | 2.46 / 1.69 | SAS -3.5 | 216.5 | SAS -4.5 covers 47%; o214.5 53% |
| if Keldon Johnson plays | 106.4–110.4 | BOS 39% | 2.57 / 1.64 | SAS -4.5 | 216.5 | SAS -4.5 covers 49%; o214.5 55% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Mitchell Robinson (BOS) | Questionable | 55% | 11.7 | 3.5 | 4.1 | 0.5 | 0.0 | 0.4 | 0.5 | 0.5 | 8.1 | small |
| Keldon Johnson (SAS) | Questionable | 55% | 21.0 | 8.1 | 4.7 | 1.7 | 0.7 | 0.5 | 0.1 | 0.9 | 14.5 | full tables below |
| Amari Williams (BOS) | Questionable | 55% | 5.3 | 1.3 | 1.5 | 0.3 | 0.0 | 0.1 | 0.3 | 0.3 | 3.2 | small |

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 35.9<br><sub>37,-,38,37,38</sub> | 25.4<br><sub>24,-,27,41,20</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 8.4<br><sub>8,-,10,6,9</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>3,-,6,8,5</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 2.8<br><sub>3,-,4,6,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.1 | 0.5 | 3.1 | 39.6 |
| Paul George | 99% | 31.9<br><sub>23,37,-,33,29</sub> | 17.6<br><sub>10,19,-,28,8</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>4,8,-,4,3</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 3.1<br><sub>1,5,-,9,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>1,2,-,6,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.7 | 0.4 | 2.1 | 26.0 |
| Derrick White | 88% | 31.4<br><sub>35,-,32,30,31</sub> | 11.8<br><sub>12,-,14,6,13</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 3.7<br><sub>3,-,3,7,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>8,-,5,5,0</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.8<br><sub>0,-,2,2,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.8 | 1.3 | 19.4 |
| Payton Pritchard | 99% | 30.7<br><sub>30,34,28,28,35</sub> | 13.1<br><sub>15,9,5,14,10</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>1,6,1,4,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.9<br><sub>2,8,4,2,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>3,0,1,4,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.1 | 1.1 | 20.5 |
| Neemias Queta | 99% | 28.1<br><sub>27,30,30,25,33</sub> | 11.5<br><sub>17,15,6,21,11</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 9.1<br><sub>10,7,10,5,22</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>3,1,4,2,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.2<br><sub>0,1,0,0,0</sub> | 0.5<br><sub>o 21% · u 79%</sub> | 0.7 | 1.1 | 1.4 | 22.8 |
| Sam Hauser | 99% | 22.7<br><sub>17,31,22,22,25</sub> | 7.2<br><sub>9,14,3,4,8</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>2,6,1,3,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.1<br><sub>2,2,2,1,0</sub> |  | 1.4<br><sub>3,4,1,1,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.4 | 0.2 | 0.3 | 11.4 |
| Baylor Scheierman | 99% | 15.8<br><sub>13,18,15,19,12</sub> | 4.4<br><sub>0,4,3,8,3</sub> |  | 3.0<br><sub>1,3,4,4,3</sub> |  | 1.0<br><sub>1,1,1,1,0</sub> |  | 0.6<br><sub>0,0,1,2,1</sub> |  | 0.6 | 0.1 | 0.5 | 8.4 |
| Luka Garza | 99% | 14.6<br><sub>5,17,17,18,15</sub> | 6.6<br><sub>0,5,10,7,4</sub> |  | 3.4<br><sub>1,5,5,4,2</sub> |  | 1.1<br><sub>1,1,0,0,0</sub> |  | 0.7<br><sub>0,0,0,1,0</sub> |  | 0.3 | 0.3 | 0.5 | 11.0 |
| Hugo Gonzalez | 98% | 13.5<br><sub>16,17,22,9,16</sub> | 3.8<br><sub>2,5,6,0,9</sub> |  | 2.9<br><sub>6,4,2,5,3</sub> |  | 0.6<br><sub>0,1,0,0,1</sub> |  | 0.4<br><sub>0,1,2,0,1</sub> |  | 0.5 | 0.3 | 0.5 | 7.2 |
| Mike Conley | 47% | 9.3<br><sub>-,18,16,-,-</sub> | 3.1<br><sub>-,19,6,-,-</sub> |  | 1.1<br><sub>-,4,2,-,-</sub> |  | 1.1<br><sub>-,2,4,-,-</sub> |  | 0.3<br><sub>-,4,2,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 5.3 |
| Jordan Walsh | 76% | 8.9<br><sub>4,8,9,5,-</sub> | 2.4<br><sub>0,1,2,0,-</sub> |  | 1.8<br><sub>0,4,0,2,-</sub> |  | 0.4<br><sub>0,0,0,1,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.2 | 0.2 | 4.5 |
| Ron Harper Jr. | 72% | 7.7<br><sub>-,13,6,8,6</sub> | 3.0<br><sub>-,3,5,2,0</sub> |  | 1.0<br><sub>-,0,1,0,1</sub> |  | 0.4<br><sub>-,1,0,0,0</sub> |  | 0.3<br><sub>-,1,1,0,0</sub> |  | 0.3 | 0.1 | 0.2 | 4.4 |
| Chris Cenac Jr. | 64% | 7.0<br><sub>17,12,5,6,-</sub> | 2.6<br><sub>6,2,0,0,-</sub> |  | 1.6<br><sub>6,3,2,2,-</sub> |  | 0.3<br><sub>0,0,0,1,-</sub> |  | 0.1<br><sub>1,0,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.6 |

</details>

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Victor Wembanyama | 99% | 33.4<br><sub>33,32,-,35,35</sub> | 26.9<br><sub>32,50,-,44,25</sub> | 27.5 · –<br><sub>o 46% · u 54%</sub> | 13.2<br><sub>11,19,-,16,16</sub> | 11.5<br><sub>o 54% · u 46%</sub> | 3.2<br><sub>3,1,-,3,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.4<br><sub>2,5,-,3,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0 | 2.9 | 2.6 | 43.3 |
| Stephon Castle | 99% | 33.0<br><sub>33,29,37,34,36</sub> | 17.4<br><sub>21,19,28,20,26</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 5.5<br><sub>6,3,8,6,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 6.9<br><sub>12,6,11,9,9</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>2,5,4,2,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.3 | 2.7 | 29.8 |
| Devin Vassell | 99% | 32.4<br><sub>32,26,34,38,35</sub> | 11.7<br><sub>15,10,16,18,5</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 4.1<br><sub>4,3,6,3,5</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>4,2,2,1,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>1,2,4,3,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.4 | 0.9 | 18.4 |
| Dylan Harper | 99% | 30.9<br><sub>-,-,-,-,24</sub> | 15.7<br><sub>-,-,-,-,14</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>-,-,-,-,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>-,-,-,-,3</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.3<br><sub>-,-,-,-,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.8 | 0.3 | 1.7 | 25.1 |
| De'Aaron Fox | 99% | 30.3<br><sub>32,26,-,-,30</sub> | 13.0<br><sub>10,5,-,-,12</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>2,2,-,-,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>5,10,-,-,2</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.2<br><sub>0,0,-,-,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0 | 0.3 | 2.0 | 22.1 |
| Julian Champagnie | 99% | 29.1<br><sub>29,25,30,37,31</sub> | 10.8<br><sub>20,9,22,11,7</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>4,3,7,4,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>1,3,3,1,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>4,3,6,1,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.7 | 0.5 | 0.7 | 17.4 |
| Luke Kornet | 99% | 14.3<br><sub>15,10,29,13,13</sub> | 3.7<br><sub>4,0,18,4,4</sub> |  | 3.9<br><sub>0,3,11,5,2</sub> |  | 1.1<br><sub>3,0,3,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.5 | 0.3 | 8.6 |
| Carter Bryant | 97% | 12.6<br><sub>13,20,12,14,14</sub> | 4.4<br><sub>3,8,0,2,3</sub> |  | 2.3<br><sub>1,3,3,6,3</sub> |  | 0.7<br><sub>0,0,2,1,0</sub> |  | 0.6<br><sub>1,2,0,0,1</sub> |  | 0.2 | 0.3 | 0.4 | 7.4 |
| Harrison Barnes | 96% | 12.3<br><sub>16,21,26,15,3</sub> | 4.4<br><sub>9,3,9,5,0</sub> |  | 1.4<br><sub>2,5,2,0,0</sub> |  | 0.7<br><sub>1,2,2,1,0</sub> |  | 0.6<br><sub>1,0,1,1,0</sub> |  | 0.2 | 0.1 | 0.3 | 6.5 |
| Jordan McLaughlin | 67% | 9.7<br><sub>11,18,14,15,-</sub> | 2.7<br><sub>0,0,6,4,-</sub> |  | 1.3<br><sub>1,3,2,2,-</sub> |  | 1.3<br><sub>5,2,0,0,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.1 | 0.4 | 5.2 |
| Tarris Reed Jr. | 52% | 7.0<br><sub>-,6,15,-,-</sub> | 2.2<br><sub>-,0,7,-,-</sub> |  | 2.6<br><sub>-,4,7,-,-</sub> |  | 0.4<br><sub>-,0,1,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 5.2 |
| Ja'Kobi Gillespie | 67% | 6.5<br><sub>-,-,15,7,-</sub> | 2.2<br><sub>-,-,3,0,-</sub> |  | 0.8<br><sub>-,-,2,1,-</sub> |  | 0.6<br><sub>-,-,4,0,-</sub> |  | 0.2<br><sub>-,-,1,0,-</sub> |  | 0.1 | 0.1 | 0.3 | 3.6 |
| Maliq Brown | 88% | 6.3<br><sub>-,-,1,-,-</sub> | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.9<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.1 | 0.3 | 0.3 | 1.5 |
| David Jones Garcia | 52% | 5.8<br><sub>-,4,2,-,-</sub> | 2.1<br><sub>-,0,2,-,-</sub> |  | 1.0<br><sub>-,1,0,-,-</sub> |  | 0.8<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.9 |

</details>

<details><summary>if Keldon Johnson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | 99% | 35.9<br><sub>37,-,38,37,38</sub> | 25.3<br><sub>24,-,27,41,20</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 8.4<br><sub>8,-,10,6,9</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>3,-,6,8,5</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 2.8<br><sub>3,-,4,6,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.1 | 0.5 | 3.1 | 39.4 |
| Paul George (BOS) | 99% | 31.9<br><sub>23,37,-,33,29</sub> | 17.6<br><sub>10,19,-,28,8</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>4,8,-,4,3</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 3.2<br><sub>1,5,-,9,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>1,2,-,6,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.7 | 0.4 | 2.1 | 26.1 |
| Derrick White (BOS) | 88% | 31.4<br><sub>35,-,32,30,31</sub> | 11.8<br><sub>12,-,14,6,13</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 3.7<br><sub>3,-,3,7,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>8,-,5,5,0</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.8<br><sub>0,-,2,2,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.8 | 1.3 | 19.4 |
| Payton Pritchard (BOS) | 99% | 30.7<br><sub>30,34,28,28,35</sub> | 13.2<br><sub>15,9,5,14,10</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>1,6,1,4,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.9<br><sub>2,8,4,2,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>3,0,1,4,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.1 | 1.1 | 20.6 |
| Neemias Queta (BOS) | 99% | 28.1<br><sub>27,30,30,25,33</sub> | 11.6<br><sub>17,15,6,21,11</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 9.2<br><sub>10,7,10,5,22</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>3,1,4,2,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.2<br><sub>0,1,0,0,0</sub> | 0.5<br><sub>o 21% · u 79%</sub> | 0.7 | 1.1 | 1.4 | 22.8 |
| Sam Hauser (BOS) | 99% | 22.6<br><sub>17,31,22,22,25</sub> | 7.3<br><sub>9,14,3,4,8</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>2,6,1,3,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.1<br><sub>2,2,2,1,0</sub> |  | 1.4<br><sub>3,4,1,1,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.4 | 0.2 | 0.3 | 11.5 |
| Baylor Scheierman (BOS) | 99% | 15.9<br><sub>13,18,15,19,12</sub> | 4.5<br><sub>0,4,3,8,3</sub> |  | 3.0<br><sub>1,3,4,4,3</sub> |  | 1.0<br><sub>1,1,1,1,0</sub> |  | 0.6<br><sub>0,0,1,2,1</sub> |  | 0.6 | 0.1 | 0.4 | 8.5 |
| Luka Garza (BOS) | 99% | 14.6<br><sub>5,17,17,18,15</sub> | 6.6<br><sub>0,5,10,7,4</sub> |  | 3.3<br><sub>1,5,5,4,2</sub> |  | 1.1<br><sub>1,1,0,0,0</sub> |  | 0.7<br><sub>0,0,0,1,0</sub> |  | 0.3 | 0.3 | 0.5 | 11.0 |
| Hugo Gonzalez (BOS) | 98% | 13.5<br><sub>16,17,22,9,16</sub> | 3.9<br><sub>2,5,6,0,9</sub> |  | 2.8<br><sub>6,4,2,5,3</sub> |  | 0.6<br><sub>0,1,0,0,1</sub> |  | 0.4<br><sub>0,1,2,0,1</sub> |  | 0.5 | 0.3 | 0.4 | 7.2 |
| Mike Conley (BOS) | 47% | 9.2<br><sub>-,18,16,-,-</sub> | 3.1<br><sub>-,19,6,-,-</sub> |  | 1.1<br><sub>-,4,2,-,-</sub> |  | 1.1<br><sub>-,2,4,-,-</sub> |  | 0.3<br><sub>-,4,2,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 5.3 |
| Jordan Walsh (BOS) | 76% | 8.9<br><sub>4,8,9,5,-</sub> | 2.4<br><sub>0,1,2,0,-</sub> |  | 1.8<br><sub>0,4,0,2,-</sub> |  | 0.4<br><sub>0,0,0,1,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.2 | 0.2 | 4.6 |
| Ron Harper Jr. (BOS) | 72% | 7.7<br><sub>-,13,6,8,6</sub> | 3.0<br><sub>-,3,5,2,0</sub> |  | 1.0<br><sub>-,0,1,0,1</sub> |  | 0.4<br><sub>-,1,0,0,0</sub> |  | 0.3<br><sub>-,1,1,0,0</sub> |  | 0.3 | 0.1 | 0.2 | 4.4 |
| Chris Cenac Jr. (BOS) | 64% | 7.1<br><sub>17,12,5,6,-</sub> | 2.6<br><sub>6,2,0,0,-</sub> |  | 1.6<br><sub>6,3,2,2,-</sub> |  | 0.3<br><sub>0,0,0,1,-</sub> |  | 0.1<br><sub>1,0,0,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.6 |
| Victor Wembanyama (SAS) | 99% | 30.7<br><sub>33,32,-,35,35</sub> | 24.9<br><sub>32,50,-,44,25</sub> | 27.5 · –<br><sub>o 46% · u 54%</sub> | 12.1<br><sub>11,19,-,16,16</sub> | 11.5<br><sub>o 54% · u 46%</sub> | 3.0<br><sub>3,1,-,3,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>2,5,-,3,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0 | 2.6 | 2.5 | 40.1 |
| Stephon Castle (SAS) | 99% | 29.8<br><sub>33,29,37,34,36</sub> | 15.8<br><sub>21,19,28,20,26</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>6,3,8,6,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 6.4<br><sub>12,6,11,9,9</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.7<br><sub>2,5,4,2,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.8 | 0.3 | 2.6 | 27.1 |
| Devin Vassell (SAS) | 99% | 29.4<br><sub>32,26,34,38,35</sub> | 10.8<br><sub>15,10,16,18,5</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>4,3,6,3,5</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>4,2,2,1,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>1,2,4,3,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.4 | 0.9 | 17.0 |
| Dylan Harper (SAS) | 99% | 28.1<br><sub>-,-,-,-,24</sub> | 14.7<br><sub>-,-,-,-,14</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>-,-,-,-,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>-,-,-,-,3</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.1<br><sub>-,-,-,-,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.8 | 0.2 | 1.7 | 23.3 |
| De'Aaron Fox (SAS) | 99% | 27.5<br><sub>32,26,-,-,30</sub> | 11.9<br><sub>10,5,-,-,12</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>2,2,-,-,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>5,10,-,-,2</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.1<br><sub>0,0,-,-,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.9 | 0.3 | 2.0 | 20.4 |
| Julian Champagnie (SAS) | 99% | 25.2<br><sub>29,25,30,37,31</sub> | 10.1<br><sub>20,9,22,11,7</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>4,3,7,4,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>1,3,3,1,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>4,3,6,1,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.6 | 0.4 | 0.7 | 15.8 |
| Keldon Johnson (SAS) | 100% | 21.0<br><sub>27,23,26,33,19</sub> | 8.1<br><sub>10,10,12,3,3</sub> | 7.5 · – | 4.7<br><sub>5,4,4,12,4</sub> | 4.5 | 1.7<br><sub>3,4,5,2,0</sub> |  | 0.7<br><sub>0,2,0,0,1</sub> |  | 0.5 | 0.1 | 0.9 | 14.5 |
| Luke Kornet (SAS) | 99% | 13.3<br><sub>15,10,29,13,13</sub> | 3.7<br><sub>4,0,18,4,4</sub> |  | 3.5<br><sub>0,3,11,5,2</sub> |  | 1.1<br><sub>3,0,3,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.5 | 0.3 | 8.3 |
| Carter Bryant (SAS) | 97% | 10.3<br><sub>13,20,12,14,14</sub> | 4.0<br><sub>3,8,0,2,3</sub> |  | 1.9<br><sub>1,3,3,6,3</sub> |  | 0.6<br><sub>0,0,2,1,0</sub> |  | 0.5<br><sub>1,2,0,0,1</sub> |  | 0.2 | 0.2 | 0.4 | 6.5 |
| Harrison Barnes (SAS) | 96% | 9.9<br><sub>16,21,26,15,3</sub> | 3.8<br><sub>9,3,9,5,0</sub> |  | 1.2<br><sub>2,5,2,0,0</sub> |  | 0.6<br><sub>1,2,2,1,0</sub> |  | 0.4<br><sub>1,0,1,1,0</sub> |  | 0.2 | 0.1 | 0.3 | 5.6 |
| Jordan McLaughlin (SAS) | 67% | 8.4<br><sub>11,18,14,15,-</sub> | 2.6<br><sub>0,0,6,4,-</sub> |  | 1.1<br><sub>1,3,2,2,-</sub> |  | 1.2<br><sub>5,2,0,0,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.9 |
| Tarris Reed Jr. (SAS) | 52% | 6.3<br><sub>-,6,15,-,-</sub> | 2.3<br><sub>-,0,7,-,-</sub> |  | 2.3<br><sub>-,4,7,-,-</sub> |  | 0.3<br><sub>-,0,1,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 4.9 |
| Maliq Brown (SAS) | 88% | 6.2<br><sub>-,-,1,-,-</sub> | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 1.2<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.1 | 0.3 | 0.3 | 1.8 |
| Ja'Kobi Gillespie (SAS) | 67% | 6.0<br><sub>-,-,15,7,-</sub> | 2.2<br><sub>-,-,3,0,-</sub> |  | 0.8<br><sub>-,-,2,1,-</sub> |  | 0.7<br><sub>-,-,4,0,-</sub> |  | 0.2<br><sub>-,-,1,0,-</sub> |  | 0.1 | 0.1 | 0.2 | 3.7 |
| David Jones Garcia (SAS) | 52% | 5.6<br><sub>-,4,2,-,-</sub> | 2.2<br><sub>-,0,2,-,-</sub> |  | 1.0<br><sub>-,1,0,-,-</sub> |  | 0.8<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.1 |

</details>


### PHX @ UTA
Out: Jaren Jackson Jr. (UTA), Lauri Markkanen (UTA), Mark Williams (PHX)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 119.3–114.2 | PHX 64% | 1.56 / 2.79 | UTA +5.5 | 233.5 | UTA +4.5 covers 48%; o221.5 74% |
| Expected (weighted by chance each plays) | 119.3–114.0 | PHX 65% | 1.53 / 2.87 | UTA +5.5 | 233.5 | UTA +4.5 covers 47%; o221.5 74% |
| if Mo Bamba plays | 119.4–114.1 | PHX 64% | 1.55 / 2.81 | UTA +5.5 | 233.5 | UTA +4.5 covers 47%; o221.5 74% |
| if Svi Mykhailiuk plays | 119.4–114.3 | PHX 64% | 1.56 / 2.79 | UTA +5.5 | 233.5 | UTA +4.5 covers 48%; o221.5 74% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Mo Bamba (UTA) | Questionable | 55% | 22.5 | 7.9 | 7.8 | 1.2 | 0.5 | 0.5 | 1.5 | 1.1 | 16.9 | full tables below |
| Svi Mykhailiuk (UTA) | Questionable | 55% | 25.6 | 10.9 | 3.2 | 2.1 | 1.9 | 0.6 | 0.1 | 1.3 | 16.2 | full tables below |

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 36.1<br><sub>33,38,42,36,38</sub> | 27.6<br><sub>29,23,22,25,31</sub> | 27.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>2,2,5,0,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 6.2<br><sub>6,3,8,5,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>2,1,2,2,5</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.0 | 0.3 | 2.7 | 37.3 |
| Dillon Brooks | 99% | 29.6<br><sub>31,25,34,31,28</sub> | 16.6<br><sub>29,18,16,12,12</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>3,3,5,6,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>5,3,7,4,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>5,2,2,0,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.2 | 1.2 | 23.1 |
| Miles Bridges | 99% | 28.7<br><sub>29,25,35,25,30</sub> | 14.1<br><sub>13,18,14,2,13</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 6.6<br><sub>6,9,11,8,5</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>5,4,5,4,0</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>1,1,2,0,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.5 | 0.9 | 23.7 |
| Jalen Green | 99% | 27.6<br><sub>30,25,37,35,19</sub> | 16.0<br><sub>18,14,25,16,5</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>7,4,3,4,1</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>7,3,0,5,0</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>4,1,3,0,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.3 | 1.9 | 22.7 |
| Oso Ighodaro | 99% | 25.7<br><sub>21,27,30,20,33</sub> | 7.0<br><sub>7,3,7,13,5</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>4,7,4,2,5</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>2,3,1,2,7</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.2 | 16.3 |
| Collin Gillespie | 99% | 25.5<br><sub>17,27,30,22,30</sub> | 10.6<br><sub>9,16,18,5,14</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>3,4,3,4,9</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>1,5,3,2,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>2,3,3,0,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.1 | 0.2 | 1.1 | 17.8 |
| Jordan Goodwin | 98% | 20.4<br><sub>17,28,18,17,25</sub> | 8.0<br><sub>2,5,6,11,8</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>5,9,2,5,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>3,4,2,0,5</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2<br><sub>0,1,2,2,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.2 | 0.7 | 14.8 |
| Khaman Maluach | 99% | 16.4<br><sub>21,18,16,25,15</sub> | 6.4<br><sub>10,9,8,12,6</sub> |  | 5.0<br><sub>2,6,6,6,4</sub> |  | 0.6<br><sub>0,1,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.9 | 0.9 | 12.1 |
| Luke Kennard | 99% | 15.1<br><sub>17,15,14,19,11</sub> | 6.1<br><sub>3,5,4,8,6</sub> |  | 1.7<br><sub>3,0,1,1,2</sub> |  | 1.5<br><sub>1,0,2,2,1</sub> |  | 0.8<br><sub>1,1,0,1,2</sub> |  | 0.5 | 0.1 | 0.5 | 9.2 |
| Ryan Dunn | 98% | 13.4<br><sub>13,9,9,10,12</sub> | 3.9<br><sub>6,0,3,0,9</sub> |  | 3.3<br><sub>5,5,2,2,5</sub> |  | 0.9<br><sub>2,0,0,1,2</sub> |  | 0.4<br><sub>0,0,1,0,2</sub> |  | 0.5 | 0.3 | 0.4 | 8.2 |
| Rasheer Fleming | 35% | 7.2<br><sub>4,-,-,-,-</sub> | 2.7<br><sub>0,-,-,-,-</sub> |  | 1.3<br><sub>1,-,-,-,-</sub> |  | 0.3<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.3 |
| Pat Spencer | 48% | 6.7<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.6 |
| Jamaree Bouyea | 36% | 6.5<br><sub>4,-,-,-,-</sub> | 2.7<br><sub>0,-,-,-,-</sub> |  | 0.9<br><sub>1,-,-,-,-</sub> |  | 1.1<br><sub>1,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.8 |
| Drew Timme | 3% | 6.3 | 2.7 |  | 1.1 |  | 0.6 |  | 0.2 |  | 0.3 | 0.1 | 0.3 | 4.5 |
| Koa Peat | 52% | 6.2<br><sub>4,3,-,-,-</sub> | 3.5<br><sub>2,0,-,-,-</sub> |  | 1.4<br><sub>0,0,-,-,-</sub> |  | 0.3<br><sub>0,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 5.2 |
| Duop Reath | 38% | 6.1<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.3 |

</details>

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 36.0<br><sub>39,36,26,33,38</sub> | 23.7<br><sub>30,14,15,14,25</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>1,3,5,4,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 7.0<br><sub>10,6,7,2,4</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>5,0,2,2,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.2 | 3.7 | 35.2 |
| Darryn Peterson | 99% | 33.3<br><sub>19,32,25,29,34</sub> | 19.0<br><sub>11,20,6,13,20</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>1,10,3,6,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 4.7<br><sub>3,8,5,5,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>1,0,0,0,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.6 | 2.5 | 28.9 |
| Ace Bailey | 99% | 33.1<br><sub>27,24,33,33,24</sub> | 16.1<br><sub>19,7,16,18,8</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 6.0<br><sub>8,7,5,5,3</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>3,1,2,1,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>2,0,3,1,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.9 | 2.0 | 24.4 |
| Josh Green | 98% | 24.6<br><sub>28,29,23,19,24</sub> | 5.8<br><sub>11,8,0,8,0</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>2,4,1,2,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.3<br><sub>2,0,0,1,1</sub> |  | 0.8<br><sub>2,2,0,2,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.9 | 0.2 | 0.8 | 9.8 |
| Jaxson Hayes | 88% | 24.2<br><sub>25,28,12,-,22</sub> | 10.2<br><sub>6,18,8,-,12</sub> |  | 6.4<br><sub>7,14,3,-,5</sub> |  | 1.3<br><sub>2,0,1,-,1</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.8 | 1.0 | 1.2 | 17.9 |
| Jusuf Nurkic | 80% | 22.8<br><sub>-,-,-,-,18</sub> | 10.1<br><sub>-,-,-,-,5</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 9.2<br><sub>-,-,-,-,6</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 4.1<br><sub>-,-,-,-,11</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 0.6<br><sub>-,-,-,-,1</sub> |  | 1.1 | 0.6 | 2.2 | 23.3 |
| Brice Sensabaugh | 99% | 22.1<br><sub>14,26,17,17,20</sub> | 13.1<br><sub>8,18,10,6,12</sub> |  | 3.8<br><sub>3,3,3,4,4</sub> |  | 2.0<br><sub>2,1,2,1,3</sub> |  | 1.9<br><sub>0,5,2,0,2</sub> |  | 0.6 | 0.2 | 1.8 | 19.0 |
| Isaiah Collier | 58% | 18.6<br><sub>10,-,13,18,-</sub> | 9.0<br><sub>0,-,10,4,-</sub> |  | 2.7<br><sub>1,-,2,2,-</sub> |  | 4.6<br><sub>2,-,7,1,-</sub> |  | 0.4<br><sub>0,-,1,0,-</sub> |  | 0.8 | 0.2 | 1.6 | 16.3 |
| Kyle Filipowski | 67% | 18.1<br><sub>6,-,9,24,21</sub> | 9.3<br><sub>0,-,2,21,6</sub> |  | 6.0<br><sub>3,-,4,12,6</sub> |  | 2.2<br><sub>0,-,3,4,5</sub> |  | 0.7<br><sub>0,-,0,1,0</sub> |  | 0.7 | 0.4 | 1.4 | 17.6 |
| Josh Okogie | 98% | 18.1<br><sub>15,17,14,9,12</sub> | 5.1<br><sub>3,3,1,0,1</sub> |  | 2.7<br><sub>0,2,4,0,0</sub> |  | 1.0<br><sub>0,2,0,0,0</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.3 | 0.7 | 8.8 |
| Tony Bradley | 52% | 13.3<br><sub>-,-,13,-,-</sub> | 3.9<br><sub>-,-,1,-,-</sub> |  | 4.2<br><sub>-,-,5,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.4 | 0.7 | 8.7 |

</details>

<details><summary>if Mo Bamba plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker (PHX) | 99% | 36.0<br><sub>33,38,42,36,38</sub> | 27.6<br><sub>29,23,22,25,31</sub> | 27.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>2,2,5,0,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 6.2<br><sub>6,3,8,5,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>2,1,2,2,5</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.0 | 0.3 | 2.7 | 37.3 |
| Dillon Brooks (PHX) | 99% | 29.6<br><sub>31,25,34,31,28</sub> | 16.6<br><sub>29,18,16,12,12</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>3,3,5,6,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>5,3,7,4,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>5,2,2,0,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.2 | 1.2 | 23.0 |
| Miles Bridges (PHX) | 99% | 28.6<br><sub>29,25,35,25,30</sub> | 14.1<br><sub>13,18,14,2,13</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 6.6<br><sub>6,9,11,8,5</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>5,4,5,4,0</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>1,1,2,0,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.5 | 0.9 | 23.7 |
| Jalen Green (PHX) | 99% | 27.7<br><sub>30,25,37,35,19</sub> | 16.0<br><sub>18,14,25,16,5</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>7,4,3,4,1</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>7,3,0,5,0</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>4,1,3,0,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.3 | 1.9 | 22.8 |
| Oso Ighodaro (PHX) | 99% | 25.8<br><sub>21,27,30,20,33</sub> | 7.0<br><sub>7,3,7,13,5</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>4,7,4,2,5</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>2,3,1,2,7</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.2 | 16.3 |
| Collin Gillespie (PHX) | 99% | 25.5<br><sub>17,27,30,22,30</sub> | 10.5<br><sub>9,16,18,5,14</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>3,4,3,4,9</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>1,5,3,2,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>2,3,3,0,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.1 | 0.2 | 1.1 | 17.7 |
| Jordan Goodwin (PHX) | 98% | 20.4<br><sub>17,28,18,17,25</sub> | 7.9<br><sub>2,5,6,11,8</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>5,9,2,5,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>3,4,2,0,5</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2<br><sub>0,1,2,2,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.2 | 0.7 | 14.7 |
| Khaman Maluach (PHX) | 99% | 16.5<br><sub>21,18,16,25,15</sub> | 6.4<br><sub>10,9,8,12,6</sub> |  | 5.0<br><sub>2,6,6,6,4</sub> |  | 0.6<br><sub>0,1,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.9 | 0.9 | 12.0 |
| Luke Kennard (PHX) | 99% | 15.2<br><sub>17,15,14,19,11</sub> | 6.1<br><sub>3,5,4,8,6</sub> |  | 1.7<br><sub>3,0,1,1,2</sub> |  | 1.5<br><sub>1,0,2,2,1</sub> |  | 0.8<br><sub>1,1,0,1,2</sub> |  | 0.5 | 0.1 | 0.5 | 9.3 |
| Ryan Dunn (PHX) | 98% | 13.5<br><sub>13,9,9,10,12</sub> | 4.0<br><sub>6,0,3,0,9</sub> |  | 3.3<br><sub>5,5,2,2,5</sub> |  | 0.9<br><sub>2,0,0,1,2</sub> |  | 0.4<br><sub>0,0,1,0,2</sub> |  | 0.5 | 0.3 | 0.4 | 8.2 |
| Rasheer Fleming (PHX) | 35% | 7.1<br><sub>4,-,-,-,-</sub> | 2.7<br><sub>0,-,-,-,-</sub> |  | 1.3<br><sub>1,-,-,-,-</sub> |  | 0.3<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.3 |
| Pat Spencer (PHX) | 48% | 6.6<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.6 |
| Jamaree Bouyea (PHX) | 36% | 6.5<br><sub>4,-,-,-,-</sub> | 2.7<br><sub>0,-,-,-,-</sub> |  | 0.9<br><sub>1,-,-,-,-</sub> |  | 1.1<br><sub>1,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.8 |
| Koa Peat (PHX) | 52% | 6.2<br><sub>4,3,-,-,-</sub> | 3.5<br><sub>2,0,-,-,-</sub> |  | 1.4<br><sub>0,0,-,-,-</sub> |  | 0.3<br><sub>0,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 5.2 |
| Drew Timme (PHX) | 3% | 6.2 | 2.6 |  | 1.2 |  | 0.7 |  | 0.2 |  | 0.3 | 0.1 | 0.3 | 4.4 |
| Duop Reath (PHX) | 38% | 6.1<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.3 |
| Keyonte George (UTA) | 99% | 35.5<br><sub>39,36,26,33,38</sub> | 23.5<br><sub>30,14,15,14,25</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>1,3,5,4,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 7.1<br><sub>10,6,7,2,4</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>5,0,2,2,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.2 | 3.6 | 35.0 |
| Darryn Peterson (UTA) | 99% | 32.2<br><sub>19,32,25,29,34</sub> | 17.8<br><sub>11,20,6,13,20</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>1,10,3,6,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 4.5<br><sub>3,8,5,5,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>1,0,0,0,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.6 | 2.4 | 27.4 |
| Ace Bailey (UTA) | 99% | 31.8<br><sub>27,24,33,33,24</sub> | 15.4<br><sub>19,7,16,18,8</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>8,7,5,5,3</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>3,1,2,1,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.1<br><sub>2,0,3,1,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.9 | 2.0 | 23.2 |
| Mo Bamba (UTA) | 100% | 22.5<br><sub>23,20,23,29,-</sub> | 7.9<br><sub>6,2,6,6,-</sub> |  | 7.8<br><sub>16,2,10,7,-</sub> |  | 1.2<br><sub>0,0,1,2,-</sub> |  | 0.5<br><sub>0,0,0,0,-</sub> |  | 0.5 | 1.5 | 1.1 | 16.9 |
| Josh Green (UTA) | 98% | 22.2<br><sub>28,29,23,19,24</sub> | 5.0<br><sub>11,8,0,8,0</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>2,4,1,2,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.2<br><sub>2,0,0,1,1</sub> |  | 0.7<br><sub>2,2,0,2,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.8 | 0.2 | 0.8 | 8.6 |
| Jaxson Hayes (UTA) | 88% | 21.9<br><sub>25,28,12,-,22</sub> | 9.1<br><sub>6,18,8,-,12</sub> |  | 5.7<br><sub>7,14,3,-,5</sub> |  | 1.2<br><sub>2,0,1,-,1</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.7 | 0.9 | 1.1 | 16.0 |
| Jusuf Nurkic (UTA) | 80% | 21.4<br><sub>-,-,-,-,18</sub> | 9.4<br><sub>-,-,-,-,5</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 8.5<br><sub>-,-,-,-,6</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>-,-,-,-,11</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 0.5<br><sub>-,-,-,-,1</sub> |  | 1.0 | 0.6 | 2.1 | 21.9 |
| Brice Sensabaugh (UTA) | 99% | 20.3<br><sub>14,26,17,17,20</sub> | 12.3<br><sub>8,18,10,6,12</sub> |  | 3.5<br><sub>3,3,3,4,4</sub> |  | 1.9<br><sub>2,1,2,1,3</sub> |  | 1.7<br><sub>0,5,2,0,2</sub> |  | 0.6 | 0.2 | 1.7 | 17.7 |
| Isaiah Collier (UTA) | 58% | 16.4<br><sub>10,-,13,18,-</sub> | 8.0<br><sub>0,-,10,4,-</sub> |  | 2.4<br><sub>1,-,2,2,-</sub> |  | 4.2<br><sub>2,-,7,1,-</sub> |  | 0.4<br><sub>0,-,1,0,-</sub> |  | 0.7 | 0.2 | 1.4 | 14.6 |
| Kyle Filipowski (UTA) | 67% | 16.3<br><sub>6,-,9,24,21</sub> | 8.7<br><sub>0,-,2,21,6</sub> |  | 5.4<br><sub>3,-,4,12,6</sub> |  | 2.1<br><sub>0,-,3,4,5</sub> |  | 0.6<br><sub>0,-,0,1,0</sub> |  | 0.7 | 0.3 | 1.2 | 16.2 |
| Josh Okogie (UTA) | 98% | 15.5<br><sub>15,17,14,9,12</sub> | 4.1<br><sub>3,3,1,0,1</sub> |  | 2.3<br><sub>0,2,4,0,0</sub> |  | 0.9<br><sub>0,2,0,0,0</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 7.2 |
| Tony Bradley (UTA) | 52% | 9.5<br><sub>-,-,13,-,-</sub> | 2.8<br><sub>-,-,1,-,-</sub> |  | 3.0<br><sub>-,-,5,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 6.3 |

</details>

<details><summary>if Svi Mykhailiuk plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker (PHX) | 99% | 36.0<br><sub>33,38,42,36,38</sub> | 27.5<br><sub>29,23,22,25,31</sub> | 27.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>2,2,5,0,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 6.2<br><sub>6,3,8,5,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>2,1,2,2,5</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.0 | 0.3 | 2.7 | 37.2 |
| Dillon Brooks (PHX) | 99% | 29.6<br><sub>31,25,34,31,28</sub> | 16.7<br><sub>29,18,16,12,12</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>3,3,5,6,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>5,3,7,4,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>5,2,2,0,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.2 | 1.2 | 23.1 |
| Miles Bridges (PHX) | 99% | 28.7<br><sub>29,25,35,25,30</sub> | 14.1<br><sub>13,18,14,2,13</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 6.6<br><sub>6,9,11,8,5</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>5,4,5,4,0</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>1,1,2,0,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.5 | 0.9 | 23.7 |
| Jalen Green (PHX) | 99% | 27.7<br><sub>30,25,37,35,19</sub> | 16.0<br><sub>18,14,25,16,5</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>7,4,3,4,1</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>7,3,0,5,0</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>4,1,3,0,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.3 | 1.9 | 22.7 |
| Oso Ighodaro (PHX) | 99% | 25.7<br><sub>21,27,30,20,33</sub> | 7.0<br><sub>7,3,7,13,5</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>4,7,4,2,5</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>2,3,1,2,7</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.2 | 16.3 |
| Collin Gillespie (PHX) | 99% | 25.4<br><sub>17,27,30,22,30</sub> | 10.6<br><sub>9,16,18,5,14</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>3,4,3,4,9</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>1,5,3,2,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>2,3,3,0,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.1 | 0.2 | 1.1 | 17.8 |
| Jordan Goodwin (PHX) | 98% | 20.4<br><sub>17,28,18,17,25</sub> | 8.0<br><sub>2,5,6,11,8</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>5,9,2,5,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>3,4,2,0,5</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2<br><sub>0,1,2,2,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.2 | 0.7 | 14.8 |
| Khaman Maluach (PHX) | 99% | 16.5<br><sub>21,18,16,25,15</sub> | 6.4<br><sub>10,9,8,12,6</sub> |  | 5.1<br><sub>2,6,6,6,4</sub> |  | 0.6<br><sub>0,1,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.9 | 0.9 | 12.1 |
| Luke Kennard (PHX) | 99% | 15.1<br><sub>17,15,14,19,11</sub> | 6.1<br><sub>3,5,4,8,6</sub> |  | 1.7<br><sub>3,0,1,1,2</sub> |  | 1.5<br><sub>1,0,2,2,1</sub> |  | 0.8<br><sub>1,1,0,1,2</sub> |  | 0.5 | 0.1 | 0.5 | 9.2 |
| Ryan Dunn (PHX) | 98% | 13.5<br><sub>13,9,9,10,12</sub> | 4.0<br><sub>6,0,3,0,9</sub> |  | 3.3<br><sub>5,5,2,2,5</sub> |  | 0.9<br><sub>2,0,0,1,2</sub> |  | 0.4<br><sub>0,0,1,0,2</sub> |  | 0.5 | 0.3 | 0.4 | 8.2 |
| Rasheer Fleming (PHX) | 35% | 7.1<br><sub>4,-,-,-,-</sub> | 2.7<br><sub>0,-,-,-,-</sub> |  | 1.3<br><sub>1,-,-,-,-</sub> |  | 0.3<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.2 |
| Pat Spencer (PHX) | 48% | 6.6<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.6 |
| Jamaree Bouyea (PHX) | 36% | 6.4<br><sub>4,-,-,-,-</sub> | 2.6<br><sub>0,-,-,-,-</sub> |  | 0.9<br><sub>1,-,-,-,-</sub> |  | 1.1<br><sub>1,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.6 |
| Drew Timme (PHX) | 3% | 6.3 | 2.6 |  | 1.2 |  | 0.7 |  | 0.1 |  | 0.2 | 0.1 | 0.3 | 4.4 |
| Koa Peat (PHX) | 52% | 6.2<br><sub>4,3,-,-,-</sub> | 3.5<br><sub>2,0,-,-,-</sub> |  | 1.4<br><sub>0,0,-,-,-</sub> |  | 0.3<br><sub>0,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 5.2 |
| Duop Reath (PHX) | 38% | 6.0<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.2 |
| Keyonte George (UTA) | 99% | 35.3<br><sub>39,36,26,33,38</sub> | 22.8<br><sub>30,14,15,14,25</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>1,3,5,4,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 6.9<br><sub>10,6,7,2,4</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>5,0,2,2,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.2 | 3.5 | 34.1 |
| Darryn Peterson (UTA) | 99% | 32.0<br><sub>19,32,25,29,34</sub> | 17.5<br><sub>11,20,6,13,20</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>1,10,3,6,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>3,8,5,5,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>1,0,0,0,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.6 | 2.4 | 26.9 |
| Ace Bailey (UTA) | 99% | 31.4<br><sub>27,24,33,33,24</sub> | 15.0<br><sub>19,7,16,18,8</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 5.6<br><sub>8,7,5,5,3</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>3,1,2,1,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>2,0,3,1,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.9 | 1.9 | 22.6 |
| Svi Mykhailiuk (UTA) | 100% | 25.6<br><sub>34,28,32,25,28</sub> | 10.9<br><sub>15,11,39,4,18</sub> | 8.5 · – | 3.2<br><sub>3,7,5,3,2</sub> |  | 2.1<br><sub>5,2,3,2,0</sub> |  | 1.9<br><sub>4,3,10,0,4</sub> | 1.5 | 0.6 | 0.1 | 1.3 | 16.2 |
| Josh Green (UTA) | 98% | 22.0<br><sub>28,29,23,19,24</sub> | 4.9<br><sub>11,8,0,8,0</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>2,4,1,2,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>2,0,0,1,1</sub> |  | 0.7<br><sub>2,2,0,2,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.8 | 0.2 | 0.7 | 8.4 |
| Jaxson Hayes (UTA) | 88% | 22.0<br><sub>25,28,12,-,22</sub> | 9.2<br><sub>6,18,8,-,12</sub> |  | 5.8<br><sub>7,14,3,-,5</sub> |  | 1.2<br><sub>2,0,1,-,1</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.7 | 0.9 | 1.1 | 16.2 |
| Jusuf Nurkic (UTA) | 80% | 21.0<br><sub>-,-,-,-,18</sub> | 9.1<br><sub>-,-,-,-,5</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 8.4<br><sub>-,-,-,-,6</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>-,-,-,-,11</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 0.5<br><sub>-,-,-,-,1</sub> |  | 1.0 | 0.6 | 2.0 | 21.3 |
| Brice Sensabaugh (UTA) | 99% | 20.1<br><sub>14,26,17,17,20</sub> | 12.0<br><sub>8,18,10,6,12</sub> |  | 3.4<br><sub>3,3,3,4,4</sub> |  | 1.8<br><sub>2,1,2,1,3</sub> |  | 1.7<br><sub>0,5,2,0,2</sub> |  | 0.6 | 0.2 | 1.6 | 17.2 |
| Kyle Filipowski (UTA) | 67% | 16.2<br><sub>6,-,9,24,21</sub> | 8.5<br><sub>0,-,2,21,6</sub> |  | 5.4<br><sub>3,-,4,12,6</sub> |  | 2.0<br><sub>0,-,3,4,5</sub> |  | 0.6<br><sub>0,-,0,1,0</sub> |  | 0.7 | 0.3 | 1.2 | 15.9 |
| Josh Okogie (UTA) | 98% | 15.3<br><sub>15,17,14,9,12</sub> | 4.0<br><sub>3,3,1,0,1</sub> |  | 2.3<br><sub>0,2,4,0,0</sub> |  | 0.9<br><sub>0,2,0,0,0</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 7.2 |
| Isaiah Collier (UTA) | 58% | 15.0<br><sub>10,-,13,18,-</sub> | 7.2<br><sub>0,-,10,4,-</sub> |  | 2.2<br><sub>1,-,2,2,-</sub> |  | 3.8<br><sub>2,-,7,1,-</sub> |  | 0.3<br><sub>0,-,1,0,-</sub> |  | 0.7 | 0.2 | 1.4 | 13.2 |
| Tony Bradley (UTA) | 52% | 10.0<br><sub>-,-,13,-,-</sub> | 3.0<br><sub>-,-,1,-,-</sub> |  | 3.2<br><sub>-,-,5,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 6.5 |

</details>


### MIA @ CLE
Out: Evan Mobley (CLE), Nae'Qwan Tomlin (CLE)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 121.0–122.0 | MIA 47% | 2.11 / 1.90 | CLE -1.5 | 242.5 | CLE +1.5 covers 56%; o240.5 56% |
| Expected (weighted by chance each plays) | 120.4–121.8 | MIA 46% | 2.18 / 1.84 | CLE -1.5 | 242.5 | CLE +1.5 covers 57%; o240.5 54% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zack Austin (CLE) | Questionable | 55% | 8.6 | 3.6 | 1.5 | 0.8 | 0.2 | 0.2 | 0.2 | 0.4 | 5.9 | small |
| Norchad Omier (CLE) | Questionable | 55% | 8.2 | 2.5 | 2.6 | 0.8 | 0.1 | 0.3 | 0.2 | 0.2 | 6.0 | small |

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Davion Mitchell | 99% | 36.0<br><sub>33,36,34,40,36</sub> | 15.1<br><sub>16,24,14,20,12</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>3,2,4,4,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 8.3<br><sub>10,6,3,10,9</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>1,6,1,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.2 | 0.3 | 2.0 | 26.4 |
| Bam Adebayo | 99% | 35.0<br><sub>16,30,37,35,37</sub> | 19.3<br><sub>4,26,24,17,25</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 9.4<br><sub>1,4,15,11,7</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>2,2,12,3,0</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>0,3,0,1,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.5 | 0.7 | 1.5 | 32.4 |
| Giannis Antetokounmpo | 99% | 34.7<br><sub>29,32,-,36,32</sub> | 30.0<br><sub>20,27,-,32,22</sub> | 29.5 · –<br><sub>o 50% · u 50%</sub> | 12.6<br><sub>13,14,-,14,23</sub> | 12.5<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>6,9,-,4,3</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 0.5<br><sub>0,0,-,0,0</sub> | 0.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.9 | 3.1 | 48.4 |
| Pelle Larsson | 88% | 27.5<br><sub>-,15,30,28,30</sub> | 11.0<br><sub>-,4,21,8,11</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>-,2,3,4,1</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 3.2<br><sub>-,2,5,1,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.1<br><sub>-,1,3,1,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.2 | 1.6 | 17.5 |
| Andrew Wiggins | 99% | 24.9<br><sub>34,26,22,24,24</sub> | 9.9<br><sub>17,11,5,8,7</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>5,2,2,2,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>1,2,1,2,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.3<br><sub>3,1,1,0,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.7 | 0.9 | 14.9 |
| Klay Thompson | 91% | 22.7<br><sub>22,23,23,31,21</sub> | 11.7<br><sub>17,13,9,7,6</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>0,1,6,0,2</sub> |  | 1.9<br><sub>2,1,4,1,7</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 2.3<br><sub>5,4,3,1,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.5 | 0.8 | 15.3 |
| Ryan Conwell | 96% | 20.4<br><sub>30,26,29,18,25</sub> | 7.8<br><sub>14,13,10,7,8</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>2,3,1,1,2</sub> |  | 1.4<br><sub>3,1,1,1,1</sub> |  | 1.2<br><sub>1,3,2,1,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.1 | 0.8 | 11.3 |
| Bobby Portis | 99% | 15.7<br><sub>23,17,21,15,15</sub> | 7.0<br><sub>16,9,10,5,9</sub> |  | 3.9<br><sub>6,3,8,5,2</sub> |  | 1.0<br><sub>0,0,1,1,0</sub> |  | 0.9<br><sub>2,1,1,1,1</sub> |  | 0.4 | 0.2 | 0.5 | 11.9 |
| Tim Hardaway Jr. | 52% | 10.9<br><sub>-,-,-,-,9</sub> | 4.4<br><sub>-,-,-,-,3</sub> |  | 1.2<br><sub>-,-,-,-,0</sub> |  | 0.6<br><sub>-,-,-,-,1</sub> |  | 0.6<br><sub>-,-,-,-,1</sub> |  | 0.3 | 0.1 | 0.3 | 6.2 |
| Myron Gardner | 80% | 9.5<br><sub>24,-,11,5,11</sub> | 3.1<br><sub>14,-,4,0,5</sub> |  | 2.2<br><sub>2,-,1,2,1</sub> |  | 0.8<br><sub>3,-,0,0,0</sub> |  | 0.3<br><sub>4,-,0,0,1</sub> |  | 0.3 | 0.2 | 0.4 | 6.2 |
| Nikola Jovic | 52% | 9.4<br><sub>-,14,19,-,-</sub> | 3.4<br><sub>-,4,15,-,-</sub> |  | 1.8<br><sub>-,1,8,-,-</sub> |  | 1.0<br><sub>-,4,3,-,-</sub> |  | 0.3<br><sub>-,1,3,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 6.2 |
| Simone Fontecchio | 67% | 8.2<br><sub>19,18,15,6,-</sub> | 3.7<br><sub>10,6,11,0,-</sub> |  | 1.5<br><sub>6,5,0,1,-</sub> |  | 0.6<br><sub>2,1,0,1,-</sub> |  | 0.4<br><sub>2,2,1,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 5.8 |
| Dru Smith | 30% | 6.9<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.3 | 4.3 |
| Keshad Johnson | 52% | 6.1<br><sub>3,-,-,-,-</sub> | 2.9<br><sub>0,-,-,-,-</sub> |  | 1.3<br><sub>2,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.6 |
| Nick Richards | 38% | 5.5<br><sub>3,1,-,-,-</sub> | 2.2<br><sub>0,0,-,-,-</sub> |  | 1.9<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 4.2 |

</details>

<details><summary>CLE players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| James Harden | 99% | 34.2<br><sub>34,36,40,37,36</sub> | 20.9<br><sub>9,14,51,21,28</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>4,6,6,6,1</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 6.7<br><sub>10,9,6,5,5</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 2.8<br><sub>2,3,7,3,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.5 | 3.2 | 32.4 |
| Donovan Mitchell | 99% | 33.3<br><sub>36,35,29,37,34</sub> | 26.7<br><sub>39,34,20,28,30</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>4,4,3,3,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>4,3,3,5,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.8<br><sub>2,2,2,1,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.4 | 2.8 | 36.3 |
| Jarrett Allen | 91% | 28.1<br><sub>30,30,31,29,32</sub> | 13.5<br><sub>13,19,6,16,10</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 8.7<br><sub>14,9,8,4,5</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>3,4,4,0,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.1<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 7% · u 93%</sub> | 0.8 | 1.0 | 1.3 | 23.9 |
| Peyton Watson | 88% | 26.6<br><sub>22,-,29,29,27</sub> | 12.2<br><sub>14,-,15,8,8</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>4,-,4,10,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>0,-,3,3,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.3<br><sub>2,-,3,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.8 | 1.3 | 1.6 | 19.0 |
| Sam Merrill | 98% | 22.0<br><sub>-,23,25,25,24</sub> | 9.4<br><sub>-,7,6,12,5</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>-,2,1,3,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>-,3,1,2,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>-,1,2,2,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.6 | 0.1 | 0.6 | 13.6 |
| Jaylon Tyson | 98% | 21.6<br><sub>-,-,-,12,29</sub> | 9.5<br><sub>-,-,-,0,6</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>-,-,-,2,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>-,-,-,0,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.3<br><sub>-,-,-,0,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.5 | 0.3 | 1.1 | 15.4 |
| Meleek Thomas | 98% | 19.8<br><sub>30,22,20,21,16</sub> | 10.0<br><sub>10,14,4,13,8</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>6,2,1,3,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.7<br><sub>3,2,4,2,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>1,4,0,1,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.2 | 0.9 | 14.2 |
| Tyrese Proctor | 98% | 18.4<br><sub>29,26,24,21,16</sub> | 8.3<br><sub>17,8,5,4,2</sub> |  | 2.6<br><sub>3,1,1,2,3</sub> |  | 2.3<br><sub>2,1,2,2,1</sub> |  | 1.2<br><sub>2,2,1,0,0</sub> |  | 0.6 | 0.1 | 0.9 | 13.2 |
| Thomas Bryant | 91% | 14.4<br><sub>18,12,16,8,16</sub> | 7.4<br><sub>9,5,9,0,5</sub> |  | 4.1<br><sub>5,4,6,2,8</sub> |  | 0.7<br><sub>4,0,0,0,1</sub> |  | 0.8<br><sub>0,1,2,0,1</sub> |  | 0.4 | 0.4 | 0.5 | 12.2 |
| Mario Hezonja | 99% | 14.0<br><sub>15,28,20,12,10</sub> | 6.2<br><sub>9,16,10,4,0</sub> |  | 4.0<br><sub>4,7,10,5,3</sub> |  | 1.3<br><sub>2,5,3,0,0</sub> |  | 0.6<br><sub>1,2,2,0,0</sub> |  | 0.4 | 0.1 | 0.7 | 11.4 |
| Craig Porter Jr. | 52% | 9.3<br><sub>14,12,-,-,-</sub> | 2.5<br><sub>2,2,-,-,-</sub> |  | 1.8<br><sub>1,3,-,-,-</sub> |  | 1.6<br><sub>3,1,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.4 | 0.3 | 0.5 | 6.0 |
| Khalifa Diop | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 6.0 |
| Riley Minix | 48% | 7.3<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 4.1 |

</details>


### ORL @ DET
Out: Cade Cunningham (DET), Jalen Duren (DET), Taurean Prince (DET), Paolo Banchero (ORL), Jonathan Isaac (ORL), Noah Penda (ORL)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 105.7–110.8 | ORL 36% | 2.77 / 1.56 | DET -5.5 | 216.5 | DET -4.5 covers 52%; o204.5 74% |
| Expected (weighted by chance each plays) | 106.2–111.1 | ORL 37% | 2.72 / 1.58 | DET -4.5 | 217.5 | DET -4.5 covers 51%; o204.5 75% |
| if Duncan Robinson plays | 104.9–111.4 | ORL 32% | 3.09 / 1.48 | DET -6.5 | 216.5 | DET -4.5 covers 56%; o204.5 74% |
| if Kevin Porter Jr. plays | 105.7–110.8 | ORL 36% | 2.77 / 1.56 | DET -5.5 | 216.5 | DET -4.5 covers 52%; o204.5 74% |
| if Anthony Black plays | 106.4–110.7 | ORL 38% | 2.62 / 1.62 | DET -4.5 | 216.5 | DET -4.5 covers 50%; o204.5 75% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Duncan Robinson (DET) | Doubtful | 20% | 26.8 | 14.0 | 2.1 | 2.2 | 2.5 | 0.8 | 0.2 | 1.0 | 18.3 | full tables below |
| Kevin Porter Jr. (ORL) | Day-To-Day | 70% | 23.1 | 9.8 | 3.7 | 4.4 | 0.7 | 1.4 | 0.3 | 2.3 | 17.8 | full tables below |
| Anthony Black (ORL) | Day-To-Day | 70% | 31.5 | 14.1 | 3.9 | 3.9 | 1.5 | 1.5 | 0.7 | 2.5 | 21.9 | full tables below |

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Franz Wagner | 99% | 36.4<br><sub>36,36,32,38,30</sub> | 25.3<br><sub>27,35,16,20,23</sub> | 23.5 · –<br><sub>o 49% · u 51%</sub> | 6.5<br><sub>8,5,8,9,4</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 6.5<br><sub>11,7,6,6,6</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>1,2,0,0,1</sub> | 1.5<br><sub>o 44% · u 55%</sub> | 1.2 | 0.4 | 3.0 | 38.3 |
| Desmond Bane | 99% | 36.1<br><sub>38,31,33,34,29</sub> | 18.5<br><sub>15,21,17,21,7</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>3,2,1,1,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>3,3,5,5,5</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.0<br><sub>5,7,3,4,1</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.2 | 0.4 | 2.2 | 26.0 |
| Wendell Carter Jr. | 99% | 32.9<br><sub>32,35,26,38,27</sub> | 12.1<br><sub>15,8,9,9,17</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 8.0<br><sub>8,8,6,13,7</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>3,2,3,2,4</sub> |  | 0.9<br><sub>2,0,1,1,2</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.8 | 1.7 | 22.1 |
| Jalen Suggs | 98% | 31.2<br><sub>31,30,22,33,28</sub> | 11.5<br><sub>18,8,9,4,11</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>8,6,4,3,8</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.9<br><sub>4,2,2,5,11</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>5,2,0,0,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.7 | 0.6 | 2.9 | 20.5 |
| Tristan da Silva | 91% | 30.2<br><sub>27,24,27,33,27</sub> | 12.7<br><sub>12,6,18,16,22</sub> |  | 4.0<br><sub>2,1,3,3,4</sub> |  | 1.7<br><sub>0,2,0,1,2</sub> |  | 2.1<br><sub>2,2,4,4,6</sub> |  | 0.7 | 0.3 | 1.3 | 18.4 |
| Jevon Carter | 93% | 21.6<br><sub>16,10,14,19,26</sub> | 7.4<br><sub>6,3,3,9,17</sub> |  | 2.0<br><sub>2,0,2,0,5</sub> |  | 1.9<br><sub>3,0,2,0,3</sub> |  | 1.3<br><sub>2,1,1,3,5</sub> |  | 0.9 | 0.2 | 0.8 | 11.3 |
| Goga Bitadze | 96% | 21.2<br><sub>20,15,15,13,33</sub> | 6.5<br><sub>8,4,1,2,4</sub> |  | 6.5<br><sub>3,4,4,8,11</sub> |  | 1.4<br><sub>1,1,1,1,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.4 | 1.1 | 14.5 |
| Nikola Vucevic | 67% | 18.1<br><sub>-,23,17,-,26</sub> | 7.4<br><sub>-,15,5,-,15</sub> |  | 5.0<br><sub>-,8,3,-,9</sub> |  | 1.8<br><sub>-,1,3,-,2</sub> |  | 0.8<br><sub>-,3,1,-,1</sub> |  | 0.4 | 0.5 | 0.8 | 14.2 |
| Jase Richardson | 67% | 15.8<br><sub>-,-,6,1,4</sub> | 5.3<br><sub>-,-,2,0,0</sub> |  | 1.6<br><sub>-,-,1,0,0</sub> |  | 1.5<br><sub>-,-,1,0,0</sub> |  | 0.5<br><sub>-,-,0,0,0</sub> |  | 0.5 | 0.2 | 0.7 | 8.3 |
| Jamal Cain | 86% | 13.2<br><sub>4,-,9,1,6</sub> | 4.6<br><sub>0,-,2,0,0</sub> |  | 2.4<br><sub>1,-,1,0,1</sub> |  | 0.5<br><sub>0,-,0,0,0</sub> |  | 0.4<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.2 | 0.6 | 7.5 |
| Alex Morales | 64% | 11.7<br><sub>-,-,5,1,4</sub> | 2.6<br><sub>-,-,0,0,0</sub> |  | 1.8<br><sub>-,-,1,0,0</sub> |  | 0.8<br><sub>-,-,2,0,0</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 5.2 |
| Colin Castleton | 48% | 7.2<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 4.9 |

</details>

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 33.9<br><sub>36,39,38,35,28</sub> | 16.4<br><sub>17,14,11,15,13</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>4,4,5,4,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 6.2<br><sub>9,1,3,10,3</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>3,2,1,1,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2 | 0.2 | 2.4 | 26.6 |
| Ausar Thompson | 99% | 30.8<br><sub>34,33,38,31,26</sub> | 11.5<br><sub>10,13,18,6,12</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 7.9<br><sub>7,6,11,10,6</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 5.8<br><sub>4,3,5,7,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.9 | 1.2 | 2.2 | 25.2 |
| Kevin Huerter | 98% | 30.6<br><sub>36,36,30,32,24</sub> | 13.2<br><sub>11,20,2,13,6</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>1,3,3,6,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>7,3,1,5,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>1,4,0,1,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.7 | 1.8 | 20.7 |
| John Collins | 99% | 26.8<br><sub>30,20,22,26,25</sub> | 12.2<br><sub>20,3,18,12,12</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>7,6,6,4,8</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.2<br><sub>2,1,0,0,1</sub> |  | 1.2<br><sub>4,0,4,2,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.8 | 0.9 | 1.6 | 19.1 |
| Paul Reed | 98% | 26.4<br><sub>20,28,26,22,23</sub> | 13.4<br><sub>17,8,16,9,14</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 7.5<br><sub>7,7,5,6,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>1,3,2,1,1</sub> |  | 0.3<br><sub>0,0,0,0,2</sub> |  | 1.4 | 1.2 | 1.8 | 23.4 |
| Isaiah Joe | 97% | 25.6<br><sub>16,18,26,30,27</sub> | 14.8<br><sub>11,9,19,21,22</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>2,1,2,4,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>2,0,3,0,3</sub> |  | 2.7<br><sub>3,1,3,5,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.2 | 1.1 | 19.4 |
| Javonte Green | 98% | 25.5<br><sub>35,23,18,27,28</sub> | 9.2<br><sub>18,12,6,6,10</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>7,1,3,2,11</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.0<br><sub>0,0,1,1,0</sub> |  | 1.4<br><sub>3,3,2,2,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.5 | 0.4 | 0.8 | 14.1 |
| Ronald Holland II | 98% | 20.4<br><sub>-,-,10,17,20</sub> | 8.2<br><sub>-,-,2,13,7</sub> |  | 4.3<br><sub>-,-,4,3,7</sub> |  | 1.6<br><sub>-,-,0,1,1</sub> |  | 0.8<br><sub>-,-,0,2,1</sub> |  | 0.9 | 0.6 | 1.2 | 14.2 |
| Elijah Harkless | 63% | 18.6<br><sub>14,-,-,14,27</sub> | 7.6<br><sub>6,-,-,7,14</sub> |  | 2.3<br><sub>2,-,-,1,4</sub> |  | 3.8<br><sub>4,-,-,2,8</sub> |  | 0.7<br><sub>0,-,-,2,2</sub> |  | 0.7 | 0.1 | 1.0 | 13.8 |
| Chaz Lanier | 71% | 13.3<br><sub>16,6,-,7,13</sub> | 4.8<br><sub>9,0,-,2,3</sub> |  | 1.2<br><sub>1,0,-,2,1</sub> |  | 0.7<br><sub>0,0,-,0,1</sub> |  | 0.7<br><sub>3,0,-,0,1</sub> |  | 0.3 | 0.1 | 0.2 | 6.6 |
| Tolu Smith | 38% | 8.1<br><sub>3,-,-,-,-</sub> | 3.2<br><sub>3,-,-,-,-</sub> |  | 2.5<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.5 | 6.1 |
| Isaac Jones | 38% | 6.0<br><sub>-,-,-,-,-</sub> | 7.1<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 8.8 |

</details>

<details><summary>if Duncan Robinson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins (DET) | 99% | 31.5<br><sub>36,39,38,35,28</sub> | 14.9<br><sub>17,14,11,15,13</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>4,4,5,4,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 5.9<br><sub>9,1,3,10,3</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>3,2,1,1,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2 | 0.2 | 2.2 | 24.4 |
| Ausar Thompson (DET) | 99% | 29.1<br><sub>34,33,38,31,26</sub> | 10.8<br><sub>10,13,18,6,12</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 7.6<br><sub>7,6,11,10,6</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 5.5<br><sub>4,3,5,7,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.9 | 1.1 | 2.1 | 23.9 |
| Kevin Huerter (DET) | 98% | 28.2<br><sub>36,36,30,32,24</sub> | 11.9<br><sub>11,20,2,13,6</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>1,3,3,6,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>7,3,1,5,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>1,4,0,1,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.6 | 1.6 | 18.8 |
| Duncan Robinson (DET) | 100% | 26.8<br><sub>-,-,-,-,-</sub> | 14.0<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.2 | 1.0 | 18.3 |
| John Collins (DET) | 99% | 24.9<br><sub>30,20,22,26,25</sub> | 11.2<br><sub>20,3,18,12,12</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>7,6,6,4,8</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.1<br><sub>2,1,0,0,1</sub> |  | 1.1<br><sub>4,0,4,2,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.7 | 0.9 | 1.5 | 17.5 |
| Javonte Green (DET) | 98% | 23.4<br><sub>35,23,18,27,28</sub> | 8.5<br><sub>18,12,6,6,10</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>7,1,3,2,11</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.0<br><sub>0,0,1,1,0</sub> |  | 1.3<br><sub>3,3,2,2,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.4 | 0.4 | 0.7 | 13.1 |
| Paul Reed (DET) | 98% | 23.4<br><sub>20,28,26,22,23</sub> | 11.9<br><sub>17,8,16,9,14</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 6.7<br><sub>7,7,5,6,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>1,3,2,1,1</sub> |  | 0.3<br><sub>0,0,0,0,2</sub> |  | 1.2 | 1.1 | 1.6 | 20.8 |
| Isaiah Joe (DET) | 97% | 23.3<br><sub>16,18,26,30,27</sub> | 13.6<br><sub>11,9,19,21,22</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>2,1,2,4,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>2,0,3,0,3</sub> |  | 2.5<br><sub>3,1,3,5,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 0.9 | 0.2 | 1.1 | 17.8 |
| Ronald Holland II (DET) | 98% | 17.2<br><sub>-,-,10,17,20</sub> | 6.8<br><sub>-,-,2,13,7</sub> |  | 3.8<br><sub>-,-,4,3,7</sub> |  | 1.4<br><sub>-,-,0,1,1</sub> |  | 0.7<br><sub>-,-,0,2,1</sub> |  | 0.8 | 0.5 | 1.0 | 11.9 |
| Elijah Harkless (DET) | 63% | 16.1<br><sub>14,-,-,14,27</sub> | 6.4<br><sub>6,-,-,7,14</sub> |  | 2.0<br><sub>2,-,-,1,4</sub> |  | 3.4<br><sub>4,-,-,2,8</sub> |  | 0.6<br><sub>0,-,-,2,2</sub> |  | 0.6 | 0.1 | 0.9 | 11.7 |
| Chaz Lanier (DET) | 71% | 11.6<br><sub>16,6,-,7,13</sub> | 4.2<br><sub>9,0,-,2,3</sub> |  | 1.0<br><sub>1,0,-,2,1</sub> |  | 0.6<br><sub>0,0,-,0,1</sub> |  | 0.6<br><sub>3,0,-,0,1</sub> |  | 0.2 | 0.1 | 0.1 | 5.9 |
| Tolu Smith (DET) | 38% | 6.2<br><sub>3,-,-,-,-</sub> | 2.6<br><sub>3,-,-,-,-</sub> |  | 2.0<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 5.0 |
| Isaac Jones (DET) | 38% | 5.6<br><sub>-,-,-,-,-</sub> | 6.6<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 8.3 |
| Franz Wagner (ORL) | 99% | 36.4<br><sub>36,36,32,38,30</sub> | 25.3<br><sub>27,35,16,20,23</sub> | 23.5 · –<br><sub>o 49% · u 51%</sub> | 6.5<br><sub>8,5,8,9,4</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 6.5<br><sub>11,7,6,6,6</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>1,2,0,0,1</sub> | 1.5<br><sub>o 44% · u 55%</sub> | 1.2 | 0.5 | 3.0 | 38.3 |
| Desmond Bane (ORL) | 99% | 36.0<br><sub>38,31,33,34,29</sub> | 18.4<br><sub>15,21,17,21,7</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>3,2,1,1,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>3,3,5,5,5</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.0<br><sub>5,7,3,4,1</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.2 | 0.4 | 2.2 | 25.9 |
| Wendell Carter Jr. (ORL) | 99% | 32.9<br><sub>32,35,26,38,27</sub> | 12.0<br><sub>15,8,9,9,17</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 8.0<br><sub>8,8,6,13,7</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>3,2,3,2,4</sub> |  | 0.9<br><sub>2,0,1,1,2</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.9 | 0.8 | 1.7 | 22.1 |
| Jalen Suggs (ORL) | 98% | 31.3<br><sub>31,30,22,33,28</sub> | 11.5<br><sub>18,8,9,4,11</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>8,6,4,3,8</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.9<br><sub>4,2,2,5,11</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>5,2,0,0,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.7 | 0.6 | 3.0 | 20.5 |
| Tristan da Silva (ORL) | 91% | 30.2<br><sub>27,24,27,33,27</sub> | 12.7<br><sub>12,6,18,16,22</sub> |  | 4.0<br><sub>2,1,3,3,4</sub> |  | 1.7<br><sub>0,2,0,1,2</sub> |  | 2.1<br><sub>2,2,4,4,6</sub> |  | 0.7 | 0.3 | 1.3 | 18.4 |
| Jevon Carter (ORL) | 93% | 21.6<br><sub>16,10,14,19,26</sub> | 7.4<br><sub>6,3,3,9,17</sub> |  | 2.0<br><sub>2,0,2,0,5</sub> |  | 2.0<br><sub>3,0,2,0,3</sub> |  | 1.3<br><sub>2,1,1,3,5</sub> |  | 0.9 | 0.2 | 0.7 | 11.3 |
| Goga Bitadze (ORL) | 96% | 21.2<br><sub>20,15,15,13,33</sub> | 6.5<br><sub>8,4,1,2,4</sub> |  | 6.5<br><sub>3,4,4,8,11</sub> |  | 1.4<br><sub>1,1,1,1,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.4 | 1.1 | 14.4 |
| Nikola Vucevic (ORL) | 67% | 18.2<br><sub>-,23,17,-,26</sub> | 7.4<br><sub>-,15,5,-,15</sub> |  | 5.0<br><sub>-,8,3,-,9</sub> |  | 1.8<br><sub>-,1,3,-,2</sub> |  | 0.8<br><sub>-,3,1,-,1</sub> |  | 0.4 | 0.5 | 0.8 | 14.2 |
| Jase Richardson (ORL) | 67% | 15.7<br><sub>-,-,6,1,4</sub> | 5.3<br><sub>-,-,2,0,0</sub> |  | 1.5<br><sub>-,-,1,0,0</sub> |  | 1.5<br><sub>-,-,1,0,0</sub> |  | 0.5<br><sub>-,-,0,0,0</sub> |  | 0.5 | 0.2 | 0.7 | 8.3 |
| Jamal Cain (ORL) | 86% | 13.2<br><sub>4,-,9,1,6</sub> | 4.6<br><sub>0,-,2,0,0</sub> |  | 2.4<br><sub>1,-,1,0,1</sub> |  | 0.6<br><sub>0,-,0,0,0</sub> |  | 0.4<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.2 | 0.6 | 7.5 |
| Alex Morales (ORL) | 64% | 11.7<br><sub>-,-,5,1,4</sub> | 2.7<br><sub>-,-,0,0,0</sub> |  | 1.8<br><sub>-,-,1,0,0</sub> |  | 0.9<br><sub>-,-,2,0,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 5.3 |
| Colin Castleton (ORL) | 48% | 7.1<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 4.8 |

</details>

<details><summary>if Kevin Porter Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins (DET) | 99% | 33.9<br><sub>36,39,38,35,28</sub> | 16.4<br><sub>17,14,11,15,13</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>4,4,5,4,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 6.2<br><sub>9,1,3,10,3</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>3,2,1,1,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2 | 0.2 | 2.4 | 26.6 |
| Ausar Thompson (DET) | 99% | 30.8<br><sub>34,33,38,31,26</sub> | 11.5<br><sub>10,13,18,6,12</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 7.9<br><sub>7,6,11,10,6</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 5.8<br><sub>4,3,5,7,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.9 | 1.2 | 2.2 | 25.2 |
| Kevin Huerter (DET) | 98% | 30.6<br><sub>36,36,30,32,24</sub> | 13.2<br><sub>11,20,2,13,6</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>1,3,3,6,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>7,3,1,5,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>1,4,0,1,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.7 | 1.8 | 20.7 |
| John Collins (DET) | 99% | 26.8<br><sub>30,20,22,26,25</sub> | 12.2<br><sub>20,3,18,12,12</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>7,6,6,4,8</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.2<br><sub>2,1,0,0,1</sub> |  | 1.2<br><sub>4,0,4,2,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.8 | 0.9 | 1.6 | 19.1 |
| Paul Reed (DET) | 98% | 26.4<br><sub>20,28,26,22,23</sub> | 13.4<br><sub>17,8,16,9,14</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 7.5<br><sub>7,7,5,6,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>1,3,2,1,1</sub> |  | 0.3<br><sub>0,0,0,0,2</sub> |  | 1.4 | 1.2 | 1.8 | 23.4 |
| Isaiah Joe (DET) | 97% | 25.6<br><sub>16,18,26,30,27</sub> | 14.8<br><sub>11,9,19,21,22</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>2,1,2,4,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>2,0,3,0,3</sub> |  | 2.7<br><sub>3,1,3,5,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.2 | 1.1 | 19.4 |
| Javonte Green (DET) | 98% | 25.5<br><sub>35,23,18,27,28</sub> | 9.2<br><sub>18,12,6,6,10</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>7,1,3,2,11</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.0<br><sub>0,0,1,1,0</sub> |  | 1.4<br><sub>3,3,2,2,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.5 | 0.4 | 0.8 | 14.1 |
| Ronald Holland II (DET) | 98% | 20.4<br><sub>-,-,10,17,20</sub> | 8.2<br><sub>-,-,2,13,7</sub> |  | 4.3<br><sub>-,-,4,3,7</sub> |  | 1.6<br><sub>-,-,0,1,1</sub> |  | 0.8<br><sub>-,-,0,2,1</sub> |  | 0.9 | 0.6 | 1.2 | 14.2 |
| Elijah Harkless (DET) | 63% | 18.6<br><sub>14,-,-,14,27</sub> | 7.6<br><sub>6,-,-,7,14</sub> |  | 2.3<br><sub>2,-,-,1,4</sub> |  | 3.8<br><sub>4,-,-,2,8</sub> |  | 0.7<br><sub>0,-,-,2,2</sub> |  | 0.7 | 0.1 | 1.0 | 13.8 |
| Chaz Lanier (DET) | 71% | 13.3<br><sub>16,6,-,7,13</sub> | 4.8<br><sub>9,0,-,2,3</sub> |  | 1.2<br><sub>1,0,-,2,1</sub> |  | 0.7<br><sub>0,0,-,0,1</sub> |  | 0.7<br><sub>3,0,-,0,1</sub> |  | 0.3 | 0.1 | 0.2 | 6.6 |
| Tolu Smith (DET) | 38% | 8.1<br><sub>3,-,-,-,-</sub> | 3.2<br><sub>3,-,-,-,-</sub> |  | 2.5<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.5 | 6.1 |
| Isaac Jones (DET) | 38% | 6.0<br><sub>-,-,-,-,-</sub> | 7.1<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 8.8 |
| Franz Wagner (ORL) | 99% | 36.5<br><sub>36,36,32,38,30</sub> | 24.2<br><sub>27,35,16,20,23</sub> | 23.5 · –<br><sub>o 49% · u 51%</sub> | 6.6<br><sub>8,5,8,9,4</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 6.5<br><sub>11,7,6,6,6</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>1,2,0,0,1</sub> | 1.5<br><sub>o 44% · u 55%</sub> | 1.2 | 0.4 | 3.0 | 37.3 |
| Desmond Bane (ORL) | 99% | 36.0<br><sub>38,31,33,34,29</sub> | 17.5<br><sub>15,21,17,21,7</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>3,2,1,1,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>3,3,5,5,5</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.9<br><sub>5,7,3,4,1</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.2 | 0.4 | 2.2 | 25.0 |
| Wendell Carter Jr. (ORL) | 99% | 33.0<br><sub>32,35,26,38,27</sub> | 11.6<br><sub>15,8,9,9,17</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 8.0<br><sub>8,8,6,13,7</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>3,2,3,2,4</sub> |  | 0.9<br><sub>2,0,1,1,2</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.8 | 1.7 | 21.7 |
| Jalen Suggs (ORL) | 98% | 31.2<br><sub>31,30,22,33,28</sub> | 11.1<br><sub>18,8,9,4,11</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>8,6,4,3,8</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.9<br><sub>4,2,2,5,11</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>5,2,0,0,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.7 | 0.6 | 2.9 | 20.1 |
| Tristan da Silva (ORL) | 91% | 30.2<br><sub>27,24,27,33,27</sub> | 12.1<br><sub>12,6,18,16,22</sub> |  | 4.0<br><sub>2,1,3,3,4</sub> |  | 1.7<br><sub>0,2,0,1,2</sub> |  | 2.0<br><sub>2,2,4,4,6</sub> |  | 0.7 | 0.3 | 1.3 | 17.8 |
| Kevin Porter Jr. (ORL) | 100% | 23.1<br><sub>-,-,-,-,-</sub> | 9.8<br><sub>-,-,-,-,-</sub> |  | 3.7<br><sub>-,-,-,-,-</sub> |  | 4.4<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 1.4 | 0.3 | 2.3 | 17.8 |
| Jevon Carter (ORL) | 93% | 21.5<br><sub>16,10,14,19,26</sub> | 7.0<br><sub>6,3,3,9,17</sub> |  | 2.0<br><sub>2,0,2,0,5</sub> |  | 1.9<br><sub>3,0,2,0,3</sub> |  | 1.3<br><sub>2,1,1,3,5</sub> |  | 0.9 | 0.2 | 0.7 | 10.9 |
| Goga Bitadze (ORL) | 96% | 21.3<br><sub>20,15,15,13,33</sub> | 6.3<br><sub>8,4,1,2,4</sub> |  | 6.6<br><sub>3,4,4,8,11</sub> |  | 1.4<br><sub>1,1,1,1,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.4 | 1.1 | 14.3 |
| Nikola Vucevic (ORL) | 67% | 18.0<br><sub>-,23,17,-,26</sub> | 7.0<br><sub>-,15,5,-,15</sub> |  | 5.0<br><sub>-,8,3,-,9</sub> |  | 1.8<br><sub>-,1,3,-,2</sub> |  | 0.8<br><sub>-,3,1,-,1</sub> |  | 0.4 | 0.5 | 0.8 | 13.7 |
| Jase Richardson (ORL) | 67% | 15.7<br><sub>-,-,6,1,4</sub> | 5.0<br><sub>-,-,2,0,0</sub> |  | 1.5<br><sub>-,-,1,0,0</sub> |  | 1.5<br><sub>-,-,1,0,0</sub> |  | 0.5<br><sub>-,-,0,0,0</sub> |  | 0.6 | 0.2 | 0.7 | 8.1 |
| Jamal Cain (ORL) | 86% | 13.2<br><sub>4,-,9,1,6</sub> | 4.4<br><sub>0,-,2,0,0</sub> |  | 2.4<br><sub>1,-,1,0,1</sub> |  | 0.5<br><sub>0,-,0,0,0</sub> |  | 0.4<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.2 | 0.6 | 7.3 |
| Alex Morales (ORL) | 64% | 11.7<br><sub>-,-,5,1,4</sub> | 2.6<br><sub>-,-,0,0,0</sub> |  | 1.7<br><sub>-,-,1,0,0</sub> |  | 0.8<br><sub>-,-,2,0,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 5.1 |
| Colin Castleton (ORL) | 48% | 7.2<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 4.7 |

</details>

<details><summary>if Anthony Black plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins (DET) | 99% | 33.9<br><sub>36,39,38,35,28</sub> | 16.5<br><sub>17,14,11,15,13</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>4,4,5,4,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 6.2<br><sub>9,1,3,10,3</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>3,2,1,1,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2 | 0.2 | 2.4 | 26.6 |
| Ausar Thompson (DET) | 99% | 30.8<br><sub>34,33,38,31,26</sub> | 11.5<br><sub>10,13,18,6,12</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 7.9<br><sub>7,6,11,10,6</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 5.8<br><sub>4,3,5,7,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.9 | 1.2 | 2.2 | 25.2 |
| Kevin Huerter (DET) | 98% | 30.6<br><sub>36,36,30,32,24</sub> | 13.2<br><sub>11,20,2,13,6</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>1,3,3,6,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>7,3,1,5,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>1,4,0,1,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.7 | 1.8 | 20.7 |
| John Collins (DET) | 99% | 26.9<br><sub>30,20,22,26,25</sub> | 12.2<br><sub>20,3,18,12,12</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>7,6,6,4,8</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.2<br><sub>2,1,0,0,1</sub> |  | 1.3<br><sub>4,0,4,2,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.8 | 0.9 | 1.6 | 19.1 |
| Paul Reed (DET) | 98% | 26.4<br><sub>20,28,26,22,23</sub> | 13.3<br><sub>17,8,16,9,14</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 7.5<br><sub>7,7,5,6,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>1,3,2,1,1</sub> |  | 0.3<br><sub>0,0,0,0,2</sub> |  | 1.4 | 1.2 | 1.8 | 23.3 |
| Javonte Green (DET) | 98% | 25.5<br><sub>35,23,18,27,28</sub> | 9.2<br><sub>18,12,6,6,10</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>7,1,3,2,11</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.0<br><sub>0,0,1,1,0</sub> |  | 1.4<br><sub>3,3,2,2,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.5 | 0.4 | 0.8 | 14.1 |
| Isaiah Joe (DET) | 97% | 25.5<br><sub>16,18,26,30,27</sub> | 14.7<br><sub>11,9,19,21,22</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>2,1,2,4,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>2,0,3,0,3</sub> |  | 2.7<br><sub>3,1,3,5,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.2 | 1.1 | 19.3 |
| Ronald Holland II (DET) | 98% | 20.3<br><sub>-,-,10,17,20</sub> | 8.2<br><sub>-,-,2,13,7</sub> |  | 4.4<br><sub>-,-,4,3,7</sub> |  | 1.6<br><sub>-,-,0,1,1</sub> |  | 0.8<br><sub>-,-,0,2,1</sub> |  | 0.9 | 0.6 | 1.2 | 14.2 |
| Elijah Harkless (DET) | 63% | 18.7<br><sub>14,-,-,14,27</sub> | 7.7<br><sub>6,-,-,7,14</sub> |  | 2.3<br><sub>2,-,-,1,4</sub> |  | 3.9<br><sub>4,-,-,2,8</sub> |  | 0.7<br><sub>0,-,-,2,2</sub> |  | 0.7 | 0.2 | 1.0 | 13.8 |
| Chaz Lanier (DET) | 71% | 13.4<br><sub>16,6,-,7,13</sub> | 4.8<br><sub>9,0,-,2,3</sub> |  | 1.2<br><sub>1,0,-,2,1</sub> |  | 0.7<br><sub>0,0,-,0,1</sub> |  | 0.7<br><sub>3,0,-,0,1</sub> |  | 0.3 | 0.1 | 0.1 | 6.6 |
| Tolu Smith (DET) | 38% | 8.1<br><sub>3,-,-,-,-</sub> | 3.2<br><sub>3,-,-,-,-</sub> |  | 2.5<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.5 | 6.2 |
| Isaac Jones (DET) | 38% | 6.1<br><sub>-,-,-,-,-</sub> | 7.2<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 9.0 |
| Franz Wagner (ORL) | 99% | 34.2<br><sub>36,36,32,38,30</sub> | 22.8<br><sub>27,35,16,20,23</sub> | 23.5 · –<br><sub>o 49% · u 51%</sub> | 6.1<br><sub>8,5,8,9,4</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 5.8<br><sub>11,7,6,6,6</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 1.3<br><sub>1,2,0,0,1</sub> | 1.5<br><sub>o 44% · u 55%</sub> | 1.2 | 0.4 | 2.8 | 34.7 |
| Desmond Bane (ORL) | 99% | 32.7<br><sub>38,31,33,34,29</sub> | 16.7<br><sub>15,21,17,21,7</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>3,2,1,1,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>3,3,5,5,5</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.7<br><sub>5,7,3,4,1</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.4 | 1.9 | 23.4 |
| Anthony Black (ORL) | 100% | 31.5<br><sub>37,37,35,28,-</sub> | 14.1<br><sub>15,13,14,5,-</sub> | 13.5 · – | 3.9<br><sub>2,7,5,4,-</sub> | 4.5 | 3.9<br><sub>6,6,2,2,-</sub> | 4.5 | 1.5<br><sub>2,2,2,0,-</sub> | 1.5 | 1.5 | 0.7 | 2.5 | 21.9 |
| Wendell Carter Jr. (ORL) | 99% | 29.9<br><sub>32,35,26,38,27</sub> | 10.9<br><sub>15,8,9,9,17</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 7.3<br><sub>8,8,6,13,7</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>3,2,3,2,4</sub> |  | 0.8<br><sub>2,0,1,1,2</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.8 | 1.6 | 19.9 |
| Jalen Suggs (ORL) | 98% | 27.5<br><sub>31,30,22,33,28</sub> | 10.2<br><sub>18,8,9,4,11</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>8,6,4,3,8</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.0<br><sub>4,2,2,5,11</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.5<br><sub>5,2,0,0,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.4 | 0.5 | 2.5 | 17.9 |
| Tristan da Silva (ORL) | 91% | 26.4<br><sub>27,24,27,33,27</sub> | 10.8<br><sub>12,6,18,16,22</sub> |  | 3.6<br><sub>2,1,3,3,4</sub> |  | 1.4<br><sub>0,2,0,1,2</sub> |  | 1.7<br><sub>2,2,4,4,6</sub> |  | 0.6 | 0.3 | 1.1 | 15.8 |
| Goga Bitadze (ORL) | 96% | 16.3<br><sub>20,15,15,13,33</sub> | 5.1<br><sub>8,4,1,2,4</sub> |  | 5.0<br><sub>3,4,4,8,11</sub> |  | 1.0<br><sub>1,1,1,1,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 0.9 | 11.2 |
| Jevon Carter (ORL) | 93% | 15.9<br><sub>16,10,14,19,26</sub> | 5.5<br><sub>6,3,3,9,17</sub> |  | 1.5<br><sub>2,0,2,0,5</sub> |  | 1.4<br><sub>3,0,2,0,3</sub> |  | 0.9<br><sub>2,1,1,3,5</sub> |  | 0.7 | 0.2 | 0.6 | 8.4 |
| Nikola Vucevic (ORL) | 67% | 15.7<br><sub>-,23,17,-,26</sub> | 6.6<br><sub>-,15,5,-,15</sub> |  | 4.3<br><sub>-,8,3,-,9</sub> |  | 1.6<br><sub>-,1,3,-,2</sub> |  | 0.7<br><sub>-,3,1,-,1</sub> |  | 0.4 | 0.4 | 0.8 | 12.5 |
| Jase Richardson (ORL) | 67% | 10.0<br><sub>-,-,6,1,4</sub> | 3.3<br><sub>-,-,2,0,0</sub> |  | 1.0<br><sub>-,-,1,0,0</sub> |  | 0.9<br><sub>-,-,1,0,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.2 |
| Jamal Cain (ORL) | 86% | 9.3<br><sub>4,-,9,1,6</sub> | 3.1<br><sub>0,-,2,0,0</sub> |  | 1.7<br><sub>1,-,1,0,1</sub> |  | 0.4<br><sub>0,-,0,0,0</sub> |  | 0.2<br><sub>0,-,0,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.2 |
| Alex Morales (ORL) | 64% | 7.6<br><sub>-,-,5,1,4</sub> | 1.9<br><sub>-,-,0,0,0</sub> |  | 1.2<br><sub>-,-,1,0,0</sub> |  | 0.6<br><sub>-,-,2,0,0</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.2 | 0.1 | 0.4 | 3.6 |
| Colin Castleton (ORL) | 48% | 6.0<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 4.3 |

</details>


### ATL @ NYK
Out: Andre Drummond (NYK), Mouhamed Gueye (ATL), Jock Landale (ATL), CJ McCollum (ATL), Asa Newell (ATL)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 108.1–112.1 | ATL 39% | 2.58 / 1.63 | NYK -4.5 | 219.5 | NYK -5.5 covers 46%; o217.5 55% |
| Expected (weighted by chance each plays) | 108.2–113.9 | ATL 36% | 2.82 / 1.55 | NYK -5.5 | 222.5 | NYK -5.5 covers 51%; o217.5 60% |
| if OG Anunoby plays | 108.3–113.6 | ATL 36% | 2.81 / 1.55 | NYK -5.5 | 221.5 | NYK -5.5 covers 49%; o217.5 59% |
| if Josh Hart plays | 107.7–112.8 | ATL 36% | 2.78 / 1.56 | NYK -5.5 | 220.5 | NYK -5.5 covers 49%; o217.5 56% |
| if Miles McBride plays | 107.9–112.3 | ATL 38% | 2.64 / 1.61 | NYK -4.5 | 220.5 | NYK -5.5 covers 47%; o217.5 55% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Wilson (ATL) | Doubtful | 20% | 9.3 | 3.4 | 1.5 | 0.6 | 0.3 | 0.2 | 0.1 | 0.4 | 5.5 | small |
| OG Anunoby (NYK) | Questionable | 55% | 33.9 | 17.1 | 5.8 | 1.8 | 2.1 | 1.5 | 1.1 | 1.8 | 24.8 | full tables below |
| Josh Hart (NYK) | Questionable | 55% | 34.6 | 9.8 | 8.0 | 5.0 | 1.3 | 1.5 | 0.3 | 1.9 | 22.6 | full tables below |
| Miles McBride (NYK) | Questionable | 55% | 20.3 | 7.3 | 1.5 | 1.5 | 1.3 | 0.7 | 0.2 | 0.5 | 10.3 | full tables below |

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Johnson | 99% | 36.0<br><sub>35,34,36,30,36</sub> | 20.9<br><sub>14,16,26,12,24</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 9.1<br><sub>11,12,6,11,12</sub> | 9.5<br><sub>o 44% · u 56%</sub> | 6.1<br><sub>5,11,6,0,3</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.4<br><sub>0,1,3,0,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.6 | 3.0 | 36.0 |
| Dyson Daniels | 99% | 35.1<br><sub>27,37,35,39,37</sub> | 11.0<br><sub>9,10,11,5,5</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 7.5<br><sub>10,10,8,14,6</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 5.6<br><sub>5,4,10,8,5</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 0.5<br><sub>0,0,1,0,1</sub> |  | 2.3 | 0.5 | 1.7 | 24.1 |
| Nickeil Alexander-Walker | 99% | 33.9<br><sub>33,32,32,28,32</sub> | 19.9<br><sub>20,19,17,27,20</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>5,4,4,2,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.1<br><sub>4,7,3,1,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>2,3,2,6,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.5 | 2.0 | 26.2 |
| Onyeka Okongwu | 99% | 33.6<br><sub>36,36,34,29,33</sub> | 14.5<br><sub>16,28,16,6,4</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 7.8<br><sub>11,9,7,9,9</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>0,2,1,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>3,5,2,1,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 1.0 | 1.5 | 24.7 |
| Luguentz Dort | 99% | 27.2<br><sub>18,31,23,31,29</sub> | 9.9<br><sub>3,16,2,16,14</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>4,3,1,7,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.3<br><sub>0,0,0,1,1</sub> |  | 1.5<br><sub>0,3,0,2,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.3 | 0.9 | 14.4 |
| Aaron Wiggins | 98% | 25.3<br><sub>24,26,34,19,21</sub> | 11.5<br><sub>7,14,19,9,11</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>3,3,2,6,0</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.8<br><sub>3,1,3,1,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>1,4,4,1,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.3 | 1.2 | 16.4 |
| Kingston Flemings | 64% | 23.8<br><sub>-,-,-,27,25</sub> | 8.0<br><sub>-,-,-,10,2</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>-,-,-,5,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>-,-,-,6,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 0.6<br><sub>-,-,-,1,0</sub> |  | 0.7 | 0.3 | 2.0 | 14.2 |
| Corey Kispert | 80% | 14.3<br><sub>16,17,16,19,12</sub> | 6.7<br><sub>14,8,7,18,4</sub> |  | 1.7<br><sub>3,1,3,4,0</sub> |  | 0.9<br><sub>1,2,0,3,1</sub> |  | 0.9<br><sub>3,2,1,4,0</sub> |  | 0.2 | 0.1 | 0.6 | 9.3 |
| Zuby Ejiofor | 88% | 13.9<br><sub>12,12,14,19,15</sub> | 4.6<br><sub>4,3,5,4,3</sub> |  | 2.6<br><sub>3,3,2,4,1</sub> |  | 1.0<br><sub>0,0,2,1,2</sub> |  | 0.4<br><sub>1,1,0,0,1</sub> |  | 0.3 | 0.3 | 0.6 | 8.2 |
| RayJ Dennis | 52% | 11.1<br><sub>10,10,13,-,-</sub> | 4.7<br><sub>6,3,8,-,-</sub> |  | 1.7<br><sub>1,3,4,-,-</sub> |  | 1.8<br><sub>3,5,2,-,-</sub> |  | 0.5<br><sub>1,1,0,-,-</sub> |  | 0.4 | 0.1 | 0.7 | 8.1 |
| Rafael Castro | 7% | 8.6 | 3.8 |  | 1.5 |  | 0.8 |  | 0.2 |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Dorian Finney-Smith | 38% | 6.9<br><sub>-,5,3,-,-</sub> | 1.8<br><sub>-,0,0,-,-</sub> |  | 1.0<br><sub>-,2,0,-,-</sub> |  | 0.4<br><sub>-,0,1,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.1 |

</details>

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 99% | 37.7<br><sub>35,36,32,36,40</sub> | 28.1<br><sub>21,30,22,19,27</sub> | 25.5 · –<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>2,7,3,3,3</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 7.1<br><sub>7,5,7,5,8</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>4,6,1,2,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.2 | 3.3 | 38.8 |
| Karl-Anthony Towns | 99% | 35.5<br><sub>33,-,29,33,34</sub> | 23.7<br><sub>22,-,30,12,19</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 14.3<br><sub>12,-,13,10,10</sub> | 13.5<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>4,-,5,7,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>2,-,4,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.2 | 1.1 | 3.2 | 43.1 |
| Landry Shamet | 99% | 35.4<br><sub>30,36,32,30,38</sub> | 14.7<br><sub>10,20,17,11,13</sub> |  | 2.5<br><sub>1,1,2,2,7</sub> |  | 2.1<br><sub>2,3,3,0,3</sub> |  | 2.6<br><sub>2,6,3,3,1</sub> |  | 0.9 | 0.3 | 1.2 | 19.4 |
| Mikal Bridges | 99% | 34.1<br><sub>31,28,31,37,34</sub> | 14.2<br><sub>8,12,8,19,16</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>3,2,3,8,6</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>3,3,1,2,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>2,2,2,1,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.6 | 1.6 | 21.3 |
| Jose Alvarado | 88% | 24.5<br><sub>13,15,22,19,15</sub> | 9.2<br><sub>2,8,11,21,7</sub> |  | 3.0<br><sub>2,2,1,1,2</sub> |  | 3.8<br><sub>1,2,3,3,2</sub> |  | 1.5<br><sub>0,2,3,5,1</sub> |  | 1.2 | 0.3 | 1.4 | 16.0 |
| Pacome Dadiet | 67% | 21.8<br><sub>-,11,17,14,21</sub> | 7.8<br><sub>-,5,5,7,4</sub> |  | 3.5<br><sub>-,0,2,1,3</sub> |  | 1.3<br><sub>-,2,0,2,1</sub> |  | 1.1<br><sub>-,1,1,1,0</sub> |  | 0.7 | 0.3 | 0.7 | 12.6 |
| Tyler Kolek | 97% | 20.7<br><sub>12,13,11,7,8</sub> | 7.0<br><sub>6,7,8,0,2</sub> |  | 2.9<br><sub>3,3,3,1,0</sub> |  | 4.7<br><sub>5,0,0,2,0</sub> |  | 0.9<br><sub>1,0,1,0,0</sub> |  | 0.7 | 0.2 | 1.1 | 14.6 |
| James Wiseman | 58% | 18.0<br><sub>-,25,-,6,14</sub> | 6.5<br><sub>-,5,-,6,11</sub> |  | 5.9<br><sub>-,6,-,7,1</sub> |  | 0.9<br><sub>-,2,-,0,0</sub> |  | 0.0<br><sub>-,0,-,0,0</sub> |  | 0.3 | 0.9 | 1.2 | 13.4 |
| Jordan Clarkson | 37% | 17.5<br><sub>-,-,-,-,-</sub> | 7.6<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.9 | 11.1 |
| Mohamed Diawara | 63% | 17.1<br><sub>-,-,8,4,3</sub> | 5.6<br><sub>-,-,0,3,0</sub> |  | 3.0<br><sub>-,-,2,1,1</sub> |  | 1.6<br><sub>-,-,0,1,1</sub> |  | 0.8<br><sub>-,-,0,1,0</sub> |  | 0.5 | 0.2 | 0.7 | 10.2 |
| Dalton Knecht | 52% | 14.4<br><sub>-,3,-,-,-</sub> | 5.0<br><sub>-,0,-,-,-</sub> |  | 2.6<br><sub>-,0,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 8.2 |
| Tyler Nickel | 67% | 12.6<br><sub>-,-,-,9,1</sub> | 3.9<br><sub>-,-,-,5,0</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.9<br><sub>-,-,-,0,0</sub> |  | 0.5<br><sub>-,-,-,1,0</sub> |  | 0.5 | 0.2 | 0.4 | 5.2 |
| Jaden Akins | 30% | 11.1<br><sub>-,-,-,-,-</sub> | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 1.4 |

</details>

<details><summary>if OG Anunoby plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Johnson (ATL) | 99% | 36.0<br><sub>35,34,36,30,36</sub> | 20.8<br><sub>14,16,26,12,24</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 9.1<br><sub>11,12,6,11,12</sub> | 9.5<br><sub>o 44% · u 56%</sub> | 6.0<br><sub>5,11,6,0,3</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.4<br><sub>0,1,3,0,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.6 | 3.0 | 35.9 |
| Dyson Daniels (ATL) | 99% | 35.0<br><sub>27,37,35,39,37</sub> | 11.0<br><sub>9,10,11,5,5</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 7.5<br><sub>10,10,8,14,6</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 5.7<br><sub>5,4,10,8,5</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 0.5<br><sub>0,0,1,0,1</sub> |  | 2.4 | 0.5 | 1.7 | 24.1 |
| Nickeil Alexander-Walker (ATL) | 99% | 33.9<br><sub>33,32,32,28,32</sub> | 20.0<br><sub>20,19,17,27,20</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>5,4,4,2,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.1<br><sub>4,7,3,1,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>2,3,2,6,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.5 | 2.0 | 26.4 |
| Onyeka Okongwu (ATL) | 99% | 33.7<br><sub>36,36,34,29,33</sub> | 14.6<br><sub>16,28,16,6,4</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 7.8<br><sub>11,9,7,9,9</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>0,2,1,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>3,5,2,1,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 1.0 | 1.5 | 24.9 |
| Luguentz Dort (ATL) | 99% | 27.2<br><sub>18,31,23,31,29</sub> | 9.9<br><sub>3,16,2,16,14</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>4,3,1,7,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.3<br><sub>0,0,0,1,1</sub> |  | 1.5<br><sub>0,3,0,2,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.3 | 0.9 | 14.4 |
| Aaron Wiggins (ATL) | 98% | 25.3<br><sub>24,26,34,19,21</sub> | 11.6<br><sub>7,14,19,9,11</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>3,3,2,6,0</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.8<br><sub>3,1,3,1,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>1,4,4,1,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.3 | 1.2 | 16.4 |
| Kingston Flemings (ATL) | 64% | 23.9<br><sub>-,-,-,27,25</sub> | 8.0<br><sub>-,-,-,10,2</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>-,-,-,5,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>-,-,-,6,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 0.6<br><sub>-,-,-,1,0</sub> |  | 0.7 | 0.3 | 2.0 | 14.2 |
| Corey Kispert (ATL) | 80% | 14.3<br><sub>16,17,16,19,12</sub> | 6.7<br><sub>14,8,7,18,4</sub> |  | 1.7<br><sub>3,1,3,4,0</sub> |  | 0.9<br><sub>1,2,0,3,1</sub> |  | 0.9<br><sub>3,2,1,4,0</sub> |  | 0.2 | 0.1 | 0.6 | 9.4 |
| Zuby Ejiofor (ATL) | 88% | 13.8<br><sub>12,12,14,19,15</sub> | 4.6<br><sub>4,3,5,4,3</sub> |  | 2.6<br><sub>3,3,2,4,1</sub> |  | 1.0<br><sub>0,0,2,1,2</sub> |  | 0.4<br><sub>1,1,0,0,1</sub> |  | 0.3 | 0.3 | 0.6 | 8.2 |
| RayJ Dennis (ATL) | 52% | 11.1<br><sub>10,10,13,-,-</sub> | 4.7<br><sub>6,3,8,-,-</sub> |  | 1.7<br><sub>1,3,4,-,-</sub> |  | 1.8<br><sub>3,5,2,-,-</sub> |  | 0.5<br><sub>1,1,0,-,-</sub> |  | 0.4 | 0.1 | 0.8 | 8.1 |
| Rafael Castro (ATL) | 7% | 8.6 | 3.8 |  | 1.5 |  | 0.8 |  | 0.2 |  | 0.2 | 0.2 | 0.4 | 6.1 |
| Dorian Finney-Smith (ATL) | 38% | 6.8<br><sub>-,5,3,-,-</sub> | 1.7<br><sub>-,0,0,-,-</sub> |  | 1.0<br><sub>-,2,0,-,-</sub> |  | 0.4<br><sub>-,0,1,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.1 |
| Jalen Brunson (NYK) | 99% | 37.5<br><sub>35,36,32,36,40</sub> | 27.2<br><sub>21,30,22,19,27</sub> | 25.5 · –<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>2,7,3,3,3</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 7.3<br><sub>7,5,7,5,8</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>4,6,1,2,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.2 | 3.1 | 38.0 |
| Karl-Anthony Towns (NYK) | 99% | 35.2<br><sub>33,-,29,33,34</sub> | 22.2<br><sub>22,-,30,12,19</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 14.6<br><sub>12,-,13,10,10</sub> | 13.5<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>4,-,5,7,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>2,-,4,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.1 | 1.1 | 3.0 | 41.8 |
| Landry Shamet (NYK) | 99% | 34.4<br><sub>30,36,32,30,38</sub> | 12.9<br><sub>10,20,17,11,13</sub> |  | 2.5<br><sub>1,1,2,2,7</sub> |  | 2.0<br><sub>2,3,3,0,3</sub> |  | 2.3<br><sub>2,6,3,3,1</sub> |  | 0.9 | 0.3 | 1.1 | 17.4 |
| OG Anunoby (NYK) | 100% | 33.9<br><sub>36,-,-,-,-</sub> | 17.1<br><sub>15,-,-,-,-</sub> | 14.5 · – | 5.8<br><sub>7,-,-,-,-</sub> | 4.5 | 1.8<br><sub>2,-,-,-,-</sub> |  | 2.1<br><sub>1,-,-,-,-</sub> | 1.5 | 1.5 | 1.1 | 1.8 | 24.8 |
| Mikal Bridges (NYK) | 99% | 33.7<br><sub>31,28,31,37,34</sub> | 12.6<br><sub>8,12,8,19,16</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>3,2,3,8,6</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>3,3,1,2,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>2,2,2,1,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.6 | 1.4 | 19.7 |
| Jose Alvarado (NYK) | 88% | 18.7<br><sub>13,15,22,19,15</sub> | 7.0<br><sub>2,8,11,21,7</sub> |  | 2.3<br><sub>2,2,1,1,2</sub> |  | 2.9<br><sub>1,2,3,3,2</sub> |  | 1.1<br><sub>0,2,3,5,1</sub> |  | 0.9 | 0.2 | 1.2 | 12.3 |
| Pacome Dadiet (NYK) | 67% | 15.9<br><sub>-,11,17,14,21</sub> | 5.6<br><sub>-,5,5,7,4</sub> |  | 2.7<br><sub>-,0,2,1,3</sub> |  | 1.0<br><sub>-,2,0,2,1</sub> |  | 0.7<br><sub>-,1,1,1,0</sub> |  | 0.5 | 0.2 | 0.6 | 9.2 |
| Tyler Kolek (NYK) | 97% | 15.9<br><sub>12,13,11,7,8</sub> | 5.0<br><sub>6,7,8,0,2</sub> |  | 2.3<br><sub>3,3,3,1,0</sub> |  | 3.7<br><sub>5,0,0,2,0</sub> |  | 0.5<br><sub>1,0,1,0,0</sub> |  | 0.5 | 0.1 | 0.9 | 11.1 |
| James Wiseman (NYK) | 58% | 14.2<br><sub>-,25,-,6,14</sub> | 5.2<br><sub>-,5,-,6,11</sub> |  | 4.8<br><sub>-,6,-,7,1</sub> |  | 0.8<br><sub>-,2,-,0,0</sub> |  | 0.0<br><sub>-,0,-,0,0</sub> |  | 0.2 | 0.7 | 1.0 | 10.8 |
| Jordan Clarkson (NYK) | 37% | 13.2<br><sub>-,-,-,-,-</sub> | 5.8<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.8 | 8.6 |
| Mohamed Diawara (NYK) | 63% | 10.8<br><sub>-,-,8,4,3</sub> | 3.5<br><sub>-,-,0,3,0</sub> |  | 1.9<br><sub>-,-,2,1,1</sub> |  | 1.1<br><sub>-,-,0,1,1</sub> |  | 0.3<br><sub>-,-,0,1,0</sub> |  | 0.3 | 0.1 | 0.4 | 6.5 |
| Jaden Akins (NYK) | 30% | 8.4<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 1.0 |
| Dalton Knecht (NYK) | 52% | 8.2<br><sub>-,3,-,-,-</sub> | 2.8<br><sub>-,0,-,-,-</sub> |  | 1.6<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.8 |
| Tyler Nickel (NYK) | 67% | 7.7<br><sub>-,-,-,9,1</sub> | 2.4<br><sub>-,-,-,5,0</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.2<br><sub>-,-,-,1,0</sub> |  | 0.3 | 0.2 | 0.3 | 3.2 |

</details>

<details><summary>if Josh Hart plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Johnson (ATL) | 99% | 35.9<br><sub>35,34,36,30,36</sub> | 20.8<br><sub>14,16,26,12,24</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 9.0<br><sub>11,12,6,11,12</sub> | 9.5<br><sub>o 44% · u 56%</sub> | 6.0<br><sub>5,11,6,0,3</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.4<br><sub>0,1,3,0,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.6 | 3.0 | 35.8 |
| Dyson Daniels (ATL) | 99% | 35.0<br><sub>27,37,35,39,37</sub> | 10.9<br><sub>9,10,11,5,5</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 7.5<br><sub>10,10,8,14,6</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 5.6<br><sub>5,4,10,8,5</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 0.5<br><sub>0,0,1,0,1</sub> |  | 2.3 | 0.5 | 1.7 | 24.1 |
| Nickeil Alexander-Walker (ATL) | 99% | 33.9<br><sub>33,32,32,28,32</sub> | 19.9<br><sub>20,19,17,27,20</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>5,4,4,2,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.1<br><sub>4,7,3,1,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>2,3,2,6,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.5 | 2.0 | 26.3 |
| Onyeka Okongwu (ATL) | 99% | 33.7<br><sub>36,36,34,29,33</sub> | 14.6<br><sub>16,28,16,6,4</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 7.8<br><sub>11,9,7,9,9</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>0,2,1,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>3,5,2,1,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 1.0 | 1.5 | 24.9 |
| Luguentz Dort (ATL) | 99% | 27.2<br><sub>18,31,23,31,29</sub> | 9.9<br><sub>3,16,2,16,14</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>4,3,1,7,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.3<br><sub>0,0,0,1,1</sub> |  | 1.5<br><sub>0,3,0,2,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.3 | 0.9 | 14.5 |
| Aaron Wiggins (ATL) | 98% | 25.4<br><sub>24,26,34,19,21</sub> | 11.6<br><sub>7,14,19,9,11</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>3,3,2,6,0</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.8<br><sub>3,1,3,1,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>1,4,4,1,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.3 | 1.2 | 16.5 |
| Kingston Flemings (ATL) | 64% | 23.7<br><sub>-,-,-,27,25</sub> | 7.8<br><sub>-,-,-,10,2</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>-,-,-,5,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>-,-,-,6,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 0.6<br><sub>-,-,-,1,0</sub> |  | 0.7 | 0.3 | 2.0 | 14.1 |
| Corey Kispert (ATL) | 80% | 14.2<br><sub>16,17,16,19,12</sub> | 6.6<br><sub>14,8,7,18,4</sub> |  | 1.7<br><sub>3,1,3,4,0</sub> |  | 0.9<br><sub>1,2,0,3,1</sub> |  | 0.9<br><sub>3,2,1,4,0</sub> |  | 0.2 | 0.1 | 0.5 | 9.2 |
| Zuby Ejiofor (ATL) | 88% | 13.9<br><sub>12,12,14,19,15</sub> | 4.6<br><sub>4,3,5,4,3</sub> |  | 2.6<br><sub>3,3,2,4,1</sub> |  | 1.0<br><sub>0,0,2,1,2</sub> |  | 0.4<br><sub>1,1,0,0,1</sub> |  | 0.3 | 0.3 | 0.6 | 8.2 |
| RayJ Dennis (ATL) | 52% | 11.0<br><sub>10,10,13,-,-</sub> | 4.6<br><sub>6,3,8,-,-</sub> |  | 1.6<br><sub>1,3,4,-,-</sub> |  | 1.8<br><sub>3,5,2,-,-</sub> |  | 0.5<br><sub>1,1,0,-,-</sub> |  | 0.4 | 0.1 | 0.7 | 8.0 |
| Rafael Castro (ATL) | 7% | 8.7 | 3.9 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.2 | 0.2 | 0.5 | 6.3 |
| Dorian Finney-Smith (ATL) | 38% | 6.8<br><sub>-,5,3,-,-</sub> | 1.7<br><sub>-,0,0,-,-</sub> |  | 1.0<br><sub>-,2,0,-,-</sub> |  | 0.4<br><sub>-,0,1,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.0 |
| Jalen Brunson (NYK) | 99% | 37.7<br><sub>35,36,32,36,40</sub> | 28.8<br><sub>21,30,22,19,27</sub> | 25.5 · –<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>2,7,3,3,3</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 6.8<br><sub>7,5,7,5,8</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>4,6,1,2,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.2 | 3.1 | 39.2 |
| Karl-Anthony Towns (NYK) | 99% | 35.3<br><sub>33,-,29,33,34</sub> | 23.3<br><sub>22,-,30,12,19</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 14.0<br><sub>12,-,13,10,10</sub> | 13.5<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>4,-,5,7,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>2,-,4,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.1 | 1.0 | 3.0 | 41.9 |
| Josh Hart (NYK) | 100% | 34.6<br><sub>28,35,39,36,32</sub> | 9.8<br><sub>11,0,10,15,6</sub> | 9.5 · – | 8.0<br><sub>6,8,11,7,9</sub> | 7.5 | 5.0<br><sub>2,6,10,11,8</sub> |  | 1.3<br><sub>3,0,0,1,1</sub> | 1.5 | 1.5 | 0.3 | 1.9 | 22.6 |
| Landry Shamet (NYK) | 99% | 34.1<br><sub>30,36,32,30,38</sub> | 13.1<br><sub>10,20,17,11,13</sub> |  | 2.5<br><sub>1,1,2,2,7</sub> |  | 2.0<br><sub>2,3,3,0,3</sub> |  | 2.4<br><sub>2,6,3,3,1</sub> |  | 0.9 | 0.3 | 1.1 | 17.6 |
| Mikal Bridges (NYK) | 99% | 33.6<br><sub>31,28,31,37,34</sub> | 13.1<br><sub>8,12,8,19,16</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>3,2,3,8,6</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>3,3,1,2,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>2,2,2,1,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.6 | 1.5 | 20.0 |
| Pacome Dadiet (NYK) | 67% | 18.7<br><sub>-,11,17,14,21</sub> | 6.8<br><sub>-,5,5,7,4</sub> |  | 3.0<br><sub>-,0,2,1,3</sub> |  | 1.1<br><sub>-,2,0,2,1</sub> |  | 0.9<br><sub>-,1,1,1,0</sub> |  | 0.6 | 0.2 | 0.6 | 10.9 |
| Jose Alvarado (NYK) | 88% | 18.5<br><sub>13,15,22,19,15</sub> | 7.4<br><sub>2,8,11,21,7</sub> |  | 2.2<br><sub>2,2,1,1,2</sub> |  | 2.7<br><sub>1,2,3,3,2</sub> |  | 1.1<br><sub>0,2,3,5,1</sub> |  | 0.9 | 0.2 | 1.2 | 12.3 |
| Tyler Kolek (NYK) | 97% | 15.5<br><sub>12,13,11,7,8</sub> | 5.2<br><sub>6,7,8,0,2</sub> |  | 2.2<br><sub>3,3,3,1,0</sub> |  | 3.5<br><sub>5,0,0,2,0</sub> |  | 0.6<br><sub>1,0,1,0,0</sub> |  | 0.5 | 0.1 | 0.9 | 10.8 |
| James Wiseman (NYK) | 58% | 14.5<br><sub>-,25,-,6,14</sub> | 5.3<br><sub>-,5,-,6,11</sub> |  | 4.8<br><sub>-,6,-,7,1</sub> |  | 0.7<br><sub>-,2,-,0,0</sub> |  | 0.0<br><sub>-,0,-,0,0</sub> |  | 0.2 | 0.7 | 1.1 | 10.9 |
| Jordan Clarkson (NYK) | 37% | 13.1<br><sub>-,-,-,-,-</sub> | 5.7<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.8 | 8.4 |
| Mohamed Diawara (NYK) | 63% | 12.4<br><sub>-,-,8,4,3</sub> | 4.2<br><sub>-,-,0,3,0</sub> |  | 2.1<br><sub>-,-,2,1,1</sub> |  | 1.2<br><sub>-,-,0,1,1</sub> |  | 0.5<br><sub>-,-,0,1,0</sub> |  | 0.3 | 0.1 | 0.5 | 7.5 |
| Dalton Knecht (NYK) | 52% | 10.1<br><sub>-,3,-,-,-</sub> | 3.6<br><sub>-,0,-,-,-</sub> |  | 1.8<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 5.8 |
| Jaden Akins (NYK) | 30% | 8.2<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 1.1 |
| Tyler Nickel (NYK) | 67% | 8.1<br><sub>-,-,-,9,1</sub> | 2.4<br><sub>-,-,-,5,0</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.2<br><sub>-,-,-,1,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.3 |

</details>

<details><summary>if Miles McBride plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Johnson (ATL) | 99% | 36.0<br><sub>35,34,36,30,36</sub> | 20.8<br><sub>14,16,26,12,24</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 9.1<br><sub>11,12,6,11,12</sub> | 9.5<br><sub>o 44% · u 56%</sub> | 6.0<br><sub>5,11,6,0,3</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.4<br><sub>0,1,3,0,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.6 | 3.0 | 35.9 |
| Dyson Daniels (ATL) | 99% | 35.0<br><sub>27,37,35,39,37</sub> | 11.0<br><sub>9,10,11,5,5</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 7.5<br><sub>10,10,8,14,6</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 5.6<br><sub>5,4,10,8,5</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 0.5<br><sub>0,0,1,0,1</sub> |  | 2.3 | 0.5 | 1.7 | 24.0 |
| Nickeil Alexander-Walker (ATL) | 99% | 33.9<br><sub>33,32,32,28,32</sub> | 20.0<br><sub>20,19,17,27,20</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>5,4,4,2,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.1<br><sub>4,7,3,1,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>2,3,2,6,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.5 | 2.0 | 26.4 |
| Onyeka Okongwu (ATL) | 99% | 33.6<br><sub>36,36,34,29,33</sub> | 14.4<br><sub>16,28,16,6,4</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 7.8<br><sub>11,9,7,9,9</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>0,2,1,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>3,5,2,1,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 1.0 | 1.5 | 24.7 |
| Luguentz Dort (ATL) | 99% | 27.2<br><sub>18,31,23,31,29</sub> | 10.0<br><sub>3,16,2,16,14</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>4,3,1,7,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.3<br><sub>0,0,0,1,1</sub> |  | 1.5<br><sub>0,3,0,2,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.3 | 0.9 | 14.5 |
| Aaron Wiggins (ATL) | 98% | 25.3<br><sub>24,26,34,19,21</sub> | 11.5<br><sub>7,14,19,9,11</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>3,3,2,6,0</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.8<br><sub>3,1,3,1,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>1,4,4,1,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.3 | 1.2 | 16.4 |
| Kingston Flemings (ATL) | 64% | 23.9<br><sub>-,-,-,27,25</sub> | 7.9<br><sub>-,-,-,10,2</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>-,-,-,5,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>-,-,-,6,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 0.6<br><sub>-,-,-,1,0</sub> |  | 0.7 | 0.3 | 2.0 | 14.2 |
| Corey Kispert (ATL) | 80% | 14.2<br><sub>16,17,16,19,12</sub> | 6.7<br><sub>14,8,7,18,4</sub> |  | 1.7<br><sub>3,1,3,4,0</sub> |  | 0.9<br><sub>1,2,0,3,1</sub> |  | 0.9<br><sub>3,2,1,4,0</sub> |  | 0.2 | 0.1 | 0.6 | 9.3 |
| Zuby Ejiofor (ATL) | 88% | 13.9<br><sub>12,12,14,19,15</sub> | 4.6<br><sub>4,3,5,4,3</sub> |  | 2.6<br><sub>3,3,2,4,1</sub> |  | 1.0<br><sub>0,0,2,1,2</sub> |  | 0.4<br><sub>1,1,0,0,1</sub> |  | 0.3 | 0.3 | 0.6 | 8.2 |
| RayJ Dennis (ATL) | 52% | 11.0<br><sub>10,10,13,-,-</sub> | 4.6<br><sub>6,3,8,-,-</sub> |  | 1.7<br><sub>1,3,4,-,-</sub> |  | 1.8<br><sub>3,5,2,-,-</sub> |  | 0.5<br><sub>1,1,0,-,-</sub> |  | 0.4 | 0.1 | 0.7 | 8.0 |
| Rafael Castro (ATL) | 7% | 8.6 | 3.8 |  | 1.5 |  | 0.8 |  | 0.2 |  | 0.2 | 0.2 | 0.4 | 6.1 |
| Dorian Finney-Smith (ATL) | 38% | 6.9<br><sub>-,5,3,-,-</sub> | 1.7<br><sub>-,0,0,-,-</sub> |  | 1.0<br><sub>-,2,0,-,-</sub> |  | 0.4<br><sub>-,0,1,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.1 |
| Jalen Brunson (NYK) | 99% | 38.0<br><sub>35,36,32,36,40</sub> | 28.3<br><sub>21,30,22,19,27</sub> | 25.5 · –<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>2,7,3,3,3</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 7.1<br><sub>7,5,7,5,8</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>4,6,1,2,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.2 | 3.4 | 39.0 |
| Karl-Anthony Towns (NYK) | 99% | 35.7<br><sub>33,-,29,33,34</sub> | 23.5<br><sub>22,-,30,12,19</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 14.3<br><sub>12,-,13,10,10</sub> | 13.5<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>4,-,5,7,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>2,-,4,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.2 | 1.1 | 3.2 | 42.8 |
| Landry Shamet (NYK) | 99% | 35.0<br><sub>30,36,32,30,38</sub> | 13.8<br><sub>10,20,17,11,13</sub> |  | 2.5<br><sub>1,1,2,2,7</sub> |  | 2.0<br><sub>2,3,3,0,3</sub> |  | 2.5<br><sub>2,6,3,3,1</sub> |  | 0.9 | 0.3 | 1.2 | 18.3 |
| Mikal Bridges (NYK) | 99% | 34.2<br><sub>31,28,31,37,34</sub> | 13.4<br><sub>8,12,8,19,16</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>3,2,3,8,6</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>3,3,1,2,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>2,2,2,1,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.6 | 1.5 | 20.4 |
| Jose Alvarado (NYK) | 88% | 21.3<br><sub>13,15,22,19,15</sub> | 8.1<br><sub>2,8,11,21,7</sub> |  | 2.6<br><sub>2,2,1,1,2</sub> |  | 3.4<br><sub>1,2,3,3,2</sub> |  | 1.3<br><sub>0,2,3,5,1</sub> |  | 1.0 | 0.2 | 1.2 | 14.1 |
| Miles McBride (NYK) | 100% | 20.3<br><sub>8,14,-,-,-</sub> | 7.3<br><sub>3,3,-,-,-</sub> |  | 1.5<br><sub>0,0,-,-,-</sub> |  | 1.5<br><sub>0,1,-,-,-</sub> |  | 1.3<br><sub>0,1,-,-,-</sub> |  | 0.7 | 0.2 | 0.5 | 10.3 |
| Pacome Dadiet (NYK) | 67% | 20.1<br><sub>-,11,17,14,21</sub> | 7.3<br><sub>-,5,5,7,4</sub> |  | 3.3<br><sub>-,0,2,1,3</sub> |  | 1.2<br><sub>-,2,0,2,1</sub> |  | 0.9<br><sub>-,1,1,1,0</sub> |  | 0.6 | 0.2 | 0.7 | 11.8 |
| Tyler Kolek (NYK) | 97% | 18.7<br><sub>12,13,11,7,8</sub> | 6.3<br><sub>6,7,8,0,2</sub> |  | 2.7<br><sub>3,3,3,1,0</sub> |  | 4.4<br><sub>5,0,0,2,0</sub> |  | 0.7<br><sub>1,0,1,0,0</sub> |  | 0.6 | 0.2 | 1.0 | 13.4 |
| James Wiseman (NYK) | 58% | 16.1<br><sub>-,25,-,6,14</sub> | 5.7<br><sub>-,5,-,6,11</sub> |  | 5.4<br><sub>-,6,-,7,1</sub> |  | 0.8<br><sub>-,2,-,0,0</sub> |  | 0.0<br><sub>-,0,-,0,0</sub> |  | 0.3 | 0.8 | 1.1 | 11.9 |
| Jordan Clarkson (NYK) | 37% | 15.0<br><sub>-,-,-,-,-</sub> | 6.3<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.8 | 9.4 |
| Mohamed Diawara (NYK) | 63% | 14.1<br><sub>-,-,8,4,3</sub> | 4.6<br><sub>-,-,0,3,0</sub> |  | 2.4<br><sub>-,-,2,1,1</sub> |  | 1.4<br><sub>-,-,0,1,1</sub> |  | 0.6<br><sub>-,-,0,1,0</sub> |  | 0.4 | 0.1 | 0.5 | 8.4 |
| Dalton Knecht (NYK) | 52% | 12.5<br><sub>-,3,-,-,-</sub> | 4.3<br><sub>-,0,-,-,-</sub> |  | 2.3<br><sub>-,0,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 7.2 |
| Tyler Nickel (NYK) | 67% | 9.4<br><sub>-,-,-,9,1</sub> | 2.8<br><sub>-,-,-,5,0</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.7<br><sub>-,-,-,0,0</sub> |  | 0.3<br><sub>-,-,-,1,0</sub> |  | 0.4 | 0.2 | 0.2 | 3.8 |
| Jaden Akins (NYK) | 30% | 8.9<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 1.1 |

</details>


### DEN @ TOR
Out: RJ Barrett (TOR), Kawhi Leonard (TOR), Bryce Hopkins (DEN), Cam Whitmore (DEN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 115.1–108.8 | DEN 67% | 1.49 / 3.04 | TOR +6.5 | 223.5 | TOR +2.5 covers 38%; o223.5 51% |
| Expected (weighted by chance each plays) | 114.9–111.3 | DEN 59% | 1.69 / 2.45 | TOR +3.5 | 225.5 | TOR +2.5 covers 46%; o223.5 55% |
| if Immanuel Quickley plays | 114.6–110.6 | DEN 61% | 1.63 / 2.58 | TOR +4.5 | 225.5 | TOR +2.5 covers 45%; o223.5 53% |
| if Collin Murray-Boyles plays | 114.2–109.9 | DEN 62% | 1.61 / 2.64 | TOR +4.5 | 223.5 | TOR +2.5 covers 44%; o223.5 51% |
| if Ja'Kobe Walter plays | 114.2–110.0 | DEN 62% | 1.62 / 2.60 | TOR +4.5 | 224.5 | TOR +2.5 covers 44%; o223.5 51% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Immanuel Quickley (TOR) | Questionable | 55% | 36.3 | 22.2 | 4.4 | 7.7 | 3.0 | 1.3 | 0.1 | 1.8 | 34.4 | full tables below |
| Collin Murray-Boyles (TOR) | Questionable | 55% | 29.1 | 14.7 | 6.3 | 3.0 | 0.6 | 1.2 | 1.2 | 2.0 | 24.1 | full tables below |
| Ja'Kobe Walter (TOR) | Questionable | 55% | 34.5 | 15.8 | 4.2 | 2.9 | 2.6 | 1.4 | 0.3 | 1.2 | 22.9 | full tables below |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 37.7<br><sub>38,36,45,36,35</sub> | 24.9<br><sub>21,14,45,20,36</sub> | 23.5 · –<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>7,2,5,2,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.4<br><sub>2,7,7,3,1</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>2,1,6,2,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.7 | 2.6 | 34.9 |
| Nikola Jokic | 99% | 37.7<br><sub>39,38,42,33,36</sub> | 25.7<br><sub>24,26,37,18,17</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 11.9<br><sub>8,7,18,11,9</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 9.6<br><sub>9,11,11,5,15</sub> | 9.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>3,2,1,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.5 | 0.8 | 3.7 | 47.2 |
| Christian Braun | 99% | 33.0<br><sub>35,31,38,29,32</sub> | 12.8<br><sub>15,19,21,15,20</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>5,5,8,2,8</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>3,3,3,4,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>1,3,3,3,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.5 | 1.2 | 19.7 |
| Cameron Johnson | 98% | 30.9<br><sub>26,29,36,34,28</sub> | 13.4<br><sub>8,19,16,17,14</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>5,3,2,5,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>1,6,5,3,3</sub> |  | 1.9<br><sub>0,2,4,4,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.9 | 0.3 | 1.3 | 19.4 |
| Aaron Gordon | 99% | 29.6<br><sub>31,31,33,24,28</sub> | 11.9<br><sub>13,18,18,1,8</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>8,3,8,3,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.3<br><sub>2,2,5,3,4</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>0,1,1,0,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.6 | 0.4 | 1.3 | 19.4 |
| DeMar DeRozan | 96% | 20.7<br><sub>25,22,18,17,22</sub> | 10.3<br><sub>18,15,4,9,10</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>2,2,0,5,2</sub> |  | 2.1<br><sub>2,2,1,1,0</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.2 | 1.2 | 14.3 |
| Spencer Jones | 93% | 15.9<br><sub>17,18,20,22,17</sub> | 3.4<br><sub>2,3,0,7,2</sub> | 3.5 · –<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,1,4,3,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.6<br><sub>0,1,0,1,0</sub> |  | 0.3<br><sub>0,1,0,1,0</sub> |  | 0.3 | 0.4 | 0.6 | 6.2 |
| Julian Strawther | 52% | 13.2<br><sub>-,-,-,-,15</sub> | 5.9<br><sub>-,-,-,-,5</sub> |  | 1.7<br><sub>-,-,-,-,3</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> |  | 0.7<br><sub>-,-,-,-,1</sub> |  | 0.4 | 0.1 | 0.7 | 8.4 |
| Marvin Bagley III | 99% | 11.9<br><sub>9,10,11,12,12</sub> | 5.8<br><sub>4,10,2,9,6</sub> |  | 3.5<br><sub>3,6,2,3,5</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.2<br><sub>0,2,0,1,0</sub> |  | 0.3 | 0.5 | 0.7 | 9.8 |
| Trevon Brazile | 98% | 11.4<br><sub>11,11,15,12,4</sub> | 3.3<br><sub>0,4,8,0,0</sub> |  | 2.7<br><sub>6,4,0,3,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.2<br><sub>0,0,2,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 6.3 |
| Tyus Jones | 76% | 7.5<br><sub>9,14,8,12,-</sub> | 1.8<br><sub>0,5,0,2,-</sub> |  | 0.7<br><sub>0,3,0,2,-</sub> |  | 1.1<br><sub>0,4,1,1,-</sub> |  | 0.1<br><sub>0,1,0,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.6 |
| Ryan Nembhard | 52% | 7.1<br><sub>-,-,-,-,10</sub> | 2.7<br><sub>-,-,-,-,2</sub> |  | 1.7<br><sub>-,-,-,-,0</sub> |  | 0.9<br><sub>-,-,-,-,3</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.3 |
| Zeke Nnaji | 36% | 6.3<br><sub>-,-,-,3,-</sub> | 1.9<br><sub>-,-,-,1,-</sub> |  | 1.4<br><sub>-,-,-,1,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.3 | 3.6 |
| Alpha Diallo | 38% | 5.8<br><sub>-,-,-,3,-</sub> | 1.9<br><sub>-,-,-,2,-</sub> |  | 1.0<br><sub>-,-,-,1,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.3 |

</details>

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Scottie Barnes | 98% | 37.5<br><sub>34,-,37,38,36</sub> | 29.8<br><sub>20,-,29,31,34</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 7.3<br><sub>4,-,5,5,1</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 7.8<br><sub>2,-,5,8,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>1,-,0,2,2</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.5 | 1.4 | 3.5 | 44.9 |
| Allen Graves | 99% | 33.4<br><sub>13,31,33,31,33</sub> | 12.7<br><sub>3,9,20,7,9</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 6.4<br><sub>2,4,10,2,9</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>1,0,1,0,1</sub> |  | 1.8<br><sub>1,1,2,2,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.6 | 1.1 | 20.8 |
| Jakob Poeltl | 96% | 32.2<br><sub>18,29,32,28,35</sub> | 15.0<br><sub>3,8,10,15,17</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 9.8<br><sub>6,9,9,10,9</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 3.4<br><sub>1,5,3,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.0 | 1.9 | 28.1 |
| Jamal Shead | 99% | 30.9<br><sub>20,24,15,26,18</sub> | 12.7<br><sub>7,15,0,11,4</sub> |  | 2.5<br><sub>0,1,1,2,2</sub> |  | 8.7<br><sub>6,6,4,6,7</sub> |  | 1.6<br><sub>1,1,0,3,0</sub> |  | 1.1 | 0.3 | 2.5 | 23.8 |
| Jamison Battle | 99% | 30.7<br><sub>7,33,20,13,23</sub> | 16.8<br><sub>0,19,10,13,9</sub> |  | 4.0<br><sub>1,5,5,2,3</sub> |  | 1.2<br><sub>0,0,0,0,0</sub> |  | 3.0<br><sub>0,5,2,3,1</sub> |  | 0.6 | 0.2 | 1.1 | 22.0 |
| Alijah Martin | 97% | 25.9<br><sub>8,17,16,8,7</sub> | 10.3<br><sub>0,2,0,0,5</sub> |  | 3.8<br><sub>2,2,2,2,0</sub> |  | 2.0<br><sub>0,0,1,0,0</sub> |  | 1.2<br><sub>0,0,0,0,1</sub> |  | 1.0 | 0.4 | 1.6 | 16.0 |
| Trayce Jackson-Davis | 58% | 18.4<br><sub>-,17,16,5,-</sub> | 7.2<br><sub>-,3,8,0,-</sub> |  | 6.0<br><sub>-,7,2,2,-</sub> |  | 1.4<br><sub>-,1,1,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 1.0 | 0.8 | 0.8 | 14.5 |
| Kyle Anderson | 47% | 17.7<br><sub>-,4,-,-,-</sub> | 5.5<br><sub>-,0,-,-,-</sub> |  | 3.2<br><sub>-,0,-,-,-</sub> |  | 3.5<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.8 | 0.5 | 0.9 | 12.2 |
| Malachi Smith | 67% | 17.1<br><sub>-,8,5,-,-</sub> | 6.0<br><sub>-,0,2,-,-</sub> |  | 2.5<br><sub>-,1,0,-,-</sub> |  | 2.5<br><sub>-,3,1,-,-</sub> |  | 0.6<br><sub>-,0,0,-,-</sub> |  | 0.7 | 0.2 | 0.7 | 11.0 |
| Jaden Bradley | 38% | 16.1<br><sub>-,-,-,-,-</sub> | 5.7<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.3 | 1.0 | 10.6 |

</details>

<details><summary>if Immanuel Quickley plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic (DEN) | 99% | 37.7<br><sub>39,38,42,33,36</sub> | 25.7<br><sub>24,26,37,18,17</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 11.9<br><sub>8,7,18,11,9</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 9.6<br><sub>9,11,11,5,15</sub> | 9.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>3,2,1,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.4 | 0.8 | 3.7 | 47.2 |
| Jamal Murray (DEN) | 99% | 37.7<br><sub>38,36,45,36,35</sub> | 24.8<br><sub>21,14,45,20,36</sub> | 23.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>7,2,5,2,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.4<br><sub>2,7,7,3,1</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>2,1,6,2,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.7 | 2.6 | 34.7 |
| Christian Braun (DEN) | 99% | 33.0<br><sub>35,31,38,29,32</sub> | 12.8<br><sub>15,19,21,15,20</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>5,5,8,2,8</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>3,3,3,4,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>1,3,3,3,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.4 | 1.2 | 19.7 |
| Cameron Johnson (DEN) | 98% | 30.9<br><sub>26,29,36,34,28</sub> | 13.4<br><sub>8,19,16,17,14</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>5,3,2,5,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>1,6,5,3,3</sub> |  | 1.9<br><sub>0,2,4,4,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.3 | 1.3 | 19.4 |
| Aaron Gordon (DEN) | 99% | 29.7<br><sub>31,31,33,24,28</sub> | 12.0<br><sub>13,18,18,1,8</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>8,3,8,3,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.3<br><sub>2,2,5,3,4</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>0,1,1,0,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.6 | 0.4 | 1.3 | 19.5 |
| DeMar DeRozan (DEN) | 96% | 20.7<br><sub>25,22,18,17,22</sub> | 10.2<br><sub>18,15,4,9,10</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>2,2,0,5,2</sub> |  | 2.1<br><sub>2,2,1,1,0</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.2 | 1.2 | 14.3 |
| Spencer Jones (DEN) | 93% | 15.9<br><sub>17,18,20,22,17</sub> | 3.4<br><sub>2,3,0,7,2</sub> | 3.5 · –<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,1,4,3,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.6<br><sub>0,1,0,1,0</sub> |  | 0.3<br><sub>0,1,0,1,0</sub> |  | 0.3 | 0.4 | 0.6 | 6.2 |
| Julian Strawther (DEN) | 52% | 13.3<br><sub>-,-,-,-,15</sub> | 5.9<br><sub>-,-,-,-,5</sub> |  | 1.7<br><sub>-,-,-,-,3</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> |  | 0.7<br><sub>-,-,-,-,1</sub> |  | 0.4 | 0.1 | 0.7 | 8.4 |
| Marvin Bagley III (DEN) | 99% | 11.9<br><sub>9,10,11,12,12</sub> | 5.8<br><sub>4,10,2,9,6</sub> |  | 3.5<br><sub>3,6,2,3,5</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.2<br><sub>0,2,0,1,0</sub> |  | 0.3 | 0.4 | 0.7 | 9.8 |
| Trevon Brazile (DEN) | 98% | 11.3<br><sub>11,11,15,12,4</sub> | 3.3<br><sub>0,4,8,0,0</sub> |  | 2.7<br><sub>6,4,0,3,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.2<br><sub>0,0,2,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 6.3 |
| Tyus Jones (DEN) | 76% | 7.6<br><sub>9,14,8,12,-</sub> | 1.8<br><sub>0,5,0,2,-</sub> |  | 0.7<br><sub>0,3,0,2,-</sub> |  | 1.1<br><sub>0,4,1,1,-</sub> |  | 0.1<br><sub>0,1,0,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.6 |
| Ryan Nembhard (DEN) | 52% | 7.0<br><sub>-,-,-,-,10</sub> | 2.6<br><sub>-,-,-,-,2</sub> |  | 1.7<br><sub>-,-,-,-,0</sub> |  | 0.9<br><sub>-,-,-,-,3</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.2 |
| Zeke Nnaji (DEN) | 36% | 6.3<br><sub>-,-,-,3,-</sub> | 1.9<br><sub>-,-,-,1,-</sub> |  | 1.4<br><sub>-,-,-,1,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.3 | 3.6 |
| Alpha Diallo (DEN) | 38% | 5.8<br><sub>-,-,-,3,-</sub> | 1.9<br><sub>-,-,-,2,-</sub> |  | 1.0<br><sub>-,-,-,1,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.3 |
| Scottie Barnes (TOR) | 98% | 38.1<br><sub>34,-,37,38,36</sub> | 27.4<br><sub>20,-,29,31,34</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 7.2<br><sub>4,-,5,5,1</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 7.3<br><sub>2,-,5,8,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>1,-,0,2,2</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.5 | 1.3 | 3.4 | 41.9 |
| Immanuel Quickley (TOR) | 100% | 36.3<br><sub>34,34,33,32,38</sub> | 22.2<br><sub>14,24,18,13,24</sub> | 18.5 · – | 4.4<br><sub>1,3,3,3,10</sub> | 3.5 | 7.7<br><sub>7,5,10,6,14</sub> | 7.5 | 3.0<br><sub>2,4,3,2,4</sub> | 2.5 | 1.3 | 0.1 | 1.8 | 34.4 |
| Allen Graves (TOR) | 99% | 32.2<br><sub>13,31,33,31,33</sub> | 10.8<br><sub>3,9,20,7,9</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>2,4,10,2,9</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>1,0,1,0,1</sub> |  | 1.7<br><sub>1,1,2,2,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.5 | 1.0 | 18.4 |
| Jakob Poeltl (TOR) | 96% | 31.6<br><sub>18,29,32,28,35</sub> | 13.9<br><sub>3,8,10,15,17</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 9.3<br><sub>6,9,9,10,9</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>1,5,3,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 0.9 | 1.5 | 26.2 |
| Jamison Battle (TOR) | 99% | 28.4<br><sub>7,33,20,13,23</sub> | 13.7<br><sub>0,19,10,13,9</sub> |  | 3.6<br><sub>1,5,5,2,3</sub> |  | 1.0<br><sub>0,0,0,0,0</sub> |  | 2.5<br><sub>0,5,2,3,1</sub> |  | 0.6 | 0.2 | 0.8 | 18.3 |
| Jamal Shead (TOR) | 99% | 28.3<br><sub>20,24,15,26,18</sub> | 10.8<br><sub>7,15,0,11,4</sub> |  | 2.0<br><sub>0,1,1,2,2</sub> |  | 7.4<br><sub>6,6,4,6,7</sub> |  | 1.4<br><sub>1,1,0,3,0</sub> |  | 1.1 | 0.2 | 1.9 | 20.2 |
| Alijah Martin (TOR) | 97% | 17.8<br><sub>8,17,16,8,7</sub> | 6.4<br><sub>0,2,0,0,5</sub> |  | 2.5<br><sub>2,2,2,2,0</sub> |  | 1.2<br><sub>0,0,1,0,0</sub> |  | 0.7<br><sub>0,0,0,0,1</sub> |  | 0.7 | 0.3 | 0.9 | 10.1 |
| Trayce Jackson-Davis (TOR) | 58% | 15.5<br><sub>-,17,16,5,-</sub> | 5.5<br><sub>-,3,8,0,-</sub> |  | 4.9<br><sub>-,7,2,2,-</sub> |  | 1.0<br><sub>-,1,1,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.9 | 0.7 | 0.6 | 11.5 |
| Kyle Anderson (TOR) | 47% | 14.5<br><sub>-,4,-,-,-</sub> | 4.2<br><sub>-,0,-,-,-</sub> |  | 2.5<br><sub>-,0,-,-,-</sub> |  | 2.5<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.7 | 0.5 | 0.6 | 9.1 |
| Malachi Smith (TOR) | 67% | 13.0<br><sub>-,8,5,-,-</sub> | 4.3<br><sub>-,0,2,-,-</sub> |  | 1.9<br><sub>-,1,0,-,-</sub> |  | 1.7<br><sub>-,3,1,-,-</sub> |  | 0.4<br><sub>-,0,0,-,-</sub> |  | 0.5 | 0.2 | 0.5 | 7.9 |
| Jaden Bradley (TOR) | 38% | 10.9<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.6 | 6.9 |

</details>

<details><summary>if Ja'Kobe Walter plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray (DEN) | 99% | 37.8<br><sub>38,36,45,36,35</sub> | 24.8<br><sub>21,14,45,20,36</sub> | 23.5 · –<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>7,2,5,2,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.3<br><sub>2,7,7,3,1</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>2,1,6,2,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.7 | 2.6 | 34.7 |
| Nikola Jokic (DEN) | 99% | 37.6<br><sub>39,38,42,33,36</sub> | 25.7<br><sub>24,26,37,18,17</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 11.9<br><sub>8,7,18,11,9</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 9.6<br><sub>9,11,11,5,15</sub> | 9.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>3,2,1,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.4 | 0.8 | 3.7 | 47.2 |
| Christian Braun (DEN) | 99% | 33.0<br><sub>35,31,38,29,32</sub> | 12.6<br><sub>15,19,21,15,20</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>5,5,8,2,8</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>3,3,3,4,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>1,3,3,3,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.4 | 1.2 | 19.6 |
| Cameron Johnson (DEN) | 98% | 30.9<br><sub>26,29,36,34,28</sub> | 13.4<br><sub>8,19,16,17,14</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>5,3,2,5,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>1,6,5,3,3</sub> |  | 1.9<br><sub>0,2,4,4,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.9 | 0.3 | 1.3 | 19.4 |
| Aaron Gordon (DEN) | 99% | 29.6<br><sub>31,31,33,24,28</sub> | 11.9<br><sub>13,18,18,1,8</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>8,3,8,3,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.3<br><sub>2,2,5,3,4</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>0,1,1,0,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.6 | 0.4 | 1.3 | 19.4 |
| DeMar DeRozan (DEN) | 96% | 20.6<br><sub>25,22,18,17,22</sub> | 10.2<br><sub>18,15,4,9,10</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>2,2,0,5,2</sub> |  | 2.1<br><sub>2,2,1,1,0</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.2 | 1.2 | 14.3 |
| Spencer Jones (DEN) | 93% | 15.8<br><sub>17,18,20,22,17</sub> | 3.4<br><sub>2,3,0,7,2</sub> | 3.5 · –<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,1,4,3,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.6<br><sub>0,1,0,1,0</sub> |  | 0.3<br><sub>0,1,0,1,0</sub> |  | 0.3 | 0.4 | 0.6 | 6.2 |
| Julian Strawther (DEN) | 52% | 13.2<br><sub>-,-,-,-,15</sub> | 5.9<br><sub>-,-,-,-,5</sub> |  | 1.7<br><sub>-,-,-,-,3</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> |  | 0.7<br><sub>-,-,-,-,1</sub> |  | 0.4 | 0.1 | 0.7 | 8.3 |
| Marvin Bagley III (DEN) | 99% | 12.0<br><sub>9,10,11,12,12</sub> | 5.8<br><sub>4,10,2,9,6</sub> |  | 3.5<br><sub>3,6,2,3,5</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.2<br><sub>0,2,0,1,0</sub> |  | 0.3 | 0.4 | 0.7 | 9.8 |
| Trevon Brazile (DEN) | 98% | 11.4<br><sub>11,11,15,12,4</sub> | 3.3<br><sub>0,4,8,0,0</sub> |  | 2.7<br><sub>6,4,0,3,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.2<br><sub>0,0,2,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 6.3 |
| Tyus Jones (DEN) | 76% | 7.6<br><sub>9,14,8,12,-</sub> | 1.8<br><sub>0,5,0,2,-</sub> |  | 0.7<br><sub>0,3,0,2,-</sub> |  | 1.1<br><sub>0,4,1,1,-</sub> |  | 0.1<br><sub>0,1,0,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.6 |
| Ryan Nembhard (DEN) | 52% | 7.0<br><sub>-,-,-,-,10</sub> | 2.6<br><sub>-,-,-,-,2</sub> |  | 1.7<br><sub>-,-,-,-,0</sub> |  | 0.9<br><sub>-,-,-,-,3</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.2 |
| Zeke Nnaji (DEN) | 36% | 6.3<br><sub>-,-,-,3,-</sub> | 1.9<br><sub>-,-,-,1,-</sub> |  | 1.4<br><sub>-,-,-,1,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.3 | 3.6 |
| Alpha Diallo (DEN) | 38% | 5.9<br><sub>-,-,-,3,-</sub> | 1.9<br><sub>-,-,-,2,-</sub> |  | 0.9<br><sub>-,-,-,1,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.3 |
| Scottie Barnes (TOR) | 98% | 37.8<br><sub>34,-,37,38,36</sub> | 28.3<br><sub>20,-,29,31,34</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 7.2<br><sub>4,-,5,5,1</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 7.7<br><sub>2,-,5,8,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>1,-,0,2,2</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.5 | 1.4 | 3.5 | 43.2 |
| Ja'Kobe Walter (TOR) | 100% | 34.5<br><sub>33,38,33,36,24</sub> | 15.8<br><sub>25,18,8,15,3</sub> | 12.5 · – | 4.2<br><sub>1,7,3,6,3</sub> | 3.5 | 2.9<br><sub>2,6,3,2,3</sub> |  | 2.6<br><sub>7,3,2,2,0</sub> | 2.5 | 1.4 | 0.3 | 1.2 | 22.9 |
| Allen Graves (TOR) | 99% | 32.2<br><sub>13,31,33,31,33</sub> | 11.4<br><sub>3,9,20,7,9</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>2,4,10,2,9</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>1,0,1,0,1</sub> |  | 1.7<br><sub>1,1,2,2,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.5 | 1.0 | 19.0 |
| Jakob Poeltl (TOR) | 96% | 31.3<br><sub>18,29,32,28,35</sub> | 13.8<br><sub>3,8,10,15,17</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 9.4<br><sub>6,9,9,10,9</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>1,5,3,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.0 | 1.6 | 26.3 |
| Jamison Battle (TOR) | 99% | 28.2<br><sub>7,33,20,13,23</sub> | 14.2<br><sub>0,19,10,13,9</sub> |  | 3.6<br><sub>1,5,5,2,3</sub> |  | 1.0<br><sub>0,0,0,0,0</sub> |  | 2.5<br><sub>0,5,2,3,1</sub> |  | 0.6 | 0.2 | 0.8 | 18.9 |
| Jamal Shead (TOR) | 99% | 28.2<br><sub>20,24,15,26,18</sub> | 11.0<br><sub>7,15,0,11,4</sub> |  | 2.1<br><sub>0,1,1,2,2</sub> |  | 7.7<br><sub>6,6,4,6,7</sub> |  | 1.4<br><sub>1,1,0,3,0</sub> |  | 1.1 | 0.2 | 2.1 | 20.8 |
| Alijah Martin (TOR) | 97% | 18.2<br><sub>8,17,16,8,7</sub> | 7.0<br><sub>0,2,0,0,5</sub> |  | 2.6<br><sub>2,2,2,2,0</sub> |  | 1.3<br><sub>0,0,1,0,0</sub> |  | 0.8<br><sub>0,0,0,0,1</sub> |  | 0.7 | 0.3 | 1.0 | 10.9 |
| Trayce Jackson-Davis (TOR) | 58% | 15.7<br><sub>-,17,16,5,-</sub> | 5.7<br><sub>-,3,8,0,-</sub> |  | 5.0<br><sub>-,7,2,2,-</sub> |  | 1.1<br><sub>-,1,1,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.9 | 0.7 | 0.6 | 11.9 |
| Kyle Anderson (TOR) | 47% | 14.7<br><sub>-,4,-,-,-</sub> | 4.5<br><sub>-,0,-,-,-</sub> |  | 2.6<br><sub>-,0,-,-,-</sub> |  | 2.7<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.7 | 0.5 | 0.7 | 9.8 |
| Malachi Smith (TOR) | 67% | 13.1<br><sub>-,8,5,-,-</sub> | 4.6<br><sub>-,0,2,-,-</sub> |  | 1.9<br><sub>-,1,0,-,-</sub> |  | 1.9<br><sub>-,3,1,-,-</sub> |  | 0.4<br><sub>-,0,0,-,-</sub> |  | 0.5 | 0.2 | 0.5 | 8.3 |
| Jaden Bradley (TOR) | 38% | 10.3<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.6 | 6.8 |

</details>

<details><summary>if Collin Murray-Boyles plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic (DEN) | 99% | 37.7<br><sub>39,38,42,33,36</sub> | 25.6<br><sub>24,26,37,18,17</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 11.9<br><sub>8,7,18,11,9</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 9.6<br><sub>9,11,11,5,15</sub> | 9.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>3,2,1,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.4 | 0.8 | 3.7 | 47.1 |
| Jamal Murray (DEN) | 99% | 37.7<br><sub>38,36,45,36,35</sub> | 24.8<br><sub>21,14,45,20,36</sub> | 23.5 · –<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>7,2,5,2,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.3<br><sub>2,7,7,3,1</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>2,1,6,2,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.7 | 2.6 | 34.7 |
| Christian Braun (DEN) | 99% | 33.0<br><sub>35,31,38,29,32</sub> | 12.7<br><sub>15,19,21,15,20</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>5,5,8,2,8</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>3,3,3,4,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>1,3,3,3,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.4 | 1.2 | 19.6 |
| Cameron Johnson (DEN) | 98% | 30.9<br><sub>26,29,36,34,28</sub> | 13.4<br><sub>8,19,16,17,14</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>5,3,2,5,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>1,6,5,3,3</sub> |  | 1.9<br><sub>0,2,4,4,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.9 | 0.3 | 1.3 | 19.4 |
| Aaron Gordon (DEN) | 99% | 29.6<br><sub>31,31,33,24,28</sub> | 11.9<br><sub>13,18,18,1,8</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>8,3,8,3,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.3<br><sub>2,2,5,3,4</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>0,1,1,0,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.6 | 0.4 | 1.3 | 19.4 |
| DeMar DeRozan (DEN) | 96% | 20.6<br><sub>25,22,18,17,22</sub> | 10.2<br><sub>18,15,4,9,10</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>2,2,0,5,2</sub> |  | 2.1<br><sub>2,2,1,1,0</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.2 | 1.2 | 14.2 |
| Spencer Jones (DEN) | 93% | 15.9<br><sub>17,18,20,22,17</sub> | 3.4<br><sub>2,3,0,7,2</sub> | 3.5 · –<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,1,4,3,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.6<br><sub>0,1,0,1,0</sub> |  | 0.3<br><sub>0,1,0,1,0</sub> |  | 0.3 | 0.4 | 0.6 | 6.2 |
| Julian Strawther (DEN) | 52% | 13.0<br><sub>-,-,-,-,15</sub> | 5.8<br><sub>-,-,-,-,5</sub> |  | 1.7<br><sub>-,-,-,-,3</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> |  | 0.7<br><sub>-,-,-,-,1</sub> |  | 0.4 | 0.1 | 0.7 | 8.2 |
| Marvin Bagley III (DEN) | 99% | 12.0<br><sub>9,10,11,12,12</sub> | 5.8<br><sub>4,10,2,9,6</sub> |  | 3.5<br><sub>3,6,2,3,5</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.2<br><sub>0,2,0,1,0</sub> |  | 0.3 | 0.4 | 0.7 | 9.8 |
| Trevon Brazile (DEN) | 98% | 11.4<br><sub>11,11,15,12,4</sub> | 3.3<br><sub>0,4,8,0,0</sub> |  | 2.7<br><sub>6,4,0,3,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.2<br><sub>0,0,2,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 6.3 |
| Tyus Jones (DEN) | 76% | 7.5<br><sub>9,14,8,12,-</sub> | 1.7<br><sub>0,5,0,2,-</sub> |  | 0.7<br><sub>0,3,0,2,-</sub> |  | 1.1<br><sub>0,4,1,1,-</sub> |  | 0.1<br><sub>0,1,0,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.6 |
| Ryan Nembhard (DEN) | 52% | 7.1<br><sub>-,-,-,-,10</sub> | 2.7<br><sub>-,-,-,-,2</sub> |  | 1.7<br><sub>-,-,-,-,0</sub> |  | 1.0<br><sub>-,-,-,-,3</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.4 |
| Zeke Nnaji (DEN) | 36% | 6.3<br><sub>-,-,-,3,-</sub> | 2.0<br><sub>-,-,-,1,-</sub> |  | 1.4<br><sub>-,-,-,1,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.3 | 3.7 |
| Alpha Diallo (DEN) | 38% | 5.8<br><sub>-,-,-,3,-</sub> | 1.9<br><sub>-,-,-,2,-</sub> |  | 0.9<br><sub>-,-,-,1,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.3 |
| Scottie Barnes (TOR) | 98% | 37.8<br><sub>34,-,37,38,36</sub> | 28.2<br><sub>20,-,29,31,34</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 7.2<br><sub>4,-,5,5,1</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 7.8<br><sub>2,-,5,8,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>1,-,0,2,2</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.5 | 1.5 | 3.6 | 43.1 |
| Allen Graves (TOR) | 99% | 32.4<br><sub>13,31,33,31,33</sub> | 11.5<br><sub>3,9,20,7,9</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>2,4,10,2,9</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>1,0,1,0,1</sub> |  | 1.7<br><sub>1,1,2,2,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.6 | 1.1 | 19.0 |
| Jakob Poeltl (TOR) | 96% | 31.3<br><sub>18,29,32,28,35</sub> | 13.8<br><sub>3,8,10,15,17</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 9.5<br><sub>6,9,9,10,9</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>1,5,3,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.0 | 1.6 | 26.5 |
| Jamal Shead (TOR) | 99% | 29.5<br><sub>20,24,15,26,18</sub> | 11.7<br><sub>7,15,0,11,4</sub> |  | 2.1<br><sub>0,1,1,2,2</sub> |  | 8.1<br><sub>6,6,4,6,7</sub> |  | 1.5<br><sub>1,1,0,3,0</sub> |  | 1.1 | 0.2 | 2.3 | 21.9 |
| Collin Murray-Boyles (TOR) | 100% | 29.1<br><sub>33,5,-,24,25</sub> | 14.7<br><sub>8,1,-,6,19</sub> |  | 6.3<br><sub>1,2,-,10,7</sub> |  | 3.0<br><sub>3,1,-,1,1</sub> |  | 0.6<br><sub>0,0,-,0,1</sub> |  | 1.2 | 1.2 | 2.0 | 24.1 |
| Jamison Battle (TOR) | 99% | 28.8<br><sub>7,33,20,13,23</sub> | 14.5<br><sub>0,19,10,13,9</sub> |  | 3.7<br><sub>1,5,5,2,3</sub> |  | 1.1<br><sub>0,0,0,0,0</sub> |  | 2.6<br><sub>0,5,2,3,1</sub> |  | 0.6 | 0.2 | 0.9 | 19.2 |
| Alijah Martin (TOR) | 97% | 21.3<br><sub>8,17,16,8,7</sub> | 8.2<br><sub>0,2,0,0,5</sub> |  | 3.0<br><sub>2,2,2,2,0</sub> |  | 1.6<br><sub>0,0,1,0,0</sub> |  | 0.9<br><sub>0,0,0,0,1</sub> |  | 0.8 | 0.3 | 1.2 | 12.8 |
| Trayce Jackson-Davis (TOR) | 58% | 14.8<br><sub>-,17,16,5,-</sub> | 5.4<br><sub>-,3,8,0,-</sub> |  | 4.6<br><sub>-,7,2,2,-</sub> |  | 1.0<br><sub>-,1,1,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.8 | 0.7 | 0.6 | 11.1 |
| Kyle Anderson (TOR) | 47% | 14.1<br><sub>-,4,-,-,-</sub> | 4.3<br><sub>-,0,-,-,-</sub> |  | 2.4<br><sub>-,0,-,-,-</sub> |  | 2.5<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.7 | 0.4 | 0.6 | 9.2 |
| Jaden Bradley (TOR) | 38% | 13.6<br><sub>-,-,-,-,-</sub> | 4.5<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.8 | 8.7 |
| Malachi Smith (TOR) | 67% | 13.0<br><sub>-,8,5,-,-</sub> | 4.5<br><sub>-,0,2,-,-</sub> |  | 1.8<br><sub>-,1,0,-,-</sub> |  | 1.8<br><sub>-,3,1,-,-</sub> |  | 0.4<br><sub>-,0,0,-,-</sub> |  | 0.5 | 0.2 | 0.5 | 8.1 |

</details>


### NOP @ POR
Out: Vit Krejci (POR), Damian Lillard (POR), Shaedon Sharpe (POR), Chris Youngblood (POR), Dejounte Murray (NOP), Jaron Pierre Jr. (NOP)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 108.1–117.1 | NOP 26% | 3.86 / 1.35 | POR -9.5 | 225.5 | POR -10.5 covers 46%; o228.5 43% |
| Expected (weighted by chance each plays) | 108.4–117.6 | NOP 26% | 3.85 / 1.35 | POR -9.5 | 225.5 | POR -10.5 covers 47%; o228.5 45% |
| if Ja Morant plays | 108.1–117.1 | NOP 26% | 3.86 / 1.35 | POR -9.5 | 225.5 | POR -10.5 covers 46%; o228.5 43% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bennedict Mathurin (NOP) | Questionable | 55% | 11.2 | 5.0 | 1.8 | 0.9 | 0.3 | 0.3 | 0.1 | 0.7 | 7.7 | small |
| Ja Morant (POR) | Questionable | 55% | 24.9 | 15.7 | 2.9 | 7.2 | 1.3 | 1.0 | 0.3 | 3.1 | 25.8 | full tables below |

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trey Murphy III | 98% | 32.1<br><sub>-,29,-,35,34</sub> | 15.7<br><sub>-,17,-,9,25</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>-,4,-,9,2</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>-,1,-,2,0</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>-,3,-,1,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.4 | 0.4 | 1.5 | 23.3 |
| Zion Williamson | 88% | 31.1<br><sub>32,37,-,40,31</sub> | 20.0<br><sub>24,22,-,25,25</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>7,6,-,4,7</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.9<br><sub>1,7,-,0,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.2<br><sub>0,0,-,0,0</sub> |  | 1.4 | 0.6 | 2.3 | 28.3 |
| Saddiq Bey | 99% | 30.9<br><sub>42,37,32,40,25</sub> | 14.7<br><sub>10,21,2,21,8</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>8,6,5,4,6</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>6,3,2,3,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.8<br><sub>2,4,0,2,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.2 | 1.0 | 21.8 |
| Jeremiah Fears | 99% | 30.8<br><sub>31,38,34,40,28</sub> | 16.6<br><sub>16,22,29,7,11</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>5,7,5,7,1</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>4,5,4,11,4</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 1.3<br><sub>2,3,2,0,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.4 | 0.5 | 3.0 | 26.2 |
| Herbert Jones | 99% | 25.7<br><sub>32,33,25,21,34</sub> | 7.6<br><sub>9,14,2,7,7</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>1,2,4,3,6</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 2.1<br><sub>3,3,2,4,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.0<br><sub>3,4,0,1,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.3 | 0.4 | 1.4 | 12.6 |
| Jordan Poole | 91% | 23.1<br><sub>30,13,31,27,23</sub> | 12.0<br><sub>22,6,25,28,16</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>1,0,3,0,5</sub> |  | 2.9<br><sub>5,1,2,3,2</sub> |  | 1.8<br><sub>3,2,3,6,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.3 | 1.7 | 16.8 |
| Yves Missi | 98% | 22.7<br><sub>17,23,35,22,31</sub> | 6.6<br><sub>4,4,9,4,2</sub> | 6.5 · –<br><sub>o 44% · u 56%</sub> | 7.1<br><sub>5,7,13,8,12</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>2,0,1,0,4</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.3 | 1.1 | 15.3 |
| Derik Queen | 99% | 20.4<br><sub>19,18,35,21,16</sub> | 10.3<br><sub>9,11,15,11,11</sub> |  | 6.1<br><sub>5,7,15,9,8</sub> |  | 2.2<br><sub>0,3,0,2,2</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.7 | 1.9 | 18.7 |
| Trendon Watford | 86% | 15.4<br><sub>-,-,-,-,18</sub> | 5.5<br><sub>-,-,-,-,0</sub> |  | 3.1<br><sub>-,-,-,-,6</sub> |  | 1.5<br><sub>-,-,-,-,3</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.4 | 1.0 | 10.1 |
| Karlo Matkovic | 76% | 11.4<br><sub>10,8,15,13,-</sub> | 4.0<br><sub>0,0,3,5,-</sub> |  | 2.6<br><sub>2,2,3,4,-</sub> |  | 0.6<br><sub>0,0,0,1,-</sub> |  | 0.3<br><sub>0,0,1,1,-</sub> |  | 0.4 | 0.5 | 0.5 | 7.2 |
| DeAndre Jordan | 35% | 9.1<br><sub>10,-,-,-,-</sub> | 2.8<br><sub>8,-,-,-,-</sub> |  | 3.3<br><sub>2,-,-,-,-</sub> |  | 0.6<br><sub>1,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.5 | 6.7 |
| Bryce McGowens | 63% | 8.2<br><sub>-,-,-,6,-</sub> | 2.9<br><sub>-,-,-,2,-</sub> |  | 0.9<br><sub>-,-,-,1,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.3 |
| AJ Johnson | 48% | 6.3<br><sub>-,-,8,-,-</sub> | 2.5<br><sub>-,-,0,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.7 |

</details>

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija | 86% | 34.6<br><sub>-,36,30,36,37</sub> | 28.3<br><sub>-,20,31,33,26</sub> | 25.5 · –<br><sub>o 52% · u 48%</sub> | 7.2<br><sub>-,9,3,12,7</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 7.8<br><sub>-,5,7,7,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>-,2,5,5,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.7 | 3.8 | 43.2 |
| Jrue Holiday | 99% | 33.3<br><sub>31,31,28,32,34</sub> | 18.1<br><sub>22,13,18,11,12</sub> |  | 4.7<br><sub>2,9,2,6,4</sub> |  | 7.3<br><sub>7,7,5,7,6</sub> |  | 2.8<br><sub>2,1,4,3,2</sub> |  | 1.2 | 0.2 | 2.9 | 30.0 |
| Toumani Camara | 99% | 32.6<br><sub>37,35,29,31,31</sub> | 13.9<br><sub>18,6,5,8,20</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>6,5,5,4,8</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>4,0,3,2,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 2.3<br><sub>4,1,1,1,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.6 | 1.5 | 21.2 |
| Sidy Cissoko | 99% | 30.6<br><sub>31,23,24,30,30</sub> | 10.4<br><sub>13,11,5,16,4</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>5,2,4,4,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>3,1,0,2,2</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.6<br><sub>1,3,1,4,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.5 | 1.4 | 17.1 |
| Scoot Henderson | 99% | 30.2<br><sub>35,23,26,23,31</sub> | 17.5<br><sub>27,3,17,10,18</sub> |  | 3.1<br><sub>7,1,3,5,6</sub> |  | 4.1<br><sub>3,1,3,1,7</sub> |  | 2.3<br><sub>5,0,3,1,2</sub> |  | 0.9 | 0.3 | 2.8 | 24.7 |
| Donovan Clingan | 99% | 29.2<br><sub>26,31,29,21,31</sub> | 14.6<br><sub>7,22,15,5,10</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 13.0<br><sub>13,13,18,8,12</sub> | 11.5<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>2,4,5,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>0,3,1,0,1</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.6 | 2.6 | 1.5 | 30.5 |
| Robert Williams III | 99% | 19.3<br><sub>-,17,16,21,16</sub> | 7.7<br><sub>-,4,6,4,12</sub> |  | 7.8<br><sub>-,3,6,3,8</sub> |  | 1.5<br><sub>-,0,1,0,0</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.6 | 1.6 | 0.9 | 16.9 |
| Jayson Kent | 91% | 17.1<br><sub>17,3,14,6,15</sub> | 6.1<br><sub>2,0,9,0,3</sub> |  | 2.2<br><sub>1,1,2,3,2</sub> |  | 0.9<br><sub>2,0,1,0,0</sub> |  | 0.9<br><sub>0,0,3,0,1</sub> |  | 0.6 | 0.2 | 0.7 | 9.3 |
| Micah Potter | 58% | 11.6<br><sub>-,-,3,-,13</sub> | 5.6<br><sub>-,-,0,-,11</sub> |  | 3.3<br><sub>-,-,0,-,4</sub> |  | 0.7<br><sub>-,-,0,-,0</sub> |  | 0.6<br><sub>-,-,0,-,2</sub> |  | 0.3 | 0.3 | 0.6 | 9.6 |
| Branden Carlson | 76% | 10.0<br><sub>10,9,6,-,1</sub> | 2.8<br><sub>0,2,0,-,0</sub> |  | 2.4<br><sub>1,1,3,-,0</sub> |  | 0.5<br><sub>0,0,0,-,0</sub> |  | 0.2<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.5 | 0.5 | 5.7 |
| John Tonje | 63% | 7.6<br><sub>6,-,3,-,1</sub> | 2.8<br><sub>0,-,2,-,0</sub> |  | 1.7<br><sub>3,-,0,-,0</sub> |  | 0.8<br><sub>0,-,1,-,0</sub> |  | 0.2<br><sub>0,-,0,-,0</sub> |  | 0.4 | 0.1 | 0.4 | 5.3 |

</details>

<details><summary>if Ja Morant plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trey Murphy III (NOP) | 98% | 32.1<br><sub>-,29,-,35,34</sub> | 15.7<br><sub>-,17,-,9,25</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>-,4,-,9,2</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>-,1,-,2,0</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>-,3,-,1,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.4 | 0.4 | 1.5 | 23.4 |
| Zion Williamson (NOP) | 88% | 31.1<br><sub>32,37,-,40,31</sub> | 20.0<br><sub>24,22,-,25,25</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>7,6,-,4,7</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.9<br><sub>1,7,-,0,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.2<br><sub>0,0,-,0,0</sub> |  | 1.3 | 0.6 | 2.2 | 28.3 |
| Saddiq Bey (NOP) | 99% | 30.8<br><sub>42,37,32,40,25</sub> | 14.7<br><sub>10,21,2,21,8</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>8,6,5,4,6</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>6,3,2,3,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.8<br><sub>2,4,0,2,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.2 | 1.0 | 21.8 |
| Jeremiah Fears (NOP) | 99% | 30.8<br><sub>31,38,34,40,28</sub> | 16.7<br><sub>16,22,29,7,11</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>5,7,5,7,1</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>4,5,4,11,4</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 1.3<br><sub>2,3,2,0,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.4 | 0.5 | 3.0 | 26.2 |
| Herbert Jones (NOP) | 99% | 25.8<br><sub>32,33,25,21,34</sub> | 7.7<br><sub>9,14,2,7,7</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 2.8<br><sub>1,2,4,3,6</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 2.1<br><sub>3,3,2,4,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.0<br><sub>3,4,0,1,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.3 | 0.4 | 1.4 | 12.6 |
| Jordan Poole (NOP) | 91% | 23.0<br><sub>30,13,31,27,23</sub> | 11.9<br><sub>22,6,25,28,16</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>1,0,3,0,5</sub> |  | 2.9<br><sub>5,1,2,3,2</sub> |  | 1.8<br><sub>3,2,3,6,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.3 | 1.7 | 16.7 |
| Yves Missi (NOP) | 98% | 22.8<br><sub>17,23,35,22,31</sub> | 6.7<br><sub>4,4,9,4,2</sub> | 6.5 · –<br><sub>o 44% · u 56%</sub> | 7.1<br><sub>5,7,13,8,12</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>2,0,1,0,4</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.3 | 1.1 | 15.3 |
| Derik Queen (NOP) | 99% | 20.4<br><sub>19,18,35,21,16</sub> | 10.3<br><sub>9,11,15,11,11</sub> |  | 6.1<br><sub>5,7,15,9,8</sub> |  | 2.2<br><sub>0,3,0,2,2</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.7 | 1.9 | 18.6 |
| Trendon Watford (NOP) | 86% | 15.3<br><sub>-,-,-,-,18</sub> | 5.5<br><sub>-,-,-,-,0</sub> |  | 3.0<br><sub>-,-,-,-,6</sub> |  | 1.5<br><sub>-,-,-,-,3</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.4 | 1.0 | 10.0 |
| Karlo Matkovic (NOP) | 76% | 11.4<br><sub>10,8,15,13,-</sub> | 4.0<br><sub>0,0,3,5,-</sub> |  | 2.6<br><sub>2,2,3,4,-</sub> |  | 0.6<br><sub>0,0,0,1,-</sub> |  | 0.3<br><sub>0,0,1,1,-</sub> |  | 0.4 | 0.5 | 0.5 | 7.2 |
| DeAndre Jordan (NOP) | 35% | 9.1<br><sub>10,-,-,-,-</sub> | 2.7<br><sub>8,-,-,-,-</sub> |  | 3.3<br><sub>2,-,-,-,-</sub> |  | 0.6<br><sub>1,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.5 | 6.7 |
| Bryce McGowens (NOP) | 63% | 8.3<br><sub>-,-,-,6,-</sub> | 2.9<br><sub>-,-,-,2,-</sub> |  | 0.9<br><sub>-,-,-,1,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.3 |
| AJ Johnson (NOP) | 48% | 6.3<br><sub>-,-,8,-,-</sub> | 2.4<br><sub>-,-,0,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.7 |
| Deni Avdija (POR) | 86% | 34.6<br><sub>-,36,30,36,37</sub> | 26.4<br><sub>-,20,31,33,26</sub> | 25.5 · –<br><sub>o 52% · u 48%</sub> | 7.1<br><sub>-,9,3,12,7</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 7.8<br><sub>-,5,7,7,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>-,2,5,5,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.7 | 3.8 | 41.3 |
| Jrue Holiday (POR) | 99% | 33.4<br><sub>31,31,28,32,34</sub> | 16.9<br><sub>22,13,18,11,12</sub> |  | 4.7<br><sub>2,9,2,6,4</sub> |  | 7.3<br><sub>7,7,5,7,6</sub> |  | 2.8<br><sub>2,1,4,3,2</sub> |  | 1.2 | 0.2 | 2.9 | 28.9 |
| Toumani Camara (POR) | 99% | 32.6<br><sub>37,35,29,31,31</sub> | 13.1<br><sub>18,6,5,8,20</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>6,5,5,4,8</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>4,0,3,2,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 2.2<br><sub>4,1,1,1,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.7 | 1.5 | 20.4 |
| Sidy Cissoko (POR) | 99% | 30.5<br><sub>31,23,24,30,30</sub> | 9.8<br><sub>13,11,5,16,4</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>5,2,4,4,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>3,1,0,2,2</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.5<br><sub>1,3,1,4,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.5 | 1.4 | 16.4 |
| Scoot Henderson (POR) | 99% | 30.2<br><sub>35,23,26,23,31</sub> | 16.4<br><sub>27,3,17,10,18</sub> |  | 3.1<br><sub>7,1,3,5,6</sub> |  | 4.0<br><sub>3,1,3,1,7</sub> |  | 2.3<br><sub>5,0,3,1,2</sub> |  | 0.9 | 0.3 | 2.8 | 23.5 |
| Donovan Clingan (POR) | 99% | 29.2<br><sub>26,31,29,21,31</sub> | 13.6<br><sub>7,22,15,5,10</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 13.0<br><sub>13,13,18,8,12</sub> | 11.5<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>2,4,5,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>0,3,1,0,1</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.6 | 2.6 | 1.5 | 29.4 |
| Ja Morant (POR) | 100% | 24.9<br><sub>-,-,-,-,-</sub> | 15.7<br><sub>-,-,-,-,-</sub> | 14.5 · – | 2.9<br><sub>-,-,-,-,-</sub> | 2.5 | 7.2<br><sub>-,-,-,-,-</sub> | 5.5 | 1.3<br><sub>-,-,-,-,-</sub> | 1.5 | 1.0 | 0.3 | 3.1 | 25.8 |
| Robert Williams III (POR) | 99% | 19.4<br><sub>-,17,16,21,16</sub> | 7.2<br><sub>-,4,6,4,12</sub> |  | 7.8<br><sub>-,3,6,3,8</sub> |  | 1.5<br><sub>-,0,1,0,0</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.6 | 1.6 | 0.9 | 16.5 |
| Jayson Kent (POR) | 91% | 17.2<br><sub>17,3,14,6,15</sub> | 5.8<br><sub>2,0,9,0,3</sub> |  | 2.2<br><sub>1,1,2,3,2</sub> |  | 0.9<br><sub>2,0,1,0,0</sub> |  | 0.9<br><sub>0,0,3,0,1</sub> |  | 0.7 | 0.2 | 0.7 | 8.9 |
| Micah Potter (POR) | 58% | 11.6<br><sub>-,-,3,-,13</sub> | 5.2<br><sub>-,-,0,-,11</sub> |  | 3.3<br><sub>-,-,0,-,4</sub> |  | 0.7<br><sub>-,-,0,-,0</sub> |  | 0.6<br><sub>-,-,0,-,2</sub> |  | 0.3 | 0.3 | 0.6 | 9.2 |
| Branden Carlson (POR) | 76% | 10.0<br><sub>10,9,6,-,1</sub> | 2.6<br><sub>0,2,0,-,0</sub> |  | 2.4<br><sub>1,1,3,-,0</sub> |  | 0.5<br><sub>0,0,0,-,0</sub> |  | 0.2<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.5 | 0.5 | 5.5 |
| John Tonje (POR) | 63% | 7.6<br><sub>6,-,3,-,1</sub> | 2.6<br><sub>0,-,2,-,0</sub> |  | 1.6<br><sub>3,-,0,-,0</sub> |  | 0.8<br><sub>0,-,1,-,0</sub> |  | 0.2<br><sub>0,-,0,-,0</sub> |  | 0.4 | 0.1 | 0.4 | 5.1 |

</details>


### LAC @ GSW
Out: Jimmy Butler III (GSW), Stephen Curry (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW), Bradley Beal (LAC)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 108.9–111.6 | LAC 42% | 2.37 / 1.73 | GSW -2.5 | 220.5 | GSW -3.5 covers 48%; o215.5 60% |
| Expected (weighted by chance each plays) | 108.7–112.0 | LAC 41% | 2.45 / 1.69 | GSW -3.5 | 220.5 | GSW -3.5 covers 50%; o215.5 61% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Yanic Konan Niederhauser (LAC) | Questionable | 55% | 11.1 | 3.4 | 2.8 | 0.5 | 0.1 | 0.4 | 0.5 | 0.6 | 6.6 | small |
| Gui Santos (GSW) | Questionable | 55% | 16.2 | 7.6 | 3.3 | 1.7 | 0.7 | 0.6 | 0.2 | 1.1 | 12.6 | small |

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland | 99% | 32.7<br><sub>35,32,34,29,32</sub> | 19.9<br><sub>23,16,26,12,19</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>0,1,1,3,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 7.0<br><sub>5,2,8,4,9</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>3,2,4,2,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.2 | 3.6 | 29.5 |
| Rui Hachimura | 99% | 31.0<br><sub>32,29,29,37,38</sub> | 14.4<br><sub>17,19,19,14,14</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>7,8,3,12,7</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>2,1,3,5,4</sub> |  | 2.0<br><sub>2,4,2,1,4</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.8 | 0.4 | 1.4 | 21.4 |
| Brandon Ingram | 98% | 29.8<br><sub>-,-,27,26,32</sub> | 17.9<br><sub>-,-,16,18,15</sub> | 19.5 · –<br><sub>o 46% · u 54%</sub> | 5.1<br><sub>-,-,7,5,5</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 3.4<br><sub>-,-,4,4,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.3<br><sub>-,-,0,2,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.5 | 2.4 | 26.4 |
| Derrick Jones Jr. | 99% | 26.2<br><sub>27,26,23,23,29</sub> | 9.1<br><sub>8,4,7,4,12</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>2,7,4,2,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>1,1,3,1,0</sub> |  | 1.1<br><sub>0,1,1,0,1</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 1.0 | 0.7 | 1.0 | 14.2 |
| Brook Lopez | 99% | 24.6<br><sub>27,25,21,18,28</sub> | 12.2<br><sub>23,21,3,6,17</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>3,6,4,3,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>4,0,1,1,1</sub> |  | 1.4<br><sub>5,1,1,1,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.6 | 1.0 | 1.1 | 18.7 |
| Max Strus | 98% | 23.1<br><sub>32,29,26,21,23</sub> | 8.4<br><sub>18,5,8,0,9</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>5,6,0,6,6</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>4,3,2,0,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>5,1,1,0,3</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.7 | 0.1 | 1.1 | 14.6 |
| Kris Dunn | 99% | 22.5<br><sub>20,19,23,22,22</sub> | 6.1<br><sub>6,3,9,12,2</sub> |  | 3.3<br><sub>2,4,5,6,7</sub> |  | 3.6<br><sub>2,5,4,4,4</sub> |  | 0.6<br><sub>1,1,0,0,0</sub> |  | 1.5 | 0.3 | 1.2 | 13.0 |
| Keaton Wagler | 99% | 17.8<br><sub>17,19,17,21,14</sub> | 8.0<br><sub>7,7,2,12,5</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>5,7,1,2,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>2,3,2,0,0</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.9<br><sub>1,1,0,0,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.6 | 0.1 | 1.5 | 12.7 |
| Isaiah Jackson | 98% | 13.2<br><sub>9,4,18,7,10</sub> | 5.8<br><sub>6,0,6,4,9</sub> |  | 3.9<br><sub>4,0,6,1,5</sub> |  | 1.1<br><sub>2,0,2,0,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.7 | 0.8 | 10.8 |
| Kobe Sanders | 98% | 11.6<br><sub>14,19,12,5,3</sub> | 4.3<br><sub>0,9,6,0,0</sub> |  | 1.3<br><sub>1,3,0,0,0</sub> |  | 1.1<br><sub>1,1,0,0,0</sub> |  | 0.5<br><sub>0,3,2,0,0</sub> |  | 0.5 | 0.1 | 0.6 | 6.8 |
| Gradey Dick | 64% | 9.5<br><sub>13,16,-,5,-</sub> | 3.9<br><sub>2,6,-,2,-</sub> |  | 1.5<br><sub>2,5,-,2,-</sub> |  | 0.5<br><sub>1,2,-,0,-</sub> |  | 0.3<br><sub>0,0,-,0,-</sub> |  | 0.4 | 0.1 | 0.5 | 6.0 |
| Baba Miller | 71% | 7.6<br><sub>1,3,1,5,-</sub> | 3.6<br><sub>0,1,0,9,-</sub> |  | 1.2<br><sub>0,0,0,1,-</sub> |  | 0.9<br><sub>0,1,0,1,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.8 |
| Jalen Pickett | 52% | 6.1<br><sub>1,-,-,-,-</sub> | 2.2<br><sub>0,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.0 |
| Blake Wesley | 52% | 6.0<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 3.9 |

</details>

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 98% | 34.1<br><sub>29,32,38,32,35</sub> | 17.9<br><sub>10,15,18,13,16</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>3,3,7,2,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 4.3<br><sub>4,2,2,6,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.4<br><sub>0,0,4,3,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.3 | 1.9 | 27.5 |
| Yaxel Lendeborg | 99% | 32.8<br><sub>30,33,34,31,30</sub> | 19.4<br><sub>13,11,12,15,18</sub> | 20.5 · –<br><sub>o 46% · u 54%</sub> | 7.5<br><sub>5,8,8,8,7</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 3.8<br><sub>4,7,3,2,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>0,1,1,0,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.8 | 2.9 | 30.7 |
| Draymond Green | 98% | 27.1<br><sub>23,-,27,26,27</sub> | 6.5<br><sub>3,-,9,6,3</sub> | 4.5 · –<br><sub>o 57% · u 43%</sub> | 5.2<br><sub>1,-,6,4,5</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 5.9<br><sub>2,-,3,11,2</sub> | 5.5<br><sub>o 44% · u 55%</sub> | 0.8<br><sub>1,-,3,2,0</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 1.0 | 0.7 | 2.3 | 17.5 |
| De'Anthony Melton | 99% | 26.1<br><sub>19,25,27,27,27</sub> | 12.7<br><sub>0,9,2,24,17</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>2,1,3,4,7</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 3.6<br><sub>2,5,7,7,3</sub> | 3.5<br><sub>o 42% · u 57%</sub> | 2.1<br><sub>0,1,0,8,5</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.6 | 0.4 | 2.1 | 20.3 |
| Will Richard | 99% | 21.0<br><sub>27,27,17,17,22</sub> | 6.8<br><sub>20,15,3,3,2</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>0,5,2,2,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>3,0,2,1,2</sub> |  | 0.8<br><sub>1,1,1,1,0</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.1 | 0.2 | 0.8 | 10.6 |
| Charles Bassey | 98% | 20.5<br><sub>22,25,26,22,23</sub> | 10.3<br><sub>10,16,13,10,12</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 7.7<br><sub>8,13,9,7,5</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 1.1<br><sub>0,1,3,1,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.4 | 19.1 |
| Al Horford | 99% | 18.1<br><sub>-,17,18,13,20</sub> | 6.1<br><sub>-,3,7,2,6</sub> |  | 4.0<br><sub>-,2,3,2,9</sub> |  | 2.1<br><sub>-,2,2,2,4</sub> |  | 0.8<br><sub>-,0,1,0,2</sub> |  | 0.5 | 0.8 | 0.6 | 12.1 |
| Brandon Williams | 91% | 16.8<br><sub>-,-,-,13,13</sub> | 10.7<br><sub>-,-,-,14,6</sub> |  | 2.1<br><sub>-,-,-,2,2</sub> |  | 2.8<br><sub>-,-,-,3,2</sub> |  | 0.6<br><sub>-,-,-,0,1</sub> |  | 0.7 | 0.3 | 1.5 | 15.7 |
| Georges Niang | 98% | 16.8<br><sub>14,15,8,19,14</sub> | 7.1<br><sub>11,5,0,11,0</sub> |  | 2.5<br><sub>1,2,1,3,0</sub> |  | 1.1<br><sub>1,0,0,2,0</sub> |  | 1.1<br><sub>2,1,0,3,0</sub> |  | 0.3 | 0.1 | 0.8 | 10.6 |
| Gary Payton II | 91% | 16.5<br><sub>16,24,13,17,17</sub> | 7.0<br><sub>8,2,8,9,7</sub> |  | 3.0<br><sub>8,1,1,3,3</sub> |  | 1.3<br><sub>2,1,0,1,2</sub> |  | 0.5<br><sub>2,0,0,1,1</sub> |  | 1.0 | 0.2 | 0.8 | 11.3 |
| LJ Cryer | 76% | 11.6<br><sub>19,12,11,-,2</sub> | 5.7<br><sub>9,9,3,-,2</sub> |  | 1.1<br><sub>0,0,0,-,0</sub> |  | 1.3<br><sub>2,1,2,-,0</sub> |  | 0.9<br><sub>3,1,1,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 8.1 |
| Graham Ike | 72% | 9.7<br><sub>15,4,-,-,-</sub> | 4.3<br><sub>2,5,-,-,-</sub> |  | 2.3<br><sub>2,0,-,-,-</sub> |  | 1.0<br><sub>2,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.3 | 0.4 | 0.6 | 7.6 |
| Malevy Leons | 63% | 7.8<br><sub>7,4,-,-,2</sub> | 2.2<br><sub>2,0,-,-,0</sub> |  | 1.5<br><sub>1,2,-,-,0</sub> |  | 0.5<br><sub>0,1,-,-,0</sub> |  | 0.1<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 4.2 |

</details>


### MIN @ SAC
Out: Jonathan Mogbo (SAC), Maxime Raynaud (SAC), Ben Simmons (SAC), LaMelo Ball (MIN), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 118.5–110.1 | MIN 72% | 1.39 / 3.58 | SAC +8.5 | 228.5 | SAC +9.5 covers 53%; o220.5 66% |
| Expected (weighted by chance each plays) | 118.9–110.0 | MIN 73% | 1.36 / 3.75 | SAC +8.5 | 228.5 | SAC +9.5 covers 52%; o220.5 66% |
| if Rudy Gobert plays | 119.6–109.2 | MIN 77% | 1.30 / 4.30 | SAC +10.5 | 228.5 | SAC +9.5 covers 47%; o220.5 67% |
| if Zach LaVine plays | 118.5–110.6 | MIN 71% | 1.41 / 3.45 | SAC +7.5 | 228.5 | SAC +9.5 covers 55%; o220.5 67% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Rudy Gobert (MIN) | Questionable | 55% | 32.6 | 10.8 | 11.3 | 2.2 | 0.0 | 1.0 | 1.1 | 1.5 | 24.4 | full tables below |
| Zach LaVine (SAC) | Questionable | 55% | 31.3 | 17.3 | 3.4 | 2.6 | 2.1 | 0.9 | 0.3 | 2.1 | 23.3 | full tables below |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 99% | 35.3<br><sub>32,34,30,35,37</sub> | 22.8<br><sub>6,19,23,16,27</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>4,2,3,3,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>4,2,5,4,8</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.5<br><sub>2,1,4,4,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.4 | 0.3 | 2.7 | 32.5 |
| Jaden McDaniels | 99% | 35.2<br><sub>39,36,34,37,29</sub> | 21.4<br><sub>17,25,34,32,13</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 6.5<br><sub>3,5,10,10,8</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 4.0<br><sub>1,4,6,5,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>4,1,4,4,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.4 | 0.8 | 2.0 | 31.9 |
| Jonathan Kuminga | 91% | 34.7<br><sub>35,37,26,32,40</sub> | 18.2<br><sub>23,16,15,7,19</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>3,4,5,5,6</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 3.2<br><sub>3,2,4,1,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>2,2,1,0,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.6 | 2.2 | 27.7 |
| Terrence Shannon Jr. | 98% | 30.1<br><sub>21,26,24,20,30</sub> | 18.4<br><sub>10,15,17,8,14</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>4,5,1,2,6</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.8<br><sub>3,2,5,3,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>0,3,2,0,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.1 | 1.7 | 26.0 |
| Bones Hyland | 99% | 28.2<br><sub>15,16,16,17,28</sub> | 17.4<br><sub>6,7,14,9,16</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>1,0,2,1,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>1,4,6,2,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>1,1,4,1,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.4 | 1.5 | 25.6 |
| Trey Lyles | 99% | 26.8<br><sub>16,12,24,23,23</sub> | 9.0<br><sub>8,3,9,9,5</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 6.0<br><sub>6,3,3,10,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>1,1,2,1,2</sub> |  | 1.3<br><sub>2,1,0,3,1</sub> |  | 0.9 | 0.3 | 0.8 | 16.8 |
| Joan Beringer | 98% | 21.2<br><sub>13,16,19,16,13</sub> | 7.2<br><sub>5,0,0,4,2</sub> |  | 7.3<br><sub>3,4,4,5,4</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.7 | 0.8 | 15.1 |
| Zyon Pullin | 52% | 13.3<br><sub>-,-,2,-,5</sub> | 4.8<br><sub>-,-,4,-,0</sub> |  | 1.8<br><sub>-,-,2,-,0</sub> |  | 1.7<br><sub>-,-,1,-,0</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.6 | 0.1 | 0.6 | 8.2 |
| Cody Williams | 48% | 11.3<br><sub>-,-,2,-,-</sub> | 0.2<br><sub>-,-,0,-,-</sub> |  | 1.5<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 2.1 |
| Isaiah Evans | 38% | 10.1<br><sub>-,-,2,-,-</sub> | 5.1<br><sub>-,-,2,-,-</sub> |  | 1.9<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 7.6 |
| Johni Broome | 38% | 8.9<br><sub>-,-,2,-,-</sub> | 3.1<br><sub>-,-,0,-,-</sub> |  | 2.2<br><sub>-,-,1,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.2 | 0.4 | 6.0 |

</details>

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 37.6<br><sub>35,36,40,33,37</sub> | 25.1<br><sub>36,18,21,12,22</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>4,1,6,1,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 7.7<br><sub>6,12,8,4,9</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>6,2,2,0,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.3 | 4.0 | 36.5 |
| De'Andre Hunter | 91% | 36.6<br><sub>35,37,41,38,39</sub> | 16.1<br><sub>7,30,20,15,15</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>1,6,6,7,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>4,2,2,8,3</sub> |  | 1.9<br><sub>1,5,2,1,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.3 | 1.8 | 23.8 |
| Keegan Murray | 98% | 36.3<br><sub>31,40,40,39,42</sub> | 14.2<br><sub>12,13,15,14,18</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>7,7,12,2,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>3,4,0,1,2</sub> |  | 1.5<br><sub>0,2,0,2,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0 | 1.1 | 1.3 | 21.6 |
| Domantas Sabonis | 99% | 34.0<br><sub>24,38,32,30,37</sub> | 16.7<br><sub>8,19,15,20,27</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 12.6<br><sub>13,16,17,12,10</sub> | 12.5<br><sub>o 46% · u 54%</sub> | 5.6<br><sub>8,1,4,8,6</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 0.4<br><sub>0,1,0,0,1</sub> |  | 0.8 | 0.3 | 3.0 | 34.9 |
| Precious Achiuwa | 98% | 21.1<br><sub>8,-,22,10,17</sub> | 9.2<br><sub>0,-,5,9,11</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 5.6<br><sub>0,-,7,3,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>0,-,1,0,2</sub> |  | 0.3<br><sub>0,-,0,0,1</sub> |  | 0.8 | 0.8 | 1.1 | 15.8 |
| Emanuel Sharp | 99% | 20.2<br><sub>14,10,16,13,25</sub> | 6.9<br><sub>6,3,3,0,9</sub> |  | 1.7<br><sub>2,0,0,1,2</sub> |  | 1.2<br><sub>1,1,0,2,3</sub> |  | 1.1<br><sub>1,1,1,0,3</sub> |  | 0.8 | 0.2 | 0.7 | 9.8 |
| Leaky Black | 91% | 17.9<br><sub>17,19,4,13,20</sub> | 4.3<br><sub>3,0,2,3,3</sub> |  | 2.7<br><sub>0,3,0,3,4</sub> |  | 1.2<br><sub>2,1,0,3,2</sub> |  | 0.5<br><sub>1,0,0,1,1</sub> |  | 0.9 | 0.5 | 0.5 | 8.3 |
| Malik Monk | 99% | 17.8<br><sub>20,12,10,16,13</sub> | 10.0<br><sub>8,2,3,15,5</sub> |  | 1.8<br><sub>1,0,0,3,0</sub> |  | 3.3<br><sub>2,3,1,4,4</sub> |  | 1.2<br><sub>2,0,0,4,0</sub> |  | 0.5 | 0.3 | 1.4 | 15.1 |
| Dylan Cardwell | 98% | 14.0<br><sub>12,10,6,11,9</sub> | 4.1<br><sub>6,0,0,0,0</sub> |  | 5.0<br><sub>4,4,1,7,3</sub> |  | 1.1<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 0.7 | 10.2 |
| Daeqwon Plowden | 58% | 10.9<br><sub>4,-,-,1,-</sub> | 4.0<br><sub>3,-,-,1,-</sub> |  | 1.2<br><sub>0,-,-,0,-</sub> |  | 0.5<br><sub>0,-,-,0,-</sub> |  | 0.5<br><sub>1,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.8 |
| Alex Karaban | 63% | 9.4<br><sub>4,-,-,1,2</sub> | 1.8<br><sub>0,-,-,0,0</sub> |  | 1.4<br><sub>1,-,-,0,1</sub> |  | 0.5<br><sub>0,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 3.6 |
| Gabe Vincent | 64% | 9.2<br><sub>-,-,-,3,-</sub> | 2.9<br><sub>-,-,-,0,-</sub> |  | 0.9<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.5 |
| Mason Plumlee | 36% | 7.3<br><sub>4,-,-,-,-</sub> | 2.0<br><sub>0,-,-,-,-</sub> |  | 2.4<br><sub>2,-,-,-,-</sub> |  | 0.7<br><sub>1,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 5.1 |

</details>

<details><summary>if Rudy Gobert plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu (MIN) | 99% | 35.4<br><sub>32,34,30,35,37</sub> | 22.7<br><sub>6,19,23,16,27</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>4,2,3,3,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>4,2,5,4,8</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.4<br><sub>2,1,4,4,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.4 | 0.3 | 2.5 | 32.3 |
| Jaden McDaniels (MIN) | 99% | 35.0<br><sub>39,36,34,37,29</sub> | 20.9<br><sub>17,25,34,32,13</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 6.2<br><sub>3,5,10,10,8</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 3.9<br><sub>1,4,6,5,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>4,1,4,4,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.4 | 0.8 | 1.9 | 30.9 |
| Jonathan Kuminga (MIN) | 91% | 34.0<br><sub>35,37,26,32,40</sub> | 17.3<br><sub>23,16,15,7,19</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>3,4,5,5,6</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>3,2,4,1,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>2,2,1,0,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.6 | 2.0 | 26.4 |
| Rudy Gobert (MIN) | 100% | 32.6<br><sub>35,32,27,32,35</sub> | 10.8<br><sub>9,7,7,9,13</sub> | 9.5 · – | 11.3<br><sub>7,11,6,7,5</sub> | 10.5 | 2.2<br><sub>0,2,3,0,6</sub> | 2.5 | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.1 | 1.5 | 24.4 |
| Terrence Shannon Jr. (MIN) | 98% | 28.6<br><sub>21,26,24,20,30</sub> | 17.2<br><sub>10,15,17,8,14</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>4,5,1,2,6</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.7<br><sub>3,2,5,3,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>0,3,2,0,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.7 | 0.1 | 1.6 | 24.5 |
| Bones Hyland (MIN) | 99% | 25.6<br><sub>15,16,16,17,28</sub> | 15.7<br><sub>6,7,14,9,16</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>1,0,2,1,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>1,4,6,2,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>1,1,4,1,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.3 | 1.6 | 23.2 |
| Trey Lyles (MIN) | 99% | 23.2<br><sub>16,12,24,23,23</sub> | 7.9<br><sub>8,3,9,9,5</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>6,3,3,10,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>1,1,2,1,2</sub> |  | 1.1<br><sub>2,1,0,3,1</sub> |  | 0.7 | 0.3 | 0.8 | 14.4 |
| Joan Beringer (MIN) | 98% | 17.5<br><sub>13,16,19,16,13</sub> | 5.9<br><sub>5,0,0,4,2</sub> |  | 6.0<br><sub>3,4,4,5,4</sub> |  | 0.5<br><sub>0,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.4 | 0.7 | 12.3 |
| Zyon Pullin (MIN) | 52% | 9.5<br><sub>-,-,2,-,5</sub> | 3.5<br><sub>-,-,4,-,0</sub> |  | 1.3<br><sub>-,-,2,-,0</sub> |  | 1.3<br><sub>-,-,1,-,0</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.4 | 0.0 | 0.5 | 6.1 |
| Cody Williams (MIN) | 48% | 8.2<br><sub>-,-,2,-,-</sub> | 0.1<br><sub>-,-,0,-,-</sub> |  | 1.1<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 1.5 |
| Isaiah Evans (MIN) | 38% | 7.3<br><sub>-,-,2,-,-</sub> | 3.7<br><sub>-,-,2,-,-</sub> |  | 1.4<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 5.5 |
| Johni Broome (MIN) | 38% | 6.8<br><sub>-,-,2,-,-</sub> | 2.5<br><sub>-,-,0,-,-</sub> |  | 1.8<br><sub>-,-,1,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.2 | 0.3 | 4.9 |
| Darius Acuff Jr. (SAC) | 99% | 37.6<br><sub>35,36,40,33,37</sub> | 25.0<br><sub>36,18,21,12,22</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>4,1,6,1,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 7.6<br><sub>6,12,8,4,9</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>6,2,2,0,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.3 | 4.0 | 36.4 |
| De'Andre Hunter (SAC) | 91% | 36.6<br><sub>35,37,41,38,39</sub> | 15.9<br><sub>7,30,20,15,15</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>1,6,6,7,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>4,2,2,8,3</sub> |  | 1.9<br><sub>1,5,2,1,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.3 | 1.8 | 23.6 |
| Keegan Murray (SAC) | 98% | 36.3<br><sub>31,40,40,39,42</sub> | 14.1<br><sub>12,13,15,14,18</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 5.6<br><sub>7,7,12,2,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>3,4,0,1,2</sub> |  | 1.5<br><sub>0,2,0,2,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0 | 1.1 | 1.3 | 21.5 |
| Domantas Sabonis (SAC) | 99% | 34.0<br><sub>24,38,32,30,37</sub> | 16.8<br><sub>8,19,15,20,27</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 12.6<br><sub>13,16,17,12,10</sub> | 12.5<br><sub>o 46% · u 54%</sub> | 5.6<br><sub>8,1,4,8,6</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 0.4<br><sub>0,1,0,0,1</sub> |  | 0.8 | 0.3 | 3.0 | 35.0 |
| Precious Achiuwa (SAC) | 98% | 21.2<br><sub>8,-,22,10,17</sub> | 9.1<br><sub>0,-,5,9,11</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 5.6<br><sub>0,-,7,3,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>0,-,1,0,2</sub> |  | 0.3<br><sub>0,-,0,0,1</sub> |  | 0.8 | 0.8 | 1.1 | 15.8 |
| Emanuel Sharp (SAC) | 99% | 20.2<br><sub>14,10,16,13,25</sub> | 6.9<br><sub>6,3,3,0,9</sub> |  | 1.7<br><sub>2,0,0,1,2</sub> |  | 1.2<br><sub>1,1,0,2,3</sub> |  | 1.1<br><sub>1,1,1,0,3</sub> |  | 0.8 | 0.2 | 0.7 | 9.8 |
| Malik Monk (SAC) | 99% | 17.8<br><sub>20,12,10,16,13</sub> | 10.0<br><sub>8,2,3,15,5</sub> |  | 1.8<br><sub>1,0,0,3,0</sub> |  | 3.3<br><sub>2,3,1,4,4</sub> |  | 1.2<br><sub>2,0,0,4,0</sub> |  | 0.5 | 0.3 | 1.4 | 15.1 |
| Leaky Black (SAC) | 91% | 17.7<br><sub>17,19,4,13,20</sub> | 4.3<br><sub>3,0,2,3,3</sub> |  | 2.7<br><sub>0,3,0,3,4</sub> |  | 1.2<br><sub>2,1,0,3,2</sub> |  | 0.5<br><sub>1,0,0,1,1</sub> |  | 0.9 | 0.5 | 0.5 | 8.3 |
| Dylan Cardwell (SAC) | 98% | 13.9<br><sub>12,10,6,11,9</sub> | 4.0<br><sub>6,0,0,0,0</sub> |  | 5.0<br><sub>4,4,1,7,3</sub> |  | 1.1<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 0.7 | 10.2 |
| Daeqwon Plowden (SAC) | 58% | 10.9<br><sub>4,-,-,1,-</sub> | 4.1<br><sub>3,-,-,1,-</sub> |  | 1.2<br><sub>0,-,-,0,-</sub> |  | 0.5<br><sub>0,-,-,0,-</sub> |  | 0.5<br><sub>1,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.8 |
| Alex Karaban (SAC) | 63% | 9.4<br><sub>4,-,-,1,2</sub> | 1.7<br><sub>0,-,-,0,0</sub> |  | 1.4<br><sub>1,-,-,0,1</sub> |  | 0.5<br><sub>0,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 3.5 |
| Gabe Vincent (SAC) | 64% | 9.3<br><sub>-,-,-,3,-</sub> | 2.9<br><sub>-,-,-,0,-</sub> |  | 0.9<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.6 |
| Mason Plumlee (SAC) | 36% | 7.4<br><sub>4,-,-,-,-</sub> | 2.1<br><sub>0,-,-,-,-</sub> |  | 2.5<br><sub>2,-,-,-,-</sub> |  | 0.7<br><sub>1,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.5 | 5.3 |

</details>

<details><summary>if Zach LaVine plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu (MIN) | 99% | 35.3<br><sub>32,34,30,35,37</sub> | 22.8<br><sub>6,19,23,16,27</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>4,2,3,3,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>4,2,5,4,8</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.5<br><sub>2,1,4,4,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.4 | 0.3 | 2.7 | 32.4 |
| Jaden McDaniels (MIN) | 99% | 35.2<br><sub>39,36,34,37,29</sub> | 21.4<br><sub>17,25,34,32,13</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 6.5<br><sub>3,5,10,10,8</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 4.0<br><sub>1,4,6,5,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>4,1,4,4,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.4 | 0.8 | 2.0 | 31.9 |
| Jonathan Kuminga (MIN) | 91% | 34.8<br><sub>35,37,26,32,40</sub> | 18.3<br><sub>23,16,15,7,19</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>3,4,5,5,6</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 3.2<br><sub>3,2,4,1,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>2,2,1,0,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.6 | 2.2 | 27.8 |
| Terrence Shannon Jr. (MIN) | 98% | 30.1<br><sub>21,26,24,20,30</sub> | 18.4<br><sub>10,15,17,8,14</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>4,5,1,2,6</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>3,2,5,3,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>0,3,2,0,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.1 | 1.7 | 26.0 |
| Bones Hyland (MIN) | 99% | 28.2<br><sub>15,16,16,17,28</sub> | 17.4<br><sub>6,7,14,9,16</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>1,0,2,1,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 5.1<br><sub>1,4,6,2,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>1,1,4,1,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.4 | 1.5 | 25.5 |
| Trey Lyles (MIN) | 99% | 26.9<br><sub>16,12,24,23,23</sub> | 9.1<br><sub>8,3,9,9,5</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 6.0<br><sub>6,3,3,10,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>1,1,2,1,2</sub> |  | 1.3<br><sub>2,1,0,3,1</sub> |  | 0.9 | 0.3 | 0.9 | 16.9 |
| Joan Beringer (MIN) | 98% | 21.2<br><sub>13,16,19,16,13</sub> | 7.1<br><sub>5,0,0,4,2</sub> |  | 7.3<br><sub>3,4,4,5,4</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.7 | 0.8 | 15.0 |
| Zyon Pullin (MIN) | 52% | 13.4<br><sub>-,-,2,-,5</sub> | 4.8<br><sub>-,-,4,-,0</sub> |  | 1.7<br><sub>-,-,2,-,0</sub> |  | 1.7<br><sub>-,-,1,-,0</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.6 | 0.1 | 0.6 | 8.2 |
| Cody Williams (MIN) | 48% | 11.2<br><sub>-,-,2,-,-</sub> | 0.2<br><sub>-,-,0,-,-</sub> |  | 1.5<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 2.0 |
| Isaiah Evans (MIN) | 38% | 10.2<br><sub>-,-,2,-,-</sub> | 5.1<br><sub>-,-,2,-,-</sub> |  | 1.9<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 7.5 |
| Johni Broome (MIN) | 38% | 9.0<br><sub>-,-,2,-,-</sub> | 3.1<br><sub>-,-,0,-,-</sub> |  | 2.3<br><sub>-,-,1,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.2 | 0.4 | 6.0 |
| Darius Acuff Jr. (SAC) | 99% | 35.4<br><sub>35,36,40,33,37</sub> | 22.6<br><sub>36,18,21,12,22</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>4,1,6,1,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 7.2<br><sub>6,12,8,4,9</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>6,2,2,0,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.3 | 3.7 | 33.2 |
| Keegan Murray (SAC) | 98% | 33.3<br><sub>31,40,40,39,42</sub> | 12.7<br><sub>12,13,15,14,18</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>7,7,12,2,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>3,4,0,1,2</sub> |  | 1.3<br><sub>0,2,0,2,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 1.1 | 1.1 | 19.7 |
| De'Andre Hunter (SAC) | 91% | 33.2<br><sub>35,37,41,38,39</sub> | 14.3<br><sub>7,30,20,15,15</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>1,6,6,7,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>4,2,2,8,3</sub> |  | 1.6<br><sub>1,5,2,1,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.3 | 1.6 | 21.3 |
| Zach LaVine (SAC) | 100% | 31.3<br><sub>32,39,30,30,-</sub> | 17.3<br><sub>18,19,13,18,-</sub> | 16.5 · – | 3.4<br><sub>5,7,3,6,-</sub> | 3.5 | 2.6<br><sub>2,4,0,2,-</sub> | 2.5 | 2.1<br><sub>2,2,2,2,-</sub> | 2.5 | 0.9 | 0.3 | 2.1 | 23.3 |
| Domantas Sabonis (SAC) | 99% | 31.3<br><sub>24,38,32,30,37</sub> | 15.0<br><sub>8,19,15,20,27</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 11.8<br><sub>13,16,17,12,10</sub> | 12.5<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>8,1,4,8,6</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 0.3<br><sub>0,1,0,0,1</sub> |  | 0.7 | 0.3 | 2.6 | 32.0 |
| Precious Achiuwa (SAC) | 98% | 19.0<br><sub>8,-,22,10,17</sub> | 8.0<br><sub>0,-,5,9,11</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>0,-,7,3,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.0<br><sub>0,-,1,0,2</sub> |  | 0.3<br><sub>0,-,0,0,1</sub> |  | 0.7 | 0.7 | 0.9 | 14.2 |
| Emanuel Sharp (SAC) | 99% | 15.4<br><sub>14,10,16,13,25</sub> | 5.1<br><sub>6,3,3,0,9</sub> |  | 1.3<br><sub>2,0,0,1,2</sub> |  | 0.9<br><sub>1,1,0,2,3</sub> |  | 0.7<br><sub>1,1,1,0,3</sub> |  | 0.7 | 0.2 | 0.6 | 7.3 |
| Leaky Black (SAC) | 91% | 15.3<br><sub>17,19,4,13,20</sub> | 3.5<br><sub>3,0,2,3,3</sub> |  | 2.5<br><sub>0,3,0,3,4</sub> |  | 1.1<br><sub>2,1,0,3,2</sub> |  | 0.4<br><sub>1,0,0,1,1</sub> |  | 0.8 | 0.4 | 0.4 | 7.0 |
| Malik Monk (SAC) | 99% | 14.7<br><sub>20,12,10,16,13</sub> | 7.8<br><sub>8,2,3,15,5</sub> |  | 1.4<br><sub>1,0,0,3,0</sub> |  | 2.7<br><sub>2,3,1,4,4</sub> |  | 0.8<br><sub>2,0,0,4,0</sub> |  | 0.4 | 0.3 | 1.2 | 11.9 |
| Dylan Cardwell (SAC) | 98% | 11.7<br><sub>12,10,6,11,9</sub> | 3.3<br><sub>6,0,0,0,0</sub> |  | 4.2<br><sub>4,4,1,7,3</sub> |  | 0.9<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.6 | 8.5 |
| Daeqwon Plowden (SAC) | 58% | 7.3<br><sub>4,-,-,1,-</sub> | 2.8<br><sub>3,-,-,1,-</sub> |  | 0.8<br><sub>0,-,-,0,-</sub> |  | 0.3<br><sub>0,-,-,0,-</sub> |  | 0.2<br><sub>1,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |
| Gabe Vincent (SAC) | 64% | 7.2<br><sub>-,-,-,3,-</sub> | 2.5<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.8 |
| Alex Karaban (SAC) | 63% | 6.9<br><sub>4,-,-,1,2</sub> | 1.4<br><sub>0,-,-,0,0</sub> |  | 1.0<br><sub>1,-,-,0,1</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 2.7 |
| Mason Plumlee (SAC) | 36% | 6.1<br><sub>4,-,-,-,-</sub> | 1.9<br><sub>0,-,-,-,-</sub> |  | 2.1<br><sub>2,-,-,-,-</sub> |  | 0.6<br><sub>1,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 4.7 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-11-29/`._
