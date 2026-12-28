# NBA model · Mon 28 Dec 2026 (US date)

Updated **Tue 29 Dec, 03:23 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-28/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Williams REB over 3.5 (4+) | GSW @ PHX | draftkings | 3.62 | 3.44 | 2.61 | 38.4% | 25.8% | 29.0% | +5.1% | +38.9% | 0.5% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Williams PA over 29.5 (30+) | GSW @ PHX | draftkings | 18.80 | 14.49 | 8.00 | 12.5% | 5.0% | 6.9% | +29.7% | +134.9% | 0.4% |
| Brandon Williams PR over 29.5 (30+) | GSW @ PHX | draftkings | 20.00 | 15.80 | 8.96 | 11.2% | 4.7% | 6.3% | +26.7% | +123.3% | 0.4% |
| Brandon Williams PTS over 24.5 (25+) | GSW @ PHX | draftkings | 17.00 | 13.50 | 7.72 | 13.0% | 5.5% | 7.4% | +25.9% | +120.3% | 0.4% |
| Brandon Williams PA over 24.5 (25+) | GSW @ PHX | draftkings | 8.10 | 6.66 | 3.98 | 25.1% | 11.5% | 15.0% | +21.6% | +103.4% | 0.8% |
| Brandon Williams PR over 24.5 (25+) | GSW @ PHX | draftkings | 8.70 | 7.22 | 4.36 | 22.9% | 10.7% | 13.9% | +20.6% | +99.4% | 0.7% |
| Brandon Williams PTS over 19.5 (20+) | GSW @ PHX | draftkings | 6.49 | 5.63 | 3.63 | 27.6% | 14.4% | 17.8% | +15.3% | +78.9% | 0.7% |
| Brandon Williams REB over 5.5 (6+) | GSW @ PHX | draftkings | 13.20 | 11.81 | 7.99 | 12.5% | 7.1% | 8.5% | +11.8% | +65.1% | 0.2% |
| Brandon Williams AST over 5.5 (6+) | GSW @ PHX | draftkings | 8.00 | 7.22 | 4.96 | 20.2% | 11.7% | 13.9% | +10.8% | +61.2% | 0.4% |
| Brandon Williams AST over 7.5 (8+) | GSW @ PHX | draftkings | 24.00 | 22.17 | 15.85 | 6.3% | 3.9% | 4.5% | +8.3% | +51.4% | 0.1% |
| Devin Booker AST over 9.5 (10+) | GSW @ PHX | draftkings | 18.20 | 16.84 | 12.10 | 8.3% | 5.1% | 5.9% | +8.1% | +50.4% | 0.1% |
| Miles Bridges AST over 5.5 (6+) | GSW @ PHX | draftkings | 13.40 | 12.45 | 9.00 | 11.1% | 7.0% | 8.0% | +7.6% | +48.9% | 0.1% |
| Brandin Podziemski PTS over 29.5 (30+) | GSW @ PHX | draftkings | 11.60 | 10.86 | 7.96 | 12.6% | 8.1% | 9.2% | +6.8% | +45.7% | 0.2% |
| Jakob Poeltl AST over 3.5 (4+) | NOP @ TOR | draftkings | 10.10 | 9.46 | 6.95 | 14.4% | 9.2% | 10.6% | +6.8% | +45.4% | 0.2% |
| Devin Booker AST over 7.5 (8+) | GSW @ PHX | draftkings | 6.27 | 5.91 | 4.39 | 22.8% | 14.9% | 16.9% | +6.1% | +42.9% | 0.3% |
| CLE to win | CLE @ BOS | unibet | 4.60 | 4.35 | 5.37 | 18.6% | 23.0% | 23.0% | +5.7% | -14.3% | 0.4% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Williams PR over 19.5 (20+) | GSW @ PHX | draftkings | 3.76 | 3.39 | 2.32 | 43.1% | 24.9% | 29.5% | +11.0% | +62.0% | 1.0% |
| Brandon Williams PA over 19.5 (20+) | GSW @ PHX | draftkings | 3.42 | 3.12 | 2.19 | 45.7% | 27.3% | 32.0% | +9.5% | +56.3% | 1.0% |
| Brandon Williams PTS over 14.5 (15+) | GSW @ PHX | draftkings | 2.70 | 2.56 | 1.93 | 51.8% | 34.6% | 39.0% | +5.3% | +39.8% | 0.8% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| NOP @ TOR | Tue 29 Dec 11:30 | 109.4–111.6 | NOP 44% | 2.28 / 1.78 | TOR -2.5 | 220.5 | TOR -3.5 covers 47%; o223.5 44% |
| CLE @ BOS | Tue 29 Dec 12:00 | 106.8–118.9 | CLE 19% | 5.14 / 1.24 | BOS -11.5 | 225.5 | BOS -10.5 covers 54%; o221.5 59% |
| GSW @ PHX | Tue 29 Dec 13:00 | 107.1–113.6 | GSW 32% | 3.13 / 1.47 | PHX -6.5 | 220.5 | PHX -9.5 covers 41%; o219.5 52% |
| MIN @ DEN | Tue 29 Dec 14:30 | 111.8–119.3 | MIN 30% | 3.33 / 1.43 | DEN -7.5 | 231.5 | DEN -5.5 covers 56%; o231.5 49% |

### NOP @ TOR
Out: Scottie Barnes (TOR), Trayce Jackson-Davis (TOR), Tyreke Key (TOR), Kawhi Leonard (TOR), Jaron Pierre Jr. (NOP)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Green PTS under 14.5 | NOP @ TOR | draftkings | 1.92 | 1.91 | 1.58 | 63.2% | 48.7% | 52.4% | +0.6% | +21.2% | 0.1% |
| Jalen Green PR under 17.5 | NOP @ TOR | draftkings | 1.97 | 1.96 | 1.63 | 61.5% | 47.4% | 51.0% | +0.5% | +21.2% | 0.1% |
| Michael Porter Jr. PR under 24.5 | NOP @ TOR | draftkings | 1.93 | 1.92 | 1.59 | 62.7% | 48.5% | 52.2% | +0.5% | +20.8% | 0.1% |
| Michael Porter Jr. PRA under 27.5 | NOP @ TOR | draftkings | 1.79 | 1.79 | 1.49 | 67.1% | 52.1% | 55.9% | +0.3% | +20.3% | 0.1% |
| Michael Porter Jr. PTS under 18.5 | NOP @ TOR | draftkings | 1.83 | 1.83 | 1.53 | 65.4% | 51.0% | 54.7% | +0.2% | +19.8% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.4–111.6 | NOP 44% | 2.28 / 1.78 | TOR -2.5 | 220.5 | TOR -3.5 covers 47%; o223.5 44% |
| Expected (weighted by chance each plays) | 109.5–112.1 | NOP 43% | 2.32 / 1.76 | TOR -2.5 | 221.5 | TOR -3.5 covers 48%; o223.5 46% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin McCullar Jr. (TOR) | Day-To-Day | 70% | 9.4 | 3.4 | 1.6 | 1.0 | 0.3 | 0.4 | 0.1 | 0.6 | 6.0 | small |
| Jamison Battle (TOR) | Questionable | 55% | 19.2 | 8.9 | 3.4 | 0.7 | 1.5 | 0.4 | 0.1 | 0.6 | 13.1 | small |

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson | 98% | 32.6<br><sub>36,40,29,-,39</sub> | 20.7<br><sub>20,17,8,-,29</sub> | 22.5 · –<br><sub>o 46% · u 54%</sub> | 5.3<br><sub>6,4,3,-,4</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 3.0<br><sub>3,3,0,-,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 0.4<br><sub>0,1,0,-,1</sub> |  | 1.2 | 0.9 | 2.5 | 28.9 |
| Michael Porter Jr. | 98% | 30.3<br><sub>31,30,31,28,32</sub> | 16.6<br><sub>24,12,11,11,19</sub> | 18.5 · –<br><sub>o 45% · u 55%</sub> | 6.1<br><sub>6,11,10,9,9</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>3,3,4,1,3</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 2.3<br><sub>4,0,2,1,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.4 | 1.8 | 24.5 |
| Jeremiah Fears | 99% | 30.0<br><sub>34,37,36,39,32</sub> | 14.5<br><sub>8,12,16,24,15</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>7,3,3,5,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>5,2,5,6,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.1<br><sub>0,2,0,2,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.2 | 0.5 | 2.7 | 22.8 |
| Jalen Green | 99% | 25.9<br><sub>34,32,34,35,19</sub> | 13.3<br><sub>23,15,16,19,11</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>5,5,4,0,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.5<br><sub>4,5,5,1,0</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 1.3<br><sub>2,3,2,2,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.8 | 0.3 | 2.0 | 18.8 |
| Saddiq Bey | 99% | 24.6<br><sub>23,17,26,31,25</sub> | 11.8<br><sub>16,8,13,16,17</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>3,2,4,6,8</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>2,0,1,2,2</sub> |  | 1.5<br><sub>2,1,3,2,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.8 | 0.2 | 0.9 | 17.4 |
| Derik Queen | 99% | 18.1<br><sub>16,24,16,25,15</sub> | 8.4<br><sub>4,8,2,7,8</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 5.5<br><sub>5,10,4,6,5</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>2,1,3,3,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.8 | 0.9 | 1.8 | 15.8 |
| Yves Missi | 99% | 17.2<br><sub>19,19,23,19,17</sub> | 5.1<br><sub>9,9,7,2,6</sub> | 4.5 · –<br><sub>o 51% · u 49%</sub> | 5.8<br><sub>4,9,6,6,6</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.0<br><sub>3,1,0,4,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.2 | 0.8 | 11.8 |
| Herbert Jones | 99% | 17.1<br><sub>22,9,12,17,19</sub> | 4.5<br><sub>3,0,3,5,3</sub> |  | 1.8<br><sub>0,0,1,2,0</sub> |  | 1.1<br><sub>0,1,2,0,0</sub> |  | 0.5<br><sub>1,0,1,1,0</sub> |  | 0.9 | 0.3 | 0.9 | 7.4 |
| Bryce McGowens | 91% | 14.9<br><sub>-,23,14,23,18</sub> | 5.3<br><sub>-,13,2,9,0</sub> |  | 1.7<br><sub>-,3,3,1,2</sub> |  | 1.0<br><sub>-,3,1,1,0</sub> |  | 0.4<br><sub>-,1,0,0,0</sub> |  | 0.6 | 0.2 | 0.6 | 8.0 |
| Trendon Watford | 98% | 12.5<br><sub>13,-,20,22,7</sub> | 4.1<br><sub>4,-,12,5,0</sub> |  | 2.4<br><sub>1,-,3,6,0</sub> |  | 1.0<br><sub>0,-,0,3,0</sub> |  | 0.2<br><sub>1,-,2,0,0</sub> |  | 0.4 | 0.3 | 0.8 | 7.5 |
| Bennedict Mathurin | 76% | 10.9<br><sub>-,-,-,-,-</sub> | 4.9<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.8 | 7.4 |
| DeAndre Jordan | 52% | 10.2<br><sub>7,-,-,1,17</sub> | 2.5<br><sub>1,-,-,0,2</sub> |  | 3.8<br><sub>1,-,-,0,7</sub> |  | 0.6<br><sub>1,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.5 | 0.5 | 7.0 |
| Karlo Matkovic | 58% | 9.0<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.4 | 0.5 | 5.5 |
| Terance Mann | 38% | 7.4<br><sub>6,10,-,-,-</sub> | 2.1<br><sub>0,2,-,-,-</sub> |  | 0.9<br><sub>0,1,-,-,-</sub> |  | 0.7<br><sub>0,0,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.6 |

