# NBA model · Tue 22 Dec 2026 (US date)

Updated **Tue 22 Dec, 07:43 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-22/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander AST over 9.5 (10+) | DET @ OKC | draftkings | 12.80 | 10.55 | 5.91 | 16.9% | 7.3% | 9.5% | +21.3% | +116.6% | 0.4% |
| Trae Young AST over 13.5 (14+) | TOR @ WAS | draftkings | 14.60 | 12.15 | 6.89 | 14.5% | 6.4% | 8.2% | +20.2% | +111.8% | 0.4% |
| Trae Young AST over 15.5 (16+) | TOR @ WAS | draftkings | 30.00 | 25.64 | 15.22 | 6.6% | 3.1% | 3.9% | +16.9% | +97.0% | 0.1% |
| Shai Gilgeous-Alexander PA over 59.5 (60+) | DET @ OKC | draftkings | 24.00 | 20.66 | 12.40 | 8.1% | 3.9% | 4.8% | +16.1% | +93.6% | 0.2% |
| Shai Gilgeous-Alexander PTS over 54.5 (55+) | DET @ OKC | draftkings | 30.00 | 26.74 | 16.95 | 5.9% | 3.1% | 3.7% | +12.3% | +76.9% | 0.1% |
| Trae Young AST over 11.5 (12+) | TOR @ WAS | draftkings | 6.15 | 5.53 | 3.58 | 27.9% | 15.2% | 18.1% | +11.1% | +71.6% | 0.5% |
| Collin Murray-Boyles AST over 5.5 (6+) | TOR @ WAS | draftkings | 20.60 | 18.73 | 12.39 | 8.1% | 4.5% | 5.3% | +9.9% | +66.2% | 0.1% |
| Daniel Gafford PRA over 29.5 (30+) | DAL @ GSW | draftkings | 8.50 | 7.80 | 5.24 | 19.1% | 11.0% | 12.8% | +9.0% | +62.2% | 0.3% |
| Collin Murray-Boyles AST over 3.5 (4+) | TOR @ WAS | draftkings | 5.05 | 4.66 | 3.16 | 31.6% | 18.5% | 21.5% | +8.4% | +59.7% | 0.5% |
| Daniel Gafford PRA over 34.5 (35+) | DAL @ GSW | draftkings | 19.20 | 17.73 | 12.10 | 8.3% | 4.9% | 5.6% | +8.2% | +58.7% | 0.1% |
| Anthony Davis AST over 5.5 (6+) | TOR @ WAS | draftkings | 12.20 | 11.29 | 7.71 | 13.0% | 7.7% | 8.9% | +8.1% | +58.2% | 0.2% |
| Shai Gilgeous-Alexander PR over 59.5 (60+) | DET @ OKC | draftkings | 26.00 | 24.15 | 16.61 | 6.0% | 3.6% | 4.1% | +7.7% | +56.5% | 0.1% |
| Anthony Davis BLK over 3.5 (4+) | TOR @ WAS | draftkings | 9.80 | 9.13 | 6.34 | 15.8% | 9.5% | 10.9% | +7.3% | +54.7% | 0.2% |
| Zaccharie Risacher AST over 3.5 (4+) | DAL @ GSW | draftkings | 15.80 | 14.77 | 10.29 | 9.7% | 5.9% | 6.8% | +7.0% | +53.6% | 0.1% |
| Shai Gilgeous-Alexander STL over 2.5 (3+) | DET @ OKC | draftkings | 9.10 | 8.53 | 5.98 | 16.7% | 10.3% | 11.7% | +6.7% | +52.2% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| TOR @ WAS | Wed 23 Dec 11:00 | 113.7–109.7 | TOR 61% | 1.64 / 2.57 | WAS +4.5 | 223.5 | WAS -1.5 covers 36%; o220.5 56% |
| DET @ OKC | Wed 23 Dec 12:00 | 110.5–110.9 | DET 49% | 2.05 / 1.95 | OKC +0.5 | 221.5 | OKC -2.5 covers 45%; o218.5 56% |
| DAL @ GSW | Wed 23 Dec 14:30 | 112.4–112.2 | DAL 50% | 1.98 / 2.02 | GSW +0.5 | 224.5 | GSW -3.5 covers 40%; o227.5 44% |

### TOR @ WAS
Out: Justin Champagnie (WAS), Tristan Vukcevic (WAS), Jamir Watkins (WAS), Scottie Barnes (TOR), Trayce Jackson-Davis (TOR), Kawhi Leonard (TOR)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trae Young AST over 8.5 (9+) | TOR @ WAS | draftkings | 2.09 | 2.09 | 1.71 | 58.6% | 44.8% | 47.9% | +0.2% | +22.4% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 113.7–109.7 | TOR 61% | 1.64 / 2.57 | WAS +4.5 | 223.5 | WAS -1.5 covers 36%; o220.5 56% |
| Expected (weighted by chance each plays) | 113.9–109.8 | TOR 61% | 1.65 / 2.55 | WAS +4.5 | 223.5 | WAS -1.5 covers 36%; o220.5 57% |
| if Jakob Poeltl plays | 113.7–109.1 | TOR 63% | 1.59 / 2.69 | WAS +4.5 | 222.5 | WAS -1.5 covers 34%; o220.5 54% |
| if Will Riley plays | 114.0–109.8 | TOR 61% | 1.63 / 2.60 | WAS +4.5 | 223.5 | WAS -1.5 covers 36%; o220.5 57% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tre Johnson (WAS) | Questionable | 55% | 15.0 | 6.2 | 1.4 | 0.7 | 0.9 | 0.4 | 0.1 | 0.7 | 8.3 | small |
| Jakob Poeltl (TOR) | Questionable | 55% | 25.6 | 12.4 | 8.0 | 2.2 | 0.0 | 1.1 | 1.0 | 1.4 | 22.5 | full tables below |
| Kevin McCullar Jr. (TOR) | Day-To-Day | 70% | 9.1 | 3.0 | 1.7 | 0.9 | 0.2 | 0.5 | 0.1 | 0.5 | 5.6 | small |
| Will Riley (WAS) | Questionable | 55% | 20.1 | 7.4 | 2.2 | 1.1 | 0.8 | 0.6 | 0.1 | 0.9 | 10.7 | full tables below |

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett | 99% | 35.6<br><sub>29,-,33,39,36</sub> | 25.6<br><sub>16,-,17,19,16</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 6.4<br><sub>2,-,4,8,9</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>5,-,2,6,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>2,-,2,0,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.4 | 2.9 | 36.8 |
| Immanuel Quickley | 98% | 33.6<br><sub>33,32,28,38,29</sub> | 20.0<br><sub>12,17,9,30,18</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>5,5,5,1,1</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 8.0<br><sub>11,2,6,6,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>1,0,1,4,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.1 | 1.9 | 32.2 |
| Ja'Kobe Walter | 99% | 33.4<br><sub>36,30,32,34,32</sub> | 13.5<br><sub>21,2,12,16,17</sub> |  | 4.3<br><sub>6,3,2,8,3</sub> |  | 2.6<br><sub>1,2,4,3,2</sub> |  | 2.2<br><sub>3,0,3,3,3</sub> |  | 1.4 | 0.3 | 1.0 | 20.4 |
| Allen Graves | 99% | 29.8<br><sub>13,15,32,27,30</sub> | 9.7<br><sub>0,7,4,12,4</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 6.2<br><sub>3,2,7,9,6</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.3<br><sub>0,0,0,1,1</sub> |  | 1.1<br><sub>0,1,0,1,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.1 | 0.4 | 1.0 | 17.1 |
| Collin Murray-Boyles | 86% | 29.6<br><sub>-,-,-,28,31</sub> | 14.4<br><sub>-,-,-,17,20</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 6.8<br><sub>-,-,-,7,8</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>-,-,-,6,6</sub> |  | 0.6<br><sub>-,-,-,1,0</sub> |  | 1.7 | 1.7 | 1.9 | 24.1 |
| Jamal Shead | 99% | 26.7<br><sub>20,18,20,31,27</sub> | 9.7<br><sub>9,3,3,4,11</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>1,0,3,1,0</sub> |  | 6.6<br><sub>3,0,8,8,5</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 1.0<br><sub>1,1,0,0,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.1 | 0.2 | 1.6 | 18.5 |
| Jamison Battle | 67% | 25.8<br><sub>17,30,-,-,22</sub> | 12.0<br><sub>7,15,-,-,10</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>4,11,-,-,6</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>1,2,-,-,1</sub> |  | 2.3<br><sub>1,2,-,-,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.6 | 0.1 | 0.8 | 17.6 |
| Alijah Martin | 93% | 17.7<br><sub>17,16,16,17,15</sub> | 6.8<br><sub>5,3,3,9,6</sub> |  | 2.9<br><sub>4,3,4,3,5</sub> |  | 1.2<br><sub>1,1,0,1,1</sub> |  | 0.6<br><sub>1,1,0,1,1</sub> |  | 0.7 | 0.2 | 0.9 | 10.8 |
| Malachi Smith | 80% | 14.5<br><sub>-,15,13,8,6</sub> | 4.7<br><sub>-,8,6,0,0</sub> |  | 2.1<br><sub>-,2,1,1,0</sub> |  | 1.6<br><sub>-,1,0,0,0</sub> |  | 0.4<br><sub>-,2,1,0,0</sub> |  | 0.6 | 0.2 | 0.5 | 8.4 |
| Nate Bittle | 64% | 12.9<br><sub>7,11,7,-,12</sub> | 5.3<br><sub>2,3,0,-,6</sub> |  | 2.9<br><sub>1,0,3,-,4</sub> |  | 0.7<br><sub>0,1,1,-,1</sub> |  | 0.6<br><sub>0,1,0,-,0</sub> |  | 0.4 | 0.7 | 0.6 | 8.9 |
| Kyle Anderson | 52% | 11.3<br><sub>-,5,2,3,-</sub> | 3.2<br><sub>-,2,0,0,-</sub> |  | 2.1<br><sub>-,1,1,0,-</sub> |  | 1.9<br><sub>-,1,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.5 | 0.4 | 0.5 | 7.2 |
| Tyreke Key | 35% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.1 |

</details>

