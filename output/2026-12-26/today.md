# NBA model · Sat 26 Dec 2026 (US date)

Updated **Sun 27 Dec, 03:44 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-26/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| CHI to win | DET @ CHI | draftkings | 2.60 | 2.45 | 1.97 | 50.7% | 40.9% | 40.9% | +6.3% | +31.8% | 1.0% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trae Young AST over 13.5 (14+) | POR @ WAS | draftkings | 20.40 | 14.64 | 6.89 | 14.5% | 4.6% | 6.8% | +39.3% | +196.2% | 0.5% |
| Baba Miller AST over 5.5 (6+) | MEM @ LAC | draftkings | 20.00 | 16.42 | 9.13 | 10.9% | 4.7% | 6.1% | +21.8% | +119.1% | 0.3% |
| Jrue Holiday AST over 7.5 (8+) | POR @ WAS | draftkings | 9.20 | 7.84 | 4.61 | 21.7% | 10.2% | 12.8% | +17.4% | +99.5% | 0.5% |
| Jrue Holiday AST over 9.5 (10+) | POR @ WAS | draftkings | 24.00 | 20.88 | 12.73 | 7.9% | 3.9% | 4.8% | +14.9% | +88.5% | 0.2% |
| Deni Avdija PTS over 39.5 (40+) | POR @ WAS | draftkings | 19.80 | 17.42 | 10.85 | 9.2% | 4.7% | 5.7% | +13.6% | +82.5% | 0.2% |
| Deni Avdija PA over 44.5 (45+) | POR @ WAS | draftkings | 13.40 | 11.82 | 7.37 | 13.6% | 7.0% | 8.5% | +13.4% | +81.8% | 0.3% |
| Deni Avdija PA over 49.5 (50+) | POR @ WAS | draftkings | 25.00 | 22.32 | 14.21 | 7.0% | 3.7% | 4.5% | +12.1% | +75.9% | 0.1% |
| Nickeil Alexander-Walker PRA over 44.5 (45+) | CHA @ ATL | draftkings | 13.80 | 12.63 | 8.44 | 11.8% | 6.8% | 7.9% | +9.3% | +63.5% | 0.2% |
| Trae Young PA over 44.5 (45+) | POR @ WAS | draftkings | 25.00 | 22.88 | 15.34 | 6.5% | 3.7% | 4.4% | +9.2% | +63.0% | 0.1% |
| Jrue Holiday PRA over 34.5 (35+) | POR @ WAS | draftkings | 13.60 | 12.50 | 8.43 | 11.9% | 6.9% | 8.0% | +8.8% | +61.4% | 0.2% |
| Donovan Clingan PTS over 19.5 (20+) | POR @ WAS | draftkings | 13.60 | 12.61 | 8.65 | 11.6% | 6.9% | 7.9% | +7.9% | +57.2% | 0.2% |
| Deni Avdija PTS over 34.5 (35+) | POR @ WAS | draftkings | 8.70 | 8.08 | 5.58 | 17.9% | 10.7% | 12.4% | +7.6% | +56.0% | 0.2% |
| Kevin Porter Jr. AST over 5.5 (6+) | TOR @ ORL | draftkings | 9.60 | 8.93 | 6.16 | 16.2% | 9.7% | 11.2% | +7.6% | +55.9% | 0.2% |
| Deni Avdija PRA over 54.5 (55+) | POR @ WAS | draftkings | 13.60 | 12.67 | 8.79 | 11.4% | 6.9% | 7.9% | +7.3% | +54.7% | 0.1% |
| Baba Miller PTS over 19.5 (20+) | MEM @ LAC | draftkings | 18.00 | 16.81 | 11.71 | 8.5% | 5.2% | 5.9% | +7.1% | +53.7% | 0.1% |
| Desmond Bane PTS over 34.5 (35+) | TOR @ ORL | draftkings | 17.60 | 16.45 | 11.47 | 8.7% | 5.3% | 6.1% | +7.0% | +53.5% | 0.1% |
| Jrue Holiday PA over 29.5 (30+) | POR @ WAS | draftkings | 14.00 | 13.09 | 9.13 | 10.9% | 6.7% | 7.6% | +7.0% | +53.3% | 0.1% |
| Devin Booker PA over 54.5 (55+) | PHX @ DAL | draftkings | 22.00 | 20.58 | 14.38 | 7.0% | 4.2% | 4.9% | +6.9% | +53.0% | 0.1% |
| Deni Avdija PRA over 59.5 (60+) | POR @ WAS | draftkings | 24.00 | 22.52 | 15.90 | 6.3% | 3.9% | 4.4% | +6.5% | +51.0% | 0.1% |
| Brook Lopez PTS over 19.5 (20+) | MEM @ LAC | draftkings | 11.80 | 11.09 | 7.83 | 12.8% | 7.9% | 9.0% | +6.4% | +50.8% | 0.1% |
| Nickeil Alexander-Walker PRA over 49.5 (50+) | CHA @ ATL | draftkings | 25.00 | 23.53 | 16.63 | 6.0% | 3.7% | 4.2% | +6.3% | +50.3% | 0.1% |
| Jrue Holiday PRA over 29.5 (30+) | POR @ WAS | draftkings | 5.94 | 5.59 | 3.96 | 25.2% | 15.7% | 17.9% | +6.2% | +50.0% | 0.3% |
| RJ Barrett PTS over 34.5 (35+) | TOR @ ORL | draftkings | 19.20 | 18.08 | 12.81 | 7.8% | 4.9% | 5.5% | +6.2% | +49.9% | 0.1% |
| Aaron Gordon AST over 5.5 (6+) | MEM @ LAC | draftkings | 11.40 | 10.76 | 7.69 | 13.0% | 8.2% | 9.3% | +5.9% | +48.3% | 0.1% |
| Jrue Holiday PA over 24.5 (25+) | POR @ WAS | draftkings | 5.82 | 5.51 | 3.95 | 25.3% | 16.1% | 18.1% | +5.6% | +47.2% | 0.3% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Trae Young AST over 9.5 (10+) | POR @ WAS | draftkings | 3.68 | Kyshawn George | 51.0% | 46.4% | +11.2% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jrue Holiday AST over 5.5 (6+) | POR @ WAS | draftkings | 3.30 | 3.10 | 2.18 | 45.9% | 28.3% | 32.3% | +6.6% | +51.5% | 0.7% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| POR @ WAS | Sun 27 Dec 05:00 | 116.8–106.9 | POR 76% | 1.32 / 4.11 | WAS +10.5 | 223.5 | WAS +5.5 covers 38%; o220.5 56% |
| CHA @ ATL | Sun 27 Dec 07:30 | 106.8–111.3 | CHA 38% | 2.63 / 1.61 | ATL -4.5 | 217.5 | ATL -5.5 covers 48%; o213.5 59% |
| IND @ UTA | Sun 27 Dec 09:00 | 121.7–113.6 | IND 72% | 1.40 / 3.52 | UTA +8.5 | 235.5 | UTA +2.5 covers 34%; o233.5 53% |
| NOP @ BKN | Sun 27 Dec 10:00 | 110.4–113.3 | NOP 41% | 2.41 / 1.71 | BKN -3.5 | 223.5 | BKN -2.5 covers 53%; o225.5 46% |
| TOR @ ORL | Sun 27 Dec 11:00 | 107.2–110.0 | TOR 42% | 2.38 / 1.73 | ORL -3.5 | 217.5 | ORL -3.5 covers 49%; o216.5 51% |
| DET @ CHI | Sun 27 Dec 12:00 | 114.6–114.5 | DET 50% | 1.98 / 2.02 | CHI +0.5 | 228.5 | CHI +4.5 covers 62%; o224.5 60% |
| PHX @ DAL | Sun 27 Dec 12:00 | 111.4–111.7 | PHX 49% | 2.04 / 1.96 | DAL +0.5 | 222.5 | DAL -2.5 covers 45%; o221.5 53% |
| MEM @ LAC | Sun 27 Dec 14:30 | 117.6–108.2 | MEM 75% | 1.34 / 3.95 | LAC +9.5 | 225.5 | LAC +9.5 covers 50%; o220.5 61% |

### POR @ WAS
Out: Justin Champagnie (WAS), Tristan Vukcevic (WAS), Jamir Watkins (WAS), Vit Krejci (POR), Damian Lillard (POR), Shaedon Sharpe (POR), Chris Youngblood (POR)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Scoot Henderson AST over 2.5 (3+) | POR @ WAS | draftkings | 1.95 | 1.95 | 1.59 | 62.9% | 48.0% | 51.4% | +0.3% | +22.8% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 116.8–106.9 | POR 76% | 1.32 / 4.11 | WAS +10.5 | 223.5 | WAS +5.5 covers 38%; o220.5 56% |
| Expected (weighted by chance each plays) | 115.7–108.7 | POR 69% | 1.46 / 3.19 | WAS +7.5 | 224.5 | WAS +5.5 covers 45%; o220.5 58% |
| if Kyshawn George plays | 116.1–108.6 | POR 70% | 1.43 / 3.35 | WAS +7.5 | 224.5 | WAS +5.5 covers 44%; o220.5 58% |
| if Anthony Davis plays | 115.7–108.9 | POR 68% | 1.47 / 3.15 | WAS +6.5 | 224.5 | WAS +5.5 covers 46%; o220.5 59% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kyshawn George (WAS) | Questionable | 55% | 36.1 | 18.6 | 5.3 | 4.6 | 2.3 | 1.5 | 1.2 | 2.7 | 28.4 | full tables below |
| Anthony Davis (WAS) | Questionable | 55% | 36.8 | 25.4 | 12.6 | 3.5 | 0.6 | 1.5 | 1.9 | 2.4 | 41.4 | full tables below |

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija | 98% | 34.4<br><sub>37,36,40,32,44</sub> | 25.6<br><sub>25,22,16,12,27</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 7.4<br><sub>3,10,12,6,12</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 6.7<br><sub>6,7,9,6,9</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>1,1,2,0,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.5 | 3.8 | 39.7 |
| Toumani Camara | 99% | 33.9<br><sub>35,37,39,31,41</sub> | 14.6<br><sub>13,18,23,13,25</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>4,6,3,5,7</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>2,0,2,1,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 2.7<br><sub>3,6,7,3,6</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.5 | 1.4 | 21.6 |
| Jrue Holiday | 71% | 30.4<br><sub>-,-,34,28,36</sub> | 14.6<br><sub>-,-,9,14,15</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>-,-,9,3,2</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.5<br><sub>-,-,6,6,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>-,-,1,3,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.3 | 0.2 | 2.3 | 24.6 |
| Scoot Henderson | 99% | 29.8<br><sub>29,22,29,32,37</sub> | 15.1<br><sub>11,6,18,11,7</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>4,1,3,3,4</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 3.4<br><sub>2,4,3,0,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>2,2,2,3,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.2 | 2.1 | 21.9 |
| Ja Morant | 71% | 29.6<br><sub>34,36,39,17,-</sub> | 20.5<br><sub>21,21,31,11,-</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>7,5,3,1,-</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 6.6<br><sub>4,13,7,5,-</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>1,1,4,1,-</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.3 | 2.9 | 30.7 |
| Donovan Clingan | 99% | 28.3<br><sub>27,30,31,21,31</sub> | 12.5<br><sub>13,9,4,13,9</sub> | 9.5 · –<br><sub>o 55% · u 45%</sub> | 11.9<br><sub>8,9,10,8,6</sub> | 10.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>3,3,1,0,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.7<br><sub>0,0,0,0,1</sub> |  | 0.8 | 1.8 | 1.2 | 26.7 |
| Sidy Cissoko | 99% | 24.6<br><sub>24,27,14,24,27</sub> | 7.5<br><sub>9,8,2,1,11</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>5,4,2,1,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>0,0,1,2,2</sub> |  | 0.9<br><sub>1,2,0,0,3</sub> |  | 0.9 | 0.4 | 1.0 | 12.6 |
| Robert Williams III | 96% | 16.9<br><sub>15,15,21,9,19</sub> | 6.1<br><sub>0,10,10,4,3</sub> |  | 6.9<br><sub>7,7,10,3,8</sub> |  | 1.0<br><sub>0,1,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 0.7 | 14.1 |
| Jayson Kent | 91% | 16.6<br><sub>26,34,18,21,16</sub> | 5.5<br><sub>10,14,6,4,0</sub> |  | 2.4<br><sub>5,4,4,3,2</sub> |  | 0.6<br><sub>1,1,0,0,1</sub> |  | 0.8<br><sub>2,4,2,0,0</sub> |  | 0.6 | 0.1 | 0.6 | 8.6 |
| Micah Potter | 67% | 10.1<br><sub>1,-,-,6,15</sub> | 4.3<br><sub>0,-,-,4,7</sub> |  | 2.9<br><sub>0,-,-,2,3</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.4<br><sub>0,-,-,0,2</sub> |  | 0.3 | 0.2 | 0.5 | 7.9 |
| Branden Carlson | 52% | 7.5<br><sub>8,-,-,11,-</sub> | 2.5<br><sub>3,-,-,4,-</sub> |  | 1.9<br><sub>1,-,-,2,-</sub> |  | 0.4<br><sub>1,-,-,1,-</sub> |  | 0.1<br><sub>1,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.4 | 4.8 |
| Yang Hansen | 52% | 6.2<br><sub>-,-,-,6,-</sub> | 2.5<br><sub>-,-,-,4,-</sub> |  | 1.8<br><sub>-,-,-,2,-</sub> |  | 0.6<br><sub>-,-,-,2,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.1 | 0.1 | 0.5 | 4.9 |
| John Tonje | 52% | 5.7<br><sub>1,-,-,-,-</sub> | 3.1<br><sub>3,-,-,-,-</sub> |  | 1.3<br><sub>1,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>1,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.0 |

</details>

<details><summary>WAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Dybantsa | 99% | 38.0<br><sub>32,36,37,35,33</sub> | 21.0<br><sub>19,18,10,23,18</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 7.7<br><sub>5,6,9,6,5</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 4.2<br><sub>4,2,6,5,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>1,3,0,1,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.2 | 0.6 | 3.0 | 32.8 |
| Trae Young | 99% | 36.0<br><sub>36,33,37,34,33</sub> | 21.3<br><sub>17,13,21,12,19</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>2,2,3,4,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 9.9<br><sub>12,10,9,11,6</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>0,2,5,1,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.4 | 0.2 | 3.6 | 34.1 |
| Alex Sarr | 99% | 30.3<br><sub>18,29,28,27,31</sub> | 15.3<br><sub>5,18,11,12,9</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 7.1<br><sub>8,5,9,5,4</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>1,2,2,1,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>0,3,2,2,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.0 | 1.7 | 1.7 | 24.7 |
| Bilal Coulibaly | 99% | 27.5<br><sub>24,20,17,26,25</sub> | 9.7<br><sub>6,6,2,8,15</sub> |  | 4.1<br><sub>3,4,2,2,6</sub> |  | 1.5<br><sub>1,0,1,0,2</sub> |  | 0.9<br><sub>0,0,0,1,3</sub> |  | 1.3 | 0.9 | 1.2 | 15.4 |
| Will Riley | 98% | 27.4<br><sub>28,28,22,26,26</sub> | 11.8<br><sub>15,10,4,13,6</sub> |  | 3.2<br><sub>1,2,1,4,1</sub> |  | 1.8<br><sub>0,1,0,2,3</sub> |  | 1.2<br><sub>1,2,0,1,1</sub> |  | 1.2 | 0.2 | 1.3 | 16.8 |
| Tre Johnson | 99% | 24.4<br><sub>6,20,-,13,24</sub> | 10.6<br><sub>0,9,-,3,15</sub> |  | 2.5<br><sub>0,3,-,2,3</sub> |  | 1.4<br><sub>0,2,-,0,3</sub> |  | 1.6<br><sub>0,2,-,1,3</sub> |  | 0.7 | 0.2 | 1.1 | 14.5 |
| Khris Middleton | 97% | 20.9<br><sub>13,16,13,6,9</sub> | 7.2<br><sub>3,5,2,0,0</sub> |  | 3.1<br><sub>0,0,3,1,1</sub> |  | 1.9<br><sub>1,2,0,0,0</sub> |  | 0.7<br><sub>1,1,0,0,0</sub> |  | 0.9 | 0.2 | 1.2 | 12.2 |
| Deandre Ayton | 52% | 17.3<br><sub>-,20,-,-,17</sub> | 6.0<br><sub>-,8,-,-,4</sub> |  | 5.7<br><sub>-,11,-,-,5</sub> |  | 0.8<br><sub>-,0,-,-,1</sub> |  | 0.0<br><sub>-,0,-,-,0</sub> |  | 0.4 | 0.6 | 0.8 | 12.5 |
| Bub Carrington | 80% | 17.2<br><sub>14,6,15,4,6</sub> | 6.3<br><sub>9,3,8,0,0</sub> |  | 2.0<br><sub>4,1,2,1,1</sub> |  | 2.0<br><sub>1,1,0,0,0</sub> |  | 0.9<br><sub>3,1,2,0,0</sub> |  | 0.5 | 0.2 | 1.0 | 10.2 |
| Anthony Gill | 16% | 14.3<br><sub>-,-,-,-,-</sub> | 5.0<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.3 | 0.7 | 8.3 |
| Felix Okpara | 38% | 11.8<br><sub>-,-,-,-,-</sub> | 4.7<br><sub>-,-,-,-,-</sub> |  | 3.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.4 | 0.6 | 8.4 |
| John Ukomadu | 35% | 9.4<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.3 | 6.1 |
| Tre Mann | 38% | 9.2<br><sub>-,-,3,-,-</sub> | 3.2<br><sub>-,-,3,-,-</sub> |  | 1.3<br><sub>-,-,0,-,-</sub> |  | 0.9<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,1,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 5.4 |

</details>

