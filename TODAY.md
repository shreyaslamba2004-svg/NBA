# NBA model · Sun 06 Dec 2026 (US date)

Updated **Mon 07 Dec, 10:29 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-06/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| LAC @ MIN | player points | Joan Beringer projected 10.7 pts vs DraftKings line 5.5 | minutes 30 vs 18 this season; scoring 0.35/min vs 0.30 this season, 0.50 last season; teammates out: Ball, Clark, DiVincenzo, Edwards (~140 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram PTS under 19.5 | LAC @ MIN | betright | 1.92 | 1.82 | 1.50 | 66.6% | 51.7% | 55.0% | +5.4% | +27.7% | 1.5% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander PTS over 49.5 (50+) | LAL @ OKC | draftkings | 25.00 | 20.20 | 10.75 | 9.3% | 3.7% | 5.0% | +23.8% | +132.6% | 0.2% |
| Shai Gilgeous-Alexander PR over 54.5 (55+) | LAL @ OKC | draftkings | 22.00 | 19.01 | 11.26 | 8.9% | 4.2% | 5.3% | +15.7% | +95.4% | 0.2% |
| Rudy Gobert REB over 17.5 (18+) | LAC @ MIN | draftkings | 16.60 | 14.66 | 9.02 | 11.1% | 5.6% | 6.8% | +13.2% | +84.0% | 0.2% |
| Jamal Murray PTS over 39.5 (40+) | SAC @ DEN | draftkings | 16.80 | 15.17 | 9.71 | 10.3% | 5.6% | 6.6% | +10.8% | +73.0% | 0.2% |
| Shai Gilgeous-Alexander PR over 49.5 (50+) | LAL @ OKC | draftkings | 11.60 | 10.47 | 6.71 | 14.9% | 8.1% | 9.6% | +10.8% | +72.8% | 0.2% |
| Rudy Gobert PRA over 34.5 (35+) | LAC @ MIN | draftkings | 11.20 | 10.15 | 6.56 | 15.2% | 8.3% | 9.8% | +10.3% | +70.7% | 0.2% |
| Jamal Murray PA over 49.5 (50+) | SAC @ DEN | draftkings | 24.00 | 21.93 | 14.37 | 7.0% | 3.9% | 4.6% | +9.5% | +67.0% | 0.1% |
| Jamal Murray PTS over 44.5 (45+) | SAC @ DEN | draftkings | 31.00 | 28.33 | 18.66 | 5.4% | 3.0% | 3.5% | +9.3% | +66.1% | 0.1% |
| Rudy Gobert REB over 15.5 (16+) | LAC @ MIN | draftkings | 8.10 | 7.45 | 4.94 | 20.2% | 11.5% | 13.4% | +8.8% | +63.9% | 0.3% |
| Jamal Murray PA over 44.5 (45+) | SAC @ DEN | draftkings | 12.60 | 11.60 | 7.72 | 13.0% | 7.4% | 8.6% | +8.6% | +63.1% | 0.2% |
| SAC to win | SAC @ DEN | betfair_ex_au | 7.65 | 7.08 | 6.66 | 15.0% | 14.1% | 14.1% | +8.1% | +14.8% | 0.3% |
| Ajay Mitchell AST over 7.5 (8+) | LAL @ OKC | draftkings | 12.40 | 11.49 | 7.78 | 12.9% | 7.5% | 8.7% | +7.8% | +59.5% | 0.2% |
| Jamal Murray PRA over 54.5 (55+) | SAC @ DEN | draftkings | 22.00 | 20.58 | 14.19 | 7.0% | 4.2% | 4.9% | +6.9% | +55.1% | 0.1% |
| Domantas Sabonis PTS over 24.5 (25+) | SAC @ DEN | draftkings | 12.40 | 11.63 | 8.07 | 12.4% | 7.5% | 8.6% | +6.6% | +53.7% | 0.1% |
| Rudy Gobert PRA over 39.5 (40+) | LAC @ MIN | draftkings | 24.00 | 22.52 | 15.62 | 6.4% | 3.9% | 4.4% | +6.6% | +53.6% | 0.1% |
| Rudy Gobert PR over 34.5 (35+) | LAC @ MIN | draftkings | 17.20 | 16.18 | 11.31 | 8.8% | 5.4% | 6.2% | +6.2% | +52.1% | 0.1% |
| Jamal Murray PRA over 49.5 (50+) | SAC @ DEN | draftkings | 11.80 | 11.14 | 7.82 | 12.8% | 7.9% | 9.0% | +6.0% | +50.9% | 0.1% |
| Rudy Gobert PR over 29.5 (30+) | LAC @ MIN | draftkings | 7.00 | 6.61 | 4.66 | 21.5% | 13.4% | 15.1% | +5.8% | +50.3% | 0.2% |
| Domantas Sabonis PA over 29.5 (30+) | SAC @ DEN | draftkings | 9.40 | 8.90 | 6.28 | 15.9% | 9.9% | 11.2% | +5.7% | +49.6% | 0.2% |
| Rudy Gobert PRA over 29.5 (30+) | LAC @ MIN | draftkings | 4.59 | 4.35 | 3.09 | 32.3% | 20.4% | 23.0% | +5.4% | +48.4% | 0.4% |
| Ayo Dosunmu AST over 7.5 (8+) | LAC @ MIN | draftkings | 7.90 | 7.50 | 5.34 | 18.7% | 11.8% | 13.3% | +5.3% | +48.0% | 0.2% |
| Jamal Murray PTS over 34.5 (35+) | SAC @ DEN | draftkings | 7.60 | 7.24 | 5.18 | 19.3% | 12.3% | 13.8% | +5.0% | +46.6% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Joan Beringer REB over 7.5 (8+) | LAC @ MIN | draftkings | 3.90 | 2.88 | 1.36 | 73.4% | 24.0% | 34.8% | +35.5% | +186.4% | 2.0% |
| Joan Beringer PR over 11.5 (12+) | LAC @ MIN | draftkings | 1.99 | 1.76 | 1.08 | 92.4% | 47.0% | 56.9% | +13.2% | +83.9% | 2.0% |
| Joan Beringer REB over 5.5 (6+) | LAC @ MIN | draftkings | 2.03 | 1.80 | 1.12 | 89.4% | 46.0% | 55.5% | +12.7% | +81.5% | 2.0% |
| Joan Beringer PTS over 5.5 (6+) | LAC @ MIN | tab | 1.87 | 1.69 | 1.16 | 85.9% | 51.5% | 59.1% | +10.4% | +60.7% | 2.0% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| LAC @ MIN | Mon 07 Dec 11:00 | 109.5–114.8 | LAC 35% | 2.84 / 1.54 | MIN -5.5 | 224.5 | MIN -6.5 covers 47%; o217.5 64% |
| LAL @ OKC | Mon 07 Dec 11:00 | 111.6–112.6 | LAL 47% | 2.11 / 1.90 | OKC -1.5 | 224.5 | OKC -1.5 covers 50%; o223.5 51% |
| SAC @ DEN | Mon 07 Dec 13:00 | 107.0–121.7 | SAC 15% | 6.66 / 1.18 | DEN -14.5 | 228.5 | DEN -14.5 covers 51%; o230.5 46% |

### LAC @ MIN
Out: LaMelo Ball (MIN), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN), Jaden McDaniels (MIN), Bradley Beal (LAC), Yanic Konan Niederhauser (LAC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram PTS under 19.5 | LAC @ MIN | betright | 1.92 | 1.82 | 1.50 | 66.6% | 51.7% | 55.0% | +5.4% | +27.7% | 1.5% |
| Brandon Ingram PTS under 18.5 | LAC @ MIN | pointsbetau | 2.00 | 1.93 | 1.61 | 62.0% | 49.1% | 51.9% | +3.9% | +24.1% | 1.0% |
| Ayo Dosunmu PTS over 20.5 (21+) | LAC @ MIN | tab | 1.95 | 1.92 | 1.87 | 53.5% | 51.7% | 52.1% | +1.8% | +4.5% | 0.5% |
| Terrence Shannon Jr. PTS over 17.5 (18+) | LAC @ MIN | pointsbetau | 1.95 | 1.93 | 1.80 | 55.5% | 50.8% | 51.8% | +1.2% | +8.3% | 0.3% |
| Bones Hyland PTS over 17.5 (18+) | LAC @ MIN | sportsbet | 2.05 | 2.03 | 1.91 | 52.4% | 48.4% | 49.3% | +1.0% | +7.4% | 0.2% |
| Derrick Jones Jr. PTS over 8.5 (9+) | LAC @ MIN | pointsbetau | 1.95 | 1.94 | 1.78 | 56.3% | 50.1% | 51.4% | +0.4% | +9.9% | 0.1% |

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram | 98% | 30.4<br><sub>26,32,30,34,-</sub> | 17.2<br><sub>18,15,8,18,-</sub> | 19.5 · 19.5<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>5,5,7,6,-</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>4,3,4,9,-</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>2,0,0,4,-</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.7 | 2.6 | 25.9 |
| Darius Garland | 99% | 30.3<br><sub>29,32,34,33,20</sub> | 18.2<br><sub>12,19,10,28,8</sub> | 18.5 · 18.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>3,3,1,2,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 5.9<br><sub>4,9,8,7,8</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>2,3,1,5,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.3 | 3.0 | 26.9 |
| Rui Hachimura | 99% | 30.1<br><sub>37,38,33,32,-</sub> | 13.5<br><sub>14,14,19,17,-</sub> | 13.5 · 13.5<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>12,7,7,2,-</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>5,4,2,1,-</sub> |  | 1.7<br><sub>1,4,3,3,-</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.4 | 1.3 | 19.9 |
| Derrick Jones Jr. | 99% | 26.8<br><sub>23,29,26,28,33</sub> | 9.9<br><sub>4,12,16,11,27</sub> | 8.5 · 8.5<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>2,3,7,3,7</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.1<br><sub>1,0,2,0,0</sub> |  | 1.1<br><sub>0,1,1,0,4</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.0 | 0.9 | 1.0 | 15.1 |
| Brook Lopez | 99% | 24.4<br><sub>18,28,28,15,29</sub> | 12.1<br><sub>6,17,14,6,26</sub> | 11.5 · 11.5<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>3,6,6,4,11</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>1,1,3,2,2</sub> |  | 1.4<br><sub>1,2,1,2,4</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.6 | 1.1 | 1.1 | 18.6 |
| Max Strus | 99% | 24.2<br><sub>21,23,25,30,28</sub> | 7.3<br><sub>0,9,12,3,3</sub> | 7.5 · 7.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>6,6,3,5,5</sub> |  | 2.4<br><sub>0,3,4,4,3</sub> |  | 1.2<br><sub>0,3,4,1,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.7 | 0.2 | 1.1 | 13.7 |
| Kris Dunn | 99% | 23.1<br><sub>22,22,21,24,28</sub> | 5.9<br><sub>12,2,9,2,5</sub> | 4.5 · 4.5<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>6,7,2,7,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>4,4,3,1,4</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 0.5<br><sub>0,0,1,0,0</sub> | 0.5<br><sub>o 46% · u 54%</sub> | 1.6 | 0.3 | 1.1 | 12.4 |
| Keaton Wagler | 99% | 19.9<br><sub>21,14,19,15,29</sub> | 9.8<br><sub>12,5,4,9,29</sub> | 8.5 · 8.5<br><sub>o 51% · u 49%</sub> | 2.8<br><sub>2,4,2,2,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>0,0,4,1,4</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0<br><sub>0,0,0,1,4</sub> |  | 0.6 | 0.2 | 1.6 | 14.9 |
| Kobe Sanders | 84% | 15.4<br><sub>5,3,6,-,30</sub> | 5.1<br><sub>0,0,0,-,7</sub> |  | 1.9<br><sub>0,0,2,-,5</sub> |  | 1.3<br><sub>0,0,0,-,2</sub> |  | 0.6<br><sub>0,0,0,-,1</sub> |  | 0.6 | 0.2 | 0.8 | 8.2 |
| Isaiah Jackson | 99% | 14.4<br><sub>7,10,17,17,14</sub> | 6.4<br><sub>4,9,11,10,11</sub> |  | 4.2<br><sub>1,5,4,6,5</sub> |  | 1.1<br><sub>0,1,2,0,2</sub> |  | 0.1<br><sub>0,0,1,0,0</sub> |  | 0.7 | 0.9 | 0.9 | 11.8 |
| Gradey Dick | 58% | 12.0<br><sub>5,-,-,-,11</sub> | 4.5<br><sub>2,-,-,-,2</sub> |  | 1.9<br><sub>2,-,-,-,2</sub> |  | 0.6<br><sub>0,-,-,-,1</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.6 | 7.0 |
| Baba Miller | 71% | 11.3<br><sub>5,-,-,12,18</sub> | 5.0<br><sub>9,-,-,0,4</sub> |  | 1.9<br><sub>1,-,-,2,6</sub> |  | 1.2<br><sub>1,-,-,1,2</sub> |  | 0.2<br><sub>0,-,-,0,1</sub> |  | 0.5 | 0.3 | 0.7 | 8.1 |
| Jalen Pickett | 36% | 6.2<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |
| Blake Wesley | 52% | 5.9<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 3.8 |

</details>

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 99% | 36.4<br><sub>35,37,38,37,29</sub> | 22.3<br><sub>16,27,34,6,10</sub> | 20.5 · 21.5<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>3,4,6,4,2</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>4,8,6,0,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>4,4,4,0,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.4 | 0.4 | 2.7 | 32.2 |
| Jonathan Kuminga | 96% | 35.7<br><sub>32,40,32,35,34</sub> | 18.4<br><sub>7,19,14,20,16</sub> | 17.5 · 17.5<br><sub>o 48% · u 52%</sub> | 6.7<br><sub>5,6,5,7,9</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>1,1,3,4,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.6<br><sub>0,1,2,2,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.6 | 2.6 | 28.6 |
| Terrence Shannon Jr. | 99% | 32.9<br><sub>20,30,30,29,30</sub> | 19.5<br><sub>8,14,12,17,21</sub> | 17.5 · 17.5<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>2,6,4,1,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 4.1<br><sub>3,4,4,2,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>0,0,1,3,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.1 | 2.1 | 27.5 |
| Rudy Gobert | 76% | 32.5<br><sub>32,35,26,29,-</sub> | 11.9<br><sub>9,13,15,13,-</sub> | 10.5 · 10.5<br><sub>o 51% · u 49%</sub> | 12.1<br><sub>7,5,11,12,-</sub> | 10.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>0,6,2,3,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.9 | 1.3 | 1.5 | 26.5 |
| Joan Beringer | 99% | 30.4<br><sub>16,13,22,18,40</sub> | 10.7<br><sub>4,2,4,8,21</sub> | 5.5 · 5.5<br><sub>o 59% · u 41%</sub> | 10.2<br><sub>5,4,6,7,12</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.2<br><sub>1,0,2,0,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 2.4 | 1.2 | 22.1 |
| Bones Hyland | 99% | 28.3<br><sub>17,28,24,22,25</sub> | 19.2<br><sub>9,16,15,16,32</sub> | 17.5 · 17.5<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>1,4,4,5,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>2,4,4,8,3</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 3.2<br><sub>1,4,3,3,8</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.4 | 2.2 | 27.6 |
| Trey Lyles | 99% | 27.3<br><sub>23,23,21,24,20</sub> | 9.2<br><sub>9,5,9,11,5</sub> | 8.5 · 8.5<br><sub>o 53% · u 47%</sub> | 6.2<br><sub>10,3,6,9,3</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>1,2,2,3,0</sub> |  | 1.3<br><sub>3,1,1,3,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.7 | 0.4 | 0.9 | 17.3 |
| Zyon Pullin | 71% | 18.3<br><sub>-,5,19,13,16</sub> | 6.9<br><sub>-,0,7,5,8</sub> |  | 2.4<br><sub>-,0,4,1,2</sub> |  | 2.6<br><sub>-,0,3,2,3</sub> |  | 0.3<br><sub>-,0,0,1,0</sub> |  | 0.6 | 0.1 | 1.0 | 12.0 |
| Cody Williams | 58% | 12.2<br><sub>-,-,-,4,9</sub> | 0.2<br><sub>-,-,-,0,0</sub> |  | 1.6<br><sub>-,-,-,0,2</sub> |  | 0.5<br><sub>-,-,-,0,0</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.3 | 0.5 | 2.3 |
| Isaiah Evans | 26% | 9.3<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 6.2 |
| Rocco Zikarsky | 35% | 8.3<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.8 | 0.5 | 6.0 |
| Johni Broome | 25% | 8.2<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.3 | 5.0 |

</details>


### LAL @ OKC
Out: Josh Dix (OKC), Chet Holmgren (OKC), Nikola Topic (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Jaylin Williams (OKC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Walker Kessler PTS under 12.5 | LAL @ OKC | tab | 1.87 | 1.84 | 1.54 | 64.9% | 51.3% | 54.3% | +1.4% | +21.4% | 0.4% |
| Sandro Mamukelashvili PTS under 7.5 | LAL @ OKC | ladbrokes_au | 1.87 | 1.86 | 1.70 | 58.9% | 52.3% | 53.8% | +0.5% | +10.1% | 0.1% |
| Luka Doncic PTS under 31.5 | LAL @ OKC | sportsbet | 1.96 | 1.96 | 1.70 | 58.8% | 48.9% | 51.1% | +0.2% | +15.4% | 0.1% |
| Ajay Mitchell PTS under 17.5 | LAL @ OKC | tab | 1.90 | 1.90 | 1.81 | 55.3% | 51.9% | 52.6% | +0.1% | +5.0% | 0.0% |

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic | 99% | 36.7<br><sub>33,39,36,37,38</sub> | 30.3<br><sub>28,31,38,26,45</sub> | 31.5 · 31.5<br><sub>o 47% · u 53%</sub> | 6.8<br><sub>4,6,7,1,12</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 7.7<br><sub>8,8,6,9,11</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>3,1,6,2,7</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.7 | 0.5 | 4.7 | 44.8 |
| Austin Reaves | 99% | 35.4<br><sub>-,36,37,40,38</sub> | 19.9<br><sub>-,21,27,18,19</sub> | 21.5 · 20.5<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>-,8,8,0,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 4.5<br><sub>-,1,6,4,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>-,5,3,3,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.4 | 3.2 | 28.5 |
| Walker Kessler | 99% | 30.5<br><sub>36,35,35,32,32</sub> | 11.2<br><sub>10,10,11,10,11</sub> | 11.5 · 11.5<br><sub>o 49% · u 51%</sub> | 10.5<br><sub>12,13,16,12,10</sub> | 11.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>0,4,2,1,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.6 | 1.6 | 23.3 |
| Quentin Grimes | 99% | 26.2<br><sub>30,26,24,22,32</sub> | 10.2<br><sub>9,9,7,6,14</sub> | 9.5 · 9.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>3,0,1,1,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>8,1,0,4,4</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>1,2,1,1,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.3 | 1.5 | 15.4 |
| Jake LaRavia | 99% | 22.7<br><sub>37,34,26,25,19</sub> | 6.4<br><sub>15,10,5,5,2</sub> | 6.5 · 6.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>10,3,6,7,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>1,0,2,2,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7<br><sub>1,2,1,1,0</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.9 | 0.5 | 1.0 | 12.0 |
| Ziaire Williams | 99% | 18.7<br><sub>19,16,20,17,25</sub> | 6.7<br><sub>9,0,5,7,20</sub> |  | 2.4<br><sub>4,2,4,5,4</sub> |  | 1.0<br><sub>0,3,0,0,1</sub> |  | 0.9<br><sub>2,0,1,1,5</sub> |  | 0.8 | 0.2 | 0.8 | 10.1 |
| Sandro Mamukelashvili | 99% | 18.0<br><sub>13,13,16,28,17</sub> | 7.2<br><sub>2,3,1,17,7</sub> | 7.5 · 7.5<br><sub>o 53% · u 47%</sub> | 3.9<br><sub>4,4,2,6,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>2,0,2,2,1</sub> |  | 0.9<br><sub>0,1,0,5,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.6 | 0.4 | 0.8 | 12.3 |
| Matisse Thybulle | 99% | 17.1<br><sub>27,21,23,22,11</sub> | 5.0<br><sub>14,0,3,14,2</sub> | 5.5 · 5.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>4,2,2,4,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.7<br><sub>0,2,0,0,0</sub> |  | 0.8<br><sub>2,0,1,2,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.4 | 0.6 | 0.7 | 7.5 |
| Collin Sexton | 99% | 13.9<br><sub>23,15,15,10,12</sub> | 7.5<br><sub>12,12,6,2,9</sub> |  | 1.5<br><sub>2,4,2,2,3</sub> |  | 1.5<br><sub>4,0,1,0,2</sub> |  | 0.7<br><sub>2,1,0,0,0</sub> |  | 0.5 | 0.1 | 1.2 | 10.5 |
| Jarred Vanderbilt | 96% | 9.0<br><sub>12,6,9,8,9</sub> | 2.0<br><sub>1,0,0,0,0</sub> |  | 2.6<br><sub>2,1,1,3,3</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.1 | 0.5 | 5.2 |
| Arthur Kaluma | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Kevon Looney | 23% | 7.1<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.3 |
| Carson Cooper | 38% | 6.4<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.4 | 4.3 |
| Jaden Hardy | 26% | 6.1<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.4 | 4.7 |
| Adou Thiero | 52% | 6.0<br><sub>-,-,-,-,6</sub> | 2.0<br><sub>-,-,-,-,0</sub> |  | 1.5<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.4 | 3.9 |
| Chris Manon | 52% | 5.4<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 2.9 |
| Bronny James | 47% | 5.3<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 2.7 |

</details>

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 37.1<br><sub>38,37,35,36,36</sub> | 32.2<br><sub>38,32,31,31,33</sub> | 30.5 · 30.5<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>5,3,1,6,7</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 7.0<br><sub>7,5,8,6,8</sub> | 5.5<br><sub>o 58% · u 42%</sub> | 2.2<br><sub>4,1,4,2,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.4 | 0.8 | 3.0 | 43.3 |
| Ajay Mitchell | 99% | 32.3<br><sub>35,31,33,35,31</sub> | 17.4<br><sub>12,25,24,16,13</sub> | 17.5 · 17.5<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>4,3,4,6,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 4.7<br><sub>3,3,6,7,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.4<br><sub>2,2,2,1,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.4 | 0.3 | 2.1 | 26.0 |
| Jared McCain | 99% | 29.2<br><sub>36,28,31,25,27</sub> | 14.5<br><sub>13,9,9,20,12</sub> | 13.5 · 13.5<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>5,1,4,3,0</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>0,1,1,1,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>1,1,1,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.8 | 0.2 | 1.5 | 19.3 |
| Isaiah Hartenstein | 99% | 29.2<br><sub>30,31,32,33,26</sub> | 9.1<br><sub>18,8,2,6,2</sub> | 7.5 · 7.5<br><sub>o 52% · u 48%</sub> | 11.4<br><sub>9,16,12,13,11</sub> | 10.5<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>3,6,4,1,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 0.7 | 1.7 | 24.4 |
| Alex Caruso | 86% | 23.7<br><sub>-,26,24,25,27</sub> | 10.1<br><sub>-,11,13,16,19</sub> | 8.5 · 8.5<br><sub>o 54% · u 46%</sub> | 3.3<br><sub>-,2,3,3,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.8<br><sub>-,2,4,0,4</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>-,3,3,3,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.5 | 1.2 | 16.1 |
| Kenrich Williams | 99% | 23.5<br><sub>26,25,22,21,23</sub> | 9.5<br><sub>20,13,8,9,10</sub> | 8.5 · 8.5<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>9,5,4,6,1</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>2,1,1,0,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>4,3,2,1,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.2 | 0.8 | 15.6 |
| Aday Mara | 52% | 23.1<br><sub>-,-,-,-,21</sub> | 10.1<br><sub>-,-,-,-,12</sub> | 8.5 · 8.5<br><sub>o 53% · u 47%</sub> | 7.5<br><sub>-,-,-,-,8</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>-,-,-,-,2</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 1.4 | 1.6 | 19.5 |
| Bennett Stirtz | 99% | 21.6<br><sub>19,24,17,27,20</sub> | 8.4<br><sub>5,6,6,9,6</sub> | 8.5 · 7.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>9,1,1,2,2</sub> |  | 1.7<br><sub>3,2,0,3,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>1,1,2,3,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.2 | 0.7 | 12.1 |
| Micah Peavy | 97% | 18.1<br><sub>24,25,24,15,17</sub> | 4.3<br><sub>7,2,6,0,0</sub> |  | 3.6<br><sub>3,7,9,1,5</sub> |  | 0.8<br><sub>2,0,1,1,1</sub> |  | 0.4<br><sub>1,0,2,0,0</sub> |  | 0.6 | 0.2 | 0.6 | 8.8 |
| Nique Clifford | 88% | 14.0<br><sub>6,12,16,17,11</sub> | 4.5<br><sub>0,0,9,2,2</sub> |  | 2.2<br><sub>0,2,2,6,5</sub> |  | 1.0<br><sub>0,0,1,0,1</sub> |  | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.5 | 0.2 | 0.7 | 7.7 |
| Brooks Barnhizer | 63% | 8.0<br><sub>9,-,-,6,1</sub> | 2.4<br><sub>7,-,-,0,2</sub> |  | 1.8<br><sub>4,-,-,2,0</sub> |  | 0.5<br><sub>0,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.7 |

</details>


### SAC @ DEN
Out: Bryce Hopkins (DEN), Spencer Jones (DEN), Cam Whitmore (DEN), Alex Karaban (SAC), Zach LaVine (SAC), Jonathan Mogbo (SAC), Ben Simmons (SAC)

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 36.6<br><sub>33,37,38,40,34</sub> | 23.6<br><sub>12,22,31,32,23</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>1,4,6,2,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 7.4<br><sub>4,9,5,7,4</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>0,3,2,2,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.3 | 3.3 | 34.6 |
| De'Andre Hunter | 93% | 33.8<br><sub>38,39,30,36,35</sub> | 14.7<br><sub>15,15,4,7,9</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>7,7,3,1,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>8,3,1,3,2</sub> |  | 1.9<br><sub>1,3,0,0,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.2 | 1.6 | 21.6 |
| Keegan Murray | 98% | 32.3<br><sub>39,42,18,34,30</sub> | 12.5<br><sub>14,18,2,14,6</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>2,4,2,7,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>1,2,0,1,3</sub> |  | 1.4<br><sub>2,2,0,1,0</sub> |  | 0.8 | 0.9 | 1.1 | 19.2 |
| Domantas Sabonis | 99% | 30.9<br><sub>30,37,31,16,33</sub> | 16.2<br><sub>20,27,14,6,21</sub> | 13.5 · –<br><sub>o 54% · u 46%</sub> | 11.9<br><sub>12,10,19,7,11</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 5.4<br><sub>8,6,3,2,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 0.3<br><sub>0,1,0,0,0</sub> |  | 0.7 | 0.2 | 2.5 | 33.5 |
| Emanuel Sharp | 99% | 21.1<br><sub>13,25,28,12,29</sub> | 6.8<br><sub>0,9,9,6,17</sub> |  | 1.8<br><sub>1,2,2,0,4</sub> |  | 1.2<br><sub>2,3,2,0,1</sub> |  | 1.0<br><sub>0,3,2,2,3</sub> |  | 0.8 | 0.2 | 0.8 | 9.8 |
| Precious Achiuwa | 99% | 18.9<br><sub>10,17,20,35,7</sub> | 8.8<br><sub>9,11,18,14,2</sub> |  | 5.0<br><sub>3,4,4,8,2</sub> |  | 1.1<br><sub>0,2,1,4,0</sub> |  | 0.3<br><sub>0,1,1,0,0</sub> |  | 0.7 | 0.5 | 0.8 | 14.9 |
| Maxime Raynaud | 96% | 17.5<br><sub>-,-,-,-,11</sub> | 8.5<br><sub>-,-,-,-,6</sub> |  | 5.0<br><sub>-,-,-,-,2</sub> |  | 1.2<br><sub>-,-,-,-,2</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.4 | 1.0 | 14.7 |
| Leaky Black | 96% | 17.4<br><sub>13,20,19,9,22</sub> | 4.2<br><sub>3,3,0,2,9</sub> |  | 2.8<br><sub>3,4,5,2,4</sub> |  | 1.2<br><sub>3,2,1,1,2</sub> |  | 0.5<br><sub>1,1,0,0,1</sub> |  | 0.9 | 0.4 | 0.4 | 8.2 |
| Malik Monk | 64% | 16.3<br><sub>16,13,27,-,-</sub> | 8.3<br><sub>15,5,15,-,-</sub> |  | 1.6<br><sub>3,0,3,-,-</sub> |  | 3.0<br><sub>4,4,1,-,-</sub> |  | 1.0<br><sub>4,0,3,-,-</sub> |  | 0.5 | 0.3 | 1.3 | 12.8 |
| Daeqwon Plowden | 63% | 14.5<br><sub>1,-,-,14,19</sub> | 5.4<br><sub>1,-,-,2,2</sub> |  | 1.6<br><sub>0,-,-,1,3</sub> |  | 0.7<br><sub>0,-,-,1,1</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 7.7 |
| Dylan Cardwell | 98% | 14.2<br><sub>11,9,16,30,6</sub> | 3.8<br><sub>0,0,2,10,0</sub> |  | 5.0<br><sub>7,3,4,10,1</sub> |  | 1.0<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.8 | 0.7 | 9.8 |
| Gabe Vincent | 86% | 13.6<br><sub>3,-,13,14,14</sub> | 5.4<br><sub>0,-,3,12,6</sub> |  | 1.2<br><sub>0,-,1,1,0</sub> |  | 1.1<br><sub>0,-,0,0,1</sub> |  | 0.7<br><sub>0,-,1,3,2</sub> |  | 0.5 | 0.1 | 0.5 | 7.7 |
| Mason Plumlee | 23% | 6.7<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 4.7 |

</details>

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic | 99% | 35.6<br><sub>33,36,39,36,39</sub> | 25.9<br><sub>18,17,24,28,18</sub> | 23.5 · –<br><sub>o 52% · u 48%</sub> | 12.2<br><sub>11,9,8,18,13</sub> | 11.5<br><sub>o 52% · u 48%</sub> | 9.8<br><sub>5,15,4,5,11</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.6 | 0.8 | 3.3 | 47.8 |
| Jamal Murray | 99% | 35.5<br><sub>36,35,34,-,36</sub> | 26.1<br><sub>20,36,18,-,39</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>2,5,3,-,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.9<br><sub>3,1,4,-,3</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>2,3,0,-,7</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.7 | 2.3 | 36.4 |
| Christian Braun | 99% | 31.3<br><sub>29,32,31,-,34</sub> | 12.9<br><sub>15,20,11,-,7</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 4.5<br><sub>2,8,5,-,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>4,3,4,-,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>3,2,1,-,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.4 | 0.9 | 20.2 |
| Cameron Johnson | 99% | 30.4<br><sub>34,28,27,36,31</sub> | 14.1<br><sub>17,14,10,18,11</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>5,2,3,3,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>3,3,3,1,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>4,2,2,1,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.3 | 1.1 | 20.5 |
| Aaron Gordon | 99% | 28.2<br><sub>24,28,31,-,21</sub> | 12.2<br><sub>1,8,13,-,3</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>3,6,5,-,2</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>3,4,0,-,2</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 1.0<br><sub>0,0,1,-,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.7 | 0.4 | 1.1 | 19.7 |
| DeMar DeRozan | 97% | 17.9<br><sub>17,22,21,-,10</sub> | 9.2<br><sub>9,10,6,-,6</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>5,2,2,-,0</sub> |  | 2.2<br><sub>1,0,2,-,0</sub> |  | 0.2<br><sub>0,0,0,-,0</sub> |  | 0.5 | 0.2 | 0.9 | 13.2 |
| Julian Strawther | 76% | 17.8<br><sub>-,15,17,28,17</sub> | 8.8<br><sub>-,5,12,16,4</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>-,3,1,1,4</sub> |  | 1.4<br><sub>-,2,2,4,1</sub> |  | 1.2<br><sub>-,1,1,4,0</sub> |  | 0.6 | 0.2 | 0.7 | 12.4 |
| Trevon Brazile | 99% | 16.4<br><sub>12,4,8,28,16</sub> | 4.6<br><sub>0,0,2,7,5</sub> |  | 4.3<br><sub>3,0,4,11,2</sub> |  | 0.7<br><sub>0,0,0,0,0</sub> |  | 0.4<br><sub>0,0,0,1,1</sub> |  | 0.5 | 0.5 | 0.5 | 9.5 |
| Marvin Bagley III | 99% | 13.8<br><sub>12,12,9,27,8</sub> | 6.8<br><sub>9,6,7,5,2</sub> |  | 4.2<br><sub>3,5,3,7,2</sub> |  | 0.7<br><sub>0,1,1,1,1</sub> |  | 0.2<br><sub>1,0,1,0,0</sub> |  | 0.4 | 0.4 | 0.6 | 11.7 |
| Ryan Nembhard | 67% | 13.0<br><sub>-,10,11,35,15</sub> | 4.6<br><sub>-,2,2,9,4</sub> |  | 1.4<br><sub>-,0,1,3,1</sub> |  | 2.5<br><sub>-,3,2,8,2</sub> |  | 0.3<br><sub>-,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.8 | 8.5 |
| Alpha Diallo | 52% | 8.5<br><sub>3,-,-,9,9</sub> | 3.1<br><sub>2,-,-,2,2</sub> |  | 1.2<br><sub>1,-,-,0,2</sub> |  | 0.7<br><sub>1,-,-,0,1</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.9 |
| Tyus Jones | 58% | 8.3<br><sub>12,-,-,11,-</sub> | 2.0<br><sub>2,-,-,2,-</sub> |  | 0.8<br><sub>2,-,-,0,-</sub> |  | 1.6<br><sub>1,-,-,3,-</sub> |  | 0.1<br><sub>0,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.4 |
| Zeke Nnaji | 52% | 7.7<br><sub>3,-,-,3,4</sub> | 2.5<br><sub>1,-,-,0,2</sub> |  | 1.7<br><sub>1,-,-,0,1</sub> |  | 0.4<br><sub>0,-,-,1,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.3 | 0.3 | 4.7 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-06/`._
