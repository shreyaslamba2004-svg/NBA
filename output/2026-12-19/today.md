# NBA model · Sat 19 Dec 2026 (US date)

Updated **Sat 19 Dec, 08:24 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-19/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Porter Jr. AST over 7.5 (8+) | ORL @ ATL | draftkings | 22.00 | 16.86 | 8.78 | 11.4% | 4.2% | 5.9% | +30.5% | +150.4% | 0.4% |
| Luka Doncic AST over 11.5 (12+) | LAL @ DEN | draftkings | 10.60 | 9.60 | 6.40 | 15.6% | 8.8% | 10.4% | +10.5% | +65.6% | 0.3% |
| Moussa Diabate PA over 19.5 (20+) | POR @ CHA | draftkings | 13.00 | 11.78 | 7.88 | 12.7% | 7.2% | 8.5% | +10.3% | +65.0% | 0.2% |
| Corey Kispert REB over 7.5 (8+) | ORL @ ATL | draftkings | 20.40 | 18.83 | 13.03 | 7.7% | 4.6% | 5.3% | +8.3% | +56.5% | 0.1% |
| Corey Kispert REB over 5.5 (6+) | ORL @ ATL | draftkings | 6.48 | 6.01 | 4.19 | 23.9% | 14.4% | 16.7% | +7.9% | +54.8% | 0.4% |
| Luka Doncic AST over 13.5 (14+) | LAL @ DEN | draftkings | 24.00 | 22.32 | 15.73 | 6.4% | 3.9% | 4.5% | +7.4% | +52.6% | 0.1% |
| Kevin Porter Jr. REB over 7.5 (8+) | ORL @ ATL | draftkings | 19.00 | 17.73 | 12.56 | 8.0% | 4.9% | 5.6% | +7.1% | +51.3% | 0.1% |
| Ja Morant PTS over 34.5 (35+) | POR @ CHA | draftkings | 19.60 | 18.32 | 12.95 | 7.7% | 4.8% | 5.5% | +7.1% | +51.3% | 0.1% |
| Scoot Henderson REB over 5.5 (6+) | POR @ CHA | draftkings | 18.80 | 17.57 | 12.45 | 8.0% | 5.0% | 5.7% | +7.0% | +51.0% | 0.1% |
| Kevin Porter Jr. PRA over 34.5 (35+) | ORL @ ATL | draftkings | 22.00 | 20.53 | 14.57 | 6.9% | 4.2% | 4.9% | +7.0% | +51.0% | 0.1% |
| Cooper Flagg PTS over 49.5 (50+) | CHI @ DAL | draftkings | 27.00 | 25.32 | 18.13 | 5.5% | 3.5% | 4.0% | +6.6% | +49.0% | 0.1% |
| Ja Morant PRA over 49.5 (50+) | POR @ CHA | draftkings | 27.00 | 25.38 | 18.20 | 5.5% | 3.5% | 3.9% | +6.4% | +48.3% | 0.1% |
| Santi Aldama REB over 9.5 (10+) | CHI @ DAL | draftkings | 12.00 | 11.35 | 8.25 | 12.1% | 7.8% | 8.8% | +5.7% | +45.5% | 0.1% |
| Cooper Flagg PA over 54.5 (55+) | CHI @ DAL | draftkings | 14.80 | 14.04 | 10.27 | 9.7% | 6.3% | 7.1% | +5.4% | +44.1% | 0.1% |
| Nikola Jokic AST over 15.5 (16+) | LAL @ DEN | draftkings | 20.00 | 18.98 | 13.89 | 7.2% | 4.7% | 5.3% | +5.4% | +44.0% | 0.1% |
| Cooper Flagg PTS over 44.5 (45+) | CHI @ DAL | draftkings | 14.20 | 13.48 | 9.88 | 10.1% | 6.6% | 7.4% | +5.3% | +43.7% | 0.1% |
| Onyeka Okongwu PTS over 29.5 (30+) | ORL @ ATL | draftkings | 22.00 | 20.92 | 15.37 | 6.5% | 4.2% | 4.8% | +5.2% | +43.1% | 0.1% |
| Onyeka Okongwu BLK over 2.5 (3+) | ORL @ ATL | draftkings | 9.80 | 9.33 | 6.86 | 14.6% | 9.5% | 10.7% | +5.1% | +42.8% | 0.1% |
| Onyeka Okongwu PTS over 24.5 (25+) | ORL @ ATL | draftkings | 8.80 | 8.38 | 6.18 | 16.2% | 10.6% | 11.9% | +5.0% | +42.4% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Corey Kispert REB over 4.5 (5+) | ORL @ ATL | draftkings | 3.73 | 3.55 | 2.62 | 38.2% | 25.1% | 28.2% | +5.0% | +42.5% | 0.5% |

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Kevin Porter Jr. PRA over 19.5 (20+) | ORL @ ATL | draftkings | 3.26 | Wendell Carter Jr. | 59.6% | 49.8% | +12.5% |
| Kevin Porter Jr. AST over 3.5 (4+) | ORL @ ATL | draftkings | 2.72 | Wendell Carter Jr. | 64.4% | 57.9% | +9.9% |
| Grant Williams 3PM under 1.5 | POR @ CHA | draftkings | 2.04 | Brandon Miller | 66.4% | 75.7% | +6.4% |
| Kevin Porter Jr. RA over 5.5 (6+) | ORL @ ATL | draftkings | 1.94 | Wendell Carter Jr. | 81.5% | 74.2% | +6.3% |
| Kevin Porter Jr. REB over 3.5 (4+) | ORL @ ATL | draftkings | 2.79 | Wendell Carter Jr. | 59.5% | 50.7% | +6.2% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| POR @ CHA | Sun 20 Dec 10:00 | 107.9–110.2 | POR 44% | 2.29 / 1.78 | CHA -2.5 | 218.5 | CHA +4.5 covers 68%; o212.5 62% |
| ORL @ ATL | Sun 20 Dec 11:00 | 110.3–111.3 | ORL 47% | 2.12 / 1.89 | ATL -1.5 | 221.5 | ATL -4.5 covers 40%; o218.5 56% |
| CHI @ DAL | Sun 20 Dec 12:00 | 116.2–115.9 | CHI 51% | 1.97 / 2.03 | DAL +0.5 | 231.5 | DAL -6.5 covers 32%; o228.5 57% |
| LAL @ DEN | Sun 20 Dec 13:00 | 118.5–117.7 | LAL 53% | 1.90 / 2.11 | DEN +1.5 | 235.5 | DEN -4.5 covers 36%; o231.5 60% |

### POR @ CHA
Out: Kon Knueppel (CHA), Vit Krejci (POR), Damian Lillard (POR), Shaedon Sharpe (POR), Chris Youngblood (POR)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 107.9–110.2 | POR 44% | 2.29 / 1.78 | CHA -2.5 | 218.5 | CHA +4.5 covers 68%; o212.5 62% |
| Expected (weighted by chance each plays) | 108.9–111.8 | POR 42% | 2.38 / 1.73 | CHA -3.5 | 220.5 | CHA +4.5 covers 69%; o212.5 66% |
| if Brandon Miller plays | 108.1–112.0 | POR 39% | 2.56 / 1.64 | CHA -4.5 | 220.5 | CHA +4.5 covers 72%; o212.5 66% |
| if Jrue Holiday plays | 110.2–110.5 | POR 49% | 2.03 / 1.97 | CHA +0.5 | 220.5 | CHA +4.5 covers 63%; o212.5 67% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Miller (CHA) | Day-To-Day | 70% | 32.2 | 19.9 | 5.0 | 3.3 | 2.8 | 1.2 | 0.7 | 2.4 | 28.2 | full tables below |
| Jrue Holiday (POR) | Questionable | 55% | 26.7 | 12.0 | 3.6 | 4.1 | 1.7 | 1.0 | 0.2 | 1.9 | 19.7 | full tables below |

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija | 96% | 35.6<br><sub>39,33,35,37,36</sub> | 25.7<br><sub>23,27,25,25,22</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 7.1<br><sub>9,9,8,3,10</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 7.0<br><sub>5,4,11,6,7</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>4,3,3,1,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.6 | 4.0 | 39.7 |
| Toumani Camara | 99% | 35.2<br><sub>37,32,37,35,37</sub> | 13.9<br><sub>5,17,20,13,18</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>6,4,4,4,6</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>3,3,2,2,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>1,4,4,3,6</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.5 | 1.5 | 20.6 |
| Ja Morant | 88% | 34.1<br><sub>33,32,39,34,36</sub> | 22.1<br><sub>26,12,20,21,21</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>3,3,1,7,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 7.3<br><sub>1,0,7,4,13</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.7<br><sub>4,0,2,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.3 | 3.8 | 33.1 |
| Donovan Clingan | 99% | 30.5<br><sub>28,27,31,27,30</sub> | 11.8<br><sub>12,6,10,13,9</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 10.4<br><sub>6,10,12,8,9</sub> | 11.5<br><sub>o 43% · u 57%</sub> | 2.5<br><sub>2,3,3,3,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9<br><sub>2,0,0,0,0</sub> |  | 0.6 | 2.0 | 1.4 | 24.7 |
| Scoot Henderson | 99% | 29.3<br><sub>34,21,25,29,22</sub> | 14.4<br><sub>15,9,19,11,6</sub> |  | 2.9<br><sub>3,3,3,4,1</sub> |  | 3.2<br><sub>3,3,2,2,4</sub> |  | 1.9<br><sub>3,1,5,2,2</sub> |  | 0.9 | 0.2 | 2.2 | 20.5 |
| Sidy Cissoko | 99% | 29.2<br><sub>21,27,29,24,27</sub> | 8.3<br><sub>2,14,3,9,8</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>4,2,7,5,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>3,3,5,0,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2<br><sub>0,4,0,1,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.4 | 1.1 | 14.1 |
| Jayson Kent | 88% | 26.4<br><sub>7,8,26,26,34</sub> | 9.2<br><sub>0,3,14,10,14</sub> |  | 3.3<br><sub>0,1,4,5,4</sub> |  | 0.7<br><sub>0,0,0,1,1</sub> |  | 1.7<br><sub>0,1,4,2,4</sub> |  | 0.8 | 0.1 | 1.0 | 13.3 |
| Robert Williams III | 91% | 17.6<br><sub>17,19,13,15,15</sub> | 5.5<br><sub>0,3,0,0,10</sub> |  | 5.8<br><sub>10,10,2,7,7</sub> |  | 0.9<br><sub>1,0,1,0,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 0.8 | 12.3 |
| Micah Potter | 67% | 10.9<br><sub>10,16,5,1,-</sub> | 3.7<br><sub>0,2,3,0,-</sub> |  | 2.7<br><sub>2,5,1,0,-</sub> |  | 0.7<br><sub>1,2,0,0,-</sub> |  | 0.4<br><sub>0,0,1,0,-</sub> |  | 0.3 | 0.2 | 0.5 | 7.0 |
| Branden Carlson | 58% | 8.5<br><sub>2,5,-,8,-</sub> | 2.6<br><sub>0,0,-,3,-</sub> |  | 1.8<br><sub>1,2,-,1,-</sub> |  | 0.4<br><sub>0,1,-,1,-</sub> |  | 0.2<br><sub>0,0,-,1,-</sub> |  | 0.2 | 0.3 | 0.4 | 4.8 |

