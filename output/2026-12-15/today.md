# NBA model · Tue 15 Dec 2026 (US date)

Updated **Tue 15 Dec, 08:49 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-15/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Victor Wembanyama PTS over 54.5 (55+) | SAS @ CLE | draftkings | 27.00 | 22.78 | 13.49 | 7.4% | 3.5% | 4.4% | +18.6% | +100.1% | 0.2% |
| Victor Wembanyama PA over 59.5 (60+) | SAS @ CLE | draftkings | 26.00 | 22.37 | 13.70 | 7.3% | 3.6% | 4.5% | +16.2% | +89.8% | 0.2% |
| Victor Wembanyama PTS over 49.5 (50+) | SAS @ CLE | draftkings | 14.60 | 12.67 | 7.88 | 12.7% | 6.4% | 7.9% | +15.1% | +85.3% | 0.3% |
| Victor Wembanyama PRA over 69.5 (70+) | SAS @ CLE | draftkings | 14.20 | 12.99 | 8.85 | 11.3% | 6.6% | 7.7% | +9.3% | +60.5% | 0.2% |
| Stephon Castle PTS over 34.5 (35+) | SAS @ CLE | draftkings | 25.00 | 23.58 | 17.09 | 5.9% | 3.7% | 4.2% | +5.9% | +46.3% | 0.1% |
| Sidy Cissoko AST over 5.5 (6+) | DEN @ POR | draftkings | 24.00 | 22.83 | 16.78 | 6.0% | 3.9% | 4.4% | +5.1% | +43.0% | 0.1% |
| Sidy Cissoko REB over 7.5 (8+) | DEN @ POR | draftkings | 18.20 | 17.33 | 12.78 | 7.8% | 5.1% | 5.8% | +5.0% | +42.4% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Scoot Henderson AST over 3.5 (4+) | DEN @ POR | draftkings | 3.32 | Damian Lillard | 54.3% | 39.9% | +8.2% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| SAS @ CLE | Wed 16 Dec 12:00 | 116.2–111.1 | SAS 64% | 1.56 / 2.77 | CLE +5.5 | 227.5 | CLE +4.5 covers 48%; o225.5 53% |
| DEN @ POR | Wed 16 Dec 15:00 | 115.4–113.2 | DEN 56% | 1.78 / 2.29 | POR +2.5 | 228.5 | POR +1.5 covers 47%; o232.5 41% |

### SAS @ CLE
Out: Nae'Qwan Tomlin (CLE), De'Aaron Fox (SAS), Keldon Johnson (SAS), Luke Kornet (SAS)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 116.2–111.1 | SAS 64% | 1.56 / 2.77 | CLE +5.5 | 227.5 | CLE +4.5 covers 48%; o225.5 53% |
| Expected (weighted by chance each plays) | 116.8–111.0 | SAS 65% | 1.53 / 2.89 | CLE +5.5 | 227.5 | CLE +4.5 covers 46%; o225.5 54% |
| if Dylan Harper plays | 117.5–111.1 | SAS 67% | 1.49 / 3.05 | CLE +6.5 | 228.5 | CLE +4.5 covers 44%; o225.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dylan Harper (SAS) | Questionable | 55% | 29.7 | 16.5 | 4.8 | 4.4 | 1.0 | 0.9 | 0.3 | 1.9 | 25.8 | full tables below |

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle | 99% | 36.2<br><sub>-,34,32,36,40</sub> | 21.6<br><sub>-,14,20,15,17</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 6.1<br><sub>-,9,4,5,6</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 8.0<br><sub>-,4,4,5,6</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>-,3,2,3,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.3 | 0.4 | 3.3 | 35.6 |
| Victor Wembanyama | 99% | 36.1<br><sub>35,36,35,39,39</sub> | 35.5<br><sub>34,40,35,30,46</sub> | 32.5 · –<br><sub>o 50% · u 50%</sub> | 12.4<br><sub>11,6,14,14,15</sub> | 12.5<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>5,2,1,1,8</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>3,3,4,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.5 | 3.0 | 3.2 | 52.2 |
| Devin Vassell | 99% | 35.5<br><sub>32,32,35,32,38</sub> | 15.1<br><sub>17,7,16,13,12</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>3,2,3,6,5</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 3.6<br><sub>3,2,5,3,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.5<br><sub>2,1,3,3,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.6 | 0.5 | 1.2 | 23.4 |
| Julian Champagnie | 99% | 32.7<br><sub>28,21,32,30,30</sub> | 12.2<br><sub>0,6,6,5,2</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>5,2,7,5,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>2,2,2,3,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>0,2,2,1,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.6 | 1.0 | 19.5 |
| Carter Bryant | 98% | 26.9<br><sub>26,14,17,22,31</sub> | 8.4<br><sub>5,0,0,7,6</sub> |  | 4.7<br><sub>7,0,2,3,6</sub> |  | 1.5<br><sub>2,0,1,0,2</sub> |  | 1.4<br><sub>1,0,0,1,1</sub> |  | 0.7 | 0.6 | 0.9 | 14.6 |
| Tobias Harris | 96% | 20.9<br><sub>-,-,-,-,15</sub> | 9.9<br><sub>-,-,-,-,6</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>-,-,-,-,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,1</sub> | 0.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.4 | 0.9 | 15.4 |
| Harrison Barnes | 88% | 19.1<br><sub>13,-,11,14,19</sub> | 6.6<br><sub>4,-,0,0,4</sub> |  | 2.2<br><sub>0,-,2,2,2</sub> |  | 1.1<br><sub>1,-,3,0,1</sub> |  | 0.8<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.1 | 0.5 | 9.9 |
| Ja'Kobi Gillespie | 58% | 17.2<br><sub>-,-,-,-,24</sub> | 4.9<br><sub>-,-,-,-,17</sub> |  | 2.0<br><sub>-,-,-,-,1</sub> |  | 1.4<br><sub>-,-,-,-,2</sub> |  | 0.8<br><sub>-,-,-,-,5</sub> |  | 1.0 | 0.2 | 0.5 | 8.3 |
| Jordan McLaughlin | 83% | 16.8<br><sub>12,-,11,6,15</sub> | 4.8<br><sub>4,-,8,0,1</sub> |  | 2.2<br><sub>0,-,1,1,2</sub> |  | 2.0<br><sub>1,-,0,0,3</sub> |  | 0.5<br><sub>0,-,2,0,0</sub> |  | 1.0 | 0.2 | 0.6 | 9.0 |
| Tarris Reed Jr. | 67% | 11.6<br><sub>-,-,11,9,3</sub> | 3.0<br><sub>-,-,0,0,0</sub> |  | 4.2<br><sub>-,-,6,2,1</sub> |  | 0.6<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.4 | 0.6 | 7.8 |
| Maliq Brown | 52% | 8.6<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.3 | 2.0 |
| David Jones Garcia | 48% | 8.1<br><sub>-,-,1,-,-</sub> | 2.9<br><sub>-,-,0,-,-</sub> |  | 1.4<br><sub>-,-,2,-,-</sub> |  | 1.0<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 5.3 |

