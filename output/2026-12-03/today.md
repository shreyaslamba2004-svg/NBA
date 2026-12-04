# NBA model · Thu 03 Dec 2026 (US date)

Updated **Fri 04 Dec, 11:24 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-03/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Anthony Davis AST over 5.5 (6+) | WAS @ MIA | draftkings | 18.40 | 14.39 | 7.32 | 13.7% | 5.1% | 7.0% | +27.9% | +151.2% | 0.4% |
| Jrue Holiday AST over 9.5 (10+) | UTA @ POR | draftkings | 25.00 | 20.16 | 10.68 | 9.4% | 3.7% | 5.0% | +24.1% | +134.1% | 0.2% |
| Ja Morant PA over 39.5 (40+) | UTA @ POR | draftkings | 16.40 | 13.33 | 7.16 | 14.0% | 5.7% | 7.5% | +23.0% | +129.1% | 0.4% |
| Jrue Holiday AST over 7.5 (8+) | UTA @ POR | draftkings | 9.30 | 7.64 | 4.16 | 24.0% | 10.1% | 13.1% | +21.8% | +123.4% | 0.7% |
| Ja Morant AST over 11.5 (12+) | UTA @ POR | draftkings | 19.00 | 16.21 | 9.37 | 10.7% | 4.9% | 6.2% | +17.3% | +102.8% | 0.2% |
| Jrue Holiday PA over 29.5 (30+) | UTA @ POR | draftkings | 11.00 | 9.50 | 5.61 | 17.8% | 8.5% | 10.5% | +15.8% | +96.0% | 0.4% |
| Trae Young AST over 13.5 (14+) | WAS @ MIA | draftkings | 12.40 | 10.83 | 6.54 | 15.3% | 7.5% | 9.2% | +14.4% | +89.7% | 0.3% |
| Ja Morant PA over 34.5 (35+) | UTA @ POR | draftkings | 7.50 | 6.59 | 4.02 | 24.9% | 12.5% | 15.2% | +13.8% | +86.6% | 0.5% |
| Scoot Henderson AST over 5.5 (6+) | UTA @ POR | draftkings | 14.60 | 12.84 | 7.84 | 12.8% | 6.4% | 7.8% | +13.7% | +86.2% | 0.2% |
| Jrue Holiday PA over 34.5 (35+) | UTA @ POR | draftkings | 23.00 | 20.41 | 12.63 | 7.9% | 4.1% | 4.9% | +12.8% | +82.0% | 0.1% |
| Trae Young AST over 15.5 (16+) | WAS @ MIA | draftkings | 25.00 | 22.22 | 13.80 | 7.2% | 3.7% | 4.5% | +12.6% | +81.1% | 0.1% |
| Trae Young PA over 39.5 (40+) | WAS @ MIA | draftkings | 14.20 | 12.79 | 8.14 | 12.3% | 6.6% | 7.8% | +11.1% | +74.5% | 0.2% |
| Ja Morant PR over 39.5 (40+) | UTA @ POR | draftkings | 23.00 | 20.79 | 13.34 | 7.5% | 4.1% | 4.8% | +10.7% | +72.4% | 0.1% |
| Scoot Henderson PRA over 29.5 (30+) | UTA @ POR | draftkings | 9.20 | 8.32 | 5.35 | 18.7% | 10.2% | 12.0% | +10.5% | +71.8% | 0.3% |
| Ja Morant AST over 9.5 (10+) | UTA @ POR | draftkings | 7.20 | 6.51 | 4.20 | 23.8% | 13.0% | 15.3% | +10.5% | +71.6% | 0.4% |
| Scoot Henderson PRA over 34.5 (35+) | UTA @ POR | draftkings | 19.80 | 17.95 | 11.60 | 8.6% | 4.7% | 5.6% | +10.3% | +70.6% | 0.1% |
| Donovan Clingan REB over 19.5 (20+) | UTA @ POR | draftkings | 15.00 | 13.62 | 8.82 | 11.3% | 6.2% | 7.3% | +10.2% | +70.1% | 0.2% |
| Deni Avdija PA over 44.5 (45+) | UTA @ POR | draftkings | 14.60 | 13.28 | 8.64 | 11.6% | 6.4% | 7.5% | +9.9% | +69.0% | 0.2% |
| Scoot Henderson REB over 5.5 (6+) | UTA @ POR | draftkings | 11.60 | 10.63 | 7.00 | 14.3% | 8.1% | 9.4% | +9.2% | +65.7% | 0.2% |
| Bam Adebayo PRA over 49.5 (50+) | WAS @ MIA | draftkings | 19.60 | 17.99 | 11.92 | 8.4% | 4.8% | 5.6% | +8.9% | +64.4% | 0.1% |
| Deni Avdija PA over 49.5 (50+) | UTA @ POR | draftkings | 26.00 | 23.92 | 15.97 | 6.3% | 3.6% | 4.2% | +8.6% | +62.8% | 0.1% |
| Alex Sarr PRA over 24.5 (25+) | WAS @ MIA | draftkings | 7.40 | 6.82 | 4.56 | 21.9% | 12.6% | 14.7% | +8.5% | +62.3% | 0.3% |
| Bam Adebayo PTS over 34.5 (35+) | WAS @ MIA | draftkings | 24.00 | 22.12 | 14.79 | 6.8% | 3.9% | 4.5% | +8.5% | +62.2% | 0.1% |
| Donovan Clingan PRA over 39.5 (40+) | UTA @ POR | draftkings | 11.20 | 10.35 | 6.96 | 14.4% | 8.3% | 9.7% | +8.2% | +60.9% | 0.2% |
| Jrue Holiday PA over 24.5 (25+) | UTA @ POR | draftkings | 4.58 | 4.24 | 2.86 | 35.0% | 20.4% | 23.6% | +8.0% | +60.1% | 0.6% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jrue Holiday AST over 5.5 (6+) | UTA @ POR | draftkings | 3.19 | 2.97 | 2.03 | 49.2% | 29.3% | 33.6% | +7.3% | +56.9% | 0.8% |
| Scoot Henderson AST over 3.5 (4+) | UTA @ POR | draftkings | 3.72 | 3.52 | 2.49 | 40.2% | 25.1% | 28.4% | +5.7% | +49.5% | 0.5% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| WAS @ MIA | Fri 04 Dec 11:30 | 112.4–123.8 | WAS 21% | 4.82 / 1.26 | MIA -11.5 | 235.5 | MIA -10.5 covers 53%; o231.5 60% |
| CLE @ CHI | Fri 04 Dec 12:00 | 118.5–120.3 | CLE 45% | 2.24 / 1.81 | CHI -2.5 | 238.5 | CHI +5.5 covers 70%; o236.5 55% |
| UTA @ POR | Fri 04 Dec 14:00 | 109.9–119.2 | UTA 25% | 3.94 / 1.34 | POR -9.5 | 229.5 | POR -10.5 covers 47%; o226.5 56% |

