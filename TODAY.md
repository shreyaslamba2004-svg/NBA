# NBA model · Thu 03 Dec 2026 (US date)

Updated **Fri 04 Dec, 01:52 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-03/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ja Morant PA over 39.5 (40+) | UTA @ POR | draftkings | 17.20 | 14.04 | 7.58 | 13.2% | 5.4% | 7.1% | +22.5% | +126.9% | 0.4% |
| Ja Morant AST over 11.5 (12+) | UTA @ POR | draftkings | 18.20 | 15.41 | 8.80 | 11.4% | 5.1% | 6.5% | +18.2% | +106.8% | 0.3% |
| Ja Morant PTS over 34.5 (35+) | UTA @ POR | draftkings | 26.00 | 22.22 | 12.90 | 7.8% | 3.6% | 4.5% | +17.0% | +101.5% | 0.2% |
| Ja Morant PTS over 29.5 (30+) | UTA @ POR | draftkings | 12.00 | 10.50 | 6.35 | 15.7% | 7.8% | 9.5% | +14.3% | +88.9% | 0.3% |
| Ja Morant PA over 34.5 (35+) | UTA @ POR | draftkings | 7.80 | 6.84 | 4.15 | 24.1% | 12.0% | 14.6% | +14.0% | +87.9% | 0.5% |
| Jrue Holiday AST over 9.5 (10+) | UTA @ POR | draftkings | 25.00 | 22.22 | 13.83 | 7.2% | 3.7% | 4.5% | +12.5% | +80.8% | 0.1% |
| Jrue Holiday AST over 7.5 (8+) | UTA @ POR | draftkings | 9.00 | 8.05 | 5.06 | 19.8% | 10.4% | 12.4% | +11.9% | +78.0% | 0.4% |
| Ja Morant PR over 39.5 (40+) | UTA @ POR | draftkings | 25.00 | 22.42 | 14.20 | 7.0% | 3.7% | 4.5% | +11.5% | +76.0% | 0.1% |
| Ja Morant AST over 9.5 (10+) | UTA @ POR | draftkings | 6.97 | 6.36 | 4.16 | 24.0% | 13.4% | 15.7% | +9.6% | +67.3% | 0.4% |
| Keyonte George PRA over 44.5 (45+) | UTA @ POR | draftkings | 12.00 | 11.35 | 8.03 | 12.5% | 7.8% | 8.8% | +5.7% | +49.5% | 0.1% |
| Keyonte George PRA over 49.5 (50+) | UTA @ POR | draftkings | 23.00 | 21.88 | 15.61 | 6.4% | 4.1% | 4.6% | +5.2% | +47.3% | 0.1% |
| Scoot Henderson AST over 5.5 (6+) | UTA @ POR | draftkings | 14.40 | 13.70 | 9.79 | 10.2% | 6.5% | 7.3% | +5.1% | +47.0% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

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
| Jusuf Nurkic PTS over 8.5 (9+) | UTA @ POR | pointsbetau | 1.95 | 1.90 | 1.65 | 60.5% | 50.4% | 52.6% | +2.8% | +18.1% | 0.7% |
| Keyonte George PTS over 20.5 (21+) | UTA @ POR | pointsbetau | 2.00 | 1.97 | 1.88 | 53.3% | 50.0% | 50.7% | +1.5% | +6.7% | 0.4% |
| Deni Avdija PTS under 24.5 | UTA @ POR | draftkings | 1.91 | 1.90 | 1.70 | 59.0% | 50.9% | 52.7% | +0.6% | +12.6% | 0.2% |
| Brice Sensabaugh PTS under 15.5 | UTA @ POR | tab | 1.95 | 1.95 | 1.90 | 52.8% | 51.0% | 51.4% | +0.3% | +3.0% | 0.1% |
| Toumani Camara PTS under 11.5 | UTA @ POR | pointsbetau | 2.05 | 2.05 | 2.11 | 47.4% | 49.2% | 48.8% | +0.0% | -2.7% | 0.0% |

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 100% | 36.4<br><sub>26,33,38,39,40</sub> | 22.4<br><sub>15,14,25,32,18</sub> | 20.5 · 20.5<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>5,4,4,3,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>7,2,4,5,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>2,2,5,7,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.2 | 3.3 | 32.4 |
| Darryn Peterson | 100% | 34.5<br><sub>25,29,34,33,40</sub> | 17.3<br><sub>6,13,20,19,19</sub> | 18.5 · 18.5<br><sub>o 46% · u 54%</sub> | 4.7<br><sub>3,6,5,3,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>5,5,3,2,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>0,0,1,2,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.7 | 2.4 | 26.0 |
| Ace Bailey | 100% | 32.6<br><sub>33,33,24,34,34</sub> | 14.6<br><sub>16,18,8,18,26</sub> | 13.5 · 14.5<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>5,5,3,6,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>2,1,1,3,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>3,1,1,4,3</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.9 | 1.9 | 21.8 |
| Brice Sensabaugh | 100% | 30.4<br><sub>17,17,20,26,34</sub> | 16.0<br><sub>10,6,12,12,18</sub> | 15.5 · 14.5<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>3,4,4,1,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.8<br><sub>2,1,3,3,6</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>2,0,2,2,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.3 | 2.0 | 23.5 |
| Jaxson Hayes | 91% | 24.9<br><sub>12,-,22,20,28</sub> | 8.6<br><sub>8,-,12,1,6</sub> | 8.5 · 7.5<br><sub>o 47% · u 53%</sub> | 6.7<br><sub>3,-,5,6,10</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>1,-,1,2,3</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.9 | 1.0 | 1.1 | 16.7 |
| Jusuf Nurkic | 100% | 24.6<br><sub>-,-,18,21,20</sub> | 10.6<br><sub>-,-,5,10,9</sub> | 8.5 · 8.5<br><sub>o 53% · u 47%</sub> | 9.4<br><sub>-,-,6,13,7</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 5.4<br><sub>-,-,11,13,9</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 0.8<br><sub>-,-,1,2,1</sub> |  | 1.2 | 0.7 | 2.1 | 25.4 |
| Mo Bamba | 72% | 17.8<br><sub>23,29,-,4,-</sub> | 5.8<br><sub>6,6,-,2,-</sub> |  | 5.9<br><sub>10,7,-,2,-</sub> |  | 0.9<br><sub>1,2,-,0,-</sub> |  | 0.4<br><sub>0,0,-,0,-</sub> |  | 0.4 | 1.1 | 0.8 | 12.5 |
| Cam Thomas | 88% | 17.4<br><sub>-,-,-,-,16</sub> | 8.9<br><sub>-,-,-,-,5</sub> |  | 1.7<br><sub>-,-,-,-,1</sub> |  | 2.0<br><sub>-,-,-,-,2</sub> |  | 0.9<br><sub>-,-,-,-,1</sub> |  | 0.5 | 0.1 | 1.4 | 12.6 |
| Josh Okogie | 98% | 17.2<br><sub>14,9,12,20,16</sub> | 4.2<br><sub>1,0,1,8,3</sub> | 4.5 · –<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>4,0,0,2,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.9<br><sub>0,0,0,0,1</sub> |  | 0.4<br><sub>0,0,0,1,1</sub> |  | 1.0 | 0.3 | 0.6 | 7.7 |
| Isaiah Collier | 48% | 15.9<br><sub>13,18,-,-,-</sub> | 6.5<br><sub>10,4,-,-,-</sub> |  | 2.2<br><sub>2,2,-,-,-</sub> |  | 3.6<br><sub>7,1,-,-,-</sub> |  | 0.3<br><sub>1,0,-,-,-</sub> |  | 0.7 | 0.2 | 1.3 | 12.3 |
| Kyle Filipowski | 80% | 14.5<br><sub>9,24,21,14,9</sub> | 7.0<br><sub>2,21,6,4,8</sub> |  | 4.7<br><sub>4,12,6,7,5</sub> |  | 1.7<br><sub>3,4,5,2,0</sub> |  | 0.5<br><sub>0,1,0,0,1</sub> |  | 0.7 | 0.3 | 1.0 | 13.4 |

