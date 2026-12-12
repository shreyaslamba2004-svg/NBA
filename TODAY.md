# NBA model · Fri 11 Dec 2026 (US date)

Updated **Sat 12 Dec, 11:27 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-11/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

4 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| SAS @ BOS | player points | Stephon Castle projected 22.8 pts vs DraftKings line 16.5 | minutes 35 vs 31 this season; scoring 0.66/min vs 0.57 this season, 0.55 last season; teammates out: Johnson, Kornet (~38 min a game) |
| SAS @ BOS | player points | Julian Champagnie projected 16.0 pts vs DraftKings line 9.5 | minutes 34 vs 28 this season; scoring 0.48/min vs 0.39 this season, 0.40 last season; teammates out: Johnson, Kornet (~38 min a game) |
| SAS @ BOS | player points | Devin Vassell projected 17.6 pts vs DraftKings line 12.5 | minutes 35 vs 31 this season; scoring 0.51/min vs 0.38 this season, 0.46 last season; teammates out: Johnson, Kornet (~38 min a game) |
| SAS @ BOS | player points | De'Aaron Fox projected 17.8 pts vs DraftKings line 12.5 | minutes 34 vs 30 this season; scoring 0.53/min vs 0.43 this season, 0.60 last season; teammates out: Johnson, Kornet (~38 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum PRA over 59.5 (60+) | SAS @ BOS | draftkings | 20.00 | 17.64 | 10.94 | 9.1% | 4.7% | 5.7% | +13.5% | +82.8% | 0.2% |
| Jayson Tatum PRA over 54.5 (55+) | SAS @ BOS | draftkings | 10.50 | 9.59 | 6.36 | 15.7% | 8.9% | 10.4% | +9.5% | +65.2% | 0.2% |
| Julian Champagnie REB over 9.5 (10+) | SAS @ BOS | draftkings | 16.60 | 15.60 | 10.97 | 9.1% | 5.6% | 6.4% | +6.4% | +51.4% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Julian Champagnie PTS over 9.5 (10+) | SAS @ BOS | tab | 1.95 | Victor Wembanyama | 83.6% | 64.4% | +6.8% |
| Julian Champagnie PR over 19.5 (20+) | SAS @ BOS | draftkings | 3.61 | Victor Wembanyama | 59.9% | 34.9% | +5.6% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| SAS @ BOS | Sat 12 Dec 12:00 | 107.3–112.8 | SAS 35% | 2.84 / 1.54 | BOS -5.5 | 219.5 | BOS +2.5 covers 70%; o213.5 64% |