</details>

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett | 99% | 35.1<br><sub>39,36,33,29,38</sub> | 23.2<br><sub>19,16,9,19,28</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 6.4<br><sub>8,9,5,3,9</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 4.6<br><sub>6,4,3,3,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.7<br><sub>0,0,1,2,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.5 | 2.8 | 34.2 |
| Immanuel Quickley | 98% | 33.4<br><sub>38,29,35,21,35</sub> | 20.3<br><sub>30,18,40,12,17</sub> | 20.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>1,1,3,4,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 7.6<br><sub>6,7,6,4,6</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 2.8<br><sub>4,4,4,2,0</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.1 | 2.3 | 32.0 |
| Ja'Kobe Walter | 99% | 33.0<br><sub>34,32,31,21,37</sub> | 12.5<br><sub>16,17,5,5,5</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>8,3,5,0,1</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>3,2,2,0,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>3,3,1,1,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.3 | 0.3 | 1.1 | 18.6 |
| Collin Murray-Boyles | 91% | 28.9<br><sub>28,31,35,25,27</sub> | 14.2<br><sub>17,20,22,14,12</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 7.1<br><sub>7,8,11,6,9</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>6,6,4,4,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.5<br><sub>1,0,1,1,1</sub> |  | 1.9 | 1.7 | 2.0 | 24.3 |
| Allen Graves | 99% | 27.0<br><sub>27,30,24,29,29</sub> | 8.3<br><sub>12,4,2,3,9</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>9,6,4,8,7</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 1.0<br><sub>1,1,0,1,0</sub> |  | 0.9<br><sub>1,0,0,0,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.9 | 0.3 | 0.9 | 15.3 |
| Jakob Poeltl | 98% | 26.4<br><sub>15,-,-,-,24</sub> | 12.2<br><sub>8,-,-,-,5</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 8.1<br><sub>5,-,-,-,9</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>0,-,-,-,0</sub> |  | 0.0<br><sub>0,-,-,-,0</sub> |  | 0.9 | 1.3 | 1.5 | 22.2 |
| Jamal Shead | 99% | 24.3<br><sub>31,27,33,23,17</sub> | 8.5<br><sub>4,11,8,14,0</sub> | 6.5 · –<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>1,0,5,2,2</sub> |  | 5.8<br><sub>8,5,4,4,4</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 0.9<br><sub>0,1,0,1,0</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.3 | 1.8 | 16.3 |
| Alijah Martin | 96% | 15.6<br><sub>17,15,16,22,15</sub> | 5.6<br><sub>9,6,3,11,0</sub> |  | 2.5<br><sub>3,5,4,3,1</sub> |  | 1.0<br><sub>1,1,0,1,1</sub> |  | 0.6<br><sub>1,1,1,2,0</sub> |  | 0.6 | 0.2 | 0.9 | 9.1 |
| Malachi Smith | 88% | 13.4<br><sub>8,6,4,15,11</sub> | 4.4<br><sub>0,0,0,3,4</sub> |  | 1.9<br><sub>1,0,0,2,0</sub> |  | 1.6<br><sub>0,0,0,4,1</sub> |  | 0.4<br><sub>0,0,0,1,0</sub> |  | 0.6 | 0.2 | 0.5 | 7.9 |
| Nate Bittle | 84% | 10.8<br><sub>-,12,4,25,7</sub> | 4.4<br><sub>-,6,2,20,4</sub> |  | 2.3<br><sub>-,4,3,2,2</sub> |  | 0.6<br><sub>-,1,0,1,0</sub> |  | 0.5<br><sub>-,0,0,6,0</sub> |  | 0.4 | 0.7 | 0.5 | 7.2 |
| Kyle Anderson | 52% | 10.0<br><sub>3,-,-,12,-</sub> | 2.9<br><sub>0,-,-,0,-</sub> |  | 1.9<br><sub>0,-,-,1,-</sub> |  | 1.7<br><sub>0,-,-,2,-</sub> |  | 0.0<br><sub>0,-,-,0,-</sub> |  | 0.4 | 0.4 | 0.5 | 6.5 |
| Jaden Bradley | 52% | 7.2<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 4.5 |

</details>


### CLE @ BOS
Out: Nae'Qwan Tomlin (CLE), Jaylon Tyson (CLE)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Sam Merrill PR under 12.5 | CLE @ BOS | draftkings | 1.88 | 1.88 | 1.57 | 63.6% | 49.6% | 53.2% | +0.2% | +19.9% | 0.1% |
| Sam Merrill PRA under 14.5 | CLE @ BOS | draftkings | 1.90 | 1.90 | 1.60 | 62.7% | 49.2% | 52.6% | +0.0% | +19.1% | 0.0% |
| Paul George PTS under 18.5 | CLE @ BOS | draftkings | 1.96 | 1.96 | 1.65 | 60.7% | 47.6% | 51.0% | +0.0% | +19.1% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 106.8–118.9 | CLE 19% | 5.14 / 1.24 | BOS -11.5 | 225.5 | BOS -10.5 covers 54%; o221.5 59% |
| Expected (weighted by chance each plays) | 106.7–119.2 | CLE 19% | 5.37 / 1.23 | BOS -12.5 | 225.5 | BOS -10.5 covers 55%; o221.5 59% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Amari Williams (BOS) | Questionable | 55% | 5.1 | 1.6 | 1.5 | 0.3 | 0.0 | 0.1 | 0.3 | 0.4 | 3.4 | small |
| Dillon Mitchell (BOS) | Questionable | 55% | 6.0 | 5.3 | 1.4 | 0.3 | 0.0 | 0.2 | 0.2 | 0.4 | 7.0 | small |

<details><summary>CLE players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell | 99% | 35.0<br><sub>35,37,35,34,37</sub> | 23.2<br><sub>26,28,18,21,34</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>3,2,4,2,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.8<br><sub>3,4,7,6,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>2,5,2,2,5</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.3 | 0.3 | 2.7 | 32.1 |
| James Harden | 99% | 34.4<br><sub>36,34,35,36,36</sub> | 18.0<br><sub>13,22,17,26,29</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>7,4,2,2,5</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 6.5<br><sub>7,8,7,11,7</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>3,2,3,5,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.4 | 3.2 | 28.7 |
| Evan Mobley | 99% | 32.4<br><sub>29,36,36,33,33</sub> | 14.7<br><sub>12,13,22,14,17</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 7.6<br><sub>6,9,12,10,6</sub> | 8.5<br><sub>o 43% · u 57%</sub> | 3.2<br><sub>4,1,3,4,4</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.4<br><sub>0,2,4,0,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.6 | 0.9 | 1.6 | 25.5 |
| Jarrett Allen | 98% | 27.9<br><sub>28,27,32,26,31</sub> | 11.2<br><sub>12,11,11,19,16</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 7.3<br><sub>7,5,11,11,10</sub> | 8.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>2,0,5,2,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.8 | 1.1 | 20.1 |
| Sam Merrill | 99% | 26.3<br><sub>32,22,34,30,29</sub> | 8.9<br><sub>6,6,26,8,10</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>3,3,2,1,8</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>5,4,2,3,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.6<br><sub>2,2,8,2,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.7 | 0.2 | 0.7 | 13.4 |
| Peyton Watson | 98% | 24.5<br><sub>30,26,-,25,23</sub> | 10.6<br><sub>17,16,-,13,3</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>3,3,-,5,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>0,1,-,2,0</sub> |  | 1.1<br><sub>2,0,-,1,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.7 | 0.8 | 1.3 | 15.6 |
| Meleek Thomas | 99% | 18.1<br><sub>23,20,18,20,17</sub> | 7.5<br><sub>16,5,5,5,9</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>3,2,4,3,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4<br><sub>2,0,3,1,5</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1<br><sub>3,1,1,1,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.6 | 0.1 | 0.8 | 11.0 |
| Craig Porter Jr. | 86% | 16.5<br><sub>14,26,29,20,20</sub> | 4.0<br><sub>2,6,0,8,5</sub> |  | 3.0<br><sub>2,7,8,3,3</sub> |  | 2.5<br><sub>2,8,3,3,1</sub> |  | 0.3<br><sub>0,1,0,2,1</sub> |  | 0.7 | 0.4 | 0.9 | 9.4 |
| Thomas Bryant | 88% | 13.2<br><sub>13,12,17,15,12</sub> | 5.8<br><sub>5,12,8,11,0</sub> |  | 3.3<br><sub>2,3,2,6,4</sub> |  | 0.6<br><sub>0,2,0,0,1</sub> |  | 0.7<br><sub>0,4,2,2,0</sub> |  | 0.2 | 0.3 | 0.4 | 9.7 |
| Tyrese Proctor | 58% | 8.6<br><sub>-,-,-,-,2</sub> | 2.9<br><sub>-,-,-,-,0</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 0.9<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.0 | 0.4 | 4.8 |
| Mario Hezonja | 38% | 8.3<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 6.1 |
| Norchad Omier | 63% | 7.4<br><sub>-,-,3,-,-</sub> | 2.2<br><sub>-,-,0,-,-</sub> |  | 2.1<br><sub>-,-,2,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.9 |
| Zack Austin | 76% | 6.7<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.0 |
| Ernest Udeh Jr. | 58% | 6.5<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 3.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 2.6 | 0.1 | 2.5 | 3.9 |
| Khalifa Diop | 52% | 5.7<br><sub>-,-,-,-,1</sub> | 2.1<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.1 | 0.4 | 3.9 |

