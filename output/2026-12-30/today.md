# NBA model · Wed 30 Dec 2026 (US date)

Updated **Thu 31 Dec, 08:19 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-30/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

2 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| HOU @ GSW | player minutes | Reed Sheppard projected 30 min; most in his last 10 games is 24 | minutes 30 vs 19 this season; teammates out: Durant, VanVleet (~63 min a game) |
| HOU @ GSW | player points | Reed Sheppard projected 16.8 pts vs DraftKings line 9.5 | minutes 30 vs 19 this season; scoring 0.56/min vs 0.47 this season, 0.52 last season; teammates out: Durant, VanVleet (~63 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Miles Bridges AST over 3.5 (4+) | PHI @ PHX | draftkings | 3.90 | 3.70 | 2.78 | 36.0% | 24.0% | 27.0% | +5.5% | +40.4% | 0.5% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trae Young AST over 15.5 (16+) | WAS @ TOR | draftkings | 24.00 | 18.80 | 10.59 | 9.4% | 3.9% | 5.3% | +27.6% | +126.7% | 0.3% |
| Jabari Smith Jr. PTS over 29.5 (30+) | HOU @ GSW | draftkings | 27.00 | 21.60 | 12.46 | 8.0% | 3.5% | 4.6% | +25.0% | +116.7% | 0.2% |
| Trae Young AST over 13.5 (14+) | WAS @ TOR | draftkings | 10.60 | 8.78 | 5.30 | 18.9% | 8.8% | 11.4% | +20.7% | +99.9% | 0.5% |
| Devin Booker PA over 54.5 (55+) | PHI @ PHX | draftkings | 23.00 | 19.38 | 12.00 | 8.3% | 4.1% | 5.2% | +18.6% | +91.7% | 0.2% |
| Trae Young PRA over 49.5 (50+) | WAS @ TOR | draftkings | 19.40 | 16.37 | 10.14 | 9.9% | 4.8% | 6.1% | +18.5% | +91.2% | 0.2% |
| Alex Sarr AST over 3.5 (4+) | WAS @ TOR | draftkings | 8.40 | 7.18 | 4.53 | 22.1% | 11.1% | 13.9% | +17.0% | +85.5% | 0.6% |
| Devin Booker PTS over 49.5 (50+) | PHI @ PHX | draftkings | 26.00 | 22.42 | 14.31 | 7.0% | 3.6% | 4.5% | +16.1% | +81.8% | 0.2% |
| Trae Young PRA over 44.5 (45+) | WAS @ TOR | draftkings | 9.80 | 8.54 | 5.55 | 18.0% | 9.5% | 11.7% | +14.7% | +76.5% | 0.4% |
| Devin Booker PA over 49.5 (50+) | PHI @ PHX | draftkings | 12.00 | 10.55 | 6.95 | 14.4% | 7.8% | 9.5% | +13.8% | +72.7% | 0.3% |
| Devin Booker PTS over 44.5 (45+) | PHI @ PHX | draftkings | 13.40 | 11.92 | 8.00 | 12.5% | 7.0% | 8.4% | +12.4% | +67.5% | 0.2% |
| Miles Bridges AST over 5.5 (6+) | PHI @ PHX | draftkings | 15.60 | 14.01 | 9.53 | 10.5% | 6.0% | 7.1% | +11.4% | +63.6% | 0.2% |
| RJ Barrett PTS over 39.5 (40+) | WAS @ TOR | draftkings | 23.00 | 20.70 | 14.17 | 7.1% | 4.1% | 4.8% | +11.1% | +62.4% | 0.1% |
| Trae Young PTS over 34.5 (35+) | WAS @ TOR | draftkings | 18.00 | 16.31 | 11.31 | 8.8% | 5.2% | 6.1% | +10.3% | +59.1% | 0.1% |
| Trae Young AST over 11.5 (12+) | WAS @ TOR | draftkings | 4.70 | 4.26 | 2.96 | 33.8% | 19.9% | 23.4% | +10.2% | +58.9% | 0.7% |
| Trae Young PRA over 39.5 (40+) | WAS @ TOR | draftkings | 4.88 | 4.50 | 3.21 | 31.1% | 19.1% | 22.2% | +8.4% | +51.9% | 0.5% |
| Amen Thompson AST over 9.5 (10+) | HOU @ GSW | draftkings | 28.00 | 26.04 | 18.85 | 5.3% | 3.3% | 3.8% | +7.6% | +48.5% | 0.1% |
| Trae Young PTS over 29.5 (30+) | WAS @ TOR | draftkings | 8.00 | 7.48 | 5.47 | 18.3% | 11.7% | 13.4% | +7.0% | +46.3% | 0.2% |
| CHI to win | BOS @ CHI | sportsbet | 5.60 | 5.24 | 3.41 | 29.4% | 19.1% | 19.1% | +6.9% | +64.4% | 0.4% |
| AJ Dybantsa PTS over 34.5 (35+) | WAS @ TOR | draftkings | 18.00 | 16.84 | 12.35 | 8.1% | 5.2% | 5.9% | +6.8% | +45.7% | 0.1% |
| Jeremiah Fears STL over 2.5 (3+) | NOP @ DET | draftkings | 7.80 | 7.33 | 5.41 | 18.5% | 12.0% | 13.7% | +6.5% | +44.3% | 0.2% |
| Devin Booker PA over 44.5 (45+) | PHI @ PHX | draftkings | 5.89 | 5.56 | 4.14 | 24.2% | 15.9% | 18.0% | +6.0% | +42.4% | 0.3% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trae Young AST over 10.5 (11+) | WAS @ TOR | draftkings | 3.22 | 3.05 | 2.30 | 43.6% | 29.0% | 32.8% | +5.4% | +40.3% | 0.6% |

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Reed Sheppard PRA over 19.5 (20+) | HOU @ GSW | draftkings | 3.68 | Alperen Sengun | 68.8% | 51.5% | +18.4% |
| Reed Sheppard PR over 14.5 (15+) | HOU @ GSW | draftkings | 2.71 | Alperen Sengun | 73.6% | 60.5% | +10.5% |
| Reed Sheppard AST over 3.5 (4+) | HOU @ GSW | draftkings | 3.07 | Alperen Sengun | 62.3% | 46.1% | +9.0% |
| Reed Sheppard PA over 12.5 (13+) | HOU @ GSW | draftkings | 1.95 | Alperen Sengun | 87.2% | 76.2% | +7.4% |
| Reed Sheppard PRA over 14.5 (15+) | HOU @ GSW | draftkings | 1.88 | Alperen Sengun | 88.6% | 77.6% | +6.6% |
| Reed Sheppard PTS over 9.5 (10+) | HOU @ GSW | draftkings | 1.91 | Alperen Sengun | 84.8% | 75.9% | +6.0% |
| Reed Sheppard PR over 11.5 (12+) | HOU @ GSW | draftkings | 1.83 | Alperen Sengun | 87.0% | 77.5% | +5.2% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| NOP @ DET | Thu 31 Dec 11:00 | 105.6–114.5 | NOP 27% | 3.77 / 1.36 | DET -8.5 | 219.5 | DET -9.5 covers 48%; o217.5 55% |
| WAS @ TOR | Thu 31 Dec 11:30 | 105.4–110.9 | WAS 35% | 2.87 / 1.54 | TOR -5.5 | 216.5 | TOR -8.5 covers 42%; o218.5 45% |
| BOS @ CHI | Thu 31 Dec 12:00 | 118.2–110.6 | BOS 71% | 1.42 / 3.41 | CHI +7.5 | 228.5 | CHI +12.5 covers 64%; o225.5 57% |
| PHI @ PHX | Thu 31 Dec 13:00 | 107.7–112.8 | PHI 36% | 2.79 / 1.56 | PHX -5.5 | 220.5 | PHX -4.5 covers 52%; o221.5 47% |
| NYK @ UTA | Thu 31 Dec 13:00 | 117.5–110.1 | NYK 70% | 1.43 / 3.31 | UTA +7.5 | 227.5 | UTA +5.5 covers 44%; o224.5 56% |
| HOU @ GSW | Thu 31 Dec 14:00 | 108.4–110.8 | HOU 43% | 2.30 / 1.77 | GSW -2.5 | 219.5 | GSW +7.5 covers 75%; o222.5 43% |

### NOP @ DET
Out: John Collins (DET), Cade Cunningham (DET), Taurean Prince (DET), Saddiq Bey (NOP), Jaron Pierre Jr. (NOP)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 105.6–114.5 | NOP 27% | 3.77 / 1.36 | DET -8.5 | 219.5 | DET -9.5 covers 48%; o217.5 55% |
| Expected (weighted by chance each plays) | 105.9–116.1 | NOP 23% | 4.28 / 1.30 | DET -10.5 | 221.5 | DET -9.5 covers 52%; o217.5 59% |
| if Michael Porter Jr. plays | 106.7–114.9 | NOP 28% | 3.58 / 1.39 | DET -8.5 | 221.5 | DET -9.5 covers 46%; o217.5 58% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Michael Porter Jr. (NOP) | Questionable | 55% | 33.0 | 18.1 | 6.8 | 2.1 | 2.5 | 0.9 | 0.4 | 1.9 | 27.0 | full tables below |
| Tolu Smith (DET) | Questionable | 55% | 15.5 | 5.7 | 5.8 | 0.9 | 0.0 | 0.4 | 0.8 | 0.8 | 12.4 | small |
| Jalen Duren (DET) | Questionable | 55% | 19.0 | 11.5 | 6.9 | 1.6 | 0.1 | 0.5 | 1.0 | 1.4 | 20.0 | small |

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson | 98% | 35.9<br><sub>40,29,-,39,30</sub> | 23.3<br><sub>17,8,-,29,12</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 6.1<br><sub>4,3,-,4,3</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>3,0,-,4,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.5<br><sub>1,0,-,1,0</sub> |  | 1.4 | 0.8 | 3.1 | 32.8 |
| Jeremiah Fears | 99% | 34.2<br><sub>37,36,39,32,29</sub> | 17.2<br><sub>12,16,24,15,14</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>3,3,5,5,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.2<br><sub>2,5,6,4,6</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>2,0,2,0,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.5 | 0.6 | 3.1 | 27.1 |
| Jalen Green | 99% | 30.9<br><sub>32,34,35,19,27</sub> | 16.8<br><sub>15,16,19,11,14</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>5,4,0,1,1</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.1<br><sub>5,5,1,0,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>3,2,2,1,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.4 | 2.5 | 23.7 |
| Derik Queen | 99% | 25.9<br><sub>24,16,25,15,20</sub> | 12.2<br><sub>8,2,7,8,6</sub> | 8.5 · –<br><sub>o 55% · u 45%</sub> | 8.3<br><sub>10,4,6,5,9</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>1,3,3,2,5</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.4<br><sub>0,0,1,0,0</sub> |  | 1.1 | 1.2 | 2.5 | 23.4 |
| Herbert Jones | 99% | 24.2<br><sub>9,12,17,19,21</sub> | 6.2<br><sub>0,3,5,3,4</sub> |  | 2.7<br><sub>0,1,2,0,5</sub> |  | 1.7<br><sub>1,2,0,0,0</sub> |  | 0.8<br><sub>0,1,1,0,0</sub> |  | 1.5 | 0.5 | 1.1 | 10.6 |
| Bryce McGowens | 91% | 21.0<br><sub>23,14,23,18,7</sub> | 7.5<br><sub>13,2,9,0,0</sub> |  | 2.4<br><sub>3,3,1,2,0</sub> |  | 1.4<br><sub>3,1,1,0,0</sub> |  | 0.7<br><sub>1,0,0,0,0</sub> |  | 0.9 | 0.3 | 0.8 | 11.3 |
| Trendon Watford | 98% | 20.4<br><sub>-,20,22,7,16</sub> | 6.7<br><sub>-,12,5,0,3</sub> |  | 4.0<br><sub>-,3,6,0,2</sub> |  | 1.7<br><sub>-,0,3,0,1</sub> |  | 0.4<br><sub>-,2,0,0,1</sub> |  | 0.6 | 0.5 | 1.1 | 12.4 |
| Yves Missi | 99% | 19.1<br><sub>19,23,19,17,6</sub> | 5.8<br><sub>9,7,2,6,2</sub> |  | 6.3<br><sub>9,6,6,6,2</sub> |  | 1.1<br><sub>1,0,4,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.2 | 0.9 | 13.2 |
| Bennedict Mathurin | 84% | 18.0<br><sub>-,-,-,-,10</sub> | 7.7<br><sub>-,-,-,-,6</sub> |  | 3.0<br><sub>-,-,-,-,1</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,1</sub> |  | 0.5 | 0.2 | 1.2 | 12.0 |
| DeAndre Jordan | 58% | 15.0<br><sub>-,-,1,17,15</sub> | 3.6<br><sub>-,-,0,2,0</sub> |  | 5.4<br><sub>-,-,0,7,6</sub> |  | 0.8<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.6 | 0.8 | 9.8 |
| Karlo Matkovic | 64% | 14.0<br><sub>-,-,-,-,3</sub> | 4.8<br><sub>-,-,-,-,2</sub> |  | 3.3<br><sub>-,-,-,-,1</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.6 | 0.6 | 8.7 |
| Terance Mann | 52% | 12.9<br><sub>10,-,-,-,8</sub> | 3.1<br><sub>2,-,-,-,6</sub> |  | 1.6<br><sub>1,-,-,-,1</sub> |  | 1.1<br><sub>0,-,-,-,1</sub> |  | 0.3<br><sub>0,-,-,-,2</sub> |  | 0.4 | 0.2 | 0.5 | 5.7 |

</details>

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 32.3<br><sub>31,36,21,37,29</sub> | 16.7<br><sub>23,21,10,9,9</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>1,5,4,4,0</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 5.3<br><sub>4,6,4,13,5</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>4,5,2,0,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.3 | 2.1 | 25.6 |
| Ausar Thompson | 99% | 31.2<br><sub>30,31,23,24,37</sub> | 13.4<br><sub>12,12,7,12,10</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 9.1<br><sub>8,5,8,3,15</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 6.1<br><sub>7,13,2,5,9</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 0.1<br><sub>0,0,1,0,0</sub> |  | 1.8 | 1.4 | 1.9 | 28.6 |
| Duncan Robinson | 99% | 31.2<br><sub>34,33,22,31,31</sub> | 15.8<br><sub>15,22,8,16,12</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>3,5,1,2,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>6,2,5,2,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>5,5,2,4,4</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.3 | 1.1 | 21.6 |
| Isaiah Joe | 99% | 30.2<br><sub>27,30,24,32,32</sub> | 16.5<br><sub>6,14,17,28,13</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>4,0,1,0,5</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 3.1<br><sub>1,8,2,3,3</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 3.1<br><sub>0,4,2,7,1</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.3 | 1.3 | 22.7 |
| Kevin Huerter | 99% | 29.1<br><sub>29,25,25,29,32</sub> | 13.2<br><sub>15,8,12,7,19</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>2,3,5,1,6</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.8<br><sub>6,2,7,3,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>3,0,2,1,4</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.7 | 1.4 | 20.7 |
| Paul Reed | 93% | 25.2<br><sub>18,21,16,21,26</sub> | 13.1<br><sub>4,12,10,8,15</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 8.4<br><sub>5,8,7,5,11</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>1,2,0,3,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.3<br><sub>0,0,0,0,1</sub> |  | 1.4 | 1.4 | 1.4 | 23.6 |
| Ronald Holland II | 99% | 20.4<br><sub>18,12,15,23,17</sub> | 9.7<br><sub>7,9,7,16,15</sub> |  | 4.5<br><sub>4,2,1,8,2</sub> |  | 1.6<br><sub>2,1,0,1,0</sub> |  | 0.7<br><sub>1,1,0,1,0</sub> |  | 1.0 | 0.6 | 1.0 | 15.8 |
| Ebuka Okorie | 91% | 14.0<br><sub>16,12,20,13,18</sub> | 7.0<br><sub>14,6,14,8,5</sub> |  | 1.2<br><sub>0,0,4,0,2</sub> |  | 1.3<br><sub>1,1,1,0,4</sub> |  | 0.5<br><sub>2,0,0,0,1</sub> |  | 0.6 | 0.1 | 0.8 | 9.5 |
| Javonte Green | 99% | 13.6<br><sub>7,9,21,7,5</sub> | 5.3<br><sub>3,6,0,3,2</sub> |  | 2.2<br><sub>0,0,1,0,0</sub> |  | 0.5<br><sub>0,1,0,0,1</sub> |  | 0.7<br><sub>0,2,0,0,0</sub> |  | 0.7 | 0.3 | 0.3 | 8.0 |
| Elijah Harkless | 48% | 10.9<br><sub>-,-,13,-,-</sub> | 3.8<br><sub>-,-,4,-,-</sub> |  | 1.4<br><sub>-,-,0,-,-</sub> |  | 2.4<br><sub>-,-,2,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.2 | 0.8 | 7.5 |
| Chaz Lanier | 58% | 9.4<br><sub>-,-,8,-,5</sub> | 3.6<br><sub>-,-,0,-,0</sub> |  | 0.8<br><sub>-,-,0,-,1</sub> |  | 0.5<br><sub>-,-,0,-,0</sub> |  | 0.5<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.1 | 0.2 | 4.9 |
| Isaac Jones | 48% | 8.7<br><sub>-,-,-,-,9</sub> | 2.9<br><sub>-,-,-,-,4</sub> |  | 2.5<br><sub>-,-,-,-,2</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.6 | 0.4 | 5.8 |

</details>

<details><summary>if Michael Porter Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins (DET) | 99% | 32.3<br><sub>31,36,21,37,29</sub> | 16.9<br><sub>23,21,10,9,9</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>1,5,4,4,0</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 5.3<br><sub>4,6,4,13,5</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>4,5,2,0,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.3 | 2.1 | 25.7 |
| Ausar Thompson (DET) | 99% | 31.2<br><sub>30,31,23,24,37</sub> | 13.4<br><sub>12,12,7,12,10</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 9.1<br><sub>8,5,8,3,15</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 6.1<br><sub>7,13,2,5,9</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 0.1<br><sub>0,0,1,0,0</sub> |  | 1.8 | 1.4 | 1.9 | 28.7 |
| Duncan Robinson (DET) | 99% | 31.1<br><sub>34,33,22,31,31</sub> | 15.9<br><sub>15,22,8,16,12</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>3,5,1,2,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>6,2,5,2,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>5,5,2,4,4</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.3 | 1.1 | 21.7 |
| Isaiah Joe (DET) | 99% | 30.2<br><sub>27,30,24,32,32</sub> | 16.5<br><sub>6,14,17,28,13</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>4,0,1,0,5</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 3.1<br><sub>1,8,2,3,3</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 3.1<br><sub>0,4,2,7,1</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.3 | 1.4 | 22.7 |
| Kevin Huerter (DET) | 99% | 29.1<br><sub>29,25,25,29,32</sub> | 13.2<br><sub>15,8,12,7,19</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>2,3,5,1,6</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.8<br><sub>6,2,7,3,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>3,0,2,1,4</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.7 | 1.4 | 20.8 |
| Paul Reed (DET) | 93% | 25.1<br><sub>18,21,16,21,26</sub> | 13.0<br><sub>4,12,10,8,15</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 8.3<br><sub>5,8,7,5,11</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>1,2,0,3,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.3<br><sub>0,0,0,0,1</sub> |  | 1.4 | 1.4 | 1.4 | 23.5 |
| Ronald Holland II (DET) | 99% | 20.4<br><sub>18,12,15,23,17</sub> | 9.8<br><sub>7,9,7,16,15</sub> |  | 4.5<br><sub>4,2,1,8,2</sub> |  | 1.6<br><sub>2,1,0,1,0</sub> |  | 0.7<br><sub>1,1,0,1,0</sub> |  | 1.0 | 0.6 | 1.0 | 15.8 |
| Ebuka Okorie (DET) | 91% | 14.0<br><sub>16,12,20,13,18</sub> | 7.1<br><sub>14,6,14,8,5</sub> |  | 1.2<br><sub>0,0,4,0,2</sub> |  | 1.3<br><sub>1,1,1,0,4</sub> |  | 0.5<br><sub>2,0,0,0,1</sub> |  | 0.6 | 0.1 | 0.8 | 9.6 |
| Javonte Green (DET) | 99% | 13.6<br><sub>7,9,21,7,5</sub> | 5.3<br><sub>3,6,0,3,2</sub> |  | 2.2<br><sub>0,0,1,0,0</sub> |  | 0.5<br><sub>0,1,0,0,1</sub> |  | 0.7<br><sub>0,2,0,0,0</sub> |  | 0.7 | 0.3 | 0.3 | 8.0 |
| Elijah Harkless (DET) | 48% | 11.0<br><sub>-,-,13,-,-</sub> | 3.9<br><sub>-,-,4,-,-</sub> |  | 1.3<br><sub>-,-,0,-,-</sub> |  | 2.3<br><sub>-,-,2,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.2 | 0.8 | 7.5 |
| Chaz Lanier (DET) | 58% | 9.4<br><sub>-,-,8,-,5</sub> | 3.6<br><sub>-,-,0,-,0</sub> |  | 0.8<br><sub>-,-,0,-,1</sub> |  | 0.5<br><sub>-,-,0,-,0</sub> |  | 0.5<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.1 | 0.2 | 4.9 |
| Isaac Jones (DET) | 48% | 8.6<br><sub>-,-,-,-,9</sub> | 2.8<br><sub>-,-,-,-,4</sub> |  | 2.5<br><sub>-,-,-,-,2</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.6 | 0.4 | 5.7 |
| Zion Williamson (NOP) | 98% | 35.3<br><sub>40,29,-,39,30</sub> | 21.5<br><sub>17,8,-,29,12</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 5.9<br><sub>4,3,-,4,3</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>3,0,-,4,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.4<br><sub>1,0,-,1,0</sub> |  | 1.4 | 0.8 | 2.9 | 30.6 |
| Jeremiah Fears (NOP) | 99% | 33.4<br><sub>37,36,39,32,29</sub> | 15.6<br><sub>12,16,24,15,14</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>3,3,5,5,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.9<br><sub>2,5,6,4,6</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.1<br><sub>2,0,2,0,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.4 | 0.6 | 2.9 | 25.0 |
| Michael Porter Jr. (NOP) | 100% | 33.0<br><sub>30,31,28,32,25</sub> | 18.1<br><sub>12,11,11,19,10</sub> | 16.5 · – | 6.8<br><sub>11,10,9,9,0</sub> | 5.5 | 2.1<br><sub>3,4,1,3,2</sub> | 1.5 | 2.5<br><sub>0,2,1,1,2</sub> | 2.5 | 0.9 | 0.4 | 1.9 | 27.0 |
| Jalen Green (NOP) | 99% | 30.1<br><sub>32,34,35,19,27</sub> | 15.3<br><sub>15,16,19,11,14</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>5,4,0,1,1</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>5,5,1,0,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>3,2,2,1,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.4 | 2.4 | 21.9 |
| Derik Queen (NOP) | 99% | 21.4<br><sub>24,16,25,15,20</sub> | 9.7<br><sub>8,2,7,8,6</sub> | 8.5 · –<br><sub>o 55% · u 45%</sub> | 6.7<br><sub>10,4,6,5,9</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>1,3,3,2,5</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.9 | 1.0 | 2.0 | 18.8 |
| Herbert Jones (NOP) | 99% | 20.3<br><sub>9,12,17,19,21</sub> | 5.1<br><sub>0,3,5,3,4</sub> |  | 2.2<br><sub>0,1,2,0,5</sub> |  | 1.3<br><sub>1,2,0,0,0</sub> |  | 0.6<br><sub>0,1,1,0,0</sub> |  | 1.2 | 0.4 | 0.9 | 8.6 |
| Trendon Watford (NOP) | 98% | 16.5<br><sub>-,20,22,7,16</sub> | 5.0<br><sub>-,12,5,0,3</sub> |  | 3.2<br><sub>-,3,6,0,2</sub> |  | 1.3<br><sub>-,0,3,0,1</sub> |  | 0.3<br><sub>-,2,0,0,1</sub> |  | 0.5 | 0.4 | 1.0 | 9.5 |
| Yves Missi (NOP) | 99% | 16.3<br><sub>19,23,19,17,6</sub> | 4.8<br><sub>9,7,2,6,2</sub> |  | 5.3<br><sub>9,6,6,6,2</sub> |  | 0.9<br><sub>1,0,4,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.1 | 0.7 | 11.0 |
| Bryce McGowens (NOP) | 91% | 15.7<br><sub>23,14,23,18,7</sub> | 5.3<br><sub>13,2,9,0,0</sub> |  | 1.8<br><sub>3,3,1,2,0</sub> |  | 1.0<br><sub>3,1,1,0,0</sub> |  | 0.4<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.2 | 0.6 | 8.1 |
| Bennedict Mathurin (NOP) | 84% | 13.8<br><sub>-,-,-,-,10</sub> | 6.1<br><sub>-,-,-,-,6</sub> |  | 2.2<br><sub>-,-,-,-,1</sub> |  | 1.0<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.4 | 0.1 | 1.0 | 9.3 |
| DeAndre Jordan (NOP) | 58% | 13.0<br><sub>-,-,1,17,15</sub> | 3.1<br><sub>-,-,0,2,0</sub> |  | 4.7<br><sub>-,-,0,7,6</sub> |  | 0.6<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.3 | 0.5 | 0.7 | 8.4 |
| Karlo Matkovic (NOP) | 64% | 9.5<br><sub>-,-,-,-,3</sub> | 3.3<br><sub>-,-,-,-,2</sub> |  | 2.3<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.4 | 0.4 | 6.0 |
| Terance Mann (NOP) | 52% | 9.3<br><sub>10,-,-,-,8</sub> | 2.2<br><sub>2,-,-,-,6</sub> |  | 1.1<br><sub>1,-,-,-,1</sub> |  | 0.7<br><sub>0,-,-,-,1</sub> |  | 0.1<br><sub>0,-,-,-,2</sub> |  | 0.3 | 0.1 | 0.3 | 4.0 |

</details>


### WAS @ TOR
Out: Scottie Barnes (TOR), Trayce Jackson-Davis (TOR), Kawhi Leonard (TOR), Justin Champagnie (WAS), Kyshawn George (WAS), Draymond Green (WAS), Moses Moody (WAS), Kristaps Porzingis (WAS), Will Riley (WAS), Tristan Vukcevic (WAS), Jamir Watkins (WAS)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trae Young 3PM over 2.5 (3+) | WAS @ TOR | draftkings | 2.41 | 2.41 | 2.03 | 49.2% | 38.9% | 41.5% | +0.0% | +18.6% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 105.4–110.9 | WAS 35% | 2.87 / 1.54 | TOR -5.5 | 216.5 | TOR -8.5 covers 42%; o218.5 45% |
| Expected (weighted by chance each plays) | 104.6–113.8 | WAS 26% | 3.85 / 1.35 | TOR -9.5 | 218.5 | TOR -8.5 covers 52%; o218.5 51% |
| if Immanuel Quickley plays | 104.9–113.8 | WAS 26% | 3.82 / 1.35 | TOR -8.5 | 218.5 | TOR -8.5 covers 51%; o218.5 50% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Felix Okpara (WAS) | Day-To-Day | 70% | 12.0 | 3.4 | 2.6 | 0.7 | 0.1 | 0.4 | 0.4 | 0.6 | 6.7 | small |
| Immanuel Quickley (TOR) | Questionable | 55% | 31.4 | 20.1 | 3.9 | 7.6 | 2.5 | 1.2 | 0.1 | 1.9 | 31.6 | full tables below |
| Nate Bittle (TOR) | Questionable | 55% | 11.1 | 4.3 | 2.6 | 0.6 | 0.5 | 0.3 | 0.7 | 0.5 | 7.5 | small |
| Kevin McCullar Jr. (TOR) | Day-To-Day | 70% | 9.1 | 3.1 | 1.6 | 1.1 | 0.2 | 0.5 | 0.1 | 0.5 | 5.8 | small |

<details><summary>WAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Dybantsa | 99% | 38.1<br><sub>37,35,33,34,32</sub> | 21.9<br><sub>10,23,18,25,12</sub> | 19.5 · –<br><sub>o 53% · u 47%</sub> | 7.0<br><sub>9,6,5,3,4</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>6,5,4,5,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>0,1,1,0,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.7 | 3.5 | 33.0 |
| Trae Young | 99% | 36.6<br><sub>37,34,33,34,34</sub> | 22.2<br><sub>21,12,19,13,24</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>3,4,3,5,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 10.1<br><sub>9,11,6,10,13</sub> | 8.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>5,1,2,1,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.2 | 4.4 | 35.4 |
| Alex Sarr | 99% | 32.5<br><sub>28,27,31,32,31</sub> | 16.3<br><sub>11,12,9,24,6</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 7.5<br><sub>9,5,4,10,4</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>2,1,2,0,1</sub> |  | 1.9<br><sub>2,2,3,4,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 2.3 | 1.8 | 26.2 |
| Bilal Coulibaly | 99% | 27.4<br><sub>17,26,25,19,20</sub> | 9.3<br><sub>2,8,15,0,2</sub> | 9.5 · –<br><sub>o 45% · u 55%</sub> | 4.0<br><sub>2,2,6,1,1</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>1,0,2,4,2</sub> |  | 1.0<br><sub>0,1,3,0,0</sub> |  | 1.2 | 0.8 | 1.5 | 15.0 |
| Tre Johnson | 99% | 27.0<br><sub>-,13,24,23,18</sub> | 12.5<br><sub>-,3,15,13,7</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>-,2,3,2,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>-,0,3,2,1</sub> |  | 1.9<br><sub>-,1,3,3,1</sub> |  | 0.6 | 0.1 | 1.6 | 16.7 |
| Bub Carrington | 88% | 25.2<br><sub>15,4,6,23,26</sub> | 9.5<br><sub>8,0,0,9,14</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>2,1,1,2,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 3.0<br><sub>0,0,0,5,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.6<br><sub>2,0,0,3,4</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.6 | 0.2 | 1.8 | 15.5 |
| Khris Middleton | 63% | 20.2<br><sub>13,6,9,-,-</sub> | 7.3<br><sub>2,0,0,-,-</sub> |  | 3.0<br><sub>3,1,1,-,-</sub> |  | 1.8<br><sub>0,0,0,-,-</sub> |  | 0.8<br><sub>0,0,0,-,-</sub> |  | 0.7 | 0.2 | 1.5 | 12.2 |
| John Ukomadu | 52% | 19.6<br><sub>-,-,-,17,14</sub> | 7.8<br><sub>-,-,-,7,8</sub> |  | 6.1<br><sub>-,-,-,6,9</sub> |  | 1.2<br><sub>-,-,-,1,1</sub> |  | 0.8<br><sub>-,-,-,0,2</sub> |  | 1.1 | 0.6 | 1.4 | 15.1 |
| Deandre Ayton | 52% | 18.6<br><sub>-,-,17,15,-</sub> | 6.2<br><sub>-,-,4,8,-</sub> |  | 6.1<br><sub>-,-,5,5,-</sub> |  | 0.9<br><sub>-,-,1,2,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.4 | 0.7 | 0.8 | 13.2 |
| Anthony Gill | 16% | 14.8<br><sub>-,-,-,-,-</sub> | 5.3<br><sub>-,-,-,-,-</sub> |  | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.3 | 0.8 | 8.8 |
| Tre Mann | 52% | 14.2<br><sub>3,-,-,-,9</sub> | 4.8<br><sub>3,-,-,-,3</sub> |  | 1.7<br><sub>0,-,-,-,1</sub> |  | 1.5<br><sub>0,-,-,-,1</sub> |  | 0.6<br><sub>1,-,-,-,1</sub> |  | 0.6 | 0.1 | 0.8 | 8.1 |

</details>

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett | 99% | 35.2<br><sub>36,33,29,38,36</sub> | 25.4<br><sub>16,9,19,28,27</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 6.4<br><sub>9,5,3,9,4</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 5.5<br><sub>4,3,3,5,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>0,1,2,1,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.3 | 3.3 | 37.4 |
| Ja'Kobe Walter | 99% | 31.8<br><sub>32,31,21,37,21</sub> | 13.2<br><sub>17,5,5,5,9</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>3,5,0,1,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>2,2,0,3,0</sub> |  | 2.0<br><sub>3,1,1,1,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.4 | 0.2 | 1.1 | 19.6 |
| Collin Murray-Boyles | 91% | 29.9<br><sub>31,35,25,27,30</sub> | 15.9<br><sub>20,22,14,12,14</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 7.6<br><sub>8,11,6,9,13</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>6,4,4,2,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 0.6<br><sub>0,1,1,1,0</sub> | 0.5<br><sub>o 43% · u 57%</sub> | 2.3 | 1.5 | 2.1 | 26.9 |
| Jakob Poeltl | 99% | 27.5<br><sub>-,-,-,24,29</sub> | 14.4<br><sub>-,-,-,5,20</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 9.0<br><sub>-,-,-,9,9</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>-,-,-,0,4</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 1.1 | 1.1 | 1.6 | 25.9 |
| Jamal Shead | 99% | 27.3<br><sub>27,33,23,17,25</sub> | 10.2<br><sub>11,8,14,0,2</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>0,5,2,2,3</sub> |  | 7.1<br><sub>5,4,4,4,5</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 0.9<br><sub>1,0,1,0,0</sub> |  | 1.2 | 0.2 | 2.0 | 19.8 |
| Allen Graves | 99% | 26.4<br><sub>30,24,29,29,18</sub> | 7.9<br><sub>4,2,3,9,2</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>6,4,8,7,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.1<br><sub>1,0,1,0,0</sub> |  | 0.8<br><sub>0,0,0,1,0</sub> |  | 1.0 | 0.4 | 0.8 | 14.7 |
| Jamison Battle | 67% | 25.1<br><sub>22,24,-,-,22</sub> | 12.1<br><sub>10,11,-,-,5</sub> | 8.5 · –<br><sub>o 55% · u 45%</sub> | 4.4<br><sub>6,3,-,-,5</sub> |  | 1.0<br><sub>1,0,-,-,0</sub> |  | 2.2<br><sub>2,3,-,-,1</sub> |  | 0.6 | 0.1 | 0.8 | 17.5 |
| Alijah Martin | 97% | 19.3<br><sub>15,16,22,15,17</sub> | 7.2<br><sub>6,3,11,0,6</sub> |  | 3.0<br><sub>5,4,3,1,2</sub> |  | 1.4<br><sub>1,0,1,1,1</sub> |  | 0.8<br><sub>1,1,2,0,2</sub> |  | 0.8 | 0.1 | 1.1 | 11.7 |
| Tyreke Key | 47% | 14.6<br><sub>-,-,18,-,-</sub> | 4.1<br><sub>-,-,3,-,-</sub> |  | 1.9<br><sub>-,-,2,-,-</sub> |  | 1.1<br><sub>-,-,1,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.9 | 0.2 | 0.9 | 7.1 |
| Malachi Smith | 91% | 13.0<br><sub>6,4,15,11,3</sub> | 4.2<br><sub>0,0,3,4,0</sub> |  | 1.7<br><sub>0,0,2,0,0</sub> |  | 1.7<br><sub>0,0,4,1,0</sub> |  | 0.4<br><sub>0,0,1,0,0</sub> |  | 0.6 | 0.1 | 0.5 | 7.6 |
| Kyle Anderson | 58% | 11.5<br><sub>-,-,12,-,3</sub> | 3.3<br><sub>-,-,0,-,0</sub> |  | 2.1<br><sub>-,-,1,-,0</sub> |  | 2.1<br><sub>-,-,2,-,0</sub> |  | 0.0<br><sub>-,-,0,-,0</sub> |  | 0.6 | 0.4 | 0.6 | 7.5 |
| Jaden Bradley | 58% | 9.6<br><sub>-,-,-,-,3</sub> | 3.1<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 5.9 |

</details>

<details><summary>if Immanuel Quickley plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett (TOR) | 99% | 33.2<br><sub>36,33,29,38,36</sub> | 23.0<br><sub>16,9,19,28,27</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 5.9<br><sub>9,5,3,9,4</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 4.7<br><sub>4,3,3,5,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>0,1,2,1,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.3 | 2.6 | 33.5 |
| Immanuel Quickley (TOR) | 100% | 31.4<br><sub>29,35,21,35,30</sub> | 20.1<br><sub>18,40,12,17,23</sub> | 19.5 · – | 3.9<br><sub>1,3,4,5,4</sub> | 3.5 | 7.6<br><sub>7,6,4,6,10</sub> | 7.5 | 2.5<br><sub>4,4,2,0,3</sub> | 2.5 | 1.2 | 0.1 | 1.9 | 31.6 |
| Ja'Kobe Walter (TOR) | 99% | 28.9<br><sub>32,31,21,37,21</sub> | 11.0<br><sub>17,5,5,5,9</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>3,5,0,1,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>2,2,0,3,0</sub> |  | 1.8<br><sub>3,1,1,1,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.2 | 0.9 | 16.7 |
| Collin Murray-Boyles (TOR) | 91% | 27.6<br><sub>31,35,25,27,30</sub> | 14.2<br><sub>20,22,14,12,14</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 7.0<br><sub>8,11,6,9,13</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 2.9<br><sub>6,4,4,2,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 0.5<br><sub>0,1,1,1,0</sub> | 0.5<br><sub>o 43% · u 57%</sub> | 2.1 | 1.4 | 1.8 | 24.1 |
| Jakob Poeltl (TOR) | 99% | 25.9<br><sub>-,-,-,24,29</sub> | 13.3<br><sub>-,-,-,5,20</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 8.6<br><sub>-,-,-,9,9</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>-,-,-,0,4</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 1.0 | 1.1 | 1.4 | 24.1 |
| Jamal Shead (TOR) | 99% | 23.2<br><sub>27,33,23,17,25</sub> | 7.8<br><sub>11,8,14,0,2</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>0,5,2,2,3</sub> |  | 5.9<br><sub>5,4,4,4,5</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 0.7<br><sub>1,0,1,0,0</sub> |  | 1.0 | 0.2 | 1.5 | 15.8 |
| Jamison Battle (TOR) | 67% | 22.7<br><sub>22,24,-,-,22</sub> | 10.6<br><sub>10,11,-,-,5</sub> | 8.5 · –<br><sub>o 55% · u 45%</sub> | 4.0<br><sub>6,3,-,-,5</sub> |  | 0.9<br><sub>1,0,-,-,0</sub> |  | 1.9<br><sub>2,3,-,-,1</sub> |  | 0.6 | 0.1 | 0.7 | 15.5 |
| Allen Graves (TOR) | 99% | 22.1<br><sub>30,24,29,29,18</sub> | 6.7<br><sub>4,2,3,9,2</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>6,4,8,7,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 0.9<br><sub>1,0,1,0,0</sub> |  | 0.7<br><sub>0,0,0,1,0</sub> |  | 0.9 | 0.3 | 0.7 | 12.4 |
| Alijah Martin (TOR) | 97% | 15.7<br><sub>15,16,22,15,17</sub> | 5.7<br><sub>6,3,11,0,6</sub> |  | 2.5<br><sub>5,4,3,1,2</sub> |  | 1.0<br><sub>1,0,1,1,1</sub> |  | 0.6<br><sub>1,1,2,0,2</sub> |  | 0.6 | 0.1 | 0.9 | 9.3 |
| Tyreke Key (TOR) | 47% | 11.4<br><sub>-,-,18,-,-</sub> | 3.2<br><sub>-,-,3,-,-</sub> |  | 1.5<br><sub>-,-,2,-,-</sub> |  | 0.8<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.8 | 0.2 | 0.7 | 5.5 |
| Malachi Smith (TOR) | 91% | 9.7<br><sub>6,4,15,11,3</sub> | 3.3<br><sub>0,0,3,4,0</sub> |  | 1.3<br><sub>0,0,2,0,0</sub> |  | 1.2<br><sub>0,0,4,1,0</sub> |  | 0.2<br><sub>0,0,1,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 5.8 |
| Kyle Anderson (TOR) | 58% | 7.8<br><sub>-,-,12,-,3</sub> | 2.4<br><sub>-,-,0,-,0</sub> |  | 1.5<br><sub>-,-,1,-,0</sub> |  | 1.5<br><sub>-,-,2,-,0</sub> |  | 0.0<br><sub>-,-,0,-,0</sub> |  | 0.4 | 0.2 | 0.4 | 5.4 |
| Jaden Bradley (TOR) | 58% | 6.5<br><sub>-,-,-,-,3</sub> | 2.3<br><sub>-,-,-,-,0</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 4.2 |
| AJ Dybantsa (WAS) | 99% | 38.2<br><sub>37,35,33,34,32</sub> | 21.8<br><sub>10,23,18,25,12</sub> | 19.5 · –<br><sub>o 53% · u 47%</sub> | 7.0<br><sub>9,6,5,3,4</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>6,5,4,5,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>0,1,1,0,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.7 | 3.5 | 32.9 |
| Trae Young (WAS) | 99% | 36.6<br><sub>37,34,33,34,34</sub> | 22.2<br><sub>21,12,19,13,24</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>3,4,3,5,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 10.2<br><sub>9,11,6,10,13</sub> | 8.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>5,1,2,1,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.2 | 4.4 | 35.4 |
| Alex Sarr (WAS) | 99% | 32.4<br><sub>28,27,31,32,31</sub> | 16.2<br><sub>11,12,9,24,6</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 7.5<br><sub>9,5,4,10,4</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>2,1,2,0,1</sub> |  | 1.9<br><sub>2,2,3,4,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 2.2 | 1.8 | 26.1 |
| Bilal Coulibaly (WAS) | 99% | 27.4<br><sub>17,26,25,19,20</sub> | 9.3<br><sub>2,8,15,0,2</sub> | 9.5 · –<br><sub>o 45% · u 55%</sub> | 4.0<br><sub>2,2,6,1,1</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>1,0,2,4,2</sub> |  | 1.0<br><sub>0,1,3,0,0</sub> |  | 1.2 | 0.8 | 1.5 | 15.0 |
| Tre Johnson (WAS) | 99% | 27.0<br><sub>-,13,24,23,18</sub> | 12.5<br><sub>-,3,15,13,7</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>-,2,3,2,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>-,0,3,2,1</sub> |  | 1.9<br><sub>-,1,3,3,1</sub> |  | 0.6 | 0.1 | 1.6 | 16.7 |
| Bub Carrington (WAS) | 88% | 25.1<br><sub>15,4,6,23,26</sub> | 9.5<br><sub>8,0,0,9,14</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>2,1,1,2,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 3.0<br><sub>0,0,0,5,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.6<br><sub>2,0,0,3,4</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.6 | 0.2 | 1.8 | 15.4 |
| Khris Middleton (WAS) | 63% | 20.2<br><sub>13,6,9,-,-</sub> | 7.3<br><sub>2,0,0,-,-</sub> |  | 3.0<br><sub>3,1,1,-,-</sub> |  | 1.8<br><sub>0,0,0,-,-</sub> |  | 0.8<br><sub>0,0,0,-,-</sub> |  | 0.7 | 0.2 | 1.5 | 12.0 |
| John Ukomadu (WAS) | 52% | 19.6<br><sub>-,-,-,17,14</sub> | 7.9<br><sub>-,-,-,7,8</sub> |  | 6.1<br><sub>-,-,-,6,9</sub> |  | 1.2<br><sub>-,-,-,1,1</sub> |  | 0.8<br><sub>-,-,-,0,2</sub> |  | 1.1 | 0.6 | 1.4 | 15.2 |
| Deandre Ayton (WAS) | 52% | 18.7<br><sub>-,-,17,15,-</sub> | 6.2<br><sub>-,-,4,8,-</sub> |  | 6.1<br><sub>-,-,5,5,-</sub> |  | 0.9<br><sub>-,-,1,2,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.7 | 0.8 | 13.1 |
| Anthony Gill (WAS) | 16% | 14.8<br><sub>-,-,-,-,-</sub> | 5.3<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.3 | 0.8 | 8.7 |
| Tre Mann (WAS) | 52% | 14.2<br><sub>3,-,-,-,9</sub> | 4.9<br><sub>3,-,-,-,3</sub> |  | 1.7<br><sub>0,-,-,-,1</sub> |  | 1.6<br><sub>0,-,-,-,1</sub> |  | 0.6<br><sub>1,-,-,-,1</sub> |  | 0.6 | 0.1 | 0.8 | 8.1 |

</details>


### BOS @ CHI
Out: Tobe Awaka (CHI), Jaylin Sellers (CHI), Jalen Smith (CHI), Dailyn Swain (CHI), Devin Carter (BOS)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Neemias Queta PTS under 11.5 | BOS @ CHI | draftkings | 2.01 | 2.00 | 1.66 | 60.1% | 46.5% | 50.0% | +0.5% | +20.8% | 0.1% |
| Nic Claxton RA under 8.5 | BOS @ CHI | draftkings | 2.02 | 2.02 | 1.70 | 58.9% | 46.3% | 49.5% | +0.0% | +19.0% | 0.0% |

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 33.4<br><sub>30,36,41,30,34</sub> | 27.1<br><sub>35,35,26,30,22</sub> | 26.5 · –<br><sub>o 49% · u 51%</sub> | 7.6<br><sub>6,9,6,4,4</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 6.4<br><sub>11,4,4,9,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>7,4,2,5,2</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.5 | 3.0 | 41.0 |
| Paul George | 91% | 29.5<br><sub>22,32,43,25,35</sub> | 17.3<br><sub>23,30,21,6,20</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>1,4,3,3,8</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>1,2,1,2,6</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.6<br><sub>5,6,3,2,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.7 | 0.4 | 1.9 | 25.2 |
| Derrick White | 98% | 29.5<br><sub>27,36,38,23,33</sub> | 13.7<br><sub>11,16,15,20,12</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>6,5,9,6,3</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 4.7<br><sub>5,7,6,2,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>3,3,1,2,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.8 | 1.2 | 22.1 |
| Payton Pritchard | 91% | 28.2<br><sub>31,31,30,27,34</sub> | 14.2<br><sub>16,12,11,19,28</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>2,2,4,2,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>6,4,2,6,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>2,2,1,3,7</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.8 | 0.1 | 1.2 | 21.3 |
| Neemias Queta | 99% | 22.7<br><sub>12,-,27,28,23</sub> | 10.9<br><sub>2,-,17,15,16</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 8.0<br><sub>5,-,16,9,7</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>3,-,2,3,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.3<br><sub>0,-,3,1,0</sub> | 0.5<br><sub>o 29% · u 71%</sub> | 0.6 | 1.1 | 1.3 | 20.8 |
| Baylor Scheierman | 91% | 19.0<br><sub>-,18,28,16,16</sub> | 7.2<br><sub>-,2,6,13,7</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>-,9,4,4,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>-,1,1,1,4</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>-,0,2,3,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.1 | 0.7 | 13.0 |
| Mitchell Robinson | 99% | 19.0<br><sub>18,26,24,14,20</sub> | 5.4<br><sub>4,12,4,0,10</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 7.3<br><sub>7,11,11,6,6</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 0.8<br><sub>0,4,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.0 | 0.7 | 13.4 |
| Sam Hauser | 99% | 18.0<br><sub>24,13,16,15,17</sub> | 6.5<br><sub>14,3,0,3,6</sub> |  | 2.6<br><sub>3,0,2,1,2</sub> |  | 1.1<br><sub>1,4,2,0,1</sub> |  | 1.2<br><sub>3,1,0,1,2</sub> |  | 0.5 | 0.2 | 0.3 | 10.1 |
| Jordan Walsh | 96% | 15.2<br><sub>17,19,15,19,18</sub> | 5.5<br><sub>8,2,7,10,8</sub> |  | 3.1<br><sub>1,4,6,7,3</sub> |  | 0.7<br><sub>1,1,2,1,1</sub> |  | 0.6<br><sub>2,0,1,2,2</sub> |  | 0.6 | 0.3 | 0.3 | 9.3 |
| Luka Garza | 71% | 10.0<br><sub>18,20,-,7,5</sub> | 4.9<br><sub>10,6,-,10,3</sub> |  | 2.3<br><sub>5,3,-,5,1</sub> |  | 0.9<br><sub>5,0,-,1,1</sub> |  | 0.5<br><sub>2,2,-,1,1</sub> |  | 0.2 | 0.3 | 0.4 | 8.1 |
| Hugo Gonzalez | 96% | 9.3<br><sub>29,9,4,12,5</sub> | 2.9<br><sub>15,0,0,3,2</sub> |  | 1.9<br><sub>3,5,0,0,1</sub> |  | 0.5<br><sub>2,0,0,0,0</sub> |  | 0.2<br><sub>2,0,0,1,0</sub> |  | 0.4 | 0.2 | 0.4 | 5.3 |
| Mike Conley | 48% | 8.6<br><sub>-,-,-,7,-</sub> | 3.0<br><sub>-,-,-,0,-</sub> |  | 1.0<br><sub>-,-,-,1,-</sub> |  | 1.9<br><sub>-,-,-,2,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.1 | 0.4 | 5.9 |
| Ron Harper Jr. | 52% | 7.1<br><sub>12,-,-,7,-</sub> | 2.7<br><sub>6,-,-,0,-</sub> |  | 0.9<br><sub>1,-,-,1,-</sub> |  | 0.4<br><sub>0,-,-,1,-</sub> |  | 0.3<br><sub>2,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.1 |
| Chris Cenac Jr. | 38% | 6.1<br><sub>-,-,-,5,-</sub> | 2.6<br><sub>-,-,-,2,-</sub> |  | 1.8<br><sub>-,-,-,2,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.8 |
| Dillon Mitchell | 52% | 6.0<br><sub>-,-,-,7,-</sub> | 5.0<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,3,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 6.8 |
| Amari Williams | 35% | 5.3<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 3.5 |

</details>

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Norman Powell | 99% | 29.0<br><sub>26,36,23,31,27</sub> | 18.5<br><sub>16,40,12,21,17</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>4,2,0,1,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>0,3,4,0,0</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.0<br><sub>2,3,2,1,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.8 | 0.2 | 1.9 | 23.0 |
| Josh Giddey | 99% | 28.9<br><sub>24,35,23,32,30</sub> | 11.6<br><sub>2,14,5,11,15</sub> | 9.5 · –<br><sub>o 55% · u 45%</sub> | 6.9<br><sub>4,10,7,8,11</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 7.9<br><sub>6,14,7,9,12</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>0,2,1,0,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.4 | 2.5 | 26.4 |
| Matas Buzelis | 99% | 27.8<br><sub>25,31,22,27,32</sub> | 14.1<br><sub>19,14,12,15,14</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>3,8,4,7,10</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>0,4,2,6,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.9<br><sub>3,2,2,1,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.5 | 0.8 | 1.8 | 21.3 |
| Isaac Okoro | 99% | 23.7<br><sub>24,25,21,27,22</sub> | 7.7<br><sub>2,3,12,3,6</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>4,3,1,1,0</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>0,1,1,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0<br><sub>0,1,2,1,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.6 | 0.3 | 0.8 | 11.7 |
| Nic Claxton | 92% | 23.6<br><sub>22,32,20,35,27</sub> | 9.0<br><sub>6,17,9,18,12</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 6.1<br><sub>4,9,9,15,10</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>1,3,3,1,5</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.8 | 1.0 | 17.0 |
| Caleb Wilson | 98% | 21.7<br><sub>-,-,-,22,19</sub> | 11.0<br><sub>-,-,-,8,8</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>-,-,-,4,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>-,-,-,2,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>-,-,-,0,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.8 | 0.6 | 1.6 | 16.4 |
| Tre Jones | 99% | 21.0<br><sub>21,20,22,24,21</sub> | 11.8<br><sub>23,12,15,15,13</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>1,5,2,5,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>5,4,6,4,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 0.5<br><sub>1,1,0,0,1</sub> |  | 0.8 | 0.1 | 1.3 | 18.5 |
| Buddy Hield | 98% | 18.8<br><sub>18,13,20,17,23</sub> | 8.5<br><sub>3,0,25,8,12</sub> |  | 2.6<br><sub>4,2,4,1,1</sub> |  | 1.8<br><sub>3,2,3,1,3</sub> |  | 1.5<br><sub>1,0,7,2,3</sub> |  | 0.6 | 0.2 | 0.9 | 12.9 |
| Patrick Williams | 98% | 14.2<br><sub>27,18,-,-,6</sub> | 5.2<br><sub>8,9,-,-,6</sub> |  | 2.2<br><sub>6,4,-,-,1</sub> |  | 1.0<br><sub>5,0,-,-,1</sub> |  | 0.7<br><sub>2,3,-,-,2</sub> |  | 0.4 | 0.3 | 0.6 | 8.4 |
| Noa Essengue | 99% | 13.5<br><sub>-,14,-,12,16</sub> | 5.7<br><sub>-,9,-,7,2</sub> |  | 2.8<br><sub>-,5,-,2,1</sub> |  | 0.7<br><sub>-,0,-,0,0</sub> |  | 0.6<br><sub>-,1,-,0,0</sub> |  | 0.5 | 0.2 | 0.7 | 9.1 |
| Zach Collins | 70% | 13.5<br><sub>16,5,21,12,18</sub> | 5.1<br><sub>6,2,11,0,6</sub> |  | 3.5<br><sub>1,2,3,5,4</sub> |  | 1.4<br><sub>0,0,3,3,2</sub> |  | 0.5<br><sub>2,0,3,0,2</sub> |  | 0.3 | 0.3 | 0.6 | 10.0 |
| Leonard Miller | 52% | 10.0<br><sub>21,9,20,-,-</sub> | 4.8<br><sub>15,2,14,-,-</sub> |  | 2.6<br><sub>4,2,7,-,-</sub> |  | 0.6<br><sub>2,1,0,-,-</sub> |  | 0.4<br><sub>1,0,1,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 8.1 |
| Jordan Hawkins | 72% | 9.0<br><sub>10,-,7,-,-</sub> | 4.0<br><sub>4,-,7,-,-</sub> |  | 1.1<br><sub>0,-,2,-,-</sub> |  | 0.7<br><sub>1,-,2,-,-</sub> |  | 0.4<br><sub>0,-,1,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.7 |

</details>


### PHI @ PHX
Out: Dillon Brooks (PHX), Mark Williams (PHX), Joel Embiid (PHI), Ariel Hukporti (PHI), LeBron James (PHI)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Miles Bridges AST over 2.5 (3+) | PHI @ PHX | draftkings | 2.14 | 2.12 | 1.76 | 56.8% | 44.0% | 47.2% | +1.1% | +21.5% | 0.2% |
| Dean Wade REB under 4.5 | PHI @ PHX | draftkings | 1.98 | 1.97 | 1.62 | 61.7% | 47.2% | 50.9% | +0.8% | +22.1% | 0.2% |
| Kentavious Caldwell-Pope PTS under 5.5 | PHI @ PHX | draftkings | 1.99 | 1.98 | 1.65 | 60.7% | 47.0% | 50.5% | +0.5% | +20.9% | 0.1% |

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 98% | 36.4<br><sub>36,31,37,39,23</sub> | 27.6<br><sub>18,17,29,39,18</sub> | 27.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>1,6,4,5,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 6.2<br><sub>3,2,4,8,9</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>1,0,2,7,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.3 | 0.6 | 2.6 | 37.6 |
| VJ Edgecombe | 99% | 35.1<br><sub>37,29,31,37,30</sub> | 15.8<br><sub>9,7,21,16,16</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>7,1,6,5,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>5,3,4,4,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>0,1,1,4,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.4 | 0.5 | 1.9 | 26.3 |
| Jaylen Brown | 99% | 32.0<br><sub>32,31,26,31,-</sub> | 22.9<br><sub>25,20,12,12,-</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>3,5,3,8,-</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 4.1<br><sub>2,6,3,1,-</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>1,2,0,0,-</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.4 | 3.0 | 32.8 |
| Dominick Barlow | 93% | 25.3<br><sub>14,13,23,26,29</sub> | 8.8<br><sub>4,4,10,6,22</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>2,1,4,4,3</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.1<br><sub>0,0,0,1,2</sub> |  | 0.3<br><sub>0,0,0,0,2</sub> |  | 0.9 | 0.9 | 1.1 | 14.9 |
| Dean Wade | 93% | 24.3<br><sub>21,23,22,21,15</sub> | 4.4<br><sub>6,6,5,5,6</sub> | 4.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>1,5,4,3,2</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>1,2,3,0,0</sub> |  | 0.6<br><sub>2,2,1,1,2</sub> | 1.5<br><sub>o 29% · u 71%</sub> | 0.9 | 0.3 | 0.5 | 10.0 |
| Anfernee Simons | 99% | 22.7<br><sub>14,26,18,20,26</sub> | 10.0<br><sub>5,12,9,17,5</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>0,2,1,4,2</sub> |  | 1.7<br><sub>0,2,4,1,3</sub> |  | 1.8<br><sub>1,2,3,5,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.5 | 0.1 | 0.8 | 13.8 |
| Kentavious Caldwell-Pope | 99% | 21.3<br><sub>22,20,17,21,9</sub> | 5.1<br><sub>3,5,6,6,0</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>3,4,3,1,0</sub> |  | 1.4<br><sub>1,1,0,1,0</sub> |  | 0.7<br><sub>1,1,2,1,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.8 | 0.2 | 0.7 | 8.7 |
| Adem Bona | 99% | 18.2<br><sub>25,19,17,14,18</sub> | 4.7<br><sub>4,8,4,2,5</sub> |  | 5.2<br><sub>3,5,2,5,13</sub> |  | 0.7<br><sub>0,0,1,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.0 | 10.6 |
| Jabari Walker | 84% | 14.8<br><sub>6,20,5,-,12</sub> | 5.2<br><sub>1,9,0,-,6</sub> |  | 3.8<br><sub>1,1,3,-,3</sub> |  | 0.7<br><sub>0,0,1,-,0</sub> |  | 0.4<br><sub>0,2,0,-,2</sub> |  | 0.4 | 0.1 | 0.6 | 9.7 |
| Justin Edwards | 63% | 13.3<br><sub>-,7,4,-,11</sub> | 5.2<br><sub>-,5,0,-,9</sub> |  | 1.7<br><sub>-,2,1,-,1</sub> |  | 0.8<br><sub>-,1,0,-,0</sub> |  | 0.6<br><sub>-,1,0,-,1</sub> |  | 0.5 | 0.1 | 0.6 | 7.7 |
| Labaron Philon Jr. | 64% | 10.3<br><sub>-,7,4,-,15</sub> | 4.2<br><sub>-,0,0,-,7</sub> |  | 1.2<br><sub>-,0,0,-,1</sub> |  | 1.4<br><sub>-,2,1,-,3</sub> |  | 0.3<br><sub>-,0,0,-,1</sub> |  | 0.3 | 0.2 | 0.7 | 6.8 |
| Tacko Fall | 63% | 8.5<br><sub>-,8,4,-,-</sub> | 2.8<br><sub>-,2,6,-,-</sub> |  | 2.4<br><sub>-,0,3,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.7 | 0.6 | 5.5 |
| Rayan Rupert | 58% | 8.3<br><sub>-,5,-,-,-</sub> | 2.9<br><sub>-,2,-,-,-</sub> |  | 1.7<br><sub>-,1,-,-,-</sub> |  | 0.6<br><sub>-,1,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 5.2 |
| Caleb Love | 63% | 7.1<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 4.2 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 36.3<br><sub>39,37,28,38,39</sub> | 31.0<br><sub>35,40,26,31,32</sub> | 29.5 · –<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>9,4,2,5,1</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 5.6<br><sub>5,7,1,4,4</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 2.6<br><sub>1,3,2,4,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.3 | 3.1 | 40.4 |
| Miles Bridges | 99% | 33.0<br><sub>38,38,27,38,35</sub> | 16.8<br><sub>19,23,8,16,21</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 6.6<br><sub>6,4,4,5,8</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>1,1,0,4,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>2,3,0,2,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.7 | 0.5 | 1.4 | 26.4 |
| Dejounte Murray | 99% | 27.1<br><sub>32,31,17,22,30</sub> | 14.1<br><sub>15,18,3,9,23</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>3,5,2,0,2</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 4.4<br><sub>5,5,3,1,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>1,0,1,1,3</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.2 | 2.7 | 22.9 |
| Collin Gillespie | 99% | 24.7<br><sub>-,-,-,27,17</sub> | 10.9<br><sub>-,-,-,14,11</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>-,-,-,3,0</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.7<br><sub>-,-,-,5,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>-,-,-,4,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.1 | 1.3 | 18.1 |
| Ryan Dunn | 99% | 22.6<br><sub>20,18,21,23,29</sub> | 6.5<br><sub>2,4,6,7,14</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>6,1,5,5,7</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>2,0,0,2,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.7<br><sub>0,0,0,1,1</sub> | 0.5<br><sub>o 55% · u 45%</sub> | 0.8 | 0.4 | 0.7 | 12.9 |
| Oso Ighodaro | 99% | 22.4<br><sub>25,23,27,29,18</sub> | 5.5<br><sub>6,4,4,4,4</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>7,9,4,1,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>2,3,3,2,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.7 | 1.1 | 12.8 |
| Khaman Maluach | 99% | 22.1<br><sub>22,23,17,18,29</sub> | 7.5<br><sub>4,2,4,10,2</sub> | 8.5 · –<br><sub>o 45% · u 55%</sub> | 7.4<br><sub>6,7,4,6,9</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 0.8<br><sub>1,1,0,0,2</sub> | 1.5<br><sub>o 30% · u 70%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.2 | 1.2 | 15.8 |
| Jordan Goodwin | 99% | 22.1<br><sub>20,24,24,26,23</sub> | 8.4<br><sub>12,9,6,16,1</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>2,6,3,3,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>2,2,2,2,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4<br><sub>4,2,2,3,0</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.2 | 0.8 | 15.3 |
| Luke Kennard | 99% | 15.8<br><sub>14,18,13,15,15</sub> | 5.8<br><sub>2,12,0,2,2</sub> |  | 1.8<br><sub>2,2,1,2,1</sub> |  | 1.3<br><sub>0,2,1,0,2</sub> |  | 0.8<br><sub>0,2,0,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 9.0 |
| Jamaree Bouyea | 72% | 9.1<br><sub>16,15,31,-,2</sub> | 3.7<br><sub>5,6,11,-,0</sub> |  | 1.2<br><sub>0,1,4,-,0</sub> |  | 1.4<br><sub>0,4,2,-,0</sub> |  | 0.2<br><sub>1,0,1,-,0</sub> |  | 0.3 | 0.2 | 0.5 | 6.3 |
| Rasheer Fleming | 91% | 8.6<br><sub>14,13,22,4,5</sub> | 3.0<br><sub>5,1,7,0,0</sub> |  | 1.7<br><sub>4,5,5,1,1</sub> |  | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.3<br><sub>1,0,1,0,0</sub> |  | 0.2 | 0.2 | 0.4 | 5.0 |
| Pat Spencer | 52% | 6.4<br><sub>-,-,9,-,-</sub> | 2.6<br><sub>-,-,7,-,-</sub> |  | 1.0<br><sub>-,-,1,-,-</sub> |  | 1.1<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.7 |
| Drew Timme | 80% | 6.1<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 4.0 |
| Duop Reath | 48% | 5.6<br><sub>-,-,4,-,-</sub> | 2.3<br><sub>-,-,0,-,-</sub> |  | 1.2<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.8 |

</details>


### NYK @ UTA
Out: Josh Green (UTA), Jusuf Nurkic (UTA), Darryn Peterson (UTA), Mohamed Diawara (NYK), Miles McBride (NYK)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.5–110.1 | NYK 70% | 1.43 / 3.31 | UTA +7.5 | 227.5 | UTA +5.5 covers 44%; o224.5 56% |
| Expected (weighted by chance each plays) | 117.1–110.4 | NYK 68% | 1.47 / 3.14 | UTA +7.5 | 227.5 | UTA +5.5 covers 46%; o224.5 55% |
| if Jaxson Hayes plays | 116.9–110.7 | NYK 67% | 1.49 / 3.02 | UTA +6.5 | 227.5 | UTA +5.5 covers 48%; o224.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Nickel (NYK) | Day-To-Day | 70% | 5.6 | 2.5 | 0.2 | 0.4 | 0.2 | 0.2 | 0.1 | 0.3 | 3.1 | small |
| Jaxson Hayes (UTA) | Questionable | 55% | 23.6 | 8.9 | 6.2 | 1.6 | 0.0 | 0.6 | 1.0 | 1.0 | 16.6 | full tables below |

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 99% | 33.9<br><sub>37,-,38,38,36</sub> | 27.3<br><sub>28,-,29,32,27</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>1,-,2,7,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 6.2<br><sub>4,-,7,5,7</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>2,-,2,1,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.2 | 2.2 | 36.5 |
| Mikal Bridges | 99% | 31.9<br><sub>35,36,40,38,36</sub> | 15.2<br><sub>18,14,27,0,27</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>5,6,1,6,0</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>4,5,4,5,2</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 2.1<br><sub>4,2,7,0,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.6 | 1.1 | 22.2 |
| Karl-Anthony Towns | 99% | 30.9<br><sub>33,36,38,35,35</sub> | 19.5<br><sub>23,22,22,15,24</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 12.1<br><sub>15,19,15,11,13</sub> | 12.5<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>4,6,3,2,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>2,2,0,1,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.7 | 2.4 | 35.6 |
| Josh Hart | 99% | 30.6<br><sub>32,35,41,33,35</sub> | 9.9<br><sub>5,9,11,17,3</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 6.9<br><sub>7,8,7,10,11</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 4.8<br><sub>8,4,9,3,6</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>1,2,1,3,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.3 | 1.4 | 21.7 |
| OG Anunoby | 99% | 29.9<br><sub>33,34,31,36,26</sub> | 15.0<br><sub>10,15,12,8,14</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>2,5,4,6,2</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>2,3,3,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 2.0<br><sub>1,3,2,0,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.4 | 0.8 | 1.3 | 21.8 |
| Landry Shamet | 84% | 25.6<br><sub>-,-,-,-,23</sub> | 10.1<br><sub>-,-,-,-,6</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.6<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.2 | 0.7 | 13.9 |
| Jose Alvarado | 91% | 15.8<br><sub>17,29,16,24,16</sub> | 6.3<br><sub>8,10,6,9,7</sub> |  | 1.8<br><sub>1,3,1,3,2</sub> |  | 2.2<br><sub>1,5,0,1,4</sub> |  | 0.9<br><sub>2,2,2,1,1</sub> |  | 0.7 | 0.1 | 0.8 | 10.3 |
| Jordan Clarkson | 86% | 13.4<br><sub>-,-,-,15,14</sub> | 6.5<br><sub>-,-,-,4,3</sub> |  | 1.9<br><sub>-,-,-,2,2</sub> |  | 1.0<br><sub>-,-,-,0,2</sub> |  | 0.5<br><sub>-,-,-,0,1</sub> |  | 0.4 | 0.1 | 0.7 | 9.3 |
| James Wiseman | 91% | 11.7<br><sub>15,12,8,10,13</sub> | 3.9<br><sub>4,2,5,2,2</sub> |  | 3.8<br><sub>8,2,2,2,5</sub> |  | 0.5<br><sub>1,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.5 | 0.7 | 8.2 |
| Pacome Dadiet | 80% | 9.1<br><sub>4,14,17,10,6</sub> | 3.7<br><sub>0,12,2,4,2</sub> |  | 1.2<br><sub>0,0,1,1,1</sub> |  | 0.6<br><sub>0,1,1,0,0</sub> |  | 0.4<br><sub>0,3,0,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 5.5 |
| Tyler Kolek | 91% | 8.9<br><sub>17,20,10,2,1</sub> | 3.5<br><sub>6,13,0,0,0</sub> |  | 1.2<br><sub>2,1,2,1,0</sub> |  | 2.2<br><sub>4,2,2,1,0</sub> |  | 0.3<br><sub>2,3,0,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 6.8 |
| Andre Drummond | 48% | 8.2<br><sub>-,-,2,-,-</sub> | 2.4<br><sub>-,-,0,-,-</sub> |  | 3.5<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 6.4 |
| Dalton Knecht | 58% | 7.4<br><sub>17,17,-,-,1</sub> | 3.1<br><sub>3,3,-,-,0</sub> |  | 1.2<br><sub>3,3,-,-,0</sub> |  | 0.4<br><sub>0,0,-,-,0</sub> |  | 0.3<br><sub>1,1,-,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.7 |
| Jaden Akins | 38% | 5.7<br><sub>-,6,-,-,-</sub> | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 0.8 |

</details>

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 35.9<br><sub>27,36,37,35,38</sub> | 19.6<br><sub>9,21,17,17,21</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>1,6,6,3,1</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 8.3<br><sub>5,12,17,8,14</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>0,2,1,2,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.2 | 3.3 | 31.5 |
| Lauri Markkanen | 99% | 35.6<br><sub>27,35,40,37,38</sub> | 20.3<br><sub>13,20,30,19,25</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 6.8<br><sub>4,9,5,8,4</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>3,2,1,2,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 3.0<br><sub>3,3,7,3,6</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 0.8 | 0.6 | 1.6 | 29.1 |
| Ace Bailey | 99% | 32.6<br><sub>30,34,31,33,32</sub> | 15.3<br><sub>18,24,22,13,19</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>3,4,3,9,6</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>5,0,1,2,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>3,5,2,1,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.7 | 1.5 | 22.3 |
| Jaren Jackson Jr. | 98% | 25.3<br><sub>17,21,19,22,21</sub> | 14.5<br><sub>17,10,8,15,7</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 5.1<br><sub>2,7,5,4,7</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>0,2,1,1,5</sub> |  | 1.3<br><sub>1,0,0,2,1</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 0.9 | 1.1 | 1.9 | 21.7 |
| Svi Mykhailiuk | 91% | 24.7<br><sub>18,22,22,21,28</sub> | 8.1<br><sub>6,3,6,6,10</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>0,3,1,0,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>0,3,3,0,1</sub> |  | 1.6<br><sub>2,1,2,2,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.5 | 0.2 | 0.8 | 12.6 |
| Brice Sensabaugh | 99% | 21.8<br><sub>21,19,24,21,10</sub> | 11.2<br><sub>20,9,8,7,0</sub> | 7.5 · –<br><sub>o 55% · u 45%</sub> | 3.4<br><sub>1,2,2,1,2</sub> |  | 1.6<br><sub>3,0,0,3,0</sub> |  | 1.8<br><sub>3,1,2,1,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.6 | 0.2 | 1.2 | 16.2 |
| Cam Thomas | 98% | 21.1<br><sub>23,12,13,24,24</sub> | 11.7<br><sub>19,5,16,18,18</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>4,1,4,2,2</sub> |  | 3.5<br><sub>5,0,1,5,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.2<br><sub>3,1,2,2,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.5 | 0.2 | 1.4 | 17.4 |
| Josh Okogie | 99% | 15.7<br><sub>13,14,17,15,10</sub> | 3.9<br><sub>9,0,3,3,5</sub> |  | 2.7<br><sub>4,4,3,5,4</sub> |  | 0.9<br><sub>0,0,1,1,1</sub> |  | 0.4<br><sub>1,0,1,1,1</sub> |  | 0.8 | 0.3 | 0.6 | 7.5 |
| Mo Bamba | 36% | 15.5<br><sub>-,-,-,-,-</sub> | 4.8<br><sub>-,-,-,-,-</sub> |  | 5.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.9 | 0.6 | 10.6 |
| Isaiah Collier | 63% | 14.8<br><sub>21,-,-,6,10</sub> | 5.8<br><sub>8,-,-,4,7</sub> |  | 2.0<br><sub>2,-,-,1,2</sub> |  | 3.7<br><sub>1,-,-,1,4</sub> |  | 0.3<br><sub>2,-,-,0,0</sub> |  | 0.5 | 0.2 | 1.1 | 11.4 |
| Kyle Filipowski | 52% | 13.2<br><sub>-,-,-,-,4</sub> | 6.3<br><sub>-,-,-,-,0</sub> |  | 4.1<br><sub>-,-,-,-,1</sub> |  | 1.3<br><sub>-,-,-,-,0</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.3 | 0.7 | 11.8 |

</details>

<details><summary>if Jaxson Hayes plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson (NYK) | 99% | 33.8<br><sub>37,-,38,38,36</sub> | 27.0<br><sub>28,-,29,32,27</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>1,-,2,7,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 6.2<br><sub>4,-,7,5,7</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>2,-,2,1,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.2 | 2.2 | 36.1 |
| Mikal Bridges (NYK) | 99% | 31.9<br><sub>35,36,40,38,36</sub> | 15.1<br><sub>18,14,27,0,27</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>5,6,1,6,0</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>4,5,4,5,2</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 2.0<br><sub>4,2,7,0,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.6 | 1.1 | 22.0 |
| Karl-Anthony Towns (NYK) | 99% | 30.9<br><sub>33,36,38,35,35</sub> | 19.4<br><sub>23,22,22,15,24</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 12.2<br><sub>15,19,15,11,13</sub> | 12.5<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>4,6,3,2,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>2,2,0,1,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.7 | 2.4 | 35.5 |
| Josh Hart (NYK) | 99% | 30.6<br><sub>32,35,41,33,35</sub> | 9.9<br><sub>5,9,11,17,3</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 6.9<br><sub>7,8,7,10,11</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 4.8<br><sub>8,4,9,3,6</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>1,2,1,3,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.3 | 1.4 | 21.7 |
| OG Anunoby (NYK) | 99% | 29.9<br><sub>33,34,31,36,26</sub> | 14.9<br><sub>10,15,12,8,14</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>2,5,4,6,2</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>2,3,3,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 2.0<br><sub>1,3,2,0,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.4 | 0.8 | 1.3 | 21.8 |
| Landry Shamet (NYK) | 84% | 25.6<br><sub>-,-,-,-,23</sub> | 10.1<br><sub>-,-,-,-,6</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.6<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.1 | 0.7 | 13.9 |
| Jose Alvarado (NYK) | 91% | 15.8<br><sub>17,29,16,24,16</sub> | 6.2<br><sub>8,10,6,9,7</sub> |  | 1.8<br><sub>1,3,1,3,2</sub> |  | 2.2<br><sub>1,5,0,1,4</sub> |  | 0.9<br><sub>2,2,2,1,1</sub> |  | 0.7 | 0.1 | 0.8 | 10.2 |
| Jordan Clarkson (NYK) | 86% | 13.4<br><sub>-,-,-,15,14</sub> | 6.4<br><sub>-,-,-,4,3</sub> |  | 1.8<br><sub>-,-,-,2,2</sub> |  | 1.0<br><sub>-,-,-,0,2</sub> |  | 0.5<br><sub>-,-,-,0,1</sub> |  | 0.4 | 0.1 | 0.7 | 9.2 |
| James Wiseman (NYK) | 91% | 11.7<br><sub>15,12,8,10,13</sub> | 3.9<br><sub>4,2,5,2,2</sub> |  | 3.9<br><sub>8,2,2,2,5</sub> |  | 0.5<br><sub>1,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.5 | 0.7 | 8.2 |
| Pacome Dadiet (NYK) | 80% | 9.1<br><sub>4,14,17,10,6</sub> | 3.7<br><sub>0,12,2,4,2</sub> |  | 1.2<br><sub>0,0,1,1,1</sub> |  | 0.6<br><sub>0,1,1,0,0</sub> |  | 0.3<br><sub>0,3,0,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 5.5 |
| Tyler Kolek (NYK) | 91% | 8.9<br><sub>17,20,10,2,1</sub> | 3.5<br><sub>6,13,0,0,0</sub> |  | 1.2<br><sub>2,1,2,1,0</sub> |  | 2.2<br><sub>4,2,2,1,0</sub> |  | 0.3<br><sub>2,3,0,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 6.8 |
| Andre Drummond (NYK) | 48% | 8.2<br><sub>-,-,2,-,-</sub> | 2.3<br><sub>-,-,0,-,-</sub> |  | 3.5<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 6.3 |
| Dalton Knecht (NYK) | 58% | 7.5<br><sub>17,17,-,-,1</sub> | 3.2<br><sub>3,3,-,-,0</sub> |  | 1.2<br><sub>3,3,-,-,0</sub> |  | 0.4<br><sub>0,0,-,-,0</sub> |  | 0.3<br><sub>1,1,-,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.7 |
| Jaden Akins (NYK) | 38% | 5.7<br><sub>-,6,-,-,-</sub> | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 0.8 |
| Keyonte George (UTA) | 99% | 35.0<br><sub>27,36,37,35,38</sub> | 18.7<br><sub>9,21,17,17,21</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>1,6,6,3,1</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 7.8<br><sub>5,12,17,8,14</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>0,2,1,2,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.2 | 3.3 | 30.1 |
| Lauri Markkanen (UTA) | 99% | 34.6<br><sub>27,35,40,37,38</sub> | 19.6<br><sub>13,20,30,19,25</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 6.7<br><sub>4,9,5,8,4</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>3,2,1,2,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 2.8<br><sub>3,3,7,3,6</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 0.8 | 0.6 | 1.6 | 28.2 |
| Ace Bailey (UTA) | 99% | 31.6<br><sub>30,34,31,33,32</sub> | 14.9<br><sub>18,24,22,13,19</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>3,4,3,9,6</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>5,0,1,2,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>3,5,2,1,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.7 | 1.4 | 21.6 |
| Jaxson Hayes (UTA) | 100% | 23.6<br><sub>18,28,20,26,27</sub> | 8.9<br><sub>1,19,11,12,10</sub> | 8.5 · – | 6.2<br><sub>5,7,6,6,4</sub> | 5.5 | 1.6<br><sub>0,5,1,1,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.0 | 1.0 | 16.6 |
| Jaren Jackson Jr. (UTA) | 98% | 23.2<br><sub>17,21,19,22,21</sub> | 13.4<br><sub>17,10,8,15,7</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>2,7,5,4,7</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>0,2,1,1,5</sub> |  | 1.2<br><sub>1,0,0,2,1</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 0.8 | 1.0 | 1.7 | 19.8 |
| Svi Mykhailiuk (UTA) | 91% | 22.3<br><sub>18,22,22,21,28</sub> | 7.5<br><sub>6,3,6,6,10</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>0,3,1,0,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>0,3,3,0,1</sub> |  | 1.4<br><sub>2,1,2,2,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.4 | 0.1 | 0.8 | 11.3 |
| Cam Thomas (UTA) | 98% | 18.8<br><sub>23,12,13,24,24</sub> | 10.6<br><sub>19,5,16,18,18</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>4,1,4,2,2</sub> |  | 2.9<br><sub>5,0,1,5,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>3,1,2,2,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.4 | 0.1 | 1.2 | 15.6 |
| Brice Sensabaugh (UTA) | 99% | 18.5<br><sub>21,19,24,21,10</sub> | 9.6<br><sub>20,9,8,7,0</sub> | 7.5 · –<br><sub>o 55% · u 45%</sub> | 2.9<br><sub>1,2,2,1,2</sub> |  | 1.3<br><sub>3,0,0,3,0</sub> |  | 1.4<br><sub>3,1,2,1,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.5 | 0.2 | 1.1 | 13.8 |
| Isaiah Collier (UTA) | 63% | 13.6<br><sub>21,-,-,6,10</sub> | 5.4<br><sub>8,-,-,4,7</sub> |  | 1.8<br><sub>2,-,-,1,2</sub> |  | 3.4<br><sub>1,-,-,1,4</sub> |  | 0.3<br><sub>2,-,-,0,0</sub> |  | 0.5 | 0.2 | 1.1 | 10.6 |
| Josh Okogie (UTA) | 99% | 13.0<br><sub>13,14,17,15,10</sub> | 3.4<br><sub>9,0,3,3,5</sub> |  | 2.3<br><sub>4,4,3,5,4</sub> |  | 0.8<br><sub>0,0,1,1,1</sub> |  | 0.3<br><sub>1,0,1,1,1</sub> |  | 0.7 | 0.2 | 0.5 | 6.5 |
| Mo Bamba (UTA) | 36% | 11.5<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 3.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.7 | 0.5 | 7.8 |
| Kyle Filipowski (UTA) | 52% | 9.2<br><sub>-,-,-,-,4</sub> | 4.6<br><sub>-,-,-,-,0</sub> |  | 2.9<br><sub>-,-,-,-,1</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.6 | 8.4 |

</details>


### HOU @ GSW
Out: Jimmy Butler III (GSW), Stephen Curry (GSW), Anthony Davis (GSW), De'Anthony Melton (GSW), Kevin Durant (HOU), Fred VanVleet (HOU)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 108.4–110.8 | HOU 43% | 2.30 / 1.77 | GSW -2.5 | 219.5 | GSW +7.5 covers 75%; o222.5 43% |
| Expected (weighted by chance each plays) | 110.1–109.4 | HOU 51% | 1.95 / 2.05 | GSW +0.5 | 219.5 | GSW +7.5 covers 69%; o222.5 43% |
| if Tari Eason plays | 109.5–109.2 | HOU 51% | 1.97 / 2.03 | GSW +0.5 | 218.5 | GSW +7.5 covers 69%; o222.5 42% |
| if Alperen Sengun plays | 110.4–107.7 | HOU 58% | 1.74 / 2.36 | GSW +3.5 | 217.5 | GSW +7.5 covers 63%; o222.5 40% |
| if Gary Payton II plays | 108.3–111.2 | HOU 42% | 2.38 / 1.72 | GSW -3.5 | 219.5 | GSW +7.5 covers 77%; o222.5 43% |
| if Will Richard plays | 108.4–111.2 | HOU 42% | 2.37 / 1.73 | GSW -3.5 | 219.5 | GSW +7.5 covers 76%; o222.5 44% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tari Eason (HOU) | Questionable | 55% | 30.3 | 16.0 | 7.2 | 2.7 | 1.5 | 1.6 | 0.9 | 2.3 | 25.8 | full tables below |
| Alperen Sengun (HOU) | Questionable | 55% | 35.5 | 25.0 | 9.6 | 7.9 | 0.8 | 1.2 | 0.8 | 3.7 | 42.5 | full tables below |
| Gary Payton II (GSW) | Questionable | 55% | 21.8 | 9.1 | 3.8 | 2.1 | 0.7 | 1.2 | 0.2 | 0.9 | 14.9 | full tables below |
| Will Richard (GSW) | Questionable | 55% | 22.0 | 6.8 | 2.6 | 1.5 | 0.8 | 1.1 | 0.2 | 0.8 | 10.9 | full tables below |

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Amen Thompson | 98% | 34.2<br><sub>32,31,30,32,37</sub> | 20.3<br><sub>16,4,20,11,15</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 7.5<br><sub>5,8,4,10,8</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 5.4<br><sub>4,1,3,2,8</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>1,1,2,0,0</sub> |  | 1.3 | 0.6 | 2.5 | 33.2 |
| Jabari Smith Jr. | 99% | 32.7<br><sub>29,12,-,29,33</sub> | 19.4<br><sub>13,6,-,13,13</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 6.8<br><sub>6,4,-,3,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>1,1,-,1,0</sub> |  | 2.3<br><sub>1,0,-,2,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.7 | 0.7 | 1.7 | 28.6 |
| Reed Sheppard | 99% | 29.9<br><sub>21,20,17,16,23</sub> | 16.8<br><sub>12,6,3,4,23</sub> | 9.5 · –<br><sub>o 56% · u 44%</sub> | 3.1<br><sub>1,2,2,1,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 4.5<br><sub>1,3,3,0,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 3.0<br><sub>1,2,1,0,7</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 1.9 | 0.6 | 2.1 | 24.4 |
| Marcus Smart | 98% | 29.9<br><sub>23,21,29,16,16</sub> | 12.6<br><sub>22,4,16,0,6</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>0,6,5,1,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>3,2,3,2,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>4,0,4,0,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.4 | 0.5 | 2.7 | 20.9 |
| Steven Adams | 67% | 25.1<br><sub>-,-,13,6,13</sub> | 8.0<br><sub>-,-,2,1,2</sub> |  | 9.7<br><sub>-,-,4,2,3</sub> |  | 1.8<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.7 | 0.7 | 1.6 | 19.4 |
| Isaiah Crawford | 76% | 23.7<br><sub>3,-,5,1,11</sub> | 7.4<br><sub>0,-,0,0,0</sub> |  | 4.5<br><sub>2,-,2,1,0</sub> |  | 1.4<br><sub>0,-,0,0,0</sub> |  | 0.8<br><sub>0,-,0,0,0</sub> |  | 0.7 | 0.5 | 1.0 | 13.4 |
| Bogdan Bogdanovic | 63% | 23.5<br><sub>-,6,13,5,-</sub> | 10.1<br><sub>-,0,3,0,-</sub> |  | 2.7<br><sub>-,0,3,0,-</sub> |  | 2.9<br><sub>-,0,3,1,-</sub> |  | 1.6<br><sub>-,0,1,0,-</sub> |  | 0.8 | 0.2 | 1.4 | 15.8 |
| Jae'Sean Tate | 83% | 22.9<br><sub>3,6,5,1,4</sub> | 9.2<br><sub>1,0,4,0,2</sub> |  | 5.8<br><sub>2,5,1,0,3</sub> |  | 2.2<br><sub>1,1,0,0,2</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.3 | 1.4 | 17.2 |
| Clint Capela | 58% | 21.7<br><sub>14,10,-,-,4</sub> | 6.5<br><sub>2,4,-,-,0</sub> |  | 8.7<br><sub>5,9,-,-,2</sub> |  | 1.7<br><sub>0,0,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.8 | 1.2 | 1.3 | 16.9 |
| Bruce Thornton | 63% | 19.8<br><sub>-,-,5,-,-</sub> | 9.5<br><sub>-,-,3,-,-</sub> |  | 1.6<br><sub>-,-,1,-,-</sub> |  | 0.9<br><sub>-,-,0,-,-</sub> |  | 1.3<br><sub>-,-,1,-,-</sub> |  | 0.8 | 0.3 | 1.1 | 12.0 |
| Quadir Copeland | 80% | 19.3<br><sub>-,-,5,-,-</sub> | 7.1<br><sub>-,-,3,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 1.9<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.8 | 0.3 | 1.7 | 9.6 |
| Oscar Tshiebwe | 52% | 18.8<br><sub>-,-,-,1,-</sub> | 6.9<br><sub>-,-,-,0,-</sub> |  | 7.7<br><sub>-,-,-,0,-</sub> |  | 1.6<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.8 | 0.5 | 1.0 | 16.2 |

</details>

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 99% | 35.2<br><sub>33,37,34,36,31</sub> | 20.5<br><sub>29,24,16,12,15</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>4,5,5,3,0</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>11,1,3,4,1</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>7,5,3,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.2 | 2.2 | 29.9 |
| Yaxel Lendeborg | 99% | 34.4<br><sub>33,34,36,34,32</sub> | 20.3<br><sub>13,9,15,28,16</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 6.6<br><sub>4,10,7,11,4</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 5.5<br><sub>6,8,8,4,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>1,1,1,4,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.7 | 3.2 | 32.4 |
| Gui Santos | 99% | 29.0<br><sub>27,23,30,30,28</sub> | 13.2<br><sub>18,2,17,14,5</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>3,1,6,10,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>3,2,3,2,8</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.4<br><sub>4,0,1,4,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.5 | 1.8 | 21.5 |
| Brandon Williams | 98% | 26.2<br><sub>16,16,20,16,22</sub> | 17.9<br><sub>4,17,9,7,34</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>1,1,4,3,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>3,2,3,3,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.2<br><sub>0,2,0,0,3</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.1 | 0.4 | 2.0 | 25.2 |
| Charles Bassey | 99% | 24.3<br><sub>30,16,5,6,30</sub> | 11.1<br><sub>13,12,2,2,6</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 8.1<br><sub>13,5,2,2,12</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>2,0,0,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.3 | 20.8 |
| Georges Niang | 99% | 24.1<br><sub>15,16,12,11,24</sub> | 10.2<br><sub>11,5,7,4,17</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>2,4,0,1,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>3,2,2,0,0</sub> |  | 1.6<br><sub>1,1,1,0,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.5 | 0.2 | 1.3 | 15.2 |
| Al Horford | 99% | 22.0<br><sub>-,13,24,17,-</sub> | 7.3<br><sub>-,0,12,3,-</sub> |  | 4.3<br><sub>-,1,7,2,-</sub> |  | 2.4<br><sub>-,0,2,1,-</sub> |  | 1.2<br><sub>-,0,2,1,-</sub> |  | 0.6 | 0.8 | 0.6 | 14.0 |
| LJ Cryer | 52% | 20.2<br><sub>15,-,-,-,6</sub> | 9.4<br><sub>5,-,-,-,0</sub> |  | 1.6<br><sub>2,-,-,-,1</sub> |  | 2.2<br><sub>1,-,-,-,2</sub> |  | 1.8<br><sub>1,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.8 | 13.2 |
| Malevy Leons | 48% | 17.1<br><sub>14,-,-,-,21</sub> | 3.6<br><sub>2,-,-,-,0</sub> |  | 3.1<br><sub>3,-,-,-,4</sub> |  | 1.1<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.8 | 0.6 | 0.7 | 7.7 |
| Graham Ike | 63% | 16.6<br><sub>18,-,-,-,16</sub> | 6.1<br><sub>4,-,-,-,4</sub> |  | 3.5<br><sub>2,-,-,-,5</sub> |  | 2.2<br><sub>4,-,-,-,3</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.7 | 0.5 | 0.7 | 11.9 |

</details>

<details><summary>if Gary Payton II plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 99% | 35.7<br><sub>33,37,34,36,31</sub> | 19.8<br><sub>29,24,16,12,15</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>4,5,5,3,0</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>11,1,3,4,1</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>7,5,3,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.2 | 2.1 | 28.9 |
| Yaxel Lendeborg (GSW) | 99% | 34.5<br><sub>33,34,36,34,32</sub> | 19.7<br><sub>13,9,15,28,16</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>4,10,7,11,4</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 5.1<br><sub>6,8,8,4,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.7<br><sub>1,1,1,4,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.6 | 3.0 | 31.4 |
| Gui Santos (GSW) | 99% | 29.6<br><sub>27,23,30,30,28</sub> | 12.6<br><sub>18,2,17,14,5</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 4.8<br><sub>3,1,6,10,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>3,2,3,2,8</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.4<br><sub>4,0,1,4,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.4 | 1.6 | 20.9 |
| Brandon Williams (GSW) | 98% | 24.5<br><sub>16,16,20,16,22</sub> | 16.3<br><sub>4,17,9,7,34</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>1,1,4,3,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>3,2,3,3,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.1<br><sub>0,2,0,0,3</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0 | 0.4 | 1.8 | 22.9 |
| Charles Bassey (GSW) | 99% | 23.3<br><sub>30,16,5,6,30</sub> | 10.2<br><sub>13,12,2,2,6</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 7.9<br><sub>13,5,2,2,12</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.5<br><sub>2,0,0,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 1.2 | 19.6 |
| Gary Payton II (GSW) | 100% | 21.8<br><sub>13,13,14,21,16</sub> | 9.1<br><sub>4,4,4,4,6</sub> |  | 3.8<br><sub>3,5,5,5,2</sub> |  | 2.1<br><sub>1,1,1,4,1</sub> |  | 0.7<br><sub>0,0,0,0,0</sub> |  | 1.2 | 0.2 | 0.9 | 14.9 |
| Georges Niang (GSW) | 99% | 21.6<br><sub>15,16,12,11,24</sub> | 8.6<br><sub>11,5,7,4,17</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 2.8<br><sub>2,4,0,1,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>3,2,2,0,0</sub> |  | 1.3<br><sub>1,1,1,0,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.4 | 0.2 | 1.0 | 13.1 |
| Al Horford (GSW) | 99% | 19.9<br><sub>-,13,24,17,-</sub> | 6.4<br><sub>-,0,12,3,-</sub> |  | 3.9<br><sub>-,1,7,2,-</sub> |  | 2.0<br><sub>-,0,2,1,-</sub> |  | 1.0<br><sub>-,0,2,1,-</sub> |  | 0.5 | 0.8 | 0.5 | 12.3 |
| LJ Cryer (GSW) | 52% | 17.5<br><sub>15,-,-,-,6</sub> | 8.4<br><sub>5,-,-,-,0</sub> |  | 1.4<br><sub>2,-,-,-,1</sub> |  | 1.8<br><sub>1,-,-,-,2</sub> |  | 1.5<br><sub>1,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 11.6 |
| Malevy Leons (GSW) | 48% | 15.6<br><sub>14,-,-,-,21</sub> | 3.4<br><sub>2,-,-,-,0</sub> |  | 2.8<br><sub>3,-,-,-,4</sub> |  | 1.0<br><sub>0,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.8 | 0.5 | 0.6 | 7.2 |
| Graham Ike (GSW) | 63% | 15.3<br><sub>18,-,-,-,16</sub> | 5.6<br><sub>4,-,-,-,4</sub> |  | 3.3<br><sub>2,-,-,-,5</sub> |  | 2.1<br><sub>4,-,-,-,3</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.6 | 0.5 | 0.7 | 11.1 |
| Amen Thompson (HOU) | 98% | 34.2<br><sub>32,31,30,32,37</sub> | 20.3<br><sub>16,4,20,11,15</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 7.5<br><sub>5,8,4,10,8</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 5.4<br><sub>4,1,3,2,8</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>1,1,2,0,0</sub> |  | 1.3 | 0.6 | 2.5 | 33.2 |
| Jabari Smith Jr. (HOU) | 99% | 32.7<br><sub>29,12,-,29,33</sub> | 19.4<br><sub>13,6,-,13,13</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 6.8<br><sub>6,4,-,3,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>1,1,-,1,0</sub> |  | 2.3<br><sub>1,0,-,2,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.7 | 0.7 | 1.7 | 28.6 |
| Reed Sheppard (HOU) | 99% | 29.9<br><sub>21,20,17,16,23</sub> | 16.8<br><sub>12,6,3,4,23</sub> | 9.5 · –<br><sub>o 56% · u 44%</sub> | 3.1<br><sub>1,2,2,1,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 4.5<br><sub>1,3,3,0,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>1,2,1,0,7</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 1.9 | 0.6 | 2.1 | 24.4 |
| Marcus Smart (HOU) | 98% | 29.9<br><sub>23,21,29,16,16</sub> | 12.7<br><sub>22,4,16,0,6</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>0,6,5,1,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>3,2,3,2,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>4,0,4,0,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.4 | 0.5 | 2.7 | 20.9 |
| Steven Adams (HOU) | 67% | 25.1<br><sub>-,-,13,6,13</sub> | 8.1<br><sub>-,-,2,1,2</sub> |  | 9.7<br><sub>-,-,4,2,3</sub> |  | 1.8<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.7 | 0.7 | 1.6 | 19.5 |
| Isaiah Crawford (HOU) | 76% | 23.7<br><sub>3,-,5,1,11</sub> | 7.4<br><sub>0,-,0,0,0</sub> |  | 4.5<br><sub>2,-,2,1,0</sub> |  | 1.4<br><sub>0,-,0,0,0</sub> |  | 0.8<br><sub>0,-,0,0,0</sub> |  | 0.7 | 0.5 | 1.0 | 13.3 |
| Bogdan Bogdanovic (HOU) | 63% | 23.5<br><sub>-,6,13,5,-</sub> | 10.1<br><sub>-,0,3,0,-</sub> |  | 2.8<br><sub>-,0,3,0,-</sub> |  | 2.9<br><sub>-,0,3,1,-</sub> |  | 1.6<br><sub>-,0,1,0,-</sub> |  | 0.8 | 0.2 | 1.4 | 15.8 |
| Jae'Sean Tate (HOU) | 83% | 22.9<br><sub>3,6,5,1,4</sub> | 9.2<br><sub>1,0,4,0,2</sub> |  | 5.8<br><sub>2,5,1,0,3</sub> |  | 2.2<br><sub>1,1,0,0,2</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.3 | 1.4 | 17.2 |
| Clint Capela (HOU) | 58% | 21.8<br><sub>14,10,-,-,4</sub> | 6.5<br><sub>2,4,-,-,0</sub> |  | 8.7<br><sub>5,9,-,-,2</sub> |  | 1.7<br><sub>0,0,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.8 | 1.2 | 1.3 | 16.8 |
| Bruce Thornton (HOU) | 63% | 19.8<br><sub>-,-,5,-,-</sub> | 9.7<br><sub>-,-,3,-,-</sub> |  | 1.6<br><sub>-,-,1,-,-</sub> |  | 0.9<br><sub>-,-,0,-,-</sub> |  | 1.4<br><sub>-,-,1,-,-</sub> |  | 0.8 | 0.3 | 1.1 | 12.2 |
| Quadir Copeland (HOU) | 80% | 19.3<br><sub>-,-,5,-,-</sub> | 7.1<br><sub>-,-,3,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 1.9<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.8 | 0.4 | 1.7 | 9.6 |
| Oscar Tshiebwe (HOU) | 52% | 18.9<br><sub>-,-,-,1,-</sub> | 7.0<br><sub>-,-,-,0,-</sub> |  | 7.8<br><sub>-,-,-,0,-</sub> |  | 1.6<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.8 | 0.5 | 1.0 | 16.3 |

</details>

<details><summary>if Alperen Sengun plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 99% | 35.2<br><sub>33,37,34,36,31</sub> | 20.2<br><sub>29,24,16,12,15</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>4,5,5,3,0</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>11,1,3,4,1</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>7,5,3,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.2 | 2.2 | 29.6 |
| Yaxel Lendeborg (GSW) | 99% | 34.4<br><sub>33,34,36,34,32</sub> | 20.1<br><sub>13,9,15,28,16</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 6.6<br><sub>4,10,7,11,4</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 5.5<br><sub>6,8,8,4,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.7<br><sub>1,1,1,4,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.7 | 3.2 | 32.1 |
| Gui Santos (GSW) | 99% | 29.0<br><sub>27,23,30,30,28</sub> | 13.1<br><sub>18,2,17,14,5</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>3,1,6,10,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>3,2,3,2,8</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.4<br><sub>4,0,1,4,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.5 | 1.8 | 21.3 |
| Brandon Williams (GSW) | 98% | 26.2<br><sub>16,16,20,16,22</sub> | 17.7<br><sub>4,17,9,7,34</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>1,1,4,3,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>3,2,3,3,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>0,2,0,0,3</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.1 | 0.4 | 2.0 | 25.0 |
| Charles Bassey (GSW) | 99% | 24.3<br><sub>30,16,5,6,30</sub> | 11.0<br><sub>13,12,2,2,6</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 8.1<br><sub>13,5,2,2,12</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>2,0,0,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.3 | 20.6 |
| Georges Niang (GSW) | 99% | 24.1<br><sub>15,16,12,11,24</sub> | 10.0<br><sub>11,5,7,4,17</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>2,4,0,1,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>3,2,2,0,0</sub> |  | 1.6<br><sub>1,1,1,0,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.5 | 0.2 | 1.3 | 15.0 |
| Al Horford (GSW) | 99% | 22.0<br><sub>-,13,24,17,-</sub> | 7.2<br><sub>-,0,12,3,-</sub> |  | 4.3<br><sub>-,1,7,2,-</sub> |  | 2.4<br><sub>-,0,2,1,-</sub> |  | 1.2<br><sub>-,0,2,1,-</sub> |  | 0.6 | 0.8 | 0.6 | 13.9 |
| LJ Cryer (GSW) | 52% | 20.2<br><sub>15,-,-,-,6</sub> | 9.4<br><sub>5,-,-,-,0</sub> |  | 1.6<br><sub>2,-,-,-,1</sub> |  | 2.1<br><sub>1,-,-,-,2</sub> |  | 1.8<br><sub>1,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.8 | 13.1 |
| Malevy Leons (GSW) | 48% | 17.1<br><sub>14,-,-,-,21</sub> | 3.5<br><sub>2,-,-,-,0</sub> |  | 3.1<br><sub>3,-,-,-,4</sub> |  | 1.0<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.8 | 0.6 | 0.7 | 7.7 |
| Graham Ike (GSW) | 63% | 16.6<br><sub>18,-,-,-,16</sub> | 6.0<br><sub>4,-,-,-,4</sub> |  | 3.5<br><sub>2,-,-,-,5</sub> |  | 2.3<br><sub>4,-,-,-,3</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.7 | 0.5 | 0.7 | 11.8 |
| Alperen Sengun (HOU) | 100% | 35.5<br><sub>34,36,32,40,38</sub> | 25.0<br><sub>25,26,27,36,28</sub> | 21.5 · – | 9.6<br><sub>5,10,11,18,8</sub> | 9.5 | 7.9<br><sub>7,7,7,4,6</sub> | 6.5 | 0.8<br><sub>1,2,1,1,1</sub> |  | 1.2 | 0.8 | 3.7 | 42.5 |
| Amen Thompson (HOU) | 98% | 35.5<br><sub>32,31,30,32,37</sub> | 19.6<br><sub>16,4,20,11,15</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 7.4<br><sub>5,8,4,10,8</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 4.8<br><sub>4,1,3,2,8</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>1,1,2,0,0</sub> |  | 1.3 | 0.6 | 2.3 | 31.7 |
| Jabari Smith Jr. (HOU) | 99% | 33.9<br><sub>29,12,-,29,33</sub> | 18.0<br><sub>13,6,-,13,13</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 6.6<br><sub>6,4,-,3,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>1,1,-,1,0</sub> |  | 2.4<br><sub>1,0,-,2,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.7 | 0.7 | 1.4 | 26.8 |
| Marcus Smart (HOU) | 98% | 29.1<br><sub>23,21,29,16,16</sub> | 10.7<br><sub>22,4,16,0,6</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>0,6,5,1,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>3,2,3,2,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>4,0,4,0,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.4 | 0.5 | 2.1 | 17.8 |
| Reed Sheppard (HOU) | 99% | 29.0<br><sub>21,20,17,16,23</sub> | 14.4<br><sub>12,6,3,4,23</sub> | 9.5 · –<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>1,2,2,1,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 3.5<br><sub>1,3,3,0,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.7<br><sub>1,2,1,0,7</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 1.9 | 0.5 | 1.5 | 20.6 |
| Steven Adams (HOU) | 67% | 19.4<br><sub>-,-,13,6,13</sub> | 5.2<br><sub>-,-,2,1,2</sub> |  | 7.1<br><sub>-,-,4,2,3</sub> |  | 1.2<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.6 | 0.5 | 0.9 | 13.4 |
| Bogdan Bogdanovic (HOU) | 63% | 18.3<br><sub>-,6,13,5,-</sub> | 6.7<br><sub>-,0,3,0,-</sub> |  | 2.1<br><sub>-,0,3,0,-</sub> |  | 1.8<br><sub>-,0,3,1,-</sub> |  | 1.0<br><sub>-,0,1,0,-</sub> |  | 0.7 | 0.1 | 0.8 | 10.6 |
| Isaiah Crawford (HOU) | 76% | 18.1<br><sub>3,-,5,1,11</sub> | 4.8<br><sub>0,-,0,0,0</sub> |  | 3.3<br><sub>2,-,2,1,0</sub> |  | 1.0<br><sub>0,-,0,0,0</sub> |  | 0.5<br><sub>0,-,0,0,0</sub> |  | 0.6 | 0.4 | 0.6 | 9.1 |
| Jae'Sean Tate (HOU) | 83% | 17.3<br><sub>3,6,5,1,4</sub> | 5.6<br><sub>1,0,4,0,2</sub> |  | 4.0<br><sub>2,5,1,0,3</sub> |  | 1.5<br><sub>1,1,0,0,2</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.2 | 0.8 | 11.1 |
| Clint Capela (HOU) | 58% | 16.4<br><sub>14,10,-,-,4</sub> | 4.3<br><sub>2,4,-,-,0</sub> |  | 6.2<br><sub>5,9,-,-,2</sub> |  | 1.1<br><sub>0,0,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.6 | 0.9 | 0.7 | 11.5 |
| Quadir Copeland (HOU) | 80% | 14.0<br><sub>-,-,5,-,-</sub> | 4.6<br><sub>-,-,3,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 1.4<br><sub>-,-,1,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.6 | 0.3 | 1.1 | 6.5 |
| Bruce Thornton (HOU) | 63% | 13.9<br><sub>-,-,5,-,-</sub> | 5.7<br><sub>-,-,3,-,-</sub> |  | 1.1<br><sub>-,-,1,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,1,-,-</sub> |  | 0.5 | 0.2 | 0.6 | 7.4 |
| Oscar Tshiebwe (HOU) | 52% | 12.6<br><sub>-,-,-,1,-</sub> | 4.0<br><sub>-,-,-,0,-</sub> |  | 5.0<br><sub>-,-,-,0,-</sub> |  | 1.0<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.6 | 0.3 | 0.6 | 10.0 |

</details>

<details><summary>if Tari Eason plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 99% | 35.2<br><sub>33,37,34,36,31</sub> | 20.4<br><sub>29,24,16,12,15</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>4,5,5,3,0</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>11,1,3,4,1</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>7,5,3,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.2 | 2.2 | 29.8 |
| Yaxel Lendeborg (GSW) | 99% | 34.5<br><sub>33,34,36,34,32</sub> | 20.3<br><sub>13,9,15,28,16</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 6.6<br><sub>4,10,7,11,4</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 5.5<br><sub>6,8,8,4,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.7<br><sub>1,1,1,4,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.7 | 3.2 | 32.4 |
| Gui Santos (GSW) | 99% | 29.0<br><sub>27,23,30,30,28</sub> | 13.2<br><sub>18,2,17,14,5</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>3,1,6,10,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>3,2,3,2,8</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.4<br><sub>4,0,1,4,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.5 | 1.8 | 21.4 |
| Brandon Williams (GSW) | 98% | 26.1<br><sub>16,16,20,16,22</sub> | 17.7<br><sub>4,17,9,7,34</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>1,1,4,3,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>3,2,3,3,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.2<br><sub>0,2,0,0,3</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.1 | 0.4 | 2.1 | 25.1 |
| Charles Bassey (GSW) | 99% | 24.3<br><sub>30,16,5,6,30</sub> | 11.1<br><sub>13,12,2,2,6</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 8.1<br><sub>13,5,2,2,12</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>2,0,0,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.3 | 20.8 |
| Georges Niang (GSW) | 99% | 24.1<br><sub>15,16,12,11,24</sub> | 10.1<br><sub>11,5,7,4,17</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>2,4,0,1,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>3,2,2,0,0</sub> |  | 1.6<br><sub>1,1,1,0,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.5 | 0.2 | 1.3 | 15.1 |
| Al Horford (GSW) | 99% | 22.0<br><sub>-,13,24,17,-</sub> | 7.2<br><sub>-,0,12,3,-</sub> |  | 4.3<br><sub>-,1,7,2,-</sub> |  | 2.4<br><sub>-,0,2,1,-</sub> |  | 1.2<br><sub>-,0,2,1,-</sub> |  | 0.6 | 0.8 | 0.6 | 13.9 |
| LJ Cryer (GSW) | 52% | 20.2<br><sub>15,-,-,-,6</sub> | 9.4<br><sub>5,-,-,-,0</sub> |  | 1.6<br><sub>2,-,-,-,1</sub> |  | 2.2<br><sub>1,-,-,-,2</sub> |  | 1.8<br><sub>1,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.8 | 13.1 |
| Malevy Leons (GSW) | 48% | 17.1<br><sub>14,-,-,-,21</sub> | 3.6<br><sub>2,-,-,-,0</sub> |  | 3.1<br><sub>3,-,-,-,4</sub> |  | 1.1<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.8 | 0.6 | 0.7 | 7.7 |
| Graham Ike (GSW) | 63% | 16.5<br><sub>18,-,-,-,16</sub> | 6.0<br><sub>4,-,-,-,4</sub> |  | 3.5<br><sub>2,-,-,-,5</sub> |  | 2.2<br><sub>4,-,-,-,3</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.7 | 0.5 | 0.7 | 11.8 |
| Amen Thompson (HOU) | 98% | 34.5<br><sub>32,31,30,32,37</sub> | 19.7<br><sub>16,4,20,11,15</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 7.4<br><sub>5,8,4,10,8</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 5.3<br><sub>4,1,3,2,8</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>1,1,2,0,0</sub> |  | 1.3 | 0.6 | 2.5 | 32.5 |
| Jabari Smith Jr. (HOU) | 99% | 32.8<br><sub>29,12,-,29,33</sub> | 18.4<br><sub>13,6,-,13,13</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 6.8<br><sub>6,4,-,3,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>1,1,-,1,0</sub> |  | 2.3<br><sub>1,0,-,2,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.7 | 0.7 | 1.7 | 27.6 |
| Tari Eason (HOU) | 100% | 30.3<br><sub>26,28,28,25,-</sub> | 16.0<br><sub>15,13,12,11,-</sub> | 10.5 · – | 7.2<br><sub>7,3,7,7,-</sub> | 5.5 | 2.7<br><sub>2,2,1,1,-</sub> |  | 1.5<br><sub>3,3,3,0,-</sub> | 1.5 | 1.6 | 0.9 | 2.3 | 25.8 |
| Marcus Smart (HOU) | 98% | 29.5<br><sub>23,21,29,16,16</sub> | 11.6<br><sub>22,4,16,0,6</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>0,6,5,1,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>3,2,3,2,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>4,0,4,0,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.4 | 0.5 | 2.5 | 19.5 |
| Reed Sheppard (HOU) | 99% | 29.3<br><sub>21,20,17,16,23</sub> | 15.3<br><sub>12,6,3,4,23</sub> | 9.5 · –<br><sub>o 56% · u 44%</sub> | 2.8<br><sub>1,2,2,1,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 4.3<br><sub>1,3,3,0,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>1,2,1,0,7</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 1.9 | 0.5 | 1.9 | 22.5 |
| Steven Adams (HOU) | 67% | 22.9<br><sub>-,-,13,6,13</sub> | 7.0<br><sub>-,-,2,1,2</sub> |  | 8.8<br><sub>-,-,4,2,3</sub> |  | 1.6<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.7 | 0.6 | 1.3 | 17.3 |
| Bogdan Bogdanovic (HOU) | 63% | 20.1<br><sub>-,6,13,5,-</sub> | 8.0<br><sub>-,0,3,0,-</sub> |  | 2.3<br><sub>-,0,3,0,-</sub> |  | 2.3<br><sub>-,0,3,1,-</sub> |  | 1.2<br><sub>-,0,1,0,-</sub> |  | 0.7 | 0.2 | 1.1 | 12.6 |
| Clint Capela (HOU) | 58% | 18.7<br><sub>14,10,-,-,4</sub> | 5.2<br><sub>2,4,-,-,0</sub> |  | 7.3<br><sub>5,9,-,-,2</sub> |  | 1.4<br><sub>0,0,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.7 | 1.1 | 0.9 | 13.9 |
| Isaiah Crawford (HOU) | 76% | 18.1<br><sub>3,-,5,1,11</sub> | 5.4<br><sub>0,-,0,0,0</sub> |  | 3.4<br><sub>2,-,2,1,0</sub> |  | 1.1<br><sub>0,-,0,0,0</sub> |  | 0.5<br><sub>0,-,0,0,0</sub> |  | 0.6 | 0.3 | 0.7 | 9.9 |
| Jae'Sean Tate (HOU) | 83% | 17.3<br><sub>3,6,5,1,4</sub> | 6.5<br><sub>1,0,4,0,2</sub> |  | 4.4<br><sub>2,5,1,0,3</sub> |  | 1.7<br><sub>1,1,0,0,2</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.2 | 0.9 | 12.5 |
| Oscar Tshiebwe (HOU) | 52% | 16.4<br><sub>-,-,-,1,-</sub> | 5.6<br><sub>-,-,-,0,-</sub> |  | 6.7<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.7 | 0.4 | 0.8 | 13.7 |
| Quadir Copeland (HOU) | 80% | 15.4<br><sub>-,-,5,-,-</sub> | 5.2<br><sub>-,-,3,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 1.6<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.6 | 0.3 | 1.3 | 7.3 |
| Bruce Thornton (HOU) | 63% | 15.3<br><sub>-,-,5,-,-</sub> | 7.0<br><sub>-,-,3,-,-</sub> |  | 1.2<br><sub>-,-,1,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.9<br><sub>-,-,1,-,-</sub> |  | 0.6 | 0.2 | 0.7 | 8.9 |

</details>

<details><summary>if Will Richard plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 99% | 35.4<br><sub>33,37,34,36,31</sub> | 20.3<br><sub>29,24,16,12,15</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>4,5,5,3,0</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>11,1,3,4,1</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>7,5,3,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.2 | 2.1 | 29.5 |
| Yaxel Lendeborg (GSW) | 99% | 34.3<br><sub>33,34,36,34,32</sub> | 19.8<br><sub>13,9,15,28,16</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>4,10,7,11,4</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 5.2<br><sub>6,8,8,4,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.7<br><sub>1,1,1,4,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.6 | 3.1 | 31.5 |
| Gui Santos (GSW) | 99% | 29.3<br><sub>27,23,30,30,28</sub> | 12.6<br><sub>18,2,17,14,5</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 4.8<br><sub>3,1,6,10,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>3,2,3,2,8</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.4<br><sub>4,0,1,4,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.4 | 1.8 | 20.8 |
| Brandon Williams (GSW) | 98% | 24.5<br><sub>16,16,20,16,22</sub> | 16.9<br><sub>4,17,9,7,34</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>1,1,4,3,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>3,2,3,3,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.2<br><sub>0,2,0,0,3</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0 | 0.4 | 1.9 | 23.6 |
| Charles Bassey (GSW) | 99% | 23.3<br><sub>30,16,5,6,30</sub> | 10.4<br><sub>13,12,2,2,6</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 7.8<br><sub>13,5,2,2,12</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.5<br><sub>2,0,0,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 1.2 | 19.7 |
| Will Richard (GSW) | 100% | 22.0<br><sub>25,11,14,12,15</sub> | 6.8<br><sub>15,0,0,0,4</sub> | 6.5 · – | 2.6<br><sub>2,0,2,2,2</sub> | 2.5 | 1.5<br><sub>1,0,2,3,1</sub> | 1.5 | 0.8<br><sub>1,0,0,0,0</sub> | 0.5 | 1.1 | 0.2 | 0.8 | 10.9 |
| Georges Niang (GSW) | 99% | 21.5<br><sub>15,16,12,11,24</sub> | 8.7<br><sub>11,5,7,4,17</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>2,4,0,1,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>3,2,2,0,0</sub> |  | 1.3<br><sub>1,1,1,0,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.4 | 0.2 | 1.1 | 13.1 |
| Al Horford (GSW) | 99% | 20.0<br><sub>-,13,24,17,-</sub> | 6.6<br><sub>-,0,12,3,-</sub> |  | 3.9<br><sub>-,1,7,2,-</sub> |  | 2.1<br><sub>-,0,2,1,-</sub> |  | 1.0<br><sub>-,0,2,1,-</sub> |  | 0.5 | 0.8 | 0.6 | 12.6 |
| LJ Cryer (GSW) | 52% | 17.6<br><sub>15,-,-,-,6</sub> | 8.4<br><sub>5,-,-,-,0</sub> |  | 1.4<br><sub>2,-,-,-,1</sub> |  | 1.8<br><sub>1,-,-,-,2</sub> |  | 1.6<br><sub>1,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 11.7 |
| Graham Ike (GSW) | 63% | 15.6<br><sub>18,-,-,-,16</sub> | 5.9<br><sub>4,-,-,-,4</sub> |  | 3.4<br><sub>2,-,-,-,5</sub> |  | 2.1<br><sub>4,-,-,-,3</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.6 | 0.5 | 0.7 | 11.4 |
| Malevy Leons (GSW) | 48% | 15.6<br><sub>14,-,-,-,21</sub> | 3.5<br><sub>2,-,-,-,0</sub> |  | 2.9<br><sub>3,-,-,-,4</sub> |  | 1.0<br><sub>0,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.8 | 0.5 | 0.6 | 7.3 |
| Amen Thompson (HOU) | 98% | 34.3<br><sub>32,31,30,32,37</sub> | 20.4<br><sub>16,4,20,11,15</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 7.5<br><sub>5,8,4,10,8</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 5.4<br><sub>4,1,3,2,8</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>1,1,2,0,0</sub> |  | 1.3 | 0.6 | 2.6 | 33.3 |
| Jabari Smith Jr. (HOU) | 99% | 32.7<br><sub>29,12,-,29,33</sub> | 19.4<br><sub>13,6,-,13,13</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 6.8<br><sub>6,4,-,3,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>1,1,-,1,0</sub> |  | 2.3<br><sub>1,0,-,2,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.7 | 0.7 | 1.7 | 28.5 |
| Reed Sheppard (HOU) | 99% | 29.9<br><sub>21,20,17,16,23</sub> | 16.9<br><sub>12,6,3,4,23</sub> | 9.5 · –<br><sub>o 56% · u 44%</sub> | 3.1<br><sub>1,2,2,1,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 4.5<br><sub>1,3,3,0,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 3.0<br><sub>1,2,1,0,7</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 1.9 | 0.6 | 2.1 | 24.5 |
| Marcus Smart (HOU) | 98% | 29.9<br><sub>23,21,29,16,16</sub> | 12.6<br><sub>22,4,16,0,6</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>0,6,5,1,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>3,2,3,2,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>4,0,4,0,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.4 | 0.5 | 2.6 | 20.8 |
| Steven Adams (HOU) | 67% | 25.2<br><sub>-,-,13,6,13</sub> | 8.0<br><sub>-,-,2,1,2</sub> |  | 9.7<br><sub>-,-,4,2,3</sub> |  | 1.8<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.7 | 0.7 | 1.6 | 19.5 |
| Isaiah Crawford (HOU) | 76% | 23.9<br><sub>3,-,5,1,11</sub> | 7.4<br><sub>0,-,0,0,0</sub> |  | 4.5<br><sub>2,-,2,1,0</sub> |  | 1.4<br><sub>0,-,0,0,0</sub> |  | 0.8<br><sub>0,-,0,0,0</sub> |  | 0.7 | 0.5 | 0.9 | 13.4 |
| Bogdan Bogdanovic (HOU) | 63% | 23.5<br><sub>-,6,13,5,-</sub> | 10.1<br><sub>-,0,3,0,-</sub> |  | 2.8<br><sub>-,0,3,0,-</sub> |  | 2.9<br><sub>-,0,3,1,-</sub> |  | 1.6<br><sub>-,0,1,0,-</sub> |  | 0.9 | 0.2 | 1.4 | 15.8 |
| Jae'Sean Tate (HOU) | 83% | 22.9<br><sub>3,6,5,1,4</sub> | 9.2<br><sub>1,0,4,0,2</sub> |  | 5.8<br><sub>2,5,1,0,3</sub> |  | 2.3<br><sub>1,1,0,0,2</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.3 | 1.4 | 17.3 |
| Clint Capela (HOU) | 58% | 21.8<br><sub>14,10,-,-,4</sub> | 6.4<br><sub>2,4,-,-,0</sub> |  | 8.7<br><sub>5,9,-,-,2</sub> |  | 1.7<br><sub>0,0,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.8 | 1.2 | 1.3 | 16.8 |
| Bruce Thornton (HOU) | 63% | 19.8<br><sub>-,-,5,-,-</sub> | 9.5<br><sub>-,-,3,-,-</sub> |  | 1.6<br><sub>-,-,1,-,-</sub> |  | 0.9<br><sub>-,-,0,-,-</sub> |  | 1.4<br><sub>-,-,1,-,-</sub> |  | 0.8 | 0.3 | 1.1 | 12.1 |
| Quadir Copeland (HOU) | 80% | 19.3<br><sub>-,-,5,-,-</sub> | 7.1<br><sub>-,-,3,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 1.9<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.8 | 0.3 | 1.7 | 9.6 |
| Oscar Tshiebwe (HOU) | 52% | 18.9<br><sub>-,-,-,1,-</sub> | 7.0<br><sub>-,-,-,0,-</sub> |  | 7.8<br><sub>-,-,-,0,-</sub> |  | 1.6<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.8 | 0.5 | 1.0 | 16.4 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-30/`._
