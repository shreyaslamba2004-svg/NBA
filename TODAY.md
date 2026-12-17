# NBA model · Thu 17 Dec 2026 (US date)

Updated **Thu 17 Dec, 11:02 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-17/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Onyeka Okongwu PA over 29.5 (30+) | ATL @ DEN | draftkings | 12.00 | 10.96 | 7.44 | 13.4% | 7.8% | 9.1% | +9.4% | +61.2% | 0.2% |
| Onyeka Okongwu PTS over 24.5 (25+) | ATL @ DEN | draftkings | 9.40 | 8.69 | 6.03 | 16.6% | 9.9% | 11.5% | +8.2% | +56.0% | 0.2% |
| Robert Williams III REB over 11.5 (12+) | POR @ IND | draftkings | 12.80 | 11.89 | 8.34 | 12.0% | 7.3% | 8.4% | +7.6% | +53.5% | 0.2% |
| Onyeka Okongwu PTS over 29.5 (30+) | ATL @ DEN | draftkings | 22.00 | 20.45 | 14.38 | 7.0% | 4.2% | 4.9% | +7.5% | +53.0% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Morez Johnson Jr. PR under 16.5 | DAL @ PHI | draftkings | 1.85 | Kyrie Irving | 68.1% | 84.7% | +6.2% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trevon Brazile REB under 6.5 | ATL @ DEN | draftkings | 1.70 | 1.59 | 1.13 | 88.3% | 54.8% | 62.7% | +6.9% | +50.5% | 2.0% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| POR @ IND | Fri 18 Dec 11:00 | 112.1–116.6 | POR 37% | 2.68 / 1.59 | IND -4.5 | 228.5 | IND +2.5 covers 68%; o227.5 52% |
| DAL @ PHI | Fri 18 Dec 11:00 | 111.7–112.4 | DAL 48% | 2.10 / 1.91 | PHI -1.5 | 223.5 | PHI -8.5 covers 29%; o225.5 47% |
| ATL @ DEN | Fri 18 Dec 13:00 | 115.2–119.7 | ATL 38% | 2.62 / 1.62 | DEN -4.5 | 234.5 | DEN -4.5 covers 50%; o233.5 53% |

### POR @ IND
Out: Johnny Furphy (IND), Quenton Jackson (IND), Ben Sheppard (IND), Vit Krejci (POR), Damian Lillard (POR), Shaedon Sharpe (POR)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.1–116.6 | POR 37% | 2.68 / 1.59 | IND -4.5 | 228.5 | IND +2.5 covers 68%; o227.5 52% |
| Expected (weighted by chance each plays) | 112.2–117.5 | POR 35% | 2.85 / 1.54 | IND -5.5 | 229.5 | IND +2.5 covers 70%; o227.5 54% |
| if Tyrese Haliburton plays | 112.0–117.9 | POR 34% | 2.97 / 1.51 | IND -6.5 | 229.5 | IND +2.5 covers 72%; o227.5 55% |
| if Jrue Holiday plays | 113.8–116.4 | POR 43% | 2.35 / 1.74 | IND -2.5 | 229.5 | IND +2.5 covers 63%; o227.5 55% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Haliburton (IND) | Day-To-Day | 70% | 25.7 | 15.0 | 3.4 | 6.5 | 2.0 | 1.2 | 0.6 | 1.7 | 24.9 | full tables below |
| Jrue Holiday (POR) | Doubtful | 20% | 26.5 | 12.9 | 3.7 | 4.3 | 1.9 | 0.9 | 0.2 | 2.1 | 21.0 | full tables below |

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija | 96% | 34.9<br><sub>33,39,33,35,37</sub> | 26.1<br><sub>27,23,27,25,25</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 7.6<br><sub>8,9,9,8,3</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 6.8<br><sub>10,5,4,11,6</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>3,4,3,3,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.6 | 3.9 | 40.5 |
| Toumani Camara | 99% | 34.6<br><sub>34,37,32,37,35</sub> | 13.9<br><sub>18,5,17,20,13</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 5.3<br><sub>8,6,4,4,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>1,3,3,2,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.4<br><sub>4,1,4,4,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.7 | 1.5 | 21.3 |
| Ja Morant | 88% | 33.1<br><sub>26,33,32,39,34</sub> | 21.6<br><sub>14,26,12,20,21</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>1,3,3,1,7</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 6.3<br><sub>4,1,0,7,4</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>2,4,0,2,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.3 | 3.5 | 31.9 |
| Donovan Clingan | 99% | 30.2<br><sub>31,28,27,31,27</sub> | 12.0<br><sub>13,12,6,10,13</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 12.4<br><sub>14,6,10,12,8</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>1,2,3,3,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9<br><sub>0,2,0,0,0</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.6 | 2.0 | 1.3 | 27.0 |
| Scoot Henderson | 99% | 29.6<br><sub>33,34,21,25,29</sub> | 15.4<br><sub>26,15,9,19,11</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>3,3,3,3,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 3.3<br><sub>2,3,3,2,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>4,3,1,5,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.3 | 2.3 | 22.0 |
| Sidy Cissoko | 99% | 27.8<br><sub>28,21,27,29,24</sub> | 8.0<br><sub>2,2,14,3,9</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>4,4,2,7,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>2,3,3,5,0</sub> |  | 1.1<br><sub>0,0,4,0,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.5 | 1.2 | 13.9 |
| Jayson Kent | 88% | 20.5<br><sub>6,7,8,26,26</sub> | 7.2<br><sub>3,0,3,14,10</sub> |  | 2.9<br><sub>2,0,1,4,5</sub> |  | 0.7<br><sub>0,0,0,0,1</sub> |  | 1.2<br><sub>1,0,1,4,2</sub> |  | 0.7 | 0.2 | 0.8 | 10.7 |
| Robert Williams III | 91% | 17.4<br><sub>-,17,19,13,15</sub> | 5.5<br><sub>-,0,3,0,0</sub> | 4.5 · –<br><sub>o 47% · u 53%</sub> | 7.0<br><sub>-,10,10,2,7</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.1<br><sub>-,1,0,1,0</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.6 | 1.2 | 0.8 | 13.6 |
| Micah Potter | 88% | 11.2<br><sub>16,10,16,5,1</sub> | 4.0<br><sub>3,0,2,3,0</sub> |  | 3.2<br><sub>5,2,5,1,0</sub> |  | 0.7<br><sub>3,1,2,0,0</sub> |  | 0.4<br><sub>0,0,0,1,0</sub> |  | 0.3 | 0.3 | 0.5 | 7.8 |
| Chris Youngblood | 80% | 11.1<br><sub>8,8,14,-,1</sub> | 4.4<br><sub>0,5,0,-,3</sub> |  | 1.4<br><sub>2,0,2,-,0</sub> |  | 0.7<br><sub>0,0,0,-,1</sub> |  | 0.6<br><sub>0,1,0,-,1</sub> |  | 0.3 | 0.1 | 0.5 | 6.5 |
| Branden Carlson | 67% | 8.7<br><sub>-,2,5,-,8</sub> | 2.5<br><sub>-,0,0,-,3</sub> |  | 2.2<br><sub>-,1,2,-,1</sub> |  | 0.4<br><sub>-,0,1,-,1</sub> |  | 0.1<br><sub>-,0,0,-,1</sub> |  | 0.2 | 0.4 | 0.4 | 5.1 |
| John Tonje | 67% | 6.8<br><sub>-,2,5,-,1</sub> | 3.2<br><sub>-,0,2,-,3</sub> |  | 1.6<br><sub>-,0,1,-,1</sub> |  | 0.6<br><sub>-,0,0,-,0</sub> |  | 0.3<br><sub>-,0,0,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 5.5 |

