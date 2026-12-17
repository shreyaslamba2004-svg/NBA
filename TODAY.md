# NBA model · Thu 17 Dec 2026 (US date)

Updated **Fri 18 Dec, 04:58 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-17/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic AST over 15.5 (16+) | ATL @ DEN | draftkings | 21.00 | 18.59 | 11.92 | 8.4% | 4.5% | 5.4% | +13.0% | +76.2% | 0.2% |
| Nikola Jokic AST over 13.5 (14+) | ATL @ DEN | draftkings | 9.50 | 8.54 | 5.63 | 17.8% | 9.8% | 11.7% | +11.2% | +68.8% | 0.3% |
| Scoot Henderson AST over 5.5 (6+) | POR @ IND | draftkings | 12.40 | 11.48 | 7.99 | 12.5% | 7.5% | 8.7% | +8.0% | +55.2% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| POR @ IND | Fri 18 Dec 11:00 | 112.7–115.5 | POR 42% | 2.39 / 1.72 | IND -3.5 | 227.5 | IND +2.5 covers 64%; o228.5 49% |
| DAL @ PHI | Fri 18 Dec 11:00 | 111.2–112.7 | DAL 45% | 2.22 / 1.82 | PHI -2.5 | 223.5 | PHI -8.5 covers 31%; o225.5 46% |
| ATL @ DEN | Fri 18 Dec 13:00 | 115.5–118.7 | ATL 42% | 2.40 / 1.71 | DEN -3.5 | 234.5 | DEN -4.5 covers 47%; o233.5 51% |

### POR @ IND
Out: Johnny Furphy (IND), Quenton Jackson (IND), Ben Sheppard (IND), Vit Krejci (POR), Damian Lillard (POR), Shaedon Sharpe (POR)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.7–115.5 | POR 42% | 2.39 / 1.72 | IND -3.5 | 227.5 | IND +2.5 covers 64%; o228.5 49% |
| Expected (weighted by chance each plays) | 112.5–116.2 | POR 40% | 2.52 / 1.66 | IND -3.5 | 228.5 | IND +2.5 covers 66%; o228.5 50% |
| if Tyrese Haliburton plays | 112.2–116.6 | POR 38% | 2.65 / 1.61 | IND -4.5 | 228.5 | IND +2.5 covers 68%; o228.5 50% |
| if Jrue Holiday plays | 114.1–115.3 | POR 47% | 2.14 / 1.88 | IND -1.5 | 229.5 | IND +2.5 covers 60%; o228.5 51% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Haliburton (IND) | Day-To-Day | 70% | 25.1 | 14.5 | 3.4 | 6.2 | 1.9 | 1.1 | 0.6 | 1.7 | 24.0 | full tables below |
| Jrue Holiday (POR) | Doubtful | 20% | 26.4 | 13.0 | 3.7 | 4.3 | 1.9 | 0.9 | 0.2 | 2.1 | 20.9 | full tables below |

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija | 96% | 34.9<br><sub>33,39,33,35,37</sub> | 26.0<br><sub>27,23,27,25,25</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 7.5<br><sub>8,9,9,8,3</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 6.8<br><sub>10,5,4,11,6</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>3,4,3,3,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.6 | 3.9 | 40.3 |
| Toumani Camara | 99% | 34.7<br><sub>34,37,32,37,35</sub> | 13.9<br><sub>18,5,17,20,13</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>8,6,4,4,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>1,3,3,2,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 2.3<br><sub>4,1,4,4,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.7 | 1.5 | 21.2 |
| Ja Morant | 88% | 33.1<br><sub>26,33,32,39,34</sub> | 21.7<br><sub>14,26,12,20,21</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>1,3,3,1,7</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>4,1,0,7,4</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>2,4,0,2,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.3 | 3.5 | 32.1 |
| Donovan Clingan | 99% | 30.2<br><sub>31,28,27,31,27</sub> | 12.0<br><sub>13,12,6,10,13</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 12.2<br><sub>14,6,10,12,8</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>1,2,3,3,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9<br><sub>0,2,0,0,0</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 0.6 | 1.9 | 1.3 | 26.8 |
| Scoot Henderson | 99% | 29.6<br><sub>33,34,21,25,29</sub> | 15.6<br><sub>26,15,9,19,11</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>3,3,3,3,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 3.3<br><sub>2,3,3,2,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>4,3,1,5,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.3 | 2.3 | 22.1 |
| Sidy Cissoko | 99% | 27.7<br><sub>28,21,27,29,24</sub> | 7.9<br><sub>2,2,14,3,9</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>4,4,2,7,5</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>2,3,3,5,0</sub> |  | 1.1<br><sub>0,0,4,0,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.5 | 1.2 | 13.8 |
| Jayson Kent | 88% | 20.5<br><sub>6,7,8,26,26</sub> | 7.3<br><sub>3,0,3,14,10</sub> |  | 2.9<br><sub>2,0,1,4,5</sub> |  | 0.7<br><sub>0,0,0,0,1</sub> |  | 1.2<br><sub>1,0,1,4,2</sub> |  | 0.7 | 0.2 | 0.8 | 10.9 |
| Robert Williams III | 91% | 17.4<br><sub>-,17,19,13,15</sub> | 5.5<br><sub>-,0,3,0,0</sub> | 4.5 · –<br><sub>o 49% · u 51%</sub> | 7.0<br><sub>-,10,10,2,7</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.1<br><sub>-,1,0,1,0</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.6 | 1.2 | 0.8 | 13.5 |
| Chris Youngblood | 80% | 11.1<br><sub>8,8,14,-,1</sub> | 4.6<br><sub>0,5,0,-,3</sub> |  | 1.4<br><sub>2,0,2,-,0</sub> |  | 0.7<br><sub>0,0,0,-,1</sub> |  | 0.6<br><sub>0,1,0,-,1</sub> |  | 0.3 | 0.1 | 0.5 | 6.7 |
| Micah Potter | 88% | 11.1<br><sub>16,10,16,5,1</sub> | 4.0<br><sub>3,0,2,3,0</sub> |  | 3.1<br><sub>5,2,5,1,0</sub> |  | 0.7<br><sub>3,1,2,0,0</sub> |  | 0.4<br><sub>0,0,0,1,0</sub> |  | 0.3 | 0.3 | 0.5 | 7.8 |
| Branden Carlson | 67% | 8.7<br><sub>-,2,5,-,8</sub> | 2.5<br><sub>-,0,0,-,3</sub> |  | 2.2<br><sub>-,1,2,-,1</sub> |  | 0.5<br><sub>-,0,1,-,1</sub> |  | 0.1<br><sub>-,0,0,-,1</sub> |  | 0.2 | 0.3 | 0.4 | 5.1 |
| John Tonje | 67% | 6.8<br><sub>-,2,5,-,1</sub> | 3.3<br><sub>-,0,2,-,3</sub> |  | 1.6<br><sub>-,0,1,-,1</sub> |  | 0.6<br><sub>-,0,0,-,0</sub> |  | 0.3<br><sub>-,0,0,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 5.5 |

</details>

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 98% | 33.4<br><sub>35,27,28,38,29</sub> | 14.4<br><sub>10,5,4,11,8</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>2,2,3,3,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 7.8<br><sub>12,6,4,10,6</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>2,1,0,3,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.2 | 2.6 | 24.9 |
| Pascal Siakam | 98% | 31.2<br><sub>33,25,28,30,23</sub> | 22.3<br><sub>24,22,20,19,14</sub> | 22.5 · –<br><sub>o 46% · u 54%</sub> | 5.5<br><sub>8,1,6,5,2</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 3.5<br><sub>2,4,3,3,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.8<br><sub>3,3,4,2,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.4 | 1.9 | 31.3 |
| Aaron Nesmith | 93% | 31.0<br><sub>32,30,33,34,23</sub> | 13.5<br><sub>16,17,10,32,13</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 4.0<br><sub>4,2,6,6,1</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>3,4,4,3,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.8<br><sub>2,2,2,6,3</sub> | 2.5<br><sub>o 35% · u 65%</sub> | 0.9 | 0.5 | 1.5 | 20.0 |
| Kelly Oubre Jr. | 98% | 29.7<br><sub>24,32,33,31,30</sub> | 13.5<br><sub>14,16,14,8,33</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>3,5,7,4,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>2,1,0,2,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.6<br><sub>1,4,2,2,8</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.7 | 1.2 | 19.2 |
| Ivica Zubac | 97% | 28.5<br><sub>19,24,32,36,24</sub> | 14.4<br><sub>12,16,14,28,7</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 10.5<br><sub>4,12,13,16,8</sub> | 10.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>2,4,1,3,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.7 | 1.7 | 27.2 |
| Obi Toppin | 98% | 20.6<br><sub>16,24,20,18,24</sub> | 11.1<br><sub>8,13,9,9,15</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 4.2<br><sub>2,6,5,4,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>3,1,0,3,2</sub> |  | 1.3<br><sub>2,2,1,1,3</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.7 | 0.3 | 1.0 | 17.0 |
| T.J. McConnell | 91% | 17.5<br><sub>-,17,15,18,16</sub> | 8.9<br><sub>-,5,4,8,8</sub> |  | 2.3<br><sub>-,1,1,3,3</sub> |  | 5.0<br><sub>-,6,4,2,7</sub> |  | 0.2<br><sub>-,1,0,0,0</sub> |  | 1.2 | 0.2 | 1.4 | 16.2 |
| Jalen Slawson | 98% | 15.5<br><sub>12,4,9,14,21</sub> | 5.1<br><sub>4,3,3,5,5</sub> |  | 3.6<br><sub>2,1,0,2,7</sub> |  | 1.6<br><sub>2,0,2,0,4</sub> |  | 0.4<br><sub>0,0,1,1,1</sub> |  | 1.0 | 0.7 | 0.8 | 10.3 |
| Jarace Walker | 58% | 13.9<br><sub>-,8,-,-,10</sub> | 5.6<br><sub>-,1,-,-,6</sub> |  | 3.3<br><sub>-,3,-,-,2</sub> |  | 1.5<br><sub>-,0,-,-,2</sub> |  | 0.6<br><sub>-,0,-,-,0</sub> |  | 0.6 | 0.2 | 0.8 | 10.4 |
| Jay Huff | 86% | 13.1<br><sub>20,3,16,2,10</sub> | 6.4<br><sub>12,0,13,0,5</sub> |  | 2.5<br><sub>4,2,5,0,3</sub> |  | 0.8<br><sub>0,1,1,0,0</sub> |  | 0.7<br><sub>1,0,3,0,0</sub> |  | 0.4 | 0.8 | 0.6 | 9.7 |
| Braden Smith | 67% | 13.0<br><sub>26,4,-,9,-</sub> | 4.0<br><sub>8,0,-,2,-</sub> |  | 1.5<br><sub>4,0,-,3,-</sub> |  | 2.6<br><sub>11,0,-,1,-</sub> |  | 0.3<br><sub>2,0,-,0,-</sub> |  | 0.7 | 0.2 | 0.8 | 8.1 |
| Larry Nance Jr. | 88% | 11.4<br><sub>8,19,-,10,10</sub> | 3.8<br><sub>6,7,-,0,2</sub> |  | 2.5<br><sub>3,4,-,0,1</sub> |  | 0.8<br><sub>0,1,-,2,1</sub> |  | 0.3<br><sub>1,1,-,0,0</sub> |  | 0.6 | 0.2 | 0.5 | 7.0 |
| Kobe Brown | 67% | 11.3<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 6.8 |

</details>

