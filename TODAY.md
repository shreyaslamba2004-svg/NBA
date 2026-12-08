# NBA model · Mon 07 Dec 2026 (US date)

Updated **Tue 08 Dec, 11:10 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-07/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| CHA @ TOR | player minutes | Sion James projected 19 min; he's averaged 27 in his last 10 | minutes 19 vs 26 this season; teammates out: Steinbach (~12 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard AST over 11.5 (12+) | MIA @ IND | draftkings | 17.80 | 12.25 | 5.49 | 18.2% | 5.2% | 8.2% | +45.2% | +224.5% | 0.7% |
| Jamal Shead PRA over 24.5 (25+) | CHA @ TOR | draftkings | 14.00 | 11.96 | 7.04 | 14.2% | 6.7% | 8.4% | +17.0% | +98.7% | 0.3% |
| Egor Demin AST over 5.5 (6+) | BKN @ CHI | draftkings | 11.80 | 10.30 | 6.29 | 15.9% | 7.9% | 9.7% | +14.5% | +87.5% | 0.3% |
| Andrew Wiggins PRA over 24.5 (25+) | MIA @ IND | draftkings | 9.50 | 8.35 | 5.17 | 19.4% | 9.8% | 12.0% | +13.7% | +83.9% | 0.4% |
| Scottie Barnes AST over 9.5 (10+) | CHA @ TOR | draftkings | 12.60 | 11.11 | 6.90 | 14.5% | 7.4% | 9.0% | +13.4% | +82.6% | 0.3% |
| Jamal Shead AST over 9.5 (10+) | CHA @ TOR | draftkings | 13.80 | 12.29 | 7.77 | 12.9% | 6.8% | 8.1% | +12.3% | +77.5% | 0.2% |
| Andrew Wiggins PA over 19.5 (20+) | MIA @ IND | draftkings | 8.30 | 7.40 | 4.69 | 21.3% | 11.3% | 13.5% | +12.2% | +77.0% | 0.4% |
| Andrew Wiggins PTS over 19.5 (20+) | MIA @ IND | draftkings | 13.00 | 11.64 | 7.45 | 13.4% | 7.2% | 8.6% | +11.6% | +74.6% | 0.2% |
| Jamal Shead PRA over 19.5 (20+) | CHA @ TOR | draftkings | 5.15 | 4.66 | 3.03 | 33.0% | 18.1% | 21.5% | +10.6% | +70.0% | 0.6% |
| Andrew Wiggins PRA over 29.5 (30+) | MIA @ IND | draftkings | 21.00 | 19.27 | 12.89 | 7.8% | 4.5% | 5.2% | +9.0% | +62.9% | 0.1% |
| Jamal Shead AST over 11.5 (12+) | CHA @ TOR | draftkings | 30.00 | 27.78 | 18.92 | 5.3% | 3.1% | 3.6% | +8.1% | +58.6% | 0.1% |
| Andrew Wiggins PTS over 14.5 (15+) | MIA @ IND | draftkings | 4.55 | 4.24 | 2.94 | 34.1% | 20.5% | 23.6% | +7.2% | +54.9% | 0.5% |
| Scottie Barnes AST over 11.5 (12+) | CHA @ TOR | draftkings | 30.00 | 28.09 | 19.53 | 5.1% | 3.1% | 3.6% | +6.9% | +53.6% | 0.1% |
| Scottie Barnes AST over 7.5 (8+) | CHA @ TOR | draftkings | 4.60 | 4.34 | 3.08 | 32.5% | 20.3% | 23.1% | +6.0% | +49.6% | 0.4% |
| Jamal Shead AST over 7.5 (8+) | CHA @ TOR | draftkings | 5.16 | 4.88 | 3.49 | 28.7% | 18.1% | 20.5% | +5.7% | +47.9% | 0.3% |
| Davion Mitchell PA over 39.5 (40+) | MIA @ IND | draftkings | 17.20 | 16.29 | 11.64 | 8.6% | 5.4% | 6.1% | +5.6% | +47.7% | 0.1% |
| Pascal Siakam PRA over 54.5 (55+) | MIA @ IND | draftkings | 26.00 | 24.69 | 17.77 | 5.6% | 3.6% | 4.0% | +5.3% | +46.3% | 0.1% |
| Jamal Shead PTS over 14.5 (15+) | CHA @ TOR | draftkings | 10.40 | 9.88 | 7.12 | 14.1% | 9.0% | 10.1% | +5.2% | +46.1% | 0.1% |
| Davion Mitchell PRA over 39.5 (40+) | MIA @ IND | draftkings | 9.80 | 9.32 | 6.73 | 14.9% | 9.5% | 10.7% | +5.1% | +45.6% | 0.1% |
| Pascal Siakam PR over 44.5 (45+) | MIA @ IND | draftkings | 13.40 | 12.76 | 9.22 | 10.8% | 7.0% | 7.8% | +5.1% | +45.4% | 0.1% |
| Jamal Shead PR over 14.5 (15+) | CHA @ TOR | draftkings | 6.26 | 5.96 | 4.31 | 23.2% | 14.9% | 16.8% | +5.1% | +45.3% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Tre Jones RA under 11.5 | BKN @ CHI | draftkings | 2.03 | Josh Giddey | 71.9% | 86.1% | +6.6% |
| Tre Jones PRA under 28.5 | BKN @ CHI | draftkings | 1.95 | Josh Giddey | 73.1% | 82.9% | +5.2% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard AST over 7.5 (8+) | MIA @ IND | draftkings | 2.98 | 2.68 | 1.73 | 57.8% | 31.4% | 37.3% | +11.1% | +72.1% | 1.4% |
| Andrew Wiggins PRA over 19.5 (20+) | MIA @ IND | draftkings | 3.69 | 3.46 | 2.43 | 41.2% | 25.3% | 28.9% | +6.6% | +52.0% | 0.6% |
| Andrew Wiggins PA over 14.5 (15+) | MIA @ IND | draftkings | 3.13 | 2.96 | 2.12 | 47.3% | 29.9% | 33.8% | +5.7% | +48.0% | 0.7% |
| Andrew Nembhard AST over 6.5 (7+) | MIA @ IND | draftkings | 2.12 | 2.01 | 1.44 | 69.2% | 44.2% | 49.8% | +5.6% | +46.8% | 1.2% |
| Andrew Wiggins PTS over 9.5 (10+) | MIA @ IND | sportsbet | 1.96 | 1.86 | 1.46 | 68.3% | 49.6% | 53.8% | +5.5% | +34.0% | 1.4% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| MIA @ IND | Tue 08 Dec 11:00 | 120.2–120.2 | MIA 50% | 2.01 / 1.99 | IND +0.5 | 240.5 | IND -3.5 covers 41%; o232.5 66% |
| CHA @ TOR | Tue 08 Dec 11:30 | 108.1–111.9 | CHA 40% | 2.53 / 1.65 | TOR -4.5 | 220.5 | TOR -5.5 covers 46%; o207.5 75% |
| BKN @ CHI | Tue 08 Dec 12:00 | 110.7–117.0 | BKN 33% | 3.04 / 1.49 | CHI -6.5 | 227.5 | CHI -1.5 covers 64%; o226.5 53% |
| GSW @ NOP | Tue 08 Dec 12:00 | 116.6–112.8 | GSW 60% | 1.65 / 2.53 | NOP +4.5 | 229.5 | NOP +2.5 covers 45%; o234.5 39% |

