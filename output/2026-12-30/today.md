# NBA model · Wed 30 Dec 2026 (US date)

Updated **Thu 31 Dec, 01:23 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-30/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| HOU @ GSW | player minutes | Reed Sheppard projected 30 min; most in his last 10 games is 24 | minutes 30 vs 19 this season; teammates out: Durant, Eason, VanVleet (~87 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Williams PRA over 24.5 (25+) | HOU @ GSW | draftkings | 3.38 | 3.19 | 2.38 | 42.1% | 27.7% | 31.4% | +6.0% | +42.3% | 0.6% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Williams PRA over 34.5 (35+) | HOU @ GSW | draftkings | 15.80 | 13.07 | 7.88 | 12.7% | 5.9% | 7.6% | +20.9% | +100.6% | 0.4% |
| Brandon Williams AST over 7.5 (8+) | HOU @ GSW | draftkings | 23.00 | 19.27 | 11.79 | 8.5% | 4.1% | 5.2% | +19.5% | +95.0% | 0.2% |
| Brandon Williams PA over 34.5 (35+) | HOU @ GSW | draftkings | 25.00 | 21.51 | 13.72 | 7.3% | 3.7% | 4.7% | +16.2% | +82.2% | 0.2% |
| Brandon Williams PRA over 29.5 (30+) | HOU @ GSW | draftkings | 7.40 | 6.39 | 4.10 | 24.4% | 12.6% | 15.6% | +15.7% | +80.4% | 0.6% |
| Brandon Williams AST over 5.5 (6+) | HOU @ GSW | draftkings | 7.30 | 6.33 | 4.08 | 24.5% | 12.8% | 15.8% | +15.4% | +79.0% | 0.6% |
| Brandon Williams PRA over 39.5 (40+) | HOU @ GSW | draftkings | 27.00 | 23.87 | 15.86 | 6.3% | 3.5% | 4.2% | +13.1% | +70.2% | 0.1% |
| Gui Santos AST over 5.5 (6+) | HOU @ GSW | draftkings | 8.30 | 7.45 | 5.08 | 19.7% | 11.3% | 13.4% | +11.4% | +63.4% | 0.4% |
| Amen Thompson PTS over 29.5 (30+) | HOU @ GSW | draftkings | 12.00 | 11.10 | 7.95 | 12.6% | 7.8% | 9.0% | +8.2% | +50.9% | 0.2% |
| Gui Santos AST over 7.5 (8+) | HOU @ GSW | draftkings | 27.00 | 24.94 | 17.90 | 5.6% | 3.5% | 4.0% | +8.2% | +50.8% | 0.1% |
| Amen Thompson PTS over 34.5 (35+) | HOU @ GSW | draftkings | 27.00 | 25.13 | 18.19 | 5.5% | 3.5% | 4.0% | +7.5% | +48.4% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| HOU @ GSW | Thu 31 Dec 14:00 | 108.3–110.9 | HOU 43% | 2.33 / 1.75 | GSW -2.5 | 219.5 | GSW +4.5 covers 69%; o219.5 49% |

### HOU @ GSW
Out: Jimmy Butler III (GSW), Stephen Curry (GSW), Anthony Davis (GSW), De'Anthony Melton (GSW), Gary Payton II (GSW), Kevin Durant (HOU), Tari Eason (HOU), Fred VanVleet (HOU)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Williams PTS over 13.5 (14+) | HOU @ GSW | pointsbetau | 2.00 | 1.92 | 1.66 | 60.3% | 49.3% | 52.1% | +4.2% | +20.7% | 1.1% |
| Georges Niang PTS over 6.5 (7+) | HOU @ GSW | ladbrokes_au | 1.91 | 1.85 | 1.54 | 64.7% | 50.4% | 54.1% | +3.3% | +23.6% | 0.9% |
| Gui Santos PTS over 10.5 (11+) | HOU @ GSW | sportsbet | 1.96 | 1.91 | 1.69 | 59.1% | 50.0% | 52.3% | +2.6% | +15.9% | 0.7% |
| Brandin Podziemski PTS over 16.5 (17+) | HOU @ GSW | pointsbetau | 1.95 | 1.91 | 1.60 | 62.3% | 49.1% | 52.5% | +2.5% | +21.7% | 0.7% |
| Brandin Podziemski PTS over 15.5 (16+) | HOU @ GSW | sportsbet | 1.76 | 1.75 | 1.49 | 67.3% | 53.5% | 57.0% | +0.2% | +18.2% | 0.1% |
| Gui Santos RA over 7.5 (8+) | HOU @ GSW | draftkings | 1.98 | 1.98 | 1.67 | 59.9% | 47.3% | 50.5% | +0.0% | +18.6% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 108.3–110.9 | HOU 43% | 2.33 / 1.75 | GSW -2.5 | 219.5 | GSW +4.5 covers 69%; o219.5 49% |
| Expected (weighted by chance each plays) | 109.1–109.4 | HOU 49% | 2.03 / 1.97 | GSW +0.5 | 218.5 | GSW +4.5 covers 63%; o219.5 48% |
| if Alperen Sengun plays | 109.6–108.3 | HOU 54% | 1.86 / 2.17 | GSW +1.5 | 217.5 | GSW +4.5 covers 58%; o219.5 46% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Alperen Sengun (HOU) | Questionable | 55% | 35.5 | 25.1 | 9.6 | 7.9 | 0.8 | 1.2 | 0.8 | 3.7 | 42.5 | full tables below |

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Amen Thompson | 98% | 34.3<br><sub>32,31,30,32,37</sub> | 20.4<br><sub>16,4,20,11,15</sub> | 17.5 · 18.5<br><sub>o 53% · u 47%</sub> | 7.5<br><sub>5,8,4,10,8</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>4,1,3,2,8</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 0.8<br><sub>1,1,2,0,0</sub> |  | 1.3 | 0.6 | 2.5 | 33.3 |
| Jabari Smith Jr. | 99% | 32.7<br><sub>29,12,-,29,33</sub> | 19.4<br><sub>13,6,-,13,13</sub> | 16.5 · 16.5<br><sub>o 51% · u 49%</sub> | 6.8<br><sub>6,4,-,3,5</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>1,1,-,1,0</sub> |  | 2.3<br><sub>1,0,-,2,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.7 | 0.7 | 1.7 | 28.6 |
| Marcus Smart | 98% | 29.9<br><sub>23,21,29,16,16</sub> | 12.7<br><sub>22,4,16,0,6</sub> | 10.5 · 10.5<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>0,6,5,1,0</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 5.0<br><sub>3,2,3,2,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>4,0,4,0,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.4 | 0.5 | 2.7 | 20.9 |
| Reed Sheppard | 99% | 29.8<br><sub>21,20,17,16,23</sub> | 16.7<br><sub>12,6,3,4,23</sub> | 13.5 · 13.5<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>1,2,2,1,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 4.5<br><sub>1,3,3,0,1</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>1,2,1,0,7</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.9 | 0.6 | 2.1 | 24.3 |
| Steven Adams | 67% | 25.1<br><sub>-,-,13,6,13</sub> | 8.0<br><sub>-,-,2,1,2</sub> |  | 9.6<br><sub>-,-,4,2,3</sub> |  | 1.8<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.7 | 0.7 | 1.6 | 19.4 |
| Isaiah Crawford | 76% | 23.8<br><sub>3,-,5,1,11</sub> | 7.4<br><sub>0,-,0,0,0</sub> |  | 4.5<br><sub>2,-,2,1,0</sub> |  | 1.4<br><sub>0,-,0,0,0</sub> |  | 0.8<br><sub>0,-,0,0,0</sub> |  | 0.7 | 0.5 | 1.0 | 13.3 |
| Bogdan Bogdanovic | 63% | 23.5<br><sub>-,6,13,5,-</sub> | 10.1<br><sub>-,0,3,0,-</sub> |  | 2.7<br><sub>-,0,3,0,-</sub> |  | 2.9<br><sub>-,0,3,1,-</sub> |  | 1.6<br><sub>-,0,1,0,-</sub> |  | 0.8 | 0.2 | 1.4 | 15.8 |
| Jae'Sean Tate | 83% | 23.0<br><sub>3,6,5,1,4</sub> | 9.2<br><sub>1,0,4,0,2</sub> |  | 5.8<br><sub>2,5,1,0,3</sub> |  | 2.3<br><sub>1,1,0,0,2</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.3 | 1.4 | 17.3 |
| Clint Capela | 58% | 21.8<br><sub>14,10,-,-,4</sub> | 6.5<br><sub>2,4,-,-,0</sub> |  | 8.7<br><sub>5,9,-,-,2</sub> |  | 1.7<br><sub>0,0,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.8 | 1.2 | 1.3 | 16.9 |
| Bruce Thornton | 63% | 19.7<br><sub>-,-,5,-,-</sub> | 9.5<br><sub>-,-,3,-,-</sub> |  | 1.6<br><sub>-,-,1,-,-</sub> |  | 0.9<br><sub>-,-,0,-,-</sub> |  | 1.4<br><sub>-,-,1,-,-</sub> |  | 0.8 | 0.3 | 1.1 | 12.0 |
| Quadir Copeland | 80% | 19.3<br><sub>-,-,5,-,-</sub> | 7.2<br><sub>-,-,3,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 1.9<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.8 | 0.3 | 1.7 | 9.7 |
| Oscar Tshiebwe | 52% | 19.0<br><sub>-,-,-,1,-</sub> | 7.0<br><sub>-,-,-,0,-</sub> |  | 7.9<br><sub>-,-,-,0,-</sub> |  | 1.6<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.8 | 0.5 | 1.0 | 16.5 |

</details>

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 99% | 34.7<br><sub>33,37,34,36,31</sub> | 20.1<br><sub>29,24,16,12,15</sub> | 16.5 · 15.5<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>4,5,5,3,0</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>11,1,3,4,1</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>7,5,3,2,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.2 | 2.3 | 29.5 |
| Yaxel Lendeborg | 99% | 34.2<br><sub>33,34,36,34,32</sub> | 19.7<br><sub>13,9,15,28,16</sub> | 18.5 · 18.5<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>4,10,7,11,4</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>6,8,8,4,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>1,1,1,4,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.6 | 3.2 | 32.2 |
| Gui Santos | 99% | 29.3<br><sub>27,23,30,30,28</sub> | 12.5<br><sub>18,2,17,14,5</sub> | 10.5 · 10.5<br><sub>o 52% · u 48%</sub> | 4.9<br><sub>3,1,6,10,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>3,2,3,2,8</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.4<br><sub>4,0,1,4,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.4 | 1.9 | 21.2 |
| Brandon Williams | 98% | 24.4<br><sub>16,16,20,16,22</sub> | 16.7<br><sub>4,17,9,7,34</sub> | 13.5 · 13.5<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>1,1,4,3,5</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>3,2,3,3,5</sub> | 2.5<br><sub>o 62% · u 38%</sub> | 1.2<br><sub>0,2,0,0,3</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.0 | 0.4 | 1.9 | 23.8 |
| Charles Bassey | 99% | 23.1<br><sub>30,16,5,6,30</sub> | 10.1<br><sub>13,12,2,2,6</sub> | 11.5 · 11.5<br><sub>o 45% · u 55%</sub> | 7.8<br><sub>13,5,2,2,12</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>2,0,0,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 1.2 | 19.5 |
| Georges Niang | 99% | 22.2<br><sub>15,16,12,11,24</sub> | 9.0<br><sub>11,5,7,4,17</sub> | 7.5 · 6.5<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>2,4,0,1,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>3,2,2,0,0</sub> |  | 1.4<br><sub>1,1,1,0,3</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.4 | 0.2 | 1.2 | 13.6 |
| Will Richard | 91% | 21.5<br><sub>25,11,14,12,15</sub> | 6.8<br><sub>15,0,0,0,4</sub> | 6.5 · 6.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>2,0,2,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>1,0,2,3,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.8<br><sub>1,0,0,0,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 1.0 | 0.2 | 0.8 | 10.8 |
| Al Horford | 99% | 20.4<br><sub>-,13,24,17,-</sub> | 6.7<br><sub>-,0,12,3,-</sub> |  | 4.1<br><sub>-,1,7,2,-</sub> |  | 2.2<br><sub>-,0,2,1,-</sub> |  | 1.1<br><sub>-,0,2,1,-</sub> |  | 0.6 | 0.8 | 0.6 | 13.0 |
| LJ Cryer | 52% | 17.3<br><sub>15,-,-,-,6</sub> | 8.2<br><sub>5,-,-,-,0</sub> |  | 1.4<br><sub>2,-,-,-,1</sub> |  | 1.9<br><sub>1,-,-,-,2</sub> |  | 1.5<br><sub>1,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.8 | 11.4 |
| Malevy Leons | 48% | 16.8<br><sub>14,-,-,-,21</sub> | 3.9<br><sub>2,-,-,-,0</sub> |  | 3.1<br><sub>3,-,-,-,4</sub> |  | 1.1<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.8 | 0.6 | 0.7 | 8.0 |
| Graham Ike | 63% | 16.8<br><sub>18,-,-,-,16</sub> | 6.3<br><sub>4,-,-,-,4</sub> |  | 3.6<br><sub>2,-,-,-,5</sub> |  | 2.4<br><sub>4,-,-,-,3</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.7 | 0.5 | 0.7 | 12.3 |

</details>

<details><summary>if Alperen Sengun plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 99% | 34.7<br><sub>33,37,34,36,31</sub> | 19.8<br><sub>29,24,16,12,15</sub> | 16.5 · 15.5<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>4,5,5,3,0</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>11,1,3,4,1</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>7,5,3,2,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.2 | 2.3 | 29.2 |
| Yaxel Lendeborg (GSW) | 99% | 34.1<br><sub>33,34,36,34,32</sub> | 19.5<br><sub>13,9,15,28,16</sub> | 18.5 · 18.5<br><sub>o 49% · u 51%</sub> | 6.9<br><sub>4,10,7,11,4</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>6,8,8,4,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.7<br><sub>1,1,1,4,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.6 | 3.2 | 32.0 |
| Gui Santos (GSW) | 99% | 29.3<br><sub>27,23,30,30,28</sub> | 12.5<br><sub>18,2,17,14,5</sub> | 10.5 · 10.5<br><sub>o 52% · u 48%</sub> | 4.9<br><sub>3,1,6,10,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>3,2,3,2,8</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.4<br><sub>4,0,1,4,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.4 | 1.9 | 21.1 |
| Brandon Williams (GSW) | 98% | 24.4<br><sub>16,16,20,16,22</sub> | 16.6<br><sub>4,17,9,7,34</sub> | 13.5 · 13.5<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>1,1,4,3,5</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>3,2,3,3,5</sub> | 2.5<br><sub>o 62% · u 38%</sub> | 1.2<br><sub>0,2,0,0,3</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.0 | 0.3 | 1.9 | 23.7 |
| Charles Bassey (GSW) | 99% | 23.0<br><sub>30,16,5,6,30</sub> | 9.9<br><sub>13,12,2,2,6</sub> | 11.5 · 11.5<br><sub>o 45% · u 55%</sub> | 7.8<br><sub>13,5,2,2,12</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>2,0,0,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.2 | 19.3 |
| Georges Niang (GSW) | 99% | 22.2<br><sub>15,16,12,11,24</sub> | 8.8<br><sub>11,5,7,4,17</sub> | 7.5 · 6.5<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>2,4,0,1,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>3,2,2,0,0</sub> |  | 1.4<br><sub>1,1,1,0,3</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.5 | 0.2 | 1.2 | 13.4 |
| Will Richard (GSW) | 91% | 21.5<br><sub>25,11,14,12,15</sub> | 6.7<br><sub>15,0,0,0,4</sub> | 6.5 · 6.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>2,0,2,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>1,0,2,3,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.8<br><sub>1,0,0,0,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 1.0 | 0.2 | 0.8 | 10.7 |
| Al Horford (GSW) | 99% | 20.4<br><sub>-,13,24,17,-</sub> | 6.6<br><sub>-,0,12,3,-</sub> |  | 4.1<br><sub>-,1,7,2,-</sub> |  | 2.2<br><sub>-,0,2,1,-</sub> |  | 1.1<br><sub>-,0,2,1,-</sub> |  | 0.6 | 0.8 | 0.6 | 13.0 |
| LJ Cryer (GSW) | 52% | 17.4<br><sub>15,-,-,-,6</sub> | 8.2<br><sub>5,-,-,-,0</sub> |  | 1.4<br><sub>2,-,-,-,1</sub> |  | 1.9<br><sub>1,-,-,-,2</sub> |  | 1.5<br><sub>1,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.8 | 11.5 |
| Malevy Leons (GSW) | 48% | 16.8<br><sub>14,-,-,-,21</sub> | 3.8<br><sub>2,-,-,-,0</sub> |  | 3.1<br><sub>3,-,-,-,4</sub> |  | 1.0<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.8 | 0.6 | 0.7 | 8.0 |
| Graham Ike (GSW) | 63% | 16.7<br><sub>18,-,-,-,16</sub> | 6.2<br><sub>4,-,-,-,4</sub> |  | 3.6<br><sub>2,-,-,-,5</sub> |  | 2.3<br><sub>4,-,-,-,3</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.7 | 0.5 | 0.7 | 12.0 |
| Alperen Sengun (HOU) | 100% | 35.5<br><sub>34,36,32,40,38</sub> | 25.1<br><sub>25,26,27,36,28</sub> | 22.5 · 23.5 | 9.6<br><sub>5,10,11,18,8</sub> | 9.5 | 7.9<br><sub>7,7,7,4,6</sub> | 6.5 | 0.8<br><sub>1,2,1,1,1</sub> |  | 1.2 | 0.8 | 3.7 | 42.5 |
| Amen Thompson (HOU) | 98% | 35.5<br><sub>32,31,30,32,37</sub> | 19.6<br><sub>16,4,20,11,15</sub> | 17.5 · 18.5<br><sub>o 53% · u 47%</sub> | 7.4<br><sub>5,8,4,10,8</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>4,1,3,2,8</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 0.8<br><sub>1,1,2,0,0</sub> |  | 1.3 | 0.6 | 2.3 | 31.7 |
| Jabari Smith Jr. (HOU) | 99% | 34.0<br><sub>29,12,-,29,33</sub> | 17.9<br><sub>13,6,-,13,13</sub> | 16.5 · 16.5<br><sub>o 51% · u 49%</sub> | 6.6<br><sub>6,4,-,3,5</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>1,1,-,1,0</sub> |  | 2.4<br><sub>1,0,-,2,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.7 | 0.7 | 1.4 | 26.7 |
| Marcus Smart (HOU) | 98% | 29.2<br><sub>23,21,29,16,16</sub> | 10.8<br><sub>22,4,16,0,6</sub> | 10.5 · 10.5<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>0,6,5,1,0</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 4.1<br><sub>3,2,3,2,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.7<br><sub>4,0,4,0,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.3 | 0.5 | 2.1 | 17.9 |
| Reed Sheppard (HOU) | 99% | 28.9<br><sub>21,20,17,16,23</sub> | 14.4<br><sub>12,6,3,4,23</sub> | 13.5 · 13.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>1,2,2,1,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 3.5<br><sub>1,3,3,0,1</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>1,2,1,0,7</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.9 | 0.5 | 1.5 | 20.6 |
| Steven Adams (HOU) | 67% | 19.4<br><sub>-,-,13,6,13</sub> | 5.2<br><sub>-,-,2,1,2</sub> |  | 7.1<br><sub>-,-,4,2,3</sub> |  | 1.2<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.6 | 0.5 | 0.9 | 13.5 |
| Bogdan Bogdanovic (HOU) | 63% | 18.3<br><sub>-,6,13,5,-</sub> | 6.7<br><sub>-,0,3,0,-</sub> |  | 2.1<br><sub>-,0,3,0,-</sub> |  | 1.8<br><sub>-,0,3,1,-</sub> |  | 1.1<br><sub>-,0,1,0,-</sub> |  | 0.6 | 0.1 | 0.8 | 10.7 |
| Isaiah Crawford (HOU) | 76% | 18.0<br><sub>3,-,5,1,11</sub> | 4.8<br><sub>0,-,0,0,0</sub> |  | 3.3<br><sub>2,-,2,1,0</sub> |  | 1.0<br><sub>0,-,0,0,0</sub> |  | 0.5<br><sub>0,-,0,0,0</sub> |  | 0.6 | 0.4 | 0.6 | 9.0 |
| Jae'Sean Tate (HOU) | 83% | 17.3<br><sub>3,6,5,1,4</sub> | 5.6<br><sub>1,0,4,0,2</sub> |  | 4.0<br><sub>2,5,1,0,3</sub> |  | 1.5<br><sub>1,1,0,0,2</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.2 | 0.8 | 11.1 |
| Clint Capela (HOU) | 58% | 16.4<br><sub>14,10,-,-,4</sub> | 4.2<br><sub>2,4,-,-,0</sub> |  | 6.1<br><sub>5,9,-,-,2</sub> |  | 1.1<br><sub>0,0,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.6 | 0.9 | 0.7 | 11.4 |
| Quadir Copeland (HOU) | 80% | 14.0<br><sub>-,-,5,-,-</sub> | 4.6<br><sub>-,-,3,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 1.4<br><sub>-,-,1,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.6 | 0.3 | 1.1 | 6.5 |
| Bruce Thornton (HOU) | 63% | 14.0<br><sub>-,-,5,-,-</sub> | 5.7<br><sub>-,-,3,-,-</sub> |  | 1.1<br><sub>-,-,1,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.8<br><sub>-,-,1,-,-</sub> |  | 0.6 | 0.2 | 0.6 | 7.4 |
| Oscar Tshiebwe (HOU) | 52% | 12.7<br><sub>-,-,-,1,-</sub> | 4.0<br><sub>-,-,-,0,-</sub> |  | 5.1<br><sub>-,-,-,0,-</sub> |  | 1.0<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.6 | 0.3 | 0.6 | 10.1 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-30/`._
