# NBA model · Mon 14 Dec 2026 (US date)

Updated **Tue 15 Dec, 01:08 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-14/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bones Hyland PTS over 19.5 (20+) | MIN @ UTA | draftkings | 3.66 | 3.47 | 2.54 | 39.4% | 25.5% | 28.8% | +5.4% | +44.1% | 0.5% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaren Jackson Jr. PRA over 29.5 (30+) | MIN @ UTA | draftkings | 13.40 | 11.63 | 7.21 | 13.9% | 7.0% | 8.6% | +15.3% | +85.9% | 0.3% |
| Devin Booker PA over 49.5 (50+) | ATL @ PHX | draftkings | 26.00 | 22.57 | 14.03 | 7.1% | 3.6% | 4.4% | +15.1% | +85.3% | 0.1% |
| Jaren Jackson Jr. PA over 24.5 (25+) | MIN @ UTA | draftkings | 14.40 | 12.64 | 8.01 | 12.5% | 6.5% | 7.9% | +13.8% | +79.8% | 0.3% |
| Bones Hyland PTS over 29.5 (30+) | MIN @ UTA | draftkings | 18.20 | 16.00 | 10.13 | 9.9% | 5.1% | 6.2% | +13.8% | +79.6% | 0.2% |
| Jaren Jackson Jr. PR over 24.5 (25+) | MIN @ UTA | draftkings | 8.40 | 7.39 | 4.69 | 21.3% | 11.1% | 13.5% | +13.7% | +79.2% | 0.5% |
| Jaren Jackson Jr. PTS over 24.5 (25+) | MIN @ UTA | draftkings | 21.00 | 18.52 | 11.80 | 8.5% | 4.5% | 5.4% | +13.4% | +78.0% | 0.2% |
| Jaren Jackson Jr. PRA over 24.5 (25+) | MIN @ UTA | draftkings | 6.36 | 5.62 | 3.60 | 27.8% | 14.7% | 17.8% | +13.1% | +76.8% | 0.6% |
| Devin Booker PA over 44.5 (45+) | ATL @ PHX | draftkings | 13.40 | 11.89 | 7.66 | 13.1% | 7.0% | 8.4% | +12.7% | +75.0% | 0.3% |
| Jaren Jackson Jr. PTS over 19.5 (20+) | MIN @ UTA | draftkings | 8.60 | 7.67 | 4.99 | 20.0% | 10.9% | 13.0% | +12.0% | +72.2% | 0.4% |
| Jaren Jackson Jr. PR over 29.5 (30+) | MIN @ UTA | draftkings | 17.40 | 15.58 | 10.18 | 9.8% | 5.4% | 6.4% | +11.8% | +71.0% | 0.2% |
| Jaren Jackson Jr. PA over 19.5 (20+) | MIN @ UTA | draftkings | 6.22 | 5.57 | 3.64 | 27.5% | 15.0% | 18.0% | +11.7% | +70.7% | 0.6% |
| Bones Hyland PTS over 24.5 (25+) | MIN @ UTA | draftkings | 8.10 | 7.28 | 4.80 | 20.8% | 11.5% | 13.7% | +11.2% | +68.7% | 0.4% |
| Bones Hyland PR over 29.5 (30+) | MIN @ UTA | draftkings | 10.00 | 9.01 | 5.96 | 16.8% | 9.3% | 11.1% | +11.0% | +67.7% | 0.3% |
| Devin Booker PTS over 39.5 (40+) | ATL @ PHX | draftkings | 16.20 | 14.68 | 9.81 | 10.2% | 5.8% | 6.8% | +10.4% | +65.1% | 0.2% |
| Devin Booker AST over 9.5 (10+) | ATL @ PHX | draftkings | 14.40 | 13.05 | 8.74 | 11.4% | 6.5% | 7.7% | +10.3% | +64.7% | 0.2% |
| Bones Hyland PR over 34.5 (35+) | MIN @ UTA | draftkings | 19.80 | 18.08 | 12.29 | 8.1% | 4.7% | 5.5% | +9.4% | +61.1% | 0.1% |
| Austin Reaves PTS over 49.5 (50+) | NOP @ LAL | draftkings | 26.00 | 24.04 | 16.67 | 6.0% | 3.6% | 4.2% | +8.2% | +55.9% | 0.1% |
| Jaren Jackson Jr. PRA over 34.5 (35+) | MIN @ UTA | draftkings | 24.00 | 22.22 | 15.46 | 6.5% | 3.9% | 4.5% | +8.0% | +55.3% | 0.1% |
| Austin Reaves PRA over 59.5 (60+) | NOP @ LAL | draftkings | 18.20 | 16.86 | 11.77 | 8.5% | 5.1% | 5.9% | +7.9% | +54.7% | 0.1% |
| Bones Hyland PR over 24.5 (25+) | MIN @ UTA | draftkings | 4.74 | 4.41 | 3.10 | 32.3% | 19.7% | 22.7% | +7.5% | +53.0% | 0.5% |
| Austin Reaves PTS over 44.5 (45+) | NOP @ LAL | draftkings | 13.80 | 12.95 | 9.26 | 10.8% | 6.8% | 7.7% | +6.6% | +49.0% | 0.1% |
| Nickeil Alexander-Walker PA over 39.5 (40+) | ATL @ PHX | draftkings | 14.20 | 13.37 | 9.64 | 10.4% | 6.6% | 7.5% | +6.2% | +47.2% | 0.1% |
| Jaren Jackson Jr. REB over 5.5 (6+) | MIN @ UTA | draftkings | 4.91 | 4.63 | 3.34 | 30.0% | 19.0% | 21.6% | +6.1% | +47.2% | 0.4% |
| Nickeil Alexander-Walker PR over 39.5 (40+) | ATL @ PHX | draftkings | 13.20 | 12.44 | 8.98 | 11.1% | 7.1% | 8.0% | +6.1% | +47.0% | 0.1% |
| Jaren Jackson Jr. REB over 7.5 (8+) | MIN @ UTA | draftkings | 12.60 | 11.88 | 8.58 | 11.7% | 7.4% | 8.4% | +6.0% | +46.8% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaren Jackson Jr. PR over 19.5 (20+) | MIN @ UTA | draftkings | 3.99 | 3.65 | 2.48 | 40.3% | 23.4% | 27.4% | +9.3% | +60.7% | 0.8% |
| Jaren Jackson Jr. PRA over 19.5 (20+) | MIN @ UTA | draftkings | 3.17 | 2.94 | 2.05 | 48.8% | 29.5% | 34.1% | +7.9% | +54.8% | 0.9% |
| Jaren Jackson Jr. PTS over 14.5 (15+) | MIN @ UTA | draftkings | 3.61 | 3.36 | 2.37 | 42.1% | 25.9% | 29.7% | +7.3% | +52.0% | 0.7% |
| Jaren Jackson Jr. PA over 14.5 (15+) | MIN @ UTA | draftkings | 2.82 | 2.66 | 1.93 | 51.9% | 33.1% | 37.6% | +5.9% | +46.2% | 0.8% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| ATL @ PHX | Tue 15 Dec 13:00 | 115.1–113.1 | ATL 56% | 1.79 / 2.27 | PHX +2.5 | 228.5 | PHX -1.5 covers 41%; o222.5 62% |
| MIN @ UTA | Tue 15 Dec 13:00 | 119.7–115.0 | MIN 63% | 1.58 / 2.73 | UTA +4.5 | 234.5 | UTA +5.5 covers 52%; o228.5 63% |
| NOP @ LAL | Tue 15 Dec 14:00 | 111.7–119.9 | NOP 29% | 3.50 / 1.40 | LAL -8.5 | 231.5 | LAL -7.5 covers 52%; o225.5 63% |

