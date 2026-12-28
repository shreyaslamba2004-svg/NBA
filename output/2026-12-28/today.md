# NBA model · Mon 28 Dec 2026 (US date)

Updated **Mon 28 Dec, 11:28 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-28/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Williams PA over 29.5 (30+) | GSW @ PHX | draftkings | 19.80 | 15.08 | 7.59 | 13.2% | 4.7% | 6.6% | +31.3% | +161.0% | 0.4% |
| Brandon Williams PTS over 24.5 (25+) | GSW @ PHX | draftkings | 17.60 | 13.99 | 7.43 | 13.5% | 5.3% | 7.1% | +25.9% | +136.9% | 0.4% |
| Brandon Williams PR over 29.5 (30+) | GSW @ PHX | draftkings | 20.00 | 16.16 | 8.79 | 11.4% | 4.7% | 6.2% | +23.7% | +127.4% | 0.3% |
| Brandon Williams PR over 24.5 (25+) | GSW @ PHX | draftkings | 9.30 | 7.62 | 4.23 | 23.6% | 10.1% | 13.1% | +22.0% | +119.9% | 0.7% |
| Rudy Gobert AST over 5.5 (6+) | MIN @ DEN | draftkings | 18.00 | 15.43 | 9.18 | 10.9% | 5.2% | 6.5% | +16.6% | +96.0% | 0.2% |
| Brandon Williams AST over 5.5 (6+) | GSW @ PHX | draftkings | 7.80 | 7.02 | 4.55 | 22.0% | 12.0% | 14.2% | +11.1% | +71.4% | 0.4% |
| Brandon Williams AST over 7.5 (8+) | GSW @ PHX | draftkings | 24.00 | 21.69 | 14.15 | 7.1% | 3.9% | 4.6% | +10.7% | +69.7% | 0.1% |
| Miles Bridges PRA over 39.5 (40+) | GSW @ PHX | draftkings | 15.00 | 13.76 | 9.22 | 10.8% | 6.2% | 7.3% | +9.1% | +62.7% | 0.2% |
| Jamal Murray PA over 49.5 (50+) | MIN @ DEN | draftkings | 17.80 | 16.34 | 10.98 | 9.1% | 5.2% | 6.1% | +9.0% | +62.1% | 0.1% |
| Miles Bridges AST over 5.5 (6+) | GSW @ PHX | draftkings | 13.20 | 12.25 | 8.42 | 11.9% | 7.1% | 8.2% | +7.8% | +56.8% | 0.2% |
| Jakob Poeltl AST over 3.5 (4+) | NOP @ TOR | draftkings | 9.90 | 9.21 | 6.35 | 15.7% | 9.4% | 10.9% | +7.6% | +55.9% | 0.2% |
| Devin Booker AST over 9.5 (10+) | GSW @ PHX | draftkings | 18.20 | 16.95 | 11.75 | 8.5% | 5.1% | 5.9% | +7.3% | +54.9% | 0.1% |
| Brandon Williams REB over 5.5 (6+) | GSW @ PHX | draftkings | 12.20 | 11.43 | 8.00 | 12.5% | 7.7% | 8.8% | +6.8% | +52.5% | 0.1% |
| Jamal Murray PRA over 54.5 (55+) | MIN @ DEN | draftkings | 16.40 | 15.38 | 10.84 | 9.2% | 5.7% | 6.5% | +6.5% | +51.3% | 0.1% |
| Ayo Dosunmu AST over 7.5 (8+) | MIN @ DEN | draftkings | 10.00 | 9.41 | 6.65 | 15.0% | 9.3% | 10.6% | +6.3% | +50.5% | 0.2% |
| Miles Bridges PRA over 34.5 (35+) | GSW @ PHX | draftkings | 6.73 | 6.39 | 4.61 | 21.7% | 13.9% | 15.7% | +5.3% | +46.0% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Williams PR over 19.5 (20+) | GSW @ PHX | draftkings | 3.89 | 3.50 | 2.26 | 44.3% | 24.0% | 28.6% | +11.3% | +72.3% | 1.0% |
| Brandon Williams PA over 19.5 (20+) | GSW @ PHX | draftkings | 3.62 | 3.26 | 2.11 | 47.4% | 25.8% | 30.7% | +11.1% | +71.4% | 1.1% |
| Brandon Williams PTS over 14.5 (15+) | GSW @ PHX | draftkings | 2.80 | 2.64 | 1.88 | 53.3% | 33.4% | 37.9% | +6.1% | +49.3% | 0.8% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| NOP @ TOR | Tue 29 Dec 11:30 | 109.0–112.3 | NOP 40% | 2.47 / 1.68 | TOR -3.5 | 221.5 | TOR -4.5 covers 48%; o223.5 45% |
| CLE @ BOS | Tue 29 Dec 12:00 | 108.3–116.8 | CLE 27% | 3.68 / 1.37 | BOS -8.5 | 224.5 | BOS -10.5 covers 44%; o222.5 55% |
| GSW @ PHX | Tue 29 Dec 13:00 | 108.0–112.9 | GSW 36% | 2.76 / 1.57 | PHX -4.5 | 220.5 | PHX -9.5 covers 37%; o218.5 55% |
| MIN @ DEN | Tue 29 Dec 14:30 | 112.4–118.6 | MIN 33% | 3.02 / 1.49 | DEN -6.5 | 231.5 | DEN -5.5 covers 53%; o229.5 53% |

