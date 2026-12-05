# NBA model · Fri 04 Dec 2026 (US date)

Updated **Sat 05 Dec, 12:36 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-04/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniel Gafford PTS over 14.5 (15+) | SAS @ DAL | draftkings | 11.40 | 9.97 | 6.03 | 16.6% | 8.2% | 10.0% | +14.3% | +89.0% | 0.3% |
| Daniel Gafford PA over 19.5 (20+) | SAS @ DAL | draftkings | 16.60 | 15.72 | 11.15 | 9.0% | 5.6% | 6.4% | +5.5% | +48.8% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| SAS @ DAL | Sat 05 Dec 13:30 | 117.8–108.8 | SAS 74% | 1.35 / 3.87 | DAL +9.5 | 226.5 | DAL +8.5 covers 48%; o224.5 54% |

### SAS @ DAL
Out: Sergio de Larrea (DAL), Dereck Lively II (DAL), Tobias Harris (SAS)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.8–108.8 | SAS 74% | 1.35 / 3.87 | DAL +9.5 | 226.5 | DAL +8.5 covers 48%; o224.5 54% |
| Expected (weighted by chance each plays) | 118.0–109.2 | SAS 74% | 1.36 / 3.78 | DAL +8.5 | 227.5 | DAL +8.5 covers 50%; o224.5 55% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Marcus Sasser (DAL) | Doubtful | 20% | 8.6 | 3.0 | 0.8 | 1.0 | 0.3 | 0.3 | 0.1 | 0.4 | 4.8 | small |
| Caleb Martin (DAL) | Doubtful | 20% | 17.4 | 4.8 | 2.8 | 1.8 | 0.5 | 0.8 | 0.2 | 0.6 | 9.4 | small |
| Tobi Lawal (DAL) | Questionable | 55% | 6.7 | 2.5 | 1.4 | 0.4 | 0.2 | 0.2 | 0.1 | 0.2 | 4.4 | small |

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Victor Wembanyama | 99% | 29.4<br><sub>35,35,31,-,35</sub> | 28.1<br><sub>44,25,40,-,34</sub> | 30.5 · –<br><sub>o 45% · u 55%</sub> | 12.1<br><sub>16,16,10,-,11</sub> | 12.5<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>3,2,3,-,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>3,2,1,-,3</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.2 | 3.6 | 2.3 | 43.3 |
| Stephon Castle | 99% | 29.3<br><sub>34,36,31,36,-</sub> | 16.7<br><sub>20,26,17,27,-</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>6,4,4,11,-</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 7.2<br><sub>9,9,9,8,-</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>2,4,3,5,-</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.0 | 0.3 | 2.7 | 29.2 |
| Devin Vassell | 99% | 28.0<br><sub>38,35,23,36,32</sub> | 11.5<br><sub>18,5,8,17,17</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>3,5,2,4,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.8<br><sub>1,3,3,9,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>3,1,2,5,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.4 | 0.8 | 18.1 |
| De'Aaron Fox | 99% | 27.4<br><sub>-,30,26,34,33</sub> | 12.6<br><sub>-,12,2,17,19</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>-,5,0,4,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>-,2,3,5,5</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.1<br><sub>-,0,0,1,2</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.0 | 0.3 | 1.9 | 21.5 |
| Dylan Harper | 99% | 27.3<br><sub>-,24,27,-,30</sub> | 15.9<br><sub>-,14,21,-,31</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>-,4,5,-,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 4.1<br><sub>-,3,6,-,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.1<br><sub>-,0,3,-,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.9 | 0.3 | 1.7 | 25.0 |
| Julian Champagnie | 99% | 26.0<br><sub>37,31,30,35,28</sub> | 10.8<br><sub>11,7,14,27,0</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>4,4,10,5,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>1,3,0,4,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>1,1,2,7,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.5 | 0.8 | 17.3 |
| Keldon Johnson | 99% | 19.7<br><sub>33,19,21,21,18</sub> | 7.7<br><sub>3,3,9,16,2</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>12,4,2,4,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>2,0,1,2,2</sub> |  | 0.6<br><sub>0,1,1,2,0</sub> |  | 0.6 | 0.1 | 1.0 | 13.9 |
| Carter Bryant | 98% | 15.9<br><sub>14,14,25,23,26</sub> | 5.5<br><sub>2,3,9,12,5</sub> |  | 3.4<br><sub>6,3,8,5,7</sub> |  | 1.2<br><sub>1,0,3,1,2</sub> |  | 0.8<br><sub>0,1,3,3,1</sub> |  | 0.4 | 0.4 | 0.7 | 10.1 |
| Luke Kornet | 99% | 13.8<br><sub>13,13,11,23,13</sub> | 3.8<br><sub>4,4,0,5,4</sub> |  | 4.2<br><sub>5,2,1,3,3</sub> |  | 1.2<br><sub>3,1,3,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 0.4 | 9.2 |
| Harrison Barnes | 98% | 12.0<br><sub>15,3,5,12,13</sub> | 4.4<br><sub>5,0,6,4,4</sub> |  | 1.4<br><sub>0,0,0,3,0</sub> |  | 0.9<br><sub>1,0,1,1,1</sub> |  | 0.5<br><sub>1,0,2,1,0</sub> |  | 0.3 | 0.1 | 0.4 | 6.7 |
| Jordan McLaughlin | 86% | 9.3<br><sub>15,-,5,8,12</sub> | 2.8<br><sub>4,-,0,0,4</sub> |  | 1.3<br><sub>2,-,1,1,0</sub> |  | 1.5<br><sub>0,-,2,0,1</sub> |  | 0.2<br><sub>0,-,0,0,0</sub> |  | 0.5 | 0.1 | 0.5 | 5.6 |
| Tarris Reed Jr. | 52% | 6.7<br><sub>-,-,6,9,-</sub> | 2.1<br><sub>-,-,0,0,-</sub> |  | 2.9<br><sub>-,-,1,3,-</sub> |  | 0.4<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.3 | 0.5 | 5.4 |
| Maliq Brown | 58% | 6.4<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 1.9 |
| Ja'Kobi Gillespie | 58% | 5.7<br><sub>7,-,-,3,-</sub> | 2.2<br><sub>0,-,-,0,-</sub> |  | 0.8<br><sub>1,-,-,0,-</sub> |  | 0.7<br><sub>0,-,-,0,-</sub> |  | 0.2<br><sub>0,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.7 |
| David Jones Garcia | 52% | 5.7<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.4 |