</details>

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 98% | 34.2<br><sub>27,35,27,28,38</sub> | 15.2<br><sub>5,10,5,4,11</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>2,2,2,3,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 8.0<br><sub>5,12,6,4,10</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>1,2,1,0,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.2 | 2.7 | 26.1 |
| Pascal Siakam | 98% | 32.7<br><sub>33,33,25,28,30</sub> | 23.8<br><sub>38,24,22,20,19</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 5.9<br><sub>2,8,1,6,5</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>4,2,4,3,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>3,3,3,4,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.4 | 2.0 | 33.5 |
| Aaron Nesmith | 91% | 32.4<br><sub>34,32,30,33,34</sub> | 14.2<br><sub>6,16,17,10,32</sub> | 14.5 · –<br><sub>o 44% · u 55%</sub> | 4.4<br><sub>5,4,2,6,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.6<br><sub>1,3,4,4,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>1,2,2,2,6</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.5 | 1.5 | 21.2 |
| Ivica Zubac | 97% | 30.0<br><sub>30,19,24,32,36</sub> | 15.3<br><sub>5,12,16,14,28</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 11.4<br><sub>11,4,12,13,16</sub> | 10.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>1,2,4,1,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.8 | 1.8 | 29.1 |
| Kelly Oubre Jr. | 98% | 30.0<br><sub>31,24,32,33,31</sub> | 13.3<br><sub>17,14,16,14,8</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 4.6<br><sub>4,3,5,7,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>2,2,1,0,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.4<br><sub>3,1,4,2,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.7 | 1.3 | 19.4 |
| Obi Toppin | 98% | 19.4<br><sub>18,16,24,20,18</sub> | 10.6<br><sub>8,8,13,9,9</sub> | 11.5 · –<br><sub>o 43% · u 57%</sub> | 4.1<br><sub>3,2,6,5,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>0,3,1,0,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>0,2,2,1,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.3 | 1.0 | 16.3 |
| T.J. McConnell | 91% | 16.8<br><sub>18,-,17,15,18</sub> | 8.7<br><sub>14,-,5,4,8</sub> |  | 2.2<br><sub>3,-,1,1,3</sub> |  | 4.8<br><sub>6,-,6,4,2</sub> |  | 0.2<br><sub>0,-,1,0,0</sub> |  | 1.1 | 0.2 | 1.4 | 15.7 |
| Braden Smith | 67% | 13.9<br><sub>-,26,4,-,9</sub> | 4.3<br><sub>-,8,0,-,2</sub> |  | 1.6<br><sub>-,4,0,-,3</sub> |  | 2.8<br><sub>-,11,0,-,1</sub> |  | 0.3<br><sub>-,2,0,-,0</sub> |  | 0.8 | 0.2 | 0.9 | 8.7 |
| Jalen Slawson | 97% | 13.0<br><sub>-,12,4,9,14</sub> | 4.3<br><sub>-,4,3,3,5</sub> |  | 2.9<br><sub>-,2,1,0,2</sub> |  | 1.3<br><sub>-,2,0,2,0</sub> |  | 0.3<br><sub>-,0,0,1,1</sub> |  | 0.8 | 0.6 | 0.6 | 8.6 |
| Jarace Walker | 52% | 12.0<br><sub>-,-,8,-,-</sub> | 4.8<br><sub>-,-,1,-,-</sub> |  | 2.9<br><sub>-,-,3,-,-</sub> |  | 1.3<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.2 | 0.7 | 8.9 |
| Jay Huff | 80% | 11.5<br><sub>-,20,3,16,2</sub> | 5.8<br><sub>-,12,0,13,0</sub> |  | 2.1<br><sub>-,4,2,5,0</sub> |  | 0.8<br><sub>-,0,1,1,0</sub> |  | 0.6<br><sub>-,1,0,3,0</sub> |  | 0.3 | 0.7 | 0.5 | 8.7 |
| Larry Nance Jr. | 84% | 11.0<br><sub>15,8,19,-,10</sub> | 3.7<br><sub>11,6,7,-,0</sub> |  | 2.4<br><sub>6,3,4,-,0</sub> |  | 0.7<br><sub>0,0,1,-,2</sub> |  | 0.3<br><sub>1,1,1,-,0</sub> |  | 0.6 | 0.2 | 0.4 | 6.9 |
| Kobe Brown | 67% | 11.0<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.7 |

</details>

<details><summary>if Tyrese Haliburton plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard (IND) | 98% | 32.4<br><sub>27,35,27,28,38</sub> | 13.5<br><sub>5,10,5,4,11</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>2,2,2,3,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 7.2<br><sub>5,12,6,4,10</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>1,2,1,0,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.2 | 2.4 | 23.4 |
| Pascal Siakam (IND) | 98% | 32.1<br><sub>33,33,25,28,30</sub> | 22.7<br><sub>38,24,22,20,19</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>2,8,1,6,5</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>4,2,4,3,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>3,3,3,4,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.4 | 1.8 | 32.0 |
| Aaron Nesmith (IND) | 91% | 30.2<br><sub>34,32,30,33,34</sub> | 12.8<br><sub>6,16,17,10,32</sub> | 14.5 · –<br><sub>o 44% · u 55%</sub> | 4.1<br><sub>5,4,2,6,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>1,3,4,4,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>1,2,2,2,6</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.5 | 1.3 | 19.1 |
| Ivica Zubac (IND) | 97% | 28.0<br><sub>30,19,24,32,36</sub> | 14.2<br><sub>5,12,16,14,28</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 10.6<br><sub>11,4,12,13,16</sub> | 10.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>1,2,4,1,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.7 | 1.5 | 26.7 |
| Kelly Oubre Jr. (IND) | 98% | 27.5<br><sub>31,24,32,33,31</sub> | 12.0<br><sub>17,14,16,14,8</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 4.2<br><sub>4,3,5,7,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.2<br><sub>2,2,1,0,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.3<br><sub>3,1,4,2,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.7 | 1.1 | 17.5 |
| Tyrese Haliburton (IND) | 100% | 25.7<br><sub>16,-,21,26,-</sub> | 15.0<br><sub>12,-,33,14,-</sub> |  | 3.4<br><sub>2,-,3,2,-</sub> |  | 6.5<br><sub>6,-,4,8,-</sub> |  | 2.0<br><sub>2,-,6,2,-</sub> |  | 1.2 | 0.6 | 1.7 | 24.9 |
| Obi Toppin (IND) | 98% | 18.0<br><sub>18,16,24,20,18</sub> | 9.6<br><sub>8,8,13,9,9</sub> | 11.5 · –<br><sub>o 43% · u 57%</sub> | 3.8<br><sub>3,2,6,5,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>0,3,1,0,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.1<br><sub>0,2,2,1,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.6 | 0.2 | 0.9 | 14.9 |
| T.J. McConnell (IND) | 91% | 14.8<br><sub>18,-,17,15,18</sub> | 7.4<br><sub>14,-,5,4,8</sub> |  | 2.0<br><sub>3,-,1,1,3</sub> |  | 4.2<br><sub>6,-,6,4,2</sub> |  | 0.1<br><sub>0,-,1,0,0</sub> |  | 1.0 | 0.2 | 1.1 | 13.6 |
| Braden Smith (IND) | 67% | 11.8<br><sub>-,26,4,-,9</sub> | 3.5<br><sub>-,8,0,-,2</sub> |  | 1.4<br><sub>-,4,0,-,3</sub> |  | 2.3<br><sub>-,11,0,-,1</sub> |  | 0.2<br><sub>-,2,0,-,0</sub> |  | 0.7 | 0.2 | 0.7 | 7.2 |
| Jalen Slawson (IND) | 97% | 11.6<br><sub>-,12,4,9,14</sub> | 3.9<br><sub>-,4,3,3,5</sub> |  | 2.6<br><sub>-,2,1,0,2</sub> |  | 1.1<br><sub>-,2,0,2,0</sub> |  | 0.3<br><sub>-,0,0,1,1</sub> |  | 0.8 | 0.6 | 0.6 | 7.7 |
| Jarace Walker (IND) | 52% | 9.4<br><sub>-,-,8,-,-</sub> | 3.7<br><sub>-,-,1,-,-</sub> |  | 2.3<br><sub>-,-,3,-,-</sub> |  | 1.0<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 7.0 |
| Larry Nance Jr. (IND) | 84% | 8.7<br><sub>15,8,19,-,10</sub> | 2.9<br><sub>11,6,7,-,0</sub> |  | 2.0<br><sub>6,3,4,-,0</sub> |  | 0.6<br><sub>0,0,1,-,2</sub> |  | 0.2<br><sub>1,1,1,-,0</sub> |  | 0.5 | 0.1 | 0.3 | 5.4 |
| Jay Huff (IND) | 80% | 8.6<br><sub>-,20,3,16,2</sub> | 4.2<br><sub>-,12,0,13,0</sub> |  | 1.6<br><sub>-,4,2,5,0</sub> |  | 0.5<br><sub>-,0,1,1,0</sub> |  | 0.4<br><sub>-,1,0,3,0</sub> |  | 0.2 | 0.5 | 0.4 | 6.3 |
| Kobe Brown (IND) | 67% | 7.6<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.5 |
| Deni Avdija (POR) | 96% | 34.9<br><sub>33,39,33,35,37</sub> | 26.2<br><sub>27,23,27,25,25</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 7.6<br><sub>8,9,9,8,3</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 6.8<br><sub>10,5,4,11,6</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>3,4,3,3,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.6 | 3.9 | 40.6 |
| Toumani Camara (POR) | 99% | 34.6<br><sub>34,37,32,37,35</sub> | 13.8<br><sub>18,5,17,20,13</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 5.3<br><sub>8,6,4,4,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>1,3,3,2,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.3<br><sub>4,1,4,4,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.7 | 1.5 | 21.2 |
| Ja Morant (POR) | 88% | 33.1<br><sub>26,33,32,39,34</sub> | 21.6<br><sub>14,26,12,20,21</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>1,3,3,1,7</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 6.3<br><sub>4,1,0,7,4</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>2,4,0,2,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.3 | 3.5 | 31.9 |
| Donovan Clingan (POR) | 99% | 30.2<br><sub>31,28,27,31,27</sub> | 11.9<br><sub>13,12,6,10,13</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 12.5<br><sub>14,6,10,12,8</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>1,2,3,3,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9<br><sub>0,2,0,0,0</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.6 | 2.0 | 1.4 | 27.0 |
| Scoot Henderson (POR) | 99% | 29.7<br><sub>33,34,21,25,29</sub> | 15.4<br><sub>26,15,9,19,11</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>3,3,3,3,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 3.3<br><sub>2,3,3,2,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>4,3,1,5,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.3 | 2.3 | 21.9 |
| Sidy Cissoko (POR) | 99% | 27.9<br><sub>28,21,27,29,24</sub> | 7.9<br><sub>2,2,14,3,9</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>4,4,2,7,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>2,3,3,5,0</sub> |  | 1.1<br><sub>0,0,4,0,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.5 | 1.2 | 13.8 |
| Jayson Kent (POR) | 88% | 20.5<br><sub>6,7,8,26,26</sub> | 7.2<br><sub>3,0,3,14,10</sub> |  | 2.9<br><sub>2,0,1,4,5</sub> |  | 0.7<br><sub>0,0,0,0,1</sub> |  | 1.2<br><sub>1,0,1,4,2</sub> |  | 0.7 | 0.2 | 0.8 | 10.7 |
| Robert Williams III (POR) | 91% | 17.4<br><sub>-,17,19,13,15</sub> | 5.5<br><sub>-,0,3,0,0</sub> | 4.5 · –<br><sub>o 47% · u 53%</sub> | 7.0<br><sub>-,10,10,2,7</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.1<br><sub>-,1,0,1,0</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.6 | 1.2 | 0.8 | 13.5 |
| Micah Potter (POR) | 88% | 11.2<br><sub>16,10,16,5,1</sub> | 4.0<br><sub>3,0,2,3,0</sub> |  | 3.2<br><sub>5,2,5,1,0</sub> |  | 0.7<br><sub>3,1,2,0,0</sub> |  | 0.4<br><sub>0,0,0,1,0</sub> |  | 0.3 | 0.3 | 0.5 | 7.8 |
| Chris Youngblood (POR) | 80% | 11.1<br><sub>8,8,14,-,1</sub> | 4.4<br><sub>0,5,0,-,3</sub> |  | 1.4<br><sub>2,0,2,-,0</sub> |  | 0.7<br><sub>0,0,0,-,1</sub> |  | 0.6<br><sub>0,1,0,-,1</sub> |  | 0.3 | 0.1 | 0.5 | 6.6 |
| Branden Carlson (POR) | 67% | 8.6<br><sub>-,2,5,-,8</sub> | 2.4<br><sub>-,0,0,-,3</sub> |  | 2.2<br><sub>-,1,2,-,1</sub> |  | 0.5<br><sub>-,0,1,-,1</sub> |  | 0.1<br><sub>-,0,0,-,1</sub> |  | 0.2 | 0.4 | 0.4 | 5.1 |
| John Tonje (POR) | 67% | 6.9<br><sub>-,2,5,-,1</sub> | 3.3<br><sub>-,0,2,-,3</sub> |  | 1.6<br><sub>-,0,1,-,1</sub> |  | 0.6<br><sub>-,0,0,-,0</sub> |  | 0.3<br><sub>-,0,0,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 5.5 |