### NOP @ TOR
Out: Scottie Barnes (TOR), Trayce Jackson-Davis (TOR), Tyreke Key (TOR), Kawhi Leonard (TOR), Jaron Pierre Jr. (NOP)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.0–112.3 | NOP 40% | 2.47 / 1.68 | TOR -3.5 | 221.5 | TOR -4.5 covers 48%; o223.5 45% |
| Expected (weighted by chance each plays) | 109.2–112.9 | NOP 40% | 2.52 / 1.66 | TOR -3.5 | 222.5 | TOR -4.5 covers 48%; o223.5 47% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin McCullar Jr. (TOR) | Day-To-Day | 70% | 8.9 | 3.0 | 1.6 | 0.9 | 0.2 | 0.4 | 0.1 | 0.5 | 5.4 | small |
| Jamison Battle (TOR) | Questionable | 55% | 18.9 | 8.8 | 3.3 | 0.8 | 1.4 | 0.4 | 0.1 | 0.6 | 12.8 | small |

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson | 98% | 32.7<br><sub>36,40,29,-,39</sub> | 20.8<br><sub>20,17,8,-,29</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>6,4,3,-,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 3.0<br><sub>3,3,0,-,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.4<br><sub>0,1,0,-,1</sub> |  | 1.1 | 0.9 | 2.5 | 29.1 |
| Jeremiah Fears | 99% | 30.0<br><sub>34,37,36,39,32</sub> | 14.2<br><sub>8,12,16,24,15</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>7,3,3,5,5</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>5,2,5,6,4</sub> | 5.5<br><sub>o 40% · u 60%</sub> | 1.0<br><sub>0,2,0,2,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 1.2 | 0.5 | 2.7 | 22.6 |
| Michael Porter Jr. | 98% | 30.0<br><sub>31,30,31,28,32</sub> | 16.5<br><sub>24,12,11,11,19</sub> | 18.5 · –<br><sub>o 45% · u 55%</sub> | 6.1<br><sub>6,11,10,9,9</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>3,3,4,1,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 2.2<br><sub>4,0,2,1,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.4 | 1.8 | 24.4 |
| Jalen Green | 99% | 25.5<br><sub>34,32,34,35,19</sub> | 12.9<br><sub>23,15,16,19,11</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>5,5,4,0,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.5<br><sub>4,5,5,1,0</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 1.3<br><sub>2,3,2,2,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.3 | 2.0 | 18.5 |
| Saddiq Bey | 99% | 24.6<br><sub>23,17,26,31,25</sub> | 12.2<br><sub>16,8,13,16,17</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>3,2,4,6,8</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>2,0,1,2,2</sub> |  | 1.5<br><sub>2,1,3,2,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.2 | 0.9 | 17.6 |
| Derik Queen | 99% | 18.1<br><sub>16,24,16,25,15</sub> | 8.4<br><sub>4,8,2,7,8</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 5.5<br><sub>5,10,4,6,5</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>2,1,3,3,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.8 | 0.9 | 1.8 | 15.8 |
| Herbert Jones | 99% | 17.6<br><sub>22,9,12,17,19</sub> | 4.6<br><sub>3,0,3,5,3</sub> |  | 1.9<br><sub>0,0,1,2,0</sub> |  | 1.2<br><sub>0,1,2,0,0</sub> |  | 0.5<br><sub>1,0,1,1,0</sub> |  | 0.9 | 0.3 | 0.9 | 7.7 |
| Yves Missi | 99% | 17.1<br><sub>19,19,23,19,17</sub> | 5.0<br><sub>9,9,7,2,6</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 5.7<br><sub>4,9,6,6,6</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.0<br><sub>3,1,0,4,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.2 | 0.8 | 11.6 |
| Bryce McGowens | 91% | 14.9<br><sub>-,23,14,23,18</sub> | 5.5<br><sub>-,13,2,9,0</sub> |  | 1.6<br><sub>-,3,3,1,2</sub> |  | 0.9<br><sub>-,3,1,1,0</sub> |  | 0.4<br><sub>-,1,0,0,0</sub> |  | 0.6 | 0.2 | 0.6 | 8.0 |
| Trendon Watford | 98% | 12.4<br><sub>13,-,20,22,7</sub> | 3.9<br><sub>4,-,12,5,0</sub> |  | 2.4<br><sub>1,-,3,6,0</sub> |  | 1.0<br><sub>0,-,0,3,0</sub> |  | 0.2<br><sub>1,-,2,0,0</sub> |  | 0.4 | 0.3 | 0.8 | 7.3 |
| Bennedict Mathurin | 76% | 11.1<br><sub>-,-,-,-,-</sub> | 4.9<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.8 | 7.4 |
| DeAndre Jordan | 52% | 10.1<br><sub>7,-,-,1,17</sub> | 2.6<br><sub>1,-,-,0,2</sub> |  | 3.9<br><sub>1,-,-,0,7</sub> |  | 0.5<br><sub>1,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.4 | 0.6 | 7.0 |
| Karlo Matkovic | 58% | 9.0<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.4 | 0.5 | 5.4 |
| Terance Mann | 38% | 7.0<br><sub>6,10,-,-,-</sub> | 2.0<br><sub>0,2,-,-,-</sub> |  | 0.9<br><sub>0,1,-,-,-</sub> |  | 0.6<br><sub>0,0,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.5 |