</details>

<details><summary>CLE players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell | 99% | 34.0<br><sub>36,36,37,29,37</sub> | 24.2<br><sub>27,22,31,20,38</sub> | 24.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>1,6,5,5,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>3,4,8,3,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>1,2,4,2,6</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.4 | 0.3 | 2.6 | 33.5 |
| James Harden | 99% | 33.5<br><sub>-,32,35,26,37</sub> | 18.0<br><sub>-,19,12,20,16</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>-,5,5,5,3</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>-,9,5,4,9</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>-,4,4,2,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.4 | 3.0 | 29.2 |
| Evan Mobley | 98% | 30.7<br><sub>-,-,-,25,36</sub> | 15.8<br><sub>-,-,-,2,25</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 7.7<br><sub>-,-,-,6,10</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>-,-,-,1,4</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>-,-,-,0,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.8 | 1.1 | 1.5 | 26.8 |
| Jarrett Allen | 96% | 26.1<br><sub>32,32,32,24,24</sub> | 11.8<br><sub>9,22,14,7,4</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 7.5<br><sub>12,12,9,4,3</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>3,1,4,1,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.8 | 1.1 | 20.9 |
| Peyton Watson | 96% | 25.5<br><sub>28,28,31,22,31</sub> | 10.3<br><sub>17,18,18,2,7</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>2,4,4,4,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>3,2,0,1,4</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.2<br><sub>1,1,4,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.8 | 0.9 | 1.3 | 16.4 |
| Sam Merrill | 99% | 21.0<br><sub>29,23,26,18,28</sub> | 7.0<br><sub>20,14,5,4,6</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>5,3,0,1,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>3,2,5,1,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.2<br><sub>6,2,1,0,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.7 | 0.1 | 0.5 | 10.9 |
| Jaylon Tyson | 76% | 19.4<br><sub>31,28,24,29,-</sub> | 7.0<br><sub>10,4,3,10,-</sub> |  | 3.2<br><sub>6,5,1,3,-</sub> |  | 1.6<br><sub>2,3,0,2,-</sub> |  | 0.9<br><sub>2,0,1,2,-</sub> |  | 0.5 | 0.2 | 1.0 | 11.8 |
| Meleek Thomas | 98% | 17.8<br><sub>26,16,-,-,21</sub> | 8.0<br><sub>11,5,-,-,6</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>2,2,-,-,3</sub> |  | 1.5<br><sub>4,0,-,-,2</sub> |  | 1.1<br><sub>3,1,-,-,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.1 | 0.8 | 11.6 |
| Tyrese Proctor | 98% | 11.6<br><sub>19,21,20,27,6</sub> | 4.1<br><sub>2,2,8,6,0</sub> |  | 1.4<br><sub>1,1,2,4,0</sub> |  | 1.2<br><sub>3,2,1,1,0</sub> |  | 0.4<br><sub>0,0,1,0,0</sub> |  | 0.4 | 0.1 | 0.5 | 6.8 |
| Norchad Omier | 72% | 11.4<br><sub>-,-,-,17,15</sub> | 3.8<br><sub>-,-,-,8,2</sub> |  | 3.6<br><sub>-,-,-,9,5</sub> |  | 1.1<br><sub>-,-,-,1,2</sub> |  | 0.2<br><sub>-,-,-,1,0</sub> |  | 0.4 | 0.2 | 0.4 | 8.6 |
| Thomas Bryant | 63% | 8.3<br><sub>16,16,16,-,-</sub> | 4.1<br><sub>4,7,6,-,-</sub> |  | 2.4<br><sub>7,6,3,-,-</sub> |  | 0.4<br><sub>0,0,0,-,-</sub> |  | 0.4<br><sub>0,1,1,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 6.8 |
| Mario Hezonja | 67% | 8.1<br><sub>15,-,11,15,-</sub> | 3.5<br><sub>7,-,7,4,-</sub> |  | 2.1<br><sub>4,-,2,5,-</sub> |  | 0.7<br><sub>2,-,0,1,-</sub> |  | 0.3<br><sub>1,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 6.3 |
| Craig Porter Jr. | 58% | 6.4<br><sub>8,3,1,-,-</sub> | 1.7<br><sub>0,0,0,-,-</sub> |  | 1.2<br><sub>2,1,0,-,-</sub> |  | 1.0<br><sub>0,1,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 4.0 |
| Zack Austin | 76% | 6.3<br><sub>-,3,4,9,5</sub> | 2.9<br><sub>-,3,0,6,2</sub> |  | 0.2<br><sub>-,0,0,0,0</sub> |  | 0.5<br><sub>-,0,1,0,0</sub> |  | 0.2<br><sub>-,1,0,1,0</sub> |  | 0.2 | 0.2 | 0.2 | 3.5 |

</details>