<details><summary>if Tyrese Haliburton plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard (IND) | 98% | 31.5<br><sub>35,27,28,38,29</sub> | 12.8<br><sub>10,5,4,11,8</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>2,2,3,3,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 6.7<br><sub>12,6,4,10,6</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>2,1,0,3,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.2 | 2.2 | 22.1 |
| Pascal Siakam (IND) | 98% | 30.7<br><sub>33,25,28,30,23</sub> | 21.1<br><sub>24,22,20,19,14</sub> | 22.5 · –<br><sub>o 46% · u 54%</sub> | 5.4<br><sub>8,1,6,5,2</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 3.2<br><sub>2,4,3,3,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.7<br><sub>3,3,4,2,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.4 | 1.7 | 29.7 |
| Aaron Nesmith (IND) | 93% | 28.7<br><sub>32,30,33,34,23</sub> | 12.0<br><sub>16,17,10,32,13</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 3.8<br><sub>4,2,6,6,1</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>3,4,4,3,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>2,2,2,6,3</sub> | 2.5<br><sub>o 35% · u 65%</sub> | 0.8 | 0.5 | 1.3 | 17.8 |
| Kelly Oubre Jr. (IND) | 98% | 27.4<br><sub>24,32,33,31,30</sub> | 12.2<br><sub>14,16,14,8,33</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 4.2<br><sub>3,5,7,4,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>2,1,0,2,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.4<br><sub>1,4,2,2,8</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.6 | 1.0 | 17.6 |
| Ivica Zubac (IND) | 97% | 26.8<br><sub>19,24,32,36,24</sub> | 13.2<br><sub>12,16,14,28,7</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 10.0<br><sub>4,12,13,16,8</sub> | 10.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>2,4,1,3,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.7 | 1.5 | 25.1 |
| Tyrese Haliburton (IND) | 100% | 25.1<br><sub>-,21,26,-,19</sub> | 14.5<br><sub>-,33,14,-,13</sub> |  | 3.4<br><sub>-,3,2,-,2</sub> |  | 6.2<br><sub>-,4,8,-,7</sub> |  | 1.9<br><sub>-,6,2,-,2</sub> |  | 1.1 | 0.6 | 1.7 | 24.0 |
| Obi Toppin (IND) | 98% | 19.7<br><sub>16,24,20,18,24</sub> | 10.3<br><sub>8,13,9,9,15</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 4.1<br><sub>2,6,5,4,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.5<br><sub>3,1,0,3,2</sub> |  | 1.2<br><sub>2,2,1,1,3</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.7 | 0.3 | 0.9 | 15.9 |
| T.J. McConnell (IND) | 91% | 15.7<br><sub>-,17,15,18,16</sub> | 7.7<br><sub>-,5,4,8,8</sub> |  | 2.2<br><sub>-,1,1,3,3</sub> |  | 4.3<br><sub>-,6,4,2,7</sub> |  | 0.2<br><sub>-,1,0,0,0</sub> |  | 1.0 | 0.2 | 1.2 | 14.2 |
| Jalen Slawson (IND) | 98% | 14.3<br><sub>12,4,9,14,21</sub> | 4.6<br><sub>4,3,3,5,5</sub> |  | 3.4<br><sub>2,1,0,2,7</sub> |  | 1.4<br><sub>2,0,2,0,4</sub> |  | 0.4<br><sub>0,0,1,1,1</sub> |  | 0.9 | 0.7 | 0.7 | 9.4 |
| Jay Huff (IND) | 86% | 12.1<br><sub>20,3,16,2,10</sub> | 5.8<br><sub>12,0,13,0,5</sub> |  | 2.4<br><sub>4,2,5,0,3</sub> |  | 0.7<br><sub>0,1,1,0,0</sub> |  | 0.6<br><sub>1,0,3,0,0</sub> |  | 0.3 | 0.8 | 0.5 | 8.9 |
| Jarace Walker (IND) | 58% | 12.0<br><sub>-,8,-,-,10</sub> | 4.7<br><sub>-,1,-,-,6</sub> |  | 2.9<br><sub>-,3,-,-,2</sub> |  | 1.3<br><sub>-,0,-,-,2</sub> |  | 0.5<br><sub>-,0,-,-,0</sub> |  | 0.5 | 0.2 | 0.7 | 9.0 |
| Braden Smith (IND) | 67% | 10.0<br><sub>26,4,-,9,-</sub> | 2.9<br><sub>8,0,-,2,-</sub> |  | 1.1<br><sub>4,0,-,3,-</sub> |  | 1.9<br><sub>11,0,-,1,-</sub> |  | 0.2<br><sub>2,0,-,0,-</sub> |  | 0.6 | 0.2 | 0.6 | 6.0 |
| Larry Nance Jr. (IND) | 88% | 9.8<br><sub>8,19,-,10,10</sub> | 3.2<br><sub>6,7,-,0,2</sub> |  | 2.2<br><sub>3,4,-,0,1</sub> |  | 0.6<br><sub>0,1,-,2,1</sub> |  | 0.3<br><sub>1,1,-,0,0</sub> |  | 0.5 | 0.2 | 0.4 | 6.0 |
| Kobe Brown (IND) | 67% | 8.0<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.7 |
| Deni Avdija (POR) | 96% | 34.9<br><sub>33,39,33,35,37</sub> | 25.9<br><sub>27,23,27,25,25</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 7.4<br><sub>8,9,9,8,3</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 6.8<br><sub>10,5,4,11,6</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>3,4,3,3,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.6 | 3.9 | 40.1 |
| Toumani Camara (POR) | 99% | 34.6<br><sub>34,37,32,37,35</sub> | 13.8<br><sub>18,5,17,20,13</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>8,6,4,4,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>1,3,3,2,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 2.3<br><sub>4,1,4,4,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.6 | 1.5 | 21.1 |
| Ja Morant (POR) | 88% | 33.1<br><sub>26,33,32,39,34</sub> | 21.7<br><sub>14,26,12,20,21</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>1,3,3,1,7</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>4,1,0,7,4</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>2,4,0,2,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.3 | 3.5 | 32.0 |
| Donovan Clingan (POR) | 99% | 30.3<br><sub>31,28,27,31,27</sub> | 12.0<br><sub>13,12,6,10,13</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 12.3<br><sub>14,6,10,12,8</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>1,2,3,3,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9<br><sub>0,2,0,0,0</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 0.6 | 1.9 | 1.4 | 26.8 |
| Scoot Henderson (POR) | 99% | 29.6<br><sub>33,34,21,25,29</sub> | 15.7<br><sub>26,15,9,19,11</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>3,3,3,3,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 3.3<br><sub>2,3,3,2,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>4,3,1,5,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.3 | 2.4 | 22.2 |
| Sidy Cissoko (POR) | 99% | 27.7<br><sub>28,21,27,29,24</sub> | 7.9<br><sub>2,2,14,3,9</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>4,4,2,7,5</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>2,3,3,5,0</sub> |  | 1.1<br><sub>0,0,4,0,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.5 | 1.2 | 13.9 |
| Jayson Kent (POR) | 88% | 20.6<br><sub>6,7,8,26,26</sub> | 7.2<br><sub>3,0,3,14,10</sub> |  | 2.9<br><sub>2,0,1,4,5</sub> |  | 0.7<br><sub>0,0,0,0,1</sub> |  | 1.1<br><sub>1,0,1,4,2</sub> |  | 0.7 | 0.2 | 0.8 | 10.8 |
| Robert Williams III (POR) | 91% | 17.3<br><sub>-,17,19,13,15</sub> | 5.5<br><sub>-,0,3,0,0</sub> | 4.5 · –<br><sub>o 49% · u 51%</sub> | 7.0<br><sub>-,10,10,2,7</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.1<br><sub>-,1,0,1,0</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.6 | 1.2 | 0.8 | 13.5 |
| Micah Potter (POR) | 88% | 11.2<br><sub>16,10,16,5,1</sub> | 4.0<br><sub>3,0,2,3,0</sub> |  | 3.1<br><sub>5,2,5,1,0</sub> |  | 0.7<br><sub>3,1,2,0,0</sub> |  | 0.4<br><sub>0,0,0,1,0</sub> |  | 0.3 | 0.3 | 0.5 | 7.8 |
| Chris Youngblood (POR) | 80% | 11.2<br><sub>8,8,14,-,1</sub> | 4.6<br><sub>0,5,0,-,3</sub> |  | 1.4<br><sub>2,0,2,-,0</sub> |  | 0.7<br><sub>0,0,0,-,1</sub> |  | 0.6<br><sub>0,1,0,-,1</sub> |  | 0.3 | 0.1 | 0.5 | 6.7 |
| Branden Carlson (POR) | 67% | 8.7<br><sub>-,2,5,-,8</sub> | 2.4<br><sub>-,0,0,-,3</sub> |  | 2.2<br><sub>-,1,2,-,1</sub> |  | 0.4<br><sub>-,0,1,-,1</sub> |  | 0.1<br><sub>-,0,0,-,1</sub> |  | 0.2 | 0.3 | 0.4 | 5.0 |
| John Tonje (POR) | 67% | 6.8<br><sub>-,2,5,-,1</sub> | 3.3<br><sub>-,0,2,-,3</sub> |  | 1.6<br><sub>-,0,1,-,1</sub> |  | 0.6<br><sub>-,0,0,-,0</sub> |  | 0.3<br><sub>-,0,0,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 5.5 |

</details>

