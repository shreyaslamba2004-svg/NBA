# NBA model · Wed 23 Dec 2026 (US date)

Updated **Thu 24 Dec, 08:15 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-23/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant PRA over 49.5 (50+) | HOU @ PHI | draftkings | 19.40 | 15.60 | 8.42 | 11.9% | 4.8% | 6.4% | +24.4% | +130.5% | 0.3% |
| Devin Booker PTS over 49.5 (50+) | IND @ PHX | draftkings | 28.00 | 22.83 | 12.58 | 8.0% | 3.3% | 4.4% | +22.6% | +122.5% | 0.2% |
| Devin Booker PR over 49.5 (50+) | IND @ PHX | draftkings | 16.80 | 13.77 | 7.66 | 13.1% | 5.6% | 7.3% | +21.9% | +119.4% | 0.4% |
| Baba Miller PTS over 14.5 (15+) | GSW @ LAC | draftkings | 12.00 | 9.94 | 5.60 | 17.8% | 7.8% | 10.1% | +20.7% | +114.1% | 0.5% |
| Devin Booker PTS over 44.5 (45+) | IND @ PHX | draftkings | 15.20 | 12.59 | 7.11 | 14.1% | 6.2% | 7.9% | +20.7% | +113.9% | 0.4% |
| Cooper Flagg PTS over 49.5 (50+) | DAL @ SAC | draftkings | 30.00 | 25.19 | 14.49 | 6.9% | 3.1% | 4.0% | +19.1% | +107.1% | 0.2% |
| Scoot Henderson AST over 5.5 (6+) | POR @ BOS | draftkings | 10.80 | 9.09 | 5.25 | 19.0% | 8.6% | 11.0% | +18.8% | +105.6% | 0.5% |
| Kevin Durant PRA over 44.5 (45+) | HOU @ PHI | draftkings | 9.60 | 8.14 | 4.76 | 21.0% | 9.7% | 12.3% | +17.9% | +101.7% | 0.5% |
| Devin Booker AST over 9.5 (10+) | IND @ PHX | draftkings | 17.20 | 14.86 | 8.97 | 11.2% | 5.4% | 6.7% | +15.7% | +91.9% | 0.2% |
| Kevin Durant PR over 44.5 (45+) | HOU @ PHI | draftkings | 17.40 | 15.08 | 9.13 | 11.0% | 5.4% | 6.6% | +15.4% | +90.6% | 0.2% |
| Giannis Antetokounmpo PA over 54.5 (55+) | CHI @ MIA | draftkings | 22.00 | 19.08 | 11.55 | 8.7% | 4.2% | 5.2% | +15.4% | +90.5% | 0.2% |
| Cooper Flagg PRA over 64.5 (65+) | DAL @ SAC | draftkings | 20.20 | 17.70 | 10.94 | 9.1% | 4.6% | 5.7% | +14.1% | +84.6% | 0.2% |
| Cooper Flagg PTS over 44.5 (45+) | DAL @ SAC | draftkings | 15.40 | 13.59 | 8.49 | 11.8% | 6.1% | 7.4% | +13.3% | +81.3% | 0.2% |
| Darius Garland AST over 11.5 (12+) | GSW @ LAC | draftkings | 12.80 | 11.31 | 7.08 | 14.1% | 7.3% | 8.8% | +13.2% | +80.7% | 0.3% |
| Trae Young AST over 15.5 (16+) | CLE @ WAS | draftkings | 22.00 | 19.46 | 12.19 | 8.2% | 4.2% | 5.1% | +13.1% | +80.5% | 0.2% |
| Trae Young AST over 13.5 (14+) | CLE @ WAS | draftkings | 10.70 | 9.46 | 5.93 | 16.9% | 8.7% | 10.6% | +13.1% | +80.3% | 0.3% |
| Devin Booker PR over 44.5 (45+) | IND @ PHX | draftkings | 8.40 | 7.43 | 4.66 | 21.4% | 11.1% | 13.5% | +13.1% | +80.2% | 0.4% |
| De'Andre Hunter AST over 3.5 (4+) | DAL @ SAC | draftkings | 7.20 | 6.45 | 4.14 | 24.2% | 13.0% | 15.5% | +11.7% | +74.1% | 0.5% |
| Kevin Durant PR over 39.5 (40+) | HOU @ PHI | draftkings | 8.50 | 7.66 | 4.97 | 20.1% | 11.0% | 13.1% | +11.0% | +70.9% | 0.4% |
| Devin Booker PTS over 39.5 (40+) | IND @ PHX | draftkings | 7.30 | 6.59 | 4.29 | 23.3% | 12.8% | 15.2% | +10.8% | +70.3% | 0.4% |
| Deni Avdija AST over 11.5 (12+) | POR @ BOS | draftkings | 16.40 | 14.79 | 9.64 | 10.4% | 5.7% | 6.8% | +10.8% | +70.2% | 0.2% |
| Daniel Gafford PR over 29.5 (30+) | DAL @ SAC | draftkings | 9.10 | 8.29 | 5.48 | 18.2% | 10.3% | 12.1% | +9.9% | +66.1% | 0.3% |
| Devin Booker AST over 7.5 (8+) | IND @ PHX | draftkings | 5.98 | 5.47 | 3.66 | 27.3% | 15.6% | 18.3% | +9.3% | +63.5% | 0.5% |
| Bam Adebayo PR over 44.5 (45+) | CHI @ MIA | draftkings | 12.20 | 11.16 | 7.47 | 13.4% | 7.7% | 9.0% | +9.3% | +63.4% | 0.2% |
| Shai Gilgeous-Alexander AST over 9.5 (10+) | OKC @ NOP | draftkings | 9.80 | 8.98 | 6.00 | 16.7% | 9.5% | 11.1% | +9.2% | +63.2% | 0.3% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker AST over 6.5 (7+) | IND @ PHX | draftkings | 3.69 | 3.51 | 2.54 | 39.4% | 25.3% | 28.5% | +5.2% | +45.2% | 0.5% |

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| SAC to win | DAL @ SAC | draftkings | 3.42 | Naji Marshall | 31.2% | 27.0% | +13.8% |
| Anthony Davis AST over 3.5 (4+) | CLE @ WAS | draftkings | 3.85 | Anthony Davis | void | 39.7% | +7.5% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| NOP to win | OKC @ NOP | draftkings | 2.13 | 1.95 | 3.39 | 29.5% | 51.3% | 51.3% | +9.4% | -37.2% | 2.0% |
| Baba Miller PTS over 9.5 (10+) | GSW @ LAC | draftkings | 3.32 | 3.06 | 2.09 | 48.0% | 28.1% | 32.6% | +8.3% | +59.2% | 0.9% |
| Scoot Henderson AST over 3.5 (4+) | POR @ BOS | draftkings | 3.06 | 2.87 | 2.01 | 49.7% | 30.5% | 34.9% | +6.7% | +52.1% | 0.8% |
| Mikel Brown Jr. PA under 20.5 | SAS @ BKN | draftkings | 1.92 | 1.82 | 1.31 | 76.3% | 48.7% | 55.0% | +5.4% | +46.4% | 1.5% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| DET @ ATL | Thu 24 Dec 11:00 | 112.5–110.4 | DET 56% | 1.79 / 2.27 | ATL +2.5 | 222.5 | ATL -2.5 covers 38%; o219.5 57% |
| CHA @ ORL | Thu 24 Dec 11:00 | 106.8–108.5 | CHA 45% | 2.21 / 1.83 | ORL -2.5 | 215.5 | ORL -3.5 covers 45%; o208.5 64% |
| CLE @ WAS | Thu 24 Dec 11:00 | 118.7–110.7 | CLE 72% | 1.40 / 3.51 | WAS +8.5 | 229.5 | WAS +8.5 covers 51%; o225.5 58% |
| POR @ BOS | Thu 24 Dec 11:30 | 105.1–117.5 | POR 19% | 5.30 / 1.23 | BOS -12.5 | 222.5 | BOS -10.5 covers 56%; o215.5 65% |
| SAS @ BKN | Thu 24 Dec 11:30 | 115.1–107.7 | SAS 70% | 1.42 / 3.38 | BKN +7.5 | 222.5 | BKN +11.5 covers 62%; o215.5 65% |
| CHI @ MIA | Thu 24 Dec 11:30 | 115.4–125.3 | CHI 24% | 4.19 / 1.31 | MIA -10.5 | 240.5 | MIA -8.5 covers 54%; o236.5 59% |
| UTA @ NYK | Thu 24 Dec 11:30 | 109.5–115.8 | UTA 33% | 3.01 / 1.50 | NYK -6.5 | 225.5 | NYK -6.5 covers 49%; o224.5 52% |
| HOU @ PHI | Thu 24 Dec 11:30 | 112.6–105.6 | HOU 69% | 1.45 / 3.20 | PHI +6.5 | 217.5 | PHI +5.5 covers 46%; o224.5 37% |
| TOR @ MEM | Thu 24 Dec 12:00 | 106.5–112.3 | TOR 34% | 2.93 / 1.52 | MEM -5.5 | 218.5 | MEM -6.5 covers 48%; o218.5 50% |
| MIN @ MIL | Thu 24 Dec 12:00 | 117.7–108.3 | MIN 75% | 1.34 / 3.96 | MIL +9.5 | 225.5 | MIL +11.5 covers 56%; o226.5 48% |
| OKC @ NOP | Thu 24 Dec 12:00 | 117.3–109.9 | OKC 71% | 1.42 / 3.39 | NOP +7.5 | 227.5 | NOP +2.5 covers 35%; o226.5 51% |
| IND @ PHX | Thu 24 Dec 13:00 | 110.5–115.2 | IND 37% | 2.68 / 1.60 | PHX -4.5 | 225.5 | PHX -2.5 covers 57%; o223.5 54% |
| DEN @ LAL | Thu 24 Dec 14:00 | 111.5–117.8 | DEN 33% | 3.04 / 1.49 | LAL -6.5 | 229.5 | LAL -3.5 covers 58%; o234.5 39% |
| DAL @ SAC | Thu 24 Dec 14:00 | 117.4–110.5 | DAL 69% | 1.45 / 3.21 | SAC +6.5 | 227.5 | SAC +7.5 covers 52%; o228.5 49% |
| GSW @ LAC | Thu 24 Dec 14:30 | 110.8–109.8 | GSW 53% | 1.88 / 2.13 | LAC +1.5 | 220.5 | LAC +4.5 covers 59%; o229.5 31% |

### DET @ ATL
Out: Mouhamed Gueye (ATL), Jalen Johnson (ATL), CJ McCollum (ATL), Asa Newell (ATL), Aaron Wiggins (ATL), Cade Cunningham (DET), Jalen Duren (DET), Taurean Prince (DET)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Isaiah Joe RA under 5.5 | DET @ ATL | draftkings | 2.10 | 2.09 | 1.70 | 58.9% | 44.6% | 47.8% | +0.4% | +23.8% | 0.1% |
| Corey Kispert REB over 3.5 (4+) | DET @ ATL | draftkings | 2.28 | 2.27 | 1.85 | 54.0% | 41.1% | 44.0% | +0.3% | +23.1% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.5–110.4 | DET 56% | 1.79 / 2.27 | ATL +2.5 | 222.5 | ATL -2.5 covers 38%; o219.5 57% |
| Expected (weighted by chance each plays) | 112.4–110.3 | DET 56% | 1.80 / 2.26 | ATL +2.5 | 222.5 | ATL -2.5 covers 38%; o219.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Rafael Castro (ATL) | Questionable | 55% | 8.6 | 3.7 | 1.6 | 0.8 | 0.2 | 0.3 | 0.2 | 0.4 | 6.0 | small |

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 31.6<br><sub>35,31,36,31,36</sub> | 16.0<br><sub>21,14,15,23,21</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>2,5,1,1,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 4.5<br><sub>3,5,5,4,6</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>5,2,3,4,5</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.3 | 2.2 | 23.7 |
| Duncan Robinson | 99% | 29.4<br><sub>32,30,29,34,33</sub> | 14.4<br><sub>10,17,11,15,22</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>3,3,1,3,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>2,4,2,6,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.5<br><sub>1,3,3,5,5</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.2 | 1.1 | 19.1 |
| Ausar Thompson | 99% | 29.1<br><sub>32,28,31,30,31</sub> | 12.0<br><sub>12,12,18,12,12</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 7.4<br><sub>9,11,13,8,5</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 5.1<br><sub>6,5,4,7,13</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.7 | 1.1 | 1.9 | 24.5 |
| Isaiah Joe | 98% | 27.0<br><sub>35,-,31,27,30</sub> | 13.2<br><sub>15,-,13,6,14</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>4,-,0,4,0</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>7,-,3,1,8</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>3,-,3,0,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.2 | 1.1 | 18.4 |
| John Collins | 99% | 26.7<br><sub>18,30,30,30,31</sub> | 13.8<br><sub>8,15,13,16,17</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 5.8<br><sub>1,5,13,10,5</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.2<br><sub>2,2,3,4,0</sub> |  | 1.5<br><sub>0,3,1,3,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.8 | 1.7 | 20.8 |
| Kevin Huerter | 99% | 25.9<br><sub>19,22,34,29,25</sub> | 10.7<br><sub>8,10,17,15,8</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>1,3,2,2,3</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 2.9<br><sub>3,3,6,6,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.3<br><sub>0,1,3,3,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.5 | 1.4 | 16.5 |
| Paul Reed | 91% | 20.4<br><sub>-,-,-,18,21</sub> | 10.0<br><sub>-,-,-,4,12</sub> |  | 6.0<br><sub>-,-,-,5,8</sub> |  | 1.6<br><sub>-,-,-,1,2</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 1.2 | 0.9 | 1.2 | 17.5 |
| Ronald Holland II | 99% | 15.0<br><sub>16,21,16,18,12</sub> | 6.6<br><sub>9,11,11,7,9</sub> |  | 3.0<br><sub>3,3,2,4,2</sub> |  | 1.1<br><sub>0,2,3,2,1</sub> |  | 0.5<br><sub>0,1,1,1,1</sub> |  | 0.8 | 0.3 | 0.8 | 10.7 |
| Javonte Green | 99% | 11.9<br><sub>-,-,-,7,9</sub> | 4.6<br><sub>-,-,-,3,6</sub> |  | 1.8<br><sub>-,-,-,0,0</sub> |  | 0.4<br><sub>-,-,-,0,1</sub> |  | 0.5<br><sub>-,-,-,0,2</sub> |  | 0.7 | 0.2 | 0.4 | 6.8 |
| Ebuka Okorie | 88% | 10.9<br><sub>15,19,12,16,12</sub> | 5.5<br><sub>10,4,8,14,6</sub> |  | 0.6<br><sub>0,0,1,0,0</sub> |  | 1.0<br><sub>0,2,2,1,1</sub> |  | 0.3<br><sub>0,0,1,2,0</sub> |  | 0.5 | 0.2 | 0.8 | 7.1 |
| Tolu Smith | 58% | 9.6<br><sub>25,16,18,-,-</sub> | 3.5<br><sub>4,0,9,-,-</sub> |  | 3.5<br><sub>9,6,5,-,-</sub> |  | 0.6<br><sub>3,1,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.2 | 0.5 | 0.6 | 7.6 |
| Elijah Harkless | 38% | 7.8<br><sub>-,2,-,-,-</sub> | 2.9<br><sub>-,0,-,-,-</sub> |  | 1.0<br><sub>-,0,-,-,-</sub> |  | 1.7<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.7 | 5.5 |
| Chaz Lanier | 52% | 6.7<br><sub>10,23,3,-,-</sub> | 2.6<br><sub>5,14,3,-,-</sub> |  | 0.5<br><sub>0,1,0,-,-</sub> |  | 0.4<br><sub>0,3,0,-,-</sub> |  | 0.3<br><sub>1,4,1,-,-</sub> |  | 0.2 | 0.0 | 0.1 | 3.6 |

</details>

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nickeil Alexander-Walker | 99% | 35.7<br><sub>34,31,33,32,36</sub> | 25.2<br><sub>24,15,32,24,22</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>3,1,4,7,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>2,3,4,6,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.2<br><sub>3,3,5,3,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.2 | 0.7 | 2.8 | 32.4 |
| Dyson Daniels | 99% | 35.6<br><sub>27,30,35,33,34</sub> | 11.0<br><sub>2,7,12,8,6</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 8.6<br><sub>4,15,11,9,6</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 6.4<br><sub>3,11,8,7,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 0.5<br><sub>0,0,0,0,0</sub> |  | 2.9 | 0.5 | 1.9 | 25.9 |
| Onyeka Okongwu | 99% | 34.3<br><sub>25,28,29,26,36</sub> | 16.9<br><sub>22,18,17,9,28</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 8.6<br><sub>5,5,8,8,10</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 3.0<br><sub>3,2,2,3,5</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>2,4,3,1,6</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.1 | 1.1 | 1.9 | 28.5 |
| Kingston Flemings | 93% | 33.9<br><sub>39,34,35,33,36</sub> | 11.8<br><sub>16,18,19,12,14</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>4,2,6,2,6</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 6.4<br><sub>17,6,3,6,8</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 0.9<br><sub>0,0,2,2,0</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 1.0 | 0.3 | 3.0 | 22.3 |
| Luguentz Dort | 99% | 32.9<br><sub>-,29,33,30,33</sub> | 12.0<br><sub>-,5,11,6,15</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>-,3,5,4,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.7<br><sub>-,1,4,0,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>-,1,0,2,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.4 | 0.4 | 1.5 | 17.7 |
| Corey Kispert | 96% | 26.1<br><sub>20,19,25,31,21</sub> | 14.0<br><sub>10,7,16,15,9</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>8,2,4,3,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>1,1,2,5,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>2,1,2,2,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.5 | 0.2 | 1.3 | 20.0 |
| Zuby Ejiofor | 98% | 21.9<br><sub>27,19,20,18,18</sub> | 8.2<br><sub>13,7,9,8,12</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>8,4,8,3,1</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.4<br><sub>0,0,1,1,0</sub> |  | 0.8<br><sub>2,0,2,1,2</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.5 | 0.5 | 1.0 | 14.3 |
| Jock Landale | 76% | 18.0<br><sub>23,11,19,22,12</sub> | 7.8<br><sub>19,7,4,9,0</sub> |  | 4.6<br><sub>8,3,5,5,3</sub> |  | 1.5<br><sub>2,0,1,4,2</sub> |  | 0.8<br><sub>5,1,0,0,0</sub> |  | 0.4 | 0.6 | 0.9 | 13.9 |
| RayJ Dennis | 58% | 12.0<br><sub>-,4,-,9,11</sub> | 5.0<br><sub>-,4,-,5,2</sub> |  | 1.6<br><sub>-,1,-,0,0</sub> |  | 1.9<br><sub>-,0,-,1,0</sub> |  | 0.6<br><sub>-,0,-,1,0</sub> |  | 0.5 | 0.1 | 0.9 | 8.5 |
| Jalen Wilson | 48% | 10.2<br><sub>-,3,-,6,-</sub> | 4.1<br><sub>-,0,-,3,-</sub> |  | 1.6<br><sub>-,0,-,1,-</sub> |  | 0.7<br><sub>-,0,-,0,-</sub> |  | 0.3<br><sub>-,0,-,1,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.4 |
| Dorian Finney-Smith | 48% | 9.0<br><sub>-,4,-,-,4</sub> | 2.2<br><sub>-,0,-,-,2</sub> |  | 1.5<br><sub>-,0,-,-,1</sub> |  | 0.5<br><sub>-,0,-,-,0</sub> |  | 0.2<br><sub>-,0,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.1 |

</details>


### CHA @ ORL
Out: Paolo Banchero (ORL), Goga Bitadze (ORL), Jonathan Isaac (ORL), Noah Penda (ORL), Jase Richardson (ORL), Franz Wagner (ORL), Moussa Diabate (CHA), Kon Knueppel (CHA)

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid | 99% | 35.1<br><sub>33,32,36,43,37</sub> | 17.6<br><sub>4,7,14,28,17</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 8.5<br><sub>9,6,8,8,16</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>3,3,6,3,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>0,1,3,2,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.9 | 2.8 | 28.9 |
| Grayson Allen | 99% | 32.6<br><sub>29,28,36,39,36</sub> | 14.9<br><sub>16,7,28,8,22</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>0,3,1,4,6</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>2,5,4,2,4</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.6<br><sub>4,1,5,0,5</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.3 | 1.6 | 21.6 |
| Brandon Miller | 99% | 32.3<br><sub>33,32,17,38,31</sub> | 19.2<br><sub>23,23,7,18,14</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>4,13,5,2,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>4,6,4,4,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.9<br><sub>2,1,1,2,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.7 | 2.1 | 26.9 |
| Coby White | 88% | 29.1<br><sub>30,28,-,36,25</sub> | 19.9<br><sub>21,21,-,30,18</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>2,5,-,1,0</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 4.1<br><sub>6,2,-,4,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>1,3,-,6,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.2 | 2.6 | 27.2 |
| Dennis Schroder | 91% | 21.6<br><sub>12,18,23,16,18</sub> | 7.1<br><sub>2,5,6,2,6</sub> | 5.5 · –<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>2,2,1,0,6</sub> |  | 3.3<br><sub>4,2,6,4,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.7<br><sub>0,0,2,0,0</sub> |  | 0.7 | 0.1 | 1.6 | 12.7 |
| Ryan Kalkbrenner | 99% | 20.9<br><sub>18,21,26,17,26</sub> | 5.7<br><sub>5,7,16,4,10</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 5.9<br><sub>3,10,13,6,7</sub> | 7.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>3,0,1,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.4 | 0.9 | 12.7 |
| Grant Williams | 98% | 17.6<br><sub>22,20,29,13,11</sub> | 5.8<br><sub>8,6,11,5,0</sub> |  | 2.5<br><sub>0,2,4,1,1</sub> |  | 1.0<br><sub>0,1,1,0,0</sub> |  | 0.8<br><sub>2,2,3,1,0</sub> |  | 0.5 | 0.5 | 0.6 | 9.4 |
| Christian Anderson | 98% | 17.5<br><sub>16,19,25,14,18</sub> | 6.6<br><sub>12,14,16,2,7</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>3,2,3,3,4</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.0<br><sub>2,1,4,1,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.0<br><sub>4,4,4,0,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.5 | 0.2 | 1.1 | 10.7 |
| Tidjane Salaun | 86% | 15.3<br><sub>15,14,18,12,15</sub> | 5.5<br><sub>9,9,12,6,10</sub> |  | 3.2<br><sub>2,5,3,2,2</sub> |  | 0.7<br><sub>0,0,3,1,0</sub> |  | 0.8<br><sub>3,3,4,2,2</sub> |  | 0.4 | 0.3 | 0.5 | 9.4 |
| Royce O'Neale | 25% | 14.0<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.5 | 7.0 |
| Sion James | 64% | 11.4<br><sub>4,3,14,-,-</sub> | 2.8<br><sub>0,0,4,-,-</sub> |  | 1.8<br><sub>1,0,2,-,-</sub> |  | 0.9<br><sub>0,0,1,-,-</sub> |  | 0.2<br><sub>0,0,1,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.5 |
| Hannes Steinbach | 52% | 9.2<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 6.3 |
| Kylan Boswell | 2% | 8.7 | 3.9 |  | 1.8 |  | 0.8 |  | 0.3 |  | 0.3 | 0.2 | 0.4 | 6.6 |
| Michael Ajayi | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Liam McNeeley | 38% | 7.5<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.5 |
| PJ Hall | 26% | 7.5<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.4 | 0.5 | 5.6 |

</details>

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Desmond Bane | 99% | 36.1<br><sub>28,31,37,35,27</sub> | 21.5<br><sub>18,22,12,22,30</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>3,3,5,2,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.7<br><sub>4,3,4,4,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>4,7,2,5,7</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.4 | 1.9 | 29.1 |
| Tristan da Silva | 98% | 33.6<br><sub>33,25,33,36,31</sub> | 14.7<br><sub>17,7,12,17,13</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>5,1,4,4,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>5,0,1,2,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>3,1,3,3,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.3 | 1.2 | 20.9 |
| Wendell Carter Jr. | 99% | 33.1<br><sub>26,21,-,35,26</sub> | 11.8<br><sub>7,11,-,7,15</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 8.1<br><sub>7,8,-,10,7</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>0,0,-,2,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0<br><sub>1,3,-,1,0</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 0.8 | 0.8 | 1.5 | 21.9 |
| Anthony Black | 99% | 32.5<br><sub>31,31,33,26,28</sub> | 14.1<br><sub>26,7,9,4,11</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>3,3,5,5,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.7<br><sub>8,1,5,4,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>5,0,1,0,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.5 | 0.6 | 2.1 | 23.5 |
| Jalen Suggs | 99% | 32.0<br><sub>31,26,36,32,25</sub> | 16.9<br><sub>26,11,45,21,22</sub> | 18.5 · –<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>10,3,7,9,2</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 5.5<br><sub>7,7,7,3,11</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>3,1,3,2,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.7 | 0.5 | 3.0 | 27.6 |
| Nikola Vucevic | 96% | 25.0<br><sub>13,12,33,31,26</sub> | 9.6<br><sub>4,13,6,3,18</sub> | 10.5 · –<br><sub>o 45% · u 55%</sub> | 6.5<br><sub>5,6,11,9,7</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>2,2,2,6,3</sub> |  | 1.1<br><sub>0,1,0,1,2</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.5 | 0.5 | 0.9 | 18.6 |
| Kevin Porter Jr. | 91% | 22.9<br><sub>21,21,18,23,19</sub> | 11.8<br><sub>10,15,4,13,12</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>5,4,1,4,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>0,6,1,1,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.8<br><sub>2,2,0,0,1</sub> | 0.5<br><sub>o 52% · u 48%</sub> | 1.3 | 0.2 | 1.8 | 19.3 |
| Jevon Carter | 80% | 16.2<br><sub>12,19,17,-,17</sub> | 5.5<br><sub>2,9,2,-,0</sub> |  | 1.6<br><sub>1,0,0,-,4</sub> |  | 1.6<br><sub>3,3,1,-,1</sub> |  | 0.8<br><sub>0,2,0,-,0</sub> |  | 0.7 | 0.2 | 0.5 | 8.7 |
| Colin Castleton | 52% | 13.6<br><sub>4,3,-,-,17</sub> | 3.7<br><sub>0,3,-,-,2</sub> |  | 3.6<br><sub>1,1,-,-,3</sub> |  | 0.8<br><sub>0,0,-,-,1</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.3 | 0.6 | 8.1 |
| Jamal Cain | 58% | 13.4<br><sub>4,7,-,-,6</sub> | 4.8<br><sub>3,1,-,-,5</sub> |  | 2.5<br><sub>1,0,-,-,5</sub> |  | 0.6<br><sub>0,0,-,-,0</sub> |  | 0.5<br><sub>1,0,-,-,1</sub> |  | 0.3 | 0.1 | 0.5 | 7.8 |
| Alex Morales | 58% | 10.0<br><sub>4,4,-,-,6</sub> | 2.2<br><sub>0,0,-,-,5</sub> |  | 1.6<br><sub>1,0,-,-,0</sub> |  | 0.9<br><sub>0,1,-,-,1</sub> |  | 0.1<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.6 |

</details>


### CLE @ WAS
Out: Justin Champagnie (WAS), Tristan Vukcevic (WAS), Jamir Watkins (WAS), Norchad Omier (CLE), Nae'Qwan Tomlin (CLE), Jaylon Tyson (CLE)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 118.7–110.7 | CLE 72% | 1.40 / 3.51 | WAS +8.5 | 229.5 | WAS +8.5 covers 51%; o225.5 58% |
| Expected (weighted by chance each plays) | 118.7–111.1 | CLE 71% | 1.42 / 3.40 | WAS +7.5 | 229.5 | WAS +8.5 covers 53%; o225.5 59% |
| if Peyton Watson plays | 119.4–110.9 | CLE 73% | 1.38 / 3.67 | WAS +8.5 | 230.5 | WAS +8.5 covers 50%; o225.5 60% |
| if Anthony Davis plays | 118.4–111.8 | CLE 68% | 1.47 / 3.13 | WAS +6.5 | 230.5 | WAS +8.5 covers 55%; o225.5 60% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Peyton Watson (CLE) | Questionable | 55% | 26.2 | 11.7 | 4.2 | 1.9 | 1.1 | 0.8 | 1.0 | 1.4 | 17.8 | full tables below |
| Anthony Davis (WAS) | Questionable | 55% | 34.8 | 23.7 | 11.7 | 3.2 | 0.6 | 1.1 | 1.5 | 2.0 | 38.6 | full tables below |

<details><summary>CLE players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| James Harden | 99% | 36.7<br><sub>36,33,36,34,35</sub> | 22.3<br><sub>24,26,13,22,17</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 5.0<br><sub>5,4,7,4,2</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 7.5<br><sub>9,7,7,8,7</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 3.0<br><sub>3,4,3,2,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.5 | 3.4 | 34.8 |
| Donovan Mitchell | 99% | 36.7<br><sub>36,34,35,37,35</sub> | 29.5<br><sub>23,18,26,28,18</sub> | 25.5 · –<br><sub>o 52% · u 48%</sub> | 4.8<br><sub>6,3,3,2,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.7<br><sub>7,7,3,4,7</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 3.1<br><sub>2,3,2,5,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.7 | 0.3 | 2.9 | 39.9 |
| Evan Mobley | 99% | 35.3<br><sub>35,35,29,36,36</sub> | 19.1<br><sub>12,24,12,13,22</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 9.6<br><sub>8,12,6,9,12</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>4,2,4,1,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>2,3,0,2,4</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.9 | 1.4 | 1.9 | 32.4 |
| Sam Merrill | 99% | 32.7<br><sub>30,30,32,22,34</sub> | 11.9<br><sub>12,12,6,6,26</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>2,3,3,3,2</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 2.8<br><sub>2,2,5,4,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>4,4,2,2,8</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.2 | 0.8 | 18.2 |
| Jarrett Allen | 98% | 32.0<br><sub>32,28,28,27,32</sub> | 15.2<br><sub>15,14,12,11,11</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 10.1<br><sub>12,7,7,5,11</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>2,3,2,0,5</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.4 | 1.3 | 27.5 |
| Craig Porter Jr. | 72% | 24.1<br><sub>-,17,14,26,29</sub> | 5.4<br><sub>-,11,2,6,0</sub> | 5.5 · –<br><sub>o 42% · u 58%</sub> | 5.0<br><sub>-,3,2,7,8</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>-,3,2,8,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 0.3<br><sub>-,1,0,1,0</sub> |  | 1.1 | 0.8 | 1.3 | 14.5 |
| Meleek Thomas | 99% | 23.7<br><sub>17,18,23,20,18</sub> | 10.4<br><sub>13,8,16,5,5</sub> |  | 2.9<br><sub>2,2,3,2,4</sub> |  | 1.9<br><sub>1,0,2,0,3</sub> |  | 1.7<br><sub>2,2,3,1,1</sub> |  | 1.0 | 0.2 | 1.1 | 15.2 |
| Thomas Bryant | 76% | 16.6<br><sub>-,15,13,12,17</sub> | 7.9<br><sub>-,5,5,12,8</sub> |  | 4.6<br><sub>-,2,2,3,2</sub> |  | 0.8<br><sub>-,2,0,2,0</sub> |  | 1.0<br><sub>-,1,0,4,2</sub> |  | 0.4 | 0.5 | 0.6 | 13.4 |
| Tyrese Proctor | 52% | 16.0<br><sub>5,3,-,-,-</sub> | 5.9<br><sub>0,0,-,-,-</sub> |  | 2.2<br><sub>1,2,-,-,-</sub> |  | 1.7<br><sub>0,0,-,-,-</sub> |  | 0.7<br><sub>0,0,-,-,-</sub> |  | 0.6 | 0.1 | 0.8 | 9.8 |
| Mario Hezonja | 48% | 13.9<br><sub>-,3,-,-,-</sub> | 5.6<br><sub>-,3,-,-,-</sub> |  | 3.9<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.7 | 10.6 |
| Khalifa Diop | 52% | 6.5<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.7 | 4.1 |

</details>

<details><summary>WAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Dybantsa | 99% | 37.1<br><sub>34,32,36,37,35</sub> | 19.8<br><sub>15,19,18,10,23</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 7.6<br><sub>4,5,6,9,6</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 3.9<br><sub>4,4,2,6,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>3,1,3,0,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.5 | 2.5 | 31.3 |
| Kyshawn George | 99% | 35.7<br><sub>31,29,34,33,37</sub> | 19.8<br><sub>5,9,18,18,23</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 5.2<br><sub>9,2,6,3,5</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 4.5<br><sub>4,1,6,1,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>0,0,2,3,2</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.2 | 1.1 | 2.5 | 29.6 |
| Trae Young | 99% | 35.6<br><sub>31,36,33,37,34</sub> | 20.9<br><sub>17,17,13,21,12</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>3,2,2,3,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 10.1<br><sub>6,12,10,9,11</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>2,0,2,5,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.2 | 3.2 | 33.9 |
| Alex Sarr | 99% | 27.6<br><sub>31,18,29,28,27</sub> | 12.6<br><sub>17,5,18,11,12</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 6.7<br><sub>4,8,5,9,5</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>2,1,2,2,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.4<br><sub>3,0,3,2,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.8 | 1.4 | 1.2 | 21.3 |
| Bilal Coulibaly | 99% | 24.7<br><sub>12,24,20,17,26</sub> | 8.1<br><sub>0,6,6,2,8</sub> | 5.5 · –<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>1,3,4,2,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>1,1,0,1,0</sub> |  | 0.8<br><sub>0,0,0,0,1</sub> |  | 1.1 | 0.7 | 1.0 | 13.0 |
| Will Riley | 98% | 23.8<br><sub>18,28,28,22,26</sub> | 10.0<br><sub>5,15,10,4,13</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>1,1,2,1,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>2,0,1,0,2</sub> |  | 1.2<br><sub>1,1,2,0,1</sub> |  | 0.8 | 0.2 | 1.0 | 14.2 |
| Tre Johnson | 99% | 17.1<br><sub>19,6,20,-,13</sub> | 7.6<br><sub>8,0,9,-,3</sub> |  | 1.7<br><sub>2,0,3,-,2</sub> |  | 0.9<br><sub>1,0,2,-,0</sub> |  | 1.1<br><sub>2,0,2,-,1</sub> |  | 0.5 | 0.1 | 0.8 | 10.1 |
| Khris Middleton | 96% | 16.5<br><sub>5,13,16,13,6</sub> | 5.3<br><sub>1,3,5,2,0</sub> |  | 2.3<br><sub>0,0,0,3,1</sub> |  | 1.4<br><sub>0,1,2,0,0</sub> |  | 0.6<br><sub>0,1,1,0,0</sub> |  | 0.7 | 0.1 | 0.9 | 9.0 |
| Bub Carrington | 72% | 14.2<br><sub>17,14,6,15,4</sub> | 5.1<br><sub>5,9,3,8,0</sub> |  | 1.6<br><sub>0,4,1,2,1</sub> |  | 1.7<br><sub>0,1,1,0,0</sub> |  | 0.7<br><sub>1,3,1,2,0</sub> |  | 0.4 | 0.1 | 0.8 | 8.5 |
| Deandre Ayton | 48% | 13.9<br><sub>-,-,20,-,-</sub> | 4.8<br><sub>-,-,8,-,-</sub> |  | 4.5<br><sub>-,-,11,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.4 | 0.6 | 9.8 |
| Anthony Gill | 16% | 10.0<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.2 |
| Tre Mann | 48% | 7.4<br><sub>3,-,-,3,-</sub> | 2.6<br><sub>0,-,-,3,-</sub> |  | 1.0<br><sub>1,-,-,0,-</sub> |  | 0.8<br><sub>1,-,-,0,-</sub> |  | 0.2<br><sub>0,-,-,1,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.5 |
| Felix Okpara | 48% | 7.1<br><sub>3,-,-,-,-</sub> | 2.8<br><sub>4,-,-,-,-</sub> |  | 1.8<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 5.0 |
| John Ukomadu | 38% | 6.9<br><sub>3,-,-,-,-</sub> | 2.3<br><sub>1,-,-,-,-</sub> |  | 1.7<br><sub>1,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.5 |

</details>

