# NBA model · Mon 30 Nov 2026 (US date)

Updated **Tue 01 Dec, 07:16 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-11-30/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| DEN @ DET | player minutes | Ronald Holland II projected 29 min; most in his last 10 games is 22 | minutes 29 vs 16 this season; teammates out: Cunningham, Duren (~54 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| SAS to win | SAS @ MIL | draftkings | 1.28 | 1.20 | 1.36 | 73.5% | 83.6% | 83.6% | +7.4% | -5.6% | 2.0% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander PR over 54.5 (55+) | OKC @ BKN | draftkings | 22.00 | 15.55 | 7.02 | 14.2% | 4.2% | 6.4% | +41.4% | +213.5% | 0.5% |
| Shai Gilgeous-Alexander PR over 49.5 (50+) | OKC @ BKN | draftkings | 12.20 | 9.28 | 4.55 | 22.0% | 7.7% | 10.8% | +31.6% | +168.3% | 0.7% |
| Amen Thompson AST over 7.5 (8+) | LAL @ HOU | draftkings | 23.00 | 19.65 | 11.42 | 8.8% | 4.1% | 5.1% | +17.0% | +101.4% | 0.2% |
| Kevin Durant AST over 7.5 (8+) | LAL @ HOU | draftkings | 20.60 | 17.64 | 10.29 | 9.7% | 4.5% | 5.7% | +16.7% | +100.2% | 0.2% |
| Amen Thompson AST over 5.5 (6+) | LAL @ HOU | draftkings | 6.91 | 6.05 | 3.65 | 27.4% | 13.5% | 16.5% | +14.3% | +89.1% | 0.6% |
| Kevin Durant AST over 5.5 (6+) | LAL @ HOU | draftkings | 6.18 | 5.50 | 3.43 | 29.2% | 15.1% | 18.2% | +12.4% | +80.4% | 0.6% |
| Anthony Davis AST over 3.5 (4+) | WAS @ CHA | draftkings | 6.59 | 5.93 | 3.78 | 26.4% | 14.2% | 16.9% | +11.0% | +74.1% | 0.5% |
| Ausar Thompson AST over 9.5 (10+) | DEN @ DET | draftkings | 9.90 | 8.98 | 5.82 | 17.2% | 9.4% | 11.1% | +10.2% | +70.1% | 0.3% |
| Paul Reed AST over 5.5 (6+) | DEN @ DET | draftkings | 15.80 | 14.41 | 9.44 | 10.6% | 5.9% | 6.9% | +9.6% | +67.4% | 0.2% |
| Kevin Durant PRA over 44.5 (45+) | LAL @ HOU | draftkings | 15.60 | 14.33 | 9.52 | 10.5% | 6.0% | 7.0% | +8.8% | +63.9% | 0.1% |
| Domantas Sabonis AST over 9.5 (10+) | NOP @ SAC | draftkings | 19.00 | 17.54 | 11.74 | 8.5% | 4.9% | 5.7% | +8.4% | +61.9% | 0.1% |
| Jayson Tatum PA over 54.5 (55+) | BOS @ DAL | draftkings | 23.00 | 21.32 | 14.38 | 7.0% | 4.1% | 4.7% | +8.0% | +60.0% | 0.1% |
| Kevin Durant PA over 39.5 (40+) | LAL @ HOU | draftkings | 18.00 | 16.69 | 11.28 | 8.9% | 5.2% | 6.0% | +7.9% | +59.6% | 0.1% |
| Jayson Tatum PA over 49.5 (50+) | BOS @ DAL | draftkings | 13.00 | 12.06 | 8.18 | 12.2% | 7.2% | 8.3% | +7.8% | +59.0% | 0.2% |
| Anthony Davis AST over 5.5 (6+) | WAS @ CHA | draftkings | 27.00 | 25.13 | 17.08 | 5.9% | 3.5% | 4.0% | +7.5% | +58.1% | 0.1% |
| Nikola Jokic AST over 13.5 (14+) | DEN @ DET | draftkings | 9.70 | 9.15 | 6.42 | 15.6% | 9.6% | 10.9% | +6.0% | +51.0% | 0.2% |
| Trae Young AST over 13.5 (14+) | WAS @ CHA | draftkings | 14.00 | 13.23 | 9.33 | 10.7% | 6.7% | 7.6% | +5.8% | +50.1% | 0.1% |
| Paul Reed PTS over 24.5 (25+) | DEN @ DET | draftkings | 20.00 | 18.90 | 13.36 | 7.5% | 4.7% | 5.3% | +5.7% | +49.7% | 0.1% |
| Ausar Thompson AST over 11.5 (12+) | DEN @ DET | draftkings | 23.00 | 21.79 | 15.45 | 6.5% | 4.1% | 4.6% | +5.5% | +48.8% | 0.1% |
| Kevin Durant PRA over 39.5 (40+) | LAL @ HOU | draftkings | 7.20 | 6.85 | 4.90 | 20.4% | 13.0% | 14.6% | +5.1% | +47.0% | 0.2% |
| Trey Murphy III AST over 5.5 (6+) | NOP @ SAC | draftkings | 12.20 | 11.61 | 8.32 | 12.0% | 7.7% | 8.6% | +5.0% | +46.6% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Luke Kornet PRA under 20.5 | SAS @ MIL | draftkings | 1.79 | Keldon Johnson | 86.9% | 91.0% | +7.8% |
| Luke Kornet REB under 7.5 | SAS @ MIL | draftkings | 2.06 | Keldon Johnson | 73.2% | 78.6% | +7.1% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| WAS @ CHA | Tue 01 Dec 11:00 | 107.2–113.2 | WAS 33% | 2.99 / 1.50 | CHA -6.5 | 220.5 | CHA -3.5 covers 58%; o213.5 64% |
| DEN @ DET | Tue 01 Dec 11:00 | 107.6–108.9 | DEN 46% | 2.16 / 1.86 | DET -1.5 | 216.5 | DET -2.5 covers 48%; o219.5 43% |
| OKC @ BKN | Tue 01 Dec 11:30 | 117.2–108.6 | OKC 73% | 1.37 / 3.69 | BKN +8.5 | 225.5 | BKN +8.5 covers 50%; o225.5 50% |
| LAL @ HOU | Tue 01 Dec 11:30 | 108.0–114.6 | LAL 32% | 3.12 / 1.47 | HOU -6.5 | 222.5 | HOU -6.5 covers 51%; o222.5 50% |
| BOS @ DAL | Tue 01 Dec 12:00 | 110.2–108.0 | BOS 56% | 1.77 / 2.29 | DAL +2.5 | 218.5 | DAL +1.5 covers 47%; o218.5 49% |
| SAS @ MIL | Tue 01 Dec 12:00 | 115.7–107.5 | SAS 72% | 1.38 / 3.62 | MIL +8.5 | 223.5 | MIL +8.5 covers 51%; o227.5 41% |
| NOP @ SAC | Tue 01 Dec 14:00 | 114.2–114.4 | NOP 49% | 2.03 / 1.97 | SAC +0.5 | 228.5 | SAC +2.5 covers 57%; o228.5 50% |

### WAS @ CHA
Out: PJ Hall (CHA), Kon Knueppel (CHA), Dennis Schroder (CHA), Justin Champagnie (WAS), Tristan Vukcevic (WAS), Jamir Watkins (WAS)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Alex Sarr AST over 1.5 (2+) | WAS @ CHA | draftkings | 2.30 | 2.29 | 1.84 | 54.4% | 40.8% | 43.8% | +0.7% | +25.0% | 0.1% |

<details><summary>WAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Dybantsa | 98% | 36.0<br><sub>38,37,33,41,36</sub> | 16.3<br><sub>23,20,16,20,16</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 7.0<br><sub>12,10,8,11,6</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>2,6,6,7,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>0,2,0,2,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.4 | 2.0 | 26.5 |
| Anthony Davis | 99% | 35.2<br><sub>34,34,33,37,-</sub> | 23.0<br><sub>25,36,22,33,-</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 10.3<br><sub>14,11,7,13,-</sub> | 9.5<br><sub>o 53% · u 47%</sub> | 2.6<br><sub>2,3,1,1,-</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8<br><sub>2,0,2,1,-</sub> | 0.5<br><sub>o 53% · u 47%</sub> | 1.2 | 1.4 | 2.1 | 35.9 |
| Kyshawn George | 99% | 34.4<br><sub>40,35,36,38,30</sub> | 16.3<br><sub>20,11,24,24,13</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>2,7,3,9,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.1<br><sub>4,5,4,3,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>4,1,6,4,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.9 | 2.0 | 24.8 |
| Trae Young | 99% | 33.6<br><sub>32,35,28,35,31</sub> | 16.9<br><sub>11,16,11,17,19</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>1,2,4,0,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 9.0<br><sub>8,5,11,12,7</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>1,4,3,1,4</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.2 | 0.2 | 2.7 | 28.4 |
| Alex Sarr | 99% | 26.3<br><sub>22,20,26,24,29</sub> | 10.3<br><sub>13,3,10,7,9</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 5.6<br><sub>2,3,9,2,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>3,0,2,0,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.1<br><sub>3,1,2,1,1</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 0.7 | 1.3 | 1.2 | 17.9 |
| Bilal Coulibaly | 99% | 23.9<br><sub>26,24,25,22,27</sub> | 8.0<br><sub>3,2,12,10,15</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>8,5,3,3,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>2,0,1,1,1</sub> |  | 0.9<br><sub>0,0,4,2,4</sub> | 0.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.7 | 1.0 | 13.2 |
| Tre Johnson | 98% | 14.8<br><sub>8,4,15,8,15</sub> | 5.7<br><sub>0,2,11,0,7</sub> |  | 1.5<br><sub>2,1,2,1,2</sub> |  | 0.8<br><sub>0,0,0,0,3</sub> |  | 0.7<br><sub>0,0,3,0,1</sub> |  | 0.4 | 0.1 | 0.6 | 8.1 |
| Khris Middleton | 80% | 14.7<br><sub>20,28,20,18,9</sub> | 4.6<br><sub>8,5,6,0,0</sub> |  | 1.9<br><sub>4,2,2,5,0</sub> |  | 1.2<br><sub>1,3,2,0,1</sub> |  | 0.5<br><sub>1,0,2,0,0</sub> |  | 0.4 | 0.1 | 0.8 | 7.7 |
| Bub Carrington | 91% | 12.4<br><sub>-,6,3,7,14</sub> | 3.7<br><sub>-,3,0,0,0</sub> |  | 1.3<br><sub>-,0,0,2,2</sub> |  | 1.6<br><sub>-,0,0,0,2</sub> |  | 0.5<br><sub>-,1,0,0,0</sub> |  | 0.3 | 0.1 | 0.6 | 6.6 |
| Deandre Ayton | 99% | 12.1<br><sub>9,11,5,5,21</sub> | 3.5<br><sub>0,0,0,0,4</sub> |  | 3.3<br><sub>3,4,2,2,7</sub> |  | 0.5<br><sub>0,1,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.4 | 0.5 | 7.3 |
| Will Riley | 91% | 11.2<br><sub>10,6,9,5,17</sub> | 4.7<br><sub>0,0,4,5,6</sub> |  | 1.4<br><sub>3,1,3,0,2</sub> |  | 0.8<br><sub>0,1,1,0,0</sub> |  | 0.4<br><sub>0,0,0,1,0</sub> |  | 0.4 | 0.1 | 0.6 | 6.8 |
| Anthony Gill | 52% | 7.1<br><sub>-,-,3,-,4</sub> | 2.4<br><sub>-,-,0,-,0</sub> |  | 1.1<br><sub>-,-,2,-,0</sub> |  | 0.4<br><sub>-,-,1,-,0</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |
| Tre Mann | 67% | 6.7<br><sub>-,-,3,1,9</sub> | 2.6<br><sub>-,-,0,0,2</sub> |  | 0.8<br><sub>-,-,0,0,2</sub> |  | 0.8<br><sub>-,-,0,1,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.1 | 0.3 | 4.2 |

</details>

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid | 99% | 30.5<br><sub>42,39,38,35,38</sub> | 18.4<br><sub>23,12,24,18,27</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 8.0<br><sub>11,10,6,8,4</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>4,3,3,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>4,2,3,2,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.8 | 2.1 | 29.1 |
| Brandon Miller | 99% | 28.9<br><sub>32,33,35,34,33</sub> | 20.2<br><sub>28,19,20,35,4</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>2,8,3,3,1</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 3.1<br><sub>4,3,5,1,3</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 3.1<br><sub>5,5,4,4,0</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.6 | 2.2 | 27.4 |
| Moussa Diabate | 76% | 28.2<br><sub>38,30,35,38,-</sub> | 10.2<br><sub>5,21,10,14,-</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 10.6<br><sub>16,15,10,14,-</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>2,2,3,2,-</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 0.0<br><sub>0,0,0,0,-</sub> |  | 1.1 | 0.9 | 1.4 | 23.3 |
| Grayson Allen | 98% | 25.9<br><sub>-,-,-,-,26</sub> | 13.7<br><sub>-,-,-,-,16</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>-,-,-,-,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.5<br><sub>-,-,-,-,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.2 | 1.6 | 20.5 |
| Sion James | 99% | 24.6<br><sub>30,32,28,26,23</sub> | 6.2<br><sub>3,9,5,5,2</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>6,1,4,5,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>4,2,4,2,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.7<br><sub>0,1,1,1,0</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 0.8 | 0.2 | 0.9 | 13.3 |
| Coby White | 98% | 24.3<br><sub>26,26,28,25,31</sub> | 17.9<br><sub>19,11,21,11,37</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>3,4,3,5,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 4.6<br><sub>4,9,2,6,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>2,0,5,0,5</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.8 | 0.2 | 2.1 | 25.7 |
| Grant Williams | 88% | 20.2<br><sub>30,-,-,15,22</sub> | 8.0<br><sub>12,-,-,0,7</sub> |  | 3.7<br><sub>4,-,-,1,4</sub> |  | 1.5<br><sub>0,-,-,0,1</sub> |  | 1.2<br><sub>2,-,-,0,2</sub> |  | 0.7 | 0.5 | 0.8 | 13.1 |
| Christian Anderson | 96% | 18.9<br><sub>14,21,25,28,17</sub> | 8.8<br><sub>5,4,25,15,5</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>1,1,2,1,2</sub> |  | 3.6<br><sub>4,2,3,4,8</sub> |  | 1.4<br><sub>1,0,6,3,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.7 | 0.3 | 1.3 | 14.4 |
| Ryan Kalkbrenner | 99% | 18.1<br><sub>14,17,9,-,26</sub> | 5.8<br><sub>6,6,0,-,8</sub> |  | 5.4<br><sub>3,6,2,-,6</sub> |  | 1.0<br><sub>1,0,0,-,1</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.5 | 1.1 | 0.8 | 12.2 |
| Royce O'Neale | 99% | 16.0<br><sub>34,21,13,23,7</sub> | 4.5<br><sub>13,9,0,0,0</sub> |  | 2.9<br><sub>4,1,1,6,2</sub> |  | 1.0<br><sub>1,0,1,2,0</sub> |  | 0.7<br><sub>4,3,0,0,0</sub> |  | 0.6 | 0.2 | 0.5 | 8.5 |
| Hannes Steinbach | 67% | 11.4<br><sub>-,-,4,8,17</sub> | 4.0<br><sub>-,-,3,3,10</sub> |  | 4.0<br><sub>-,-,1,3,10</sub> |  | 0.6<br><sub>-,-,0,1,2</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.3 | 0.4 | 0.6 | 8.6 |
| Tidjane Salaun | 76% | 9.2<br><sub>5,13,17,8,-</sub> | 3.6<br><sub>0,4,0,4,-</sub> |  | 2.3<br><sub>1,2,5,1,-</sub> |  | 0.4<br><sub>0,1,1,0,-</sub> |  | 0.3<br><sub>0,0,0,1,-</sub> |  | 0.3 | 0.1 | 0.4 | 6.3 |
| Liam McNeeley | 52% | 7.7<br><sub>-,7,9,-,-</sub> | 3.2<br><sub>-,2,3,-,-</sub> |  | 1.5<br><sub>-,1,2,-,-</sub> |  | 0.6<br><sub>-,0,0,-,-</sub> |  | 0.3<br><sub>-,0,1,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.3 |

</details>


### DEN @ DET
Out: Cade Cunningham (DET), Jalen Duren (DET), Taurean Prince (DET), Spencer Jones (DEN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 107.6–108.9 | DEN 46% | 2.16 / 1.86 | DET -1.5 | 216.5 | DET -2.5 covers 48%; o219.5 43% |
| Expected (weighted by chance each plays) | 109.0–109.9 | DEN 47% | 2.14 / 1.88 | DET -1.5 | 218.5 | DET -2.5 covers 47%; o219.5 48% |
| if Jamal Murray plays | 109.2–108.7 | DEN 51% | 1.94 / 2.06 | DET +0.5 | 217.5 | DET -2.5 covers 43%; o219.5 46% |
| if Christian Braun plays | 108.8–108.2 | DEN 52% | 1.93 / 2.07 | DET +1.5 | 216.5 | DET -2.5 covers 42%; o219.5 44% |
| if Duncan Robinson plays | 105.9–110.3 | DEN 37% | 2.67 / 1.60 | DET -4.5 | 216.5 | DET -2.5 covers 57%; o219.5 43% |
| if Aaron Gordon plays | 108.9–108.1 | DEN 52% | 1.91 / 2.09 | DET +1.5 | 216.5 | DET -2.5 covers 42%; o219.5 44% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray (DEN) | Questionable | 55% | 38.2 | 25.9 | 4.3 | 5.7 | 2.7 | 1.1 | 0.6 | 3.0 | 35.9 | full tables below |
| Christian Braun (DEN) | Questionable | 55% | 34.5 | 14.8 | 4.7 | 3.4 | 1.5 | 1.3 | 0.4 | 1.5 | 22.9 | full tables below |
| Duncan Robinson (DET) | Questionable | 55% | 30.2 | 15.8 | 2.4 | 2.8 | 3.1 | 0.9 | 0.2 | 1.3 | 21.0 | full tables below |
| Aaron Gordon (DEN) | Questionable | 55% | 31.7 | 14.7 | 5.7 | 3.1 | 1.2 | 0.7 | 0.5 | 1.9 | 23.6 | full tables below |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic | 99% | 36.5<br><sub>38,42,33,36,39</sub> | 27.2<br><sub>26,37,18,17,24</sub> | 25.5 · –<br><sub>o 51% · u 49%</sub> | 11.5<br><sub>7,18,11,9,8</sub> | 12.5<br><sub>o 44% · u 56%</sub> | 9.8<br><sub>11,11,5,15,4</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>2,1,1,2,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.4 | 0.9 | 4.0 | 48.5 |
| Cameron Johnson | 99% | 32.4<br><sub>29,36,34,28,27</sub> | 16.1<br><sub>19,16,17,14,10</sub> | 11.5 · –<br><sub>o 54% · u 46%</sub> | 4.2<br><sub>3,2,5,2,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>6,5,3,3,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>2,4,4,2,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.3 | 1.8 | 23.3 |
| DeMar DeRozan | 53% | 28.7<br><sub>22,18,17,22,21</sub> | 15.6<br><sub>15,4,9,10,6</sub> |  | 2.8<br><sub>2,0,5,2,2</sub> |  | 3.7<br><sub>2,1,1,0,2</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.3 | 1.8 | 22.0 |
| Julian Strawther | 63% | 27.8<br><sub>-,-,-,15,17</sub> | 15.1<br><sub>-,-,-,5,12</sub> |  | 3.4<br><sub>-,-,-,3,1</sub> |  | 2.1<br><sub>-,-,-,2,2</sub> |  | 1.9<br><sub>-,-,-,1,1</sub> |  | 0.8 | 0.2 | 1.9 | 20.6 |
| Trevon Brazile | 99% | 26.6<br><sub>11,15,12,4,8</sub> | 8.4<br><sub>4,8,0,0,2</sub> |  | 6.6<br><sub>4,0,3,0,4</sub> |  | 0.9<br><sub>0,0,0,0,0</sub> |  | 0.8<br><sub>0,2,0,0,0</sub> |  | 0.7 | 0.7 | 1.2 | 15.9 |
| Tyus Jones | 63% | 26.1<br><sub>14,8,12,-,-</sub> | 6.8<br><sub>5,0,2,-,-</sub> |  | 2.5<br><sub>3,0,2,-,-</sub> |  | 4.7<br><sub>4,1,1,-,-</sub> |  | 0.8<br><sub>1,0,0,-,-</sub> |  | 0.9 | 0.2 | 1.4 | 14.0 |
| Ryan Nembhard | 58% | 25.7<br><sub>-,-,-,10,11</sub> | 9.3<br><sub>-,-,-,2,2</sub> |  | 2.6<br><sub>-,-,-,0,1</sub> |  | 4.5<br><sub>-,-,-,3,2</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 1.0 | 0.3 | 1.7 | 16.4 |
| Marvin Bagley III | 99% | 25.7<br><sub>10,11,12,12,9</sub> | 13.5<br><sub>10,2,9,6,7</sub> |  | 7.8<br><sub>6,2,3,5,3</sub> |  | 1.4<br><sub>0,0,0,1,1</sub> |  | 0.7<br><sub>2,0,1,0,1</sub> |  | 0.6 | 1.0 | 1.5 | 22.7 |
| Bryce Hopkins | 52% | 24.7<br><sub>-,-,-,-,-</sub> | 8.3<br><sub>-,-,-,-,-</sub> |  | 4.2<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.2 | 1.3 | 13.6 |
| Alpha Diallo | 38% | 22.5<br><sub>-,-,3,-,-</sub> | 7.0<br><sub>-,-,2,-,-</sub> |  | 3.6<br><sub>-,-,1,-,-</sub> |  | 1.8<br><sub>-,-,1,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.8 | 0.4 | 1.4 | 12.3 |
| Zeke Nnaji | 35% | 21.2<br><sub>-,-,3,-,-</sub> | 6.8<br><sub>-,-,1,-,-</sub> |  | 4.7<br><sub>-,-,1,-,-</sub> |  | 1.1<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.8 | 0.9 | 1.2 | 12.6 |
| DaRon Holmes II | 52% | 20.2<br><sub>-,-,3,-,-</sub> | 7.2<br><sub>-,-,0,-,-</sub> |  | 3.8<br><sub>-,-,0,-,-</sub> |  | 1.1<br><sub>-,-,0,-,-</sub> |  | 1.2<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.5 | 1.2 | 12.1 |
| Cam Whitmore | 58% | 19.2<br><sub>-,-,-,-,-</sub> | 9.5<br><sub>-,-,-,-,-</sub> |  | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.4 | 1.2 | 13.8 |

</details>

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 36.1<br><sub>39,38,35,28,34</sub> | 17.7<br><sub>14,11,15,13,9</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>4,5,4,2,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 7.1<br><sub>1,3,10,3,4</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>2,1,1,3,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.2 | 0.2 | 2.8 | 29.1 |
| Kevin Huerter | 54% | 32.4<br><sub>36,30,32,24,27</sub> | 13.7<br><sub>20,2,13,6,12</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>3,3,6,2,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 4.8<br><sub>3,1,5,5,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>4,0,1,0,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.6 | 1.9 | 22.3 |
| Ausar Thompson | 99% | 32.2<br><sub>33,38,31,26,36</sub> | 12.8<br><sub>13,18,6,12,11</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 8.4<br><sub>6,11,10,6,7</sub> | 8.5<br><sub>o 44% · u 55%</sub> | 6.8<br><sub>3,5,7,4,7</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.7 | 1.2 | 2.4 | 28.0 |
| Isaiah Joe | 97% | 30.1<br><sub>18,26,30,27,33</sub> | 16.8<br><sub>9,19,21,22,23</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>1,2,4,1,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.7<br><sub>0,3,0,3,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 3.2<br><sub>1,3,5,5,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.2 | 1.4 | 22.7 |
| Paul Reed | 54% | 29.1<br><sub>28,26,22,23,28</sub> | 14.9<br><sub>8,16,9,14,16</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 8.3<br><sub>7,5,6,7,4</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>3,2,1,1,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.5<br><sub>0,0,0,2,1</sub> |  | 1.4 | 1.2 | 1.8 | 26.4 |
| John Collins | 99% | 28.9<br><sub>20,22,26,25,24</sub> | 15.0<br><sub>3,18,12,12,5</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 6.3<br><sub>6,6,4,8,3</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>1,0,0,1,1</sub> |  | 1.5<br><sub>0,4,2,1,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.8 | 1.9 | 22.9 |
| Javonte Green | 98% | 28.7<br><sub>23,18,27,28,18</sub> | 11.1<br><sub>12,6,6,10,9</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 4.4<br><sub>1,3,2,11,1</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>0,1,1,0,0</sub> |  | 1.9<br><sub>3,2,2,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.5 | 0.4 | 0.8 | 16.7 |
| Ronald Holland II | 98% | 28.7<br><sub>-,10,17,20,20</sub> | 13.1<br><sub>-,2,13,7,16</sub> |  | 6.3<br><sub>-,4,3,7,3</sub> |  | 2.4<br><sub>-,0,1,1,0</sub> |  | 1.5<br><sub>-,0,2,1,2</sub> |  | 1.2 | 0.7 | 1.8 | 21.8 |
| Elijah Harkless | 67% | 23.9<br><sub>-,-,14,27,12</sub> | 9.2<br><sub>-,-,7,14,0</sub> |  | 3.1<br><sub>-,-,1,4,2</sub> |  | 5.8<br><sub>-,-,2,8,5</sub> |  | 0.9<br><sub>-,-,2,2,0</sub> |  | 0.8 | 0.2 | 1.2 | 18.1 |
| Chaz Lanier | 58% | 20.5<br><sub>6,-,7,13,-</sub> | 7.0<br><sub>0,-,2,3,-</sub> |  | 2.0<br><sub>0,-,2,1,-</sub> |  | 1.3<br><sub>0,-,0,1,-</sub> |  | 1.2<br><sub>0,-,0,1,-</sub> |  | 0.4 | 0.1 | 0.3 | 10.3 |
| Tolu Smith | 52% | 17.5<br><sub>-,-,-,-,7</sub> | 6.0<br><sub>-,-,-,-,0</sub> |  | 6.0<br><sub>-,-,-,-,3</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.8 | 0.9 | 13.2 |
| Isaac Jones | 35% | 11.9<br><sub>-,-,-,-,-</sub> | 11.5<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.8 | 0.5 | 15.0 |

</details>

<details><summary>if Jamal Murray plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray (DEN) | 100% | 38.2<br><sub>36,45,36,35,34</sub> | 25.9<br><sub>14,45,20,36,18</sub> | 23.5 · – | 4.3<br><sub>2,5,2,5,3</sub> | 4.5 | 5.7<br><sub>7,7,3,1,4</sub> | 4.5 | 2.7<br><sub>1,6,2,3,0</sub> | 2.5 | 1.1 | 0.6 | 3.0 | 35.9 |
| Nikola Jokic (DEN) | 99% | 37.4<br><sub>38,42,33,36,39</sub> | 25.8<br><sub>26,37,18,17,24</sub> | 25.5 · –<br><sub>o 51% · u 49%</sub> | 11.3<br><sub>7,18,11,9,8</sub> | 12.5<br><sub>o 44% · u 56%</sub> | 9.8<br><sub>11,11,5,15,4</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>2,1,1,2,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.5 | 0.9 | 4.0 | 46.9 |
| Cameron Johnson (DEN) | 99% | 33.1<br><sub>29,36,34,28,27</sub> | 14.6<br><sub>19,16,17,14,10</sub> | 11.5 · –<br><sub>o 54% · u 46%</sub> | 4.1<br><sub>3,2,5,2,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.6<br><sub>6,5,3,3,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>2,4,4,2,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.3 | 1.5 | 21.3 |
| DeMar DeRozan (DEN) | 53% | 27.9<br><sub>22,18,17,22,21</sub> | 12.4<br><sub>15,4,9,10,6</sub> |  | 2.6<br><sub>2,0,5,2,2</sub> |  | 2.9<br><sub>2,1,1,0,2</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.3 | 1.4 | 18.0 |
| Julian Strawther (DEN) | 63% | 24.7<br><sub>-,-,-,15,17</sub> | 11.1<br><sub>-,-,-,5,12</sub> |  | 2.9<br><sub>-,-,-,3,1</sub> |  | 1.5<br><sub>-,-,-,2,2</sub> |  | 1.5<br><sub>-,-,-,1,1</sub> |  | 0.7 | 0.2 | 1.2 | 15.5 |
| Trevon Brazile (DEN) | 99% | 23.7<br><sub>11,15,12,4,8</sub> | 6.6<br><sub>4,8,0,0,2</sub> |  | 5.8<br><sub>4,0,3,0,4</sub> |  | 0.8<br><sub>0,0,0,0,0</sub> |  | 0.7<br><sub>0,2,0,0,0</sub> |  | 0.6 | 0.7 | 0.9 | 13.2 |
| Marvin Bagley III (DEN) | 99% | 21.7<br><sub>10,11,12,12,9</sub> | 9.2<br><sub>10,2,9,6,7</sub> |  | 6.4<br><sub>6,2,3,5,3</sub> |  | 1.0<br><sub>0,0,0,1,1</sub> |  | 0.6<br><sub>2,0,1,0,1</sub> |  | 0.5 | 0.8 | 1.1 | 16.6 |
| Tyus Jones (DEN) | 63% | 20.9<br><sub>14,8,12,-,-</sub> | 4.7<br><sub>5,0,2,-,-</sub> |  | 1.9<br><sub>3,0,2,-,-</sub> |  | 3.2<br><sub>4,1,1,-,-</sub> |  | 0.5<br><sub>1,0,0,-,-</sub> |  | 0.7 | 0.2 | 0.9 | 9.8 |
| Bryce Hopkins (DEN) | 52% | 20.0<br><sub>-,-,-,-,-</sub> | 5.6<br><sub>-,-,-,-,-</sub> |  | 3.4<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.9 | 9.8 |
| Ryan Nembhard (DEN) | 58% | 19.8<br><sub>-,-,-,10,11</sub> | 6.0<br><sub>-,-,-,2,2</sub> |  | 2.0<br><sub>-,-,-,0,1</sub> |  | 3.0<br><sub>-,-,-,3,2</sub> |  | 0.5<br><sub>-,-,-,0,0</sub> |  | 0.8 | 0.3 | 1.1 | 11.0 |
| Alpha Diallo (DEN) | 38% | 17.1<br><sub>-,-,3,-,-</sub> | 4.7<br><sub>-,-,2,-,-</sub> |  | 2.7<br><sub>-,-,1,-,-</sub> |  | 1.1<br><sub>-,-,1,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.6 | 0.2 | 0.9 | 8.5 |
| Zeke Nnaji (DEN) | 35% | 16.7<br><sub>-,-,3,-,-</sub> | 4.9<br><sub>-,-,1,-,-</sub> |  | 3.7<br><sub>-,-,1,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.6 | 0.7 | 0.8 | 9.3 |
| Cam Whitmore (DEN) | 58% | 16.4<br><sub>-,-,-,-,-</sub> | 7.5<br><sub>-,-,-,-,-</sub> |  | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.3 | 0.9 | 11.0 |
| DaRon Holmes II (DEN) | 52% | 15.0<br><sub>-,-,3,-,-</sub> | 4.9<br><sub>-,-,0,-,-</sub> |  | 2.8<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.4 | 0.7 | 8.4 |
| Daniss Jenkins (DET) | 99% | 36.1<br><sub>39,38,35,28,34</sub> | 17.6<br><sub>14,11,15,13,9</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>4,5,4,2,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 7.1<br><sub>1,3,10,3,4</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>2,1,1,3,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.1 | 0.2 | 2.8 | 28.9 |
| Kevin Huerter (DET) | 54% | 32.4<br><sub>36,30,32,24,27</sub> | 13.6<br><sub>20,2,13,6,12</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>3,3,6,2,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 4.7<br><sub>3,1,5,5,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>4,0,1,0,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.6 | 1.9 | 22.1 |
| Ausar Thompson (DET) | 99% | 32.3<br><sub>33,38,31,26,36</sub> | 12.8<br><sub>13,18,6,12,11</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 8.4<br><sub>6,11,10,6,7</sub> | 8.5<br><sub>o 44% · u 55%</sub> | 6.8<br><sub>3,5,7,4,7</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.7 | 1.2 | 2.4 | 28.0 |
| Isaiah Joe (DET) | 97% | 30.0<br><sub>18,26,30,27,33</sub> | 16.7<br><sub>9,19,21,22,23</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>1,2,4,1,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>0,3,0,3,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 3.2<br><sub>1,3,5,5,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.2 | 1.3 | 22.6 |
| Paul Reed (DET) | 54% | 29.2<br><sub>28,26,22,23,28</sub> | 15.0<br><sub>8,16,9,14,16</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 8.3<br><sub>7,5,6,7,4</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 3.2<br><sub>3,2,1,1,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.4<br><sub>0,0,0,2,1</sub> |  | 1.4 | 1.2 | 1.9 | 26.5 |
| John Collins (DET) | 99% | 29.0<br><sub>20,22,26,25,24</sub> | 15.1<br><sub>3,18,12,12,5</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 6.3<br><sub>6,6,4,8,3</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>1,0,0,1,1</sub> |  | 1.5<br><sub>0,4,2,1,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.8 | 1.9 | 22.9 |
| Javonte Green (DET) | 98% | 28.7<br><sub>23,18,27,28,18</sub> | 11.1<br><sub>12,6,6,10,9</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 4.4<br><sub>1,3,2,11,1</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>0,1,1,0,0</sub> |  | 1.9<br><sub>3,2,2,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.5 | 0.4 | 0.8 | 16.7 |
| Ronald Holland II (DET) | 98% | 28.7<br><sub>-,10,17,20,20</sub> | 13.1<br><sub>-,2,13,7,16</sub> |  | 6.3<br><sub>-,4,3,7,3</sub> |  | 2.4<br><sub>-,0,1,1,0</sub> |  | 1.5<br><sub>-,0,2,1,2</sub> |  | 1.2 | 0.7 | 1.8 | 21.8 |
| Elijah Harkless (DET) | 67% | 23.8<br><sub>-,-,14,27,12</sub> | 9.2<br><sub>-,-,7,14,0</sub> |  | 3.1<br><sub>-,-,1,4,2</sub> |  | 5.8<br><sub>-,-,2,8,5</sub> |  | 0.9<br><sub>-,-,2,2,0</sub> |  | 0.8 | 0.2 | 1.2 | 18.1 |
| Chaz Lanier (DET) | 58% | 20.5<br><sub>6,-,7,13,-</sub> | 6.9<br><sub>0,-,2,3,-</sub> |  | 2.0<br><sub>0,-,2,1,-</sub> |  | 1.3<br><sub>0,-,0,1,-</sub> |  | 1.2<br><sub>0,-,0,1,-</sub> |  | 0.4 | 0.1 | 0.3 | 10.2 |
| Tolu Smith (DET) | 52% | 17.5<br><sub>-,-,-,-,7</sub> | 6.1<br><sub>-,-,-,-,0</sub> |  | 6.0<br><sub>-,-,-,-,3</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.8 | 0.9 | 13.2 |
| Isaac Jones (DET) | 35% | 12.0<br><sub>-,-,-,-,-</sub> | 11.5<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.8 | 0.5 | 14.9 |

</details>

<details><summary>if Duncan Robinson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic (DEN) | 99% | 36.4<br><sub>38,42,33,36,39</sub> | 26.9<br><sub>26,37,18,17,24</sub> | 25.5 · –<br><sub>o 51% · u 49%</sub> | 11.5<br><sub>7,18,11,9,8</sub> | 12.5<br><sub>o 44% · u 56%</sub> | 9.7<br><sub>11,11,5,15,4</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>2,1,1,2,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.4 | 0.9 | 4.0 | 48.2 |
| Cameron Johnson (DEN) | 99% | 32.4<br><sub>29,36,34,28,27</sub> | 15.9<br><sub>19,16,17,14,10</sub> | 11.5 · –<br><sub>o 54% · u 46%</sub> | 4.2<br><sub>3,2,5,2,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>6,5,3,3,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>2,4,4,2,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.3 | 1.8 | 23.2 |
| DeMar DeRozan (DEN) | 53% | 28.9<br><sub>22,18,17,22,21</sub> | 15.5<br><sub>15,4,9,10,6</sub> |  | 2.8<br><sub>2,0,5,2,2</sub> |  | 3.7<br><sub>2,1,1,0,2</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.3 | 1.8 | 22.0 |
| Julian Strawther (DEN) | 63% | 27.8<br><sub>-,-,-,15,17</sub> | 14.9<br><sub>-,-,-,5,12</sub> |  | 3.3<br><sub>-,-,-,3,1</sub> |  | 2.1<br><sub>-,-,-,2,2</sub> |  | 1.9<br><sub>-,-,-,1,1</sub> |  | 0.8 | 0.3 | 1.9 | 20.4 |
| Trevon Brazile (DEN) | 99% | 26.6<br><sub>11,15,12,4,8</sub> | 8.4<br><sub>4,8,0,0,2</sub> |  | 6.6<br><sub>4,0,3,0,4</sub> |  | 0.9<br><sub>0,0,0,0,0</sub> |  | 0.8<br><sub>0,2,0,0,0</sub> |  | 0.7 | 0.7 | 1.2 | 15.9 |
| Tyus Jones (DEN) | 63% | 26.1<br><sub>14,8,12,-,-</sub> | 6.7<br><sub>5,0,2,-,-</sub> |  | 2.5<br><sub>3,0,2,-,-</sub> |  | 4.7<br><sub>4,1,1,-,-</sub> |  | 0.8<br><sub>1,0,0,-,-</sub> |  | 1.0 | 0.2 | 1.4 | 13.9 |
| Marvin Bagley III (DEN) | 99% | 25.7<br><sub>10,11,12,12,9</sub> | 13.4<br><sub>10,2,9,6,7</sub> |  | 7.8<br><sub>6,2,3,5,3</sub> |  | 1.4<br><sub>0,0,0,1,1</sub> |  | 0.7<br><sub>2,0,1,0,1</sub> |  | 0.7 | 0.9 | 1.5 | 22.6 |
| Ryan Nembhard (DEN) | 58% | 25.6<br><sub>-,-,-,10,11</sub> | 9.3<br><sub>-,-,-,2,2</sub> |  | 2.6<br><sub>-,-,-,0,1</sub> |  | 4.6<br><sub>-,-,-,3,2</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 1.0 | 0.3 | 1.7 | 16.4 |
| Bryce Hopkins (DEN) | 52% | 24.7<br><sub>-,-,-,-,-</sub> | 8.2<br><sub>-,-,-,-,-</sub> |  | 4.2<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.2 | 1.3 | 13.6 |
| Alpha Diallo (DEN) | 38% | 22.6<br><sub>-,-,3,-,-</sub> | 6.8<br><sub>-,-,2,-,-</sub> |  | 3.6<br><sub>-,-,1,-,-</sub> |  | 1.8<br><sub>-,-,1,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.8 | 0.4 | 1.4 | 12.2 |
| Zeke Nnaji (DEN) | 35% | 21.3<br><sub>-,-,3,-,-</sub> | 6.8<br><sub>-,-,1,-,-</sub> |  | 4.7<br><sub>-,-,1,-,-</sub> |  | 1.1<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.8 | 1.0 | 1.2 | 12.5 |
| DaRon Holmes II (DEN) | 52% | 20.2<br><sub>-,-,3,-,-</sub> | 7.1<br><sub>-,-,0,-,-</sub> |  | 3.8<br><sub>-,-,0,-,-</sub> |  | 1.1<br><sub>-,-,0,-,-</sub> |  | 1.1<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.4 | 1.2 | 12.0 |
| Cam Whitmore (DEN) | 58% | 19.3<br><sub>-,-,-,-,-</sub> | 9.6<br><sub>-,-,-,-,-</sub> |  | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.4 | 1.2 | 13.8 |
| Daniss Jenkins (DET) | 99% | 35.9<br><sub>39,38,35,28,34</sub> | 17.0<br><sub>14,11,15,13,9</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>4,5,4,2,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 6.8<br><sub>1,3,10,3,4</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>2,1,1,3,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.1 | 0.2 | 2.6 | 28.1 |
| Ausar Thompson (DET) | 99% | 32.8<br><sub>33,38,31,26,36</sub> | 12.5<br><sub>13,18,6,12,11</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 8.3<br><sub>6,11,10,6,7</sub> | 8.5<br><sub>o 44% · u 55%</sub> | 6.5<br><sub>3,5,7,4,7</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.7 | 1.1 | 2.3 | 27.3 |
| Kevin Huerter (DET) | 54% | 30.2<br><sub>36,30,32,24,27</sub> | 12.2<br><sub>20,2,13,6,12</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>3,3,6,2,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 4.2<br><sub>3,1,5,5,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>4,0,1,0,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.6 | 1.7 | 19.8 |
| Duncan Robinson (DET) | 100% | 30.2<br><sub>-,-,-,-,-</sub> | 15.8<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 3.1<br><sub>-,-,-,-,-</sub> |  | 0.9 | 0.2 | 1.3 | 21.0 |
| John Collins (DET) | 99% | 28.9<br><sub>20,22,26,25,24</sub> | 13.9<br><sub>3,18,12,12,5</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 6.1<br><sub>6,6,4,8,3</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.3<br><sub>1,0,0,1,1</sub> |  | 1.5<br><sub>0,4,2,1,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.8 | 1.7 | 21.3 |
| Isaiah Joe (DET) | 97% | 28.9<br><sub>18,26,30,27,33</sub> | 15.4<br><sub>9,19,21,22,23</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>1,2,4,1,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>0,3,0,3,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 3.0<br><sub>1,3,5,5,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.2 | 1.2 | 21.1 |
| Paul Reed (DET) | 54% | 27.8<br><sub>28,26,22,23,28</sub> | 13.5<br><sub>8,16,9,14,16</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 8.0<br><sub>7,5,6,7,4</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>3,2,1,1,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.4<br><sub>0,0,0,2,1</sub> |  | 1.4 | 1.1 | 1.6 | 24.3 |
| Javonte Green (DET) | 98% | 27.7<br><sub>23,18,27,28,18</sub> | 10.2<br><sub>12,6,6,10,9</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 4.2<br><sub>1,3,2,11,1</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.0<br><sub>0,1,1,0,0</sub> |  | 1.6<br><sub>3,2,2,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.4 | 0.4 | 0.7 | 15.4 |
| Ronald Holland II (DET) | 98% | 24.0<br><sub>-,10,17,20,20</sub> | 10.1<br><sub>-,2,13,7,16</sub> |  | 5.2<br><sub>-,4,3,7,3</sub> |  | 1.9<br><sub>-,0,1,1,0</sub> |  | 1.1<br><sub>-,0,2,1,2</sub> |  | 1.0 | 0.6 | 1.3 | 17.2 |
| Elijah Harkless (DET) | 67% | 19.1<br><sub>-,-,14,27,12</sub> | 6.8<br><sub>-,-,7,14,0</sub> |  | 2.5<br><sub>-,-,1,4,2</sub> |  | 4.5<br><sub>-,-,2,8,5</sub> |  | 0.6<br><sub>-,-,2,2,0</sub> |  | 0.6 | 0.1 | 0.8 | 13.8 |
| Chaz Lanier (DET) | 58% | 15.5<br><sub>6,-,7,13,-</sub> | 5.0<br><sub>0,-,2,3,-</sub> |  | 1.5<br><sub>0,-,2,1,-</sub> |  | 0.9<br><sub>0,-,0,1,-</sub> |  | 0.8<br><sub>0,-,0,1,-</sub> |  | 0.3 | 0.1 | 0.2 | 7.4 |
| Tolu Smith (DET) | 52% | 12.0<br><sub>-,-,-,-,7</sub> | 4.1<br><sub>-,-,-,-,0</sub> |  | 4.0<br><sub>-,-,-,-,3</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.6 | 0.6 | 8.9 |
| Isaac Jones (DET) | 35% | 7.7<br><sub>-,-,-,-,-</sub> | 7.9<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.5 | 0.3 | 10.2 |

</details>

<details><summary>if Christian Braun plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic (DEN) | 99% | 37.2<br><sub>38,42,33,36,39</sub> | 27.6<br><sub>26,37,18,17,24</sub> | 25.5 · –<br><sub>o 51% · u 49%</sub> | 11.5<br><sub>7,18,11,9,8</sub> | 12.5<br><sub>o 44% · u 56%</sub> | 10.2<br><sub>11,11,5,15,4</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>2,1,1,2,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.5 | 0.9 | 4.3 | 49.3 |
| Christian Braun (DEN) | 100% | 34.5<br><sub>31,38,29,32,31</sub> | 14.8<br><sub>19,21,15,20,11</sub> | 12.5 · – | 4.7<br><sub>5,8,2,8,5</sub> | 4.5 | 3.4<br><sub>3,3,4,3,4</sub> | 2.5 | 1.5<br><sub>3,3,3,2,1</sub> | 1.5 | 1.3 | 0.4 | 1.5 | 22.9 |
| Cameron Johnson (DEN) | 99% | 33.3<br><sub>29,36,34,28,27</sub> | 15.5<br><sub>19,16,17,14,10</sub> | 11.5 · –<br><sub>o 54% · u 46%</sub> | 4.2<br><sub>3,2,5,2,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>6,5,3,3,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>2,4,4,2,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.3 | 1.7 | 22.8 |
| DeMar DeRozan (DEN) | 53% | 28.0<br><sub>22,18,17,22,21</sub> | 14.1<br><sub>15,4,9,10,6</sub> |  | 2.7<br><sub>2,0,5,2,2</sub> |  | 3.2<br><sub>2,1,1,0,2</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.3 | 1.6 | 20.0 |
| Julian Strawther (DEN) | 63% | 25.3<br><sub>-,-,-,15,17</sub> | 12.9<br><sub>-,-,-,5,12</sub> |  | 3.0<br><sub>-,-,-,3,1</sub> |  | 1.8<br><sub>-,-,-,2,2</sub> |  | 1.6<br><sub>-,-,-,1,1</sub> |  | 0.7 | 0.2 | 1.5 | 17.7 |
| Trevon Brazile (DEN) | 99% | 23.7<br><sub>11,15,12,4,8</sub> | 7.2<br><sub>4,8,0,0,2</sub> |  | 5.7<br><sub>4,0,3,0,4</sub> |  | 0.7<br><sub>0,0,0,0,0</sub> |  | 0.7<br><sub>0,2,0,0,0</sub> |  | 0.6 | 0.7 | 1.0 | 13.7 |
| Marvin Bagley III (DEN) | 99% | 22.5<br><sub>10,11,12,12,9</sub> | 11.0<br><sub>10,2,9,6,7</sub> |  | 6.6<br><sub>6,2,3,5,3</sub> |  | 1.2<br><sub>0,0,0,1,1</sub> |  | 0.6<br><sub>2,0,1,0,1</sub> |  | 0.6 | 0.8 | 1.2 | 18.8 |
| Tyus Jones (DEN) | 63% | 21.6<br><sub>14,8,12,-,-</sub> | 5.4<br><sub>5,0,2,-,-</sub> |  | 1.9<br><sub>3,0,2,-,-</sub> |  | 3.5<br><sub>4,1,1,-,-</sub> |  | 0.6<br><sub>1,0,0,-,-</sub> |  | 0.8 | 0.2 | 1.1 | 10.9 |
| Bryce Hopkins (DEN) | 52% | 21.2<br><sub>-,-,-,-,-</sub> | 6.7<br><sub>-,-,-,-,-</sub> |  | 3.5<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.2 | 1.0 | 11.1 |
| Ryan Nembhard (DEN) | 58% | 21.2<br><sub>-,-,-,10,11</sub> | 7.2<br><sub>-,-,-,2,2</sub> |  | 2.0<br><sub>-,-,-,0,1</sub> |  | 3.5<br><sub>-,-,-,3,2</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.8 | 0.3 | 1.3 | 12.8 |
| Alpha Diallo (DEN) | 38% | 18.4<br><sub>-,-,3,-,-</sub> | 5.4<br><sub>-,-,2,-,-</sub> |  | 2.9<br><sub>-,-,1,-,-</sub> |  | 1.4<br><sub>-,-,1,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.6 | 0.3 | 1.1 | 9.7 |
| Zeke Nnaji (DEN) | 35% | 17.3<br><sub>-,-,3,-,-</sub> | 5.4<br><sub>-,-,1,-,-</sub> |  | 3.8<br><sub>-,-,1,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.7 | 0.7 | 0.9 | 10.0 |
| Cam Whitmore (DEN) | 58% | 16.8<br><sub>-,-,-,-,-</sub> | 7.9<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.4 | 1.0 | 11.4 |
| DaRon Holmes II (DEN) | 52% | 15.3<br><sub>-,-,3,-,-</sub> | 5.3<br><sub>-,-,0,-,-</sub> |  | 2.8<br><sub>-,-,0,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.4 | 0.9 | 9.0 |
| Daniss Jenkins (DET) | 99% | 36.1<br><sub>39,38,35,28,34</sub> | 17.7<br><sub>14,11,15,13,9</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>4,5,4,2,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 7.0<br><sub>1,3,10,3,4</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>2,1,1,3,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.2 | 0.2 | 2.8 | 28.9 |
| Kevin Huerter (DET) | 54% | 32.4<br><sub>36,30,32,24,27</sub> | 13.6<br><sub>20,2,13,6,12</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>3,3,6,2,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 4.8<br><sub>3,1,5,5,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>4,0,1,0,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.6 | 1.9 | 22.1 |
| Ausar Thompson (DET) | 99% | 32.3<br><sub>33,38,31,26,36</sub> | 12.7<br><sub>13,18,6,12,11</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 8.4<br><sub>6,11,10,6,7</sub> | 8.5<br><sub>o 44% · u 55%</sub> | 6.8<br><sub>3,5,7,4,7</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.7 | 1.2 | 2.4 | 27.9 |
| Isaiah Joe (DET) | 97% | 30.0<br><sub>18,26,30,27,33</sub> | 16.6<br><sub>9,19,21,22,23</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>1,2,4,1,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>0,3,0,3,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 3.2<br><sub>1,3,5,5,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.2 | 1.3 | 22.5 |
| Paul Reed (DET) | 54% | 29.3<br><sub>28,26,22,23,28</sub> | 15.0<br><sub>8,16,9,14,16</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 8.3<br><sub>7,5,6,7,4</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 3.2<br><sub>3,2,1,1,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.5<br><sub>0,0,0,2,1</sub> |  | 1.4 | 1.2 | 1.8 | 26.6 |
| John Collins (DET) | 99% | 29.0<br><sub>20,22,26,25,24</sub> | 15.0<br><sub>3,18,12,12,5</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 6.3<br><sub>6,6,4,8,3</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>1,0,0,1,1</sub> |  | 1.5<br><sub>0,4,2,1,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.8 | 1.9 | 22.9 |
| Javonte Green (DET) | 98% | 28.7<br><sub>23,18,27,28,18</sub> | 11.0<br><sub>12,6,6,10,9</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 4.4<br><sub>1,3,2,11,1</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>0,1,1,0,0</sub> |  | 1.9<br><sub>3,2,2,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.5 | 0.4 | 0.8 | 16.7 |
| Ronald Holland II (DET) | 98% | 28.7<br><sub>-,10,17,20,20</sub> | 13.2<br><sub>-,2,13,7,16</sub> |  | 6.3<br><sub>-,4,3,7,3</sub> |  | 2.4<br><sub>-,0,1,1,0</sub> |  | 1.5<br><sub>-,0,2,1,2</sub> |  | 1.2 | 0.7 | 1.8 | 21.9 |
| Elijah Harkless (DET) | 67% | 23.8<br><sub>-,-,14,27,12</sub> | 9.2<br><sub>-,-,7,14,0</sub> |  | 3.1<br><sub>-,-,1,4,2</sub> |  | 5.7<br><sub>-,-,2,8,5</sub> |  | 0.9<br><sub>-,-,2,2,0</sub> |  | 0.8 | 0.2 | 1.2 | 18.0 |
| Chaz Lanier (DET) | 58% | 20.5<br><sub>6,-,7,13,-</sub> | 6.9<br><sub>0,-,2,3,-</sub> |  | 2.0<br><sub>0,-,2,1,-</sub> |  | 1.3<br><sub>0,-,0,1,-</sub> |  | 1.2<br><sub>0,-,0,1,-</sub> |  | 0.4 | 0.1 | 0.3 | 10.2 |
| Tolu Smith (DET) | 52% | 17.6<br><sub>-,-,-,-,7</sub> | 6.1<br><sub>-,-,-,-,0</sub> |  | 6.0<br><sub>-,-,-,-,3</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.8 | 0.9 | 13.2 |
| Isaac Jones (DET) | 35% | 12.0<br><sub>-,-,-,-,-</sub> | 11.4<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.8 | 0.5 | 15.0 |

</details>

<details><summary>if Aaron Gordon plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic (DEN) | 99% | 37.2<br><sub>38,42,33,36,39</sub> | 27.9<br><sub>26,37,18,17,24</sub> | 25.5 · –<br><sub>o 51% · u 49%</sub> | 11.6<br><sub>7,18,11,9,8</sub> | 12.5<br><sub>o 44% · u 56%</sub> | 10.1<br><sub>11,11,5,15,4</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>2,1,1,2,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.5 | 0.9 | 4.2 | 49.6 |
| Cameron Johnson (DEN) | 99% | 32.9<br><sub>29,36,34,28,27</sub> | 15.4<br><sub>19,16,17,14,10</sub> | 11.5 · –<br><sub>o 54% · u 46%</sub> | 4.1<br><sub>3,2,5,2,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>6,5,3,3,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>2,4,4,2,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.3 | 1.7 | 22.7 |
| Aaron Gordon (DEN) | 100% | 31.7<br><sub>31,33,24,28,31</sub> | 14.7<br><sub>18,18,1,8,13</sub> | 12.5 · – | 5.7<br><sub>3,8,3,6,5</sub> | 5.5 | 3.1<br><sub>2,5,3,4,0</sub> | 2.5 | 1.2<br><sub>1,1,0,0,1</sub> | 1.5 | 0.7 | 0.5 | 1.9 | 23.6 |
| DeMar DeRozan (DEN) | 53% | 28.2<br><sub>22,18,17,22,21</sub> | 14.1<br><sub>15,4,9,10,6</sub> |  | 2.6<br><sub>2,0,5,2,2</sub> |  | 3.3<br><sub>2,1,1,0,2</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.3 | 1.6 | 20.1 |
| Julian Strawther (DEN) | 63% | 26.0<br><sub>-,-,-,15,17</sub> | 13.4<br><sub>-,-,-,5,12</sub> |  | 3.0<br><sub>-,-,-,3,1</sub> |  | 1.9<br><sub>-,-,-,2,2</sub> |  | 1.7<br><sub>-,-,-,1,1</sub> |  | 0.8 | 0.2 | 1.6 | 18.3 |
| Trevon Brazile (DEN) | 99% | 22.5<br><sub>11,15,12,4,8</sub> | 6.9<br><sub>4,8,0,0,2</sub> |  | 5.4<br><sub>4,0,3,0,4</sub> |  | 0.7<br><sub>0,0,0,0,0</sub> |  | 0.6<br><sub>0,2,0,0,0</sub> |  | 0.6 | 0.6 | 1.0 | 13.0 |
| Tyus Jones (DEN) | 63% | 22.5<br><sub>14,8,12,-,-</sub> | 5.6<br><sub>5,0,2,-,-</sub> |  | 2.1<br><sub>3,0,2,-,-</sub> |  | 3.7<br><sub>4,1,1,-,-</sub> |  | 0.6<br><sub>1,0,0,-,-</sub> |  | 0.8 | 0.2 | 1.1 | 11.4 |
| Ryan Nembhard (DEN) | 58% | 22.2<br><sub>-,-,-,10,11</sub> | 7.7<br><sub>-,-,-,2,2</sub> |  | 2.1<br><sub>-,-,-,0,1</sub> |  | 3.8<br><sub>-,-,-,3,2</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.8 | 0.3 | 1.4 | 13.6 |
| Marvin Bagley III (DEN) | 99% | 20.5<br><sub>10,11,12,12,9</sub> | 10.1<br><sub>10,2,9,6,7</sub> |  | 6.1<br><sub>6,2,3,5,3</sub> |  | 1.1<br><sub>0,0,0,1,1</sub> |  | 0.5<br><sub>2,0,1,0,1</sub> |  | 0.5 | 0.8 | 1.1 | 17.3 |
| Bryce Hopkins (DEN) | 52% | 19.2<br><sub>-,-,-,-,-</sub> | 6.2<br><sub>-,-,-,-,-</sub> |  | 3.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.9 | 10.2 |
| Alpha Diallo (DEN) | 38% | 16.7<br><sub>-,-,3,-,-</sub> | 4.9<br><sub>-,-,2,-,-</sub> |  | 2.6<br><sub>-,-,1,-,-</sub> |  | 1.3<br><sub>-,-,1,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.6 | 0.3 | 1.0 | 8.9 |
| Zeke Nnaji (DEN) | 35% | 16.6<br><sub>-,-,3,-,-</sub> | 5.2<br><sub>-,-,1,-,-</sub> |  | 3.6<br><sub>-,-,1,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.6 | 0.7 | 0.8 | 9.6 |
| Cam Whitmore (DEN) | 58% | 15.7<br><sub>-,-,-,-,-</sub> | 7.4<br><sub>-,-,-,-,-</sub> |  | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.3 | 0.9 | 10.9 |
| DaRon Holmes II (DEN) | 52% | 15.4<br><sub>-,-,3,-,-</sub> | 5.3<br><sub>-,-,0,-,-</sub> |  | 2.9<br><sub>-,-,0,-,-</sub> |  | 0.9<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.4 | 0.8 | 9.1 |
| Daniss Jenkins (DET) | 99% | 36.1<br><sub>39,38,35,28,34</sub> | 17.7<br><sub>14,11,15,13,9</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>4,5,4,2,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 7.0<br><sub>1,3,10,3,4</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>2,1,1,3,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.1 | 0.2 | 2.8 | 29.0 |
| Kevin Huerter (DET) | 54% | 32.4<br><sub>36,30,32,24,27</sub> | 13.6<br><sub>20,2,13,6,12</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>3,3,6,2,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 4.8<br><sub>3,1,5,5,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>4,0,1,0,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.6 | 1.9 | 22.2 |
| Ausar Thompson (DET) | 99% | 32.2<br><sub>33,38,31,26,36</sub> | 12.8<br><sub>13,18,6,12,11</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 8.4<br><sub>6,11,10,6,7</sub> | 8.5<br><sub>o 44% · u 55%</sub> | 6.7<br><sub>3,5,7,4,7</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.7 | 1.2 | 2.4 | 27.9 |
| Isaiah Joe (DET) | 97% | 30.1<br><sub>18,26,30,27,33</sub> | 16.7<br><sub>9,19,21,22,23</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>1,2,4,1,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>0,3,0,3,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 3.2<br><sub>1,3,5,5,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.2 | 1.3 | 22.6 |
| Paul Reed (DET) | 54% | 29.1<br><sub>28,26,22,23,28</sub> | 14.9<br><sub>8,16,9,14,16</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 8.3<br><sub>7,5,6,7,4</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 3.2<br><sub>3,2,1,1,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.4<br><sub>0,0,0,2,1</sub> |  | 1.4 | 1.2 | 1.8 | 26.4 |
| John Collins (DET) | 99% | 29.0<br><sub>20,22,26,25,24</sub> | 15.0<br><sub>3,18,12,12,5</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 6.4<br><sub>6,6,4,8,3</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>1,0,0,1,1</sub> |  | 1.5<br><sub>0,4,2,1,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.8 | 1.9 | 22.9 |
| Javonte Green (DET) | 98% | 28.7<br><sub>23,18,27,28,18</sub> | 11.0<br><sub>12,6,6,10,9</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 4.4<br><sub>1,3,2,11,1</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>0,1,1,0,0</sub> |  | 1.9<br><sub>3,2,2,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.5 | 0.4 | 0.8 | 16.6 |
| Ronald Holland II (DET) | 98% | 28.7<br><sub>-,10,17,20,20</sub> | 13.1<br><sub>-,2,13,7,16</sub> |  | 6.3<br><sub>-,4,3,7,3</sub> |  | 2.4<br><sub>-,0,1,1,0</sub> |  | 1.5<br><sub>-,0,2,1,2</sub> |  | 1.2 | 0.7 | 1.7 | 21.8 |
| Elijah Harkless (DET) | 67% | 23.8<br><sub>-,-,14,27,12</sub> | 9.1<br><sub>-,-,7,14,0</sub> |  | 3.1<br><sub>-,-,1,4,2</sub> |  | 5.8<br><sub>-,-,2,8,5</sub> |  | 0.9<br><sub>-,-,2,2,0</sub> |  | 0.8 | 0.2 | 1.2 | 18.0 |
| Chaz Lanier (DET) | 58% | 20.4<br><sub>6,-,7,13,-</sub> | 6.9<br><sub>0,-,2,3,-</sub> |  | 2.0<br><sub>0,-,2,1,-</sub> |  | 1.3<br><sub>0,-,0,1,-</sub> |  | 1.2<br><sub>0,-,0,1,-</sub> |  | 0.4 | 0.1 | 0.3 | 10.2 |
| Tolu Smith (DET) | 52% | 17.6<br><sub>-,-,-,-,7</sub> | 6.1<br><sub>-,-,-,-,0</sub> |  | 6.0<br><sub>-,-,-,-,3</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.8 | 0.9 | 13.3 |
| Isaac Jones (DET) | 35% | 11.9<br><sub>-,-,-,-,-</sub> | 11.3<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.8 | 0.5 | 14.9 |

</details>


### OKC @ BKN
Out: Nolan Traore (BKN), Moritz Wagner (BKN), Chet Holmgren (OKC), Aday Mara (OKC), Nikola Topic (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Jaylin Williams (OKC)

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 35.1<br><sub>37,-,38,37,35</sub> | 35.7<br><sub>40,-,38,32,31</sub> | 30.5 · –<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>3,-,5,3,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 6.4<br><sub>8,-,7,5,8</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>4,-,4,1,4</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.9 | 2.8 | 46.1 |
| Ajay Mitchell | 99% | 31.0<br><sub>31,22,35,31,33</sub> | 17.7<br><sub>8,17,12,25,24</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>2,3,4,3,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 4.6<br><sub>4,3,3,3,6</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>1,2,2,2,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.3 | 0.3 | 1.9 | 26.3 |
| Jared McCain | 99% | 30.0<br><sub>30,29,36,28,31</sub> | 15.2<br><sub>18,20,13,9,9</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>3,2,5,1,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>0,3,0,1,1</sub> |  | 2.5<br><sub>3,2,1,1,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.2 | 1.6 | 20.6 |
| Isaiah Hartenstein | 99% | 29.6<br><sub>28,23,30,31,32</sub> | 10.1<br><sub>5,2,18,8,2</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 11.8<br><sub>8,8,9,16,12</sub> | 11.5<br><sub>o 46% · u 54%</sub> | 4.5<br><sub>4,4,3,6,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 0.9 | 1.8 | 26.3 |
| Kenrich Williams | 98% | 24.1<br><sub>28,26,26,25,22</sub> | 9.5<br><sub>6,12,20,13,8</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>2,4,9,5,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>4,2,2,1,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>1,2,4,3,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.2 | 0.9 | 16.1 |
| Micah Peavy | 96% | 22.2<br><sub>9,31,24,25,24</sub> | 5.9<br><sub>2,9,7,2,6</sub> |  | 4.7<br><sub>2,6,3,7,9</sub> |  | 0.9<br><sub>0,1,2,0,1</sub> |  | 0.6<br><sub>0,1,1,0,2</sub> |  | 0.8 | 0.3 | 0.8 | 11.5 |
| Alex Caruso | 72% | 21.4<br><sub>-,-,-,26,24</sub> | 8.9<br><sub>-,-,-,11,13</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>-,-,-,2,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>-,-,-,2,4</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.3<br><sub>-,-,-,3,3</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.4 | 0.6 | 1.0 | 14.7 |
| Bennett Stirtz | 99% | 20.6<br><sub>25,32,19,24,17</sub> | 7.9<br><sub>18,21,5,6,6</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>2,3,9,1,1</sub> |  | 1.7<br><sub>2,5,3,2,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.3<br><sub>4,5,1,1,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.2 | 0.7 | 11.7 |
| Nique Clifford | 83% | 15.6<br><sub>15,26,6,12,16</sub> | 5.3<br><sub>4,11,0,0,9</sub> |  | 2.3<br><sub>5,3,0,2,2</sub> |  | 1.3<br><sub>1,0,0,0,1</sub> |  | 0.4<br><sub>0,1,0,0,1</sub> |  | 0.6 | 0.2 | 0.8 | 8.9 |
| Josh Dix | 64% | 15.4<br><sub>-,32,16,-,5</sub> | 3.8<br><sub>-,13,0,-,3</sub> |  | 1.9<br><sub>-,5,1,-,1</sub> |  | 1.0<br><sub>-,4,1,-,0</sub> |  | 0.4<br><sub>-,3,0,-,1</sub> |  | 0.5 | 0.2 | 0.3 | 6.7 |
| Brooks Barnhizer | 52% | 9.9<br><sub>-,19,9,-,-</sub> | 3.0<br><sub>-,8,7,-,-</sub> |  | 2.3<br><sub>-,4,4,-,-</sub> |  | 0.7<br><sub>-,2,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |

</details>

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 34.5<br><sub>39,35,39,31,35</sub> | 20.8<br><sub>27,29,28,21,28</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 6.9<br><sub>9,4,9,5,6</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 4.8<br><sub>6,4,3,5,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>1,2,2,0,3</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.2 | 3.5 | 32.5 |
| Michael Porter Jr. | 91% | 33.9<br><sub>34,31,34,31,37</sub> | 20.1<br><sub>16,11,12,17,23</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 7.1<br><sub>4,6,11,2,7</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>5,2,4,0,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 3.0<br><sub>3,0,2,3,4</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.4 | 2.3 | 29.7 |
| Day'Ron Sharpe | 99% | 26.4<br><sub>26,26,31,20,29</sub> | 11.1<br><sub>17,6,11,7,19</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 9.0<br><sub>11,5,14,4,12</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>2,7,5,2,5</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 0.3<br><sub>0,0,1,0,1</sub> | 0.5<br><sub>o 29% · u 71%</sub> | 1.1 | 0.9 | 1.9 | 24.1 |
| Mikel Brown Jr. | 98% | 24.6<br><sub>24,29,23,25,26</sub> | 12.0<br><sub>18,17,6,21,9</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>1,5,2,2,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 3.6<br><sub>0,7,2,2,5</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>3,4,0,4,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.7 | 0.2 | 2.0 | 17.8 |
| Egor Demin | 98% | 23.6<br><sub>21,25,25,17,22</sub> | 10.9<br><sub>6,10,15,7,16</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>3,3,3,1,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.9<br><sub>2,4,4,1,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>0,2,0,1,4</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.7 | 0.3 | 1.7 | 16.4 |
| Noah Clowney | 99% | 22.8<br><sub>22,26,27,21,24</sub> | 9.0<br><sub>0,13,17,6,8</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>2,2,5,3,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>2,1,1,3,2</sub> |  | 1.3<br><sub>0,3,3,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.5 | 0.6 | 1.1 | 14.4 |
| Danny Wolf | 91% | 21.8<br><sub>26,25,19,22,24</sub> | 8.8<br><sub>20,11,5,5,3</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>5,5,0,2,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>2,4,1,3,1</sub> |  | 1.2<br><sub>4,3,1,1,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.4 | 0.5 | 1.3 | 15.7 |
| Keon Ellis | 96% | 19.1<br><sub>8,16,23,17,24</sub> | 5.3<br><sub>0,6,7,0,6</sub> |  | 1.9<br><sub>1,0,2,1,4</sub> |  | 1.4<br><sub>1,0,3,1,4</sub> |  | 0.8<br><sub>0,2,1,0,1</sub> |  | 0.8 | 0.5 | 0.6 | 8.6 |
| Grant Nelson | 91% | 15.4<br><sub>-,8,13,21,20</sub> | 4.1<br><sub>-,2,1,0,6</sub> |  | 3.4<br><sub>-,1,6,5,2</sub> |  | 1.6<br><sub>-,2,0,4,1</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.8 | 0.8 | 9.1 |
| Chaney Johnson | 64% | 10.2<br><sub>-,-,-,12,-</sub> | 3.3<br><sub>-,-,-,7,-</sub> |  | 1.7<br><sub>-,-,-,2,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,1,-</sub> |  | 0.3 | 0.3 | 0.5 | 5.6 |
| Ben Saraf | 52% | 9.3<br><sub>-,-,-,9,-</sub> | 3.8<br><sub>-,-,-,4,-</sub> |  | 1.1<br><sub>-,-,-,2,-</sub> |  | 1.4<br><sub>-,-,-,2,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.1 | 1.0 | 6.3 |
| Terance Mann | 63% | 9.2<br><sub>-,3,2,7,-</sub> | 2.6<br><sub>-,0,0,2,-</sub> |  | 1.2<br><sub>-,0,0,0,-</sub> |  | 0.8<br><sub>-,0,0,0,-</sub> |  | 0.2<br><sub>-,0,0,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.6 |
| Tyler Bilodeau | 3% | 8.4 | 3.4 |  | 1.5 |  | 0.8 |  | 0.2 |  | 0.2 | 0.2 | 0.4 | 5.8 |
| Josh Minott | 52% | 7.9<br><sub>-,2,-,9,-</sub> | 4.1<br><sub>-,0,-,3,-</sub> |  | 1.4<br><sub>-,0,-,1,-</sub> |  | 0.4<br><sub>-,0,-,0,-</sub> |  | 0.5<br><sub>-,0,-,1,-</sub> |  | 0.4 | 0.2 | 0.5 | 6.0 |
| Drake Powell | 58% | 7.1<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.6 |
| Joshua Jefferson | 80% | 6.2<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 1.0 |

</details>


### LAL @ HOU
<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic | 99% | 35.4<br><sub>37,36,33,39,36</sub> | 30.6<br><sub>29,25,28,31,38</sub> | 31.5 · –<br><sub>o 49% · u 51%</sub> | 6.3<br><sub>5,4,4,6,7</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 6.8<br><sub>7,8,8,8,6</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>2,2,3,1,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.7 | 0.5 | 4.0 | 43.7 |
| Austin Reaves | 98% | 33.6<br><sub>-,-,-,36,37</sub> | 20.2<br><sub>-,-,-,21,27</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>-,-,-,8,8</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>-,-,-,1,6</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>-,-,-,5,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.4 | 3.0 | 28.0 |
| Walker Kessler | 99% | 29.6<br><sub>31,30,36,35,35</sub> | 10.3<br><sub>10,15,10,10,11</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 9.8<br><sub>11,7,12,13,16</sub> | 9.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>1,2,0,4,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.1<br><sub>0,1,0,0,0</sub> |  | 0.8 | 1.7 | 1.5 | 21.8 |
| Quentin Grimes | 99% | 25.0<br><sub>35,35,30,26,24</sub> | 9.5<br><sub>20,13,9,9,7</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>7,5,3,0,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>4,7,8,1,0</sub> |  | 1.3<br><sub>4,1,1,2,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.7 | 0.3 | 1.3 | 14.1 |
| Jake LaRavia | 98% | 24.0<br><sub>30,24,37,34,26</sub> | 6.2<br><sub>4,6,15,10,5</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>6,3,10,3,6</sub> |  | 1.4<br><sub>2,0,1,0,2</sub> |  | 0.6<br><sub>0,1,1,2,1</sub> |  | 1.1 | 0.5 | 0.9 | 11.4 |
| Matisse Thybulle | 99% | 20.6<br><sub>21,27,27,21,23</sub> | 5.3<br><sub>2,14,14,0,3</sub> | 5.5 · –<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>1,1,4,2,2</sub> |  | 0.8<br><sub>3,1,0,2,0</sub> |  | 0.8<br><sub>0,4,2,0,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.8 | 0.7 | 0.7 | 8.2 |
| Ziaire Williams | 98% | 18.1<br><sub>18,28,19,16,20</sub> | 5.8<br><sub>7,5,9,0,5</sub> |  | 2.0<br><sub>2,0,4,2,4</sub> |  | 0.9<br><sub>0,1,0,3,0</sub> |  | 0.8<br><sub>1,1,2,0,1</sub> |  | 0.8 | 0.2 | 0.7 | 8.7 |
| Collin Sexton | 99% | 16.6<br><sub>20,18,23,15,15</sub> | 9.3<br><sub>12,10,12,12,6</sub> |  | 1.6<br><sub>0,1,2,4,2</sub> |  | 1.8<br><sub>1,4,4,0,1</sub> |  | 0.9<br><sub>1,0,2,1,0</sub> |  | 0.7 | 0.2 | 1.3 | 12.7 |
| Sandro Mamukelashvili | 99% | 15.8<br><sub>21,20,13,13,16</sub> | 5.8<br><sub>6,9,2,3,1</sub> |  | 3.2<br><sub>3,9,4,4,2</sub> |  | 1.0<br><sub>0,2,2,0,2</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.6 | 0.3 | 0.6 | 10.0 |
| Jarred Vanderbilt | 93% | 9.3<br><sub>12,10,12,6,9</sub> | 1.9<br><sub>0,4,1,0,0</sub> |  | 2.5<br><sub>5,4,2,1,1</sub> |  | 0.7<br><sub>3,2,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.2 | 0.4 | 5.1 |
| Arthur Kaluma | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Kevon Looney | 26% | 6.9<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.3 |
| Carson Cooper | 48% | 6.7<br><sub>2,-,-,-,-</sub> | 1.9<br><sub>2,-,-,-,-</sub> |  | 1.9<br><sub>1,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 4.2 |
| Cameron Carr | 52% | 6.2<br><sub>2,12,10,-,-</sub> | 2.8<br><sub>5,5,9,-,-</sub> |  | 0.8<br><sub>0,1,0,-,-</sub> |  | 0.3<br><sub>1,0,0,-,-</sub> |  | 0.2<br><sub>1,1,1,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.9 |
| Jaden Hardy | 36% | 6.2<br><sub>2,-,-,-,-</sub> | 3.4<br><sub>0,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>1,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 4.4 |
| Adou Thiero | 48% | 6.2<br><sub>6,-,-,-,-</sub> | 2.0<br><sub>0,-,-,-,-</sub> |  | 1.3<br><sub>1,-,-,-,-</sub> |  | 0.4<br><sub>1,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.8 |
| Chris Manon | 52% | 5.7<br><sub>-,-,-,-,-</sub> | 1.3<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 2.7 |

</details>

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant | 99% | 35.4<br><sub>32,35,33,33,25</sub> | 21.7<br><sub>21,16,32,20,16</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 5.5<br><sub>2,4,9,10,2</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 4.4<br><sub>3,4,4,2,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>4,0,4,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.8 | 3.1 | 31.6 |
| Amen Thompson | 91% | 34.6<br><sub>31,26,28,36,26</sub> | 16.5<br><sub>15,22,20,18,20</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>9,6,4,10,5</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>3,0,5,4,5</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 0.3<br><sub>0,0,1,0,0</sub> |  | 1.4 | 0.7 | 2.0 | 27.9 |
| Alperen Sengun | 96% | 34.2<br><sub>14,36,31,32,31</sub> | 20.6<br><sub>7,28,20,23,21</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 9.4<br><sub>7,11,8,11,7</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 6.6<br><sub>1,10,7,11,4</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 0.8<br><sub>1,1,1,3,0</sub> |  | 1.3 | 0.9 | 2.9 | 36.6 |
| Jabari Smith Jr. | 99% | 33.5<br><sub>26,32,28,32,27</sub> | 14.4<br><sub>17,21,13,13,17</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 6.3<br><sub>4,4,6,4,6</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>2,3,2,1,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>3,3,1,2,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.8 | 1.3 | 22.5 |
| Fred VanVleet | 91% | 32.4<br><sub>27,33,31,34,23</sub> | 13.5<br><sub>15,25,6,13,13</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>2,1,2,3,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 5.7<br><sub>6,9,4,6,3</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.4<br><sub>3,3,2,3,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.3 | 0.4 | 1.4 | 22.2 |
| Tari Eason | 99% | 22.7<br><sub>25,23,22,15,23</sub> | 9.2<br><sub>11,7,10,7,15</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 5.1<br><sub>4,6,4,2,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>3,1,4,0,4</sub> |  | 1.0<br><sub>1,1,2,1,3</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.1 | 0.5 | 1.1 | 15.7 |
| Marcus Smart | 80% | 20.2<br><sub>18,23,25,18,21</sub> | 6.2<br><sub>4,3,4,4,6</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>2,2,3,3,3</sub> |  | 2.4<br><sub>4,2,3,3,6</sub> |  | 0.8<br><sub>1,1,0,0,2</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.0 | 0.3 | 1.3 | 10.8 |
| Reed Sheppard | 96% | 17.9<br><sub>25,14,17,15,19</sub> | 8.0<br><sub>20,0,5,7,9</sub> |  | 1.6<br><sub>4,2,3,1,3</sub> |  | 2.3<br><sub>2,0,5,1,6</sub> |  | 1.4<br><sub>6,0,1,1,2</sub> |  | 1.0 | 0.4 | 0.9 | 11.9 |
| Steven Adams | 58% | 13.4<br><sub>16,12,16,16,-</sub> | 3.6<br><sub>4,2,4,6,-</sub> |  | 4.7<br><sub>5,2,6,7,-</sub> |  | 0.8<br><sub>2,2,0,1,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.4 | 0.4 | 0.7 | 9.1 |
| Bogdan Bogdanovic | 98% | 11.5<br><sub>11,5,9,10,13</sub> | 4.3<br><sub>1,0,2,5,2</sub> |  | 1.4<br><sub>3,1,1,0,3</sub> |  | 1.2<br><sub>0,0,2,1,2</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.3 | 0.1 | 0.5 | 6.8 |
| Clint Capela | 48% | 9.9<br><sub>-,-,-,-,8</sub> | 2.8<br><sub>-,-,-,-,2</sub> |  | 3.5<br><sub>-,-,-,-,3</sub> |  | 0.7<br><sub>-,-,-,-,2</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.6 | 0.5 | 7.0 |
| Oscar Tshiebwe | 80% | 7.8<br><sub>11,-,-,-,7</sub> | 3.0<br><sub>4,-,-,-,0</sub> |  | 3.2<br><sub>4,-,-,-,0</sub> |  | 0.5<br><sub>3,-,-,-,0</sub> |  | 0.0<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 6.7 |
| Bruce Thornton | 58% | 6.1<br><sub>1,-,-,-,6</sub> | 2.9<br><sub>0,-,-,-,6</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.4<br><sub>0,-,-,-,0</sub> |  | 0.3<br><sub>0,-,-,-,2</sub> |  | 0.2 | 0.1 | 0.3 | 3.6 |
| Jae'Sean Tate | 52% | 5.8<br><sub>1,-,-,-,4</sub> | 1.8<br><sub>0,-,-,-,2</sub> |  | 1.3<br><sub>0,-,-,-,0</sub> |  | 0.4<br><sub>1,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.2 | 3.5 |

</details>


### BOS @ DAL
Out: Sergio de Larrea (DAL), Dereck Lively II (DAL), Devin Carter (BOS), Paul George (BOS)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.2–108.0 | BOS 56% | 1.77 / 2.29 | DAL +2.5 | 218.5 | DAL +1.5 covers 47%; o218.5 49% |
| Expected (weighted by chance each plays) | 110.0–108.0 | BOS 56% | 1.78 / 2.28 | DAL +2.5 | 217.5 | DAL +1.5 covers 47%; o218.5 49% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Mitchell Robinson (BOS) | Questionable | 55% | 15.4 | 4.7 | 5.8 | 0.7 | 0.0 | 0.6 | 0.8 | 0.7 | 11.3 | small |
| Caleb Martin (DAL) | Doubtful | 20% | 18.2 | 5.2 | 3.1 | 1.8 | 0.6 | 0.7 | 0.2 | 0.7 | 10.1 | small |

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 35.8<br><sub>-,38,37,38,31</sub> | 28.2<br><sub>-,27,41,20,23</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 8.3<br><sub>-,10,6,9,7</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 7.0<br><sub>-,6,8,5,7</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>-,4,6,1,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.5 | 3.4 | 43.4 |
| Derrick White | 91% | 32.0<br><sub>-,32,30,31,27</sub> | 15.1<br><sub>-,14,6,13,14</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 4.1<br><sub>-,3,7,3,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 5.0<br><sub>-,5,5,0,5</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>-,2,2,2,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.8 | 1.6 | 24.2 |
| Payton Pritchard | 99% | 31.6<br><sub>34,28,28,35,27</sub> | 16.5<br><sub>9,5,14,10,9</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>6,1,4,3,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 5.2<br><sub>8,4,2,4,9</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>0,1,4,2,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.1 | 1.5 | 25.5 |
| Neemias Queta | 99% | 28.1<br><sub>30,30,25,33,21</sub> | 12.5<br><sub>15,6,21,11,12</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 9.8<br><sub>7,10,5,22,6</sub> | 8.5<br><sub>o 55% · u 45%</sub> | 2.4<br><sub>1,4,2,3,0</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.7 | 1.3 | 1.7 | 24.7 |
| Sam Hauser | 99% | 27.6<br><sub>31,22,22,25,27</sub> | 9.8<br><sub>14,3,4,8,8</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>6,1,3,2,5</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>2,2,1,0,1</sub> |  | 2.0<br><sub>4,1,1,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.6 | 0.2 | 0.3 | 15.5 |
| Baylor Scheierman | 99% | 20.1<br><sub>18,15,19,12,18</sub> | 6.5<br><sub>4,3,8,3,10</sub> |  | 3.9<br><sub>3,4,4,3,2</sub> |  | 1.6<br><sub>1,1,1,0,1</sub> |  | 1.0<br><sub>0,1,2,1,2</sub> |  | 0.8 | 0.1 | 0.6 | 11.9 |
| Luka Garza | 99% | 17.5<br><sub>17,17,18,15,15</sub> | 7.5<br><sub>5,10,7,4,6</sub> |  | 4.0<br><sub>5,5,4,2,0</sub> |  | 1.4<br><sub>1,0,0,0,0</sub> |  | 0.8<br><sub>0,0,1,0,2</sub> |  | 0.5 | 0.4 | 0.7 | 12.8 |
| Hugo Gonzalez | 98% | 16.4<br><sub>17,22,9,16,17</sub> | 4.7<br><sub>5,6,0,9,0</sub> |  | 3.4<br><sub>4,2,5,3,0</sub> |  | 0.7<br><sub>1,0,0,1,1</sub> |  | 0.5<br><sub>1,2,0,1,0</sub> |  | 0.6 | 0.3 | 0.6 | 8.8 |
| Chris Cenac Jr. | 67% | 13.0<br><sub>12,5,6,-,12</sub> | 4.5<br><sub>2,0,0,-,0</sub> |  | 3.7<br><sub>3,2,2,-,5</sub> |  | 0.7<br><sub>0,0,1,-,2</sub> |  | 0.4<br><sub>0,0,0,-,0</sub> |  | 0.4 | 0.2 | 0.8 | 8.9 |
| Jordan Walsh | 64% | 12.6<br><sub>8,9,5,-,-</sub> | 3.7<br><sub>1,2,0,-,-</sub> |  | 2.5<br><sub>4,0,2,-,-</sub> |  | 0.6<br><sub>0,0,1,-,-</sub> |  | 0.4<br><sub>0,0,0,-,-</sub> |  | 0.6 | 0.3 | 0.4 | 6.8 |
| Mike Conley | 52% | 12.6<br><sub>18,16,-,-,7</sub> | 4.5<br><sub>19,6,-,-,6</sub> |  | 1.5<br><sub>4,2,-,-,1</sub> |  | 1.9<br><sub>2,4,-,-,0</sub> |  | 0.6<br><sub>4,2,-,-,2</sub> |  | 0.6 | 0.1 | 0.6 | 7.9 |
| Ron Harper Jr. | 80% | 12.0<br><sub>13,6,8,6,12</sub> | 4.7<br><sub>3,5,2,0,5</sub> |  | 1.5<br><sub>0,1,0,1,1</sub> |  | 0.7<br><sub>1,0,0,0,0</sub> |  | 0.6<br><sub>1,1,0,0,0</sub> |  | 0.5 | 0.2 | 0.4 | 6.9 |
| Amari Williams | 23% | 7.3<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.6 | 4.8 |

</details>

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg | 99% | 35.6<br><sub>34,36,31,31,42</sub> | 22.4<br><sub>33,22,28,24,34</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 7.1<br><sub>5,6,3,6,7</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 6.5<br><sub>9,8,4,12,8</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>3,3,3,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.3 | 0.9 | 2.8 | 35.9 |
| Kyrie Irving | 99% | 34.2<br><sub>29,35,27,34,-</sub> | 19.8<br><sub>17,25,16,11,-</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>6,6,1,5,-</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>5,4,8,6,-</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>1,3,4,1,-</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.4 | 1.8 | 28.7 |
| P.J. Washington | 99% | 30.0<br><sub>25,-,-,25,25</sub> | 12.5<br><sub>21,-,-,14,7</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 6.7<br><sub>5,-,-,6,6</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>2,-,-,0,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.6<br><sub>5,-,-,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.8 | 1.5 | 20.6 |
| Naji Marshall | 97% | 26.2<br><sub>27,14,25,22,31</sub> | 11.4<br><sub>12,4,6,14,14</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>5,3,0,1,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 3.1<br><sub>2,1,4,2,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>2,0,1,1,2</sub> |  | 1.0 | 0.1 | 1.4 | 18.1 |
| Zaccharie Risacher | 98% | 25.4<br><sub>18,29,28,21,31</sub> | 9.6<br><sub>3,11,15,12,10</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 5.4<br><sub>3,7,8,6,6</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.2<br><sub>0,1,2,1,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.0<br><sub>1,1,0,1,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.7 | 0.7 | 1.1 | 16.1 |
| Daniel Gafford | 92% | 24.2<br><sub>24,31,28,27,21</sub> | 9.4<br><sub>6,10,10,13,8</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 6.7<br><sub>6,10,4,6,8</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>2,3,4,3,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.3 | 1.2 | 17.7 |
| Morez Johnson Jr. | 99% | 19.4<br><sub>15,17,20,19,26</sub> | 6.3<br><sub>3,9,7,9,4</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>1,7,6,10,4</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>1,2,2,1,4</sub> |  | 0.4<br><sub>0,1,1,1,0</sub> |  | 0.4 | 0.1 | 1.1 | 12.1 |
| Walter Clayton Jr. | 98% | 17.9<br><sub>27,25,21,14,18</sub> | 6.6<br><sub>8,16,9,5,9</sub> |  | 2.4<br><sub>2,5,0,2,0</sub> |  | 2.7<br><sub>7,1,3,2,3</sub> |  | 0.9<br><sub>2,2,2,1,1</sub> |  | 0.5 | 0.1 | 1.2 | 11.7 |
| Max Christie | 99% | 16.3<br><sub>8,24,16,4,20</sub> | 5.7<br><sub>5,13,3,2,16</sub> |  | 2.0<br><sub>1,4,2,1,3</sub> |  | 0.9<br><sub>2,0,0,0,2</sub> |  | 0.8<br><sub>1,3,1,0,2</sub> |  | 0.4 | 0.2 | 0.7 | 8.6 |
| Santi Aldama | 98% | 13.9<br><sub>6,9,16,10,12</sub> | 5.6<br><sub>0,0,9,3,6</sub> |  | 3.3<br><sub>0,1,4,1,3</sub> |  | 1.0<br><sub>0,0,1,0,2</sub> |  | 0.6<br><sub>0,0,1,1,0</sub> |  | 0.3 | 0.3 | 0.7 | 9.9 |
| Marcus Sasser | 43% | 9.1<br><sub>4,-,-,-,-</sub> | 2.9<br><sub>0,-,-,-,-</sub> |  | 0.8<br><sub>2,-,-,-,-</sub> |  | 1.0<br><sub>1,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.7 |
| Moussa Cisse | 52% | 6.1<br><sub>4,-,-,2,-</sub> | 1.9<br><sub>0,-,-,0,-</sub> |  | 2.1<br><sub>1,-,-,0,-</sub> |  | 0.1<br><sub>0,-,-,0,-</sub> |  | 0.0<br><sub>0,-,-,0,-</sub> |  | 0.2 | 0.4 | 0.3 | 4.1 |
| Jett Howard | 47% | 5.8<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.2 | 3.2 |

</details>


### SAS @ MIL
Out: Kasparas Jakucionis (MIL), Kam Jones (MIL), Cormac Ryan (MIL), Myles Turner (MIL), Dylan Harper (SAS), Tobias Harris (SAS), Victor Wembanyama (SAS)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 115.7–107.5 | SAS 72% | 1.38 / 3.62 | MIL +8.5 | 223.5 | MIL +8.5 covers 51%; o227.5 41% |
| Expected (weighted by chance each plays) | 116.8–108.2 | SAS 73% | 1.36 / 3.77 | MIL +8.5 | 225.5 | MIL +8.5 covers 49%; o227.5 45% |
| if Keldon Johnson plays | 116.3–107.1 | SAS 75% | 1.34 / 3.96 | MIL +9.5 | 223.5 | MIL +8.5 covers 48%; o227.5 41% |
| if Jaime Jaquez Jr. plays | 116.9–109.3 | SAS 71% | 1.41 / 3.44 | MIL +7.5 | 226.5 | MIL +8.5 covers 52%; o227.5 47% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keldon Johnson (SAS) | Questionable | 55% | 27.1 | 13.3 | 6.3 | 2.6 | 1.0 | 0.8 | 0.2 | 1.3 | 22.3 | full tables below |
| Jaime Jaquez Jr. (MIL) | Questionable | 55% | 29.3 | 14.7 | 5.0 | 3.8 | 1.4 | 0.7 | 0.3 | 1.7 | 23.4 | full tables below |

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle | 99% | 33.4<br><sub>29,37,34,36,31</sub> | 24.1<br><sub>19,28,20,26,17</sub> | 22.5 · –<br><sub>o 51% · u 49%</sub> | 6.0<br><sub>3,8,6,4,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 7.9<br><sub>6,11,9,9,9</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>5,4,2,4,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.3 | 3.0 | 38.0 |
| Julian Champagnie | 99% | 32.8<br><sub>25,30,37,31,30</sub> | 16.5<br><sub>9,22,11,7,14</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 6.3<br><sub>3,7,4,4,10</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>3,3,1,3,0</sub> |  | 3.0<br><sub>3,6,1,1,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.5 | 1.0 | 25.1 |
| Devin Vassell | 99% | 32.7<br><sub>26,34,38,35,23</sub> | 17.3<br><sub>10,16,18,5,8</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>3,6,3,5,2</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>2,2,1,3,3</sub> |  | 2.4<br><sub>2,4,3,1,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.3 | 0.4 | 1.0 | 25.5 |
| De'Aaron Fox | 99% | 30.9<br><sub>26,-,-,30,26</sub> | 17.9<br><sub>5,-,-,12,2</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>2,-,-,5,0</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 6.3<br><sub>10,-,-,2,3</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.3<br><sub>0,-,-,0,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.3 | 0.3 | 2.3 | 28.5 |
| Carter Bryant | 98% | 27.6<br><sub>20,12,14,14,25</sub> | 10.7<br><sub>8,0,2,3,9</sub> |  | 5.7<br><sub>3,3,6,3,8</sub> |  | 2.1<br><sub>0,2,1,0,3</sub> |  | 1.8<br><sub>2,0,0,1,3</sub> |  | 0.7 | 0.6 | 1.0 | 18.5 |
| Harrison Barnes | 97% | 22.1<br><sub>21,26,15,3,5</sub> | 9.2<br><sub>3,9,5,0,6</sub> |  | 2.8<br><sub>5,2,0,0,0</sub> |  | 1.5<br><sub>2,2,1,0,1</sub> |  | 1.4<br><sub>0,1,1,0,2</sub> |  | 0.6 | 0.1 | 0.6 | 13.5 |
| Luke Kornet | 99% | 19.3<br><sub>10,29,13,13,11</sub> | 5.8<br><sub>0,18,4,4,0</sub> | 9.5 · –<br><sub>o 43% · u 57%</sub> | 5.8<br><sub>3,11,5,2,1</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>0,3,3,1,3</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.7 | 0.5 | 13.7 |
| Jordan McLaughlin | 71% | 18.8<br><sub>18,14,15,-,5</sub> | 6.9<br><sub>0,6,4,-,0</sub> |  | 2.9<br><sub>3,2,2,-,1</sub> |  | 2.8<br><sub>2,0,0,-,2</sub> |  | 0.7<br><sub>0,0,0,-,0</sub> |  | 1.2 | 0.2 | 0.8 | 12.6 |
| Ja'Kobi Gillespie | 67% | 14.6<br><sub>-,15,7,-,-</sub> | 5.4<br><sub>-,3,0,-,-</sub> |  | 1.9<br><sub>-,2,1,-,-</sub> |  | 1.2<br><sub>-,4,0,-,-</sub> |  | 0.7<br><sub>-,1,0,-,-</sub> |  | 0.6 | 0.1 | 0.4 | 8.6 |
| Tarris Reed Jr. | 58% | 14.2<br><sub>6,15,-,-,6</sub> | 5.2<br><sub>0,7,-,-,0</sub> |  | 5.8<br><sub>4,7,-,-,1</sub> |  | 0.9<br><sub>0,1,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.4 | 0.6 | 0.8 | 11.9 |
| Maliq Brown | 88% | 12.4<br><sub>-,1,-,-,-</sub> | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 2.1<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.3 | 0.5 | 3.3 |
| David Jones Garcia | 52% | 11.8<br><sub>4,2,-,-,-</sub> | 5.2<br><sub>0,2,-,-,-</sub> |  | 2.1<br><sub>1,0,-,-,-</sub> |  | 1.5<br><sub>0,0,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.7 | 0.1 | 0.6 | 8.9 |

</details>

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro | 99% | 34.7<br><sub>40,37,37,35,-</sub> | 21.9<br><sub>50,32,28,20,-</sub> |  | 4.9<br><sub>11,6,2,3,-</sub> |  | 5.4<br><sub>7,8,5,4,-</sub> |  | 2.6<br><sub>7,4,3,2,-</sub> |  | 0.9 | 0.3 | 2.7 | 32.2 |
| Brayden Burries | 99% | 32.4<br><sub>26,29,22,28,37</sub> | 15.5<br><sub>26,14,3,23,20</sub> |  | 7.2<br><sub>8,10,3,6,7</sub> |  | 3.9<br><sub>4,4,3,1,5</sub> |  | 1.6<br><sub>2,1,0,2,1</sub> |  | 1.1 | 0.3 | 2.1 | 26.6 |
| Ryan Rollins | 99% | 32.2<br><sub>28,22,19,30,38</sub> | 15.8<br><sub>8,6,2,12,28</sub> |  | 5.0<br><sub>6,1,3,4,4</sub> |  | 5.7<br><sub>1,3,3,6,6</sub> |  | 2.3<br><sub>0,0,0,2,7</sub> |  | 1.4 | 0.4 | 2.7 | 26.6 |
| Kyle Kuzma | 99% | 31.3<br><sub>33,32,31,30,-</sub> | 14.1<br><sub>12,18,13,11,-</sub> |  | 5.1<br><sub>5,5,3,3,-</sub> |  | 3.1<br><sub>1,3,2,3,-</sub> |  | 1.8<br><sub>2,2,3,3,-</sub> |  | 0.8 | 0.5 | 1.8 | 22.4 |
| Kel'el Ware | 98% | 26.5<br><sub>22,23,22,20,31</sub> | 12.2<br><sub>6,9,13,7,30</sub> |  | 8.6<br><sub>8,3,14,7,13</sub> |  | 1.5<br><sub>3,0,2,2,1</sub> |  | 1.2<br><sub>0,1,1,1,2</sub> |  | 0.7 | 1.2 | 1.5 | 22.3 |
| Pete Nance | 97% | 24.0<br><sub>-,-,-,9,28</sub> | 6.8<br><sub>-,-,-,0,9</sub> |  | 3.7<br><sub>-,-,-,0,4</sub> |  | 1.7<br><sub>-,-,-,0,3</sub> |  | 0.9<br><sub>-,-,-,0,1</sub> |  | 0.6 | 0.4 | 0.8 | 12.2 |
| Nate Ament | 98% | 22.7<br><sub>14,25,21,13,20</sub> | 7.9<br><sub>2,7,8,0,2</sub> |  | 4.0<br><sub>1,4,3,4,7</sub> |  | 1.1<br><sub>0,1,0,1,1</sub> |  | 0.9<br><sub>0,0,2,0,0</sub> |  | 0.5 | 0.4 | 1.1 | 13.0 |
| Ousmane Dieng | 58% | 21.5<br><sub>-,-,-,-,28</sub> | 7.1<br><sub>-,-,-,-,13</sub> |  | 3.6<br><sub>-,-,-,-,9</sub> |  | 2.7<br><sub>-,-,-,-,9</sub> |  | 0.9<br><sub>-,-,-,-,3</sub> |  | 0.6 | 0.3 | 1.1 | 13.4 |
| AJ Green | 83% | 19.2<br><sub>12,-,5,5,24</sub> | 6.3<br><sub>9,-,0,0,5</sub> |  | 1.9<br><sub>0,-,0,1,2</sub> |  | 1.3<br><sub>0,-,0,0,3</sub> |  | 1.2<br><sub>3,-,0,0,1</sub> |  | 0.3 | 0.1 | 0.6 | 9.5 |
| Gary Trent Jr. | 58% | 17.9<br><sub>-,5,-,-,20</sub> | 6.8<br><sub>-,0,-,-,4</sub> |  | 1.3<br><sub>-,0,-,-,2</sub> |  | 0.9<br><sub>-,0,-,-,1</sub> |  | 1.1<br><sub>-,0,-,-,0</sub> |  | 0.7 | 0.1 | 0.6 | 9.0 |
| Jericho Sims | 38% | 13.6<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.6 | 7.3 |
| Caris LeVert | 58% | 11.3<br><sub>5,8,12,6,-</sub> | 3.6<br><sub>0,0,2,2,-</sub> |  | 1.6<br><sub>1,0,1,1,-</sub> |  | 1.3<br><sub>0,0,2,0,-</sub> |  | 0.3<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.3 | 0.5 | 6.5 |

</details>

<details><summary>if Keldon Johnson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro (MIL) | 99% | 34.8<br><sub>40,37,37,35,-</sub> | 21.9<br><sub>50,32,28,20,-</sub> |  | 4.9<br><sub>11,6,2,3,-</sub> |  | 5.4<br><sub>7,8,5,4,-</sub> |  | 2.6<br><sub>7,4,3,2,-</sub> |  | 0.9 | 0.3 | 2.6 | 32.2 |
| Brayden Burries (MIL) | 99% | 32.5<br><sub>26,29,22,28,37</sub> | 15.4<br><sub>26,14,3,23,20</sub> |  | 7.2<br><sub>8,10,3,6,7</sub> |  | 3.9<br><sub>4,4,3,1,5</sub> |  | 1.6<br><sub>2,1,0,2,1</sub> |  | 1.1 | 0.3 | 2.1 | 26.5 |
| Ryan Rollins (MIL) | 99% | 32.1<br><sub>28,22,19,30,38</sub> | 15.8<br><sub>8,6,2,12,28</sub> |  | 5.1<br><sub>6,1,3,4,4</sub> |  | 5.7<br><sub>1,3,3,6,6</sub> |  | 2.3<br><sub>0,0,0,2,7</sub> |  | 1.4 | 0.4 | 2.7 | 26.6 |
| Kyle Kuzma (MIL) | 99% | 31.4<br><sub>33,32,31,30,-</sub> | 14.1<br><sub>12,18,13,11,-</sub> |  | 5.2<br><sub>5,5,3,3,-</sub> |  | 3.1<br><sub>1,3,2,3,-</sub> |  | 1.8<br><sub>2,2,3,3,-</sub> |  | 0.8 | 0.5 | 1.8 | 22.4 |
| Kel'el Ware (MIL) | 98% | 26.5<br><sub>22,23,22,20,31</sub> | 12.2<br><sub>6,9,13,7,30</sub> |  | 8.6<br><sub>8,3,14,7,13</sub> |  | 1.5<br><sub>3,0,2,2,1</sub> |  | 1.2<br><sub>0,1,1,1,2</sub> |  | 0.7 | 1.2 | 1.5 | 22.2 |
| Pete Nance (MIL) | 97% | 24.0<br><sub>-,-,-,9,28</sub> | 6.8<br><sub>-,-,-,0,9</sub> |  | 3.7<br><sub>-,-,-,0,4</sub> |  | 1.7<br><sub>-,-,-,0,3</sub> |  | 0.9<br><sub>-,-,-,0,1</sub> |  | 0.6 | 0.4 | 0.8 | 12.2 |
| Nate Ament (MIL) | 98% | 22.6<br><sub>14,25,21,13,20</sub> | 7.9<br><sub>2,7,8,0,2</sub> |  | 3.9<br><sub>1,4,3,4,7</sub> |  | 1.1<br><sub>0,1,0,1,1</sub> |  | 0.9<br><sub>0,0,2,0,0</sub> |  | 0.5 | 0.4 | 1.1 | 12.9 |
| Ousmane Dieng (MIL) | 58% | 21.5<br><sub>-,-,-,-,28</sub> | 7.1<br><sub>-,-,-,-,13</sub> |  | 3.6<br><sub>-,-,-,-,9</sub> |  | 2.7<br><sub>-,-,-,-,9</sub> |  | 0.9<br><sub>-,-,-,-,3</sub> |  | 0.6 | 0.3 | 1.1 | 13.4 |
| AJ Green (MIL) | 83% | 19.2<br><sub>12,-,5,5,24</sub> | 6.3<br><sub>9,-,0,0,5</sub> |  | 1.9<br><sub>0,-,0,1,2</sub> |  | 1.3<br><sub>0,-,0,0,3</sub> |  | 1.2<br><sub>3,-,0,0,1</sub> |  | 0.3 | 0.1 | 0.7 | 9.5 |
| Gary Trent Jr. (MIL) | 58% | 18.0<br><sub>-,5,-,-,20</sub> | 6.9<br><sub>-,0,-,-,4</sub> |  | 1.3<br><sub>-,0,-,-,2</sub> |  | 0.9<br><sub>-,0,-,-,1</sub> |  | 1.1<br><sub>-,0,-,-,0</sub> |  | 0.7 | 0.1 | 0.6 | 9.1 |
| Jericho Sims (MIL) | 38% | 13.6<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.7 | 7.4 |
| Caris LeVert (MIL) | 58% | 11.4<br><sub>5,8,12,6,-</sub> | 3.6<br><sub>0,0,2,2,-</sub> |  | 1.6<br><sub>1,0,1,1,-</sub> |  | 1.3<br><sub>0,0,2,0,-</sub> |  | 0.3<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.3 | 0.5 | 6.5 |
| Stephon Castle (SAS) | 99% | 32.5<br><sub>29,37,34,36,31</sub> | 23.2<br><sub>19,28,20,26,17</sub> | 22.5 · –<br><sub>o 51% · u 49%</sub> | 5.8<br><sub>3,8,6,4,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 7.6<br><sub>6,11,9,9,9</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>5,4,2,4,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.3 | 2.8 | 36.6 |
| Devin Vassell (SAS) | 99% | 32.0<br><sub>26,34,38,35,23</sub> | 15.9<br><sub>10,16,18,5,8</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>3,6,3,5,2</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>2,2,1,3,3</sub> |  | 2.2<br><sub>2,4,3,1,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.4 | 0.5 | 1.0 | 23.5 |
| Julian Champagnie (SAS) | 99% | 31.4<br><sub>25,30,37,31,30</sub> | 14.4<br><sub>9,22,11,7,14</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 6.0<br><sub>3,7,4,4,10</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>3,3,1,3,0</sub> |  | 2.7<br><sub>3,6,1,1,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.5 | 0.9 | 22.5 |
| De'Aaron Fox (SAS) | 99% | 30.3<br><sub>26,-,-,30,26</sub> | 16.7<br><sub>5,-,-,12,2</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>2,-,-,5,0</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 6.1<br><sub>10,-,-,2,3</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.3<br><sub>0,-,-,0,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.3 | 0.3 | 2.2 | 26.8 |
| Keldon Johnson (SAS) | 100% | 27.1<br><sub>23,26,33,19,21</sub> | 13.3<br><sub>10,12,3,3,9</sub> |  | 6.3<br><sub>4,4,12,4,2</sub> |  | 2.6<br><sub>4,5,2,0,1</sub> |  | 1.0<br><sub>2,0,0,1,1</sub> |  | 0.8 | 0.2 | 1.3 | 22.3 |
| Carter Bryant (SAS) | 98% | 22.6<br><sub>20,12,14,14,25</sub> | 9.2<br><sub>8,0,2,3,9</sub> |  | 4.7<br><sub>3,3,6,3,8</sub> |  | 1.7<br><sub>0,2,1,0,3</sub> |  | 1.5<br><sub>2,0,0,1,3</sub> |  | 0.6 | 0.5 | 0.8 | 15.5 |
| Harrison Barnes (SAS) | 97% | 18.4<br><sub>21,26,15,3,5</sub> | 7.6<br><sub>3,9,5,0,6</sub> |  | 2.4<br><sub>5,2,0,0,0</sub> |  | 1.3<br><sub>2,2,1,0,1</sub> |  | 1.1<br><sub>0,1,1,0,2</sub> |  | 0.4 | 0.1 | 0.5 | 11.2 |
| Luke Kornet (SAS) | 99% | 17.0<br><sub>10,29,13,13,11</sub> | 5.0<br><sub>0,18,4,4,0</sub> | 9.5 · –<br><sub>o 43% · u 57%</sub> | 5.2<br><sub>3,11,5,2,1</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>0,3,3,1,3</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.7 | 0.4 | 12.0 |
| Jordan McLaughlin (SAS) | 71% | 15.6<br><sub>18,14,15,-,5</sub> | 5.4<br><sub>0,6,4,-,0</sub> |  | 2.4<br><sub>3,2,2,-,1</sub> |  | 2.3<br><sub>2,0,0,-,2</sub> |  | 0.5<br><sub>0,0,0,-,0</sub> |  | 1.1 | 0.1 | 0.6 | 10.1 |
| Ja'Kobi Gillespie (SAS) | 67% | 11.8<br><sub>-,15,7,-,-</sub> | 4.4<br><sub>-,3,0,-,-</sub> |  | 1.5<br><sub>-,2,1,-,-</sub> |  | 1.0<br><sub>-,4,0,-,-</sub> |  | 0.5<br><sub>-,1,0,-,-</sub> |  | 0.5 | 0.1 | 0.3 | 6.9 |
| Tarris Reed Jr. (SAS) | 58% | 10.9<br><sub>6,15,-,-,6</sub> | 3.9<br><sub>0,7,-,-,0</sub> |  | 4.3<br><sub>4,7,-,-,1</sub> |  | 0.6<br><sub>0,1,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.4 | 0.5 | 0.7 | 8.8 |
| Maliq Brown (SAS) | 88% | 8.7<br><sub>-,1,-,-,-</sub> | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 1.3<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 2.2 |
| David Jones Garcia (SAS) | 52% | 8.0<br><sub>4,2,-,-,-</sub> | 3.5<br><sub>0,2,-,-,-</sub> |  | 1.4<br><sub>1,0,-,-,-</sub> |  | 1.0<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 6.0 |

</details>

<details><summary>if Jaime Jaquez Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro (MIL) | 99% | 33.7<br><sub>40,37,37,35,-</sub> | 21.3<br><sub>50,32,28,20,-</sub> |  | 4.7<br><sub>11,6,2,3,-</sub> |  | 5.0<br><sub>7,8,5,4,-</sub> |  | 2.6<br><sub>7,4,3,2,-</sub> |  | 0.9 | 0.3 | 2.6 | 31.0 |
| Brayden Burries (MIL) | 99% | 29.5<br><sub>26,29,22,28,37</sub> | 13.9<br><sub>26,14,3,23,20</sub> |  | 6.6<br><sub>8,10,3,6,7</sub> |  | 3.4<br><sub>4,4,3,1,5</sub> |  | 1.4<br><sub>2,1,0,2,1</sub> |  | 1.0 | 0.3 | 1.8 | 23.9 |
| Jaime Jaquez Jr. (MIL) | 100% | 29.3<br><sub>25,25,35,35,-</sub> | 14.7<br><sub>9,3,21,16,-</sub> |  | 5.0<br><sub>0,4,5,11,-</sub> |  | 3.8<br><sub>1,2,4,3,-</sub> |  | 1.4<br><sub>1,1,1,1,-</sub> |  | 0.7 | 0.3 | 1.7 | 23.4 |
| Kyle Kuzma (MIL) | 99% | 29.2<br><sub>33,32,31,30,-</sub> | 12.6<br><sub>12,18,13,11,-</sub> |  | 4.6<br><sub>5,5,3,3,-</sub> |  | 2.8<br><sub>1,3,2,3,-</sub> |  | 1.6<br><sub>2,2,3,3,-</sub> |  | 0.7 | 0.5 | 1.6 | 19.9 |
| Ryan Rollins (MIL) | 99% | 28.8<br><sub>28,22,19,30,38</sub> | 13.9<br><sub>8,6,2,12,28</sub> |  | 4.5<br><sub>6,1,3,4,4</sub> |  | 4.9<br><sub>1,3,3,6,6</sub> |  | 2.0<br><sub>0,0,0,2,7</sub> |  | 1.2 | 0.4 | 2.4 | 23.3 |
| Kel'el Ware (MIL) | 98% | 24.1<br><sub>22,23,22,20,31</sub> | 11.3<br><sub>6,9,13,7,30</sub> |  | 7.7<br><sub>8,3,14,7,13</sub> |  | 1.4<br><sub>3,0,2,2,1</sub> |  | 1.0<br><sub>0,1,1,1,2</sub> |  | 0.7 | 1.1 | 1.3 | 20.4 |
| Pete Nance (MIL) | 97% | 20.0<br><sub>-,-,-,9,28</sub> | 5.5<br><sub>-,-,-,0,9</sub> |  | 3.0<br><sub>-,-,-,0,4</sub> |  | 1.4<br><sub>-,-,-,0,3</sub> |  | 0.7<br><sub>-,-,-,0,1</sub> |  | 0.4 | 0.3 | 0.7 | 10.0 |
| Nate Ament (MIL) | 98% | 18.6<br><sub>14,25,21,13,20</sub> | 6.3<br><sub>2,7,8,0,2</sub> |  | 3.2<br><sub>1,4,3,4,7</sub> |  | 1.0<br><sub>0,1,0,1,1</sub> |  | 0.7<br><sub>0,0,2,0,0</sub> |  | 0.4 | 0.3 | 0.8 | 10.5 |
| Ousmane Dieng (MIL) | 58% | 16.2<br><sub>-,-,-,-,28</sub> | 5.2<br><sub>-,-,-,-,13</sub> |  | 2.7<br><sub>-,-,-,-,9</sub> |  | 2.0<br><sub>-,-,-,-,9</sub> |  | 0.6<br><sub>-,-,-,-,3</sub> |  | 0.4 | 0.2 | 0.8 | 9.9 |
| AJ Green (MIL) | 83% | 15.7<br><sub>12,-,5,5,24</sub> | 5.4<br><sub>9,-,0,0,5</sub> |  | 1.5<br><sub>0,-,0,1,2</sub> |  | 1.1<br><sub>0,-,0,0,3</sub> |  | 0.9<br><sub>3,-,0,0,1</sub> |  | 0.3 | 0.1 | 0.5 | 8.0 |
| Gary Trent Jr. (MIL) | 58% | 15.1<br><sub>-,5,-,-,20</sub> | 5.7<br><sub>-,0,-,-,4</sub> |  | 1.0<br><sub>-,0,-,-,2</sub> |  | 0.8<br><sub>-,0,-,-,1</sub> |  | 0.9<br><sub>-,0,-,-,0</sub> |  | 0.5 | 0.1 | 0.5 | 7.6 |
| Jericho Sims (MIL) | 38% | 10.2<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.5 |
| Caris LeVert (MIL) | 58% | 8.9<br><sub>5,8,12,6,-</sub> | 2.8<br><sub>0,0,2,2,-</sub> |  | 1.2<br><sub>1,0,1,1,-</sub> |  | 1.0<br><sub>0,0,2,0,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.0 |
| Stephon Castle (SAS) | 99% | 33.4<br><sub>29,37,34,36,31</sub> | 24.2<br><sub>19,28,20,26,17</sub> | 22.5 · –<br><sub>o 51% · u 49%</sub> | 6.0<br><sub>3,8,6,4,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 7.9<br><sub>6,11,9,9,9</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>5,4,2,4,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.3 | 3.0 | 38.1 |
| Julian Champagnie (SAS) | 99% | 32.8<br><sub>25,30,37,31,30</sub> | 16.5<br><sub>9,22,11,7,14</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 6.4<br><sub>3,7,4,4,10</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>3,3,1,3,0</sub> |  | 3.0<br><sub>3,6,1,1,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.5 | 1.0 | 25.2 |
| Devin Vassell (SAS) | 99% | 32.8<br><sub>26,34,38,35,23</sub> | 17.4<br><sub>10,16,18,5,8</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>3,6,3,5,2</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>2,2,1,3,3</sub> |  | 2.4<br><sub>2,4,3,1,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.4 | 0.4 | 1.1 | 25.6 |
| De'Aaron Fox (SAS) | 99% | 30.8<br><sub>26,-,-,30,26</sub> | 18.0<br><sub>5,-,-,12,2</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>2,-,-,5,0</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 6.2<br><sub>10,-,-,2,3</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.3<br><sub>0,-,-,0,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.3 | 0.3 | 2.4 | 28.5 |
| Carter Bryant (SAS) | 98% | 27.6<br><sub>20,12,14,14,25</sub> | 10.8<br><sub>8,0,2,3,9</sub> |  | 5.8<br><sub>3,3,6,3,8</sub> |  | 2.1<br><sub>0,2,1,0,3</sub> |  | 1.8<br><sub>2,0,0,1,3</sub> |  | 0.7 | 0.6 | 1.0 | 18.6 |
| Harrison Barnes (SAS) | 97% | 22.2<br><sub>21,26,15,3,5</sub> | 9.2<br><sub>3,9,5,0,6</sub> |  | 2.8<br><sub>5,2,0,0,0</sub> |  | 1.5<br><sub>2,2,1,0,1</sub> |  | 1.4<br><sub>0,1,1,0,2</sub> |  | 0.6 | 0.2 | 0.6 | 13.6 |
| Luke Kornet (SAS) | 99% | 19.3<br><sub>10,29,13,13,11</sub> | 5.8<br><sub>0,18,4,4,0</sub> | 9.5 · –<br><sub>o 43% · u 57%</sub> | 5.8<br><sub>3,11,5,2,1</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>0,3,3,1,3</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.7 | 0.5 | 13.7 |
| Jordan McLaughlin (SAS) | 71% | 18.7<br><sub>18,14,15,-,5</sub> | 6.8<br><sub>0,6,4,-,0</sub> |  | 2.9<br><sub>3,2,2,-,1</sub> |  | 2.8<br><sub>2,0,0,-,2</sub> |  | 0.7<br><sub>0,0,0,-,0</sub> |  | 1.2 | 0.2 | 0.8 | 12.5 |
| Ja'Kobi Gillespie (SAS) | 67% | 14.5<br><sub>-,15,7,-,-</sub> | 5.5<br><sub>-,3,0,-,-</sub> |  | 1.9<br><sub>-,2,1,-,-</sub> |  | 1.2<br><sub>-,4,0,-,-</sub> |  | 0.7<br><sub>-,1,0,-,-</sub> |  | 0.6 | 0.1 | 0.4 | 8.6 |
| Tarris Reed Jr. (SAS) | 58% | 14.4<br><sub>6,15,-,-,6</sub> | 5.4<br><sub>0,7,-,-,0</sub> |  | 5.8<br><sub>4,7,-,-,1</sub> |  | 0.9<br><sub>0,1,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.5 | 0.6 | 0.8 | 12.1 |
| Maliq Brown (SAS) | 88% | 12.5<br><sub>-,1,-,-,-</sub> | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 2.1<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.3 | 0.5 | 3.3 |
| David Jones Garcia (SAS) | 52% | 11.7<br><sub>4,2,-,-,-</sub> | 5.2<br><sub>0,2,-,-,-</sub> |  | 2.1<br><sub>1,0,-,-,-</sub> |  | 1.5<br><sub>0,0,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.7 | 0.1 | 0.6 | 8.8 |

</details>


### NOP @ SAC
Out: Ben Simmons (SAC), Bennedict Mathurin (NOP), Dejounte Murray (NOP)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 114.2–114.4 | NOP 49% | 2.03 / 1.97 | SAC +0.5 | 228.5 | SAC +2.5 covers 57%; o228.5 50% |
| Expected (weighted by chance each plays) | 115.1–115.0 | NOP 50% | 2.00 / 2.00 | SAC +0.5 | 229.5 | SAC +2.5 covers 56%; o228.5 53% |
| if Zach LaVine plays | 114.0–115.9 | NOP 45% | 2.23 / 1.81 | SAC -2.5 | 229.5 | SAC +2.5 covers 61%; o228.5 53% |
| if Zion Williamson plays | 115.8–114.4 | NOP 54% | 1.86 / 2.17 | SAC +1.5 | 230.5 | SAC +2.5 covers 52%; o228.5 54% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zach LaVine (SAC) | Day-To-Day | 70% | 30.3 | 18.5 | 3.1 | 2.7 | 2.4 | 0.8 | 0.4 | 2.1 | 24.4 | full tables below |
| Zion Williamson (NOP) | Day-To-Day | 70% | 30.3 | 21.0 | 5.4 | 3.3 | 0.2 | 1.3 | 0.5 | 2.1 | 29.8 | full tables below |
| Julian Reese (NOP) | Day-To-Day | 70% | 6.3 | 1.9 | 1.3 | 0.4 | 0.0 | 0.3 | 0.3 | 0.3 | 3.5 | small |

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trey Murphy III | 98% | 33.3<br><sub>29,-,35,34,35</sub> | 19.1<br><sub>17,-,9,25,30</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>4,-,9,2,5</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 3.4<br><sub>1,-,2,0,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.8<br><sub>3,-,1,3,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.4 | 1.5 | 27.4 |
| Jeremiah Fears | 99% | 32.4<br><sub>38,34,40,28,37</sub> | 18.9<br><sub>22,29,7,11,11</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>7,5,7,1,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 6.0<br><sub>5,4,11,4,5</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>3,2,0,0,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.6 | 0.4 | 2.9 | 29.4 |
| Saddiq Bey | 99% | 32.0<br><sub>37,32,40,25,31</sub> | 17.3<br><sub>21,2,21,8,6</sub> |  | 4.9<br><sub>6,5,4,6,7</sub> |  | 3.0<br><sub>3,2,3,3,5</sub> |  | 2.1<br><sub>4,0,2,0,0</sub> |  | 0.9 | 0.2 | 1.0 | 25.3 |
| Herbert Jones | 99% | 27.8<br><sub>33,25,21,34,32</sub> | 8.4<br><sub>14,2,7,7,2</sub> | 8.5 · –<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>2,4,3,6,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.6<br><sub>3,2,4,3,2</sub> |  | 1.2<br><sub>4,0,1,1,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.5 | 0.4 | 1.2 | 14.2 |
| Derik Queen | 99% | 25.0<br><sub>18,35,21,16,31</sub> | 13.7<br><sub>11,15,11,11,22</sub> |  | 7.4<br><sub>7,15,9,8,12</sub> |  | 2.9<br><sub>3,0,2,2,1</sub> |  | 0.5<br><sub>0,0,0,0,2</sub> |  | 1.1 | 0.9 | 2.2 | 24.0 |
| Jordan Poole | 91% | 24.2<br><sub>13,31,27,23,24</sub> | 14.8<br><sub>6,25,28,16,23</sub> |  | 2.1<br><sub>0,3,0,5,1</sub> |  | 3.2<br><sub>1,2,3,2,0</sub> |  | 2.4<br><sub>2,3,6,3,3</sub> |  | 0.8 | 0.3 | 1.5 | 20.1 |
| Trendon Watford | 88% | 19.6<br><sub>-,-,-,18,24</sub> | 7.0<br><sub>-,-,-,0,10</sub> |  | 3.7<br><sub>-,-,-,6,3</sub> |  | 2.0<br><sub>-,-,-,3,1</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.4 | 1.3 | 12.8 |
| Yves Missi | 98% | 19.2<br><sub>23,35,22,31,12</sub> | 5.5<br><sub>4,9,4,2,2</sub> | 6.5 · –<br><sub>o 42% · u 58%</sub> | 6.5<br><sub>7,13,8,12,5</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 1.2<br><sub>0,1,0,4,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.2 | 0.8 | 13.2 |
| Karlo Matkovic | 84% | 13.8<br><sub>8,15,13,-,4</sub> | 4.8<br><sub>0,3,5,-,0</sub> |  | 3.0<br><sub>2,3,4,-,0</sub> |  | 0.8<br><sub>0,0,1,-,0</sub> |  | 0.5<br><sub>0,1,1,-,0</sub> |  | 0.5 | 0.5 | 0.6 | 8.5 |
| Bryce McGowens | 67% | 13.7<br><sub>-,-,6,-,11</sub> | 5.1<br><sub>-,-,2,-,3</sub> |  | 1.7<br><sub>-,-,1,-,3</sub> |  | 0.9<br><sub>-,-,1,-,1</sub> |  | 0.4<br><sub>-,-,0,-,0</sub> |  | 0.6 | 0.2 | 0.4 | 7.7 |
| Jaron Pierre Jr. | 72% | 12.4<br><sub>4,25,-,-,-</sub> | 5.3<br><sub>3,6,-,-,-</sub> |  | 1.8<br><sub>2,5,-,-,-</sub> |  | 0.9<br><sub>0,0,-,-,-</sub> |  | 0.7<br><sub>1,2,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 8.0 |
| DeAndre Jordan | 30% | 10.1<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 3.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.5 | 0.5 | 7.6 |
| AJ Johnson | 38% | 7.2<br><sub>-,8,-,-,-</sub> | 2.5<br><sub>-,0,-,-,-</sub> |  | 0.9<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.9 |
| Malik Dia | 48% | 6.8<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.4 |

</details>

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 37.5<br><sub>36,40,33,37,38</sub> | 27.0<br><sub>18,21,12,22,31</sub> | 24.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>1,6,1,4,6</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.6<br><sub>12,8,4,9,5</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>2,2,0,3,2</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.3 | 4.0 | 38.3 |
| De'Andre Hunter | 91% | 34.3<br><sub>37,41,38,39,30</sub> | 16.2<br><sub>30,20,15,15,4</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 5.1<br><sub>6,6,7,7,3</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>2,2,8,3,1</sub> |  | 2.1<br><sub>5,2,1,3,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.8 | 0.3 | 1.6 | 23.8 |
| Domantas Sabonis | 99% | 33.2<br><sub>38,32,30,37,31</sub> | 16.9<br><sub>19,15,20,27,14</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 13.8<br><sub>16,17,12,10,19</sub> | 12.5<br><sub>o 53% · u 47%</sub> | 5.9<br><sub>1,4,8,6,3</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 0.3<br><sub>1,0,0,1,0</sub> |  | 0.8 | 0.3 | 2.8 | 36.6 |
| Keegan Murray | 98% | 32.4<br><sub>40,40,39,42,18</sub> | 13.0<br><sub>13,15,14,18,2</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 5.3<br><sub>7,12,2,4,2</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>4,0,1,2,0</sub> |  | 1.5<br><sub>2,0,2,2,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.9 | 1.1 | 1.1 | 20.1 |
| Malik Monk | 99% | 20.9<br><sub>12,10,16,13,27</sub> | 11.7<br><sub>2,3,15,5,15</sub> |  | 1.8<br><sub>0,0,3,0,3</sub> |  | 3.8<br><sub>3,1,4,4,1</sub> |  | 1.6<br><sub>0,0,4,0,3</sub> |  | 0.7 | 0.4 | 1.7 | 17.4 |
| Emanuel Sharp | 99% | 20.6<br><sub>10,16,13,25,28</sub> | 6.6<br><sub>3,3,0,9,9</sub> |  | 1.8<br><sub>0,0,1,2,2</sub> |  | 1.3<br><sub>1,0,2,3,2</sub> |  | 1.1<br><sub>1,1,0,3,2</sub> |  | 0.8 | 0.2 | 0.8 | 9.7 |
| Maxime Raynaud | 3% | 20.4 | 10.8 |  | 5.7 |  | 1.2 |  | 0.5 |  | 0.5 | 0.6 | 1.2 | 17.7 |
| Precious Achiuwa | 99% | 20.3<br><sub>-,22,10,17,20</sub> | 9.6<br><sub>-,5,9,11,18</sub> |  | 5.5<br><sub>-,7,3,4,4</sub> |  | 1.2<br><sub>-,1,0,2,1</sub> |  | 0.3<br><sub>-,0,0,1,1</sub> |  | 0.8 | 0.8 | 0.9 | 16.4 |
| Leaky Black | 93% | 17.1<br><sub>19,4,13,20,19</sub> | 4.0<br><sub>0,2,3,3,0</sub> |  | 3.1<br><sub>3,0,3,4,5</sub> |  | 1.2<br><sub>1,0,3,2,1</sub> |  | 0.5<br><sub>0,0,1,1,0</sub> |  | 0.8 | 0.5 | 0.5 | 8.4 |
| Dylan Cardwell | 98% | 14.4<br><sub>10,6,11,9,16</sub> | 4.2<br><sub>0,0,0,0,2</sub> |  | 5.2<br><sub>4,1,7,3,4</sub> |  | 1.0<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.2 | 0.8 | 10.4 |
| Gabe Vincent | 71% | 12.4<br><sub>-,-,3,-,13</sub> | 3.8<br><sub>-,-,0,-,3</sub> |  | 1.2<br><sub>-,-,0,-,1</sub> |  | 1.0<br><sub>-,-,0,-,0</sub> |  | 0.5<br><sub>-,-,0,-,1</sub> |  | 0.5 | 0.1 | 0.4 | 6.0 |
| Daeqwon Plowden | 52% | 9.2<br><sub>-,-,1,-,-</sub> | 3.9<br><sub>-,-,1,-,-</sub> |  | 1.0<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 5.4 |
| Jonathan Mogbo | 52% | 9.0<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.1 |
| Sean Pedulla | 16% | 8.5<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 5.9 |
| Alex Karaban | 52% | 7.5<br><sub>-,-,1,2,-</sub> | 1.4<br><sub>-,-,0,0,-</sub> |  | 1.3<br><sub>-,-,0,1,-</sub> |  | 0.4<br><sub>-,-,0,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.0 |
| Mason Plumlee | 30% | 6.8<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 5.0 |

</details>

<details><summary>if Zion Williamson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trey Murphy III (NOP) | 98% | 31.3<br><sub>29,-,35,34,35</sub> | 16.8<br><sub>17,-,9,25,30</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>4,-,9,2,5</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 3.2<br><sub>1,-,2,0,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>3,-,1,3,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.3 | 0.4 | 1.3 | 24.5 |
| Jeremiah Fears (NOP) | 99% | 30.3<br><sub>38,34,40,28,37</sub> | 16.1<br><sub>22,29,7,11,11</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>7,5,7,1,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 5.6<br><sub>5,4,11,4,5</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>3,2,0,0,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.6 | 0.4 | 2.6 | 26.1 |
| Zion Williamson (NOP) | 100% | 30.3<br><sub>37,-,40,31,-</sub> | 21.0<br><sub>22,-,25,25,-</sub> | 22.5 · – | 5.4<br><sub>6,-,4,7,-</sub> | 5.5 | 3.3<br><sub>7,-,0,5,-</sub> | 2.5 | 0.2<br><sub>0,-,0,0,-</sub> |  | 1.3 | 0.5 | 2.1 | 29.8 |
| Saddiq Bey (NOP) | 99% | 29.6<br><sub>37,32,40,25,31</sub> | 14.9<br><sub>21,2,21,8,6</sub> |  | 4.6<br><sub>6,5,4,6,7</sub> |  | 2.7<br><sub>3,2,3,3,5</sub> |  | 2.0<br><sub>4,0,2,0,0</sub> |  | 0.9 | 0.2 | 0.9 | 22.2 |
| Herbert Jones (NOP) | 99% | 24.9<br><sub>33,25,21,34,32</sub> | 7.2<br><sub>14,2,7,7,2</sub> | 8.5 · –<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>2,4,3,6,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>3,2,4,3,2</sub> |  | 1.0<br><sub>4,0,1,1,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.4 | 0.4 | 1.1 | 12.2 |
| Jordan Poole (NOP) | 91% | 21.8<br><sub>13,31,27,23,24</sub> | 12.6<br><sub>6,25,28,16,23</sub> |  | 2.0<br><sub>0,3,0,5,1</sub> |  | 3.0<br><sub>1,2,3,2,0</sub> |  | 2.1<br><sub>2,3,6,3,3</sub> |  | 0.8 | 0.3 | 1.4 | 17.5 |
| Derik Queen (NOP) | 99% | 21.8<br><sub>18,35,21,16,31</sub> | 11.5<br><sub>11,15,11,11,22</sub> |  | 6.7<br><sub>7,15,9,8,12</sub> |  | 2.4<br><sub>3,0,2,2,1</sub> |  | 0.5<br><sub>0,0,0,0,2</sub> |  | 1.0 | 0.8 | 2.0 | 20.7 |
| Yves Missi (NOP) | 98% | 17.5<br><sub>23,35,22,31,12</sub> | 5.3<br><sub>4,9,4,2,2</sub> | 6.5 · –<br><sub>o 42% · u 58%</sub> | 6.0<br><sub>7,13,8,12,5</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 1.1<br><sub>0,1,0,4,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.1 | 0.7 | 12.4 |
| Trendon Watford (NOP) | 88% | 16.6<br><sub>-,-,-,18,24</sub> | 5.9<br><sub>-,-,-,0,10</sub> |  | 3.3<br><sub>-,-,-,6,3</sub> |  | 1.8<br><sub>-,-,-,3,1</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.4 | 1.1 | 11.0 |
| Bryce McGowens (NOP) | 67% | 10.0<br><sub>-,-,6,-,11</sub> | 3.8<br><sub>-,-,2,-,3</sub> |  | 1.2<br><sub>-,-,1,-,3</sub> |  | 0.7<br><sub>-,-,1,-,1</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.4 | 0.2 | 0.3 | 5.7 |
| Karlo Matkovic (NOP) | 84% | 9.9<br><sub>8,15,13,-,4</sub> | 3.3<br><sub>0,3,5,-,0</sub> |  | 2.2<br><sub>2,3,4,-,0</sub> |  | 0.6<br><sub>0,0,1,-,0</sub> |  | 0.3<br><sub>0,1,1,-,0</sub> |  | 0.3 | 0.4 | 0.5 | 6.1 |
| DeAndre Jordan (NOP) | 30% | 8.3<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 3.3<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.4 | 6.4 |
| Jaron Pierre Jr. (NOP) | 72% | 7.9<br><sub>4,25,-,-,-</sub> | 3.5<br><sub>3,6,-,-,-</sub> |  | 1.2<br><sub>2,5,-,-,-</sub> |  | 0.6<br><sub>0,0,-,-,-</sub> |  | 0.4<br><sub>1,2,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.2 |
| Malik Dia (NOP) | 48% | 6.3<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.3 |
| AJ Johnson (NOP) | 38% | 6.3<br><sub>-,8,-,-,-</sub> | 2.2<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.5 |
| Darius Acuff Jr. (SAC) | 99% | 37.5<br><sub>36,40,33,37,38</sub> | 27.0<br><sub>18,21,12,22,31</sub> | 24.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>1,6,1,4,6</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.6<br><sub>12,8,4,9,5</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>2,2,0,3,2</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.3 | 4.0 | 38.3 |
| De'Andre Hunter (SAC) | 91% | 34.3<br><sub>37,41,38,39,30</sub> | 16.2<br><sub>30,20,15,15,4</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 5.1<br><sub>6,6,7,7,3</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>2,2,8,3,1</sub> |  | 2.1<br><sub>5,2,1,3,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.8 | 0.2 | 1.6 | 23.7 |
| Domantas Sabonis (SAC) | 99% | 33.2<br><sub>38,32,30,37,31</sub> | 16.9<br><sub>19,15,20,27,14</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 13.7<br><sub>16,17,12,10,19</sub> | 12.5<br><sub>o 53% · u 47%</sub> | 5.9<br><sub>1,4,8,6,3</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 0.3<br><sub>1,0,0,1,0</sub> |  | 0.8 | 0.3 | 2.8 | 36.5 |
| Keegan Murray (SAC) | 98% | 32.3<br><sub>40,40,39,42,18</sub> | 12.8<br><sub>13,15,14,18,2</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 5.3<br><sub>7,12,2,4,2</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>4,0,1,2,0</sub> |  | 1.5<br><sub>2,0,2,2,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.9 | 1.1 | 1.1 | 19.9 |
| Malik Monk (SAC) | 99% | 21.0<br><sub>12,10,16,13,27</sub> | 11.7<br><sub>2,3,15,5,15</sub> |  | 1.8<br><sub>0,0,3,0,3</sub> |  | 3.8<br><sub>3,1,4,4,1</sub> |  | 1.7<br><sub>0,0,4,0,3</sub> |  | 0.6 | 0.4 | 1.7 | 17.4 |
| Maxime Raynaud (SAC) | 3% | 20.9 | 11.4 |  | 6.0 |  | 1.3 |  | 0.5 |  | 0.5 | 0.6 | 1.3 | 18.6 |
| Emanuel Sharp (SAC) | 99% | 20.7<br><sub>10,16,13,25,28</sub> | 6.6<br><sub>3,3,0,9,9</sub> |  | 1.8<br><sub>0,0,1,2,2</sub> |  | 1.3<br><sub>1,0,2,3,2</sub> |  | 1.1<br><sub>1,1,0,3,2</sub> |  | 0.8 | 0.2 | 0.8 | 9.7 |
| Precious Achiuwa (SAC) | 99% | 20.3<br><sub>-,22,10,17,20</sub> | 9.6<br><sub>-,5,9,11,18</sub> |  | 5.5<br><sub>-,7,3,4,4</sub> |  | 1.2<br><sub>-,1,0,2,1</sub> |  | 0.3<br><sub>-,0,0,1,1</sub> |  | 0.8 | 0.8 | 0.9 | 16.3 |
| Leaky Black (SAC) | 93% | 17.2<br><sub>19,4,13,20,19</sub> | 4.1<br><sub>0,2,3,3,0</sub> |  | 3.1<br><sub>3,0,3,4,5</sub> |  | 1.2<br><sub>1,0,3,2,1</sub> |  | 0.5<br><sub>0,0,1,1,0</sub> |  | 0.9 | 0.5 | 0.5 | 8.4 |
| Dylan Cardwell (SAC) | 98% | 14.4<br><sub>10,6,11,9,16</sub> | 4.2<br><sub>0,0,0,0,2</sub> |  | 5.2<br><sub>4,1,7,3,4</sub> |  | 1.0<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.2 | 0.8 | 10.4 |
| Gabe Vincent (SAC) | 71% | 12.5<br><sub>-,-,3,-,13</sub> | 3.8<br><sub>-,-,0,-,3</sub> |  | 1.2<br><sub>-,-,0,-,1</sub> |  | 1.0<br><sub>-,-,0,-,0</sub> |  | 0.5<br><sub>-,-,0,-,1</sub> |  | 0.5 | 0.1 | 0.4 | 6.1 |
| Jonathan Mogbo (SAC) | 52% | 9.1<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.2 |
| Daeqwon Plowden (SAC) | 52% | 9.1<br><sub>-,-,1,-,-</sub> | 3.9<br><sub>-,-,1,-,-</sub> |  | 1.0<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 5.3 |
| Sean Pedulla (SAC) | 16% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Alex Karaban (SAC) | 52% | 7.4<br><sub>-,-,1,2,-</sub> | 1.4<br><sub>-,-,0,0,-</sub> |  | 1.3<br><sub>-,-,0,1,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.0 |
| Mason Plumlee (SAC) | 30% | 6.8<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 5.0 |

</details>

<details><summary>if Zach LaVine plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trey Murphy III (NOP) | 98% | 33.3<br><sub>29,-,35,34,35</sub> | 19.2<br><sub>17,-,9,25,30</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>4,-,9,2,5</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 3.4<br><sub>1,-,2,0,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.8<br><sub>3,-,1,3,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.4 | 1.5 | 27.5 |
| Jeremiah Fears (NOP) | 99% | 32.4<br><sub>38,34,40,28,37</sub> | 18.8<br><sub>22,29,7,11,11</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>7,5,7,1,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 6.0<br><sub>5,4,11,4,5</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 1.5<br><sub>3,2,0,0,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.6 | 0.4 | 2.9 | 29.3 |
| Saddiq Bey (NOP) | 99% | 32.0<br><sub>37,32,40,25,31</sub> | 17.1<br><sub>21,2,21,8,6</sub> |  | 4.9<br><sub>6,5,4,6,7</sub> |  | 3.0<br><sub>3,2,3,3,5</sub> |  | 2.1<br><sub>4,0,2,0,0</sub> |  | 0.9 | 0.2 | 1.0 | 25.0 |
| Herbert Jones (NOP) | 99% | 27.8<br><sub>33,25,21,34,32</sub> | 8.5<br><sub>14,2,7,7,2</sub> | 8.5 · –<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>2,4,3,6,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.6<br><sub>3,2,4,3,2</sub> |  | 1.2<br><sub>4,0,1,1,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.5 | 0.4 | 1.3 | 14.2 |
| Derik Queen (NOP) | 99% | 25.1<br><sub>18,35,21,16,31</sub> | 13.8<br><sub>11,15,11,11,22</sub> |  | 7.5<br><sub>7,15,9,8,12</sub> |  | 2.9<br><sub>3,0,2,2,1</sub> |  | 0.5<br><sub>0,0,0,0,2</sub> |  | 1.1 | 0.9 | 2.2 | 24.1 |
| Jordan Poole (NOP) | 91% | 24.1<br><sub>13,31,27,23,24</sub> | 14.7<br><sub>6,25,28,16,23</sub> |  | 2.1<br><sub>0,3,0,5,1</sub> |  | 3.2<br><sub>1,2,3,2,0</sub> |  | 2.4<br><sub>2,3,6,3,3</sub> |  | 0.8 | 0.3 | 1.5 | 20.0 |
| Trendon Watford (NOP) | 88% | 19.4<br><sub>-,-,-,18,24</sub> | 7.0<br><sub>-,-,-,0,10</sub> |  | 3.7<br><sub>-,-,-,6,3</sub> |  | 2.0<br><sub>-,-,-,3,1</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.7 | 0.4 | 1.2 | 12.8 |
| Yves Missi (NOP) | 98% | 19.2<br><sub>23,35,22,31,12</sub> | 5.5<br><sub>4,9,4,2,2</sub> | 6.5 · –<br><sub>o 42% · u 58%</sub> | 6.5<br><sub>7,13,8,12,5</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 1.2<br><sub>0,1,0,4,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.2 | 0.8 | 13.2 |
| Karlo Matkovic (NOP) | 84% | 13.8<br><sub>8,15,13,-,4</sub> | 4.8<br><sub>0,3,5,-,0</sub> |  | 3.0<br><sub>2,3,4,-,0</sub> |  | 0.8<br><sub>0,0,1,-,0</sub> |  | 0.5<br><sub>0,1,1,-,0</sub> |  | 0.5 | 0.6 | 0.6 | 8.6 |
| Bryce McGowens (NOP) | 67% | 13.8<br><sub>-,-,6,-,11</sub> | 5.1<br><sub>-,-,2,-,3</sub> |  | 1.7<br><sub>-,-,1,-,3</sub> |  | 0.9<br><sub>-,-,1,-,1</sub> |  | 0.4<br><sub>-,-,0,-,0</sub> |  | 0.7 | 0.2 | 0.4 | 7.8 |
| Jaron Pierre Jr. (NOP) | 72% | 12.4<br><sub>4,25,-,-,-</sub> | 5.4<br><sub>3,6,-,-,-</sub> |  | 1.8<br><sub>2,5,-,-,-</sub> |  | 0.9<br><sub>0,0,-,-,-</sub> |  | 0.7<br><sub>1,2,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 8.1 |
| DeAndre Jordan (NOP) | 30% | 10.0<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 3.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.4 | 0.5 | 7.5 |
| AJ Johnson (NOP) | 38% | 7.2<br><sub>-,8,-,-,-</sub> | 2.5<br><sub>-,0,-,-,-</sub> |  | 0.9<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.9 |
| Malik Dia (NOP) | 48% | 6.7<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.4 |
| Darius Acuff Jr. (SAC) | 99% | 34.9<br><sub>36,40,33,37,38</sub> | 23.9<br><sub>18,21,12,22,31</sub> | 24.5 · –<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>1,6,1,4,6</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.3<br><sub>12,8,4,9,5</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>2,2,0,3,2</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.3 | 3.6 | 34.5 |
| De'Andre Hunter (SAC) | 91% | 30.9<br><sub>37,41,38,39,30</sub> | 14.1<br><sub>30,20,15,15,4</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>6,6,7,7,3</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>2,2,8,3,1</sub> |  | 1.7<br><sub>5,2,1,3,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.2 | 1.4 | 20.9 |
| Zach LaVine (SAC) | 100% | 30.3<br><sub>39,30,30,-,-</sub> | 18.5<br><sub>19,13,18,-,-</sub> | 18.5 · – | 3.1<br><sub>7,3,6,-,-</sub> | 3.5 | 2.7<br><sub>4,0,2,-,-</sub> | 2.5 | 2.4<br><sub>2,2,2,-,-</sub> | 2.5 | 0.8 | 0.4 | 2.1 | 24.4 |
| Domantas Sabonis (SAC) | 99% | 30.1<br><sub>38,32,30,37,31</sub> | 15.2<br><sub>19,15,20,27,14</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 12.4<br><sub>16,17,12,10,19</sub> | 12.5<br><sub>o 53% · u 47%</sub> | 5.5<br><sub>1,4,8,6,3</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 0.3<br><sub>1,0,0,1,0</sub> |  | 0.7 | 0.3 | 2.5 | 33.1 |
| Keegan Murray (SAC) | 98% | 29.0<br><sub>40,40,39,42,18</sub> | 11.1<br><sub>13,15,14,18,2</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 4.8<br><sub>7,12,2,4,2</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>4,0,1,2,0</sub> |  | 1.3<br><sub>2,0,2,2,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.8 | 1.1 | 1.0 | 17.5 |
| Maxime Raynaud (SAC) | 3% | 19.6 | 10.6 |  | 5.2 |  | 1.2 |  | 0.4 |  | 0.5 | 0.6 | 1.2 | 17.0 |
| Precious Achiuwa (SAC) | 99% | 18.6<br><sub>-,22,10,17,20</sub> | 8.5<br><sub>-,5,9,11,18</sub> |  | 5.0<br><sub>-,7,3,4,4</sub> |  | 1.1<br><sub>-,1,0,2,1</sub> |  | 0.3<br><sub>-,0,0,1,1</sub> |  | 0.8 | 0.7 | 0.9 | 14.6 |
| Malik Monk (SAC) | 99% | 16.9<br><sub>12,10,16,13,27</sub> | 9.2<br><sub>2,3,15,5,15</sub> |  | 1.4<br><sub>0,0,3,0,3</sub> |  | 3.1<br><sub>3,1,4,4,1</sub> |  | 1.2<br><sub>0,0,4,0,3</sub> |  | 0.5 | 0.3 | 1.4 | 13.8 |
| Emanuel Sharp (SAC) | 99% | 16.4<br><sub>10,16,13,25,28</sub> | 5.3<br><sub>3,3,0,9,9</sub> |  | 1.4<br><sub>0,0,1,2,2</sub> |  | 1.0<br><sub>1,0,2,3,2</sub> |  | 0.8<br><sub>1,1,0,3,2</sub> |  | 0.7 | 0.2 | 0.7 | 7.8 |
| Leaky Black (SAC) | 93% | 15.3<br><sub>19,4,13,20,19</sub> | 3.8<br><sub>0,2,3,3,0</sub> |  | 2.8<br><sub>3,0,3,4,5</sub> |  | 1.1<br><sub>1,0,3,2,1</sub> |  | 0.4<br><sub>0,0,1,1,0</sub> |  | 0.8 | 0.4 | 0.4 | 7.7 |
| Dylan Cardwell (SAC) | 98% | 13.0<br><sub>10,6,11,9,16</sub> | 3.8<br><sub>0,0,0,0,2</sub> |  | 4.8<br><sub>4,1,7,3,4</sub> |  | 0.9<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.1 | 0.7 | 9.4 |
| Gabe Vincent (SAC) | 71% | 9.0<br><sub>-,-,3,-,13</sub> | 2.8<br><sub>-,-,0,-,3</sub> |  | 0.9<br><sub>-,-,0,-,1</sub> |  | 0.8<br><sub>-,-,0,-,0</sub> |  | 0.3<br><sub>-,-,0,-,1</sub> |  | 0.4 | 0.1 | 0.3 | 4.5 |
| Sean Pedulla (SAC) | 16% | 8.5<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Jonathan Mogbo (SAC) | 52% | 7.0<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.0 |
| Daeqwon Plowden (SAC) | 52% | 7.0<br><sub>-,-,1,-,-</sub> | 3.2<br><sub>-,-,1,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.4 |
| Mason Plumlee (SAC) | 30% | 6.4<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 4.9 |
| Alex Karaban (SAC) | 52% | 6.0<br><sub>-,-,1,2,-</sub> | 1.2<br><sub>-,-,0,0,-</sub> |  | 1.1<br><sub>-,-,0,1,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.5 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-11-30/`._
