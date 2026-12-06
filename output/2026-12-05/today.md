# NBA model · Sat 05 Dec 2026 (US date)

Updated **Sun 06 Dec, 02:10 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-05/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Robert Williams III REB over 7.5 (8+) | MEM @ POR | draftkings | 3.58 | 3.41 | 2.44 | 40.9% | 26.1% | 29.3% | +5.0% | +46.6% | 0.5% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Robert Williams III REB over 11.5 (12+) | MEM @ POR | draftkings | 15.80 | 13.74 | 8.21 | 12.2% | 5.9% | 7.3% | +15.1% | +92.6% | 0.2% |
| Ja Morant PRA over 44.5 (45+) | MEM @ POR | draftkings | 13.20 | 11.68 | 7.21 | 13.9% | 7.1% | 8.6% | +13.0% | +83.2% | 0.3% |
| Robert Williams III PR over 19.5 (20+) | MEM @ POR | draftkings | 9.60 | 8.53 | 5.30 | 18.9% | 9.7% | 11.7% | +12.5% | +81.0% | 0.4% |
| Ja Morant PRA over 49.5 (50+) | MEM @ POR | draftkings | 24.00 | 21.46 | 13.49 | 7.4% | 3.9% | 4.7% | +11.9% | +77.9% | 0.1% |
| Robert Williams III REB over 9.5 (10+) | MEM @ POR | draftkings | 7.60 | 6.81 | 4.30 | 23.2% | 12.3% | 14.7% | +11.6% | +76.6% | 0.4% |
| Ja Morant PTS over 34.5 (35+) | MEM @ POR | draftkings | 19.60 | 17.67 | 11.31 | 8.8% | 4.8% | 5.7% | +10.8% | +73.3% | 0.1% |
| Donovan Clingan AST over 5.5 (6+) | MEM @ POR | draftkings | 17.40 | 15.72 | 10.10 | 9.9% | 5.4% | 6.4% | +10.6% | +72.2% | 0.2% |
| Donovan Clingan REB over 19.5 (20+) | MEM @ POR | draftkings | 14.00 | 12.76 | 8.32 | 12.0% | 6.7% | 7.8% | +9.8% | +68.2% | 0.2% |
| Donovan Clingan REB over 17.5 (18+) | MEM @ POR | draftkings | 7.50 | 6.95 | 4.71 | 21.2% | 12.5% | 14.4% | +7.8% | +59.3% | 0.3% |
| Robert Williams III REB over 13.5 (14+) | MEM @ POR | draftkings | 28.00 | 25.97 | 17.59 | 5.7% | 3.3% | 3.9% | +7.8% | +59.2% | 0.1% |
| Ja Morant AST over 11.5 (12+) | MEM @ POR | draftkings | 14.60 | 13.55 | 9.19 | 10.9% | 6.4% | 7.4% | +7.7% | +58.9% | 0.1% |
| Donovan Clingan AST over 3.5 (4+) | MEM @ POR | draftkings | 4.38 | 4.07 | 2.77 | 36.1% | 21.3% | 24.6% | +7.5% | +58.1% | 0.6% |
| Ja Morant PRA over 39.5 (40+) | MEM @ POR | draftkings | 6.41 | 5.97 | 4.08 | 24.5% | 14.6% | 16.8% | +7.4% | +57.3% | 0.3% |
| Robert Williams III PR over 24.5 (25+) | MEM @ POR | draftkings | 23.00 | 21.51 | 14.84 | 6.7% | 4.1% | 4.7% | +6.9% | +55.0% | 0.1% |
| Robert Williams III BLK over 2.5 (3+) | MEM @ POR | draftkings | 6.58 | 6.20 | 4.34 | 23.1% | 14.2% | 16.1% | +6.2% | +51.7% | 0.3% |
| Robert Williams III BLK over 3.5 (4+) | MEM @ POR | draftkings | 15.20 | 14.33 | 10.05 | 10.0% | 6.2% | 7.0% | +6.1% | +51.3% | 0.1% |
| Ja Morant PTS over 29.5 (30+) | MEM @ POR | draftkings | 8.60 | 8.11 | 5.69 | 17.6% | 10.9% | 12.3% | +6.1% | +51.3% | 0.2% |
| Donovan Clingan BLK over 4.5 (5+) | MEM @ POR | draftkings | 9.80 | 9.29 | 6.59 | 15.2% | 9.5% | 10.8% | +5.5% | +48.6% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Robert Williams III PTS over 4.5 (5+) | MEM @ POR | unibet | 1.94 | 1.82 | 1.45 | 69.1% | 51.0% | 54.9% | +6.8% | +34.3% | 1.8% |
| Robert Williams III PR over 14.5 (15+) | MEM @ POR | draftkings | 3.53 | 3.32 | 2.32 | 43.2% | 26.5% | 30.1% | +6.3% | +52.4% | 0.6% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| MEM @ POR | Sun 06 Dec 14:00 | 109.8–114.1 | MEM 38% | 2.64 / 1.61 | POR -4.5 | 223.5 | POR -3.5 covers 53%; o222.5 53% |