<details><summary>if Peyton Watson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell (CLE) | 99% | 35.2<br><sub>36,34,35,37,35</sub> | 27.1<br><sub>23,18,26,28,18</sub> | 25.5 · –<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>6,3,3,2,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.3<br><sub>7,7,3,4,7</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 3.0<br><sub>2,3,2,5,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.6 | 0.3 | 2.7 | 37.0 |
| James Harden (CLE) | 99% | 34.9<br><sub>36,33,36,34,35</sub> | 20.1<br><sub>24,26,13,22,17</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 4.8<br><sub>5,4,7,4,2</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 7.2<br><sub>9,7,7,8,7</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 2.8<br><sub>3,4,3,2,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.5 | 3.1 | 32.0 |
| Evan Mobley (CLE) | 99% | 34.1<br><sub>35,35,29,36,36</sub> | 18.4<br><sub>12,24,12,13,22</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 9.2<br><sub>8,12,6,9,12</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>4,2,4,1,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>2,3,0,2,4</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.9 | 1.3 | 1.7 | 31.3 |
| Jarrett Allen (CLE) | 98% | 29.6<br><sub>32,28,28,27,32</sub> | 14.0<br><sub>15,14,12,11,11</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 9.3<br><sub>12,7,7,5,11</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>2,3,2,0,5</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.3 | 1.3 | 25.4 |
| Sam Merrill (CLE) | 99% | 28.2<br><sub>30,30,32,22,34</sub> | 9.9<br><sub>12,12,6,6,26</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>2,3,3,3,2</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 2.3<br><sub>2,2,5,4,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>4,4,2,2,8</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.2 | 0.7 | 15.3 |
| Peyton Watson (CLE) | 100% | 26.2<br><sub>21,18,30,26,-</sub> | 11.7<br><sub>10,7,17,16,-</sub> | 10.5 · – | 4.2<br><sub>2,4,3,3,-</sub> | 3.5 | 1.9<br><sub>0,1,0,1,-</sub> | 1.5 | 1.1<br><sub>0,1,2,0,-</sub> | 1.5 | 0.8 | 1.0 | 1.4 | 17.8 |
| Meleek Thomas (CLE) | 99% | 19.9<br><sub>17,18,23,20,18</sub> | 8.8<br><sub>13,8,16,5,5</sub> |  | 2.4<br><sub>2,2,3,2,4</sub> |  | 1.6<br><sub>1,0,2,0,3</sub> |  | 1.4<br><sub>2,2,3,1,1</sub> |  | 0.8 | 0.2 | 0.9 | 12.8 |
| Craig Porter Jr. (CLE) | 72% | 18.8<br><sub>-,17,14,26,29</sub> | 4.2<br><sub>-,11,2,6,0</sub> | 5.5 · –<br><sub>o 42% · u 58%</sub> | 4.0<br><sub>-,3,2,7,8</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>-,3,2,8,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 0.2<br><sub>-,1,0,1,0</sub> |  | 0.9 | 0.6 | 1.0 | 11.4 |
| Thomas Bryant (CLE) | 76% | 15.0<br><sub>-,15,13,12,17</sub> | 7.5<br><sub>-,5,5,12,8</sub> |  | 4.2<br><sub>-,2,2,3,2</sub> |  | 0.8<br><sub>-,2,0,2,0</sub> |  | 0.9<br><sub>-,1,0,4,2</sub> |  | 0.4 | 0.4 | 0.5 | 12.4 |
| Tyrese Proctor (CLE) | 52% | 10.9<br><sub>5,3,-,-,-</sub> | 4.0<br><sub>0,0,-,-,-</sub> |  | 1.5<br><sub>1,2,-,-,-</sub> |  | 1.2<br><sub>0,0,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 6.7 |
| Mario Hezonja (CLE) | 48% | 9.3<br><sub>-,3,-,-,-</sub> | 3.8<br><sub>-,3,-,-,-</sub> |  | 2.6<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 7.2 |
| Khalifa Diop (CLE) | 52% | 5.6<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.6 | 4.1 |
| AJ Dybantsa (WAS) | 99% | 37.1<br><sub>34,32,36,37,35</sub> | 19.8<br><sub>15,19,18,10,23</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 7.6<br><sub>4,5,6,9,6</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 3.9<br><sub>4,4,2,6,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>3,1,3,0,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.5 | 2.5 | 31.3 |
| Kyshawn George (WAS) | 99% | 35.8<br><sub>31,29,34,33,37</sub> | 19.9<br><sub>5,9,18,18,23</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 5.2<br><sub>9,2,6,3,5</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 4.5<br><sub>4,1,6,1,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>0,0,2,3,2</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.2 | 1.1 | 2.5 | 29.7 |
| Trae Young (WAS) | 99% | 35.6<br><sub>31,36,33,37,34</sub> | 20.8<br><sub>17,17,13,21,12</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>3,2,2,3,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 10.1<br><sub>6,12,10,9,11</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>2,0,2,5,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.2 | 3.1 | 33.8 |
| Alex Sarr (WAS) | 99% | 27.7<br><sub>31,18,29,28,27</sub> | 12.7<br><sub>17,5,18,11,12</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 6.8<br><sub>4,8,5,9,5</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>2,1,2,2,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.4<br><sub>3,0,3,2,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.8 | 1.4 | 1.3 | 21.5 |
| Bilal Coulibaly (WAS) | 99% | 24.8<br><sub>12,24,20,17,26</sub> | 8.1<br><sub>0,6,6,2,8</sub> | 5.5 · –<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>1,3,4,2,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>1,1,0,1,0</sub> |  | 0.8<br><sub>0,0,0,0,1</sub> |  | 1.1 | 0.7 | 1.0 | 13.0 |
| Will Riley (WAS) | 98% | 23.8<br><sub>18,28,28,22,26</sub> | 10.0<br><sub>5,15,10,4,13</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>1,1,2,1,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>2,0,1,0,2</sub> |  | 1.2<br><sub>1,1,2,0,1</sub> |  | 0.8 | 0.2 | 1.0 | 14.3 |
| Tre Johnson (WAS) | 99% | 17.1<br><sub>19,6,20,-,13</sub> | 7.6<br><sub>8,0,9,-,3</sub> |  | 1.7<br><sub>2,0,3,-,2</sub> |  | 0.9<br><sub>1,0,2,-,0</sub> |  | 1.1<br><sub>2,0,2,-,1</sub> |  | 0.5 | 0.1 | 0.7 | 10.2 |
| Khris Middleton (WAS) | 96% | 16.6<br><sub>5,13,16,13,6</sub> | 5.3<br><sub>1,3,5,2,0</sub> |  | 2.3<br><sub>0,0,0,3,1</sub> |  | 1.4<br><sub>0,1,2,0,0</sub> |  | 0.5<br><sub>0,1,1,0,0</sub> |  | 0.6 | 0.1 | 0.9 | 9.0 |
| Bub Carrington (WAS) | 72% | 14.1<br><sub>17,14,6,15,4</sub> | 5.2<br><sub>5,9,3,8,0</sub> |  | 1.6<br><sub>0,4,1,2,1</sub> |  | 1.7<br><sub>0,1,1,0,0</sub> |  | 0.7<br><sub>1,3,1,2,0</sub> |  | 0.4 | 0.1 | 0.8 | 8.5 |
| Deandre Ayton (WAS) | 48% | 13.8<br><sub>-,-,20,-,-</sub> | 4.8<br><sub>-,-,8,-,-</sub> |  | 4.6<br><sub>-,-,11,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.5 | 0.6 | 9.9 |
| Anthony Gill (WAS) | 16% | 10.1<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.1 |
| Tre Mann (WAS) | 48% | 7.4<br><sub>3,-,-,3,-</sub> | 2.6<br><sub>0,-,-,3,-</sub> |  | 1.0<br><sub>1,-,-,0,-</sub> |  | 0.8<br><sub>1,-,-,0,-</sub> |  | 0.2<br><sub>0,-,-,1,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.5 |
| Felix Okpara (WAS) | 48% | 7.1<br><sub>3,-,-,-,-</sub> | 2.7<br><sub>4,-,-,-,-</sub> |  | 1.8<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 4.9 |
| John Ukomadu (WAS) | 38% | 6.9<br><sub>3,-,-,-,-</sub> | 2.3<br><sub>1,-,-,-,-</sub> |  | 1.7<br><sub>1,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.4 |

</details>

<details><summary>if Anthony Davis plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell (CLE) | 99% | 36.7<br><sub>36,34,35,37,35</sub> | 29.5<br><sub>23,18,26,28,18</sub> | 25.5 · –<br><sub>o 52% · u 48%</sub> | 4.8<br><sub>6,3,3,2,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.7<br><sub>7,7,3,4,7</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 3.2<br><sub>2,3,2,5,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.6 | 0.3 | 2.9 | 39.9 |
| James Harden (CLE) | 99% | 36.6<br><sub>36,33,36,34,35</sub> | 22.2<br><sub>24,26,13,22,17</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 5.0<br><sub>5,4,7,4,2</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 7.4<br><sub>9,7,7,8,7</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 3.0<br><sub>3,4,3,2,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.3 | 0.5 | 3.4 | 34.7 |
| Evan Mobley (CLE) | 99% | 35.2<br><sub>35,35,29,36,36</sub> | 19.1<br><sub>12,24,12,13,22</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 9.6<br><sub>8,12,6,9,12</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>4,2,4,1,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>2,3,0,2,4</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.9 | 1.4 | 1.9 | 32.5 |
| Sam Merrill (CLE) | 99% | 32.6<br><sub>30,30,32,22,34</sub> | 11.8<br><sub>12,12,6,6,26</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>2,3,3,3,2</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 2.7<br><sub>2,2,5,4,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>4,4,2,2,8</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.2 | 0.8 | 18.2 |
| Jarrett Allen (CLE) | 98% | 32.0<br><sub>32,28,28,27,32</sub> | 15.1<br><sub>15,14,12,11,11</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 10.1<br><sub>12,7,7,5,11</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>2,3,2,0,5</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.4 | 1.3 | 27.4 |
| Craig Porter Jr. (CLE) | 72% | 23.9<br><sub>-,17,14,26,29</sub> | 5.4<br><sub>-,11,2,6,0</sub> | 5.5 · –<br><sub>o 42% · u 58%</sub> | 5.0<br><sub>-,3,2,7,8</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>-,3,2,8,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 0.3<br><sub>-,1,0,1,0</sub> |  | 1.1 | 0.7 | 1.3 | 14.3 |
| Meleek Thomas (CLE) | 99% | 23.8<br><sub>17,18,23,20,18</sub> | 10.5<br><sub>13,8,16,5,5</sub> |  | 2.9<br><sub>2,2,3,2,4</sub> |  | 1.9<br><sub>1,0,2,0,3</sub> |  | 1.7<br><sub>2,2,3,1,1</sub> |  | 1.0 | 0.2 | 1.1 | 15.3 |
| Thomas Bryant (CLE) | 76% | 16.5<br><sub>-,15,13,12,17</sub> | 7.9<br><sub>-,5,5,12,8</sub> |  | 4.6<br><sub>-,2,2,3,2</sub> |  | 0.8<br><sub>-,2,0,2,0</sub> |  | 1.0<br><sub>-,1,0,4,2</sub> |  | 0.4 | 0.5 | 0.6 | 13.3 |
| Tyrese Proctor (CLE) | 52% | 15.9<br><sub>5,3,-,-,-</sub> | 5.9<br><sub>0,0,-,-,-</sub> |  | 2.2<br><sub>1,2,-,-,-</sub> |  | 1.7<br><sub>0,0,-,-,-</sub> |  | 0.7<br><sub>0,0,-,-,-</sub> |  | 0.5 | 0.1 | 0.8 | 9.7 |
| Mario Hezonja (CLE) | 48% | 13.9<br><sub>-,3,-,-,-</sub> | 5.5<br><sub>-,3,-,-,-</sub> |  | 3.9<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.7 | 10.5 |
| Khalifa Diop (CLE) | 52% | 6.5<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.7 | 4.2 |
| AJ Dybantsa (WAS) | 99% | 35.0<br><sub>34,32,36,37,35</sub> | 17.0<br><sub>15,19,18,10,23</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 7.5<br><sub>4,5,6,9,6</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 3.6<br><sub>4,4,2,6,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>3,1,3,0,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.5 | 2.2 | 28.1 |
| Anthony Davis (WAS) | 100% | 34.8<br><sub>33,38,-,35,33</sub> | 23.7<br><sub>25,31,-,23,15</sub> | 21.5 · – | 11.7<br><sub>13,19,-,9,16</sub> | 10.5 | 3.2<br><sub>1,3,-,3,1</sub> | 2.5 | 0.6<br><sub>0,1,-,0,1</sub> |  | 1.1 | 1.5 | 2.0 | 38.6 |
| Trae Young (WAS) | 99% | 33.9<br><sub>31,36,33,37,34</sub> | 18.1<br><sub>17,17,13,21,12</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>3,2,2,3,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 9.7<br><sub>6,12,10,9,11</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>2,0,2,5,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.2 | 2.8 | 30.6 |
| Kyshawn George (WAS) | 99% | 33.6<br><sub>31,29,34,33,37</sub> | 16.8<br><sub>5,9,18,18,23</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 4.8<br><sub>9,2,6,3,5</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 4.3<br><sub>4,1,6,1,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>0,0,2,3,2</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.1 | 1.1 | 2.2 | 25.8 |
| Alex Sarr (WAS) | 99% | 25.7<br><sub>31,18,29,28,27</sub> | 11.0<br><sub>17,5,18,11,12</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 6.1<br><sub>4,8,5,9,5</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>2,1,2,2,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>3,0,3,2,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.7 | 1.3 | 1.1 | 18.9 |
| Bilal Coulibaly (WAS) | 99% | 21.3<br><sub>12,24,20,17,26</sub> | 6.3<br><sub>0,6,6,2,8</sub> | 5.5 · –<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>1,3,4,2,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.3<br><sub>1,1,0,1,0</sub> |  | 0.7<br><sub>0,0,0,0,1</sub> |  | 0.9 | 0.6 | 0.8 | 10.6 |
| Will Riley (WAS) | 98% | 19.9<br><sub>18,28,28,22,26</sub> | 7.9<br><sub>5,15,10,4,13</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>1,1,2,1,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>2,0,1,0,2</sub> |  | 0.8<br><sub>1,1,2,0,1</sub> |  | 0.6 | 0.1 | 0.8 | 11.3 |
| Tre Johnson (WAS) | 99% | 14.4<br><sub>19,6,20,-,13</sub> | 6.1<br><sub>8,0,9,-,3</sub> |  | 1.4<br><sub>2,0,3,-,2</sub> |  | 0.7<br><sub>1,0,2,-,0</sub> |  | 0.8<br><sub>2,0,2,-,1</sub> |  | 0.4 | 0.1 | 0.7 | 8.3 |
| Khris Middleton (WAS) | 96% | 11.9<br><sub>5,13,16,13,6</sub> | 3.5<br><sub>1,3,5,2,0</sub> |  | 1.7<br><sub>0,0,0,3,1</sub> |  | 1.1<br><sub>0,1,2,0,0</sub> |  | 0.3<br><sub>0,1,1,0,0</sub> |  | 0.5 | 0.1 | 0.7 | 6.3 |
| Bub Carrington (WAS) | 72% | 9.7<br><sub>17,14,6,15,4</sub> | 3.4<br><sub>5,9,3,8,0</sub> |  | 1.1<br><sub>0,4,1,2,1</sub> |  | 1.2<br><sub>0,1,1,0,0</sub> |  | 0.4<br><sub>1,3,1,2,0</sub> |  | 0.3 | 0.1 | 0.6 | 5.7 |
| Deandre Ayton (WAS) | 48% | 9.2<br><sub>-,-,20,-,-</sub> | 2.9<br><sub>-,-,8,-,-</sub> |  | 3.1<br><sub>-,-,11,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 6.3 |
| Anthony Gill (WAS) | 16% | 7.5<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.3 |
| Felix Okpara (WAS) | 48% | 5.9<br><sub>3,-,-,-,-</sub> | 2.4<br><sub>4,-,-,-,-</sub> |  | 1.5<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 4.3 |
| Tre Mann (WAS) | 48% | 5.8<br><sub>3,-,-,3,-</sub> | 2.1<br><sub>0,-,-,3,-</sub> |  | 0.8<br><sub>1,-,-,0,-</sub> |  | 0.7<br><sub>1,-,-,0,-</sub> |  | 0.1<br><sub>0,-,-,1,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.6 |
| John Ukomadu (WAS) | 38% | 5.8<br><sub>3,-,-,-,-</sub> | 2.0<br><sub>1,-,-,-,-</sub> |  | 1.5<br><sub>1,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.9 |

</details>


### POR @ BOS
Out: Vit Krejci (POR), Damian Lillard (POR), Ja Morant (POR), Shaedon Sharpe (POR), Chris Youngblood (POR)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 105.1–117.5 | POR 19% | 5.30 / 1.23 | BOS -12.5 | 222.5 | BOS -10.5 covers 56%; o215.5 65% |
| Expected (weighted by chance each plays) | 105.0–117.7 | POR 19% | 5.27 / 1.23 | BOS -12.5 | 223.5 | BOS -10.5 covers 56%; o215.5 65% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Robert Williams III (POR) | Questionable | 55% | 17.3 | 5.7 | 5.9 | 1.0 | 0.1 | 0.5 | 0.9 | 0.8 | 12.5 | small |
| Dillon Mitchell (BOS) | Questionable | 55% | 5.9 | 2.4 | 0.2 | 0.5 | 0.1 | 0.1 | 0.2 | 0.3 | 3.0 | small |
| Devin Carter (BOS) | Questionable | 55% | 7.0 | 3.0 | 1.4 | 0.9 | 0.2 | 0.4 | 0.1 | 0.5 | 5.3 | small |

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija | 97% | 36.1<br><sub>35,37,36,40,32</sub> | 25.5<br><sub>25,25,22,16,12</sub> | 23.5 · –<br><sub>o 49% · u 51%</sub> | 7.4<br><sub>8,3,10,12,6</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 7.4<br><sub>11,6,7,9,6</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>3,1,1,2,0</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.8 | 0.5 | 4.5 | 40.3 |
| Toumani Camara | 99% | 35.5<br><sub>37,35,37,39,31</sub> | 14.7<br><sub>20,13,18,23,13</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>4,4,6,3,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>2,2,0,2,1</sub> |  | 2.5<br><sub>4,3,6,7,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.4 | 1.9 | 21.6 |
| Jrue Holiday | 67% | 33.4<br><sub>-,-,-,34,28</sub> | 15.4<br><sub>-,-,-,9,14</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>-,-,-,9,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 6.1<br><sub>-,-,-,6,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>-,-,-,1,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.2 | 2.8 | 26.1 |
| Scoot Henderson | 99% | 32.7<br><sub>25,29,22,29,32</sub> | 16.3<br><sub>19,11,6,18,11</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>3,4,1,3,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>2,2,4,3,0</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>5,2,2,2,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.2 | 2.6 | 23.3 |
| Donovan Clingan | 99% | 29.9<br><sub>31,27,30,31,21</sub> | 11.9<br><sub>10,13,9,4,13</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 10.6<br><sub>12,8,9,10,8</sub> | 10.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>3,3,3,1,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.9<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 0.6 | 1.4 | 1.5 | 25.0 |
| Sidy Cissoko | 99% | 28.3<br><sub>29,24,27,14,24</sub> | 8.7<br><sub>3,9,8,2,1</sub> | 6.5 · –<br><sub>o 55% · u 45%</sub> | 3.7<br><sub>7,5,4,2,1</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>5,0,0,1,2</sub> |  | 1.3<br><sub>0,1,2,0,0</sub> |  | 0.9 | 0.4 | 1.3 | 14.5 |
| Jayson Kent | 91% | 25.8<br><sub>26,26,34,18,21</sub> | 9.0<br><sub>14,10,14,6,4</sub> |  | 3.4<br><sub>4,5,4,4,3</sub> |  | 0.7<br><sub>0,1,1,0,0</sub> |  | 1.6<br><sub>4,2,4,2,0</sub> |  | 0.7 | 0.1 | 1.1 | 13.1 |
| Micah Potter | 64% | 12.9<br><sub>5,1,-,-,6</sub> | 4.9<br><sub>3,0,-,-,4</sub> |  | 3.2<br><sub>1,0,-,-,2</sub> |  | 0.8<br><sub>0,0,-,-,0</sub> |  | 0.6<br><sub>1,0,-,-,0</sub> |  | 0.3 | 0.2 | 0.6 | 8.8 |
| Branden Carlson | 58% | 12.6<br><sub>-,8,-,-,11</sub> | 3.9<br><sub>-,3,-,-,4</sub> |  | 2.7<br><sub>-,1,-,-,2</sub> |  | 0.6<br><sub>-,1,-,-,1</sub> |  | 0.3<br><sub>-,1,-,-,0</sub> |  | 0.3 | 0.4 | 0.6 | 7.2 |
| Yang Hansen | 52% | 11.1<br><sub>-,-,-,-,6</sub> | 3.7<br><sub>-,-,-,-,4</sub> |  | 2.6<br><sub>-,-,-,-,2</sub> |  | 0.9<br><sub>-,-,-,-,2</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.7 | 7.2 |
| John Tonje | 58% | 8.7<br><sub>-,1,-,-,-</sub> | 3.9<br><sub>-,3,-,-,-</sub> |  | 1.8<br><sub>-,1,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,1,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.4 |

</details>

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 34.7<br><sub>38,-,40,30,36</sub> | 27.3<br><sub>36,-,36,35,35</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 8.0<br><sub>6,-,7,6,9</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 6.5<br><sub>11,-,6,11,4</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>5,-,4,7,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.4 | 0.5 | 3.1 | 41.9 |
| Derrick White | 98% | 31.0<br><sub>36,31,-,27,36</sub> | 14.5<br><sub>22,23,-,11,16</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>0,4,-,6,5</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>4,9,-,5,7</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>3,3,-,3,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.3 | 0.8 | 1.3 | 22.8 |
| Paul George | 84% | 29.1<br><sub>-,25,-,22,32</sub> | 17.2<br><sub>-,10,-,23,30</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>-,3,-,1,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 3.4<br><sub>-,6,-,1,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>-,2,-,5,6</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.9 | 0.4 | 2.0 | 25.2 |
| Payton Pritchard | 88% | 28.2<br><sub>-,-,-,31,31</sub> | 13.6<br><sub>-,-,-,16,12</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>-,-,-,2,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>-,-,-,6,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>-,-,-,2,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.1 | 1.2 | 20.3 |
| Neemias Queta | 92% | 21.9<br><sub>-,27,28,12,-</sub> | 10.9<br><sub>-,17,18,2,-</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 7.1<br><sub>-,7,11,5,-</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>-,4,6,3,-</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.3<br><sub>-,1,0,0,-</sub> | 0.5<br><sub>o 25% · u 75%</sub> | 0.7 | 1.1 | 1.3 | 20.1 |
| Baylor Scheierman | 84% | 20.1<br><sub>30,26,30,-,18</sub> | 7.4<br><sub>12,25,14,-,2</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>5,14,7,-,9</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>3,5,2,-,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.1<br><sub>4,5,2,-,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.1 | 0.8 | 13.7 |
| Mitchell Robinson | 99% | 20.0<br><sub>28,-,20,18,26</sub> | 6.7<br><sub>7,-,9,4,12</sub> |  | 7.0<br><sub>7,-,5,7,11</sub> |  | 1.0<br><sub>0,-,2,0,4</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.9 | 1.3 | 0.8 | 14.6 |
| Sam Hauser | 99% | 19.2<br><sub>30,22,34,24,13</sub> | 7.2<br><sub>16,14,13,14,3</sub> | 5.5 · –<br><sub>o 56% · u 44%</sub> | 2.7<br><sub>3,1,4,3,0</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.2<br><sub>3,4,1,1,4</sub> |  | 1.3<br><sub>4,4,3,3,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.5 | 0.2 | 0.5 | 11.2 |
| Jordan Walsh | 93% | 15.2<br><sub>13,18,25,17,19</sub> | 5.0<br><sub>5,11,12,8,2</sub> |  | 2.9<br><sub>3,5,4,1,4</sub> |  | 0.6<br><sub>1,0,0,1,1</sub> |  | 0.6<br><sub>1,3,2,2,0</sub> |  | 0.6 | 0.3 | 0.4 | 8.6 |
| Luka Garza | 71% | 14.7<br><sub>17,21,-,18,20</sub> | 7.3<br><sub>2,20,-,10,6</sub> |  | 3.1<br><sub>3,1,-,5,3</sub> |  | 1.3<br><sub>1,3,-,5,0</sub> |  | 0.8<br><sub>0,3,-,2,2</sub> |  | 0.4 | 0.5 | 0.6 | 11.7 |
| Hugo Gonzalez | 91% | 12.9<br><sub>17,28,11,29,9</sub> | 3.8<br><sub>3,6,0,15,0</sub> |  | 2.7<br><sub>6,8,2,3,5</sub> |  | 0.7<br><sub>0,2,0,2,0</sub> |  | 0.3<br><sub>0,0,0,2,0</sub> |  | 0.5 | 0.3 | 0.5 | 7.2 |
| Mike Conley | 52% | 8.4<br><sub>15,10,28,-,-</sub> | 3.0<br><sub>6,0,12,-,-</sub> |  | 0.9<br><sub>1,1,4,-,-</sub> |  | 1.6<br><sub>5,5,8,-,-</sub> |  | 0.3<br><sub>2,0,0,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 5.5 |
| Ron Harper Jr. | 63% | 7.4<br><sub>13,20,17,12,-</sub> | 2.9<br><sub>6,6,5,6,-</sub> |  | 0.9<br><sub>1,2,1,1,-</sub> |  | 0.4<br><sub>0,1,2,0,-</sub> |  | 0.3<br><sub>2,2,1,2,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.2 |
| Chris Cenac Jr. | 26% | 5.8<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.1 |

</details>


### SAS @ BKN
Out: Nolan Traore (BKN), De'Aaron Fox (SAS), Keldon Johnson (SAS)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 115.1–107.7 | SAS 70% | 1.42 / 3.38 | BKN +7.5 | 222.5 | BKN +11.5 covers 62%; o215.5 65% |
| Expected (weighted by chance each plays) | 115.1–107.7 | SAS 71% | 1.42 / 3.41 | BKN +7.5 | 222.5 | BKN +11.5 covers 61%; o215.5 65% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Maliq Brown (SAS) | Day-To-Day | 70% | 6.7 | 0.4 | 1.6 | 0.6 | 0.0 | 0.1 | 0.1 | 0.4 | 2.5 | small |

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Victor Wembanyama | 99% | 31.3<br><sub>31,27,34,35,-</sub> | 29.0<br><sub>39,26,28,27,-</sub> | 29.5 · –<br><sub>o 50% · u 50%</sub> | 11.5<br><sub>12,16,13,12,-</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>1,3,3,1,-</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>2,2,3,0,-</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.2 | 3.1 | 2.4 | 43.6 |
| Stephon Castle | 99% | 30.3<br><sub>36,28,36,32,31</sub> | 17.0<br><sub>23,21,15,16,25</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>6,2,4,4,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 7.4<br><sub>14,8,10,9,6</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>3,0,2,2,4</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.4 | 2.7 | 29.1 |
| Devin Vassell | 99% | 29.6<br><sub>36,27,35,31,-</sub> | 11.6<br><sub>16,13,8,21,-</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>2,2,3,6,-</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>0,3,2,5,-</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>2,2,0,3,-</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.3 | 0.4 | 0.9 | 18.3 |
| Dylan Harper | 99% | 28.6<br><sub>-,32,32,34,32</sub> | 16.9<br><sub>-,17,25,13,30</sub> | 18.5 · –<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>-,4,3,7,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>-,7,4,7,7</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 1.0<br><sub>-,1,1,0,2</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0 | 0.2 | 1.9 | 26.3 |
| Julian Champagnie | 99% | 28.5<br><sub>32,31,31,33,35</sub> | 10.0<br><sub>6,6,14,24,8</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>4,7,5,9,7</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>2,2,0,1,4</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>1,2,4,4,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.5 | 0.8 | 16.6 |
| Tobias Harris | 98% | 23.8<br><sub>22,-,23,-,26</sub> | 11.6<br><sub>11,-,10,-,16</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 5.1<br><sub>6,-,12,-,3</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>2,-,1,-,2</sub> |  | 1.0<br><sub>1,-,0,-,3</sub> |  | 1.1 | 0.5 | 1.2 | 18.6 |
| Carter Bryant | 99% | 22.6<br><sub>26,28,20,30,27</sub> | 6.8<br><sub>5,10,3,5,19</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>3,2,0,7,8</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.4<br><sub>3,0,2,2,1</sub> |  | 1.1<br><sub>1,2,1,1,4</sub> |  | 0.8 | 0.5 | 0.9 | 11.9 |
| Luke Kornet | 99% | 14.8<br><sub>-,-,12,13,22</sub> | 3.7<br><sub>-,-,4,0,6</sub> |  | 3.8<br><sub>-,-,4,3,5</sub> |  | 1.2<br><sub>-,-,0,0,3</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.5 | 0.5 | 0.5 | 8.6 |
| Jordan McLaughlin | 91% | 13.8<br><sub>15,17,12,8,14</sub> | 3.7<br><sub>5,4,0,0,4</sub> |  | 2.0<br><sub>1,6,2,3,1</sub> |  | 1.9<br><sub>4,2,0,1,1</sub> |  | 0.3<br><sub>1,0,0,0,1</sub> |  | 0.9 | 0.2 | 0.7 | 7.5 |
| Harrison Barnes | 84% | 12.7<br><sub>13,14,-,20,6</sub> | 4.2<br><sub>4,0,-,3,0</sub> |  | 1.4<br><sub>2,0,-,1,0</sub> |  | 0.9<br><sub>1,0,-,1,0</sub> |  | 0.5<br><sub>1,0,-,1,0</sub> |  | 0.3 | 0.1 | 0.4 | 6.5 |
| Tarris Reed Jr. | 88% | 10.0<br><sub>18,20,2,1,21</sub> | 2.8<br><sub>8,6,0,0,6</sub> |  | 3.3<br><sub>4,8,0,1,9</sub> |  | 0.4<br><sub>0,0,0,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.5 | 0.7 | 6.5 |
| Ja'Kobi Gillespie | 88% | 9.9<br><sub>11,11,3,4,15</sub> | 3.1<br><sub>0,3,0,0,2</sub> |  | 0.8<br><sub>1,0,0,0,1</sub> |  | 0.8<br><sub>2,0,0,0,1</sub> |  | 0.3<br><sub>0,1,0,0,0</sub> |  | 0.4 | 0.1 | 0.3 | 4.7 |
| David Jones Garcia | 63% | 7.8<br><sub>-,2,-,1,10</sub> | 3.5<br><sub>-,0,-,0,2</sub> |  | 1.6<br><sub>-,1,-,0,4</sub> |  | 1.3<br><sub>-,0,-,0,3</sub> |  | 0.2<br><sub>-,0,-,0,0</sub> |  | 0.4 | 0.2 | 0.6 | 6.5 |

</details>

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 29.9<br><sub>35,35,37,38,22</sub> | 17.4<br><sub>25,28,24,15,10</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 5.9<br><sub>11,5,9,8,5</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 3.7<br><sub>1,3,3,8,1</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>3,2,3,2,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.1 | 2.7 | 26.9 |
| Trey Murphy III | 99% | 29.2<br><sub>-,33,35,33,-</sub> | 14.1<br><sub>-,19,13,22,-</sub> | 16.5 · –<br><sub>o 44% · u 56%</sub> | 4.2<br><sub>-,5,5,0,-</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>-,3,2,2,-</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>-,4,3,5,-</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.3 | 1.3 | 20.9 |
| Mikel Brown Jr. | 99% | 24.7<br><sub>31,31,32,32,-</sub> | 12.7<br><sub>22,21,20,20,-</sub> | 16.5 · –<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>2,2,2,8,-</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>8,1,4,4,-</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>3,5,4,4,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.1 | 1.8 | 18.5 |
| Day'Ron Sharpe | 99% | 23.4<br><sub>27,34,27,27,-</sub> | 9.5<br><sub>5,9,9,11,-</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 7.7<br><sub>8,11,13,6,-</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 3.4<br><sub>4,6,4,2,-</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 0.3<br><sub>0,0,0,1,-</sub> |  | 1.0 | 0.7 | 1.5 | 20.5 |
| Danny Wolf | 98% | 20.6<br><sub>15,32,20,21,25</sub> | 7.5<br><sub>0,10,5,5,8</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>3,4,7,3,10</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>0,2,2,1,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.1<br><sub>0,2,1,1,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.5 | 0.4 | 1.1 | 14.2 |
| Egor Demin | 99% | 20.4<br><sub>27,21,-,25,30</sub> | 9.5<br><sub>19,16,-,17,19</sub> | 10.5 · –<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>4,0,-,6,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>3,2,-,4,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>2,4,-,5,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.7 | 0.3 | 1.5 | 14.3 |
| Noah Clowney | 99% | 20.0<br><sub>38,19,27,9,24</sub> | 7.2<br><sub>21,3,6,0,7</sub> |  | 3.3<br><sub>4,3,7,1,4</sub> |  | 1.2<br><sub>1,0,3,0,4</sub> |  | 0.9<br><sub>2,1,1,0,1</sub> |  | 0.5 | 0.4 | 0.8 | 11.7 |
| Jordan Poole | 98% | 16.4<br><sub>23,16,20,16,18</sub> | 8.6<br><sub>10,8,8,3,17</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>1,2,2,1,3</sub> |  | 1.8<br><sub>2,0,0,1,2</sub> |  | 1.2<br><sub>2,2,2,1,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.5 | 0.2 | 1.2 | 12.0 |
| Keon Ellis | 98% | 14.5<br><sub>23,4,21,18,22</sub> | 4.0<br><sub>0,2,6,3,13</sub> |  | 1.4<br><sub>2,0,2,0,2</sub> |  | 1.0<br><sub>2,0,4,0,0</sub> |  | 0.5<br><sub>0,0,2,0,1</sub> |  | 0.7 | 0.3 | 0.5 | 6.4 |
| Joshua Jefferson | 64% | 13.4<br><sub>-,-,-,-,26</sub> | 4.0<br><sub>-,-,-,-,6</sub> |  | 3.5<br><sub>-,-,-,-,9</sub> |  | 0.7<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.4 | 0.3 | 0.7 | 8.1 |
| Grant Nelson | 98% | 12.8<br><sub>21,14,15,9,24</sub> | 3.1<br><sub>6,2,4,4,4</sub> |  | 2.5<br><sub>2,6,3,1,2</sub> |  | 2.3<br><sub>0,4,3,1,7</sub> |  | 0.0<br><sub>0,0,1,0,0</sub> |  | 0.4 | 0.5 | 0.5 | 8.0 |
| Moritz Wagner | 98% | 12.7<br><sub>-,-,6,13,17</sub> | 7.5<br><sub>-,-,2,5,9</sub> |  | 2.9<br><sub>-,-,1,6,5</sub> |  | 1.3<br><sub>-,-,0,4,3</sub> |  | 0.6<br><sub>-,-,0,0,2</sub> |  | 0.4 | 0.2 | 0.8 | 11.7 |
| Tyler Bilodeau | 52% | 11.8<br><sub>-,-,-,-,32</sub> | 4.4<br><sub>-,-,-,-,19</sub> |  | 2.5<br><sub>-,-,-,-,6</sub> |  | 1.0<br><sub>-,-,-,-,4</sub> |  | 0.5<br><sub>-,-,-,-,4</sub> |  | 0.3 | 0.4 | 0.5 | 7.9 |
| Ben Saraf | 48% | 8.3<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.9 | 5.7 |
| Drake Powell | 52% | 6.6<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.1 |
| Josh Minott | 35% | 6.5<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.3 | 4.8 |
| Chaney Johnson | 52% | 6.1<br><sub>1,-,-,-,-</sub> | 1.8<br><sub>0,-,-,-,-</sub> |  | 1.0<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.2 |

</details>


### CHI @ MIA
Out: Jalen Smith (CHI), Caleb Wilson (CHI)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 115.4–125.3 | CHI 24% | 4.19 / 1.31 | MIA -10.5 | 240.5 | MIA -8.5 covers 54%; o236.5 59% |
| Expected (weighted by chance each plays) | 115.6–124.9 | CHI 25% | 4.00 / 1.33 | MIA -9.5 | 240.5 | MIA -8.5 covers 53%; o236.5 58% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Patrick Williams (CHI) | Questionable | 55% | 20.1 | 7.0 | 3.1 | 1.5 | 0.9 | 0.7 | 0.4 | 0.9 | 11.6 | small |
| Noa Essengue (CHI) | Doubtful | 20% | 14.4 | 5.9 | 3.1 | 0.7 | 0.6 | 0.6 | 0.2 | 0.7 | 9.8 | small |

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Norman Powell | 99% | 32.9<br><sub>34,25,31,26,36</sub> | 24.8<br><sub>34,14,24,16,40</sub> | 23.5 · –<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>3,2,1,4,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.7<br><sub>2,2,1,0,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.7<br><sub>5,2,4,2,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.2 | 2.2 | 30.9 |
| Josh Giddey | 99% | 31.9<br><sub>30,26,33,24,35</sub> | 14.1<br><sub>14,9,13,2,14</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 7.8<br><sub>8,10,10,4,10</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 9.7<br><sub>7,6,10,6,14</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>2,1,1,0,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.5 | 2.9 | 31.6 |
| Matas Buzelis | 99% | 30.6<br><sub>22,28,25,25,31</sub> | 18.1<br><sub>12,19,12,19,14</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 5.6<br><sub>5,3,2,3,8</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>0,4,1,0,4</sub> |  | 2.3<br><sub>0,3,3,3,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.6 | 1.1 | 2.1 | 25.9 |
| Isaac Okoro | 99% | 28.8<br><sub>27,26,35,24,25</sub> | 9.4<br><sub>12,15,14,2,3</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>4,2,1,4,3</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.9<br><sub>2,1,5,0,1</sub> |  | 1.1<br><sub>0,2,3,0,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.9 | 0.4 | 0.9 | 14.7 |
| Nic Claxton | 99% | 25.4<br><sub>25,18,20,22,32</sub> | 9.3<br><sub>6,6,8,6,17</sub> | 10.5 · –<br><sub>o 42% · u 58%</sub> | 6.4<br><sub>6,5,4,4,9</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>3,1,1,1,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 1.1 | 17.6 |
| Tre Jones | 99% | 22.1<br><sub>18,17,19,21,20</sub> | 13.5<br><sub>13,13,15,23,12</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>3,0,3,1,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 5.1<br><sub>4,11,4,5,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 0.5<br><sub>0,0,0,1,1</sub> |  | 0.9 | 0.2 | 1.6 | 21.4 |
| Buddy Hield | 98% | 18.5<br><sub>13,16,20,18,13</sub> | 8.9<br><sub>6,16,7,3,0</sub> |  | 2.9<br><sub>2,5,4,4,2</sub> |  | 1.8<br><sub>1,3,4,3,2</sub> |  | 1.6<br><sub>2,4,1,1,0</sub> |  | 0.7 | 0.2 | 0.9 | 13.6 |
| Leonard Miller | 64% | 14.3<br><sub>-,7,-,21,9</sub> | 6.3<br><sub>-,7,-,15,2</sub> |  | 3.6<br><sub>-,3,-,4,2</sub> |  | 0.9<br><sub>-,0,-,2,1</sub> |  | 0.5<br><sub>-,0,-,1,0</sub> |  | 0.4 | 0.4 | 0.7 | 10.9 |
| Jordan Hawkins | 91% | 13.8<br><sub>-,-,4,10,-</sub> | 6.3<br><sub>-,-,0,4,-</sub> |  | 1.6<br><sub>-,-,1,0,-</sub> |  | 1.0<br><sub>-,-,0,1,-</sub> |  | 0.8<br><sub>-,-,0,0,-</sub> |  | 0.4 | 0.2 | 0.6 | 8.9 |
| Zach Collins | 63% | 13.2<br><sub>-,6,-,16,5</sub> | 5.2<br><sub>-,2,-,6,2</sub> |  | 3.5<br><sub>-,5,-,1,2</sub> |  | 1.2<br><sub>-,0,-,0,0</sub> |  | 0.4<br><sub>-,0,-,2,0</sub> |  | 0.3 | 0.3 | 0.7 | 9.9 |
| Jaylin Sellers | 88% | 10.2<br><sub>-,-,-,-,-</sub> | 4.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 6.8 |
| Tobe Awaka | 48% | 9.0<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 3.1<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.5 | 6.7 |
| Dailyn Swain | 52% | 8.2<br><sub>-,13,-,8,-</sub> | 3.1<br><sub>-,2,-,3,-</sub> |  | 1.1<br><sub>-,3,-,0,-</sub> |  | 1.2<br><sub>-,5,-,1,-</sub> |  | 0.2<br><sub>-,0,-,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.4 |
| Drew Peterson | 52% | 7.7<br><sub>-,5,-,-,-</sub> | 2.1<br><sub>-,2,-,-,-</sub> |  | 1.6<br><sub>-,2,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.2 |

