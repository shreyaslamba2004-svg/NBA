# NBA model · Thu 03 Dec 2026 (US date)

Updated **Fri 04 Dec, 01:37 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-03/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Scoot Henderson AST over 3.5 (4+) | UTA @ POR | draftkings | 3.71 | 3.51 | 2.49 | 40.2% | 25.2% | 28.5% | +5.6% | +49.1% | 0.5% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ja Morant PA over 39.5 (40+) | UTA @ POR | draftkings | 17.00 | 13.62 | 7.16 | 14.0% | 5.5% | 7.3% | +24.9% | +137.5% | 0.4% |
| Jrue Holiday AST over 9.5 (10+) | UTA @ POR | draftkings | 25.00 | 20.16 | 10.68 | 9.4% | 3.7% | 5.0% | +24.1% | +134.1% | 0.2% |
| Jrue Holiday AST over 7.5 (8+) | UTA @ POR | draftkings | 9.00 | 7.49 | 4.16 | 24.0% | 10.4% | 13.4% | +20.2% | +116.2% | 0.6% |
| Ja Morant PTS over 34.5 (35+) | UTA @ POR | draftkings | 26.00 | 21.69 | 12.11 | 8.3% | 3.6% | 4.6% | +19.9% | +114.8% | 0.2% |
| Ja Morant PTS over 29.5 (30+) | UTA @ POR | draftkings | 12.00 | 10.36 | 6.12 | 16.4% | 7.8% | 9.7% | +15.8% | +96.2% | 0.4% |
| Ja Morant PA over 34.5 (35+) | UTA @ POR | draftkings | 7.80 | 6.76 | 4.02 | 24.9% | 12.0% | 14.8% | +15.4% | +94.0% | 0.6% |
| Jrue Holiday PA over 29.5 (30+) | UTA @ POR | draftkings | 10.80 | 9.39 | 5.61 | 17.8% | 8.6% | 10.7% | +15.0% | +92.4% | 0.4% |
| Ja Morant AST over 11.5 (12+) | UTA @ POR | draftkings | 18.00 | 15.65 | 9.37 | 10.7% | 5.2% | 6.4% | +15.0% | +92.1% | 0.2% |
| Donovan Clingan REB over 19.5 (20+) | UTA @ POR | draftkings | 16.40 | 14.43 | 8.82 | 11.3% | 5.7% | 6.9% | +13.6% | +85.9% | 0.2% |
| Scoot Henderson AST over 5.5 (6+) | UTA @ POR | draftkings | 14.40 | 12.74 | 7.84 | 12.8% | 6.5% | 7.8% | +13.1% | +83.6% | 0.2% |
| Jrue Holiday PA over 34.5 (35+) | UTA @ POR | draftkings | 23.00 | 20.41 | 12.63 | 7.9% | 4.1% | 4.9% | +12.8% | +82.0% | 0.1% |
| Ja Morant PR over 39.5 (40+) | UTA @ POR | draftkings | 24.00 | 21.37 | 13.34 | 7.5% | 3.9% | 4.7% | +12.3% | +79.9% | 0.1% |
| Scoot Henderson PRA over 29.5 (30+) | UTA @ POR | draftkings | 9.50 | 8.50 | 5.35 | 18.7% | 9.8% | 11.8% | +11.8% | +77.4% | 0.4% |
| Scoot Henderson REB over 5.5 (6+) | UTA @ POR | draftkings | 12.40 | 11.10 | 7.00 | 14.3% | 7.5% | 9.0% | +11.7% | +77.2% | 0.3% |
| Donovan Clingan PRA over 39.5 (40+) | UTA @ POR | draftkings | 12.20 | 10.96 | 6.96 | 14.4% | 7.7% | 9.1% | +11.3% | +75.2% | 0.2% |
| Scoot Henderson PRA over 34.5 (35+) | UTA @ POR | draftkings | 20.00 | 18.08 | 11.60 | 8.6% | 4.7% | 5.5% | +10.7% | +72.4% | 0.1% |
| Ja Morant AST over 9.5 (10+) | UTA @ POR | draftkings | 7.00 | 6.39 | 4.20 | 23.8% | 13.4% | 15.6% | +9.5% | +66.9% | 0.4% |
| Donovan Clingan REB over 17.5 (18+) | UTA @ POR | draftkings | 8.40 | 7.72 | 5.12 | 19.5% | 11.1% | 13.0% | +8.9% | +64.2% | 0.3% |
| Jrue Holiday PA over 24.5 (25+) | UTA @ POR | draftkings | 4.55 | 4.22 | 2.86 | 35.0% | 20.5% | 23.7% | +7.8% | +59.1% | 0.5% |
| Donovan Clingan PRA over 44.5 (45+) | UTA @ POR | draftkings | 24.00 | 22.37 | 15.31 | 6.5% | 3.9% | 4.5% | +7.3% | +56.8% | 0.1% |
| Scoot Henderson PA over 29.5 (30+) | UTA @ POR | draftkings | 16.20 | 15.13 | 10.39 | 9.6% | 5.8% | 6.6% | +7.1% | +55.9% | 0.1% |
| Jrue Holiday PTS over 24.5 (25+) | UTA @ POR | draftkings | 11.60 | 10.83 | 7.45 | 13.4% | 8.1% | 9.2% | +7.0% | +55.7% | 0.2% |
| Donovan Clingan PRA over 34.5 (35+) | UTA @ POR | draftkings | 5.41 | 5.07 | 3.50 | 28.6% | 17.3% | 19.7% | +6.8% | +54.6% | 0.4% |
| Keyonte George PRA over 44.5 (45+) | UTA @ POR | draftkings | 11.60 | 10.92 | 7.62 | 13.1% | 8.1% | 9.2% | +6.3% | +52.2% | 0.1% |
| Scoot Henderson PA over 24.5 (25+) | UTA @ POR | draftkings | 6.89 | 6.51 | 4.60 | 21.8% | 13.6% | 15.3% | +5.8% | +49.8% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jrue Holiday AST over 5.5 (6+) | UTA @ POR | draftkings | 3.13 | 2.94 | 2.03 | 49.2% | 29.9% | 34.1% | +6.7% | +54.0% | 0.8% |
| Scoot Henderson REB over 3.5 (4+) | UTA @ POR | draftkings | 3.44 | 3.27 | 2.33 | 42.9% | 27.2% | 30.6% | +5.3% | +47.7% | 0.5% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| UTA @ POR | Fri 04 Dec 14:00 | 109.9–119.2 | UTA 25% | 3.94 / 1.34 | POR -9.5 | 229.5 | POR -10.5 covers 47%; o226.5 56% |

