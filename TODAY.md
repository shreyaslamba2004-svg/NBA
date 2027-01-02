# NBA model · Fri 01 Jan 2027 (US date)

Updated **Sat 02 Jan, 12:58 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2027-01-01/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaren Jackson Jr. PTS over 24.5 (25+) | BOS @ UTA | draftkings | 17.60 | 15.53 | 10.30 | 9.7% | 5.3% | 6.4% | +13.3% | +70.9% | 0.2% |
| Jaren Jackson Jr. PRA over 34.5 (35+) | BOS @ UTA | draftkings | 20.40 | 18.02 | 11.97 | 8.4% | 4.6% | 5.5% | +13.2% | +70.5% | 0.2% |
| Jaren Jackson Jr. PR over 29.5 (30+) | BOS @ UTA | draftkings | 13.80 | 12.27 | 8.23 | 12.2% | 6.8% | 8.2% | +12.5% | +67.7% | 0.2% |
| Jaren Jackson Jr. PRA over 29.5 (30+) | BOS @ UTA | draftkings | 9.50 | 8.48 | 5.73 | 17.4% | 9.8% | 11.8% | +12.0% | +65.8% | 0.4% |
| Jaren Jackson Jr. PA over 24.5 (25+) | BOS @ UTA | draftkings | 10.80 | 9.81 | 6.82 | 14.7% | 8.6% | 10.2% | +10.1% | +58.5% | 0.3% |
| Jaren Jackson Jr. PR over 24.5 (25+) | BOS @ UTA | draftkings | 6.11 | 5.59 | 3.94 | 25.4% | 15.3% | 17.9% | +9.3% | +55.2% | 0.4% |
| Jaren Jackson Jr. PTS over 19.5 (20+) | BOS @ UTA | draftkings | 6.82 | 6.27 | 4.44 | 22.5% | 13.7% | 16.0% | +8.8% | +53.4% | 0.4% |
| Jaren Jackson Jr. PR over 34.5 (35+) | BOS @ UTA | draftkings | 27.00 | 25.19 | 18.33 | 5.5% | 3.5% | 4.0% | +7.2% | +47.3% | 0.1% |
| Jaren Jackson Jr. PRA over 24.5 (25+) | BOS @ UTA | draftkings | 4.35 | 4.06 | 2.97 | 33.7% | 21.5% | 24.6% | +7.1% | +46.6% | 0.5% |
| Jaren Jackson Jr. PA over 29.5 (30+) | BOS @ UTA | draftkings | 23.00 | 21.60 | 15.93 | 6.3% | 4.1% | 4.6% | +6.5% | +44.4% | 0.1% |
| Jaren Jackson Jr. PA over 19.5 (20+) | BOS @ UTA | draftkings | 4.43 | 4.21 | 3.18 | 31.4% | 21.1% | 23.7% | +5.2% | +39.2% | 0.4% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| BOS @ UTA | Sat 02 Jan 13:30 | 117.8–107.0 | BOS 78% | 1.28 / 4.56 | UTA +10.5 | 224.5 | UTA +8.5 covers 43%; o223.5 53% |

