# NBA model · Wed 30 Dec 2026 (US date)

Updated **Thu 31 Dec, 01:53 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-30/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| HOU @ GSW | player minutes | Reed Sheppard projected 32 min; most in his last 10 games is 24 | minutes 32 vs 19 this season; teammates out: Durant, Eason, VanVleet (~87 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| GSW to win | HOU @ GSW | draftkings | 2.84 | 2.60 | 2.17 | 46.2% | 38.4% | 38.4% | +9.1% | +31.1% | 1.2% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Williams AST over 7.5 (8+) | HOU @ GSW | draftkings | 22.00 | 19.16 | 12.43 | 8.0% | 4.2% | 5.2% | +14.8% | +77.0% | 0.2% |
| Brandon Williams AST over 5.5 (6+) | HOU @ GSW | draftkings | 6.90 | 6.20 | 4.24 | 23.6% | 13.5% | 16.1% | +11.2% | +62.8% | 0.5% |
| Brandon Williams PRA over 34.5 (35+) | HOU @ GSW | draftkings | 15.40 | 13.91 | 9.58 | 10.4% | 6.1% | 7.2% | +10.7% | +60.7% | 0.2% |
| Alperen Sengun PRA over 59.5 (60+) | HOU @ GSW | draftkings | 18.00 | 16.39 | 11.47 | 8.7% | 5.2% | 6.1% | +9.7% | +57.0% | 0.1% |
| Amen Thompson PTS over 29.5 (30+) | HOU @ GSW | draftkings | 14.80 | 13.50 | 9.44 | 10.6% | 6.3% | 7.4% | +9.7% | +56.7% | 0.2% |
| Alperen Sengun AST over 11.5 (12+) | HOU @ GSW | draftkings | 11.40 | 10.42 | 7.30 | 13.7% | 8.2% | 9.6% | +9.5% | +56.1% | 0.2% |
| Brandon Williams PRA over 29.5 (30+) | HOU @ GSW | draftkings | 7.30 | 6.70 | 4.74 | 21.1% | 12.8% | 14.9% | +9.0% | +54.1% | 0.4% |
| Gui Santos AST over 5.5 (6+) | HOU @ GSW | draftkings | 8.10 | 7.52 | 5.43 | 18.4% | 11.5% | 13.3% | +7.7% | +49.2% | 0.3% |
| Alperen Sengun PRA over 54.5 (55+) | HOU @ GSW | draftkings | 9.60 | 8.98 | 6.58 | 15.2% | 9.7% | 11.1% | +6.9% | +46.0% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Williams AST over 4.5 (5+) | HOU @ GSW | draftkings | 3.89 | 3.65 | 2.70 | 37.0% | 24.0% | 27.4% | +6.4% | +44.1% | 0.6% |
| Will Richard PTS over 7.5 (8+) | HOU @ GSW | draftkings | 2.61 | 2.48 | 2.79 | 35.8% | 41.9% | 40.3% | +5.3% | -6.5% | 0.8% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| HOU @ GSW | Thu 31 Dec 14:00 | 109.6–108.3 | HOU 54% | 1.86 / 2.17 | GSW +1.5 | 217.5 | GSW +5.5 covers 61%; o221.5 42% |

### HOU @ GSW
Out: Jimmy Butler III (GSW), Stephen Curry (GSW), Anthony Davis (GSW), De'Anthony Melton (GSW), Gary Payton II (GSW), Kevin Durant (HOU), Tari Eason (HOU), Fred VanVleet (HOU)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Georges Niang PTS over 6.5 (7+) | HOU @ GSW | neds | 1.91 | 1.86 | 1.57 | 63.8% | 50.4% | 53.9% | +2.9% | +21.9% | 0.8% |
| Charles Bassey PTS under 11.5 | HOU @ GSW | unibet | 1.93 | 1.87 | 1.59 | 63.1% | 50.0% | 53.3% | +2.8% | +21.5% | 0.7% |
| Brandon Williams PTS over 13.5 (14+) | HOU @ GSW | pointsbetau | 2.00 | 1.95 | 1.77 | 56.6% | 49.3% | 51.2% | +2.3% | +13.2% | 0.6% |
| Amen Thompson PTS under 18.5 | HOU @ GSW | tab | 1.95 | 1.93 | 1.94 | 51.6% | 51.9% | 51.8% | +1.2% | +0.8% | 0.3% |
| Gui Santos PTS over 10.5 (11+) | HOU @ GSW | sportsbet | 1.96 | 1.94 | 1.80 | 55.6% | 50.0% | 51.4% | +0.9% | +9.1% | 0.2% |
| Reed Sheppard PTS over 13.5 (14+) | HOU @ GSW | neds | 1.90 | 1.89 | 1.75 | 57.3% | 51.3% | 52.8% | +0.4% | +8.9% | 0.1% |
| Marcus Smart PTS over 10.5 (11+) | HOU @ GSW | pointsbetau | 2.00 | 1.99 | 1.83 | 54.6% | 48.7% | 50.2% | +0.4% | +9.2% | 0.1% |
| Brandin Podziemski PTS over 16.5 (17+) | HOU @ GSW | pointsbetau | 1.95 | 1.95 | 1.72 | 58.1% | 48.9% | 51.3% | +0.1% | +13.4% | 0.0% |

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Alperen Sengun | 100% | 35.6<br><sub>34,36,32,40,38</sub> | 24.8<br><sub>25,26,27,36,28</sub> | 22.5 · 23.5<br><sub>o 52% · u 48%</sub> | 9.6<br><sub>5,10,11,18,8</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 7.9<br><sub>7,7,7,4,6</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 0.8<br><sub>1,2,1,1,1</sub> |  | 1.2 | 0.8 | 3.7 | 42.3 |
| Amen Thompson | 100% | 35.5<br><sub>32,31,30,32,37</sub> | 19.2<br><sub>16,4,20,11,15</sub> | 17.5 · 18.5<br><sub>o 50% · u 50%</sub> | 7.3<br><sub>5,8,4,10,8</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>4,1,3,2,8</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 0.8<br><sub>1,1,2,0,0</sub> |  | 1.3 | 0.6 | 2.4 | 31.4 |
| Jabari Smith Jr. | 100% | 34.0<br><sub>29,12,-,29,33</sub> | 17.7<br><sub>13,6,-,13,13</sub> | 16.5 · 16.5<br><sub>o 50% · u 50%</sub> | 6.6<br><sub>6,4,-,3,5</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>1,1,-,1,0</sub> |  | 2.4<br><sub>1,0,-,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.7 | 0.7 | 1.4 | 26.4 |
| Marcus Smart | 100% | 32.5<br><sub>23,21,29,16,16</sub> | 11.8<br><sub>22,4,16,0,6</sub> | 10.5 · 10.5<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>0,6,5,1,0</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 4.5<br><sub>3,2,3,2,2</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.9<br><sub>4,0,4,0,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.5 | 0.5 | 2.4 | 19.7 |
| Reed Sheppard | 100% | 31.9<br><sub>21,20,17,16,23</sub> | 15.7<br><sub>12,6,3,4,23</sub> | 13.5 · 13.5<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>1,2,2,1,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>1,3,3,0,1</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>1,2,1,0,7</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.1 | 0.6 | 1.6 | 22.4 |
| Steven Adams | 67% | 19.5<br><sub>-,-,13,6,13</sub> | 5.1<br><sub>-,-,2,1,2</sub> |  | 7.1<br><sub>-,-,4,2,3</sub> |  | 1.2<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.6 | 0.5 | 1.0 | 13.5 |
| Bogdan Bogdanovic | 63% | 18.3<br><sub>-,6,13,5,-</sub> | 6.6<br><sub>-,0,3,0,-</sub> |  | 2.1<br><sub>-,0,3,0,-</sub> |  | 1.8<br><sub>-,0,3,1,-</sub> |  | 1.0<br><sub>-,0,1,0,-</sub> |  | 0.7 | 0.1 | 0.8 | 10.5 |
| Isaiah Crawford | 76% | 17.9<br><sub>3,-,5,1,11</sub> | 4.6<br><sub>0,-,0,0,0</sub> |  | 3.3<br><sub>2,-,2,1,0</sub> |  | 1.0<br><sub>0,-,0,0,0</sub> |  | 0.5<br><sub>0,-,0,0,0</sub> |  | 0.6 | 0.4 | 0.6 | 8.9 |
| Jae'Sean Tate | 83% | 17.3<br><sub>3,6,5,1,4</sub> | 5.4<br><sub>1,0,4,0,2</sub> |  | 4.1<br><sub>2,5,1,0,3</sub> |  | 1.5<br><sub>1,1,0,0,2</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.2 | 0.8 | 11.1 |
| Clint Capela | 58% | 16.0<br><sub>14,10,-,-,4</sub> | 4.0<br><sub>2,4,-,-,0</sub> |  | 6.0<br><sub>5,9,-,-,2</sub> |  | 1.0<br><sub>0,0,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.6 | 0.9 | 0.6 | 11.1 |
| Bruce Thornton | 63% | 13.9<br><sub>-,-,5,-,-</sub> | 5.5<br><sub>-,-,3,-,-</sub> |  | 1.1<br><sub>-,-,1,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,1,-,-</sub> |  | 0.5 | 0.2 | 0.6 | 7.3 |
| Quadir Copeland | 80% | 13.8<br><sub>-,-,5,-,-</sub> | 4.4<br><sub>-,-,3,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 1.4<br><sub>-,-,1,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.6 | 0.2 | 1.0 | 6.3 |
| Oscar Tshiebwe | 52% | 12.8<br><sub>-,-,-,1,-</sub> | 4.0<br><sub>-,-,-,0,-</sub> |  | 5.1<br><sub>-,-,-,0,-</sub> |  | 1.0<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.6 | 0.3 | 0.5 | 10.1 |

</details>

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 100% | 34.8<br><sub>33,37,34,36,31</sub> | 19.1<br><sub>29,24,16,12,15</sub> | 16.5 · 15.5<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>4,5,5,3,0</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>11,1,3,4,1</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>7,5,3,2,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.2 | 2.2 | 28.5 |
| Yaxel Lendeborg | 100% | 34.1<br><sub>33,34,36,34,32</sub> | 19.1<br><sub>13,9,15,28,16</sub> | 18.5 · 18.5<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>4,10,7,11,4</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>6,8,8,4,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>1,1,1,4,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.6 | 3.0 | 31.7 |
| Gui Santos | 100% | 28.8<br><sub>27,23,30,30,28</sub> | 12.0<br><sub>18,2,17,14,5</sub> | 10.5 · 10.5<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>3,1,6,10,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>3,2,3,2,8</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.4<br><sub>4,0,1,4,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.4 | 1.8 | 20.5 |
| Charles Bassey | 100% | 24.2<br><sub>30,16,5,6,30</sub> | 10.5<br><sub>13,12,2,2,6</sub> | 11.5 · 11.5<br><sub>o 46% · u 54%</sub> | 8.2<br><sub>13,5,2,2,12</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>2,0,0,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.3 | 20.4 |
| Brandon Williams | 98% | 23.8<br><sub>16,16,20,16,22</sub> | 15.8<br><sub>4,17,9,7,34</sub> | 13.5 · 13.5<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>1,1,4,3,5</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>3,2,3,3,5</sub> | 2.5<br><sub>o 62% · u 38%</sub> | 1.1<br><sub>0,2,0,0,3</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.9 | 0.3 | 1.9 | 22.7 |
| Malevy Leons | 100% | 22.7<br><sub>14,-,-,-,21</sub> | 5.0<br><sub>2,-,-,-,0</sub> |  | 4.2<br><sub>3,-,-,-,4</sub> |  | 1.4<br><sub>0,-,-,-,0</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 1.1 | 0.8 | 0.9 | 10.6 |
| Georges Niang | 99% | 21.7<br><sub>15,16,12,11,24</sub> | 8.8<br><sub>11,5,7,4,17</sub> | 7.5 · 6.5<br><sub>o 54% · u 46%</sub> | 2.8<br><sub>2,4,0,1,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>3,2,2,0,0</sub> |  | 1.3<br><sub>1,1,1,0,3</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.5 | 0.2 | 1.1 | 13.3 |
| Will Richard | 91% | 21.0<br><sub>25,11,14,12,15</sub> | 6.6<br><sub>15,0,0,0,4</sub> | 7.5 · 6.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>2,0,2,2,2</sub> |  | 1.4<br><sub>1,0,2,3,1</sub> |  | 0.8<br><sub>1,0,0,0,0</sub> |  | 1.0 | 0.2 | 0.8 | 10.7 |
| Al Horford | 99% | 19.7<br><sub>-,13,24,17,-</sub> | 6.6<br><sub>-,0,12,3,-</sub> |  | 4.0<br><sub>-,1,7,2,-</sub> |  | 2.1<br><sub>-,0,2,1,-</sub> |  | 1.0<br><sub>-,0,2,1,-</sub> |  | 0.5 | 0.8 | 0.6 | 12.7 |
| LJ Cryer | 52% | 16.8<br><sub>15,-,-,-,6</sub> | 7.8<br><sub>5,-,-,-,0</sub> |  | 1.4<br><sub>2,-,-,-,1</sub> |  | 1.8<br><sub>1,-,-,-,2</sub> |  | 1.4<br><sub>1,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.8 | 11.0 |
| Graham Ike | 63% | 16.3<br><sub>18,-,-,-,16</sub> | 6.0<br><sub>4,-,-,-,4</sub> |  | 3.5<br><sub>2,-,-,-,5</sub> |  | 2.3<br><sub>4,-,-,-,3</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.7 | 0.5 | 0.8 | 11.8 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-30/`._