### SAS @ BOS
Out: Tobias Harris (SAS), Keldon Johnson (SAS), Luke Kornet (SAS)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Neemias Queta PTS over 8.5 (9+) | SAS @ BOS | pointsbetau | 1.87 | 1.85 | 1.60 | 62.4% | 51.6% | 54.0% | +1.0% | +16.7% | 0.3% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 107.3–112.8 | SAS 35% | 2.84 / 1.54 | BOS -5.5 | 219.5 | BOS +2.5 covers 70%; o213.5 64% |
| Expected (weighted by chance each plays) | 108.3–111.8 | SAS 40% | 2.49 / 1.67 | BOS -3.5 | 219.5 | BOS +2.5 covers 66%; o213.5 64% |
| if Victor Wembanyama plays | 108.7–111.7 | SAS 42% | 2.40 / 1.72 | BOS -3.5 | 220.5 | BOS +2.5 covers 64%; o213.5 64% |
| if Dylan Harper plays | 106.9–112.3 | SAS 35% | 2.86 / 1.54 | BOS -5.5 | 219.5 | BOS +2.5 covers 71%; o213.5 62% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Victor Wembanyama (SAS) | Questionable | 55% | 36.0 | 31.7 | 13.3 | 3.5 | 2.4 | 1.2 | 3.0 | 3.1 | 48.4 | full tables below |
| Dylan Harper (SAS) | Questionable | 55% | 30.8 | 19.2 | 5.1 | 3.8 | 1.3 | 0.9 | 0.3 | 2.0 | 28.1 | full tables below |

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle | 99% | 34.6<br><sub>31,36,-,34,32</sub> | 22.8<br><sub>17,27,-,14,20</sub> | 16.5 · 16.5<br><sub>o 52% · u 48%</sub> | 6.1<br><sub>4,11,-,9,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 7.2<br><sub>9,8,-,4,4</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>3,5,-,3,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.4 | 3.4 | 36.2 |
| Devin Vassell | 99% | 34.6<br><sub>23,36,32,32,35</sub> | 17.6<br><sub>8,17,17,7,16</sub> | 12.5 · 12.5<br><sub>o 55% · u 45%</sub> | 4.5<br><sub>2,4,3,2,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 3.5<br><sub>3,9,3,2,5</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>2,5,2,1,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.3 | 0.6 | 1.4 | 25.6 |
| De'Aaron Fox | 99% | 33.7<br><sub>26,34,33,34,32</sub> | 17.8<br><sub>2,17,19,19,13</sub> | 12.5 · 12.5<br><sub>o 54% · u 46%</sub> | 4.3<br><sub>0,4,3,10,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 6.3<br><sub>3,5,5,13,7</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>0,1,2,1,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.4 | 3.1 | 28.4 |
| Julian Champagnie | 99% | 33.6<br><sub>30,35,28,21,32</sub> | 16.0<br><sub>14,27,0,6,6</sub> | 9.5 · 9.5<br><sub>o 55% · u 45%</sub> | 6.1<br><sub>10,5,5,2,7</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>0,4,2,2,2</sub> |  | 3.0<br><sub>2,7,0,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.6 | 1.1 | 24.2 |
| Carter Bryant | 98% | 26.6<br><sub>25,23,26,14,17</sub> | 9.8<br><sub>9,12,5,0,0</sub> |  | 5.0<br><sub>8,5,7,0,2</sub> |  | 1.6<br><sub>3,1,2,0,1</sub> |  | 1.7<br><sub>3,3,1,0,0</sub> |  | 0.5 | 0.7 | 1.1 | 16.5 |
| Harrison Barnes | 83% | 22.6<br><sub>5,12,13,-,11</sub> | 8.9<br><sub>6,4,4,-,0</sub> |  | 3.0<br><sub>0,3,0,-,2</sub> |  | 1.5<br><sub>1,1,1,-,3</sub> |  | 1.3<br><sub>2,1,0,-,0</sub> |  | 0.5 | 0.1 | 0.7 | 13.4 |
| Jordan McLaughlin | 71% | 19.7<br><sub>5,8,12,-,11</sub> | 6.8<br><sub>0,0,4,-,8</sub> |  | 2.6<br><sub>1,1,0,-,1</sub> |  | 2.5<br><sub>2,0,1,-,0</sub> |  | 0.8<br><sub>0,0,0,-,2</sub> |  | 1.1 | 0.2 | 0.9 | 12.0 |
| Tarris Reed Jr. | 52% | 17.7<br><sub>6,9,-,-,11</sub> | 5.8<br><sub>0,0,-,-,0</sub> |  | 6.0<br><sub>1,3,-,-,6</sub> |  | 0.8<br><sub>0,0,-,-,0</sub> |  | 0.1<br><sub>0,0,-,-,0</sub> |  | 0.4 | 0.5 | 0.9 | 12.7 |
| David Jones Garcia | 58% | 16.3<br><sub>-,-,-,-,1</sub> | 6.9<br><sub>-,-,-,-,0</sub> |  | 3.1<br><sub>-,-,-,-,2</sub> |  | 1.8<br><sub>-,-,-,-,0</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.8 | 0.2 | 0.8 | 11.8 |
| Maliq Brown | 58% | 15.7<br><sub>-,-,-,-,-</sub> | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.5 | 0.5 | 3.8 |
| Ja'Kobi Gillespie | 58% | 13.5<br><sub>-,3,-,-,-</sub> | 4.5<br><sub>-,0,-,-,-</sub> |  | 1.7<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.2 | 0.3 | 7.3 |