### BOS @ UTA
Out: Ace Bailey (UTA), Josh Green (UTA), Jaxson Hayes (UTA), Jusuf Nurkic (UTA), Darryn Peterson (UTA), Devin Carter (BOS), Mitchell Robinson (BOS), Jayson Tatum (BOS)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cam Thomas PTS under 11.5 | BOS @ UTA | sportsbet | 2.02 | 1.95 | 1.70 | 58.7% | 48.7% | 51.2% | +3.5% | +18.5% | 0.9% |
| Cam Thomas PTS under 12.5 | BOS @ UTA | unibet | 1.88 | 1.82 | 1.54 | 64.9% | 51.7% | 55.1% | +3.4% | +21.8% | 0.9% |
| Keyonte George PTS over 18.5 (19+) | BOS @ UTA | tab | 1.95 | 1.90 | 1.75 | 57.3% | 51.2% | 52.7% | +2.9% | +11.8% | 0.8% |
| Jaren Jackson Jr. PTS over 11.5 (12+) | BOS @ UTA | sportsbet | 1.85 | 1.83 | 1.55 | 64.4% | 51.2% | 54.6% | +0.9% | +19.0% | 0.3% |
| Paul George PTS under 22.5 | BOS @ UTA | draftkings | 1.92 | 1.90 | 1.74 | 57.6% | 50.9% | 52.6% | +0.9% | +10.4% | 0.2% |
| Jaren Jackson Jr. PR over 16.5 (17+) | BOS @ UTA | draftkings | 1.96 | 1.95 | 1.61 | 62.0% | 47.6% | 51.3% | +0.7% | +21.7% | 0.2% |

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Paul George | 91% | 33.3<br><sub>32,43,25,35,33</sub> | 22.0<br><sub>30,21,6,20,25</sub> | 22.5 · 22.5<br><sub>o 47% · u 53%</sub> | 5.4<br><sub>4,3,3,8,5</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>2,1,2,6,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>6,3,2,4,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.2 | 0.4 | 2.6 | 31.9 |
| Derrick White | 98% | 32.6<br><sub>36,38,23,33,28</sub> | 17.9<br><sub>16,15,20,12,5</sub> | 16.5 · 16.5<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>5,9,6,3,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.7<br><sub>7,6,2,7,2</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>3,1,2,2,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.9 | 1.5 | 28.0 |
| Payton Pritchard | 91% | 32.3<br><sub>31,30,27,34,35</sub> | 19.7<br><sub>12,11,19,28,27</sub> | 18.5 · 18.5<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>2,4,2,3,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>4,2,6,5,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>2,1,3,7,5</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.2 | 1.7 | 28.8 |
| Neemias Queta | 99% | 26.3<br><sub>-,27,28,23,20</sub> | 13.3<br><sub>-,17,15,16,11</sub> | 12.5 · 12.5<br><sub>o 50% · u 50%</sub> | 9.0<br><sub>-,16,9,7,5</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>-,2,3,1,0</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.4<br><sub>-,3,1,0,1</sub> |  | 0.7 | 1.2 | 1.5 | 25.0 |
| Sam Hauser | 99% | 24.7<br><sub>13,16,15,17,18</sub> | 9.8<br><sub>3,0,3,6,6</sub> | 9.5 · 9.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>0,2,1,2,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>4,2,0,1,0</sub> |  | 2.0<br><sub>1,0,1,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.7 | 0.2 | 0.4 | 15.2 |
| Baylor Scheierman | 91% | 24.5<br><sub>18,28,16,16,26</sub> | 10.2<br><sub>2,6,13,7,5</sub> | 9.5 · 8.5<br><sub>o 49% · u 51%</sub> | 5.7<br><sub>9,4,4,4,8</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>1,1,1,4,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>0,2,3,1,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.1 | 1.1 | 18.1 |
| Jordan Walsh | 97% | 17.7<br><sub>19,15,19,18,7</sub> | 6.7<br><sub>2,7,10,8,2</sub> | – · 5.5<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>4,6,7,3,4</sub> |  | 0.8<br><sub>1,2,1,1,0</sub> |  | 0.9<br><sub>0,1,2,2,0</sub> |  | 0.7 | 0.4 | 0.4 | 11.5 |
| Luka Garza | 77% | 16.2<br><sub>20,-,7,5,5</sub> | 7.5<br><sub>6,-,10,3,3</sub> |  | 3.7<br><sub>3,-,5,1,0</sub> |  | 1.5<br><sub>0,-,1,1,0</sub> |  | 0.8<br><sub>2,-,1,1,1</sub> |  | 0.4 | 0.5 | 0.6 | 12.8 |
| Hugo Gonzalez | 96% | 15.7<br><sub>9,4,12,5,9</sub> | 5.2<br><sub>0,0,3,2,5</sub> |  | 3.4<br><sub>5,0,0,1,2</sub> |  | 0.8<br><sub>0,0,0,0,0</sub> |  | 0.6<br><sub>0,0,1,0,1</sub> |  | 0.6 | 0.4 | 0.7 | 9.4 |
| Mike Conley | 43% | 14.3<br><sub>-,-,7,-,-</sub> | 5.4<br><sub>-,-,0,-,-</sub> |  | 1.7<br><sub>-,-,1,-,-</sub> |  | 2.8<br><sub>-,-,2,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.7 | 0.2 | 0.7 | 9.9 |
| Ron Harper Jr. | 58% | 12.3<br><sub>-,-,7,-,1</sub> | 4.7<br><sub>-,-,0,-,0</sub> |  | 1.5<br><sub>-,-,1,-,1</sub> |  | 0.7<br><sub>-,-,1,-,0</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.5 | 0.2 | 0.3 | 6.9 |
| Chris Cenac Jr. | 52% | 10.1<br><sub>-,-,5,-,4</sub> | 3.7<br><sub>-,-,2,-,0</sub> |  | 2.9<br><sub>-,-,2,-,1</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.4 | 0.2 | 0.5 | 7.2 |
| Dillon Mitchell | 52% | 8.9<br><sub>-,-,7,-,-</sub> | 7.2<br><sub>-,-,0,-,-</sub> |  | 2.1<br><sub>-,-,3,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.2 | 0.4 | 9.8 |
| Amari Williams | 35% | 6.9<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.5 | 4.0 |