</details>

<details><summary>if Jrue Holiday plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard (IND) | 98% | 34.2<br><sub>27,35,27,28,38</sub> | 15.2<br><sub>5,10,5,4,11</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>2,2,2,3,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 8.0<br><sub>5,12,6,4,10</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>1,2,1,0,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.2 | 2.7 | 26.0 |
| Pascal Siakam (IND) | 98% | 32.7<br><sub>33,33,25,28,30</sub> | 23.7<br><sub>38,24,22,20,19</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 5.9<br><sub>2,8,1,6,5</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>4,2,4,3,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>3,3,3,4,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.4 | 2.0 | 33.4 |
| Aaron Nesmith (IND) | 91% | 32.4<br><sub>34,32,30,33,34</sub> | 14.2<br><sub>6,16,17,10,32</sub> | 14.5 · –<br><sub>o 44% · u 55%</sub> | 4.4<br><sub>5,4,2,6,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.6<br><sub>1,3,4,4,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>1,2,2,2,6</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.5 | 1.5 | 21.1 |
| Ivica Zubac (IND) | 97% | 30.1<br><sub>30,19,24,32,36</sub> | 15.4<br><sub>5,12,16,14,28</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 11.4<br><sub>11,4,12,13,16</sub> | 10.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>1,2,4,1,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.8 | 1.8 | 29.2 |
| Kelly Oubre Jr. (IND) | 98% | 30.0<br><sub>31,24,32,33,31</sub> | 13.2<br><sub>17,14,16,14,8</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 4.6<br><sub>4,3,5,7,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>2,2,1,0,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.4<br><sub>3,1,4,2,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.7 | 1.3 | 19.2 |
| Obi Toppin (IND) | 98% | 19.3<br><sub>18,16,24,20,18</sub> | 10.5<br><sub>8,8,13,9,9</sub> | 11.5 · –<br><sub>o 43% · u 57%</sub> | 4.0<br><sub>3,2,6,5,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>0,3,1,0,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>0,2,2,1,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.3 | 1.0 | 16.2 |
| T.J. McConnell (IND) | 91% | 16.9<br><sub>18,-,17,15,18</sub> | 8.7<br><sub>14,-,5,4,8</sub> |  | 2.2<br><sub>3,-,1,1,3</sub> |  | 4.9<br><sub>6,-,6,4,2</sub> |  | 0.2<br><sub>0,-,1,0,0</sub> |  | 1.1 | 0.2 | 1.4 | 15.8 |
| Braden Smith (IND) | 67% | 13.9<br><sub>-,26,4,-,9</sub> | 4.3<br><sub>-,8,0,-,2</sub> |  | 1.6<br><sub>-,4,0,-,3</sub> |  | 2.8<br><sub>-,11,0,-,1</sub> |  | 0.3<br><sub>-,2,0,-,0</sub> |  | 0.8 | 0.2 | 0.9 | 8.7 |
| Jalen Slawson (IND) | 97% | 13.1<br><sub>-,12,4,9,14</sub> | 4.5<br><sub>-,4,3,3,5</sub> |  | 2.9<br><sub>-,2,1,0,2</sub> |  | 1.3<br><sub>-,2,0,2,0</sub> |  | 0.3<br><sub>-,0,0,1,1</sub> |  | 0.8 | 0.6 | 0.6 | 8.7 |
| Jarace Walker (IND) | 52% | 12.2<br><sub>-,-,8,-,-</sub> | 4.8<br><sub>-,-,1,-,-</sub> |  | 2.9<br><sub>-,-,3,-,-</sub> |  | 1.3<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.2 | 0.7 | 9.1 |
| Jay Huff (IND) | 80% | 11.5<br><sub>-,20,3,16,2</sub> | 5.7<br><sub>-,12,0,13,0</sub> |  | 2.2<br><sub>-,4,2,5,0</sub> |  | 0.8<br><sub>-,0,1,1,0</sub> |  | 0.6<br><sub>-,1,0,3,0</sub> |  | 0.3 | 0.7 | 0.5 | 8.6 |
| Larry Nance Jr. (IND) | 84% | 11.0<br><sub>15,8,19,-,10</sub> | 3.7<br><sub>11,6,7,-,0</sub> |  | 2.5<br><sub>6,3,4,-,0</sub> |  | 0.7<br><sub>0,0,1,-,2</sub> |  | 0.3<br><sub>1,1,1,-,0</sub> |  | 0.6 | 0.2 | 0.4 | 6.9 |
| Kobe Brown (IND) | 67% | 10.9<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 6.7 |
| Deni Avdija (POR) | 96% | 32.6<br><sub>33,39,33,35,37</sub> | 24.4<br><sub>27,23,27,25,25</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 7.1<br><sub>8,9,9,8,3</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 6.3<br><sub>10,5,4,11,6</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>3,4,3,3,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.6 | 3.5 | 37.9 |
| Toumani Camara (POR) | 99% | 32.2<br><sub>34,37,32,37,35</sub> | 12.9<br><sub>18,5,17,20,13</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 4.9<br><sub>8,6,4,4,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>1,3,3,2,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.1<br><sub>4,1,4,4,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.6 | 1.3 | 19.8 |
| Ja Morant (POR) | 88% | 30.4<br><sub>26,33,32,39,34</sub> | 19.7<br><sub>14,26,12,20,21</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>1,3,3,1,7</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>4,1,0,7,4</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>2,4,0,2,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.3 | 3.0 | 29.0 |
| Donovan Clingan (POR) | 99% | 27.6<br><sub>31,28,27,31,27</sub> | 11.1<br><sub>13,12,6,10,13</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 11.6<br><sub>14,6,10,12,8</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>1,2,3,3,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.8<br><sub>0,2,0,0,0</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.6 | 1.8 | 1.1 | 25.0 |
| Scoot Henderson (POR) | 99% | 26.8<br><sub>33,34,21,25,29</sub> | 13.6<br><sub>26,15,9,19,11</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>3,3,3,3,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 3.0<br><sub>2,3,3,2,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>4,3,1,5,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.8 | 0.3 | 2.0 | 19.6 |
| Jrue Holiday (POR) | 100% | 26.5<br><sub>27,-,-,-,-</sub> | 12.9<br><sub>12,-,-,-,-</sub> |  | 3.7<br><sub>5,-,-,-,-</sub> |  | 4.3<br><sub>3,-,-,-,-</sub> |  | 1.9<br><sub>2,-,-,-,-</sub> |  | 0.9 | 0.2 | 2.1 | 21.0 |
| Sidy Cissoko (POR) | 99% | 24.6<br><sub>28,21,27,29,24</sub> | 7.4<br><sub>2,2,14,3,9</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>4,4,2,7,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>2,3,3,5,0</sub> |  | 1.0<br><sub>0,0,4,0,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.4 | 1.0 | 12.6 |
| Robert Williams III (POR) | 91% | 16.1<br><sub>-,17,19,13,15</sub> | 5.1<br><sub>-,0,3,0,0</sub> | 4.5 · –<br><sub>o 47% · u 53%</sub> | 6.7<br><sub>-,10,10,2,7</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.0<br><sub>-,1,0,1,0</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.6 | 1.2 | 0.7 | 12.8 |
| Jayson Kent (POR) | 88% | 15.5<br><sub>6,7,8,26,26</sub> | 5.5<br><sub>3,0,3,14,10</sub> |  | 2.2<br><sub>2,0,1,4,5</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.8<br><sub>1,0,1,4,2</sub> |  | 0.5 | 0.1 | 0.6 | 8.2 |
| Micah Potter (POR) | 88% | 7.8<br><sub>16,10,16,5,1</sub> | 2.8<br><sub>3,0,2,3,0</sub> |  | 2.3<br><sub>5,2,5,1,0</sub> |  | 0.5<br><sub>3,1,2,0,0</sub> |  | 0.2<br><sub>0,0,0,1,0</sub> |  | 0.2 | 0.2 | 0.4 | 5.6 |
| Chris Youngblood (POR) | 80% | 6.6<br><sub>8,8,14,-,1</sub> | 2.7<br><sub>0,5,0,-,3</sub> |  | 0.9<br><sub>2,0,2,-,0</sub> |  | 0.5<br><sub>0,0,0,-,1</sub> |  | 0.3<br><sub>0,1,0,-,1</sub> |  | 0.2 | 0.1 | 0.3 | 4.1 |
| Branden Carlson (POR) | 67% | 6.4<br><sub>-,2,5,-,8</sub> | 1.9<br><sub>-,0,0,-,3</sub> |  | 1.7<br><sub>-,1,2,-,1</sub> |  | 0.3<br><sub>-,0,1,-,1</sub> |  | 0.1<br><sub>-,0,0,-,1</sub> |  | 0.2 | 0.3 | 0.3 | 3.9 |
| John Tonje (POR) | 67% | 5.9<br><sub>-,2,5,-,1</sub> | 3.0<br><sub>-,0,2,-,3</sub> |  | 1.4<br><sub>-,0,1,-,1</sub> |  | 0.6<br><sub>-,0,0,-,0</sub> |  | 0.3<br><sub>-,0,0,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 5.0 |