</details>

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid | 99% | 34.6<br><sub>40,36,32,33,32</sub> | 20.0<br><sub>24,22,8,4,7</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 8.3<br><sub>14,8,14,9,6</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>1,2,1,3,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>3,4,2,0,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.8 | 2.6 | 30.9 |
| Moussa Diabate | 93% | 31.5<br><sub>31,36,30,26,25</sub> | 11.3<br><sub>19,15,11,10,10</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 10.7<br><sub>11,9,10,16,10</sub> | 9.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>2,3,1,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.3 | 1.0 | 1.5 | 24.4 |
| Coby White | 99% | 30.4<br><sub>31,33,33,30,28</sub> | 22.3<br><sub>20,21,16,21,21</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>2,5,2,2,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 4.7<br><sub>3,9,8,6,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>4,4,2,1,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.3 | 3.0 | 30.5 |
| Grayson Allen | 99% | 29.8<br><sub>35,34,27,29,28</sub> | 14.4<br><sub>13,15,10,16,7</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>4,2,5,0,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.1<br><sub>3,3,1,2,5</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 2.4<br><sub>2,2,2,4,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.3 | 1.7 | 20.9 |
| Grant Williams | 96% | 22.8<br><sub>19,19,19,22,20</sub> | 8.0<br><sub>0,11,2,8,6</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>4,0,4,0,2</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 1.4<br><sub>1,0,4,0,1</sub> |  | 1.2<br><sub>0,3,0,2,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.7 | 0.5 | 1.0 | 13.0 |
| Dennis Schroder | 88% | 18.6<br><sub>16,15,21,12,18</sub> | 7.1<br><sub>8,1,12,2,5</sub> |  | 2.0<br><sub>2,0,1,2,2</sub> |  | 2.8<br><sub>1,2,2,4,2</sub> |  | 0.6<br><sub>1,0,2,0,0</sub> |  | 0.6 | 0.1 | 1.4 | 11.8 |
| Christian Anderson | 98% | 18.2<br><sub>9,7,21,16,19</sub> | 7.6<br><sub>3,2,10,12,14</sub> |  | 2.0<br><sub>0,0,4,3,2</sub> |  | 2.3<br><sub>0,0,1,2,1</sub> |  | 1.2<br><sub>1,0,2,4,4</sub> |  | 0.6 | 0.2 | 1.1 | 11.9 |
| Ryan Kalkbrenner | 99% | 18.1<br><sub>11,13,13,18,21</sub> | 5.8<br><sub>0,2,2,5,7</sub> |  | 4.8<br><sub>2,5,2,3,10</sub> |  | 1.1<br><sub>2,1,0,3,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 0.7 | 11.8 |
| Royce O'Neale | 38% | 17.0<br><sub>-,-,-,-,-</sub> | 5.0<br><sub>-,-,-,-,-</sub> |  | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.2 | 0.6 | 8.8 |
| Tidjane Salaun | 67% | 15.0<br><sub>5,-,-,15,14</sub> | 5.5<br><sub>2,-,-,9,9</sub> |  | 3.6<br><sub>2,-,-,2,5</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.7<br><sub>0,-,-,3,3</sub> |  | 0.5 | 0.3 | 0.6 | 9.8 |
| Sion James | 99% | 14.8<br><sub>13,15,8,4,3</sub> | 3.7<br><sub>4,3,0,0,0</sub> |  | 2.3<br><sub>2,4,1,1,0</sub> |  | 1.3<br><sub>0,0,1,0,0</sub> |  | 0.4<br><sub>0,1,0,0,0</sub> |  | 0.5 | 0.1 | 0.5 | 7.3 |
| Hannes Steinbach | 52% | 11.8<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 3.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.6 | 8.1 |
| Liam McNeeley | 38% | 9.1<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.7 |
| Michael Ajayi | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Kylan Boswell | 2% | 8.6 | 3.6 |  | 1.5 |  | 0.7 |  | 0.2 |  | 0.2 | 0.1 | 0.4 | 5.9 |
| PJ Hall | 26% | 8.1<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.4 | 0.6 | 6.4 |

</details>

<details><summary>if Brandon Miller plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid (CHA) | 99% | 32.6<br><sub>40,36,32,33,32</sub> | 17.1<br><sub>24,22,8,4,7</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 7.9<br><sub>14,8,14,9,6</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>1,2,1,3,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>3,4,2,0,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.8 | 2.4 | 27.4 |
| Brandon Miller (CHA) | 100% | 32.2<br><sub>29,32,36,33,32</sub> | 19.9<br><sub>18,11,25,23,23</sub> |  | 5.0<br><sub>4,5,9,4,13</sub> |  | 3.3<br><sub>2,3,1,4,6</sub> |  | 2.8<br><sub>2,3,4,2,1</sub> |  | 1.2 | 0.7 | 2.4 | 28.2 |
| Moussa Diabate (CHA) | 93% | 28.7<br><sub>31,36,30,26,25</sub> | 10.5<br><sub>19,15,11,10,10</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 9.7<br><sub>11,9,10,16,10</sub> | 9.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>2,3,1,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.2 | 1.0 | 1.3 | 22.5 |
| Coby White (CHA) | 99% | 27.7<br><sub>31,33,33,30,28</sub> | 19.1<br><sub>20,21,16,21,21</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>2,5,2,2,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 4.3<br><sub>3,9,8,6,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>4,4,2,1,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.2 | 2.6 | 26.7 |
| Grayson Allen (CHA) | 99% | 27.2<br><sub>35,34,27,29,28</sub> | 12.4<br><sub>13,15,10,16,7</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>4,2,5,0,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.8<br><sub>3,3,1,2,5</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 2.0<br><sub>2,2,2,4,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.3 | 1.4 | 18.3 |
| Grant Williams (CHA) | 96% | 19.6<br><sub>19,19,19,22,20</sub> | 6.6<br><sub>0,11,2,8,6</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>4,0,4,0,2</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 1.2<br><sub>1,0,4,0,1</sub> |  | 0.9<br><sub>0,3,0,2,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.6 | 0.5 | 0.8 | 10.9 |
| Dennis Schroder (CHA) | 88% | 17.1<br><sub>16,15,21,12,18</sub> | 6.1<br><sub>8,1,12,2,5</sub> |  | 1.9<br><sub>2,0,1,2,2</sub> |  | 2.6<br><sub>1,2,2,4,2</sub> |  | 0.5<br><sub>1,0,2,0,0</sub> |  | 0.6 | 0.1 | 1.2 | 10.6 |
| Ryan Kalkbrenner (CHA) | 99% | 16.4<br><sub>11,13,13,18,21</sub> | 5.3<br><sub>0,2,2,5,7</sub> |  | 4.4<br><sub>2,5,2,3,10</sub> |  | 1.0<br><sub>2,1,0,3,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.0 | 0.6 | 10.7 |
| Christian Anderson (CHA) | 98% | 16.2<br><sub>9,7,21,16,19</sub> | 6.4<br><sub>3,2,10,12,14</sub> |  | 1.9<br><sub>0,0,4,3,2</sub> |  | 2.0<br><sub>0,0,1,2,1</sub> |  | 1.0<br><sub>1,0,2,4,4</sub> |  | 0.6 | 0.2 | 1.0 | 10.3 |
| Royce O'Neale (CHA) | 38% | 13.0<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.4 | 6.6 |
| Tidjane Salaun (CHA) | 67% | 11.9<br><sub>5,-,-,15,14</sub> | 4.3<br><sub>2,-,-,9,9</sub> |  | 2.8<br><sub>2,-,-,2,5</sub> |  | 0.5<br><sub>0,-,-,0,0</sub> |  | 0.5<br><sub>0,-,-,3,3</sub> |  | 0.4 | 0.3 | 0.5 | 7.7 |
| Sion James (CHA) | 99% | 9.7<br><sub>13,15,8,4,3</sub> | 2.3<br><sub>4,3,0,0,0</sub> |  | 1.5<br><sub>2,4,1,1,0</sub> |  | 0.9<br><sub>0,0,1,0,0</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.7 |
| Michael Ajayi (CHA) | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Kylan Boswell (CHA) | 2% | 8.4 | 3.6 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Hannes Steinbach (CHA) | 52% | 7.7<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 5.4 |
| PJ Hall (CHA) | 26% | 7.1<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.5 | 5.8 |
| Liam McNeeley (CHA) | 38% | 6.6<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.1 |
| Deni Avdija (POR) | 96% | 35.5<br><sub>39,33,35,37,36</sub> | 25.8<br><sub>23,27,25,25,22</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 7.0<br><sub>9,9,8,3,10</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 7.0<br><sub>5,4,11,6,7</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>4,3,3,1,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.6 | 4.1 | 39.8 |
| Toumani Camara (POR) | 99% | 35.2<br><sub>37,32,37,35,37</sub> | 13.9<br><sub>5,17,20,13,18</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>6,4,4,4,6</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>3,3,2,2,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>1,4,4,3,6</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.5 | 1.5 | 20.6 |
| Ja Morant (POR) | 88% | 34.1<br><sub>33,32,39,34,36</sub> | 22.1<br><sub>26,12,20,21,21</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>3,3,1,7,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 7.3<br><sub>1,0,7,4,13</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>4,0,2,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.3 | 3.7 | 33.1 |
| Donovan Clingan (POR) | 99% | 30.5<br><sub>28,27,31,27,30</sub> | 11.7<br><sub>12,6,10,13,9</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 10.5<br><sub>6,10,12,8,9</sub> | 11.5<br><sub>o 43% · u 57%</sub> | 2.5<br><sub>2,3,3,3,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9<br><sub>2,0,0,0,0</sub> |  | 0.6 | 2.0 | 1.4 | 24.6 |
| Sidy Cissoko (POR) | 99% | 29.3<br><sub>21,27,29,24,27</sub> | 8.4<br><sub>2,14,3,9,8</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>4,2,7,5,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>3,3,5,0,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2<br><sub>0,4,0,1,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.4 | 1.1 | 14.1 |
| Scoot Henderson (POR) | 99% | 29.3<br><sub>34,21,25,29,22</sub> | 14.4<br><sub>15,9,19,11,6</sub> |  | 3.0<br><sub>3,3,3,4,1</sub> |  | 3.2<br><sub>3,3,2,2,4</sub> |  | 1.9<br><sub>3,1,5,2,2</sub> |  | 0.9 | 0.2 | 2.2 | 20.6 |
| Jayson Kent (POR) | 88% | 26.4<br><sub>7,8,26,26,34</sub> | 9.2<br><sub>0,3,14,10,14</sub> |  | 3.3<br><sub>0,1,4,5,4</sub> |  | 0.7<br><sub>0,0,0,1,1</sub> |  | 1.7<br><sub>0,1,4,2,4</sub> |  | 0.8 | 0.1 | 1.0 | 13.2 |
| Robert Williams III (POR) | 91% | 17.7<br><sub>17,19,13,15,15</sub> | 5.5<br><sub>0,3,0,0,10</sub> |  | 5.9<br><sub>10,10,2,7,7</sub> |  | 0.9<br><sub>1,0,1,0,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 0.8 | 12.3 |
| Micah Potter (POR) | 67% | 11.0<br><sub>10,16,5,1,-</sub> | 3.7<br><sub>0,2,3,0,-</sub> |  | 2.7<br><sub>2,5,1,0,-</sub> |  | 0.7<br><sub>1,2,0,0,-</sub> |  | 0.4<br><sub>0,0,1,0,-</sub> |  | 0.3 | 0.2 | 0.5 | 7.0 |
| Branden Carlson (POR) | 58% | 8.5<br><sub>2,5,-,8,-</sub> | 2.6<br><sub>0,0,-,3,-</sub> |  | 1.9<br><sub>1,2,-,1,-</sub> |  | 0.4<br><sub>0,1,-,1,-</sub> |  | 0.2<br><sub>0,0,-,1,-</sub> |  | 0.2 | 0.3 | 0.4 | 4.8 |

</details>

