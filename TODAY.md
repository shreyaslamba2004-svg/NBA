# NBA model · Thu 31 Dec 2026 (US date)

Updated **Fri 01 Jan, 06:38 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-31/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nate Ament PTS under 9.5 | MIL @ ATL | draftkings | 2.00 | 1.90 | 1.57 | 63.8% | 48.9% | 52.7% | +5.4% | +27.7% | 1.4% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander PRA over 64.5 (65+) | MIA @ OKC | draftkings | 26.00 | 18.38 | 9.27 | 10.8% | 3.6% | 5.4% | +41.4% | +180.6% | 0.4% |
| Keegan Murray REB over 7.5 (8+) | BKN @ SAC | draftkings | 16.20 | 13.53 | 8.26 | 12.1% | 5.8% | 7.4% | +19.8% | +96.2% | 0.3% |
| Kel'el Ware AST over 3.5 (4+) | MIL @ ATL | draftkings | 7.10 | 5.95 | 3.65 | 27.4% | 13.2% | 16.8% | +19.4% | +94.6% | 0.8% |
| Kel'el Ware AST over 5.5 (6+) | MIL @ ATL | draftkings | 29.00 | 24.81 | 15.69 | 6.4% | 3.2% | 4.0% | +16.9% | +84.9% | 0.1% |
| Keegan Murray REB over 5.5 (6+) | BKN @ SAC | draftkings | 5.35 | 4.71 | 3.10 | 32.2% | 17.5% | 21.2% | +13.7% | +72.4% | 0.8% |
| Domantas Sabonis AST over 7.5 (8+) | BKN @ SAC | draftkings | 15.20 | 13.66 | 9.31 | 10.7% | 6.2% | 7.3% | +11.3% | +63.2% | 0.2% |
| Trey Lyles REB over 9.5 (10+) | DEN @ MIN | draftkings | 10.00 | 9.22 | 6.58 | 15.2% | 9.3% | 10.8% | +8.5% | +52.1% | 0.2% |
| Marvin Bagley III REB over 7.5 (8+) | DEN @ MIN | draftkings | 7.20 | 6.69 | 4.83 | 20.7% | 13.0% | 14.9% | +7.7% | +49.0% | 0.3% |
| Bennett Stirtz PRA over 24.5 (25+) | MIA @ OKC | draftkings | 13.60 | 12.66 | 9.18 | 10.9% | 6.9% | 7.9% | +7.4% | +48.1% | 0.1% |
| Shai Gilgeous-Alexander AST over 11.5 (12+) | MIA @ OKC | draftkings | 21.00 | 19.65 | 14.38 | 7.0% | 4.5% | 5.1% | +6.9% | +46.0% | 0.1% |
| Shai Gilgeous-Alexander AST over 9.5 (10+) | MIA @ OKC | draftkings | 8.20 | 7.69 | 5.65 | 17.7% | 11.4% | 13.0% | +6.7% | +45.1% | 0.2% |
| Zach LaVine AST over 5.5 (6+) | BKN @ SAC | draftkings | 16.80 | 15.77 | 11.65 | 8.6% | 5.6% | 6.3% | +6.4% | +44.2% | 0.1% |
| Domantas Sabonis AST over 5.5 (6+) | BKN @ SAC | draftkings | 4.75 | 4.47 | 3.32 | 30.1% | 19.7% | 22.4% | +6.2% | +43.1% | 0.4% |
| Wendell Carter Jr. AST over 3.5 (4+) | ORL @ IND | draftkings | 7.80 | 7.37 | 5.50 | 18.2% | 12.0% | 13.6% | +5.9% | +41.9% | 0.2% |
| Ayo Dosunmu AST over 7.5 (8+) | DEN @ MIN | draftkings | 12.00 | 11.35 | 8.48 | 11.8% | 7.8% | 8.8% | +5.8% | +41.5% | 0.1% |
| Marvin Bagley III REB over 9.5 (10+) | DEN @ MIN | draftkings | 16.40 | 15.50 | 11.61 | 8.6% | 5.7% | 6.5% | +5.7% | +41.3% | 0.1% |
| Jaden McDaniels AST over 5.5 (6+) | DEN @ MIN | draftkings | 5.89 | 5.57 | 4.17 | 24.0% | 15.9% | 17.9% | +5.7% | +41.3% | 0.3% |
| Bennett Stirtz PA over 19.5 (20+) | MIA @ OKC | draftkings | 9.40 | 8.90 | 6.66 | 15.0% | 9.9% | 11.2% | +5.7% | +41.2% | 0.2% |
| Jared McCain PTS over 29.5 (30+) | MIA @ OKC | draftkings | 12.20 | 11.57 | 8.71 | 11.5% | 7.7% | 8.6% | +5.4% | +40.1% | 0.1% |
| Trey Lyles REB over 7.5 (8+) | DEN @ MIN | draftkings | 4.20 | 3.99 | 3.01 | 33.2% | 22.2% | 25.1% | +5.3% | +39.6% | 0.4% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| OG Anunoby AST over 2.5 (3+) | NYK @ PHX | draftkings | 2.40 | 2.22 | 3.24 | 30.8% | 49.9% | 45.0% | +8.0% | -26.0% | 1.4% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| MIL @ ATL | Fri 01 Jan 07:00 | 103.5–114.4 | MIL 22% | 4.48 / 1.29 | ATL -10.5 | 217.5 | ATL -11.5 covers 48%; o228.5 28% |
| LAC @ CLE | Fri 01 Jan 07:00 | 107.4–116.6 | LAC 26% | 3.90 / 1.34 | CLE -9.5 | 223.5 | CLE -11.5 covers 44%; o229.5 38% |
| ORL @ IND | Fri 01 Jan 07:00 | 108.8–112.1 | ORL 41% | 2.45 / 1.69 | IND -3.5 | 220.5 | IND -1.5 covers 56%; o216.5 59% |
| DEN @ MIN | Fri 01 Jan 08:00 | 114.6–112.4 | DEN 56% | 1.77 / 2.29 | MIN +2.5 | 226.5 | MIN +1.5 covers 47%; o230.5 42% |
| BKN @ SAC | Fri 01 Jan 10:00 | 113.6–109.0 | BKN 63% | 1.60 / 2.68 | SAC +4.5 | 222.5 | SAC +4.5 covers 50%; o224.5 45% |
| LAL @ NOP | Fri 01 Jan 12:00 | 121.9–105.9 | LAL 87% | 1.15 / 7.79 | NOP +15.5 | 227.5 | NOP +10.5 covers 35%; o225.5 54% |
| MIA @ OKC | Fri 01 Jan 12:00 | 113.8–117.6 | MIA 39% | 2.59 / 1.63 | OKC -4.5 | 231.5 | OKC -2.5 covers 55%; o226.5 60% |
| NYK @ PHX | Fri 01 Jan 13:00 | 112.8–108.2 | NYK 63% | 1.59 / 2.69 | PHX +4.5 | 220.5 | PHX +2.5 covers 43%; o213.5 65% |

