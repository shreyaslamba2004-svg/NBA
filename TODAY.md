# NBA model · Sat 05 Dec 2026 (US date)

Updated **Sat 05 Dec, 10:01 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-05/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| MEM @ POR | player points | Scoot Henderson projected 19.7 pts vs DraftKings line 14.5 | minutes 35 vs 25 this season; scoring 0.57/min vs 0.47 this season, 0.57 last season; teammates out: Krejci, Lillard, Sharpe (~69 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Neemias Queta REB over 11.5 (12+) | BOS @ DET | draftkings | 12.20 | 10.96 | 6.96 | 14.4% | 7.7% | 9.1% | +11.3% | +75.4% | 0.2% |
| Donovan Clingan REB over 19.5 (20+) | MEM @ POR | draftkings | 15.60 | 14.16 | 9.17 | 10.9% | 6.0% | 7.1% | +10.2% | +70.0% | 0.2% |
| Donovan Clingan PR over 39.5 (40+) | MEM @ POR | draftkings | 17.80 | 16.42 | 10.98 | 9.1% | 5.2% | 6.1% | +8.4% | +62.2% | 0.1% |
| Donovan Clingan REB over 17.5 (18+) | MEM @ POR | draftkings | 8.20 | 7.62 | 5.18 | 19.3% | 11.4% | 13.1% | +7.6% | +58.4% | 0.3% |
| Neemias Queta REB over 13.5 (14+) | BOS @ DET | draftkings | 24.00 | 22.57 | 15.71 | 6.4% | 3.9% | 4.4% | +6.4% | +52.7% | 0.1% |
| Neemias Queta REB over 9.5 (10+) | BOS @ DET | draftkings | 5.43 | 5.11 | 3.58 | 28.0% | 17.2% | 19.6% | +6.2% | +51.9% | 0.4% |
| Donovan Clingan AST over 5.5 (6+) | MEM @ POR | draftkings | 19.20 | 18.21 | 12.91 | 7.7% | 4.9% | 5.5% | +5.5% | +48.7% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Scoot Henderson AST over 2.5 (3+) | MEM @ POR | draftkings | 2.43 | Jrue Holiday | 74.7% | 57.6% | +7.5% |
| Jrue Holiday AST over 5.5 (6+) | MEM @ POR | draftkings | 3.74 | Jrue Holiday | void | 41.3% | +6.6% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| BOS @ DET | Sun 06 Dec 11:30 | 106.9–105.3 | BOS 55% | 1.82 / 2.22 | DET +2.5 | 212.5 | DET +5.5 covers 60%; o206.5 62% |
| MEM @ POR | Sun 06 Dec 14:00 | 110.3–113.1 | MEM 42% | 2.39 / 1.72 | POR -3.5 | 223.5 | POR -4.5 covers 46%; o223.5 50% |

### BOS @ DET
Out: Cade Cunningham (DET), Jalen Duren (DET), Taurean Prince (DET)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 106.9–105.3 | BOS 55% | 1.82 / 2.22 | DET +2.5 | 212.5 | DET +5.5 covers 60%; o206.5 62% |
| Expected (weighted by chance each plays) | 106.9–105.4 | BOS 54% | 1.85 / 2.17 | DET +1.5 | 211.5 | DET +5.5 covers 61%; o206.5 61% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Isaac Jones (DET) | Questionable | 55% | 5.4 | 6.1 | 1.2 | 0.3 | 0.1 | 0.1 | 0.3 | 0.3 | 7.6 | small |
| Ebuka Okorie (DET) | Questionable | 55% | 6.0 | 2.4 | 0.7 | 0.8 | 0.1 | 0.2 | 0.1 | 0.4 | 3.9 | small |

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 35.6<br><sub>37,38,31,33,38</sub> | 25.1<br><sub>41,20,23,22,17</sub> | 26.5 · –<br><sub>o 49% · u 51%</sub> | 8.7<br><sub>6,9,7,7,11</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 5.9<br><sub>8,5,7,10,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>6,1,1,2,0</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.5 | 3.3 | 39.6 |
| Paul George | 84% | 30.0<br><sub>33,29,26,-,33</sub> | 16.8<br><sub>28,8,12,-,21</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>4,3,3,-,1</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 3.1<br><sub>9,1,4,-,5</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>6,2,1,-,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.4 | 0.4 | 2.4 | 24.8 |
| Derrick White | 91% | 29.3<br><sub>30,31,27,28,28</sub> | 12.3<br><sub>6,13,14,12,18</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>7,3,5,2,2</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 3.8<br><sub>5,0,5,8,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>2,2,2,2,4</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.8 | 1.6 | 19.4 |
| Payton Pritchard | 99% | 27.6<br><sub>28,35,27,27,26</sub> | 12.2<br><sub>14,10,9,17,16</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>4,3,2,1,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 3.5<br><sub>2,4,9,2,5</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>4,2,3,4,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.6 | 0.1 | 1.4 | 18.7 |
| Neemias Queta | 99% | 23.7<br><sub>25,33,21,21,24</sub> | 10.1<br><sub>21,11,12,12,12</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 7.7<br><sub>5,22,6,5,5</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>2,3,0,2,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.5 | 19.2 |
| Sam Hauser | 99% | 19.8<br><sub>22,25,27,14,19</sub> | 6.9<br><sub>4,8,8,6,9</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>3,2,5,3,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 0.9<br><sub>1,0,1,2,1</sub> |  | 1.2<br><sub>1,2,2,2,3</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.4 | 0.2 | 0.2 | 10.7 |
| Baylor Scheierman | 99% | 16.3<br><sub>19,12,18,21,16</sub> | 5.3<br><sub>8,3,10,19,2</sub> | 5.5 · –<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>4,3,2,6,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.0<br><sub>1,0,1,3,0</sub> |  | 0.7<br><sub>2,1,2,3,0</sub> |  | 0.6 | 0.1 | 0.7 | 9.4 |
| Mitchell Robinson | 99% | 15.9<br><sub>-,-,-,20,18</sub> | 4.3<br><sub>-,-,-,5,2</sub> | 5.5 · –<br><sub>o 44% · u 56%</sub> | 5.5<br><sub>-,-,-,8,5</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 0.6<br><sub>-,-,-,0,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.9 | 0.7 | 10.4 |
| Jordan Walsh | 72% | 12.2<br><sub>5,-,-,17,18</sub> | 3.6<br><sub>0,-,-,17,2</sub> |  | 2.3<br><sub>2,-,-,3,5</sub> |  | 0.5<br><sub>1,-,-,0,0</sub> |  | 0.3<br><sub>0,-,-,2,0</sub> |  | 0.4 | 0.2 | 0.4 | 6.3 |
| Hugo Gonzalez | 99% | 12.2<br><sub>9,16,17,30,10</sub> | 3.4<br><sub>0,9,0,6,3</sub> |  | 2.3<br><sub>5,3,0,7,1</sub> |  | 0.6<br><sub>0,1,1,4,2</sub> |  | 0.3<br><sub>0,1,0,1,1</sub> |  | 0.4 | 0.3 | 0.6 | 6.2 |
| Luka Garza | 99% | 10.0<br><sub>18,15,15,7,6</sub> | 4.2<br><sub>7,4,6,2,0</sub> |  | 2.1<br><sub>4,2,0,1,0</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.4<br><sub>1,0,2,0,0</sub> |  | 0.3 | 0.2 | 0.5 | 7.0 |
| Mike Conley | 64% | 8.4<br><sub>-,-,7,11,5</sub> | 2.8<br><sub>-,-,6,5,3</sub> |  | 0.9<br><sub>-,-,1,0,1</sub> |  | 1.2<br><sub>-,-,0,5,1</sub> |  | 0.3<br><sub>-,-,2,1,1</sub> |  | 0.4 | 0.1 | 0.4 | 5.0 |
| Devin Carter | 66% | 7.8<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 5.7 |
| Ron Harper Jr. | 66% | 6.8<br><sub>8,6,12,11,-</sub> | 2.6<br><sub>2,0,5,2,-</sub> |  | 0.8<br><sub>0,1,1,0,-</sub> |  | 0.3<br><sub>0,0,0,0,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |
| Dillon Mitchell | 35% | 6.6<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 0.8 |
| Chris Cenac Jr. | 52% | 6.4<br><sub>6,-,12,-,-</sub> | 2.2<br><sub>0,-,0,-,-</sub> |  | 1.8<br><sub>2,-,5,-,-</sub> |  | 0.3<br><sub>1,-,2,-,-</sub> |  | 0.1<br><sub>0,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 4.4 |
| Amari Williams | 23% | 5.1<br><sub>-,-,-,-,-</sub> | 1.3<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 3.1 |

</details>

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 32.7<br><sub>35,28,34,33,35</sub> | 14.9<br><sub>15,13,9,4,24</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>4,2,4,4,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 5.3<br><sub>10,3,4,2,4</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>1,3,1,0,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.2 | 2.3 | 24.0 |
| Ausar Thompson | 99% | 30.8<br><sub>31,26,36,29,33</sub> | 10.9<br><sub>6,12,11,10,11</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 7.4<br><sub>10,6,7,3,4</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 5.5<br><sub>7,4,7,6,6</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.5 | 1.1 | 2.1 | 23.9 |
| Duncan Robinson | 98% | 28.0<br><sub>-,-,-,21,27</sub> | 12.9<br><sub>-,-,-,6,12</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>-,-,-,2,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 2.1<br><sub>-,-,-,2,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.4<br><sub>-,-,-,2,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.7 | 0.2 | 1.1 | 17.4 |
| Kevin Huerter | 98% | 27.8<br><sub>32,24,27,-,26</sub> | 11.4<br><sub>13,6,12,-,6</sub> | 8.5 · –<br><sub>o 55% · u 45%</sub> | 3.4<br><sub>6,2,2,-,8</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 3.4<br><sub>5,5,3,-,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>1,0,2,-,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.8 | 0.6 | 1.5 | 18.2 |
| Isaiah Joe | 98% | 27.1<br><sub>30,27,33,31,36</sub> | 13.9<br><sub>21,22,23,18,15</sub> | 16.5 · –<br><sub>o 44% · u 56%</sub> | 2.8<br><sub>4,1,2,8,0</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.4<br><sub>0,3,4,10,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>5,5,4,4,4</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.2 | 1.1 | 19.2 |
| John Collins | 99% | 25.2<br><sub>26,25,24,30,23</sub> | 11.5<br><sub>12,12,5,33,8</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>4,8,3,4,3</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.0<br><sub>0,1,1,1,1</sub> |  | 1.2<br><sub>2,1,0,6,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.6 | 0.7 | 1.6 | 17.7 |
| Paul Reed | 84% | 24.3<br><sub>22,23,28,-,25</sub> | 11.6<br><sub>9,14,16,-,9</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 6.8<br><sub>6,7,4,-,7</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>1,1,3,-,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.3<br><sub>0,2,1,-,0</sub> |  | 1.1 | 1.0 | 1.5 | 20.4 |
| Javonte Green | 99% | 17.6<br><sub>27,28,18,20,8</sub> | 6.9<br><sub>6,10,9,14,0</sub> |  | 2.6<br><sub>2,11,1,3,3</sub> |  | 0.6<br><sub>1,0,0,1,0</sub> |  | 1.0<br><sub>2,1,1,2,0</sub> |  | 0.8 | 0.3 | 0.5 | 10.1 |
| Ronald Holland II | 98% | 16.3<br><sub>17,20,20,22,13</sub> | 6.4<br><sub>13,7,16,3,6</sub> |  | 3.5<br><sub>3,7,3,2,3</sub> |  | 1.3<br><sub>1,1,0,6,2</sub> |  | 0.6<br><sub>2,1,2,0,0</sub> |  | 0.6 | 0.4 | 1.0 | 11.2 |
| Elijah Harkless | 80% | 14.6<br><sub>14,27,12,16,14</sub> | 5.4<br><sub>7,14,0,3,6</sub> |  | 1.9<br><sub>1,4,2,3,1</sub> |  | 3.7<br><sub>2,8,5,6,2</sub> |  | 0.5<br><sub>2,2,0,1,1</sub> |  | 0.5 | 0.1 | 0.9 | 10.9 |
| Chaz Lanier | 58% | 8.5<br><sub>7,13,-,20,-</sub> | 3.0<br><sub>2,3,-,11,-</sub> |  | 0.7<br><sub>2,1,-,0,-</sub> |  | 0.5<br><sub>0,1,-,1,-</sub> |  | 0.4<br><sub>0,1,-,3,-</sub> |  | 0.1 | 0.0 | 0.1 | 4.1 |
| Tolu Smith | 52% | 8.0<br><sub>-,-,7,18,-</sub> | 3.4<br><sub>-,-,0,10,-</sub> |  | 2.7<br><sub>-,-,3,8,-</sub> |  | 0.5<br><sub>-,-,0,1,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.3 | 0.5 | 6.5 |

</details>


### MEM @ POR
Out: Vit Krejci (POR), Damian Lillard (POR), Shaedon Sharpe (POR), Cameron Boozer (MEM), Jerami Grant (MEM), GG Jackson (MEM), Scotty Pippen Jr. (MEM)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.3–113.1 | MEM 42% | 2.39 / 1.72 | POR -3.5 | 223.5 | POR -4.5 covers 46%; o223.5 50% |
| Expected (weighted by chance each plays) | 110.0–115.0 | MEM 36% | 2.80 / 1.56 | POR -5.5 | 224.5 | POR -4.5 covers 52%; o223.5 52% |
| if Jrue Holiday plays | 110.5–115.9 | MEM 35% | 2.86 / 1.54 | POR -5.5 | 226.5 | POR -4.5 covers 53%; o223.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Robert Williams III (POR) | Questionable | 55% | 18.3 | 6.9 | 7.1 | 1.2 | 0.1 | 0.6 | 1.6 | 0.9 | 15.2 | small |
| Jrue Holiday (POR) | Questionable | 55% | 32.0 | 16.0 | 4.5 | 5.2 | 2.4 | 1.2 | 0.3 | 2.5 | 25.8 | full tables below |

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward | 99% | 30.5<br><sub>26,28,31,29,32</sub> | 17.0<br><sub>14,22,16,24,12</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 7.4<br><sub>10,3,13,3,10</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>1,3,4,4,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>0,2,1,4,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.3 | 0.5 | 2.1 | 27.8 |
| Ty Jerome | 99% | 28.6<br><sub>25,27,27,27,28</sub> | 20.6<br><sub>17,18,11,12,17</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>5,1,3,4,4</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 4.6<br><sub>7,3,4,4,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>1,2,1,0,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.3 | 0.2 | 2.6 | 28.4 |
| Jaylen Wells | 99% | 26.6<br><sub>27,25,27,27,23</sub> | 10.9<br><sub>19,10,13,5,10</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>6,3,4,4,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>1,2,1,0,2</sub> |  | 1.5<br><sub>3,1,3,1,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.2 | 0.8 | 15.4 |
| Cam Spencer | 99% | 26.3<br><sub>24,28,26,27,28</sub> | 12.6<br><sub>16,16,6,21,10</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>0,6,4,0,7</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 5.5<br><sub>4,4,6,7,5</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>2,2,1,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.2 | 1.7 | 21.1 |
| Kris Murray | 96% | 26.0<br><sub>32,29,33,30,30</sub> | 5.8<br><sub>8,6,15,7,3</sub> | 7.5 · –<br><sub>o 42% · u 58%</sub> | 3.9<br><sub>4,6,1,7,7</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>3,2,3,3,0</sub> |  | 0.6<br><sub>0,0,1,1,0</sub> |  | 1.4 | 0.6 | 0.8 | 11.1 |
| Taylor Hendricks | 96% | 21.8<br><sub>25,20,23,23,22</sub> | 9.2<br><sub>5,7,14,13,12</sub> |  | 4.2<br><sub>0,3,3,6,4</sub> |  | 1.0<br><sub>1,0,0,2,0</sub> |  | 1.0<br><sub>0,1,3,3,2</sub> |  | 1.0 | 0.5 | 1.0 | 14.4 |
| Zach Edey | 91% | 18.6<br><sub>9,12,-,-,22</sub> | 8.5<br><sub>7,5,-,-,8</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 6.7<br><sub>4,6,-,-,5</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 0.9<br><sub>2,0,-,-,0</sub> |  | 0.1<br><sub>0,0,-,-,0</sub> |  | 0.5 | 1.0 | 1.3 | 16.1 |
| Javon Small | 98% | 18.1<br><sub>17,17,15,15,16</sub> | 8.3<br><sub>8,19,2,4,4</sub> |  | 2.6<br><sub>2,1,1,5,3</sub> |  | 3.0<br><sub>1,2,2,4,1</sub> |  | 0.9<br><sub>2,3,0,0,1</sub> |  | 0.8 | 0.2 | 1.2 | 13.9 |
| Isaiah Stewart | 99% | 17.7<br><sub>14,-,19,23,18</sub> | 9.1<br><sub>10,-,14,9,6</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>3,-,7,7,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 0.8<br><sub>1,-,0,0,0</sub> |  | 0.7<br><sub>2,-,2,1,0</sub> |  | 0.4 | 0.8 | 1.0 | 13.7 |
| Jahmai Mashack | 72% | 13.7<br><sub>4,-,19,12,16</sub> | 3.3<br><sub>0,-,3,0,5</sub> |  | 1.7<br><sub>0,-,2,3,4</sub> |  | 1.4<br><sub>0,-,2,0,3</sub> |  | 0.2<br><sub>0,-,0,0,1</sub> |  | 0.8 | 0.3 | 0.8 | 6.5 |
| Olivier-Maxence Prosper | 72% | 13.3<br><sub>19,18,7,12,-</sub> | 6.3<br><sub>9,5,0,0,-</sub> |  | 2.5<br><sub>4,3,2,1,-</sub> |  | 0.7<br><sub>2,0,0,2,-</sub> |  | 0.5<br><sub>1,1,0,0,-</sub> |  | 0.6 | 0.2 | 0.7 | 9.5 |
| Lawson Lovering | 72% | 8.6<br><sub>-,20,13,14,3</sub> | 2.4<br><sub>-,2,1,2,2</sub> |  | 2.0<br><sub>-,3,2,3,0</sub> |  | 0.4<br><sub>-,1,0,1,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.6 | 4.8 |
| Quinten Post | 52% | 8.3<br><sub>14,14,-,-,-</sub> | 3.5<br><sub>0,4,-,-,-</sub> |  | 1.8<br><sub>4,5,-,-,-</sub> |  | 0.4<br><sub>0,2,-,-,-</sub> |  | 0.3<br><sub>0,1,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.7 |

</details>

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Toumani Camara | 99% | 34.8<br><sub>31,31,33,38,34</sub> | 14.3<br><sub>8,20,6,26,18</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 5.4<br><sub>4,8,5,4,8</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>2,2,1,0,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>1,4,0,6,4</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.3 | 0.7 | 1.6 | 21.8 |
| Scoot Henderson | 99% | 34.6<br><sub>23,31,34,28,33</sub> | 19.7<br><sub>10,18,20,11,26</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>5,6,5,3,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 4.1<br><sub>1,7,4,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.4<br><sub>1,2,2,0,4</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.5 | 2.8 | 27.7 |
| Deni Avdija | 91% | 34.0<br><sub>36,37,15,35,33</sub> | 25.4<br><sub>33,26,7,20,27</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 7.7<br><sub>12,7,7,15,8</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 7.2<br><sub>7,7,0,7,10</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>5,0,0,0,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.0 | 0.7 | 4.0 | 40.3 |
| Sidy Cissoko | 99% | 33.3<br><sub>30,30,36,25,28</sub> | 10.3<br><sub>16,4,18,4,2</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>4,3,6,3,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>2,2,0,1,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>4,0,2,0,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.6 | 1.3 | 17.6 |
| Donovan Clingan | 99% | 32.8<br><sub>21,31,36,35,31</sub> | 15.1<br><sub>5,10,11,17,13</sub> | 11.5 · –<br><sub>o 54% · u 46%</sub> | 14.1<br><sub>8,12,13,13,14</sub> | 11.5<br><sub>o 55% · u 45%</sub> | 3.0<br><sub>2,2,2,3,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.2<br><sub>0,1,2,0,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.8 | 2.6 | 1.8 | 32.1 |
| Ja Morant | 66% | 30.9<br><sub>-,-,28,29,26</sub> | 21.5<br><sub>-,-,24,12,14</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>-,-,3,4,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 7.8<br><sub>-,-,10,3,4</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>-,-,2,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.4 | 3.5 | 33.1 |
| Micah Potter | 72% | 17.2<br><sub>-,13,17,12,16</sub> | 6.9<br><sub>-,11,6,0,3</sub> |  | 4.9<br><sub>-,4,5,4,5</sub> |  | 1.1<br><sub>-,0,2,0,3</sub> |  | 0.9<br><sub>-,2,2,0,0</sub> |  | 0.4 | 0.4 | 0.7 | 13.0 |
| Chris Youngblood | 91% | 17.0<br><sub>-,-,-,-,8</sub> | 6.8<br><sub>-,-,-,-,0</sub> |  | 2.2<br><sub>-,-,-,-,2</sub> |  | 1.2<br><sub>-,-,-,-,0</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.2 | 0.7 | 10.2 |
| Jayson Kent | 64% | 16.3<br><sub>6,15,-,-,6</sub> | 5.7<br><sub>0,3,-,-,3</sub> |  | 2.5<br><sub>3,2,-,-,2</sub> |  | 0.7<br><sub>0,0,-,-,0</sub> |  | 0.8<br><sub>0,1,-,-,1</sub> |  | 0.6 | 0.2 | 0.6 | 8.9 |
| Branden Carlson | 67% | 13.0<br><sub>-,1,8,9,-</sub> | 3.7<br><sub>-,0,0,4,-</sub> |  | 3.3<br><sub>-,0,2,2,-</sub> |  | 0.6<br><sub>-,0,1,0,-</sub> |  | 0.3<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.6 | 0.6 | 7.7 |
| John Tonje | 52% | 8.8<br><sub>-,1,-,-,-</sub> | 2.9<br><sub>-,0,-,-,-</sub> |  | 1.8<br><sub>-,0,-,-,-</sub> |  | 0.9<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.6 |

</details>

<details><summary>if Jrue Holiday plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward (MEM) | 99% | 30.5<br><sub>26,28,31,29,32</sub> | 17.0<br><sub>14,22,16,24,12</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 7.5<br><sub>10,3,13,3,10</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>1,3,4,4,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>0,2,1,4,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.3 | 0.5 | 2.1 | 27.8 |
| Ty Jerome (MEM) | 99% | 28.7<br><sub>25,27,27,27,28</sub> | 20.8<br><sub>17,18,11,12,17</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>5,1,3,4,4</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 4.6<br><sub>7,3,4,4,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>1,2,1,0,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.3 | 0.2 | 2.6 | 28.6 |
| Jaylen Wells (MEM) | 99% | 26.6<br><sub>27,25,27,27,23</sub> | 10.9<br><sub>19,10,13,5,10</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>6,3,4,4,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>1,2,1,0,2</sub> |  | 1.5<br><sub>3,1,3,1,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.2 | 0.8 | 15.5 |
| Cam Spencer (MEM) | 99% | 26.3<br><sub>24,28,26,27,28</sub> | 12.7<br><sub>16,16,6,21,10</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>0,6,4,0,7</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 5.6<br><sub>4,4,6,7,5</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>2,2,1,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.2 | 1.6 | 21.2 |
| Kris Murray (MEM) | 96% | 26.1<br><sub>32,29,33,30,30</sub> | 5.8<br><sub>8,6,15,7,3</sub> | 7.5 · –<br><sub>o 42% · u 58%</sub> | 3.8<br><sub>4,6,1,7,7</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>3,2,3,3,0</sub> |  | 0.6<br><sub>0,0,1,1,0</sub> |  | 1.4 | 0.6 | 0.8 | 11.1 |
| Taylor Hendricks (MEM) | 96% | 21.8<br><sub>25,20,23,23,22</sub> | 9.2<br><sub>5,7,14,13,12</sub> |  | 4.2<br><sub>0,3,3,6,4</sub> |  | 1.0<br><sub>1,0,0,2,0</sub> |  | 1.0<br><sub>0,1,3,3,2</sub> |  | 1.0 | 0.5 | 1.1 | 14.4 |
| Zach Edey (MEM) | 91% | 18.6<br><sub>9,12,-,-,22</sub> | 8.5<br><sub>7,5,-,-,8</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 6.7<br><sub>4,6,-,-,5</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 0.9<br><sub>2,0,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.5 | 1.0 | 1.2 | 16.1 |
| Javon Small (MEM) | 98% | 18.0<br><sub>17,17,15,15,16</sub> | 8.2<br><sub>8,19,2,4,4</sub> |  | 2.5<br><sub>2,1,1,5,3</sub> |  | 2.9<br><sub>1,2,2,4,1</sub> |  | 0.9<br><sub>2,3,0,0,1</sub> |  | 0.7 | 0.2 | 1.2 | 13.7 |
| Isaiah Stewart (MEM) | 99% | 17.7<br><sub>14,-,19,23,18</sub> | 9.1<br><sub>10,-,14,9,6</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>3,-,7,7,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 0.8<br><sub>1,-,0,0,0</sub> |  | 0.7<br><sub>2,-,2,1,0</sub> |  | 0.4 | 0.8 | 1.0 | 13.8 |
| Jahmai Mashack (MEM) | 72% | 13.8<br><sub>4,-,19,12,16</sub> | 3.4<br><sub>0,-,3,0,5</sub> |  | 1.7<br><sub>0,-,2,3,4</sub> |  | 1.4<br><sub>0,-,2,0,3</sub> |  | 0.2<br><sub>0,-,0,0,1</sub> |  | 0.8 | 0.3 | 0.8 | 6.5 |
| Olivier-Maxence Prosper (MEM) | 72% | 13.3<br><sub>19,18,7,12,-</sub> | 6.4<br><sub>9,5,0,0,-</sub> |  | 2.6<br><sub>4,3,2,1,-</sub> |  | 0.7<br><sub>2,0,0,2,-</sub> |  | 0.5<br><sub>1,1,0,0,-</sub> |  | 0.6 | 0.2 | 0.7 | 9.6 |
| Lawson Lovering (MEM) | 72% | 8.5<br><sub>-,20,13,14,3</sub> | 2.4<br><sub>-,2,1,2,2</sub> |  | 1.9<br><sub>-,3,2,3,0</sub> |  | 0.4<br><sub>-,1,0,1,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.6 | 4.8 |
| Quinten Post (MEM) | 52% | 8.3<br><sub>14,14,-,-,-</sub> | 3.5<br><sub>0,4,-,-,-</sub> |  | 1.8<br><sub>4,5,-,-,-</sub> |  | 0.4<br><sub>0,2,-,-,-</sub> |  | 0.3<br><sub>0,1,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.7 |
| Toumani Camara (POR) | 99% | 34.0<br><sub>31,31,33,38,34</sub> | 13.3<br><sub>8,20,6,26,18</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>4,8,5,4,8</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>2,2,1,0,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>1,4,0,6,4</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.3 | 0.7 | 1.5 | 20.3 |
| Deni Avdija (POR) | 91% | 33.2<br><sub>36,37,15,35,33</sub> | 23.5<br><sub>33,26,7,20,27</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 7.4<br><sub>12,7,7,15,8</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 6.1<br><sub>7,7,0,7,10</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>5,0,0,0,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.0 | 0.7 | 3.5 | 37.0 |
| Jrue Holiday (POR) | 100% | 32.0<br><sub>32,34,34,30,27</sub> | 16.0<br><sub>11,12,20,10,12</sub> | 13.5 · – | 4.5<br><sub>6,4,3,3,5</sub> | 3.5 | 5.2<br><sub>7,6,0,8,3</sub> | 3.5 | 2.4<br><sub>3,2,2,1,2</sub> | 1.5 | 1.2 | 0.3 | 2.5 | 25.8 |
| Donovan Clingan (POR) | 99% | 31.5<br><sub>21,31,36,35,31</sub> | 14.0<br><sub>5,10,11,17,13</sub> | 11.5 · –<br><sub>o 54% · u 46%</sub> | 13.5<br><sub>8,12,13,13,14</sub> | 11.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>2,2,2,3,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1<br><sub>0,1,2,0,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.8 | 2.7 | 1.6 | 30.2 |
| Scoot Henderson (POR) | 99% | 31.1<br><sub>23,31,34,28,33</sub> | 16.5<br><sub>10,18,20,11,26</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>5,6,5,3,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 3.1<br><sub>1,7,4,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>1,2,2,0,4</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.4 | 2.3 | 23.0 |
| Sidy Cissoko (POR) | 99% | 30.4<br><sub>30,30,36,25,28</sub> | 9.1<br><sub>16,4,18,4,2</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>4,3,6,3,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>2,2,0,1,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.3<br><sub>4,0,2,0,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.6 | 1.2 | 15.1 |
| Ja Morant (POR) | 66% | 29.1<br><sub>-,-,28,29,26</sub> | 19.5<br><sub>-,-,24,12,14</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>-,-,3,4,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 6.5<br><sub>-,-,10,3,4</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>-,-,2,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.4 | 3.0 | 29.5 |
| Micah Potter (POR) | 72% | 14.7<br><sub>-,13,17,12,16</sub> | 5.8<br><sub>-,11,6,0,3</sub> |  | 4.2<br><sub>-,4,5,4,5</sub> |  | 0.9<br><sub>-,0,2,0,3</sub> |  | 0.7<br><sub>-,2,2,0,0</sub> |  | 0.4 | 0.3 | 0.6 | 10.9 |
| Jayson Kent (POR) | 64% | 12.0<br><sub>6,15,-,-,6</sub> | 4.1<br><sub>0,3,-,-,3</sub> |  | 1.8<br><sub>3,2,-,-,2</sub> |  | 0.5<br><sub>0,0,-,-,0</sub> |  | 0.5<br><sub>0,1,-,-,1</sub> |  | 0.5 | 0.1 | 0.5 | 6.4 |
| Chris Youngblood (POR) | 91% | 11.9<br><sub>-,-,-,-,8</sub> | 4.6<br><sub>-,-,-,-,0</sub> |  | 1.6<br><sub>-,-,-,-,2</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.5 | 6.9 |
| Branden Carlson (POR) | 67% | 9.8<br><sub>-,1,8,9,-</sub> | 2.9<br><sub>-,0,0,4,-</sub> |  | 2.5<br><sub>-,0,2,2,-</sub> |  | 0.5<br><sub>-,0,1,0,-</sub> |  | 0.2<br><sub>-,0,0,0,-</sub> |  | 0.2 | 0.5 | 0.5 | 5.9 |
| John Tonje (POR) | 52% | 6.9<br><sub>-,1,-,-,-</sub> | 2.5<br><sub>-,0,-,-,-</sub> |  | 1.5<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.8 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-05/`._
