# NBA model · Sat 19 Dec 2026 (US date)

Updated **Sun 20 Dec, 12:08 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-19/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Santi Aldama PTS over 11.5 (12+) | CHI @ DAL | draftkings | 2.18 | 1.91 | 1.77 | 56.4% | 51.0% | 52.3% | +14.0% | +23.0% | 2.0% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Santi Aldama REB over 9.5 (10+) | CHI @ DAL | draftkings | 17.40 | 13.68 | 7.35 | 13.6% | 5.4% | 7.3% | +27.3% | +136.8% | 0.4% |
| Santi Aldama PRA over 29.5 (30+) | CHI @ DAL | draftkings | 12.40 | 10.62 | 6.44 | 15.5% | 7.5% | 9.4% | +16.8% | +92.4% | 0.4% |
| Santi Aldama PR over 24.5 (25+) | CHI @ DAL | draftkings | 8.00 | 7.08 | 4.55 | 22.0% | 11.7% | 14.1% | +12.9% | +76.0% | 0.5% |
| Santi Aldama PR over 29.5 (30+) | CHI @ DAL | draftkings | 18.00 | 16.13 | 10.57 | 9.5% | 5.2% | 6.2% | +11.6% | +70.3% | 0.2% |
| Daniel Gafford REB over 13.5 (14+) | CHI @ DAL | draftkings | 16.20 | 14.86 | 10.15 | 9.8% | 5.8% | 6.7% | +9.1% | +59.6% | 0.1% |
| Daniel Gafford REB over 11.5 (12+) | CHI @ DAL | draftkings | 7.50 | 6.93 | 4.81 | 20.8% | 12.5% | 14.4% | +8.2% | +56.1% | 0.3% |
| Santi Aldama PRA over 34.5 (35+) | CHI @ DAL | draftkings | 24.00 | 22.22 | 15.51 | 6.5% | 3.9% | 4.5% | +7.9% | +54.7% | 0.1% |
| Cooper Flagg PTS over 49.5 (50+) | CHI @ DAL | draftkings | 28.00 | 26.11 | 18.42 | 5.4% | 3.3% | 3.8% | +7.3% | +52.0% | 0.1% |
| Josh Giddey AST over 13.5 (14+) | CHI @ DAL | draftkings | 12.80 | 11.93 | 8.42 | 11.9% | 7.3% | 8.4% | +7.3% | +52.0% | 0.1% |
| Josh Giddey AST over 15.5 (16+) | CHI @ DAL | draftkings | 27.00 | 25.51 | 18.46 | 5.4% | 3.5% | 3.9% | +5.9% | +46.3% | 0.1% |
| Santi Aldama PA over 19.5 (20+) | CHI @ DAL | draftkings | 6.00 | 5.67 | 4.12 | 24.3% | 15.6% | 17.6% | +5.8% | +45.6% | 0.3% |
| Santi Aldama PA over 24.5 (25+) | CHI @ DAL | draftkings | 15.20 | 14.41 | 10.54 | 9.5% | 6.2% | 6.9% | +5.4% | +44.2% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Santi Aldama REB over 5.5 (6+) | CHI @ DAL | draftkings | 2.75 | 2.54 | 1.75 | 57.0% | 34.0% | 39.4% | +8.4% | +56.9% | 1.2% |
| Santi Aldama PR over 19.5 (20+) | CHI @ DAL | draftkings | 3.35 | 3.12 | 2.21 | 45.3% | 27.9% | 32.0% | +7.2% | +51.8% | 0.8% |
| Santi Aldama PRA over 19.5 (20+) | CHI @ DAL | draftkings | 2.49 | 2.35 | 1.71 | 58.5% | 37.5% | 42.5% | +5.8% | +45.7% | 1.0% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| CHI @ DAL | Sun 20 Dec 12:00 | 114.3–117.2 | CHI 42% | 2.39 / 1.72 | DAL -3.5 | 231.5 | DAL -5.5 covers 43%; o227.5 58% |
| LAL @ DEN | Sun 20 Dec 13:00 | 115.5–119.4 | LAL 39% | 2.53 / 1.65 | DEN -4.5 | 234.5 | DEN -7.5 covers 40%; o232.5 55% |