</details>

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett | 99% | 35.1<br><sub>39,36,33,29,38</sub> | 23.2<br><sub>19,16,9,19,28</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 6.3<br><sub>8,9,5,3,9</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 4.6<br><sub>6,4,3,3,5</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.7<br><sub>0,0,1,2,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.4 | 2.8 | 34.1 |
| Immanuel Quickley | 98% | 33.3<br><sub>38,29,35,21,35</sub> | 20.1<br><sub>30,18,40,12,17</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>1,1,3,4,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 7.7<br><sub>6,7,6,4,6</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 2.8<br><sub>4,4,4,2,0</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.1 | 2.4 | 31.9 |
| Ja'Kobe Walter | 99% | 33.2<br><sub>34,32,31,21,37</sub> | 12.8<br><sub>16,17,5,5,5</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>8,3,5,0,1</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>3,2,2,0,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 2.3<br><sub>3,3,1,1,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.3 | 1.1 | 19.2 |
| Collin Murray-Boyles | 91% | 28.8<br><sub>28,31,35,25,27</sub> | 14.2<br><sub>17,20,22,14,12</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 7.1<br><sub>7,8,11,6,9</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>6,6,4,4,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.6<br><sub>1,0,1,1,1</sub> | 0.5<br><sub>o 50% · u 50%</sub> | 1.9 | 1.8 | 1.9 | 24.2 |
| Allen Graves | 99% | 27.0<br><sub>27,30,24,29,29</sub> | 8.4<br><sub>12,4,2,3,9</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 5.9<br><sub>9,6,4,8,7</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.0<br><sub>1,1,0,1,0</sub> |  | 0.8<br><sub>1,0,0,0,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.9 | 0.4 | 0.9 | 15.3 |
| Jakob Poeltl | 98% | 26.6<br><sub>15,-,-,-,24</sub> | 12.4<br><sub>8,-,-,-,5</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 8.2<br><sub>5,-,-,-,9</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>0,-,-,-,0</sub> |  | 0.0<br><sub>0,-,-,-,0</sub> |  | 0.9 | 1.3 | 1.5 | 22.7 |
| Jamal Shead | 99% | 24.2<br><sub>31,27,33,23,17</sub> | 8.5<br><sub>4,11,8,14,0</sub> | 6.5 · –<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>1,0,5,2,2</sub> |  | 5.8<br><sub>8,5,4,4,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 0.9<br><sub>0,1,0,1,0</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.2 | 1.7 | 16.3 |
| Alijah Martin | 96% | 15.8<br><sub>17,15,16,22,15</sub> | 5.7<br><sub>9,6,3,11,0</sub> |  | 2.5<br><sub>3,5,4,3,1</sub> |  | 0.9<br><sub>1,1,0,1,1</sub> |  | 0.6<br><sub>1,1,1,2,0</sub> |  | 0.6 | 0.2 | 0.9 | 9.2 |
| Malachi Smith | 88% | 13.5<br><sub>8,6,4,15,11</sub> | 4.6<br><sub>0,0,0,3,4</sub> |  | 1.9<br><sub>1,0,0,2,0</sub> |  | 1.5<br><sub>0,0,0,4,1</sub> |  | 0.4<br><sub>0,0,0,1,0</sub> |  | 0.6 | 0.2 | 0.5 | 8.0 |
| Nate Bittle | 84% | 10.9<br><sub>-,12,4,25,7</sub> | 4.3<br><sub>-,6,2,20,4</sub> |  | 2.2<br><sub>-,4,3,2,2</sub> |  | 0.6<br><sub>-,1,0,1,0</sub> |  | 0.5<br><sub>-,0,0,6,0</sub> |  | 0.3 | 0.8 | 0.6 | 7.1 |
| Kyle Anderson | 52% | 9.7<br><sub>3,-,-,12,-</sub> | 2.7<br><sub>0,-,-,0,-</sub> |  | 1.9<br><sub>0,-,-,1,-</sub> |  | 1.6<br><sub>0,-,-,2,-</sub> |  | 0.0<br><sub>0,-,-,0,-</sub> |  | 0.4 | 0.3 | 0.5 | 6.1 |
| Jaden Bradley | 52% | 6.9<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 4.3 |

</details>


### CLE @ BOS
Out: Nae'Qwan Tomlin (CLE), Jaylon Tyson (CLE)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 108.3–116.8 | CLE 27% | 3.68 / 1.37 | BOS -8.5 | 224.5 | BOS -10.5 covers 44%; o222.5 55% |
| Expected (weighted by chance each plays) | 107.9–117.2 | CLE 25% | 3.94 / 1.34 | BOS -9.5 | 224.5 | BOS -10.5 covers 46%; o222.5 55% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Amari Williams (BOS) | Questionable | 55% | 5.4 | 1.7 | 1.6 | 0.4 | 0.0 | 0.2 | 0.3 | 0.4 | 3.6 | small |
| Dillon Mitchell (BOS) | Questionable | 55% | 6.1 | 5.3 | 1.4 | 0.3 | 0.1 | 0.1 | 0.3 | 0.4 | 7.0 | small |

<details><summary>CLE players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell | 99% | 35.1<br><sub>34,35,37,35,34</sub> | 23.7<br><sub>18,26,28,18,21</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>3,3,2,4,2</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 4.9<br><sub>7,3,4,7,6</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>3,2,5,2,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.4 | 0.3 | 2.8 | 32.9 |
| James Harden | 99% | 35.0<br><sub>33,36,34,35,36</sub> | 18.7<br><sub>26,13,22,17,26</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>4,7,4,2,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 6.8<br><sub>7,7,8,7,11</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>4,3,2,3,5</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.5 | 3.3 | 29.9 |
| Evan Mobley | 99% | 33.2<br><sub>35,29,36,36,33</sub> | 15.0<br><sub>24,12,13,22,14</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 7.7<br><sub>12,6,9,12,10</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 3.3<br><sub>2,4,1,3,4</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.5<br><sub>3,0,2,4,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.9 | 1.8 | 26.0 |
| Jarrett Allen | 98% | 28.1<br><sub>28,28,27,32,26</sub> | 11.4<br><sub>14,12,11,11,19</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 7.4<br><sub>7,7,5,11,11</sub> | 8.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>3,2,0,5,2</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.9 | 1.2 | 20.4 |
| Sam Merrill | 99% | 26.5<br><sub>30,32,22,34,30</sub> | 8.6<br><sub>12,6,6,26,8</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>3,3,3,2,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>2,5,4,2,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.6<br><sub>4,2,2,8,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.2 | 0.8 | 13.1 |
| Peyton Watson | 98% | 25.4<br><sub>18,30,26,-,25</sub> | 10.6<br><sub>7,17,16,-,13</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>4,3,3,-,5</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>1,0,1,-,2</sub> |  | 1.2<br><sub>1,2,0,-,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.7 | 0.9 | 1.4 | 16.0 |
| Meleek Thomas | 99% | 18.8<br><sub>18,23,20,18,20</sub> | 7.7<br><sub>8,16,5,5,5</sub> | 8.5 · –<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>2,3,2,4,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.3<br><sub>0,2,0,3,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.2<br><sub>2,3,1,1,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.1 | 0.9 | 11.2 |
| Craig Porter Jr. | 80% | 14.3<br><sub>17,14,26,29,20</sub> | 3.5<br><sub>11,2,6,0,8</sub> |  | 2.6<br><sub>3,2,7,8,3</sub> |  | 2.3<br><sub>3,2,8,3,3</sub> |  | 0.2<br><sub>1,0,1,0,2</sub> |  | 0.5 | 0.4 | 0.8 | 8.4 |
| Thomas Bryant | 84% | 13.5<br><sub>15,13,12,17,15</sub> | 6.1<br><sub>5,5,12,8,11</sub> |  | 3.3<br><sub>2,2,3,2,6</sub> |  | 0.6<br><sub>2,0,2,0,0</sub> |  | 0.8<br><sub>1,0,4,2,2</sub> |  | 0.3 | 0.3 | 0.5 | 10.0 |
| Tyrese Proctor | 52% | 8.5<br><sub>3,-,-,-,-</sub> | 3.0<br><sub>0,-,-,-,-</sub> |  | 1.0<br><sub>2,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.8 |
| Mario Hezonja | 38% | 8.4<br><sub>3,-,-,-,-</sub> | 3.4<br><sub>3,-,-,-,-</sub> |  | 2.1<br><sub>0,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 6.1 |
| Norchad Omier | 63% | 7.1<br><sub>3,-,-,3,-</sub> | 2.1<br><sub>2,-,-,0,-</sub> |  | 2.1<br><sub>0,-,-,2,-</sub> |  | 0.6<br><sub>1,-,-,0,-</sub> |  | 0.1<br><sub>0,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.8 |
| Zack Austin | 76% | 6.4<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.1 |
| Ernest Udeh Jr. | 58% | 6.1<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 1.5 | 0.2 | 2.1 | 3.4 |
| Khalifa Diop | 48% | 5.7<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.5 | 3.9 |

