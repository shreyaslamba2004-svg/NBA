# NBA model · Mon 07 Dec 2026 (US date)

Updated **Tue 08 Dec, 12:00 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-07/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Egor Demin AST over 5.5 (6+) | BKN @ CHI | draftkings | 11.20 | 10.33 | 7.00 | 14.3% | 8.3% | 9.7% | +8.4% | +60.0% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| BKN @ CHI | Tue 08 Dec 12:00 | 110.7–117.0 | BKN 33% | 3.04 / 1.49 | CHI -6.5 | 227.5 | CHI -1.5 covers 64%; o226.5 53% |
| GSW @ NOP | Tue 08 Dec 12:00 | 116.6–112.8 | GSW 60% | 1.65 / 2.53 | NOP +4.5 | 229.5 | NOP +2.5 covers 45%; o234.5 39% |

### BKN @ CHI
Out: Tobe Awaka (CHI), Josh Giddey (CHI), Norman Powell (CHI), Caleb Wilson (CHI), Chaney Johnson (BKN), Drake Powell (BKN), Ben Saraf (BKN), Nolan Traore (BKN), Moritz Wagner (BKN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Noah Clowney PTS over 8.5 (9+) | BKN @ CHI | pointsbetau | 2.00 | 1.95 | 1.70 | 58.7% | 49.2% | 51.3% | +2.6% | +17.3% | 0.7% |
| Buddy Hield PTS under 15.5 | BKN @ CHI | draftkings | 1.88 | 1.85 | 1.59 | 63.1% | 51.5% | 54.1% | +1.6% | +18.4% | 0.5% |
| Mikel Brown Jr. PTS under 15.5 | BKN @ CHI | sportsbet | 1.89 | 1.88 | 1.66 | 60.2% | 51.3% | 53.3% | +0.9% | +13.9% | 0.2% |
| Tre Jones PTS under 16.5 | BKN @ CHI | betright | 1.96 | 1.95 | 1.74 | 57.6% | 49.5% | 51.3% | +0.6% | +12.9% | 0.2% |

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Michael Porter Jr. | 100% | 36.0<br><sub>34,31,37,38,41</sub> | 22.6<br><sub>12,17,23,24,35</sub> | 21.5 · 21.5<br><sub>o 50% · u 50%</sub> | 6.9<br><sub>11,2,7,8,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>4,0,3,5,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>2,3,4,6,6</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.2 | 0.4 | 2.5 | 32.4 |
| Julius Randle | 100% | 35.1<br><sub>39,31,35,35,37</sub> | 22.6<br><sub>28,21,28,20,18</sub> | 22.5 · 22.5<br><sub>o 49% · u 51%</sub> | 6.3<br><sub>9,5,6,6,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 5.0<br><sub>3,5,3,4,7</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>2,0,3,4,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.2 | 3.5 | 34.0 |
| Mikel Brown Jr. | 100% | 29.5<br><sub>23,25,26,31,29</sub> | 14.7<br><sub>6,21,9,9,24</sub> | 15.5 · 15.5<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>2,2,0,2,6</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>2,2,5,6,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>0,4,1,1,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.2 | 2.2 | 22.1 |
| Day'Ron Sharpe | 100% | 27.5<br><sub>31,20,29,28,28</sub> | 11.6<br><sub>11,7,19,15,8</sub> | 11.5 · 11.5<br><sub>o 48% · u 52%</sub> | 9.4<br><sub>14,4,12,6,3</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 4.3<br><sub>5,2,5,0,8</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 0.3<br><sub>1,0,1,0,0</sub> |  | 1.6 | 1.1 | 2.1 | 25.4 |
| Danny Wolf | 100% | 25.6<br><sub>19,22,24,25,27</sub> | 10.1<br><sub>5,5,3,3,11</sub> | 8.5 · 8.5<br><sub>o 52% · u 48%</sub> | 5.8<br><sub>0,2,2,6,11</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>1,3,1,2,1</sub> |  | 1.3<br><sub>1,1,1,1,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.7 | 1.5 | 18.3 |
| Noah Clowney | 99% | 25.1<br><sub>27,21,24,21,27</sub> | 10.3<br><sub>17,6,8,15,12</sub> | 8.5 · 8.5<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>5,3,4,2,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.5<br><sub>1,3,2,2,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>3,1,2,4,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.7 | 0.6 | 1.2 | 16.0 |
| Egor Demin | 99% | 23.4<br><sub>25,17,22,20,18</sub> | 10.5<br><sub>15,7,16,9,3</sub> | 9.5 · 9.5<br><sub>o 51% · u 49%</sub> | 2.8<br><sub>3,1,2,2,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 3.3<br><sub>4,1,3,3,6</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>0,1,4,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.4 | 1.8 | 16.6 |
| Keon Ellis | 97% | 22.5<br><sub>23,17,24,21,24</sub> | 5.6<br><sub>7,0,6,4,8</sub> | 5.5 · –<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>2,1,4,1,4</sub> |  | 1.7<br><sub>3,1,4,1,2</sub> |  | 0.8<br><sub>1,0,1,1,2</sub> |  | 1.1 | 0.6 | 0.7 | 9.7 |
| Grant Nelson | 96% | 12.6<br><sub>13,21,20,21,9</sub> | 2.9<br><sub>1,0,6,2,0</sub> |  | 2.8<br><sub>6,5,2,4,3</sub> |  | 1.2<br><sub>0,4,1,2,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.7 | 0.6 | 6.9 |
| Terance Mann | 52% | 11.7<br><sub>2,7,-,-,-</sub> | 2.7<br><sub>0,2,-,-,-</sub> |  | 1.4<br><sub>0,0,-,-,-</sub> |  | 1.1<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 5.2 |
| Josh Minott | 47% | 10.0<br><sub>-,9,-,-,-</sub> | 4.8<br><sub>-,3,-,-,-</sub> |  | 1.7<br><sub>-,1,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.6<br><sub>-,1,-,-,-</sub> |  | 0.6 | 0.4 | 0.5 | 7.0 |
| Tyler Bilodeau | 38% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.8 |

</details>

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Matas Buzelis | 100% | 31.7<br><sub>27,34,35,32,30</sub> | 20.1<br><sub>15,24,22,26,16</sub> | 20.5 · 20.5<br><sub>o 51% · u 49%</sub> | 5.9<br><sub>6,5,7,5,4</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>0,0,0,3,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.4<br><sub>4,0,2,3,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.8 | 1.2 | 2.4 | 28.5 |
| Jalen Smith | 100% | 28.9<br><sub>25,-,30,31,26</sub> | 15.8<br><sub>11,-,9,26,13</sub> | 15.5 · 15.5<br><sub>o 47% · u 53%</sub> | 8.7<br><sub>6,-,12,1,10</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>4,-,3,4,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>1,-,2,6,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.7 | 1.0 | 1.5 | 27.3 |
| Tre Jones | 100% | 28.0<br><sub>27,20,36,20,19</sub> | 16.1<br><sub>16,10,19,16,13</sub> | 17.5 · 16.5<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>4,4,2,3,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 7.4<br><sub>9,8,8,7,1</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 0.7<br><sub>1,0,0,0,0</sub> |  | 1.2 | 0.2 | 1.9 | 27.1 |
| Buddy Hield | 100% | 27.9<br><sub>27,27,32,17,30</sub> | 14.2<br><sub>17,9,19,6,17</sub> | 15.5 · 14.5<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>5,4,6,1,8</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>0,4,8,0,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.6<br><sub>4,3,5,2,5</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.3 | 1.7 | 21.7 |
| Isaac Okoro | 100% | 27.7<br><sub>27,31,24,27,18</sub> | 9.3<br><sub>12,10,4,2,5</sub> | 9.5 · 8.5<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>4,3,2,5,0</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>3,0,1,2,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.1<br><sub>3,1,0,0,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.5 | 1.0 | 14.5 |
| Jordan Hawkins | 88% | 21.5<br><sub>18,21,16,31,21</sub> | 10.1<br><sub>19,10,10,18,0</sub> |  | 2.6<br><sub>1,3,3,4,1</sub> |  | 1.9<br><sub>2,2,0,3,2</sub> |  | 1.5<br><sub>4,3,1,5,0</sub> |  | 0.7 | 0.3 | 1.0 | 14.6 |
| Nic Claxton | 98% | 20.6<br><sub>23,29,18,17,17</sub> | 8.3<br><sub>6,10,7,4,4</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>6,2,2,3,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>0,0,1,3,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 1.1 | 15.6 |
| Patrick Williams | 96% | 18.9<br><sub>19,15,24,17,14</sub> | 7.0<br><sub>7,11,5,8,6</sub> | 6.5 · 6.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>5,1,4,6,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>2,0,1,0,0</sub> |  | 0.9<br><sub>1,3,1,2,2</sub> |  | 0.7 | 0.3 | 1.0 | 11.4 |
| Noa Essengue | 98% | 16.8<br><sub>4,11,13,17,25</sub> | 7.2<br><sub>6,5,6,11,9</sub> |  | 3.8<br><sub>2,0,3,5,4</sub> |  | 0.9<br><sub>0,2,1,1,0</sub> |  | 0.7<br><sub>1,1,0,2,1</sub> |  | 0.8 | 0.3 | 0.9 | 11.9 |
| Jaylin Sellers | 83% | 12.2<br><sub>22,-,-,-,-</sub> | 5.0<br><sub>9,-,-,-,-</sub> |  | 1.6<br><sub>2,-,-,-,-</sub> |  | 2.2<br><sub>4,-,-,-,-</sub> |  | 0.6<br><sub>1,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.7 | 8.7 |
| Zach Collins | 58% | 12.1<br><sub>-,19,-,-,3</sub> | 5.1<br><sub>-,6,-,-,5</sub> |  | 3.2<br><sub>-,3,-,-,1</sub> |  | 1.5<br><sub>-,2,-,-,1</sub> |  | 0.3<br><sub>-,2,-,-,1</sub> |  | 0.4 | 0.4 | 0.7 | 9.8 |
| Leonard Miller | 52% | 11.6<br><sub>-,-,-,-,9</sub> | 5.5<br><sub>-,-,-,-,4</sub> |  | 3.0<br><sub>-,-,-,-,4</sub> |  | 0.9<br><sub>-,-,-,-,2</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.4 | 0.3 | 0.6 | 9.4 |
| Dailyn Swain | 52% | 9.2<br><sub>-,-,12,-,3</sub> | 3.9<br><sub>-,-,7,-,0</sub> |  | 1.4<br><sub>-,-,1,-,0</sub> |  | 1.2<br><sub>-,-,1,-,1</sub> |  | 0.3<br><sub>-,-,1,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 6.5 |
| Orlando Robinson | 25% | 9.1<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 2.7<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.6 | 7.1 |

</details>


### GSW @ NOP
Out: Bennedict Mathurin (NOP), Karlo Matkovic (NOP), Jaron Pierre Jr. (NOP), Jimmy Butler III (GSW), Moses Moody (GSW), Gary Payton II (GSW), Kristaps Porzingis (GSW)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jeremiah Fears PTS under 16.5 | GSW @ NOP | draftkings | 1.93 | 1.86 | 1.54 | 64.8% | 50.5% | 53.7% | +3.9% | +25.4% | 1.1% |
| Stephen Curry PTS under 24.5 | GSW @ NOP | pointsbetau | 1.90 | 1.84 | 1.53 | 65.4% | 51.3% | 54.5% | +3.6% | +24.4% | 1.0% |
| Trey Murphy III PTS under 17.5 | GSW @ NOP | draftkings | 1.91 | 1.88 | 1.63 | 61.3% | 50.7% | 53.1% | +1.4% | +17.0% | 0.4% |
| Gui Santos PTS under 9.5 | GSW @ NOP | pointsbetau | 1.87 | 1.85 | 1.63 | 61.3% | 51.9% | 54.0% | +0.9% | +14.6% | 0.3% |
| Zion Williamson PTS under 20.5 | GSW @ NOP | sportsbet | 1.96 | 1.94 | 1.73 | 57.8% | 49.6% | 51.4% | +0.9% | +13.4% | 0.2% |
| De'Anthony Melton PTS over 8.5 (9+) | GSW @ NOP | pointsbetau | 1.90 | 1.89 | 1.67 | 59.9% | 51.0% | 53.0% | +0.7% | +13.8% | 0.2% |
| Yaxel Lendeborg PTS under 19.5 | GSW @ NOP | draftkings | 1.90 | 1.89 | 1.65 | 60.7% | 50.7% | 52.9% | +0.6% | +15.3% | 0.2% |

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 100% | 32.4<br><sub>38,32,35,34,36</sub> | 16.4<br><sub>18,13,16,24,21</sub> | 15.5 · 15.5<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>7,2,4,2,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 3.7<br><sub>2,6,4,2,5</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>4,3,3,5,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.4 | 1.6 | 24.8 |
| Yaxel Lendeborg | 100% | 32.0<br><sub>34,31,30,38,34</sub> | 18.5<br><sub>12,15,18,26,22</sub> | 19.5 · 19.5<br><sub>o 47% · u 53%</sub> | 7.3<br><sub>8,8,7,8,8</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.5<br><sub>3,2,2,6,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>1,0,1,3,4</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.9 | 2.8 | 29.3 |
| Stephen Curry | 100% | 26.1<br><sub>-,-,-,-,-</sub> | 21.9<br><sub>-,-,-,-,-</sub> | 24.5 · 23.5<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 3.9<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 3.5<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.4 | 2.3 | 29.0 |
| Draymond Green | 100% | 24.8<br><sub>27,26,27,26,24</sub> | 5.4<br><sub>9,6,3,6,7</sub> | 4.5 · 4.5<br><sub>o 54% · u 46%</sub> | 4.7<br><sub>6,4,5,5,0</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 5.1<br><sub>3,11,2,2,1</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 0.7<br><sub>3,2,0,2,1</sub> | 0.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.7 | 2.0 | 15.2 |
| De'Anthony Melton | 99% | 23.0<br><sub>27,27,27,30,24</sub> | 10.6<br><sub>2,24,17,3,13</sub> | 8.5 · 8.5<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>3,4,7,6,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.9<br><sub>7,7,3,9,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.7<br><sub>0,8,5,1,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.4 | 0.6 | 1.7 | 16.8 |
| Gui Santos | 100% | 21.4<br><sub>23,24,8,17,25</sub> | 8.8<br><sub>13,22,5,4,9</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>5,3,2,0,5</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>3,1,0,2,3</sub> |  | 0.9<br><sub>3,2,1,0,1</sub> |  | 0.9 | 0.4 | 1.3 | 15.3 |
| Charles Bassey | 98% | 14.8<br><sub>26,22,23,23,22</sub> | 7.7<br><sub>13,10,12,17,7</sub> | 8.5 · 10.5<br><sub>o 47% · u 53%</sub> | 5.9<br><sub>9,7,5,12,6</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 0.7<br><sub>3,1,2,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 1.0 | 14.3 |
| Brandon Williams | 91% | 14.6<br><sub>-,13,13,14,18</sub> | 9.2<br><sub>-,14,6,9,15</sub> |  | 1.9<br><sub>-,2,2,3,4</sub> |  | 2.3<br><sub>-,3,2,5,2</sub> |  | 0.5<br><sub>-,0,1,1,1</sub> |  | 0.6 | 0.3 | 1.3 | 13.4 |
| Al Horford | 99% | 14.3<br><sub>18,13,20,16,16</sub> | 4.9<br><sub>7,2,6,2,5</sub> | 5.5 · 5.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>3,2,9,7,5</sub> |  | 1.4<br><sub>2,2,4,1,3</sub> |  | 0.7<br><sub>1,0,2,0,1</sub> |  | 0.4 | 0.8 | 0.4 | 9.7 |
| Georges Niang | 99% | 13.8<br><sub>8,19,14,20,14</sub> | 6.0<br><sub>0,11,0,9,5</sub> |  | 2.0<br><sub>1,3,0,4,0</sub> |  | 0.8<br><sub>0,2,0,2,0</sub> |  | 0.9<br><sub>0,3,0,3,1</sub> |  | 0.3 | 0.1 | 0.6 | 8.9 |
| Will Richard | 99% | 13.4<br><sub>17,17,22,9,12</sub> | 4.3<br><sub>3,3,2,3,0</sub> |  | 1.7<br><sub>2,2,2,2,4</sub> |  | 0.8<br><sub>2,1,2,1,2</sub> |  | 0.5<br><sub>1,1,0,1,0</sub> |  | 0.8 | 0.1 | 0.5 | 6.8 |
| LJ Cryer | 52% | 7.0<br><sub>11,-,2,-,-</sub> | 3.4<br><sub>3,-,2,-,-</sub> |  | 0.5<br><sub>0,-,0,-,-</sub> |  | 0.7<br><sub>2,-,0,-,-</sub> |  | 0.5<br><sub>1,-,0,-,-</sub> |  | 0.1 | 0.0 | 0.3 | 4.7 |
| Graham Ike | 72% | 6.3<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.4 | 5.2 |
| Malevy Leons | 52% | 5.6<br><sub>-,-,2,-,-</sub> | 1.8<br><sub>-,-,0,-,-</sub> |  | 1.1<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 3.2 |

</details>

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trey Murphy III | 100% | 31.4<br><sub>35,34,35,-,35</sub> | 16.4<br><sub>9,25,30,-,21</sub> | 17.5 · 17.5<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>9,2,5,-,6</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>2,0,3,-,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.5<br><sub>1,3,4,-,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.4 | 0.4 | 1.6 | 24.2 |
| Zion Williamson | 100% | 31.0<br><sub>40,31,-,38,35</sub> | 20.0<br><sub>25,25,-,34,18</sub> | 21.5 · 20.5<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>4,7,-,12,5</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>0,5,-,5,5</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.3<br><sub>0,0,-,2,0</sub> |  | 1.2 | 0.7 | 2.4 | 29.2 |
| Jeremiah Fears | 100% | 30.3<br><sub>40,28,37,37,34</sub> | 14.8<br><sub>7,11,11,21,20</sub> | 16.5 · 16.5<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>7,1,2,3,7</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.5<br><sub>11,4,5,6,10</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>0,0,1,0,0</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.5 | 0.4 | 2.9 | 24.7 |
| Saddiq Bey | 99% | 28.1<br><sub>40,25,31,29,32</sub> | 13.6<br><sub>21,8,6,12,20</sub> | 12.5 · 13.5<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>4,6,7,3,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.4<br><sub>3,3,5,0,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.9<br><sub>2,0,0,2,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.2 | 0.9 | 20.4 |
| Herbert Jones | 100% | 23.8<br><sub>21,34,32,-,-</sub> | 7.0<br><sub>7,7,2,-,-</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>3,6,5,-,-</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>4,3,2,-,-</sub> |  | 0.9<br><sub>1,1,0,-,-</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 1.4 | 0.4 | 1.3 | 12.0 |
| Jalen Green | 99% | 23.3<br><sub>19,24,30,-,-</sub> | 11.4<br><sub>5,15,13,-,-</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>1,4,5,-,-</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.7<br><sub>0,2,5,-,-</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.2<br><sub>1,2,0,-,-</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.3 | 1.9 | 17.3 |
| Yves Missi | 100% | 19.3<br><sub>22,31,12,-,17</sub> | 5.9<br><sub>4,2,2,-,2</sub> | 5.5 · 5.5<br><sub>o 54% · u 46%</sub> | 6.6<br><sub>8,12,5,-,9</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 1.2<br><sub>0,4,0,-,1</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.4 | 1.2 | 0.9 | 13.6 |
| Derik Queen | 99% | 18.9<br><sub>21,16,31,19,20</sub> | 10.1<br><sub>11,11,22,7,12</sub> | 9.5 · 9.5<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>9,8,12,4,10</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>2,2,1,3,1</sub> |  | 0.4<br><sub>0,0,2,1,0</sub> |  | 0.8 | 0.8 | 2.1 | 18.3 |
| Jordan Poole | 96% | 18.5<br><sub>27,23,24,19,19</sub> | 9.4<br><sub>28,16,23,10,6</sub> |  | 1.7<br><sub>0,5,1,2,0</sub> |  | 2.4<br><sub>3,2,0,3,2</sub> |  | 1.4<br><sub>6,3,3,2,1</sub> |  | 0.7 | 0.2 | 1.4 | 13.5 |
| Trendon Watford | 91% | 12.9<br><sub>-,18,24,22,18</sub> | 4.8<br><sub>-,0,10,7,2</sub> |  | 2.6<br><sub>-,6,3,6,4</sub> |  | 1.2<br><sub>-,3,1,2,1</sub> |  | 0.1<br><sub>-,0,0,1,0</sub> |  | 0.4 | 0.3 | 0.9 | 8.6 |
| Bryce McGowens | 80% | 12.0<br><sub>6,-,11,34,31</sub> | 5.0<br><sub>2,-,3,18,22</sub> |  | 1.4<br><sub>1,-,3,2,6</sub> |  | 0.8<br><sub>1,-,1,2,3</sub> |  | 0.5<br><sub>0,-,0,4,3</sub> |  | 0.5 | 0.1 | 0.4 | 7.3 |
| DeAndre Jordan | 38% | 7.9<br><sub>-,-,-,26,-</sub> | 2.2<br><sub>-,-,-,3,-</sub> |  | 3.1<br><sub>-,-,-,11,-</sub> |  | 0.4<br><sub>-,-,-,1,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.4 | 5.7 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-07/`._
