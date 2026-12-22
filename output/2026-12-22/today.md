# NBA model · Tue 22 Dec 2026 (US date)

Updated **Wed 23 Dec, 06:09 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-22/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander AST over 9.5 (10+) | DET @ OKC | draftkings | 13.20 | 10.79 | 5.97 | 16.8% | 7.1% | 9.3% | +22.4% | +121.3% | 0.5% |
| Trae Young AST over 13.5 (14+) | TOR @ WAS | draftkings | 15.00 | 12.38 | 6.94 | 14.4% | 6.2% | 8.1% | +21.2% | +116.2% | 0.4% |
| Anthony Davis AST over 5.5 (6+) | TOR @ WAS | draftkings | 14.60 | 12.85 | 8.00 | 12.5% | 6.4% | 7.8% | +13.6% | +82.6% | 0.2% |
| Trae Young AST over 11.5 (12+) | TOR @ WAS | draftkings | 6.38 | 5.62 | 3.50 | 28.5% | 14.6% | 17.8% | +13.5% | +82.1% | 0.6% |
| Trae Young PRA over 44.5 (45+) | TOR @ WAS | draftkings | 20.80 | 18.42 | 11.58 | 8.6% | 4.5% | 5.4% | +12.9% | +79.5% | 0.2% |
| Shai Gilgeous-Alexander AST over 11.5 (12+) | DET @ OKC | draftkings | 29.00 | 25.71 | 16.24 | 6.2% | 3.2% | 3.9% | +12.7% | +78.5% | 0.1% |
| Trae Young PA over 39.5 (40+) | TOR @ WAS | draftkings | 15.60 | 13.87 | 8.78 | 11.4% | 6.0% | 7.2% | +12.5% | +77.6% | 0.2% |
| Trae Young PRA over 39.5 (40+) | TOR @ WAS | draftkings | 9.90 | 8.87 | 5.71 | 17.5% | 9.4% | 11.3% | +11.6% | +73.5% | 0.3% |
| Trae Young PA over 34.5 (35+) | TOR @ WAS | draftkings | 6.99 | 6.44 | 4.36 | 22.9% | 13.4% | 15.5% | +8.6% | +60.4% | 0.4% |
| Anthony Davis PR over 49.5 (50+) | TOR @ WAS | draftkings | 11.00 | 10.35 | 7.32 | 13.7% | 8.5% | 9.7% | +6.3% | +50.3% | 0.2% |
| Trae Young PRA over 34.5 (35+) | TOR @ WAS | draftkings | 4.52 | 4.27 | 3.04 | 32.9% | 20.7% | 23.4% | +5.9% | +48.7% | 0.4% |
| Anthony Davis PR over 54.5 (55+) | TOR @ WAS | draftkings | 20.40 | 19.27 | 13.76 | 7.3% | 4.6% | 5.2% | +5.9% | +48.3% | 0.1% |
| Immanuel Quickley AST over 11.5 (12+) | TOR @ WAS | draftkings | 11.20 | 10.64 | 7.68 | 13.0% | 8.3% | 9.4% | +5.3% | +45.9% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Anthony Davis AST over 3.5 (4+) | TOR @ WAS | draftkings | 3.74 | 3.52 | 2.48 | 40.3% | 25.0% | 28.4% | +6.4% | +50.6% | 0.6% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| TOR @ WAS | Wed 23 Dec 11:00 | 113.6–109.7 | TOR 61% | 1.65 / 2.55 | WAS +4.5 | 222.5 | WAS -1.5 covers 36%; o221.5 53% |
| DET @ OKC | Wed 23 Dec 12:00 | 110.1–112.1 | DET 45% | 2.25 / 1.80 | OKC -2.5 | 222.5 | OKC -1.5 covers 52%; o218.5 58% |
| DAL @ GSW | Wed 23 Dec 14:30 | 112.4–112.2 | DAL 50% | 1.98 / 2.02 | GSW +0.5 | 224.5 | GSW -2.5 covers 43%; o227.5 44% |

### TOR @ WAS
Out: Justin Champagnie (WAS), Tristan Vukcevic (WAS), Jamir Watkins (WAS), Scottie Barnes (TOR), Trayce Jackson-Davis (TOR), Kawhi Leonard (TOR)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 113.6–109.7 | TOR 61% | 1.65 / 2.55 | WAS +4.5 | 222.5 | WAS -1.5 covers 36%; o221.5 53% |
| Expected (weighted by chance each plays) | 113.8–109.9 | TOR 61% | 1.65 / 2.53 | WAS +4.5 | 223.5 | WAS -1.5 covers 36%; o221.5 55% |
| if Jakob Poeltl plays | 113.6–109.1 | TOR 62% | 1.60 / 2.66 | WAS +4.5 | 222.5 | WAS -1.5 covers 35%; o221.5 52% |
| if Will Riley plays | 113.9–109.8 | TOR 61% | 1.63 / 2.58 | WAS +4.5 | 223.5 | WAS -1.5 covers 36%; o221.5 54% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tre Johnson (WAS) | Questionable | 55% | 14.9 | 6.2 | 1.4 | 0.7 | 0.9 | 0.4 | 0.1 | 0.7 | 8.3 | small |
| Jakob Poeltl (TOR) | Questionable | 55% | 25.5 | 12.4 | 7.9 | 2.2 | 0.0 | 1.1 | 1.0 | 1.4 | 22.5 | full tables below |
| Kevin McCullar Jr. (TOR) | Day-To-Day | 70% | 8.9 | 2.9 | 1.6 | 0.9 | 0.2 | 0.5 | 0.1 | 0.5 | 5.4 | small |
| Will Riley (WAS) | Questionable | 55% | 20.1 | 7.4 | 2.2 | 1.2 | 0.8 | 0.6 | 0.1 | 0.9 | 10.7 | full tables below |

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett | 99% | 35.6<br><sub>29,-,33,39,36</sub> | 25.5<br><sub>16,-,17,19,16</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 6.4<br><sub>2,-,4,8,9</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>5,-,2,6,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>2,-,2,0,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.4 | 2.8 | 36.8 |
| Immanuel Quickley | 98% | 33.6<br><sub>33,32,28,38,29</sub> | 20.0<br><sub>12,17,9,30,18</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>5,5,5,1,1</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 7.9<br><sub>11,2,6,6,7</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>1,0,1,4,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.1 | 1.9 | 32.1 |
| Ja'Kobe Walter | 99% | 33.4<br><sub>36,30,32,34,32</sub> | 13.5<br><sub>21,2,12,16,17</sub> |  | 4.3<br><sub>6,3,2,8,3</sub> |  | 2.6<br><sub>1,2,4,3,2</sub> |  | 2.2<br><sub>3,0,3,3,3</sub> |  | 1.5 | 0.2 | 1.0 | 20.4 |
| Allen Graves | 99% | 29.8<br><sub>13,15,32,27,30</sub> | 9.6<br><sub>0,7,4,12,4</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 6.2<br><sub>3,2,7,9,6</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 1.3<br><sub>0,0,0,1,1</sub> |  | 1.1<br><sub>0,1,0,1,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.1 | 0.4 | 1.0 | 17.1 |
| Collin Murray-Boyles | 86% | 29.6<br><sub>-,-,-,28,31</sub> | 14.4<br><sub>-,-,-,17,20</sub> | 14.5 · –<br><sub>o 45% · u 55%</sub> | 6.8<br><sub>-,-,-,7,8</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>-,-,-,6,6</sub> |  | 0.6<br><sub>-,-,-,1,0</sub> |  | 1.7 | 1.7 | 1.9 | 24.1 |
| Jamal Shead | 99% | 26.7<br><sub>20,18,20,31,27</sub> | 9.7<br><sub>9,3,3,4,11</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>1,0,3,1,0</sub> |  | 6.7<br><sub>3,0,8,8,5</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 1.0<br><sub>1,1,0,0,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 1.1 | 0.2 | 1.7 | 18.5 |
| Jamison Battle | 67% | 25.7<br><sub>17,30,-,-,22</sub> | 11.9<br><sub>7,15,-,-,10</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 4.5<br><sub>4,11,-,-,6</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.1<br><sub>1,2,-,-,1</sub> |  | 2.2<br><sub>1,2,-,-,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.6 | 0.1 | 0.8 | 17.5 |
| Alijah Martin | 93% | 17.5<br><sub>17,16,16,17,15</sub> | 6.8<br><sub>5,3,3,9,6</sub> |  | 2.8<br><sub>4,3,4,3,5</sub> |  | 1.2<br><sub>1,1,0,1,1</sub> |  | 0.6<br><sub>1,1,0,1,1</sub> |  | 0.7 | 0.2 | 0.9 | 10.8 |
| Malachi Smith | 80% | 14.5<br><sub>-,15,13,8,6</sub> | 4.7<br><sub>-,8,6,0,0</sub> |  | 2.1<br><sub>-,2,1,1,0</sub> |  | 1.6<br><sub>-,1,0,0,0</sub> |  | 0.4<br><sub>-,2,1,0,0</sub> |  | 0.6 | 0.2 | 0.5 | 8.4 |
| Nate Bittle | 64% | 13.0<br><sub>7,11,7,-,12</sub> | 5.4<br><sub>2,3,0,-,6</sub> |  | 2.9<br><sub>1,0,3,-,4</sub> |  | 0.7<br><sub>0,1,1,-,1</sub> |  | 0.6<br><sub>0,1,0,-,0</sub> |  | 0.4 | 0.7 | 0.6 | 9.0 |
| Kyle Anderson | 52% | 11.3<br><sub>-,5,2,3,-</sub> | 3.2<br><sub>-,2,0,0,-</sub> |  | 2.1<br><sub>-,1,1,0,-</sub> |  | 1.9<br><sub>-,1,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.5 | 0.4 | 0.5 | 7.2 |
| Tyreke Key | 35% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |

</details>