<details><summary>if Dylan Harper plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell (CLE) | 99% | 34.1<br><sub>36,36,37,29,37</sub> | 24.3<br><sub>27,22,31,20,38</sub> | 24.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>1,6,5,5,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>3,4,8,3,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>1,2,4,2,6</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.4 | 0.3 | 2.6 | 33.5 |
| James Harden (CLE) | 99% | 33.5<br><sub>-,32,35,26,37</sub> | 18.0<br><sub>-,19,12,20,16</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>-,5,5,5,3</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>-,9,5,4,9</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>-,4,4,2,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.4 | 3.0 | 29.1 |
| Evan Mobley (CLE) | 98% | 30.7<br><sub>-,-,-,25,36</sub> | 15.8<br><sub>-,-,-,2,25</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 7.7<br><sub>-,-,-,6,10</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>-,-,-,1,4</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>-,-,-,0,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.8 | 1.1 | 1.5 | 26.8 |
| Jarrett Allen (CLE) | 96% | 26.1<br><sub>32,32,32,24,24</sub> | 11.8<br><sub>9,22,14,7,4</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 7.6<br><sub>12,12,9,4,3</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>3,1,4,1,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.8 | 1.1 | 21.0 |
| Peyton Watson (CLE) | 96% | 25.5<br><sub>28,28,31,22,31</sub> | 10.3<br><sub>17,18,18,2,7</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>2,4,4,4,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>3,2,0,1,4</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.2<br><sub>1,1,4,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.8 | 0.9 | 1.3 | 16.4 |
| Sam Merrill (CLE) | 99% | 20.9<br><sub>29,23,26,18,28</sub> | 7.0<br><sub>20,14,5,4,6</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>5,3,0,1,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>3,2,5,1,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.2<br><sub>6,2,1,0,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.7 | 0.1 | 0.5 | 10.9 |
| Jaylon Tyson (CLE) | 76% | 19.3<br><sub>31,28,24,29,-</sub> | 6.9<br><sub>10,4,3,10,-</sub> |  | 3.2<br><sub>6,5,1,3,-</sub> |  | 1.7<br><sub>2,3,0,2,-</sub> |  | 0.9<br><sub>2,0,1,2,-</sub> |  | 0.5 | 0.2 | 1.0 | 11.7 |
| Meleek Thomas (CLE) | 98% | 17.9<br><sub>26,16,-,-,21</sub> | 8.0<br><sub>11,5,-,-,6</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>2,2,-,-,3</sub> |  | 1.5<br><sub>4,0,-,-,2</sub> |  | 1.1<br><sub>3,1,-,-,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.1 | 0.7 | 11.5 |
| Tyrese Proctor (CLE) | 98% | 11.6<br><sub>19,21,20,27,6</sub> | 4.1<br><sub>2,2,8,6,0</sub> |  | 1.4<br><sub>1,1,2,4,0</sub> |  | 1.2<br><sub>3,2,1,1,0</sub> |  | 0.4<br><sub>0,0,1,0,0</sub> |  | 0.4 | 0.1 | 0.5 | 6.8 |
| Norchad Omier (CLE) | 72% | 11.4<br><sub>-,-,-,17,15</sub> | 3.8<br><sub>-,-,-,8,2</sub> |  | 3.6<br><sub>-,-,-,9,5</sub> |  | 1.1<br><sub>-,-,-,1,2</sub> |  | 0.2<br><sub>-,-,-,1,0</sub> |  | 0.4 | 0.2 | 0.4 | 8.5 |
| Thomas Bryant (CLE) | 63% | 8.3<br><sub>16,16,16,-,-</sub> | 4.1<br><sub>4,7,6,-,-</sub> |  | 2.4<br><sub>7,6,3,-,-</sub> |  | 0.4<br><sub>0,0,0,-,-</sub> |  | 0.4<br><sub>0,1,1,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 6.8 |
| Mario Hezonja (CLE) | 67% | 8.2<br><sub>15,-,11,15,-</sub> | 3.5<br><sub>7,-,7,4,-</sub> |  | 2.2<br><sub>4,-,2,5,-</sub> |  | 0.7<br><sub>2,-,0,1,-</sub> |  | 0.3<br><sub>1,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 6.4 |
| Craig Porter Jr. (CLE) | 58% | 6.4<br><sub>8,3,1,-,-</sub> | 1.7<br><sub>0,0,0,-,-</sub> |  | 1.2<br><sub>2,1,0,-,-</sub> |  | 1.1<br><sub>0,1,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 4.0 |
| Zack Austin (CLE) | 76% | 6.3<br><sub>-,3,4,9,5</sub> | 2.9<br><sub>-,3,0,6,2</sub> |  | 0.2<br><sub>-,0,0,0,0</sub> |  | 0.5<br><sub>-,0,1,0,0</sub> |  | 0.2<br><sub>-,1,0,1,0</sub> |  | 0.2 | 0.2 | 0.2 | 3.5 |
| Victor Wembanyama (SAS) | 99% | 35.7<br><sub>35,36,35,39,39</sub> | 33.4<br><sub>34,40,35,30,46</sub> | 32.5 · –<br><sub>o 50% · u 50%</sub> | 12.6<br><sub>11,6,14,14,15</sub> | 12.5<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>5,2,1,1,8</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>3,3,4,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.4 | 3.1 | 2.8 | 49.8 |
| Stephon Castle (SAS) | 99% | 35.1<br><sub>-,34,32,36,40</sub> | 19.4<br><sub>-,14,20,15,17</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 5.8<br><sub>-,9,4,5,6</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 7.3<br><sub>-,4,4,5,6</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>-,3,2,3,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2 | 0.4 | 3.1 | 32.4 |
| Devin Vassell (SAS) | 99% | 34.1<br><sub>32,32,35,32,38</sub> | 13.1<br><sub>17,7,16,13,12</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>3,2,3,6,5</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 3.4<br><sub>3,2,5,3,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.1<br><sub>2,1,3,3,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.5 | 0.6 | 1.0 | 21.0 |
| Julian Champagnie (SAS) | 99% | 30.3<br><sub>28,21,32,30,30</sub> | 10.8<br><sub>0,6,6,5,2</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>5,2,7,5,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>2,2,2,3,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>0,2,2,1,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.5 | 0.8 | 17.4 |
| Dylan Harper (SAS) | 100% | 29.7<br><sub>30,36,8,32,-</sub> | 16.5<br><sub>31,31,5,11,-</sub> | 17.5 · – | 4.8<br><sub>4,3,1,4,-</sub> | 4.5 | 4.4<br><sub>4,4,0,7,-</sub> | 4.5 | 1.0<br><sub>0,2,0,0,-</sub> | 0.5 | 0.9 | 0.3 | 1.9 | 25.8 |
| Carter Bryant (SAS) | 98% | 22.9<br><sub>26,14,17,22,31</sub> | 6.7<br><sub>5,0,0,7,6</sub> |  | 3.9<br><sub>7,0,2,3,6</sub> |  | 1.3<br><sub>2,0,1,0,2</sub> |  | 1.0<br><sub>1,0,0,1,1</sub> |  | 0.6 | 0.6 | 0.8 | 11.9 |
| Tobias Harris (SAS) | 96% | 18.6<br><sub>-,-,-,-,15</sub> | 7.9<br><sub>-,-,-,-,6</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>-,-,-,-,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.2<br><sub>-,-,-,-,1</sub> |  | 0.6<br><sub>-,-,-,-,1</sub> | 0.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.4 | 0.8 | 12.9 |
| Harrison Barnes (SAS) | 88% | 16.0<br><sub>13,-,11,14,19</sub> | 5.2<br><sub>4,-,0,0,4</sub> |  | 1.8<br><sub>0,-,2,2,2</sub> |  | 1.0<br><sub>1,-,3,0,1</sub> |  | 0.6<br><sub>0,-,0,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 8.0 |
| Ja'Kobi Gillespie (SAS) | 58% | 14.6<br><sub>-,-,-,-,24</sub> | 4.4<br><sub>-,-,-,-,17</sub> |  | 1.7<br><sub>-,-,-,-,1</sub> |  | 1.3<br><sub>-,-,-,-,2</sub> |  | 0.6<br><sub>-,-,-,-,5</sub> |  | 0.8 | 0.2 | 0.4 | 7.4 |
| Jordan McLaughlin (SAS) | 83% | 14.0<br><sub>12,-,11,6,15</sub> | 4.0<br><sub>4,-,8,0,1</sub> |  | 1.8<br><sub>0,-,1,1,2</sub> |  | 1.7<br><sub>1,-,0,0,3</sub> |  | 0.4<br><sub>0,-,2,0,0</sub> |  | 0.8 | 0.1 | 0.5 | 7.5 |
| Tarris Reed Jr. (SAS) | 67% | 8.4<br><sub>-,-,11,9,3</sub> | 2.1<br><sub>-,-,0,0,0</sub> |  | 3.0<br><sub>-,-,6,2,1</sub> |  | 0.4<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 5.5 |
| Maliq Brown (SAS) | 52% | 6.9<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 1.9 |
| David Jones Garcia (SAS) | 48% | 6.5<br><sub>-,-,1,-,-</sub> | 2.5<br><sub>-,-,0,-,-</sub> |  | 1.2<br><sub>-,-,2,-,-</sub> |  | 0.9<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.6 |