<details><summary>if Kyshawn George plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija (POR) | 98% | 34.3<br><sub>37,36,40,32,44</sub> | 25.7<br><sub>25,22,16,12,27</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 7.4<br><sub>3,10,12,6,12</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 6.7<br><sub>6,7,9,6,9</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>1,1,2,0,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.5 | 3.8 | 39.8 |
| Toumani Camara (POR) | 99% | 33.9<br><sub>35,37,39,31,41</sub> | 14.6<br><sub>13,18,23,13,25</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>4,6,3,5,7</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>2,0,2,1,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 2.7<br><sub>3,6,7,3,6</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.5 | 1.4 | 21.4 |
| Jrue Holiday (POR) | 71% | 30.5<br><sub>-,-,34,28,36</sub> | 14.5<br><sub>-,-,9,14,15</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>-,-,9,3,2</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.5<br><sub>-,-,6,6,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>-,-,1,3,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.3 | 0.2 | 2.3 | 24.4 |
| Scoot Henderson (POR) | 99% | 29.9<br><sub>29,22,29,32,37</sub> | 15.1<br><sub>11,6,18,11,7</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>4,1,3,3,4</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 3.4<br><sub>2,4,3,0,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>2,2,2,3,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.2 | 2.1 | 21.8 |
| Ja Morant (POR) | 71% | 29.6<br><sub>34,36,39,17,-</sub> | 20.5<br><sub>21,21,31,11,-</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>7,5,3,1,-</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 6.5<br><sub>4,13,7,5,-</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>1,1,4,1,-</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.3 | 2.9 | 30.6 |
| Donovan Clingan (POR) | 99% | 28.3<br><sub>27,30,31,21,31</sub> | 12.4<br><sub>13,9,4,13,9</sub> | 9.5 · –<br><sub>o 55% · u 45%</sub> | 11.9<br><sub>8,9,10,8,6</sub> | 10.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>3,3,1,0,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.7<br><sub>0,0,0,0,1</sub> |  | 0.8 | 1.8 | 1.2 | 26.7 |
| Sidy Cissoko (POR) | 99% | 24.7<br><sub>24,27,14,24,27</sub> | 7.5<br><sub>9,8,2,1,11</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>5,4,2,1,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>0,0,1,2,2</sub> |  | 0.9<br><sub>1,2,0,0,3</sub> |  | 0.9 | 0.4 | 1.0 | 12.6 |
| Robert Williams III (POR) | 96% | 16.9<br><sub>15,15,21,9,19</sub> | 6.1<br><sub>0,10,10,4,3</sub> |  | 6.9<br><sub>7,7,10,3,8</sub> |  | 1.1<br><sub>0,1,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.2 | 0.7 | 14.1 |
| Jayson Kent (POR) | 91% | 16.6<br><sub>26,34,18,21,16</sub> | 5.5<br><sub>10,14,6,4,0</sub> |  | 2.4<br><sub>5,4,4,3,2</sub> |  | 0.6<br><sub>1,1,0,0,1</sub> |  | 0.8<br><sub>2,4,2,0,0</sub> |  | 0.6 | 0.1 | 0.6 | 8.6 |
| Micah Potter (POR) | 67% | 10.1<br><sub>1,-,-,6,15</sub> | 4.3<br><sub>0,-,-,4,7</sub> |  | 2.9<br><sub>0,-,-,2,3</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.4<br><sub>0,-,-,0,2</sub> |  | 0.3 | 0.2 | 0.4 | 7.9 |
| Branden Carlson (POR) | 52% | 7.4<br><sub>8,-,-,11,-</sub> | 2.4<br><sub>3,-,-,4,-</sub> |  | 1.9<br><sub>1,-,-,2,-</sub> |  | 0.4<br><sub>1,-,-,1,-</sub> |  | 0.1<br><sub>1,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.4 | 4.7 |
| Yang Hansen (POR) | 52% | 6.3<br><sub>-,-,-,6,-</sub> | 2.5<br><sub>-,-,-,4,-</sub> |  | 1.8<br><sub>-,-,-,2,-</sub> |  | 0.6<br><sub>-,-,-,2,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.1 | 0.2 | 0.5 | 4.8 |
| John Tonje (POR) | 52% | 5.8<br><sub>1,-,-,-,-</sub> | 3.2<br><sub>3,-,-,-,-</sub> |  | 1.3<br><sub>1,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>1,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.0 |
| AJ Dybantsa (WAS) | 99% | 36.9<br><sub>32,36,37,35,33</sub> | 19.1<br><sub>19,18,10,23,18</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 7.4<br><sub>5,6,9,6,5</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 3.8<br><sub>4,2,6,5,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>1,3,0,1,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.1 | 0.5 | 2.5 | 30.3 |
| Kyshawn George (WAS) | 100% | 36.1<br><sub>29,34,33,37,35</sub> | 18.6<br><sub>9,18,18,23,26</sub> | 14.5 · – | 5.3<br><sub>2,6,3,5,2</sub> | 4.5 | 4.6<br><sub>1,6,1,3,5</sub> | 3.5 | 2.3<br><sub>0,2,3,2,3</sub> | 1.5 | 1.5 | 1.2 | 2.7 | 28.4 |
| Trae Young (WAS) | 99% | 35.6<br><sub>36,33,37,34,33</sub> | 20.1<br><sub>17,13,21,12,19</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>2,2,3,4,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 9.5<br><sub>12,10,9,11,6</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>0,2,5,1,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.3 | 0.2 | 3.2 | 32.4 |
| Alex Sarr (WAS) | 99% | 29.0<br><sub>18,29,28,27,31</sub> | 13.8<br><sub>5,18,11,12,9</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 6.7<br><sub>8,5,9,5,4</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>1,2,2,1,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>0,3,2,2,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.0 | 1.8 | 1.5 | 22.5 |
| Bilal Coulibaly (WAS) | 99% | 24.7<br><sub>24,20,17,26,25</sub> | 7.7<br><sub>6,6,2,8,15</sub> |  | 3.8<br><sub>3,4,2,2,6</sub> |  | 1.3<br><sub>1,0,1,0,2</sub> |  | 0.8<br><sub>0,0,0,1,3</sub> |  | 1.2 | 0.9 | 1.0 | 12.8 |
| Will Riley (WAS) | 98% | 23.5<br><sub>28,28,22,26,26</sub> | 9.0<br><sub>15,10,4,13,6</sub> |  | 2.7<br><sub>1,2,1,4,1</sub> |  | 1.5<br><sub>0,1,0,2,3</sub> |  | 0.9<br><sub>1,2,0,1,1</sub> |  | 1.0 | 0.2 | 1.0 | 13.2 |
| Tre Johnson (WAS) | 99% | 19.9<br><sub>6,20,-,13,24</sub> | 8.2<br><sub>0,9,-,3,15</sub> |  | 2.1<br><sub>0,3,-,2,3</sub> |  | 1.1<br><sub>0,2,-,0,3</sub> |  | 1.2<br><sub>0,2,-,1,3</sub> |  | 0.6 | 0.1 | 0.9 | 11.3 |
| Khris Middleton (WAS) | 97% | 15.6<br><sub>13,16,13,6,9</sub> | 5.0<br><sub>3,5,2,0,0</sub> |  | 2.3<br><sub>0,0,3,1,1</sub> |  | 1.4<br><sub>1,2,0,0,0</sub> |  | 0.5<br><sub>1,1,0,0,0</sub> |  | 0.7 | 0.1 | 0.9 | 8.6 |
| Deandre Ayton (WAS) | 52% | 14.6<br><sub>-,20,-,-,17</sub> | 5.2<br><sub>-,8,-,-,4</sub> |  | 4.9<br><sub>-,11,-,-,5</sub> |  | 0.6<br><sub>-,0,-,-,1</sub> |  | 0.0<br><sub>-,0,-,-,0</sub> |  | 0.4 | 0.5 | 0.7 | 10.7 |
| Bub Carrington (WAS) | 80% | 13.7<br><sub>14,6,15,4,6</sub> | 4.8<br><sub>9,3,8,0,0</sub> |  | 1.6<br><sub>4,1,2,1,1</sub> |  | 1.5<br><sub>1,1,0,0,0</sub> |  | 0.6<br><sub>3,1,2,0,0</sub> |  | 0.4 | 0.1 | 0.8 | 8.0 |
| Anthony Gill (WAS) | 16% | 10.2<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 5.9 |
| Felix Okpara (WAS) | 38% | 7.3<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 5.7 |
| Tre Mann (WAS) | 38% | 6.9<br><sub>-,-,3,-,-</sub> | 2.4<br><sub>-,-,3,-,-</sub> |  | 1.0<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,1,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.2 |
| John Ukomadu (WAS) | 35% | 6.9<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.5 |

</details>

<details><summary>if Anthony Davis plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija (POR) | 98% | 34.3<br><sub>37,36,40,32,44</sub> | 25.6<br><sub>25,22,16,12,27</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 7.5<br><sub>3,10,12,6,12</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 6.7<br><sub>6,7,9,6,9</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>1,1,2,0,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.5 | 3.8 | 39.8 |
| Toumani Camara (POR) | 99% | 33.9<br><sub>35,37,39,31,41</sub> | 14.6<br><sub>13,18,23,13,25</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>4,6,3,5,7</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>2,0,2,1,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 2.7<br><sub>3,6,7,3,6</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.5 | 1.4 | 21.5 |
| Jrue Holiday (POR) | 71% | 30.5<br><sub>-,-,34,28,36</sub> | 14.6<br><sub>-,-,9,14,15</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>-,-,9,3,2</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.5<br><sub>-,-,6,6,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>-,-,1,3,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.3 | 0.2 | 2.3 | 24.5 |
| Scoot Henderson (POR) | 99% | 29.8<br><sub>29,22,29,32,37</sub> | 15.1<br><sub>11,6,18,11,7</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>4,1,3,3,4</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 3.4<br><sub>2,4,3,0,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>2,2,2,3,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.2 | 2.1 | 21.9 |
| Ja Morant (POR) | 71% | 29.7<br><sub>34,36,39,17,-</sub> | 20.5<br><sub>21,21,31,11,-</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>7,5,3,1,-</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 6.6<br><sub>4,13,7,5,-</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>1,1,4,1,-</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.3 | 3.0 | 30.6 |
| Donovan Clingan (POR) | 99% | 28.3<br><sub>27,30,31,21,31</sub> | 12.4<br><sub>13,9,4,13,9</sub> | 9.5 · –<br><sub>o 55% · u 45%</sub> | 11.9<br><sub>8,9,10,8,6</sub> | 10.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>3,3,1,0,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.7<br><sub>0,0,0,0,1</sub> |  | 0.8 | 1.8 | 1.2 | 26.6 |
| Sidy Cissoko (POR) | 99% | 24.8<br><sub>24,27,14,24,27</sub> | 7.4<br><sub>9,8,2,1,11</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>5,4,2,1,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>0,0,1,2,2</sub> |  | 0.9<br><sub>1,2,0,0,3</sub> |  | 0.9 | 0.4 | 1.0 | 12.6 |
| Robert Williams III (POR) | 96% | 16.9<br><sub>15,15,21,9,19</sub> | 6.1<br><sub>0,10,10,4,3</sub> |  | 6.9<br><sub>7,7,10,3,8</sub> |  | 1.0<br><sub>0,1,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 0.7 | 14.1 |
| Jayson Kent (POR) | 91% | 16.6<br><sub>26,34,18,21,16</sub> | 5.5<br><sub>10,14,6,4,0</sub> |  | 2.4<br><sub>5,4,4,3,2</sub> |  | 0.6<br><sub>1,1,0,0,1</sub> |  | 0.8<br><sub>2,4,2,0,0</sub> |  | 0.6 | 0.1 | 0.7 | 8.6 |
| Micah Potter (POR) | 67% | 10.1<br><sub>1,-,-,6,15</sub> | 4.3<br><sub>0,-,-,4,7</sub> |  | 2.9<br><sub>0,-,-,2,3</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.4<br><sub>0,-,-,0,2</sub> |  | 0.3 | 0.2 | 0.5 | 7.8 |
| Branden Carlson (POR) | 52% | 7.4<br><sub>8,-,-,11,-</sub> | 2.4<br><sub>3,-,-,4,-</sub> |  | 1.9<br><sub>1,-,-,2,-</sub> |  | 0.4<br><sub>1,-,-,1,-</sub> |  | 0.1<br><sub>1,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.4 | 4.7 |
| Yang Hansen (POR) | 52% | 6.2<br><sub>-,-,-,6,-</sub> | 2.4<br><sub>-,-,-,4,-</sub> |  | 1.7<br><sub>-,-,-,2,-</sub> |  | 0.6<br><sub>-,-,-,2,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.1 | 0.2 | 0.5 | 4.7 |
| John Tonje (POR) | 52% | 5.8<br><sub>1,-,-,-,-</sub> | 3.2<br><sub>3,-,-,-,-</sub> |  | 1.3<br><sub>1,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>1,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.0 |
| AJ Dybantsa (WAS) | 99% | 37.1<br><sub>32,36,37,35,33</sub> | 18.4<br><sub>19,18,10,23,18</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 7.4<br><sub>5,6,9,6,5</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>4,2,6,5,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>1,3,0,1,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.1 | 0.5 | 2.6 | 29.7 |
| Anthony Davis (WAS) | 100% | 36.8<br><sub>38,-,35,33,-</sub> | 25.4<br><sub>31,-,23,15,-</sub> | 22.5 · – | 12.6<br><sub>19,-,9,16,-</sub> | 11.5 | 3.5<br><sub>3,-,3,1,-</sub> | 2.5 | 0.6<br><sub>1,-,0,1,-</sub> |  | 1.5 | 1.9 | 2.4 | 41.4 |
| Trae Young (WAS) | 99% | 35.7<br><sub>36,33,37,34,33</sub> | 19.4<br><sub>17,13,21,12,19</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>2,2,3,4,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 9.9<br><sub>12,10,9,11,6</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>0,2,5,1,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.3 | 0.2 | 3.1 | 32.0 |
| Alex Sarr (WAS) | 99% | 29.1<br><sub>18,29,28,27,31</sub> | 13.0<br><sub>5,18,11,12,9</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 6.6<br><sub>8,5,9,5,4</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>1,2,2,1,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>0,3,2,2,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.9 | 1.7 | 1.5 | 21.7 |
| Bilal Coulibaly (WAS) | 99% | 24.4<br><sub>24,20,17,26,25</sub> | 7.2<br><sub>6,6,2,8,15</sub> |  | 3.6<br><sub>3,4,2,2,6</sub> |  | 1.3<br><sub>1,0,1,0,2</sub> |  | 0.7<br><sub>0,0,0,1,3</sub> |  | 1.1 | 0.8 | 1.0 | 12.2 |
| Will Riley (WAS) | 98% | 23.4<br><sub>28,28,22,26,26</sub> | 8.6<br><sub>15,10,4,13,6</sub> |  | 2.7<br><sub>1,2,1,4,1</sub> |  | 1.5<br><sub>0,1,0,2,3</sub> |  | 0.9<br><sub>1,2,0,1,1</sub> |  | 1.0 | 0.2 | 1.0 | 12.8 |
| Tre Johnson (WAS) | 99% | 19.5<br><sub>6,20,-,13,24</sub> | 7.9<br><sub>0,9,-,3,15</sub> |  | 2.0<br><sub>0,3,-,2,3</sub> |  | 1.1<br><sub>0,2,-,0,3</sub> |  | 1.1<br><sub>0,2,-,1,3</sub> |  | 0.6 | 0.1 | 0.9 | 10.9 |
| Khris Middleton (WAS) | 97% | 15.3<br><sub>13,16,13,6,9</sub> | 4.7<br><sub>3,5,2,0,0</sub> |  | 2.2<br><sub>0,0,3,1,1</sub> |  | 1.3<br><sub>1,2,0,0,0</sub> |  | 0.4<br><sub>1,1,0,0,0</sub> |  | 0.7 | 0.1 | 0.9 | 8.2 |
| Deandre Ayton (WAS) | 52% | 14.3<br><sub>-,20,-,-,17</sub> | 4.9<br><sub>-,8,-,-,4</sub> |  | 4.7<br><sub>-,11,-,-,5</sub> |  | 0.6<br><sub>-,0,-,-,1</sub> |  | 0.0<br><sub>-,0,-,-,0</sub> |  | 0.3 | 0.5 | 0.7 | 10.2 |
| Bub Carrington (WAS) | 80% | 13.2<br><sub>14,6,15,4,6</sub> | 4.4<br><sub>9,3,8,0,0</sub> |  | 1.5<br><sub>4,1,2,1,1</sub> |  | 1.5<br><sub>1,1,0,0,0</sub> |  | 0.6<br><sub>3,1,2,0,0</sub> |  | 0.4 | 0.1 | 0.7 | 7.4 |
| Anthony Gill (WAS) | 16% | 10.1<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.8 |
| Felix Okpara (WAS) | 38% | 7.1<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 5.5 |
| Tre Mann (WAS) | 38% | 6.7<br><sub>-,-,3,-,-</sub> | 2.2<br><sub>-,-,3,-,-</sub> |  | 1.0<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,1,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 3.9 |
| John Ukomadu (WAS) | 35% | 6.7<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.3 |

</details>


### CHA @ ATL
Out: Mouhamed Gueye (ATL), Jalen Johnson (ATL), CJ McCollum (ATL), Asa Newell (ATL), Aaron Wiggins (ATL), Moussa Diabate (CHA), Kon Knueppel (CHA), Coby White (CHA)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 106.8–111.3 | CHA 38% | 2.63 / 1.61 | ATL -4.5 | 217.5 | ATL -5.5 covers 48%; o213.5 59% |
| Expected (weighted by chance each plays) | 107.8–111.1 | CHA 41% | 2.44 / 1.69 | ATL -3.5 | 218.5 | ATL -5.5 covers 44%; o213.5 61% |
| if Grayson Allen plays | 108.4–111.1 | CHA 43% | 2.35 / 1.74 | ATL -2.5 | 219.5 | ATL -5.5 covers 43%; o213.5 62% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Grayson Allen (CHA) | Questionable | 55% | 30.2 | 15.5 | 3.2 | 3.3 | 2.5 | 1.2 | 0.3 | 1.8 | 22.0 | full tables below |
| Rafael Castro (ATL) | Questionable | 55% | 8.5 | 3.6 | 1.6 | 0.8 | 0.2 | 0.3 | 0.2 | 0.4 | 5.9 | small |

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid | 99% | 35.8<br><sub>32,36,43,37,36</sub> | 20.8<br><sub>7,14,28,17,23</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 9.2<br><sub>6,8,8,16,9</sub> | 8.5<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>3,6,3,3,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 2.4<br><sub>1,3,2,2,6</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.8 | 3.7 | 33.6 |
| Brandon Miller | 99% | 34.8<br><sub>32,17,38,31,39</sub> | 24.2<br><sub>23,7,18,14,35</sub> | 21.5 · –<br><sub>o 52% · u 48%</sub> | 5.3<br><sub>13,5,2,5,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 4.1<br><sub>6,4,4,3,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>1,1,2,2,4</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.7 | 3.1 | 33.5 |
| Dennis Schroder | 91% | 28.6<br><sub>18,23,16,18,26</sub> | 12.0<br><sub>5,6,2,6,19</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>2,1,0,6,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 5.1<br><sub>2,6,4,3,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>0,2,0,0,3</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.9 | 0.2 | 2.6 | 20.3 |
| Christian Anderson | 98% | 27.7<br><sub>19,25,14,18,23</sub> | 11.4<br><sub>14,16,2,7,2</sub> |  | 3.2<br><sub>2,3,3,4,2</sub> |  | 4.0<br><sub>1,4,1,2,6</sub> |  | 1.9<br><sub>4,4,0,2,0</sub> |  | 0.8 | 0.3 | 2.0 | 18.6 |
| Grant Williams | 98% | 27.6<br><sub>20,29,13,11,26</sub> | 10.7<br><sub>6,11,5,0,20</sub> |  | 4.0<br><sub>2,4,1,1,1</sub> |  | 1.8<br><sub>1,1,0,0,1</sub> |  | 1.7<br><sub>2,3,1,0,3</sub> |  | 0.8 | 0.6 | 1.3 | 16.5 |
| Ryan Kalkbrenner | 99% | 26.5<br><sub>21,26,17,26,31</sub> | 8.0<br><sub>7,16,4,10,7</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 8.1<br><sub>10,13,6,7,9</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>0,1,0,2,6</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.6 | 1.5 | 18.1 |
| Sion James | 67% | 20.5<br><sub>3,14,-,-,9</sub> | 5.4<br><sub>0,4,-,-,4</sub> |  | 3.2<br><sub>0,2,-,-,1</sub> |  | 2.0<br><sub>0,1,-,-,3</sub> |  | 0.6<br><sub>0,1,-,-,0</sub> |  | 0.6 | 0.2 | 0.9 | 10.7 |
| Tidjane Salaun | 88% | 20.3<br><sub>14,18,12,15,15</sub> | 7.4<br><sub>9,12,6,10,6</sub> |  | 4.2<br><sub>5,3,2,2,2</sub> |  | 0.9<br><sub>0,3,1,0,0</sub> |  | 1.1<br><sub>3,4,2,2,2</sub> |  | 0.6 | 0.4 | 0.8 | 12.6 |
| Hannes Steinbach | 58% | 18.9<br><sub>-,-,-,-,14</sub> | 6.0<br><sub>-,-,-,-,6</sub> |  | 5.7<br><sub>-,-,-,-,4</sub> |  | 0.9<br><sub>-,-,-,-,1</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.6 | 0.9 | 12.6 |
| Royce O'Neale | 23% | 17.4<br><sub>-,-,-,-,-</sub> | 5.1<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.7 | 9.0 |
| Liam McNeeley | 52% | 14.8<br><sub>-,-,-,-,1</sub> | 5.7<br><sub>-,-,-,-,0</sub> |  | 2.7<br><sub>-,-,-,-,0</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 9.4 |
| PJ Hall | 26% | 9.8<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 3.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.5 | 0.8 | 7.2 |
| Kylan Boswell | 2% | 8.5 | 3.6 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.3 | 0.2 | 0.5 | 6.0 |
| Michael Ajayi | 30% | 8.5<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |

</details>

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nickeil Alexander-Walker | 99% | 35.4<br><sub>31,33,32,36,32</sub> | 24.6<br><sub>15,32,24,22,19</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>1,4,7,3,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.7<br><sub>3,4,6,2,5</sub> | 2.5<br><sub>o 62% · u 38%</sub> | 3.1<br><sub>3,5,3,3,1</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.5 | 2.4 | 31.8 |
| Dyson Daniels | 99% | 35.2<br><sub>30,35,33,34,31</sub> | 10.7<br><sub>7,12,8,6,2</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 8.1<br><sub>15,11,9,6,6</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 6.5<br><sub>11,8,7,7,6</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 0.5<br><sub>0,0,0,0,0</sub> |  | 2.9 | 0.4 | 1.6 | 25.2 |
| Onyeka Okongwu | 99% | 33.7<br><sub>28,29,26,36,26</sub> | 16.9<br><sub>18,17,9,28,21</sub> | 14.5 · –<br><sub>o 53% · u 47%</sub> | 7.8<br><sub>5,8,8,10,5</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>2,2,3,5,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>4,3,1,6,3</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.1 | 1.0 | 1.6 | 27.7 |
| Kingston Flemings | 96% | 33.1<br><sub>34,35,33,36,26</sub> | 11.9<br><sub>18,19,12,14,11</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>2,6,2,6,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 6.3<br><sub>6,3,6,8,5</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 0.9<br><sub>0,2,2,0,0</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.3 | 2.6 | 22.0 |
| Luguentz Dort | 99% | 32.0<br><sub>29,33,30,33,29</sub> | 12.8<br><sub>5,11,6,15,27</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>3,5,4,5,9</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>1,4,0,2,4</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>1,0,2,3,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.3 | 1.2 | 18.8 |
| Corey Kispert | 96% | 27.8<br><sub>19,25,31,21,29</sub> | 14.1<br><sub>7,16,15,9,16</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>2,4,3,2,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>1,2,5,2,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>1,2,2,1,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.4 | 0.2 | 1.1 | 20.1 |
| Zuby Ejiofor | 98% | 22.8<br><sub>19,20,18,18,21</sub> | 8.8<br><sub>7,9,8,12,13</sub> |  | 5.0<br><sub>4,8,3,1,9</sub> |  | 1.4<br><sub>0,1,1,0,0</sub> |  | 0.9<br><sub>0,2,1,2,2</sub> |  | 0.4 | 0.5 | 0.9 | 15.2 |
| Jock Landale | 80% | 19.2<br><sub>11,19,22,12,21</sub> | 8.1<br><sub>7,4,9,0,11</sub> |  | 4.7<br><sub>3,5,5,3,6</sub> |  | 1.6<br><sub>0,1,4,2,2</sub> |  | 0.8<br><sub>1,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.8 | 14.4 |
| RayJ Dennis | 63% | 15.0<br><sub>4,-,9,11,22</sub> | 6.4<br><sub>4,-,5,2,9</sub> |  | 2.0<br><sub>1,-,0,0,4</sub> |  | 2.5<br><sub>0,-,1,0,5</sub> |  | 0.7<br><sub>0,-,1,0,0</sub> |  | 0.5 | 0.2 | 0.9 | 10.9 |
| Jalen Wilson | 52% | 10.2<br><sub>3,-,6,-,4</sub> | 4.0<br><sub>0,-,3,-,0</sub> |  | 1.6<br><sub>0,-,1,-,0</sub> |  | 0.6<br><sub>0,-,0,-,0</sub> |  | 0.3<br><sub>0,-,1,-,0</sub> |  | 0.2 | 0.1 | 0.4 | 6.3 |
| Dorian Finney-Smith | 43% | 8.5<br><sub>4,-,-,4,-</sub> | 2.1<br><sub>0,-,-,2,-</sub> |  | 1.3<br><sub>0,-,-,1,-</sub> |  | 0.4<br><sub>0,-,-,0,-</sub> |  | 0.2<br><sub>0,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.9 |

