# NBA model · Mon 21 Dec 2026 (US date)

Updated **Tue 22 Dec, 11:24 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-21/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

2 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| POR @ BKN | player minutes | Egor Demin projected 32 min; most in his last 10 games is 27 | minutes 32 vs 22 this season; teammates out: Jr., III, Sharpe, Traore (~108 min a game) |
| POR @ BKN | player minutes | Keon Ellis projected 30 min; most in his last 10 games is 24 | minutes 30 vs 19 this season; new team (was SAC last season); teammates out: Jr., III, Sharpe, Traore (~108 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Carter Bryant PTS over 8.5 (9+) | MIL @ SAS | pointsbetau | 2.05 | 1.94 | 1.59 | 63.1% | 48.3% | 51.6% | +5.9% | +29.3% | 1.4% |
| Ja Morant PRA over 34.5 (35+) | POR @ BKN | draftkings | 3.92 | 3.72 | 2.68 | 37.2% | 23.8% | 26.9% | +5.3% | +46.0% | 0.5% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Baba Miller PA over 19.5 (20+) | DEN @ LAC | draftkings | 14.20 | 10.16 | 4.76 | 21.0% | 6.6% | 9.8% | +39.7% | +198.2% | 0.8% |
| Baba Miller PTS over 19.5 (20+) | DEN @ LAC | draftkings | 28.00 | 21.60 | 11.02 | 9.1% | 3.3% | 4.6% | +29.7% | +154.0% | 0.3% |
| Ja Morant PRA over 44.5 (45+) | POR @ BKN | draftkings | 19.00 | 15.38 | 8.39 | 11.9% | 4.9% | 6.5% | +23.5% | +126.5% | 0.3% |
| Ja Morant PA over 39.5 (40+) | POR @ BKN | draftkings | 16.80 | 13.62 | 7.45 | 13.4% | 5.6% | 7.3% | +23.3% | +125.5% | 0.4% |
| Baba Miller PRA over 24.5 (25+) | DEN @ LAC | draftkings | 9.30 | 7.92 | 4.66 | 21.5% | 10.1% | 12.6% | +17.5% | +99.7% | 0.5% |
| Egor Demin AST over 7.5 (8+) | POR @ BKN | draftkings | 15.00 | 12.79 | 7.55 | 13.2% | 6.2% | 7.8% | +17.2% | +98.7% | 0.3% |
| Ja Morant PRA over 39.5 (40+) | POR @ BKN | draftkings | 8.70 | 7.52 | 4.54 | 22.0% | 10.7% | 13.3% | +15.6% | +91.6% | 0.5% |
| Giannis Antetokounmpo PTS over 49.5 (50+) | CHI @ MIA | draftkings | 30.00 | 26.25 | 16.18 | 6.2% | 3.1% | 3.8% | +14.2% | +85.4% | 0.1% |
| Ja Morant PR over 39.5 (40+) | POR @ BKN | draftkings | 24.00 | 21.10 | 13.09 | 7.6% | 3.9% | 4.7% | +13.8% | +83.4% | 0.1% |
| Giannis Antetokounmpo PTS over 44.5 (45+) | CHI @ MIA | draftkings | 16.20 | 14.25 | 8.84 | 11.3% | 5.8% | 7.0% | +13.8% | +83.3% | 0.2% |
| Luka Doncic PA over 59.5 (60+) | IND @ LAL | draftkings | 13.00 | 11.43 | 7.10 | 14.1% | 7.2% | 8.8% | +13.7% | +83.1% | 0.3% |
| Baba Miller PRA over 29.5 (30+) | DEN @ LAC | draftkings | 21.00 | 18.48 | 11.47 | 8.7% | 4.5% | 5.4% | +13.7% | +83.0% | 0.2% |
| Ja Morant PA over 34.5 (35+) | POR @ BKN | draftkings | 7.30 | 6.42 | 3.99 | 25.1% | 12.8% | 15.6% | +13.7% | +82.9% | 0.5% |
| Ja Morant PR over 34.5 (35+) | POR @ BKN | draftkings | 11.60 | 10.32 | 6.54 | 15.3% | 8.1% | 9.7% | +12.4% | +77.2% | 0.3% |
| Baba Miller AST over 5.5 (6+) | DEN @ LAC | draftkings | 15.20 | 13.53 | 8.59 | 11.7% | 6.2% | 7.4% | +12.3% | +77.0% | 0.2% |
| Baba Miller PR over 24.5 (25+) | DEN @ LAC | draftkings | 16.20 | 14.56 | 9.41 | 10.6% | 5.8% | 6.9% | +11.3% | +72.2% | 0.2% |
| Stephon Castle AST over 13.5 (14+) | MIL @ SAS | draftkings | 18.00 | 16.26 | 10.59 | 9.4% | 5.2% | 6.2% | +10.8% | +70.0% | 0.2% |
| Ryan Dunn REB over 9.5 (10+) | PHX @ MIN | draftkings | 18.00 | 16.29 | 10.66 | 9.4% | 5.2% | 6.1% | +10.5% | +68.8% | 0.1% |
| Luka Doncic PTS over 59.5 (60+) | IND @ LAL | draftkings | 30.00 | 27.32 | 18.13 | 5.5% | 3.1% | 3.7% | +9.7% | +65.5% | 0.1% |
| Max Strus AST over 5.5 (6+) | DEN @ LAC | draftkings | 9.20 | 8.39 | 5.57 | 18.0% | 10.2% | 11.9% | +9.7% | +65.2% | 0.3% |
| Baba Miller PR over 19.5 (20+) | DEN @ LAC | draftkings | 6.10 | 5.59 | 3.74 | 26.7% | 15.3% | 17.9% | +9.2% | +62.9% | 0.4% |
| Jrue Holiday AST over 7.5 (8+) | POR @ BKN | draftkings | 9.40 | 8.61 | 5.77 | 17.3% | 9.9% | 11.6% | +9.1% | +62.8% | 0.3% |
| Ryan Dunn REB over 7.5 (8+) | PHX @ MIN | draftkings | 6.87 | 6.31 | 4.24 | 23.6% | 13.6% | 15.9% | +9.0% | +62.2% | 0.4% |
| Egor Demin AST over 5.5 (6+) | POR @ BKN | draftkings | 4.66 | 4.28 | 2.89 | 34.6% | 20.1% | 23.4% | +8.8% | +61.5% | 0.6% |
| Ja Morant AST over 11.5 (12+) | POR @ BKN | draftkings | 20.20 | 18.59 | 12.56 | 8.0% | 4.6% | 5.4% | +8.7% | +60.8% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Sidy Cissoko PTS over 5.5 (6+) | POR @ BKN | draftkings | 2.09 | 1.99 | 1.78 | 56.2% | 48.5% | 50.3% | +5.0% | +17.4% | 1.1% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Baba Miller PTS over 9.5 (10+) | DEN @ LAC | draftkings | 2.78 | 2.53 | 1.67 | 60.0% | 33.6% | 39.6% | +10.1% | +66.9% | 1.4% |
| Baba Miller PRA over 19.5 (20+) | DEN @ LAC | draftkings | 3.78 | 3.44 | 2.28 | 43.9% | 24.7% | 29.0% | +9.8% | +65.8% | 0.9% |
| Harrison Barnes PTS over 6.5 (7+) | MIL @ SAS | pointsbetau | 2.05 | 1.87 | 1.40 | 71.3% | 48.1% | 53.3% | +9.3% | +46.2% | 2.0% |
| Luke Kornet PR under 14.5 | MIL @ SAS | draftkings | 2.00 | 1.87 | 1.30 | 77.1% | 46.7% | 53.6% | +7.2% | +54.1% | 1.8% |
| Luke Kornet PRA under 17.5 | MIL @ SAS | draftkings | 1.80 | 1.70 | 1.22 | 81.9% | 51.9% | 58.7% | +5.7% | +47.5% | 1.8% |
| Baba Miller PA over 9.5 (10+) | DEN @ LAC | draftkings | 1.83 | 1.74 | 1.26 | 79.4% | 51.2% | 57.6% | +5.1% | +45.0% | 1.6% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| POR @ BKN | Tue 22 Dec 11:30 | 116.1–104.1 | POR 80% | 1.25 / 5.08 | BKN +11.5 | 220.5 | BKN +9.5 covers 43%; o221.5 47% |
| CHI @ MIA | Tue 22 Dec 11:30 | 115.7–123.1 | CHI 30% | 3.33 / 1.43 | MIA -7.5 | 238.5 | MIA -7.5 covers 50%; o235.5 56% |
| PHX @ MIN | Tue 22 Dec 12:00 | 109.6–117.0 | PHX 30% | 3.31 / 1.43 | MIN -7.5 | 226.5 | MIN -8.5 covers 47%; o219.5 65% |
| MEM @ NOP | Tue 22 Dec 12:00 | 116.3–114.1 | MEM 56% | 1.78 / 2.28 | NOP +2.5 | 230.5 | NOP +4.5 covers 56%; o228.5 54% |
| MIL @ SAS | Tue 22 Dec 12:00 | 105.0–114.5 | MIL 25% | 4.03 / 1.33 | SAS -9.5 | 219.5 | SAS -11.5 covers 44%; o223.5 41% |
| IND @ LAL | Tue 22 Dec 14:00 | 108.2–120.0 | IND 20% | 5.02 / 1.25 | LAL -11.5 | 227.5 | LAL -9.5 covers 57%; o231.5 42% |
| DEN @ LAC | Tue 22 Dec 14:30 | 118.7–110.1 | DEN 73% | 1.37 / 3.67 | LAC +8.5 | 228.5 | LAC +11.5 covers 58%; o229.5 48% |

### POR @ BKN
Out: Mikel Brown Jr. (BKN), Trey Murphy III (BKN), Drake Powell (BKN), Ben Saraf (BKN), Day'Ron Sharpe (BKN), Nolan Traore (BKN), Vit Krejci (POR), Damian Lillard (POR), Shaedon Sharpe (POR), Chris Youngblood (POR)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Danny Wolf PTS over 9.5 (10+) | POR @ BKN | unibet | 1.97 | 1.90 | 1.63 | 61.3% | 50.0% | 52.5% | +3.6% | +20.7% | 0.9% |
| Scoot Henderson PTS over 11.5 (12+) | POR @ BKN | draftkings | 1.98 | 1.95 | 1.70 | 58.9% | 49.0% | 51.2% | +1.5% | +16.6% | 0.4% |
| Julius Randle AST over 4.5 (5+) | POR @ BKN | draftkings | 1.99 | 1.98 | 1.62 | 61.8% | 47.1% | 50.4% | +0.3% | +22.9% | 0.1% |
| Toumani Camara 3PM under 2.5 | POR @ BKN | draftkings | 2.17 | 2.17 | 1.76 | 56.8% | 43.1% | 46.2% | +0.2% | +23.3% | 0.0% |

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Toumani Camara | 100% | 33.3<br><sub>32,37,35,37,39</sub> | 13.2<br><sub>17,20,13,18,23</sub> | 13.5 · 13.5<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>4,4,4,6,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>3,2,2,0,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>4,4,3,6,7</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.5 | 1.5 | 19.6 |
| Deni Avdija | 100% | 33.2<br><sub>33,35,37,36,40</sub> | 24.8<br><sub>27,25,25,22,16</sub> | 24.5 · 24.5<br><sub>o 48% · u 52%</sub> | 6.9<br><sub>9,8,3,10,12</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 6.4<br><sub>4,11,6,7,9</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>3,3,1,1,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.6 | 3.7 | 38.1 |
| Ja Morant | 100% | 32.8<br><sub>32,39,34,36,39</sub> | 21.7<br><sub>12,20,21,21,31</sub> | 18.5 · 18.5<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>3,1,7,5,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 7.0<br><sub>0,7,4,13,7</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>0,2,1,1,4</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.3 | 3.3 | 32.3 |
| Jrue Holiday | 63% | 28.9<br><sub>-,-,-,-,34</sub> | 13.8<br><sub>-,-,-,-,9</sub> | 12.5 · 13.5<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>-,-,-,-,9</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 5.1<br><sub>-,-,-,-,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 2.1<br><sub>-,-,-,-,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.1 | 0.2 | 2.3 | 23.1 |
| Donovan Clingan | 100% | 28.6<br><sub>27,31,27,30,31</sub> | 10.7<br><sub>6,10,13,9,4</sub> | 10.5 · 10.5<br><sub>o 49% · u 51%</sub> | 10.8<br><sub>10,12,8,9,10</sub> | 11.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>3,3,3,3,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.7<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 52% · u 48%</sub> | 0.7 | 1.9 | 1.3 | 23.7 |
| Scoot Henderson | 99% | 27.0<br><sub>21,25,29,22,29</sub> | 13.8<br><sub>9,19,11,6,18</sub> | 11.5 · 11.5<br><sub>o 51% · u 49%</sub> | 2.8<br><sub>3,3,4,1,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>3,2,2,4,3</sub> |  | 1.8<br><sub>1,5,2,2,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.9 | 0.2 | 2.1 | 19.5 |
| Sidy Cissoko | 99% | 22.0<br><sub>27,29,24,27,14</sub> | 6.6<br><sub>14,3,9,8,2</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>2,7,5,4,2</sub> |  | 1.6<br><sub>3,5,0,0,1</sub> |  | 0.8<br><sub>4,0,1,2,0</sub> |  | 0.8 | 0.3 | 0.9 | 11.1 |
| Jayson Kent | 100% | 21.0<br><sub>8,26,26,34,18</sub> | 7.5<br><sub>3,14,10,14,6</sub> |  | 2.8<br><sub>1,4,5,4,4</sub> |  | 0.8<br><sub>0,0,1,1,0</sub> |  | 1.3<br><sub>1,4,2,4,2</sub> |  | 0.7 | 0.1 | 0.9 | 11.0 |
| Robert Williams III | 91% | 17.5<br><sub>19,13,15,15,21</sub> | 6.0<br><sub>3,0,0,10,10</sub> | 5.5 · 5.5<br><sub>o 52% · u 48%</sub> | 6.5<br><sub>10,2,7,7,10</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.0<br><sub>0,1,0,1,2</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.2 | 0.8 | 13.5 |
| Micah Potter | 58% | 7.3<br><sub>16,5,1,-,-</sub> | 2.7<br><sub>2,3,0,-,-</sub> |  | 2.0<br><sub>5,1,0,-,-</sub> |  | 0.5<br><sub>2,0,0,-,-</sub> |  | 0.2<br><sub>0,1,0,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 5.1 |
| Branden Carlson | 52% | 6.4<br><sub>5,-,8,-,-</sub> | 1.9<br><sub>0,-,3,-,-</sub> |  | 1.6<br><sub>2,-,1,-,-</sub> |  | 0.3<br><sub>1,-,1,-,-</sub> |  | 0.1<br><sub>0,-,1,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 3.8 |
| Yang Hansen | 48% | 6.0<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.6 | 3.9 |

</details>

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 100% | 35.5<br><sub>32,35,35,37,38</sub> | 24.2<br><sub>26,25,28,24,15</sub> | 23.5 · 23.5<br><sub>o 47% · u 53%</sub> | 6.9<br><sub>8,11,5,9,8</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 5.5<br><sub>4,1,3,3,8</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>2,3,2,3,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.3 | 0.2 | 4.1 | 36.5 |
| Egor Demin | 100% | 31.9<br><sub>17,27,21,-,25</sub> | 16.0<br><sub>10,19,16,-,17</sub> | 14.5 · 14.5<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>0,4,0,-,6</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 4.7<br><sub>4,3,2,-,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.5<br><sub>2,2,4,-,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.4 | 0.5 | 2.8 | 24.2 |
| Keon Ellis | 100% | 29.8<br><sub>10,23,4,21,18</sub> | 7.7<br><sub>0,0,2,6,3</sub> | 7.5 · 7.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>1,2,0,2,0</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>0,2,0,4,0</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.1<br><sub>0,0,0,2,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.5 | 0.6 | 1.1 | 12.8 |
| Danny Wolf | 100% | 28.0<br><sub>32,15,32,20,21</sub> | 11.7<br><sub>8,0,10,5,5</sub> | 9.5 · 9.5<br><sub>o 53% · u 47%</sub> | 6.3<br><sub>6,3,4,7,3</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>4,0,2,2,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>2,0,2,1,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.6 | 1.8 | 20.9 |
| Noah Clowney | 99% | 27.8<br><sub>28,38,19,27,9</sub> | 11.1<br><sub>9,21,3,6,0</sub> | 9.5 · 10.5<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>3,4,3,7,1</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>2,1,0,3,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>2,2,1,1,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.7 | 1.3 | 17.3 |
| Jordan Poole | 98% | 25.9<br><sub>8,23,16,20,16</sub> | 14.3<br><sub>3,10,8,8,3</sub> | 12.5 · 12.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>1,1,2,2,1</sub> |  | 3.0<br><sub>2,2,0,0,1</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 2.1<br><sub>1,2,2,2,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.3 | 2.0 | 19.6 |
| Grant Nelson | 100% | 25.3<br><sub>-,21,14,15,9</sub> | 5.7<br><sub>-,6,2,4,4</sub> |  | 5.0<br><sub>-,2,6,3,1</sub> |  | 3.6<br><sub>-,0,4,3,1</sub> |  | 0.1<br><sub>-,0,0,1,0</sub> |  | 0.9 | 1.3 | 1.1 | 14.3 |
| Moritz Wagner | 98% | 19.7<br><sub>-,-,-,6,13</sub> | 10.1<br><sub>-,-,-,2,5</sub> |  | 4.4<br><sub>-,-,-,1,6</sub> |  | 1.9<br><sub>-,-,-,0,4</sub> |  | 0.9<br><sub>-,-,-,0,0</sub> |  | 0.9 | 0.2 | 1.3 | 16.3 |
| Chaney Johnson | 52% | 17.1<br><sub>9,1,-,-,-</sub> | 5.1<br><sub>3,0,-,-,-</sub> |  | 2.7<br><sub>1,0,-,-,-</sub> |  | 1.0<br><sub>1,0,-,-,-</sub> |  | 0.5<br><sub>1,0,-,-,-</sub> |  | 0.7 | 0.5 | 0.8 | 8.8 |
| Josh Minott | 36% | 16.0<br><sub>8,-,-,-,-</sub> | 6.7<br><sub>3,-,-,-,-</sub> |  | 2.7<br><sub>0,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.9<br><sub>1,-,-,-,-</sub> |  | 1.1 | 0.5 | 0.8 | 10.2 |
| Tyler Bilodeau | 38% | 10.2<br><sub>5,-,-,-,-</sub> | 4.2<br><sub>0,-,-,-,-</sub> |  | 2.1<br><sub>2,-,-,-,-</sub> |  | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 7.0 |
| Joshua Jefferson | 52% | 8.6<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 1.3 |

</details>


### CHI @ MIA
Out: Keshad Johnson (MIA), Tobe Awaka (CHI), Jaylin Sellers (CHI), Jalen Smith (CHI), Caleb Wilson (CHI)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Josh Giddey PTS over 11.5 (12+) | CHI @ MIA | sportsbet | 2.02 | 1.98 | 1.86 | 53.8% | 49.6% | 50.5% | +2.1% | +8.6% | 0.5% |
| Pelle Larsson PTS under 10.5 | CHI @ MIA | pointsbetau | 2.05 | 2.02 | 1.79 | 55.9% | 47.5% | 49.4% | +1.3% | +14.5% | 0.3% |
| Norman Powell PTS under 21.5 | CHI @ MIA | pointsbetau | 2.00 | 1.99 | 1.85 | 54.0% | 49.1% | 50.2% | +0.4% | +8.0% | 0.1% |
| Klay Thompson PTS under 13.5 | CHI @ MIA | betright | 1.94 | 1.94 | 1.74 | 57.3% | 50.0% | 51.7% | +0.4% | +11.4% | 0.1% |

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Norman Powell | 100% | 30.4<br><sub>-,34,25,31,26</sub> | 21.9<br><sub>-,34,14,24,16</sub> | 21.5 · 22.5<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>-,3,2,1,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>-,2,2,1,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.5<br><sub>-,5,2,4,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.2 | 2.0 | 27.4 |
| Josh Giddey | 100% | 29.1<br><sub>26,30,26,33,24</sub> | 12.8<br><sub>9,14,9,13,2</sub> | 11.5 · 11.5<br><sub>o 51% · u 49%</sub> | 6.7<br><sub>3,8,10,10,4</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 8.7<br><sub>11,7,6,10,6</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>1,2,1,1,0</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.8 | 0.5 | 2.8 | 28.1 |
| Matas Buzelis | 100% | 28.5<br><sub>37,22,28,25,25</sub> | 16.7<br><sub>18,12,19,12,19</sub> | 15.5 · 14.5<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>8,5,3,2,3</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>2,0,4,1,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>3,0,3,3,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.6 | 1.2 | 2.0 | 23.6 |
| Isaac Okoro | 100% | 27.4<br><sub>28,27,26,35,24</sub> | 9.3<br><sub>18,12,15,14,2</sub> | 9.5 · 9.5<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>7,4,2,1,4</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 2.0<br><sub>2,2,1,5,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.0<br><sub>3,0,2,3,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.4 | 0.9 | 14.5 |
| Nic Claxton | 100% | 24.5<br><sub>24,25,18,20,22</sub> | 8.6<br><sub>15,6,6,8,6</sub> | 9.5 · 9.5<br><sub>o 46% · u 54%</sub> | 6.0<br><sub>5,6,5,4,4</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>0,3,1,1,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 1.2 | 16.4 |
| Patrick Williams | 98% | 21.5<br><sub>16,22,21,25,27</sub> | 7.4<br><sub>3,10,11,5,8</sub> | 6.5 · 6.5<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>0,5,3,3,6</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.7<br><sub>2,0,0,3,5</sub> |  | 1.0<br><sub>1,2,2,1,2</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.7 | 0.4 | 1.0 | 12.3 |
| Tre Jones | 99% | 20.7<br><sub>25,18,17,19,21</sub> | 12.9<br><sub>11,13,13,15,23</sub> | 12.5 · 12.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>0,3,0,3,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 4.8<br><sub>5,4,11,4,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 0.4<br><sub>0,0,0,0,1</sub> |  | 0.8 | 0.2 | 1.5 | 20.1 |
| Buddy Hield | 98% | 18.4<br><sub>18,13,16,20,18</sub> | 9.2<br><sub>14,6,16,7,3</sub> |  | 2.8<br><sub>3,2,5,4,4</sub> |  | 1.8<br><sub>1,1,3,4,3</sub> |  | 1.6<br><sub>4,2,4,1,1</sub> |  | 0.7 | 0.2 | 0.9 | 13.8 |
| Leonard Miller | 58% | 14.6<br><sub>-,-,7,-,21</sub> | 6.8<br><sub>-,-,7,-,15</sub> |  | 3.6<br><sub>-,-,3,-,4</sub> |  | 1.0<br><sub>-,-,0,-,2</sub> |  | 0.6<br><sub>-,-,0,-,1</sub> |  | 0.4 | 0.4 | 0.7 | 11.4 |
| Zach Collins | 52% | 13.5<br><sub>-,-,6,-,16</sub> | 5.2<br><sub>-,-,2,-,6</sub> |  | 3.4<br><sub>-,-,5,-,1</sub> |  | 1.3<br><sub>-,-,0,-,0</sub> |  | 0.5<br><sub>-,-,0,-,2</sub> |  | 0.3 | 0.3 | 0.8 | 9.9 |
| Jordan Hawkins | 91% | 13.2<br><sub>28,-,-,4,10</sub> | 6.0<br><sub>19,-,-,0,4</sub> |  | 1.5<br><sub>1,-,-,1,0</sub> |  | 0.9<br><sub>0,-,-,0,1</sub> |  | 0.8<br><sub>3,-,-,0,0</sub> |  | 0.3 | 0.2 | 0.5 | 8.4 |
| Noa Essengue | 99% | 11.9<br><sub>15,20,8,-,-</sub> | 4.9<br><sub>4,9,3,-,-</sub> |  | 2.5<br><sub>3,2,1,-,-</sub> |  | 0.6<br><sub>1,2,0,-,-</sub> |  | 0.5<br><sub>0,1,0,-,-</sub> |  | 0.4 | 0.2 | 0.7 | 8.0 |
| Dailyn Swain | 63% | 8.7<br><sub>-,-,13,-,8</sub> | 3.4<br><sub>-,-,2,-,3</sub> |  | 1.2<br><sub>-,-,3,-,0</sub> |  | 1.3<br><sub>-,-,5,-,1</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.9 |

</details>

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Davion Mitchell | 100% | 35.1<br><sub>38,35,37,-,32</sub> | 13.9<br><sub>15,10,16,-,9</sub> | 13.5 · 13.5<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>1,4,6,-,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 9.1<br><sub>7,14,10,-,9</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>1,2,1,-,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.3 | 2.3 | 26.1 |
| Bam Adebayo | 100% | 34.5<br><sub>31,35,38,36,34</sub> | 21.4<br><sub>11,30,30,18,30</sub> | 19.5 · 19.5<br><sub>o 49% · u 51%</sub> | 9.7<br><sub>14,7,5,10,15</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>2,1,1,4,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>0,2,2,2,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.4 | 0.8 | 1.8 | 34.7 |
| Giannis Antetokounmpo | 100% | 33.5<br><sub>33,33,34,32,33</sub> | 30.2<br><sub>23,28,12,30,33</sub> | 28.5 · 28.5<br><sub>o 50% · u 50%</sub> | 13.0<br><sub>16,13,20,14,10</sub> | 12.5<br><sub>o 48% · u 52%</sub> | 6.1<br><sub>7,10,3,6,6</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 0.5<br><sub>1,0,0,0,1</sub> |  | 1.1 | 1.4 | 3.1 | 49.3 |
| Pelle Larsson | 100% | 27.5<br><sub>-,28,30,26,30</sub> | 10.4<br><sub>-,7,8,18,8</sub> | 10.5 · 10.5<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>-,2,4,3,4</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 3.0<br><sub>-,3,5,3,0</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.9<br><sub>-,0,2,1,1</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 1.0 | 0.2 | 1.6 | 16.6 |
| Klay Thompson | 100% | 25.5<br><sub>22,28,22,27,27</sub> | 13.3<br><sub>15,14,11,14,11</sub> | 12.5 · 13.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>1,3,2,4,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.9<br><sub>0,3,2,1,1</sub> |  | 2.6<br><sub>3,4,3,4,3</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 0.6 | 0.5 | 0.9 | 17.5 |
| Ryan Conwell | 98% | 20.8<br><sub>28,20,27,20,24</sub> | 8.5<br><sub>17,9,14,9,3</sub> | 8.5 · 8.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>4,0,0,2,0</sub> |  | 1.4<br><sub>0,2,1,3,0</sub> |  | 1.4<br><sub>4,2,4,3,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.2 | 0.9 | 11.7 |
| Andrew Wiggins | 64% | 18.0<br><sub>19,18,16,-,-</sub> | 7.5<br><sub>5,6,3,-,-</sub> |  | 2.6<br><sub>0,3,2,-,-</sub> |  | 1.2<br><sub>0,0,0,-,-</sub> |  | 0.9<br><sub>1,0,1,-,-</sub> |  | 0.7 | 0.6 | 0.7 | 11.3 |
| Nikola Jovic | 88% | 16.2<br><sub>17,16,9,23,25</sub> | 6.4<br><sub>6,15,6,5,15</sub> |  | 3.0<br><sub>4,2,0,5,4</sub> |  | 2.2<br><sub>1,0,1,4,5</sub> |  | 0.9<br><sub>2,4,2,1,3</sub> |  | 0.5 | 0.3 | 0.8 | 11.6 |
| Bobby Portis | 99% | 15.7<br><sub>15,15,16,14,19</sub> | 7.0<br><sub>12,3,6,2,6</sub> | 7.5 · 6.5<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>7,4,4,2,9</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 0.9<br><sub>0,0,1,2,1</sub> |  | 0.9<br><sub>4,1,2,0,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.5 | 0.2 | 0.5 | 12.4 |
| Tim Hardaway Jr. | 52% | 13.0<br><sub>-,-,-,19,16</sub> | 5.6<br><sub>-,-,-,14,4</sub> |  | 1.5<br><sub>-,-,-,5,2</sub> |  | 0.7<br><sub>-,-,-,1,1</sub> |  | 0.8<br><sub>-,-,-,2,0</sub> |  | 0.4 | 0.1 | 0.4 | 7.8 |
| Dru Smith | 63% | 11.3<br><sub>10,13,10,26,-</sub> | 3.0<br><sub>0,3,0,4,-</sub> |  | 1.6<br><sub>1,2,1,2,-</sub> |  | 1.8<br><sub>0,0,4,4,-</sub> |  | 0.2<br><sub>0,1,0,0,-</sub> |  | 1.1 | 0.2 | 0.6 | 6.4 |
| Myron Gardner | 58% | 9.4<br><sub>27,-,-,13,-</sub> | 3.1<br><sub>0,-,-,3,-</sub> |  | 2.1<br><sub>7,-,-,2,-</sub> |  | 0.7<br><sub>3,-,-,1,-</sub> |  | 0.3<br><sub>0,-,-,1,-</sub> |  | 0.3 | 0.3 | 0.4 | 6.0 |
| Simone Fontecchio | 48% | 8.0<br><sub>-,-,-,2,-</sub> | 4.0<br><sub>-,-,-,0,-</sub> |  | 1.5<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 6.1 |
| Nick Richards | 47% | 6.0<br><sub>-,-,-,1,-</sub> | 2.5<br><sub>-,-,-,0,-</sub> |  | 2.3<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.1 | 0.3 | 0.5 | 5.1 |

</details>


### PHX @ MIN
Out: Joan Beringer (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN), Bones Hyland (MIN), Dillon Brooks (PHX), Collin Gillespie (PHX), Drew Timme (PHX), Mark Williams (PHX)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Terrence Shannon Jr. PTS over 11.5 (12+) | PHX @ MIN | pointsbetau | 2.00 | 1.98 | 1.83 | 54.6% | 49.3% | 50.5% | +1.0% | +9.1% | 0.2% |
| Jordan Goodwin PTS over 7.5 (8+) | PHX @ MIN | unibet | 1.95 | 1.94 | 1.86 | 53.8% | 51.0% | 51.6% | +0.8% | +5.0% | 0.2% |
| Ryan Dunn PTS over 4.5 (5+) | PHX @ MIN | pointsbetau | 1.80 | 1.79 | 1.49 | 67.3% | 52.4% | 55.8% | +0.4% | +21.1% | 0.1% |
| Khaman Maluach PTS over 8.5 (9+) | PHX @ MIN | betright | 2.00 | 1.99 | 1.84 | 54.3% | 48.9% | 50.2% | +0.3% | +8.6% | 0.1% |

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 100% | 36.5<br><sub>36,33,36,36,39</sub> | 29.2<br><sub>22,33,40,34,35</sub> | 28.5 · 28.5<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>0,1,4,7,9</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 5.5<br><sub>3,2,4,6,5</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>1,4,2,6,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.3 | 3.1 | 38.4 |
| Miles Bridges | 100% | 32.6<br><sub>29,33,25,34,38</sub> | 16.1<br><sub>26,19,12,26,19</sub> | 15.5 · 15.5<br><sub>o 48% · u 52%</sub> | 6.5<br><sub>6,8,5,5,6</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>2,2,3,2,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>2,2,3,3,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.5 | 1.6 | 25.5 |
| Dejounte Murray | 100% | 30.6<br><sub>20,18,25,27,32</sub> | 15.4<br><sub>8,11,7,9,15</sub> | 13.5 · 14.5<br><sub>o 52% · u 48%</sub> | 4.9<br><sub>6,2,4,4,3</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 4.7<br><sub>4,1,1,3,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>0,1,1,1,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.3 | 0.3 | 2.8 | 24.9 |
| Ryan Dunn | 100% | 26.4<br><sub>19,24,16,24,20</sub> | 6.4<br><sub>0,4,2,5,2</sub> | 5.5 · –<br><sub>o 56% · u 44%</sub> | 5.7<br><sub>2,3,4,7,6</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>2,0,2,1,2</sub> |  | 0.7<br><sub>0,0,0,1,0</sub> |  | 1.0 | 0.5 | 0.9 | 13.7 |
| Khaman Maluach | 100% | 26.3<br><sub>19,24,21,31,22</sub> | 9.6<br><sub>0,12,15,14,4</sub> | 8.5 · 8.5<br><sub>o 50% · u 50%</sub> | 8.1<br><sub>5,10,7,12,6</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 1.1<br><sub>0,3,0,1,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 12% · u 88%</sub> | 0.6 | 1.3 | 1.5 | 18.8 |
| Oso Ighodaro | 99% | 25.6<br><sub>14,21,25,16,25</sub> | 6.7<br><sub>2,4,4,2,6</sub> |  | 5.7<br><sub>2,7,4,3,7</sub> |  | 2.8<br><sub>1,2,5,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.5 | 15.1 |
| Jordan Goodwin | 99% | 24.8<br><sub>22,17,30,24,20</sub> | 8.6<br><sub>10,0,6,6,12</sub> | 7.5 · 7.5<br><sub>o 52% · u 48%</sub> | 4.9<br><sub>2,3,8,3,2</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>2,3,7,1,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.3<br><sub>2,0,2,0,4</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.3 | 0.3 | 1.0 | 16.0 |
| Luke Kennard | 99% | 19.7<br><sub>-,-,-,-,14</sub> | 7.0<br><sub>-,-,-,-,2</sub> |  | 2.2<br><sub>-,-,-,-,2</sub> |  | 1.6<br><sub>-,-,-,-,0</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.1 | 0.7 | 10.8 |
| Jamaree Bouyea | 86% | 17.9<br><sub>3,3,23,21,16</sub> | 6.7<br><sub>7,0,6,10,5</sub> |  | 2.2<br><sub>0,1,5,1,0</sub> |  | 2.5<br><sub>1,2,4,5,0</sub> |  | 0.4<br><sub>0,0,0,1,1</sub> |  | 0.8 | 0.4 | 1.0 | 11.4 |
| Rasheer Fleming | 86% | 14.8<br><sub>3,3,2,18,14</sub> | 5.0<br><sub>2,0,0,7,5</sub> |  | 2.5<br><sub>0,0,0,4,4</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.6<br><sub>0,0,0,1,1</sub> |  | 0.5 | 0.4 | 0.7 | 7.9 |
| Pat Spencer | 52% | 8.5<br><sub>3,-,2,-,-</sub> | 3.0<br><sub>0,-,0,-,-</sub> |  | 1.1<br><sub>0,-,1,-,-</sub> |  | 1.2<br><sub>1,-,0,-,-</sub> |  | 0.2<br><sub>0,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.3 |
| Duop Reath | 52% | 8.0<br><sub>-,-,2,-,-</sub> | 3.1<br><sub>-,-,0,-,-</sub> |  | 1.7<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 5.2 |

</details>

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 100% | 35.4<br><sub>35,36,36,42,39</sub> | 19.4<br><sub>21,23,18,28,16</sub> | 18.5 · 18.5<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>5,2,4,10,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.1<br><sub>2,8,2,3,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>1,4,2,1,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.2 | 0.4 | 2.1 | 28.1 |
| Jaden McDaniels | 100% | 35.4<br><sub>39,30,39,39,39</sub> | 17.6<br><sub>7,11,21,15,24</sub> | 16.5 · 16.5<br><sub>o 51% · u 49%</sub> | 6.2<br><sub>5,4,13,5,8</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 4.0<br><sub>7,4,7,4,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.4<br><sub>0,1,2,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.4 | 0.9 | 2.2 | 27.8 |
| Jonathan Kuminga | 100% | 33.4<br><sub>28,35,29,34,37</sub> | 15.7<br><sub>9,25,7,18,20</sub> | 14.5 · 14.5<br><sub>o 51% · u 49%</sub> | 5.7<br><sub>4,6,3,5,7</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>2,2,1,2,1</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.5<br><sub>1,5,1,3,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.6 | 2.0 | 23.9 |
| Rudy Gobert | 100% | 31.7<br><sub>36,35,36,18,40</sub> | 11.1<br><sub>11,12,9,5,13</sub> | 10.5 · 10.5<br><sub>o 49% · u 51%</sub> | 10.8<br><sub>13,9,12,5,10</sub> | 11.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>1,6,2,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.3 | 1.3 | 24.1 |
| LaMelo Ball | 100% | 31.6<br><sub>-,-,30,39,32</sub> | 21.6<br><sub>-,-,29,22,28</sub> | 21.5 · 21.5<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>-,-,4,5,3</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 7.0<br><sub>-,-,7,17,8</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>-,-,7,5,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.4 | 0.2 | 3.1 | 33.5 |
| Terrence Shannon Jr. | 99% | 23.6<br><sub>24,-,-,-,-</sub> | 13.2<br><sub>13,-,-,-,-</sub> | 11.5 · 10.5<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>0,-,-,-,-</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>2,-,-,-,-</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>3,-,-,-,-</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.7 | 0.1 | 1.5 | 18.4 |
| Trey Lyles | 99% | 20.4<br><sub>23,29,18,26,17</sub> | 7.0<br><sub>10,2,11,21,2</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>7,6,4,7,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.2<br><sub>1,0,0,2,4</sub> |  | 0.9<br><sub>2,0,2,4,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.6 | 0.3 | 0.7 | 12.7 |
| Jaylen Clark | 86% | 13.4<br><sub>-,-,-,17,11</sub> | 4.5<br><sub>-,-,-,5,5</sub> |  | 1.9<br><sub>-,-,-,0,4</sub> |  | 0.8<br><sub>-,-,-,3,0</sub> |  | 0.5<br><sub>-,-,-,1,0</sub> |  | 0.7 | 0.1 | 0.4 | 7.2 |
| Zyon Pullin | 91% | 11.1<br><sub>17,25,15,18,3</sub> | 4.5<br><sub>12,25,4,2,0</sub> |  | 1.4<br><sub>3,1,1,2,0</sub> |  | 1.5<br><sub>1,4,3,2,1</sub> |  | 0.1<br><sub>0,1,0,0,0</sub> |  | 0.4 | 0.1 | 0.5 | 7.3 |
| Cody Williams | 47% | 6.0<br><sub>-,2,-,-,-</sub> | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 1.6 |
| Rocco Zikarsky | 26% | 5.9<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.5 | 0.4 | 4.2 |
| Johni Broome | 67% | 5.8<br><sub>12,13,4,5,3</sub> | 2.0<br><sub>2,5,0,2,0</sub> |  | 1.6<br><sub>5,3,0,3,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.2 | 0.4 | 3.9 |

</details>


### MEM @ NOP
Out: Bennedict Mathurin (NOP), Karlo Matkovic (NOP), Jaron Pierre Jr. (NOP), GG Jackson (MEM), Ty Jerome (MEM), Jahmai Mashack (MEM)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 116.3–114.1 | MEM 56% | 1.78 / 2.28 | NOP +2.5 | 230.5 | NOP +4.5 covers 56%; o228.5 54% |
| Expected (weighted by chance each plays) | 117.0–114.9 | MEM 56% | 1.77 / 2.30 | NOP +2.5 | 231.5 | NOP +4.5 covers 56%; o228.5 57% |
| if Isaiah Stewart plays | 117.4–114.9 | MEM 57% | 1.75 / 2.33 | NOP +2.5 | 232.5 | NOP +4.5 covers 55%; o228.5 58% |
| if Cameron Boozer plays | 116.3–114.1 | MEM 56% | 1.78 / 2.28 | NOP +2.5 | 230.5 | NOP +4.5 covers 56%; o228.5 54% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Isaiah Stewart (MEM) | Questionable | 55% | 20.1 | 10.5 | 5.0 | 0.7 | 0.7 | 0.3 | 1.3 | 1.1 | 16.2 | full tables below |
| Lawson Lovering (MEM) | Day-To-Day | 70% | 8.5 | 2.4 | 2.1 | 0.4 | 0.0 | 0.3 | 0.3 | 0.6 | 4.9 | small |
| Cameron Boozer (MEM) | Questionable | 55% | 24.9 | 13.2 | 7.0 | 4.1 | 1.3 | 0.8 | 0.7 | 2.5 | 24.2 | full tables below |

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cam Spencer | 99% | 33.1<br><sub>29,35,32,27,36</sub> | 18.4<br><sub>25,12,20,25,11</sub> | – · 15.5<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>3,1,4,5,6</sub> |  | 7.7<br><sub>8,6,11,3,7</sub> |  | 2.5<br><sub>5,3,3,2,1</sub> |  | 1.2 | 0.2 | 2.3 | 30.1 |
| Cedric Coward | 99% | 33.0<br><sub>30,36,33,24,36</sub> | 22.6<br><sub>25,44,27,11,31</sub> | – · 18.5<br><sub>o 51% · u 49%</sub> | 8.4<br><sub>11,6,10,5,6</sub> |  | 4.1<br><sub>7,6,4,0,3</sub> |  | 2.5<br><sub>6,4,2,1,7</sub> |  | 1.0 | 0.7 | 2.7 | 35.0 |
| Kris Murray | 98% | 29.1<br><sub>28,26,31,23,31</sub> | 7.0<br><sub>8,4,7,0,8</sub> | 4.5 · –<br><sub>o 55% · u 45%</sub> | 5.2<br><sub>9,5,6,2,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>3,4,2,0,1</sub> |  | 0.7<br><sub>1,0,1,0,2</sub> |  | 1.2 | 0.7 | 0.9 | 14.2 |
| Jaylen Wells | 99% | 26.7<br><sub>20,23,24,24,23</sub> | 11.6<br><sub>8,6,11,0,6</sub> | – · 8.5<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>4,0,5,4,5</sub> |  | 1.5<br><sub>3,2,2,0,0</sub> |  | 1.6<br><sub>2,1,2,0,1</sub> |  | 0.8 | 0.2 | 0.8 | 16.9 |
| Zach Edey | 98% | 25.3<br><sub>23,26,26,19,25</sub> | 11.4<br><sub>19,10,6,9,6</sub> | 8.5 · 8.5<br><sub>o 53% · u 47%</sub> | 9.2<br><sub>8,6,6,6,8</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 1.2<br><sub>2,2,0,0,3</sub> |  | 0.1<br><sub>0,0,0,1,0</sub> |  | 0.6 | 1.8 | 1.4 | 21.8 |
| Jerami Grant | 99% | 23.3<br><sub>17,25,21,21,20</sub> | 12.3<br><sub>7,18,11,12,9</sub> | – · 10.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>1,3,0,1,2</sub> |  | 1.7<br><sub>2,2,3,2,0</sub> |  | 1.5<br><sub>1,4,1,0,1</sub> |  | 0.6 | 0.7 | 1.1 | 16.3 |
| Scotty Pippen Jr. | 98% | 20.2<br><sub>14,10,12,18,15</sub> | 10.7<br><sub>6,6,3,12,5</sub> |  | 2.6<br><sub>3,0,4,1,2</sub> |  | 3.3<br><sub>3,1,2,2,0</sub> |  | 1.1<br><sub>0,2,1,1,1</sub> |  | 1.1 | 0.3 | 1.8 | 16.6 |
| Javon Small | 99% | 19.8<br><sub>19,14,17,21,12</sub> | 10.6<br><sub>17,13,11,10,4</sub> |  | 2.9<br><sub>5,1,1,3,2</sub> |  | 4.4<br><sub>9,7,6,5,1</sub> |  | 1.3<br><sub>3,1,3,2,0</sub> |  | 0.7 | 0.2 | 1.5 | 17.9 |
| Taylor Hendricks | 98% | 19.2<br><sub>21,14,12,22,11</sub> | 8.5<br><sub>6,6,2,13,2</sub> |  | 4.0<br><sub>2,2,2,3,1</sub> |  | 0.9<br><sub>0,0,0,1,0</sub> |  | 0.9<br><sub>0,1,0,2,0</sub> |  | 0.7 | 0.6 | 0.8 | 13.4 |
| Olivier-Maxence Prosper | 52% | 13.2<br><sub>4,-,-,5,-</sub> | 6.6<br><sub>3,-,-,6,-</sub> |  | 2.6<br><sub>0,-,-,0,-</sub> |  | 0.7<br><sub>0,-,-,0,-</sub> |  | 0.5<br><sub>0,-,-,1,-</sub> |  | 0.5 | 0.2 | 0.6 | 9.9 |

</details>

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson | 96% | 33.8<br><sub>35,34,36,36,40</sub> | 22.1<br><sub>23,24,28,20,17</sub> | 21.5 · 21.5<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>3,5,5,6,4</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>3,3,2,3,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 0.4<br><sub>0,2,0,0,1</sub> |  | 1.2 | 1.1 | 2.3 | 31.4 |
| Michael Porter Jr. | 98% | 32.8<br><sub>34,33,31,31,30</sub> | 18.3<br><sub>28,13,15,24,12</sub> | 17.5 · 17.5<br><sub>o 48% · u 52%</sub> | 6.4<br><sub>7,2,5,6,11</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>1,1,1,3,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>3,3,3,4,0</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.5 | 1.7 | 26.8 |
| Jeremiah Fears | 99% | 30.7<br><sub>23,30,29,34,37</sub> | 15.5<br><sub>12,14,12,8,12</sub> | 13.5 · 13.5<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>5,1,5,7,3</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 4.6<br><sub>4,5,5,5,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>2,2,1,0,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.2 | 0.6 | 2.4 | 24.4 |
| Jalen Green | 99% | 28.8<br><sub>26,30,29,34,32</sub> | 15.8<br><sub>4,21,18,23,15</sub> | 15.5 · 15.5<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>3,6,2,5,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>2,4,6,4,5</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>0,0,3,2,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.4 | 1.9 | 22.6 |
| Saddiq Bey | 99% | 24.0<br><sub>16,23,24,23,17</sub> | 11.7<br><sub>7,5,15,16,8</sub> | 10.5 · 11.5<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>3,3,5,3,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>2,1,1,2,0</sub> |  | 1.5<br><sub>1,1,2,2,1</sub> |  | 0.7 | 0.2 | 0.8 | 17.1 |
| Derik Queen | 99% | 21.4<br><sub>28,24,18,16,24</sub> | 10.8<br><sub>14,14,6,4,8</sub> | 9.5 · 10.5<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>10,7,5,5,10</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>5,3,1,2,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.2 | 2.0 | 19.7 |
| Herbert Jones | 99% | 19.8<br><sub>24,18,29,22,9</sub> | 5.2<br><sub>8,0,9,3,0</sub> |  | 2.1<br><sub>3,1,3,0,0</sub> |  | 1.4<br><sub>1,1,0,0,1</sub> |  | 0.6<br><sub>1,0,1,1,0</sub> |  | 1.0 | 0.3 | 0.8 | 8.7 |
| Yves Missi | 99% | 18.7<br><sub>19,17,20,19,19</sub> | 5.5<br><sub>8,6,4,9,9</sub> | 4.5 · 5.5<br><sub>o 48% · u 52%</sub> | 6.1<br><sub>10,8,1,4,9</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>2,1,0,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.2 | 0.8 | 12.8 |
| Bryce McGowens | 88% | 16.8<br><sub>23,17,7,-,23</sub> | 6.3<br><sub>13,2,0,-,13</sub> |  | 2.0<br><sub>2,1,1,-,3</sub> |  | 1.2<br><sub>3,0,2,-,3</sub> |  | 0.6<br><sub>2,0,0,-,1</sub> |  | 0.7 | 0.3 | 0.6 | 9.4 |
| Trendon Watford | 96% | 12.8<br><sub>11,16,15,13,-</sub> | 4.2<br><sub>5,4,6,4,-</sub> |  | 2.6<br><sub>3,4,3,1,-</sub> |  | 1.1<br><sub>1,2,1,0,-</sub> |  | 0.2<br><sub>1,0,2,1,-</sub> |  | 0.4 | 0.3 | 0.8 | 7.9 |
| DeAndre Jordan | 38% | 9.8<br><sub>-,-,-,7,-</sub> | 2.5<br><sub>-,-,-,1,-</sub> |  | 3.6<br><sub>-,-,-,1,-</sub> |  | 0.6<br><sub>-,-,-,1,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.4 | 0.5 | 6.7 |
| Terance Mann | 52% | 9.1<br><sub>-,-,-,6,10</sub> | 2.4<br><sub>-,-,-,0,2</sub> |  | 1.1<br><sub>-,-,-,0,1</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.3 |

</details>

<details><summary>if Isaiah Stewart plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward (MEM) | 99% | 32.3<br><sub>30,36,33,24,36</sub> | 21.6<br><sub>25,44,27,11,31</sub> | – · 18.5<br><sub>o 51% · u 49%</sub> | 8.1<br><sub>11,6,10,5,6</sub> |  | 3.8<br><sub>7,6,4,0,3</sub> |  | 2.5<br><sub>6,4,2,1,7</sub> |  | 1.0 | 0.7 | 2.7 | 33.5 |
| Cam Spencer (MEM) | 99% | 32.2<br><sub>29,35,32,27,36</sub> | 17.5<br><sub>25,12,20,25,11</sub> | – · 15.5<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>3,1,4,5,6</sub> |  | 7.6<br><sub>8,6,11,3,7</sub> |  | 2.4<br><sub>5,3,3,2,1</sub> |  | 1.1 | 0.2 | 2.3 | 28.9 |
| Kris Murray (MEM) | 98% | 26.8<br><sub>28,26,31,23,31</sub> | 6.4<br><sub>8,4,7,0,8</sub> | 4.5 · –<br><sub>o 55% · u 45%</sub> | 4.8<br><sub>9,5,6,2,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>3,4,2,0,1</sub> |  | 0.6<br><sub>1,0,1,0,2</sub> |  | 1.1 | 0.6 | 0.9 | 13.0 |
| Jaylen Wells (MEM) | 99% | 25.6<br><sub>20,23,24,24,23</sub> | 10.8<br><sub>8,6,11,0,6</sub> | – · 8.5<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>4,0,5,4,5</sub> |  | 1.4<br><sub>3,2,2,0,0</sub> |  | 1.6<br><sub>2,1,2,0,1</sub> |  | 0.7 | 0.2 | 0.8 | 15.8 |
| Zach Edey (MEM) | 98% | 22.9<br><sub>23,26,26,19,25</sub> | 10.0<br><sub>19,10,6,9,6</sub> | 8.5 · 8.5<br><sub>o 53% · u 47%</sub> | 8.3<br><sub>8,6,6,6,8</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>2,2,0,0,3</sub> |  | 0.1<br><sub>0,0,0,1,0</sub> |  | 0.6 | 1.6 | 1.3 | 19.4 |
| Jerami Grant (MEM) | 99% | 22.0<br><sub>17,25,21,21,20</sub> | 11.5<br><sub>7,18,11,12,9</sub> | – · 10.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>1,3,0,1,2</sub> |  | 1.6<br><sub>2,2,3,2,0</sub> |  | 1.4<br><sub>1,4,1,0,1</sub> |  | 0.6 | 0.6 | 1.1 | 15.2 |
| Isaiah Stewart (MEM) | 100% | 20.1<br><sub>19,20,20,21,22</sub> | 10.5<br><sub>10,15,11,3,14</sub> | – · 9.5 | 5.0<br><sub>4,8,5,4,5</sub> |  | 0.7<br><sub>0,1,0,0,0</sub> |  | 0.7<br><sub>1,2,2,0,0</sub> |  | 0.3 | 1.3 | 1.1 | 16.2 |
| Scotty Pippen Jr. (MEM) | 98% | 18.0<br><sub>14,10,12,18,15</sub> | 9.2<br><sub>6,6,3,12,5</sub> |  | 2.4<br><sub>3,0,4,1,2</sub> |  | 2.9<br><sub>3,1,2,2,0</sub> |  | 0.9<br><sub>0,2,1,1,1</sub> |  | 1.0 | 0.3 | 1.6 | 14.5 |
| Javon Small (MEM) | 99% | 17.8<br><sub>19,14,17,21,12</sub> | 9.2<br><sub>17,13,11,10,4</sub> |  | 2.6<br><sub>5,1,1,3,2</sub> |  | 3.9<br><sub>9,7,6,5,1</sub> |  | 1.1<br><sub>3,1,3,2,0</sub> |  | 0.6 | 0.2 | 1.3 | 15.8 |
| Taylor Hendricks (MEM) | 98% | 17.3<br><sub>21,14,12,22,11</sub> | 7.7<br><sub>6,6,2,13,2</sub> |  | 3.5<br><sub>2,2,2,3,1</sub> |  | 0.8<br><sub>0,0,0,1,0</sub> |  | 0.8<br><sub>0,1,0,2,0</sub> |  | 0.6 | 0.5 | 0.8 | 12.0 |
| Olivier-Maxence Prosper (MEM) | 52% | 11.3<br><sub>4,-,-,5,-</sub> | 5.6<br><sub>3,-,-,6,-</sub> |  | 2.2<br><sub>0,-,-,0,-</sub> |  | 0.6<br><sub>0,-,-,0,-</sub> |  | 0.4<br><sub>0,-,-,1,-</sub> |  | 0.4 | 0.2 | 0.5 | 8.4 |
| Zion Williamson (NOP) | 96% | 33.8<br><sub>35,34,36,36,40</sub> | 22.4<br><sub>23,24,28,20,17</sub> | 21.5 · 21.5<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>3,5,5,6,4</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>3,3,2,3,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 0.4<br><sub>0,2,0,0,1</sub> |  | 1.2 | 1.1 | 2.3 | 31.7 |
| Michael Porter Jr. (NOP) | 98% | 32.7<br><sub>34,33,31,31,30</sub> | 18.3<br><sub>28,13,15,24,12</sub> | 17.5 · 17.5<br><sub>o 48% · u 52%</sub> | 6.4<br><sub>7,2,5,6,11</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>1,1,1,3,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>3,3,3,4,0</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.5 | 1.7 | 26.7 |
| Jeremiah Fears (NOP) | 99% | 30.6<br><sub>23,30,29,34,37</sub> | 15.4<br><sub>12,14,12,8,12</sub> | 13.5 · 13.5<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>5,1,5,7,3</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 4.6<br><sub>4,5,5,5,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>2,2,1,0,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.2 | 0.6 | 2.4 | 24.3 |
| Jalen Green (NOP) | 99% | 28.8<br><sub>26,30,29,34,32</sub> | 15.8<br><sub>4,21,18,23,15</sub> | 15.5 · 15.5<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>3,6,2,5,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>2,4,6,4,5</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>0,0,3,2,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.4 | 1.9 | 22.7 |
| Saddiq Bey (NOP) | 99% | 24.1<br><sub>16,23,24,23,17</sub> | 11.8<br><sub>7,5,15,16,8</sub> | 10.5 · 11.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>3,3,5,3,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>2,1,1,2,0</sub> |  | 1.5<br><sub>1,1,2,2,1</sub> |  | 0.7 | 0.2 | 0.8 | 17.2 |
| Derik Queen (NOP) | 99% | 21.5<br><sub>28,24,18,16,24</sub> | 10.8<br><sub>14,14,6,4,8</sub> | 9.5 · 10.5<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>10,7,5,5,10</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>5,3,1,2,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.2 | 2.0 | 19.6 |
| Herbert Jones (NOP) | 99% | 19.8<br><sub>24,18,29,22,9</sub> | 5.2<br><sub>8,0,9,3,0</sub> |  | 2.1<br><sub>3,1,3,0,0</sub> |  | 1.4<br><sub>1,1,0,0,1</sub> |  | 0.6<br><sub>1,0,1,1,0</sub> |  | 1.0 | 0.3 | 0.8 | 8.8 |
| Yves Missi (NOP) | 99% | 18.6<br><sub>19,17,20,19,19</sub> | 5.6<br><sub>8,6,4,9,9</sub> | 4.5 · 5.5<br><sub>o 48% · u 52%</sub> | 6.1<br><sub>10,8,1,4,9</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>2,1,0,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.2 | 0.8 | 12.8 |
| Bryce McGowens (NOP) | 88% | 16.9<br><sub>23,17,7,-,23</sub> | 6.2<br><sub>13,2,0,-,13</sub> |  | 2.0<br><sub>2,1,1,-,3</sub> |  | 1.2<br><sub>3,0,2,-,3</sub> |  | 0.6<br><sub>2,0,0,-,1</sub> |  | 0.7 | 0.3 | 0.6 | 9.4 |
| Trendon Watford (NOP) | 96% | 12.7<br><sub>11,16,15,13,-</sub> | 4.2<br><sub>5,4,6,4,-</sub> |  | 2.6<br><sub>3,4,3,1,-</sub> |  | 1.1<br><sub>1,2,1,0,-</sub> |  | 0.2<br><sub>1,0,2,1,-</sub> |  | 0.4 | 0.3 | 0.8 | 7.9 |
| DeAndre Jordan (NOP) | 38% | 9.8<br><sub>-,-,-,7,-</sub> | 2.6<br><sub>-,-,-,1,-</sub> |  | 3.7<br><sub>-,-,-,1,-</sub> |  | 0.6<br><sub>-,-,-,1,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.4 | 0.5 | 6.8 |
| Terance Mann (NOP) | 52% | 9.2<br><sub>-,-,-,6,10</sub> | 2.4<br><sub>-,-,-,0,2</sub> |  | 1.1<br><sub>-,-,-,0,1</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.2 | 0.4 | 4.4 |

</details>

<details><summary>if Cameron Boozer plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cam Spencer (MEM) | 99% | 33.1<br><sub>29,35,32,27,36</sub> | 17.4<br><sub>25,12,20,25,11</sub> | – · 15.5<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>3,1,4,5,6</sub> |  | 7.7<br><sub>8,6,11,3,7</sub> |  | 2.5<br><sub>5,3,3,2,1</sub> |  | 1.2 | 0.2 | 2.3 | 29.0 |
| Cedric Coward (MEM) | 99% | 32.9<br><sub>30,36,33,24,36</sub> | 21.3<br><sub>25,44,27,11,31</sub> | – · 18.5<br><sub>o 51% · u 49%</sub> | 8.3<br><sub>11,6,10,5,6</sub> |  | 4.1<br><sub>7,6,4,0,3</sub> |  | 2.5<br><sub>6,4,2,1,7</sub> |  | 1.0 | 0.7 | 2.7 | 33.8 |
| Kris Murray (MEM) | 98% | 29.1<br><sub>28,26,31,23,31</sub> | 6.6<br><sub>8,4,7,0,8</sub> | 4.5 · –<br><sub>o 55% · u 45%</sub> | 5.2<br><sub>9,5,6,2,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>3,4,2,0,1</sub> |  | 0.7<br><sub>1,0,1,0,2</sub> |  | 1.2 | 0.7 | 1.0 | 13.8 |
| Jaylen Wells (MEM) | 99% | 26.7<br><sub>20,23,24,24,23</sub> | 11.0<br><sub>8,6,11,0,6</sub> | – · 8.5<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>4,0,5,4,5</sub> |  | 1.5<br><sub>3,2,2,0,0</sub> |  | 1.6<br><sub>2,1,2,0,1</sub> |  | 0.8 | 0.2 | 0.8 | 16.3 |
| Zach Edey (MEM) | 98% | 25.3<br><sub>23,26,26,19,25</sub> | 10.7<br><sub>19,10,6,9,6</sub> | 8.5 · 8.5<br><sub>o 53% · u 47%</sub> | 9.3<br><sub>8,6,6,6,8</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 1.2<br><sub>2,2,0,0,3</sub> |  | 0.1<br><sub>0,0,0,1,0</sub> |  | 0.6 | 1.7 | 1.4 | 21.3 |
| Cameron Boozer (MEM) | 100% | 24.9<br><sub>-,-,-,-,-</sub> | 13.2<br><sub>-,-,-,-,-</sub> | – · 14.5 | 7.0<br><sub>-,-,-,-,-</sub> |  | 4.1<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.7 | 2.5 | 24.2 |
| Jerami Grant (MEM) | 99% | 23.3<br><sub>17,25,21,21,20</sub> | 11.6<br><sub>7,18,11,12,9</sub> | – · 10.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>1,3,0,1,2</sub> |  | 1.7<br><sub>2,2,3,2,0</sub> |  | 1.4<br><sub>1,4,1,0,1</sub> |  | 0.6 | 0.7 | 1.1 | 15.7 |
| Scotty Pippen Jr. (MEM) | 98% | 20.2<br><sub>14,10,12,18,15</sub> | 10.1<br><sub>6,6,3,12,5</sub> |  | 2.6<br><sub>3,0,4,1,2</sub> |  | 3.3<br><sub>3,1,2,2,0</sub> |  | 1.1<br><sub>0,2,1,1,1</sub> |  | 1.1 | 0.3 | 1.8 | 16.0 |
| Javon Small (MEM) | 99% | 19.9<br><sub>19,14,17,21,12</sub> | 10.1<br><sub>17,13,11,10,4</sub> |  | 2.9<br><sub>5,1,1,3,2</sub> |  | 4.4<br><sub>9,7,6,5,1</sub> |  | 1.3<br><sub>3,1,3,2,0</sub> |  | 0.7 | 0.2 | 1.5 | 17.4 |
| Taylor Hendricks (MEM) | 98% | 19.2<br><sub>21,14,12,22,11</sub> | 8.1<br><sub>6,6,2,13,2</sub> |  | 4.0<br><sub>2,2,2,3,1</sub> |  | 0.9<br><sub>0,0,0,1,0</sub> |  | 0.9<br><sub>0,1,0,2,0</sub> |  | 0.7 | 0.6 | 0.8 | 13.0 |
| Olivier-Maxence Prosper (MEM) | 52% | 13.1<br><sub>4,-,-,5,-</sub> | 6.2<br><sub>3,-,-,6,-</sub> |  | 2.6<br><sub>0,-,-,0,-</sub> |  | 0.7<br><sub>0,-,-,0,-</sub> |  | 0.5<br><sub>0,-,-,1,-</sub> |  | 0.5 | 0.2 | 0.6 | 9.4 |
| Zion Williamson (NOP) | 96% | 33.8<br><sub>35,34,36,36,40</sub> | 22.1<br><sub>23,24,28,20,17</sub> | 21.5 · 21.5<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>3,5,5,6,4</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>3,3,2,3,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 0.4<br><sub>0,2,0,0,1</sub> |  | 1.2 | 1.1 | 2.3 | 31.4 |
| Michael Porter Jr. (NOP) | 98% | 32.8<br><sub>34,33,31,31,30</sub> | 18.3<br><sub>28,13,15,24,12</sub> | 17.5 · 17.5<br><sub>o 48% · u 52%</sub> | 6.4<br><sub>7,2,5,6,11</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>1,1,1,3,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>3,3,3,4,0</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.5 | 1.7 | 26.8 |
| Jeremiah Fears (NOP) | 99% | 30.7<br><sub>23,30,29,34,37</sub> | 15.5<br><sub>12,14,12,8,12</sub> | 13.5 · 13.5<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>5,1,5,7,3</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 4.6<br><sub>4,5,5,5,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>2,2,1,0,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.2 | 0.6 | 2.4 | 24.4 |
| Jalen Green (NOP) | 99% | 28.8<br><sub>26,30,29,34,32</sub> | 15.8<br><sub>4,21,18,23,15</sub> | 15.5 · 15.5<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>3,6,2,5,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>2,4,6,4,5</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>0,0,3,2,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.4 | 1.9 | 22.6 |
| Saddiq Bey (NOP) | 99% | 24.0<br><sub>16,23,24,23,17</sub> | 11.7<br><sub>7,5,15,16,8</sub> | 10.5 · 11.5<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>3,3,5,3,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>2,1,1,2,0</sub> |  | 1.5<br><sub>1,1,2,2,1</sub> |  | 0.7 | 0.2 | 0.8 | 17.1 |
| Derik Queen (NOP) | 99% | 21.4<br><sub>28,24,18,16,24</sub> | 10.8<br><sub>14,14,6,4,8</sub> | 9.5 · 10.5<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>10,7,5,5,10</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>5,3,1,2,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.2 | 2.0 | 19.7 |
| Herbert Jones (NOP) | 99% | 19.8<br><sub>24,18,29,22,9</sub> | 5.2<br><sub>8,0,9,3,0</sub> |  | 2.1<br><sub>3,1,3,0,0</sub> |  | 1.4<br><sub>1,1,0,0,1</sub> |  | 0.6<br><sub>1,0,1,1,0</sub> |  | 1.0 | 0.3 | 0.8 | 8.7 |
| Yves Missi (NOP) | 99% | 18.7<br><sub>19,17,20,19,19</sub> | 5.5<br><sub>8,6,4,9,9</sub> | 4.5 · 5.5<br><sub>o 48% · u 52%</sub> | 6.1<br><sub>10,8,1,4,9</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>2,1,0,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.2 | 0.8 | 12.8 |
| Bryce McGowens (NOP) | 88% | 16.8<br><sub>23,17,7,-,23</sub> | 6.3<br><sub>13,2,0,-,13</sub> |  | 2.0<br><sub>2,1,1,-,3</sub> |  | 1.2<br><sub>3,0,2,-,3</sub> |  | 0.6<br><sub>2,0,0,-,1</sub> |  | 0.7 | 0.3 | 0.6 | 9.4 |
| Trendon Watford (NOP) | 96% | 12.8<br><sub>11,16,15,13,-</sub> | 4.2<br><sub>5,4,6,4,-</sub> |  | 2.6<br><sub>3,4,3,1,-</sub> |  | 1.1<br><sub>1,2,1,0,-</sub> |  | 0.2<br><sub>1,0,2,1,-</sub> |  | 0.4 | 0.3 | 0.8 | 7.9 |
| DeAndre Jordan (NOP) | 38% | 9.8<br><sub>-,-,-,7,-</sub> | 2.5<br><sub>-,-,-,1,-</sub> |  | 3.6<br><sub>-,-,-,1,-</sub> |  | 0.6<br><sub>-,-,-,1,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.4 | 0.5 | 6.7 |
| Terance Mann (NOP) | 52% | 9.1<br><sub>-,-,-,6,10</sub> | 2.4<br><sub>-,-,-,0,2</sub> |  | 1.1<br><sub>-,-,-,0,1</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.3 |

</details>


### MIL @ SAS
Out: De'Aaron Fox (SAS), Keldon Johnson (SAS), Devin Vassell (SAS), Victor Wembanyama (SAS), Tyler Herro (MIL), Jaime Jaquez Jr. (MIL), Kyle Kuzma (MIL), Caris LeVert (MIL), Myles Turner (MIL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Carter Bryant PTS over 8.5 (9+) | MIL @ SAS | pointsbetau | 2.05 | 1.94 | 1.59 | 63.1% | 48.3% | 51.6% | +5.9% | +29.3% | 1.4% |
| Ousmane Dieng PTS over 7.5 (8+) | MIL @ SAS | sportsbet | 1.93 | 1.89 | 1.60 | 62.4% | 50.1% | 52.9% | +1.9% | +20.3% | 0.5% |
| Nate Ament PTS under 9.5 | MIL @ SAS | draftkings | 1.92 | 1.89 | 1.57 | 63.6% | 49.9% | 53.0% | +1.6% | +22.0% | 0.4% |
| Dylan Harper PTS under 23.5 | MIL @ SAS | pointsbetau | 1.95 | 1.95 | 1.75 | 57.1% | 49.6% | 51.3% | +0.2% | +11.5% | 0.0% |

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brayden Burries | 99% | 31.7<br><sub>25,25,27,38,33</sub> | 15.9<br><sub>14,21,18,16,4</sub> | 16.5 · 15.5<br><sub>o 50% · u 50%</sub> | 6.7<br><sub>1,6,3,8,6</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>4,4,6,4,4</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.5<br><sub>2,3,1,1,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.4 | 0.2 | 1.8 | 26.9 |
| Kel'el Ware | 99% | 31.0<br><sub>27,32,28,36,32</sub> | 15.4<br><sub>13,12,7,27,20</sub> | 16.5 · 15.5<br><sub>o 48% · u 52%</sub> | 9.8<br><sub>9,8,9,8,6</sub> | 9.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>0,3,3,1,2</sub> |  | 1.4<br><sub>1,2,0,1,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.9 | 1.0 | 1.7 | 27.2 |
| Ryan Rollins | 99% | 29.9<br><sub>20,32,23,33,29</sub> | 16.8<br><sub>5,24,16,19,24</sub> | 15.5 · 15.5<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>2,3,3,5,7</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>2,4,4,7,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>1,1,1,3,4</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.3 | 0.3 | 2.8 | 26.7 |
| Pete Nance | 98% | 25.3<br><sub>29,26,30,16,20</sub> | 7.5<br><sub>12,3,7,2,4</sub> |  | 3.7<br><sub>3,1,5,2,1</sub> |  | 1.8<br><sub>3,2,0,1,1</sub> |  | 1.1<br><sub>4,1,2,0,0</sub> |  | 0.5 | 0.4 | 0.8 | 13.1 |
| Ousmane Dieng | 91% | 25.2<br><sub>17,16,27,18,24</sub> | 9.6<br><sub>2,4,12,2,9</sub> | 8.5 · 7.5<br><sub>o 53% · u 47%</sub> | 4.3<br><sub>1,2,5,1,7</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 4.0<br><sub>5,4,4,2,7</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.1<br><sub>0,0,2,0,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.7 | 0.3 | 1.6 | 17.9 |
| Gary Trent Jr. | 63% | 25.2<br><sub>-,-,12,25,28</sub> | 11.4<br><sub>-,-,12,16,26</sub> |  | 2.1<br><sub>-,-,0,1,1</sub> |  | 1.3<br><sub>-,-,2,2,0</sub> |  | 2.0<br><sub>-,-,3,3,6</sub> |  | 0.8 | 0.1 | 0.9 | 14.9 |
| Nate Ament | 99% | 24.4<br><sub>23,32,-,-,-</sub> | 8.5<br><sub>4,19,-,-,-</sub> | 9.5 · 9.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>4,4,-,-,-</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.2<br><sub>0,0,-,-,-</sub> |  | 0.8<br><sub>0,3,-,-,-</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 0.6 | 0.3 | 1.3 | 13.8 |
| AJ Green | 96% | 22.2<br><sub>15,22,16,21,19</sub> | 7.9<br><sub>6,10,8,6,1</sub> | 7.5 · 8.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>1,2,5,1,4</sub> |  | 1.6<br><sub>2,1,1,3,1</sub> |  | 1.5<br><sub>2,2,2,2,0</sub> | 2.5<br><sub>o 34% · u 66%</sub> | 0.4 | 0.1 | 0.8 | 12.1 |
| Kasparas Jakucionis | 86% | 19.9<br><sub>-,-,-,19,14</sub> | 8.9<br><sub>-,-,-,8,1</sub> |  | 2.9<br><sub>-,-,-,3,4</sub> |  | 3.1<br><sub>-,-,-,1,1</sub> |  | 0.9<br><sub>-,-,-,0,0</sub> |  | 0.7 | 0.2 | 1.4 | 14.9 |
| Jericho Sims | 52% | 16.2<br><sub>12,3,21,-,-</sub> | 3.8<br><sub>2,0,4,-,-</sub> |  | 4.3<br><sub>6,0,7,-,-</sub> |  | 1.2<br><sub>1,0,3,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.2 | 0.8 | 9.3 |
| Cormac Ryan | 64% | 16.2<br><sub>5,-,7,-,14</sub> | 7.2<br><sub>6,-,7,-,5</sub> |  | 2.1<br><sub>2,-,0,-,2</sub> |  | 1.2<br><sub>1,-,0,-,1</sub> |  | 1.0<br><sub>2,-,2,-,1</sub> |  | 0.6 | 0.2 | 0.8 | 10.6 |
| Kam Jones | 43% | 15.2<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 3.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.1 | 1.0 | 8.8 |
| Bogoljub Markovic | 30% | 9.7<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 6.4 |

</details>

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle | 99% | 34.1<br><sub>40,36,28,36,32</sub> | 24.0<br><sub>17,23,21,15,16</sub> | 22.5 · 22.5<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>6,6,2,4,4</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 8.7<br><sub>6,14,8,10,9</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>1,3,0,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.5 | 3.3 | 38.4 |
| Julian Champagnie | 99% | 32.5<br><sub>30,32,31,31,33</sub> | 14.2<br><sub>2,6,6,14,24</sub> | 14.5 · 13.5<br><sub>o 51% · u 49%</sub> | 6.2<br><sub>4,4,7,5,9</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>0,2,2,0,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 2.9<br><sub>0,1,2,4,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.0 | 0.6 | 1.1 | 22.6 |
| Dylan Harper | 99% | 32.3<br><sub>-,-,32,32,34</sub> | 23.0<br><sub>-,-,17,25,13</sub> | 23.5 · 23.5<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>-,-,4,3,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 5.7<br><sub>-,-,7,4,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.3<br><sub>-,-,1,1,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.2 | 2.1 | 34.2 |
| Carter Bryant | 99% | 31.2<br><sub>31,26,28,20,30</sub> | 10.7<br><sub>6,5,10,3,5</sub> | 8.5 · 8.5<br><sub>o 52% · u 48%</sub> | 5.5<br><sub>6,3,2,0,7</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>2,3,0,2,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>1,1,2,1,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.7 | 1.3 | 18.4 |
| Tobias Harris | 98% | 26.0<br><sub>15,22,-,23,-</sub> | 15.8<br><sub>6,11,-,10,-</sub> | 13.5 · 13.5<br><sub>o 52% · u 48%</sub> | 6.2<br><sub>4,6,-,12,-</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>1,2,-,1,-</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.2<br><sub>1,1,-,0,-</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.2 | 0.5 | 1.4 | 24.2 |
| Harrison Barnes | 76% | 24.6<br><sub>19,13,14,-,20</sub> | 9.7<br><sub>4,4,0,-,3</sub> | – · 6.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>2,2,0,-,1</sub> |  | 1.7<br><sub>1,1,0,-,1</sub> |  | 1.5<br><sub>0,1,0,-,1</sub> |  | 0.5 | 0.2 | 0.6 | 14.5 |
| Jordan McLaughlin | 91% | 19.3<br><sub>15,15,17,12,8</sub> | 6.1<br><sub>1,5,4,0,0</sub> |  | 3.0<br><sub>2,1,6,2,3</sub> |  | 2.5<br><sub>3,4,2,0,1</sub> |  | 0.7<br><sub>0,1,0,0,0</sub> |  | 1.3 | 0.2 | 0.7 | 11.7 |
| Luke Kornet | 99% | 18.7<br><sub>11,-,-,12,13</sub> | 5.6<br><sub>0,-,-,4,0</sub> | 8.5 · 7.5<br><sub>o 45% · u 55%</sub> | 5.3<br><sub>0,-,-,4,3</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>1,-,-,0,0</sub> | 2.5<br><sub>o 35% · u 65%</sub> | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.5 | 0.7 | 0.5 | 12.4 |
| Ja'Kobi Gillespie | 84% | 15.8<br><sub>24,11,11,3,4</sub> | 5.6<br><sub>17,0,3,0,0</sub> |  | 1.6<br><sub>1,1,0,0,0</sub> |  | 1.2<br><sub>2,2,0,0,0</sub> |  | 1.0<br><sub>5,0,1,0,0</sub> |  | 0.8 | 0.2 | 0.4 | 8.5 |
| Tarris Reed Jr. | 88% | 15.5<br><sub>3,18,20,2,1</sub> | 4.8<br><sub>0,8,6,0,0</sub> |  | 6.0<br><sub>1,4,8,0,1</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.7 | 0.8 | 11.3 |
| David Jones Garcia | 58% | 11.0<br><sub>-,-,2,-,1</sub> | 4.3<br><sub>-,-,0,-,0</sub> |  | 2.1<br><sub>-,-,1,-,0</sub> |  | 1.5<br><sub>-,-,0,-,0</sub> |  | 0.3<br><sub>-,-,0,-,0</sub> |  | 0.6 | 0.2 | 0.5 | 7.9 |

</details>


### IND @ LAL
Out: Adou Thiero (LAL), Tyrese Haliburton (IND), Quenton Jackson (IND), Ben Sheppard (IND), Braden Smith (IND)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 108.2–120.0 | IND 20% | 5.02 / 1.25 | LAL -11.5 | 227.5 | LAL -9.5 covers 57%; o231.5 42% |
| Expected (weighted by chance each plays) | 108.6–119.5 | IND 21% | 4.73 / 1.27 | LAL -10.5 | 227.5 | LAL -9.5 covers 55%; o231.5 42% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Matisse Thybulle (LAL) | Questionable | 55% | 16.1 | 4.5 | 2.0 | 0.8 | 0.6 | 1.6 | 0.5 | 0.5 | 7.3 | small |
| Johnny Furphy (IND) | Questionable | 55% | 12.2 | 3.3 | 2.8 | 1.0 | 0.2 | 0.5 | 0.1 | 0.6 | 7.1 | small |
| T.J. McConnell (IND) | Questionable | 55% | 17.5 | 8.7 | 2.3 | 5.6 | 0.2 | 1.1 | 0.2 | 1.5 | 16.6 | small |

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 98% | 33.8<br><sub>28,38,29,37,33</sub> | 14.8<br><sub>4,11,8,10,21</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>3,3,2,5,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 9.1<br><sub>4,10,6,9,10</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>0,3,0,2,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.1 | 2.9 | 26.8 |
| Pascal Siakam | 98% | 32.6<br><sub>28,30,23,36,36</sub> | 21.6<br><sub>20,19,14,18,24</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>6,5,2,1,5</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 3.9<br><sub>3,3,2,3,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>4,2,1,1,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.3 | 2.4 | 30.8 |
| Aaron Nesmith | 96% | 31.8<br><sub>33,34,23,33,31</sub> | 14.8<br><sub>10,32,13,22,16</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>6,6,1,2,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>4,3,2,1,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>2,6,3,3,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.3 | 1.8 | 21.6 |
| Kelly Oubre Jr. | 98% | 29.4<br><sub>33,31,30,24,26</sub> | 14.0<br><sub>14,8,33,9,12</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>7,4,2,3,1</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>0,2,1,0,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>2,2,8,0,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.5 | 1.4 | 19.5 |
| Ivica Zubac | 98% | 28.5<br><sub>32,36,24,28,29</sub> | 13.2<br><sub>14,28,7,16,16</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 10.7<br><sub>13,16,8,10,13</sub> | 10.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>1,3,2,2,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.5 | 1.9 | 25.9 |
| Obi Toppin | 98% | 21.4<br><sub>20,18,24,21,17</sub> | 11.3<br><sub>9,9,15,9,16</sub> | 11.5 · –<br><sub>o 45% · u 55%</sub> | 4.3<br><sub>5,4,4,1,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>0,3,2,2,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>1,1,3,3,4</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.2 | 1.2 | 17.3 |
| Jalen Slawson | 98% | 16.9<br><sub>9,14,21,27,13</sub> | 4.8<br><sub>3,5,5,8,0</sub> |  | 3.7<br><sub>0,2,7,9,2</sub> |  | 1.7<br><sub>2,0,4,4,1</sub> |  | 0.4<br><sub>1,1,1,1,0</sub> |  | 0.9 | 0.6 | 0.9 | 10.2 |
| Blake Wesley | 63% | 15.8<br><sub>-,-,-,-,16</sub> | 5.5<br><sub>-,-,-,-,7</sub> |  | 1.8<br><sub>-,-,-,-,1</sub> |  | 2.4<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.7 | 0.2 | 1.2 | 9.8 |
| Larry Nance Jr. | 72% | 14.2<br><sub>-,10,10,-,16</sub> | 4.7<br><sub>-,0,2,-,7</sub> |  | 2.9<br><sub>-,0,1,-,3</sub> |  | 0.9<br><sub>-,2,1,-,2</sub> |  | 0.5<br><sub>-,0,0,-,1</sub> |  | 0.7 | 0.2 | 0.7 | 8.5 |
| Kobe Brown | 63% | 13.7<br><sub>-,-,-,1,-</sub> | 4.8<br><sub>-,-,-,2,-</sub> |  | 2.4<br><sub>-,-,-,1,-</sub> |  | 1.3<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.1 | 0.8 | 8.5 |
| Jarace Walker | 52% | 13.7<br><sub>-,-,10,1,-</sub> | 5.6<br><sub>-,-,6,0,-</sub> |  | 3.0<br><sub>-,-,2,0,-</sub> |  | 1.5<br><sub>-,-,2,0,-</sub> |  | 0.6<br><sub>-,-,0,0,-</sub> |  | 0.5 | 0.2 | 0.9 | 10.0 |
| Jay Huff | 67% | 13.1<br><sub>16,2,10,10,-</sub> | 5.6<br><sub>13,0,5,0,-</sub> |  | 2.5<br><sub>5,0,3,1,-</sub> |  | 0.8<br><sub>1,0,0,1,-</sub> |  | 0.7<br><sub>3,0,0,0,-</sub> |  | 0.4 | 0.6 | 0.6 | 8.9 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic | 99% | 37.4<br><sub>-,-,35,37,-</sub> | 36.5<br><sub>-,-,42,42,-</sub> | 33.5 · –<br><sub>o 50% · u 50%</sub> | 7.2<br><sub>-,-,4,7,-</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 8.2<br><sub>-,-,4,11,-</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>-,-,8,6,-</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.9 | 0.5 | 4.2 | 51.9 |
| Austin Reaves | 99% | 37.3<br><sub>35,36,39,38,36</sub> | 24.9<br><sub>34,31,35,35,27</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>3,3,10,7,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.6<br><sub>7,10,4,8,8</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>0,1,5,6,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.5 | 2.8 | 35.1 |
| Walker Kessler | 99% | 32.9<br><sub>35,34,34,30,35</sub> | 11.2<br><sub>12,10,7,12,12</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 12.3<br><sub>12,10,12,8,13</sub> | 10.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>4,2,4,3,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.9 | 2.6 | 1.4 | 25.5 |
| Quentin Grimes | 99% | 32.5<br><sub>39,40,32,31,37</sub> | 12.9<br><sub>24,19,14,9,25</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>2,8,4,2,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 3.2<br><sub>3,5,1,3,7</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>2,5,3,3,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.4 | 1.5 | 19.7 |
| Jake LaRavia | 99% | 28.6<br><sub>24,29,28,34,37</sub> | 7.9<br><sub>2,15,6,11,13</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>4,8,4,2,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>3,3,4,3,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9<br><sub>0,2,0,2,2</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 1.4 | 0.6 | 0.9 | 14.7 |
| Ziaire Williams | 99% | 21.6<br><sub>21,17,13,20,32</sub> | 7.2<br><sub>5,4,3,3,14</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 2.8<br><sub>2,3,3,1,6</sub> |  | 1.2<br><sub>0,3,0,0,3</sub> |  | 1.1<br><sub>1,0,1,1,3</sub> |  | 1.0 | 0.3 | 0.7 | 11.2 |
| Collin Sexton | 99% | 17.7<br><sub>20,18,11,17,23</sub> | 9.8<br><sub>16,9,6,8,14</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>3,1,1,3,2</sub> |  | 2.0<br><sub>2,4,1,2,4</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.0<br><sub>1,3,0,1,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.7 | 0.2 | 1.4 | 13.8 |
| Sandro Mamukelashvili | 99% | 17.0<br><sub>17,22,17,9,19</sub> | 6.3<br><sub>10,9,4,0,6</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>1,3,0,2,6</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.2<br><sub>0,1,3,1,2</sub> |  | 0.7<br><sub>2,0,0,0,0</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 0.6 | 0.4 | 0.5 | 11.1 |
| Jarred Vanderbilt | 63% | 9.9<br><sub>-,4,-,-,11</sub> | 2.0<br><sub>-,2,-,-,0</sub> |  | 3.1<br><sub>-,3,-,-,5</sub> |  | 0.7<br><sub>-,0,-,-,1</sub> |  | 0.0<br><sub>-,0,-,-,0</sub> |  | 0.6 | 0.2 | 0.4 | 5.8 |
| Arthur Kaluma | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Cameron Carr | 48% | 8.4<br><sub>-,-,-,-,8</sub> | 3.6<br><sub>-,-,-,-,3</sub> |  | 1.2<br><sub>-,-,-,-,2</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.4 | 0.1 | 0.4 | 5.2 |
| Carson Cooper | 35% | 8.2<br><sub>13,-,-,-,-</sub> | 2.4<br><sub>4,-,-,-,-</sub> |  | 2.4<br><sub>4,-,-,-,-</sub> |  | 1.0<br><sub>4,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 5.8 |
| Kevon Looney | 8% | 7.4<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.7 |
| Jaden Hardy | 16% | 6.2<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.0 | 0.3 | 4.1 |
| Chris Manon | 52% | 5.5<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.0 |
| Bronny James | 36% | 5.2<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 2.2 |

</details>


### DEN @ LAC
Out: Bradley Beal (LAC), Darius Garland (LAC), Isaiah Jackson (LAC), Trevon Brazile (DEN), Bryce Hopkins (DEN), Cam Whitmore (DEN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Rui Hachimura 3PM under 1.5 | DEN @ LAC | draftkings | 2.46 | 2.44 | 1.95 | 51.2% | 38.0% | 41.0% | +0.8% | +25.9% | 0.1% |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 33.6<br><sub>37,32,33,39,39</sub> | 22.9<br><sub>17,31,20,33,29</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>2,5,2,5,7</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.7<br><sub>7,4,2,10,10</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>1,5,2,4,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.6 | 2.4 | 32.7 |
| Nikola Jokic | 99% | 33.5<br><sub>32,30,34,39,37</sub> | 23.8<br><sub>18,19,30,29,18</sub> | 24.5 · –<br><sub>o 49% · u 51%</sub> | 10.5<br><sub>4,5,5,11,4</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 9.2<br><sub>7,10,6,9,7</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>2,0,1,2,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.7 | 3.5 | 43.4 |
| Christian Braun | 99% | 28.5<br><sub>30,29,32,33,33</sub> | 10.6<br><sub>10,19,9,6,9</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>4,2,7,3,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>4,2,1,3,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1<br><sub>1,3,1,0,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.3 | 1.0 | 16.9 |
| Rui Hachimura | 99% | 27.5<br><sub>-,-,-,-,33</sub> | 11.7<br><sub>-,-,-,-,9</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>-,-,-,-,6</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.2<br><sub>-,-,-,-,0</sub> |  | 1.6<br><sub>-,-,-,-,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.3 | 0.9 | 17.9 |
| Cameron Johnson | 99% | 26.1<br><sub>21,23,26,27,29</sub> | 12.1<br><sub>13,13,9,8,14</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>1,5,3,3,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>0,8,2,1,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>3,2,1,2,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.2 | 0.9 | 17.7 |
| Derrick Jones Jr. | 99% | 21.4<br><sub>-,-,-,-,21</sub> | 8.0<br><sub>-,-,-,-,12</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>-,-,-,-,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.0<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.6 | 0.8 | 12.4 |
| DeMar DeRozan | 98% | 17.7<br><sub>23,21,22,21,13</sub> | 9.0<br><sub>15,9,17,12,4</sub> |  | 1.9<br><sub>2,1,4,4,4</sub> |  | 2.1<br><sub>3,4,1,4,1</sub> |  | 0.2<br><sub>0,0,1,0,0</sub> |  | 0.6 | 0.2 | 0.9 | 13.1 |
| Kris Dunn | 99% | 16.4<br><sub>-,-,-,-,16</sub> | 4.4<br><sub>-,-,-,-,5</sub> | 3.5 · –<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>-,-,-,-,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.4<br><sub>-,-,-,-,1</sub> |  | 1.1 | 0.2 | 0.9 | 9.0 |
| Marvin Bagley III | 99% | 13.0<br><sub>12,15,14,20,11</sub> | 6.5<br><sub>5,8,10,6,6</sub> |  | 3.6<br><sub>3,2,1,5,2</sub> |  | 0.7<br><sub>0,0,2,0,0</sub> |  | 0.3<br><sub>1,0,2,0,0</sub> |  | 0.4 | 0.4 | 0.6 | 10.7 |
| Julian Strawther | 91% | 12.8<br><sub>23,16,16,22,9</sub> | 6.5<br><sub>17,17,10,10,0</sub> |  | 1.8<br><sub>5,5,1,1,2</sub> |  | 1.1<br><sub>2,1,4,2,1</sub> |  | 0.8<br><sub>3,2,0,2,0</sub> |  | 0.4 | 0.1 | 0.7 | 9.4 |
| Spencer Jones | 72% | 9.3<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.3 |
| Ryan Nembhard | 67% | 7.9<br><sub>11,16,15,9,-</sub> | 2.7<br><sub>0,5,5,0,-</sub> |  | 0.8<br><sub>2,0,2,2,-</sub> |  | 1.6<br><sub>2,3,3,2,-</sub> |  | 0.2<br><sub>0,1,1,0,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.1 |
| Tyus Jones | 48% | 6.2<br><sub>4,3,-,-,-</sub> | 1.8<br><sub>0,0,-,-,-</sub> |  | 0.6<br><sub>0,0,-,-,-</sub> |  | 1.1<br><sub>0,0,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.4 |
| Alpha Diallo | 47% | 6.1<br><sub>4,3,-,-,-</sub> | 2.2<br><sub>2,0,-,-,-</sub> |  | 1.1<br><sub>1,1,-,-,-</sub> |  | 0.5<br><sub>0,0,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Max Strus | 99% | 31.9<br><sub>21,24,20,26,36</sub> | 12.3<br><sub>5,3,3,8,25</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>4,9,3,2,5</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 3.6<br><sub>1,1,0,2,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>1,1,1,2,7</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.1 | 1.5 | 21.1 |
| Brandon Ingram | 98% | 31.3<br><sub>35,41,26,9,30</sub> | 19.6<br><sub>18,22,12,5,22</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>4,6,4,4,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>8,6,1,3,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>2,1,1,0,3</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.8 | 0.7 | 2.7 | 29.2 |
| Aaron Gordon | 99% | 28.8<br><sub>18,26,27,-,-</sub> | 13.0<br><sub>2,5,8,-,-</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>3,4,8,-,-</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>5,3,2,-,-</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>0,1,0,-,-</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.5 | 1.4 | 21.4 |
| Kobe Sanders | 93% | 28.8<br><sub>14,14,24,26,29</sub> | 11.2<br><sub>6,6,9,6,9</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>1,3,3,2,0</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.6<br><sub>0,1,2,0,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>2,2,3,0,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.2 | 1.3 | 17.1 |
| Keaton Wagler | 99% | 28.5<br><sub>16,17,26,24,28</sub> | 14.2<br><sub>10,7,14,20,9</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>8,2,3,4,3</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>1,3,2,1,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>1,1,1,3,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.1 | 1.8 | 21.9 |
| Brook Lopez | 99% | 27.4<br><sub>23,27,22,18,28</sub> | 13.7<br><sub>7,0,7,9,21</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 5.3<br><sub>2,2,3,2,8</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>1,2,0,2,1</sub> |  | 1.8<br><sub>0,0,1,3,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.6 | 0.9 | 1.1 | 21.2 |
| Baba Miller | 72% | 26.1<br><sub>14,-,16,31,26</sub> | 11.6<br><sub>16,-,4,7,15</sub> |  | 4.4<br><sub>2,-,2,5,9</sub> |  | 3.1<br><sub>0,-,1,3,3</sub> |  | 0.7<br><sub>0,-,0,1,0</sub> |  | 0.9 | 0.6 | 1.3 | 19.1 |
| Yanic Konan Niederhauser | 88% | 20.7<br><sub>-,-,-,20,-</sub> | 7.0<br><sub>-,-,-,9,-</sub> |  | 5.2<br><sub>-,-,-,7,-</sub> |  | 0.8<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.6 | 1.1 | 1.4 | 13.0 |
| Gradey Dick | 63% | 19.4<br><sub>-,-,9,18,17</sub> | 8.4<br><sub>-,-,9,5,5</sub> |  | 3.0<br><sub>-,-,2,0,6</sub> |  | 1.2<br><sub>-,-,0,0,2</sub> |  | 0.8<br><sub>-,-,1,1,1</sub> |  | 0.7 | 0.1 | 0.8 | 12.6 |
| Cam Christie | 52% | 14.9<br><sub>-,-,-,15,-</sub> | 5.4<br><sub>-,-,-,7,-</sub> |  | 2.0<br><sub>-,-,-,1,-</sub> |  | 1.2<br><sub>-,-,-,2,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.6 | 0.1 | 0.8 | 8.7 |
| Jalen Pickett | 38% | 14.1<br><sub>-,-,-,12,-</sub> | 5.3<br><sub>-,-,-,8,-</sub> |  | 1.8<br><sub>-,-,-,1,-</sub> |  | 2.5<br><sub>-,-,-,3,-</sub> |  | 0.7<br><sub>-,-,-,2,-</sub> |  | 0.4 | 0.1 | 0.8 | 9.6 |
| Zeke Nnaji | 52% | 14.0<br><sub>-,-,-,-,-</sub> | 5.0<br><sub>-,-,-,-,-</sub> |  | 3.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.6 | 0.6 | 8.7 |
| Nick Martinelli | 52% | 12.3<br><sub>-,-,3,11,-</sub> | 4.9<br><sub>-,-,0,4,-</sub> |  | 3.3<br><sub>-,-,1,5,-</sub> |  | 1.3<br><sub>-,-,0,3,-</sub> |  | 0.4<br><sub>-,-,0,0,-</sub> |  | 0.4 | 0.2 | 0.7 | 9.4 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-21/`._