</details>


### DAL @ PHI
Out: Ariel Hukporti (PHI), Sergio de Larrea (DAL), Dereck Lively II (DAL), P.J. Washington (DAL)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.7–112.4 | DAL 48% | 2.10 / 1.91 | PHI -1.5 | 223.5 | PHI -8.5 covers 29%; o225.5 47% |
| Expected (weighted by chance each plays) | 112.6–114.1 | DAL 45% | 2.21 / 1.83 | PHI -2.5 | 226.5 | PHI -8.5 covers 31%; o225.5 52% |
| if Kyrie Irving plays | 113.0–113.0 | DAL 49% | 2.03 / 1.97 | PHI +0.5 | 225.5 | PHI -8.5 covers 28%; o225.5 51% |
| if Jaylen Brown plays | 110.9–113.7 | DAL 42% | 2.40 / 1.71 | PHI -3.5 | 224.5 | PHI -8.5 covers 34%; o225.5 48% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Labaron Philon Jr. (PHI) | Questionable | 55% | 10.7 | 4.5 | 1.2 | 1.2 | 0.3 | 0.4 | 0.1 | 0.6 | 7.0 | small |
| Dean Wade (PHI) | Questionable | 55% | 19.7 | 4.2 | 3.4 | 1.1 | 0.6 | 0.7 | 0.3 | 0.5 | 8.7 | small |
| Kyrie Irving (DAL) | Day-To-Day | 70% | 34.3 | 21.1 | 4.5 | 4.7 | 2.4 | 1.1 | 0.5 | 1.9 | 30.4 | full tables below |
| Jaylen Brown (PHI) | Questionable | 55% | 28.1 | 18.4 | 5.2 | 3.2 | 1.6 | 0.9 | 0.4 | 2.4 | 26.8 | full tables below |

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg | 99% | 37.7<br><sub>31,40,41,37,38</sub> | 29.4<br><sub>17,28,38,25,35</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 7.3<br><sub>7,8,7,8,7</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 7.5<br><sub>5,10,8,10,11</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>2,1,2,0,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.5 | 1.1 | 3.5 | 44.2 |
| Daniel Gafford | 99% | 30.2<br><sub>18,33,33,31,29</sub> | 13.5<br><sub>2,5,32,22,16</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 8.6<br><sub>1,8,11,9,11</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>3,0,5,1,1</sub> |  | 0.4<br><sub>0,0,3,2,1</sub> |  | 1.0 | 1.7 | 1.4 | 24.3 |
| Zaccharie Risacher | 99% | 28.5<br><sub>25,22,23,15,28</sub> | 10.5<br><sub>3,6,6,3,18</sub> | 10.5 · –<br><sub>o 45% · u 55%</sub> | 5.0<br><sub>2,2,4,1,2</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>1,0,2,1,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.2<br><sub>1,0,0,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.8 | 1.2 | 16.9 |
| Caleb Martin | 98% | 26.1<br><sub>-,-,-,16,28</sub> | 7.4<br><sub>-,-,-,7,4</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>-,-,-,3,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.7<br><sub>-,-,-,2,4</sub> | 3.5<br><sub>o 37% · u 63%</sub> | 0.9<br><sub>-,-,-,1,0</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 1.1 | 0.4 | 0.9 | 14.2 |
| Naji Marshall | 98% | 24.7<br><sub>20,19,5,19,19</sub> | 12.2<br><sub>9,4,0,9,3</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>1,5,1,1,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 3.0<br><sub>0,2,0,1,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 0.9<br><sub>0,0,0,1,0</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 1.1 | 0.1 | 1.4 | 18.4 |
| Morez Johnson Jr. | 99% | 24.1<br><sub>23,15,14,18,22</sub> | 9.3<br><sub>8,10,4,9,2</sub> | 10.5 · –<br><sub>o 41% · u 59%</sub> | 5.0<br><sub>4,3,2,2,8</sub> | 6.5<br><sub>o 38% · u 62%</sub> | 2.2<br><sub>2,1,1,2,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.2 | 1.3 | 16.4 |
| Santi Aldama | 99% | 23.0<br><sub>22,2,32,21,15</sub> | 10.0<br><sub>17,0,5,10,3</sub> |  | 5.0<br><sub>4,0,11,3,1</sub> |  | 1.9<br><sub>0,0,3,1,3</sub> |  | 1.2<br><sub>1,0,1,2,0</sub> |  | 0.7 | 0.5 | 1.1 | 16.9 |
| Walter Clayton Jr. | 98% | 21.8<br><sub>18,12,5,4,21</sub> | 9.5<br><sub>2,2,0,8,16</sub> |  | 2.8<br><sub>2,2,0,0,2</sub> |  | 3.1<br><sub>4,1,1,0,1</sub> |  | 1.2<br><sub>0,0,0,2,2</sub> |  | 0.7 | 0.2 | 1.7 | 15.3 |
| Max Christie | 99% | 20.7<br><sub>22,16,17,14,12</sub> | 8.4<br><sub>17,7,3,3,6</sub> |  | 2.5<br><sub>4,0,2,1,1</sub> |  | 1.2<br><sub>1,0,0,1,0</sub> |  | 1.3<br><sub>5,1,1,1,2</sub> |  | 0.5 | 0.3 | 0.9 | 12.1 |
| Marcus Sasser | 52% | 14.6<br><sub>1,-,-,-,1</sub> | 5.7<br><sub>0,-,-,-,0</sub> |  | 1.3<br><sub>0,-,-,-,0</sub> |  | 1.6<br><sub>0,-,-,-,0</sub> |  | 0.7<br><sub>0,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 8.6 |
| Moussa Cisse | 58% | 9.4<br><sub>5,-,-,2,1</sub> | 2.8<br><sub>0,-,-,0,2</sub> |  | 3.5<br><sub>0,-,-,1,0</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.7 | 0.4 | 6.6 |