</details>

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 34.6<br><sub>40,30,36,41,30</sub> | 27.2<br><sub>36,35,35,26,30</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 8.1<br><sub>7,6,9,6,4</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 7.1<br><sub>6,11,4,4,9</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>4,7,4,2,5</sub> | 3.5<br><sub>o 42% · u 57%</sub> | 1.2 | 0.5 | 3.1 | 42.5 |
| Derrick White | 98% | 30.2<br><sub>-,27,36,38,23</sub> | 14.2<br><sub>-,11,16,15,20</sub> | 15.5 · –<br><sub>o 45% · u 55%</sub> | 3.7<br><sub>-,6,5,9,6</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>-,5,7,6,2</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>-,3,3,1,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.8 | 1.2 | 23.1 |
| Paul George | 88% | 29.7<br><sub>-,22,32,43,25</sub> | 17.9<br><sub>-,23,30,21,6</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>-,1,4,3,3</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>-,1,2,1,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>-,5,6,3,2</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.5 | 0.3 | 1.9 | 25.8 |
| Payton Pritchard | 91% | 27.1<br><sub>-,31,31,30,27</sub> | 13.7<br><sub>-,16,12,11,19</sub> | 14.5 · –<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>-,2,2,4,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 4.3<br><sub>-,6,4,2,6</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>-,2,2,1,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.7 | 0.1 | 1.1 | 21.0 |
| Neemias Queta | 99% | 23.3<br><sub>28,12,-,27,28</sub> | 11.2<br><sub>18,2,-,17,15</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 8.1<br><sub>11,5,-,16,9</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>6,3,-,2,3</sub> |  | 0.5<br><sub>0,0,-,3,1</sub> |  | 0.6 | 1.0 | 1.3 | 21.5 |
| Baylor Scheierman | 88% | 19.1<br><sub>30,-,18,28,16</sub> | 7.5<br><sub>14,-,2,6,13</sub> | 5.5 · –<br><sub>o 56% · u 44%</sub> | 4.3<br><sub>7,-,9,4,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.7<br><sub>2,-,1,1,1</sub> |  | 1.2<br><sub>2,-,0,2,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.1 | 0.7 | 13.4 |
| Mitchell Robinson | 99% | 17.6<br><sub>20,18,26,24,14</sub> | 5.1<br><sub>9,4,12,4,0</sub> | 4.5 · –<br><sub>o 51% · u 49%</sub> | 6.4<br><sub>5,7,11,11,6</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 0.7<br><sub>2,0,4,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.0 | 0.7 | 12.2 |
| Sam Hauser | 99% | 17.1<br><sub>34,24,13,16,15</sub> | 6.4<br><sub>13,14,3,0,3</sub> |  | 2.3<br><sub>4,3,0,2,1</sub> |  | 1.1<br><sub>1,1,4,2,0</sub> |  | 1.2<br><sub>3,3,1,0,1</sub> |  | 0.4 | 0.2 | 0.4 | 9.8 |
| Jordan Walsh | 96% | 14.5<br><sub>25,17,19,15,19</sub> | 5.5<br><sub>12,8,2,7,10</sub> |  | 3.0<br><sub>4,1,4,6,7</sub> |  | 0.7<br><sub>0,1,1,2,1</sub> |  | 0.7<br><sub>2,2,0,1,2</sub> |  | 0.5 | 0.3 | 0.4 | 9.2 |
| Hugo Gonzalez | 93% | 11.1<br><sub>11,29,9,4,12</sub> | 3.7<br><sub>0,15,0,0,3</sub> |  | 2.3<br><sub>2,3,5,0,0</sub> |  | 0.6<br><sub>0,2,0,0,0</sub> |  | 0.3<br><sub>0,2,0,0,1</sub> |  | 0.4 | 0.3 | 0.4 | 6.6 |
| Luka Garza | 66% | 11.1<br><sub>-,18,20,-,7</sub> | 5.4<br><sub>-,10,6,-,10</sub> |  | 2.5<br><sub>-,5,3,-,5</sub> |  | 1.0<br><sub>-,5,0,-,1</sub> |  | 0.6<br><sub>-,2,2,-,1</sub> |  | 0.3 | 0.3 | 0.4 | 9.0 |
| Mike Conley | 52% | 9.3<br><sub>28,-,-,-,7</sub> | 3.3<br><sub>12,-,-,-,0</sub> |  | 1.1<br><sub>4,-,-,-,1</sub> |  | 1.9<br><sub>8,-,-,-,2</sub> |  | 0.4<br><sub>0,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.4 | 6.3 |
| Ron Harper Jr. | 63% | 7.7<br><sub>17,12,-,-,7</sub> | 3.1<br><sub>5,6,-,-,0</sub> |  | 0.9<br><sub>1,1,-,-,1</sub> |  | 0.5<br><sub>2,0,-,-,1</sub> |  | 0.3<br><sub>1,2,-,-,0</sub> |  | 0.3 | 0.1 | 0.2 | 4.5 |
| Devin Carter | 63% | 6.9<br><sub>6,-,-,-,-</sub> | 3.0<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>2,-,-,-,-</sub> |  | 1.0<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 5.5 |
| Chris Cenac Jr. | 38% | 6.0<br><sub>-,-,-,-,5</sub> | 2.4<br><sub>-,-,-,-,2</sub> |  | 1.8<br><sub>-,-,-,-,2</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.1 | 0.4 | 4.6 |

