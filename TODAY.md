# NBA model · Fri 04 Dec 2026 (US date)

Updated **Fri 04 Dec, 04:42 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-04/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle AST over 11.5 (12+) | SAS @ DAL | draftkings | 23.00 | 18.80 | 10.19 | 9.8% | 4.1% | 5.3% | +22.3% | +125.7% | 0.2% |
| Stephon Castle AST over 9.5 (10+) | SAS @ DAL | draftkings | 9.20 | 7.81 | 4.49 | 22.3% | 10.2% | 12.8% | +17.8% | +104.9% | 0.5% |
| Daniel Gafford PTS over 14.5 (15+) | SAS @ DAL | draftkings | 8.90 | 8.45 | 6.03 | 16.6% | 10.5% | 11.8% | +5.2% | +47.5% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle AST over 7.5 (8+) | SAS @ DAL | draftkings | 3.58 | 3.37 | 2.36 | 42.4% | 26.1% | 29.7% | +6.2% | +51.9% | 0.6% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| PHI @ ATL | Sat 05 Dec 11:00 | 112.2–115.7 | PHI 40% | 2.50 / 1.67 | ATL -3.5 | 227.5 | ATL +1.5 covers 63%; o227.5 50% |
| SAS @ DAL | Sat 05 Dec 13:30 | 117.8–108.8 | SAS 74% | 1.35 / 3.87 | DAL +9.5 | 226.5 | DAL +8.5 covers 48%; o222.5 58% |