</details>

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 96% | 36.4<br><sub>33,40,33,34,31</sub> | 23.8<br><sub>26,15,19,29,15</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>11,4,4,1,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 6.0<br><sub>7,4,4,2,2</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.4<br><sub>1,0,0,0,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.4 | 0.5 | 2.3 | 33.5 |
| VJ Edgecombe | 99% | 35.6<br><sub>32,36,30,38,34</sub> | 14.6<br><sub>26,15,7,9,5</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>3,6,3,5,3</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 5.1<br><sub>4,6,3,6,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>5,2,1,0,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.5 | 0.5 | 1.6 | 25.5 |
| LeBron James | 99% | 34.2<br><sub>-,36,32,33,29</sub> | 18.8<br><sub>-,28,12,16,14</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 6.6<br><sub>-,4,8,4,1</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 6.7<br><sub>-,4,4,5,6</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.7<br><sub>-,5,1,3,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.6 | 2.9 | 32.1 |
| Joel Embiid | 99% | 33.4<br><sub>-,35,27,35,29</sub> | 22.9<br><sub>-,24,14,14,26</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 9.3<br><sub>-,7,8,11,9</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>-,9,2,5,4</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 0.9<br><sub>-,2,0,0,0</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.9 | 1.2 | 3.2 | 37.3 |
| Kentavious Caldwell-Pope | 99% | 25.5<br><sub>34,24,25,30,25</sub> | 7.2<br><sub>6,4,3,11,6</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>4,0,1,2,2</sub> |  | 1.7<br><sub>0,0,1,2,1</sub> |  | 1.1<br><sub>2,1,1,3,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0 | 0.3 | 0.8 | 11.6 |
| Anfernee Simons | 99% | 23.2<br><sub>23,20,28,24,20</sub> | 10.1<br><sub>13,0,6,9,8</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>0,0,3,2,1</sub> |  | 1.7<br><sub>1,2,1,0,1</sub> |  | 1.8<br><sub>3,0,0,3,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.5 | 0.1 | 0.8 | 13.7 |
| Dominick Barlow | 86% | 17.7<br><sub>-,25,23,14,14</sub> | 6.4<br><sub>-,8,12,6,6</sub> |  | 4.0<br><sub>-,5,5,2,2</sub> |  | 0.9<br><sub>-,0,2,1,0</sub> |  | 0.1<br><sub>-,0,0,0,1</sub> |  | 0.6 | 0.8 | 0.6 | 11.3 |
| Jabari Walker | 98% | 13.4<br><sub>24,12,9,7,9</sub> | 4.8<br><sub>6,4,0,0,3</sub> |  | 3.7<br><sub>7,4,2,3,1</sub> |  | 0.7<br><sub>1,0,0,1,0</sub> |  | 0.3<br><sub>0,0,0,0,1</sub> |  | 0.4 | 0.2 | 0.5 | 9.1 |
| Adem Bona | 99% | 13.3<br><sub>27,13,13,8,14</sub> | 3.6<br><sub>14,0,6,2,2</sub> |  | 4.0<br><sub>15,2,3,6,3</sub> |  | 0.6<br><sub>3,0,1,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.8 | 0.6 | 8.1 |
| Justin Edwards | 72% | 11.3<br><sub>30,-,5,9,12</sub> | 4.3<br><sub>14,-,2,0,6</sub> |  | 1.4<br><sub>4,-,1,0,0</sub> |  | 0.7<br><sub>0,-,0,1,1</sub> |  | 0.5<br><sub>3,-,0,0,2</sub> |  | 0.5 | 0.2 | 0.4 | 6.4 |
| Rayan Rupert | 52% | 7.8<br><sub>4,-,-,-,-</sub> | 3.0<br><sub>0,-,-,-,-</sub> |  | 1.7<br><sub>3,-,-,-,-</sub> |  | 0.6<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 5.2 |
| Caleb Love | 63% | 6.9<br><sub>3,-,-,-,9</sub> | 2.9<br><sub>0,-,-,-,3</sub> |  | 0.9<br><sub>1,-,-,-,0</sub> |  | 0.4<br><sub>0,-,-,-,1</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.2 |
| Tacko Fall | 72% | 6.7<br><sub>14,-,7,5,2</sub> | 2.2<br><sub>8,-,2,2,0</sub> |  | 2.0<br><sub>4,-,3,2,0</sub> |  | 0.2<br><sub>1,-,0,0,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.2 | 0.7 | 0.5 | 4.5 |

</details>

