# NBA model · Fri 25 Dec 2026 (US date)

Updated **Sat 26 Dec, 12:09 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-25/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| DEN @ GSW | player points | Brandin Podziemski projected 20.6 pts vs DraftKings line 15.5 | minutes 36 vs 33 this season; scoring 0.58/min vs 0.52 this season, 0.49 last season; teammates out: III, Melton, Moody, Porzingis (~104 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander PA over 59.5 (60+) | OKC @ MIN | draftkings | 27.00 | 22.78 | 13.24 | 7.5% | 3.5% | 4.4% | +18.4% | +104.0% | 0.2% |
| Shai Gilgeous-Alexander PR over 54.5 (55+) | OKC @ MIN | draftkings | 17.00 | 15.08 | 9.51 | 10.5% | 5.5% | 6.6% | +12.7% | +78.8% | 0.2% |
| Jaden McDaniels PR over 39.5 (40+) | OKC @ MIN | draftkings | 15.00 | 13.95 | 9.65 | 10.4% | 6.2% | 7.2% | +7.5% | +55.5% | 0.1% |
| Rudy Gobert PRA over 34.5 (35+) | OKC @ MIN | draftkings | 8.40 | 7.89 | 5.57 | 18.0% | 11.1% | 12.7% | +6.5% | +50.9% | 0.2% |
| Shai Gilgeous-Alexander PR over 49.5 (50+) | OKC @ MIN | draftkings | 8.80 | 8.29 | 5.89 | 17.0% | 10.6% | 12.1% | +6.1% | +49.4% | 0.2% |
| Shai Gilgeous-Alexander AST over 9.5 (10+) | OKC @ MIN | draftkings | 14.40 | 13.62 | 9.75 | 10.3% | 6.5% | 7.3% | +5.7% | +47.7% | 0.1% |
| Rudy Gobert AST over 5.5 (6+) | OKC @ MIN | draftkings | 19.60 | 18.59 | 13.37 | 7.5% | 4.8% | 5.4% | +5.5% | +46.6% | 0.1% |
| Jaden McDaniels REB over 9.5 (10+) | OKC @ MIN | draftkings | 7.40 | 7.02 | 5.06 | 19.8% | 12.6% | 14.2% | +5.4% | +46.3% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| OKC @ MIN | Sat 26 Dec 12:00 | 112.5–112.4 | OKC 50% | 1.99 / 2.01 | MIN +0.5 | 224.5 | MIN -3.5 covers 40%; o223.5 53% |
| DEN @ GSW | Sat 26 Dec 14:30 | 117.1–114.3 | DEN 58% | 1.72 / 2.39 | GSW +3.5 | 231.5 | GSW +4.5 covers 54%; o235.5 41% |

### OKC @ MIN
Out: Joan Beringer (MIN), Anthony Edwards (MIN), Bones Hyland (MIN), Jonathan Kuminga (MIN), Terrence Shannon Jr. (MIN), Chet Holmgren (OKC), Ajay Mitchell (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Jaylin Williams (OKC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Rudy Gobert AST over 2.5 (3+) | OKC @ MIN | draftkings | 2.50 | 2.47 | 1.96 | 51.0% | 37.4% | 40.5% | +1.1% | +27.4% | 0.2% |
| Donte DiVincenzo PTS over 8.5 (9+) | OKC @ MIN | pointsbetau | 2.05 | 2.03 | 1.83 | 54.7% | 47.6% | 49.2% | +0.9% | +12.1% | 0.2% |
| Kenrich Williams PTS over 8.5 (9+) | OKC @ MIN | pointsbetau | 1.80 | 1.79 | 1.53 | 65.3% | 53.2% | 56.0% | +0.8% | +17.5% | 0.2% |
| Bennett Stirtz PTS over 8.5 (9+) | OKC @ MIN | draftkings | 2.04 | 2.03 | 1.83 | 54.5% | 47.9% | 49.4% | +0.7% | +11.2% | 0.2% |

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 36.1<br><sub>30,35,38,36,35</sub> | 33.1<br><sub>27,20,34,31,20</sub> | 32.5 · 31.5<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>5,2,6,2,4</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 5.9<br><sub>5,4,6,4,4</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>2,2,0,1,3</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.3 | 0.9 | 2.6 | 43.4 |
| Jared McCain | 99% | 32.2<br><sub>29,31,30,31,34</sub> | 17.4<br><sub>16,23,25,15,22</sub> | 15.5 · 16.5<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>1,1,2,4,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>1,5,1,2,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>2,4,5,2,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.2 | 1.5 | 22.6 |
| Isaiah Hartenstein | 86% | 30.0<br><sub>-,30,30,34,32</sub> | 9.9<br><sub>-,11,10,19,13</sub> | 9.5 · 9.5<br><sub>o 51% · u 49%</sub> | 11.0<br><sub>-,5,16,12,11</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>-,4,3,2,6</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 0.2<br><sub>-,1,0,2,1</sub> |  | 1.1 | 0.9 | 1.9 | 24.9 |
| Kenrich Williams | 99% | 29.5<br><sub>29,30,28,26,32</sub> | 11.1<br><sub>6,12,14,14,10</sub> | 9.5 · 9.5<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>3,4,2,2,8</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>3,3,2,0,5</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>0,1,2,2,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.3 | 0.9 | 18.4 |
| Aday Mara | 88% | 28.2<br><sub>31,26,25,30,31</sub> | 13.2<br><sub>21,6,12,16,25</sub> | 12.5 · 12.5<br><sub>o 50% · u 50%</sub> | 8.5<br><sub>8,4,7,7,7</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>2,1,2,6,7</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 2.1 | 1.8 | 24.5 |
| Bennett Stirtz | 99% | 25.4<br><sub>24,26,29,25,24</sub> | 9.7<br><sub>6,7,13,5,10</sub> | 8.5 · 8.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>3,3,2,2,5</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.0<br><sub>4,0,5,3,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>2,1,3,1,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.2 | 0.7 | 14.3 |
| Nique Clifford | 91% | 19.7<br><sub>23,8,24,20,23</sub> | 6.2<br><sub>11,0,9,12,6</sub> |  | 3.0<br><sub>7,2,3,1,2</sub> |  | 1.2<br><sub>1,0,0,2,1</sub> |  | 0.5<br><sub>1,0,1,2,0</sub> |  | 0.7 | 0.3 | 0.8 | 10.4 |
| Alex Caruso | 52% | 19.7<br><sub>8,-,-,-,-</sub> | 7.7<br><sub>4,-,-,-,-</sub> | 8.5 · 8.5<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>3,-,-,-,-</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>1,-,-,-,-</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.0<br><sub>0,-,-,-,-</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.5 | 1.0 | 12.7 |
| Nikola Topic | 91% | 14.3<br><sub>14,22,18,17,13</sub> | 4.9<br><sub>6,15,3,5,2</sub> |  | 1.8<br><sub>3,2,2,2,4</sub> |  | 2.2<br><sub>2,1,3,3,2</sub> |  | 0.3<br><sub>0,1,0,1,0</sub> |  | 0.5 | 0.1 | 1.4 | 8.9 |
| Josh Dix | 80% | 13.6<br><sub>3,-,14,16,11</sub> | 3.2<br><sub>0,-,0,0,0</sub> |  | 1.6<br><sub>0,-,1,5,0</sub> |  | 0.8<br><sub>0,-,0,2,1</sub> |  | 0.3<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.2 | 0.4 | 5.6 |
| Micah Peavy | 98% | 11.9<br><sub>-,-,-,-,4</sub> | 3.0<br><sub>-,-,-,-,0</sub> |  | 2.4<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.2 | 0.3 | 5.8 |
| Brooks Barnhizer | 63% | 7.1<br><sub>3,1,6,4,-</sub> | 2.1<br><sub>0,0,0,0,-</sub> |  | 1.7<br><sub>1,0,3,1,-</sub> |  | 0.5<br><sub>0,0,1,0,-</sub> |  | 0.1<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |

</details>

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels | 93% | 37.6<br><sub>39,39,39,32,36</sub> | 20.5<br><sub>21,15,24,13,9</sub> | 18.5 · 19.5<br><sub>o 51% · u 49%</sub> | 7.0<br><sub>13,5,8,4,6</sub> | 5.5<br><sub>o 58% · u 42%</sub> | 3.9<br><sub>7,4,4,0,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>2,1,2,1,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 1.0 | 2.9 | 31.4 |
| Ayo Dosunmu | 99% | 37.2<br><sub>36,42,39,24,36</sub> | 21.1<br><sub>18,28,16,7,14</sub> | 18.5 · 18.5<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>4,10,4,2,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.5<br><sub>2,3,4,1,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.4<br><sub>2,1,2,1,0</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.2 | 0.4 | 2.5 | 30.0 |
| Rudy Gobert | 96% | 35.4<br><sub>36,18,40,36,40</sub> | 12.2<br><sub>9,5,13,13,23</sub> | 10.5 · 10.5<br><sub>o 51% · u 49%</sub> | 12.5<br><sub>12,5,10,14,18</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 2.8<br><sub>2,3,1,6,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.3 | 1.6 | 27.4 |
| LaMelo Ball | 99% | 34.6<br><sub>30,39,32,35,31</sub> | 23.4<br><sub>29,22,28,39,11</sub> | 21.5 · 22.5<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>4,5,3,4,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 7.8<br><sub>7,17,8,7,8</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>7,5,2,6,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.3 | 0.3 | 3.7 | 36.3 |
| Trey Lyles | 99% | 25.9<br><sub>18,26,17,22,20</sub> | 10.2<br><sub>11,21,2,7,8</sub> | 9.5 · 10.5<br><sub>o 50% · u 50%</sub> | 6.0<br><sub>4,7,4,5,3</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>0,2,4,1,0</sub> |  | 1.7<br><sub>2,4,0,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.6 | 0.4 | 0.9 | 17.7 |
| Donte DiVincenzo | 96% | 21.7 | 9.8 | 8.5 · 8.5<br><sub>o 49% · u 51%</sub> | 2.7 |  | 2.5 |  | 1.8 | 1.5<br><sub>o 57% · u 43%</sub> | 0.8 | 0.3 | 1.2 | 15.0 |
| Jaylen Clark | 88% | 19.2<br><sub>-,17,11,17,14</sub> | 6.4<br><sub>-,5,5,4,0</sub> | 8.5 · 8.5<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>-,0,4,0,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.1<br><sub>-,3,0,1,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.8<br><sub>-,1,0,0,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.2 | 0.6 | 10.2 |
| Zyon Pullin | 91% | 16.1<br><sub>15,18,3,19,5</sub> | 6.3<br><sub>4,2,0,7,0</sub> |  | 1.9<br><sub>1,2,0,1,2</sub> |  | 2.4<br><sub>3,2,1,4,3</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.7 | 10.6 |
| Cody Williams | 36% | 8.6<br><sub>-,-,-,-,-</sub> | 0.7<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 2.1 |
| Rocco Zikarsky | 43% | 7.8<br><sub>-,-,-,-,3</sub> | 2.6<br><sub>-,-,-,-,0</sub> |  | 2.3<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.7 | 0.4 | 5.3 |
| Johni Broome | 72% | 7.6<br><sub>4,5,3,2,-</sub> | 2.5<br><sub>0,2,0,0,-</sub> |  | 2.1<br><sub>0,3,1,1,-</sub> |  | 0.4<br><sub>0,0,0,0,-</sub> |  | 0.1<br><sub>0,0,0,0,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.0 |
| Isaiah Evans | 30% | 6.8<br><sub>-,-,-,-,-</sub> | 6.5<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 8.3 |

</details>


### DEN @ GSW
Out: Jimmy Butler III (GSW), De'Anthony Melton (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW), Trevon Brazile (DEN), DeMar DeRozan (DEN), Rui Hachimura (DEN), Spencer Jones (DEN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.1–114.3 | DEN 58% | 1.72 / 2.39 | GSW +3.5 | 231.5 | GSW +4.5 covers 54%; o235.5 41% |
| Expected (weighted by chance each plays) | 116.6–115.6 | DEN 53% | 1.88 / 2.13 | GSW +1.5 | 231.5 | GSW +4.5 covers 59%; o235.5 42% |
| if Stephen Curry plays | 116.4–116.6 | DEN 50% | 2.01 / 1.99 | GSW +0.5 | 232.5 | GSW +4.5 covers 62%; o235.5 44% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephen Curry (GSW) | Questionable | 55% | 30.9 | 25.3 | 4.1 | 4.8 | 4.1 | 1.0 | 0.3 | 2.3 | 34.2 | full tables below |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 36.4<br><sub>33,39,39,26,30</sub> | 25.0<br><sub>20,33,29,15,39</sub> | 23.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>2,5,7,3,7</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 6.2<br><sub>2,10,10,5,7</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>2,4,3,1,8</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.7 | 2.6 | 35.6 |
| Nikola Jokic | 99% | 36.3<br><sub>34,39,37,29,30</sub> | 24.9<br><sub>30,29,18,13,14</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 10.5<br><sub>5,11,4,8,6</sub> | 10.5<br><sub>o 52% · u 48%</sub> | 9.5<br><sub>6,9,7,12,10</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>1,2,1,1,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.5 | 0.7 | 3.5 | 44.9 |
| Christian Braun | 99% | 31.3<br><sub>32,33,33,19,18</sub> | 12.1<br><sub>9,6,9,4,9</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>7,3,5,4,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>1,3,4,1,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>1,0,2,0,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.3 | 1.1 | 18.9 |
| Cameron Johnson | 99% | 27.8<br><sub>26,27,29,20,20</sub> | 13.4<br><sub>9,8,14,12,11</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>3,3,5,3,5</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>2,1,0,1,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>1,2,2,2,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.3 | 1.0 | 19.4 |
| Derrick Jones Jr. | 99% | 25.3<br><sub>-,-,21,18,23</sub> | 9.9<br><sub>-,-,12,9,12</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>-,-,3,11,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>-,-,1,0,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.1<br><sub>-,-,2,1,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.7 | 0.9 | 15.3 |
| Kris Dunn | 99% | 20.6<br><sub>-,-,16,20,20</sub> | 5.7<br><sub>-,-,5,4,11</sub> | 6.5 · –<br><sub>o 44% · u 56%</sub> | 2.9<br><sub>-,-,1,3,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 3.2<br><sub>-,-,2,7,5</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 0.8<br><sub>-,-,1,1,3</sub> | 0.5<br><sub>o 55% · u 45%</sub> | 1.7 | 0.3 | 0.9 | 11.8 |
| Julian Strawther | 96% | 18.0<br><sub>16,22,9,17,21</sub> | 9.4<br><sub>10,10,0,13,15</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>1,1,2,3,6</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>4,2,1,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.3<br><sub>0,2,0,1,3</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.6 | 0.1 | 0.9 | 13.4 |
| Marvin Bagley III | 99% | 16.0<br><sub>14,20,11,19,14</sub> | 7.5<br><sub>10,6,6,13,2</sub> |  | 4.2<br><sub>1,5,2,6,3</sub> |  | 0.9<br><sub>2,0,0,1,1</sub> |  | 0.4<br><sub>2,0,0,0,0</sub> |  | 0.5 | 0.5 | 0.7 | 12.6 |
| Bryce Hopkins | 52% | 11.4<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 6.0 |
| Ryan Nembhard | 80% | 11.2<br><sub>15,9,-,9,5</sub> | 3.8<br><sub>5,0,-,2,1</sub> |  | 1.2<br><sub>2,2,-,0,1</sub> |  | 2.2<br><sub>3,2,-,4,0</sub> |  | 0.2<br><sub>1,0,-,0,0</sub> |  | 0.5 | 0.1 | 0.7 | 7.2 |
| Cam Whitmore | 67% | 11.0<br><sub>-,-,-,-,-</sub> | 5.6<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.6 | 8.1 |
| Tyus Jones | 58% | 8.9<br><sub>-,-,-,5,3</sub> | 2.2<br><sub>-,-,-,0,1</sub> |  | 0.9<br><sub>-,-,-,2,0</sub> |  | 1.5<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 4.5 |
| Alpha Diallo | 58% | 8.3<br><sub>-,-,-,9,5</sub> | 2.9<br><sub>-,-,-,3,3</sub> |  | 1.4<br><sub>-,-,-,2,1</sub> |  | 0.5<br><sub>-,-,-,0,1</sub> |  | 0.2<br><sub>-,-,-,1,1</sub> |  | 0.3 | 0.2 | 0.4 | 4.8 |
| DaRon Holmes II | 58% | 7.1<br><sub>-,-,-,-,4</sub> | 2.9<br><sub>-,-,-,-,2</sub> |  | 1.3<br><sub>-,-,-,-,2</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.7 |

</details>

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 99% | 35.7<br><sub>31,37,34,33,37</sub> | 20.6<br><sub>26,14,15,29,24</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 5.4<br><sub>4,6,5,4,5</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 5.2<br><sub>4,4,3,11,1</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 3.0<br><sub>2,2,3,7,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.2 | 2.0 | 31.2 |
| Yaxel Lendeborg | 99% | 34.1<br><sub>29,29,34,33,34</sub> | 20.5<br><sub>15,6,26,13,9</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 7.2<br><sub>5,2,6,4,10</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 5.4<br><sub>4,6,4,6,8</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>1,0,2,1,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.7 | 2.8 | 33.1 |
| Draymond Green | 54% | 28.8<br><sub>25,-,-,-,31</sub> | 6.7<br><sub>0,-,-,-,4</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>2,-,-,-,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 6.3<br><sub>5,-,-,-,8</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 0.8<br><sub>0,-,-,-,0</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.6 | 2.6 | 18.1 |
| Gui Santos | 99% | 25.5<br><sub>25,27,24,27,23</sub> | 11.7<br><sub>16,12,2,18,2</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>2,4,5,3,1</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 3.0<br><sub>2,2,3,3,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>2,0,0,4,0</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 0.8 | 0.3 | 1.4 | 19.1 |
| Charles Bassey | 99% | 22.0<br><sub>19,24,29,30,16</sub> | 10.7<br><sub>4,8,13,13,12</sub> | 7.5 · –<br><sub>o 55% · u 45%</sub> | 8.1<br><sub>6,4,13,13,5</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>2,4,3,2,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 1.2 | 20.3 |
| Brandon Williams | 98% | 19.9<br><sub>17,18,19,16,16</sub> | 12.8<br><sub>11,12,11,4,17</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>3,0,3,1,1</sub> |  | 3.2<br><sub>1,2,2,3,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9<br><sub>1,0,0,0,2</sub> | 0.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.3 | 1.6 | 18.4 |
| Will Richard | 88% | 19.5<br><sub>21,13,16,25,11</sub> | 6.4<br><sub>6,12,3,15,0</sub> |  | 2.5<br><sub>3,1,6,2,0</sub> |  | 1.3<br><sub>0,1,0,1,0</sub> |  | 0.8<br><sub>0,4,1,1,0</sub> |  | 0.9 | 0.2 | 0.7 | 10.2 |
| Gary Payton II | 98% | 17.6<br><sub>17,24,19,13,13</sub> | 7.7<br><sub>4,18,11,4,4</sub> |  | 3.3<br><sub>4,3,7,3,5</sub> |  | 1.7<br><sub>1,3,5,1,1</sub> |  | 0.5<br><sub>0,2,1,0,0</sub> |  | 0.9 | 0.2 | 0.8 | 12.6 |
| Georges Niang | 99% | 17.6<br><sub>14,14,17,15,16</sub> | 7.7<br><sub>2,2,2,11,5</sub> |  | 2.5<br><sub>3,1,1,2,4</sub> |  | 1.4<br><sub>0,3,3,3,2</sub> |  | 1.1<br><sub>0,0,0,1,1</sub> |  | 0.3 | 0.1 | 0.8 | 11.6 |
| Al Horford | 99% | 17.3<br><sub>15,22,18,-,13</sub> | 6.0<br><sub>5,9,2,-,0</sub> |  | 3.6<br><sub>0,6,3,-,1</sub> |  | 1.9<br><sub>1,4,1,-,0</sub> |  | 0.9<br><sub>1,3,0,-,0</sub> |  | 0.4 | 0.8 | 0.5 | 11.6 |
| LJ Cryer | 52% | 14.1<br><sub>15,-,-,15,-</sub> | 7.1<br><sub>10,-,-,5,-</sub> |  | 1.3<br><sub>4,-,-,2,-</sub> |  | 1.4<br><sub>0,-,-,1,-</sub> |  | 1.2<br><sub>2,-,-,1,-</sub> |  | 0.3 | 0.1 | 0.6 | 9.8 |
| Graham Ike | 58% | 11.9<br><sub>6,-,-,18,-</sub> | 5.0<br><sub>1,-,-,4,-</sub> |  | 2.6<br><sub>1,-,-,2,-</sub> |  | 1.6<br><sub>2,-,-,4,-</sub> |  | 0.3<br><sub>0,-,-,0,-</sub> |  | 0.5 | 0.4 | 0.6 | 9.2 |
| Malevy Leons | 48% | 9.3<br><sub>7,-,-,14,-</sub> | 3.0<br><sub>6,-,-,2,-</sub> |  | 1.8<br><sub>0,-,-,3,-</sub> |  | 0.7<br><sub>1,-,-,0,-</sub> |  | 0.1<br><sub>1,-,-,0,-</sub> |  | 0.4 | 0.4 | 0.4 | 5.4 |

</details>

<details><summary>if Stephen Curry plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray (DEN) | 99% | 36.5<br><sub>33,39,39,26,30</sub> | 25.1<br><sub>20,33,29,15,39</sub> | 23.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>2,5,7,3,7</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 6.2<br><sub>2,10,10,5,7</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>2,4,3,1,8</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.7 | 2.6 | 35.7 |
| Nikola Jokic (DEN) | 99% | 36.3<br><sub>34,39,37,29,30</sub> | 24.6<br><sub>30,29,18,13,14</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 10.5<br><sub>5,11,4,8,6</sub> | 10.5<br><sub>o 52% · u 48%</sub> | 9.5<br><sub>6,9,7,12,10</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>1,2,1,1,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.5 | 0.7 | 3.5 | 44.7 |
| Christian Braun (DEN) | 99% | 31.3<br><sub>32,33,33,19,18</sub> | 12.0<br><sub>9,6,9,4,9</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>7,3,5,4,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>1,3,4,1,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>1,0,2,0,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.3 | 1.1 | 18.9 |
| Cameron Johnson (DEN) | 99% | 27.8<br><sub>26,27,29,20,20</sub> | 13.2<br><sub>9,8,14,12,11</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>3,3,5,3,5</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>2,1,0,1,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>1,2,2,2,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.3 | 1.0 | 19.2 |
| Derrick Jones Jr. (DEN) | 99% | 25.3<br><sub>-,-,21,18,23</sub> | 9.9<br><sub>-,-,12,9,12</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>-,-,3,11,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>-,-,1,0,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.1<br><sub>-,-,2,1,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.7 | 0.9 | 15.3 |
| Kris Dunn (DEN) | 99% | 20.4<br><sub>-,-,16,20,20</sub> | 5.7<br><sub>-,-,5,4,11</sub> | 6.5 · –<br><sub>o 44% · u 56%</sub> | 2.9<br><sub>-,-,1,3,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 3.2<br><sub>-,-,2,7,5</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 0.8<br><sub>-,-,1,1,3</sub> | 0.5<br><sub>o 55% · u 45%</sub> | 1.7 | 0.3 | 0.9 | 11.8 |
| Julian Strawther (DEN) | 96% | 18.0<br><sub>16,22,9,17,21</sub> | 9.4<br><sub>10,10,0,13,15</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>1,1,2,3,6</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>4,2,1,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.3<br><sub>0,2,0,1,3</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.6 | 0.1 | 0.9 | 13.4 |
| Marvin Bagley III (DEN) | 99% | 16.1<br><sub>14,20,11,19,14</sub> | 7.5<br><sub>10,6,6,13,2</sub> |  | 4.2<br><sub>1,5,2,6,3</sub> |  | 0.9<br><sub>2,0,0,1,1</sub> |  | 0.4<br><sub>2,0,0,0,0</sub> |  | 0.5 | 0.5 | 0.7 | 12.6 |
| Bryce Hopkins (DEN) | 52% | 11.2<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 6.0 |
| Ryan Nembhard (DEN) | 80% | 11.2<br><sub>15,9,-,9,5</sub> | 3.7<br><sub>5,0,-,2,1</sub> |  | 1.2<br><sub>2,2,-,0,1</sub> |  | 2.2<br><sub>3,2,-,4,0</sub> |  | 0.2<br><sub>1,0,-,0,0</sub> |  | 0.5 | 0.1 | 0.7 | 7.2 |
| Cam Whitmore (DEN) | 67% | 11.0<br><sub>-,-,-,-,-</sub> | 5.5<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.6 | 8.0 |
| Tyus Jones (DEN) | 58% | 8.9<br><sub>-,-,-,5,3</sub> | 2.2<br><sub>-,-,-,0,1</sub> |  | 0.9<br><sub>-,-,-,2,0</sub> |  | 1.5<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 4.5 |
| Alpha Diallo (DEN) | 58% | 8.3<br><sub>-,-,-,9,5</sub> | 2.8<br><sub>-,-,-,3,3</sub> |  | 1.4<br><sub>-,-,-,2,1</sub> |  | 0.5<br><sub>-,-,-,0,1</sub> |  | 0.2<br><sub>-,-,-,1,1</sub> |  | 0.3 | 0.2 | 0.4 | 4.7 |
| DaRon Holmes II (DEN) | 58% | 7.1<br><sub>-,-,-,-,4</sub> | 2.9<br><sub>-,-,-,-,2</sub> |  | 1.3<br><sub>-,-,-,-,2</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.4 | 4.7 |
| Brandin Podziemski (GSW) | 99% | 34.4<br><sub>31,37,34,33,37</sub> | 17.8<br><sub>26,14,15,29,24</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 5.3<br><sub>4,6,5,4,5</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 4.4<br><sub>4,4,3,11,1</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>2,2,3,7,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.2 | 1.6 | 27.5 |
| Yaxel Lendeborg (GSW) | 99% | 32.8<br><sub>29,29,34,33,34</sub> | 17.7<br><sub>15,6,26,13,9</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>5,2,6,4,10</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 4.9<br><sub>4,6,4,6,8</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>1,0,2,1,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.7 | 2.3 | 29.7 |
| Stephen Curry (GSW) | 100% | 30.9<br><sub>-,34,31,-,31</sub> | 25.3<br><sub>-,19,31,-,32</sub> | 26.5 · – | 4.1<br><sub>-,7,2,-,10</sub> | 3.5 | 4.8<br><sub>-,7,6,-,3</sub> | 4.5 | 4.1<br><sub>-,2,6,-,5</sub> | 4.5 | 1.0 | 0.3 | 2.3 | 34.2 |
| Draymond Green (GSW) | 54% | 26.1<br><sub>25,-,-,-,31</sub> | 5.8<br><sub>0,-,-,-,4</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>2,-,-,-,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 5.7<br><sub>5,-,-,-,8</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 0.7<br><sub>0,-,-,-,0</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.6 | 2.1 | 16.2 |
| Gui Santos (GSW) | 99% | 22.6<br><sub>25,27,24,27,23</sub> | 9.6<br><sub>16,12,2,18,2</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>2,4,5,3,1</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>2,2,3,3,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1<br><sub>2,0,0,4,0</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 0.8 | 0.3 | 1.2 | 16.0 |
| Charles Bassey (GSW) | 99% | 19.3<br><sub>19,24,29,30,16</sub> | 9.0<br><sub>4,8,13,13,12</sub> | 7.5 · –<br><sub>o 55% · u 45%</sub> | 7.0<br><sub>6,4,13,13,5</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 1.2<br><sub>2,4,3,2,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.8 | 1.0 | 17.2 |
| Brandon Williams (GSW) | 98% | 16.9<br><sub>17,18,19,16,16</sub> | 10.4<br><sub>11,12,11,4,17</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>3,0,3,1,1</sub> |  | 2.4<br><sub>1,2,2,3,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.7<br><sub>1,0,0,0,2</sub> | 0.5<br><sub>o 50% · u 50%</sub> | 0.7 | 0.3 | 1.3 | 14.9 |
| Georges Niang (GSW) | 99% | 15.0<br><sub>14,14,17,15,16</sub> | 6.2<br><sub>2,2,2,11,5</sub> |  | 2.2<br><sub>3,1,1,2,4</sub> |  | 1.1<br><sub>0,3,3,3,2</sub> |  | 0.9<br><sub>0,0,0,1,1</sub> |  | 0.3 | 0.1 | 0.7 | 9.5 |
| Will Richard (GSW) | 88% | 15.0<br><sub>21,13,16,25,11</sub> | 4.7<br><sub>6,12,3,15,0</sub> |  | 1.9<br><sub>3,1,6,2,0</sub> |  | 0.9<br><sub>0,1,0,1,0</sub> |  | 0.5<br><sub>0,4,1,1,0</sub> |  | 0.7 | 0.1 | 0.5 | 7.5 |
| Al Horford (GSW) | 99% | 14.9<br><sub>15,22,18,-,13</sub> | 5.0<br><sub>5,9,2,-,0</sub> |  | 3.2<br><sub>0,6,3,-,1</sub> |  | 1.6<br><sub>1,4,1,-,0</sub> |  | 0.7<br><sub>1,3,0,-,0</sub> |  | 0.3 | 0.7 | 0.4 | 9.8 |
| Gary Payton II (GSW) | 98% | 14.8<br><sub>17,24,19,13,13</sub> | 6.0<br><sub>4,18,11,4,4</sub> |  | 2.9<br><sub>4,3,7,3,5</sub> |  | 1.4<br><sub>1,3,5,1,1</sub> |  | 0.4<br><sub>0,2,1,0,0</sub> |  | 0.8 | 0.2 | 0.7 | 10.2 |
| LJ Cryer (GSW) | 52% | 9.1<br><sub>15,-,-,15,-</sub> | 4.6<br><sub>10,-,-,5,-</sub> |  | 0.9<br><sub>4,-,-,2,-</sub> |  | 0.9<br><sub>0,-,-,1,-</sub> |  | 0.6<br><sub>2,-,-,1,-</sub> |  | 0.2 | 0.0 | 0.4 | 6.4 |
| Graham Ike (GSW) | 58% | 8.0<br><sub>6,-,-,18,-</sub> | 3.2<br><sub>1,-,-,4,-</sub> |  | 1.8<br><sub>1,-,-,2,-</sub> |  | 1.1<br><sub>2,-,-,4,-</sub> |  | 0.1<br><sub>0,-,-,0,-</sub> |  | 0.3 | 0.3 | 0.4 | 6.1 |
| Malevy Leons (GSW) | 48% | 7.0<br><sub>7,-,-,14,-</sub> | 2.2<br><sub>6,-,-,2,-</sub> |  | 1.4<br><sub>0,-,-,3,-</sub> |  | 0.5<br><sub>1,-,-,0,-</sub> |  | 0.1<br><sub>1,-,-,0,-</sub> |  | 0.3 | 0.3 | 0.3 | 4.0 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-25/`._