### WAS @ MIA
Out: Keshad Johnson (MIA), Justin Champagnie (WAS), Tristan Vukcevic (WAS), Jamir Watkins (WAS)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bam Adebayo PTS over 19.5 (20+) | WAS @ MIA | draftkings | 2.11 | 2.07 | 1.96 | 51.0% | 47.5% | 48.3% | +1.8% | +7.6% | 0.4% |

<details><summary>WAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Anthony Davis | 100% | 35.7<br><sub>34,33,37,-,38</sub> | 24.3<br><sub>36,22,33,-,20</sub> | 22.5 · 22.5<br><sub>o 51% · u 49%</sub> | 11.9<br><sub>11,7,13,-,10</sub> | 10.5<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>3,1,1,-,7</sub> |  | 0.6<br><sub>0,2,1,-,0</sub> |  | 1.2 | 1.4 | 2.3 | 39.5 |
| AJ Dybantsa | 100% | 35.6<br><sub>37,33,41,36,33</sub> | 16.8<br><sub>20,16,20,16,17</sub> | 16.5 · 16.5<br><sub>o 50% · u 50%</sub> | 7.8<br><sub>10,8,11,6,6</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 3.9<br><sub>6,6,7,3,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>2,0,2,2,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.4 | 2.2 | 28.4 |
| Kyshawn George | 100% | 34.6<br><sub>35,36,38,30,33</sub> | 17.3<br><sub>11,24,24,13,13</sub> | 16.5 · 15.5<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>7,3,9,5,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>5,4,3,4,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>1,6,4,0,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.9 | 2.2 | 27.2 |
| Trae Young | 100% | 33.8<br><sub>35,28,35,31,31</sub> | 18.8<br><sub>16,11,17,19,26</sub> | 16.5 · 16.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>2,4,0,3,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 9.7<br><sub>5,11,12,7,7</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>4,3,1,4,5</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.3 | 0.2 | 2.9 | 31.1 |
| Alex Sarr | 100% | 26.1<br><sub>20,26,24,29,21</sub> | 11.1<br><sub>3,10,7,9,9</sub> | 8.5 · 8.5<br><sub>o 53% · u 47%</sub> | 6.5<br><sub>3,9,2,4,5</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>0,2,0,1,0</sub> |  | 1.1<br><sub>1,2,1,1,1</sub> |  | 0.8 | 1.2 | 1.3 | 19.3 |
| Bilal Coulibaly | 99% | 23.9<br><sub>24,25,22,27,26</sub> | 8.1<br><sub>2,12,10,15,0</sub> | 6.5 · 6.5<br><sub>o 53% · u 47%</sub> | 3.9<br><sub>5,3,3,4,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>0,1,1,1,1</sub> |  | 0.9<br><sub>0,4,2,4,0</sub> |  | 0.9 | 0.7 | 1.0 | 13.6 |
| Khris Middleton | 86% | 15.5<br><sub>28,20,18,9,16</sub> | 4.5<br><sub>5,6,0,0,6</sub> |  | 2.3<br><sub>2,2,5,0,1</sub> |  | 1.4<br><sub>3,2,0,1,0</sub> |  | 0.4<br><sub>0,2,0,0,2</sub> |  | 0.5 | 0.1 | 0.9 | 8.3 |
| Tre Johnson | 98% | 14.5<br><sub>4,15,8,15,15</sub> | 5.8<br><sub>2,11,0,7,6</sub> | 6.5 · 6.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>1,2,1,2,1</sub> |  | 0.9<br><sub>0,0,0,3,0</sub> |  | 0.7<br><sub>0,3,0,1,1</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 0.4 | 0.1 | 0.6 | 8.1 |
| Will Riley | 93% | 11.4<br><sub>6,9,5,17,16</sub> | 4.7<br><sub>0,4,5,6,2</sub> |  | 1.5<br><sub>1,3,0,2,2</sub> |  | 0.9<br><sub>1,1,0,0,0</sub> |  | 0.4<br><sub>0,0,1,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 7.2 |
| Deandre Ayton | 99% | 11.3<br><sub>11,5,5,21,10</sub> | 3.4<br><sub>0,0,0,4,4</sub> |  | 3.8<br><sub>4,2,2,7,2</sub> |  | 0.5<br><sub>1,2,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 7.6 |
| Bub Carrington | 67% | 9.6<br><sub>6,3,7,14,-</sub> | 3.0<br><sub>3,0,0,0,-</sub> |  | 1.1<br><sub>0,0,2,2,-</sub> |  | 1.4<br><sub>0,0,0,2,-</sub> |  | 0.3<br><sub>1,0,0,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.5 |
| Anthony Gill | 52% | 6.6<br><sub>-,3,-,4,-</sub> | 2.3<br><sub>-,0,-,0,-</sub> |  | 1.2<br><sub>-,2,-,0,-</sub> |  | 0.5<br><sub>-,1,-,0,-</sub> |  | 0.1<br><sub>-,0,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.0 |
| Tre Mann | 58% | 6.3<br><sub>-,3,1,9,-</sub> | 2.5<br><sub>-,0,0,2,-</sub> |  | 0.9<br><sub>-,0,0,2,-</sub> |  | 0.8<br><sub>-,0,1,0,-</sub> |  | 0.2<br><sub>-,0,0,0,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.2 |