<details><summary>if Jaylen Brown plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 99% | 37.7<br><sub>31,40,41,37,38</sub> | 29.2<br><sub>17,28,38,25,35</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 7.3<br><sub>7,8,7,8,7</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 7.5<br><sub>5,10,8,10,11</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>2,1,2,0,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.5 | 1.1 | 3.5 | 44.0 |
| Daniel Gafford (DAL) | 99% | 30.2<br><sub>18,33,33,31,29</sub> | 13.5<br><sub>2,5,32,22,16</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 8.6<br><sub>1,8,11,9,11</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>3,0,5,1,1</sub> |  | 0.4<br><sub>0,0,3,2,1</sub> |  | 1.1 | 1.7 | 1.4 | 24.4 |
| Zaccharie Risacher (DAL) | 99% | 28.5<br><sub>25,22,23,15,28</sub> | 10.6<br><sub>3,6,6,3,18</sub> | 10.5 · –<br><sub>o 45% · u 55%</sub> | 5.0<br><sub>2,2,4,1,2</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>1,0,2,1,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.2<br><sub>1,0,0,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.8 | 1.2 | 16.9 |
| Caleb Martin (DAL) | 98% | 26.2<br><sub>-,-,-,16,28</sub> | 7.5<br><sub>-,-,-,7,4</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>-,-,-,3,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.8<br><sub>-,-,-,2,4</sub> | 3.5<br><sub>o 37% · u 63%</sub> | 0.9<br><sub>-,-,-,1,0</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 1.1 | 0.4 | 0.9 | 14.3 |
| Naji Marshall (DAL) | 98% | 24.8<br><sub>20,19,5,19,19</sub> | 12.1<br><sub>9,4,0,9,3</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>1,5,1,1,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 3.0<br><sub>0,2,0,1,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 0.8<br><sub>0,0,0,1,0</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 1.1 | 0.1 | 1.4 | 18.4 |
| Morez Johnson Jr. (DAL) | 99% | 24.1<br><sub>23,15,14,18,22</sub> | 9.2<br><sub>8,10,4,9,2</sub> | 10.5 · –<br><sub>o 41% · u 59%</sub> | 5.0<br><sub>4,3,2,2,8</sub> | 6.5<br><sub>o 38% · u 62%</sub> | 2.1<br><sub>2,1,1,2,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.2 | 1.3 | 16.3 |
| Santi Aldama (DAL) | 99% | 23.0<br><sub>22,2,32,21,15</sub> | 10.0<br><sub>17,0,5,10,3</sub> |  | 5.0<br><sub>4,0,11,3,1</sub> |  | 1.9<br><sub>0,0,3,1,3</sub> |  | 1.2<br><sub>1,0,1,2,0</sub> |  | 0.7 | 0.5 | 1.1 | 16.9 |
| Walter Clayton Jr. (DAL) | 98% | 21.9<br><sub>18,12,5,4,21</sub> | 9.4<br><sub>2,2,0,8,16</sub> |  | 2.8<br><sub>2,2,0,0,2</sub> |  | 3.1<br><sub>4,1,1,0,1</sub> |  | 1.2<br><sub>0,0,0,2,2</sub> |  | 0.7 | 0.2 | 1.7 | 15.3 |
| Max Christie (DAL) | 99% | 20.7<br><sub>22,16,17,14,12</sub> | 8.4<br><sub>17,7,3,3,6</sub> |  | 2.5<br><sub>4,0,2,1,1</sub> |  | 1.2<br><sub>1,0,0,1,0</sub> |  | 1.3<br><sub>5,1,1,1,2</sub> |  | 0.5 | 0.3 | 0.9 | 12.1 |
| Marcus Sasser (DAL) | 52% | 14.5<br><sub>1,-,-,-,1</sub> | 5.5<br><sub>0,-,-,-,0</sub> |  | 1.3<br><sub>0,-,-,-,0</sub> |  | 1.6<br><sub>0,-,-,-,0</sub> |  | 0.7<br><sub>0,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 8.4 |
| Moussa Cisse (DAL) | 58% | 9.4<br><sub>5,-,-,2,1</sub> | 2.8<br><sub>0,-,-,0,2</sub> |  | 3.6<br><sub>0,-,-,1,0</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.7 | 0.5 | 6.6 |
| Tyrese Maxey (PHI) | 96% | 34.0<br><sub>33,40,33,34,31</sub> | 21.4<br><sub>26,15,19,29,15</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>11,4,4,1,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 5.3<br><sub>7,4,4,2,2</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>1,0,0,0,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.5 | 2.1 | 30.3 |
| VJ Edgecombe (PHI) | 99% | 32.4<br><sub>32,36,30,38,34</sub> | 12.3<br><sub>26,15,7,9,5</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>3,6,3,5,3</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 4.5<br><sub>4,6,3,6,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>5,2,1,0,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.4 | 0.5 | 1.4 | 22.2 |
| LeBron James (PHI) | 99% | 32.0<br><sub>-,36,32,33,29</sub> | 17.0<br><sub>-,28,12,16,14</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 6.3<br><sub>-,4,8,4,1</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 6.3<br><sub>-,4,4,5,6</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>-,5,1,3,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.6 | 2.5 | 29.6 |
| Joel Embiid (PHI) | 99% | 31.4<br><sub>-,35,27,35,29</sub> | 20.5<br><sub>-,24,14,14,26</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 8.7<br><sub>-,7,8,11,9</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>-,9,2,5,4</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 0.8<br><sub>-,2,0,0,0</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.9 | 1.1 | 2.8 | 33.9 |
| Jaylen Brown (PHI) | 100% | 28.1<br><sub>-,-,-,-,-</sub> | 18.4<br><sub>-,-,-,-,-</sub> | 15.5 · – | 5.2<br><sub>-,-,-,-,-</sub> | 4.5 | 3.2<br><sub>-,-,-,-,-</sub> | 2.5 | 1.6<br><sub>-,-,-,-,-</sub> | 1.5 | 0.9 | 0.4 | 2.4 | 26.8 |
| Kentavious Caldwell-Pope (PHI) | 99% | 22.4<br><sub>34,24,25,30,25</sub> | 6.0<br><sub>6,4,3,11,6</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>4,0,1,2,2</sub> |  | 1.5<br><sub>0,0,1,2,1</sub> |  | 0.9<br><sub>2,1,1,3,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.8 | 0.3 | 0.7 | 9.8 |
| Anfernee Simons (PHI) | 99% | 19.5<br><sub>23,20,28,24,20</sub> | 8.1<br><sub>13,0,6,9,8</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>0,0,3,2,1</sub> |  | 1.4<br><sub>1,2,1,0,1</sub> |  | 1.4<br><sub>3,0,0,3,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.5 | 0.1 | 0.7 | 11.1 |
| Dominick Barlow (PHI) | 86% | 15.6<br><sub>-,25,23,14,14</sub> | 5.7<br><sub>-,8,12,6,6</sub> |  | 3.6<br><sub>-,5,5,2,2</sub> |  | 0.8<br><sub>-,0,2,1,0</sub> |  | 0.1<br><sub>-,0,0,0,1</sub> |  | 0.6 | 0.7 | 0.5 | 10.1 |
| Adem Bona (PHI) | 99% | 11.6<br><sub>27,13,13,8,14</sub> | 3.2<br><sub>14,0,6,2,2</sub> |  | 3.5<br><sub>15,2,3,6,3</sub> |  | 0.5<br><sub>3,0,1,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.7 | 0.6 | 7.2 |
| Jabari Walker (PHI) | 98% | 11.2<br><sub>24,12,9,7,9</sub> | 3.9<br><sub>6,4,0,0,3</sub> |  | 3.0<br><sub>7,4,2,3,1</sub> |  | 0.6<br><sub>1,0,0,1,0</sub> |  | 0.3<br><sub>0,0,0,0,1</sub> |  | 0.4 | 0.1 | 0.4 | 7.5 |
| Justin Edwards (PHI) | 72% | 8.5<br><sub>30,-,5,9,12</sub> | 3.2<br><sub>14,-,2,0,6</sub> |  | 1.1<br><sub>4,-,1,0,0</sub> |  | 0.5<br><sub>0,-,0,1,1</sub> |  | 0.3<br><sub>3,-,0,0,2</sub> |  | 0.4 | 0.1 | 0.3 | 4.8 |
| Rayan Rupert (PHI) | 52% | 6.5<br><sub>4,-,-,-,-</sub> | 2.5<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>3,-,-,-,-</sub> |  | 0.5<br><sub>1,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.5 |
| Caleb Love (PHI) | 63% | 6.0<br><sub>3,-,-,-,9</sub> | 2.6<br><sub>0,-,-,-,3</sub> |  | 0.9<br><sub>1,-,-,-,0</sub> |  | 0.4<br><sub>0,-,-,-,1</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.2 | 0.1 | 0.4 | 3.9 |
| Tacko Fall (PHI) | 72% | 5.9<br><sub>14,-,7,5,2</sub> | 2.1<br><sub>8,-,2,2,0</sub> |  | 1.8<br><sub>4,-,3,2,0</sub> |  | 0.2<br><sub>1,-,0,0,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.1 | 0.6 | 0.4 | 4.2 |

</details>