### CHI @ DAL
Out: Sergio de Larrea (DAL), Kyrie Irving (DAL), Dereck Lively II (DAL), P.J. Washington (DAL), Tobe Awaka (CHI), Noa Essengue (CHI), Jaylin Sellers (CHI), Jalen Smith (CHI), Caleb Wilson (CHI)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Santi Aldama PTS over 11.5 (12+) | CHI @ DAL | draftkings | 2.18 | 1.91 | 1.77 | 56.4% | 51.0% | 52.3% | +14.0% | +23.0% | 2.0% |
| Isaac Okoro PTS over 8.5 (9+) | CHI @ DAL | ladbrokes_au | 1.87 | 1.83 | 1.60 | 62.5% | 52.4% | 54.8% | +2.4% | +16.9% | 0.7% |
| Daniel Gafford PTS over 14.5 (15+) | CHI @ DAL | draftkings | 2.20 | 2.19 | 2.18 | 45.8% | 45.7% | 45.7% | +0.6% | +0.7% | 0.1% |
| Daniel Gafford REB over 7.5 (8+) | CHI @ DAL | draftkings | 1.98 | 1.98 | 1.65 | 60.6% | 47.5% | 50.6% | +0.2% | +19.9% | 0.1% |

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Norman Powell | 99% | 31.6<br><sub>26,-,34,25,31</sub> | 21.6<br><sub>14,-,34,14,24</sub> | 20.5 · 20.5<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>1,-,3,2,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>2,-,2,2,1</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 2.6<br><sub>1,-,5,2,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.2 | 2.2 | 27.3 |
| Josh Giddey | 99% | 31.2<br><sub>32,26,30,26,33</sub> | 13.8<br><sub>18,9,14,9,13</sub> | 12.5 · 12.5<br><sub>o 49% · u 51%</sub> | 7.6<br><sub>8,3,8,10,10</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 9.0<br><sub>4,11,7,6,10</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>3,1,2,1,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.6 | 2.9 | 30.4 |
| Isaac Okoro | 99% | 30.3<br><sub>34,28,27,26,35</sub> | 10.7<br><sub>9,18,12,15,14</sub> | 8.5 · 9.5<br><sub>o 55% · u 45%</sub> | 3.5<br><sub>3,7,4,2,1</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 2.3<br><sub>2,2,2,1,5</sub> |  | 1.3<br><sub>1,3,0,2,3</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.5 | 1.1 | 16.4 |
| Matas Buzelis | 99% | 29.7<br><sub>26,37,22,28,25</sub> | 16.9<br><sub>10,18,12,19,12</sub> | 15.5 · 15.5<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>2,8,5,3,2</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>5,2,0,4,1</sub> |  | 2.2<br><sub>2,3,0,3,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.6 | 1.5 | 2.1 | 24.0 |
| Patrick Williams | 98% | 22.9<br><sub>18,16,22,21,25</sub> | 8.0<br><sub>0,3,10,11,5</sub> | 6.5 · 6.5<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>1,0,5,3,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>3,2,0,0,3</sub> |  | 1.1<br><sub>0,1,2,2,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.8 | 0.5 | 1.1 | 12.8 |
| Nic Claxton | 99% | 22.0<br><sub>24,24,25,18,20</sub> | 8.2<br><sub>5,15,6,6,8</sub> | 10.5 · 10.5<br><sub>o 43% · u 57%</sub> | 5.4<br><sub>6,5,6,5,4</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>2,0,3,1,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.0 | 15.3 |
| Tre Jones | 99% | 21.4<br><sub>20,25,18,17,19</sub> | 12.7<br><sub>17,11,13,13,15</sub> | 10.5 · 10.5<br><sub>o 53% · u 47%</sub> | 2.6<br><sub>3,0,3,0,3</sub> |  | 4.7<br><sub>1,5,4,11,4</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.9 | 0.2 | 1.4 | 20.0 |
| Buddy Hield | 98% | 20.2<br><sub>22,18,13,16,20</sub> | 10.3<br><sub>10,14,6,16,7</sub> |  | 3.2<br><sub>5,3,2,5,4</sub> |  | 1.8<br><sub>1,1,1,3,4</sub> |  | 1.9<br><sub>1,4,2,4,1</sub> |  | 0.8 | 0.2 | 1.0 | 15.3 |
| Jordan Hawkins | 91% | 15.0<br><sub>-,28,-,-,4</sub> | 6.8<br><sub>-,19,-,-,0</sub> |  | 1.7<br><sub>-,1,-,-,1</sub> |  | 1.0<br><sub>-,0,-,-,0</sub> |  | 0.9<br><sub>-,3,-,-,0</sub> |  | 0.4 | 0.2 | 0.6 | 9.5 |
| Leonard Miller | 52% | 12.4<br><sub>-,-,-,7,-</sub> | 5.6<br><sub>-,-,-,7,-</sub> |  | 3.2<br><sub>-,-,-,3,-</sub> |  | 0.8<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.4 | 0.6 | 9.6 |
| Zach Collins | 48% | 12.0<br><sub>-,-,-,6,-</sub> | 4.9<br><sub>-,-,-,2,-</sub> |  | 3.2<br><sub>-,-,-,5,-</sub> |  | 1.2<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.3 | 0.7 | 9.3 |
| Dailyn Swain | 52% | 8.8<br><sub>-,-,-,13,-</sub> | 3.6<br><sub>-,-,-,2,-</sub> |  | 1.2<br><sub>-,-,-,3,-</sub> |  | 1.3<br><sub>-,-,-,5,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.1 | 0.6 | 6.1 |

