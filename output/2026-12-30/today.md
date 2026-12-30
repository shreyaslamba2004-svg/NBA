# NBA model · Wed 30 Dec 2026 (US date)

Updated **Thu 31 Dec, 10:08 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-30/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

2 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| HOU @ GSW | player minutes | Reed Sheppard projected 30 min; most in his last 10 games is 24 | minutes 30 vs 19 this season; teammates out: Durant, VanVleet (~63 min a game) |
| HOU @ GSW | player points | Reed Sheppard projected 16.8 pts vs DraftKings line 11.5 | minutes 30 vs 19 this season; scoring 0.56/min vs 0.47 this season, 0.52 last season; teammates out: Durant, VanVleet (~63 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trae Young PA over 34.5 (35+) | WAS @ TOR | draftkings | 3.99 | 3.72 | 2.72 | 36.8% | 23.4% | 26.9% | +7.1% | +46.9% | 0.6% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trae Young AST over 15.5 (16+) | WAS @ TOR | draftkings | 25.00 | 19.42 | 10.81 | 9.2% | 3.7% | 5.1% | +28.7% | +131.2% | 0.3% |
| Trae Young AST over 13.5 (14+) | WAS @ TOR | draftkings | 11.80 | 9.38 | 5.37 | 18.6% | 7.9% | 10.7% | +25.8% | +119.8% | 0.6% |
| Trae Young PA over 44.5 (45+) | WAS @ TOR | draftkings | 18.00 | 14.43 | 8.36 | 12.0% | 5.2% | 6.9% | +24.7% | +115.3% | 0.4% |
| Alex Sarr AST over 3.5 (4+) | WAS @ TOR | draftkings | 9.20 | 7.53 | 4.47 | 22.4% | 10.2% | 13.3% | +22.2% | +105.8% | 0.7% |
| Trae Young PA over 39.5 (40+) | WAS @ TOR | draftkings | 8.60 | 7.31 | 4.57 | 21.9% | 10.9% | 13.7% | +17.7% | +88.1% | 0.6% |
| Derik Queen REB over 11.5 (12+) | NOP @ DET | draftkings | 10.70 | 9.15 | 5.78 | 17.3% | 8.7% | 10.9% | +16.9% | +85.1% | 0.4% |
| Devin Booker PA over 54.5 (55+) | PHI @ PHX | draftkings | 22.00 | 18.90 | 12.00 | 8.3% | 4.2% | 5.3% | +16.5% | +83.4% | 0.2% |
| Devin Booker PTS over 49.5 (50+) | PHI @ PHX | draftkings | 26.00 | 22.42 | 14.31 | 7.0% | 3.6% | 4.5% | +16.1% | +81.8% | 0.2% |
| Devin Booker PA over 49.5 (50+) | PHI @ PHX | draftkings | 12.20 | 10.66 | 6.95 | 14.4% | 7.7% | 9.4% | +14.5% | +75.6% | 0.3% |
| Devin Booker PTS over 44.5 (45+) | PHI @ PHX | draftkings | 14.00 | 12.24 | 8.00 | 12.5% | 6.7% | 8.2% | +14.3% | +75.0% | 0.3% |
| Trae Young PTS over 34.5 (35+) | WAS @ TOR | draftkings | 19.00 | 16.69 | 10.97 | 9.1% | 4.9% | 6.0% | +13.9% | +73.2% | 0.2% |
| Derik Queen REB over 13.5 (14+) | NOP @ DET | draftkings | 20.60 | 18.38 | 12.42 | 8.1% | 4.5% | 5.4% | +12.0% | +65.9% | 0.1% |
| AJ Dybantsa AST over 7.5 (8+) | WAS @ TOR | draftkings | 22.00 | 19.88 | 13.67 | 7.3% | 4.2% | 5.0% | +10.7% | +60.9% | 0.1% |
| AJ Dybantsa AST over 5.5 (6+) | WAS @ TOR | draftkings | 6.60 | 5.97 | 4.11 | 24.3% | 14.2% | 16.8% | +10.6% | +60.6% | 0.5% |
| Zion Williamson AST over 5.5 (6+) | NOP @ DET | draftkings | 10.80 | 9.89 | 6.98 | 14.3% | 8.6% | 10.1% | +9.2% | +54.8% | 0.2% |
| Trae Young PTS over 29.5 (30+) | WAS @ TOR | draftkings | 8.10 | 7.51 | 5.41 | 18.5% | 11.5% | 13.3% | +7.8% | +49.6% | 0.3% |
| Derik Queen AST over 5.5 (6+) | NOP @ DET | draftkings | 15.60 | 14.47 | 10.44 | 9.6% | 6.0% | 6.9% | +7.8% | +49.5% | 0.1% |
| AJ Dybantsa PRA over 44.5 (45+) | WAS @ TOR | draftkings | 12.00 | 11.19 | 8.14 | 12.3% | 7.8% | 8.9% | +7.3% | +47.4% | 0.2% |
| CHI to win | BOS @ CHI | sportsbet | 5.60 | 5.24 | 3.41 | 29.4% | 19.1% | 19.1% | +6.9% | +64.4% | 0.4% |
| Devin Booker PA over 44.5 (45+) | PHI @ PHX | draftkings | 5.97 | 5.61 | 4.14 | 24.2% | 15.7% | 17.8% | +6.5% | +44.3% | 0.3% |
| Alex Sarr PA over 29.5 (30+) | WAS @ TOR | draftkings | 19.20 | 18.05 | 13.33 | 7.5% | 4.9% | 5.5% | +6.4% | +44.0% | 0.1% |
| Jakob Poeltl PA over 24.5 (25+) | WAS @ TOR | draftkings | 10.60 | 9.97 | 7.37 | 13.6% | 8.8% | 10.0% | +6.3% | +43.8% | 0.2% |
| Alex Sarr PA over 24.5 (25+) | WAS @ TOR | draftkings | 7.60 | 7.15 | 5.30 | 18.9% | 12.3% | 14.0% | +6.2% | +43.3% | 0.2% |
| Brice Sensabaugh PTS over 19.5 (20+) | NYK @ UTA | draftkings | 20.00 | 18.98 | 14.30 | 7.0% | 4.7% | 5.3% | +5.3% | +39.9% | 0.1% |
| Derik Queen AST over 3.5 (4+) | NOP @ DET | draftkings | 4.23 | 4.03 | 3.05 | 32.8% | 22.1% | 24.8% | +5.1% | +38.8% | 0.4% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| HOU to win | HOU @ GSW | draftkings | 1.57 | Alperen Sengun | 43.5% | 57.6% | +12.2% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Derik Queen REB over 7.5 (8+) | NOP @ DET | draftkings | 2.83 | 2.61 | 1.86 | 53.8% | 33.0% | 38.3% | +8.5% | +52.3% | 1.2% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| NOP @ DET | Thu 31 Dec 11:00 | 105.6–114.5 | NOP 27% | 3.77 / 1.36 | DET -8.5 | 219.5 | DET -10.5 covers 45%; o216.5 57% |
| WAS @ TOR | Thu 31 Dec 11:30 | 104.4–112.0 | WAS 29% | 3.40 / 1.42 | TOR -7.5 | 216.5 | TOR -7.5 covers 51%; o217.5 48% |
| BOS @ CHI | Thu 31 Dec 12:00 | 118.2–110.6 | BOS 71% | 1.42 / 3.41 | CHI +7.5 | 228.5 | CHI +12.5 covers 64%; o225.5 57% |
| PHI @ PHX | Thu 31 Dec 13:00 | 107.7–112.8 | PHI 36% | 2.79 / 1.56 | PHX -5.5 | 220.5 | PHX -4.5 covers 52%; o221.5 47% |
| NYK @ UTA | Thu 31 Dec 13:00 | 117.5–110.1 | NYK 70% | 1.43 / 3.31 | UTA +7.5 | 227.5 | UTA +5.5 covers 44%; o224.5 56% |
| HOU @ GSW | Thu 31 Dec 14:00 | 108.4–110.8 | HOU 43% | 2.30 / 1.77 | GSW -2.5 | 219.5 | GSW +4.5 covers 68%; o219.5 49% |

### NOP @ DET
Out: John Collins (DET), Cade Cunningham (DET), Taurean Prince (DET), Saddiq Bey (NOP), Jaron Pierre Jr. (NOP), Michael Porter Jr. (NOP)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Derik Queen AST over 2.5 (3+) | NOP @ DET | draftkings | 2.35 | 2.31 | 1.88 | 53.2% | 39.9% | 43.3% | +1.7% | +24.9% | 0.3% |
| Derik Queen PTS over 9.5 (10+) | NOP @ DET | draftkings | 1.93 | 1.92 | 1.59 | 62.7% | 48.3% | 52.0% | +0.6% | +21.3% | 0.2% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 105.6–114.5 | NOP 27% | 3.77 / 1.36 | DET -8.5 | 219.5 | DET -10.5 covers 45%; o216.5 57% |
| Expected (weighted by chance each plays) | 105.1–115.9 | NOP 22% | 4.62 / 1.28 | DET -10.5 | 220.5 | DET -10.5 covers 51%; o216.5 59% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tolu Smith (DET) | Questionable | 55% | 15.5 | 5.7 | 5.8 | 0.9 | 0.0 | 0.4 | 0.8 | 0.8 | 12.4 | small |
| Jalen Duren (DET) | Questionable | 55% | 19.0 | 11.5 | 6.9 | 1.6 | 0.1 | 0.5 | 1.0 | 1.4 | 20.0 | small |

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson | 98% | 35.9<br><sub>40,29,-,39,30</sub> | 23.3<br><sub>17,8,-,29,12</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 6.1<br><sub>4,3,-,4,3</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.4<br><sub>3,0,-,4,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.5<br><sub>1,0,-,1,0</sub> |  | 1.4 | 0.8 | 3.1 | 32.8 |
| Jeremiah Fears | 99% | 34.2<br><sub>37,36,39,32,29</sub> | 17.2<br><sub>12,16,24,15,14</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>3,3,5,5,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.2<br><sub>2,5,6,4,6</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>2,0,2,0,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.5 | 0.6 | 3.1 | 27.1 |
| Jalen Green | 99% | 30.9<br><sub>32,34,35,19,27</sub> | 16.8<br><sub>15,16,19,11,14</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>5,4,0,1,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>5,5,1,0,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>3,2,2,1,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.4 | 2.5 | 23.7 |
| Derik Queen | 99% | 25.9<br><sub>24,16,25,15,20</sub> | 12.2<br><sub>8,2,7,8,6</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 8.3<br><sub>10,4,6,5,9</sub> | 5.5<br><sub>o 60% · u 40%</sub> | 2.9<br><sub>1,3,3,2,5</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.4<br><sub>0,0,1,0,0</sub> |  | 1.1 | 1.2 | 2.5 | 23.4 |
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
| Daniss Jenkins | 99% | 32.3<br><sub>31,36,21,37,29</sub> | 16.7<br><sub>23,21,10,9,9</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>1,5,4,4,0</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 5.3<br><sub>4,6,4,13,5</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>4,5,2,0,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.3 | 2.1 | 25.6 |
| Ausar Thompson | 99% | 31.2<br><sub>30,31,23,24,37</sub> | 13.4<br><sub>12,12,7,12,10</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 9.1<br><sub>8,5,8,3,15</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 6.1<br><sub>7,13,2,5,9</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 0.1<br><sub>0,0,1,0,0</sub> |  | 1.8 | 1.4 | 1.9 | 28.6 |
| Duncan Robinson | 99% | 31.2<br><sub>34,33,22,31,31</sub> | 15.8<br><sub>15,22,8,16,12</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>3,5,1,2,4</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>6,2,5,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>5,5,2,4,4</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.3 | 1.1 | 21.6 |
| Isaiah Joe | 99% | 30.2<br><sub>27,30,24,32,32</sub> | 16.5<br><sub>6,14,17,28,13</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>4,0,1,0,5</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>1,8,2,3,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.1<br><sub>0,4,2,7,1</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.3 | 1.3 | 22.7 |
| Kevin Huerter | 99% | 29.1<br><sub>29,25,25,29,32</sub> | 13.2<br><sub>15,8,12,7,19</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 3.8<br><sub>2,3,5,1,6</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 3.8<br><sub>6,2,7,3,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>3,0,2,1,4</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.7 | 1.4 | 20.7 |
| Paul Reed | 93% | 25.2<br><sub>18,21,16,21,26</sub> | 13.1<br><sub>4,12,10,8,15</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 8.4<br><sub>5,8,7,5,11</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>1,2,0,3,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.3<br><sub>0,0,0,0,1</sub> |  | 1.4 | 1.4 | 1.4 | 23.6 |
| Ronald Holland II | 99% | 20.4<br><sub>18,12,15,23,17</sub> | 9.7<br><sub>7,9,7,16,15</sub> |  | 4.5<br><sub>4,2,1,8,2</sub> |  | 1.6<br><sub>2,1,0,1,0</sub> |  | 0.7<br><sub>1,1,0,1,0</sub> |  | 1.0 | 0.6 | 1.0 | 15.8 |
| Ebuka Okorie | 91% | 14.0<br><sub>16,12,20,13,18</sub> | 7.0<br><sub>14,6,14,8,5</sub> |  | 1.2<br><sub>0,0,4,0,2</sub> |  | 1.3<br><sub>1,1,1,0,4</sub> |  | 0.5<br><sub>2,0,0,0,1</sub> |  | 0.6 | 0.1 | 0.8 | 9.5 |
| Javonte Green | 99% | 13.6<br><sub>7,9,21,7,5</sub> | 5.3<br><sub>3,6,0,3,2</sub> |  | 2.2<br><sub>0,0,1,0,0</sub> |  | 0.5<br><sub>0,1,0,0,1</sub> |  | 0.7<br><sub>0,2,0,0,0</sub> |  | 0.7 | 0.3 | 0.3 | 8.0 |
| Elijah Harkless | 48% | 10.9<br><sub>-,-,13,-,-</sub> | 3.8<br><sub>-,-,4,-,-</sub> |  | 1.4<br><sub>-,-,0,-,-</sub> |  | 2.4<br><sub>-,-,2,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.2 | 0.8 | 7.5 |
| Chaz Lanier | 58% | 9.4<br><sub>-,-,8,-,5</sub> | 3.6<br><sub>-,-,0,-,0</sub> |  | 0.8<br><sub>-,-,0,-,1</sub> |  | 0.5<br><sub>-,-,0,-,0</sub> |  | 0.5<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.1 | 0.2 | 4.9 |
| Isaac Jones | 48% | 8.7<br><sub>-,-,-,-,9</sub> | 2.9<br><sub>-,-,-,-,4</sub> |  | 2.5<br><sub>-,-,-,-,2</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.6 | 0.4 | 5.8 |

</details>


### WAS @ TOR
Out: Scottie Barnes (TOR), Trayce Jackson-Davis (TOR), Kawhi Leonard (TOR), Justin Champagnie (WAS), Kyshawn George (WAS), Draymond Green (WAS), Moses Moody (WAS), Kristaps Porzingis (WAS), Will Riley (WAS), Tristan Vukcevic (WAS), Jamir Watkins (WAS)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Dybantsa AST over 3.5 (4+) | WAS @ TOR | draftkings | 2.17 | 2.14 | 1.75 | 57.0% | 43.2% | 46.7% | +1.4% | +23.8% | 0.3% |
| Alex Sarr PA over 15.5 (16+) | WAS @ TOR | draftkings | 1.91 | 1.90 | 1.62 | 61.8% | 49.5% | 52.6% | +0.5% | +17.9% | 0.1% |
| Trae Young PRA over 30.5 (31+) | WAS @ TOR | draftkings | 1.83 | 1.83 | 1.55 | 64.6% | 51.4% | 54.8% | +0.4% | +18.5% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 104.4–112.0 | WAS 29% | 3.40 / 1.42 | TOR -7.5 | 216.5 | TOR -7.5 covers 51%; o217.5 48% |
| Expected (weighted by chance each plays) | 104.2–113.1 | WAS 26% | 3.78 / 1.36 | TOR -8.5 | 217.5 | TOR -7.5 covers 54%; o217.5 50% |
| if Immanuel Quickley plays | 104.6–115.1 | WAS 23% | 4.40 / 1.29 | TOR -10.5 | 219.5 | TOR -7.5 covers 58%; o217.5 54% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Felix Okpara (WAS) | Day-To-Day | 70% | 11.9 | 3.4 | 2.6 | 0.7 | 0.1 | 0.4 | 0.4 | 0.6 | 6.7 | small |
| Immanuel Quickley (TOR) | Doubtful | 20% | 31.2 | 20.2 | 3.9 | 7.9 | 2.5 | 1.2 | 0.1 | 1.8 | 32.0 | full tables below |
| Kevin McCullar Jr. (TOR) | Day-To-Day | 70% | 8.9 | 3.1 | 1.6 | 1.1 | 0.2 | 0.5 | 0.1 | 0.5 | 5.7 | small |

<details><summary>WAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Dybantsa | 99% | 38.1<br><sub>37,35,33,34,32</sub> | 21.8<br><sub>10,23,18,25,12</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 7.0<br><sub>9,6,5,3,4</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>6,5,4,5,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>0,1,1,0,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.7 | 3.5 | 32.9 |
| Trae Young | 99% | 36.7<br><sub>37,34,33,34,34</sub> | 22.2<br><sub>21,12,19,13,24</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>3,4,3,5,5</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 10.1<br><sub>9,11,6,10,13</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 2.6<br><sub>5,1,2,1,5</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.2 | 4.4 | 35.4 |
| Alex Sarr | 99% | 32.4<br><sub>28,27,31,32,31</sub> | 16.2<br><sub>11,12,9,24,6</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 7.5<br><sub>9,5,4,10,4</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>2,1,2,0,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>2,2,3,4,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 2.3 | 1.8 | 26.1 |
| Bilal Coulibaly | 99% | 27.3<br><sub>17,26,25,19,20</sub> | 9.2<br><sub>2,8,15,0,2</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>2,2,6,1,1</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>1,0,2,4,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.0<br><sub>0,1,3,0,0</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.2 | 0.8 | 1.5 | 14.9 |
| Tre Johnson | 99% | 27.1<br><sub>-,13,24,23,18</sub> | 12.5<br><sub>-,3,15,13,7</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>-,2,3,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>-,0,3,2,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>-,1,3,3,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.6 | 0.1 | 1.6 | 16.8 |
| Bub Carrington | 88% | 25.1<br><sub>15,4,6,23,26</sub> | 9.5<br><sub>8,0,0,9,14</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>2,1,1,2,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>0,0,0,5,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>2,0,0,3,4</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.6 | 0.2 | 1.8 | 15.4 |
| Khris Middleton | 63% | 20.2<br><sub>13,6,9,-,-</sub> | 7.3<br><sub>2,0,0,-,-</sub> | 4.5 · –<br><sub>o 57% · u 43%</sub> | 3.1<br><sub>3,1,1,-,-</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>0,0,0,-,-</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>0,0,0,-,-</sub> | 0.5<br><sub>o 48% · u 52%</sub> | 0.7 | 0.2 | 1.6 | 12.2 |
| John Ukomadu | 52% | 19.7<br><sub>-,-,-,17,14</sub> | 7.8<br><sub>-,-,-,7,8</sub> |  | 6.1<br><sub>-,-,-,6,9</sub> |  | 1.2<br><sub>-,-,-,1,1</sub> |  | 0.8<br><sub>-,-,-,0,2</sub> |  | 1.1 | 0.6 | 1.4 | 15.2 |
| Deandre Ayton | 52% | 18.7<br><sub>-,-,17,15,-</sub> | 6.1<br><sub>-,-,4,8,-</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 6.1<br><sub>-,-,5,5,-</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 0.9<br><sub>-,-,1,2,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.7 | 0.8 | 13.1 |
| Anthony Gill | 16% | 14.8<br><sub>-,-,-,-,-</sub> | 5.4<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.3 | 0.8 | 8.7 |
| Tre Mann | 52% | 14.2<br><sub>3,-,-,-,9</sub> | 4.8<br><sub>3,-,-,-,3</sub> |  | 1.7<br><sub>0,-,-,-,1</sub> |  | 1.5<br><sub>0,-,-,-,1</sub> |  | 0.6<br><sub>1,-,-,-,1</sub> |  | 0.6 | 0.1 | 0.8 | 8.1 |

</details>

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett | 99% | 35.2<br><sub>36,33,29,38,36</sub> | 25.5<br><sub>16,9,19,28,27</sub> | 23.5 · –<br><sub>o 51% · u 49%</sub> | 6.3<br><sub>9,5,3,9,4</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 5.5<br><sub>4,3,3,5,5</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>0,1,2,1,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.3 | 3.2 | 37.3 |
| Ja'Kobe Walter | 99% | 31.2<br><sub>32,31,21,37,21</sub> | 12.8<br><sub>17,5,5,5,9</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>3,5,0,1,1</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>2,2,0,3,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.0<br><sub>3,1,1,1,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.3 | 0.2 | 1.1 | 19.1 |
| Collin Murray-Boyles | 91% | 29.8<br><sub>31,35,25,27,30</sub> | 16.0<br><sub>20,22,14,12,14</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 7.5<br><sub>8,11,6,9,13</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.4<br><sub>6,4,4,2,2</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 0.6<br><sub>0,1,1,1,0</sub> | 0.5<br><sub>o 46% · u 54%</sub> | 2.2 | 1.5 | 2.1 | 26.9 |
| Jamal Shead | 99% | 27.2<br><sub>27,33,23,17,25</sub> | 10.1<br><sub>11,8,14,0,2</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>0,5,2,2,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 7.2<br><sub>5,4,4,4,5</sub> | 8.5<br><sub>o 43% · u 57%</sub> | 0.9<br><sub>1,0,1,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.1 | 0.2 | 2.0 | 19.6 |
| Jakob Poeltl | 99% | 27.2<br><sub>-,-,-,24,29</sub> | 14.4<br><sub>-,-,-,5,20</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 9.0<br><sub>-,-,-,9,9</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>-,-,-,0,4</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 0.0<br><sub>-,-,-,0,0</sub> |  | 1.1 | 1.1 | 1.6 | 25.9 |
| Allen Graves | 99% | 26.0<br><sub>30,24,29,29,18</sub> | 7.8<br><sub>4,2,3,9,2</sub> | 8.5 · –<br><sub>o 43% · u 57%</sub> | 5.6<br><sub>6,4,8,7,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.1<br><sub>1,0,1,0,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.8<br><sub>0,0,0,1,0</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.4 | 0.8 | 14.5 |
| Jamison Battle | 67% | 24.8<br><sub>22,24,-,-,22</sub> | 11.9<br><sub>10,11,-,-,5</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 4.3<br><sub>6,3,-,-,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.0<br><sub>1,0,-,-,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 2.1<br><sub>2,3,-,-,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.6 | 0.1 | 0.8 | 17.2 |
| Alijah Martin | 97% | 19.1<br><sub>15,16,22,15,17</sub> | 7.0<br><sub>6,3,11,0,6</sub> |  | 3.0<br><sub>5,4,3,1,2</sub> |  | 1.4<br><sub>1,0,1,1,1</sub> |  | 0.8<br><sub>1,1,2,0,2</sub> |  | 0.8 | 0.1 | 1.0 | 11.4 |
| Tyreke Key | 47% | 14.2<br><sub>-,-,18,-,-</sub> | 4.0<br><sub>-,-,3,-,-</sub> |  | 1.8<br><sub>-,-,2,-,-</sub> |  | 1.1<br><sub>-,-,1,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.8 | 0.2 | 0.9 | 6.9 |
| Malachi Smith | 91% | 12.4<br><sub>6,4,15,11,3</sub> | 4.0<br><sub>0,0,3,4,0</sub> |  | 1.6<br><sub>0,0,2,0,0</sub> |  | 1.6<br><sub>0,0,4,1,0</sub> |  | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.5 | 0.1 | 0.5 | 7.3 |
| Nate Bittle | 82% | 11.0<br><sub>12,4,25,7,5</sub> | 4.3<br><sub>6,2,20,4,0</sub> |  | 2.5<br><sub>4,3,2,2,1</sub> |  | 0.6<br><sub>1,0,1,0,0</sub> |  | 0.5<br><sub>0,0,6,0,0</sub> |  | 0.3 | 0.7 | 0.5 | 7.4 |
| Kyle Anderson | 58% | 10.1<br><sub>-,-,12,-,3</sub> | 2.9<br><sub>-,-,0,-,0</sub> |  | 1.8<br><sub>-,-,1,-,0</sub> |  | 1.9<br><sub>-,-,2,-,0</sub> |  | 0.0<br><sub>-,-,0,-,0</sub> |  | 0.5 | 0.3 | 0.5 | 6.6 |
| Jaden Bradley | 58% | 9.1<br><sub>-,-,-,-,3</sub> | 3.0<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 5.7 |

</details>

<details><summary>if Immanuel Quickley plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett (TOR) | 99% | 32.5<br><sub>36,33,29,38,36</sub> | 22.3<br><sub>16,9,19,28,27</sub> | 23.5 · –<br><sub>o 51% · u 49%</sub> | 5.8<br><sub>9,5,3,9,4</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 4.7<br><sub>4,3,3,5,5</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>0,1,2,1,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.3 | 2.5 | 32.8 |
| Immanuel Quickley (TOR) | 100% | 31.2<br><sub>29,35,21,35,30</sub> | 20.2<br><sub>18,40,12,17,23</sub> |  | 3.9<br><sub>1,3,4,5,4</sub> |  | 7.9<br><sub>7,6,4,6,10</sub> |  | 2.5<br><sub>4,4,2,0,3</sub> |  | 1.2 | 0.1 | 1.8 | 32.0 |
| Ja'Kobe Walter (TOR) | 99% | 28.1<br><sub>32,31,21,37,21</sub> | 10.4<br><sub>17,5,5,5,9</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>3,5,0,1,1</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>2,2,0,3,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.7<br><sub>3,1,1,1,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.2 | 0.9 | 16.0 |
| Collin Murray-Boyles (TOR) | 91% | 27.1<br><sub>31,35,25,27,30</sub> | 13.9<br><sub>20,22,14,12,14</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 6.8<br><sub>8,11,6,9,13</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>6,4,4,2,2</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 0.6<br><sub>0,1,1,1,0</sub> | 0.5<br><sub>o 46% · u 54%</sub> | 2.0 | 1.4 | 1.8 | 23.7 |
| Jakob Poeltl (TOR) | 99% | 25.5<br><sub>-,-,-,24,29</sub> | 13.3<br><sub>-,-,-,5,20</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 8.3<br><sub>-,-,-,9,9</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>-,-,-,0,4</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 0.0<br><sub>-,-,-,0,0</sub> |  | 1.0 | 1.0 | 1.3 | 23.9 |
| Jamal Shead (TOR) | 99% | 23.1<br><sub>27,33,23,17,25</sub> | 7.9<br><sub>11,8,14,0,2</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>0,5,2,2,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 6.2<br><sub>5,4,4,4,5</sub> | 8.5<br><sub>o 43% · u 57%</sub> | 0.7<br><sub>1,0,1,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.0 | 0.2 | 1.6 | 16.1 |
| Jamison Battle (TOR) | 67% | 22.4<br><sub>22,24,-,-,22</sub> | 10.6<br><sub>10,11,-,-,5</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 4.0<br><sub>6,3,-,-,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 0.9<br><sub>1,0,-,-,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 1.8<br><sub>2,3,-,-,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.6 | 0.1 | 0.7 | 15.5 |
| Allen Graves (TOR) | 99% | 21.6<br><sub>30,24,29,29,18</sub> | 6.5<br><sub>4,2,3,9,2</sub> | 8.5 · –<br><sub>o 43% · u 57%</sub> | 4.6<br><sub>6,4,8,7,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 0.9<br><sub>1,0,1,0,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.6<br><sub>0,0,0,1,0</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.3 | 0.7 | 12.1 |
| Alijah Martin (TOR) | 97% | 15.6<br><sub>15,16,22,15,17</sub> | 6.0<br><sub>6,3,11,0,6</sub> |  | 2.5<br><sub>5,4,3,1,2</sub> |  | 1.1<br><sub>1,0,1,1,1</sub> |  | 0.6<br><sub>1,1,2,0,2</sub> |  | 0.7 | 0.1 | 0.8 | 9.6 |
| Tyreke Key (TOR) | 47% | 10.9<br><sub>-,-,18,-,-</sub> | 3.0<br><sub>-,-,3,-,-</sub> |  | 1.5<br><sub>-,-,2,-,-</sub> |  | 0.8<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.8 | 0.2 | 0.7 | 5.3 |
| Malachi Smith (TOR) | 91% | 9.4<br><sub>6,4,15,11,3</sub> | 3.2<br><sub>0,0,3,4,0</sub> |  | 1.2<br><sub>0,0,2,0,0</sub> |  | 1.3<br><sub>0,0,4,1,0</sub> |  | 0.2<br><sub>0,0,1,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 5.8 |
| Nate Bittle (TOR) | 82% | 9.0<br><sub>12,4,25,7,5</sub> | 3.7<br><sub>6,2,20,4,0</sub> |  | 2.1<br><sub>4,3,2,2,1</sub> |  | 0.6<br><sub>1,0,1,0,0</sub> |  | 0.4<br><sub>0,0,6,0,0</sub> |  | 0.3 | 0.5 | 0.4 | 6.4 |
| Kyle Anderson (TOR) | 58% | 7.6<br><sub>-,-,12,-,3</sub> | 2.5<br><sub>-,-,0,-,0</sub> |  | 1.5<br><sub>-,-,1,-,0</sub> |  | 1.4<br><sub>-,-,2,-,0</sub> |  | 0.0<br><sub>-,-,0,-,0</sub> |  | 0.4 | 0.2 | 0.4 | 5.4 |
| Jaden Bradley (TOR) | 58% | 6.4<br><sub>-,-,-,-,3</sub> | 2.2<br><sub>-,-,-,-,0</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 4.1 |
| AJ Dybantsa (WAS) | 99% | 38.2<br><sub>37,35,33,34,32</sub> | 21.8<br><sub>10,23,18,25,12</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 7.0<br><sub>9,6,5,3,4</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>6,5,4,5,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>0,1,1,0,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.7 | 3.5 | 32.9 |
| Trae Young (WAS) | 99% | 36.6<br><sub>37,34,33,34,34</sub> | 22.1<br><sub>21,12,19,13,24</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>3,4,3,5,5</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 10.1<br><sub>9,11,6,10,13</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 2.6<br><sub>5,1,2,1,5</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.2 | 4.4 | 35.3 |
| Alex Sarr (WAS) | 99% | 32.5<br><sub>28,27,31,32,31</sub> | 16.2<br><sub>11,12,9,24,6</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 7.5<br><sub>9,5,4,10,4</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>2,1,2,0,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>2,2,3,4,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 2.2 | 1.8 | 26.1 |
| Bilal Coulibaly (WAS) | 99% | 27.3<br><sub>17,26,25,19,20</sub> | 9.2<br><sub>2,8,15,0,2</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>2,2,6,1,1</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>1,0,2,4,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.0<br><sub>0,1,3,0,0</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.2 | 0.8 | 1.5 | 14.9 |
| Tre Johnson (WAS) | 99% | 27.1<br><sub>-,13,24,23,18</sub> | 12.5<br><sub>-,3,15,13,7</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>-,2,3,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>-,0,3,2,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>-,1,3,3,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.6 | 0.1 | 1.6 | 16.7 |
| Bub Carrington (WAS) | 88% | 25.1<br><sub>15,4,6,23,26</sub> | 9.4<br><sub>8,0,0,9,14</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>2,1,1,2,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>0,0,0,5,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>2,0,0,3,4</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.6 | 0.2 | 1.8 | 15.4 |
| Khris Middleton (WAS) | 63% | 20.2<br><sub>13,6,9,-,-</sub> | 7.3<br><sub>2,0,0,-,-</sub> | 4.5 · –<br><sub>o 57% · u 43%</sub> | 3.1<br><sub>3,1,1,-,-</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>0,0,0,-,-</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>0,0,0,-,-</sub> | 0.5<br><sub>o 48% · u 52%</sub> | 0.7 | 0.2 | 1.5 | 12.2 |
| John Ukomadu (WAS) | 52% | 19.7<br><sub>-,-,-,17,14</sub> | 7.9<br><sub>-,-,-,7,8</sub> |  | 6.0<br><sub>-,-,-,6,9</sub> |  | 1.3<br><sub>-,-,-,1,1</sub> |  | 0.8<br><sub>-,-,-,0,2</sub> |  | 1.1 | 0.6 | 1.4 | 15.2 |
| Deandre Ayton (WAS) | 52% | 18.6<br><sub>-,-,17,15,-</sub> | 6.2<br><sub>-,-,4,8,-</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 6.0<br><sub>-,-,5,5,-</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 0.9<br><sub>-,-,1,2,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.7 | 0.8 | 13.1 |
| Anthony Gill (WAS) | 16% | 14.6<br><sub>-,-,-,-,-</sub> | 5.2<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.8 | 8.6 |
| Tre Mann (WAS) | 52% | 14.2<br><sub>3,-,-,-,9</sub> | 4.8<br><sub>3,-,-,-,3</sub> |  | 1.7<br><sub>0,-,-,-,1</sub> |  | 1.5<br><sub>0,-,-,-,1</sub> |  | 0.6<br><sub>1,-,-,-,1</sub> |  | 0.6 | 0.1 | 0.8 | 8.0 |

</details>


### BOS @ CHI
Out: Tobe Awaka (CHI), Jaylin Sellers (CHI), Jalen Smith (CHI), Dailyn Swain (CHI), Devin Carter (BOS)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nic Claxton RA under 8.5 | BOS @ CHI | draftkings | 2.07 | 2.05 | 1.69 | 59.1% | 45.1% | 48.7% | +0.9% | +22.3% | 0.2% |
| Neemias Queta PTS under 11.5 | BOS @ CHI | draftkings | 2.03 | 2.02 | 1.67 | 59.8% | 46.0% | 49.6% | +0.6% | +21.4% | 0.1% |
| Payton Pritchard PRA under 23.5 | BOS @ CHI | draftkings | 1.85 | 1.84 | 1.53 | 65.3% | 50.6% | 54.4% | +0.4% | +20.6% | 0.1% |
| Neemias Queta PA under 14.5 | BOS @ CHI | draftkings | 1.84 | 1.84 | 1.54 | 64.9% | 50.8% | 54.4% | +0.1% | +19.5% | 0.0% |
| Payton Pritchard PR under 18.5 | BOS @ CHI | draftkings | 1.91 | 1.91 | 1.60 | 62.5% | 48.9% | 52.4% | +0.1% | +19.4% | 0.0% |

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 33.5<br><sub>30,36,41,30,34</sub> | 27.1<br><sub>35,35,26,30,22</sub> | 26.5 · –<br><sub>o 49% · u 51%</sub> | 7.6<br><sub>6,9,6,4,4</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 6.4<br><sub>11,4,4,9,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>7,4,2,5,2</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.5 | 3.0 | 41.1 |
| Paul George | 91% | 29.5<br><sub>22,32,43,25,35</sub> | 17.4<br><sub>23,30,21,6,20</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>1,4,3,3,8</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>1,2,1,2,6</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>5,6,3,2,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.7 | 0.4 | 1.9 | 25.3 |
| Derrick White | 98% | 29.5<br><sub>27,36,38,23,33</sub> | 13.7<br><sub>11,16,15,20,12</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>6,5,9,6,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>5,7,6,2,7</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>3,3,1,2,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.8 | 1.2 | 22.1 |
| Payton Pritchard | 91% | 28.1<br><sub>31,31,30,27,34</sub> | 14.2<br><sub>16,12,11,19,28</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>2,2,4,2,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 4.2<br><sub>6,4,2,6,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>2,2,1,3,7</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.1 | 1.2 | 21.2 |
| Neemias Queta | 99% | 22.8<br><sub>12,-,27,28,23</sub> | 10.9<br><sub>2,-,17,15,16</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 8.0<br><sub>5,-,16,9,7</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>3,-,2,3,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.3<br><sub>0,-,3,1,0</sub> | 0.5<br><sub>o 28% · u 72%</sub> | 0.6 | 1.1 | 1.3 | 20.8 |
| Baylor Scheierman | 91% | 19.0<br><sub>-,18,28,16,16</sub> | 7.1<br><sub>-,2,6,13,7</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 4.1<br><sub>-,9,4,4,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>-,1,1,1,4</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>-,0,2,3,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.1 | 0.7 | 13.0 |
| Mitchell Robinson | 99% | 18.9<br><sub>18,26,24,14,20</sub> | 5.4<br><sub>4,12,4,0,10</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 7.3<br><sub>7,11,11,6,6</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 0.8<br><sub>0,4,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.0 | 0.7 | 13.4 |
| Sam Hauser | 99% | 18.1<br><sub>24,13,16,15,17</sub> | 6.5<br><sub>14,3,0,3,6</sub> |  | 2.6<br><sub>3,0,2,1,2</sub> |  | 1.1<br><sub>1,4,2,0,1</sub> |  | 1.2<br><sub>3,1,0,1,2</sub> |  | 0.5 | 0.2 | 0.3 | 10.1 |
| Jordan Walsh | 96% | 15.1<br><sub>17,19,15,19,18</sub> | 5.5<br><sub>8,2,7,10,8</sub> |  | 3.1<br><sub>1,4,6,7,3</sub> |  | 0.7<br><sub>1,1,2,1,1</sub> |  | 0.7<br><sub>2,0,1,2,2</sub> |  | 0.6 | 0.3 | 0.3 | 9.3 |
| Luka Garza | 71% | 10.1<br><sub>18,20,-,7,5</sub> | 5.0<br><sub>10,6,-,10,3</sub> |  | 2.3<br><sub>5,3,-,5,1</sub> |  | 0.9<br><sub>5,0,-,1,1</sub> |  | 0.5<br><sub>2,2,-,1,1</sub> |  | 0.2 | 0.3 | 0.4 | 8.1 |
| Hugo Gonzalez | 96% | 9.2<br><sub>29,9,4,12,5</sub> | 2.9<br><sub>15,0,0,3,2</sub> |  | 1.9<br><sub>3,5,0,0,1</sub> |  | 0.5<br><sub>2,0,0,0,0</sub> |  | 0.2<br><sub>2,0,0,1,0</sub> |  | 0.4 | 0.2 | 0.3 | 5.3 |
| Mike Conley | 48% | 8.8<br><sub>-,-,-,7,-</sub> | 3.1<br><sub>-,-,-,0,-</sub> |  | 1.0<br><sub>-,-,-,1,-</sub> |  | 1.9<br><sub>-,-,-,2,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.1 | 0.4 | 5.9 |
| Ron Harper Jr. | 52% | 6.9<br><sub>12,-,-,7,-</sub> | 2.7<br><sub>6,-,-,0,-</sub> |  | 0.9<br><sub>1,-,-,1,-</sub> |  | 0.4<br><sub>0,-,-,1,-</sub> |  | 0.3<br><sub>2,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.0 |
| Chris Cenac Jr. | 38% | 6.0<br><sub>-,-,-,5,-</sub> | 2.6<br><sub>-,-,-,2,-</sub> |  | 1.8<br><sub>-,-,-,2,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.8 |
| Dillon Mitchell | 52% | 6.0<br><sub>-,-,-,7,-</sub> | 5.0<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,3,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.1 | 0.1 | 0.4 | 6.8 |
| Amari Williams | 35% | 5.2<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 3.5 |

</details>

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Norman Powell | 99% | 29.0<br><sub>26,36,23,31,27</sub> | 18.4<br><sub>16,40,12,21,17</sub> | 19.5 · –<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>4,2,0,1,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>0,3,4,0,0</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.0<br><sub>2,3,2,1,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.8 | 0.2 | 1.9 | 22.9 |
| Josh Giddey | 99% | 28.9<br><sub>24,35,23,32,30</sub> | 11.5<br><sub>2,14,5,11,15</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 6.9<br><sub>4,10,7,8,11</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 8.0<br><sub>6,14,7,9,12</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>0,2,1,0,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.4 | 2.5 | 26.4 |
| Matas Buzelis | 99% | 27.8<br><sub>25,31,22,27,32</sub> | 14.2<br><sub>19,14,12,15,14</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>3,8,4,7,10</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>0,4,2,6,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.9<br><sub>3,2,2,1,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.5 | 0.8 | 1.8 | 21.4 |
| Isaac Okoro | 99% | 23.7<br><sub>24,25,21,27,22</sub> | 7.7<br><sub>2,3,12,3,6</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>4,3,1,1,0</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>0,1,1,1,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0<br><sub>0,1,2,1,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.6 | 0.3 | 0.8 | 11.7 |
| Nic Claxton | 99% | 23.6<br><sub>22,32,20,35,27</sub> | 8.9<br><sub>6,17,9,18,12</sub> | 9.5 · –<br><sub>o 45% · u 55%</sub> | 6.1<br><sub>4,9,9,15,10</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>1,3,3,1,5</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.8 | 1.0 | 16.9 |
| Caleb Wilson | 98% | 21.7<br><sub>-,-,-,22,19</sub> | 11.0<br><sub>-,-,-,8,8</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>-,-,-,4,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>-,-,-,2,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>-,-,-,0,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.8 | 0.6 | 1.6 | 16.4 |
| Tre Jones | 99% | 21.0<br><sub>21,20,22,24,21</sub> | 11.8<br><sub>23,12,15,15,13</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>1,5,2,5,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>5,4,6,4,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 0.5<br><sub>1,1,0,0,1</sub> |  | 0.8 | 0.1 | 1.3 | 18.5 |
| Buddy Hield | 98% | 18.8<br><sub>18,13,20,17,23</sub> | 8.4<br><sub>3,0,25,8,12</sub> |  | 2.6<br><sub>4,2,4,1,1</sub> |  | 1.7<br><sub>3,2,3,1,3</sub> |  | 1.5<br><sub>1,0,7,2,3</sub> |  | 0.6 | 0.2 | 0.9 | 12.8 |
| Patrick Williams | 98% | 14.2<br><sub>27,18,-,-,6</sub> | 5.2<br><sub>8,9,-,-,6</sub> |  | 2.2<br><sub>6,4,-,-,1</sub> |  | 1.0<br><sub>5,0,-,-,1</sub> |  | 0.7<br><sub>2,3,-,-,2</sub> |  | 0.5 | 0.3 | 0.6 | 8.3 |
| Noa Essengue | 99% | 13.5<br><sub>-,14,-,12,16</sub> | 5.7<br><sub>-,9,-,7,2</sub> |  | 2.7<br><sub>-,5,-,2,1</sub> |  | 0.6<br><sub>-,0,-,0,0</sub> |  | 0.6<br><sub>-,1,-,0,0</sub> |  | 0.5 | 0.2 | 0.7 | 9.1 |
| Zach Collins | 76% | 13.5<br><sub>16,5,21,12,18</sub> | 5.1<br><sub>6,2,11,0,6</sub> |  | 3.5<br><sub>1,2,3,5,4</sub> |  | 1.4<br><sub>0,0,3,3,2</sub> |  | 0.5<br><sub>2,0,3,0,2</sub> |  | 0.3 | 0.3 | 0.6 | 10.0 |
| Leonard Miller | 52% | 10.0<br><sub>21,9,20,-,-</sub> | 4.8<br><sub>15,2,14,-,-</sub> |  | 2.6<br><sub>4,2,7,-,-</sub> |  | 0.6<br><sub>2,1,0,-,-</sub> |  | 0.4<br><sub>1,0,1,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 8.0 |
| Jordan Hawkins | 72% | 9.0<br><sub>10,-,7,-,-</sub> | 4.0<br><sub>4,-,7,-,-</sub> |  | 1.1<br><sub>0,-,2,-,-</sub> |  | 0.7<br><sub>1,-,2,-,-</sub> |  | 0.4<br><sub>0,-,1,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.7 |

</details>


### PHI @ PHX
Out: Dillon Brooks (PHX), Mark Williams (PHX), Joel Embiid (PHI), Ariel Hukporti (PHI), LeBron James (PHI)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dean Wade REB under 4.5 | PHI @ PHX | draftkings | 1.94 | 1.94 | 1.62 | 61.7% | 48.1% | 51.6% | +0.2% | +19.8% | 0.1% |

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 98% | 36.4<br><sub>36,31,37,39,23</sub> | 27.6<br><sub>18,17,29,39,18</sub> | 27.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>1,6,4,5,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 6.2<br><sub>3,2,4,8,9</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>1,0,2,7,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.3 | 0.6 | 2.6 | 37.6 |
| VJ Edgecombe | 99% | 35.1<br><sub>37,29,31,37,30</sub> | 15.8<br><sub>9,7,21,16,16</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>7,1,6,5,4</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>5,3,4,4,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>0,1,1,4,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.4 | 0.5 | 1.9 | 26.3 |
| Jaylen Brown | 99% | 32.0<br><sub>32,31,26,31,-</sub> | 22.9<br><sub>25,20,12,12,-</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>3,5,3,8,-</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>2,6,3,1,-</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.7<br><sub>1,2,0,0,-</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.4 | 3.0 | 32.8 |
| Dominick Barlow | 93% | 25.3<br><sub>14,13,23,26,29</sub> | 8.8<br><sub>4,4,10,6,22</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>2,1,4,4,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.1<br><sub>0,0,0,1,2</sub> |  | 0.3<br><sub>0,0,0,0,2</sub> |  | 0.9 | 0.9 | 1.1 | 14.9 |
| Dean Wade | 93% | 24.3<br><sub>21,23,22,21,15</sub> | 4.4<br><sub>6,6,5,5,6</sub> | 4.5 · –<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>1,5,4,3,2</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>1,2,3,0,0</sub> |  | 0.6<br><sub>2,2,1,1,2</sub> | 1.5<br><sub>o 29% · u 71%</sub> | 0.9 | 0.3 | 0.5 | 10.0 |
| Anfernee Simons | 99% | 22.7<br><sub>14,26,18,20,26</sub> | 10.0<br><sub>5,12,9,17,5</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>0,2,1,4,2</sub> |  | 1.7<br><sub>0,2,4,1,3</sub> |  | 1.8<br><sub>1,2,3,5,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.5 | 0.1 | 0.8 | 13.8 |
| Kentavious Caldwell-Pope | 99% | 21.3<br><sub>22,20,17,21,9</sub> | 5.1<br><sub>3,5,6,6,0</sub> | 5.5 · –<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>3,4,3,1,0</sub> |  | 1.4<br><sub>1,1,0,1,0</sub> |  | 0.7<br><sub>1,1,2,1,0</sub> | 1.5<br><sub>o 30% · u 70%</sub> | 0.8 | 0.2 | 0.7 | 8.7 |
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
| Devin Booker | 99% | 36.3<br><sub>39,37,28,38,39</sub> | 31.0<br><sub>35,40,26,31,32</sub> | 29.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>9,4,2,5,1</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 5.6<br><sub>5,7,1,4,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.6<br><sub>1,3,2,4,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.8 | 0.3 | 3.1 | 40.4 |
| Miles Bridges | 99% | 33.0<br><sub>38,38,27,38,35</sub> | 16.8<br><sub>19,23,8,16,21</sub> | 17.5 · –<br><sub>o 45% · u 55%</sub> | 6.6<br><sub>6,4,4,5,8</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>1,1,0,4,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>2,3,0,2,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.7 | 0.5 | 1.4 | 26.4 |
| Dejounte Murray | 99% | 27.1<br><sub>32,31,17,22,30</sub> | 14.1<br><sub>15,18,3,9,23</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>3,5,2,0,2</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 4.4<br><sub>5,5,3,1,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>1,0,1,1,3</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.2 | 2.7 | 22.9 |
| Collin Gillespie | 99% | 24.7<br><sub>-,-,-,27,17</sub> | 10.9<br><sub>-,-,-,14,11</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>-,-,-,3,0</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.7<br><sub>-,-,-,5,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>-,-,-,4,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.1 | 1.3 | 18.1 |
| Ryan Dunn | 99% | 22.6<br><sub>20,18,21,23,29</sub> | 6.5<br><sub>2,4,6,7,14</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>6,1,5,5,7</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.4<br><sub>2,0,0,2,3</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.7<br><sub>0,0,0,1,1</sub> | 0.5<br><sub>o 55% · u 45%</sub> | 0.8 | 0.4 | 0.7 | 12.9 |
| Oso Ighodaro | 99% | 22.4<br><sub>25,23,27,29,18</sub> | 5.5<br><sub>6,4,4,4,4</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>7,9,4,1,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>2,3,3,2,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.7 | 1.1 | 12.8 |
| Khaman Maluach | 99% | 22.1<br><sub>22,23,17,18,29</sub> | 7.5<br><sub>4,2,4,10,2</sub> | 8.5 · –<br><sub>o 45% · u 55%</sub> | 7.4<br><sub>6,7,4,6,9</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 0.8<br><sub>1,1,0,0,2</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.2 | 1.2 | 15.8 |
| Jordan Goodwin | 99% | 22.1<br><sub>20,24,24,26,23</sub> | 8.4<br><sub>12,9,6,16,1</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>2,6,3,3,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>2,2,2,2,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4<br><sub>4,2,2,3,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.2 | 0.8 | 15.3 |
| Luke Kennard | 99% | 15.8<br><sub>14,18,13,15,15</sub> | 5.8<br><sub>2,12,0,2,2</sub> |  | 1.8<br><sub>2,2,1,2,1</sub> |  | 1.3<br><sub>0,2,1,0,2</sub> |  | 0.8<br><sub>0,2,0,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 9.0 |
| Jamaree Bouyea | 72% | 9.1<br><sub>16,15,31,-,2</sub> | 3.7<br><sub>5,6,11,-,0</sub> |  | 1.2<br><sub>0,1,4,-,0</sub> |  | 1.4<br><sub>0,4,2,-,0</sub> |  | 0.2<br><sub>1,0,1,-,0</sub> |  | 0.3 | 0.2 | 0.5 | 6.3 |
| Rasheer Fleming | 91% | 8.6<br><sub>14,13,22,4,5</sub> | 3.0<br><sub>5,1,7,0,0</sub> |  | 1.7<br><sub>4,5,5,1,1</sub> |  | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.3<br><sub>1,0,1,0,0</sub> |  | 0.2 | 0.2 | 0.4 | 5.0 |
| Pat Spencer | 52% | 6.4<br><sub>-,-,9,-,-</sub> | 2.6<br><sub>-,-,7,-,-</sub> |  | 1.0<br><sub>-,-,1,-,-</sub> |  | 1.1<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.7 |
| Drew Timme | 80% | 6.1<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 4.0 |
| Duop Reath | 48% | 5.6<br><sub>-,-,4,-,-</sub> | 2.3<br><sub>-,-,0,-,-</sub> |  | 1.2<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.8 |

</details>


### NYK @ UTA
Out: Josh Green (UTA), Jusuf Nurkic (UTA), Darryn Peterson (UTA), Mohamed Diawara (NYK), Miles McBride (NYK)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Karl-Anthony Towns PR under 34.5 | NYK @ UTA | draftkings | 1.83 | 1.82 | 1.53 | 65.5% | 51.2% | 54.8% | +0.2% | +19.7% | 0.1% |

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
| Mikal Bridges | 99% | 31.9<br><sub>35,36,40,38,36</sub> | 15.2<br><sub>18,14,27,0,27</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>5,6,1,6,0</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>4,5,4,5,2</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 2.1<br><sub>4,2,7,0,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.6 | 1.1 | 22.2 |
| Karl-Anthony Towns | 99% | 30.9<br><sub>33,36,38,35,35</sub> | 19.5<br><sub>23,22,22,15,24</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 12.1<br><sub>15,19,15,11,13</sub> | 13.5<br><sub>o 43% · u 57%</sub> | 4.0<br><sub>4,6,3,2,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>2,2,0,1,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.7 | 2.4 | 35.6 |
| Josh Hart | 99% | 30.6<br><sub>32,35,41,33,35</sub> | 9.9<br><sub>5,9,11,17,3</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 6.9<br><sub>7,8,7,10,11</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 4.8<br><sub>8,4,9,3,6</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>1,2,1,3,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.3 | 1.4 | 21.7 |
| OG Anunoby | 99% | 29.9<br><sub>33,34,31,36,26</sub> | 15.0<br><sub>10,15,12,8,14</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>2,5,4,6,2</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>2,3,3,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 2.0<br><sub>1,3,2,0,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.4 | 0.8 | 1.3 | 21.8 |
| Landry Shamet | 84% | 25.6<br><sub>-,-,-,-,23</sub> | 10.1<br><sub>-,-,-,-,6</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.6<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.2 | 0.7 | 13.9 |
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
| Brice Sensabaugh | 99% | 21.8<br><sub>21,19,24,21,10</sub> | 11.2<br><sub>20,9,8,7,0</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 3.4<br><sub>1,2,2,1,2</sub> |  | 1.6<br><sub>3,0,0,3,0</sub> |  | 1.8<br><sub>3,1,2,1,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.6 | 0.2 | 1.2 | 16.2 |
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
| Mikal Bridges (NYK) | 99% | 31.9<br><sub>35,36,40,38,36</sub> | 15.1<br><sub>18,14,27,0,27</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>5,6,1,6,0</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>4,5,4,5,2</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 2.0<br><sub>4,2,7,0,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.6 | 1.1 | 22.0 |
| Karl-Anthony Towns (NYK) | 99% | 30.9<br><sub>33,36,38,35,35</sub> | 19.4<br><sub>23,22,22,15,24</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 12.2<br><sub>15,19,15,11,13</sub> | 13.5<br><sub>o 43% · u 57%</sub> | 4.0<br><sub>4,6,3,2,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>2,2,0,1,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.7 | 2.4 | 35.5 |
| Josh Hart (NYK) | 99% | 30.6<br><sub>32,35,41,33,35</sub> | 9.9<br><sub>5,9,11,17,3</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 6.9<br><sub>7,8,7,10,11</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 4.8<br><sub>8,4,9,3,6</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>1,2,1,3,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.3 | 1.4 | 21.7 |
| OG Anunoby (NYK) | 99% | 29.9<br><sub>33,34,31,36,26</sub> | 14.9<br><sub>10,15,12,8,14</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>2,5,4,6,2</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>2,3,3,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 2.0<br><sub>1,3,2,0,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.4 | 0.8 | 1.3 | 21.8 |
| Landry Shamet (NYK) | 84% | 25.6<br><sub>-,-,-,-,23</sub> | 10.1<br><sub>-,-,-,-,6</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.6<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.1 | 0.7 | 13.9 |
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
| Brice Sensabaugh (UTA) | 99% | 18.5<br><sub>21,19,24,21,10</sub> | 9.6<br><sub>20,9,8,7,0</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>1,2,2,1,2</sub> |  | 1.3<br><sub>3,0,0,3,0</sub> |  | 1.4<br><sub>3,1,2,1,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.5 | 0.2 | 1.1 | 13.8 |
| Isaiah Collier (UTA) | 63% | 13.6<br><sub>21,-,-,6,10</sub> | 5.4<br><sub>8,-,-,4,7</sub> |  | 1.8<br><sub>2,-,-,1,2</sub> |  | 3.4<br><sub>1,-,-,1,4</sub> |  | 0.3<br><sub>2,-,-,0,0</sub> |  | 0.5 | 0.2 | 1.1 | 10.6 |
| Josh Okogie (UTA) | 99% | 13.0<br><sub>13,14,17,15,10</sub> | 3.4<br><sub>9,0,3,3,5</sub> |  | 2.3<br><sub>4,4,3,5,4</sub> |  | 0.8<br><sub>0,0,1,1,1</sub> |  | 0.3<br><sub>1,0,1,1,1</sub> |  | 0.7 | 0.2 | 0.5 | 6.5 |
| Mo Bamba (UTA) | 36% | 11.5<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 3.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.7 | 0.5 | 7.8 |
| Kyle Filipowski (UTA) | 52% | 9.2<br><sub>-,-,-,-,4</sub> | 4.6<br><sub>-,-,-,-,0</sub> |  | 2.9<br><sub>-,-,-,-,1</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.6 | 8.4 |

</details>


### HOU @ GSW
Out: Jimmy Butler III (GSW), Stephen Curry (GSW), Anthony Davis (GSW), De'Anthony Melton (GSW), Kevin Durant (HOU), Fred VanVleet (HOU)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Charles Bassey REB under 8.5 | HOU @ GSW | draftkings | 1.99 | 1.98 | 1.63 | 61.2% | 47.0% | 50.6% | +0.7% | +21.8% | 0.2% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 108.4–110.8 | HOU 43% | 2.30 / 1.77 | GSW -2.5 | 219.5 | GSW +4.5 covers 68%; o219.5 49% |
| Expected (weighted by chance each plays) | 110.1–109.4 | HOU 51% | 1.95 / 2.05 | GSW +0.5 | 219.5 | GSW +4.5 covers 61%; o219.5 50% |
| if Tari Eason plays | 109.5–109.2 | HOU 51% | 1.97 / 2.03 | GSW +0.5 | 218.5 | GSW +4.5 covers 61%; o219.5 48% |
| if Alperen Sengun plays | 110.4–107.7 | HOU 58% | 1.74 / 2.36 | GSW +3.5 | 217.5 | GSW +4.5 covers 54%; o219.5 47% |
| if Gary Payton II plays | 108.3–111.2 | HOU 42% | 2.38 / 1.72 | GSW -3.5 | 219.5 | GSW +4.5 covers 69%; o219.5 50% |
| if Will Richard plays | 108.4–111.2 | HOU 42% | 2.37 / 1.73 | GSW -3.5 | 219.5 | GSW +4.5 covers 69%; o219.5 50% |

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
| Amen Thompson | 98% | 34.2<br><sub>32,31,30,32,37</sub> | 20.3<br><sub>16,4,20,11,15</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 7.5<br><sub>5,8,4,10,8</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>4,1,3,2,8</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 0.8<br><sub>1,1,2,0,0</sub> |  | 1.3 | 0.6 | 2.5 | 33.2 |
| Jabari Smith Jr. | 99% | 32.7<br><sub>29,12,-,29,33</sub> | 19.4<br><sub>13,6,-,13,13</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>6,4,-,3,5</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>1,1,-,1,0</sub> |  | 2.3<br><sub>1,0,-,2,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.7 | 1.7 | 28.6 |
| Reed Sheppard | 99% | 29.9<br><sub>21,20,17,16,23</sub> | 16.8<br><sub>12,6,3,4,23</sub> | 11.5 · –<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>1,2,2,1,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>1,3,3,0,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>1,2,1,0,7</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.9 | 0.6 | 2.1 | 24.4 |
| Marcus Smart | 98% | 29.9<br><sub>23,21,29,16,16</sub> | 12.6<br><sub>22,4,16,0,6</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>0,6,5,1,0</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 5.0<br><sub>3,2,3,2,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>4,0,4,0,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.4 | 0.5 | 2.7 | 20.9 |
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
| Brandin Podziemski | 99% | 35.2<br><sub>33,37,34,36,31</sub> | 20.5<br><sub>29,24,16,12,15</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 4.5<br><sub>4,5,5,3,0</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>11,1,3,4,1</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>7,5,3,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.2 | 2.2 | 29.9 |
| Yaxel Lendeborg | 99% | 34.4<br><sub>33,34,36,34,32</sub> | 20.3<br><sub>13,9,15,28,16</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 6.6<br><sub>4,10,7,11,4</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 5.5<br><sub>6,8,8,4,4</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>1,1,1,4,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.7 | 3.2 | 32.4 |
| Gui Santos | 99% | 29.0<br><sub>27,23,30,30,28</sub> | 13.2<br><sub>18,2,17,14,5</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>3,1,6,10,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>3,2,3,2,8</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.4<br><sub>4,0,1,4,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.5 | 1.8 | 21.5 |
| Brandon Williams | 98% | 26.2<br><sub>16,16,20,16,22</sub> | 17.9<br><sub>4,17,9,7,34</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>1,1,4,3,5</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>3,2,3,3,5</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.2<br><sub>0,2,0,0,3</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 1.1 | 0.4 | 2.0 | 25.2 |
| Charles Bassey | 99% | 24.3<br><sub>30,16,5,6,30</sub> | 11.1<br><sub>13,12,2,2,6</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 8.1<br><sub>13,5,2,2,12</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>2,0,0,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.3 | 20.8 |
| Georges Niang | 99% | 24.1<br><sub>15,16,12,11,24</sub> | 10.2<br><sub>11,5,7,4,17</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>2,4,0,1,5</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>3,2,2,0,0</sub> |  | 1.6<br><sub>1,1,1,0,3</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.5 | 0.2 | 1.3 | 15.2 |
| Al Horford | 99% | 22.0<br><sub>-,13,24,17,-</sub> | 7.3<br><sub>-,0,12,3,-</sub> |  | 4.3<br><sub>-,1,7,2,-</sub> |  | 2.4<br><sub>-,0,2,1,-</sub> |  | 1.2<br><sub>-,0,2,1,-</sub> |  | 0.6 | 0.8 | 0.6 | 14.0 |
| LJ Cryer | 52% | 20.2<br><sub>15,-,-,-,6</sub> | 9.4<br><sub>5,-,-,-,0</sub> |  | 1.6<br><sub>2,-,-,-,1</sub> |  | 2.2<br><sub>1,-,-,-,2</sub> |  | 1.8<br><sub>1,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.8 | 13.2 |
| Malevy Leons | 48% | 17.1<br><sub>14,-,-,-,21</sub> | 3.6<br><sub>2,-,-,-,0</sub> |  | 3.1<br><sub>3,-,-,-,4</sub> |  | 1.1<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.8 | 0.6 | 0.7 | 7.7 |
| Graham Ike | 63% | 16.6<br><sub>18,-,-,-,16</sub> | 6.1<br><sub>4,-,-,-,4</sub> |  | 3.5<br><sub>2,-,-,-,5</sub> |  | 2.2<br><sub>4,-,-,-,3</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.7 | 0.5 | 0.7 | 11.9 |

</details>

<details><summary>if Gary Payton II plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 99% | 35.7<br><sub>33,37,34,36,31</sub> | 19.8<br><sub>29,24,16,12,15</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 4.7<br><sub>4,5,5,3,0</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>11,1,3,4,1</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>7,5,3,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.2 | 2.1 | 28.9 |
| Yaxel Lendeborg (GSW) | 99% | 34.5<br><sub>33,34,36,34,32</sub> | 19.7<br><sub>13,9,15,28,16</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 6.5<br><sub>4,10,7,11,4</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>6,8,8,4,4</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.7<br><sub>1,1,1,4,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.6 | 3.0 | 31.4 |
| Gui Santos (GSW) | 99% | 29.6<br><sub>27,23,30,30,28</sub> | 12.6<br><sub>18,2,17,14,5</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 4.8<br><sub>3,1,6,10,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>3,2,3,2,8</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.4<br><sub>4,0,1,4,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.4 | 1.6 | 20.9 |
| Brandon Williams (GSW) | 98% | 24.5<br><sub>16,16,20,16,22</sub> | 16.3<br><sub>4,17,9,7,34</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>1,1,4,3,5</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>3,2,3,3,5</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>0,2,0,0,3</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 1.0 | 0.4 | 1.8 | 22.9 |
| Charles Bassey (GSW) | 99% | 23.3<br><sub>30,16,5,6,30</sub> | 10.2<br><sub>13,12,2,2,6</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 7.9<br><sub>13,5,2,2,12</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>2,0,0,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 1.2 | 19.6 |
| Gary Payton II (GSW) | 100% | 21.8<br><sub>13,13,14,21,16</sub> | 9.1<br><sub>4,4,4,4,6</sub> |  | 3.8<br><sub>3,5,5,5,2</sub> |  | 2.1<br><sub>1,1,1,4,1</sub> |  | 0.7<br><sub>0,0,0,0,0</sub> |  | 1.2 | 0.2 | 0.9 | 14.9 |
| Georges Niang (GSW) | 99% | 21.6<br><sub>15,16,12,11,24</sub> | 8.6<br><sub>11,5,7,4,17</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>2,4,0,1,5</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>3,2,2,0,0</sub> |  | 1.3<br><sub>1,1,1,0,3</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.4 | 0.2 | 1.0 | 13.1 |
| Al Horford (GSW) | 99% | 19.9<br><sub>-,13,24,17,-</sub> | 6.4<br><sub>-,0,12,3,-</sub> |  | 3.9<br><sub>-,1,7,2,-</sub> |  | 2.0<br><sub>-,0,2,1,-</sub> |  | 1.0<br><sub>-,0,2,1,-</sub> |  | 0.5 | 0.8 | 0.5 | 12.3 |
| LJ Cryer (GSW) | 52% | 17.5<br><sub>15,-,-,-,6</sub> | 8.4<br><sub>5,-,-,-,0</sub> |  | 1.4<br><sub>2,-,-,-,1</sub> |  | 1.8<br><sub>1,-,-,-,2</sub> |  | 1.5<br><sub>1,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 11.6 |
| Malevy Leons (GSW) | 48% | 15.6<br><sub>14,-,-,-,21</sub> | 3.4<br><sub>2,-,-,-,0</sub> |  | 2.8<br><sub>3,-,-,-,4</sub> |  | 1.0<br><sub>0,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.8 | 0.5 | 0.6 | 7.2 |
| Graham Ike (GSW) | 63% | 15.3<br><sub>18,-,-,-,16</sub> | 5.6<br><sub>4,-,-,-,4</sub> |  | 3.3<br><sub>2,-,-,-,5</sub> |  | 2.1<br><sub>4,-,-,-,3</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.6 | 0.5 | 0.7 | 11.1 |
| Amen Thompson (HOU) | 98% | 34.2<br><sub>32,31,30,32,37</sub> | 20.3<br><sub>16,4,20,11,15</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 7.5<br><sub>5,8,4,10,8</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>4,1,3,2,8</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 0.8<br><sub>1,1,2,0,0</sub> |  | 1.3 | 0.6 | 2.5 | 33.2 |
| Jabari Smith Jr. (HOU) | 99% | 32.7<br><sub>29,12,-,29,33</sub> | 19.4<br><sub>13,6,-,13,13</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>6,4,-,3,5</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>1,1,-,1,0</sub> |  | 2.3<br><sub>1,0,-,2,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.7 | 1.7 | 28.6 |
| Reed Sheppard (HOU) | 99% | 29.9<br><sub>21,20,17,16,23</sub> | 16.8<br><sub>12,6,3,4,23</sub> | 11.5 · –<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>1,2,2,1,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>1,3,3,0,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>1,2,1,0,7</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.9 | 0.6 | 2.1 | 24.4 |
| Marcus Smart (HOU) | 98% | 29.9<br><sub>23,21,29,16,16</sub> | 12.7<br><sub>22,4,16,0,6</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>0,6,5,1,0</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 5.0<br><sub>3,2,3,2,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>4,0,4,0,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.4 | 0.5 | 2.7 | 20.9 |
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
| Brandin Podziemski (GSW) | 99% | 35.2<br><sub>33,37,34,36,31</sub> | 20.2<br><sub>29,24,16,12,15</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 4.5<br><sub>4,5,5,3,0</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>11,1,3,4,1</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>7,5,3,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.2 | 2.2 | 29.6 |
| Yaxel Lendeborg (GSW) | 99% | 34.4<br><sub>33,34,36,34,32</sub> | 20.1<br><sub>13,9,15,28,16</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 6.6<br><sub>4,10,7,11,4</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 5.5<br><sub>6,8,8,4,4</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.7<br><sub>1,1,1,4,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.7 | 3.2 | 32.1 |
| Gui Santos (GSW) | 99% | 29.0<br><sub>27,23,30,30,28</sub> | 13.1<br><sub>18,2,17,14,5</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>3,1,6,10,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>3,2,3,2,8</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.4<br><sub>4,0,1,4,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.5 | 1.8 | 21.3 |
| Brandon Williams (GSW) | 98% | 26.2<br><sub>16,16,20,16,22</sub> | 17.7<br><sub>4,17,9,7,34</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>1,1,4,3,5</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>3,2,3,3,5</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.3<br><sub>0,2,0,0,3</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 1.1 | 0.4 | 2.0 | 25.0 |
| Charles Bassey (GSW) | 99% | 24.3<br><sub>30,16,5,6,30</sub> | 11.0<br><sub>13,12,2,2,6</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 8.1<br><sub>13,5,2,2,12</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>2,0,0,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.3 | 20.6 |
| Georges Niang (GSW) | 99% | 24.1<br><sub>15,16,12,11,24</sub> | 10.0<br><sub>11,5,7,4,17</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>2,4,0,1,5</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>3,2,2,0,0</sub> |  | 1.6<br><sub>1,1,1,0,3</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.5 | 0.2 | 1.3 | 15.0 |
| Al Horford (GSW) | 99% | 22.0<br><sub>-,13,24,17,-</sub> | 7.2<br><sub>-,0,12,3,-</sub> |  | 4.3<br><sub>-,1,7,2,-</sub> |  | 2.4<br><sub>-,0,2,1,-</sub> |  | 1.2<br><sub>-,0,2,1,-</sub> |  | 0.6 | 0.8 | 0.6 | 13.9 |
| LJ Cryer (GSW) | 52% | 20.2<br><sub>15,-,-,-,6</sub> | 9.4<br><sub>5,-,-,-,0</sub> |  | 1.6<br><sub>2,-,-,-,1</sub> |  | 2.1<br><sub>1,-,-,-,2</sub> |  | 1.8<br><sub>1,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.8 | 13.1 |
| Malevy Leons (GSW) | 48% | 17.1<br><sub>14,-,-,-,21</sub> | 3.5<br><sub>2,-,-,-,0</sub> |  | 3.1<br><sub>3,-,-,-,4</sub> |  | 1.0<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.8 | 0.6 | 0.7 | 7.7 |
| Graham Ike (GSW) | 63% | 16.6<br><sub>18,-,-,-,16</sub> | 6.0<br><sub>4,-,-,-,4</sub> |  | 3.5<br><sub>2,-,-,-,5</sub> |  | 2.3<br><sub>4,-,-,-,3</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.7 | 0.5 | 0.7 | 11.8 |
| Alperen Sengun (HOU) | 100% | 35.5<br><sub>34,36,32,40,38</sub> | 25.0<br><sub>25,26,27,36,28</sub> | 23.5 · – | 9.6<br><sub>5,10,11,18,8</sub> | 9.5 | 7.9<br><sub>7,7,7,4,6</sub> | 7.5 | 0.8<br><sub>1,2,1,1,1</sub> |  | 1.2 | 0.8 | 3.7 | 42.5 |
| Amen Thompson (HOU) | 98% | 35.5<br><sub>32,31,30,32,37</sub> | 19.6<br><sub>16,4,20,11,15</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 7.4<br><sub>5,8,4,10,8</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>4,1,3,2,8</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 0.8<br><sub>1,1,2,0,0</sub> |  | 1.3 | 0.6 | 2.3 | 31.7 |
| Jabari Smith Jr. (HOU) | 99% | 33.9<br><sub>29,12,-,29,33</sub> | 18.0<br><sub>13,6,-,13,13</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 6.6<br><sub>6,4,-,3,5</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>1,1,-,1,0</sub> |  | 2.4<br><sub>1,0,-,2,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.7 | 1.4 | 26.8 |
| Marcus Smart (HOU) | 98% | 29.1<br><sub>23,21,29,16,16</sub> | 10.7<br><sub>22,4,16,0,6</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>0,6,5,1,0</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 4.1<br><sub>3,2,3,2,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>4,0,4,0,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.4 | 0.5 | 2.1 | 17.8 |
| Reed Sheppard (HOU) | 99% | 29.0<br><sub>21,20,17,16,23</sub> | 14.4<br><sub>12,6,3,4,23</sub> | 11.5 · –<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>1,2,2,1,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>1,3,3,0,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>1,2,1,0,7</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.9 | 0.5 | 1.5 | 20.6 |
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
| Brandin Podziemski (GSW) | 99% | 35.2<br><sub>33,37,34,36,31</sub> | 20.4<br><sub>29,24,16,12,15</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 4.5<br><sub>4,5,5,3,0</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>11,1,3,4,1</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>7,5,3,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.2 | 2.2 | 29.8 |
| Yaxel Lendeborg (GSW) | 99% | 34.5<br><sub>33,34,36,34,32</sub> | 20.3<br><sub>13,9,15,28,16</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 6.6<br><sub>4,10,7,11,4</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 5.5<br><sub>6,8,8,4,4</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.7<br><sub>1,1,1,4,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.7 | 3.2 | 32.4 |
| Gui Santos (GSW) | 99% | 29.0<br><sub>27,23,30,30,28</sub> | 13.2<br><sub>18,2,17,14,5</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>3,1,6,10,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>3,2,3,2,8</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.4<br><sub>4,0,1,4,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.5 | 1.8 | 21.4 |
| Brandon Williams (GSW) | 98% | 26.1<br><sub>16,16,20,16,22</sub> | 17.7<br><sub>4,17,9,7,34</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>1,1,4,3,5</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>3,2,3,3,5</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.2<br><sub>0,2,0,0,3</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 1.1 | 0.4 | 2.1 | 25.1 |
| Charles Bassey (GSW) | 99% | 24.3<br><sub>30,16,5,6,30</sub> | 11.1<br><sub>13,12,2,2,6</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 8.1<br><sub>13,5,2,2,12</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>2,0,0,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.3 | 20.8 |
| Georges Niang (GSW) | 99% | 24.1<br><sub>15,16,12,11,24</sub> | 10.1<br><sub>11,5,7,4,17</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>2,4,0,1,5</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>3,2,2,0,0</sub> |  | 1.6<br><sub>1,1,1,0,3</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.5 | 0.2 | 1.3 | 15.1 |
| Al Horford (GSW) | 99% | 22.0<br><sub>-,13,24,17,-</sub> | 7.2<br><sub>-,0,12,3,-</sub> |  | 4.3<br><sub>-,1,7,2,-</sub> |  | 2.4<br><sub>-,0,2,1,-</sub> |  | 1.2<br><sub>-,0,2,1,-</sub> |  | 0.6 | 0.8 | 0.6 | 13.9 |
| LJ Cryer (GSW) | 52% | 20.2<br><sub>15,-,-,-,6</sub> | 9.4<br><sub>5,-,-,-,0</sub> |  | 1.6<br><sub>2,-,-,-,1</sub> |  | 2.2<br><sub>1,-,-,-,2</sub> |  | 1.8<br><sub>1,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.8 | 13.1 |
| Malevy Leons (GSW) | 48% | 17.1<br><sub>14,-,-,-,21</sub> | 3.6<br><sub>2,-,-,-,0</sub> |  | 3.1<br><sub>3,-,-,-,4</sub> |  | 1.1<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.8 | 0.6 | 0.7 | 7.7 |
| Graham Ike (GSW) | 63% | 16.5<br><sub>18,-,-,-,16</sub> | 6.0<br><sub>4,-,-,-,4</sub> |  | 3.5<br><sub>2,-,-,-,5</sub> |  | 2.2<br><sub>4,-,-,-,3</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.7 | 0.5 | 0.7 | 11.8 |
| Amen Thompson (HOU) | 98% | 34.5<br><sub>32,31,30,32,37</sub> | 19.7<br><sub>16,4,20,11,15</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 7.4<br><sub>5,8,4,10,8</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>4,1,3,2,8</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 0.8<br><sub>1,1,2,0,0</sub> |  | 1.3 | 0.6 | 2.5 | 32.5 |
| Jabari Smith Jr. (HOU) | 99% | 32.8<br><sub>29,12,-,29,33</sub> | 18.4<br><sub>13,6,-,13,13</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>6,4,-,3,5</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>1,1,-,1,0</sub> |  | 2.3<br><sub>1,0,-,2,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.7 | 1.7 | 27.6 |
| Tari Eason (HOU) | 100% | 30.3<br><sub>26,28,28,25,-</sub> | 16.0<br><sub>15,13,12,11,-</sub> | 12.5 · – | 7.2<br><sub>7,3,7,7,-</sub> | 6.5 | 2.7<br><sub>2,2,1,1,-</sub> |  | 1.5<br><sub>3,3,3,0,-</sub> | 1.5 | 1.6 | 0.9 | 2.3 | 25.8 |
| Marcus Smart (HOU) | 98% | 29.5<br><sub>23,21,29,16,16</sub> | 11.6<br><sub>22,4,16,0,6</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>0,6,5,1,0</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 4.7<br><sub>3,2,3,2,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>4,0,4,0,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.4 | 0.5 | 2.5 | 19.5 |
| Reed Sheppard (HOU) | 99% | 29.3<br><sub>21,20,17,16,23</sub> | 15.3<br><sub>12,6,3,4,23</sub> | 11.5 · –<br><sub>o 54% · u 46%</sub> | 2.8<br><sub>1,2,2,1,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>1,3,3,0,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>1,2,1,0,7</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.9 | 0.5 | 1.9 | 22.5 |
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
| Brandin Podziemski (GSW) | 99% | 35.4<br><sub>33,37,34,36,31</sub> | 20.3<br><sub>29,24,16,12,15</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 4.6<br><sub>4,5,5,3,0</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>11,1,3,4,1</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>7,5,3,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.2 | 2.1 | 29.5 |
| Yaxel Lendeborg (GSW) | 99% | 34.3<br><sub>33,34,36,34,32</sub> | 19.8<br><sub>13,9,15,28,16</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 6.5<br><sub>4,10,7,11,4</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>6,8,8,4,4</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.7<br><sub>1,1,1,4,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.6 | 3.1 | 31.5 |
| Gui Santos (GSW) | 99% | 29.3<br><sub>27,23,30,30,28</sub> | 12.6<br><sub>18,2,17,14,5</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 4.8<br><sub>3,1,6,10,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>3,2,3,2,8</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.4<br><sub>4,0,1,4,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.4 | 1.8 | 20.8 |
| Brandon Williams (GSW) | 98% | 24.5<br><sub>16,16,20,16,22</sub> | 16.9<br><sub>4,17,9,7,34</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>1,1,4,3,5</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>3,2,3,3,5</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.2<br><sub>0,2,0,0,3</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 1.0 | 0.4 | 1.9 | 23.6 |
| Charles Bassey (GSW) | 99% | 23.3<br><sub>30,16,5,6,30</sub> | 10.4<br><sub>13,12,2,2,6</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 7.8<br><sub>13,5,2,2,12</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>2,0,0,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 1.2 | 19.7 |
| Will Richard (GSW) | 100% | 22.0<br><sub>25,11,14,12,15</sub> | 6.8<br><sub>15,0,0,0,4</sub> | 6.5 · – | 2.6<br><sub>2,0,2,2,2</sub> | 2.5 | 1.5<br><sub>1,0,2,3,1</sub> | 1.5 | 0.8<br><sub>1,0,0,0,0</sub> | 0.5 | 1.1 | 0.2 | 0.8 | 10.9 |
| Georges Niang (GSW) | 99% | 21.5<br><sub>15,16,12,11,24</sub> | 8.7<br><sub>11,5,7,4,17</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>2,4,0,1,5</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>3,2,2,0,0</sub> |  | 1.3<br><sub>1,1,1,0,3</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.4 | 0.2 | 1.1 | 13.1 |
| Al Horford (GSW) | 99% | 20.0<br><sub>-,13,24,17,-</sub> | 6.6<br><sub>-,0,12,3,-</sub> |  | 3.9<br><sub>-,1,7,2,-</sub> |  | 2.1<br><sub>-,0,2,1,-</sub> |  | 1.0<br><sub>-,0,2,1,-</sub> |  | 0.5 | 0.8 | 0.6 | 12.6 |
| LJ Cryer (GSW) | 52% | 17.6<br><sub>15,-,-,-,6</sub> | 8.4<br><sub>5,-,-,-,0</sub> |  | 1.4<br><sub>2,-,-,-,1</sub> |  | 1.8<br><sub>1,-,-,-,2</sub> |  | 1.6<br><sub>1,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 11.7 |
| Graham Ike (GSW) | 63% | 15.6<br><sub>18,-,-,-,16</sub> | 5.9<br><sub>4,-,-,-,4</sub> |  | 3.4<br><sub>2,-,-,-,5</sub> |  | 2.1<br><sub>4,-,-,-,3</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.6 | 0.5 | 0.7 | 11.4 |
| Malevy Leons (GSW) | 48% | 15.6<br><sub>14,-,-,-,21</sub> | 3.5<br><sub>2,-,-,-,0</sub> |  | 2.9<br><sub>3,-,-,-,4</sub> |  | 1.0<br><sub>0,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.8 | 0.5 | 0.6 | 7.3 |
| Amen Thompson (HOU) | 98% | 34.3<br><sub>32,31,30,32,37</sub> | 20.4<br><sub>16,4,20,11,15</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 7.5<br><sub>5,8,4,10,8</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>4,1,3,2,8</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 0.8<br><sub>1,1,2,0,0</sub> |  | 1.3 | 0.6 | 2.6 | 33.3 |
| Jabari Smith Jr. (HOU) | 99% | 32.7<br><sub>29,12,-,29,33</sub> | 19.4<br><sub>13,6,-,13,13</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>6,4,-,3,5</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>1,1,-,1,0</sub> |  | 2.3<br><sub>1,0,-,2,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.7 | 1.7 | 28.5 |
| Reed Sheppard (HOU) | 99% | 29.9<br><sub>21,20,17,16,23</sub> | 16.9<br><sub>12,6,3,4,23</sub> | 11.5 · –<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>1,2,2,1,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>1,3,3,0,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>1,2,1,0,7</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.9 | 0.6 | 2.1 | 24.5 |
| Marcus Smart (HOU) | 98% | 29.9<br><sub>23,21,29,16,16</sub> | 12.6<br><sub>22,4,16,0,6</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>0,6,5,1,0</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 5.0<br><sub>3,2,3,2,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>4,0,4,0,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.4 | 0.5 | 2.6 | 20.8 |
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
