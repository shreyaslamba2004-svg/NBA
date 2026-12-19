# NBA model · Sat 19 Dec 2026 (US date)

Updated **Sun 20 Dec, 06:15 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-19/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| CHI @ DAL | player points | Josh Giddey projected 18.6 pts vs DraftKings line 13.5 | minutes 33 vs 29 this season; scoring 0.56/min vs 0.37 this season, 0.53 last season; teammates out: Awaka, Sellers, Wilson (~53 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Corey Kispert REB over 7.5 (8+) | ORL @ ATL | draftkings | 20.20 | 17.89 | 11.46 | 8.7% | 4.6% | 5.6% | +13.0% | +76.3% | 0.2% |
| Corey Kispert REB over 5.5 (6+) | ORL @ ATL | draftkings | 6.55 | 5.83 | 3.78 | 26.5% | 14.3% | 17.2% | +12.3% | +73.4% | 0.6% |
| Luka Doncic AST over 11.5 (12+) | LAL @ DEN | draftkings | 10.40 | 9.43 | 6.32 | 15.8% | 9.0% | 10.6% | +10.2% | +64.6% | 0.3% |
| Luka Doncic AST over 13.5 (14+) | LAL @ DEN | draftkings | 24.00 | 21.88 | 14.79 | 6.8% | 3.9% | 4.6% | +9.7% | +62.3% | 0.1% |
| Cooper Flagg PTS over 49.5 (50+) | CHI @ DAL | draftkings | 28.00 | 25.71 | 17.66 | 5.7% | 3.3% | 3.9% | +8.8% | +58.6% | 0.1% |
| Cooper Flagg PA over 54.5 (55+) | CHI @ DAL | draftkings | 15.20 | 14.04 | 9.76 | 10.2% | 6.2% | 7.1% | +8.2% | +55.8% | 0.1% |
| Cooper Flagg PRA over 64.5 (65+) | CHI @ DAL | draftkings | 17.40 | 16.16 | 11.33 | 8.8% | 5.4% | 6.2% | +7.6% | +53.6% | 0.1% |
| Cooper Flagg PTS over 44.5 (45+) | CHI @ DAL | draftkings | 14.60 | 13.61 | 9.60 | 10.4% | 6.4% | 7.3% | +7.3% | +52.1% | 0.1% |
| Ryan Kalkbrenner PTS over 9.5 (10+) | POR @ CHA | draftkings | 7.00 | 6.53 | 4.61 | 21.7% | 13.4% | 15.3% | +7.2% | +51.8% | 0.3% |
| Ja Morant PTS over 34.5 (35+) | POR @ CHA | draftkings | 19.00 | 17.86 | 12.81 | 7.8% | 4.9% | 5.6% | +6.4% | +48.4% | 0.1% |
| Onyeka Okongwu PRA over 39.5 (40+) | ORL @ ATL | draftkings | 13.20 | 12.41 | 8.91 | 11.2% | 7.1% | 8.1% | +6.3% | +48.1% | 0.1% |
| Ryan Kalkbrenner PRA over 19.5 (20+) | POR @ CHA | draftkings | 10.10 | 9.51 | 6.86 | 14.6% | 9.2% | 10.5% | +6.1% | +47.1% | 0.2% |
| Cooper Flagg PA over 59.5 (60+) | CHI @ DAL | draftkings | 26.00 | 24.51 | 17.74 | 5.6% | 3.6% | 4.1% | +6.0% | +46.6% | 0.1% |
| Onyeka Okongwu PR over 34.5 (35+) | ORL @ ATL | draftkings | 10.40 | 9.82 | 7.12 | 14.0% | 9.0% | 10.2% | +5.9% | +46.0% | 0.2% |
| Onyeka Okongwu PTS over 29.5 (30+) | ORL @ ATL | draftkings | 22.00 | 20.83 | 15.19 | 6.6% | 4.2% | 4.8% | +5.6% | +44.9% | 0.1% |
| Onyeka Okongwu BLK over 2.5 (3+) | ORL @ ATL | draftkings | 9.70 | 9.19 | 6.71 | 14.9% | 9.6% | 10.9% | +5.5% | +44.5% | 0.2% |
| Corey Kispert PRA over 29.5 (30+) | ORL @ ATL | draftkings | 11.60 | 11.00 | 8.04 | 12.4% | 8.1% | 9.1% | +5.5% | +44.3% | 0.1% |
| Scoot Henderson REB over 5.5 (6+) | POR @ CHA | draftkings | 18.20 | 17.27 | 12.64 | 7.9% | 5.1% | 5.8% | +5.4% | +44.0% | 0.1% |
| Kevin Porter Jr. AST over 7.5 (8+) | ORL @ ATL | draftkings | 16.40 | 15.58 | 11.43 | 8.8% | 5.7% | 6.4% | +5.2% | +43.4% | 0.1% |
| Ryan Kalkbrenner PA over 9.5 (10+) | POR @ CHA | draftkings | 4.67 | 4.44 | 3.26 | 30.6% | 20.0% | 22.5% | +5.2% | +43.1% | 0.4% |
| Santi Aldama REB over 9.5 (10+) | CHI @ DAL | draftkings | 11.00 | 10.46 | 7.69 | 13.0% | 8.5% | 9.6% | +5.1% | +43.0% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Nic Claxton REB under 7.5 | CHI @ DAL | draftkings | 1.93 | Jalen Smith | 70.2% | 77.3% | +7.1% |
| Nic Claxton PR under 19.5 | CHI @ DAL | draftkings | 1.81 | Norman Powell | 68.8% | 80.3% | +6.1% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| POR @ CHA | Sun 20 Dec 10:00 | 108.6–111.0 | POR 43% | 2.31 / 1.77 | CHA -2.5 | 219.5 | CHA +3.5 covers 65%; o213.5 63% |
| ORL @ ATL | Sun 20 Dec 11:00 | 109.4–111.7 | ORL 43% | 2.30 / 1.77 | ATL -2.5 | 221.5 | ATL -4.5 covers 44%; o216.5 60% |
| CHI @ DAL | Sun 20 Dec 12:00 | 111.4–118.6 | CHI 31% | 3.27 / 1.44 | DAL -7.5 | 229.5 | DAL -6.5 covers 52%; o227.5 55% |
| LAL @ DEN | Sun 20 Dec 13:00 | 118.2–118.6 | LAL 49% | 2.03 / 1.97 | DEN +0.5 | 236.5 | DEN -5.5 covers 36%; o232.5 59% |

### POR @ CHA
Out: PJ Hall (CHA), Kon Knueppel (CHA), Liam McNeeley (CHA), Hannes Steinbach (CHA), Vit Krejci (POR), Damian Lillard (POR), Shaedon Sharpe (POR), Chris Youngblood (POR)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 108.6–111.0 | POR 43% | 2.31 / 1.77 | CHA -2.5 | 219.5 | CHA +3.5 covers 65%; o213.5 63% |
| Expected (weighted by chance each plays) | 109.7–111.1 | POR 46% | 2.16 / 1.86 | CHA -1.5 | 220.5 | CHA +3.5 covers 63%; o213.5 65% |
| if Jrue Holiday plays | 110.5–111.0 | POR 49% | 2.05 / 1.95 | CHA +0.5 | 221.5 | CHA +3.5 covers 60%; o213.5 66% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jrue Holiday (POR) | Questionable | 55% | 26.7 | 12.2 | 3.6 | 4.1 | 1.7 | 1.0 | 0.2 | 1.9 | 19.9 | full tables below |

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija | 96% | 35.5<br><sub>39,33,35,37,36</sub> | 25.7<br><sub>23,27,25,25,22</sub> | 24.5 · –<br><sub>o 50% · u 50%</sub> | 7.0<br><sub>9,9,8,3,10</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 7.0<br><sub>5,4,11,6,7</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>4,3,3,1,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.6 | 4.0 | 39.6 |
| Toumani Camara | 99% | 35.2<br><sub>37,32,37,35,37</sub> | 13.9<br><sub>5,17,20,13,18</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>6,4,4,4,6</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>3,3,2,2,0</sub> |  | 2.2<br><sub>1,4,4,3,6</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.5 | 1.5 | 20.6 |
| Ja Morant | 88% | 34.1<br><sub>33,32,39,34,36</sub> | 22.2<br><sub>26,12,20,21,21</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>3,3,1,7,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 7.2<br><sub>1,0,7,4,13</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.7<br><sub>4,0,2,1,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.3 | 3.7 | 33.1 |
| Donovan Clingan | 99% | 30.4<br><sub>28,27,31,27,30</sub> | 11.7<br><sub>12,6,10,13,9</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 10.2<br><sub>6,10,12,8,9</sub> | 10.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>2,3,3,3,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9<br><sub>2,0,0,0,0</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 0.6 | 1.9 | 1.3 | 24.4 |
| Scoot Henderson | 99% | 29.2<br><sub>34,21,25,29,22</sub> | 14.6<br><sub>15,9,19,11,6</sub> |  | 2.9<br><sub>3,3,3,4,1</sub> |  | 3.1<br><sub>3,3,2,2,4</sub> |  | 1.9<br><sub>3,1,5,2,2</sub> |  | 0.9 | 0.2 | 2.2 | 20.6 |
| Sidy Cissoko | 99% | 29.2<br><sub>21,27,29,24,27</sub> | 8.3<br><sub>2,14,3,9,8</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 3.8<br><sub>4,2,7,5,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>3,3,5,0,0</sub> |  | 1.2<br><sub>0,4,0,1,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.4 | 1.1 | 14.2 |
| Jayson Kent | 88% | 26.5<br><sub>7,8,26,26,34</sub> | 9.2<br><sub>0,3,14,10,14</sub> |  | 3.3<br><sub>0,1,4,5,4</sub> |  | 0.7<br><sub>0,0,0,1,1</sub> |  | 1.7<br><sub>0,1,4,2,4</sub> |  | 0.8 | 0.1 | 1.0 | 13.3 |
| Robert Williams III | 91% | 17.5<br><sub>17,19,13,15,15</sub> | 5.4<br><sub>0,3,0,0,10</sub> |  | 5.8<br><sub>10,10,2,7,7</sub> |  | 0.9<br><sub>1,0,1,0,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 0.8 | 12.1 |
| Micah Potter | 67% | 10.3<br><sub>10,16,5,1,-</sub> | 3.5<br><sub>0,2,3,0,-</sub> |  | 2.5<br><sub>2,5,1,0,-</sub> |  | 0.6<br><sub>1,2,0,0,-</sub> |  | 0.3<br><sub>0,0,1,0,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.7 |
| Branden Carlson | 58% | 8.4<br><sub>2,5,-,8,-</sub> | 2.5<br><sub>0,0,-,3,-</sub> |  | 1.8<br><sub>1,2,-,1,-</sub> |  | 0.3<br><sub>0,1,-,1,-</sub> |  | 0.2<br><sub>0,0,-,1,-</sub> |  | 0.1 | 0.3 | 0.4 | 4.7 |

</details>

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid | 99% | 32.6<br><sub>36,32,33,32,36</sub> | 17.1<br><sub>22,8,4,7,14</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 7.8<br><sub>8,14,9,6,8</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>2,1,3,3,6</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.2<br><sub>4,2,0,1,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.0 | 0.8 | 2.3 | 27.4 |
| Brandon Miller | 92% | 30.2<br><sub>32,36,33,32,17</sub> | 18.7<br><sub>11,25,23,23,7</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>5,9,4,13,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>3,1,4,6,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>3,4,2,1,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.6 | 2.2 | 26.4 |
| Grayson Allen | 99% | 28.9<br><sub>34,27,29,28,36</sub> | 13.8<br><sub>15,10,16,7,28</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>2,5,0,3,1</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 2.9<br><sub>3,1,2,5,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>2,2,4,1,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.3 | 1.6 | 19.9 |
| Coby White | 76% | 27.4<br><sub>33,33,30,28,-</sub> | 19.0<br><sub>21,16,21,21,-</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>5,2,2,5,-</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 4.2<br><sub>9,8,6,2,-</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>4,2,1,3,-</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.2 | 2.6 | 26.4 |
| Moussa Diabate | 96% | 27.0<br><sub>36,30,26,25,16</sub> | 9.9<br><sub>15,11,10,10,7</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 9.1<br><sub>9,10,16,10,4</sub> | 9.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>3,1,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 0.9 | 1.2 | 20.9 |
| Dennis Schroder | 88% | 22.2<br><sub>15,21,12,18,23</sub> | 7.9<br><sub>1,12,2,5,6</sub> |  | 2.3<br><sub>0,1,2,2,1</sub> |  | 3.3<br><sub>2,2,4,2,6</sub> |  | 0.7<br><sub>0,2,0,0,2</sub> |  | 0.7 | 0.1 | 1.6 | 13.5 |
| Grant Williams | 97% | 21.9<br><sub>19,19,22,20,29</sub> | 7.5<br><sub>11,2,8,6,11</sub> |  | 3.4<br><sub>0,4,0,2,4</sub> |  | 1.3<br><sub>0,4,0,1,1</sub> |  | 1.1<br><sub>3,0,2,2,3</sub> |  | 0.7 | 0.6 | 0.9 | 12.2 |
| Ryan Kalkbrenner | 99% | 18.8<br><sub>13,13,18,21,26</sub> | 6.6<br><sub>2,2,5,7,16</sub> |  | 5.3<br><sub>5,2,3,10,13</sub> |  | 1.1<br><sub>1,0,3,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 0.7 | 13.0 |
| Christian Anderson | 98% | 18.6<br><sub>7,21,16,19,25</sub> | 8.0<br><sub>2,10,12,14,16</sub> |  | 2.1<br><sub>0,4,3,2,3</sub> |  | 2.3<br><sub>0,1,2,1,4</sub> |  | 1.2<br><sub>0,2,4,4,4</sub> |  | 0.6 | 0.2 | 1.1 | 12.4 |
| Tidjane Salaun | 76% | 14.1<br><sub>-,-,15,14,18</sub> | 5.2<br><sub>-,-,9,9,12</sub> |  | 3.4<br><sub>-,-,2,5,3</sub> |  | 0.7<br><sub>-,-,0,0,3</sub> |  | 0.7<br><sub>-,-,3,3,4</sub> |  | 0.5 | 0.3 | 0.6 | 9.2 |
| Sion James | 99% | 13.9<br><sub>15,8,4,3,14</sub> | 3.3<br><sub>3,0,0,0,4</sub> |  | 2.2<br><sub>4,1,1,0,2</sub> |  | 1.2<br><sub>0,1,0,0,1</sub> |  | 0.3<br><sub>1,0,0,0,1</sub> |  | 0.5 | 0.1 | 0.5 | 6.6 |
| Royce O'Neale | 35% | 13.6<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.5 | 7.0 |

</details>

<details><summary>if Jrue Holiday plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid (CHA) | 99% | 32.7<br><sub>36,32,33,32,36</sub> | 17.0<br><sub>22,8,4,7,14</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 7.9<br><sub>8,14,9,6,8</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>2,1,3,3,6</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.2<br><sub>4,2,0,1,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.0 | 0.8 | 2.3 | 27.4 |
| Brandon Miller (CHA) | 92% | 30.1<br><sub>32,36,33,32,17</sub> | 18.7<br><sub>11,25,23,23,7</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>5,9,4,13,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>3,1,4,6,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>3,4,2,1,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.6 | 2.2 | 26.4 |
| Grayson Allen (CHA) | 99% | 28.9<br><sub>34,27,29,28,36</sub> | 13.9<br><sub>15,10,16,7,28</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>2,5,0,3,1</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 2.9<br><sub>3,1,2,5,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>2,2,4,1,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.3 | 1.6 | 19.9 |
| Coby White (CHA) | 76% | 27.4<br><sub>33,33,30,28,-</sub> | 19.0<br><sub>21,16,21,21,-</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>5,2,2,5,-</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 4.2<br><sub>9,8,6,2,-</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>4,2,1,3,-</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.2 | 2.6 | 26.4 |
| Moussa Diabate (CHA) | 96% | 27.1<br><sub>36,30,26,25,16</sub> | 9.9<br><sub>15,11,10,10,7</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 9.1<br><sub>9,10,16,10,4</sub> | 9.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>3,1,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 0.9 | 1.2 | 21.0 |
| Dennis Schroder (CHA) | 88% | 22.2<br><sub>15,21,12,18,23</sub> | 7.9<br><sub>1,12,2,5,6</sub> |  | 2.3<br><sub>0,1,2,2,1</sub> |  | 3.3<br><sub>2,2,4,2,6</sub> |  | 0.7<br><sub>0,2,0,0,2</sub> |  | 0.7 | 0.1 | 1.6 | 13.5 |
| Grant Williams (CHA) | 97% | 21.9<br><sub>19,19,22,20,29</sub> | 7.5<br><sub>11,2,8,6,11</sub> |  | 3.4<br><sub>0,4,0,2,4</sub> |  | 1.3<br><sub>0,4,0,1,1</sub> |  | 1.1<br><sub>3,0,2,2,3</sub> |  | 0.7 | 0.6 | 0.9 | 12.2 |
| Ryan Kalkbrenner (CHA) | 99% | 18.8<br><sub>13,13,18,21,26</sub> | 6.7<br><sub>2,2,5,7,16</sub> |  | 5.3<br><sub>5,2,3,10,13</sub> |  | 1.1<br><sub>1,0,3,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 0.7 | 13.1 |
| Christian Anderson (CHA) | 98% | 18.5<br><sub>7,21,16,19,25</sub> | 7.9<br><sub>2,10,12,14,16</sub> |  | 2.1<br><sub>0,4,3,2,3</sub> |  | 2.3<br><sub>0,1,2,1,4</sub> |  | 1.2<br><sub>0,2,4,4,4</sub> |  | 0.6 | 0.2 | 1.1 | 12.3 |
| Tidjane Salaun (CHA) | 76% | 14.1<br><sub>-,-,15,14,18</sub> | 5.2<br><sub>-,-,9,9,12</sub> |  | 3.4<br><sub>-,-,2,5,3</sub> |  | 0.7<br><sub>-,-,0,0,3</sub> |  | 0.7<br><sub>-,-,3,3,4</sub> |  | 0.5 | 0.3 | 0.6 | 9.3 |
| Sion James (CHA) | 99% | 13.8<br><sub>15,8,4,3,14</sub> | 3.3<br><sub>3,0,0,0,4</sub> |  | 2.2<br><sub>4,1,1,0,2</sub> |  | 1.2<br><sub>0,1,0,0,1</sub> |  | 0.3<br><sub>1,0,0,0,1</sub> |  | 0.5 | 0.1 | 0.5 | 6.6 |
| Royce O'Neale (CHA) | 35% | 13.6<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.5 | 7.0 |
| Deni Avdija (POR) | 96% | 33.8<br><sub>39,33,35,37,36</sub> | 24.1<br><sub>23,27,25,25,22</sub> | 24.5 · –<br><sub>o 50% · u 50%</sub> | 6.8<br><sub>9,9,8,3,10</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 5.8<br><sub>5,4,11,6,7</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>4,3,3,1,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.5 | 3.6 | 36.7 |
| Toumani Camara (POR) | 99% | 33.4<br><sub>37,32,37,35,37</sub> | 12.5<br><sub>5,17,20,13,18</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>6,4,4,4,6</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>3,3,2,2,0</sub> |  | 2.1<br><sub>1,4,4,3,6</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.5 | 1.4 | 18.8 |
| Ja Morant (POR) | 88% | 31.9<br><sub>33,32,39,34,36</sub> | 20.2<br><sub>26,12,20,21,21</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>3,3,1,7,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 6.1<br><sub>1,0,7,4,13</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.5<br><sub>4,0,2,1,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.3 | 3.0 | 29.7 |
| Donovan Clingan (POR) | 99% | 28.7<br><sub>28,27,31,27,30</sub> | 10.9<br><sub>12,6,10,13,9</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 9.9<br><sub>6,10,12,8,9</sub> | 10.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,3,3,3,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.8<br><sub>2,0,0,0,0</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 0.6 | 1.8 | 1.1 | 23.0 |
| Jrue Holiday (POR) | 100% | 26.7<br><sub>-,-,-,-,-</sub> | 12.2<br><sub>-,-,-,-,-</sub> | 10.5 · – | 3.6<br><sub>-,-,-,-,-</sub> | 2.5 | 4.1<br><sub>-,-,-,-,-</sub> | 3.5 | 1.7<br><sub>-,-,-,-,-</sub> | 1.5 | 1.0 | 0.2 | 1.9 | 19.9 |
| Scoot Henderson (POR) | 99% | 26.5<br><sub>34,21,25,29,22</sub> | 12.8<br><sub>15,9,19,11,6</sub> |  | 2.6<br><sub>3,3,3,4,1</sub> |  | 2.6<br><sub>3,3,2,2,4</sub> |  | 1.6<br><sub>3,1,5,2,2</sub> |  | 0.8 | 0.2 | 1.8 | 18.1 |
| Sidy Cissoko (POR) | 99% | 25.8<br><sub>21,27,29,24,27</sub> | 7.3<br><sub>2,14,3,9,8</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 3.4<br><sub>4,2,7,5,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>3,3,5,0,0</sub> |  | 1.0<br><sub>0,4,0,1,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.3 | 0.9 | 12.5 |
| Jayson Kent (POR) | 88% | 20.5<br><sub>7,8,26,26,34</sub> | 7.1<br><sub>0,3,14,10,14</sub> |  | 2.6<br><sub>0,1,4,5,4</sub> |  | 0.6<br><sub>0,0,0,1,1</sub> |  | 1.2<br><sub>0,1,4,2,4</sub> |  | 0.6 | 0.1 | 0.8 | 10.3 |
| Robert Williams III (POR) | 91% | 16.1<br><sub>17,19,13,15,15</sub> | 5.1<br><sub>0,3,0,0,10</sub> |  | 5.5<br><sub>10,10,2,7,7</sub> |  | 0.9<br><sub>1,0,1,0,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.0 | 0.7 | 11.5 |
| Micah Potter (POR) | 67% | 7.3<br><sub>10,16,5,1,-</sub> | 2.6<br><sub>0,2,3,0,-</sub> |  | 1.9<br><sub>2,5,1,0,-</sub> |  | 0.4<br><sub>1,2,0,0,-</sub> |  | 0.2<br><sub>0,0,1,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.9 |
| Branden Carlson (POR) | 58% | 6.3<br><sub>2,5,-,8,-</sub> | 1.9<br><sub>0,0,-,3,-</sub> |  | 1.4<br><sub>1,2,-,1,-</sub> |  | 0.3<br><sub>0,1,-,1,-</sub> |  | 0.1<br><sub>0,0,-,1,-</sub> |  | 0.1 | 0.2 | 0.3 | 3.6 |

</details>


### ORL @ ATL
Out: Mouhamed Gueye (ATL), Jalen Johnson (ATL), CJ McCollum (ATL), Asa Newell (ATL), Aaron Wiggins (ATL), Paolo Banchero (ORL), Jonathan Isaac (ORL), Noah Penda (ORL), Franz Wagner (ORL)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.4–111.7 | ORL 43% | 2.30 / 1.77 | ATL -2.5 | 221.5 | ATL -4.5 covers 44%; o216.5 60% |
| Expected (weighted by chance each plays) | 110.0–111.8 | ORL 45% | 2.21 / 1.83 | ATL -2.5 | 221.5 | ATL -4.5 covers 43%; o216.5 61% |
| if Wendell Carter Jr. plays | 110.6–111.7 | ORL 47% | 2.14 / 1.88 | ATL -1.5 | 222.5 | ATL -4.5 covers 41%; o216.5 62% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Wendell Carter Jr. (ORL) | Questionable | 55% | 30.6 | 12.1 | 8.2 | 2.0 | 0.8 | 0.8 | 0.8 | 1.6 | 22.4 | full tables below |
| Rafael Castro (ATL) | Doubtful | 20% | 8.6 | 3.7 | 1.6 | 0.8 | 0.2 | 0.2 | 0.2 | 0.4 | 6.0 | small |

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Desmond Bane | 99% | 35.7<br><sub>34,36,28,31,37</sub> | 20.9<br><sub>19,20,18,22,12</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>2,4,3,3,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 3.7<br><sub>2,4,4,3,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>5,4,4,7,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.3 | 0.5 | 2.4 | 28.6 |
| Tristan da Silva | 98% | 33.9<br><sub>28,32,33,25,33</sub> | 14.6<br><sub>5,15,17,7,12</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>1,3,5,1,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>0,2,5,0,1</sub> |  | 2.6<br><sub>1,5,3,1,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.3 | 1.4 | 20.9 |
| Anthony Black | 99% | 33.1<br><sub>25,30,31,31,33</sub> | 15.0<br><sub>5,10,26,7,9</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>4,8,3,3,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>6,6,8,1,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>1,2,5,0,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.8 | 0.7 | 2.5 | 24.6 |
| Jalen Suggs | 99% | 32.4<br><sub>21,27,31,26,36</sub> | 17.2<br><sub>3,22,26,11,45</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 5.1<br><sub>6,5,10,3,7</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 5.6<br><sub>3,4,7,7,7</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>1,5,3,1,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.8 | 0.6 | 3.2 | 27.9 |
| Goga Bitadze | 98% | 31.5<br><sub>26,28,28,32,34</sub> | 9.8<br><sub>6,6,16,9,11</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 10.5<br><sub>9,11,7,9,12</sub> | 8.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>0,2,4,0,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.7 | 1.7 | 22.6 |
| Nikola Vucevic | 91% | 25.0<br><sub>10,11,13,12,33</sub> | 9.7<br><sub>0,0,4,13,6</sub> |  | 7.5<br><sub>3,5,5,6,11</sub> |  | 2.5<br><sub>0,1,2,2,2</sub> |  | 1.0<br><sub>0,0,0,1,0</sub> |  | 0.5 | 0.6 | 1.2 | 19.7 |
| Kevin Porter Jr. | 88% | 23.1<br><sub>22,17,21,21,18</sub> | 12.2<br><sub>24,14,10,15,4</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>5,1,5,4,1</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 4.2<br><sub>3,2,0,6,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.8<br><sub>3,0,2,2,0</sub> |  | 1.2 | 0.3 | 2.1 | 20.2 |
| Jevon Carter | 91% | 16.6<br><sub>6,6,12,19,17</sub> | 5.9<br><sub>0,3,2,9,2</sub> |  | 1.4<br><sub>0,0,1,0,0</sub> |  | 1.7<br><sub>0,1,3,3,1</sub> |  | 0.9<br><sub>0,0,0,2,0</sub> |  | 0.8 | 0.2 | 0.6 | 9.1 |
| Jamal Cain | 63% | 14.6<br><sub>-,2,4,7,-</sub> | 5.3<br><sub>-,0,3,1,-</sub> |  | 2.7<br><sub>-,0,1,0,-</sub> |  | 0.7<br><sub>-,0,0,0,-</sub> |  | 0.6<br><sub>-,0,1,0,-</sub> |  | 0.4 | 0.2 | 0.7 | 8.7 |
| Jase Richardson | 58% | 13.3<br><sub>-,2,4,8,-</sub> | 5.0<br><sub>-,4,4,4,-</sub> |  | 1.4<br><sub>-,0,0,2,-</sub> |  | 1.4<br><sub>-,0,0,2,-</sub> |  | 0.4<br><sub>-,0,0,0,-</sub> |  | 0.5 | 0.2 | 0.6 | 7.8 |
| Alex Morales | 52% | 10.2<br><sub>-,-,4,4,-</sub> | 2.3<br><sub>-,-,0,0,-</sub> |  | 1.6<br><sub>-,-,1,0,-</sub> |  | 0.8<br><sub>-,-,0,1,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.4 | 0.1 | 0.5 | 4.7 |
| Colin Castleton | 52% | 8.3<br><sub>-,-,4,3,-</sub> | 2.8<br><sub>-,-,0,3,-</sub> |  | 2.5<br><sub>-,-,1,1,-</sub> |  | 0.5<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.2 | 0.5 | 5.8 |

</details>

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels | 99% | 35.8<br><sub>38,36,27,30,35</sub> | 12.8<br><sub>17,11,2,7,12</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 8.5<br><sub>10,10,4,15,11</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 6.4<br><sub>3,4,3,11,8</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 0.6<br><sub>1,0,0,0,0</sub> |  | 2.8 | 0.5 | 1.9 | 27.7 |
| Nickeil Alexander-Walker | 99% | 35.7<br><sub>31,36,34,31,33</sub> | 24.4<br><sub>21,20,24,15,32</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>3,6,3,1,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>2,4,2,3,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>3,1,3,3,5</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.7 | 2.6 | 31.3 |
| Onyeka Okongwu | 99% | 34.2<br><sub>28,37,25,28,29</sub> | 17.5<br><sub>10,19,22,18,17</sub> | 14.5 · –<br><sub>o 53% · u 47%</sub> | 8.1<br><sub>4,14,5,5,8</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>2,8,3,2,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.3<br><sub>0,5,2,4,3</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.1 | 1.3 | 1.6 | 28.6 |
| Kingston Flemings | 91% | 33.6<br><sub>31,25,39,34,35</sub> | 12.3<br><sub>4,5,16,18,19</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>6,0,4,2,6</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 6.2<br><sub>9,3,17,6,3</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>0,1,0,0,2</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.3 | 2.8 | 22.5 |
| Luguentz Dort | 99% | 30.8<br><sub>4,-,-,29,33</sub> | 12.0<br><sub>3,-,-,5,11</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>0,-,-,3,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>0,-,-,1,4</sub> |  | 1.8<br><sub>1,-,-,1,0</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.3 | 0.4 | 1.3 | 17.4 |
| Corey Kispert | 96% | 27.2<br><sub>19,24,20,19,25</sub> | 14.4<br><sub>7,11,10,7,16</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>6,8,8,2,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>1,0,1,1,2</sub> |  | 2.3<br><sub>1,1,2,1,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.4 | 0.2 | 1.1 | 20.6 |
| Zuby Ejiofor | 96% | 25.2<br><sub>20,11,27,19,20</sub> | 8.6<br><sub>2,1,13,7,9</sub> |  | 5.5<br><sub>4,1,8,4,8</sub> |  | 1.6<br><sub>3,0,0,0,1</sub> |  | 1.0<br><sub>0,0,2,0,2</sub> |  | 0.7 | 0.6 | 1.0 | 15.7 |
| Jock Landale | 64% | 19.3<br><sub>4,-,23,11,19</sub> | 8.5<br><sub>2,-,19,7,4</sub> |  | 5.0<br><sub>0,-,8,3,5</sub> |  | 1.6<br><sub>0,-,2,0,1</sub> |  | 0.8<br><sub>0,-,5,1,0</sub> |  | 0.5 | 0.6 | 0.9 | 15.1 |
| Jalen Wilson | 38% | 12.8<br><sub>-,-,-,3,-</sub> | 5.2<br><sub>-,-,-,0,-</sub> |  | 2.1<br><sub>-,-,-,0,-</sub> |  | 0.8<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.6 | 8.1 |
| RayJ Dennis | 38% | 12.4<br><sub>-,-,-,4,-</sub> | 5.1<br><sub>-,-,-,4,-</sub> |  | 1.9<br><sub>-,-,-,1,-</sub> |  | 2.0<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.2 | 0.8 | 9.0 |
| Dorian Finney-Smith | 38% | 11.6<br><sub>-,-,-,4,-</sub> | 2.9<br><sub>-,-,-,0,-</sub> |  | 1.7<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.2 |

</details>

<details><summary>if Wendell Carter Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels (ATL) | 99% | 35.8<br><sub>38,36,27,30,35</sub> | 12.8<br><sub>17,11,2,7,12</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 8.5<br><sub>10,10,4,15,11</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 6.4<br><sub>3,4,3,11,8</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 0.6<br><sub>1,0,0,0,0</sub> |  | 2.8 | 0.6 | 1.9 | 27.7 |
| Nickeil Alexander-Walker (ATL) | 99% | 35.7<br><sub>31,36,34,31,33</sub> | 24.3<br><sub>21,20,24,15,32</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>3,6,3,1,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>2,4,2,3,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>3,1,3,3,5</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.7 | 2.6 | 31.1 |
| Onyeka Okongwu (ATL) | 99% | 34.1<br><sub>28,37,25,28,29</sub> | 17.4<br><sub>10,19,22,18,17</sub> | 14.5 · –<br><sub>o 53% · u 47%</sub> | 8.1<br><sub>4,14,5,5,8</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>2,8,3,2,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.3<br><sub>0,5,2,4,3</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.1 | 1.3 | 1.6 | 28.5 |
| Kingston Flemings (ATL) | 91% | 33.7<br><sub>31,25,39,34,35</sub> | 12.3<br><sub>4,5,16,18,19</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>6,0,4,2,6</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 6.3<br><sub>9,3,17,6,3</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>0,1,0,0,2</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.3 | 2.9 | 22.5 |
| Luguentz Dort (ATL) | 99% | 30.9<br><sub>4,-,-,29,33</sub> | 11.9<br><sub>3,-,-,5,11</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>0,-,-,3,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>0,-,-,1,4</sub> |  | 1.8<br><sub>1,-,-,1,0</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.3 | 0.4 | 1.3 | 17.3 |
| Corey Kispert (ATL) | 96% | 27.3<br><sub>19,24,20,19,25</sub> | 14.5<br><sub>7,11,10,7,16</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>6,8,8,2,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>1,0,1,1,2</sub> |  | 2.3<br><sub>1,1,2,1,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.4 | 0.2 | 1.2 | 20.5 |
| Zuby Ejiofor (ATL) | 96% | 25.1<br><sub>20,11,27,19,20</sub> | 8.6<br><sub>2,1,13,7,9</sub> |  | 5.5<br><sub>4,1,8,4,8</sub> |  | 1.6<br><sub>3,0,0,0,1</sub> |  | 1.0<br><sub>0,0,2,0,2</sub> |  | 0.7 | 0.6 | 1.0 | 15.8 |
| Jock Landale (ATL) | 64% | 19.4<br><sub>4,-,23,11,19</sub> | 8.6<br><sub>2,-,19,7,4</sub> |  | 5.0<br><sub>0,-,8,3,5</sub> |  | 1.6<br><sub>0,-,2,0,1</sub> |  | 0.9<br><sub>0,-,5,1,0</sub> |  | 0.5 | 0.6 | 0.9 | 15.2 |
| Jalen Wilson (ATL) | 38% | 13.0<br><sub>-,-,-,3,-</sub> | 5.2<br><sub>-,-,-,0,-</sub> |  | 2.1<br><sub>-,-,-,0,-</sub> |  | 0.8<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.6 | 8.2 |
| RayJ Dennis (ATL) | 38% | 12.4<br><sub>-,-,-,4,-</sub> | 5.1<br><sub>-,-,-,4,-</sub> |  | 1.9<br><sub>-,-,-,1,-</sub> |  | 2.0<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.2 | 0.8 | 9.0 |
| Dorian Finney-Smith (ATL) | 38% | 11.5<br><sub>-,-,-,4,-</sub> | 2.8<br><sub>-,-,-,0,-</sub> |  | 1.7<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.1 |
| Desmond Bane (ORL) | 99% | 34.3<br><sub>34,36,28,31,37</sub> | 19.4<br><sub>19,20,18,22,12</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>2,4,3,3,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 3.6<br><sub>2,4,4,3,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>5,4,4,7,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.2 | 0.4 | 2.4 | 26.9 |
| Anthony Black (ORL) | 99% | 30.9<br><sub>25,30,31,31,33</sub> | 13.9<br><sub>5,10,26,7,9</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>4,8,3,3,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>6,6,8,1,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.4<br><sub>1,2,5,0,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.7 | 0.6 | 2.5 | 22.9 |
| Tristan da Silva (ORL) | 98% | 30.7<br><sub>28,32,33,25,33</sub> | 13.8<br><sub>5,15,17,7,12</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>1,3,5,1,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.8<br><sub>0,2,5,0,1</sub> |  | 2.4<br><sub>1,5,3,1,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.3 | 1.4 | 19.4 |
| Wendell Carter Jr. (ORL) | 100% | 30.6<br><sub>31,31,26,21,-</sub> | 12.1<br><sub>18,6,7,11,-</sub> | 10.5 · – | 8.2<br><sub>11,10,7,8,-</sub> | 7.5 | 2.0<br><sub>0,1,0,0,-</sub> |  | 0.8<br><sub>0,0,1,3,-</sub> | 0.5 | 0.8 | 0.8 | 1.6 | 22.4 |
| Jalen Suggs (ORL) | 99% | 30.2<br><sub>21,27,31,26,36</sub> | 15.7<br><sub>3,22,26,11,45</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>6,5,10,3,7</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 5.4<br><sub>3,4,7,7,7</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>1,5,3,1,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.7 | 0.5 | 3.3 | 25.7 |
| Goga Bitadze (ORL) | 98% | 26.9<br><sub>26,28,28,32,34</sub> | 8.6<br><sub>6,6,16,9,11</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 8.8<br><sub>9,11,7,9,12</sub> | 8.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>0,2,4,0,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.6 | 1.4 | 19.4 |
| Kevin Porter Jr. (ORL) | 88% | 20.3<br><sub>22,17,21,21,18</sub> | 10.8<br><sub>24,14,10,15,4</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>5,1,5,4,1</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 3.9<br><sub>3,2,0,6,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.7<br><sub>3,0,2,2,0</sub> |  | 1.1 | 0.3 | 1.9 | 18.0 |
| Nikola Vucevic (ORL) | 91% | 18.3<br><sub>10,11,13,12,33</sub> | 7.3<br><sub>0,0,4,13,6</sub> |  | 5.5<br><sub>3,5,5,6,11</sub> |  | 1.8<br><sub>0,1,2,2,2</sub> |  | 0.7<br><sub>0,0,0,1,0</sub> |  | 0.4 | 0.4 | 0.9 | 14.7 |
| Jevon Carter (ORL) | 91% | 14.2<br><sub>6,6,12,19,17</sub> | 5.1<br><sub>0,3,2,9,2</sub> |  | 1.2<br><sub>0,0,1,0,0</sub> |  | 1.6<br><sub>0,1,3,3,1</sub> |  | 0.7<br><sub>0,0,0,2,0</sub> |  | 0.7 | 0.2 | 0.5 | 7.9 |
| Jamal Cain (ORL) | 63% | 10.2<br><sub>-,2,4,7,-</sub> | 3.7<br><sub>-,0,3,1,-</sub> |  | 1.9<br><sub>-,0,1,0,-</sub> |  | 0.5<br><sub>-,0,0,0,-</sub> |  | 0.3<br><sub>-,0,1,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.0 |
| Jase Richardson (ORL) | 58% | 9.7<br><sub>-,2,4,8,-</sub> | 3.7<br><sub>-,4,4,4,-</sub> |  | 1.0<br><sub>-,0,0,2,-</sub> |  | 1.1<br><sub>-,0,0,2,-</sub> |  | 0.2<br><sub>-,0,0,0,-</sub> |  | 0.4 | 0.1 | 0.5 | 5.7 |
| Alex Morales (ORL) | 52% | 7.8<br><sub>-,-,4,4,-</sub> | 1.9<br><sub>-,-,0,0,-</sub> |  | 1.2<br><sub>-,-,1,0,-</sub> |  | 0.7<br><sub>-,-,0,1,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.7 |
| Colin Castleton (ORL) | 52% | 6.5<br><sub>-,-,4,3,-</sub> | 2.4<br><sub>-,-,0,3,-</sub> |  | 2.0<br><sub>-,-,1,1,-</sub> |  | 0.4<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.8 |

</details>


### CHI @ DAL
Out: Sergio de Larrea (DAL), Kyrie Irving (DAL), Dereck Lively II (DAL), P.J. Washington (DAL), Tobe Awaka (CHI), Jaylin Sellers (CHI), Caleb Wilson (CHI)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.4–118.6 | CHI 31% | 3.27 / 1.44 | DAL -7.5 | 229.5 | DAL -6.5 covers 52%; o227.5 55% |
| Expected (weighted by chance each plays) | 114.1–117.2 | CHI 41% | 2.41 / 1.71 | DAL -3.5 | 231.5 | DAL -6.5 covers 42%; o227.5 58% |
| if Norman Powell plays | 112.9–116.9 | CHI 39% | 2.57 / 1.64 | DAL -4.5 | 229.5 | DAL -6.5 covers 44%; o227.5 54% |
| if Tre Jones plays | 113.3–117.1 | CHI 40% | 2.52 / 1.66 | DAL -4.5 | 230.5 | DAL -6.5 covers 43%; o227.5 56% |
| if Jalen Smith plays | 112.6–116.6 | CHI 39% | 2.57 / 1.64 | DAL -4.5 | 228.5 | DAL -6.5 covers 44%; o227.5 53% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Norman Powell (CHI) | Questionable | 55% | 32.9 | 23.4 | 3.3 | 3.1 | 2.8 | 1.1 | 0.2 | 2.6 | 29.9 | full tables below |
| Noa Essengue (CHI) | Questionable | 55% | 18.9 | 8.4 | 3.7 | 1.1 | 0.9 | 0.7 | 0.3 | 1.0 | 13.2 | small |
| Tre Jones (CHI) | Questionable | 55% | 25.1 | 15.8 | 3.1 | 5.6 | 0.4 | 1.1 | 0.2 | 1.7 | 24.5 | full tables below |
| Jalen Smith (CHI) | Doubtful | 20% | 29.2 | 15.0 | 8.0 | 2.6 | 2.0 | 0.7 | 0.9 | 1.8 | 25.5 | full tables below |

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Josh Giddey | 92% | 33.1<br><sub>32,26,30,26,33</sub> | 18.6<br><sub>18,9,14,9,13</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 8.2<br><sub>8,3,8,10,10</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 9.6<br><sub>4,11,7,6,10</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>3,1,2,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.6 | 3.8 | 36.4 |
| Isaac Okoro | 99% | 32.5<br><sub>34,28,27,26,35</sub> | 12.9<br><sub>9,18,12,15,14</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>3,7,4,2,1</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.7<br><sub>2,2,2,1,5</sub> |  | 1.5<br><sub>1,3,0,2,3</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.6 | 1.3 | 19.2 |
| Matas Buzelis | 99% | 30.9<br><sub>26,37,22,28,25</sub> | 20.5<br><sub>10,18,12,19,12</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 5.5<br><sub>2,8,5,3,2</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>5,2,0,4,1</sub> |  | 2.4<br><sub>2,3,0,3,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.7 | 1.4 | 2.8 | 28.5 |
| Patrick Williams | 91% | 28.7<br><sub>18,16,22,21,25</sub> | 11.5<br><sub>0,3,10,11,5</sub> |  | 4.1<br><sub>1,0,5,3,3</sub> |  | 2.3<br><sub>3,2,0,0,3</sub> |  | 1.6<br><sub>0,1,2,2,1</sub> |  | 1.0 | 0.6 | 1.6 | 17.9 |
| Buddy Hield | 98% | 26.4<br><sub>22,18,13,16,20</sub> | 14.7<br><sub>10,14,6,16,7</sub> |  | 4.3<br><sub>5,3,2,5,4</sub> |  | 2.6<br><sub>1,1,1,3,4</sub> |  | 2.8<br><sub>1,4,2,4,1</sub> |  | 1.0 | 0.2 | 1.6 | 21.6 |
| Nic Claxton | 99% | 25.6<br><sub>24,24,25,18,20</sub> | 10.7<br><sub>5,15,6,6,8</sub> | 11.5 · –<br><sub>o 43% · u 57%</sub> | 6.2<br><sub>6,5,6,5,4</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>2,0,3,1,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.1 | 1.3 | 19.0 |
| Jordan Hawkins | 91% | 25.2<br><sub>-,28,-,-,4</sub> | 12.6<br><sub>-,19,-,-,0</sub> |  | 3.0<br><sub>-,1,-,-,1</sub> |  | 1.9<br><sub>-,0,-,-,0</sub> |  | 2.0<br><sub>-,3,-,-,0</sub> |  | 0.7 | 0.3 | 1.3 | 17.4 |
| Leonard Miller | 52% | 17.8<br><sub>-,-,-,7,-</sub> | 8.5<br><sub>-,-,-,7,-</sub> |  | 4.5<br><sub>-,-,-,3,-</sub> |  | 1.2<br><sub>-,-,-,0,-</sub> |  | 0.8<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.6 | 1.0 | 14.2 |
| Dailyn Swain | 52% | 17.6<br><sub>-,-,-,13,-</sub> | 7.0<br><sub>-,-,-,2,-</sub> |  | 2.4<br><sub>-,-,-,3,-</sub> |  | 2.6<br><sub>-,-,-,5,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.7 | 0.2 | 1.1 | 12.0 |
| Zach Collins | 48% | 17.5<br><sub>-,-,-,6,-</sub> | 7.6<br><sub>-,-,-,2,-</sub> |  | 4.8<br><sub>-,-,-,5,-</sub> |  | 1.9<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.5 | 1.1 | 14.2 |
| Orlando Robinson | 25% | 13.5<br><sub>-,-,-,-,-</sub> | 5.4<br><sub>-,-,-,-,-</sub> |  | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.9 | 10.9 |

</details>

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg | 99% | 37.8<br><sub>41,37,38,41,39</sub> | 29.7<br><sub>38,25,35,35,19</sub> | 29.5 · –<br><sub>o 48% · u 52%</sub> | 7.5<br><sub>7,8,7,7,13</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 8.5<br><sub>8,10,11,13,13</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>2,0,2,1,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.9 | 1.1 | 3.6 | 45.8 |
| Daniel Gafford | 99% | 30.3<br><sub>33,31,29,30,27</sub> | 14.6<br><sub>32,22,16,9,18</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 8.7<br><sub>11,9,11,7,8</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>5,1,1,3,0</sub> |  | 0.3<br><sub>3,2,1,0,0</sub> | 0.5<br><sub>o 25% · u 75%</sub> | 1.2 | 1.8 | 1.5 | 25.4 |
| Caleb Martin | 99% | 29.0<br><sub>-,16,28,36,24</sub> | 8.7<br><sub>-,7,4,11,2</sub> | 6.5 · –<br><sub>o 56% · u 44%</sub> | 4.3<br><sub>-,3,2,4,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 3.0<br><sub>-,2,4,2,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0<br><sub>-,1,0,2,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.4 | 0.4 | 1.1 | 16.0 |
| Santi Aldama | 99% | 28.0<br><sub>32,21,15,15,39</sub> | 13.1<br><sub>5,10,3,10,23</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 6.2<br><sub>11,3,1,1,9</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>3,1,3,0,5</sub> |  | 1.5<br><sub>1,2,0,1,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.6 | 1.2 | 21.6 |
| Zaccharie Risacher | 99% | 27.4<br><sub>23,15,28,26,22</sub> | 11.0<br><sub>6,3,18,13,12</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>4,1,2,3,3</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>2,1,0,1,1</sub> |  | 1.1<br><sub>0,1,2,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.8 | 1.1 | 17.1 |
| Naji Marshall | 98% | 26.5<br><sub>5,19,19,29,25</sub> | 13.6<br><sub>0,9,3,24,15</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>1,1,3,0,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 3.0<br><sub>0,1,2,1,1</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.0<br><sub>0,1,0,3,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.4 | 0.1 | 1.5 | 20.1 |
| Morez Johnson Jr. | 99% | 20.2<br><sub>14,18,22,30,8</sub> | 8.0<br><sub>4,9,2,12,3</sub> |  | 4.4<br><sub>2,2,8,9,2</sub> |  | 1.7<br><sub>1,2,1,1,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.3 | 1.1 | 14.1 |
| Walter Clayton Jr. | 98% | 18.9<br><sub>5,4,21,9,15</sub> | 8.3<br><sub>0,8,16,5,11</sub> |  | 2.2<br><sub>0,0,2,0,1</sub> |  | 3.0<br><sub>1,0,1,2,4</sub> |  | 1.1<br><sub>0,2,2,1,3</sub> |  | 0.7 | 0.2 | 1.3 | 13.6 |
| Max Christie | 99% | 18.1<br><sub>17,14,12,4,12</sub> | 7.2<br><sub>3,3,6,0,3</sub> |  | 2.2<br><sub>2,1,1,1,1</sub> |  | 1.0<br><sub>0,1,0,0,0</sub> |  | 1.1<br><sub>1,1,2,0,1</sub> |  | 0.6 | 0.3 | 0.7 | 10.3 |
| Marcus Sasser | 52% | 13.1<br><sub>-,-,1,-,9</sub> | 4.8<br><sub>-,-,0,-,0</sub> |  | 1.1<br><sub>-,-,0,-,0</sub> |  | 1.5<br><sub>-,-,0,-,0</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.5 | 0.1 | 0.6 | 7.4 |
| Moussa Cisse | 58% | 11.9<br><sub>-,2,1,-,19</sub> | 3.6<br><sub>-,0,2,-,2</sub> |  | 4.9<br><sub>-,1,0,-,9</sub> |  | 0.3<br><sub>-,0,0,-,0</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.4 | 1.0 | 0.6 | 8.9 |
| Tobi Lawal | 52% | 7.4<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.6 |

</details>

<details><summary>if Norman Powell plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Norman Powell (CHI) | 100% | 32.9<br><sub>26,-,34,25,31</sub> | 23.4<br><sub>14,-,34,14,24</sub> | 21.5 · – | 3.3<br><sub>1,-,3,2,1</sub> | 3.5 | 3.1<br><sub>2,-,2,2,1</sub> | 2.5 | 2.8<br><sub>1,-,5,2,4</sub> | 2.5 | 1.1 | 0.2 | 2.6 | 29.9 |
| Josh Giddey (CHI) | 92% | 32.6<br><sub>32,26,30,26,33</sub> | 15.2<br><sub>18,9,14,9,13</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 7.8<br><sub>8,3,8,10,10</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 9.4<br><sub>4,11,7,6,10</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>3,1,2,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.6 | 3.2 | 32.4 |
| Isaac Okoro (CHI) | 99% | 31.8<br><sub>34,28,27,26,35</sub> | 11.5<br><sub>9,18,12,15,14</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>3,7,4,2,1</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.5<br><sub>2,2,2,1,5</sub> |  | 1.4<br><sub>1,3,0,2,3</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.5 | 1.1 | 17.6 |
| Matas Buzelis (CHI) | 99% | 30.6<br><sub>26,37,22,28,25</sub> | 18.5<br><sub>10,18,12,19,12</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>2,8,5,3,2</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>5,2,0,4,1</sub> |  | 2.3<br><sub>2,3,0,3,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.6 | 1.5 | 2.4 | 26.1 |
| Patrick Williams (CHI) | 91% | 24.6<br><sub>18,16,22,21,25</sub> | 8.7<br><sub>0,3,10,11,5</sub> |  | 3.5<br><sub>1,0,5,3,3</sub> |  | 1.8<br><sub>3,2,0,0,3</sub> |  | 1.2<br><sub>0,1,2,2,1</sub> |  | 0.8 | 0.5 | 1.2 | 14.1 |
| Nic Claxton (CHI) | 99% | 22.9<br><sub>24,24,25,18,20</sub> | 8.9<br><sub>5,15,6,6,8</sub> | 11.5 · –<br><sub>o 43% · u 57%</sub> | 5.5<br><sub>6,5,6,5,4</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>2,0,3,1,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.0 | 1.1 | 16.3 |
| Buddy Hield (CHI) | 98% | 22.7<br><sub>22,18,13,16,20</sub> | 11.7<br><sub>10,14,6,16,7</sub> |  | 3.6<br><sub>5,3,2,5,4</sub> |  | 2.1<br><sub>1,1,1,3,4</sub> |  | 2.2<br><sub>1,4,2,4,1</sub> |  | 0.9 | 0.2 | 1.2 | 17.4 |
| Jordan Hawkins (CHI) | 91% | 18.2<br><sub>-,28,-,-,4</sub> | 8.4<br><sub>-,19,-,-,0</sub> |  | 2.2<br><sub>-,1,-,-,1</sub> |  | 1.3<br><sub>-,0,-,-,0</sub> |  | 1.2<br><sub>-,3,-,-,0</sub> |  | 0.5 | 0.2 | 0.8 | 11.9 |
| Leonard Miller (CHI) | 52% | 14.5<br><sub>-,-,-,7,-</sub> | 6.6<br><sub>-,-,-,7,-</sub> |  | 3.6<br><sub>-,-,-,3,-</sub> |  | 1.0<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.5 | 0.8 | 11.2 |
| Zach Collins (CHI) | 48% | 14.0<br><sub>-,-,-,6,-</sub> | 5.7<br><sub>-,-,-,2,-</sub> |  | 3.8<br><sub>-,-,-,5,-</sub> |  | 1.4<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.4 | 0.8 | 10.9 |
| Dailyn Swain (CHI) | 52% | 12.0<br><sub>-,-,-,13,-</sub> | 4.7<br><sub>-,-,-,2,-</sub> |  | 1.6<br><sub>-,-,-,3,-</sub> |  | 1.9<br><sub>-,-,-,5,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.1 | 0.8 | 8.2 |
| Orlando Robinson (CHI) | 25% | 11.0<br><sub>-,-,-,-,-</sub> | 4.3<br><sub>-,-,-,-,-</sub> |  | 3.1<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.7 | 8.6 |
| Cooper Flagg (DAL) | 99% | 37.9<br><sub>41,37,38,41,39</sub> | 29.5<br><sub>38,25,35,35,19</sub> | 29.5 · –<br><sub>o 48% · u 52%</sub> | 7.6<br><sub>7,8,7,7,13</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 8.5<br><sub>8,10,11,13,13</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>2,0,2,1,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 2.0 | 1.1 | 3.6 | 45.6 |
| Daniel Gafford (DAL) | 99% | 30.2<br><sub>33,31,29,30,27</sub> | 14.4<br><sub>32,22,16,9,18</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 8.8<br><sub>11,9,11,7,8</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>5,1,1,3,0</sub> |  | 0.3<br><sub>3,2,1,0,0</sub> | 0.5<br><sub>o 25% · u 75%</sub> | 1.2 | 1.7 | 1.5 | 25.3 |
| Caleb Martin (DAL) | 99% | 29.1<br><sub>-,16,28,36,24</sub> | 8.6<br><sub>-,7,4,11,2</sub> | 6.5 · –<br><sub>o 56% · u 44%</sub> | 4.3<br><sub>-,3,2,4,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 3.0<br><sub>-,2,4,2,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0<br><sub>-,1,0,2,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.5 | 0.4 | 1.1 | 15.9 |
| Santi Aldama (DAL) | 99% | 27.9<br><sub>32,21,15,15,39</sub> | 12.9<br><sub>5,10,3,10,23</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 6.1<br><sub>11,3,1,1,9</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>3,1,3,0,5</sub> |  | 1.5<br><sub>1,2,0,1,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.6 | 1.2 | 21.3 |
| Zaccharie Risacher (DAL) | 99% | 27.4<br><sub>23,15,28,26,22</sub> | 11.0<br><sub>6,3,18,13,12</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>4,1,2,3,3</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>2,1,0,1,1</sub> |  | 1.1<br><sub>0,1,2,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.8 | 1.1 | 17.1 |
| Naji Marshall (DAL) | 98% | 26.4<br><sub>5,19,19,29,25</sub> | 13.5<br><sub>0,9,3,24,15</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>1,1,3,0,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 3.0<br><sub>0,1,2,1,1</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.0<br><sub>0,1,0,3,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.4 | 0.1 | 1.5 | 19.9 |
| Morez Johnson Jr. (DAL) | 99% | 20.2<br><sub>14,18,22,30,8</sub> | 7.9<br><sub>4,9,2,12,3</sub> |  | 4.4<br><sub>2,2,8,9,2</sub> |  | 1.7<br><sub>1,2,1,1,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.3 | 1.1 | 14.0 |
| Walter Clayton Jr. (DAL) | 98% | 19.1<br><sub>5,4,21,9,15</sub> | 8.3<br><sub>0,8,16,5,11</sub> |  | 2.2<br><sub>0,0,2,0,1</sub> |  | 3.0<br><sub>1,0,1,2,4</sub> |  | 1.1<br><sub>0,2,2,1,3</sub> |  | 0.7 | 0.2 | 1.3 | 13.6 |
| Max Christie (DAL) | 99% | 18.0<br><sub>17,14,12,4,12</sub> | 7.0<br><sub>3,3,6,0,3</sub> |  | 2.1<br><sub>2,1,1,1,1</sub> |  | 1.0<br><sub>0,1,0,0,0</sub> |  | 1.0<br><sub>1,1,2,0,1</sub> |  | 0.6 | 0.3 | 0.6 | 10.1 |
| Marcus Sasser (DAL) | 52% | 13.1<br><sub>-,-,1,-,9</sub> | 4.8<br><sub>-,-,0,-,0</sub> |  | 1.1<br><sub>-,-,0,-,0</sub> |  | 1.5<br><sub>-,-,0,-,0</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.5 | 0.1 | 0.6 | 7.5 |
| Moussa Cisse (DAL) | 58% | 12.1<br><sub>-,2,1,-,19</sub> | 3.7<br><sub>-,0,2,-,2</sub> |  | 5.0<br><sub>-,1,0,-,9</sub> |  | 0.4<br><sub>-,0,0,-,0</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.5 | 1.1 | 0.6 | 9.0 |
| Tobi Lawal (DAL) | 52% | 7.4<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.6 |

</details>

<details><summary>if Jalen Smith plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Josh Giddey (CHI) | 92% | 32.9<br><sub>32,26,30,26,33</sub> | 17.1<br><sub>18,9,14,9,13</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 7.7<br><sub>8,3,8,10,10</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 9.8<br><sub>4,11,7,6,10</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>3,1,2,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.6 | 3.6 | 34.6 |
| Isaac Okoro (CHI) | 99% | 31.3<br><sub>34,28,27,26,35</sub> | 12.0<br><sub>9,18,12,15,14</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>3,7,4,2,1</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.5<br><sub>2,2,2,1,5</sub> |  | 1.4<br><sub>1,3,0,2,3</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.5 | 1.2 | 17.9 |
| Matas Buzelis (CHI) | 99% | 30.6<br><sub>26,37,22,28,25</sub> | 19.2<br><sub>10,18,12,19,12</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 5.1<br><sub>2,8,5,3,2</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>5,2,0,4,1</sub> |  | 2.3<br><sub>2,3,0,3,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.6 | 1.4 | 2.5 | 26.8 |
| Jalen Smith (CHI) | 100% | 29.2<br><sub>24,24,29,24,28</sub> | 15.0<br><sub>14,4,4,12,13</sub> |  | 8.0<br><sub>9,10,7,8,5</sub> |  | 2.6<br><sub>1,4,3,4,0</sub> |  | 2.0<br><sub>3,0,1,2,1</sub> |  | 0.7 | 0.9 | 1.8 | 25.5 |
| Patrick Williams (CHI) | 91% | 23.8<br><sub>18,16,22,21,25</sub> | 8.9<br><sub>0,3,10,11,5</sub> |  | 3.3<br><sub>1,0,5,3,3</sub> |  | 1.8<br><sub>3,2,0,0,3</sub> |  | 1.2<br><sub>0,1,2,2,1</sub> |  | 0.8 | 0.5 | 1.4 | 14.0 |
| Buddy Hield (CHI) | 98% | 23.6<br><sub>22,18,13,16,20</sub> | 12.9<br><sub>10,14,6,16,7</sub> |  | 3.6<br><sub>5,3,2,5,4</sub> |  | 2.3<br><sub>1,1,1,3,4</sub> |  | 2.4<br><sub>1,4,2,4,1</sub> |  | 0.9 | 0.2 | 1.4 | 18.9 |
| Nic Claxton (CHI) | 99% | 23.5<br><sub>24,24,25,18,20</sub> | 9.6<br><sub>5,15,6,6,8</sub> | 11.5 · –<br><sub>o 43% · u 57%</sub> | 5.5<br><sub>6,5,6,5,4</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>2,0,3,1,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.0 | 1.2 | 17.1 |
| Jordan Hawkins (CHI) | 91% | 19.8<br><sub>-,28,-,-,4</sub> | 9.7<br><sub>-,19,-,-,0</sub> |  | 2.2<br><sub>-,1,-,-,1</sub> |  | 1.5<br><sub>-,0,-,-,0</sub> |  | 1.4<br><sub>-,3,-,-,0</sub> |  | 0.5 | 0.2 | 1.0 | 13.3 |
| Dailyn Swain (CHI) | 52% | 14.3<br><sub>-,-,-,13,-</sub> | 5.7<br><sub>-,-,-,2,-</sub> |  | 1.9<br><sub>-,-,-,3,-</sub> |  | 2.2<br><sub>-,-,-,5,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.6 | 0.2 | 1.0 | 9.7 |
| Leonard Miller (CHI) | 52% | 13.6<br><sub>-,-,-,7,-</sub> | 6.6<br><sub>-,-,-,7,-</sub> |  | 3.3<br><sub>-,-,-,3,-</sub> |  | 0.9<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.4 | 0.8 | 10.8 |
| Zach Collins (CHI) | 48% | 13.5<br><sub>-,-,-,6,-</sub> | 6.0<br><sub>-,-,-,2,-</sub> |  | 3.5<br><sub>-,-,-,5,-</sub> |  | 1.4<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.4 | 0.8 | 10.9 |
| Orlando Robinson (CHI) | 25% | 11.5<br><sub>-,-,-,-,-</sub> | 4.7<br><sub>-,-,-,-,-</sub> |  | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.8 | 9.2 |
| Cooper Flagg (DAL) | 99% | 37.8<br><sub>41,37,38,41,39</sub> | 29.6<br><sub>38,25,35,35,19</sub> | 29.5 · –<br><sub>o 48% · u 52%</sub> | 7.6<br><sub>7,8,7,7,13</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 8.5<br><sub>8,10,11,13,13</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>2,0,2,1,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.9 | 1.1 | 3.6 | 45.7 |
| Daniel Gafford (DAL) | 99% | 30.2<br><sub>33,31,29,30,27</sub> | 14.5<br><sub>32,22,16,9,18</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 8.8<br><sub>11,9,11,7,8</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>5,1,1,3,0</sub> |  | 0.3<br><sub>3,2,1,0,0</sub> | 0.5<br><sub>o 25% · u 75%</sub> | 1.2 | 1.8 | 1.5 | 25.3 |
| Caleb Martin (DAL) | 99% | 29.1<br><sub>-,16,28,36,24</sub> | 8.6<br><sub>-,7,4,11,2</sub> | 6.5 · –<br><sub>o 56% · u 44%</sub> | 4.3<br><sub>-,3,2,4,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 3.0<br><sub>-,2,4,2,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0<br><sub>-,1,0,2,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.4 | 0.4 | 1.1 | 16.0 |
| Santi Aldama (DAL) | 99% | 28.0<br><sub>32,21,15,15,39</sub> | 12.9<br><sub>5,10,3,10,23</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 6.2<br><sub>11,3,1,1,9</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>3,1,3,0,5</sub> |  | 1.5<br><sub>1,2,0,1,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.6 | 1.2 | 21.4 |
| Zaccharie Risacher (DAL) | 99% | 27.3<br><sub>23,15,28,26,22</sub> | 11.0<br><sub>6,3,18,13,12</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>4,1,2,3,3</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>2,1,0,1,1</sub> |  | 1.1<br><sub>0,1,2,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.8 | 1.1 | 17.1 |
| Naji Marshall (DAL) | 98% | 26.5<br><sub>5,19,19,29,25</sub> | 13.4<br><sub>0,9,3,24,15</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>1,1,3,0,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 3.1<br><sub>0,1,2,1,1</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.0<br><sub>0,1,0,3,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.4 | 0.1 | 1.5 | 19.9 |
| Morez Johnson Jr. (DAL) | 99% | 20.2<br><sub>14,18,22,30,8</sub> | 7.9<br><sub>4,9,2,12,3</sub> |  | 4.4<br><sub>2,2,8,9,2</sub> |  | 1.7<br><sub>1,2,1,1,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.3 | 1.1 | 14.0 |
| Walter Clayton Jr. (DAL) | 98% | 19.0<br><sub>5,4,21,9,15</sub> | 8.3<br><sub>0,8,16,5,11</sub> |  | 2.3<br><sub>0,0,2,0,1</sub> |  | 3.0<br><sub>1,0,1,2,4</sub> |  | 1.1<br><sub>0,2,2,1,3</sub> |  | 0.8 | 0.2 | 1.3 | 13.5 |
| Max Christie (DAL) | 99% | 18.0<br><sub>17,14,12,4,12</sub> | 7.1<br><sub>3,3,6,0,3</sub> |  | 2.1<br><sub>2,1,1,1,1</sub> |  | 1.0<br><sub>0,1,0,0,0</sub> |  | 1.1<br><sub>1,1,2,0,1</sub> |  | 0.6 | 0.3 | 0.7 | 10.2 |
| Marcus Sasser (DAL) | 52% | 13.1<br><sub>-,-,1,-,9</sub> | 4.8<br><sub>-,-,0,-,0</sub> |  | 1.1<br><sub>-,-,0,-,0</sub> |  | 1.5<br><sub>-,-,0,-,0</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.5 | 0.1 | 0.6 | 7.5 |
| Moussa Cisse (DAL) | 58% | 12.0<br><sub>-,2,1,-,19</sub> | 3.6<br><sub>-,0,2,-,2</sub> |  | 4.9<br><sub>-,1,0,-,9</sub> |  | 0.4<br><sub>-,0,0,-,0</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.4 | 1.0 | 0.6 | 8.9 |
| Tobi Lawal (DAL) | 52% | 7.5<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.6 |

</details>

<details><summary>if Tre Jones plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Josh Giddey (CHI) | 92% | 32.7<br><sub>32,26,30,26,33</sub> | 16.6<br><sub>18,9,14,9,13</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 7.8<br><sub>8,3,8,10,10</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 9.3<br><sub>4,11,7,6,10</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>3,1,2,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.6 | 3.2 | 33.8 |
| Isaac Okoro (CHI) | 99% | 31.8<br><sub>34,28,27,26,35</sub> | 12.0<br><sub>9,18,12,15,14</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>3,7,4,2,1</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.4<br><sub>2,2,2,1,5</sub> |  | 1.4<br><sub>1,3,0,2,3</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.5 | 1.2 | 17.9 |
| Matas Buzelis (CHI) | 99% | 30.9<br><sub>26,37,22,28,25</sub> | 19.3<br><sub>10,18,12,19,12</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>2,8,5,3,2</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>5,2,0,4,1</sub> |  | 2.4<br><sub>2,3,0,3,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.6 | 1.5 | 2.3 | 26.9 |
| Patrick Williams (CHI) | 91% | 26.4<br><sub>18,16,22,21,25</sub> | 9.9<br><sub>0,3,10,11,5</sub> |  | 3.8<br><sub>1,0,5,3,3</sub> |  | 1.9<br><sub>3,2,0,0,3</sub> |  | 1.4<br><sub>0,1,2,2,1</sub> |  | 0.9 | 0.6 | 1.4 | 15.5 |
| Tre Jones (CHI) | 100% | 25.1<br><sub>20,25,18,17,19</sub> | 15.8<br><sub>17,11,13,13,15</sub> | 11.5 · – | 3.1<br><sub>3,0,3,0,3</sub> |  | 5.6<br><sub>1,5,4,11,4</sub> | 4.5 | 0.4<br><sub>1,0,0,0,0</sub> |  | 1.1 | 0.2 | 1.7 | 24.5 |
| Buddy Hield (CHI) | 98% | 24.3<br><sub>22,18,13,16,20</sub> | 13.0<br><sub>10,14,6,16,7</sub> |  | 3.8<br><sub>5,3,2,5,4</sub> |  | 2.2<br><sub>1,1,1,3,4</sub> |  | 2.5<br><sub>1,4,2,4,1</sub> |  | 0.9 | 0.2 | 1.3 | 19.1 |
| Nic Claxton (CHI) | 99% | 24.1<br><sub>24,24,25,18,20</sub> | 9.5<br><sub>5,15,6,6,8</sub> | 11.5 · –<br><sub>o 43% · u 57%</sub> | 5.8<br><sub>6,5,6,5,4</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>2,0,3,1,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.2 | 17.3 |
| Jordan Hawkins (CHI) | 91% | 19.9<br><sub>-,28,-,-,4</sub> | 9.5<br><sub>-,19,-,-,0</sub> |  | 2.3<br><sub>-,1,-,-,1</sub> |  | 1.4<br><sub>-,0,-,-,0</sub> |  | 1.4<br><sub>-,3,-,-,0</sub> |  | 0.5 | 0.2 | 0.9 | 13.2 |
| Leonard Miller (CHI) | 52% | 15.3<br><sub>-,-,-,7,-</sub> | 7.1<br><sub>-,-,-,7,-</sub> |  | 3.8<br><sub>-,-,-,3,-</sub> |  | 1.0<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.5 | 0.8 | 11.9 |
| Zach Collins (CHI) | 48% | 15.2<br><sub>-,-,-,6,-</sub> | 6.5<br><sub>-,-,-,2,-</sub> |  | 4.0<br><sub>-,-,-,5,-</sub> |  | 1.5<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.5 | 0.9 | 12.0 |
| Dailyn Swain (CHI) | 52% | 13.6<br><sub>-,-,-,13,-</sub> | 5.3<br><sub>-,-,-,2,-</sub> |  | 1.8<br><sub>-,-,-,3,-</sub> |  | 1.9<br><sub>-,-,-,5,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.6 | 0.2 | 0.9 | 9.1 |
| Orlando Robinson (CHI) | 25% | 11.6<br><sub>-,-,-,-,-</sub> | 4.5<br><sub>-,-,-,-,-</sub> |  | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.7 | 9.1 |
| Cooper Flagg (DAL) | 99% | 37.9<br><sub>41,37,38,41,39</sub> | 29.6<br><sub>38,25,35,35,19</sub> | 29.5 · –<br><sub>o 48% · u 52%</sub> | 7.6<br><sub>7,8,7,7,13</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 8.5<br><sub>8,10,11,13,13</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>2,0,2,1,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.9 | 1.1 | 3.6 | 45.6 |
| Daniel Gafford (DAL) | 99% | 30.2<br><sub>33,31,29,30,27</sub> | 14.5<br><sub>32,22,16,9,18</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 8.7<br><sub>11,9,11,7,8</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>5,1,1,3,0</sub> |  | 0.3<br><sub>3,2,1,0,0</sub> | 0.5<br><sub>o 25% · u 75%</sub> | 1.2 | 1.8 | 1.5 | 25.2 |
| Caleb Martin (DAL) | 99% | 29.1<br><sub>-,16,28,36,24</sub> | 8.6<br><sub>-,7,4,11,2</sub> | 6.5 · –<br><sub>o 56% · u 44%</sub> | 4.3<br><sub>-,3,2,4,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 3.0<br><sub>-,2,4,2,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0<br><sub>-,1,0,2,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.5 | 0.4 | 1.1 | 16.0 |
| Santi Aldama (DAL) | 99% | 27.9<br><sub>32,21,15,15,39</sub> | 12.9<br><sub>5,10,3,10,23</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 6.1<br><sub>11,3,1,1,9</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>3,1,3,0,5</sub> |  | 1.4<br><sub>1,2,0,1,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.6 | 1.2 | 21.3 |
| Zaccharie Risacher (DAL) | 99% | 27.5<br><sub>23,15,28,26,22</sub> | 11.0<br><sub>6,3,18,13,12</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>4,1,2,3,3</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>2,1,0,1,1</sub> |  | 1.1<br><sub>0,1,2,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.8 | 1.1 | 17.1 |
| Naji Marshall (DAL) | 98% | 26.4<br><sub>5,19,19,29,25</sub> | 13.5<br><sub>0,9,3,24,15</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>1,1,3,0,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 3.0<br><sub>0,1,2,1,1</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.0<br><sub>0,1,0,3,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.4 | 0.1 | 1.5 | 20.0 |
| Morez Johnson Jr. (DAL) | 99% | 20.2<br><sub>14,18,22,30,8</sub> | 7.9<br><sub>4,9,2,12,3</sub> |  | 4.4<br><sub>2,2,8,9,2</sub> |  | 1.7<br><sub>1,2,1,1,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.3 | 1.1 | 14.1 |
| Walter Clayton Jr. (DAL) | 98% | 19.0<br><sub>5,4,21,9,15</sub> | 8.3<br><sub>0,8,16,5,11</sub> |  | 2.3<br><sub>0,0,2,0,1</sub> |  | 3.0<br><sub>1,0,1,2,4</sub> |  | 1.1<br><sub>0,2,2,1,3</sub> |  | 0.7 | 0.2 | 1.3 | 13.6 |
| Max Christie (DAL) | 99% | 18.0<br><sub>17,14,12,4,12</sub> | 7.0<br><sub>3,3,6,0,3</sub> |  | 2.1<br><sub>2,1,1,1,1</sub> |  | 1.0<br><sub>0,1,0,0,0</sub> |  | 1.0<br><sub>1,1,2,0,1</sub> |  | 0.6 | 0.3 | 0.6 | 10.2 |
| Marcus Sasser (DAL) | 52% | 13.2<br><sub>-,-,1,-,9</sub> | 4.9<br><sub>-,-,0,-,0</sub> |  | 1.1<br><sub>-,-,0,-,0</sub> |  | 1.5<br><sub>-,-,0,-,0</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.5 | 0.1 | 0.6 | 7.5 |
| Moussa Cisse (DAL) | 58% | 12.0<br><sub>-,2,1,-,19</sub> | 3.6<br><sub>-,0,2,-,2</sub> |  | 5.0<br><sub>-,1,0,-,9</sub> |  | 0.4<br><sub>-,0,0,-,0</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.5 | 1.0 | 0.6 | 8.9 |
| Tobi Lawal (DAL) | 52% | 7.4<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.6 |

</details>


### LAL @ DEN
Out: Trevon Brazile (DEN), Cam Whitmore (DEN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 118.2–118.6 | LAL 49% | 2.03 / 1.97 | DEN +0.5 | 236.5 | DEN -5.5 covers 36%; o232.5 59% |
| Expected (weighted by chance each plays) | 118.6–118.8 | LAL 49% | 2.04 / 1.96 | DEN +0.5 | 237.5 | DEN -5.5 covers 35%; o232.5 60% |
| if Rui Hachimura plays | 118.2–118.6 | LAL 49% | 2.03 / 1.97 | DEN +0.5 | 236.5 | DEN -5.5 covers 36%; o232.5 59% |
| if Derrick Jones Jr. plays | 118.2–118.6 | LAL 49% | 2.03 / 1.97 | DEN +0.5 | 236.5 | DEN -5.5 covers 36%; o232.5 59% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Matisse Thybulle (LAL) | Day-To-Day | 70% | 16.4 | 4.7 | 2.0 | 0.8 | 0.6 | 1.4 | 0.4 | 0.5 | 7.5 | small |
| Rui Hachimura (DEN) | Questionable | 55% | 25.4 | 11.1 | 4.4 | 1.2 | 1.5 | 0.7 | 0.3 | 0.9 | 16.7 | full tables below |
| Kris Dunn (DEN) | Questionable | 55% | 17.3 | 4.6 | 2.5 | 2.4 | 0.3 | 1.1 | 0.2 | 1.0 | 9.5 | small |
| Derrick Jones Jr. (DEN) | Questionable | 55% | 24.6 | 8.9 | 3.6 | 1.1 | 1.0 | 0.9 | 0.7 | 0.9 | 13.6 | full tables below |

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic | 99% | 37.4<br><sub>37,-,-,35,37</sub> | 33.3<br><sub>27,-,-,42,42</sub> | 32.5 · –<br><sub>o 50% · u 50%</sub> | 6.8<br><sub>10,-,-,4,7</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 8.2<br><sub>8,-,-,4,11</sub> | 6.5<br><sub>o 59% · u 41%</sub> | 4.0<br><sub>3,-,-,8,6</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.7 | 0.5 | 4.2 | 48.4 |
| Austin Reaves | 99% | 37.1<br><sub>39,35,36,39,38</sub> | 22.9<br><sub>26,34,31,35,35</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>5,3,3,10,7</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 5.6<br><sub>6,7,10,4,8</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>2,0,1,5,6</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.3 | 2.8 | 33.0 |
| Walker Kessler | 99% | 32.6<br><sub>33,35,34,34,30</sub> | 11.1<br><sub>6,12,10,7,12</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 11.2<br><sub>11,12,10,12,8</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>6,4,2,4,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.9 | 1.4 | 24.5 |
| Quentin Grimes | 99% | 30.9<br><sub>21,39,40,32,31</sub> | 12.3<br><sub>14,24,19,14,9</sub> |  | 3.3<br><sub>1,2,8,4,2</sub> |  | 2.8<br><sub>2,3,5,1,3</sub> |  | 1.8<br><sub>2,2,5,3,3</sub> |  | 0.8 | 0.3 | 1.4 | 18.5 |
| Jake LaRavia | 99% | 28.0<br><sub>21,24,29,28,34</sub> | 7.5<br><sub>11,2,15,6,11</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>2,4,8,4,2</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>1,3,3,4,3</sub> |  | 0.8<br><sub>2,0,2,0,2</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.2 | 0.6 | 0.8 | 14.2 |
| Ziaire Williams | 99% | 18.6<br><sub>26,21,17,13,20</sub> | 6.5<br><sub>17,5,4,3,3</sub> |  | 2.3<br><sub>3,2,3,3,1</sub> |  | 1.0<br><sub>2,0,3,0,0</sub> |  | 0.9<br><sub>5,1,0,1,1</sub> |  | 0.8 | 0.2 | 0.6 | 9.8 |
| Collin Sexton | 99% | 16.9<br><sub>11,20,18,11,17</sub> | 9.0<br><sub>7,16,9,6,8</sub> |  | 1.8<br><sub>1,3,1,1,3</sub> |  | 1.9<br><sub>0,2,4,1,2</sub> |  | 0.8<br><sub>1,1,3,0,1</sub> |  | 0.6 | 0.2 | 1.3 | 12.8 |
| Sandro Mamukelashvili | 99% | 15.8<br><sub>14,17,22,17,9</sub> | 6.4<br><sub>6,10,9,4,0</sub> |  | 3.1<br><sub>6,1,3,0,2</sub> |  | 1.1<br><sub>0,0,1,3,1</sub> |  | 0.8<br><sub>1,2,0,0,0</sub> |  | 0.5 | 0.4 | 0.5 | 10.6 |
| Adou Thiero | 80% | 11.1<br><sub>4,9,11,8,19</sub> | 3.6<br><sub>0,2,3,4,11</sub> |  | 2.2<br><sub>1,2,1,1,1</sub> |  | 0.7<br><sub>0,0,1,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.6 | 6.5 |
| Jarred Vanderbilt | 58% | 8.8<br><sub>9,-,4,-,-</sub> | 2.0<br><sub>0,-,2,-,-</sub> |  | 2.5<br><sub>0,-,3,-,-</sub> |  | 0.6<br><sub>1,-,0,-,-</sub> |  | 0.0<br><sub>0,-,0,-,-</sub> |  | 0.4 | 0.2 | 0.3 | 5.0 |
| Arthur Kaluma | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.2 |
| AK Okereke | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Carson Cooper | 38% | 8.4<br><sub>-,13,-,-,-</sub> | 2.7<br><sub>-,4,-,-,-</sub> |  | 2.4<br><sub>-,4,-,-,-</sub> |  | 0.9<br><sub>-,4,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Kevon Looney | 8% | 7.3<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.6 |
| Cameron Carr | 35% | 6.9<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Jaden Hardy | 16% | 6.5<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.5 |
| Chris Manon | 52% | 5.8<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 2.9 |

</details>

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 37.5<br><sub>31,37,32,33,39</sub> | 24.8<br><sub>15,17,31,20,33</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>3,2,5,2,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 6.1<br><sub>6,7,4,2,10</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.8<br><sub>1,1,5,2,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.7 | 2.6 | 35.1 |
| Nikola Jokic | 99% | 37.1<br><sub>35,32,30,34,39</sub> | 26.1<br><sub>30,18,19,30,29</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 11.3<br><sub>13,4,5,5,11</sub> | 10.5<br><sub>o 54% · u 46%</sub> | 9.7<br><sub>10,7,10,6,9</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>2,2,0,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.6 | 0.8 | 4.0 | 47.0 |
| Christian Braun | 99% | 33.9<br><sub>34,30,29,32,33</sub> | 13.2<br><sub>7,10,19,9,6</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>2,4,2,7,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>2,4,2,1,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>1,1,3,1,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.4 | 1.2 | 20.5 |
| Cameron Johnson | 99% | 30.3<br><sub>18,21,23,26,27</sub> | 13.5<br><sub>3,13,13,9,8</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>3,1,5,3,3</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 2.5<br><sub>2,0,8,2,1</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 2.1<br><sub>1,3,2,1,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.1 | 0.3 | 1.2 | 19.6 |
| DeMar DeRozan | 98% | 22.7<br><sub>30,23,21,22,21</sub> | 11.5<br><sub>19,15,9,17,12</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>5,2,1,4,4</sub> |  | 2.7<br><sub>2,3,4,1,4</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.7 | 0.2 | 1.2 | 16.4 |
| Julian Strawther | 91% | 19.0<br><sub>14,23,16,16,22</sub> | 9.5<br><sub>7,17,17,10,10</sub> |  | 2.4<br><sub>6,5,5,1,1</sub> |  | 1.6<br><sub>2,2,1,4,2</sub> |  | 1.2<br><sub>2,3,2,0,2</sub> |  | 0.6 | 0.1 | 0.9 | 13.5 |
| Marvin Bagley III | 99% | 18.1<br><sub>13,12,15,14,20</sub> | 8.3<br><sub>9,5,8,10,6</sub> |  | 4.9<br><sub>4,3,2,1,5</sub> |  | 0.8<br><sub>0,0,0,2,0</sub> |  | 0.5<br><sub>1,1,0,2,0</sub> |  | 0.5 | 0.5 | 0.8 | 14.0 |
| Spencer Jones | 96% | 14.9<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.5 | 6.1 |
| Ryan Nembhard | 88% | 13.2<br><sub>17,11,16,15,9</sub> | 4.2<br><sub>11,0,5,5,0</sub> |  | 1.3<br><sub>1,2,0,2,2</sub> |  | 2.4<br><sub>3,2,3,3,2</sub> |  | 0.3<br><sub>1,0,1,1,0</sub> |  | 0.5 | 0.1 | 1.0 | 7.9 |
| Bryce Hopkins | 52% | 12.2<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 6.2 |
| Tyus Jones | 52% | 8.7<br><sub>-,4,3,-,-</sub> | 2.1<br><sub>-,0,0,-,-</sub> |  | 0.8<br><sub>-,0,0,-,-</sub> |  | 1.5<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.3 |
| Alpha Diallo | 52% | 8.3<br><sub>-,4,3,-,-</sub> | 2.7<br><sub>-,2,0,-,-</sub> |  | 1.2<br><sub>-,1,1,-,-</sub> |  | 0.5<br><sub>-,0,0,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 4.3 |
| DaRon Holmes II | 52% | 7.0<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 4.4 |

</details>

<details><summary>if Derrick Jones Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray (DEN) | 99% | 37.5<br><sub>31,37,32,33,39</sub> | 23.9<br><sub>15,17,31,20,33</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>3,2,5,2,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 6.0<br><sub>6,7,4,2,10</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.8<br><sub>1,1,5,2,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.7 | 2.6 | 34.2 |
| Nikola Jokic (DEN) | 99% | 37.2<br><sub>35,32,30,34,39</sub> | 25.1<br><sub>30,18,19,30,29</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 11.3<br><sub>13,4,5,5,11</sub> | 10.5<br><sub>o 54% · u 46%</sub> | 9.7<br><sub>10,7,10,6,9</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>2,2,0,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.6 | 0.8 | 4.0 | 46.1 |
| Christian Braun (DEN) | 99% | 33.8<br><sub>34,30,29,32,33</sub> | 12.7<br><sub>7,10,19,9,6</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>2,4,2,7,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>2,4,2,1,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>1,1,3,1,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.4 | 1.2 | 19.9 |
| Cameron Johnson (DEN) | 99% | 30.3<br><sub>18,21,23,26,27</sub> | 13.1<br><sub>3,13,13,9,8</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>3,1,5,3,3</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 2.5<br><sub>2,0,8,2,1</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 2.1<br><sub>1,3,2,1,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.2 | 0.3 | 1.2 | 19.1 |
| Derrick Jones Jr. (DEN) | 100% | 24.6<br><sub>30,25,32,20,-</sub> | 8.9<br><sub>9,6,16,8,-</sub> | 7.5 · – | 3.6<br><sub>5,6,3,3,-</sub> | 3.5 | 1.1<br><sub>1,3,0,0,-</sub> |  | 1.0<br><sub>0,0,4,0,-</sub> | 0.5 | 0.9 | 0.7 | 0.9 | 13.6 |
| DeMar DeRozan (DEN) | 98% | 22.7<br><sub>30,23,21,22,21</sub> | 11.1<br><sub>19,15,9,17,12</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>5,2,1,4,4</sub> |  | 2.7<br><sub>2,3,4,1,4</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.7 | 0.2 | 1.2 | 16.0 |
| Julian Strawther (DEN) | 91% | 19.1<br><sub>14,23,16,16,22</sub> | 9.1<br><sub>7,17,17,10,10</sub> |  | 2.5<br><sub>6,5,5,1,1</sub> |  | 1.6<br><sub>2,2,1,4,2</sub> |  | 1.2<br><sub>2,3,2,0,2</sub> |  | 0.6 | 0.1 | 0.9 | 13.2 |
| Marvin Bagley III (DEN) | 99% | 18.3<br><sub>13,12,15,14,20</sub> | 8.1<br><sub>9,5,8,10,6</sub> |  | 5.0<br><sub>4,3,2,1,5</sub> |  | 0.8<br><sub>0,0,0,2,0</sub> |  | 0.5<br><sub>1,1,0,2,0</sub> |  | 0.5 | 0.5 | 0.8 | 13.9 |
| Spencer Jones (DEN) | 96% | 14.8<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.5 | 5.9 |
| Ryan Nembhard (DEN) | 88% | 13.2<br><sub>17,11,16,15,9</sub> | 4.1<br><sub>11,0,5,5,0</sub> |  | 1.3<br><sub>1,2,0,2,2</sub> |  | 2.4<br><sub>3,2,3,3,2</sub> |  | 0.3<br><sub>1,0,1,1,0</sub> |  | 0.5 | 0.1 | 1.0 | 7.8 |
| Bryce Hopkins (DEN) | 52% | 12.1<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 6.0 |
| Tyus Jones (DEN) | 52% | 8.7<br><sub>-,4,3,-,-</sub> | 2.0<br><sub>-,0,0,-,-</sub> |  | 0.8<br><sub>-,0,0,-,-</sub> |  | 1.5<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.2 |
| Alpha Diallo (DEN) | 52% | 8.3<br><sub>-,4,3,-,-</sub> | 2.6<br><sub>-,2,0,-,-</sub> |  | 1.2<br><sub>-,1,1,-,-</sub> |  | 0.5<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 4.3 |
| DaRon Holmes II (DEN) | 52% | 7.0<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 4.3 |
| Luka Doncic (LAL) | 99% | 37.4<br><sub>37,-,-,35,37</sub> | 33.4<br><sub>27,-,-,42,42</sub> | 32.5 · –<br><sub>o 50% · u 50%</sub> | 6.8<br><sub>10,-,-,4,7</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 8.2<br><sub>8,-,-,4,11</sub> | 6.5<br><sub>o 59% · u 41%</sub> | 4.0<br><sub>3,-,-,8,6</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.7 | 0.5 | 4.2 | 48.4 |
| Austin Reaves (LAL) | 99% | 37.0<br><sub>39,35,36,39,38</sub> | 22.8<br><sub>26,34,31,35,35</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>5,3,3,10,7</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 5.6<br><sub>6,7,10,4,8</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>2,0,1,5,6</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.3 | 2.8 | 32.9 |
| Walker Kessler (LAL) | 99% | 32.5<br><sub>33,35,34,34,30</sub> | 11.0<br><sub>6,12,10,7,12</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 11.2<br><sub>11,12,10,12,8</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>6,4,2,4,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.9 | 1.4 | 24.5 |
| Quentin Grimes (LAL) | 99% | 30.9<br><sub>21,39,40,32,31</sub> | 12.4<br><sub>14,24,19,14,9</sub> |  | 3.4<br><sub>1,2,8,4,2</sub> |  | 2.8<br><sub>2,3,5,1,3</sub> |  | 1.7<br><sub>2,2,5,3,3</sub> |  | 0.8 | 0.3 | 1.4 | 18.6 |
| Jake LaRavia (LAL) | 99% | 28.0<br><sub>21,24,29,28,34</sub> | 7.5<br><sub>11,2,15,6,11</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>2,4,8,4,2</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>1,3,3,4,3</sub> |  | 0.8<br><sub>2,0,2,0,2</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.3 | 0.6 | 0.8 | 14.2 |
| Ziaire Williams (LAL) | 99% | 18.6<br><sub>26,21,17,13,20</sub> | 6.5<br><sub>17,5,4,3,3</sub> |  | 2.3<br><sub>3,2,3,3,1</sub> |  | 1.0<br><sub>2,0,3,0,0</sub> |  | 0.9<br><sub>5,1,0,1,1</sub> |  | 0.8 | 0.2 | 0.6 | 9.8 |
| Collin Sexton (LAL) | 99% | 16.9<br><sub>11,20,18,11,17</sub> | 9.1<br><sub>7,16,9,6,8</sub> |  | 1.8<br><sub>1,3,1,1,3</sub> |  | 1.9<br><sub>0,2,4,1,2</sub> |  | 0.8<br><sub>1,1,3,0,1</sub> |  | 0.6 | 0.2 | 1.2 | 12.8 |
| Sandro Mamukelashvili (LAL) | 99% | 15.8<br><sub>14,17,22,17,9</sub> | 6.4<br><sub>6,10,9,4,0</sub> |  | 3.1<br><sub>6,1,3,0,2</sub> |  | 1.2<br><sub>0,0,1,3,1</sub> |  | 0.8<br><sub>1,2,0,0,0</sub> |  | 0.5 | 0.4 | 0.5 | 10.7 |
| Adou Thiero (LAL) | 80% | 11.2<br><sub>4,9,11,8,19</sub> | 3.6<br><sub>0,2,3,4,11</sub> |  | 2.2<br><sub>1,2,1,1,1</sub> |  | 0.7<br><sub>0,0,1,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.6 | 6.5 |
| AK Okereke (LAL) | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.1 |
| Jarred Vanderbilt (LAL) | 58% | 8.7<br><sub>9,-,4,-,-</sub> | 2.0<br><sub>0,-,2,-,-</sub> |  | 2.5<br><sub>0,-,3,-,-</sub> |  | 0.6<br><sub>1,-,0,-,-</sub> |  | 0.0<br><sub>0,-,0,-,-</sub> |  | 0.4 | 0.2 | 0.3 | 5.0 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.1 |
| Carson Cooper (LAL) | 38% | 8.4<br><sub>-,13,-,-,-</sub> | 2.7<br><sub>-,4,-,-,-</sub> |  | 2.4<br><sub>-,4,-,-,-</sub> |  | 0.9<br><sub>-,4,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.1 |
| Kevon Looney (LAL) | 8% | 7.1<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.6 |
| Cameron Carr (LAL) | 35% | 7.0<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Jaden Hardy (LAL) | 16% | 6.5<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.0 | 0.3 | 4.6 |
| Chris Manon (LAL) | 52% | 5.8<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 2.9 |

</details>

<details><summary>if Rui Hachimura plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray (DEN) | 99% | 37.5<br><sub>31,37,32,33,39</sub> | 23.8<br><sub>15,17,31,20,33</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>3,2,5,2,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 6.1<br><sub>6,7,4,2,10</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.8<br><sub>1,1,5,2,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.7 | 2.6 | 34.1 |
| Nikola Jokic (DEN) | 99% | 37.1<br><sub>35,32,30,34,39</sub> | 24.9<br><sub>30,18,19,30,29</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 11.2<br><sub>13,4,5,5,11</sub> | 10.5<br><sub>o 54% · u 46%</sub> | 9.6<br><sub>10,7,10,6,9</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>2,2,0,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.6 | 0.8 | 4.0 | 45.7 |
| Christian Braun (DEN) | 99% | 33.8<br><sub>34,30,29,32,33</sub> | 12.6<br><sub>7,10,19,9,6</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>2,4,2,7,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>2,4,2,1,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>1,1,3,1,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.2 | 0.4 | 1.2 | 19.9 |
| Cameron Johnson (DEN) | 99% | 30.3<br><sub>18,21,23,26,27</sub> | 13.0<br><sub>3,13,13,9,8</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>3,1,5,3,3</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 2.5<br><sub>2,0,8,2,1</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 2.1<br><sub>1,3,2,1,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.1 | 0.3 | 1.2 | 19.1 |
| Rui Hachimura (DEN) | 100% | 25.4<br><sub>24,30,33,19,-</sub> | 11.1<br><sub>7,16,14,6,-</sub> | 11.5 · – | 4.4<br><sub>2,11,8,6,-</sub> | 4.5 | 1.2<br><sub>0,0,1,0,-</sub> | 1.5 | 1.5<br><sub>1,3,2,2,-</sub> | 1.5 | 0.7 | 0.3 | 0.9 | 16.7 |
| DeMar DeRozan (DEN) | 98% | 22.7<br><sub>30,23,21,22,21</sub> | 11.0<br><sub>19,15,9,17,12</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>5,2,1,4,4</sub> |  | 2.7<br><sub>2,3,4,1,4</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.7 | 0.2 | 1.2 | 15.9 |
| Julian Strawther (DEN) | 91% | 19.1<br><sub>14,23,16,16,22</sub> | 9.0<br><sub>7,17,17,10,10</sub> |  | 2.5<br><sub>6,5,5,1,1</sub> |  | 1.6<br><sub>2,2,1,4,2</sub> |  | 1.2<br><sub>2,3,2,0,2</sub> |  | 0.6 | 0.1 | 0.9 | 13.1 |
| Marvin Bagley III (DEN) | 99% | 18.3<br><sub>13,12,15,14,20</sub> | 8.0<br><sub>9,5,8,10,6</sub> |  | 5.0<br><sub>4,3,2,1,5</sub> |  | 0.9<br><sub>0,0,0,2,0</sub> |  | 0.5<br><sub>1,1,0,2,0</sub> |  | 0.5 | 0.5 | 0.8 | 13.8 |
| Spencer Jones (DEN) | 96% | 14.8<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.5 | 5.9 |
| Ryan Nembhard (DEN) | 88% | 13.2<br><sub>17,11,16,15,9</sub> | 4.0<br><sub>11,0,5,5,0</sub> |  | 1.3<br><sub>1,2,0,2,2</sub> |  | 2.4<br><sub>3,2,3,3,2</sub> |  | 0.3<br><sub>1,0,1,1,0</sub> |  | 0.5 | 0.1 | 1.0 | 7.7 |
| Bryce Hopkins (DEN) | 52% | 12.3<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 6.0 |
| Tyus Jones (DEN) | 52% | 8.8<br><sub>-,4,3,-,-</sub> | 2.0<br><sub>-,0,0,-,-</sub> |  | 0.8<br><sub>-,0,0,-,-</sub> |  | 1.5<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.3 |
| Alpha Diallo (DEN) | 52% | 8.3<br><sub>-,4,3,-,-</sub> | 2.6<br><sub>-,2,0,-,-</sub> |  | 1.2<br><sub>-,1,1,-,-</sub> |  | 0.5<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 4.2 |
| DaRon Holmes II (DEN) | 52% | 7.0<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 4.3 |
| Luka Doncic (LAL) | 99% | 37.3<br><sub>37,-,-,35,37</sub> | 33.4<br><sub>27,-,-,42,42</sub> | 32.5 · –<br><sub>o 50% · u 50%</sub> | 6.8<br><sub>10,-,-,4,7</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 8.2<br><sub>8,-,-,4,11</sub> | 6.5<br><sub>o 59% · u 41%</sub> | 4.1<br><sub>3,-,-,8,6</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.7 | 0.5 | 4.2 | 48.4 |
| Austin Reaves (LAL) | 99% | 37.0<br><sub>39,35,36,39,38</sub> | 22.8<br><sub>26,34,31,35,35</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>5,3,3,10,7</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 5.5<br><sub>6,7,10,4,8</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>2,0,1,5,6</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.4 | 2.7 | 32.8 |
| Walker Kessler (LAL) | 99% | 32.6<br><sub>33,35,34,34,30</sub> | 11.0<br><sub>6,12,10,7,12</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 11.2<br><sub>11,12,10,12,8</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>6,4,2,4,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.9 | 1.4 | 24.5 |
| Quentin Grimes (LAL) | 99% | 31.0<br><sub>21,39,40,32,31</sub> | 12.3<br><sub>14,24,19,14,9</sub> |  | 3.4<br><sub>1,2,8,4,2</sub> |  | 2.8<br><sub>2,3,5,1,3</sub> |  | 1.7<br><sub>2,2,5,3,3</sub> |  | 0.8 | 0.3 | 1.4 | 18.5 |
| Jake LaRavia (LAL) | 99% | 28.0<br><sub>21,24,29,28,34</sub> | 7.5<br><sub>11,2,15,6,11</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>2,4,8,4,2</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>1,3,3,4,3</sub> |  | 0.8<br><sub>2,0,2,0,2</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.2 | 0.6 | 0.8 | 14.1 |
| Ziaire Williams (LAL) | 99% | 18.6<br><sub>26,21,17,13,20</sub> | 6.5<br><sub>17,5,4,3,3</sub> |  | 2.3<br><sub>3,2,3,3,1</sub> |  | 1.0<br><sub>2,0,3,0,0</sub> |  | 1.0<br><sub>5,1,0,1,1</sub> |  | 0.8 | 0.2 | 0.6 | 9.8 |
| Collin Sexton (LAL) | 99% | 17.0<br><sub>11,20,18,11,17</sub> | 9.1<br><sub>7,16,9,6,8</sub> |  | 1.8<br><sub>1,3,1,1,3</sub> |  | 1.9<br><sub>0,2,4,1,2</sub> |  | 0.8<br><sub>1,1,3,0,1</sub> |  | 0.6 | 0.2 | 1.2 | 12.8 |
| Sandro Mamukelashvili (LAL) | 99% | 15.8<br><sub>14,17,22,17,9</sub> | 6.4<br><sub>6,10,9,4,0</sub> |  | 3.1<br><sub>6,1,3,0,2</sub> |  | 1.2<br><sub>0,0,1,3,1</sub> |  | 0.8<br><sub>1,2,0,0,0</sub> |  | 0.5 | 0.4 | 0.5 | 10.7 |
| Adou Thiero (LAL) | 80% | 11.1<br><sub>4,9,11,8,19</sub> | 3.6<br><sub>0,2,3,4,11</sub> |  | 2.2<br><sub>1,2,1,1,1</sub> |  | 0.7<br><sub>0,0,1,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.6 | 6.5 |
| Jarred Vanderbilt (LAL) | 58% | 8.7<br><sub>9,-,4,-,-</sub> | 2.0<br><sub>0,-,2,-,-</sub> |  | 2.5<br><sub>0,-,3,-,-</sub> |  | 0.6<br><sub>1,-,0,-,-</sub> |  | 0.0<br><sub>0,-,0,-,-</sub> |  | 0.4 | 0.2 | 0.3 | 5.1 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| AK Okereke (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.1 |
| Carson Cooper (LAL) | 38% | 8.3<br><sub>-,13,-,-,-</sub> | 2.7<br><sub>-,4,-,-,-</sub> |  | 2.4<br><sub>-,4,-,-,-</sub> |  | 0.9<br><sub>-,4,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Kevon Looney (LAL) | 8% | 7.1<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.2 | 4.5 |
| Cameron Carr (LAL) | 35% | 6.9<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Jaden Hardy (LAL) | 16% | 6.5<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.5 |
| Chris Manon (LAL) | 52% | 5.9<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 2.9 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-19/`._