</details>

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 36.2<br><sub>31,33,38,37,37</sub> | 27.5<br><sub>23,22,17,27,33</sub> | 25.5 · 25.5<br><sub>o 51% · u 49%</sub> | 8.4<br><sub>7,7,11,6,10</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 6.5<br><sub>7,10,7,6,3</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>1,2,0,4,7</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.5 | 3.0 | 42.4 |
| Paul George | 88% | 31.8<br><sub>26,-,33,34,34</sub> | 17.2<br><sub>12,-,21,16,9</sub> | 17.5 · 17.5<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>3,-,1,10,5</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 3.5<br><sub>4,-,5,3,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>1,-,3,0,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.3 | 2.1 | 25.9 |
| Derrick White | 96% | 30.6<br><sub>27,28,28,34,32</sub> | 12.9<br><sub>14,12,18,12,16</sub> | 12.5 · 12.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>5,2,2,6,1</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>5,8,4,8,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>2,2,4,2,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.8 | 1.2 | 21.3 |
| Payton Pritchard | 99% | 29.1<br><sub>27,27,26,33,33</sub> | 13.6<br><sub>9,17,16,23,20</sub> | 13.5 · 13.5<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>2,1,3,1,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 4.2<br><sub>9,2,5,5,5</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>3,4,2,1,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.1 | 1.1 | 21.1 |
| Neemias Queta | 99% | 24.1<br><sub>21,21,24,19,27</sub> | 11.0<br><sub>12,12,12,10,8</sub> | 8.5 · 8.5<br><sub>o 54% · u 46%</sub> | 7.8<br><sub>6,5,5,6,6</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>0,2,0,2,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.2<br><sub>0,0,0,1,1</sub> |  | 0.6 | 1.0 | 1.4 | 20.7 |
| Mitchell Robinson | 99% | 17.3<br><sub>-,20,18,22,21</sub> | 5.2<br><sub>-,5,2,4,7</sub> | 4.5 · 4.5<br><sub>o 51% · u 49%</sub> | 6.4<br><sub>-,8,5,5,15</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 0.7<br><sub>-,0,1,0,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.6 | 0.8 | 0.7 | 12.2 |
| Sam Hauser | 99% | 16.7<br><sub>27,14,19,15,13</sub> | 6.0<br><sub>8,6,9,2,3</sub> |  | 2.5<br><sub>5,3,1,2,2</sub> |  | 0.8<br><sub>1,2,1,0,1</sub> |  | 1.0<br><sub>2,2,3,0,1</sub> |  | 0.3 | 0.2 | 0.2 | 9.3 |
| Baylor Scheierman | 99% | 16.3<br><sub>18,21,16,16,19</sub> | 5.3<br><sub>10,19,2,4,2</sub> | 4.5 · 4.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>2,6,3,5,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.2<br><sub>1,3,0,3,2</sub> |  | 0.7<br><sub>2,3,0,0,0</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.6 | 0.1 | 0.5 | 9.7 |
| Jordan Walsh | 86% | 12.2<br><sub>-,17,18,19,13</sub> | 4.0<br><sub>-,17,2,17,2</sub> |  | 2.4<br><sub>-,3,5,5,0</sub> |  | 0.5<br><sub>-,0,0,0,0</sub> |  | 0.4<br><sub>-,2,0,3,0</sub> |  | 0.4 | 0.2 | 0.3 | 6.8 |
| Hugo Gonzalez | 99% | 11.1<br><sub>17,30,10,7,12</sub> | 3.3<br><sub>0,6,3,0,11</sub> |  | 2.2<br><sub>0,7,1,0,1</sub> |  | 0.5<br><sub>1,4,2,0,0</sub> |  | 0.3<br><sub>0,1,1,0,2</sub> |  | 0.4 | 0.2 | 0.4 | 6.1 |
| Devin Carter | 66% | 7.8<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 5.9 |
| Luka Garza | 76% | 7.7<br><sub>15,7,6,4,-</sub> | 3.7<br><sub>6,2,0,2,-</sub> |  | 1.6<br><sub>0,1,0,0,-</sub> |  | 0.5<br><sub>0,0,0,0,-</sub> |  | 0.3<br><sub>2,0,0,0,-</sub> |  | 0.2 | 0.2 | 0.3 | 5.8 |
| Mike Conley | 52% | 7.1<br><sub>7,11,5,-,-</sub> | 2.5<br><sub>6,5,3,-,-</sub> |  | 0.8<br><sub>1,0,1,-,-</sub> |  | 1.1<br><sub>0,5,1,-,-</sub> |  | 0.2<br><sub>2,1,1,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.4 |
| Dillon Mitchell | 35% | 6.5<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 0.8 |
| Chris Cenac Jr. | 43% | 6.4<br><sub>12,-,-,-,-</sub> | 2.5<br><sub>0,-,-,-,-</sub> |  | 1.9<br><sub>5,-,-,-,-</sub> |  | 0.4<br><sub>2,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.7 |
| Ron Harper Jr. | 58% | 6.2<br><sub>12,11,-,1,-</sub> | 2.5<br><sub>5,2,-,0,-</sub> |  | 0.8<br><sub>1,0,-,0,-</sub> |  | 0.4<br><sub>0,0,-,0,-</sub> |  | 0.2<br><sub>0,0,-,0,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.6 |
| Amari Williams | 23% | 5.2<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.3 | 3.5 |

