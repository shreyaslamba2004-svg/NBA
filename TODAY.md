# NBA model · Sun 27 Dec 2026 (US date)

Updated **Mon 28 Dec, 12:43 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-27/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Joel Embiid PTS over 34.5 (35+) | PHI @ LAC | draftkings | 27.00 | 21.41 | 11.36 | 8.8% | 3.5% | 4.7% | +26.0% | +137.6% | 0.2% |
| Joel Embiid PR over 39.5 (40+) | PHI @ LAC | draftkings | 14.80 | 11.75 | 6.24 | 16.0% | 6.3% | 8.5% | +25.9% | +137.0% | 0.5% |
| Yanic Konan Niederhauser REB over 9.5 (10+) | PHI @ LAC | draftkings | 11.60 | 9.22 | 4.90 | 20.4% | 8.1% | 10.8% | +25.8% | +136.7% | 0.6% |
| Yanic Konan Niederhauser REB over 11.5 (12+) | PHI @ LAC | draftkings | 25.00 | 20.08 | 10.82 | 9.2% | 3.7% | 5.0% | +24.6% | +131.0% | 0.3% |
| Joel Embiid PR over 44.5 (45+) | PHI @ LAC | draftkings | 26.00 | 21.41 | 11.95 | 8.4% | 3.6% | 4.7% | +21.5% | +117.6% | 0.2% |
| Joel Embiid PTS over 29.5 (30+) | PHI @ LAC | draftkings | 12.20 | 10.14 | 5.75 | 17.4% | 7.7% | 9.9% | +20.3% | +112.0% | 0.4% |
| Max Strus PRA over 29.5 (30+) | PHI @ LAC | draftkings | 9.60 | 8.26 | 4.94 | 20.2% | 9.7% | 12.1% | +16.2% | +94.2% | 0.5% |
| Joel Embiid PR over 34.5 (35+) | PHI @ LAC | draftkings | 6.88 | 5.95 | 3.59 | 27.8% | 13.6% | 16.8% | +15.6% | +91.4% | 0.7% |
| LAC to win | PHI @ LAC | draftkings | 4.81 | 4.19 | 3.69 | 27.1% | 23.9% | 23.9% | +14.9% | +30.3% | 1.0% |
| Joel Embiid REB over 11.5 (12+) | PHI @ LAC | draftkings | 12.40 | 10.82 | 6.64 | 15.1% | 7.5% | 9.2% | +14.5% | +86.7% | 0.3% |
| Max Strus PR over 24.5 (25+) | PHI @ LAC | draftkings | 8.10 | 7.27 | 4.69 | 21.3% | 11.5% | 13.8% | +11.4% | +72.7% | 0.4% |
| Max Strus PRA over 34.5 (35+) | PHI @ LAC | draftkings | 20.40 | 18.32 | 11.83 | 8.5% | 4.6% | 5.5% | +11.3% | +72.4% | 0.1% |
| Joel Embiid REB over 13.5 (14+) | PHI @ LAC | draftkings | 25.00 | 22.78 | 15.09 | 6.6% | 3.7% | 4.4% | +9.8% | +65.6% | 0.1% |
| Joel Embiid REB over 9.5 (10+) | PHI @ LAC | draftkings | 5.43 | 4.95 | 3.28 | 30.5% | 17.2% | 20.2% | +9.8% | +65.5% | 0.5% |
| Stephen Curry PRA over 54.5 (55+) | MIN @ GSW | draftkings | 17.20 | 15.75 | 10.54 | 9.5% | 5.4% | 6.3% | +9.2% | +63.2% | 0.1% |
| Brook Lopez AST over 3.5 (4+) | PHI @ LAC | draftkings | 7.90 | 7.28 | 4.93 | 20.3% | 11.8% | 13.7% | +8.5% | +60.2% | 0.3% |
| Ayo Dosunmu PA over 39.5 (40+) | MIN @ GSW | draftkings | 19.20 | 17.70 | 12.00 | 8.3% | 4.9% | 5.7% | +8.5% | +60.0% | 0.1% |
| Ayo Dosunmu PRA over 44.5 (45+) | MIN @ GSW | draftkings | 18.40 | 16.98 | 11.56 | 8.6% | 5.1% | 5.9% | +8.3% | +59.2% | 0.1% |
| Kobe Sanders 3PM over 2.5 (3+) | PHI @ LAC | draftkings | 4.94 | 4.58 | 3.15 | 31.8% | 18.9% | 21.8% | +7.8% | +57.1% | 0.5% |
| Rudy Gobert PRA over 34.5 (35+) | MIN @ GSW | draftkings | 8.80 | 8.16 | 5.61 | 17.8% | 10.6% | 12.2% | +7.8% | +56.9% | 0.2% |
| Jonathan Kuminga AST over 5.5 (6+) | MIN @ GSW | draftkings | 16.40 | 15.22 | 10.47 | 9.6% | 5.7% | 6.6% | +7.7% | +56.6% | 0.1% |
| Jonathan Kuminga PA over 29.5 (30+) | MIN @ GSW | draftkings | 12.80 | 11.88 | 8.17 | 12.2% | 7.3% | 8.4% | +7.7% | +56.6% | 0.2% |
| Joel Embiid AST over 7.5 (8+) | PHI @ LAC | draftkings | 14.00 | 13.00 | 8.97 | 11.2% | 6.7% | 7.7% | +7.6% | +56.1% | 0.1% |
| Max Strus REB over 7.5 (8+) | PHI @ LAC | draftkings | 6.13 | 5.70 | 3.93 | 25.4% | 15.2% | 17.5% | +7.6% | +55.9% | 0.4% |
| Ayo Dosunmu PRA over 39.5 (40+) | MIN @ GSW | draftkings | 9.10 | 8.48 | 5.88 | 17.0% | 10.3% | 11.8% | +7.3% | +54.7% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Joel Embiid REB over 8.5 (9+) | PHI @ LAC | draftkings | 3.62 | 3.42 | 2.45 | 40.8% | 25.8% | 29.2% | +5.7% | +47.7% | 0.5% |
| Max Strus REB over 6.5 (7+) | PHI @ LAC | draftkings | 3.87 | 3.67 | 2.65 | 37.7% | 24.1% | 27.2% | +5.3% | +46.0% | 0.5% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Max Strus PR over 19.5 (20+) | PHI @ LAC | draftkings | 3.43 | 3.21 | 2.23 | 44.8% | 27.3% | 31.2% | +7.0% | +53.5% | 0.7% |
| Jaylen Brown PTS under 22.5 | PHI @ LAC | betright | 1.95 | 1.83 | 1.47 | 67.8% | 50.7% | 54.6% | +6.6% | +32.4% | 1.7% |
| Yanic Konan Niederhauser REB over 5.5 (6+) | PHI @ LAC | draftkings | 2.37 | 2.23 | 1.58 | 63.1% | 39.4% | 44.8% | +6.1% | +49.6% | 1.1% |
| Joel Embiid PR over 29.5 (30+) | PHI @ LAC | draftkings | 3.32 | 3.14 | 2.24 | 44.6% | 28.1% | 31.9% | +5.8% | +48.1% | 0.6% |
| Max Strus PTS over 10.5 (11+) | PHI @ LAC | betright | 2.00 | 1.89 | 1.52 | 65.9% | 49.0% | 52.8% | +5.6% | +31.7% | 1.4% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| MIN @ GSW | Mon 28 Dec 12:30 | 112.7–115.7 | MIN 42% | 2.39 / 1.72 | GSW -3.5 | 228.5 | GSW -1.5 covers 55%; o229.5 47% |
| PHI @ LAC | Mon 28 Dec 13:00 | 114.3–105.6 | PHI 73% | 1.37 / 3.69 | LAC +8.5 | 219.5 | LAC +11.5 covers 58%; o221.5 47% |
| MEM @ LAL | Mon 28 Dec 13:00 | 112.6–113.4 | MEM 47% | 2.11 / 1.90 | LAL -1.5 | 225.5 | LAL -1.5 covers 50%; o223.5 55% |