### UTA @ POR
Out: Vit Krejci (POR), Damian Lillard (POR), Shaedon Sharpe (POR), Robert Williams III (POR), Josh Green (UTA), Jaren Jackson Jr. (UTA), Lauri Markkanen (UTA), Svi Mykhailiuk (UTA)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brice Sensabaugh PTS under 15.5 | UTA @ POR | tab | 1.95 | 1.88 | 1.62 | 61.7% | 51.0% | 53.3% | +4.1% | +20.4% | 1.1% |
| Jrue Holiday PTS over 14.5 (15+) | UTA @ POR | draftkings | 2.07 | 2.01 | 1.78 | 56.3% | 47.8% | 49.7% | +2.8% | +16.4% | 0.7% |
| Toumani Camara PTS over 11.5 (12+) | UTA @ POR | betright | 1.92 | 1.88 | 1.60 | 62.4% | 50.7% | 53.2% | +2.1% | +19.7% | 0.6% |
| Keyonte George PTS over 20.5 (21+) | UTA @ POR | pointsbetau | 2.00 | 1.96 | 1.84 | 54.5% | 50.0% | 51.0% | +2.0% | +9.0% | 0.5% |
| Jusuf Nurkic PTS over 8.5 (9+) | UTA @ POR | pointsbetau | 1.95 | 1.93 | 1.75 | 57.1% | 50.4% | 51.9% | +1.3% | +11.5% | 0.3% |
| Scoot Henderson PTS over 13.5 (14+) | UTA @ POR | pointsbetau | 2.00 | 1.98 | 1.71 | 58.6% | 48.4% | 50.6% | +1.2% | +17.2% | 0.3% |

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 36.5<br><sub>26,33,38,39,40</sub> | 22.7<br><sub>15,14,25,32,18</sub> | 20.5 · 20.5<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>5,4,4,3,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 6.1<br><sub>7,2,4,5,5</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>2,2,5,7,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.2 | 3.4 | 32.8 |
| Darryn Peterson | 99% | 34.6<br><sub>25,29,34,33,40</sub> | 17.7<br><sub>6,13,20,19,19</sub> | 18.5 · 18.5<br><sub>o 46% · u 54%</sub> | 4.7<br><sub>3,6,5,3,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>5,5,3,2,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>0,0,1,2,2</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.3 | 0.7 | 2.4 | 26.4 |
| Ace Bailey | 99% | 32.9<br><sub>33,33,24,34,34</sub> | 15.1<br><sub>16,18,8,18,26</sub> | 14.5 · 14.5<br><sub>o 53% · u 47%</sub> | 5.3<br><sub>5,5,3,6,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>2,1,1,3,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>3,1,1,4,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.9 | 1.9 | 22.4 |
| Brice Sensabaugh | 99% | 26.8<br><sub>17,17,20,26,34</sub> | 14.4<br><sub>10,6,12,12,18</sub> | 15.5 · 14.5<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>3,4,4,1,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.4<br><sub>2,1,3,3,6</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>2,0,2,2,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.8 | 0.3 | 1.8 | 21.0 |
| Jaxson Hayes | 91% | 25.0<br><sub>12,-,22,20,28</sub> | 8.8<br><sub>8,-,12,1,6</sub> | 8.5 · 7.5<br><sub>o 47% · u 53%</sub> | 6.7<br><sub>3,-,5,6,10</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>1,-,1,2,3</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.9 | 1.0 | 1.1 | 16.9 |
| Jusuf Nurkic | 88% | 23.2<br><sub>-,-,18,21,20</sub> | 10.1<br><sub>-,-,5,10,9</sub> | 8.5 · 8.5<br><sub>o 52% · u 48%</sub> | 8.8<br><sub>-,-,6,13,7</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>-,-,11,13,9</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 0.7<br><sub>-,-,1,2,1</sub> |  | 1.1 | 0.6 | 2.0 | 24.1 |
| Mo Bamba | 72% | 18.5<br><sub>23,29,-,4,-</sub> | 6.1<br><sub>6,6,-,2,-</sub> |  | 6.1<br><sub>10,7,-,2,-</sub> |  | 0.9<br><sub>1,2,-,0,-</sub> |  | 0.4<br><sub>0,0,-,0,-</sub> |  | 0.4 | 1.2 | 0.8 | 13.1 |
| Cam Thomas | 88% | 17.9<br><sub>-,-,-,-,16</sub> | 9.4<br><sub>-,-,-,-,5</sub> |  | 1.8<br><sub>-,-,-,-,1</sub> |  | 2.0<br><sub>-,-,-,-,2</sub> |  | 0.9<br><sub>-,-,-,-,1</sub> |  | 0.5 | 0.1 | 1.4 | 13.3 |
| Josh Okogie | 98% | 17.6<br><sub>14,9,12,20,16</sub> | 4.3<br><sub>1,0,1,8,3</sub> | 4.5 · –<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>4,0,0,2,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.9<br><sub>0,0,0,0,1</sub> |  | 0.4<br><sub>0,0,0,1,1</sub> |  | 1.0 | 0.3 | 0.6 | 7.9 |
| Isaiah Collier | 48% | 16.3<br><sub>13,18,-,-,-</sub> | 6.8<br><sub>10,4,-,-,-</sub> |  | 2.2<br><sub>2,2,-,-,-</sub> |  | 3.7<br><sub>7,1,-,-,-</sub> |  | 0.3<br><sub>1,0,-,-,-</sub> |  | 0.8 | 0.2 | 1.3 | 12.8 |
| Kyle Filipowski | 80% | 14.7<br><sub>9,24,21,14,9</sub> | 7.2<br><sub>2,21,6,4,8</sub> |  | 4.8<br><sub>4,12,6,7,5</sub> |  | 1.7<br><sub>3,4,5,2,0</sub> |  | 0.5<br><sub>0,1,0,0,1</sub> |  | 0.7 | 0.3 | 1.0 | 13.7 |