</details>

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bam Adebayo | 99% | 35.9<br><sub>35,38,36,34,36</sub> | 23.0<br><sub>30,30,18,30,24</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 10.0<br><sub>7,5,10,15,8</sub> | 9.5<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>1,1,4,2,0</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 1.4<br><sub>2,2,2,2,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.5 | 0.8 | 1.8 | 36.6 |
| Davion Mitchell | 88% | 35.2<br><sub>35,37,-,32,33</sub> | 14.5<br><sub>10,16,-,9,14</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>4,6,-,4,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 9.2<br><sub>14,10,-,9,9</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>2,1,-,0,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.3 | 2.5 | 26.8 |
| Giannis Antetokounmpo | 93% | 33.7<br><sub>33,34,32,33,29</sub> | 30.7<br><sub>28,12,30,33,24</sub> | 28.5 · –<br><sub>o 49% · u 51%</sub> | 12.8<br><sub>13,20,14,10,9</sub> | 12.5<br><sub>o 51% · u 49%</sub> | 6.0<br><sub>10,3,6,6,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 0.5<br><sub>0,0,0,1,1</sub> | 0.5<br><sub>o 44% · u 56%</sub> | 1.1 | 1.5 | 3.0 | 49.5 |
| Pelle Larsson | 98% | 28.8<br><sub>28,30,26,30,33</sub> | 11.5<br><sub>7,8,18,8,20</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>2,4,3,4,10</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>3,5,3,0,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.0<br><sub>0,2,1,1,2</sub> |  | 1.0 | 0.2 | 1.6 | 18.2 |
| Klay Thompson | 98% | 26.5<br><sub>28,22,27,27,30</sub> | 14.1<br><sub>14,11,14,11,18</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>3,2,4,2,1</sub> |  | 2.1<br><sub>3,2,1,1,2</sub> |  | 2.6<br><sub>4,3,4,3,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 0.7 | 0.6 | 0.9 | 18.4 |
| Andrew Wiggins | 67% | 19.4<br><sub>18,16,-,-,18</sub> | 7.9<br><sub>6,3,-,-,5</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>3,2,-,-,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>0,0,-,-,3</sub> |  | 1.0<br><sub>0,1,-,-,1</sub> |  | 0.7 | 0.6 | 0.8 | 11.8 |
| Ryan Conwell | 99% | 18.0<br><sub>20,27,20,24,15</sub> | 7.0<br><sub>9,14,9,3,3</sub> | 8.5 · –<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>0,0,2,0,1</sub> |  | 1.3<br><sub>2,1,3,0,4</sub> |  | 1.1<br><sub>2,4,3,1,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.1 | 0.8 | 9.9 |
| Nikola Jovic | 91% | 16.6<br><sub>16,9,23,25,22</sub> | 6.6<br><sub>15,6,5,15,10</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>2,0,5,4,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>0,1,4,5,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.9<br><sub>4,2,1,3,2</sub> |  | 0.5 | 0.3 | 0.8 | 11.8 |
| Bobby Portis | 99% | 15.5<br><sub>15,16,14,19,19</sub> | 7.0<br><sub>3,6,2,6,8</sub> |  | 4.4<br><sub>4,4,2,9,4</sub> |  | 0.9<br><sub>0,1,2,1,1</sub> |  | 0.9<br><sub>1,2,0,1,2</sub> |  | 0.5 | 0.2 | 0.5 | 12.3 |
| Tim Hardaway Jr. | 48% | 10.3<br><sub>-,-,19,16,-</sub> | 4.3<br><sub>-,-,14,4,-</sub> |  | 1.1<br><sub>-,-,5,2,-</sub> |  | 0.6<br><sub>-,-,1,1,-</sub> |  | 0.6<br><sub>-,-,2,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 6.0 |
| Myron Gardner | 64% | 9.2<br><sub>-,-,13,-,5</sub> | 3.0<br><sub>-,-,3,-,2</sub> |  | 2.1<br><sub>-,-,2,-,2</sub> |  | 0.7<br><sub>-,-,1,-,0</sub> |  | 0.2<br><sub>-,-,1,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 5.8 |
| Dru Smith | 52% | 9.2<br><sub>13,10,26,-,-</sub> | 2.5<br><sub>3,0,4,-,-</sub> |  | 1.4<br><sub>2,1,2,-,-</sub> |  | 1.5<br><sub>0,4,4,-,-</sub> |  | 0.1<br><sub>1,0,0,-,-</sub> |  | 0.9 | 0.2 | 0.4 | 5.4 |
| Simone Fontecchio | 38% | 7.5<br><sub>-,-,2,-,-</sub> | 3.7<br><sub>-,-,0,-,-</sub> |  | 1.4<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.7 |
| Keshad Johnson | 52% | 6.0<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.5 |
| Nick Richards | 38% | 5.7<br><sub>-,-,1,-,-</sub> | 2.4<br><sub>-,-,0,-,-</sub> |  | 2.2<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 4.8 |
| Vladislav Goldin | 38% | 5.3<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.5 | 0.4 | 4.1 |
| Tre Donaldson | 43% | 5.2<br><sub>-,-,2,-,-</sub> | 2.6<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 3.2 |

</details>


### UTA @ NYK
Out: Jordan Clarkson (NYK), Mohamed Diawara (NYK), Miles McBride (NYK), Landry Shamet (NYK), Josh Green (UTA), Darryn Peterson (UTA)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| OG Anunoby STL over 1.5 (2+) | UTA @ NYK | draftkings | 2.39 | 2.38 | 1.95 | 51.1% | 39.4% | 42.0% | +0.4% | +22.2% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.5–115.8 | UTA 33% | 3.01 / 1.50 | NYK -6.5 | 225.5 | NYK -6.5 covers 49%; o224.5 52% |
| Expected (weighted by chance each plays) | 109.6–117.0 | UTA 30% | 3.29 / 1.44 | NYK -7.5 | 226.5 | NYK -6.5 covers 52%; o224.5 54% |
| if Jalen Brunson plays | 109.8–118.1 | UTA 28% | 3.58 / 1.39 | NYK -8.5 | 227.5 | NYK -6.5 covers 55%; o224.5 57% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson (NYK) | Questionable | 55% | 36.3 | 29.6 | 3.0 | 6.9 | 2.6 | 1.1 | 0.2 | 2.5 | 39.5 | full tables below |

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 34.0<br><sub>32,38,28,27,36</sub> | 17.9<br><sub>12,25,17,9,21</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>2,2,2,1,6</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>8,8,2,5,12</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>0,3,4,0,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.2 | 2.9 | 27.6 |
| Lauri Markkanen | 98% | 32.4<br><sub>23,35,26,27,35</sub> | 18.2<br><sub>9,19,11,13,20</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 6.3<br><sub>4,5,6,4,9</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.7<br><sub>2,0,2,3,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 2.5<br><sub>0,4,3,3,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 0.7 | 0.5 | 1.5 | 26.2 |
| Ace Bailey | 99% | 30.5<br><sub>18,33,30,30,34</sub> | 13.9<br><sub>8,17,14,18,24</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>3,3,1,3,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>0,2,1,5,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>0,3,1,3,5</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.7 | 1.4 | 20.3 |
| Jusuf Nurkic | 97% | 22.0<br><sub>25,21,22,26,20</sub> | 8.1<br><sub>15,2,6,9,4</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 8.4<br><sub>11,9,5,12,8</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 4.4<br><sub>6,6,2,8,6</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 0.5<br><sub>1,0,0,1,0</sub> | 0.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.5 | 1.8 | 20.9 |
| Brice Sensabaugh | 99% | 21.0<br><sub>30,22,25,21,19</sub> | 11.3<br><sub>35,6,13,20,9</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 3.3<br><sub>9,6,13,1,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>0,0,0,3,0</sub> |  | 1.7<br><sub>6,1,1,3,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.6 | 0.2 | 1.2 | 16.1 |
| Jaxson Hayes | 98% | 21.0<br><sub>19,21,16,18,28</sub> | 7.6<br><sub>5,16,2,1,19</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>9,3,2,5,7</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>1,2,1,0,5</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 1.0 | 14.2 |
| Jaren Jackson Jr. | 98% | 20.7<br><sub>-,17,16,17,21</sub> | 12.4<br><sub>-,13,12,17,10</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>-,4,1,2,7</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>-,2,1,0,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>-,1,1,1,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.7 | 0.9 | 1.6 | 17.5 |
| Svi Mykhailiuk | 88% | 19.5<br><sub>18,25,21,18,22</sub> | 6.7<br><sub>9,6,3,6,3</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>0,1,1,0,3</sub> |  | 1.4<br><sub>1,2,2,0,3</sub> |  | 1.1<br><sub>3,0,1,2,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.4 | 0.1 | 0.8 | 10.1 |
| Cam Thomas | 97% | 14.3<br><sub>9,12,16,23,12</sub> | 7.2<br><sub>7,10,7,19,5</sub> |  | 1.5<br><sub>1,2,2,4,1</sub> |  | 2.0<br><sub>1,2,7,5,0</sub> |  | 0.7<br><sub>1,2,0,3,1</sub> |  | 0.3 | 0.1 | 0.9 | 10.7 |
| Isaiah Collier | 52% | 13.1<br><sub>10,-,16,21,-</sub> | 5.2<br><sub>3,-,5,8,-</sub> |  | 1.7<br><sub>1,-,1,2,-</sub> |  | 3.0<br><sub>5,-,4,1,-</sub> |  | 0.3<br><sub>1,-,0,2,-</sub> |  | 0.5 | 0.1 | 1.2 | 9.8 |
| Josh Okogie | 99% | 12.8<br><sub>14,6,11,13,14</sub> | 3.4<br><sub>0,0,5,9,0</sub> |  | 1.9<br><sub>2,1,2,4,4</sub> |  | 0.7<br><sub>3,2,0,0,0</sub> |  | 0.3<br><sub>0,0,1,1,0</sub> |  | 0.6 | 0.2 | 0.5 | 5.9 |
| Mo Bamba | 52% | 9.2<br><sub>5,-,6,-,-</sub> | 2.8<br><sub>2,-,0,-,-</sub> |  | 2.9<br><sub>1,-,0,-,-</sub> |  | 0.4<br><sub>1,-,0,-,-</sub> |  | 0.1<br><sub>0,-,0,-,-</sub> |  | 0.2 | 0.5 | 0.4 | 6.1 |
| Kyle Filipowski | 52% | 9.0<br><sub>5,-,7,-,-</sub> | 4.4<br><sub>7,-,1,-,-</sub> |  | 2.8<br><sub>1,-,0,-,-</sub> |  | 0.9<br><sub>1,-,0,-,-</sub> |  | 0.3<br><sub>1,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.6 | 8.1 |

</details>

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Mikal Bridges | 99% | 35.9<br><sub>38,41,32,35,36</sub> | 18.6<br><sub>16,30,5,18,14</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>7,3,1,5,6</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 4.6<br><sub>4,3,3,4,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>4,6,1,4,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4 | 0.6 | 1.7 | 27.6 |
| OG Anunoby | 99% | 34.7<br><sub>26,31,34,33,34</sub> | 22.9<br><sub>21,17,20,10,15</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>8,5,10,2,5</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>1,3,2,2,3</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 2.8<br><sub>7,4,2,1,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.8 | 0.9 | 1.8 | 31.5 |
| Karl-Anthony Towns | 99% | 34.4<br><sub>31,28,36,33,36</sub> | 24.8<br><sub>15,17,16,23,22</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 14.0<br><sub>15,13,11,15,19</sub> | 13.5<br><sub>o 46% · u 54%</sub> | 5.4<br><sub>1,2,4,4,6</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.9<br><sub>0,0,1,2,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.9 | 3.0 | 44.2 |
| Josh Hart | 99% | 34.0<br><sub>32,27,35,32,35</sub> | 13.8<br><sub>2,4,18,5,9</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 7.5<br><sub>5,7,4,7,8</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 6.4<br><sub>1,9,2,8,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>0,0,5,1,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.4 | 0.3 | 2.0 | 27.6 |
| Jose Alvarado | 88% | 25.9<br><sub>6,-,1,17,29</sub> | 11.0<br><sub>0,-,0,8,10</sub> |  | 2.8<br><sub>0,-,0,1,3</sub> |  | 4.3<br><sub>0,-,0,1,5</sub> |  | 1.8<br><sub>0,-,0,2,2</sub> |  | 1.2 | 0.3 | 1.4 | 18.1 |
| Tyler Kolek | 84% | 24.3<br><sub>17,12,9,17,20</sub> | 10.1<br><sub>11,3,2,6,13</sub> |  | 3.0<br><sub>1,2,0,2,1</sub> |  | 6.5<br><sub>4,4,3,4,2</sub> |  | 1.4<br><sub>1,0,0,2,3</sub> |  | 0.8 | 0.2 | 1.4 | 19.6 |
| Dalton Knecht | 67% | 17.1<br><sub>-,4,12,17,17</sub> | 7.2<br><sub>-,0,7,3,3</sub> |  | 2.7<br><sub>-,0,1,3,3</sub> |  | 0.9<br><sub>-,1,0,0,0</sub> |  | 1.1<br><sub>-,0,1,1,1</sub> |  | 0.3 | 0.3 | 0.7 | 10.8 |
| James Wiseman | 88% | 15.8<br><sub>6,17,12,15,12</sub> | 5.6<br><sub>1,6,4,4,2</sub> |  | 5.3<br><sub>3,6,6,8,2</sub> |  | 0.8<br><sub>0,2,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.8 | 0.9 | 11.6 |
| Pacome Dadiet | 64% | 15.2<br><sub>-,2,-,4,14</sub> | 6.4<br><sub>-,0,-,0,12</sub> |  | 2.1<br><sub>-,0,-,0,0</sub> |  | 1.0<br><sub>-,0,-,0,1</sub> |  | 0.9<br><sub>-,0,-,0,3</sub> |  | 0.5 | 0.2 | 0.6 | 9.6 |
| Andre Drummond | 52% | 14.9<br><sub>12,-,-,-,-</sub> | 4.8<br><sub>2,-,-,-,-</sub> |  | 6.7<br><sub>5,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.5 | 0.7 | 0.7 | 12.4 |
| Jaden Akins | 48% | 9.5<br><sub>-,-,-,-,6</sub> | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.2 | 0.5 | 1.3 |
| Tyler Nickel | 67% | 8.7<br><sub>-,-,1,-,-</sub> | 3.4<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 4.2 |

</details>

<details><summary>if Jalen Brunson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson (NYK) | 100% | 36.3<br><sub>37,36,39,37,-</sub> | 29.6<br><sub>24,17,25,28,-</sub> | 26.5 · – | 3.0<br><sub>3,3,1,1,-</sub> | 2.5 | 6.9<br><sub>6,3,12,4,-</sub> | 5.5 | 2.6<br><sub>2,1,1,2,-</sub> | 2.5 | 1.1 | 0.2 | 2.5 | 39.5 |
| Mikal Bridges (NYK) | 99% | 34.7<br><sub>38,41,32,35,36</sub> | 15.3<br><sub>16,30,5,18,14</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>7,3,1,5,6</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>4,3,3,4,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>4,6,1,4,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.6 | 1.2 | 23.2 |
| OG Anunoby (NYK) | 99% | 33.9<br><sub>26,31,34,33,34</sub> | 17.9<br><sub>21,17,20,10,15</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 5.5<br><sub>8,5,10,2,5</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>1,3,2,2,3</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 2.5<br><sub>7,4,2,1,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.8 | 0.9 | 1.4 | 25.7 |
| Karl-Anthony Towns (NYK) | 99% | 33.8<br><sub>31,28,36,33,36</sub> | 21.6<br><sub>15,17,16,23,22</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 13.5<br><sub>15,13,11,15,19</sub> | 13.5<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>1,2,4,4,6</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.8<br><sub>0,0,1,2,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.9 | 2.6 | 39.6 |
| Josh Hart (NYK) | 99% | 33.4<br><sub>32,27,35,32,35</sub> | 11.4<br><sub>2,4,18,5,9</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 7.4<br><sub>5,7,4,7,8</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>1,9,2,8,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>0,0,5,1,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.4 | 0.3 | 1.6 | 24.0 |
| Jose Alvarado (NYK) | 88% | 19.3<br><sub>6,-,1,17,29</sub> | 7.2<br><sub>0,-,0,8,10</sub> |  | 2.1<br><sub>0,-,0,1,3</sub> |  | 3.0<br><sub>0,-,0,1,5</sub> |  | 1.1<br><sub>0,-,0,2,2</sub> |  | 0.9 | 0.2 | 1.0 | 12.3 |
| Tyler Kolek (NYK) | 84% | 18.1<br><sub>17,12,9,17,20</sub> | 6.7<br><sub>11,3,2,6,13</sub> |  | 2.2<br><sub>1,2,0,2,1</sub> |  | 4.5<br><sub>4,4,3,4,2</sub> |  | 0.9<br><sub>1,0,0,2,3</sub> |  | 0.6 | 0.1 | 1.0 | 13.4 |
| Dalton Knecht (NYK) | 67% | 14.2<br><sub>-,4,12,17,17</sub> | 5.5<br><sub>-,0,7,3,3</sub> |  | 2.2<br><sub>-,0,1,3,3</sub> |  | 0.8<br><sub>-,1,0,0,0</sub> |  | 0.8<br><sub>-,0,1,1,1</sub> |  | 0.3 | 0.2 | 0.5 | 8.5 |
| James Wiseman (NYK) | 88% | 13.2<br><sub>6,17,12,15,12</sub> | 4.3<br><sub>1,6,4,4,2</sub> |  | 4.4<br><sub>3,6,6,8,2</sub> |  | 0.6<br><sub>0,2,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.7 | 0.8 | 9.3 |
| Pacome Dadiet (NYK) | 64% | 12.6<br><sub>-,2,-,4,14</sub> | 4.9<br><sub>-,0,-,0,12</sub> |  | 1.7<br><sub>-,0,-,0,0</sub> |  | 0.9<br><sub>-,0,-,0,1</sub> |  | 0.6<br><sub>-,0,-,0,3</sub> |  | 0.4 | 0.2 | 0.4 | 7.5 |
| Andre Drummond (NYK) | 52% | 12.3<br><sub>12,-,-,-,-</sub> | 3.6<br><sub>2,-,-,-,-</sub> |  | 5.4<br><sub>5,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.6 | 0.6 | 9.8 |
| Jaden Akins (NYK) | 48% | 7.4<br><sub>-,-,-,-,6</sub> | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 1.0 |
| Tyler Nickel (NYK) | 67% | 6.4<br><sub>-,-,1,-,-</sub> | 2.8<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.4 |
| Keyonte George (UTA) | 99% | 34.1<br><sub>32,38,28,27,36</sub> | 18.0<br><sub>12,25,17,9,21</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>2,2,2,1,6</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>8,8,2,5,12</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>0,3,4,0,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.2 | 2.9 | 27.6 |
| Lauri Markkanen (UTA) | 98% | 32.3<br><sub>23,35,26,27,35</sub> | 18.2<br><sub>9,19,11,13,20</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 6.3<br><sub>4,5,6,4,9</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.7<br><sub>2,0,2,3,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 2.5<br><sub>0,4,3,3,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 0.7 | 0.5 | 1.5 | 26.2 |
| Ace Bailey (UTA) | 99% | 30.5<br><sub>18,33,30,30,34</sub> | 13.8<br><sub>8,17,14,18,24</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>3,3,1,3,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>0,2,1,5,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>0,3,1,3,5</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.7 | 1.4 | 20.1 |
| Jusuf Nurkic (UTA) | 97% | 22.0<br><sub>25,21,22,26,20</sub> | 8.1<br><sub>15,2,6,9,4</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 8.4<br><sub>11,9,5,12,8</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 4.4<br><sub>6,6,2,8,6</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 0.5<br><sub>1,0,0,1,0</sub> | 0.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.5 | 1.8 | 20.9 |
| Brice Sensabaugh (UTA) | 99% | 21.0<br><sub>30,22,25,21,19</sub> | 11.3<br><sub>35,6,13,20,9</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 3.3<br><sub>9,6,13,1,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>0,0,0,3,0</sub> |  | 1.7<br><sub>6,1,1,3,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.6 | 0.2 | 1.2 | 16.1 |
| Jaxson Hayes (UTA) | 98% | 20.9<br><sub>19,21,16,18,28</sub> | 7.6<br><sub>5,16,2,1,19</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>9,3,2,5,7</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>1,2,1,0,5</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 1.0 | 14.2 |
| Jaren Jackson Jr. (UTA) | 98% | 20.7<br><sub>-,17,16,17,21</sub> | 12.4<br><sub>-,13,12,17,10</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>-,4,1,2,7</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>-,2,1,0,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>-,1,1,1,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.8 | 0.9 | 1.6 | 17.6 |
| Svi Mykhailiuk (UTA) | 88% | 19.5<br><sub>18,25,21,18,22</sub> | 6.7<br><sub>9,6,3,6,3</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>0,1,1,0,3</sub> |  | 1.4<br><sub>1,2,2,0,3</sub> |  | 1.1<br><sub>3,0,1,2,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.4 | 0.1 | 0.8 | 10.2 |
| Cam Thomas (UTA) | 97% | 14.3<br><sub>9,12,16,23,12</sub> | 7.3<br><sub>7,10,7,19,5</sub> |  | 1.5<br><sub>1,2,2,4,1</sub> |  | 2.0<br><sub>1,2,7,5,0</sub> |  | 0.7<br><sub>1,2,0,3,1</sub> |  | 0.3 | 0.1 | 0.9 | 10.8 |
| Isaiah Collier (UTA) | 52% | 13.0<br><sub>10,-,16,21,-</sub> | 5.1<br><sub>3,-,5,8,-</sub> |  | 1.7<br><sub>1,-,1,2,-</sub> |  | 2.9<br><sub>5,-,4,1,-</sub> |  | 0.3<br><sub>1,-,0,2,-</sub> |  | 0.5 | 0.1 | 1.2 | 9.8 |
| Josh Okogie (UTA) | 99% | 12.7<br><sub>14,6,11,13,14</sub> | 3.4<br><sub>0,0,5,9,0</sub> |  | 1.9<br><sub>2,1,2,4,4</sub> |  | 0.7<br><sub>3,2,0,0,0</sub> |  | 0.3<br><sub>0,0,1,1,0</sub> |  | 0.6 | 0.2 | 0.5 | 6.0 |
| Mo Bamba (UTA) | 52% | 9.2<br><sub>5,-,6,-,-</sub> | 2.8<br><sub>2,-,0,-,-</sub> |  | 2.9<br><sub>1,-,0,-,-</sub> |  | 0.4<br><sub>1,-,0,-,-</sub> |  | 0.1<br><sub>0,-,0,-,-</sub> |  | 0.2 | 0.5 | 0.4 | 6.1 |
| Kyle Filipowski (UTA) | 52% | 9.0<br><sub>5,-,7,-,-</sub> | 4.3<br><sub>7,-,1,-,-</sub> |  | 2.8<br><sub>1,-,0,-,-</sub> |  | 0.9<br><sub>1,-,0,-,-</sub> |  | 0.3<br><sub>1,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.6 | 8.0 |

</details>


### HOU @ PHI
Out: Joel Embiid (PHI), Ariel Hukporti (PHI), LeBron James (PHI), Jabari Smith Jr. (HOU)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.6–105.6 | HOU 69% | 1.45 / 3.20 | PHI +6.5 | 217.5 | PHI +5.5 covers 46%; o224.5 37% |
| Expected (weighted by chance each plays) | 113.7–106.0 | HOU 71% | 1.41 / 3.44 | PHI +7.5 | 219.5 | PHI +5.5 covers 44%; o224.5 39% |
| if Tari Eason plays | 113.9–106.1 | HOU 71% | 1.41 / 3.41 | PHI +7.5 | 219.5 | PHI +5.5 covers 43%; o224.5 40% |
| if Marcus Smart plays | 113.6–106.4 | HOU 69% | 1.44 / 3.26 | PHI +7.5 | 219.5 | PHI +5.5 covers 45%; o224.5 40% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tari Eason (HOU) | Questionable | 55% | 30.1 | 12.5 | 6.9 | 2.1 | 1.4 | 1.3 | 1.0 | 1.5 | 21.5 | full tables below |
| Marcus Smart (HOU) | Questionable | 55% | 27.5 | 9.6 | 3.2 | 3.3 | 1.3 | 1.1 | 0.5 | 1.9 | 16.1 | full tables below |

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant | 99% | 36.8<br><sub>38,37,30,29,35</sub> | 26.8<br><sub>26,27,21,16,21</sub> | 22.5 · –<br><sub>o 53% · u 47%</sub> | 5.2<br><sub>3,9,1,1,1</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 5.3<br><sub>6,3,3,3,2</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.1<br><sub>1,2,0,0,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.8 | 3.2 | 37.3 |
| Amen Thompson | 98% | 36.3<br><sub>38,42,21,32,31</sub> | 19.5<br><sub>31,26,10,16,4</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 8.1<br><sub>7,17,4,5,8</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>1,6,5,4,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 0.8<br><sub>2,2,1,1,1</sub> |  | 1.2 | 0.7 | 2.4 | 31.9 |
| Alperen Sengun | 88% | 36.0<br><sub>33,-,26,34,36</sub> | 25.4<br><sub>18,-,15,25,26</sub> | 22.5 · –<br><sub>o 51% · u 49%</sub> | 10.1<br><sub>8,-,6,5,10</sub> | 9.5<br><sub>o 48% · u 52%</sub> | 8.0<br><sub>11,-,5,7,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 0.8<br><sub>0,-,0,1,2</sub> |  | 1.0 | 0.9 | 3.3 | 43.5 |
| Fred VanVleet | 86% | 34.6<br><sub>34,-,24,27,34</sub> | 16.6<br><sub>3,-,11,9,22</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>1,-,3,3,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 6.2<br><sub>7,-,5,7,3</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>1,-,3,1,6</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.5 | 0.5 | 1.6 | 26.6 |
| Reed Sheppard | 98% | 27.8<br><sub>13,19,21,21,20</sub> | 13.1<br><sub>0,0,13,12,6</sub> |  | 2.8<br><sub>0,1,3,1,2</sub> |  | 3.2<br><sub>2,0,4,1,3</sub> |  | 2.4<br><sub>0,0,2,1,2</sub> |  | 1.6 | 0.6 | 1.5 | 19.1 |
| Steven Adams | 52% | 20.0<br><sub>-,18,9,-,-</sub> | 5.0<br><sub>-,6,2,-,-</sub> |  | 7.9<br><sub>-,13,5,-,-</sub> |  | 1.2<br><sub>-,2,1,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.5 | 0.6 | 0.9 | 14.2 |
| Bogdan Bogdanovic | 66% | 19.2<br><sub>-,10,10,-,6</sub> | 6.9<br><sub>-,6,0,-,0</sub> |  | 2.3<br><sub>-,0,0,-,0</sub> |  | 1.6<br><sub>-,0,0,-,0</sub> |  | 1.1<br><sub>-,2,0,-,0</sub> |  | 0.6 | 0.2 | 0.8 | 10.8 |
| Clint Capela | 67% | 18.3<br><sub>4,-,14,14,10</sub> | 4.7<br><sub>0,-,4,2,4</sub> |  | 7.3<br><sub>0,-,6,5,9</sub> |  | 1.1<br><sub>0,-,0,0,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.6 | 1.1 | 0.7 | 13.1 |
| Isaiah Crawford | 58% | 17.9<br><sub>-,6,9,3,-</sub> | 5.1<br><sub>-,0,0,0,-</sub> |  | 3.6<br><sub>-,0,1,2,-</sub> |  | 0.8<br><sub>-,1,0,0,-</sub> |  | 0.5<br><sub>-,0,0,0,-</sub> |  | 0.5 | 0.4 | 0.6 | 9.6 |
| Jae'Sean Tate | 66% | 17.8<br><sub>-,-,6,3,6</sub> | 5.2<br><sub>-,-,0,1,0</sub> |  | 4.3<br><sub>-,-,1,2,5</sub> |  | 1.2<br><sub>-,-,0,1,1</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.5 | 0.2 | 0.7 | 10.7 |
| Bruce Thornton | 52% | 14.5<br><sub>-,-,9,-,-</sub> | 5.5<br><sub>-,-,10,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,1,-,-</sub> |  | 0.6 | 0.2 | 0.7 | 6.8 |
| Oscar Tshiebwe | 48% | 13.8<br><sub>-,-,-,-,-</sub> | 4.6<br><sub>-,-,-,-,-</sub> |  | 6.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.4 | 0.6 | 11.4 |
| Julian Phillips | 2% | 13.7 | 4.3 |  | 1.5 |  | 0.5 |  | 0.4 |  | 0.7 | 0.2 | 0.5 | 6.4 |
| Quadir Copeland | 2% | 8.2 | 3.2 |  | 1.5 |  | 0.8 |  | 0.2 |  | 0.2 | 0.2 | 0.4 | 5.5 |

</details>

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 98% | 36.3<br><sub>33,34,31,33,36</sub> | 25.4<br><sub>19,29,15,31,18</sub> | 26.5 · –<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>4,1,3,2,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 6.2<br><sub>4,2,2,4,3</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>0,0,1,5,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.5 | 2.5 | 34.8 |
| VJ Edgecombe | 99% | 36.0<br><sub>30,38,34,40,37</sub> | 15.7<br><sub>7,9,5,16,9</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>3,5,3,5,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>3,6,4,4,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>1,0,1,3,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.6 | 0.5 | 1.9 | 26.6 |
| Jaylen Brown | 99% | 32.6<br><sub>-,-,-,25,32</sub> | 23.1<br><sub>-,-,-,6,25</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>-,-,-,3,3</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>-,-,-,2,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>-,-,-,0,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.4 | 3.1 | 32.6 |
| Dean Wade | 88% | 26.2<br><sub>-,-,-,23,21</sub> | 4.7<br><sub>-,-,-,3,6</sub> | 5.5 · –<br><sub>o 44% · u 56%</sub> | 4.4<br><sub>-,-,-,5,1</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>-,-,-,4,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.6<br><sub>-,-,-,1,2</sub> | 1.5<br><sub>o 30% · u 70%</sub> | 1.0 | 0.3 | 0.6 | 10.6 |
| Kentavious Caldwell-Pope | 99% | 24.0<br><sub>25,30,25,16,22</sub> | 6.3<br><sub>3,11,6,0,3</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>1,2,2,1,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.7<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9<br><sub>1,3,0,0,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.3 | 0.8 | 10.3 |
| Anfernee Simons | 99% | 20.5<br><sub>28,24,20,12,14</sub> | 9.3<br><sub>6,9,8,2,5</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>3,2,1,1,0</sub> |  | 1.5<br><sub>1,0,1,0,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.5<br><sub>0,3,2,0,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.5 | 0.1 | 0.9 | 12.4 |
| Adem Bona | 99% | 19.6<br><sub>13,8,14,4,25</sub> | 4.7<br><sub>6,2,2,0,4</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 5.4<br><sub>3,6,3,0,3</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 0.8<br><sub>1,0,1,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.0 | 11.0 |
| Dominick Barlow | 88% | 19.4<br><sub>23,14,14,18,14</sub> | 6.6<br><sub>12,6,6,2,4</sub> |  | 4.3<br><sub>5,2,2,4,2</sub> |  | 0.9<br><sub>2,1,0,0,0</sub> |  | 0.2<br><sub>0,0,1,0,0</sub> |  | 0.7 | 0.7 | 0.7 | 11.8 |
| Jabari Walker | 98% | 14.4<br><sub>9,7,9,-,6</sub> | 5.3<br><sub>0,0,3,-,1</sub> |  | 3.9<br><sub>2,3,1,-,1</sub> |  | 0.8<br><sub>0,1,0,-,0</sub> |  | 0.4<br><sub>0,0,1,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 10.0 |
| Justin Edwards | 52% | 11.9<br><sub>5,9,12,-,-</sub> | 4.6<br><sub>2,0,6,-,-</sub> |  | 1.5<br><sub>1,0,0,-,-</sub> |  | 0.6<br><sub>0,1,1,-,-</sub> |  | 0.5<br><sub>0,0,2,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 6.7 |
| Labaron Philon Jr. | 58% | 9.5<br><sub>9,3,14,-,-</sub> | 4.2<br><sub>10,2,7,-,-</sub> |  | 1.0<br><sub>1,0,0,-,-</sub> |  | 1.1<br><sub>0,0,2,-,-</sub> |  | 0.3<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.2 |
| Rayan Rupert | 48% | 8.6<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 5.7 |
| Tacko Fall | 63% | 8.0<br><sub>7,5,2,-,-</sub> | 2.4<br><sub>2,2,0,-,-</sub> |  | 2.2<br><sub>3,2,0,-,-</sub> |  | 0.3<br><sub>0,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.1 | 0.8 | 0.5 | 5.0 |
| Caleb Love | 63% | 7.0<br><sub>-,-,9,-,-</sub> | 2.8<br><sub>-,-,3,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.0 |

</details>

<details><summary>if Tari Eason plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant (HOU) | 99% | 36.9<br><sub>38,37,30,29,35</sub> | 26.3<br><sub>26,27,21,16,21</sub> | 22.5 · –<br><sub>o 53% · u 47%</sub> | 5.2<br><sub>3,9,1,1,1</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 5.0<br><sub>6,3,3,3,2</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>1,2,0,0,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.8 | 3.0 | 36.5 |
| Alperen Sengun (HOU) | 88% | 36.1<br><sub>33,-,26,34,36</sub> | 24.3<br><sub>18,-,15,25,26</sub> | 22.5 · –<br><sub>o 51% · u 49%</sub> | 9.9<br><sub>8,-,6,5,10</sub> | 9.5<br><sub>o 48% · u 52%</sub> | 7.8<br><sub>11,-,5,7,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 0.8<br><sub>0,-,0,1,2</sub> |  | 1.0 | 0.9 | 3.0 | 42.0 |
| Amen Thompson (HOU) | 98% | 36.0<br><sub>38,42,21,32,31</sub> | 18.2<br><sub>31,26,10,16,4</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 7.9<br><sub>7,17,4,5,8</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>1,6,5,4,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 0.8<br><sub>2,2,1,1,1</sub> |  | 1.1 | 0.7 | 2.2 | 30.2 |
| Fred VanVleet (HOU) | 86% | 34.5<br><sub>34,-,24,27,34</sub> | 15.2<br><sub>3,-,11,9,22</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>1,-,3,3,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 6.0<br><sub>7,-,5,7,3</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>1,-,3,1,6</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.5 | 0.5 | 1.5 | 24.9 |
| Tari Eason (HOU) | 100% | 30.1<br><sub>23,37,20,26,28</sub> | 12.5<br><sub>10,16,15,15,13</sub> | 12.5 · – | 6.9<br><sub>4,7,5,7,3</sub> | 6.5 | 2.1<br><sub>1,3,3,2,2</sub> | 1.5 | 1.4<br><sub>0,2,1,3,3</sub> | 1.5 | 1.3 | 1.0 | 1.5 | 21.5 |
| Reed Sheppard (HOU) | 98% | 25.4<br><sub>13,19,21,21,20</sub> | 11.3<br><sub>0,0,13,12,6</sub> |  | 2.5<br><sub>0,1,3,1,2</sub> |  | 2.8<br><sub>2,0,4,1,3</sub> |  | 2.0<br><sub>0,0,2,1,2</sub> |  | 1.4 | 0.5 | 1.2 | 16.7 |
| Steven Adams (HOU) | 52% | 17.1<br><sub>-,18,9,-,-</sub> | 4.2<br><sub>-,6,2,-,-</sub> |  | 6.8<br><sub>-,13,5,-,-</sub> |  | 1.1<br><sub>-,2,1,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.4 | 0.5 | 0.7 | 12.1 |
| Bogdan Bogdanovic (HOU) | 66% | 15.1<br><sub>-,10,10,-,6</sub> | 5.2<br><sub>-,6,0,-,0</sub> |  | 1.8<br><sub>-,0,0,-,0</sub> |  | 1.2<br><sub>-,0,0,-,0</sub> |  | 0.7<br><sub>-,2,0,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 8.2 |
| Clint Capela (HOU) | 67% | 14.7<br><sub>4,-,14,14,10</sub> | 3.6<br><sub>0,-,4,2,4</sub> |  | 5.8<br><sub>0,-,6,5,9</sub> |  | 0.9<br><sub>0,-,0,0,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.9 | 0.6 | 10.3 |
| Jae'Sean Tate (HOU) | 66% | 12.2<br><sub>-,-,6,3,6</sub> | 3.5<br><sub>-,-,0,1,0</sub> |  | 3.0<br><sub>-,-,1,2,5</sub> |  | 0.9<br><sub>-,-,0,1,1</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.3 | 0.2 | 0.5 | 7.3 |
| Isaiah Crawford (HOU) | 58% | 11.8<br><sub>-,6,9,3,-</sub> | 3.3<br><sub>-,0,0,0,-</sub> |  | 2.3<br><sub>-,0,1,2,-</sub> |  | 0.6<br><sub>-,1,0,0,-</sub> |  | 0.3<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.2 |
| Julian Phillips (HOU) | 2% | 11.1 | 3.7 |  | 1.3 |  | 0.5 |  | 0.3 |  | 0.5 | 0.2 | 0.4 | 5.6 |
| Oscar Tshiebwe (HOU) | 48% | 11.1<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 4.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 9.1 |
| Bruce Thornton (HOU) | 52% | 10.9<br><sub>-,-,9,-,-</sub> | 4.4<br><sub>-,-,10,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,1,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 5.4 |
| Quadir Copeland (HOU) | 2% | 8.5 | 3.5 |  | 1.7 |  | 0.8 |  | 0.2 |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Tyrese Maxey (PHI) | 98% | 36.4<br><sub>33,34,31,33,36</sub> | 25.4<br><sub>19,29,15,31,18</sub> | 26.5 · –<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>4,1,3,2,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 6.2<br><sub>4,2,2,4,3</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>0,0,1,5,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.5 | 2.5 | 34.9 |
| VJ Edgecombe (PHI) | 99% | 36.0<br><sub>30,38,34,40,37</sub> | 15.7<br><sub>7,9,5,16,9</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>3,5,3,5,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>3,6,4,4,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>1,0,1,3,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.6 | 0.5 | 1.9 | 26.5 |
| Jaylen Brown (PHI) | 99% | 32.6<br><sub>-,-,-,25,32</sub> | 23.2<br><sub>-,-,-,6,25</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>-,-,-,3,3</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>-,-,-,2,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>-,-,-,0,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.4 | 3.1 | 32.6 |
| Dean Wade (PHI) | 88% | 26.1<br><sub>-,-,-,23,21</sub> | 4.6<br><sub>-,-,-,3,6</sub> | 5.5 · –<br><sub>o 44% · u 56%</sub> | 4.5<br><sub>-,-,-,5,1</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>-,-,-,4,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.6<br><sub>-,-,-,1,2</sub> | 1.5<br><sub>o 30% · u 70%</sub> | 1.0 | 0.3 | 0.6 | 10.6 |
| Kentavious Caldwell-Pope (PHI) | 99% | 24.0<br><sub>25,30,25,16,22</sub> | 6.4<br><sub>3,11,6,0,3</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>1,2,2,1,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9<br><sub>1,3,0,0,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.3 | 0.8 | 10.4 |
| Anfernee Simons (PHI) | 99% | 20.4<br><sub>28,24,20,12,14</sub> | 9.3<br><sub>6,9,8,2,5</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>3,2,1,1,0</sub> |  | 1.5<br><sub>1,0,1,0,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.5<br><sub>0,3,2,0,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.5 | 0.1 | 0.9 | 12.4 |
| Adem Bona (PHI) | 99% | 19.6<br><sub>13,8,14,4,25</sub> | 4.8<br><sub>6,2,2,0,4</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 5.4<br><sub>3,6,3,0,3</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 0.9<br><sub>1,0,1,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.0 | 11.0 |
| Dominick Barlow (PHI) | 88% | 19.4<br><sub>23,14,14,18,14</sub> | 6.6<br><sub>12,6,6,2,4</sub> |  | 4.3<br><sub>5,2,2,4,2</sub> |  | 0.9<br><sub>2,1,0,0,0</sub> |  | 0.2<br><sub>0,0,1,0,0</sub> |  | 0.7 | 0.7 | 0.7 | 11.8 |
| Jabari Walker (PHI) | 98% | 14.4<br><sub>9,7,9,-,6</sub> | 5.3<br><sub>0,0,3,-,1</sub> |  | 3.9<br><sub>2,3,1,-,1</sub> |  | 0.8<br><sub>0,1,0,-,0</sub> |  | 0.4<br><sub>0,0,1,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 9.9 |
| Justin Edwards (PHI) | 52% | 11.9<br><sub>5,9,12,-,-</sub> | 4.6<br><sub>2,0,6,-,-</sub> |  | 1.5<br><sub>1,0,0,-,-</sub> |  | 0.6<br><sub>0,1,1,-,-</sub> |  | 0.5<br><sub>0,0,2,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 6.7 |
| Labaron Philon Jr. (PHI) | 58% | 9.6<br><sub>9,3,14,-,-</sub> | 4.2<br><sub>10,2,7,-,-</sub> |  | 1.0<br><sub>1,0,0,-,-</sub> |  | 1.1<br><sub>0,0,2,-,-</sub> |  | 0.3<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.3 |
| Rayan Rupert (PHI) | 48% | 8.6<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 5.7 |
| Tacko Fall (PHI) | 63% | 8.0<br><sub>7,5,2,-,-</sub> | 2.5<br><sub>2,2,0,-,-</sub> |  | 2.2<br><sub>3,2,0,-,-</sub> |  | 0.3<br><sub>0,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.1 | 0.8 | 0.5 | 5.0 |
| Caleb Love (PHI) | 63% | 7.1<br><sub>-,-,9,-,-</sub> | 2.9<br><sub>-,-,3,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,1,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.1 |

