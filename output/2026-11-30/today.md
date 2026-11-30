# NBA model · Mon 30 Nov 2026 (US date)

Updated **Mon 30 Nov, 11:36 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-11-30/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Domantas Sabonis AST over 9.5 (10+) | NOP @ SAC | draftkings | 18.80 | 16.21 | 8.61 | 11.6% | 5.0% | 6.2% | +16.1% | +118.5% | 0.2% |
| Sion James AST over 5.5 (6+) | WAS @ CHA | draftkings | 19.00 | 16.56 | 8.99 | 11.1% | 4.9% | 6.0% | +14.8% | +111.4% | 0.2% |
| Domantas Sabonis PA over 34.5 (35+) | NOP @ SAC | draftkings | 22.00 | 19.23 | 10.53 | 9.5% | 4.2% | 5.2% | +14.3% | +108.9% | 0.2% |
| Domantas Sabonis PA over 29.5 (30+) | NOP @ SAC | draftkings | 9.90 | 8.67 | 4.76 | 21.0% | 9.4% | 11.5% | +14.2% | +108.1% | 0.4% |
| Trey Murphy III AST over 5.5 (6+) | NOP @ SAC | draftkings | 12.00 | 10.65 | 6.01 | 16.6% | 7.8% | 9.4% | +12.7% | +99.6% | 0.3% |
| Amen Thompson AST over 7.5 (8+) | LAL @ HOU | draftkings | 25.00 | 22.37 | 12.82 | 7.8% | 3.7% | 4.5% | +11.8% | +95.0% | 0.1% |
| Keegan Murray REB over 9.5 (10+) | NOP @ SAC | draftkings | 15.60 | 13.95 | 8.01 | 12.5% | 6.0% | 7.2% | +11.8% | +94.7% | 0.2% |
| Amen Thompson AST over 5.5 (6+) | LAL @ HOU | draftkings | 7.30 | 6.61 | 3.90 | 25.7% | 12.8% | 15.1% | +10.5% | +87.4% | 0.4% |
| Trey Murphy III PA over 34.5 (35+) | NOP @ SAC | draftkings | 19.00 | 17.27 | 10.30 | 9.7% | 4.9% | 5.8% | +9.9% | +84.4% | 0.1% |
| Domantas Sabonis AST over 7.5 (8+) | NOP @ SAC | draftkings | 6.54 | 5.95 | 3.55 | 28.2% | 14.3% | 16.8% | +9.9% | +84.4% | 0.4% |
| Keegan Murray PRA over 29.5 (30+) | NOP @ SAC | draftkings | 10.00 | 9.11 | 5.44 | 18.4% | 9.3% | 11.0% | +9.8% | +83.9% | 0.3% |
| Domantas Sabonis PTS over 24.5 (25+) | NOP @ SAC | draftkings | 11.80 | 10.79 | 6.50 | 15.4% | 7.9% | 9.3% | +9.4% | +81.6% | 0.2% |
| Keegan Murray REB over 7.5 (8+) | NOP @ SAC | draftkings | 5.95 | 5.49 | 3.39 | 29.5% | 15.7% | 18.2% | +8.3% | +75.3% | 0.4% |
| Domantas Sabonis PR over 39.5 (40+) | NOP @ SAC | draftkings | 10.10 | 9.33 | 5.77 | 17.3% | 9.2% | 10.7% | +8.2% | +75.2% | 0.2% |
| Trey Murphy III PRA over 39.5 (40+) | NOP @ SAC | draftkings | 16.40 | 15.17 | 9.39 | 10.7% | 5.7% | 6.6% | +8.2% | +74.7% | 0.1% |
| Trey Murphy III PA over 29.5 (30+) | NOP @ SAC | draftkings | 8.60 | 7.96 | 4.93 | 20.3% | 10.9% | 12.6% | +8.1% | +74.5% | 0.3% |
| Keegan Murray PRA over 34.5 (35+) | NOP @ SAC | draftkings | 22.00 | 20.45 | 12.85 | 7.8% | 4.2% | 4.9% | +7.5% | +71.3% | 0.1% |
| Domantas Sabonis PTS over 29.5 (30+) | NOP @ SAC | draftkings | 28.00 | 26.04 | 16.40 | 6.1% | 3.3% | 3.8% | +7.4% | +70.8% | 0.1% |
| Domantas Sabonis PR over 44.5 (45+) | NOP @ SAC | draftkings | 20.20 | 18.90 | 12.03 | 8.3% | 4.6% | 5.3% | +6.9% | +67.9% | 0.1% |
| Grayson Allen PRA over 29.5 (30+) | WAS @ CHA | draftkings | 12.00 | 11.25 | 7.20 | 13.9% | 7.8% | 8.9% | +6.7% | +66.7% | 0.1% |
| Darius Acuff Jr. PA over 49.5 (50+) | NOP @ SAC | draftkings | 16.00 | 15.04 | 9.70 | 10.3% | 5.8% | 6.7% | +6.4% | +64.9% | 0.1% |
| Yves Missi PA over 14.5 (15+) | NOP @ SAC | draftkings | 15.20 | 14.31 | 9.24 | 10.8% | 6.2% | 7.0% | +6.3% | +64.5% | 0.1% |
| Grayson Allen PA over 24.5 (25+) | WAS @ CHA | draftkings | 9.60 | 9.09 | 5.98 | 16.7% | 9.7% | 11.0% | +5.6% | +60.5% | 0.2% |
| Anthony Davis AST over 3.5 (4+) | WAS @ CHA | draftkings | 5.65 | 5.35 | 3.53 | 28.3% | 16.5% | 18.7% | +5.5% | +60.1% | 0.3% |
| Anthony Davis AST over 5.5 (6+) | WAS @ CHA | draftkings | 24.00 | 22.78 | 15.09 | 6.6% | 3.9% | 4.4% | +5.3% | +59.0% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jake LaRavia REB over 1.5 (2+) | LAL @ HOU | draftkings | 2.51 | 2.18 | 1.18 | 84.9% | 37.2% | 45.9% | +15.1% | +113.2% | 2.0% |
| Domantas Sabonis PA over 24.5 (25+) | NOP @ SAC | draftkings | 3.99 | 3.77 | 2.47 | 40.4% | 23.4% | 26.5% | +5.8% | +61.4% | 0.5% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| WAS @ CHA | Tue 01 Dec 11:00 | 106.8–113.4 | WAS 32% | 3.13 / 1.47 | CHA -6.5 | 219.5 | CHA -3.5 covers 60%; o214.5 62% |
| DEN @ DET | Tue 01 Dec 11:00 | 110.7–111.4 | DEN 48% | 2.09 / 1.92 | DET -1.5 | 221.5 | DET -1.5 covers 49%; o218.5 57% |
| OKC @ BKN | Tue 01 Dec 11:30 | 117.9–108.7 | OKC 74% | 1.35 / 3.86 | BKN +9.5 | 226.5 | BKN +8.5 covers 48%; o225.5 52% |
| LAL @ HOU | Tue 01 Dec 11:30 | 110.2–113.9 | LAL 40% | 2.52 / 1.66 | HOU -3.5 | 224.5 | HOU -6.5 covers 43%; o221.5 55% |
| BOS @ DAL | Tue 01 Dec 12:00 | 114.2–106.3 | BOS 72% | 1.40 / 3.51 | DAL +7.5 | 220.5 | DAL +3.5 covers 37%; o216.5 58% |
| SAS @ MIL | Tue 01 Dec 12:00 | 119.3–107.9 | SAS 79% | 1.26 / 4.85 | MIL +11.5 | 227.5 | MIL +13.5 covers 56%; o224.5 55% |
| NOP @ SAC | Tue 01 Dec 14:00 | 116.1–114.5 | NOP 54% | 1.84 / 2.19 | SAC +1.5 | 230.5 | SAC +2.5 covers 52%; o227.5 56% |

### WAS @ CHA
Out: PJ Hall (CHA), Kon Knueppel (CHA), Dennis Schroder (CHA), Justin Champagnie (WAS), Tristan Vukcevic (WAS), Jamir Watkins (WAS)

<details><summary>WAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Dybantsa | 98% | 36.0<br><sub>38,37,33,41,36</sub> | 16.2<br><sub>23,20,16,20,16</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 6.9<br><sub>12,10,8,11,6</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>2,6,6,7,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.2<br><sub>0,2,0,2,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.2 | 0.4 | 1.9 | 26.5 |
| Anthony Davis | 99% | 35.2<br><sub>34,34,33,37,-</sub> | 22.7<br><sub>25,36,22,33,-</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 10.5<br><sub>14,11,7,13,-</sub> | 9.5<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>2,3,1,1,-</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.8<br><sub>2,0,2,1,-</sub> | 0.5<br><sub>o 52% · u 48%</sub> | 1.2 | 1.4 | 2.1 | 35.8 |
| Kyshawn George | 99% | 34.4<br><sub>40,35,36,38,30</sub> | 16.1<br><sub>20,11,24,24,13</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>2,7,3,9,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>4,5,4,3,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>4,1,6,4,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.9 | 2.0 | 24.5 |
| Trae Young | 99% | 33.8<br><sub>32,35,28,35,31</sub> | 16.5<br><sub>11,16,11,17,19</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>1,2,4,0,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 8.9<br><sub>8,5,11,12,7</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>1,4,3,1,4</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.2 | 0.2 | 2.8 | 28.1 |
| Alex Sarr | 99% | 26.2<br><sub>22,20,26,24,29</sub> | 10.3<br><sub>13,3,10,7,9</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>2,3,9,2,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>3,0,2,0,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.2<br><sub>3,1,2,1,1</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 0.7 | 1.3 | 1.3 | 17.9 |
| Bilal Coulibaly | 99% | 24.3<br><sub>26,24,25,22,27</sub> | 8.1<br><sub>3,2,12,10,15</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>8,5,3,3,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>2,0,1,1,1</sub> |  | 0.9<br><sub>0,0,4,2,4</sub> | 0.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.7 | 1.1 | 13.4 |
| Tre Johnson | 98% | 15.0<br><sub>8,4,15,8,15</sub> | 5.8<br><sub>0,2,11,0,7</sub> |  | 1.5<br><sub>2,1,2,1,2</sub> |  | 0.8<br><sub>0,0,0,0,3</sub> |  | 0.7<br><sub>0,0,3,0,1</sub> |  | 0.4 | 0.1 | 0.6 | 8.1 |
| Khris Middleton | 80% | 14.7<br><sub>20,28,20,18,9</sub> | 4.4<br><sub>8,5,6,0,0</sub> |  | 2.0<br><sub>4,2,2,5,0</sub> |  | 1.3<br><sub>1,3,2,0,1</sub> |  | 0.4<br><sub>1,0,2,0,0</sub> |  | 0.4 | 0.1 | 0.8 | 7.6 |
| Deandre Ayton | 99% | 12.3<br><sub>9,11,5,5,21</sub> | 3.7<br><sub>0,0,0,0,4</sub> |  | 3.4<br><sub>3,4,2,2,7</sub> |  | 0.5<br><sub>0,1,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.4 | 0.5 | 7.6 |
| Bub Carrington | 91% | 12.1<br><sub>-,6,3,7,14</sub> | 3.5<br><sub>-,3,0,0,0</sub> |  | 1.3<br><sub>-,0,0,2,2</sub> |  | 1.6<br><sub>-,0,0,0,2</sub> |  | 0.4<br><sub>-,1,0,0,0</sub> |  | 0.3 | 0.1 | 0.6 | 6.5 |
| Will Riley | 91% | 11.3<br><sub>10,6,9,5,17</sub> | 4.6<br><sub>0,0,4,5,6</sub> |  | 1.4<br><sub>3,1,3,0,2</sub> |  | 0.8<br><sub>0,1,1,0,0</sub> |  | 0.4<br><sub>0,0,0,1,0</sub> |  | 0.4 | 0.1 | 0.6 | 6.9 |
| Anthony Gill | 52% | 7.5<br><sub>-,-,3,-,4</sub> | 2.6<br><sub>-,-,0,-,0</sub> |  | 1.1<br><sub>-,-,2,-,0</sub> |  | 0.5<br><sub>-,-,1,-,0</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.2 |
| Tre Mann | 67% | 6.7<br><sub>-,-,3,1,9</sub> | 2.7<br><sub>-,-,0,0,2</sub> |  | 0.8<br><sub>-,-,0,0,2</sub> |  | 0.8<br><sub>-,-,0,1,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.4 |