</details>

<details><summary>if Grayson Allen plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nickeil Alexander-Walker (ATL) | 99% | 35.4<br><sub>31,33,32,36,32</sub> | 24.5<br><sub>15,32,24,22,19</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>1,4,7,3,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.7<br><sub>3,4,6,2,5</sub> | 2.5<br><sub>o 62% · u 38%</sub> | 3.1<br><sub>3,5,3,3,1</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.5 | 2.4 | 31.7 |
| Dyson Daniels (ATL) | 99% | 35.2<br><sub>30,35,33,34,31</sub> | 10.6<br><sub>7,12,8,6,2</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 8.1<br><sub>15,11,9,6,6</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 6.5<br><sub>11,8,7,7,6</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 0.5<br><sub>0,0,0,0,0</sub> |  | 2.9 | 0.4 | 1.6 | 25.3 |
| Onyeka Okongwu (ATL) | 99% | 33.6<br><sub>28,29,26,36,26</sub> | 16.8<br><sub>18,17,9,28,21</sub> | 14.5 · –<br><sub>o 53% · u 47%</sub> | 7.8<br><sub>5,8,8,10,5</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>2,2,3,5,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>4,3,1,6,3</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.1 | 1.0 | 1.6 | 27.6 |
| Kingston Flemings (ATL) | 96% | 33.1<br><sub>34,35,33,36,26</sub> | 11.9<br><sub>18,19,12,14,11</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>2,6,2,6,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 6.2<br><sub>6,3,6,8,5</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 0.8<br><sub>0,2,2,0,0</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.3 | 2.6 | 22.0 |
| Luguentz Dort (ATL) | 99% | 32.0<br><sub>29,33,30,33,29</sub> | 12.7<br><sub>5,11,6,15,27</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>3,5,4,5,9</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.7<br><sub>1,4,0,2,4</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>1,0,2,3,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.3 | 1.2 | 18.6 |
| Corey Kispert (ATL) | 96% | 27.7<br><sub>19,25,31,21,29</sub> | 14.2<br><sub>7,16,15,9,16</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>2,4,3,2,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>1,2,5,2,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>1,2,2,1,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.4 | 0.2 | 1.1 | 20.2 |
| Zuby Ejiofor (ATL) | 98% | 22.8<br><sub>19,20,18,18,21</sub> | 8.8<br><sub>7,9,8,12,13</sub> |  | 5.0<br><sub>4,8,3,1,9</sub> |  | 1.4<br><sub>0,1,1,0,0</sub> |  | 0.9<br><sub>0,2,1,2,2</sub> |  | 0.5 | 0.5 | 0.9 | 15.2 |
| Jock Landale (ATL) | 80% | 19.2<br><sub>11,19,22,12,21</sub> | 8.0<br><sub>7,4,9,0,11</sub> |  | 4.6<br><sub>3,5,5,3,6</sub> |  | 1.7<br><sub>0,1,4,2,2</sub> |  | 0.8<br><sub>1,0,0,0,0</sub> |  | 0.4 | 0.4 | 0.8 | 14.3 |
| RayJ Dennis (ATL) | 63% | 15.1<br><sub>4,-,9,11,22</sub> | 6.4<br><sub>4,-,5,2,9</sub> |  | 2.0<br><sub>1,-,0,0,4</sub> |  | 2.5<br><sub>0,-,1,0,5</sub> |  | 0.7<br><sub>0,-,1,0,0</sub> |  | 0.5 | 0.2 | 0.9 | 10.9 |
| Jalen Wilson (ATL) | 52% | 10.2<br><sub>3,-,6,-,4</sub> | 4.1<br><sub>0,-,3,-,0</sub> |  | 1.6<br><sub>0,-,1,-,0</sub> |  | 0.6<br><sub>0,-,0,-,0</sub> |  | 0.3<br><sub>0,-,1,-,0</sub> |  | 0.2 | 0.1 | 0.4 | 6.3 |
| Dorian Finney-Smith (ATL) | 43% | 8.5<br><sub>4,-,-,4,-</sub> | 2.1<br><sub>0,-,-,2,-</sub> |  | 1.2<br><sub>0,-,-,1,-</sub> |  | 0.4<br><sub>0,-,-,0,-</sub> |  | 0.2<br><sub>0,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.8 |
| Naz Reid (CHA) | 99% | 35.9<br><sub>32,36,43,37,36</sub> | 19.7<br><sub>7,14,28,17,23</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 9.3<br><sub>6,8,8,16,9</sub> | 8.5<br><sub>o 54% · u 46%</sub> | 3.3<br><sub>3,6,3,3,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 2.4<br><sub>1,3,2,2,6</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.8 | 3.4 | 32.3 |
| Brandon Miller (CHA) | 99% | 34.4<br><sub>32,17,38,31,39</sub> | 23.2<br><sub>23,7,18,14,35</sub> | 21.5 · –<br><sub>o 52% · u 48%</sub> | 5.1<br><sub>13,5,2,5,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 3.7<br><sub>6,4,4,3,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>1,1,2,2,4</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.6 | 2.8 | 32.0 |
| Grayson Allen (CHA) | 100% | 30.2<br><sub>28,36,39,36,8</sub> | 15.5<br><sub>7,28,8,22,0</sub> | 13.5 · – | 3.2<br><sub>3,1,4,6,1</sub> | 3.5 | 3.3<br><sub>5,4,2,4,1</sub> | 3.5 | 2.5<br><sub>1,5,0,5,0</sub> | 2.5 | 1.2 | 0.3 | 1.8 | 22.0 |
| Dennis Schroder (CHA) | 91% | 25.6<br><sub>18,23,16,18,26</sub> | 9.9<br><sub>5,6,2,6,19</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>2,1,0,6,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 4.2<br><sub>2,6,4,3,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 0.9<br><sub>0,2,0,0,3</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.8 | 0.2 | 2.0 | 16.9 |
| Ryan Kalkbrenner (CHA) | 99% | 24.5<br><sub>21,26,17,26,31</sub> | 7.3<br><sub>7,16,4,10,7</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 7.6<br><sub>10,13,6,7,9</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>0,1,0,2,6</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.4 | 1.3 | 16.8 |
| Grant Williams (CHA) | 98% | 24.0<br><sub>20,29,13,11,26</sub> | 9.1<br><sub>6,11,5,0,20</sub> |  | 3.4<br><sub>2,4,1,1,1</sub> |  | 1.4<br><sub>1,1,0,0,1</sub> |  | 1.4<br><sub>2,3,1,0,3</sub> |  | 0.7 | 0.6 | 1.1 | 13.9 |
| Christian Anderson (CHA) | 98% | 21.9<br><sub>19,25,14,18,23</sub> | 8.9<br><sub>14,16,2,7,2</sub> |  | 2.6<br><sub>2,3,3,4,2</sub> |  | 3.0<br><sub>1,4,1,2,6</sub> |  | 1.4<br><sub>4,4,0,2,0</sub> |  | 0.6 | 0.3 | 1.4 | 14.5 |
| Tidjane Salaun (CHA) | 88% | 17.2<br><sub>14,18,12,15,15</sub> | 6.4<br><sub>9,12,6,10,6</sub> |  | 3.6<br><sub>5,3,2,2,2</sub> |  | 0.8<br><sub>0,3,1,0,0</sub> |  | 0.9<br><sub>3,4,2,2,2</sub> |  | 0.5 | 0.4 | 0.7 | 10.8 |
| Sion James (CHA) | 67% | 16.5<br><sub>3,14,-,-,9</sub> | 4.3<br><sub>0,4,-,-,4</sub> |  | 2.6<br><sub>0,2,-,-,1</sub> |  | 1.6<br><sub>0,1,-,-,3</sub> |  | 0.5<br><sub>0,1,-,-,0</sub> |  | 0.5 | 0.2 | 0.7 | 8.5 |
| Royce O'Neale (CHA) | 23% | 16.4<br><sub>-,-,-,-,-</sub> | 4.6<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.7 | 8.2 |
| Hannes Steinbach (CHA) | 58% | 15.6<br><sub>-,-,-,-,14</sub> | 5.0<br><sub>-,-,-,-,6</sub> |  | 4.7<br><sub>-,-,-,-,4</sub> |  | 0.8<br><sub>-,-,-,-,1</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.5 | 0.8 | 10.5 |
| Liam McNeeley (CHA) | 52% | 8.9<br><sub>-,-,-,-,1</sub> | 3.3<br><sub>-,-,-,-,0</sub> |  | 1.6<br><sub>-,-,-,-,0</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.1 | 0.4 | 5.6 |
| Michael Ajayi (CHA) | 30% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.1 |
| PJ Hall (CHA) | 26% | 8.7<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.8 | 6.8 |
| Kylan Boswell (CHA) | 2% | 8.1 | 3.4 |  | 1.4 |  | 0.8 |  | 0.2 |  | 0.3 | 0.2 | 0.4 | 5.6 |

</details>


### IND @ UTA
Out: Josh Green (UTA), Darryn Peterson (UTA), Tyrese Haliburton (IND), Quenton Jackson (IND), Ben Sheppard (IND)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 121.7–113.6 | IND 72% | 1.40 / 3.52 | UTA +8.5 | 235.5 | UTA +2.5 covers 34%; o233.5 53% |
| Expected (weighted by chance each plays) | 121.0–115.2 | IND 66% | 1.53 / 2.90 | UTA +5.5 | 235.5 | UTA +2.5 covers 40%; o233.5 55% |
| if Jusuf Nurkic plays | 121.3–114.5 | IND 68% | 1.47 / 3.15 | UTA +6.5 | 235.5 | UTA +2.5 covers 38%; o233.5 55% |
| if Lauri Markkanen plays | 120.8–115.3 | IND 65% | 1.54 / 2.85 | UTA +5.5 | 235.5 | UTA +2.5 covers 41%; o233.5 55% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jusuf Nurkic (UTA) | Questionable | 55% | 23.6 | 9.0 | 9.3 | 5.3 | 0.5 | 1.1 | 0.6 | 2.1 | 23.7 | full tables below |
| Lauri Markkanen (UTA) | Questionable | 55% | 34.1 | 21.0 | 6.9 | 2.0 | 3.0 | 0.9 | 0.5 | 1.6 | 30.0 | full tables below |

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 98% | 31.3<br><sub>29,37,33,37,27</sub> | 14.6<br><sub>8,10,21,12,4</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>2,5,5,2,5</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 8.7<br><sub>6,9,10,9,9</sub> | 7.5<br><sub>o 57% · u 43%</sub> | 1.7<br><sub>0,2,3,2,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.1 | 2.3 | 26.3 |
| Pascal Siakam | 99% | 30.5<br><sub>23,36,36,36,25</sub> | 22.9<br><sub>14,18,24,22,20</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>2,1,5,5,8</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>2,3,3,2,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>1,1,2,2,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.5 | 1.9 | 31.7 |
| Aaron Nesmith | 97% | 29.1<br><sub>23,33,31,33,26</sub> | 16.3<br><sub>13,22,16,23,24</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>1,2,4,4,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>2,1,2,5,2</sub> |  | 2.2<br><sub>3,3,3,4,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.9 | 0.4 | 1.4 | 22.6 |
| Kelly Oubre Jr. | 98% | 25.9<br><sub>30,24,26,29,26</sub> | 13.1<br><sub>33,9,12,11,6</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>2,3,1,3,7</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.2<br><sub>1,0,2,0,0</sub> |  | 1.5<br><sub>8,0,1,1,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.7 | 0.9 | 18.2 |
| Ivica Zubac | 98% | 25.9<br><sub>24,28,29,25,27</sub> | 12.3<br><sub>7,16,16,8,13</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 10.0<br><sub>8,10,13,9,8</sub> | 10.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>2,2,1,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.7 | 1.4 | 24.3 |
| Obi Toppin | 98% | 19.3<br><sub>24,21,17,20,23</sub> | 11.4<br><sub>15,9,16,12,25</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>4,1,7,5,5</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.8<br><sub>2,2,2,3,0</sub> |  | 1.7<br><sub>3,3,4,2,5</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.3 | 0.9 | 17.3 |
| T.J. McConnell | 80% | 17.1<br><sub>16,16,16,-,21</sub> | 9.8<br><sub>8,6,13,-,6</sub> |  | 2.4<br><sub>3,1,2,-,4</sub> |  | 5.7<br><sub>7,3,6,-,8</sub> |  | 0.2<br><sub>0,0,0,-,0</sub> |  | 1.1 | 0.2 | 1.4 | 17.9 |
| Blake Wesley | 72% | 16.9<br><sub>-,-,16,19,27</sub> | 5.4<br><sub>-,-,7,3,2</sub> |  | 2.1<br><sub>-,-,1,3,5</sub> |  | 3.1<br><sub>-,-,1,6,6</sub> |  | 0.3<br><sub>-,-,1,1,0</sub> |  | 0.8 | 0.2 | 1.1 | 10.6 |
| Jalen Slawson | 98% | 12.5<br><sub>21,27,13,16,8</sub> | 3.8<br><sub>5,8,0,6,0</sub> |  | 2.8<br><sub>7,9,2,2,1</sub> |  | 1.5<br><sub>4,4,1,2,0</sub> |  | 0.3<br><sub>1,1,0,2,0</sub> |  | 0.8 | 0.6 | 0.6 | 8.1 |
| Johnny Furphy | 97% | 11.0<br><sub>-,-,7,10,10</sub> | 3.4<br><sub>-,-,0,4,2</sub> |  | 2.6<br><sub>-,-,3,2,1</sub> |  | 0.9<br><sub>-,-,0,1,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.5 | 0.2 | 0.5 | 7.0 |
| Larry Nance Jr. | 86% | 10.2<br><sub>10,-,16,5,11</sub> | 4.2<br><sub>2,-,7,7,4</sub> |  | 2.2<br><sub>1,-,3,1,0</sub> |  | 0.8<br><sub>1,-,2,0,0</sub> |  | 0.4<br><sub>0,-,1,1,0</sub> |  | 0.5 | 0.2 | 0.4 | 7.1 |
| Jay Huff | 80% | 9.3<br><sub>10,10,-,10,5</sub> | 4.5<br><sub>5,0,-,0,2</sub> |  | 1.8<br><sub>3,1,-,2,1</sub> |  | 0.7<br><sub>0,1,-,0,0</sub> |  | 0.4<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.5 | 0.4 | 7.0 |
| Braden Smith | 72% | 9.2<br><sub>-,6,-,-,-</sub> | 2.8<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,1,-,-,-</sub> |  | 2.1<br><sub>-,1,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.5 | 0.1 | 0.6 | 5.9 |
| Jarace Walker | 58% | 8.8<br><sub>10,1,-,-,4</sub> | 4.0<br><sub>6,0,-,-,3</sub> |  | 2.1<br><sub>2,0,-,-,1</sub> |  | 1.1<br><sub>2,0,-,-,0</sub> |  | 0.4<br><sub>0,0,-,-,1</sub> |  | 0.4 | 0.2 | 0.5 | 7.3 |
| Kobe Brown | 52% | 7.9<br><sub>-,1,-,-,-</sub> | 3.2<br><sub>-,2,-,-,-</sub> |  | 1.5<br><sub>-,1,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.5 |

</details>

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 35.2<br><sub>38,28,27,36,37</sub> | 23.0<br><sub>25,17,9,21,17</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>2,2,1,6,6</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 7.8<br><sub>8,2,5,12,17</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>3,4,0,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.2 | 3.4 | 34.8 |
| Ace Bailey | 99% | 33.0<br><sub>33,30,30,34,31</sub> | 16.9<br><sub>17,14,18,24,22</sub> | 13.5 · –<br><sub>o 54% · u 46%</sub> | 5.2<br><sub>3,1,3,4,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>2,1,5,0,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>3,1,3,5,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.9 | 1.8 | 24.3 |
| Brice Sensabaugh | 99% | 26.9<br><sub>22,25,21,19,24</sub> | 15.9<br><sub>6,13,20,9,8</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>6,13,1,2,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>0,0,3,0,0</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 2.4<br><sub>1,1,3,1,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.3 | 1.6 | 22.5 |
| Jaxson Hayes | 98% | 26.3<br><sub>21,16,18,28,20</sub> | 10.8<br><sub>16,2,1,19,11</sub> |  | 7.4<br><sub>3,2,5,7,6</sub> |  | 1.9<br><sub>2,1,0,5,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.1 | 1.3 | 20.1 |
| Jaren Jackson Jr. | 98% | 24.3<br><sub>17,16,17,21,19</sub> | 16.0<br><sub>13,12,17,10,8</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>4,1,2,7,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>2,1,0,2,1</sub> |  | 1.3<br><sub>1,1,1,0,0</sub> |  | 1.0 | 1.0 | 1.8 | 22.8 |
| Svi Mykhailiuk | 88% | 24.0<br><sub>25,21,18,22,22</sub> | 9.1<br><sub>6,3,6,3,6</sub> |  | 2.8<br><sub>1,1,0,3,1</sub> |  | 2.1<br><sub>2,2,0,3,3</sub> |  | 1.6<br><sub>0,1,2,1,2</sub> |  | 0.6 | 0.1 | 0.9 | 14.0 |
| Josh Okogie | 99% | 19.4<br><sub>6,11,13,14,17</sub> | 5.1<br><sub>0,5,9,0,3</sub> |  | 3.3<br><sub>1,2,4,4,3</sub> |  | 1.1<br><sub>2,0,0,0,1</sub> |  | 0.6<br><sub>0,1,1,0,1</sub> |  | 1.0 | 0.3 | 0.7 | 9.5 |
| Mo Bamba | 47% | 18.1<br><sub>-,6,-,-,-</sub> | 5.8<br><sub>-,0,-,-,-</sub> |  | 6.2<br><sub>-,0,-,-,-</sub> |  | 0.9<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.4 | 1.4 | 0.8 | 12.9 |
| Isaiah Collier | 52% | 18.0<br><sub>-,16,21,-,-</sub> | 8.2<br><sub>-,5,8,-,-</sub> |  | 2.5<br><sub>-,1,2,-,-</sub> |  | 4.5<br><sub>-,4,1,-,-</sub> |  | 0.5<br><sub>-,0,2,-,-</sub> |  | 0.7 | 0.2 | 1.6 | 15.3 |
| Cam Thomas | 98% | 17.8<br><sub>12,16,23,12,13</sub> | 10.6<br><sub>10,7,19,5,16</sub> |  | 2.0<br><sub>2,2,4,1,4</sub> |  | 2.5<br><sub>2,7,5,0,1</sub> |  | 1.0<br><sub>2,0,3,1,2</sub> |  | 0.4 | 0.1 | 1.1 | 15.1 |
| Kyle Filipowski | 52% | 15.6<br><sub>-,7,-,-,-</sub> | 7.6<br><sub>-,1,-,-,-</sub> |  | 5.4<br><sub>-,0,-,-,-</sub> |  | 1.6<br><sub>-,0,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.6 | 0.3 | 1.0 | 14.5 |

</details>