<details><summary>if Jrue Holiday plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid (CHA) | 99% | 34.7<br><sub>40,36,32,33,32</sub> | 20.0<br><sub>24,22,8,4,7</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 8.3<br><sub>14,8,14,9,6</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>1,2,1,3,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>3,4,2,0,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.8 | 2.6 | 30.9 |
| Moussa Diabate (CHA) | 93% | 31.4<br><sub>31,36,30,26,25</sub> | 11.3<br><sub>19,15,11,10,10</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 10.6<br><sub>11,9,10,16,10</sub> | 9.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>2,3,1,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.3 | 0.9 | 1.5 | 24.3 |
| Coby White (CHA) | 99% | 30.3<br><sub>31,33,33,30,28</sub> | 22.2<br><sub>20,21,16,21,21</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>2,5,2,2,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 4.7<br><sub>3,9,8,6,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>4,4,2,1,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.2 | 3.0 | 30.4 |
| Grayson Allen (CHA) | 99% | 29.8<br><sub>35,34,27,29,28</sub> | 14.4<br><sub>13,15,10,16,7</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>4,2,5,0,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.1<br><sub>3,3,1,2,5</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 2.3<br><sub>2,2,2,4,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.3 | 1.7 | 21.0 |
| Grant Williams (CHA) | 96% | 22.9<br><sub>19,19,19,22,20</sub> | 8.1<br><sub>0,11,2,8,6</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>4,0,4,0,2</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 1.4<br><sub>1,0,4,0,1</sub> |  | 1.2<br><sub>0,3,0,2,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.7 | 0.5 | 1.0 | 13.0 |
| Dennis Schroder (CHA) | 88% | 18.6<br><sub>16,15,21,12,18</sub> | 7.1<br><sub>8,1,12,2,5</sub> |  | 2.0<br><sub>2,0,1,2,2</sub> |  | 2.8<br><sub>1,2,2,4,2</sub> |  | 0.6<br><sub>1,0,2,0,0</sub> |  | 0.6 | 0.1 | 1.4 | 11.8 |
| Christian Anderson (CHA) | 98% | 18.3<br><sub>9,7,21,16,19</sub> | 7.6<br><sub>3,2,10,12,14</sub> |  | 2.0<br><sub>0,0,4,3,2</sub> |  | 2.3<br><sub>0,0,1,2,1</sub> |  | 1.2<br><sub>1,0,2,4,4</sub> |  | 0.6 | 0.2 | 1.1 | 12.0 |
| Ryan Kalkbrenner (CHA) | 99% | 18.2<br><sub>11,13,13,18,21</sub> | 5.8<br><sub>0,2,2,5,7</sub> |  | 4.9<br><sub>2,5,2,3,10</sub> |  | 1.1<br><sub>2,1,0,3,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 0.7 | 11.8 |
| Royce O'Neale (CHA) | 38% | 16.9<br><sub>-,-,-,-,-</sub> | 5.0<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.6 | 8.8 |
| Tidjane Salaun (CHA) | 67% | 14.8<br><sub>5,-,-,15,14</sub> | 5.4<br><sub>2,-,-,9,9</sub> |  | 3.5<br><sub>2,-,-,2,5</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.7<br><sub>0,-,-,3,3</sub> |  | 0.5 | 0.3 | 0.6 | 9.7 |
| Sion James (CHA) | 99% | 14.7<br><sub>13,15,8,4,3</sub> | 3.7<br><sub>4,3,0,0,0</sub> |  | 2.3<br><sub>2,4,1,1,0</sub> |  | 1.3<br><sub>0,0,1,0,0</sub> |  | 0.3<br><sub>0,1,0,0,0</sub> |  | 0.5 | 0.1 | 0.5 | 7.3 |
| Hannes Steinbach (CHA) | 52% | 11.8<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 3.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.6 | 8.2 |
| Liam McNeeley (CHA) | 38% | 9.0<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.6 |
| Michael Ajayi (CHA) | 30% | 8.5<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Kylan Boswell (CHA) | 2% | 8.3 | 3.5 |  | 1.5 |  | 0.8 |  | 0.2 |  | 0.2 | 0.2 | 0.4 | 5.8 |
| PJ Hall (CHA) | 26% | 8.2<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.6 | 6.5 |
| Deni Avdija (POR) | 96% | 33.9<br><sub>39,33,35,37,36</sub> | 24.1<br><sub>23,27,25,25,22</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 6.9<br><sub>9,9,8,3,10</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 5.9<br><sub>5,4,11,6,7</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>4,3,3,1,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.5 | 3.6 | 36.9 |
| Toumani Camara (POR) | 99% | 33.3<br><sub>37,32,37,35,37</sub> | 12.6<br><sub>5,17,20,13,18</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>6,4,4,4,6</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>3,3,2,2,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>1,4,4,3,6</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.5 | 1.4 | 18.8 |
| Ja Morant (POR) | 88% | 31.9<br><sub>33,32,39,34,36</sub> | 20.2<br><sub>26,12,20,21,21</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>3,3,1,7,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 6.0<br><sub>1,0,7,4,13</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>4,0,2,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.3 | 3.1 | 29.7 |
| Donovan Clingan (POR) | 99% | 28.7<br><sub>28,27,31,27,30</sub> | 10.9<br><sub>12,6,10,13,9</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 10.0<br><sub>6,10,12,8,9</sub> | 11.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>2,3,3,3,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.8<br><sub>2,0,0,0,0</sub> |  | 0.6 | 1.9 | 1.1 | 23.1 |
| Jrue Holiday (POR) | 100% | 26.7<br><sub>-,-,-,-,-</sub> | 12.0<br><sub>-,-,-,-,-</sub> | 10.5 · – | 3.6<br><sub>-,-,-,-,-</sub> | 3.5 | 4.1<br><sub>-,-,-,-,-</sub> | 3.5 | 1.7<br><sub>-,-,-,-,-</sub> | 1.5 | 1.0 | 0.2 | 1.9 | 19.7 |
| Scoot Henderson (POR) | 99% | 26.4<br><sub>34,21,25,29,22</sub> | 12.8<br><sub>15,9,19,11,6</sub> |  | 2.7<br><sub>3,3,3,4,1</sub> |  | 2.6<br><sub>3,3,2,2,4</sub> |  | 1.6<br><sub>3,1,5,2,2</sub> |  | 0.9 | 0.2 | 1.9 | 18.1 |
| Sidy Cissoko (POR) | 99% | 25.8<br><sub>21,27,29,24,27</sub> | 7.3<br><sub>2,14,3,9,8</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>4,2,7,5,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>3,3,5,0,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.0<br><sub>0,4,0,1,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.4 | 0.9 | 12.4 |
| Jayson Kent (POR) | 88% | 20.5<br><sub>7,8,26,26,34</sub> | 7.1<br><sub>0,3,14,10,14</sub> |  | 2.6<br><sub>0,1,4,5,4</sub> |  | 0.6<br><sub>0,0,0,1,1</sub> |  | 1.2<br><sub>0,1,4,2,4</sub> |  | 0.6 | 0.1 | 0.8 | 10.3 |
| Robert Williams III (POR) | 91% | 16.1<br><sub>17,19,13,15,15</sub> | 5.2<br><sub>0,3,0,0,10</sub> |  | 5.5<br><sub>10,10,2,7,7</sub> |  | 0.9<br><sub>1,0,1,0,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.0 | 0.7 | 11.6 |
| Micah Potter (POR) | 67% | 7.3<br><sub>10,16,5,1,-</sub> | 2.6<br><sub>0,2,3,0,-</sub> |  | 1.9<br><sub>2,5,1,0,-</sub> |  | 0.4<br><sub>1,2,0,0,-</sub> |  | 0.2<br><sub>0,0,1,0,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.9 |
| Branden Carlson (POR) | 58% | 6.3<br><sub>2,5,-,8,-</sub> | 1.9<br><sub>0,0,-,3,-</sub> |  | 1.4<br><sub>1,2,-,1,-</sub> |  | 0.3<br><sub>0,1,-,1,-</sub> |  | 0.1<br><sub>0,0,-,1,-</sub> |  | 0.1 | 0.2 | 0.3 | 3.6 |

</details>


### ORL @ ATL
Out: Mouhamed Gueye (ATL), Jalen Johnson (ATL), CJ McCollum (ATL), Asa Newell (ATL), Aaron Wiggins (ATL), Paolo Banchero (ORL), Jonathan Isaac (ORL), Noah Penda (ORL), Franz Wagner (ORL)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.3–111.3 | ORL 47% | 2.12 / 1.89 | ATL -1.5 | 221.5 | ATL -4.5 covers 40%; o218.5 56% |
| Expected (weighted by chance each plays) | 111.1–111.5 | ORL 49% | 2.02 / 1.98 | ATL +0.5 | 222.5 | ATL -4.5 covers 39%; o218.5 59% |
| if Wendell Carter Jr. plays | 111.5–111.4 | ORL 50% | 1.99 / 2.01 | ATL +0.5 | 222.5 | ATL -4.5 covers 38%; o218.5 60% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Wendell Carter Jr. (ORL) | Day-To-Day | 70% | 31.0 | 12.3 | 8.4 | 2.0 | 0.8 | 0.8 | 0.8 | 1.6 | 22.7 | full tables below |
| Rafael Castro (ATL) | Questionable | 55% | 8.6 | 3.7 | 1.6 | 0.8 | 0.2 | 0.3 | 0.2 | 0.4 | 6.0 | small |

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Desmond Bane | 99% | 36.3<br><sub>35,34,36,28,31</sub> | 21.6<br><sub>20,19,20,18,22</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>3,2,4,3,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 3.7<br><sub>3,2,4,4,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.4<br><sub>3,5,4,4,7</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.3 | 0.5 | 2.6 | 29.4 |
| Tristan da Silva | 98% | 33.7<br><sub>30,28,32,33,25</sub> | 14.9<br><sub>14,5,15,17,7</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>3,1,3,5,1</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>1,0,2,5,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>4,1,5,3,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.3 | 1.4 | 21.2 |
| Anthony Black | 99% | 33.6<br><sub>30,25,30,31,31</sub> | 15.8<br><sub>8,5,10,26,7</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>8,4,8,3,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>3,6,6,8,1</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>0,1,2,5,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.7 | 0.7 | 2.8 | 25.8 |
| Goga Bitadze | 98% | 30.3<br><sub>29,26,28,28,32</sub> | 9.5<br><sub>8,6,6,16,9</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 10.0<br><sub>9,9,11,7,9</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>1,0,2,4,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.6 | 1.6 | 21.8 |
| Jalen Suggs | 99% | 30.2<br><sub>27,21,27,31,26</sub> | 15.2<br><sub>13,3,22,26,11</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>5,6,5,10,3</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>1,3,4,7,7</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>1,1,5,3,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.6 | 0.6 | 3.0 | 25.1 |
| Kevin Porter Jr. | 88% | 24.5<br><sub>14,22,17,21,21</sub> | 13.4<br><sub>5,24,14,10,15</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>4,5,1,5,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 4.7<br><sub>2,3,2,0,6</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 0.9<br><sub>0,3,0,2,2</sub> |  | 1.4 | 0.3 | 2.4 | 22.4 |
| Nikola Vucevic | 91% | 17.0<br><sub>8,10,11,13,12</sub> | 6.8<br><sub>0,0,0,4,13</sub> |  | 5.1<br><sub>2,3,5,5,6</sub> |  | 1.8<br><sub>0,0,1,2,2</sub> |  | 0.6<br><sub>0,0,0,0,1</sub> |  | 0.4 | 0.4 | 0.8 | 13.7 |
| Jevon Carter | 91% | 16.5<br><sub>1,6,6,12,19</sub> | 6.3<br><sub>0,0,3,2,9</sub> |  | 1.5<br><sub>0,0,0,1,0</sub> |  | 1.8<br><sub>0,0,1,3,3</sub> |  | 1.0<br><sub>0,0,0,0,2</sub> |  | 0.8 | 0.2 | 0.6 | 9.6 |
| Jamal Cain | 71% | 15.3<br><sub>1,-,2,4,7</sub> | 5.6<br><sub>0,-,0,3,1</sub> |  | 2.9<br><sub>0,-,0,1,0</sub> |  | 0.7<br><sub>0,-,0,0,0</sub> |  | 0.6<br><sub>0,-,0,1,0</sub> |  | 0.5 | 0.2 | 0.7 | 9.2 |
| Jase Richardson | 67% | 14.6<br><sub>1,-,2,4,8</sub> | 5.5<br><sub>0,-,4,4,4</sub> |  | 1.6<br><sub>0,-,0,0,2</sub> |  | 1.5<br><sub>0,-,0,0,2</sub> |  | 0.4<br><sub>0,-,0,0,0</sub> |  | 0.6 | 0.2 | 0.7 | 8.6 |
| Alex Morales | 63% | 11.8<br><sub>-,-,-,4,4</sub> | 2.8<br><sub>-,-,-,0,0</sub> |  | 1.8<br><sub>-,-,-,1,0</sub> |  | 1.0<br><sub>-,-,-,0,1</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 5.6 |
| Colin Castleton | 58% | 9.0<br><sub>-,-,-,4,3</sub> | 3.1<br><sub>-,-,-,0,3</sub> |  | 2.7<br><sub>-,-,-,1,1</sub> |  | 0.5<br><sub>-,-,-,0,0</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.2 | 0.2 | 0.5 | 6.3 |