### MIN @ GSW
Out: Jimmy Butler III (GSW), De'Anthony Melton (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW), Joan Beringer (MIN), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN), Bones Hyland (MIN), Terrence Shannon Jr. (MIN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| LaMelo Ball PTS over 19.5 (20+) | MIN @ GSW | tab | 1.85 | 1.77 | 1.59 | 62.7% | 54.6% | 56.5% | +4.3% | +15.9% | 1.3% |
| Ayo Dosunmu PTS over 18.5 (19+) | MIN @ GSW | sportsbet | 2.00 | 1.92 | 1.72 | 58.3% | 50.1% | 51.9% | +3.9% | +16.6% | 1.0% |
| Jaden McDaniels PTS over 18.5 (19+) | MIN @ GSW | pointsbetau | 2.05 | 2.00 | 1.86 | 53.9% | 49.0% | 50.1% | +2.7% | +10.4% | 0.6% |
| Rudy Gobert AST over 2.5 (3+) | MIN @ GSW | draftkings | 2.34 | 2.32 | 1.86 | 53.6% | 40.0% | 43.1% | +0.9% | +25.5% | 0.2% |
| Rudy Gobert PTS over 10.5 (11+) | MIN @ GSW | draftkings | 1.92 | 1.90 | 1.71 | 58.5% | 50.8% | 52.5% | +0.7% | +12.1% | 0.2% |
| Ayo Dosunmu PTS over 17.5 (18+) | MIN @ GSW | pointsbetau | 1.83 | 1.83 | 1.57 | 63.6% | 52.2% | 54.8% | +0.4% | +16.6% | 0.1% |
| Yaxel Lendeborg PTS over 17.5 (18+) | MIN @ GSW | draftkings | 2.07 | 2.07 | 2.11 | 47.5% | 48.7% | 48.4% | +0.2% | -1.7% | 0.1% |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels | 96% | 37.8<br><sub>39,39,32,36,36</sub> | 20.2<br><sub>15,24,13,9,22</sub> | 17.5 · 17.5<br><sub>o 53% · u 47%</sub> | 6.8<br><sub>5,8,4,6,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 4.3<br><sub>4,4,0,2,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>1,2,1,0,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.5 | 0.9 | 2.6 | 31.4 |
| Ayo Dosunmu | 99% | 37.3<br><sub>42,39,24,36,35</sub> | 21.3<br><sub>28,16,7,14,18</sub> | 18.5 · 18.5<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>10,4,2,2,7</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 4.7<br><sub>3,4,1,6,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>1,2,1,0,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.4 | 2.5 | 30.5 |
| LaMelo Ball | 99% | 35.0<br><sub>39,32,35,31,35</sub> | 23.5<br><sub>22,28,39,11,21</sub> | 21.5 · 21.5<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>5,3,4,5,6</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 7.9<br><sub>17,8,7,8,4</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>5,2,6,1,3</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 1.5 | 0.2 | 3.6 | 36.5 |
| Jonathan Kuminga | 76% | 34.8<br><sub>34,37,29,37,-</sub> | 17.4<br><sub>18,20,7,23,-</sub> | 15.5 · –<br><sub>o 54% · u 46%</sub> | 6.1<br><sub>5,7,6,8,-</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>2,1,3,2,-</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>3,3,0,2,-</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.6 | 2.5 | 26.5 |
| Rudy Gobert | 96% | 34.7<br><sub>18,40,36,40,33</sub> | 12.3<br><sub>5,13,13,23,10</sub> | 10.5 · 10.5<br><sub>o 53% · u 47%</sub> | 12.2<br><sub>5,10,14,18,13</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>3,1,6,3,5</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.2 | 1.6 | 27.4 |
| Trey Lyles | 99% | 27.1<br><sub>26,17,22,20,27</sub> | 9.9<br><sub>21,2,7,8,9</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 6.1<br><sub>7,4,5,3,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>2,4,1,0,3</sub> |  | 1.5<br><sub>4,0,1,2,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.4 | 0.9 | 17.8 |
| Zyon Pullin | 96% | 23.2<br><sub>18,3,19,5,24</sub> | 8.6<br><sub>2,0,7,0,9</sub> |  | 2.6<br><sub>2,0,1,2,1</sub> |  | 3.4<br><sub>2,1,4,3,1</sub> |  | 0.3<br><sub>0,0,0,0,1</sub> |  | 0.8 | 0.2 | 1.1 | 14.6 |
| Johni Broome | 80% | 10.2<br><sub>5,3,2,-,10</sub> | 2.8<br><sub>2,0,0,-,2</sub> |  | 3.1<br><sub>3,1,1,-,4</sub> |  | 0.5<br><sub>0,0,0,-,2</sub> |  | 0.1<br><sub>0,0,0,-,0</sub> |  | 0.4 | 0.4 | 0.5 | 6.5 |
| Cody Williams | 30% | 8.8<br><sub>-,-,-,-,-</sub> | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 2.4 |
| Isaiah Evans | 25% | 7.4<br><sub>-,-,-,-,-</sub> | 6.7<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 8.7 |