### MIA @ IND
Out: Johnny Furphy (IND), Quenton Jackson (IND), Ben Sheppard (IND), Giannis Antetokounmpo (MIA), Keshad Johnson (MIA)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Davion Mitchell PTS over 15.5 (16+) | MIA @ IND | sportsbet | 2.02 | 1.98 | 1.70 | 58.9% | 48.2% | 50.6% | +2.2% | +19.0% | 0.5% |
| Pascal Siakam PTS over 22.5 (23+) | MIA @ IND | draftkings | 1.93 | 1.92 | 1.86 | 53.9% | 51.7% | 52.2% | +0.9% | +4.2% | 0.2% |

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Davion Mitchell | 99% | 37.4<br><sub>40,36,37,37,37</sub> | 18.0<br><sub>20,12,14,16,16</sub> | 15.5 · 15.5<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>4,1,1,2,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 8.8<br><sub>10,9,9,9,12</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>3,1,1,3,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.3 | 0.4 | 2.7 | 30.0 |
| Bam Adebayo | 99% | 36.3<br><sub>35,37,38,36,35</sub> | 24.1<br><sub>17,25,19,8,23</sub> | 22.5 · 22.5<br><sub>o 51% · u 49%</sub> | 10.8<br><sub>11,7,9,10,13</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>3,0,3,5,9</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.5<br><sub>1,1,2,0,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.6 | 0.7 | 1.9 | 39.2 |
| Klay Thompson | 96% | 29.6<br><sub>31,21,30,28,29</sub> | 17.7<br><sub>7,6,17,27,18</sub> | 15.5 · 15.5<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>0,2,3,3,4</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>1,7,1,1,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 3.4<br><sub>1,2,3,7,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 0.7 | 0.6 | 1.2 | 22.8 |
| Pelle Larsson | 91% | 28.2<br><sub>28,30,30,29,17</sub> | 12.6<br><sub>8,11,12,13,0</sub> | 12.5 · 11.5<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>4,1,4,1,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>1,3,5,3,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>1,1,2,1,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.2 | 1.8 | 19.6 |
| Andrew Wiggins | 99% | 27.7<br><sub>24,24,22,23,18</sub> | 12.9<br><sub>8,7,9,5,8</sub> | 9.5 · 9.5<br><sub>o 54% · u 46%</sub> | 3.8<br><sub>2,4,2,4,1</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>2,2,2,1,0</sub> |  | 1.6<br><sub>0,1,1,1,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.8 | 1.3 | 18.7 |
| Ryan Conwell | 98% | 25.4<br><sub>18,25,18,23,27</sub> | 10.3<br><sub>7,8,6,4,13</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>1,2,2,5,2</sub> |  | 2.0<br><sub>1,1,3,2,3</sub> |  | 1.6<br><sub>1,2,2,0,3</sub> |  | 0.9 | 0.3 | 1.0 | 15.3 |
| Bobby Portis | 99% | 20.6<br><sub>15,15,18,17,14</sub> | 10.0<br><sub>5,9,8,2,8</sub> | 10.5 · 10.5<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>5,2,9,5,8</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 1.3<br><sub>1,0,0,1,1</sub> |  | 1.3<br><sub>1,1,2,0,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.7 | 0.2 | 0.8 | 17.5 |
| Nikola Jovic | 58% | 16.4<br><sub>-,-,-,5,13</sub> | 6.8<br><sub>-,-,-,1,0</sub> |  | 3.2<br><sub>-,-,-,2,1</sub> |  | 1.9<br><sub>-,-,-,0,3</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.4 | 0.8 | 12.0 |
| Myron Gardner | 88% | 16.2<br><sub>5,11,10,10,15</sub> | 5.8<br><sub>0,5,3,2,10</sub> |  | 3.9<br><sub>2,1,1,2,0</sub> |  | 1.2<br><sub>0,0,0,0,0</sub> |  | 0.7<br><sub>0,1,1,0,2</sub> |  | 0.6 | 0.3 | 0.7 | 10.9 |
| Simone Fontecchio | 48% | 14.3<br><sub>6,-,-,-,-</sub> | 7.0<br><sub>0,-,-,-,-</sub> |  | 2.6<br><sub>1,-,-,-,-</sub> |  | 1.1<br><sub>1,-,-,-,-</sub> |  | 1.0<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.6 | 10.7 |
| Tim Hardaway Jr. | 48% | 13.7<br><sub>-,9,4,-,-</sub> | 6.0<br><sub>-,3,0,-,-</sub> |  | 1.5<br><sub>-,0,0,-,-</sub> |  | 0.7<br><sub>-,1,0,-,-</sub> |  | 0.8<br><sub>-,1,0,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 8.2 |
| Dru Smith | 23% | 11.0<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.2 | 0.6 | 7.0 |
| Nick Richards | 26% | 7.4<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.5 | 5.9 |
| Vladislav Goldin | 48% | 7.3<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.6 | 0.5 | 5.4 |