</details>

<details><summary>if Marcus Smart plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant (HOU) | 99% | 36.9<br><sub>38,37,30,29,35</sub> | 26.6<br><sub>26,27,21,16,21</sub> | 22.5 · –<br><sub>o 53% · u 47%</sub> | 5.2<br><sub>3,9,1,1,1</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 4.8<br><sub>6,3,3,3,2</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.1<br><sub>1,2,0,0,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.9 | 3.0 | 36.6 |
| Alperen Sengun (HOU) | 88% | 36.0<br><sub>33,-,26,34,36</sub> | 24.9<br><sub>18,-,15,25,26</sub> | 22.5 · –<br><sub>o 51% · u 49%</sub> | 9.9<br><sub>8,-,6,5,10</sub> | 9.5<br><sub>o 48% · u 52%</sub> | 7.6<br><sub>11,-,5,7,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 0.8<br><sub>0,-,0,1,2</sub> |  | 1.0 | 0.9 | 3.0 | 42.4 |
| Amen Thompson (HOU) | 98% | 35.6<br><sub>38,42,21,32,31</sub> | 18.6<br><sub>31,26,10,16,4</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 7.9<br><sub>7,17,4,5,8</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>1,6,5,4,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 0.7<br><sub>2,2,1,1,1</sub> |  | 1.1 | 0.7 | 2.1 | 30.4 |
| Fred VanVleet (HOU) | 86% | 34.1<br><sub>34,-,24,27,34</sub> | 15.4<br><sub>3,-,11,9,22</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>1,-,3,3,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 5.7<br><sub>7,-,5,7,3</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>1,-,3,1,6</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.4 | 0.5 | 1.5 | 24.7 |
| Marcus Smart (HOU) | 100% | 27.5<br><sub>23,33,19,23,21</sub> | 9.6<br><sub>10,9,7,22,4</sub> |  | 3.2<br><sub>3,5,1,0,6</sub> |  | 3.3<br><sub>3,4,5,3,2</sub> |  | 1.3<br><sub>1,1,2,4,0</sub> |  | 1.1 | 0.5 | 1.9 | 16.1 |
| Reed Sheppard (HOU) | 98% | 24.5<br><sub>13,19,21,21,20</sub> | 11.0<br><sub>0,0,13,12,6</sub> |  | 2.5<br><sub>0,1,3,1,2</sub> |  | 2.6<br><sub>2,0,4,1,3</sub> |  | 1.9<br><sub>0,0,2,1,2</sub> |  | 1.3 | 0.5 | 1.1 | 16.1 |
| Steven Adams (HOU) | 52% | 17.1<br><sub>-,18,9,-,-</sub> | 4.3<br><sub>-,6,2,-,-</sub> |  | 6.8<br><sub>-,13,5,-,-</sub> |  | 1.1<br><sub>-,2,1,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.4 | 0.5 | 0.8 | 12.2 |
| Clint Capela (HOU) | 67% | 14.9<br><sub>4,-,14,14,10</sub> | 3.7<br><sub>0,-,4,2,4</sub> |  | 5.8<br><sub>0,-,6,5,9</sub> |  | 0.9<br><sub>0,-,0,0,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.5 | 0.9 | 0.6 | 10.4 |
| Bogdan Bogdanovic (HOU) | 66% | 14.2<br><sub>-,10,10,-,6</sub> | 5.0<br><sub>-,6,0,-,0</sub> |  | 1.7<br><sub>-,0,0,-,0</sub> |  | 1.1<br><sub>-,0,0,-,0</sub> |  | 0.7<br><sub>-,2,0,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 7.8 |
| Isaiah Crawford (HOU) | 58% | 13.3<br><sub>-,6,9,3,-</sub> | 3.7<br><sub>-,0,0,0,-</sub> |  | 2.7<br><sub>-,0,1,2,-</sub> |  | 0.7<br><sub>-,1,0,0,-</sub> |  | 0.3<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.3 | 0.5 | 7.1 |
| Jae'Sean Tate (HOU) | 66% | 13.2<br><sub>-,-,6,3,6</sub> | 3.9<br><sub>-,-,0,1,0</sub> |  | 3.2<br><sub>-,-,1,2,5</sub> |  | 0.9<br><sub>-,-,0,1,1</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.2 | 0.5 | 8.1 |
| Julian Phillips (HOU) | 2% | 12.2 | 4.0 |  | 1.5 |  | 0.5 |  | 0.4 |  | 0.6 | 0.2 | 0.4 | 6.1 |
| Oscar Tshiebwe (HOU) | 48% | 11.1<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 4.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 9.2 |
| Bruce Thornton (HOU) | 52% | 9.8<br><sub>-,-,9,-,-</sub> | 4.0<br><sub>-,-,10,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,1,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 5.0 |
| Quadir Copeland (HOU) | 2% | 8.6 | 3.4 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.2 | 0.2 | 0.5 | 5.7 |
| Tyrese Maxey (PHI) | 98% | 36.3<br><sub>33,34,31,33,36</sub> | 25.5<br><sub>19,29,15,31,18</sub> | 26.5 · –<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>4,1,3,2,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 6.2<br><sub>4,2,2,4,3</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>0,0,1,5,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.5 | 2.5 | 35.0 |
| VJ Edgecombe (PHI) | 99% | 36.0<br><sub>30,38,34,40,37</sub> | 15.8<br><sub>7,9,5,16,9</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>3,5,3,5,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>3,6,4,4,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>1,0,1,3,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.6 | 0.5 | 1.9 | 26.6 |
| Jaylen Brown (PHI) | 99% | 32.6<br><sub>-,-,-,25,32</sub> | 23.2<br><sub>-,-,-,6,25</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>-,-,-,3,3</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>-,-,-,2,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>-,-,-,0,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.4 | 3.1 | 32.7 |
| Dean Wade (PHI) | 88% | 26.2<br><sub>-,-,-,23,21</sub> | 4.7<br><sub>-,-,-,3,6</sub> | 5.5 · –<br><sub>o 44% · u 56%</sub> | 4.5<br><sub>-,-,-,5,1</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>-,-,-,4,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.6<br><sub>-,-,-,1,2</sub> | 1.5<br><sub>o 30% · u 70%</sub> | 1.0 | 0.3 | 0.6 | 10.7 |
| Kentavious Caldwell-Pope (PHI) | 99% | 24.0<br><sub>25,30,25,16,22</sub> | 6.3<br><sub>3,11,6,0,3</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>1,2,2,1,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.7<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9<br><sub>1,3,0,0,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.3 | 0.8 | 10.4 |
| Anfernee Simons (PHI) | 99% | 20.5<br><sub>28,24,20,12,14</sub> | 9.3<br><sub>6,9,8,2,5</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>3,2,1,1,0</sub> |  | 1.5<br><sub>1,0,1,0,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.5<br><sub>0,3,2,0,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.5 | 0.1 | 0.9 | 12.5 |
| Adem Bona (PHI) | 99% | 19.6<br><sub>13,8,14,4,25</sub> | 4.8<br><sub>6,2,2,0,4</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 5.3<br><sub>3,6,3,0,3</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 0.9<br><sub>1,0,1,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.0 | 11.0 |
| Dominick Barlow (PHI) | 88% | 19.4<br><sub>23,14,14,18,14</sub> | 6.6<br><sub>12,6,6,2,4</sub> |  | 4.3<br><sub>5,2,2,4,2</sub> |  | 0.9<br><sub>2,1,0,0,0</sub> |  | 0.2<br><sub>0,0,1,0,0</sub> |  | 0.7 | 0.7 | 0.7 | 11.8 |
| Jabari Walker (PHI) | 98% | 14.4<br><sub>9,7,9,-,6</sub> | 5.3<br><sub>0,0,3,-,1</sub> |  | 3.9<br><sub>2,3,1,-,1</sub> |  | 0.8<br><sub>0,1,0,-,0</sub> |  | 0.4<br><sub>0,0,1,-,0</sub> |  | 0.4 | 0.2 | 0.6 | 10.0 |
| Justin Edwards (PHI) | 52% | 11.9<br><sub>5,9,12,-,-</sub> | 4.6<br><sub>2,0,6,-,-</sub> |  | 1.5<br><sub>1,0,0,-,-</sub> |  | 0.6<br><sub>0,1,1,-,-</sub> |  | 0.5<br><sub>0,0,2,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 6.7 |
| Labaron Philon Jr. (PHI) | 58% | 9.5<br><sub>9,3,14,-,-</sub> | 4.2<br><sub>10,2,7,-,-</sub> |  | 1.0<br><sub>1,0,0,-,-</sub> |  | 1.1<br><sub>0,0,2,-,-</sub> |  | 0.3<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.2 |
| Rayan Rupert (PHI) | 48% | 8.6<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 5.7 |
| Tacko Fall (PHI) | 63% | 8.0<br><sub>7,5,2,-,-</sub> | 2.5<br><sub>2,2,0,-,-</sub> |  | 2.3<br><sub>3,2,0,-,-</sub> |  | 0.3<br><sub>0,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.1 | 0.8 | 0.5 | 5.0 |
| Caleb Love (PHI) | 63% | 7.0<br><sub>-,-,9,-,-</sub> | 2.8<br><sub>-,-,3,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.0 |

</details>


### TOR @ MEM
Out: GG Jackson (MEM), Ty Jerome (MEM), Scottie Barnes (TOR), Trayce Jackson-Davis (TOR), Kawhi Leonard (TOR)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 106.5–112.3 | TOR 34% | 2.93 / 1.52 | MEM -5.5 | 218.5 | MEM -6.5 covers 48%; o218.5 50% |
| Expected (weighted by chance each plays) | 107.2–112.4 | TOR 34% | 2.95 / 1.51 | MEM -5.5 | 219.5 | MEM -6.5 covers 47%; o218.5 52% |
| if Jamison Battle plays | 106.7–111.6 | TOR 36% | 2.74 / 1.57 | MEM -4.5 | 218.5 | MEM -6.5 covers 45%; o218.5 49% |
| if Jakob Poeltl plays | 106.4–110.3 | TOR 39% | 2.55 / 1.65 | MEM -3.5 | 216.5 | MEM -6.5 covers 43%; o218.5 46% |
| if Jaylen Wells plays | 106.7–112.9 | TOR 33% | 3.04 / 1.49 | MEM -6.5 | 219.5 | MEM -6.5 covers 49%; o218.5 52% |
| if Cedric Coward plays | 106.7–113.7 | TOR 31% | 3.25 / 1.44 | MEM -6.5 | 220.5 | MEM -6.5 covers 51%; o218.5 54% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamison Battle (TOR) | Questionable | 55% | 26.6 | 11.3 | 4.3 | 0.9 | 1.9 | 0.6 | 0.2 | 0.9 | 16.6 | full tables below |
| Jakob Poeltl (TOR) | Questionable | 55% | 26.2 | 11.4 | 7.7 | 1.9 | 0.0 | 1.0 | 1.1 | 1.6 | 21.0 | full tables below |
| Jaylen Wells (MEM) | Questionable | 55% | 23.8 | 10.1 | 3.1 | 1.1 | 1.4 | 0.7 | 0.1 | 0.8 | 14.4 | full tables below |
| Cedric Coward (MEM) | Questionable | 55% | 31.7 | 19.6 | 7.5 | 3.4 | 2.4 | 1.0 | 0.6 | 3.0 | 30.5 | full tables below |

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett | 99% | 35.7<br><sub>-,33,39,36,33</sub> | 22.7<br><sub>-,17,19,16,9</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 6.4<br><sub>-,4,8,9,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.3<br><sub>-,2,6,4,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>-,2,0,0,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.4 | 2.9 | 33.4 |
| Immanuel Quickley | 98% | 34.3<br><sub>32,28,38,29,35</sub> | 21.3<br><sub>17,9,30,18,40</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>5,5,1,1,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 7.4<br><sub>2,6,6,7,6</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 3.0<br><sub>0,1,4,4,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.1 | 2.0 | 32.6 |
| Ja'Kobe Walter | 99% | 33.9<br><sub>30,32,34,32,31</sub> | 13.5<br><sub>2,12,16,17,5</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>3,2,8,3,5</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>2,4,3,2,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.2<br><sub>0,3,3,3,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.3 | 0.3 | 1.1 | 19.9 |
| Collin Murray-Boyles | 88% | 33.3<br><sub>-,-,28,31,35</sub> | 15.3<br><sub>-,-,17,20,22</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 7.6<br><sub>-,-,7,8,11</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>-,-,6,6,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.6<br><sub>-,-,1,0,1</sub> |  | 1.9 | 1.9 | 2.1 | 25.9 |
| Jamal Shead | 99% | 31.9<br><sub>18,20,31,27,33</sub> | 11.8<br><sub>3,3,4,11,8</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>0,3,1,0,5</sub> |  | 7.0<br><sub>0,8,8,5,4</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>1,0,0,1,0</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 1.2 | 0.4 | 2.1 | 21.2 |
| Allen Graves | 99% | 29.5<br><sub>15,32,27,30,24</sub> | 8.6<br><sub>7,4,12,4,2</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 6.0<br><sub>2,7,9,6,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.1<br><sub>0,0,1,1,0</sub> |  | 0.9<br><sub>1,0,1,0,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 1.0 | 0.5 | 1.0 | 15.7 |
| Alijah Martin | 96% | 19.2<br><sub>16,16,17,15,16</sub> | 7.0<br><sub>3,3,9,6,3</sub> |  | 3.2<br><sub>3,4,3,5,4</sub> |  | 1.2<br><sub>1,0,1,1,0</sub> |  | 0.7<br><sub>1,0,1,1,1</sub> |  | 0.7 | 0.2 | 1.0 | 11.4 |
| Malachi Smith | 86% | 15.8<br><sub>15,13,8,6,4</sub> | 4.9<br><sub>8,6,0,0,0</sub> |  | 2.3<br><sub>2,1,1,0,0</sub> |  | 1.6<br><sub>1,0,0,0,0</sub> |  | 0.5<br><sub>2,1,0,0,0</sub> |  | 0.6 | 0.2 | 0.6 | 8.8 |
| Kyle Anderson | 48% | 13.5<br><sub>5,2,3,-,-</sub> | 3.9<br><sub>2,0,0,-,-</sub> |  | 2.6<br><sub>1,1,0,-,-</sub> |  | 2.1<br><sub>1,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.6 | 0.5 | 0.6 | 8.5 |
| Nate Bittle | 67% | 13.0<br><sub>11,7,-,12,4</sub> | 5.4<br><sub>3,0,-,6,2</sub> |  | 2.5<br><sub>0,3,-,4,3</sub> |  | 0.7<br><sub>1,1,-,1,0</sub> |  | 0.5<br><sub>1,0,-,0,0</sub> |  | 0.4 | 0.8 | 0.6 | 8.6 |
| Kevin McCullar Jr. | 11% | 12.6<br><sub>-,-,-,-,-</sub> | 4.2<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.2 | 0.7 | 7.8 |
| Tyreke Key | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |

</details>

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cam Spencer | 99% | 33.0<br><sub>35,32,27,36,34</sub> | 17.8<br><sub>12,20,25,11,14</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>1,4,5,6,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.1<br><sub>6,11,3,7,7</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>3,3,2,1,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.2 | 2.7 | 28.7 |
| Kris Murray | 98% | 28.9<br><sub>26,31,23,31,28</sub> | 7.0<br><sub>4,7,0,8,7</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>5,6,2,6,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>4,2,0,1,6</sub> |  | 0.7<br><sub>0,1,0,2,1</sub> |  | 1.1 | 0.6 | 1.2 | 13.8 |
| Jerami Grant | 99% | 26.9<br><sub>25,21,21,20,26</sub> | 13.6<br><sub>18,11,12,9,9</sub> |  | 2.7<br><sub>3,0,1,2,4</sub> |  | 1.8<br><sub>2,3,2,0,2</sub> |  | 1.7<br><sub>4,1,0,1,3</sub> |  | 0.7 | 0.7 | 1.6 | 18.1 |
| Cameron Boozer | 98% | 26.1<br><sub>-,-,-,-,20</sub> | 14.5<br><sub>-,-,-,-,11</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 6.8<br><sub>-,-,-,-,6</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>-,-,-,-,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.7 | 0.7 | 2.7 | 25.2 |
| Isaiah Stewart | 99% | 22.9<br><sub>20,20,21,22,21</sub> | 11.4<br><sub>15,11,3,14,12</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 5.4<br><sub>8,5,4,5,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 0.9<br><sub>1,0,0,0,0</sub> |  | 0.8<br><sub>2,2,0,0,0</sub> |  | 0.4 | 1.4 | 1.3 | 17.7 |
| Zach Edey | 98% | 22.2<br><sub>26,26,19,25,15</sub> | 9.6<br><sub>10,6,9,6,11</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 7.9<br><sub>6,6,6,8,8</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>2,0,0,3,1</sub> |  | 0.1<br><sub>0,0,1,0,0</sub> |  | 0.5 | 1.4 | 1.3 | 18.6 |
| Taylor Hendricks | 98% | 20.4<br><sub>14,12,22,11,12</sub> | 8.4<br><sub>6,2,13,2,3</sub> |  | 3.9<br><sub>2,2,3,1,2</sub> |  | 0.9<br><sub>0,0,1,0,1</sub> |  | 0.9<br><sub>1,0,2,0,0</sub> |  | 0.7 | 0.5 | 1.0 | 13.2 |
| Scotty Pippen Jr. | 98% | 20.2<br><sub>10,12,18,15,17</sub> | 9.7<br><sub>6,3,12,5,0</sub> |  | 2.7<br><sub>0,4,1,2,3</sub> |  | 3.1<br><sub>1,2,2,0,2</sub> |  | 1.0<br><sub>2,1,1,1,0</sub> |  | 1.1 | 0.3 | 1.9 | 15.5 |
| Javon Small | 99% | 19.6<br><sub>14,17,21,12,14</sub> | 9.8<br><sub>13,11,10,4,10</sub> |  | 2.9<br><sub>1,1,3,2,4</sub> |  | 3.8<br><sub>7,6,5,1,1</sub> |  | 1.2<br><sub>1,3,2,0,2</sub> |  | 0.7 | 0.2 | 1.5 | 16.6 |
| Olivier-Maxence Prosper | 63% | 16.2<br><sub>-,-,5,-,12</sub> | 7.7<br><sub>-,-,6,-,0</sub> |  | 2.9<br><sub>-,-,0,-,1</sub> |  | 0.8<br><sub>-,-,0,-,1</sub> |  | 0.7<br><sub>-,-,1,-,0</sub> |  | 0.6 | 0.2 | 0.8 | 11.4 |
| Jahmai Mashack | 91% | 14.8<br><sub>11,12,16,11,-</sub> | 3.7<br><sub>1,4,3,0,-</sub> |  | 2.0<br><sub>2,2,2,1,-</sub> |  | 1.5<br><sub>0,1,1,2,-</sub> |  | 0.2<br><sub>0,0,1,0,-</sub> |  | 0.7 | 0.3 | 0.9 | 7.1 |
| Lawson Lovering | 56% | 8.1<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.6 | 4.7 |

</details>

<details><summary>if Jakob Poeltl plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cam Spencer (MEM) | 99% | 32.9<br><sub>35,32,27,36,34</sub> | 17.5<br><sub>12,20,25,11,14</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>1,4,5,6,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.2<br><sub>6,11,3,7,7</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>3,3,2,1,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.2 | 2.7 | 28.5 |
| Kris Murray (MEM) | 98% | 28.9<br><sub>26,31,23,31,28</sub> | 6.9<br><sub>4,7,0,8,7</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>5,6,2,6,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>4,2,0,1,6</sub> |  | 0.7<br><sub>0,1,0,2,1</sub> |  | 1.1 | 0.6 | 1.2 | 13.7 |
| Jerami Grant (MEM) | 99% | 27.0<br><sub>25,21,21,20,26</sub> | 13.5<br><sub>18,11,12,9,9</sub> |  | 2.7<br><sub>3,0,1,2,4</sub> |  | 1.8<br><sub>2,3,2,0,2</sub> |  | 1.7<br><sub>4,1,0,1,3</sub> |  | 0.7 | 0.7 | 1.6 | 18.0 |
| Cameron Boozer (MEM) | 98% | 26.1<br><sub>-,-,-,-,20</sub> | 14.4<br><sub>-,-,-,-,11</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 6.8<br><sub>-,-,-,-,6</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>-,-,-,-,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.7 | 0.7 | 2.7 | 25.1 |
| Isaiah Stewart (MEM) | 99% | 22.8<br><sub>20,20,21,22,21</sub> | 11.3<br><sub>15,11,3,14,12</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 5.3<br><sub>8,5,4,5,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 0.9<br><sub>1,0,0,0,0</sub> |  | 0.8<br><sub>2,2,0,0,0</sub> |  | 0.4 | 1.4 | 1.3 | 17.5 |
| Zach Edey (MEM) | 98% | 22.3<br><sub>26,26,19,25,15</sub> | 9.5<br><sub>10,6,9,6,11</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 7.9<br><sub>6,6,6,8,8</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>2,0,0,3,1</sub> |  | 0.1<br><sub>0,0,1,0,0</sub> |  | 0.5 | 1.4 | 1.3 | 18.6 |
| Taylor Hendricks (MEM) | 98% | 20.4<br><sub>14,12,22,11,12</sub> | 8.4<br><sub>6,2,13,2,3</sub> |  | 3.9<br><sub>2,2,3,1,2</sub> |  | 0.9<br><sub>0,0,1,0,1</sub> |  | 0.9<br><sub>1,0,2,0,0</sub> |  | 0.7 | 0.5 | 1.0 | 13.2 |
| Scotty Pippen Jr. (MEM) | 98% | 20.3<br><sub>10,12,18,15,17</sub> | 9.7<br><sub>6,3,12,5,0</sub> |  | 2.7<br><sub>0,4,1,2,3</sub> |  | 3.1<br><sub>1,2,2,0,2</sub> |  | 1.0<br><sub>2,1,1,1,0</sub> |  | 1.1 | 0.3 | 2.0 | 15.4 |
| Javon Small (MEM) | 99% | 19.5<br><sub>14,17,21,12,14</sub> | 9.7<br><sub>13,11,10,4,10</sub> |  | 2.9<br><sub>1,1,3,2,4</sub> |  | 3.8<br><sub>7,6,5,1,1</sub> |  | 1.2<br><sub>1,3,2,0,2</sub> |  | 0.7 | 0.2 | 1.5 | 16.4 |
| Olivier-Maxence Prosper (MEM) | 63% | 16.4<br><sub>-,-,5,-,12</sub> | 7.7<br><sub>-,-,6,-,0</sub> |  | 2.9<br><sub>-,-,0,-,1</sub> |  | 0.8<br><sub>-,-,0,-,1</sub> |  | 0.7<br><sub>-,-,1,-,0</sub> |  | 0.6 | 0.2 | 0.8 | 11.4 |
| Jahmai Mashack (MEM) | 91% | 14.8<br><sub>11,12,16,11,-</sub> | 3.6<br><sub>1,4,3,0,-</sub> |  | 1.9<br><sub>2,2,2,1,-</sub> |  | 1.5<br><sub>0,1,1,2,-</sub> |  | 0.2<br><sub>0,0,1,0,-</sub> |  | 0.7 | 0.3 | 0.9 | 7.1 |
| Lawson Lovering (MEM) | 56% | 8.1<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.6 | 4.6 |
| RJ Barrett (TOR) | 99% | 35.2<br><sub>-,33,39,36,33</sub> | 21.2<br><sub>-,17,19,16,9</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 6.1<br><sub>-,4,8,9,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.2<br><sub>-,2,6,4,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>-,2,0,0,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.4 | 2.8 | 31.5 |
| Immanuel Quickley (TOR) | 98% | 33.4<br><sub>32,28,38,29,35</sub> | 20.1<br><sub>17,9,30,18,40</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>5,5,1,1,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 7.1<br><sub>2,6,6,7,6</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 2.7<br><sub>0,1,4,4,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.1 | 2.0 | 31.0 |
| Ja'Kobe Walter (TOR) | 99% | 32.1<br><sub>30,32,34,32,31</sub> | 12.3<br><sub>2,12,16,17,5</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>3,2,8,3,5</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>2,4,3,2,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.0<br><sub>0,3,3,3,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.3 | 0.3 | 1.1 | 18.2 |
| Collin Murray-Boyles (TOR) | 88% | 31.2<br><sub>-,-,28,31,35</sub> | 14.4<br><sub>-,-,17,20,22</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 7.0<br><sub>-,-,7,8,11</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>-,-,6,6,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.6<br><sub>-,-,1,0,1</sub> |  | 1.8 | 1.8 | 2.0 | 24.1 |
| Jamal Shead (TOR) | 99% | 29.3<br><sub>18,20,31,27,33</sub> | 10.2<br><sub>3,3,4,11,8</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>0,3,1,0,5</sub> |  | 6.6<br><sub>0,8,8,5,4</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>1,0,0,1,0</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 1.1 | 0.3 | 2.0 | 19.0 |
| Allen Graves (TOR) | 99% | 27.3<br><sub>15,32,27,30,24</sub> | 8.0<br><sub>7,4,12,4,2</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 5.4<br><sub>2,7,9,6,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.0<br><sub>0,0,1,1,0</sub> |  | 0.8<br><sub>1,0,1,0,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.9 | 0.4 | 0.9 | 14.4 |
| Jakob Poeltl (TOR) | 100% | 26.2<br><sub>29,30,15,-,-</sub> | 11.4<br><sub>10,24,8,-,-</sub> |  | 7.7<br><sub>1,4,5,-,-</sub> |  | 1.9<br><sub>0,1,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 1.0 | 1.1 | 1.6 | 21.0 |
| Alijah Martin (TOR) | 96% | 16.6<br><sub>16,16,17,15,16</sub> | 5.8<br><sub>3,3,9,6,3</sub> |  | 2.6<br><sub>3,4,3,5,4</sub> |  | 1.1<br><sub>1,0,1,1,0</sub> |  | 0.6<br><sub>1,0,1,1,1</sub> |  | 0.6 | 0.2 | 1.0 | 9.5 |
| Malachi Smith (TOR) | 86% | 13.5<br><sub>15,13,8,6,4</sub> | 4.3<br><sub>8,6,0,0,0</sub> |  | 1.9<br><sub>2,1,1,0,0</sub> |  | 1.3<br><sub>1,0,0,0,0</sub> |  | 0.4<br><sub>2,1,0,0,0</sub> |  | 0.5 | 0.2 | 0.5 | 7.5 |
| Kevin McCullar Jr. (TOR) | 11% | 10.3<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.1 | 0.6 | 6.2 |
| Kyle Anderson (TOR) | 48% | 10.1<br><sub>5,2,3,-,-</sub> | 2.9<br><sub>2,0,0,-,-</sub> |  | 1.9<br><sub>1,1,0,-,-</sub> |  | 1.6<br><sub>1,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.3 | 0.5 | 6.5 |
| Nate Bittle (TOR) | 67% | 9.2<br><sub>11,7,-,12,4</sub> | 3.9<br><sub>3,0,-,6,2</sub> |  | 1.8<br><sub>0,3,-,4,3</sub> |  | 0.5<br><sub>1,1,-,1,0</sub> |  | 0.3<br><sub>1,0,-,0,0</sub> |  | 0.3 | 0.6 | 0.5 | 6.2 |
| Tyreke Key (TOR) | 30% | 8.5<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.8 |

</details>

<details><summary>if Jaylen Wells plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cam Spencer (MEM) | 99% | 32.2<br><sub>35,32,27,36,34</sub> | 17.0<br><sub>12,20,25,11,14</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>1,4,5,6,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 6.9<br><sub>6,11,3,7,7</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>3,3,2,1,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.2 | 2.6 | 27.6 |
| Kris Murray (MEM) | 98% | 27.0<br><sub>26,31,23,31,28</sub> | 6.4<br><sub>4,7,0,8,7</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>5,6,2,6,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>4,2,0,1,6</sub> |  | 0.6<br><sub>0,1,0,2,1</sub> |  | 1.0 | 0.5 | 1.1 | 12.5 |
| Cameron Boozer (MEM) | 98% | 25.0<br><sub>-,-,-,-,20</sub> | 14.2<br><sub>-,-,-,-,11</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 6.6<br><sub>-,-,-,-,6</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>-,-,-,-,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.2<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.6 | 0.7 | 2.8 | 24.5 |
| Jerami Grant (MEM) | 99% | 24.5<br><sub>25,21,21,20,26</sub> | 12.4<br><sub>18,11,12,9,9</sub> |  | 2.4<br><sub>3,0,1,2,4</sub> |  | 1.6<br><sub>2,3,2,0,2</sub> |  | 1.5<br><sub>4,1,0,1,3</sub> |  | 0.6 | 0.6 | 1.4 | 16.4 |
| Jaylen Wells (MEM) | 100% | 23.8<br><sub>23,24,24,23,11</sub> | 10.1<br><sub>6,11,0,6,7</sub> |  | 3.1<br><sub>0,5,4,5,2</sub> |  | 1.1<br><sub>2,2,0,0,0</sub> |  | 1.4<br><sub>1,2,0,1,1</sub> |  | 0.7 | 0.1 | 0.8 | 14.4 |
| Zach Edey (MEM) | 98% | 20.6<br><sub>26,26,19,25,15</sub> | 8.8<br><sub>10,6,9,6,11</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 7.3<br><sub>6,6,6,8,8</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 1.0<br><sub>2,0,0,3,1</sub> |  | 0.0<br><sub>0,0,1,0,0</sub> |  | 0.4 | 1.4 | 1.3 | 17.1 |
| Isaiah Stewart (MEM) | 99% | 20.2<br><sub>20,20,21,22,21</sub> | 10.1<br><sub>15,11,3,14,12</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>8,5,4,5,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 0.8<br><sub>1,0,0,0,0</sub> |  | 0.7<br><sub>2,2,0,0,0</sub> |  | 0.3 | 1.3 | 1.2 | 15.7 |
| Scotty Pippen Jr. (MEM) | 98% | 18.0<br><sub>10,12,18,15,17</sub> | 9.0<br><sub>6,3,12,5,0</sub> |  | 2.4<br><sub>0,4,1,2,3</sub> |  | 2.7<br><sub>1,2,2,0,2</sub> |  | 0.9<br><sub>2,1,1,1,0</sub> |  | 1.0 | 0.3 | 1.7 | 14.1 |
| Taylor Hendricks (MEM) | 98% | 17.9<br><sub>14,12,22,11,12</sub> | 7.8<br><sub>6,2,13,2,3</sub> |  | 3.3<br><sub>2,2,3,1,2</sub> |  | 0.8<br><sub>0,0,1,0,1</sub> |  | 0.8<br><sub>1,0,2,0,0</sub> |  | 0.6 | 0.5 | 0.9 | 11.9 |
| Javon Small (MEM) | 99% | 17.7<br><sub>14,17,21,12,14</sub> | 9.2<br><sub>13,11,10,4,10</sub> |  | 2.6<br><sub>1,1,3,2,4</sub> |  | 3.5<br><sub>7,6,5,1,1</sub> |  | 1.1<br><sub>1,3,2,0,2</sub> |  | 0.6 | 0.2 | 1.4 | 15.3 |
| Olivier-Maxence Prosper (MEM) | 63% | 13.2<br><sub>-,-,5,-,12</sub> | 6.2<br><sub>-,-,6,-,0</sub> |  | 2.3<br><sub>-,-,0,-,1</sub> |  | 0.6<br><sub>-,-,0,-,1</sub> |  | 0.5<br><sub>-,-,1,-,0</sub> |  | 0.5 | 0.2 | 0.7 | 9.1 |
| Jahmai Mashack (MEM) | 91% | 12.7<br><sub>11,12,16,11,-</sub> | 3.0<br><sub>1,4,3,0,-</sub> |  | 1.6<br><sub>2,2,2,1,-</sub> |  | 1.3<br><sub>0,1,1,2,-</sub> |  | 0.2<br><sub>0,0,1,0,-</sub> |  | 0.6 | 0.3 | 0.7 | 5.9 |
| Lawson Lovering (MEM) | 56% | 6.7<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 3.8 |
| RJ Barrett (TOR) | 99% | 35.8<br><sub>-,33,39,36,33</sub> | 22.8<br><sub>-,17,19,16,9</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 6.5<br><sub>-,4,8,9,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.3<br><sub>-,2,6,4,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>-,2,0,0,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.4 | 2.9 | 33.5 |
| Immanuel Quickley (TOR) | 98% | 34.4<br><sub>32,28,38,29,35</sub> | 21.4<br><sub>17,9,30,18,40</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>5,5,1,1,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 7.5<br><sub>2,6,6,7,6</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 3.0<br><sub>0,1,4,4,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.1 | 2.0 | 32.7 |
| Ja'Kobe Walter (TOR) | 99% | 33.9<br><sub>30,32,34,32,31</sub> | 13.6<br><sub>2,12,16,17,5</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>3,2,8,3,5</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>2,4,3,2,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.2<br><sub>0,3,3,3,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.3 | 0.3 | 1.1 | 20.0 |
| Collin Murray-Boyles (TOR) | 88% | 33.3<br><sub>-,-,28,31,35</sub> | 15.3<br><sub>-,-,17,20,22</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 7.6<br><sub>-,-,7,8,11</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>-,-,6,6,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.6<br><sub>-,-,1,0,1</sub> |  | 1.9 | 1.9 | 2.1 | 25.9 |
| Jamal Shead (TOR) | 99% | 31.9<br><sub>18,20,31,27,33</sub> | 11.9<br><sub>3,3,4,11,8</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>0,3,1,0,5</sub> |  | 7.0<br><sub>0,8,8,5,4</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>1,0,0,1,0</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 1.2 | 0.4 | 2.1 | 21.4 |
| Allen Graves (TOR) | 99% | 29.5<br><sub>15,32,27,30,24</sub> | 8.6<br><sub>7,4,12,4,2</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 6.0<br><sub>2,7,9,6,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.1<br><sub>0,0,1,1,0</sub> |  | 0.9<br><sub>1,0,1,0,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 1.0 | 0.5 | 1.0 | 15.7 |
| Alijah Martin (TOR) | 96% | 19.2<br><sub>16,16,17,15,16</sub> | 7.0<br><sub>3,3,9,6,3</sub> |  | 3.2<br><sub>3,4,3,5,4</sub> |  | 1.2<br><sub>1,0,1,1,0</sub> |  | 0.7<br><sub>1,0,1,1,1</sub> |  | 0.7 | 0.2 | 1.0 | 11.4 |
| Malachi Smith (TOR) | 86% | 15.7<br><sub>15,13,8,6,4</sub> | 4.9<br><sub>8,6,0,0,0</sub> |  | 2.3<br><sub>2,1,1,0,0</sub> |  | 1.6<br><sub>1,0,0,0,0</sub> |  | 0.5<br><sub>2,1,0,0,0</sub> |  | 0.6 | 0.2 | 0.5 | 8.8 |
| Kyle Anderson (TOR) | 48% | 13.5<br><sub>5,2,3,-,-</sub> | 3.8<br><sub>2,0,0,-,-</sub> |  | 2.6<br><sub>1,1,0,-,-</sub> |  | 2.1<br><sub>1,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.6 | 0.5 | 0.6 | 8.5 |
| Nate Bittle (TOR) | 67% | 12.9<br><sub>11,7,-,12,4</sub> | 5.3<br><sub>3,0,-,6,2</sub> |  | 2.6<br><sub>0,3,-,4,3</sub> |  | 0.6<br><sub>1,1,-,1,0</sub> |  | 0.5<br><sub>1,0,-,0,0</sub> |  | 0.4 | 0.8 | 0.5 | 8.5 |
| Kevin McCullar Jr. (TOR) | 11% | 12.2<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.2 | 0.7 | 7.4 |
| Tyreke Key (TOR) | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |

</details>