<details><summary>WAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Dybantsa | 99% | 37.5<br><sub>35,34,32,36,37</sub> | 17.9<br><sub>12,15,19,18,10</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 7.7<br><sub>10,4,5,6,9</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>1,4,4,2,6</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 1.2<br><sub>0,3,1,3,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.6 | 2.8 | 29.2 |
| Anthony Davis | 99% | 37.3<br><sub>32,33,38,-,35</sub> | 25.2<br><sub>12,25,31,-,23</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 12.5<br><sub>11,13,19,-,9</sub> | 10.5<br><sub>o 57% · u 43%</sub> | 3.4<br><sub>2,1,3,-,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.6<br><sub>0,0,1,-,0</sub> | 0.5<br><sub>o 43% · u 57%</sub> | 1.2 | 2.0 | 2.4 | 41.1 |
| Trae Young | 99% | 36.9<br><sub>34,31,36,33,37</sub> | 19.9<br><sub>16,17,17,13,21</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>1,3,2,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 9.6<br><sub>4,6,12,10,9</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>2,2,0,2,5</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.2 | 3.6 | 32.2 |
| Kyshawn George | 99% | 35.6<br><sub>33,31,29,34,33</sub> | 17.1<br><sub>12,5,9,18,18</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>7,9,2,6,3</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>5,4,1,6,1</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.2<br><sub>2,0,0,2,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.1 | 1.2 | 2.8 | 26.5 |
| Alex Sarr | 99% | 28.3<br><sub>27,31,18,29,28</sub> | 11.5<br><sub>13,17,5,18,11</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 6.6<br><sub>4,4,8,5,9</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>4,2,1,2,2</sub> |  | 1.3<br><sub>1,3,0,3,2</sub> | 0.5<br><sub>o 68% · u 32%</sub> | 0.8 | 1.8 | 1.3 | 19.9 |
| Bilal Coulibaly | 99% | 24.2<br><sub>22,12,24,20,17</sub> | 7.2<br><sub>7,0,6,6,2</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 3.5<br><sub>2,1,3,4,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.3<br><sub>0,1,1,0,1</sub> |  | 0.7<br><sub>1,0,0,0,0</sub> |  | 1.0 | 0.7 | 1.0 | 11.9 |
| Khris Middleton | 96% | 16.0<br><sub>21,5,13,16,13</sub> | 4.9<br><sub>2,1,3,5,2</sub> |  | 2.3<br><sub>6,0,0,0,3</sub> |  | 1.3<br><sub>3,0,1,2,0</sub> |  | 0.5<br><sub>0,0,1,1,0</sub> |  | 0.6 | 0.1 | 1.1 | 8.4 |
| Bub Carrington | 67% | 15.7<br><sub>-,17,14,6,15</sub> | 5.3<br><sub>-,5,9,3,8</sub> |  | 1.7<br><sub>-,0,4,1,2</sub> |  | 1.7<br><sub>-,0,1,1,0</sub> |  | 0.8<br><sub>-,1,3,1,2</sub> |  | 0.4 | 0.1 | 1.1 | 8.7 |
| Deandre Ayton | 52% | 13.8<br><sub>-,-,-,20,-</sub> | 4.3<br><sub>-,-,-,8,-</sub> |  | 4.5<br><sub>-,-,-,11,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.5 | 0.6 | 9.3 |
| Anthony Gill | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 4.9 |
| Tre Mann | 52% | 7.6<br><sub>-,3,-,-,3</sub> | 2.6<br><sub>-,0,-,-,3</sub> |  | 1.0<br><sub>-,1,-,-,0</sub> |  | 0.7<br><sub>-,1,-,-,0</sub> |  | 0.2<br><sub>-,0,-,-,1</sub> |  | 0.3 | 0.1 | 0.4 | 4.3 |
| John Ukomadu | 47% | 7.5<br><sub>-,3,-,-,-</sub> | 2.3<br><sub>-,1,-,-,-</sub> |  | 1.9<br><sub>-,1,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.6 |
| Felix Okpara | 52% | 6.8<br><sub>-,3,-,-,-</sub> | 3.0<br><sub>-,4,-,-,-</sub> |  | 1.7<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 5.1 |

</details>

<details><summary>if Jakob Poeltl plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett (TOR) | 99% | 34.0<br><sub>29,-,33,39,36</sub> | 23.0<br><sub>16,-,17,19,16</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 6.0<br><sub>2,-,4,8,9</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>5,-,2,6,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>2,-,2,0,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.4 | 2.6 | 33.7 |
| Immanuel Quickley (TOR) | 98% | 31.9<br><sub>33,32,28,38,29</sub> | 18.4<br><sub>12,17,9,30,18</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>5,5,5,1,1</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 7.6<br><sub>11,2,6,6,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>1,0,1,4,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.1 | 1.8 | 30.0 |
| Ja'Kobe Walter (TOR) | 99% | 31.5<br><sub>36,30,32,34,32</sub> | 12.2<br><sub>21,2,12,16,17</sub> |  | 3.9<br><sub>6,3,2,8,3</sub> |  | 2.5<br><sub>1,2,4,3,2</sub> |  | 1.9<br><sub>3,0,3,3,3</sub> |  | 1.4 | 0.2 | 1.0 | 18.7 |
| Collin Murray-Boyles (TOR) | 86% | 27.5<br><sub>-,-,-,28,31</sub> | 13.3<br><sub>-,-,-,17,20</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 6.3<br><sub>-,-,-,7,8</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>-,-,-,6,6</sub> |  | 0.6<br><sub>-,-,-,1,0</sub> |  | 1.6 | 1.6 | 1.8 | 22.3 |
| Allen Graves (TOR) | 99% | 27.0<br><sub>13,15,32,27,30</sub> | 8.4<br><sub>0,7,4,12,4</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 5.5<br><sub>3,2,7,9,6</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>0,0,0,1,1</sub> |  | 0.9<br><sub>0,1,0,1,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.0 | 0.4 | 0.9 | 15.1 |
| Jakob Poeltl (TOR) | 100% | 25.6<br><sub>33,29,30,15,-</sub> | 12.4<br><sub>14,10,24,8,-</sub> | 11.5 · – | 8.0<br><sub>13,1,4,5,-</sub> | 7.5 | 2.2<br><sub>1,0,1,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 1.1 | 1.0 | 1.4 | 22.5 |
| Jamal Shead (TOR) | 99% | 24.4<br><sub>20,18,20,31,27</sub> | 8.4<br><sub>9,3,3,4,11</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>1,0,3,1,0</sub> |  | 6.4<br><sub>3,0,8,8,5</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 0.9<br><sub>1,1,0,0,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.0 | 0.2 | 1.5 | 16.7 |
| Jamison Battle (TOR) | 67% | 23.1<br><sub>17,30,-,-,22</sub> | 10.7<br><sub>7,15,-,-,10</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>4,11,-,-,6</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.0<br><sub>1,2,-,-,1</sub> |  | 2.0<br><sub>1,2,-,-,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.6 | 0.1 | 0.7 | 15.6 |
| Alijah Martin (TOR) | 93% | 15.2<br><sub>17,16,16,17,15</sub> | 5.8<br><sub>5,3,3,9,6</sub> |  | 2.4<br><sub>4,3,4,3,5</sub> |  | 1.1<br><sub>1,1,0,1,1</sub> |  | 0.5<br><sub>1,1,0,1,1</sub> |  | 0.6 | 0.2 | 0.8 | 9.3 |
| Malachi Smith (TOR) | 80% | 11.9<br><sub>-,15,13,8,6</sub> | 4.0<br><sub>-,8,6,0,0</sub> |  | 1.6<br><sub>-,2,1,1,0</sub> |  | 1.4<br><sub>-,1,0,0,0</sub> |  | 0.3<br><sub>-,2,1,0,0</sub> |  | 0.5 | 0.2 | 0.5 | 7.0 |
| Nate Bittle (TOR) | 64% | 10.9<br><sub>7,11,7,-,12</sub> | 4.8<br><sub>2,3,0,-,6</sub> |  | 2.4<br><sub>1,0,3,-,4</sub> |  | 0.7<br><sub>0,1,1,-,1</sub> |  | 0.5<br><sub>0,1,0,-,0</sub> |  | 0.4 | 0.5 | 0.6 | 7.9 |
| Tyreke Key (TOR) | 35% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Kyle Anderson (TOR) | 52% | 7.9<br><sub>-,5,2,3,-</sub> | 2.3<br><sub>-,2,0,0,-</sub> |  | 1.4<br><sub>-,1,1,0,-</sub> |  | 1.4<br><sub>-,1,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.4 | 0.3 | 0.4 | 5.2 |
| AJ Dybantsa (WAS) | 99% | 37.5<br><sub>35,34,32,36,37</sub> | 17.8<br><sub>12,15,19,18,10</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 7.7<br><sub>10,4,5,6,9</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>1,4,4,2,6</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 1.2<br><sub>0,3,1,3,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.6 | 2.8 | 29.2 |
| Anthony Davis (WAS) | 99% | 37.2<br><sub>32,33,38,-,35</sub> | 24.9<br><sub>12,25,31,-,23</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 12.4<br><sub>11,13,19,-,9</sub> | 10.5<br><sub>o 57% · u 43%</sub> | 3.4<br><sub>2,1,3,-,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.6<br><sub>0,0,1,-,0</sub> | 0.5<br><sub>o 43% · u 57%</sub> | 1.2 | 2.0 | 2.4 | 40.8 |
| Trae Young (WAS) | 99% | 36.9<br><sub>34,31,36,33,37</sub> | 19.8<br><sub>16,17,17,13,21</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>1,3,2,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 9.6<br><sub>4,6,12,10,9</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>2,2,0,2,5</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.2 | 3.5 | 32.2 |
| Kyshawn George (WAS) | 99% | 35.6<br><sub>33,31,29,34,33</sub> | 17.1<br><sub>12,5,9,18,18</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>7,9,2,6,3</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>5,4,1,6,1</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.2<br><sub>2,0,0,2,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.1 | 1.2 | 2.9 | 26.5 |
| Alex Sarr (WAS) | 99% | 28.3<br><sub>27,31,18,29,28</sub> | 11.6<br><sub>13,17,5,18,11</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 6.6<br><sub>4,4,8,5,9</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>4,2,1,2,2</sub> |  | 1.4<br><sub>1,3,0,3,2</sub> | 0.5<br><sub>o 68% · u 32%</sub> | 0.8 | 1.8 | 1.3 | 20.0 |
| Bilal Coulibaly (WAS) | 99% | 24.1<br><sub>22,12,24,20,17</sub> | 7.2<br><sub>7,0,6,6,2</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 3.5<br><sub>2,1,3,4,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.3<br><sub>0,1,1,0,1</sub> |  | 0.7<br><sub>1,0,0,0,0</sub> |  | 1.0 | 0.6 | 1.0 | 11.9 |
| Khris Middleton (WAS) | 96% | 15.9<br><sub>21,5,13,16,13</sub> | 4.8<br><sub>2,1,3,5,2</sub> |  | 2.2<br><sub>6,0,0,0,3</sub> |  | 1.3<br><sub>3,0,1,2,0</sub> |  | 0.5<br><sub>0,0,1,1,0</sub> |  | 0.6 | 0.1 | 1.1 | 8.3 |
| Bub Carrington (WAS) | 67% | 15.7<br><sub>-,17,14,6,15</sub> | 5.4<br><sub>-,5,9,3,8</sub> |  | 1.7<br><sub>-,0,4,1,2</sub> |  | 1.7<br><sub>-,0,1,1,0</sub> |  | 0.8<br><sub>-,1,3,1,2</sub> |  | 0.4 | 0.1 | 1.1 | 8.8 |
| Deandre Ayton (WAS) | 52% | 14.1<br><sub>-,-,-,20,-</sub> | 4.4<br><sub>-,-,-,8,-</sub> |  | 4.5<br><sub>-,-,-,11,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.6 | 0.6 | 9.4 |
| Anthony Gill (WAS) | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 4.9 |
| Tre Mann (WAS) | 52% | 7.6<br><sub>-,3,-,-,3</sub> | 2.6<br><sub>-,0,-,-,3</sub> |  | 1.0<br><sub>-,1,-,-,0</sub> |  | 0.7<br><sub>-,1,-,-,0</sub> |  | 0.2<br><sub>-,0,-,-,1</sub> |  | 0.3 | 0.1 | 0.5 | 4.3 |
| John Ukomadu (WAS) | 47% | 7.3<br><sub>-,3,-,-,-</sub> | 2.2<br><sub>-,1,-,-,-</sub> |  | 1.9<br><sub>-,1,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.6 |
| Felix Okpara (WAS) | 52% | 6.9<br><sub>-,3,-,-,-</sub> | 3.0<br><sub>-,4,-,-,-</sub> |  | 1.7<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.1 | 0.2 | 0.4 | 5.2 |