</details>


### GSW @ PHX
Out: Dillon Brooks (PHX), Mark Williams (PHX), Jimmy Butler III (GSW), Stephen Curry (GSW), Draymond Green (GSW), Al Horford (GSW), De'Anthony Melton (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Williams REB over 2.5 (3+) | GSW @ PHX | draftkings | 2.08 | 2.08 | 1.69 | 59.0% | 44.9% | 48.1% | +0.1% | +22.7% | 0.0% |
| Brandin Podziemski PRA over 26.5 (27+) | GSW @ PHX | draftkings | 1.85 | 1.85 | 1.54 | 65.0% | 51.0% | 54.1% | +0.0% | +20.0% | 0.0% |

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 99% | 35.2<br><sub>37,34,33,37,34</sub> | 20.2<br><sub>14,15,29,24,16</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 5.3<br><sub>6,5,4,5,5</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 5.4<br><sub>4,3,11,1,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.8<br><sub>2,3,7,5,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.2 | 2.4 | 30.9 |
| Yaxel Lendeborg | 99% | 34.1<br><sub>29,34,33,34,36</sub> | 18.9<br><sub>6,26,13,9,15</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 7.0<br><sub>2,6,4,10,7</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 5.7<br><sub>6,4,6,8,8</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>0,2,1,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.6 | 3.2 | 31.6 |
| Gui Santos | 99% | 29.3<br><sub>27,24,27,23,30</sub> | 12.9<br><sub>12,2,18,2,17</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 4.8<br><sub>4,5,3,1,6</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>2,3,3,2,3</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.3<br><sub>0,0,4,0,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.4 | 2.1 | 21.3 |
| Brandon Williams | 98% | 25.3<br><sub>18,19,16,16,20</sub> | 16.1<br><sub>12,11,4,17,9</sub> | 11.5 · –<br><sub>o 55% · u 45%</sub> | 3.2<br><sub>0,3,1,1,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>2,2,3,2,3</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.1<br><sub>0,0,0,2,0</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.4 | 2.2 | 23.2 |
| Will Richard | 88% | 23.8<br><sub>13,16,25,11,14</sub> | 7.3<br><sub>12,3,15,0,0</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 3.1<br><sub>1,6,2,0,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>1,0,1,0,2</sub> |  | 0.9<br><sub>4,1,1,0,0</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 1.1 | 0.2 | 1.1 | 12.0 |
| Georges Niang | 99% | 23.2<br><sub>14,17,15,16,12</sub> | 9.0<br><sub>2,2,11,5,7</sub> |  | 3.1<br><sub>1,1,2,4,0</sub> |  | 1.9<br><sub>3,3,3,2,2</sub> |  | 1.4<br><sub>0,0,1,1,1</sub> |  | 0.5 | 0.2 | 1.4 | 14.1 |
| Charles Bassey | 99% | 22.6<br><sub>24,29,30,16,5</sub> | 10.9<br><sub>8,13,13,12,2</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 8.1<br><sub>4,13,13,5,2</sub> | 9.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>4,3,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 1.6 | 20.5 |
| Gary Payton II | 98% | 21.9<br><sub>24,19,13,13,14</sub> | 8.9<br><sub>18,11,4,4,4</sub> |  | 4.3<br><sub>3,7,3,5,5</sub> |  | 2.0<br><sub>3,5,1,1,1</sub> |  | 0.7<br><sub>2,1,0,0,0</sub> |  | 1.3 | 0.3 | 1.1 | 15.2 |
| LJ Cryer | 47% | 17.9<br><sub>-,-,15,-,-</sub> | 8.4<br><sub>-,-,5,-,-</sub> |  | 1.7<br><sub>-,-,2,-,-</sub> |  | 1.7<br><sub>-,-,1,-,-</sub> |  | 1.5<br><sub>-,-,1,-,-</sub> |  | 0.5 | 0.1 | 0.9 | 11.8 |
| Graham Ike | 58% | 15.9<br><sub>-,-,18,-,-</sub> | 5.7<br><sub>-,-,4,-,-</sub> |  | 3.3<br><sub>-,-,2,-,-</sub> |  | 2.0<br><sub>-,-,4,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.6 | 0.5 | 0.8 | 10.9 |
| Malevy Leons | 38% | 14.3<br><sub>-,-,14,-,-</sub> | 3.9<br><sub>-,-,2,-,-</sub> |  | 2.7<br><sub>-,-,3,-,-</sub> |  | 0.9<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.6 | 0.6 | 0.7 | 7.6 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 35.9<br><sub>36,39,37,28,38</sub> | 28.1<br><sub>34,35,40,26,31</sub> | 29.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>7,9,4,2,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 5.7<br><sub>6,5,7,1,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.4<br><sub>6,1,3,2,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.2 | 3.0 | 37.5 |
| Miles Bridges | 99% | 32.8<br><sub>34,38,38,27,38</sub> | 18.3<br><sub>26,19,23,8,16</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 6.4<br><sub>5,6,4,4,5</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 3.2<br><sub>2,1,1,0,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>3,2,3,0,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.9 | 0.4 | 1.4 | 28.0 |
| Collin Gillespie | 99% | 26.8<br><sub>-,-,-,-,27</sub> | 12.0<br><sub>-,-,-,-,14</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>-,-,-,-,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 4.2<br><sub>-,-,-,-,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>-,-,-,-,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.1 | 1.5 | 19.7 |
| Dejounte Murray | 99% | 25.6<br><sub>27,32,31,17,22</sub> | 12.7<br><sub>9,15,18,3,9</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>4,3,5,2,0</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 4.3<br><sub>3,5,5,3,1</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.1<br><sub>1,1,0,1,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.3 | 0.2 | 2.4 | 20.9 |
| Oso Ighodaro | 99% | 24.5<br><sub>16,25,23,27,29</sub> | 6.6<br><sub>2,6,4,4,4</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>3,7,9,4,1</sub> |  | 3.0<br><sub>0,2,3,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.4 | 14.9 |
| Jordan Goodwin | 99% | 22.3<br><sub>24,20,24,24,26</sub> | 8.8<br><sub>6,12,9,6,16</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>3,2,6,3,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>1,2,2,2,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4<br><sub>0,4,2,2,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.3 | 0.2 | 0.8 | 15.5 |
| Ryan Dunn | 99% | 19.8<br><sub>24,20,18,21,23</sub> | 5.3<br><sub>5,2,4,6,7</sub> | 4.5 · –<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>7,6,1,5,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>1,2,0,0,2</sub> |  | 0.5<br><sub>1,0,0,0,1</sub> |  | 0.8 | 0.4 | 0.7 | 11.0 |
| Khaman Maluach | 99% | 19.8<br><sub>31,22,23,17,18</sub> | 7.4<br><sub>14,4,2,4,10</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 6.3<br><sub>12,6,7,4,6</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 0.7<br><sub>1,1,1,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.1 | 1.1 | 14.5 |
| Luke Kennard | 99% | 15.9<br><sub>-,14,18,13,15</sub> | 6.1<br><sub>-,2,12,0,2</sub> |  | 1.8<br><sub>-,2,2,1,2</sub> |  | 1.4<br><sub>-,0,2,1,0</sub> |  | 0.8<br><sub>-,0,2,0,0</sub> |  | 0.5 | 0.1 | 0.6 | 9.2 |
| Jamaree Bouyea | 67% | 9.9<br><sub>21,16,15,31,-</sub> | 4.0<br><sub>10,5,6,11,-</sub> |  | 1.2<br><sub>1,0,1,4,-</sub> |  | 1.5<br><sub>5,0,4,2,-</sub> |  | 0.2<br><sub>1,1,0,1,-</sub> |  | 0.5 | 0.2 | 0.6 | 6.7 |
| Rasheer Fleming | 91% | 9.0<br><sub>18,14,13,22,4</sub> | 3.2<br><sub>7,5,1,7,0</sub> |  | 1.7<br><sub>4,4,5,5,1</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.3<br><sub>1,1,0,1,0</sub> |  | 0.3 | 0.2 | 0.4 | 5.2 |
| Pat Spencer | 52% | 6.4<br><sub>-,-,-,9,-</sub> | 2.7<br><sub>-,-,-,7,-</sub> |  | 0.9<br><sub>-,-,-,1,-</sub> |  | 1.1<br><sub>-,-,-,1,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.8 |
| Drew Timme | 80% | 6.1<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.1 |
| Duop Reath | 48% | 5.7<br><sub>-,-,-,4,-</sub> | 2.6<br><sub>-,-,-,0,-</sub> |  | 1.2<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.1 |