### ATL @ PHX
Out: Luke Kennard (PHX), Pat Spencer (PHX), Mark Williams (PHX), Mouhamed Gueye (ATL), Jalen Johnson (ATL), CJ McCollum (ATL), Asa Newell (ATL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Collin Gillespie PTS under 10.5 | ATL @ PHX | draftkings | 1.98 | 1.92 | 1.95 | 51.2% | 52.4% | 52.1% | +3.2% | +1.4% | 0.8% |
| Kingston Flemings PTS under 10.5 | ATL @ PHX | draftkings | 1.95 | 1.94 | 1.86 | 53.8% | 50.9% | 51.6% | +0.7% | +5.0% | 0.2% |

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels | 99% | 34.7<br><sub>35,36,38,36,27</sub> | 11.9<br><sub>0,16,17,11,2</sub> | 11.5 · 11.5<br><sub>o 49% · u 51%</sub> | 8.0<br><sub>10,7,10,10,4</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 5.9<br><sub>5,6,3,4,3</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 0.6<br><sub>0,0,1,0,0</sub> |  | 2.6 | 0.4 | 1.9 | 25.8 |
| Nickeil Alexander-Walker | 99% | 34.2<br><sub>31,32,31,36,34</sub> | 23.4<br><sub>17,9,21,20,24</sub> | 21.5 · 22.5<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>2,2,3,6,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>3,3,2,4,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.0<br><sub>2,0,3,1,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.5 | 2.2 | 30.5 |
| Onyeka Okongwu | 99% | 33.7<br><sub>34,31,28,37,25</sub> | 16.2<br><sub>15,11,10,19,22</sub> | 15.5 · 14.5<br><sub>o 51% · u 49%</sub> | 8.3<br><sub>10,3,4,14,5</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>2,1,2,8,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>1,1,0,5,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.1 | 1.0 | 1.8 | 27.6 |
| Aaron Wiggins | 99% | 30.9<br><sub>21,26,31,34,35</sub> | 17.2<br><sub>11,16,18,16,12</sub> | 15.5 · 16.5<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>3,4,7,0,7</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>1,1,3,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>2,3,2,4,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.4 | 1.8 | 23.6 |
| Kingston Flemings | 88% | 30.7<br><sub>21,25,31,25,39</sub> | 10.7<br><sub>2,11,4,5,16</sub> | 10.5 · 10.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>4,5,6,0,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 6.0<br><sub>3,4,9,3,17</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 0.7<br><sub>0,0,0,1,0</sub> | 0.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.3 | 2.5 | 20.4 |
| Luguentz Dort | 99% | 23.5<br><sub>32,24,4,-,-</sub> | 9.4<br><sub>17,7,3,-,-</sub> | 9.5 · 9.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>4,0,0,-,-</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.2<br><sub>1,1,0,-,-</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>2,1,1,-,-</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.2 | 0.9 | 13.5 |
| Zuby Ejiofor | 96% | 22.9<br><sub>14,17,20,11,27</sub> | 7.6<br><sub>6,7,2,1,13</sub> |  | 5.1<br><sub>5,5,4,1,8</sub> |  | 1.8<br><sub>1,4,3,0,0</sub> |  | 0.7<br><sub>0,0,0,0,2</sub> |  | 0.7 | 0.3 | 0.9 | 14.5 |
| Corey Kispert | 91% | 21.6<br><sub>14,15,19,24,20</sub> | 11.3<br><sub>3,16,7,11,10</sub> |  | 3.6<br><sub>0,2,6,8,8</sub> |  | 1.6<br><sub>1,0,1,0,1</sub> |  | 1.7<br><sub>1,4,1,1,2</sub> |  | 0.4 | 0.2 | 0.9 | 16.5 |
| Jock Landale | 52% | 17.5<br><sub>-,-,4,-,23</sub> | 8.6<br><sub>-,-,2,-,19</sub> |  | 4.7<br><sub>-,-,0,-,8</sub> |  | 1.5<br><sub>-,-,0,-,2</sub> |  | 0.8<br><sub>-,-,0,-,5</sub> |  | 0.4 | 0.4 | 1.0 | 14.8 |
| Jalen Wilson | 23% | 12.7<br><sub>-,-,-,-,-</sub> | 5.1<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.7 | 8.2 |
| RayJ Dennis | 35% | 8.1<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 6.0 |
| Dorian Finney-Smith | 30% | 7.6<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.7 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 37.3<br><sub>36,35,35,39,36</sub> | 26.1<br><sub>13,31,31,19,22</sub> | 24.5 · 24.5<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>2,5,0,3,0</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 6.1<br><sub>6,4,5,7,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>2,3,1,1,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.3 | 3.4 | 35.4 |
| Dillon Brooks | 99% | 32.8<br><sub>31,27,36,36,31</sub> | 19.5<br><sub>25,20,32,33,28</sub> | 18.5 · 18.5<br><sub>o 53% · u 47%</sub> | 4.0<br><sub>4,3,2,3,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>0,2,0,2,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 2.4<br><sub>3,2,3,5,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.2 | 1.9 | 25.6 |
| Miles Bridges | 99% | 29.9<br><sub>32,28,27,25,29</sub> | 14.4<br><sub>18,13,13,11,26</sub> | 14.5 · 14.5<br><sub>o 51% · u 49%</sub> | 6.4<br><sub>6,4,8,3,6</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>4,4,2,2,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>2,1,3,1,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.5 | 1.3 | 23.6 |
| Collin Gillespie | 99% | 28.1<br><sub>18,29,32,27,27</sub> | 11.1<br><sub>5,17,12,3,6</sub> | 10.5 · 10.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>1,8,6,0,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>0,4,8,3,8</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>1,3,3,1,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.2 | 1.6 | 19.0 |
| Dejounte Murray | 98% | 25.4<br><sub>-,-,-,18,20</sub> | 12.3<br><sub>-,-,-,12,8</sub> | 11.5 · 11.5<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>-,-,-,2,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 4.5<br><sub>-,-,-,2,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>-,-,-,1,0</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 1.4 | 0.3 | 2.2 | 21.1 |
| Jordan Goodwin | 99% | 22.8<br><sub>17,27,16,24,22</sub> | 8.9<br><sub>0,5,0,14,10</sub> | 7.5 · 7.5<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>2,7,4,8,2</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 2.4<br><sub>1,7,1,0,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3<br><sub>0,1,0,2,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.2 | 1.0 | 15.7 |
| Khaman Maluach | 99% | 20.9<br><sub>13,26,25,28,19</sub> | 7.4<br><sub>5,11,10,4,0</sub> | 8.5 · 7.5<br><sub>o 45% · u 55%</sub> | 7.1<br><sub>9,11,7,9,5</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 0.8<br><sub>0,0,3,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.1 | 1.2 | 15.2 |
| Oso Ighodaro | 99% | 20.9<br><sub>26,20,19,19,14</sub> | 5.9<br><sub>6,4,4,3,2</sub> |  | 4.7<br><sub>7,2,3,4,2</sub> |  | 2.4<br><sub>1,3,3,2,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.6 | 1.1 | 13.1 |
| Ryan Dunn | 99% | 16.7<br><sub>13,12,19,20,19</sub> | 4.6<br><sub>0,10,2,5,0</sub> |  | 3.6<br><sub>2,7,2,6,2</sub> |  | 1.1<br><sub>2,0,1,1,2</sub> |  | 0.5<br><sub>0,2,0,1,0</sub> |  | 0.7 | 0.4 | 0.5 | 9.4 |
| Drew Timme | 3% | 7.9 | 3.2 |  | 1.4 |  | 0.7 |  | 0.2 |  | 0.2 | 0.1 | 0.5 | 5.3 |
| Jamaree Bouyea | 64% | 7.5<br><sub>-,3,12,1,3</sub> | 3.0<br><sub>-,0,0,0,7</sub> |  | 0.9<br><sub>-,0,1,0,0</sub> |  | 1.1<br><sub>-,0,1,0,1</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 5.0 |
| Rasheer Fleming | 64% | 7.1<br><sub>-,2,2,1,3</sub> | 2.7<br><sub>-,0,2,0,2</sub> |  | 1.2<br><sub>-,1,0,0,0</sub> |  | 0.3<br><sub>-,0,0,0,0</sub> |  | 0.2<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.3 | 4.2 |

</details>


### MIN @ UTA
Out: Josh Green (UTA), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN), Terrence Shannon Jr. (MIN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bones Hyland PTS over 14.5 (15+) | MIN @ UTA | sportsbet | 1.96 | 1.89 | 1.56 | 64.2% | 49.3% | 52.8% | +3.6% | +26.0% | 0.9% |
| Darryn Peterson PTS under 14.5 | MIN @ UTA | sportsbet | 1.96 | 1.90 | 1.64 | 60.9% | 50.0% | 52.6% | +3.1% | +19.4% | 0.8% |
| Keyonte George PTS under 18.5 | MIN @ UTA | betright | 2.00 | 1.98 | 1.70 | 58.8% | 47.8% | 50.4% | +0.8% | +17.7% | 0.2% |
| Jaden McDaniels STL over 1.5 (2+) | MIN @ UTA | draftkings | 2.60 | 2.59 | 2.15 | 46.5% | 36.2% | 38.6% | +0.3% | +20.9% | 0.1% |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 99% | 34.3<br><sub>37,29,34,35,36</sub> | 19.7<br><sub>6,10,10,21,23</sub> | 16.5 · 16.5<br><sub>o 54% · u 46%</sub> | 4.1<br><sub>4,2,2,5,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.0<br><sub>0,2,3,2,8</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>0,0,2,1,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.4 | 2.0 | 27.7 |
| Jaden McDaniels | 88% | 33.4<br><sub>30,37,-,39,30</sub> | 16.4<br><sub>17,11,-,7,11</sub> | 17.5 · 16.5<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>7,12,-,5,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>2,7,-,7,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>3,1,-,0,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.6 | 0.9 | 1.9 | 25.7 |
| Jonathan Kuminga | 96% | 32.8<br><sub>35,34,38,28,35</sub> | 15.8<br><sub>20,16,21,9,25</sub> | 14.5 · 14.5<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>7,9,5,4,6</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>4,4,3,2,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.3<br><sub>2,2,1,1,5</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.6 | 1.7 | 24.1 |
| Rudy Gobert | 88% | 31.5<br><sub>29,-,32,36,35</sub> | 9.7<br><sub>13,-,9,11,12</sub> | 9.5 · 9.5<br><sub>o 49% · u 51%</sub> | 10.0<br><sub>12,-,7,13,9</sub> | 10.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>3,-,2,1,6</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.9 | 1.4 | 1.2 | 21.9 |
| LaMelo Ball | 99% | 27.5<br><sub>-,-,-,-,-</sub> | 19.2<br><sub>-,-,-,-,-</sub> | 17.5 · 16.5<br><sub>o 53% · u 47%</sub> | 4.2<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 5.1<br><sub>-,-,-,-,-</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 3.1<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.4 | 0.2 | 2.7 | 28.5 |
| Bones Hyland | 99% | 26.8<br><sub>22,25,28,25,34</sub> | 18.4<br><sub>16,32,17,21,28</sub> | 14.5 · 14.5<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>5,2,5,3,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>8,3,4,1,6</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 3.2<br><sub>3,8,3,6,7</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.4 | 1.9 | 25.6 |
| Trey Lyles | 99% | 25.6<br><sub>24,20,36,23,29</sub> | 8.2<br><sub>11,5,17,10,2</sub> |  | 5.9<br><sub>9,3,10,7,6</sub> |  | 1.4<br><sub>3,0,0,1,0</sub> |  | 1.2<br><sub>3,1,3,2,0</sub> |  | 0.8 | 0.4 | 0.7 | 15.5 |
| Zyon Pullin | 88% | 17.1<br><sub>13,16,9,17,25</sub> | 8.1<br><sub>5,8,3,12,25</sub> |  | 2.1<br><sub>1,2,1,3,1</sub> |  | 2.1<br><sub>2,3,0,1,4</sub> |  | 0.3<br><sub>1,0,0,0,1</sub> |  | 0.6 | 0.1 | 0.9 | 12.3 |
| Joan Beringer | 64% | 17.0<br><sub>18,40,16,-,-</sub> | 5.5<br><sub>8,21,8,-,-</sub> | 5.5 · 5.5<br><sub>o 46% · u 54%</sub> | 5.8<br><sub>7,12,8,-,-</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 0.6<br><sub>0,4,1,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.6 | 1.6 | 0.6 | 11.9 |
| Johni Broome | 52% | 10.3<br><sub>-,-,-,12,13</sub> | 3.5<br><sub>-,-,-,2,5</sub> |  | 2.8<br><sub>-,-,-,5,3</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.3 | 0.5 | 6.9 |
| Cody Williams | 63% | 6.8<br><sub>4,9,10,-,2</sub> | 0.5<br><sub>0,0,2,-,0</sub> |  | 0.8<br><sub>0,2,0,-,0</sub> |  | 0.2<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 1.6 |
| Isaiah Evans | 38% | 5.6<br><sub>-,-,-,-,2</sub> | 5.0<br><sub>-,-,-,-,0</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 6.4 |

</details>

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 32.4<br><sub>40,40,36,36,32</sub> | 17.8<br><sub>18,19,22,26,12</sub> | 18.5 · 18.5<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>4,3,5,4,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 5.7<br><sub>5,3,7,13,8</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>2,1,1,4,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.2 | 3.1 | 27.2 |
| Darryn Peterson | 99% | 29.0<br><sub>40,37,30,34,34</sub> | 13.6<br><sub>19,22,21,6,11</sub> | 14.5 · 14.5<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>5,2,1,5,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.8<br><sub>4,3,6,5,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>2,1,2,0,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.8 | 2.1 | 21.1 |
| Lauri Markkanen | 98% | 27.4<br><sub>-,-,-,29,23</sub> | 17.0<br><sub>-,-,-,24,9</sub> | 17.5 · 17.5<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>-,-,-,5,4</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>-,-,-,0,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>-,-,-,3,0</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.5 | 1.6 | 24.3 |
| Ace Bailey | 99% | 26.3<br><sub>34,38,32,36,18</sub> | 11.2<br><sub>26,13,23,14,8</sub> | 11.5 · 10.5<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>6,8,5,2,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>0,4,2,1,0</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>3,1,2,2,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.8 | 1.6 | 17.1 |
| Jaren Jackson Jr. | 98% | 22.2<br><sub>-,-,-,-,-</sub> | 14.2<br><sub>-,-,-,-,-</sub> | 9.5 · 10.5<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 0.9 | 1.1 | 2.1 | 20.3 |
| Brice Sensabaugh | 99% | 21.4<br><sub>34,28,34,24,30</sub> | 12.1<br><sub>18,12,19,13,35</sub> | 10.5 · 11.5<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>4,0,4,3,9</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.7<br><sub>6,3,0,3,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>4,2,3,3,6</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.7 | 0.2 | 1.6 | 17.1 |
| Jusuf Nurkic | 96% | 20.7<br><sub>20,22,19,22,25</sub> | 8.5<br><sub>9,5,6,8,15</sub> | 6.5 · 6.5<br><sub>o 53% · u 47%</sub> | 8.0<br><sub>7,4,8,11,11</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>9,2,7,6,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 0.5<br><sub>1,0,0,0,1</sub> |  | 1.0 | 0.5 | 1.9 | 21.1 |
| Jaxson Hayes | 96% | 18.3<br><sub>28,25,26,26,19</sub> | 7.2<br><sub>6,16,18,19,5</sub> |  | 5.0<br><sub>10,10,9,2,9</sub> |  | 1.2<br><sub>3,3,2,4,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.8 | 0.9 | 13.4 |
| Svi Mykhailiuk | 67% | 16.1<br><sub>-,-,-,-,18</sub> | 5.9<br><sub>-,-,-,-,9</sub> |  | 1.8<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.9<br><sub>-,-,-,-,3</sub> |  | 0.4 | 0.1 | 0.8 | 9.0 |
| Cam Thomas | 96% | 11.8<br><sub>16,19,14,18,9</sub> | 6.8<br><sub>5,17,4,8,7</sub> |  | 1.3<br><sub>1,0,2,4,1</sub> |  | 1.5<br><sub>2,2,3,3,1</sub> |  | 0.5<br><sub>1,2,1,0,1</sub> |  | 0.3 | 0.1 | 0.9 | 9.5 |
| Isaiah Collier | 52% | 11.5<br><sub>-,-,18,-,10</sub> | 5.0<br><sub>-,-,11,-,3</sub> |  | 1.7<br><sub>-,-,4,-,1</sub> |  | 3.0<br><sub>-,-,5,-,5</sub> |  | 0.2<br><sub>-,-,2,-,1</sub> |  | 0.5 | 0.2 | 1.1 | 9.6 |
| Josh Okogie | 99% | 11.5<br><sub>16,17,13,6,14</sub> | 2.8<br><sub>3,5,2,0,0</sub> |  | 1.8<br><sub>2,3,0,0,2</sub> |  | 0.7<br><sub>1,1,3,0,3</sub> |  | 0.2<br><sub>1,1,0,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 5.2 |
| Kyle Filipowski | 91% | 8.6<br><sub>9,13,16,8,5</sub> | 4.6<br><sub>8,0,10,2,7</sub> |  | 2.9<br><sub>5,4,7,2,1</sub> |  | 1.0<br><sub>0,0,0,0,1</sub> |  | 0.3<br><sub>1,0,1,0,1</sub> |  | 0.3 | 0.2 | 0.7 | 8.4 |
| Mo Bamba | 64% | 7.9<br><sub>-,-,3,-,5</sub> | 2.5<br><sub>-,-,0,-,2</sub> |  | 2.5<br><sub>-,-,0,-,1</sub> |  | 0.4<br><sub>-,-,0,-,1</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.1 | 0.6 | 0.4 | 5.4 |

</details>


### NOP @ LAL
Out: Luka Doncic (LAL), Bennedict Mathurin (NOP), Karlo Matkovic (NOP), Jaron Pierre Jr. (NOP)

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Michael Porter Jr. | 97% | 34.4<br><sub>-,-,-,42,34</sub> | 20.0<br><sub>-,-,-,21,28</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>-,-,-,13,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>-,-,-,2,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.7<br><sub>-,-,-,3,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.3 | 2.4 | 28.8 |
| Zion Williamson | 93% | 32.8<br><sub>38,35,32,39,35</sub> | 20.9<br><sub>34,18,29,31,23</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 5.6<br><sub>12,5,9,5,3</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>5,5,3,6,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.5<br><sub>2,0,2,1,0</sub> |  | 1.4 | 0.7 | 2.7 | 29.8 |
| Jeremiah Fears | 99% | 28.9<br><sub>37,34,25,24,23</sub> | 14.2<br><sub>21,20,14,4,12</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>3,7,4,2,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 4.9<br><sub>6,10,3,2,4</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.2<br><sub>0,0,2,0,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.3 | 0.4 | 2.6 | 23.0 |
| Jalen Green | 99% | 27.4<br><sub>-,-,28,31,26</sub> | 13.2<br><sub>-,-,19,12,4</sub> | 14.5 · –<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>-,-,2,4,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.8<br><sub>-,-,1,4,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>-,-,3,2,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.2 | 2.1 | 19.3 |
| Saddiq Bey | 99% | 27.2<br><sub>29,32,27,32,16</sub> | 12.9<br><sub>12,20,7,11,7</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 4.1<br><sub>3,4,3,5,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>0,3,4,2,2</sub> |  | 1.7<br><sub>2,3,2,3,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.2 | 1.0 | 19.1 |
| Herbert Jones | 99% | 23.5<br><sub>-,-,15,29,24</sub> | 6.8<br><sub>-,-,3,3,8</sub> |  | 2.7<br><sub>-,-,3,3,3</sub> |  | 1.9<br><sub>-,-,1,1,1</sub> |  | 0.8<br><sub>-,-,1,1,1</sub> |  | 1.3 | 0.3 | 1.1 | 11.4 |
| Derik Queen | 99% | 22.3<br><sub>19,20,15,24,28</sub> | 11.1<br><sub>7,12,7,14,14</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 6.8<br><sub>4,10,4,5,10</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>3,1,2,1,5</sub> |  | 0.4<br><sub>1,0,0,0,0</sub> |  | 1.0 | 0.8 | 2.2 | 20.0 |
| Yves Missi | 98% | 18.2<br><sub>-,17,13,20,19</sub> | 5.3<br><sub>-,2,2,7,8</sub> | 4.5 · –<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>-,9,5,5,10</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 0.9<br><sub>-,1,0,0,2</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.8 | 12.5 |
| Bryce McGowens | 71% | 17.3<br><sub>34,31,15,-,23</sub> | 6.5<br><sub>18,22,10,-,13</sub> |  | 1.9<br><sub>2,6,1,-,2</sub> |  | 1.1<br><sub>2,3,0,-,3</sub> |  | 0.7<br><sub>4,3,2,-,2</sub> |  | 0.8 | 0.2 | 0.7 | 9.5 |
| Trendon Watford | 93% | 13.5<br><sub>22,18,18,14,11</sub> | 4.3<br><sub>7,2,3,4,5</sub> |  | 2.6<br><sub>6,4,5,0,3</sub> |  | 1.1<br><sub>2,1,2,0,1</sub> |  | 0.2<br><sub>1,0,0,0,1</sub> |  | 0.4 | 0.3 | 0.9 | 8.1 |
| DeAndre Jordan | 26% | 9.2<br><sub>26,-,-,-,-</sub> | 2.4<br><sub>3,-,-,-,-</sub> |  | 3.6<br><sub>11,-,-,-,-</sub> |  | 0.5<br><sub>1,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 6.5 |
| Terance Mann | 48% | 8.1<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.9 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves | 99% | 37.5<br><sub>37,40,38,39,35</sub> | 29.9<br><sub>27,18,19,26,34</sub> | 29.5 · –<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>8,0,4,5,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 6.7<br><sub>6,4,4,6,7</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>3,3,2,2,0</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.5 | 4.0 | 41.0 |
| Walker Kessler | 99% | 33.3<br><sub>35,32,32,33,35</sub> | 14.7<br><sub>11,10,11,6,12</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 13.4<br><sub>16,12,10,11,12</sub> | 12.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>2,1,0,6,4</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.0 | 2.3 | 2.0 | 30.5 |
| Quentin Grimes | 99% | 33.0<br><sub>24,22,32,21,39</sub> | 17.2<br><sub>7,6,14,14,24</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>1,1,2,1,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.1<br><sub>0,4,4,2,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>1,1,2,2,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.4 | 2.2 | 24.8 |
| Jake LaRavia | 99% | 25.7<br><sub>26,25,19,21,24</sub> | 7.2<br><sub>5,5,2,11,2</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>6,7,4,2,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>2,2,2,1,3</sub> |  | 0.7<br><sub>1,1,0,2,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 1.3 | 0.6 | 1.1 | 14.2 |
| Matisse Thybulle | 99% | 25.0<br><sub>23,22,11,25,26</sub> | 8.2<br><sub>3,14,2,3,10</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>2,4,1,3,5</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>0,0,0,2,3</sub> |  | 1.3<br><sub>1,2,0,1,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 2.2 | 0.8 | 1.2 | 12.8 |
| Ziaire Williams | 99% | 22.5<br><sub>20,17,25,26,21</sub> | 9.9<br><sub>5,7,20,17,5</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>4,5,4,3,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>0,0,1,2,0</sub> |  | 1.4<br><sub>1,1,5,5,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.3 | 1.1 | 14.3 |
| Collin Sexton | 99% | 20.2<br><sub>15,10,12,11,20</sub> | 13.8<br><sub>6,2,9,7,16</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>2,2,3,1,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.7<br><sub>1,0,2,0,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.4<br><sub>0,0,0,1,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.2 | 1.9 | 18.7 |
| Sandro Mamukelashvili | 99% | 19.4<br><sub>16,28,17,14,17</sub> | 9.4<br><sub>1,17,7,6,10</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>2,6,2,6,1</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>2,2,1,0,0</sub> |  | 1.1<br><sub>0,5,1,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.7 | 0.5 | 0.8 | 15.4 |
| Jarred Vanderbilt | 76% | 11.7<br><sub>9,8,9,9,-</sub> | 2.8<br><sub>0,0,0,0,-</sub> |  | 3.4<br><sub>1,3,3,0,-</sub> |  | 1.0<br><sub>0,0,0,1,-</sub> |  | 0.1<br><sub>0,0,0,0,-</sub> |  | 0.6 | 0.2 | 0.5 | 7.2 |
| Carson Cooper | 48% | 11.6<br><sub>-,-,-,-,13</sub> | 3.8<br><sub>-,-,-,-,4</sub> |  | 3.7<br><sub>-,-,-,-,4</sub> |  | 1.9<br><sub>-,-,-,-,4</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.3 | 0.7 | 9.4 |
| Cameron Carr | 38% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.2 |
| Kevon Looney | 16% | 8.6<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 3.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.3 | 5.9 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Arthur Kaluma | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Adou Thiero | 63% | 8.4<br><sub>-,-,6,4,9</sub> | 2.5<br><sub>-,-,0,0,2</sub> |  | 2.0<br><sub>-,-,0,1,2</sub> |  | 0.7<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.3 | 0.5 | 5.2 |
| Jaden Hardy | 23% | 7.6<br><sub>-,-,-,-,-</sub> | 4.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.7 |
| Chris Manon | 52% | 6.3<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 3.5 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-14/`._