<details><summary>if Lauri Markkanen plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard (IND) | 98% | 31.4<br><sub>29,37,33,37,27</sub> | 14.7<br><sub>8,10,21,12,4</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>2,5,5,2,5</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 8.7<br><sub>6,9,10,9,9</sub> | 7.5<br><sub>o 57% · u 43%</sub> | 1.7<br><sub>0,2,3,2,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.1 | 2.3 | 26.4 |
| Pascal Siakam (IND) | 99% | 30.5<br><sub>23,36,36,36,25</sub> | 23.0<br><sub>14,18,24,22,20</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>2,1,5,5,8</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>2,3,3,2,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>1,1,2,2,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.5 | 1.9 | 31.7 |
| Aaron Nesmith (IND) | 97% | 29.2<br><sub>23,33,31,33,26</sub> | 16.2<br><sub>13,22,16,23,24</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>1,2,4,4,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>2,1,2,5,2</sub> |  | 2.2<br><sub>3,3,3,4,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.9 | 0.4 | 1.4 | 22.5 |
| Kelly Oubre Jr. (IND) | 98% | 26.0<br><sub>30,24,26,29,26</sub> | 13.1<br><sub>33,9,12,11,6</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>2,3,1,3,7</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.2<br><sub>1,0,2,0,0</sub> |  | 1.5<br><sub>8,0,1,1,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.7 | 0.9 | 18.2 |
| Ivica Zubac (IND) | 98% | 25.8<br><sub>24,28,29,25,27</sub> | 12.2<br><sub>7,16,16,8,13</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 9.9<br><sub>8,10,13,9,8</sub> | 10.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>2,2,1,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.7 | 1.4 | 24.1 |
| Obi Toppin (IND) | 98% | 19.4<br><sub>24,21,17,20,23</sub> | 11.4<br><sub>15,9,16,12,25</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>4,1,7,5,5</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.8<br><sub>2,2,2,3,0</sub> |  | 1.7<br><sub>3,3,4,2,5</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.3 | 1.0 | 17.2 |
| T.J. McConnell (IND) | 80% | 17.0<br><sub>16,16,16,-,21</sub> | 9.7<br><sub>8,6,13,-,6</sub> |  | 2.4<br><sub>3,1,2,-,4</sub> |  | 5.7<br><sub>7,3,6,-,8</sub> |  | 0.2<br><sub>0,0,0,-,0</sub> |  | 1.1 | 0.2 | 1.4 | 17.8 |
| Blake Wesley (IND) | 72% | 16.9<br><sub>-,-,16,19,27</sub> | 5.4<br><sub>-,-,7,3,2</sub> |  | 2.1<br><sub>-,-,1,3,5</sub> |  | 3.1<br><sub>-,-,1,6,6</sub> |  | 0.4<br><sub>-,-,1,1,0</sub> |  | 0.8 | 0.2 | 1.1 | 10.6 |
| Jalen Slawson (IND) | 98% | 12.5<br><sub>21,27,13,16,8</sub> | 3.8<br><sub>5,8,0,6,0</sub> |  | 2.9<br><sub>7,9,2,2,1</sub> |  | 1.5<br><sub>4,4,1,2,0</sub> |  | 0.3<br><sub>1,1,0,2,0</sub> |  | 0.8 | 0.6 | 0.6 | 8.2 |
| Johnny Furphy (IND) | 97% | 10.9<br><sub>-,-,7,10,10</sub> | 3.4<br><sub>-,-,0,4,2</sub> |  | 2.6<br><sub>-,-,3,2,1</sub> |  | 0.9<br><sub>-,-,0,1,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.5 | 0.2 | 0.5 | 6.9 |
| Larry Nance Jr. (IND) | 86% | 10.1<br><sub>10,-,16,5,11</sub> | 4.1<br><sub>2,-,7,7,4</sub> |  | 2.2<br><sub>1,-,3,1,0</sub> |  | 0.8<br><sub>1,-,2,0,0</sub> |  | 0.4<br><sub>0,-,1,1,0</sub> |  | 0.5 | 0.2 | 0.4 | 7.0 |
| Jay Huff (IND) | 80% | 9.3<br><sub>10,10,-,10,5</sub> | 4.5<br><sub>5,0,-,0,2</sub> |  | 1.8<br><sub>3,1,-,2,1</sub> |  | 0.7<br><sub>0,1,-,0,0</sub> |  | 0.5<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.6 | 0.4 | 7.0 |
| Braden Smith (IND) | 72% | 9.1<br><sub>-,6,-,-,-</sub> | 2.8<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,1,-,-,-</sub> |  | 2.1<br><sub>-,1,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.5 | 0.2 | 0.6 | 5.9 |
| Jarace Walker (IND) | 58% | 8.8<br><sub>10,1,-,-,4</sub> | 4.0<br><sub>6,0,-,-,3</sub> |  | 2.2<br><sub>2,0,-,-,1</sub> |  | 1.1<br><sub>2,0,-,-,0</sub> |  | 0.4<br><sub>0,0,-,-,1</sub> |  | 0.4 | 0.2 | 0.5 | 7.3 |
| Kobe Brown (IND) | 52% | 7.9<br><sub>-,1,-,-,-</sub> | 3.2<br><sub>-,2,-,-,-</sub> |  | 1.5<br><sub>-,1,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.4 |
| Keyonte George (UTA) | 99% | 34.9<br><sub>38,28,27,36,37</sub> | 20.7<br><sub>25,17,9,21,17</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>2,2,1,6,6</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 7.5<br><sub>8,2,5,12,17</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>3,4,0,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.2 | 3.2 | 32.2 |
| Lauri Markkanen (UTA) | 100% | 34.1<br><sub>35,26,27,35,40</sub> | 21.0<br><sub>19,11,13,20,30</sub> | 19.5 · – | 6.9<br><sub>5,6,4,9,5</sub> | 6.5 | 2.0<br><sub>0,2,3,2,1</sub> | 1.5 | 3.0<br><sub>4,3,3,3,7</sub> | 3.5 | 0.9 | 0.5 | 1.6 | 30.0 |
| Ace Bailey (UTA) | 99% | 31.5<br><sub>33,30,30,34,31</sub> | 15.4<br><sub>17,14,18,24,22</sub> | 13.5 · –<br><sub>o 54% · u 46%</sub> | 4.8<br><sub>3,1,3,4,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>2,1,5,0,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>3,1,3,5,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.8 | 1.7 | 22.2 |
| Brice Sensabaugh (UTA) | 99% | 23.4<br><sub>22,25,21,19,24</sub> | 13.0<br><sub>6,13,20,9,8</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>6,13,1,2,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>0,0,3,0,0</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 2.0<br><sub>1,1,3,1,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.2 | 1.4 | 18.7 |
| Jaxson Hayes (UTA) | 98% | 22.5<br><sub>21,16,18,28,20</sub> | 8.9<br><sub>16,2,1,19,11</sub> |  | 6.3<br><sub>3,2,5,7,6</sub> |  | 1.6<br><sub>2,1,0,5,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.0 | 1.1 | 16.8 |
| Jaren Jackson Jr. (UTA) | 98% | 21.3<br><sub>17,16,17,21,19</sub> | 13.2<br><sub>13,12,17,10,8</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>4,1,2,7,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>2,1,0,2,1</sub> |  | 1.1<br><sub>1,1,1,0,0</sub> |  | 0.9 | 0.9 | 1.6 | 19.3 |
| Svi Mykhailiuk (UTA) | 88% | 21.2<br><sub>25,21,18,22,22</sub> | 7.6<br><sub>6,3,6,3,6</sub> |  | 2.4<br><sub>1,1,0,3,1</sub> |  | 1.8<br><sub>2,2,0,3,3</sub> |  | 1.3<br><sub>0,1,2,1,2</sub> |  | 0.5 | 0.1 | 0.9 | 11.8 |
| Cam Thomas (UTA) | 98% | 15.4<br><sub>12,16,23,12,13</sub> | 8.6<br><sub>10,7,19,5,16</sub> |  | 1.7<br><sub>2,2,4,1,4</sub> |  | 2.2<br><sub>2,7,5,0,1</sub> |  | 0.8<br><sub>2,0,3,1,2</sub> |  | 0.4 | 0.1 | 1.0 | 12.5 |
| Josh Okogie (UTA) | 99% | 15.2<br><sub>6,11,13,14,17</sub> | 4.0<br><sub>0,5,9,0,3</sub> |  | 2.6<br><sub>1,2,4,4,3</sub> |  | 0.9<br><sub>2,0,0,0,1</sub> |  | 0.4<br><sub>0,1,1,0,1</sub> |  | 0.8 | 0.2 | 0.6 | 7.5 |
| Isaiah Collier (UTA) | 52% | 14.8<br><sub>-,16,21,-,-</sub> | 6.4<br><sub>-,5,8,-,-</sub> |  | 2.1<br><sub>-,1,2,-,-</sub> |  | 3.7<br><sub>-,4,1,-,-</sub> |  | 0.3<br><sub>-,0,2,-,-</sub> |  | 0.6 | 0.2 | 1.3 | 12.2 |
| Mo Bamba (UTA) | 47% | 13.0<br><sub>-,6,-,-,-</sub> | 4.0<br><sub>-,0,-,-,-</sub> |  | 4.5<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.3 | 1.0 | 0.6 | 9.1 |
| Kyle Filipowski (UTA) | 52% | 11.8<br><sub>-,7,-,-,-</sub> | 5.9<br><sub>-,1,-,-,-</sub> |  | 4.0<br><sub>-,0,-,-,-</sub> |  | 1.2<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.5 | 0.2 | 0.8 | 11.1 |

</details>

<details><summary>if Jusuf Nurkic plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard (IND) | 98% | 31.4<br><sub>29,37,33,37,27</sub> | 14.6<br><sub>8,10,21,12,4</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>2,5,5,2,5</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 8.7<br><sub>6,9,10,9,9</sub> | 7.5<br><sub>o 57% · u 43%</sub> | 1.7<br><sub>0,2,3,2,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.1 | 2.3 | 26.2 |
| Pascal Siakam (IND) | 99% | 30.4<br><sub>23,36,36,36,25</sub> | 23.0<br><sub>14,18,24,22,20</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>2,1,5,5,8</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>2,3,3,2,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>1,1,2,2,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.5 | 1.9 | 31.8 |
| Aaron Nesmith (IND) | 97% | 29.1<br><sub>23,33,31,33,26</sub> | 16.2<br><sub>13,22,16,23,24</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>1,2,4,4,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>2,1,2,5,2</sub> |  | 2.2<br><sub>3,3,3,4,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.9 | 0.4 | 1.4 | 22.5 |
| Kelly Oubre Jr. (IND) | 98% | 25.9<br><sub>30,24,26,29,26</sub> | 13.1<br><sub>33,9,12,11,6</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>2,3,1,3,7</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.2<br><sub>1,0,2,0,0</sub> |  | 1.5<br><sub>8,0,1,1,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.7 | 0.9 | 18.2 |
| Ivica Zubac (IND) | 98% | 25.8<br><sub>24,28,29,25,27</sub> | 12.3<br><sub>7,16,16,8,13</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 9.9<br><sub>8,10,13,9,8</sub> | 10.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>2,2,1,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.7 | 1.4 | 24.1 |
| Obi Toppin (IND) | 98% | 19.3<br><sub>24,21,17,20,23</sub> | 11.5<br><sub>15,9,16,12,25</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>4,1,7,5,5</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.8<br><sub>2,2,2,3,0</sub> |  | 1.7<br><sub>3,3,4,2,5</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.3 | 0.9 | 17.2 |
| Blake Wesley (IND) | 72% | 17.1<br><sub>-,-,16,19,27</sub> | 5.4<br><sub>-,-,7,3,2</sub> |  | 2.1<br><sub>-,-,1,3,5</sub> |  | 3.1<br><sub>-,-,1,6,6</sub> |  | 0.3<br><sub>-,-,1,1,0</sub> |  | 0.8 | 0.2 | 1.1 | 10.7 |
| T.J. McConnell (IND) | 80% | 17.0<br><sub>16,16,16,-,21</sub> | 9.8<br><sub>8,6,13,-,6</sub> |  | 2.4<br><sub>3,1,2,-,4</sub> |  | 5.7<br><sub>7,3,6,-,8</sub> |  | 0.2<br><sub>0,0,0,-,0</sub> |  | 1.1 | 0.2 | 1.4 | 17.9 |
| Jalen Slawson (IND) | 98% | 12.7<br><sub>21,27,13,16,8</sub> | 3.9<br><sub>5,8,0,6,0</sub> |  | 2.9<br><sub>7,9,2,2,1</sub> |  | 1.5<br><sub>4,4,1,2,0</sub> |  | 0.3<br><sub>1,1,0,2,0</sub> |  | 0.8 | 0.6 | 0.6 | 8.2 |
| Johnny Furphy (IND) | 97% | 10.9<br><sub>-,-,7,10,10</sub> | 3.4<br><sub>-,-,0,4,2</sub> |  | 2.6<br><sub>-,-,3,2,1</sub> |  | 0.9<br><sub>-,-,0,1,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.5 | 0.2 | 0.5 | 6.9 |
| Larry Nance Jr. (IND) | 86% | 10.2<br><sub>10,-,16,5,11</sub> | 4.2<br><sub>2,-,7,7,4</sub> |  | 2.2<br><sub>1,-,3,1,0</sub> |  | 0.8<br><sub>1,-,2,0,0</sub> |  | 0.4<br><sub>0,-,1,1,0</sub> |  | 0.5 | 0.2 | 0.4 | 7.1 |
| Jay Huff (IND) | 80% | 9.3<br><sub>10,10,-,10,5</sub> | 4.5<br><sub>5,0,-,0,2</sub> |  | 1.8<br><sub>3,1,-,2,1</sub> |  | 0.6<br><sub>0,1,-,0,0</sub> |  | 0.4<br><sub>0,0,-,0,0</sub> |  | 0.3 | 0.6 | 0.4 | 7.0 |
| Braden Smith (IND) | 72% | 9.1<br><sub>-,6,-,-,-</sub> | 2.7<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,1,-,-,-</sub> |  | 2.1<br><sub>-,1,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.5 | 0.2 | 0.6 | 5.9 |
| Jarace Walker (IND) | 58% | 8.8<br><sub>10,1,-,-,4</sub> | 4.1<br><sub>6,0,-,-,3</sub> |  | 2.2<br><sub>2,0,-,-,1</sub> |  | 1.1<br><sub>2,0,-,-,0</sub> |  | 0.4<br><sub>0,0,-,-,1</sub> |  | 0.4 | 0.2 | 0.5 | 7.3 |
| Kobe Brown (IND) | 52% | 7.9<br><sub>-,1,-,-,-</sub> | 3.2<br><sub>-,2,-,-,-</sub> |  | 1.5<br><sub>-,1,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.5 |
| Keyonte George (UTA) | 99% | 35.2<br><sub>38,28,27,36,37</sub> | 22.2<br><sub>25,17,9,21,17</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>2,2,1,6,6</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 7.4<br><sub>8,2,5,12,17</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>3,4,0,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.2 | 3.3 | 33.4 |
| Ace Bailey (UTA) | 99% | 32.1<br><sub>33,30,30,34,31</sub> | 16.1<br><sub>17,14,18,24,22</sub> | 13.5 · –<br><sub>o 54% · u 46%</sub> | 4.9<br><sub>3,1,3,4,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>2,1,5,0,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>3,1,3,5,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.8 | 1.8 | 22.9 |
| Brice Sensabaugh (UTA) | 99% | 26.1<br><sub>22,25,21,19,24</sub> | 15.5<br><sub>6,13,20,9,8</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>6,13,1,2,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>0,0,3,0,0</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 2.4<br><sub>1,1,3,1,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.2 | 1.7 | 21.5 |
| Jaxson Hayes (UTA) | 98% | 24.3<br><sub>21,16,18,28,20</sub> | 10.0<br><sub>16,2,1,19,11</sub> |  | 6.6<br><sub>3,2,5,7,6</sub> |  | 1.7<br><sub>2,1,0,5,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.0 | 1.3 | 18.3 |
| Jusuf Nurkic (UTA) | 100% | 23.6<br><sub>21,22,26,20,17</sub> | 9.0<br><sub>2,6,9,4,6</sub> |  | 9.3<br><sub>9,5,12,8,2</sub> |  | 5.3<br><sub>6,2,8,6,6</sub> |  | 0.5<br><sub>0,0,1,0,0</sub> |  | 1.1 | 0.6 | 2.1 | 23.7 |
| Jaren Jackson Jr. (UTA) | 98% | 23.0<br><sub>17,16,17,21,19</sub> | 14.9<br><sub>13,12,17,10,8</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>4,1,2,7,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>2,1,0,2,1</sub> |  | 1.2<br><sub>1,1,1,0,0</sub> |  | 1.0 | 1.0 | 1.9 | 21.0 |
| Svi Mykhailiuk (UTA) | 88% | 22.2<br><sub>25,21,18,22,22</sub> | 8.3<br><sub>6,3,6,3,6</sub> |  | 2.4<br><sub>1,1,0,3,1</sub> |  | 1.7<br><sub>2,2,0,3,3</sub> |  | 1.5<br><sub>0,1,2,1,2</sub> |  | 0.6 | 0.1 | 0.9 | 12.4 |
| Josh Okogie (UTA) | 99% | 16.9<br><sub>6,11,13,14,17</sub> | 4.4<br><sub>0,5,9,0,3</sub> |  | 2.7<br><sub>1,2,4,4,3</sub> |  | 0.9<br><sub>2,0,0,0,1</sub> |  | 0.5<br><sub>0,1,1,0,1</sub> |  | 0.9 | 0.3 | 0.7 | 8.1 |
| Cam Thomas (UTA) | 98% | 16.5<br><sub>12,16,23,12,13</sub> | 9.3<br><sub>10,7,19,5,16</sub> |  | 1.8<br><sub>2,2,4,1,4</sub> |  | 2.3<br><sub>2,7,5,0,1</sub> |  | 0.9<br><sub>2,0,3,1,2</sub> |  | 0.4 | 0.1 | 1.1 | 13.5 |
| Isaiah Collier (UTA) | 52% | 16.1<br><sub>-,16,21,-,-</sub> | 7.4<br><sub>-,5,8,-,-</sub> |  | 2.2<br><sub>-,1,2,-,-</sub> |  | 4.0<br><sub>-,4,1,-,-</sub> |  | 0.4<br><sub>-,0,2,-,-</sub> |  | 0.6 | 0.2 | 1.4 | 13.6 |
| Mo Bamba (UTA) | 47% | 14.1<br><sub>-,6,-,-,-</sub> | 4.5<br><sub>-,0,-,-,-</sub> |  | 4.8<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.3 | 1.1 | 0.6 | 10.0 |
| Kyle Filipowski (UTA) | 52% | 13.6<br><sub>-,7,-,-,-</sub> | 6.9<br><sub>-,1,-,-,-</sub> |  | 4.6<br><sub>-,0,-,-,-</sub> |  | 1.4<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.6 | 0.3 | 0.9 | 12.9 |

</details>


### NOP @ BKN
Out: Chaney Johnson (BKN), Drake Powell (BKN), Ben Saraf (BKN), Nolan Traore (BKN), Jaron Pierre Jr. (NOP)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Michael Porter Jr. PR under 25.5 | NOP @ BKN | draftkings | 1.93 | 1.93 | 1.58 | 63.3% | 48.3% | 51.7% | +0.0% | +22.5% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.4–113.3 | NOP 41% | 2.41 / 1.71 | BKN -3.5 | 223.5 | BKN -2.5 covers 53%; o225.5 46% |
| Expected (weighted by chance each plays) | 110.4–113.4 | NOP 41% | 2.42 / 1.71 | BKN -3.5 | 224.5 | BKN -2.5 covers 53%; o225.5 47% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bennedict Mathurin (NOP) | Questionable | 55% | 11.1 | 4.9 | 1.7 | 0.9 | 0.3 | 0.4 | 0.1 | 0.7 | 7.5 | small |
| Karlo Matkovic (NOP) | Questionable | 55% | 9.1 | 3.1 | 2.0 | 0.5 | 0.2 | 0.3 | 0.4 | 0.5 | 5.5 | small |

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson | 97% | 33.4<br><sub>36,36,40,29,-</sub> | 21.9<br><sub>28,20,17,8,-</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 5.5<br><sub>5,6,4,3,-</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>2,3,3,0,-</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 0.4<br><sub>0,0,1,0,-</sub> |  | 1.4 | 0.9 | 2.5 | 30.8 |
| Jeremiah Fears | 99% | 32.0<br><sub>29,34,37,36,39</sub> | 15.0<br><sub>12,8,12,16,24</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>5,7,3,3,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.2<br><sub>5,5,2,5,6</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.2<br><sub>1,0,2,0,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.5 | 0.5 | 2.5 | 24.4 |
| Michael Porter Jr. | 98% | 31.9<br><sub>31,31,30,31,28</sub> | 17.6<br><sub>15,24,12,11,11</sub> | 19.5 · –<br><sub>o 44% · u 56%</sub> | 6.3<br><sub>5,6,11,10,9</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>1,3,3,4,1</sub> |  | 2.5<br><sub>3,4,0,2,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.4 | 1.7 | 25.9 |
| Jalen Green | 99% | 30.1<br><sub>29,34,32,34,35</sub> | 15.1<br><sub>18,23,15,16,19</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>2,5,5,4,0</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 3.3<br><sub>6,4,5,5,1</sub> | 4.5<br><sub>o 38% · u 62%</sub> | 1.8<br><sub>3,2,3,2,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.3 | 2.1 | 22.0 |
| Saddiq Bey | 99% | 26.0<br><sub>24,23,17,26,31</sub> | 12.4<br><sub>15,16,8,13,16</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>5,3,2,4,6</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>1,2,0,1,2</sub> |  | 1.7<br><sub>2,2,1,3,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.2 | 0.9 | 18.2 |
| Derik Queen | 99% | 21.2<br><sub>18,16,24,16,25</sub> | 10.0<br><sub>6,4,8,2,7</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 6.2<br><sub>5,5,10,4,6</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>1,2,1,3,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.3<br><sub>0,0,0,0,1</sub> |  | 1.1 | 1.0 | 2.1 | 18.5 |
| Yves Missi | 99% | 18.7<br><sub>20,19,19,23,19</sub> | 5.5<br><sub>4,9,9,7,2</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 6.0<br><sub>1,4,9,6,6</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>0,3,1,0,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.1 | 0.8 | 12.5 |
| Herbert Jones | 99% | 16.8<br><sub>29,22,9,12,17</sub> | 4.4<br><sub>9,3,0,3,5</sub> |  | 1.9<br><sub>3,0,0,1,2</sub> |  | 1.2<br><sub>0,0,1,2,0</sub> |  | 0.5<br><sub>1,1,0,1,1</sub> |  | 0.9 | 0.3 | 0.7 | 7.4 |
| Bryce McGowens | 88% | 16.7<br><sub>7,-,23,14,23</sub> | 6.4<br><sub>0,-,13,2,9</sub> |  | 1.8<br><sub>1,-,3,3,1</sub> |  | 1.2<br><sub>2,-,3,1,1</sub> |  | 0.5<br><sub>0,-,1,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 9.3 |
| Trendon Watford | 97% | 16.6<br><sub>15,13,-,20,22</sub> | 5.5<br><sub>6,4,-,12,5</sub> |  | 3.2<br><sub>3,1,-,3,6</sub> |  | 1.4<br><sub>1,0,-,0,3</sub> |  | 0.3<br><sub>2,1,-,2,0</sub> |  | 0.5 | 0.4 | 1.0 | 10.1 |
| DeAndre Jordan | 48% | 8.6<br><sub>-,7,-,-,1</sub> | 2.1<br><sub>-,1,-,-,0</sub> |  | 3.0<br><sub>-,1,-,-,0</sub> |  | 0.5<br><sub>-,1,-,-,0</sub> |  | 0.0<br><sub>-,0,-,-,0</sub> |  | 0.2 | 0.3 | 0.4 | 5.5 |
| Terance Mann | 48% | 7.6<br><sub>-,6,10,-,-</sub> | 1.9<br><sub>-,0,2,-,-</sub> |  | 1.0<br><sub>-,0,1,-,-</sub> |  | 0.7<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.6 |