<details><summary>if Jrue Holiday plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard (IND) | 98% | 33.4<br><sub>35,27,28,38,29</sub> | 14.3<br><sub>10,5,4,11,8</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>2,2,3,3,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 7.8<br><sub>12,6,4,10,6</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>2,1,0,3,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.2 | 2.6 | 24.9 |
| Pascal Siakam (IND) | 98% | 31.3<br><sub>33,25,28,30,23</sub> | 22.3<br><sub>24,22,20,19,14</sub> | 22.5 · –<br><sub>o 46% · u 54%</sub> | 5.5<br><sub>8,1,6,5,2</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 3.5<br><sub>2,4,3,3,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.7<br><sub>3,3,4,2,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.4 | 1.9 | 31.3 |
| Aaron Nesmith (IND) | 93% | 31.0<br><sub>32,30,33,34,23</sub> | 13.4<br><sub>16,17,10,32,13</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 4.1<br><sub>4,2,6,6,1</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>3,4,4,3,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.8<br><sub>2,2,2,6,3</sub> | 2.5<br><sub>o 35% · u 65%</sub> | 0.9 | 0.5 | 1.5 | 20.0 |
| Kelly Oubre Jr. (IND) | 98% | 29.7<br><sub>24,32,33,31,30</sub> | 13.5<br><sub>14,16,14,8,33</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>3,5,7,4,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>2,1,0,2,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.6<br><sub>1,4,2,2,8</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.7 | 1.2 | 19.2 |
| Ivica Zubac (IND) | 97% | 28.5<br><sub>19,24,32,36,24</sub> | 14.4<br><sub>12,16,14,28,7</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 10.5<br><sub>4,12,13,16,8</sub> | 10.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>2,4,1,3,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.7 | 1.7 | 27.2 |
| Obi Toppin (IND) | 98% | 20.6<br><sub>16,24,20,18,24</sub> | 11.1<br><sub>8,13,9,9,15</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 4.2<br><sub>2,6,5,4,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>3,1,0,3,2</sub> |  | 1.3<br><sub>2,2,1,1,3</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.3 | 1.0 | 17.0 |
| T.J. McConnell (IND) | 91% | 17.4<br><sub>-,17,15,18,16</sub> | 8.8<br><sub>-,5,4,8,8</sub> |  | 2.3<br><sub>-,1,1,3,3</sub> |  | 5.0<br><sub>-,6,4,2,7</sub> |  | 0.2<br><sub>-,1,0,0,0</sub> |  | 1.2 | 0.2 | 1.4 | 16.1 |
| Jalen Slawson (IND) | 98% | 15.5<br><sub>12,4,9,14,21</sub> | 5.1<br><sub>4,3,3,5,5</sub> |  | 3.6<br><sub>2,1,0,2,7</sub> |  | 1.6<br><sub>2,0,2,0,4</sub> |  | 0.4<br><sub>0,0,1,1,1</sub> |  | 1.0 | 0.7 | 0.8 | 10.3 |
| Jarace Walker (IND) | 58% | 13.8<br><sub>-,8,-,-,10</sub> | 5.5<br><sub>-,1,-,-,6</sub> |  | 3.2<br><sub>-,3,-,-,2</sub> |  | 1.5<br><sub>-,0,-,-,2</sub> |  | 0.6<br><sub>-,0,-,-,0</sub> |  | 0.6 | 0.2 | 0.8 | 10.2 |
| Braden Smith (IND) | 67% | 13.1<br><sub>26,4,-,9,-</sub> | 4.0<br><sub>8,0,-,2,-</sub> |  | 1.4<br><sub>4,0,-,3,-</sub> |  | 2.6<br><sub>11,0,-,1,-</sub> |  | 0.3<br><sub>2,0,-,0,-</sub> |  | 0.7 | 0.2 | 0.8 | 8.1 |
| Jay Huff (IND) | 86% | 13.0<br><sub>20,3,16,2,10</sub> | 6.4<br><sub>12,0,13,0,5</sub> |  | 2.5<br><sub>4,2,5,0,3</sub> |  | 0.8<br><sub>0,1,1,0,0</sub> |  | 0.7<br><sub>1,0,3,0,0</sub> |  | 0.4 | 0.8 | 0.6 | 9.7 |
| Larry Nance Jr. (IND) | 88% | 11.5<br><sub>8,19,-,10,10</sub> | 3.8<br><sub>6,7,-,0,2</sub> |  | 2.5<br><sub>3,4,-,0,1</sub> |  | 0.8<br><sub>0,1,-,2,1</sub> |  | 0.4<br><sub>1,1,-,0,0</sub> |  | 0.6 | 0.2 | 0.5 | 7.1 |
| Kobe Brown (IND) | 67% | 11.2<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 6.8 |
| Deni Avdija (POR) | 96% | 32.6<br><sub>33,39,33,35,37</sub> | 24.2<br><sub>27,23,27,25,25</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 7.1<br><sub>8,9,9,8,3</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 6.3<br><sub>10,5,4,11,6</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>3,4,3,3,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.6 | 3.5 | 37.6 |
| Toumani Camara (POR) | 99% | 32.1<br><sub>34,37,32,37,35</sub> | 12.8<br><sub>18,5,17,20,13</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 4.8<br><sub>8,6,4,4,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>1,3,3,2,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 2.1<br><sub>4,1,4,4,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.6 | 1.3 | 19.6 |
| Ja Morant (POR) | 88% | 30.5<br><sub>26,33,32,39,34</sub> | 19.7<br><sub>14,26,12,20,21</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>1,3,3,1,7</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>4,1,0,7,4</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>2,4,0,2,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.3 | 3.0 | 29.1 |
| Donovan Clingan (POR) | 99% | 27.7<br><sub>31,28,27,31,27</sub> | 11.1<br><sub>13,12,6,10,13</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 11.3<br><sub>14,6,10,12,8</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>1,2,3,3,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.8<br><sub>0,2,0,0,0</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 0.6 | 1.7 | 1.1 | 24.8 |
| Scoot Henderson (POR) | 99% | 26.8<br><sub>33,34,21,25,29</sub> | 13.8<br><sub>26,15,9,19,11</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>3,3,3,3,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>2,3,3,2,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>4,3,1,5,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.8 | 0.3 | 2.0 | 19.6 |
| Jrue Holiday (POR) | 100% | 26.4<br><sub>27,-,-,-,-</sub> | 13.0<br><sub>12,-,-,-,-</sub> |  | 3.7<br><sub>5,-,-,-,-</sub> |  | 4.3<br><sub>3,-,-,-,-</sub> |  | 1.9<br><sub>2,-,-,-,-</sub> |  | 0.9 | 0.2 | 2.1 | 20.9 |
| Sidy Cissoko (POR) | 99% | 24.6<br><sub>28,21,27,29,24</sub> | 7.3<br><sub>2,2,14,3,9</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>4,4,2,7,5</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>2,3,3,5,0</sub> |  | 0.9<br><sub>0,0,4,0,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.4 | 0.9 | 12.5 |
| Robert Williams III (POR) | 91% | 16.1<br><sub>-,17,19,13,15</sub> | 5.1<br><sub>-,0,3,0,0</sub> | 4.5 · –<br><sub>o 49% · u 51%</sub> | 6.6<br><sub>-,10,10,2,7</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.0<br><sub>-,1,0,1,0</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.5 | 1.1 | 0.7 | 12.7 |
| Jayson Kent (POR) | 88% | 15.5<br><sub>6,7,8,26,26</sub> | 5.5<br><sub>3,0,3,14,10</sub> |  | 2.2<br><sub>2,0,1,4,5</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.8<br><sub>1,0,1,4,2</sub> |  | 0.5 | 0.1 | 0.6 | 8.3 |
| Micah Potter (POR) | 88% | 7.8<br><sub>16,10,16,5,1</sub> | 2.8<br><sub>3,0,2,3,0</sub> |  | 2.3<br><sub>5,2,5,1,0</sub> |  | 0.5<br><sub>3,1,2,0,0</sub> |  | 0.2<br><sub>0,0,0,1,0</sub> |  | 0.2 | 0.2 | 0.4 | 5.6 |
| Chris Youngblood (POR) | 80% | 6.7<br><sub>8,8,14,-,1</sub> | 2.9<br><sub>0,5,0,-,3</sub> |  | 0.9<br><sub>2,0,2,-,0</sub> |  | 0.5<br><sub>0,0,0,-,1</sub> |  | 0.3<br><sub>0,1,0,-,1</sub> |  | 0.2 | 0.1 | 0.3 | 4.3 |
| Branden Carlson (POR) | 67% | 6.3<br><sub>-,2,5,-,8</sub> | 1.9<br><sub>-,0,0,-,3</sub> |  | 1.6<br><sub>-,1,2,-,1</sub> |  | 0.3<br><sub>-,0,1,-,1</sub> |  | 0.1<br><sub>-,0,0,-,1</sub> |  | 0.2 | 0.2 | 0.3 | 3.8 |
| John Tonje (POR) | 67% | 5.9<br><sub>-,2,5,-,1</sub> | 3.1<br><sub>-,0,2,-,3</sub> |  | 1.4<br><sub>-,0,1,-,1</sub> |  | 0.6<br><sub>-,0,0,-,0</sub> |  | 0.3<br><sub>-,0,0,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 5.1 |

</details>


### DAL @ PHI
Out: Ariel Hukporti (PHI), Sergio de Larrea (DAL), Dereck Lively II (DAL), P.J. Washington (DAL)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.2–112.7 | DAL 45% | 2.22 / 1.82 | PHI -2.5 | 223.5 | PHI -8.5 covers 31%; o225.5 46% |
| Expected (weighted by chance each plays) | 111.7–114.6 | DAL 41% | 2.41 / 1.71 | PHI -3.5 | 225.5 | PHI -8.5 covers 35%; o225.5 51% |
| if Dean Wade plays | 111.0–113.4 | DAL 43% | 2.34 / 1.75 | PHI -2.5 | 224.5 | PHI -8.5 covers 33%; o225.5 47% |
| if Kyrie Irving plays | 111.9–113.4 | DAL 45% | 2.21 / 1.83 | PHI -2.5 | 225.5 | PHI -8.5 covers 31%; o225.5 49% |
| if Jaylen Brown plays | 110.1–114.1 | DAL 38% | 2.60 / 1.62 | PHI -4.5 | 224.5 | PHI -8.5 covers 38%; o225.5 47% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dean Wade (PHI) | Questionable | 55% | 20.8 | 4.4 | 3.7 | 1.1 | 0.6 | 0.7 | 0.3 | 0.5 | 9.2 | full tables below |
| Kyrie Irving (DAL) | Day-To-Day | 70% | 32.6 | 19.8 | 4.3 | 4.4 | 2.4 | 1.0 | 0.4 | 1.8 | 28.5 | full tables below |
| Jabari Walker (PHI) | Questionable | 55% | 13.0 | 4.6 | 3.5 | 0.7 | 0.3 | 0.4 | 0.1 | 0.5 | 8.8 | small |
| Jaylen Brown (PHI) | Questionable | 55% | 29.0 | 18.7 | 5.3 | 3.4 | 1.6 | 1.0 | 0.4 | 2.5 | 27.4 | full tables below |

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg | 99% | 37.0<br><sub>40,41,37,38,41</sub> | 28.6<br><sub>28,38,25,35,35</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 7.1<br><sub>8,7,8,7,7</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 7.7<br><sub>10,8,10,11,13</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>1,2,0,2,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.7 | 1.0 | 3.4 | 43.4 |
| Daniel Gafford | 99% | 30.8<br><sub>33,33,31,29,30</sub> | 13.6<br><sub>5,32,22,16,9</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 8.7<br><sub>8,11,9,11,7</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>0,5,1,1,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.4<br><sub>0,3,2,1,0</sub> | 0.5<br><sub>o 34% · u 66%</sub> | 1.0 | 1.8 | 1.4 | 24.6 |
| Caleb Martin | 98% | 29.8<br><sub>-,-,16,28,36</sub> | 8.3<br><sub>-,-,7,4,11</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>-,-,3,2,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 3.0<br><sub>-,-,2,4,2</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.1<br><sub>-,-,1,0,2</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 1.2 | 0.5 | 1.1 | 15.8 |
| Zaccharie Risacher | 99% | 28.2<br><sub>22,23,15,28,26</sub> | 10.6<br><sub>6,6,3,18,13</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>2,4,1,2,3</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.4<br><sub>0,2,1,0,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.1<br><sub>0,0,1,2,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.0 | 0.8 | 1.1 | 16.8 |
| Naji Marshall | 98% | 27.6<br><sub>19,5,19,19,29</sub> | 13.8<br><sub>4,0,9,3,24</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>5,1,1,3,0</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 3.2<br><sub>2,0,1,2,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>0,0,1,0,3</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 1.2 | 0.1 | 1.6 | 20.5 |
| Morez Johnson Jr. | 99% | 27.4<br><sub>15,14,18,22,30</sub> | 10.2<br><sub>10,4,9,2,12</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>3,2,2,8,9</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 2.5<br><sub>1,1,2,1,1</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.3 | 1.5 | 18.5 |
| Santi Aldama | 99% | 20.7<br><sub>2,32,21,15,15</sub> | 8.8<br><sub>0,5,10,3,10</sub> |  | 4.4<br><sub>0,11,3,1,1</sub> |  | 1.6<br><sub>0,3,1,3,0</sub> |  | 1.0<br><sub>0,1,2,0,1</sub> |  | 0.6 | 0.5 | 0.9 | 14.7 |
| Max Christie | 99% | 19.8<br><sub>16,17,14,12,4</sub> | 7.9<br><sub>7,3,3,6,0</sub> |  | 2.4<br><sub>0,2,1,1,1</sub> |  | 1.1<br><sub>0,0,1,0,0</sub> |  | 1.2<br><sub>1,1,1,2,0</sub> |  | 0.5 | 0.3 | 0.8 | 11.3 |
| Walter Clayton Jr. | 98% | 19.8<br><sub>12,5,4,21,9</sub> | 8.3<br><sub>2,0,8,16,5</sub> |  | 2.5<br><sub>2,0,0,2,0</sub> |  | 2.8<br><sub>1,1,0,1,2</sub> |  | 1.1<br><sub>0,0,2,2,1</sub> |  | 0.6 | 0.2 | 1.4 | 13.7 |
| Marcus Sasser | 52% | 14.0<br><sub>-,-,-,1,-</sub> | 5.3<br><sub>-,-,-,0,-</sub> |  | 1.3<br><sub>-,-,-,0,-</sub> |  | 1.5<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.1 | 0.7 | 8.1 |
| Jett Howard | 27% | 9.1<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.5 |
| Moussa Cisse | 52% | 8.7<br><sub>-,-,2,1,-</sub> | 2.5<br><sub>-,-,0,2,-</sub> |  | 3.3<br><sub>-,-,1,0,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.7 | 0.4 | 6.1 |
| Tobi Lawal | 36% | 7.9<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.8 |