</details>

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid | 99% | 30.9<br><sub>42,39,38,35,38</sub> | 18.7<br><sub>23,12,24,18,27</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 8.0<br><sub>11,10,6,8,4</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>4,3,3,2,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>4,2,3,2,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.8 | 2.1 | 29.5 |
| Brandon Miller | 99% | 28.9<br><sub>32,33,35,34,33</sub> | 20.3<br><sub>28,19,20,35,4</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>2,8,3,3,1</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>4,3,5,1,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 3.2<br><sub>5,5,4,4,0</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 0.9 | 0.5 | 2.1 | 27.9 |
| Moussa Diabate | 76% | 28.2<br><sub>38,30,35,38,-</sub> | 10.0<br><sub>5,21,10,14,-</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 10.8<br><sub>16,15,10,14,-</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>2,2,3,2,-</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.0<br><sub>0,0,0,0,-</sub> |  | 1.1 | 1.0 | 1.4 | 23.3 |
| Grayson Allen | 98% | 26.1<br><sub>-,-,-,-,26</sub> | 13.8<br><sub>-,-,-,-,16</sub> |  | 3.1<br><sub>-,-,-,-,1</sub> |  | 3.8<br><sub>-,-,-,-,2</sub> |  | 2.5<br><sub>-,-,-,-,2</sub> |  | 0.9 | 0.3 | 1.6 | 20.7 |
| Sion James | 99% | 24.6<br><sub>30,32,28,26,23</sub> | 5.8<br><sub>3,9,5,5,2</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>6,1,4,5,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>4,2,4,2,4</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.7<br><sub>0,1,1,1,0</sub> |  | 0.8 | 0.1 | 0.9 | 12.7 |
| Coby White | 98% | 24.1<br><sub>26,26,28,25,31</sub> | 17.6<br><sub>19,11,21,11,37</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>3,4,3,5,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 4.7<br><sub>4,9,2,6,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>2,0,5,0,5</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.2 | 2.0 | 25.6 |
| Grant Williams | 88% | 19.9<br><sub>30,-,-,15,22</sub> | 8.1<br><sub>12,-,-,0,7</sub> |  | 3.7<br><sub>4,-,-,1,4</sub> |  | 1.6<br><sub>0,-,-,0,1</sub> |  | 1.2<br><sub>2,-,-,0,2</sub> |  | 0.6 | 0.4 | 0.8 | 13.3 |
| Christian Anderson | 96% | 18.5<br><sub>14,21,25,28,17</sub> | 8.3<br><sub>5,4,25,15,5</sub> |  | 2.0<br><sub>1,1,2,1,2</sub> |  | 3.3<br><sub>4,2,3,4,8</sub> |  | 1.3<br><sub>1,0,6,3,1</sub> |  | 0.6 | 0.3 | 1.3 | 13.6 |
| Ryan Kalkbrenner | 99% | 18.0<br><sub>14,17,9,-,26</sub> | 5.8<br><sub>6,6,0,-,8</sub> |  | 5.4<br><sub>3,6,2,-,6</sub> |  | 1.0<br><sub>1,0,0,-,1</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.5 | 1.2 | 0.8 | 12.2 |
| Royce O'Neale | 99% | 15.8<br><sub>34,21,13,23,7</sub> | 4.9<br><sub>13,9,0,0,0</sub> |  | 2.9<br><sub>4,1,1,6,2</sub> |  | 1.0<br><sub>1,0,1,2,0</sub> |  | 0.8<br><sub>4,3,0,0,0</sub> |  | 0.6 | 0.2 | 0.5 | 8.8 |
| Hannes Steinbach | 67% | 11.1<br><sub>-,-,4,8,17</sub> | 4.2<br><sub>-,-,3,3,10</sub> |  | 3.8<br><sub>-,-,1,3,10</sub> |  | 0.6<br><sub>-,-,0,1,2</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.2 | 0.4 | 0.6 | 8.5 |
| Tidjane Salaun | 76% | 9.2<br><sub>5,13,17,8,-</sub> | 3.7<br><sub>0,4,0,4,-</sub> |  | 2.3<br><sub>1,2,5,1,-</sub> |  | 0.5<br><sub>0,1,1,0,-</sub> |  | 0.3<br><sub>0,0,0,1,-</sub> |  | 0.3 | 0.1 | 0.4 | 6.5 |
| Liam McNeeley | 52% | 8.1<br><sub>-,7,9,-,-</sub> | 3.5<br><sub>-,2,3,-,-</sub> |  | 1.6<br><sub>-,1,2,-,-</sub> |  | 0.6<br><sub>-,0,0,-,-</sub> |  | 0.3<br><sub>-,0,1,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.7 |

</details>


### DEN @ DET
Out: Cade Cunningham (DET), Jalen Duren (DET), Taurean Prince (DET), Duncan Robinson (DET)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.7–111.4 | DEN 48% | 2.09 / 1.92 | DET -1.5 | 221.5 | DET -1.5 covers 49%; o218.5 57% |
| Expected (weighted by chance each plays) | 110.5–111.7 | DEN 46% | 2.15 / 1.87 | DET -1.5 | 222.5 | DET -1.5 covers 51%; o218.5 58% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Spencer Jones (DEN) | Day-To-Day | 70% | 14.8 | 3.2 | 2.1 | 0.5 | 0.3 | 0.4 | 0.4 | 0.6 | 5.9 | small |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 38.5<br><sub>38,36,45,36,35</sub> | 24.5<br><sub>21,14,45,20,36</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>7,2,5,2,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.3<br><sub>2,7,7,3,1</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.7<br><sub>2,1,6,2,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.7 | 2.6 | 34.4 |
| Nikola Jokic | 99% | 38.4<br><sub>39,38,42,33,36</sub> | 24.9<br><sub>24,26,37,18,17</sub> | 23.5 · –<br><sub>o 49% · u 51%</sub> | 12.2<br><sub>8,7,18,11,9</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 9.6<br><sub>9,11,11,5,15</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>3,2,1,1,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.6 | 0.9 | 3.8 | 46.7 |
| Christian Braun | 99% | 33.5<br><sub>35,31,38,29,32</sub> | 12.4<br><sub>15,19,21,15,20</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>5,5,8,2,8</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>3,3,3,4,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>1,3,3,3,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.3 | 0.4 | 1.2 | 19.2 |
| Cameron Johnson | 98% | 31.1<br><sub>26,29,36,34,28</sub> | 12.6<br><sub>8,19,16,17,14</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>5,3,2,5,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>1,6,5,3,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.8<br><sub>0,2,4,4,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.3 | 1.2 | 18.8 |
| Aaron Gordon | 99% | 30.0<br><sub>31,31,33,24,28</sub> | 11.6<br><sub>13,18,18,1,8</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>8,3,8,3,6</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>2,2,5,3,4</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.1<br><sub>0,1,1,0,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.6 | 0.4 | 1.3 | 19.2 |
| DeMar DeRozan | 96% | 20.7<br><sub>25,22,18,17,22</sub> | 10.0<br><sub>18,15,4,9,10</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>2,2,0,5,2</sub> |  | 2.1<br><sub>2,2,1,1,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.2<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.2 | 1.1 | 14.1 |
| Julian Strawther | 52% | 12.5<br><sub>-,-,-,-,15</sub> | 5.2<br><sub>-,-,-,-,5</sub> |  | 1.5<br><sub>-,-,-,-,3</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> |  | 0.6<br><sub>-,-,-,-,1</sub> |  | 0.4 | 0.1 | 0.6 | 7.5 |
| Marvin Bagley III | 99% | 12.1<br><sub>9,10,11,12,12</sub> | 5.7<br><sub>4,10,2,9,6</sub> |  | 3.7<br><sub>3,6,2,3,5</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.2<br><sub>0,2,0,1,0</sub> |  | 0.3 | 0.5 | 0.7 | 9.8 |
| Trevon Brazile | 98% | 10.8<br><sub>11,11,15,12,4</sub> | 3.1<br><sub>0,4,8,0,0</sub> |  | 2.6<br><sub>6,4,0,3,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.2<br><sub>0,0,2,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 6.0 |
| Cam Whitmore | 58% | 7.9<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 5.5 |
| Tyus Jones | 76% | 7.5<br><sub>9,14,8,12,-</sub> | 1.6<br><sub>0,5,0,2,-</sub> |  | 0.7<br><sub>0,3,0,2,-</sub> |  | 1.1<br><sub>0,4,1,1,-</sub> |  | 0.1<br><sub>0,1,0,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.4 |
| Bryce Hopkins | 52% | 7.4<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.9 |
| Ryan Nembhard | 52% | 6.9<br><sub>-,-,-,-,10</sub> | 2.6<br><sub>-,-,-,-,2</sub> |  | 1.6<br><sub>-,-,-,-,0</sub> |  | 0.8<br><sub>-,-,-,-,3</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.5 | 5.1 |
| Zeke Nnaji | 36% | 6.2<br><sub>-,-,-,3,-</sub> | 1.9<br><sub>-,-,-,1,-</sub> |  | 1.4<br><sub>-,-,-,1,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.3 | 3.5 |
| Alpha Diallo | 38% | 5.7<br><sub>-,-,-,3,-</sub> | 1.9<br><sub>-,-,-,2,-</sub> |  | 1.0<br><sub>-,-,-,1,-</sub> |  | 0.4<br><sub>-,-,-,1,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.2 |
| DaRon Holmes II | 52% | 5.6<br><sub>-,-,-,3,-</sub> | 2.2<br><sub>-,-,-,0,-</sub> |  | 1.1<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.1 | 0.1 | 0.3 | 3.6 |