</details>

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 32.4<br><sub>35,37,38,22,39</sub> | 20.6<br><sub>28,24,15,10,19</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 7.2<br><sub>5,9,8,5,14</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>3,3,8,1,5</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>2,3,2,1,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.2 | 3.1 | 32.2 |
| Trey Murphy III | 99% | 31.9<br><sub>33,35,33,-,35</sub> | 16.4<br><sub>19,13,22,-,13</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 4.9<br><sub>5,5,0,-,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.8<br><sub>3,2,2,-,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>4,3,5,-,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.3 | 0.4 | 1.4 | 24.2 |
| Mikel Brown Jr. | 99% | 28.6<br><sub>31,32,32,-,36</sub> | 16.1<br><sub>21,20,20,-,12</sub> | 18.5 · –<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>2,2,8,-,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 4.1<br><sub>1,4,4,-,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>5,4,4,-,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.1 | 2.2 | 22.9 |
| Day'Ron Sharpe | 99% | 24.9<br><sub>34,27,27,-,24</sub> | 10.1<br><sub>9,9,11,-,7</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 8.4<br><sub>11,13,6,-,7</sub> | 9.5<br><sub>o 43% · u 57%</sub> | 3.5<br><sub>6,4,2,-,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 0.3<br><sub>0,0,1,-,0</sub> |  | 1.2 | 1.2 | 1.5 | 21.9 |
| Danny Wolf | 98% | 21.8<br><sub>32,20,21,25,22</sub> | 8.5<br><sub>10,5,5,8,7</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 5.5<br><sub>4,7,3,10,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>2,2,1,3,0</sub> |  | 1.3<br><sub>2,1,1,2,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.6 | 0.6 | 1.2 | 16.1 |
| Egor Demin | 99% | 21.5<br><sub>21,-,25,30,21</sub> | 10.8<br><sub>16,-,17,19,11</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>0,-,6,2,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>2,-,4,2,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>4,-,5,3,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.8 | 0.3 | 1.7 | 16.0 |
| Jordan Poole | 98% | 14.9<br><sub>16,20,16,18,9</sub> | 8.3<br><sub>8,8,3,17,5</sub> |  | 1.5<br><sub>2,2,1,3,1</sub> |  | 1.8<br><sub>0,0,1,2,2</sub> |  | 1.2<br><sub>2,2,1,2,1</sub> |  | 0.4 | 0.2 | 1.2 | 11.6 |
| Noah Clowney | 99% | 14.0<br><sub>19,27,9,24,4</sub> | 5.5<br><sub>3,6,0,7,0</sub> |  | 2.5<br><sub>3,7,1,4,3</sub> |  | 0.9<br><sub>0,3,0,4,0</sub> |  | 0.7<br><sub>1,1,0,1,0</sub> |  | 0.4 | 0.4 | 0.6 | 8.9 |
| Moritz Wagner | 98% | 13.1<br><sub>-,6,13,17,11</sub> | 7.3<br><sub>-,2,5,9,4</sub> |  | 3.3<br><sub>-,1,6,5,2</sub> |  | 1.4<br><sub>-,0,4,3,2</sub> |  | 0.7<br><sub>-,0,0,2,0</sub> |  | 0.5 | 0.2 | 0.9 | 11.9 |
| Grant Nelson | 98% | 13.1<br><sub>14,15,9,24,13</sub> | 3.1<br><sub>2,4,4,4,3</sub> |  | 2.8<br><sub>6,3,1,2,2</sub> |  | 2.2<br><sub>4,3,1,7,2</sub> |  | 0.0<br><sub>0,1,0,0,0</sub> |  | 0.4 | 0.8 | 0.6 | 8.1 |
| Tyler Bilodeau | 58% | 12.6<br><sub>-,-,-,32,17</sub> | 4.5<br><sub>-,-,-,19,6</sub> |  | 2.8<br><sub>-,-,-,6,3</sub> |  | 0.8<br><sub>-,-,-,4,0</sub> |  | 0.6<br><sub>-,-,-,4,2</sub> |  | 0.4 | 0.4 | 0.5 | 8.2 |
| Keon Ellis | 76% | 11.8<br><sub>4,21,18,22,-</sub> | 3.5<br><sub>2,6,3,13,-</sub> |  | 1.2<br><sub>0,2,0,2,-</sub> |  | 0.9<br><sub>0,4,0,0,-</sub> |  | 0.4<br><sub>0,2,0,1,-</sub> |  | 0.6 | 0.3 | 0.4 | 5.5 |
| Joshua Jefferson | 72% | 10.3<br><sub>-,-,-,26,8</sub> | 3.0<br><sub>-,-,-,6,3</sub> |  | 2.4<br><sub>-,-,-,9,1</sub> |  | 0.6<br><sub>-,-,-,1,1</sub> |  | 0.3<br><sub>-,-,-,1,1</sub> |  | 0.5 | 0.3 | 0.5 | 6.0 |
| Josh Minott | 26% | 7.0<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.3 |

</details>


### TOR @ ORL
Out: Paolo Banchero (ORL), Goga Bitadze (ORL), Jonathan Isaac (ORL), Noah Penda (ORL), Franz Wagner (ORL), Scottie Barnes (TOR), Trayce Jackson-Davis (TOR), Kawhi Leonard (TOR)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 107.2–110.0 | TOR 42% | 2.38 / 1.73 | ORL -3.5 | 217.5 | ORL -3.5 covers 49%; o216.5 51% |
| Expected (weighted by chance each plays) | 107.4–109.8 | TOR 44% | 2.30 / 1.77 | ORL -2.5 | 217.5 | ORL -3.5 covers 48%; o216.5 52% |
| if Jamison Battle plays | 107.7–109.2 | TOR 46% | 2.19 / 1.84 | ORL -1.5 | 216.5 | ORL -3.5 covers 45%; o216.5 50% |
| if Jakob Poeltl plays | 107.2–108.4 | TOR 46% | 2.15 / 1.87 | ORL -1.5 | 215.5 | ORL -3.5 covers 44%; o216.5 48% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jase Richardson (ORL) | Questionable | 55% | 11.6 | 4.3 | 1.2 | 1.2 | 0.3 | 0.5 | 0.1 | 0.5 | 6.7 | small |
| Jamison Battle (TOR) | Questionable | 55% | 24.2 | 10.7 | 3.7 | 0.9 | 1.9 | 0.5 | 0.1 | 0.7 | 15.2 | full tables below |
| Jakob Poeltl (TOR) | Questionable | 55% | 24.8 | 10.3 | 7.2 | 1.9 | 0.0 | 0.9 | 1.0 | 1.5 | 19.4 | full tables below |
| Kevin McCullar Jr. (TOR) | Day-To-Day | 70% | 11.3 | 3.8 | 1.9 | 1.1 | 0.3 | 0.6 | 0.2 | 0.6 | 6.7 | small |

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett | 99% | 35.9<br><sub>33,39,36,33,29</sub> | 23.1<br><sub>17,19,16,9,19</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 5.9<br><sub>4,8,9,5,3</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>2,6,4,3,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>2,0,0,1,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.4 | 2.8 | 33.3 |
| Immanuel Quickley | 98% | 33.9<br><sub>28,38,29,35,21</sub> | 20.0<br><sub>9,30,18,40,12</sub> | 19.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>5,1,1,3,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 7.3<br><sub>6,6,7,6,4</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>1,4,4,4,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.1 | 1.9 | 31.2 |
| Ja'Kobe Walter | 99% | 32.1<br><sub>32,34,32,31,21</sub> | 11.8<br><sub>12,16,17,5,5</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>2,8,3,5,0</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>4,3,2,2,0</sub> |  | 1.9<br><sub>3,3,3,1,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.3 | 0.3 | 1.1 | 17.5 |
| Collin Murray-Boyles | 88% | 31.0<br><sub>-,28,31,35,25</sub> | 14.6<br><sub>-,17,20,22,14</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 6.6<br><sub>-,7,8,11,6</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>-,6,6,4,4</sub> |  | 0.7<br><sub>-,1,0,1,1</sub> |  | 1.8 | 1.5 | 2.0 | 24.2 |
| Allen Graves | 99% | 29.2<br><sub>32,27,30,24,29</sub> | 9.2<br><sub>4,12,4,2,3</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 5.4<br><sub>7,9,6,4,8</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.2<br><sub>0,1,1,0,1</sub> |  | 1.1<br><sub>0,1,0,0,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.9 | 0.4 | 0.9 | 15.8 |
| Jamal Shead | 99% | 28.4<br><sub>20,31,27,33,23</sub> | 10.2<br><sub>3,4,11,8,14</sub> | 9.5 · –<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>3,1,0,5,2</sub> |  | 6.2<br><sub>8,8,5,4,4</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 1.1<br><sub>0,0,1,0,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 1.1 | 0.3 | 1.8 | 18.6 |
| Alijah Martin | 96% | 19.3<br><sub>16,17,15,16,22</sub> | 7.1<br><sub>3,9,6,3,11</sub> |  | 2.9<br><sub>4,3,5,4,3</sub> |  | 1.1<br><sub>0,1,1,0,1</sub> |  | 0.7<br><sub>0,1,1,1,2</sub> |  | 0.7 | 0.2 | 1.0 | 11.2 |
| Tyreke Key | 52% | 16.9<br><sub>-,-,-,-,18</sub> | 4.5<br><sub>-,-,-,-,3</sub> |  | 2.1<br><sub>-,-,-,-,2</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.9 | 0.2 | 0.9 | 7.8 |
| Malachi Smith | 88% | 15.8<br><sub>13,8,6,4,15</sub> | 5.1<br><sub>6,0,0,0,3</sub> |  | 2.0<br><sub>1,1,0,0,2</sub> |  | 1.7<br><sub>0,0,0,0,4</sub> |  | 0.6<br><sub>1,0,0,0,1</sub> |  | 0.6 | 0.2 | 0.6 | 8.8 |
| Nate Bittle | 76% | 15.7<br><sub>7,-,12,4,25</sub> | 5.4<br><sub>0,-,6,2,20</sub> |  | 2.9<br><sub>3,-,4,3,2</sub> |  | 0.8<br><sub>1,-,1,0,1</sub> |  | 0.7<br><sub>0,-,0,0,6</sub> |  | 0.4 | 0.8 | 0.8 | 9.1 |
| Kyle Anderson | 52% | 13.5<br><sub>2,3,-,-,12</sub> | 3.8<br><sub>0,0,-,-,0</sub> |  | 2.3<br><sub>1,0,-,-,1</sub> |  | 2.1<br><sub>0,0,-,-,2</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.6 | 0.5 | 0.7 | 8.1 |

</details>

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Desmond Bane | 99% | 36.5<br><sub>31,37,35,27,39</sub> | 22.0<br><sub>22,12,22,30,28</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>3,5,2,2,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>3,4,4,2,4</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 3.6<br><sub>7,2,5,7,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.5 | 2.6 | 29.7 |
| Tristan da Silva | 98% | 35.2<br><sub>25,33,36,31,39</sub> | 15.3<br><sub>7,12,17,13,10</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 4.5<br><sub>1,4,4,4,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>0,1,2,2,3</sub> |  | 2.6<br><sub>1,3,3,3,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.3 | 1.6 | 21.9 |
| Wendell Carter Jr. | 99% | 33.5<br><sub>21,-,35,26,35</sub> | 12.4<br><sub>11,-,7,15,10</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 8.6<br><sub>8,-,10,7,3</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>0,-,2,2,2</sub> |  | 1.0<br><sub>3,-,1,0,1</sub> |  | 0.9 | 0.9 | 1.6 | 22.9 |
| Anthony Black | 99% | 33.2<br><sub>31,33,26,28,34</sub> | 14.7<br><sub>7,9,4,11,19</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>3,5,5,5,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.7<br><sub>1,5,4,4,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>0,1,0,1,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.6 | 0.8 | 2.5 | 24.0 |
| Jalen Suggs | 99% | 32.7<br><sub>26,36,32,25,35</sub> | 17.2<br><sub>11,45,21,22,15</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>3,7,9,2,7</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 5.8<br><sub>7,7,3,11,9</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>1,3,2,2,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.8 | 0.5 | 3.4 | 28.2 |
| Nikola Vucevic | 96% | 24.4<br><sub>12,33,31,26,25</sub> | 9.8<br><sub>13,6,3,18,16</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 7.0<br><sub>6,11,9,7,8</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>2,2,6,3,1</sub> |  | 1.1<br><sub>1,0,1,2,3</sub> |  | 0.5 | 0.6 | 1.0 | 19.1 |
| Kevin Porter Jr. | 91% | 21.5<br><sub>21,18,23,19,15</sub> | 11.2<br><sub>15,4,13,12,10</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>4,1,4,3,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.6<br><sub>6,1,1,2,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.7<br><sub>2,0,0,1,0</sub> |  | 1.1 | 0.2 | 2.1 | 18.2 |
| Jevon Carter | 86% | 13.4<br><sub>19,17,-,17,4</sub> | 4.4<br><sub>9,2,-,0,0</sub> |  | 1.3<br><sub>0,0,-,4,0</sub> |  | 1.4<br><sub>3,1,-,1,2</sub> |  | 0.6<br><sub>2,0,-,0,0</sub> |  | 0.6 | 0.2 | 0.5 | 7.1 |
| Colin Castleton | 58% | 12.5<br><sub>3,-,-,17,12</sub> | 3.7<br><sub>3,-,-,2,6</sub> |  | 3.6<br><sub>1,-,-,3,6</sub> |  | 0.7<br><sub>0,-,-,1,1</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.4 | 0.7 | 8.1 |
| Jamal Cain | 64% | 11.9<br><sub>7,-,-,6,1</sub> | 4.4<br><sub>1,-,-,5,0</sub> |  | 2.3<br><sub>0,-,-,5,1</sub> |  | 0.5<br><sub>0,-,-,0,0</sub> |  | 0.4<br><sub>0,-,-,1,0</sub> |  | 0.3 | 0.2 | 0.5 | 7.2 |
| Alex Morales | 63% | 9.0<br><sub>4,-,-,6,1</sub> | 2.3<br><sub>0,-,-,5,0</sub> |  | 1.4<br><sub>0,-,-,0,0</sub> |  | 0.7<br><sub>1,-,-,1,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 4.4 |

</details>

<details><summary>if Jakob Poeltl plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Desmond Bane (ORL) | 99% | 36.5<br><sub>31,37,35,27,39</sub> | 21.9<br><sub>22,12,22,30,28</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>3,5,2,2,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>3,4,4,2,4</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 3.6<br><sub>7,2,5,7,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.5 | 2.6 | 29.6 |
| Tristan da Silva (ORL) | 98% | 35.2<br><sub>25,33,36,31,39</sub> | 15.1<br><sub>7,12,17,13,10</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 4.5<br><sub>1,4,4,4,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>0,1,2,2,3</sub> |  | 2.6<br><sub>1,3,3,3,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.3 | 1.6 | 21.8 |
| Wendell Carter Jr. (ORL) | 99% | 33.5<br><sub>21,-,35,26,35</sub> | 12.4<br><sub>11,-,7,15,10</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 8.5<br><sub>8,-,10,7,3</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>0,-,2,2,2</sub> |  | 1.0<br><sub>3,-,1,0,1</sub> |  | 0.8 | 0.9 | 1.6 | 22.8 |
| Anthony Black (ORL) | 99% | 33.2<br><sub>31,33,26,28,34</sub> | 14.6<br><sub>7,9,4,11,19</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>3,5,5,5,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.7<br><sub>1,5,4,4,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>0,1,0,1,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.6 | 0.7 | 2.5 | 23.8 |
| Jalen Suggs (ORL) | 99% | 32.7<br><sub>26,36,32,25,35</sub> | 17.0<br><sub>11,45,21,22,15</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>3,7,9,2,7</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 5.8<br><sub>7,7,3,11,9</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>1,3,2,2,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.8 | 0.5 | 3.4 | 28.0 |
| Nikola Vucevic (ORL) | 96% | 24.4<br><sub>12,33,31,26,25</sub> | 9.7<br><sub>13,6,3,18,16</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 6.9<br><sub>6,11,9,7,8</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>2,2,6,3,1</sub> |  | 1.1<br><sub>1,0,1,2,3</sub> |  | 0.5 | 0.6 | 1.1 | 18.9 |
| Kevin Porter Jr. (ORL) | 91% | 21.5<br><sub>21,18,23,19,15</sub> | 11.1<br><sub>15,4,13,12,10</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>4,1,4,3,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.6<br><sub>6,1,1,2,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.7<br><sub>2,0,0,1,0</sub> |  | 1.1 | 0.2 | 2.1 | 18.1 |
| Jevon Carter (ORL) | 86% | 13.4<br><sub>19,17,-,17,4</sub> | 4.4<br><sub>9,2,-,0,0</sub> |  | 1.3<br><sub>0,0,-,4,0</sub> |  | 1.4<br><sub>3,1,-,1,2</sub> |  | 0.6<br><sub>2,0,-,0,0</sub> |  | 0.6 | 0.2 | 0.5 | 7.1 |
| Colin Castleton (ORL) | 58% | 12.5<br><sub>3,-,-,17,12</sub> | 3.7<br><sub>3,-,-,2,6</sub> |  | 3.7<br><sub>1,-,-,3,6</sub> |  | 0.8<br><sub>0,-,-,1,1</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.4 | 0.7 | 8.1 |
| Jamal Cain (ORL) | 64% | 11.9<br><sub>7,-,-,6,1</sub> | 4.4<br><sub>1,-,-,5,0</sub> |  | 2.3<br><sub>0,-,-,5,1</sub> |  | 0.5<br><sub>0,-,-,0,0</sub> |  | 0.4<br><sub>0,-,-,1,0</sub> |  | 0.3 | 0.2 | 0.5 | 7.2 |
| Alex Morales (ORL) | 63% | 9.0<br><sub>4,-,-,6,1</sub> | 2.2<br><sub>0,-,-,5,0</sub> |  | 1.4<br><sub>0,-,-,0,0</sub> |  | 0.7<br><sub>1,-,-,1,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 4.3 |
| RJ Barrett (TOR) | 99% | 34.5<br><sub>33,39,36,33,29</sub> | 21.5<br><sub>17,19,16,9,19</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 5.6<br><sub>4,8,9,5,3</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>2,6,4,3,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>2,0,0,1,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.4 | 2.7 | 31.2 |
| Immanuel Quickley (TOR) | 98% | 32.6<br><sub>28,38,29,35,21</sub> | 18.4<br><sub>9,30,18,40,12</sub> | 19.5 · –<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>5,1,1,3,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 6.9<br><sub>6,6,7,6,4</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>1,4,4,4,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.1 | 1.9 | 29.0 |
| Ja'Kobe Walter (TOR) | 99% | 30.6<br><sub>32,34,32,31,21</sub> | 11.0<br><sub>12,16,17,5,5</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>2,8,3,5,0</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>4,3,2,2,0</sub> |  | 1.7<br><sub>3,3,3,1,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.2 | 1.0 | 16.4 |
| Collin Murray-Boyles (TOR) | 88% | 28.3<br><sub>-,28,31,35,25</sub> | 13.3<br><sub>-,17,20,22,14</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 6.0<br><sub>-,7,8,11,6</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>-,6,6,4,4</sub> |  | 0.7<br><sub>-,1,0,1,1</sub> |  | 1.7 | 1.4 | 1.9 | 22.1 |
| Allen Graves (TOR) | 99% | 27.0<br><sub>32,27,30,24,29</sub> | 8.3<br><sub>4,12,4,2,3</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 5.0<br><sub>7,9,6,4,8</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>0,1,1,0,1</sub> |  | 0.9<br><sub>0,1,0,0,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.9 | 0.4 | 0.8 | 14.4 |
| Jamal Shead (TOR) | 99% | 26.0<br><sub>20,31,27,33,23</sub> | 9.1<br><sub>3,4,11,8,14</sub> | 9.5 · –<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>3,1,0,5,2</sub> |  | 5.8<br><sub>8,8,5,4,4</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 1.0<br><sub>0,0,1,0,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 1.0 | 0.3 | 1.7 | 16.9 |
| Jakob Poeltl (TOR) | 100% | 24.8<br><sub>30,15,-,-,-</sub> | 10.3<br><sub>24,8,-,-,-</sub> | 11.5 · – | 7.2<br><sub>4,5,-,-,-</sub> | 6.5 | 1.9<br><sub>1,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.9 | 1.0 | 1.5 | 19.4 |
| Alijah Martin (TOR) | 96% | 16.7<br><sub>16,17,15,16,22</sub> | 6.1<br><sub>3,9,6,3,11</sub> |  | 2.5<br><sub>4,3,5,4,3</sub> |  | 0.9<br><sub>0,1,1,0,1</sub> |  | 0.6<br><sub>0,1,1,1,2</sub> |  | 0.6 | 0.2 | 0.9 | 9.6 |
| Tyreke Key (TOR) | 52% | 15.1<br><sub>-,-,-,-,18</sub> | 4.1<br><sub>-,-,-,-,3</sub> |  | 1.8<br><sub>-,-,-,-,2</sub> |  | 1.0<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.8 | 0.2 | 0.9 | 6.8 |
| Malachi Smith (TOR) | 88% | 13.6<br><sub>13,8,6,4,15</sub> | 4.4<br><sub>6,0,0,0,3</sub> |  | 1.8<br><sub>1,1,0,0,2</sub> |  | 1.5<br><sub>0,0,0,0,4</sub> |  | 0.5<br><sub>1,0,0,0,1</sub> |  | 0.5 | 0.2 | 0.5 | 7.7 |
| Nate Bittle (TOR) | 76% | 13.2<br><sub>7,-,12,4,25</sub> | 4.7<br><sub>0,-,6,2,20</sub> |  | 2.4<br><sub>3,-,4,3,2</sub> |  | 0.7<br><sub>1,-,1,0,1</sub> |  | 0.6<br><sub>0,-,0,0,6</sub> |  | 0.4 | 0.7 | 0.8 | 7.8 |
| Kyle Anderson (TOR) | 52% | 11.2<br><sub>2,3,-,-,12</sub> | 3.1<br><sub>0,0,-,-,0</sub> |  | 1.9<br><sub>1,0,-,-,1</sub> |  | 1.8<br><sub>0,0,-,-,2</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.5 | 0.3 | 0.6 | 6.8 |

