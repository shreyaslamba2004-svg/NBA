# NBA model · Mon 30 Nov 2026 (US date)

Updated **Tue 01 Dec, 11:41 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-11-30/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ryan Rollins AST over 9.5 (10+) | SAS @ MIL | draftkings | 19.00 | 16.86 | 10.48 | 9.5% | 4.9% | 5.9% | +12.6% | +81.3% | 0.2% |
| Brayden Burries REB over 9.5 (10+) | SAS @ MIL | draftkings | 8.10 | 7.32 | 4.70 | 21.3% | 11.5% | 13.7% | +10.7% | +72.5% | 0.4% |
| Ryan Rollins AST over 7.5 (8+) | SAS @ MIL | draftkings | 6.78 | 6.22 | 4.12 | 24.3% | 13.8% | 16.1% | +8.9% | +64.5% | 0.4% |
| Kevin Durant PA over 39.5 (40+) | LAL @ HOU | draftkings | 17.80 | 16.56 | 11.28 | 8.9% | 5.2% | 6.0% | +7.5% | +57.8% | 0.1% |
| Amen Thompson AST over 7.5 (8+) | LAL @ HOU | draftkings | 18.00 | 16.75 | 11.42 | 8.8% | 5.2% | 6.0% | +7.4% | +57.6% | 0.1% |
| Brayden Burries REB over 11.5 (12+) | SAS @ MIL | draftkings | 18.40 | 17.18 | 11.77 | 8.5% | 5.1% | 5.8% | +7.2% | +56.4% | 0.1% |
| Zion Williamson AST over 5.5 (6+) | NOP @ SAC | draftkings | 8.50 | 7.94 | 5.45 | 18.4% | 11.0% | 12.6% | +7.1% | +56.1% | 0.2% |
| Derik Queen AST over 5.5 (6+) | NOP @ SAC | draftkings | 12.40 | 11.59 | 7.97 | 12.6% | 7.5% | 8.6% | +7.0% | +55.6% | 0.1% |
| Amen Thompson AST over 5.5 (6+) | LAL @ HOU | draftkings | 5.62 | 5.27 | 3.65 | 27.4% | 16.6% | 19.0% | +6.6% | +53.8% | 0.4% |
| Kevin Durant AST over 7.5 (8+) | LAL @ HOU | draftkings | 15.80 | 14.84 | 10.29 | 9.7% | 5.9% | 6.7% | +6.6% | +53.6% | 0.1% |
| Kevin Durant PRA over 44.5 (45+) | LAL @ HOU | draftkings | 14.40 | 13.57 | 9.52 | 10.5% | 6.5% | 7.4% | +6.1% | +51.3% | 0.1% |
| Zion Williamson STL over 2.5 (3+) | NOP @ SAC | draftkings | 7.40 | 6.98 | 4.91 | 20.4% | 12.6% | 14.3% | +5.9% | +50.7% | 0.2% |
| Saddiq Bey AST over 5.5 (6+) | NOP @ SAC | draftkings | 13.60 | 12.85 | 9.05 | 11.1% | 6.9% | 7.8% | +5.8% | +50.2% | 0.1% |
| Ryan Rollins 3PM over 3.5 (4+) | SAS @ MIL | draftkings | 7.20 | 6.82 | 4.82 | 20.7% | 13.0% | 14.7% | +5.6% | +49.3% | 0.2% |
| Ajay Mitchell AST over 7.5 (8+) | OKC @ BKN | draftkings | 12.40 | 11.75 | 8.34 | 12.0% | 7.5% | 8.5% | +5.5% | +48.6% | 0.1% |
| Ryan Rollins REB over 7.5 (8+) | SAS @ MIL | draftkings | 8.90 | 8.45 | 6.03 | 16.6% | 10.5% | 11.8% | +5.3% | +47.6% | 0.2% |
| P.J. Washington REB over 9.5 (10+) | BOS @ DAL | draftkings | 9.10 | 8.65 | 6.17 | 16.2% | 10.3% | 11.6% | +5.2% | +47.5% | 0.2% |
| Keldon Johnson REB over 9.5 (10+) | SAS @ MIL | draftkings | 10.10 | 9.61 | 6.87 | 14.6% | 9.2% | 10.4% | +5.1% | +47.1% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brayden Burries REB over 7.5 (8+) | SAS @ MIL | draftkings | 3.48 | 3.30 | 2.35 | 42.5% | 26.9% | 30.3% | +5.3% | +47.9% | 0.5% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| OKC @ BKN | Tue 01 Dec 11:30 | 117.2–108.6 | OKC 73% | 1.37 / 3.69 | BKN +8.5 | 225.5 | BKN +9.5 covers 52%; o225.5 50% |
| LAL @ HOU | Tue 01 Dec 11:30 | 108.0–114.6 | LAL 32% | 3.12 / 1.47 | HOU -6.5 | 222.5 | HOU -5.5 covers 54%; o220.5 54% |
| BOS @ DAL | Tue 01 Dec 12:00 | 110.4–108.1 | BOS 57% | 1.76 / 2.31 | DAL +2.5 | 218.5 | DAL +2.5 covers 50%; o218.5 50% |
| SAS @ MIL | Tue 01 Dec 12:00 | 116.3–107.1 | SAS 75% | 1.34 / 3.96 | MIL +9.5 | 223.5 | MIL +8.5 covers 48%; o230.5 36% |
| NOP @ SAC | Tue 01 Dec 14:00 | 114.4–113.2 | NOP 53% | 1.89 / 2.12 | SAC +1.5 | 227.5 | SAC +1.5 covers 50%; o230.5 43% |