</details>

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg | 99% | 36.3<br><sub>31,31,42,31,40</sub> | 24.5<br><sub>28,24,34,17,28</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 7.2<br><sub>3,6,7,7,8</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 6.8<br><sub>4,12,8,5,10</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>3,1,1,2,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.6 | 0.9 | 2.8 | 38.5 |
| Kyrie Irving | 99% | 34.6<br><sub>27,34,-,29,37</sub> | 20.5<br><sub>16,11,-,15,15</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>1,5,-,2,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 4.7<br><sub>8,6,-,4,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>4,1,-,1,0</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.4 | 1.9 | 29.7 |
| P.J. Washington | 99% | 32.5<br><sub>-,25,25,21,44</sub> | 13.8<br><sub>-,14,7,11,19</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 7.1<br><sub>-,6,6,7,8</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>-,0,1,2,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>-,1,1,1,4</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.8 | 1.3 | 22.6 |
| Daniel Gafford | 99% | 26.8<br><sub>28,27,21,18,33</sub> | 10.1<br><sub>10,13,8,2,5</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 7.3<br><sub>4,6,8,1,8</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>4,3,1,3,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.4 | 1.1 | 19.3 |
| Naji Marshall | 98% | 24.5<br><sub>25,22,31,20,19</sub> | 11.4<br><sub>6,14,14,9,4</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>0,1,2,1,5</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 3.0<br><sub>4,2,5,0,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.9<br><sub>1,1,2,0,0</sub> |  | 1.0 | 0.1 | 1.3 | 17.8 |
| Zaccharie Risacher | 98% | 24.2<br><sub>28,21,31,25,22</sub> | 8.1<br><sub>15,12,10,3,6</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>8,6,6,2,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>2,1,1,1,0</sub> |  | 0.9<br><sub>0,1,1,1,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.8 | 0.6 | 0.9 | 14.0 |
| Morez Johnson Jr. | 99% | 17.8<br><sub>20,19,26,23,15</sub> | 6.2<br><sub>7,9,4,8,10</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>6,10,4,4,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>2,1,4,2,1</sub> |  | 0.3<br><sub>1,1,0,0,0</sub> |  | 0.5 | 0.2 | 0.9 | 11.6 |
| Max Christie | 99% | 17.1<br><sub>16,4,20,22,16</sub> | 6.0<br><sub>3,2,16,17,7</sub> | 5.5 · –<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>2,1,3,4,0</sub> |  | 1.0<br><sub>0,0,2,1,0</sub> |  | 0.9<br><sub>1,0,2,5,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.4 | 0.3 | 0.6 | 9.2 |
| Walter Clayton Jr. | 98% | 16.1<br><sub>21,14,18,18,12</sub> | 5.5<br><sub>9,5,9,2,2</sub> |  | 2.2<br><sub>0,2,0,2,2</sub> |  | 2.4<br><sub>3,2,3,4,1</sub> |  | 0.7<br><sub>2,1,1,0,0</sub> |  | 0.5 | 0.1 | 1.1 | 10.2 |
| Santi Aldama | 98% | 12.7<br><sub>16,10,12,22,2</sub> | 5.4<br><sub>9,3,6,17,0</sub> |  | 2.9<br><sub>4,1,3,4,0</sub> |  | 0.9<br><sub>1,0,2,0,0</sub> |  | 0.5<br><sub>1,1,0,1,0</sub> |  | 0.4 | 0.3 | 0.6 | 9.2 |
| Moussa Cisse | 52% | 6.6<br><sub>-,2,-,5,-</sub> | 2.1<br><sub>-,0,-,0,-</sub> |  | 2.4<br><sub>-,0,-,0,-</sub> |  | 0.2<br><sub>-,0,-,0,-</sub> |  | 0.0<br><sub>-,0,-,0,-</sub> |  | 0.2 | 0.4 | 0.3 | 4.8 |
| Jett Howard | 48% | 6.3<br><sub>-,-,-,5,-</sub> | 2.7<br><sub>-,-,-,0,-</sub> |  | 0.8<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-04/`._