</details>

<details><summary>if Victor Wembanyama plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | 99% | 36.2<br><sub>31,33,38,37,37</sub> | 27.4<br><sub>23,22,17,27,33</sub> | 25.5 · 25.5<br><sub>o 51% · u 49%</sub> | 8.4<br><sub>7,7,11,6,10</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 6.5<br><sub>7,10,7,6,3</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>1,2,0,4,7</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.5 | 3.1 | 42.2 |
| Paul George (BOS) | 88% | 31.8<br><sub>26,-,33,34,34</sub> | 17.2<br><sub>12,-,21,16,9</sub> | 17.5 · 17.5<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>3,-,1,10,5</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 3.5<br><sub>4,-,5,3,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>1,-,3,0,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.4 | 2.1 | 25.8 |
| Derrick White (BOS) | 96% | 30.6<br><sub>27,28,28,34,32</sub> | 12.8<br><sub>14,12,18,12,16</sub> | 12.5 · 12.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>5,2,2,6,1</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>5,8,4,8,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>2,2,4,2,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.8 | 1.2 | 21.1 |
| Payton Pritchard (BOS) | 99% | 29.1<br><sub>27,27,26,33,33</sub> | 13.6<br><sub>9,17,16,23,20</sub> | 13.5 · 13.5<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>2,1,3,1,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 4.2<br><sub>9,2,5,5,5</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>3,4,2,1,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.1 | 1.1 | 21.1 |
| Neemias Queta (BOS) | 99% | 24.1<br><sub>21,21,24,19,27</sub> | 11.0<br><sub>12,12,12,10,8</sub> | 8.5 · 8.5<br><sub>o 54% · u 46%</sub> | 7.8<br><sub>6,5,5,6,6</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>0,2,0,2,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.2<br><sub>0,0,0,1,1</sub> |  | 0.6 | 1.0 | 1.4 | 20.7 |
| Mitchell Robinson (BOS) | 99% | 17.3<br><sub>-,20,18,22,21</sub> | 5.1<br><sub>-,5,2,4,7</sub> | 4.5 · 4.5<br><sub>o 51% · u 49%</sub> | 6.4<br><sub>-,8,5,5,15</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 0.7<br><sub>-,0,1,0,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.6 | 0.8 | 0.7 | 12.2 |
| Sam Hauser (BOS) | 99% | 16.7<br><sub>27,14,19,15,13</sub> | 6.0<br><sub>8,6,9,2,3</sub> |  | 2.5<br><sub>5,3,1,2,2</sub> |  | 0.8<br><sub>1,2,1,0,1</sub> |  | 1.0<br><sub>2,2,3,0,1</sub> |  | 0.4 | 0.2 | 0.2 | 9.4 |
| Baylor Scheierman (BOS) | 99% | 16.4<br><sub>18,21,16,16,19</sub> | 5.3<br><sub>10,19,2,4,2</sub> | 4.5 · 4.5<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>2,6,3,5,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.2<br><sub>1,3,0,3,2</sub> |  | 0.7<br><sub>2,3,0,0,0</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.6 | 0.1 | 0.6 | 9.7 |
| Jordan Walsh (BOS) | 86% | 12.2<br><sub>-,17,18,19,13</sub> | 4.0<br><sub>-,17,2,17,2</sub> |  | 2.4<br><sub>-,3,5,5,0</sub> |  | 0.5<br><sub>-,0,0,0,0</sub> |  | 0.4<br><sub>-,2,0,3,0</sub> |  | 0.4 | 0.2 | 0.3 | 6.8 |
| Hugo Gonzalez (BOS) | 99% | 11.0<br><sub>17,30,10,7,12</sub> | 3.4<br><sub>0,6,3,0,11</sub> |  | 2.2<br><sub>0,7,1,0,1</sub> |  | 0.5<br><sub>1,4,2,0,0</sub> |  | 0.3<br><sub>0,1,1,0,2</sub> |  | 0.4 | 0.2 | 0.4 | 6.1 |
| Devin Carter (BOS) | 66% | 7.9<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 5.9 |
| Luka Garza (BOS) | 76% | 7.6<br><sub>15,7,6,4,-</sub> | 3.6<br><sub>6,2,0,2,-</sub> |  | 1.6<br><sub>0,1,0,0,-</sub> |  | 0.5<br><sub>0,0,0,0,-</sub> |  | 0.3<br><sub>2,0,0,0,-</sub> |  | 0.2 | 0.2 | 0.3 | 5.8 |
| Mike Conley (BOS) | 52% | 7.1<br><sub>7,11,5,-,-</sub> | 2.5<br><sub>6,5,3,-,-</sub> |  | 0.8<br><sub>1,0,1,-,-</sub> |  | 1.1<br><sub>0,5,1,-,-</sub> |  | 0.2<br><sub>2,1,1,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.4 |
| Dillon Mitchell (BOS) | 35% | 6.7<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 0.8 |
| Chris Cenac Jr. (BOS) | 43% | 6.4<br><sub>12,-,-,-,-</sub> | 2.4<br><sub>0,-,-,-,-</sub> |  | 1.8<br><sub>5,-,-,-,-</sub> |  | 0.3<br><sub>2,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.6 |
| Ron Harper Jr. (BOS) | 58% | 6.2<br><sub>12,11,-,1,-</sub> | 2.4<br><sub>5,2,-,0,-</sub> |  | 0.8<br><sub>1,0,-,0,-</sub> |  | 0.4<br><sub>0,0,-,0,-</sub> |  | 0.2<br><sub>0,0,-,0,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.6 |
| Amari Williams (BOS) | 23% | 5.1<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.3 | 3.4 |
| Victor Wembanyama (SAS) | 100% | 36.0<br><sub>31,-,35,36,35</sub> | 31.7<br><sub>40,-,34,40,35</sub> | 30.5 · 30.5 | 13.3<br><sub>10,-,11,6,14</sub> | 11.5 | 3.5<br><sub>3,-,5,2,1</sub> | 3.5 | 2.4<br><sub>1,-,3,3,4</sub> | 2.5 | 1.2 | 3.0 | 3.1 | 48.4 |
| Stephon Castle (SAS) | 99% | 35.5<br><sub>31,36,-,34,32</sub> | 19.7<br><sub>17,27,-,14,20</sub> | 16.5 · 16.5<br><sub>o 52% · u 48%</sub> | 5.9<br><sub>4,11,-,9,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 7.0<br><sub>9,8,-,4,4</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>3,5,-,3,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.4 | 2.9 | 32.6 |
| Devin Vassell (SAS) | 99% | 35.3<br><sub>23,36,32,32,35</sub> | 13.3<br><sub>8,17,17,7,16</sub> | 12.5 · 12.5<br><sub>o 55% · u 45%</sub> | 4.4<br><sub>2,4,3,2,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 3.1<br><sub>3,9,3,2,5</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>2,5,2,1,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.3 | 0.6 | 0.9 | 20.9 |
| De'Aaron Fox (SAS) | 99% | 34.3<br><sub>26,34,33,34,32</sub> | 15.0<br><sub>2,17,19,19,13</sub> | 12.5 · 12.5<br><sub>o 54% · u 46%</sub> | 4.3<br><sub>0,4,3,10,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 6.0<br><sub>3,5,5,13,7</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>0,1,2,1,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.4 | 2.5 | 25.4 |
| Julian Champagnie (SAS) | 99% | 32.6<br><sub>30,35,28,21,32</sub> | 12.1<br><sub>14,27,0,6,6</sub> | 9.5 · 9.5<br><sub>o 55% · u 45%</sub> | 5.6<br><sub>10,5,5,2,7</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>0,4,2,2,2</sub> |  | 2.3<br><sub>2,7,0,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.5 | 0.9 | 19.4 |
| Carter Bryant (SAS) | 98% | 19.7<br><sub>25,23,26,14,17</sub> | 6.2<br><sub>9,12,5,0,0</sub> |  | 3.7<br><sub>8,5,7,0,2</sub> |  | 1.0<br><sub>3,1,2,0,1</sub> |  | 1.0<br><sub>3,3,1,0,0</sub> |  | 0.4 | 0.5 | 0.6 | 10.9 |
| Harrison Barnes (SAS) | 83% | 16.3<br><sub>5,12,13,-,11</sub> | 5.4<br><sub>6,4,4,-,0</sub> |  | 2.1<br><sub>0,3,0,-,2</sub> |  | 1.0<br><sub>1,1,1,-,3</sub> |  | 0.7<br><sub>2,1,0,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 8.5 |
| Jordan McLaughlin (SAS) | 71% | 14.9<br><sub>5,8,12,-,11</sub> | 4.3<br><sub>0,0,4,-,8</sub> |  | 1.9<br><sub>1,1,0,-,1</sub> |  | 1.6<br><sub>2,0,1,-,0</sub> |  | 0.4<br><sub>0,0,0,-,2</sub> |  | 0.8 | 0.1 | 0.5 | 7.8 |
| Tarris Reed Jr. (SAS) | 52% | 12.6<br><sub>6,9,-,-,11</sub> | 3.1<br><sub>0,0,-,-,0</sub> |  | 4.0<br><sub>1,3,-,-,6</sub> |  | 0.5<br><sub>0,0,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.4 | 0.7 | 7.7 |
| Ja'Kobi Gillespie (SAS) | 58% | 9.7<br><sub>-,3,-,-,-</sub> | 3.0<br><sub>-,0,-,-,-</sub> |  | 1.2<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 5.1 |
| Maliq Brown (SAS) | 58% | 8.7<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.3 | 2.1 |
| David Jones Garcia (SAS) | 58% | 8.3<br><sub>-,-,-,-,1</sub> | 2.9<br><sub>-,-,-,-,0</sub> |  | 1.5<br><sub>-,-,-,-,2</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.5 | 5.4 |