</details>

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 96% | 36.8<br><sub>33,40,33,34,31</sub> | 23.9<br><sub>26,15,19,29,15</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>11,4,4,1,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 5.7<br><sub>7,4,4,2,2</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.4<br><sub>1,0,0,0,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.4 | 0.5 | 2.3 | 33.4 |
| VJ Edgecombe | 99% | 35.9<br><sub>32,36,30,38,34</sub> | 14.6<br><sub>26,15,7,9,5</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>3,6,3,5,3</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 5.0<br><sub>4,6,3,6,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>5,2,1,0,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.5 | 0.5 | 1.6 | 25.4 |
| LeBron James | 99% | 34.7<br><sub>-,36,32,33,29</sub> | 19.0<br><sub>-,28,12,16,14</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 6.7<br><sub>-,4,8,4,1</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 6.7<br><sub>-,4,4,5,6</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.7<br><sub>-,5,1,3,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.6 | 2.9 | 32.4 |
| Joel Embiid | 99% | 34.0<br><sub>-,35,27,35,29</sub> | 22.8<br><sub>-,24,14,14,26</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 9.4<br><sub>-,7,8,11,9</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>-,9,2,5,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 0.9<br><sub>-,2,0,0,0</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 0.9 | 1.2 | 3.2 | 37.4 |
| Kentavious Caldwell-Pope | 99% | 26.5<br><sub>34,24,25,30,25</sub> | 7.5<br><sub>6,4,3,11,6</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>4,0,1,2,2</sub> |  | 1.8<br><sub>0,0,1,2,1</sub> |  | 1.1<br><sub>2,1,1,3,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 1.0 | 0.3 | 0.8 | 12.0 |
| Anfernee Simons | 99% | 23.9<br><sub>23,20,28,24,20</sub> | 10.8<br><sub>13,0,6,9,8</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>0,0,3,2,1</sub> |  | 1.7<br><sub>1,2,1,0,1</sub> |  | 1.9<br><sub>3,0,0,3,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.6 | 0.1 | 0.8 | 14.4 |
| Dominick Barlow | 86% | 18.7<br><sub>-,25,23,14,14</sub> | 6.7<br><sub>-,8,12,6,6</sub> |  | 4.3<br><sub>-,5,5,2,2</sub> |  | 0.9<br><sub>-,0,2,1,0</sub> |  | 0.1<br><sub>-,0,0,0,1</sub> |  | 0.6 | 0.8 | 0.6 | 11.9 |
| Adem Bona | 99% | 13.8<br><sub>27,13,13,8,14</sub> | 3.6<br><sub>14,0,6,2,2</sub> |  | 4.1<br><sub>15,2,3,6,3</sub> |  | 0.6<br><sub>3,0,1,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.6 | 8.3 |
| Justin Edwards | 72% | 11.9<br><sub>30,-,5,9,12</sub> | 4.5<br><sub>14,-,2,0,6</sub> |  | 1.5<br><sub>4,-,1,0,0</sub> |  | 0.7<br><sub>0,-,0,1,1</sub> |  | 0.5<br><sub>3,-,0,0,2</sub> |  | 0.5 | 0.2 | 0.4 | 6.7 |
| Labaron Philon Jr. | 78% | 11.7<br><sub>15,-,9,3,14</sub> | 4.9<br><sub>6,-,10,2,7</sub> |  | 1.3<br><sub>3,-,1,0,0</sub> |  | 1.3<br><sub>3,-,0,0,2</sub> |  | 0.4<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.2 | 0.6 | 7.5 |
| Rayan Rupert | 52% | 7.9<br><sub>4,-,-,-,-</sub> | 2.9<br><sub>0,-,-,-,-</sub> |  | 1.6<br><sub>3,-,-,-,-</sub> |  | 0.6<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 5.2 |
| Caleb Love | 63% | 7.5<br><sub>3,-,-,-,9</sub> | 3.2<br><sub>0,-,-,-,3</sub> |  | 1.0<br><sub>1,-,-,-,0</sub> |  | 0.4<br><sub>0,-,-,-,1</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.6 |
| Tacko Fall | 72% | 6.9<br><sub>14,-,7,5,2</sub> | 2.2<br><sub>8,-,2,2,0</sub> |  | 2.1<br><sub>4,-,3,2,0</sub> |  | 0.2<br><sub>1,-,0,0,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.2 | 0.8 | 0.4 | 4.5 |

</details>

<details><summary>if Jaylen Brown plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 99% | 37.0<br><sub>40,41,37,38,41</sub> | 28.5<br><sub>28,38,25,35,35</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 7.1<br><sub>8,7,8,7,7</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 7.7<br><sub>10,8,10,11,13</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>1,2,0,2,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.7 | 1.1 | 3.3 | 43.2 |
| Daniel Gafford (DAL) | 99% | 30.7<br><sub>33,33,31,29,30</sub> | 13.4<br><sub>5,32,22,16,9</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 8.6<br><sub>8,11,9,11,7</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>0,5,1,1,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.4<br><sub>0,3,2,1,0</sub> | 0.5<br><sub>o 34% · u 66%</sub> | 1.0 | 1.7 | 1.4 | 24.4 |
| Caleb Martin (DAL) | 98% | 29.8<br><sub>-,-,16,28,36</sub> | 8.3<br><sub>-,-,7,4,11</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>-,-,3,2,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 3.0<br><sub>-,-,2,4,2</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.1<br><sub>-,-,1,0,2</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 1.2 | 0.5 | 1.1 | 15.8 |
| Zaccharie Risacher (DAL) | 99% | 28.2<br><sub>22,23,15,28,26</sub> | 10.5<br><sub>6,6,3,18,13</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>2,4,1,2,3</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.4<br><sub>0,2,1,0,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.1<br><sub>0,0,1,2,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.0 | 0.8 | 1.1 | 16.8 |
| Naji Marshall (DAL) | 98% | 27.7<br><sub>19,5,19,19,29</sub> | 13.6<br><sub>4,0,9,3,24</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>5,1,1,3,0</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 3.2<br><sub>2,0,1,2,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>0,0,1,0,3</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 1.2 | 0.1 | 1.6 | 20.4 |
| Morez Johnson Jr. (DAL) | 99% | 27.5<br><sub>15,14,18,22,30</sub> | 10.3<br><sub>10,4,9,2,12</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>3,2,2,8,9</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 2.5<br><sub>1,1,2,1,1</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.4 | 1.5 | 18.6 |
| Santi Aldama (DAL) | 99% | 20.7<br><sub>2,32,21,15,15</sub> | 8.7<br><sub>0,5,10,3,10</sub> |  | 4.3<br><sub>0,11,3,1,1</sub> |  | 1.6<br><sub>0,3,1,3,0</sub> |  | 1.0<br><sub>0,1,2,0,1</sub> |  | 0.6 | 0.5 | 0.9 | 14.7 |
| Walter Clayton Jr. (DAL) | 98% | 20.0<br><sub>12,5,4,21,9</sub> | 8.5<br><sub>2,0,8,16,5</sub> |  | 2.5<br><sub>2,0,0,2,0</sub> |  | 2.8<br><sub>1,1,0,1,2</sub> |  | 1.1<br><sub>0,0,2,2,1</sub> |  | 0.6 | 0.2 | 1.4 | 13.8 |
| Max Christie (DAL) | 99% | 19.7<br><sub>16,17,14,12,4</sub> | 7.9<br><sub>7,3,3,6,0</sub> |  | 2.4<br><sub>0,2,1,1,1</sub> |  | 1.1<br><sub>0,0,1,0,0</sub> |  | 1.2<br><sub>1,1,1,2,0</sub> |  | 0.5 | 0.3 | 0.8 | 11.3 |
| Marcus Sasser (DAL) | 52% | 14.0<br><sub>-,-,-,1,-</sub> | 5.2<br><sub>-,-,-,0,-</sub> |  | 1.3<br><sub>-,-,-,0,-</sub> |  | 1.5<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.1 | 0.7 | 8.1 |
| Jett Howard (DAL) | 27% | 9.2<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.5 |
| Moussa Cisse (DAL) | 52% | 8.8<br><sub>-,-,2,1,-</sub> | 2.5<br><sub>-,-,0,2,-</sub> |  | 3.3<br><sub>-,-,1,0,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.6 | 0.4 | 6.1 |
| Tobi Lawal (DAL) | 36% | 7.9<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.8 |
| Tyrese Maxey (PHI) | 96% | 35.1<br><sub>33,40,33,34,31</sub> | 21.7<br><sub>26,15,19,29,15</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>11,4,4,1,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 5.4<br><sub>7,4,4,2,2</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.3<br><sub>1,0,0,0,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.5 | 2.1 | 30.6 |
| VJ Edgecombe (PHI) | 99% | 33.6<br><sub>32,36,30,38,34</sub> | 12.7<br><sub>26,15,7,9,5</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 5.4<br><sub>3,6,3,5,3</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 4.7<br><sub>4,6,3,6,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>5,2,1,0,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.4 | 0.5 | 1.5 | 22.7 |
| LeBron James (PHI) | 99% | 32.8<br><sub>-,36,32,33,29</sub> | 17.4<br><sub>-,28,12,16,14</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>-,4,8,4,1</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 6.4<br><sub>-,4,4,5,6</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.7<br><sub>-,5,1,3,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.5 | 2.5 | 30.1 |
| Joel Embiid (PHI) | 99% | 32.1<br><sub>-,35,27,35,29</sub> | 20.6<br><sub>-,24,14,14,26</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 8.8<br><sub>-,7,8,11,9</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>-,9,2,5,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 0.8<br><sub>-,2,0,0,0</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 0.9 | 1.2 | 2.9 | 34.1 |
| Jaylen Brown (PHI) | 100% | 29.0<br><sub>-,-,-,-,-</sub> | 18.7<br><sub>-,-,-,-,-</sub> | 15.5 · – | 5.3<br><sub>-,-,-,-,-</sub> | 4.5 | 3.4<br><sub>-,-,-,-,-</sub> | 2.5 | 1.6<br><sub>-,-,-,-,-</sub> | 1.5 | 1.0 | 0.4 | 2.5 | 27.4 |
| Kentavious Caldwell-Pope (PHI) | 99% | 22.8<br><sub>34,24,25,30,25</sub> | 6.3<br><sub>6,4,3,11,6</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>4,0,1,2,2</sub> |  | 1.5<br><sub>0,0,1,2,1</sub> |  | 0.9<br><sub>2,1,1,3,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.8 | 0.3 | 0.7 | 10.2 |
| Anfernee Simons (PHI) | 99% | 20.0<br><sub>23,20,28,24,20</sub> | 8.2<br><sub>13,0,6,9,8</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>0,0,3,2,1</sub> |  | 1.4<br><sub>1,2,1,0,1</sub> |  | 1.5<br><sub>3,0,0,3,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.5 | 0.1 | 0.7 | 11.3 |
| Dominick Barlow (PHI) | 86% | 16.5<br><sub>-,25,23,14,14</sub> | 5.8<br><sub>-,8,12,6,6</sub> |  | 3.7<br><sub>-,5,5,2,2</sub> |  | 0.8<br><sub>-,0,2,1,0</sub> |  | 0.1<br><sub>-,0,0,0,1</sub> |  | 0.6 | 0.7 | 0.6 | 10.3 |
| Adem Bona (PHI) | 99% | 11.9<br><sub>27,13,13,8,14</sub> | 3.1<br><sub>14,0,6,2,2</sub> |  | 3.6<br><sub>15,2,3,6,3</sub> |  | 0.5<br><sub>3,0,1,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.8 | 0.6 | 7.2 |
| Justin Edwards (PHI) | 72% | 9.2<br><sub>30,-,5,9,12</sub> | 3.5<br><sub>14,-,2,0,6</sub> |  | 1.1<br><sub>4,-,1,0,0</sub> |  | 0.6<br><sub>0,-,0,1,1</sub> |  | 0.4<br><sub>3,-,0,0,2</sub> |  | 0.4 | 0.1 | 0.4 | 5.2 |
| Labaron Philon Jr. (PHI) | 78% | 8.2<br><sub>15,-,9,3,14</sub> | 3.5<br><sub>6,-,10,2,7</sub> |  | 1.0<br><sub>3,-,1,0,0</sub> |  | 1.0<br><sub>3,-,0,0,2</sub> |  | 0.2<br><sub>0,-,0,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.5 |
| Rayan Rupert (PHI) | 52% | 6.6<br><sub>4,-,-,-,-</sub> | 2.4<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>3,-,-,-,-</sub> |  | 0.5<br><sub>1,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.4 |
| Caleb Love (PHI) | 63% | 6.2<br><sub>3,-,-,-,9</sub> | 2.6<br><sub>0,-,-,-,3</sub> |  | 0.9<br><sub>1,-,-,-,0</sub> |  | 0.4<br><sub>0,-,-,-,1</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 3.9 |
| Tacko Fall (PHI) | 72% | 5.9<br><sub>14,-,7,5,2</sub> | 2.0<br><sub>8,-,2,2,0</sub> |  | 1.8<br><sub>4,-,3,2,0</sub> |  | 0.2<br><sub>1,-,0,0,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.1 | 0.7 | 0.4 | 4.0 |

