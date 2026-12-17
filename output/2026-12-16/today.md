# NBA model · Wed 16 Dec 2026 (US date)

Updated **Thu 17 Dec, 12:13 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-16/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| MIN to win | LAL @ MIN | draftkings | 1.93 | 1.74 | 1.98 | 50.6% | 57.4% | 57.4% | +11.0% | -2.1% | 2.0% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kel'el Ware AST over 3.5 (4+) | MIL @ HOU | draftkings | 14.00 | 11.49 | 6.56 | 15.2% | 6.7% | 8.7% | +21.7% | +113.3% | 0.4% |
| Amen Thompson AST over 5.5 (6+) | MIL @ HOU | draftkings | 7.70 | 6.68 | 4.13 | 24.2% | 12.1% | 15.0% | +15.4% | +86.3% | 0.6% |
| Amen Thompson AST over 7.5 (8+) | MIL @ HOU | draftkings | 25.00 | 22.03 | 14.04 | 7.1% | 3.7% | 4.5% | +13.4% | +78.0% | 0.1% |
| Kevin Durant AST over 7.5 (8+) | MIL @ HOU | draftkings | 11.80 | 10.58 | 6.94 | 14.4% | 7.9% | 9.4% | +11.5% | +70.1% | 0.3% |
| Kevin Durant PTS over 34.5 (35+) | MIL @ HOU | draftkings | 14.60 | 13.55 | 9.47 | 10.6% | 6.4% | 7.4% | +7.8% | +54.2% | 0.1% |
| Luka Doncic PTS over 54.5 (55+) | LAL @ MIN | draftkings | 27.00 | 25.13 | 17.68 | 5.7% | 3.5% | 4.0% | +7.4% | +52.7% | 0.1% |
| Luka Doncic PA over 59.5 (60+) | LAL @ MIN | draftkings | 18.60 | 17.45 | 12.46 | 8.0% | 5.0% | 5.7% | +6.6% | +49.3% | 0.1% |
| Kevin Durant PTS over 39.5 (40+) | MIL @ HOU | draftkings | 30.00 | 28.17 | 20.22 | 4.9% | 3.1% | 3.5% | +6.4% | +48.4% | 0.1% |
| Jabari Smith Jr. AST over 3.5 (4+) | MIL @ HOU | draftkings | 10.10 | 9.51 | 6.85 | 14.6% | 9.2% | 10.5% | +6.2% | +47.5% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kel'el Ware AST over 1.5 (2+) | MIL @ HOU | draftkings | 2.50 | 2.36 | 1.70 | 58.7% | 37.4% | 42.4% | +6.0% | +46.7% | 1.0% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| MIL @ HOU | Thu 17 Dec 12:30 | 105.4–121.3 | MIL 13% | 7.77 / 1.15 | HOU -15.5 | 226.5 | HOU -16.5 covers 49%; o231.5 40% |
| LAL @ MIN | Thu 17 Dec 13:30 | 112.4–112.3 | LAL 50% | 1.99 / 2.01 | MIN +0.5 | 224.5 | MIN +1.5 covers 53%; o224.5 50% |