</details>

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Davion Mitchell | 100% | 34.1<br><sub>34,40,36,37,37</sub> | 13.7<br><sub>14,20,12,14,16</sub> | 13.5 · 14.5<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>4,4,1,1,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 8.4<br><sub>3,10,9,9,9</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>1,3,1,1,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.3 | 2.0 | 25.2 |
| Bam Adebayo | 100% | 32.8<br><sub>37,35,37,38,36</sub> | 20.8<br><sub>24,17,25,19,8</sub> | 18.5 · 18.5<br><sub>o 52% · u 48%</sub> | 9.6<br><sub>15,11,7,9,10</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 4.0<br><sub>12,3,0,3,5</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.3<br><sub>0,1,1,2,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.6 | 0.7 | 1.5 | 34.4 |
| Giannis Antetokounmpo | 100% | 31.6<br><sub>-,36,32,32,32</sub> | 29.1<br><sub>-,32,22,36,27</sub> | 29.5 · 28.5<br><sub>o 49% · u 51%</sub> | 12.6<br><sub>-,14,23,9,9</sub> | 12.5<br><sub>o 49% · u 51%</sub> | 5.7<br><sub>-,4,3,4,5</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 0.5<br><sub>-,0,0,0,2</sub> |  | 1.0 | 1.0 | 2.9 | 47.5 |
| Pelle Larsson | 100% | 27.5<br><sub>30,28,30,30,29</sub> | 11.2<br><sub>21,8,11,12,13</sub> | 10.5 · 10.5<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>3,4,1,4,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.5<br><sub>5,1,3,5,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.0<br><sub>3,1,1,2,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.9 | 0.2 | 1.6 | 18.2 |
| Klay Thompson | 100% | 25.3<br><sub>23,31,21,30,28</sub> | 13.5<br><sub>9,7,6,17,27</sub> | 13.5 · 13.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>6,0,2,3,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 2.1<br><sub>4,1,7,1,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.8<br><sub>3,1,2,3,7</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 0.5 | 0.6 | 1.0 | 17.8 |
| Andrew Wiggins | 99% | 23.0<br><sub>22,24,24,22,23</sub> | 9.9<br><sub>5,8,7,9,5</sub> | 8.5 · 7.5<br><sub>o 55% · u 45%</sub> | 3.2<br><sub>2,2,4,2,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>1,2,2,2,1</sub> |  | 1.2<br><sub>1,0,1,1,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.7 | 0.7 | 0.9 | 14.9 |
| Ryan Conwell | 97% | 19.9<br><sub>29,18,25,18,23</sub> | 7.4<br><sub>10,7,8,6,4</sub> | 8.5 · 7.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>1,1,2,2,5</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>1,1,1,3,2</sub> |  | 1.1<br><sub>2,1,2,2,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.7 | 0.1 | 0.7 | 11.3 |
| Bobby Portis | 99% | 16.6<br><sub>21,15,15,18,17</sub> | 7.6<br><sub>10,5,9,8,2</sub> | 7.5 · 6.5<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>8,5,2,9,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.1<br><sub>1,1,0,0,1</sub> |  | 1.0<br><sub>1,1,1,2,0</sub> |  | 0.5 | 0.2 | 0.6 | 13.6 |
| Myron Gardner | 88% | 10.4<br><sub>11,5,11,10,10</sub> | 3.9<br><sub>4,0,5,3,2</sub> |  | 2.6<br><sub>1,2,1,1,2</sub> |  | 0.9<br><sub>0,0,0,0,0</sub> |  | 0.4<br><sub>0,0,1,1,0</sub> |  | 0.4 | 0.3 | 0.5 | 7.5 |
| Nikola Jovic | 52% | 9.8<br><sub>19,-,-,-,5</sub> | 4.1<br><sub>15,-,-,-,1</sub> |  | 2.1<br><sub>8,-,-,-,2</sub> |  | 1.3<br><sub>3,-,-,-,0</sub> |  | 0.4<br><sub>3,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.5 | 7.5 |
| Tim Hardaway Jr. | 52% | 9.5<br><sub>-,-,9,4,-</sub> | 4.2<br><sub>-,-,3,0,-</sub> |  | 1.1<br><sub>-,-,0,0,-</sub> |  | 0.6<br><sub>-,-,1,0,-</sub> |  | 0.5<br><sub>-,-,1,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.9 |
| Simone Fontecchio | 52% | 8.7<br><sub>15,6,-,-,-</sub> | 4.5<br><sub>11,0,-,-,-</sub> |  | 1.8<br><sub>0,1,-,-,-</sub> |  | 0.8<br><sub>0,1,-,-,-</sub> |  | 0.6<br><sub>1,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 7.0 |
| Dru Smith | 23% | 7.6<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.1 | 0.4 | 5.2 |
| Nick Richards | 35% | 6.1<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.5 | 5.4 |
| Vladislav Goldin | 48% | 5.5<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.4 | 4.2 |
| Tre Donaldson | 58% | 5.5<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 1.0 | 3.4 |