</details>

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Toumani Camara | 99% | 33.7<br><sub>29,31,31,33,38</sub> | 14.0<br><sub>5,8,20,6,26</sub> | 11.5 · 11.5<br><sub>o 53% · u 47%</sub> | 5.0<br><sub>5,4,8,5,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>3,2,2,1,0</sub> |  | 2.5<br><sub>1,1,4,0,6</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.3 | 0.6 | 1.2 | 21.0 |
| Deni Avdija | 88% | 32.7<br><sub>30,36,37,15,35</sub> | 25.3<br><sub>31,33,26,7,20</sub> | 24.5 · 24.5<br><sub>o 49% · u 51%</sub> | 7.2<br><sub>3,12,7,7,15</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 6.0<br><sub>7,7,7,0,7</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>5,5,0,0,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.6 | 3.2 | 38.5 |
| Jrue Holiday | 99% | 31.9<br><sub>28,32,34,34,30</sub> | 16.5<br><sub>18,11,12,20,10</sub> | 13.5 · 13.5<br><sub>o 54% · u 46%</sub> | 4.5<br><sub>2,6,4,3,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.7<br><sub>5,7,6,0,8</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>4,3,2,2,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4 | 0.3 | 2.2 | 26.8 |
| Donovan Clingan | 99% | 31.5<br><sub>29,21,31,36,35</sub> | 13.7<br><sub>15,5,10,11,17</sub> | 11.5 · 11.5<br><sub>o 53% · u 47%</sub> | 13.5<br><sub>18,8,12,13,13</sub> | 11.5<br><sub>o 55% · u 45%</sub> | 2.7<br><sub>5,2,2,2,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>1,0,1,2,0</sub> |  | 0.8 | 2.6 | 1.4 | 30.0 |
| Sidy Cissoko | 99% | 30.2<br><sub>24,30,30,36,25</sub> | 9.9<br><sub>5,16,4,18,4</sub> | 7.5 · 7.5<br><sub>o 52% · u 48%</sub> | 4.1<br><sub>4,4,3,6,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>0,2,2,0,1</sub> |  | 1.4<br><sub>1,4,0,2,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.6 | 1.1 | 16.0 |
| Scoot Henderson | 99% | 29.8<br><sub>26,23,31,34,28</sub> | 15.9<br><sub>17,10,18,20,11</sub> | 13.5 · 13.5<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>3,5,6,5,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>3,1,7,4,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>3,1,2,2,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.3 | 2.0 | 22.5 |
| Ja Morant | 58% | 29.4<br><sub>-,-,-,28,29</sub> | 21.0<br><sub>-,-,-,24,12</sub> | 17.5 · 17.5<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>-,-,-,3,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 7.3<br><sub>-,-,-,10,3</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>-,-,-,2,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.4 | 3.3 | 31.9 |
| Micah Potter | 67% | 13.1<br><sub>3,-,13,17,12</sub> | 5.5<br><sub>0,-,11,6,0</sub> |  | 3.9<br><sub>0,-,4,5,4</sub> |  | 0.7<br><sub>0,-,0,2,0</sub> |  | 0.6<br><sub>0,-,2,2,0</sub> |  | 0.3 | 0.3 | 0.5 | 10.1 |
| Branden Carlson | 88% | 11.9<br><sub>6,-,1,8,9</sub> | 3.5<br><sub>0,-,0,0,4</sub> |  | 3.2<br><sub>3,-,0,2,2</sub> |  | 0.5<br><sub>0,-,0,1,0</sub> |  | 0.3<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.6 | 0.6 | 7.2 |
| Jayson Kent | 58% | 11.8<br><sub>14,6,15,-,-</sub> | 4.2<br><sub>9,0,3,-,-</sub> |  | 1.7<br><sub>2,3,2,-,-</sub> |  | 0.5<br><sub>1,0,0,-,-</sub> |  | 0.5<br><sub>3,0,1,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 6.5 |
| Chris Youngblood | 91% | 11.5<br><sub>-,-,-,-,-</sub> | 4.7<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 7.1 |
| John Tonje | 52% | 7.0<br><sub>3,-,1,-,-</sub> | 2.5<br><sub>2,-,0,-,-</sub> |  | 1.7<br><sub>0,-,0,-,-</sub> |  | 0.8<br><sub>1,-,0,-,-</sub> |  | 0.2<br><sub>0,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.0 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-03/`._