<details><summary>if Kyrie Irving plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 99% | 37.3<br><sub>31,40,41,37,38</sub> | 27.4<br><sub>17,28,38,25,35</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 7.1<br><sub>7,8,7,8,7</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 7.1<br><sub>5,10,8,10,11</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>2,1,2,0,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.5 | 1.1 | 3.2 | 41.7 |
| Kyrie Irving (DAL) | 100% | 34.3<br><sub>29,37,30,35,-</sub> | 21.1<br><sub>15,15,16,18,-</sub> |  | 4.5<br><sub>2,5,4,4,-</sub> |  | 4.7<br><sub>4,6,8,6,-</sub> |  | 2.4<br><sub>1,0,2,0,-</sub> |  | 1.1 | 0.5 | 1.9 | 30.4 |
| Daniel Gafford (DAL) | 99% | 28.4<br><sub>18,33,33,31,29</sub> | 12.1<br><sub>2,5,32,22,16</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 8.1<br><sub>1,8,11,9,11</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>3,0,5,1,1</sub> |  | 0.3<br><sub>0,0,3,2,1</sub> |  | 1.0 | 1.7 | 1.3 | 22.1 |
| Zaccharie Risacher (DAL) | 99% | 26.2<br><sub>25,22,23,15,28</sub> | 9.4<br><sub>3,6,6,3,18</sub> | 10.5 · –<br><sub>o 45% · u 55%</sub> | 4.6<br><sub>2,2,4,1,2</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.2<br><sub>1,0,2,1,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.1<br><sub>1,0,0,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.8 | 0.9 | 15.2 |
| Caleb Martin (DAL) | 98% | 23.8<br><sub>-,-,-,16,28</sub> | 6.7<br><sub>-,-,-,7,4</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>-,-,-,3,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.4<br><sub>-,-,-,2,4</sub> | 3.5<br><sub>o 37% · u 63%</sub> | 0.8<br><sub>-,-,-,1,0</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 1.0 | 0.4 | 0.8 | 12.8 |
| Naji Marshall (DAL) | 98% | 21.1<br><sub>20,19,5,19,19</sub> | 9.6<br><sub>9,4,0,9,3</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>1,5,1,1,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>0,2,0,1,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 0.7<br><sub>0,0,0,1,0</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 0.9 | 0.1 | 1.1 | 14.9 |
| Morez Johnson Jr. (DAL) | 99% | 19.6<br><sub>23,15,14,18,22</sub> | 7.0<br><sub>8,10,4,9,2</sub> | 10.5 · –<br><sub>o 41% · u 59%</sub> | 4.1<br><sub>4,3,2,2,8</sub> | 6.5<br><sub>o 38% · u 62%</sub> | 1.6<br><sub>2,1,1,2,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.2 | 1.1 | 12.7 |
| Santi Aldama (DAL) | 99% | 18.2<br><sub>22,2,32,21,15</sub> | 7.5<br><sub>17,0,5,10,3</sub> |  | 4.0<br><sub>4,0,11,3,1</sub> |  | 1.4<br><sub>0,0,3,1,3</sub> |  | 0.8<br><sub>1,0,1,2,0</sub> |  | 0.5 | 0.4 | 0.8 | 12.9 |
| Walter Clayton Jr. (DAL) | 98% | 16.3<br><sub>18,12,5,4,21</sub> | 6.6<br><sub>2,2,0,8,16</sub> |  | 2.2<br><sub>2,2,0,0,2</sub> |  | 2.2<br><sub>4,1,1,0,1</sub> |  | 0.8<br><sub>0,0,0,2,2</sub> |  | 0.5 | 0.2 | 1.2 | 11.0 |
| Max Christie (DAL) | 99% | 15.8<br><sub>22,16,17,14,12</sub> | 6.0<br><sub>17,7,3,3,6</sub> |  | 1.9<br><sub>4,0,2,1,1</sub> |  | 0.8<br><sub>1,0,0,1,0</sub> |  | 0.9<br><sub>5,1,1,1,2</sub> |  | 0.3 | 0.3 | 0.6 | 8.7 |
| Marcus Sasser (DAL) | 52% | 8.9<br><sub>1,-,-,-,1</sub> | 3.3<br><sub>0,-,-,-,0</sub> |  | 0.8<br><sub>0,-,-,-,0</sub> |  | 1.0<br><sub>0,-,-,-,0</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 5.1 |
| Moussa Cisse (DAL) | 58% | 6.3<br><sub>5,-,-,2,1</sub> | 1.9<br><sub>0,-,-,0,2</sub> |  | 2.4<br><sub>0,-,-,1,0</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.5 | 0.3 | 4.5 |
| Tyrese Maxey (PHI) | 96% | 36.4<br><sub>33,40,33,34,31</sub> | 23.9<br><sub>26,15,19,29,15</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>11,4,4,1,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 5.9<br><sub>7,4,4,2,2</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.4<br><sub>1,0,0,0,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.4 | 0.5 | 2.3 | 33.6 |
| VJ Edgecombe (PHI) | 99% | 35.6<br><sub>32,36,30,38,34</sub> | 14.6<br><sub>26,15,7,9,5</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>3,6,3,5,3</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 5.1<br><sub>4,6,3,6,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>5,2,1,0,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.5 | 0.5 | 1.6 | 25.5 |
| LeBron James (PHI) | 99% | 34.2<br><sub>-,36,32,33,29</sub> | 18.9<br><sub>-,28,12,16,14</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 6.6<br><sub>-,4,8,4,1</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 6.7<br><sub>-,4,4,5,6</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.7<br><sub>-,5,1,3,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.6 | 2.9 | 32.1 |
| Joel Embiid (PHI) | 99% | 33.4<br><sub>-,35,27,35,29</sub> | 23.0<br><sub>-,24,14,14,26</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 9.3<br><sub>-,7,8,11,9</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>-,9,2,5,4</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 0.9<br><sub>-,2,0,0,0</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.9 | 1.2 | 3.2 | 37.4 |
| Kentavious Caldwell-Pope (PHI) | 99% | 25.5<br><sub>34,24,25,30,25</sub> | 7.2<br><sub>6,4,3,11,6</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>4,0,1,2,2</sub> |  | 1.7<br><sub>0,0,1,2,1</sub> |  | 1.1<br><sub>2,1,1,3,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0 | 0.3 | 0.8 | 11.6 |
| Anfernee Simons (PHI) | 99% | 23.2<br><sub>23,20,28,24,20</sub> | 10.1<br><sub>13,0,6,9,8</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>0,0,3,2,1</sub> |  | 1.7<br><sub>1,2,1,0,1</sub> |  | 1.8<br><sub>3,0,0,3,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.5 | 0.1 | 0.8 | 13.7 |
| Dominick Barlow (PHI) | 86% | 17.7<br><sub>-,25,23,14,14</sub> | 6.4<br><sub>-,8,12,6,6</sub> |  | 4.0<br><sub>-,5,5,2,2</sub> |  | 0.9<br><sub>-,0,2,1,0</sub> |  | 0.1<br><sub>-,0,0,0,1</sub> |  | 0.6 | 0.8 | 0.6 | 11.3 |
| Jabari Walker (PHI) | 98% | 13.4<br><sub>24,12,9,7,9</sub> | 4.7<br><sub>6,4,0,0,3</sub> |  | 3.6<br><sub>7,4,2,3,1</sub> |  | 0.7<br><sub>1,0,0,1,0</sub> |  | 0.3<br><sub>0,0,0,0,1</sub> |  | 0.4 | 0.2 | 0.5 | 9.1 |
| Adem Bona (PHI) | 99% | 13.3<br><sub>27,13,13,8,14</sub> | 3.6<br><sub>14,0,6,2,2</sub> |  | 4.0<br><sub>15,2,3,6,3</sub> |  | 0.6<br><sub>3,0,1,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.8 | 0.6 | 8.2 |
| Justin Edwards (PHI) | 72% | 11.3<br><sub>30,-,5,9,12</sub> | 4.3<br><sub>14,-,2,0,6</sub> |  | 1.4<br><sub>4,-,1,0,0</sub> |  | 0.7<br><sub>0,-,0,1,1</sub> |  | 0.5<br><sub>3,-,0,0,2</sub> |  | 0.5 | 0.1 | 0.4 | 6.4 |
| Rayan Rupert (PHI) | 52% | 7.8<br><sub>4,-,-,-,-</sub> | 3.0<br><sub>0,-,-,-,-</sub> |  | 1.7<br><sub>3,-,-,-,-</sub> |  | 0.6<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 5.2 |
| Caleb Love (PHI) | 63% | 6.9<br><sub>3,-,-,-,9</sub> | 2.9<br><sub>0,-,-,-,3</sub> |  | 0.9<br><sub>1,-,-,-,0</sub> |  | 0.4<br><sub>0,-,-,-,1</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.3 |
| Tacko Fall (PHI) | 72% | 6.7<br><sub>14,-,7,5,2</sub> | 2.2<br><sub>8,-,2,2,0</sub> |  | 2.1<br><sub>4,-,3,2,0</sub> |  | 0.2<br><sub>1,-,0,0,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.2 | 0.7 | 0.5 | 4.5 |

</details>