</details>


### CLE @ CHI
Out: Tobe Awaka (CHI), Norman Powell (CHI), Jaylin Sellers (CHI), Caleb Wilson (CHI), Evan Mobley (CLE), Norchad Omier (CLE), Nae'Qwan Tomlin (CLE)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Buddy Hield PTS under 12.5 | CLE @ CHI | pointsbetau | 1.95 | 1.94 | 1.59 | 62.8% | 48.4% | 51.5% | +0.6% | +22.6% | 0.1% |
| Buddy Hield RA under 5.5 | CLE @ CHI | draftkings | 2.12 | 2.11 | 1.70 | 58.7% | 44.2% | 47.4% | +0.4% | +24.5% | 0.1% |
| Jalen Smith PTS under 15.5 | CLE @ CHI | unibet | 1.92 | 1.91 | 1.84 | 54.2% | 51.7% | 52.3% | +0.2% | +4.0% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 118.5–120.3 | CLE 45% | 2.24 / 1.81 | CHI -2.5 | 238.5 | CHI +5.5 covers 70%; o236.5 55% |
| Expected (weighted by chance each plays) | 119.5–119.7 | CLE 49% | 2.05 / 1.95 | CHI +0.5 | 239.5 | CHI +5.5 covers 66%; o236.5 56% |
| if James Harden plays | 120.3–119.3 | CLE 52% | 1.92 / 2.09 | CHI +1.5 | 239.5 | CHI +5.5 covers 63%; o236.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| James Harden (CLE) | Questionable | 55% | 33.6 | 20.2 | 4.6 | 6.5 | 2.4 | 1.2 | 0.5 | 3.2 | 31.3 | full tables below |

<details><summary>CLE players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell | 99% | 35.7<br><sub>29,37,34,35,36</sub> | 29.9<br><sub>20,28,30,27,27</sub> | 27.5 · 27.5<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>3,3,4,4,1</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>3,5,4,9,3</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.8<br><sub>2,1,1,2,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.7 | 0.4 | 3.1 | 40.6 |
| Jarrett Allen | 91% | 31.0<br><sub>31,29,32,33,32</sub> | 15.2<br><sub>6,16,10,21,9</sub> | 15.5 · 14.5<br><sub>o 50% · u 50%</sub> | 9.9<br><sub>8,4,5,11,12</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>4,0,1,2,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.2 | 1.3 | 1.6 | 27.2 |
| Peyton Watson | 91% | 29.3<br><sub>29,29,27,27,28</sub> | 13.6<br><sub>15,8,8,11,17</sub> | 11.5 · 11.5<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>4,10,5,2,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>3,3,2,1,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>3,1,2,2,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.9 | 1.6 | 1.7 | 21.2 |
| Jaylon Tyson | 98% | 28.3<br><sub>-,12,29,25,31</sub> | 11.4<br><sub>-,0,6,4,10</sub> | 9.5 · 9.5<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>-,2,6,4,6</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>-,0,4,3,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>-,0,2,0,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.4 | 1.4 | 19.2 |
| Sam Merrill | 99% | 26.8<br><sub>25,25,24,20,29</sub> | 10.7<br><sub>6,12,5,3,20</sub> | 7.5 · 7.5<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>1,3,1,1,5</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>1,2,0,2,3</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>2,2,1,1,6</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.2 | 0.7 | 16.1 |
| Meleek Thomas | 98% | 25.6<br><sub>20,21,16,24,26</sub> | 12.4<br><sub>4,13,8,18,11</sub> | 10.5 · 10.5<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>1,3,3,1,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>4,2,1,2,4</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>0,1,2,3,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.3 | 0.2 | 1.2 | 17.9 |
| Tyrese Proctor | 98% | 22.7<br><sub>24,21,16,17,19</sub> | 9.8<br><sub>5,4,2,10,2</sub> |  | 3.1<br><sub>1,2,3,0,1</sub> |  | 3.1<br><sub>2,2,1,1,3</sub> |  | 1.4<br><sub>1,0,0,1,0</sub> |  | 0.9 | 0.1 | 1.1 | 15.9 |
| Thomas Bryant | 91% | 17.6<br><sub>16,8,16,12,16</sub> | 8.4<br><sub>9,0,5,2,4</sub> |  | 5.2<br><sub>6,2,8,4,7</sub> |  | 0.9<br><sub>0,0,1,0,0</sub> |  | 0.9<br><sub>2,0,1,0,0</sub> |  | 0.5 | 0.5 | 0.7 | 14.6 |
| Mario Hezonja | 99% | 16.5<br><sub>20,12,10,11,15</sub> | 6.8<br><sub>10,4,0,3,7</sub> |  | 4.7<br><sub>10,5,3,2,4</sub> |  | 1.5<br><sub>3,0,0,1,2</sub> |  | 0.7<br><sub>2,0,0,1,1</sub> |  | 0.5 | 0.2 | 0.7 | 12.9 |
| Craig Porter Jr. | 52% | 13.8<br><sub>-,-,-,-,8</sub> | 3.3<br><sub>-,-,-,-,0</sub> |  | 2.8<br><sub>-,-,-,-,2</sub> |  | 2.4<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.4 | 0.7 | 8.4 |
| Riley Minix | 48% | 11.6<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.1 |
| Khalifa Diop | 16% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Zack Austin | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 6.0 |

