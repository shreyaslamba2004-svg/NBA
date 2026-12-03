# NBA model · Wed 02 Dec 2026 (US date)

Updated **Thu 03 Dec, 01:09 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-02/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Precious Achiuwa PR over 24.5 (25+) | SAC @ PHX | draftkings | 15.40 | 11.98 | 6.05 | 16.5% | 6.1% | 8.3% | +28.6% | +154.7% | 0.5% |
| Precious Achiuwa REB over 9.5 (10+) | SAC @ PHX | draftkings | 13.00 | 10.31 | 5.34 | 18.7% | 7.2% | 9.7% | +26.2% | +143.5% | 0.5% |
| Precious Achiuwa REB over 11.5 (12+) | SAC @ PHX | draftkings | 27.00 | 22.52 | 12.58 | 8.0% | 3.5% | 4.4% | +19.9% | +114.6% | 0.2% |
| Precious Achiuwa PTS over 14.5 (15+) | SAC @ PHX | draftkings | 8.90 | 7.50 | 4.26 | 23.5% | 10.5% | 13.3% | +18.6% | +108.9% | 0.6% |
| Precious Achiuwa PTS over 19.5 (20+) | SAC @ PHX | draftkings | 26.00 | 22.12 | 12.78 | 7.8% | 3.6% | 4.5% | +17.4% | +103.5% | 0.2% |
| Maxime Raynaud PTS over 14.5 (15+) | SAC @ PHX | draftkings | 9.00 | 7.95 | 4.88 | 20.5% | 10.4% | 12.6% | +13.2% | +84.3% | 0.4% |
| Oso Ighodaro AST over 5.5 (6+) | SAC @ PHX | draftkings | 11.80 | 10.64 | 6.79 | 14.7% | 7.9% | 9.4% | +11.0% | +73.8% | 0.2% |
| Maxime Raynaud PTS over 19.5 (20+) | SAC @ PHX | draftkings | 26.00 | 24.57 | 17.38 | 5.8% | 3.6% | 4.1% | +5.7% | +49.6% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Precious Achiuwa PR over 14.5 (15+) | SAC @ PHX | draftkings | 2.66 | 2.40 | 1.54 | 64.9% | 35.1% | 41.6% | +10.7% | +72.5% | 1.6% |
| Precious Achiuwa REB over 5.5 (6+) | SAC @ PHX | draftkings | 2.59 | 2.40 | 1.62 | 61.9% | 36.1% | 41.7% | +8.0% | +60.2% | 1.3% |
| Precious Achiuwa PTS over 9.5 (10+) | SAC @ PHX | draftkings | 2.81 | 2.62 | 1.79 | 55.9% | 33.3% | 38.2% | +7.3% | +57.1% | 1.0% |
| Malik Monk PTS over 5.5 (6+) | SAC @ PHX | tab | 1.90 | 1.78 | 1.23 | 81.5% | 49.3% | 56.3% | +7.0% | +55.0% | 2.0% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| SAC @ PHX | Thu 03 Dec 13:00 | 105.8–115.1 | SAC 25% | 3.95 / 1.34 | PHX -9.5 | 220.5 | PHX -9.5 covers 49%; o220.5 51% |
| MIN @ LAC | Thu 03 Dec 14:30 | 111.7–110.2 | MIN 54% | 1.85 / 2.17 | LAC +1.5 | 221.5 | LAC +4.5 covers 58%; o217.5 58% |