</details>

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 34.8<br><sub>40,30,36,41,30</sub> | 27.4<br><sub>36,35,35,26,30</sub> | 27.5 · –<br><sub>o 48% · u 52%</sub> | 7.9<br><sub>7,6,9,6,4</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 6.9<br><sub>6,11,4,4,9</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>4,7,4,2,5</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.2 | 0.5 | 3.1 | 42.1 |
| Derrick White | 98% | 29.9<br><sub>-,27,36,38,23</sub> | 14.5<br><sub>-,11,16,15,20</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>-,6,5,9,6</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>-,5,7,6,2</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>-,3,3,1,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.8 | 1.2 | 23.4 |
| Paul George | 88% | 29.5<br><sub>-,22,32,43,25</sub> | 18.0<br><sub>-,23,30,21,6</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>-,1,4,3,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>-,1,2,1,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.8<br><sub>-,5,6,3,2</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.5 | 0.3 | 2.0 | 25.8 |
| Payton Pritchard | 91% | 27.2<br><sub>-,31,31,30,27</sub> | 13.9<br><sub>-,16,12,11,19</sub> | 14.5 · –<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>-,2,2,4,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 4.4<br><sub>-,6,4,2,6</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>-,2,2,1,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.7 | 0.1 | 1.1 | 21.1 |
| Neemias Queta | 99% | 23.2<br><sub>28,12,-,27,28</sub> | 11.1<br><sub>18,2,-,17,15</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 8.0<br><sub>11,5,-,16,9</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>6,3,-,2,3</sub> |  | 0.4<br><sub>0,0,-,3,1</sub> |  | 0.6 | 1.0 | 1.4 | 21.2 |
| Baylor Scheierman | 88% | 19.2<br><sub>30,-,18,28,16</sub> | 7.7<br><sub>14,-,2,6,13</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>7,-,9,4,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.7<br><sub>2,-,1,1,1</sub> |  | 1.2<br><sub>2,-,0,2,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.7 | 0.1 | 0.7 | 13.6 |
| Mitchell Robinson | 99% | 17.7<br><sub>20,18,26,24,14</sub> | 4.9<br><sub>9,4,12,4,0</sub> | 4.5 · –<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>5,7,11,11,6</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 0.7<br><sub>2,0,4,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.9 | 0.7 | 12.1 |
| Sam Hauser | 99% | 17.0<br><sub>34,24,13,16,15</sub> | 6.5<br><sub>13,14,3,0,3</sub> |  | 2.3<br><sub>4,3,0,2,1</sub> |  | 1.1<br><sub>1,1,4,2,0</sub> |  | 1.1<br><sub>3,3,1,0,1</sub> |  | 0.4 | 0.1 | 0.4 | 9.9 |
| Jordan Walsh | 96% | 14.5<br><sub>25,17,19,15,19</sub> | 5.7<br><sub>12,8,2,7,10</sub> |  | 3.0<br><sub>4,1,4,6,7</sub> |  | 0.8<br><sub>0,1,1,2,1</sub> |  | 0.7<br><sub>2,2,0,1,2</sub> |  | 0.5 | 0.2 | 0.3 | 9.4 |
| Luka Garza | 66% | 11.1<br><sub>-,18,20,-,7</sub> | 5.5<br><sub>-,10,6,-,10</sub> |  | 2.6<br><sub>-,5,3,-,5</sub> |  | 1.0<br><sub>-,5,0,-,1</sub> |  | 0.6<br><sub>-,2,2,-,1</sub> |  | 0.2 | 0.3 | 0.5 | 9.0 |
| Hugo Gonzalez | 93% | 10.9<br><sub>11,29,9,4,12</sub> | 3.5<br><sub>0,15,0,0,3</sub> |  | 2.2<br><sub>2,3,5,0,0</sub> |  | 0.6<br><sub>0,2,0,0,0</sub> |  | 0.3<br><sub>0,2,0,0,1</sub> |  | 0.4 | 0.2 | 0.4 | 6.3 |
| Mike Conley | 52% | 9.4<br><sub>28,-,-,-,7</sub> | 3.4<br><sub>12,-,-,-,0</sub> |  | 1.1<br><sub>4,-,-,-,1</sub> |  | 2.0<br><sub>8,-,-,-,2</sub> |  | 0.4<br><sub>0,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.4 | 6.5 |
| Ron Harper Jr. | 63% | 7.6<br><sub>17,12,-,-,7</sub> | 3.0<br><sub>5,6,-,-,0</sub> |  | 0.9<br><sub>1,1,-,-,1</sub> |  | 0.5<br><sub>2,0,-,-,1</sub> |  | 0.3<br><sub>1,2,-,-,0</sub> |  | 0.3 | 0.1 | 0.2 | 4.4 |
| Devin Carter | 63% | 6.6<br><sub>6,-,-,-,-</sub> | 3.0<br><sub>0,-,-,-,-</sub> |  | 1.3<br><sub>2,-,-,-,-</sub> |  | 1.0<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 5.3 |
| Chris Cenac Jr. | 38% | 5.8<br><sub>-,-,-,-,5</sub> | 2.5<br><sub>-,-,-,-,2</sub> |  | 1.8<br><sub>-,-,-,-,2</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.1 | 0.4 | 4.6 |

</details>


### GSW @ PHX
Out: Dillon Brooks (PHX), Mark Williams (PHX), Jimmy Butler III (GSW), Stephen Curry (GSW), Draymond Green (GSW), Al Horford (GSW), De'Anthony Melton (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Williams REB over 2.5 (3+) | GSW @ PHX | draftkings | 2.14 | 2.10 | 1.71 | 58.4% | 43.8% | 47.5% | +1.7% | +25.0% | 0.4% |
| Khaman Maluach PR under 15.5 | GSW @ PHX | draftkings | 1.88 | 1.87 | 1.55 | 64.6% | 49.6% | 53.4% | +0.7% | +21.7% | 0.2% |

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 99% | 34.5<br><sub>34,33,37,34,36</sub> | 19.9<br><sub>15,29,24,16,12</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>5,4,5,5,3</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 4.8<br><sub>3,11,1,3,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.8<br><sub>3,7,5,3,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.2 | 2.4 | 30.0 |
| Yaxel Lendeborg | 99% | 33.8<br><sub>34,33,34,36,34</sub> | 19.5<br><sub>26,13,9,15,28</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 7.0<br><sub>6,4,10,7,11</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 5.3<br><sub>4,6,8,8,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 1.6<br><sub>2,1,1,1,4</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.6 | 3.1 | 31.9 |
| Gui Santos | 99% | 28.9<br><sub>24,27,23,30,30</sub> | 12.7<br><sub>2,18,2,17,14</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 5.1<br><sub>5,3,1,6,10</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>3,3,2,3,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.4<br><sub>0,4,0,1,4</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.4 | 2.0 | 21.0 |
| Brandon Williams | 98% | 24.5<br><sub>19,16,16,20,16</sub> | 15.9<br><sub>11,4,17,9,7</sub> | 11.5 · –<br><sub>o 57% · u 43%</sub> | 3.2<br><sub>3,1,1,4,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>2,3,2,3,3</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.1<br><sub>0,0,2,0,0</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.4 | 2.0 | 22.8 |
| Gary Payton II | 98% | 24.1<br><sub>19,13,13,14,21</sub> | 9.8<br><sub>11,4,4,4,4</sub> |  | 4.7<br><sub>7,3,5,5,5</sub> |  | 2.4<br><sub>5,1,1,1,4</sub> |  | 0.8<br><sub>1,0,0,0,0</sub> |  | 1.2 | 0.3 | 1.2 | 16.8 |
| Will Richard | 91% | 23.7<br><sub>16,25,11,14,12</sub> | 6.9<br><sub>3,15,0,0,0</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>6,2,0,2,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>0,1,0,2,3</sub> |  | 0.9<br><sub>1,1,0,0,0</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 1.1 | 0.3 | 1.0 | 11.6 |
| Georges Niang | 99% | 22.2<br><sub>17,15,16,12,11</sub> | 8.8<br><sub>2,11,5,7,4</sub> |  | 3.1<br><sub>1,2,4,0,1</sub> |  | 1.7<br><sub>3,3,2,2,0</sub> |  | 1.3<br><sub>0,1,1,1,0</sub> |  | 0.5 | 0.2 | 1.3 | 13.6 |
| Charles Bassey | 99% | 20.3<br><sub>29,30,16,5,6</sub> | 9.6<br><sub>13,13,12,2,2</sub> | 11.5 · –<br><sub>o 45% · u 55%</sub> | 7.3<br><sub>13,13,5,2,2</sub> | 9.5<br><sub>o 42% · u 58%</sub> | 1.3<br><sub>3,2,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 1.3 | 18.2 |
| LJ Cryer | 38% | 17.8<br><sub>-,15,-,-,-</sub> | 8.2<br><sub>-,5,-,-,-</sub> |  | 1.7<br><sub>-,2,-,-,-</sub> |  | 1.7<br><sub>-,1,-,-,-</sub> |  | 1.6<br><sub>-,1,-,-,-</sub> |  | 0.5 | 0.1 | 0.9 | 11.7 |
| Graham Ike | 58% | 15.8<br><sub>-,18,-,-,-</sub> | 5.6<br><sub>-,4,-,-,-</sub> |  | 3.5<br><sub>-,2,-,-,-</sub> |  | 1.9<br><sub>-,4,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.6 | 0.5 | 0.8 | 11.0 |
| Malevy Leons | 38% | 14.0<br><sub>-,14,-,-,-</sub> | 3.8<br><sub>-,2,-,-,-</sub> |  | 2.7<br><sub>-,3,-,-,-</sub> |  | 0.9<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.6 | 0.6 | 0.7 | 7.4 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 35.9<br><sub>36,39,37,28,38</sub> | 28.1<br><sub>34,35,40,26,31</sub> | 29.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>7,9,4,2,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 5.7<br><sub>6,5,7,1,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.3<br><sub>6,1,3,2,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.2 | 3.1 | 37.4 |
| Miles Bridges | 99% | 32.9<br><sub>34,38,38,27,38</sub> | 18.1<br><sub>26,19,23,8,16</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 6.6<br><sub>5,6,4,4,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 3.2<br><sub>2,1,1,0,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>3,2,3,0,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.9 | 0.4 | 1.4 | 27.9 |
| Collin Gillespie | 99% | 27.0<br><sub>-,-,-,-,27</sub> | 12.1<br><sub>-,-,-,-,14</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>-,-,-,-,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 4.2<br><sub>-,-,-,-,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>-,-,-,-,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.1 | 1.6 | 19.9 |
| Dejounte Murray | 99% | 25.8<br><sub>27,32,31,17,22</sub> | 12.7<br><sub>9,15,18,3,9</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>4,3,5,2,0</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.2<br><sub>3,5,5,3,1</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>1,1,0,1,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.3 | 0.2 | 2.5 | 20.9 |
| Oso Ighodaro | 99% | 24.5<br><sub>16,25,23,27,29</sub> | 6.8<br><sub>2,6,4,4,4</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 5.4<br><sub>3,7,9,4,1</sub> |  | 2.9<br><sub>0,2,3,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.4 | 15.1 |
| Jordan Goodwin | 99% | 22.2<br><sub>24,20,24,24,26</sub> | 8.8<br><sub>6,12,9,6,16</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 4.3<br><sub>3,2,6,3,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.4<br><sub>1,2,2,2,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>0,4,2,2,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.3 | 0.2 | 0.8 | 15.6 |
| Ryan Dunn | 99% | 19.7<br><sub>24,20,18,21,23</sub> | 5.5<br><sub>5,2,4,6,7</sub> | 4.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>7,6,1,5,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>1,2,0,0,2</sub> |  | 0.6<br><sub>1,0,0,0,1</sub> |  | 0.8 | 0.4 | 0.7 | 11.2 |
| Khaman Maluach | 99% | 19.5<br><sub>31,22,23,17,18</sub> | 7.4<br><sub>14,4,2,4,10</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 6.3<br><sub>12,6,7,4,6</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 0.7<br><sub>1,1,1,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.0 | 1.1 | 14.4 |
| Luke Kennard | 99% | 15.7<br><sub>-,14,18,13,15</sub> | 6.1<br><sub>-,2,12,0,2</sub> |  | 1.7<br><sub>-,2,2,1,2</sub> |  | 1.3<br><sub>-,0,2,1,0</sub> |  | 0.8<br><sub>-,0,2,0,0</sub> |  | 0.5 | 0.1 | 0.6 | 9.1 |
| Jamaree Bouyea | 67% | 10.3<br><sub>21,16,15,31,-</sub> | 4.1<br><sub>10,5,6,11,-</sub> |  | 1.3<br><sub>1,0,1,4,-</sub> |  | 1.6<br><sub>5,0,4,2,-</sub> |  | 0.2<br><sub>1,1,0,1,-</sub> |  | 0.5 | 0.2 | 0.6 | 6.9 |
| Rasheer Fleming | 91% | 8.6<br><sub>18,14,13,22,4</sub> | 3.1<br><sub>7,5,1,7,0</sub> |  | 1.7<br><sub>4,4,5,5,1</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.3<br><sub>1,1,0,1,0</sub> |  | 0.3 | 0.2 | 0.4 | 5.1 |
| Pat Spencer | 52% | 6.4<br><sub>-,-,-,9,-</sub> | 2.6<br><sub>-,-,-,7,-</sub> |  | 0.9<br><sub>-,-,-,1,-</sub> |  | 1.1<br><sub>-,-,-,1,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.7 |
| Drew Timme | 80% | 6.2<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.3 |
| Duop Reath | 48% | 5.7<br><sub>-,-,-,4,-</sub> | 2.6<br><sub>-,-,-,0,-</sub> |  | 1.2<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.1 |