</details>

<details><summary>if Jamison Battle plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Desmond Bane (ORL) | 99% | 36.6<br><sub>31,37,35,27,39</sub> | 22.1<br><sub>22,12,22,30,28</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>3,5,2,2,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>3,4,4,2,4</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 3.7<br><sub>7,2,5,7,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.4 | 2.6 | 29.8 |
| Tristan da Silva (ORL) | 98% | 35.2<br><sub>25,33,36,31,39</sub> | 15.2<br><sub>7,12,17,13,10</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 4.5<br><sub>1,4,4,4,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>0,1,2,2,3</sub> |  | 2.6<br><sub>1,3,3,3,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.3 | 1.6 | 21.8 |
| Wendell Carter Jr. (ORL) | 99% | 33.5<br><sub>21,-,35,26,35</sub> | 12.4<br><sub>11,-,7,15,10</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 8.5<br><sub>8,-,10,7,3</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>0,-,2,2,2</sub> |  | 1.0<br><sub>3,-,1,0,1</sub> |  | 0.8 | 0.9 | 1.6 | 22.8 |
| Anthony Black (ORL) | 99% | 33.1<br><sub>31,33,26,28,34</sub> | 14.7<br><sub>7,9,4,11,19</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>3,5,5,5,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.7<br><sub>1,5,4,4,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>0,1,0,1,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.6 | 0.7 | 2.5 | 23.9 |
| Jalen Suggs (ORL) | 99% | 32.6<br><sub>26,36,32,25,35</sub> | 17.1<br><sub>11,45,21,22,15</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>3,7,9,2,7</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 5.8<br><sub>7,7,3,11,9</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>1,3,2,2,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.7 | 0.5 | 3.4 | 28.1 |
| Nikola Vucevic (ORL) | 96% | 24.4<br><sub>12,33,31,26,25</sub> | 9.7<br><sub>13,6,3,18,16</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 7.0<br><sub>6,11,9,7,8</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>2,2,6,3,1</sub> |  | 1.1<br><sub>1,0,1,2,3</sub> |  | 0.5 | 0.6 | 1.1 | 19.0 |
| Kevin Porter Jr. (ORL) | 91% | 21.4<br><sub>21,18,23,19,15</sub> | 11.2<br><sub>15,4,13,12,10</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>4,1,4,3,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.6<br><sub>6,1,1,2,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.7<br><sub>2,0,0,1,0</sub> |  | 1.1 | 0.2 | 2.1 | 18.2 |
| Jevon Carter (ORL) | 86% | 13.4<br><sub>19,17,-,17,4</sub> | 4.4<br><sub>9,2,-,0,0</sub> |  | 1.3<br><sub>0,0,-,4,0</sub> |  | 1.4<br><sub>3,1,-,1,2</sub> |  | 0.6<br><sub>2,0,-,0,0</sub> |  | 0.6 | 0.2 | 0.5 | 7.2 |
| Colin Castleton (ORL) | 58% | 12.4<br><sub>3,-,-,17,12</sub> | 3.7<br><sub>3,-,-,2,6</sub> |  | 3.6<br><sub>1,-,-,3,6</sub> |  | 0.7<br><sub>0,-,-,1,1</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.4 | 0.7 | 8.0 |
| Jamal Cain (ORL) | 64% | 11.8<br><sub>7,-,-,6,1</sub> | 4.3<br><sub>1,-,-,5,0</sub> |  | 2.3<br><sub>0,-,-,5,1</sub> |  | 0.5<br><sub>0,-,-,0,0</sub> |  | 0.4<br><sub>0,-,-,1,0</sub> |  | 0.3 | 0.2 | 0.5 | 7.1 |
| Alex Morales (ORL) | 63% | 9.2<br><sub>4,-,-,6,1</sub> | 2.3<br><sub>0,-,-,5,0</sub> |  | 1.4<br><sub>0,-,-,0,0</sub> |  | 0.7<br><sub>1,-,-,1,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 4.4 |
| RJ Barrett (TOR) | 99% | 34.3<br><sub>33,39,36,33,29</sub> | 21.4<br><sub>17,19,16,9,19</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 5.6<br><sub>4,8,9,5,3</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>2,6,4,3,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>2,0,0,1,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.4 | 2.8 | 31.1 |
| Immanuel Quickley (TOR) | 98% | 32.6<br><sub>28,38,29,35,21</sub> | 18.5<br><sub>9,30,18,40,12</sub> | 19.5 · –<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>5,1,1,3,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 7.0<br><sub>6,6,7,6,4</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>1,4,4,4,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.1 | 2.0 | 29.2 |
| Ja'Kobe Walter (TOR) | 99% | 30.6<br><sub>32,34,32,31,21</sub> | 11.1<br><sub>12,16,17,5,5</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>2,8,3,5,0</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>4,3,2,2,0</sub> |  | 1.8<br><sub>3,3,3,1,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.3 | 1.0 | 16.6 |
| Collin Murray-Boyles (TOR) | 88% | 28.8<br><sub>-,28,31,35,25</sub> | 13.6<br><sub>-,17,20,22,14</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 6.2<br><sub>-,7,8,11,6</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>-,6,6,4,4</sub> |  | 0.6<br><sub>-,1,0,1,1</sub> |  | 1.7 | 1.5 | 1.9 | 22.5 |
| Allen Graves (TOR) | 99% | 26.8<br><sub>32,27,30,24,29</sub> | 8.2<br><sub>4,12,4,2,3</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 5.0<br><sub>7,9,6,4,8</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.0<br><sub>0,1,1,0,1</sub> |  | 0.9<br><sub>0,1,0,0,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.9 | 0.4 | 0.8 | 14.2 |
| Jamal Shead (TOR) | 99% | 26.2<br><sub>20,31,27,33,23</sub> | 9.3<br><sub>3,4,11,8,14</sub> | 9.5 · –<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>3,1,0,5,2</sub> |  | 5.9<br><sub>8,8,5,4,4</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 1.0<br><sub>0,0,1,0,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 1.0 | 0.3 | 1.7 | 17.1 |
| Jamison Battle (TOR) | 100% | 24.2<br><sub>-,-,22,24,-</sub> | 10.7<br><sub>-,-,10,11,-</sub> |  | 3.7<br><sub>-,-,6,3,-</sub> |  | 0.9<br><sub>-,-,1,0,-</sub> |  | 1.9<br><sub>-,-,2,3,-</sub> |  | 0.5 | 0.1 | 0.7 | 15.2 |
| Alijah Martin (TOR) | 96% | 16.7<br><sub>16,17,15,16,22</sub> | 6.2<br><sub>3,9,6,3,11</sub> |  | 2.6<br><sub>4,3,5,4,3</sub> |  | 1.0<br><sub>0,1,1,0,1</sub> |  | 0.6<br><sub>0,1,1,1,2</sub> |  | 0.6 | 0.2 | 0.9 | 9.7 |
| Tyreke Key (TOR) | 52% | 15.2<br><sub>-,-,-,-,18</sub> | 4.1<br><sub>-,-,-,-,3</sub> |  | 1.8<br><sub>-,-,-,-,2</sub> |  | 1.0<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.8 | 0.2 | 0.9 | 6.9 |
| Nate Bittle (TOR) | 76% | 14.2<br><sub>7,-,12,4,25</sub> | 5.1<br><sub>0,-,6,2,20</sub> |  | 2.7<br><sub>3,-,4,3,2</sub> |  | 0.7<br><sub>1,-,1,0,1</sub> |  | 0.7<br><sub>0,-,0,0,6</sub> |  | 0.4 | 0.8 | 0.8 | 8.5 |
| Malachi Smith (TOR) | 88% | 13.8<br><sub>13,8,6,4,15</sub> | 4.5<br><sub>6,0,0,0,3</sub> |  | 1.8<br><sub>1,1,0,0,2</sub> |  | 1.5<br><sub>0,0,0,0,4</sub> |  | 0.5<br><sub>1,0,0,0,1</sub> |  | 0.5 | 0.2 | 0.5 | 7.8 |
| Kyle Anderson (TOR) | 52% | 10.8<br><sub>2,3,-,-,12</sub> | 3.0<br><sub>0,0,-,-,0</sub> |  | 1.9<br><sub>1,0,-,-,1</sub> |  | 1.7<br><sub>0,0,-,-,2</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.5 | 0.4 | 0.6 | 6.6 |

</details>


### DET @ CHI
Out: Jalen Smith (CHI), Cade Cunningham (DET), Jalen Duren (DET), Taurean Prince (DET)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 114.6–114.5 | DET 50% | 1.98 / 2.02 | CHI +0.5 | 228.5 | CHI +4.5 covers 62%; o224.5 60% |
| Expected (weighted by chance each plays) | 114.0–114.6 | DET 49% | 2.03 / 1.97 | CHI +0.5 | 228.5 | CHI +4.5 covers 63%; o224.5 59% |
| if Caleb Wilson plays | 114.6–114.5 | DET 50% | 1.98 / 2.02 | CHI +0.5 | 228.5 | CHI +4.5 covers 62%; o224.5 60% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Noa Essengue (CHI) | Questionable | 55% | 11.7 | 5.0 | 2.5 | 0.5 | 0.5 | 0.5 | 0.2 | 0.6 | 8.0 | small |
| Patrick Williams (CHI) | Questionable | 55% | 17.5 | 6.1 | 2.6 | 1.2 | 0.8 | 0.7 | 0.4 | 0.9 | 9.9 | small |
| Caleb Wilson (CHI) | Questionable | 55% | 24.6 | 14.2 | 5.3 | 1.4 | 1.6 | 1.1 | 0.7 | 2.3 | 20.9 | full tables below |

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 30.2<br><sub>31,36,31,36,21</sub> | 15.4<br><sub>14,15,23,21,10</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>5,1,1,5,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 4.7<br><sub>5,5,4,6,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>2,3,4,5,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.3 | 1.8 | 23.2 |
| Duncan Robinson | 99% | 28.8<br><sub>30,29,34,33,22</sub> | 14.4<br><sub>17,11,15,22,8</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>3,1,3,5,1</sub> |  | 2.4<br><sub>4,2,6,2,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>3,3,5,5,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.2 | 0.9 | 19.2 |
| Ausar Thompson | 99% | 28.7<br><sub>28,31,30,31,23</sub> | 11.8<br><sub>12,18,12,12,7</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 7.8<br><sub>11,13,8,5,8</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 5.5<br><sub>5,4,7,13,2</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 0.1<br><sub>0,0,0,0,1</sub> |  | 1.9 | 1.1 | 1.7 | 25.1 |
| Isaiah Joe | 98% | 26.3<br><sub>-,31,27,30,24</sub> | 13.5<br><sub>-,13,6,14,17</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>-,0,4,0,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.8<br><sub>-,3,1,8,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>-,3,0,4,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.2 | 1.1 | 18.8 |
| John Collins | 99% | 25.7<br><sub>30,30,30,31,21</sub> | 14.0<br><sub>15,13,16,17,11</sub> | 14.5 · –<br><sub>o 45% · u 55%</sub> | 5.5<br><sub>5,13,10,5,1</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 1.3<br><sub>2,3,4,0,2</sub> |  | 1.5<br><sub>3,1,3,3,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.9 | 1.5 | 20.8 |
| Kevin Huerter | 99% | 25.3<br><sub>22,34,29,25,25</sub> | 10.5<br><sub>10,17,15,8,12</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>3,2,2,3,5</sub> |  | 3.3<br><sub>3,6,6,2,7</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>1,3,3,0,2</sub> |  | 1.1 | 0.5 | 1.3 | 16.9 |
| Paul Reed | 91% | 19.8<br><sub>-,-,18,21,16</sub> | 10.1<br><sub>-,-,4,12,10</sub> | 10.5 · –<br><sub>o 45% · u 55%</sub> | 5.9<br><sub>-,-,5,8,7</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>-,-,1,2,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 1.2 | 0.9 | 1.1 | 17.6 |
| Ronald Holland II | 99% | 15.9<br><sub>21,16,18,12,15</sub> | 7.2<br><sub>11,11,7,9,7</sub> |  | 3.2<br><sub>3,2,4,2,1</sub> |  | 1.3<br><sub>2,3,2,1,0</sub> |  | 0.5<br><sub>1,1,1,1,0</sub> |  | 0.8 | 0.4 | 0.8 | 11.7 |
| Javonte Green | 99% | 14.7<br><sub>-,-,7,9,21</sub> | 5.6<br><sub>-,-,3,6,0</sub> |  | 2.2<br><sub>-,-,0,0,1</sub> |  | 0.5<br><sub>-,-,0,1,0</sub> |  | 0.7<br><sub>-,-,0,2,0</sub> |  | 0.9 | 0.3 | 0.4 | 8.3 |
| Ebuka Okorie | 88% | 11.8<br><sub>19,12,16,12,20</sub> | 6.3<br><sub>4,8,14,6,14</sub> |  | 1.0<br><sub>0,1,0,0,4</sub> |  | 1.1<br><sub>2,2,1,1,1</sub> |  | 0.4<br><sub>0,1,2,0,0</sub> |  | 0.5 | 0.1 | 0.7 | 8.4 |
| Tolu Smith | 63% | 11.2<br><sub>16,18,-,-,11</sub> | 3.9<br><sub>0,9,-,-,2</sub> |  | 4.0<br><sub>6,5,-,-,3</sub> |  | 0.7<br><sub>1,0,-,-,1</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.5 | 0.6 | 8.7 |
| Elijah Harkless | 52% | 10.0<br><sub>2,-,-,-,13</sub> | 3.4<br><sub>0,-,-,-,4</sub> |  | 1.2<br><sub>0,-,-,-,0</sub> |  | 2.2<br><sub>0,-,-,-,2</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.7 | 6.8 |
| Chaz Lanier | 58% | 8.1<br><sub>23,3,-,-,8</sub> | 3.1<br><sub>14,3,-,-,0</sub> |  | 0.6<br><sub>1,0,-,-,0</sub> |  | 0.5<br><sub>3,0,-,-,0</sub> |  | 0.3<br><sub>4,1,-,-,0</sub> |  | 0.2 | 0.1 | 0.1 | 4.1 |

</details>

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Norman Powell | 99% | 31.7<br><sub>25,31,26,36,23</sub> | 21.8<br><sub>14,24,16,40,12</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>2,1,4,2,0</sub> |  | 2.5<br><sub>2,1,0,3,4</sub> |  | 2.4<br><sub>2,4,2,3,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.2 | 2.4 | 27.4 |
| Josh Giddey | 99% | 30.5<br><sub>26,33,24,35,23</sub> | 12.2<br><sub>9,13,2,14,5</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 7.5<br><sub>10,10,4,10,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 8.3<br><sub>6,10,6,14,7</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 1.4<br><sub>1,1,0,2,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.6 | 3.1 | 28.0 |
| Matas Buzelis | 99% | 29.8<br><sub>28,25,25,31,22</sub> | 17.1<br><sub>19,12,19,14,12</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>3,2,3,8,4</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>4,1,0,4,2</sub> |  | 2.2<br><sub>3,3,3,2,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.6 | 1.5 | 2.1 | 24.4 |
| Isaac Okoro | 99% | 28.0<br><sub>26,35,24,25,21</sub> | 9.2<br><sub>15,14,2,3,12</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>2,1,4,3,1</sub> |  | 1.7<br><sub>1,5,0,1,1</sub> |  | 1.1<br><sub>2,3,0,1,2</sub> |  | 0.9 | 0.4 | 1.0 | 14.1 |
| Nic Claxton | 99% | 23.6<br><sub>18,20,22,32,20</sub> | 9.0<br><sub>6,8,6,17,9</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 6.1<br><sub>5,4,4,9,9</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>1,1,1,3,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.0 | 1.1 | 16.9 |
| Tre Jones | 99% | 22.2<br><sub>17,19,21,20,22</sub> | 12.3<br><sub>13,15,23,12,15</sub> |  | 2.8<br><sub>0,3,1,5,2</sub> |  | 4.8<br><sub>11,4,5,4,6</sub> |  | 0.4<br><sub>0,0,1,1,0</sub> |  | 1.0 | 0.2 | 1.6 | 19.9 |
| Buddy Hield | 98% | 19.2<br><sub>16,20,18,13,20</sub> | 9.4<br><sub>16,7,3,0,25</sub> |  | 3.1<br><sub>5,4,4,2,4</sub> |  | 1.8<br><sub>3,4,3,2,3</sub> |  | 1.6<br><sub>4,1,1,0,7</sub> |  | 0.8 | 0.3 | 1.0 | 14.3 |
| Leonard Miller | 67% | 17.0<br><sub>7,-,21,9,20</sub> | 8.0<br><sub>7,-,15,2,14</sub> |  | 4.4<br><sub>3,-,4,2,7</sub> |  | 1.0<br><sub>0,-,2,1,0</sub> |  | 0.7<br><sub>0,-,1,0,1</sub> |  | 0.5 | 0.5 | 0.8 | 13.4 |
| Zach Collins | 66% | 15.9<br><sub>6,-,16,5,21</sub> | 6.4<br><sub>2,-,6,2,11</sub> |  | 4.0<br><sub>5,-,1,2,3</sub> |  | 1.3<br><sub>0,-,0,0,3</sub> |  | 0.7<br><sub>0,-,2,0,3</sub> |  | 0.4 | 0.4 | 0.9 | 11.8 |
| Jaylin Sellers | 88% | 15.6<br><sub>-,-,-,-,21</sub> | 6.8<br><sub>-,-,-,-,11</sub> |  | 1.6<br><sub>-,-,-,-,2</sub> |  | 2.1<br><sub>-,-,-,-,3</sub> |  | 0.9<br><sub>-,-,-,-,2</sub> |  | 0.7 | 0.2 | 0.9 | 10.4 |
| Jordan Hawkins | 91% | 13.4<br><sub>-,4,10,-,7</sub> | 6.1<br><sub>-,0,4,-,7</sub> |  | 1.6<br><sub>-,1,0,-,2</sub> |  | 0.9<br><sub>-,0,1,-,2</sub> |  | 0.8<br><sub>-,0,0,-,1</sub> |  | 0.4 | 0.2 | 0.5 | 8.6 |
| Tobe Awaka | 52% | 10.9<br><sub>-,-,-,-,7</sub> | 3.2<br><sub>-,-,-,-,6</sub> |  | 3.8<br><sub>-,-,-,-,2</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.6 | 0.5 | 7.6 |
| Drew Peterson | 64% | 8.8<br><sub>5,-,-,-,7</sub> | 2.1<br><sub>2,-,-,-,2</sub> |  | 1.8<br><sub>2,-,-,-,3</sub> |  | 0.5<br><sub>0,-,-,-,3</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.3 | 4.5 |
| Dailyn Swain | 58% | 8.7<br><sub>13,-,8,-,8</sub> | 3.1<br><sub>2,-,3,-,2</sub> |  | 1.1<br><sub>3,-,0,-,0</sub> |  | 1.2<br><sub>5,-,1,-,2</sub> |  | 0.2<br><sub>0,-,0,-,0</sub> |  | 0.3 | 0.1 | 0.7 | 5.4 |

</details>