</details>


### DEN @ POR
Out: Jrue Holiday (POR), Vit Krejci (POR), Shaedon Sharpe (POR), Bryce Hopkins (DEN), Spencer Jones (DEN), Cam Whitmore (DEN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 115.4–113.2 | DEN 56% | 1.78 / 2.29 | POR +2.5 | 228.5 | POR +1.5 covers 47%; o232.5 41% |
| Expected (weighted by chance each plays) | 115.4–114.3 | DEN 53% | 1.89 / 2.13 | POR +1.5 | 229.5 | POR +1.5 covers 50%; o232.5 44% |
| if Damian Lillard plays | 115.1–115.5 | DEN 49% | 2.04 / 1.96 | POR +0.5 | 230.5 | POR +1.5 covers 54%; o232.5 46% |
| if Toumani Camara plays | 115.5–114.2 | DEN 54% | 1.85 / 2.17 | POR +1.5 | 229.5 | POR +1.5 covers 49%; o232.5 44% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Damian Lillard (POR) | Doubtful | 20% | 29.9 | 18.9 | 3.4 | 4.5 | 2.5 | 0.9 | 0.2 | 2.0 | 26.8 | full tables below |
| Toumani Camara (POR) | Questionable | 55% | 34.9 | 15.4 | 5.1 | 2.3 | 2.6 | 1.1 | 0.6 | 1.4 | 22.8 | full tables below |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic | 99% | 36.6<br><sub>36,39,35,32,30</sub> | 25.2<br><sub>28,18,30,18,19</sub> | 24.5 · –<br><sub>o 51% · u 49%</sub> | 11.1<br><sub>18,13,13,4,5</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 9.2<br><sub>5,11,10,7,10</sub> | 8.5<br><sub>o 55% · u 45%</sub> | 1.5<br><sub>2,1,2,2,0</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.8 | 0.8 | 3.4 | 45.6 |
| Jamal Murray | 99% | 36.5<br><sub>-,36,31,37,32</sub> | 23.9<br><sub>-,39,15,17,31</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>-,3,3,2,5</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.0<br><sub>-,3,6,7,4</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.7<br><sub>-,7,1,1,5</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.7 | 2.3 | 33.1 |
| Christian Braun | 99% | 32.8<br><sub>-,34,34,30,29</sub> | 11.7<br><sub>-,7,7,10,19</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>-,5,2,4,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>-,2,2,4,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>-,0,1,1,3</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.4 | 1.0 | 18.5 |
| Aaron Gordon | 99% | 28.9<br><sub>-,21,31,18,26</sub> | 11.1<br><sub>-,3,9,2,5</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>-,2,7,3,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>-,2,4,5,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>-,1,1,0,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.8 | 0.5 | 1.1 | 18.6 |
| Cameron Johnson | 99% | 28.5<br><sub>36,31,18,21,23</sub> | 11.9<br><sub>18,11,3,13,13</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>3,3,3,1,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.4<br><sub>1,3,2,0,8</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.7<br><sub>1,3,1,3,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.1 | 0.3 | 1.1 | 17.8 |
| DeMar DeRozan | 98% | 21.5<br><sub>-,10,30,23,21</sub> | 10.3<br><sub>-,6,19,15,9</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>-,0,5,2,1</sub> |  | 2.3<br><sub>-,0,2,3,4</sub> |  | 0.2<br><sub>-,0,0,0,0</sub> |  | 0.7 | 0.2 | 1.1 | 14.6 |
| Trevon Brazile | 99% | 18.2<br><sub>28,16,17,20,22</sub> | 5.6<br><sub>7,5,5,15,9</sub> |  | 4.1<br><sub>11,2,2,1,4</sub> |  | 0.6<br><sub>0,0,0,0,2</sub> |  | 0.6<br><sub>1,1,1,1,2</sub> |  | 0.6 | 0.6 | 0.6 | 10.3 |
| Julian Strawther | 88% | 15.7<br><sub>28,17,14,23,16</sub> | 7.4<br><sub>16,4,7,17,17</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>1,4,6,5,5</sub> | 3.5<br><sub>o 37% · u 63%</sub> | 1.1<br><sub>4,1,2,2,1</sub> |  | 0.9<br><sub>4,0,2,3,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.5 | 0.1 | 0.7 | 10.7 |
| Marvin Bagley III | 99% | 14.8<br><sub>27,8,13,12,15</sub> | 7.0<br><sub>5,2,9,5,8</sub> |  | 4.2<br><sub>7,2,4,3,2</sub> |  | 0.7<br><sub>1,1,0,0,0</sub> |  | 0.4<br><sub>0,0,1,1,0</sub> |  | 0.4 | 0.5 | 0.7 | 11.8 |
| Ryan Nembhard | 86% | 13.6<br><sub>35,15,17,11,16</sub> | 4.2<br><sub>9,4,11,0,5</sub> |  | 1.1<br><sub>3,1,1,2,0</sub> |  | 2.2<br><sub>8,2,3,2,3</sub> |  | 0.3<br><sub>0,0,1,0,1</sub> |  | 0.5 | 0.1 | 1.0 | 7.6 |
| Tyus Jones | 64% | 7.3<br><sub>11,-,-,4,3</sub> | 1.7<br><sub>2,-,-,0,0</sub> |  | 0.6<br><sub>0,-,-,0,0</sub> |  | 1.1<br><sub>3,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.5 |
| Zeke Nnaji | 63% | 6.9<br><sub>3,4,-,4,3</sub> | 2.4<br><sub>0,2,-,3,2</sub> |  | 1.5<br><sub>0,1,-,0,0</sub> |  | 0.3<br><sub>1,0,-,0,0</sub> |  | 0.1<br><sub>0,0,-,0,0</sub> |  | 0.3 | 0.3 | 0.3 | 4.2 |
| Alpha Diallo | 63% | 6.6<br><sub>9,9,-,4,3</sub> | 2.2<br><sub>2,2,-,2,0</sub> |  | 1.0<br><sub>0,2,-,1,1</sub> |  | 0.4<br><sub>0,1,-,0,0</sub> |  | 0.1<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.2 | 0.3 | 3.6 |

</details>

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija | 93% | 36.3<br><sub>35,33,39,33,35</sub> | 28.2<br><sub>20,27,23,27,25</sub> | 25.5 · –<br><sub>o 50% · u 50%</sub> | 7.8<br><sub>15,8,9,9,8</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 7.7<br><sub>7,10,5,4,11</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>0,3,4,3,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.6 | 4.1 | 43.7 |
| Ja Morant | 84% | 34.7<br><sub>29,26,33,32,39</sub> | 23.6<br><sub>12,14,26,12,20</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>4,1,3,3,1</sub> | 2.5<br><sub>o 62% · u 38%</sub> | 7.8<br><sub>3,4,1,0,7</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>1,2,4,0,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.1 | 0.3 | 3.6 | 35.3 |
| Scoot Henderson | 99% | 32.4<br><sub>28,33,34,21,25</sub> | 17.7<br><sub>11,26,15,9,19</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>3,3,3,3,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>2,2,3,3,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>0,4,3,1,5</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.3 | 2.3 | 25.1 |
| Sidy Cissoko | 99% | 31.6<br><sub>25,28,21,27,29</sub> | 9.7<br><sub>4,2,2,14,3</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>3,4,4,2,7</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>1,2,3,3,5</sub> |  | 1.4<br><sub>0,0,0,4,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.5 | 1.2 | 16.8 |
| Donovan Clingan | 99% | 31.4<br><sub>35,31,28,27,31</sub> | 13.9<br><sub>17,13,12,6,10</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 12.9<br><sub>13,14,6,10,12</sub> | 11.5<br><sub>o 55% · u 45%</sub> | 2.9<br><sub>3,1,2,3,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1<br><sub>0,0,2,0,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.6 | 1.8 | 1.4 | 29.8 |
| Jayson Kent | 83% | 22.0<br><sub>-,6,7,8,26</sub> | 7.9<br><sub>-,3,0,3,14</sub> |  | 3.0<br><sub>-,2,0,1,4</sub> |  | 0.6<br><sub>-,0,0,0,0</sub> |  | 1.4<br><sub>-,1,0,1,4</sub> |  | 0.7 | 0.1 | 0.8 | 11.5 |
| Robert Williams III | 88% | 19.8<br><sub>-,-,17,19,13</sub> | 6.6<br><sub>-,-,0,3,0</sub> |  | 7.7<br><sub>-,-,10,10,2</sub> |  | 1.4<br><sub>-,-,1,0,1</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.6 | 1.2 | 0.8 | 15.7 |
| Chris Youngblood | 72% | 15.0<br><sub>-,8,8,14,-</sub> | 5.9<br><sub>-,0,5,0,-</sub> |  | 1.8<br><sub>-,2,0,2,-</sub> |  | 0.9<br><sub>-,0,0,0,-</sub> |  | 0.9<br><sub>-,0,1,0,-</sub> |  | 0.4 | 0.2 | 0.6 | 8.6 |
| Micah Potter | 88% | 13.5<br><sub>12,16,10,16,5</sub> | 5.1<br><sub>0,3,0,2,3</sub> |  | 3.8<br><sub>4,5,2,5,1</sub> |  | 1.0<br><sub>0,3,1,2,0</sub> |  | 0.6<br><sub>0,0,0,0,1</sub> |  | 0.3 | 0.2 | 0.5 | 9.9 |
| Yang Hansen | 58% | 10.2<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.7 | 6.8 |
| Branden Carlson | 64% | 9.9<br><sub>9,-,2,5,-</sub> | 2.8<br><sub>4,-,0,0,-</sub> |  | 2.5<br><sub>2,-,1,2,-</sub> |  | 0.5<br><sub>0,-,0,1,-</sub> |  | 0.2<br><sub>0,-,0,0,-</sub> |  | 0.3 | 0.4 | 0.5 | 5.8 |
| John Tonje | 63% | 8.8<br><sub>-,-,2,5,-</sub> | 2.8<br><sub>-,-,0,2,-</sub> |  | 1.7<br><sub>-,-,0,1,-</sub> |  | 0.7<br><sub>-,-,0,0,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.2 | 0.5 | 5.2 |

</details>

<details><summary>if Toumani Camara plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic (DEN) | 99% | 36.6<br><sub>36,39,35,32,30</sub> | 25.2<br><sub>28,18,30,18,19</sub> | 24.5 · –<br><sub>o 51% · u 49%</sub> | 11.0<br><sub>18,13,13,4,5</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 9.2<br><sub>5,11,10,7,10</sub> | 8.5<br><sub>o 55% · u 45%</sub> | 1.5<br><sub>2,1,2,2,0</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.8 | 0.8 | 3.4 | 45.5 |
| Jamal Murray (DEN) | 99% | 36.5<br><sub>-,36,31,37,32</sub> | 23.8<br><sub>-,39,15,17,31</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>-,3,3,2,5</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.0<br><sub>-,3,6,7,4</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.7<br><sub>-,7,1,1,5</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.7 | 2.3 | 33.1 |
| Christian Braun (DEN) | 99% | 32.8<br><sub>-,34,34,30,29</sub> | 11.8<br><sub>-,7,7,10,19</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>-,5,2,4,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>-,2,2,4,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>-,0,1,1,3</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.4 | 1.0 | 18.5 |
| Aaron Gordon (DEN) | 99% | 29.0<br><sub>-,21,31,18,26</sub> | 11.2<br><sub>-,3,9,2,5</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>-,2,7,3,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>-,2,4,5,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>-,1,1,0,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.8 | 0.5 | 1.1 | 18.8 |
| Cameron Johnson (DEN) | 99% | 28.3<br><sub>36,31,18,21,23</sub> | 11.8<br><sub>18,11,3,13,13</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>3,3,3,1,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.3<br><sub>1,3,2,0,8</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.7<br><sub>1,3,1,3,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.1 | 0.3 | 1.1 | 17.7 |
| DeMar DeRozan (DEN) | 98% | 21.5<br><sub>-,10,30,23,21</sub> | 10.3<br><sub>-,6,19,15,9</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>-,0,5,2,1</sub> |  | 2.3<br><sub>-,0,2,3,4</sub> |  | 0.2<br><sub>-,0,0,0,0</sub> |  | 0.7 | 0.2 | 1.0 | 14.6 |
| Trevon Brazile (DEN) | 99% | 18.3<br><sub>28,16,17,20,22</sub> | 5.6<br><sub>7,5,5,15,9</sub> |  | 4.1<br><sub>11,2,2,1,4</sub> |  | 0.6<br><sub>0,0,0,0,2</sub> |  | 0.6<br><sub>1,1,1,1,2</sub> |  | 0.6 | 0.6 | 0.6 | 10.3 |
| Julian Strawther (DEN) | 88% | 15.7<br><sub>28,17,14,23,16</sub> | 7.4<br><sub>16,4,7,17,17</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>1,4,6,5,5</sub> | 3.5<br><sub>o 37% · u 63%</sub> | 1.1<br><sub>4,1,2,2,1</sub> |  | 0.9<br><sub>4,0,2,3,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.5 | 0.1 | 0.7 | 10.7 |
| Marvin Bagley III (DEN) | 99% | 14.9<br><sub>27,8,13,12,15</sub> | 7.0<br><sub>5,2,9,5,8</sub> |  | 4.2<br><sub>7,2,4,3,2</sub> |  | 0.7<br><sub>1,1,0,0,0</sub> |  | 0.4<br><sub>0,0,1,1,0</sub> |  | 0.4 | 0.5 | 0.7 | 11.9 |
| Ryan Nembhard (DEN) | 86% | 13.5<br><sub>35,15,17,11,16</sub> | 4.2<br><sub>9,4,11,0,5</sub> |  | 1.1<br><sub>3,1,1,2,0</sub> |  | 2.2<br><sub>8,2,3,2,3</sub> |  | 0.3<br><sub>0,0,1,0,1</sub> |  | 0.5 | 0.1 | 1.0 | 7.6 |
| Tyus Jones (DEN) | 64% | 7.3<br><sub>11,-,-,4,3</sub> | 1.7<br><sub>2,-,-,0,0</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 1.2<br><sub>3,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.6 |
| Zeke Nnaji (DEN) | 63% | 6.8<br><sub>3,4,-,4,3</sub> | 2.4<br><sub>0,2,-,3,2</sub> |  | 1.4<br><sub>0,1,-,0,0</sub> |  | 0.3<br><sub>1,0,-,0,0</sub> |  | 0.1<br><sub>0,0,-,0,0</sub> |  | 0.3 | 0.3 | 0.3 | 4.1 |
| Alpha Diallo (DEN) | 63% | 6.7<br><sub>9,9,-,4,3</sub> | 2.3<br><sub>2,2,-,2,0</sub> |  | 1.0<br><sub>0,2,-,1,1</sub> |  | 0.4<br><sub>0,1,-,0,0</sub> |  | 0.1<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.2 | 0.3 | 3.7 |
| Toumani Camara (POR) | 100% | 34.9<br><sub>38,34,37,32,37</sub> | 15.4<br><sub>26,18,5,17,20</sub> | 14.5 · – | 5.1<br><sub>4,8,6,4,4</sub> | 4.5 | 2.3<br><sub>0,1,3,3,2</sub> | 1.5 | 2.6<br><sub>6,4,1,4,4</sub> | 2.5 | 1.1 | 0.6 | 1.4 | 22.8 |
| Deni Avdija (POR) | 93% | 34.8<br><sub>35,33,39,33,35</sub> | 25.5<br><sub>20,27,23,27,25</sub> | 25.5 · –<br><sub>o 50% · u 50%</sub> | 7.6<br><sub>15,8,9,9,8</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 7.5<br><sub>7,10,5,4,11</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>0,3,4,3,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.5 | 3.8 | 40.6 |
| Ja Morant (POR) | 84% | 33.1<br><sub>29,26,33,32,39</sub> | 20.9<br><sub>12,14,26,12,20</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>4,1,3,3,1</sub> | 2.5<br><sub>o 62% · u 38%</sub> | 7.6<br><sub>3,4,1,0,7</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>1,2,4,0,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.1 | 0.3 | 3.3 | 32.1 |
| Donovan Clingan (POR) | 99% | 30.4<br><sub>35,31,28,27,31</sub> | 13.1<br><sub>17,13,12,6,10</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 12.7<br><sub>13,14,6,10,12</sub> | 11.5<br><sub>o 55% · u 45%</sub> | 2.9<br><sub>3,1,2,3,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1<br><sub>0,0,2,0,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.6 | 1.8 | 1.4 | 28.7 |
| Scoot Henderson (POR) | 99% | 29.1<br><sub>28,33,34,21,25</sub> | 15.7<br><sub>11,26,15,9,19</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>3,3,3,3,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>2,2,3,3,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>0,4,3,1,5</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.3 | 2.1 | 22.3 |
| Sidy Cissoko (POR) | 99% | 28.8<br><sub>25,28,21,27,29</sub> | 8.6<br><sub>4,2,2,14,3</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>3,4,4,2,7</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>1,2,3,3,5</sub> |  | 1.2<br><sub>0,0,0,4,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.9 | 0.4 | 1.1 | 15.1 |
| Jayson Kent (POR) | 83% | 17.0<br><sub>-,6,7,8,26</sub> | 6.1<br><sub>-,3,0,3,14</sub> |  | 2.3<br><sub>-,2,0,1,4</sub> |  | 0.5<br><sub>-,0,0,0,0</sub> |  | 0.9<br><sub>-,1,0,1,4</sub> |  | 0.5 | 0.1 | 0.7 | 8.9 |
| Robert Williams III (POR) | 88% | 16.8<br><sub>-,-,17,19,13</sub> | 5.8<br><sub>-,-,0,3,0</sub> |  | 6.7<br><sub>-,-,10,10,2</sub> |  | 1.1<br><sub>-,-,1,0,1</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.5 | 1.1 | 0.7 | 13.7 |
| Chris Youngblood (POR) | 72% | 11.3<br><sub>-,8,8,14,-</sub> | 4.6<br><sub>-,0,5,0,-</sub> |  | 1.4<br><sub>-,2,0,2,-</sub> |  | 0.7<br><sub>-,0,0,0,-</sub> |  | 0.6<br><sub>-,0,1,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.8 |
| Micah Potter (POR) | 88% | 11.0<br><sub>12,16,10,16,5</sub> | 4.2<br><sub>0,3,0,2,3</sub> |  | 3.1<br><sub>4,5,2,5,1</sub> |  | 0.8<br><sub>0,3,1,2,0</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.3 | 0.2 | 0.5 | 8.2 |
| Branden Carlson (POR) | 64% | 7.4<br><sub>9,-,2,5,-</sub> | 2.1<br><sub>4,-,0,0,-</sub> |  | 1.9<br><sub>2,-,1,2,-</sub> |  | 0.4<br><sub>0,-,0,1,-</sub> |  | 0.1<br><sub>0,-,0,0,-</sub> |  | 0.2 | 0.3 | 0.4 | 4.3 |
| Yang Hansen (POR) | 58% | 7.4<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.6 | 5.1 |
| John Tonje (POR) | 63% | 6.4<br><sub>-,-,2,5,-</sub> | 2.4<br><sub>-,-,0,2,-</sub> |  | 1.2<br><sub>-,-,0,1,-</sub> |  | 0.6<br><sub>-,-,0,0,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.2 |

</details>

<details><summary>if Damian Lillard plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic (DEN) | 99% | 36.6<br><sub>36,39,35,32,30</sub> | 25.1<br><sub>28,18,30,18,19</sub> | 24.5 · –<br><sub>o 51% · u 49%</sub> | 11.1<br><sub>18,13,13,4,5</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 9.2<br><sub>5,11,10,7,10</sub> | 8.5<br><sub>o 55% · u 45%</sub> | 1.5<br><sub>2,1,2,2,0</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.7 | 0.8 | 3.4 | 45.4 |
| Jamal Murray (DEN) | 99% | 36.5<br><sub>-,36,31,37,32</sub> | 23.8<br><sub>-,39,15,17,31</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>-,3,3,2,5</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.0<br><sub>-,3,6,7,4</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>-,7,1,1,5</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.7 | 2.3 | 33.0 |
| Christian Braun (DEN) | 99% | 32.8<br><sub>-,34,34,30,29</sub> | 11.7<br><sub>-,7,7,10,19</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>-,5,2,4,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>-,2,2,4,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>-,0,1,1,3</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.4 | 1.0 | 18.4 |
| Aaron Gordon (DEN) | 99% | 29.0<br><sub>-,21,31,18,26</sub> | 11.2<br><sub>-,3,9,2,5</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>-,2,7,3,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>-,2,4,5,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>-,1,1,0,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.8 | 0.5 | 1.1 | 18.8 |
| Cameron Johnson (DEN) | 99% | 28.4<br><sub>36,31,18,21,23</sub> | 11.9<br><sub>18,11,3,13,13</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>3,3,3,1,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.4<br><sub>1,3,2,0,8</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.8<br><sub>1,3,1,3,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.1 | 0.3 | 1.1 | 17.8 |
| DeMar DeRozan (DEN) | 98% | 21.5<br><sub>-,10,30,23,21</sub> | 10.3<br><sub>-,6,19,15,9</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>-,0,5,2,1</sub> |  | 2.3<br><sub>-,0,2,3,4</sub> |  | 0.2<br><sub>-,0,0,0,0</sub> |  | 0.7 | 0.2 | 1.0 | 14.6 |
| Trevon Brazile (DEN) | 99% | 18.2<br><sub>28,16,17,20,22</sub> | 5.6<br><sub>7,5,5,15,9</sub> |  | 4.1<br><sub>11,2,2,1,4</sub> |  | 0.6<br><sub>0,0,0,0,2</sub> |  | 0.6<br><sub>1,1,1,1,2</sub> |  | 0.6 | 0.6 | 0.6 | 10.2 |
| Julian Strawther (DEN) | 88% | 15.7<br><sub>28,17,14,23,16</sub> | 7.3<br><sub>16,4,7,17,17</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>1,4,6,5,5</sub> | 3.5<br><sub>o 37% · u 63%</sub> | 1.1<br><sub>4,1,2,2,1</sub> |  | 0.9<br><sub>4,0,2,3,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.5 | 0.1 | 0.7 | 10.6 |
| Marvin Bagley III (DEN) | 99% | 14.8<br><sub>27,8,13,12,15</sub> | 7.0<br><sub>5,2,9,5,8</sub> |  | 4.2<br><sub>7,2,4,3,2</sub> |  | 0.7<br><sub>1,1,0,0,0</sub> |  | 0.4<br><sub>0,0,1,1,0</sub> |  | 0.4 | 0.5 | 0.6 | 11.9 |
| Ryan Nembhard (DEN) | 86% | 13.4<br><sub>35,15,17,11,16</sub> | 4.2<br><sub>9,4,11,0,5</sub> |  | 1.1<br><sub>3,1,1,2,0</sub> |  | 2.2<br><sub>8,2,3,2,3</sub> |  | 0.3<br><sub>0,0,1,0,1</sub> |  | 0.5 | 0.1 | 1.0 | 7.5 |
| Tyus Jones (DEN) | 64% | 7.3<br><sub>11,-,-,4,3</sub> | 1.7<br><sub>2,-,-,0,0</sub> |  | 0.6<br><sub>0,-,-,0,0</sub> |  | 1.1<br><sub>3,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.5 |
| Alpha Diallo (DEN) | 63% | 6.7<br><sub>9,9,-,4,3</sub> | 2.2<br><sub>2,2,-,2,0</sub> |  | 1.0<br><sub>0,2,-,1,1</sub> |  | 0.4<br><sub>0,1,-,0,0</sub> |  | 0.1<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.2 | 0.3 | 3.7 |
| Zeke Nnaji (DEN) | 63% | 6.7<br><sub>3,4,-,4,3</sub> | 2.4<br><sub>0,2,-,3,2</sub> |  | 1.4<br><sub>0,1,-,0,0</sub> |  | 0.3<br><sub>1,0,-,0,0</sub> |  | 0.1<br><sub>0,0,-,0,0</sub> |  | 0.3 | 0.3 | 0.3 | 4.2 |
| Deni Avdija (POR) | 93% | 35.2<br><sub>35,33,39,33,35</sub> | 25.1<br><sub>20,27,23,27,25</sub> | 25.5 · –<br><sub>o 50% · u 50%</sub> | 7.6<br><sub>15,8,9,9,8</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 6.8<br><sub>7,10,5,4,11</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>0,3,4,3,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.6 | 3.5 | 39.6 |
| Ja Morant (POR) | 84% | 33.0<br><sub>29,26,33,32,39</sub> | 20.2<br><sub>12,14,26,12,20</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>4,1,3,3,1</sub> | 2.5<br><sub>o 62% · u 38%</sub> | 7.0<br><sub>3,4,1,0,7</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>1,2,4,0,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.1 | 0.3 | 3.0 | 30.8 |
| Donovan Clingan (POR) | 99% | 30.6<br><sub>35,31,28,27,31</sub> | 12.7<br><sub>17,13,12,6,10</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 12.6<br><sub>13,14,6,10,12</sub> | 11.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>3,1,2,3,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1<br><sub>0,0,2,0,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.6 | 1.8 | 1.2 | 27.9 |
| Damian Lillard (POR) | 100% | 29.9<br><sub>-,-,-,-,-</sub> | 18.9<br><sub>-,-,-,-,-</sub> |  | 3.4<br><sub>-,-,-,-,-</sub> |  | 4.5<br><sub>-,-,-,-,-</sub> |  | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.9 | 0.2 | 2.0 | 26.8 |
| Scoot Henderson (POR) | 99% | 29.3<br><sub>28,33,34,21,25</sub> | 15.0<br><sub>11,26,15,9,19</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>3,3,3,3,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>2,2,3,3,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>0,4,3,1,5</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.3 | 1.9 | 21.4 |
| Sidy Cissoko (POR) | 99% | 28.8<br><sub>25,28,21,27,29</sub> | 8.4<br><sub>4,2,2,14,3</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>3,4,4,2,7</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>1,2,3,3,5</sub> |  | 1.2<br><sub>0,0,0,4,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.5 | 1.0 | 14.5 |
| Robert Williams III (POR) | 88% | 17.3<br><sub>-,-,17,19,13</sub> | 5.8<br><sub>-,-,0,3,0</sub> |  | 6.8<br><sub>-,-,10,10,2</sub> |  | 1.1<br><sub>-,-,1,0,1</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.5 | 1.1 | 0.7 | 13.8 |
| Jayson Kent (POR) | 83% | 16.8<br><sub>-,6,7,8,26</sub> | 5.8<br><sub>-,3,0,3,14</sub> |  | 2.3<br><sub>-,2,0,1,4</sub> |  | 0.5<br><sub>-,0,0,0,0</sub> |  | 0.9<br><sub>-,1,0,1,4</sub> |  | 0.5 | 0.1 | 0.6 | 8.7 |
| Chris Youngblood (POR) | 72% | 11.0<br><sub>-,8,8,14,-</sub> | 4.3<br><sub>-,0,5,0,-</sub> |  | 1.4<br><sub>-,2,0,2,-</sub> |  | 0.7<br><sub>-,0,0,0,-</sub> |  | 0.6<br><sub>-,0,1,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 6.3 |
| Micah Potter (POR) | 88% | 10.9<br><sub>12,16,10,16,5</sub> | 4.0<br><sub>0,3,0,2,3</sub> |  | 3.1<br><sub>4,5,2,5,1</sub> |  | 0.8<br><sub>0,3,1,2,0</sub> |  | 0.4<br><sub>0,0,0,0,1</sub> |  | 0.2 | 0.2 | 0.4 | 7.9 |
| Branden Carlson (POR) | 64% | 7.9<br><sub>9,-,2,5,-</sub> | 2.1<br><sub>4,-,0,0,-</sub> |  | 2.0<br><sub>2,-,1,2,-</sub> |  | 0.4<br><sub>0,-,0,1,-</sub> |  | 0.1<br><sub>0,-,0,0,-</sub> |  | 0.2 | 0.3 | 0.4 | 4.5 |
| Yang Hansen (POR) | 58% | 7.5<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 5.0 |
| John Tonje (POR) | 63% | 6.7<br><sub>-,-,2,5,-</sub> | 2.4<br><sub>-,-,0,2,-</sub> |  | 1.3<br><sub>-,-,0,1,-</sub> |  | 0.5<br><sub>-,-,0,0,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.2 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-15/`._