<details><summary>WAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Dybantsa | 99% | 37.5<br><sub>35,34,32,36,37</sub> | 17.8<br><sub>12,15,19,18,10</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 7.7<br><sub>10,4,5,6,9</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>1,4,4,2,6</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>0,3,1,3,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.6 | 2.8 | 29.1 |
| Anthony Davis | 99% | 37.2<br><sub>32,33,38,-,35</sub> | 25.0<br><sub>12,25,31,-,23</sub> | 23.5 · –<br><sub>o 49% · u 51%</sub> | 12.5<br><sub>11,13,19,-,9</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>2,1,3,-,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.6<br><sub>0,0,1,-,0</sub> | 0.5<br><sub>o 43% · u 57%</sub> | 1.2 | 2.0 | 2.4 | 40.9 |
| Trae Young | 99% | 36.9<br><sub>34,31,36,33,37</sub> | 19.8<br><sub>16,17,17,13,21</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>1,3,2,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 9.6<br><sub>4,6,12,10,9</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>2,2,0,2,5</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 1.1 | 0.2 | 3.5 | 32.2 |
| Kyshawn George | 99% | 35.6<br><sub>33,31,29,34,33</sub> | 17.0<br><sub>12,5,9,18,18</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>7,9,2,6,3</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 4.3<br><sub>5,4,1,6,1</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>2,0,0,2,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2 | 1.2 | 2.8 | 26.5 |
| Alex Sarr | 99% | 28.2<br><sub>27,31,18,29,28</sub> | 11.5<br><sub>13,17,5,18,11</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 6.6<br><sub>4,4,8,5,9</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>4,2,1,2,2</sub> |  | 1.4<br><sub>1,3,0,3,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.7 | 1.8 | 1.3 | 19.9 |
| Bilal Coulibaly | 99% | 24.2<br><sub>22,12,24,20,17</sub> | 7.2<br><sub>7,0,6,6,2</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>2,1,3,4,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.3<br><sub>0,1,1,0,1</sub> |  | 0.7<br><sub>1,0,0,0,0</sub> |  | 1.0 | 0.7 | 1.0 | 12.0 |
| Bub Carrington | 67% | 15.8<br><sub>-,17,14,6,15</sub> | 5.4<br><sub>-,5,9,3,8</sub> |  | 1.7<br><sub>-,0,4,1,2</sub> |  | 1.8<br><sub>-,0,1,1,0</sub> |  | 0.8<br><sub>-,1,3,1,2</sub> |  | 0.4 | 0.1 | 1.1 | 8.9 |
| Khris Middleton | 96% | 15.8<br><sub>21,5,13,16,13</sub> | 4.8<br><sub>2,1,3,5,2</sub> |  | 2.2<br><sub>6,0,0,0,3</sub> |  | 1.3<br><sub>3,0,1,2,0</sub> |  | 0.5<br><sub>0,0,1,1,0</sub> |  | 0.6 | 0.1 | 1.0 | 8.3 |
| Deandre Ayton | 52% | 14.0<br><sub>-,-,-,20,-</sub> | 4.3<br><sub>-,-,-,8,-</sub> |  | 4.5<br><sub>-,-,-,11,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.5 | 0.6 | 9.3 |
| Anthony Gill | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.0 |
| Tre Mann | 52% | 7.6<br><sub>-,3,-,-,3</sub> | 2.6<br><sub>-,0,-,-,3</sub> |  | 1.0<br><sub>-,1,-,-,0</sub> |  | 0.7<br><sub>-,1,-,-,0</sub> |  | 0.2<br><sub>-,0,-,-,1</sub> |  | 0.3 | 0.1 | 0.5 | 4.3 |
| John Ukomadu | 47% | 7.4<br><sub>-,3,-,-,-</sub> | 2.3<br><sub>-,1,-,-,-</sub> |  | 1.9<br><sub>-,1,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.7 |
| Felix Okpara | 52% | 6.9<br><sub>-,3,-,-,-</sub> | 3.0<br><sub>-,4,-,-,-</sub> |  | 1.7<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.1 | 0.2 | 0.4 | 5.2 |

</details>

<details><summary>if Jakob Poeltl plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett (TOR) | 99% | 34.0<br><sub>29,-,33,39,36</sub> | 23.0<br><sub>16,-,17,19,16</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>2,-,4,8,9</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>5,-,2,6,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>2,-,2,0,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.4 | 2.6 | 33.7 |
| Immanuel Quickley (TOR) | 98% | 32.0<br><sub>33,32,28,38,29</sub> | 18.5<br><sub>12,17,9,30,18</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>5,5,5,1,1</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 7.6<br><sub>11,2,6,6,7</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 2.4<br><sub>1,0,1,4,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.1 | 1.8 | 30.0 |
| Ja'Kobe Walter (TOR) | 99% | 31.5<br><sub>36,30,32,34,32</sub> | 12.1<br><sub>21,2,12,16,17</sub> |  | 4.0<br><sub>6,3,2,8,3</sub> |  | 2.5<br><sub>1,2,4,3,2</sub> |  | 1.9<br><sub>3,0,3,3,3</sub> |  | 1.4 | 0.2 | 1.0 | 18.6 |
| Collin Murray-Boyles (TOR) | 86% | 27.5<br><sub>-,-,-,28,31</sub> | 13.3<br><sub>-,-,-,17,20</sub> | 14.5 · –<br><sub>o 45% · u 55%</sub> | 6.2<br><sub>-,-,-,7,8</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>-,-,-,6,6</sub> |  | 0.6<br><sub>-,-,-,1,0</sub> |  | 1.6 | 1.6 | 1.8 | 22.3 |
| Allen Graves (TOR) | 99% | 27.0<br><sub>13,15,32,27,30</sub> | 8.4<br><sub>0,7,4,12,4</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 5.5<br><sub>3,2,7,9,6</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 1.1<br><sub>0,0,0,1,1</sub> |  | 0.9<br><sub>0,1,0,1,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.0 | 0.4 | 0.9 | 15.1 |
| Jakob Poeltl (TOR) | 100% | 25.5<br><sub>33,29,30,15,-</sub> | 12.4<br><sub>14,10,24,8,-</sub> | 11.5 · – | 7.9<br><sub>13,1,4,5,-</sub> | 7.5 | 2.2<br><sub>1,0,1,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 1.1 | 1.0 | 1.4 | 22.5 |
| Jamal Shead (TOR) | 99% | 24.3<br><sub>20,18,20,31,27</sub> | 8.4<br><sub>9,3,3,4,11</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>1,0,3,1,0</sub> |  | 6.4<br><sub>3,0,8,8,5</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 0.8<br><sub>1,1,0,0,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 1.0 | 0.2 | 1.5 | 16.7 |
| Jamison Battle (TOR) | 67% | 23.1<br><sub>17,30,-,-,22</sub> | 10.6<br><sub>7,15,-,-,10</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>4,11,-,-,6</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.0<br><sub>1,2,-,-,1</sub> |  | 2.0<br><sub>1,2,-,-,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.6 | 0.1 | 0.7 | 15.6 |
| Alijah Martin (TOR) | 93% | 15.2<br><sub>17,16,16,17,15</sub> | 5.8<br><sub>5,3,3,9,6</sub> |  | 2.4<br><sub>4,3,4,3,5</sub> |  | 1.1<br><sub>1,1,0,1,1</sub> |  | 0.5<br><sub>1,1,0,1,1</sub> |  | 0.6 | 0.2 | 0.9 | 9.3 |
| Malachi Smith (TOR) | 80% | 12.0<br><sub>-,15,13,8,6</sub> | 4.0<br><sub>-,8,6,0,0</sub> |  | 1.7<br><sub>-,2,1,1,0</sub> |  | 1.4<br><sub>-,1,0,0,0</sub> |  | 0.3<br><sub>-,2,1,0,0</sub> |  | 0.5 | 0.2 | 0.5 | 7.1 |
| Nate Bittle (TOR) | 64% | 10.9<br><sub>7,11,7,-,12</sub> | 4.9<br><sub>2,3,0,-,6</sub> |  | 2.4<br><sub>1,0,3,-,4</sub> |  | 0.7<br><sub>0,1,1,-,1</sub> |  | 0.5<br><sub>0,1,0,-,0</sub> |  | 0.4 | 0.6 | 0.6 | 8.0 |
| Tyreke Key (TOR) | 35% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Kyle Anderson (TOR) | 52% | 7.9<br><sub>-,5,2,3,-</sub> | 2.3<br><sub>-,2,0,0,-</sub> |  | 1.5<br><sub>-,1,1,0,-</sub> |  | 1.4<br><sub>-,1,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.4 | 0.3 | 0.4 | 5.3 |
| AJ Dybantsa (WAS) | 99% | 37.5<br><sub>35,34,32,36,37</sub> | 17.9<br><sub>12,15,19,18,10</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 7.6<br><sub>10,4,5,6,9</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>1,4,4,2,6</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>0,3,1,3,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.6 | 2.8 | 29.1 |
| Anthony Davis (WAS) | 99% | 37.3<br><sub>32,33,38,-,35</sub> | 25.0<br><sub>12,25,31,-,23</sub> | 23.5 · –<br><sub>o 49% · u 51%</sub> | 12.4<br><sub>11,13,19,-,9</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>2,1,3,-,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.6<br><sub>0,0,1,-,0</sub> | 0.5<br><sub>o 43% · u 57%</sub> | 1.2 | 2.0 | 2.4 | 40.8 |
| Trae Young (WAS) | 99% | 36.9<br><sub>34,31,36,33,37</sub> | 19.8<br><sub>16,17,17,13,21</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>1,3,2,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 9.6<br><sub>4,6,12,10,9</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>2,2,0,2,5</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 1.1 | 0.2 | 3.6 | 32.2 |
| Kyshawn George (WAS) | 99% | 35.6<br><sub>33,31,29,34,33</sub> | 17.1<br><sub>12,5,9,18,18</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>7,9,2,6,3</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 4.3<br><sub>5,4,1,6,1</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>2,0,0,2,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.1 | 1.3 | 2.9 | 26.6 |
| Alex Sarr (WAS) | 99% | 28.2<br><sub>27,31,18,29,28</sub> | 11.5<br><sub>13,17,5,18,11</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 6.6<br><sub>4,4,8,5,9</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>4,2,1,2,2</sub> |  | 1.4<br><sub>1,3,0,3,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.7 | 1.8 | 1.3 | 19.9 |
| Bilal Coulibaly (WAS) | 99% | 24.1<br><sub>22,12,24,20,17</sub> | 7.2<br><sub>7,0,6,6,2</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>2,1,3,4,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.3<br><sub>0,1,1,0,1</sub> |  | 0.7<br><sub>1,0,0,0,0</sub> |  | 1.0 | 0.7 | 1.0 | 12.0 |
| Khris Middleton (WAS) | 96% | 16.0<br><sub>21,5,13,16,13</sub> | 4.8<br><sub>2,1,3,5,2</sub> |  | 2.3<br><sub>6,0,0,0,3</sub> |  | 1.3<br><sub>3,0,1,2,0</sub> |  | 0.5<br><sub>0,0,1,1,0</sub> |  | 0.6 | 0.1 | 1.1 | 8.4 |
| Bub Carrington (WAS) | 67% | 15.6<br><sub>-,17,14,6,15</sub> | 5.3<br><sub>-,5,9,3,8</sub> |  | 1.6<br><sub>-,0,4,1,2</sub> |  | 1.7<br><sub>-,0,1,1,0</sub> |  | 0.8<br><sub>-,1,3,1,2</sub> |  | 0.4 | 0.1 | 1.1 | 8.7 |
| Deandre Ayton (WAS) | 52% | 14.0<br><sub>-,-,-,20,-</sub> | 4.4<br><sub>-,-,-,8,-</sub> |  | 4.5<br><sub>-,-,-,11,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.5 | 0.6 | 9.4 |
| Anthony Gill (WAS) | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 4.8 |
| Tre Mann (WAS) | 52% | 7.6<br><sub>-,3,-,-,3</sub> | 2.6<br><sub>-,0,-,-,3</sub> |  | 1.0<br><sub>-,1,-,-,0</sub> |  | 0.7<br><sub>-,1,-,-,0</sub> |  | 0.2<br><sub>-,0,-,-,1</sub> |  | 0.3 | 0.1 | 0.5 | 4.3 |
| John Ukomadu (WAS) | 47% | 7.3<br><sub>-,3,-,-,-</sub> | 2.2<br><sub>-,1,-,-,-</sub> |  | 1.9<br><sub>-,1,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.6 |
| Felix Okpara (WAS) | 52% | 7.0<br><sub>-,3,-,-,-</sub> | 3.0<br><sub>-,4,-,-,-</sub> |  | 1.7<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.1 | 0.2 | 0.4 | 5.3 |

</details>