</details>

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Matas Buzelis | 99% | 31.0<br><sub>38,27,34,35,32</sub> | 19.4<br><sub>21,15,24,22,26</sub> | 19.5 · 19.5<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>5,6,5,7,5</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>3,0,0,0,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.5<br><sub>4,4,0,2,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.7 | 1.0 | 2.0 | 26.9 |
| Josh Giddey | 99% | 30.6<br><sub>41,22,34,-,31</sub> | 14.3<br><sub>23,4,12,-,6</sub> | 13.5 · 13.5<br><sub>o 48% · u 52%</sub> | 7.2<br><sub>14,2,11,-,4</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 10.2<br><sub>22,11,7,-,12</sub> | 9.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>2,0,0,-,0</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.6 | 3.0 | 31.7 |
| Jalen Smith | 99% | 28.1<br><sub>34,25,-,30,31</sub> | 15.7<br><sub>26,11,-,9,26</sub> | 15.5 · 14.5<br><sub>o 52% · u 48%</sub> | 7.8<br><sub>4,6,-,12,1</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>1,4,-,3,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.2<br><sub>6,1,-,2,6</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.7 | 0.9 | 1.1 | 25.8 |
| Isaac Okoro | 99% | 27.0<br><sub>42,27,31,24,27</sub> | 9.6<br><sub>11,12,10,4,2</sub> | 9.5 · 9.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>1,4,3,2,5</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>2,3,0,1,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1<br><sub>2,3,1,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.8 | 0.3 | 0.8 | 14.2 |
| Tre Jones | 99% | 22.8<br><sub>12,27,20,36,20</sub> | 13.6<br><sub>9,16,10,19,16</sub> | 12.5 · 12.5<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>2,4,4,2,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 5.5<br><sub>4,9,8,8,7</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 0.4<br><sub>0,1,0,0,0</sub> |  | 0.9 | 0.2 | 1.3 | 21.9 |
| Buddy Hield | 91% | 21.2<br><sub>40,27,27,32,17</sub> | 11.4<br><sub>33,17,9,19,6</sub> | 13.5 · 13.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>7,5,4,6,1</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>6,0,4,8,0</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>7,4,3,5,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.2 | 0.9 | 16.6 |
| Jordan Hawkins | 84% | 20.4<br><sub>14,18,21,16,31</sub> | 10.4<br><sub>6,19,10,10,18</sub> |  | 2.5<br><sub>1,1,3,3,4</sub> |  | 1.5<br><sub>1,2,2,0,3</sub> |  | 1.6<br><sub>2,4,3,1,5</sub> |  | 0.5 | 0.3 | 0.8 | 14.4 |
| Nic Claxton | 98% | 20.1<br><sub>-,23,29,18,17</sub> | 8.2<br><sub>-,6,10,7,4</sub> | 7.5 · 7.5<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>-,6,2,2,3</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>-,0,0,1,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.6 | 0.8 | 1.0 | 15.0 |
| Patrick Williams | 93% | 18.7<br><sub>16,19,15,24,17</sub> | 7.1<br><sub>2,7,11,5,8</sub> | 6.5 · 6.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>2,5,1,4,6</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>0,2,0,1,0</sub> |  | 0.9<br><sub>0,1,3,1,2</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.7 | 0.3 | 0.8 | 11.1 |
| Noa Essengue | 98% | 12.3<br><sub>11,4,11,13,17</sub> | 5.4<br><sub>9,6,5,6,11</sub> |  | 2.6<br><sub>4,2,0,3,5</sub> |  | 0.7<br><sub>0,0,2,1,1</sub> |  | 0.5<br><sub>1,1,1,0,2</sub> |  | 0.5 | 0.1 | 0.6 | 8.7 |
| Zach Collins | 52% | 11.8<br><sub>17,-,19,-,-</sub> | 4.9<br><sub>5,-,6,-,-</sub> |  | 3.0<br><sub>1,-,3,-,-</sub> |  | 1.2<br><sub>0,-,2,-,-</sub> |  | 0.4<br><sub>1,-,2,-,-</sub> |  | 0.3 | 0.3 | 0.6 | 9.0 |
| Leonard Miller | 38% | 8.6<br><sub>-,-,-,-,-</sub> | 4.2<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.8 |
| Orlando Robinson | 25% | 7.2<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.8 |
| Dailyn Swain | 52% | 7.2<br><sub>-,-,-,12,-</sub> | 3.1<br><sub>-,-,-,7,-</sub> |  | 1.1<br><sub>-,-,-,1,-</sub> |  | 0.8<br><sub>-,-,-,1,-</sub> |  | 0.2<br><sub>-,-,-,1,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.0 |

</details>