</details>

<details><summary>if Will Riley plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett (TOR) | 99% | 35.6<br><sub>29,-,33,39,36</sub> | 25.5<br><sub>16,-,17,19,16</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 6.4<br><sub>2,-,4,8,9</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>5,-,2,6,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>2,-,2,0,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.4 | 2.8 | 36.7 |
| Immanuel Quickley (TOR) | 98% | 33.6<br><sub>33,32,28,38,29</sub> | 20.0<br><sub>12,17,9,30,18</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>5,5,5,1,1</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 7.9<br><sub>11,2,6,6,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>1,0,1,4,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.1 | 1.9 | 32.1 |
| Ja'Kobe Walter (TOR) | 99% | 33.4<br><sub>36,30,32,34,32</sub> | 13.6<br><sub>21,2,12,16,17</sub> |  | 4.3<br><sub>6,3,2,8,3</sub> |  | 2.5<br><sub>1,2,4,3,2</sub> |  | 2.2<br><sub>3,0,3,3,3</sub> |  | 1.4 | 0.2 | 1.0 | 20.4 |
| Allen Graves (TOR) | 99% | 29.7<br><sub>13,15,32,27,30</sub> | 9.6<br><sub>0,7,4,12,4</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 6.2<br><sub>3,2,7,9,6</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.3<br><sub>0,0,0,1,1</sub> |  | 1.1<br><sub>0,1,0,1,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.1 | 0.4 | 1.0 | 17.1 |
| Collin Murray-Boyles (TOR) | 86% | 29.6<br><sub>-,-,-,28,31</sub> | 14.3<br><sub>-,-,-,17,20</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 6.8<br><sub>-,-,-,7,8</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>-,-,-,6,6</sub> |  | 0.6<br><sub>-,-,-,1,0</sub> |  | 1.7 | 1.6 | 1.9 | 24.1 |
| Jamal Shead (TOR) | 99% | 26.8<br><sub>20,18,20,31,27</sub> | 9.7<br><sub>9,3,3,4,11</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>1,0,3,1,0</sub> |  | 6.7<br><sub>3,0,8,8,5</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 1.0<br><sub>1,1,0,0,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.1 | 0.2 | 1.6 | 18.5 |
| Jamison Battle (TOR) | 67% | 25.7<br><sub>17,30,-,-,22</sub> | 12.0<br><sub>7,15,-,-,10</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>4,11,-,-,6</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>1,2,-,-,1</sub> |  | 2.3<br><sub>1,2,-,-,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.6 | 0.1 | 0.8 | 17.5 |
| Alijah Martin (TOR) | 93% | 17.5<br><sub>17,16,16,17,15</sub> | 6.7<br><sub>5,3,3,9,6</sub> |  | 2.8<br><sub>4,3,4,3,5</sub> |  | 1.2<br><sub>1,1,0,1,1</sub> |  | 0.6<br><sub>1,1,0,1,1</sub> |  | 0.7 | 0.2 | 0.9 | 10.8 |
| Malachi Smith (TOR) | 80% | 14.5<br><sub>-,15,13,8,6</sub> | 4.7<br><sub>-,8,6,0,0</sub> |  | 2.1<br><sub>-,2,1,1,0</sub> |  | 1.6<br><sub>-,1,0,0,0</sub> |  | 0.4<br><sub>-,2,1,0,0</sub> |  | 0.6 | 0.2 | 0.5 | 8.4 |
| Nate Bittle (TOR) | 64% | 12.9<br><sub>7,11,7,-,12</sub> | 5.3<br><sub>2,3,0,-,6</sub> |  | 2.8<br><sub>1,0,3,-,4</sub> |  | 0.7<br><sub>0,1,1,-,1</sub> |  | 0.6<br><sub>0,1,0,-,0</sub> |  | 0.4 | 0.7 | 0.6 | 8.9 |
| Kyle Anderson (TOR) | 52% | 11.3<br><sub>-,5,2,3,-</sub> | 3.3<br><sub>-,2,0,0,-</sub> |  | 2.1<br><sub>-,1,1,0,-</sub> |  | 1.9<br><sub>-,1,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.5 | 0.4 | 0.5 | 7.2 |
| Tyreke Key (TOR) | 35% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| AJ Dybantsa (WAS) | 99% | 37.0<br><sub>35,34,32,36,37</sub> | 17.3<br><sub>12,15,19,18,10</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 7.7<br><sub>10,4,5,6,9</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>1,4,4,2,6</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 1.2<br><sub>0,3,1,3,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.6 | 2.8 | 28.5 |
| Anthony Davis (WAS) | 99% | 36.9<br><sub>32,33,38,-,35</sub> | 24.7<br><sub>12,25,31,-,23</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 12.4<br><sub>11,13,19,-,9</sub> | 10.5<br><sub>o 57% · u 43%</sub> | 3.3<br><sub>2,1,3,-,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.6<br><sub>0,0,1,-,0</sub> | 0.5<br><sub>o 43% · u 57%</sub> | 1.2 | 2.0 | 2.3 | 40.4 |
| Trae Young (WAS) | 99% | 36.0<br><sub>34,31,36,33,37</sub> | 18.8<br><sub>16,17,17,13,21</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>1,3,2,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 9.7<br><sub>4,6,12,10,9</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>2,2,0,2,5</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.2 | 3.4 | 31.2 |
| Kyshawn George (WAS) | 99% | 35.0<br><sub>33,31,29,34,33</sub> | 16.4<br><sub>12,5,9,18,18</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>7,9,2,6,3</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 4.2<br><sub>5,4,1,6,1</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.2<br><sub>2,0,0,2,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.1 | 1.2 | 2.8 | 25.7 |
| Alex Sarr (WAS) | 99% | 27.1<br><sub>27,31,18,29,28</sub> | 11.1<br><sub>13,17,5,18,11</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 6.3<br><sub>4,4,8,5,9</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>4,2,1,2,2</sub> |  | 1.3<br><sub>1,3,0,3,2</sub> | 0.5<br><sub>o 68% · u 32%</sub> | 0.7 | 1.8 | 1.2 | 19.2 |
| Bilal Coulibaly (WAS) | 99% | 21.3<br><sub>22,12,24,20,17</sub> | 6.2<br><sub>7,0,6,6,2</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>2,1,3,4,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.1<br><sub>0,1,1,0,1</sub> |  | 0.6<br><sub>1,0,0,0,0</sub> |  | 0.8 | 0.6 | 0.9 | 10.4 |
| Will Riley (WAS) | 100% | 20.1<br><sub>20,18,28,28,22</sub> | 7.4<br><sub>6,5,15,10,4</sub> | 7.5 · – | 2.2<br><sub>1,1,1,2,1</sub> |  | 1.1<br><sub>0,2,0,1,0</sub> |  | 0.8<br><sub>2,1,1,2,0</sub> |  | 0.6 | 0.1 | 0.9 | 10.7 |
| Khris Middleton (WAS) | 96% | 14.3<br><sub>21,5,13,16,13</sub> | 4.3<br><sub>2,1,3,5,2</sub> |  | 2.0<br><sub>6,0,0,0,3</sub> |  | 1.2<br><sub>3,0,1,2,0</sub> |  | 0.4<br><sub>0,0,1,1,0</sub> |  | 0.5 | 0.1 | 0.9 | 7.5 |
| Bub Carrington (WAS) | 67% | 13.3<br><sub>-,17,14,6,15</sub> | 4.5<br><sub>-,5,9,3,8</sub> |  | 1.4<br><sub>-,0,4,1,2</sub> |  | 1.5<br><sub>-,0,1,1,0</sub> |  | 0.6<br><sub>-,1,3,1,2</sub> |  | 0.3 | 0.1 | 0.9 | 7.5 |
| Deandre Ayton (WAS) | 52% | 11.5<br><sub>-,-,-,20,-</sub> | 3.6<br><sub>-,-,-,8,-</sub> |  | 3.7<br><sub>-,-,-,11,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.5 | 0.5 | 7.7 |
| Anthony Gill (WAS) | 23% | 7.2<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.2 |
| Tre Mann (WAS) | 52% | 6.4<br><sub>-,3,-,-,3</sub> | 2.3<br><sub>-,0,-,-,3</sub> |  | 0.9<br><sub>-,1,-,-,0</sub> |  | 0.6<br><sub>-,1,-,-,0</sub> |  | 0.2<br><sub>-,0,-,-,1</sub> |  | 0.3 | 0.1 | 0.4 | 3.9 |
| John Ukomadu (WAS) | 47% | 6.2<br><sub>-,3,-,-,-</sub> | 2.2<br><sub>-,1,-,-,-</sub> |  | 1.6<br><sub>-,1,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.2 |
| Felix Okpara (WAS) | 52% | 6.1<br><sub>-,3,-,-,-</sub> | 2.8<br><sub>-,4,-,-,-</sub> |  | 1.5<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 4.8 |