### OKC @ BKN
Out: Nolan Traore (BKN), Moritz Wagner (BKN), Chet Holmgren (OKC), Aday Mara (OKC), Nikola Topic (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Jaylin Williams (OKC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ajay Mitchell PTS under 18.5 | OKC @ BKN | draftkings | 1.96 | 1.95 | 1.68 | 59.4% | 49.0% | 51.2% | +0.5% | +16.5% | 0.1% |
| Day'Ron Sharpe PTS over 9.5 (10+) | OKC @ BKN | betright | 1.98 | 1.97 | 1.77 | 56.5% | 49.1% | 50.7% | +0.5% | +11.8% | 0.1% |
| Mikel Brown Jr. PTS under 13.5 | OKC @ BKN | tab | 1.85 | 1.85 | 1.54 | 65.0% | 51.2% | 54.2% | +0.1% | +20.2% | 0.0% |

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 35.1<br><sub>37,-,38,37,35</sub> | 35.7<br><sub>40,-,38,32,31</sub> | 30.5 · 30.5<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>3,-,5,3,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 6.4<br><sub>8,-,7,5,8</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>4,-,4,1,4</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.9 | 2.8 | 46.1 |
| Ajay Mitchell | 99% | 31.0<br><sub>31,22,35,31,33</sub> | 17.7<br><sub>8,17,12,25,24</sub> | 18.5 · 18.5<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>2,3,4,3,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 4.6<br><sub>4,3,3,3,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.2<br><sub>1,2,2,2,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.3 | 0.3 | 1.9 | 26.3 |
| Jared McCain | 99% | 30.0<br><sub>30,29,36,28,31</sub> | 15.2<br><sub>18,20,13,9,9</sub> | 15.5 · 14.5<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>3,2,5,1,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>0,3,0,1,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.5<br><sub>3,2,1,1,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.2 | 1.6 | 20.6 |
| Isaiah Hartenstein | 99% | 29.6<br><sub>28,23,30,31,32</sub> | 10.1<br><sub>5,2,18,8,2</sub> | 9.5 · 9.5<br><sub>o 47% · u 53%</sub> | 11.8<br><sub>8,8,9,16,12</sub> | 11.5<br><sub>o 46% · u 54%</sub> | 4.5<br><sub>4,4,3,6,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 0.9 | 1.8 | 26.3 |
| Kenrich Williams | 98% | 24.1<br><sub>28,26,26,25,22</sub> | 9.5<br><sub>6,12,20,13,8</sub> | 9.5 · 9.5<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>2,4,9,5,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>4,2,2,1,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>1,2,4,3,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.2 | 0.9 | 16.1 |
| Micah Peavy | 96% | 22.2<br><sub>9,31,24,25,24</sub> | 5.9<br><sub>2,9,7,2,6</sub> |  | 4.7<br><sub>2,6,3,7,9</sub> |  | 0.9<br><sub>0,1,2,0,1</sub> |  | 0.6<br><sub>0,1,1,0,2</sub> |  | 0.8 | 0.3 | 0.8 | 11.5 |
| Alex Caruso | 72% | 21.4<br><sub>-,-,-,26,24</sub> | 8.9<br><sub>-,-,-,11,13</sub> | 7.5 · 7.5<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>-,-,-,2,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>-,-,-,2,4</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 1.3<br><sub>-,-,-,3,3</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.4 | 0.6 | 1.0 | 14.7 |
| Bennett Stirtz | 99% | 20.6<br><sub>25,32,19,24,17</sub> | 7.9<br><sub>18,21,5,6,6</sub> | 7.5 · 6.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>2,3,9,1,1</sub> |  | 1.7<br><sub>2,5,3,2,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.3<br><sub>4,5,1,1,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.2 | 0.7 | 11.7 |
| Nique Clifford | 83% | 15.6<br><sub>15,26,6,12,16</sub> | 5.3<br><sub>4,11,0,0,9</sub> |  | 2.3<br><sub>5,3,0,2,2</sub> |  | 1.3<br><sub>1,0,0,0,1</sub> |  | 0.4<br><sub>0,1,0,0,1</sub> |  | 0.6 | 0.2 | 0.8 | 8.9 |
| Josh Dix | 64% | 15.4<br><sub>-,32,16,-,5</sub> | 3.8<br><sub>-,13,0,-,3</sub> |  | 1.9<br><sub>-,5,1,-,1</sub> |  | 1.0<br><sub>-,4,1,-,0</sub> |  | 0.4<br><sub>-,3,0,-,1</sub> |  | 0.5 | 0.2 | 0.3 | 6.7 |
| Brooks Barnhizer | 52% | 9.9<br><sub>-,19,9,-,-</sub> | 3.0<br><sub>-,8,7,-,-</sub> |  | 2.3<br><sub>-,4,4,-,-</sub> |  | 0.7<br><sub>-,2,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |

</details>

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 34.5<br><sub>39,35,39,31,35</sub> | 20.8<br><sub>27,29,28,21,28</sub> | 19.5 · 19.5<br><sub>o 51% · u 49%</sub> | 6.9<br><sub>9,4,9,5,6</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 4.8<br><sub>6,4,3,5,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>1,2,2,0,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.2 | 3.5 | 32.5 |
| Michael Porter Jr. | 91% | 33.9<br><sub>34,31,34,31,37</sub> | 20.1<br><sub>16,11,12,17,23</sub> | 19.5 · 18.5<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>4,6,11,2,7</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>5,2,4,0,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 3.0<br><sub>3,0,2,3,4</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.4 | 2.3 | 29.7 |
| Day'Ron Sharpe | 99% | 26.4<br><sub>26,26,31,20,29</sub> | 11.1<br><sub>17,6,11,7,19</sub> | 9.5 · 9.5<br><sub>o 51% · u 49%</sub> | 9.0<br><sub>11,5,14,4,12</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>2,7,5,2,5</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 0.3<br><sub>0,0,1,0,1</sub> | 0.5<br><sub>o 29% · u 71%</sub> | 1.1 | 0.9 | 1.9 | 24.1 |
| Mikel Brown Jr. | 98% | 24.6<br><sub>24,29,23,25,26</sub> | 12.0<br><sub>18,17,6,21,9</sub> | 13.5 · 13.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>1,5,2,2,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 3.6<br><sub>0,7,2,2,5</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>3,4,0,4,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.7 | 0.2 | 2.0 | 17.8 |
| Egor Demin | 98% | 23.6<br><sub>21,25,25,17,22</sub> | 10.9<br><sub>6,10,15,7,16</sub> | 10.5 · 10.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>3,3,3,1,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.9<br><sub>2,4,4,1,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>0,2,0,1,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.3 | 1.7 | 16.4 |
| Noah Clowney | 99% | 22.8<br><sub>22,26,27,21,24</sub> | 9.0<br><sub>0,13,17,6,8</sub> | 8.5 · 8.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>2,2,5,3,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>2,1,1,3,2</sub> |  | 1.3<br><sub>0,3,3,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.5 | 0.6 | 1.1 | 14.4 |
| Danny Wolf | 91% | 21.8<br><sub>26,25,19,22,24</sub> | 8.8<br><sub>20,11,5,5,3</sub> | 7.5 · 7.5<br><sub>o 52% · u 48%</sub> | 4.8<br><sub>5,5,0,2,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>2,4,1,3,1</sub> |  | 1.2<br><sub>4,3,1,1,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.4 | 0.5 | 1.3 | 15.7 |
| Keon Ellis | 96% | 19.1<br><sub>8,16,23,17,24</sub> | 5.3<br><sub>0,6,7,0,6</sub> |  | 1.9<br><sub>1,0,2,1,4</sub> |  | 1.4<br><sub>1,0,3,1,4</sub> |  | 0.8<br><sub>0,2,1,0,1</sub> |  | 0.8 | 0.5 | 0.6 | 8.6 |
| Grant Nelson | 91% | 15.4<br><sub>-,8,13,21,20</sub> | 4.1<br><sub>-,2,1,0,6</sub> |  | 3.4<br><sub>-,1,6,5,2</sub> |  | 1.6<br><sub>-,2,0,4,1</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.8 | 0.8 | 9.1 |
| Chaney Johnson | 64% | 10.2<br><sub>-,-,-,12,-</sub> | 3.3<br><sub>-,-,-,7,-</sub> |  | 1.7<br><sub>-,-,-,2,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,1,-</sub> |  | 0.3 | 0.3 | 0.5 | 5.6 |
| Ben Saraf | 52% | 9.3<br><sub>-,-,-,9,-</sub> | 3.8<br><sub>-,-,-,4,-</sub> |  | 1.1<br><sub>-,-,-,2,-</sub> |  | 1.4<br><sub>-,-,-,2,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.1 | 1.0 | 6.3 |
| Terance Mann | 63% | 9.2<br><sub>-,3,2,7,-</sub> | 2.6<br><sub>-,0,0,2,-</sub> |  | 1.2<br><sub>-,0,0,0,-</sub> |  | 0.8<br><sub>-,0,0,0,-</sub> |  | 0.2<br><sub>-,0,0,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.6 |
| Tyler Bilodeau | 3% | 8.4 | 3.4 |  | 1.5 |  | 0.8 |  | 0.2 |  | 0.2 | 0.2 | 0.4 | 5.8 |
| Josh Minott | 52% | 7.9<br><sub>-,2,-,9,-</sub> | 4.1<br><sub>-,0,-,3,-</sub> |  | 1.4<br><sub>-,0,-,1,-</sub> |  | 0.4<br><sub>-,0,-,0,-</sub> |  | 0.5<br><sub>-,0,-,1,-</sub> |  | 0.4 | 0.2 | 0.5 | 6.0 |
| Drake Powell | 58% | 7.1<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.6 |
| Joshua Jefferson | 80% | 6.2<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 1.0 |

</details>


### LAL @ HOU
**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Walker Kessler PTS under 11.5 | LAL @ HOU | draftkings | 1.88 | 1.87 | 1.57 | 63.9% | 50.4% | 53.3% | +0.5% | +20.4% | 0.1% |

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic | 99% | 35.4<br><sub>37,36,33,39,36</sub> | 30.6<br><sub>29,25,28,31,38</sub> | 31.5 · 31.5<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>5,4,4,6,7</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 6.8<br><sub>7,8,8,8,6</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>2,2,3,1,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.7 | 0.5 | 4.0 | 43.7 |
| Austin Reaves | 98% | 33.6<br><sub>-,-,-,36,37</sub> | 20.2<br><sub>-,-,-,21,27</sub> | 20.5 · 20.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>-,-,-,8,8</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>-,-,-,1,6</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>-,-,-,5,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.4 | 3.0 | 28.0 |
| Walker Kessler | 99% | 29.6<br><sub>31,30,36,35,35</sub> | 10.3<br><sub>10,15,10,10,11</sub> | 11.5 · 11.5<br><sub>o 47% · u 53%</sub> | 9.8<br><sub>11,7,12,13,16</sub> | 9.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>1,2,0,4,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.1<br><sub>0,1,0,0,0</sub> |  | 0.8 | 1.7 | 1.5 | 21.8 |
| Quentin Grimes | 99% | 25.0<br><sub>35,35,30,26,24</sub> | 9.5<br><sub>20,13,9,9,7</sub> | 8.5 · 8.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>7,5,3,0,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>4,7,8,1,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3<br><sub>4,1,1,2,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.3 | 1.3 | 14.1 |
| Jake LaRavia | 98% | 24.0<br><sub>30,24,37,34,26</sub> | 6.2<br><sub>4,6,15,10,5</sub> | 5.5 · 5.5<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>6,3,10,3,6</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>2,0,1,0,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.6<br><sub>0,1,1,2,1</sub> | 0.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.5 | 0.9 | 11.4 |
| Matisse Thybulle | 99% | 20.6<br><sub>21,27,27,21,23</sub> | 5.3<br><sub>2,14,14,0,3</sub> | 5.5 · 5.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>1,1,4,2,2</sub> |  | 0.8<br><sub>3,1,0,2,0</sub> |  | 0.8<br><sub>0,4,2,0,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.8 | 0.7 | 0.7 | 8.2 |
| Ziaire Williams | 98% | 18.1<br><sub>18,28,19,16,20</sub> | 5.8<br><sub>7,5,9,0,5</sub> | 5.5 · 5.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>2,0,4,2,4</sub> |  | 0.9<br><sub>0,1,0,3,0</sub> |  | 0.8<br><sub>1,1,2,0,1</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 0.8 | 0.2 | 0.7 | 8.7 |
| Collin Sexton | 99% | 16.6<br><sub>20,18,23,15,15</sub> | 9.3<br><sub>12,10,12,12,6</sub> |  | 1.6<br><sub>0,1,2,4,2</sub> |  | 1.8<br><sub>1,4,4,0,1</sub> |  | 0.9<br><sub>1,0,2,1,0</sub> |  | 0.7 | 0.2 | 1.3 | 12.7 |
| Sandro Mamukelashvili | 99% | 15.8<br><sub>21,20,13,13,16</sub> | 5.8<br><sub>6,9,2,3,1</sub> |  | 3.2<br><sub>3,9,4,4,2</sub> |  | 1.0<br><sub>0,2,2,0,2</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.6 | 0.3 | 0.6 | 10.0 |
| Jarred Vanderbilt | 93% | 9.3<br><sub>12,10,12,6,9</sub> | 1.9<br><sub>0,4,1,0,0</sub> |  | 2.5<br><sub>5,4,2,1,1</sub> |  | 0.7<br><sub>3,2,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.2 | 0.4 | 5.1 |
| Arthur Kaluma | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Kevon Looney | 26% | 6.9<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.3 |
| Carson Cooper | 48% | 6.7<br><sub>2,-,-,-,-</sub> | 1.9<br><sub>2,-,-,-,-</sub> |  | 1.9<br><sub>1,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 4.2 |
| Cameron Carr | 52% | 6.2<br><sub>2,12,10,-,-</sub> | 2.8<br><sub>5,5,9,-,-</sub> |  | 0.8<br><sub>0,1,0,-,-</sub> |  | 0.3<br><sub>1,0,0,-,-</sub> |  | 0.2<br><sub>1,1,1,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.9 |
| Jaden Hardy | 36% | 6.2<br><sub>2,-,-,-,-</sub> | 3.4<br><sub>0,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>1,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 4.4 |
| Adou Thiero | 48% | 6.2<br><sub>6,-,-,-,-</sub> | 2.0<br><sub>0,-,-,-,-</sub> |  | 1.3<br><sub>1,-,-,-,-</sub> |  | 0.4<br><sub>1,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.8 |
| Chris Manon | 52% | 5.7<br><sub>-,-,-,-,-</sub> | 1.3<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 2.7 |

</details>

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant | 99% | 35.4<br><sub>32,35,33,33,25</sub> | 21.7<br><sub>21,16,32,20,16</sub> | 20.5 · 20.5<br><sub>o 50% · u 50%</sub> | 5.5<br><sub>2,4,9,10,2</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 4.4<br><sub>3,4,4,2,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>4,0,4,1,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.8 | 0.8 | 3.1 | 31.6 |
| Amen Thompson | 91% | 34.6<br><sub>31,26,28,36,26</sub> | 16.5<br><sub>15,22,20,18,20</sub> | 15.5 · 15.5<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>9,6,4,10,5</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>3,0,5,4,5</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 0.3<br><sub>0,0,1,0,0</sub> | 0.5<br><sub>o 23% · u 77%</sub> | 1.4 | 0.7 | 2.0 | 27.9 |
| Alperen Sengun | 96% | 34.2<br><sub>14,36,31,32,31</sub> | 20.6<br><sub>7,28,20,23,21</sub> | 19.5 · 19.5<br><sub>o 50% · u 50%</sub> | 9.4<br><sub>7,11,8,11,7</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 6.6<br><sub>1,10,7,11,4</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 0.8<br><sub>1,1,1,3,0</sub> | 0.5<br><sub>o 53% · u 47%</sub> | 1.3 | 0.9 | 2.9 | 36.6 |
| Jabari Smith Jr. | 99% | 33.5<br><sub>26,32,28,32,27</sub> | 14.4<br><sub>17,21,13,13,17</sub> | 13.5 · 13.5<br><sub>o 47% · u 53%</sub> | 6.3<br><sub>4,4,6,4,6</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>2,3,2,1,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>3,3,1,2,4</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.7 | 0.8 | 1.3 | 22.5 |
| Fred VanVleet | 91% | 32.4<br><sub>27,33,31,34,23</sub> | 13.5<br><sub>15,25,6,13,13</sub> | 12.5 · 12.5<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>2,1,2,3,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 5.7<br><sub>6,9,4,6,3</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>3,3,2,3,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.3 | 0.4 | 1.4 | 22.2 |
| Tari Eason | 99% | 22.7<br><sub>25,23,22,15,23</sub> | 9.2<br><sub>11,7,10,7,15</sub> | 8.5 · 8.5<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>4,6,4,2,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>3,1,4,0,4</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.0<br><sub>1,1,2,1,3</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.1 | 0.5 | 1.1 | 15.7 |
| Marcus Smart | 80% | 20.2<br><sub>18,23,25,18,21</sub> | 6.2<br><sub>4,3,4,4,6</sub> | 5.5 · 5.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>2,2,3,3,3</sub> |  | 2.4<br><sub>4,2,3,3,6</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.8<br><sub>1,1,0,0,2</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.0 | 0.3 | 1.3 | 10.8 |
| Reed Sheppard | 96% | 17.9<br><sub>25,14,17,15,19</sub> | 8.0<br><sub>20,0,5,7,9</sub> | 6.5 · 7.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>4,2,3,1,3</sub> |  | 2.3<br><sub>2,0,5,1,6</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4<br><sub>6,0,1,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.4 | 0.9 | 11.9 |
| Steven Adams | 58% | 13.4<br><sub>16,12,16,16,-</sub> | 3.6<br><sub>4,2,4,6,-</sub> |  | 4.7<br><sub>5,2,6,7,-</sub> |  | 0.8<br><sub>2,2,0,1,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.4 | 0.4 | 0.7 | 9.1 |
| Bogdan Bogdanovic | 98% | 11.5<br><sub>11,5,9,10,13</sub> | 4.3<br><sub>1,0,2,5,2</sub> |  | 1.4<br><sub>3,1,1,0,3</sub> |  | 1.2<br><sub>0,0,2,1,2</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.3 | 0.1 | 0.5 | 6.8 |
| Clint Capela | 48% | 9.9<br><sub>-,-,-,-,8</sub> | 2.8<br><sub>-,-,-,-,2</sub> |  | 3.5<br><sub>-,-,-,-,3</sub> |  | 0.7<br><sub>-,-,-,-,2</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.6 | 0.5 | 7.0 |
| Oscar Tshiebwe | 80% | 7.8<br><sub>11,-,-,-,7</sub> | 3.0<br><sub>4,-,-,-,0</sub> |  | 3.2<br><sub>4,-,-,-,0</sub> |  | 0.5<br><sub>3,-,-,-,0</sub> |  | 0.0<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 6.7 |
| Bruce Thornton | 58% | 6.1<br><sub>1,-,-,-,6</sub> | 2.9<br><sub>0,-,-,-,6</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.4<br><sub>0,-,-,-,0</sub> |  | 0.3<br><sub>0,-,-,-,2</sub> |  | 0.2 | 0.1 | 0.3 | 3.6 |
| Jae'Sean Tate | 52% | 5.8<br><sub>1,-,-,-,4</sub> | 1.8<br><sub>0,-,-,-,2</sub> |  | 1.3<br><sub>0,-,-,-,0</sub> |  | 0.4<br><sub>1,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.2 | 3.5 |

</details>


### BOS @ DAL
Out: Sergio de Larrea (DAL), Dereck Lively II (DAL), Caleb Martin (DAL), Devin Carter (BOS), Paul George (BOS)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Neemias Queta PTS over 11.5 (12+) | BOS @ DAL | draftkings | 2.12 | 2.06 | 2.19 | 45.7% | 49.4% | 48.6% | +3.0% | -3.0% | 0.7% |
| Derrick White PTS under 14.5 | BOS @ DAL | draftkings | 2.00 | 1.94 | 1.69 | 59.2% | 49.3% | 51.4% | +2.9% | +18.4% | 0.7% |
| Baylor Scheierman PTS over 5.5 (6+) | BOS @ DAL | draftkings | 1.89 | 1.86 | 1.55 | 64.5% | 50.9% | 53.9% | +1.9% | +22.0% | 0.5% |

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 100% | 34.8<br><sub>-,38,37,38,31</sub> | 27.3<br><sub>-,27,41,20,23</sub> | 28.5 · 27.5<br><sub>o 49% · u 51%</sub> | 8.0<br><sub>-,10,6,9,7</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 6.7<br><sub>-,6,8,5,7</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>-,4,6,1,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.5 | 3.4 | 42.0 |
| Derrick White | 100% | 30.5<br><sub>-,32,30,31,27</sub> | 13.9<br><sub>-,14,6,13,14</sub> | 14.5 · 14.5<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>-,3,7,3,5</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>-,5,5,0,5</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>-,2,2,2,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.9 | 0.7 | 1.5 | 22.5 |
| Payton Pritchard | 99% | 29.4<br><sub>34,28,28,35,27</sub> | 14.8<br><sub>9,5,14,10,9</sub> | 14.5 · 14.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>6,1,4,3,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>8,4,2,4,9</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>0,1,4,2,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.1 | 1.4 | 23.2 |
| Neemias Queta | 100% | 26.2<br><sub>30,30,25,33,21</sub> | 11.7<br><sub>15,6,21,11,12</sub> | 10.5 · 10.5<br><sub>o 51% · u 49%</sub> | 9.2<br><sub>7,10,5,22,6</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>1,4,2,3,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.1<br><sub>1,0,0,0,0</sub> | 0.5<br><sub>o 14% · u 86%</sub> | 0.6 | 1.2 | 1.6 | 23.2 |
| Sam Hauser | 99% | 25.1<br><sub>31,22,22,25,27</sub> | 8.6<br><sub>14,3,4,8,8</sub> | 9.5 · 9.5<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>6,1,3,2,5</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>2,2,1,0,1</sub> |  | 1.7<br><sub>4,1,1,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.5 | 0.2 | 0.3 | 13.8 |
| Baylor Scheierman | 100% | 23.2<br><sub>18,15,19,12,18</sub> | 7.5<br><sub>4,3,8,3,10</sub> | 5.5 · –<br><sub>o 54% · u 46%</sub> | 4.4<br><sub>3,4,4,3,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>1,1,1,0,1</sub> |  | 1.2<br><sub>0,1,2,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.1 | 0.8 | 13.8 |
| Jordan Walsh | 100% | 17.6<br><sub>8,9,5,-,-</sub> | 5.2<br><sub>1,2,0,-,-</sub> |  | 3.5<br><sub>4,0,2,-,-</sub> |  | 0.8<br><sub>0,0,1,-,-</sub> |  | 0.6<br><sub>0,0,0,-,-</sub> |  | 0.8 | 0.4 | 0.6 | 9.7 |
| Luka Garza | 99% | 14.8<br><sub>17,17,18,15,15</sub> | 6.3<br><sub>5,10,7,4,6</sub> |  | 3.3<br><sub>5,5,4,2,0</sub> |  | 1.2<br><sub>1,0,0,0,0</sub> |  | 0.6<br><sub>0,0,1,0,2</sub> |  | 0.3 | 0.3 | 0.7 | 10.9 |
| Hugo Gonzalez | 98% | 14.3<br><sub>17,22,9,16,17</sub> | 4.2<br><sub>5,6,0,9,0</sub> | 5.5 · –<br><sub>o 46% · u 54%</sub> | 2.9<br><sub>4,2,5,3,0</sub> |  | 0.7<br><sub>1,0,0,1,1</sub> |  | 0.4<br><sub>1,2,0,1,0</sub> |  | 0.5 | 0.3 | 0.7 | 7.8 |
| Mitchell Robinson | 98% | 14.1<br><sub>-,-,-,-,-</sub> | 4.3<br><sub>-,-,-,-,-</sub> |  | 5.3<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.7 | 0.7 | 10.3 |
| Chris Cenac Jr. | 67% | 11.3<br><sub>12,5,6,-,12</sub> | 4.0<br><sub>2,0,0,-,0</sub> |  | 3.3<br><sub>3,2,2,-,5</sub> |  | 0.7<br><sub>0,0,1,-,2</sub> |  | 0.3<br><sub>0,0,0,-,0</sub> |  | 0.4 | 0.1 | 0.8 | 7.9 |
| Mike Conley | 52% | 11.0<br><sub>18,16,-,-,7</sub> | 4.1<br><sub>19,6,-,-,6</sub> |  | 1.3<br><sub>4,2,-,-,1</sub> |  | 1.7<br><sub>2,4,-,-,0</sub> |  | 0.6<br><sub>4,2,-,-,2</sub> |  | 0.5 | 0.1 | 0.5 | 7.1 |
| Ron Harper Jr. | 80% | 10.2<br><sub>13,6,8,6,12</sub> | 4.2<br><sub>3,5,2,0,5</sub> |  | 1.3<br><sub>0,1,0,1,1</sub> |  | 0.7<br><sub>1,0,0,0,0</sub> |  | 0.5<br><sub>1,1,0,0,0</sub> |  | 0.4 | 0.2 | 0.3 | 6.1 |
| Amari Williams | 23% | 5.8<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 3.8 |

</details>

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg | 100% | 35.5<br><sub>34,36,31,31,42</sub> | 21.9<br><sub>33,22,28,24,34</sub> | 22.5 · 22.5<br><sub>o 49% · u 51%</sub> | 7.0<br><sub>5,6,3,6,7</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 6.4<br><sub>9,8,4,12,8</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>3,3,3,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.3 | 0.9 | 2.8 | 35.3 |
| Kyrie Irving | 100% | 34.4<br><sub>29,35,27,34,-</sub> | 19.6<br><sub>17,25,16,11,-</sub> | 19.5 · 19.5<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>6,6,1,5,-</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>5,4,8,6,-</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>1,3,4,1,-</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.4 | 1.8 | 28.5 |
| P.J. Washington | 99% | 29.7<br><sub>25,-,-,25,25</sub> | 12.1<br><sub>21,-,-,14,7</sub> | 12.5 · 12.5<br><sub>o 46% · u 54%</sub> | 6.6<br><sub>5,-,-,6,6</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 1.4<br><sub>2,-,-,0,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>5,-,-,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.8 | 1.5 | 20.1 |
| Zaccharie Risacher | 100% | 27.3<br><sub>18,29,28,21,31</sub> | 10.1<br><sub>3,11,15,12,10</sub> | 9.5 · 9.5<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>3,7,8,6,6</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 1.2<br><sub>0,1,2,1,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.1<br><sub>1,1,0,1,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.8 | 0.8 | 1.2 | 17.2 |
| Naji Marshall | 97% | 26.1<br><sub>27,14,25,22,31</sub> | 11.2<br><sub>12,4,6,14,14</sub> | 10.5 · 10.5<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>5,3,0,1,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 3.1<br><sub>2,1,4,2,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0<br><sub>2,0,1,1,2</sub> |  | 1.0 | 0.1 | 1.4 | 17.8 |
| Daniel Gafford | 100% | 25.0<br><sub>24,31,28,27,21</sub> | 9.5<br><sub>6,10,10,13,8</sub> | 7.5 · 7.5<br><sub>o 54% · u 46%</sub> | 6.9<br><sub>6,10,4,6,8</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.7<br><sub>2,3,4,3,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.4 | 1.2 | 18.1 |
| Max Christie | 100% | 20.0<br><sub>8,24,16,4,20</sub> | 7.0<br><sub>5,13,3,2,16</sub> | 5.5 · –<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>1,4,2,1,3</sub> |  | 1.1<br><sub>2,0,0,0,2</sub> |  | 1.1<br><sub>1,3,1,0,2</sub> |  | 0.5 | 0.2 | 0.9 | 10.5 |
| Morez Johnson Jr. | 99% | 19.3<br><sub>15,17,20,19,26</sub> | 6.2<br><sub>3,9,7,9,4</sub> | 6.5 · 6.5<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>1,7,6,10,4</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>1,2,2,1,4</sub> |  | 0.4<br><sub>0,1,1,1,0</sub> |  | 0.4 | 0.1 | 1.1 | 12.0 |
| Walter Clayton Jr. | 98% | 17.9<br><sub>27,25,21,14,18</sub> | 6.4<br><sub>8,16,9,5,9</sub> |  | 2.4<br><sub>2,5,0,2,0</sub> |  | 2.7<br><sub>7,1,3,2,3</sub> |  | 0.9<br><sub>2,2,2,1,1</sub> |  | 0.5 | 0.1 | 1.2 | 11.5 |
| Santi Aldama | 98% | 13.8<br><sub>6,9,16,10,12</sub> | 5.5<br><sub>0,0,9,3,6</sub> |  | 3.2<br><sub>0,1,4,1,3</sub> |  | 1.0<br><sub>0,0,1,0,2</sub> |  | 0.6<br><sub>0,0,1,1,0</sub> |  | 0.3 | 0.3 | 0.7 | 9.7 |
| Marcus Sasser | 43% | 8.7<br><sub>4,-,-,-,-</sub> | 2.8<br><sub>0,-,-,-,-</sub> |  | 0.7<br><sub>2,-,-,-,-</sub> |  | 0.9<br><sub>1,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.5 |
| Moussa Cisse | 52% | 6.1<br><sub>4,-,-,2,-</sub> | 1.8<br><sub>0,-,-,0,-</sub> |  | 2.1<br><sub>1,-,-,0,-</sub> |  | 0.1<br><sub>0,-,-,0,-</sub> |  | 0.0<br><sub>0,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.3 | 4.0 |
| Jett Howard | 47% | 5.8<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.2 | 3.2 |

</details>


### SAS @ MIL
Out: Kasparas Jakucionis (MIL), Jaime Jaquez Jr. (MIL), Kam Jones (MIL), Cormac Ryan (MIL), Myles Turner (MIL), Dylan Harper (SAS), Tobias Harris (SAS), Victor Wembanyama (SAS)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nate Ament PTS over 7.5 (8+) | SAS @ MIL | pointsbetau | 1.95 | 1.87 | 1.73 | 57.8% | 52.1% | 53.4% | +4.2% | +12.9% | 1.1% |
| Ryan Rollins REB over 4.5 (5+) | SAS @ MIL | draftkings | 2.24 | 2.22 | 1.77 | 56.6% | 41.8% | 45.0% | +0.9% | +26.8% | 0.2% |
| Brayden Burries PTS over 12.5 (13+) | SAS @ MIL | sportsbet | 1.90 | 1.89 | 1.63 | 61.2% | 50.8% | 53.0% | +0.9% | +16.3% | 0.2% |
| Ryan Rollins PTS over 13.5 (14+) | SAS @ MIL | tab | 2.00 | 1.99 | 1.69 | 59.2% | 47.9% | 50.3% | +0.7% | +18.4% | 0.2% |
| De'Aaron Fox PTS under 16.5 | SAS @ MIL | draftkings | 1.97 | 1.97 | 1.78 | 56.1% | 49.4% | 50.8% | +0.2% | +10.6% | 0.0% |
| De'Aaron Fox PTS under 17.5 | SAS @ MIL | tab | 1.85 | 1.85 | 1.63 | 61.4% | 52.1% | 54.2% | +0.1% | +13.4% | 0.0% |

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle | 100% | 32.4<br><sub>29,37,34,36,31</sub> | 23.0<br><sub>19,28,20,26,17</sub> | 22.5 · 22.5<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>3,8,6,4,4</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 7.6<br><sub>6,11,9,9,9</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>5,4,2,4,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.3 | 2.8 | 36.4 |
| Devin Vassell | 100% | 31.9<br><sub>26,34,38,35,23</sub> | 15.7<br><sub>10,16,18,5,8</sub> | 16.5 · 16.5<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>3,6,3,5,2</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>2,2,1,3,3</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 2.2<br><sub>2,4,3,1,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.5 | 1.0 | 23.4 |
| Julian Champagnie | 100% | 31.6<br><sub>25,30,37,31,30</sub> | 14.4<br><sub>9,22,11,7,14</sub> | 13.5 · 14.5<br><sub>o 51% · u 49%</sub> | 6.0<br><sub>3,7,4,4,10</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>3,3,1,3,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.7<br><sub>3,6,1,1,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.5 | 0.9 | 22.5 |
| De'Aaron Fox | 100% | 30.3<br><sub>26,-,-,30,26</sub> | 16.4<br><sub>5,-,-,12,2</sub> | 16.5 · 17.5<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>2,-,-,5,0</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 6.1<br><sub>10,-,-,2,3</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.3<br><sub>0,-,-,0,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.3 | 0.3 | 2.2 | 26.6 |
| Keldon Johnson | 99% | 27.2<br><sub>23,26,33,19,21</sub> | 13.3<br><sub>10,12,3,3,9</sub> | 12.5 · 12.5<br><sub>o 51% · u 49%</sub> | 6.3<br><sub>4,4,12,4,2</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>4,5,2,0,1</sub> |  | 1.0<br><sub>2,0,0,1,1</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 0.8 | 0.2 | 1.3 | 22.3 |
| Luke Kornet | 100% | 23.0<br><sub>10,29,13,13,11</sub> | 6.8<br><sub>0,18,4,4,0</sub> | 8.5 · 8.5<br><sub>o 44% · u 56%</sub> | 7.0<br><sub>3,11,5,2,1</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>0,3,3,1,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 0.6 | 16.2 |
| Carter Bryant | 98% | 22.7<br><sub>20,12,14,14,25</sub> | 9.0<br><sub>8,0,2,3,9</sub> |  | 4.7<br><sub>3,3,6,3,8</sub> |  | 1.7<br><sub>0,2,1,0,3</sub> |  | 1.5<br><sub>2,0,0,1,3</sub> |  | 0.6 | 0.5 | 0.8 | 15.4 |
| Harrison Barnes | 97% | 18.5<br><sub>21,26,15,3,5</sub> | 7.6<br><sub>3,9,5,0,6</sub> | 6.5 · 6.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>5,2,0,0,0</sub> |  | 1.2<br><sub>2,2,1,0,1</sub> |  | 1.1<br><sub>0,1,1,0,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.4 | 0.1 | 0.5 | 11.2 |
| Jordan McLaughlin | 71% | 15.3<br><sub>18,14,15,-,5</sub> | 5.2<br><sub>0,6,4,-,0</sub> |  | 2.4<br><sub>3,2,2,-,1</sub> |  | 2.2<br><sub>2,0,0,-,2</sub> |  | 0.5<br><sub>0,0,0,-,0</sub> |  | 1.1 | 0.1 | 0.6 | 9.8 |
| Ja'Kobi Gillespie | 67% | 11.5<br><sub>-,15,7,-,-</sub> | 4.2<br><sub>-,3,0,-,-</sub> |  | 1.5<br><sub>-,2,1,-,-</sub> |  | 1.0<br><sub>-,4,0,-,-</sub> |  | 0.5<br><sub>-,1,0,-,-</sub> |  | 0.5 | 0.1 | 0.3 | 6.6 |
| Tarris Reed Jr. | 58% | 11.0<br><sub>6,15,-,-,6</sub> | 3.9<br><sub>0,7,-,-,0</sub> |  | 4.3<br><sub>4,7,-,-,1</sub> |  | 0.7<br><sub>0,1,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.4 | 0.5 | 0.7 | 8.9 |
| Maliq Brown | 88% | 8.5<br><sub>-,1,-,-,-</sub> | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 1.4<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 2.2 |
| David Jones Garcia | 52% | 8.0<br><sub>4,2,-,-,-</sub> | 3.5<br><sub>0,2,-,-,-</sub> |  | 1.4<br><sub>1,0,-,-,-</sub> |  | 1.0<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 5.9 |

</details>

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro | 100% | 34.7<br><sub>40,37,37,35,-</sub> | 21.6<br><sub>50,32,28,20,-</sub> | 21.5 · 21.5<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>11,6,2,3,-</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.4<br><sub>7,8,5,4,-</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.7<br><sub>7,4,3,2,-</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.3 | 2.7 | 31.9 |
| Ryan Rollins | 100% | 32.5<br><sub>28,22,19,30,38</sub> | 15.8<br><sub>8,6,2,12,28</sub> | 12.5 · 13.5<br><sub>o 55% · u 45%</sub> | 5.1<br><sub>6,1,3,4,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.8<br><sub>1,3,3,6,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>0,0,0,2,7</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.4 | 0.4 | 2.7 | 26.7 |
| Brayden Burries | 99% | 32.3<br><sub>26,29,22,28,37</sub> | 15.2<br><sub>26,14,3,23,20</sub> | 12.5 · 12.5<br><sub>o 53% · u 47%</sub> | 7.2<br><sub>8,10,3,6,7</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 3.9<br><sub>4,4,3,1,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>2,1,0,2,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.3 | 2.0 | 26.2 |
| Kyle Kuzma | 100% | 31.6<br><sub>33,32,31,30,-</sub> | 14.0<br><sub>12,18,13,11,-</sub> | 13.5 · 13.5<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>5,5,3,3,-</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>1,3,2,3,-</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>2,2,3,3,-</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.5 | 1.8 | 22.2 |
| Kel'el Ware | 100% | 29.6<br><sub>22,23,22,20,31</sub> | 13.4<br><sub>6,9,13,7,30</sub> | 12.5 · 13.5<br><sub>o 52% · u 48%</sub> | 9.6<br><sub>8,3,14,7,13</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>3,0,2,2,1</sub> |  | 1.3<br><sub>0,1,1,1,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.8 | 1.4 | 1.6 | 24.7 |
| Nate Ament | 100% | 26.2<br><sub>14,25,21,13,20</sub> | 9.0<br><sub>2,7,8,0,2</sub> | 8.5 · 7.5<br><sub>o 55% · u 45%</sub> | 4.5<br><sub>1,4,3,4,7</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.3<br><sub>0,1,0,1,1</sub> |  | 1.1<br><sub>0,0,2,0,0</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 0.6 | 0.4 | 1.2 | 14.8 |
| Pete Nance | 97% | 23.8<br><sub>-,-,-,9,28</sub> | 6.6<br><sub>-,-,-,0,9</sub> |  | 3.6<br><sub>-,-,-,0,4</sub> |  | 1.7<br><sub>-,-,-,0,3</sub> |  | 0.9<br><sub>-,-,-,0,1</sub> |  | 0.6 | 0.4 | 0.8 | 11.9 |
| Ousmane Dieng | 58% | 21.3<br><sub>-,-,-,-,28</sub> | 7.0<br><sub>-,-,-,-,13</sub> |  | 3.6<br><sub>-,-,-,-,9</sub> |  | 2.7<br><sub>-,-,-,-,9</sub> |  | 0.9<br><sub>-,-,-,-,3</sub> |  | 0.6 | 0.3 | 1.1 | 13.2 |
| AJ Green | 83% | 18.7<br><sub>12,-,5,5,24</sub> | 6.0<br><sub>9,-,0,0,5</sub> |  | 1.8<br><sub>0,-,0,1,2</sub> |  | 1.3<br><sub>0,-,0,0,3</sub> |  | 1.1<br><sub>3,-,0,0,1</sub> |  | 0.3 | 0.1 | 0.6 | 9.1 |
| Gary Trent Jr. | 58% | 17.9<br><sub>-,5,-,-,20</sub> | 6.7<br><sub>-,0,-,-,4</sub> |  | 1.3<br><sub>-,0,-,-,2</sub> |  | 0.9<br><sub>-,0,-,-,1</sub> |  | 1.1<br><sub>-,0,-,-,0</sub> |  | 0.6 | 0.1 | 0.6 | 8.9 |
| Jericho Sims | 38% | 13.5<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.6 | 7.2 |
| Caris LeVert | 58% | 11.4<br><sub>5,8,12,6,-</sub> | 3.6<br><sub>0,0,2,2,-</sub> |  | 1.6<br><sub>1,0,1,1,-</sub> |  | 1.3<br><sub>0,0,2,0,-</sub> |  | 0.3<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.3 | 0.5 | 6.5 |

</details>


### NOP @ SAC
Out: Zach LaVine (SAC), Jonathan Mogbo (SAC), Maxime Raynaud (SAC), Ben Simmons (SAC), Herbert Jones (NOP), Yves Missi (NOP), Trey Murphy III (NOP), Dejounte Murray (NOP)

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jeremiah Fears | 99% | 35.0<br><sub>38,34,40,28,37</sub> | 19.7<br><sub>22,29,7,11,11</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>7,5,7,1,2</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 6.3<br><sub>5,4,11,4,5</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>3,2,0,0,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.8 | 0.5 | 3.1 | 30.9 |
| Zion Williamson | 88% | 34.7<br><sub>37,-,40,31,-</sub> | 23.9<br><sub>22,-,25,25,-</sub> | 23.5 · –<br><sub>o 49% · u 51%</sub> | 6.1<br><sub>6,-,4,7,-</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.7<br><sub>7,-,0,5,-</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 0.2<br><sub>0,-,0,0,-</sub> |  | 1.5 | 0.6 | 2.4 | 33.7 |
| Saddiq Bey | 99% | 34.1<br><sub>37,32,40,25,31</sub> | 16.9<br><sub>21,2,21,8,6</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>6,5,4,6,7</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 3.1<br><sub>3,2,3,3,5</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>4,0,2,0,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.2 | 1.2 | 25.4 |
| Derik Queen | 99% | 28.9<br><sub>18,35,21,16,31</sub> | 14.6<br><sub>11,15,11,11,22</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 8.7<br><sub>7,15,9,8,12</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>3,0,2,2,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.6<br><sub>0,0,0,0,2</sub> |  | 1.3 | 1.0 | 2.3 | 26.5 |
| Jordan Poole | 91% | 28.0<br><sub>13,31,27,23,24</sub> | 16.2<br><sub>6,25,28,16,23</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>0,3,0,5,1</sub> |  | 3.6<br><sub>1,2,3,2,0</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.7<br><sub>2,3,6,3,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.3 | 1.5 | 22.4 |
| Trendon Watford | 88% | 23.7<br><sub>-,-,-,18,24</sub> | 8.2<br><sub>-,-,-,0,10</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>-,-,-,6,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>-,-,-,3,1</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.8 | 0.5 | 1.3 | 15.2 |
| Bennedict Mathurin | 92% | 18.4<br><sub>-,-,-,-,-</sub> | 8.2<br><sub>-,-,-,-,-</sub> |  | 3.0<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 1.0 | 12.8 |
| Jaron Pierre Jr. | 67% | 18.1<br><sub>4,25,-,-,-</sub> | 7.5<br><sub>3,6,-,-,-</sub> |  | 2.6<br><sub>2,5,-,-,-</sub> |  | 1.3<br><sub>0,0,-,-,-</sub> |  | 1.1<br><sub>1,2,-,-,-</sub> |  | 0.6 | 0.2 | 0.7 | 11.4 |
| Karlo Matkovic | 84% | 18.0<br><sub>8,15,13,-,4</sub> | 6.1<br><sub>0,3,5,-,0</sub> |  | 3.9<br><sub>2,3,4,-,0</sub> |  | 1.0<br><sub>0,0,1,-,0</sub> |  | 0.7<br><sub>0,1,1,-,0</sub> |  | 0.6 | 0.7 | 0.7 | 11.0 |
| Bryce McGowens | 67% | 14.6<br><sub>-,-,6,-,11</sub> | 4.8<br><sub>-,-,2,-,3</sub> |  | 1.8<br><sub>-,-,1,-,3</sub> |  | 1.0<br><sub>-,-,1,-,1</sub> |  | 0.4<br><sub>-,-,0,-,0</sub> |  | 0.7 | 0.2 | 0.5 | 7.6 |
| DeAndre Jordan | 30% | 14.1<br><sub>-,-,-,-,-</sub> | 4.2<br><sub>-,-,-,-,-</sub> |  | 5.4<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.7 | 0.6 | 10.4 |
| AJ Johnson | 38% | 11.1<br><sub>-,8,-,-,-</sub> | 3.4<br><sub>-,0,-,-,-</sub> |  | 1.3<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.5 |

</details>

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 37.5<br><sub>36,40,33,37,38</sub> | 26.9<br><sub>18,21,12,22,31</sub> | 26.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>1,6,1,4,6</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.7<br><sub>12,8,4,9,5</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>2,2,0,3,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.3 | 4.0 | 38.2 |
| De'Andre Hunter | 91% | 34.8<br><sub>37,41,38,39,30</sub> | 16.3<br><sub>30,20,15,15,4</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 5.2<br><sub>6,6,7,7,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.5<br><sub>2,2,8,3,1</sub> |  | 2.1<br><sub>5,2,1,3,0</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.8 | 0.3 | 1.7 | 23.9 |
| Domantas Sabonis | 99% | 33.2<br><sub>38,32,30,37,31</sub> | 16.9<br><sub>19,15,20,27,14</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 14.0<br><sub>16,17,12,10,19</sub> | 12.5<br><sub>o 55% · u 45%</sub> | 5.8<br><sub>1,4,8,6,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 0.3<br><sub>1,0,0,1,0</sub> |  | 0.8 | 0.3 | 2.8 | 36.8 |
| Keegan Murray | 98% | 32.9<br><sub>40,40,39,42,18</sub> | 13.1<br><sub>13,15,14,18,2</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>7,12,2,4,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>4,0,1,2,0</sub> |  | 1.6<br><sub>2,0,2,2,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 1.1 | 1.1 | 20.3 |
| Emanuel Sharp | 99% | 22.1<br><sub>10,16,13,25,28</sub> | 7.1<br><sub>3,3,0,9,9</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>0,0,1,2,2</sub> |  | 1.4<br><sub>1,0,2,3,2</sub> |  | 1.2<br><sub>1,1,0,3,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.2 | 0.9 | 10.3 |
| Malik Monk | 99% | 21.6<br><sub>12,10,16,13,27</sub> | 11.8<br><sub>2,3,15,5,15</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>0,0,3,0,3</sub> |  | 4.0<br><sub>3,1,4,4,1</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>0,0,4,0,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.7 | 0.4 | 1.8 | 17.7 |
| Precious Achiuwa | 99% | 20.9<br><sub>-,22,10,17,20</sub> | 9.7<br><sub>-,5,9,11,18</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 5.8<br><sub>-,7,3,4,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.2<br><sub>-,1,0,2,1</sub> |  | 0.3<br><sub>-,0,0,1,1</sub> |  | 0.8 | 0.8 | 1.0 | 16.7 |
| Leaky Black | 93% | 18.3<br><sub>19,4,13,20,19</sub> | 4.3<br><sub>0,2,3,3,0</sub> |  | 3.4<br><sub>3,0,3,4,5</sub> |  | 1.3<br><sub>1,0,3,2,1</sub> |  | 0.6<br><sub>0,0,1,1,0</sub> |  | 0.9 | 0.5 | 0.5 | 9.0 |
| Dylan Cardwell | 98% | 15.4<br><sub>10,6,11,9,16</sub> | 4.5<br><sub>0,0,0,0,2</sub> |  | 5.7<br><sub>4,1,7,3,4</sub> |  | 1.1<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.4 | 0.8 | 11.3 |
| Gabe Vincent | 71% | 13.5<br><sub>-,-,3,-,13</sub> | 4.1<br><sub>-,-,0,-,3</sub> |  | 1.3<br><sub>-,-,0,-,1</sub> |  | 1.1<br><sub>-,-,0,-,0</sub> |  | 0.6<br><sub>-,-,0,-,1</sub> |  | 0.5 | 0.2 | 0.5 | 6.6 |
| Daeqwon Plowden | 52% | 9.9<br><sub>-,-,1,-,-</sub> | 4.2<br><sub>-,-,1,-,-</sub> |  | 1.1<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 5.9 |
| Alex Karaban | 52% | 8.0<br><sub>-,-,1,2,-</sub> | 1.5<br><sub>-,-,0,0,-</sub> |  | 1.4<br><sub>-,-,0,1,-</sub> |  | 0.4<br><sub>-,-,0,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.3 |
| Mason Plumlee | 30% | 7.2<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 5.2 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-11-30/`._