</details>

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 99% | 34.7<br><sub>37,34,33,37,34</sub> | 16.9<br><sub>14,15,29,24,16</sub> | 15.5 · 15.5<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>6,5,4,5,5</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 4.1<br><sub>4,3,11,1,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>2,3,7,5,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.3 | 1.7 | 26.1 |
| Yaxel Lendeborg | 99% | 34.0<br><sub>29,34,33,34,36</sub> | 18.0<br><sub>6,26,13,9,15</sub> | 16.5 · 17.5<br><sub>o 51% · u 49%</sub> | 7.2<br><sub>2,6,4,10,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 4.7<br><sub>6,4,6,8,8</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>0,2,1,1,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.8 | 2.7 | 29.8 |
| Stephen Curry | 88% | 31.2<br><sub>34,31,-,31,30</sub> | 28.5<br><sub>19,31,-,32,23</sub> | 26.5 · 25.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>7,2,-,10,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 4.3<br><sub>7,6,-,3,2</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 4.4<br><sub>2,6,-,5,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.4 | 2.6 | 36.8 |
| Gui Santos | 99% | 24.9<br><sub>27,24,27,23,30</sub> | 10.1<br><sub>12,2,18,2,17</sub> | 8.5 · 8.5<br><sub>o 52% · u 48%</sub> | 4.1<br><sub>4,5,3,1,6</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>2,3,3,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0<br><sub>0,0,4,0,1</sub> |  | 0.8 | 0.4 | 1.4 | 16.7 |
| Draymond Green | 66% | 24.8<br><sub>-,-,-,31,20</sub> | 5.8<br><sub>-,-,-,4,3</sub> | 5.5 · 5.5<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>-,-,-,5,2</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>-,-,-,8,2</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.9 | 0.6 | 2.2 | 14.9 |
| Brandon Williams | 98% | 17.5<br><sub>18,19,16,16,20</sub> | 11.3<br><sub>12,11,4,17,9</sub> | 10.5 · 10.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>0,3,1,1,4</sub> |  | 2.3<br><sub>2,2,3,2,3</sub> |  | 0.7<br><sub>0,0,0,2,0</sub> |  | 0.7 | 0.3 | 1.3 | 15.7 |
| Al Horford | 99% | 17.0<br><sub>22,18,-,13,24</sub> | 5.2<br><sub>9,2,-,0,12</sub> |  | 3.7<br><sub>6,3,-,1,7</sub> |  | 1.8<br><sub>4,1,-,0,2</sub> |  | 0.7<br><sub>3,0,-,0,2</sub> |  | 0.4 | 0.8 | 0.5 | 10.7 |
| Will Richard | 88% | 16.0<br><sub>13,16,25,11,14</sub> | 4.6<br><sub>12,3,15,0,0</sub> |  | 2.0<br><sub>1,6,2,0,2</sub> |  | 0.9<br><sub>1,0,1,0,2</sub> |  | 0.5<br><sub>4,1,1,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 7.6 |
| Charles Bassey | 99% | 15.7<br><sub>24,29,30,16,5</sub> | 7.3<br><sub>8,13,13,12,2</sub> |  | 5.7<br><sub>4,13,13,5,2</sub> |  | 1.0<br><sub>4,3,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.9 | 14.0 |
| Gary Payton II | 98% | 14.9<br><sub>24,19,13,13,14</sub> | 5.8<br><sub>18,11,4,4,4</sub> |  | 3.0<br><sub>3,7,3,5,5</sub> |  | 1.2<br><sub>3,5,1,1,1</sub> |  | 0.4<br><sub>2,1,0,0,0</sub> |  | 0.8 | 0.2 | 0.7 | 10.0 |
| Georges Niang | 99% | 13.5<br><sub>14,17,15,16,12</sub> | 5.3<br><sub>2,2,11,5,7</sub> |  | 1.8<br><sub>1,1,2,4,0</sub> |  | 1.0<br><sub>3,3,3,2,2</sub> |  | 0.7<br><sub>0,0,1,1,1</sub> |  | 0.3 | 0.1 | 0.7 | 8.2 |
| LJ Cryer | 47% | 8.8<br><sub>-,-,15,-,-</sub> | 4.4<br><sub>-,-,5,-,-</sub> |  | 0.8<br><sub>-,-,2,-,-</sub> |  | 0.8<br><sub>-,-,1,-,-</sub> |  | 0.6<br><sub>-,-,1,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 6.0 |
| Graham Ike | 58% | 7.4<br><sub>-,-,18,-,-</sub> | 2.9<br><sub>-,-,4,-,-</sub> |  | 1.6<br><sub>-,-,2,-,-</sub> |  | 0.9<br><sub>-,-,4,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 5.4 |
| Malevy Leons | 38% | 6.7<br><sub>-,-,14,-,-</sub> | 2.0<br><sub>-,-,2,-,-</sub> |  | 1.3<br><sub>-,-,3,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.3 | 3.8 |