<details><summary>if James Harden plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Matas Buzelis (CHI) | 99% | 31.0<br><sub>38,27,34,35,32</sub> | 19.3<br><sub>21,15,24,22,26</sub> | 19.5 · 19.5<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>5,6,5,7,5</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>3,0,0,0,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.5<br><sub>4,4,0,2,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.7 | 1.0 | 1.9 | 26.8 |
| Josh Giddey (CHI) | 99% | 30.5<br><sub>41,22,34,-,31</sub> | 14.3<br><sub>23,4,12,-,6</sub> | 13.5 · 13.5<br><sub>o 48% · u 52%</sub> | 7.1<br><sub>14,2,11,-,4</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 10.2<br><sub>22,11,7,-,12</sub> | 9.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>2,0,0,-,0</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.5 | 3.0 | 31.6 |
| Jalen Smith (CHI) | 99% | 28.1<br><sub>34,25,-,30,31</sub> | 15.7<br><sub>26,11,-,9,26</sub> | 15.5 · 14.5<br><sub>o 52% · u 48%</sub> | 7.8<br><sub>4,6,-,12,1</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>1,4,-,3,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.2<br><sub>6,1,-,2,6</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.7 | 0.9 | 1.1 | 25.7 |
| Isaac Okoro (CHI) | 99% | 26.9<br><sub>42,27,31,24,27</sub> | 9.4<br><sub>11,12,10,4,2</sub> | 9.5 · 9.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>1,4,3,2,5</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>2,3,0,1,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1<br><sub>2,3,1,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.8 | 0.4 | 0.8 | 14.1 |
| Tre Jones (CHI) | 99% | 22.9<br><sub>12,27,20,36,20</sub> | 13.6<br><sub>9,16,10,19,16</sub> | 12.5 · 12.5<br><sub>o 51% · u 49%</sub> | 2.8<br><sub>2,4,4,2,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 5.5<br><sub>4,9,8,8,7</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 0.4<br><sub>0,1,0,0,0</sub> |  | 0.9 | 0.2 | 1.3 | 21.9 |
| Buddy Hield (CHI) | 91% | 21.3<br><sub>40,27,27,32,17</sub> | 11.4<br><sub>33,17,9,19,6</sub> | 13.5 · 13.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>7,5,4,6,1</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>6,0,4,8,0</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>7,4,3,5,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.2 | 1.0 | 16.6 |
| Jordan Hawkins (CHI) | 84% | 20.5<br><sub>14,18,21,16,31</sub> | 10.4<br><sub>6,19,10,10,18</sub> |  | 2.5<br><sub>1,1,3,3,4</sub> |  | 1.5<br><sub>1,2,2,0,3</sub> |  | 1.6<br><sub>2,4,3,1,5</sub> |  | 0.5 | 0.3 | 0.8 | 14.4 |
| Nic Claxton (CHI) | 98% | 20.0<br><sub>-,23,29,18,17</sub> | 8.2<br><sub>-,6,10,7,4</sub> | 7.5 · 7.5<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>-,6,2,2,3</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>-,0,0,1,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.6 | 0.8 | 1.0 | 15.0 |
| Patrick Williams (CHI) | 93% | 18.8<br><sub>16,19,15,24,17</sub> | 7.1<br><sub>2,7,11,5,8</sub> | 6.5 · 6.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>2,5,1,4,6</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>0,2,0,1,0</sub> |  | 0.9<br><sub>0,1,3,1,2</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.6 | 0.3 | 0.9 | 11.2 |
| Noa Essengue (CHI) | 98% | 12.3<br><sub>11,4,11,13,17</sub> | 5.4<br><sub>9,6,5,6,11</sub> |  | 2.7<br><sub>4,2,0,3,5</sub> |  | 0.7<br><sub>0,0,2,1,1</sub> |  | 0.5<br><sub>1,1,1,0,2</sub> |  | 0.5 | 0.1 | 0.6 | 8.7 |
| Zach Collins (CHI) | 52% | 11.9<br><sub>17,-,19,-,-</sub> | 4.9<br><sub>5,-,6,-,-</sub> |  | 3.0<br><sub>1,-,3,-,-</sub> |  | 1.2<br><sub>0,-,2,-,-</sub> |  | 0.4<br><sub>1,-,2,-,-</sub> |  | 0.3 | 0.3 | 0.6 | 9.1 |
| Leonard Miller (CHI) | 38% | 8.6<br><sub>-,-,-,-,-</sub> | 4.2<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.8 |
| Orlando Robinson (CHI) | 25% | 7.2<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.7 |
| Dailyn Swain (CHI) | 52% | 7.1<br><sub>-,-,-,12,-</sub> | 3.1<br><sub>-,-,-,7,-</sub> |  | 1.1<br><sub>-,-,-,1,-</sub> |  | 0.8<br><sub>-,-,-,1,-</sub> |  | 0.2<br><sub>-,-,-,1,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.9 |
| James Harden (CLE) | 100% | 33.6<br><sub>40,37,36,34,-</sub> | 20.2<br><sub>51,21,28,20,-</sub> | 19.5 · 19.5 | 4.6<br><sub>6,6,1,4,-</sub> | 4.5 | 6.5<br><sub>6,5,5,9,-</sub> | 6.5 | 2.4<br><sub>7,3,1,2,-</sub> | 2.5 | 1.2 | 0.5 | 3.2 | 31.3 |
| Donovan Mitchell (CLE) | 99% | 33.4<br><sub>29,37,34,35,36</sub> | 26.6<br><sub>20,28,30,27,27</sub> | 27.5 · 27.5<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>3,3,4,4,1</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>3,5,4,9,3</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.7<br><sub>2,1,1,2,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.6 | 0.4 | 2.6 | 36.1 |
| Jarrett Allen (CLE) | 91% | 28.6<br><sub>31,29,32,33,32</sub> | 14.2<br><sub>6,16,10,21,9</sub> | 15.5 · 14.5<br><sub>o 50% · u 50%</sub> | 9.0<br><sub>8,4,5,11,12</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>4,0,1,2,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.1 | 1.4 | 24.9 |
| Peyton Watson (CLE) | 91% | 26.4<br><sub>29,29,27,27,28</sub> | 11.9<br><sub>15,8,8,11,17</sub> | 11.5 · 11.5<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>4,10,5,2,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>3,3,2,1,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.2<br><sub>3,1,2,2,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.8 | 1.5 | 1.4 | 18.6 |
| Sam Merrill (CLE) | 99% | 23.3<br><sub>25,25,24,20,29</sub> | 8.8<br><sub>6,12,5,3,20</sub> | 7.5 · 7.5<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>1,3,1,1,5</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>1,2,0,2,3</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>2,2,1,1,6</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.2 | 0.6 | 13.3 |
| Jaylon Tyson (CLE) | 98% | 23.3<br><sub>-,12,29,25,31</sub> | 8.8<br><sub>-,0,6,4,10</sub> | 9.5 · 9.5<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>-,2,6,4,6</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>-,0,4,3,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.2<br><sub>-,0,2,0,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.3 | 1.0 | 15.1 |
| Meleek Thomas (CLE) | 98% | 22.3<br><sub>20,21,16,24,26</sub> | 10.3<br><sub>4,13,8,18,11</sub> | 10.5 · 10.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>1,3,3,1,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>4,2,1,2,4</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.7<br><sub>0,1,2,3,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.2 | 1.0 | 15.0 |
| Tyrese Proctor (CLE) | 98% | 18.3<br><sub>24,21,16,17,19</sub> | 7.4<br><sub>5,4,2,10,2</sub> |  | 2.4<br><sub>1,2,3,0,1</sub> |  | 2.2<br><sub>2,2,1,1,3</sub> |  | 1.0<br><sub>1,0,0,1,0</sub> |  | 0.7 | 0.1 | 0.8 | 12.1 |
| Thomas Bryant (CLE) | 91% | 14.9<br><sub>16,8,16,12,16</sub> | 7.4<br><sub>9,0,5,2,4</sub> |  | 4.5<br><sub>6,2,8,4,7</sub> |  | 0.8<br><sub>0,0,1,0,0</sub> |  | 0.7<br><sub>2,0,1,0,0</sub> |  | 0.4 | 0.4 | 0.6 | 12.6 |
| Mario Hezonja (CLE) | 99% | 14.8<br><sub>20,12,10,11,15</sub> | 6.1<br><sub>10,4,0,3,7</sub> |  | 4.0<br><sub>10,5,3,2,4</sub> |  | 1.3<br><sub>3,0,0,1,2</sub> |  | 0.6<br><sub>2,0,0,1,1</sub> |  | 0.4 | 0.2 | 0.6 | 11.4 |
| Craig Porter Jr. (CLE) | 52% | 10.1<br><sub>-,-,-,-,8</sub> | 2.5<br><sub>-,-,-,-,0</sub> |  | 2.0<br><sub>-,-,-,-,2</sub> |  | 1.9<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.3 | 0.6 | 6.4 |
| Khalifa Diop (CLE) | 16% | 8.7<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 5.8 |
| Zack Austin (CLE) | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Riley Minix (CLE) | 48% | 7.0<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.8 |

