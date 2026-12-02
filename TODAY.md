# NBA model · Tue 01 Dec 2026 (US date)

Updated **Wed 02 Dec, 01:10 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-01/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

2 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| MIN @ POR | player points | Scoot Henderson projected 19.8 pts vs DraftKings line 13.5 | minutes 34 vs 24 this season; scoring 0.58/min vs 0.45 this season, 0.57 last season; teammates out: Krejci, Lillard, Sharpe, III (~86 min a game) |
| MIN @ POR | player points | Jrue Holiday projected 20.6 pts vs DraftKings line 15.5 | minutes 35 vs 28 this season; scoring 0.59/min vs 0.50 this season, 0.56 last season; teammates out: Krejci, Lillard, Sharpe, III (~86 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker AST over 9.5 (10+) | LAC @ PHX | draftkings | 13.00 | 11.81 | 7.65 | 13.1% | 7.2% | 8.5% | +10.1% | +70.0% | 0.2% |
| Donovan Clingan AST over 5.5 (6+) | MIN @ POR | draftkings | 19.20 | 17.45 | 11.32 | 8.8% | 4.9% | 5.7% | +10.1% | +69.6% | 0.1% |
| Draymond Green AST over 9.5 (10+) | UTA @ GSW | draftkings | 17.60 | 16.13 | 10.63 | 9.4% | 5.3% | 6.2% | +9.2% | +65.6% | 0.1% |
| Ayo Dosunmu PTS over 34.5 (35+) | MIN @ POR | draftkings | 20.80 | 19.46 | 13.37 | 7.5% | 4.5% | 5.1% | +7.0% | +55.6% | 0.1% |
| Darius Garland PTS over 34.5 (35+) | LAC @ PHX | draftkings | 22.00 | 20.66 | 14.40 | 6.9% | 4.2% | 4.8% | +6.4% | +52.8% | 0.1% |
| Darius Garland PA over 39.5 (40+) | LAC @ PHX | draftkings | 14.20 | 13.37 | 9.36 | 10.7% | 6.6% | 7.5% | +6.2% | +51.8% | 0.1% |
| Draymond Green AST over 7.5 (8+) | UTA @ GSW | draftkings | 6.52 | 6.15 | 4.32 | 23.2% | 14.3% | 16.3% | +6.0% | +51.0% | 0.3% |
| Ayo Dosunmu PRA over 44.5 (45+) | MIN @ POR | draftkings | 18.00 | 17.04 | 12.03 | 8.3% | 5.2% | 5.9% | +5.7% | +49.7% | 0.1% |
| Darius Garland PRA over 44.5 (45+) | LAC @ PHX | draftkings | 18.00 | 17.09 | 12.16 | 8.2% | 5.2% | 5.9% | +5.4% | +48.0% | 0.1% |
| Donovan Clingan BLK over 4.5 (5+) | MIN @ POR | draftkings | 10.70 | 10.17 | 7.26 | 13.8% | 8.7% | 9.8% | +5.2% | +47.5% | 0.1% |
| Ayo Dosunmu PRA over 39.5 (40+) | MIN @ POR | draftkings | 8.80 | 8.37 | 5.98 | 16.7% | 10.6% | 11.9% | +5.2% | +47.2% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Scoot Henderson PRA over 24.5 (25+) | MIN @ POR | draftkings | 3.28 | Deni Avdija | 60.1% | 40.5% | +7.9% |
| Scoot Henderson AST over 3.5 (4+) | MIN @ POR | draftkings | 3.30 | Deni Avdija | 55.6% | 40.4% | +7.4% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| LAC @ PHX | Wed 02 Dec 13:00 | 109.0–113.7 | LAC 37% | 2.71 / 1.59 | PHX -4.5 | 222.5 | PHX -6.5 covers 45%; o222.5 50% |
| MIN @ POR | Wed 02 Dec 15:00 | 113.0–112.1 | MIN 52% | 1.91 / 2.10 | POR +1.5 | 224.5 | POR -2.5 covers 41%; o217.5 65% |
| UTA @ GSW | Wed 02 Dec 14:00 | 109.6–117.5 | UTA 29% | 3.46 / 1.41 | GSW -8.5 | 226.5 | GSW -4.5 covers 60%; o216.5 71% |

### LAC @ PHX
Out: Pat Spencer (PHX), Drew Timme (PHX), Mark Williams (PHX), Bradley Beal (LAC), Yanic Konan Niederhauser (LAC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram PTS under 18.5 | LAC @ PHX | pointsbetau | 1.90 | 1.86 | 1.57 | 63.7% | 50.8% | 53.6% | +1.9% | +21.1% | 0.5% |
| Darius Garland PTS over 18.5 (19+) | LAC @ PHX | sportsbet | 2.05 | 2.03 | 1.83 | 54.7% | 47.6% | 49.2% | +0.8% | +12.2% | 0.2% |
| Collin Gillespie PTS under 10.5 | LAC @ PHX | tab | 1.95 | 1.95 | 1.89 | 52.8% | 51.0% | 51.4% | +0.4% | +3.1% | 0.1% |

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland | 99% | 32.9<br><sub>32,34,29,32,34</sub> | 20.6<br><sub>16,26,12,19,10</sub> | 18.5 · 18.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>1,1,3,3,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 6.7<br><sub>2,8,4,9,8</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>2,4,2,3,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.2 | 3.3 | 29.9 |
| Rui Hachimura | 99% | 31.0<br><sub>29,29,37,38,33</sub> | 13.8<br><sub>19,19,14,14,19</sub> | 14.5 · 13.5<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>8,3,12,7,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>1,3,5,4,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>4,2,1,4,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.8 | 0.3 | 1.2 | 20.9 |
| Brandon Ingram | 98% | 30.3<br><sub>-,27,26,32,30</sub> | 16.9<br><sub>-,16,18,15,8</sub> | 17.5 · 18.5<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>-,7,5,5,7</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 3.4<br><sub>-,4,4,3,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.2<br><sub>-,0,2,0,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.5 | 2.5 | 25.4 |
| Derrick Jones Jr. | 99% | 26.0<br><sub>26,23,23,29,26</sub> | 9.0<br><sub>4,7,4,12,16</sub> | 8.5 · 8.5<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>7,4,2,3,7</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.2<br><sub>1,3,1,0,2</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0<br><sub>1,1,0,1,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.9 | 0.7 | 1.0 | 14.1 |
| Brook Lopez | 99% | 24.9<br><sub>25,21,18,28,28</sub> | 12.4<br><sub>21,3,6,17,14</sub> | 11.5 · 11.5<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>6,4,3,6,6</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>0,1,1,1,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.5<br><sub>1,1,1,2,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 1.0 | 1.2 | 19.1 |
| Max Strus | 98% | 23.4<br><sub>29,26,21,23,25</sub> | 8.4<br><sub>5,8,0,9,12</sub> | 8.5 · 7.5<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>6,0,6,6,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>3,2,0,3,4</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>1,1,0,3,4</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.1 | 1.1 | 14.6 |
| Kris Dunn | 99% | 21.8<br><sub>19,23,22,22,21</sub> | 6.1<br><sub>3,9,12,2,9</sub> | 4.5 · 4.5<br><sub>o 55% · u 45%</sub> | 3.2<br><sub>4,5,6,7,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 3.1<br><sub>5,4,4,4,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.6<br><sub>1,0,0,0,1</sub> | 0.5<br><sub>o 45% · u 55%</sub> | 1.5 | 0.3 | 1.1 | 12.5 |
| Keaton Wagler | 99% | 18.5<br><sub>19,17,21,14,19</sub> | 8.2<br><sub>7,2,12,5,4</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>7,1,2,4,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>3,2,0,0,4</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9<br><sub>1,0,0,0,0</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 0.6 | 0.1 | 1.6 | 13.1 |
| Isaiah Jackson | 99% | 14.2<br><sub>4,18,7,10,17</sub> | 6.1<br><sub>0,6,4,9,11</sub> |  | 4.1<br><sub>0,6,1,5,4</sub> |  | 1.1<br><sub>0,2,0,1,2</sub> |  | 0.1<br><sub>0,0,0,0,1</sub> |  | 0.7 | 0.7 | 0.9 | 11.3 |
| Kobe Sanders | 99% | 11.6<br><sub>19,12,5,3,6</sub> | 4.1<br><sub>9,6,0,0,0</sub> |  | 1.4<br><sub>3,0,0,0,2</sub> |  | 1.0<br><sub>1,0,0,0,0</sub> |  | 0.5<br><sub>3,2,0,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 6.5 |
| Gradey Dick | 58% | 9.4<br><sub>16,-,5,-,-</sub> | 3.9<br><sub>6,-,2,-,-</sub> |  | 1.5<br><sub>5,-,2,-,-</sub> |  | 0.5<br><sub>2,-,0,-,-</sub> |  | 0.3<br><sub>0,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.9 |
| Baba Miller | 63% | 7.8<br><sub>3,1,5,-,-</sub> | 3.9<br><sub>1,0,9,-,-</sub> |  | 1.3<br><sub>0,0,1,-,-</sub> |  | 0.9<br><sub>1,0,1,-,-</sub> |  | 0.2<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.0 |
| Jalen Pickett | 48% | 6.3<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |
| Blake Wesley | 52% | 6.2<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 4.1 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 36.0<br><sub>38,42,36,38,35</sub> | 26.4<br><sub>23,22,25,31,23</sub> | 26.5 · 25.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>2,5,0,5,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 6.3<br><sub>3,8,5,5,2</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>1,2,2,5,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.2 | 3.3 | 36.3 |
| Dillon Brooks | 99% | 30.1<br><sub>25,34,31,28,28</sub> | 16.1<br><sub>18,16,12,12,13</sub> | 14.5 · 14.5<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>3,5,6,3,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>3,7,4,3,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.0<br><sub>2,2,0,0,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.2 | 1.4 | 22.5 |
| Miles Bridges | 99% | 29.4<br><sub>25,35,25,30,31</sub> | 13.7<br><sub>18,14,2,13,14</sub> | 13.5 · 13.5<br><sub>o 51% · u 49%</sub> | 6.8<br><sub>9,11,8,5,7</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>4,5,4,0,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>1,2,0,1,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.5 | 1.1 | 23.6 |
| Jalen Green | 99% | 28.1<br><sub>25,37,35,19,24</sub> | 15.6<br><sub>14,25,16,5,15</sub> | 14.5 · 14.5<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>4,3,4,1,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>3,0,5,0,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>1,3,0,1,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.3 | 2.2 | 22.5 |
| Collin Gillespie | 99% | 26.2<br><sub>27,30,22,30,28</sub> | 10.9<br><sub>16,18,5,14,10</sub> | 10.5 · 10.5<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>4,3,4,9,6</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>5,3,2,3,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>3,3,0,2,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.1 | 1.4 | 18.5 |
| Oso Ighodaro | 99% | 26.1<br><sub>27,30,20,33,27</sub> | 7.3<br><sub>3,7,13,5,10</sub> | 7.5 · 7.5<br><sub>o 47% · u 53%</sub> | 6.0<br><sub>7,4,2,5,6</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 3.4<br><sub>3,1,2,7,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.7 | 1.3 | 16.8 |
| Jordan Goodwin | 99% | 20.8<br><sub>28,18,17,25,22</sub> | 8.1<br><sub>5,6,11,8,13</sub> | 8.5 · 8.5<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>9,2,5,4,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>4,2,0,5,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>1,2,2,2,3</sub> | 1.5<br><sub>o 46% · u 53%</sub> | 1.2 | 0.2 | 0.8 | 14.9 |
| Khaman Maluach | 99% | 18.0<br><sub>18,16,25,15,21</sub> | 7.1<br><sub>9,8,12,6,7</sub> | 7.5 · 6.5<br><sub>o 46% · u 54%</sub> | 5.7<br><sub>6,6,6,4,7</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 0.7<br><sub>1,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 10% · u 90%</sub> | 0.3 | 1.0 | 1.0 | 13.5 |
| Luke Kennard | 99% | 15.7<br><sub>15,14,19,11,14</sub> | 6.0<br><sub>5,4,8,6,0</sub> |  | 1.7<br><sub>0,1,1,2,0</sub> |  | 1.5<br><sub>0,2,2,1,1</sub> |  | 0.8<br><sub>1,0,1,2,0</sub> |  | 0.4 | 0.1 | 0.6 | 9.3 |
| Ryan Dunn | 99% | 13.1<br><sub>9,9,10,12,11</sub> | 3.8<br><sub>0,3,0,9,0</sub> |  | 3.2<br><sub>5,2,2,5,2</sub> |  | 1.0<br><sub>0,0,1,2,2</sub> |  | 0.3<br><sub>0,1,0,2,0</sub> |  | 0.5 | 0.3 | 0.5 | 8.0 |
| Rasheer Fleming | 30% | 7.1<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.1 |
| Jamaree Bouyea | 30% | 6.9<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.7 |
| Koa Peat | 48% | 6.0<br><sub>3,-,-,-,-</sub> | 3.0<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.7 |

</details>


### MIN @ POR
Out: Vit Krejci (POR), Damian Lillard (POR), Shaedon Sharpe (POR), Robert Williams III (POR), LaMelo Ball (MIN), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 113.0–112.1 | MIN 52% | 1.91 / 2.10 | POR +1.5 | 224.5 | POR -2.5 covers 41%; o217.5 65% |
| Expected (weighted by chance each plays) | 113.1–113.2 | MIN 50% | 1.99 / 2.01 | POR +0.5 | 226.5 | POR -2.5 covers 44%; o217.5 68% |
| if Deni Avdija plays | 113.0–114.0 | MIN 48% | 2.10 / 1.91 | POR -1.5 | 226.5 | POR -2.5 covers 46%; o217.5 69% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija (POR) | Questionable | 55% | 33.7 | 24.2 | 6.9 | 5.7 | 1.9 | 0.9 | 0.6 | 3.7 | 36.8 | full tables below |
| Chris Youngblood (POR) | Questionable | 55% | 15.3 | 6.3 | 2.0 | 1.1 | 0.9 | 0.5 | 0.2 | 0.8 | 9.4 | small |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 99% | 36.2<br><sub>34,30,35,37,38</sub> | 21.2<br><sub>19,23,16,27,34</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>2,3,3,4,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 4.4<br><sub>2,5,4,8,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>1,4,4,4,4</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.5 | 0.4 | 2.8 | 30.2 |
| Jaden McDaniels | 99% | 35.3<br><sub>36,34,37,29,29</sub> | 18.5<br><sub>25,34,32,13,6</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 5.8<br><sub>5,10,10,8,3</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 3.5<br><sub>4,6,5,2,2</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 1.5<br><sub>1,4,4,1,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.5 | 1.0 | 2.2 | 27.8 |
| Jonathan Kuminga | 91% | 33.6<br><sub>37,26,32,40,32</sub> | 16.1<br><sub>16,15,7,19,14</sub> | 13.5 · –<br><sub>o 54% · u 46%</sub> | 5.7<br><sub>4,5,5,6,5</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>2,4,1,1,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>2,1,0,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.7 | 2.1 | 24.3 |
| Rudy Gobert | 99% | 31.7<br><sub>32,27,32,35,26</sub> | 10.9<br><sub>7,7,9,13,15</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 10.4<br><sub>11,6,7,5,11</sub> | 10.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>2,3,0,6,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.3 | 1.5 | 23.6 |
| Terrence Shannon Jr. | 99% | 29.4<br><sub>26,24,20,30,30</sub> | 15.2<br><sub>15,17,8,14,12</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>5,1,2,6,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>2,5,3,4,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>3,2,0,0,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.1 | 1.8 | 22.1 |
| Bones Hyland | 99% | 23.6<br><sub>16,16,17,28,24</sub> | 13.5<br><sub>7,14,9,16,15</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>0,2,1,4,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 3.9<br><sub>4,6,2,4,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>1,4,1,4,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.4 | 1.8 | 19.8 |
| Trey Lyles | 99% | 22.0<br><sub>12,24,23,23,21</sub> | 7.1<br><sub>3,9,9,5,9</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>3,3,10,3,6</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>1,2,1,2,2</sub> |  | 0.9<br><sub>1,0,3,1,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.6 | 0.3 | 0.7 | 13.1 |
| Joan Beringer | 98% | 18.0<br><sub>16,19,16,13,22</sub> | 5.5<br><sub>0,0,4,2,4</sub> |  | 5.8<br><sub>4,4,5,4,6</sub> |  | 0.6<br><sub>0,0,1,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.6 | 0.7 | 11.9 |
| Zyon Pullin | 63% | 15.0<br><sub>-,2,-,5,19</sub> | 5.4<br><sub>-,4,-,0,7</sub> |  | 2.2<br><sub>-,2,-,0,4</sub> |  | 1.9<br><sub>-,1,-,0,3</sub> |  | 0.2<br><sub>-,0,-,0,0</sub> |  | 0.6 | 0.1 | 0.8 | 9.5 |
| Cody Williams | 38% | 7.3<br><sub>-,2,-,-,-</sub> | 0.1<br><sub>-,0,-,-,-</sub> |  | 1.0<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 1.5 |
| Rocco Zikarsky | 35% | 7.3<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.6 | 0.4 | 5.2 |
| Isaiah Evans | 38% | 6.4<br><sub>-,2,-,-,-</sub> | 2.8<br><sub>-,2,-,-,-</sub> |  | 1.2<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.4 |
| Johni Broome | 36% | 5.9<br><sub>-,2,-,-,-</sub> | 2.2<br><sub>-,0,-,-,-</sub> |  | 1.5<br><sub>-,1,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.1 |

</details>

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jrue Holiday | 99% | 34.9<br><sub>31,28,32,34,34</sub> | 20.6<br><sub>13,18,11,12,20</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 5.2<br><sub>9,2,6,4,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 6.3<br><sub>7,5,7,6,0</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>1,4,3,2,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.4 | 0.3 | 3.1 | 32.1 |
| Sidy Cissoko | 99% | 34.3<br><sub>23,24,30,30,36</sub> | 12.1<br><sub>11,5,16,4,18</sub> | 8.5 · –<br><sub>o 55% · u 45%</sub> | 4.8<br><sub>2,4,4,3,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.6<br><sub>1,0,2,2,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>3,1,4,0,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.7 | 1.6 | 19.5 |
| Scoot Henderson | 99% | 33.9<br><sub>23,26,23,31,34</sub> | 19.8<br><sub>3,17,10,18,20</sub> | 13.5 · –<br><sub>o 55% · u 45%</sub> | 4.0<br><sub>1,3,5,6,5</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 4.0<br><sub>1,3,1,7,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>0,3,1,2,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.3 | 3.1 | 27.8 |
| Toumani Camara | 99% | 33.9<br><sub>35,29,31,31,33</sub> | 14.1<br><sub>6,5,8,20,6</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>5,5,4,8,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>0,3,2,2,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>1,1,1,4,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.6 | 1.8 | 21.4 |
| Donovan Clingan | 99% | 32.1<br><sub>31,29,21,31,36</sub> | 15.1<br><sub>22,15,5,10,11</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 13.2<br><sub>13,18,8,12,13</sub> | 12.5<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>4,5,2,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>3,1,0,1,2</sub> |  | 0.8 | 2.5 | 1.9 | 31.3 |
| Ja Morant | 52% | 31.1<br><sub>-,-,-,-,28</sub> | 24.1<br><sub>-,-,-,-,24</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>-,-,-,-,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 7.7<br><sub>-,-,-,-,10</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.4 | 4.0 | 35.8 |
| Jayson Kent | 67% | 17.9<br><sub>3,14,6,15,-</sub> | 6.6<br><sub>0,9,0,3,-</sub> |  | 2.5<br><sub>1,2,3,2,-</sub> |  | 0.7<br><sub>0,1,0,0,-</sub> |  | 0.9<br><sub>0,3,0,1,-</sub> |  | 0.7 | 0.2 | 0.7 | 9.9 |
| Micah Potter | 63% | 17.2<br><sub>-,3,-,13,17</sub> | 7.4<br><sub>-,0,-,11,6</sub> |  | 4.7<br><sub>-,0,-,4,5</sub> |  | 1.0<br><sub>-,0,-,0,2</sub> |  | 0.9<br><sub>-,0,-,2,2</sub> |  | 0.4 | 0.4 | 0.8 | 13.0 |
| Branden Carlson | 84% | 15.4<br><sub>9,6,-,1,8</sub> | 4.6<br><sub>2,0,-,0,0</sub> |  | 3.6<br><sub>1,3,-,0,2</sub> |  | 0.7<br><sub>0,0,-,0,1</sub> |  | 0.4<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.7 | 0.8 | 9.0 |
| John Tonje | 52% | 11.9<br><sub>-,3,-,1,-</sub> | 4.5<br><sub>-,2,-,0,-</sub> |  | 2.4<br><sub>-,0,-,0,-</sub> |  | 1.3<br><sub>-,1,-,0,-</sub> |  | 0.5<br><sub>-,0,-,0,-</sub> |  | 0.5 | 0.2 | 0.5 | 8.1 |

</details>

<details><summary>if Deni Avdija plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu (MIN) | 99% | 36.2<br><sub>34,30,35,37,38</sub> | 21.2<br><sub>19,23,16,27,34</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>2,3,3,4,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 4.4<br><sub>2,5,4,8,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>1,4,4,4,4</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.5 | 0.4 | 2.8 | 30.2 |
| Jaden McDaniels (MIN) | 99% | 35.3<br><sub>36,34,37,29,29</sub> | 18.6<br><sub>25,34,32,13,6</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 5.8<br><sub>5,10,10,8,3</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 3.5<br><sub>4,6,5,2,2</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 1.5<br><sub>1,4,4,1,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.5 | 1.0 | 2.2 | 27.8 |
| Jonathan Kuminga (MIN) | 91% | 33.6<br><sub>37,26,32,40,32</sub> | 16.1<br><sub>16,15,7,19,14</sub> | 13.5 · –<br><sub>o 54% · u 46%</sub> | 5.7<br><sub>4,5,5,6,5</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>2,4,1,1,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>2,1,0,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.7 | 2.1 | 24.3 |
| Rudy Gobert (MIN) | 99% | 31.7<br><sub>32,27,32,35,26</sub> | 10.9<br><sub>7,7,9,13,15</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 10.5<br><sub>11,6,7,5,11</sub> | 10.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>2,3,0,6,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.3 | 1.5 | 23.6 |
| Terrence Shannon Jr. (MIN) | 99% | 29.5<br><sub>26,24,20,30,30</sub> | 15.2<br><sub>15,17,8,14,12</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>5,1,2,6,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>2,5,3,4,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>3,2,0,0,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.1 | 1.8 | 22.1 |
| Bones Hyland (MIN) | 99% | 23.6<br><sub>16,16,17,28,24</sub> | 13.5<br><sub>7,14,9,16,15</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>0,2,1,4,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 3.9<br><sub>4,6,2,4,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>1,4,1,4,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.4 | 1.8 | 19.8 |
| Trey Lyles (MIN) | 99% | 22.0<br><sub>12,24,23,23,21</sub> | 7.1<br><sub>3,9,9,5,9</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>3,3,10,3,6</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>1,2,1,2,2</sub> |  | 0.9<br><sub>1,0,3,1,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.6 | 0.3 | 0.7 | 13.0 |
| Joan Beringer (MIN) | 98% | 18.0<br><sub>16,19,16,13,22</sub> | 5.5<br><sub>0,0,4,2,4</sub> |  | 5.7<br><sub>4,4,5,4,6</sub> |  | 0.6<br><sub>0,0,1,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.6 | 0.7 | 11.8 |
| Zyon Pullin (MIN) | 63% | 14.9<br><sub>-,2,-,5,19</sub> | 5.4<br><sub>-,4,-,0,7</sub> |  | 2.1<br><sub>-,2,-,0,4</sub> |  | 1.9<br><sub>-,1,-,0,3</sub> |  | 0.2<br><sub>-,0,-,0,0</sub> |  | 0.6 | 0.1 | 0.8 | 9.4 |
| Cody Williams (MIN) | 38% | 7.5<br><sub>-,2,-,-,-</sub> | 0.1<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 1.5 |
| Rocco Zikarsky (MIN) | 35% | 7.3<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.6 | 0.4 | 5.1 |
| Isaiah Evans (MIN) | 38% | 6.4<br><sub>-,2,-,-,-</sub> | 2.7<br><sub>-,2,-,-,-</sub> |  | 1.2<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.3 |
| Johni Broome (MIN) | 36% | 5.9<br><sub>-,2,-,-,-</sub> | 2.2<br><sub>-,0,-,-,-</sub> |  | 1.5<br><sub>-,1,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.1 |
| Jrue Holiday (POR) | 99% | 34.0<br><sub>31,28,32,34,34</sub> | 17.4<br><sub>13,18,11,12,20</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 4.8<br><sub>9,2,6,4,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.3<br><sub>7,5,7,6,0</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>1,4,3,2,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.3 | 0.3 | 2.6 | 27.5 |
| Deni Avdija (POR) | 100% | 33.7<br><sub>36,30,36,37,15</sub> | 24.2<br><sub>20,31,33,26,7</sub> | 22.5 · – | 6.9<br><sub>9,3,12,7,7</sub> | 6.5 | 5.7<br><sub>5,7,7,7,0</sub> | 4.5 | 1.9<br><sub>2,5,5,0,0</sub> | 1.5 | 0.9 | 0.6 | 3.7 | 36.8 |
| Toumani Camara (POR) | 99% | 33.6<br><sub>35,29,31,31,33</sub> | 12.0<br><sub>6,5,8,20,6</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>5,5,4,8,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>0,3,2,2,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>1,1,1,4,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.6 | 1.4 | 18.7 |
| Sidy Cissoko (POR) | 99% | 33.1<br><sub>23,24,30,30,36</sub> | 10.1<br><sub>11,5,16,4,18</sub> | 8.5 · –<br><sub>o 55% · u 45%</sub> | 4.4<br><sub>2,4,4,3,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>1,0,2,2,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.4<br><sub>3,1,4,0,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.6 | 1.3 | 16.5 |
| Donovan Clingan (POR) | 99% | 32.5<br><sub>31,29,21,31,36</sub> | 13.3<br><sub>22,15,5,10,11</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 12.8<br><sub>13,18,8,12,13</sub> | 12.5<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>4,5,2,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>3,1,0,1,2</sub> |  | 0.7 | 2.7 | 1.6 | 28.9 |
| Scoot Henderson (POR) | 99% | 32.1<br><sub>23,26,23,31,34</sub> | 16.6<br><sub>3,17,10,18,20</sub> | 13.5 · –<br><sub>o 55% · u 45%</sub> | 3.6<br><sub>1,3,5,6,5</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 3.2<br><sub>1,3,1,7,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>0,3,1,2,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.3 | 2.5 | 23.4 |
| Ja Morant (POR) | 52% | 29.9<br><sub>-,-,-,-,28</sub> | 20.6<br><sub>-,-,-,-,24</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>-,-,-,-,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 6.7<br><sub>-,-,-,-,10</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.3 | 3.6 | 31.0 |
| Micah Potter (POR) | 63% | 14.8<br><sub>-,3,-,13,17</sub> | 6.0<br><sub>-,0,-,11,6</sub> |  | 3.9<br><sub>-,0,-,4,5</sub> |  | 0.8<br><sub>-,0,-,0,2</sub> |  | 0.7<br><sub>-,0,-,2,2</sub> |  | 0.3 | 0.3 | 0.7 | 10.7 |
| Jayson Kent (POR) | 67% | 13.6<br><sub>3,14,6,15,-</sub> | 4.4<br><sub>0,9,0,3,-</sub> |  | 1.9<br><sub>1,2,3,2,-</sub> |  | 0.5<br><sub>0,1,0,0,-</sub> |  | 0.6<br><sub>0,3,0,1,-</sub> |  | 0.5 | 0.1 | 0.5 | 6.8 |
| Branden Carlson (POR) | 84% | 10.9<br><sub>9,6,-,1,8</sub> | 2.9<br><sub>2,0,-,0,0</sub> |  | 2.5<br><sub>1,3,-,0,2</sub> |  | 0.5<br><sub>0,0,-,0,1</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.5 | 0.6 | 5.9 |
| John Tonje (POR) | 52% | 7.7<br><sub>-,3,-,1,-</sub> | 3.0<br><sub>-,2,-,0,-</sub> |  | 1.6<br><sub>-,0,-,0,-</sub> |  | 0.8<br><sub>-,1,-,0,-</sub> |  | 0.3<br><sub>-,0,-,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.4 |

</details>


### UTA @ GSW
Out: Jimmy Butler III (GSW), Stephen Curry (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW), Jaren Jackson Jr. (UTA), Lauri Markkanen (UTA), Svi Mykhailiuk (UTA)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ace Bailey PRA over 21.5 (22+) | UTA @ GSW | draftkings | 1.96 | 1.95 | 1.80 | 55.6% | 49.9% | 51.2% | +0.4% | +9.1% | 0.1% |

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 36.0<br><sub>36,26,33,38,39</sub> | 22.7<br><sub>14,15,14,25,32</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>3,5,4,4,3</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 6.9<br><sub>6,7,2,4,5</sub> | 5.5<br><sub>o 58% · u 42%</sub> | 2.7<br><sub>0,2,2,5,7</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.2 | 3.6 | 33.8 |
| Darryn Peterson | 99% | 32.6<br><sub>32,25,29,34,33</sub> | 17.4<br><sub>20,6,13,20,19</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>10,3,6,5,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.5<br><sub>8,5,5,3,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>0,0,0,1,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.5 | 2.5 | 26.6 |
| Ace Bailey | 99% | 32.5<br><sub>24,33,33,24,34</sub> | 15.5<br><sub>7,16,18,8,18</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>7,5,5,3,6</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>1,2,1,1,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 2.0<br><sub>0,3,1,1,4</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.8 | 2.1 | 23.3 |
| Josh Green | 98% | 24.5<br><sub>29,23,19,24,29</sub> | 5.9<br><sub>8,0,8,0,6</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>4,1,2,3,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>0,0,1,1,2</sub> |  | 0.8<br><sub>2,0,2,0,1</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 0.9 | 0.2 | 0.8 | 9.8 |
| Jusuf Nurkic | 88% | 22.9<br><sub>-,-,-,18,21</sub> | 10.1<br><sub>-,-,-,5,10</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 9.2<br><sub>-,-,-,6,13</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>-,-,-,11,13</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 0.7<br><sub>-,-,-,1,2</sub> |  | 1.0 | 0.6 | 2.0 | 24.2 |
| Brice Sensabaugh | 99% | 22.0<br><sub>26,17,17,20,26</sub> | 12.9<br><sub>18,10,6,12,12</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>3,3,4,4,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>1,2,1,3,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.9<br><sub>5,2,0,2,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.7 | 0.2 | 1.8 | 18.5 |
| Jaxson Hayes | 91% | 21.0<br><sub>28,12,-,22,20</sub> | 8.0<br><sub>18,8,-,12,1</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 5.5<br><sub>14,3,-,5,6</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.2<br><sub>0,1,-,1,2</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.7 | 0.8 | 1.1 | 14.7 |
| Mo Bamba | 96% | 18.2<br><sub>20,23,29,-,4</sub> | 5.9<br><sub>2,6,6,-,2</sub> |  | 6.2<br><sub>2,10,7,-,2</sub> |  | 0.9<br><sub>0,1,2,-,0</sub> |  | 0.3<br><sub>0,0,0,-,0</sub> |  | 0.4 | 1.2 | 0.8 | 13.1 |
| Josh Okogie | 98% | 17.0<br><sub>17,14,9,12,20</sub> | 4.7<br><sub>3,1,0,1,8</sub> |  | 2.5<br><sub>2,4,0,0,2</sub> |  | 0.9<br><sub>2,0,0,0,0</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.9 | 0.2 | 0.7 | 8.2 |
| Isaiah Collier | 52% | 16.2<br><sub>-,13,18,-,-</sub> | 7.3<br><sub>-,10,4,-,-</sub> |  | 2.3<br><sub>-,2,2,-,-</sub> |  | 4.3<br><sub>-,7,1,-,-</sub> |  | 0.3<br><sub>-,1,0,-,-</sub> |  | 0.7 | 0.2 | 1.4 | 13.8 |
| Kyle Filipowski | 72% | 15.1<br><sub>-,9,24,21,14</sub> | 7.9<br><sub>-,2,21,6,4</sub> |  | 4.8<br><sub>-,4,12,6,7</sub> |  | 2.0<br><sub>-,3,4,5,2</sub> |  | 0.6<br><sub>-,0,1,0,0</sub> |  | 0.6 | 0.3 | 1.1 | 14.7 |
| Cam Thomas | 3% | 14.3 | 8.3 |  | 1.3 |  | 1.8 |  | 0.7 |  | 0.4 | 0.1 | 1.2 | 11.4 |

</details>

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 98% | 32.7<br><sub>32,38,32,35,34</sub> | 18.2<br><sub>15,18,13,16,24</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>3,7,2,4,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 4.0<br><sub>2,2,6,4,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>0,4,3,3,5</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.3 | 1.7 | 27.1 |
| Yaxel Lendeborg | 99% | 32.0<br><sub>33,34,31,30,38</sub> | 19.9<br><sub>11,12,15,18,26</sub> | 21.5 · –<br><sub>o 46% · u 54%</sub> | 7.3<br><sub>8,8,8,7,8</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>7,3,2,2,6</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>1,1,0,1,3</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.8 | 2.7 | 31.1 |
| Draymond Green | 98% | 25.6<br><sub>-,27,26,27,26</sub> | 6.4<br><sub>-,9,6,3,6</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>-,6,4,5,5</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 5.6<br><sub>-,3,11,2,2</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 0.8<br><sub>-,3,2,0,2</sub> | 0.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.6 | 2.0 | 17.0 |
| De'Anthony Melton | 99% | 25.4<br><sub>25,27,27,27,30</sub> | 12.4<br><sub>9,2,24,17,3</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>1,3,4,7,6</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 3.6<br><sub>5,7,7,3,9</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>1,0,8,5,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.5 | 0.5 | 1.8 | 20.0 |
| Charles Bassey | 98% | 19.4<br><sub>25,26,22,23,23</sub> | 10.2<br><sub>16,13,10,12,17</sub> | 12.5 · –<br><sub>o 42% · u 58%</sub> | 7.7<br><sub>13,9,7,5,12</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 1.0<br><sub>1,3,1,2,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.3 | 1.3 | 18.9 |
| Gui Santos | 98% | 17.1<br><sub>23,23,24,8,17</sub> | 8.1<br><sub>8,13,22,5,4</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>3,5,3,2,0</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>0,3,1,0,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.7<br><sub>0,3,2,1,0</sub> | 0.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.3 | 1.0 | 13.4 |
| Georges Niang | 98% | 17.0<br><sub>15,8,19,14,20</sub> | 8.1<br><sub>5,0,11,0,9</sub> |  | 2.6<br><sub>2,1,3,0,4</sub> |  | 1.2<br><sub>0,0,2,0,2</sub> |  | 1.2<br><sub>1,0,3,0,3</sub> |  | 0.4 | 0.1 | 0.7 | 11.9 |
| Al Horford | 99% | 16.6<br><sub>17,18,13,20,16</sub> | 5.7<br><sub>3,7,2,6,2</sub> |  | 3.9<br><sub>2,3,2,9,7</sub> |  | 1.9<br><sub>2,2,2,4,1</sub> |  | 0.8<br><sub>0,1,0,2,0</sub> |  | 0.5 | 0.9 | 0.5 | 11.5 |
| Will Richard | 99% | 16.4<br><sub>27,17,17,22,9</sub> | 5.7<br><sub>15,3,3,2,3</sub> |  | 2.1<br><sub>5,2,2,2,2</sub> |  | 1.1<br><sub>0,2,1,2,1</sub> |  | 0.6<br><sub>1,1,1,0,1</sub> |  | 0.8 | 0.1 | 0.6 | 8.9 |
| Brandon Williams | 91% | 15.9<br><sub>-,-,13,13,14</sub> | 10.5<br><sub>-,-,14,6,9</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>-,-,2,2,3</sub> |  | 2.8<br><sub>-,-,3,2,5</sub> |  | 0.5<br><sub>-,-,0,1,1</sub> | 0.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.3 | 1.3 | 15.4 |
| Gary Payton II | 93% | 14.5<br><sub>24,13,17,17,12</sub> | 6.7<br><sub>2,8,9,7,2</sub> |  | 2.6<br><sub>1,1,3,3,1</sub> |  | 1.1<br><sub>1,0,1,2,1</sub> |  | 0.4<br><sub>0,0,1,1,0</sub> |  | 0.9 | 0.2 | 0.6 | 10.5 |
| LJ Cryer | 63% | 8.4<br><sub>12,11,-,2,-</sub> | 4.3<br><sub>9,3,-,2,-</sub> |  | 0.7<br><sub>0,0,-,0,-</sub> |  | 0.9<br><sub>1,2,-,0,-</sub> |  | 0.6<br><sub>1,1,-,0,-</sub> |  | 0.2 | 0.0 | 0.3 | 6.0 |
| Graham Ike | 72% | 7.0<br><sub>4,-,-,-,-</sub> | 3.3<br><sub>5,-,-,-,-</sub> |  | 1.7<br><sub>0,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 5.8 |
| Malevy Leons | 52% | 5.9<br><sub>4,-,-,2,-</sub> | 1.9<br><sub>0,-,-,0,-</sub> |  | 1.2<br><sub>2,-,-,0,-</sub> |  | 0.4<br><sub>1,-,-,0,-</sub> |  | 0.0<br><sub>0,-,-,0,-</sub> |  | 0.3 | 0.2 | 0.3 | 3.5 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-01/`._