</details>


### MIN @ DEN
Out: Trevon Brazile (DEN), DeMar DeRozan (DEN), Rui Hachimura (DEN), Spencer Jones (DEN), Joan Beringer (MIN), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN), Bones Hyland (MIN), Terrence Shannon Jr. (MIN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.4–118.6 | MIN 33% | 3.02 / 1.49 | DEN -6.5 | 231.5 | DEN -5.5 covers 53%; o229.5 53% |
| Expected (weighted by chance each plays) | 113.6–118.0 | MIN 38% | 2.65 / 1.61 | DEN -4.5 | 231.5 | DEN -5.5 covers 48%; o229.5 55% |
| if Jonathan Kuminga plays | 114.4–117.8 | MIN 40% | 2.49 / 1.67 | DEN -3.5 | 232.5 | DEN -5.5 covers 45%; o229.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jonathan Kuminga (MIN) | Day-To-Day | 70% | 34.6 | 17.8 | 6.1 | 2.9 | 1.6 | 1.0 | 0.6 | 2.3 | 26.7 | full tables below |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels | 96% | 37.2<br><sub>39,39,32,36,36</sub> | 22.4<br><sub>15,24,13,9,22</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 6.5<br><sub>5,8,4,6,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 4.1<br><sub>4,4,0,2,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>1,2,1,0,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.9 | 2.5 | 33.0 |
| Ayo Dosunmu | 99% | 37.2<br><sub>42,39,24,36,35</sub> | 22.6<br><sub>28,16,7,14,18</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>10,4,2,2,7</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>3,4,1,6,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>1,2,1,0,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.5 | 2.7 | 32.4 |
| LaMelo Ball | 99% | 35.6<br><sub>39,32,35,31,35</sub> | 24.6<br><sub>22,28,39,11,21</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>5,3,4,5,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 8.7<br><sub>17,8,7,8,4</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>5,2,6,1,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.4 | 0.3 | 3.7 | 38.5 |
| Rudy Gobert | 96% | 34.3<br><sub>18,40,36,40,33</sub> | 12.8<br><sub>5,13,13,23,10</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 11.7<br><sub>5,10,14,18,13</sub> | 10.5<br><sub>o 54% · u 46%</sub> | 3.3<br><sub>3,1,6,3,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.1 | 1.6 | 27.7 |
| Trey Lyles | 99% | 31.3<br><sub>26,17,22,20,27</sub> | 12.8<br><sub>21,2,7,8,9</sub> |  | 6.8<br><sub>7,4,5,3,6</sub> |  | 2.2<br><sub>2,4,1,0,3</sub> |  | 1.9<br><sub>4,0,1,2,1</sub> |  | 0.8 | 0.5 | 1.1 | 21.8 |
| Zyon Pullin | 96% | 26.3<br><sub>18,3,19,5,24</sub> | 10.5<br><sub>2,0,7,0,9</sub> |  | 3.2<br><sub>2,0,1,2,1</sub> |  | 4.0<br><sub>2,1,4,3,1</sub> |  | 0.4<br><sub>0,0,0,0,1</sub> |  | 0.9 | 0.2 | 1.2 | 17.7 |
| Johni Broome | 80% | 13.0<br><sub>5,3,2,-,10</sub> | 3.8<br><sub>2,0,0,-,2</sub> |  | 4.0<br><sub>3,1,1,-,4</sub> |  | 0.7<br><sub>0,0,0,-,2</sub> |  | 0.2<br><sub>0,0,0,-,0</sub> |  | 0.5 | 0.6 | 0.5 | 8.4 |
| Cody Williams | 30% | 11.8<br><sub>-,-,-,-,-</sub> | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.4 | 3.2 |
| Isaiah Evans | 25% | 11.1<br><sub>-,-,-,-,-</sub> | 10.7<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.3 | 13.5 |
| Rocco Zikarsky | 43% | 10.2<br><sub>-,-,-,3,-</sub> | 3.2<br><sub>-,-,-,0,-</sub> |  | 3.1<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.9 | 0.4 | 6.8 |

</details>

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 36.6<br><sub>39,39,26,30,37</sub> | 27.5<br><sub>33,29,15,39,27</sub> | 26.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>5,7,3,7,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.8<br><sub>10,10,5,7,7</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>4,3,1,8,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.8 | 2.5 | 37.8 |
| Nikola Jokic | 99% | 36.4<br><sub>39,37,29,30,36</sub> | 25.6<br><sub>29,18,13,14,22</sub> | 24.5 · –<br><sub>o 49% · u 51%</sub> | 11.1<br><sub>11,4,8,6,14</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 9.3<br><sub>9,7,12,10,14</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>2,1,1,2,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.5 | 1.0 | 3.5 | 46.0 |
| Christian Braun | 99% | 31.6<br><sub>33,33,19,18,30</sub> | 11.4<br><sub>6,9,4,9,13</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>3,5,4,2,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.2<br><sub>3,4,1,2,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.1<br><sub>0,2,0,1,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.4 | 1.0 | 18.0 |
| Cameron Johnson | 99% | 29.5<br><sub>27,29,20,20,32</sub> | 12.8<br><sub>8,14,12,11,15</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>3,5,3,5,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>1,0,1,4,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.7<br><sub>2,2,2,1,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.4 | 1.0 | 18.6 |
| Derrick Jones Jr. | 99% | 28.7<br><sub>-,21,18,23,33</sub> | 10.6<br><sub>-,12,9,12,10</sub> |  | 4.9<br><sub>-,3,11,4,8</sub> |  | 1.0<br><sub>-,1,0,1,0</sub> |  | 1.0<br><sub>-,2,1,1,1</sub> |  | 1.1 | 1.0 | 1.0 | 16.5 |
| Kris Dunn | 99% | 21.7<br><sub>-,16,20,20,26</sub> | 5.0<br><sub>-,5,4,11,0</sub> |  | 3.0<br><sub>-,1,3,2,1</sub> |  | 2.9<br><sub>-,2,7,5,3</sub> |  | 0.5<br><sub>-,1,1,3,0</sub> |  | 1.7 | 0.3 | 0.9 | 10.9 |
| Julian Strawther | 96% | 20.3<br><sub>22,9,17,21,25</sub> | 10.9<br><sub>10,0,13,15,19</sub> |  | 2.8<br><sub>1,2,3,6,3</sub> |  | 1.5<br><sub>2,1,1,2,2</sub> |  | 1.3<br><sub>2,0,1,3,2</sub> |  | 0.6 | 0.2 | 1.1 | 15.2 |
| Marvin Bagley III | 99% | 14.5<br><sub>20,11,19,14,12</sub> | 6.5<br><sub>6,6,13,2,6</sub> |  | 3.8<br><sub>5,2,6,3,3</sub> |  | 0.6<br><sub>0,0,1,1,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.6 | 11.0 |
| Bryce Hopkins | 58% | 11.8<br><sub>-,-,-,-,9</sub> | 3.9<br><sub>-,-,-,-,4</sub> |  | 2.1<br><sub>-,-,-,-,5</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 6.3 |
| Ryan Nembhard | 64% | 9.1<br><sub>9,-,9,5,-</sub> | 3.2<br><sub>0,-,2,1,-</sub> |  | 1.0<br><sub>2,-,0,1,-</sub> |  | 1.6<br><sub>2,-,4,0,-</sub> |  | 0.1<br><sub>0,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.8 |
| Cam Whitmore | 58% | 8.8<br><sub>-,-,-,-,-</sub> | 4.4<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 6.3 |
| Tyus Jones | 52% | 7.8<br><sub>-,-,5,3,-</sub> | 2.0<br><sub>-,-,0,1,-</sub> |  | 0.8<br><sub>-,-,2,0,-</sub> |  | 1.2<br><sub>-,-,1,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.0 |
| Alpha Diallo | 52% | 7.3<br><sub>-,-,9,5,-</sub> | 2.6<br><sub>-,-,3,3,-</sub> |  | 1.2<br><sub>-,-,2,1,-</sub> |  | 0.5<br><sub>-,-,0,1,-</sub> |  | 0.2<br><sub>-,-,1,1,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.3 |
| DaRon Holmes II | 52% | 6.3<br><sub>-,-,-,4,-</sub> | 2.7<br><sub>-,-,-,2,-</sub> |  | 1.2<br><sub>-,-,-,2,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.1 | 0.1 | 0.3 | 4.2 |

</details>

<details><summary>if Jonathan Kuminga plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray (DEN) | 99% | 36.7<br><sub>39,39,26,30,37</sub> | 27.5<br><sub>33,29,15,39,27</sub> | 26.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>5,7,3,7,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.8<br><sub>10,10,5,7,7</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>4,3,1,8,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.8 | 2.5 | 37.9 |
| Nikola Jokic (DEN) | 99% | 36.3<br><sub>39,37,29,30,36</sub> | 25.4<br><sub>29,18,13,14,22</sub> | 24.5 · –<br><sub>o 49% · u 51%</sub> | 11.0<br><sub>11,4,8,6,14</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 9.3<br><sub>9,7,12,10,14</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>2,1,1,2,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.5 | 1.0 | 3.5 | 45.7 |
| Christian Braun (DEN) | 99% | 31.6<br><sub>33,33,19,18,30</sub> | 11.4<br><sub>6,9,4,9,13</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>3,5,4,2,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.2<br><sub>3,4,1,2,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.1<br><sub>0,2,0,1,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.4 | 1.0 | 17.9 |
| Cameron Johnson (DEN) | 99% | 29.6<br><sub>27,29,20,20,32</sub> | 12.8<br><sub>8,14,12,11,15</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>3,5,3,5,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>1,0,1,4,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.7<br><sub>2,2,2,1,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.4 | 1.0 | 18.7 |
| Derrick Jones Jr. (DEN) | 99% | 28.7<br><sub>-,21,18,23,33</sub> | 10.5<br><sub>-,12,9,12,10</sub> |  | 5.0<br><sub>-,3,11,4,8</sub> |  | 1.0<br><sub>-,1,0,1,0</sub> |  | 1.0<br><sub>-,2,1,1,1</sub> |  | 1.1 | 1.0 | 1.0 | 16.5 |
| Kris Dunn (DEN) | 99% | 21.7<br><sub>-,16,20,20,26</sub> | 5.0<br><sub>-,5,4,11,0</sub> |  | 3.0<br><sub>-,1,3,2,1</sub> |  | 2.9<br><sub>-,2,7,5,3</sub> |  | 0.5<br><sub>-,1,1,3,0</sub> |  | 1.7 | 0.3 | 0.9 | 10.9 |
| Julian Strawther (DEN) | 96% | 20.3<br><sub>22,9,17,21,25</sub> | 10.8<br><sub>10,0,13,15,19</sub> |  | 2.8<br><sub>1,2,3,6,3</sub> |  | 1.5<br><sub>2,1,1,2,2</sub> |  | 1.3<br><sub>2,0,1,3,2</sub> |  | 0.6 | 0.2 | 1.1 | 15.2 |
| Marvin Bagley III (DEN) | 99% | 14.5<br><sub>20,11,19,14,12</sub> | 6.5<br><sub>6,6,13,2,6</sub> |  | 3.8<br><sub>5,2,6,3,3</sub> |  | 0.6<br><sub>0,0,1,1,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.6 | 10.9 |
| Bryce Hopkins (DEN) | 58% | 11.9<br><sub>-,-,-,-,9</sub> | 3.9<br><sub>-,-,-,-,4</sub> |  | 2.1<br><sub>-,-,-,-,5</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.2 | 0.6 | 6.4 |
| Ryan Nembhard (DEN) | 64% | 9.2<br><sub>9,-,9,5,-</sub> | 3.2<br><sub>0,-,2,1,-</sub> |  | 1.0<br><sub>2,-,0,1,-</sub> |  | 1.6<br><sub>2,-,4,0,-</sub> |  | 0.1<br><sub>0,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.8 |
| Cam Whitmore (DEN) | 58% | 8.8<br><sub>-,-,-,-,-</sub> | 4.4<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 6.3 |
| Tyus Jones (DEN) | 52% | 7.8<br><sub>-,-,5,3,-</sub> | 2.1<br><sub>-,-,0,1,-</sub> |  | 0.8<br><sub>-,-,2,0,-</sub> |  | 1.1<br><sub>-,-,1,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.0 |
| Alpha Diallo (DEN) | 52% | 7.2<br><sub>-,-,9,5,-</sub> | 2.6<br><sub>-,-,3,3,-</sub> |  | 1.2<br><sub>-,-,2,1,-</sub> |  | 0.5<br><sub>-,-,0,1,-</sub> |  | 0.1<br><sub>-,-,1,1,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.2 |
| DaRon Holmes II (DEN) | 52% | 6.3<br><sub>-,-,-,4,-</sub> | 2.7<br><sub>-,-,-,2,-</sub> |  | 1.2<br><sub>-,-,-,2,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.1 | 0.1 | 0.3 | 4.2 |
| Jaden McDaniels (MIN) | 96% | 36.3<br><sub>39,39,32,36,36</sub> | 19.4<br><sub>15,24,13,9,22</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 6.4<br><sub>5,8,4,6,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 3.8<br><sub>4,4,0,2,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>1,2,1,0,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.9 | 2.1 | 29.5 |
| Ayo Dosunmu (MIN) | 99% | 36.2<br><sub>42,39,24,36,35</sub> | 20.3<br><sub>28,16,7,14,18</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>10,4,2,2,7</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>3,4,1,6,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>1,2,1,0,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.4 | 2.3 | 29.8 |
| LaMelo Ball (MIN) | 99% | 34.7<br><sub>39,32,35,31,35</sub> | 22.7<br><sub>22,28,39,11,21</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>5,3,4,5,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 8.2<br><sub>17,8,7,8,4</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>5,2,6,1,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.4 | 0.3 | 3.4 | 36.0 |
| Jonathan Kuminga (MIN) | 100% | 34.6<br><sub>34,37,29,37,-</sub> | 17.8<br><sub>18,20,7,23,-</sub> |  | 6.1<br><sub>5,7,6,8,-</sub> |  | 2.9<br><sub>2,1,3,2,-</sub> |  | 1.6<br><sub>3,3,0,2,-</sub> |  | 1.0 | 0.6 | 2.3 | 26.7 |
| Rudy Gobert (MIN) | 96% | 33.7<br><sub>18,40,36,40,33</sub> | 11.9<br><sub>5,13,13,23,10</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 11.3<br><sub>5,10,14,18,13</sub> | 10.5<br><sub>o 54% · u 46%</sub> | 3.0<br><sub>3,1,6,3,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.1 | 1.4 | 26.3 |
| Trey Lyles (MIN) | 99% | 25.9<br><sub>26,17,22,20,27</sub> | 9.9<br><sub>21,2,7,8,9</sub> |  | 5.7<br><sub>7,4,5,3,6</sub> |  | 1.7<br><sub>2,4,1,0,3</sub> |  | 1.4<br><sub>4,0,1,2,1</sub> |  | 0.7 | 0.4 | 0.8 | 17.2 |
| Zyon Pullin (MIN) | 96% | 21.8<br><sub>18,3,19,5,24</sub> | 8.4<br><sub>2,0,7,0,9</sub> |  | 2.6<br><sub>2,0,1,2,1</sub> |  | 3.3<br><sub>2,1,4,3,1</sub> |  | 0.3<br><sub>0,0,0,0,1</sub> |  | 0.7 | 0.2 | 1.0 | 14.2 |
| Johni Broome (MIN) | 80% | 9.2<br><sub>5,3,2,-,10</sub> | 2.7<br><sub>2,0,0,-,2</sub> |  | 2.8<br><sub>3,1,1,-,4</sub> |  | 0.5<br><sub>0,0,0,-,2</sub> |  | 0.1<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.4 | 0.4 | 6.0 |
| Cody Williams (MIN) | 30% | 7.9<br><sub>-,-,-,-,-</sub> | 0.8<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 2.1 |
| Rocco Zikarsky (MIN) | 43% | 7.8<br><sub>-,-,-,3,-</sub> | 2.6<br><sub>-,-,-,0,-</sub> |  | 2.3<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.6 | 0.4 | 5.4 |
| Isaiah Evans (MIN) | 25% | 6.9<br><sub>-,-,-,-,-</sub> | 6.8<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 8.6 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-28/`._
