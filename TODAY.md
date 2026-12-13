# NBA model · Sun 13 Dec 2026 (US date)

Updated **Mon 14 Dec, 12:08 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-13/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| LAC @ SAS | player minutes | Carter Bryant projected 30 min; most in his last 10 games is 26 | minutes 30 vs 14 this season; teammates out: Fox, Johnson (~53 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant PA over 29.5 (30+) | HOU @ CHI | draftkings | 3.75 | 3.57 | 2.58 | 38.7% | 24.9% | 28.0% | +5.0% | +45.1% | 0.5% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum PA over 49.5 (50+) | BOS @ BKN | draftkings | 16.60 | 13.14 | 6.91 | 14.5% | 5.6% | 7.6% | +26.3% | +140.1% | 0.4% |
| Kevin Durant PA over 39.5 (40+) | HOU @ CHI | draftkings | 19.00 | 15.27 | 8.19 | 12.2% | 4.9% | 6.6% | +24.5% | +131.9% | 0.3% |
| Jayson Tatum PR over 54.5 (55+) | BOS @ BKN | draftkings | 21.00 | 17.15 | 9.44 | 10.6% | 4.5% | 5.8% | +22.3% | +122.4% | 0.3% |
| Jayson Tatum PR over 49.5 (50+) | BOS @ BKN | draftkings | 12.20 | 10.10 | 5.67 | 17.6% | 7.7% | 9.9% | +20.8% | +115.3% | 0.5% |
| Kevin Durant PTS over 34.5 (35+) | HOU @ CHI | draftkings | 18.60 | 15.43 | 8.69 | 11.5% | 5.0% | 6.5% | +20.5% | +114.1% | 0.3% |
| Kevin Durant PRA over 44.5 (45+) | HOU @ CHI | draftkings | 14.80 | 12.52 | 7.24 | 13.8% | 6.3% | 8.0% | +18.3% | +104.4% | 0.3% |
| Shai Gilgeous-Alexander AST over 9.5 (10+) | TOR @ OKC | draftkings | 13.80 | 11.71 | 6.83 | 14.6% | 6.8% | 8.5% | +17.8% | +102.2% | 0.4% |
| Kevin Durant PA over 34.5 (35+) | HOU @ CHI | draftkings | 8.40 | 7.30 | 4.42 | 22.6% | 11.1% | 13.7% | +15.1% | +90.0% | 0.5% |
| Kevin Durant PRA over 49.5 (50+) | HOU @ CHI | draftkings | 26.00 | 22.57 | 13.69 | 7.3% | 3.6% | 4.4% | +15.1% | +89.9% | 0.1% |
| Kevin Durant PTS over 29.5 (30+) | HOU @ CHI | draftkings | 7.80 | 7.01 | 4.51 | 22.2% | 12.0% | 14.3% | +11.3% | +73.1% | 0.4% |
| Pascal Siakam PA over 39.5 (40+) | DET @ IND | draftkings | 19.80 | 17.83 | 11.48 | 8.7% | 4.7% | 5.6% | +11.2% | +72.5% | 0.1% |
| Kevin Huerter PRA over 29.5 (30+) | DET @ IND | draftkings | 13.60 | 12.24 | 7.90 | 12.7% | 6.9% | 8.2% | +11.1% | +72.0% | 0.2% |
| Kevin Durant PRA over 39.5 (40+) | HOU @ CHI | draftkings | 6.94 | 6.27 | 4.08 | 24.5% | 13.5% | 15.9% | +10.7% | +70.2% | 0.4% |
| Pascal Siakam PTS over 34.5 (35+) | DET @ IND | draftkings | 18.00 | 16.29 | 10.59 | 9.4% | 5.2% | 6.1% | +10.6% | +70.0% | 0.2% |
| Kevin Huerter PA over 24.5 (25+) | DET @ IND | draftkings | 13.40 | 12.20 | 8.04 | 12.4% | 7.0% | 8.2% | +9.9% | +66.7% | 0.2% |
| Pascal Siakam PRA over 44.5 (45+) | DET @ IND | draftkings | 14.60 | 13.30 | 8.77 | 11.4% | 6.4% | 7.5% | +9.8% | +66.5% | 0.2% |
| Shai Gilgeous-Alexander AST over 7.5 (8+) | TOR @ OKC | draftkings | 4.85 | 4.44 | 2.96 | 33.8% | 19.3% | 22.5% | +9.2% | +63.8% | 0.6% |
| Kevin Huerter PTS over 19.5 (20+) | DET @ IND | draftkings | 12.20 | 11.19 | 7.49 | 13.4% | 7.7% | 8.9% | +9.0% | +62.9% | 0.2% |
| Mikel Brown Jr. AST over 7.5 (8+) | BOS @ BKN | draftkings | 15.00 | 13.83 | 9.36 | 10.7% | 6.2% | 7.2% | +8.4% | +60.3% | 0.1% |
| Amen Thompson STL over 2.5 (3+) | HOU @ CHI | draftkings | 7.40 | 6.83 | 4.63 | 21.6% | 12.6% | 14.6% | +8.3% | +59.9% | 0.3% |
| Kevin Durant AST over 7.5 (8+) | HOU @ CHI | draftkings | 13.40 | 12.41 | 8.44 | 11.8% | 7.0% | 8.1% | +8.1% | +58.7% | 0.2% |
| Kevin Huerter PRA over 24.5 (25+) | DET @ IND | draftkings | 5.47 | 5.07 | 3.46 | 28.9% | 17.1% | 19.7% | +8.0% | +58.2% | 0.4% |
| RJ Barrett REB over 9.5 (10+) | TOR @ OKC | draftkings | 16.20 | 15.02 | 10.27 | 9.7% | 5.8% | 6.7% | +7.8% | +57.7% | 0.1% |
| Daniss Jenkins AST over 7.5 (8+) | DET @ IND | draftkings | 8.00 | 7.42 | 5.08 | 19.7% | 11.7% | 13.5% | +7.8% | +57.6% | 0.3% |
| Pascal Siakam PA over 34.5 (35+) | DET @ IND | draftkings | 9.30 | 8.67 | 5.98 | 16.7% | 10.1% | 11.5% | +7.4% | +55.5% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard AST over 7.5 (8+) | DET @ IND | draftkings | 3.46 | Tyrese Haliburton | 49.0% | 40.0% | +6.4% |
| Luke Kornet PTS under 7.5 | LAC @ SAS | draftkings | 1.96 | Victor Wembanyama | 57.5% | 79.1% | +6.1% |
| Luke Kornet PR under 14.5 | LAC @ SAS | draftkings | 1.93 | Victor Wembanyama | 60.4% | 79.0% | +5.9% |
| Luke Kornet PRA under 16.5 | LAC @ SAS | draftkings | 1.93 | Victor Wembanyama | 59.8% | 78.6% | +5.7% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| BOS @ BKN | Mon 14 Dec 07:00 | 113.3–101.6 | BOS 80% | 1.25 / 4.93 | BKN +11.5 | 214.5 | BKN +8.5 covers 41%; o212.5 55% |
| TOR @ OKC | Mon 14 Dec 07:30 | 109.9–114.0 | TOR 39% | 2.57 / 1.63 | OKC -4.5 | 223.5 | OKC -4.5 covers 49%; o223.5 50% |
| DET @ IND | Mon 14 Dec 09:00 | 111.8–109.9 | DET 56% | 1.80 / 2.25 | IND +2.5 | 221.5 | IND -1.5 covers 42%; o218.5 57% |
| HOU @ CHI | Mon 14 Dec 10:00 | 121.1–112.5 | HOU 73% | 1.37 / 3.67 | CHI +8.5 | 233.5 | CHI +10.5 covers 55%; o226.5 65% |
| LAC @ SAS | Mon 14 Dec 11:00 | 106.8–111.2 | LAC 37% | 2.67 / 1.60 | SAS -4.5 | 217.5 | SAS -6.5 covers 44%; o220.5 44% |
| NOP @ SAC | Mon 14 Dec 13:00 | 116.8–113.1 | NOP 60% | 1.67 / 2.50 | SAC +3.5 | 229.5 | SAC +3.5 covers 49%; o231.5 46% |

### BOS @ BKN
Out: Grant Nelson (BKN), Drake Powell (BKN), Ben Saraf (BKN), Nolan Traore (BKN), Moritz Wagner (BKN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 113.3–101.6 | BOS 80% | 1.25 / 4.93 | BKN +11.5 | 214.5 | BKN +8.5 covers 41%; o212.5 55% |
| Expected (weighted by chance each plays) | 113.9–101.7 | BOS 81% | 1.23 / 5.32 | BKN +12.5 | 215.5 | BKN +8.5 covers 40%; o212.5 56% |
| if Neemias Queta plays | 113.7–101.3 | BOS 81% | 1.23 / 5.28 | BKN +12.5 | 214.5 | BKN +8.5 covers 39%; o212.5 55% |
| if Paul George plays | 113.9–101.6 | BOS 81% | 1.24 / 5.24 | BKN +12.5 | 215.5 | BKN +8.5 covers 39%; o212.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Neemias Queta (BOS) | Questionable | 55% | 25.8 | 11.6 | 8.1 | 2.0 | 0.2 | 0.7 | 1.1 | 1.6 | 21.7 | full tables below |
| Paul George (BOS) | Questionable | 55% | 33.3 | 19.7 | 5.2 | 3.9 | 2.9 | 1.9 | 0.4 | 2.4 | 28.8 | full tables below |

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 36.9<br><sub>33,38,37,37,41</sub> | 31.4<br><sub>22,17,27,33,14</sub> | 25.5 · –<br><sub>o 53% · u 47%</sub> | 8.8<br><sub>7,11,6,10,18</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 6.8<br><sub>10,7,6,3,7</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 3.4<br><sub>2,0,4,7,0</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.3 | 0.6 | 3.6 | 47.0 |
| Derrick White | 96% | 33.0<br><sub>28,28,34,32,36</sub> | 16.4<br><sub>12,18,12,16,19</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>2,2,6,1,4</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 5.3<br><sub>8,4,8,5,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>2,4,2,2,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.8 | 1.5 | 25.6 |
| Payton Pritchard | 99% | 31.7<br><sub>27,26,33,33,27</sub> | 17.5<br><sub>17,16,23,20,7</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>1,3,1,2,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 5.0<br><sub>2,5,5,5,2</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>4,2,1,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.1 | 1.5 | 25.9 |
| Mitchell Robinson | 99% | 26.3<br><sub>20,18,22,21,26</sub> | 7.4<br><sub>5,2,4,7,6</sub> |  | 9.3<br><sub>8,5,5,15,6</sub> |  | 0.9<br><sub>0,1,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.2 | 1.2 | 1.1 | 17.6 |
| Baylor Scheierman | 99% | 25.4<br><sub>21,16,16,19,28</sub> | 8.7<br><sub>19,2,4,2,14</sub> |  | 5.1<br><sub>6,3,5,2,10</sub> |  | 2.1<br><sub>3,0,3,2,2</sub> |  | 1.4<br><sub>3,0,0,0,4</sub> |  | 1.0 | 0.1 | 0.9 | 16.0 |
| Sam Hauser | 99% | 23.4<br><sub>14,19,15,13,13</sub> | 8.9<br><sub>6,9,2,3,2</sub> |  | 3.5<br><sub>3,1,2,2,3</sub> |  | 1.3<br><sub>2,1,0,1,0</sub> |  | 1.7<br><sub>2,3,0,1,0</sub> |  | 0.6 | 0.3 | 0.4 | 13.6 |
| Jordan Walsh | 88% | 16.4<br><sub>17,18,19,13,9</sub> | 5.3<br><sub>17,2,17,2,3</sub> |  | 3.2<br><sub>3,5,5,0,0</sub> |  | 0.7<br><sub>0,0,0,0,1</sub> |  | 0.6<br><sub>2,0,3,0,1</sub> |  | 0.6 | 0.3 | 0.4 | 9.2 |
| Hugo Gonzalez | 76% | 16.3<br><sub>30,10,7,12,-</sub> | 5.1<br><sub>6,3,0,11,-</sub> |  | 3.3<br><sub>7,1,0,1,-</sub> |  | 0.9<br><sub>4,2,0,0,-</sub> |  | 0.5<br><sub>1,1,0,2,-</sub> |  | 0.7 | 0.4 | 0.7 | 9.3 |
| Luka Garza | 64% | 16.1<br><sub>7,6,4,-,-</sub> | 7.1<br><sub>2,0,2,-,-</sub> |  | 3.5<br><sub>1,0,0,-,-</sub> |  | 1.0<br><sub>0,0,0,-,-</sub> |  | 0.7<br><sub>0,0,0,-,-</sub> |  | 0.4 | 0.4 | 0.7 | 11.6 |
| Devin Carter | 52% | 13.2<br><sub>-,-,-,-,-</sub> | 5.3<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.2 | 0.9 | 9.3 |
| Mike Conley | 48% | 12.9<br><sub>11,5,-,-,-</sub> | 4.7<br><sub>5,3,-,-,-</sub> |  | 1.6<br><sub>0,1,-,-,-</sub> |  | 1.9<br><sub>5,1,-,-,-</sub> |  | 0.7<br><sub>1,1,-,-,-</sub> |  | 0.7 | 0.1 | 0.5 | 8.2 |
| Chris Cenac Jr. | 38% | 12.6<br><sub>-,-,-,-,-</sub> | 4.5<br><sub>-,-,-,-,-</sub> |  | 3.3<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.8 | 8.5 |
| Ron Harper Jr. | 52% | 11.9<br><sub>11,-,1,-,-</sub> | 4.6<br><sub>2,-,0,-,-</sub> |  | 1.5<br><sub>0,-,0,-,-</sub> |  | 0.6<br><sub>0,-,0,-,-</sub> |  | 0.6<br><sub>0,-,0,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 6.7 |
| Dillon Mitchell | 35% | 9.1<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 1.1 |
| Amari Williams | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.6 | 0.6 | 5.3 |

</details>

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 35.3<br><sub>35,35,37,31,42</sub> | 20.2<br><sub>28,20,18,24,32</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>6,6,5,8,6</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 4.8<br><sub>3,4,7,4,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>3,4,0,2,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.2 | 3.5 | 31.6 |
| Trey Murphy III | 99% | 30.7<br><sub>35,-,35,30,34</sub> | 15.1<br><sub>30,-,21,12,22</sub> | 16.5 · –<br><sub>o 45% · u 55%</sub> | 4.6<br><sub>5,-,6,2,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>3,-,3,2,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>4,-,3,1,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.2 | 0.4 | 1.7 | 22.6 |
| Mikel Brown Jr. | 99% | 29.2<br><sub>26,31,29,29,34</sub> | 13.9<br><sub>9,9,24,12,29</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>0,2,6,1,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 4.4<br><sub>5,6,3,3,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>1,1,5,2,5</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.7 | 0.2 | 2.2 | 20.8 |
| Day'Ron Sharpe | 99% | 27.7<br><sub>29,28,28,28,34</sub> | 9.8<br><sub>19,15,8,4,2</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 8.6<br><sub>12,6,3,9,13</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 4.3<br><sub>5,0,8,5,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 0.4<br><sub>1,0,0,0,0</sub> |  | 1.1 | 0.9 | 1.7 | 22.7 |
| Danny Wolf | 96% | 26.8<br><sub>24,25,27,26,33</sub> | 9.9<br><sub>3,3,11,22,21</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 6.2<br><sub>2,6,11,10,12</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.5<br><sub>1,2,1,4,5</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>1,1,2,6,6</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.5 | 0.6 | 1.5 | 18.6 |
| Noah Clowney | 99% | 26.2<br><sub>24,21,27,27,31</sub> | 9.5<br><sub>8,15,12,9,9</sub> |  | 4.2<br><sub>4,2,6,4,3</sub> |  | 1.5<br><sub>2,2,2,1,1</sub> |  | 1.5<br><sub>2,4,2,0,2</sub> |  | 0.6 | 0.7 | 1.1 | 15.2 |
| Jordan Poole | 96% | 22.8<br><sub>24,19,19,21,17</sub> | 11.6<br><sub>23,10,6,13,8</sub> |  | 2.0<br><sub>1,2,0,1,3</sub> |  | 3.1<br><sub>0,3,2,3,3</sub> |  | 1.8<br><sub>3,2,1,3,1</sub> |  | 0.7 | 0.3 | 1.4 | 16.6 |
| Egor Demin | 99% | 20.7<br><sub>22,20,18,20,17</sub> | 8.3<br><sub>16,9,3,6,5</sub> |  | 2.2<br><sub>2,2,1,3,0</sub> |  | 2.9<br><sub>3,3,6,3,2</sub> |  | 1.4<br><sub>4,1,1,0,0</sub> |  | 0.6 | 0.3 | 1.6 | 13.4 |
| Keon Ellis | 98% | 19.1<br><sub>24,21,24,18,16</sub> | 4.9<br><sub>6,4,8,9,0</sub> |  | 1.9<br><sub>4,1,4,0,4</sub> |  | 1.3<br><sub>4,1,2,0,1</sub> |  | 0.7<br><sub>1,1,2,1,0</sub> |  | 0.8 | 0.4 | 0.6 | 8.2 |
| Chaney Johnson | 52% | 10.1<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 5.3 |
| Josh Minott | 48% | 8.5<br><sub>-,-,-,5,-</sub> | 3.5<br><sub>-,-,-,0,-</sub> |  | 1.5<br><sub>-,-,-,1,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.3 | 0.4 | 5.5 |
| Tyler Bilodeau | 67% | 7.2<br><sub>-,-,-,5,1</sub> | 2.3<br><sub>-,-,-,3,0</sub> |  | 1.4<br><sub>-,-,-,2,0</sub> |  | 0.5<br><sub>-,-,-,0,0</sub> |  | 0.2<br><sub>-,-,-,1,0</sub> |  | 0.1 | 0.2 | 0.2 | 4.2 |

</details>

<details><summary>if Neemias Queta plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle (BKN) | 99% | 35.3<br><sub>35,35,37,31,42</sub> | 20.2<br><sub>28,20,18,24,32</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>6,6,5,8,6</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 4.8<br><sub>3,4,7,4,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>3,4,0,2,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.2 | 3.5 | 31.6 |
| Trey Murphy III (BKN) | 99% | 30.7<br><sub>35,-,35,30,34</sub> | 15.1<br><sub>30,-,21,12,22</sub> | 16.5 · –<br><sub>o 45% · u 55%</sub> | 4.6<br><sub>5,-,6,2,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>3,-,3,2,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>4,-,3,1,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.2 | 0.4 | 1.7 | 22.6 |
| Mikel Brown Jr. (BKN) | 99% | 29.2<br><sub>26,31,29,29,34</sub> | 13.9<br><sub>9,9,24,12,29</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>0,2,6,1,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 4.4<br><sub>5,6,3,3,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>1,1,5,2,5</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.7 | 0.2 | 2.1 | 20.8 |
| Day'Ron Sharpe (BKN) | 99% | 27.7<br><sub>29,28,28,28,34</sub> | 9.6<br><sub>19,15,8,4,2</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 8.6<br><sub>12,6,3,9,13</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 4.3<br><sub>5,0,8,5,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 0.4<br><sub>1,0,0,0,0</sub> |  | 1.1 | 0.9 | 1.8 | 22.5 |
| Danny Wolf (BKN) | 96% | 26.8<br><sub>24,25,27,26,33</sub> | 9.9<br><sub>3,3,11,22,21</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 6.2<br><sub>2,6,11,10,12</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.5<br><sub>1,2,1,4,5</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>1,1,2,6,6</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.5 | 0.6 | 1.5 | 18.6 |
| Noah Clowney (BKN) | 99% | 26.2<br><sub>24,21,27,27,31</sub> | 9.5<br><sub>8,15,12,9,9</sub> |  | 4.2<br><sub>4,2,6,4,3</sub> |  | 1.5<br><sub>2,2,2,1,1</sub> |  | 1.5<br><sub>2,4,2,0,2</sub> |  | 0.6 | 0.6 | 1.1 | 15.2 |
| Jordan Poole (BKN) | 96% | 22.8<br><sub>24,19,19,21,17</sub> | 11.6<br><sub>23,10,6,13,8</sub> |  | 2.0<br><sub>1,2,0,1,3</sub> |  | 3.1<br><sub>0,3,2,3,3</sub> |  | 1.8<br><sub>3,2,1,3,1</sub> |  | 0.7 | 0.3 | 1.4 | 16.6 |
| Egor Demin (BKN) | 99% | 20.8<br><sub>22,20,18,20,17</sub> | 8.3<br><sub>16,9,3,6,5</sub> |  | 2.2<br><sub>2,2,1,3,0</sub> |  | 2.9<br><sub>3,3,6,3,2</sub> |  | 1.4<br><sub>4,1,1,0,0</sub> |  | 0.6 | 0.3 | 1.6 | 13.4 |
| Keon Ellis (BKN) | 98% | 19.0<br><sub>24,21,24,18,16</sub> | 4.9<br><sub>6,4,8,9,0</sub> |  | 2.0<br><sub>4,1,4,0,4</sub> |  | 1.3<br><sub>4,1,2,0,1</sub> |  | 0.7<br><sub>1,1,2,1,0</sub> |  | 0.8 | 0.4 | 0.6 | 8.2 |
| Chaney Johnson (BKN) | 52% | 9.9<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 5.2 |
| Josh Minott (BKN) | 48% | 8.5<br><sub>-,-,-,5,-</sub> | 3.6<br><sub>-,-,-,0,-</sub> |  | 1.5<br><sub>-,-,-,1,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.3 | 0.4 | 5.5 |
| Tyler Bilodeau (BKN) | 67% | 7.1<br><sub>-,-,-,5,1</sub> | 2.2<br><sub>-,-,-,3,0</sub> |  | 1.4<br><sub>-,-,-,2,0</sub> |  | 0.5<br><sub>-,-,-,0,0</sub> |  | 0.2<br><sub>-,-,-,1,0</sub> |  | 0.1 | 0.2 | 0.2 | 4.1 |
| Jayson Tatum (BOS) | 99% | 37.1<br><sub>33,38,37,37,41</sub> | 30.9<br><sub>22,17,27,33,14</sub> | 25.5 · –<br><sub>o 53% · u 47%</sub> | 8.5<br><sub>7,11,6,10,18</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 6.7<br><sub>10,7,6,3,7</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 3.4<br><sub>2,0,4,7,0</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.3 | 0.6 | 3.4 | 46.1 |
| Derrick White (BOS) | 96% | 32.7<br><sub>28,28,34,32,36</sub> | 15.3<br><sub>12,18,12,16,19</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>2,2,6,1,4</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 5.0<br><sub>8,4,8,5,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>2,4,2,2,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.8 | 1.6 | 24.0 |
| Payton Pritchard (BOS) | 99% | 30.6<br><sub>27,26,33,33,27</sub> | 16.0<br><sub>17,16,23,20,7</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>1,3,1,2,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 4.7<br><sub>2,5,5,5,2</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>4,2,1,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.7 | 0.1 | 1.5 | 23.9 |
| Neemias Queta (BOS) | 100% | 25.8<br><sub>21,24,19,27,22</sub> | 11.6<br><sub>12,12,10,8,7</sub> |  | 8.1<br><sub>5,5,6,6,5</sub> |  | 2.0<br><sub>2,0,2,3,3</sub> |  | 0.2<br><sub>0,0,1,1,1</sub> |  | 0.7 | 1.1 | 1.6 | 21.7 |
| Mitchell Robinson (BOS) | 99% | 22.7<br><sub>20,18,22,21,26</sub> | 6.5<br><sub>5,2,4,7,6</sub> |  | 7.9<br><sub>8,5,5,15,6</sub> |  | 0.8<br><sub>0,1,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.1 | 0.9 | 15.2 |
| Baylor Scheierman (BOS) | 99% | 22.6<br><sub>21,16,16,19,28</sub> | 7.3<br><sub>19,2,4,2,14</sub> |  | 4.4<br><sub>6,3,5,2,10</sub> |  | 1.9<br><sub>3,0,3,2,2</sub> |  | 1.1<br><sub>3,0,0,0,4</sub> |  | 0.9 | 0.1 | 0.9 | 13.6 |
| Sam Hauser (BOS) | 99% | 20.6<br><sub>14,19,15,13,13</sub> | 7.5<br><sub>6,9,2,3,2</sub> |  | 2.9<br><sub>3,1,2,2,3</sub> |  | 1.1<br><sub>2,1,0,1,0</sub> |  | 1.4<br><sub>2,3,0,1,0</sub> |  | 0.5 | 0.2 | 0.4 | 11.5 |
| Jordan Walsh (BOS) | 88% | 14.2<br><sub>17,18,19,13,9</sub> | 4.4<br><sub>17,2,17,2,3</sub> |  | 2.7<br><sub>3,5,5,0,0</sub> |  | 0.6<br><sub>0,0,0,0,1</sub> |  | 0.5<br><sub>2,0,3,0,1</sub> |  | 0.5 | 0.3 | 0.4 | 7.7 |
| Hugo Gonzalez (BOS) | 76% | 14.0<br><sub>30,10,7,12,-</sub> | 4.2<br><sub>6,3,0,11,-</sub> |  | 2.7<br><sub>7,1,0,1,-</sub> |  | 0.8<br><sub>4,2,0,0,-</sub> |  | 0.4<br><sub>1,1,0,2,-</sub> |  | 0.6 | 0.3 | 0.6 | 7.7 |
| Luka Garza (BOS) | 64% | 12.5<br><sub>7,6,4,-,-</sub> | 5.5<br><sub>2,0,2,-,-</sub> |  | 2.6<br><sub>1,0,0,-,-</sub> |  | 0.8<br><sub>0,0,0,-,-</sub> |  | 0.5<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 8.9 |
| Chris Cenac Jr. (BOS) | 38% | 10.9<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.8 | 7.1 |
| Mike Conley (BOS) | 48% | 10.4<br><sub>11,5,-,-,-</sub> | 3.7<br><sub>5,3,-,-,-</sub> |  | 1.2<br><sub>0,1,-,-,-</sub> |  | 1.5<br><sub>5,1,-,-,-</sub> |  | 0.5<br><sub>1,1,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 6.4 |
| Devin Carter (BOS) | 52% | 10.2<br><sub>-,-,-,-,-</sub> | 4.2<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.8 | 7.2 |
| Ron Harper Jr. (BOS) | 52% | 9.1<br><sub>11,-,1,-,-</sub> | 3.6<br><sub>2,-,0,-,-</sub> |  | 1.2<br><sub>0,-,0,-,-</sub> |  | 0.5<br><sub>0,-,0,-,-</sub> |  | 0.4<br><sub>0,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 5.2 |
| Dillon Mitchell (BOS) | 35% | 7.6<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 0.9 |
| Amari Williams (BOS) | 23% | 6.7<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.5 | 4.0 |

</details>

<details><summary>if Paul George plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle (BKN) | 99% | 35.2<br><sub>35,35,37,31,42</sub> | 20.3<br><sub>28,20,18,24,32</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>6,6,5,8,6</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 4.8<br><sub>3,4,7,4,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>3,4,0,2,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.2 | 3.5 | 31.6 |
| Trey Murphy III (BKN) | 99% | 30.6<br><sub>35,-,35,30,34</sub> | 15.2<br><sub>30,-,21,12,22</sub> | 16.5 · –<br><sub>o 45% · u 55%</sub> | 4.6<br><sub>5,-,6,2,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>3,-,3,2,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>4,-,3,1,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.2 | 0.4 | 1.7 | 22.7 |
| Mikel Brown Jr. (BKN) | 99% | 29.2<br><sub>26,31,29,29,34</sub> | 13.9<br><sub>9,9,24,12,29</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>0,2,6,1,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 4.4<br><sub>5,6,3,3,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>1,1,5,2,5</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.7 | 0.2 | 2.1 | 20.8 |
| Day'Ron Sharpe (BKN) | 99% | 27.7<br><sub>29,28,28,28,34</sub> | 9.7<br><sub>19,15,8,4,2</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 8.6<br><sub>12,6,3,9,13</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 4.3<br><sub>5,0,8,5,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 0.4<br><sub>1,0,0,0,0</sub> |  | 1.1 | 0.9 | 1.8 | 22.6 |
| Danny Wolf (BKN) | 96% | 26.8<br><sub>24,25,27,26,33</sub> | 10.0<br><sub>3,3,11,22,21</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 6.2<br><sub>2,6,11,10,12</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.5<br><sub>1,2,1,4,5</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>1,1,2,6,6</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.5 | 0.6 | 1.5 | 18.7 |
| Noah Clowney (BKN) | 99% | 26.2<br><sub>24,21,27,27,31</sub> | 9.5<br><sub>8,15,12,9,9</sub> |  | 4.3<br><sub>4,2,6,4,3</sub> |  | 1.5<br><sub>2,2,2,1,1</sub> |  | 1.5<br><sub>2,4,2,0,2</sub> |  | 0.6 | 0.7 | 1.1 | 15.2 |
| Jordan Poole (BKN) | 96% | 22.7<br><sub>24,19,19,21,17</sub> | 11.5<br><sub>23,10,6,13,8</sub> |  | 2.0<br><sub>1,2,0,1,3</sub> |  | 3.1<br><sub>0,3,2,3,3</sub> |  | 1.8<br><sub>3,2,1,3,1</sub> |  | 0.7 | 0.3 | 1.4 | 16.6 |
| Egor Demin (BKN) | 99% | 20.7<br><sub>22,20,18,20,17</sub> | 8.2<br><sub>16,9,3,6,5</sub> |  | 2.2<br><sub>2,2,1,3,0</sub> |  | 2.9<br><sub>3,3,6,3,2</sub> |  | 1.4<br><sub>4,1,1,0,0</sub> |  | 0.6 | 0.3 | 1.6 | 13.4 |
| Keon Ellis (BKN) | 98% | 19.0<br><sub>24,21,24,18,16</sub> | 4.9<br><sub>6,4,8,9,0</sub> |  | 1.9<br><sub>4,1,4,0,4</sub> |  | 1.3<br><sub>4,1,2,0,1</sub> |  | 0.7<br><sub>1,1,2,1,0</sub> |  | 0.8 | 0.4 | 0.6 | 8.1 |
| Chaney Johnson (BKN) | 52% | 10.1<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 5.2 |
| Josh Minott (BKN) | 48% | 8.6<br><sub>-,-,-,5,-</sub> | 3.6<br><sub>-,-,-,0,-</sub> |  | 1.5<br><sub>-,-,-,1,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.3 | 0.4 | 5.5 |
| Tyler Bilodeau (BKN) | 67% | 7.1<br><sub>-,-,-,5,1</sub> | 2.3<br><sub>-,-,-,3,0</sub> |  | 1.4<br><sub>-,-,-,2,0</sub> |  | 0.5<br><sub>-,-,-,0,0</sub> |  | 0.2<br><sub>-,-,-,1,0</sub> |  | 0.1 | 0.2 | 0.2 | 4.2 |
| Jayson Tatum (BOS) | 99% | 37.3<br><sub>33,38,37,37,41</sub> | 30.0<br><sub>22,17,27,33,14</sub> | 25.5 · –<br><sub>o 53% · u 47%</sub> | 8.7<br><sub>7,11,6,10,18</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 6.6<br><sub>10,7,6,3,7</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 3.4<br><sub>2,0,4,7,0</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.3 | 0.6 | 3.4 | 45.3 |
| Paul George (BOS) | 100% | 33.3<br><sub>-,33,34,34,37</sub> | 19.7<br><sub>-,21,16,9,22</sub> |  | 5.2<br><sub>-,1,10,5,6</sub> |  | 3.9<br><sub>-,5,3,3,5</sub> |  | 2.9<br><sub>-,3,0,1,4</sub> |  | 1.9 | 0.4 | 2.4 | 28.8 |
| Derrick White (BOS) | 96% | 32.4<br><sub>28,28,34,32,36</sub> | 14.1<br><sub>12,18,12,16,19</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>2,2,6,1,4</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 4.7<br><sub>8,4,8,5,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>2,4,2,2,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.8 | 1.4 | 22.6 |
| Payton Pritchard (BOS) | 99% | 30.0<br><sub>27,26,33,33,27</sub> | 14.6<br><sub>17,16,23,20,7</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>1,3,1,2,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 4.5<br><sub>2,5,5,5,2</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>4,2,1,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.1 | 1.3 | 22.3 |
| Mitchell Robinson (BOS) | 99% | 22.8<br><sub>20,18,22,21,26</sub> | 6.6<br><sub>5,2,4,7,6</sub> |  | 8.0<br><sub>8,5,5,15,6</sub> |  | 0.8<br><sub>0,1,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.1 | 0.8 | 15.3 |
| Baylor Scheierman (BOS) | 99% | 21.5<br><sub>21,16,16,19,28</sub> | 6.7<br><sub>19,2,4,2,14</sub> |  | 4.3<br><sub>6,3,5,2,10</sub> |  | 1.8<br><sub>3,0,3,2,2</sub> |  | 1.0<br><sub>3,0,0,0,4</sub> |  | 0.8 | 0.1 | 0.8 | 12.7 |
| Sam Hauser (BOS) | 99% | 18.1<br><sub>14,19,15,13,13</sub> | 6.3<br><sub>6,9,2,3,2</sub> |  | 2.7<br><sub>3,1,2,2,3</sub> |  | 0.9<br><sub>2,1,0,1,0</sub> |  | 1.1<br><sub>2,3,0,1,0</sub> |  | 0.5 | 0.2 | 0.3 | 9.9 |
| Jordan Walsh (BOS) | 88% | 13.3<br><sub>17,18,19,13,9</sub> | 4.0<br><sub>17,2,17,2,3</sub> |  | 2.5<br><sub>3,5,5,0,0</sub> |  | 0.6<br><sub>0,0,0,0,1</sub> |  | 0.4<br><sub>2,0,3,0,1</sub> |  | 0.5 | 0.3 | 0.4 | 7.1 |
| Hugo Gonzalez (BOS) | 76% | 12.7<br><sub>30,10,7,12,-</sub> | 3.7<br><sub>6,3,0,11,-</sub> |  | 2.5<br><sub>7,1,0,1,-</sub> |  | 0.7<br><sub>4,2,0,0,-</sub> |  | 0.4<br><sub>1,1,0,2,-</sub> |  | 0.5 | 0.3 | 0.5 | 6.8 |
| Luka Garza (BOS) | 64% | 12.3<br><sub>7,6,4,-,-</sub> | 5.4<br><sub>2,0,2,-,-</sub> |  | 2.7<br><sub>1,0,0,-,-</sub> |  | 0.8<br><sub>0,0,0,-,-</sub> |  | 0.5<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 8.9 |
| Devin Carter (BOS) | 52% | 9.3<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.7 | 6.5 |
| Mike Conley (BOS) | 48% | 8.9<br><sub>11,5,-,-,-</sub> | 2.9<br><sub>5,3,-,-,-</sub> |  | 1.0<br><sub>0,1,-,-,-</sub> |  | 1.3<br><sub>5,1,-,-,-</sub> |  | 0.3<br><sub>1,1,-,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 5.3 |
| Chris Cenac Jr. (BOS) | 38% | 8.3<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.5 |
| Ron Harper Jr. (BOS) | 52% | 8.0<br><sub>11,-,1,-,-</sub> | 3.2<br><sub>2,-,0,-,-</sub> |  | 1.0<br><sub>0,-,0,-,-</sub> |  | 0.5<br><sub>0,-,0,-,-</sub> |  | 0.3<br><sub>0,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.7 |
| Dillon Mitchell (BOS) | 35% | 7.1<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 0.8 |
| Amari Williams (BOS) | 23% | 5.9<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 3.6 |

</details>


### TOR @ OKC
Out: Josh Dix (OKC), Chet Holmgren (OKC), Micah Peavy (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Trayce Jackson-Davis (TOR), Kawhi Leonard (TOR), Malachi Smith (TOR)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.9–114.0 | TOR 39% | 2.57 / 1.63 | OKC -4.5 | 223.5 | OKC -4.5 covers 49%; o223.5 50% |
| Expected (weighted by chance each plays) | 110.1–113.8 | TOR 40% | 2.49 / 1.67 | OKC -3.5 | 223.5 | OKC -4.5 covers 48%; o223.5 51% |
| if Collin Murray-Boyles plays | 110.2–113.7 | TOR 40% | 2.48 / 1.68 | OKC -3.5 | 223.5 | OKC -4.5 covers 48%; o223.5 51% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Collin Murray-Boyles (TOR) | Questionable | 55% | 21.9 | 9.6 | 5.0 | 1.6 | 0.4 | 0.9 | 0.9 | 1.6 | 16.2 | full tables below |

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Scottie Barnes | 88% | 36.2<br><sub>38,38,-,39,38</sub> | 23.3<br><sub>41,39,-,54,27</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 7.0<br><sub>10,4,-,7,6</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 6.7<br><sub>4,9,-,7,11</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.0<br><sub>2,2,-,1,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.4 | 1.3 | 3.2 | 37.0 |
| RJ Barrett | 99% | 34.1<br><sub>-,-,-,-,23</sub> | 19.7<br><sub>-,-,-,-,17</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 6.1<br><sub>-,-,-,-,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 4.2<br><sub>-,-,-,-,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.5 | 2.5 | 30.0 |
| Immanuel Quickley | 97% | 33.0<br><sub>33,33,-,32,35</sub> | 17.0<br><sub>18,15,-,8,16</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>1,3,-,4,7</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 6.9<br><sub>14,9,-,10,11</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>3,3,-,1,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.1 | 1.8 | 27.9 |
| Ja'Kobe Walter | 99% | 30.5<br><sub>36,34,20,30,33</sub> | 11.5<br><sub>15,12,8,5,5</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>4,2,2,4,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>2,1,0,1,3</sub> |  | 1.9<br><sub>3,1,1,1,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.3 | 1.0 | 16.9 |
| Jakob Poeltl | 98% | 27.4<br><sub>27,28,30,34,23</sub> | 11.0<br><sub>6,11,16,18,10</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 7.7<br><sub>7,8,10,10,9</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>3,2,5,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.6 | 21.0 |
| Jamal Shead | 99% | 23.1<br><sub>20,19,37,26,21</sub> | 8.1<br><sub>4,10,23,3,10</sub> |  | 1.8<br><sub>3,0,1,3,2</sub> |  | 5.3<br><sub>6,3,9,8,4</sub> |  | 1.0<br><sub>0,2,2,0,1</sub> |  | 0.8 | 0.2 | 1.6 | 15.2 |
| Jamison Battle | 99% | 22.7<br><sub>21,24,31,25,22</sub> | 10.0<br><sub>2,6,10,14,23</sub> |  | 3.4<br><sub>4,4,7,5,2</sub> |  | 0.7<br><sub>1,0,0,2,0</sub> |  | 1.8<br><sub>0,1,2,3,7</sub> |  | 0.4 | 0.1 | 0.7 | 14.0 |
| Allen Graves | 99% | 21.5<br><sub>23,29,37,20,16</sub> | 7.2<br><sub>7,12,25,0,2</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>3,7,8,4,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.0<br><sub>1,0,3,0,1</sub> |  | 1.0<br><sub>1,2,3,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.8 | 0.4 | 0.8 | 12.5 |
| Alijah Martin | 88% | 12.1<br><sub>5,-,32,19,5</sub> | 4.5<br><sub>0,-,12,9,5</sub> |  | 1.6<br><sub>0,-,3,1,1</sub> |  | 0.7<br><sub>0,-,3,1,0</sub> |  | 0.4<br><sub>0,-,0,0,1</sub> |  | 0.5 | 0.2 | 0.7 | 6.9 |
| Kyle Anderson | 38% | 8.1<br><sub>-,-,10,-,-</sub> | 2.5<br><sub>-,-,2,-,-</sub> |  | 1.6<br><sub>-,-,3,-,-</sub> |  | 1.4<br><sub>-,-,3,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 5.4 |
| Nate Bittle | 48% | 7.1<br><sub>-,-,9,-,-</sub> | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.1 | 0.3 | 0.7 | 0.6 |

</details>

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 36.6<br><sub>35,36,36,38,33</sub> | 31.3<br><sub>31,31,33,23,25</sub> | 30.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>1,6,7,5,9</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 6.5<br><sub>8,6,8,13,2</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>4,2,2,1,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.9 | 2.9 | 42.3 |
| Ajay Mitchell | 99% | 32.5<br><sub>33,35,31,36,32</sub> | 17.6<br><sub>24,16,13,17,25</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>4,6,2,2,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>6,7,4,6,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.2<br><sub>2,1,1,1,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.3 | 0.3 | 2.2 | 25.5 |
| Jared McCain | 99% | 31.5<br><sub>31,25,27,33,34</sub> | 15.8<br><sub>9,20,12,21,20</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>4,3,0,3,1</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.7<br><sub>1,1,1,3,1</sub> |  | 2.4<br><sub>1,2,2,4,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.2 | 1.5 | 20.6 |
| Isaiah Hartenstein | 99% | 28.7<br><sub>32,33,26,30,29</sub> | 9.0<br><sub>2,6,2,8,10</sub> | 7.5 · –<br><sub>o 55% · u 45%</sub> | 10.9<br><sub>12,13,11,13,12</sub> | 10.5<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>4,1,3,0,2</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.9 | 1.8 | 23.2 |
| Alex Caruso | 88% | 26.1<br><sub>24,25,27,30,28</sub> | 10.2<br><sub>13,16,19,9,5</sub> | 7.5 · –<br><sub>o 55% · u 45%</sub> | 3.4<br><sub>3,3,4,2,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>4,0,4,5,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>3,3,2,1,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.4 | 0.6 | 1.5 | 16.2 |
| Kenrich Williams | 99% | 24.5<br><sub>22,21,23,27,24</sub> | 9.5<br><sub>8,9,10,9,8</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 4.5<br><sub>4,6,1,6,5</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.5<br><sub>1,0,1,1,1</sub> |  | 1.4<br><sub>2,1,3,3,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.2 | 0.9 | 15.5 |
| Aday Mara | 64% | 24.1<br><sub>-,-,21,26,25</sub> | 10.2<br><sub>-,-,12,14,10</sub> | 10.5 · –<br><sub>o 44% · u 56%</sub> | 8.2<br><sub>-,-,8,14,12</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>-,-,2,1,2</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.5 | 1.5 | 1.5 | 20.2 |
| Bennett Stirtz | 99% | 21.0<br><sub>17,27,20,10,23</sub> | 8.3<br><sub>6,9,6,12,20</sub> |  | 2.0<br><sub>1,2,2,1,3</sub> |  | 1.4<br><sub>0,3,1,0,1</sub> |  | 1.4<br><sub>2,3,0,4,3</sub> |  | 0.7 | 0.2 | 0.8 | 11.7 |
| Jaylin Williams | 76% | 13.7<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 3.2<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 8.2 |
| Nique Clifford | 72% | 13.3<br><sub>16,17,11,-,8</sub> | 4.1<br><sub>9,2,2,-,0</sub> |  | 2.0<br><sub>2,6,5,-,1</sub> |  | 0.8<br><sub>1,0,1,-,0</sub> |  | 0.3<br><sub>1,0,0,-,0</sub> |  | 0.4 | 0.2 | 0.7 | 6.9 |
| Nikola Topic | 71% | 7.5<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>-,-,-,-,0</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.8 | 4.7 |
| Brooks Barnhizer | 58% | 6.9<br><sub>-,6,1,-,1</sub> | 2.0<br><sub>-,0,2,-,0</sub> |  | 1.6<br><sub>-,2,0,-,1</sub> |  | 0.4<br><sub>-,0,0,-,0</sub> |  | 0.1<br><sub>-,0,0,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.0 |

</details>

<details><summary>if Collin Murray-Boyles plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander (OKC) | 99% | 36.5<br><sub>35,36,36,38,33</sub> | 31.0<br><sub>31,31,33,23,25</sub> | 30.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>1,6,7,5,9</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 6.5<br><sub>8,6,8,13,2</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>4,2,2,1,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.8 | 2.8 | 41.9 |
| Ajay Mitchell (OKC) | 99% | 32.6<br><sub>33,35,31,36,32</sub> | 17.5<br><sub>24,16,13,17,25</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>4,6,2,2,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>6,7,4,6,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.2<br><sub>2,1,1,1,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.3 | 0.3 | 2.1 | 25.4 |
| Jared McCain (OKC) | 99% | 31.5<br><sub>31,25,27,33,34</sub> | 15.9<br><sub>9,20,12,21,20</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>4,3,0,3,1</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.7<br><sub>1,1,1,3,1</sub> |  | 2.4<br><sub>1,2,2,4,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.2 | 1.5 | 20.7 |
| Isaiah Hartenstein (OKC) | 99% | 28.7<br><sub>32,33,26,30,29</sub> | 8.9<br><sub>2,6,2,8,10</sub> | 7.5 · –<br><sub>o 55% · u 45%</sub> | 10.9<br><sub>12,13,11,13,12</sub> | 10.5<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>4,1,3,0,2</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.9 | 1.8 | 23.1 |
| Alex Caruso (OKC) | 88% | 26.0<br><sub>24,25,27,30,28</sub> | 10.1<br><sub>13,16,19,9,5</sub> | 7.5 · –<br><sub>o 55% · u 45%</sub> | 3.4<br><sub>3,3,4,2,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>4,0,4,5,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>3,3,2,1,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.4 | 0.6 | 1.5 | 16.2 |
| Kenrich Williams (OKC) | 99% | 24.5<br><sub>22,21,23,27,24</sub> | 9.5<br><sub>8,9,10,9,8</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 4.5<br><sub>4,6,1,6,5</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.5<br><sub>1,0,1,1,1</sub> |  | 1.4<br><sub>2,1,3,3,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.8 | 0.2 | 0.9 | 15.5 |
| Aday Mara (OKC) | 64% | 23.9<br><sub>-,-,21,26,25</sub> | 10.2<br><sub>-,-,12,14,10</sub> | 10.5 · –<br><sub>o 44% · u 56%</sub> | 8.2<br><sub>-,-,8,14,12</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>-,-,2,1,2</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.5 | 1.5 | 1.4 | 20.1 |
| Bennett Stirtz (OKC) | 99% | 21.1<br><sub>17,27,20,10,23</sub> | 8.2<br><sub>6,9,6,12,20</sub> |  | 2.0<br><sub>1,2,2,1,3</sub> |  | 1.4<br><sub>0,3,1,0,1</sub> |  | 1.4<br><sub>2,3,0,4,3</sub> |  | 0.7 | 0.2 | 0.8 | 11.7 |
| Jaylin Williams (OKC) | 76% | 13.8<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 3.2<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 8.3 |
| Nique Clifford (OKC) | 72% | 13.3<br><sub>16,17,11,-,8</sub> | 4.1<br><sub>9,2,2,-,0</sub> |  | 2.0<br><sub>2,6,5,-,1</sub> |  | 0.8<br><sub>1,0,1,-,0</sub> |  | 0.3<br><sub>1,0,0,-,0</sub> |  | 0.4 | 0.2 | 0.7 | 6.9 |
| Nikola Topic (OKC) | 71% | 7.4<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>-,-,-,-,0</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.8 | 4.7 |
| Brooks Barnhizer (OKC) | 58% | 7.0<br><sub>-,6,1,-,1</sub> | 2.1<br><sub>-,0,2,-,0</sub> |  | 1.6<br><sub>-,2,0,-,1</sub> |  | 0.4<br><sub>-,0,0,-,0</sub> |  | 0.1<br><sub>-,0,0,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.1 |
| Scottie Barnes (TOR) | 88% | 34.0<br><sub>38,38,-,39,38</sub> | 21.6<br><sub>41,39,-,54,27</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 6.7<br><sub>10,4,-,7,6</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 6.3<br><sub>4,9,-,7,11</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.0<br><sub>2,2,-,1,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.4 | 1.2 | 2.9 | 34.7 |
| RJ Barrett (TOR) | 99% | 31.5<br><sub>-,-,-,-,23</sub> | 18.1<br><sub>-,-,-,-,17</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 5.6<br><sub>-,-,-,-,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 3.8<br><sub>-,-,-,-,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.7 | 0.4 | 2.3 | 27.6 |
| Immanuel Quickley (TOR) | 97% | 30.7<br><sub>33,33,-,32,35</sub> | 15.2<br><sub>18,15,-,8,16</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>1,3,-,4,7</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 6.3<br><sub>14,9,-,10,11</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>3,3,-,1,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.1 | 1.6 | 25.1 |
| Ja'Kobe Walter (TOR) | 99% | 28.5<br><sub>36,34,20,30,33</sub> | 10.3<br><sub>15,12,8,5,5</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>4,2,2,4,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.7<br><sub>2,1,0,1,3</sub> |  | 1.8<br><sub>3,1,1,1,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.3 | 1.0 | 15.3 |
| Jakob Poeltl (TOR) | 98% | 24.9<br><sub>27,28,30,34,23</sub> | 10.1<br><sub>6,11,16,18,10</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 7.0<br><sub>7,8,10,10,9</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>3,2,5,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.5 | 19.1 |
| Collin Murray-Boyles (TOR) | 100% | 21.9<br><sub>27,25,-,14,25</sub> | 9.6<br><sub>18,6,-,6,15</sub> | 9.5 · – | 5.0<br><sub>5,5,-,4,5</sub> | 4.5 | 1.6<br><sub>0,1,-,2,1</sub> |  | 0.4<br><sub>0,0,-,1,1</sub> |  | 0.9 | 0.9 | 1.6 | 16.2 |
| Jamal Shead (TOR) | 99% | 21.9<br><sub>20,19,37,26,21</sub> | 7.6<br><sub>4,10,23,3,10</sub> |  | 1.8<br><sub>3,0,1,3,2</sub> |  | 4.9<br><sub>6,3,9,8,4</sub> |  | 0.9<br><sub>0,2,2,0,1</sub> |  | 0.8 | 0.2 | 1.6 | 14.2 |
| Jamison Battle (TOR) | 99% | 20.0<br><sub>21,24,31,25,22</sub> | 8.7<br><sub>2,6,10,14,23</sub> |  | 3.0<br><sub>4,4,7,5,2</sub> |  | 0.6<br><sub>1,0,0,2,0</sub> |  | 1.5<br><sub>0,1,2,3,7</sub> |  | 0.4 | 0.1 | 0.7 | 12.3 |
| Allen Graves (TOR) | 99% | 19.3<br><sub>23,29,37,20,16</sub> | 6.6<br><sub>7,12,25,0,2</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>3,7,8,4,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 0.8<br><sub>1,0,3,0,1</sub> |  | 0.8<br><sub>1,2,3,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.7 | 0.3 | 0.7 | 11.4 |
| Alijah Martin (TOR) | 88% | 10.2<br><sub>5,-,32,19,5</sub> | 4.0<br><sub>0,-,12,9,5</sub> |  | 1.4<br><sub>0,-,3,1,1</sub> |  | 0.7<br><sub>0,-,3,1,0</sub> |  | 0.3<br><sub>0,-,0,0,1</sub> |  | 0.4 | 0.1 | 0.7 | 6.0 |
| Kyle Anderson (TOR) | 38% | 6.9<br><sub>-,-,10,-,-</sub> | 2.2<br><sub>-,-,2,-,-</sub> |  | 1.3<br><sub>-,-,3,-,-</sub> |  | 1.2<br><sub>-,-,3,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 4.7 |
| Nate Bittle (TOR) | 48% | 6.4<br><sub>-,-,9,-,-</sub> | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.1 | 0.3 | 0.6 | 0.6 |

</details>


### DET @ IND
Out: Johnny Furphy (IND), Quenton Jackson (IND), Ben Sheppard (IND), Cade Cunningham (DET), Jalen Duren (DET), Javonte Green (DET), Taurean Prince (DET), Paul Reed (DET)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins REB over 3.5 (4+) | DET @ IND | draftkings | 2.34 | 2.33 | 1.91 | 52.4% | 40.3% | 43.0% | +0.6% | +22.7% | 0.1% |
| Daniss Jenkins PRA over 22.5 (23+) | DET @ IND | draftkings | 1.93 | 1.92 | 1.57 | 63.5% | 48.7% | 52.0% | +0.2% | +22.3% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.8–109.9 | DET 56% | 1.80 / 2.25 | IND +2.5 | 221.5 | IND -1.5 covers 42%; o218.5 57% |
| Expected (weighted by chance each plays) | 111.6–110.8 | DET 52% | 1.91 / 2.10 | IND +1.5 | 222.5 | IND -1.5 covers 45%; o218.5 58% |
| if Tyrese Haliburton plays | 111.3–111.7 | DET 49% | 2.04 / 1.96 | IND +0.5 | 222.5 | IND -1.5 covers 48%; o218.5 59% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Haliburton (IND) | Questionable | 55% | 25.6 | 14.1 | 3.3 | 6.7 | 1.9 | 1.1 | 0.5 | 1.9 | 24.0 | full tables below |

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 33.5<br><sub>34,33,35,37,28</sub> | 16.9<br><sub>9,4,24,22,20</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>4,4,3,2,1</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 5.4<br><sub>4,2,4,3,6</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>1,0,2,4,4</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2 | 0.2 | 2.3 | 26.1 |
| Ausar Thompson | 99% | 31.6<br><sub>36,29,33,35,29</sub> | 12.7<br><sub>11,10,11,18,12</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 8.4<br><sub>7,3,4,13,11</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 6.0<br><sub>7,6,6,10,7</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.9 | 1.2 | 2.1 | 27.2 |
| Kevin Huerter | 99% | 31.0<br><sub>27,-,26,31,31</sub> | 13.0<br><sub>12,-,6,9,9</sub> | 9.5 · –<br><sub>o 56% · u 44%</sub> | 4.2<br><sub>2,-,8,4,7</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.8<br><sub>3,-,5,3,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>2,-,0,1,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.6 | 1.7 | 21.0 |
| Duncan Robinson | 99% | 30.5<br><sub>-,21,27,30,30</sub> | 15.6<br><sub>-,6,12,10,15</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>-,2,1,1,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>-,2,1,3,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.8<br><sub>-,2,1,1,3</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.3 | 1.2 | 21.0 |
| Isaiah Joe | 98% | 30.0<br><sub>33,31,36,32,31</sub> | 16.9<br><sub>23,18,15,21,12</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>2,8,0,1,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>4,10,1,0,8</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 3.2<br><sub>4,4,4,5,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.3 | 1.2 | 23.1 |
| John Collins | 99% | 27.3<br><sub>24,30,23,28,24</sub> | 14.1<br><sub>5,33,8,14,18</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>3,4,3,3,4</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.1<br><sub>1,1,1,0,1</sub> |  | 1.5<br><sub>0,6,0,2,4</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.8 | 1.5 | 21.0 |
| Ronald Holland II | 99% | 18.6<br><sub>20,22,13,14,19</sub> | 7.5<br><sub>16,3,6,6,8</sub> |  | 4.0<br><sub>3,2,3,3,1</sub> |  | 1.5<br><sub>0,6,2,1,2</sub> |  | 0.6<br><sub>2,0,0,0,0</sub> |  | 0.9 | 0.5 | 1.0 | 13.1 |
| Tolu Smith | 63% | 15.5<br><sub>7,18,-,4,24</sub> | 6.2<br><sub>0,10,-,1,11</sub> | 8.5 · –<br><sub>o 42% · u 58%</sub> | 5.8<br><sub>3,8,-,1,10</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 0.8<br><sub>0,1,-,0,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.9 | 0.8 | 12.8 |
| Ebuka Okorie | 58% | 14.5<br><sub>-,-,-,-,20</sub> | 6.2<br><sub>-,-,-,-,5</sub> |  | 1.6<br><sub>-,-,-,-,1</sub> |  | 1.6<br><sub>-,-,-,-,2</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.2 | 1.1 | 9.4 |
| Elijah Harkless | 64% | 14.3<br><sub>12,16,14,13,-</sub> | 5.0<br><sub>0,3,6,0,-</sub> |  | 1.8<br><sub>2,3,1,1,-</sub> |  | 3.0<br><sub>5,6,2,2,-</sub> |  | 0.4<br><sub>0,1,1,0,-</sub> |  | 0.7 | 0.2 | 1.1 | 9.8 |
| Chaz Lanier | 67% | 12.3<br><sub>-,20,-,2,4</sub> | 4.4<br><sub>-,11,-,0,0</sub> |  | 1.0<br><sub>-,0,-,0,1</sub> |  | 0.6<br><sub>-,1,-,0,0</sub> |  | 0.6<br><sub>-,3,-,0,0</sub> |  | 0.3 | 0.1 | 0.1 | 6.0 |
| Isaac Jones | 25% | 6.2<br><sub>-,-,-,-,-</sub> | 6.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.4 | 8.7 |

</details>

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 97% | 33.1<br><sub>38,27,35,27,28</sub> | 14.0<br><sub>9,5,10,5,4</sub> | 11.5 · –<br><sub>o 54% · u 46%</sub> | 2.8<br><sub>1,2,2,2,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 7.8<br><sub>9,5,12,6,4</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>0,1,2,1,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.2 | 2.9 | 24.6 |
| Pascal Siakam | 98% | 32.6<br><sub>30,33,33,25,28</sub> | 22.7<br><sub>14,38,24,22,20</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 6.1<br><sub>5,2,8,1,6</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 3.8<br><sub>4,4,2,4,3</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.8<br><sub>1,3,3,3,4</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.4 | 2.2 | 32.5 |
| Aaron Nesmith | 91% | 31.9<br><sub>35,34,32,30,33</sub> | 13.4<br><sub>19,6,16,17,10</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>6,5,4,2,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.5<br><sub>4,1,3,4,4</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.8<br><sub>3,1,2,2,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.8 | 0.5 | 1.8 | 20.1 |
| Kelly Oubre Jr. | 97% | 30.3<br><sub>37,31,24,32,33</sub> | 13.6<br><sub>19,17,14,16,14</sub> |  | 4.6<br><sub>4,4,3,5,7</sub> |  | 1.4<br><sub>0,2,2,1,0</sub> |  | 1.5<br><sub>2,3,1,4,2</sub> |  | 1.1 | 0.7 | 1.5 | 19.6 |
| Ivica Zubac | 96% | 28.3<br><sub>34,30,19,24,32</sub> | 11.8<br><sub>14,5,12,16,14</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 10.6<br><sub>16,11,4,12,13</sub> | 11.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>4,1,2,4,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.8 | 1.9 | 24.4 |
| Obi Toppin | 97% | 20.1<br><sub>22,18,16,24,20</sub> | 10.9<br><sub>15,8,8,13,9</sub> |  | 4.1<br><sub>2,3,2,6,5</sub> |  | 1.6<br><sub>0,0,3,1,0</sub> |  | 1.3<br><sub>3,0,2,2,1</sub> |  | 0.5 | 0.3 | 1.1 | 16.6 |
| T.J. McConnell | 88% | 16.6<br><sub>12,18,-,17,15</sub> | 8.1<br><sub>8,14,-,5,4</sub> |  | 2.2<br><sub>1,3,-,1,1</sub> |  | 5.0<br><sub>2,6,-,6,4</sub> |  | 0.2<br><sub>0,0,-,1,0</sub> |  | 1.0 | 0.2 | 1.4 | 15.4 |
| Braden Smith | 64% | 15.2<br><sub>-,-,26,4,-</sub> | 4.4<br><sub>-,-,8,0,-</sub> |  | 1.5<br><sub>-,-,4,0,-</sub> |  | 3.2<br><sub>-,-,11,0,-</sub> |  | 0.4<br><sub>-,-,2,0,-</sub> |  | 0.7 | 0.2 | 1.0 | 9.1 |
| Jay Huff | 71% | 14.5<br><sub>-,-,20,3,16</sub> | 6.7<br><sub>-,-,12,0,13</sub> |  | 2.8<br><sub>-,-,4,2,5</sub> |  | 0.8<br><sub>-,-,0,1,1</sub> |  | 0.8<br><sub>-,-,1,0,3</sub> |  | 0.3 | 0.8 | 0.7 | 10.3 |
| Jalen Slawson | 97% | 13.1<br><sub>13,-,12,4,9</sub> | 4.2<br><sub>2,-,4,3,3</sub> |  | 2.9<br><sub>2,-,2,1,0</sub> |  | 1.3<br><sub>1,-,2,0,2</sub> |  | 0.3<br><sub>0,-,0,0,1</sub> |  | 0.7 | 0.7 | 0.7 | 8.4 |
| Jarace Walker | 58% | 12.5<br><sub>10,-,-,8,-</sub> | 5.1<br><sub>3,-,-,1,-</sub> |  | 2.9<br><sub>0,-,-,3,-</sub> |  | 1.3<br><sub>1,-,-,0,-</sub> |  | 0.5<br><sub>1,-,-,0,-</sub> |  | 0.4 | 0.2 | 0.8 | 9.2 |
| Kobe Brown | 67% | 11.4<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.7 | 6.8 |
| Larry Nance Jr. | 76% | 9.9<br><sub>10,15,8,19,-</sub> | 3.4<br><sub>4,11,6,7,-</sub> |  | 2.3<br><sub>5,6,3,4,-</sub> |  | 0.6<br><sub>0,0,0,1,-</sub> |  | 0.3<br><sub>0,1,1,1,-</sub> |  | 0.4 | 0.2 | 0.4 | 6.3 |

</details>

<details><summary>if Tyrese Haliburton plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins (DET) | 99% | 33.6<br><sub>34,33,35,37,28</sub> | 16.9<br><sub>9,4,24,22,20</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>4,4,3,2,1</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 5.4<br><sub>4,2,4,3,6</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>1,0,2,4,4</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2 | 0.2 | 2.3 | 26.1 |
| Ausar Thompson (DET) | 99% | 31.6<br><sub>36,29,33,35,29</sub> | 12.8<br><sub>11,10,11,18,12</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 8.4<br><sub>7,3,4,13,11</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 6.1<br><sub>7,6,6,10,7</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.9 | 1.2 | 2.1 | 27.3 |
| Kevin Huerter (DET) | 99% | 31.1<br><sub>27,-,26,31,31</sub> | 13.0<br><sub>12,-,6,9,9</sub> | 9.5 · –<br><sub>o 56% · u 44%</sub> | 4.2<br><sub>2,-,8,4,7</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.9<br><sub>3,-,5,3,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>2,-,0,1,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.6 | 1.7 | 21.0 |
| Duncan Robinson (DET) | 99% | 30.5<br><sub>-,21,27,30,30</sub> | 15.5<br><sub>-,6,12,10,15</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>-,2,1,1,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>-,2,1,3,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.8<br><sub>-,2,1,1,3</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.3 | 1.2 | 21.0 |
| Isaiah Joe (DET) | 98% | 30.1<br><sub>33,31,36,32,31</sub> | 16.9<br><sub>23,18,15,21,12</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>2,8,0,1,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>4,10,1,0,8</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 3.1<br><sub>4,4,4,5,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.3 | 1.2 | 23.1 |
| John Collins (DET) | 99% | 27.3<br><sub>24,30,23,28,24</sub> | 14.1<br><sub>5,33,8,14,18</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>3,4,3,3,4</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.1<br><sub>1,1,1,0,1</sub> |  | 1.5<br><sub>0,6,0,2,4</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.8 | 1.5 | 21.0 |
| Ronald Holland II (DET) | 99% | 18.6<br><sub>20,22,13,14,19</sub> | 7.5<br><sub>16,3,6,6,8</sub> |  | 4.0<br><sub>3,2,3,3,1</sub> |  | 1.5<br><sub>0,6,2,1,2</sub> |  | 0.6<br><sub>2,0,0,0,0</sub> |  | 0.9 | 0.5 | 1.0 | 13.0 |
| Tolu Smith (DET) | 63% | 15.5<br><sub>7,18,-,4,24</sub> | 6.2<br><sub>0,10,-,1,11</sub> | 8.5 · –<br><sub>o 42% · u 58%</sub> | 5.7<br><sub>3,8,-,1,10</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 0.8<br><sub>0,1,-,0,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.9 | 0.8 | 12.7 |
| Ebuka Okorie (DET) | 58% | 14.5<br><sub>-,-,-,-,20</sub> | 6.1<br><sub>-,-,-,-,5</sub> |  | 1.6<br><sub>-,-,-,-,1</sub> |  | 1.7<br><sub>-,-,-,-,2</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.2 | 1.0 | 9.4 |
| Elijah Harkless (DET) | 64% | 14.2<br><sub>12,16,14,13,-</sub> | 5.0<br><sub>0,3,6,0,-</sub> |  | 1.8<br><sub>2,3,1,1,-</sub> |  | 3.0<br><sub>5,6,2,2,-</sub> |  | 0.4<br><sub>0,1,1,0,-</sub> |  | 0.7 | 0.2 | 1.1 | 9.8 |
| Chaz Lanier (DET) | 67% | 12.3<br><sub>-,20,-,2,4</sub> | 4.4<br><sub>-,11,-,0,0</sub> |  | 1.0<br><sub>-,0,-,0,1</sub> |  | 0.6<br><sub>-,1,-,0,0</sub> |  | 0.6<br><sub>-,3,-,0,0</sub> |  | 0.3 | 0.1 | 0.1 | 6.0 |
| Isaac Jones (DET) | 25% | 6.2<br><sub>-,-,-,-,-</sub> | 6.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.3 | 8.7 |
| Pascal Siakam (IND) | 98% | 31.9<br><sub>30,33,33,25,28</sub> | 21.6<br><sub>14,38,24,22,20</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 5.9<br><sub>5,2,8,1,6</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 3.4<br><sub>4,4,2,4,3</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.8<br><sub>1,3,3,3,4</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.4 | 1.9 | 30.8 |
| Andrew Nembhard (IND) | 97% | 31.7<br><sub>38,27,35,27,28</sub> | 13.1<br><sub>9,5,10,5,4</sub> | 11.5 · –<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>1,2,2,2,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 7.0<br><sub>9,5,12,6,4</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>0,1,2,1,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.2 | 2.5 | 22.7 |
| Aaron Nesmith (IND) | 91% | 29.9<br><sub>35,34,32,30,33</sub> | 11.8<br><sub>19,6,16,17,10</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>6,5,4,2,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>4,1,3,4,4</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.6<br><sub>3,1,2,2,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.8 | 0.5 | 1.5 | 17.7 |
| Kelly Oubre Jr. (IND) | 97% | 27.5<br><sub>37,31,24,32,33</sub> | 12.4<br><sub>19,17,14,16,14</sub> |  | 4.1<br><sub>4,4,3,5,7</sub> |  | 1.2<br><sub>0,2,2,1,0</sub> |  | 1.3<br><sub>2,3,1,4,2</sub> |  | 1.0 | 0.6 | 1.3 | 17.7 |
| Ivica Zubac (IND) | 96% | 27.1<br><sub>34,30,19,24,32</sub> | 11.5<br><sub>14,5,12,16,14</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 10.1<br><sub>16,11,4,12,13</sub> | 11.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>4,1,2,4,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.7 | 1.7 | 23.4 |
| Tyrese Haliburton (IND) | 100% | 25.6<br><sub>-,16,-,21,26</sub> | 14.1<br><sub>-,12,-,33,14</sub> | 15.5 · – | 3.3<br><sub>-,2,-,3,2</sub> | 3.5 | 6.7<br><sub>-,6,-,4,8</sub> | 7.5 | 1.9<br><sub>-,2,-,6,2</sub> | 1.5 | 1.1 | 0.5 | 1.9 | 24.0 |
| Obi Toppin (IND) | 97% | 18.7<br><sub>22,18,16,24,20</sub> | 9.9<br><sub>15,8,8,13,9</sub> |  | 3.8<br><sub>2,3,2,6,5</sub> |  | 1.3<br><sub>0,0,3,1,0</sub> |  | 1.2<br><sub>3,0,2,2,1</sub> |  | 0.5 | 0.3 | 1.0 | 15.1 |
| T.J. McConnell (IND) | 88% | 14.6<br><sub>12,18,-,17,15</sub> | 6.9<br><sub>8,14,-,5,4</sub> |  | 1.9<br><sub>1,3,-,1,1</sub> |  | 4.2<br><sub>2,6,-,6,4</sub> |  | 0.2<br><sub>0,0,-,1,0</sub> |  | 0.9 | 0.2 | 1.2 | 13.0 |
| Jay Huff (IND) | 71% | 13.6<br><sub>-,-,20,3,16</sub> | 6.4<br><sub>-,-,12,0,13</sub> |  | 2.6<br><sub>-,-,4,2,5</sub> |  | 0.7<br><sub>-,-,0,1,1</sub> |  | 0.7<br><sub>-,-,1,0,3</sub> |  | 0.3 | 0.8 | 0.6 | 9.8 |
| Braden Smith (IND) | 64% | 11.0<br><sub>-,-,26,4,-</sub> | 3.0<br><sub>-,-,8,0,-</sub> |  | 1.1<br><sub>-,-,4,0,-</sub> |  | 2.1<br><sub>-,-,11,0,-</sub> |  | 0.2<br><sub>-,-,2,0,-</sub> |  | 0.5 | 0.1 | 0.8 | 6.3 |
| Jalen Slawson (IND) | 97% | 9.9<br><sub>13,-,12,4,9</sub> | 3.1<br><sub>2,-,4,3,3</sub> |  | 2.2<br><sub>2,-,2,1,0</sub> |  | 0.9<br><sub>1,-,2,0,2</sub> |  | 0.2<br><sub>0,-,0,0,1</sub> |  | 0.5 | 0.5 | 0.5 | 6.3 |
| Jarace Walker (IND) | 58% | 9.5<br><sub>10,-,-,8,-</sub> | 3.8<br><sub>3,-,-,1,-</sub> |  | 2.2<br><sub>0,-,-,3,-</sub> |  | 0.9<br><sub>1,-,-,0,-</sub> |  | 0.3<br><sub>1,-,-,0,-</sub> |  | 0.3 | 0.2 | 0.6 | 6.9 |
| Kobe Brown (IND) | 67% | 8.0<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 4.8 |
| Larry Nance Jr. (IND) | 76% | 7.9<br><sub>10,15,8,19,-</sub> | 2.7<br><sub>4,11,6,7,-</sub> |  | 1.9<br><sub>5,6,3,4,-</sub> |  | 0.4<br><sub>0,0,0,1,-</sub> |  | 0.2<br><sub>0,1,1,1,-</sub> |  | 0.4 | 0.1 | 0.3 | 5.0 |

</details>


### HOU @ CHI
Out: Tobe Awaka (CHI), Norman Powell (CHI), Jaylin Sellers (CHI), Caleb Wilson (CHI)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 121.1–112.5 | HOU 73% | 1.37 / 3.67 | CHI +8.5 | 233.5 | CHI +10.5 covers 55%; o226.5 65% |
| Expected (weighted by chance each plays) | 121.1–113.0 | HOU 72% | 1.40 / 3.53 | CHI +8.5 | 234.5 | CHI +10.5 covers 56%; o226.5 66% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Leonard Miller (CHI) | Questionable | 55% | 9.6 | 4.4 | 2.3 | 0.6 | 0.3 | 0.3 | 0.3 | 0.5 | 7.3 | small |

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Alperen Sengun | 98% | 34.5<br><sub>31,36,39,37,33</sub> | 23.1<br><sub>21,27,19,35,21</sub> | 21.5 · –<br><sub>o 51% · u 49%</sub> | 9.9<br><sub>7,3,10,12,10</sub> | 9.5<br><sub>o 53% · u 47%</sub> | 7.1<br><sub>4,8,8,8,11</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 0.8<br><sub>0,1,0,1,0</sub> | 0.5<br><sub>o 51% · u 49%</sub> | 1.3 | 0.9 | 2.9 | 40.1 |
| Kevin Durant | 99% | 34.5<br><sub>25,32,39,30,34</sub> | 23.2<br><sub>16,15,23,15,33</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>2,4,6,1,3</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 4.7<br><sub>4,0,9,3,8</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>1,2,3,0,5</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.8 | 2.6 | 33.2 |
| Amen Thompson | 96% | 33.3<br><sub>26,39,36,31,27</sub> | 16.9<br><sub>20,22,18,11,12</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 7.1<br><sub>5,6,2,7,8</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 3.8<br><sub>5,2,1,4,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 0.3<br><sub>0,2,1,0,0</sub> |  | 1.6 | 0.7 | 1.8 | 27.8 |
| Jabari Smith Jr. | 99% | 32.5<br><sub>27,36,24,36,30</sub> | 15.6<br><sub>17,18,14,20,17</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 6.4<br><sub>6,11,4,6,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>0,2,0,3,1</sub> |  | 2.0<br><sub>4,2,2,1,5</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.7 | 0.7 | 1.1 | 23.7 |
| Fred VanVleet | 86% | 30.3<br><sub>23,32,-,24,29</sub> | 12.4<br><sub>13,9,-,9,8</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>3,1,-,2,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>3,10,-,8,6</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>3,2,-,1,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.4 | 0.4 | 1.2 | 20.6 |
| Tari Eason | 99% | 21.4<br><sub>23,14,26,19,23</sub> | 8.9<br><sub>15,2,13,8,11</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>4,4,11,6,6</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>4,2,3,0,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.9<br><sub>3,0,0,1,3</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.1 | 0.7 | 1.1 | 15.8 |
| Marcus Smart | 91% | 20.6<br><sub>21,25,28,25,19</sub> | 6.5<br><sub>6,2,11,2,3</sub> | 5.5 · –<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>3,1,2,4,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 2.5<br><sub>6,5,4,2,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.8<br><sub>2,0,0,0,0</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 1.1 | 0.4 | 1.4 | 11.3 |
| Reed Sheppard | 98% | 18.9<br><sub>19,16,21,24,18</sub> | 8.9<br><sub>9,13,12,18,14</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>3,1,1,2,2</sub> |  | 2.3<br><sub>6,0,1,3,1</sub> |  | 1.5<br><sub>2,3,2,4,4</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.3 | 0.4 | 0.9 | 13.0 |
| Steven Adams | 67% | 13.9<br><sub>-,-,16,9,15</sub> | 3.7<br><sub>-,-,1,3,6</sub> |  | 5.4<br><sub>-,-,3,2,6</sub> |  | 0.8<br><sub>-,-,1,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.5 | 0.7 | 9.8 |
| Bogdan Bogdanovic | 67% | 11.0<br><sub>13,-,12,-,10</sub> | 4.1<br><sub>2,-,8,-,2</sub> |  | 1.3<br><sub>3,-,1,-,2</sub> |  | 1.1<br><sub>2,-,0,-,2</sub> |  | 0.5<br><sub>0,-,2,-,0</sub> |  | 0.4 | 0.1 | 0.5 | 6.5 |
| Quadir Copeland | 2% | 8.8 | 3.7 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Clint Capela | 52% | 7.8<br><sub>8,12,-,-,1</sub> | 2.2<br><sub>2,2,-,-,0</sub> |  | 3.1<br><sub>3,4,-,-,0</sub> |  | 0.6<br><sub>2,1,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.5 | 0.3 | 5.9 |
| Oscar Tshiebwe | 64% | 7.4<br><sub>7,-,-,-,-</sub> | 3.0<br><sub>0,-,-,-,-</sub> |  | 3.4<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 6.8 |
| Isaiah Crawford | 58% | 6.0<br><sub>5,-,-,2,1</sub> | 2.2<br><sub>2,-,-,0,0</sub> |  | 1.4<br><sub>2,-,-,0,0</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.2 | 0.2 | 3.9 |
| Jae'Sean Tate | 58% | 5.7<br><sub>4,-,-,2,1</sub> | 1.9<br><sub>2,-,-,0,0</sub> |  | 1.3<br><sub>0,-,-,0,0</sub> |  | 0.4<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.1 | 0.2 | 3.7 |
| Bruce Thornton | 63% | 5.7<br><sub>6,-,-,2,1</sub> | 2.6<br><sub>6,-,-,0,0</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.2<br><sub>2,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.2 |
| Julian Phillips | 3% | 5.4 | 1.9 |  | 0.6 |  | 0.3 |  | 0.1 |  | 0.3 | 0.1 | 0.2 | 2.7 |

</details>

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Josh Giddey | 99% | 30.3<br><sub>-,31,26,-,32</sub> | 14.6<br><sub>-,6,12,-,18</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 6.7<br><sub>-,4,7,-,8</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 8.8<br><sub>-,12,5,-,4</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>-,0,2,-,3</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.5 | 2.8 | 30.1 |
| Matas Buzelis | 99% | 29.8<br><sub>35,32,30,21,26</sub> | 17.6<br><sub>22,26,16,8,10</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>7,5,4,4,2</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>0,3,3,3,5</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 2.1<br><sub>2,3,1,2,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.8 | 1.1 | 1.9 | 24.9 |
| Isaac Okoro | 99% | 27.0<br><sub>24,27,18,19,34</sub> | 8.9<br><sub>4,2,5,1,9</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>2,5,0,4,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>1,2,3,2,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0<br><sub>0,0,1,0,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.9 | 0.4 | 0.9 | 13.6 |
| Jalen Smith | 99% | 26.5<br><sub>30,31,26,18,24</sub> | 14.2<br><sub>9,26,13,2,14</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 7.4<br><sub>12,1,10,5,9</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>3,4,4,1,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>2,6,2,0,3</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.9 | 1.4 | 23.6 |
| Buddy Hield | 96% | 23.4<br><sub>32,17,30,16,22</sub> | 11.8<br><sub>19,6,17,11,10</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>6,1,8,1,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>8,0,1,0,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 2.1<br><sub>5,2,5,3,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.2 | 1.1 | 17.0 |
| Tre Jones | 99% | 22.1<br><sub>36,20,19,24,20</sub> | 13.6<br><sub>19,16,13,10,17</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>2,3,4,5,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>8,7,1,6,1</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 0.5<br><sub>0,0,0,0,1</sub> |  | 1.0 | 0.2 | 1.4 | 20.8 |
| Nic Claxton | 98% | 20.9<br><sub>18,17,17,18,24</sub> | 8.0<br><sub>7,4,4,11,5</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 4.8<br><sub>2,3,5,3,6</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>1,3,0,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 1.1 | 14.5 |
| Patrick Williams | 96% | 18.0<br><sub>24,17,14,18,18</sub> | 6.4<br><sub>5,8,6,5,0</sub> |  | 2.5<br><sub>4,6,1,1,1</sub> |  | 1.3<br><sub>1,0,0,2,3</sub> |  | 0.8<br><sub>1,2,2,1,0</sub> |  | 0.7 | 0.4 | 0.9 | 10.2 |
| Noa Essengue | 98% | 14.7<br><sub>13,17,25,19,13</sub> | 6.4<br><sub>6,11,9,6,9</sub> |  | 3.0<br><sub>3,5,4,3,2</sub> |  | 0.7<br><sub>1,1,0,1,0</sub> |  | 0.7<br><sub>0,2,1,2,1</sub> |  | 0.6 | 0.2 | 0.8 | 10.1 |
| Jordan Hawkins | 88% | 14.3<br><sub>16,31,21,12,-</sub> | 6.4<br><sub>10,18,0,3,-</sub> |  | 1.6<br><sub>3,4,1,1,-</sub> |  | 1.1<br><sub>0,3,2,3,-</sub> |  | 0.8<br><sub>1,5,0,0,-</sub> |  | 0.4 | 0.2 | 0.6 | 9.1 |
| Zach Collins | 52% | 11.2<br><sub>-,-,3,12,-</sub> | 4.6<br><sub>-,-,5,7,-</sub> |  | 2.8<br><sub>-,-,1,1,-</sub> |  | 1.1<br><sub>-,-,1,0,-</sub> |  | 0.3<br><sub>-,-,1,1,-</sub> |  | 0.3 | 0.3 | 0.6 | 8.5 |
| Dailyn Swain | 63% | 8.5<br><sub>12,-,3,24,-</sub> | 3.4<br><sub>7,-,0,12,-</sub> |  | 1.1<br><sub>1,-,0,2,-</sub> |  | 1.0<br><sub>1,-,1,3,-</sub> |  | 0.2<br><sub>1,-,0,2,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.5 |
| Orlando Robinson | 25% | 7.6<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.8 |

</details>


### LAC @ SAS
Out: De'Aaron Fox (SAS), Keldon Johnson (SAS), Bradley Beal (LAC), Yanic Konan Niederhauser (LAC)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 106.8–111.2 | LAC 37% | 2.67 / 1.60 | SAS -4.5 | 217.5 | SAS -6.5 covers 44%; o220.5 44% |
| Expected (weighted by chance each plays) | 106.2–114.0 | LAC 30% | 3.37 / 1.42 | SAS -7.5 | 220.5 | SAS -6.5 covers 54%; o220.5 49% |
| if Victor Wembanyama plays | 105.0–113.7 | LAC 27% | 3.74 / 1.36 | SAS -8.5 | 218.5 | SAS -6.5 covers 56%; o220.5 46% |
| if Tobias Harris plays | 106.8–111.2 | LAC 37% | 2.67 / 1.60 | SAS -4.5 | 217.5 | SAS -6.5 covers 44%; o220.5 44% |
| if Dylan Harper plays | 105.9–113.3 | LAC 30% | 3.37 / 1.42 | SAS -7.5 | 219.5 | SAS -6.5 covers 53%; o220.5 47% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Victor Wembanyama (SAS) | Questionable | 55% | 35.7 | 36.4 | 13.2 | 4.3 | 2.7 | 1.3 | 3.4 | 3.3 | 53.8 | full tables below |
| Tobias Harris (SAS) | Questionable | 55% | 24.5 | 14.3 | 5.2 | 2.0 | 1.1 | 0.9 | 0.5 | 1.2 | 21.4 | full tables below |
| Dylan Harper (SAS) | Questionable | 55% | 31.9 | 22.1 | 5.6 | 5.3 | 1.3 | 1.1 | 0.3 | 2.6 | 33.0 | full tables below |

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram | 98% | 33.7<br><sub>30,34,-,37,35</sub> | 20.0<br><sub>8,18,-,35,18</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>7,6,-,4,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>4,9,-,4,8</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>0,4,-,2,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.6 | 2.7 | 29.9 |
| Darius Garland | 99% | 31.2<br><sub>34,33,20,32,34</sub> | 18.2<br><sub>10,28,8,16,22</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>1,2,3,2,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 6.3<br><sub>8,7,8,7,7</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>1,5,1,1,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.2 | 2.9 | 26.9 |
| Rui Hachimura | 99% | 29.0<br><sub>33,32,-,24,30</sub> | 12.9<br><sub>19,17,-,7,16</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 5.0<br><sub>7,2,-,2,11</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>2,1,-,0,0</sub> |  | 1.6<br><sub>3,3,-,1,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.3 | 1.0 | 19.4 |
| Derrick Jones Jr. | 99% | 26.5<br><sub>26,28,33,30,25</sub> | 9.5<br><sub>16,11,27,9,6</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>7,3,7,5,6</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>2,0,0,1,3</sub> |  | 1.0<br><sub>1,0,4,0,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.9 | 0.6 | 0.9 | 14.8 |
| Brook Lopez | 99% | 23.4<br><sub>28,15,29,26,23</sub> | 11.3<br><sub>14,6,26,1,7</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>6,4,11,7,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>3,2,2,1,1</sub> |  | 1.4<br><sub>1,2,4,0,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.6 | 0.8 | 0.9 | 17.5 |
| Max Strus | 99% | 22.4<br><sub>25,30,28,24,21</sub> | 6.9<br><sub>12,3,3,10,5</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>3,5,5,4,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.2<br><sub>4,4,3,5,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>4,1,1,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.6 | 0.1 | 0.9 | 12.9 |
| Kris Dunn | 99% | 19.7<br><sub>21,24,28,21,15</sub> | 5.0<br><sub>9,2,5,5,0</sub> |  | 3.0<br><sub>2,7,2,6,3</sub> |  | 2.6<br><sub>3,1,4,2,4</sub> |  | 0.4<br><sub>1,0,0,1,0</sub> |  | 1.2 | 0.2 | 0.8 | 10.7 |
| Keaton Wagler | 99% | 18.0<br><sub>19,15,29,17,16</sub> | 8.9<br><sub>4,9,29,9,10</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>2,2,3,1,8</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>4,1,4,1,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.8<br><sub>0,1,4,0,1</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.5 | 0.2 | 1.3 | 13.6 |
| Kobe Sanders | 88% | 14.5<br><sub>6,-,30,7,14</sub> | 5.0<br><sub>0,-,7,2,6</sub> |  | 1.7<br><sub>2,-,5,1,1</sub> |  | 1.1<br><sub>0,-,2,0,0</sub> |  | 0.6<br><sub>0,-,1,0,2</sub> |  | 0.6 | 0.1 | 0.6 | 7.9 |
| Isaiah Jackson | 99% | 13.4<br><sub>17,17,14,22,11</sub> | 6.0<br><sub>11,10,11,10,7</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 3.9<br><sub>4,6,5,4,3</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.0<br><sub>2,0,2,1,0</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.7 | 0.7 | 10.9 |
| Baba Miller | 66% | 11.6<br><sub>-,12,18,-,14</sub> | 5.4<br><sub>-,0,4,-,16</sub> |  | 1.8<br><sub>-,2,6,-,2</sub> |  | 1.1<br><sub>-,1,2,-,0</sub> |  | 0.2<br><sub>-,0,1,-,0</sub> |  | 0.5 | 0.2 | 0.6 | 8.3 |
| Gradey Dick | 48% | 9.5<br><sub>-,-,11,-,-</sub> | 3.4<br><sub>-,-,2,-,-</sub> |  | 1.5<br><sub>-,-,2,-,-</sub> |  | 0.5<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.4 |
| Jalen Pickett | 26% | 6.1<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |
| Blake Wesley | 52% | 5.8<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.7 |

</details>

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle | 99% | 34.2<br><sub>36,-,34,32,36</sub> | 25.6<br><sub>27,-,14,20,15</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 6.2<br><sub>11,-,9,4,5</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 8.5<br><sub>8,-,4,4,5</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.7<br><sub>5,-,3,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.4 | 3.9 | 40.3 |
| Devin Vassell | 99% | 33.0<br><sub>36,32,32,35,32</sub> | 18.9<br><sub>17,17,7,16,13</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>4,3,2,3,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 4.1<br><sub>9,3,2,5,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>5,2,1,3,3</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.3 | 0.6 | 1.5 | 27.5 |
| Julian Champagnie | 99% | 32.3<br><sub>35,28,21,32,30</sub> | 16.2<br><sub>27,0,6,6,5</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 5.9<br><sub>5,5,2,7,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>4,2,2,2,3</sub> |  | 2.7<br><sub>7,0,2,2,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.6 | 1.2 | 24.7 |
| Carter Bryant | 98% | 30.3<br><sub>23,26,14,17,22</sub> | 11.3<br><sub>12,5,0,0,7</sub> |  | 5.7<br><sub>5,7,0,2,3</sub> |  | 2.2<br><sub>1,2,0,1,0</sub> |  | 1.8<br><sub>3,1,0,0,1</sub> |  | 0.6 | 0.9 | 1.4 | 19.2 |
| Harrison Barnes | 88% | 24.6<br><sub>12,13,-,11,14</sub> | 10.2<br><sub>4,4,-,0,0</sub> |  | 3.1<br><sub>3,0,-,2,2</sub> |  | 1.9<br><sub>1,1,-,3,0</sub> |  | 1.3<br><sub>1,0,-,0,0</sub> |  | 0.7 | 0.2 | 0.8 | 15.1 |
| Jordan McLaughlin | 76% | 22.6<br><sub>8,12,-,11,6</sub> | 8.3<br><sub>0,4,-,8,0</sub> |  | 3.1<br><sub>1,0,-,1,1</sub> |  | 3.2<br><sub>0,1,-,0,0</sub> |  | 0.9<br><sub>0,0,-,2,0</sub> |  | 1.3 | 0.2 | 1.2 | 14.7 |
| Luke Kornet | 99% | 20.8<br><sub>23,13,12,-,-</sub> | 7.3<br><sub>5,4,4,-,-</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 6.2<br><sub>3,3,2,-,-</sub> | 7.5<br><sub>o 40% · u 60%</sub> | 2.0<br><sub>2,0,0,-,-</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.8 | 0.7 | 15.5 |
| Tarris Reed Jr. | 63% | 20.5<br><sub>9,-,-,11,9</sub> | 6.1<br><sub>0,-,-,0,0</sub> |  | 8.3<br><sub>3,-,-,6,2</sub> |  | 1.1<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.5 | 0.8 | 1.5 | 15.6 |
| Ja'Kobi Gillespie | 52% | 18.1<br><sub>3,-,-,-,-</sub> | 6.2<br><sub>0,-,-,-,-</sub> |  | 2.2<br><sub>0,-,-,-,-</sub> |  | 1.5<br><sub>0,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.6 | 9.9 |
| David Jones Garcia | 52% | 17.8<br><sub>-,-,-,1,-</sub> | 8.8<br><sub>-,-,-,0,-</sub> |  | 3.3<br><sub>-,-,-,2,-</sub> |  | 2.3<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.9 | 0.2 | 1.1 | 14.5 |
| Maliq Brown | 52% | 16.5<br><sub>-,-,-,-,-</sub> | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.5 | 0.7 | 4.0 |

</details>

<details><summary>if Victor Wembanyama plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram (LAC) | 98% | 33.8<br><sub>30,34,-,37,35</sub> | 19.8<br><sub>8,18,-,35,18</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>7,6,-,4,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>4,9,-,4,8</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>0,4,-,2,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.6 | 2.7 | 29.7 |
| Darius Garland (LAC) | 99% | 31.1<br><sub>34,33,20,32,34</sub> | 18.1<br><sub>10,28,8,16,22</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>1,2,3,2,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 6.2<br><sub>8,7,8,7,7</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>1,5,1,1,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.2 | 2.9 | 26.8 |
| Rui Hachimura (LAC) | 99% | 29.0<br><sub>33,32,-,24,30</sub> | 12.8<br><sub>19,17,-,7,16</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 5.0<br><sub>7,2,-,2,11</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>2,1,-,0,0</sub> |  | 1.6<br><sub>3,3,-,1,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.3 | 1.0 | 19.4 |
| Derrick Jones Jr. (LAC) | 99% | 26.6<br><sub>26,28,33,30,25</sub> | 9.4<br><sub>16,11,27,9,6</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>7,3,7,5,6</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>2,0,0,1,3</sub> |  | 1.0<br><sub>1,0,4,0,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.0 | 0.6 | 0.9 | 14.8 |
| Brook Lopez (LAC) | 99% | 23.3<br><sub>28,15,29,26,23</sub> | 11.1<br><sub>14,6,26,1,7</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>6,4,11,7,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>3,2,2,1,1</sub> |  | 1.3<br><sub>1,2,4,0,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.6 | 0.8 | 0.9 | 17.3 |
| Max Strus (LAC) | 99% | 22.4<br><sub>25,30,28,24,21</sub> | 6.8<br><sub>12,3,3,10,5</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>3,5,5,4,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.3<br><sub>4,4,3,5,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>4,1,1,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.6 | 0.2 | 0.9 | 12.8 |
| Kris Dunn (LAC) | 99% | 19.7<br><sub>21,24,28,21,15</sub> | 4.9<br><sub>9,2,5,5,0</sub> |  | 3.0<br><sub>2,7,2,6,3</sub> |  | 2.6<br><sub>3,1,4,2,4</sub> |  | 0.4<br><sub>1,0,0,1,0</sub> |  | 1.2 | 0.2 | 0.8 | 10.6 |
| Keaton Wagler (LAC) | 99% | 18.1<br><sub>19,15,29,17,16</sub> | 8.9<br><sub>4,9,29,9,10</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>2,2,3,1,8</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>4,1,4,1,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9<br><sub>0,1,4,0,1</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.5 | 0.1 | 1.4 | 13.6 |
| Kobe Sanders (LAC) | 88% | 14.6<br><sub>6,-,30,7,14</sub> | 5.0<br><sub>0,-,7,2,6</sub> |  | 1.7<br><sub>2,-,5,1,1</sub> |  | 1.1<br><sub>0,-,2,0,0</sub> |  | 0.6<br><sub>0,-,1,0,2</sub> |  | 0.6 | 0.1 | 0.6 | 7.8 |
| Isaiah Jackson (LAC) | 99% | 13.4<br><sub>17,17,14,22,11</sub> | 5.9<br><sub>11,10,11,10,7</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 3.8<br><sub>4,6,5,4,3</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.0<br><sub>2,0,2,1,0</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.6 | 0.7 | 10.8 |
| Baba Miller (LAC) | 66% | 11.6<br><sub>-,12,18,-,14</sub> | 5.3<br><sub>-,0,4,-,16</sub> |  | 1.8<br><sub>-,2,6,-,2</sub> |  | 1.2<br><sub>-,1,2,-,0</sub> |  | 0.2<br><sub>-,0,1,-,0</sub> |  | 0.5 | 0.2 | 0.6 | 8.3 |
| Gradey Dick (LAC) | 48% | 9.4<br><sub>-,-,11,-,-</sub> | 3.3<br><sub>-,-,2,-,-</sub> |  | 1.5<br><sub>-,-,2,-,-</sub> |  | 0.5<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.3 |
| Jalen Pickett (LAC) | 26% | 6.2<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |
| Blake Wesley (LAC) | 52% | 5.7<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.7 |
| Victor Wembanyama (SAS) | 100% | 35.7<br><sub>-,35,36,35,39</sub> | 36.4<br><sub>-,34,40,35,30</sub> |  | 13.2<br><sub>-,11,6,14,14</sub> |  | 4.3<br><sub>-,5,2,1,1</sub> |  | 2.7<br><sub>-,3,3,4,2</sub> |  | 1.3 | 3.4 | 3.3 | 53.8 |
| Stephon Castle (SAS) | 99% | 35.2<br><sub>36,-,34,32,36</sub> | 22.3<br><sub>27,-,14,20,15</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 5.9<br><sub>11,-,9,4,5</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 8.5<br><sub>8,-,4,4,5</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>5,-,3,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.4 | 3.7 | 36.7 |
| Devin Vassell (SAS) | 99% | 34.8<br><sub>36,32,32,35,32</sub> | 16.5<br><sub>17,17,7,16,13</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>4,3,2,3,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 4.1<br><sub>9,3,2,5,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>5,2,1,3,3</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.4 | 0.6 | 1.2 | 25.1 |
| Julian Champagnie (SAS) | 99% | 32.7<br><sub>35,28,21,32,30</sub> | 12.8<br><sub>27,0,6,6,5</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 5.6<br><sub>5,5,2,7,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>4,2,2,2,3</sub> |  | 2.5<br><sub>7,0,2,2,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.6 | 1.0 | 20.7 |
| Carter Bryant (SAS) | 98% | 24.8<br><sub>23,26,14,17,22</sub> | 7.4<br><sub>12,5,0,0,7</sub> |  | 4.5<br><sub>5,7,0,2,3</sub> |  | 1.6<br><sub>1,2,0,1,0</sub> |  | 1.2<br><sub>3,1,0,0,1</sub> |  | 0.5 | 0.7 | 1.0 | 13.6 |
| Harrison Barnes (SAS) | 88% | 19.4<br><sub>12,13,-,11,14</sub> | 6.5<br><sub>4,4,-,0,0</sub> |  | 2.4<br><sub>3,0,-,2,2</sub> |  | 1.4<br><sub>1,1,-,3,0</sub> |  | 0.9<br><sub>1,0,-,0,0</sub> |  | 0.4 | 0.1 | 0.5 | 10.3 |
| Luke Kornet (SAS) | 99% | 18.9<br><sub>23,13,12,-,-</sub> | 5.2<br><sub>5,4,4,-,-</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 5.5<br><sub>3,3,2,-,-</sub> | 7.5<br><sub>o 40% · u 60%</sub> | 1.7<br><sub>2,0,0,-,-</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.7 | 0.6 | 12.3 |
| Jordan McLaughlin (SAS) | 76% | 17.9<br><sub>8,12,-,11,6</sub> | 5.3<br><sub>0,4,-,8,0</sub> |  | 2.3<br><sub>1,0,-,1,1</sub> |  | 2.3<br><sub>0,1,-,0,0</sub> |  | 0.6<br><sub>0,0,-,2,0</sub> |  | 1.0 | 0.2 | 0.8 | 9.9 |
| Tarris Reed Jr. (SAS) | 63% | 13.3<br><sub>9,-,-,11,9</sub> | 3.4<br><sub>0,-,-,0,0</sub> |  | 5.2<br><sub>3,-,-,6,2</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.5 | 0.8 | 9.2 |
| Ja'Kobi Gillespie (SAS) | 52% | 11.9<br><sub>3,-,-,-,-</sub> | 3.6<br><sub>0,-,-,-,-</sub> |  | 1.5<br><sub>0,-,-,-,-</sub> |  | 1.1<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 6.2 |
| Maliq Brown (SAS) | 52% | 9.2<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 2.4 |
| David Jones Garcia (SAS) | 52% | 8.9<br><sub>-,-,-,1,-</sub> | 3.5<br><sub>-,-,-,0,-</sub> |  | 1.7<br><sub>-,-,-,2,-</sub> |  | 1.1<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.1 | 0.6 | 6.3 |

</details>

<details><summary>if Dylan Harper plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram (LAC) | 98% | 33.7<br><sub>30,34,-,37,35</sub> | 19.9<br><sub>8,18,-,35,18</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>7,6,-,4,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>4,9,-,4,8</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>0,4,-,2,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.6 | 2.7 | 29.8 |
| Darius Garland (LAC) | 99% | 31.2<br><sub>34,33,20,32,34</sub> | 18.1<br><sub>10,28,8,16,22</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>1,2,3,2,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 6.3<br><sub>8,7,8,7,7</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>1,5,1,1,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.2 | 2.9 | 26.8 |
| Rui Hachimura (LAC) | 99% | 29.0<br><sub>33,32,-,24,30</sub> | 12.9<br><sub>19,17,-,7,16</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 5.0<br><sub>7,2,-,2,11</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>2,1,-,0,0</sub> |  | 1.6<br><sub>3,3,-,1,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.3 | 1.0 | 19.4 |
| Derrick Jones Jr. (LAC) | 99% | 26.6<br><sub>26,28,33,30,25</sub> | 9.5<br><sub>16,11,27,9,6</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>7,3,7,5,6</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>2,0,0,1,3</sub> |  | 1.0<br><sub>1,0,4,0,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.0 | 0.6 | 0.9 | 14.8 |
| Brook Lopez (LAC) | 99% | 23.3<br><sub>28,15,29,26,23</sub> | 11.2<br><sub>14,6,26,1,7</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>6,4,11,7,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>3,2,2,1,1</sub> |  | 1.3<br><sub>1,2,4,0,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.6 | 0.8 | 0.9 | 17.4 |
| Max Strus (LAC) | 99% | 22.4<br><sub>25,30,28,24,21</sub> | 6.8<br><sub>12,3,3,10,5</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>3,5,5,4,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.3<br><sub>4,4,3,5,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>4,1,1,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.6 | 0.1 | 0.9 | 12.8 |
| Kris Dunn (LAC) | 99% | 19.7<br><sub>21,24,28,21,15</sub> | 4.9<br><sub>9,2,5,5,0</sub> |  | 3.1<br><sub>2,7,2,6,3</sub> |  | 2.6<br><sub>3,1,4,2,4</sub> |  | 0.4<br><sub>1,0,0,1,0</sub> |  | 1.2 | 0.2 | 0.8 | 10.6 |
| Keaton Wagler (LAC) | 99% | 18.1<br><sub>19,15,29,17,16</sub> | 8.9<br><sub>4,9,29,9,10</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>2,2,3,1,8</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>4,1,4,1,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9<br><sub>0,1,4,0,1</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.5 | 0.1 | 1.4 | 13.6 |
| Kobe Sanders (LAC) | 88% | 14.5<br><sub>6,-,30,7,14</sub> | 5.0<br><sub>0,-,7,2,6</sub> |  | 1.7<br><sub>2,-,5,1,1</sub> |  | 1.1<br><sub>0,-,2,0,0</sub> |  | 0.6<br><sub>0,-,1,0,2</sub> |  | 0.6 | 0.1 | 0.6 | 7.8 |
| Isaiah Jackson (LAC) | 99% | 13.3<br><sub>17,17,14,22,11</sub> | 5.9<br><sub>11,10,11,10,7</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 3.8<br><sub>4,6,5,4,3</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.0<br><sub>2,0,2,1,0</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.6 | 0.7 | 10.8 |
| Baba Miller (LAC) | 66% | 11.6<br><sub>-,12,18,-,14</sub> | 5.3<br><sub>-,0,4,-,16</sub> |  | 1.8<br><sub>-,2,6,-,2</sub> |  | 1.1<br><sub>-,1,2,-,0</sub> |  | 0.2<br><sub>-,0,1,-,0</sub> |  | 0.5 | 0.2 | 0.6 | 8.3 |
| Gradey Dick (LAC) | 48% | 9.4<br><sub>-,-,11,-,-</sub> | 3.4<br><sub>-,-,2,-,-</sub> |  | 1.5<br><sub>-,-,2,-,-</sub> |  | 0.5<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.4 |
| Jalen Pickett (LAC) | 26% | 6.2<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |
| Blake Wesley (LAC) | 52% | 5.8<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.7 |
| Stephon Castle (SAS) | 99% | 34.6<br><sub>36,-,34,32,36</sub> | 23.6<br><sub>27,-,14,20,15</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 6.1<br><sub>11,-,9,4,5</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 8.0<br><sub>8,-,4,4,5</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>5,-,3,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.4 | 3.9 | 37.7 |
| Devin Vassell (SAS) | 99% | 33.8<br><sub>36,32,32,35,32</sub> | 18.0<br><sub>17,17,7,16,13</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>4,3,2,3,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 4.0<br><sub>9,3,2,5,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>5,2,1,3,3</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.4 | 0.6 | 1.4 | 26.5 |
| Julian Champagnie (SAS) | 99% | 32.7<br><sub>35,28,21,32,30</sub> | 14.5<br><sub>27,0,6,6,5</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>5,5,2,7,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>4,2,2,2,3</sub> |  | 2.6<br><sub>7,0,2,2,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.6 | 1.1 | 22.9 |
| Dylan Harper (SAS) | 100% | 31.9<br><sub>-,30,36,8,32</sub> | 22.1<br><sub>-,31,31,5,11</sub> |  | 5.6<br><sub>-,4,3,1,4</sub> |  | 5.3<br><sub>-,4,4,0,7</sub> |  | 1.3<br><sub>-,0,2,0,0</sub> |  | 1.1 | 0.3 | 2.6 | 33.0 |
| Carter Bryant (SAS) | 98% | 27.9<br><sub>23,26,14,17,22</sub> | 9.4<br><sub>12,5,0,0,7</sub> |  | 5.3<br><sub>5,7,0,2,3</sub> |  | 1.9<br><sub>1,2,0,1,0</sub> |  | 1.6<br><sub>3,1,0,0,1</sub> |  | 0.6 | 0.8 | 1.2 | 16.6 |
| Harrison Barnes (SAS) | 88% | 21.3<br><sub>12,13,-,11,14</sub> | 8.0<br><sub>4,4,-,0,0</sub> |  | 2.8<br><sub>3,0,-,2,2</sub> |  | 1.6<br><sub>1,1,-,3,0</sub> |  | 1.1<br><sub>1,0,-,0,0</sub> |  | 0.6 | 0.1 | 0.7 | 12.3 |
| Luke Kornet (SAS) | 99% | 19.0<br><sub>23,13,12,-,-</sub> | 6.0<br><sub>5,4,4,-,-</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 5.7<br><sub>3,3,2,-,-</sub> | 7.5<br><sub>o 40% · u 60%</sub> | 1.7<br><sub>2,0,0,-,-</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.7 | 0.6 | 13.3 |
| Jordan McLaughlin (SAS) | 76% | 17.0<br><sub>8,12,-,11,6</sub> | 5.6<br><sub>0,4,-,8,0</sub> |  | 2.4<br><sub>1,0,-,1,1</sub> |  | 2.3<br><sub>0,1,-,0,0</sub> |  | 0.6<br><sub>0,0,-,2,0</sub> |  | 0.9 | 0.2 | 0.8 | 10.3 |
| Tarris Reed Jr. (SAS) | 63% | 14.4<br><sub>9,-,-,11,9</sub> | 4.2<br><sub>0,-,-,0,0</sub> |  | 5.9<br><sub>3,-,-,6,2</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.5 | 1.0 | 10.8 |
| Maliq Brown (SAS) | 52% | 12.0<br><sub>-,-,-,-,-</sub> | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.5 | 3.1 |
| David Jones Garcia (SAS) | 52% | 11.7<br><sub>-,-,-,1,-</sub> | 5.3<br><sub>-,-,-,0,-</sub> |  | 2.3<br><sub>-,-,-,2,-</sub> |  | 1.5<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.6 | 0.2 | 0.7 | 9.1 |
| Ja'Kobi Gillespie (SAS) | 52% | 11.4<br><sub>3,-,-,-,-</sub> | 3.8<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>0,-,-,-,-</sub> |  | 1.0<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 6.2 |

</details>

<details><summary>if Tobias Harris plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram (LAC) | 98% | 33.7<br><sub>30,34,-,37,35</sub> | 20.1<br><sub>8,18,-,35,18</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>7,6,-,4,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>4,9,-,4,8</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>0,4,-,2,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.6 | 2.7 | 30.0 |
| Darius Garland (LAC) | 99% | 31.2<br><sub>34,33,20,32,34</sub> | 18.2<br><sub>10,28,8,16,22</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>1,2,3,2,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 6.3<br><sub>8,7,8,7,7</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>1,5,1,1,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.2 | 2.9 | 26.9 |
| Rui Hachimura (LAC) | 99% | 29.0<br><sub>33,32,-,24,30</sub> | 12.9<br><sub>19,17,-,7,16</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 5.0<br><sub>7,2,-,2,11</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>2,1,-,0,0</sub> |  | 1.6<br><sub>3,3,-,1,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.3 | 1.0 | 19.4 |
| Derrick Jones Jr. (LAC) | 99% | 26.5<br><sub>26,28,33,30,25</sub> | 9.5<br><sub>16,11,27,9,6</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>7,3,7,5,6</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>2,0,0,1,3</sub> |  | 1.0<br><sub>1,0,4,0,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.0 | 0.6 | 0.9 | 14.8 |
| Brook Lopez (LAC) | 99% | 23.4<br><sub>28,15,29,26,23</sub> | 11.3<br><sub>14,6,26,1,7</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>6,4,11,7,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>3,2,2,1,1</sub> |  | 1.3<br><sub>1,2,4,0,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.6 | 0.8 | 0.9 | 17.5 |
| Max Strus (LAC) | 99% | 22.5<br><sub>25,30,28,24,21</sub> | 7.0<br><sub>12,3,3,10,5</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>3,5,5,4,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.3<br><sub>4,4,3,5,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>4,1,1,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.6 | 0.1 | 0.9 | 12.9 |
| Kris Dunn (LAC) | 99% | 19.7<br><sub>21,24,28,21,15</sub> | 4.9<br><sub>9,2,5,5,0</sub> |  | 3.1<br><sub>2,7,2,6,3</sub> |  | 2.7<br><sub>3,1,4,2,4</sub> |  | 0.4<br><sub>1,0,0,1,0</sub> |  | 1.2 | 0.2 | 0.8 | 10.7 |
| Keaton Wagler (LAC) | 99% | 18.1<br><sub>19,15,29,17,16</sub> | 8.9<br><sub>4,9,29,9,10</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>2,2,3,1,8</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>4,1,4,1,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9<br><sub>0,1,4,0,1</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.5 | 0.1 | 1.4 | 13.6 |
| Kobe Sanders (LAC) | 88% | 14.5<br><sub>6,-,30,7,14</sub> | 5.0<br><sub>0,-,7,2,6</sub> |  | 1.7<br><sub>2,-,5,1,1</sub> |  | 1.1<br><sub>0,-,2,0,0</sub> |  | 0.6<br><sub>0,-,1,0,2</sub> |  | 0.6 | 0.1 | 0.6 | 7.8 |
| Isaiah Jackson (LAC) | 99% | 13.4<br><sub>17,17,14,22,11</sub> | 6.0<br><sub>11,10,11,10,7</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 3.9<br><sub>4,6,5,4,3</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.0<br><sub>2,0,2,1,0</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.7 | 0.7 | 10.8 |
| Baba Miller (LAC) | 66% | 11.7<br><sub>-,12,18,-,14</sub> | 5.4<br><sub>-,0,4,-,16</sub> |  | 1.9<br><sub>-,2,6,-,2</sub> |  | 1.1<br><sub>-,1,2,-,0</sub> |  | 0.2<br><sub>-,0,1,-,0</sub> |  | 0.4 | 0.3 | 0.7 | 8.4 |
| Gradey Dick (LAC) | 48% | 9.4<br><sub>-,-,11,-,-</sub> | 3.4<br><sub>-,-,2,-,-</sub> |  | 1.5<br><sub>-,-,2,-,-</sub> |  | 0.5<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.3 |
| Jalen Pickett (LAC) | 26% | 6.1<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |
| Blake Wesley (LAC) | 52% | 5.8<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.7 |
| Stephon Castle (SAS) | 99% | 34.2<br><sub>36,-,34,32,36</sub> | 24.1<br><sub>27,-,14,20,15</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 6.2<br><sub>11,-,9,4,5</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 8.5<br><sub>8,-,4,4,5</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>5,-,3,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.4 | 3.9 | 38.8 |
| Devin Vassell (SAS) | 99% | 33.0<br><sub>36,32,32,35,32</sub> | 17.8<br><sub>17,17,7,16,13</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>4,3,2,3,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 4.1<br><sub>9,3,2,5,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>5,2,1,3,3</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.3 | 0.6 | 1.5 | 26.4 |
| Julian Champagnie (SAS) | 99% | 32.4<br><sub>35,28,21,32,30</sub> | 15.1<br><sub>27,0,6,6,5</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>5,5,2,7,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>4,2,2,2,3</sub> |  | 2.6<br><sub>7,0,2,2,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.6 | 1.3 | 23.6 |
| Carter Bryant (SAS) | 98% | 30.2<br><sub>23,26,14,17,22</sub> | 10.5<br><sub>12,5,0,0,7</sub> |  | 5.7<br><sub>5,7,0,2,3</sub> |  | 2.2<br><sub>1,2,0,1,0</sub> |  | 1.7<br><sub>3,1,0,0,1</sub> |  | 0.6 | 0.9 | 1.4 | 18.4 |
| Harrison Barnes (SAS) | 88% | 24.7<br><sub>12,13,-,11,14</sub> | 9.6<br><sub>4,4,-,0,0</sub> |  | 3.2<br><sub>3,0,-,2,2</sub> |  | 1.9<br><sub>1,1,-,3,0</sub> |  | 1.3<br><sub>1,0,-,0,0</sub> |  | 0.7 | 0.2 | 0.8 | 14.6 |
| Tobias Harris (SAS) | 100% | 24.5 | 14.3 | 9.5 · – | 5.2 | 3.5 | 2.0 |  | 1.1 | 0.5 | 0.9 | 0.5 | 1.2 | 21.4 |
| Jordan McLaughlin (SAS) | 76% | 22.6<br><sub>8,12,-,11,6</sub> | 7.7<br><sub>0,4,-,8,0</sub> |  | 3.1<br><sub>1,0,-,1,1</sub> |  | 3.2<br><sub>0,1,-,0,0</sub> |  | 0.9<br><sub>0,0,-,2,0</sub> |  | 1.3 | 0.2 | 1.2 | 14.0 |
| Luke Kornet (SAS) | 99% | 20.7<br><sub>23,13,12,-,-</sub> | 6.8<br><sub>5,4,4,-,-</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 6.2<br><sub>3,3,2,-,-</sub> | 7.5<br><sub>o 40% · u 60%</sub> | 1.9<br><sub>2,0,0,-,-</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.8 | 0.7 | 14.9 |
| Tarris Reed Jr. (SAS) | 63% | 20.4<br><sub>9,-,-,11,9</sub> | 5.7<br><sub>0,-,-,0,0</sub> |  | 8.3<br><sub>3,-,-,6,2</sub> |  | 1.2<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.5 | 0.8 | 1.5 | 15.1 |
| Ja'Kobi Gillespie (SAS) | 52% | 18.2<br><sub>3,-,-,-,-</sub> | 5.7<br><sub>0,-,-,-,-</sub> |  | 2.3<br><sub>0,-,-,-,-</sub> |  | 1.6<br><sub>0,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.6 | 9.6 |
| David Jones Garcia (SAS) | 52% | 17.8<br><sub>-,-,-,1,-</sub> | 8.3<br><sub>-,-,-,0,-</sub> |  | 3.3<br><sub>-,-,-,2,-</sub> |  | 2.3<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.9 | 0.2 | 1.1 | 13.9 |
| Maliq Brown (SAS) | 52% | 16.5<br><sub>-,-,-,-,-</sub> | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.6 | 0.7 | 3.9 |

</details>


### NOP @ SAC
Out: Jonathan Mogbo (SAC), Ben Simmons (SAC), Jaron Pierre Jr. (NOP)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 116.8–113.1 | NOP 60% | 1.67 / 2.50 | SAC +3.5 | 229.5 | SAC +3.5 covers 49%; o231.5 46% |
| Expected (weighted by chance each plays) | 116.9–113.5 | NOP 59% | 1.69 / 2.44 | SAC +3.5 | 230.5 | SAC +3.5 covers 50%; o231.5 48% |
| if Keegan Murray plays | 116.9–113.4 | NOP 60% | 1.68 / 2.47 | SAC +3.5 | 230.5 | SAC +3.5 covers 50%; o231.5 47% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Karlo Matkovic (NOP) | Questionable | 55% | 8.1 | 2.7 | 1.9 | 0.4 | 0.2 | 0.3 | 0.4 | 0.4 | 5.0 | small |
| Bennedict Mathurin (NOP) | Questionable | 55% | 9.6 | 4.5 | 1.6 | 0.8 | 0.3 | 0.3 | 0.1 | 0.6 | 6.9 | small |
| Keegan Murray (SAC) | Questionable | 55% | 30.4 | 11.8 | 5.4 | 1.6 | 1.4 | 0.9 | 1.0 | 1.0 | 18.7 | full tables below |

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson | 91% | 33.4<br><sub>-,38,35,32,39</sub> | 23.7<br><sub>-,34,18,29,31</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>-,12,5,9,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.8<br><sub>-,5,5,3,6</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 0.5<br><sub>-,2,0,2,1</sub> |  | 1.4 | 0.8 | 2.2 | 33.7 |
| Saddiq Bey | 99% | 29.9<br><sub>31,29,32,27,32</sub> | 15.1<br><sub>6,12,20,7,11</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>7,3,4,3,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>5,0,3,4,2</sub> |  | 2.1<br><sub>0,2,3,2,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.2 | 0.9 | 22.3 |
| Michael Porter Jr. | 96% | 29.9<br><sub>37,38,41,32,42</sub> | 16.9<br><sub>23,24,35,21,21</sub> | 19.5 · –<br><sub>o 45% · u 55%</sub> | 5.9<br><sub>7,8,6,6,13</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>3,5,2,1,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.5<br><sub>4,6,6,5,3</sub> | 3.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.3 | 1.7 | 25.0 |
| Jeremiah Fears | 99% | 29.7<br><sub>37,37,34,25,24</sub> | 16.5<br><sub>11,21,20,14,4</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>2,3,7,4,2</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.1<br><sub>5,6,10,3,2</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>1,0,0,2,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.5 | 2.4 | 25.8 |
| Jalen Green | 99% | 28.2<br><sub>-,-,-,28,31</sub> | 15.2<br><sub>-,-,-,19,12</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>-,-,-,2,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>-,-,-,1,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>-,-,-,3,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.3 | 1.9 | 22.0 |
| Herbert Jones | 99% | 24.9<br><sub>32,-,-,15,29</sub> | 6.9<br><sub>2,-,-,3,3</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>5,-,-,3,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>2,-,-,1,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9<br><sub>0,-,-,1,1</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.3 | 0.5 | 1.1 | 11.9 |
| Derik Queen | 99% | 20.7<br><sub>31,19,20,15,24</sub> | 10.8<br><sub>22,7,12,7,14</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 6.4<br><sub>12,4,10,4,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>1,3,1,2,1</sub> |  | 0.4<br><sub>2,1,0,0,0</sub> |  | 1.0 | 1.0 | 1.9 | 19.3 |
| Yves Missi | 98% | 17.6<br><sub>12,-,17,13,20</sub> | 5.0<br><sub>2,-,2,2,7</sub> | 5.5 · –<br><sub>o 45% · u 55%</sub> | 6.1<br><sub>5,-,9,5,5</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 0.9<br><sub>0,-,1,0,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.3 | 1.2 | 0.7 | 12.0 |
| Trendon Watford | 91% | 14.5<br><sub>24,22,18,18,14</sub> | 4.7<br><sub>10,7,2,3,4</sub> |  | 2.9<br><sub>3,6,4,5,0</sub> |  | 1.3<br><sub>1,2,1,2,0</sub> |  | 0.1<br><sub>0,1,0,0,0</sub> |  | 0.4 | 0.4 | 0.8 | 8.9 |
| Bryce McGowens | 66% | 10.3<br><sub>11,34,31,15,-</sub> | 4.0<br><sub>3,18,22,10,-</sub> |  | 1.2<br><sub>3,2,6,1,-</sub> |  | 0.7<br><sub>1,2,3,0,-</sub> |  | 0.3<br><sub>0,4,3,2,-</sub> |  | 0.4 | 0.2 | 0.3 | 5.9 |
| DeAndre Jordan | 35% | 9.0<br><sub>-,26,-,-,-</sub> | 2.5<br><sub>-,3,-,-,-</sub> |  | 3.7<br><sub>-,11,-,-,-</sub> |  | 0.4<br><sub>-,1,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.4 | 0.4 | 6.7 |
| Terance Mann | 52% | 7.5<br><sub>-,-,-,5,-</sub> | 1.9<br><sub>-,-,-,2,-</sub> |  | 1.0<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.6 |

</details>

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 37.1<br><sub>38,40,34,37,41</sub> | 26.3<br><sub>31,32,23,22,29</sub> | 24.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>6,2,3,3,8</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 7.3<br><sub>5,7,4,5,7</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>2,2,4,2,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.3 | 3.6 | 37.2 |
| De'Andre Hunter | 96% | 34.6<br><sub>30,36,35,37,37</sub> | 16.1<br><sub>4,7,9,26,25</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>3,1,2,10,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>1,3,2,4,1</sub> |  | 2.0<br><sub>0,0,1,3,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.3 | 1.7 | 23.6 |
| Domantas Sabonis | 99% | 30.9<br><sub>31,16,33,30,29</sub> | 15.2<br><sub>14,6,21,8,5</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 13.2<br><sub>19,7,11,13,13</sub> | 11.5<br><sub>o 53% · u 47%</sub> | 5.2<br><sub>3,2,6,4,1</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.3 | 2.5 | 33.5 |
| Zach LaVine | 88% | 29.5<br><sub>-,-,-,-,-</sub> | 17.8<br><sub>-,-,-,-,-</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 2.6<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.3 | 2.0 | 23.5 |
| Precious Achiuwa | 99% | 21.8<br><sub>20,35,7,30,20</sub> | 9.4<br><sub>18,14,2,9,9</sub> |  | 6.1<br><sub>4,8,2,5,7</sub> |  | 1.4<br><sub>1,4,0,2,1</sub> |  | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.0 | 16.9 |
| Maxime Raynaud | 98% | 18.3<br><sub>-,-,11,15,19</sub> | 9.5<br><sub>-,-,6,4,11</sub> |  | 5.3<br><sub>-,-,2,2,3</sub> |  | 1.4<br><sub>-,-,2,5,2</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.4 | 1.0 | 16.1 |
| Leaky Black | 97% | 16.7<br><sub>19,9,22,16,15</sub> | 4.0<br><sub>0,2,9,4,2</sub> |  | 2.8<br><sub>5,2,4,1,2</sub> |  | 1.2<br><sub>1,1,2,0,0</sub> |  | 0.4<br><sub>0,0,1,0,0</sub> |  | 1.1 | 0.5 | 0.4 | 8.0 |
| Malik Monk | 63% | 15.8<br><sub>27,-,-,-,12</sub> | 8.4<br><sub>15,-,-,-,4</sub> |  | 1.4<br><sub>3,-,-,-,1</sub> |  | 2.8<br><sub>1,-,-,-,1</sub> |  | 1.0<br><sub>3,-,-,-,0</sub> |  | 0.5 | 0.3 | 1.2 | 12.6 |
| Gabe Vincent | 88% | 14.3<br><sub>13,14,14,15,17</sub> | 5.6<br><sub>3,12,6,9,0</sub> |  | 1.1<br><sub>1,1,0,0,0</sub> |  | 1.4<br><sub>0,0,1,5,3</sub> |  | 0.9<br><sub>1,3,2,1,0</sub> |  | 0.5 | 0.1 | 0.7 | 8.2 |
| Emanuel Sharp | 99% | 14.0<br><sub>28,12,29,9,11</sub> | 4.9<br><sub>9,6,17,0,9</sub> |  | 1.1<br><sub>2,0,4,1,1</sub> |  | 0.8<br><sub>2,0,1,0,0</sub> |  | 0.7<br><sub>2,2,3,0,1</sub> |  | 0.6 | 0.2 | 0.6 | 6.8 |
| Dylan Cardwell | 76% | 11.2<br><sub>16,30,6,3,-</sub> | 3.1<br><sub>2,10,0,0,-</sub> |  | 4.3<br><sub>4,10,1,1,-</sub> |  | 0.7<br><sub>0,0,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.4 | 0.9 | 0.5 | 8.0 |
| Daeqwon Plowden | 58% | 9.7<br><sub>-,14,19,13,-</sub> | 3.6<br><sub>-,2,2,3,-</sub> |  | 1.1<br><sub>-,1,3,1,-</sub> |  | 0.5<br><sub>-,1,1,0,-</sub> |  | 0.5<br><sub>-,0,0,1,-</sub> |  | 0.3 | 0.1 | 0.3 | 5.2 |
| Alex Karaban | 47% | 6.6<br><sub>-,-,-,-,-</sub> | 1.1<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.5 |

</details>

<details><summary>if Keegan Murray plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson (NOP) | 91% | 33.4<br><sub>-,38,35,32,39</sub> | 23.7<br><sub>-,34,18,29,31</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>-,12,5,9,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.8<br><sub>-,5,5,3,6</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 0.5<br><sub>-,2,0,2,1</sub> |  | 1.4 | 0.8 | 2.2 | 33.7 |
| Saddiq Bey (NOP) | 99% | 29.9<br><sub>31,29,32,27,32</sub> | 15.1<br><sub>6,12,20,7,11</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>7,3,4,3,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>5,0,3,4,2</sub> |  | 2.1<br><sub>0,2,3,2,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.2 | 0.9 | 22.3 |
| Michael Porter Jr. (NOP) | 96% | 29.9<br><sub>37,38,41,32,42</sub> | 17.0<br><sub>23,24,35,21,21</sub> | 19.5 · –<br><sub>o 45% · u 55%</sub> | 6.0<br><sub>7,8,6,6,13</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>3,5,2,1,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.5<br><sub>4,6,6,5,3</sub> | 3.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.3 | 1.7 | 25.1 |
| Jeremiah Fears (NOP) | 99% | 29.7<br><sub>37,37,34,25,24</sub> | 16.6<br><sub>11,21,20,14,4</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>2,3,7,4,2</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.1<br><sub>5,6,10,3,2</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>1,0,0,2,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.5 | 2.4 | 25.8 |
| Jalen Green (NOP) | 99% | 28.1<br><sub>-,-,-,28,31</sub> | 15.1<br><sub>-,-,-,19,12</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>-,-,-,2,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>-,-,-,1,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>-,-,-,3,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.3 | 1.9 | 21.9 |
| Herbert Jones (NOP) | 99% | 24.8<br><sub>32,-,-,15,29</sub> | 6.9<br><sub>2,-,-,3,3</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>5,-,-,3,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>2,-,-,1,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9<br><sub>0,-,-,1,1</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.3 | 0.4 | 1.1 | 11.9 |
| Derik Queen (NOP) | 99% | 20.7<br><sub>31,19,20,15,24</sub> | 10.7<br><sub>22,7,12,7,14</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 6.4<br><sub>12,4,10,4,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>1,3,1,2,1</sub> |  | 0.4<br><sub>2,1,0,0,0</sub> |  | 1.0 | 1.0 | 1.9 | 19.3 |
| Yves Missi (NOP) | 98% | 17.6<br><sub>12,-,17,13,20</sub> | 5.0<br><sub>2,-,2,2,7</sub> | 5.5 · –<br><sub>o 45% · u 55%</sub> | 6.2<br><sub>5,-,9,5,5</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 0.9<br><sub>0,-,1,0,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.4 | 1.2 | 0.7 | 12.1 |
| Trendon Watford (NOP) | 91% | 14.7<br><sub>24,22,18,18,14</sub> | 4.8<br><sub>10,7,2,3,4</sub> |  | 2.9<br><sub>3,6,4,5,0</sub> |  | 1.3<br><sub>1,2,1,2,0</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.5 | 0.4 | 0.8 | 9.0 |
| Bryce McGowens (NOP) | 66% | 10.2<br><sub>11,34,31,15,-</sub> | 4.0<br><sub>3,18,22,10,-</sub> |  | 1.2<br><sub>3,2,6,1,-</sub> |  | 0.7<br><sub>1,2,3,0,-</sub> |  | 0.3<br><sub>0,4,3,2,-</sub> |  | 0.4 | 0.2 | 0.3 | 5.8 |
| DeAndre Jordan (NOP) | 35% | 9.1<br><sub>-,26,-,-,-</sub> | 2.5<br><sub>-,3,-,-,-</sub> |  | 3.7<br><sub>-,11,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.4 | 0.4 | 6.7 |
| Terance Mann (NOP) | 52% | 7.6<br><sub>-,-,-,5,-</sub> | 2.0<br><sub>-,-,-,2,-</sub> |  | 1.0<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.6 |
| Darius Acuff Jr. (SAC) | 99% | 34.4<br><sub>38,40,34,37,41</sub> | 24.7<br><sub>31,32,23,22,29</sub> | 24.5 · –<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>6,2,3,3,8</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 6.7<br><sub>5,7,4,5,7</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>2,2,4,2,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.3 | 3.1 | 34.8 |
| De'Andre Hunter (SAC) | 96% | 31.5<br><sub>30,36,35,37,37</sub> | 14.3<br><sub>4,7,9,26,25</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>3,1,2,10,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>1,3,2,4,1</sub> |  | 1.7<br><sub>0,0,1,3,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.2 | 1.6 | 21.1 |
| Keegan Murray (SAC) | 100% | 30.4<br><sub>18,34,30,36,38</sub> | 11.8<br><sub>2,14,6,17,15</sub> | 13.5 · – | 5.4<br><sub>2,7,5,6,9</sub> | 5.5 | 1.6<br><sub>0,1,3,2,2</sub> |  | 1.4<br><sub>0,1,0,5,2</sub> | 1.5 | 0.9 | 1.0 | 1.0 | 18.7 |
| Domantas Sabonis (SAC) | 99% | 27.9<br><sub>31,16,33,30,29</sub> | 13.6<br><sub>14,6,21,8,5</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 11.8<br><sub>19,7,11,13,13</sub> | 11.5<br><sub>o 53% · u 47%</sub> | 4.6<br><sub>3,2,6,4,1</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.3 | 2.3 | 29.9 |
| Zach LaVine (SAC) | 88% | 26.7<br><sub>-,-,-,-,-</sub> | 15.6<br><sub>-,-,-,-,-</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 2.1<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.3 | 1.9 | 20.7 |
| Precious Achiuwa (SAC) | 99% | 19.1<br><sub>20,35,7,30,20</sub> | 8.5<br><sub>18,14,2,9,9</sub> |  | 5.4<br><sub>4,8,2,5,7</sub> |  | 1.2<br><sub>1,4,0,2,1</sub> |  | 0.2<br><sub>1,0,0,0,0</sub> |  | 0.8 | 0.7 | 0.9 | 15.0 |
| Maxime Raynaud (SAC) | 98% | 17.0<br><sub>-,-,11,15,19</sub> | 8.9<br><sub>-,-,6,4,11</sub> |  | 4.8<br><sub>-,-,2,2,3</sub> |  | 1.3<br><sub>-,-,2,5,2</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.4 | 1.0 | 15.0 |
| Malik Monk (SAC) | 63% | 13.8<br><sub>27,-,-,-,12</sub> | 7.2<br><sub>15,-,-,-,4</sub> |  | 1.3<br><sub>3,-,-,-,1</sub> |  | 2.5<br><sub>1,-,-,-,1</sub> |  | 0.9<br><sub>3,-,-,-,0</sub> |  | 0.4 | 0.2 | 1.1 | 11.1 |
| Leaky Black (SAC) | 97% | 13.7<br><sub>19,9,22,16,15</sub> | 3.4<br><sub>0,2,9,4,2</sub> |  | 2.4<br><sub>5,2,4,1,2</sub> |  | 1.0<br><sub>1,1,2,0,0</sub> |  | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.8 | 0.4 | 0.4 | 6.8 |
| Gabe Vincent (SAC) | 88% | 12.3<br><sub>13,14,14,15,17</sub> | 4.9<br><sub>3,12,6,9,0</sub> |  | 1.0<br><sub>1,1,0,0,0</sub> |  | 1.3<br><sub>0,0,1,5,3</sub> |  | 0.7<br><sub>1,3,2,1,0</sub> |  | 0.5 | 0.1 | 0.6 | 7.2 |
| Emanuel Sharp (SAC) | 99% | 11.6<br><sub>28,12,29,9,11</sub> | 4.1<br><sub>9,6,17,0,9</sub> |  | 1.0<br><sub>2,0,4,1,1</sub> |  | 0.7<br><sub>2,0,1,0,0</sub> |  | 0.5<br><sub>2,2,3,0,1</sub> |  | 0.5 | 0.1 | 0.5 | 5.7 |
| Dylan Cardwell (SAC) | 76% | 8.1<br><sub>16,30,6,3,-</sub> | 2.4<br><sub>2,10,0,0,-</sub> |  | 3.1<br><sub>4,10,1,1,-</sub> |  | 0.5<br><sub>0,0,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.7 | 0.4 | 6.1 |
| Daeqwon Plowden (SAC) | 58% | 8.0<br><sub>-,14,19,13,-</sub> | 3.4<br><sub>-,2,2,3,-</sub> |  | 0.9<br><sub>-,1,3,1,-</sub> |  | 0.4<br><sub>-,1,1,0,-</sub> |  | 0.4<br><sub>-,0,0,1,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.7 |
| Alex Karaban (SAC) | 47% | 6.1<br><sub>-,-,-,-,-</sub> | 1.1<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.4 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-13/`._