<details><summary>if Jamison Battle plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cam Spencer (MEM) | 99% | 32.9<br><sub>35,32,27,36,34</sub> | 17.7<br><sub>12,20,25,11,14</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>1,4,5,6,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.2<br><sub>6,11,3,7,7</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>3,3,2,1,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.2 | 2.7 | 28.6 |
| Kris Murray (MEM) | 98% | 29.0<br><sub>26,31,23,31,28</sub> | 6.9<br><sub>4,7,0,8,7</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>5,6,2,6,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>4,2,0,1,6</sub> |  | 0.7<br><sub>0,1,0,2,1</sub> |  | 1.1 | 0.6 | 1.2 | 13.7 |
| Jerami Grant (MEM) | 99% | 26.9<br><sub>25,21,21,20,26</sub> | 13.6<br><sub>18,11,12,9,9</sub> |  | 2.6<br><sub>3,0,1,2,4</sub> |  | 1.8<br><sub>2,3,2,0,2</sub> |  | 1.7<br><sub>4,1,0,1,3</sub> |  | 0.7 | 0.7 | 1.6 | 18.0 |
| Cameron Boozer (MEM) | 98% | 26.2<br><sub>-,-,-,-,20</sub> | 14.4<br><sub>-,-,-,-,11</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 6.8<br><sub>-,-,-,-,6</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>-,-,-,-,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.7 | 0.7 | 2.7 | 25.1 |
| Isaiah Stewart (MEM) | 99% | 22.8<br><sub>20,20,21,22,21</sub> | 11.3<br><sub>15,11,3,14,12</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 5.4<br><sub>8,5,4,5,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 0.9<br><sub>1,0,0,0,0</sub> |  | 0.8<br><sub>2,2,0,0,0</sub> |  | 0.4 | 1.4 | 1.3 | 17.6 |
| Zach Edey (MEM) | 98% | 22.3<br><sub>26,26,19,25,15</sub> | 9.6<br><sub>10,6,9,6,11</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 7.9<br><sub>6,6,6,8,8</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>2,0,0,3,1</sub> |  | 0.1<br><sub>0,0,1,0,0</sub> |  | 0.5 | 1.4 | 1.3 | 18.6 |
| Taylor Hendricks (MEM) | 98% | 20.4<br><sub>14,12,22,11,12</sub> | 8.5<br><sub>6,2,13,2,3</sub> |  | 3.9<br><sub>2,2,3,1,2</sub> |  | 0.9<br><sub>0,0,1,0,1</sub> |  | 0.9<br><sub>1,0,2,0,0</sub> |  | 0.7 | 0.5 | 1.0 | 13.3 |
| Scotty Pippen Jr. (MEM) | 98% | 20.2<br><sub>10,12,18,15,17</sub> | 9.7<br><sub>6,3,12,5,0</sub> |  | 2.7<br><sub>0,4,1,2,3</sub> |  | 3.1<br><sub>1,2,2,0,2</sub> |  | 1.0<br><sub>2,1,1,1,0</sub> |  | 1.1 | 0.3 | 1.9 | 15.6 |
| Javon Small (MEM) | 99% | 19.6<br><sub>14,17,21,12,14</sub> | 9.8<br><sub>13,11,10,4,10</sub> |  | 2.9<br><sub>1,1,3,2,4</sub> |  | 3.8<br><sub>7,6,5,1,1</sub> |  | 1.2<br><sub>1,3,2,0,2</sub> |  | 0.6 | 0.2 | 1.5 | 16.5 |
| Olivier-Maxence Prosper (MEM) | 63% | 16.3<br><sub>-,-,5,-,12</sub> | 7.8<br><sub>-,-,6,-,0</sub> |  | 2.9<br><sub>-,-,0,-,1</sub> |  | 0.8<br><sub>-,-,0,-,1</sub> |  | 0.7<br><sub>-,-,1,-,0</sub> |  | 0.6 | 0.2 | 0.8 | 11.5 |
| Jahmai Mashack (MEM) | 91% | 14.8<br><sub>11,12,16,11,-</sub> | 3.7<br><sub>1,4,3,0,-</sub> |  | 1.9<br><sub>2,2,2,1,-</sub> |  | 1.5<br><sub>0,1,1,2,-</sub> |  | 0.2<br><sub>0,0,1,0,-</sub> |  | 0.7 | 0.3 | 0.9 | 7.1 |
| Lawson Lovering (MEM) | 56% | 8.0<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.6 | 4.6 |
| RJ Barrett (TOR) | 99% | 35.1<br><sub>-,33,39,36,33</sub> | 21.5<br><sub>-,17,19,16,9</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>-,4,8,9,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.3<br><sub>-,2,6,4,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>-,2,0,0,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.4 | 2.8 | 32.1 |
| Immanuel Quickley (TOR) | 98% | 33.6<br><sub>32,28,38,29,35</sub> | 20.5<br><sub>17,9,30,18,40</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>5,5,1,1,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 7.2<br><sub>2,6,6,7,6</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 2.7<br><sub>0,1,4,4,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.1 | 2.0 | 31.5 |
| Ja'Kobe Walter (TOR) | 99% | 32.6<br><sub>30,32,34,32,31</sub> | 12.5<br><sub>2,12,16,17,5</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>3,2,8,3,5</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>2,4,3,2,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.1<br><sub>0,3,3,3,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.3 | 0.3 | 1.1 | 18.6 |
| Collin Murray-Boyles (TOR) | 88% | 31.6<br><sub>-,-,28,31,35</sub> | 14.6<br><sub>-,-,17,20,22</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 7.2<br><sub>-,-,7,8,11</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>-,-,6,6,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.6<br><sub>-,-,1,0,1</sub> |  | 1.8 | 2.0 | 2.0 | 24.7 |
| Jamal Shead (TOR) | 99% | 29.7<br><sub>18,20,31,27,33</sub> | 10.4<br><sub>3,3,4,11,8</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>0,3,1,0,5</sub> |  | 6.7<br><sub>0,8,8,5,4</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>1,0,0,1,0</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 1.1 | 0.3 | 2.0 | 19.2 |
| Allen Graves (TOR) | 99% | 27.3<br><sub>15,32,27,30,24</sub> | 7.8<br><sub>7,4,12,4,2</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 5.6<br><sub>2,7,9,6,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.0<br><sub>0,0,1,1,0</sub> |  | 0.8<br><sub>1,0,1,0,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.9 | 0.4 | 1.0 | 14.5 |
| Jamison Battle (TOR) | 100% | 26.6<br><sub>30,-,-,22,24</sub> | 11.3<br><sub>15,-,-,10,11</sub> | 10.5 · – | 4.3<br><sub>11,-,-,6,3</sub> | 3.5 | 0.9<br><sub>2,-,-,1,0</sub> |  | 1.9<br><sub>2,-,-,2,3</sub> | 1.5 | 0.6 | 0.2 | 0.9 | 16.6 |
| Alijah Martin (TOR) | 96% | 17.0<br><sub>16,16,17,15,16</sub> | 5.9<br><sub>3,3,9,6,3</sub> |  | 2.7<br><sub>3,4,3,5,4</sub> |  | 1.1<br><sub>1,0,1,1,0</sub> |  | 0.6<br><sub>1,0,1,1,1</sub> |  | 0.6 | 0.2 | 1.0 | 9.7 |
| Malachi Smith (TOR) | 86% | 13.3<br><sub>15,13,8,6,4</sub> | 4.2<br><sub>8,6,0,0,0</sub> |  | 1.9<br><sub>2,1,1,0,0</sub> |  | 1.3<br><sub>1,0,0,0,0</sub> |  | 0.4<br><sub>2,1,0,0,0</sub> |  | 0.5 | 0.2 | 0.5 | 7.4 |
| Kevin McCullar Jr. (TOR) | 11% | 9.6<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 5.8 |
| Kyle Anderson (TOR) | 48% | 9.4<br><sub>5,2,3,-,-</sub> | 2.7<br><sub>2,0,0,-,-</sub> |  | 1.8<br><sub>1,1,0,-,-</sub> |  | 1.5<br><sub>1,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.4 | 0.4 | 0.5 | 6.0 |
| Nate Bittle (TOR) | 67% | 9.4<br><sub>11,7,-,12,4</sub> | 3.9<br><sub>3,0,-,6,2</sub> |  | 1.9<br><sub>0,3,-,4,3</sub> |  | 0.5<br><sub>1,1,-,1,0</sub> |  | 0.3<br><sub>1,0,-,0,0</sub> |  | 0.3 | 0.6 | 0.4 | 6.3 |
| Tyreke Key (TOR) | 30% | 8.7<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |

</details>

<details><summary>if Cedric Coward plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cam Spencer (MEM) | 99% | 31.8<br><sub>35,32,27,36,34</sub> | 16.2<br><sub>12,20,25,11,14</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>1,4,5,6,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 6.6<br><sub>6,11,3,7,7</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>3,3,2,1,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.2 | 2.5 | 26.4 |
| Cedric Coward (MEM) | 100% | 31.7<br><sub>36,33,24,36,31</sub> | 19.6<br><sub>44,27,11,31,18</sub> | 19.5 · – | 7.5<br><sub>6,10,5,6,9</sub> | 7.5 | 3.4<br><sub>6,4,0,3,6</sub> | 3.5 | 2.4<br><sub>4,2,1,7,4</sub> | 2.5 | 1.0 | 0.6 | 3.0 | 30.5 |
| Kris Murray (MEM) | 98% | 26.1<br><sub>26,31,23,31,28</sub> | 6.0<br><sub>4,7,0,8,7</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>5,6,2,6,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>4,2,0,1,6</sub> |  | 0.6<br><sub>0,1,0,2,1</sub> |  | 1.0 | 0.5 | 0.9 | 11.8 |
| Cameron Boozer (MEM) | 98% | 24.2<br><sub>-,-,-,-,20</sub> | 12.8<br><sub>-,-,-,-,11</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 6.3<br><sub>-,-,-,-,6</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>-,-,-,-,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.1<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.6 | 0.7 | 2.6 | 22.6 |
| Jerami Grant (MEM) | 99% | 23.0<br><sub>25,21,21,20,26</sub> | 11.3<br><sub>18,11,12,9,9</sub> |  | 2.2<br><sub>3,0,1,2,4</sub> |  | 1.4<br><sub>2,3,2,0,2</sub> |  | 1.4<br><sub>4,1,0,1,3</sub> |  | 0.6 | 0.6 | 1.1 | 14.8 |
| Zach Edey (MEM) | 98% | 19.6<br><sub>26,26,19,25,15</sub> | 8.3<br><sub>10,6,9,6,11</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 6.9<br><sub>6,6,6,8,8</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 0.9<br><sub>2,0,0,3,1</sub> |  | 0.0<br><sub>0,0,1,0,0</sub> |  | 0.4 | 1.3 | 1.1 | 16.1 |
| Isaiah Stewart (MEM) | 99% | 19.3<br><sub>20,20,21,22,21</sub> | 9.3<br><sub>15,11,3,14,12</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>8,5,4,5,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 0.7<br><sub>1,0,0,0,0</sub> |  | 0.6<br><sub>2,2,0,0,0</sub> |  | 0.3 | 1.2 | 1.1 | 14.5 |
| Scotty Pippen Jr. (MEM) | 98% | 17.1<br><sub>10,12,18,15,17</sub> | 8.1<br><sub>6,3,12,5,0</sub> |  | 2.3<br><sub>0,4,1,2,3</sub> |  | 2.4<br><sub>1,2,2,0,2</sub> |  | 0.8<br><sub>2,1,1,1,0</sub> |  | 0.9 | 0.3 | 1.6 | 12.8 |
| Javon Small (MEM) | 99% | 17.0<br><sub>14,17,21,12,14</sub> | 8.5<br><sub>13,11,10,4,10</sub> |  | 2.5<br><sub>1,1,3,2,4</sub> |  | 3.2<br><sub>7,6,5,1,1</sub> |  | 1.0<br><sub>1,3,2,0,2</sub> |  | 0.6 | 0.2 | 1.4 | 14.2 |
| Taylor Hendricks (MEM) | 98% | 15.9<br><sub>14,12,22,11,12</sub> | 6.6<br><sub>6,2,13,2,3</sub> |  | 3.0<br><sub>2,2,3,1,2</sub> |  | 0.6<br><sub>0,0,1,0,1</sub> |  | 0.7<br><sub>1,0,2,0,0</sub> |  | 0.5 | 0.4 | 0.8 | 10.2 |
| Olivier-Maxence Prosper (MEM) | 63% | 12.3<br><sub>-,-,5,-,12</sub> | 5.7<br><sub>-,-,6,-,0</sub> |  | 2.1<br><sub>-,-,0,-,1</sub> |  | 0.6<br><sub>-,-,0,-,1</sub> |  | 0.5<br><sub>-,-,1,-,0</sub> |  | 0.4 | 0.2 | 0.6 | 8.4 |
| Jahmai Mashack (MEM) | 91% | 11.4<br><sub>11,12,16,11,-</sub> | 2.6<br><sub>1,4,3,0,-</sub> |  | 1.4<br><sub>2,2,2,1,-</sub> |  | 1.1<br><sub>0,1,1,2,-</sub> |  | 0.1<br><sub>0,0,1,0,-</sub> |  | 0.5 | 0.2 | 0.7 | 5.1 |
| Lawson Lovering (MEM) | 56% | 6.1<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 3.5 |
| RJ Barrett (TOR) | 99% | 35.7<br><sub>-,33,39,36,33</sub> | 22.7<br><sub>-,17,19,16,9</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 6.4<br><sub>-,4,8,9,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.2<br><sub>-,2,6,4,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>-,2,0,0,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.4 | 2.9 | 33.4 |
| Immanuel Quickley (TOR) | 98% | 34.2<br><sub>32,28,38,29,35</sub> | 21.4<br><sub>17,9,30,18,40</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>5,5,1,1,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 7.4<br><sub>2,6,6,7,6</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 2.9<br><sub>0,1,4,4,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.1 | 2.0 | 32.7 |
| Ja'Kobe Walter (TOR) | 99% | 33.9<br><sub>30,32,34,32,31</sub> | 13.6<br><sub>2,12,16,17,5</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>3,2,8,3,5</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>2,4,3,2,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.2<br><sub>0,3,3,3,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.3 | 0.3 | 1.1 | 19.9 |
| Collin Murray-Boyles (TOR) | 88% | 33.3<br><sub>-,-,28,31,35</sub> | 15.4<br><sub>-,-,17,20,22</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 7.6<br><sub>-,-,7,8,11</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>-,-,6,6,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.7<br><sub>-,-,1,0,1</sub> |  | 1.9 | 1.9 | 2.1 | 25.9 |
| Jamal Shead (TOR) | 99% | 31.8<br><sub>18,20,31,27,33</sub> | 11.8<br><sub>3,3,4,11,8</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>0,3,1,0,5</sub> |  | 7.0<br><sub>0,8,8,5,4</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>1,0,0,1,0</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 1.2 | 0.4 | 2.1 | 21.2 |
| Allen Graves (TOR) | 99% | 29.6<br><sub>15,32,27,30,24</sub> | 8.7<br><sub>7,4,12,4,2</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 6.0<br><sub>2,7,9,6,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.1<br><sub>0,0,1,1,0</sub> |  | 0.9<br><sub>1,0,1,0,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 1.0 | 0.5 | 1.0 | 15.8 |
| Alijah Martin (TOR) | 96% | 19.2<br><sub>16,16,17,15,16</sub> | 7.0<br><sub>3,3,9,6,3</sub> |  | 3.1<br><sub>3,4,3,5,4</sub> |  | 1.2<br><sub>1,0,1,1,0</sub> |  | 0.7<br><sub>1,0,1,1,1</sub> |  | 0.7 | 0.2 | 1.0 | 11.3 |
| Malachi Smith (TOR) | 86% | 15.7<br><sub>15,13,8,6,4</sub> | 4.9<br><sub>8,6,0,0,0</sub> |  | 2.3<br><sub>2,1,1,0,0</sub> |  | 1.6<br><sub>1,0,0,0,0</sub> |  | 0.5<br><sub>2,1,0,0,0</sub> |  | 0.6 | 0.2 | 0.6 | 8.8 |
| Kyle Anderson (TOR) | 48% | 13.5<br><sub>5,2,3,-,-</sub> | 3.8<br><sub>2,0,0,-,-</sub> |  | 2.6<br><sub>1,1,0,-,-</sub> |  | 2.1<br><sub>1,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.6 | 0.5 | 0.6 | 8.6 |
| Nate Bittle (TOR) | 67% | 12.9<br><sub>11,7,-,12,4</sub> | 5.4<br><sub>3,0,-,6,2</sub> |  | 2.5<br><sub>0,3,-,4,3</sub> |  | 0.7<br><sub>1,1,-,1,0</sub> |  | 0.5<br><sub>1,0,-,0,0</sub> |  | 0.4 | 0.8 | 0.6 | 8.5 |
| Kevin McCullar Jr. (TOR) | 11% | 12.4<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.2 | 0.7 | 7.7 |
| Tyreke Key (TOR) | 30% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |

</details>