</details>

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nickeil Alexander-Walker | 99% | 35.8<br><sub>31,36,34,31,33</sub> | 24.3<br><sub>21,20,24,15,32</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>3,6,3,1,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>2,4,2,3,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.3<br><sub>3,1,3,3,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.7 | 2.6 | 31.2 |
| Dyson Daniels | 99% | 35.8<br><sub>38,36,27,30,35</sub> | 12.8<br><sub>17,11,2,7,12</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 8.5<br><sub>10,10,4,15,11</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 6.4<br><sub>3,4,3,11,8</sub> | 7.5<br><sub>o 41% · u 59%</sub> | 0.6<br><sub>1,0,0,0,0</sub> |  | 2.8 | 0.5 | 1.9 | 27.7 |
| Onyeka Okongwu | 99% | 34.1<br><sub>28,37,25,28,29</sub> | 17.4<br><sub>10,19,22,18,17</sub> | 14.5 · –<br><sub>o 54% · u 46%</sub> | 8.0<br><sub>4,14,5,5,8</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>2,8,3,2,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>0,5,2,4,3</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.1 | 1.3 | 1.7 | 28.4 |
| Kingston Flemings | 91% | 33.6<br><sub>31,25,39,34,35</sub> | 12.3<br><sub>4,5,16,18,19</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 4.0<br><sub>6,0,4,2,6</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 6.2<br><sub>9,3,17,6,3</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 0.8<br><sub>0,1,0,0,2</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.3 | 2.8 | 22.5 |
| Luguentz Dort | 99% | 30.9<br><sub>4,-,-,29,33</sub> | 11.9<br><sub>3,-,-,5,11</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>0,-,-,3,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>0,-,-,1,4</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>1,-,-,1,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.4 | 1.3 | 17.3 |
| Corey Kispert | 96% | 27.2<br><sub>19,24,20,19,25</sub> | 14.4<br><sub>7,11,10,7,16</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 4.1<br><sub>6,8,8,2,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>1,0,1,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>1,1,2,1,2</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 0.4 | 0.2 | 1.2 | 20.4 |
| Zuby Ejiofor | 96% | 25.2<br><sub>20,11,27,19,20</sub> | 8.7<br><sub>2,1,13,7,9</sub> |  | 5.4<br><sub>4,1,8,4,8</sub> |  | 1.6<br><sub>3,0,0,0,1</sub> |  | 1.0<br><sub>0,0,2,0,2</sub> |  | 0.7 | 0.6 | 1.1 | 15.8 |
| Jock Landale | 64% | 19.2<br><sub>4,-,23,11,19</sub> | 8.4<br><sub>2,-,19,7,4</sub> |  | 5.0<br><sub>0,-,8,3,5</sub> |  | 1.6<br><sub>0,-,2,0,1</sub> |  | 0.9<br><sub>0,-,5,1,0</sub> |  | 0.5 | 0.6 | 0.9 | 15.0 |
| Jalen Wilson | 38% | 12.7<br><sub>-,-,-,3,-</sub> | 5.2<br><sub>-,-,-,0,-</sub> |  | 2.1<br><sub>-,-,-,0,-</sub> |  | 0.8<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.6 | 8.1 |
| RayJ Dennis | 38% | 12.3<br><sub>-,-,-,4,-</sub> | 5.0<br><sub>-,-,-,4,-</sub> |  | 1.9<br><sub>-,-,-,1,-</sub> |  | 2.0<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.2 | 0.8 | 8.9 |
| Dorian Finney-Smith | 38% | 11.7<br><sub>-,-,-,4,-</sub> | 2.9<br><sub>-,-,-,0,-</sub> |  | 1.7<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.2 |

</details>

<details><summary>if Wendell Carter Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels (ATL) | 99% | 35.8<br><sub>38,36,27,30,35</sub> | 12.7<br><sub>17,11,2,7,12</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 8.5<br><sub>10,10,4,15,11</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>3,4,3,11,8</sub> | 7.5<br><sub>o 41% · u 59%</sub> | 0.6<br><sub>1,0,0,0,0</sub> |  | 2.8 | 0.6 | 1.9 | 27.6 |
| Nickeil Alexander-Walker (ATL) | 99% | 35.7<br><sub>31,36,34,31,33</sub> | 24.4<br><sub>21,20,24,15,32</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>3,6,3,1,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>2,4,2,3,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.3<br><sub>3,1,3,3,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.7 | 2.6 | 31.3 |
| Onyeka Okongwu (ATL) | 99% | 34.1<br><sub>28,37,25,28,29</sub> | 17.5<br><sub>10,19,22,18,17</sub> | 14.5 · –<br><sub>o 54% · u 46%</sub> | 8.0<br><sub>4,14,5,5,8</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>2,8,3,2,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.3<br><sub>0,5,2,4,3</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.1 | 1.3 | 1.7 | 28.5 |
| Kingston Flemings (ATL) | 91% | 33.7<br><sub>31,25,39,34,35</sub> | 12.2<br><sub>4,5,16,18,19</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 4.0<br><sub>6,0,4,2,6</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 6.3<br><sub>9,3,17,6,3</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 0.8<br><sub>0,1,0,0,2</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.3 | 2.8 | 22.5 |
| Luguentz Dort (ATL) | 99% | 30.9<br><sub>4,-,-,29,33</sub> | 11.9<br><sub>3,-,-,5,11</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>0,-,-,3,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>0,-,-,1,4</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>1,-,-,1,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.4 | 1.3 | 17.3 |
| Corey Kispert (ATL) | 96% | 27.2<br><sub>19,24,20,19,25</sub> | 14.4<br><sub>7,11,10,7,16</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 4.1<br><sub>6,8,8,2,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>1,0,1,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>1,1,2,1,2</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 0.4 | 0.2 | 1.2 | 20.4 |
| Zuby Ejiofor (ATL) | 96% | 25.2<br><sub>20,11,27,19,20</sub> | 8.7<br><sub>2,1,13,7,9</sub> |  | 5.4<br><sub>4,1,8,4,8</sub> |  | 1.6<br><sub>3,0,0,0,1</sub> |  | 1.0<br><sub>0,0,2,0,2</sub> |  | 0.7 | 0.6 | 1.0 | 15.8 |
| Jock Landale (ATL) | 64% | 19.3<br><sub>4,-,23,11,19</sub> | 8.5<br><sub>2,-,19,7,4</sub> |  | 5.0<br><sub>0,-,8,3,5</sub> |  | 1.6<br><sub>0,-,2,0,1</sub> |  | 0.9<br><sub>0,-,5,1,0</sub> |  | 0.5 | 0.6 | 0.9 | 15.1 |
| Jalen Wilson (ATL) | 38% | 12.9<br><sub>-,-,-,3,-</sub> | 5.3<br><sub>-,-,-,0,-</sub> |  | 2.1<br><sub>-,-,-,0,-</sub> |  | 0.8<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.6 | 8.2 |
| RayJ Dennis (ATL) | 38% | 12.5<br><sub>-,-,-,4,-</sub> | 5.1<br><sub>-,-,-,4,-</sub> |  | 1.9<br><sub>-,-,-,1,-</sub> |  | 2.0<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.2 | 0.9 | 9.0 |
| Dorian Finney-Smith (ATL) | 38% | 11.6<br><sub>-,-,-,4,-</sub> | 2.9<br><sub>-,-,-,0,-</sub> |  | 1.7<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.2 |
| Desmond Bane (ORL) | 99% | 35.2<br><sub>35,34,36,28,31</sub> | 20.7<br><sub>20,19,20,18,22</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>3,2,4,3,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 3.7<br><sub>3,2,4,4,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>3,5,4,4,7</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.3 | 0.5 | 2.5 | 28.3 |
| Anthony Black (ORL) | 99% | 31.3<br><sub>30,25,30,31,31</sub> | 14.4<br><sub>8,5,10,26,7</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>8,4,8,3,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>3,6,6,8,1</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.4<br><sub>0,1,2,5,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.6 | 0.7 | 2.6 | 23.6 |
| Wendell Carter Jr. (ORL) | 100% | 31.0<br><sub>27,31,31,26,21</sub> | 12.3<br><sub>13,18,6,7,11</sub> | 10.5 · – | 8.4<br><sub>7,11,10,7,8</sub> | 7.5 | 2.0<br><sub>2,0,1,0,0</sub> | 1.5 | 0.8<br><sub>1,0,0,1,3</sub> | 0.5 | 0.8 | 0.8 | 1.6 | 22.7 |
| Tristan da Silva (ORL) | 98% | 30.4<br><sub>30,28,32,33,25</sub> | 13.8<br><sub>14,5,15,17,7</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>3,1,3,5,1</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>1,0,2,5,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>4,1,5,3,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.3 | 1.3 | 19.4 |
| Jalen Suggs (ORL) | 99% | 28.5<br><sub>27,21,27,31,26</sub> | 13.4<br><sub>13,3,22,26,11</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>5,6,5,10,3</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>1,3,4,7,7</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>1,1,5,3,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.6 | 0.5 | 3.0 | 22.8 |
| Goga Bitadze (ORL) | 98% | 26.1<br><sub>29,26,28,28,32</sub> | 8.4<br><sub>8,6,6,16,9</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 8.5<br><sub>9,9,11,7,9</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>1,0,2,4,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.5 | 1.4 | 18.9 |
| Kevin Porter Jr. (ORL) | 88% | 21.8<br><sub>14,22,17,21,21</sub> | 12.3<br><sub>5,24,14,10,15</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>4,5,1,5,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>2,3,2,0,6</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 0.8<br><sub>0,3,0,2,2</sub> |  | 1.3 | 0.2 | 2.3 | 20.4 |
| Jevon Carter (ORL) | 91% | 13.8<br><sub>1,6,6,12,19</sub> | 5.2<br><sub>0,0,3,2,9</sub> |  | 1.2<br><sub>0,0,0,1,0</sub> |  | 1.6<br><sub>0,0,1,3,3</sub> |  | 0.8<br><sub>0,0,0,0,2</sub> |  | 0.7 | 0.2 | 0.5 | 8.1 |
| Nikola Vucevic (ORL) | 91% | 13.7<br><sub>8,10,11,13,12</sub> | 5.6<br><sub>0,0,0,4,13</sub> |  | 4.1<br><sub>2,3,5,5,6</sub> |  | 1.4<br><sub>0,0,1,2,2</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.3 | 0.3 | 0.6 | 11.1 |
| Jamal Cain (ORL) | 71% | 11.6<br><sub>1,-,2,4,7</sub> | 4.3<br><sub>0,-,0,3,1</sub> |  | 2.1<br><sub>0,-,0,1,0</sub> |  | 0.5<br><sub>0,-,0,0,0</sub> |  | 0.4<br><sub>0,-,0,1,0</sub> |  | 0.3 | 0.2 | 0.6 | 6.9 |
| Jase Richardson (ORL) | 67% | 11.2<br><sub>1,-,2,4,8</sub> | 4.3<br><sub>0,-,4,4,4</sub> |  | 1.1<br><sub>0,-,0,0,2</sub> |  | 1.2<br><sub>0,-,0,0,2</sub> |  | 0.3<br><sub>0,-,0,0,0</sub> |  | 0.5 | 0.2 | 0.6 | 6.6 |
| Alex Morales (ORL) | 63% | 8.4<br><sub>-,-,-,4,4</sub> | 2.0<br><sub>-,-,-,0,0</sub> |  | 1.3<br><sub>-,-,-,1,0</sub> |  | 0.7<br><sub>-,-,-,0,1</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 4.0 |
| Colin Castleton (ORL) | 58% | 6.4<br><sub>-,-,-,4,3</sub> | 2.4<br><sub>-,-,-,0,3</sub> |  | 1.9<br><sub>-,-,-,1,1</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.1 | 0.1 | 0.4 | 4.8 |