<details><summary>if Caleb Wilson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Norman Powell (CHI) | 99% | 31.7<br><sub>25,31,26,36,23</sub> | 20.6<br><sub>14,24,16,40,12</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>2,1,4,2,0</sub> |  | 2.5<br><sub>2,1,0,3,4</sub> |  | 2.4<br><sub>2,4,2,3,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.2 | 2.4 | 26.1 |
| Josh Giddey (CHI) | 99% | 30.4<br><sub>26,33,24,35,23</sub> | 11.5<br><sub>9,13,2,14,5</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 7.5<br><sub>10,10,4,10,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 8.4<br><sub>6,10,6,14,7</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 1.4<br><sub>1,1,0,2,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.6 | 3.1 | 27.4 |
| Matas Buzelis (CHI) | 99% | 29.8<br><sub>28,25,25,31,22</sub> | 16.0<br><sub>19,12,19,14,12</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>3,2,3,8,4</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>4,1,0,4,2</sub> |  | 2.2<br><sub>3,3,3,2,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.6 | 1.5 | 2.1 | 23.3 |
| Isaac Okoro (CHI) | 99% | 28.0<br><sub>26,35,24,25,21</sub> | 8.6<br><sub>15,14,2,3,12</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>2,1,4,3,1</sub> |  | 1.7<br><sub>1,5,0,1,1</sub> |  | 1.1<br><sub>2,3,0,1,2</sub> |  | 0.9 | 0.4 | 1.0 | 13.5 |
| Caleb Wilson (CHI) | 100% | 24.6<br><sub>-,-,-,-,-</sub> | 14.2<br><sub>-,-,-,-,-</sub> |  | 5.3<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.1 | 0.7 | 2.3 | 20.9 |
| Nic Claxton (CHI) | 99% | 23.6<br><sub>18,20,22,32,20</sub> | 8.6<br><sub>6,8,6,17,9</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 6.1<br><sub>5,4,4,9,9</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>1,1,1,3,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.1 | 16.4 |
| Tre Jones (CHI) | 99% | 22.3<br><sub>17,19,21,20,22</sub> | 11.7<br><sub>13,15,23,12,15</sub> |  | 2.8<br><sub>0,3,1,5,2</sub> |  | 4.8<br><sub>11,4,5,4,6</sub> |  | 0.4<br><sub>0,0,1,1,0</sub> |  | 1.0 | 0.2 | 1.6 | 19.3 |
| Buddy Hield (CHI) | 98% | 19.2<br><sub>16,20,18,13,20</sub> | 8.9<br><sub>16,7,3,0,25</sub> |  | 3.1<br><sub>5,4,4,2,4</sub> |  | 1.8<br><sub>3,4,3,2,3</sub> |  | 1.6<br><sub>4,1,1,0,7</sub> |  | 0.8 | 0.3 | 1.0 | 13.7 |
| Leonard Miller (CHI) | 67% | 16.9<br><sub>7,-,21,9,20</sub> | 7.5<br><sub>7,-,15,2,14</sub> |  | 4.4<br><sub>3,-,4,2,7</sub> |  | 1.0<br><sub>0,-,2,1,0</sub> |  | 0.7<br><sub>0,-,1,0,1</sub> |  | 0.5 | 0.5 | 0.8 | 12.8 |
| Zach Collins (CHI) | 66% | 15.9<br><sub>6,-,16,5,21</sub> | 6.0<br><sub>2,-,6,2,11</sub> |  | 4.0<br><sub>5,-,1,2,3</sub> |  | 1.3<br><sub>0,-,0,0,3</sub> |  | 0.6<br><sub>0,-,2,0,3</sub> |  | 0.4 | 0.4 | 0.9 | 11.3 |
| Jaylin Sellers (CHI) | 88% | 15.6<br><sub>-,-,-,-,21</sub> | 6.3<br><sub>-,-,-,-,11</sub> |  | 1.6<br><sub>-,-,-,-,2</sub> |  | 2.1<br><sub>-,-,-,-,3</sub> |  | 0.9<br><sub>-,-,-,-,2</sub> |  | 0.7 | 0.2 | 0.9 | 10.0 |
| Jordan Hawkins (CHI) | 91% | 13.4<br><sub>-,4,10,-,7</sub> | 5.8<br><sub>-,0,4,-,7</sub> |  | 1.6<br><sub>-,1,0,-,2</sub> |  | 0.9<br><sub>-,0,1,-,2</sub> |  | 0.7<br><sub>-,0,0,-,1</sub> |  | 0.4 | 0.2 | 0.5 | 8.2 |
| Tobe Awaka (CHI) | 52% | 10.9<br><sub>-,-,-,-,7</sub> | 3.0<br><sub>-,-,-,-,6</sub> |  | 3.8<br><sub>-,-,-,-,2</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.6 | 0.6 | 7.4 |
| Drew Peterson (CHI) | 64% | 8.9<br><sub>5,-,-,-,7</sub> | 2.1<br><sub>2,-,-,-,2</sub> |  | 1.9<br><sub>2,-,-,-,3</sub> |  | 0.5<br><sub>0,-,-,-,3</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.3 | 4.5 |
| Dailyn Swain (CHI) | 58% | 8.8<br><sub>13,-,8,-,8</sub> | 2.9<br><sub>2,-,3,-,2</sub> |  | 1.1<br><sub>3,-,0,-,0</sub> |  | 1.2<br><sub>5,-,1,-,2</sub> |  | 0.2<br><sub>0,-,0,-,0</sub> |  | 0.3 | 0.1 | 0.7 | 5.2 |
| Daniss Jenkins (DET) | 99% | 30.2<br><sub>31,36,31,36,21</sub> | 15.3<br><sub>14,15,23,21,10</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>5,1,1,5,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 4.7<br><sub>5,5,4,6,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>2,3,4,5,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.3 | 1.8 | 23.2 |
| Duncan Robinson (DET) | 99% | 28.7<br><sub>30,29,34,33,22</sub> | 14.4<br><sub>17,11,15,22,8</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>3,1,3,5,1</sub> |  | 2.5<br><sub>4,2,6,2,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>3,3,5,5,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.2 | 0.9 | 19.3 |
| Ausar Thompson (DET) | 99% | 28.7<br><sub>28,31,30,31,23</sub> | 11.8<br><sub>12,18,12,12,7</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 7.8<br><sub>11,13,8,5,8</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 5.5<br><sub>5,4,7,13,2</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 0.1<br><sub>0,0,0,0,1</sub> |  | 1.9 | 1.1 | 1.7 | 25.1 |
| Isaiah Joe (DET) | 98% | 26.2<br><sub>-,31,27,30,24</sub> | 13.4<br><sub>-,13,6,14,17</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>-,0,4,0,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.8<br><sub>-,3,1,8,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>-,3,0,4,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.2 | 1.0 | 18.7 |
| John Collins (DET) | 99% | 25.6<br><sub>30,30,30,31,21</sub> | 13.9<br><sub>15,13,16,17,11</sub> | 14.5 · –<br><sub>o 45% · u 55%</sub> | 5.5<br><sub>5,13,10,5,1</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 1.3<br><sub>2,3,4,0,2</sub> |  | 1.5<br><sub>3,1,3,3,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.8 | 1.5 | 20.7 |
| Kevin Huerter (DET) | 99% | 25.3<br><sub>22,34,29,25,25</sub> | 10.5<br><sub>10,17,15,8,12</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>3,2,2,3,5</sub> |  | 3.3<br><sub>3,6,6,2,7</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>1,3,3,0,2</sub> |  | 1.1 | 0.5 | 1.3 | 16.9 |
| Paul Reed (DET) | 91% | 19.9<br><sub>-,-,18,21,16</sub> | 10.2<br><sub>-,-,4,12,10</sub> | 10.5 · –<br><sub>o 45% · u 55%</sub> | 5.9<br><sub>-,-,5,8,7</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>-,-,1,2,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 1.2 | 0.9 | 1.1 | 17.7 |
| Ronald Holland II (DET) | 99% | 15.9<br><sub>21,16,18,12,15</sub> | 7.2<br><sub>11,11,7,9,7</sub> |  | 3.2<br><sub>3,2,4,2,1</sub> |  | 1.3<br><sub>2,3,2,1,0</sub> |  | 0.5<br><sub>1,1,1,1,0</sub> |  | 0.8 | 0.4 | 0.8 | 11.7 |
| Javonte Green (DET) | 99% | 14.8<br><sub>-,-,7,9,21</sub> | 5.6<br><sub>-,-,3,6,0</sub> |  | 2.2<br><sub>-,-,0,0,1</sub> |  | 0.5<br><sub>-,-,0,1,0</sub> |  | 0.7<br><sub>-,-,0,2,0</sub> |  | 0.9 | 0.3 | 0.4 | 8.3 |
| Ebuka Okorie (DET) | 88% | 11.8<br><sub>19,12,16,12,20</sub> | 6.3<br><sub>4,8,14,6,14</sub> |  | 1.0<br><sub>0,1,0,0,4</sub> |  | 1.2<br><sub>2,2,1,1,1</sub> |  | 0.4<br><sub>0,1,2,0,0</sub> |  | 0.5 | 0.1 | 0.7 | 8.5 |
| Tolu Smith (DET) | 63% | 11.1<br><sub>16,18,-,-,11</sub> | 3.9<br><sub>0,9,-,-,2</sub> |  | 4.0<br><sub>6,5,-,-,3</sub> |  | 0.8<br><sub>1,0,-,-,1</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.5 | 0.6 | 8.7 |
| Elijah Harkless (DET) | 52% | 9.9<br><sub>2,-,-,-,13</sub> | 3.3<br><sub>0,-,-,-,4</sub> |  | 1.2<br><sub>0,-,-,-,0</sub> |  | 2.2<br><sub>0,-,-,-,2</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.7 | 6.7 |
| Chaz Lanier (DET) | 58% | 8.0<br><sub>23,3,-,-,8</sub> | 3.0<br><sub>14,3,-,-,0</sub> |  | 0.5<br><sub>1,0,-,-,0</sub> |  | 0.5<br><sub>3,0,-,-,0</sub> |  | 0.3<br><sub>4,1,-,-,0</sub> |  | 0.2 | 0.1 | 0.1 | 4.0 |

</details>


### PHX @ DAL
Out: Kyrie Irving (DAL), Dereck Lively II (DAL), P.J. Washington (DAL), Dillon Brooks (PHX), Mark Williams (PHX)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.4–111.7 | PHX 49% | 2.04 / 1.96 | DAL +0.5 | 222.5 | DAL -2.5 covers 45%; o221.5 53% |
| Expected (weighted by chance each plays) | 111.8–112.2 | PHX 48% | 2.09 / 1.92 | DAL -1.5 | 224.5 | DAL -2.5 covers 45%; o221.5 55% |
| if Collin Gillespie plays | 112.4–110.7 | PHX 54% | 1.84 / 2.19 | DAL +1.5 | 222.5 | DAL -2.5 covers 40%; o221.5 53% |
| if Naji Marshall plays | 111.7–113.0 | PHX 46% | 2.16 / 1.86 | DAL -1.5 | 224.5 | DAL -2.5 covers 48%; o221.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Collin Gillespie (PHX) | Questionable | 55% | 24.3 | 10.7 | 3.2 | 3.6 | 1.8 | 1.1 | 0.1 | 1.4 | 17.6 | full tables below |
| Naji Marshall (DAL) | Questionable | 55% | 21.8 | 10.1 | 2.9 | 2.3 | 0.7 | 1.1 | 0.1 | 1.5 | 15.2 | full tables below |
| Tobi Lawal (DAL) | Questionable | 55% | 8.0 | 2.5 | 1.7 | 0.5 | 0.2 | 0.3 | 0.1 | 0.3 | 4.7 | small |
| Tarik Biberovic (DAL) | Questionable | 55% | 8.6 | 3.5 | 1.6 | 0.8 | 0.2 | 0.3 | 0.2 | 0.4 | 5.9 | small |

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 37.3<br><sub>36,36,39,37,28</sub> | 30.0<br><sub>40,34,35,40,26</sub> | 29.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>4,7,9,4,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 6.2<br><sub>4,6,5,7,1</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 2.5<br><sub>2,6,1,3,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.3 | 3.2 | 39.9 |
| Miles Bridges | 99% | 32.8<br><sub>25,34,38,38,27</sub> | 17.5<br><sub>12,26,19,23,8</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>5,5,6,4,4</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 3.0<br><sub>3,2,1,1,0</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>3,3,2,3,0</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.9 | 0.5 | 1.5 | 26.7 |
| Dejounte Murray | 99% | 28.2<br><sub>25,27,32,31,17</sub> | 14.7<br><sub>7,9,15,18,3</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>4,4,3,5,2</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 4.7<br><sub>1,3,5,5,3</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.3<br><sub>1,1,1,0,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.3 | 0.3 | 2.7 | 23.6 |
| Oso Ighodaro | 99% | 25.7<br><sub>25,16,25,23,27</sub> | 6.2<br><sub>4,2,6,4,4</sub> |  | 5.8<br><sub>4,3,7,9,4</sub> |  | 3.0<br><sub>5,0,2,3,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.9 | 1.4 | 15.0 |
| Jordan Goodwin | 99% | 24.8<br><sub>30,24,20,24,24</sub> | 9.2<br><sub>6,6,12,9,6</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>8,3,2,6,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>7,1,2,2,2</sub> |  | 1.5<br><sub>2,0,4,2,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.4 | 0.3 | 0.9 | 16.7 |
| Khaman Maluach | 99% | 22.7<br><sub>21,31,22,23,17</sub> | 8.0<br><sub>15,14,4,2,4</sub> | 8.5 · –<br><sub>o 44% · u 56%</sub> | 7.0<br><sub>7,12,6,7,4</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 0.9<br><sub>0,1,1,1,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.2 | 1.3 | 15.9 |
| Ryan Dunn | 99% | 21.6<br><sub>16,24,20,18,21</sub> | 5.5<br><sub>2,5,2,4,6</sub> |  | 4.6<br><sub>4,7,6,1,5</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.3<br><sub>2,1,2,0,0</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.8 | 0.5 | 0.7 | 11.4 |
| Jamaree Bouyea | 88% | 19.6<br><sub>23,21,16,15,31</sub> | 7.5<br><sub>6,10,5,6,11</sub> |  | 2.4<br><sub>5,1,0,1,4</sub> |  | 3.0<br><sub>4,5,0,4,2</sub> |  | 0.5<br><sub>0,1,1,0,1</sub> |  | 0.9 | 0.4 | 1.1 | 12.9 |
| Luke Kennard | 99% | 18.7<br><sub>-,-,14,18,13</sub> | 7.0<br><sub>-,-,2,12,0</sub> |  | 2.0<br><sub>-,-,2,2,1</sub> |  | 1.6<br><sub>-,-,0,2,1</sub> |  | 1.0<br><sub>-,-,0,2,0</sub> |  | 0.6 | 0.1 | 0.7 | 10.7 |
| Rasheer Fleming | 88% | 17.0<br><sub>2,18,14,13,22</sub> | 5.9<br><sub>0,7,5,1,7</sub> |  | 3.1<br><sub>0,4,4,5,5</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.7<br><sub>0,1,1,0,1</sub> |  | 0.6 | 0.5 | 0.8 | 9.6 |
| Pat Spencer | 52% | 8.7<br><sub>2,-,-,-,9</sub> | 3.4<br><sub>0,-,-,-,7</sub> |  | 1.2<br><sub>1,-,-,-,1</sub> |  | 1.5<br><sub>0,-,-,-,1</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 6.1 |
| Drew Timme | 80% | 7.6<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.8 |
| Duop Reath | 52% | 7.2<br><sub>2,-,-,-,4</sub> | 2.9<br><sub>0,-,-,-,0</sub> |  | 1.5<br><sub>0,-,-,-,0</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.8 |

</details>

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg | 99% | 37.7<br><sub>41,39,33,37,38</sub> | 30.4<br><sub>35,19,48,29,39</sub> | 30.5 · –<br><sub>o 47% · u 53%</sub> | 7.5<br><sub>7,13,7,8,7</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 8.0<br><sub>13,13,8,7,15</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>1,1,2,3,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.8 | 1.1 | 4.0 | 45.9 |
| Zaccharie Risacher | 99% | 32.8<br><sub>26,22,33,29,35</sub> | 12.8<br><sub>13,12,15,20,14</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 5.4<br><sub>3,3,5,2,7</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>1,1,2,2,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.3<br><sub>1,2,1,2,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.9 | 1.4 | 19.7 |
| Daniel Gafford | 99% | 31.6<br><sub>30,27,20,33,34</sub> | 14.1<br><sub>9,18,7,13,12</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 8.9<br><sub>7,8,5,13,7</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>3,0,0,6,5</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.4<br><sub>0,0,1,1,0</sub> |  | 1.1 | 1.4 | 1.8 | 25.6 |
| Morez Johnson Jr. | 99% | 31.0<br><sub>30,8,35,31,33</sub> | 11.9<br><sub>12,3,14,16,14</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 6.9<br><sub>9,2,9,13,5</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>1,1,5,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.5 | 1.9 | 21.4 |
| Caleb Martin | 99% | 29.4<br><sub>36,24,28,26,28</sub> | 10.0<br><sub>11,2,7,16,26</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>4,3,3,1,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 3.0<br><sub>2,3,5,4,0</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 1.3<br><sub>2,0,1,4,4</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.5 | 1.4 | 17.2 |
| Santi Aldama | 99% | 26.0<br><sub>15,39,25,19,24</sub> | 10.7<br><sub>10,23,7,6,2</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 5.6<br><sub>1,9,8,3,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>0,5,4,3,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.2<br><sub>1,3,1,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.8 | 0.5 | 1.2 | 18.6 |
| Max Christie | 99% | 23.5<br><sub>4,12,12,30,23</sub> | 9.7<br><sub>0,3,3,22,9</sub> |  | 2.8<br><sub>1,1,2,2,2</sub> |  | 1.2<br><sub>0,0,0,3,0</sub> |  | 1.6<br><sub>0,1,0,6,3</sub> |  | 0.5 | 0.3 | 0.9 | 13.8 |
| Walter Clayton Jr. | 99% | 19.1<br><sub>9,15,19,17,10</sub> | 8.1<br><sub>5,11,14,3,0</sub> |  | 2.3<br><sub>0,1,0,1,0</sub> |  | 3.0<br><sub>2,4,2,5,2</sub> |  | 1.1<br><sub>1,3,2,1,0</sub> |  | 0.6 | 0.2 | 1.4 | 13.3 |
| Sergio de Larrea | 58% | 14.2<br><sub>-,-,-,-,9</sub> | 4.9<br><sub>-,-,-,-,1</sub> |  | 2.6<br><sub>-,-,-,-,3</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.2 | 0.8 | 8.6 |
| Marcus Sasser | 58% | 11.9<br><sub>-,9,2,-,2</sub> | 4.3<br><sub>-,0,0,-,0</sub> |  | 1.1<br><sub>-,0,0,-,0</sub> |  | 1.3<br><sub>-,0,0,-,0</sub> |  | 0.5<br><sub>-,0,0,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 6.7 |
| Moussa Cisse | 76% | 9.8<br><sub>-,19,10,5,4</sub> | 3.0<br><sub>-,2,3,0,0</sub> |  | 3.8<br><sub>-,9,6,5,0</sub> |  | 0.2<br><sub>-,0,1,0,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.7 | 0.5 | 7.1 |

</details>

<details><summary>if Naji Marshall plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 99% | 37.1<br><sub>41,39,33,37,38</sub> | 29.3<br><sub>35,19,48,29,39</sub> | 30.5 · –<br><sub>o 47% · u 53%</sub> | 7.3<br><sub>7,13,7,8,7</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 8.0<br><sub>13,13,8,7,15</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>1,1,2,3,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.8 | 1.1 | 3.9 | 44.7 |
| Zaccharie Risacher (DAL) | 99% | 30.9<br><sub>26,22,33,29,35</sub> | 12.0<br><sub>13,12,15,20,14</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 5.0<br><sub>3,3,5,2,7</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>1,1,2,2,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.2<br><sub>1,2,1,2,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.9 | 1.3 | 18.3 |
| Daniel Gafford (DAL) | 99% | 30.5<br><sub>30,27,20,33,34</sub> | 13.7<br><sub>9,18,7,13,12</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 8.7<br><sub>7,8,5,13,7</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>3,0,0,6,5</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.3<br><sub>0,0,1,1,0</sub> |  | 1.0 | 1.5 | 1.7 | 24.7 |
| Morez Johnson Jr. (DAL) | 99% | 28.6<br><sub>30,8,35,31,33</sub> | 10.9<br><sub>12,3,14,16,14</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 6.5<br><sub>9,2,9,13,5</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>1,1,5,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.5 | 1.8 | 19.7 |
| Caleb Martin (DAL) | 99% | 27.8<br><sub>36,24,28,26,28</sub> | 9.0<br><sub>11,2,7,16,26</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>4,3,3,1,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>2,3,5,4,0</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 1.2<br><sub>2,0,1,4,4</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.5 | 1.2 | 15.5 |
| Santi Aldama (DAL) | 99% | 23.3<br><sub>15,39,25,19,24</sub> | 9.6<br><sub>10,23,7,6,2</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>1,9,8,3,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>0,5,4,3,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.1<br><sub>1,3,1,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.7 | 0.4 | 1.1 | 16.5 |
| Naji Marshall (DAL) | 100% | 21.8<br><sub>29,25,23,12,-</sub> | 10.1<br><sub>24,15,10,3,-</sub> |  | 2.9<br><sub>0,4,5,0,-</sub> |  | 2.3<br><sub>1,1,2,1,-</sub> |  | 0.7<br><sub>3,1,0,1,-</sub> |  | 1.1 | 0.1 | 1.5 | 15.2 |
| Max Christie (DAL) | 99% | 21.6<br><sub>4,12,12,30,23</sub> | 8.9<br><sub>0,3,3,22,9</sub> |  | 2.5<br><sub>1,1,2,2,2</sub> |  | 1.1<br><sub>0,0,0,3,0</sub> |  | 1.4<br><sub>0,1,0,6,3</sub> |  | 0.5 | 0.3 | 0.9 | 12.6 |
| Walter Clayton Jr. (DAL) | 99% | 17.0<br><sub>9,15,19,17,10</sub> | 6.9<br><sub>5,11,14,3,0</sub> |  | 2.0<br><sub>0,1,0,1,0</sub> |  | 2.6<br><sub>2,4,2,5,2</sub> |  | 0.9<br><sub>1,3,2,1,0</sub> |  | 0.5 | 0.1 | 1.3 | 11.5 |
| Sergio de Larrea (DAL) | 58% | 11.2<br><sub>-,-,-,-,9</sub> | 3.9<br><sub>-,-,-,-,1</sub> |  | 2.1<br><sub>-,-,-,-,3</sub> |  | 0.9<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.7 | 6.9 |
| Marcus Sasser (DAL) | 58% | 9.4<br><sub>-,9,2,-,2</sub> | 3.4<br><sub>-,0,0,-,0</sub> |  | 0.8<br><sub>-,0,0,-,0</sub> |  | 1.1<br><sub>-,0,0,-,0</sub> |  | 0.4<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.2 |
| Moussa Cisse (DAL) | 76% | 8.6<br><sub>-,19,10,5,4</sub> | 2.6<br><sub>-,2,3,0,0</sub> |  | 3.4<br><sub>-,9,6,5,0</sub> |  | 0.2<br><sub>-,0,1,0,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.2 | 0.6 | 0.5 | 6.2 |
| Devin Booker (PHX) | 99% | 37.4<br><sub>36,36,39,37,28</sub> | 30.1<br><sub>40,34,35,40,26</sub> | 29.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>4,7,9,4,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 6.2<br><sub>4,6,5,7,1</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 2.5<br><sub>2,6,1,3,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.3 | 3.2 | 39.9 |
| Miles Bridges (PHX) | 99% | 32.8<br><sub>25,34,38,38,27</sub> | 17.5<br><sub>12,26,19,23,8</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>5,5,6,4,4</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 3.0<br><sub>3,2,1,1,0</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>3,3,2,3,0</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.5 | 1.6 | 26.8 |
| Dejounte Murray (PHX) | 99% | 28.3<br><sub>25,27,32,31,17</sub> | 14.8<br><sub>7,9,15,18,3</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>4,4,3,5,2</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 4.7<br><sub>1,3,5,5,3</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.3<br><sub>1,1,1,0,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.3 | 0.3 | 2.7 | 23.8 |
| Oso Ighodaro (PHX) | 99% | 25.7<br><sub>25,16,25,23,27</sub> | 6.2<br><sub>4,2,6,4,4</sub> |  | 5.8<br><sub>4,3,7,9,4</sub> |  | 3.0<br><sub>5,0,2,3,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.9 | 1.4 | 15.0 |
| Jordan Goodwin (PHX) | 99% | 24.7<br><sub>30,24,20,24,24</sub> | 9.2<br><sub>6,6,12,9,6</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>8,3,2,6,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>7,1,2,2,2</sub> |  | 1.5<br><sub>2,0,4,2,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.4 | 0.2 | 0.9 | 16.8 |
| Khaman Maluach (PHX) | 99% | 22.9<br><sub>21,31,22,23,17</sub> | 8.1<br><sub>15,14,4,2,4</sub> | 8.5 · –<br><sub>o 44% · u 56%</sub> | 7.0<br><sub>7,12,6,7,4</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 0.9<br><sub>0,1,1,1,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.2 | 1.3 | 16.0 |
| Ryan Dunn (PHX) | 99% | 21.6<br><sub>16,24,20,18,21</sub> | 5.5<br><sub>2,5,2,4,6</sub> |  | 4.5<br><sub>4,7,6,1,5</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.3<br><sub>2,1,2,0,0</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.8 | 0.5 | 0.7 | 11.3 |
| Jamaree Bouyea (PHX) | 88% | 19.6<br><sub>23,21,16,15,31</sub> | 7.5<br><sub>6,10,5,6,11</sub> |  | 2.4<br><sub>5,1,0,1,4</sub> |  | 3.0<br><sub>4,5,0,4,2</sub> |  | 0.5<br><sub>0,1,1,0,1</sub> |  | 0.8 | 0.4 | 1.1 | 12.9 |
| Luke Kennard (PHX) | 99% | 18.8<br><sub>-,-,14,18,13</sub> | 7.1<br><sub>-,-,2,12,0</sub> |  | 2.0<br><sub>-,-,2,2,1</sub> |  | 1.6<br><sub>-,-,0,2,1</sub> |  | 1.0<br><sub>-,-,0,2,0</sub> |  | 0.6 | 0.1 | 0.7 | 10.7 |
| Rasheer Fleming (PHX) | 88% | 17.0<br><sub>2,18,14,13,22</sub> | 6.0<br><sub>0,7,5,1,7</sub> |  | 3.1<br><sub>0,4,4,5,5</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.7<br><sub>0,1,1,0,1</sub> |  | 0.6 | 0.5 | 0.8 | 9.6 |
| Pat Spencer (PHX) | 52% | 8.7<br><sub>2,-,-,-,9</sub> | 3.4<br><sub>0,-,-,-,7</sub> |  | 1.2<br><sub>1,-,-,-,1</sub> |  | 1.5<br><sub>0,-,-,-,1</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 6.2 |
| Drew Timme (PHX) | 80% | 7.6<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.7 |
| Duop Reath (PHX) | 52% | 7.2<br><sub>2,-,-,-,4</sub> | 3.0<br><sub>0,-,-,-,0</sub> |  | 1.5<br><sub>0,-,-,-,0</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.8 |