</details>


### DET @ OKC
Out: Alex Caruso (OKC), Chet Holmgren (OKC), Ajay Mitchell (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Cade Cunningham (DET), Jalen Duren (DET), Taurean Prince (DET)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Duncan Robinson 3PM under 2.5 | DET @ OKC | draftkings | 2.30 | 2.28 | 1.83 | 54.8% | 40.6% | 43.8% | +0.8% | +26.0% | 0.2% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.5–110.9 | DET 49% | 2.05 / 1.95 | OKC +0.5 | 221.5 | OKC -2.5 covers 45%; o218.5 56% |
| Expected (weighted by chance each plays) | 110.3–111.4 | DET 47% | 2.12 / 1.89 | OKC -1.5 | 221.5 | OKC -2.5 covers 47%; o218.5 57% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaylin Williams (OKC) | Questionable | 55% | 16.8 | 4.6 | 4.4 | 1.5 | 0.6 | 0.5 | 0.4 | 0.7 | 10.5 | small |

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 30.8<br><sub>33,35,31,36,31</sub> | 15.3<br><sub>23,21,14,15,23</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>2,2,5,1,1</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 4.2<br><sub>4,3,5,5,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>5,5,2,3,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.2 | 2.2 | 22.7 |
| Duncan Robinson | 99% | 29.4<br><sub>32,32,30,29,34</sub> | 14.3<br><sub>18,10,17,11,15</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>3,3,3,1,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>2,2,4,2,6</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.5<br><sub>3,1,3,3,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 0.8 | 0.2 | 1.1 | 19.2 |
| Ausar Thompson | 99% | 29.3<br><sub>30,32,28,31,30</sub> | 11.6<br><sub>9,12,12,18,12</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 7.8<br><sub>8,9,11,13,8</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 4.7<br><sub>2,6,5,4,7</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.5 | 1.0 | 2.1 | 24.2 |
| Isaiah Joe | 98% | 27.1<br><sub>32,35,-,31,27</sub> | 13.1<br><sub>5,15,-,13,6</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>3,4,-,0,4</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 2.5<br><sub>4,7,-,3,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>1,3,-,3,0</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.2 | 1.1 | 18.4 |
| John Collins | 99% | 26.3<br><sub>33,18,30,30,30</sub> | 13.7<br><sub>19,8,15,13,16</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>9,1,5,13,10</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>2,2,2,3,4</sub> |  | 1.6<br><sub>2,0,3,1,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.7 | 1.7 | 20.8 |
| Kevin Huerter | 99% | 26.3<br><sub>25,19,22,34,29</sub> | 10.7<br><sub>10,8,10,17,15</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 3.1<br><sub>1,1,3,2,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 3.0<br><sub>2,3,3,6,6</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>2,0,1,3,3</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.5 | 1.5 | 16.9 |
| Paul Reed | 88% | 20.0<br><sub>-,-,-,-,18</sub> | 9.6<br><sub>-,-,-,-,4</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 5.8<br><sub>-,-,-,-,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>-,-,-,-,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.3<br><sub>-,-,-,-,0</sub> |  | 1.0 | 0.8 | 1.2 | 16.9 |
| Ronald Holland II | 99% | 16.9<br><sub>19,16,21,16,18</sub> | 7.4<br><sub>5,9,11,11,7</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>5,3,3,2,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>2,0,2,3,2</sub> |  | 0.6<br><sub>0,0,1,1,1</sub> | 0.5<br><sub>o 45% · u 55%</sub> | 0.7 | 0.3 | 1.0 | 12.4 |
| Javonte Green | 99% | 11.9<br><sub>-,-,-,-,7</sub> | 4.6<br><sub>-,-,-,-,3</sub> |  | 1.9<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.2 | 0.3 | 6.9 |
| Ebuka Okorie | 86% | 11.7<br><sub>15,15,19,12,16</sub> | 5.6<br><sub>13,10,4,8,14</sub> |  | 0.8<br><sub>1,0,0,1,0</sub> |  | 1.0<br><sub>1,0,2,2,1</sub> |  | 0.4<br><sub>0,0,0,1,2</sub> |  | 0.5 | 0.1 | 0.8 | 7.4 |
| Tolu Smith | 66% | 10.9<br><sub>21,25,16,18,-</sub> | 3.9<br><sub>6,4,0,9,-</sub> |  | 3.7<br><sub>8,9,6,5,-</sub> |  | 0.6<br><sub>4,3,1,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.2 | 0.5 | 0.6 | 8.2 |
| Elijah Harkless | 48% | 7.5<br><sub>-,-,2,-,-</sub> | 2.8<br><sub>-,-,0,-,-</sub> |  | 1.0<br><sub>-,-,0,-,-</sub> |  | 1.6<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.3 |
| Chaz Lanier | 63% | 6.8<br><sub>-,10,23,3,-</sub> | 2.7<br><sub>-,5,14,3,-</sub> |  | 0.5<br><sub>-,0,1,0,-</sub> |  | 0.4<br><sub>-,0,3,0,-</sub> |  | 0.3<br><sub>-,1,4,1,-</sub> |  | 0.2 | 0.0 | 0.1 | 3.6 |

</details>

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 37.3<br><sub>33,36,30,35,38</sub> | 33.4<br><sub>25,32,27,20,34</sub> | 32.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>9,1,5,2,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 6.8<br><sub>2,4,5,4,6</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>3,0,2,2,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.4 | 0.9 | 3.0 | 44.8 |
| Jared McCain | 99% | 32.8<br><sub>34,30,29,31,30</sub> | 18.3<br><sub>20,17,16,23,25</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>1,2,1,1,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.1<br><sub>1,3,1,5,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.7<br><sub>2,4,2,4,5</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.2 | 1.6 | 23.5 |
| Kenrich Williams | 99% | 30.5<br><sub>24,25,29,30,28</sub> | 11.3<br><sub>8,6,6,12,14</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 5.4<br><sub>5,6,3,4,2</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>1,2,3,3,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>2,1,0,1,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.3 | 1.1 | 18.9 |
| Isaiah Hartenstein | 72% | 29.8<br><sub>29,-,-,30,30</sub> | 9.5<br><sub>10,-,-,11,10</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 11.6<br><sub>12,-,-,5,16</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>2,-,-,4,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 0.1<br><sub>0,-,-,1,0</sub> |  | 1.0 | 0.9 | 1.9 | 24.8 |
| Aday Mara | 86% | 28.1<br><sub>25,33,31,26,25</sub> | 12.4<br><sub>10,17,21,6,12</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 9.2<br><sub>12,12,8,4,7</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,4,2,1,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.9 | 1.8 | 23.7 |
| Bennett Stirtz | 99% | 28.1<br><sub>23,24,24,26,29</sub> | 11.3<br><sub>20,11,6,7,13</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 2.8<br><sub>3,3,3,3,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.2<br><sub>1,1,4,0,5</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 2.0<br><sub>3,3,2,1,3</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.2 | 1.0 | 16.3 |
| Nique Clifford | 88% | 21.0<br><sub>8,3,23,8,24</sub> | 6.6<br><sub>0,0,11,0,9</sub> |  | 3.4<br><sub>1,0,7,2,3</sub> |  | 1.3<br><sub>0,0,1,0,0</sub> |  | 0.6<br><sub>0,0,1,0,1</sub> |  | 0.8 | 0.2 | 1.0 | 11.3 |
| Nikola Topic | 88% | 18.2<br><sub>1,9,14,22,18</sub> | 5.8<br><sub>0,4,6,15,3</sub> | 6.5 · –<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>0,1,3,2,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.9<br><sub>1,0,2,1,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.4<br><sub>0,0,0,1,0</sub> |  | 0.7 | 0.1 | 1.9 | 10.8 |
| Micah Peavy | 98% | 16.7<br><sub>1,-,-,-,-</sub> | 4.0<br><sub>0,-,-,-,-</sub> |  | 3.3<br><sub>0,-,-,-,-</sub> |  | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.6 | 0.3 | 0.5 | 7.9 |
| Josh Dix | 67% | 16.4<br><sub>-,-,3,-,14</sub> | 3.7<br><sub>-,-,0,-,0</sub> |  | 1.9<br><sub>-,-,0,-,1</sub> |  | 0.9<br><sub>-,-,0,-,0</sub> |  | 0.4<br><sub>-,-,0,-,0</sub> |  | 0.5 | 0.2 | 0.5 | 6.5 |
| Brooks Barnhizer | 67% | 9.8<br><sub>1,-,3,1,6</sub> | 2.5<br><sub>0,-,0,0,0</sub> |  | 2.3<br><sub>1,-,1,0,3</sub> |  | 0.6<br><sub>0,-,0,0,1</sub> |  | 0.1<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.2 | 0.4 | 5.5 |

</details>


### DAL @ GSW
Out: Jimmy Butler III (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW), Sergio de Larrea (DAL), Kyrie Irving (DAL), Dereck Lively II (DAL), P.J. Washington (DAL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniel Gafford PA over 12.5 (13+) | DAL @ GSW | draftkings | 1.97 | 1.97 | 1.62 | 61.7% | 47.6% | 50.8% | +0.2% | +21.6% | 0.0% |
| Daniel Gafford PRA over 19.5 (20+) | DAL @ GSW | draftkings | 1.96 | 1.96 | 1.60 | 62.5% | 47.6% | 51.0% | +0.1% | +22.6% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.4–112.2 | DAL 50% | 1.98 / 2.02 | GSW +0.5 | 224.5 | GSW -3.5 covers 40%; o227.5 44% |
| Expected (weighted by chance each plays) | 111.9–114.7 | DAL 43% | 2.33 / 1.75 | GSW -2.5 | 226.5 | GSW -3.5 covers 48%; o227.5 48% |
| if Stephen Curry plays | 111.5–115.5 | DAL 39% | 2.57 / 1.64 | GSW -4.5 | 227.5 | GSW -3.5 covers 52%; o227.5 49% |
| if Draymond Green plays | 111.5–113.1 | DAL 45% | 2.21 / 1.82 | GSW -2.5 | 224.5 | GSW -3.5 covers 45%; o227.5 44% |
| if Naji Marshall plays | 113.8–111.0 | DAL 58% | 1.73 / 2.37 | GSW +3.5 | 224.5 | GSW -3.5 covers 34%; o227.5 44% |
| if De'Anthony Melton plays | 111.3–113.4 | DAL 44% | 2.27 / 1.79 | GSW -2.5 | 224.5 | GSW -3.5 covers 47%; o227.5 44% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephen Curry (GSW) | Questionable | 55% | 33.4 | 27.0 | 4.2 | 6.1 | 4.9 | 1.1 | 0.4 | 3.0 | 37.3 | full tables below |
| Draymond Green (GSW) | Questionable | 55% | 27.3 | 6.4 | 5.1 | 6.2 | 0.8 | 1.0 | 0.8 | 2.7 | 17.7 | full tables below |
| Naji Marshall (DAL) | Questionable | 55% | 26.1 | 12.8 | 3.5 | 3.1 | 1.0 | 1.4 | 0.1 | 1.8 | 19.3 | full tables below |
| De'Anthony Melton (GSW) | Questionable | 55% | 26.5 | 12.6 | 4.1 | 4.2 | 2.1 | 1.7 | 0.5 | 2.2 | 20.9 | full tables below |

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg | 99% | 37.6<br><sub>37,38,41,39,33</sub> | 29.3<br><sub>25,35,35,19,48</sub> | 28.5 · –<br><sub>o 49% · u 51%</sub> | 7.2<br><sub>8,7,7,13,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 9.0<br><sub>10,11,13,13,8</sub> | 8.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>0,2,1,1,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.9 | 1.0 | 4.4 | 45.5 |
| Zaccharie Risacher | 99% | 32.0<br><sub>15,28,26,22,33</sub> | 13.2<br><sub>3,18,13,12,15</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 5.2<br><sub>1,2,3,3,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>1,0,1,1,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.4<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.7 | 1.3 | 20.2 |
| Morez Johnson Jr. | 99% | 30.0<br><sub>18,22,30,8,35</sub> | 11.8<br><sub>9,2,12,3,14</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>2,8,9,2,9</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>2,1,1,1,5</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 0.5<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.5 | 1.9 | 21.2 |
| Caleb Martin | 99% | 30.0<br><sub>16,28,36,24,28</sub> | 9.2<br><sub>7,4,11,2,7</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>3,2,4,3,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 3.6<br><sub>2,4,2,3,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.2<br><sub>1,0,2,0,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.4 | 0.3 | 1.3 | 17.1 |
| Daniel Gafford | 99% | 27.6<br><sub>31,29,30,27,20</sub> | 13.3<br><sub>22,16,9,18,7</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 7.5<br><sub>9,11,7,8,5</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>1,1,3,0,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.5<br><sub>2,1,0,0,1</sub> |  | 1.0 | 1.3 | 1.6 | 22.9 |
| Santi Aldama | 99% | 27.4<br><sub>21,15,15,39,25</sub> | 13.0<br><sub>10,3,10,23,7</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>3,1,1,9,8</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>1,3,0,5,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.6<br><sub>2,0,1,3,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.4 | 1.5 | 21.4 |
| Walter Clayton Jr. | 98% | 22.7<br><sub>4,21,9,15,19</sub> | 10.0<br><sub>8,16,5,11,14</sub> |  | 2.6<br><sub>0,2,0,1,0</sub> |  | 3.6<br><sub>0,1,2,4,2</sub> |  | 1.5<br><sub>2,2,1,3,2</sub> |  | 0.8 | 0.2 | 1.7 | 16.1 |
| Max Christie | 99% | 20.8<br><sub>14,12,4,12,12</sub> | 8.4<br><sub>3,6,0,3,3</sub> |  | 2.4<br><sub>1,1,1,1,2</sub> |  | 1.2<br><sub>1,0,0,0,0</sub> |  | 1.4<br><sub>1,2,0,1,0</sub> |  | 0.6 | 0.3 | 0.8 | 12.1 |
| Marcus Sasser | 63% | 14.9<br><sub>-,1,-,9,2</sub> | 5.6<br><sub>-,0,-,0,0</sub> |  | 1.2<br><sub>-,0,-,0,0</sub> |  | 1.9<br><sub>-,0,-,0,0</sub> |  | 0.8<br><sub>-,0,-,0,0</sub> |  | 0.5 | 0.1 | 0.8 | 8.7 |
| Moussa Cisse | 64% | 12.1<br><sub>2,1,-,19,10</sub> | 3.6<br><sub>0,2,-,2,3</sub> |  | 4.6<br><sub>1,0,-,9,6</sub> |  | 0.3<br><sub>0,0,-,0,1</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.7 | 0.6 | 8.5 |
| Tobi Lawal | 28% | 10.0<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 6.1 |
| Tarik Biberovic | 8% | 8.6 | 3.5 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.3 | 0.2 | 0.4 | 5.9 |

</details>

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 99% | 35.4<br><sub>37,30,31,37,34</sub> | 20.2<br><sub>24,4,26,14,15</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 5.8<br><sub>6,6,4,6,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 6.0<br><sub>6,5,4,4,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>4,1,2,2,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.3 | 2.9 | 32.0 |
| Yaxel Lendeborg | 99% | 34.0<br><sub>36,33,29,29,34</sub> | 20.6<br><sub>27,12,15,6,26</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 7.5<br><sub>7,8,5,2,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 5.8<br><sub>9,3,4,6,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>3,2,1,0,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.8 | 3.5 | 33.8 |
| Gui Santos | 98% | 28.9<br><sub>25,22,25,27,24</sub> | 13.2<br><sub>6,6,16,12,2</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>1,2,2,4,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>4,3,2,2,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>0,0,2,0,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.5 | 2.2 | 22.3 |
| Will Richard | 80% | 27.1<br><sub>-,-,21,13,16</sub> | 8.8<br><sub>-,-,6,12,3</sub> |  | 3.7<br><sub>-,-,3,1,6</sub> |  | 2.0<br><sub>-,-,0,1,0</sub> |  | 1.2<br><sub>-,-,0,4,1</sub> |  | 1.2 | 0.3 | 1.2 | 14.5 |
| Charles Bassey | 99% | 27.0<br><sub>24,15,19,24,29</sub> | 12.8<br><sub>12,5,4,8,13</sub> |  | 10.0<br><sub>7,2,6,4,13</sub> |  | 2.1<br><sub>3,1,2,4,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.4 | 2.1 | 24.9 |
| Brandon Williams | 98% | 26.5<br><sub>13,15,17,18,19</sub> | 16.9<br><sub>2,22,11,12,11</sub> |  | 3.5<br><sub>0,1,3,0,3</sub> |  | 4.1<br><sub>0,0,1,2,2</sub> |  | 1.2<br><sub>0,3,1,0,0</sub> |  | 0.9 | 0.4 | 2.4 | 24.5 |
| Georges Niang | 99% | 25.3<br><sub>18,16,14,14,17</sub> | 10.4<br><sub>6,7,2,2,2</sub> |  | 3.4<br><sub>2,1,3,1,1</sub> |  | 2.1<br><sub>0,2,0,3,3</sub> |  | 1.7<br><sub>2,1,0,0,0</sub> |  | 0.5 | 0.2 | 1.4 | 15.8 |
| Gary Payton II | 54% | 24.5<br><sub>10,14,17,24,19</sub> | 10.0<br><sub>0,4,4,18,11</sub> |  | 4.6<br><sub>4,1,4,3,7</sub> |  | 2.4<br><sub>2,3,1,3,5</sub> |  | 0.9<br><sub>0,0,0,2,1</sub> |  | 1.3 | 0.4 | 1.2 | 17.1 |
| Al Horford | 54% | 23.2<br><sub>21,5,15,22,18</sub> | 7.1<br><sub>5,0,5,9,2</sub> |  | 5.1<br><sub>4,0,0,6,3</sub> |  | 2.9<br><sub>2,0,1,4,1</sub> |  | 1.1<br><sub>1,0,1,3,0</sub> |  | 0.5 | 1.2 | 0.8 | 15.1 |
| LJ Cryer | 48% | 20.1<br><sub>-,-,15,-,-</sub> | 10.0<br><sub>-,-,10,-,-</sub> |  | 1.7<br><sub>-,-,4,-,-</sub> |  | 2.0<br><sub>-,-,0,-,-</sub> |  | 1.9<br><sub>-,-,2,-,-</sub> |  | 0.5 | 0.1 | 1.1 | 13.8 |
| Graham Ike | 58% | 15.9<br><sub>2,-,6,-,-</sub> | 6.5<br><sub>0,-,1,-,-</sub> |  | 3.7<br><sub>0,-,1,-,-</sub> |  | 1.9<br><sub>0,-,2,-,-</sub> |  | 0.5<br><sub>0,-,0,-,-</sub> |  | 0.5 | 0.7 | 1.0 | 12.0 |
| Malevy Leons | 38% | 15.5<br><sub>-,-,7,-,-</sub> | 4.5<br><sub>-,-,6,-,-</sub> |  | 3.0<br><sub>-,-,0,-,-</sub> |  | 1.2<br><sub>-,-,1,-,-</sub> |  | 0.3<br><sub>-,-,1,-,-</sub> |  | 0.7 | 0.6 | 0.8 | 8.7 |

</details>

<details><summary>if De'Anthony Melton plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 99% | 37.5<br><sub>37,38,41,39,33</sub> | 29.0<br><sub>25,35,35,19,48</sub> | 28.5 · –<br><sub>o 49% · u 51%</sub> | 7.2<br><sub>8,7,7,13,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 9.0<br><sub>10,11,13,13,8</sub> | 8.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>0,2,1,1,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.9 | 1.0 | 4.4 | 45.2 |
| Zaccharie Risacher (DAL) | 99% | 32.0<br><sub>15,28,26,22,33</sub> | 13.2<br><sub>3,18,13,12,15</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 5.3<br><sub>1,2,3,3,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>1,0,1,1,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.4<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.7 | 1.3 | 20.2 |
| Morez Johnson Jr. (DAL) | 99% | 30.0<br><sub>18,22,30,8,35</sub> | 11.8<br><sub>9,2,12,3,14</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>2,8,9,2,9</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>2,1,1,1,5</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 0.5<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.5 | 1.9 | 21.2 |
| Caleb Martin (DAL) | 99% | 30.0<br><sub>16,28,36,24,28</sub> | 9.1<br><sub>7,4,11,2,7</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>3,2,4,3,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 3.7<br><sub>2,4,2,3,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.2<br><sub>1,0,2,0,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.4 | 0.3 | 1.3 | 17.0 |
| Santi Aldama (DAL) | 99% | 27.5<br><sub>21,15,15,39,25</sub> | 12.8<br><sub>10,3,10,23,7</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>3,1,1,9,8</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.6<br><sub>1,3,0,5,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.6<br><sub>2,0,1,3,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.4 | 1.5 | 21.3 |
| Daniel Gafford (DAL) | 99% | 27.5<br><sub>31,29,30,27,20</sub> | 13.1<br><sub>22,16,9,18,7</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 7.5<br><sub>9,11,7,8,5</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>1,1,3,0,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.5<br><sub>2,1,0,0,1</sub> |  | 1.0 | 1.3 | 1.6 | 22.8 |
| Walter Clayton Jr. (DAL) | 98% | 22.7<br><sub>4,21,9,15,19</sub> | 9.9<br><sub>8,16,5,11,14</sub> |  | 2.6<br><sub>0,2,0,1,0</sub> |  | 3.6<br><sub>0,1,2,4,2</sub> |  | 1.4<br><sub>2,2,1,3,2</sub> |  | 0.8 | 0.2 | 1.7 | 16.0 |
| Max Christie (DAL) | 99% | 20.7<br><sub>14,12,4,12,12</sub> | 8.3<br><sub>3,6,0,3,3</sub> |  | 2.4<br><sub>1,1,1,1,2</sub> |  | 1.2<br><sub>1,0,0,0,0</sub> |  | 1.4<br><sub>1,2,0,1,0</sub> |  | 0.6 | 0.3 | 0.8 | 12.0 |
| Marcus Sasser (DAL) | 63% | 14.7<br><sub>-,1,-,9,2</sub> | 5.5<br><sub>-,0,-,0,0</sub> |  | 1.2<br><sub>-,0,-,0,0</sub> |  | 1.9<br><sub>-,0,-,0,0</sub> |  | 0.8<br><sub>-,0,-,0,0</sub> |  | 0.5 | 0.1 | 0.8 | 8.6 |
| Moussa Cisse (DAL) | 64% | 12.0<br><sub>2,1,-,19,10</sub> | 3.5<br><sub>0,2,-,2,3</sub> |  | 4.5<br><sub>1,0,-,9,6</sub> |  | 0.3<br><sub>0,0,-,0,1</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.7 | 0.6 | 8.4 |
| Tobi Lawal (DAL) | 28% | 9.9<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 6.0 |
| Tarik Biberovic (DAL) | 8% | 8.6 | 3.8 |  | 1.5 |  | 0.8 |  | 0.2 |  | 0.3 | 0.2 | 0.4 | 6.1 |
| Brandin Podziemski (GSW) | 99% | 35.4<br><sub>37,30,31,37,34</sub> | 18.8<br><sub>24,4,26,14,15</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 5.6<br><sub>6,6,4,6,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>6,5,4,4,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>4,1,2,2,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.2 | 2.5 | 29.6 |
| Yaxel Lendeborg (GSW) | 99% | 34.1<br><sub>36,33,29,29,34</sub> | 20.2<br><sub>27,12,15,6,26</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 7.3<br><sub>7,8,5,2,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 5.1<br><sub>9,3,4,6,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>3,2,1,0,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.8 | 3.3 | 32.5 |
| Gui Santos (GSW) | 98% | 27.8<br><sub>25,22,25,27,24</sub> | 11.6<br><sub>6,6,16,12,2</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 4.8<br><sub>1,2,2,4,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>4,3,2,2,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>0,0,2,0,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.4 | 1.8 | 20.0 |
| Charles Bassey (GSW) | 99% | 26.5<br><sub>24,15,19,24,29</sub> | 11.7<br><sub>12,5,4,8,13</sub> |  | 9.5<br><sub>7,2,6,4,13</sub> |  | 1.9<br><sub>3,1,2,4,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.4 | 1.7 | 23.2 |
| De'Anthony Melton (GSW) | 100% | 26.5<br><sub>24,25,-,-,-</sub> | 12.6<br><sub>10,19,-,-,-</sub> |  | 4.1<br><sub>3,2,-,-,-</sub> |  | 4.2<br><sub>3,2,-,-,-</sub> |  | 2.1<br><sub>2,5,-,-,-</sub> |  | 1.7 | 0.5 | 2.2 | 20.9 |
| Brandon Williams (GSW) | 98% | 23.8<br><sub>13,15,17,18,19</sub> | 15.0<br><sub>2,22,11,12,11</sub> |  | 3.0<br><sub>0,1,3,0,3</sub> |  | 3.6<br><sub>0,0,1,2,2</sub> |  | 1.1<br><sub>0,3,1,0,0</sub> |  | 0.8 | 0.4 | 1.9 | 21.6 |
| Will Richard (GSW) | 80% | 22.5<br><sub>-,-,21,13,16</sub> | 6.4<br><sub>-,-,6,12,3</sub> |  | 3.1<br><sub>-,-,3,1,6</sub> |  | 1.4<br><sub>-,-,0,1,0</sub> |  | 0.9<br><sub>-,-,0,4,1</sub> |  | 1.0 | 0.2 | 0.8 | 10.9 |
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
| Cooper Flagg (DAL) | 99% | 37.4<br><sub>37,38,41,39,33</sub> | 28.7<br><sub>25,35,35,19,48</sub> | 28.5 · –<br><sub>o 49% · u 51%</sub> | 7.2<br><sub>8,7,7,13,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 8.9<br><sub>10,11,13,13,8</sub> | 8.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>0,2,1,1,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 2.0 | 1.0 | 4.0 | 44.7 |
| Zaccharie Risacher (DAL) | 99% | 29.9<br><sub>15,28,26,22,33</sub> | 11.5<br><sub>3,18,13,12,15</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 4.9<br><sub>1,2,3,3,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>1,0,1,1,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.2<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.7 | 1.1 | 18.0 |
| Caleb Martin (DAL) | 99% | 28.8<br><sub>16,28,36,24,28</sub> | 8.3<br><sub>7,4,11,2,7</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>3,2,4,3,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 3.3<br><sub>2,4,2,3,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.1<br><sub>1,0,2,0,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.4 | 0.3 | 1.1 | 15.7 |
| Daniel Gafford (DAL) | 99% | 27.7<br><sub>31,29,30,27,20</sub> | 13.1<br><sub>22,16,9,18,7</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 7.7<br><sub>9,11,7,8,5</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>1,1,3,0,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.4<br><sub>2,1,0,0,1</sub> |  | 1.1 | 1.3 | 1.4 | 22.8 |
| Morez Johnson Jr. (DAL) | 99% | 26.9<br><sub>18,22,30,8,35</sub> | 10.2<br><sub>9,2,12,3,14</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>2,8,9,2,9</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 2.6<br><sub>2,1,1,1,5</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.4 | 1.7 | 18.5 |
| Naji Marshall (DAL) | 100% | 26.1<br><sub>19,19,29,25,23</sub> | 12.8<br><sub>9,3,24,15,10</sub> | 11.5 · – | 3.5<br><sub>1,3,0,4,5</sub> | 2.5 | 3.1<br><sub>1,2,1,1,2</sub> | 2.5 | 1.0<br><sub>1,0,3,1,0</sub> | 0.5 | 1.4 | 0.1 | 1.8 | 19.3 |
| Santi Aldama (DAL) | 99% | 24.9<br><sub>21,15,15,39,25</sub> | 11.6<br><sub>10,3,10,23,7</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>3,1,1,9,8</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>1,3,0,5,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4<br><sub>2,0,1,3,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.8 | 0.4 | 1.2 | 19.2 |
| Walter Clayton Jr. (DAL) | 98% | 20.0<br><sub>4,21,9,15,19</sub> | 8.6<br><sub>8,16,5,11,14</sub> |  | 2.2<br><sub>0,2,0,1,0</sub> |  | 3.0<br><sub>0,1,2,4,2</sub> |  | 1.2<br><sub>2,2,1,3,2</sub> |  | 0.7 | 0.2 | 1.6 | 13.9 |
| Max Christie (DAL) | 99% | 17.5<br><sub>14,12,4,12,12</sub> | 6.9<br><sub>3,6,0,3,3</sub> |  | 2.0<br><sub>1,1,1,1,2</sub> |  | 1.0<br><sub>1,0,0,0,0</sub> |  | 1.1<br><sub>1,2,0,1,0</sub> |  | 0.5 | 0.3 | 0.7 | 9.9 |
| Marcus Sasser (DAL) | 63% | 12.1<br><sub>-,1,-,9,2</sub> | 4.3<br><sub>-,0,-,0,0</sub> |  | 1.1<br><sub>-,0,-,0,0</sub> |  | 1.4<br><sub>-,0,-,0,0</sub> |  | 0.6<br><sub>-,0,-,0,0</sub> |  | 0.4 | 0.1 | 0.7 | 6.9 |
| Moussa Cisse (DAL) | 64% | 10.9<br><sub>2,1,-,19,10</sub> | 3.2<br><sub>0,2,-,2,3</sub> |  | 4.2<br><sub>1,0,-,9,6</sub> |  | 0.3<br><sub>0,0,-,0,1</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.7 | 0.6 | 7.7 |
| Tarik Biberovic (DAL) | 8% | 8.7 | 3.5 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Tobi Lawal (DAL) | 28% | 7.7<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.9 |
| Brandin Podziemski (GSW) | 99% | 35.4<br><sub>37,30,31,37,34</sub> | 20.1<br><sub>24,4,26,14,15</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 5.8<br><sub>6,6,4,6,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 6.0<br><sub>6,5,4,4,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>4,1,2,2,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.3 | 2.9 | 31.9 |
| Yaxel Lendeborg (GSW) | 99% | 34.0<br><sub>36,33,29,29,34</sub> | 20.5<br><sub>27,12,15,6,26</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 7.5<br><sub>7,8,5,2,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 5.7<br><sub>9,3,4,6,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>3,2,1,0,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.8 | 3.5 | 33.8 |
| Gui Santos (GSW) | 98% | 28.9<br><sub>25,22,25,27,24</sub> | 13.1<br><sub>6,6,16,12,2</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 5.1<br><sub>1,2,2,4,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>4,3,2,2,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>0,0,2,0,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.5 | 2.2 | 22.2 |
| Will Richard (GSW) | 80% | 27.1<br><sub>-,-,21,13,16</sub> | 8.8<br><sub>-,-,6,12,3</sub> |  | 3.8<br><sub>-,-,3,1,6</sub> |  | 2.0<br><sub>-,-,0,1,0</sub> |  | 1.2<br><sub>-,-,0,4,1</sub> |  | 1.2 | 0.3 | 1.2 | 14.5 |
| Charles Bassey (GSW) | 99% | 26.9<br><sub>24,15,19,24,29</sub> | 12.6<br><sub>12,5,4,8,13</sub> |  | 10.0<br><sub>7,2,6,4,13</sub> |  | 2.1<br><sub>3,1,2,4,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.4 | 2.1 | 24.7 |
| Brandon Williams (GSW) | 98% | 26.5<br><sub>13,15,17,18,19</sub> | 16.9<br><sub>2,22,11,12,11</sub> |  | 3.5<br><sub>0,1,3,0,3</sub> |  | 4.1<br><sub>0,0,1,2,2</sub> |  | 1.2<br><sub>0,3,1,0,0</sub> |  | 0.9 | 0.4 | 2.4 | 24.5 |
| Georges Niang (GSW) | 99% | 25.2<br><sub>18,16,14,14,17</sub> | 10.3<br><sub>6,7,2,2,2</sub> |  | 3.4<br><sub>2,1,3,1,1</sub> |  | 2.1<br><sub>0,2,0,3,3</sub> |  | 1.7<br><sub>2,1,0,0,0</sub> |  | 0.5 | 0.2 | 1.4 | 15.8 |
| Gary Payton II (GSW) | 54% | 24.6<br><sub>10,14,17,24,19</sub> | 10.0<br><sub>0,4,4,18,11</sub> |  | 4.6<br><sub>4,1,4,3,7</sub> |  | 2.5<br><sub>2,3,1,3,5</sub> |  | 0.9<br><sub>0,0,0,2,1</sub> |  | 1.3 | 0.4 | 1.2 | 17.0 |
| Al Horford (GSW) | 54% | 23.3<br><sub>21,5,15,22,18</sub> | 7.1<br><sub>5,0,5,9,2</sub> |  | 5.2<br><sub>4,0,0,6,3</sub> |  | 2.9<br><sub>2,0,1,4,1</sub> |  | 1.1<br><sub>1,0,1,3,0</sub> |  | 0.5 | 1.2 | 0.8 | 15.2 |
| LJ Cryer (GSW) | 48% | 20.1<br><sub>-,-,15,-,-</sub> | 10.0<br><sub>-,-,10,-,-</sub> |  | 1.7<br><sub>-,-,4,-,-</sub> |  | 2.0<br><sub>-,-,0,-,-</sub> |  | 1.9<br><sub>-,-,2,-,-</sub> |  | 0.5 | 0.1 | 1.1 | 13.8 |
| Graham Ike (GSW) | 58% | 15.9<br><sub>2,-,6,-,-</sub> | 6.5<br><sub>0,-,1,-,-</sub> |  | 3.7<br><sub>0,-,1,-,-</sub> |  | 1.9<br><sub>0,-,2,-,-</sub> |  | 0.5<br><sub>0,-,0,-,-</sub> |  | 0.5 | 0.7 | 1.0 | 12.0 |
| Malevy Leons (GSW) | 38% | 15.5<br><sub>-,-,7,-,-</sub> | 4.5<br><sub>-,-,6,-,-</sub> |  | 3.0<br><sub>-,-,0,-,-</sub> |  | 1.2<br><sub>-,-,1,-,-</sub> |  | 0.3<br><sub>-,-,1,-,-</sub> |  | 0.7 | 0.6 | 0.8 | 8.6 |

</details>

<details><summary>if Stephen Curry plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 99% | 37.6<br><sub>37,38,41,39,33</sub> | 29.3<br><sub>25,35,35,19,48</sub> | 28.5 · –<br><sub>o 49% · u 51%</sub> | 7.2<br><sub>8,7,7,13,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 9.0<br><sub>10,11,13,13,8</sub> | 8.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>0,2,1,1,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.9 | 1.0 | 4.4 | 45.5 |
| Zaccharie Risacher (DAL) | 99% | 32.0<br><sub>15,28,26,22,33</sub> | 13.2<br><sub>3,18,13,12,15</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 5.3<br><sub>1,2,3,3,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>1,0,1,1,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.4<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.7 | 1.3 | 20.2 |
| Morez Johnson Jr. (DAL) | 99% | 30.1<br><sub>18,22,30,8,35</sub> | 11.7<br><sub>9,2,12,3,14</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>2,8,9,2,9</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>2,1,1,1,5</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 0.5<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.5 | 1.9 | 21.1 |
| Caleb Martin (DAL) | 99% | 29.9<br><sub>16,28,36,24,28</sub> | 9.1<br><sub>7,4,11,2,7</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>3,2,4,3,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 3.6<br><sub>2,4,2,3,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.2<br><sub>1,0,2,0,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.4 | 0.3 | 1.2 | 17.0 |
| Daniel Gafford (DAL) | 99% | 27.5<br><sub>31,29,30,27,20</sub> | 13.2<br><sub>22,16,9,18,7</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 7.5<br><sub>9,11,7,8,5</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>1,1,3,0,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.5<br><sub>2,1,0,0,1</sub> |  | 1.0 | 1.3 | 1.5 | 22.8 |
| Santi Aldama (DAL) | 99% | 27.4<br><sub>21,15,15,39,25</sub> | 12.8<br><sub>10,3,10,23,7</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>3,1,1,9,8</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.6<br><sub>1,3,0,5,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.6<br><sub>2,0,1,3,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.4 | 1.5 | 21.3 |
| Walter Clayton Jr. (DAL) | 98% | 22.7<br><sub>4,21,9,15,19</sub> | 9.9<br><sub>8,16,5,11,14</sub> |  | 2.6<br><sub>0,2,0,1,0</sub> |  | 3.5<br><sub>0,1,2,4,2</sub> |  | 1.4<br><sub>2,2,1,3,2</sub> |  | 0.8 | 0.2 | 1.7 | 16.0 |
| Max Christie (DAL) | 99% | 20.7<br><sub>14,12,4,12,12</sub> | 8.3<br><sub>3,6,0,3,3</sub> |  | 2.4<br><sub>1,1,1,1,2</sub> |  | 1.2<br><sub>1,0,0,0,0</sub> |  | 1.4<br><sub>1,2,0,1,0</sub> |  | 0.6 | 0.3 | 0.8 | 12.0 |
| Marcus Sasser (DAL) | 63% | 14.8<br><sub>-,1,-,9,2</sub> | 5.6<br><sub>-,0,-,0,0</sub> |  | 1.2<br><sub>-,0,-,0,0</sub> |  | 1.9<br><sub>-,0,-,0,0</sub> |  | 0.8<br><sub>-,0,-,0,0</sub> |  | 0.5 | 0.1 | 0.8 | 8.7 |
| Moussa Cisse (DAL) | 64% | 12.0<br><sub>2,1,-,19,10</sub> | 3.5<br><sub>0,2,-,2,3</sub> |  | 4.6<br><sub>1,0,-,9,6</sub> |  | 0.3<br><sub>0,0,-,0,1</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.7 | 0.6 | 8.4 |
| Tobi Lawal (DAL) | 28% | 10.0<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 6.1 |
| Tarik Biberovic (DAL) | 8% | 8.8 | 3.8 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.3 | 0.2 | 0.5 | 6.2 |
| Brandin Podziemski (GSW) | 99% | 36.1<br><sub>37,30,31,37,34</sub> | 17.1<br><sub>24,4,26,14,15</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 5.7<br><sub>6,6,4,6,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 5.0<br><sub>6,5,4,4,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>4,1,2,2,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.2 | 2.3 | 27.8 |
| Yaxel Lendeborg (GSW) | 99% | 34.6<br><sub>36,33,29,29,34</sub> | 18.9<br><sub>27,12,15,6,26</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 7.4<br><sub>7,8,5,2,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 5.0<br><sub>9,3,4,6,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>3,2,1,0,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.9 | 3.2 | 31.3 |
| Stephen Curry (GSW) | 100% | 33.4<br><sub>30,33,-,34,31</sub> | 27.0<br><sub>24,40,-,19,31</sub> | 25.5 · – | 4.2<br><sub>4,4,-,7,2</sub> | 3.5 | 6.1<br><sub>2,3,-,7,6</sub> | 4.5 | 4.9<br><sub>3,8,-,2,6</sub> | 4.5 | 1.1 | 0.4 | 3.0 | 37.3 |
| Gui Santos (GSW) | 98% | 27.8<br><sub>25,22,25,27,24</sub> | 10.9<br><sub>6,6,16,12,2</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 4.9<br><sub>1,2,2,4,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>4,3,2,2,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>0,0,2,0,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.4 | 1.6 | 19.1 |
| Charles Bassey (GSW) | 99% | 26.6<br><sub>24,15,19,24,29</sub> | 11.0<br><sub>12,5,4,8,13</sub> |  | 9.5<br><sub>7,2,6,4,13</sub> |  | 1.8<br><sub>3,1,2,4,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.3 | 1.5 | 22.4 |
| Brandon Williams (GSW) | 98% | 22.8<br><sub>13,15,17,18,19</sub> | 13.3<br><sub>2,22,11,12,11</sub> |  | 2.9<br><sub>0,1,3,0,3</sub> |  | 3.3<br><sub>0,0,1,2,2</sub> |  | 1.0<br><sub>0,3,1,0,0</sub> |  | 0.8 | 0.4 | 1.6 | 19.6 |
| Will Richard (GSW) | 80% | 22.0<br><sub>-,-,21,13,16</sub> | 6.1<br><sub>-,-,6,12,3</sub> |  | 3.0<br><sub>-,-,3,1,6</sub> |  | 1.4<br><sub>-,-,0,1,0</sub> |  | 0.8<br><sub>-,-,0,4,1</sub> |  | 1.0 | 0.2 | 0.8 | 10.5 |
| Georges Niang (GSW) | 99% | 21.4<br><sub>18,16,14,14,17</sub> | 7.7<br><sub>6,7,2,2,2</sub> |  | 2.9<br><sub>2,1,3,1,1</sub> |  | 1.6<br><sub>0,2,0,3,3</sub> |  | 1.3<br><sub>2,1,0,0,0</sub> |  | 0.5 | 0.2 | 0.9 | 12.2 |
| Gary Payton II (GSW) | 54% | 20.5<br><sub>10,14,17,24,19</sub> | 7.6<br><sub>0,4,4,18,11</sub> |  | 3.7<br><sub>4,1,4,3,7</sub> |  | 1.9<br><sub>2,3,1,3,5</sub> |  | 0.7<br><sub>0,0,0,2,1</sub> |  | 1.1 | 0.3 | 0.9 | 13.2 |
| Al Horford (GSW) | 54% | 19.1<br><sub>21,5,15,22,18</sub> | 5.6<br><sub>5,0,5,9,2</sub> |  | 4.2<br><sub>4,0,0,6,3</sub> |  | 2.1<br><sub>2,0,1,4,1</sub> |  | 0.9<br><sub>1,0,1,3,0</sub> |  | 0.4 | 1.0 | 0.6 | 12.0 |
| LJ Cryer (GSW) | 48% | 15.0<br><sub>-,-,15,-,-</sub> | 6.7<br><sub>-,-,10,-,-</sub> |  | 1.3<br><sub>-,-,4,-,-</sub> |  | 1.5<br><sub>-,-,0,-,-</sub> |  | 1.2<br><sub>-,-,2,-,-</sub> |  | 0.4 | 0.1 | 0.7 | 9.4 |
| Graham Ike (GSW) | 58% | 12.1<br><sub>2,-,6,-,-</sub> | 4.4<br><sub>0,-,1,-,-</sub> |  | 2.8<br><sub>0,-,1,-,-</sub> |  | 1.4<br><sub>0,-,2,-,-</sub> |  | 0.3<br><sub>0,-,0,-,-</sub> |  | 0.4 | 0.6 | 0.6 | 8.6 |
| Malevy Leons (GSW) | 38% | 11.6<br><sub>-,-,7,-,-</sub> | 3.1<br><sub>-,-,6,-,-</sub> |  | 2.3<br><sub>-,-,0,-,-</sub> |  | 0.8<br><sub>-,-,1,-,-</sub> |  | 0.1<br><sub>-,-,1,-,-</sub> |  | 0.5 | 0.5 | 0.5 | 6.3 |

</details>

<details><summary>if Draymond Green plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 99% | 37.6<br><sub>37,38,41,39,33</sub> | 29.2<br><sub>25,35,35,19,48</sub> | 28.5 · –<br><sub>o 49% · u 51%</sub> | 7.2<br><sub>8,7,7,13,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 9.0<br><sub>10,11,13,13,8</sub> | 8.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>0,2,1,1,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.9 | 1.0 | 4.4 | 45.4 |
| Zaccharie Risacher (DAL) | 99% | 31.9<br><sub>15,28,26,22,33</sub> | 13.1<br><sub>3,18,13,12,15</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 5.3<br><sub>1,2,3,3,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>1,0,1,1,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.4<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.7 | 1.3 | 20.2 |
| Morez Johnson Jr. (DAL) | 99% | 30.0<br><sub>18,22,30,8,35</sub> | 11.7<br><sub>9,2,12,3,14</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>2,8,9,2,9</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>2,1,1,1,5</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 0.5<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.5 | 1.9 | 21.1 |
| Caleb Martin (DAL) | 99% | 30.0<br><sub>16,28,36,24,28</sub> | 9.1<br><sub>7,4,11,2,7</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>3,2,4,3,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 3.6<br><sub>2,4,2,3,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.2<br><sub>1,0,2,0,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.4 | 0.4 | 1.3 | 17.1 |
| Daniel Gafford (DAL) | 99% | 27.5<br><sub>31,29,30,27,20</sub> | 13.2<br><sub>22,16,9,18,7</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 7.5<br><sub>9,11,7,8,5</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>1,1,3,0,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.5<br><sub>2,1,0,0,1</sub> |  | 1.0 | 1.3 | 1.6 | 22.8 |
| Santi Aldama (DAL) | 99% | 27.4<br><sub>21,15,15,39,25</sub> | 12.9<br><sub>10,3,10,23,7</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>3,1,1,9,8</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>1,3,0,5,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.6<br><sub>2,0,1,3,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.4 | 1.5 | 21.3 |
| Walter Clayton Jr. (DAL) | 98% | 22.7<br><sub>4,21,9,15,19</sub> | 9.8<br><sub>8,16,5,11,14</sub> |  | 2.6<br><sub>0,2,0,1,0</sub> |  | 3.6<br><sub>0,1,2,4,2</sub> |  | 1.5<br><sub>2,2,1,3,2</sub> |  | 0.8 | 0.2 | 1.7 | 16.0 |
| Max Christie (DAL) | 99% | 20.8<br><sub>14,12,4,12,12</sub> | 8.4<br><sub>3,6,0,3,3</sub> |  | 2.4<br><sub>1,1,1,1,2</sub> |  | 1.2<br><sub>1,0,0,0,0</sub> |  | 1.4<br><sub>1,2,0,1,0</sub> |  | 0.6 | 0.3 | 0.8 | 12.1 |
| Marcus Sasser (DAL) | 63% | 14.9<br><sub>-,1,-,9,2</sub> | 5.6<br><sub>-,0,-,0,0</sub> |  | 1.3<br><sub>-,0,-,0,0</sub> |  | 1.9<br><sub>-,0,-,0,0</sub> |  | 0.8<br><sub>-,0,-,0,0</sub> |  | 0.5 | 0.1 | 0.8 | 8.8 |
| Moussa Cisse (DAL) | 64% | 12.1<br><sub>2,1,-,19,10</sub> | 3.5<br><sub>0,2,-,2,3</sub> |  | 4.6<br><sub>1,0,-,9,6</sub> |  | 0.3<br><sub>0,0,-,0,1</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.7 | 0.6 | 8.5 |
| Tobi Lawal (DAL) | 28% | 10.1<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 6.1 |
| Tarik Biberovic (DAL) | 8% | 8.8 | 3.7 |  | 1.5 |  | 0.8 |  | 0.2 |  | 0.3 | 0.2 | 0.5 | 6.0 |
| Brandin Podziemski (GSW) | 99% | 35.4<br><sub>37,30,31,37,34</sub> | 19.9<br><sub>24,4,26,14,15</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 5.5<br><sub>6,6,4,6,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 5.3<br><sub>6,5,4,4,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>4,1,2,2,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.3 | 2.5 | 30.7 |
| Yaxel Lendeborg (GSW) | 99% | 34.0<br><sub>36,33,29,29,34</sub> | 20.8<br><sub>27,12,15,6,26</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 7.2<br><sub>7,8,5,2,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 5.0<br><sub>9,3,4,6,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>3,2,1,0,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.8 | 3.4 | 33.0 |
| Draymond Green (GSW) | 100% | 27.3<br><sub>-,32,25,-,-</sub> | 6.4<br><sub>-,10,0,-,-</sub> | 4.5 · – | 5.1<br><sub>-,4,2,-,-</sub> | 4.5 | 6.2<br><sub>-,7,5,-,-</sub> | 4.5 | 0.8<br><sub>-,1,0,-,-</sub> | 0.5 | 1.0 | 0.8 | 2.7 | 17.7 |
| Charles Bassey (GSW) | 99% | 26.8<br><sub>24,15,19,24,29</sub> | 12.3<br><sub>12,5,4,8,13</sub> |  | 9.7<br><sub>7,2,6,4,13</sub> |  | 1.9<br><sub>3,1,2,4,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.4 | 1.8 | 23.9 |
| Gui Santos (GSW) | 98% | 26.8<br><sub>25,22,25,27,24</sub> | 11.8<br><sub>6,6,16,12,2</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 4.7<br><sub>1,2,2,4,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>4,3,2,2,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>0,0,2,0,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.4 | 1.9 | 19.9 |
| Brandon Williams (GSW) | 98% | 23.7<br><sub>13,15,17,18,19</sub> | 15.6<br><sub>2,22,11,12,11</sub> |  | 3.0<br><sub>0,1,3,0,3</sub> |  | 3.6<br><sub>0,0,1,2,2</sub> |  | 1.1<br><sub>0,3,1,0,0</sub> |  | 0.8 | 0.4 | 2.0 | 22.2 |
| Will Richard (GSW) | 80% | 23.2<br><sub>-,-,21,13,16</sub> | 7.4<br><sub>-,-,6,12,3</sub> |  | 3.1<br><sub>-,-,3,1,6</sub> |  | 1.6<br><sub>-,-,0,1,0</sub> |  | 1.0<br><sub>-,-,0,4,1</sub> |  | 1.1 | 0.2 | 0.9 | 12.1 |
| Gary Payton II (GSW) | 54% | 20.9<br><sub>10,14,17,24,19</sub> | 8.9<br><sub>0,4,4,18,11</sub> |  | 3.8<br><sub>4,1,4,3,7</sub> |  | 2.0<br><sub>2,3,1,3,5</sub> |  | 0.7<br><sub>0,0,0,2,1</sub> |  | 1.1 | 0.3 | 0.9 | 14.7 |
| Georges Niang (GSW) | 99% | 20.5<br><sub>18,16,14,14,17</sub> | 8.5<br><sub>6,7,2,2,2</sub> |  | 2.8<br><sub>2,1,3,1,1</sub> |  | 1.6<br><sub>0,2,0,3,3</sub> |  | 1.3<br><sub>2,1,0,0,0</sub> |  | 0.4 | 0.2 | 1.0 | 12.9 |
| Al Horford (GSW) | 54% | 19.1<br><sub>21,5,15,22,18</sub> | 6.1<br><sub>5,0,5,9,2</sub> |  | 4.2<br><sub>4,0,0,6,3</sub> |  | 2.2<br><sub>2,0,1,4,1</sub> |  | 0.9<br><sub>1,0,1,3,0</sub> |  | 0.5 | 1.0 | 0.6 | 12.4 |
| LJ Cryer (GSW) | 48% | 16.9<br><sub>-,-,15,-,-</sub> | 8.4<br><sub>-,-,10,-,-</sub> |  | 1.4<br><sub>-,-,4,-,-</sub> |  | 1.7<br><sub>-,-,0,-,-</sub> |  | 1.5<br><sub>-,-,2,-,-</sub> |  | 0.4 | 0.1 | 0.8 | 11.5 |
| Graham Ike (GSW) | 58% | 11.3<br><sub>2,-,6,-,-</sub> | 4.6<br><sub>0,-,1,-,-</sub> |  | 2.6<br><sub>0,-,1,-,-</sub> |  | 1.4<br><sub>0,-,2,-,-</sub> |  | 0.3<br><sub>0,-,0,-,-</sub> |  | 0.4 | 0.6 | 0.7 | 8.6 |
| Malevy Leons (GSW) | 38% | 10.8<br><sub>-,-,7,-,-</sub> | 3.2<br><sub>-,-,6,-,-</sub> |  | 2.1<br><sub>-,-,0,-,-</sub> |  | 0.8<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,1,-,-</sub> |  | 0.5 | 0.5 | 0.5 | 6.1 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-22/`._