</details>

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Pascal Siakam | 98% | 33.8<br><sub>35,25,30,33,33</sub> | 24.6<br><sub>20,11,14,38,24</sub> | 22.5 · 22.5<br><sub>o 52% · u 48%</sub> | 6.5<br><sub>8,2,5,2,8</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>5,2,4,4,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>2,0,1,3,3</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.3 | 2.0 | 35.1 |
| Andrew Nembhard | 96% | 33.4<br><sub>38,26,38,27,35</sub> | 15.9<br><sub>15,14,9,5,10</sub> | 14.5 · 14.5<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>2,4,1,2,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 8.4<br><sub>6,3,9,5,12</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>2,2,0,1,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.2 | 2.3 | 27.2 |
| Aaron Nesmith | 88% | 30.4<br><sub>-,24,35,34,32</sub> | 13.4<br><sub>-,6,19,6,16</sub> | 12.5 · 12.5<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>-,4,6,5,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>-,0,4,1,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.9<br><sub>-,0,3,1,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.4 | 1.4 | 19.7 |
| Kelly Oubre Jr. | 96% | 26.1<br><sub>28,17,37,31,24</sub> | 12.8<br><sub>20,8,19,17,14</sub> | 11.5 · 11.5<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>4,3,4,4,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.3<br><sub>2,0,0,2,2</sub> |  | 1.3<br><sub>4,0,2,3,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.6 | 1.0 | 18.2 |
| Ivica Zubac | 96% | 25.7<br><sub>26,24,34,30,19</sub> | 11.2<br><sub>14,5,14,5,12</sub> | 11.5 · 12.5<br><sub>o 46% · u 54%</sub> | 10.0<br><sub>15,16,16,11,4</sub> | 10.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>1,2,4,1,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 1.4 | 23.1 |
| Tyrese Haliburton | 98% | 24.2<br><sub>-,-,-,16,-</sub> | 14.1<br><sub>-,-,-,12,-</sub> | 12.5 · 12.5<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>-,-,-,2,-</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 6.9<br><sub>-,-,-,6,-</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>-,-,-,2,-</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.5 | 1.5 | 24.3 |
| Obi Toppin | 96% | 17.2<br><sub>24,15,22,18,16</sub> | 9.9<br><sub>17,2,15,8,8</sub> | 9.5 · 9.5<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>6,3,2,3,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.5<br><sub>4,1,0,0,3</sub> |  | 1.1<br><sub>2,0,3,0,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.4 | 0.2 | 0.9 | 15.1 |
| Braden Smith | 71% | 16.0<br><sub>24,21,-,-,26</sub> | 4.9<br><sub>6,2,-,-,8</sub> |  | 1.8<br><sub>2,1,-,-,4</sub> |  | 3.5<br><sub>6,1,-,-,11</sub> |  | 0.4<br><sub>1,0,-,-,2</sub> |  | 0.8 | 0.2 | 0.9 | 10.2 |
| Jay Huff | 63% | 13.3<br><sub>-,22,-,-,20</sub> | 6.2<br><sub>-,18,-,-,12</sub> |  | 2.5<br><sub>-,1,-,-,4</sub> |  | 0.8<br><sub>-,0,-,-,0</sub> |  | 0.7<br><sub>-,2,-,-,1</sub> |  | 0.3 | 0.8 | 0.6 | 9.5 |
| T.J. McConnell | 86% | 12.5<br><sub>-,-,12,18,-</sub> | 6.7<br><sub>-,-,8,14,-</sub> |  | 1.8<br><sub>-,-,1,3,-</sub> |  | 3.9<br><sub>-,-,2,6,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.7 | 0.2 | 0.9 | 12.4 |
| Jalen Slawson | 96% | 12.2<br><sub>20,21,13,-,12</sub> | 3.9<br><sub>16,4,2,-,4</sub> |  | 2.9<br><sub>10,6,2,-,2</sub> |  | 1.3<br><sub>2,4,1,-,2</sub> |  | 0.2<br><sub>3,0,0,-,0</sub> |  | 0.6 | 0.6 | 0.6 | 8.1 |
| Jarace Walker | 63% | 10.0<br><sub>14,15,10,-,-</sub> | 4.2<br><sub>4,6,3,-,-</sub> |  | 2.5<br><sub>8,5,0,-,-</sub> |  | 1.1<br><sub>3,3,1,-,-</sub> |  | 0.4<br><sub>0,0,1,-,-</sub> |  | 0.4 | 0.2 | 0.6 | 7.8 |
| Larry Nance Jr. | 98% | 8.8<br><sub>4,8,10,15,8</sub> | 3.3<br><sub>0,2,4,11,6</sub> |  | 2.1<br><sub>0,2,5,6,3</sub> |  | 0.6<br><sub>0,2,0,0,0</sub> |  | 0.3<br><sub>0,0,0,1,1</sub> |  | 0.4 | 0.2 | 0.4 | 6.0 |
| Kobe Brown | 67% | 8.0<br><sub>7,-,-,-,-</sub> | 2.9<br><sub>4,-,-,-,-</sub> |  | 1.5<br><sub>0,-,-,-,-</sub> |  | 0.7<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.1 |

</details>


### CHA @ TOR
Out: RJ Barrett (TOR), Trayce Jackson-Davis (TOR), Kawhi Leonard (TOR), PJ Hall (CHA), Kon Knueppel (CHA), Liam McNeeley (CHA), Hannes Steinbach (CHA)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Coby White PTS under 18.5 | CHA @ TOR | pointsbetau | 1.90 | 1.88 | 1.67 | 59.9% | 51.2% | 53.2% | +1.1% | +13.9% | 0.3% |
| Allen Graves PTS under 9.5 | CHA @ TOR | draftkings | 1.93 | 1.92 | 1.77 | 56.5% | 50.7% | 52.0% | +0.1% | +8.7% | 0.0% |

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Miller | 100% | 30.8<br><sub>35,34,33,32,35</sub> | 18.9<br><sub>20,35,4,24,12</sub> | 19.5 · 18.5<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>3,3,1,3,3</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.9<br><sub>5,1,3,6,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>4,4,0,2,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.6 | 2.7 | 25.9 |
| Naz Reid | 100% | 30.6<br><sub>38,35,38,29,32</sub> | 16.5<br><sub>24,18,27,16,9</sub> | 15.5 · 15.5<br><sub>o 49% · u 51%</sub> | 7.1<br><sub>6,8,4,10,3</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>3,2,2,4,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.0<br><sub>3,2,1,2,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.9 | 0.8 | 2.3 | 25.7 |
| Moussa Diabate | 100% | 28.6<br><sub>35,38,-,30,31</sub> | 8.8<br><sub>10,14,-,7,10</sub> | 8.5 · 8.5<br><sub>o 48% · u 52%</sub> | 9.2<br><sub>10,14,-,7,9</sub> | 9.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>3,2,-,6,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.9 | 0.9 | 1.6 | 20.3 |
| Grayson Allen | 100% | 26.8<br><sub>-,-,26,26,27</sub> | 13.6<br><sub>-,-,16,11,10</sub> | 11.5 · 11.5<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>-,-,1,3,9</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.9<br><sub>-,-,2,3,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>-,-,2,3,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.3 | 2.0 | 19.6 |
| Coby White | 100% | 25.3<br><sub>28,25,31,31,30</sub> | 17.6<br><sub>21,11,37,32,25</sub> | 18.5 · 18.5<br><sub>o 46% · u 54%</sub> | 2.9<br><sub>3,5,3,2,3</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 3.5<br><sub>2,6,4,2,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>5,0,5,7,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.7 | 0.2 | 2.6 | 24.1 |
| Grant Williams | 91% | 18.9<br><sub>-,15,22,23,23</sub> | 7.1<br><sub>-,0,7,9,13</sub> | 6.5 · 6.5<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>-,1,4,4,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>-,0,1,0,1</sub> |  | 1.0<br><sub>-,0,2,1,3</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.5 | 0.4 | 0.9 | 11.4 |
| Sion James | 99% | 18.7<br><sub>28,26,23,17,13</sub> | 4.5<br><sub>5,5,2,1,6</sub> |  | 2.9<br><sub>4,5,2,2,6</sub> |  | 1.8<br><sub>4,2,4,0,1</sub> |  | 0.5<br><sub>1,1,0,0,0</sub> |  | 0.6 | 0.1 | 0.8 | 9.1 |
| Dennis Schroder | 63% | 16.9<br><sub>-,-,-,-,-</sub> | 6.3<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.1 | 2.0 | 10.9 |
| Christian Anderson | 96% | 15.2<br><sub>25,28,17,23,22</sub> | 6.0<br><sub>25,15,5,7,4</sub> | 5.5 · 5.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>2,1,2,3,5</sub> |  | 2.3<br><sub>3,4,8,6,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8<br><sub>6,3,1,1,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.5 | 0.2 | 1.4 | 9.9 |
| Ryan Kalkbrenner | 99% | 14.9<br><sub>9,-,26,18,16</sub> | 4.2<br><sub>0,-,8,6,4</sub> | 4.5 · –<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>2,-,6,5,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 0.8<br><sub>0,-,1,3,2</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.3 | 0.8 | 0.6 | 8.9 |
| Royce O'Neale | 64% | 13.2<br><sub>13,23,7,-,-</sub> | 3.8<br><sub>0,0,0,-,-</sub> |  | 2.1<br><sub>1,6,2,-,-</sub> |  | 0.7<br><sub>1,2,0,-,-</sub> |  | 0.5<br><sub>0,0,0,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 6.6 |
| Tidjane Salaun | 88% | 9.8<br><sub>17,8,-,11,11</sub> | 3.3<br><sub>0,4,-,2,6</sub> |  | 2.3<br><sub>5,1,-,6,1</sub> |  | 0.4<br><sub>1,0,-,0,1</sub> |  | 0.3<br><sub>0,1,-,0,1</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |

</details>

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Scottie Barnes | 100% | 35.2<br><sub>38,36,38,38,-</sub> | 26.2<br><sub>31,34,41,39,-</sub> | 25.5 · 25.5<br><sub>o 49% · u 51%</sub> | 6.4<br><sub>5,1,10,4,-</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 6.4<br><sub>8,5,4,9,-</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.2<br><sub>2,2,2,2,-</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.6 | 1.3 | 2.9 | 39.1 |
| Immanuel Quickley | 100% | 32.0<br><sub>32,38,33,33,-</sub> | 17.9<br><sub>13,24,18,15,-</sub> | 17.5 · 18.5<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>3,10,1,3,-</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 7.0<br><sub>6,14,14,9,-</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.6<br><sub>2,4,3,3,-</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.1 | 1.6 | 28.6 |
| Ja'Kobe Walter | 100% | 29.0<br><sub>36,24,36,34,20</sub> | 11.5<br><sub>15,3,15,12,8</sub> | 11.5 · 11.5<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>6,3,4,2,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>2,3,2,1,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>2,0,3,1,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.2 | 0.9 | 16.7 |
| Allen Graves | 100% | 27.1<br><sub>31,33,23,29,37</sub> | 9.4<br><sub>7,9,7,12,25</sub> | 9.5 · 9.5<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>2,9,3,7,8</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>0,1,1,0,3</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.2<br><sub>2,3,1,2,3</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.4 | 0.8 | 15.6 |
| Jakob Poeltl | 100% | 26.9<br><sub>28,35,27,28,30</sub> | 11.1<br><sub>15,17,6,11,16</sub> | 9.5 · 9.5<br><sub>o 52% · u 48%</sub> | 7.2<br><sub>10,9,7,8,10</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>3,2,3,2,5</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.0 | 1.4 | 20.6 |
| Jamal Shead | 99% | 24.3<br><sub>26,18,20,19,37</sub> | 9.3<br><sub>11,4,4,10,23</sub> | 6.5 · 6.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>2,2,3,0,1</sub> |  | 6.0<br><sub>6,7,6,3,9</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 1.1<br><sub>3,0,0,2,2</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.0 | 0.2 | 1.6 | 17.1 |
| Collin Murray-Boyles | 88% | 24.2<br><sub>24,25,27,25,-</sub> | 10.2<br><sub>6,19,18,6,-</sub> | 9.5 · 9.5<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>10,7,5,5,-</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>1,1,0,1,-</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.4<br><sub>0,1,0,0,-</sub> | 0.5<br><sub>o 31% · u 69%</sub> | 1.3 | 1.0 | 1.5 | 17.0 |
| Jamison Battle | 99% | 21.2<br><sub>13,23,21,24,31</sub> | 8.8<br><sub>13,9,2,6,10</sub> |  | 2.9<br><sub>2,3,4,4,7</sub> |  | 0.7<br><sub>0,0,1,0,0</sub> |  | 1.4<br><sub>3,1,0,1,2</sub> |  | 0.5 | 0.1 | 0.6 | 12.3 |
| Alijah Martin | 83% | 13.0<br><sub>8,7,5,-,32</sub> | 4.6<br><sub>0,5,0,-,12</sub> |  | 1.7<br><sub>2,0,0,-,3</sub> |  | 0.8<br><sub>0,0,0,-,3</sub> |  | 0.5<br><sub>0,1,0,-,0</sub> |  | 0.6 | 0.2 | 0.7 | 7.2 |
| Malachi Smith | 64% | 12.1<br><sub>-,-,-,-,16</sub> | 4.1<br><sub>-,-,-,-,10</sub> |  | 1.8<br><sub>-,-,-,-,3</sub> |  | 1.5<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.5 | 7.4 |
| Kyle Anderson | 48% | 8.6<br><sub>-,-,-,-,10</sub> | 2.6<br><sub>-,-,-,-,2</sub> |  | 1.4<br><sub>-,-,-,-,3</sub> |  | 1.4<br><sub>-,-,-,-,3</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.3 | 0.4 | 5.4 |
| Nate Bittle | 80% | 7.9<br><sub>-,-,-,-,9</sub> | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.5 | 0.7 | 0.6 |
| Jaden Bradley | 48% | 7.5<br><sub>-,-,-,-,13</sub> | 2.7<br><sub>-,-,-,-,3</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 4.9 |

</details>