</details>

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 34.1<br><sub>36,39,38,35,28</sub> | 17.0<br><sub>17,14,11,15,13</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>4,4,5,4,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 6.3<br><sub>9,1,3,10,3</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>3,2,1,1,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2 | 0.2 | 2.2 | 27.2 |
| Ausar Thompson | 99% | 30.9<br><sub>34,33,38,31,26</sub> | 12.3<br><sub>10,13,18,6,12</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 7.9<br><sub>7,6,11,10,6</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 5.7<br><sub>4,3,5,7,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.7 | 1.1 | 2.0 | 26.0 |
| Kevin Huerter | 98% | 30.7<br><sub>36,36,30,32,24</sub> | 13.3<br><sub>11,20,2,13,6</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>1,3,3,6,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>7,3,1,5,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>1,4,0,1,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.7 | 1.6 | 21.1 |
| John Collins | 99% | 26.9<br><sub>30,20,22,26,25</sub> | 13.5<br><sub>20,3,18,12,12</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 5.8<br><sub>7,6,6,4,8</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.2<br><sub>2,1,0,0,1</sub> |  | 1.3<br><sub>4,0,4,2,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.8 | 0.8 | 1.4 | 20.5 |
| Paul Reed | 98% | 26.4<br><sub>20,28,26,22,23</sub> | 13.7<br><sub>17,8,16,9,14</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 7.7<br><sub>7,7,5,6,7</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>1,3,2,1,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.4<br><sub>0,0,0,0,2</sub> |  | 1.3 | 1.1 | 1.6 | 23.9 |
| Isaiah Joe | 97% | 25.6<br><sub>16,18,26,30,27</sub> | 14.9<br><sub>11,9,19,21,22</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>2,1,2,4,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>2,0,3,0,3</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 2.7<br><sub>3,1,3,5,5</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.2 | 0.9 | 19.6 |
| Javonte Green | 98% | 25.4<br><sub>35,23,18,27,28</sub> | 9.4<br><sub>18,12,6,6,10</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>7,1,3,2,11</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.0<br><sub>0,0,1,1,0</sub> |  | 1.4<br><sub>3,3,2,2,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.4 | 0.4 | 0.6 | 14.2 |
| Ronald Holland II | 98% | 20.1<br><sub>-,-,10,17,20</sub> | 8.2<br><sub>-,-,2,13,7</sub> |  | 4.4<br><sub>-,-,4,3,7</sub> |  | 1.6<br><sub>-,-,0,1,1</sub> |  | 0.8<br><sub>-,-,0,2,1</sub> |  | 0.9 | 0.5 | 1.1 | 14.2 |
| Elijah Harkless | 63% | 18.5<br><sub>14,-,-,14,27</sub> | 7.5<br><sub>6,-,-,7,14</sub> |  | 2.3<br><sub>2,-,-,1,4</sub> |  | 3.8<br><sub>4,-,-,2,8</sub> |  | 0.7<br><sub>0,-,-,2,2</sub> |  | 0.7 | 0.2 | 0.9 | 13.6 |
| Chaz Lanier | 71% | 13.2<br><sub>16,6,-,7,13</sub> | 4.8<br><sub>9,0,-,2,3</sub> |  | 1.2<br><sub>1,0,-,2,1</sub> |  | 0.7<br><sub>0,0,-,0,1</sub> |  | 0.7<br><sub>3,0,-,0,1</sub> |  | 0.2 | 0.1 | 0.1 | 6.7 |
| Ugonna Onyenso | 3% | 8.7 | 3.8 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.3 | 0.2 | 0.4 | 6.2 |
| Tolu Smith | 38% | 7.9<br><sub>3,-,-,-,-</sub> | 3.1<br><sub>3,-,-,-,-</sub> |  | 2.6<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 6.2 |
| Isaac Jones | 38% | 6.0<br><sub>-,-,-,-,-</sub> | 7.0<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 8.8 |

</details>