</details>

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Toumani Camara | 100% | 32.0<br><sub>29,31,31,33,38</sub> | 12.6<br><sub>5,8,20,6,26</sub> | 11.5 · 11.5<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>5,4,8,5,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>3,2,2,1,0</sub> |  | 2.2<br><sub>1,1,4,0,6</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.6 | 1.2 | 19.2 |
| Deni Avdija | 100% | 31.3<br><sub>30,36,37,15,35</sub> | 23.6<br><sub>31,33,26,7,20</sub> | 24.5 · 24.5<br><sub>o 48% · u 52%</sub> | 7.0<br><sub>3,12,7,7,15</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 5.7<br><sub>7,7,7,0,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>5,5,0,0,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.6 | 3.1 | 36.2 |
| Jrue Holiday | 99% | 30.3<br><sub>28,32,34,34,30</sub> | 14.8<br><sub>18,11,12,20,10</sub> | 13.5 · 13.5<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>2,6,4,3,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 5.3<br><sub>5,7,6,0,8</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>4,3,2,2,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.3 | 2.1 | 24.4 |
| Donovan Clingan | 100% | 29.6<br><sub>29,21,31,36,35</sub> | 12.4<br><sub>15,5,10,11,17</sub> | 11.5 · 11.5<br><sub>o 51% · u 49%</sub> | 12.7<br><sub>18,8,12,13,13</sub> | 11.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>5,2,2,2,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1<br><sub>1,0,1,2,0</sub> |  | 0.7 | 2.4 | 1.2 | 27.7 |
| Ja Morant | 100% | 29.1<br><sub>-,-,-,28,29</sub> | 20.7<br><sub>-,-,-,24,12</sub> | 17.5 · 17.5<br><sub>o 53% · u 47%</sub> | 3.5<br><sub>-,-,-,3,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 7.4<br><sub>-,-,-,10,3</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>-,-,-,2,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.3 | 3.3 | 31.6 |
| Sidy Cissoko | 100% | 28.0<br><sub>24,30,30,36,25</sub> | 8.8<br><sub>5,16,4,18,4</sub> | 7.5 · 7.5<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>4,4,3,6,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>0,2,2,0,1</sub> |  | 1.2<br><sub>1,4,0,2,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.5 | 1.0 | 14.6 |
| Scoot Henderson | 99% | 27.5<br><sub>26,23,31,34,28</sub> | 14.0<br><sub>17,10,18,20,11</sub> | 13.5 · 13.5<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>3,5,6,5,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>3,1,7,4,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>3,1,2,2,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.3 | 1.8 | 20.1 |
| Micah Potter | 67% | 12.4<br><sub>3,-,13,17,12</sub> | 5.1<br><sub>0,-,11,6,0</sub> |  | 3.7<br><sub>0,-,4,5,4</sub> |  | 0.7<br><sub>0,-,0,2,0</sub> |  | 0.6<br><sub>0,-,2,2,0</sub> |  | 0.3 | 0.3 | 0.5 | 9.5 |
| Branden Carlson | 88% | 9.9<br><sub>6,-,1,8,9</sub> | 3.1<br><sub>0,-,0,0,4</sub> |  | 2.7<br><sub>3,-,0,2,2</sub> |  | 0.5<br><sub>0,-,0,1,0</sub> |  | 0.2<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.5 | 0.5 | 6.2 |
| Jayson Kent | 58% | 9.5<br><sub>14,6,15,-,-</sub> | 3.4<br><sub>9,0,3,-,-</sub> |  | 1.4<br><sub>2,3,2,-,-</sub> |  | 0.4<br><sub>1,0,0,-,-</sub> |  | 0.4<br><sub>3,0,1,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 5.3 |
| Chris Youngblood | 91% | 9.2<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.6 |
| John Tonje | 52% | 6.3<br><sub>3,-,1,-,-</sub> | 2.5<br><sub>2,-,0,-,-</sub> |  | 1.5<br><sub>0,-,0,-,-</sub> |  | 0.8<br><sub>1,-,0,-,-</sub> |  | 0.2<br><sub>0,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.8 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-03/`._