### MIL @ HOU
Out: Nate Ament (MIL), Kasparas Jakucionis (MIL), Jaime Jaquez Jr. (MIL), Kam Jones (MIL), Kyle Kuzma (MIL), Myles Turner (MIL)

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro | 100% | 34.2<br><sub>35,30,38,32,27</sub> | 22.3<br><sub>19,20,25,17,8</sub> | 21.5 · 21.5<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>5,4,5,1,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.2<br><sub>7,3,7,4,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>3,4,5,3,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.2 | 3.0 | 31.5 |
| Kel'el Ware | 100% | 31.4<br><sub>30,32,28,27,32</sub> | 14.4<br><sub>18,8,9,13,12</sub> | 13.5 · 13.5<br><sub>o 51% · u 49%</sub> | 10.1<br><sub>13,9,10,9,8</sub> | 9.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>2,1,1,0,3</sub> |  | 1.3<br><sub>0,0,3,1,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.1 | 1.3 | 1.7 | 26.5 |
| Ryan Rollins | 100% | 31.1<br><sub>33,29,17,20,32</sub> | 16.2<br><sub>13,12,4,5,24</sub> | 14.5 · 14.5<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>0,5,1,2,3</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 5.2<br><sub>6,5,2,2,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>3,2,0,1,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4 | 0.4 | 2.6 | 25.7 |
| Pete Nance | 100% | 29.1<br><sub>18,13,22,29,26</sub> | 8.4<br><sub>8,5,10,12,3</sub> |  | 4.3<br><sub>5,2,3,3,1</sub> |  | 2.2<br><sub>2,0,1,3,2</sub> |  | 1.3<br><sub>2,1,2,4,1</sub> |  | 0.7 | 0.5 | 1.0 | 14.9 |
| Brayden Burries | 99% | 27.4<br><sub>19,22,26,25,25</sub> | 13.4<br><sub>10,7,13,14,21</sub> | 14.5 · 13.5<br><sub>o 50% · u 50%</sub> | 5.5<br><sub>9,3,8,1,6</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>1,5,2,4,4</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.4<br><sub>1,1,1,2,3</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.2 | 1.6 | 22.1 |
| Caris LeVert | 100% | 25.1<br><sub>-,4,-,5,25</sub> | 8.0<br><sub>-,0,-,0,3</sub> |  | 2.9<br><sub>-,0,-,0,3</sub> |  | 2.4<br><sub>-,0,-,1,2</sub> |  | 0.9<br><sub>-,0,-,0,1</sub> |  | 1.0 | 0.6 | 1.1 | 13.3 |
| Ousmane Dieng | 88% | 23.5<br><sub>23,26,11,17,16</sub> | 8.9<br><sub>7,9,4,2,4</sub> | 8.5 · 8.5<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>3,6,1,1,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>4,6,1,5,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>1,1,1,0,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.7 | 0.3 | 1.4 | 16.3 |
| AJ Green | 91% | 22.0<br><sub>20,17,15,15,22</sub> | 8.1<br><sub>12,13,5,6,10</sub> |  | 2.1<br><sub>4,2,1,1,2</sub> |  | 1.6<br><sub>2,1,1,2,1</sub> |  | 1.6<br><sub>4,4,1,2,2</sub> |  | 0.4 | 0.1 | 0.7 | 11.8 |
| Cormac Ryan | 52% | 17.9<br><sub>-,-,-,5,-</sub> | 7.6<br><sub>-,-,-,6,-</sub> |  | 2.1<br><sub>-,-,-,2,-</sub> |  | 1.3<br><sub>-,-,-,1,-</sub> |  | 1.2<br><sub>-,-,-,2,-</sub> |  | 0.7 | 0.2 | 1.1 | 11.0 |
| Gary Trent Jr. | 38% | 16.2<br><sub>-,-,-,-,-</sub> | 6.6<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.1 | 0.6 | 8.6 |
| Jericho Sims | 58% | 14.4<br><sub>-,7,-,12,3</sub> | 2.9<br><sub>-,1,-,2,0</sub> |  | 3.5<br><sub>-,1,-,6,0</sub> |  | 1.1<br><sub>-,0,-,1,0</sub> |  | 0.0<br><sub>-,0,-,0,0</sub> |  | 0.3 | 0.2 | 0.7 | 7.4 |