### PHI @ ATL
Out: Mouhamed Gueye (ATL), CJ McCollum (ATL), Asa Newell (ATL), Jaylen Brown (PHI), Ariel Hukporti (PHI), Dean Wade (PHI)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.2–115.7 | PHI 40% | 2.50 / 1.67 | ATL -3.5 | 227.5 | ATL +1.5 covers 63%; o227.5 50% |
| Expected (weighted by chance each plays) | 111.8–115.5 | PHI 40% | 2.52 / 1.66 | ATL -3.5 | 227.5 | ATL +1.5 covers 64%; o227.5 49% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Wilson (ATL) | Questionable | 55% | 8.3 | 3.1 | 1.4 | 0.6 | 0.3 | 0.2 | 0.1 | 0.4 | 5.1 | small |
| Rafael Castro (ATL) | Questionable | 55% | 8.6 | 3.7 | 1.5 | 0.8 | 0.2 | 0.3 | 0.2 | 0.4 | 6.0 | small |

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 93% | 36.0<br><sub>37,29,26,38,33</sub> | 22.9<br><sub>30,14,17,29,26</sub> | 25.5 · –<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>4,1,2,2,11</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 5.9<br><sub>6,6,7,4,7</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>3,0,2,2,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.4 | 0.5 | 2.5 | 32.5 |
| VJ Edgecombe | 98% | 35.1<br><sub>36,32,31,34,32</sub> | 13.6<br><sub>18,9,14,11,26</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 5.6<br><sub>6,5,4,6,3</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>5,7,7,6,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>2,1,1,1,5</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.5 | 0.5 | 1.7 | 23.7 |
| LeBron James | 99% | 34.1<br><sub>35,27,-,38,-</sub> | 18.2<br><sub>25,21,-,20,-</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 7.0<br><sub>10,7,-,7,-</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 6.5<br><sub>12,6,-,7,-</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>4,3,-,2,-</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.6 | 3.1 | 31.7 |
| Joel Embiid | 99% | 32.7<br><sub>-,28,-,35,-</sub> | 22.9<br><sub>-,14,-,14,-</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 9.1<br><sub>-,11,-,11,-</sub> | 9.5<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>-,3,-,9,-</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 0.9<br><sub>-,1,-,0,-</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 0.9 | 1.1 | 3.2 | 36.9 |
| Kentavious Caldwell-Pope | 99% | 26.3<br><sub>28,21,25,21,34</sub> | 6.2<br><sub>5,8,14,8,6</sub> | 4.5 · –<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>1,0,2,4,4</sub> |  | 1.7<br><sub>3,1,4,0,0</sub> |  | 0.9<br><sub>1,2,2,1,2</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.9 | 0.4 | 0.8 | 10.5 |
| Anfernee Simons | 99% | 22.0<br><sub>15,25,18,20,23</sub> | 9.4<br><sub>6,19,9,0,13</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>1,2,1,1,0</sub> |  | 1.5<br><sub>1,3,0,1,1</sub> |  | 1.6<br><sub>2,5,3,0,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.6 | 0.1 | 0.9 | 12.7 |
| Dominick Barlow | 63% | 19.1<br><sub>16,18,-,30,-</sub> | 6.7<br><sub>9,12,-,16,-</sub> | 9.5 · –<br><sub>o 45% · u 55%</sub> | 4.7<br><sub>8,8,-,9,-</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 0.9<br><sub>0,1,-,1,-</sub> |  | 0.1<br><sub>0,0,-,0,-</sub> |  | 0.7 | 0.7 | 0.8 | 12.3 |
| Jabari Walker | 98% | 18.5<br><sub>17,23,23,10,24</sub> | 6.7<br><sub>7,4,6,5,6</sub> |  | 5.0<br><sub>2,4,5,3,7</sub> |  | 0.9<br><sub>1,1,0,0,1</sub> |  | 0.6<br><sub>1,1,0,0,0</sub> |  | 0.6 | 0.2 | 0.7 | 12.7 |
| Adem Bona | 98% | 16.4<br><sub>13,14,27,10,27</sub> | 4.4<br><sub>0,0,8,0,14</sub> |  | 5.0<br><sub>6,3,7,4,15</sub> |  | 0.8<br><sub>0,0,2,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 1.0 | 10.1 |
| Justin Edwards | 67% | 14.6<br><sub>-,7,12,-,30</sub> | 5.3<br><sub>-,3,3,-,14</sub> |  | 1.9<br><sub>-,1,2,-,4</sub> |  | 0.7<br><sub>-,0,0,-,0</sub> |  | 0.7<br><sub>-,1,0,-,3</sub> |  | 0.7 | 0.2 | 0.6 | 8.0 |
| Labaron Philon Jr. | 86% | 11.5<br><sub>-,11,21,4,15</sub> | 4.4<br><sub>-,3,8,0,6</sub> |  | 1.4<br><sub>-,0,2,0,3</sub> |  | 1.2<br><sub>-,2,2,0,3</sub> |  | 0.4<br><sub>-,1,0,0,0</sub> |  | 0.4 | 0.1 | 0.7 | 7.0 |
| Tacko Fall | 64% | 9.4<br><sub>-,4,14,-,14</sub> | 2.7<br><sub>-,4,2,-,8</sub> |  | 2.6<br><sub>-,1,2,-,4</sub> |  | 0.4<br><sub>-,0,0,-,1</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.2 | 0.8 | 0.5 | 5.7 |
| Rayan Rupert | 52% | 8.4<br><sub>-,-,27,-,4</sub> | 3.0<br><sub>-,-,10,-,0</sub> |  | 1.8<br><sub>-,-,7,-,3</sub> |  | 0.6<br><sub>-,-,1,-,1</sub> |  | 0.2<br><sub>-,-,1,-,0</sub> |  | 0.5 | 0.1 | 0.5 | 5.3 |
| Caleb Love | 52% | 6.3<br><sub>-,-,16,-,3</sub> | 2.8<br><sub>-,-,2,-,0</sub> |  | 0.7<br><sub>-,-,1,-,1</sub> |  | 0.4<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.1 | 0.4 | 4.0 |