<details><summary>if Will Riley plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett (TOR) | 99% | 35.6<br><sub>29,-,33,39,36</sub> | 25.6<br><sub>16,-,17,19,16</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 6.4<br><sub>2,-,4,8,9</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>5,-,2,6,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>2,-,2,0,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.4 | 2.8 | 36.8 |
| Immanuel Quickley (TOR) | 98% | 33.6<br><sub>33,32,28,38,29</sub> | 19.9<br><sub>12,17,9,30,18</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>5,5,5,1,1</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 7.9<br><sub>11,2,6,6,7</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>1,0,1,4,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.1 | 1.9 | 32.0 |
| Ja'Kobe Walter (TOR) | 99% | 33.4<br><sub>36,30,32,34,32</sub> | 13.4<br><sub>21,2,12,16,17</sub> |  | 4.3<br><sub>6,3,2,8,3</sub> |  | 2.6<br><sub>1,2,4,3,2</sub> |  | 2.2<br><sub>3,0,3,3,3</sub> |  | 1.4 | 0.2 | 1.0 | 20.2 |
| Allen Graves (TOR) | 99% | 29.7<br><sub>13,15,32,27,30</sub> | 9.6<br><sub>0,7,4,12,4</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 6.2<br><sub>3,2,7,9,6</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 1.3<br><sub>0,0,0,1,1</sub> |  | 1.1<br><sub>0,1,0,1,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.1 | 0.4 | 0.9 | 17.1 |
| Collin Murray-Boyles (TOR) | 86% | 29.6<br><sub>-,-,-,28,31</sub> | 14.3<br><sub>-,-,-,17,20</sub> | 14.5 · –<br><sub>o 45% · u 55%</sub> | 6.8<br><sub>-,-,-,7,8</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>-,-,-,6,6</sub> |  | 0.6<br><sub>-,-,-,1,0</sub> |  | 1.7 | 1.6 | 1.9 | 24.0 |
| Jamal Shead (TOR) | 99% | 26.7<br><sub>20,18,20,31,27</sub> | 9.7<br><sub>9,3,3,4,11</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>1,0,3,1,0</sub> |  | 6.7<br><sub>3,0,8,8,5</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 1.0<br><sub>1,1,0,0,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 1.1 | 0.2 | 1.6 | 18.5 |
| Jamison Battle (TOR) | 67% | 25.7<br><sub>17,30,-,-,22</sub> | 11.9<br><sub>7,15,-,-,10</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 4.5<br><sub>4,11,-,-,6</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.1<br><sub>1,2,-,-,1</sub> |  | 2.3<br><sub>1,2,-,-,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.6 | 0.1 | 0.8 | 17.5 |
| Alijah Martin (TOR) | 93% | 17.5<br><sub>17,16,16,17,15</sub> | 6.8<br><sub>5,3,3,9,6</sub> |  | 2.9<br><sub>4,3,4,3,5</sub> |  | 1.2<br><sub>1,1,0,1,1</sub> |  | 0.6<br><sub>1,1,0,1,1</sub> |  | 0.7 | 0.2 | 0.9 | 10.8 |
| Malachi Smith (TOR) | 80% | 14.4<br><sub>-,15,13,8,6</sub> | 4.7<br><sub>-,8,6,0,0</sub> |  | 2.1<br><sub>-,2,1,1,0</sub> |  | 1.6<br><sub>-,1,0,0,0</sub> |  | 0.4<br><sub>-,2,1,0,0</sub> |  | 0.6 | 0.2 | 0.5 | 8.4 |
| Nate Bittle (TOR) | 64% | 12.9<br><sub>7,11,7,-,12</sub> | 5.3<br><sub>2,3,0,-,6</sub> |  | 2.8<br><sub>1,0,3,-,4</sub> |  | 0.7<br><sub>0,1,1,-,1</sub> |  | 0.6<br><sub>0,1,0,-,0</sub> |  | 0.4 | 0.7 | 0.6 | 8.9 |
| Kyle Anderson (TOR) | 52% | 11.3<br><sub>-,5,2,3,-</sub> | 3.2<br><sub>-,2,0,0,-</sub> |  | 2.1<br><sub>-,1,1,0,-</sub> |  | 1.9<br><sub>-,1,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.5 | 0.4 | 0.5 | 7.2 |
| Tyreke Key (TOR) | 35% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| AJ Dybantsa (WAS) | 99% | 37.0<br><sub>35,34,32,36,37</sub> | 17.3<br><sub>12,15,19,18,10</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 7.7<br><sub>10,4,5,6,9</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.5<br><sub>1,4,4,2,6</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>0,3,1,3,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.6 | 2.8 | 28.4 |
| Anthony Davis (WAS) | 99% | 36.9<br><sub>32,33,38,-,35</sub> | 24.8<br><sub>12,25,31,-,23</sub> | 23.5 · –<br><sub>o 49% · u 51%</sub> | 12.5<br><sub>11,13,19,-,9</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>2,1,3,-,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.5<br><sub>0,0,1,-,0</sub> | 0.5<br><sub>o 43% · u 57%</sub> | 1.2 | 2.0 | 2.3 | 40.5 |
| Trae Young (WAS) | 99% | 36.0<br><sub>34,31,36,33,37</sub> | 18.8<br><sub>16,17,17,13,21</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>1,3,2,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 9.7<br><sub>4,6,12,10,9</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>2,2,0,2,5</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 1.1 | 0.2 | 3.4 | 31.2 |
| Kyshawn George (WAS) | 99% | 35.0<br><sub>33,31,29,34,33</sub> | 16.4<br><sub>12,5,9,18,18</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>7,9,2,6,3</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 4.2<br><sub>5,4,1,6,1</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>2,0,0,2,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.1 | 1.3 | 2.8 | 25.7 |
| Alex Sarr (WAS) | 99% | 27.2<br><sub>27,31,18,29,28</sub> | 11.1<br><sub>13,17,5,18,11</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>4,4,8,5,9</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>4,2,1,2,2</sub> |  | 1.3<br><sub>1,3,0,3,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.7 | 1.8 | 1.3 | 19.2 |
| Bilal Coulibaly (WAS) | 99% | 21.3<br><sub>22,12,24,20,17</sub> | 6.2<br><sub>7,0,6,6,2</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>2,1,3,4,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>0,1,1,0,1</sub> |  | 0.6<br><sub>1,0,0,0,0</sub> |  | 0.8 | 0.6 | 0.9 | 10.4 |
| Will Riley (WAS) | 100% | 20.1<br><sub>20,18,28,28,22</sub> | 7.4<br><sub>6,5,15,10,4</sub> | 7.5 · – | 2.2<br><sub>1,1,1,2,1</sub> |  | 1.2<br><sub>0,2,0,1,0</sub> |  | 0.8<br><sub>2,1,1,2,0</sub> |  | 0.6 | 0.1 | 0.9 | 10.7 |
| Khris Middleton (WAS) | 96% | 14.3<br><sub>21,5,13,16,13</sub> | 4.2<br><sub>2,1,3,5,2</sub> |  | 2.1<br><sub>6,0,0,0,3</sub> |  | 1.2<br><sub>3,0,1,2,0</sub> |  | 0.4<br><sub>0,0,1,1,0</sub> |  | 0.5 | 0.1 | 0.9 | 7.5 |
| Bub Carrington (WAS) | 67% | 13.1<br><sub>-,17,14,6,15</sub> | 4.5<br><sub>-,5,9,3,8</sub> |  | 1.4<br><sub>-,0,4,1,2</sub> |  | 1.4<br><sub>-,0,1,1,0</sub> |  | 0.6<br><sub>-,1,3,1,2</sub> |  | 0.3 | 0.1 | 0.9 | 7.4 |
| Deandre Ayton (WAS) | 52% | 11.5<br><sub>-,-,-,20,-</sub> | 3.6<br><sub>-,-,-,8,-</sub> |  | 3.7<br><sub>-,-,-,11,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.5 | 0.5 | 7.7 |
| Anthony Gill (WAS) | 23% | 7.2<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.2 |
| Tre Mann (WAS) | 52% | 6.4<br><sub>-,3,-,-,3</sub> | 2.4<br><sub>-,0,-,-,3</sub> |  | 0.9<br><sub>-,1,-,-,0</sub> |  | 0.7<br><sub>-,1,-,-,0</sub> |  | 0.2<br><sub>-,0,-,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 3.9 |
| John Ukomadu (WAS) | 47% | 6.3<br><sub>-,3,-,-,-</sub> | 2.2<br><sub>-,1,-,-,-</sub> |  | 1.6<br><sub>-,1,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.3 |
| Felix Okpara (WAS) | 52% | 6.1<br><sub>-,3,-,-,-</sub> | 2.8<br><sub>-,4,-,-,-</sub> |  | 1.5<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.1 | 0.2 | 0.4 | 4.8 |

</details>


