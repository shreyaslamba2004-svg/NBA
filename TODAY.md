# NBA model · Sun 13 Dec 2026 (US date)

Updated **Sun 13 Dec, 08:36 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-13/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| LAC @ SAS | player minutes | Carter Bryant projected 30 min; most in his last 10 games is 26 | minutes 30 vs 14 this season; teammates out: Fox, Johnson (~53 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum PTS over 44.5 (45+) | BOS @ BKN | draftkings | 22.00 | 17.54 | 9.33 | 10.7% | 4.2% | 5.7% | +25.3% | +135.7% | 0.3% |
| Kevin Durant PA over 39.5 (40+) | HOU @ CHI | draftkings | 18.80 | 15.02 | 7.99 | 12.5% | 5.0% | 6.7% | +25.2% | +135.4% | 0.4% |
| Jayson Tatum PA over 49.5 (50+) | BOS @ BKN | draftkings | 16.40 | 13.26 | 7.18 | 13.9% | 5.7% | 7.5% | +23.7% | +128.3% | 0.4% |
| Kevin Durant PTS over 34.5 (35+) | HOU @ CHI | draftkings | 18.60 | 15.27 | 8.44 | 11.8% | 5.0% | 6.6% | +21.9% | +120.3% | 0.3% |
| Jayson Tatum PA over 54.5 (55+) | BOS @ BKN | draftkings | 27.00 | 22.27 | 12.39 | 8.1% | 3.5% | 4.5% | +21.3% | +117.8% | 0.2% |
| Jayson Tatum PR over 54.5 (55+) | BOS @ BKN | draftkings | 20.00 | 16.78 | 9.59 | 10.4% | 4.7% | 6.0% | +19.2% | +108.5% | 0.2% |
| Kevin Durant PRA over 44.5 (45+) | HOU @ CHI | draftkings | 14.80 | 12.42 | 7.10 | 14.1% | 6.3% | 8.1% | +19.2% | +108.4% | 0.4% |
| Shai Gilgeous-Alexander AST over 9.5 (10+) | TOR @ OKC | draftkings | 13.80 | 11.64 | 6.71 | 14.9% | 6.8% | 8.6% | +18.6% | +105.7% | 0.4% |
| Andrew Nembhard AST over 11.5 (12+) | DET @ IND | draftkings | 18.00 | 15.41 | 9.10 | 11.0% | 5.2% | 6.5% | +16.9% | +97.9% | 0.2% |
| Kevin Durant PA over 34.5 (35+) | HOU @ CHI | draftkings | 8.30 | 7.19 | 4.34 | 23.0% | 11.3% | 13.9% | +15.3% | +91.2% | 0.5% |
| Pascal Siakam PTS over 34.5 (35+) | DET @ IND | draftkings | 19.20 | 16.86 | 10.41 | 9.6% | 4.9% | 5.9% | +13.9% | +84.5% | 0.2% |
| Kevin Durant PTS over 29.5 (30+) | HOU @ CHI | draftkings | 7.70 | 6.92 | 4.45 | 22.5% | 12.1% | 14.4% | +11.3% | +73.0% | 0.4% |
| Kevin Durant PRA over 39.5 (40+) | HOU @ CHI | draftkings | 6.88 | 6.19 | 4.00 | 25.0% | 13.6% | 16.2% | +11.1% | +72.1% | 0.5% |
| RJ Barrett REB over 9.5 (10+) | TOR @ OKC | draftkings | 16.80 | 15.24 | 9.99 | 10.0% | 5.6% | 6.6% | +10.2% | +68.1% | 0.2% |
| Daniss Jenkins AST over 7.5 (8+) | DET @ IND | draftkings | 8.70 | 7.93 | 5.24 | 19.1% | 10.7% | 12.6% | +9.7% | +66.1% | 0.3% |
| Shai Gilgeous-Alexander AST over 7.5 (8+) | TOR @ OKC | draftkings | 4.92 | 4.48 | 2.96 | 33.7% | 19.0% | 22.3% | +9.7% | +66.0% | 0.6% |
| Kevin Huerter PA over 24.5 (25+) | DET @ IND | draftkings | 12.40 | 11.42 | 7.70 | 13.0% | 7.5% | 8.8% | +8.6% | +61.1% | 0.2% |
| Kevin Durant AST over 7.5 (8+) | HOU @ CHI | draftkings | 13.80 | 12.74 | 8.62 | 11.6% | 6.8% | 7.8% | +8.4% | +60.0% | 0.2% |
| Mikel Brown Jr. AST over 7.5 (8+) | BOS @ BKN | draftkings | 15.00 | 13.95 | 9.61 | 10.4% | 6.2% | 7.2% | +7.5% | +56.1% | 0.1% |
| RJ Barrett PRA over 44.5 (45+) | TOR @ OKC | draftkings | 24.00 | 22.37 | 15.50 | 6.5% | 3.9% | 4.5% | +7.2% | +54.9% | 0.1% |
| Daniss Jenkins AST over 9.5 (10+) | DET @ IND | draftkings | 23.00 | 21.55 | 15.05 | 6.6% | 4.1% | 4.6% | +6.8% | +52.8% | 0.1% |
| Pascal Siakam PTS over 29.5 (30+) | DET @ IND | draftkings | 8.00 | 7.50 | 5.25 | 19.1% | 11.7% | 13.3% | +6.7% | +52.4% | 0.2% |
| Day'Ron Sharpe AST over 7.5 (8+) | BOS @ BKN | draftkings | 15.80 | 14.81 | 10.38 | 9.6% | 5.9% | 6.8% | +6.6% | +52.2% | 0.1% |
| Kevin Huerter PTS over 19.5 (20+) | DET @ IND | draftkings | 10.90 | 10.27 | 7.26 | 13.8% | 8.6% | 9.7% | +6.2% | +50.2% | 0.2% |
| Kevin Huerter PRA over 24.5 (25+) | DET @ IND | draftkings | 5.09 | 4.80 | 3.41 | 29.3% | 18.4% | 20.8% | +6.0% | +49.4% | 0.4% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Luke Kornet PTS under 7.5 | LAC @ SAS | draftkings | 1.98 | Victor Wembanyama | 57.5% | 79.0% | +6.5% |
| Andrew Nembhard AST over 7.5 (8+) | DET @ IND | draftkings | 3.32 | Tyrese Haliburton | 49.7% | 40.8% | +6.0% |
| Luke Kornet PR under 14.5 | LAC @ SAS | draftkings | 1.93 | Victor Wembanyama | 60.3% | 79.3% | +5.8% |
| Luke Kornet PRA under 16.5 | LAC @ SAS | draftkings | 1.91 | Victor Wembanyama | 59.4% | 78.6% | +5.4% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Isaiah Jackson REB under 5.5 | LAC @ SAS | draftkings | 2.04 | 1.91 | 1.32 | 75.6% | 45.8% | 52.5% | +7.1% | +54.2% | 1.7% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| BOS @ BKN | Mon 14 Dec 07:00 | 113.3–101.6 | BOS 80% | 1.25 / 4.93 | BKN +11.5 | 214.5 | BKN +8.5 covers 41%; o212.5 55% |
| TOR @ OKC | Mon 14 Dec 07:30 | 109.9–114.0 | TOR 39% | 2.57 / 1.64 | OKC -4.5 | 223.5 | OKC -4.5 covers 49%; o223.5 51% |
| DET @ IND | Mon 14 Dec 09:00 | 111.8–110.0 | DET 55% | 1.82 / 2.23 | IND +2.5 | 221.5 | IND -1.5 covers 42%; o218.5 57% |
| HOU @ CHI | Mon 14 Dec 10:00 | 121.1–112.5 | HOU 73% | 1.37 / 3.67 | CHI +8.5 | 233.5 | CHI +10.5 covers 55%; o226.5 65% |
| LAC @ SAS | Mon 14 Dec 11:00 | 106.8–111.2 | LAC 37% | 2.67 / 1.60 | SAS -4.5 | 217.5 | SAS -6.5 covers 44%; o221.5 42% |
| NOP @ SAC | Mon 14 Dec 13:00 | 116.8–113.1 | NOP 60% | 1.67 / 2.50 | SAC +3.5 | 229.5 | SAC +4.5 covers 52%; o231.5 46% |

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
| Paul George (BOS) | Questionable | 55% | 33.4 | 19.9 | 5.2 | 3.9 | 2.8 | 1.9 | 0.4 | 2.4 | 28.9 | full tables below |

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 36.9<br><sub>33,38,37,37,41</sub> | 31.6<br><sub>22,17,27,33,14</sub> | 26.5 · –<br><sub>o 50% · u 50%</sub> | 8.8<br><sub>7,11,6,10,18</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 6.8<br><sub>10,7,6,3,7</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>2,0,4,7,0</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.3 | 0.6 | 3.5 | 47.1 |
| Derrick White | 96% | 33.0<br><sub>28,28,34,32,36</sub> | 16.4<br><sub>12,18,12,16,19</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>2,2,6,1,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 5.2<br><sub>8,4,8,5,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>2,4,2,2,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.8 | 1.5 | 25.5 |
| Payton Pritchard | 99% | 31.7<br><sub>27,26,33,33,27</sub> | 17.5<br><sub>17,16,23,20,7</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>1,3,1,2,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 5.0<br><sub>2,5,5,5,2</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>4,2,1,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.1 | 1.5 | 25.9 |
| Mitchell Robinson | 99% | 26.3<br><sub>20,18,22,21,26</sub> | 7.5<br><sub>5,2,4,7,6</sub> |  | 9.3<br><sub>8,5,5,15,6</sub> |  | 0.9<br><sub>0,1,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.2 | 1.3 | 1.1 | 17.7 |
| Baylor Scheierman | 99% | 25.4<br><sub>21,16,16,19,28</sub> | 8.6<br><sub>19,2,4,2,14</sub> |  | 5.2<br><sub>6,3,5,2,10</sub> |  | 2.2<br><sub>3,0,3,2,2</sub> |  | 1.4<br><sub>3,0,0,0,4</sub> |  | 1.0 | 0.1 | 1.0 | 16.0 |
| Sam Hauser | 99% | 23.3<br><sub>14,19,15,13,13</sub> | 8.8<br><sub>6,9,2,3,2</sub> |  | 3.4<br><sub>3,1,2,2,3</sub> |  | 1.3<br><sub>2,1,0,1,0</sub> |  | 1.7<br><sub>2,3,0,1,0</sub> |  | 0.6 | 0.2 | 0.4 | 13.5 |
| Hugo Gonzalez | 76% | 16.4<br><sub>30,10,7,12,-</sub> | 5.1<br><sub>6,3,0,11,-</sub> |  | 3.3<br><sub>7,1,0,1,-</sub> |  | 0.9<br><sub>4,2,0,0,-</sub> |  | 0.5<br><sub>1,1,0,2,-</sub> |  | 0.7 | 0.4 | 0.7 | 9.3 |
| Jordan Walsh | 88% | 16.4<br><sub>17,18,19,13,9</sub> | 5.3<br><sub>17,2,17,2,3</sub> |  | 3.2<br><sub>3,5,5,0,0</sub> |  | 0.7<br><sub>0,0,0,0,1</sub> |  | 0.6<br><sub>2,0,3,0,1</sub> |  | 0.6 | 0.3 | 0.4 | 9.2 |
| Luka Garza | 64% | 16.0<br><sub>7,6,4,-,-</sub> | 7.0<br><sub>2,0,2,-,-</sub> |  | 3.4<br><sub>1,0,0,-,-</sub> |  | 1.0<br><sub>0,0,0,-,-</sub> |  | 0.7<br><sub>0,0,0,-,-</sub> |  | 0.4 | 0.4 | 0.7 | 11.5 |
| Devin Carter | 52% | 13.2<br><sub>-,-,-,-,-</sub> | 5.3<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.2 | 0.9 | 9.3 |
| Mike Conley | 48% | 12.8<br><sub>11,5,-,-,-</sub> | 4.6<br><sub>5,3,-,-,-</sub> |  | 1.5<br><sub>0,1,-,-,-</sub> |  | 1.9<br><sub>5,1,-,-,-</sub> |  | 0.7<br><sub>1,1,-,-,-</sub> |  | 0.7 | 0.1 | 0.5 | 8.1 |
| Chris Cenac Jr. | 38% | 12.6<br><sub>-,-,-,-,-</sub> | 4.5<br><sub>-,-,-,-,-</sub> |  | 3.3<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.8 | 8.5 |
| Ron Harper Jr. | 52% | 11.6<br><sub>11,-,1,-,-</sub> | 4.5<br><sub>2,-,0,-,-</sub> |  | 1.5<br><sub>0,-,0,-,-</sub> |  | 0.6<br><sub>0,-,0,-,-</sub> |  | 0.6<br><sub>0,-,0,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 6.7 |
| Dillon Mitchell | 35% | 9.0<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 1.1 |
| Amari Williams | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.5 | 0.6 | 5.3 |

</details>

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 35.3<br><sub>35,35,37,31,42</sub> | 20.2<br><sub>28,20,18,24,32</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>6,6,5,8,6</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 4.8<br><sub>3,4,7,4,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>3,4,0,2,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.2 | 3.5 | 31.6 |
| Trey Murphy III | 99% | 30.7<br><sub>35,-,35,30,34</sub> | 15.2<br><sub>30,-,21,12,22</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>5,-,6,2,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>3,-,3,2,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>4,-,3,1,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.2 | 0.4 | 1.7 | 22.6 |
| Mikel Brown Jr. | 99% | 29.2<br><sub>26,31,29,29,34</sub> | 13.9<br><sub>9,9,24,12,29</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>0,2,6,1,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 4.5<br><sub>5,6,3,3,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>1,1,5,2,5</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.2 | 2.1 | 20.8 |
| Day'Ron Sharpe | 99% | 27.7<br><sub>29,28,28,28,34</sub> | 9.8<br><sub>19,15,8,4,2</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 8.6<br><sub>12,6,3,9,13</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>5,0,8,5,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 0.4<br><sub>1,0,0,0,0</sub> |  | 1.1 | 0.9 | 1.8 | 22.7 |
| Danny Wolf | 96% | 26.8<br><sub>24,25,27,26,33</sub> | 9.9<br><sub>3,3,11,22,21</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 6.2<br><sub>2,6,11,10,12</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>1,2,1,4,5</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.6<br><sub>1,1,2,6,6</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.5 | 0.6 | 1.4 | 18.6 |
| Noah Clowney | 99% | 26.2<br><sub>24,21,27,27,31</sub> | 9.5<br><sub>8,15,12,9,9</sub> |  | 4.2<br><sub>4,2,6,4,3</sub> |  | 1.5<br><sub>2,2,2,1,1</sub> |  | 1.5<br><sub>2,4,2,0,2</sub> |  | 0.6 | 0.6 | 1.1 | 15.2 |
| Jordan Poole | 96% | 22.8<br><sub>24,19,19,21,17</sub> | 11.6<br><sub>23,10,6,13,8</sub> |  | 2.0<br><sub>1,2,0,1,3</sub> |  | 3.1<br><sub>0,3,2,3,3</sub> |  | 1.8<br><sub>3,2,1,3,1</sub> |  | 0.7 | 0.3 | 1.4 | 16.7 |
| Egor Demin | 99% | 20.7<br><sub>22,20,18,20,17</sub> | 8.2<br><sub>16,9,3,6,5</sub> |  | 2.2<br><sub>2,2,1,3,0</sub> |  | 2.9<br><sub>3,3,6,3,2</sub> |  | 1.4<br><sub>4,1,1,0,0</sub> |  | 0.6 | 0.3 | 1.6 | 13.4 |
| Keon Ellis | 98% | 19.1<br><sub>24,21,24,18,16</sub> | 4.9<br><sub>6,4,8,9,0</sub> |  | 1.9<br><sub>4,1,4,0,4</sub> |  | 1.3<br><sub>4,1,2,0,1</sub> |  | 0.7<br><sub>1,1,2,1,0</sub> |  | 0.8 | 0.4 | 0.6 | 8.2 |
| Chaney Johnson | 52% | 10.1<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 5.2 |
| Josh Minott | 48% | 8.5<br><sub>-,-,-,5,-</sub> | 3.5<br><sub>-,-,-,0,-</sub> |  | 1.5<br><sub>-,-,-,1,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.5 |
| Tyler Bilodeau | 67% | 7.2<br><sub>-,-,-,5,1</sub> | 2.3<br><sub>-,-,-,3,0</sub> |  | 1.4<br><sub>-,-,-,2,0</sub> |  | 0.5<br><sub>-,-,-,0,0</sub> |  | 0.2<br><sub>-,-,-,1,0</sub> |  | 0.1 | 0.2 | 0.2 | 4.2 |

</details>

<details><summary>if Neemias Queta plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle (BKN) | 99% | 35.3<br><sub>35,35,37,31,42</sub> | 20.2<br><sub>28,20,18,24,32</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 6.6<br><sub>6,6,5,8,6</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 4.8<br><sub>3,4,7,4,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>3,4,0,2,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.2 | 3.5 | 31.6 |
| Trey Murphy III (BKN) | 99% | 30.6<br><sub>35,-,35,30,34</sub> | 15.1<br><sub>30,-,21,12,22</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>5,-,6,2,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>3,-,3,2,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>4,-,3,1,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.2 | 0.4 | 1.7 | 22.6 |
| Mikel Brown Jr. (BKN) | 99% | 29.2<br><sub>26,31,29,29,34</sub> | 13.9<br><sub>9,9,24,12,29</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>0,2,6,1,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 4.4<br><sub>5,6,3,3,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>1,1,5,2,5</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.2 | 2.1 | 20.7 |
| Day'Ron Sharpe (BKN) | 99% | 27.7<br><sub>29,28,28,28,34</sub> | 9.7<br><sub>19,15,8,4,2</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 8.6<br><sub>12,6,3,9,13</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>5,0,8,5,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 0.4<br><sub>1,0,0,0,0</sub> |  | 1.1 | 0.9 | 1.7 | 22.6 |
| Danny Wolf (BKN) | 96% | 26.8<br><sub>24,25,27,26,33</sub> | 9.9<br><sub>3,3,11,22,21</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 6.2<br><sub>2,6,11,10,12</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>1,2,1,4,5</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.6<br><sub>1,1,2,6,6</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.5 | 0.6 | 1.5 | 18.6 |
| Noah Clowney (BKN) | 99% | 26.2<br><sub>24,21,27,27,31</sub> | 9.5<br><sub>8,15,12,9,9</sub> |  | 4.2<br><sub>4,2,6,4,3</sub> |  | 1.5<br><sub>2,2,2,1,1</sub> |  | 1.5<br><sub>2,4,2,0,2</sub> |  | 0.6 | 0.7 | 1.1 | 15.3 |
| Jordan Poole (BKN) | 96% | 22.8<br><sub>24,19,19,21,17</sub> | 11.6<br><sub>23,10,6,13,8</sub> |  | 2.0<br><sub>1,2,0,1,3</sub> |  | 3.1<br><sub>0,3,2,3,3</sub> |  | 1.8<br><sub>3,2,1,3,1</sub> |  | 0.7 | 0.3 | 1.4 | 16.7 |
| Egor Demin (BKN) | 99% | 20.8<br><sub>22,20,18,20,17</sub> | 8.2<br><sub>16,9,3,6,5</sub> |  | 2.2<br><sub>2,2,1,3,0</sub> |  | 3.0<br><sub>3,3,6,3,2</sub> |  | 1.4<br><sub>4,1,1,0,0</sub> |  | 0.6 | 0.3 | 1.6 | 13.4 |
| Keon Ellis (BKN) | 98% | 19.0<br><sub>24,21,24,18,16</sub> | 4.9<br><sub>6,4,8,9,0</sub> |  | 1.9<br><sub>4,1,4,0,4</sub> |  | 1.3<br><sub>4,1,2,0,1</sub> |  | 0.7<br><sub>1,1,2,1,0</sub> |  | 0.8 | 0.4 | 0.6 | 8.1 |
| Chaney Johnson (BKN) | 52% | 9.9<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 5.2 |
| Josh Minott (BKN) | 48% | 8.5<br><sub>-,-,-,5,-</sub> | 3.5<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,1,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.4 |
| Tyler Bilodeau (BKN) | 67% | 7.1<br><sub>-,-,-,5,1</sub> | 2.2<br><sub>-,-,-,3,0</sub> |  | 1.4<br><sub>-,-,-,2,0</sub> |  | 0.5<br><sub>-,-,-,0,0</sub> |  | 0.2<br><sub>-,-,-,1,0</sub> |  | 0.1 | 0.2 | 0.2 | 4.1 |
| Jayson Tatum (BOS) | 99% | 37.1<br><sub>33,38,37,37,41</sub> | 31.0<br><sub>22,17,27,33,14</sub> | 26.5 · –<br><sub>o 50% · u 50%</sub> | 8.4<br><sub>7,11,6,10,18</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 6.7<br><sub>10,7,6,3,7</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>2,0,4,7,0</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.3 | 0.6 | 3.4 | 46.1 |
| Derrick White (BOS) | 96% | 32.8<br><sub>28,28,34,32,36</sub> | 15.3<br><sub>12,18,12,16,19</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>2,2,6,1,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 5.0<br><sub>8,4,8,5,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>2,4,2,2,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.8 | 1.5 | 24.0 |
| Payton Pritchard (BOS) | 99% | 30.7<br><sub>27,26,33,33,27</sub> | 15.9<br><sub>17,16,23,20,7</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>1,3,1,2,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 4.7<br><sub>2,5,5,5,2</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>4,2,1,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.7 | 0.1 | 1.5 | 23.9 |
| Neemias Queta (BOS) | 100% | 25.8<br><sub>21,24,19,27,22</sub> | 11.6<br><sub>12,12,10,8,7</sub> |  | 8.1<br><sub>5,5,6,6,5</sub> |  | 2.0<br><sub>2,0,2,3,3</sub> |  | 0.2<br><sub>0,0,1,1,1</sub> |  | 0.7 | 1.1 | 1.6 | 21.7 |
| Mitchell Robinson (BOS) | 99% | 22.7<br><sub>20,18,22,21,26</sub> | 6.6<br><sub>5,2,4,7,6</sub> |  | 7.9<br><sub>8,5,5,15,6</sub> |  | 0.8<br><sub>0,1,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.1 | 0.9 | 15.3 |
| Baylor Scheierman (BOS) | 99% | 22.6<br><sub>21,16,16,19,28</sub> | 7.4<br><sub>19,2,4,2,14</sub> |  | 4.4<br><sub>6,3,5,2,10</sub> |  | 1.9<br><sub>3,0,3,2,2</sub> |  | 1.1<br><sub>3,0,0,0,4</sub> |  | 0.9 | 0.1 | 0.9 | 13.7 |
| Sam Hauser (BOS) | 99% | 20.6<br><sub>14,19,15,13,13</sub> | 7.5<br><sub>6,9,2,3,2</sub> |  | 3.0<br><sub>3,1,2,2,3</sub> |  | 1.1<br><sub>2,1,0,1,0</sub> |  | 1.4<br><sub>2,3,0,1,0</sub> |  | 0.6 | 0.2 | 0.4 | 11.6 |
| Jordan Walsh (BOS) | 88% | 14.2<br><sub>17,18,19,13,9</sub> | 4.4<br><sub>17,2,17,2,3</sub> |  | 2.7<br><sub>3,5,5,0,0</sub> |  | 0.6<br><sub>0,0,0,0,1</sub> |  | 0.5<br><sub>2,0,3,0,1</sub> |  | 0.5 | 0.3 | 0.4 | 7.7 |
| Hugo Gonzalez (BOS) | 76% | 13.9<br><sub>30,10,7,12,-</sub> | 4.2<br><sub>6,3,0,11,-</sub> |  | 2.7<br><sub>7,1,0,1,-</sub> |  | 0.7<br><sub>4,2,0,0,-</sub> |  | 0.4<br><sub>1,1,0,2,-</sub> |  | 0.6 | 0.3 | 0.6 | 7.7 |
| Luka Garza (BOS) | 64% | 12.4<br><sub>7,6,4,-,-</sub> | 5.3<br><sub>2,0,2,-,-</sub> |  | 2.6<br><sub>1,0,0,-,-</sub> |  | 0.8<br><sub>0,0,0,-,-</sub> |  | 0.5<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.3 | 0.6 | 8.7 |
| Chris Cenac Jr. (BOS) | 38% | 10.9<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.7 | 7.1 |
| Mike Conley (BOS) | 48% | 10.2<br><sub>11,5,-,-,-</sub> | 3.6<br><sub>5,3,-,-,-</sub> |  | 1.2<br><sub>0,1,-,-,-</sub> |  | 1.5<br><sub>5,1,-,-,-</sub> |  | 0.5<br><sub>1,1,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 6.3 |
| Devin Carter (BOS) | 52% | 10.1<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.8 | 7.1 |
| Ron Harper Jr. (BOS) | 52% | 9.1<br><sub>11,-,1,-,-</sub> | 3.6<br><sub>2,-,0,-,-</sub> |  | 1.2<br><sub>0,-,0,-,-</sub> |  | 0.5<br><sub>0,-,0,-,-</sub> |  | 0.4<br><sub>0,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 5.2 |
| Dillon Mitchell (BOS) | 35% | 7.5<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 0.9 |
| Amari Williams (BOS) | 23% | 6.7<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.5 | 4.0 |

</details>

<details><summary>if Paul George plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle (BKN) | 99% | 35.2<br><sub>35,35,37,31,42</sub> | 20.3<br><sub>28,20,18,24,32</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>6,6,5,8,6</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 4.8<br><sub>3,4,7,4,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>3,4,0,2,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.2 | 3.5 | 31.6 |
| Trey Murphy III (BKN) | 99% | 30.6<br><sub>35,-,35,30,34</sub> | 15.1<br><sub>30,-,21,12,22</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>5,-,6,2,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>3,-,3,2,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>4,-,3,1,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.2 | 0.4 | 1.7 | 22.6 |
| Mikel Brown Jr. (BKN) | 99% | 29.2<br><sub>26,31,29,29,34</sub> | 13.9<br><sub>9,9,24,12,29</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>0,2,6,1,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 4.4<br><sub>5,6,3,3,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>1,1,5,2,5</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.2 | 2.1 | 20.8 |
| Day'Ron Sharpe (BKN) | 99% | 27.7<br><sub>29,28,28,28,34</sub> | 9.7<br><sub>19,15,8,4,2</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 8.6<br><sub>12,6,3,9,13</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>5,0,8,5,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 0.4<br><sub>1,0,0,0,0</sub> |  | 1.1 | 0.9 | 1.8 | 22.6 |
| Danny Wolf (BKN) | 96% | 26.8<br><sub>24,25,27,26,33</sub> | 10.0<br><sub>3,3,11,22,21</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 6.2<br><sub>2,6,11,10,12</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>1,2,1,4,5</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.7<br><sub>1,1,2,6,6</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.5 | 0.6 | 1.5 | 18.7 |
| Noah Clowney (BKN) | 99% | 26.2<br><sub>24,21,27,27,31</sub> | 9.5<br><sub>8,15,12,9,9</sub> |  | 4.2<br><sub>4,2,6,4,3</sub> |  | 1.5<br><sub>2,2,2,1,1</sub> |  | 1.5<br><sub>2,4,2,0,2</sub> |  | 0.6 | 0.6 | 1.1 | 15.2 |
| Jordan Poole (BKN) | 96% | 22.8<br><sub>24,19,19,21,17</sub> | 11.5<br><sub>23,10,6,13,8</sub> |  | 2.0<br><sub>1,2,0,1,3</sub> |  | 3.1<br><sub>0,3,2,3,3</sub> |  | 1.8<br><sub>3,2,1,3,1</sub> |  | 0.7 | 0.3 | 1.4 | 16.6 |
| Egor Demin (BKN) | 99% | 20.7<br><sub>22,20,18,20,17</sub> | 8.3<br><sub>16,9,3,6,5</sub> |  | 2.2<br><sub>2,2,1,3,0</sub> |  | 2.9<br><sub>3,3,6,3,2</sub> |  | 1.4<br><sub>4,1,1,0,0</sub> |  | 0.6 | 0.3 | 1.6 | 13.4 |
| Keon Ellis (BKN) | 98% | 19.0<br><sub>24,21,24,18,16</sub> | 4.9<br><sub>6,4,8,9,0</sub> |  | 1.9<br><sub>4,1,4,0,4</sub> |  | 1.3<br><sub>4,1,2,0,1</sub> |  | 0.7<br><sub>1,1,2,1,0</sub> |  | 0.8 | 0.4 | 0.6 | 8.1 |
| Chaney Johnson (BKN) | 52% | 10.1<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 5.2 |
| Josh Minott (BKN) | 48% | 8.6<br><sub>-,-,-,5,-</sub> | 3.6<br><sub>-,-,-,0,-</sub> |  | 1.5<br><sub>-,-,-,1,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.3 | 0.4 | 5.5 |
| Tyler Bilodeau (BKN) | 67% | 7.2<br><sub>-,-,-,5,1</sub> | 2.2<br><sub>-,-,-,3,0</sub> |  | 1.4<br><sub>-,-,-,2,0</sub> |  | 0.5<br><sub>-,-,-,0,0</sub> |  | 0.2<br><sub>-,-,-,1,0</sub> |  | 0.1 | 0.2 | 0.2 | 4.2 |
| Jayson Tatum (BOS) | 99% | 37.3<br><sub>33,38,37,37,41</sub> | 30.0<br><sub>22,17,27,33,14</sub> | 26.5 · –<br><sub>o 50% · u 50%</sub> | 8.7<br><sub>7,11,6,10,18</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 6.7<br><sub>10,7,6,3,7</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>2,0,4,7,0</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.3 | 0.6 | 3.4 | 45.3 |
| Paul George (BOS) | 100% | 33.4<br><sub>-,33,34,34,37</sub> | 19.9<br><sub>-,21,16,9,22</sub> |  | 5.2<br><sub>-,1,10,5,6</sub> |  | 3.9<br><sub>-,5,3,3,5</sub> |  | 2.8<br><sub>-,3,0,1,4</sub> |  | 1.9 | 0.4 | 2.4 | 28.9 |
| Derrick White (BOS) | 96% | 32.4<br><sub>28,28,34,32,36</sub> | 14.1<br><sub>12,18,12,16,19</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>2,2,6,1,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 4.8<br><sub>8,4,8,5,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>2,4,2,2,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.8 | 1.4 | 22.6 |
| Payton Pritchard (BOS) | 99% | 30.0<br><sub>27,26,33,33,27</sub> | 14.5<br><sub>17,16,23,20,7</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>1,3,1,2,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 4.5<br><sub>2,5,5,5,2</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>4,2,1,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.1 | 1.4 | 22.2 |
| Mitchell Robinson (BOS) | 99% | 22.7<br><sub>20,18,22,21,26</sub> | 6.6<br><sub>5,2,4,7,6</sub> |  | 8.0<br><sub>8,5,5,15,6</sub> |  | 0.8<br><sub>0,1,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.1 | 0.8 | 15.3 |
| Baylor Scheierman (BOS) | 99% | 21.5<br><sub>21,16,16,19,28</sub> | 6.7<br><sub>19,2,4,2,14</sub> |  | 4.2<br><sub>6,3,5,2,10</sub> |  | 1.8<br><sub>3,0,3,2,2</sub> |  | 1.0<br><sub>3,0,0,0,4</sub> |  | 0.8 | 0.1 | 0.8 | 12.8 |
| Sam Hauser (BOS) | 99% | 18.2<br><sub>14,19,15,13,13</sub> | 6.3<br><sub>6,9,2,3,2</sub> |  | 2.7<br><sub>3,1,2,2,3</sub> |  | 1.0<br><sub>2,1,0,1,0</sub> |  | 1.1<br><sub>2,3,0,1,0</sub> |  | 0.5 | 0.2 | 0.3 | 10.0 |
| Jordan Walsh (BOS) | 88% | 13.4<br><sub>17,18,19,13,9</sub> | 4.1<br><sub>17,2,17,2,3</sub> |  | 2.5<br><sub>3,5,5,0,0</sub> |  | 0.6<br><sub>0,0,0,0,1</sub> |  | 0.4<br><sub>2,0,3,0,1</sub> |  | 0.5 | 0.3 | 0.4 | 7.2 |
| Hugo Gonzalez (BOS) | 76% | 12.7<br><sub>30,10,7,12,-</sub> | 3.7<br><sub>6,3,0,11,-</sub> |  | 2.5<br><sub>7,1,0,1,-</sub> |  | 0.7<br><sub>4,2,0,0,-</sub> |  | 0.3<br><sub>1,1,0,2,-</sub> |  | 0.5 | 0.3 | 0.5 | 6.8 |
| Luka Garza (BOS) | 64% | 12.3<br><sub>7,6,4,-,-</sub> | 5.4<br><sub>2,0,2,-,-</sub> |  | 2.7<br><sub>1,0,0,-,-</sub> |  | 0.8<br><sub>0,0,0,-,-</sub> |  | 0.5<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 8.8 |
| Devin Carter (BOS) | 52% | 9.1<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.7 | 6.5 |
| Mike Conley (BOS) | 48% | 8.9<br><sub>11,5,-,-,-</sub> | 2.9<br><sub>5,3,-,-,-</sub> |  | 1.0<br><sub>0,1,-,-,-</sub> |  | 1.3<br><sub>5,1,-,-,-</sub> |  | 0.3<br><sub>1,1,-,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 5.3 |
| Chris Cenac Jr. (BOS) | 38% | 8.2<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.4 |
| Ron Harper Jr. (BOS) | 52% | 8.1<br><sub>11,-,1,-,-</sub> | 3.2<br><sub>2,-,0,-,-</sub> |  | 1.1<br><sub>0,-,0,-,-</sub> |  | 0.5<br><sub>0,-,0,-,-</sub> |  | 0.3<br><sub>0,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.7 |
| Dillon Mitchell (BOS) | 35% | 7.0<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 0.8 |
| Amari Williams (BOS) | 23% | 5.8<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 3.7 |

</details>


### TOR @ OKC
Out: Josh Dix (OKC), Chet Holmgren (OKC), Micah Peavy (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Trayce Jackson-Davis (TOR), Kawhi Leonard (TOR), Malachi Smith (TOR)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.9–114.0 | TOR 39% | 2.57 / 1.64 | OKC -4.5 | 223.5 | OKC -4.5 covers 49%; o223.5 51% |
| Expected (weighted by chance each plays) | 110.1–113.8 | TOR 40% | 2.49 / 1.67 | OKC -3.5 | 223.5 | OKC -4.5 covers 48%; o223.5 51% |
| if Collin Murray-Boyles plays | 110.2–113.7 | TOR 40% | 2.48 / 1.68 | OKC -3.5 | 223.5 | OKC -4.5 covers 48%; o223.5 51% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Collin Murray-Boyles (TOR) | Questionable | 55% | 21.9 | 9.6 | 5.0 | 1.6 | 0.4 | 0.9 | 0.9 | 1.6 | 16.2 | full tables below |

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Scottie Barnes | 88% | 36.2<br><sub>38,38,-,39,38</sub> | 23.1<br><sub>41,39,-,54,27</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 7.0<br><sub>10,4,-,7,6</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 6.8<br><sub>4,9,-,7,11</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 1.0<br><sub>2,2,-,1,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.4 | 1.3 | 3.2 | 36.9 |
| RJ Barrett | 99% | 34.1<br><sub>-,-,-,-,23</sub> | 19.9<br><sub>-,-,-,-,17</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 6.1<br><sub>-,-,-,-,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 4.2<br><sub>-,-,-,-,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.5 | 2.5 | 30.1 |
| Immanuel Quickley | 97% | 33.0<br><sub>33,33,-,32,35</sub> | 17.1<br><sub>18,15,-,8,16</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>1,3,-,4,7</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 6.9<br><sub>14,9,-,10,11</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>3,3,-,1,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.1 | 1.8 | 27.9 |
| Ja'Kobe Walter | 99% | 30.6<br><sub>36,34,20,30,33</sub> | 11.5<br><sub>15,12,8,5,5</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>4,2,2,4,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>2,1,0,1,3</sub> |  | 1.9<br><sub>3,1,1,1,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.3 | 1.0 | 16.9 |
| Jakob Poeltl | 98% | 27.4<br><sub>27,28,30,34,23</sub> | 11.1<br><sub>6,11,16,18,10</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 7.7<br><sub>7,8,10,10,9</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>3,2,5,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.6 | 21.1 |
| Jamal Shead | 99% | 23.0<br><sub>20,19,37,26,21</sub> | 8.1<br><sub>4,10,23,3,10</sub> |  | 1.8<br><sub>3,0,1,3,2</sub> |  | 5.3<br><sub>6,3,9,8,4</sub> |  | 1.0<br><sub>0,2,2,0,1</sub> |  | 0.8 | 0.2 | 1.6 | 15.2 |
| Jamison Battle | 99% | 22.6<br><sub>21,24,31,25,22</sub> | 9.9<br><sub>2,6,10,14,23</sub> |  | 3.3<br><sub>4,4,7,5,2</sub> |  | 0.7<br><sub>1,0,0,2,0</sub> |  | 1.8<br><sub>0,1,2,3,7</sub> |  | 0.4 | 0.1 | 0.7 | 13.9 |
| Allen Graves | 99% | 21.6<br><sub>23,29,37,20,16</sub> | 7.2<br><sub>7,12,25,0,2</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>3,7,8,4,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.0<br><sub>1,0,3,0,1</sub> |  | 1.0<br><sub>1,2,3,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.8 | 0.4 | 0.8 | 12.6 |
| Alijah Martin | 88% | 12.1<br><sub>5,-,32,19,5</sub> | 4.6<br><sub>0,-,12,9,5</sub> |  | 1.6<br><sub>0,-,3,1,1</sub> |  | 0.7<br><sub>0,-,3,1,0</sub> |  | 0.4<br><sub>0,-,0,0,1</sub> |  | 0.5 | 0.2 | 0.7 | 6.9 |
| Kyle Anderson | 38% | 8.0<br><sub>-,-,10,-,-</sub> | 2.5<br><sub>-,-,2,-,-</sub> |  | 1.5<br><sub>-,-,3,-,-</sub> |  | 1.3<br><sub>-,-,3,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.3 |
| Nate Bittle | 48% | 7.0<br><sub>-,-,9,-,-</sub> | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.3 | 0.7 | 0.6 |

</details>

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 36.6<br><sub>35,36,36,38,33</sub> | 31.3<br><sub>31,31,33,23,25</sub> | 30.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>1,6,7,5,9</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 6.6<br><sub>8,6,8,13,2</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>4,2,2,1,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.9 | 2.9 | 42.3 |
| Ajay Mitchell | 99% | 32.6<br><sub>33,35,31,36,32</sub> | 17.6<br><sub>24,16,13,17,25</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>4,6,2,2,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>6,7,4,6,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.2<br><sub>2,1,1,1,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.3 | 0.3 | 2.1 | 25.5 |
| Jared McCain | 99% | 31.4<br><sub>31,25,27,33,34</sub> | 15.9<br><sub>9,20,12,21,20</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>4,3,0,3,1</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.7<br><sub>1,1,1,3,1</sub> |  | 2.4<br><sub>1,2,2,4,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.2 | 1.5 | 20.6 |
| Isaiah Hartenstein | 99% | 28.8<br><sub>32,33,26,30,29</sub> | 9.0<br><sub>2,6,2,8,10</sub> | 7.5 · –<br><sub>o 55% · u 45%</sub> | 10.9<br><sub>12,13,11,13,12</sub> | 10.5<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>4,1,3,0,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.8 | 1.8 | 23.2 |
| Alex Caruso | 88% | 26.1<br><sub>24,25,27,30,28</sub> | 10.2<br><sub>13,16,19,9,5</sub> | 7.5 · –<br><sub>o 55% · u 45%</sub> | 3.5<br><sub>3,3,4,2,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>4,0,4,5,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>3,3,2,1,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.6 | 1.5 | 16.3 |
| Kenrich Williams | 99% | 24.7<br><sub>22,21,23,27,24</sub> | 9.6<br><sub>8,9,10,9,8</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 4.5<br><sub>4,6,1,6,5</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.5<br><sub>1,0,1,1,1</sub> |  | 1.4<br><sub>2,1,3,3,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.2 | 0.9 | 15.6 |
| Aday Mara | 64% | 24.0<br><sub>-,-,21,26,25</sub> | 10.3<br><sub>-,-,12,14,10</sub> | 10.5 · –<br><sub>o 44% · u 56%</sub> | 8.2<br><sub>-,-,8,14,12</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>-,-,2,1,2</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.5 | 1.5 | 1.5 | 20.2 |
| Bennett Stirtz | 99% | 21.1<br><sub>17,27,20,10,23</sub> | 8.2<br><sub>6,9,6,12,20</sub> |  | 2.0<br><sub>1,2,2,1,3</sub> |  | 1.4<br><sub>0,3,1,0,1</sub> |  | 1.4<br><sub>2,3,0,4,3</sub> |  | 0.7 | 0.2 | 0.8 | 11.6 |
| Jaylin Williams | 76% | 13.7<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 3.2<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 8.3 |
| Nique Clifford | 72% | 13.2<br><sub>16,17,11,-,8</sub> | 4.0<br><sub>9,2,2,-,0</sub> |  | 2.0<br><sub>2,6,5,-,1</sub> |  | 0.8<br><sub>1,0,1,-,0</sub> |  | 0.3<br><sub>1,0,0,-,0</sub> |  | 0.4 | 0.2 | 0.7 | 6.8 |
| Nikola Topic | 71% | 7.5<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>-,-,-,-,0</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.8 | 4.7 |
| Brooks Barnhizer | 58% | 6.9<br><sub>-,6,1,-,1</sub> | 2.0<br><sub>-,0,2,-,0</sub> |  | 1.6<br><sub>-,2,0,-,1</sub> |  | 0.4<br><sub>-,0,0,-,0</sub> |  | 0.1<br><sub>-,0,0,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.1 |

</details>

<details><summary>if Collin Murray-Boyles plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander (OKC) | 99% | 36.5<br><sub>35,36,36,38,33</sub> | 31.1<br><sub>31,31,33,23,25</sub> | 30.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>1,6,7,5,9</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 6.5<br><sub>8,6,8,13,2</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>4,2,2,1,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.9 | 2.8 | 42.0 |
| Ajay Mitchell (OKC) | 99% | 32.6<br><sub>33,35,31,36,32</sub> | 17.5<br><sub>24,16,13,17,25</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>4,6,2,2,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>6,7,4,6,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.2<br><sub>2,1,1,1,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.3 | 0.3 | 2.2 | 25.4 |
| Jared McCain (OKC) | 99% | 31.6<br><sub>31,25,27,33,34</sub> | 15.8<br><sub>9,20,12,21,20</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>4,3,0,3,1</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.7<br><sub>1,1,1,3,1</sub> |  | 2.4<br><sub>1,2,2,4,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.2 | 1.5 | 20.6 |
| Isaiah Hartenstein (OKC) | 99% | 28.7<br><sub>32,33,26,30,29</sub> | 8.9<br><sub>2,6,2,8,10</sub> | 7.5 · –<br><sub>o 55% · u 45%</sub> | 10.9<br><sub>12,13,11,13,12</sub> | 10.5<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>4,1,3,0,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.8 | 1.8 | 23.1 |
| Alex Caruso (OKC) | 88% | 26.2<br><sub>24,25,27,30,28</sub> | 10.2<br><sub>13,16,19,9,5</sub> | 7.5 · –<br><sub>o 55% · u 45%</sub> | 3.5<br><sub>3,3,4,2,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>4,0,4,5,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>3,3,2,1,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.6 | 1.5 | 16.4 |
| Kenrich Williams (OKC) | 99% | 24.6<br><sub>22,21,23,27,24</sub> | 9.5<br><sub>8,9,10,9,8</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 4.5<br><sub>4,6,1,6,5</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.5<br><sub>1,0,1,1,1</sub> |  | 1.4<br><sub>2,1,3,3,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.8 | 0.2 | 0.9 | 15.5 |
| Aday Mara (OKC) | 64% | 24.0<br><sub>-,-,21,26,25</sub> | 10.3<br><sub>-,-,12,14,10</sub> | 10.5 · –<br><sub>o 44% · u 56%</sub> | 8.2<br><sub>-,-,8,14,12</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>-,-,2,1,2</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.5 | 1.5 | 1.5 | 20.2 |
| Bennett Stirtz (OKC) | 99% | 20.9<br><sub>17,27,20,10,23</sub> | 8.2<br><sub>6,9,6,12,20</sub> |  | 2.0<br><sub>1,2,2,1,3</sub> |  | 1.4<br><sub>0,3,1,0,1</sub> |  | 1.4<br><sub>2,3,0,4,3</sub> |  | 0.7 | 0.2 | 0.8 | 11.7 |
| Jaylin Williams (OKC) | 76% | 13.7<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 3.2<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 8.2 |
| Nique Clifford (OKC) | 72% | 13.2<br><sub>16,17,11,-,8</sub> | 4.0<br><sub>9,2,2,-,0</sub> |  | 2.0<br><sub>2,6,5,-,1</sub> |  | 0.8<br><sub>1,0,1,-,0</sub> |  | 0.3<br><sub>1,0,0,-,0</sub> |  | 0.4 | 0.2 | 0.7 | 6.8 |
| Nikola Topic (OKC) | 71% | 7.5<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>-,-,-,-,0</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.8 | 4.7 |
| Brooks Barnhizer (OKC) | 58% | 6.9<br><sub>-,6,1,-,1</sub> | 2.1<br><sub>-,0,2,-,0</sub> |  | 1.6<br><sub>-,2,0,-,1</sub> |  | 0.4<br><sub>-,0,0,-,0</sub> |  | 0.1<br><sub>-,0,0,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.1 |
| Scottie Barnes (TOR) | 88% | 34.0<br><sub>38,38,-,39,38</sub> | 21.5<br><sub>41,39,-,54,27</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 6.7<br><sub>10,4,-,7,6</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 6.3<br><sub>4,9,-,7,11</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 1.0<br><sub>2,2,-,1,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.4 | 1.2 | 2.9 | 34.6 |
| RJ Barrett (TOR) | 99% | 31.6<br><sub>-,-,-,-,23</sub> | 18.3<br><sub>-,-,-,-,17</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 5.7<br><sub>-,-,-,-,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>-,-,-,-,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.7 | 0.4 | 2.3 | 27.8 |
| Immanuel Quickley (TOR) | 97% | 30.7<br><sub>33,33,-,32,35</sub> | 15.2<br><sub>18,15,-,8,16</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>1,3,-,4,7</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 6.3<br><sub>14,9,-,10,11</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>3,3,-,1,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.1 | 1.6 | 25.1 |
| Ja'Kobe Walter (TOR) | 99% | 28.5<br><sub>36,34,20,30,33</sub> | 10.3<br><sub>15,12,8,5,5</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>4,2,2,4,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.7<br><sub>2,1,0,1,3</sub> |  | 1.8<br><sub>3,1,1,1,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.3 | 1.0 | 15.3 |
| Jakob Poeltl (TOR) | 98% | 24.9<br><sub>27,28,30,34,23</sub> | 10.0<br><sub>6,11,16,18,10</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 7.0<br><sub>7,8,10,10,9</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>3,2,5,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.5 | 19.1 |
| Collin Murray-Boyles (TOR) | 100% | 21.9<br><sub>27,25,-,14,25</sub> | 9.6<br><sub>18,6,-,6,15</sub> | 8.5 · – | 5.0<br><sub>5,5,-,4,5</sub> | 4.5 | 1.6<br><sub>0,1,-,2,1</sub> |  | 0.4<br><sub>0,0,-,1,1</sub> |  | 0.9 | 0.9 | 1.6 | 16.2 |
| Jamal Shead (TOR) | 99% | 21.8<br><sub>20,19,37,26,21</sub> | 7.6<br><sub>4,10,23,3,10</sub> |  | 1.7<br><sub>3,0,1,3,2</sub> |  | 4.9<br><sub>6,3,9,8,4</sub> |  | 0.9<br><sub>0,2,2,0,1</sub> |  | 0.8 | 0.2 | 1.6 | 14.3 |
| Jamison Battle (TOR) | 99% | 20.0<br><sub>21,24,31,25,22</sub> | 8.7<br><sub>2,6,10,14,23</sub> |  | 3.0<br><sub>4,4,7,5,2</sub> |  | 0.6<br><sub>1,0,0,2,0</sub> |  | 1.5<br><sub>0,1,2,3,7</sub> |  | 0.4 | 0.1 | 0.7 | 12.3 |
| Allen Graves (TOR) | 99% | 19.3<br><sub>23,29,37,20,16</sub> | 6.6<br><sub>7,12,25,0,2</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>3,7,8,4,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 0.9<br><sub>1,0,3,0,1</sub> |  | 0.8<br><sub>1,2,3,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.7 | 0.3 | 0.8 | 11.4 |
| Alijah Martin (TOR) | 88% | 10.1<br><sub>5,-,32,19,5</sub> | 3.9<br><sub>0,-,12,9,5</sub> |  | 1.3<br><sub>0,-,3,1,1</sub> |  | 0.6<br><sub>0,-,3,1,0</sub> |  | 0.3<br><sub>0,-,0,0,1</sub> |  | 0.4 | 0.1 | 0.6 | 5.9 |
| Kyle Anderson (TOR) | 38% | 6.8<br><sub>-,-,10,-,-</sub> | 2.2<br><sub>-,-,2,-,-</sub> |  | 1.3<br><sub>-,-,3,-,-</sub> |  | 1.2<br><sub>-,-,3,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 4.7 |
| Nate Bittle (TOR) | 48% | 6.5<br><sub>-,-,9,-,-</sub> | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.1 | 0.3 | 0.6 | 0.6 |

</details>


### DET @ IND
Out: Johnny Furphy (IND), Quenton Jackson (IND), Ben Sheppard (IND), Cade Cunningham (DET), Jalen Duren (DET), Javonte Green (DET), Taurean Prince (DET), Paul Reed (DET)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.8–110.0 | DET 55% | 1.82 / 2.23 | IND +2.5 | 221.5 | IND -1.5 covers 42%; o218.5 57% |
| Expected (weighted by chance each plays) | 111.6–110.9 | DET 52% | 1.92 / 2.08 | IND +1.5 | 222.5 | IND -1.5 covers 45%; o218.5 58% |
| if Tyrese Haliburton plays | 111.2–111.7 | DET 49% | 2.05 / 1.95 | IND +0.5 | 222.5 | IND -1.5 covers 48%; o218.5 59% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Haliburton (IND) | Questionable | 55% | 25.6 | 14.1 | 3.3 | 6.7 | 1.9 | 1.1 | 0.5 | 1.9 | 24.1 | full tables below |

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 33.5<br><sub>34,33,35,37,28</sub> | 16.9<br><sub>9,4,24,22,20</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>4,4,3,2,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 5.3<br><sub>4,2,4,3,6</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>1,0,2,4,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.2 | 0.2 | 2.3 | 26.1 |
| Ausar Thompson | 99% | 31.7<br><sub>36,29,33,35,29</sub> | 12.8<br><sub>11,10,11,18,12</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 8.4<br><sub>7,3,4,13,11</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 6.1<br><sub>7,6,6,10,7</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.9 | 1.2 | 2.0 | 27.3 |
| Kevin Huerter | 99% | 31.1<br><sub>27,-,26,31,31</sub> | 13.1<br><sub>12,-,6,9,9</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>2,-,8,4,7</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.9<br><sub>3,-,5,3,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>2,-,0,1,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.6 | 1.7 | 21.1 |
| Duncan Robinson | 99% | 30.5<br><sub>-,21,27,30,30</sub> | 15.6<br><sub>-,6,12,10,15</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>-,2,1,1,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>-,2,1,3,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.8<br><sub>-,2,1,1,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.3 | 1.2 | 21.0 |
| Isaiah Joe | 98% | 30.0<br><sub>33,31,36,32,31</sub> | 16.9<br><sub>23,18,15,21,12</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>2,8,0,1,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>4,10,1,0,8</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 3.2<br><sub>4,4,4,5,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.3 | 1.2 | 23.1 |
| John Collins | 99% | 27.3<br><sub>24,30,23,28,24</sub> | 14.1<br><sub>5,33,8,14,18</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>3,4,3,3,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 1.1<br><sub>1,1,1,0,1</sub> |  | 1.5<br><sub>0,6,0,2,4</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.8 | 1.5 | 21.0 |
| Ronald Holland II | 99% | 18.7<br><sub>20,22,13,14,19</sub> | 7.5<br><sub>16,3,6,6,8</sub> |  | 4.0<br><sub>3,2,3,3,1</sub> |  | 1.5<br><sub>0,6,2,1,2</sub> |  | 0.6<br><sub>2,0,0,0,0</sub> |  | 0.9 | 0.5 | 1.0 | 13.0 |
| Tolu Smith | 63% | 15.5<br><sub>7,18,-,4,24</sub> | 6.2<br><sub>0,10,-,1,11</sub> | 8.5 · –<br><sub>o 42% · u 58%</sub> | 5.7<br><sub>3,8,-,1,10</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 0.8<br><sub>0,1,-,0,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.8 | 0.8 | 12.8 |
| Ebuka Okorie | 58% | 14.5<br><sub>-,-,-,-,20</sub> | 6.2<br><sub>-,-,-,-,5</sub> |  | 1.6<br><sub>-,-,-,-,1</sub> |  | 1.6<br><sub>-,-,-,-,2</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.2 | 1.1 | 9.5 |
| Elijah Harkless | 64% | 14.2<br><sub>12,16,14,13,-</sub> | 5.0<br><sub>0,3,6,0,-</sub> |  | 1.8<br><sub>2,3,1,1,-</sub> |  | 3.0<br><sub>5,6,2,2,-</sub> |  | 0.4<br><sub>0,1,1,0,-</sub> |  | 0.7 | 0.2 | 1.1 | 9.9 |
| Chaz Lanier | 67% | 12.3<br><sub>-,20,-,2,4</sub> | 4.4<br><sub>-,11,-,0,0</sub> |  | 1.0<br><sub>-,0,-,0,1</sub> |  | 0.6<br><sub>-,1,-,0,0</sub> |  | 0.6<br><sub>-,3,-,0,0</sub> |  | 0.3 | 0.0 | 0.1 | 6.0 |
| Isaac Jones | 25% | 6.2<br><sub>-,-,-,-,-</sub> | 6.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.3 | 8.7 |

</details>

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 97% | 33.1<br><sub>38,27,35,27,28</sub> | 14.1<br><sub>9,5,10,5,4</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 2.8<br><sub>1,2,2,2,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 7.8<br><sub>9,5,12,6,4</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.7<br><sub>0,1,2,1,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.2 | 2.9 | 24.7 |
| Pascal Siakam | 98% | 32.5<br><sub>30,33,33,25,28</sub> | 22.6<br><sub>14,38,24,22,20</sub> | 19.5 · –<br><sub>o 52% · u 48%</sub> | 6.1<br><sub>5,2,8,1,6</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>4,4,2,4,3</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 1.8<br><sub>1,3,3,3,4</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.4 | 2.2 | 32.4 |
| Aaron Nesmith | 91% | 31.9<br><sub>35,34,32,30,33</sub> | 13.4<br><sub>19,6,16,17,10</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>6,5,4,2,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.5<br><sub>4,1,3,4,4</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.8<br><sub>3,1,2,2,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.8 | 0.5 | 1.8 | 20.1 |
| Kelly Oubre Jr. | 97% | 30.2<br><sub>37,31,24,32,33</sub> | 13.7<br><sub>19,17,14,16,14</sub> |  | 4.6<br><sub>4,4,3,5,7</sub> |  | 1.4<br><sub>0,2,2,1,0</sub> |  | 1.5<br><sub>2,3,1,4,2</sub> |  | 1.1 | 0.7 | 1.5 | 19.7 |
| Ivica Zubac | 96% | 28.3<br><sub>34,30,19,24,32</sub> | 11.8<br><sub>14,5,12,16,14</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 10.6<br><sub>16,11,4,12,13</sub> | 11.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>4,1,2,4,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.8 | 1.9 | 24.4 |
| Obi Toppin | 97% | 20.1<br><sub>22,18,16,24,20</sub> | 10.8<br><sub>15,8,8,13,9</sub> |  | 4.1<br><sub>2,3,2,6,5</sub> |  | 1.6<br><sub>0,0,3,1,0</sub> |  | 1.3<br><sub>3,0,2,2,1</sub> |  | 0.5 | 0.3 | 1.1 | 16.6 |
| T.J. McConnell | 88% | 16.7<br><sub>12,18,-,17,15</sub> | 8.1<br><sub>8,14,-,5,4</sub> |  | 2.1<br><sub>1,3,-,1,1</sub> |  | 5.1<br><sub>2,6,-,6,4</sub> |  | 0.2<br><sub>0,0,-,1,0</sub> |  | 1.0 | 0.2 | 1.4 | 15.3 |
| Braden Smith | 64% | 15.2<br><sub>-,-,26,4,-</sub> | 4.4<br><sub>-,-,8,0,-</sub> |  | 1.5<br><sub>-,-,4,0,-</sub> |  | 3.2<br><sub>-,-,11,0,-</sub> |  | 0.4<br><sub>-,-,2,0,-</sub> |  | 0.7 | 0.2 | 1.0 | 9.2 |
| Jay Huff | 71% | 14.5<br><sub>-,-,20,3,16</sub> | 6.7<br><sub>-,-,12,0,13</sub> |  | 2.8<br><sub>-,-,4,2,5</sub> |  | 0.8<br><sub>-,-,0,1,1</sub> |  | 0.8<br><sub>-,-,1,0,3</sub> |  | 0.3 | 0.8 | 0.7 | 10.3 |
| Jalen Slawson | 97% | 13.1<br><sub>13,-,12,4,9</sub> | 4.2<br><sub>2,-,4,3,3</sub> |  | 2.9<br><sub>2,-,2,1,0</sub> |  | 1.3<br><sub>1,-,2,0,2</sub> |  | 0.3<br><sub>0,-,0,0,1</sub> |  | 0.7 | 0.7 | 0.7 | 8.4 |
| Jarace Walker | 58% | 12.5<br><sub>10,-,-,8,-</sub> | 5.1<br><sub>3,-,-,1,-</sub> |  | 3.0<br><sub>0,-,-,3,-</sub> |  | 1.3<br><sub>1,-,-,0,-</sub> |  | 0.5<br><sub>1,-,-,0,-</sub> |  | 0.4 | 0.2 | 0.8 | 9.3 |
| Kobe Brown | 67% | 11.3<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.7 | 6.8 |
| Larry Nance Jr. | 76% | 9.9<br><sub>10,15,8,19,-</sub> | 3.4<br><sub>4,11,6,7,-</sub> |  | 2.2<br><sub>5,6,3,4,-</sub> |  | 0.6<br><sub>0,0,0,1,-</sub> |  | 0.3<br><sub>0,1,1,1,-</sub> |  | 0.4 | 0.2 | 0.4 | 6.3 |

</details>

<details><summary>if Tyrese Haliburton plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins (DET) | 99% | 33.5<br><sub>34,33,35,37,28</sub> | 17.0<br><sub>9,4,24,22,20</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>4,4,3,2,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 5.3<br><sub>4,2,4,3,6</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>1,0,2,4,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.2 | 0.2 | 2.3 | 26.2 |
| Ausar Thompson (DET) | 99% | 31.6<br><sub>36,29,33,35,29</sub> | 12.7<br><sub>11,10,11,18,12</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 8.4<br><sub>7,3,4,13,11</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 6.0<br><sub>7,6,6,10,7</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.9 | 1.2 | 2.0 | 27.2 |
| Kevin Huerter (DET) | 99% | 31.0<br><sub>27,-,26,31,31</sub> | 13.0<br><sub>12,-,6,9,9</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>2,-,8,4,7</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.9<br><sub>3,-,5,3,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>2,-,0,1,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.6 | 1.7 | 21.0 |
| Duncan Robinson (DET) | 99% | 30.5<br><sub>-,21,27,30,30</sub> | 15.6<br><sub>-,6,12,10,15</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>-,2,1,1,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>-,2,1,3,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.8<br><sub>-,2,1,1,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.3 | 1.2 | 21.0 |
| Isaiah Joe (DET) | 98% | 30.1<br><sub>33,31,36,32,31</sub> | 16.9<br><sub>23,18,15,21,12</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>2,8,0,1,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>4,10,1,0,8</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 3.1<br><sub>4,4,4,5,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.3 | 1.2 | 23.1 |
| John Collins (DET) | 99% | 27.2<br><sub>24,30,23,28,24</sub> | 13.9<br><sub>5,33,8,14,18</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>3,4,3,3,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 1.1<br><sub>1,1,1,0,1</sub> |  | 1.5<br><sub>0,6,0,2,4</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.8 | 1.5 | 20.9 |
| Ronald Holland II (DET) | 99% | 18.6<br><sub>20,22,13,14,19</sub> | 7.5<br><sub>16,3,6,6,8</sub> |  | 4.0<br><sub>3,2,3,3,1</sub> |  | 1.5<br><sub>0,6,2,1,2</sub> |  | 0.6<br><sub>2,0,0,0,0</sub> |  | 0.9 | 0.5 | 1.0 | 13.0 |
| Tolu Smith (DET) | 63% | 15.5<br><sub>7,18,-,4,24</sub> | 6.2<br><sub>0,10,-,1,11</sub> | 8.5 · –<br><sub>o 42% · u 58%</sub> | 5.7<br><sub>3,8,-,1,10</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 0.8<br><sub>0,1,-,0,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.8 | 0.8 | 12.8 |
| Ebuka Okorie (DET) | 58% | 14.5<br><sub>-,-,-,-,20</sub> | 6.1<br><sub>-,-,-,-,5</sub> |  | 1.7<br><sub>-,-,-,-,1</sub> |  | 1.6<br><sub>-,-,-,-,2</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.2 | 1.1 | 9.4 |
| Elijah Harkless (DET) | 64% | 14.2<br><sub>12,16,14,13,-</sub> | 5.0<br><sub>0,3,6,0,-</sub> |  | 1.8<br><sub>2,3,1,1,-</sub> |  | 3.0<br><sub>5,6,2,2,-</sub> |  | 0.4<br><sub>0,1,1,0,-</sub> |  | 0.7 | 0.2 | 1.1 | 9.9 |
| Chaz Lanier (DET) | 67% | 12.4<br><sub>-,20,-,2,4</sub> | 4.4<br><sub>-,11,-,0,0</sub> |  | 1.0<br><sub>-,0,-,0,1</sub> |  | 0.6<br><sub>-,1,-,0,0</sub> |  | 0.6<br><sub>-,3,-,0,0</sub> |  | 0.3 | 0.0 | 0.1 | 6.0 |
| Isaac Jones (DET) | 25% | 6.1<br><sub>-,-,-,-,-</sub> | 6.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.3 | 8.6 |
| Pascal Siakam (IND) | 98% | 31.9<br><sub>30,33,33,25,28</sub> | 21.5<br><sub>14,38,24,22,20</sub> | 19.5 · –<br><sub>o 52% · u 48%</sub> | 5.9<br><sub>5,2,8,1,6</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>4,4,2,4,3</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 1.8<br><sub>1,3,3,3,4</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.4 | 1.9 | 30.8 |
| Andrew Nembhard (IND) | 97% | 31.7<br><sub>38,27,35,27,28</sub> | 13.0<br><sub>9,5,10,5,4</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 2.6<br><sub>1,2,2,2,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 7.0<br><sub>9,5,12,6,4</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>0,1,2,1,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.2 | 2.5 | 22.7 |
| Aaron Nesmith (IND) | 91% | 29.9<br><sub>35,34,32,30,33</sub> | 11.8<br><sub>19,6,16,17,10</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>6,5,4,2,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>4,1,3,4,4</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.6<br><sub>3,1,2,2,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.8 | 0.5 | 1.5 | 17.7 |
| Kelly Oubre Jr. (IND) | 97% | 27.5<br><sub>37,31,24,32,33</sub> | 12.4<br><sub>19,17,14,16,14</sub> |  | 4.1<br><sub>4,4,3,5,7</sub> |  | 1.2<br><sub>0,2,2,1,0</sub> |  | 1.3<br><sub>2,3,1,4,2</sub> |  | 1.0 | 0.6 | 1.3 | 17.8 |
| Ivica Zubac (IND) | 96% | 27.1<br><sub>34,30,19,24,32</sub> | 11.5<br><sub>14,5,12,16,14</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 10.1<br><sub>16,11,4,12,13</sub> | 11.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>4,1,2,4,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.7 | 1.7 | 23.4 |
| Tyrese Haliburton (IND) | 100% | 25.6<br><sub>-,16,-,21,26</sub> | 14.1<br><sub>-,12,-,33,14</sub> | 15.5 · – | 3.3<br><sub>-,2,-,3,2</sub> | 3.5 | 6.7<br><sub>-,6,-,4,8</sub> | 7.5 | 1.9<br><sub>-,2,-,6,2</sub> | 2.5 | 1.1 | 0.5 | 1.9 | 24.1 |
| Obi Toppin (IND) | 97% | 18.7<br><sub>22,18,16,24,20</sub> | 9.9<br><sub>15,8,8,13,9</sub> |  | 3.8<br><sub>2,3,2,6,5</sub> |  | 1.3<br><sub>0,0,3,1,0</sub> |  | 1.2<br><sub>3,0,2,2,1</sub> |  | 0.4 | 0.2 | 1.0 | 15.0 |
| T.J. McConnell (IND) | 88% | 14.6<br><sub>12,18,-,17,15</sub> | 6.9<br><sub>8,14,-,5,4</sub> |  | 1.9<br><sub>1,3,-,1,1</sub> |  | 4.2<br><sub>2,6,-,6,4</sub> |  | 0.2<br><sub>0,0,-,1,0</sub> |  | 0.9 | 0.2 | 1.2 | 13.0 |
| Jay Huff (IND) | 71% | 13.6<br><sub>-,-,20,3,16</sub> | 6.4<br><sub>-,-,12,0,13</sub> |  | 2.6<br><sub>-,-,4,2,5</sub> |  | 0.8<br><sub>-,-,0,1,1</sub> |  | 0.7<br><sub>-,-,1,0,3</sub> |  | 0.3 | 0.8 | 0.6 | 9.8 |
| Braden Smith (IND) | 64% | 11.0<br><sub>-,-,26,4,-</sub> | 3.0<br><sub>-,-,8,0,-</sub> |  | 1.1<br><sub>-,-,4,0,-</sub> |  | 2.1<br><sub>-,-,11,0,-</sub> |  | 0.2<br><sub>-,-,2,0,-</sub> |  | 0.5 | 0.1 | 0.8 | 6.3 |
| Jalen Slawson (IND) | 97% | 9.9<br><sub>13,-,12,4,9</sub> | 3.1<br><sub>2,-,4,3,3</sub> |  | 2.2<br><sub>2,-,2,1,0</sub> |  | 0.9<br><sub>1,-,2,0,2</sub> |  | 0.2<br><sub>0,-,0,0,1</sub> |  | 0.5 | 0.5 | 0.5 | 6.3 |
| Jarace Walker (IND) | 58% | 9.5<br><sub>10,-,-,8,-</sub> | 3.8<br><sub>3,-,-,1,-</sub> |  | 2.3<br><sub>0,-,-,3,-</sub> |  | 0.9<br><sub>1,-,-,0,-</sub> |  | 0.3<br><sub>1,-,-,0,-</sub> |  | 0.3 | 0.2 | 0.6 | 7.0 |
| Kobe Brown (IND) | 67% | 8.0<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.8 |
| Larry Nance Jr. (IND) | 76% | 7.9<br><sub>10,15,8,19,-</sub> | 2.7<br><sub>4,11,6,7,-</sub> |  | 1.8<br><sub>5,6,3,4,-</sub> |  | 0.4<br><sub>0,0,0,1,-</sub> |  | 0.2<br><sub>0,1,1,1,-</sub> |  | 0.3 | 0.1 | 0.3 | 5.0 |

</details>


### HOU @ CHI
Out: Tobe Awaka (CHI), Norman Powell (CHI), Jaylin Sellers (CHI), Caleb Wilson (CHI)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Amen Thompson STL over 1.5 (2+) | HOU @ CHI | draftkings | 2.77 | 2.74 | 2.17 | 46.1% | 33.7% | 36.5% | +1.1% | +27.8% | 0.2% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 121.1–112.5 | HOU 73% | 1.37 / 3.67 | CHI +8.5 | 233.5 | CHI +10.5 covers 55%; o226.5 65% |
| Expected (weighted by chance each plays) | 121.1–113.0 | HOU 72% | 1.40 / 3.53 | CHI +8.5 | 234.5 | CHI +10.5 covers 56%; o226.5 66% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Leonard Miller (CHI) | Questionable | 55% | 9.6 | 4.4 | 2.3 | 0.6 | 0.3 | 0.3 | 0.3 | 0.4 | 7.3 | small |

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Alperen Sengun | 98% | 34.5<br><sub>31,36,39,37,33</sub> | 23.0<br><sub>21,27,19,35,21</sub> | 21.5 · –<br><sub>o 51% · u 49%</sub> | 9.9<br><sub>7,3,10,12,10</sub> | 9.5<br><sub>o 53% · u 47%</sub> | 7.1<br><sub>4,8,8,8,11</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 0.8<br><sub>0,1,0,1,0</sub> | 0.5<br><sub>o 51% · u 49%</sub> | 1.3 | 0.9 | 2.9 | 40.0 |
| Kevin Durant | 99% | 34.4<br><sub>25,32,39,30,34</sub> | 23.2<br><sub>16,15,23,15,33</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>2,4,6,1,3</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 4.7<br><sub>4,0,9,3,8</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>1,2,3,0,5</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.8 | 2.6 | 33.1 |
| Amen Thompson | 96% | 33.3<br><sub>26,39,36,31,27</sub> | 16.9<br><sub>20,22,18,11,12</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 7.1<br><sub>5,6,2,7,8</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 3.9<br><sub>5,2,1,4,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 0.3<br><sub>0,2,1,0,0</sub> |  | 1.6 | 0.7 | 1.8 | 27.9 |
| Jabari Smith Jr. | 99% | 32.6<br><sub>27,36,24,36,30</sub> | 15.6<br><sub>17,18,14,20,17</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 6.4<br><sub>6,11,4,6,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>0,2,0,3,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>4,2,2,1,5</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.7 | 0.8 | 1.1 | 23.8 |
| Fred VanVleet | 86% | 30.4<br><sub>23,32,-,24,29</sub> | 12.5<br><sub>13,9,-,9,8</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>3,1,-,2,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>3,10,-,8,6</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>3,2,-,1,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.4 | 0.4 | 1.2 | 20.8 |
| Tari Eason | 99% | 21.4<br><sub>23,14,26,19,23</sub> | 8.9<br><sub>15,2,13,8,11</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>4,4,11,6,6</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>4,2,3,0,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.9<br><sub>3,0,0,1,3</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.1 | 0.7 | 1.1 | 15.7 |
| Marcus Smart | 91% | 20.6<br><sub>21,25,28,25,19</sub> | 6.5<br><sub>6,2,11,2,3</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>3,1,2,4,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.5<br><sub>6,5,4,2,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.8<br><sub>2,0,0,0,0</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 1.1 | 0.4 | 1.4 | 11.2 |
| Reed Sheppard | 98% | 18.9<br><sub>19,16,21,24,18</sub> | 8.9<br><sub>9,13,12,18,14</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>3,1,1,2,2</sub> |  | 2.2<br><sub>6,0,1,3,1</sub> |  | 1.5<br><sub>2,3,2,4,4</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.3 | 0.4 | 0.9 | 13.0 |
| Steven Adams | 67% | 13.8<br><sub>-,-,16,9,15</sub> | 3.7<br><sub>-,-,1,3,6</sub> |  | 5.3<br><sub>-,-,3,2,6</sub> |  | 0.8<br><sub>-,-,1,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.4 | 0.7 | 9.8 |
| Bogdan Bogdanovic | 67% | 10.9<br><sub>13,-,12,-,10</sub> | 4.0<br><sub>2,-,8,-,2</sub> |  | 1.3<br><sub>3,-,1,-,2</sub> |  | 1.1<br><sub>2,-,0,-,2</sub> |  | 0.5<br><sub>0,-,2,-,0</sub> |  | 0.4 | 0.1 | 0.5 | 6.4 |
| Quadir Copeland | 2% | 8.7 | 3.5 |  | 1.5 |  | 0.8 |  | 0.2 |  | 0.3 | 0.2 | 0.4 | 5.8 |
| Clint Capela | 52% | 7.8<br><sub>8,12,-,-,1</sub> | 2.2<br><sub>2,2,-,-,0</sub> |  | 3.1<br><sub>3,4,-,-,0</sub> |  | 0.6<br><sub>2,1,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.5 | 0.3 | 5.9 |
| Oscar Tshiebwe | 64% | 7.4<br><sub>7,-,-,-,-</sub> | 3.0<br><sub>0,-,-,-,-</sub> |  | 3.4<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 6.9 |
| Isaiah Crawford | 58% | 6.0<br><sub>5,-,-,2,1</sub> | 2.2<br><sub>2,-,-,0,0</sub> |  | 1.3<br><sub>2,-,-,0,0</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.2 | 0.2 | 3.9 |
| Jae'Sean Tate | 58% | 5.7<br><sub>4,-,-,2,1</sub> | 2.0<br><sub>2,-,-,0,0</sub> |  | 1.3<br><sub>0,-,-,0,0</sub> |  | 0.4<br><sub>0,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.1 | 0.2 | 3.7 |
| Bruce Thornton | 63% | 5.6<br><sub>6,-,-,2,1</sub> | 2.6<br><sub>6,-,-,0,0</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.2<br><sub>2,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.1 |
| Julian Phillips | 3% | 5.3 | 1.9 |  | 0.5 |  | 0.2 |  | 0.1 |  | 0.2 | 0.1 | 0.2 | 2.7 |

</details>

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Josh Giddey | 99% | 30.3<br><sub>-,31,26,-,32</sub> | 14.5<br><sub>-,6,12,-,18</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 6.7<br><sub>-,4,7,-,8</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 8.8<br><sub>-,12,5,-,4</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>-,0,2,-,3</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.5 | 2.9 | 30.1 |
| Matas Buzelis | 99% | 29.8<br><sub>35,32,30,21,26</sub> | 17.6<br><sub>22,26,16,8,10</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>7,5,4,4,2</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>0,3,3,3,5</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>2,3,1,2,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 1.1 | 1.9 | 24.9 |
| Isaac Okoro | 99% | 27.0<br><sub>24,27,18,19,34</sub> | 8.9<br><sub>4,2,5,1,9</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>2,5,0,4,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>1,2,3,2,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0<br><sub>0,0,1,0,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.9 | 0.4 | 0.9 | 13.6 |
| Jalen Smith | 99% | 26.5<br><sub>30,31,26,18,24</sub> | 14.2<br><sub>9,26,13,2,14</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 7.3<br><sub>12,1,10,5,9</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>3,4,4,1,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>2,6,2,0,3</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.9 | 1.4 | 23.6 |
| Buddy Hield | 96% | 23.4<br><sub>32,17,30,16,22</sub> | 11.8<br><sub>19,6,17,11,10</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>6,1,8,1,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>8,0,1,0,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.1<br><sub>5,2,5,3,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.2 | 1.1 | 17.0 |
| Tre Jones | 99% | 22.1<br><sub>36,20,19,24,20</sub> | 13.6<br><sub>19,16,13,10,17</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>2,3,4,5,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>8,7,1,6,1</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 0.5<br><sub>0,0,0,0,1</sub> |  | 1.0 | 0.2 | 1.4 | 20.8 |
| Nic Claxton | 98% | 20.9<br><sub>18,17,17,18,24</sub> | 8.0<br><sub>7,4,4,11,5</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 4.8<br><sub>2,3,5,3,6</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>1,3,0,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 1.1 | 14.5 |
| Patrick Williams | 96% | 18.0<br><sub>24,17,14,18,18</sub> | 6.4<br><sub>5,8,6,5,0</sub> |  | 2.5<br><sub>4,6,1,1,1</sub> |  | 1.3<br><sub>1,0,0,2,3</sub> |  | 0.8<br><sub>1,2,2,1,0</sub> |  | 0.7 | 0.3 | 0.9 | 10.2 |
| Noa Essengue | 98% | 14.7<br><sub>13,17,25,19,13</sub> | 6.4<br><sub>6,11,9,6,9</sub> |  | 3.0<br><sub>3,5,4,3,2</sub> |  | 0.7<br><sub>1,1,0,1,0</sub> |  | 0.7<br><sub>0,2,1,2,1</sub> |  | 0.6 | 0.2 | 0.7 | 10.2 |
| Jordan Hawkins | 88% | 14.3<br><sub>16,31,21,12,-</sub> | 6.4<br><sub>10,18,0,3,-</sub> |  | 1.6<br><sub>3,4,1,1,-</sub> |  | 1.1<br><sub>0,3,2,3,-</sub> |  | 0.8<br><sub>1,5,0,0,-</sub> |  | 0.4 | 0.2 | 0.6 | 9.1 |
| Zach Collins | 52% | 11.2<br><sub>-,-,3,12,-</sub> | 4.6<br><sub>-,-,5,7,-</sub> |  | 2.8<br><sub>-,-,1,1,-</sub> |  | 1.1<br><sub>-,-,1,0,-</sub> |  | 0.3<br><sub>-,-,1,1,-</sub> |  | 0.3 | 0.3 | 0.6 | 8.5 |
| Dailyn Swain | 63% | 8.5<br><sub>12,-,3,24,-</sub> | 3.4<br><sub>7,-,0,12,-</sub> |  | 1.1<br><sub>1,-,0,2,-</sub> |  | 1.0<br><sub>1,-,1,3,-</sub> |  | 0.2<br><sub>1,-,0,2,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.5 |
| Orlando Robinson | 25% | 7.6<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.8 |

</details>


### LAC @ SAS
Out: De'Aaron Fox (SAS), Keldon Johnson (SAS), Bradley Beal (LAC), Yanic Konan Niederhauser (LAC)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 106.8–111.2 | LAC 37% | 2.67 / 1.60 | SAS -4.5 | 217.5 | SAS -6.5 covers 44%; o221.5 42% |
| Expected (weighted by chance each plays) | 106.2–114.0 | LAC 30% | 3.37 / 1.42 | SAS -7.5 | 220.5 | SAS -6.5 covers 54%; o221.5 47% |
| if Victor Wembanyama plays | 105.0–113.7 | LAC 27% | 3.74 / 1.36 | SAS -8.5 | 218.5 | SAS -6.5 covers 56%; o221.5 43% |
| if Tobias Harris plays | 106.8–111.2 | LAC 37% | 2.67 / 1.60 | SAS -4.5 | 217.5 | SAS -6.5 covers 44%; o221.5 42% |
| if Dylan Harper plays | 105.9–113.3 | LAC 30% | 3.37 / 1.42 | SAS -7.5 | 219.5 | SAS -6.5 covers 53%; o221.5 45% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Victor Wembanyama (SAS) | Questionable | 55% | 35.7 | 36.4 | 13.1 | 4.2 | 2.6 | 1.3 | 3.4 | 3.3 | 53.7 | full tables below |
| Tobias Harris (SAS) | Questionable | 55% | 24.5 | 14.3 | 5.2 | 2.0 | 1.1 | 0.9 | 0.5 | 1.2 | 21.4 | full tables below |
| Dylan Harper (SAS) | Questionable | 55% | 31.9 | 22.1 | 5.6 | 5.2 | 1.3 | 1.1 | 0.3 | 2.6 | 32.9 | full tables below |

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram | 98% | 33.7<br><sub>30,34,-,37,35</sub> | 19.9<br><sub>8,18,-,35,18</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 5.5<br><sub>7,6,-,4,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>4,9,-,4,8</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>0,4,-,2,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.6 | 2.7 | 29.8 |
| Darius Garland | 99% | 31.3<br><sub>34,33,20,32,34</sub> | 18.3<br><sub>10,28,8,16,22</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>1,2,3,2,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 6.3<br><sub>8,7,8,7,7</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>1,5,1,1,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.2 | 2.9 | 27.0 |
| Rui Hachimura | 99% | 29.1<br><sub>33,32,-,24,30</sub> | 12.9<br><sub>19,17,-,7,16</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 5.0<br><sub>7,2,-,2,11</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>2,1,-,0,0</sub> |  | 1.6<br><sub>3,3,-,1,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.3 | 1.0 | 19.4 |
| Derrick Jones Jr. | 99% | 26.6<br><sub>26,28,33,30,25</sub> | 9.4<br><sub>16,11,27,9,6</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>7,3,7,5,6</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>2,0,0,1,3</sub> |  | 1.0<br><sub>1,0,4,0,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.0 | 0.6 | 0.9 | 14.8 |
| Brook Lopez | 99% | 23.4<br><sub>28,15,29,26,23</sub> | 11.2<br><sub>14,6,26,1,7</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>6,4,11,7,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>3,2,2,1,1</sub> |  | 1.3<br><sub>1,2,4,0,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.6 | 0.8 | 0.9 | 17.4 |
| Max Strus | 99% | 22.4<br><sub>25,30,28,24,21</sub> | 7.0<br><sub>12,3,3,10,5</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>3,5,5,4,4</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 2.3<br><sub>4,4,3,5,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>4,1,1,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.6 | 0.1 | 0.9 | 12.9 |
| Kris Dunn | 99% | 19.7<br><sub>21,24,28,21,15</sub> | 5.0<br><sub>9,2,5,5,0</sub> |  | 3.0<br><sub>2,7,2,6,3</sub> |  | 2.6<br><sub>3,1,4,2,4</sub> |  | 0.4<br><sub>1,0,0,1,0</sub> |  | 1.2 | 0.2 | 0.8 | 10.7 |
| Keaton Wagler | 99% | 18.0<br><sub>19,15,29,17,16</sub> | 8.9<br><sub>4,9,29,9,10</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>2,2,3,1,8</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>4,1,4,1,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9<br><sub>0,1,4,0,1</sub> |  | 0.5 | 0.1 | 1.4 | 13.6 |
| Kobe Sanders | 88% | 14.5<br><sub>6,-,30,7,14</sub> | 5.0<br><sub>0,-,7,2,6</sub> |  | 1.7<br><sub>2,-,5,1,1</sub> |  | 1.1<br><sub>0,-,2,0,0</sub> |  | 0.6<br><sub>0,-,1,0,2</sub> |  | 0.6 | 0.1 | 0.6 | 7.8 |
| Isaiah Jackson | 99% | 13.4<br><sub>17,17,14,22,11</sub> | 6.0<br><sub>11,10,11,10,7</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 3.9<br><sub>4,6,5,4,3</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 1.0<br><sub>2,0,2,1,0</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.7 | 0.7 | 10.9 |
| Baba Miller | 66% | 11.7<br><sub>-,12,18,-,14</sub> | 5.4<br><sub>-,0,4,-,16</sub> |  | 1.9<br><sub>-,2,6,-,2</sub> |  | 1.2<br><sub>-,1,2,-,0</sub> |  | 0.2<br><sub>-,0,1,-,0</sub> |  | 0.5 | 0.3 | 0.6 | 8.4 |
| Gradey Dick | 48% | 9.4<br><sub>-,-,11,-,-</sub> | 3.4<br><sub>-,-,2,-,-</sub> |  | 1.5<br><sub>-,-,2,-,-</sub> |  | 0.5<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 5.3 |
| Jalen Pickett | 26% | 6.2<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |
| Blake Wesley | 52% | 5.9<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.7 |

</details>

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle | 99% | 34.2<br><sub>36,-,34,32,36</sub> | 25.6<br><sub>27,-,14,20,15</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>11,-,9,4,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 8.5<br><sub>8,-,4,4,5</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>5,-,3,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.4 | 3.9 | 40.4 |
| Devin Vassell | 99% | 33.0<br><sub>36,32,32,35,32</sub> | 18.9<br><sub>17,17,7,16,13</sub> | 14.5 · –<br><sub>o 53% · u 47%</sub> | 4.5<br><sub>4,3,2,3,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 4.1<br><sub>9,3,2,5,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>5,2,1,3,3</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.3 | 0.5 | 1.5 | 27.6 |
| Julian Champagnie | 99% | 32.3<br><sub>35,28,21,32,30</sub> | 16.2<br><sub>27,0,6,6,5</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 6.0<br><sub>5,5,2,7,5</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>4,2,2,2,3</sub> |  | 2.7<br><sub>7,0,2,2,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.6 | 1.2 | 24.7 |
| Carter Bryant | 98% | 30.3<br><sub>23,26,14,17,22</sub> | 11.3<br><sub>12,5,0,0,7</sub> |  | 5.7<br><sub>5,7,0,2,3</sub> |  | 2.2<br><sub>1,2,0,1,0</sub> |  | 1.8<br><sub>3,1,0,0,1</sub> |  | 0.6 | 0.9 | 1.5 | 19.2 |
| Harrison Barnes | 88% | 24.6<br><sub>12,13,-,11,14</sub> | 10.2<br><sub>4,4,-,0,0</sub> |  | 3.1<br><sub>3,0,-,2,2</sub> |  | 1.9<br><sub>1,1,-,3,0</sub> |  | 1.4<br><sub>1,0,-,0,0</sub> |  | 0.7 | 0.2 | 0.8 | 15.2 |
| Jordan McLaughlin | 76% | 22.6<br><sub>8,12,-,11,6</sub> | 8.3<br><sub>0,4,-,8,0</sub> |  | 3.1<br><sub>1,0,-,1,1</sub> |  | 3.2<br><sub>0,1,-,0,0</sub> |  | 0.9<br><sub>0,0,-,2,0</sub> |  | 1.3 | 0.2 | 1.2 | 14.6 |
| Luke Kornet | 99% | 20.8<br><sub>23,13,12,-,-</sub> | 7.3<br><sub>5,4,4,-,-</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 6.2<br><sub>3,3,2,-,-</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>2,0,0,-,-</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.8 | 0.7 | 15.5 |
| Tarris Reed Jr. | 63% | 20.5<br><sub>9,-,-,11,9</sub> | 6.1<br><sub>0,-,-,0,0</sub> |  | 8.3<br><sub>3,-,-,6,2</sub> |  | 1.1<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.8 | 1.5 | 15.6 |
| Ja'Kobi Gillespie | 52% | 18.1<br><sub>3,-,-,-,-</sub> | 6.2<br><sub>0,-,-,-,-</sub> |  | 2.2<br><sub>0,-,-,-,-</sub> |  | 1.6<br><sub>0,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.6 | 10.0 |
| David Jones Garcia | 52% | 17.8<br><sub>-,-,-,1,-</sub> | 8.8<br><sub>-,-,-,0,-</sub> |  | 3.3<br><sub>-,-,-,2,-</sub> |  | 2.3<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.9 | 0.2 | 1.1 | 14.4 |
| Maliq Brown | 52% | 16.5<br><sub>-,-,-,-,-</sub> | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.5 | 0.7 | 4.0 |

</details>

<details><summary>if Victor Wembanyama plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram (LAC) | 98% | 33.7<br><sub>30,34,-,37,35</sub> | 19.8<br><sub>8,18,-,35,18</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 5.5<br><sub>7,6,-,4,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>4,9,-,4,8</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>0,4,-,2,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.6 | 2.7 | 29.7 |
| Darius Garland (LAC) | 99% | 31.2<br><sub>34,33,20,32,34</sub> | 18.1<br><sub>10,28,8,16,22</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>1,2,3,2,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 6.3<br><sub>8,7,8,7,7</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>1,5,1,1,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.2 | 2.9 | 26.7 |
| Rui Hachimura (LAC) | 99% | 29.0<br><sub>33,32,-,24,30</sub> | 12.8<br><sub>19,17,-,7,16</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 5.0<br><sub>7,2,-,2,11</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>2,1,-,0,0</sub> |  | 1.6<br><sub>3,3,-,1,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.3 | 1.0 | 19.3 |
| Derrick Jones Jr. (LAC) | 99% | 26.6<br><sub>26,28,33,30,25</sub> | 9.5<br><sub>16,11,27,9,6</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>7,3,7,5,6</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>2,0,0,1,3</sub> |  | 1.0<br><sub>1,0,4,0,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.0 | 0.6 | 0.9 | 14.8 |
| Brook Lopez (LAC) | 99% | 23.4<br><sub>28,15,29,26,23</sub> | 11.2<br><sub>14,6,26,1,7</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>6,4,11,7,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>3,2,2,1,1</sub> |  | 1.3<br><sub>1,2,4,0,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.6 | 0.8 | 0.9 | 17.4 |
| Max Strus (LAC) | 99% | 22.4<br><sub>25,30,28,24,21</sub> | 6.8<br><sub>12,3,3,10,5</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>3,5,5,4,4</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 2.2<br><sub>4,4,3,5,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>4,1,1,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.6 | 0.2 | 0.9 | 12.8 |
| Kris Dunn (LAC) | 99% | 19.8<br><sub>21,24,28,21,15</sub> | 5.0<br><sub>9,2,5,5,0</sub> |  | 3.1<br><sub>2,7,2,6,3</sub> |  | 2.7<br><sub>3,1,4,2,4</sub> |  | 0.4<br><sub>1,0,0,1,0</sub> |  | 1.2 | 0.2 | 0.9 | 10.7 |
| Keaton Wagler (LAC) | 99% | 18.0<br><sub>19,15,29,17,16</sub> | 8.8<br><sub>4,9,29,9,10</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>2,2,3,1,8</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>4,1,4,1,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9<br><sub>0,1,4,0,1</sub> |  | 0.5 | 0.1 | 1.4 | 13.6 |
| Kobe Sanders (LAC) | 88% | 14.5<br><sub>6,-,30,7,14</sub> | 5.0<br><sub>0,-,7,2,6</sub> |  | 1.7<br><sub>2,-,5,1,1</sub> |  | 1.1<br><sub>0,-,2,0,0</sub> |  | 0.6<br><sub>0,-,1,0,2</sub> |  | 0.6 | 0.1 | 0.6 | 7.8 |
| Isaiah Jackson (LAC) | 99% | 13.4<br><sub>17,17,14,22,11</sub> | 5.9<br><sub>11,10,11,10,7</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 3.9<br><sub>4,6,5,4,3</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 1.0<br><sub>2,0,2,1,0</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.6 | 0.7 | 10.8 |
| Baba Miller (LAC) | 66% | 11.6<br><sub>-,12,18,-,14</sub> | 5.3<br><sub>-,0,4,-,16</sub> |  | 1.8<br><sub>-,2,6,-,2</sub> |  | 1.1<br><sub>-,1,2,-,0</sub> |  | 0.2<br><sub>-,0,1,-,0</sub> |  | 0.5 | 0.2 | 0.6 | 8.3 |
| Gradey Dick (LAC) | 48% | 9.4<br><sub>-,-,11,-,-</sub> | 3.4<br><sub>-,-,2,-,-</sub> |  | 1.5<br><sub>-,-,2,-,-</sub> |  | 0.5<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.3 |
| Jalen Pickett (LAC) | 26% | 6.1<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.8 |
| Blake Wesley (LAC) | 52% | 5.8<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.7 |
| Victor Wembanyama (SAS) | 100% | 35.7<br><sub>-,35,36,35,39</sub> | 36.4<br><sub>-,34,40,35,30</sub> |  | 13.1<br><sub>-,11,6,14,14</sub> |  | 4.2<br><sub>-,5,2,1,1</sub> |  | 2.6<br><sub>-,3,3,4,2</sub> |  | 1.3 | 3.4 | 3.3 | 53.7 |
| Stephon Castle (SAS) | 99% | 35.2<br><sub>36,-,34,32,36</sub> | 22.3<br><sub>27,-,14,20,15</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>11,-,9,4,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 8.5<br><sub>8,-,4,4,5</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>5,-,3,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.4 | 3.7 | 36.8 |
| Devin Vassell (SAS) | 99% | 34.8<br><sub>36,32,32,35,32</sub> | 16.4<br><sub>17,17,7,16,13</sub> | 14.5 · –<br><sub>o 53% · u 47%</sub> | 4.5<br><sub>4,3,2,3,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 4.1<br><sub>9,3,2,5,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>5,2,1,3,3</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.4 | 0.6 | 1.2 | 25.0 |
| Julian Champagnie (SAS) | 99% | 32.7<br><sub>35,28,21,32,30</sub> | 12.7<br><sub>27,0,6,6,5</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 5.6<br><sub>5,5,2,7,5</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>4,2,2,2,3</sub> |  | 2.5<br><sub>7,0,2,2,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.6 | 1.0 | 20.6 |
| Carter Bryant (SAS) | 98% | 24.8<br><sub>23,26,14,17,22</sub> | 7.4<br><sub>12,5,0,0,7</sub> |  | 4.6<br><sub>5,7,0,2,3</sub> |  | 1.6<br><sub>1,2,0,1,0</sub> |  | 1.2<br><sub>3,1,0,0,1</sub> |  | 0.6 | 0.7 | 1.0 | 13.6 |
| Harrison Barnes (SAS) | 88% | 19.4<br><sub>12,13,-,11,14</sub> | 6.5<br><sub>4,4,-,0,0</sub> |  | 2.4<br><sub>3,0,-,2,2</sub> |  | 1.4<br><sub>1,1,-,3,0</sub> |  | 0.9<br><sub>1,0,-,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 10.3 |
| Luke Kornet (SAS) | 99% | 18.9<br><sub>23,13,12,-,-</sub> | 5.2<br><sub>5,4,4,-,-</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 5.5<br><sub>3,3,2,-,-</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>2,0,0,-,-</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.7 | 0.6 | 12.3 |
| Jordan McLaughlin (SAS) | 76% | 17.9<br><sub>8,12,-,11,6</sub> | 5.2<br><sub>0,4,-,8,0</sub> |  | 2.3<br><sub>1,0,-,1,1</sub> |  | 2.3<br><sub>0,1,-,0,0</sub> |  | 0.6<br><sub>0,0,-,2,0</sub> |  | 1.0 | 0.2 | 0.8 | 9.9 |
| Tarris Reed Jr. (SAS) | 63% | 13.3<br><sub>9,-,-,11,9</sub> | 3.4<br><sub>0,-,-,0,0</sub> |  | 5.2<br><sub>3,-,-,6,2</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.5 | 0.8 | 9.2 |
| Ja'Kobi Gillespie (SAS) | 52% | 11.8<br><sub>3,-,-,-,-</sub> | 3.6<br><sub>0,-,-,-,-</sub> |  | 1.5<br><sub>0,-,-,-,-</sub> |  | 1.0<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 6.1 |
| Maliq Brown (SAS) | 52% | 9.2<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 2.4 |
| David Jones Garcia (SAS) | 52% | 8.8<br><sub>-,-,-,1,-</sub> | 3.5<br><sub>-,-,-,0,-</sub> |  | 1.7<br><sub>-,-,-,2,-</sub> |  | 1.2<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.1 | 0.6 | 6.3 |

</details>

<details><summary>if Dylan Harper plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram (LAC) | 98% | 33.7<br><sub>30,34,-,37,35</sub> | 19.9<br><sub>8,18,-,35,18</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 5.5<br><sub>7,6,-,4,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>4,9,-,4,8</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>0,4,-,2,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.6 | 2.7 | 29.8 |
| Darius Garland (LAC) | 99% | 31.2<br><sub>34,33,20,32,34</sub> | 18.2<br><sub>10,28,8,16,22</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>1,2,3,2,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 6.3<br><sub>8,7,8,7,7</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>1,5,1,1,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.2 | 2.9 | 26.9 |
| Rui Hachimura (LAC) | 99% | 29.0<br><sub>33,32,-,24,30</sub> | 12.8<br><sub>19,17,-,7,16</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 5.0<br><sub>7,2,-,2,11</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>2,1,-,0,0</sub> |  | 1.6<br><sub>3,3,-,1,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.3 | 1.0 | 19.3 |
| Derrick Jones Jr. (LAC) | 99% | 26.5<br><sub>26,28,33,30,25</sub> | 9.4<br><sub>16,11,27,9,6</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>7,3,7,5,6</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>2,0,0,1,3</sub> |  | 1.0<br><sub>1,0,4,0,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.0 | 0.6 | 0.9 | 14.7 |
| Brook Lopez (LAC) | 99% | 23.3<br><sub>28,15,29,26,23</sub> | 11.2<br><sub>14,6,26,1,7</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>6,4,11,7,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>3,2,2,1,1</sub> |  | 1.3<br><sub>1,2,4,0,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.6 | 0.8 | 0.9 | 17.3 |
| Max Strus (LAC) | 99% | 22.5<br><sub>25,30,28,24,21</sub> | 6.9<br><sub>12,3,3,10,5</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>3,5,5,4,4</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 2.2<br><sub>4,4,3,5,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>4,1,1,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.6 | 0.1 | 0.9 | 12.9 |
| Kris Dunn (LAC) | 99% | 19.7<br><sub>21,24,28,21,15</sub> | 5.0<br><sub>9,2,5,5,0</sub> |  | 3.0<br><sub>2,7,2,6,3</sub> |  | 2.6<br><sub>3,1,4,2,4</sub> |  | 0.4<br><sub>1,0,0,1,0</sub> |  | 1.2 | 0.2 | 0.8 | 10.7 |
| Keaton Wagler (LAC) | 99% | 18.0<br><sub>19,15,29,17,16</sub> | 8.8<br><sub>4,9,29,9,10</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>2,2,3,1,8</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>4,1,4,1,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9<br><sub>0,1,4,0,1</sub> |  | 0.5 | 0.1 | 1.4 | 13.6 |
| Kobe Sanders (LAC) | 88% | 14.5<br><sub>6,-,30,7,14</sub> | 5.0<br><sub>0,-,7,2,6</sub> |  | 1.7<br><sub>2,-,5,1,1</sub> |  | 1.1<br><sub>0,-,2,0,0</sub> |  | 0.6<br><sub>0,-,1,0,2</sub> |  | 0.6 | 0.1 | 0.6 | 7.9 |
| Isaiah Jackson (LAC) | 99% | 13.4<br><sub>17,17,14,22,11</sub> | 5.9<br><sub>11,10,11,10,7</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 3.9<br><sub>4,6,5,4,3</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 1.0<br><sub>2,0,2,1,0</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.6 | 0.7 | 10.8 |
| Baba Miller (LAC) | 66% | 11.6<br><sub>-,12,18,-,14</sub> | 5.4<br><sub>-,0,4,-,16</sub> |  | 1.8<br><sub>-,2,6,-,2</sub> |  | 1.1<br><sub>-,1,2,-,0</sub> |  | 0.2<br><sub>-,0,1,-,0</sub> |  | 0.4 | 0.3 | 0.6 | 8.3 |
| Gradey Dick (LAC) | 48% | 9.4<br><sub>-,-,11,-,-</sub> | 3.4<br><sub>-,-,2,-,-</sub> |  | 1.4<br><sub>-,-,2,-,-</sub> |  | 0.5<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.3 |
| Jalen Pickett (LAC) | 26% | 6.2<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |
| Blake Wesley (LAC) | 52% | 5.9<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.8 |
| Stephon Castle (SAS) | 99% | 34.6<br><sub>36,-,34,32,36</sub> | 23.6<br><sub>27,-,14,20,15</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>11,-,9,4,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 8.0<br><sub>8,-,4,4,5</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>5,-,3,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.4 | 3.9 | 37.7 |
| Devin Vassell (SAS) | 99% | 33.8<br><sub>36,32,32,35,32</sub> | 18.0<br><sub>17,17,7,16,13</sub> | 14.5 · –<br><sub>o 53% · u 47%</sub> | 4.5<br><sub>4,3,2,3,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 4.0<br><sub>9,3,2,5,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>5,2,1,3,3</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.4 | 0.6 | 1.3 | 26.6 |
| Julian Champagnie (SAS) | 99% | 32.7<br><sub>35,28,21,32,30</sub> | 14.5<br><sub>27,0,6,6,5</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 6.1<br><sub>5,5,2,7,5</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>4,2,2,2,3</sub> |  | 2.6<br><sub>7,0,2,2,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.6 | 1.1 | 23.0 |
| Dylan Harper (SAS) | 100% | 31.9<br><sub>-,30,36,8,32</sub> | 22.1<br><sub>-,31,31,5,11</sub> |  | 5.6<br><sub>-,4,3,1,4</sub> |  | 5.2<br><sub>-,4,4,0,7</sub> |  | 1.3<br><sub>-,0,2,0,0</sub> |  | 1.1 | 0.3 | 2.6 | 32.9 |
| Carter Bryant (SAS) | 98% | 27.9<br><sub>23,26,14,17,22</sub> | 9.4<br><sub>12,5,0,0,7</sub> |  | 5.3<br><sub>5,7,0,2,3</sub> |  | 1.9<br><sub>1,2,0,1,0</sub> |  | 1.6<br><sub>3,1,0,0,1</sub> |  | 0.6 | 0.8 | 1.2 | 16.5 |
| Harrison Barnes (SAS) | 88% | 21.3<br><sub>12,13,-,11,14</sub> | 8.0<br><sub>4,4,-,0,0</sub> |  | 2.8<br><sub>3,0,-,2,2</sub> |  | 1.5<br><sub>1,1,-,3,0</sub> |  | 1.1<br><sub>1,0,-,0,0</sub> |  | 0.6 | 0.1 | 0.7 | 12.3 |
| Luke Kornet (SAS) | 99% | 19.0<br><sub>23,13,12,-,-</sub> | 6.0<br><sub>5,4,4,-,-</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 5.7<br><sub>3,3,2,-,-</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>2,0,0,-,-</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.7 | 0.6 | 13.3 |
| Jordan McLaughlin (SAS) | 76% | 17.0<br><sub>8,12,-,11,6</sub> | 5.5<br><sub>0,4,-,8,0</sub> |  | 2.4<br><sub>1,0,-,1,1</sub> |  | 2.3<br><sub>0,1,-,0,0</sub> |  | 0.6<br><sub>0,0,-,2,0</sub> |  | 0.9 | 0.2 | 0.8 | 10.2 |
| Tarris Reed Jr. (SAS) | 63% | 14.4<br><sub>9,-,-,11,9</sub> | 4.2<br><sub>0,-,-,0,0</sub> |  | 5.9<br><sub>3,-,-,6,2</sub> |  | 0.8<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.5 | 1.0 | 10.8 |
| Maliq Brown (SAS) | 52% | 12.0<br><sub>-,-,-,-,-</sub> | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.4 | 0.5 | 3.1 |
| David Jones Garcia (SAS) | 52% | 11.6<br><sub>-,-,-,1,-</sub> | 5.2<br><sub>-,-,-,0,-</sub> |  | 2.3<br><sub>-,-,-,2,-</sub> |  | 1.5<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.6 | 0.2 | 0.7 | 8.9 |
| Ja'Kobi Gillespie (SAS) | 52% | 11.3<br><sub>3,-,-,-,-</sub> | 3.8<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>0,-,-,-,-</sub> |  | 1.1<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 6.2 |

</details>

<details><summary>if Tobias Harris plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram (LAC) | 98% | 33.7<br><sub>30,34,-,37,35</sub> | 20.0<br><sub>8,18,-,35,18</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 5.5<br><sub>7,6,-,4,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>4,9,-,4,8</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>0,4,-,2,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.6 | 2.8 | 29.9 |
| Darius Garland (LAC) | 99% | 31.2<br><sub>34,33,20,32,34</sub> | 18.2<br><sub>10,28,8,16,22</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>1,2,3,2,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 6.3<br><sub>8,7,8,7,7</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>1,5,1,1,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.2 | 2.9 | 26.9 |
| Rui Hachimura (LAC) | 99% | 29.1<br><sub>33,32,-,24,30</sub> | 12.9<br><sub>19,17,-,7,16</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 5.0<br><sub>7,2,-,2,11</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>2,1,-,0,0</sub> |  | 1.6<br><sub>3,3,-,1,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.3 | 1.0 | 19.5 |
| Derrick Jones Jr. (LAC) | 99% | 26.6<br><sub>26,28,33,30,25</sub> | 9.5<br><sub>16,11,27,9,6</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>7,3,7,5,6</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>2,0,0,1,3</sub> |  | 1.0<br><sub>1,0,4,0,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.0 | 0.6 | 0.9 | 14.8 |
| Brook Lopez (LAC) | 99% | 23.4<br><sub>28,15,29,26,23</sub> | 11.2<br><sub>14,6,26,1,7</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>6,4,11,7,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>3,2,2,1,1</sub> |  | 1.3<br><sub>1,2,4,0,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.6 | 0.8 | 0.9 | 17.4 |
| Max Strus (LAC) | 99% | 22.4<br><sub>25,30,28,24,21</sub> | 6.9<br><sub>12,3,3,10,5</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>3,5,5,4,4</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 2.2<br><sub>4,4,3,5,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>4,1,1,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.6 | 0.1 | 0.9 | 12.8 |
| Kris Dunn (LAC) | 99% | 19.7<br><sub>21,24,28,21,15</sub> | 5.0<br><sub>9,2,5,5,0</sub> |  | 3.0<br><sub>2,7,2,6,3</sub> |  | 2.6<br><sub>3,1,4,2,4</sub> |  | 0.4<br><sub>1,0,0,1,0</sub> |  | 1.2 | 0.2 | 0.8 | 10.7 |
| Keaton Wagler (LAC) | 99% | 18.0<br><sub>19,15,29,17,16</sub> | 8.9<br><sub>4,9,29,9,10</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>2,2,3,1,8</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>4,1,4,1,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9<br><sub>0,1,4,0,1</sub> |  | 0.5 | 0.2 | 1.4 | 13.6 |
| Kobe Sanders (LAC) | 88% | 14.5<br><sub>6,-,30,7,14</sub> | 5.0<br><sub>0,-,7,2,6</sub> |  | 1.7<br><sub>2,-,5,1,1</sub> |  | 1.1<br><sub>0,-,2,0,0</sub> |  | 0.6<br><sub>0,-,1,0,2</sub> |  | 0.6 | 0.1 | 0.6 | 7.8 |
| Isaiah Jackson (LAC) | 99% | 13.4<br><sub>17,17,14,22,11</sub> | 6.0<br><sub>11,10,11,10,7</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 3.8<br><sub>4,6,5,4,3</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 1.0<br><sub>2,0,2,1,0</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.6 | 0.7 | 10.8 |
| Baba Miller (LAC) | 66% | 11.7<br><sub>-,12,18,-,14</sub> | 5.4<br><sub>-,0,4,-,16</sub> |  | 1.9<br><sub>-,2,6,-,2</sub> |  | 1.1<br><sub>-,1,2,-,0</sub> |  | 0.2<br><sub>-,0,1,-,0</sub> |  | 0.4 | 0.2 | 0.6 | 8.4 |
| Gradey Dick (LAC) | 48% | 9.4<br><sub>-,-,11,-,-</sub> | 3.4<br><sub>-,-,2,-,-</sub> |  | 1.5<br><sub>-,-,2,-,-</sub> |  | 0.5<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 5.3 |
| Jalen Pickett (LAC) | 26% | 6.2<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |
| Blake Wesley (LAC) | 52% | 5.8<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.7 |
| Stephon Castle (SAS) | 99% | 34.2<br><sub>36,-,34,32,36</sub> | 24.1<br><sub>27,-,14,20,15</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>11,-,9,4,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 8.5<br><sub>8,-,4,4,5</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>5,-,3,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.4 | 3.9 | 38.9 |
| Devin Vassell (SAS) | 99% | 33.0<br><sub>36,32,32,35,32</sub> | 17.8<br><sub>17,17,7,16,13</sub> | 14.5 · –<br><sub>o 53% · u 47%</sub> | 4.5<br><sub>4,3,2,3,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 4.1<br><sub>9,3,2,5,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>5,2,1,3,3</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.3 | 0.6 | 1.5 | 26.5 |
| Julian Champagnie (SAS) | 99% | 32.4<br><sub>35,28,21,32,30</sub> | 15.1<br><sub>27,0,6,6,5</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 6.0<br><sub>5,5,2,7,5</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>4,2,2,2,3</sub> |  | 2.6<br><sub>7,0,2,2,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.6 | 1.2 | 23.6 |
| Carter Bryant (SAS) | 98% | 30.2<br><sub>23,26,14,17,22</sub> | 10.5<br><sub>12,5,0,0,7</sub> |  | 5.7<br><sub>5,7,0,2,3</sub> |  | 2.1<br><sub>1,2,0,1,0</sub> |  | 1.7<br><sub>3,1,0,0,1</sub> |  | 0.6 | 0.9 | 1.5 | 18.4 |
| Harrison Barnes (SAS) | 88% | 24.7<br><sub>12,13,-,11,14</sub> | 9.6<br><sub>4,4,-,0,0</sub> |  | 3.2<br><sub>3,0,-,2,2</sub> |  | 1.9<br><sub>1,1,-,3,0</sub> |  | 1.3<br><sub>1,0,-,0,0</sub> |  | 0.7 | 0.2 | 0.9 | 14.6 |
| Tobias Harris (SAS) | 100% | 24.5 | 14.3 | 9.5 · – | 5.2 | 3.5 | 2.0 |  | 1.1 | 0.5 | 0.9 | 0.5 | 1.2 | 21.4 |
| Jordan McLaughlin (SAS) | 76% | 22.6<br><sub>8,12,-,11,6</sub> | 7.7<br><sub>0,4,-,8,0</sub> |  | 3.1<br><sub>1,0,-,1,1</sub> |  | 3.2<br><sub>0,1,-,0,0</sub> |  | 0.9<br><sub>0,0,-,2,0</sub> |  | 1.2 | 0.2 | 1.2 | 14.0 |
| Luke Kornet (SAS) | 99% | 20.7<br><sub>23,13,12,-,-</sub> | 6.8<br><sub>5,4,4,-,-</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 6.2<br><sub>3,3,2,-,-</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>2,0,0,-,-</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.8 | 0.7 | 15.0 |
| Tarris Reed Jr. (SAS) | 63% | 20.4<br><sub>9,-,-,11,9</sub> | 5.7<br><sub>0,-,-,0,0</sub> |  | 8.3<br><sub>3,-,-,6,2</sub> |  | 1.1<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.8 | 1.5 | 15.1 |
| Ja'Kobi Gillespie (SAS) | 52% | 18.2<br><sub>3,-,-,-,-</sub> | 5.7<br><sub>0,-,-,-,-</sub> |  | 2.3<br><sub>0,-,-,-,-</sub> |  | 1.6<br><sub>0,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.6 | 9.5 |
| David Jones Garcia (SAS) | 52% | 17.8<br><sub>-,-,-,1,-</sub> | 8.3<br><sub>-,-,-,0,-</sub> |  | 3.3<br><sub>-,-,-,2,-</sub> |  | 2.3<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.9 | 0.2 | 1.1 | 13.9 |
| Maliq Brown (SAS) | 52% | 16.5<br><sub>-,-,-,-,-</sub> | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.6 | 0.7 | 3.9 |

</details>


### NOP @ SAC
Out: Jonathan Mogbo (SAC), Ben Simmons (SAC), Jaron Pierre Jr. (NOP)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 116.8–113.1 | NOP 60% | 1.67 / 2.50 | SAC +3.5 | 229.5 | SAC +4.5 covers 52%; o231.5 46% |
| Expected (weighted by chance each plays) | 116.9–113.5 | NOP 59% | 1.69 / 2.44 | SAC +3.5 | 230.5 | SAC +4.5 covers 53%; o231.5 48% |
| if Keegan Murray plays | 116.9–113.4 | NOP 60% | 1.68 / 2.47 | SAC +3.5 | 230.5 | SAC +4.5 covers 53%; o231.5 47% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Karlo Matkovic (NOP) | Questionable | 55% | 8.1 | 2.7 | 1.9 | 0.4 | 0.2 | 0.3 | 0.4 | 0.4 | 5.0 | small |
| Bennedict Mathurin (NOP) | Questionable | 55% | 9.7 | 4.6 | 1.6 | 0.8 | 0.3 | 0.3 | 0.1 | 0.6 | 7.0 | small |
| Keegan Murray (SAC) | Questionable | 55% | 30.4 | 11.8 | 5.4 | 1.6 | 1.4 | 0.9 | 1.0 | 1.0 | 18.8 | full tables below |

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson | 91% | 33.5<br><sub>-,38,35,32,39</sub> | 23.7<br><sub>-,34,18,29,31</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>-,12,5,9,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.8<br><sub>-,5,5,3,6</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 0.5<br><sub>-,2,0,2,1</sub> |  | 1.4 | 0.8 | 2.2 | 33.7 |
| Saddiq Bey | 99% | 29.9<br><sub>31,29,32,27,32</sub> | 15.1<br><sub>6,12,20,7,11</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>7,3,4,3,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>5,0,3,4,2</sub> |  | 2.1<br><sub>0,2,3,2,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.2 | 0.9 | 22.3 |
| Michael Porter Jr. | 96% | 29.9<br><sub>37,38,41,32,42</sub> | 16.9<br><sub>23,24,35,21,21</sub> | 19.5 · –<br><sub>o 45% · u 55%</sub> | 6.0<br><sub>7,8,6,6,13</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>3,5,2,1,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 2.5<br><sub>4,6,6,5,3</sub> | 3.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.3 | 1.8 | 25.0 |
| Jeremiah Fears | 99% | 29.7<br><sub>37,37,34,25,24</sub> | 16.5<br><sub>11,21,20,14,4</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>2,3,7,4,2</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.1<br><sub>5,6,10,3,2</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.3<br><sub>1,0,0,2,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.5 | 2.4 | 25.8 |
| Jalen Green | 99% | 28.2<br><sub>-,-,-,28,31</sub> | 15.1<br><sub>-,-,-,19,12</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>-,-,-,2,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>-,-,-,1,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>-,-,-,3,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.3 | 1.9 | 21.9 |
| Herbert Jones | 99% | 24.8<br><sub>32,-,-,15,29</sub> | 6.8<br><sub>2,-,-,3,3</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>5,-,-,3,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>2,-,-,1,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9<br><sub>0,-,-,1,1</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.3 | 0.4 | 1.1 | 11.9 |
| Derik Queen | 99% | 20.6<br><sub>31,19,20,15,24</sub> | 10.8<br><sub>22,7,12,7,14</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 6.4<br><sub>12,4,10,4,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>1,3,1,2,1</sub> |  | 0.4<br><sub>2,1,0,0,0</sub> |  | 1.0 | 1.0 | 1.9 | 19.3 |
| Yves Missi | 98% | 17.6<br><sub>12,-,17,13,20</sub> | 5.1<br><sub>2,-,2,2,7</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 6.2<br><sub>5,-,9,5,5</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 0.9<br><sub>0,-,1,0,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.3 | 1.2 | 0.7 | 12.1 |
| Trendon Watford | 91% | 14.6<br><sub>24,22,18,18,14</sub> | 4.8<br><sub>10,7,2,3,4</sub> |  | 2.9<br><sub>3,6,4,5,0</sub> |  | 1.3<br><sub>1,2,1,2,0</sub> |  | 0.1<br><sub>0,1,0,0,0</sub> |  | 0.4 | 0.4 | 0.9 | 8.9 |
| Bryce McGowens | 66% | 10.1<br><sub>11,34,31,15,-</sub> | 4.0<br><sub>3,18,22,10,-</sub> |  | 1.2<br><sub>3,2,6,1,-</sub> |  | 0.7<br><sub>1,2,3,0,-</sub> |  | 0.3<br><sub>0,4,3,2,-</sub> |  | 0.4 | 0.2 | 0.3 | 5.8 |
| DeAndre Jordan | 35% | 9.0<br><sub>-,26,-,-,-</sub> | 2.6<br><sub>-,3,-,-,-</sub> |  | 3.7<br><sub>-,11,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.4 | 0.4 | 6.7 |
| Terance Mann | 52% | 7.6<br><sub>-,-,-,5,-</sub> | 2.0<br><sub>-,-,-,2,-</sub> |  | 1.0<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.7 |

</details>

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 37.1<br><sub>38,40,34,37,41</sub> | 26.2<br><sub>31,32,23,22,29</sub> | 24.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>6,2,3,3,8</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 7.4<br><sub>5,7,4,5,7</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>2,2,4,2,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.3 | 3.6 | 37.3 |
| De'Andre Hunter | 96% | 34.6<br><sub>30,36,35,37,37</sub> | 16.1<br><sub>4,7,9,26,25</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>3,1,2,10,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>1,3,2,4,1</sub> |  | 2.0<br><sub>0,0,1,3,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.2 | 1.7 | 23.6 |
| Domantas Sabonis | 99% | 30.9<br><sub>31,16,33,30,29</sub> | 15.2<br><sub>14,6,21,8,5</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 13.1<br><sub>19,7,11,13,13</sub> | 11.5<br><sub>o 53% · u 47%</sub> | 5.1<br><sub>3,2,6,4,1</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.3 | 2.5 | 33.3 |
| Zach LaVine | 88% | 29.5<br><sub>-,-,-,-,-</sub> | 17.8<br><sub>-,-,-,-,-</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 2.6<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.3 | 2.0 | 23.5 |
| Precious Achiuwa | 99% | 21.8<br><sub>20,35,7,30,20</sub> | 9.4<br><sub>18,14,2,9,9</sub> |  | 6.1<br><sub>4,8,2,5,7</sub> |  | 1.4<br><sub>1,4,0,2,1</sub> |  | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.0 | 16.9 |
| Maxime Raynaud | 98% | 18.3<br><sub>-,-,11,15,19</sub> | 9.5<br><sub>-,-,6,4,11</sub> |  | 5.3<br><sub>-,-,2,2,3</sub> |  | 1.4<br><sub>-,-,2,5,2</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.4 | 1.0 | 16.1 |
| Leaky Black | 97% | 16.7<br><sub>19,9,22,16,15</sub> | 4.1<br><sub>0,2,9,4,2</sub> |  | 2.8<br><sub>5,2,4,1,2</sub> |  | 1.2<br><sub>1,1,2,0,0</sub> |  | 0.5<br><sub>0,0,1,0,0</sub> |  | 1.1 | 0.5 | 0.4 | 8.0 |
| Malik Monk | 63% | 15.8<br><sub>27,-,-,-,12</sub> | 8.4<br><sub>15,-,-,-,4</sub> |  | 1.4<br><sub>3,-,-,-,1</sub> |  | 2.8<br><sub>1,-,-,-,1</sub> |  | 1.0<br><sub>3,-,-,-,0</sub> |  | 0.5 | 0.3 | 1.2 | 12.6 |
| Gabe Vincent | 88% | 14.3<br><sub>13,14,14,15,17</sub> | 5.6<br><sub>3,12,6,9,0</sub> |  | 1.1<br><sub>1,1,0,0,0</sub> |  | 1.4<br><sub>0,0,1,5,3</sub> |  | 0.8<br><sub>1,3,2,1,0</sub> |  | 0.5 | 0.1 | 0.6 | 8.1 |
| Emanuel Sharp | 99% | 14.0<br><sub>28,12,29,9,11</sub> | 4.9<br><sub>9,6,17,0,9</sub> |  | 1.1<br><sub>2,0,4,1,1</sub> |  | 0.8<br><sub>2,0,1,0,0</sub> |  | 0.7<br><sub>2,2,3,0,1</sub> |  | 0.7 | 0.2 | 0.6 | 6.8 |
| Dylan Cardwell | 76% | 11.2<br><sub>16,30,6,3,-</sub> | 3.1<br><sub>2,10,0,0,-</sub> |  | 4.3<br><sub>4,10,1,1,-</sub> |  | 0.7<br><sub>0,0,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.4 | 0.9 | 0.6 | 8.0 |
| Daeqwon Plowden | 58% | 9.7<br><sub>-,14,19,13,-</sub> | 3.6<br><sub>-,2,2,3,-</sub> |  | 1.1<br><sub>-,1,3,1,-</sub> |  | 0.5<br><sub>-,1,1,0,-</sub> |  | 0.5<br><sub>-,0,0,1,-</sub> |  | 0.3 | 0.1 | 0.3 | 5.2 |
| Alex Karaban | 47% | 6.6<br><sub>-,-,-,-,-</sub> | 1.1<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.4 |

</details>

<details><summary>if Keegan Murray plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson (NOP) | 91% | 33.4<br><sub>-,38,35,32,39</sub> | 23.6<br><sub>-,34,18,29,31</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>-,12,5,9,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.8<br><sub>-,5,5,3,6</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 0.5<br><sub>-,2,0,2,1</sub> |  | 1.4 | 0.8 | 2.2 | 33.6 |
| Saddiq Bey (NOP) | 99% | 29.9<br><sub>31,29,32,27,32</sub> | 15.2<br><sub>6,12,20,7,11</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>7,3,4,3,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>5,0,3,4,2</sub> |  | 2.1<br><sub>0,2,3,2,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.2 | 0.9 | 22.3 |
| Michael Porter Jr. (NOP) | 96% | 29.9<br><sub>37,38,41,32,42</sub> | 16.9<br><sub>23,24,35,21,21</sub> | 19.5 · –<br><sub>o 45% · u 55%</sub> | 5.9<br><sub>7,8,6,6,13</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>3,5,2,1,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 2.5<br><sub>4,6,6,5,3</sub> | 3.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.3 | 1.7 | 25.0 |
| Jeremiah Fears (NOP) | 99% | 29.8<br><sub>37,37,34,25,24</sub> | 16.6<br><sub>11,21,20,14,4</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>2,3,7,4,2</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.1<br><sub>5,6,10,3,2</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.3<br><sub>1,0,0,2,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.5 | 2.4 | 25.9 |
| Jalen Green (NOP) | 99% | 28.2<br><sub>-,-,-,28,31</sub> | 15.1<br><sub>-,-,-,19,12</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>-,-,-,2,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>-,-,-,1,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>-,-,-,3,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.3 | 2.0 | 21.9 |
| Herbert Jones (NOP) | 99% | 24.9<br><sub>32,-,-,15,29</sub> | 6.9<br><sub>2,-,-,3,3</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>5,-,-,3,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>2,-,-,1,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9<br><sub>0,-,-,1,1</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.3 | 0.4 | 1.1 | 11.9 |
| Derik Queen (NOP) | 99% | 20.6<br><sub>31,19,20,15,24</sub> | 10.7<br><sub>22,7,12,7,14</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 6.4<br><sub>12,4,10,4,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>1,3,1,2,1</sub> |  | 0.4<br><sub>2,1,0,0,0</sub> |  | 0.9 | 1.0 | 1.9 | 19.3 |
| Yves Missi (NOP) | 98% | 17.6<br><sub>12,-,17,13,20</sub> | 5.0<br><sub>2,-,2,2,7</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 6.1<br><sub>5,-,9,5,5</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 0.9<br><sub>0,-,1,0,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.3 | 1.2 | 0.7 | 12.1 |
| Trendon Watford (NOP) | 91% | 14.5<br><sub>24,22,18,18,14</sub> | 4.7<br><sub>10,7,2,3,4</sub> |  | 2.9<br><sub>3,6,4,5,0</sub> |  | 1.3<br><sub>1,2,1,2,0</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.4 | 0.4 | 0.9 | 8.9 |
| Bryce McGowens (NOP) | 66% | 10.2<br><sub>11,34,31,15,-</sub> | 4.0<br><sub>3,18,22,10,-</sub> |  | 1.2<br><sub>3,2,6,1,-</sub> |  | 0.7<br><sub>1,2,3,0,-</sub> |  | 0.3<br><sub>0,4,3,2,-</sub> |  | 0.4 | 0.1 | 0.3 | 5.9 |
| DeAndre Jordan (NOP) | 35% | 9.0<br><sub>-,26,-,-,-</sub> | 2.6<br><sub>-,3,-,-,-</sub> |  | 3.7<br><sub>-,11,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.4 | 0.4 | 6.7 |
| Terance Mann (NOP) | 52% | 7.7<br><sub>-,-,-,5,-</sub> | 2.0<br><sub>-,-,-,2,-</sub> |  | 1.0<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.7 |
| Darius Acuff Jr. (SAC) | 99% | 34.4<br><sub>38,40,34,37,41</sub> | 24.7<br><sub>31,32,23,22,29</sub> | 24.5 · –<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>6,2,3,3,8</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 6.7<br><sub>5,7,4,5,7</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>2,2,4,2,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.3 | 3.1 | 34.8 |
| De'Andre Hunter (SAC) | 96% | 31.5<br><sub>30,36,35,37,37</sub> | 14.3<br><sub>4,7,9,26,25</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>3,1,2,10,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>1,3,2,4,1</sub> |  | 1.7<br><sub>0,0,1,3,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.2 | 1.6 | 21.2 |
| Keegan Murray (SAC) | 100% | 30.4<br><sub>18,34,30,36,38</sub> | 11.8<br><sub>2,14,6,17,15</sub> | 13.5 · – | 5.4<br><sub>2,7,5,6,9</sub> | 5.5 | 1.6<br><sub>0,1,3,2,2</sub> |  | 1.4<br><sub>0,1,0,5,2</sub> | 1.5 | 0.9 | 1.0 | 1.0 | 18.8 |
| Domantas Sabonis (SAC) | 99% | 27.9<br><sub>31,16,33,30,29</sub> | 13.6<br><sub>14,6,21,8,5</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 11.8<br><sub>19,7,11,13,13</sub> | 11.5<br><sub>o 53% · u 47%</sub> | 4.6<br><sub>3,2,6,4,1</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.3 | 2.3 | 30.0 |
| Zach LaVine (SAC) | 88% | 26.7<br><sub>-,-,-,-,-</sub> | 15.5<br><sub>-,-,-,-,-</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 2.2<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.7 | 0.3 | 1.9 | 20.7 |
| Precious Achiuwa (SAC) | 99% | 19.1<br><sub>20,35,7,30,20</sub> | 8.5<br><sub>18,14,2,9,9</sub> |  | 5.4<br><sub>4,8,2,5,7</sub> |  | 1.2<br><sub>1,4,0,2,1</sub> |  | 0.2<br><sub>1,0,0,0,0</sub> |  | 0.8 | 0.7 | 0.9 | 15.1 |
| Maxime Raynaud (SAC) | 98% | 17.0<br><sub>-,-,11,15,19</sub> | 8.9<br><sub>-,-,6,4,11</sub> |  | 4.9<br><sub>-,-,2,2,3</sub> |  | 1.2<br><sub>-,-,2,5,2</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.4 | 1.0 | 15.0 |
| Malik Monk (SAC) | 63% | 13.9<br><sub>27,-,-,-,12</sub> | 7.2<br><sub>15,-,-,-,4</sub> |  | 1.3<br><sub>3,-,-,-,1</sub> |  | 2.6<br><sub>1,-,-,-,1</sub> |  | 0.9<br><sub>3,-,-,-,0</sub> |  | 0.4 | 0.2 | 1.1 | 11.1 |
| Leaky Black (SAC) | 97% | 13.7<br><sub>19,9,22,16,15</sub> | 3.4<br><sub>0,2,9,4,2</sub> |  | 2.4<br><sub>5,2,4,1,2</sub> |  | 1.0<br><sub>1,1,2,0,0</sub> |  | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.8 | 0.4 | 0.4 | 6.8 |
| Gabe Vincent (SAC) | 88% | 12.3<br><sub>13,14,14,15,17</sub> | 4.9<br><sub>3,12,6,9,0</sub> |  | 1.0<br><sub>1,1,0,0,0</sub> |  | 1.3<br><sub>0,0,1,5,3</sub> |  | 0.7<br><sub>1,3,2,1,0</sub> |  | 0.5 | 0.1 | 0.6 | 7.2 |
| Emanuel Sharp (SAC) | 99% | 11.6<br><sub>28,12,29,9,11</sub> | 4.1<br><sub>9,6,17,0,9</sub> |  | 1.0<br><sub>2,0,4,1,1</sub> |  | 0.7<br><sub>2,0,1,0,0</sub> |  | 0.5<br><sub>2,2,3,0,1</sub> |  | 0.5 | 0.1 | 0.5 | 5.7 |
| Dylan Cardwell (SAC) | 76% | 8.2<br><sub>16,30,6,3,-</sub> | 2.4<br><sub>2,10,0,0,-</sub> |  | 3.2<br><sub>4,10,1,1,-</sub> |  | 0.5<br><sub>0,0,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.7 | 0.4 | 6.1 |
| Daeqwon Plowden (SAC) | 58% | 8.0<br><sub>-,14,19,13,-</sub> | 3.4<br><sub>-,2,2,3,-</sub> |  | 0.9<br><sub>-,1,3,1,-</sub> |  | 0.4<br><sub>-,1,1,0,-</sub> |  | 0.4<br><sub>-,0,0,1,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.7 |
| Alex Karaban (SAC) | 47% | 6.1<br><sub>-,-,-,-,-</sub> | 1.1<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.4 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-13/`._