### SAC @ PHX
Out: Jalen Green (PHX), Drew Timme (PHX), Mark Williams (PHX), Alex Karaban (SAC), Zach LaVine (SAC), Jonathan Mogbo (SAC), Ben Simmons (SAC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Precious Achiuwa PTS over 8.5 (9+) | SAC @ PHX | pointsbetau | 2.00 | 1.91 | 1.57 | 63.6% | 49.3% | 52.4% | +4.8% | +27.2% | 1.2% |
| Jordan Goodwin PTS under 9.5 | SAC @ PHX | pointsbetau | 1.90 | 1.86 | 1.70 | 58.7% | 52.3% | 53.7% | +2.1% | +11.7% | 0.6% |
| Devin Booker PTS over 27.5 (28+) | SAC @ PHX | betright | 2.04 | 2.03 | 2.01 | 49.7% | 49.3% | 49.4% | +0.7% | +1.4% | 0.2% |
| Keegan Murray PTS under 12.5 | SAC @ PHX | pointsbetau | 2.00 | 1.99 | 1.86 | 53.7% | 49.3% | 50.2% | +0.5% | +7.3% | 0.1% |
| De'Andre Hunter PTS under 14.5 | SAC @ PHX | tab | 2.00 | 2.00 | 1.85 | 54.1% | 49.0% | 50.1% | +0.2% | +8.2% | 0.1% |
| Collin Gillespie PTS under 12.5 | SAC @ PHX | draftkings | 1.97 | 1.97 | 1.66 | 60.2% | 48.2% | 50.8% | +0.1% | +18.6% | 0.0% |

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 38.3<br><sub>40,33,37,38,40</sub> | 26.3<br><sub>21,12,22,31,32</sub> | 25.5 · 25.5<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>6,1,4,6,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.4<br><sub>8,4,9,5,7</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 2.9<br><sub>2,0,3,2,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.3 | 4.0 | 37.5 |
| De'Andre Hunter | 91% | 35.2<br><sub>41,38,39,30,36</sub> | 14.7<br><sub>20,15,15,4,7</sub> | 14.5 · 14.5<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>6,7,7,3,1</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>2,8,3,1,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.8<br><sub>2,1,3,0,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.3 | 1.8 | 21.8 |
| Keegan Murray | 98% | 33.7<br><sub>40,39,42,18,34</sub> | 12.7<br><sub>15,14,18,2,14</sub> | 12.5 · 12.5<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>12,2,4,2,7</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>0,1,2,0,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>0,2,2,0,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.9 | 1.3 | 19.6 |
| Domantas Sabonis | 99% | 30.8<br><sub>32,30,37,31,16</sub> | 14.2<br><sub>15,20,27,14,6</sub> | 14.5 · 13.5<br><sub>o 50% · u 50%</sub> | 11.9<br><sub>17,12,10,19,7</sub> | 11.5<br><sub>o 52% · u 48%</sub> | 5.0<br><sub>4,8,6,3,2</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.8 | 0.3 | 2.6 | 31.1 |
| Precious Achiuwa | 99% | 25.7<br><sub>22,10,17,20,35</sub> | 11.1<br><sub>5,9,11,18,14</sub> | – · 8.5<br><sub>o 52% · u 48%</sub> | 6.8<br><sub>7,3,4,4,8</sub> |  | 1.5<br><sub>1,0,2,1,4</sub> |  | 0.3<br><sub>0,0,1,1,0</sub> |  | 1.0 | 0.8 | 1.3 | 19.3 |
| Maxime Raynaud | 3% | 20.7 | 10.3 | 7.5 · 7.5<br><sub>o 55% · u 45%</sub> | 5.5 | 4.5<br><sub>o 51% · u 49%</sub> | 1.3 |  | 0.5 |  | 0.6 | 0.5 | 1.4 | 17.2 |
| Malik Monk | 76% | 19.6<br><sub>10,16,13,27,-</sub> | 10.6<br><sub>3,15,5,15,-</sub> |  | 1.9<br><sub>0,3,0,3,-</sub> |  | 3.3<br><sub>1,4,4,1,-</sub> |  | 1.4<br><sub>0,4,0,3,-</sub> |  | 0.6 | 0.3 | 1.6 | 15.7 |
| Dylan Cardwell | 98% | 19.3<br><sub>6,11,9,16,30</sub> | 5.4<br><sub>0,0,0,2,10</sub> |  | 6.7<br><sub>1,7,3,4,10</sub> |  | 1.3<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.1 | 13.4 |
| Emanuel Sharp | 99% | 17.6<br><sub>16,13,25,28,12</sub> | 5.7<br><sub>3,0,9,9,6</sub> | 5.5 · –<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>0,1,2,2,0</sub> |  | 1.0<br><sub>0,2,3,2,0</sub> |  | 0.9<br><sub>1,0,3,2,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.8 | 0.2 | 0.8 | 8.0 |
| Leaky Black | 96% | 15.7<br><sub>4,13,20,19,9</sub> | 3.5<br><sub>2,3,3,0,2</sub> |  | 2.6<br><sub>0,3,4,5,2</sub> |  | 1.0<br><sub>0,3,2,1,1</sub> |  | 0.4<br><sub>0,1,1,0,0</sub> |  | 0.8 | 0.3 | 0.5 | 7.1 |
| Gabe Vincent | 80% | 13.6<br><sub>-,3,-,13,14</sub> | 5.2<br><sub>-,0,-,3,12</sub> |  | 1.0<br><sub>-,0,-,1,1</sub> |  | 1.1<br><sub>-,0,-,0,0</sub> |  | 0.7<br><sub>-,0,-,1,3</sub> |  | 0.5 | 0.1 | 0.6 | 7.3 |
| Daeqwon Plowden | 58% | 13.0<br><sub>-,1,-,-,14</sub> | 5.0<br><sub>-,1,-,-,2</sub> |  | 1.5<br><sub>-,0,-,-,1</sub> |  | 0.6<br><sub>-,0,-,-,1</sub> |  | 0.7<br><sub>-,0,-,-,0</sub> |  | 0.4 | 0.1 | 0.5 | 7.1 |
| Mason Plumlee | 26% | 7.1<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 4.8 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 36.1<br><sub>42,36,38,35,36</sub> | 28.9<br><sub>22,25,31,23,13</sub> | 26.5 · 26.5<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>5,0,5,4,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 6.2<br><sub>8,5,5,2,6</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>2,2,5,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.3 | 2.9 | 38.5 |
| Miles Bridges | 99% | 31.0<br><sub>35,25,30,31,32</sub> | 15.9<br><sub>14,2,13,14,18</sub> | 14.5 · 15.5<br><sub>o 48% · u 52%</sub> | 6.7<br><sub>11,8,5,7,6</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>5,4,0,1,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.8<br><sub>2,0,1,2,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.9 | 0.5 | 1.2 | 25.8 |
| Dillon Brooks | 99% | 30.8<br><sub>34,31,28,28,31</sub> | 18.4<br><sub>16,12,12,13,25</sub> | 16.5 · 16.5<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>5,6,3,2,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>7,4,3,1,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.3<br><sub>2,0,0,2,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.8 | 0.2 | 1.5 | 24.6 |
| Oso Ighodaro | 99% | 27.1<br><sub>30,20,33,27,26</sub> | 7.6<br><sub>7,13,5,10,6</sub> | 6.5 · 6.5<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>4,2,5,6,7</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>1,2,7,5,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.3 | 17.2 |
| Collin Gillespie | 99% | 26.6<br><sub>30,22,30,28,18</sub> | 11.8<br><sub>18,5,14,10,5</sub> | 12.5 · 13.5<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>3,4,9,6,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>3,2,3,5,0</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>3,0,2,2,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.2 | 1.2 | 19.2 |
| Jordan Goodwin | 99% | 22.9<br><sub>18,17,25,22,17</sub> | 9.2<br><sub>6,11,8,13,0</sub> | 9.5 · 9.5<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>2,5,4,4,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.5<br><sub>2,0,5,3,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>2,2,2,3,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.4 | 0.2 | 0.8 | 16.4 |
| Luke Kennard | 99% | 21.2<br><sub>14,19,11,14,24</sub> | 8.6<br><sub>4,8,6,0,9</sub> |  | 2.3<br><sub>1,1,2,0,5</sub> |  | 2.0<br><sub>2,2,1,1,1</sub> |  | 1.3<br><sub>0,1,2,0,1</sub> |  | 0.7 | 0.1 | 0.7 | 12.9 |
| Khaman Maluach | 99% | 18.1<br><sub>16,25,15,21,13</sub> | 7.5<br><sub>8,12,6,7,5</sub> | 8.5 · 7.5<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>6,6,4,7,9</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.1 | 1.0 | 13.8 |
| Ryan Dunn | 99% | 15.0<br><sub>9,10,12,11,13</sub> | 4.4<br><sub>3,0,9,0,0</sub> |  | 3.3<br><sub>2,2,5,2,2</sub> |  | 1.2<br><sub>0,1,2,2,2</sub> |  | 0.4<br><sub>1,0,2,0,0</sub> |  | 0.6 | 0.3 | 0.5 | 8.9 |
| Rasheer Fleming | 26% | 9.2<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.4 | 5.2 |
| Pat Spencer | 38% | 8.9<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 6.1 |
| Jamaree Bouyea | 26% | 8.5<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.9 |
| Duop Reath | 38% | 7.6<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 5.0 |
| Koa Peat | 38% | 7.0<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 5.0 |

</details>


### MIN @ LAC
Out: Bradley Beal (LAC), Brandon Ingram (LAC), Yanic Konan Niederhauser (LAC), LaMelo Ball (MIN), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.7–110.2 | MIN 54% | 1.85 / 2.17 | LAC +1.5 | 221.5 | LAC +4.5 covers 58%; o217.5 58% |
| Expected (weighted by chance each plays) | 112.2–110.4 | MIN 54% | 1.86 / 2.17 | LAC +1.5 | 222.5 | LAC +4.5 covers 58%; o217.5 60% |
| if Rudy Gobert plays | 112.7–109.5 | MIN 58% | 1.71 / 2.41 | LAC +3.5 | 221.5 | LAC +4.5 covers 53%; o217.5 59% |
| if Rui Hachimura plays | 111.3–111.4 | MIN 50% | 2.02 / 1.98 | LAC +0.5 | 222.5 | LAC +4.5 covers 62%; o217.5 60% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Rudy Gobert (MIN) | Questionable | 55% | 31.3 | 10.7 | 10.9 | 2.2 | 0.0 | 0.8 | 1.1 | 1.4 | 23.8 | full tables below |
| Rui Hachimura (LAC) | Questionable | 55% | 32.6 | 15.6 | 5.3 | 1.8 | 2.0 | 0.8 | 0.4 | 1.4 | 22.6 | full tables below |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 99% | 36.1<br><sub>30,35,37,38,37</sub> | 20.8<br><sub>23,16,27,34,6</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>3,3,4,6,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 4.7<br><sub>5,4,8,6,0</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>4,4,4,4,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4 | 0.3 | 2.8 | 30.0 |
| Jaden McDaniels | 99% | 35.0<br><sub>34,37,29,29,30</sub> | 19.8<br><sub>34,32,13,6,17</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 6.0<br><sub>10,10,8,3,7</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.8<br><sub>6,5,2,2,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>4,4,1,0,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.8 | 2.3 | 29.5 |
| Jonathan Kuminga | 91% | 34.7<br><sub>26,32,40,32,35</sub> | 17.3<br><sub>15,7,19,14,20</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 6.3<br><sub>5,5,6,5,7</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>4,1,1,3,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>1,0,1,2,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.6 | 2.4 | 26.7 |
| Terrence Shannon Jr. | 99% | 31.2<br><sub>24,20,30,30,29</sub> | 17.4<br><sub>17,8,14,12,17</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>1,2,6,4,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>5,3,4,4,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>2,0,0,1,3</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.1 | 2.0 | 25.0 |
| Bones Hyland | 99% | 27.0<br><sub>16,17,28,24,22</sub> | 16.0<br><sub>14,9,16,15,16</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>2,1,4,4,5</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 4.9<br><sub>6,2,4,4,8</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>4,1,4,3,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.4 | 1.9 | 23.8 |
| Trey Lyles | 99% | 25.6<br><sub>24,23,23,21,24</sub> | 8.3<br><sub>9,9,5,9,11</sub> |  | 5.9<br><sub>3,10,3,6,9</sub> |  | 1.6<br><sub>2,1,2,2,3</sub> |  | 1.2<br><sub>0,3,1,1,3</sub> |  | 0.7 | 0.3 | 0.8 | 15.8 |
| Joan Beringer | 98% | 20.5<br><sub>19,16,13,22,18</sub> | 6.3<br><sub>0,4,2,4,8</sub> |  | 6.9<br><sub>4,5,4,6,7</sub> |  | 0.7<br><sub>0,1,0,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.7 | 0.8 | 13.9 |
| Zyon Pullin | 67% | 16.3<br><sub>2,-,5,19,13</sub> | 5.8<br><sub>4,-,0,7,5</sub> |  | 2.1<br><sub>2,-,0,4,1</sub> |  | 2.3<br><sub>1,-,0,3,2</sub> |  | 0.3<br><sub>0,-,0,0,1</sub> |  | 0.6 | 0.1 | 0.8 | 10.1 |
| Cody Williams | 52% | 10.0<br><sub>2,-,-,-,4</sub> | 0.2<br><sub>0,-,-,-,0</sub> |  | 1.4<br><sub>0,-,-,-,0</sub> |  | 0.4<br><sub>0,-,-,-,0</sub> |  | 0.0<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 2.0 |
| Isaiah Evans | 35% | 9.0<br><sub>2,-,-,-,-</sub> | 3.8<br><sub>2,-,-,-,-</sub> |  | 1.9<br><sub>0,-,-,-,-</sub> |  | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 6.3 |
| Rocco Zikarsky | 35% | 9.0<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.8 | 0.5 | 6.2 |
| Johni Broome | 30% | 8.2<br><sub>2,-,-,-,-</sub> | 2.8<br><sub>0,-,-,-,-</sub> |  | 1.9<br><sub>1,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.3 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland | 99% | 34.2<br><sub>34,29,32,34,33</sub> | 24.2<br><sub>26,12,19,10,28</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>1,3,3,1,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 6.9<br><sub>8,4,9,8,7</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>4,2,3,1,5</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.3 | 3.6 | 33.9 |
| Derrick Jones Jr. | 99% | 30.3<br><sub>23,23,29,26,28</sub> | 11.9<br><sub>7,4,12,16,11</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>4,2,3,7,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.4<br><sub>3,1,0,2,0</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>1,0,1,1,0</sub> |  | 1.1 | 0.9 | 1.2 | 17.6 |
| Max Strus | 98% | 29.6<br><sub>26,21,23,25,30</sub> | 11.4<br><sub>8,0,9,12,3</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>0,6,6,3,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>2,0,3,4,4</sub> |  | 1.8<br><sub>1,0,3,4,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.8 | 0.2 | 1.2 | 19.2 |
| Kris Dunn | 99% | 26.7<br><sub>23,22,22,21,24</sub> | 7.5<br><sub>9,12,2,9,2</sub> |  | 4.2<br><sub>5,6,7,2,7</sub> |  | 3.6<br><sub>4,4,4,3,1</sub> |  | 0.7<br><sub>0,0,0,1,0</sub> |  | 1.7 | 0.4 | 1.4 | 15.3 |
| Brook Lopez | 99% | 26.5<br><sub>21,18,28,28,15</sub> | 13.6<br><sub>3,6,17,14,6</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 5.1<br><sub>4,3,6,6,4</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>1,1,1,3,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>1,1,2,1,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.7 | 1.2 | 1.3 | 20.6 |
| Keaton Wagler | 99% | 21.9<br><sub>17,21,14,19,15</sub> | 10.8<br><sub>2,12,5,4,9</sub> |  | 3.2<br><sub>1,2,4,2,2</sub> |  | 2.4<br><sub>2,0,0,4,1</sub> |  | 1.1<br><sub>0,0,0,0,1</sub> |  | 0.7 | 0.2 | 1.6 | 16.4 |
| Isaiah Jackson | 99% | 21.5<br><sub>18,7,10,17,17</sub> | 9.3<br><sub>6,4,9,11,10</sub> |  | 6.2<br><sub>6,1,5,4,6</sub> |  | 1.6<br><sub>2,0,1,2,0</sub> |  | 0.2<br><sub>0,0,0,1,0</sub> |  | 1.0 | 1.2 | 1.4 | 17.1 |
| Kobe Sanders | 76% | 18.5<br><sub>12,5,3,6,-</sub> | 7.0<br><sub>6,0,0,0,-</sub> |  | 2.3<br><sub>0,0,0,2,-</sub> |  | 1.6<br><sub>0,0,0,0,-</sub> |  | 0.9<br><sub>2,0,0,0,-</sub> |  | 0.7 | 0.2 | 0.9 | 10.8 |
| Gradey Dick | 52% | 16.5<br><sub>-,5,-,-,-</sub> | 6.9<br><sub>-,2,-,-,-</sub> |  | 2.6<br><sub>-,2,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.6 | 0.1 | 0.8 | 10.3 |
| Baba Miller | 66% | 13.9<br><sub>1,5,-,-,12</sub> | 6.4<br><sub>0,9,-,-,0</sub> |  | 2.2<br><sub>0,1,-,-,2</sub> |  | 1.4<br><sub>0,1,-,-,1</sub> |  | 0.3<br><sub>0,0,-,-,0</sub> |  | 0.5 | 0.3 | 0.8 | 10.0 |
| Nick Martinelli | 52% | 12.2<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.7 | 7.6 |
| Cam Christie | 71% | 11.2<br><sub>-,5,-,-,-</sub> | 4.1<br><sub>-,0,-,-,-</sub> |  | 1.7<br><sub>-,1,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 6.4 |
| Jalen Pickett | 38% | 9.9<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.2 |
| Blake Wesley | 52% | 9.9<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.8 | 6.4 |

</details>

<details><summary>if Rui Hachimura plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland (LAC) | 99% | 33.7<br><sub>34,29,32,34,33</sub> | 22.9<br><sub>26,12,19,10,28</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>1,3,3,1,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 6.8<br><sub>8,4,9,8,7</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>4,2,3,1,5</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.3 | 3.2 | 32.4 |
| Rui Hachimura (LAC) | 100% | 32.6<br><sub>29,37,38,33,32</sub> | 15.6<br><sub>19,14,14,19,17</sub> |  | 5.3<br><sub>3,12,7,7,2</sub> |  | 1.8<br><sub>3,5,4,2,1</sub> |  | 2.0<br><sub>2,1,4,3,3</sub> |  | 0.8 | 0.4 | 1.4 | 22.6 |
| Derrick Jones Jr. (LAC) | 99% | 28.6<br><sub>23,23,29,26,28</sub> | 10.6<br><sub>7,4,12,16,11</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>4,2,3,7,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.3<br><sub>3,1,0,2,0</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>1,0,1,1,0</sub> |  | 1.0 | 0.9 | 1.0 | 16.0 |
| Max Strus (LAC) | 98% | 27.1<br><sub>26,21,23,25,30</sub> | 9.8<br><sub>8,0,9,12,3</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>0,6,6,3,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>2,0,3,4,4</sub> |  | 1.6<br><sub>1,0,3,4,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.7 | 0.2 | 1.1 | 17.0 |
| Brook Lopez (LAC) | 99% | 25.1<br><sub>21,18,28,28,15</sub> | 12.2<br><sub>3,6,17,14,6</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>4,3,6,6,4</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>1,1,1,3,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>1,1,2,1,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.6 | 1.2 | 1.2 | 18.8 |
| Kris Dunn (LAC) | 99% | 24.6<br><sub>23,22,22,21,24</sub> | 6.8<br><sub>9,12,2,9,2</sub> |  | 3.8<br><sub>5,6,7,2,7</sub> |  | 3.3<br><sub>4,4,4,3,1</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 1.6 | 0.3 | 1.2 | 13.9 |
| Keaton Wagler (LAC) | 99% | 19.1<br><sub>17,21,14,19,15</sub> | 9.1<br><sub>2,12,5,4,9</sub> |  | 2.8<br><sub>1,2,4,2,2</sub> |  | 2.2<br><sub>2,0,0,4,1</sub> |  | 0.9<br><sub>0,0,0,0,1</sub> |  | 0.6 | 0.2 | 1.5 | 14.1 |
| Isaiah Jackson (LAC) | 99% | 18.2<br><sub>18,7,10,17,17</sub> | 8.1<br><sub>6,4,9,11,10</sub> |  | 5.3<br><sub>6,1,5,4,6</sub> |  | 1.4<br><sub>2,0,1,2,0</sub> |  | 0.1<br><sub>0,0,0,1,0</sub> |  | 0.8 | 1.1 | 1.3 | 14.8 |
| Kobe Sanders (LAC) | 76% | 14.5<br><sub>12,5,3,6,-</sub> | 5.4<br><sub>6,0,0,0,-</sub> |  | 1.7<br><sub>0,0,0,2,-</sub> |  | 1.3<br><sub>0,0,0,0,-</sub> |  | 0.6<br><sub>2,0,0,0,-</sub> |  | 0.5 | 0.1 | 0.8 | 8.4 |
| Gradey Dick (LAC) | 52% | 14.2<br><sub>-,5,-,-,-</sub> | 5.8<br><sub>-,2,-,-,-</sub> |  | 2.2<br><sub>-,2,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.5 | 0.1 | 0.7 | 8.8 |
| Baba Miller (LAC) | 66% | 11.7<br><sub>1,5,-,-,12</sub> | 5.5<br><sub>0,9,-,-,0</sub> |  | 1.9<br><sub>0,1,-,-,2</sub> |  | 1.2<br><sub>0,1,-,-,1</sub> |  | 0.2<br><sub>0,0,-,-,0</sub> |  | 0.4 | 0.3 | 0.7 | 8.6 |
| Cam Christie (LAC) | 71% | 8.1<br><sub>-,5,-,-,-</sub> | 2.9<br><sub>-,0,-,-,-</sub> |  | 1.2<br><sub>-,1,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.6 |
| Nick Martinelli (LAC) | 52% | 7.9<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.3 |
| Jalen Pickett (LAC) | 38% | 7.7<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.7 |
| Blake Wesley (LAC) | 52% | 7.6<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 4.9 |
| Ayo Dosunmu (MIN) | 99% | 36.2<br><sub>30,35,37,38,37</sub> | 20.8<br><sub>23,16,27,34,6</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>3,3,4,6,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 4.7<br><sub>5,4,8,6,0</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>4,4,4,4,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4 | 0.3 | 2.7 | 29.9 |
| Jaden McDaniels (MIN) | 99% | 35.0<br><sub>34,37,29,29,30</sub> | 19.6<br><sub>34,32,13,6,17</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 6.0<br><sub>10,10,8,3,7</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.7<br><sub>6,5,2,2,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>4,4,1,0,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.8 | 2.3 | 29.4 |
| Jonathan Kuminga (MIN) | 91% | 34.7<br><sub>26,32,40,32,35</sub> | 17.3<br><sub>15,7,19,14,20</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 6.3<br><sub>5,5,6,5,7</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>4,1,1,3,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>1,0,1,2,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.6 | 2.4 | 26.7 |
| Terrence Shannon Jr. (MIN) | 99% | 31.3<br><sub>24,20,30,30,29</sub> | 17.4<br><sub>17,8,14,12,17</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>1,2,6,4,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.8<br><sub>5,3,4,4,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>2,0,0,1,3</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.1 | 2.0 | 25.0 |
| Bones Hyland (MIN) | 99% | 26.9<br><sub>16,17,28,24,22</sub> | 16.0<br><sub>14,9,16,15,16</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>2,1,4,4,5</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 4.9<br><sub>6,2,4,4,8</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>4,1,4,3,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.4 | 1.9 | 23.7 |
| Trey Lyles (MIN) | 99% | 25.5<br><sub>24,23,23,21,24</sub> | 8.2<br><sub>9,9,5,9,11</sub> |  | 5.9<br><sub>3,10,3,6,9</sub> |  | 1.6<br><sub>2,1,2,2,3</sub> |  | 1.2<br><sub>0,3,1,1,3</sub> |  | 0.7 | 0.3 | 0.8 | 15.7 |
| Joan Beringer (MIN) | 98% | 20.5<br><sub>19,16,13,22,18</sub> | 6.4<br><sub>0,4,2,4,8</sub> |  | 6.9<br><sub>4,5,4,6,7</sub> |  | 0.7<br><sub>0,1,0,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.7 | 0.8 | 14.0 |
| Zyon Pullin (MIN) | 67% | 16.3<br><sub>2,-,5,19,13</sub> | 5.7<br><sub>4,-,0,7,5</sub> |  | 2.1<br><sub>2,-,0,4,1</sub> |  | 2.2<br><sub>1,-,0,3,2</sub> |  | 0.3<br><sub>0,-,0,0,1</sub> |  | 0.6 | 0.1 | 0.8 | 10.1 |
| Cody Williams (MIN) | 52% | 10.1<br><sub>2,-,-,-,4</sub> | 0.2<br><sub>0,-,-,-,0</sub> |  | 1.4<br><sub>0,-,-,-,0</sub> |  | 0.4<br><sub>0,-,-,-,0</sub> |  | 0.0<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 2.0 |
| Rocco Zikarsky (MIN) | 35% | 9.1<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.8 | 0.5 | 6.2 |
| Isaiah Evans (MIN) | 35% | 8.9<br><sub>2,-,-,-,-</sub> | 3.7<br><sub>2,-,-,-,-</sub> |  | 1.8<br><sub>0,-,-,-,-</sub> |  | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 6.2 |
| Johni Broome (MIN) | 30% | 8.2<br><sub>2,-,-,-,-</sub> | 2.8<br><sub>0,-,-,-,-</sub> |  | 1.9<br><sub>1,-,-,-,-</sub> |  | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.3 | 5.4 |

</details>

<details><summary>if Rudy Gobert plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland (LAC) | 99% | 34.1<br><sub>34,29,32,34,33</sub> | 24.1<br><sub>26,12,19,10,28</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>1,3,3,1,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 6.9<br><sub>8,4,9,8,7</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>4,2,3,1,5</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.3 | 3.6 | 33.8 |
| Derrick Jones Jr. (LAC) | 99% | 30.3<br><sub>23,23,29,26,28</sub> | 11.8<br><sub>7,4,12,16,11</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>4,2,3,7,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.4<br><sub>3,1,0,2,0</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>1,0,1,1,0</sub> |  | 1.1 | 0.9 | 1.2 | 17.6 |
| Max Strus (LAC) | 98% | 29.6<br><sub>26,21,23,25,30</sub> | 11.2<br><sub>8,0,9,12,3</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>0,6,6,3,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>2,0,3,4,4</sub> |  | 1.8<br><sub>1,0,3,4,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.8 | 0.2 | 1.2 | 19.0 |
| Kris Dunn (LAC) | 99% | 26.8<br><sub>23,22,22,21,24</sub> | 7.6<br><sub>9,12,2,9,2</sub> |  | 4.2<br><sub>5,6,7,2,7</sub> |  | 3.6<br><sub>4,4,4,3,1</sub> |  | 0.7<br><sub>0,0,0,1,0</sub> |  | 1.7 | 0.4 | 1.4 | 15.3 |
| Brook Lopez (LAC) | 99% | 26.6<br><sub>21,18,28,28,15</sub> | 13.6<br><sub>3,6,17,14,6</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 5.1<br><sub>4,3,6,6,4</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>1,1,1,3,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>1,1,2,1,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.7 | 1.2 | 1.3 | 20.6 |
| Keaton Wagler (LAC) | 99% | 21.9<br><sub>17,21,14,19,15</sub> | 10.8<br><sub>2,12,5,4,9</sub> |  | 3.2<br><sub>1,2,4,2,2</sub> |  | 2.4<br><sub>2,0,0,4,1</sub> |  | 1.1<br><sub>0,0,0,0,1</sub> |  | 0.7 | 0.2 | 1.6 | 16.4 |
| Isaiah Jackson (LAC) | 99% | 21.5<br><sub>18,7,10,17,17</sub> | 9.2<br><sub>6,4,9,11,10</sub> |  | 6.2<br><sub>6,1,5,4,6</sub> |  | 1.6<br><sub>2,0,1,2,0</sub> |  | 0.2<br><sub>0,0,0,1,0</sub> |  | 1.0 | 1.2 | 1.4 | 17.1 |
| Kobe Sanders (LAC) | 76% | 18.4<br><sub>12,5,3,6,-</sub> | 6.9<br><sub>6,0,0,0,-</sub> |  | 2.3<br><sub>0,0,0,2,-</sub> |  | 1.6<br><sub>0,0,0,0,-</sub> |  | 0.9<br><sub>2,0,0,0,-</sub> |  | 0.7 | 0.2 | 0.9 | 10.8 |
| Gradey Dick (LAC) | 52% | 16.5<br><sub>-,5,-,-,-</sub> | 6.8<br><sub>-,2,-,-,-</sub> |  | 2.6<br><sub>-,2,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.6 | 0.1 | 0.8 | 10.3 |
| Baba Miller (LAC) | 66% | 13.8<br><sub>1,5,-,-,12</sub> | 6.4<br><sub>0,9,-,-,0</sub> |  | 2.2<br><sub>0,1,-,-,2</sub> |  | 1.4<br><sub>0,1,-,-,1</sub> |  | 0.3<br><sub>0,0,-,-,0</sub> |  | 0.5 | 0.3 | 0.8 | 9.9 |
| Nick Martinelli (LAC) | 52% | 12.2<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.7 | 7.5 |
| Cam Christie (LAC) | 71% | 11.3<br><sub>-,5,-,-,-</sub> | 4.1<br><sub>-,0,-,-,-</sub> |  | 1.7<br><sub>-,1,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 6.5 |
| Jalen Pickett (LAC) | 38% | 9.9<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.2 |
| Blake Wesley (LAC) | 52% | 9.9<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.7 | 6.3 |
| Ayo Dosunmu (MIN) | 99% | 35.8<br><sub>30,35,37,38,37</sub> | 20.1<br><sub>23,16,27,34,6</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>3,3,4,6,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>5,4,8,6,0</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>4,4,4,4,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.3 | 2.6 | 29.0 |
| Jaden McDaniels (MIN) | 99% | 34.3<br><sub>34,37,29,29,30</sub> | 18.2<br><sub>34,32,13,6,17</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 5.7<br><sub>10,10,8,3,7</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.5<br><sub>6,5,2,2,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>4,4,1,0,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.8 | 2.1 | 27.4 |
| Jonathan Kuminga (MIN) | 91% | 33.5<br><sub>26,32,40,32,35</sub> | 16.4<br><sub>15,7,19,14,20</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 5.8<br><sub>5,5,6,5,7</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>4,1,1,3,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.4<br><sub>1,0,1,2,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.6 | 2.2 | 25.0 |
| Rudy Gobert (MIN) | 100% | 31.3<br><sub>27,32,35,26,29</sub> | 10.7<br><sub>7,9,13,15,13</sub> |  | 10.9<br><sub>6,7,5,11,12</sub> | 10.5 | 2.2<br><sub>3,0,6,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.1 | 1.4 | 23.8 |
| Terrence Shannon Jr. (MIN) | 99% | 29.1<br><sub>24,20,30,30,29</sub> | 15.8<br><sub>17,8,14,12,17</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>1,2,6,4,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>5,3,4,4,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>2,0,0,1,3</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.1 | 1.8 | 22.8 |
| Bones Hyland (MIN) | 99% | 23.4<br><sub>16,17,28,24,22</sub> | 14.1<br><sub>14,9,16,15,16</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>2,1,4,4,5</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 4.4<br><sub>6,2,4,4,8</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>4,1,4,3,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.3 | 1.7 | 20.8 |
| Trey Lyles (MIN) | 99% | 22.5<br><sub>24,23,23,21,24</sub> | 7.5<br><sub>9,9,5,9,11</sub> |  | 5.0<br><sub>3,10,3,6,9</sub> |  | 1.4<br><sub>2,1,2,2,3</sub> |  | 1.0<br><sub>0,3,1,1,3</sub> |  | 0.6 | 0.3 | 0.7 | 13.9 |
| Joan Beringer (MIN) | 98% | 17.8<br><sub>19,16,13,22,18</sub> | 5.8<br><sub>0,4,2,4,8</sub> |  | 5.8<br><sub>4,5,4,6,7</sub> |  | 0.6<br><sub>0,1,0,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.4 | 0.7 | 12.2 |
| Zyon Pullin (MIN) | 67% | 14.7<br><sub>2,-,5,19,13</sub> | 5.2<br><sub>4,-,0,7,5</sub> |  | 1.8<br><sub>2,-,0,4,1</sub> |  | 2.1<br><sub>1,-,0,3,2</sub> |  | 0.3<br><sub>0,-,0,0,1</sub> |  | 0.5 | 0.1 | 0.8 | 9.1 |
| Cody Williams (MIN) | 52% | 8.1<br><sub>2,-,-,-,4</sub> | 0.2<br><sub>0,-,-,-,0</sub> |  | 1.1<br><sub>0,-,-,-,0</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.0<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 1.5 |
| Rocco Zikarsky (MIN) | 35% | 6.9<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.5 | 0.5 | 4.9 |
| Isaiah Evans (MIN) | 35% | 6.2<br><sub>2,-,-,-,-</sub> | 2.5<br><sub>2,-,-,-,-</sub> |  | 1.3<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.2 |
| Johni Broome (MIN) | 30% | 5.7<br><sub>2,-,-,-,-</sub> | 2.1<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>1,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.0 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-02/`._