</details>

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant | 100% | 32.6<br><sub>39,30,34,38,37</sub> | 22.6<br><sub>23,15,33,26,27</sub> | 21.5 · 21.5<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>6,1,3,3,9</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 4.9<br><sub>9,3,8,6,3</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 2.0<br><sub>3,0,5,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.8 | 2.3 | 32.6 |
| Amen Thompson | 100% | 32.5<br><sub>36,31,27,38,42</sub> | 17.5<br><sub>18,11,12,31,26</sub> | 15.5 · 15.5<br><sub>o 51% · u 49%</sub> | 7.3<br><sub>2,7,8,7,17</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 4.1<br><sub>1,4,1,1,6</sub> | 2.5<br><sub>o 63% · u 37%</sub> | 0.5<br><sub>1,0,0,2,2</sub> |  | 1.4 | 0.7 | 1.6 | 28.9 |
| Alperen Sengun | 100% | 32.0<br><sub>39,37,33,33,-</sub> | 21.1<br><sub>19,35,21,18,-</sub> | 21.5 · 21.5<br><sub>o 48% · u 52%</sub> | 9.2<br><sub>10,12,10,8,-</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 7.8<br><sub>8,8,11,11,-</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 0.6<br><sub>0,1,0,0,-</sub> |  | 1.3 | 0.9 | 2.6 | 38.1 |
| Jabari Smith Jr. | 100% | 31.0<br><sub>24,36,30,34,38</sub> | 15.1<br><sub>14,20,17,9,17</sub> | 13.5 · 13.5<br><sub>o 52% · u 48%</sub> | 6.4<br><sub>4,6,5,9,8</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>0,3,1,1,4</sub> |  | 2.1<br><sub>2,1,5,0,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.7 | 0.8 | 1.0 | 23.4 |
| Fred VanVleet | 100% | 29.3<br><sub>-,24,29,34,-</sub> | 12.3<br><sub>-,9,8,3,-</sub> | 11.5 · 10.5<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>-,2,3,1,-</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 6.0<br><sub>-,8,6,7,-</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>-,1,2,1,-</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.3 | 0.4 | 1.1 | 21.2 |
| Tari Eason | 99% | 23.5<br><sub>26,19,23,23,37</sub> | 10.5<br><sub>13,8,11,10,16</sub> | 8.5 · 8.5<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>11,6,6,4,7</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.7<br><sub>3,0,0,1,3</sub> |  | 1.2<br><sub>0,1,3,0,2</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 1.1 | 0.8 | 1.1 | 17.9 |
| Marcus Smart | 91% | 22.6<br><sub>28,25,19,23,33</sub> | 7.8<br><sub>11,2,3,10,9</sub> | 7.5 · 7.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>2,4,3,3,5</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 3.3<br><sub>4,2,3,3,4</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.1<br><sub>0,0,0,1,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.1 | 0.4 | 1.5 | 13.7 |
| Reed Sheppard | 98% | 17.6<br><sub>21,24,18,13,19</sub> | 8.5<br><sub>12,18,14,0,0</sub> |  | 1.7<br><sub>1,2,2,0,1</sub> |  | 2.4<br><sub>1,3,1,2,0</sub> |  | 1.6<br><sub>2,4,4,0,0</sub> |  | 1.0 | 0.4 | 0.8 | 12.6 |
| Steven Adams | 64% | 14.6<br><sub>16,9,15,-,18</sub> | 4.4<br><sub>1,3,6,-,6</sub> |  | 5.9<br><sub>3,2,6,-,13</sub> |  | 1.1<br><sub>1,0,0,-,2</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.6 | 0.4 | 0.6 | 11.4 |
| Bogdan Bogdanovic | 64% | 10.1<br><sub>12,-,10,-,10</sub> | 4.2<br><sub>8,-,2,-,6</sub> |  | 1.2<br><sub>1,-,2,-,0</sub> |  | 1.1<br><sub>0,-,2,-,0</sub> |  | 0.6<br><sub>2,-,0,-,2</sub> |  | 0.4 | 0.1 | 0.4 | 6.5 |
| Clint Capela | 52% | 7.3<br><sub>-,-,1,4,-</sub> | 2.4<br><sub>-,-,0,0,-</sub> |  | 2.8<br><sub>-,-,0,0,-</sub> |  | 0.6<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.4 | 0.3 | 5.8 |
| Oscar Tshiebwe | 58% | 7.0<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 3.0<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 6.6 |
| Isaiah Crawford | 58% | 6.3<br><sub>-,2,1,-,6</sub> | 2.4<br><sub>-,0,0,-,0</sub> |  | 1.3<br><sub>-,0,0,-,0</sub> |  | 0.4<br><sub>-,0,0,-,1</sub> |  | 0.2<br><sub>-,0,0,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.2 |
| Jae'Sean Tate | 48% | 6.1<br><sub>-,2,1,-,-</sub> | 2.3<br><sub>-,0,0,-,-</sub> |  | 1.4<br><sub>-,0,0,-,-</sub> |  | 0.5<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Bruce Thornton | 52% | 5.7<br><sub>-,2,1,-,-</sub> | 2.7<br><sub>-,0,0,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.3 |

</details>