</details>

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg | 99% | 37.9<br><sub>41,37,38,41,39</sub> | 29.4<br><sub>38,25,35,35,19</sub> | 29.5 · 29.5<br><sub>o 49% · u 51%</sub> | 7.5<br><sub>7,8,7,7,13</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 8.4<br><sub>8,10,11,13,13</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>2,0,2,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 2.0 | 1.1 | 3.6 | 45.3 |
| Daniel Gafford | 99% | 30.3<br><sub>33,31,29,30,27</sub> | 14.7<br><sub>32,22,16,9,18</sub> | 13.5 · 13.5<br><sub>o 52% · u 48%</sub> | 8.7<br><sub>11,9,11,7,8</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>5,1,1,3,0</sub> |  | 0.3<br><sub>3,2,1,0,0</sub> | 0.5<br><sub>o 26% · u 74%</sub> | 1.2 | 1.7 | 1.5 | 25.6 |
| Caleb Martin | 99% | 29.0<br><sub>-,16,28,36,24</sub> | 8.5<br><sub>-,7,4,11,2</sub> | 7.5 · 7.5<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>-,3,2,4,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 3.0<br><sub>-,2,4,2,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0<br><sub>-,1,0,2,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.4 | 0.4 | 1.1 | 15.8 |
| Santi Aldama | 99% | 28.6<br><sub>32,21,15,15,39</sub> | 13.2<br><sub>5,10,3,10,23</sub> | 10.5 · 11.5<br><sub>o 53% · u 47%</sub> | 6.3<br><sub>11,3,1,1,9</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>3,1,3,0,5</sub> |  | 1.5<br><sub>1,2,0,1,3</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.6 | 1.2 | 21.8 |
| Zaccharie Risacher | 99% | 27.6<br><sub>23,15,28,26,22</sub> | 11.1<br><sub>6,3,18,13,12</sub> | 10.5 · 10.5<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>4,1,2,3,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>2,1,0,1,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.1<br><sub>0,1,2,1,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.8 | 1.1 | 17.1 |
| Naji Marshall | 98% | 26.7<br><sub>5,19,19,29,25</sub> | 13.8<br><sub>0,9,3,24,15</sub> | 12.5 · 12.5<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>1,1,3,0,4</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 3.1<br><sub>0,1,2,1,1</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.0<br><sub>0,1,0,3,1</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.4 | 0.1 | 1.5 | 20.4 |
| Morez Johnson Jr. | 99% | 21.0<br><sub>14,18,22,30,8</sub> | 8.2<br><sub>4,9,2,12,3</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>2,2,8,9,2</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>1,2,1,1,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.3 | 1.1 | 14.5 |
| Walter Clayton Jr. | 98% | 19.2<br><sub>5,4,21,9,15</sub> | 8.2<br><sub>0,8,16,5,11</sub> |  | 2.3<br><sub>0,0,2,0,1</sub> |  | 3.0<br><sub>1,0,1,2,4</sub> |  | 1.1<br><sub>0,2,2,1,3</sub> |  | 0.7 | 0.2 | 1.3 | 13.5 |
| Max Christie | 99% | 18.5<br><sub>17,14,12,4,12</sub> | 7.2<br><sub>3,3,6,0,3</sub> |  | 2.2<br><sub>2,1,1,1,1</sub> |  | 1.0<br><sub>0,1,0,0,0</sub> |  | 1.1<br><sub>1,1,2,0,1</sub> |  | 0.6 | 0.3 | 0.7 | 10.4 |
| Marcus Sasser | 52% | 13.6<br><sub>-,-,1,-,9</sub> | 5.0<br><sub>-,-,0,-,0</sub> |  | 1.1<br><sub>-,-,0,-,0</sub> |  | 1.5<br><sub>-,-,0,-,0</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.5 | 0.1 | 0.6 | 7.7 |
| Moussa Cisse | 58% | 12.1<br><sub>-,2,1,-,19</sub> | 3.6<br><sub>-,0,2,-,2</sub> |  | 5.0<br><sub>-,1,0,-,9</sub> |  | 0.3<br><sub>-,0,0,-,0</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.5 | 1.0 | 0.6 | 8.9 |