</details>

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Johnson | 99% | 36.0<br><sub>30,36,29,37,34</sub> | 23.3<br><sub>12,24,26,29,26</sub> | 23.5 · –<br><sub>o 46% · u 54%</sub> | 9.9<br><sub>11,12,12,9,8</sub> | 10.5<br><sub>o 44% · u 56%</sub> | 6.9<br><sub>0,3,7,7,4</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>0,2,1,2,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.6 | 3.1 | 40.0 |
| Dyson Daniels | 99% | 34.9<br><sub>39,37,29,35,36</sub> | 11.4<br><sub>5,5,17,0,16</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 8.3<br><sub>14,6,9,10,7</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>8,5,6,5,6</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 0.6<br><sub>0,1,4,0,0</sub> | 0.5<br><sub>o 40% · u 60%</sub> | 2.3 | 0.5 | 1.8 | 25.7 |
| Nickeil Alexander-Walker | 99% | 33.0<br><sub>28,32,27,31,32</sub> | 19.9<br><sub>27,20,19,17,9</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>2,4,2,2,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.2<br><sub>1,3,2,3,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>6,2,3,2,0</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.5 | 2.0 | 26.5 |
| Onyeka Okongwu | 99% | 32.8<br><sub>29,33,27,34,31</sub> | 15.0<br><sub>6,4,11,15,11</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 8.2<br><sub>9,9,8,10,3</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>2,2,5,2,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>1,0,2,1,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.9 | 1.1 | 1.4 | 25.9 |
| Luguentz Dort | 99% | 26.4<br><sub>31,29,28,32,24</sub> | 10.6<br><sub>16,14,16,17,7</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>7,2,6,4,0</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.3<br><sub>1,1,1,1,1</sub> |  | 1.5<br><sub>2,2,3,2,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.3 | 1.0 | 15.2 |
| Aaron Wiggins | 98% | 25.1<br><sub>19,21,22,21,26</sub> | 13.3<br><sub>9,11,15,11,16</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>6,0,1,3,4</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>1,2,4,1,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>1,3,3,2,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.3 | 1.4 | 18.5 |
| Kingston Flemings | 80% | 24.1<br><sub>27,25,30,21,25</sub> | 8.0<br><sub>10,2,4,2,11</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>5,3,2,4,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 3.9<br><sub>6,2,7,3,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 0.5<br><sub>1,0,0,0,0</sub> | 0.5<br><sub>o 49% · u 51%</sub> | 0.7 | 0.3 | 2.0 | 15.1 |
| Zuby Ejiofor | 91% | 15.1<br><sub>19,15,21,14,17</sub> | 5.4<br><sub>4,3,10,6,7</sub> |  | 3.4<br><sub>4,1,5,5,5</sub> |  | 1.4<br><sub>1,2,1,1,4</sub> |  | 0.4<br><sub>0,1,1,0,0</sub> |  | 0.4 | 0.3 | 0.6 | 10.2 |
| Corey Kispert | 88% | 15.0<br><sub>19,12,19,14,15</sub> | 8.0<br><sub>18,4,12,3,16</sub> |  | 2.0<br><sub>4,0,10,0,2</sub> |  | 1.1<br><sub>3,1,3,1,0</sub> |  | 1.1<br><sub>4,0,2,1,4</sub> |  | 0.2 | 0.2 | 0.7 | 11.1 |
| Jock Landale | 38% | 11.7<br><sub>-,-,-,-,-</sub> | 5.4<br><sub>-,-,-,-,-</sub> |  | 3.2<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.6 | 9.6 |
| RayJ Dennis | 48% | 7.0<br><sub>-,-,4,-,-</sub> | 2.9<br><sub>-,-,0,-,-</sub> |  | 1.1<br><sub>-,-,0,-,-</sub> |  | 1.3<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.3 |
| Dorian Finney-Smith | 38% | 6.3<br><sub>-,-,4,-,-</sub> | 1.7<br><sub>-,-,2,-,-</sub> |  | 0.9<br><sub>-,-,1,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.0 |