</details>

<details><summary>if Dean Wade plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 99% | 37.0<br><sub>40,41,37,38,41</sub> | 28.4<br><sub>28,38,25,35,35</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 7.1<br><sub>8,7,8,7,7</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 7.7<br><sub>10,8,10,11,13</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>1,2,0,2,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.6 | 1.0 | 3.4 | 43.2 |
| Daniel Gafford (DAL) | 99% | 30.8<br><sub>33,33,31,29,30</sub> | 13.5<br><sub>5,32,22,16,9</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 8.6<br><sub>8,11,9,11,7</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>0,5,1,1,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.4<br><sub>0,3,2,1,0</sub> | 0.5<br><sub>o 34% · u 66%</sub> | 1.0 | 1.8 | 1.4 | 24.4 |
| Caleb Martin (DAL) | 98% | 29.7<br><sub>-,-,16,28,36</sub> | 8.3<br><sub>-,-,7,4,11</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>-,-,3,2,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 3.0<br><sub>-,-,2,4,2</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.1<br><sub>-,-,1,0,2</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 1.2 | 0.4 | 1.1 | 15.7 |
| Zaccharie Risacher (DAL) | 99% | 28.3<br><sub>22,23,15,28,26</sub> | 10.7<br><sub>6,6,3,18,13</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>2,4,1,2,3</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.4<br><sub>0,2,1,0,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.1<br><sub>0,0,1,2,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.0 | 0.8 | 1.1 | 16.9 |
| Naji Marshall (DAL) | 98% | 27.6<br><sub>19,5,19,19,29</sub> | 13.8<br><sub>4,0,9,3,24</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>5,1,1,3,0</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 3.2<br><sub>2,0,1,2,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>0,0,1,0,3</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 1.2 | 0.1 | 1.6 | 20.6 |
| Morez Johnson Jr. (DAL) | 99% | 27.4<br><sub>15,14,18,22,30</sub> | 10.3<br><sub>10,4,9,2,12</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>3,2,2,8,9</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 2.5<br><sub>1,1,2,1,1</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.4 | 1.5 | 18.6 |
| Santi Aldama (DAL) | 99% | 20.7<br><sub>2,32,21,15,15</sub> | 8.8<br><sub>0,5,10,3,10</sub> |  | 4.4<br><sub>0,11,3,1,1</sub> |  | 1.6<br><sub>0,3,1,3,0</sub> |  | 1.0<br><sub>0,1,2,0,1</sub> |  | 0.6 | 0.5 | 0.9 | 14.7 |
| Walter Clayton Jr. (DAL) | 98% | 19.9<br><sub>12,5,4,21,9</sub> | 8.4<br><sub>2,0,8,16,5</sub> |  | 2.5<br><sub>2,0,0,2,0</sub> |  | 2.8<br><sub>1,1,0,1,2</sub> |  | 1.1<br><sub>0,0,2,2,1</sub> |  | 0.6 | 0.2 | 1.4 | 13.7 |
| Max Christie (DAL) | 99% | 19.6<br><sub>16,17,14,12,4</sub> | 7.9<br><sub>7,3,3,6,0</sub> |  | 2.4<br><sub>0,2,1,1,1</sub> |  | 1.1<br><sub>0,0,1,0,0</sub> |  | 1.2<br><sub>1,1,1,2,0</sub> |  | 0.5 | 0.3 | 0.8 | 11.3 |
| Marcus Sasser (DAL) | 52% | 14.0<br><sub>-,-,-,1,-</sub> | 5.3<br><sub>-,-,-,0,-</sub> |  | 1.3<br><sub>-,-,-,0,-</sub> |  | 1.5<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.1 | 0.7 | 8.1 |
| Jett Howard (DAL) | 27% | 9.0<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.4 |
| Moussa Cisse (DAL) | 52% | 8.8<br><sub>-,-,2,1,-</sub> | 2.6<br><sub>-,-,0,2,-</sub> |  | 3.4<br><sub>-,-,1,0,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.7 | 0.4 | 6.2 |
| Tobi Lawal (DAL) | 36% | 7.9<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.8 |
| Tyrese Maxey (PHI) | 96% | 34.5<br><sub>33,40,33,34,31</sub> | 23.4<br><sub>26,15,19,29,15</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>11,4,4,1,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 5.5<br><sub>7,4,4,2,2</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.2<br><sub>1,0,0,0,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.5 | 2.2 | 32.4 |
| VJ Edgecombe (PHI) | 99% | 33.2<br><sub>32,36,30,38,34</sub> | 14.4<br><sub>26,15,7,9,5</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>3,6,3,5,3</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 4.8<br><sub>4,6,3,6,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.7<br><sub>5,2,1,0,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.4 | 0.5 | 1.6 | 24.5 |
| LeBron James (PHI) | 99% | 32.2<br><sub>-,36,32,33,29</sub> | 18.2<br><sub>-,28,12,16,14</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>-,4,8,4,1</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 6.4<br><sub>-,4,4,5,6</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>-,5,1,3,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.5 | 2.7 | 30.8 |
| Joel Embiid (PHI) | 99% | 31.7<br><sub>-,35,27,35,29</sub> | 22.0<br><sub>-,24,14,14,26</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 8.8<br><sub>-,7,8,11,9</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>-,9,2,5,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 0.9<br><sub>-,2,0,0,0</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 0.8 | 1.1 | 3.0 | 35.6 |
| Kentavious Caldwell-Pope (PHI) | 99% | 23.9<br><sub>34,24,25,30,25</sub> | 7.1<br><sub>6,4,3,11,6</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>4,0,1,2,2</sub> |  | 1.7<br><sub>0,0,1,2,1</sub> |  | 1.0<br><sub>2,1,1,3,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.9 | 0.3 | 0.7 | 11.3 |
| Anfernee Simons (PHI) | 99% | 21.9<br><sub>23,20,28,24,20</sub> | 10.1<br><sub>13,0,6,9,8</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>0,0,3,2,1</sub> |  | 1.7<br><sub>1,2,1,0,1</sub> |  | 1.8<br><sub>3,0,0,3,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.5 | 0.1 | 0.8 | 13.5 |
| Dean Wade (PHI) | 100% | 20.8<br><sub>-,-,-,-,-</sub> | 4.4<br><sub>-,-,-,-,-</sub> |  | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.3 | 0.5 | 9.2 |
| Dominick Barlow (PHI) | 86% | 16.7<br><sub>-,25,23,14,14</sub> | 6.3<br><sub>-,8,12,6,6</sub> |  | 3.8<br><sub>-,5,5,2,2</sub> |  | 0.9<br><sub>-,0,2,1,0</sub> |  | 0.1<br><sub>-,0,0,0,1</sub> |  | 0.6 | 0.7 | 0.6 | 11.0 |
| Adem Bona (PHI) | 99% | 13.0<br><sub>27,13,13,8,14</sub> | 3.6<br><sub>14,0,6,2,2</sub> |  | 3.9<br><sub>15,2,3,6,3</sub> |  | 0.6<br><sub>3,0,1,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.8 | 0.6 | 8.1 |
| Labaron Philon Jr. (PHI) | 78% | 9.6<br><sub>15,-,9,3,14</sub> | 4.3<br><sub>6,-,10,2,7</sub> |  | 1.1<br><sub>3,-,1,0,0</sub> |  | 1.2<br><sub>3,-,0,0,2</sub> |  | 0.3<br><sub>0,-,0,0,0</sub> |  | 0.3 | 0.1 | 0.6 | 6.7 |
| Justin Edwards (PHI) | 72% | 8.9<br><sub>30,-,5,9,12</sub> | 3.6<br><sub>14,-,2,0,6</sub> |  | 1.1<br><sub>4,-,1,0,0</sub> |  | 0.5<br><sub>0,-,0,1,1</sub> |  | 0.4<br><sub>3,-,0,0,2</sub> |  | 0.4 | 0.1 | 0.4 | 5.3 |
| Rayan Rupert (PHI) | 52% | 7.1<br><sub>4,-,-,-,-</sub> | 2.9<br><sub>0,-,-,-,-</sub> |  | 1.5<br><sub>3,-,-,-,-</sub> |  | 0.6<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 5.0 |
| Caleb Love (PHI) | 63% | 6.5<br><sub>3,-,-,-,9</sub> | 2.8<br><sub>0,-,-,-,3</sub> |  | 0.9<br><sub>1,-,-,-,0</sub> |  | 0.4<br><sub>0,-,-,-,1</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.1 |
| Tacko Fall (PHI) | 72% | 6.0<br><sub>14,-,7,5,2</sub> | 2.1<br><sub>8,-,2,2,0</sub> |  | 1.9<br><sub>4,-,3,2,0</sub> |  | 0.2<br><sub>1,-,0,0,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.1 | 0.7 | 0.4 | 4.2 |

</details>