### LAL @ MIN
Out: Joan Beringer (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN), Terrence Shannon Jr. (MIN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic STL over 1.5 (2+) | LAL @ MIN | draftkings | 2.32 | 2.32 | 1.92 | 52.0% | 40.5% | 43.2% | +0.2% | +20.8% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.4–112.3 | LAL 50% | 1.99 / 2.01 | MIN +0.5 | 224.5 | MIN +1.5 covers 53%; o224.5 50% |
| Expected (weighted by chance each plays) | 112.5–112.7 | LAL 49% | 2.03 / 1.98 | MIN +0.5 | 225.5 | MIN +1.5 covers 54%; o224.5 51% |
| if Bones Hyland plays | 112.5–113.2 | LAL 48% | 2.10 / 1.91 | MIN -1.5 | 225.5 | MIN +1.5 covers 55%; o224.5 52% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bones Hyland (MIN) | Questionable | 55% | 25.7 | 16.5 | 3.1 | 4.3 | 3.0 | 1.0 | 0.3 | 2.0 | 23.9 | full tables below |

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic | 99% | 36.4<br><sub>37,38,37,-,-</sub> | 32.5<br><sub>26,45,27,-,-</sub> | 31.5 · –<br><sub>o 50% · u 50%</sub> | 7.0<br><sub>1,12,10,-,-</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 6.9<br><sub>9,11,8,-,-</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 4.1<br><sub>2,7,3,-,-</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.8 | 0.6 | 4.4 | 46.4 |
| Austin Reaves | 99% | 35.9<br><sub>40,38,39,35,36</sub> | 22.2<br><sub>18,19,26,34,31</sub> | 23.5 · –<br><sub>o 46% · u 54%</sub> | 4.2<br><sub>0,4,5,3,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.7<br><sub>4,4,6,7,10</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>3,2,2,0,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.4 | 3.1 | 31.0 |
| Walker Kessler | 99% | 31.0<br><sub>32,32,33,35,34</sub> | 10.4<br><sub>10,11,6,12,10</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 10.7<br><sub>12,10,11,12,10</sub> | 10.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>1,0,6,4,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.1 | 1.5 | 23.0 |
| Quentin Grimes | 99% | 28.9<br><sub>22,32,21,39,40</sub> | 11.2<br><sub>6,14,14,24,19</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>1,2,1,2,8</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>4,4,2,3,5</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.4<br><sub>1,2,2,2,5</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.4 | 1.6 | 16.8 |
| Jake LaRavia | 99% | 24.0<br><sub>25,19,21,24,29</sub> | 6.2<br><sub>5,2,11,2,15</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>7,4,2,4,8</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>2,2,1,3,3</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.6<br><sub>1,0,2,0,2</sub> |  | 1.2 | 0.5 | 1.0 | 11.7 |
| Matisse Thybulle | 99% | 21.6<br><sub>22,11,25,26,27</sub> | 5.5<br><sub>14,2,3,10,9</sub> | 5.5 · –<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>4,1,3,5,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9<br><sub>0,0,2,3,0</sub> |  | 0.8<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 30% · u 70%</sub> | 2.0 | 0.7 | 0.8 | 8.9 |
| Ziaire Williams | 99% | 17.7<br><sub>17,25,26,21,17</sub> | 6.2<br><sub>7,20,17,5,4</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>5,4,3,2,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9<br><sub>0,1,2,0,3</sub> |  | 0.8<br><sub>1,5,5,1,0</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 0.9 | 0.2 | 0.7 | 9.2 |
| Sandro Mamukelashvili | 99% | 17.4<br><sub>28,17,14,17,22</sub> | 6.6<br><sub>17,7,6,10,9</sub> |  | 3.5<br><sub>6,2,6,1,3</sub> |  | 1.0<br><sub>2,1,0,0,1</sub> |  | 0.7<br><sub>5,1,1,2,0</sub> |  | 0.6 | 0.5 | 0.7 | 11.1 |
| Collin Sexton | 99% | 15.8<br><sub>10,12,11,20,18</sub> | 8.7<br><sub>2,9,7,16,9</sub> |  | 1.7<br><sub>2,3,1,3,1</sub> |  | 1.6<br><sub>0,2,0,2,4</sub> |  | 0.8<br><sub>0,0,1,1,3</sub> |  | 0.6 | 0.2 | 1.3 | 12.0 |
| Arthur Kaluma | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Carson Cooper | 38% | 7.0<br><sub>-,-,-,13,-</sub> | 2.1<br><sub>-,-,-,4,-</sub> |  | 2.0<br><sub>-,-,-,4,-</sub> |  | 0.9<br><sub>-,-,-,4,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.1 |
| Jarred Vanderbilt | 80% | 7.0<br><sub>8,9,9,-,4</sub> | 1.5<br><sub>0,0,0,-,2</sub> |  | 1.9<br><sub>3,3,0,-,3</sub> |  | 0.4<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.8 |
| Adou Thiero | 67% | 6.9<br><sub>-,6,4,9,11</sub> | 1.9<br><sub>-,0,0,2,3</sub> |  | 1.5<br><sub>-,0,1,2,1</sub> |  | 0.5<br><sub>-,0,0,0,1</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 3.9 |
| Kevon Looney | 16% | 6.5<br><sub>-,-,-,-,-</sub> | 1.3<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 3.9 |
| Jaden Hardy | 16% | 6.1<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.0 | 0.4 | 4.6 |
| Chris Manon | 52% | 5.3<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.7 |

</details>

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 99% | 37.0<br><sub>29,34,35,36,36</sub> | 20.5<br><sub>10,10,21,23,18</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>2,2,5,2,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 5.0<br><sub>2,3,2,8,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>0,2,1,4,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4 | 0.3 | 2.4 | 29.6 |
| Jaden McDaniels | 88% | 36.7<br><sub>37,-,39,30,39</sub> | 18.7<br><sub>11,-,7,11,21</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 6.5<br><sub>12,-,5,4,13</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 4.0<br><sub>7,-,7,4,7</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>1,-,0,1,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.5 | 0.9 | 2.6 | 29.3 |
| Jonathan Kuminga | 97% | 34.6<br><sub>34,38,28,35,29</sub> | 16.7<br><sub>16,21,9,25,7</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>9,5,4,6,3</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>4,3,2,2,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.6<br><sub>2,1,1,5,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.6 | 2.3 | 25.2 |
| Rudy Gobert | 91% | 34.5<br><sub>-,32,36,35,36</sub> | 11.5<br><sub>-,9,11,12,9</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 11.9<br><sub>-,7,13,9,12</sub> | 10.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>-,2,1,6,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.0<br><sub>-,0,0,0,0</sub> |  | 1.0 | 1.2 | 1.5 | 25.7 |
| LaMelo Ball | 99% | 33.8<br><sub>-,-,-,-,30</sub> | 22.4<br><sub>-,-,-,-,29</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>-,-,-,-,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 7.4<br><sub>-,-,-,-,7</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>-,-,-,-,7</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.5 | 0.3 | 3.9 | 34.8 |
| Trey Lyles | 99% | 26.3<br><sub>20,36,23,29,18</sub> | 9.0<br><sub>5,17,10,2,11</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 5.9<br><sub>3,10,7,6,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>0,0,1,0,0</sub> |  | 1.3<br><sub>1,3,2,0,2</sub> |  | 0.8 | 0.4 | 0.9 | 16.2 |
| Zyon Pullin | 88% | 18.1<br><sub>16,9,17,25,15</sub> | 7.7<br><sub>8,3,12,25,4</sub> |  | 2.0<br><sub>2,1,3,1,1</sub> |  | 2.5<br><sub>3,0,1,4,3</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.7 | 0.1 | 1.1 | 12.1 |
| Jaylen Clark | 72% | 14.0<br><sub>-,-,-,-,-</sub> | 4.6<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.1 | 0.5 | 7.2 |
| Johni Broome | 58% | 9.8<br><sub>-,-,12,13,4</sub> | 3.3<br><sub>-,-,2,5,0</sub> |  | 2.5<br><sub>-,-,5,3,0</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.2 | 0.6 | 6.1 |
| Cody Williams | 52% | 8.1<br><sub>9,10,-,2,-</sub> | 0.8<br><sub>0,2,-,0,-</sub> |  | 1.1<br><sub>2,0,-,0,-</sub> |  | 0.3<br><sub>0,1,-,0,-</sub> |  | 0.0<br><sub>0,0,-,0,-</sub> |  | 0.3 | 0.2 | 0.4 | 2.1 |
| Rocco Zikarsky | 35% | 7.3<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.7 | 0.4 | 5.0 |
| Isaiah Evans | 38% | 6.6<br><sub>-,-,-,2,-</sub> | 5.6<br><sub>-,-,-,0,-</sub> |  | 1.2<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 7.2 |

</details>

<details><summary>if Bones Hyland plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic (LAL) | 99% | 36.3<br><sub>37,38,37,-,-</sub> | 32.3<br><sub>26,45,27,-,-</sub> | 31.5 · –<br><sub>o 50% · u 50%</sub> | 7.0<br><sub>1,12,10,-,-</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 6.9<br><sub>9,11,8,-,-</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 4.1<br><sub>2,7,3,-,-</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.8 | 0.5 | 4.4 | 46.2 |
| Austin Reaves (LAL) | 99% | 35.9<br><sub>40,38,39,35,36</sub> | 22.3<br><sub>18,19,26,34,31</sub> | 23.5 · –<br><sub>o 46% · u 54%</sub> | 4.2<br><sub>0,4,5,3,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.7<br><sub>4,4,6,7,10</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>3,2,2,0,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.5 | 3.1 | 31.2 |
| Walker Kessler (LAL) | 99% | 31.0<br><sub>32,32,33,35,34</sub> | 10.5<br><sub>10,11,6,12,10</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 10.7<br><sub>12,10,11,12,10</sub> | 10.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>1,0,6,4,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.2 | 1.5 | 23.1 |
| Quentin Grimes (LAL) | 99% | 29.0<br><sub>22,32,21,39,40</sub> | 11.2<br><sub>6,14,14,24,19</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>1,2,1,2,8</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>4,4,2,3,5</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.4<br><sub>1,2,2,2,5</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.4 | 1.6 | 16.8 |
| Jake LaRavia (LAL) | 99% | 24.0<br><sub>25,19,21,24,29</sub> | 6.3<br><sub>5,2,11,2,15</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>7,4,2,4,8</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>2,2,1,3,3</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.6<br><sub>1,0,2,0,2</sub> |  | 1.2 | 0.5 | 0.9 | 11.8 |
| Matisse Thybulle (LAL) | 99% | 21.7<br><sub>22,11,25,26,27</sub> | 5.6<br><sub>14,2,3,10,9</sub> | 5.5 · –<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>4,1,3,5,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9<br><sub>0,0,2,3,0</sub> |  | 0.8<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 30% · u 70%</sub> | 2.0 | 0.7 | 0.8 | 8.9 |
| Ziaire Williams (LAL) | 99% | 17.7<br><sub>17,25,26,21,17</sub> | 6.2<br><sub>7,20,17,5,4</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>5,4,3,2,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9<br><sub>0,1,2,0,3</sub> |  | 0.8<br><sub>1,5,5,1,0</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 0.9 | 0.2 | 0.7 | 9.2 |
| Sandro Mamukelashvili (LAL) | 99% | 17.4<br><sub>28,17,14,17,22</sub> | 6.6<br><sub>17,7,6,10,9</sub> |  | 3.5<br><sub>6,2,6,1,3</sub> |  | 1.0<br><sub>2,1,0,0,1</sub> |  | 0.7<br><sub>5,1,1,2,0</sub> |  | 0.6 | 0.5 | 0.7 | 11.1 |
| Collin Sexton (LAL) | 99% | 15.7<br><sub>10,12,11,20,18</sub> | 8.7<br><sub>2,9,7,16,9</sub> |  | 1.7<br><sub>2,3,1,3,1</sub> |  | 1.6<br><sub>0,2,0,2,4</sub> |  | 0.8<br><sub>0,0,1,1,3</sub> |  | 0.6 | 0.2 | 1.3 | 11.9 |
| AK Okereke (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Arthur Kaluma (LAL) | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Jarred Vanderbilt (LAL) | 80% | 7.0<br><sub>8,9,9,-,4</sub> | 1.5<br><sub>0,0,0,-,2</sub> |  | 1.9<br><sub>3,3,0,-,3</sub> |  | 0.4<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 3.8 |
| Carson Cooper (LAL) | 38% | 6.9<br><sub>-,-,-,13,-</sub> | 2.1<br><sub>-,-,-,4,-</sub> |  | 2.0<br><sub>-,-,-,4,-</sub> |  | 0.9<br><sub>-,-,-,4,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.0 |
| Adou Thiero (LAL) | 67% | 6.9<br><sub>-,6,4,9,11</sub> | 1.9<br><sub>-,0,0,2,3</sub> |  | 1.5<br><sub>-,0,1,2,1</sub> |  | 0.5<br><sub>-,0,0,0,1</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 3.9 |
| Kevon Looney (LAL) | 16% | 6.6<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.0 |
| Jaden Hardy (LAL) | 16% | 6.0<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.0 | 0.4 | 4.3 |
| Chris Manon (LAL) | 52% | 5.3<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 2.7 |
| Ayo Dosunmu (MIN) | 99% | 35.5<br><sub>29,34,35,36,36</sub> | 18.4<br><sub>10,10,21,23,18</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>2,2,5,2,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.1<br><sub>2,3,2,8,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>0,2,1,4,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.3 | 2.2 | 26.5 |
| Jaden McDaniels (MIN) | 88% | 35.2<br><sub>37,-,39,30,39</sub> | 16.8<br><sub>11,-,7,11,21</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>12,-,5,4,13</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 3.6<br><sub>7,-,7,4,7</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>1,-,0,1,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.4 | 0.8 | 2.2 | 26.7 |
| Jonathan Kuminga (MIN) | 97% | 33.2<br><sub>34,38,28,35,29</sub> | 14.5<br><sub>16,21,9,25,7</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 5.6<br><sub>9,5,4,6,3</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>4,3,2,2,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.5<br><sub>2,1,1,5,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.5 | 2.1 | 22.5 |
| Rudy Gobert (MIN) | 91% | 32.9<br><sub>-,32,36,35,36</sub> | 10.7<br><sub>-,9,11,12,9</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 11.1<br><sub>-,7,13,9,12</sub> | 10.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>-,2,1,6,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.9 | 1.2 | 1.4 | 23.9 |
| LaMelo Ball (MIN) | 99% | 31.4<br><sub>-,-,-,-,30</sub> | 19.4<br><sub>-,-,-,-,29</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>-,-,-,-,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 6.5<br><sub>-,-,-,-,7</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>-,-,-,-,7</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.2 | 3.4 | 30.7 |
| Bones Hyland (MIN) | 100% | 25.7<br><sub>25,28,25,34,25</sub> | 16.5<br><sub>32,17,21,28,20</sub> |  | 3.1<br><sub>2,5,3,5,8</sub> |  | 4.3<br><sub>3,4,1,6,5</sub> |  | 3.0<br><sub>8,3,6,7,4</sub> |  | 1.0 | 0.3 | 2.0 | 23.9 |
| Trey Lyles (MIN) | 99% | 23.0<br><sub>20,36,23,29,18</sub> | 7.7<br><sub>5,17,10,2,11</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>3,10,7,6,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.1<br><sub>0,0,1,0,0</sub> |  | 1.1<br><sub>1,3,2,0,2</sub> |  | 0.7 | 0.3 | 0.8 | 14.0 |
| Zyon Pullin (MIN) | 88% | 15.7<br><sub>16,9,17,25,15</sub> | 6.6<br><sub>8,3,12,25,4</sub> |  | 1.7<br><sub>2,1,3,1,1</sub> |  | 2.0<br><sub>3,0,1,4,3</sub> |  | 0.2<br><sub>0,0,0,1,0</sub> |  | 0.6 | 0.1 | 0.9 | 10.3 |
| Jaylen Clark (MIN) | 72% | 11.3<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.1 | 0.4 | 5.8 |
| Johni Broome (MIN) | 58% | 8.2<br><sub>-,-,12,13,4</sub> | 2.8<br><sub>-,-,2,5,0</sub> |  | 2.1<br><sub>-,-,5,3,0</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.3 | 0.2 | 0.5 | 5.2 |
| Cody Williams (MIN) | 52% | 6.4<br><sub>9,10,-,2,-</sub> | 0.6<br><sub>0,2,-,0,-</sub> |  | 0.8<br><sub>2,0,-,0,-</sub> |  | 0.2<br><sub>0,1,-,0,-</sub> |  | 0.0<br><sub>0,0,-,0,-</sub> |  | 0.2 | 0.2 | 0.3 | 1.7 |
| Rocco Zikarsky (MIN) | 35% | 6.1<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.5 | 0.4 | 4.2 |
| Isaiah Evans (MIN) | 38% | 5.5<br><sub>-,-,-,2,-</sub> | 4.7<br><sub>-,-,-,0,-</sub> |  | 1.1<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 6.1 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-16/`._