### MEM @ POR
Out: Jrue Holiday (POR), Vit Krejci (POR), Damian Lillard (POR), Shaedon Sharpe (POR), Cameron Boozer (MEM), Jerami Grant (MEM), GG Jackson (MEM), Scotty Pippen Jr. (MEM)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Clingan PTS over 12.5 (13+) | MEM @ POR | unibet | 1.92 | 1.88 | 1.74 | 57.6% | 52.0% | 53.2% | +2.1% | +10.5% | 0.6% |
| Deni Avdija PTS under 26.5 | MEM @ POR | draftkings | 1.90 | 1.88 | 1.60 | 62.4% | 50.6% | 53.2% | +1.1% | +18.5% | 0.3% |
| Cedric Coward PTS under 17.5 | MEM @ POR | tab | 1.90 | 1.89 | 1.73 | 57.8% | 51.6% | 53.0% | +0.7% | +9.9% | 0.2% |
| Sidy Cissoko PTS over 8.5 (9+) | MEM @ POR | pointsbetau | 2.05 | 2.04 | 1.75 | 57.3% | 46.7% | 49.0% | +0.5% | +17.4% | 0.1% |

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward | 99% | 30.5<br><sub>26,28,31,29,32</sub> | 17.0<br><sub>14,22,16,24,12</sub> | 17.5 · 17.5<br><sub>o 47% · u 53%</sub> | 7.5<br><sub>10,3,13,3,10</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>1,3,4,4,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>0,2,1,4,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.3 | 0.5 | 2.1 | 27.8 |
| Ty Jerome | 99% | 28.7<br><sub>25,27,27,27,28</sub> | 20.6<br><sub>17,18,11,12,17</sub> | 20.5 · 19.5<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>5,1,3,4,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 4.6<br><sub>7,3,4,4,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>1,2,1,0,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.2 | 2.6 | 28.4 |
| Jaylen Wells | 99% | 26.6<br><sub>27,25,27,27,23</sub> | 10.9<br><sub>19,10,13,5,10</sub> | 9.5 · 9.5<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>6,3,4,4,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>1,2,1,0,2</sub> |  | 1.5<br><sub>3,1,3,1,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.2 | 0.8 | 15.5 |
| Cam Spencer | 99% | 26.3<br><sub>24,28,26,27,28</sub> | 12.6<br><sub>16,16,6,21,10</sub> | 12.5 · 12.5<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>0,6,4,0,7</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 5.5<br><sub>4,4,6,7,5</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>2,2,1,1,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.2 | 1.7 | 21.0 |
| Kris Murray | 96% | 26.1<br><sub>32,29,33,30,30</sub> | 5.7<br><sub>8,6,15,7,3</sub> | 6.5 · 6.5<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>4,6,1,7,7</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>3,2,3,3,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.6<br><sub>0,0,1,1,0</sub> |  | 1.4 | 0.6 | 0.8 | 11.0 |
| Taylor Hendricks | 96% | 21.8<br><sub>25,20,23,23,22</sub> | 9.2<br><sub>5,7,14,13,12</sub> | 8.5 · 7.5<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>0,3,3,6,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.0<br><sub>1,0,0,2,0</sub> |  | 1.0<br><sub>0,1,3,3,2</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.0 | 0.5 | 1.0 | 14.4 |
| Zach Edey | 91% | 18.6<br><sub>9,12,-,-,22</sub> | 8.6<br><sub>7,5,-,-,8</sub> | 8.5 · 8.5<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>4,6,-,-,5</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 0.9<br><sub>2,0,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.5 | 1.0 | 1.2 | 16.2 |
| Javon Small | 98% | 18.0<br><sub>17,17,15,15,16</sub> | 8.2<br><sub>8,19,2,4,4</sub> |  | 2.5<br><sub>2,1,1,5,3</sub> |  | 3.0<br><sub>1,2,2,4,1</sub> |  | 0.9<br><sub>2,3,0,0,1</sub> |  | 0.8 | 0.2 | 1.2 | 13.7 |
| Isaiah Stewart | 99% | 17.7<br><sub>14,-,19,23,18</sub> | 9.1<br><sub>10,-,14,9,6</sub> | 8.5 · 8.5<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>3,-,7,7,5</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 0.8<br><sub>1,-,0,0,0</sub> |  | 0.7<br><sub>2,-,2,1,0</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 0.4 | 0.8 | 1.0 | 13.7 |
| Jahmai Mashack | 72% | 13.8<br><sub>4,-,19,12,16</sub> | 3.4<br><sub>0,-,3,0,5</sub> |  | 1.7<br><sub>0,-,2,3,4</sub> |  | 1.4<br><sub>0,-,2,0,3</sub> |  | 0.2<br><sub>0,-,0,0,1</sub> |  | 0.8 | 0.3 | 0.8 | 6.5 |
| Olivier-Maxence Prosper | 72% | 13.3<br><sub>19,18,7,12,-</sub> | 6.4<br><sub>9,5,0,0,-</sub> |  | 2.5<br><sub>4,3,2,1,-</sub> |  | 0.6<br><sub>2,0,0,2,-</sub> |  | 0.5<br><sub>1,1,0,0,-</sub> |  | 0.6 | 0.2 | 0.7 | 9.6 |
| Lawson Lovering | 72% | 8.5<br><sub>-,20,13,14,3</sub> | 2.4<br><sub>-,2,1,2,2</sub> |  | 1.9<br><sub>-,3,2,3,0</sub> |  | 0.4<br><sub>-,1,0,1,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.6 | 4.7 |
| Quinten Post | 52% | 8.3<br><sub>14,14,-,-,-</sub> | 3.5<br><sub>0,4,-,-,-</sub> |  | 1.8<br><sub>4,5,-,-,-</sub> |  | 0.4<br><sub>0,2,-,-,-</sub> |  | 0.3<br><sub>0,1,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.7 |