<details><summary>if Kyrie Irving plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 99% | 36.8<br><sub>40,41,37,38,41</sub> | 26.7<br><sub>28,38,25,35,35</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 7.0<br><sub>8,7,8,7,7</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 7.2<br><sub>10,8,10,11,13</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>1,2,0,2,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.6 | 1.1 | 3.0 | 41.0 |
| Kyrie Irving (DAL) | 100% | 32.6<br><sub>37,30,35,-,20</sub> | 19.8<br><sub>15,16,18,-,5</sub> |  | 4.3<br><sub>5,4,4,-,2</sub> |  | 4.4<br><sub>6,8,6,-,4</sub> |  | 2.4<br><sub>0,2,0,-,1</sub> |  | 1.0 | 0.4 | 1.8 | 28.5 |
| Daniel Gafford (DAL) | 99% | 28.8<br><sub>33,33,31,29,30</sub> | 11.8<br><sub>5,32,22,16,9</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 8.1<br><sub>8,11,9,11,7</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>0,5,1,1,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.3<br><sub>0,3,2,1,0</sub> | 0.5<br><sub>o 34% · u 66%</sub> | 0.9 | 1.7 | 1.3 | 21.9 |
| Caleb Martin (DAL) | 98% | 27.8<br><sub>-,-,16,28,36</sub> | 7.7<br><sub>-,-,7,4,11</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>-,-,3,2,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.7<br><sub>-,-,2,4,2</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.0<br><sub>-,-,1,0,2</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 1.1 | 0.4 | 1.0 | 14.6 |
| Zaccharie Risacher (DAL) | 99% | 25.8<br><sub>22,23,15,28,26</sub> | 9.3<br><sub>6,6,3,18,13</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>2,4,1,2,3</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>0,2,1,0,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.0<br><sub>0,0,1,2,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.9 | 0.7 | 0.9 | 14.9 |
| Naji Marshall (DAL) | 98% | 24.3<br><sub>19,5,19,19,29</sub> | 11.4<br><sub>4,0,9,3,24</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>5,1,1,3,0</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 2.6<br><sub>2,0,1,2,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.0<br><sub>0,0,1,0,3</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 1.0 | 0.1 | 1.3 | 17.1 |
| Morez Johnson Jr. (DAL) | 99% | 23.1<br><sub>15,14,18,22,30</sub> | 8.1<br><sub>10,4,9,2,12</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>3,2,2,8,9</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>1,1,2,1,1</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.3 | 1.2 | 14.9 |
| Santi Aldama (DAL) | 99% | 16.9<br><sub>2,32,21,15,15</sub> | 6.9<br><sub>0,5,10,3,10</sub> |  | 3.6<br><sub>0,11,3,1,1</sub> |  | 1.2<br><sub>0,3,1,3,0</sub> |  | 0.7<br><sub>0,1,2,0,1</sub> |  | 0.4 | 0.4 | 0.7 | 11.8 |
| Walter Clayton Jr. (DAL) | 98% | 15.2<br><sub>12,5,4,21,9</sub> | 6.2<br><sub>2,0,8,16,5</sub> |  | 1.9<br><sub>2,0,0,2,0</sub> |  | 2.1<br><sub>1,1,0,1,2</sub> |  | 0.8<br><sub>0,0,2,2,1</sub> |  | 0.4 | 0.1 | 1.1 | 10.2 |
| Max Christie (DAL) | 99% | 14.6<br><sub>16,17,14,12,4</sub> | 5.5<br><sub>7,3,3,6,0</sub> |  | 1.8<br><sub>0,2,1,1,1</sub> |  | 0.8<br><sub>0,0,1,0,0</sub> |  | 0.8<br><sub>1,1,1,2,0</sub> |  | 0.3 | 0.3 | 0.6 | 8.1 |
| Marcus Sasser (DAL) | 52% | 8.9<br><sub>-,-,-,1,-</sub> | 3.3<br><sub>-,-,-,0,-</sub> |  | 0.8<br><sub>-,-,-,0,-</sub> |  | 1.0<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.1 |
| Tobi Lawal (DAL) | 36% | 6.6<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.0 |
| Moussa Cisse (DAL) | 52% | 6.5<br><sub>-,-,2,1,-</sub> | 1.9<br><sub>-,-,0,2,-</sub> |  | 2.5<br><sub>-,-,1,0,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.5 | 0.3 | 4.6 |
| Jett Howard (DAL) | 27% | 6.4<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 4.0 |
| Tyrese Maxey (PHI) | 96% | 36.7<br><sub>33,40,33,34,31</sub> | 24.0<br><sub>26,15,19,29,15</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>11,4,4,1,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 5.6<br><sub>7,4,4,2,2</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.3<br><sub>1,0,0,0,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.4 | 0.5 | 2.3 | 33.4 |
| VJ Edgecombe (PHI) | 99% | 36.0<br><sub>32,36,30,38,34</sub> | 14.7<br><sub>26,15,7,9,5</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>3,6,3,5,3</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 5.0<br><sub>4,6,3,6,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>5,2,1,0,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.5 | 0.5 | 1.6 | 25.5 |
| LeBron James (PHI) | 99% | 34.7<br><sub>-,36,32,33,29</sub> | 19.1<br><sub>-,28,12,16,14</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 6.7<br><sub>-,4,8,4,1</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 6.7<br><sub>-,4,4,5,6</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>-,5,1,3,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.6 | 2.9 | 32.5 |
| Joel Embiid (PHI) | 99% | 33.9<br><sub>-,35,27,35,29</sub> | 22.8<br><sub>-,24,14,14,26</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 9.5<br><sub>-,7,8,11,9</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>-,9,2,5,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 0.9<br><sub>-,2,0,0,0</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 0.9 | 1.2 | 3.1 | 37.4 |
| Kentavious Caldwell-Pope (PHI) | 99% | 26.5<br><sub>34,24,25,30,25</sub> | 7.4<br><sub>6,4,3,11,6</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>4,0,1,2,2</sub> |  | 1.8<br><sub>0,0,1,2,1</sub> |  | 1.1<br><sub>2,1,1,3,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 1.0 | 0.3 | 0.8 | 12.0 |
| Anfernee Simons (PHI) | 99% | 23.9<br><sub>23,20,28,24,20</sub> | 10.7<br><sub>13,0,6,9,8</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>0,0,3,2,1</sub> |  | 1.7<br><sub>1,2,1,0,1</sub> |  | 1.9<br><sub>3,0,0,3,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.6 | 0.1 | 0.8 | 14.4 |
| Dominick Barlow (PHI) | 86% | 18.8<br><sub>-,25,23,14,14</sub> | 6.7<br><sub>-,8,12,6,6</sub> |  | 4.3<br><sub>-,5,5,2,2</sub> |  | 0.9<br><sub>-,0,2,1,0</sub> |  | 0.1<br><sub>-,0,0,0,1</sub> |  | 0.7 | 0.8 | 0.6 | 11.9 |
| Adem Bona (PHI) | 99% | 13.9<br><sub>27,13,13,8,14</sub> | 3.6<br><sub>14,0,6,2,2</sub> |  | 4.1<br><sub>15,2,3,6,3</sub> |  | 0.6<br><sub>3,0,1,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.6 | 8.4 |
| Justin Edwards (PHI) | 72% | 12.0<br><sub>30,-,5,9,12</sub> | 4.5<br><sub>14,-,2,0,6</sub> |  | 1.5<br><sub>4,-,1,0,0</sub> |  | 0.7<br><sub>0,-,0,1,1</sub> |  | 0.6<br><sub>3,-,0,0,2</sub> |  | 0.5 | 0.1 | 0.5 | 6.7 |
| Labaron Philon Jr. (PHI) | 78% | 11.7<br><sub>15,-,9,3,14</sub> | 4.9<br><sub>6,-,10,2,7</sub> |  | 1.3<br><sub>3,-,1,0,0</sub> |  | 1.3<br><sub>3,-,0,0,2</sub> |  | 0.4<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.2 | 0.6 | 7.5 |
| Rayan Rupert (PHI) | 52% | 8.0<br><sub>4,-,-,-,-</sub> | 2.9<br><sub>0,-,-,-,-</sub> |  | 1.7<br><sub>3,-,-,-,-</sub> |  | 0.6<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 5.2 |
| Caleb Love (PHI) | 63% | 7.5<br><sub>3,-,-,-,9</sub> | 3.2<br><sub>0,-,-,-,3</sub> |  | 1.0<br><sub>1,-,-,-,0</sub> |  | 0.4<br><sub>0,-,-,-,1</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.6 |
| Tacko Fall (PHI) | 72% | 6.9<br><sub>14,-,7,5,2</sub> | 2.3<br><sub>8,-,2,2,0</sub> |  | 2.1<br><sub>4,-,3,2,0</sub> |  | 0.2<br><sub>1,-,0,0,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.2 | 0.8 | 0.4 | 4.6 |

</details>