</details>


### MIN @ DEN
Out: Trevon Brazile (DEN), DeMar DeRozan (DEN), Spencer Jones (DEN), Joan Beringer (MIN), Anthony Edwards (MIN), Terrence Shannon Jr. (MIN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.8–119.3 | MIN 30% | 3.33 / 1.43 | DEN -7.5 | 231.5 | DEN -5.5 covers 56%; o231.5 49% |
| Expected (weighted by chance each plays) | 113.3–119.0 | MIN 34% | 2.98 / 1.51 | DEN -6.5 | 232.5 | DEN -5.5 covers 52%; o231.5 52% |
| if Donte DiVincenzo plays | 113.0–119.5 | MIN 32% | 3.09 / 1.48 | DEN -6.5 | 232.5 | DEN -5.5 covers 54%; o231.5 52% |
| if Rui Hachimura plays | 111.6–119.5 | MIN 29% | 3.45 / 1.41 | DEN -8.5 | 231.5 | DEN -5.5 covers 57%; o231.5 49% |
| if Jonathan Kuminga plays | 113.5–118.9 | MIN 35% | 2.84 / 1.54 | DEN -5.5 | 232.5 | DEN -5.5 covers 50%; o231.5 52% |
| if Bones Hyland plays | 113.8–119.0 | MIN 36% | 2.80 / 1.55 | DEN -5.5 | 232.5 | DEN -5.5 covers 50%; o231.5 53% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donte DiVincenzo (MIN) | Day-To-Day | 70% | 26.4 | 11.9 | 3.4 | 3.2 | 2.2 | 1.1 | 0.3 | 1.4 | 18.5 | full tables below |
| Rui Hachimura (DEN) | Day-To-Day | 70% | 27.4 | 11.8 | 4.8 | 1.1 | 1.5 | 0.7 | 0.3 | 0.9 | 17.8 | full tables below |
| Jonathan Kuminga (MIN) | Day-To-Day | 70% | 31.7 | 15.7 | 5.4 | 2.7 | 1.4 | 0.9 | 0.5 | 1.9 | 23.9 | full tables below |
| Bones Hyland (MIN) | Day-To-Day | 70% | 25.8 | 16.8 | 3.2 | 4.5 | 3.0 | 1.0 | 0.3 | 1.9 | 24.4 | full tables below |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 99% | 36.5<br><sub>39,24,36,35,34</sub> | 20.6<br><sub>16,7,14,18,8</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>4,2,2,7,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.9<br><sub>4,1,6,4,6</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>2,1,0,3,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.2 | 0.5 | 2.5 | 30.0 |
| Jaden McDaniels | 96% | 36.5<br><sub>39,32,36,36,33</sub> | 21.1<br><sub>24,13,9,22,22</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 6.3<br><sub>8,4,6,5,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 4.2<br><sub>4,0,2,3,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>2,1,0,2,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.7 | 2.4 | 31.6 |
| LaMelo Ball | 99% | 34.1<br><sub>32,35,31,35,32</sub> | 22.7<br><sub>28,39,11,21,15</sub> | 21.5 · –<br><sub>o 44% · u 55%</sub> | 5.0<br><sub>3,4,5,6,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 8.0<br><sub>8,7,8,4,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>2,6,1,3,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.2 | 3.8 | 35.7 |
| Rudy Gobert | 96% | 33.9<br><sub>40,36,40,33,36</sub> | 13.1<br><sub>13,13,23,10,17</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 11.5<br><sub>10,14,18,13,14</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>1,6,3,5,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.0 | 1.6 | 27.6 |
| Trey Lyles | 99% | 30.0<br><sub>17,22,20,27,23</sub> | 11.7<br><sub>2,7,8,9,5</sub> |  | 6.7<br><sub>4,5,3,6,11</sub> |  | 2.0<br><sub>4,1,0,3,2</sub> |  | 1.8<br><sub>0,1,2,1,1</sub> |  | 0.7 | 0.5 | 1.1 | 20.4 |
| Zyon Pullin | 96% | 24.2<br><sub>3,19,5,24,18</sub> | 9.2<br><sub>0,7,0,9,4</sub> |  | 3.0<br><sub>0,1,2,1,2</sub> |  | 3.8<br><sub>1,4,3,1,4</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.7 | 0.1 | 1.1 | 15.9 |
| Jaylen Clark | 63% | 21.6<br><sub>11,17,14,16,-</sub> | 7.0<br><sub>5,4,0,3,-</sub> |  | 3.0<br><sub>4,0,5,2,-</sub> |  | 1.4<br><sub>0,1,1,2,-</sub> |  | 0.8<br><sub>0,0,0,1,-</sub> |  | 1.0 | 0.2 | 0.7 | 11.3 |
| Cody Williams | 48% | 17.2<br><sub>-,-,-,-,16</sub> | 4.6<br><sub>-,-,-,-,11</sub> |  | 2.3<br><sub>-,-,-,-,3</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,3</sub> |  | 0.5 | 0.3 | 0.6 | 7.8 |
| Isaiah Evans | 43% | 17.0<br><sub>-,-,-,-,18</sub> | 6.5<br><sub>-,-,-,-,7</sub> |  | 2.7<br><sub>-,-,-,-,5</sub> |  | 1.1<br><sub>-,-,-,-,2</sub> |  | 0.9<br><sub>-,-,-,-,1</sub> |  | 0.6 | 0.6 | 0.6 | 10.3 |
| Johni Broome | 86% | 15.1<br><sub>3,2,-,10,12</sub> | 4.7<br><sub>0,0,-,2,4</sub> |  | 4.0<br><sub>1,1,-,4,1</sub> |  | 0.8<br><sub>0,0,-,2,0</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.5 | 0.6 | 0.5 | 9.5 |
| Rocco Zikarsky | 43% | 9.7<br><sub>-,-,3,-,-</sub> | 3.1<br><sub>-,-,0,-,-</sub> |  | 3.1<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.8 | 0.4 | 6.6 |

</details>

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 36.3<br><sub>39,26,30,37,37</sub> | 27.1<br><sub>29,15,39,27,38</sub> | 25.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>7,3,7,3,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.6<br><sub>10,5,7,7,3</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>3,1,8,5,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.7 | 2.3 | 37.1 |
| Nikola Jokic | 99% | 36.0<br><sub>37,29,30,36,30</sub> | 25.5<br><sub>18,13,14,22,24</sub> | 25.5 · –<br><sub>o 46% · u 54%</sub> | 10.5<br><sub>4,8,6,14,7</sub> | 10.5<br><sub>o 50% · u 50%</sub> | 9.4<br><sub>7,12,10,14,12</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>1,1,2,0,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.5 | 0.9 | 3.4 | 45.4 |
| Christian Braun | 99% | 29.8<br><sub>33,19,18,30,20</sub> | 10.8<br><sub>9,4,9,13,9</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>5,4,2,3,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>4,1,2,0,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.1<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.1 | 0.4 | 1.0 | 17.1 |
| Cameron Johnson | 99% | 29.2<br><sub>29,20,20,32,28</sub> | 12.7<br><sub>14,12,11,15,6</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>5,3,5,5,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>0,1,4,2,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.7<br><sub>2,2,1,1,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.4 | 1.0 | 18.4 |
| Derrick Jones Jr. | 99% | 28.9<br><sub>21,18,23,33,29</sub> | 10.0<br><sub>12,9,12,10,7</sub> |  | 4.8<br><sub>3,11,4,8,4</sub> |  | 1.0<br><sub>1,0,1,0,0</sub> |  | 1.0<br><sub>2,1,1,1,1</sub> |  | 1.2 | 1.0 | 1.0 | 15.8 |
| Kris Dunn | 99% | 24.0<br><sub>16,20,20,26,26</sub> | 5.5<br><sub>5,4,11,0,4</sub> |  | 3.4<br><sub>1,3,2,1,8</sub> |  | 3.2<br><sub>2,7,5,3,4</sub> |  | 0.6<br><sub>1,1,3,0,0</sub> |  | 1.9 | 0.3 | 1.0 | 12.2 |
| Julian Strawther | 96% | 22.2<br><sub>9,17,21,25,25</sub> | 11.7<br><sub>0,13,15,19,18</sub> |  | 3.0<br><sub>2,3,6,3,3</sub> |  | 1.7<br><sub>1,1,2,2,3</sub> |  | 1.5<br><sub>0,1,3,2,1</sub> |  | 0.7 | 0.2 | 1.2 | 16.5 |
| Marvin Bagley III | 99% | 15.9<br><sub>11,19,14,12,15</sub> | 7.1<br><sub>6,13,2,6,6</sub> |  | 4.3<br><sub>2,6,3,3,5</sub> |  | 0.7<br><sub>0,1,1,1,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.6 | 0.6 | 12.1 |
| Bryce Hopkins | 64% | 14.2<br><sub>-,-,-,9,14</sub> | 4.4<br><sub>-,-,-,4,4</sub> |  | 3.2<br><sub>-,-,-,5,7</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.2 | 0.7 | 7.9 |
| Ryan Nembhard | 67% | 10.9<br><sub>-,9,5,-,4</sub> | 3.7<br><sub>-,2,1,-,7</sub> |  | 1.2<br><sub>-,0,1,-,0</sub> |  | 1.9<br><sub>-,4,0,-,1</sub> |  | 0.2<br><sub>-,0,0,-,1</sub> |  | 0.4 | 0.1 | 0.7 | 6.8 |
| Tyus Jones | 58% | 8.4<br><sub>-,5,3,-,3</sub> | 2.1<br><sub>-,0,1,-,0</sub> |  | 0.9<br><sub>-,2,0,-,0</sub> |  | 1.3<br><sub>-,1,0,-,0</sub> |  | 0.1<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Cam Whitmore | 63% | 7.9<br><sub>-,-,-,-,3</sub> | 4.0<br><sub>-,-,-,-,2</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 5.7 |
| Alpha Diallo | 58% | 7.8<br><sub>-,9,5,-,3</sub> | 2.6<br><sub>-,3,3,-,0</sub> |  | 1.1<br><sub>-,2,1,-,0</sub> |  | 0.4<br><sub>-,0,1,-,0</sub> |  | 0.2<br><sub>-,1,1,-,0</sub> |  | 0.2 | 0.2 | 0.4 | 4.2 |
| DaRon Holmes II | 58% | 6.7<br><sub>-,-,4,-,3</sub> | 2.6<br><sub>-,-,2,-,0</sub> |  | 1.3<br><sub>-,-,2,-,1</sub> |  | 0.4<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.1 | 0.2 | 0.3 | 4.3 |

</details>

<details><summary>if Donte DiVincenzo plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray (DEN) | 99% | 36.4<br><sub>39,26,30,37,37</sub> | 27.1<br><sub>29,15,39,27,38</sub> | 25.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>7,3,7,3,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.6<br><sub>10,5,7,7,3</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>3,1,8,5,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.7 | 2.4 | 37.2 |
| Nikola Jokic (DEN) | 99% | 35.9<br><sub>37,29,30,36,30</sub> | 25.5<br><sub>18,13,14,22,24</sub> | 25.5 · –<br><sub>o 46% · u 54%</sub> | 10.6<br><sub>4,8,6,14,7</sub> | 10.5<br><sub>o 50% · u 50%</sub> | 9.4<br><sub>7,12,10,14,12</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>1,1,2,0,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.5 | 0.9 | 3.4 | 45.5 |
| Christian Braun (DEN) | 99% | 29.9<br><sub>33,19,18,30,20</sub> | 10.8<br><sub>9,4,9,13,9</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>5,4,2,3,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>4,1,2,0,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.1<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.1 | 0.4 | 1.0 | 17.1 |
| Cameron Johnson (DEN) | 99% | 29.3<br><sub>29,20,20,32,28</sub> | 12.7<br><sub>14,12,11,15,6</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>5,3,5,5,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>0,1,4,2,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.7<br><sub>2,2,1,1,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.4 | 1.0 | 18.5 |
| Derrick Jones Jr. (DEN) | 99% | 28.9<br><sub>21,18,23,33,29</sub> | 10.1<br><sub>12,9,12,10,7</sub> |  | 4.9<br><sub>3,11,4,8,4</sub> |  | 1.0<br><sub>1,0,1,0,0</sub> |  | 1.0<br><sub>2,1,1,1,1</sub> |  | 1.2 | 1.0 | 1.0 | 15.9 |
| Kris Dunn (DEN) | 99% | 23.9<br><sub>16,20,20,26,26</sub> | 5.5<br><sub>5,4,11,0,4</sub> |  | 3.4<br><sub>1,3,2,1,8</sub> |  | 3.2<br><sub>2,7,5,3,4</sub> |  | 0.6<br><sub>1,1,3,0,0</sub> |  | 1.9 | 0.3 | 0.9 | 12.1 |
| Julian Strawther (DEN) | 96% | 22.1<br><sub>9,17,21,25,25</sub> | 11.7<br><sub>0,13,15,19,18</sub> |  | 3.0<br><sub>2,3,6,3,3</sub> |  | 1.7<br><sub>1,1,2,2,3</sub> |  | 1.5<br><sub>0,1,3,2,1</sub> |  | 0.7 | 0.2 | 1.2 | 16.5 |
| Marvin Bagley III (DEN) | 99% | 15.9<br><sub>11,19,14,12,15</sub> | 7.2<br><sub>6,13,2,6,6</sub> |  | 4.3<br><sub>2,6,3,3,5</sub> |  | 0.7<br><sub>0,1,1,1,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.6 | 0.6 | 12.2 |
| Bryce Hopkins (DEN) | 64% | 14.4<br><sub>-,-,-,9,14</sub> | 4.4<br><sub>-,-,-,4,4</sub> |  | 3.2<br><sub>-,-,-,5,7</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.2 | 0.7 | 8.1 |
| Ryan Nembhard (DEN) | 67% | 10.9<br><sub>-,9,5,-,4</sub> | 3.7<br><sub>-,2,1,-,7</sub> |  | 1.2<br><sub>-,0,1,-,0</sub> |  | 1.9<br><sub>-,4,0,-,1</sub> |  | 0.2<br><sub>-,0,0,-,1</sub> |  | 0.4 | 0.1 | 0.7 | 6.9 |
| Tyus Jones (DEN) | 58% | 8.4<br><sub>-,5,3,-,3</sub> | 2.1<br><sub>-,0,1,-,0</sub> |  | 0.9<br><sub>-,2,0,-,0</sub> |  | 1.2<br><sub>-,1,0,-,0</sub> |  | 0.1<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Cam Whitmore (DEN) | 63% | 7.9<br><sub>-,-,-,-,3</sub> | 4.0<br><sub>-,-,-,-,2</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 5.7 |
| Alpha Diallo (DEN) | 58% | 7.8<br><sub>-,9,5,-,3</sub> | 2.6<br><sub>-,3,3,-,0</sub> |  | 1.1<br><sub>-,2,1,-,0</sub> |  | 0.5<br><sub>-,0,1,-,0</sub> |  | 0.2<br><sub>-,1,1,-,0</sub> |  | 0.2 | 0.2 | 0.4 | 4.2 |
| DaRon Holmes II (DEN) | 58% | 6.7<br><sub>-,-,4,-,3</sub> | 2.6<br><sub>-,-,2,-,0</sub> |  | 1.2<br><sub>-,-,2,-,1</sub> |  | 0.4<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.1 | 0.2 | 0.3 | 4.3 |
| Ayo Dosunmu (MIN) | 99% | 35.5<br><sub>39,24,36,35,34</sub> | 19.0<br><sub>16,7,14,18,8</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>4,2,2,7,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.5<br><sub>4,1,6,4,6</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>2,1,0,3,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.1 | 0.5 | 2.2 | 27.8 |
| Jaden McDaniels (MIN) | 96% | 35.4<br><sub>39,32,36,36,33</sub> | 19.0<br><sub>24,13,9,22,22</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 6.1<br><sub>8,4,6,5,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 4.0<br><sub>4,0,2,3,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>2,1,0,2,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.7 | 2.2 | 29.1 |
| Rudy Gobert (MIN) | 96% | 33.4<br><sub>40,36,40,33,36</sub> | 11.9<br><sub>13,13,23,10,17</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 11.4<br><sub>10,14,18,13,14</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>1,6,3,5,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.0 | 1.6 | 26.1 |
| LaMelo Ball (MIN) | 99% | 33.2<br><sub>32,35,31,35,32</sub> | 22.5<br><sub>28,39,11,21,15</sub> | 21.5 · –<br><sub>o 44% · u 55%</sub> | 4.9<br><sub>3,4,5,6,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 7.6<br><sub>8,7,8,4,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>2,6,1,3,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.2 | 3.4 | 35.0 |
| Trey Lyles (MIN) | 99% | 27.8<br><sub>17,22,20,27,23</sub> | 10.6<br><sub>2,7,8,9,5</sub> |  | 6.4<br><sub>4,5,3,6,11</sub> |  | 1.8<br><sub>4,1,0,3,2</sub> |  | 1.6<br><sub>0,1,2,1,1</sub> |  | 0.7 | 0.5 | 0.9 | 18.8 |
| Donte DiVincenzo (MIN) | 100% | 26.4<br><sub>-,-,-,24,-</sub> | 11.9<br><sub>-,-,-,13,-</sub> |  | 3.4<br><sub>-,-,-,0,-</sub> |  | 3.2<br><sub>-,-,-,3,-</sub> |  | 2.2<br><sub>-,-,-,4,-</sub> |  | 1.1 | 0.3 | 1.4 | 18.5 |
| Zyon Pullin (MIN) | 96% | 19.9<br><sub>3,19,5,24,18</sub> | 7.5<br><sub>0,7,0,9,4</sub> |  | 2.4<br><sub>0,1,2,1,2</sub> |  | 2.9<br><sub>1,4,3,1,4</sub> |  | 0.2<br><sub>0,0,0,1,0</sub> |  | 0.6 | 0.1 | 1.0 | 12.8 |
| Jaylen Clark (MIN) | 63% | 18.1<br><sub>11,17,14,16,-</sub> | 5.8<br><sub>5,4,0,3,-</sub> |  | 2.6<br><sub>4,0,5,2,-</sub> |  | 1.1<br><sub>0,1,1,2,-</sub> |  | 0.7<br><sub>0,0,0,1,-</sub> |  | 0.9 | 0.2 | 0.5 | 9.6 |
| Cody Williams (MIN) | 48% | 15.1<br><sub>-,-,-,-,16</sub> | 4.0<br><sub>-,-,-,-,11</sub> |  | 2.0<br><sub>-,-,-,-,3</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,3</sub> |  | 0.5 | 0.3 | 0.6 | 6.8 |
| Isaiah Evans (MIN) | 43% | 14.1<br><sub>-,-,-,-,18</sub> | 5.6<br><sub>-,-,-,-,7</sub> |  | 2.3<br><sub>-,-,-,-,5</sub> |  | 0.9<br><sub>-,-,-,-,2</sub> |  | 0.7<br><sub>-,-,-,-,1</sub> |  | 0.5 | 0.5 | 0.5 | 8.9 |
| Johni Broome (MIN) | 86% | 12.7<br><sub>3,2,-,10,12</sub> | 4.0<br><sub>0,0,-,2,4</sub> |  | 3.5<br><sub>1,1,-,4,1</sub> |  | 0.7<br><sub>0,0,-,2,0</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.5 | 0.5 | 8.2 |
| Rocco Zikarsky (MIN) | 43% | 8.0<br><sub>-,-,3,-,-</sub> | 2.6<br><sub>-,-,0,-,-</sub> |  | 2.6<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.6 | 0.4 | 5.5 |

</details>

<details><summary>if Rui Hachimura plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray (DEN) | 99% | 34.8<br><sub>39,26,30,37,37</sub> | 25.6<br><sub>29,15,39,27,38</sub> | 25.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>7,3,7,3,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.5<br><sub>10,5,7,7,3</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>3,1,8,5,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.7 | 2.2 | 35.4 |
| Nikola Jokic (DEN) | 99% | 34.2<br><sub>37,29,30,36,30</sub> | 24.3<br><sub>18,13,14,22,24</sub> | 25.5 · –<br><sub>o 46% · u 54%</sub> | 10.2<br><sub>4,8,6,14,7</sub> | 10.5<br><sub>o 50% · u 50%</sub> | 9.2<br><sub>7,12,10,14,12</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>1,1,2,0,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.9 | 3.4 | 43.7 |
| Christian Braun (DEN) | 99% | 27.9<br><sub>33,19,18,30,20</sub> | 10.1<br><sub>9,4,9,13,9</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>5,4,2,3,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>4,1,2,0,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.0<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.0 | 0.4 | 0.9 | 16.0 |
| Rui Hachimura (DEN) | 100% | 27.4<br><sub>33,22,30,-,-</sub> | 11.8<br><sub>9,23,12,-,-</sub> | 13.5 · – | 4.8<br><sub>6,4,6,-,-</sub> | 5.5 | 1.1<br><sub>0,2,0,-,-</sub> |  | 1.5<br><sub>1,4,2,-,-</sub> | 1.5 | 0.7 | 0.3 | 0.9 | 17.8 |
| Cameron Johnson (DEN) | 99% | 26.9<br><sub>29,20,20,32,28</sub> | 11.2<br><sub>14,12,11,15,6</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>5,3,5,5,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>0,1,4,2,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.5<br><sub>2,2,1,1,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.3 | 0.9 | 16.5 |
| Derrick Jones Jr. (DEN) | 99% | 26.0<br><sub>21,18,23,33,29</sub> | 9.0<br><sub>12,9,12,10,7</sub> |  | 4.3<br><sub>3,11,4,8,4</sub> |  | 1.0<br><sub>1,0,1,0,0</sub> |  | 0.9<br><sub>2,1,1,1,1</sub> |  | 1.1 | 0.9 | 0.9 | 14.3 |
| Kris Dunn (DEN) | 99% | 21.3<br><sub>16,20,20,26,26</sub> | 5.0<br><sub>5,4,11,0,4</sub> |  | 3.0<br><sub>1,3,2,1,8</sub> |  | 3.0<br><sub>2,7,5,3,4</sub> |  | 0.5<br><sub>1,1,3,0,0</sub> |  | 1.7 | 0.3 | 0.9 | 11.0 |
| Julian Strawther (DEN) | 96% | 19.7<br><sub>9,17,21,25,25</sub> | 10.3<br><sub>0,13,15,19,18</sub> |  | 2.7<br><sub>2,3,6,3,3</sub> |  | 1.6<br><sub>1,1,2,2,3</sub> |  | 1.2<br><sub>0,1,3,2,1</sub> |  | 0.6 | 0.1 | 1.0 | 14.7 |
| Marvin Bagley III (DEN) | 99% | 14.5<br><sub>11,19,14,12,15</sub> | 6.7<br><sub>6,13,2,6,6</sub> |  | 3.9<br><sub>2,6,3,3,5</sub> |  | 0.7<br><sub>0,1,1,1,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.6 | 0.6 | 11.4 |
| Bryce Hopkins (DEN) | 64% | 11.9<br><sub>-,-,-,9,14</sub> | 3.8<br><sub>-,-,-,4,4</sub> |  | 2.7<br><sub>-,-,-,5,7</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.2 | 0.6 | 6.9 |
| Ryan Nembhard (DEN) | 67% | 7.6<br><sub>-,9,5,-,4</sub> | 2.7<br><sub>-,2,1,-,7</sub> |  | 0.8<br><sub>-,0,1,-,0</sub> |  | 1.4<br><sub>-,4,0,-,1</sub> |  | 0.1<br><sub>-,0,0,-,1</sub> |  | 0.3 | 0.1 | 0.6 | 4.9 |
| Tyus Jones (DEN) | 58% | 6.9<br><sub>-,5,3,-,3</sub> | 1.9<br><sub>-,0,1,-,0</sub> |  | 0.7<br><sub>-,2,0,-,0</sub> |  | 1.1<br><sub>-,1,0,-,0</sub> |  | 0.1<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.7 |
| Cam Whitmore (DEN) | 63% | 6.8<br><sub>-,-,-,-,3</sub> | 3.8<br><sub>-,-,-,-,2</sub> |  | 1.2<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 5.3 |
| Alpha Diallo (DEN) | 58% | 6.2<br><sub>-,9,5,-,3</sub> | 2.2<br><sub>-,3,3,-,0</sub> |  | 1.0<br><sub>-,2,1,-,0</sub> |  | 0.4<br><sub>-,0,1,-,0</sub> |  | 0.1<br><sub>-,1,1,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 3.6 |
| DaRon Holmes II (DEN) | 58% | 6.0<br><sub>-,-,4,-,3</sub> | 2.6<br><sub>-,-,2,-,0</sub> |  | 1.1<br><sub>-,-,2,-,1</sub> |  | 0.4<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.1 | 0.1 | 0.3 | 4.1 |
| Ayo Dosunmu (MIN) | 99% | 36.5<br><sub>39,24,36,35,34</sub> | 20.5<br><sub>16,7,14,18,8</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>4,2,2,7,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.0<br><sub>4,1,6,4,6</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>2,1,0,3,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.2 | 0.5 | 2.4 | 29.9 |
| Jaden McDaniels (MIN) | 96% | 36.4<br><sub>39,32,36,36,33</sub> | 21.1<br><sub>24,13,9,22,22</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 6.3<br><sub>8,4,6,5,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 4.2<br><sub>4,0,2,3,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>2,1,0,2,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.7 | 2.4 | 31.6 |
| LaMelo Ball (MIN) | 99% | 34.2<br><sub>32,35,31,35,32</sub> | 22.7<br><sub>28,39,11,21,15</sub> | 21.5 · –<br><sub>o 44% · u 55%</sub> | 5.0<br><sub>3,4,5,6,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 8.0<br><sub>8,7,8,4,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>2,6,1,3,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.2 | 3.8 | 35.7 |
| Rudy Gobert (MIN) | 96% | 34.0<br><sub>40,36,40,33,36</sub> | 13.1<br><sub>13,13,23,10,17</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 11.5<br><sub>10,14,18,13,14</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>1,6,3,5,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.0 | 1.6 | 27.6 |
| Trey Lyles (MIN) | 99% | 30.1<br><sub>17,22,20,27,23</sub> | 11.8<br><sub>2,7,8,9,5</sub> |  | 6.8<br><sub>4,5,3,6,11</sub> |  | 2.0<br><sub>4,1,0,3,2</sub> |  | 1.8<br><sub>0,1,2,1,1</sub> |  | 0.7 | 0.5 | 1.1 | 20.6 |
| Zyon Pullin (MIN) | 96% | 24.2<br><sub>3,19,5,24,18</sub> | 9.1<br><sub>0,7,0,9,4</sub> |  | 3.0<br><sub>0,1,2,1,2</sub> |  | 3.7<br><sub>1,4,3,1,4</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.7 | 0.1 | 1.1 | 15.8 |
| Jaylen Clark (MIN) | 63% | 21.6<br><sub>11,17,14,16,-</sub> | 6.9<br><sub>5,4,0,3,-</sub> |  | 3.0<br><sub>4,0,5,2,-</sub> |  | 1.4<br><sub>0,1,1,2,-</sub> |  | 0.8<br><sub>0,0,0,1,-</sub> |  | 1.0 | 0.2 | 0.7 | 11.3 |
| Isaiah Evans (MIN) | 43% | 17.0<br><sub>-,-,-,-,18</sub> | 6.5<br><sub>-,-,-,-,7</sub> |  | 2.7<br><sub>-,-,-,-,5</sub> |  | 1.1<br><sub>-,-,-,-,2</sub> |  | 0.9<br><sub>-,-,-,-,1</sub> |  | 0.6 | 0.6 | 0.5 | 10.2 |
| Cody Williams (MIN) | 48% | 17.0<br><sub>-,-,-,-,16</sub> | 4.6<br><sub>-,-,-,-,11</sub> |  | 2.3<br><sub>-,-,-,-,3</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,3</sub> |  | 0.5 | 0.3 | 0.6 | 7.7 |
| Johni Broome (MIN) | 86% | 15.1<br><sub>3,2,-,10,12</sub> | 4.6<br><sub>0,0,-,2,4</sub> |  | 4.0<br><sub>1,1,-,4,1</sub> |  | 0.8<br><sub>0,0,-,2,0</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.5 | 0.6 | 0.6 | 9.4 |
| Rocco Zikarsky (MIN) | 43% | 9.7<br><sub>-,-,3,-,-</sub> | 3.0<br><sub>-,-,0,-,-</sub> |  | 3.1<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.8 | 0.4 | 6.6 |

</details>

<details><summary>if Jonathan Kuminga plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray (DEN) | 99% | 36.4<br><sub>39,26,30,37,37</sub> | 27.0<br><sub>29,15,39,27,38</sub> | 25.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>7,3,7,3,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.7<br><sub>10,5,7,7,3</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>3,1,8,5,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.7 | 2.3 | 37.0 |
| Nikola Jokic (DEN) | 99% | 35.9<br><sub>37,29,30,36,30</sub> | 25.6<br><sub>18,13,14,22,24</sub> | 25.5 · –<br><sub>o 46% · u 54%</sub> | 10.6<br><sub>4,8,6,14,7</sub> | 10.5<br><sub>o 50% · u 50%</sub> | 9.4<br><sub>7,12,10,14,12</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>1,1,2,0,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.5 | 0.9 | 3.4 | 45.5 |
| Christian Braun (DEN) | 99% | 29.9<br><sub>33,19,18,30,20</sub> | 10.8<br><sub>9,4,9,13,9</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>5,4,2,3,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>4,1,2,0,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.1<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.1 | 0.4 | 1.0 | 17.1 |
| Cameron Johnson (DEN) | 99% | 29.3<br><sub>29,20,20,32,28</sub> | 12.6<br><sub>14,12,11,15,6</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>5,3,5,5,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>0,1,4,2,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.7<br><sub>2,2,1,1,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.4 | 1.0 | 18.4 |
| Derrick Jones Jr. (DEN) | 99% | 28.8<br><sub>21,18,23,33,29</sub> | 10.0<br><sub>12,9,12,10,7</sub> |  | 4.9<br><sub>3,11,4,8,4</sub> |  | 1.0<br><sub>1,0,1,0,0</sub> |  | 1.0<br><sub>2,1,1,1,1</sub> |  | 1.2 | 1.0 | 1.0 | 15.8 |
| Kris Dunn (DEN) | 99% | 23.9<br><sub>16,20,20,26,26</sub> | 5.5<br><sub>5,4,11,0,4</sub> |  | 3.4<br><sub>1,3,2,1,8</sub> |  | 3.2<br><sub>2,7,5,3,4</sub> |  | 0.6<br><sub>1,1,3,0,0</sub> |  | 1.9 | 0.3 | 0.9 | 12.1 |
| Julian Strawther (DEN) | 96% | 22.2<br><sub>9,17,21,25,25</sub> | 11.7<br><sub>0,13,15,19,18</sub> |  | 3.0<br><sub>2,3,6,3,3</sub> |  | 1.7<br><sub>1,1,2,2,3</sub> |  | 1.5<br><sub>0,1,3,2,1</sub> |  | 0.7 | 0.2 | 1.2 | 16.4 |
| Marvin Bagley III (DEN) | 99% | 15.9<br><sub>11,19,14,12,15</sub> | 7.1<br><sub>6,13,2,6,6</sub> |  | 4.2<br><sub>2,6,3,3,5</sub> |  | 0.7<br><sub>0,1,1,1,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.6 | 0.6 | 12.1 |
| Bryce Hopkins (DEN) | 64% | 14.3<br><sub>-,-,-,9,14</sub> | 4.5<br><sub>-,-,-,4,4</sub> |  | 3.2<br><sub>-,-,-,5,7</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.2 | 0.7 | 8.0 |
| Ryan Nembhard (DEN) | 67% | 11.1<br><sub>-,9,5,-,4</sub> | 3.8<br><sub>-,2,1,-,7</sub> |  | 1.2<br><sub>-,0,1,-,0</sub> |  | 1.9<br><sub>-,4,0,-,1</sub> |  | 0.2<br><sub>-,0,0,-,1</sub> |  | 0.4 | 0.1 | 0.7 | 6.9 |
| Tyus Jones (DEN) | 58% | 8.3<br><sub>-,5,3,-,3</sub> | 2.0<br><sub>-,0,1,-,0</sub> |  | 0.9<br><sub>-,2,0,-,0</sub> |  | 1.2<br><sub>-,1,0,-,0</sub> |  | 0.1<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Cam Whitmore (DEN) | 63% | 7.9<br><sub>-,-,-,-,3</sub> | 3.9<br><sub>-,-,-,-,2</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 5.6 |
| Alpha Diallo (DEN) | 58% | 7.8<br><sub>-,9,5,-,3</sub> | 2.6<br><sub>-,3,3,-,0</sub> |  | 1.2<br><sub>-,2,1,-,0</sub> |  | 0.5<br><sub>-,0,1,-,0</sub> |  | 0.2<br><sub>-,1,1,-,0</sub> |  | 0.2 | 0.2 | 0.4 | 4.2 |
| DaRon Holmes II (DEN) | 58% | 6.7<br><sub>-,-,4,-,3</sub> | 2.6<br><sub>-,-,2,-,0</sub> |  | 1.2<br><sub>-,-,2,-,1</sub> |  | 0.4<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.1 | 0.2 | 0.3 | 4.3 |
| Ayo Dosunmu (MIN) | 99% | 35.5<br><sub>39,24,36,35,34</sub> | 18.7<br><sub>16,7,14,18,8</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>4,2,2,7,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.7<br><sub>4,1,6,4,6</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>2,1,0,3,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.1 | 0.5 | 2.1 | 27.6 |
| Jaden McDaniels (MIN) | 96% | 35.1<br><sub>39,32,36,36,33</sub> | 18.9<br><sub>24,13,9,22,22</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 5.9<br><sub>8,4,6,5,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>4,0,2,3,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>2,1,0,2,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.7 | 2.2 | 28.7 |
| LaMelo Ball (MIN) | 99% | 33.4<br><sub>32,35,31,35,32</sub> | 21.3<br><sub>28,39,11,21,15</sub> | 21.5 · –<br><sub>o 44% · u 55%</sub> | 4.8<br><sub>3,4,5,6,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 7.6<br><sub>8,7,8,4,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>2,6,1,3,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.2 | 3.4 | 33.6 |
| Rudy Gobert (MIN) | 96% | 33.4<br><sub>40,36,40,33,36</sub> | 11.8<br><sub>13,13,23,10,17</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 11.1<br><sub>10,14,18,13,14</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>1,6,3,5,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.0 | 1.5 | 25.6 |
| Jonathan Kuminga (MIN) | 100% | 31.7<br><sub>37,29,37,-,17</sub> | 15.7<br><sub>20,7,23,-,11</sub> |  | 5.4<br><sub>7,6,8,-,4</sub> |  | 2.7<br><sub>1,3,2,-,3</sub> |  | 1.4<br><sub>3,0,2,-,0</sub> |  | 0.9 | 0.5 | 1.9 | 23.9 |
| Trey Lyles (MIN) | 99% | 25.7<br><sub>17,22,20,27,23</sub> | 9.4<br><sub>2,7,8,9,5</sub> |  | 5.9<br><sub>4,5,3,6,11</sub> |  | 1.6<br><sub>4,1,0,3,2</sub> |  | 1.4<br><sub>0,1,2,1,1</sub> |  | 0.6 | 0.5 | 0.9 | 16.9 |
| Zyon Pullin (MIN) | 96% | 20.5<br><sub>3,19,5,24,18</sub> | 7.8<br><sub>0,7,0,9,4</sub> |  | 2.4<br><sub>0,1,2,1,2</sub> |  | 3.1<br><sub>1,4,3,1,4</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.7 | 0.1 | 1.0 | 13.3 |
| Jaylen Clark (MIN) | 63% | 17.6<br><sub>11,17,14,16,-</sub> | 5.6<br><sub>5,4,0,3,-</sub> |  | 2.5<br><sub>4,0,5,2,-</sub> |  | 1.2<br><sub>0,1,1,2,-</sub> |  | 0.6<br><sub>0,0,0,1,-</sub> |  | 0.9 | 0.1 | 0.5 | 9.2 |
| Cody Williams (MIN) | 48% | 13.1<br><sub>-,-,-,-,16</sub> | 3.5<br><sub>-,-,-,-,11</sub> |  | 1.8<br><sub>-,-,-,-,3</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,3</sub> |  | 0.4 | 0.3 | 0.6 | 5.9 |
| Isaiah Evans (MIN) | 43% | 12.1<br><sub>-,-,-,-,18</sub> | 4.8<br><sub>-,-,-,-,7</sub> |  | 2.1<br><sub>-,-,-,-,5</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> |  | 0.6<br><sub>-,-,-,-,1</sub> |  | 0.4 | 0.4 | 0.4 | 7.7 |
| Johni Broome (MIN) | 86% | 12.0<br><sub>3,2,-,10,12</sub> | 3.7<br><sub>0,0,-,2,4</sub> |  | 3.3<br><sub>1,1,-,4,1</sub> |  | 0.6<br><sub>0,0,-,2,0</sub> |  | 0.1<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.5 | 0.5 | 7.6 |
| Rocco Zikarsky (MIN) | 43% | 7.8<br><sub>-,-,3,-,-</sub> | 2.6<br><sub>-,-,0,-,-</sub> |  | 2.5<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.6 | 0.4 | 5.5 |

</details>

<details><summary>if Bones Hyland plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray (DEN) | 99% | 36.4<br><sub>39,26,30,37,37</sub> | 26.9<br><sub>29,15,39,27,38</sub> | 25.5 · –<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>7,3,7,3,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.6<br><sub>10,5,7,7,3</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>3,1,8,5,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.7 | 2.3 | 37.1 |
| Nikola Jokic (DEN) | 99% | 36.0<br><sub>37,29,30,36,30</sub> | 25.5<br><sub>18,13,14,22,24</sub> | 25.5 · –<br><sub>o 46% · u 54%</sub> | 10.6<br><sub>4,8,6,14,7</sub> | 10.5<br><sub>o 50% · u 50%</sub> | 9.4<br><sub>7,12,10,14,12</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>1,1,2,0,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.5 | 0.9 | 3.4 | 45.5 |
| Christian Braun (DEN) | 99% | 29.8<br><sub>33,19,18,30,20</sub> | 10.8<br><sub>9,4,9,13,9</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>5,4,2,3,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>4,1,2,0,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.1<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.1 | 0.4 | 1.0 | 17.0 |
| Cameron Johnson (DEN) | 99% | 29.2<br><sub>29,20,20,32,28</sub> | 12.7<br><sub>14,12,11,15,6</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>5,3,5,5,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>0,1,4,2,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.7<br><sub>2,2,1,1,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.4 | 1.0 | 18.4 |
| Derrick Jones Jr. (DEN) | 99% | 28.8<br><sub>21,18,23,33,29</sub> | 10.0<br><sub>12,9,12,10,7</sub> |  | 4.8<br><sub>3,11,4,8,4</sub> |  | 1.0<br><sub>1,0,1,0,0</sub> |  | 1.0<br><sub>2,1,1,1,1</sub> |  | 1.2 | 1.0 | 1.0 | 15.8 |
| Kris Dunn (DEN) | 99% | 24.0<br><sub>16,20,20,26,26</sub> | 5.5<br><sub>5,4,11,0,4</sub> |  | 3.5<br><sub>1,3,2,1,8</sub> |  | 3.2<br><sub>2,7,5,3,4</sub> |  | 0.5<br><sub>1,1,3,0,0</sub> |  | 1.9 | 0.3 | 0.9 | 12.2 |
| Julian Strawther (DEN) | 96% | 22.2<br><sub>9,17,21,25,25</sub> | 11.8<br><sub>0,13,15,19,18</sub> |  | 3.0<br><sub>2,3,6,3,3</sub> |  | 1.8<br><sub>1,1,2,2,3</sub> |  | 1.5<br><sub>0,1,3,2,1</sub> |  | 0.7 | 0.2 | 1.2 | 16.5 |
| Marvin Bagley III (DEN) | 99% | 15.9<br><sub>11,19,14,12,15</sub> | 7.1<br><sub>6,13,2,6,6</sub> |  | 4.3<br><sub>2,6,3,3,5</sub> |  | 0.7<br><sub>0,1,1,1,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.6 | 0.6 | 12.1 |
| Bryce Hopkins (DEN) | 64% | 14.4<br><sub>-,-,-,9,14</sub> | 4.5<br><sub>-,-,-,4,4</sub> |  | 3.2<br><sub>-,-,-,5,7</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.2 | 0.7 | 8.1 |
| Ryan Nembhard (DEN) | 67% | 11.1<br><sub>-,9,5,-,4</sub> | 3.8<br><sub>-,2,1,-,7</sub> |  | 1.2<br><sub>-,0,1,-,0</sub> |  | 1.9<br><sub>-,4,0,-,1</sub> |  | 0.2<br><sub>-,0,0,-,1</sub> |  | 0.4 | 0.1 | 0.8 | 7.0 |
| Tyus Jones (DEN) | 58% | 8.5<br><sub>-,5,3,-,3</sub> | 2.1<br><sub>-,0,1,-,0</sub> |  | 0.9<br><sub>-,2,0,-,0</sub> |  | 1.3<br><sub>-,1,0,-,0</sub> |  | 0.1<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.2 |
| Cam Whitmore (DEN) | 63% | 7.9<br><sub>-,-,-,-,3</sub> | 3.9<br><sub>-,-,-,-,2</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 5.6 |
| Alpha Diallo (DEN) | 58% | 7.7<br><sub>-,9,5,-,3</sub> | 2.5<br><sub>-,3,3,-,0</sub> |  | 1.1<br><sub>-,2,1,-,0</sub> |  | 0.5<br><sub>-,0,1,-,0</sub> |  | 0.2<br><sub>-,1,1,-,0</sub> |  | 0.2 | 0.2 | 0.4 | 4.1 |
| DaRon Holmes II (DEN) | 58% | 6.7<br><sub>-,-,4,-,3</sub> | 2.6<br><sub>-,-,2,-,0</sub> |  | 1.3<br><sub>-,-,2,-,1</sub> |  | 0.4<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.1 | 0.2 | 0.3 | 4.3 |
| Jaden McDaniels (MIN) | 96% | 35.8<br><sub>39,32,36,36,33</sub> | 18.7<br><sub>24,13,9,22,22</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 6.2<br><sub>8,4,6,5,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>4,0,2,3,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>2,1,0,2,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.8 | 2.1 | 28.7 |
| Ayo Dosunmu (MIN) | 99% | 35.7<br><sub>39,24,36,35,34</sub> | 18.4<br><sub>16,7,14,18,8</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>4,2,2,7,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.5<br><sub>4,1,6,4,6</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>2,1,0,3,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.1 | 0.5 | 2.1 | 27.3 |
| Rudy Gobert (MIN) | 96% | 33.8<br><sub>40,36,40,33,36</sub> | 11.5<br><sub>13,13,23,10,17</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 11.5<br><sub>10,14,18,13,14</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>1,6,3,5,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.0 | 1.5 | 25.6 |
| LaMelo Ball (MIN) | 99% | 33.4<br><sub>32,35,31,35,32</sub> | 20.9<br><sub>28,39,11,21,15</sub> | 21.5 · –<br><sub>o 44% · u 55%</sub> | 4.8<br><sub>3,4,5,6,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 7.3<br><sub>8,7,8,4,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>2,6,1,3,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.2 | 3.3 | 33.1 |
| Trey Lyles (MIN) | 99% | 28.2<br><sub>17,22,20,27,23</sub> | 10.1<br><sub>2,7,8,9,5</sub> |  | 6.5<br><sub>4,5,3,6,11</sub> |  | 1.7<br><sub>4,1,0,3,2</sub> |  | 1.5<br><sub>0,1,2,1,1</sub> |  | 0.7 | 0.5 | 0.9 | 18.4 |
| Bones Hyland (MIN) | 100% | 25.8<br><sub>19,-,19,-,-</sub> | 16.8<br><sub>8,-,16,-,-</sub> |  | 3.2<br><sub>0,-,3,-,-</sub> |  | 4.5<br><sub>7,-,1,-,-</sub> |  | 3.0<br><sub>1,-,4,-,-</sub> |  | 1.0 | 0.3 | 1.9 | 24.4 |
| Zyon Pullin (MIN) | 96% | 19.9<br><sub>3,19,5,24,18</sub> | 7.3<br><sub>0,7,0,9,4</sub> |  | 2.4<br><sub>0,1,2,1,2</sub> |  | 2.9<br><sub>1,4,3,1,4</sub> |  | 0.2<br><sub>0,0,0,1,0</sub> |  | 0.6 | 0.1 | 1.0 | 12.6 |
| Jaylen Clark (MIN) | 63% | 18.1<br><sub>11,17,14,16,-</sub> | 5.7<br><sub>5,4,0,3,-</sub> |  | 2.6<br><sub>4,0,5,2,-</sub> |  | 1.1<br><sub>0,1,1,2,-</sub> |  | 0.7<br><sub>0,0,0,1,-</sub> |  | 0.9 | 0.2 | 0.5 | 9.4 |
| Cody Williams (MIN) | 48% | 14.9<br><sub>-,-,-,-,16</sub> | 4.0<br><sub>-,-,-,-,11</sub> |  | 2.0<br><sub>-,-,-,-,3</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,3</sub> |  | 0.5 | 0.3 | 0.6 | 6.8 |
| Isaiah Evans (MIN) | 43% | 13.7<br><sub>-,-,-,-,18</sub> | 5.4<br><sub>-,-,-,-,7</sub> |  | 2.3<br><sub>-,-,-,-,5</sub> |  | 0.9<br><sub>-,-,-,-,2</sub> |  | 0.7<br><sub>-,-,-,-,1</sub> |  | 0.5 | 0.5 | 0.4 | 8.5 |
| Johni Broome (MIN) | 86% | 12.8<br><sub>3,2,-,10,12</sub> | 3.9<br><sub>0,0,-,2,4</sub> |  | 3.6<br><sub>1,1,-,4,1</sub> |  | 0.7<br><sub>0,0,-,2,0</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.5 | 0.5 | 8.2 |
| Rocco Zikarsky (MIN) | 43% | 8.2<br><sub>-,-,3,-,-</sub> | 2.7<br><sub>-,-,0,-,-</sub> |  | 2.6<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.6 | 0.4 | 5.7 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-28/`._