</details>


### CHI @ DAL
Out: Sergio de Larrea (DAL), Kyrie Irving (DAL), Dereck Lively II (DAL), P.J. Washington (DAL), Caleb Wilson (CHI)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 116.2–115.9 | CHI 51% | 1.97 / 2.03 | DAL +0.5 | 231.5 | DAL -6.5 covers 32%; o228.5 57% |
| Expected (weighted by chance each plays) | 116.3–116.3 | CHI 50% | 2.01 / 1.99 | DAL +0.5 | 232.5 | DAL -6.5 covers 33%; o228.5 59% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tarik Biberovic (DAL) | Doubtful | 20% | 8.6 | 3.5 | 1.5 | 0.8 | 0.2 | 0.2 | 0.2 | 0.4 | 5.8 | small |
| Noa Essengue (CHI) | Day-To-Day | 70% | 9.9 | 4.7 | 2.0 | 0.5 | 0.4 | 0.4 | 0.1 | 0.6 | 7.2 | small |

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Norman Powell | 98% | 27.9<br><sub>-,26,-,34,25</sub> | 19.4<br><sub>-,14,-,34,14</sub> | 21.5 · –<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>-,1,-,3,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>-,2,-,2,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.3<br><sub>-,1,-,5,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.2 | 1.9 | 24.7 |
| Matas Buzelis | 99% | 26.7<br><sub>21,26,37,22,28</sub> | 15.2<br><sub>8,10,18,12,19</sub> | 15.5 · –<br><sub>o 45% · u 55%</sub> | 4.8<br><sub>4,2,8,5,3</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>3,5,2,0,4</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>2,2,3,0,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.6 | 1.2 | 1.8 | 22.1 |
| Josh Giddey | 99% | 26.5<br><sub>-,32,26,30,26</sub> | 11.6<br><sub>-,18,9,14,9</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 6.3<br><sub>-,8,3,8,10</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 7.8<br><sub>-,4,11,7,6</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>-,3,1,2,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.5 | 2.5 | 25.8 |
| Isaac Okoro | 99% | 23.9<br><sub>19,34,28,27,26</sub> | 8.6<br><sub>1,9,18,12,15</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>4,3,7,4,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>2,2,2,2,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9<br><sub>0,1,3,0,2</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.8 | 0.4 | 0.8 | 13.2 |
| Jalen Smith | 99% | 23.7<br><sub>18,24,24,29,24</sub> | 11.6<br><sub>2,14,4,4,12</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 7.0<br><sub>5,9,10,7,8</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>1,1,4,3,4</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>0,3,0,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.6 | 0.8 | 1.2 | 20.5 |
| Nic Claxton | 99% | 18.8<br><sub>18,24,24,25,18</sub> | 7.3<br><sub>11,5,15,6,6</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>3,6,5,6,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>0,2,0,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 0.9 | 13.3 |
| Tre Jones | 99% | 18.7<br><sub>24,20,25,18,17</sub> | 11.2<br><sub>10,17,11,13,13</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>5,3,0,3,0</sub> |  | 4.4<br><sub>6,1,5,4,11</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 0.3<br><sub>0,1,0,0,0</sub> |  | 0.9 | 0.1 | 1.3 | 17.9 |
| Patrick Williams | 98% | 16.6<br><sub>18,18,16,22,21</sub> | 6.1<br><sub>5,0,3,10,11</sub> |  | 2.4<br><sub>1,1,0,5,3</sub> |  | 1.2<br><sub>2,3,2,0,0</sub> |  | 0.8<br><sub>1,0,1,2,2</sub> |  | 0.6 | 0.3 | 0.8 | 9.7 |
| Buddy Hield | 98% | 16.2<br><sub>16,22,18,13,16</sub> | 8.6<br><sub>11,10,14,6,16</sub> |  | 2.6<br><sub>1,5,3,2,5</sub> |  | 1.4<br><sub>0,1,1,1,3</sub> |  | 1.5<br><sub>3,1,4,2,4</sub> |  | 0.6 | 0.2 | 0.8 | 12.6 |
| Jordan Hawkins | 91% | 11.2<br><sub>12,-,28,-,-</sub> | 5.1<br><sub>3,-,19,-,-</sub> |  | 1.3<br><sub>1,-,1,-,-</sub> |  | 0.8<br><sub>3,-,0,-,-</sub> |  | 0.7<br><sub>0,-,3,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 7.2 |
| Leonard Miller | 58% | 8.5<br><sub>12,-,-,-,7</sub> | 4.3<br><sub>2,-,-,-,7</sub> |  | 2.2<br><sub>2,-,-,-,3</sub> |  | 0.6<br><sub>1,-,-,-,0</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.2 | 0.3 | 0.5 | 7.0 |
| Dailyn Swain | 52% | 8.0<br><sub>24,-,-,-,13</sub> | 3.7<br><sub>12,-,-,-,2</sub> |  | 1.1<br><sub>2,-,-,-,3</sub> |  | 1.3<br><sub>3,-,-,-,5</sub> |  | 0.2<br><sub>2,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.6 | 6.1 |
| Zach Collins | 52% | 7.6<br><sub>12,-,-,-,6</sub> | 3.3<br><sub>7,-,-,-,2</sub> |  | 2.1<br><sub>1,-,-,-,5</sub> |  | 0.8<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>1,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.4 | 6.2 |
| Jaylin Sellers | 88% | 7.2<br><sub>26,-,-,-,-</sub> | 3.4<br><sub>13,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 1.1<br><sub>3,-,-,-,-</sub> |  | 0.4<br><sub>3,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.3 |
| Tobe Awaka | 48% | 6.5<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.3 | 5.3 |
| Orlando Robinson | 25% | 6.4<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.2 |
| Drew Peterson | 52% | 5.6<br><sub>-,-,-,-,5</sub> | 1.9<br><sub>-,-,-,-,2</sub> |  | 1.1<br><sub>-,-,-,-,2</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.2 | 3.4 |

</details>

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg | 99% | 37.8<br><sub>41,37,38,41,39</sub> | 29.5<br><sub>38,25,35,35,19</sub> | 29.5 · –<br><sub>o 49% · u 51%</sub> | 7.6<br><sub>7,8,7,7,13</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 8.5<br><sub>8,10,11,13,13</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>2,0,2,1,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 2.0 | 1.1 | 3.5 | 45.6 |
| Daniel Gafford | 99% | 30.2<br><sub>33,31,29,30,27</sub> | 14.5<br><sub>32,22,16,9,18</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 8.7<br><sub>11,9,11,7,8</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>5,1,1,3,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.3<br><sub>3,2,1,0,0</sub> |  | 1.2 | 1.8 | 1.5 | 25.3 |
| Caleb Martin | 99% | 29.1<br><sub>-,16,28,36,24</sub> | 8.7<br><sub>-,7,4,11,2</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>-,3,2,4,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 3.1<br><sub>-,2,4,2,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.0<br><sub>-,1,0,2,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.4 | 0.4 | 1.1 | 16.1 |
| Santi Aldama | 99% | 28.0<br><sub>32,21,15,15,39</sub> | 13.1<br><sub>5,10,3,10,23</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 6.1<br><sub>11,3,1,1,9</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 2.4<br><sub>3,1,3,0,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>1,2,0,1,3</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.6 | 1.2 | 21.6 |
| Zaccharie Risacher | 99% | 27.3<br><sub>23,15,28,26,22</sub> | 10.9<br><sub>6,3,18,13,12</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>4,1,2,3,3</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>2,1,0,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.1<br><sub>0,1,2,1,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.8 | 1.1 | 17.0 |
| Naji Marshall | 98% | 26.5<br><sub>5,19,19,29,25</sub> | 13.3<br><sub>0,9,3,24,15</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>1,1,3,0,4</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 3.1<br><sub>0,1,2,1,1</sub> |  | 1.0<br><sub>0,1,0,3,1</sub> |  | 1.4 | 0.1 | 1.5 | 19.8 |
| Morez Johnson Jr. | 99% | 20.2<br><sub>14,18,22,30,8</sub> | 8.0<br><sub>4,9,2,12,3</sub> |  | 4.4<br><sub>2,2,8,9,2</sub> |  | 1.8<br><sub>1,2,1,1,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.3 | 1.1 | 14.1 |
| Walter Clayton Jr. | 98% | 18.9<br><sub>5,4,21,9,15</sub> | 8.2<br><sub>0,8,16,5,11</sub> |  | 2.2<br><sub>0,0,2,0,1</sub> |  | 3.0<br><sub>1,0,1,2,4</sub> |  | 1.1<br><sub>0,2,2,1,3</sub> |  | 0.7 | 0.2 | 1.3 | 13.4 |
| Max Christie | 99% | 18.0<br><sub>17,14,12,4,12</sub> | 7.0<br><sub>3,3,6,0,3</sub> |  | 2.2<br><sub>2,1,1,1,1</sub> |  | 1.0<br><sub>0,1,0,0,0</sub> |  | 1.0<br><sub>1,1,2,0,1</sub> |  | 0.6 | 0.3 | 0.7 | 10.1 |
| Marcus Sasser | 52% | 13.1<br><sub>-,-,1,-,9</sub> | 4.7<br><sub>-,-,0,-,0</sub> |  | 1.1<br><sub>-,-,0,-,0</sub> |  | 1.5<br><sub>-,-,0,-,0</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.5 | 0.1 | 0.6 | 7.4 |
| Moussa Cisse | 58% | 11.9<br><sub>-,2,1,-,19</sub> | 3.6<br><sub>-,0,2,-,2</sub> |  | 4.9<br><sub>-,1,0,-,9</sub> |  | 0.4<br><sub>-,0,0,-,0</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.4 | 1.0 | 0.6 | 8.8 |
| Tobi Lawal | 52% | 7.4<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.5 |

</details>