</details>

<details><summary>if Collin Gillespie plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 99% | 37.8<br><sub>41,39,33,37,38</sub> | 30.2<br><sub>35,19,48,29,39</sub> | 30.5 · –<br><sub>o 47% · u 53%</sub> | 7.5<br><sub>7,13,7,8,7</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 8.0<br><sub>13,13,8,7,15</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>1,1,2,3,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.8 | 1.1 | 4.0 | 45.8 |
| Zaccharie Risacher (DAL) | 99% | 32.7<br><sub>26,22,33,29,35</sub> | 12.7<br><sub>13,12,15,20,14</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 5.3<br><sub>3,3,5,2,7</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>1,1,2,2,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.3<br><sub>1,2,1,2,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.1 | 1.0 | 1.4 | 19.6 |
| Daniel Gafford (DAL) | 99% | 31.6<br><sub>30,27,20,33,34</sub> | 14.2<br><sub>9,18,7,13,12</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 8.9<br><sub>7,8,5,13,7</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>3,0,0,6,5</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.4<br><sub>0,0,1,1,0</sub> |  | 1.1 | 1.4 | 1.8 | 25.7 |
| Morez Johnson Jr. (DAL) | 99% | 31.0<br><sub>30,8,35,31,33</sub> | 11.8<br><sub>12,3,14,16,14</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 6.9<br><sub>9,2,9,13,5</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>1,1,5,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.5 | 1.9 | 21.4 |
| Caleb Martin (DAL) | 99% | 29.4<br><sub>36,24,28,26,28</sub> | 9.9<br><sub>11,2,7,16,26</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>4,3,3,1,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.9<br><sub>2,3,5,4,0</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 1.3<br><sub>2,0,1,4,4</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.5 | 1.4 | 17.2 |
| Santi Aldama (DAL) | 99% | 25.9<br><sub>15,39,25,19,24</sub> | 10.6<br><sub>10,23,7,6,2</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>1,9,8,3,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>0,5,4,3,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.2<br><sub>1,3,1,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.8 | 0.5 | 1.2 | 18.4 |
| Max Christie (DAL) | 99% | 23.5<br><sub>4,12,12,30,23</sub> | 9.8<br><sub>0,3,3,22,9</sub> |  | 2.8<br><sub>1,1,2,2,2</sub> |  | 1.3<br><sub>0,0,0,3,0</sub> |  | 1.6<br><sub>0,1,0,6,3</sub> |  | 0.5 | 0.3 | 0.9 | 13.8 |
| Walter Clayton Jr. (DAL) | 99% | 19.1<br><sub>9,15,19,17,10</sub> | 8.0<br><sub>5,11,14,3,0</sub> |  | 2.2<br><sub>0,1,0,1,0</sub> |  | 3.0<br><sub>2,4,2,5,2</sub> |  | 1.1<br><sub>1,3,2,1,0</sub> |  | 0.6 | 0.2 | 1.4 | 13.2 |
| Sergio de Larrea (DAL) | 58% | 14.2<br><sub>-,-,-,-,9</sub> | 4.9<br><sub>-,-,-,-,1</sub> |  | 2.6<br><sub>-,-,-,-,3</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.2 | 0.8 | 8.6 |
| Marcus Sasser (DAL) | 58% | 12.0<br><sub>-,9,2,-,2</sub> | 4.3<br><sub>-,0,0,-,0</sub> |  | 1.1<br><sub>-,0,0,-,0</sub> |  | 1.3<br><sub>-,0,0,-,0</sub> |  | 0.5<br><sub>-,0,0,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 6.7 |
| Moussa Cisse (DAL) | 76% | 10.0<br><sub>-,19,10,5,4</sub> | 3.0<br><sub>-,2,3,0,0</sub> |  | 3.9<br><sub>-,9,6,5,0</sub> |  | 0.3<br><sub>-,0,1,0,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.7 | 0.5 | 7.2 |
| Devin Booker (PHX) | 99% | 35.9<br><sub>36,36,39,37,28</sub> | 29.2<br><sub>40,34,35,40,26</sub> | 29.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>4,7,9,4,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 5.5<br><sub>4,6,5,7,1</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 2.4<br><sub>2,6,1,3,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.2 | 3.0 | 38.3 |
| Miles Bridges (PHX) | 99% | 31.0<br><sub>25,34,38,38,27</sub> | 16.3<br><sub>12,26,19,23,8</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 5.9<br><sub>5,5,6,4,4</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.7<br><sub>3,2,1,1,0</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>3,3,2,3,0</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.4 | 1.4 | 24.9 |
| Dejounte Murray (PHX) | 99% | 25.7<br><sub>25,27,32,31,17</sub> | 12.8<br><sub>7,9,15,18,3</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>4,4,3,5,2</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 4.3<br><sub>1,3,5,5,3</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.1<br><sub>1,1,1,0,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.2 | 0.3 | 2.4 | 21.0 |
| Collin Gillespie (PHX) | 100% | 24.3<br><sub>-,-,-,-,-</sub> | 10.7<br><sub>-,-,-,-,-</sub> |  | 3.2<br><sub>-,-,-,-,-</sub> |  | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.1 | 0.1 | 1.4 | 17.6 |
| Oso Ighodaro (PHX) | 99% | 23.3<br><sub>25,16,25,23,27</sub> | 5.8<br><sub>4,2,6,4,4</sub> |  | 5.1<br><sub>4,3,7,9,4</sub> |  | 2.7<br><sub>5,0,2,3,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.8 | 1.2 | 13.7 |
| Jordan Goodwin (PHX) | 99% | 21.6<br><sub>30,24,20,24,24</sub> | 8.2<br><sub>6,6,12,9,6</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>8,3,2,6,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>7,1,2,2,2</sub> |  | 1.3<br><sub>2,0,4,2,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.2 | 0.8 | 14.8 |
| Khaman Maluach (PHX) | 99% | 20.1<br><sub>21,31,22,23,17</sub> | 7.2<br><sub>15,14,4,2,4</sub> | 8.5 · –<br><sub>o 44% · u 56%</sub> | 6.2<br><sub>7,12,6,7,4</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 0.7<br><sub>0,1,1,1,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.1 | 1.2 | 14.1 |
| Ryan Dunn (PHX) | 99% | 19.2<br><sub>16,24,20,18,21</sub> | 5.0<br><sub>2,5,2,4,6</sub> |  | 4.0<br><sub>4,7,6,1,5</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.2<br><sub>2,1,2,0,0</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.7 | 0.4 | 0.6 | 10.2 |
| Luke Kennard (PHX) | 99% | 15.8<br><sub>-,-,14,18,13</sub> | 6.1<br><sub>-,-,2,12,0</sub> |  | 1.7<br><sub>-,-,2,2,1</sub> |  | 1.4<br><sub>-,-,0,2,1</sub> |  | 0.8<br><sub>-,-,0,2,0</sub> |  | 0.5 | 0.1 | 0.6 | 9.2 |
| Jamaree Bouyea (PHX) | 88% | 13.9<br><sub>23,21,16,15,31</sub> | 5.5<br><sub>6,10,5,6,11</sub> |  | 1.7<br><sub>5,1,0,1,4</sub> |  | 2.1<br><sub>4,5,0,4,2</sub> |  | 0.3<br><sub>0,1,1,0,1</sub> |  | 0.6 | 0.3 | 0.8 | 9.3 |
| Rasheer Fleming (PHX) | 88% | 13.4<br><sub>2,18,14,13,22</sub> | 4.9<br><sub>0,7,5,1,7</sub> |  | 2.5<br><sub>0,4,4,5,5</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.5<br><sub>0,1,1,0,1</sub> |  | 0.5 | 0.3 | 0.6 | 7.9 |
| Pat Spencer (PHX) | 52% | 6.7<br><sub>2,-,-,-,9</sub> | 2.9<br><sub>0,-,-,-,7</sub> |  | 1.0<br><sub>1,-,-,-,1</sub> |  | 1.2<br><sub>0,-,-,-,1</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.1 |
| Drew Timme (PHX) | 80% | 6.0<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.0 |
| Duop Reath (PHX) | 52% | 5.8<br><sub>2,-,-,-,4</sub> | 2.6<br><sub>0,-,-,-,0</sub> |  | 1.2<br><sub>0,-,-,-,0</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.1 |

</details>


### MEM @ LAC
Out: Bradley Beal (LAC), Darius Garland (LAC), Isaiah Jackson (LAC), GG Jackson (MEM), Ty Jerome (MEM)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.6–108.2 | MEM 75% | 1.34 / 3.95 | LAC +9.5 | 225.5 | LAC +9.5 covers 50%; o220.5 61% |
| Expected (weighted by chance each plays) | 117.7–108.0 | MEM 75% | 1.33 / 4.02 | LAC +9.5 | 225.5 | LAC +9.5 covers 49%; o220.5 61% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Lawson Lovering (MEM) | Day-To-Day | 70% | 5.8 | 1.8 | 1.4 | 0.3 | 0.0 | 0.2 | 0.1 | 0.4 | 3.5 | small |

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward | 99% | 29.5<br><sub>33,24,36,31,25</sub> | 19.1<br><sub>27,11,31,18,24</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 7.3<br><sub>10,5,6,9,3</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>4,0,3,6,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>2,1,7,4,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.4 | 2.5 | 30.1 |
| Cam Spencer | 99% | 29.4<br><sub>32,27,36,34,32</sub> | 15.1<br><sub>20,25,11,14,21</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>4,5,6,3,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>11,3,7,7,11</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>3,2,1,3,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.2 | 0.2 | 2.1 | 25.2 |
| Cameron Boozer | 99% | 22.5<br><sub>-,-,-,20,21</sub> | 11.7<br><sub>-,-,-,11,9</sub> | 13.5 · –<br><sub>o 44% · u 56%</sub> | 6.3<br><sub>-,-,-,6,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>-,-,-,2,6</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.0<br><sub>-,-,-,0,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.6 | 0.5 | 2.2 | 21.8 |
| Jaylen Wells | 99% | 22.3<br><sub>24,24,23,11,27</sub> | 9.5<br><sub>11,0,6,7,14</sub> | 7.5 · –<br><sub>o 55% · u 45%</sub> | 3.0<br><sub>5,4,5,2,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.3<br><sub>2,0,0,0,2</sub> |  | 1.3<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.1 | 0.7 | 13.7 |
| Kris Murray | 98% | 21.7<br><sub>31,23,31,28,22</sub> | 5.0<br><sub>7,0,8,7,6</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>6,2,6,7,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>2,0,1,6,2</sub> |  | 0.5<br><sub>1,0,2,1,2</sub> |  | 0.9 | 0.4 | 0.7 | 10.4 |
| Jerami Grant | 99% | 21.3<br><sub>21,21,20,26,20</sub> | 11.0<br><sub>11,12,9,9,19</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>0,1,2,4,4</sub> |  | 1.5<br><sub>3,2,0,2,1</sub> |  | 1.4<br><sub>1,0,1,3,5</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.6 | 0.4 | 1.0 | 14.7 |
| Zach Edey | 98% | 20.2<br><sub>26,19,25,15,22</sub> | 9.2<br><sub>6,9,6,11,9</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 7.3<br><sub>6,6,8,8,5</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>0,0,3,1,2</sub> |  | 0.0<br><sub>0,1,0,0,0</sub> |  | 0.4 | 0.9 | 1.2 | 17.5 |
| Scotty Pippen Jr. | 98% | 17.6<br><sub>12,18,15,17,22</sub> | 8.8<br><sub>3,12,5,0,20</sub> |  | 2.4<br><sub>4,1,2,3,3</sub> |  | 2.8<br><sub>2,2,0,2,4</sub> |  | 0.9<br><sub>1,1,1,0,2</sub> |  | 1.1 | 0.2 | 1.6 | 14.0 |
| Javon Small | 99% | 16.1<br><sub>17,21,12,14,16</sub> | 7.8<br><sub>11,10,4,10,0</sub> |  | 2.5<br><sub>1,3,2,4,2</sub> |  | 3.3<br><sub>6,5,1,1,3</sub> |  | 0.9<br><sub>3,2,0,2,0</sub> |  | 0.6 | 0.1 | 1.2 | 13.6 |
| Isaiah Stewart | 99% | 16.1<br><sub>20,21,22,21,12</sub> | 8.4<br><sub>11,3,14,12,9</sub> |  | 3.9<br><sub>5,4,5,5,5</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.5<br><sub>2,0,0,0,1</sub> |  | 0.2 | 0.8 | 0.9 | 13.0 |
| Taylor Hendricks | 98% | 15.1<br><sub>12,22,11,12,15</sub> | 6.6<br><sub>2,13,2,3,10</sub> |  | 3.0<br><sub>2,3,1,2,4</sub> |  | 0.8<br><sub>0,1,0,1,0</sub> |  | 0.7<br><sub>0,2,0,0,2</sub> |  | 0.5 | 0.4 | 0.7 | 10.3 |
| Jahmai Mashack | 91% | 9.0<br><sub>12,16,11,-,-</sub> | 2.0<br><sub>4,3,0,-,-</sub> |  | 1.2<br><sub>2,2,1,-,-</sub> |  | 1.0<br><sub>1,1,2,-,-</sub> |  | 0.1<br><sub>0,1,0,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 4.3 |
| Olivier-Maxence Prosper | 67% | 8.5<br><sub>-,5,-,12,5</sub> | 4.2<br><sub>-,6,-,0,0</sub> |  | 1.6<br><sub>-,0,-,1,0</sub> |  | 0.5<br><sub>-,0,-,1,0</sub> |  | 0.3<br><sub>-,1,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 6.2 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram | 98% | 33.0<br><sub>26,9,30,24,36</sub> | 18.9<br><sub>12,5,22,6,11</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 5.1<br><sub>4,4,3,3,3</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 4.1<br><sub>1,3,2,0,6</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>1,0,3,1,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.7 | 3.0 | 28.1 |
| Max Strus | 99% | 32.9<br><sub>20,26,36,20,37</sub> | 12.4<br><sub>3,8,25,5,18</sub> |  | 5.6<br><sub>3,2,5,4,12</sub> |  | 3.5<br><sub>0,2,2,1,4</sub> |  | 2.5<br><sub>1,2,7,1,4</sub> |  | 0.9 | 0.2 | 1.7 | 21.6 |
| Aaron Gordon | 99% | 31.0<br><sub>-,-,-,23,32</sub> | 14.0<br><sub>-,-,-,13,19</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>-,-,-,7,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>-,-,-,1,5</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.2<br><sub>-,-,-,0,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.6 | 1.8 | 23.0 |
| Keaton Wagler | 99% | 26.7<br><sub>26,24,28,31,-</sub> | 13.8<br><sub>14,20,9,7,-</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>3,4,3,5,-</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 3.1<br><sub>2,1,2,2,-</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.5<br><sub>1,3,1,0,-</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.2 | 1.8 | 20.7 |
| Brook Lopez | 99% | 26.1<br><sub>22,18,28,20,22</sub> | 12.6<br><sub>7,9,21,12,18</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 4.9<br><sub>3,2,8,0,7</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 2.0<br><sub>0,2,1,1,3</sub> |  | 1.7<br><sub>1,3,3,4,5</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.6 | 1.1 | 1.1 | 19.5 |
| Kobe Sanders | 96% | 25.7<br><sub>24,26,29,19,26</sub> | 9.7<br><sub>9,6,9,4,16</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>3,2,0,1,4</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>2,0,2,2,0</sub> |  | 1.4<br><sub>3,0,1,0,4</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.2 | 1.3 | 14.7 |
| Baba Miller | 86% | 25.1<br><sub>16,31,26,23,27</sub> | 11.2<br><sub>4,7,15,7,11</sub> | 8.5 · –<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>2,5,9,5,6</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>1,3,3,4,3</sub> |  | 0.7<br><sub>0,1,0,0,1</sub> |  | 0.9 | 0.8 | 1.5 | 18.5 |
| Jalen Pickett | 52% | 18.7<br><sub>-,12,-,23,17</sub> | 6.9<br><sub>-,8,-,5,6</sub> |  | 2.0<br><sub>-,1,-,0,0</sub> |  | 3.5<br><sub>-,3,-,5,5</sub> |  | 0.9<br><sub>-,2,-,1,0</sub> |  | 0.5 | 0.1 | 1.1 | 12.4 |
| Yanic Konan Niederhauser | 91% | 18.1<br><sub>-,20,-,20,15</sub> | 6.9<br><sub>-,9,-,10,8</sub> |  | 4.8<br><sub>-,7,-,6,5</sub> |  | 0.6<br><sub>-,0,-,0,0</sub> |  | 0.2<br><sub>-,0,-,1,0</sub> |  | 0.5 | 1.0 | 1.2 | 12.2 |
| Gradey Dick | 72% | 17.9<br><sub>9,18,17,19,13</sub> | 7.4<br><sub>9,5,5,2,5</sub> |  | 3.2<br><sub>2,0,6,11,3</sub> |  | 1.3<br><sub>0,0,2,3,3</sub> |  | 0.8<br><sub>1,1,1,0,1</sub> |  | 0.7 | 0.2 | 0.8 | 11.9 |
| Cam Christie | 64% | 12.8<br><sub>-,15,-,9,6</sub> | 4.7<br><sub>-,7,-,11,0</sub> |  | 1.8<br><sub>-,1,-,3,0</sub> |  | 1.1<br><sub>-,2,-,1,1</sub> |  | 0.5<br><sub>-,1,-,3,0</sub> |  | 0.5 | 0.1 | 0.7 | 7.5 |
| Zeke Nnaji | 38% | 11.4<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.5 | 0.6 | 6.9 |
| Nick Martinelli | 52% | 11.2<br><sub>3,11,-,9,-</sub> | 4.4<br><sub>0,4,-,6,-</sub> |  | 2.7<br><sub>1,5,-,1,-</sub> |  | 1.0<br><sub>0,3,-,0,-</sub> |  | 0.3<br><sub>0,0,-,0,-</sub> |  | 0.3 | 0.2 | 0.6 | 8.1 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-26/`._