</details>

<details><summary>if Dylan Harper plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | 99% | 36.2<br><sub>31,33,38,37,37</sub> | 27.5<br><sub>23,22,17,27,33</sub> | 25.5 · 25.5<br><sub>o 51% · u 49%</sub> | 8.4<br><sub>7,7,11,6,10</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 6.5<br><sub>7,10,7,6,3</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>1,2,0,4,7</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.5 | 3.0 | 42.4 |
| Paul George (BOS) | 88% | 31.7<br><sub>26,-,33,34,34</sub> | 17.1<br><sub>12,-,21,16,9</sub> | 17.5 · 17.5<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>3,-,1,10,5</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 3.5<br><sub>4,-,5,3,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>1,-,3,0,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.3 | 2.1 | 25.7 |
| Derrick White (BOS) | 96% | 30.6<br><sub>27,28,28,34,32</sub> | 12.9<br><sub>14,12,18,12,16</sub> | 12.5 · 12.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>5,2,2,6,1</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>5,8,4,8,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>2,2,4,2,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.8 | 1.2 | 21.2 |
| Payton Pritchard (BOS) | 99% | 29.1<br><sub>27,27,26,33,33</sub> | 13.7<br><sub>9,17,16,23,20</sub> | 13.5 · 13.5<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>2,1,3,1,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 4.3<br><sub>9,2,5,5,5</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>3,4,2,1,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.1 | 1.1 | 21.2 |
| Neemias Queta (BOS) | 99% | 24.1<br><sub>21,21,24,19,27</sub> | 11.1<br><sub>12,12,12,10,8</sub> | 8.5 · 8.5<br><sub>o 54% · u 46%</sub> | 7.8<br><sub>6,5,5,6,6</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>0,2,0,2,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.2<br><sub>0,0,0,1,1</sub> |  | 0.6 | 1.0 | 1.4 | 20.7 |
| Mitchell Robinson (BOS) | 99% | 17.2<br><sub>-,20,18,22,21</sub> | 5.2<br><sub>-,5,2,4,7</sub> | 4.5 · 4.5<br><sub>o 51% · u 49%</sub> | 6.4<br><sub>-,8,5,5,15</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 0.7<br><sub>-,0,1,0,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.6 | 0.8 | 0.7 | 12.2 |
| Sam Hauser (BOS) | 99% | 16.7<br><sub>27,14,19,15,13</sub> | 6.0<br><sub>8,6,9,2,3</sub> |  | 2.5<br><sub>5,3,1,2,2</sub> |  | 0.9<br><sub>1,2,1,0,1</sub> |  | 1.0<br><sub>2,2,3,0,1</sub> |  | 0.3 | 0.2 | 0.2 | 9.3 |
| Baylor Scheierman (BOS) | 99% | 16.3<br><sub>18,21,16,16,19</sub> | 5.3<br><sub>10,19,2,4,2</sub> | 4.5 · 4.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>2,6,3,5,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.2<br><sub>1,3,0,3,2</sub> |  | 0.7<br><sub>2,3,0,0,0</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.6 | 0.1 | 0.6 | 9.6 |
| Jordan Walsh (BOS) | 86% | 12.2<br><sub>-,17,18,19,13</sub> | 4.0<br><sub>-,17,2,17,2</sub> |  | 2.4<br><sub>-,3,5,5,0</sub> |  | 0.5<br><sub>-,0,0,0,0</sub> |  | 0.4<br><sub>-,2,0,3,0</sub> |  | 0.4 | 0.2 | 0.3 | 6.8 |
| Hugo Gonzalez (BOS) | 99% | 11.1<br><sub>17,30,10,7,12</sub> | 3.4<br><sub>0,6,3,0,11</sub> |  | 2.2<br><sub>0,7,1,0,1</sub> |  | 0.5<br><sub>1,4,2,0,0</sub> |  | 0.3<br><sub>0,1,1,0,2</sub> |  | 0.4 | 0.2 | 0.4 | 6.1 |
| Devin Carter (BOS) | 66% | 8.0<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 6.0 |
| Luka Garza (BOS) | 76% | 7.7<br><sub>15,7,6,4,-</sub> | 3.6<br><sub>6,2,0,2,-</sub> |  | 1.6<br><sub>0,1,0,0,-</sub> |  | 0.5<br><sub>0,0,0,0,-</sub> |  | 0.3<br><sub>2,0,0,0,-</sub> |  | 0.2 | 0.2 | 0.3 | 5.8 |
| Mike Conley (BOS) | 52% | 7.2<br><sub>7,11,5,-,-</sub> | 2.5<br><sub>6,5,3,-,-</sub> |  | 0.8<br><sub>1,0,1,-,-</sub> |  | 1.1<br><sub>0,5,1,-,-</sub> |  | 0.2<br><sub>2,1,1,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.4 |
| Dillon Mitchell (BOS) | 35% | 6.5<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 0.8 |
| Chris Cenac Jr. (BOS) | 43% | 6.3<br><sub>12,-,-,-,-</sub> | 2.4<br><sub>0,-,-,-,-</sub> |  | 1.9<br><sub>5,-,-,-,-</sub> |  | 0.3<br><sub>2,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.6 |
| Ron Harper Jr. (BOS) | 58% | 6.3<br><sub>12,11,-,1,-</sub> | 2.5<br><sub>5,2,-,0,-</sub> |  | 0.8<br><sub>1,0,-,0,-</sub> |  | 0.4<br><sub>0,0,-,0,-</sub> |  | 0.2<br><sub>0,0,-,0,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.7 |
| Amari Williams (BOS) | 23% | 5.1<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.3 | 3.5 |
| Stephon Castle (SAS) | 99% | 34.7<br><sub>31,36,-,34,32</sub> | 20.9<br><sub>17,27,-,14,20</sub> | 16.5 · 16.5<br><sub>o 52% · u 48%</sub> | 6.0<br><sub>4,11,-,9,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 6.8<br><sub>9,8,-,4,4</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>3,5,-,3,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.4 | 3.1 | 33.6 |
| Devin Vassell (SAS) | 99% | 34.4<br><sub>23,36,32,32,35</sub> | 15.7<br><sub>8,17,17,7,16</sub> | 12.5 · 12.5<br><sub>o 55% · u 45%</sub> | 4.4<br><sub>2,4,3,2,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 3.0<br><sub>3,9,3,2,5</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>2,5,2,1,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.3 | 0.6 | 1.1 | 23.1 |
| Julian Champagnie (SAS) | 99% | 33.3<br><sub>30,35,28,21,32</sub> | 14.1<br><sub>14,27,0,6,6</sub> | 9.5 · 9.5<br><sub>o 55% · u 45%</sub> | 6.0<br><sub>10,5,5,2,7</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>0,4,2,2,2</sub> |  | 2.7<br><sub>2,7,0,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.6 | 0.9 | 21.9 |
| De'Aaron Fox (SAS) | 99% | 33.3<br><sub>26,34,33,34,32</sub> | 16.7<br><sub>2,17,19,19,13</sub> | 12.5 · 12.5<br><sub>o 54% · u 46%</sub> | 4.3<br><sub>0,4,3,10,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 5.9<br><sub>3,5,5,13,7</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 1.5<br><sub>0,1,2,1,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.4 | 2.7 | 26.8 |
| Dylan Harper (SAS) | 100% | 30.8<br><sub>27,-,30,36,8</sub> | 19.2<br><sub>21,-,31,31,5</sub> | 15.5 · 15.5 | 5.1<br><sub>5,-,4,3,1</sub> | 4.5 | 3.8<br><sub>6,-,4,4,0</sub> | 3.5 | 1.3<br><sub>3,-,0,2,0</sub> | 1.5 | 0.9 | 0.3 | 2.0 | 28.1 |
| Carter Bryant (SAS) | 98% | 23.0<br><sub>25,23,26,14,17</sub> | 7.5<br><sub>9,12,5,0,0</sub> |  | 4.4<br><sub>8,5,7,0,2</sub> |  | 1.3<br><sub>3,1,2,0,1</sub> |  | 1.3<br><sub>3,3,1,0,0</sub> |  | 0.5 | 0.6 | 0.8 | 13.2 |
| Harrison Barnes (SAS) | 83% | 18.6<br><sub>5,12,13,-,11</sub> | 6.7<br><sub>6,4,4,-,0</sub> |  | 2.4<br><sub>0,3,0,-,2</sub> |  | 1.2<br><sub>1,1,1,-,3</sub> |  | 0.9<br><sub>2,1,0,-,0</sub> |  | 0.5 | 0.1 | 0.5 | 10.3 |
| Jordan McLaughlin (SAS) | 71% | 13.4<br><sub>5,8,12,-,11</sub> | 4.1<br><sub>0,0,4,-,8</sub> |  | 1.8<br><sub>1,1,0,-,1</sub> |  | 1.5<br><sub>2,0,1,-,0</sub> |  | 0.4<br><sub>0,0,0,-,2</sub> |  | 0.7 | 0.1 | 0.5 | 7.4 |
| Tarris Reed Jr. (SAS) | 52% | 12.9<br><sub>6,9,-,-,11</sub> | 3.4<br><sub>0,0,-,-,0</sub> |  | 4.2<br><sub>1,3,-,-,6</sub> |  | 0.6<br><sub>0,0,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.4 | 0.6 | 8.1 |
| Maliq Brown (SAS) | 58% | 10.1<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 2.6 |
| David Jones Garcia (SAS) | 58% | 9.9<br><sub>-,-,-,-,1</sub> | 3.6<br><sub>-,-,-,-,0</sub> |  | 1.9<br><sub>-,-,-,-,2</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.6 | 6.6 |
| Ja'Kobi Gillespie (SAS) | 58% | 8.7<br><sub>-,3,-,-,-</sub> | 2.8<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.6 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-11/`._