</details>


### LAL @ DEN
Out: Trevon Brazile (DEN), Bryce Hopkins (DEN), Cam Whitmore (DEN), Luka Doncic (LAL), Adou Thiero (LAL), Matisse Thybulle (LAL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Rui Hachimura 3PM under 1.5 | LAL @ DEN | draftkings | 2.11 | 2.09 | 1.70 | 58.9% | 44.3% | 47.7% | +0.7% | +24.3% | 0.2% |
| Nikola Jokic PA under 34.5 | LAL @ DEN | draftkings | 1.88 | 1.88 | 1.54 | 64.8% | 49.8% | 53.3% | +0.1% | +21.6% | 0.0% |

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves | 99% | 37.1<br><sub>39,35,36,39,38</sub> | 28.1<br><sub>26,34,31,35,35</sub> | 28.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>5,3,3,10,7</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 6.6<br><sub>6,7,10,4,8</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>2,0,1,5,6</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.3 | 3.4 | 39.3 |
| Quentin Grimes | 99% | 34.5<br><sub>21,39,40,32,31</sub> | 17.4<br><sub>14,24,19,14,9</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>1,2,8,4,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 4.1<br><sub>2,3,5,1,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>2,2,5,3,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.3 | 2.1 | 25.3 |
| Walker Kessler | 99% | 32.7<br><sub>33,35,34,34,30</sub> | 13.6<br><sub>6,12,10,7,12</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 11.7<br><sub>11,12,10,12,8</sub> | 11.5<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>6,4,2,4,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.9 | 1.8 | 28.0 |
| Jake LaRavia | 99% | 31.5<br><sub>21,24,29,28,34</sub> | 10.0<br><sub>11,2,15,6,11</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>2,4,8,4,2</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.9<br><sub>1,3,3,4,3</sub> |  | 1.1<br><sub>2,0,2,0,2</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.4 | 0.6 | 1.3 | 17.9 |
| Collin Sexton | 99% | 23.7<br><sub>11,20,18,11,17</sub> | 14.8<br><sub>7,16,9,6,8</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>1,3,1,1,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 3.4<br><sub>0,2,4,1,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.3<br><sub>1,1,3,0,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.2 | 1.7 | 20.7 |
| Ziaire Williams | 99% | 23.6<br><sub>26,21,17,13,20</sub> | 10.2<br><sub>17,5,4,3,3</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>3,2,3,3,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>2,0,3,0,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>5,1,0,1,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.2 | 0.9 | 14.7 |
| Sandro Mamukelashvili | 99% | 21.2<br><sub>14,17,22,17,9</sub> | 10.3<br><sub>6,10,9,4,0</sub> |  | 4.2<br><sub>6,1,3,0,2</sub> |  | 1.8<br><sub>0,0,1,3,1</sub> |  | 1.3<br><sub>1,2,0,0,0</sub> |  | 0.7 | 0.5 | 0.7 | 16.2 |
| Jarred Vanderbilt | 58% | 13.5<br><sub>9,-,4,-,-</sub> | 3.2<br><sub>0,-,2,-,-</sub> |  | 4.0<br><sub>0,-,3,-,-</sub> |  | 1.0<br><sub>1,-,0,-,-</sub> |  | 0.1<br><sub>0,-,0,-,-</sub> |  | 0.6 | 0.3 | 0.6 | 8.3 |
| Cameron Carr | 35% | 13.3<br><sub>-,-,-,-,-</sub> | 5.6<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.6 | 7.9 |
| Carson Cooper | 38% | 12.6<br><sub>-,13,-,-,-</sub> | 4.0<br><sub>-,4,-,-,-</sub> |  | 3.8<br><sub>-,4,-,-,-</sub> |  | 1.8<br><sub>-,4,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.3 | 0.6 | 9.6 |
| Jaden Hardy | 16% | 11.3<br><sub>-,-,-,-,-</sub> | 6.7<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.7 | 8.7 |
| Kevon Looney | 8% | 9.9<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 3.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.3 | 6.4 |
| Chris Manon | 52% | 9.2<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.3 | 4.6 |
| Arthur Kaluma | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.2 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.2 |

</details>

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 33.0<br><sub>31,37,32,33,39</sub> | 21.9<br><sub>15,17,31,20,33</sub> | 24.5 · –<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>3,2,5,2,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 5.6<br><sub>6,7,4,2,10</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>1,1,5,2,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.6 | 2.3 | 31.2 |
| Nikola Jokic | 99% | 32.8<br><sub>35,32,30,34,39</sub> | 22.8<br><sub>30,18,19,30,29</sub> | 25.5 · –<br><sub>o 44% · u 56%</sub> | 9.8<br><sub>13,4,5,5,11</sub> | 11.5<br><sub>o 45% · u 55%</sub> | 8.8<br><sub>10,7,10,6,9</sub> | 9.5<br><sub>o 43% · u 57%</sub> | 1.3<br><sub>2,2,0,1,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.7 | 3.5 | 41.4 |
| Christian Braun | 99% | 28.0<br><sub>34,30,29,32,33</sub> | 11.0<br><sub>7,10,19,9,6</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>2,4,2,7,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>2,4,2,1,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>1,1,3,1,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.3 | 1.1 | 17.1 |
| Cameron Johnson | 99% | 25.9<br><sub>18,21,23,26,27</sub> | 11.4<br><sub>3,13,13,9,8</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>3,1,5,3,3</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 2.2<br><sub>2,0,8,2,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.8<br><sub>1,3,2,1,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.3 | 1.1 | 16.6 |
| Rui Hachimura | 99% | 23.0<br><sub>24,30,33,19,-</sub> | 10.8<br><sub>7,16,14,6,-</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>2,11,8,6,-</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.2<br><sub>0,0,1,0,-</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>1,3,2,2,-</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.7 | 0.3 | 0.9 | 16.0 |
| Derrick Jones Jr. | 99% | 22.2<br><sub>30,25,32,20,-</sub> | 8.6<br><sub>9,6,16,8,-</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>5,6,3,3,-</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.0<br><sub>1,3,0,0,-</sub> |  | 0.9<br><sub>0,0,4,0,-</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.9 | 0.6 | 0.9 | 13.0 |
| DeMar DeRozan | 98% | 19.4<br><sub>30,23,21,22,21</sub> | 9.8<br><sub>19,15,9,17,12</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>5,2,1,4,4</sub> |  | 2.4<br><sub>2,3,4,1,4</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.6 | 0.2 | 1.1 | 14.1 |
| Julian Strawther | 91% | 15.5<br><sub>14,23,16,16,22</sub> | 7.8<br><sub>7,17,17,10,10</sub> |  | 2.0<br><sub>6,5,5,1,1</sub> |  | 1.4<br><sub>2,2,1,4,2</sub> |  | 1.0<br><sub>2,3,2,0,2</sub> |  | 0.5 | 0.1 | 0.8 | 11.2 |
| Kris Dunn | 99% | 15.3<br><sub>21,15,14,16,-</sub> | 4.2<br><sub>5,0,4,0,-</sub> |  | 2.2<br><sub>6,3,0,2,-</sub> |  | 2.3<br><sub>2,4,1,3,-</sub> |  | 0.3<br><sub>1,0,0,0,-</sub> |  | 1.0 | 0.2 | 0.9 | 8.7 |
| Marvin Bagley III | 99% | 14.6<br><sub>13,12,15,14,20</sub> | 7.3<br><sub>9,5,8,10,6</sub> |  | 4.0<br><sub>4,3,2,1,5</sub> |  | 0.7<br><sub>0,0,0,2,0</sub> |  | 0.4<br><sub>1,1,0,2,0</sub> |  | 0.5 | 0.4 | 0.7 | 12.0 |
| Ryan Nembhard | 88% | 9.9<br><sub>17,11,16,15,9</sub> | 3.4<br><sub>11,0,5,5,0</sub> |  | 0.9<br><sub>1,2,0,2,2</sub> |  | 1.9<br><sub>3,2,3,3,2</sub> |  | 0.2<br><sub>1,0,1,1,0</sub> |  | 0.4 | 0.1 | 0.8 | 6.2 |
| Spencer Jones | 96% | 8.8<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 3.9 |
| Alpha Diallo | 52% | 6.0<br><sub>-,4,3,-,-</sub> | 2.3<br><sub>-,2,0,-,-</sub> |  | 0.9<br><sub>-,1,1,-,-</sub> |  | 0.4<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.6 |
| Tyus Jones | 52% | 6.0<br><sub>-,4,3,-,-</sub> | 1.6<br><sub>-,0,0,-,-</sub> |  | 0.6<br><sub>-,0,0,-,-</sub> |  | 1.1<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.3 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-19/`._