### OKC @ BKN
Out: Nolan Traore (BKN), Moritz Wagner (BKN), Chet Holmgren (OKC), Aday Mara (OKC), Nikola Topic (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Jaylin Williams (OKC)

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 35.0<br><sub>37,-,38,37,35</sub> | 35.5<br><sub>40,-,38,32,31</sub> | 31.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>3,-,5,3,1</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 6.3<br><sub>8,-,7,5,8</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>4,-,4,1,4</sub> | 2.5<br><sub>o 42% · u 57%</sub> | 1.5 | 0.9 | 2.8 | 45.8 |
| Ajay Mitchell | 99% | 31.0<br><sub>31,22,35,31,33</sub> | 17.7<br><sub>8,17,12,25,24</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>2,3,4,3,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 4.6<br><sub>4,3,3,3,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>1,2,2,2,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.5 | 0.3 | 1.9 | 26.2 |
| Jared McCain | 99% | 30.1<br><sub>30,29,36,28,31</sub> | 15.8<br><sub>18,20,13,9,9</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>3,2,5,1,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>0,3,0,1,1</sub> |  | 2.5<br><sub>3,2,1,1,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.2 | 1.6 | 21.2 |
| Isaiah Hartenstein | 99% | 29.4<br><sub>28,23,30,31,32</sub> | 10.2<br><sub>5,2,18,8,2</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 11.4<br><sub>8,8,9,16,12</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>4,4,3,6,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 0.9 | 1.8 | 25.9 |
| Kenrich Williams | 98% | 24.1<br><sub>28,26,26,25,22</sub> | 9.5<br><sub>6,12,20,13,8</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>2,4,9,5,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>4,2,2,1,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.3<br><sub>1,2,4,3,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.2 | 0.9 | 16.2 |
| Micah Peavy | 96% | 22.4<br><sub>9,31,24,25,24</sub> | 5.8<br><sub>2,9,7,2,6</sub> |  | 4.5<br><sub>2,6,3,7,9</sub> |  | 1.0<br><sub>0,1,2,0,1</sub> |  | 0.6<br><sub>0,1,1,0,2</sub> |  | 0.9 | 0.3 | 0.8 | 11.4 |
| Alex Caruso | 72% | 21.5<br><sub>-,-,-,26,24</sub> | 8.9<br><sub>-,-,-,11,13</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 3.1<br><sub>-,-,-,2,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>-,-,-,2,4</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.3<br><sub>-,-,-,3,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.5 | 0.6 | 1.0 | 14.8 |
| Bennett Stirtz | 99% | 20.7<br><sub>25,32,19,24,17</sub> | 8.2<br><sub>18,21,5,6,6</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>2,3,9,1,1</sub> |  | 1.8<br><sub>2,5,3,2,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.3<br><sub>4,5,1,1,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.2 | 0.7 | 12.0 |
| Josh Dix | 64% | 16.0<br><sub>-,32,16,-,5</sub> | 3.9<br><sub>-,13,0,-,3</sub> |  | 1.9<br><sub>-,5,1,-,1</sub> |  | 1.0<br><sub>-,4,1,-,0</sub> |  | 0.4<br><sub>-,3,0,-,1</sub> |  | 0.5 | 0.1 | 0.4 | 6.9 |
| Nique Clifford | 83% | 15.7<br><sub>15,26,6,12,16</sub> | 5.3<br><sub>4,11,0,0,9</sub> |  | 2.3<br><sub>5,3,0,2,2</sub> |  | 1.2<br><sub>1,0,0,0,1</sub> |  | 0.4<br><sub>0,1,0,0,1</sub> |  | 0.7 | 0.2 | 0.8 | 8.9 |
| Brooks Barnhizer | 52% | 9.9<br><sub>-,19,9,-,-</sub> | 2.9<br><sub>-,8,7,-,-</sub> |  | 2.3<br><sub>-,4,4,-,-</sub> |  | 0.7<br><sub>-,2,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.9 |

</details>

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 34.5<br><sub>39,35,39,31,35</sub> | 20.6<br><sub>27,29,28,21,28</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>9,4,9,5,6</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 4.8<br><sub>6,4,3,5,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>1,2,2,0,3</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.2 | 3.5 | 32.2 |
| Michael Porter Jr. | 91% | 33.8<br><sub>34,31,34,31,37</sub> | 19.8<br><sub>16,11,12,17,23</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 7.0<br><sub>4,6,11,2,7</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>5,2,4,0,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 3.0<br><sub>3,0,2,3,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.4 | 2.3 | 29.3 |
| Day'Ron Sharpe | 99% | 26.2<br><sub>26,26,31,20,29</sub> | 11.3<br><sub>17,6,11,7,19</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 8.8<br><sub>11,5,14,4,12</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>2,7,5,2,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 0.4<br><sub>0,0,1,0,1</sub> | 0.5<br><sub>o 35% · u 65%</sub> | 1.1 | 0.9 | 1.9 | 24.2 |
| Mikel Brown Jr. | 98% | 24.8<br><sub>24,29,23,25,26</sub> | 11.8<br><sub>18,17,6,21,9</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>1,5,2,2,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 3.6<br><sub>0,7,2,2,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>3,4,0,4,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.6 | 0.2 | 1.9 | 17.5 |
| Egor Demin | 98% | 23.6<br><sub>21,25,25,17,22</sub> | 11.2<br><sub>6,10,15,7,16</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>3,3,3,1,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.9<br><sub>2,4,4,1,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>0,2,0,1,4</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.7 | 0.3 | 1.6 | 16.7 |
| Noah Clowney | 99% | 22.9<br><sub>22,26,27,21,24</sub> | 9.0<br><sub>0,13,17,6,8</sub> |  | 4.0<br><sub>2,2,5,3,4</sub> |  | 1.5<br><sub>2,1,1,3,2</sub> |  | 1.3<br><sub>0,3,3,1,2</sub> |  | 0.5 | 0.6 | 1.0 | 14.5 |
| Danny Wolf | 91% | 21.7<br><sub>26,25,19,22,24</sub> | 8.9<br><sub>20,11,5,5,3</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>5,5,0,2,2</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>2,4,1,3,1</sub> |  | 1.3<br><sub>4,3,1,1,1</sub> |  | 0.4 | 0.5 | 1.3 | 15.7 |
| Keon Ellis | 96% | 19.1<br><sub>8,16,23,17,24</sub> | 5.4<br><sub>0,6,7,0,6</sub> |  | 1.9<br><sub>1,0,2,1,4</sub> |  | 1.4<br><sub>1,0,3,1,4</sub> |  | 0.8<br><sub>0,2,1,0,1</sub> |  | 0.8 | 0.5 | 0.7 | 8.8 |
| Grant Nelson | 91% | 15.6<br><sub>-,8,13,21,20</sub> | 4.3<br><sub>-,2,1,0,6</sub> |  | 3.5<br><sub>-,1,6,5,2</sub> |  | 1.6<br><sub>-,2,0,4,1</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.8 | 0.9 | 9.4 |
| Chaney Johnson | 64% | 9.8<br><sub>-,-,-,12,-</sub> | 3.2<br><sub>-,-,-,7,-</sub> |  | 1.7<br><sub>-,-,-,2,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,1,-</sub> |  | 0.3 | 0.3 | 0.5 | 5.5 |
| Terance Mann | 63% | 9.4<br><sub>-,3,2,7,-</sub> | 2.7<br><sub>-,0,0,2,-</sub> |  | 1.1<br><sub>-,0,0,0,-</sub> |  | 0.9<br><sub>-,0,0,0,-</sub> |  | 0.2<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.7 |
| Ben Saraf | 52% | 9.0<br><sub>-,-,-,9,-</sub> | 3.7<br><sub>-,-,-,4,-</sub> |  | 1.0<br><sub>-,-,-,2,-</sub> |  | 1.3<br><sub>-,-,-,2,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 1.0 | 6.0 |
| Tyler Bilodeau | 3% | 8.8 | 3.8 |  | 1.7 |  | 0.8 |  | 0.2 |  | 0.2 | 0.2 | 0.4 | 6.3 |
| Josh Minott | 52% | 7.9<br><sub>-,2,-,9,-</sub> | 4.0<br><sub>-,0,-,3,-</sub> |  | 1.5<br><sub>-,0,-,1,-</sub> |  | 0.5<br><sub>-,0,-,0,-</sub> |  | 0.4<br><sub>-,0,-,1,-</sub> |  | 0.4 | 0.3 | 0.5 | 5.9 |
| Drake Powell | 58% | 7.2<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.6 |
| Joshua Jefferson | 80% | 6.2<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 1.0 |

</details>


### LAL @ HOU
Out: Steven Adams (HOU)

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic | 99% | 35.6<br><sub>42,37,36,33,39</sub> | 31.4<br><sub>36,29,25,28,31</sub> | 32.5 · –<br><sub>o 49% · u 51%</sub> | 6.3<br><sub>6,5,4,4,6</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 7.1<br><sub>7,7,8,8,8</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 3.7<br><sub>5,2,2,3,1</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.8 | 0.4 | 4.3 | 44.7 |
| Austin Reaves | 98% | 33.6<br><sub>-,-,-,-,36</sub> | 20.2<br><sub>-,-,-,-,21</sub> | 21.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>-,-,-,-,8</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>-,-,-,-,1</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>-,-,-,-,5</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.4 | 3.0 | 28.0 |
| Walker Kessler | 99% | 29.1<br><sub>-,31,30,36,35</sub> | 10.5<br><sub>-,10,15,10,10</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 9.7<br><sub>-,11,7,12,13</sub> | 9.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>-,1,2,0,4</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.1<br><sub>-,0,1,0,0</sub> |  | 0.8 | 1.7 | 1.5 | 21.8 |
| Quentin Grimes | 99% | 26.4<br><sub>42,35,35,30,26</sub> | 10.1<br><sub>47,20,13,9,9</sub> | 13.5 · –<br><sub>o 43% · u 57%</sub> | 2.9<br><sub>6,7,5,3,0</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>3,4,7,8,1</sub> |  | 1.4<br><sub>10,4,1,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.3 | 1.3 | 15.2 |
| Jake LaRavia | 98% | 24.5<br><sub>23,30,24,37,34</sub> | 6.5<br><sub>4,4,6,15,10</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>5,6,3,10,3</sub> |  | 1.4<br><sub>2,2,0,1,0</sub> |  | 0.7<br><sub>0,0,1,1,2</sub> |  | 1.2 | 0.5 | 1.0 | 11.7 |
| Matisse Thybulle | 99% | 19.8<br><sub>31,21,27,27,21</sub> | 5.6<br><sub>7,2,14,14,0</sub> | 5.5 · –<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>6,1,1,4,2</sub> |  | 0.9<br><sub>0,3,1,0,2</sub> |  | 0.8<br><sub>2,0,4,2,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.9 | 0.7 | 0.7 | 8.5 |
| Ziaire Williams | 98% | 17.0<br><sub>24,18,28,19,16</sub> | 5.6<br><sub>0,7,5,9,0</sub> |  | 1.9<br><sub>1,2,0,4,2</sub> |  | 0.9<br><sub>1,0,1,0,3</sub> |  | 0.7<br><sub>0,1,1,2,0</sub> |  | 0.9 | 0.2 | 0.6 | 8.3 |
| Collin Sexton | 99% | 16.6<br><sub>25,20,18,23,15</sub> | 9.5<br><sub>10,12,10,12,12</sub> |  | 1.6<br><sub>4,0,1,2,4</sub> |  | 1.8<br><sub>3,1,4,4,0</sub> |  | 0.9<br><sub>1,1,0,2,1</sub> |  | 0.7 | 0.1 | 1.3 | 13.0 |
| Sandro Mamukelashvili | 99% | 15.5<br><sub>23,21,20,13,13</sub> | 6.0<br><sub>3,6,9,2,3</sub> |  | 3.2<br><sub>3,3,9,4,4</sub> |  | 1.0<br><sub>2,0,2,2,0</sub> |  | 0.6<br><sub>0,0,0,0,1</sub> |  | 0.6 | 0.3 | 0.6 | 10.2 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Arthur Kaluma | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Jarred Vanderbilt | 91% | 7.7<br><sub>14,12,10,12,6</sub> | 1.8<br><sub>4,0,4,1,0</sub> |  | 2.1<br><sub>7,5,4,2,1</sub> |  | 0.6<br><sub>0,3,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.1 | 0.3 | 4.5 |
| Kevon Looney | 35% | 6.7<br><sub>17,-,-,-,-</sub> | 1.4<br><sub>4,-,-,-,-</sub> |  | 2.2<br><sub>8,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.2 |
| Carson Cooper | 48% | 6.1<br><sub>18,2,-,-,-</sub> | 1.8<br><sub>3,2,-,-,-</sub> |  | 1.7<br><sub>4,1,-,-,-</sub> |  | 0.4<br><sub>2,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 3.9 |
| Cameron Carr | 64% | 6.0<br><sub>-,2,12,10,-</sub> | 2.7<br><sub>-,5,5,9,-</sub> |  | 0.8<br><sub>-,0,1,0,-</sub> |  | 0.4<br><sub>-,1,0,0,-</sub> |  | 0.2<br><sub>-,1,1,1,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |
| Jaden Hardy | 38% | 5.9<br><sub>-,2,-,-,-</sub> | 3.3<br><sub>-,0,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.1 | 0.0 | 0.3 | 4.3 |
| Adou Thiero | 52% | 5.8<br><sub>6,6,-,-,-</sub> | 1.9<br><sub>0,0,-,-,-</sub> |  | 1.3<br><sub>0,1,-,-,-</sub> |  | 0.4<br><sub>1,1,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.7 |
| Bronny James | 47% | 5.4<br><sub>-,2,-,-,-</sub> | 2.0<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 2.5 |
| Chris Manon | 52% | 5.3<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 2.8 |

</details>

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant | 99% | 35.7<br><sub>32,35,33,33,25</sub> | 21.9<br><sub>21,16,32,20,16</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 5.6<br><sub>2,4,9,10,2</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 4.4<br><sub>3,4,4,2,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>4,0,4,1,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.8 | 3.2 | 32.0 |
| Amen Thompson | 91% | 34.9<br><sub>31,26,28,36,26</sub> | 16.5<br><sub>15,22,20,18,20</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 7.3<br><sub>9,6,4,10,5</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>3,0,5,4,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.3<br><sub>0,0,1,0,0</sub> |  | 1.4 | 0.7 | 2.2 | 28.0 |
| Alperen Sengun | 96% | 34.3<br><sub>14,36,31,32,31</sub> | 20.2<br><sub>7,28,20,23,21</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 9.3<br><sub>7,11,8,11,7</sub> | 8.5<br><sub>o 54% · u 46%</sub> | 6.5<br><sub>1,10,7,11,4</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 0.7<br><sub>1,1,1,3,0</sub> |  | 1.3 | 0.9 | 2.9 | 36.0 |
| Jabari Smith Jr. | 99% | 34.2<br><sub>26,32,28,32,27</sub> | 14.8<br><sub>17,21,13,13,17</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 6.5<br><sub>4,4,6,4,6</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>2,3,2,1,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>3,3,1,2,4</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.8 | 1.3 | 23.1 |
| Fred VanVleet | 91% | 33.0<br><sub>27,33,31,34,23</sub> | 13.5<br><sub>15,25,6,13,13</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>2,1,2,3,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 5.6<br><sub>6,9,4,6,3</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.5<br><sub>3,3,2,3,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.4 | 0.4 | 1.5 | 22.2 |
| Tari Eason | 99% | 23.9<br><sub>25,23,22,15,23</sub> | 9.7<br><sub>11,7,10,7,15</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 5.3<br><sub>4,6,4,2,4</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>3,1,4,0,4</sub> |  | 1.1<br><sub>1,1,2,1,3</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.2 | 0.6 | 1.1 | 16.4 |
| Marcus Smart | 80% | 21.2<br><sub>18,23,25,18,21</sub> | 6.5<br><sub>4,3,4,4,6</sub> | 5.5 · –<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>2,2,3,3,3</sub> |  | 2.5<br><sub>4,2,3,3,6</sub> |  | 0.9<br><sub>1,1,0,0,2</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 1.1 | 0.3 | 1.4 | 11.3 |
| Reed Sheppard | 96% | 18.9<br><sub>25,14,17,15,19</sub> | 8.6<br><sub>20,0,5,7,9</sub> |  | 1.8<br><sub>4,2,3,1,3</sub> |  | 2.4<br><sub>2,0,5,1,6</sub> |  | 1.4<br><sub>6,0,1,1,2</sub> |  | 1.1 | 0.4 | 1.0 | 12.8 |
| Bogdan Bogdanovic | 98% | 11.7<br><sub>11,5,9,10,13</sub> | 4.1<br><sub>1,0,2,5,2</sub> |  | 1.4<br><sub>3,1,1,0,3</sub> |  | 1.1<br><sub>0,0,2,1,2</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.4 | 0.1 | 0.6 | 6.6 |
| Clint Capela | 48% | 11.3<br><sub>-,-,-,-,8</sub> | 3.2<br><sub>-,-,-,-,2</sub> |  | 4.0<br><sub>-,-,-,-,3</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.6 | 0.5 | 8.0 |
| Oscar Tshiebwe | 80% | 8.8<br><sub>11,-,-,-,7</sub> | 3.3<br><sub>4,-,-,-,0</sub> |  | 3.6<br><sub>4,-,-,-,0</sub> |  | 0.5<br><sub>3,-,-,-,0</sub> |  | 0.0<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.5 | 7.5 |
| Isaiah Crawford | 52% | 7.6<br><sub>2,-,-,-,5</sub> | 2.5<br><sub>0,-,-,-,2</sub> |  | 1.6<br><sub>0,-,-,-,2</sub> |  | 0.4<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.5 |
| Jae'Sean Tate | 52% | 6.1<br><sub>1,-,-,-,4</sub> | 1.8<br><sub>0,-,-,-,2</sub> |  | 1.4<br><sub>0,-,-,-,0</sub> |  | 0.4<br><sub>1,-,-,-,0</sub> |  | 0.0<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.2 | 3.6 |
| Bruce Thornton | 58% | 5.9<br><sub>1,-,-,-,6</sub> | 2.8<br><sub>0,-,-,-,6</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.4<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,2</sub> |  | 0.2 | 0.1 | 0.3 | 3.4 |

</details>


### BOS @ DAL
Out: Sergio de Larrea (DAL), Dereck Lively II (DAL), Mitchell Robinson (BOS)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 114.2–106.3 | BOS 72% | 1.40 / 3.51 | DAL +7.5 | 220.5 | DAL +3.5 covers 37%; o216.5 58% |
| Expected (weighted by chance each plays) | 113.5–106.4 | BOS 69% | 1.44 / 3.26 | DAL +7.5 | 219.5 | DAL +3.5 covers 39%; o216.5 57% |
| if Caleb Martin plays | 113.8–106.4 | BOS 70% | 1.42 / 3.39 | DAL +7.5 | 220.5 | DAL +3.5 covers 38%; o216.5 58% |
| if Daniel Gafford plays | 113.5–106.7 | BOS 69% | 1.45 / 3.21 | DAL +6.5 | 220.5 | DAL +3.5 covers 40%; o216.5 58% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Caleb Martin (DAL) | Doubtful | 20% | 20.5 | 5.9 | 3.3 | 2.0 | 0.7 | 0.8 | 0.3 | 0.7 | 11.2 | full tables below |
| Daniel Gafford (DAL) | Questionable | 55% | 23.9 | 9.2 | 6.7 | 1.6 | 0.0 | 0.6 | 1.2 | 1.1 | 17.4 | full tables below |

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 35.0<br><sub>37,-,38,37,38</sub> | 26.1<br><sub>24,-,27,41,20</sub> | 27.5 · –<br><sub>o 47% · u 53%</sub> | 8.5<br><sub>8,-,10,6,9</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 6.4<br><sub>3,-,6,8,5</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>3,-,4,6,1</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2 | 0.5 | 3.1 | 41.0 |
| Paul George | 99% | 30.9<br><sub>23,37,-,33,29</sub> | 18.9<br><sub>10,19,-,28,8</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>4,8,-,4,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>1,5,-,9,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.8<br><sub>1,2,-,6,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.7 | 0.4 | 2.4 | 27.8 |
| Derrick White | 88% | 30.5<br><sub>35,-,32,30,31</sub> | 12.9<br><sub>12,-,14,6,13</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>3,-,3,7,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>8,-,5,5,0</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>0,-,2,2,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.8 | 1.5 | 21.1 |
| Payton Pritchard | 99% | 29.9<br><sub>30,34,28,28,35</sub> | 14.3<br><sub>15,9,5,14,10</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>1,6,1,4,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>2,8,4,2,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>3,0,1,4,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.1 | 1.3 | 22.6 |
| Neemias Queta | 99% | 27.2<br><sub>27,30,30,25,33</sub> | 11.7<br><sub>17,15,6,21,11</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 9.9<br><sub>10,7,10,5,22</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>3,1,4,2,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.7 | 1.4 | 1.6 | 24.0 |
| Sam Hauser | 99% | 22.1<br><sub>17,31,22,22,25</sub> | 7.7<br><sub>9,14,3,4,8</sub> |  | 3.4<br><sub>2,6,1,3,2</sub> |  | 1.2<br><sub>2,2,2,1,0</sub> |  | 1.5<br><sub>3,4,1,1,2</sub> |  | 0.5 | 0.3 | 0.3 | 12.4 |
| Baylor Scheierman | 99% | 15.9<br><sub>13,18,15,19,12</sub> | 4.8<br><sub>0,4,3,8,3</sub> |  | 3.2<br><sub>1,3,4,4,3</sub> |  | 1.2<br><sub>1,1,1,1,0</sub> |  | 0.7<br><sub>0,0,1,2,1</sub> |  | 0.6 | 0.1 | 0.5 | 9.3 |
| Luka Garza | 99% | 14.9<br><sub>5,17,17,18,15</sub> | 6.6<br><sub>0,5,10,7,4</sub> |  | 3.6<br><sub>1,5,5,4,2</sub> |  | 1.3<br><sub>1,1,0,0,0</sub> |  | 0.7<br><sub>0,0,0,1,0</sub> |  | 0.3 | 0.4 | 0.7 | 11.5 |
| Hugo Gonzalez | 98% | 13.6<br><sub>16,17,22,9,16</sub> | 4.0<br><sub>2,5,6,0,9</sub> |  | 3.1<br><sub>6,4,2,5,3</sub> |  | 0.6<br><sub>0,1,0,0,1</sub> |  | 0.4<br><sub>0,1,2,0,1</sub> |  | 0.5 | 0.3 | 0.5 | 7.7 |
| Mike Conley | 47% | 9.5<br><sub>-,18,16,-,-</sub> | 3.4<br><sub>-,19,6,-,-</sub> |  | 1.1<br><sub>-,4,2,-,-</sub> |  | 1.5<br><sub>-,2,4,-,-</sub> |  | 0.4<br><sub>-,4,2,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 6.0 |
| Devin Carter | 66% | 8.6<br><sub>-,4,-,-,-</sub> | 3.4<br><sub>-,0,-,-,-</sub> |  | 1.6<br><sub>-,2,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.5 | 0.1 | 0.7 | 6.2 |
| Jordan Walsh | 76% | 8.4<br><sub>4,8,9,5,-</sub> | 2.4<br><sub>0,1,2,0,-</sub> |  | 1.8<br><sub>0,4,0,2,-</sub> |  | 0.4<br><sub>0,0,0,1,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.2 | 0.2 | 4.6 |
| Ron Harper Jr. | 72% | 7.3<br><sub>-,13,6,8,6</sub> | 3.2<br><sub>-,3,5,2,0</sub> |  | 1.0<br><sub>-,0,1,0,1</sub> |  | 0.5<br><sub>-,1,0,0,0</sub> |  | 0.3<br><sub>-,1,1,0,0</sub> |  | 0.3 | 0.1 | 0.2 | 4.7 |
| Chris Cenac Jr. | 64% | 7.1<br><sub>17,12,5,6,-</sub> | 2.7<br><sub>6,2,0,0,-</sub> |  | 1.8<br><sub>6,3,2,2,-</sub> |  | 0.3<br><sub>0,0,0,1,-</sub> |  | 0.1<br><sub>1,0,0,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.9 |
| Dillon Mitchell | 35% | 6.7<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.4 | 0.8 |
| Amari Williams | 23% | 5.2<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 3.6 |

</details>

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg | 99% | 36.8<br><sub>34,36,31,31,42</sub> | 23.5<br><sub>33,22,28,24,34</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 7.2<br><sub>5,6,3,6,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 6.4<br><sub>9,8,4,12,8</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>3,3,3,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.3 | 0.9 | 2.7 | 37.1 |
| Kyrie Irving | 99% | 34.7<br><sub>29,35,27,34,-</sub> | 19.5<br><sub>17,25,16,11,-</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>6,6,1,5,-</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>5,4,8,6,-</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>1,3,4,1,-</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.4 | 1.8 | 28.5 |
| P.J. Washington | 99% | 31.7<br><sub>25,-,-,25,25</sub> | 13.1<br><sub>21,-,-,14,7</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 7.0<br><sub>5,-,-,6,6</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>2,-,-,0,1</sub> |  | 1.9<br><sub>5,-,-,1,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.6 | 0.8 | 1.4 | 21.6 |
| Naji Marshall | 97% | 29.2<br><sub>27,14,25,22,31</sub> | 12.5<br><sub>12,4,6,14,14</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>5,3,0,1,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 3.4<br><sub>2,1,4,2,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.2<br><sub>2,0,1,1,2</sub> |  | 1.0 | 0.1 | 1.6 | 19.8 |
| Zaccharie Risacher | 98% | 28.5<br><sub>18,29,28,21,31</sub> | 10.8<br><sub>3,11,15,12,10</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 5.9<br><sub>3,7,8,6,6</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>0,1,2,1,1</sub> |  | 1.2<br><sub>1,1,0,1,1</sub> |  | 0.8 | 0.8 | 1.2 | 18.0 |
| Morez Johnson Jr. | 99% | 23.3<br><sub>15,17,20,19,26</sub> | 7.7<br><sub>3,9,7,9,4</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>1,7,6,10,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>1,2,2,1,4</sub> |  | 0.6<br><sub>0,1,1,1,0</sub> |  | 0.5 | 0.2 | 1.2 | 14.6 |
| Walter Clayton Jr. | 98% | 20.1<br><sub>27,25,21,14,18</sub> | 7.5<br><sub>8,16,9,5,9</sub> |  | 2.6<br><sub>2,5,0,2,0</sub> |  | 2.9<br><sub>7,1,3,2,3</sub> |  | 1.1<br><sub>2,2,2,1,1</sub> |  | 0.6 | 0.2 | 1.3 | 13.0 |
| Max Christie | 99% | 17.9<br><sub>8,24,16,4,20</sub> | 6.2<br><sub>5,13,3,2,16</sub> |  | 2.1<br><sub>1,4,2,1,3</sub> |  | 0.9<br><sub>2,0,0,0,2</sub> |  | 0.9<br><sub>1,3,1,0,2</sub> |  | 0.4 | 0.2 | 0.7 | 9.3 |
| Santi Aldama | 98% | 15.7<br><sub>6,9,16,10,12</sub> | 6.3<br><sub>0,0,9,3,6</sub> |  | 3.6<br><sub>0,1,4,1,3</sub> |  | 1.1<br><sub>0,0,1,0,2</sub> |  | 0.8<br><sub>0,0,1,1,0</sub> |  | 0.4 | 0.3 | 0.6 | 11.1 |
| Marcus Sasser | 43% | 12.3<br><sub>4,-,-,-,-</sub> | 4.0<br><sub>0,-,-,-,-</sub> |  | 1.1<br><sub>2,-,-,-,-</sub> |  | 1.3<br><sub>1,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 6.3 |
| Moussa Cisse | 52% | 7.8<br><sub>4,-,-,2,-</sub> | 2.2<br><sub>0,-,-,0,-</sub> |  | 2.6<br><sub>1,-,-,0,-</sub> |  | 0.2<br><sub>0,-,-,0,-</sub> |  | 0.0<br><sub>0,-,-,0,-</sub> |  | 0.2 | 0.5 | 0.3 | 5.0 |
| Jett Howard | 47% | 6.9<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.2 | 3.5 |

</details>

<details><summary>if Caleb Martin plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | 99% | 35.1<br><sub>37,-,38,37,38</sub> | 26.1<br><sub>24,-,27,41,20</sub> | 27.5 · –<br><sub>o 47% · u 53%</sub> | 8.5<br><sub>8,-,10,6,9</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 6.4<br><sub>3,-,6,8,5</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>3,-,4,6,1</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2 | 0.5 | 3.1 | 41.0 |
| Paul George (BOS) | 99% | 30.9<br><sub>23,37,-,33,29</sub> | 18.9<br><sub>10,19,-,28,8</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>4,8,-,4,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>1,5,-,9,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.8<br><sub>1,2,-,6,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.7 | 0.4 | 2.4 | 27.8 |
| Derrick White (BOS) | 88% | 30.4<br><sub>35,-,32,30,31</sub> | 12.8<br><sub>12,-,14,6,13</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>3,-,3,7,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>8,-,5,5,0</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>0,-,2,2,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.8 | 1.4 | 21.0 |
| Payton Pritchard (BOS) | 99% | 30.0<br><sub>30,34,28,28,35</sub> | 14.4<br><sub>15,9,5,14,10</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>1,6,1,4,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>2,8,4,2,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>3,0,1,4,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.1 | 1.3 | 22.6 |
| Neemias Queta (BOS) | 99% | 27.2<br><sub>27,30,30,25,33</sub> | 11.7<br><sub>17,15,6,21,11</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 9.9<br><sub>10,7,10,5,22</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>3,1,4,2,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.7 | 1.4 | 1.6 | 24.0 |
| Sam Hauser (BOS) | 99% | 22.1<br><sub>17,31,22,22,25</sub> | 7.7<br><sub>9,14,3,4,8</sub> |  | 3.4<br><sub>2,6,1,3,2</sub> |  | 1.2<br><sub>2,2,2,1,0</sub> |  | 1.5<br><sub>3,4,1,1,2</sub> |  | 0.5 | 0.3 | 0.3 | 12.3 |
| Baylor Scheierman (BOS) | 99% | 15.9<br><sub>13,18,15,19,12</sub> | 4.8<br><sub>0,4,3,8,3</sub> |  | 3.2<br><sub>1,3,4,4,3</sub> |  | 1.3<br><sub>1,1,1,1,0</sub> |  | 0.7<br><sub>0,0,1,2,1</sub> |  | 0.6 | 0.1 | 0.5 | 9.3 |
| Luka Garza (BOS) | 99% | 14.9<br><sub>5,17,17,18,15</sub> | 6.6<br><sub>0,5,10,7,4</sub> |  | 3.6<br><sub>1,5,5,4,2</sub> |  | 1.3<br><sub>1,1,0,0,0</sub> |  | 0.7<br><sub>0,0,0,1,0</sub> |  | 0.3 | 0.4 | 0.7 | 11.5 |
| Hugo Gonzalez (BOS) | 98% | 13.6<br><sub>16,17,22,9,16</sub> | 4.0<br><sub>2,5,6,0,9</sub> |  | 3.1<br><sub>6,4,2,5,3</sub> |  | 0.6<br><sub>0,1,0,0,1</sub> |  | 0.4<br><sub>0,1,2,0,1</sub> |  | 0.5 | 0.3 | 0.5 | 7.8 |
| Mike Conley (BOS) | 47% | 9.5<br><sub>-,18,16,-,-</sub> | 3.4<br><sub>-,19,6,-,-</sub> |  | 1.2<br><sub>-,4,2,-,-</sub> |  | 1.6<br><sub>-,2,4,-,-</sub> |  | 0.4<br><sub>-,4,2,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 6.1 |
| Devin Carter (BOS) | 66% | 8.6<br><sub>-,4,-,-,-</sub> | 3.4<br><sub>-,0,-,-,-</sub> |  | 1.7<br><sub>-,2,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.5 | 0.1 | 0.7 | 6.2 |
| Jordan Walsh (BOS) | 76% | 8.3<br><sub>4,8,9,5,-</sub> | 2.4<br><sub>0,1,2,0,-</sub> |  | 1.8<br><sub>0,4,0,2,-</sub> |  | 0.4<br><sub>0,0,0,1,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 0.4 | 0.2 | 0.2 | 4.6 |
| Ron Harper Jr. (BOS) | 72% | 7.4<br><sub>-,13,6,8,6</sub> | 3.2<br><sub>-,3,5,2,0</sub> |  | 1.0<br><sub>-,0,1,0,1</sub> |  | 0.5<br><sub>-,1,0,0,0</sub> |  | 0.3<br><sub>-,1,1,0,0</sub> |  | 0.3 | 0.1 | 0.2 | 4.7 |
| Chris Cenac Jr. (BOS) | 64% | 7.0<br><sub>17,12,5,6,-</sub> | 2.7<br><sub>6,2,0,0,-</sub> |  | 1.8<br><sub>6,3,2,2,-</sub> |  | 0.3<br><sub>0,0,0,1,-</sub> |  | 0.1<br><sub>1,0,0,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.8 |
| Dillon Mitchell (BOS) | 35% | 6.7<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 0.8 |
| Amari Williams (BOS) | 23% | 5.2<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 3.5 |
| Cooper Flagg (DAL) | 99% | 35.4<br><sub>34,36,31,31,42</sub> | 22.6<br><sub>33,22,28,24,34</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 7.0<br><sub>5,6,3,6,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 6.1<br><sub>9,8,4,12,8</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>3,3,3,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.3 | 0.9 | 2.6 | 35.6 |
| Kyrie Irving (DAL) | 99% | 33.8<br><sub>29,35,27,34,-</sub> | 19.1<br><sub>17,25,16,11,-</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>6,6,1,5,-</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>5,4,8,6,-</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.6<br><sub>1,3,4,1,-</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.4 | 1.7 | 27.9 |
| P.J. Washington (DAL) | 99% | 29.9<br><sub>25,-,-,25,25</sub> | 12.3<br><sub>21,-,-,14,7</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 6.6<br><sub>5,-,-,6,6</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>2,-,-,0,1</sub> |  | 1.7<br><sub>5,-,-,1,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.7 | 0.8 | 1.4 | 20.3 |
| Naji Marshall (DAL) | 97% | 26.5<br><sub>27,14,25,22,31</sub> | 11.7<br><sub>12,4,6,14,14</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>5,3,0,1,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 3.1<br><sub>2,1,4,2,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>2,0,1,1,2</sub> |  | 1.0 | 0.1 | 1.4 | 18.3 |
| Zaccharie Risacher (DAL) | 98% | 25.7<br><sub>18,29,28,21,31</sub> | 9.8<br><sub>3,11,15,12,10</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>3,7,8,6,6</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>0,1,2,1,1</sub> |  | 1.1<br><sub>1,1,0,1,1</sub> |  | 0.7 | 0.8 | 1.1 | 16.3 |
| Caleb Martin (DAL) | 100% | 20.5<br><sub>20,20,29,30,14</sub> | 5.9<br><sub>8,0,13,13,5</sub> |  | 3.3<br><sub>5,4,6,4,3</sub> |  | 2.0<br><sub>3,3,4,4,4</sub> |  | 0.7<br><sub>2,0,3,3,1</sub> |  | 0.8 | 0.3 | 0.7 | 11.2 |
| Morez Johnson Jr. (DAL) | 99% | 20.4<br><sub>15,17,20,19,26</sub> | 6.9<br><sub>3,9,7,9,4</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>1,7,6,10,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>1,2,2,1,4</sub> |  | 0.5<br><sub>0,1,1,1,0</sub> |  | 0.5 | 0.2 | 1.0 | 13.0 |
| Walter Clayton Jr. (DAL) | 98% | 18.5<br><sub>27,25,21,14,18</sub> | 6.9<br><sub>8,16,9,5,9</sub> |  | 2.4<br><sub>2,5,0,2,0</sub> |  | 2.8<br><sub>7,1,3,2,3</sub> |  | 0.9<br><sub>2,2,2,1,1</sub> |  | 0.5 | 0.1 | 1.2 | 12.1 |
| Max Christie (DAL) | 99% | 16.3<br><sub>8,24,16,4,20</sub> | 5.7<br><sub>5,13,3,2,16</sub> |  | 2.0<br><sub>1,4,2,1,3</sub> |  | 0.9<br><sub>2,0,0,0,2</sub> |  | 0.8<br><sub>1,3,1,0,2</sub> |  | 0.4 | 0.2 | 0.7 | 8.5 |
| Santi Aldama (DAL) | 98% | 14.1<br><sub>6,9,16,10,12</sub> | 5.8<br><sub>0,0,9,3,6</sub> |  | 3.3<br><sub>0,1,4,1,3</sub> |  | 1.1<br><sub>0,0,1,0,2</sub> |  | 0.7<br><sub>0,0,1,1,0</sub> |  | 0.3 | 0.3 | 0.6 | 10.2 |
| Marcus Sasser (DAL) | 43% | 9.7<br><sub>4,-,-,-,-</sub> | 3.1<br><sub>0,-,-,-,-</sub> |  | 0.8<br><sub>2,-,-,-,-</sub> |  | 1.0<br><sub>1,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.9 |
| Moussa Cisse (DAL) | 52% | 6.5<br><sub>4,-,-,2,-</sub> | 2.0<br><sub>0,-,-,0,-</sub> |  | 2.2<br><sub>1,-,-,0,-</sub> |  | 0.1<br><sub>0,-,-,0,-</sub> |  | 0.0<br><sub>0,-,-,0,-</sub> |  | 0.2 | 0.4 | 0.3 | 4.4 |
| Jett Howard (DAL) | 47% | 5.9<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.2 | 3.2 |

</details>

<details><summary>if Daniel Gafford plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | 99% | 35.1<br><sub>37,-,38,37,38</sub> | 26.1<br><sub>24,-,27,41,20</sub> | 27.5 · –<br><sub>o 47% · u 53%</sub> | 8.5<br><sub>8,-,10,6,9</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 6.4<br><sub>3,-,6,8,5</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>3,-,4,6,1</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2 | 0.5 | 3.1 | 41.0 |
| Paul George (BOS) | 99% | 30.9<br><sub>23,37,-,33,29</sub> | 18.9<br><sub>10,19,-,28,8</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>4,8,-,4,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>1,5,-,9,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.8<br><sub>1,2,-,6,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.7 | 0.4 | 2.4 | 27.8 |
| Derrick White (BOS) | 88% | 30.4<br><sub>35,-,32,30,31</sub> | 12.8<br><sub>12,-,14,6,13</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>3,-,3,7,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>8,-,5,5,0</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>0,-,2,2,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.8 | 1.5 | 21.0 |
| Payton Pritchard (BOS) | 99% | 30.0<br><sub>30,34,28,28,35</sub> | 14.3<br><sub>15,9,5,14,10</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>1,6,1,4,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>2,8,4,2,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>3,0,1,4,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.1 | 1.3 | 22.5 |
| Neemias Queta (BOS) | 99% | 27.2<br><sub>27,30,30,25,33</sub> | 11.7<br><sub>17,15,6,21,11</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 9.9<br><sub>10,7,10,5,22</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>3,1,4,2,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.7 | 1.4 | 1.6 | 23.9 |
| Sam Hauser (BOS) | 99% | 22.1<br><sub>17,31,22,22,25</sub> | 7.7<br><sub>9,14,3,4,8</sub> |  | 3.4<br><sub>2,6,1,3,2</sub> |  | 1.2<br><sub>2,2,2,1,0</sub> |  | 1.5<br><sub>3,4,1,1,2</sub> |  | 0.5 | 0.3 | 0.3 | 12.4 |
| Baylor Scheierman (BOS) | 99% | 16.0<br><sub>13,18,15,19,12</sub> | 4.8<br><sub>0,4,3,8,3</sub> |  | 3.2<br><sub>1,3,4,4,3</sub> |  | 1.3<br><sub>1,1,1,1,0</sub> |  | 0.7<br><sub>0,0,1,2,1</sub> |  | 0.6 | 0.1 | 0.5 | 9.3 |
| Luka Garza (BOS) | 99% | 14.8<br><sub>5,17,17,18,15</sub> | 6.6<br><sub>0,5,10,7,4</sub> |  | 3.6<br><sub>1,5,5,4,2</sub> |  | 1.3<br><sub>1,1,0,0,0</sub> |  | 0.7<br><sub>0,0,0,1,0</sub> |  | 0.3 | 0.4 | 0.7 | 11.5 |
| Hugo Gonzalez (BOS) | 98% | 13.6<br><sub>16,17,22,9,16</sub> | 4.0<br><sub>2,5,6,0,9</sub> |  | 3.1<br><sub>6,4,2,5,3</sub> |  | 0.6<br><sub>0,1,0,0,1</sub> |  | 0.4<br><sub>0,1,2,0,1</sub> |  | 0.5 | 0.3 | 0.5 | 7.7 |
| Mike Conley (BOS) | 47% | 9.6<br><sub>-,18,16,-,-</sub> | 3.4<br><sub>-,19,6,-,-</sub> |  | 1.1<br><sub>-,4,2,-,-</sub> |  | 1.5<br><sub>-,2,4,-,-</sub> |  | 0.4<br><sub>-,4,2,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 6.1 |
| Devin Carter (BOS) | 66% | 8.6<br><sub>-,4,-,-,-</sub> | 3.5<br><sub>-,0,-,-,-</sub> |  | 1.7<br><sub>-,2,-,-,-</sub> |  | 1.2<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.5 | 0.1 | 0.7 | 6.3 |
| Jordan Walsh (BOS) | 76% | 8.3<br><sub>4,8,9,5,-</sub> | 2.4<br><sub>0,1,2,0,-</sub> |  | 1.7<br><sub>0,4,0,2,-</sub> |  | 0.4<br><sub>0,0,0,1,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 0.4 | 0.2 | 0.2 | 4.5 |
| Ron Harper Jr. (BOS) | 72% | 7.3<br><sub>-,13,6,8,6</sub> | 3.2<br><sub>-,3,5,2,0</sub> |  | 1.0<br><sub>-,0,1,0,1</sub> |  | 0.5<br><sub>-,1,0,0,0</sub> |  | 0.3<br><sub>-,1,1,0,0</sub> |  | 0.3 | 0.1 | 0.2 | 4.7 |
| Chris Cenac Jr. (BOS) | 64% | 7.0<br><sub>17,12,5,6,-</sub> | 2.7<br><sub>6,2,0,0,-</sub> |  | 1.8<br><sub>6,3,2,2,-</sub> |  | 0.3<br><sub>0,0,0,1,-</sub> |  | 0.1<br><sub>1,0,0,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.8 |
| Dillon Mitchell (BOS) | 35% | 6.7<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.4 | 0.8 |
| Amari Williams (BOS) | 23% | 5.2<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 3.6 |
| Cooper Flagg (DAL) | 99% | 35.7<br><sub>34,36,31,31,42</sub> | 22.4<br><sub>33,22,28,24,34</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 7.0<br><sub>5,6,3,6,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 6.3<br><sub>9,8,4,12,8</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>3,3,3,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.3 | 0.8 | 2.6 | 35.7 |
| Kyrie Irving (DAL) | 99% | 33.9<br><sub>29,35,27,34,-</sub> | 19.0<br><sub>17,25,16,11,-</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>6,6,1,5,-</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>5,4,8,6,-</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.6<br><sub>1,3,4,1,-</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.4 | 1.7 | 27.8 |
| P.J. Washington (DAL) | 99% | 30.0<br><sub>25,-,-,25,25</sub> | 12.2<br><sub>21,-,-,14,7</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 6.5<br><sub>5,-,-,6,6</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>2,-,-,0,1</sub> |  | 1.7<br><sub>5,-,-,1,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.6 | 0.8 | 1.3 | 20.1 |
| Naji Marshall (DAL) | 97% | 26.5<br><sub>27,14,25,22,31</sub> | 11.5<br><sub>12,4,6,14,14</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>5,3,0,1,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 3.1<br><sub>2,1,4,2,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>2,0,1,1,2</sub> |  | 0.9 | 0.1 | 1.4 | 18.1 |
| Zaccharie Risacher (DAL) | 98% | 25.6<br><sub>18,29,28,21,31</sub> | 9.7<br><sub>3,11,15,12,10</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>3,7,8,6,6</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>0,1,2,1,1</sub> |  | 1.1<br><sub>1,1,0,1,1</sub> |  | 0.7 | 0.7 | 1.1 | 16.1 |
| Daniel Gafford (DAL) | 100% | 23.9<br><sub>24,31,28,27,21</sub> | 9.2<br><sub>6,10,10,13,8</sub> | 8.5 · – | 6.7<br><sub>6,10,4,6,8</sub> | 6.5 | 1.6<br><sub>2,3,4,3,1</sub> | 1.5 | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.2 | 1.1 | 17.4 |
| Morez Johnson Jr. (DAL) | 99% | 19.5<br><sub>15,17,20,19,26</sub> | 6.5<br><sub>3,9,7,9,4</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>1,7,6,10,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>1,2,2,1,4</sub> |  | 0.4<br><sub>0,1,1,1,0</sub> |  | 0.5 | 0.1 | 1.0 | 12.3 |
| Walter Clayton Jr. (DAL) | 98% | 18.1<br><sub>27,25,21,14,18</sub> | 6.7<br><sub>8,16,9,5,9</sub> |  | 2.3<br><sub>2,5,0,2,0</sub> |  | 2.7<br><sub>7,1,3,2,3</sub> |  | 0.9<br><sub>2,2,2,1,1</sub> |  | 0.5 | 0.1 | 1.2 | 11.7 |
| Max Christie (DAL) | 99% | 16.2<br><sub>8,24,16,4,20</sub> | 5.6<br><sub>5,13,3,2,16</sub> |  | 2.0<br><sub>1,4,2,1,3</sub> |  | 0.9<br><sub>2,0,0,0,2</sub> |  | 0.8<br><sub>1,3,1,0,2</sub> |  | 0.3 | 0.2 | 0.7 | 8.4 |
| Santi Aldama (DAL) | 98% | 14.0<br><sub>6,9,16,10,12</sub> | 5.7<br><sub>0,0,9,3,6</sub> |  | 3.2<br><sub>0,1,4,1,3</sub> |  | 1.1<br><sub>0,0,1,0,2</sub> |  | 0.7<br><sub>0,0,1,1,0</sub> |  | 0.3 | 0.2 | 0.6 | 10.0 |
| Marcus Sasser (DAL) | 43% | 9.4<br><sub>4,-,-,-,-</sub> | 2.8<br><sub>0,-,-,-,-</sub> |  | 0.8<br><sub>2,-,-,-,-</sub> |  | 1.0<br><sub>1,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.7 |
| Moussa Cisse (DAL) | 52% | 6.5<br><sub>4,-,-,2,-</sub> | 2.0<br><sub>0,-,-,0,-</sub> |  | 2.1<br><sub>1,-,-,0,-</sub> |  | 0.1<br><sub>0,-,-,0,-</sub> |  | 0.0<br><sub>0,-,-,0,-</sub> |  | 0.2 | 0.4 | 0.3 | 4.2 |
| Jett Howard (DAL) | 47% | 5.9<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.2 | 3.1 |

</details>


### SAS @ MIL
Out: Myles Turner (MIL), Tobias Harris (SAS)

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Victor Wembanyama | 99% | 29.5<br><sub>33,32,-,35,35</sub> | 27.3<br><sub>32,50,-,44,25</sub> | 30.5 · –<br><sub>o 47% · u 53%</sub> | 12.3<br><sub>11,19,-,16,16</sub> | 12.5<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>3,1,-,3,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.4<br><sub>2,5,-,3,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.2 | 3.0 | 2.3 | 42.9 |
| Stephon Castle | 99% | 28.9<br><sub>33,29,37,34,36</sub> | 17.2<br><sub>21,19,28,20,26</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>6,3,8,6,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 6.7<br><sub>12,6,11,9,9</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>2,5,4,2,4</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.3 | 2.6 | 28.9 |
| Devin Vassell | 99% | 28.6<br><sub>32,26,34,38,35</sub> | 11.8<br><sub>15,10,16,18,5</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>4,3,6,3,5</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.6<br><sub>4,2,2,1,3</sub> |  | 1.9<br><sub>1,2,4,3,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.2 | 0.4 | 0.8 | 18.2 |
| Dylan Harper | 99% | 27.6<br><sub>-,-,-,-,24</sub> | 15.9<br><sub>-,-,-,-,14</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>-,-,-,-,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 4.2<br><sub>-,-,-,-,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.1<br><sub>-,-,-,-,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.0 | 0.3 | 1.6 | 25.2 |
| De'Aaron Fox | 99% | 26.9<br><sub>32,26,-,-,30</sub> | 12.9<br><sub>10,5,-,-,12</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>2,2,-,-,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 5.4<br><sub>5,10,-,-,2</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.0<br><sub>0,0,-,-,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.2 | 0.3 | 2.0 | 21.9 |
| Julian Champagnie | 99% | 24.9<br><sub>29,25,30,37,31</sub> | 10.2<br><sub>20,9,22,11,7</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>4,3,7,4,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>1,3,3,1,3</sub> |  | 2.0<br><sub>4,3,6,1,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.4 | 0.6 | 16.3 |
| Keldon Johnson | 99% | 21.3<br><sub>27,23,26,33,19</sub> | 9.1<br><sub>10,10,12,3,3</sub> |  | 4.8<br><sub>5,4,4,12,4</sub> |  | 2.0<br><sub>3,4,5,2,0</sub> |  | 0.7<br><sub>0,2,0,0,1</sub> |  | 0.6 | 0.2 | 1.0 | 15.9 |
| Luke Kornet | 99% | 13.9<br><sub>15,10,29,13,13</sub> | 4.2<br><sub>4,0,18,4,4</sub> |  | 4.4<br><sub>0,3,11,5,2</sub> |  | 1.3<br><sub>3,0,3,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.3 | 10.0 |
| Harrison Barnes | 96% | 11.4<br><sub>16,21,26,15,3</sub> | 4.4<br><sub>9,3,9,5,0</sub> |  | 1.4<br><sub>2,5,2,0,0</sub> |  | 0.8<br><sub>1,2,2,1,0</sub> |  | 0.5<br><sub>1,0,1,1,0</sub> |  | 0.3 | 0.1 | 0.3 | 6.6 |
| Carter Bryant | 97% | 11.3<br><sub>13,20,12,14,14</sub> | 4.2<br><sub>3,8,0,2,3</sub> |  | 2.2<br><sub>1,3,3,6,3</sub> |  | 0.8<br><sub>0,0,2,1,0</sub> |  | 0.5<br><sub>1,2,0,0,1</sub> |  | 0.2 | 0.2 | 0.4 | 7.3 |
| Jordan McLaughlin | 67% | 8.3<br><sub>11,18,14,15,-</sub> | 2.6<br><sub>0,0,6,4,-</sub> |  | 1.3<br><sub>1,3,2,2,-</sub> |  | 1.4<br><sub>5,2,0,0,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.1 | 0.3 | 5.3 |
| Tarris Reed Jr. | 52% | 6.8<br><sub>-,6,15,-,-</sub> | 2.7<br><sub>-,0,7,-,-</sub> |  | 3.1<br><sub>-,4,7,-,-</sub> |  | 0.4<br><sub>-,0,1,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 6.3 |
| Maliq Brown | 88% | 6.4<br><sub>-,-,1,-,-</sub> | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 1.1<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 1.8 |
| Ja'Kobi Gillespie | 67% | 6.3<br><sub>-,-,15,7,-</sub> | 2.5<br><sub>-,-,3,0,-</sub> |  | 0.9<br><sub>-,-,2,1,-</sub> |  | 0.8<br><sub>-,-,4,0,-</sub> |  | 0.2<br><sub>-,-,1,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.1 |
| David Jones Garcia | 52% | 5.8<br><sub>-,4,2,-,-</sub> | 2.6<br><sub>-,0,2,-,-</sub> |  | 1.1<br><sub>-,1,0,-,-</sub> |  | 1.0<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.7 |

</details>

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro | 99% | 31.0<br><sub>40,37,37,35,-</sub> | 19.5<br><sub>50,32,28,20,-</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>11,6,2,3,-</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 4.2<br><sub>7,8,5,4,-</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>7,4,3,2,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.3 | 2.2 | 28.2 |
| Kyle Kuzma | 99% | 25.8<br><sub>33,32,31,30,-</sub> | 11.1<br><sub>12,18,13,11,-</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>5,5,3,3,-</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>1,3,2,3,-</sub> |  | 1.3<br><sub>2,2,3,3,-</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.6 | 0.3 | 1.4 | 17.6 |
| Jaime Jaquez Jr. | 99% | 25.7<br><sub>25,25,35,35,-</sub> | 12.8<br><sub>9,3,21,16,-</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>0,4,5,11,-</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>1,2,4,3,-</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>1,1,1,1,-</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.7 | 0.2 | 1.5 | 20.3 |
| Brayden Burries | 99% | 25.1<br><sub>26,29,22,28,37</sub> | 12.4<br><sub>26,14,3,23,20</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 5.7<br><sub>8,10,3,6,7</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>4,4,3,1,5</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.2<br><sub>2,1,0,2,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.3 | 1.4 | 20.8 |
| Ryan Rollins | 99% | 24.9<br><sub>28,22,19,30,38</sub> | 12.0<br><sub>8,6,2,12,28</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>6,1,3,4,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>1,3,3,6,6</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>0,0,0,2,7</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.3 | 2.0 | 19.8 |
| Kel'el Ware | 98% | 20.6<br><sub>22,23,22,20,31</sub> | 9.9<br><sub>6,9,13,7,30</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 6.7<br><sub>8,3,14,7,13</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 1.2<br><sub>3,0,2,2,1</sub> |  | 0.8<br><sub>0,1,1,1,2</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.6 | 1.0 | 1.1 | 17.8 |
| Pete Nance | 97% | 17.4<br><sub>-,-,-,9,28</sub> | 5.1<br><sub>-,-,-,0,9</sub> |  | 2.6<br><sub>-,-,-,0,4</sub> |  | 1.3<br><sub>-,-,-,0,3</sub> |  | 0.6<br><sub>-,-,-,0,1</sub> |  | 0.3 | 0.3 | 0.5 | 9.1 |
| Nate Ament | 98% | 15.6<br><sub>14,25,21,13,20</sub> | 5.6<br><sub>2,7,8,0,2</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>1,4,3,4,7</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 0.7<br><sub>0,1,0,1,1</sub> |  | 0.6<br><sub>0,0,2,0,0</sub> |  | 0.4 | 0.2 | 0.7 | 9.1 |
| Cormac Ryan | 48% | 14.6<br><sub>-,-,-,-,-</sub> | 7.2<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.9 | 10.0 |
| Ousmane Dieng | 58% | 13.2<br><sub>-,-,-,-,28</sub> | 4.9<br><sub>-,-,-,-,13</sub> |  | 2.1<br><sub>-,-,-,-,9</sub> |  | 1.6<br><sub>-,-,-,-,9</sub> |  | 0.5<br><sub>-,-,-,-,3</sub> |  | 0.3 | 0.2 | 0.7 | 8.6 |
| AJ Green | 83% | 12.5<br><sub>12,-,5,5,24</sub> | 4.2<br><sub>9,-,0,0,5</sub> |  | 1.2<br><sub>0,-,0,1,2</sub> |  | 0.9<br><sub>0,-,0,0,3</sub> |  | 0.7<br><sub>3,-,0,0,1</sub> |  | 0.2 | 0.1 | 0.4 | 6.3 |
| Gary Trent Jr. | 58% | 11.3<br><sub>-,5,-,-,20</sub> | 4.6<br><sub>-,0,-,-,4</sub> |  | 0.9<br><sub>-,0,-,-,2</sub> |  | 0.6<br><sub>-,0,-,-,1</sub> |  | 0.6<br><sub>-,0,-,-,0</sub> |  | 0.4 | 0.0 | 0.3 | 6.0 |
| Kasparas Jakucionis | 91% | 9.4<br><sub>10,7,12,-,-</sub> | 4.4<br><sub>2,0,4,-,-</sub> |  | 1.3<br><sub>3,0,4,-,-</sub> |  | 1.7<br><sub>3,3,3,-,-</sub> |  | 0.4<br><sub>0,0,0,-,-</sub> |  | 0.4 | 0.1 | 0.7 | 7.4 |
| Kam Jones | 43% | 8.9<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.3 |
| Jericho Sims | 38% | 8.2<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.4 | 4.9 |
| Caris LeVert | 58% | 7.5<br><sub>5,8,12,6,-</sub> | 2.9<br><sub>0,0,2,2,-</sub> |  | 1.0<br><sub>1,0,1,1,-</sub> |  | 0.9<br><sub>0,0,2,0,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.2 | 0.4 | 4.8 |
| Bogoljub Markovic | 38% | 5.6<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.3 | 4.3 |

</details>


### NOP @ SAC
Out: Zach LaVine (SAC), Maxime Raynaud (SAC), Ben Simmons (SAC), Bennedict Mathurin (NOP), Dejounte Murray (NOP), Zion Williamson (NOP)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 116.1–114.5 | NOP 54% | 1.84 / 2.19 | SAC +1.5 | 230.5 | SAC +2.5 covers 52%; o227.5 56% |
| Expected (weighted by chance each plays) | 115.9–114.5 | NOP 54% | 1.86 / 2.16 | SAC +1.5 | 230.5 | SAC +2.5 covers 52%; o227.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julian Reese (NOP) | Day-To-Day | 70% | 6.2 | 2.0 | 1.3 | 0.4 | 0.0 | 0.2 | 0.3 | 0.3 | 3.7 | small |

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trey Murphy III | 98% | 33.7<br><sub>-,29,-,35,34</sub> | 19.4<br><sub>-,17,-,9,25</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 4.9<br><sub>-,4,-,9,2</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 3.6<br><sub>-,1,-,2,0</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.8<br><sub>-,3,-,1,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.4 | 0.4 | 1.5 | 27.9 |
| Saddiq Bey | 99% | 32.8<br><sub>42,37,32,40,25</sub> | 18.3<br><sub>10,21,2,21,8</sub> |  | 4.9<br><sub>8,6,5,4,6</sub> |  | 3.0<br><sub>6,3,2,3,3</sub> |  | 2.3<br><sub>2,4,0,2,0</sub> |  | 1.0 | 0.2 | 1.0 | 26.1 |
| Jeremiah Fears | 99% | 32.6<br><sub>31,38,34,40,28</sub> | 19.8<br><sub>16,22,29,7,11</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>5,7,5,7,1</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 6.2<br><sub>4,5,4,11,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>2,3,2,0,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.4 | 0.5 | 3.0 | 30.9 |
| Herbert Jones | 99% | 27.5<br><sub>32,33,25,21,34</sub> | 9.1<br><sub>9,14,2,7,7</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>1,2,4,3,6</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.8<br><sub>3,3,2,4,3</sub> |  | 1.2<br><sub>3,4,0,1,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.5 | 0.4 | 1.3 | 15.1 |
| Yves Missi | 98% | 24.9<br><sub>17,23,35,22,31</sub> | 7.5<br><sub>4,4,9,4,2</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 8.1<br><sub>5,7,13,8,12</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>2,0,1,0,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.7 | 1.0 | 17.2 |
| Jordan Poole | 91% | 24.1<br><sub>30,13,31,27,23</sub> | 14.3<br><sub>22,6,25,28,16</sub> |  | 2.1<br><sub>1,0,3,0,5</sub> |  | 3.5<br><sub>5,1,2,3,2</sub> |  | 2.3<br><sub>3,2,3,6,3</sub> |  | 0.8 | 0.3 | 1.5 | 19.9 |
| Derik Queen | 99% | 22.5<br><sub>19,18,35,21,16</sub> | 12.1<br><sub>9,11,15,11,11</sub> |  | 6.9<br><sub>5,7,15,9,8</sub> |  | 2.7<br><sub>0,3,0,2,2</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.8 | 2.0 | 21.7 |
| Trendon Watford | 86% | 17.7<br><sub>-,-,-,-,18</sub> | 6.8<br><sub>-,-,-,-,0</sub> |  | 3.5<br><sub>-,-,-,-,6</sub> |  | 1.9<br><sub>-,-,-,-,3</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.4 | 1.1 | 12.2 |
| Karlo Matkovic | 76% | 14.1<br><sub>10,8,15,13,-</sub> | 5.1<br><sub>0,0,3,5,-</sub> |  | 3.3<br><sub>2,2,3,4,-</sub> |  | 0.8<br><sub>0,0,0,1,-</sub> |  | 0.6<br><sub>0,0,1,1,-</sub> |  | 0.5 | 0.5 | 0.6 | 9.2 |
| Jaron Pierre Jr. | 72% | 13.0<br><sub>17,4,25,-,-</sub> | 5.7<br><sub>7,3,6,-,-</sub> |  | 1.9<br><sub>1,2,5,-,-</sub> |  | 0.9<br><sub>1,0,0,-,-</sub> |  | 0.7<br><sub>1,1,2,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 8.5 |
| Bryce McGowens | 63% | 11.3<br><sub>-,-,-,6,-</sub> | 4.4<br><sub>-,-,-,2,-</sub> |  | 1.3<br><sub>-,-,-,1,-</sub> |  | 0.8<br><sub>-,-,-,1,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.1 | 0.4 | 6.4 |
| DeAndre Jordan | 35% | 11.0<br><sub>10,-,-,-,-</sub> | 3.5<br><sub>8,-,-,-,-</sub> |  | 4.2<br><sub>2,-,-,-,-</sub> |  | 0.6<br><sub>1,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.5 | 0.6 | 8.3 |
| AJ Johnson | 48% | 7.1<br><sub>-,-,8,-,-</sub> | 2.7<br><sub>-,-,0,-,-</sub> |  | 0.9<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.1 |
| Malik Dia | 48% | 6.1<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.0 |

</details>

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 37.5<br><sub>35,36,40,33,37</sub> | 26.3<br><sub>36,18,21,12,22</sub> | 24.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>4,1,6,1,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 8.2<br><sub>6,12,8,4,9</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>6,2,2,0,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.3 | 4.1 | 38.0 |
| De'Andre Hunter | 91% | 36.0<br><sub>35,37,41,38,39</sub> | 17.0<br><sub>7,30,20,15,15</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>1,6,6,7,7</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.6<br><sub>4,2,2,8,3</sub> |  | 2.3<br><sub>1,5,2,1,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.9 | 0.3 | 1.6 | 25.1 |
| Keegan Murray | 98% | 36.0<br><sub>31,40,40,39,42</sub> | 14.8<br><sub>12,13,15,14,18</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 6.2<br><sub>7,7,12,2,4</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>3,4,0,1,2</sub> |  | 1.8<br><sub>0,2,0,2,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.1 | 1.2 | 1.2 | 23.0 |
| Domantas Sabonis | 99% | 33.8<br><sub>24,38,32,30,37</sub> | 17.4<br><sub>8,19,15,20,27</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 13.8<br><sub>13,16,17,12,10</sub> | 12.5<br><sub>o 51% · u 49%</sub> | 6.1<br><sub>8,1,4,8,6</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 0.3<br><sub>0,1,0,0,1</sub> |  | 0.9 | 0.3 | 2.8 | 37.3 |
| Precious Achiuwa | 98% | 20.2<br><sub>8,-,22,10,17</sub> | 9.3<br><sub>0,-,5,9,11</sub> |  | 5.8<br><sub>0,-,7,3,4</sub> |  | 1.2<br><sub>0,-,1,0,2</sub> |  | 0.3<br><sub>0,-,0,0,1</sub> |  | 0.8 | 0.8 | 0.9 | 16.3 |
| Emanuel Sharp | 99% | 19.0<br><sub>14,10,16,13,25</sub> | 6.8<br><sub>6,3,3,0,9</sub> |  | 1.6<br><sub>2,0,0,1,2</sub> |  | 1.2<br><sub>1,1,0,2,3</sub> |  | 1.1<br><sub>1,1,1,0,3</sub> |  | 0.8 | 0.3 | 0.7 | 9.6 |
| Malik Monk | 99% | 17.8<br><sub>20,12,10,16,13</sub> | 10.1<br><sub>8,2,3,15,5</sub> |  | 1.5<br><sub>1,0,0,3,0</sub> |  | 3.6<br><sub>2,3,1,4,4</sub> |  | 1.3<br><sub>2,0,0,4,0</sub> |  | 0.5 | 0.4 | 1.4 | 15.2 |
| Leaky Black | 91% | 16.6<br><sub>17,19,4,13,20</sub> | 4.2<br><sub>3,0,2,3,3</sub> |  | 2.9<br><sub>0,3,0,3,4</sub> |  | 1.2<br><sub>2,1,0,3,2</sub> |  | 0.5<br><sub>1,0,0,1,1</sub> |  | 0.8 | 0.5 | 0.4 | 8.3 |
| Dylan Cardwell | 98% | 13.3<br><sub>12,10,6,11,9</sub> | 4.3<br><sub>6,0,0,0,0</sub> |  | 5.2<br><sub>4,4,1,7,3</sub> |  | 1.0<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.2 | 0.7 | 10.5 |
| Daeqwon Plowden | 58% | 9.8<br><sub>4,-,-,1,-</sub> | 4.3<br><sub>3,-,-,1,-</sub> |  | 1.1<br><sub>0,-,-,0,-</sub> |  | 0.5<br><sub>0,-,-,0,-</sub> |  | 0.5<br><sub>1,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 5.8 |
| Jonathan Mogbo | 52% | 9.7<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.4 | 5.3 |
| Gabe Vincent | 64% | 8.7<br><sub>-,-,-,3,-</sub> | 3.0<br><sub>-,-,-,0,-</sub> |  | 0.9<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.6 |
| Sean Pedulla | 16% | 8.5<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Alex Karaban | 63% | 8.2<br><sub>4,-,-,1,2</sub> | 1.4<br><sub>0,-,-,0,0</sub> |  | 1.3<br><sub>1,-,-,0,1</sub> |  | 0.4<br><sub>0,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.1 |
| Mason Plumlee | 36% | 6.7<br><sub>4,-,-,-,-</sub> | 2.1<br><sub>0,-,-,-,-</sub> |  | 2.3<br><sub>2,-,-,-,-</sub> |  | 0.6<br><sub>1,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.4 | 5.0 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-11-30/`._