</details>


### PHI @ LAC
Out: Bradley Beal (LAC), Darius Garland (LAC), Brandon Ingram (LAC), Isaiah Jackson (LAC), Baba Miller (LAC), Ariel Hukporti (PHI), LeBron James (PHI)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| VJ Edgecombe PTS under 13.5 | PHI @ LAC | pointsbetau | 2.00 | 1.94 | 1.73 | 57.8% | 49.6% | 51.5% | +2.9% | +15.7% | 0.7% |
| Brook Lopez REB over 4.5 (5+) | PHI @ LAC | draftkings | 2.02 | 2.01 | 1.63 | 61.3% | 46.4% | 49.7% | +0.5% | +23.8% | 0.1% |
| Joel Embiid PTS over 17.5 (18+) | PHI @ LAC | pointsbetau | 1.87 | 1.87 | 1.61 | 62.2% | 51.0% | 53.5% | +0.1% | +16.3% | 0.0% |
| Keaton Wagler PTS over 15.5 (16+) | PHI @ LAC | pointsbetau | 2.00 | 2.00 | 1.83 | 54.6% | 48.7% | 50.0% | +0.1% | +9.3% | 0.0% |

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 100% | 34.7<br><sub>31,33,36,31,37</sub> | 22.8<br><sub>15,31,18,17,29</sub> | 25.5 · 25.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>3,2,1,6,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 5.2<br><sub>2,4,3,2,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>1,5,1,0,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.3 | 0.5 | 2.1 | 31.4 |
| VJ Edgecombe | 100% | 32.8<br><sub>34,40,37,29,31</sub> | 13.1<br><sub>5,16,9,7,21</sub> | 13.5 · 13.5<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>3,5,7,1,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>4,4,5,3,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>1,3,0,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.5 | 0.4 | 1.5 | 22.7 |
| Joel Embiid | 100% | 30.5<br><sub>29,31,-,-,-</sub> | 21.3<br><sub>26,30,-,-,-</sub> | 17.5 · 17.5<br><sub>o 54% · u 46%</sub> | 8.0<br><sub>9,3,-,-,-</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 4.5<br><sub>4,1,-,-,-</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 0.8<br><sub>0,1,-,-,-</sub> |  | 0.8 | 1.0 | 3.0 | 33.8 |
| Jaylen Brown | 100% | 30.2<br><sub>-,25,32,31,26</sub> | 19.7<br><sub>-,6,25,20,12</sub> | 20.5 · 22.5<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>-,3,3,5,3</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 3.6<br><sub>-,2,2,6,3</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>-,0,1,2,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.4 | 2.5 | 28.4 |
| Dominick Barlow | 100% | 23.2<br><sub>14,18,14,13,23</sub> | 8.1<br><sub>6,2,4,4,10</sub> |  | 5.0<br><sub>2,4,2,1,4</sub> |  | 1.0<br><sub>0,0,0,0,0</sub> |  | 0.2<br><sub>1,0,0,0,0</sub> |  | 0.9 | 0.8 | 0.8 | 14.2 |
| Dean Wade | 91% | 22.0<br><sub>-,23,21,23,22</sub> | 3.7<br><sub>-,3,6,6,5</sub> | 3.5 · 5.5<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>-,5,1,5,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.5<br><sub>-,4,1,2,3</sub> |  | 0.5<br><sub>-,1,2,2,1</sub> |  | 0.7 | 0.3 | 0.5 | 9.0 |
| Kentavious Caldwell-Pope | 99% | 19.8<br><sub>25,16,22,20,17</sub> | 4.9<br><sub>6,0,3,5,6</sub> | 5.5 · 5.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>2,1,3,4,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.3<br><sub>1,2,1,1,0</sub> |  | 0.7<br><sub>0,0,1,1,2</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.8 | 0.2 | 0.6 | 8.3 |
| Anfernee Simons | 99% | 18.9<br><sub>20,12,14,26,18</sub> | 8.2<br><sub>8,2,5,12,9</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>1,1,0,2,1</sub> |  | 1.4<br><sub>1,0,0,2,4</sub> |  | 1.4<br><sub>2,0,1,2,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.5 | 0.1 | 0.6 | 11.1 |
| Adem Bona | 99% | 14.2<br><sub>14,4,25,19,17</sub> | 3.8<br><sub>2,0,4,8,4</sub> |  | 3.8<br><sub>3,0,3,5,2</sub> |  | 0.6<br><sub>1,0,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.7 | 0.7 | 8.2 |
| Jabari Walker | 98% | 11.1<br><sub>9,-,6,20,5</sub> | 4.0<br><sub>3,-,1,9,0</sub> |  | 2.9<br><sub>1,-,1,1,3</sub> |  | 0.6<br><sub>0,-,0,0,1</sub> |  | 0.3<br><sub>1,-,0,2,0</sub> |  | 0.3 | 0.1 | 0.4 | 7.5 |
| Justin Edwards | 66% | 7.8<br><sub>12,-,-,7,4</sub> | 3.1<br><sub>6,-,-,5,0</sub> |  | 1.0<br><sub>0,-,-,2,1</sub> |  | 0.5<br><sub>1,-,-,1,0</sub> |  | 0.3<br><sub>2,-,-,1,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.7 |
| Rayan Rupert | 58% | 6.9<br><sub>-,-,-,5,-</sub> | 2.5<br><sub>-,-,-,2,-</sub> |  | 1.4<br><sub>-,-,-,1,-</sub> |  | 0.6<br><sub>-,-,-,1,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.5 |
| Labaron Philon Jr. | 67% | 6.5<br><sub>14,-,-,7,4</sub> | 2.8<br><sub>7,-,-,0,0</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.9<br><sub>2,-,-,2,1</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.1 | 0.4 | 4.4 |
| Tacko Fall | 71% | 6.2<br><sub>2,-,-,8,4</sub> | 2.2<br><sub>0,-,-,2,6</sub> |  | 1.8<br><sub>0,-,-,0,3</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.5 | 0.4 | 4.3 |
| Caleb Love | 63% | 5.9<br><sub>9,-,-,-,-</sub> | 2.4<br><sub>3,-,-,-,-</sub> |  | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.6 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Max Strus | 100% | 32.1<br><sub>26,36,20,37,20</sub> | 13.5<br><sub>8,25,5,18,5</sub> | 10.5 · 10.5<br><sub>o 53% · u 47%</sub> | 5.9<br><sub>2,5,4,12,3</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 4.1<br><sub>2,2,1,4,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>2,7,1,4,0</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 0.8 | 0.1 | 2.0 | 23.5 |
| Keaton Wagler | 100% | 31.8<br><sub>24,28,31,-,17</sub> | 17.3<br><sub>20,9,7,-,7</sub> | 15.5 · 14.5<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>4,3,5,-,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>1,2,2,-,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>3,1,0,-,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.2 | 2.5 | 26.2 |
| Kobe Sanders | 100% | 30.7<br><sub>26,29,19,26,18</sub> | 12.7<br><sub>6,9,4,16,4</sub> | 9.5 · 9.5<br><sub>o 54% · u 46%</sub> | 3.5<br><sub>2,0,1,4,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.8<br><sub>0,2,2,0,2</sub> |  | 2.0<br><sub>0,1,0,4,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.2 | 1.9 | 18.9 |
| Aaron Gordon | 100% | 30.1<br><sub>-,-,23,32,22</sub> | 15.6<br><sub>-,-,13,19,10</sub> | 14.5 · 13.5<br><sub>o 53% · u 47%</sub> | 5.7<br><sub>-,-,7,4,6</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>-,-,1,5,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>-,-,0,2,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.8 | 0.4 | 1.7 | 25.0 |
| Jalen Pickett | 63% | 28.4<br><sub>12,-,23,17,25</sub> | 11.0<br><sub>8,-,5,6,7</sub> |  | 3.2<br><sub>1,-,0,0,3</sub> |  | 5.7<br><sub>3,-,5,5,7</sub> |  | 1.6<br><sub>2,-,1,0,2</sub> |  | 0.8 | 0.2 | 1.7 | 19.8 |
| Brook Lopez | 100% | 27.3<br><sub>18,28,20,22,22</sub> | 14.8<br><sub>9,21,12,18,14</sub> | 12.5 · 11.5<br><sub>o 53% · u 47%</sub> | 5.5<br><sub>2,8,0,7,2</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>2,1,1,3,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>3,3,4,5,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.6 | 1.1 | 1.3 | 22.6 |
| Gradey Dick | 80% | 26.5<br><sub>18,17,19,13,20</sub> | 11.5<br><sub>5,5,2,5,7</sub> |  | 5.4<br><sub>0,6,11,3,6</sub> |  | 2.1<br><sub>0,2,3,3,2</sub> |  | 1.2<br><sub>1,1,0,1,0</sub> |  | 0.9 | 0.2 | 1.4 | 19.0 |
| Yanic Konan Niederhauser | 91% | 23.8<br><sub>20,-,20,15,14</sub> | 9.5<br><sub>9,-,10,8,7</sub> | 6.5 · 6.5<br><sub>o 50% · u 50%</sub> | 6.9<br><sub>7,-,6,5,5</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 1.1<br><sub>0,-,0,0,2</sub> |  | 0.3<br><sub>0,-,1,0,0</sub> |  | 0.6 | 1.0 | 1.5 | 17.5 |
| Cam Christie | 67% | 19.3<br><sub>15,-,9,6,9</sub> | 7.5<br><sub>7,-,11,0,2</sub> |  | 2.7<br><sub>1,-,3,0,1</sub> |  | 1.7<br><sub>2,-,1,1,1</sub> |  | 0.8<br><sub>1,-,3,0,0</sub> |  | 0.7 | 0.1 | 1.0 | 11.9 |
| Zeke Nnaji | 52% | 17.5<br><sub>-,-,-,-,7</sub> | 6.1<br><sub>-,-,-,-,2</sub> |  | 3.6<br><sub>-,-,-,-,3</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.7 | 0.6 | 0.8 | 10.6 |
| Nick Martinelli | 58% | 16.5<br><sub>11,-,9,-,7</sub> | 6.3<br><sub>4,-,6,-,6</sub> |  | 4.4<br><sub>5,-,1,-,2</sub> |  | 1.4<br><sub>3,-,0,-,0</sub> |  | 0.5<br><sub>0,-,0,-,0</sub> |  | 0.7 | 0.3 | 0.8 | 12.0 |