### MIL @ ATL
Out: Mouhamed Gueye (ATL), Jalen Johnson (ATL), Jock Landale (ATL), Asa Newell (ATL), Aaron Wiggins (ATL), Jaime Jaquez Jr. (MIL), Kam Jones (MIL), Kyle Kuzma (MIL), Ryan Rollins (MIL), Myles Turner (MIL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nate Ament PTS under 9.5 | MIL @ ATL | draftkings | 2.00 | 1.90 | 1.57 | 63.8% | 48.9% | 52.7% | +5.4% | +27.7% | 1.4% |
| CJ McCollum PTS over 11.5 (12+) | MIL @ ATL | betright | 2.00 | 1.91 | 1.67 | 59.8% | 49.7% | 52.3% | +4.6% | +19.6% | 1.2% |
| Nickeil Alexander-Walker PTS under 22.5 | MIL @ ATL | pointsbetau | 2.00 | 1.95 | 1.72 | 58.1% | 49.1% | 51.4% | +2.8% | +16.2% | 0.7% |
| Kel'el Ware PTS under 16.5 | MIL @ ATL | tab | 1.90 | 1.87 | 1.64 | 60.9% | 50.8% | 53.4% | +1.5% | +15.7% | 0.4% |
| AJ Green 3PM under 2.5 | MIL @ ATL | draftkings | 2.18 | 2.15 | 1.75 | 57.1% | 42.9% | 46.5% | +1.4% | +24.5% | 0.3% |
| Tyler Herro PTS under 21.5 | MIL @ ATL | draftkings | 1.93 | 1.91 | 1.75 | 57.2% | 50.7% | 52.4% | +1.3% | +10.6% | 0.4% |
| CJ McCollum PRA over 16.5 (17+) | MIL @ ATL | draftkings | 1.90 | 1.89 | 1.56 | 64.1% | 49.2% | 53.0% | +0.7% | +21.9% | 0.2% |
| AJ Green PTS over 10.5 (11+) | MIL @ ATL | tab | 2.00 | 1.99 | 1.94 | 51.5% | 49.9% | 50.3% | +0.6% | +3.0% | 0.1% |
| AJ Green PTS over 9.5 (10+) | MIL @ ATL | betright | 1.92 | 1.91 | 1.69 | 59.3% | 50.1% | 52.4% | +0.6% | +13.7% | 0.2% |
| CJ McCollum PA over 13.5 (14+) | MIL @ ATL | draftkings | 1.79 | 1.79 | 1.50 | 66.7% | 52.3% | 56.0% | +0.4% | +19.7% | 0.1% |
| CJ McCollum PR over 13.5 (14+) | MIL @ ATL | draftkings | 1.88 | 1.88 | 1.57 | 63.7% | 49.6% | 53.2% | +0.3% | +20.0% | 0.1% |
| CJ McCollum PTS over 10.5 (11+) | MIL @ ATL | draftkings | 1.79 | 1.79 | 1.51 | 66.1% | 52.5% | 56.0% | +0.0% | +18.1% | 0.0% |

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro | 100% | 33.2<br><sub>-,-,-,30,36</sub> | 21.1<br><sub>-,-,-,13,21</sub> | 21.5 · 21.5<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>-,-,-,7,7</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.3<br><sub>-,-,-,4,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.8<br><sub>-,-,-,3,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.8 | 0.2 | 3.3 | 30.8 |
| Brayden Burries | 100% | 32.7<br><sub>33,33,36,24,37</sub> | 17.0<br><sub>4,18,15,16,24</sub> | 17.5 · 16.5<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>6,5,7,2,5</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 4.1<br><sub>4,1,2,1,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.7<br><sub>0,3,1,2,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.5 | 0.3 | 2.4 | 27.3 |
| Kel'el Ware | 100% | 30.9<br><sub>32,25,33,31,36</sub> | 15.4<br><sub>20,12,19,16,17</sub> | 16.5 · 16.5<br><sub>o 47% · u 53%</sub> | 10.6<br><sub>6,10,19,11,10</sub> | 10.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>2,2,2,2,4</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.1<br><sub>2,1,1,0,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.9 | 1.2 | 2.3 | 28.7 |
| AJ Green | 100% | 29.7<br><sub>19,31,32,29,33</sub> | 11.4<br><sub>1,15,12,6,6</sub> | 9.5 · 10.5<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>4,4,5,1,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>1,1,2,0,5</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 2.4<br><sub>0,5,3,2,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.6 | 0.2 | 1.2 | 16.4 |
| Pete Nance | 100% | 25.1<br><sub>20,30,26,16,11</sub> | 7.0<br><sub>4,5,4,3,3</sub> |  | 3.4<br><sub>1,3,3,1,2</sub> |  | 1.6<br><sub>1,2,1,0,0</sub> |  | 1.0<br><sub>0,0,1,1,1</sub> |  | 0.5 | 0.5 | 1.0 | 12.0 |
| Nate Ament | 99% | 24.5<br><sub>-,19,-,18,27</sub> | 8.5<br><sub>-,4,-,9,11</sub> | 9.5 · 9.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>-,1,-,3,5</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 1.2<br><sub>-,4,-,0,0</sub> |  | 1.0<br><sub>-,0,-,1,3</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.7 | 0.3 | 1.5 | 13.4 |
| Ousmane Dieng | 96% | 23.7<br><sub>24,27,23,-,23</sub> | 8.8<br><sub>9,12,0,-,9</sub> | 7.5 · 7.5<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>7,4,1,-,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>7,6,4,-,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.0<br><sub>1,0,0,-,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.7 | 0.4 | 2.0 | 16.8 |
| Kasparas Jakucionis | 67% | 19.0<br><sub>14,-,-,26,17</sub> | 8.7<br><sub>1,-,-,16,13</sub> | 9.5 · 8.5<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>4,-,-,4,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>1,-,-,6,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 0.9<br><sub>0,-,-,1,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.8 | 0.1 | 1.7 | 14.5 |
| Caris LeVert | 52% | 17.2<br><sub>-,-,-,-,-</sub> | 5.7<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.4 | 0.9 | 9.4 |
| Cormac Ryan | 67% | 14.7<br><sub>14,1,-,5,6</sub> | 7.0<br><sub>5,0,-,0,0</sub> |  | 1.6<br><sub>2,0,-,0,0</sub> |  | 1.3<br><sub>1,0,-,2,1</sub> |  | 0.9<br><sub>1,0,-,0,0</sub> |  | 0.6 | 0.2 | 1.0 | 9.8 |
| Jericho Sims | 72% | 14.5<br><sub>-,20,14,16,12</sub> | 3.4<br><sub>-,6,2,5,0</sub> |  | 3.9<br><sub>-,8,1,1,2</sub> |  | 1.4<br><sub>-,0,2,1,3</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.2 | 1.0 | 8.6 |
| Bogoljub Markovic | 52% | 13.0<br><sub>-,1,7,17,-</sub> | 2.9<br><sub>-,0,0,2,-</sub> |  | 2.7<br><sub>-,1,1,4,-</sub> |  | 0.8<br><sub>-,0,0,2,-</sub> |  | 0.2<br><sub>-,0,0,0,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.4 |

</details>

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels | 100% | 33.5<br><sub>34,31,35,26,36</sub> | 11.5<br><sub>6,2,22,13,18</sub> | 11.5 · 11.5<br><sub>o 50% · u 50%</sub> | 9.1<br><sub>6,6,14,8,15</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 6.7<br><sub>7,6,4,3,7</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 0.5<br><sub>0,0,2,1,0</sub> | 0.5<br><sub>o 40% · u 60%</sub> | 2.8 | 0.5 | 1.5 | 27.2 |
| Nickeil Alexander-Walker | 100% | 32.3<br><sub>36,32,31,26,32</sub> | 21.8<br><sub>22,19,12,7,28</sub> | 23.5 · 23.5<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>3,2,4,1,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.7<br><sub>2,5,4,1,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>3,1,1,1,6</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.6 | 2.0 | 28.9 |
| Kingston Flemings | 100% | 31.4<br><sub>36,26,35,30,30</sub> | 11.9<br><sub>14,11,12,13,16</sub> | 11.5 · 12.5<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>6,2,1,1,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 6.9<br><sub>8,5,8,5,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>0,0,0,0,2</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.2 | 0.2 | 2.3 | 22.6 |
| Onyeka Okongwu | 100% | 31.3<br><sub>36,26,33,25,29</sub> | 17.4<br><sub>28,21,29,12,15</sub> | 15.5 · 15.5<br><sub>o 51% · u 49%</sub> | 8.5<br><sub>10,5,8,9,8</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 3.0<br><sub>5,2,3,3,0</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>6,3,3,2,2</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.0 | 1.1 | 1.5 | 28.9 |
| Luguentz Dort | 100% | 29.5<br><sub>33,29,33,23,29</sub> | 11.5<br><sub>15,27,19,2,8</sub> | 11.5 · 11.5<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>5,9,2,3,3</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>2,4,0,1,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>3,4,4,0,0</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.3 | 0.3 | 1.1 | 17.3 |
| Zuby Ejiofor | 98% | 23.7<br><sub>18,21,20,29,26</sub> | 9.3<br><sub>12,13,6,10,9</sub> | 9.5 · 9.5<br><sub>o 47% · u 53%</sub> | 6.0<br><sub>1,9,3,10,5</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>0,0,3,1,1</sub> |  | 1.0<br><sub>2,2,0,1,1</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 0.6 | 0.6 | 0.9 | 17.0 |
| CJ McCollum | 99% | 23.5<br><sub>-,-,-,-,18</sub> | 14.0<br><sub>-,-,-,-,2</sub> | 10.5 · 11.5<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.5 | 1.8 | 20.3 |
| Corey Kispert | 98% | 23.4<br><sub>21,29,18,-,23</sub> | 12.1<br><sub>9,16,0,-,11</sub> |  | 3.9<br><sub>2,5,2,-,6</sub> |  | 2.0<br><sub>2,0,2,-,2</sub> |  | 2.1<br><sub>1,4,0,-,3</sub> |  | 0.4 | 0.2 | 0.9 | 17.9 |
| Jalen Wilson | 52% | 14.1<br><sub>-,4,-,26,-</sub> | 6.1<br><sub>-,0,-,16,-</sub> |  | 2.5<br><sub>-,0,-,6,-</sub> |  | 1.0<br><sub>-,0,-,1,-</sub> |  | 0.7<br><sub>-,0,-,2,-</sub> |  | 0.4 | 0.1 | 0.6 | 9.6 |
| RayJ Dennis | 63% | 12.1<br><sub>11,22,13,23,-</sub> | 4.9<br><sub>2,9,2,9,-</sub> |  | 1.9<br><sub>0,4,2,5,-</sub> |  | 2.0<br><sub>0,5,2,2,-</sub> |  | 0.5<br><sub>0,0,0,1,-</sub> |  | 0.4 | 0.2 | 0.8 | 8.8 |
| Dorian Finney-Smith | 52% | 7.8<br><sub>4,-,8,9,-</sub> | 1.9<br><sub>2,-,0,0,-</sub> |  | 1.2<br><sub>1,-,0,0,-</sub> |  | 0.5<br><sub>0,-,0,1,-</sub> |  | 0.2<br><sub>0,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.6 |
| Rafael Castro | 80% | 6.4<br><sub>-,-,-,4,-</sub> | 2.2<br><sub>-,-,-,3,-</sub> |  | 1.5<br><sub>-,-,-,1,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.2 | 0.4 | 4.2 |

</details>


### LAC @ CLE
Out: Norchad Omier (CLE), Nae'Qwan Tomlin (CLE), Jaylon Tyson (CLE), Bradley Beal (LAC), Baba Miller (LAC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Evan Mobley PTS under 17.5 | LAC @ CLE | tab | 1.95 | 1.87 | 1.72 | 58.1% | 51.7% | 53.3% | +4.2% | +13.4% | 1.1% |
| Sam Merrill PTS over 9.5 (10+) | LAC @ CLE | betright | 1.94 | 1.94 | 1.84 | 54.4% | 50.7% | 51.7% | +0.4% | +5.8% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 107.4–116.6 | LAC 26% | 3.90 / 1.34 | CLE -9.5 | 223.5 | CLE -11.5 covers 44%; o229.5 38% |
| Expected (weighted by chance each plays) | 108.0–116.3 | LAC 27% | 3.65 / 1.38 | CLE -8.5 | 224.5 | CLE -11.5 covers 41%; o229.5 39% |
| if Darius Garland plays | 108.5–116.2 | LAC 29% | 3.45 / 1.41 | CLE -7.5 | 224.5 | CLE -11.5 covers 40%; o229.5 40% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland (LAC) | Questionable | 55% | 29.4 | 17.1 | 2.3 | 6.5 | 2.2 | 1.0 | 0.2 | 2.9 | 25.9 | full tables below |

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram | 99% | 33.2<br><sub>24,36,29,-,35</sub> | 19.7<br><sub>6,11,19,-,18</sub> | 18.5 · 18.5<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>3,3,1,-,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>0,6,0,-,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>1,1,2,-,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.5 | 2.9 | 28.6 |
| Max Strus | 99% | 31.1<br><sub>20,37,20,33,31</sub> | 11.5<br><sub>5,18,5,11,14</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>4,12,3,9,5</sub> |  | 3.7<br><sub>1,4,2,4,4</sub> |  | 2.2<br><sub>1,4,0,1,4</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.8 | 0.2 | 1.5 | 20.4 |
| Aaron Gordon | 99% | 30.2<br><sub>23,32,22,30,29</sub> | 14.8<br><sub>13,19,10,13,21</sub> | 13.5 · 13.5<br><sub>o 46% · u 54%</sub> | 5.7<br><sub>7,4,6,7,10</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 3.5<br><sub>1,5,3,7,1</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>0,2,0,1,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.7 | 0.4 | 1.7 | 24.0 |
| Keaton Wagler | 99% | 28.1<br><sub>31,-,17,24,29</sub> | 14.5<br><sub>7,-,7,19,21</sub> | 11.5 · 12.5<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>5,-,4,5,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>2,-,1,5,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>0,-,0,4,4</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.2 | 2.0 | 21.6 |
| Kobe Sanders | 97% | 27.6<br><sub>19,26,18,29,27</sub> | 9.9<br><sub>4,16,4,15,6</sub> |  | 2.9<br><sub>1,4,2,1,2</sub> |  | 2.3<br><sub>2,0,2,1,1</sub> |  | 1.7<br><sub>0,4,1,5,2</sub> |  | 1.1 | 0.2 | 1.4 | 15.1 |
| Brook Lopez | 99% | 27.3<br><sub>20,22,22,35,23</sub> | 13.0<br><sub>12,18,14,21,3</sub> | 10.5 · 11.5<br><sub>o 53% · u 47%</sub> | 5.2<br><sub>0,7,2,9,7</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>1,3,0,2,2</sub> |  | 1.9<br><sub>4,5,1,6,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.7 | 1.1 | 1.3 | 20.1 |
| Gradey Dick | 88% | 20.3<br><sub>19,13,20,21,15</sub> | 8.5<br><sub>2,5,7,14,3</sub> |  | 3.6<br><sub>11,3,6,4,0</sub> |  | 1.5<br><sub>3,3,2,0,1</sub> |  | 0.9<br><sub>0,1,0,2,1</sub> |  | 0.7 | 0.1 | 0.9 | 13.5 |
| Cam Christie | 63% | 19.4<br><sub>9,6,9,30,-</sub> | 6.5<br><sub>11,0,2,7,-</sub> |  | 2.5<br><sub>3,0,1,2,-</sub> |  | 1.8<br><sub>1,1,1,3,-</sub> |  | 0.7<br><sub>3,0,0,1,-</sub> |  | 0.8 | 0.2 | 0.9 | 10.7 |
| Jalen Pickett | 71% | 17.8<br><sub>23,17,25,21,15</sub> | 5.9<br><sub>5,6,7,6,7</sub> |  | 2.2<br><sub>0,0,3,3,3</sub> |  | 3.5<br><sub>5,5,7,3,6</sub> |  | 0.8<br><sub>1,0,2,0,1</sub> |  | 0.5 | 0.1 | 0.9 | 11.6 |
| Yanic Konan Niederhauser | 96% | 17.7<br><sub>20,15,14,13,17</sub> | 6.7<br><sub>10,8,7,9,6</sub> |  | 5.0<br><sub>6,5,5,2,7</sub> |  | 0.5<br><sub>0,0,2,0,0</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.4 | 0.8 | 1.2 | 12.2 |
| Isaiah Jackson | 76% | 15.0<br><sub>-,-,-,-,-</sub> | 6.3<br><sub>-,-,-,-,-</sub> |  | 4.3<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.7 | 0.9 | 11.8 |
| Zeke Nnaji | 38% | 11.3<br><sub>-,-,7,-,-</sub> | 4.1<br><sub>-,-,2,-,-</sub> |  | 2.3<br><sub>-,-,3,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.5 | 0.5 | 7.0 |

</details>

<details><summary>CLE players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| James Harden | 99% | 36.1<br><sub>34,35,36,36,36</sub> | 20.7<br><sub>22,17,26,29,24</sub> | 19.5 · 19.5<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>4,2,2,5,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 7.5<br><sub>8,7,11,7,4</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>2,3,5,2,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.5 | 3.5 | 32.9 |
| Donovan Mitchell | 99% | 36.1<br><sub>37,35,34,37,36</sub> | 26.8<br><sub>28,18,21,34,24</sub> | 26.5 · 25.5<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>2,4,2,4,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.6<br><sub>4,7,6,5,5</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 3.1<br><sub>5,2,2,5,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.6 | 0.3 | 2.9 | 36.9 |
| Evan Mobley | 99% | 34.6<br><sub>36,36,33,33,34</sub> | 16.9<br><sub>13,22,14,17,21</sub> | 17.5 · 17.5<br><sub>o 47% · u 53%</sub> | 9.0<br><sub>9,12,10,6,8</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>1,3,4,4,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>2,4,0,0,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.8 | 1.2 | 1.8 | 29.7 |
| Jarrett Allen | 98% | 29.2<br><sub>27,32,26,31,27</sub> | 13.4<br><sub>11,11,19,16,10</sub> | 13.5 · 13.5<br><sub>o 47% · u 53%</sub> | 8.9<br><sub>5,11,11,10,6</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>0,5,2,2,4</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.1 | 1.2 | 24.4 |
| Sam Merrill | 99% | 28.8<br><sub>22,34,30,29,32</sub> | 10.7<br><sub>6,26,8,10,15</sub> | 9.5 · 9.5<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>3,2,1,8,6</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 2.4<br><sub>4,2,3,2,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>2,8,2,2,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.2 | 0.8 | 16.3 |
| Peyton Watson | 98% | 26.8<br><sub>26,-,25,23,30</sub> | 11.5<br><sub>16,-,13,3,17</sub> | 10.5 · 10.5<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>3,-,5,3,5</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.8<br><sub>1,-,2,0,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>0,-,1,1,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.9 | 1.1 | 1.3 | 17.4 |
| Craig Porter Jr. | 88% | 16.6<br><sub>26,29,20,20,18</sub> | 3.7<br><sub>6,0,8,5,0</sub> | 4.5 · 4.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>7,8,3,3,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>8,3,3,1,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.2<br><sub>1,0,2,1,0</sub> |  | 0.8 | 0.5 | 0.9 | 9.5 |
| Meleek Thomas | 99% | 15.3<br><sub>20,18,20,17,6</sub> | 6.9<br><sub>5,5,5,9,2</sub> |  | 1.8<br><sub>2,4,3,1,2</sub> |  | 1.2<br><sub>0,3,1,5,0</sub> |  | 1.0<br><sub>1,1,1,1,0</sub> |  | 0.6 | 0.1 | 0.7 | 10.0 |
| Thomas Bryant | 88% | 13.2<br><sub>12,17,15,12,11</sub> | 5.9<br><sub>12,8,11,0,2</sub> |  | 3.5<br><sub>3,2,6,4,1</sub> |  | 0.6<br><sub>2,0,0,1,0</sub> |  | 0.7<br><sub>4,2,2,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 10.1 |
| Tyrese Proctor | 63% | 11.8<br><sub>-,-,-,2,12</sub> | 4.5<br><sub>-,-,-,0,5</sub> |  | 1.5<br><sub>-,-,-,0,1</sub> |  | 1.2<br><sub>-,-,-,1,0</sub> |  | 0.5<br><sub>-,-,-,0,1</sub> |  | 0.4 | 0.1 | 0.5 | 7.2 |
| Mario Hezonja | 35% | 8.8<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 7.0 |
| Khalifa Diop | 52% | 5.3<br><sub>-,-,-,1,-</sub> | 2.2<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,1,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.9 |

</details>

<details><summary>if Darius Garland plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell (CLE) | 99% | 36.2<br><sub>37,35,34,37,36</sub> | 26.9<br><sub>28,18,21,34,24</sub> | 26.5 · 25.5<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>2,4,2,4,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.6<br><sub>4,7,6,5,5</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 3.1<br><sub>5,2,2,5,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.6 | 0.3 | 2.8 | 37.0 |
| James Harden (CLE) | 99% | 36.1<br><sub>34,35,36,36,36</sub> | 20.7<br><sub>22,17,26,29,24</sub> | 19.5 · 19.5<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>4,2,2,5,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 7.5<br><sub>8,7,11,7,4</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>2,3,5,2,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.5 | 3.5 | 32.9 |
| Evan Mobley (CLE) | 99% | 34.6<br><sub>36,36,33,33,34</sub> | 16.9<br><sub>13,22,14,17,21</sub> | 17.5 · 17.5<br><sub>o 47% · u 53%</sub> | 9.0<br><sub>9,12,10,6,8</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>1,3,4,4,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>2,4,0,0,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.8 | 1.2 | 1.8 | 29.7 |
| Jarrett Allen (CLE) | 98% | 29.2<br><sub>27,32,26,31,27</sub> | 13.5<br><sub>11,11,19,16,10</sub> | 13.5 · 13.5<br><sub>o 47% · u 53%</sub> | 9.0<br><sub>5,11,11,10,6</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>0,5,2,2,4</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.1 | 1.2 | 24.5 |
| Sam Merrill (CLE) | 99% | 28.9<br><sub>22,34,30,29,32</sub> | 10.7<br><sub>6,26,8,10,15</sub> | 9.5 · 9.5<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>3,2,1,8,6</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 2.4<br><sub>4,2,3,2,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>2,8,2,2,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.2 | 0.8 | 16.2 |
| Peyton Watson (CLE) | 98% | 26.8<br><sub>26,-,25,23,30</sub> | 11.5<br><sub>16,-,13,3,17</sub> | 10.5 · 10.5<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>3,-,5,3,5</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.8<br><sub>1,-,2,0,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>0,-,1,1,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.9 | 1.1 | 1.4 | 17.4 |
| Craig Porter Jr. (CLE) | 88% | 16.6<br><sub>26,29,20,20,18</sub> | 3.7<br><sub>6,0,8,5,0</sub> | 4.5 · 4.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>7,8,3,3,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>8,3,3,1,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.2<br><sub>1,0,2,1,0</sub> |  | 0.8 | 0.5 | 0.9 | 9.5 |
| Meleek Thomas (CLE) | 99% | 15.4<br><sub>20,18,20,17,6</sub> | 7.0<br><sub>5,5,5,9,2</sub> |  | 1.9<br><sub>2,4,3,1,2</sub> |  | 1.2<br><sub>0,3,1,5,0</sub> |  | 1.0<br><sub>1,1,1,1,0</sub> |  | 0.6 | 0.1 | 0.7 | 10.1 |
| Thomas Bryant (CLE) | 88% | 13.2<br><sub>12,17,15,12,11</sub> | 5.9<br><sub>12,8,11,0,2</sub> |  | 3.5<br><sub>3,2,6,4,1</sub> |  | 0.6<br><sub>2,0,0,1,0</sub> |  | 0.7<br><sub>4,2,2,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 10.0 |
| Tyrese Proctor (CLE) | 63% | 11.8<br><sub>-,-,-,2,12</sub> | 4.5<br><sub>-,-,-,0,5</sub> |  | 1.5<br><sub>-,-,-,0,1</sub> |  | 1.2<br><sub>-,-,-,1,0</sub> |  | 0.5<br><sub>-,-,-,0,1</sub> |  | 0.4 | 0.1 | 0.5 | 7.2 |
| Mario Hezonja (CLE) | 35% | 8.8<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 7.0 |
| Khalifa Diop (CLE) | 52% | 5.3<br><sub>-,-,-,1,-</sub> | 2.1<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,1,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.9 |
| Brandon Ingram (LAC) | 99% | 32.6<br><sub>24,36,29,-,35</sub> | 18.3<br><sub>6,11,19,-,18</sub> | 18.5 · 18.5<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>3,3,1,-,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>0,6,0,-,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>1,1,2,-,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.6 | 2.7 | 26.7 |
| Darius Garland (LAC) | 100% | 29.4<br><sub>-,8,-,-,-</sub> | 17.1<br><sub>-,2,-,-,-</sub> | 16.5 · 16.5 | 2.3<br><sub>-,0,-,-,-</sub> |  | 6.5<br><sub>-,2,-,-,-</sub> | 6.5 | 2.2<br><sub>-,0,-,-,-</sub> | 1.5 | 1.0 | 0.2 | 2.9 | 25.9 |
| Aaron Gordon (LAC) | 99% | 29.0<br><sub>23,32,22,30,29</sub> | 12.9<br><sub>13,19,10,13,21</sub> | 13.5 · 13.5<br><sub>o 46% · u 54%</sub> | 5.6<br><sub>7,4,6,7,10</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>1,5,3,7,1</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.1<br><sub>0,2,0,1,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.7 | 0.4 | 1.5 | 21.6 |
| Max Strus (LAC) | 99% | 28.4<br><sub>20,37,20,33,31</sub> | 9.8<br><sub>5,18,5,11,14</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>4,12,3,9,5</sub> |  | 3.0<br><sub>1,4,2,4,4</sub> |  | 1.9<br><sub>1,4,0,1,4</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.8 | 0.1 | 1.2 | 17.7 |
| Brook Lopez (LAC) | 99% | 25.9<br><sub>20,22,22,35,23</sub> | 11.8<br><sub>12,18,14,21,3</sub> | 10.5 · 11.5<br><sub>o 53% · u 47%</sub> | 4.9<br><sub>0,7,2,9,7</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>1,3,0,2,2</sub> |  | 1.8<br><sub>4,5,1,6,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.7 | 1.1 | 1.0 | 18.4 |
| Keaton Wagler (LAC) | 99% | 24.5<br><sub>31,-,17,24,29</sub> | 12.4<br><sub>7,-,7,19,21</sub> | 11.5 · 12.5<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>5,-,4,5,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>2,-,1,5,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>0,-,0,4,4</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.7 | 0.2 | 1.6 | 18.4 |
| Kobe Sanders (LAC) | 97% | 23.5<br><sub>19,26,18,29,27</sub> | 8.1<br><sub>4,16,4,15,6</sub> |  | 2.5<br><sub>1,4,2,1,2</sub> |  | 1.7<br><sub>2,0,2,1,1</sub> |  | 1.3<br><sub>0,4,1,5,2</sub> |  | 0.9 | 0.2 | 1.0 | 12.3 |
| Gradey Dick (LAC) | 88% | 16.5<br><sub>19,13,20,21,15</sub> | 6.4<br><sub>2,5,7,14,3</sub> |  | 2.9<br><sub>11,3,6,4,0</sub> |  | 1.0<br><sub>3,3,2,0,1</sub> |  | 0.7<br><sub>0,1,0,2,1</sub> |  | 0.6 | 0.1 | 0.7 | 10.3 |
| Yanic Konan Niederhauser (LAC) | 96% | 15.5<br><sub>20,15,14,13,17</sub> | 5.9<br><sub>10,8,7,9,6</sub> |  | 4.4<br><sub>6,5,5,2,7</sub> |  | 0.5<br><sub>0,0,2,0,0</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.4 | 0.7 | 1.0 | 10.8 |
| Jalen Pickett (LAC) | 71% | 13.8<br><sub>23,17,25,21,15</sub> | 4.8<br><sub>5,6,7,6,7</sub> |  | 1.8<br><sub>0,0,3,3,3</sub> |  | 2.6<br><sub>5,5,7,3,6</sub> |  | 0.6<br><sub>1,0,2,0,1</sub> |  | 0.4 | 0.1 | 0.6 | 9.2 |
| Cam Christie (LAC) | 63% | 12.5<br><sub>9,6,9,30,-</sub> | 4.4<br><sub>11,0,2,7,-</sub> |  | 1.7<br><sub>3,0,1,2,-</sub> |  | 1.0<br><sub>1,1,1,3,-</sub> |  | 0.4<br><sub>3,0,0,1,-</sub> |  | 0.5 | 0.1 | 0.6 | 7.1 |
| Isaiah Jackson (LAC) | 76% | 12.3<br><sub>-,-,-,-,-</sub> | 5.1<br><sub>-,-,-,-,-</sub> |  | 3.5<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.6 | 0.7 | 9.6 |
| Zeke Nnaji (LAC) | 38% | 8.2<br><sub>-,-,7,-,-</sub> | 3.1<br><sub>-,-,2,-,-</sub> |  | 1.7<br><sub>-,-,3,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.4 | 0.3 | 5.2 |

</details>


### ORL @ IND
Out: Tyrese Haliburton (IND), Quenton Jackson (IND), Ben Sheppard (IND), Paolo Banchero (ORL), Goga Bitadze (ORL), Jonathan Isaac (ORL), Noah Penda (ORL), Franz Wagner (ORL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kelly Oubre Jr. PTS under 13.5 | ORL @ IND | pointsbetau | 1.95 | 1.93 | 1.70 | 58.7% | 49.6% | 51.9% | +1.4% | +14.7% | 0.4% |
| Andrew Nembhard PTS under 13.5 | ORL @ IND | tab | 1.85 | 1.83 | 1.52 | 65.6% | 50.7% | 54.5% | +0.7% | +21.2% | 0.2% |
| Andrew Nembhard PTS under 12.5 | ORL @ IND | pointsbetau | 1.95 | 1.94 | 1.70 | 58.9% | 49.1% | 51.6% | +0.7% | +15.0% | 0.2% |
| Pascal Siakam PTS over 20.5 (21+) | ORL @ IND | sportsbet | 2.00 | 1.99 | 1.93 | 51.8% | 49.8% | 50.3% | +0.6% | +3.6% | 0.1% |
| Obi Toppin PTS under 10.5 | ORL @ IND | tab | 1.90 | 1.90 | 1.83 | 54.8% | 51.9% | 52.7% | +0.1% | +4.1% | 0.0% |
| Wendell Carter Jr. RA over 9.5 (10+) | ORL @ IND | draftkings | 1.92 | 1.92 | 1.61 | 62.2% | 48.8% | 52.2% | +0.1% | +19.2% | 0.0% |

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tristan da Silva | 100% | 34.3<br><sub>31,39,35,28,35</sub> | 14.3<br><sub>13,10,17,16,10</sub> | 13.5 · 13.5<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>4,6,3,3,8</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 2.0<br><sub>2,3,0,2,1</sub> |  | 2.5<br><sub>3,2,3,2,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.3 | 1.2 | 20.9 |
| Desmond Bane | 100% | 34.2<br><sub>27,39,38,29,27</sub> | 20.5<br><sub>30,28,29,19,3</sub> | 19.5 · 20.5<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>2,3,2,3,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>2,4,6,3,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>7,4,3,3,0</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.5 | 1.9 | 27.8 |
| Anthony Black | 99% | 32.2<br><sub>28,34,37,36,30</sub> | 14.3<br><sub>11,19,18,20,5</sub> | 13.5 · 13.5<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>5,3,7,7,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>4,3,6,5,6</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>1,3,1,1,0</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.6 | 0.8 | 2.3 | 23.5 |
| Wendell Carter Jr. | 100% | 32.1<br><sub>26,35,36,28,28</sub> | 11.4<br><sub>15,10,7,13,6</sub> | 10.5 · 10.5<br><sub>o 51% · u 49%</sub> | 8.8<br><sub>7,3,12,8,6</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>2,2,4,6,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9<br><sub>0,1,1,2,0</sub> |  | 0.8 | 0.9 | 1.4 | 22.4 |
| Jalen Suggs | 100% | 31.8<br><sub>25,35,33,31,32</sub> | 16.5<br><sub>22,15,8,9,10</sub> | 14.5 · 14.5<br><sub>o 52% · u 48%</sub> | 5.0<br><sub>2,7,7,2,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 5.3<br><sub>11,9,3,3,3</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.1<br><sub>2,3,1,1,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.6 | 0.6 | 2.8 | 26.7 |
| Nikola Vucevic | 100% | 26.6<br><sub>26,25,28,26,25</sub> | 9.7<br><sub>18,16,7,2,11</sub> | 8.5 · 8.5<br><sub>o 49% · u 51%</sub> | 8.3<br><sub>7,8,12,7,7</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>3,1,4,4,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>2,3,1,0,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.7 | 0.7 | 1.0 | 20.7 |
| Kevin Porter Jr. | 96% | 20.6<br><sub>19,15,5,24,24</sub> | 12.0<br><sub>12,10,3,27,19</sub> | 12.5 · 11.5<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>3,2,2,8,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>2,3,0,4,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 0.8<br><sub>1,0,1,4,0</sub> |  | 1.1 | 0.2 | 1.8 | 19.1 |
| Jamal Cain | 83% | 17.8<br><sub>6,1,11,16,24</sub> | 6.0<br><sub>5,0,5,4,9</sub> |  | 3.7<br><sub>5,1,5,1,5</sub> |  | 0.8<br><sub>0,0,1,0,1</sub> |  | 0.6<br><sub>1,0,1,0,0</sub> |  | 0.5 | 0.3 | 0.7 | 10.5 |
| Jevon Carter | 91% | 11.9<br><sub>17,4,17,11,4</sub> | 3.8<br><sub>0,0,0,0,2</sub> |  | 1.2<br><sub>4,0,1,1,0</sub> |  | 1.2<br><sub>1,2,0,1,0</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.1 | 0.3 | 6.1 |
| Jase Richardson | 64% | 10.8<br><sub>12,-,-,-,4</sub> | 3.9<br><sub>3,-,-,-,0</sub> |  | 1.2<br><sub>0,-,-,-,0</sub> |  | 1.2<br><sub>3,-,-,-,1</sub> |  | 0.3<br><sub>1,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.4 | 6.2 |
| Colin Castleton | 64% | 7.7<br><sub>17,12,-,5,4</sub> | 2.5<br><sub>2,6,-,0,4</sub> |  | 2.2<br><sub>3,6,-,0,0</sub> |  | 0.5<br><sub>1,1,-,0,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.2 | 0.4 | 5.2 |
| Alex Morales | 66% | 7.6<br><sub>6,1,-,5,4</sub> | 2.0<br><sub>5,0,-,3,0</sub> |  | 1.3<br><sub>0,0,-,1,0</sub> |  | 0.6<br><sub>1,0,-,0,0</sub> |  | 0.1<br><sub>0,0,-,1,0</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |

</details>

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Pascal Siakam | 100% | 31.5<br><sub>36,25,34,-,33</sub> | 22.1<br><sub>22,20,20,-,26</sub> | 20.5 · 20.5<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>5,8,5,-,3</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 3.6<br><sub>2,1,8,-,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>2,1,2,-,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.5 | 1.8 | 30.8 |
| Andrew Nembhard | 100% | 31.0<br><sub>37,27,31,26,33</sub> | 12.0<br><sub>12,4,10,2,10</sub> | 12.5 · 12.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>2,5,4,2,0</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 7.5<br><sub>9,9,6,7,9</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>2,0,1,0,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.1 | 2.2 | 22.2 |
| Aaron Nesmith | 100% | 30.5<br><sub>33,26,34,-,35</sub> | 14.1<br><sub>23,24,18,-,14</sub> | 13.5 · 14.5<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>4,3,1,-,5</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.5<br><sub>5,2,3,-,5</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.0<br><sub>4,3,4,-,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.4 | 1.4 | 20.3 |
| Kelly Oubre Jr. | 100% | 29.0<br><sub>29,26,30,29,33</sub> | 13.0<br><sub>11,6,18,14,19</sub> | 13.5 · 13.5<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>3,7,8,2,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>0,0,0,0,3</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.6<br><sub>1,1,2,3,4</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.7 | 1.1 | 18.2 |
| Ivica Zubac | 100% | 26.5<br><sub>25,27,34,25,25</sub> | 11.9<br><sub>8,13,14,13,11</sub> | 11.5 · 11.5<br><sub>o 48% · u 52%</sub> | 10.1<br><sub>9,8,14,11,11</sub> | 10.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>0,1,2,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.7 | 1.6 | 23.9 |
| Obi Toppin | 99% | 19.1<br><sub>20,23,17,23,21</sub> | 10.7<br><sub>12,25,6,13,18</sub> | 9.5 · 10.5<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>5,5,2,4,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>3,0,1,2,4</sub> |  | 1.5<br><sub>2,5,1,3,4</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.6 | 0.3 | 0.9 | 16.0 |
| T.J. McConnell | 88% | 15.3<br><sub>-,21,17,10,15</sub> | 7.5<br><sub>-,6,10,2,0</sub> | 7.5 · 7.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>-,4,3,3,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 4.7<br><sub>-,8,4,5,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.9 | 0.2 | 1.2 | 14.3 |
| Jalen Slawson | 98% | 12.9<br><sub>16,8,7,21,12</sub> | 4.1<br><sub>6,0,3,11,6</sub> |  | 2.7<br><sub>2,1,3,5,4</sub> |  | 1.4<br><sub>2,0,0,3,0</sub> |  | 0.3<br><sub>2,0,1,2,0</sub> |  | 0.7 | 0.7 | 0.6 | 8.1 |
| Blake Wesley | 88% | 12.1<br><sub>19,27,14,19,14</sub> | 3.9<br><sub>3,2,5,2,12</sub> |  | 1.4<br><sub>3,5,0,1,3</sub> |  | 1.7<br><sub>6,6,0,1,2</sub> |  | 0.3<br><sub>1,0,1,0,2</sub> |  | 0.5 | 0.1 | 0.7 | 7.0 |
| Braden Smith | 80% | 10.1<br><sub>-,-,-,21,-</sub> | 2.8<br><sub>-,-,-,4,-</sub> |  | 1.1<br><sub>-,-,-,2,-</sub> |  | 2.0<br><sub>-,-,-,3,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.1 | 0.7 | 5.9 |
| Jarace Walker | 52% | 9.8<br><sub>-,4,-,23,-</sub> | 4.2<br><sub>-,3,-,13,-</sub> |  | 2.0<br><sub>-,1,-,4,-</sub> |  | 1.1<br><sub>-,0,-,4,-</sub> |  | 0.4<br><sub>-,1,-,2,-</sub> |  | 0.3 | 0.2 | 0.6 | 7.4 |
| Johnny Furphy | 98% | 9.5<br><sub>10,10,12,-,9</sub> | 3.1<br><sub>4,2,9,-,4</sub> |  | 2.1<br><sub>2,1,5,-,1</sub> |  | 0.7<br><sub>1,0,0,-,0</sub> |  | 0.2<br><sub>0,0,0,-,0</sub> |  | 0.4 | 0.2 | 0.5 | 5.8 |
| Larry Nance Jr. | 91% | 9.1<br><sub>5,11,12,6,8</sub> | 3.4<br><sub>7,4,5,2,0</sub> |  | 1.8<br><sub>1,0,3,1,1</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.3<br><sub>1,0,1,0,0</sub> |  | 0.4 | 0.2 | 0.3 | 5.7 |
| Jay Huff | 72% | 8.9<br><sub>10,5,-,23,3</sub> | 4.4<br><sub>0,2,-,21,0</sub> |  | 1.6<br><sub>2,1,-,3,1</sub> |  | 0.6<br><sub>0,0,-,1,1</sub> |  | 0.4<br><sub>0,0,-,3,0</sub> |  | 0.2 | 0.6 | 0.4 | 6.6 |
| Kobe Brown | 58% | 8.7<br><sub>-,-,-,15,-</sub> | 3.2<br><sub>-,-,-,5,-</sub> |  | 1.6<br><sub>-,-,-,5,-</sub> |  | 0.7<br><sub>-,-,-,1,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.5 |

</details>


### DEN @ MIN
Out: Joan Beringer (MIN), Jaylen Clark (MIN), Anthony Edwards (MIN), Bones Hyland (MIN), Jonathan Kuminga (MIN), Terrence Shannon Jr. (MIN), Trevon Brazile (DEN), Rui Hachimura (DEN), Spencer Jones (DEN), Derrick Jones Jr. (DEN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trey Lyles REB over 5.5 (6+) | DEN @ MIN | draftkings | 2.06 | 2.05 | 1.70 | 58.7% | 45.5% | 48.9% | +0.7% | +20.9% | 0.1% |
| Jaden McDaniels RA over 9.5 (10+) | DEN @ MIN | draftkings | 2.05 | 2.04 | 1.71 | 58.6% | 45.7% | 49.0% | +0.4% | +20.2% | 0.1% |
| Jaden McDaniels AST over 3.5 (4+) | DEN @ MIN | draftkings | 2.09 | 2.08 | 1.75 | 57.1% | 44.9% | 48.0% | +0.4% | +19.3% | 0.1% |
| Marvin Bagley III PR over 10.5 (11+) | DEN @ MIN | draftkings | 1.85 | 1.84 | 1.54 | 64.9% | 50.6% | 54.2% | +0.2% | +19.9% | 0.1% |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 37.8<br><sub>26,30,37,37,37</sub> | 27.3<br><sub>15,39,27,38,19</sub> | 25.5 · –<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>3,7,3,4,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.7<br><sub>5,7,7,3,9</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>1,8,5,4,1</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.9 | 2.5 | 37.6 |
| Nikola Jokic | 99% | 36.9<br><sub>29,30,36,30,36</sub> | 25.3<br><sub>13,14,22,24,32</sub> | 26.5 · –<br><sub>o 48% · u 52%</sub> | 10.4<br><sub>8,6,14,7,7</sub> | 10.5<br><sub>o 48% · u 52%</sub> | 8.4<br><sub>12,10,14,12,2</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>1,2,0,1,4</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.5 | 1.0 | 3.6 | 44.2 |
| Christian Braun | 99% | 33.2<br><sub>19,18,30,20,35</sub> | 12.1<br><sub>4,9,13,9,16</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>4,2,3,4,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>1,2,0,2,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>0,1,1,1,4</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.5 | 1.1 | 18.9 |
| Cameron Johnson | 99% | 31.6<br><sub>20,20,32,28,25</sub> | 12.9<br><sub>12,11,15,6,0</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>3,5,5,3,1</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>1,4,2,2,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.8<br><sub>2,1,1,1,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.4 | 1.0 | 18.9 |
| Kris Dunn | 99% | 28.2<br><sub>20,20,26,26,30</sub> | 6.5<br><sub>4,11,0,4,7</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>3,2,1,8,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>7,5,3,4,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 0.7<br><sub>1,3,0,0,1</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 2.2 | 0.4 | 1.2 | 14.1 |
| Julian Strawther | 96% | 25.1<br><sub>17,21,25,25,26</sub> | 12.4<br><sub>13,15,19,18,9</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>3,6,3,3,1</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>1,2,2,3,3</sub> |  | 1.6<br><sub>1,3,2,1,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.8 | 0.2 | 1.2 | 17.5 |
| Marvin Bagley III | 99% | 19.3<br><sub>19,14,12,15,18</sub> | 8.2<br><sub>13,2,6,6,8</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 5.3<br><sub>6,3,3,5,6</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 0.9<br><sub>1,1,1,0,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 0.8 | 14.4 |
| Bryce Hopkins | 67% | 16.6<br><sub>-,-,9,14,15</sub> | 4.8<br><sub>-,-,4,4,2</sub> |  | 3.9<br><sub>-,-,5,7,6</sub> |  | 0.5<br><sub>-,-,0,0,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.5 | 0.2 | 0.7 | 9.1 |
| Ryan Nembhard | 76% | 12.5<br><sub>9,5,-,4,3</sub> | 4.2<br><sub>2,1,-,7,0</sub> |  | 1.4<br><sub>0,1,-,0,0</sub> |  | 2.1<br><sub>4,0,-,1,2</sub> |  | 0.3<br><sub>0,0,-,1,0</sub> |  | 0.5 | 0.1 | 0.8 | 7.7 |
| Tyus Jones | 64% | 9.8<br><sub>5,3,-,3,3</sub> | 2.4<br><sub>0,1,-,0,0</sub> |  | 1.0<br><sub>2,0,-,0,0</sub> |  | 1.4<br><sub>1,0,-,0,0</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 4.8 |
| Cam Whitmore | 67% | 9.7<br><sub>-,-,-,3,3</sub> | 4.3<br><sub>-,-,-,2,0</sub> |  | 1.7<br><sub>-,-,-,1,0</sub> |  | 0.5<br><sub>-,-,-,1,0</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.2 | 0.5 | 6.4 |
| Alpha Diallo | 64% | 9.5<br><sub>9,5,-,3,3</sub> | 3.2<br><sub>3,3,-,0,3</sub> |  | 1.4<br><sub>2,1,-,0,0</sub> |  | 0.5<br><sub>0,1,-,0,0</sub> |  | 0.2<br><sub>1,1,-,0,1</sub> |  | 0.3 | 0.3 | 0.4 | 5.0 |
| DaRon Holmes II | 64% | 8.8<br><sub>-,4,-,3,3</sub> | 2.8<br><sub>-,2,-,0,2</sub> |  | 1.7<br><sub>-,2,-,1,1</sub> |  | 0.4<br><sub>-,0,-,0,0</sub> |  | 0.3<br><sub>-,0,-,0,0</sub> |  | 0.2 | 0.2 | 0.4 | 4.9 |

</details>

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels | 96% | 36.9<br><sub>32,36,36,33,34</sub> | 20.4<br><sub>13,9,22,22,25</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>4,6,5,5,4</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 4.1<br><sub>0,2,3,4,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>1,0,2,2,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.8 | 2.3 | 31.0 |
| Ayo Dosunmu | 99% | 36.6<br><sub>24,36,35,34,33</sub> | 19.6<br><sub>7,14,18,8,16</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>2,2,7,2,9</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>1,6,4,6,4</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 2.2<br><sub>1,0,3,1,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.6 | 2.5 | 28.9 |
| Rudy Gobert | 97% | 35.1<br><sub>36,40,33,36,36</sub> | 12.9<br><sub>13,23,10,17,17</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 12.9<br><sub>14,18,13,14,20</sub> | 12.5<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>6,3,5,0,6</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.1 | 1.6 | 28.7 |
| LaMelo Ball | 99% | 34.1<br><sub>35,31,35,32,27</sub> | 22.4<br><sub>39,11,21,15,14</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>4,5,6,5,3</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 7.6<br><sub>7,8,4,6,7</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>6,1,3,2,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.3 | 0.2 | 3.7 | 35.0 |
| Trey Lyles | 99% | 27.8<br><sub>22,20,27,23,24</sub> | 10.4<br><sub>7,8,9,5,8</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 6.4<br><sub>5,3,6,11,4</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>1,0,3,2,4</sub> |  | 1.6<br><sub>1,2,1,1,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.7 | 0.4 | 0.9 | 18.6 |
| Donte DiVincenzo | 97% | 25.8<br><sub>-,-,24,-,21</sub> | 12.1<br><sub>-,-,13,-,8</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>-,-,0,-,5</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 3.2<br><sub>-,-,3,-,3</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 2.3<br><sub>-,-,4,-,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.3 | 1.4 | 18.5 |
| Zyon Pullin | 96% | 20.0<br><sub>19,5,24,18,17</sub> | 7.5<br><sub>7,0,9,4,5</sub> |  | 2.4<br><sub>1,2,1,2,2</sub> |  | 3.2<br><sub>4,3,1,4,4</sub> |  | 0.3<br><sub>0,0,1,0,1</sub> |  | 0.7 | 0.1 | 1.1 | 13.2 |
| Cody Williams | 52% | 17.4<br><sub>-,-,-,16,24</sub> | 4.9<br><sub>-,-,-,11,7</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>-,-,-,3,5</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.5<br><sub>-,-,-,0,1</sub> |  | 0.4<br><sub>-,-,-,3,0</sub> | 0.5<br><sub>o 46% · u 54%</sub> | 0.5 | 0.4 | 0.8 | 7.9 |
| Johni Broome | 88% | 12.8<br><sub>2,-,10,12,12</sub> | 4.2<br><sub>0,-,2,4,10</sub> |  | 3.5<br><sub>1,-,4,1,3</sub> |  | 0.6<br><sub>0,-,2,0,1</sub> |  | 0.2<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.5 | 0.6 | 8.4 |
| Isaiah Evans | 52% | 12.8<br><sub>-,-,-,18,12</sub> | 4.3<br><sub>-,-,-,7,3</sub> |  | 1.9<br><sub>-,-,-,5,1</sub> |  | 1.1<br><sub>-,-,-,2,2</sub> |  | 0.5<br><sub>-,-,-,1,1</sub> |  | 0.3 | 0.4 | 0.5 | 7.3 |
| Rocco Zikarsky | 43% | 7.5<br><sub>-,3,-,-,-</sub> | 2.3<br><sub>-,0,-,-,-</sub> |  | 2.5<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.6 | 0.3 | 5.2 |

</details>


### BKN @ SAC
Out: Leaky Black (SAC), De'Andre Hunter (SAC), Ben Simmons (SAC), Gabe Vincent (SAC), Chaney Johnson (BKN), Drake Powell (BKN), Ben Saraf (BKN), Nolan Traore (BKN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zach LaVine AST over 2.5 (3+) | BKN @ SAC | draftkings | 2.29 | 2.26 | 1.87 | 53.5% | 41.0% | 44.2% | +1.2% | +22.6% | 0.2% |
| Mikel Brown Jr. 3PM under 2.5 | BKN @ SAC | draftkings | 2.09 | 2.09 | 1.74 | 57.4% | 44.7% | 48.0% | +0.2% | +20.0% | 0.1% |

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 33.5<br><sub>22,39,39,30,35</sub> | 22.3<br><sub>10,19,33,23,26</sub> | 23.5 · –<br><sub>o 45% · u 55%</sub> | 6.7<br><sub>5,14,9,7,6</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>1,5,3,2,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>1,0,3,3,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.2 | 3.1 | 33.4 |
| Trey Murphy III | 99% | 31.9<br><sub>-,35,35,26,29</sub> | 16.4<br><sub>-,13,27,9,10</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>-,7,5,3,6</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>-,1,3,0,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>-,3,4,0,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.3 | 0.5 | 1.5 | 23.4 |
| Mikel Brown Jr. | 99% | 28.6<br><sub>-,36,31,28,28</sub> | 15.5<br><sub>-,12,23,10,13</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>-,1,6,2,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>-,5,4,5,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.4<br><sub>-,2,5,1,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.2 | 2.2 | 22.2 |
| Day'Ron Sharpe | 99% | 26.5<br><sub>-,24,29,28,29</sub> | 10.0<br><sub>-,7,6,11,5</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 8.6<br><sub>-,7,8,8,9</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>-,2,5,6,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 0.3<br><sub>-,0,0,1,1</sub> |  | 1.2 | 1.1 | 1.4 | 22.3 |
| Danny Wolf | 99% | 24.2<br><sub>25,22,29,24,27</sub> | 8.9<br><sub>8,7,0,8,14</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>10,4,4,7,2</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>3,0,2,4,3</sub> |  | 1.3<br><sub>2,1,0,2,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.6 | 0.5 | 1.2 | 16.4 |
| Egor Demin | 99% | 18.0<br><sub>30,21,17,19,13</sub> | 8.8<br><sub>19,11,9,9,6</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>2,2,0,2,2</sub> |  | 2.3<br><sub>2,0,2,4,2</sub> |  | 1.4<br><sub>3,3,1,3,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.3 | 1.3 | 13.1 |
| Noah Clowney | 99% | 15.2<br><sub>24,4,9,22,8</sub> | 5.8<br><sub>7,0,0,10,2</sub> |  | 2.5<br><sub>4,3,0,6,2</sub> |  | 0.9<br><sub>4,0,0,0,2</sub> |  | 0.8<br><sub>1,0,0,2,0</sub> |  | 0.4 | 0.4 | 0.6 | 9.2 |
| Tyler Bilodeau | 72% | 15.2<br><sub>32,17,23,16,15</sub> | 5.2<br><sub>19,6,9,8,6</sub> |  | 2.9<br><sub>6,3,5,2,4</sub> |  | 0.8<br><sub>4,0,1,0,0</sub> |  | 0.7<br><sub>4,2,2,2,2</sub> |  | 0.5 | 0.3 | 0.6 | 8.9 |
| Jordan Poole | 98% | 14.5<br><sub>18,9,4,5,19</sub> | 8.1<br><sub>17,5,2,0,17</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>3,1,0,0,1</sub> |  | 1.7<br><sub>2,2,0,0,3</sub> |  | 1.1<br><sub>2,1,0,0,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.5 | 0.2 | 1.0 | 11.2 |
| Grant Nelson | 98% | 12.1<br><sub>24,13,15,12,9</sub> | 2.9<br><sub>4,3,1,2,4</sub> |  | 2.4<br><sub>2,2,6,1,1</sub> |  | 2.0<br><sub>7,2,2,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.6 | 0.5 | 7.3 |
| Moritz Wagner | 99% | 11.6<br><sub>17,11,4,8,11</sub> | 6.1<br><sub>9,4,0,3,6</sub> |  | 2.7<br><sub>5,2,1,1,4</sub> |  | 1.1<br><sub>3,2,2,0,1</sub> |  | 0.5<br><sub>2,0,0,1,1</sub> |  | 0.4 | 0.2 | 0.7 | 10.0 |
| Keon Ellis | 72% | 11.5<br><sub>22,-,-,14,3</sub> | 3.3<br><sub>13,-,-,6,0</sub> |  | 1.2<br><sub>2,-,-,3,0</sub> |  | 0.8<br><sub>0,-,-,1,0</sub> |  | 0.3<br><sub>1,-,-,1,0</sub> |  | 0.6 | 0.3 | 0.3 | 5.3 |
| Joshua Jefferson | 88% | 9.7<br><sub>26,8,5,5,15</sub> | 3.1<br><sub>6,3,3,0,9</sub> |  | 2.0<br><sub>9,1,1,2,1</sub> |  | 0.7<br><sub>1,1,0,1,2</sub> |  | 0.3<br><sub>1,1,1,0,3</sub> |  | 0.3 | 0.1 | 0.4 | 5.8 |
| Josh Minott | 38% | 7.0<br><sub>-,-,-,5,-</sub> | 3.8<br><sub>-,-,-,7,-</sub> |  | 1.2<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,2,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.4 |

</details>

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 36.9<br><sub>33,29,42,36,30</sub> | 24.4<br><sub>25,17,28,37,14</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>3,1,3,0,6</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 7.8<br><sub>13,6,11,5,5</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>2,2,6,4,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.4 | 3.2 | 35.6 |
| Zach LaVine | 97% | 32.5<br><sub>34,18,33,36,20</sub> | 18.2<br><sub>19,7,25,19,7</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>4,1,2,5,5</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.9<br><sub>3,2,3,4,0</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>3,1,3,1,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.3 | 1.9 | 24.5 |
| Domantas Sabonis | 99% | 31.4<br><sub>36,22,36,29,20</sub> | 15.1<br><sub>20,9,14,25,5</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 11.9<br><sub>15,9,7,12,11</sub> | 11.5<br><sub>o 53% · u 47%</sub> | 4.5<br><sub>3,2,2,7,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 0.3<br><sub>0,0,0,2,0</sub> |  | 0.8 | 0.3 | 2.7 | 31.5 |
| Precious Achiuwa | 99% | 29.9<br><sub>34,24,42,33,21</sub> | 11.9<br><sub>8,7,18,8,5</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>5,2,7,5,5</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>1,3,1,1,0</sub> |  | 0.3<br><sub>0,1,0,0,0</sub> |  | 1.2 | 0.9 | 1.5 | 20.4 |
| Keegan Murray | 99% | 29.6<br><sub>-,-,-,-,-</sub> | 11.1<br><sub>-,-,-,-,-</sub> | 8.5 · –<br><sub>o 56% · u 44%</sub> | 4.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.9 | 0.8 | 1.0 | 17.3 |
| Maxime Raynaud | 98% | 20.7<br><sub>12,21,12,18,22</sub> | 9.4<br><sub>4,9,4,6,12</sub> |  | 5.5<br><sub>4,7,1,5,4</sub> |  | 1.6<br><sub>1,4,2,3,3</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 1.2 | 16.6 |
| Malik Monk | 91% | 19.6<br><sub>10,19,18,13,28</sub> | 9.7<br><sub>6,12,9,7,14</sub> |  | 1.9<br><sub>0,1,0,2,6</sub> |  | 3.5<br><sub>0,4,3,1,8</sub> |  | 1.3<br><sub>2,1,1,1,2</sub> |  | 0.7 | 0.3 | 1.4 | 15.1 |
| Emanuel Sharp | 99% | 17.9<br><sub>13,26,14,13,22</sub> | 4.9<br><sub>2,3,5,0,0</sub> |  | 1.6<br><sub>2,2,1,0,0</sub> |  | 0.9<br><sub>2,1,0,0,0</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.3 | 0.6 | 7.4 |
| Dylan Cardwell | 72% | 12.8<br><sub>5,15,-,1,15</sub> | 3.8<br><sub>0,10,-,0,8</sub> |  | 4.6<br><sub>4,9,-,0,9</sub> |  | 0.7<br><sub>0,0,-,0,1</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.8 | 0.6 | 9.1 |
| Alex Karaban | 52% | 12.8<br><sub>-,-,-,-,16</sub> | 3.5<br><sub>-,-,-,-,8</sub> |  | 2.0<br><sub>-,-,-,-,4</sub> |  | 0.7<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,2</sub> |  | 0.4 | 0.2 | 0.5 | 6.2 |
| Daeqwon Plowden | 86% | 12.4<br><sub>2,10,13,14,8</sub> | 4.2<br><sub>0,1,3,3,8</sub> |  | 1.5<br><sub>0,2,2,5,4</sub> |  | 0.7<br><sub>0,1,1,1,1</sub> |  | 0.5<br><sub>0,0,1,1,1</sub> |  | 0.4 | 0.1 | 0.4 | 6.4 |
| Jonathan Mogbo | 52% | 12.0<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.3 | 0.5 | 5.8 |
| Sean Pedulla | 16% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.8 |

</details>


### LAL @ NOP
Out: Zion Williamson (NOP)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 121.9–105.9 | LAL 87% | 1.15 / 7.79 | NOP +15.5 | 227.5 | NOP +10.5 covers 35%; o225.5 54% |
| Expected (weighted by chance each plays) | 120.6–107.8 | LAL 81% | 1.23 / 5.37 | NOP +12.5 | 228.5 | NOP +10.5 covers 43%; o225.5 55% |
| if Michael Porter Jr. plays | 119.8–107.5 | LAL 81% | 1.24 / 5.20 | NOP +12.5 | 227.5 | NOP +10.5 covers 45%; o225.5 53% |
| if Herbert Jones plays | 121.4–106.3 | LAL 86% | 1.17 / 7.03 | NOP +15.5 | 227.5 | NOP +10.5 covers 37%; o225.5 54% |
| if Saddiq Bey plays | 120.1–107.5 | LAL 81% | 1.23 / 5.40 | NOP +12.5 | 227.5 | NOP +10.5 covers 44%; o225.5 54% |
| if Walker Kessler plays | 121.8–106.4 | LAL 86% | 1.16 / 7.29 | NOP +15.5 | 228.5 | NOP +10.5 covers 36%; o225.5 55% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Michael Porter Jr. (NOP) | Questionable | 55% | 33.6 | 19.7 | 6.4 | 2.3 | 2.7 | 0.9 | 0.3 | 2.1 | 28.4 | full tables below |
| Herbert Jones (NOP) | Questionable | 55% | 24.7 | 7.2 | 2.7 | 1.9 | 0.9 | 1.5 | 0.4 | 1.3 | 11.8 | full tables below |
| Saddiq Bey (NOP) | Questionable | 55% | 29.3 | 16.0 | 4.6 | 2.2 | 2.1 | 1.1 | 0.2 | 1.1 | 22.8 | full tables below |
| Walker Kessler (LAL) | Questionable | 55% | 30.1 | 10.8 | 11.8 | 1.9 | 0.0 | 0.7 | 3.0 | 1.4 | 24.5 | full tables below |

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves | 99% | 36.5<br><sub>37,27,34,36,35</sub> | 25.2<br><sub>16,18,25,40,19</sub> | 23.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>2,3,7,3,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.8<br><sub>6,4,6,9,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>0,1,1,4,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.5 | 3.0 | 35.4 |
| Luka Doncic | 99% | 36.2<br><sub>36,24,-,-,35</sub> | 36.5<br><sub>39,24,-,-,40</sub> | 33.5 · –<br><sub>o 50% · u 50%</sub> | 6.7<br><sub>6,2,-,-,3</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 7.8<br><sub>7,8,-,-,10</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>5,4,-,-,6</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.8 | 0.6 | 4.4 | 51.0 |
| Quentin Grimes | 99% | 31.1<br><sub>20,22,32,36,30</sub> | 13.5<br><sub>3,4,18,23,21</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>3,4,2,3,6</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>0,2,5,5,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>0,0,3,3,7</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.4 | 1.6 | 20.2 |
| Jake LaRavia | 99% | 25.4<br><sub>33,18,28,24,18</sub> | 6.9<br><sub>9,4,5,8,15</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>5,3,5,4,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>1,0,1,3,1</sub> |  | 0.8<br><sub>1,1,1,1,2</sub> |  | 1.2 | 0.6 | 0.9 | 13.1 |
| Matisse Thybulle | 99% | 23.8<br><sub>23,16,27,29,24</sub> | 5.5<br><sub>3,0,13,4,0</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>1,4,2,1,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>3,0,0,2,2</sub> |  | 0.9<br><sub>1,0,3,1,0</sub> |  | 2.3 | 0.8 | 0.8 | 9.4 |
| Ziaire Williams | 99% | 19.6<br><sub>23,18,19,18,16</sub> | 6.9<br><sub>5,16,4,10,2</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>3,1,2,4,1</sub> |  | 1.0<br><sub>1,0,0,2,0</sub> |  | 0.9<br><sub>1,2,0,2,0</sub> |  | 0.8 | 0.3 | 0.7 | 10.5 |
| Sandro Mamukelashvili | 99% | 17.6<br><sub>11,16,13,16,20</sub> | 6.7<br><sub>5,7,7,6,8</sub> |  | 4.1<br><sub>2,6,1,4,5</sub> |  | 1.2<br><sub>0,0,0,3,2</sub> |  | 0.7<br><sub>1,2,1,0,0</sub> |  | 0.6 | 0.5 | 0.6 | 11.9 |
| Collin Sexton | 99% | 15.7<br><sub>12,13,20,20,8</sub> | 9.0<br><sub>10,10,14,11,6</sub> |  | 1.7<br><sub>1,0,4,1,0</sub> |  | 1.9<br><sub>1,1,5,1,3</sub> |  | 0.9<br><sub>2,2,2,1,0</sub> |  | 0.7 | 0.2 | 1.2 | 12.6 |
| Carson Cooper | 52% | 13.7<br><sub>-,-,-,14,15</sub> | 3.1<br><sub>-,-,-,0,4</sub> |  | 3.8<br><sub>-,-,-,5,1</sub> |  | 1.1<br><sub>-,-,-,0,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.5 | 0.7 | 8.0 |
| Jarred Vanderbilt | 52% | 11.1<br><sub>11,11,14,-,-</sub> | 2.2<br><sub>2,0,2,-,-</sub> |  | 3.6<br><sub>4,6,6,-,-</sub> |  | 0.8<br><sub>1,2,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.7 | 0.2 | 0.5 | 6.6 |
| Adou Thiero | 91% | 9.4<br><sub>-,16,9,12,2</sub> | 2.6<br><sub>-,3,0,3,0</sub> |  | 2.1<br><sub>-,6,1,3,0</sub> |  | 0.5<br><sub>-,1,0,0,0</sub> |  | 0.1<br><sub>-,0,0,1,0</sub> |  | 0.4 | 0.5 | 0.5 | 5.1 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Arthur Kaluma | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Kevon Looney | 25% | 8.0<br><sub>-,7,-,-,-</sub> | 1.8<br><sub>-,2,-,-,-</sub> |  | 3.4<br><sub>-,3,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.3 | 0.2 | 5.7 |
| Cameron Carr | 58% | 7.7<br><sub>-,12,5,-,-</sub> | 3.5<br><sub>-,11,2,-,-</sub> |  | 1.1<br><sub>-,2,1,-,-</sub> |  | 0.5<br><sub>-,1,1,-,-</sub> |  | 0.4<br><sub>-,3,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.1 |
| Jaden Hardy | 52% | 6.5<br><sub>-,6,6,-,2</sub> | 3.7<br><sub>-,6,0,-,3</sub> |  | 0.7<br><sub>-,0,0,-,1</sub> |  | 0.6<br><sub>-,2,1,-,0</sub> |  | 0.4<br><sub>-,2,0,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 5.0 |
| Bronny James | 52% | 6.0<br><sub>-,9,6,-,2</sub> | 2.0<br><sub>-,0,7,-,0</sub> |  | 0.5<br><sub>-,0,1,-,0</sub> |  | 0.3<br><sub>-,0,0,-,0</sub> |  | 0.1<br><sub>-,0,1,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 2.7 |
| Chris Manon | 33% | 5.8<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.3 |

</details>

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jeremiah Fears | 99% | 34.4<br><sub>36,39,32,29,30</sub> | 19.4<br><sub>16,24,15,14,8</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>3,5,5,4,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 5.9<br><sub>5,6,4,6,3</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 1.4<br><sub>0,2,0,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.5 | 0.5 | 3.4 | 29.8 |
| Jalen Green | 99% | 31.7<br><sub>34,35,19,27,28</sub> | 19.4<br><sub>16,19,11,14,19</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>4,0,1,1,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>5,1,0,1,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>2,2,1,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.3 | 2.8 | 26.8 |
| Bryce McGowens | 91% | 29.1<br><sub>14,23,18,7,27</sub> | 11.3<br><sub>2,9,0,0,2</sub> |  | 3.3<br><sub>3,1,2,0,3</sub> |  | 1.9<br><sub>1,1,0,0,1</sub> |  | 1.2<br><sub>0,0,0,0,0</sub> |  | 1.3 | 0.3 | 1.3 | 16.5 |
| Derik Queen | 99% | 27.9<br><sub>16,25,15,20,21</sub> | 14.9<br><sub>2,7,8,6,15</sub> |  | 8.7<br><sub>4,6,5,9,10</sub> |  | 3.3<br><sub>3,3,2,5,6</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 1.4 | 1.2 | 2.8 | 26.9 |
| Bennedict Mathurin | 88% | 27.0<br><sub>-,-,-,10,25</sub> | 13.9<br><sub>-,-,-,6,20</sub> |  | 4.2<br><sub>-,-,-,1,3</sub> |  | 2.0<br><sub>-,-,-,1,1</sub> |  | 1.1<br><sub>-,-,-,1,2</sub> |  | 0.7 | 0.2 | 1.8 | 20.1 |
| Trendon Watford | 98% | 26.6<br><sub>20,22,7,16,20</sub> | 8.8<br><sub>12,5,0,3,2</sub> |  | 5.1<br><sub>3,6,0,2,5</sub> |  | 2.2<br><sub>0,3,0,1,1</sub> |  | 0.6<br><sub>2,0,0,1,0</sub> |  | 0.8 | 0.5 | 1.6 | 16.1 |
| Yves Missi | 99% | 22.6<br><sub>23,19,17,6,7</sub> | 7.4<br><sub>7,2,6,2,2</sub> |  | 7.4<br><sub>6,6,6,2,3</sub> |  | 1.3<br><sub>0,4,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.1 | 16.1 |
| DeAndre Jordan | 64% | 21.8<br><sub>-,1,17,15,19</sub> | 5.5<br><sub>-,0,2,0,7</sub> |  | 8.1<br><sub>-,0,7,6,5</sub> |  | 1.2<br><sub>-,0,0,0,3</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.6 | 0.6 | 1.0 | 14.7 |
| Karlo Matkovic | 67% | 20.0<br><sub>-,-,-,3,7</sub> | 6.8<br><sub>-,-,-,2,2</sub> |  | 4.3<br><sub>-,-,-,1,1</sub> |  | 0.9<br><sub>-,-,-,0,1</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.7 | 0.8 | 12.1 |
| Jaron Pierre Jr. | 54% | 18.8<br><sub>-,-,-,-,-</sub> | 8.1<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.2 | 1.1 | 12.2 |
| Terance Mann | 58% | 15.8<br><sub>-,-,-,8,7</sub> | 3.6<br><sub>-,-,-,6,2</sub> |  | 1.8<br><sub>-,-,-,1,0</sub> |  | 1.3<br><sub>-,-,-,1,0</sub> |  | 0.3<br><sub>-,-,-,2,0</sub> |  | 0.5 | 0.2 | 0.7 | 6.8 |

</details>

<details><summary>if Michael Porter Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves (LAL) | 99% | 36.5<br><sub>37,27,34,36,35</sub> | 25.0<br><sub>16,18,25,40,19</sub> | 23.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>2,3,7,3,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.7<br><sub>6,4,6,9,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>0,1,1,4,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.5 | 3.0 | 35.1 |
| Luka Doncic (LAL) | 99% | 36.2<br><sub>36,24,-,-,35</sub> | 36.2<br><sub>39,24,-,-,40</sub> | 33.5 · –<br><sub>o 50% · u 50%</sub> | 6.6<br><sub>6,2,-,-,3</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 7.8<br><sub>7,8,-,-,10</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>5,4,-,-,6</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.8 | 0.6 | 4.4 | 50.6 |
| Quentin Grimes (LAL) | 99% | 31.1<br><sub>20,22,32,36,30</sub> | 13.4<br><sub>3,4,18,23,21</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>3,4,2,3,6</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>0,2,5,5,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>0,0,3,3,7</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.4 | 1.6 | 20.2 |
| Jake LaRavia (LAL) | 99% | 25.3<br><sub>33,18,28,24,18</sub> | 6.8<br><sub>9,4,5,8,15</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>5,3,5,4,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>1,0,1,3,1</sub> |  | 0.8<br><sub>1,1,1,1,2</sub> |  | 1.2 | 0.6 | 0.9 | 13.0 |
| Matisse Thybulle (LAL) | 99% | 23.9<br><sub>23,16,27,29,24</sub> | 5.5<br><sub>3,0,13,4,0</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>1,4,2,1,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>3,0,0,2,2</sub> |  | 0.9<br><sub>1,0,3,1,0</sub> |  | 2.3 | 0.8 | 0.8 | 9.4 |
| Ziaire Williams (LAL) | 99% | 19.6<br><sub>23,18,19,18,16</sub> | 6.8<br><sub>5,16,4,10,2</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>3,1,2,4,1</sub> |  | 0.9<br><sub>1,0,0,2,0</sub> |  | 0.9<br><sub>1,2,0,2,0</sub> |  | 0.8 | 0.3 | 0.7 | 10.5 |
| Sandro Mamukelashvili (LAL) | 99% | 17.7<br><sub>11,16,13,16,20</sub> | 6.6<br><sub>5,7,7,6,8</sub> |  | 4.1<br><sub>2,6,1,4,5</sub> |  | 1.2<br><sub>0,0,0,3,2</sub> |  | 0.7<br><sub>1,2,1,0,0</sub> |  | 0.6 | 0.5 | 0.6 | 11.9 |
| Collin Sexton (LAL) | 99% | 15.8<br><sub>12,13,20,20,8</sub> | 8.9<br><sub>10,10,14,11,6</sub> |  | 1.7<br><sub>1,0,4,1,0</sub> |  | 1.9<br><sub>1,1,5,1,3</sub> |  | 0.9<br><sub>2,2,2,1,0</sub> |  | 0.7 | 0.2 | 1.2 | 12.5 |
| Carson Cooper (LAL) | 52% | 13.6<br><sub>-,-,-,14,15</sub> | 3.1<br><sub>-,-,-,0,4</sub> |  | 3.8<br><sub>-,-,-,5,1</sub> |  | 1.1<br><sub>-,-,-,0,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.5 | 0.7 | 8.0 |
| Jarred Vanderbilt (LAL) | 52% | 11.1<br><sub>11,11,14,-,-</sub> | 2.2<br><sub>2,0,2,-,-</sub> |  | 3.6<br><sub>4,6,6,-,-</sub> |  | 0.8<br><sub>1,2,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.7 | 0.2 | 0.5 | 6.6 |
| Adou Thiero (LAL) | 91% | 9.5<br><sub>-,16,9,12,2</sub> | 2.5<br><sub>-,3,0,3,0</sub> |  | 2.1<br><sub>-,6,1,3,0</sub> |  | 0.5<br><sub>-,1,0,0,0</sub> |  | 0.1<br><sub>-,0,0,1,0</sub> |  | 0.4 | 0.5 | 0.5 | 5.2 |
| AK Okereke (LAL) | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 6.0 |
| Kevon Looney (LAL) | 25% | 8.3<br><sub>-,7,-,-,-</sub> | 1.8<br><sub>-,2,-,-,-</sub> |  | 3.5<br><sub>-,3,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.3 | 0.2 | 5.8 |
| Cameron Carr (LAL) | 58% | 7.7<br><sub>-,12,5,-,-</sub> | 3.5<br><sub>-,11,2,-,-</sub> |  | 1.1<br><sub>-,2,1,-,-</sub> |  | 0.4<br><sub>-,1,1,-,-</sub> |  | 0.4<br><sub>-,3,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.0 |
| Jaden Hardy (LAL) | 52% | 6.5<br><sub>-,6,6,-,2</sub> | 3.7<br><sub>-,6,0,-,3</sub> |  | 0.7<br><sub>-,0,0,-,1</sub> |  | 0.6<br><sub>-,2,1,-,0</sub> |  | 0.5<br><sub>-,2,0,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 5.0 |
| Bronny James (LAL) | 52% | 6.0<br><sub>-,9,6,-,2</sub> | 2.0<br><sub>-,0,7,-,0</sub> |  | 0.5<br><sub>-,0,1,-,0</sub> |  | 0.2<br><sub>-,0,0,-,0</sub> |  | 0.1<br><sub>-,0,1,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 2.7 |
| Chris Manon (LAL) | 33% | 5.8<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.2 |
| Jeremiah Fears (NOP) | 99% | 33.7<br><sub>36,39,32,29,30</sub> | 17.4<br><sub>16,24,15,14,8</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>3,5,5,4,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 5.5<br><sub>5,6,4,6,3</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>0,2,0,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.4 | 0.5 | 3.1 | 27.2 |
| Michael Porter Jr. (NOP) | 100% | 33.6<br><sub>31,28,32,25,-</sub> | 19.7<br><sub>11,11,19,10,-</sub> | 17.5 · – | 6.4<br><sub>10,9,9,0,-</sub> | 6.5 | 2.3<br><sub>4,1,3,2,-</sub> |  | 2.7<br><sub>2,1,1,2,-</sub> | 2.5 | 0.9 | 0.3 | 2.1 | 28.4 |
| Jalen Green (NOP) | 99% | 30.9<br><sub>34,35,19,27,28</sub> | 16.9<br><sub>16,19,11,14,19</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>4,0,1,1,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.3<br><sub>5,1,0,1,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>2,2,1,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.3 | 2.5 | 23.8 |
| Derik Queen (NOP) | 99% | 25.5<br><sub>16,25,15,20,21</sub> | 12.2<br><sub>2,7,8,6,15</sub> |  | 7.9<br><sub>4,6,5,9,10</sub> |  | 3.1<br><sub>3,3,2,5,6</sub> |  | 0.4<br><sub>0,1,0,0,0</sub> |  | 1.2 | 1.1 | 2.5 | 23.2 |
| Bryce McGowens (NOP) | 91% | 25.1<br><sub>14,23,18,7,27</sub> | 9.0<br><sub>2,9,0,0,2</sub> |  | 2.7<br><sub>3,1,2,0,3</sub> |  | 1.6<br><sub>1,1,0,0,1</sub> |  | 0.9<br><sub>0,0,0,0,0</sub> |  | 1.1 | 0.3 | 1.0 | 13.3 |
| Bennedict Mathurin (NOP) | 88% | 22.7<br><sub>-,-,-,10,25</sub> | 10.7<br><sub>-,-,-,6,20</sub> |  | 3.3<br><sub>-,-,-,1,3</sub> |  | 1.7<br><sub>-,-,-,1,1</sub> |  | 0.8<br><sub>-,-,-,1,2</sub> |  | 0.6 | 0.2 | 1.4 | 15.7 |
| Trendon Watford (NOP) | 98% | 21.5<br><sub>20,22,7,16,20</sub> | 6.8<br><sub>12,5,0,3,2</sub> |  | 3.9<br><sub>3,6,0,2,5</sub> |  | 1.7<br><sub>0,3,0,1,1</sub> |  | 0.4<br><sub>2,0,0,1,0</sub> |  | 0.6 | 0.4 | 1.2 | 12.4 |
| Yves Missi (NOP) | 99% | 19.1<br><sub>23,19,17,6,7</sub> | 5.9<br><sub>7,2,6,2,2</sub> |  | 6.2<br><sub>6,6,6,2,3</sub> |  | 1.1<br><sub>0,4,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.0 | 0.9 | 13.2 |
| DeAndre Jordan (NOP) | 64% | 17.6<br><sub>-,1,17,15,19</sub> | 4.5<br><sub>-,0,2,0,7</sub> |  | 6.6<br><sub>-,0,7,6,5</sub> |  | 0.9<br><sub>-,0,0,0,3</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.5 | 0.5 | 0.9 | 12.0 |
| Jaron Pierre Jr. (NOP) | 54% | 15.4<br><sub>-,-,-,-,-</sub> | 6.1<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.9 | 9.5 |
| Karlo Matkovic (NOP) | 67% | 15.0<br><sub>-,-,-,3,7</sub> | 5.1<br><sub>-,-,-,2,2</sub> |  | 3.2<br><sub>-,-,-,1,1</sub> |  | 0.7<br><sub>-,-,-,0,1</sub> |  | 0.5<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.5 | 0.7 | 9.0 |
| Terance Mann (NOP) | 58% | 13.4<br><sub>-,-,-,8,7</sub> | 2.9<br><sub>-,-,-,6,2</sub> |  | 1.5<br><sub>-,-,-,1,0</sub> |  | 1.1<br><sub>-,-,-,1,0</sub> |  | 0.2<br><sub>-,-,-,2,0</sub> |  | 0.4 | 0.1 | 0.6 | 5.6 |

</details>

<details><summary>if Saddiq Bey plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves (LAL) | 99% | 36.5<br><sub>37,27,34,36,35</sub> | 25.1<br><sub>16,18,25,40,19</sub> | 23.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>2,3,7,3,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.7<br><sub>6,4,6,9,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>0,1,1,4,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.5 | 3.0 | 35.3 |
| Luka Doncic (LAL) | 99% | 36.2<br><sub>36,24,-,-,35</sub> | 36.2<br><sub>39,24,-,-,40</sub> | 33.5 · –<br><sub>o 50% · u 50%</sub> | 6.6<br><sub>6,2,-,-,3</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 7.8<br><sub>7,8,-,-,10</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>5,4,-,-,6</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.8 | 0.6 | 4.4 | 50.7 |
| Quentin Grimes (LAL) | 99% | 31.2<br><sub>20,22,32,36,30</sub> | 13.4<br><sub>3,4,18,23,21</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>3,4,2,3,6</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>0,2,5,5,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>0,0,3,3,7</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.4 | 1.6 | 20.2 |
| Jake LaRavia (LAL) | 99% | 25.4<br><sub>33,18,28,24,18</sub> | 6.9<br><sub>9,4,5,8,15</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>5,3,5,4,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>1,0,1,3,1</sub> |  | 0.8<br><sub>1,1,1,1,2</sub> |  | 1.2 | 0.6 | 0.9 | 13.0 |
| Matisse Thybulle (LAL) | 99% | 23.8<br><sub>23,16,27,29,24</sub> | 5.5<br><sub>3,0,13,4,0</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>1,4,2,1,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.2<br><sub>3,0,0,2,2</sub> |  | 0.9<br><sub>1,0,3,1,0</sub> |  | 2.3 | 0.8 | 0.8 | 9.4 |
| Ziaire Williams (LAL) | 99% | 19.6<br><sub>23,18,19,18,16</sub> | 6.8<br><sub>5,16,4,10,2</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>3,1,2,4,1</sub> |  | 1.0<br><sub>1,0,0,2,0</sub> |  | 0.9<br><sub>1,2,0,2,0</sub> |  | 0.8 | 0.3 | 0.7 | 10.5 |
| Sandro Mamukelashvili (LAL) | 99% | 17.7<br><sub>11,16,13,16,20</sub> | 6.6<br><sub>5,7,7,6,8</sub> |  | 4.1<br><sub>2,6,1,4,5</sub> |  | 1.2<br><sub>0,0,0,3,2</sub> |  | 0.7<br><sub>1,2,1,0,0</sub> |  | 0.6 | 0.5 | 0.6 | 11.9 |
| Collin Sexton (LAL) | 99% | 15.7<br><sub>12,13,20,20,8</sub> | 8.9<br><sub>10,10,14,11,6</sub> |  | 1.7<br><sub>1,0,4,1,0</sub> |  | 1.9<br><sub>1,1,5,1,3</sub> |  | 0.9<br><sub>2,2,2,1,0</sub> |  | 0.6 | 0.2 | 1.2 | 12.5 |
| Carson Cooper (LAL) | 52% | 13.6<br><sub>-,-,-,14,15</sub> | 3.2<br><sub>-,-,-,0,4</sub> |  | 3.8<br><sub>-,-,-,5,1</sub> |  | 1.1<br><sub>-,-,-,0,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.5 | 0.7 | 8.0 |
| Jarred Vanderbilt (LAL) | 52% | 11.1<br><sub>11,11,14,-,-</sub> | 2.2<br><sub>2,0,2,-,-</sub> |  | 3.6<br><sub>4,6,6,-,-</sub> |  | 0.8<br><sub>1,2,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.7 | 0.2 | 0.5 | 6.6 |
| Adou Thiero (LAL) | 91% | 9.5<br><sub>-,16,9,12,2</sub> | 2.6<br><sub>-,3,0,3,0</sub> |  | 2.1<br><sub>-,6,1,3,0</sub> |  | 0.5<br><sub>-,1,0,0,0</sub> |  | 0.1<br><sub>-,0,0,1,0</sub> |  | 0.4 | 0.5 | 0.5 | 5.2 |
| AK Okereke (LAL) | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Kevon Looney (LAL) | 25% | 8.2<br><sub>-,7,-,-,-</sub> | 1.8<br><sub>-,2,-,-,-</sub> |  | 3.5<br><sub>-,3,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.3 | 0.2 | 5.8 |
| Cameron Carr (LAL) | 58% | 7.7<br><sub>-,12,5,-,-</sub> | 3.5<br><sub>-,11,2,-,-</sub> |  | 1.1<br><sub>-,2,1,-,-</sub> |  | 0.5<br><sub>-,1,1,-,-</sub> |  | 0.4<br><sub>-,3,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.1 |
| Jaden Hardy (LAL) | 52% | 6.5<br><sub>-,6,6,-,2</sub> | 3.6<br><sub>-,6,0,-,3</sub> |  | 0.7<br><sub>-,0,0,-,1</sub> |  | 0.6<br><sub>-,2,1,-,0</sub> |  | 0.4<br><sub>-,2,0,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 4.9 |
| Bronny James (LAL) | 52% | 6.0<br><sub>-,9,6,-,2</sub> | 2.0<br><sub>-,0,7,-,0</sub> |  | 0.5<br><sub>-,0,1,-,0</sub> |  | 0.3<br><sub>-,0,0,-,0</sub> |  | 0.1<br><sub>-,0,1,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 2.7 |
| Chris Manon (LAL) | 33% | 5.6<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.1 |
| Jeremiah Fears (NOP) | 99% | 33.4<br><sub>36,39,32,29,30</sub> | 18.0<br><sub>16,24,15,14,8</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>3,5,5,4,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 5.6<br><sub>5,6,4,6,3</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>0,2,0,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.4 | 0.5 | 3.0 | 27.8 |
| Jalen Green (NOP) | 99% | 30.9<br><sub>34,35,19,27,28</sub> | 17.8<br><sub>16,19,11,14,19</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>4,0,1,1,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>5,1,0,1,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>2,2,1,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.3 | 2.4 | 24.7 |
| Saddiq Bey (NOP) | 100% | 29.3<br><sub>26,31,25,23,-</sub> | 16.0<br><sub>13,16,17,16,-</sub> |  | 4.6<br><sub>4,6,8,3,-</sub> |  | 2.2<br><sub>1,2,2,2,-</sub> |  | 2.1<br><sub>3,2,2,2,-</sub> |  | 1.1 | 0.2 | 1.1 | 22.8 |
| Bryce McGowens (NOP) | 91% | 26.0<br><sub>14,23,18,7,27</sub> | 9.5<br><sub>2,9,0,0,2</sub> |  | 2.9<br><sub>3,1,2,0,3</sub> |  | 1.7<br><sub>1,1,0,0,1</sub> |  | 1.0<br><sub>0,0,0,0,0</sub> |  | 1.2 | 0.3 | 1.0 | 14.0 |
| Derik Queen (NOP) | 99% | 25.5<br><sub>16,25,15,20,21</sub> | 12.3<br><sub>2,7,8,6,15</sub> |  | 7.8<br><sub>4,6,5,9,10</sub> |  | 3.0<br><sub>3,3,2,5,6</sub> |  | 0.4<br><sub>0,1,0,0,0</sub> |  | 1.2 | 1.1 | 2.5 | 23.2 |
| Bennedict Mathurin (NOP) | 88% | 23.6<br><sub>-,-,-,10,25</sub> | 11.2<br><sub>-,-,-,6,20</sub> |  | 3.5<br><sub>-,-,-,1,3</sub> |  | 1.8<br><sub>-,-,-,1,1</sub> |  | 0.9<br><sub>-,-,-,1,2</sub> |  | 0.6 | 0.2 | 1.5 | 16.6 |
| Trendon Watford (NOP) | 98% | 22.5<br><sub>20,22,7,16,20</sub> | 7.2<br><sub>12,5,0,3,2</sub> |  | 4.1<br><sub>3,6,0,2,5</sub> |  | 1.9<br><sub>0,3,0,1,1</sub> |  | 0.4<br><sub>2,0,0,1,0</sub> |  | 0.6 | 0.5 | 1.2 | 13.1 |
| Yves Missi (NOP) | 99% | 19.6<br><sub>23,19,17,6,7</sub> | 6.2<br><sub>7,2,6,2,2</sub> |  | 6.3<br><sub>6,6,6,2,3</sub> |  | 1.1<br><sub>0,4,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.9 | 13.7 |
| DeAndre Jordan (NOP) | 64% | 17.7<br><sub>-,1,17,15,19</sub> | 4.7<br><sub>-,0,2,0,7</sub> |  | 6.5<br><sub>-,0,7,6,5</sub> |  | 1.0<br><sub>-,0,0,0,3</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.5 | 0.5 | 0.8 | 12.1 |
| Karlo Matkovic (NOP) | 67% | 15.7<br><sub>-,-,-,3,7</sub> | 5.4<br><sub>-,-,-,2,2</sub> |  | 3.4<br><sub>-,-,-,1,1</sub> |  | 0.7<br><sub>-,-,-,0,1</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.6 | 0.7 | 9.5 |
| Jaron Pierre Jr. (NOP) | 54% | 15.3<br><sub>-,-,-,-,-</sub> | 6.1<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.9 | 9.5 |
| Terance Mann (NOP) | 58% | 13.6<br><sub>-,-,-,8,7</sub> | 3.0<br><sub>-,-,-,6,2</sub> |  | 1.5<br><sub>-,-,-,1,0</sub> |  | 1.1<br><sub>-,-,-,1,0</sub> |  | 0.3<br><sub>-,-,-,2,0</sub> |  | 0.4 | 0.1 | 0.6 | 5.7 |

</details>

<details><summary>if Herbert Jones plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves (LAL) | 99% | 36.5<br><sub>37,27,34,36,35</sub> | 25.1<br><sub>16,18,25,40,19</sub> | 23.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>2,3,7,3,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.7<br><sub>6,4,6,9,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>0,1,1,4,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.5 | 3.0 | 35.3 |
| Luka Doncic (LAL) | 99% | 36.2<br><sub>36,24,-,-,35</sub> | 36.4<br><sub>39,24,-,-,40</sub> | 33.5 · –<br><sub>o 50% · u 50%</sub> | 6.6<br><sub>6,2,-,-,3</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 7.9<br><sub>7,8,-,-,10</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>5,4,-,-,6</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.8 | 0.6 | 4.4 | 50.8 |
| Quentin Grimes (LAL) | 99% | 31.1<br><sub>20,22,32,36,30</sub> | 13.5<br><sub>3,4,18,23,21</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>3,4,2,3,6</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>0,2,5,5,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>0,0,3,3,7</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.4 | 1.6 | 20.2 |
| Jake LaRavia (LAL) | 99% | 25.5<br><sub>33,18,28,24,18</sub> | 7.0<br><sub>9,4,5,8,15</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>5,3,5,4,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>1,0,1,3,1</sub> |  | 0.8<br><sub>1,1,1,1,2</sub> |  | 1.2 | 0.6 | 0.9 | 13.1 |
| Matisse Thybulle (LAL) | 99% | 23.9<br><sub>23,16,27,29,24</sub> | 5.6<br><sub>3,0,13,4,0</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>1,4,2,1,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>3,0,0,2,2</sub> |  | 0.9<br><sub>1,0,3,1,0</sub> |  | 2.3 | 0.8 | 0.8 | 9.4 |
| Ziaire Williams (LAL) | 99% | 19.5<br><sub>23,18,19,18,16</sub> | 6.8<br><sub>5,16,4,10,2</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>3,1,2,4,1</sub> |  | 1.0<br><sub>1,0,0,2,0</sub> |  | 0.9<br><sub>1,2,0,2,0</sub> |  | 0.8 | 0.3 | 0.7 | 10.5 |
| Sandro Mamukelashvili (LAL) | 99% | 17.6<br><sub>11,16,13,16,20</sub> | 6.7<br><sub>5,7,7,6,8</sub> |  | 4.1<br><sub>2,6,1,4,5</sub> |  | 1.2<br><sub>0,0,0,3,2</sub> |  | 0.7<br><sub>1,2,1,0,0</sub> |  | 0.6 | 0.5 | 0.6 | 12.0 |
| Collin Sexton (LAL) | 99% | 15.8<br><sub>12,13,20,20,8</sub> | 9.0<br><sub>10,10,14,11,6</sub> |  | 1.7<br><sub>1,0,4,1,0</sub> |  | 1.9<br><sub>1,1,5,1,3</sub> |  | 0.9<br><sub>2,2,2,1,0</sub> |  | 0.7 | 0.2 | 1.2 | 12.5 |
| Carson Cooper (LAL) | 52% | 13.8<br><sub>-,-,-,14,15</sub> | 3.2<br><sub>-,-,-,0,4</sub> |  | 3.8<br><sub>-,-,-,5,1</sub> |  | 1.1<br><sub>-,-,-,0,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.5 | 0.7 | 8.1 |
| Jarred Vanderbilt (LAL) | 52% | 11.1<br><sub>11,11,14,-,-</sub> | 2.2<br><sub>2,0,2,-,-</sub> |  | 3.6<br><sub>4,6,6,-,-</sub> |  | 0.8<br><sub>1,2,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.7 | 0.2 | 0.5 | 6.6 |
| Adou Thiero (LAL) | 91% | 9.6<br><sub>-,16,9,12,2</sub> | 2.6<br><sub>-,3,0,3,0</sub> |  | 2.1<br><sub>-,6,1,3,0</sub> |  | 0.5<br><sub>-,1,0,0,0</sub> |  | 0.1<br><sub>-,0,0,1,0</sub> |  | 0.4 | 0.5 | 0.5 | 5.2 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| AK Okereke (LAL) | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Kevon Looney (LAL) | 25% | 8.2<br><sub>-,7,-,-,-</sub> | 1.9<br><sub>-,2,-,-,-</sub> |  | 3.5<br><sub>-,3,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.3 | 0.2 | 5.9 |
| Cameron Carr (LAL) | 58% | 7.7<br><sub>-,12,5,-,-</sub> | 3.5<br><sub>-,11,2,-,-</sub> |  | 1.1<br><sub>-,2,1,-,-</sub> |  | 0.5<br><sub>-,1,1,-,-</sub> |  | 0.4<br><sub>-,3,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.1 |
| Jaden Hardy (LAL) | 52% | 6.5<br><sub>-,6,6,-,2</sub> | 3.6<br><sub>-,6,0,-,3</sub> |  | 0.7<br><sub>-,0,0,-,1</sub> |  | 0.6<br><sub>-,2,1,-,0</sub> |  | 0.4<br><sub>-,2,0,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 5.0 |
| Bronny James (LAL) | 52% | 6.0<br><sub>-,9,6,-,2</sub> | 1.9<br><sub>-,0,7,-,0</sub> |  | 0.4<br><sub>-,0,1,-,0</sub> |  | 0.2<br><sub>-,0,0,-,0</sub> |  | 0.1<br><sub>-,0,1,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 2.6 |
| Chris Manon (LAL) | 33% | 5.7<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.2 |
| Jeremiah Fears (NOP) | 99% | 33.4<br><sub>36,39,32,29,30</sub> | 18.4<br><sub>16,24,15,14,8</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>3,5,5,4,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 5.7<br><sub>5,6,4,6,3</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>0,2,0,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.4 | 0.4 | 3.1 | 28.4 |
| Jalen Green (NOP) | 99% | 30.6<br><sub>34,35,19,27,28</sub> | 18.4<br><sub>16,19,11,14,19</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>4,0,1,1,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>5,1,0,1,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>2,2,1,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.3 | 2.5 | 25.3 |
| Bryce McGowens (NOP) | 91% | 26.7<br><sub>14,23,18,7,27</sub> | 10.0<br><sub>2,9,0,0,2</sub> |  | 3.0<br><sub>3,1,2,0,3</sub> |  | 1.7<br><sub>1,1,0,0,1</sub> |  | 1.0<br><sub>0,0,0,0,0</sub> |  | 1.2 | 0.3 | 1.1 | 14.6 |
| Derik Queen (NOP) | 99% | 26.6<br><sub>16,25,15,20,21</sub> | 14.0<br><sub>2,7,8,6,15</sub> |  | 8.3<br><sub>4,6,5,9,10</sub> |  | 3.2<br><sub>3,3,2,5,6</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 1.3 | 1.1 | 2.7 | 25.5 |
| Bennedict Mathurin (NOP) | 88% | 24.9<br><sub>-,-,-,10,25</sub> | 12.4<br><sub>-,-,-,6,20</sub> |  | 3.8<br><sub>-,-,-,1,3</sub> |  | 1.9<br><sub>-,-,-,1,1</sub> |  | 1.0<br><sub>-,-,-,1,2</sub> |  | 0.7 | 0.2 | 1.6 | 18.1 |
| Herbert Jones (NOP) | 100% | 24.7<br><sub>12,17,19,21,17</sub> | 7.2<br><sub>3,5,3,4,1</sub> |  | 2.7<br><sub>1,2,0,5,1</sub> |  | 1.9<br><sub>2,0,0,0,2</sub> |  | 0.9<br><sub>1,1,0,0,0</sub> |  | 1.5 | 0.4 | 1.3 | 11.8 |
| Trendon Watford (NOP) | 98% | 23.4<br><sub>20,22,7,16,20</sub> | 7.5<br><sub>12,5,0,3,2</sub> |  | 4.4<br><sub>3,6,0,2,5</sub> |  | 1.9<br><sub>0,3,0,1,1</sub> |  | 0.5<br><sub>2,0,0,1,0</sub> |  | 0.7 | 0.5 | 1.4 | 13.8 |
| Yves Missi (NOP) | 99% | 19.6<br><sub>23,19,17,6,7</sub> | 6.2<br><sub>7,2,6,2,2</sub> |  | 6.4<br><sub>6,6,6,2,3</sub> |  | 1.1<br><sub>0,4,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.0 | 0.9 | 13.7 |
| DeAndre Jordan (NOP) | 64% | 18.4<br><sub>-,1,17,15,19</sub> | 4.8<br><sub>-,0,2,0,7</sub> |  | 6.8<br><sub>-,0,7,6,5</sub> |  | 1.0<br><sub>-,0,0,0,3</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.5 | 0.5 | 0.8 | 12.6 |
| Karlo Matkovic (NOP) | 67% | 17.2<br><sub>-,-,-,3,7</sub> | 6.0<br><sub>-,-,-,2,2</sub> |  | 3.7<br><sub>-,-,-,1,1</sub> |  | 0.8<br><sub>-,-,-,0,1</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.6 | 0.7 | 10.5 |
| Jaron Pierre Jr. (NOP) | 54% | 16.0<br><sub>-,-,-,-,-</sub> | 6.8<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.9 | 10.4 |
| Terance Mann (NOP) | 58% | 13.5<br><sub>-,-,-,8,7</sub> | 3.1<br><sub>-,-,-,6,2</sub> |  | 1.5<br><sub>-,-,-,1,0</sub> |  | 1.2<br><sub>-,-,-,1,0</sub> |  | 0.3<br><sub>-,-,-,2,0</sub> |  | 0.4 | 0.1 | 0.6 | 5.8 |

</details>

<details><summary>if Walker Kessler plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic (LAL) | 99% | 34.4<br><sub>36,24,-,-,35</sub> | 34.5<br><sub>39,24,-,-,40</sub> | 33.5 · –<br><sub>o 50% · u 50%</sub> | 6.2<br><sub>6,2,-,-,3</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 8.0<br><sub>7,8,-,-,10</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>5,4,-,-,6</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.7 | 0.5 | 4.2 | 48.7 |
| Austin Reaves (LAL) | 99% | 34.3<br><sub>37,27,34,36,35</sub> | 23.7<br><sub>16,18,25,40,19</sub> | 23.5 · –<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>2,3,7,3,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.7<br><sub>6,4,6,9,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>0,1,1,4,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.4 | 3.0 | 33.5 |
| Walker Kessler (LAL) | 100% | 30.1<br><sub>34,25,28,34,33</sub> | 10.8<br><sub>17,5,7,5,13</sub> | 11.5 · – | 11.8<br><sub>20,4,15,11,14</sub> | 10.5 | 1.9<br><sub>3,0,1,3,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 3.0 | 1.4 | 24.5 |
| Quentin Grimes (LAL) | 99% | 27.9<br><sub>20,22,32,36,30</sub> | 12.0<br><sub>3,4,18,23,21</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 3.2<br><sub>3,4,2,3,6</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>0,2,5,5,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>0,0,3,3,7</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.3 | 1.7 | 18.0 |
| Jake LaRavia (LAL) | 99% | 23.2<br><sub>33,18,28,24,18</sub> | 6.7<br><sub>9,4,5,8,15</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>5,3,5,4,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>1,0,1,3,1</sub> |  | 0.7<br><sub>1,1,1,1,2</sub> |  | 1.1 | 0.6 | 0.9 | 12.3 |
| Matisse Thybulle (LAL) | 99% | 20.8<br><sub>23,16,27,29,24</sub> | 5.2<br><sub>3,0,13,4,0</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>1,4,2,1,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>3,0,0,2,2</sub> |  | 0.8<br><sub>1,0,3,1,0</sub> |  | 2.0 | 0.7 | 0.7 | 8.5 |
| Ziaire Williams (LAL) | 99% | 17.0<br><sub>23,18,19,18,16</sub> | 6.5<br><sub>5,16,4,10,2</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>3,1,2,4,1</sub> |  | 0.8<br><sub>1,0,0,2,0</sub> |  | 0.8<br><sub>1,2,0,2,0</sub> |  | 0.7 | 0.2 | 0.6 | 9.7 |
| Sandro Mamukelashvili (LAL) | 99% | 15.9<br><sub>11,16,13,16,20</sub> | 6.6<br><sub>5,7,7,6,8</sub> |  | 3.6<br><sub>2,6,1,4,5</sub> |  | 1.1<br><sub>0,0,0,3,2</sub> |  | 0.7<br><sub>1,2,1,0,0</sub> |  | 0.5 | 0.4 | 0.6 | 11.3 |
| Collin Sexton (LAL) | 99% | 13.7<br><sub>12,13,20,20,8</sub> | 8.2<br><sub>10,10,14,11,6</sub> |  | 1.5<br><sub>1,0,4,1,0</sub> |  | 1.8<br><sub>1,1,5,1,3</sub> |  | 0.8<br><sub>2,2,2,1,0</sub> |  | 0.6 | 0.1 | 1.1 | 11.5 |
| Carson Cooper (LAL) | 52% | 11.3<br><sub>-,-,-,14,15</sub> | 2.8<br><sub>-,-,-,0,4</sub> |  | 3.3<br><sub>-,-,-,5,1</sub> |  | 0.9<br><sub>-,-,-,0,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.4 | 0.6 | 7.1 |
| AK Okereke (LAL) | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Jarred Vanderbilt (LAL) | 52% | 7.7<br><sub>11,11,14,-,-</sub> | 1.6<br><sub>2,0,2,-,-</sub> |  | 2.6<br><sub>4,6,6,-,-</sub> |  | 0.6<br><sub>1,2,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.1 | 0.3 | 4.8 |
| Adou Thiero (LAL) | 91% | 7.3<br><sub>-,16,9,12,2</sub> | 2.3<br><sub>-,3,0,3,0</sub> |  | 1.7<br><sub>-,6,1,3,0</sub> |  | 0.4<br><sub>-,1,0,0,0</sub> |  | 0.1<br><sub>-,0,0,1,0</sub> |  | 0.3 | 0.4 | 0.4 | 4.3 |
| Kevon Looney (LAL) | 25% | 6.7<br><sub>-,7,-,-,-</sub> | 1.7<br><sub>-,2,-,-,-</sub> |  | 2.9<br><sub>-,3,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 5.0 |
| Cameron Carr (LAL) | 58% | 6.0<br><sub>-,12,5,-,-</sub> | 3.1<br><sub>-,11,2,-,-</sub> |  | 0.8<br><sub>-,2,1,-,-</sub> |  | 0.4<br><sub>-,1,1,-,-</sub> |  | 0.3<br><sub>-,3,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.3 |
| Jaden Hardy (LAL) | 52% | 6.0<br><sub>-,6,6,-,2</sub> | 3.9<br><sub>-,6,0,-,3</sub> |  | 0.7<br><sub>-,0,0,-,1</sub> |  | 0.7<br><sub>-,2,1,-,0</sub> |  | 0.5<br><sub>-,2,0,-,1</sub> |  | 0.2 | 0.1 | 0.5 | 5.2 |
| Bronny James (LAL) | 52% | 5.4<br><sub>-,9,6,-,2</sub> | 2.0<br><sub>-,0,7,-,0</sub> |  | 0.4<br><sub>-,0,1,-,0</sub> |  | 0.2<br><sub>-,0,0,-,0</sub> |  | 0.1<br><sub>-,0,1,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 2.6 |
| Chris Manon (LAL) | 33% | 5.3<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.1 |
| Jeremiah Fears (NOP) | 99% | 34.3<br><sub>36,39,32,29,30</sub> | 19.4<br><sub>16,24,15,14,8</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>3,5,5,4,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 5.9<br><sub>5,6,4,6,3</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>0,2,0,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.4 | 0.5 | 3.4 | 29.8 |
| Jalen Green (NOP) | 99% | 31.8<br><sub>34,35,19,27,28</sub> | 19.5<br><sub>16,19,11,14,19</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>4,0,1,1,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>5,1,0,1,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>2,2,1,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.3 | 2.8 | 26.9 |
| Bryce McGowens (NOP) | 91% | 29.2<br><sub>14,23,18,7,27</sub> | 11.5<br><sub>2,9,0,0,2</sub> |  | 3.3<br><sub>3,1,2,0,3</sub> |  | 1.9<br><sub>1,1,0,0,1</sub> |  | 1.2<br><sub>0,0,0,0,0</sub> |  | 1.4 | 0.3 | 1.3 | 16.6 |
| Derik Queen (NOP) | 99% | 27.8<br><sub>16,25,15,20,21</sub> | 14.9<br><sub>2,7,8,6,15</sub> |  | 8.7<br><sub>4,6,5,9,10</sub> |  | 3.3<br><sub>3,3,2,5,6</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 1.4 | 1.2 | 2.8 | 26.9 |
| Bennedict Mathurin (NOP) | 88% | 26.9<br><sub>-,-,-,10,25</sub> | 13.9<br><sub>-,-,-,6,20</sub> |  | 4.1<br><sub>-,-,-,1,3</sub> |  | 2.0<br><sub>-,-,-,1,1</sub> |  | 1.1<br><sub>-,-,-,1,2</sub> |  | 0.7 | 0.2 | 1.8 | 20.0 |
| Trendon Watford (NOP) | 98% | 26.7<br><sub>20,22,7,16,20</sub> | 8.9<br><sub>12,5,0,3,2</sub> |  | 5.1<br><sub>3,6,0,2,5</sub> |  | 2.2<br><sub>0,3,0,1,1</sub> |  | 0.6<br><sub>2,0,0,1,0</sub> |  | 0.8 | 0.5 | 1.6 | 16.2 |
| Yves Missi (NOP) | 99% | 22.6<br><sub>23,19,17,6,7</sub> | 7.4<br><sub>7,2,6,2,2</sub> |  | 7.4<br><sub>6,6,6,2,3</sub> |  | 1.3<br><sub>0,4,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.1 | 16.1 |
| DeAndre Jordan (NOP) | 64% | 21.7<br><sub>-,1,17,15,19</sub> | 5.5<br><sub>-,0,2,0,7</sub> |  | 8.0<br><sub>-,0,7,6,5</sub> |  | 1.2<br><sub>-,0,0,0,3</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.6 | 0.6 | 1.1 | 14.7 |
| Karlo Matkovic (NOP) | 67% | 19.9<br><sub>-,-,-,3,7</sub> | 6.8<br><sub>-,-,-,2,2</sub> |  | 4.3<br><sub>-,-,-,1,1</sub> |  | 0.9<br><sub>-,-,-,0,1</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.7 | 0.8 | 12.0 |
| Jaron Pierre Jr. (NOP) | 54% | 18.8<br><sub>-,-,-,-,-</sub> | 8.2<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.2 | 1.1 | 12.3 |
| Terance Mann (NOP) | 58% | 15.8<br><sub>-,-,-,8,7</sub> | 3.6<br><sub>-,-,-,6,2</sub> |  | 1.9<br><sub>-,-,-,1,0</sub> |  | 1.3<br><sub>-,-,-,1,0</sub> |  | 0.3<br><sub>-,-,-,2,0</sub> |  | 0.5 | 0.2 | 0.7 | 6.8 |

</details>


### MIA @ OKC
Out: Chet Holmgren (OKC), Ajay Mitchell (OKC), Cason Wallace (OKC), Jalen Williams (OKC)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 113.8–117.6 | MIA 39% | 2.59 / 1.63 | OKC -4.5 | 231.5 | OKC -2.5 covers 55%; o226.5 60% |
| Expected (weighted by chance each plays) | 113.6–117.7 | MIA 38% | 2.63 / 1.61 | OKC -4.5 | 231.5 | OKC -2.5 covers 56%; o226.5 60% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tim Hardaway Jr. (MIA) | Questionable | 55% | 13.1 | 6.1 | 1.4 | 0.7 | 0.9 | 0.3 | 0.1 | 0.4 | 8.1 | small |

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bam Adebayo | 99% | 35.5<br><sub>36,28,22,36,36</sub> | 19.2<br><sub>24,4,10,26,17</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 9.4<br><sub>8,6,7,10,6</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>0,7,2,6,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>0,0,0,1,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.6 | 2.1 | 32.2 |
| Davion Mitchell | 91% | 35.0<br><sub>33,32,20,37,37</sub> | 13.3<br><sub>14,12,4,11,11</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 2.8<br><sub>3,2,3,2,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 8.1<br><sub>9,9,2,6,9</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>1,1,1,1,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.2 | 2.3 | 24.2 |
| Giannis Antetokounmpo | 97% | 34.2<br><sub>29,25,28,35,34</sub> | 25.8<br><sub>24,28,21,27,12</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 12.3<br><sub>9,9,7,10,9</sub> | 12.5<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>4,3,1,5,4</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 0.8<br><sub>1,2,2,3,0</sub> | 0.5<br><sub>o 52% · u 48%</sub> | 1.0 | 1.1 | 3.3 | 43.5 |
| Klay Thompson | 99% | 25.2<br><sub>30,23,19,22,26</sub> | 12.7<br><sub>18,14,2,16,13</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>1,3,2,1,1</sub> |  | 1.7<br><sub>2,1,2,0,1</sub> |  | 2.5<br><sub>4,3,0,3,4</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 0.5 | 0.6 | 1.0 | 16.4 |
| Pelle Larsson | 98% | 24.9<br><sub>33,24,18,25,18</sub> | 10.1<br><sub>20,11,4,13,10</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>10,0,1,4,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.4<br><sub>2,4,0,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9<br><sub>2,2,0,1,1</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 0.7 | 0.2 | 1.5 | 15.4 |
| Andrew Wiggins | 88% | 17.4<br><sub>18,14,27,24,6</sub> | 7.0<br><sub>5,7,9,8,0</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>1,1,3,2,0</sub> |  | 1.1<br><sub>3,1,0,0,1</sub> |  | 0.9<br><sub>1,1,1,2,0</sub> |  | 0.5 | 0.4 | 0.8 | 10.4 |
| Nikola Jovic | 96% | 16.7<br><sub>22,17,18,12,22</sub> | 6.3<br><sub>10,4,5,2,6</sub> |  | 2.8<br><sub>2,2,0,2,4</sub> |  | 2.1<br><sub>4,0,2,3,4</sub> |  | 0.8<br><sub>2,1,1,0,1</sub> |  | 0.4 | 0.3 | 0.9 | 11.2 |
| Ryan Conwell | 99% | 15.3<br><sub>15,13,18,26,4</sub> | 5.9<br><sub>3,8,3,9,0</sub> |  | 1.2<br><sub>1,1,2,1,0</sub> |  | 1.1<br><sub>4,0,4,2,0</sub> |  | 0.9<br><sub>1,2,1,2,0</sub> |  | 0.5 | 0.1 | 0.7 | 8.2 |
| Myron Gardner | 67% | 14.1<br><sub>5,16,8,-,26</sub> | 5.0<br><sub>2,5,6,-,17</sub> |  | 3.2<br><sub>2,2,1,-,7</sub> |  | 0.9<br><sub>0,1,0,-,1</sub> |  | 0.7<br><sub>0,1,2,-,5</sub> |  | 0.5 | 0.3 | 0.7 | 9.2 |
| Bobby Portis | 99% | 12.8<br><sub>19,16,20,12,4</sub> | 5.9<br><sub>8,2,8,11,0</sub> |  | 3.4<br><sub>4,4,2,4,0</sub> |  | 0.7<br><sub>1,1,2,1,1</sub> |  | 0.8<br><sub>2,0,2,3,0</sub> |  | 0.3 | 0.2 | 0.5 | 10.1 |
| Dru Smith | 76% | 11.8<br><sub>-,7,24,10,9</sub> | 3.3<br><sub>-,0,7,0,5</sub> |  | 1.5<br><sub>-,0,4,2,1</sub> |  | 1.8<br><sub>-,2,4,6,0</sub> |  | 0.2<br><sub>-,0,1,0,1</sub> |  | 0.8 | 0.2 | 0.7 | 6.7 |
| Simone Fontecchio | 48% | 7.5<br><sub>-,7,4,-,-</sub> | 3.5<br><sub>-,0,0,-,-</sub> |  | 1.3<br><sub>-,2,1,-,-</sub> |  | 0.5<br><sub>-,0,0,-,-</sub> |  | 0.4<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.3 |
| Keshad Johnson | 52% | 6.1<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.5 |
| Nick Richards | 48% | 5.9<br><sub>-,7,4,-,-</sub> | 2.8<br><sub>-,2,0,-,-</sub> |  | 2.0<br><sub>-,2,1,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.1 | 0.2 | 0.5 | 5.1 |

</details>

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 35.2<br><sub>36,35,38,-,35</sub> | 34.9<br><sub>31,20,38,-,40</sub> | 31.5 · –<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>2,4,4,-,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 6.8<br><sub>4,4,7,-,9</sub> | 5.5<br><sub>o 59% · u 41%</sub> | 2.1<br><sub>1,3,2,-,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.4 | 1.0 | 2.6 | 45.9 |
| Jared McCain | 99% | 31.4<br><sub>31,34,34,31,32</sub> | 19.4<br><sub>15,22,31,29,16</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>4,5,5,5,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.2<br><sub>2,3,1,5,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 3.0<br><sub>2,4,5,5,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.8 | 0.2 | 1.5 | 24.8 |
| Isaiah Hartenstein | 72% | 29.2<br><sub>34,32,32,-,32</sub> | 10.1<br><sub>19,13,8,-,16</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 11.3<br><sub>12,11,9,-,8</sub> | 11.5<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>2,6,2,-,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 0.4<br><sub>2,1,2,-,2</sub> | 0.5<br><sub>o 35% · u 65%</sub> | 1.0 | 0.8 | 1.7 | 25.2 |
| Aday Mara | 91% | 27.3<br><sub>30,31,25,29,30</sub> | 13.1<br><sub>16,25,13,13,13</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 8.9<br><sub>7,7,10,6,11</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>6,7,0,2,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.1<br><sub>0,0,0,1,0</sub> |  | 0.6 | 1.8 | 1.6 | 24.5 |
| Kenrich Williams | 99% | 25.5<br><sub>26,32,28,24,23</sub> | 9.9<br><sub>14,10,2,10,5</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>2,8,6,3,1</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>0,5,3,2,0</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.4<br><sub>2,2,0,1,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.8 | 0.2 | 0.7 | 16.4 |
| Bennett Stirtz | 99% | 24.5<br><sub>25,24,18,36,24</sub> | 10.9<br><sub>5,10,2,19,13</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>2,5,1,5,4</sub> |  | 2.4<br><sub>3,3,2,8,1</sub> |  | 1.8<br><sub>1,2,0,3,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.7 | 0.2 | 0.7 | 16.0 |
| Alex Caruso | 58% | 24.3<br><sub>-,-,30,-,29</sub> | 10.7<br><sub>-,-,7,-,11</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>-,-,2,-,5</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>-,-,5,-,6</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>-,-,0,-,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.3 | 0.5 | 1.2 | 17.5 |
| Micah Peavy | 76% | 15.2<br><sub>-,4,16,31,-</sub> | 3.8<br><sub>-,0,7,8,-</sub> |  | 3.1<br><sub>-,1,2,7,-</sub> |  | 0.7<br><sub>-,0,1,2,-</sub> |  | 0.3<br><sub>-,0,2,0,-</sub> |  | 0.5 | 0.2 | 0.5 | 7.6 |
| Nikola Topic | 96% | 15.1<br><sub>17,13,12,22,17</sub> | 6.0<br><sub>5,2,6,20,2</sub> |  | 1.9<br><sub>2,4,2,3,1</sub> |  | 2.6<br><sub>3,2,4,1,2</sub> |  | 0.5<br><sub>1,0,0,5,0</sub> |  | 0.6 | 0.1 | 1.3 | 10.4 |
| Nique Clifford | 96% | 14.5<br><sub>20,23,7,18,13</sub> | 4.5<br><sub>12,6,0,2,0</sub> |  | 2.3<br><sub>1,2,1,4,1</sub> |  | 0.9<br><sub>2,1,1,0,1</sub> |  | 0.3<br><sub>2,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.6 | 7.7 |
| Jaylin Williams | 52% | 13.8<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.5 | 9.1 |
| Josh Dix | 72% | 11.8<br><sub>16,11,-,26,4</sub> | 2.7<br><sub>0,0,-,8,0</sub> |  | 1.5<br><sub>5,0,-,6,0</sub> |  | 0.8<br><sub>2,1,-,1,0</sub> |  | 0.2<br><sub>0,0,-,2,0</sub> |  | 0.3 | 0.1 | 0.3 | 5.0 |
| Brooks Barnhizer | 66% | 7.2<br><sub>4,-,-,23,1</sub> | 2.4<br><sub>0,-,-,10,0</sub> |  | 1.7<br><sub>1,-,-,1,0</sub> |  | 0.5<br><sub>0,-,-,1,0</sub> |  | 0.1<br><sub>0,-,-,1,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.6 |

</details>


### NYK @ PHX
Out: Dillon Brooks (PHX), Mark Williams (PHX), Mohamed Diawara (NYK), Miles McBride (NYK)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ryan Dunn REB under 4.5 | NYK @ PHX | draftkings | 2.13 | 2.10 | 1.72 | 58.1% | 43.9% | 47.5% | +1.2% | +23.8% | 0.3% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.8–108.2 | NYK 63% | 1.59 / 2.69 | PHX +4.5 | 220.5 | PHX +2.5 covers 43%; o213.5 65% |
| Expected (weighted by chance each plays) | 112.7–108.1 | NYK 63% | 1.59 / 2.69 | PHX +4.5 | 220.5 | PHX +2.5 covers 43%; o213.5 65% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Nickel (NYK) | Day-To-Day | 70% | 5.5 | 2.2 | 0.2 | 0.4 | 0.2 | 0.1 | 0.1 | 0.3 | 2.8 | small |

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 99% | 35.1<br><sub>-,38,38,36,39</sub> | 26.9<br><sub>-,29,32,27,23</sub> | 25.5 · –<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>-,2,7,3,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 6.2<br><sub>-,7,5,7,6</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 2.4<br><sub>-,2,1,1,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.8 | 0.2 | 2.6 | 36.0 |
| Mikal Bridges | 99% | 32.7<br><sub>36,40,38,36,33</sub> | 14.0<br><sub>14,27,0,27,14</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>6,1,6,0,1</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.1<br><sub>5,4,5,2,0</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.9<br><sub>2,7,0,3,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.5 | 1.3 | 20.4 |
| Karl-Anthony Towns | 99% | 32.3<br><sub>36,38,35,35,37</sub> | 19.6<br><sub>22,22,15,24,20</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 12.3<br><sub>19,15,11,13,13</sub> | 12.5<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>6,3,2,4,8</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>2,0,1,2,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.7 | 2.7 | 36.0 |
| OG Anunoby | 99% | 31.9<br><sub>34,31,36,26,40</sub> | 15.6<br><sub>15,12,8,14,25</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>5,4,6,2,8</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>3,3,3,1,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>3,2,0,2,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.8 | 1.5 | 22.4 |
| Josh Hart | 99% | 31.6<br><sub>35,41,33,35,35</sub> | 9.7<br><sub>9,11,17,3,15</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>8,7,10,11,7</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 4.7<br><sub>4,9,3,6,6</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.3<br><sub>2,1,3,1,3</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.2 | 0.2 | 1.5 | 21.2 |
| Landry Shamet | 88% | 25.9<br><sub>-,-,-,23,24</sub> | 9.7<br><sub>-,-,-,6,5</sub> |  | 2.3<br><sub>-,-,-,3,2</sub> |  | 1.5<br><sub>-,-,-,2,0</sub> |  | 1.7<br><sub>-,-,-,2,0</sub> |  | 0.7 | 0.1 | 0.8 | 13.4 |
| Jose Alvarado | 91% | 15.1<br><sub>29,16,24,16,13</sub> | 5.7<br><sub>10,6,9,7,2</sub> |  | 1.7<br><sub>3,1,3,2,2</sub> |  | 2.1<br><sub>5,0,1,4,5</sub> |  | 0.8<br><sub>2,2,1,1,0</sub> |  | 0.6 | 0.1 | 0.8 | 9.4 |
| Jordan Clarkson | 88% | 12.0<br><sub>-,-,15,14,10</sub> | 5.8<br><sub>-,-,4,3,5</sub> |  | 1.6<br><sub>-,-,2,2,2</sub> |  | 0.8<br><sub>-,-,0,2,0</sub> |  | 0.4<br><sub>-,-,0,1,1</sub> |  | 0.3 | 0.1 | 0.7 | 8.2 |
| James Wiseman | 91% | 10.3<br><sub>12,8,10,13,8</sub> | 3.7<br><sub>2,5,2,2,6</sub> |  | 3.2<br><sub>2,2,2,5,2</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.4 | 0.6 | 7.4 |
| Andre Drummond | 38% | 8.2<br><sub>-,2,-,-,-</sub> | 2.5<br><sub>-,0,-,-,-</sub> |  | 3.4<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 6.4 |
| Tyler Kolek | 67% | 8.2<br><sub>20,10,2,1,-</sub> | 3.0<br><sub>13,0,0,0,-</sub> |  | 1.1<br><sub>1,2,1,0,-</sub> |  | 2.0<br><sub>2,2,1,0,-</sub> |  | 0.2<br><sub>3,0,0,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.0 |
| Pacome Dadiet | 88% | 7.9<br><sub>14,17,10,6,3</sub> | 3.0<br><sub>12,2,4,2,0</sub> |  | 1.0<br><sub>0,1,1,1,0</sub> |  | 0.5<br><sub>1,1,0,0,0</sub> |  | 0.2<br><sub>3,0,0,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.5 |
| Dalton Knecht | 52% | 6.8<br><sub>17,-,-,1,-</sub> | 2.7<br><sub>3,-,-,0,-</sub> |  | 1.0<br><sub>3,-,-,0,-</sub> |  | 0.4<br><sub>0,-,-,0,-</sub> |  | 0.3<br><sub>1,-,-,0,-</sub> |  | 0.1 | 0.1 | 0.2 | 4.1 |
| Jaden Akins | 38% | 5.5<br><sub>6,-,-,-,-</sub> | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 0.7 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 35.5<br><sub>37,28,38,39,38</sub> | 26.4<br><sub>40,26,31,32,36</sub> | 27.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>4,2,5,1,1</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 5.2<br><sub>7,1,4,4,6</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>3,2,4,5,5</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.8 | 0.2 | 3.0 | 34.9 |
| Miles Bridges | 99% | 32.8<br><sub>38,27,38,35,40</sub> | 17.1<br><sub>23,8,16,21,33</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 6.2<br><sub>4,4,5,8,6</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>1,0,4,2,6</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>3,0,2,1,6</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.7 | 0.5 | 1.3 | 26.0 |
| Dejounte Murray | 99% | 25.6<br><sub>31,17,22,30,21</sub> | 12.3<br><sub>18,3,9,23,9</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>5,2,0,2,1</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>5,3,1,6,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>0,1,1,3,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.0 | 0.2 | 2.3 | 19.9 |
| Collin Gillespie | 99% | 25.4<br><sub>-,-,27,17,27</sub> | 11.2<br><sub>-,-,14,11,19</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>-,-,3,0,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 3.6<br><sub>-,-,5,2,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>-,-,4,2,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.2 | 1.3 | 18.1 |
| Jordan Goodwin | 99% | 23.0<br><sub>24,24,26,23,27</sub> | 8.2<br><sub>9,6,16,1,3</sub> |  | 4.4<br><sub>6,3,3,5,7</sub> |  | 2.2<br><sub>2,2,2,3,1</sub> |  | 1.3<br><sub>2,2,3,0,1</sub> |  | 1.1 | 0.2 | 0.8 | 14.8 |
| Khaman Maluach | 99% | 20.7<br><sub>23,17,18,29,19</sub> | 6.9<br><sub>2,4,10,2,2</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 6.4<br><sub>7,4,6,9,8</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 0.7<br><sub>1,0,0,2,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.0 | 1.0 | 14.0 |
| Ryan Dunn | 99% | 20.6<br><sub>18,21,23,29,20</sub> | 5.6<br><sub>4,6,7,14,3</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>1,5,5,7,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.2<br><sub>0,0,2,3,2</sub> |  | 0.6<br><sub>0,0,1,1,1</sub> |  | 0.8 | 0.4 | 0.6 | 11.2 |
| Oso Ighodaro | 99% | 20.1<br><sub>23,27,29,18,13</sub> | 5.2<br><sub>4,4,4,4,4</sub> |  | 4.2<br><sub>9,4,1,3,6</sub> |  | 1.9<br><sub>3,3,2,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.6 | 0.9 | 11.3 |
| Luke Kennard | 99% | 17.0<br><sub>18,13,15,15,21</sub> | 6.1<br><sub>12,0,2,2,9</sub> |  | 1.8<br><sub>2,1,2,1,1</sub> |  | 1.3<br><sub>2,1,0,2,1</sub> |  | 0.9<br><sub>2,0,0,0,3</sub> |  | 0.4 | 0.1 | 0.6 | 9.2 |
| Jamaree Bouyea | 63% | 8.6<br><sub>15,31,-,2,-</sub> | 3.2<br><sub>6,11,-,0,-</sub> |  | 1.0<br><sub>1,4,-,0,-</sub> |  | 1.2<br><sub>4,2,-,0,-</sub> |  | 0.1<br><sub>0,1,-,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.5 |
| Rasheer Fleming | 91% | 7.9<br><sub>13,22,4,5,6</sub> | 2.5<br><sub>1,7,0,0,0</sub> |  | 1.5<br><sub>5,5,1,1,2</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.3 | 0.2 | 0.3 | 4.3 |
| Drew Timme | 88% | 7.9<br><sub>-,-,-,-,9</sub> | 3.0<br><sub>-,-,-,-,5</sub> |  | 1.3<br><sub>-,-,-,-,2</sub> |  | 0.6<br><sub>-,-,-,-,1</sub> |  | 0.2<br><sub>-,-,-,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 4.9 |
| Pat Spencer | 47% | 6.3<br><sub>-,9,-,-,-</sub> | 2.3<br><sub>-,7,-,-,-</sub> |  | 0.8<br><sub>-,1,-,-,-</sub> |  | 1.1<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 4.2 |
| Duop Reath | 48% | 5.5<br><sub>-,4,-,-,-</sub> | 2.2<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.5 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-31/`._