### BKN @ CHI
Out: Tobe Awaka (CHI), Norman Powell (CHI), Caleb Wilson (CHI), Chaney Johnson (BKN), Drake Powell (BKN), Ben Saraf (BKN), Nolan Traore (BKN), Moritz Wagner (BKN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.7–117.0 | BKN 33% | 3.04 / 1.49 | CHI -6.5 | 227.5 | CHI -1.5 covers 64%; o226.5 53% |
| Expected (weighted by chance each plays) | 110.8–117.6 | BKN 32% | 3.13 / 1.47 | CHI -6.5 | 228.5 | CHI -1.5 covers 65%; o226.5 54% |
| if Josh Giddey plays | 111.1–119.8 | BKN 27% | 3.68 / 1.37 | CHI -8.5 | 230.5 | CHI -1.5 covers 70%; o226.5 59% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Josh Giddey (CHI) | Doubtful | 20% | 28.7 | 13.1 | 7.1 | 9.6 | 1.4 | 0.9 | 0.6 | 3.1 | 29.8 | full tables below |

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Michael Porter Jr. | 96% | 35.9<br><sub>34,31,37,38,41</sub> | 22.9<br><sub>12,17,23,24,35</sub> | 21.5 · –<br><sub>o 51% · u 49%</sub> | 6.9<br><sub>11,2,7,8,6</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 2.9<br><sub>4,0,3,5,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>2,3,4,6,6</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.4 | 2.5 | 32.7 |
| Julius Randle | 99% | 35.4<br><sub>39,31,35,35,37</sub> | 23.0<br><sub>28,21,28,20,18</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 6.4<br><sub>9,5,6,6,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 5.1<br><sub>3,5,3,4,7</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>2,0,3,4,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.2 | 3.6 | 34.5 |
| Mikel Brown Jr. | 98% | 28.9<br><sub>23,25,26,31,29</sub> | 14.5<br><sub>6,21,9,9,24</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>2,2,0,2,6</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>2,2,5,6,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>0,4,1,1,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.2 | 2.2 | 21.7 |
| Day'Ron Sharpe | 99% | 27.6<br><sub>31,20,29,28,28</sub> | 11.8<br><sub>11,7,19,15,8</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 9.5<br><sub>14,4,12,6,3</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>5,2,5,0,8</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 0.3<br><sub>1,0,1,0,0</sub> | 0.5<br><sub>o 31% · u 69%</sub> | 1.6 | 1.1 | 2.0 | 25.8 |
| Noah Clowney | 99% | 25.6<br><sub>27,21,24,21,27</sub> | 10.6<br><sub>17,6,8,15,12</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>5,3,4,2,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.5<br><sub>1,3,2,2,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>3,1,2,4,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.7 | 0.7 | 1.2 | 16.4 |
| Danny Wolf | 96% | 25.0<br><sub>19,22,24,25,27</sub> | 9.9<br><sub>5,5,3,3,11</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 5.7<br><sub>0,2,2,6,11</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>1,3,1,2,1</sub> |  | 1.3<br><sub>1,1,1,1,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.7 | 1.5 | 17.9 |
| Egor Demin | 99% | 24.0<br><sub>25,17,22,20,18</sub> | 10.8<br><sub>15,7,16,9,3</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>3,1,2,2,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>4,1,3,3,6</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>0,1,4,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.4 | 1.8 | 17.1 |
| Keon Ellis | 97% | 23.0<br><sub>23,17,24,21,24</sub> | 5.7<br><sub>7,0,6,4,8</sub> |  | 2.4<br><sub>2,1,4,1,4</sub> |  | 1.8<br><sub>3,1,4,1,2</sub> |  | 0.8<br><sub>1,0,1,1,2</sub> |  | 1.2 | 0.6 | 0.7 | 9.9 |
| Grant Nelson | 96% | 12.9<br><sub>13,21,20,21,9</sub> | 3.0<br><sub>1,0,6,2,0</sub> |  | 2.9<br><sub>6,5,2,4,3</sub> |  | 1.3<br><sub>0,4,1,2,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.7 | 0.7 | 7.2 |
| Terance Mann | 52% | 12.6<br><sub>2,7,-,-,-</sub> | 2.9<br><sub>0,2,-,-,-</sub> |  | 1.6<br><sub>0,0,-,-,-</sub> |  | 1.2<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 5.6 |
| Josh Minott | 47% | 10.0<br><sub>-,9,-,-,-</sub> | 4.8<br><sub>-,3,-,-,-</sub> |  | 1.8<br><sub>-,1,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.6<br><sub>-,1,-,-,-</sub> |  | 0.6 | 0.4 | 0.5 | 7.1 |
| Tyler Bilodeau | 38% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.8 |

</details>

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Matas Buzelis | 99% | 31.7<br><sub>27,34,35,32,30</sub> | 20.5<br><sub>15,24,22,26,16</sub> | 20.5 · –<br><sub>o 46% · u 54%</sub> | 5.8<br><sub>6,5,7,5,4</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>0,0,0,3,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.4<br><sub>4,0,2,3,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.8 | 1.2 | 2.3 | 29.0 |
| Jalen Smith | 99% | 29.3<br><sub>25,-,30,31,26</sub> | 16.2<br><sub>11,-,9,26,13</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 8.8<br><sub>6,-,12,1,10</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>4,-,3,4,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>1,-,2,6,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.7 | 1.0 | 1.5 | 28.0 |
| Buddy Hield | 93% | 26.9<br><sub>27,27,32,17,30</sub> | 13.9<br><sub>17,9,19,6,17</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 4.1<br><sub>5,4,6,1,8</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>0,4,8,0,1</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.5<br><sub>4,3,5,2,5</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.3 | 1.6 | 21.1 |
| Isaac Okoro | 99% | 26.7<br><sub>27,31,24,27,18</sub> | 9.0<br><sub>12,10,4,2,5</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>4,3,2,5,0</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>3,0,1,2,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.1<br><sub>3,1,0,0,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.5 | 1.0 | 14.1 |
| Tre Jones | 99% | 24.2<br><sub>27,20,36,20,19</sub> | 14.1<br><sub>16,10,19,16,13</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 3.1<br><sub>4,4,2,3,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 6.3<br><sub>9,8,8,7,1</sub> | 8.5<br><sub>o 41% · u 59%</sub> | 0.6<br><sub>1,0,0,0,0</sub> |  | 1.0 | 0.2 | 1.6 | 23.5 |
| Jordan Hawkins | 88% | 21.6<br><sub>18,21,16,31,21</sub> | 10.4<br><sub>19,10,10,18,0</sub> |  | 2.6<br><sub>1,3,3,4,1</sub> |  | 1.9<br><sub>2,2,0,3,2</sub> |  | 1.5<br><sub>4,3,1,5,0</sub> |  | 0.7 | 0.3 | 1.0 | 14.9 |
| Nic Claxton | 98% | 20.8<br><sub>23,29,18,17,17</sub> | 8.6<br><sub>6,10,7,4,4</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>6,2,2,3,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>0,0,1,3,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 1.1 | 15.9 |
| Patrick Williams | 96% | 19.3<br><sub>19,15,24,17,14</sub> | 7.3<br><sub>7,11,5,8,6</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>5,1,4,6,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>2,0,1,0,0</sub> |  | 0.9<br><sub>1,3,1,2,2</sub> |  | 0.7 | 0.3 | 1.1 | 11.8 |
| Noa Essengue | 98% | 17.3<br><sub>4,11,13,17,25</sub> | 7.4<br><sub>6,5,6,11,9</sub> |  | 4.0<br><sub>2,0,3,5,4</sub> |  | 0.9<br><sub>0,2,1,1,0</sub> |  | 0.8<br><sub>1,1,0,2,1</sub> |  | 0.8 | 0.3 | 0.9 | 12.3 |
| Jaylin Sellers | 83% | 12.8<br><sub>22,-,-,-,-</sub> | 5.4<br><sub>9,-,-,-,-</sub> |  | 1.6<br><sub>2,-,-,-,-</sub> |  | 2.3<br><sub>4,-,-,-,-</sub> |  | 0.7<br><sub>1,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.8 | 9.2 |
| Zach Collins | 58% | 12.6<br><sub>-,19,-,-,3</sub> | 5.5<br><sub>-,6,-,-,5</sub> |  | 3.3<br><sub>-,3,-,-,1</sub> |  | 1.5<br><sub>-,2,-,-,1</sub> |  | 0.4<br><sub>-,2,-,-,1</sub> |  | 0.4 | 0.4 | 0.7 | 10.4 |
| Leonard Miller | 52% | 12.1<br><sub>-,-,-,-,9</sub> | 5.8<br><sub>-,-,-,-,4</sub> |  | 3.1<br><sub>-,-,-,-,4</sub> |  | 0.9<br><sub>-,-,-,-,2</sub> |  | 0.5<br><sub>-,-,-,-,1</sub> |  | 0.4 | 0.4 | 0.6 | 9.8 |
| Orlando Robinson | 25% | 9.3<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.6 | 7.3 |
| Dailyn Swain | 52% | 9.1<br><sub>-,-,12,-,3</sub> | 3.9<br><sub>-,-,7,-,0</sub> |  | 1.4<br><sub>-,-,1,-,0</sub> |  | 1.2<br><sub>-,-,1,-,1</sub> |  | 0.3<br><sub>-,-,1,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 6.4 |

</details>

<details><summary>if Josh Giddey plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Michael Porter Jr. (BKN) | 96% | 36.0<br><sub>34,31,37,38,41</sub> | 22.9<br><sub>12,17,23,24,35</sub> | 21.5 · –<br><sub>o 51% · u 49%</sub> | 6.9<br><sub>11,2,7,8,6</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 2.9<br><sub>4,0,3,5,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>2,3,4,6,6</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.4 | 2.5 | 32.7 |
| Julius Randle (BKN) | 99% | 35.4<br><sub>39,31,35,35,37</sub> | 23.1<br><sub>28,21,28,20,18</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 6.4<br><sub>9,5,6,6,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 5.1<br><sub>3,5,3,4,7</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>2,0,3,4,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.2 | 3.5 | 34.6 |
| Mikel Brown Jr. (BKN) | 98% | 28.8<br><sub>23,25,26,31,29</sub> | 14.5<br><sub>6,21,9,9,24</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>2,2,0,2,6</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>2,2,5,6,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>0,4,1,1,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.2 | 2.1 | 21.7 |
| Day'Ron Sharpe (BKN) | 99% | 27.6<br><sub>31,20,29,28,28</sub> | 11.8<br><sub>11,7,19,15,8</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 9.4<br><sub>14,4,12,6,3</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>5,2,5,0,8</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 0.3<br><sub>1,0,1,0,0</sub> | 0.5<br><sub>o 31% · u 69%</sub> | 1.6 | 1.1 | 2.0 | 25.6 |
| Noah Clowney (BKN) | 99% | 25.6<br><sub>27,21,24,21,27</sub> | 10.6<br><sub>17,6,8,15,12</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>5,3,4,2,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.5<br><sub>1,3,2,2,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>3,1,2,4,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.7 | 0.7 | 1.2 | 16.4 |
| Danny Wolf (BKN) | 96% | 25.1<br><sub>19,22,24,25,27</sub> | 9.9<br><sub>5,5,3,3,11</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 5.8<br><sub>0,2,2,6,11</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>1,3,1,2,1</sub> |  | 1.3<br><sub>1,1,1,1,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.7 | 1.5 | 18.0 |
| Egor Demin (BKN) | 99% | 24.0<br><sub>25,17,22,20,18</sub> | 10.9<br><sub>15,7,16,9,3</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>3,1,2,2,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>4,1,3,3,6</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>0,1,4,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.4 | 1.8 | 17.1 |
| Keon Ellis (BKN) | 97% | 23.1<br><sub>23,17,24,21,24</sub> | 5.8<br><sub>7,0,6,4,8</sub> |  | 2.4<br><sub>2,1,4,1,4</sub> |  | 1.7<br><sub>3,1,4,1,2</sub> |  | 0.8<br><sub>1,0,1,1,2</sub> |  | 1.2 | 0.6 | 0.7 | 9.9 |
| Grant Nelson (BKN) | 96% | 12.9<br><sub>13,21,20,21,9</sub> | 3.0<br><sub>1,0,6,2,0</sub> |  | 2.9<br><sub>6,5,2,4,3</sub> |  | 1.3<br><sub>0,4,1,2,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.7 | 0.7 | 7.2 |
| Terance Mann (BKN) | 52% | 12.7<br><sub>2,7,-,-,-</sub> | 2.9<br><sub>0,2,-,-,-</sub> |  | 1.6<br><sub>0,0,-,-,-</sub> |  | 1.2<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 5.7 |
| Josh Minott (BKN) | 47% | 10.2<br><sub>-,9,-,-,-</sub> | 4.8<br><sub>-,3,-,-,-</sub> |  | 1.8<br><sub>-,1,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.6 | 0.4 | 0.5 | 7.2 |
| Tyler Bilodeau (BKN) | 38% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Matas Buzelis (CHI) | 99% | 29.6<br><sub>27,34,35,32,30</sub> | 19.5<br><sub>15,24,22,26,16</sub> | 20.5 · –<br><sub>o 46% · u 54%</sub> | 5.3<br><sub>6,5,7,5,4</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>0,0,0,3,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.4<br><sub>4,0,2,3,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.8 | 1.2 | 2.0 | 27.0 |
| Josh Giddey (CHI) | 100% | 28.7<br><sub>22,34,-,31,26</sub> | 13.1<br><sub>4,12,-,6,12</sub> |  | 7.1<br><sub>2,11,-,4,7</sub> |  | 9.6<br><sub>11,7,-,12,5</sub> |  | 1.4<br><sub>0,0,-,0,2</sub> |  | 0.9 | 0.6 | 3.1 | 29.8 |
| Jalen Smith (CHI) | 99% | 26.4<br><sub>25,-,30,31,26</sub> | 15.0<br><sub>11,-,9,26,13</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 7.7<br><sub>6,-,12,1,10</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>4,-,3,4,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>1,-,2,6,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.7 | 1.0 | 1.4 | 25.0 |
| Buddy Hield (CHI) | 93% | 23.8<br><sub>27,27,32,17,30</sub> | 12.9<br><sub>17,9,19,6,17</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>5,4,6,1,8</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>0,4,8,0,1</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>4,3,5,2,5</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.2 | 1.4 | 18.8 |
| Isaac Okoro (CHI) | 99% | 23.6<br><sub>27,31,24,27,18</sub> | 8.2<br><sub>12,10,4,2,5</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>4,3,2,5,0</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>3,0,1,2,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9<br><sub>3,1,0,0,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.4 | 0.8 | 12.5 |
| Tre Jones (CHI) | 99% | 21.7<br><sub>27,20,36,20,19</sub> | 13.0<br><sub>16,10,19,16,13</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>4,4,2,3,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>9,8,8,7,1</sub> | 8.5<br><sub>o 41% · u 59%</sub> | 0.5<br><sub>1,0,0,0,0</sub> |  | 1.0 | 0.2 | 1.5 | 20.6 |
| Nic Claxton (CHI) | 98% | 18.9<br><sub>23,29,18,17,17</sub> | 7.8<br><sub>6,10,7,4,4</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>6,2,2,3,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>0,0,1,3,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 0.9 | 14.3 |
| Jordan Hawkins (CHI) | 88% | 18.0<br><sub>18,21,16,31,21</sub> | 8.8<br><sub>19,10,10,18,0</sub> |  | 2.2<br><sub>1,3,3,4,1</sub> |  | 1.4<br><sub>2,2,0,3,2</sub> |  | 1.3<br><sub>4,3,1,5,0</sub> |  | 0.5 | 0.3 | 0.8 | 12.3 |
| Patrick Williams (CHI) | 96% | 17.3<br><sub>19,15,24,17,14</sub> | 6.8<br><sub>7,11,5,8,6</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>5,1,4,6,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.3<br><sub>2,0,1,0,0</sub> |  | 0.8<br><sub>1,3,1,2,2</sub> |  | 0.7 | 0.3 | 0.9 | 10.7 |
| Noa Essengue (CHI) | 98% | 14.0<br><sub>4,11,13,17,25</sub> | 6.4<br><sub>6,5,6,11,9</sub> |  | 3.2<br><sub>2,0,3,5,4</sub> |  | 0.7<br><sub>0,2,1,1,0</sub> |  | 0.6<br><sub>1,1,0,2,1</sub> |  | 0.7 | 0.3 | 0.8 | 10.3 |
| Leonard Miller (CHI) | 52% | 9.6<br><sub>-,-,-,-,9</sub> | 4.8<br><sub>-,-,-,-,4</sub> |  | 2.5<br><sub>-,-,-,-,4</sub> |  | 0.7<br><sub>-,-,-,-,2</sub> |  | 0.3<br><sub>-,-,-,-,1</sub> |  | 0.3 | 0.3 | 0.5 | 7.9 |
| Zach Collins (CHI) | 58% | 9.2<br><sub>-,19,-,-,3</sub> | 4.0<br><sub>-,6,-,-,5</sub> |  | 2.4<br><sub>-,3,-,-,1</sub> |  | 1.0<br><sub>-,2,-,-,1</sub> |  | 0.2<br><sub>-,2,-,-,1</sub> |  | 0.3 | 0.3 | 0.5 | 7.4 |
| Jaylin Sellers (CHI) | 83% | 8.0<br><sub>22,-,-,-,-</sub> | 3.7<br><sub>9,-,-,-,-</sub> |  | 1.0<br><sub>2,-,-,-,-</sub> |  | 1.3<br><sub>4,-,-,-,-</sub> |  | 0.4<br><sub>1,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.0 |
| Orlando Robinson (CHI) | 25% | 7.2<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Dailyn Swain (CHI) | 52% | 6.4<br><sub>-,-,12,-,3</sub> | 2.9<br><sub>-,-,7,-,0</sub> |  | 1.0<br><sub>-,-,1,-,0</sub> |  | 0.8<br><sub>-,-,1,-,1</sub> |  | 0.2<br><sub>-,-,1,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.6 |

</details>


### GSW @ NOP
Out: Bennedict Mathurin (NOP), Karlo Matkovic (NOP), Jaron Pierre Jr. (NOP), Jimmy Butler III (GSW), Moses Moody (GSW), Gary Payton II (GSW), Kristaps Porzingis (GSW)

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 98% | 32.5<br><sub>38,32,35,34,36</sub> | 16.7<br><sub>18,13,16,24,21</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>7,2,4,2,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>2,6,4,2,5</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>4,3,3,5,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.4 | 1.6 | 25.1 |
| Yaxel Lendeborg | 99% | 32.3<br><sub>34,31,30,38,34</sub> | 18.9<br><sub>12,15,18,26,22</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 7.4<br><sub>8,8,7,8,8</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 3.6<br><sub>3,2,2,6,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>1,0,1,3,4</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.9 | 2.9 | 29.8 |
| Draymond Green | 98% | 24.5<br><sub>27,26,27,26,24</sub> | 5.5<br><sub>9,6,3,6,7</sub> | 4.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>6,4,5,5,0</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>3,11,2,2,1</sub> | 6.5<br><sub>o 40% · u 60%</sub> | 0.7<br><sub>3,2,0,2,1</sub> | 0.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.8 | 1.9 | 15.3 |
| Stephen Curry | 98% | 23.8<br><sub>-,-,-,-,-</sub> | 20.3<br><sub>-,-,-,-,-</sub> | 24.5 · –<br><sub>o 44% · u 56%</sub> | 2.9<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 3.5<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.3<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.4 | 2.0 | 26.7 |
| De'Anthony Melton | 99% | 23.0<br><sub>27,27,27,30,24</sub> | 10.8<br><sub>2,24,17,3,13</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 3.3<br><sub>3,4,7,6,1</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>7,7,3,9,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>0,8,5,1,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.4 | 0.6 | 1.6 | 17.0 |
| Gui Santos | 98% | 17.1<br><sub>23,24,8,17,25</sub> | 7.2<br><sub>13,22,5,4,9</sub> |  | 3.5<br><sub>5,3,2,0,5</sub> |  | 1.7<br><sub>3,1,0,2,3</sub> |  | 0.7<br><sub>3,2,1,0,1</sub> |  | 0.7 | 0.3 | 1.0 | 12.3 |
| Charles Bassey | 98% | 15.2<br><sub>26,22,23,23,22</sub> | 8.0<br><sub>13,10,12,17,7</sub> | 10.5 · –<br><sub>o 43% · u 57%</sub> | 6.0<br><sub>9,7,5,12,6</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 0.7<br><sub>3,1,2,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 1.0 | 14.7 |
| Brandon Williams | 91% | 15.1<br><sub>-,13,13,14,18</sub> | 9.7<br><sub>-,14,6,9,15</sub> |  | 2.0<br><sub>-,2,2,3,4</sub> |  | 2.3<br><sub>-,3,2,5,2</sub> |  | 0.6<br><sub>-,0,1,1,1</sub> |  | 0.6 | 0.3 | 1.3 | 14.0 |
| Al Horford | 99% | 14.2<br><sub>18,13,20,16,16</sub> | 4.9<br><sub>7,2,6,2,5</sub> |  | 3.4<br><sub>3,2,9,7,5</sub> |  | 1.4<br><sub>2,2,4,1,3</sub> |  | 0.7<br><sub>1,0,2,0,1</sub> |  | 0.4 | 0.8 | 0.4 | 9.7 |
| Georges Niang | 99% | 13.8<br><sub>8,19,14,20,14</sub> | 6.2<br><sub>0,11,0,9,5</sub> |  | 2.0<br><sub>1,3,0,4,0</sub> |  | 0.9<br><sub>0,2,0,2,0</sub> |  | 0.9<br><sub>0,3,0,3,1</sub> |  | 0.3 | 0.1 | 0.6 | 9.1 |
| Will Richard | 99% | 13.6<br><sub>17,17,22,9,12</sub> | 4.4<br><sub>3,3,2,3,0</sub> |  | 1.7<br><sub>2,2,2,2,4</sub> |  | 0.8<br><sub>2,1,2,1,2</sub> |  | 0.5<br><sub>1,1,0,1,0</sub> |  | 0.8 | 0.1 | 0.5 | 7.0 |
| LJ Cryer | 52% | 7.2<br><sub>11,-,2,-,-</sub> | 3.6<br><sub>3,-,2,-,-</sub> |  | 0.5<br><sub>0,-,0,-,-</sub> |  | 0.8<br><sub>2,-,0,-,-</sub> |  | 0.5<br><sub>1,-,0,-,-</sub> |  | 0.2 | 0.0 | 0.3 | 4.9 |
| Graham Ike | 72% | 6.5<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.4 | 5.3 |
| Malevy Leons | 52% | 5.6<br><sub>-,-,2,-,-</sub> | 1.8<br><sub>-,-,0,-,-</sub> |  | 1.1<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 3.3 |

</details>

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trey Murphy III | 98% | 31.5<br><sub>35,34,35,-,35</sub> | 16.7<br><sub>9,25,30,-,21</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>9,2,5,-,6</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>2,0,3,-,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>1,3,4,-,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.4 | 0.4 | 1.7 | 24.6 |
| Zion Williamson | 88% | 30.9<br><sub>40,31,-,38,35</sub> | 20.2<br><sub>25,25,-,34,18</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>4,7,-,12,5</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>0,5,-,5,5</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 0.2<br><sub>0,0,-,2,0</sub> |  | 1.2 | 0.7 | 2.4 | 29.4 |
| Jeremiah Fears | 99% | 30.5<br><sub>40,28,37,37,34</sub> | 15.3<br><sub>7,11,11,21,20</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>7,1,2,3,7</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.5<br><sub>11,4,5,6,10</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>0,0,1,0,0</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.6 | 0.5 | 2.9 | 25.3 |
| Saddiq Bey | 99% | 28.4<br><sub>40,25,31,29,32</sub> | 14.0<br><sub>21,8,6,12,20</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>4,6,7,3,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.4<br><sub>3,3,5,0,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.9<br><sub>2,0,0,2,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.9 | 0.2 | 0.9 | 20.8 |
| Jalen Green | 99% | 23.6<br><sub>19,24,30,-,-</sub> | 11.6<br><sub>5,15,13,-,-</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>1,4,5,-,-</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.7<br><sub>0,2,5,-,-</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.3<br><sub>1,2,0,-,-</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.3 | 1.9 | 17.5 |
| Herbert Jones | 99% | 22.2<br><sub>21,34,32,-,-</sub> | 6.7<br><sub>7,7,2,-,-</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>3,6,5,-,-</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>4,3,2,-,-</sub> |  | 0.8<br><sub>1,1,0,-,-</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 1.3 | 0.3 | 1.2 | 11.3 |
| Derik Queen | 99% | 18.9<br><sub>21,16,31,19,20</sub> | 10.3<br><sub>11,11,22,7,12</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>9,8,12,4,10</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>2,2,1,3,1</sub> |  | 0.4<br><sub>0,0,2,1,0</sub> |  | 0.8 | 0.8 | 2.1 | 18.6 |
| Jordan Poole | 96% | 18.5<br><sub>27,23,24,19,19</sub> | 9.7<br><sub>28,16,23,10,6</sub> |  | 1.7<br><sub>0,5,1,2,0</sub> |  | 2.4<br><sub>3,2,0,3,2</sub> |  | 1.4<br><sub>6,3,3,2,1</sub> |  | 0.7 | 0.2 | 1.4 | 13.8 |
| Yves Missi | 98% | 16.4<br><sub>22,31,12,-,17</sub> | 5.0<br><sub>4,2,2,-,2</sub> | 5.5 · –<br><sub>o 46% · u 54%</sub> | 5.6<br><sub>8,12,5,-,9</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 1.0<br><sub>0,4,0,-,1</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.3 | 1.0 | 0.7 | 11.6 |
| Trendon Watford | 91% | 13.2<br><sub>-,18,24,22,18</sub> | 4.9<br><sub>-,0,10,7,2</sub> |  | 2.7<br><sub>-,6,3,6,4</sub> |  | 1.2<br><sub>-,3,1,2,1</sub> |  | 0.1<br><sub>-,0,0,1,0</sub> |  | 0.4 | 0.3 | 0.9 | 8.8 |
| Bryce McGowens | 80% | 12.2<br><sub>6,-,11,34,31</sub> | 5.2<br><sub>2,-,3,18,22</sub> |  | 1.5<br><sub>1,-,3,2,6</sub> |  | 0.8<br><sub>1,-,1,2,3</sub> |  | 0.5<br><sub>0,-,0,4,3</sub> |  | 0.5 | 0.1 | 0.4 | 7.5 |
| DeAndre Jordan | 38% | 8.1<br><sub>-,-,-,26,-</sub> | 2.2<br><sub>-,-,-,3,-</sub> |  | 3.2<br><sub>-,-,-,11,-</sub> |  | 0.4<br><sub>-,-,-,1,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.4 | 5.8 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-07/`._