</details>

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Toumani Camara | 99% | 34.9<br><sub>31,31,33,38,34</sub> | 13.9<br><sub>8,20,6,26,18</sub> | 13.5 · 13.5<br><sub>o 52% · u 48%</sub> | 5.3<br><sub>4,8,5,4,8</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.1<br><sub>2,2,1,0,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>1,4,0,6,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.3 | 0.7 | 1.6 | 21.2 |
| Deni Avdija | 91% | 34.0<br><sub>36,37,15,35,33</sub> | 24.7<br><sub>33,26,7,20,27</sub> | 26.5 · 26.5<br><sub>o 48% · u 52%</sub> | 7.5<br><sub>12,7,7,15,8</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 6.9<br><sub>7,7,0,7,10</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>5,0,0,0,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.7 | 4.0 | 39.2 |
| Scoot Henderson | 99% | 33.3<br><sub>23,31,34,28,33</sub> | 18.6<br><sub>10,18,20,11,26</sub> | 15.5 · 15.5<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>5,6,5,3,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 3.8<br><sub>1,7,4,2,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>1,2,2,0,4</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.5 | 2.6 | 26.0 |
| Donovan Clingan | 99% | 32.4<br><sub>21,31,36,35,31</sub> | 14.4<br><sub>5,10,11,17,13</sub> | 12.5 · 12.5<br><sub>o 53% · u 47%</sub> | 13.9<br><sub>8,12,13,13,14</sub> | 12.5<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>2,2,2,3,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1<br><sub>0,1,2,0,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.8 | 2.7 | 1.7 | 31.4 |
| Sidy Cissoko | 99% | 32.2<br><sub>30,30,36,25,28</sub> | 9.9<br><sub>16,4,18,4,2</sub> | 8.5 · 8.5<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>4,3,6,3,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.3<br><sub>2,2,0,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4<br><sub>4,0,2,0,0</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.6 | 1.3 | 16.5 |
| Ja Morant | 66% | 30.6<br><sub>-,-,28,29,26</sub> | 21.5<br><sub>-,-,24,12,14</sub> | 19.5 · 19.5<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>-,-,3,4,1</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.4<br><sub>-,-,10,3,4</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>-,-,2,1,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.4 | 3.5 | 32.6 |
| Robert Williams III | 76% | 18.2<br><sub>21,16,-,-,-</sub> | 7.0<br><sub>4,12,-,-,-</sub> | 4.5 · 4.5<br><sub>o 55% · u 45%</sub> | 7.1<br><sub>3,8,-,-,-</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>0,0,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.6 | 1.6 | 0.9 | 15.2 |
| Chris Youngblood | 91% | 15.5<br><sub>-,-,-,-,8</sub> | 6.2<br><sub>-,-,-,-,0</sub> |  | 2.0<br><sub>-,-,-,-,2</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.2 | 0.7 | 9.2 |
| Micah Potter | 72% | 15.0<br><sub>-,13,17,12,16</sub> | 5.9<br><sub>-,11,6,0,3</sub> |  | 4.2<br><sub>-,4,5,4,5</sub> |  | 1.0<br><sub>-,0,2,0,3</sub> |  | 0.7<br><sub>-,2,2,0,0</sub> |  | 0.4 | 0.3 | 0.7 | 11.2 |
| Jayson Kent | 64% | 14.7<br><sub>6,15,-,-,6</sub> | 5.2<br><sub>0,3,-,-,3</sub> |  | 2.2<br><sub>3,2,-,-,2</sub> |  | 0.6<br><sub>0,0,-,-,0</sub> |  | 0.7<br><sub>0,1,-,-,1</sub> |  | 0.6 | 0.1 | 0.6 | 8.0 |
| Branden Carlson | 67% | 11.3<br><sub>-,1,8,9,-</sub> | 3.3<br><sub>-,0,0,4,-</sub> |  | 2.9<br><sub>-,0,2,2,-</sub> |  | 0.5<br><sub>-,0,1,0,-</sub> |  | 0.2<br><sub>-,0,0,0,-</sub> |  | 0.2 | 0.6 | 0.6 | 6.7 |
| John Tonje | 52% | 7.8<br><sub>-,1,-,-,-</sub> | 2.8<br><sub>-,0,-,-,-</sub> |  | 1.7<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.3 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-05/`._