</details>

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 35.8<br><sub>36,37,35,38,37</sub> | 21.1<br><sub>21,17,17,21,19</sub> | 18.5 · 18.5<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>6,6,3,1,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 8.3<br><sub>12,17,8,14,11</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>2,1,2,1,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.2 | 3.6 | 33.1 |
| Lauri Markkanen | 99% | 35.4<br><sub>35,40,37,38,35</sub> | 21.0<br><sub>20,30,19,25,24</sub> | 19.5 · 19.5<br><sub>o 51% · u 49%</sub> | 6.8<br><sub>9,5,8,4,8</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>2,1,2,3,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 3.3<br><sub>3,7,3,6,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.4 | 1.9 | 29.9 |
| Svi Mykhailiuk | 91% | 27.0<br><sub>22,22,21,28,27</sub> | 9.8<br><sub>3,6,6,10,23</sub> | 8.5 · 8.5<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>3,1,0,3,6</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>3,3,0,1,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>1,2,2,2,7</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.5 | 0.2 | 1.0 | 14.8 |
| Jaren Jackson Jr. | 98% | 25.9<br><sub>21,19,22,21,20</sub> | 14.8<br><sub>10,8,15,7,8</sub> | 11.5 · 11.5<br><sub>o 55% · u 45%</sub> | 5.0<br><sub>7,5,4,7,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>2,1,1,5,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.3<br><sub>0,0,2,1,0</sub> |  | 0.9 | 0.9 | 1.9 | 21.9 |
| Brice Sensabaugh | 99% | 25.0<br><sub>19,24,21,10,22</sub> | 12.5<br><sub>9,8,7,0,14</sub> | 12.5 · 12.5<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>2,2,1,2,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>0,0,3,0,1</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 2.1<br><sub>1,2,1,0,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.6 | 0.2 | 1.4 | 18.2 |
| Mo Bamba | 48% | 22.8<br><sub>-,-,-,-,28</sub> | 6.9<br><sub>-,-,-,-,6</sub> | 6.5 · 6.5<br><sub>o 53% · u 47%</sub> | 7.1<br><sub>-,-,-,-,12</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.5 | 1.1 | 0.9 | 15.2 |
| Cam Thomas | 98% | 20.4<br><sub>12,13,24,24,12</sub> | 11.1<br><sub>5,16,18,18,5</sub> | 12.5 · 11.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>1,4,2,2,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 3.0<br><sub>0,1,5,4,0</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.2<br><sub>1,2,2,0,0</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.4 | 0.1 | 1.3 | 16.2 |
| Josh Okogie | 99% | 19.6<br><sub>14,17,15,10,16</sub> | 5.6<br><sub>0,3,3,5,0</sub> | 5.5 · 5.5<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>4,3,5,4,0</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.1<br><sub>0,1,1,1,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.7<br><sub>0,1,1,1,0</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 0.9 | 0.3 | 0.8 | 9.8 |
| Isaiah Collier | 67% | 17.5<br><sub>-,-,6,10,12</sub> | 7.4<br><sub>-,-,4,7,0</sub> |  | 2.4<br><sub>-,-,1,2,1</sub> |  | 4.2<br><sub>-,-,1,4,3</sub> |  | 0.5<br><sub>-,-,0,0,0</sub> |  | 0.6 | 0.2 | 1.3 | 14.0 |
| Kyle Filipowski | 48% | 14.3<br><sub>-,-,-,4,-</sub> | 6.8<br><sub>-,-,-,0,-</sub> |  | 4.6<br><sub>-,-,-,1,-</sub> |  | 1.4<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.2 | 0.8 | 12.9 |
| Chucky Hepburn | 52% | 12.6 | 0.4 |  | 1.4 |  | 1.9 |  | 0.0 |  | 0.4 | 0.2 | 0.6 | 3.7 |
| Harrison Ingram | 43% | 11.9<br><sub>-,-,-,-,-</sub> | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 1.5 |
| Jonas Aidoo | 52% | 11.2<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 6.3<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 7.3 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2027-01-01/`._