### ATL @ DEN
Out: Bryce Hopkins (DEN), Spencer Jones (DEN), Cam Whitmore (DEN), Mouhamed Gueye (ATL), Jalen Johnson (ATL), CJ McCollum (ATL), Asa Newell (ATL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trevon Brazile 3PM under 0.5 | ATL @ DEN | draftkings | 2.54 | 2.50 | 1.98 | 50.4% | 36.8% | 40.0% | +1.6% | +28.0% | 0.3% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 115.5–118.7 | ATL 42% | 2.40 / 1.71 | DEN -3.5 | 234.5 | DEN -4.5 covers 47%; o233.5 51% |
| Expected (weighted by chance each plays) | 115.3–118.7 | ATL 41% | 2.44 / 1.69 | DEN -3.5 | 234.5 | DEN -4.5 covers 48%; o233.5 52% |
| if Rui Hachimura plays | 115.5–118.7 | ATL 42% | 2.40 / 1.71 | DEN -3.5 | 234.5 | DEN -4.5 covers 47%; o233.5 51% |
| if Derrick Jones Jr. plays | 115.5–118.7 | ATL 42% | 2.40 / 1.71 | DEN -3.5 | 234.5 | DEN -4.5 covers 47%; o233.5 51% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Rafael Castro (ATL) | Doubtful | 20% | 8.6 | 3.6 | 1.5 | 0.8 | 0.2 | 0.3 | 0.2 | 0.4 | 5.9 | small |
| Rui Hachimura (DEN) | Day-To-Day | 70% | 26.3 | 11.1 | 4.4 | 1.2 | 1.6 | 0.7 | 0.4 | 1.0 | 16.7 | full tables below |
| Kris Dunn (DEN) | Day-To-Day | 70% | 17.6 | 4.5 | 2.5 | 2.3 | 0.4 | 1.1 | 0.3 | 1.0 | 9.2 | small |
| Derrick Jones Jr. (DEN) | Day-To-Day | 70% | 25.5 | 9.2 | 3.7 | 1.1 | 1.1 | 1.0 | 0.8 | 0.9 | 14.0 | full tables below |

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels | 99% | 34.2<br><sub>36,38,36,27,30</sub> | 11.4<br><sub>16,17,11,2,7</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 8.1<br><sub>7,10,10,4,15</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 6.4<br><sub>6,3,4,3,11</sub> | 7.5<br><sub>o 42% · u 58%</sub> | 0.5<br><sub>0,1,0,0,0</sub> | 0.5<br><sub>o 42% · u 58%</sub> | 2.3 | 0.5 | 1.6 | 25.9 |
| Nickeil Alexander-Walker | 99% | 34.0<br><sub>32,31,36,34,31</sub> | 22.4<br><sub>9,21,20,24,15</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>2,3,6,3,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.4<br><sub>3,2,4,2,3</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 3.0<br><sub>0,3,1,3,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.5 | 2.0 | 29.3 |
| Onyeka Okongwu | 99% | 33.1<br><sub>31,28,37,25,28</sub> | 17.6<br><sub>11,10,19,22,18</sub> | 14.5 · –<br><sub>o 54% · u 46%</sub> | 8.0<br><sub>3,4,14,5,5</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 3.2<br><sub>1,2,8,3,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.2<br><sub>1,0,5,2,4</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.9 | 1.5 | 28.8 |
| Kingston Flemings | 91% | 30.6<br><sub>25,31,25,39,34</sub> | 10.6<br><sub>11,4,5,16,18</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 3.5<br><sub>5,6,0,4,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 6.6<br><sub>4,9,3,17,6</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 0.5<br><sub>0,0,1,0,0</sub> | 0.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.3 | 2.1 | 20.7 |
| Aaron Wiggins | 99% | 30.2<br><sub>26,31,34,35,28</sub> | 16.6<br><sub>16,18,16,12,18</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>4,7,0,7,1</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>1,3,2,1,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.6<br><sub>3,2,4,2,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.4 | 1.5 | 22.8 |
| Luguentz Dort | 99% | 26.3<br><sub>24,4,-,-,29</sub> | 10.2<br><sub>7,3,-,-,5</sub> | 11.5 · –<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>0,0,-,-,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>1,0,-,-,1</sub> |  | 1.5<br><sub>1,1,-,-,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.3 | 0.9 | 14.7 |
| Corey Kispert | 93% | 21.9<br><sub>15,19,24,20,19</sub> | 12.2<br><sub>16,7,11,10,7</sub> |  | 3.6<br><sub>2,6,8,8,2</sub> |  | 1.6<br><sub>0,1,0,1,1</sub> |  | 1.8<br><sub>4,1,1,2,1</sub> |  | 0.4 | 0.2 | 0.9 | 17.4 |
| Zuby Ejiofor | 96% | 21.0<br><sub>17,20,11,27,19</sub> | 7.8<br><sub>7,2,1,13,7</sub> |  | 4.7<br><sub>5,4,1,8,4</sub> |  | 1.6<br><sub>4,3,0,0,0</sub> |  | 0.7<br><sub>0,0,0,2,0</sub> |  | 0.6 | 0.3 | 0.8 | 14.1 |
| Jock Landale | 58% | 15.3<br><sub>-,4,-,23,11</sub> | 7.5<br><sub>-,2,-,19,7</sub> |  | 4.0<br><sub>-,0,-,8,3</sub> |  | 1.4<br><sub>-,0,-,2,0</sub> |  | 0.7<br><sub>-,0,-,5,1</sub> |  | 0.4 | 0.4 | 0.7 | 12.8 |
| Jalen Wilson | 43% | 10.2<br><sub>-,-,-,-,3</sub> | 4.3<br><sub>-,-,-,-,0</sub> |  | 1.8<br><sub>-,-,-,-,0</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.0 | 0.5 | 6.8 |
| RayJ Dennis | 48% | 8.9<br><sub>-,-,-,-,4</sub> | 3.7<br><sub>-,-,-,-,4</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 1.7<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.6 | 6.8 |
| Dorian Finney-Smith | 47% | 8.4<br><sub>-,-,-,-,4</sub> | 2.3<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,0</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |

</details>

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic | 99% | 37.4<br><sub>39,35,32,30,34</sub> | 25.8<br><sub>18,30,18,19,30</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 11.9<br><sub>13,13,4,5,5</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 10.0<br><sub>11,10,7,10,6</sub> | 8.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>1,2,2,0,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.6 | 0.8 | 4.0 | 47.7 |
| Jamal Murray | 99% | 37.2<br><sub>36,31,37,32,33</sub> | 25.2<br><sub>39,15,17,31,20</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>3,3,2,5,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.6<br><sub>3,6,7,4,2</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>7,1,1,5,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.7 | 2.5 | 35.1 |
| Christian Braun | 99% | 34.6<br><sub>34,34,30,29,32</sub> | 13.4<br><sub>7,7,10,19,9</sub> | 13.5 · –<br><sub>o 44% · u 56%</sub> | 4.7<br><sub>5,2,4,2,7</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>2,2,4,2,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>0,1,1,3,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.3 | 0.5 | 1.2 | 20.6 |
| Cameron Johnson | 99% | 31.6<br><sub>31,18,21,23,26</sub> | 14.3<br><sub>11,3,13,13,9</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>3,3,1,5,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>3,2,0,8,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>3,1,3,2,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2 | 0.4 | 1.2 | 20.8 |
| DeMar DeRozan | 98% | 23.5<br><sub>10,30,23,21,22</sub> | 11.9<br><sub>6,19,15,9,17</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>0,5,2,1,4</sub> |  | 2.5<br><sub>0,2,3,4,1</sub> |  | 0.3<br><sub>0,0,0,0,1</sub> |  | 0.8 | 0.3 | 1.2 | 16.7 |
| Trevon Brazile | 99% | 22.6<br><sub>16,17,20,22,21</sub> | 6.7<br><sub>5,5,15,9,2</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 5.1<br><sub>2,2,1,4,5</sub> | 6.5<br><sub>o 40% · u 60%</sub> | 0.7<br><sub>0,0,0,2,0</sub> |  | 0.7<br><sub>1,1,1,2,0</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.8 | 0.8 | 12.4 |
| Julian Strawther | 91% | 18.3<br><sub>17,14,23,16,16</sub> | 9.2<br><sub>4,7,17,17,10</sub> |  | 2.6<br><sub>4,6,5,5,1</sub> |  | 1.4<br><sub>1,2,2,1,4</sub> |  | 1.2<br><sub>0,2,3,2,0</sub> |  | 0.6 | 0.1 | 0.9 | 13.1 |
| Marvin Bagley III | 99% | 17.3<br><sub>8,13,12,15,14</sub> | 7.9<br><sub>2,9,5,8,10</sub> |  | 4.8<br><sub>2,4,3,2,1</sub> |  | 0.9<br><sub>1,0,0,0,2</sub> |  | 0.5<br><sub>0,1,1,0,2</sub> |  | 0.5 | 0.6 | 0.8 | 13.7 |
| Ryan Nembhard | 88% | 15.2<br><sub>15,17,11,16,15</sub> | 5.0<br><sub>4,11,0,5,5</sub> |  | 1.5<br><sub>1,1,2,0,2</sub> |  | 2.5<br><sub>2,3,2,3,3</sub> |  | 0.4<br><sub>0,1,0,1,1</sub> |  | 0.6 | 0.2 | 1.2 | 9.1 |
| Tyus Jones | 52% | 10.0<br><sub>-,-,4,3,-</sub> | 2.3<br><sub>-,-,0,0,-</sub> |  | 0.9<br><sub>-,-,0,0,-</sub> |  | 1.6<br><sub>-,-,0,0,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.9 |
| Alpha Diallo | 52% | 9.7<br><sub>9,-,4,3,-</sub> | 3.2<br><sub>2,-,2,0,-</sub> |  | 1.5<br><sub>2,-,1,1,-</sub> |  | 0.6<br><sub>1,-,0,0,-</sub> |  | 0.2<br><sub>0,-,0,0,-</sub> |  | 0.3 | 0.2 | 0.5 | 5.3 |

</details>

<details><summary>if Derrick Jones Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels (ATL) | 99% | 34.1<br><sub>36,38,36,27,30</sub> | 11.4<br><sub>16,17,11,2,7</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 8.0<br><sub>7,10,10,4,15</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 6.4<br><sub>6,3,4,3,11</sub> | 7.5<br><sub>o 42% · u 58%</sub> | 0.5<br><sub>0,1,0,0,0</sub> | 0.5<br><sub>o 42% · u 58%</sub> | 2.2 | 0.5 | 1.6 | 25.8 |
| Nickeil Alexander-Walker (ATL) | 99% | 34.0<br><sub>32,31,36,34,31</sub> | 22.3<br><sub>9,21,20,24,15</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>2,3,6,3,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.5<br><sub>3,2,4,2,3</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 3.0<br><sub>0,3,1,3,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.5 | 2.0 | 29.2 |
| Onyeka Okongwu (ATL) | 99% | 33.1<br><sub>31,28,37,25,28</sub> | 17.6<br><sub>11,10,19,22,18</sub> | 14.5 · –<br><sub>o 54% · u 46%</sub> | 8.1<br><sub>3,4,14,5,5</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 3.2<br><sub>1,2,8,3,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.2<br><sub>1,0,5,2,4</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.9 | 1.5 | 28.9 |
| Kingston Flemings (ATL) | 91% | 30.6<br><sub>25,31,25,39,34</sub> | 10.6<br><sub>11,4,5,16,18</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 3.5<br><sub>5,6,0,4,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 6.6<br><sub>4,9,3,17,6</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 0.5<br><sub>0,0,1,0,0</sub> | 0.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.3 | 2.2 | 20.8 |
| Aaron Wiggins (ATL) | 99% | 30.2<br><sub>26,31,34,35,28</sub> | 16.5<br><sub>16,18,16,12,18</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>4,7,0,7,1</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>1,3,2,1,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.6<br><sub>3,2,4,2,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.4 | 1.5 | 22.8 |
| Luguentz Dort (ATL) | 99% | 26.3<br><sub>24,4,-,-,29</sub> | 10.1<br><sub>7,3,-,-,5</sub> | 11.5 · –<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>0,0,-,-,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>1,0,-,-,1</sub> |  | 1.5<br><sub>1,1,-,-,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.3 | 0.9 | 14.7 |
| Corey Kispert (ATL) | 93% | 21.8<br><sub>15,19,24,20,19</sub> | 12.2<br><sub>16,7,11,10,7</sub> |  | 3.5<br><sub>2,6,8,8,2</sub> |  | 1.6<br><sub>0,1,0,1,1</sub> |  | 1.8<br><sub>4,1,1,2,1</sub> |  | 0.4 | 0.2 | 0.9 | 17.4 |
| Zuby Ejiofor (ATL) | 96% | 21.1<br><sub>17,20,11,27,19</sub> | 7.8<br><sub>7,2,1,13,7</sub> |  | 4.7<br><sub>5,4,1,8,4</sub> |  | 1.6<br><sub>4,3,0,0,0</sub> |  | 0.7<br><sub>0,0,0,2,0</sub> |  | 0.6 | 0.3 | 0.8 | 14.1 |
| Jock Landale (ATL) | 58% | 15.4<br><sub>-,4,-,23,11</sub> | 7.5<br><sub>-,2,-,19,7</sub> |  | 4.0<br><sub>-,0,-,8,3</sub> |  | 1.4<br><sub>-,0,-,2,0</sub> |  | 0.7<br><sub>-,0,-,5,1</sub> |  | 0.4 | 0.4 | 0.7 | 12.9 |
| Jalen Wilson (ATL) | 43% | 10.1<br><sub>-,-,-,-,3</sub> | 4.2<br><sub>-,-,-,-,0</sub> |  | 1.8<br><sub>-,-,-,-,0</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.0 | 0.5 | 6.8 |
| RayJ Dennis (ATL) | 48% | 8.9<br><sub>-,-,-,-,4</sub> | 3.8<br><sub>-,-,-,-,4</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 1.6<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.6 | 6.8 |
| Dorian Finney-Smith (ATL) | 47% | 8.4<br><sub>-,-,-,-,4</sub> | 2.3<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,0</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Nikola Jokic (DEN) | 99% | 37.4<br><sub>39,35,32,30,34</sub> | 24.7<br><sub>18,30,18,19,30</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 11.9<br><sub>13,13,4,5,5</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 10.0<br><sub>11,10,7,10,6</sub> | 8.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>1,2,2,0,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.6 | 0.8 | 4.0 | 46.6 |
| Jamal Murray (DEN) | 99% | 37.3<br><sub>36,31,37,32,33</sub> | 24.1<br><sub>39,15,17,31,20</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>3,3,2,5,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.6<br><sub>3,6,7,4,2</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>7,1,1,5,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.7 | 2.5 | 34.0 |
| Christian Braun (DEN) | 99% | 34.6<br><sub>34,34,30,29,32</sub> | 12.9<br><sub>7,7,10,19,9</sub> | 13.5 · –<br><sub>o 44% · u 56%</sub> | 4.7<br><sub>5,2,4,2,7</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>2,2,4,2,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>0,1,1,3,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.3 | 0.5 | 1.2 | 20.1 |
| Cameron Johnson (DEN) | 99% | 31.6<br><sub>31,18,21,23,26</sub> | 13.7<br><sub>11,3,13,13,9</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>3,3,1,5,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>3,2,0,8,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>3,1,3,2,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2 | 0.4 | 1.2 | 20.1 |
| Derrick Jones Jr. (DEN) | 100% | 25.5<br><sub>33,30,25,32,20</sub> | 9.2<br><sub>27,9,6,16,8</sub> |  | 3.7<br><sub>7,5,6,3,3</sub> |  | 1.1<br><sub>0,1,3,0,0</sub> |  | 1.1<br><sub>4,0,0,4,0</sub> |  | 1.0 | 0.8 | 0.9 | 14.0 |
| DeMar DeRozan (DEN) | 98% | 23.4<br><sub>10,30,23,21,22</sub> | 11.5<br><sub>6,19,15,9,17</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>0,5,2,1,4</sub> |  | 2.5<br><sub>0,2,3,4,1</sub> |  | 0.3<br><sub>0,0,0,0,1</sub> |  | 0.8 | 0.3 | 1.2 | 16.2 |
| Trevon Brazile (DEN) | 99% | 22.5<br><sub>16,17,20,22,21</sub> | 6.4<br><sub>5,5,15,9,2</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 5.0<br><sub>2,2,1,4,5</sub> | 6.5<br><sub>o 40% · u 60%</sub> | 0.7<br><sub>0,0,0,2,0</sub> |  | 0.7<br><sub>1,1,1,2,0</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.8 | 0.8 | 12.2 |
| Julian Strawther (DEN) | 91% | 18.3<br><sub>17,14,23,16,16</sub> | 8.8<br><sub>4,7,17,17,10</sub> |  | 2.6<br><sub>4,6,5,5,1</sub> |  | 1.4<br><sub>1,2,2,1,4</sub> |  | 1.2<br><sub>0,2,3,2,0</sub> |  | 0.6 | 0.1 | 0.9 | 12.8 |
| Marvin Bagley III (DEN) | 99% | 17.2<br><sub>8,13,12,15,14</sub> | 7.6<br><sub>2,9,5,8,10</sub> |  | 4.9<br><sub>2,4,3,2,1</sub> |  | 0.9<br><sub>1,0,0,0,2</sub> |  | 0.5<br><sub>0,1,1,0,2</sub> |  | 0.5 | 0.6 | 0.8 | 13.4 |
| Ryan Nembhard (DEN) | 88% | 15.2<br><sub>15,17,11,16,15</sub> | 4.9<br><sub>4,11,0,5,5</sub> |  | 1.5<br><sub>1,1,2,0,2</sub> |  | 2.6<br><sub>2,3,2,3,3</sub> |  | 0.4<br><sub>0,1,0,1,1</sub> |  | 0.6 | 0.2 | 1.2 | 8.9 |
| Tyus Jones (DEN) | 52% | 10.0<br><sub>-,-,4,3,-</sub> | 2.2<br><sub>-,-,0,0,-</sub> |  | 0.9<br><sub>-,-,0,0,-</sub> |  | 1.6<br><sub>-,-,0,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.8 |
| Alpha Diallo (DEN) | 52% | 9.7<br><sub>9,-,4,3,-</sub> | 3.1<br><sub>2,-,2,0,-</sub> |  | 1.5<br><sub>2,-,1,1,-</sub> |  | 0.5<br><sub>1,-,0,0,-</sub> |  | 0.2<br><sub>0,-,0,0,-</sub> |  | 0.3 | 0.2 | 0.5 | 5.1 |

</details>

<details><summary>if Rui Hachimura plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels (ATL) | 99% | 34.1<br><sub>36,38,36,27,30</sub> | 11.3<br><sub>16,17,11,2,7</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 8.1<br><sub>7,10,10,4,15</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 6.4<br><sub>6,3,4,3,11</sub> | 7.5<br><sub>o 42% · u 58%</sub> | 0.5<br><sub>0,1,0,0,0</sub> | 0.5<br><sub>o 42% · u 58%</sub> | 2.2 | 0.5 | 1.6 | 25.8 |
| Nickeil Alexander-Walker (ATL) | 99% | 34.0<br><sub>32,31,36,34,31</sub> | 22.3<br><sub>9,21,20,24,15</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>2,3,6,3,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.5<br><sub>3,2,4,2,3</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 3.0<br><sub>0,3,1,3,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.5 | 2.0 | 29.2 |
| Onyeka Okongwu (ATL) | 99% | 33.1<br><sub>31,28,37,25,28</sub> | 17.6<br><sub>11,10,19,22,18</sub> | 14.5 · –<br><sub>o 54% · u 46%</sub> | 8.0<br><sub>3,4,14,5,5</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 3.2<br><sub>1,2,8,3,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.1<br><sub>1,0,5,2,4</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.9 | 1.5 | 28.9 |
| Kingston Flemings (ATL) | 91% | 30.6<br><sub>25,31,25,39,34</sub> | 10.6<br><sub>11,4,5,16,18</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>5,6,0,4,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 6.6<br><sub>4,9,3,17,6</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 0.5<br><sub>0,0,1,0,0</sub> | 0.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.3 | 2.2 | 20.8 |
| Aaron Wiggins (ATL) | 99% | 30.2<br><sub>26,31,34,35,28</sub> | 16.5<br><sub>16,18,16,12,18</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>4,7,0,7,1</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>1,3,2,1,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.6<br><sub>3,2,4,2,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.4 | 1.5 | 22.8 |
| Luguentz Dort (ATL) | 99% | 26.3<br><sub>24,4,-,-,29</sub> | 10.1<br><sub>7,3,-,-,5</sub> | 11.5 · –<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>0,0,-,-,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>1,0,-,-,1</sub> |  | 1.5<br><sub>1,1,-,-,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.3 | 0.9 | 14.6 |
| Corey Kispert (ATL) | 93% | 21.9<br><sub>15,19,24,20,19</sub> | 12.2<br><sub>16,7,11,10,7</sub> |  | 3.6<br><sub>2,6,8,8,2</sub> |  | 1.7<br><sub>0,1,0,1,1</sub> |  | 1.8<br><sub>4,1,1,2,1</sub> |  | 0.4 | 0.2 | 0.9 | 17.5 |
| Zuby Ejiofor (ATL) | 96% | 21.1<br><sub>17,20,11,27,19</sub> | 7.8<br><sub>7,2,1,13,7</sub> |  | 4.7<br><sub>5,4,1,8,4</sub> |  | 1.6<br><sub>4,3,0,0,0</sub> |  | 0.7<br><sub>0,0,0,2,0</sub> |  | 0.6 | 0.3 | 0.8 | 14.2 |
| Jock Landale (ATL) | 58% | 15.4<br><sub>-,4,-,23,11</sub> | 7.5<br><sub>-,2,-,19,7</sub> |  | 4.0<br><sub>-,0,-,8,3</sub> |  | 1.4<br><sub>-,0,-,2,0</sub> |  | 0.7<br><sub>-,0,-,5,1</sub> |  | 0.4 | 0.4 | 0.7 | 12.9 |
| Jalen Wilson (ATL) | 43% | 10.2<br><sub>-,-,-,-,3</sub> | 4.3<br><sub>-,-,-,-,0</sub> |  | 1.8<br><sub>-,-,-,-,0</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.0 | 0.5 | 6.9 |
| RayJ Dennis (ATL) | 48% | 8.9<br><sub>-,-,-,-,4</sub> | 3.7<br><sub>-,-,-,-,4</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 1.6<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.6 | 6.7 |
| Dorian Finney-Smith (ATL) | 47% | 8.3<br><sub>-,-,-,-,4</sub> | 2.3<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,0</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.1 |
| Nikola Jokic (DEN) | 99% | 37.5<br><sub>39,35,32,30,34</sub> | 24.7<br><sub>18,30,18,19,30</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 11.9<br><sub>13,13,4,5,5</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 10.0<br><sub>11,10,7,10,6</sub> | 8.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>1,2,2,0,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.6 | 0.8 | 4.0 | 46.6 |
| Jamal Murray (DEN) | 99% | 37.3<br><sub>36,31,37,32,33</sub> | 23.9<br><sub>39,15,17,31,20</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>3,3,2,5,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.6<br><sub>3,6,7,4,2</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>7,1,1,5,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.7 | 2.5 | 33.8 |
| Christian Braun (DEN) | 99% | 34.6<br><sub>34,34,30,29,32</sub> | 12.8<br><sub>7,7,10,19,9</sub> | 13.5 · –<br><sub>o 44% · u 56%</sub> | 4.7<br><sub>5,2,4,2,7</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.6<br><sub>2,2,4,2,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>0,1,1,3,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.3 | 0.5 | 1.2 | 20.0 |
| Cameron Johnson (DEN) | 99% | 31.5<br><sub>31,18,21,23,26</sub> | 13.6<br><sub>11,3,13,13,9</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>3,3,1,5,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>3,2,0,8,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>3,1,3,2,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2 | 0.4 | 1.2 | 20.1 |
| Rui Hachimura (DEN) | 100% | 26.3<br><sub>-,24,30,33,19</sub> | 11.1<br><sub>-,7,16,14,6</sub> |  | 4.4<br><sub>-,2,11,8,6</sub> |  | 1.2<br><sub>-,0,0,1,0</sub> |  | 1.6<br><sub>-,1,3,2,2</sub> |  | 0.7 | 0.4 | 1.0 | 16.7 |
| DeMar DeRozan (DEN) | 98% | 23.4<br><sub>10,30,23,21,22</sub> | 11.4<br><sub>6,19,15,9,17</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>0,5,2,1,4</sub> |  | 2.5<br><sub>0,2,3,4,1</sub> |  | 0.3<br><sub>0,0,0,0,1</sub> |  | 0.8 | 0.3 | 1.2 | 16.2 |
| Trevon Brazile (DEN) | 99% | 22.5<br><sub>16,17,20,22,21</sub> | 6.3<br><sub>5,5,15,9,2</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 5.0<br><sub>2,2,1,4,5</sub> | 6.5<br><sub>o 40% · u 60%</sub> | 0.7<br><sub>0,0,0,2,0</sub> |  | 0.7<br><sub>1,1,1,2,0</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.8 | 0.8 | 12.1 |
| Julian Strawther (DEN) | 91% | 18.3<br><sub>17,14,23,16,16</sub> | 8.8<br><sub>4,7,17,17,10</sub> |  | 2.6<br><sub>4,6,5,5,1</sub> |  | 1.4<br><sub>1,2,2,1,4</sub> |  | 1.2<br><sub>0,2,3,2,0</sub> |  | 0.6 | 0.1 | 0.9 | 12.7 |
| Marvin Bagley III (DEN) | 99% | 17.2<br><sub>8,13,12,15,14</sub> | 7.5<br><sub>2,9,5,8,10</sub> |  | 4.8<br><sub>2,4,3,2,1</sub> |  | 0.9<br><sub>1,0,0,0,2</sub> |  | 0.5<br><sub>0,1,1,0,2</sub> |  | 0.5 | 0.6 | 0.8 | 13.3 |
| Ryan Nembhard (DEN) | 88% | 15.2<br><sub>15,17,11,16,15</sub> | 4.8<br><sub>4,11,0,5,5</sub> |  | 1.5<br><sub>1,1,2,0,2</sub> |  | 2.5<br><sub>2,3,2,3,3</sub> |  | 0.4<br><sub>0,1,0,1,1</sub> |  | 0.6 | 0.2 | 1.2 | 8.8 |
| Tyus Jones (DEN) | 52% | 9.9<br><sub>-,-,4,3,-</sub> | 2.2<br><sub>-,-,0,0,-</sub> |  | 0.9<br><sub>-,-,0,0,-</sub> |  | 1.6<br><sub>-,-,0,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.7 |
| Alpha Diallo (DEN) | 52% | 9.7<br><sub>9,-,4,3,-</sub> | 3.1<br><sub>2,-,2,0,-</sub> |  | 1.5<br><sub>2,-,1,1,-</sub> |  | 0.6<br><sub>1,-,0,0,-</sub> |  | 0.2<br><sub>0,-,0,0,-</sub> |  | 0.3 | 0.2 | 0.5 | 5.1 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-17/`._