### LAL @ DEN
Out: Trevon Brazile (DEN), Cam Whitmore (DEN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jake LaRavia 3PM under 0.5 | LAL @ DEN | draftkings | 2.65 | 2.62 | 2.11 | 47.3% | 35.3% | 38.1% | +1.0% | +25.4% | 0.1% |
| Austin Reaves PA under 30.5 | LAL @ DEN | draftkings | 1.94 | 1.94 | 1.59 | 62.7% | 48.1% | 51.5% | +0.2% | +21.9% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 118.5–117.7 | LAL 53% | 1.90 / 2.11 | DEN +1.5 | 235.5 | DEN -4.5 covers 36%; o231.5 60% |
| Expected (weighted by chance each plays) | 118.8–118.1 | LAL 52% | 1.93 / 2.08 | DEN +1.5 | 237.5 | DEN -4.5 covers 35%; o231.5 61% |
| if Matisse Thybulle plays | 118.6–118.1 | LAL 51% | 1.94 / 2.06 | DEN +0.5 | 236.5 | DEN -4.5 covers 37%; o231.5 61% |
| if Rui Hachimura plays | 118.5–117.7 | LAL 53% | 1.90 / 2.11 | DEN +1.5 | 235.5 | DEN -4.5 covers 36%; o231.5 60% |
| if Derrick Jones Jr. plays | 118.5–117.7 | LAL 53% | 1.90 / 2.11 | DEN +1.5 | 235.5 | DEN -4.5 covers 36%; o231.5 60% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Matisse Thybulle (LAL) | Day-To-Day | 70% | 21.6 | 6.3 | 2.6 | 1.1 | 0.9 | 1.8 | 0.5 | 0.7 | 10.1 | full tables below |
| Rui Hachimura (DEN) | Questionable | 55% | 25.4 | 10.9 | 4.4 | 1.2 | 1.5 | 0.7 | 0.3 | 0.9 | 16.5 | full tables below |
| Kris Dunn (DEN) | Questionable | 55% | 17.3 | 4.6 | 2.5 | 2.4 | 0.3 | 1.1 | 0.2 | 1.0 | 9.5 | small |
| Derrick Jones Jr. (DEN) | Questionable | 55% | 24.7 | 9.1 | 3.6 | 1.1 | 1.0 | 1.0 | 0.7 | 0.9 | 13.8 | full tables below |

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic | 99% | 37.7<br><sub>38,37,-,-,35</sub> | 33.7<br><sub>45,27,-,-,42</sub> | 32.5 · –<br><sub>o 48% · u 52%</sub> | 6.9<br><sub>12,10,-,-,4</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 8.2<br><sub>11,8,-,-,4</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>7,3,-,-,8</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.8 | 0.5 | 4.3 | 48.9 |
| Austin Reaves | 99% | 37.6<br><sub>38,39,35,36,39</sub> | 23.1<br><sub>19,26,34,31,35</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>4,5,3,3,10</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>4,6,7,10,4</sub> | 6.5<br><sub>o 41% · u 59%</sub> | 2.3<br><sub>2,2,0,1,5</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.3 | 3.0 | 33.2 |
| Walker Kessler | 99% | 33.6<br><sub>32,33,35,34,34</sub> | 11.4<br><sub>11,6,12,10,7</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 11.8<br><sub>10,11,12,10,12</sub> | 11.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>0,6,4,2,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.9 | 2.0 | 1.4 | 25.5 |
| Quentin Grimes | 99% | 31.5<br><sub>32,21,39,40,32</sub> | 12.9<br><sub>14,14,24,19,14</sub> |  | 3.5<br><sub>2,1,2,8,4</sub> |  | 2.9<br><sub>4,2,3,5,1</sub> |  | 1.8<br><sub>2,2,2,5,3</sub> |  | 0.8 | 0.3 | 1.5 | 19.3 |
| Jake LaRavia | 99% | 26.1<br><sub>19,21,24,29,28</sub> | 7.2<br><sub>2,11,2,15,6</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>4,2,4,8,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>2,1,3,3,4</sub> |  | 0.7<br><sub>0,2,0,2,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 1.2 | 0.6 | 0.8 | 13.6 |
| Sandro Mamukelashvili | 99% | 17.8<br><sub>17,14,17,22,17</sub> | 7.3<br><sub>7,6,10,9,4</sub> |  | 3.5<br><sub>2,6,1,3,0</sub> |  | 1.3<br><sub>1,0,0,1,3</sub> |  | 0.9<br><sub>1,1,2,0,0</sub> |  | 0.6 | 0.4 | 0.6 | 12.1 |
| Ziaire Williams | 99% | 17.0<br><sub>25,26,21,17,13</sub> | 6.2<br><sub>20,17,5,4,3</sub> |  | 2.1<br><sub>4,3,2,3,3</sub> |  | 1.0<br><sub>1,2,0,3,0</sub> |  | 0.9<br><sub>5,5,1,0,1</sub> |  | 0.7 | 0.2 | 0.5 | 9.3 |
| Collin Sexton | 99% | 15.3<br><sub>12,11,20,18,11</sub> | 8.3<br><sub>9,7,16,9,6</sub> |  | 1.7<br><sub>3,1,3,1,1</sub> |  | 1.8<br><sub>2,0,2,4,1</sub> |  | 0.8<br><sub>0,1,1,3,0</sub> |  | 0.6 | 0.1 | 1.1 | 11.7 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.1 |
| Arthur Kaluma | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.1 |
| Jarred Vanderbilt | 64% | 8.5<br><sub>9,9,-,4,-</sub> | 1.9<br><sub>0,0,-,2,-</sub> |  | 2.4<br><sub>3,0,-,3,-</sub> |  | 0.6<br><sub>0,1,-,0,-</sub> |  | 0.0<br><sub>0,0,-,0,-</sub> |  | 0.4 | 0.2 | 0.3 | 4.9 |
| Carson Cooper | 38% | 8.3<br><sub>-,-,13,-,-</sub> | 2.6<br><sub>-,-,4,-,-</sub> |  | 2.4<br><sub>-,-,4,-,-</sub> |  | 0.9<br><sub>-,-,4,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 6.0 |
| Adou Thiero | 72% | 8.2<br><sub>6,4,9,11,8</sub> | 2.5<br><sub>0,0,2,3,4</sub> |  | 1.8<br><sub>0,1,2,1,1</sub> |  | 0.5<br><sub>0,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.4 | 0.4 | 4.7 |
| Kevon Looney | 16% | 7.0<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.4 |
| Cameron Carr | 38% | 6.9<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Jaden Hardy | 16% | 6.5<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.5 |
| Chris Manon | 52% | 5.8<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 2.9 |

</details>

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 37.5<br><sub>31,37,32,33,39</sub> | 24.6<br><sub>15,17,31,20,33</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>3,2,5,2,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 6.1<br><sub>6,7,4,2,10</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.9<br><sub>1,1,5,2,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.7 | 2.7 | 35.0 |
| Nikola Jokic | 99% | 37.1<br><sub>35,32,30,34,39</sub> | 25.8<br><sub>30,18,19,30,29</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 11.4<br><sub>13,4,5,5,11</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 9.7<br><sub>10,7,10,6,9</sub> | 8.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>2,2,0,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.6 | 0.8 | 4.0 | 46.9 |
| Christian Braun | 99% | 33.8<br><sub>34,30,29,32,33</sub> | 13.2<br><sub>7,10,19,9,6</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>2,4,2,7,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>2,4,2,1,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>1,1,3,1,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.4 | 1.2 | 20.5 |
| Cameron Johnson | 99% | 30.2<br><sub>18,21,23,26,27</sub> | 13.6<br><sub>3,13,13,9,8</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>3,1,5,3,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>2,0,8,2,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>1,3,2,1,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.2 | 0.3 | 1.2 | 19.7 |
| DeMar DeRozan | 98% | 22.7<br><sub>30,23,21,22,21</sub> | 11.4<br><sub>19,15,9,17,12</sub> |  | 2.2<br><sub>5,2,1,4,4</sub> |  | 2.7<br><sub>2,3,4,1,4</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.7 | 0.2 | 1.2 | 16.4 |
| Julian Strawther | 91% | 19.0<br><sub>14,23,16,16,22</sub> | 9.6<br><sub>7,17,17,10,10</sub> |  | 2.5<br><sub>6,5,5,1,1</sub> |  | 1.6<br><sub>2,2,1,4,2</sub> |  | 1.3<br><sub>2,3,2,0,2</sub> |  | 0.6 | 0.1 | 0.9 | 13.6 |
| Marvin Bagley III | 99% | 18.1<br><sub>13,12,15,14,20</sub> | 8.2<br><sub>9,5,8,10,6</sub> |  | 4.9<br><sub>4,3,2,1,5</sub> |  | 0.8<br><sub>0,0,0,2,0</sub> |  | 0.5<br><sub>1,1,0,2,0</sub> |  | 0.5 | 0.5 | 0.8 | 14.0 |
| Spencer Jones | 96% | 14.9<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.5 | 6.0 |
| Ryan Nembhard | 88% | 13.2<br><sub>17,11,16,15,9</sub> | 4.2<br><sub>11,0,5,5,0</sub> |  | 1.3<br><sub>1,2,0,2,2</sub> |  | 2.4<br><sub>3,2,3,3,2</sub> |  | 0.3<br><sub>1,0,1,1,0</sub> |  | 0.5 | 0.1 | 1.0 | 7.9 |
| Bryce Hopkins | 52% | 12.2<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.6 | 6.2 |
| Tyus Jones | 52% | 8.7<br><sub>-,4,3,-,-</sub> | 2.1<br><sub>-,0,0,-,-</sub> |  | 0.8<br><sub>-,0,0,-,-</sub> |  | 1.5<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.4 |
| Alpha Diallo | 52% | 8.2<br><sub>-,4,3,-,-</sub> | 2.7<br><sub>-,2,0,-,-</sub> |  | 1.2<br><sub>-,1,1,-,-</sub> |  | 0.5<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 4.3 |
| DaRon Holmes II | 52% | 7.0<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 4.4 |

</details>

<details><summary>if Derrick Jones Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray (DEN) | 99% | 37.5<br><sub>31,37,32,33,39</sub> | 23.6<br><sub>15,17,31,20,33</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>3,2,5,2,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 6.1<br><sub>6,7,4,2,10</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.9<br><sub>1,1,5,2,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.7 | 2.6 | 34.0 |
| Nikola Jokic (DEN) | 99% | 37.1<br><sub>35,32,30,34,39</sub> | 24.8<br><sub>30,18,19,30,29</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 11.4<br><sub>13,4,5,5,11</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 9.7<br><sub>10,7,10,6,9</sub> | 8.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>2,2,0,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.6 | 0.8 | 4.0 | 45.9 |
| Christian Braun (DEN) | 99% | 33.8<br><sub>34,30,29,32,33</sub> | 12.7<br><sub>7,10,19,9,6</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>2,4,2,7,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>2,4,2,1,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>1,1,3,1,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.4 | 1.2 | 20.0 |
| Cameron Johnson (DEN) | 99% | 30.2<br><sub>18,21,23,26,27</sub> | 13.2<br><sub>3,13,13,9,8</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>3,1,5,3,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>2,0,8,2,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>1,3,2,1,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.1 | 0.3 | 1.2 | 19.2 |
| Derrick Jones Jr. (DEN) | 100% | 24.7<br><sub>33,30,25,32,20</sub> | 9.1<br><sub>27,9,6,16,8</sub> | 8.5 · – | 3.6<br><sub>7,5,6,3,3</sub> | 3.5 | 1.1<br><sub>0,1,3,0,0</sub> |  | 1.0<br><sub>4,0,0,4,0</sub> | 0.5 | 1.0 | 0.7 | 0.9 | 13.8 |
| DeMar DeRozan (DEN) | 98% | 22.7<br><sub>30,23,21,22,21</sub> | 11.0<br><sub>19,15,9,17,12</sub> |  | 2.3<br><sub>5,2,1,4,4</sub> |  | 2.7<br><sub>2,3,4,1,4</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.7 | 0.2 | 1.2 | 15.9 |
| Julian Strawther (DEN) | 91% | 19.0<br><sub>14,23,16,16,22</sub> | 9.2<br><sub>7,17,17,10,10</sub> |  | 2.5<br><sub>6,5,5,1,1</sub> |  | 1.6<br><sub>2,2,1,4,2</sub> |  | 1.2<br><sub>2,3,2,0,2</sub> |  | 0.6 | 0.1 | 0.9 | 13.2 |
| Marvin Bagley III (DEN) | 99% | 18.1<br><sub>13,12,15,14,20</sub> | 7.9<br><sub>9,5,8,10,6</sub> |  | 5.0<br><sub>4,3,2,1,5</sub> |  | 0.8<br><sub>0,0,0,2,0</sub> |  | 0.5<br><sub>1,1,0,2,0</sub> |  | 0.5 | 0.5 | 0.8 | 13.7 |
| Spencer Jones (DEN) | 96% | 14.8<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.5 | 5.9 |
| Ryan Nembhard (DEN) | 88% | 13.2<br><sub>17,11,16,15,9</sub> | 4.0<br><sub>11,0,5,5,0</sub> |  | 1.3<br><sub>1,2,0,2,2</sub> |  | 2.4<br><sub>3,2,3,3,2</sub> |  | 0.3<br><sub>1,0,1,1,0</sub> |  | 0.5 | 0.1 | 1.0 | 7.7 |
| Bryce Hopkins (DEN) | 52% | 12.1<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 6.0 |
| Tyus Jones (DEN) | 52% | 8.8<br><sub>-,4,3,-,-</sub> | 2.0<br><sub>-,0,0,-,-</sub> |  | 0.8<br><sub>-,0,0,-,-</sub> |  | 1.5<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.3 |
| Alpha Diallo (DEN) | 52% | 8.3<br><sub>-,4,3,-,-</sub> | 2.6<br><sub>-,2,0,-,-</sub> |  | 1.2<br><sub>-,1,1,-,-</sub> |  | 0.5<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 4.3 |
| DaRon Holmes II (DEN) | 52% | 7.0<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 4.3 |
| Luka Doncic (LAL) | 99% | 37.8<br><sub>38,37,-,-,35</sub> | 33.6<br><sub>45,27,-,-,42</sub> | 32.5 · –<br><sub>o 48% · u 52%</sub> | 6.9<br><sub>12,10,-,-,4</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 8.2<br><sub>11,8,-,-,4</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>7,3,-,-,8</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.8 | 0.5 | 4.4 | 48.7 |
| Austin Reaves (LAL) | 99% | 37.6<br><sub>38,39,35,36,39</sub> | 23.1<br><sub>19,26,34,31,35</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>4,5,3,3,10</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>4,6,7,10,4</sub> | 6.5<br><sub>o 41% · u 59%</sub> | 2.3<br><sub>2,2,0,1,5</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.3 | 3.0 | 33.2 |
| Walker Kessler (LAL) | 99% | 33.6<br><sub>32,33,35,34,34</sub> | 11.4<br><sub>11,6,12,10,7</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 11.8<br><sub>10,11,12,10,12</sub> | 11.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>0,6,4,2,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.9 | 2.0 | 1.4 | 25.4 |
| Quentin Grimes (LAL) | 99% | 31.5<br><sub>32,21,39,40,32</sub> | 12.9<br><sub>14,14,24,19,14</sub> |  | 3.5<br><sub>2,1,2,8,4</sub> |  | 2.9<br><sub>4,2,3,5,1</sub> |  | 1.8<br><sub>2,2,2,5,3</sub> |  | 0.8 | 0.3 | 1.5 | 19.4 |
| Jake LaRavia (LAL) | 99% | 26.2<br><sub>19,21,24,29,28</sub> | 7.1<br><sub>2,11,2,15,6</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>4,2,4,8,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>2,1,3,3,4</sub> |  | 0.7<br><sub>0,2,0,2,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 1.2 | 0.6 | 0.8 | 13.6 |
| Sandro Mamukelashvili (LAL) | 99% | 17.8<br><sub>17,14,17,22,17</sub> | 7.2<br><sub>7,6,10,9,4</sub> |  | 3.5<br><sub>2,6,1,3,0</sub> |  | 1.3<br><sub>1,0,0,1,3</sub> |  | 0.9<br><sub>1,1,2,0,0</sub> |  | 0.6 | 0.4 | 0.6 | 12.0 |
| Ziaire Williams (LAL) | 99% | 17.1<br><sub>25,26,21,17,13</sub> | 6.3<br><sub>20,17,5,4,3</sub> |  | 2.2<br><sub>4,3,2,3,3</sub> |  | 1.0<br><sub>1,2,0,3,0</sub> |  | 0.9<br><sub>5,5,1,0,1</sub> |  | 0.7 | 0.2 | 0.5 | 9.4 |
| Collin Sexton (LAL) | 99% | 15.4<br><sub>12,11,20,18,11</sub> | 8.3<br><sub>9,7,16,9,6</sub> |  | 1.7<br><sub>3,1,3,1,1</sub> |  | 1.8<br><sub>2,0,2,4,1</sub> |  | 0.8<br><sub>0,1,1,3,0</sub> |  | 0.6 | 0.1 | 1.1 | 11.8 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| AK Okereke (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Jarred Vanderbilt (LAL) | 64% | 8.6<br><sub>9,9,-,4,-</sub> | 1.9<br><sub>0,0,-,2,-</sub> |  | 2.4<br><sub>3,0,-,3,-</sub> |  | 0.6<br><sub>0,1,-,0,-</sub> |  | 0.0<br><sub>0,0,-,0,-</sub> |  | 0.4 | 0.2 | 0.3 | 5.0 |
| Carson Cooper (LAL) | 38% | 8.1<br><sub>-,-,13,-,-</sub> | 2.5<br><sub>-,-,4,-,-</sub> |  | 2.3<br><sub>-,-,4,-,-</sub> |  | 0.9<br><sub>-,-,4,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.8 |
| Adou Thiero (LAL) | 72% | 8.1<br><sub>6,4,9,11,8</sub> | 2.5<br><sub>0,0,2,3,4</sub> |  | 1.8<br><sub>0,1,2,1,1</sub> |  | 0.5<br><sub>0,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.4 | 0.4 | 4.7 |
| Kevon Looney (LAL) | 16% | 6.9<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.4 |
| Cameron Carr (LAL) | 38% | 6.8<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Jaden Hardy (LAL) | 16% | 6.4<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.5 |
| Chris Manon (LAL) | 52% | 5.8<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 2.9 |

</details>

<details><summary>if Rui Hachimura plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray (DEN) | 99% | 37.5<br><sub>31,37,32,33,39</sub> | 23.4<br><sub>15,17,31,20,33</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>3,2,5,2,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 6.1<br><sub>6,7,4,2,10</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.9<br><sub>1,1,5,2,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.7 | 2.6 | 33.7 |
| Nikola Jokic (DEN) | 99% | 37.1<br><sub>35,32,30,34,39</sub> | 24.5<br><sub>30,18,19,30,29</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 11.4<br><sub>13,4,5,5,11</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 9.7<br><sub>10,7,10,6,9</sub> | 8.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>2,2,0,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.6 | 0.8 | 4.0 | 45.5 |
| Christian Braun (DEN) | 99% | 33.8<br><sub>34,30,29,32,33</sub> | 12.6<br><sub>7,10,19,9,6</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>2,4,2,7,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>2,4,2,1,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>1,1,3,1,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.4 | 1.2 | 19.9 |
| Cameron Johnson (DEN) | 99% | 30.2<br><sub>18,21,23,26,27</sub> | 13.0<br><sub>3,13,13,9,8</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>3,1,5,3,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>2,0,8,2,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>1,3,2,1,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.2 | 0.3 | 1.2 | 19.1 |
| Rui Hachimura (DEN) | 100% | 25.4<br><sub>-,24,30,33,19</sub> | 10.9<br><sub>-,7,16,14,6</sub> | 11.5 · – | 4.4<br><sub>-,2,11,8,6</sub> | 5.5 | 1.2<br><sub>-,0,0,1,0</sub> | 1.5 | 1.5<br><sub>-,1,3,2,2</sub> | 1.5 | 0.7 | 0.3 | 0.9 | 16.5 |
| DeMar DeRozan (DEN) | 98% | 22.7<br><sub>30,23,21,22,21</sub> | 10.9<br><sub>19,15,9,17,12</sub> |  | 2.2<br><sub>5,2,1,4,4</sub> |  | 2.7<br><sub>2,3,4,1,4</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.7 | 0.2 | 1.2 | 15.8 |
| Julian Strawther (DEN) | 91% | 19.0<br><sub>14,23,16,16,22</sub> | 9.1<br><sub>7,17,17,10,10</sub> |  | 2.5<br><sub>6,5,5,1,1</sub> |  | 1.6<br><sub>2,2,1,4,2</sub> |  | 1.2<br><sub>2,3,2,0,2</sub> |  | 0.6 | 0.1 | 0.9 | 13.2 |
| Marvin Bagley III (DEN) | 99% | 18.1<br><sub>13,12,15,14,20</sub> | 7.9<br><sub>9,5,8,10,6</sub> |  | 5.0<br><sub>4,3,2,1,5</sub> |  | 0.8<br><sub>0,0,0,2,0</sub> |  | 0.5<br><sub>1,1,0,2,0</sub> |  | 0.5 | 0.5 | 0.8 | 13.7 |
| Spencer Jones (DEN) | 96% | 14.9<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.5 | 5.9 |
| Ryan Nembhard (DEN) | 88% | 13.2<br><sub>17,11,16,15,9</sub> | 4.0<br><sub>11,0,5,5,0</sub> |  | 1.3<br><sub>1,2,0,2,2</sub> |  | 2.4<br><sub>3,2,3,3,2</sub> |  | 0.3<br><sub>1,0,1,1,0</sub> |  | 0.5 | 0.1 | 1.0 | 7.6 |
| Bryce Hopkins (DEN) | 52% | 12.1<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 6.0 |
| Tyus Jones (DEN) | 52% | 8.8<br><sub>-,4,3,-,-</sub> | 2.0<br><sub>-,0,0,-,-</sub> |  | 0.8<br><sub>-,0,0,-,-</sub> |  | 1.5<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.3 |
| Alpha Diallo (DEN) | 52% | 8.3<br><sub>-,4,3,-,-</sub> | 2.6<br><sub>-,2,0,-,-</sub> |  | 1.2<br><sub>-,1,1,-,-</sub> |  | 0.5<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 4.2 |
| DaRon Holmes II (DEN) | 52% | 7.0<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 4.3 |
| Luka Doncic (LAL) | 99% | 37.7<br><sub>38,37,-,-,35</sub> | 33.7<br><sub>45,27,-,-,42</sub> | 32.5 · –<br><sub>o 48% · u 52%</sub> | 6.9<br><sub>12,10,-,-,4</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 8.2<br><sub>11,8,-,-,4</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>7,3,-,-,8</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.8 | 0.5 | 4.3 | 48.9 |
| Austin Reaves (LAL) | 99% | 37.6<br><sub>38,39,35,36,39</sub> | 23.1<br><sub>19,26,34,31,35</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>4,5,3,3,10</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>4,6,7,10,4</sub> | 6.5<br><sub>o 41% · u 59%</sub> | 2.3<br><sub>2,2,0,1,5</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.3 | 3.0 | 33.2 |
| Walker Kessler (LAL) | 99% | 33.6<br><sub>32,33,35,34,34</sub> | 11.4<br><sub>11,6,12,10,7</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 11.8<br><sub>10,11,12,10,12</sub> | 11.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>0,6,4,2,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.9 | 2.0 | 1.4 | 25.5 |
| Quentin Grimes (LAL) | 99% | 31.6<br><sub>32,21,39,40,32</sub> | 12.9<br><sub>14,14,24,19,14</sub> |  | 3.5<br><sub>2,1,2,8,4</sub> |  | 2.9<br><sub>4,2,3,5,1</sub> |  | 1.8<br><sub>2,2,2,5,3</sub> |  | 0.8 | 0.3 | 1.5 | 19.3 |
| Jake LaRavia (LAL) | 99% | 26.2<br><sub>19,21,24,29,28</sub> | 7.2<br><sub>2,11,2,15,6</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>4,2,4,8,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>2,1,3,3,4</sub> |  | 0.7<br><sub>0,2,0,2,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 1.2 | 0.5 | 0.8 | 13.6 |
| Sandro Mamukelashvili (LAL) | 99% | 17.8<br><sub>17,14,17,22,17</sub> | 7.3<br><sub>7,6,10,9,4</sub> |  | 3.5<br><sub>2,6,1,3,0</sub> |  | 1.3<br><sub>1,0,0,1,3</sub> |  | 0.9<br><sub>1,1,2,0,0</sub> |  | 0.6 | 0.4 | 0.6 | 12.1 |
| Ziaire Williams (LAL) | 99% | 17.1<br><sub>25,26,21,17,13</sub> | 6.2<br><sub>20,17,5,4,3</sub> |  | 2.2<br><sub>4,3,2,3,3</sub> |  | 1.0<br><sub>1,2,0,3,0</sub> |  | 0.9<br><sub>5,5,1,0,1</sub> |  | 0.8 | 0.2 | 0.5 | 9.4 |
| Collin Sexton (LAL) | 99% | 15.3<br><sub>12,11,20,18,11</sub> | 8.3<br><sub>9,7,16,9,6</sub> |  | 1.7<br><sub>3,1,3,1,1</sub> |  | 1.8<br><sub>2,0,2,4,1</sub> |  | 0.8<br><sub>0,1,1,3,0</sub> |  | 0.6 | 0.1 | 1.1 | 11.7 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| AK Okereke (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Jarred Vanderbilt (LAL) | 64% | 8.6<br><sub>9,9,-,4,-</sub> | 1.9<br><sub>0,0,-,2,-</sub> |  | 2.4<br><sub>3,0,-,3,-</sub> |  | 0.6<br><sub>0,1,-,0,-</sub> |  | 0.0<br><sub>0,0,-,0,-</sub> |  | 0.4 | 0.2 | 0.3 | 4.9 |
| Adou Thiero (LAL) | 72% | 8.2<br><sub>6,4,9,11,8</sub> | 2.5<br><sub>0,0,2,3,4</sub> |  | 1.8<br><sub>0,1,2,1,1</sub> |  | 0.5<br><sub>0,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.4 | 0.4 | 4.8 |
| Carson Cooper (LAL) | 38% | 8.1<br><sub>-,-,13,-,-</sub> | 2.6<br><sub>-,-,4,-,-</sub> |  | 2.3<br><sub>-,-,4,-,-</sub> |  | 0.9<br><sub>-,-,4,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.8 |
| Kevon Looney (LAL) | 16% | 7.1<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.5 |
| Cameron Carr (LAL) | 38% | 6.9<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Jaden Hardy (LAL) | 16% | 6.4<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.0 | 0.3 | 4.5 |
| Chris Manon (LAL) | 52% | 5.8<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 2.9 |

</details>

<details><summary>if Matisse Thybulle plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray (DEN) | 99% | 37.6<br><sub>31,37,32,33,39</sub> | 24.7<br><sub>15,17,31,20,33</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>3,2,5,2,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 6.1<br><sub>6,7,4,2,10</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.9<br><sub>1,1,5,2,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.7 | 2.7 | 35.1 |
| Nikola Jokic (DEN) | 99% | 37.1<br><sub>35,32,30,34,39</sub> | 25.9<br><sub>30,18,19,30,29</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 11.3<br><sub>13,4,5,5,11</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 9.7<br><sub>10,7,10,6,9</sub> | 8.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>2,2,0,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.6 | 0.8 | 4.0 | 46.9 |
| Christian Braun (DEN) | 99% | 33.8<br><sub>34,30,29,32,33</sub> | 13.3<br><sub>7,10,19,9,6</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>2,4,2,7,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>2,4,2,1,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>1,1,3,1,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.4 | 1.2 | 20.5 |
| Cameron Johnson (DEN) | 99% | 30.1<br><sub>18,21,23,26,27</sub> | 13.6<br><sub>3,13,13,9,8</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>3,1,5,3,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>2,0,8,2,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>1,3,2,1,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.2 | 0.3 | 1.2 | 19.7 |
| DeMar DeRozan (DEN) | 98% | 22.6<br><sub>30,23,21,22,21</sub> | 11.4<br><sub>19,15,9,17,12</sub> |  | 2.2<br><sub>5,2,1,4,4</sub> |  | 2.7<br><sub>2,3,4,1,4</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.7 | 0.2 | 1.2 | 16.3 |
| Julian Strawther (DEN) | 91% | 19.1<br><sub>14,23,16,16,22</sub> | 9.6<br><sub>7,17,17,10,10</sub> |  | 2.5<br><sub>6,5,5,1,1</sub> |  | 1.6<br><sub>2,2,1,4,2</sub> |  | 1.3<br><sub>2,3,2,0,2</sub> |  | 0.6 | 0.1 | 0.9 | 13.6 |
| Marvin Bagley III (DEN) | 99% | 18.2<br><sub>13,12,15,14,20</sub> | 8.3<br><sub>9,5,8,10,6</sub> |  | 5.0<br><sub>4,3,2,1,5</sub> |  | 0.8<br><sub>0,0,0,2,0</sub> |  | 0.5<br><sub>1,1,0,2,0</sub> |  | 0.5 | 0.5 | 0.8 | 14.1 |
| Spencer Jones (DEN) | 96% | 14.9<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.5 | 6.1 |
| Ryan Nembhard (DEN) | 88% | 13.2<br><sub>17,11,16,15,9</sub> | 4.2<br><sub>11,0,5,5,0</sub> |  | 1.3<br><sub>1,2,0,2,2</sub> |  | 2.4<br><sub>3,2,3,3,2</sub> |  | 0.3<br><sub>1,0,1,1,0</sub> |  | 0.5 | 0.1 | 1.0 | 7.8 |
| Bryce Hopkins (DEN) | 52% | 12.2<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 6.2 |
| Tyus Jones (DEN) | 52% | 8.7<br><sub>-,4,3,-,-</sub> | 2.1<br><sub>-,0,0,-,-</sub> |  | 0.8<br><sub>-,0,0,-,-</sub> |  | 1.5<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.4 |
| Alpha Diallo (DEN) | 52% | 8.3<br><sub>-,4,3,-,-</sub> | 2.7<br><sub>-,2,0,-,-</sub> |  | 1.2<br><sub>-,1,1,-,-</sub> |  | 0.5<br><sub>-,0,0,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 4.4 |
| DaRon Holmes II (DEN) | 52% | 7.0<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 4.5 |
| Luka Doncic (LAL) | 99% | 36.6<br><sub>38,37,-,-,35</sub> | 31.4<br><sub>45,27,-,-,42</sub> | 32.5 · –<br><sub>o 48% · u 52%</sub> | 6.8<br><sub>12,10,-,-,4</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 8.2<br><sub>11,8,-,-,4</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>7,3,-,-,8</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.8 | 0.5 | 4.3 | 46.4 |
| Austin Reaves (LAL) | 99% | 36.3<br><sub>38,39,35,36,39</sub> | 22.6<br><sub>19,26,34,31,35</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>4,5,3,3,10</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>4,6,7,10,4</sub> | 6.5<br><sub>o 41% · u 59%</sub> | 2.2<br><sub>2,2,0,1,5</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.3 | 2.9 | 32.5 |
| Walker Kessler (LAL) | 99% | 31.3<br><sub>32,33,35,34,34</sub> | 11.2<br><sub>11,6,12,10,7</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 11.2<br><sub>10,11,12,10,12</sub> | 11.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>0,6,4,2,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.9 | 1.5 | 24.5 |
| Quentin Grimes (LAL) | 99% | 28.4<br><sub>32,21,39,40,32</sub> | 11.9<br><sub>14,14,24,19,14</sub> |  | 3.2<br><sub>2,1,2,8,4</sub> |  | 2.8<br><sub>4,2,3,5,1</sub> |  | 1.6<br><sub>2,2,2,5,3</sub> |  | 0.7 | 0.3 | 1.5 | 17.9 |
| Jake LaRavia (LAL) | 99% | 24.3<br><sub>19,21,24,29,28</sub> | 7.1<br><sub>2,11,2,15,6</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 4.1<br><sub>4,2,4,8,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>2,1,3,3,4</sub> |  | 0.7<br><sub>0,2,0,2,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 1.1 | 0.5 | 0.8 | 13.0 |
| Matisse Thybulle (LAL) | 100% | 21.6<br><sub>11,25,26,27,25</sub> | 6.3<br><sub>2,3,10,9,0</sub> |  | 2.6<br><sub>1,3,5,2,4</sub> |  | 1.1<br><sub>0,2,3,0,2</sub> |  | 0.9<br><sub>0,1,1,1,0</sub> |  | 1.8 | 0.5 | 0.7 | 10.1 |
| Sandro Mamukelashvili (LAL) | 99% | 16.8<br><sub>17,14,17,22,17</sub> | 7.4<br><sub>7,6,10,9,4</sub> |  | 3.4<br><sub>2,6,1,3,0</sub> |  | 1.2<br><sub>1,0,0,1,3</sub> |  | 0.9<br><sub>1,1,2,0,0</sub> |  | 0.5 | 0.4 | 0.6 | 12.0 |
| Ziaire Williams (LAL) | 99% | 15.2<br><sub>25,26,21,17,13</sub> | 6.0<br><sub>20,17,5,4,3</sub> |  | 1.9<br><sub>4,3,2,3,3</sub> |  | 0.9<br><sub>1,2,0,3,0</sub> |  | 0.8<br><sub>5,5,1,0,1</sub> |  | 0.7 | 0.2 | 0.5 | 8.8 |
| Collin Sexton (LAL) | 99% | 13.7<br><sub>12,11,20,18,11</sub> | 7.6<br><sub>9,7,16,9,6</sub> |  | 1.5<br><sub>3,1,3,1,1</sub> |  | 1.6<br><sub>2,0,2,4,1</sub> |  | 0.7<br><sub>0,1,1,3,0</sub> |  | 0.5 | 0.1 | 1.0 | 10.8 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.1 |
| AK Okereke (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.2 |
| Carson Cooper (LAL) | 38% | 7.0<br><sub>-,-,13,-,-</sub> | 2.2<br><sub>-,-,4,-,-</sub> |  | 2.1<br><sub>-,-,4,-,-</sub> |  | 0.9<br><sub>-,-,4,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 5.3 |
| Jarred Vanderbilt (LAL) | 64% | 6.8<br><sub>9,9,-,4,-</sub> | 1.7<br><sub>0,0,-,2,-</sub> |  | 1.9<br><sub>3,0,-,3,-</sub> |  | 0.5<br><sub>0,1,-,0,-</sub> |  | 0.0<br><sub>0,0,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.1 |
| Adou Thiero (LAL) | 72% | 6.7<br><sub>6,4,9,11,8</sub> | 2.2<br><sub>0,0,2,3,4</sub> |  | 1.5<br><sub>0,1,2,1,1</sub> |  | 0.5<br><sub>0,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.3 | 0.4 | 4.1 |
| Kevon Looney (LAL) | 16% | 6.4<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.2 |
| Cameron Carr (LAL) | 38% | 6.0<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.6 |
| Jaden Hardy (LAL) | 16% | 5.9<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.0 | 0.3 | 4.6 |
| Chris Manon (LAL) | 52% | 5.3<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 2.8 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-19/`._