### ATL @ DEN
Out: Bryce Hopkins (DEN), Spencer Jones (DEN), Cam Whitmore (DEN), Mouhamed Gueye (ATL), Jalen Johnson (ATL), CJ McCollum (ATL), Asa Newell (ATL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cameron Johnson RA under 5.5 | ATL @ DEN | draftkings | 2.11 | 2.09 | 1.71 | 58.6% | 44.4% | 47.8% | +0.8% | +23.6% | 0.2% |
| Nikola Jokic RA under 21.5 | ATL @ DEN | draftkings | 1.99 | 1.98 | 1.62 | 61.8% | 47.1% | 50.5% | +0.6% | +22.9% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 115.2–119.7 | ATL 38% | 2.62 / 1.62 | DEN -4.5 | 234.5 | DEN -4.5 covers 50%; o233.5 53% |
| Expected (weighted by chance each plays) | 115.2–119.7 | ATL 38% | 2.64 / 1.61 | DEN -4.5 | 234.5 | DEN -4.5 covers 51%; o233.5 53% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Rafael Castro (ATL) | Doubtful | 20% | 8.6 | 3.6 | 1.6 | 0.8 | 0.2 | 0.3 | 0.2 | 0.4 | 6.0 | small |

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels | 99% | 34.2<br><sub>36,38,36,27,30</sub> | 11.3<br><sub>16,17,11,2,7</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 8.1<br><sub>7,10,10,4,15</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 6.4<br><sub>6,3,4,3,11</sub> | 7.5<br><sub>o 42% · u 58%</sub> | 0.5<br><sub>0,1,0,0,0</sub> | 0.5<br><sub>o 42% · u 58%</sub> | 2.2 | 0.5 | 1.6 | 25.8 |
| Nickeil Alexander-Walker | 99% | 34.0<br><sub>32,31,36,34,31</sub> | 22.3<br><sub>9,21,20,24,15</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>2,3,6,3,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.5<br><sub>3,2,4,2,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.0<br><sub>0,3,1,3,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.5 | 2.0 | 29.2 |
| Onyeka Okongwu | 99% | 33.1<br><sub>31,28,37,25,28</sub> | 17.6<br><sub>11,10,19,22,18</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 8.0<br><sub>3,4,14,5,5</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 3.2<br><sub>1,2,8,3,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>1,0,5,2,4</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.0 | 0.9 | 1.5 | 28.8 |
| Kingston Flemings | 91% | 30.6<br><sub>25,31,25,39,34</sub> | 10.5<br><sub>11,4,5,16,18</sub> | 12.5 · –<br><sub>o 43% · u 57%</sub> | 3.6<br><sub>5,6,0,4,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 6.6<br><sub>4,9,3,17,6</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 0.5<br><sub>0,0,1,0,0</sub> | 0.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.3 | 2.2 | 20.7 |
| Aaron Wiggins | 99% | 30.2<br><sub>26,31,34,35,28</sub> | 16.5<br><sub>16,18,16,12,18</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>4,7,0,7,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>1,3,2,1,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.6<br><sub>3,2,4,2,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.4 | 1.5 | 22.8 |
| Luguentz Dort | 99% | 26.3<br><sub>24,4,-,-,29</sub> | 10.1<br><sub>7,3,-,-,5</sub> | 11.5 · –<br><sub>o 44% · u 56%</sub> | 3.2<br><sub>0,0,-,-,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>1,0,-,-,1</sub> |  | 1.5<br><sub>1,1,-,-,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.3 | 0.9 | 14.6 |
| Corey Kispert | 93% | 21.9<br><sub>15,19,24,20,19</sub> | 12.3<br><sub>16,7,11,10,7</sub> |  | 3.6<br><sub>2,6,8,8,2</sub> |  | 1.6<br><sub>0,1,0,1,1</sub> |  | 1.8<br><sub>4,1,1,2,1</sub> |  | 0.4 | 0.2 | 0.9 | 17.5 |
| Zuby Ejiofor | 96% | 21.1<br><sub>17,20,11,27,19</sub> | 7.8<br><sub>7,2,1,13,7</sub> |  | 4.7<br><sub>5,4,1,8,4</sub> |  | 1.6<br><sub>4,3,0,0,0</sub> |  | 0.7<br><sub>0,0,0,2,0</sub> |  | 0.6 | 0.3 | 0.9 | 14.1 |
| Jock Landale | 58% | 15.3<br><sub>-,4,-,23,11</sub> | 7.4<br><sub>-,2,-,19,7</sub> |  | 4.0<br><sub>-,0,-,8,3</sub> |  | 1.4<br><sub>-,0,-,2,0</sub> |  | 0.7<br><sub>-,0,-,5,1</sub> |  | 0.4 | 0.4 | 0.7 | 12.8 |
| Jalen Wilson | 43% | 10.2<br><sub>-,-,-,-,3</sub> | 4.3<br><sub>-,-,-,-,0</sub> |  | 1.8<br><sub>-,-,-,-,0</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 6.8 |
| RayJ Dennis | 48% | 8.9<br><sub>-,-,-,-,4</sub> | 3.7<br><sub>-,-,-,-,4</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 1.6<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.6 | 6.7 |
| Dorian Finney-Smith | 47% | 8.3<br><sub>-,-,-,-,4</sub> | 2.3<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.1 |

</details>

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic | 99% | 32.9<br><sub>39,35,32,30,34</sub> | 22.6<br><sub>18,30,18,19,30</sub> | 25.5 · –<br><sub>o 44% · u 56%</sub> | 10.6<br><sub>13,13,4,5,5</sub> | 12.5<br><sub>o 44% · u 56%</sub> | 9.5<br><sub>11,10,7,10,6</sub> | 9.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>1,2,2,0,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.5 | 0.8 | 3.6 | 42.7 |
| Jamal Murray | 99% | 32.5<br><sub>36,31,37,32,33</sub> | 21.5<br><sub>39,15,17,31,20</sub> | 24.5 · –<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>3,3,2,5,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.0<br><sub>3,6,7,4,2</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>7,1,1,5,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.7 | 2.3 | 30.2 |
| Christian Braun | 99% | 28.4<br><sub>34,34,30,29,32</sub> | 11.0<br><sub>7,7,10,19,9</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>5,2,4,2,7</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>2,2,4,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>0,1,1,3,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.4 | 1.1 | 17.1 |
| Cameron Johnson | 99% | 25.7<br><sub>31,18,21,23,26</sub> | 11.5<br><sub>11,3,13,13,9</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>3,3,1,5,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>3,2,0,8,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>3,1,3,2,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.0 | 0.3 | 1.0 | 16.7 |
| Rui Hachimura | 99% | 24.5<br><sub>32,-,24,30,33</sub> | 11.1<br><sub>17,-,7,16,14</sub> |  | 4.2<br><sub>2,-,2,11,8</sub> |  | 1.2<br><sub>1,-,0,0,1</sub> |  | 1.5<br><sub>3,-,1,3,2</sub> |  | 0.8 | 0.4 | 1.0 | 16.5 |
| Derrick Jones Jr. | 99% | 22.6<br><sub>28,33,30,25,32</sub> | 8.5<br><sub>11,27,9,6,16</sub> |  | 3.5<br><sub>3,7,5,6,3</sub> |  | 1.0<br><sub>0,0,1,3,0</sub> |  | 1.0<br><sub>0,4,0,0,4</sub> |  | 1.0 | 0.7 | 0.9 | 13.0 |
| DeMar DeRozan | 98% | 19.2<br><sub>10,30,23,21,22</sub> | 9.8<br><sub>6,19,15,9,17</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>0,5,2,1,4</sub> |  | 2.2<br><sub>0,2,3,4,1</sub> |  | 0.2<br><sub>0,0,0,0,1</sub> |  | 0.7 | 0.2 | 1.1 | 13.8 |
| Trevon Brazile | 99% | 16.3<br><sub>16,17,20,22,21</sub> | 5.1<br><sub>5,5,15,9,2</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>2,2,1,4,5</sub> | 6.5<br><sub>o 37% · u 63%</sub> | 0.5<br><sub>0,0,0,2,0</sub> |  | 0.5<br><sub>1,1,1,2,0</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.5 | 0.5 | 0.6 | 9.2 |
| Kris Dunn | 99% | 14.7<br><sub>24,28,21,15,14</sub> | 4.1<br><sub>2,5,5,0,4</sub> |  | 2.1<br><sub>7,2,6,3,0</sub> |  | 2.0<br><sub>1,4,2,4,1</sub> |  | 0.3<br><sub>0,0,1,0,0</sub> |  | 1.0 | 0.2 | 0.9 | 8.2 |
| Julian Strawther | 91% | 14.1<br><sub>17,14,23,16,16</sub> | 7.4<br><sub>4,7,17,17,10</sub> |  | 2.0<br><sub>4,6,5,5,1</sub> |  | 1.1<br><sub>1,2,2,1,4</sub> |  | 1.0<br><sub>0,2,3,2,0</sub> |  | 0.4 | 0.1 | 0.7 | 10.5 |
| Marvin Bagley III | 99% | 13.4<br><sub>8,13,12,15,14</sub> | 6.8<br><sub>2,9,5,8,10</sub> |  | 3.8<br><sub>2,4,3,2,1</sub> |  | 0.8<br><sub>1,0,0,0,2</sub> |  | 0.4<br><sub>0,1,1,0,2</sub> |  | 0.4 | 0.5 | 0.7 | 11.3 |
| Ryan Nembhard | 88% | 11.3<br><sub>15,17,11,16,15</sub> | 3.8<br><sub>4,11,0,5,5</sub> |  | 1.1<br><sub>1,1,2,0,2</sub> |  | 2.0<br><sub>2,3,2,3,3</sub> |  | 0.3<br><sub>0,1,0,1,1</sub> |  | 0.5 | 0.1 | 1.0 | 6.9 |
| Alpha Diallo | 52% | 6.0<br><sub>9,-,4,3,-</sub> | 2.2<br><sub>2,-,2,0,-</sub> |  | 0.9<br><sub>2,-,1,1,-</sub> |  | 0.4<br><sub>1,-,0,0,-</sub> |  | 0.1<br><sub>0,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.5 |
| Tyus Jones | 52% | 5.9<br><sub>-,-,4,3,-</sub> | 1.6<br><sub>-,-,0,0,-</sub> |  | 0.5<br><sub>-,-,0,0,-</sub> |  | 1.0<br><sub>-,-,0,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.2 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-17/`._