### DET @ OKC
Out: Alex Caruso (OKC), Chet Holmgren (OKC), Ajay Mitchell (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Cade Cunningham (DET), Jalen Duren (DET), Taurean Prince (DET)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.1–112.1 | DET 45% | 2.25 / 1.80 | OKC -2.5 | 222.5 | OKC -1.5 covers 52%; o218.5 58% |
| Expected (weighted by chance each plays) | 110.3–112.0 | DET 46% | 2.18 / 1.84 | OKC -1.5 | 222.5 | OKC -1.5 covers 51%; o218.5 58% |
| if John Collins plays | 110.5–110.9 | DET 49% | 2.05 / 1.96 | OKC +0.5 | 221.5 | OKC -1.5 covers 48%; o218.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| John Collins (DET) | Questionable | 55% | 26.4 | 13.7 | 6.0 | 1.2 | 1.6 | 0.7 | 0.7 | 1.8 | 20.9 | full tables below |
| Jaylin Williams (OKC) | Questionable | 55% | 16.8 | 4.6 | 4.4 | 1.5 | 0.6 | 0.4 | 0.4 | 0.7 | 10.5 | small |

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 32.8<br><sub>33,35,31,36,31</sub> | 16.8<br><sub>23,21,14,15,23</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>2,2,5,1,1</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 4.4<br><sub>4,3,5,5,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>5,5,2,3,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.2 | 2.3 | 24.6 |
| Duncan Robinson | 99% | 31.7<br><sub>32,32,30,29,34</sub> | 15.9<br><sub>18,10,17,11,15</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>3,3,3,1,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>2,2,4,2,6</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.8<br><sub>3,1,3,3,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 0.8 | 0.2 | 1.2 | 21.2 |
| Ausar Thompson | 99% | 31.0<br><sub>30,32,28,31,30</sub> | 12.5<br><sub>9,12,12,18,12</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 8.5<br><sub>8,9,11,13,8</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>2,6,5,4,7</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.5 | 1.1 | 2.2 | 25.9 |
| Isaiah Joe | 98% | 29.4<br><sub>32,35,-,31,27</sub> | 14.8<br><sub>5,15,-,13,6</sub> | 15.5 · –<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>3,4,-,0,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.7<br><sub>4,7,-,3,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>1,3,-,3,0</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.2 | 1.2 | 20.6 |
| Kevin Huerter | 99% | 28.5<br><sub>25,19,22,34,29</sub> | 12.2<br><sub>10,8,10,17,15</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>1,1,3,2,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.3<br><sub>2,3,3,6,6</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.6<br><sub>2,0,1,3,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.5 | 1.5 | 19.0 |
| Paul Reed | 88% | 22.2<br><sub>-,-,-,-,18</sub> | 11.0<br><sub>-,-,-,-,4</sub> | 11.5 · –<br><sub>o 44% · u 56%</sub> | 6.5<br><sub>-,-,-,-,5</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 1.1 | 0.9 | 1.4 | 19.3 |
| Ronald Holland II | 99% | 19.3<br><sub>19,16,21,16,18</sub> | 8.7<br><sub>5,9,11,11,7</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>5,3,3,2,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>2,0,2,3,2</sub> |  | 0.7<br><sub>0,0,1,1,1</sub> | 0.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.4 | 1.1 | 14.3 |
| Javonte Green | 99% | 15.1<br><sub>-,-,-,-,7</sub> | 6.0<br><sub>-,-,-,-,3</sub> |  | 2.4<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.8 | 0.2 | 0.4 | 8.8 |
| Tolu Smith | 66% | 14.6<br><sub>21,25,16,18,-</sub> | 5.2<br><sub>6,4,0,9,-</sub> |  | 5.0<br><sub>8,9,6,5,-</sub> |  | 0.9<br><sub>4,3,1,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.7 | 0.8 | 11.1 |
| Ebuka Okorie | 86% | 12.5<br><sub>15,15,19,12,16</sub> | 6.0<br><sub>13,10,4,8,14</sub> |  | 0.8<br><sub>1,0,0,1,0</sub> |  | 1.1<br><sub>1,0,2,2,1</sub> |  | 0.5<br><sub>0,0,0,1,2</sub> |  | 0.5 | 0.1 | 0.8 | 7.8 |
| Elijah Harkless | 48% | 10.0<br><sub>-,-,2,-,-</sub> | 3.6<br><sub>-,-,0,-,-</sub> |  | 1.3<br><sub>-,-,0,-,-</sub> |  | 2.0<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.1 | 0.8 | 6.9 |
| Chaz Lanier | 63% | 9.3<br><sub>-,10,23,3,-</sub> | 3.5<br><sub>-,5,14,3,-</sub> |  | 0.8<br><sub>-,0,1,0,-</sub> |  | 0.5<br><sub>-,0,3,0,-</sub> |  | 0.5<br><sub>-,1,4,1,-</sub> |  | 0.2 | 0.0 | 0.2 | 4.8 |

</details>

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 37.3<br><sub>33,36,30,35,38</sub> | 33.5<br><sub>25,32,27,20,34</sub> | 31.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>9,1,5,2,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 6.8<br><sub>2,4,5,4,6</sub> | 4.5<br><sub>o 61% · u 39%</sub> | 1.9<br><sub>3,0,2,2,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.4 | 0.9 | 3.0 | 44.9 |
| Jared McCain | 99% | 32.9<br><sub>34,30,29,31,30</sub> | 18.6<br><sub>20,17,16,23,25</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>1,2,1,1,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.1<br><sub>1,3,1,5,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 2.7<br><sub>2,4,2,4,5</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.2 | 1.6 | 23.8 |
| Kenrich Williams | 99% | 30.5<br><sub>24,25,29,30,28</sub> | 11.4<br><sub>8,6,6,12,14</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 5.4<br><sub>5,6,3,4,2</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>1,2,3,3,2</sub> |  | 1.7<br><sub>2,1,0,1,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.3 | 1.1 | 18.9 |
| Isaiah Hartenstein | 72% | 29.8<br><sub>29,-,-,30,30</sub> | 9.6<br><sub>10,-,-,11,10</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 11.6<br><sub>12,-,-,5,16</sub> | 11.5<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>2,-,-,4,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 0.1<br><sub>0,-,-,1,0</sub> |  | 1.1 | 0.9 | 1.9 | 24.8 |
| Aday Mara | 86% | 28.1<br><sub>25,33,31,26,25</sub> | 12.4<br><sub>10,17,21,6,12</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 9.2<br><sub>12,12,8,4,7</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>2,4,2,1,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.9 | 1.8 | 23.8 |
| Bennett Stirtz | 99% | 28.0<br><sub>23,24,24,26,29</sub> | 11.4<br><sub>20,11,6,7,13</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>3,3,3,3,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>1,1,4,0,5</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>3,3,2,1,3</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.2 | 1.0 | 16.4 |
| Nique Clifford | 88% | 21.0<br><sub>8,3,23,8,24</sub> | 6.6<br><sub>0,0,11,0,9</sub> |  | 3.3<br><sub>1,0,7,2,3</sub> |  | 1.3<br><sub>0,0,1,0,0</sub> |  | 0.6<br><sub>0,0,1,0,1</sub> |  | 0.8 | 0.2 | 1.0 | 11.2 |
| Nikola Topic | 88% | 18.3<br><sub>1,9,14,22,18</sub> | 5.9<br><sub>0,4,6,15,3</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>0,1,3,2,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.9<br><sub>1,0,2,1,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 0.4<br><sub>0,0,0,1,0</sub> |  | 0.7 | 0.1 | 1.9 | 10.9 |
| Micah Peavy | 98% | 16.7<br><sub>1,-,-,-,-</sub> | 4.0<br><sub>0,-,-,-,-</sub> |  | 3.3<br><sub>0,-,-,-,-</sub> |  | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.5 | 8.0 |
| Josh Dix | 67% | 16.5<br><sub>-,-,3,-,14</sub> | 3.7<br><sub>-,-,0,-,0</sub> |  | 1.9<br><sub>-,-,0,-,1</sub> |  | 1.0<br><sub>-,-,0,-,0</sub> |  | 0.4<br><sub>-,-,0,-,0</sub> |  | 0.5 | 0.2 | 0.5 | 6.6 |
| Brooks Barnhizer | 67% | 9.8<br><sub>1,-,3,1,6</sub> | 2.6<br><sub>0,-,0,0,0</sub> |  | 2.4<br><sub>1,-,1,0,3</sub> |  | 0.6<br><sub>0,-,0,0,1</sub> |  | 0.1<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.2 | 0.4 | 5.5 |

</details>

<details><summary>if John Collins plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins (DET) | 99% | 30.7<br><sub>33,35,31,36,31</sub> | 15.2<br><sub>23,21,14,15,23</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 3.1<br><sub>2,2,5,1,1</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 4.2<br><sub>4,3,5,5,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>5,5,2,3,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.2 | 2.2 | 22.5 |
| Duncan Robinson (DET) | 99% | 29.4<br><sub>32,32,30,29,34</sub> | 14.2<br><sub>18,10,17,11,15</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>3,3,3,1,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>2,2,4,2,6</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.5<br><sub>3,1,3,3,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 0.8 | 0.2 | 1.1 | 19.2 |
| Ausar Thompson (DET) | 99% | 29.2<br><sub>30,32,28,31,30</sub> | 11.6<br><sub>9,12,12,18,12</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 7.9<br><sub>8,9,11,13,8</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>2,6,5,4,7</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.5 | 1.0 | 2.1 | 24.2 |
| Isaiah Joe (DET) | 98% | 27.3<br><sub>32,35,-,31,27</sub> | 13.2<br><sub>5,15,-,13,6</sub> | 15.5 · –<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>3,4,-,0,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.5<br><sub>4,7,-,3,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>1,3,-,3,0</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.2 | 1.2 | 18.5 |
| John Collins (DET) | 100% | 26.4<br><sub>33,18,30,30,30</sub> | 13.7<br><sub>19,8,15,13,16</sub> | 13.5 · – | 6.0<br><sub>9,1,5,13,10</sub> | 6.5 | 1.2<br><sub>2,2,2,3,4</sub> |  | 1.6<br><sub>2,0,3,1,3</sub> | 1.5 | 0.7 | 0.7 | 1.8 | 20.9 |
| Kevin Huerter (DET) | 99% | 26.3<br><sub>25,19,22,34,29</sub> | 10.7<br><sub>10,8,10,17,15</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>1,1,3,2,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.0<br><sub>2,3,3,6,6</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.5<br><sub>2,0,1,3,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.5 | 1.5 | 16.9 |
| Paul Reed (DET) | 88% | 19.9<br><sub>-,-,-,-,18</sub> | 9.5<br><sub>-,-,-,-,4</sub> | 11.5 · –<br><sub>o 44% · u 56%</sub> | 5.7<br><sub>-,-,-,-,5</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 1.0 | 0.8 | 1.2 | 16.9 |
| Ronald Holland II (DET) | 99% | 17.0<br><sub>19,16,21,16,18</sub> | 7.4<br><sub>5,9,11,11,7</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>5,3,3,2,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>2,0,2,3,2</sub> |  | 0.6<br><sub>0,0,1,1,1</sub> | 0.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.3 | 1.0 | 12.4 |
| Javonte Green (DET) | 99% | 11.9<br><sub>-,-,-,-,7</sub> | 4.6<br><sub>-,-,-,-,3</sub> |  | 1.9<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.2 | 0.3 | 6.8 |
| Ebuka Okorie (DET) | 86% | 11.7<br><sub>15,15,19,12,16</sub> | 5.6<br><sub>13,10,4,8,14</sub> |  | 0.7<br><sub>1,0,0,1,0</sub> |  | 1.0<br><sub>1,0,2,2,1</sub> |  | 0.4<br><sub>0,0,0,1,2</sub> |  | 0.5 | 0.1 | 0.8 | 7.4 |
| Tolu Smith (DET) | 66% | 11.0<br><sub>21,25,16,18,-</sub> | 3.9<br><sub>6,4,0,9,-</sub> |  | 3.8<br><sub>8,9,6,5,-</sub> |  | 0.7<br><sub>4,3,1,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.2 | 0.5 | 0.7 | 8.4 |
| Elijah Harkless (DET) | 48% | 7.5<br><sub>-,-,2,-,-</sub> | 2.7<br><sub>-,-,0,-,-</sub> |  | 1.0<br><sub>-,-,0,-,-</sub> |  | 1.6<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.3 |
| Chaz Lanier (DET) | 63% | 7.0<br><sub>-,10,23,3,-</sub> | 2.7<br><sub>-,5,14,3,-</sub> |  | 0.6<br><sub>-,0,1,0,-</sub> |  | 0.4<br><sub>-,0,3,0,-</sub> |  | 0.3<br><sub>-,1,4,1,-</sub> |  | 0.2 | 0.0 | 0.1 | 3.7 |
| Shai Gilgeous-Alexander (OKC) | 99% | 37.3<br><sub>33,36,30,35,38</sub> | 33.2<br><sub>25,32,27,20,34</sub> | 31.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>9,1,5,2,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 6.8<br><sub>2,4,5,4,6</sub> | 4.5<br><sub>o 61% · u 39%</sub> | 1.9<br><sub>3,0,2,2,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.4 | 0.9 | 3.0 | 44.6 |
| Jared McCain (OKC) | 99% | 32.8<br><sub>34,30,29,31,30</sub> | 18.3<br><sub>20,17,16,23,25</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>1,2,1,1,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.1<br><sub>1,3,1,5,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 2.7<br><sub>2,4,2,4,5</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.2 | 1.6 | 23.6 |
| Kenrich Williams (OKC) | 99% | 30.4<br><sub>24,25,29,30,28</sub> | 11.2<br><sub>8,6,6,12,14</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 5.4<br><sub>5,6,3,4,2</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>1,2,3,3,2</sub> |  | 1.7<br><sub>2,1,0,1,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.3 | 1.1 | 18.9 |
| Isaiah Hartenstein (OKC) | 72% | 29.9<br><sub>29,-,-,30,30</sub> | 9.6<br><sub>10,-,-,11,10</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 11.7<br><sub>12,-,-,5,16</sub> | 11.5<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>2,-,-,4,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 0.1<br><sub>0,-,-,1,0</sub> |  | 1.1 | 0.9 | 1.9 | 24.9 |
| Aday Mara (OKC) | 86% | 28.1<br><sub>25,33,31,26,25</sub> | 12.4<br><sub>10,17,21,6,12</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 9.2<br><sub>12,12,8,4,7</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>2,4,2,1,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.9 | 1.8 | 23.8 |
| Bennett Stirtz (OKC) | 99% | 28.1<br><sub>23,24,24,26,29</sub> | 11.3<br><sub>20,11,6,7,13</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>3,3,3,3,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>1,1,4,0,5</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>3,3,2,1,3</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.2 | 1.0 | 16.3 |
| Nique Clifford (OKC) | 88% | 21.0<br><sub>8,3,23,8,24</sub> | 6.6<br><sub>0,0,11,0,9</sub> |  | 3.4<br><sub>1,0,7,2,3</sub> |  | 1.2<br><sub>0,0,1,0,0</sub> |  | 0.6<br><sub>0,0,1,0,1</sub> |  | 0.8 | 0.2 | 0.9 | 11.2 |
| Nikola Topic (OKC) | 88% | 18.2<br><sub>1,9,14,22,18</sub> | 5.9<br><sub>0,4,6,15,3</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>0,1,3,2,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.9<br><sub>1,0,2,1,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 0.4<br><sub>0,0,0,1,0</sub> |  | 0.7 | 0.1 | 1.9 | 10.9 |
| Micah Peavy (OKC) | 98% | 16.6<br><sub>1,-,-,-,-</sub> | 3.9<br><sub>0,-,-,-,-</sub> |  | 3.3<br><sub>0,-,-,-,-</sub> |  | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.5 | 7.9 |
| Josh Dix (OKC) | 67% | 16.5<br><sub>-,-,3,-,14</sub> | 3.7<br><sub>-,-,0,-,0</sub> |  | 1.9<br><sub>-,-,0,-,1</sub> |  | 1.0<br><sub>-,-,0,-,0</sub> |  | 0.4<br><sub>-,-,0,-,0</sub> |  | 0.5 | 0.2 | 0.5 | 6.6 |
| Brooks Barnhizer (OKC) | 67% | 9.7<br><sub>1,-,3,1,6</sub> | 2.6<br><sub>0,-,0,0,0</sub> |  | 2.4<br><sub>1,-,1,0,3</sub> |  | 0.6<br><sub>0,-,0,0,1</sub> |  | 0.1<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.2 | 0.4 | 5.5 |

</details>


### DAL @ GSW
Out: Jimmy Butler III (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW), Sergio de Larrea (DAL), Kyrie Irving (DAL), Dereck Lively II (DAL), P.J. Washington (DAL)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.4–112.2 | DAL 50% | 1.98 / 2.02 | GSW +0.5 | 224.5 | GSW -2.5 covers 43%; o227.5 44% |
| Expected (weighted by chance each plays) | 111.9–114.7 | DAL 43% | 2.33 / 1.75 | GSW -2.5 | 226.5 | GSW -2.5 covers 51%; o227.5 48% |
| if Stephen Curry plays | 111.5–115.5 | DAL 39% | 2.57 / 1.64 | GSW -4.5 | 227.5 | GSW -2.5 covers 55%; o227.5 49% |
| if Draymond Green plays | 111.5–113.1 | DAL 45% | 2.21 / 1.82 | GSW -2.5 | 224.5 | GSW -2.5 covers 49%; o227.5 44% |
| if Naji Marshall plays | 113.8–111.0 | DAL 58% | 1.73 / 2.37 | GSW +3.5 | 224.5 | GSW -2.5 covers 36%; o227.5 44% |
| if De'Anthony Melton plays | 111.3–113.4 | DAL 44% | 2.27 / 1.79 | GSW -2.5 | 224.5 | GSW -2.5 covers 50%; o227.5 44% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephen Curry (GSW) | Questionable | 55% | 33.4 | 27.0 | 4.2 | 6.1 | 4.9 | 1.1 | 0.4 | 3.1 | 37.3 | full tables below |
| Draymond Green (GSW) | Questionable | 55% | 27.3 | 6.4 | 5.1 | 6.1 | 0.8 | 1.0 | 0.8 | 2.7 | 17.6 | full tables below |
| Naji Marshall (DAL) | Questionable | 55% | 25.9 | 12.7 | 3.5 | 3.1 | 1.0 | 1.4 | 0.1 | 1.8 | 19.2 | full tables below |
| De'Anthony Melton (GSW) | Questionable | 55% | 26.5 | 12.6 | 4.1 | 4.2 | 2.1 | 1.7 | 0.5 | 2.2 | 20.9 | full tables below |

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg | 99% | 37.5<br><sub>37,38,41,39,33</sub> | 29.5<br><sub>25,35,35,19,48</sub> | 28.5 · –<br><sub>o 48% · u 52%</sub> | 7.2<br><sub>8,7,7,13,7</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 9.0<br><sub>10,11,13,13,8</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>0,2,1,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.9 | 1.0 | 4.4 | 45.7 |
| Zaccharie Risacher | 99% | 32.0<br><sub>15,28,26,22,33</sub> | 13.3<br><sub>3,18,13,12,15</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>1,2,3,3,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>1,0,1,1,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.4<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.7 | 1.3 | 20.3 |
| Morez Johnson Jr. | 99% | 30.0<br><sub>18,22,30,8,35</sub> | 11.8<br><sub>9,2,12,3,14</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 6.3<br><sub>2,8,9,2,9</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>2,1,1,1,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.5<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.5 | 1.9 | 21.2 |
| Caleb Martin | 99% | 30.0<br><sub>16,28,36,24,28</sub> | 9.1<br><sub>7,4,11,2,7</sub> | 6.5 · –<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>3,2,4,3,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 3.6<br><sub>2,4,2,3,5</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>1,0,2,0,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.4 | 0.4 | 1.2 | 17.1 |
| Daniel Gafford | 99% | 27.6<br><sub>31,29,30,27,20</sub> | 13.3<br><sub>22,16,9,18,7</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 7.5<br><sub>9,11,7,8,5</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>1,1,3,0,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.5<br><sub>2,1,0,0,1</sub> | 0.5<br><sub>o 33% · u 67%</sub> | 1.0 | 1.3 | 1.6 | 22.9 |
| Santi Aldama | 99% | 27.4<br><sub>21,15,15,39,25</sub> | 12.8<br><sub>10,3,10,23,7</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>3,1,1,9,8</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>1,3,0,5,4</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.6<br><sub>2,0,1,3,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.4 | 1.5 | 21.3 |
| Walter Clayton Jr. | 98% | 22.7<br><sub>4,21,9,15,19</sub> | 9.9<br><sub>8,16,5,11,14</sub> |  | 2.6<br><sub>0,2,0,1,0</sub> |  | 3.5<br><sub>0,1,2,4,2</sub> |  | 1.5<br><sub>2,2,1,3,2</sub> |  | 0.8 | 0.2 | 1.7 | 16.0 |
| Max Christie | 99% | 20.8<br><sub>14,12,4,12,12</sub> | 8.3<br><sub>3,6,0,3,3</sub> |  | 2.4<br><sub>1,1,1,1,2</sub> |  | 1.2<br><sub>1,0,0,0,0</sub> |  | 1.4<br><sub>1,2,0,1,0</sub> |  | 0.6 | 0.3 | 0.8 | 12.0 |
| Marcus Sasser | 63% | 14.8<br><sub>-,1,-,9,2</sub> | 5.6<br><sub>-,0,-,0,0</sub> |  | 1.2<br><sub>-,0,-,0,0</sub> |  | 1.9<br><sub>-,0,-,0,0</sub> |  | 0.8<br><sub>-,0,-,0,0</sub> |  | 0.5 | 0.1 | 0.8 | 8.7 |
| Moussa Cisse | 64% | 12.1<br><sub>2,1,-,19,10</sub> | 3.5<br><sub>0,2,-,2,3</sub> |  | 4.6<br><sub>1,0,-,9,6</sub> |  | 0.3<br><sub>0,0,-,0,1</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.7 | 0.6 | 8.5 |
| Tobi Lawal | 28% | 10.2<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 6.1 |
| Tarik Biberovic | 8% | 8.6 | 3.5 |  | 1.5 |  | 0.7 |  | 0.2 |  | 0.2 | 0.2 | 0.4 | 5.7 |

</details>

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 99% | 35.4<br><sub>37,30,31,37,34</sub> | 20.2<br><sub>24,4,26,14,15</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 5.8<br><sub>6,6,4,6,5</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 6.0<br><sub>6,5,4,4,3</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 2.7<br><sub>4,1,2,2,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.3 | 2.9 | 32.0 |
| Yaxel Lendeborg | 99% | 34.0<br><sub>36,33,29,29,34</sub> | 20.6<br><sub>27,12,15,6,26</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 7.5<br><sub>7,8,5,2,6</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 5.8<br><sub>9,3,4,6,4</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.6<br><sub>3,2,1,0,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.8 | 3.5 | 33.8 |
| Gui Santos | 98% | 28.9<br><sub>25,22,25,27,24</sub> | 13.2<br><sub>6,6,16,12,2</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>1,2,2,4,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>4,3,2,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>0,0,2,0,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.5 | 2.2 | 22.2 |
| Will Richard | 80% | 27.1<br><sub>-,-,21,13,16</sub> | 8.8<br><sub>-,-,6,12,3</sub> |  | 3.8<br><sub>-,-,3,1,6</sub> |  | 2.0<br><sub>-,-,0,1,0</sub> |  | 1.2<br><sub>-,-,0,4,1</sub> |  | 1.2 | 0.3 | 1.2 | 14.5 |
| Charles Bassey | 99% | 27.0<br><sub>24,15,19,24,29</sub> | 12.8<br><sub>12,5,4,8,13</sub> |  | 10.0<br><sub>7,2,6,4,13</sub> |  | 2.1<br><sub>3,1,2,4,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.4 | 2.1 | 24.9 |
| Brandon Williams | 98% | 26.5<br><sub>13,15,17,18,19</sub> | 16.9<br><sub>2,22,11,12,11</sub> |  | 3.5<br><sub>0,1,3,0,3</sub> |  | 4.1<br><sub>0,0,1,2,2</sub> |  | 1.2<br><sub>0,3,1,0,0</sub> |  | 0.9 | 0.4 | 2.4 | 24.5 |
| Georges Niang | 99% | 25.3<br><sub>18,16,14,14,17</sub> | 10.4<br><sub>6,7,2,2,2</sub> |  | 3.4<br><sub>2,1,3,1,1</sub> |  | 2.1<br><sub>0,2,0,3,3</sub> |  | 1.7<br><sub>2,1,0,0,0</sub> |  | 0.5 | 0.2 | 1.4 | 15.8 |
| Gary Payton II | 54% | 24.5<br><sub>10,14,17,24,19</sub> | 10.0<br><sub>0,4,4,18,11</sub> |  | 4.6<br><sub>4,1,4,3,7</sub> |  | 2.4<br><sub>2,3,1,3,5</sub> |  | 0.9<br><sub>0,0,0,2,1</sub> |  | 1.3 | 0.4 | 1.2 | 17.1 |
| Al Horford | 54% | 23.2<br><sub>21,5,15,22,18</sub> | 7.1<br><sub>5,0,5,9,2</sub> |  | 5.1<br><sub>4,0,0,6,3</sub> |  | 2.9<br><sub>2,0,1,4,1</sub> |  | 1.1<br><sub>1,0,1,3,0</sub> |  | 0.5 | 1.2 | 0.8 | 15.1 |
| LJ Cryer | 48% | 20.1<br><sub>-,-,15,-,-</sub> | 10.0<br><sub>-,-,10,-,-</sub> |  | 1.7<br><sub>-,-,4,-,-</sub> |  | 2.0<br><sub>-,-,0,-,-</sub> |  | 1.9<br><sub>-,-,2,-,-</sub> |  | 0.5 | 0.1 | 1.1 | 13.8 |
| Graham Ike | 58% | 15.9<br><sub>2,-,6,-,-</sub> | 6.5<br><sub>0,-,1,-,-</sub> |  | 3.7<br><sub>0,-,1,-,-</sub> |  | 1.9<br><sub>0,-,2,-,-</sub> |  | 0.5<br><sub>0,-,0,-,-</sub> |  | 0.5 | 0.7 | 1.0 | 12.0 |
| Malevy Leons | 38% | 15.5<br><sub>-,-,7,-,-</sub> | 4.5<br><sub>-,-,6,-,-</sub> |  | 3.0<br><sub>-,-,0,-,-</sub> |  | 1.2<br><sub>-,-,1,-,-</sub> |  | 0.3<br><sub>-,-,1,-,-</sub> |  | 0.8 | 0.6 | 0.8 | 8.7 |

</details>

<details><summary>if De'Anthony Melton plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 99% | 37.6<br><sub>37,38,41,39,33</sub> | 29.2<br><sub>25,35,35,19,48</sub> | 28.5 · –<br><sub>o 48% · u 52%</sub> | 7.2<br><sub>8,7,7,13,7</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 9.0<br><sub>10,11,13,13,8</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>0,2,1,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.9 | 1.0 | 4.3 | 45.4 |
| Zaccharie Risacher (DAL) | 99% | 32.0<br><sub>15,28,26,22,33</sub> | 13.2<br><sub>3,18,13,12,15</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>1,2,3,3,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>1,0,1,1,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.4<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.7 | 1.3 | 20.2 |
| Morez Johnson Jr. (DAL) | 99% | 30.1<br><sub>18,22,30,8,35</sub> | 11.8<br><sub>9,2,12,3,14</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 6.3<br><sub>2,8,9,2,9</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>2,1,1,1,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.5<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.5 | 1.9 | 21.2 |
| Caleb Martin (DAL) | 99% | 30.0<br><sub>16,28,36,24,28</sub> | 9.1<br><sub>7,4,11,2,7</sub> | 6.5 · –<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>3,2,4,3,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 3.6<br><sub>2,4,2,3,5</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>1,0,2,0,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.4 | 0.4 | 1.2 | 17.0 |
| Santi Aldama (DAL) | 99% | 27.4<br><sub>21,15,15,39,25</sub> | 12.8<br><sub>10,3,10,23,7</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>3,1,1,9,8</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>1,3,0,5,4</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.6<br><sub>2,0,1,3,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.4 | 1.5 | 21.2 |
| Daniel Gafford (DAL) | 99% | 27.4<br><sub>31,29,30,27,20</sub> | 13.1<br><sub>22,16,9,18,7</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 7.4<br><sub>9,11,7,8,5</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>1,1,3,0,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.5<br><sub>2,1,0,0,1</sub> | 0.5<br><sub>o 33% · u 67%</sub> | 1.0 | 1.3 | 1.6 | 22.6 |
| Walter Clayton Jr. (DAL) | 98% | 22.7<br><sub>4,21,9,15,19</sub> | 9.8<br><sub>8,16,5,11,14</sub> |  | 2.6<br><sub>0,2,0,1,0</sub> |  | 3.5<br><sub>0,1,2,4,2</sub> |  | 1.4<br><sub>2,2,1,3,2</sub> |  | 0.8 | 0.2 | 1.7 | 15.9 |
| Max Christie (DAL) | 99% | 20.7<br><sub>14,12,4,12,12</sub> | 8.3<br><sub>3,6,0,3,3</sub> |  | 2.4<br><sub>1,1,1,1,2</sub> |  | 1.2<br><sub>1,0,0,0,0</sub> |  | 1.4<br><sub>1,2,0,1,0</sub> |  | 0.6 | 0.3 | 0.8 | 12.0 |
| Marcus Sasser (DAL) | 63% | 14.8<br><sub>-,1,-,9,2</sub> | 5.5<br><sub>-,0,-,0,0</sub> |  | 1.3<br><sub>-,0,-,0,0</sub> |  | 1.9<br><sub>-,0,-,0,0</sub> |  | 0.8<br><sub>-,0,-,0,0</sub> |  | 0.5 | 0.1 | 0.8 | 8.7 |
| Moussa Cisse (DAL) | 64% | 11.9<br><sub>2,1,-,19,10</sub> | 3.5<br><sub>0,2,-,2,3</sub> |  | 4.5<br><sub>1,0,-,9,6</sub> |  | 0.3<br><sub>0,0,-,0,1</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.7 | 0.6 | 8.3 |
| Tobi Lawal (DAL) | 28% | 10.1<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 6.1 |
| Tarik Biberovic (DAL) | 8% | 8.7 | 3.7 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.2 | 0.2 | 0.4 | 6.1 |
| Brandin Podziemski (GSW) | 99% | 35.4<br><sub>37,30,31,37,34</sub> | 18.8<br><sub>24,4,26,14,15</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 5.6<br><sub>6,6,4,6,5</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 5.2<br><sub>6,5,4,4,3</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 2.6<br><sub>4,1,2,2,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.2 | 2.5 | 29.6 |
| Yaxel Lendeborg (GSW) | 99% | 34.1<br><sub>36,33,29,29,34</sub> | 20.2<br><sub>27,12,15,6,26</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 7.3<br><sub>7,8,5,2,6</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 5.1<br><sub>9,3,4,6,4</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.6<br><sub>3,2,1,0,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.8 | 3.3 | 32.5 |
| Gui Santos (GSW) | 98% | 27.8<br><sub>25,22,25,27,24</sub> | 11.6<br><sub>6,6,16,12,2</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>1,2,2,4,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>4,3,2,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.3<br><sub>0,0,2,0,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.4 | 1.8 | 20.0 |
| Charles Bassey (GSW) | 99% | 26.5<br><sub>24,15,19,24,29</sub> | 11.7<br><sub>12,5,4,8,13</sub> |  | 9.5<br><sub>7,2,6,4,13</sub> |  | 1.9<br><sub>3,1,2,4,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.4 | 1.6 | 23.1 |
| De'Anthony Melton (GSW) | 100% | 26.5<br><sub>24,25,-,-,-</sub> | 12.6<br><sub>10,19,-,-,-</sub> |  | 4.1<br><sub>3,2,-,-,-</sub> |  | 4.2<br><sub>3,2,-,-,-</sub> |  | 2.1<br><sub>2,5,-,-,-</sub> |  | 1.7 | 0.5 | 2.2 | 20.9 |
| Brandon Williams (GSW) | 98% | 23.8<br><sub>13,15,17,18,19</sub> | 15.0<br><sub>2,22,11,12,11</sub> |  | 3.0<br><sub>0,1,3,0,3</sub> |  | 3.6<br><sub>0,0,1,2,2</sub> |  | 1.1<br><sub>0,3,1,0,0</sub> |  | 0.8 | 0.4 | 1.9 | 21.6 |
| Will Richard (GSW) | 80% | 22.5<br><sub>-,-,21,13,16</sub> | 6.4<br><sub>-,-,6,12,3</sub> |  | 3.1<br><sub>-,-,3,1,6</sub> |  | 1.4<br><sub>-,-,0,1,0</sub> |  | 0.9<br><sub>-,-,0,4,1</sub> |  | 1.1 | 0.2 | 0.8 | 10.9 |
| Georges Niang (GSW) | 99% | 22.0<br><sub>18,16,14,14,17</sub> | 8.7<br><sub>6,7,2,2,2</sub> |  | 3.0<br><sub>2,1,3,1,1</sub> |  | 1.8<br><sub>0,2,0,3,3</sub> |  | 1.4<br><sub>2,1,0,0,0</sub> |  | 0.5 | 0.2 | 1.0 | 13.4 |
| Gary Payton II (GSW) | 54% | 21.0<br><sub>10,14,17,24,19</sub> | 8.3<br><sub>0,4,4,18,11</sub> |  | 3.9<br><sub>4,1,4,3,7</sub> |  | 2.0<br><sub>2,3,1,3,5</sub> |  | 0.7<br><sub>0,0,0,2,1</sub> |  | 1.1 | 0.3 | 0.9 | 14.2 |
| Al Horford (GSW) | 54% | 19.5<br><sub>21,5,15,22,18</sub> | 6.0<br><sub>5,0,5,9,2</sub> |  | 4.3<br><sub>4,0,0,6,3</sub> |  | 2.2<br><sub>2,0,1,4,1</sub> |  | 0.9<br><sub>1,0,1,3,0</sub> |  | 0.5 | 1.0 | 0.6 | 12.5 |
| LJ Cryer (GSW) | 48% | 16.1<br><sub>-,-,15,-,-</sub> | 7.8<br><sub>-,-,10,-,-</sub> |  | 1.4<br><sub>-,-,4,-,-</sub> |  | 1.7<br><sub>-,-,0,-,-</sub> |  | 1.4<br><sub>-,-,2,-,-</sub> |  | 0.4 | 0.1 | 0.8 | 10.8 |
| Graham Ike (GSW) | 58% | 12.9<br><sub>2,-,6,-,-</sub> | 5.2<br><sub>0,-,1,-,-</sub> |  | 3.0<br><sub>0,-,1,-,-</sub> |  | 1.5<br><sub>0,-,2,-,-</sub> |  | 0.3<br><sub>0,-,0,-,-</sub> |  | 0.4 | 0.6 | 0.7 | 9.7 |
| Malevy Leons (GSW) | 38% | 11.7<br><sub>-,-,7,-,-</sub> | 3.2<br><sub>-,-,6,-,-</sub> |  | 2.3<br><sub>-,-,0,-,-</sub> |  | 0.9<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,1,-,-</sub> |  | 0.6 | 0.5 | 0.5 | 6.4 |

</details>

<details><summary>if Naji Marshall plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 99% | 37.3<br><sub>37,38,41,39,33</sub> | 28.7<br><sub>25,35,35,19,48</sub> | 28.5 · –<br><sub>o 48% · u 52%</sub> | 7.2<br><sub>8,7,7,13,7</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 8.9<br><sub>10,11,13,13,8</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>0,2,1,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 2.0 | 0.9 | 4.0 | 44.7 |
| Zaccharie Risacher (DAL) | 99% | 30.0<br><sub>15,28,26,22,33</sub> | 11.5<br><sub>3,18,13,12,15</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>1,2,3,3,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>1,0,1,1,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.2<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.7 | 1.1 | 18.1 |
| Caleb Martin (DAL) | 99% | 28.8<br><sub>16,28,36,24,28</sub> | 8.3<br><sub>7,4,11,2,7</sub> | 6.5 · –<br><sub>o 55% · u 45%</sub> | 4.2<br><sub>3,2,4,3,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 3.3<br><sub>2,4,2,3,5</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.1<br><sub>1,0,2,0,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.4 | 0.4 | 1.1 | 15.7 |
| Daniel Gafford (DAL) | 99% | 27.7<br><sub>31,29,30,27,20</sub> | 13.0<br><sub>22,16,9,18,7</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 7.6<br><sub>9,11,7,8,5</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>1,1,3,0,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.4<br><sub>2,1,0,0,1</sub> | 0.5<br><sub>o 33% · u 67%</sub> | 1.1 | 1.3 | 1.4 | 22.6 |
| Morez Johnson Jr. (DAL) | 99% | 27.0<br><sub>18,22,30,8,35</sub> | 10.1<br><sub>9,2,12,3,14</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 5.7<br><sub>2,8,9,2,9</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 2.6<br><sub>2,1,1,1,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.4<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.4 | 1.7 | 18.5 |
| Naji Marshall (DAL) | 100% | 25.9<br><sub>19,19,29,25,23</sub> | 12.7<br><sub>9,3,24,15,10</sub> | 11.5 · – | 3.5<br><sub>1,3,0,4,5</sub> | 2.5 | 3.1<br><sub>1,2,1,1,2</sub> | 2.5 | 1.0<br><sub>1,0,3,1,0</sub> | 0.5 | 1.4 | 0.1 | 1.8 | 19.2 |
| Santi Aldama (DAL) | 99% | 24.9<br><sub>21,15,15,39,25</sub> | 11.5<br><sub>10,3,10,23,7</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 5.4<br><sub>3,1,1,9,8</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>1,3,0,5,4</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.4<br><sub>2,0,1,3,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.8 | 0.4 | 1.2 | 19.1 |
| Walter Clayton Jr. (DAL) | 98% | 20.0<br><sub>4,21,9,15,19</sub> | 8.7<br><sub>8,16,5,11,14</sub> |  | 2.2<br><sub>0,2,0,1,0</sub> |  | 3.0<br><sub>0,1,2,4,2</sub> |  | 1.2<br><sub>2,2,1,3,2</sub> |  | 0.7 | 0.2 | 1.6 | 14.0 |
| Max Christie (DAL) | 99% | 17.6<br><sub>14,12,4,12,12</sub> | 6.9<br><sub>3,6,0,3,3</sub> |  | 2.0<br><sub>1,1,1,1,2</sub> |  | 1.0<br><sub>1,0,0,0,0</sub> |  | 1.1<br><sub>1,2,0,1,0</sub> |  | 0.5 | 0.3 | 0.8 | 10.0 |
| Marcus Sasser (DAL) | 63% | 12.1<br><sub>-,1,-,9,2</sub> | 4.3<br><sub>-,0,-,0,0</sub> |  | 1.1<br><sub>-,0,-,0,0</sub> |  | 1.5<br><sub>-,0,-,0,0</sub> |  | 0.5<br><sub>-,0,-,0,0</sub> |  | 0.4 | 0.1 | 0.7 | 6.9 |
| Moussa Cisse (DAL) | 64% | 11.0<br><sub>2,1,-,19,10</sub> | 3.3<br><sub>0,2,-,2,3</sub> |  | 4.2<br><sub>1,0,-,9,6</sub> |  | 0.3<br><sub>0,0,-,0,1</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.7 | 0.5 | 7.8 |
| Tarik Biberovic (DAL) | 8% | 8.6 | 3.6 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.2 | 0.1 | 0.4 | 6.0 |
| Tobi Lawal (DAL) | 28% | 7.6<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.7 |
| Brandin Podziemski (GSW) | 99% | 35.4<br><sub>37,30,31,37,34</sub> | 20.1<br><sub>24,4,26,14,15</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 5.8<br><sub>6,6,4,6,5</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 6.0<br><sub>6,5,4,4,3</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 2.7<br><sub>4,1,2,2,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.3 | 2.9 | 31.9 |
| Yaxel Lendeborg (GSW) | 99% | 34.0<br><sub>36,33,29,29,34</sub> | 20.5<br><sub>27,12,15,6,26</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 7.5<br><sub>7,8,5,2,6</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 5.7<br><sub>9,3,4,6,4</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.6<br><sub>3,2,1,0,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.8 | 3.5 | 33.7 |
| Gui Santos (GSW) | 98% | 28.9<br><sub>25,22,25,27,24</sub> | 13.1<br><sub>6,6,16,12,2</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>1,2,2,4,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>4,3,2,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>0,0,2,0,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.5 | 2.2 | 22.2 |
| Will Richard (GSW) | 80% | 27.1<br><sub>-,-,21,13,16</sub> | 8.8<br><sub>-,-,6,12,3</sub> |  | 3.8<br><sub>-,-,3,1,6</sub> |  | 2.0<br><sub>-,-,0,1,0</sub> |  | 1.2<br><sub>-,-,0,4,1</sub> |  | 1.2 | 0.3 | 1.2 | 14.5 |
| Charles Bassey (GSW) | 99% | 26.9<br><sub>24,15,19,24,29</sub> | 12.6<br><sub>12,5,4,8,13</sub> |  | 9.9<br><sub>7,2,6,4,13</sub> |  | 2.1<br><sub>3,1,2,4,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.3 | 2.1 | 24.7 |
| Brandon Williams (GSW) | 98% | 26.5<br><sub>13,15,17,18,19</sub> | 16.9<br><sub>2,22,11,12,11</sub> |  | 3.5<br><sub>0,1,3,0,3</sub> |  | 4.1<br><sub>0,0,1,2,2</sub> |  | 1.2<br><sub>0,3,1,0,0</sub> |  | 0.9 | 0.4 | 2.4 | 24.5 |
| Georges Niang (GSW) | 99% | 25.2<br><sub>18,16,14,14,17</sub> | 10.3<br><sub>6,7,2,2,2</sub> |  | 3.4<br><sub>2,1,3,1,1</sub> |  | 2.1<br><sub>0,2,0,3,3</sub> |  | 1.7<br><sub>2,1,0,0,0</sub> |  | 0.5 | 0.2 | 1.4 | 15.8 |
| Gary Payton II (GSW) | 54% | 24.6<br><sub>10,14,17,24,19</sub> | 10.0<br><sub>0,4,4,18,11</sub> |  | 4.6<br><sub>4,1,4,3,7</sub> |  | 2.5<br><sub>2,3,1,3,5</sub> |  | 0.9<br><sub>0,0,0,2,1</sub> |  | 1.3 | 0.4 | 1.2 | 17.0 |
| Al Horford (GSW) | 54% | 23.3<br><sub>21,5,15,22,18</sub> | 7.1<br><sub>5,0,5,9,2</sub> |  | 5.2<br><sub>4,0,0,6,3</sub> |  | 2.9<br><sub>2,0,1,4,1</sub> |  | 1.1<br><sub>1,0,1,3,0</sub> |  | 0.5 | 1.2 | 0.8 | 15.2 |
| LJ Cryer (GSW) | 48% | 20.1<br><sub>-,-,15,-,-</sub> | 10.0<br><sub>-,-,10,-,-</sub> |  | 1.7<br><sub>-,-,4,-,-</sub> |  | 2.0<br><sub>-,-,0,-,-</sub> |  | 1.8<br><sub>-,-,2,-,-</sub> |  | 0.5 | 0.1 | 1.1 | 13.7 |
| Graham Ike (GSW) | 58% | 15.9<br><sub>2,-,6,-,-</sub> | 6.5<br><sub>0,-,1,-,-</sub> |  | 3.7<br><sub>0,-,1,-,-</sub> |  | 1.9<br><sub>0,-,2,-,-</sub> |  | 0.5<br><sub>0,-,0,-,-</sub> |  | 0.5 | 0.7 | 1.0 | 12.0 |
| Malevy Leons (GSW) | 38% | 15.5<br><sub>-,-,7,-,-</sub> | 4.5<br><sub>-,-,6,-,-</sub> |  | 3.0<br><sub>-,-,0,-,-</sub> |  | 1.2<br><sub>-,-,1,-,-</sub> |  | 0.3<br><sub>-,-,1,-,-</sub> |  | 0.7 | 0.6 | 0.8 | 8.6 |

</details>

<details><summary>if Stephen Curry plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 99% | 37.5<br><sub>37,38,41,39,33</sub> | 29.3<br><sub>25,35,35,19,48</sub> | 28.5 · –<br><sub>o 48% · u 52%</sub> | 7.2<br><sub>8,7,7,13,7</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 8.9<br><sub>10,11,13,13,8</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>0,2,1,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.9 | 1.0 | 4.4 | 45.4 |
| Zaccharie Risacher (DAL) | 99% | 31.9<br><sub>15,28,26,22,33</sub> | 13.2<br><sub>3,18,13,12,15</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>1,2,3,3,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>1,0,1,1,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.4<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.7 | 1.3 | 20.2 |
| Morez Johnson Jr. (DAL) | 99% | 30.0<br><sub>18,22,30,8,35</sub> | 11.7<br><sub>9,2,12,3,14</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 6.3<br><sub>2,8,9,2,9</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>2,1,1,1,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.5<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.5 | 1.9 | 21.1 |
| Caleb Martin (DAL) | 99% | 30.0<br><sub>16,28,36,24,28</sub> | 9.1<br><sub>7,4,11,2,7</sub> | 6.5 · –<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>3,2,4,3,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 3.6<br><sub>2,4,2,3,5</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>1,0,2,0,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.4 | 0.4 | 1.2 | 17.1 |
| Daniel Gafford (DAL) | 99% | 27.5<br><sub>31,29,30,27,20</sub> | 13.1<br><sub>22,16,9,18,7</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 7.5<br><sub>9,11,7,8,5</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>1,1,3,0,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.5<br><sub>2,1,0,0,1</sub> | 0.5<br><sub>o 33% · u 67%</sub> | 1.0 | 1.3 | 1.6 | 22.8 |
| Santi Aldama (DAL) | 99% | 27.4<br><sub>21,15,15,39,25</sub> | 12.8<br><sub>10,3,10,23,7</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>3,1,1,9,8</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>1,3,0,5,4</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.6<br><sub>2,0,1,3,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.4 | 1.5 | 21.2 |
| Walter Clayton Jr. (DAL) | 98% | 22.6<br><sub>4,21,9,15,19</sub> | 9.8<br><sub>8,16,5,11,14</sub> |  | 2.6<br><sub>0,2,0,1,0</sub> |  | 3.5<br><sub>0,1,2,4,2</sub> |  | 1.4<br><sub>2,2,1,3,2</sub> |  | 0.8 | 0.2 | 1.7 | 15.9 |
| Max Christie (DAL) | 99% | 20.8<br><sub>14,12,4,12,12</sub> | 8.4<br><sub>3,6,0,3,3</sub> |  | 2.4<br><sub>1,1,1,1,2</sub> |  | 1.2<br><sub>1,0,0,0,0</sub> |  | 1.4<br><sub>1,2,0,1,0</sub> |  | 0.6 | 0.3 | 0.8 | 12.0 |
| Marcus Sasser (DAL) | 63% | 14.8<br><sub>-,1,-,9,2</sub> | 5.5<br><sub>-,0,-,0,0</sub> |  | 1.2<br><sub>-,0,-,0,0</sub> |  | 1.9<br><sub>-,0,-,0,0</sub> |  | 0.8<br><sub>-,0,-,0,0</sub> |  | 0.5 | 0.1 | 0.8 | 8.6 |
| Moussa Cisse (DAL) | 64% | 12.0<br><sub>2,1,-,19,10</sub> | 3.5<br><sub>0,2,-,2,3</sub> |  | 4.6<br><sub>1,0,-,9,6</sub> |  | 0.3<br><sub>0,0,-,0,1</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.7 | 0.6 | 8.4 |
| Tobi Lawal (DAL) | 28% | 10.1<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 6.1 |
| Tarik Biberovic (DAL) | 8% | 8.8 | 3.6 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.2 | 0.2 | 0.5 | 6.1 |
| Brandin Podziemski (GSW) | 99% | 36.1<br><sub>37,30,31,37,34</sub> | 17.1<br><sub>24,4,26,14,15</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 5.7<br><sub>6,6,4,6,5</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 5.0<br><sub>6,5,4,4,3</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 2.6<br><sub>4,1,2,2,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.2 | 2.3 | 27.8 |
| Yaxel Lendeborg (GSW) | 99% | 34.6<br><sub>36,33,29,29,34</sub> | 18.9<br><sub>27,12,15,6,26</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 7.4<br><sub>7,8,5,2,6</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 5.0<br><sub>9,3,4,6,4</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.7<br><sub>3,2,1,0,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.9 | 3.2 | 31.3 |
| Stephen Curry (GSW) | 100% | 33.4<br><sub>30,33,-,34,31</sub> | 27.0<br><sub>24,40,-,19,31</sub> | 25.5 · – | 4.2<br><sub>4,4,-,7,2</sub> | 3.5 | 6.1<br><sub>2,3,-,7,6</sub> | 4.5 | 4.9<br><sub>3,8,-,2,6</sub> | 4.5 | 1.1 | 0.4 | 3.1 | 37.3 |
| Gui Santos (GSW) | 98% | 27.8<br><sub>25,22,25,27,24</sub> | 10.9<br><sub>6,6,16,12,2</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>1,2,2,4,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>4,3,2,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.3<br><sub>0,0,2,0,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.4 | 1.6 | 19.1 |
| Charles Bassey (GSW) | 99% | 26.6<br><sub>24,15,19,24,29</sub> | 11.0<br><sub>12,5,4,8,13</sub> |  | 9.5<br><sub>7,2,6,4,13</sub> |  | 1.8<br><sub>3,1,2,4,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.3 | 1.5 | 22.4 |
| Brandon Williams (GSW) | 98% | 22.8<br><sub>13,15,17,18,19</sub> | 13.3<br><sub>2,22,11,12,11</sub> |  | 2.9<br><sub>0,1,3,0,3</sub> |  | 3.3<br><sub>0,0,1,2,2</sub> |  | 1.0<br><sub>0,3,1,0,0</sub> |  | 0.8 | 0.4 | 1.6 | 19.6 |
| Will Richard (GSW) | 80% | 22.0<br><sub>-,-,21,13,16</sub> | 6.1<br><sub>-,-,6,12,3</sub> |  | 3.0<br><sub>-,-,3,1,6</sub> |  | 1.4<br><sub>-,-,0,1,0</sub> |  | 0.8<br><sub>-,-,0,4,1</sub> |  | 1.0 | 0.2 | 0.8 | 10.5 |
| Georges Niang (GSW) | 99% | 21.4<br><sub>18,16,14,14,17</sub> | 7.7<br><sub>6,7,2,2,2</sub> |  | 2.9<br><sub>2,1,3,1,1</sub> |  | 1.6<br><sub>0,2,0,3,3</sub> |  | 1.3<br><sub>2,1,0,0,0</sub> |  | 0.5 | 0.2 | 0.9 | 12.2 |
| Gary Payton II (GSW) | 54% | 20.5<br><sub>10,14,17,24,19</sub> | 7.6<br><sub>0,4,4,18,11</sub> |  | 3.7<br><sub>4,1,4,3,7</sub> |  | 1.9<br><sub>2,3,1,3,5</sub> |  | 0.7<br><sub>0,0,0,2,1</sub> |  | 1.1 | 0.3 | 0.9 | 13.2 |
| Al Horford (GSW) | 54% | 19.1<br><sub>21,5,15,22,18</sub> | 5.6<br><sub>5,0,5,9,2</sub> |  | 4.2<br><sub>4,0,0,6,3</sub> |  | 2.1<br><sub>2,0,1,4,1</sub> |  | 0.9<br><sub>1,0,1,3,0</sub> |  | 0.4 | 1.0 | 0.6 | 12.0 |
| LJ Cryer (GSW) | 48% | 15.0<br><sub>-,-,15,-,-</sub> | 6.7<br><sub>-,-,10,-,-</sub> |  | 1.3<br><sub>-,-,4,-,-</sub> |  | 1.5<br><sub>-,-,0,-,-</sub> |  | 1.2<br><sub>-,-,2,-,-</sub> |  | 0.4 | 0.1 | 0.7 | 9.4 |
| Graham Ike (GSW) | 58% | 12.1<br><sub>2,-,6,-,-</sub> | 4.4<br><sub>0,-,1,-,-</sub> |  | 2.9<br><sub>0,-,1,-,-</sub> |  | 1.4<br><sub>0,-,2,-,-</sub> |  | 0.3<br><sub>0,-,0,-,-</sub> |  | 0.4 | 0.6 | 0.7 | 8.6 |
| Malevy Leons (GSW) | 38% | 11.6<br><sub>-,-,7,-,-</sub> | 3.1<br><sub>-,-,6,-,-</sub> |  | 2.3<br><sub>-,-,0,-,-</sub> |  | 0.8<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,1,-,-</sub> |  | 0.5 | 0.5 | 0.5 | 6.3 |

</details>

<details><summary>if Draymond Green plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 99% | 37.5<br><sub>37,38,41,39,33</sub> | 29.2<br><sub>25,35,35,19,48</sub> | 28.5 · –<br><sub>o 48% · u 52%</sub> | 7.2<br><sub>8,7,7,13,7</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 9.0<br><sub>10,11,13,13,8</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>0,2,1,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 2.0 | 1.0 | 4.4 | 45.4 |
| Zaccharie Risacher (DAL) | 99% | 31.9<br><sub>15,28,26,22,33</sub> | 13.2<br><sub>3,18,13,12,15</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>1,2,3,3,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>1,0,1,1,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.4<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.7 | 1.3 | 20.2 |
| Caleb Martin (DAL) | 99% | 30.1<br><sub>16,28,36,24,28</sub> | 9.1<br><sub>7,4,11,2,7</sub> | 6.5 · –<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>3,2,4,3,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 3.7<br><sub>2,4,2,3,5</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>1,0,2,0,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.4 | 0.4 | 1.3 | 17.1 |
| Morez Johnson Jr. (DAL) | 99% | 30.0<br><sub>18,22,30,8,35</sub> | 11.7<br><sub>9,2,12,3,14</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 6.3<br><sub>2,8,9,2,9</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>2,1,1,1,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.5<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.5 | 1.9 | 21.1 |
| Daniel Gafford (DAL) | 99% | 27.5<br><sub>31,29,30,27,20</sub> | 13.2<br><sub>22,16,9,18,7</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 7.5<br><sub>9,11,7,8,5</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>1,1,3,0,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.5<br><sub>2,1,0,0,1</sub> | 0.5<br><sub>o 33% · u 67%</sub> | 1.0 | 1.3 | 1.5 | 22.8 |
| Santi Aldama (DAL) | 99% | 27.4<br><sub>21,15,15,39,25</sub> | 12.8<br><sub>10,3,10,23,7</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>3,1,1,9,8</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>1,3,0,5,4</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.6<br><sub>2,0,1,3,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.4 | 1.5 | 21.3 |
| Walter Clayton Jr. (DAL) | 98% | 22.7<br><sub>4,21,9,15,19</sub> | 9.9<br><sub>8,16,5,11,14</sub> |  | 2.6<br><sub>0,2,0,1,0</sub> |  | 3.5<br><sub>0,1,2,4,2</sub> |  | 1.5<br><sub>2,2,1,3,2</sub> |  | 0.8 | 0.2 | 1.7 | 16.0 |
| Max Christie (DAL) | 99% | 20.8<br><sub>14,12,4,12,12</sub> | 8.4<br><sub>3,6,0,3,3</sub> |  | 2.4<br><sub>1,1,1,1,2</sub> |  | 1.2<br><sub>1,0,0,0,0</sub> |  | 1.4<br><sub>1,2,0,1,0</sub> |  | 0.6 | 0.3 | 0.8 | 12.0 |
| Marcus Sasser (DAL) | 63% | 14.9<br><sub>-,1,-,9,2</sub> | 5.5<br><sub>-,0,-,0,0</sub> |  | 1.2<br><sub>-,0,-,0,0</sub> |  | 1.9<br><sub>-,0,-,0,0</sub> |  | 0.8<br><sub>-,0,-,0,0</sub> |  | 0.5 | 0.1 | 0.8 | 8.6 |
| Moussa Cisse (DAL) | 64% | 12.1<br><sub>2,1,-,19,10</sub> | 3.5<br><sub>0,2,-,2,3</sub> |  | 4.6<br><sub>1,0,-,9,6</sub> |  | 0.3<br><sub>0,0,-,0,1</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.7 | 0.6 | 8.5 |
| Tobi Lawal (DAL) | 28% | 10.1<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 6.1 |
| Tarik Biberovic (DAL) | 8% | 8.6 | 3.6 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Brandin Podziemski (GSW) | 99% | 35.4<br><sub>37,30,31,37,34</sub> | 19.9<br><sub>24,4,26,14,15</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 5.5<br><sub>6,6,4,6,5</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 5.3<br><sub>6,5,4,4,3</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 2.7<br><sub>4,1,2,2,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.2 | 2.5 | 30.7 |
| Yaxel Lendeborg (GSW) | 99% | 34.0<br><sub>36,33,29,29,34</sub> | 20.8<br><sub>27,12,15,6,26</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 7.3<br><sub>7,8,5,2,6</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 5.0<br><sub>9,3,4,6,4</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.6<br><sub>3,2,1,0,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.8 | 3.4 | 33.1 |
| Draymond Green (GSW) | 100% | 27.3<br><sub>-,32,25,-,-</sub> | 6.4<br><sub>-,10,0,-,-</sub> | 5.5 · – | 5.1<br><sub>-,4,2,-,-</sub> | 4.5 | 6.1<br><sub>-,7,5,-,-</sub> | 5.5 | 0.8<br><sub>-,1,0,-,-</sub> | 0.5 | 1.0 | 0.8 | 2.7 | 17.6 |
| Charles Bassey (GSW) | 99% | 26.8<br><sub>24,15,19,24,29</sub> | 12.3<br><sub>12,5,4,8,13</sub> |  | 9.7<br><sub>7,2,6,4,13</sub> |  | 2.0<br><sub>3,1,2,4,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.4 | 1.8 | 23.9 |
| Gui Santos (GSW) | 98% | 26.8<br><sub>25,22,25,27,24</sub> | 11.8<br><sub>6,6,16,12,2</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>1,2,2,4,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>4,3,2,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.3<br><sub>0,0,2,0,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.4 | 1.8 | 19.9 |
| Brandon Williams (GSW) | 98% | 23.7<br><sub>13,15,17,18,19</sub> | 15.6<br><sub>2,22,11,12,11</sub> |  | 3.0<br><sub>0,1,3,0,3</sub> |  | 3.5<br><sub>0,0,1,2,2</sub> |  | 1.1<br><sub>0,3,1,0,0</sub> |  | 0.8 | 0.4 | 2.0 | 22.1 |
| Will Richard (GSW) | 80% | 23.2<br><sub>-,-,21,13,16</sub> | 7.4<br><sub>-,-,6,12,3</sub> |  | 3.1<br><sub>-,-,3,1,6</sub> |  | 1.5<br><sub>-,-,0,1,0</sub> |  | 1.0<br><sub>-,-,0,4,1</sub> |  | 1.1 | 0.2 | 0.9 | 12.0 |
| Gary Payton II (GSW) | 54% | 20.9<br><sub>10,14,17,24,19</sub> | 8.9<br><sub>0,4,4,18,11</sub> |  | 3.8<br><sub>4,1,4,3,7</sub> |  | 2.0<br><sub>2,3,1,3,5</sub> |  | 0.8<br><sub>0,0,0,2,1</sub> |  | 1.1 | 0.3 | 0.9 | 14.7 |
| Georges Niang (GSW) | 99% | 20.5<br><sub>18,16,14,14,17</sub> | 8.5<br><sub>6,7,2,2,2</sub> |  | 2.8<br><sub>2,1,3,1,1</sub> |  | 1.6<br><sub>0,2,0,3,3</sub> |  | 1.3<br><sub>2,1,0,0,0</sub> |  | 0.4 | 0.2 | 1.0 | 12.9 |
| Al Horford (GSW) | 54% | 19.1<br><sub>21,5,15,22,18</sub> | 6.1<br><sub>5,0,5,9,2</sub> |  | 4.2<br><sub>4,0,0,6,3</sub> |  | 2.2<br><sub>2,0,1,4,1</sub> |  | 0.9<br><sub>1,0,1,3,0</sub> |  | 0.5 | 1.0 | 0.6 | 12.4 |
| LJ Cryer (GSW) | 48% | 16.9<br><sub>-,-,15,-,-</sub> | 8.4<br><sub>-,-,10,-,-</sub> |  | 1.4<br><sub>-,-,4,-,-</sub> |  | 1.7<br><sub>-,-,0,-,-</sub> |  | 1.5<br><sub>-,-,2,-,-</sub> |  | 0.4 | 0.1 | 0.8 | 11.5 |
| Graham Ike (GSW) | 58% | 11.3<br><sub>2,-,6,-,-</sub> | 4.6<br><sub>0,-,1,-,-</sub> |  | 2.6<br><sub>0,-,1,-,-</sub> |  | 1.3<br><sub>0,-,2,-,-</sub> |  | 0.3<br><sub>0,-,0,-,-</sub> |  | 0.4 | 0.6 | 0.7 | 8.6 |
| Malevy Leons (GSW) | 38% | 10.8<br><sub>-,-,7,-,-</sub> | 3.2<br><sub>-,-,6,-,-</sub> |  | 2.1<br><sub>-,-,0,-,-</sub> |  | 0.8<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,1,-,-</sub> |  | 0.5 | 0.5 | 0.5 | 6.1 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-22/`._