</details>


### SAS @ DAL
Out: Sergio de Larrea (DAL), Dereck Lively II (DAL), Tobias Harris (SAS)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.8–108.8 | SAS 74% | 1.35 / 3.87 | DAL +9.5 | 226.5 | DAL +8.5 covers 48%; o222.5 58% |
| Expected (weighted by chance each plays) | 118.0–109.2 | SAS 74% | 1.36 / 3.78 | DAL +8.5 | 227.5 | DAL +8.5 covers 50%; o222.5 59% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Marcus Sasser (DAL) | Doubtful | 20% | 8.6 | 3.0 | 0.8 | 1.0 | 0.3 | 0.3 | 0.1 | 0.4 | 4.8 | small |
| Caleb Martin (DAL) | Doubtful | 20% | 17.4 | 4.8 | 2.8 | 1.8 | 0.5 | 0.8 | 0.2 | 0.6 | 9.4 | small |
| Tobi Lawal (DAL) | Questionable | 55% | 6.7 | 2.5 | 1.4 | 0.4 | 0.2 | 0.2 | 0.1 | 0.2 | 4.4 | small |

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Victor Wembanyama | 99% | 29.4<br><sub>35,35,31,-,35</sub> | 28.1<br><sub>44,25,40,-,34</sub> | 30.5 · –<br><sub>o 48% · u 52%</sub> | 12.1<br><sub>16,16,10,-,11</sub> | 12.5<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>3,2,3,-,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>3,2,1,-,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.2 | 3.6 | 2.3 | 43.3 |
| Stephon Castle | 99% | 29.3<br><sub>34,36,31,36,-</sub> | 16.7<br><sub>20,26,17,27,-</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 5.3<br><sub>6,4,4,11,-</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 7.2<br><sub>9,9,9,8,-</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>2,4,3,5,-</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.0 | 0.3 | 2.7 | 29.2 |
| Devin Vassell | 99% | 28.0<br><sub>38,35,23,36,32</sub> | 11.5<br><sub>18,5,8,17,17</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>3,5,2,4,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.8<br><sub>1,3,3,9,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>3,1,2,5,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.4 | 0.8 | 18.1 |
| De'Aaron Fox | 99% | 27.4<br><sub>-,30,26,34,33</sub> | 12.6<br><sub>-,12,2,17,19</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>-,5,0,4,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>-,2,3,5,5</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.1<br><sub>-,0,0,1,2</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.0 | 0.3 | 1.9 | 21.5 |
| Dylan Harper | 99% | 27.3<br><sub>-,24,27,-,30</sub> | 15.9<br><sub>-,14,21,-,31</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>-,4,5,-,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 4.1<br><sub>-,3,6,-,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.1<br><sub>-,0,3,-,0</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 0.9 | 0.3 | 1.7 | 25.0 |
| Julian Champagnie | 99% | 26.0<br><sub>37,31,30,35,28</sub> | 10.8<br><sub>11,7,14,27,0</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>4,4,10,5,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>1,3,0,4,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>1,1,2,7,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.5 | 0.8 | 17.3 |
| Keldon Johnson | 99% | 19.7<br><sub>33,19,21,21,18</sub> | 7.7<br><sub>3,3,9,16,2</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>12,4,2,4,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>2,0,1,2,2</sub> |  | 0.6<br><sub>0,1,1,2,0</sub> |  | 0.6 | 0.1 | 1.0 | 13.9 |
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
| Cooper Flagg | 99% | 36.3<br><sub>31,31,42,31,40</sub> | 24.5<br><sub>28,24,34,17,28</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 7.2<br><sub>3,6,7,7,8</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 6.8<br><sub>4,12,8,5,10</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>3,1,1,2,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.6 | 0.9 | 2.8 | 38.5 |
| Kyrie Irving | 99% | 34.6<br><sub>27,34,-,29,37</sub> | 20.5<br><sub>16,11,-,15,15</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>1,5,-,2,5</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 4.7<br><sub>8,6,-,4,6</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>4,1,-,1,0</sub> | 3.5<br><sub>o 37% · u 63%</sub> | 1.2 | 0.4 | 1.9 | 29.7 |
| P.J. Washington | 99% | 32.5<br><sub>-,25,25,21,44</sub> | 13.8<br><sub>-,14,7,11,19</sub> | 11.5 · –<br><sub>o 54% · u 46%</sub> | 7.1<br><sub>-,6,6,7,8</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>-,0,1,2,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>-,1,1,1,4</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.9 | 0.8 | 1.3 | 22.6 |
| Daniel Gafford | 99% | 26.8<br><sub>28,27,21,18,33</sub> | 10.1<br><sub>10,13,8,2,5</sub> | 7.5 · –<br><sub>o 55% · u 45%</sub> | 7.3<br><sub>4,6,8,1,8</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>4,3,1,3,0</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.4 | 1.1 | 19.3 |
| Naji Marshall | 98% | 24.5<br><sub>25,22,31,20,19</sub> | 11.4<br><sub>6,14,14,9,4</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>0,1,2,1,5</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>4,2,5,0,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.9<br><sub>1,1,2,0,0</sub> |  | 1.0 | 0.1 | 1.3 | 17.8 |
| Zaccharie Risacher | 98% | 24.2<br><sub>28,21,31,25,22</sub> | 8.1<br><sub>15,12,10,3,6</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>8,6,6,2,2</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.2<br><sub>2,1,1,1,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.9<br><sub>0,1,1,1,0</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 0.8 | 0.6 | 0.9 | 14.0 |
| Morez Johnson Jr. | 99% | 17.8<br><sub>20,19,26,23,15</sub> | 6.2<br><sub>7,9,4,8,10</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>6,10,4,4,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>2,1,4,2,1</sub> |  | 0.3<br><sub>1,1,0,0,0</sub> |  | 0.5 | 0.2 | 0.9 | 11.6 |
| Max Christie | 99% | 17.1<br><sub>16,4,20,22,16</sub> | 6.0<br><sub>3,2,16,17,7</sub> | 6.5 · –<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>2,1,3,4,0</sub> |  | 1.0<br><sub>0,0,2,1,0</sub> |  | 0.9<br><sub>1,0,2,5,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.4 | 0.3 | 0.6 | 9.2 |
| Walter Clayton Jr. | 98% | 16.1<br><sub>21,14,18,18,12</sub> | 5.5<br><sub>9,5,9,2,2</sub> |  | 2.2<br><sub>0,2,0,2,2</sub> |  | 2.4<br><sub>3,2,3,4,1</sub> |  | 0.7<br><sub>2,1,1,0,0</sub> |  | 0.5 | 0.1 | 1.1 | 10.2 |
| Santi Aldama | 98% | 12.7<br><sub>16,10,12,22,2</sub> | 5.4<br><sub>9,3,6,17,0</sub> |  | 2.9<br><sub>4,1,3,4,0</sub> |  | 0.9<br><sub>1,0,2,0,0</sub> |  | 0.5<br><sub>1,1,0,1,0</sub> |  | 0.4 | 0.3 | 0.6 | 9.2 |
| Moussa Cisse | 52% | 6.6<br><sub>-,2,-,5,-</sub> | 2.1<br><sub>-,0,-,0,-</sub> |  | 2.4<br><sub>-,0,-,0,-</sub> |  | 0.2<br><sub>-,0,-,0,-</sub> |  | 0.0<br><sub>-,0,-,0,-</sub> |  | 0.2 | 0.4 | 0.3 | 4.8 |
| Jett Howard | 48% | 6.3<br><sub>-,-,-,5,-</sub> | 2.7<br><sub>-,-,-,0,-</sub> |  | 0.8<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-04/`._