</details>


### MEM @ LAL
Out: Luka Doncic (LAL), GG Jackson (MEM), Ty Jerome (MEM), Kris Murray (MEM)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaylen Wells PTS over 9.5 (10+) | MEM @ LAL | draftkings | 2.41 | 2.33 | 2.41 | 41.5% | 43.4% | 43.0% | +3.5% | +0.0% | 0.6% |
| Quentin Grimes PTS under 17.5 | MEM @ LAL | pointsbetau | 2.00 | 1.95 | 1.59 | 62.7% | 47.9% | 51.2% | +2.4% | +25.4% | 0.6% |
| Jake LaRavia PTS under 7.5 | MEM @ LAL | pointsbetau | 2.05 | 2.01 | 2.12 | 47.3% | 50.5% | 49.8% | +2.1% | -3.1% | 0.5% |
| Cameron Boozer PTS under 12.5 | MEM @ LAL | pointsbetau | 1.95 | 1.91 | 1.73 | 57.9% | 50.5% | 52.2% | +1.9% | +13.1% | 0.5% |
| Ziaire Williams PTS over 7.5 (8+) | MEM @ LAL | pointsbetau | 2.05 | 2.04 | 1.90 | 52.5% | 48.1% | 49.1% | +0.6% | +7.7% | 0.1% |
| Cameron Boozer PTS under 13.5 | MEM @ LAL | tab | 1.85 | 1.84 | 1.56 | 64.0% | 51.6% | 54.4% | +0.5% | +18.3% | 0.1% |
| Cedric Coward PTS under 18.5 | MEM @ LAL | pointsbetau | 1.95 | 1.95 | 1.92 | 52.2% | 51.0% | 51.3% | +0.1% | +1.9% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.6–113.4 | MEM 47% | 2.11 / 1.90 | LAL -1.5 | 225.5 | LAL -1.5 covers 50%; o223.5 55% |
| Expected (weighted by chance each plays) | 112.6–113.7 | MEM 46% | 2.15 / 1.87 | LAL -1.5 | 226.5 | LAL -1.5 covers 50%; o223.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Lawson Lovering (MEM) | Day-To-Day | 70% | 6.6 | 1.8 | 1.5 | 0.3 | 0.0 | 0.2 | 0.2 | 0.4 | 3.7 | small |

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cam Spencer | 100% | 31.2<br><sub>27,36,34,32,31</sub> | 15.2<br><sub>25,11,14,21,20</sub> | 15.5 · 15.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>5,6,3,2,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 7.7<br><sub>3,7,7,11,11</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>2,1,3,4,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.3 | 0.2 | 2.3 | 26.4 |
| Cedric Coward | 100% | 31.0<br><sub>24,36,31,25,28</sub> | 19.1<br><sub>11,31,18,24,15</sub> | 18.5 · 18.5<br><sub>o 49% · u 51%</sub> | 7.1<br><sub>5,6,9,3,6</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 3.5<br><sub>0,3,6,2,6</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>1,7,4,5,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.5 | 2.6 | 29.7 |
| Cameron Boozer | 100% | 25.6<br><sub>-,-,20,21,20</sub> | 12.5<br><sub>-,-,11,9,11</sub> | 13.5 · 12.5<br><sub>o 48% · u 52%</sub> | 6.7<br><sub>-,-,6,5,6</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 3.5<br><sub>-,-,2,6,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.2<br><sub>-,-,0,0,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.7 | 0.5 | 2.5 | 22.7 |
| Jaylen Wells | 100% | 24.2<br><sub>24,23,11,27,25</sub> | 9.3<br><sub>0,6,7,14,4</sub> | 7.5 · 8.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>4,5,2,2,5</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.2<br><sub>0,0,0,2,2</sub> |  | 1.4<br><sub>0,1,1,1,0</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.7 | 0.1 | 0.8 | 13.6 |
| Jerami Grant | 99% | 22.1<br><sub>21,20,26,20,19</sub> | 10.7<br><sub>12,9,9,19,7</sub> |  | 2.3<br><sub>1,2,4,4,4</sub> |  | 1.4<br><sub>2,0,2,1,2</sub> |  | 1.4<br><sub>0,1,3,5,0</sub> |  | 0.6 | 0.5 | 1.1 | 14.4 |
| Zach Edey | 100% | 20.3<br><sub>19,25,15,22,17</sub> | 8.2<br><sub>9,6,11,9,9</sub> | 7.5 · 8.5<br><sub>o 47% · u 53%</sub> | 6.8<br><sub>6,8,8,5,4</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 0.9<br><sub>0,3,1,2,0</sub> |  | 0.0<br><sub>1,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.3 | 16.0 |
| Scotty Pippen Jr. | 98% | 19.4<br><sub>18,15,17,22,23</sub> | 9.0<br><sub>12,5,0,20,18</sub> |  | 2.5<br><sub>1,2,3,3,3</sub> |  | 3.0<br><sub>2,0,2,4,1</sub> |  | 0.9<br><sub>1,1,0,2,2</sub> |  | 1.2 | 0.3 | 1.7 | 14.6 |
| Javon Small | 99% | 18.2<br><sub>21,12,14,16,19</sub> | 7.9<br><sub>10,4,10,0,5</sub> |  | 2.6<br><sub>3,2,4,2,2</sub> |  | 3.8<br><sub>5,1,1,3,4</sub> |  | 1.0<br><sub>2,0,2,0,1</sub> |  | 0.7 | 0.1 | 1.2 | 14.3 |
| Taylor Hendricks | 98% | 17.8<br><sub>22,11,12,15,19</sub> | 7.7<br><sub>13,2,3,10,23</sub> |  | 3.3<br><sub>3,1,2,4,4</sub> |  | 0.8<br><sub>1,0,1,0,1</sub> |  | 0.8<br><sub>2,0,0,2,0</sub> |  | 0.7 | 0.4 | 0.8 | 11.8 |
| Isaiah Stewart | 99% | 16.0<br><sub>21,22,21,12,12</sub> | 7.5<br><sub>3,14,12,9,4</sub> | 9.5 · 9.5<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>4,5,5,5,1</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.5<br><sub>0,0,0,1,0</sub> |  | 0.3 | 0.8 | 0.9 | 11.6 |
| Jahmai Mashack | 91% | 11.7<br><sub>16,11,-,-,-</sub> | 2.6<br><sub>3,0,-,-,-</sub> |  | 1.5<br><sub>2,1,-,-,-</sub> |  | 1.3<br><sub>1,2,-,-,-</sub> |  | 0.1<br><sub>1,0,-,-,-</sub> |  | 0.6 | 0.2 | 0.7 | 5.4 |
| Olivier-Maxence Prosper | 72% | 11.4<br><sub>5,-,12,5,4</sub> | 5.1<br><sub>6,-,0,0,2</sub> |  | 1.9<br><sub>0,-,1,0,0</sub> |  | 0.5<br><sub>0,-,1,0,0</sub> |  | 0.4<br><sub>1,-,0,0,0</sub> |  | 0.4 | 0.1 | 0.5 | 7.6 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves | 100% | 37.0<br><sub>38,36,37,27,34</sub> | 27.9<br><sub>35,27,16,18,25</sub> | 27.5 · 27.5<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>7,4,2,3,7</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 6.2<br><sub>8,8,6,4,6</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 2.6<br><sub>6,4,0,1,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.5 | 3.5 | 38.6 |
| Quentin Grimes | 100% | 32.8<br><sub>31,37,20,22,32</sub> | 16.1<br><sub>9,25,3,4,18</sub> | 18.5 · 17.5<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>2,3,3,4,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>3,7,0,2,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>3,2,0,0,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.4 | 2.1 | 23.4 |
| Walker Kessler | 100% | 32.2<br><sub>30,35,34,25,28</sub> | 13.0<br><sub>12,12,17,5,7</sub> | 11.5 · 11.5<br><sub>o 48% · u 52%</sub> | 11.5<br><sub>8,13,20,4,15</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>3,0,3,0,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.5 | 1.8 | 26.7 |
| Jake LaRavia | 100% | 28.4<br><sub>34,37,33,18,28</sub> | 8.3<br><sub>11,13,9,4,5</sub> | 7.5 · 7.5<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>2,2,5,3,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>3,1,1,0,1</sub> |  | 0.9<br><sub>2,2,1,1,1</sub> |  | 1.3 | 0.6 | 1.3 | 14.8 |
| Matisse Thybulle | 100% | 24.5<br><sub>6,-,23,16,27</sub> | 7.4<br><sub>0,-,3,0,13</sub> | 6.5 · 6.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>0,-,1,4,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>0,-,3,0,0</sub> |  | 1.2<br><sub>0,-,1,0,3</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 2.2 | 0.8 | 1.0 | 11.5 |
| Ziaire Williams | 99% | 21.0<br><sub>20,32,23,18,19</sub> | 8.5<br><sub>3,14,5,16,4</sub> | 7.5 · 7.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>1,6,3,1,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>0,3,1,0,0</sub> |  | 1.1<br><sub>1,3,1,2,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.3 | 0.9 | 12.2 |
| Collin Sexton | 99% | 19.6<br><sub>17,23,12,13,20</sub> | 13.0<br><sub>8,14,10,10,14</sub> | 13.5 · 12.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>3,2,1,0,4</sub> |  | 2.6<br><sub>2,4,1,1,5</sub> |  | 1.2<br><sub>1,0,2,2,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.7 | 0.2 | 1.7 | 17.6 |
| Sandro Mamukelashvili | 99% | 17.0<br><sub>9,19,11,16,13</sub> | 7.5<br><sub>0,6,5,7,7</sub> |  | 3.5<br><sub>2,6,2,6,1</sub> |  | 1.2<br><sub>1,2,0,0,0</sub> |  | 0.8<br><sub>0,0,1,2,1</sub> |  | 0.6 | 0.4 | 0.7 | 12.2 |
| Jarred Vanderbilt | 80% | 12.3<br><sub>-,11,11,11,14</sub> | 2.6<br><sub>-,0,2,0,2</sub> |  | 3.8<br><sub>-,5,4,6,6</sub> |  | 0.9<br><sub>-,1,1,2,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 7.3 |
| Adou Thiero | 88% | 10.3<br><sub>19,-,-,16,9</sub> | 3.2<br><sub>11,-,-,3,0</sub> |  | 2.1<br><sub>1,-,-,6,1</sub> |  | 0.6<br><sub>1,-,-,1,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.5 | 0.6 | 0.6 | 5.9 |
| Carson Cooper | 35% | 9.4<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.6 | 7.3 |
| Arthur Kaluma | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.1 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 6.0 |
| Jaden Hardy | 52% | 8.3<br><sub>-,-,-,6,6</sub> | 4.8<br><sub>-,-,-,6,0</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.8<br><sub>-,-,-,2,1</sub> |  | 0.6<br><sub>-,-,-,2,0</sub> |  | 0.2 | 0.1 | 0.7 | 6.4 |
| Bronny James | 52% | 7.4<br><sub>-,-,-,9,6</sub> | 2.4<br><sub>-,-,-,0,7</sub> |  | 0.7<br><sub>-,-,-,0,1</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.1<br><sub>-,-,-,0,1</sub> |  | 0.2 | 0.1 | 0.4 | 3.5 |
| Kevon Looney | 35% | 7.4<br><sub>-,-,-,7,-</sub> | 1.8<br><sub>-,-,-,2,-</sub> |  | 2.7<br><sub>-,-,-,3,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.0 |
| Chris Manon | 52% | 5.8<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.3 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-27/`._