</details>


### UTA @ POR
Out: Vit Krejci (POR), Damian Lillard (POR), Shaedon Sharpe (POR), Robert Williams III (POR), Josh Green (UTA), Jaren Jackson Jr. (UTA), Lauri Markkanen (UTA), Svi Mykhailiuk (UTA)

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 36.5<br><sub>26,33,38,39,40</sub> | 22.7<br><sub>15,14,25,32,18</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>5,4,4,3,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 6.1<br><sub>7,2,4,5,5</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>2,2,5,7,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.2 | 3.4 | 32.8 |
| Darryn Peterson | 99% | 34.6<br><sub>25,29,34,33,40</sub> | 17.7<br><sub>6,13,20,19,19</sub> | 18.5 · –<br><sub>o 46% · u 54%</sub> | 4.7<br><sub>3,6,5,3,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>5,5,3,2,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>0,0,1,2,2</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.3 | 0.7 | 2.4 | 26.4 |
| Ace Bailey | 99% | 32.9<br><sub>33,33,24,34,34</sub> | 15.1<br><sub>16,18,8,18,26</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 5.3<br><sub>5,5,3,6,6</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>2,1,1,3,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>3,1,1,4,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.9 | 1.9 | 22.4 |
| Brice Sensabaugh | 99% | 26.8<br><sub>17,17,20,26,34</sub> | 14.4<br><sub>10,6,12,12,18</sub> | 15.5 · –<br><sub>o 45% · u 55%</sub> | 4.2<br><sub>3,4,4,1,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.4<br><sub>2,1,3,3,6</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>2,0,2,2,4</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.8 | 0.3 | 1.8 | 21.0 |
| Jaxson Hayes | 91% | 25.0<br><sub>12,-,22,20,28</sub> | 8.8<br><sub>8,-,12,1,6</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 6.7<br><sub>3,-,5,6,10</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.4<br><sub>1,-,1,2,3</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.9 | 1.0 | 1.1 | 16.9 |
| Jusuf Nurkic | 88% | 23.2<br><sub>-,-,18,21,20</sub> | 10.1<br><sub>-,-,5,10,9</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 8.8<br><sub>-,-,6,13,7</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>-,-,11,13,9</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 0.7<br><sub>-,-,1,2,1</sub> |  | 1.1 | 0.6 | 2.0 | 24.1 |
| Mo Bamba | 72% | 18.5<br><sub>23,29,-,4,-</sub> | 6.1<br><sub>6,6,-,2,-</sub> |  | 6.1<br><sub>10,7,-,2,-</sub> |  | 0.9<br><sub>1,2,-,0,-</sub> |  | 0.4<br><sub>0,0,-,0,-</sub> |  | 0.4 | 1.2 | 0.8 | 13.1 |
| Cam Thomas | 88% | 17.9<br><sub>-,-,-,-,16</sub> | 9.4<br><sub>-,-,-,-,5</sub> |  | 1.8<br><sub>-,-,-,-,1</sub> |  | 2.0<br><sub>-,-,-,-,2</sub> |  | 0.9<br><sub>-,-,-,-,1</sub> |  | 0.5 | 0.1 | 1.4 | 13.3 |
| Josh Okogie | 98% | 17.6<br><sub>14,9,12,20,16</sub> | 4.3<br><sub>1,0,1,8,3</sub> |  | 2.7<br><sub>4,0,0,2,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.9<br><sub>0,0,0,0,1</sub> |  | 0.4<br><sub>0,0,0,1,1</sub> |  | 1.0 | 0.3 | 0.6 | 7.9 |
| Isaiah Collier | 48% | 16.3<br><sub>13,18,-,-,-</sub> | 6.8<br><sub>10,4,-,-,-</sub> |  | 2.2<br><sub>2,2,-,-,-</sub> |  | 3.7<br><sub>7,1,-,-,-</sub> |  | 0.3<br><sub>1,0,-,-,-</sub> |  | 0.8 | 0.2 | 1.3 | 12.8 |
| Kyle Filipowski | 80% | 14.7<br><sub>9,24,21,14,9</sub> | 7.2<br><sub>2,21,6,4,8</sub> |  | 4.8<br><sub>4,12,6,7,5</sub> |  | 1.7<br><sub>3,4,5,2,0</sub> |  | 0.5<br><sub>0,1,0,0,1</sub> |  | 0.7 | 0.3 | 1.0 | 13.7 |