### MIN @ MIL
Out: Tyler Herro (MIL), Jaime Jaquez Jr. (MIL), Caris LeVert (MIL), Myles Turner (MIL), Joan Beringer (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN), Terrence Shannon Jr. (MIN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.7–108.3 | MIN 75% | 1.34 / 3.96 | MIL +9.5 | 225.5 | MIL +11.5 covers 56%; o226.5 48% |
| Expected (weighted by chance each plays) | 118.8–109.0 | MIN 75% | 1.33 / 4.07 | MIL +9.5 | 227.5 | MIL +11.5 covers 55%; o226.5 52% |
| if Bones Hyland plays | 119.5–109.6 | MIN 76% | 1.32 / 4.12 | MIL +9.5 | 228.5 | MIL +11.5 covers 55%; o226.5 55% |
| if Nate Ament plays | 117.7–108.7 | MIN 74% | 1.35 / 3.82 | MIL +8.5 | 226.5 | MIL +11.5 covers 57%; o226.5 49% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bones Hyland (MIN) | Questionable | 55% | 22.1 | 14.7 | 2.6 | 4.1 | 2.8 | 0.9 | 0.3 | 1.5 | 21.4 | full tables below |
| Nate Ament (MIL) | Questionable | 55% | 21.6 | 7.5 | 3.3 | 1.0 | 0.7 | 0.6 | 0.3 | 1.2 | 11.8 | full tables below |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels | 91% | 36.1<br><sub>30,39,39,39,32</sub> | 19.6<br><sub>11,21,15,24,13</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 6.9<br><sub>4,13,5,8,4</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 4.1<br><sub>4,7,4,4,0</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.4 | 1.0 | 2.1 | 30.6 |
| Ayo Dosunmu | 99% | 35.8<br><sub>36,36,42,39,24</sub> | 20.9<br><sub>23,18,28,16,7</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>2,4,10,4,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.5<br><sub>8,2,3,4,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>4,2,1,2,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.4 | 0.4 | 2.2 | 29.8 |
| LaMelo Ball | 99% | 34.6<br><sub>-,30,39,32,35</sub> | 26.2<br><sub>-,29,22,28,39</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>-,4,5,3,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 8.1<br><sub>-,7,17,8,7</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>-,7,5,2,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.5 | 0.3 | 3.2 | 39.6 |
| Jonathan Kuminga | 98% | 34.0<br><sub>35,29,34,37,29</sub> | 17.2<br><sub>25,7,18,20,7</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>6,3,5,7,6</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>2,1,2,1,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>5,1,3,3,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.6 | 2.0 | 26.2 |
| Rudy Gobert | 93% | 33.6<br><sub>35,36,18,40,36</sub> | 11.5<br><sub>12,9,5,13,13</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 11.8<br><sub>9,12,5,10,14</sub> | 11.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>6,2,3,1,6</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.2 | 1.3 | 25.9 |
| Trey Lyles | 99% | 24.7<br><sub>29,18,26,17,22</sub> | 9.0<br><sub>2,11,21,2,7</sub> |  | 5.9<br><sub>6,4,7,4,5</sub> |  | 1.6<br><sub>0,0,2,4,1</sub> |  | 1.4<br><sub>0,2,4,0,1</sub> |  | 0.7 | 0.4 | 0.8 | 16.5 |
| Jaylen Clark | 88% | 19.6<br><sub>-,-,17,11,17</sub> | 6.3<br><sub>-,-,5,5,4</sub> |  | 2.7<br><sub>-,-,0,4,0</sub> |  | 1.2<br><sub>-,-,3,0,1</sub> |  | 0.8<br><sub>-,-,1,0,0</sub> |  | 1.1 | 0.2 | 0.5 | 10.2 |
| Zyon Pullin | 91% | 18.0<br><sub>25,15,18,3,19</sub> | 7.1<br><sub>25,4,2,0,7</sub> |  | 2.2<br><sub>1,1,2,0,1</sub> |  | 2.8<br><sub>4,3,2,1,4</sub> |  | 0.2<br><sub>1,0,0,0,0</sub> |  | 0.7 | 0.2 | 0.8 | 12.1 |
| Cody Williams | 38% | 8.4<br><sub>2,-,-,-,-</sub> | 0.9<br><sub>0,-,-,-,-</sub> |  | 1.0<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 2.1 |
| Johni Broome | 72% | 7.7<br><sub>13,4,5,3,2</sub> | 2.6<br><sub>5,0,2,0,0</sub> |  | 2.1<br><sub>3,0,3,1,1</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.4 | 5.2 |
| Rocco Zikarsky | 23% | 7.4<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.6 | 0.4 | 5.3 |
| Isaiah Evans | 35% | 6.8<br><sub>2,-,-,-,-</sub> | 6.9<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 8.7 |

</details>

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brayden Burries | 99% | 32.7<br><sub>25,27,38,33,33</sub> | 16.3<br><sub>21,18,16,4,18</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 6.5<br><sub>6,3,8,6,5</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 4.2<br><sub>4,6,4,4,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>3,1,1,0,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.4 | 0.2 | 2.1 | 27.1 |
| Ryan Rollins | 99% | 31.8<br><sub>32,23,33,29,33</sub> | 17.4<br><sub>24,16,19,24,20</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>3,3,5,7,3</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 5.7<br><sub>4,4,7,5,6</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>1,1,3,4,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.6 | 0.4 | 3.3 | 27.9 |
| Kyle Kuzma | 99% | 30.7<br><sub>-,-,34,26,-</sub> | 15.1<br><sub>-,-,17,7,-</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 5.2<br><sub>-,-,5,4,-</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>-,-,5,4,-</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.6<br><sub>-,-,1,1,-</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.7 | 0.6 | 2.2 | 23.4 |
| Kel'el Ware | 99% | 29.9<br><sub>32,28,36,32,25</sub> | 14.2<br><sub>12,7,27,20,12</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 9.0<br><sub>8,9,8,6,10</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>3,3,1,2,2</sub> |  | 1.1<br><sub>2,0,1,2,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 1.4 | 1.8 | 25.3 |
| Pete Nance | 98% | 27.2<br><sub>26,30,16,20,30</sub> | 7.5<br><sub>3,7,2,4,5</sub> |  | 3.8<br><sub>1,5,2,1,3</sub> |  | 1.9<br><sub>2,0,1,1,2</sub> |  | 1.0<br><sub>1,2,0,0,0</sub> |  | 0.6 | 0.5 | 1.0 | 13.2 |
| AJ Green | 96% | 26.2<br><sub>22,16,21,19,31</sub> | 9.6<br><sub>10,8,6,1,15</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>2,5,1,4,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>1,1,3,1,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>2,2,2,0,5</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.6 | 0.1 | 1.0 | 14.3 |
| Ousmane Dieng | 91% | 25.3<br><sub>16,27,18,24,27</sub> | 9.4<br><sub>4,12,2,9,12</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>2,5,1,7,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 4.0<br><sub>4,4,2,7,6</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.0<br><sub>0,2,0,1,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.7 | 0.5 | 1.9 | 17.5 |
| Gary Trent Jr. | 67% | 22.3<br><sub>-,12,25,28,19</sub> | 10.4<br><sub>-,12,16,26,9</sub> |  | 1.4<br><sub>-,0,1,1,1</sub> |  | 1.1<br><sub>-,2,2,0,1</sub> |  | 1.7<br><sub>-,3,3,6,1</sub> |  | 0.8 | 0.1 | 0.9 | 12.9 |
| Kasparas Jakucionis | 66% | 17.7<br><sub>-,-,19,14,-</sub> | 7.8<br><sub>-,-,8,1,-</sub> |  | 2.6<br><sub>-,-,3,4,-</sub> |  | 2.7<br><sub>-,-,1,1,-</sub> |  | 0.8<br><sub>-,-,0,0,-</sub> |  | 0.6 | 0.1 | 1.4 | 13.0 |
| Jericho Sims | 58% | 16.6<br><sub>3,21,-,-,20</sub> | 3.3<br><sub>0,4,-,-,6</sub> |  | 4.4<br><sub>0,7,-,-,8</sub> |  | 1.3<br><sub>0,3,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.4 | 0.3 | 0.9 | 9.1 |
| Cormac Ryan | 67% | 12.6<br><sub>-,7,-,14,1</sub> | 5.2<br><sub>-,7,-,5,0</sub> |  | 1.5<br><sub>-,0,-,2,0</sub> |  | 0.9<br><sub>-,0,-,1,0</sub> |  | 0.7<br><sub>-,2,-,1,0</sub> |  | 0.5 | 0.1 | 0.7 | 7.6 |
| Kam Jones | 52% | 10.0<br><sub>-,-,-,-,1</sub> | 2.7<br><sub>-,-,-,-,2</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 1.8<br><sub>-,-,-,-,1</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 5.5 |
| Bogoljub Markovic | 48% | 8.8<br><sub>-,-,-,-,1</sub> | 12.6<br><sub>-,-,-,-,0</sub> |  | 2.3<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.3 | 0.4 | 15.3 |

</details>

<details><summary>if Bones Hyland plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brayden Burries (MIL) | 99% | 32.7<br><sub>25,27,38,33,33</sub> | 16.4<br><sub>21,18,16,4,18</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 6.5<br><sub>6,3,8,6,5</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 4.3<br><sub>4,6,4,4,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>3,1,1,0,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.4 | 0.2 | 2.1 | 27.1 |
| Ryan Rollins (MIL) | 99% | 31.8<br><sub>32,23,33,29,33</sub> | 17.5<br><sub>24,16,19,24,20</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>3,3,5,7,3</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 5.7<br><sub>4,4,7,5,6</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>1,1,3,4,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.5 | 0.4 | 3.3 | 28.0 |
| Kyle Kuzma (MIL) | 99% | 30.7<br><sub>-,-,34,26,-</sub> | 15.2<br><sub>-,-,17,7,-</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 5.2<br><sub>-,-,5,4,-</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>-,-,5,4,-</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.6<br><sub>-,-,1,1,-</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.7 | 0.6 | 2.2 | 23.4 |
| Kel'el Ware (MIL) | 99% | 29.8<br><sub>32,28,36,32,25</sub> | 14.2<br><sub>12,7,27,20,12</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 9.0<br><sub>8,9,8,6,10</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>3,3,1,2,2</sub> |  | 1.1<br><sub>2,0,1,2,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 1.4 | 1.8 | 25.3 |
| Pete Nance (MIL) | 98% | 27.2<br><sub>26,30,16,20,30</sub> | 7.5<br><sub>3,7,2,4,5</sub> |  | 3.8<br><sub>1,5,2,1,3</sub> |  | 1.8<br><sub>2,0,1,1,2</sub> |  | 1.0<br><sub>1,2,0,0,0</sub> |  | 0.6 | 0.5 | 1.0 | 13.2 |
| AJ Green (MIL) | 96% | 26.3<br><sub>22,16,21,19,31</sub> | 9.7<br><sub>10,8,6,1,15</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>2,5,1,4,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>1,1,3,1,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>2,2,2,0,5</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.6 | 0.1 | 1.0 | 14.3 |
| Ousmane Dieng (MIL) | 91% | 25.3<br><sub>16,27,18,24,27</sub> | 9.5<br><sub>4,12,2,9,12</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>2,5,1,7,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 4.0<br><sub>4,4,2,7,6</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.0<br><sub>0,2,0,1,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.7 | 0.4 | 1.9 | 17.5 |
| Gary Trent Jr. (MIL) | 67% | 22.3<br><sub>-,12,25,28,19</sub> | 10.4<br><sub>-,12,16,26,9</sub> |  | 1.4<br><sub>-,0,1,1,1</sub> |  | 1.1<br><sub>-,2,2,0,1</sub> |  | 1.7<br><sub>-,3,3,6,1</sub> |  | 0.8 | 0.1 | 0.8 | 12.9 |
| Kasparas Jakucionis (MIL) | 66% | 17.7<br><sub>-,-,19,14,-</sub> | 7.8<br><sub>-,-,8,1,-</sub> |  | 2.6<br><sub>-,-,3,4,-</sub> |  | 2.7<br><sub>-,-,1,1,-</sub> |  | 0.8<br><sub>-,-,0,0,-</sub> |  | 0.6 | 0.1 | 1.4 | 13.1 |
| Jericho Sims (MIL) | 58% | 16.6<br><sub>3,21,-,-,20</sub> | 3.3<br><sub>0,4,-,-,6</sub> |  | 4.5<br><sub>0,7,-,-,8</sub> |  | 1.3<br><sub>0,3,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.4 | 0.3 | 0.9 | 9.1 |
| Cormac Ryan (MIL) | 67% | 12.6<br><sub>-,7,-,14,1</sub> | 5.2<br><sub>-,7,-,5,0</sub> |  | 1.5<br><sub>-,0,-,2,0</sub> |  | 0.9<br><sub>-,0,-,1,0</sub> |  | 0.7<br><sub>-,2,-,1,0</sub> |  | 0.5 | 0.1 | 0.7 | 7.7 |
| Kam Jones (MIL) | 52% | 9.9<br><sub>-,-,-,-,1</sub> | 2.7<br><sub>-,-,-,-,2</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 1.8<br><sub>-,-,-,-,1</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 5.6 |
| Bogoljub Markovic (MIL) | 48% | 8.8<br><sub>-,-,-,-,1</sub> | 12.5<br><sub>-,-,-,-,0</sub> |  | 2.2<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.3 | 0.4 | 15.2 |
| Jaden McDaniels (MIN) | 91% | 34.3<br><sub>30,39,39,39,32</sub> | 17.7<br><sub>11,21,15,24,13</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 6.6<br><sub>4,13,5,8,4</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 3.8<br><sub>4,7,4,4,0</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.4 | 0.9 | 2.0 | 28.0 |
| Ayo Dosunmu (MIN) | 99% | 33.8<br><sub>36,36,42,39,24</sub> | 18.3<br><sub>23,18,28,16,7</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>2,4,10,4,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 3.9<br><sub>8,2,3,4,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>4,2,1,2,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.3 | 0.4 | 1.9 | 26.5 |
| LaMelo Ball (MIN) | 99% | 32.6<br><sub>-,30,39,32,35</sub> | 23.2<br><sub>-,29,22,28,39</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>-,4,5,3,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 7.2<br><sub>-,7,17,8,7</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 4.1<br><sub>-,7,5,2,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.3 | 0.3 | 2.9 | 35.4 |
| Jonathan Kuminga (MIN) | 98% | 32.3<br><sub>35,29,34,37,29</sub> | 15.7<br><sub>25,7,18,20,7</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>6,3,5,7,6</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>2,1,2,1,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>5,1,3,3,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.6 | 1.8 | 24.1 |
| Rudy Gobert (MIN) | 93% | 32.0<br><sub>35,36,18,40,36</sub> | 10.7<br><sub>12,9,5,13,13</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 11.0<br><sub>9,12,5,10,14</sub> | 11.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>6,2,3,1,6</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.2 | 1.2 | 24.3 |
| Bones Hyland (MIN) | 100% | 22.1<br><sub>34,25,-,19,-</sub> | 14.7<br><sub>28,20,-,8,-</sub> |  | 2.6<br><sub>5,8,-,0,-</sub> |  | 4.1<br><sub>6,5,-,7,-</sub> |  | 2.8<br><sub>7,4,-,1,-</sub> |  | 0.9 | 0.3 | 1.5 | 21.4 |
| Trey Lyles (MIN) | 99% | 22.1<br><sub>29,18,26,17,22</sub> | 7.7<br><sub>2,11,21,2,7</sub> |  | 5.3<br><sub>6,4,7,4,5</sub> |  | 1.4<br><sub>0,0,2,4,1</sub> |  | 1.2<br><sub>0,2,4,0,1</sub> |  | 0.6 | 0.4 | 0.7 | 14.3 |
| Jaylen Clark (MIN) | 88% | 16.4<br><sub>-,-,17,11,17</sub> | 5.3<br><sub>-,-,5,5,4</sub> |  | 2.2<br><sub>-,-,0,4,0</sub> |  | 1.1<br><sub>-,-,3,0,1</sub> |  | 0.6<br><sub>-,-,1,0,0</sub> |  | 0.9 | 0.2 | 0.4 | 8.6 |
| Zyon Pullin (MIN) | 91% | 15.2<br><sub>25,15,18,3,19</sub> | 6.1<br><sub>25,4,2,0,7</sub> |  | 1.9<br><sub>1,1,2,0,1</sub> |  | 2.3<br><sub>4,3,2,1,4</sub> |  | 0.2<br><sub>1,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.7 | 10.3 |
| Cody Williams (MIN) | 38% | 6.8<br><sub>2,-,-,-,-</sub> | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 1.7 |
| Johni Broome (MIN) | 72% | 6.3<br><sub>13,4,5,3,2</sub> | 2.5<br><sub>5,0,2,0,0</sub> |  | 1.7<br><sub>3,0,3,1,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.3 | 4.5 |
| Rocco Zikarsky (MIN) | 23% | 6.2<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.5 | 0.3 | 4.5 |
| Isaiah Evans (MIN) | 35% | 5.8<br><sub>2,-,-,-,-</sub> | 5.9<br><sub>0,-,-,-,-</sub> |  | 1.2<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 7.5 |

</details>

<details><summary>if Nate Ament plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brayden Burries (MIL) | 99% | 31.2<br><sub>25,27,38,33,33</sub> | 15.4<br><sub>21,18,16,4,18</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 6.2<br><sub>6,3,8,6,5</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 4.0<br><sub>4,6,4,4,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>3,1,1,0,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.2 | 1.9 | 25.6 |
| Ryan Rollins (MIL) | 99% | 31.0<br><sub>32,23,33,29,33</sub> | 17.1<br><sub>24,16,19,24,20</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>3,3,5,7,3</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 5.6<br><sub>4,4,7,5,6</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>1,1,3,4,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.5 | 0.4 | 3.1 | 27.3 |
| Kyle Kuzma (MIL) | 99% | 29.5<br><sub>-,-,34,26,-</sub> | 14.1<br><sub>-,-,17,7,-</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 4.8<br><sub>-,-,5,4,-</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>-,-,5,4,-</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.6<br><sub>-,-,1,1,-</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.7 | 0.5 | 2.0 | 21.8 |
| Kel'el Ware (MIL) | 99% | 28.8<br><sub>32,28,36,32,25</sub> | 13.9<br><sub>12,7,27,20,12</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 8.8<br><sub>8,9,8,6,10</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>3,3,1,2,2</sub> |  | 1.1<br><sub>2,0,1,2,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 1.4 | 1.6 | 24.7 |
| Pete Nance (MIL) | 98% | 25.7<br><sub>26,30,16,20,30</sub> | 6.9<br><sub>3,7,2,4,5</sub> |  | 3.6<br><sub>1,5,2,1,3</sub> |  | 1.7<br><sub>2,0,1,1,2</sub> |  | 0.9<br><sub>1,2,0,0,0</sub> |  | 0.5 | 0.5 | 0.9 | 12.3 |
| AJ Green (MIL) | 96% | 24.2<br><sub>22,16,21,19,31</sub> | 8.8<br><sub>10,8,6,1,15</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>2,5,1,4,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.7<br><sub>1,1,3,1,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>2,2,2,0,5</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.5 | 0.1 | 0.9 | 13.1 |
| Ousmane Dieng (MIL) | 91% | 23.2<br><sub>16,27,18,24,27</sub> | 8.8<br><sub>4,12,2,9,12</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>2,5,1,7,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>4,4,2,7,6</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 0.9<br><sub>0,2,0,1,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.7 | 0.4 | 1.8 | 16.1 |
| Nate Ament (MIL) | 100% | 21.6<br><sub>32,-,-,-,19</sub> | 7.5<br><sub>19,-,-,-,4</sub> |  | 3.3<br><sub>4,-,-,-,1</sub> |  | 1.0<br><sub>0,-,-,-,4</sub> |  | 0.7<br><sub>3,-,-,-,0</sub> |  | 0.6 | 0.3 | 1.2 | 11.8 |
| Gary Trent Jr. (MIL) | 67% | 20.3<br><sub>-,12,25,28,19</sub> | 9.4<br><sub>-,12,16,26,9</sub> |  | 1.4<br><sub>-,0,1,1,1</sub> |  | 1.0<br><sub>-,2,2,0,1</sub> |  | 1.5<br><sub>-,3,3,6,1</sub> |  | 0.7 | 0.1 | 0.8 | 11.8 |
| Kasparas Jakucionis (MIL) | 66% | 15.5<br><sub>-,-,19,14,-</sub> | 6.9<br><sub>-,-,8,1,-</sub> |  | 2.4<br><sub>-,-,3,4,-</sub> |  | 2.4<br><sub>-,-,1,1,-</sub> |  | 0.7<br><sub>-,-,0,0,-</sub> |  | 0.5 | 0.1 | 1.3 | 11.7 |
| Jericho Sims (MIL) | 58% | 14.9<br><sub>3,21,-,-,20</sub> | 3.1<br><sub>0,4,-,-,6</sub> |  | 4.0<br><sub>0,7,-,-,8</sub> |  | 1.2<br><sub>0,3,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.2 | 0.8 | 8.4 |
| Cormac Ryan (MIL) | 67% | 11.5<br><sub>-,7,-,14,1</sub> | 5.0<br><sub>-,7,-,5,0</sub> |  | 1.4<br><sub>-,0,-,2,0</sub> |  | 0.9<br><sub>-,0,-,1,0</sub> |  | 0.6<br><sub>-,2,-,1,0</sub> |  | 0.5 | 0.1 | 0.7 | 7.3 |
| Kam Jones (MIL) | 52% | 8.3<br><sub>-,-,-,-,1</sub> | 2.4<br><sub>-,-,-,-,2</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 1.5<br><sub>-,-,-,-,1</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.6 | 4.9 |
| Bogoljub Markovic (MIL) | 48% | 6.6<br><sub>-,-,-,-,1</sub> | 9.7<br><sub>-,-,-,-,0</sub> |  | 1.8<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 11.8 |
| Jaden McDaniels (MIN) | 91% | 36.1<br><sub>30,39,39,39,32</sub> | 19.5<br><sub>11,21,15,24,13</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 6.9<br><sub>4,13,5,8,4</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 4.1<br><sub>4,7,4,4,0</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.5 | 1.0 | 2.1 | 30.5 |
| Ayo Dosunmu (MIN) | 99% | 35.7<br><sub>36,36,42,39,24</sub> | 20.7<br><sub>23,18,28,16,7</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>2,4,10,4,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.5<br><sub>8,2,3,4,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>4,2,1,2,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.4 | 0.4 | 2.2 | 29.6 |
| LaMelo Ball (MIN) | 99% | 34.6<br><sub>-,30,39,32,35</sub> | 26.3<br><sub>-,29,22,28,39</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>-,4,5,3,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 8.2<br><sub>-,7,17,8,7</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>-,7,5,2,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.5 | 0.3 | 3.2 | 39.7 |
| Jonathan Kuminga (MIN) | 98% | 34.0<br><sub>35,29,34,37,29</sub> | 17.3<br><sub>25,7,18,20,7</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>6,3,5,7,6</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>2,1,2,1,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>5,1,3,3,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.6 | 2.0 | 26.2 |
| Rudy Gobert (MIN) | 93% | 33.5<br><sub>35,36,18,40,36</sub> | 11.4<br><sub>12,9,5,13,13</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 11.7<br><sub>9,12,5,10,14</sub> | 11.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>6,2,3,1,6</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.2 | 1.2 | 25.8 |
| Trey Lyles (MIN) | 99% | 24.8<br><sub>29,18,26,17,22</sub> | 9.1<br><sub>2,11,21,2,7</sub> |  | 5.9<br><sub>6,4,7,4,5</sub> |  | 1.6<br><sub>0,0,2,4,1</sub> |  | 1.5<br><sub>0,2,4,0,1</sub> |  | 0.7 | 0.4 | 0.8 | 16.5 |
| Jaylen Clark (MIN) | 88% | 19.6<br><sub>-,-,17,11,17</sub> | 6.3<br><sub>-,-,5,5,4</sub> |  | 2.6<br><sub>-,-,0,4,0</sub> |  | 1.2<br><sub>-,-,3,0,1</sub> |  | 0.8<br><sub>-,-,1,0,0</sub> |  | 1.1 | 0.2 | 0.5 | 10.1 |
| Zyon Pullin (MIN) | 91% | 18.0<br><sub>25,15,18,3,19</sub> | 7.2<br><sub>25,4,2,0,7</sub> |  | 2.2<br><sub>1,1,2,0,1</sub> |  | 2.8<br><sub>4,3,2,1,4</sub> |  | 0.2<br><sub>1,0,0,0,0</sub> |  | 0.7 | 0.2 | 0.8 | 12.2 |
| Cody Williams (MIN) | 38% | 8.5<br><sub>2,-,-,-,-</sub> | 0.9<br><sub>0,-,-,-,-</sub> |  | 1.1<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 2.2 |
| Johni Broome (MIN) | 72% | 7.7<br><sub>13,4,5,3,2</sub> | 2.6<br><sub>5,0,2,0,0</sub> |  | 2.1<br><sub>3,0,3,1,1</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.4 | 5.1 |
| Rocco Zikarsky (MIN) | 23% | 7.4<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.6 | 0.4 | 5.2 |
| Isaiah Evans (MIN) | 35% | 6.7<br><sub>2,-,-,-,-</sub> | 6.8<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 8.6 |

</details>


### OKC @ NOP
Out: Bennedict Mathurin (NOP), Karlo Matkovic (NOP), Jaron Pierre Jr. (NOP), Zion Williamson (NOP), Alex Caruso (OKC), Chet Holmgren (OKC), Ajay Mitchell (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Jaylin Williams (OKC)

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 35.6<br><sub>36,30,35,38,36</sub> | 34.8<br><sub>32,27,20,34,31</sub> | 32.5 · –<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>1,5,2,6,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 6.7<br><sub>4,5,4,6,4</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>0,2,2,0,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.3 | 0.9 | 2.8 | 45.8 |
| Jared McCain | 99% | 31.6<br><sub>30,29,31,30,31</sub> | 19.4<br><sub>17,16,23,25,15</sub> | 16.5 · –<br><sub>o 54% · u 46%</sub> | 3.3<br><sub>2,1,1,2,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.2<br><sub>3,1,5,1,2</sub> |  | 2.9<br><sub>4,2,4,5,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.2 | 1.6 | 24.9 |
| Isaiah Hartenstein | 80% | 30.3<br><sub>-,-,30,30,34</sub> | 10.8<br><sub>-,-,11,10,19</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 12.4<br><sub>-,-,5,16,12</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>-,-,4,3,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 0.1<br><sub>-,-,1,0,2</sub> |  | 1.1 | 1.0 | 1.9 | 26.9 |
| Kenrich Williams | 99% | 28.5<br><sub>25,29,30,28,26</sub> | 11.8<br><sub>6,6,12,14,14</sub> |  | 5.0<br><sub>6,3,4,2,2</sub> |  | 2.2<br><sub>2,3,3,2,0</sub> |  | 1.8<br><sub>1,0,1,2,2</sub> |  | 1.0 | 0.3 | 1.0 | 19.1 |
| Aday Mara | 88% | 28.3<br><sub>33,31,26,25,30</sub> | 13.2<br><sub>17,21,6,12,16</sub> |  | 9.4<br><sub>12,8,4,7,7</sub> |  | 2.4<br><sub>4,2,1,2,6</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 2.1 | 1.8 | 25.0 |
| Bennett Stirtz | 99% | 27.4<br><sub>24,24,26,29,25</sub> | 11.3<br><sub>11,6,7,13,5</sub> |  | 2.8<br><sub>3,3,3,2,2</sub> |  | 2.4<br><sub>1,4,0,5,3</sub> |  | 2.1<br><sub>3,2,1,3,1</sub> |  | 0.9 | 0.3 | 0.8 | 16.4 |
| Nique Clifford | 91% | 19.9<br><sub>3,23,8,24,20</sub> | 6.6<br><sub>0,11,0,9,12</sub> |  | 3.1<br><sub>0,7,2,3,1</sub> |  | 1.4<br><sub>0,1,0,0,2</sub> |  | 0.6<br><sub>0,1,0,1,2</sub> |  | 0.7 | 0.2 | 0.8 | 11.2 |
| Nikola Topic | 91% | 18.1<br><sub>9,14,22,18,17</sub> | 6.3<br><sub>4,6,15,3,5</sub> |  | 2.2<br><sub>1,3,2,2,2</sub> |  | 3.1<br><sub>0,2,1,3,3</sub> |  | 0.4<br><sub>0,0,1,0,1</sub> |  | 0.7 | 0.1 | 1.7 | 11.5 |
| Josh Dix | 72% | 16.7<br><sub>-,3,-,14,16</sub> | 3.6<br><sub>-,0,-,0,0</sub> |  | 2.1<br><sub>-,0,-,1,5</sub> |  | 1.1<br><sub>-,0,-,0,2</sub> |  | 0.4<br><sub>-,0,-,0,0</sub> |  | 0.6 | 0.2 | 0.5 | 6.7 |
| Micah Peavy | 98% | 15.4<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 3.2<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.5 | 7.6 |
| Brooks Barnhizer | 76% | 9.2<br><sub>-,3,1,6,4</sub> | 2.6<br><sub>-,0,0,0,0</sub> |  | 2.3<br><sub>-,1,0,3,1</sub> |  | 0.6<br><sub>-,0,0,1,0</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.3 | 5.5 |

</details>

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Michael Porter Jr. | 98% | 34.2<br><sub>33,31,31,30,31</sub> | 20.9<br><sub>13,15,24,12,11</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 7.1<br><sub>2,5,6,11,10</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>1,1,3,3,4</sub> |  | 3.1<br><sub>3,3,4,0,2</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 0.9 | 0.4 | 2.2 | 30.5 |
| Jeremiah Fears | 99% | 33.8<br><sub>30,29,34,37,36</sub> | 16.7<br><sub>14,12,8,12,16</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>1,5,7,3,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 5.6<br><sub>5,5,5,2,5</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>2,1,0,2,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.2 | 0.5 | 2.9 | 26.9 |
| Jalen Green | 99% | 31.7<br><sub>30,29,34,32,34</sub> | 16.5<br><sub>21,18,23,15,16</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>6,2,5,5,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 3.9<br><sub>4,6,4,5,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>0,3,2,3,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.4 | 2.2 | 24.6 |
| Saddiq Bey | 99% | 27.9<br><sub>23,24,23,17,26</sub> | 14.8<br><sub>5,15,16,8,13</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>3,5,3,2,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>1,1,2,0,1</sub> |  | 2.2<br><sub>1,2,2,1,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.2 | 1.1 | 21.7 |
| Derik Queen | 99% | 23.5<br><sub>24,18,16,24,16</sub> | 12.4<br><sub>14,6,4,8,2</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 7.5<br><sub>7,5,5,10,4</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>3,1,2,1,3</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.1 | 2.4 | 22.4 |
| Yves Missi | 99% | 22.0<br><sub>17,20,19,19,23</sub> | 6.7<br><sub>6,4,9,9,7</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 7.5<br><sub>8,1,4,9,6</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>1,0,3,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.2 | 1.0 | 15.5 |
| Herbert Jones | 99% | 20.2<br><sub>18,29,22,9,12</sub> | 5.8<br><sub>0,9,3,0,3</sub> |  | 2.3<br><sub>1,3,0,0,1</sub> |  | 1.5<br><sub>1,0,0,1,2</sub> |  | 0.8<br><sub>0,1,1,0,1</sub> |  | 0.9 | 0.3 | 1.0 | 9.5 |
| Trendon Watford | 97% | 19.6<br><sub>16,15,13,-,20</sub> | 7.0<br><sub>4,6,4,-,12</sub> |  | 3.8<br><sub>4,3,1,-,3</sub> |  | 1.6<br><sub>2,1,0,-,0</sub> |  | 0.6<br><sub>0,2,1,-,2</sub> |  | 0.5 | 0.5 | 1.2 | 12.4 |
| Bryce McGowens | 88% | 19.1<br><sub>17,7,-,23,14</sub> | 7.9<br><sub>2,0,-,13,2</sub> |  | 2.2<br><sub>1,1,-,3,3</sub> |  | 1.4<br><sub>0,2,-,3,1</sub> |  | 0.8<br><sub>0,0,-,1,0</sub> |  | 0.7 | 0.2 | 0.7 | 11.5 |
| DeAndre Jordan | 35% | 13.1<br><sub>-,-,7,-,-</sub> | 3.4<br><sub>-,-,1,-,-</sub> |  | 4.9<br><sub>-,-,1,-,-</sub> |  | 0.7<br><sub>-,-,1,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.5 | 0.6 | 9.0 |
| Terance Mann | 52% | 11.3<br><sub>-,-,6,10,-</sub> | 3.3<br><sub>-,-,0,2,-</sub> |  | 1.4<br><sub>-,-,0,1,-</sub> |  | 1.0<br><sub>-,-,0,0,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.7 |

</details>


### IND @ PHX
Out: Dillon Brooks (PHX), Mark Williams (PHX), Tyrese Haliburton (IND), Quenton Jackson (IND), Ben Sheppard (IND)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Aaron Nesmith AST over 2.5 (3+) | IND @ PHX | draftkings | 2.24 | 2.23 | 1.80 | 55.6% | 41.8% | 44.9% | +0.7% | +24.6% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.5–115.2 | IND 37% | 2.68 / 1.60 | PHX -4.5 | 225.5 | PHX -2.5 covers 57%; o223.5 54% |
| Expected (weighted by chance each plays) | 110.4–114.4 | IND 40% | 2.50 / 1.67 | PHX -4.5 | 224.5 | PHX -2.5 covers 54%; o223.5 52% |
| if Ivica Zubac plays | 110.7–111.7 | IND 47% | 2.11 / 1.90 | PHX -1.5 | 222.5 | PHX -2.5 covers 46%; o223.5 47% |
| if Kelly Oubre Jr. plays | 110.5–112.2 | IND 45% | 2.20 / 1.83 | PHX -1.5 | 222.5 | PHX -2.5 covers 48%; o223.5 48% |
| if Collin Gillespie plays | 110.8–116.4 | IND 35% | 2.89 / 1.53 | PHX -5.5 | 226.5 | PHX -2.5 covers 59%; o223.5 57% |
| if Miles Bridges plays | 110.4–117.2 | IND 31% | 3.18 / 1.46 | PHX -6.5 | 227.5 | PHX -2.5 covers 62%; o223.5 58% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ivica Zubac (IND) | Questionable | 55% | 29.6 | 14.5 | 11.7 | 2.2 | 0.0 | 0.5 | 0.6 | 2.0 | 28.4 | full tables below |
| Kelly Oubre Jr. (IND) | Questionable | 55% | 32.0 | 15.3 | 4.6 | 1.7 | 1.8 | 1.1 | 0.7 | 1.6 | 21.6 | full tables below |
| Collin Gillespie (PHX) | Questionable | 55% | 28.0 | 12.8 | 4.0 | 4.1 | 2.3 | 1.2 | 0.2 | 1.5 | 20.9 | full tables below |
| Miles Bridges (PHX) | Questionable | 55% | 33.9 | 19.1 | 7.1 | 3.2 | 2.1 | 0.9 | 0.5 | 1.4 | 29.5 | full tables below |

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 98% | 35.7<br><sub>38,29,37,33,37</sub> | 19.0<br><sub>11,8,10,21,12</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>3,2,5,5,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 8.8<br><sub>10,6,9,10,9</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>3,0,2,3,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.2 | 3.7 | 31.2 |
| Pascal Siakam | 99% | 34.4<br><sub>30,23,36,36,36</sub> | 25.4<br><sub>19,14,18,24,22</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 5.9<br><sub>5,2,1,5,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>3,2,3,3,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>2,1,1,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.4 | 2.5 | 35.3 |
| Aaron Nesmith | 96% | 34.0<br><sub>34,23,33,31,33</sub> | 18.4<br><sub>32,13,22,16,23</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>6,1,2,4,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>3,2,1,2,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>6,3,3,3,4</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.4 | 2.2 | 26.1 |
| Obi Toppin | 98% | 24.3<br><sub>18,24,21,17,20</sub> | 13.3<br><sub>9,15,9,16,12</sub> |  | 4.8<br><sub>4,4,1,7,5</sub> |  | 2.1<br><sub>3,2,2,2,3</sub> |  | 1.7<br><sub>1,3,3,4,2</sub> |  | 0.7 | 0.3 | 1.5 | 20.3 |
| Blake Wesley | 67% | 23.9<br><sub>-,-,-,16,19</sub> | 8.4<br><sub>-,-,-,7,3</sub> |  | 3.2<br><sub>-,-,-,1,3</sub> |  | 3.7<br><sub>-,-,-,1,6</sub> |  | 0.8<br><sub>-,-,-,1,1</sub> |  | 1.1 | 0.3 | 1.8 | 15.3 |
| T.J. McConnell | 40% | 23.1<br><sub>18,16,16,16,-</sub> | 11.9<br><sub>8,8,6,13,-</sub> |  | 3.2<br><sub>3,3,1,2,-</sub> |  | 6.0<br><sub>2,7,3,6,-</sub> |  | 0.3<br><sub>0,0,0,0,-</sub> |  | 1.4 | 0.2 | 2.0 | 21.0 |
| Jalen Slawson | 98% | 23.1<br><sub>14,21,27,13,16</sub> | 6.9<br><sub>5,5,8,0,6</sub> |  | 5.0<br><sub>2,7,9,2,2</sub> |  | 2.6<br><sub>0,4,4,1,2</sub> |  | 0.6<br><sub>1,1,1,0,2</sub> |  | 1.2 | 0.8 | 1.4 | 14.5 |
| Braden Smith | 40% | 21.9<br><sub>9,-,6,-,-</sub> | 6.3<br><sub>2,-,0,-,-</sub> |  | 2.8<br><sub>3,-,1,-,-</sub> |  | 4.3<br><sub>1,-,1,-,-</sub> |  | 0.6<br><sub>0,-,0,-,-</sub> |  | 1.0 | 0.3 | 1.6 | 13.4 |
| Kobe Brown | 52% | 19.8<br><sub>-,-,1,-,-</sub> | 7.5<br><sub>-,-,2,-,-</sub> |  | 3.7<br><sub>-,-,1,-,-</sub> |  | 1.6<br><sub>-,-,0,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.2 | 1.1 | 12.8 |
| Jay Huff | 72% | 19.7<br><sub>2,10,10,-,10</sub> | 8.8<br><sub>0,5,0,-,0</sub> |  | 3.9<br><sub>0,3,1,-,2</sub> |  | 1.3<br><sub>0,0,1,-,0</sub> |  | 1.1<br><sub>0,0,0,-,0</sub> |  | 0.5 | 1.1 | 1.1 | 14.0 |
| Jarace Walker | 52% | 19.3<br><sub>-,10,1,-,-</sub> | 8.2<br><sub>-,6,0,-,-</sub> |  | 4.3<br><sub>-,2,0,-,-</sub> |  | 1.9<br><sub>-,2,0,-,-</sub> |  | 0.9<br><sub>-,0,0,-,-</sub> |  | 0.7 | 0.3 | 1.4 | 14.4 |
| Johnny Furphy | 53% | 17.2<br><sub>-,-,-,7,10</sub> | 4.7<br><sub>-,-,-,0,4</sub> |  | 4.0<br><sub>-,-,-,3,2</sub> |  | 1.4<br><sub>-,-,-,0,1</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.2 | 0.9 | 10.1 |
| Larry Nance Jr. | 80% | 16.6<br><sub>10,10,-,16,5</sub> | 5.7<br><sub>0,2,-,7,7</sub> |  | 3.4<br><sub>0,1,-,3,1</sub> |  | 1.1<br><sub>2,1,-,2,0</sub> |  | 0.6<br><sub>0,0,-,1,1</sub> |  | 0.8 | 0.2 | 0.8 | 10.2 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 37.2<br><sub>33,36,36,39,37</sub> | 32.3<br><sub>33,40,34,35,40</sub> | 28.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>1,4,7,9,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 6.1<br><sub>2,4,6,5,7</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.3<br><sub>4,2,6,1,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.3 | 3.3 | 42.3 |
| Dejounte Murray | 99% | 31.4<br><sub>18,25,27,32,31</sub> | 18.2<br><sub>11,7,9,15,18</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>2,4,4,3,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>1,1,3,5,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>1,1,1,1,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.4 | 0.3 | 2.7 | 28.8 |
| Jordan Goodwin | 99% | 28.5<br><sub>17,30,24,20,24</sub> | 11.4<br><sub>0,6,6,12,9</sub> |  | 5.9<br><sub>3,8,3,2,6</sub> |  | 3.3<br><sub>3,7,1,2,2</sub> |  | 1.8<br><sub>0,2,0,4,2</sub> |  | 1.4 | 0.3 | 0.9 | 20.6 |
| Oso Ighodaro | 99% | 28.5<br><sub>21,25,16,25,23</sub> | 7.8<br><sub>4,4,2,6,4</sub> |  | 7.1<br><sub>7,4,3,7,9</sub> |  | 3.5<br><sub>2,5,0,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.1 | 1.5 | 18.4 |
| Khaman Maluach | 99% | 27.1<br><sub>24,21,31,22,23</sub> | 10.4<br><sub>12,15,14,4,2</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 9.2<br><sub>10,7,12,6,7</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.2<br><sub>3,0,1,1,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.5 | 1.5 | 20.8 |
| Ryan Dunn | 99% | 26.3<br><sub>24,16,24,20,18</sub> | 7.1<br><sub>4,2,5,2,4</sub> | 4.5 · –<br><sub>o 51% · u 49%</sub> | 5.9<br><sub>3,4,7,6,1</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>0,2,1,2,0</sub> |  | 0.8<br><sub>0,0,1,0,0</sub> |  | 1.0 | 0.6 | 0.8 | 14.6 |
| Luke Kennard | 99% | 23.4<br><sub>-,-,-,14,18</sub> | 9.4<br><sub>-,-,-,2,12</sub> |  | 2.6<br><sub>-,-,-,2,2</sub> |  | 2.1<br><sub>-,-,-,0,2</sub> |  | 1.3<br><sub>-,-,-,0,2</sub> |  | 0.7 | 0.1 | 0.7 | 14.1 |
| Rasheer Fleming | 88% | 20.4<br><sub>3,2,18,14,13</sub> | 7.2<br><sub>0,0,7,5,1</sub> |  | 3.9<br><sub>0,0,4,4,5</sub> |  | 0.7<br><sub>0,0,0,0,0</sub> |  | 0.9<br><sub>0,0,1,1,0</sub> |  | 0.7 | 0.6 | 0.8 | 11.9 |
| Jamaree Bouyea | 88% | 19.8<br><sub>3,23,21,16,15</sub> | 8.2<br><sub>0,6,10,5,6</sub> |  | 2.5<br><sub>1,5,1,0,1</sub> |  | 3.2<br><sub>2,4,5,0,4</sub> |  | 0.5<br><sub>0,0,1,1,0</sub> |  | 0.9 | 0.4 | 0.9 | 13.9 |
| Drew Timme | 80% | 11.9<br><sub>3,-,-,-,-</sub> | 4.2<br><sub>0,-,-,-,-</sub> |  | 2.2<br><sub>0,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 7.4 |
| Pat Spencer | 48% | 9.6<br><sub>-,2,-,-,-</sub> | 3.3<br><sub>-,0,-,-,-</sub> |  | 1.3<br><sub>-,1,-,-,-</sub> |  | 1.5<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 6.0 |
| Duop Reath | 47% | 8.7<br><sub>-,2,-,-,-</sub> | 3.3<br><sub>-,0,-,-,-</sub> |  | 1.9<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 5.6 |

</details>

<details><summary>if Kelly Oubre Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard (IND) | 98% | 35.2<br><sub>38,29,37,33,37</sub> | 17.0<br><sub>11,8,10,21,12</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>3,2,5,5,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 8.7<br><sub>10,6,9,10,9</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>3,0,2,3,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.2 | 3.3 | 29.0 |
| Pascal Siakam (IND) | 99% | 34.4<br><sub>30,23,36,36,36</sub> | 24.3<br><sub>19,14,18,24,22</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 5.9<br><sub>5,2,1,5,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>3,2,3,3,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>2,1,1,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.4 | 2.4 | 34.0 |
| Aaron Nesmith (IND) | 96% | 33.4<br><sub>34,23,33,31,33</sub> | 16.7<br><sub>32,13,22,16,23</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>6,1,2,4,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>3,2,1,2,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>6,3,3,3,4</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.4 | 1.9 | 24.2 |
| Kelly Oubre Jr. (IND) | 100% | 32.0<br><sub>31,30,24,26,29</sub> | 15.3<br><sub>8,33,9,12,11</sub> |  | 4.6<br><sub>4,2,3,1,3</sub> |  | 1.7<br><sub>2,1,0,2,0</sub> |  | 1.8<br><sub>2,8,0,1,1</sub> |  | 1.1 | 0.7 | 1.6 | 21.6 |
| Obi Toppin (IND) | 98% | 22.8<br><sub>18,24,21,17,20</sub> | 11.2<br><sub>9,15,9,16,12</sub> |  | 4.5<br><sub>4,4,1,7,5</sub> |  | 2.0<br><sub>3,2,2,2,3</sub> |  | 1.5<br><sub>1,3,3,4,2</sub> |  | 0.7 | 0.2 | 1.2 | 17.8 |
| Blake Wesley (IND) | 67% | 20.3<br><sub>-,-,-,16,19</sub> | 6.4<br><sub>-,-,-,7,3</sub> |  | 2.7<br><sub>-,-,-,1,3</sub> |  | 3.2<br><sub>-,-,-,1,6</sub> |  | 0.6<br><sub>-,-,-,1,1</sub> |  | 1.0 | 0.3 | 1.4 | 12.3 |
| Jalen Slawson (IND) | 98% | 19.6<br><sub>14,21,27,13,16</sub> | 5.5<br><sub>5,5,8,0,6</sub> |  | 4.2<br><sub>2,7,9,2,2</sub> |  | 2.1<br><sub>0,4,4,1,2</sub> |  | 0.5<br><sub>1,1,1,0,2</sub> |  | 1.0 | 0.7 | 1.0 | 11.8 |
| T.J. McConnell (IND) | 40% | 19.5<br><sub>18,16,16,16,-</sub> | 9.7<br><sub>8,8,6,13,-</sub> |  | 2.7<br><sub>3,3,1,2,-</sub> |  | 5.3<br><sub>2,7,3,6,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 1.2 | 0.2 | 1.5 | 17.8 |
| Braden Smith (IND) | 40% | 17.4<br><sub>9,-,6,-,-</sub> | 5.1<br><sub>2,-,0,-,-</sub> |  | 2.2<br><sub>3,-,1,-,-</sub> |  | 3.5<br><sub>1,-,1,-,-</sub> |  | 0.5<br><sub>0,-,0,-,-</sub> |  | 0.9 | 0.3 | 1.2 | 10.8 |
| Jay Huff (IND) | 72% | 16.9<br><sub>2,10,10,-,10</sub> | 7.4<br><sub>0,5,0,-,0</sub> |  | 3.3<br><sub>0,3,1,-,2</sub> |  | 1.0<br><sub>0,0,1,-,0</sub> |  | 0.9<br><sub>0,0,0,-,0</sub> |  | 0.4 | 0.9 | 0.8 | 11.7 |
| Kobe Brown (IND) | 52% | 16.4<br><sub>-,-,1,-,-</sub> | 5.8<br><sub>-,-,2,-,-</sub> |  | 3.1<br><sub>-,-,1,-,-</sub> |  | 1.4<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.2 | 0.9 | 10.3 |
| Jarace Walker (IND) | 52% | 16.2<br><sub>-,10,1,-,-</sub> | 6.6<br><sub>-,6,0,-,-</sub> |  | 3.6<br><sub>-,2,0,-,-</sub> |  | 1.6<br><sub>-,2,0,-,-</sub> |  | 0.7<br><sub>-,0,0,-,-</sub> |  | 0.6 | 0.2 | 1.0 | 11.8 |
| Johnny Furphy (IND) | 53% | 15.3<br><sub>-,-,-,7,10</sub> | 4.2<br><sub>-,-,-,0,4</sub> |  | 3.5<br><sub>-,-,-,3,2</sub> |  | 1.2<br><sub>-,-,-,0,1</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.2 | 0.7 | 8.9 |
| Larry Nance Jr. (IND) | 80% | 14.0<br><sub>10,10,-,16,5</sub> | 4.6<br><sub>0,2,-,7,7</sub> |  | 2.9<br><sub>0,1,-,3,1</sub> |  | 0.9<br><sub>2,1,-,2,0</sub> |  | 0.5<br><sub>0,0,-,1,1</sub> |  | 0.7 | 0.2 | 0.6 | 8.4 |
| Devin Booker (PHX) | 99% | 37.2<br><sub>33,36,36,39,37</sub> | 31.8<br><sub>33,40,34,35,40</sub> | 28.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>1,4,7,9,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 6.2<br><sub>2,4,6,5,7</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.3<br><sub>4,2,6,1,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.3 | 3.3 | 41.8 |
| Dejounte Murray (PHX) | 99% | 31.5<br><sub>18,25,27,32,31</sub> | 18.1<br><sub>11,7,9,15,18</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>2,4,4,3,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>1,1,3,5,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>1,1,1,1,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.4 | 0.3 | 2.7 | 28.7 |
| Oso Ighodaro (PHX) | 99% | 28.6<br><sub>21,25,16,25,23</sub> | 7.7<br><sub>4,4,2,6,4</sub> |  | 7.1<br><sub>7,4,3,7,9</sub> |  | 3.5<br><sub>2,5,0,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.1 | 1.5 | 18.3 |
| Jordan Goodwin (PHX) | 99% | 28.5<br><sub>17,30,24,20,24</sub> | 11.3<br><sub>0,6,6,12,9</sub> |  | 5.8<br><sub>3,8,3,2,6</sub> |  | 3.3<br><sub>3,7,1,2,2</sub> |  | 1.8<br><sub>0,2,0,4,2</sub> |  | 1.5 | 0.3 | 0.9 | 20.4 |
| Khaman Maluach (PHX) | 99% | 27.0<br><sub>24,21,31,22,23</sub> | 10.2<br><sub>12,15,14,4,2</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 9.2<br><sub>10,7,12,6,7</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.2<br><sub>3,0,1,1,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.5 | 1.5 | 20.6 |
| Ryan Dunn (PHX) | 99% | 26.3<br><sub>24,16,24,20,18</sub> | 7.0<br><sub>4,2,5,2,4</sub> | 4.5 · –<br><sub>o 51% · u 49%</sub> | 5.8<br><sub>3,4,7,6,1</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>0,2,1,2,0</sub> |  | 0.8<br><sub>0,0,1,0,0</sub> |  | 1.0 | 0.6 | 0.8 | 14.4 |
| Luke Kennard (PHX) | 99% | 23.5<br><sub>-,-,-,14,18</sub> | 9.3<br><sub>-,-,-,2,12</sub> |  | 2.6<br><sub>-,-,-,2,2</sub> |  | 2.1<br><sub>-,-,-,0,2</sub> |  | 1.4<br><sub>-,-,-,0,2</sub> |  | 0.7 | 0.1 | 0.7 | 14.1 |
| Rasheer Fleming (PHX) | 88% | 20.4<br><sub>3,2,18,14,13</sub> | 7.2<br><sub>0,0,7,5,1</sub> |  | 3.9<br><sub>0,0,4,4,5</sub> |  | 0.7<br><sub>0,0,0,0,0</sub> |  | 0.9<br><sub>0,0,1,1,0</sub> |  | 0.7 | 0.6 | 0.8 | 11.8 |
| Jamaree Bouyea (PHX) | 88% | 19.8<br><sub>3,23,21,16,15</sub> | 8.1<br><sub>0,6,10,5,6</sub> |  | 2.5<br><sub>1,5,1,0,1</sub> |  | 3.2<br><sub>2,4,5,0,4</sub> |  | 0.4<br><sub>0,0,1,1,0</sub> |  | 0.8 | 0.4 | 0.9 | 13.8 |
| Drew Timme (PHX) | 80% | 11.8<br><sub>3,-,-,-,-</sub> | 4.1<br><sub>0,-,-,-,-</sub> |  | 2.2<br><sub>0,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 7.2 |
| Pat Spencer (PHX) | 48% | 9.5<br><sub>-,2,-,-,-</sub> | 3.2<br><sub>-,0,-,-,-</sub> |  | 1.3<br><sub>-,1,-,-,-</sub> |  | 1.5<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 6.0 |
| Duop Reath (PHX) | 47% | 8.7<br><sub>-,2,-,-,-</sub> | 3.3<br><sub>-,0,-,-,-</sub> |  | 1.9<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 5.5 |

</details>

<details><summary>if Ivica Zubac plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard (IND) | 98% | 35.7<br><sub>38,29,37,33,37</sub> | 17.3<br><sub>11,8,10,21,12</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>3,2,5,5,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 8.7<br><sub>10,6,9,10,9</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>3,0,2,3,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.2 | 3.2 | 29.2 |
| Pascal Siakam (IND) | 99% | 34.4<br><sub>30,23,36,36,36</sub> | 24.5<br><sub>19,14,18,24,22</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>5,2,1,5,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>3,2,3,3,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>2,1,1,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.4 | 2.3 | 34.0 |
| Aaron Nesmith (IND) | 96% | 33.9<br><sub>34,23,33,31,33</sub> | 16.9<br><sub>32,13,22,16,23</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>6,1,2,4,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>3,2,1,2,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>6,3,3,3,4</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.4 | 2.0 | 24.4 |
| Ivica Zubac (IND) | 100% | 29.6<br><sub>36,24,28,29,25</sub> | 14.5<br><sub>28,7,16,16,8</sub> | 13.5 · – | 11.7<br><sub>16,8,10,13,9</sub> | 10.5 | 2.2<br><sub>3,2,2,1,0</sub> | 1.5 | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.6 | 2.0 | 28.4 |
| Obi Toppin (IND) | 98% | 22.9<br><sub>18,24,21,17,20</sub> | 11.4<br><sub>9,15,9,16,12</sub> |  | 4.5<br><sub>4,4,1,7,5</sub> |  | 2.0<br><sub>3,2,2,2,3</sub> |  | 1.6<br><sub>1,3,3,4,2</sub> |  | 0.7 | 0.2 | 1.3 | 17.9 |
| Blake Wesley (IND) | 67% | 20.8<br><sub>-,-,-,16,19</sub> | 6.6<br><sub>-,-,-,7,3</sub> |  | 2.7<br><sub>-,-,-,1,3</sub> |  | 3.3<br><sub>-,-,-,1,6</sub> |  | 0.6<br><sub>-,-,-,1,1</sub> |  | 1.0 | 0.3 | 1.5 | 12.6 |
| Jalen Slawson (IND) | 98% | 19.6<br><sub>14,21,27,13,16</sub> | 5.5<br><sub>5,5,8,0,6</sub> |  | 4.2<br><sub>2,7,9,2,2</sub> |  | 2.1<br><sub>0,4,4,1,2</sub> |  | 0.5<br><sub>1,1,1,0,2</sub> |  | 1.0 | 0.7 | 1.0 | 11.7 |
| T.J. McConnell (IND) | 40% | 19.4<br><sub>18,16,16,16,-</sub> | 9.6<br><sub>8,8,6,13,-</sub> |  | 2.7<br><sub>3,3,1,2,-</sub> |  | 5.3<br><sub>2,7,3,6,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 1.1 | 0.2 | 1.6 | 17.6 |
| Braden Smith (IND) | 40% | 17.7<br><sub>9,-,6,-,-</sub> | 5.2<br><sub>2,-,0,-,-</sub> |  | 2.2<br><sub>3,-,1,-,-</sub> |  | 3.6<br><sub>1,-,1,-,-</sub> |  | 0.5<br><sub>0,-,0,-,-</sub> |  | 0.8 | 0.3 | 1.2 | 10.9 |
| Kobe Brown (IND) | 52% | 16.5<br><sub>-,-,1,-,-</sub> | 5.9<br><sub>-,-,2,-,-</sub> |  | 3.0<br><sub>-,-,1,-,-</sub> |  | 1.4<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.2 | 0.9 | 10.3 |
| Johnny Furphy (IND) | 53% | 15.8<br><sub>-,-,-,7,10</sub> | 4.3<br><sub>-,-,-,0,4</sub> |  | 3.6<br><sub>-,-,-,3,2</sub> |  | 1.3<br><sub>-,-,-,0,1</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.2 | 0.8 | 9.2 |
| Jarace Walker (IND) | 52% | 15.8<br><sub>-,10,1,-,-</sub> | 6.5<br><sub>-,6,0,-,-</sub> |  | 3.5<br><sub>-,2,0,-,-</sub> |  | 1.6<br><sub>-,2,0,-,-</sub> |  | 0.7<br><sub>-,0,0,-,-</sub> |  | 0.6 | 0.2 | 0.9 | 11.6 |
| Jay Huff (IND) | 72% | 15.3<br><sub>2,10,10,-,10</sub> | 6.7<br><sub>0,5,0,-,0</sub> |  | 3.0<br><sub>0,3,1,-,2</sub> |  | 0.9<br><sub>0,0,1,-,0</sub> |  | 0.8<br><sub>0,0,0,-,0</sub> |  | 0.4 | 0.8 | 0.7 | 10.6 |
| Larry Nance Jr. (IND) | 80% | 14.2<br><sub>10,10,-,16,5</sub> | 4.7<br><sub>0,2,-,7,7</sub> |  | 2.9<br><sub>0,1,-,3,1</sub> |  | 0.9<br><sub>2,1,-,2,0</sub> |  | 0.5<br><sub>0,0,-,1,1</sub> |  | 0.7 | 0.2 | 0.6 | 8.4 |
| Devin Booker (PHX) | 99% | 37.2<br><sub>33,36,36,39,37</sub> | 31.9<br><sub>33,40,34,35,40</sub> | 28.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>1,4,7,9,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 6.1<br><sub>2,4,6,5,7</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.3<br><sub>4,2,6,1,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.3 | 3.3 | 41.8 |
| Dejounte Murray (PHX) | 99% | 31.3<br><sub>18,25,27,32,31</sub> | 17.9<br><sub>11,7,9,15,18</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>2,4,4,3,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>1,1,3,5,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>1,1,1,1,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.4 | 0.3 | 2.7 | 28.5 |
| Jordan Goodwin (PHX) | 99% | 28.5<br><sub>17,30,24,20,24</sub> | 11.3<br><sub>0,6,6,12,9</sub> |  | 5.8<br><sub>3,8,3,2,6</sub> |  | 3.3<br><sub>3,7,1,2,2</sub> |  | 1.8<br><sub>0,2,0,4,2</sub> |  | 1.5 | 0.3 | 0.9 | 20.5 |
| Oso Ighodaro (PHX) | 99% | 28.5<br><sub>21,25,16,25,23</sub> | 7.7<br><sub>4,4,2,6,4</sub> |  | 7.1<br><sub>7,4,3,7,9</sub> |  | 3.5<br><sub>2,5,0,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.1 | 1.5 | 18.2 |
| Khaman Maluach (PHX) | 99% | 27.1<br><sub>24,21,31,22,23</sub> | 10.3<br><sub>12,15,14,4,2</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 9.2<br><sub>10,7,12,6,7</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.2<br><sub>3,0,1,1,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.5 | 1.5 | 20.6 |
| Ryan Dunn (PHX) | 99% | 26.4<br><sub>24,16,24,20,18</sub> | 7.0<br><sub>4,2,5,2,4</sub> | 4.5 · –<br><sub>o 51% · u 49%</sub> | 5.9<br><sub>3,4,7,6,1</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>0,2,1,2,0</sub> |  | 0.8<br><sub>0,0,1,0,0</sub> |  | 1.0 | 0.6 | 0.8 | 14.5 |
| Luke Kennard (PHX) | 99% | 23.5<br><sub>-,-,-,14,18</sub> | 9.3<br><sub>-,-,-,2,12</sub> |  | 2.6<br><sub>-,-,-,2,2</sub> |  | 2.1<br><sub>-,-,-,0,2</sub> |  | 1.4<br><sub>-,-,-,0,2</sub> |  | 0.7 | 0.1 | 0.7 | 14.0 |
| Rasheer Fleming (PHX) | 88% | 20.2<br><sub>3,2,18,14,13</sub> | 7.1<br><sub>0,0,7,5,1</sub> |  | 3.9<br><sub>0,0,4,4,5</sub> |  | 0.7<br><sub>0,0,0,0,0</sub> |  | 0.9<br><sub>0,0,1,1,0</sub> |  | 0.7 | 0.6 | 0.8 | 11.7 |
| Jamaree Bouyea (PHX) | 88% | 19.7<br><sub>3,23,21,16,15</sub> | 8.1<br><sub>0,6,10,5,6</sub> |  | 2.5<br><sub>1,5,1,0,1</sub> |  | 3.2<br><sub>2,4,5,0,4</sub> |  | 0.4<br><sub>0,0,1,1,0</sub> |  | 0.8 | 0.4 | 0.9 | 13.8 |
| Drew Timme (PHX) | 80% | 12.0<br><sub>3,-,-,-,-</sub> | 4.2<br><sub>0,-,-,-,-</sub> |  | 2.3<br><sub>0,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 7.4 |
| Pat Spencer (PHX) | 48% | 9.4<br><sub>-,2,-,-,-</sub> | 3.2<br><sub>-,0,-,-,-</sub> |  | 1.3<br><sub>-,1,-,-,-</sub> |  | 1.4<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 5.9 |
| Duop Reath (PHX) | 47% | 8.9<br><sub>-,2,-,-,-</sub> | 3.4<br><sub>-,0,-,-,-</sub> |  | 1.9<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 5.6 |

</details>

<details><summary>if Miles Bridges plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard (IND) | 98% | 35.6<br><sub>38,29,37,33,37</sub> | 18.8<br><sub>11,8,10,21,12</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>3,2,5,5,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 8.8<br><sub>10,6,9,10,9</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>3,0,2,3,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.2 | 3.7 | 31.1 |
| Pascal Siakam (IND) | 99% | 34.4<br><sub>30,23,36,36,36</sub> | 25.2<br><sub>19,14,18,24,22</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 5.9<br><sub>5,2,1,5,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>3,2,3,3,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>2,1,1,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.4 | 2.5 | 35.1 |
| Aaron Nesmith (IND) | 96% | 34.1<br><sub>34,23,33,31,33</sub> | 18.3<br><sub>32,13,22,16,23</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>6,1,2,4,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>3,2,1,2,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>6,3,3,3,4</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.4 | 2.2 | 26.0 |
| Obi Toppin (IND) | 98% | 24.4<br><sub>18,24,21,17,20</sub> | 13.4<br><sub>9,15,9,16,12</sub> |  | 4.8<br><sub>4,4,1,7,5</sub> |  | 2.1<br><sub>3,2,2,2,3</sub> |  | 1.7<br><sub>1,3,3,4,2</sub> |  | 0.7 | 0.2 | 1.5 | 20.3 |
| Blake Wesley (IND) | 67% | 23.8<br><sub>-,-,-,16,19</sub> | 8.3<br><sub>-,-,-,7,3</sub> |  | 3.2<br><sub>-,-,-,1,3</sub> |  | 3.7<br><sub>-,-,-,1,6</sub> |  | 0.7<br><sub>-,-,-,1,1</sub> |  | 1.1 | 0.3 | 1.8 | 15.2 |
| T.J. McConnell (IND) | 40% | 23.1<br><sub>18,16,16,16,-</sub> | 11.7<br><sub>8,8,6,13,-</sub> |  | 3.2<br><sub>3,3,1,2,-</sub> |  | 5.9<br><sub>2,7,3,6,-</sub> |  | 0.3<br><sub>0,0,0,0,-</sub> |  | 1.4 | 0.2 | 2.0 | 20.8 |
| Jalen Slawson (IND) | 98% | 23.1<br><sub>14,21,27,13,16</sub> | 6.9<br><sub>5,5,8,0,6</sub> |  | 4.9<br><sub>2,7,9,2,2</sub> |  | 2.6<br><sub>0,4,4,1,2</sub> |  | 0.6<br><sub>1,1,1,0,2</sub> |  | 1.2 | 0.8 | 1.3 | 14.4 |
| Braden Smith (IND) | 40% | 22.0<br><sub>9,-,6,-,-</sub> | 6.3<br><sub>2,-,0,-,-</sub> |  | 2.8<br><sub>3,-,1,-,-</sub> |  | 4.3<br><sub>1,-,1,-,-</sub> |  | 0.6<br><sub>0,-,0,-,-</sub> |  | 1.0 | 0.3 | 1.6 | 13.4 |
| Kobe Brown (IND) | 52% | 19.8<br><sub>-,-,1,-,-</sub> | 7.5<br><sub>-,-,2,-,-</sub> |  | 3.7<br><sub>-,-,1,-,-</sub> |  | 1.6<br><sub>-,-,0,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.2 | 1.1 | 12.8 |
| Jay Huff (IND) | 72% | 19.7<br><sub>2,10,10,-,10</sub> | 8.8<br><sub>0,5,0,-,0</sub> |  | 3.9<br><sub>0,3,1,-,2</sub> |  | 1.3<br><sub>0,0,1,-,0</sub> |  | 1.1<br><sub>0,0,0,-,0</sub> |  | 0.5 | 1.1 | 1.1 | 14.0 |
| Jarace Walker (IND) | 52% | 19.3<br><sub>-,10,1,-,-</sub> | 8.1<br><sub>-,6,0,-,-</sub> |  | 4.3<br><sub>-,2,0,-,-</sub> |  | 1.9<br><sub>-,2,0,-,-</sub> |  | 0.8<br><sub>-,0,0,-,-</sub> |  | 0.7 | 0.3 | 1.4 | 14.4 |
| Johnny Furphy (IND) | 53% | 17.2<br><sub>-,-,-,7,10</sub> | 4.8<br><sub>-,-,-,0,4</sub> |  | 3.9<br><sub>-,-,-,3,2</sub> |  | 1.4<br><sub>-,-,-,0,1</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.2 | 0.9 | 10.1 |
| Larry Nance Jr. (IND) | 80% | 16.6<br><sub>10,10,-,16,5</sub> | 5.6<br><sub>0,2,-,7,7</sub> |  | 3.4<br><sub>0,1,-,3,1</sub> |  | 1.1<br><sub>2,1,-,2,0</sub> |  | 0.6<br><sub>0,0,-,1,1</sub> |  | 0.8 | 0.2 | 0.8 | 10.1 |
| Devin Booker (PHX) | 99% | 37.5<br><sub>33,36,36,39,37</sub> | 32.2<br><sub>33,40,34,35,40</sub> | 28.5 · –<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>1,4,7,9,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 6.2<br><sub>2,4,6,5,7</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.4<br><sub>4,2,6,1,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.3 | 3.1 | 42.4 |
| Miles Bridges (PHX) | 100% | 33.9<br><sub>33,25,34,38,38</sub> | 19.1<br><sub>19,12,26,19,23</sub> | 16.5 · – | 7.1<br><sub>8,5,5,6,4</sub> | 6.5 | 3.2<br><sub>2,3,2,1,1</sub> | 2.5 | 2.1<br><sub>2,3,3,2,3</sub> | 1.5 | 0.9 | 0.5 | 1.4 | 29.5 |
| Dejounte Murray (PHX) | 99% | 30.4<br><sub>18,25,27,32,31</sub> | 16.6<br><sub>11,7,9,15,18</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>2,4,4,3,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>1,1,3,5,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>1,1,1,1,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.4 | 0.3 | 2.5 | 26.5 |
| Jordan Goodwin (PHX) | 99% | 25.1<br><sub>17,30,24,20,24</sub> | 9.4<br><sub>0,6,6,12,9</sub> |  | 5.1<br><sub>3,8,3,2,6</sub> |  | 2.7<br><sub>3,7,1,2,2</sub> |  | 1.4<br><sub>0,2,0,4,2</sub> |  | 1.3 | 0.3 | 0.9 | 17.3 |
| Oso Ighodaro (PHX) | 99% | 24.8<br><sub>21,25,16,25,23</sub> | 6.4<br><sub>4,4,2,6,4</sub> |  | 6.3<br><sub>7,4,3,7,9</sub> |  | 2.9<br><sub>2,5,0,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.0 | 1.2 | 15.6 |
| Khaman Maluach (PHX) | 99% | 24.4<br><sub>24,21,31,22,23</sub> | 9.0<br><sub>12,15,14,4,2</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 8.2<br><sub>10,7,12,6,7</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.0<br><sub>3,0,1,1,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.4 | 1.3 | 18.2 |
| Ryan Dunn (PHX) | 99% | 21.2<br><sub>24,16,24,20,18</sub> | 5.3<br><sub>4,2,5,2,4</sub> | 4.5 · –<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>3,4,7,6,1</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.3<br><sub>0,2,1,2,0</sub> |  | 0.5<br><sub>0,0,1,0,0</sub> |  | 0.8 | 0.5 | 0.6 | 11.5 |
| Luke Kennard (PHX) | 99% | 19.4<br><sub>-,-,-,14,18</sub> | 7.4<br><sub>-,-,-,2,12</sub> |  | 2.1<br><sub>-,-,-,2,2</sub> |  | 1.7<br><sub>-,-,-,0,2</sub> |  | 1.0<br><sub>-,-,-,0,2</sub> |  | 0.6 | 0.1 | 0.6 | 11.2 |
| Jamaree Bouyea (PHX) | 88% | 16.1<br><sub>3,23,21,16,15</sub> | 6.3<br><sub>0,6,10,5,6</sub> |  | 2.0<br><sub>1,5,1,0,1</sub> |  | 2.6<br><sub>2,4,5,0,4</sub> |  | 0.3<br><sub>0,0,1,1,0</sub> |  | 0.7 | 0.3 | 0.8 | 10.9 |
| Rasheer Fleming (PHX) | 88% | 14.4<br><sub>3,2,18,14,13</sub> | 5.0<br><sub>0,0,7,5,1</sub> |  | 2.8<br><sub>0,0,4,4,5</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.6<br><sub>0,0,1,1,0</sub> |  | 0.5 | 0.5 | 0.6 | 8.3 |
| Pat Spencer (PHX) | 48% | 7.4<br><sub>-,2,-,-,-</sub> | 2.6<br><sub>-,0,-,-,-</sub> |  | 0.9<br><sub>-,1,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.7 |
| Drew Timme (PHX) | 80% | 7.4<br><sub>3,-,-,-,-</sub> | 2.6<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>0,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.6 |
| Duop Reath (PHX) | 47% | 7.0<br><sub>-,2,-,-,-</sub> | 2.7<br><sub>-,0,-,-,-</sub> |  | 1.6<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.6 |

</details>

<details><summary>if Collin Gillespie plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard (IND) | 98% | 35.6<br><sub>38,29,37,33,37</sub> | 18.9<br><sub>11,8,10,21,12</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>3,2,5,5,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 8.8<br><sub>10,6,9,10,9</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>3,0,2,3,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.2 | 3.7 | 31.2 |
| Pascal Siakam (IND) | 99% | 34.4<br><sub>30,23,36,36,36</sub> | 25.4<br><sub>19,14,18,24,22</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 5.9<br><sub>5,2,1,5,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>3,2,3,3,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>2,1,1,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.4 | 2.5 | 35.2 |
| Aaron Nesmith (IND) | 96% | 34.0<br><sub>34,23,33,31,33</sub> | 18.3<br><sub>32,13,22,16,23</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>6,1,2,4,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>3,2,1,2,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>6,3,3,3,4</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.4 | 2.2 | 26.1 |
| Obi Toppin (IND) | 98% | 24.4<br><sub>18,24,21,17,20</sub> | 13.4<br><sub>9,15,9,16,12</sub> |  | 4.8<br><sub>4,4,1,7,5</sub> |  | 2.1<br><sub>3,2,2,2,3</sub> |  | 1.7<br><sub>1,3,3,4,2</sub> |  | 0.7 | 0.3 | 1.5 | 20.3 |
| Blake Wesley (IND) | 67% | 23.9<br><sub>-,-,-,16,19</sub> | 8.3<br><sub>-,-,-,7,3</sub> |  | 3.2<br><sub>-,-,-,1,3</sub> |  | 3.7<br><sub>-,-,-,1,6</sub> |  | 0.8<br><sub>-,-,-,1,1</sub> |  | 1.1 | 0.3 | 1.8 | 15.3 |
| T.J. McConnell (IND) | 40% | 23.1<br><sub>18,16,16,16,-</sub> | 11.8<br><sub>8,8,6,13,-</sub> |  | 3.2<br><sub>3,3,1,2,-</sub> |  | 5.9<br><sub>2,7,3,6,-</sub> |  | 0.3<br><sub>0,0,0,0,-</sub> |  | 1.4 | 0.2 | 2.0 | 20.9 |
| Jalen Slawson (IND) | 98% | 23.1<br><sub>14,21,27,13,16</sub> | 6.9<br><sub>5,5,8,0,6</sub> |  | 4.9<br><sub>2,7,9,2,2</sub> |  | 2.6<br><sub>0,4,4,1,2</sub> |  | 0.6<br><sub>1,1,1,0,2</sub> |  | 1.2 | 0.8 | 1.3 | 14.4 |
| Braden Smith (IND) | 40% | 21.9<br><sub>9,-,6,-,-</sub> | 6.4<br><sub>2,-,0,-,-</sub> |  | 2.8<br><sub>3,-,1,-,-</sub> |  | 4.3<br><sub>1,-,1,-,-</sub> |  | 0.6<br><sub>0,-,0,-,-</sub> |  | 1.0 | 0.3 | 1.6 | 13.5 |
| Kobe Brown (IND) | 52% | 19.8<br><sub>-,-,1,-,-</sub> | 7.4<br><sub>-,-,2,-,-</sub> |  | 3.7<br><sub>-,-,1,-,-</sub> |  | 1.6<br><sub>-,-,0,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.2 | 1.1 | 12.8 |
| Jay Huff (IND) | 72% | 19.7<br><sub>2,10,10,-,10</sub> | 8.8<br><sub>0,5,0,-,0</sub> |  | 3.9<br><sub>0,3,1,-,2</sub> |  | 1.3<br><sub>0,0,1,-,0</sub> |  | 1.1<br><sub>0,0,0,-,0</sub> |  | 0.5 | 1.1 | 1.1 | 14.0 |
| Jarace Walker (IND) | 52% | 19.2<br><sub>-,10,1,-,-</sub> | 8.2<br><sub>-,6,0,-,-</sub> |  | 4.3<br><sub>-,2,0,-,-</sub> |  | 1.9<br><sub>-,2,0,-,-</sub> |  | 0.9<br><sub>-,0,0,-,-</sub> |  | 0.7 | 0.3 | 1.3 | 14.4 |
| Johnny Furphy (IND) | 53% | 17.2<br><sub>-,-,-,7,10</sub> | 4.8<br><sub>-,-,-,0,4</sub> |  | 3.9<br><sub>-,-,-,3,2</sub> |  | 1.4<br><sub>-,-,-,0,1</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.2 | 0.9 | 10.1 |
| Larry Nance Jr. (IND) | 80% | 16.5<br><sub>10,10,-,16,5</sub> | 5.6<br><sub>0,2,-,7,7</sub> |  | 3.4<br><sub>0,1,-,3,1</sub> |  | 1.1<br><sub>2,1,-,2,0</sub> |  | 0.6<br><sub>0,0,-,1,1</sub> |  | 0.8 | 0.2 | 0.8 | 10.1 |
| Devin Booker (PHX) | 99% | 37.2<br><sub>33,36,36,39,37</sub> | 32.4<br><sub>33,40,34,35,40</sub> | 28.5 · –<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>1,4,7,9,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 6.1<br><sub>2,4,6,5,7</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.3<br><sub>4,2,6,1,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.3 | 3.0 | 42.3 |
| Dejounte Murray (PHX) | 99% | 30.2<br><sub>18,25,27,32,31</sub> | 17.1<br><sub>11,7,9,15,18</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>2,4,4,3,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>1,1,3,5,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>1,1,1,1,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.4 | 0.3 | 2.4 | 26.9 |
| Collin Gillespie (PHX) | 100% | 28.0<br><sub>32,-,-,-,-</sub> | 12.8<br><sub>25,-,-,-,-</sub> | 10.5 · – | 4.0<br><sub>4,-,-,-,-</sub> |  | 4.1<br><sub>4,-,-,-,-</sub> | 3.5 | 2.3<br><sub>7,-,-,-,-</sub> | 2.5 | 1.2 | 0.2 | 1.5 | 20.9 |
| Oso Ighodaro (PHX) | 99% | 25.3<br><sub>21,25,16,25,23</sub> | 6.8<br><sub>4,4,2,6,4</sub> |  | 6.4<br><sub>7,4,3,7,9</sub> |  | 2.9<br><sub>2,5,0,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.0 | 1.3 | 16.1 |
| Khaman Maluach (PHX) | 99% | 24.4<br><sub>24,21,31,22,23</sub> | 9.4<br><sub>12,15,14,4,2</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 8.3<br><sub>10,7,12,6,7</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.0<br><sub>3,0,1,1,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.4 | 1.3 | 18.7 |
| Jordan Goodwin (PHX) | 99% | 24.3<br><sub>17,30,24,20,24</sub> | 9.5<br><sub>0,6,6,12,9</sub> |  | 5.0<br><sub>3,8,3,2,6</sub> |  | 2.6<br><sub>3,7,1,2,2</sub> |  | 1.5<br><sub>0,2,0,4,2</sub> |  | 1.2 | 0.3 | 0.8 | 17.1 |
| Ryan Dunn (PHX) | 99% | 22.3<br><sub>24,16,24,20,18</sub> | 5.8<br><sub>4,2,5,2,4</sub> | 4.5 · –<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>3,4,7,6,1</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.3<br><sub>0,2,1,2,0</sub> |  | 0.6<br><sub>0,0,1,0,0</sub> |  | 0.9 | 0.5 | 0.6 | 12.2 |
| Luke Kennard (PHX) | 99% | 18.6<br><sub>-,-,-,14,18</sub> | 7.3<br><sub>-,-,-,2,12</sub> |  | 2.1<br><sub>-,-,-,2,2</sub> |  | 1.6<br><sub>-,-,-,0,2</sub> |  | 1.0<br><sub>-,-,-,0,2</sub> |  | 0.6 | 0.1 | 0.6 | 11.0 |
| Rasheer Fleming (PHX) | 88% | 15.9<br><sub>3,2,18,14,13</sub> | 5.6<br><sub>0,0,7,5,1</sub> |  | 3.0<br><sub>0,0,4,4,5</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.7<br><sub>0,0,1,1,0</sub> |  | 0.5 | 0.5 | 0.7 | 9.2 |
| Jamaree Bouyea (PHX) | 88% | 15.0<br><sub>3,23,21,16,15</sub> | 6.0<br><sub>0,6,10,5,6</sub> |  | 1.9<br><sub>1,5,1,0,1</sub> |  | 2.4<br><sub>2,4,5,0,4</sub> |  | 0.3<br><sub>0,0,1,1,0</sub> |  | 0.6 | 0.3 | 0.8 | 10.3 |
| Drew Timme (PHX) | 80% | 8.7<br><sub>3,-,-,-,-</sub> | 3.3<br><sub>0,-,-,-,-</sub> |  | 1.6<br><sub>0,-,-,-,-</sub> |  | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.6 |
| Duop Reath (PHX) | 47% | 7.2<br><sub>-,2,-,-,-</sub> | 2.9<br><sub>-,0,-,-,-</sub> |  | 1.6<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.9 |
| Pat Spencer (PHX) | 48% | 7.2<br><sub>-,2,-,-,-</sub> | 2.6<br><sub>-,0,-,-,-</sub> |  | 1.0<br><sub>-,1,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.7 |

</details>


### DEN @ LAL
Out: Trevon Brazile (DEN), Cam Whitmore (DEN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Rui Hachimura 3PM under 1.5 | DEN @ LAL | draftkings | 2.47 | 2.44 | 1.93 | 51.8% | 37.8% | 41.0% | +1.2% | +27.9% | 0.2% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.5–117.8 | DEN 33% | 3.04 / 1.49 | LAL -6.5 | 229.5 | LAL -3.5 covers 58%; o234.5 39% |
| Expected (weighted by chance each plays) | 111.5–117.9 | DEN 33% | 3.07 / 1.48 | LAL -6.5 | 229.5 | LAL -3.5 covers 59%; o234.5 39% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Adou Thiero (LAL) | Questionable | 55% | 6.6 | 2.3 | 1.4 | 0.5 | 0.0 | 0.3 | 0.3 | 0.4 | 4.1 | small |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 32.6<br><sub>32,33,39,39,26</sub> | 20.1<br><sub>31,20,33,29,15</sub> | 24.5 · –<br><sub>o 43% · u 57%</sub> | 3.7<br><sub>5,2,5,7,3</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 5.8<br><sub>4,2,10,10,5</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 2.4<br><sub>5,2,4,3,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.6 | 2.3 | 29.6 |
| Nikola Jokic | 99% | 32.6<br><sub>30,34,39,37,29</sub> | 20.8<br><sub>19,30,29,18,13</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 9.3<br><sub>5,5,11,4,8</sub> | 10.5<br><sub>o 45% · u 55%</sub> | 8.3<br><sub>10,6,9,7,12</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 1.2<br><sub>0,1,2,1,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.5 | 0.6 | 3.5 | 38.4 |
| Christian Braun | 99% | 27.6<br><sub>29,32,33,33,19</sub> | 9.9<br><sub>19,9,6,9,4</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>2,7,3,5,4</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 2.3<br><sub>2,1,3,4,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0<br><sub>3,1,0,2,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.3 | 1.0 | 15.9 |
| Rui Hachimura | 99% | 26.1<br><sub>-,-,-,33,22</sub> | 11.5<br><sub>-,-,-,9,23</sub> | 13.5 · –<br><sub>o 44% · u 56%</sub> | 4.5<br><sub>-,-,-,6,4</sub> | 5.5<br><sub>o 40% · u 60%</sub> | 1.2<br><sub>-,-,-,0,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.6<br><sub>-,-,-,1,4</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.7 | 0.3 | 1.0 | 17.3 |
| Cameron Johnson | 99% | 24.9<br><sub>23,26,27,29,20</sub> | 10.4<br><sub>13,9,8,14,12</sub> | 11.5 · –<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>5,3,3,5,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>8,2,1,0,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.6<br><sub>2,1,2,2,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.2 | 0.9 | 15.4 |
| Derrick Jones Jr. | 99% | 20.5<br><sub>-,-,-,21,18</sub> | 7.5<br><sub>-,-,-,12,9</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>-,-,-,3,11</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 0.8<br><sub>-,-,-,1,0</sub> |  | 0.8<br><sub>-,-,-,2,1</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.8 | 0.6 | 0.9 | 11.8 |
| DeMar DeRozan | 98% | 17.8<br><sub>21,22,21,13,17</sub> | 8.7<br><sub>9,17,12,4,9</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>1,4,4,4,4</sub> |  | 2.2<br><sub>4,1,4,1,2</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.6 | 0.2 | 1.0 | 12.8 |
| Kris Dunn | 99% | 17.2<br><sub>-,-,-,16,20</sub> | 4.4<br><sub>-,-,-,5,4</sub> |  | 2.5<br><sub>-,-,-,1,3</sub> |  | 2.7<br><sub>-,-,-,2,7</sub> |  | 0.4<br><sub>-,-,-,1,1</sub> |  | 1.3 | 0.2 | 1.0 | 9.6 |
| Marvin Bagley III | 99% | 14.0<br><sub>15,14,20,11,19</sub> | 7.0<br><sub>8,10,6,6,13</sub> |  | 3.8<br><sub>2,1,5,2,6</sub> |  | 0.6<br><sub>0,2,0,0,1</sub> |  | 0.3<br><sub>0,2,0,0,0</sub> |  | 0.4 | 0.4 | 0.7 | 11.3 |
| Julian Strawther | 93% | 13.9<br><sub>16,16,22,9,17</sub> | 6.6<br><sub>17,10,10,0,13</sub> |  | 1.8<br><sub>5,1,1,2,3</sub> |  | 1.2<br><sub>1,4,2,1,1</sub> |  | 0.8<br><sub>2,0,2,0,1</sub> |  | 0.4 | 0.1 | 0.8 | 9.7 |
| Spencer Jones | 80% | 10.9<br><sub>-,-,-,-,9</sub> | 2.6<br><sub>-,-,-,-,6</sub> |  | 1.4<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,2</sub> |  | 0.2 | 0.2 | 0.5 | 4.5 |
| Ryan Nembhard | 76% | 9.0<br><sub>16,15,9,-,9</sub> | 2.8<br><sub>5,5,0,-,2</sub> |  | 0.9<br><sub>0,2,2,-,0</sub> |  | 1.9<br><sub>3,3,2,-,4</sub> |  | 0.1<br><sub>1,1,0,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 5.7 |
| Bryce Hopkins | 52% | 7.2<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.8 |
| Alpha Diallo | 52% | 6.3<br><sub>3,-,-,-,9</sub> | 2.1<br><sub>0,-,-,-,3</sub> |  | 1.1<br><sub>1,-,-,-,2</sub> |  | 0.4<br><sub>0,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 3.6 |
| Tyus Jones | 52% | 6.1<br><sub>3,-,-,-,5</sub> | 1.6<br><sub>0,-,-,-,0</sub> |  | 0.6<br><sub>0,-,-,-,2</sub> |  | 1.1<br><sub>0,-,-,-,1</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.2 |
| DaRon Holmes II | 52% | 5.7<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.4 | 4.0 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic | 99% | 37.4<br><sub>-,35,37,-,36</sub> | 33.4<br><sub>-,42,42,-,39</sub> | 34.5 · –<br><sub>o 47% · u 53%</sub> | 7.3<br><sub>-,4,7,-,6</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 8.4<br><sub>-,4,11,-,7</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 4.2<br><sub>-,8,6,-,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.8 | 0.5 | 4.2 | 49.1 |
| Austin Reaves | 99% | 36.9<br><sub>36,39,38,36,37</sub> | 23.3<br><sub>31,35,35,27,16</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>3,10,7,4,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.8<br><sub>10,4,8,8,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>1,5,6,4,0</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.4 | 2.8 | 33.8 |
| Walker Kessler | 99% | 31.9<br><sub>34,34,30,35,34</sub> | 11.6<br><sub>10,7,12,12,17</sub> | 12.5 · –<br><sub>o 44% · u 56%</sub> | 11.8<br><sub>10,12,8,13,20</sub> | 11.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,4,3,0,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.0 | 1.5 | 25.6 |
| Jake LaRavia | 99% | 27.4<br><sub>29,28,34,37,33</sub> | 8.0<br><sub>15,6,11,13,9</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>8,4,2,2,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>3,4,3,1,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.9<br><sub>2,0,2,2,1</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 1.3 | 0.5 | 1.0 | 14.4 |
| Quentin Grimes | 99% | 26.8<br><sub>40,32,31,37,20</sub> | 11.3<br><sub>19,14,9,25,3</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>8,4,2,3,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.7<br><sub>5,1,3,7,0</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>5,3,3,2,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.7 | 0.3 | 1.3 | 17.1 |
| Ziaire Williams | 99% | 20.0<br><sub>17,13,20,32,23</sub> | 7.3<br><sub>4,3,3,14,5</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>3,3,1,6,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.1<br><sub>3,0,0,3,1</sub> |  | 1.1<br><sub>0,1,1,3,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.2 | 0.6 | 10.9 |
| Matisse Thybulle | 99% | 19.2<br><sub>27,25,6,-,23</sub> | 5.3<br><sub>9,0,0,-,3</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>2,4,0,-,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0<br><sub>0,2,0,-,3</sub> |  | 0.8<br><sub>1,0,0,-,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.7 | 0.6 | 0.6 | 8.6 |
| Collin Sexton | 99% | 14.4<br><sub>18,11,17,23,12</sub> | 7.8<br><sub>9,6,8,14,10</sub> |  | 1.6<br><sub>1,1,3,2,1</sub> |  | 1.8<br><sub>4,1,2,4,1</sub> |  | 0.8<br><sub>3,0,1,0,2</sub> |  | 0.5 | 0.1 | 1.1 | 11.3 |
| Sandro Mamukelashvili | 99% | 14.1<br><sub>22,17,9,19,11</sub> | 6.0<br><sub>9,4,0,6,5</sub> |  | 2.9<br><sub>3,0,2,6,2</sub> |  | 1.0<br><sub>1,3,1,2,0</sub> |  | 0.7<br><sub>0,0,0,0,1</sub> |  | 0.5 | 0.3 | 0.5 | 9.9 |
| Jarred Vanderbilt | 67% | 8.8<br><sub>4,-,-,11,11</sub> | 2.1<br><sub>2,-,-,0,2</sub> |  | 2.7<br><sub>3,-,-,5,4</sub> |  | 0.7<br><sub>0,-,-,1,1</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.6 | 0.1 | 0.3 | 5.5 |
| Arthur Kaluma | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 6.0 |
| Carson Cooper | 35% | 6.9<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.2 |
| Kevon Looney | 8% | 6.7<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.5 |
| Cameron Carr | 38% | 6.0<br><sub>-,-,-,8,-</sub> | 2.7<br><sub>-,-,-,3,-</sub> |  | 0.9<br><sub>-,-,-,2,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,1,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.9 |
| Jaden Hardy | 8% | 6.0<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 4.2 |
| Chris Manon | 52% | 5.3<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.0 |
| Bronny James | 30% | 5.2<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 2.3 |

</details>


### DAL @ SAC
Out: Keegan Murray (SAC), Ben Simmons (SAC), Kyrie Irving (DAL), Dereck Lively II (DAL), P.J. Washington (DAL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniel Gafford BLK over 1.5 (2+) | DAL @ SAC | draftkings | 2.52 | 2.47 | 1.92 | 52.0% | 37.1% | 40.5% | +1.9% | +30.9% | 0.3% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.4–110.5 | DAL 69% | 1.45 / 3.21 | SAC +6.5 | 227.5 | SAC +7.5 covers 52%; o228.5 49% |
| Expected (weighted by chance each plays) | 117.6–110.4 | DAL 69% | 1.45 / 3.20 | SAC +7.5 | 227.5 | SAC +7.5 covers 50%; o228.5 49% |
| if Naji Marshall plays | 118.1–109.5 | DAL 73% | 1.37 / 3.70 | SAC +8.5 | 227.5 | SAC +7.5 covers 47%; o228.5 48% |
| if Domantas Sabonis plays | 117.2–111.2 | DAL 67% | 1.50 / 2.99 | SAC +6.5 | 228.5 | SAC +7.5 covers 54%; o228.5 50% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Leaky Black (SAC) | Doubtful | 20% | 19.5 | 4.1 | 3.3 | 1.3 | 0.5 | 1.1 | 0.6 | 0.5 | 8.7 | small |
| Naji Marshall (DAL) | Questionable | 55% | 22.9 | 11.2 | 2.9 | 2.6 | 0.8 | 1.2 | 0.1 | 1.3 | 16.7 | full tables below |
| Domantas Sabonis (SAC) | Questionable | 55% | 31.7 | 14.9 | 13.2 | 4.7 | 0.3 | 0.8 | 0.4 | 2.6 | 32.8 | full tables below |
| Daeqwon Plowden (SAC) | Questionable | 55% | 13.6 | 5.2 | 1.6 | 0.7 | 0.7 | 0.4 | 0.2 | 0.5 | 7.5 | small |

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg | 99% | 36.9<br><sub>38,41,39,33,37</sub> | 31.3<br><sub>35,35,19,48,29</sub> | 29.5 · –<br><sub>o 48% · u 52%</sub> | 7.3<br><sub>7,7,13,7,8</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 8.1<br><sub>11,13,13,8,7</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>2,1,1,2,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.8 | 1.3 | 3.7 | 46.7 |
| Daniel Gafford | 99% | 29.8<br><sub>29,30,27,20,33</sub> | 14.7<br><sub>16,9,18,7,13</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 8.5<br><sub>11,7,8,5,13</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>1,3,0,0,6</sub> |  | 0.5<br><sub>1,0,0,1,1</sub> | 0.5<br><sub>o 34% · u 66%</sub> | 1.1 | 1.8 | 1.5 | 25.4 |
| Zaccharie Risacher | 99% | 29.5<br><sub>28,26,22,33,29</sub> | 12.0<br><sub>18,13,12,15,20</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>2,3,3,5,2</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>0,1,1,2,2</sub> |  | 1.2<br><sub>2,1,2,1,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 1.0 | 1.1 | 18.2 |
| Morez Johnson Jr. | 99% | 28.7<br><sub>22,30,8,35,31</sub> | 11.3<br><sub>2,12,3,14,16</sub> | 11.5 · –<br><sub>o 45% · u 55%</sub> | 6.6<br><sub>8,9,2,9,13</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>1,1,1,5,2</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.6 | 1.5 | 20.6 |
| Caleb Martin | 99% | 28.2<br><sub>28,36,24,28,26</sub> | 8.9<br><sub>4,11,2,7,16</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>2,4,3,3,1</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 3.2<br><sub>4,2,3,5,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>0,2,0,1,4</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.3 | 0.5 | 1.1 | 15.9 |
| Santi Aldama | 99% | 25.9<br><sub>15,15,39,25,19</sub> | 12.3<br><sub>3,10,23,7,6</sub> |  | 5.4<br><sub>1,1,9,8,3</sub> |  | 2.5<br><sub>3,0,5,4,3</sub> |  | 1.4<br><sub>0,1,3,1,0</sub> |  | 0.8 | 0.6 | 1.2 | 20.3 |
| Max Christie | 99% | 25.2<br><sub>12,4,12,12,30</sub> | 10.9<br><sub>6,0,3,3,22</sub> |  | 2.8<br><sub>1,1,1,2,2</sub> |  | 1.5<br><sub>0,0,0,0,3</sub> |  | 1.9<br><sub>2,0,1,0,6</sub> |  | 0.6 | 0.4 | 0.9 | 15.2 |
| Walter Clayton Jr. | 99% | 21.0<br><sub>21,9,15,19,17</sub> | 9.1<br><sub>16,5,11,14,3</sub> |  | 2.3<br><sub>2,0,1,0,1</sub> |  | 3.4<br><sub>1,2,4,2,5</sub> |  | 1.3<br><sub>2,1,3,2,1</sub> |  | 0.7 | 0.2 | 1.4 | 14.8 |
| Marcus Sasser | 52% | 13.4<br><sub>1,-,9,2,-</sub> | 5.2<br><sub>0,-,0,0,-</sub> |  | 1.1<br><sub>0,-,0,0,-</sub> |  | 1.6<br><sub>0,-,0,0,-</sub> |  | 0.7<br><sub>0,-,0,0,-</sub> |  | 0.5 | 0.1 | 0.6 | 8.0 |
| Sergio de Larrea | 52% | 13.2<br><sub>-,-,-,-,-</sub> | 5.0<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.7 | 8.3 |
| Moussa Cisse | 67% | 12.0<br><sub>1,-,19,10,5</sub> | 3.9<br><sub>2,-,2,3,0</sub> |  | 4.8<br><sub>0,-,9,6,5</sub> |  | 0.3<br><sub>0,-,0,1,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.9 | 0.6 | 9.1 |
| Tarik Biberovic | 22% | 8.6 | 3.6 |  | 1.5 |  | 0.8 |  | 0.2 |  | 0.3 | 0.2 | 0.4 | 5.9 |

</details>

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 37.8<br><sub>38,34,37,33,29</sub> | 25.0<br><sub>36,10,20,25,17</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>5,3,3,3,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 7.8<br><sub>5,7,11,13,6</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>7,0,1,2,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.3 | 3.5 | 36.6 |
| De'Andre Hunter | 98% | 36.7<br><sub>34,33,36,38,27</sub> | 17.1<br><sub>14,14,12,18,18</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>2,7,6,4,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>1,1,3,3,1</sub> |  | 2.3<br><sub>3,4,2,3,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.9 | 0.3 | 2.2 | 25.1 |
| Zach LaVine | 96% | 32.6<br><sub>32,29,27,34,18</sub> | 20.7<br><sub>20,14,24,19,7</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>8,3,2,4,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.9<br><sub>3,2,0,3,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 3.1<br><sub>3,4,5,3,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.3 | 2.1 | 27.3 |
| Precious Achiuwa | 99% | 30.7<br><sub>25,17,37,34,24</sub> | 12.8<br><sub>8,12,21,8,7</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 7.9<br><sub>6,8,11,5,2</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>0,1,2,1,3</sub> |  | 0.5<br><sub>0,0,1,0,1</sub> |  | 1.1 | 1.0 | 1.4 | 22.5 |
| Maxime Raynaud | 98% | 23.2<br><sub>24,23,11,12,21</sub> | 10.6<br><sub>16,10,6,4,9</sub> |  | 6.7<br><sub>6,9,4,4,7</sub> |  | 1.9<br><sub>5,0,2,1,4</sub> |  | 0.4<br><sub>2,0,0,0,0</sub> |  | 0.5 | 0.5 | 1.3 | 19.1 |
| Emanuel Sharp | 99% | 22.2<br><sub>19,19,13,13,26</sub> | 6.9<br><sub>2,7,3,2,3</sub> |  | 2.3<br><sub>1,1,4,2,2</sub> |  | 1.3<br><sub>1,1,0,2,1</sub> |  | 1.1<br><sub>0,1,1,0,0</sub> |  | 0.9 | 0.4 | 0.8 | 10.5 |
| Malik Monk | 88% | 18.8<br><sub>8,19,11,10,19</sub> | 10.0<br><sub>0,12,7,6,12</sub> |  | 1.8<br><sub>0,2,2,0,1</sub> |  | 3.3<br><sub>0,2,3,0,4</sub> |  | 1.4<br><sub>0,1,1,2,1</sub> |  | 0.6 | 0.3 | 1.4 | 15.1 |
| Gabe Vincent | 96% | 17.5<br><sub>15,16,11,13,15</sub> | 6.5<br><sub>0,8,0,5,8</sub> |  | 1.4<br><sub>4,0,0,2,1</sub> |  | 1.8<br><sub>1,2,2,1,1</sub> |  | 1.0<br><sub>0,1,0,1,1</sub> |  | 0.6 | 0.2 | 0.8 | 9.7 |
| Jonathan Mogbo | 52% | 17.3<br><sub>-,-,-,-,-</sub> | 4.2<br><sub>-,-,-,-,-</sub> |  | 2.9<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.5 | 0.7 | 8.0 |
| Dylan Cardwell | 80% | 15.2<br><sub>5,4,-,5,15</sub> | 4.1<br><sub>2,0,-,0,10</sub> |  | 5.5<br><sub>0,1,-,4,9</sub> |  | 0.9<br><sub>0,0,-,0,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.5 | 1.0 | 0.7 | 10.6 |
| Alex Karaban | 52% | 13.5<br><sub>-,3,-,-,-</sub> | 1.6<br><sub>-,0,-,-,-</sub> |  | 2.1<br><sub>-,1,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.6 | 0.2 | 0.6 | 4.4 |
| Sean Pedulla | 16% | 8.5<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.8 |

</details>

<details><summary>if Domantas Sabonis plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 99% | 36.9<br><sub>38,41,39,33,37</sub> | 31.2<br><sub>35,35,19,48,29</sub> | 29.5 · –<br><sub>o 48% · u 52%</sub> | 7.2<br><sub>7,7,13,7,8</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 8.1<br><sub>11,13,13,8,7</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>2,1,1,2,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.8 | 1.3 | 3.7 | 46.5 |
| Daniel Gafford (DAL) | 99% | 29.8<br><sub>29,30,27,20,33</sub> | 14.7<br><sub>16,9,18,7,13</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 8.4<br><sub>11,7,8,5,13</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>1,3,0,0,6</sub> |  | 0.5<br><sub>1,0,0,1,1</sub> | 0.5<br><sub>o 34% · u 66%</sub> | 1.1 | 1.7 | 1.5 | 25.3 |
| Zaccharie Risacher (DAL) | 99% | 29.5<br><sub>28,26,22,33,29</sub> | 12.0<br><sub>18,13,12,15,20</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>2,3,3,5,2</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>0,1,1,2,2</sub> |  | 1.2<br><sub>2,1,2,1,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 1.0 | 1.1 | 18.2 |
| Morez Johnson Jr. (DAL) | 99% | 28.7<br><sub>22,30,8,35,31</sub> | 11.2<br><sub>2,12,3,14,16</sub> | 11.5 · –<br><sub>o 45% · u 55%</sub> | 6.6<br><sub>8,9,2,9,13</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>1,1,1,5,2</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.6 | 1.4 | 20.6 |
| Caleb Martin (DAL) | 99% | 28.1<br><sub>28,36,24,28,26</sub> | 8.9<br><sub>4,11,2,7,16</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>2,4,3,3,1</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 3.1<br><sub>4,2,3,5,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.1<br><sub>0,2,0,1,4</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.3 | 0.5 | 1.0 | 15.9 |
| Santi Aldama (DAL) | 99% | 25.9<br><sub>15,15,39,25,19</sub> | 12.4<br><sub>3,10,23,7,6</sub> |  | 5.4<br><sub>1,1,9,8,3</sub> |  | 2.5<br><sub>3,0,5,4,3</sub> |  | 1.4<br><sub>0,1,3,1,0</sub> |  | 0.8 | 0.6 | 1.2 | 20.3 |
| Max Christie (DAL) | 99% | 25.1<br><sub>12,4,12,12,30</sub> | 10.9<br><sub>6,0,3,3,22</sub> |  | 2.8<br><sub>1,1,1,2,2</sub> |  | 1.5<br><sub>0,0,0,0,3</sub> |  | 1.9<br><sub>2,0,1,0,6</sub> |  | 0.6 | 0.4 | 0.9 | 15.1 |
| Walter Clayton Jr. (DAL) | 99% | 20.9<br><sub>21,9,15,19,17</sub> | 9.0<br><sub>16,5,11,14,3</sub> |  | 2.3<br><sub>2,0,1,0,1</sub> |  | 3.4<br><sub>1,2,4,2,5</sub> |  | 1.3<br><sub>2,1,3,2,1</sub> |  | 0.7 | 0.2 | 1.4 | 14.6 |
| Marcus Sasser (DAL) | 52% | 13.4<br><sub>1,-,9,2,-</sub> | 5.3<br><sub>0,-,0,0,-</sub> |  | 1.1<br><sub>0,-,0,0,-</sub> |  | 1.6<br><sub>0,-,0,0,-</sub> |  | 0.7<br><sub>0,-,0,0,-</sub> |  | 0.5 | 0.1 | 0.6 | 8.0 |
| Sergio de Larrea (DAL) | 52% | 13.3<br><sub>-,-,-,-,-</sub> | 5.0<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.7 | 8.3 |
| Moussa Cisse (DAL) | 67% | 12.0<br><sub>1,-,19,10,5</sub> | 3.9<br><sub>2,-,2,3,0</sub> |  | 4.8<br><sub>0,-,9,6,5</sub> |  | 0.3<br><sub>0,-,0,1,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.9 | 0.5 | 9.0 |
| Tarik Biberovic (DAL) | 22% | 8.6 | 3.6 |  | 1.5 |  | 0.8 |  | 0.2 |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Darius Acuff Jr. (SAC) | 99% | 37.1<br><sub>38,34,37,33,29</sub> | 23.3<br><sub>36,10,20,25,17</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>5,3,3,3,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 7.9<br><sub>5,7,11,13,6</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>7,0,1,2,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.3 | 3.4 | 34.9 |
| De'Andre Hunter (SAC) | 98% | 35.6<br><sub>34,33,36,38,27</sub> | 16.0<br><sub>14,14,12,18,18</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>2,7,6,4,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>1,1,3,3,1</sub> |  | 2.3<br><sub>3,4,2,3,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.0 | 0.3 | 2.0 | 23.4 |
| Zach LaVine (SAC) | 96% | 31.9<br><sub>32,29,27,34,18</sub> | 18.8<br><sub>20,14,24,19,7</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>8,3,2,4,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>3,2,0,3,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>3,4,5,3,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.3 | 2.0 | 25.0 |
| Domantas Sabonis (SAC) | 100% | 31.7<br><sub>19,21,37,36,22</sub> | 14.9<br><sub>6,12,22,20,9</sub> | 14.5 · – | 13.2<br><sub>7,10,19,15,9</sub> | 11.5 | 4.7<br><sub>1,2,3,3,2</sub> | 4.5 | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.4 | 2.6 | 32.8 |
| Precious Achiuwa (SAC) | 99% | 28.1<br><sub>25,17,37,34,24</sub> | 11.4<br><sub>8,12,21,8,7</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 7.1<br><sub>6,8,11,5,2</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>0,1,2,1,3</sub> |  | 0.4<br><sub>0,0,1,0,1</sub> |  | 1.0 | 0.9 | 1.2 | 20.2 |
| Maxime Raynaud (SAC) | 98% | 19.9<br><sub>24,23,11,12,21</sub> | 9.4<br><sub>16,10,6,4,9</sub> |  | 5.8<br><sub>6,9,4,4,7</sub> |  | 1.6<br><sub>5,0,2,1,4</sub> |  | 0.3<br><sub>2,0,0,0,0</sub> |  | 0.4 | 0.4 | 1.1 | 16.7 |
| Emanuel Sharp (SAC) | 99% | 18.8<br><sub>19,19,13,13,26</sub> | 5.6<br><sub>2,7,3,2,3</sub> |  | 1.8<br><sub>1,1,4,2,2</sub> |  | 1.1<br><sub>1,1,0,2,1</sub> |  | 0.8<br><sub>0,1,1,0,0</sub> |  | 0.8 | 0.3 | 0.7 | 8.4 |
| Malik Monk (SAC) | 88% | 16.1<br><sub>8,19,11,10,19</sub> | 8.4<br><sub>0,12,7,6,12</sub> |  | 1.5<br><sub>0,2,2,0,1</sub> |  | 2.7<br><sub>0,2,3,0,4</sub> |  | 1.1<br><sub>0,1,1,2,1</sub> |  | 0.6 | 0.2 | 1.2 | 12.7 |
| Gabe Vincent (SAC) | 96% | 14.1<br><sub>15,16,11,13,15</sub> | 5.0<br><sub>0,8,0,5,8</sub> |  | 1.1<br><sub>4,0,0,2,1</sub> |  | 1.4<br><sub>1,2,2,1,1</sub> |  | 0.7<br><sub>0,1,0,1,1</sub> |  | 0.5 | 0.1 | 0.7 | 7.5 |
| Dylan Cardwell (SAC) | 80% | 13.0<br><sub>5,4,-,5,15</sub> | 3.7<br><sub>2,0,-,0,10</sub> |  | 4.7<br><sub>0,1,-,4,9</sub> |  | 0.8<br><sub>0,0,-,0,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.9 | 0.6 | 9.2 |
| Jonathan Mogbo (SAC) | 52% | 12.4<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.3 | 0.5 | 6.0 |
| Alex Karaban (SAC) | 52% | 8.7<br><sub>-,3,-,-,-</sub> | 1.0<br><sub>-,0,-,-,-</sub> |  | 1.3<br><sub>-,1,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 2.7 |
| Sean Pedulla (SAC) | 16% | 8.7<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.8 |

</details>

<details><summary>if Naji Marshall plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 99% | 36.2<br><sub>38,41,39,33,37</sub> | 29.8<br><sub>35,35,19,48,29</sub> | 29.5 · –<br><sub>o 48% · u 52%</sub> | 7.1<br><sub>7,7,13,7,8</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 8.0<br><sub>11,13,13,8,7</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>2,1,1,2,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.9 | 1.2 | 3.5 | 44.9 |
| Daniel Gafford (DAL) | 99% | 29.4<br><sub>29,30,27,20,33</sub> | 13.7<br><sub>16,9,18,7,13</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 8.3<br><sub>11,7,8,5,13</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>1,3,0,0,6</sub> |  | 0.4<br><sub>1,0,0,1,1</sub> | 0.5<br><sub>o 34% · u 66%</sub> | 1.1 | 1.8 | 1.4 | 24.3 |
| Zaccharie Risacher (DAL) | 99% | 28.3<br><sub>28,26,22,33,29</sub> | 11.4<br><sub>18,13,12,15,20</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>2,3,3,5,2</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>0,1,1,2,2</sub> |  | 1.1<br><sub>2,1,2,1,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.9 | 1.1 | 17.4 |
| Caleb Martin (DAL) | 99% | 27.2<br><sub>28,36,24,28,26</sub> | 8.4<br><sub>4,11,2,7,16</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 3.7<br><sub>2,4,3,3,1</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 3.0<br><sub>4,2,3,5,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.1<br><sub>0,2,0,1,4</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.2 | 0.5 | 1.0 | 15.1 |
| Morez Johnson Jr. (DAL) | 99% | 26.6<br><sub>22,30,8,35,31</sub> | 10.1<br><sub>2,12,3,14,16</sub> | 11.5 · –<br><sub>o 45% · u 55%</sub> | 6.1<br><sub>8,9,2,9,13</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>1,1,1,5,2</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.6 | 1.4 | 18.6 |
| Santi Aldama (DAL) | 99% | 23.5<br><sub>15,15,39,25,19</sub> | 10.9<br><sub>3,10,23,7,6</sub> |  | 5.0<br><sub>1,1,9,8,3</sub> |  | 2.2<br><sub>3,0,5,4,3</sub> |  | 1.2<br><sub>0,1,3,1,0</sub> |  | 0.7 | 0.5 | 1.1 | 18.0 |
| Naji Marshall (DAL) | 100% | 22.9<br><sub>19,29,25,23,12</sub> | 11.2<br><sub>3,24,15,10,3</sub> |  | 2.9<br><sub>3,0,4,5,0</sub> |  | 2.6<br><sub>2,1,1,2,1</sub> |  | 0.8<br><sub>0,3,1,0,1</sub> |  | 1.2 | 0.1 | 1.3 | 16.7 |
| Max Christie (DAL) | 99% | 22.5<br><sub>12,4,12,12,30</sub> | 9.6<br><sub>6,0,3,3,22</sub> |  | 2.5<br><sub>1,1,1,2,2</sub> |  | 1.3<br><sub>0,0,0,0,3</sub> |  | 1.6<br><sub>2,0,1,0,6</sub> |  | 0.6 | 0.4 | 0.9 | 13.4 |
| Walter Clayton Jr. (DAL) | 99% | 19.4<br><sub>21,9,15,19,17</sub> | 8.5<br><sub>16,5,11,14,3</sub> |  | 2.1<br><sub>2,0,1,0,1</sub> |  | 3.1<br><sub>1,2,4,2,5</sub> |  | 1.2<br><sub>2,1,3,2,1</sub> |  | 0.6 | 0.2 | 1.5 | 13.7 |
| Marcus Sasser (DAL) | 52% | 11.2<br><sub>1,-,9,2,-</sub> | 4.4<br><sub>0,-,0,0,-</sub> |  | 0.9<br><sub>0,-,0,0,-</sub> |  | 1.3<br><sub>0,-,0,0,-</sub> |  | 0.5<br><sub>0,-,0,0,-</sub> |  | 0.4 | 0.1 | 0.5 | 6.6 |
| Moussa Cisse (DAL) | 67% | 10.1<br><sub>1,-,19,10,5</sub> | 3.3<br><sub>2,-,2,3,0</sub> |  | 4.1<br><sub>0,-,9,6,5</sub> |  | 0.2<br><sub>0,-,0,1,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.3 | 0.8 | 0.5 | 7.7 |
| Sergio de Larrea (DAL) | 52% | 9.9<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.3 |
| Tarik Biberovic (DAL) | 22% | 8.6 | 3.6 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Darius Acuff Jr. (SAC) | 99% | 37.8<br><sub>38,34,37,33,29</sub> | 24.9<br><sub>36,10,20,25,17</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>5,3,3,3,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 7.8<br><sub>5,7,11,13,6</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>7,0,1,2,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.3 | 3.5 | 36.5 |
| De'Andre Hunter (SAC) | 98% | 36.7<br><sub>34,33,36,38,27</sub> | 16.9<br><sub>14,14,12,18,18</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>2,7,6,4,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>1,1,3,3,1</sub> |  | 2.3<br><sub>3,4,2,3,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.9 | 0.3 | 2.2 | 24.9 |
| Zach LaVine (SAC) | 96% | 32.6<br><sub>32,29,27,34,18</sub> | 20.5<br><sub>20,14,24,19,7</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>8,3,2,4,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.0<br><sub>3,2,0,3,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 3.1<br><sub>3,4,5,3,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.3 | 2.1 | 27.2 |
| Precious Achiuwa (SAC) | 99% | 30.8<br><sub>25,17,37,34,24</sub> | 12.8<br><sub>8,12,21,8,7</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 7.9<br><sub>6,8,11,5,2</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>0,1,2,1,3</sub> |  | 0.5<br><sub>0,0,1,0,1</sub> |  | 1.1 | 1.0 | 1.4 | 22.6 |
| Maxime Raynaud (SAC) | 98% | 23.1<br><sub>24,23,11,12,21</sub> | 10.6<br><sub>16,10,6,4,9</sub> |  | 6.6<br><sub>6,9,4,4,7</sub> |  | 1.8<br><sub>5,0,2,1,4</sub> |  | 0.4<br><sub>2,0,0,0,0</sub> |  | 0.5 | 0.5 | 1.3 | 19.1 |
| Emanuel Sharp (SAC) | 99% | 22.2<br><sub>19,19,13,13,26</sub> | 6.9<br><sub>2,7,3,2,3</sub> |  | 2.3<br><sub>1,1,4,2,2</sub> |  | 1.3<br><sub>1,1,0,2,1</sub> |  | 1.1<br><sub>0,1,1,0,0</sub> |  | 0.9 | 0.3 | 0.8 | 10.5 |
| Malik Monk (SAC) | 88% | 18.7<br><sub>8,19,11,10,19</sub> | 9.9<br><sub>0,12,7,6,12</sub> |  | 1.8<br><sub>0,2,2,0,1</sub> |  | 3.3<br><sub>0,2,3,0,4</sub> |  | 1.3<br><sub>0,1,1,2,1</sub> |  | 0.6 | 0.3 | 1.4 | 15.0 |
| Gabe Vincent (SAC) | 96% | 17.6<br><sub>15,16,11,13,15</sub> | 6.5<br><sub>0,8,0,5,8</sub> |  | 1.4<br><sub>4,0,0,2,1</sub> |  | 1.8<br><sub>1,2,2,1,1</sub> |  | 1.0<br><sub>0,1,0,1,1</sub> |  | 0.6 | 0.2 | 0.8 | 9.7 |
| Jonathan Mogbo (SAC) | 52% | 17.2<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.4 | 0.7 | 7.9 |
| Dylan Cardwell (SAC) | 80% | 15.3<br><sub>5,4,-,5,15</sub> | 4.2<br><sub>2,0,-,0,10</sub> |  | 5.6<br><sub>0,1,-,4,9</sub> |  | 0.9<br><sub>0,0,-,0,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.5 | 1.0 | 0.7 | 10.7 |
| Alex Karaban (SAC) | 52% | 13.3<br><sub>-,3,-,-,-</sub> | 1.6<br><sub>-,0,-,-,-</sub> |  | 2.0<br><sub>-,1,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.5 | 0.2 | 0.6 | 4.2 |
| Sean Pedulla (SAC) | 16% | 8.5<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.8 |

</details>


### GSW @ LAC
Out: Bradley Beal (LAC), Isaiah Jackson (LAC), Keaton Wagler (LAC), Jimmy Butler III (GSW), De'Anthony Melton (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.8–109.8 | GSW 53% | 1.88 / 2.13 | LAC +1.5 | 220.5 | LAC +4.5 covers 59%; o229.5 31% |
| Expected (weighted by chance each plays) | 113.2–111.2 | GSW 56% | 1.78 / 2.28 | LAC +2.5 | 224.5 | LAC +4.5 covers 56%; o229.5 39% |
| if Stephen Curry plays | 113.8–111.7 | GSW 56% | 1.78 / 2.29 | LAC +2.5 | 225.5 | LAC +4.5 covers 56%; o229.5 41% |
| if Draymond Green plays | 112.2–111.3 | GSW 53% | 1.90 / 2.11 | LAC +1.5 | 223.5 | LAC +4.5 covers 60%; o229.5 37% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephen Curry (GSW) | Questionable | 55% | 30.6 | 25.4 | 3.8 | 5.0 | 4.2 | 1.0 | 0.3 | 2.7 | 34.3 | full tables below |
| Draymond Green (GSW) | Questionable | 55% | 24.1 | 5.7 | 4.4 | 5.1 | 0.7 | 0.9 | 0.5 | 2.4 | 15.3 | full tables below |

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 99% | 34.1<br><sub>30,31,37,34,33</sub> | 18.8<br><sub>4,26,14,15,29</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>6,4,6,5,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 5.1<br><sub>5,4,4,3,11</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.5<br><sub>1,2,2,3,7</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.2 | 2.3 | 28.9 |
| Yaxel Lendeborg | 99% | 33.3<br><sub>33,29,29,34,33</sub> | 19.6<br><sub>12,15,6,26,13</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 6.7<br><sub>8,5,2,6,4</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>3,4,6,4,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>2,1,0,2,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.7 | 3.0 | 31.2 |
| Gui Santos | 99% | 26.6<br><sub>22,25,27,24,27</sub> | 11.9<br><sub>6,16,12,2,18</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>2,2,4,5,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 3.3<br><sub>3,2,2,3,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>0,2,0,0,4</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.9 | 0.3 | 1.8 | 19.9 |
| Charles Bassey | 92% | 26.3<br><sub>15,19,24,29,30</sub> | 12.4<br><sub>5,4,8,13,13</sub> |  | 9.6<br><sub>2,6,4,13,13</sub> |  | 2.0<br><sub>1,2,4,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.0 | 1.7 | 23.9 |
| Will Richard | 86% | 23.8<br><sub>-,21,13,16,25</sub> | 7.4<br><sub>-,6,12,3,15</sub> |  | 3.0<br><sub>-,3,1,6,2</sub> |  | 1.5<br><sub>-,0,1,0,1</sub> |  | 1.0<br><sub>-,0,4,1,1</sub> |  | 1.1 | 0.2 | 0.9 | 11.8 |
| Brandon Williams | 98% | 20.8<br><sub>15,17,18,19,16</sub> | 12.9<br><sub>22,11,12,11,4</sub> |  | 2.5<br><sub>1,3,0,3,1</sub> |  | 3.1<br><sub>0,1,2,2,3</sub> |  | 0.9<br><sub>3,1,0,0,0</sub> |  | 0.8 | 0.3 | 1.8 | 18.5 |
| Georges Niang | 99% | 19.8<br><sub>16,14,14,17,15</sub> | 8.1<br><sub>7,2,2,2,11</sub> |  | 2.8<br><sub>1,3,1,1,2</sub> |  | 1.6<br><sub>2,0,3,3,3</sub> |  | 1.2<br><sub>1,0,0,0,1</sub> |  | 0.4 | 0.1 | 1.0 | 12.5 |
| Gary Payton II | 98% | 19.6<br><sub>14,17,24,19,13</sub> | 7.9<br><sub>4,4,18,11,4</sub> |  | 3.5<br><sub>1,4,3,7,3</sub> |  | 1.7<br><sub>3,1,3,5,1</sub> |  | 0.6<br><sub>0,0,2,1,0</sub> |  | 1.1 | 0.3 | 1.0 | 13.2 |
| Al Horford | 99% | 18.4<br><sub>5,15,22,18,-</sub> | 5.8<br><sub>0,5,9,2,-</sub> |  | 4.0<br><sub>0,0,6,3,-</sub> |  | 2.2<br><sub>0,1,4,1,-</sub> |  | 0.9<br><sub>0,1,3,0,-</sub> |  | 0.4 | 0.8 | 0.6 | 12.0 |
| LJ Cryer | 52% | 16.4<br><sub>-,15,-,-,15</sub> | 7.6<br><sub>-,10,-,-,5</sub> |  | 1.4<br><sub>-,4,-,-,2</sub> |  | 1.6<br><sub>-,0,-,-,1</sub> |  | 1.4<br><sub>-,2,-,-,1</sub> |  | 0.4 | 0.1 | 0.8 | 10.6 |
| Graham Ike | 64% | 15.7<br><sub>-,6,-,-,18</sub> | 6.0<br><sub>-,1,-,-,4</sub> |  | 3.5<br><sub>-,1,-,-,2</sub> |  | 2.0<br><sub>-,2,-,-,4</sub> |  | 0.3<br><sub>-,0,-,-,0</sub> |  | 0.6 | 0.5 | 0.8 | 11.4 |
| Malevy Leons | 52% | 13.0<br><sub>-,7,-,-,14</sub> | 3.7<br><sub>-,6,-,-,2</sub> |  | 2.5<br><sub>-,0,-,-,3</sub> |  | 0.9<br><sub>-,1,-,-,0</sub> |  | 0.2<br><sub>-,1,-,-,0</sub> |  | 0.5 | 0.5 | 0.6 | 7.1 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland | 99% | 33.6<br><sub>38,23,27,37,-</sub> | 20.4<br><sub>28,10,16,18,-</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>4,1,2,3,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 8.0<br><sub>7,6,7,13,-</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>1,2,2,1,-</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.2 | 3.5 | 30.9 |
| Brandon Ingram | 98% | 30.4<br><sub>41,26,9,30,24</sub> | 18.5<br><sub>22,12,5,22,6</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>6,4,4,3,3</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 3.9<br><sub>6,1,3,2,0</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>1,1,0,3,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.7 | 2.6 | 27.3 |
| Max Strus | 99% | 28.6<br><sub>24,20,26,36,20</sub> | 10.1<br><sub>3,3,8,25,5</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>9,3,2,5,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>1,0,2,2,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>1,1,2,7,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.7 | 0.1 | 1.4 | 17.6 |
| Aaron Gordon | 99% | 28.0<br><sub>-,-,-,-,23</sub> | 12.2<br><sub>-,-,-,-,13</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 5.4<br><sub>-,-,-,-,7</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>-,-,-,-,0</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 0.9 | 0.5 | 1.3 | 20.4 |
| Brook Lopez | 99% | 26.1<br><sub>27,22,18,28,20</sub> | 12.8<br><sub>0,7,9,21,12</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 5.0<br><sub>2,3,2,8,0</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>2,0,2,1,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>0,1,3,3,4</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.7 | 1.0 | 1.2 | 19.6 |
| Kobe Sanders | 96% | 23.1<br><sub>14,24,26,29,19</sub> | 8.4<br><sub>6,9,6,9,4</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>3,3,2,0,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>1,2,0,2,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.2<br><sub>2,3,0,1,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.2 | 1.2 | 12.8 |
| Baba Miller | 80% | 22.7<br><sub>-,16,31,26,23</sub> | 9.8<br><sub>-,4,7,15,7</sub> |  | 3.9<br><sub>-,2,5,9,5</sub> |  | 2.5<br><sub>-,1,3,3,4</sub> |  | 0.6<br><sub>-,0,1,0,0</sub> |  | 0.8 | 0.6 | 1.4 | 16.2 |
| Yanic Konan Niederhauser | 91% | 19.5<br><sub>-,-,20,-,20</sub> | 7.2<br><sub>-,-,9,-,10</sub> |  | 4.8<br><sub>-,-,7,-,6</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,1</sub> |  | 0.5 | 1.0 | 1.3 | 12.6 |
| Gradey Dick | 67% | 18.1<br><sub>-,9,18,17,19</sub> | 7.6<br><sub>-,9,5,5,2</sub> |  | 3.3<br><sub>-,2,0,6,11</sub> |  | 1.1<br><sub>-,0,0,2,3</sub> |  | 0.8<br><sub>-,1,1,1,0</sub> |  | 0.7 | 0.1 | 0.8 | 12.0 |
| Jalen Pickett | 48% | 17.5<br><sub>-,-,12,-,23</sub> | 6.1<br><sub>-,-,8,-,5</sub> |  | 2.1<br><sub>-,-,1,-,0</sub> |  | 3.1<br><sub>-,-,3,-,5</sub> |  | 0.8<br><sub>-,-,2,-,1</sub> |  | 0.5 | 0.1 | 1.0 | 11.2 |
| Cam Christie | 58% | 11.7<br><sub>-,-,15,-,9</sub> | 4.6<br><sub>-,-,7,-,11</sub> |  | 1.7<br><sub>-,-,1,-,3</sub> |  | 0.9<br><sub>-,-,2,-,1</sub> |  | 0.4<br><sub>-,-,1,-,3</sub> |  | 0.5 | 0.1 | 0.7 | 7.2 |
| Nick Martinelli | 63% | 11.6<br><sub>-,3,11,-,9</sub> | 4.5<br><sub>-,0,4,-,6</sub> |  | 2.8<br><sub>-,1,5,-,1</sub> |  | 1.0<br><sub>-,0,3,-,0</sub> |  | 0.3<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.2 | 0.6 | 8.3 |
| Zeke Nnaji | 47% | 10.8<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.5 | 0.5 | 6.6 |

</details>

<details><summary>if Stephen Curry plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 99% | 34.2<br><sub>30,31,37,34,33</sub> | 16.1<br><sub>4,26,14,15,29</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>6,4,6,5,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 4.6<br><sub>5,4,4,3,11</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.3<br><sub>1,2,2,3,7</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.2 | 1.9 | 25.9 |
| Yaxel Lendeborg (GSW) | 99% | 32.7<br><sub>33,29,29,34,33</sub> | 17.2<br><sub>12,15,6,26,13</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 6.8<br><sub>8,5,2,6,4</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>3,4,6,4,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>2,1,0,2,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.7 | 2.7 | 28.7 |
| Stephen Curry (GSW) | 100% | 30.6<br><sub>33,-,34,31,-</sub> | 25.4<br><sub>40,-,19,31,-</sub> | 26.5 · – | 3.8<br><sub>4,-,7,2,-</sub> | 3.5 | 5.0<br><sub>3,-,7,6,-</sub> | 4.5 | 4.2<br><sub>8,-,2,6,-</sub> | 4.5 | 1.0 | 0.3 | 2.7 | 34.3 |
| Gui Santos (GSW) | 99% | 24.7<br><sub>22,25,27,24,27</sub> | 9.7<br><sub>6,16,12,2,18</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>2,2,4,5,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.7<br><sub>3,2,2,3,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>0,2,0,0,4</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.8 | 0.3 | 1.4 | 16.8 |
| Charles Bassey (GSW) | 92% | 24.3<br><sub>15,19,24,29,30</sub> | 10.8<br><sub>5,4,8,13,13</sub> |  | 8.8<br><sub>2,6,4,13,13</sub> |  | 1.7<br><sub>1,2,4,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 1.4 | 21.4 |
| Will Richard (GSW) | 86% | 19.3<br><sub>-,21,13,16,25</sub> | 5.5<br><sub>-,6,12,3,15</sub> |  | 2.4<br><sub>-,3,1,6,2</sub> |  | 1.2<br><sub>-,0,1,0,1</sub> |  | 0.7<br><sub>-,0,4,1,1</sub> |  | 0.9 | 0.2 | 0.7 | 9.2 |
| Brandon Williams (GSW) | 98% | 17.3<br><sub>15,17,18,19,16</sub> | 9.8<br><sub>22,11,12,11,4</sub> |  | 2.1<br><sub>1,3,0,3,1</sub> |  | 2.4<br><sub>0,1,2,2,3</sub> |  | 0.7<br><sub>3,1,0,0,0</sub> |  | 0.7 | 0.3 | 1.4 | 14.4 |
| Georges Niang (GSW) | 99% | 16.7<br><sub>16,14,14,17,15</sub> | 6.3<br><sub>7,2,2,2,11</sub> |  | 2.3<br><sub>1,3,1,1,2</sub> |  | 1.3<br><sub>2,0,3,3,3</sub> |  | 0.9<br><sub>1,0,0,0,1</sub> |  | 0.3 | 0.1 | 0.8 | 9.9 |
| Gary Payton II (GSW) | 98% | 16.5<br><sub>14,17,24,19,13</sub> | 6.0<br><sub>4,4,18,11,4</sub> |  | 3.0<br><sub>1,4,3,7,3</sub> |  | 1.5<br><sub>3,1,3,5,1</sub> |  | 0.5<br><sub>0,0,2,1,0</sub> |  | 0.9 | 0.2 | 0.8 | 10.5 |
| Al Horford (GSW) | 99% | 16.0<br><sub>5,15,22,18,-</sub> | 4.8<br><sub>0,5,9,2,-</sub> |  | 3.5<br><sub>0,0,6,3,-</sub> |  | 1.9<br><sub>0,1,4,1,-</sub> |  | 0.7<br><sub>0,1,3,0,-</sub> |  | 0.4 | 0.7 | 0.5 | 10.1 |
| LJ Cryer (GSW) | 52% | 13.1<br><sub>-,15,-,-,15</sub> | 6.0<br><sub>-,10,-,-,5</sub> |  | 1.2<br><sub>-,4,-,-,2</sub> |  | 1.2<br><sub>-,0,-,-,1</sub> |  | 1.0<br><sub>-,2,-,-,1</sub> |  | 0.3 | 0.1 | 0.6 | 8.5 |
| Graham Ike (GSW) | 64% | 12.3<br><sub>-,6,-,-,18</sub> | 4.7<br><sub>-,1,-,-,4</sub> |  | 2.7<br><sub>-,1,-,-,2</sub> |  | 1.6<br><sub>-,2,-,-,4</sub> |  | 0.2<br><sub>-,0,-,-,0</sub> |  | 0.5 | 0.4 | 0.6 | 9.0 |
| Malevy Leons (GSW) | 52% | 10.1<br><sub>-,7,-,-,14</sub> | 2.9<br><sub>-,6,-,-,2</sub> |  | 2.0<br><sub>-,0,-,-,3</sub> |  | 0.7<br><sub>-,1,-,-,0</sub> |  | 0.1<br><sub>-,1,-,-,0</sub> |  | 0.4 | 0.4 | 0.4 | 5.6 |
| Darius Garland (LAC) | 99% | 33.6<br><sub>38,23,27,37,-</sub> | 20.6<br><sub>28,10,16,18,-</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>4,1,2,3,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 8.0<br><sub>7,6,7,13,-</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>1,2,2,1,-</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.2 | 3.6 | 31.2 |
| Brandon Ingram (LAC) | 98% | 30.4<br><sub>41,26,9,30,24</sub> | 18.7<br><sub>22,12,5,22,6</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>6,4,4,3,3</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 3.9<br><sub>6,1,3,2,0</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>1,1,0,3,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.7 | 2.6 | 27.5 |
| Max Strus (LAC) | 99% | 28.6<br><sub>24,20,26,36,20</sub> | 10.2<br><sub>3,3,8,25,5</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>9,3,2,5,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>1,0,2,2,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>1,1,2,7,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.7 | 0.2 | 1.4 | 17.6 |
| Aaron Gordon (LAC) | 99% | 28.1<br><sub>-,-,-,-,23</sub> | 12.4<br><sub>-,-,-,-,13</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 5.4<br><sub>-,-,-,-,7</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>-,-,-,-,0</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 0.9 | 0.5 | 1.3 | 20.6 |
| Brook Lopez (LAC) | 99% | 26.1<br><sub>27,22,18,28,20</sub> | 12.9<br><sub>0,7,9,21,12</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 5.0<br><sub>2,3,2,8,0</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>2,0,2,1,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>0,1,3,3,4</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.7 | 1.0 | 1.2 | 19.7 |
| Kobe Sanders (LAC) | 96% | 23.2<br><sub>14,24,26,29,19</sub> | 8.5<br><sub>6,9,6,9,4</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>3,3,2,0,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>1,2,0,2,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.2<br><sub>2,3,0,1,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.2 | 1.2 | 12.9 |
| Baba Miller (LAC) | 80% | 22.7<br><sub>-,16,31,26,23</sub> | 10.1<br><sub>-,4,7,15,7</sub> |  | 3.9<br><sub>-,2,5,9,5</sub> |  | 2.4<br><sub>-,1,3,3,4</sub> |  | 0.6<br><sub>-,0,1,0,0</sub> |  | 0.8 | 0.6 | 1.4 | 16.4 |
| Yanic Konan Niederhauser (LAC) | 91% | 19.6<br><sub>-,-,20,-,20</sub> | 7.2<br><sub>-,-,9,-,10</sub> |  | 4.9<br><sub>-,-,7,-,6</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,1</sub> |  | 0.5 | 1.0 | 1.3 | 12.7 |
| Gradey Dick (LAC) | 67% | 18.2<br><sub>-,9,18,17,19</sub> | 7.8<br><sub>-,9,5,5,2</sub> |  | 3.3<br><sub>-,2,0,6,11</sub> |  | 1.1<br><sub>-,0,0,2,3</sub> |  | 0.8<br><sub>-,1,1,1,0</sub> |  | 0.7 | 0.1 | 0.8 | 12.2 |
| Jalen Pickett (LAC) | 48% | 17.3<br><sub>-,-,12,-,23</sub> | 6.1<br><sub>-,-,8,-,5</sub> |  | 2.0<br><sub>-,-,1,-,0</sub> |  | 3.0<br><sub>-,-,3,-,5</sub> |  | 0.8<br><sub>-,-,2,-,1</sub> |  | 0.4 | 0.1 | 1.0 | 11.2 |
| Cam Christie (LAC) | 58% | 11.7<br><sub>-,-,15,-,9</sub> | 4.7<br><sub>-,-,7,-,11</sub> |  | 1.7<br><sub>-,-,1,-,3</sub> |  | 0.9<br><sub>-,-,2,-,1</sub> |  | 0.4<br><sub>-,-,1,-,3</sub> |  | 0.5 | 0.1 | 0.6 | 7.3 |
| Nick Martinelli (LAC) | 63% | 11.5<br><sub>-,3,11,-,9</sub> | 4.5<br><sub>-,0,4,-,6</sub> |  | 2.8<br><sub>-,1,5,-,1</sub> |  | 1.0<br><sub>-,0,3,-,0</sub> |  | 0.3<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.2 | 0.6 | 8.3 |
| Zeke Nnaji (LAC) | 47% | 10.8<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.5 | 0.5 | 6.7 |

</details>

<details><summary>if Draymond Green plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 99% | 34.0<br><sub>30,31,37,34,33</sub> | 18.8<br><sub>4,26,14,15,29</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>6,4,6,5,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 4.9<br><sub>5,4,4,3,11</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>1,2,2,3,7</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.2 | 2.1 | 28.7 |
| Yaxel Lendeborg (GSW) | 99% | 32.4<br><sub>33,29,29,34,33</sub> | 19.5<br><sub>12,15,6,26,13</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 6.8<br><sub>8,5,2,6,4</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>3,4,6,4,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>2,1,0,2,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.7 | 2.8 | 30.9 |
| Charles Bassey (GSW) | 92% | 24.6<br><sub>15,19,24,29,30</sub> | 11.7<br><sub>5,4,8,13,13</sub> |  | 9.1<br><sub>2,6,4,13,13</sub> |  | 1.8<br><sub>1,2,4,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.0 | 1.5 | 22.6 |
| Gui Santos (GSW) | 99% | 24.2<br><sub>22,25,27,24,27</sub> | 11.1<br><sub>6,16,12,2,18</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>2,2,4,5,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.8<br><sub>3,2,2,3,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.2<br><sub>0,2,0,0,4</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.8 | 0.3 | 1.5 | 18.1 |
| Draymond Green (GSW) | 100% | 24.1<br><sub>32,25,-,-,-</sub> | 5.7<br><sub>10,0,-,-,-</sub> | 4.5 · – | 4.4<br><sub>4,2,-,-,-</sub> | 4.5 | 5.1<br><sub>7,5,-,-,-</sub> | 6.5 | 0.7<br><sub>1,0,-,-,-</sub> | 0.5 | 0.9 | 0.5 | 2.4 | 15.3 |
| Will Richard (GSW) | 86% | 20.8<br><sub>-,21,13,16,25</sub> | 6.7<br><sub>-,6,12,3,15</sub> |  | 2.6<br><sub>-,3,1,6,2</sub> |  | 1.3<br><sub>-,0,1,0,1</sub> |  | 0.8<br><sub>-,0,4,1,1</sub> |  | 0.9 | 0.2 | 0.8 | 10.6 |
| Brandon Williams (GSW) | 98% | 18.6<br><sub>15,17,18,19,16</sub> | 12.2<br><sub>22,11,12,11,4</sub> |  | 2.2<br><sub>1,3,0,3,1</sub> |  | 2.7<br><sub>0,1,2,2,3</sub> |  | 0.8<br><sub>3,1,0,0,0</sub> |  | 0.7 | 0.3 | 1.6 | 17.1 |
| Gary Payton II (GSW) | 98% | 17.5<br><sub>14,17,24,19,13</sub> | 7.2<br><sub>4,4,18,11,4</sub> |  | 3.1<br><sub>1,4,3,7,3</sub> |  | 1.6<br><sub>3,1,3,5,1</sub> |  | 0.5<br><sub>0,0,2,1,0</sub> |  | 1.0 | 0.2 | 0.9 | 11.8 |
| Georges Niang (GSW) | 99% | 16.4<br><sub>16,14,14,17,15</sub> | 7.1<br><sub>7,2,2,2,11</sub> |  | 2.3<br><sub>1,3,1,1,2</sub> |  | 1.3<br><sub>2,0,3,3,3</sub> |  | 1.0<br><sub>1,0,0,0,1</sub> |  | 0.3 | 0.1 | 0.8 | 10.6 |
| Al Horford (GSW) | 99% | 16.2<br><sub>5,15,22,18,-</sub> | 5.4<br><sub>0,5,9,2,-</sub> |  | 3.5<br><sub>0,0,6,3,-</sub> |  | 1.9<br><sub>0,1,4,1,-</sub> |  | 0.7<br><sub>0,1,3,0,-</sub> |  | 0.4 | 0.8 | 0.5 | 10.8 |
| LJ Cryer (GSW) | 52% | 15.0<br><sub>-,15,-,-,15</sub> | 7.4<br><sub>-,10,-,-,5</sub> |  | 1.3<br><sub>-,4,-,-,2</sub> |  | 1.5<br><sub>-,0,-,-,1</sub> |  | 1.2<br><sub>-,2,-,-,1</sub> |  | 0.3 | 0.1 | 0.7 | 10.2 |
| Graham Ike (GSW) | 64% | 11.6<br><sub>-,6,-,-,18</sub> | 4.8<br><sub>-,1,-,-,4</sub> |  | 2.6<br><sub>-,1,-,-,2</sub> |  | 1.6<br><sub>-,2,-,-,4</sub> |  | 0.2<br><sub>-,0,-,-,0</sub> |  | 0.5 | 0.4 | 0.6 | 9.0 |
| Malevy Leons (GSW) | 52% | 9.4<br><sub>-,7,-,-,14</sub> | 2.9<br><sub>-,6,-,-,2</sub> |  | 1.8<br><sub>-,0,-,-,3</sub> |  | 0.6<br><sub>-,1,-,-,0</sub> |  | 0.1<br><sub>-,1,-,-,0</sub> |  | 0.4 | 0.4 | 0.4 | 5.4 |
| Darius Garland (LAC) | 99% | 33.6<br><sub>38,23,27,37,-</sub> | 20.5<br><sub>28,10,16,18,-</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>4,1,2,3,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 7.9<br><sub>7,6,7,13,-</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>1,2,2,1,-</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.2 | 3.5 | 31.1 |
| Brandon Ingram (LAC) | 98% | 30.4<br><sub>41,26,9,30,24</sub> | 18.6<br><sub>22,12,5,22,6</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>6,4,4,3,3</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 3.9<br><sub>6,1,3,2,0</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>1,1,0,3,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.7 | 2.6 | 27.4 |
| Max Strus (LAC) | 99% | 28.6<br><sub>24,20,26,36,20</sub> | 10.1<br><sub>3,3,8,25,5</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>9,3,2,5,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>1,0,2,2,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>1,1,2,7,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.7 | 0.1 | 1.4 | 17.6 |
| Aaron Gordon (LAC) | 99% | 28.0<br><sub>-,-,-,-,23</sub> | 12.4<br><sub>-,-,-,-,13</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 5.4<br><sub>-,-,-,-,7</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>-,-,-,-,0</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 0.9 | 0.5 | 1.3 | 20.5 |
| Brook Lopez (LAC) | 99% | 26.1<br><sub>27,22,18,28,20</sub> | 12.8<br><sub>0,7,9,21,12</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 5.0<br><sub>2,3,2,8,0</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>2,0,2,1,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>0,1,3,3,4</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.7 | 1.0 | 1.2 | 19.6 |
| Kobe Sanders (LAC) | 96% | 23.2<br><sub>14,24,26,29,19</sub> | 8.4<br><sub>6,9,6,9,4</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>3,3,2,0,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>1,2,0,2,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.2<br><sub>2,3,0,1,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.2 | 1.2 | 12.9 |
| Baba Miller (LAC) | 80% | 22.6<br><sub>-,16,31,26,23</sub> | 10.0<br><sub>-,4,7,15,7</sub> |  | 3.8<br><sub>-,2,5,9,5</sub> |  | 2.5<br><sub>-,1,3,3,4</sub> |  | 0.6<br><sub>-,0,1,0,0</sub> |  | 0.8 | 0.6 | 1.4 | 16.3 |
| Yanic Konan Niederhauser (LAC) | 91% | 19.5<br><sub>-,-,20,-,20</sub> | 7.2<br><sub>-,-,9,-,10</sub> |  | 4.9<br><sub>-,-,7,-,6</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,1</sub> |  | 0.5 | 1.0 | 1.3 | 12.7 |
| Gradey Dick (LAC) | 67% | 18.2<br><sub>-,9,18,17,19</sub> | 7.7<br><sub>-,9,5,5,2</sub> |  | 3.3<br><sub>-,2,0,6,11</sub> |  | 1.1<br><sub>-,0,0,2,3</sub> |  | 0.8<br><sub>-,1,1,1,0</sub> |  | 0.7 | 0.1 | 0.8 | 12.1 |
| Jalen Pickett (LAC) | 48% | 17.2<br><sub>-,-,12,-,23</sub> | 6.0<br><sub>-,-,8,-,5</sub> |  | 2.0<br><sub>-,-,1,-,0</sub> |  | 3.0<br><sub>-,-,3,-,5</sub> |  | 0.8<br><sub>-,-,2,-,1</sub> |  | 0.4 | 0.1 | 1.0 | 11.1 |
| Cam Christie (LAC) | 58% | 11.7<br><sub>-,-,15,-,9</sub> | 4.7<br><sub>-,-,7,-,11</sub> |  | 1.7<br><sub>-,-,1,-,3</sub> |  | 0.9<br><sub>-,-,2,-,1</sub> |  | 0.4<br><sub>-,-,1,-,3</sub> |  | 0.5 | 0.1 | 0.6 | 7.3 |
| Nick Martinelli (LAC) | 63% | 11.7<br><sub>-,3,11,-,9</sub> | 4.6<br><sub>-,0,4,-,6</sub> |  | 2.9<br><sub>-,1,5,-,1</sub> |  | 1.0<br><sub>-,0,3,-,0</sub> |  | 0.3<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.2 | 0.6 | 8.5 |
| Zeke Nnaji (LAC) | 47% | 10.9<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.5 | 0.5 | 6.7 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-23/`._
