# NBA model · Tue 22 Dec 2026 (US date)

Updated **Wed 23 Dec, 01:14 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-22/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

_No long shots clear the edge threshold right now._

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| DAL @ GSW | Wed 23 Dec 14:30 | 111.7–112.9 | DAL 47% | 2.15 / 1.87 | GSW -1.5 | 224.5 | GSW +3.5 covers 62%; o221.5 56% |

### DAL @ GSW
Out: Jimmy Butler III (GSW), Stephen Curry (GSW), Draymond Green (GSW), Al Horford (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW), Kyrie Irving (DAL), Dereck Lively II (DAL), P.J. Washington (DAL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Yaxel Lendeborg 3PM under 1.5 | DAL @ GSW | draftkings | 2.34 | 2.34 | 1.91 | 52.4% | 39.9% | 42.8% | +0.1% | +22.7% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.7–112.9 | DAL 47% | 2.15 / 1.87 | GSW -1.5 | 224.5 | GSW +3.5 covers 62%; o221.5 56% |
| Expected (weighted by chance each plays) | 112.1–113.1 | DAL 47% | 2.12 / 1.90 | GSW -1.5 | 224.5 | GSW +3.5 covers 61%; o221.5 57% |
| if Naji Marshall plays | 113.0–111.7 | DAL 54% | 1.86 / 2.17 | GSW +1.5 | 224.5 | GSW +3.5 covers 55%; o221.5 57% |
| if De'Anthony Melton plays | 111.4–113.8 | DAL 43% | 2.32 / 1.76 | GSW -2.5 | 225.5 | GSW +3.5 covers 66%; o221.5 58% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naji Marshall (DAL) | Questionable | 55% | 25.5 | 12.6 | 3.4 | 3.0 | 1.0 | 1.4 | 0.1 | 1.7 | 19.0 | full tables below |
| Tobi Lawal (DAL) | Questionable | 55% | 9.1 | 3.0 | 1.8 | 0.7 | 0.2 | 0.3 | 0.1 | 0.3 | 5.5 | small |
| De'Anthony Melton (GSW) | Questionable | 55% | 25.7 | 12.3 | 3.9 | 3.9 | 2.0 | 1.6 | 0.5 | 2.0 | 20.1 | full tables below |

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg | 99% | 37.4<br><sub>37,38,41,39,33</sub> | 29.0<br><sub>25,35,35,19,48</sub> | 28.5 · –<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>8,7,7,13,7</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 9.0<br><sub>10,11,13,13,8</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>0,2,1,1,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.9 | 0.9 | 4.3 | 45.1 |
| Zaccharie Risacher | 99% | 30.9<br><sub>15,28,26,22,33</sub> | 12.7<br><sub>3,18,13,12,15</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>1,2,3,3,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>1,0,1,1,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.3<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.7 | 1.3 | 19.5 |
| Caleb Martin | 99% | 29.5<br><sub>16,28,36,24,28</sub> | 9.0<br><sub>7,4,11,2,7</sub> | 6.5 · –<br><sub>o 55% · u 45%</sub> | 4.2<br><sub>3,2,4,3,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>2,4,2,3,5</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>1,0,2,0,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.4 | 0.4 | 1.2 | 16.7 |
| Morez Johnson Jr. | 99% | 28.9<br><sub>18,22,30,8,35</sub> | 11.2<br><sub>9,2,12,3,14</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 6.1<br><sub>2,8,9,2,9</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 3.0<br><sub>2,1,1,1,5</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.5<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 35% · u 65%</sub> | 1.0 | 0.5 | 1.8 | 20.3 |
| Daniel Gafford | 99% | 27.8<br><sub>31,29,30,27,20</sub> | 13.2<br><sub>22,16,9,18,7</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 7.6<br><sub>9,11,7,8,5</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>1,1,3,0,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.5<br><sub>2,1,0,0,1</sub> | 0.5<br><sub>o 31% · u 69%</sub> | 1.0 | 1.3 | 1.6 | 23.0 |
| Santi Aldama | 99% | 26.6<br><sub>21,15,15,39,25</sub> | 12.5<br><sub>10,3,10,23,7</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 5.7<br><sub>3,1,1,9,8</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>1,3,0,5,4</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.6<br><sub>2,0,1,3,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.4 | 1.4 | 20.8 |
| Walter Clayton Jr. | 98% | 21.8<br><sub>4,21,9,15,19</sub> | 9.5<br><sub>8,16,5,11,14</sub> |  | 2.5<br><sub>0,2,0,1,0</sub> |  | 3.4<br><sub>0,1,2,4,2</sub> |  | 1.4<br><sub>2,2,1,3,2</sub> |  | 0.8 | 0.2 | 1.6 | 15.4 |
| Max Christie | 99% | 19.8<br><sub>14,12,4,12,12</sub> | 8.0<br><sub>3,6,0,3,3</sub> |  | 2.3<br><sub>1,1,1,1,2</sub> |  | 1.2<br><sub>1,0,0,0,0</sub> |  | 1.3<br><sub>1,2,0,1,0</sub> |  | 0.5 | 0.3 | 0.8 | 11.5 |
| Marcus Sasser | 63% | 14.1<br><sub>-,1,-,9,2</sub> | 5.2<br><sub>-,0,-,0,0</sub> |  | 1.2<br><sub>-,0,-,0,0</sub> |  | 1.7<br><sub>-,0,-,0,0</sub> |  | 0.7<br><sub>-,0,-,0,0</sub> |  | 0.5 | 0.1 | 0.8 | 8.1 |
| Sergio de Larrea | 58% | 13.9<br><sub>-,-,-,-,-</sub> | 5.5<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.8 | 9.2 |
| Moussa Cisse | 64% | 11.9<br><sub>2,1,-,19,10</sub> | 3.5<br><sub>0,2,-,2,3</sub> |  | 4.5<br><sub>1,0,-,9,6</sub> |  | 0.3<br><sub>0,0,-,0,1</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.7 | 0.6 | 8.3 |

</details>

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 99% | 35.5<br><sub>37,30,31,37,34</sub> | 19.9<br><sub>24,4,26,14,15</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 5.7<br><sub>6,6,4,6,5</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 5.5<br><sub>6,5,4,4,3</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>4,1,2,2,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.2 | 2.7 | 31.1 |
| Yaxel Lendeborg | 99% | 33.8<br><sub>36,33,29,29,34</sub> | 20.3<br><sub>27,12,15,6,26</sub> | 20.5 · –<br><sub>o 46% · u 54%</sub> | 7.2<br><sub>7,8,5,2,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 5.5<br><sub>9,3,4,6,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>3,2,1,0,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.8 | 3.5 | 33.0 |
| Gui Santos | 98% | 28.3<br><sub>25,22,25,27,24</sub> | 12.6<br><sub>6,6,16,12,2</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>1,2,2,4,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>4,3,2,2,3</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.4<br><sub>0,0,2,0,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.5 | 2.0 | 21.3 |
| Charles Bassey | 99% | 26.7<br><sub>24,15,19,24,29</sub> | 12.6<br><sub>12,5,4,8,13</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 9.7<br><sub>7,2,6,4,13</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>3,1,2,4,3</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.4 | 1.9 | 24.4 |
| Brandon Williams | 98% | 25.2<br><sub>13,15,17,18,19</sub> | 16.5<br><sub>2,22,11,12,11</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>0,1,3,0,3</sub> |  | 3.9<br><sub>0,0,1,2,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>0,3,1,0,0</sub> |  | 0.8 | 0.4 | 2.1 | 23.7 |
| Will Richard | 80% | 25.1<br><sub>-,-,21,13,16</sub> | 7.8<br><sub>-,-,6,12,3</sub> |  | 3.4<br><sub>-,-,3,1,6</sub> |  | 1.7<br><sub>-,-,0,1,0</sub> |  | 1.1<br><sub>-,-,0,4,1</sub> |  | 1.2 | 0.3 | 1.1 | 12.9 |
| Gary Payton II | 98% | 24.4<br><sub>10,14,17,24,19</sub> | 10.2<br><sub>0,4,4,18,11</sub> |  | 4.5<br><sub>4,1,4,3,7</sub> |  | 2.5<br><sub>2,3,1,3,5</sub> |  | 0.9<br><sub>0,0,0,2,1</sub> |  | 1.3 | 0.4 | 1.2 | 17.2 |
| Georges Niang | 99% | 24.0<br><sub>18,16,14,14,17</sub> | 9.9<br><sub>6,7,2,2,2</sub> |  | 3.2<br><sub>2,1,3,1,1</sub> |  | 1.9<br><sub>0,2,0,3,3</sub> |  | 1.6<br><sub>2,1,0,0,0</sub> |  | 0.5 | 0.2 | 1.3 | 15.1 |
| LJ Cryer | 48% | 17.4<br><sub>-,-,15,-,-</sub> | 8.5<br><sub>-,-,10,-,-</sub> |  | 1.5<br><sub>-,-,4,-,-</sub> |  | 1.8<br><sub>-,-,0,-,-</sub> |  | 1.6<br><sub>-,-,2,-,-</sub> |  | 0.5 | 0.1 | 0.9 | 11.7 |
| Graham Ike | 58% | 14.1<br><sub>2,-,6,-,-</sub> | 5.8<br><sub>0,-,1,-,-</sub> |  | 3.3<br><sub>0,-,1,-,-</sub> |  | 1.6<br><sub>0,-,2,-,-</sub> |  | 0.4<br><sub>0,-,0,-,-</sub> |  | 0.4 | 0.7 | 0.8 | 10.7 |
| Malevy Leons | 38% | 13.4<br><sub>-,-,7,-,-</sub> | 3.9<br><sub>-,-,6,-,-</sub> |  | 2.6<br><sub>-,-,0,-,-</sub> |  | 1.0<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,1,-,-</sub> |  | 0.7 | 0.6 | 0.7 | 7.5 |

</details>

<details><summary>if De'Anthony Melton plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 99% | 37.5<br><sub>37,38,41,39,33</sub> | 29.1<br><sub>25,35,35,19,48</sub> | 28.5 · –<br><sub>o 50% · u 50%</sub> | 7.2<br><sub>8,7,7,13,7</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 9.0<br><sub>10,11,13,13,8</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>0,2,1,1,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.9 | 1.0 | 4.4 | 45.2 |
| Zaccharie Risacher (DAL) | 99% | 30.8<br><sub>15,28,26,22,33</sub> | 12.7<br><sub>3,18,13,12,15</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>1,2,3,3,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>1,0,1,1,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.3<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.7 | 1.3 | 19.5 |
| Caleb Martin (DAL) | 99% | 29.5<br><sub>16,28,36,24,28</sub> | 8.9<br><sub>7,4,11,2,7</sub> | 6.5 · –<br><sub>o 55% · u 45%</sub> | 4.2<br><sub>3,2,4,3,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>2,4,2,3,5</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.1<br><sub>1,0,2,0,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.4 | 0.4 | 1.2 | 16.7 |
| Morez Johnson Jr. (DAL) | 99% | 28.8<br><sub>18,22,30,8,35</sub> | 11.2<br><sub>9,2,12,3,14</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 6.1<br><sub>2,8,9,2,9</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 3.0<br><sub>2,1,1,1,5</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.5<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 35% · u 65%</sub> | 1.0 | 0.5 | 1.8 | 20.3 |
| Daniel Gafford (DAL) | 99% | 27.8<br><sub>31,29,30,27,20</sub> | 13.2<br><sub>22,16,9,18,7</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 7.6<br><sub>9,11,7,8,5</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>1,1,3,0,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.5<br><sub>2,1,0,0,1</sub> | 0.5<br><sub>o 31% · u 69%</sub> | 1.0 | 1.3 | 1.5 | 22.9 |
| Santi Aldama (DAL) | 99% | 26.7<br><sub>21,15,15,39,25</sub> | 12.5<br><sub>10,3,10,23,7</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 5.6<br><sub>3,1,1,9,8</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>1,3,0,5,4</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.6<br><sub>2,0,1,3,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.4 | 1.4 | 20.8 |
| Walter Clayton Jr. (DAL) | 98% | 21.8<br><sub>4,21,9,15,19</sub> | 9.4<br><sub>8,16,5,11,14</sub> |  | 2.5<br><sub>0,2,0,1,0</sub> |  | 3.4<br><sub>0,1,2,4,2</sub> |  | 1.4<br><sub>2,2,1,3,2</sub> |  | 0.7 | 0.2 | 1.6 | 15.3 |
| Max Christie (DAL) | 99% | 19.8<br><sub>14,12,4,12,12</sub> | 8.0<br><sub>3,6,0,3,3</sub> |  | 2.3<br><sub>1,1,1,1,2</sub> |  | 1.2<br><sub>1,0,0,0,0</sub> |  | 1.3<br><sub>1,2,0,1,0</sub> |  | 0.6 | 0.3 | 0.8 | 11.5 |
| Marcus Sasser (DAL) | 63% | 14.1<br><sub>-,1,-,9,2</sub> | 5.2<br><sub>-,0,-,0,0</sub> |  | 1.2<br><sub>-,0,-,0,0</sub> |  | 1.7<br><sub>-,0,-,0,0</sub> |  | 0.7<br><sub>-,0,-,0,0</sub> |  | 0.5 | 0.1 | 0.8 | 8.1 |
| Sergio de Larrea (DAL) | 58% | 13.9<br><sub>-,-,-,-,-</sub> | 5.4<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.8 | 9.1 |
| Moussa Cisse (DAL) | 64% | 11.9<br><sub>2,1,-,19,10</sub> | 3.5<br><sub>0,2,-,2,3</sub> |  | 4.5<br><sub>1,0,-,9,6</sub> |  | 0.3<br><sub>0,0,-,0,1</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.7 | 0.6 | 8.3 |
| Brandin Podziemski (GSW) | 99% | 35.4<br><sub>37,30,31,37,34</sub> | 18.2<br><sub>24,4,26,14,15</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 5.5<br><sub>6,6,4,6,5</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 5.0<br><sub>6,5,4,4,3</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>4,1,2,2,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.2 | 2.3 | 28.6 |
| Yaxel Lendeborg (GSW) | 99% | 34.0<br><sub>36,33,29,29,34</sub> | 20.4<br><sub>27,12,15,6,26</sub> | 20.5 · –<br><sub>o 46% · u 54%</sub> | 7.3<br><sub>7,8,5,2,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 5.0<br><sub>9,3,4,6,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>3,2,1,0,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.9 | 3.4 | 32.8 |
| Gui Santos (GSW) | 98% | 26.8<br><sub>25,22,25,27,24</sub> | 11.6<br><sub>6,6,16,12,2</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>1,2,2,4,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>4,3,2,2,3</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.3<br><sub>0,0,2,0,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.4 | 1.7 | 19.6 |
| Charles Bassey (GSW) | 99% | 25.9<br><sub>24,15,19,24,29</sub> | 12.0<br><sub>12,5,4,8,13</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 9.4<br><sub>7,2,6,4,13</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>3,1,2,4,3</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.3 | 1.7 | 23.2 |
| De'Anthony Melton (GSW) | 100% | 25.7<br><sub>24,25,-,-,-</sub> | 12.3<br><sub>10,19,-,-,-</sub> | 10.5 · – | 3.9<br><sub>3,2,-,-,-</sub> | 3.5 | 3.9<br><sub>3,2,-,-,-</sub> | 3.5 | 2.0<br><sub>2,5,-,-,-</sub> | 2.5 | 1.6 | 0.5 | 2.0 | 20.1 |
| Brandon Williams (GSW) | 98% | 21.3<br><sub>13,15,17,18,19</sub> | 13.8<br><sub>2,22,11,12,11</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>0,1,3,0,3</sub> |  | 3.2<br><sub>0,0,1,2,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.0<br><sub>0,3,1,0,0</sub> |  | 0.7 | 0.4 | 1.7 | 19.8 |
| Gary Payton II (GSW) | 98% | 20.5<br><sub>10,14,17,24,19</sub> | 8.4<br><sub>0,4,4,18,11</sub> |  | 3.7<br><sub>4,1,4,3,7</sub> |  | 2.0<br><sub>2,3,1,3,5</sub> |  | 0.7<br><sub>0,0,0,2,1</sub> |  | 1.1 | 0.3 | 0.9 | 14.1 |
| Will Richard (GSW) | 80% | 20.3<br><sub>-,-,21,13,16</sub> | 6.2<br><sub>-,-,6,12,3</sub> |  | 2.7<br><sub>-,-,3,1,6</sub> |  | 1.3<br><sub>-,-,0,1,0</sub> |  | 0.8<br><sub>-,-,0,4,1</sub> |  | 1.0 | 0.2 | 0.8 | 10.2 |
| Georges Niang (GSW) | 99% | 19.8<br><sub>18,16,14,14,17</sub> | 8.1<br><sub>6,7,2,2,2</sub> |  | 2.6<br><sub>2,1,3,1,1</sub> |  | 1.5<br><sub>0,2,0,3,3</sub> |  | 1.2<br><sub>2,1,0,0,0</sub> |  | 0.4 | 0.2 | 0.9 | 12.2 |
| LJ Cryer (GSW) | 48% | 13.7<br><sub>-,-,15,-,-</sub> | 6.8<br><sub>-,-,10,-,-</sub> |  | 1.2<br><sub>-,-,4,-,-</sub> |  | 1.4<br><sub>-,-,0,-,-</sub> |  | 1.1<br><sub>-,-,2,-,-</sub> |  | 0.3 | 0.1 | 0.7 | 9.3 |
| Graham Ike (GSW) | 58% | 11.2<br><sub>2,-,6,-,-</sub> | 4.5<br><sub>0,-,1,-,-</sub> |  | 2.7<br><sub>0,-,1,-,-</sub> |  | 1.3<br><sub>0,-,2,-,-</sub> |  | 0.3<br><sub>0,-,0,-,-</sub> |  | 0.3 | 0.6 | 0.7 | 8.5 |
| Malevy Leons (GSW) | 38% | 9.6<br><sub>-,-,7,-,-</sub> | 2.8<br><sub>-,-,6,-,-</sub> |  | 1.9<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,1,-,-</sub> |  | 0.1<br><sub>-,-,1,-,-</sub> |  | 0.4 | 0.4 | 0.5 | 5.4 |

</details>

<details><summary>if Naji Marshall plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 99% | 37.0<br><sub>37,38,41,39,33</sub> | 28.1<br><sub>25,35,35,19,48</sub> | 28.5 · –<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>8,7,7,13,7</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 8.7<br><sub>10,11,13,13,8</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>0,2,1,1,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.9 | 0.9 | 3.9 | 43.9 |
| Zaccharie Risacher (DAL) | 99% | 29.6<br><sub>15,28,26,22,33</sub> | 11.4<br><sub>3,18,13,12,15</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>1,2,3,3,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>1,0,1,1,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.2<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.7 | 1.1 | 17.9 |
| Caleb Martin (DAL) | 99% | 28.7<br><sub>16,28,36,24,28</sub> | 8.3<br><sub>7,4,11,2,7</sub> | 6.5 · –<br><sub>o 55% · u 45%</sub> | 4.1<br><sub>3,2,4,3,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>2,4,2,3,5</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.1<br><sub>1,0,2,0,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.4 | 0.4 | 1.0 | 15.6 |
| Daniel Gafford (DAL) | 99% | 27.5<br><sub>31,29,30,27,20</sub> | 12.8<br><sub>22,16,9,18,7</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 7.6<br><sub>9,11,7,8,5</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>1,1,3,0,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.4<br><sub>2,1,0,0,1</sub> | 0.5<br><sub>o 31% · u 69%</sub> | 1.1 | 1.3 | 1.4 | 22.4 |
| Morez Johnson Jr. (DAL) | 99% | 26.4<br><sub>18,22,30,8,35</sub> | 9.9<br><sub>9,2,12,3,14</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 5.6<br><sub>2,8,9,2,9</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 2.6<br><sub>2,1,1,1,5</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.4<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 35% · u 65%</sub> | 0.9 | 0.4 | 1.7 | 18.1 |
| Naji Marshall (DAL) | 100% | 25.5<br><sub>19,19,29,25,23</sub> | 12.6<br><sub>9,3,24,15,10</sub> | 11.5 · – | 3.4<br><sub>1,3,0,4,5</sub> | 2.5 | 3.0<br><sub>1,2,1,1,2</sub> | 2.5 | 1.0<br><sub>1,0,3,1,0</sub> | 0.5 | 1.4 | 0.1 | 1.7 | 19.0 |
| Santi Aldama (DAL) | 99% | 24.3<br><sub>21,15,15,39,25</sub> | 11.2<br><sub>10,3,10,23,7</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>3,1,1,9,8</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>1,3,0,5,4</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.4<br><sub>2,0,1,3,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.8 | 0.4 | 1.2 | 18.6 |
| Walter Clayton Jr. (DAL) | 98% | 19.3<br><sub>4,21,9,15,19</sub> | 8.4<br><sub>8,16,5,11,14</sub> |  | 2.2<br><sub>0,2,0,1,0</sub> |  | 2.9<br><sub>0,1,2,4,2</sub> |  | 1.2<br><sub>2,2,1,3,2</sub> |  | 0.7 | 0.2 | 1.6 | 13.5 |
| Max Christie (DAL) | 99% | 16.7<br><sub>14,12,4,12,12</sub> | 6.5<br><sub>3,6,0,3,3</sub> |  | 1.9<br><sub>1,1,1,1,2</sub> |  | 1.0<br><sub>1,0,0,0,0</sub> |  | 1.0<br><sub>1,2,0,1,0</sub> |  | 0.5 | 0.2 | 0.7 | 9.4 |
| Marcus Sasser (DAL) | 63% | 11.1<br><sub>-,1,-,9,2</sub> | 4.1<br><sub>-,0,-,0,0</sub> |  | 1.0<br><sub>-,0,-,0,0</sub> |  | 1.3<br><sub>-,0,-,0,0</sub> |  | 0.5<br><sub>-,0,-,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 6.4 |
| Sergio de Larrea (DAL) | 58% | 10.9<br><sub>-,-,-,-,-</sub> | 4.3<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 7.2 |
| Moussa Cisse (DAL) | 64% | 10.1<br><sub>2,1,-,19,10</sub> | 3.0<br><sub>0,2,-,2,3</sub> |  | 3.9<br><sub>1,0,-,9,6</sub> |  | 0.3<br><sub>0,0,-,0,1</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.3 | 0.6 | 0.5 | 7.1 |
| Brandin Podziemski (GSW) | 99% | 35.5<br><sub>37,30,31,37,34</sub> | 19.7<br><sub>24,4,26,14,15</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 5.7<br><sub>6,6,4,6,5</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 5.5<br><sub>6,5,4,4,3</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>4,1,2,2,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.2 | 2.7 | 30.9 |
| Yaxel Lendeborg (GSW) | 99% | 33.8<br><sub>36,33,29,29,34</sub> | 20.4<br><sub>27,12,15,6,26</sub> | 20.5 · –<br><sub>o 46% · u 54%</sub> | 7.2<br><sub>7,8,5,2,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 5.4<br><sub>9,3,4,6,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>3,2,1,0,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.8 | 3.5 | 33.0 |
| Gui Santos (GSW) | 98% | 28.3<br><sub>25,22,25,27,24</sub> | 12.7<br><sub>6,6,16,12,2</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>1,2,2,4,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>4,3,2,2,3</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.4<br><sub>0,0,2,0,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.4 | 2.0 | 21.4 |
| Charles Bassey (GSW) | 99% | 26.7<br><sub>24,15,19,24,29</sub> | 12.5<br><sub>12,5,4,8,13</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 9.7<br><sub>7,2,6,4,13</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>3,1,2,4,3</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.4 | 1.9 | 24.2 |
| Will Richard (GSW) | 80% | 25.2<br><sub>-,-,21,13,16</sub> | 7.7<br><sub>-,-,6,12,3</sub> |  | 3.5<br><sub>-,-,3,1,6</sub> |  | 1.7<br><sub>-,-,0,1,0</sub> |  | 1.1<br><sub>-,-,0,4,1</sub> |  | 1.2 | 0.3 | 1.1 | 12.9 |
| Brandon Williams (GSW) | 98% | 25.2<br><sub>13,15,17,18,19</sub> | 16.4<br><sub>2,22,11,12,11</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>0,1,3,0,3</sub> |  | 3.9<br><sub>0,0,1,2,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>0,3,1,0,0</sub> |  | 0.9 | 0.4 | 2.1 | 23.6 |
| Gary Payton II (GSW) | 98% | 24.3<br><sub>10,14,17,24,19</sub> | 10.1<br><sub>0,4,4,18,11</sub> |  | 4.5<br><sub>4,1,4,3,7</sub> |  | 2.5<br><sub>2,3,1,3,5</sub> |  | 0.9<br><sub>0,0,0,2,1</sub> |  | 1.3 | 0.4 | 1.2 | 17.1 |
| Georges Niang (GSW) | 99% | 24.0<br><sub>18,16,14,14,17</sub> | 9.8<br><sub>6,7,2,2,2</sub> |  | 3.2<br><sub>2,1,3,1,1</sub> |  | 1.9<br><sub>0,2,0,3,3</sub> |  | 1.6<br><sub>2,1,0,0,0</sub> |  | 0.5 | 0.2 | 1.3 | 14.9 |
| LJ Cryer (GSW) | 48% | 17.6<br><sub>-,-,15,-,-</sub> | 8.5<br><sub>-,-,10,-,-</sub> |  | 1.5<br><sub>-,-,4,-,-</sub> |  | 1.8<br><sub>-,-,0,-,-</sub> |  | 1.5<br><sub>-,-,2,-,-</sub> |  | 0.5 | 0.1 | 0.9 | 11.8 |
| Graham Ike (GSW) | 58% | 14.2<br><sub>2,-,6,-,-</sub> | 5.8<br><sub>0,-,1,-,-</sub> |  | 3.3<br><sub>0,-,1,-,-</sub> |  | 1.7<br><sub>0,-,2,-,-</sub> |  | 0.4<br><sub>0,-,0,-,-</sub> |  | 0.5 | 0.7 | 0.8 | 10.8 |
| Malevy Leons (GSW) | 38% | 13.3<br><sub>-,-,7,-,-</sub> | 3.9<br><sub>-,-,6,-,-</sub> |  | 2.6<br><sub>-,-,0,-,-</sub> |  | 1.0<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,1,-,-</sub> |  | 0.7 | 0.6 | 0.6 | 7.5 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-22/`._