</details>

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Toumani Camara | 99% | 33.7<br><sub>29,31,31,33,38</sub> | 14.0<br><sub>5,8,20,6,26</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 5.0<br><sub>5,4,8,5,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>3,2,2,1,0</sub> |  | 2.5<br><sub>1,1,4,0,6</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.3 | 0.6 | 1.2 | 21.0 |
| Deni Avdija | 88% | 32.7<br><sub>30,36,37,15,35</sub> | 25.3<br><sub>31,33,26,7,20</sub> | 23.5 · –<br><sub>o 51% · u 49%</sub> | 7.2<br><sub>3,12,7,7,15</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 6.0<br><sub>7,7,7,0,7</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>5,5,0,0,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.6 | 3.2 | 38.5 |
| Jrue Holiday | 99% | 31.9<br><sub>28,32,34,34,30</sub> | 16.5<br><sub>18,11,12,20,10</sub> | 13.5 · –<br><sub>o 54% · u 46%</sub> | 4.5<br><sub>2,6,4,3,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.7<br><sub>5,7,6,0,8</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>4,3,2,2,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.4 | 0.3 | 2.2 | 26.8 |
| Donovan Clingan | 99% | 31.5<br><sub>29,21,31,36,35</sub> | 13.7<br><sub>15,5,10,11,17</sub> | 11.5 · –<br><sub>o 54% · u 46%</sub> | 13.5<br><sub>18,8,12,13,13</sub> | 11.5<br><sub>o 56% · u 44%</sub> | 2.7<br><sub>5,2,2,2,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>1,0,1,2,0</sub> |  | 0.8 | 2.6 | 1.4 | 30.0 |
| Sidy Cissoko | 99% | 30.2<br><sub>24,30,30,36,25</sub> | 9.9<br><sub>5,16,4,18,4</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 4.1<br><sub>4,4,3,6,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>0,2,2,0,1</sub> |  | 1.4<br><sub>1,4,0,2,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.6 | 1.1 | 16.0 |
| Scoot Henderson | 99% | 29.8<br><sub>26,23,31,34,28</sub> | 15.9<br><sub>17,10,18,20,11</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>3,5,6,5,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>3,1,7,4,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>3,1,2,2,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.3 | 2.0 | 22.5 |
| Ja Morant | 58% | 29.4<br><sub>-,-,-,28,29</sub> | 21.0<br><sub>-,-,-,24,12</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>-,-,-,3,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 7.3<br><sub>-,-,-,10,3</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>-,-,-,2,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.4 | 3.3 | 31.9 |
| Micah Potter | 67% | 13.1<br><sub>3,-,13,17,12</sub> | 5.5<br><sub>0,-,11,6,0</sub> |  | 3.9<br><sub>0,-,4,5,4</sub> |  | 0.7<br><sub>0,-,0,2,0</sub> |  | 0.6<br><sub>0,-,2,2,0</sub> |  | 0.3 | 0.3 | 0.5 | 10.1 |
| Branden Carlson | 88% | 11.9<br><sub>6,-,1,8,9</sub> | 3.5<br><sub>0,-,0,0,4</sub> |  | 3.2<br><sub>3,-,0,2,2</sub> |  | 0.5<br><sub>0,-,0,1,0</sub> |  | 0.3<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.6 | 0.6 | 7.2 |
| Jayson Kent | 58% | 11.8<br><sub>14,6,15,-,-</sub> | 4.2<br><sub>9,0,3,-,-</sub> |  | 1.7<br><sub>2,3,2,-,-</sub> |  | 0.5<br><sub>1,0,0,-,-</sub> |  | 0.5<br><sub>3,0,1,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 6.5 |
| Chris Youngblood | 91% | 11.5<br><sub>-,-,-,-,-</sub> | 4.7<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 7.1 |
| John Tonje | 52% | 7.0<br><sub>3,-,1,-,-</sub> | 2.5<br><sub>2,-,0,-,-</sub> |  | 1.7<br><sub>0,-,0,-,-</sub> |  | 0.8<br><sub>1,-,0,-,-</sub> |  | 0.2<br><sub>0,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.0 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-03/`._
