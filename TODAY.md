# NBA model · Fri 18 Dec 2026 (US date)

Updated **Sat 19 Dec, 04:38 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-18/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| BKN to win | ORL @ BKN | draftkings | 2.54 | 2.37 | 2.73 | 36.7% | 42.2% | 42.2% | +7.2% | -6.9% | 1.2% |
| WAS to win | NYK @ WAS | sportsbet | 3.42 | 3.25 | 3.75 | 26.7% | 30.8% | 30.8% | +5.4% | -8.8% | 0.5% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker PRA over 54.5 (55+) | PHX @ MIL | draftkings | 24.00 | 17.89 | 9.03 | 11.1% | 3.9% | 5.6% | +34.2% | +165.9% | 0.4% |
| Devin Booker PTS over 44.5 (45+) | PHX @ MIL | draftkings | 25.00 | 19.34 | 10.19 | 9.8% | 3.7% | 5.2% | +29.3% | +145.4% | 0.3% |
| Jalen Brunson PTS over 44.5 (45+) | NYK @ WAS | draftkings | 25.00 | 19.49 | 10.38 | 9.6% | 3.7% | 5.1% | +28.3% | +140.9% | 0.3% |
| Devin Booker PRA over 49.5 (50+) | PHX @ MIL | draftkings | 12.60 | 10.02 | 5.48 | 18.3% | 7.4% | 10.0% | +25.7% | +130.1% | 0.5% |
| Devin Booker PR over 49.5 (50+) | PHX @ MIL | draftkings | 25.00 | 20.28 | 11.38 | 8.8% | 3.7% | 4.9% | +23.2% | +119.6% | 0.2% |
| Devin Booker PTS over 39.5 (40+) | PHX @ MIL | draftkings | 12.60 | 10.32 | 5.87 | 17.0% | 7.4% | 9.7% | +22.1% | +114.8% | 0.5% |
| Devin Booker PR over 44.5 (45+) | PHX @ MIL | draftkings | 13.80 | 11.43 | 6.60 | 15.2% | 6.8% | 8.8% | +20.8% | +109.2% | 0.4% |
| Jalen Brunson PR over 49.5 (50+) | NYK @ WAS | draftkings | 24.00 | 20.37 | 12.18 | 8.2% | 3.9% | 4.9% | +17.9% | +97.1% | 0.2% |
| Jalen Brunson PR over 44.5 (45+) | NYK @ WAS | draftkings | 13.00 | 11.16 | 6.80 | 14.7% | 7.2% | 9.0% | +16.5% | +91.2% | 0.3% |
| Isaiah Jackson REB over 9.5 (10+) | LAC @ MIA | draftkings | 9.80 | 8.45 | 5.18 | 19.3% | 9.5% | 11.8% | +16.0% | +89.1% | 0.5% |
| Isaiah Jackson REB over 11.5 (12+) | LAC @ MIA | draftkings | 21.00 | 18.28 | 11.40 | 8.8% | 4.5% | 5.5% | +14.9% | +84.3% | 0.2% |
| Giannis Antetokounmpo PTS over 44.5 (45+) | LAC @ MIA | draftkings | 21.00 | 18.38 | 11.56 | 8.6% | 4.5% | 5.4% | +14.3% | +81.6% | 0.2% |
| Giannis Antetokounmpo PR over 59.5 (60+) | LAC @ MIA | draftkings | 18.80 | 16.45 | 10.35 | 9.7% | 5.0% | 6.1% | +14.2% | +81.6% | 0.2% |
| Giannis Antetokounmpo REB over 19.5 (20+) | LAC @ MIA | draftkings | 16.60 | 14.73 | 9.47 | 10.6% | 5.6% | 6.8% | +12.8% | +75.4% | 0.2% |
| Giannis Antetokounmpo PRA over 64.5 (65+) | LAC @ MIA | draftkings | 15.20 | 13.51 | 8.75 | 11.4% | 6.2% | 7.4% | +12.4% | +73.8% | 0.2% |
| Devin Booker PRA over 44.5 (45+) | PHX @ MIL | draftkings | 5.99 | 5.33 | 3.46 | 28.9% | 15.6% | 18.8% | +12.3% | +73.3% | 0.6% |
| Immanuel Quickley AST over 13.5 (14+) | GSW @ TOR | draftkings | 25.00 | 22.32 | 14.53 | 6.9% | 3.7% | 4.5% | +12.0% | +72.1% | 0.1% |
| Shai Gilgeous-Alexander AST over 9.5 (10+) | OKC @ CHA | draftkings | 15.60 | 13.97 | 9.13 | 10.9% | 6.0% | 7.2% | +11.7% | +70.8% | 0.2% |
| Immanuel Quickley AST over 11.5 (12+) | GSW @ TOR | draftkings | 10.50 | 9.46 | 6.25 | 16.0% | 8.9% | 10.6% | +11.0% | +67.9% | 0.3% |
| Giannis Antetokounmpo PR over 54.5 (55+) | LAC @ MIA | draftkings | 10.40 | 9.38 | 6.21 | 16.1% | 9.0% | 10.7% | +10.9% | +67.3% | 0.3% |
| Giannis Antetokounmpo PRA over 69.5 (70+) | LAC @ MIA | draftkings | 24.00 | 21.65 | 14.34 | 7.0% | 3.9% | 4.6% | +10.9% | +67.3% | 0.1% |
| Giannis Antetokounmpo PA over 49.5 (50+) | LAC @ MIA | draftkings | 15.60 | 14.10 | 9.39 | 10.7% | 6.0% | 7.1% | +10.6% | +66.2% | 0.2% |
| Brandon Miller PRA over 49.5 (50+) | OKC @ CHA | draftkings | 20.80 | 18.83 | 12.58 | 8.0% | 4.5% | 5.3% | +10.4% | +65.4% | 0.1% |
| Desmond Bane PA over 39.5 (40+) | ORL @ BKN | draftkings | 15.40 | 13.99 | 9.40 | 10.6% | 6.1% | 7.1% | +10.1% | +63.8% | 0.2% |
| Bam Adebayo PTS over 34.5 (35+) | LAC @ MIA | draftkings | 21.00 | 19.08 | 12.83 | 7.8% | 4.5% | 5.2% | +10.0% | +63.7% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Sam Hauser PRA over 14.5 (15+) | UTA @ BOS | draftkings | 3.52 | Payton Pritchard | 61.5% | 45.4% | +12.3% |
| Sam Hauser PTS over 9.5 (10+) | UTA @ BOS | draftkings | 3.48 | Payton Pritchard | 55.9% | 43.5% | +9.4% |
| MEM to win | HOU @ MEM | draftkings | 2.77 | Steven Adams | 38.3% | 42.5% | +8.2% |
| TOR to win | GSW @ TOR | draftkings | 2.14 | Collin Murray-Boyles | 53.3% | 58.7% | +8.2% |
| Sam Hauser PTS over 6.5 (7+) | UTA @ BOS | draftkings | 2.12 | Payton Pritchard | 79.8% | 69.1% | +7.2% |
| LAL to win | LAL @ MIN | draftkings | 2.34 | Jonathan Kuminga | 51.6% | 45.4% | +5.9% |
| Sam Hauser REB over 3.5 (4+) | UTA @ BOS | draftkings | 3.01 | Payton Pritchard | 58.1% | 46.1% | +5.7% |
| Sam Hauser PA over 7.5 (8+) | UTA @ BOS | draftkings | 1.95 | Payton Pritchard | 83.1% | 71.7% | +5.6% |
| Sam Hauser PRA over 9.5 (10+) | UTA @ BOS | draftkings | 1.78 | Payton Pritchard | 89.2% | 78.2% | +5.3% |
| Sam Hauser PR over 8.5 (9+) | UTA @ BOS | draftkings | 1.79 | Payton Pritchard | 87.6% | 77.1% | +5.0% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Svi Mykhailiuk 3PM under 1.5 | UTA @ BOS | draftkings | 2.20 | 2.03 | 1.40 | 71.2% | 42.5% | 49.2% | +8.4% | +56.6% | 1.7% |
| Dennis Schroder PA under 15.5 | OKC @ CHA | draftkings | 1.86 | 1.75 | 1.25 | 79.8% | 50.2% | 57.2% | +6.5% | +48.5% | 1.9% |
| Dennis Schroder AST under 4.5 | OKC @ CHA | draftkings | 1.94 | 1.84 | 1.33 | 75.2% | 48.1% | 54.5% | +5.9% | +46.1% | 1.6% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| OKC @ CHA | Sat 19 Dec 11:00 | 112.5–107.1 | OKC 65% | 1.54 / 2.84 | CHA +5.5 | 219.5 | CHA +4.5 covers 47%; o211.5 66% |
| LAC @ MIA | Sat 19 Dec 12:00 | 109.0–120.7 | LAC 20% | 4.97 / 1.25 | MIA -11.5 | 229.5 | MIA -11.5 covers 50%; o230.5 48% |
| NYK @ WAS | Sat 19 Dec 11:00 | 116.1–107.2 | NYK 73% | 1.36 / 3.75 | WAS +8.5 | 223.5 | WAS +7.5 covers 46%; o219.5 58% |
| UTA @ BOS | Sat 19 Dec 11:30 | 106.9–118.0 | UTA 22% | 4.63 / 1.28 | BOS -10.5 | 224.5 | BOS -12.5 covers 46%; o222.5 55% |
| ORL @ BKN | Sat 19 Dec 11:30 | 112.2–107.8 | ORL 62% | 1.60 / 2.66 | BKN +4.5 | 219.5 | BKN +4.5 covers 49%; o214.5 61% |
| CLE @ DET | Sat 19 Dec 11:30 | 110.8–112.7 | CLE 45% | 2.24 / 1.81 | DET -2.5 | 223.5 | DET -1.5 covers 52%; o222.5 52% |
| GSW @ TOR | Sat 19 Dec 11:00 | 107.9–109.2 | GSW 47% | 2.14 / 1.88 | TOR -1.5 | 217.5 | TOR +2.5 covers 59%; o224.5 34% |
| HOU @ MEM | Sat 19 Dec 12:00 | 114.5–110.3 | HOU 62% | 1.62 / 2.61 | MEM +4.5 | 224.5 | MEM +4.5 covers 50%; o221.5 56% |
| PHX @ MIL | Sat 19 Dec 12:00 | 117.3–106.7 | PHX 78% | 1.29 / 4.44 | MIL +10.5 | 223.5 | MIL +6.5 covers 39%; o226.5 44% |
| LAL @ MIN | Sat 19 Dec 12:00 | 111.2–110.6 | LAL 52% | 1.94 / 2.07 | MIN +1.5 | 221.5 | MIN -3.5 covers 40%; o224.5 44% |
| SAC @ NOP | Sat 19 Dec 12:00 | 112.6–117.4 | SAC 36% | 2.75 / 1.57 | NOP -4.5 | 229.5 | NOP -8.5 covers 40%; o230.5 49% |
| CHI @ SAS | Sat 19 Dec 12:00 | 110.9–117.5 | CHI 32% | 3.12 / 1.47 | SAS -6.5 | 228.5 | SAS -13.5 covers 31%; o223.5 60% |

### OKC @ CHA
Out: PJ Hall (CHA), Kon Knueppel (CHA), Liam McNeeley (CHA), Hannes Steinbach (CHA), Coby White (CHA), Alex Caruso (OKC), Chet Holmgren (OKC), Cason Wallace (OKC), Jalen Williams (OKC)

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 35.6<br><sub>36,38,33,36,30</sub> | 31.8<br><sub>33,23,25,32,27</sub> | 31.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>7,5,9,1,5</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 6.0<br><sub>8,13,2,4,5</sub> | 4.5<br><sub>o 60% · u 40%</sub> | 2.0<br><sub>2,1,3,0,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2 | 0.7 | 2.4 | 42.0 |
| Ajay Mitchell | 99% | 31.4<br><sub>31,36,32,35,26</sub> | 16.8<br><sub>13,17,25,14,16</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>2,2,3,5,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>4,6,4,3,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>1,1,1,1,1</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 1.3 | 0.3 | 1.7 | 24.4 |
| Jared McCain | 99% | 29.8<br><sub>27,33,34,30,29</sub> | 14.6<br><sub>12,21,20,17,16</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>0,3,1,2,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>1,3,1,3,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>2,4,2,4,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.2 | 1.2 | 19.1 |
| Aday Mara | 76% | 26.3<br><sub>21,26,25,33,31</sub> | 11.8<br><sub>12,14,10,17,21</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 7.9<br><sub>8,14,12,12,8</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>2,1,2,4,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.8 | 1.5 | 21.7 |
| Isaiah Hartenstein | 64% | 25.9<br><sub>26,30,29,-,-</sub> | 8.1<br><sub>2,8,10,-,-</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 8.7<br><sub>11,13,12,-,-</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>3,0,2,-,-</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 0.0<br><sub>0,0,0,-,-</sub> |  | 1.0 | 0.8 | 1.5 | 19.7 |
| Kenrich Williams | 99% | 25.0<br><sub>23,27,24,25,29</sub> | 9.1<br><sub>10,9,8,6,6</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>1,6,5,6,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>1,1,1,2,3</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>3,3,2,1,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.2 | 0.7 | 15.3 |
| Bennett Stirtz | 99% | 22.0<br><sub>20,10,23,24,24</sub> | 8.6<br><sub>6,12,20,11,6</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,1,3,3,3</sub> |  | 1.5<br><sub>1,0,1,1,4</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>0,4,3,3,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.2 | 0.6 | 12.2 |
| Jaylin Williams | 88% | 17.2<br><sub>-,-,-,15,21</sub> | 4.8<br><sub>-,-,-,4,0</sub> |  | 4.1<br><sub>-,-,-,5,8</sub> |  | 1.4<br><sub>-,-,-,1,2</sub> |  | 0.7<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.4 | 0.6 | 10.3 |
| Nique Clifford | 86% | 15.4<br><sub>11,-,8,3,23</sub> | 4.9<br><sub>2,-,0,0,11</sub> |  | 2.5<br><sub>5,-,1,0,7</sub> |  | 1.0<br><sub>1,-,0,0,1</sub> |  | 0.4<br><sub>0,-,0,0,1</sub> |  | 0.6 | 0.2 | 0.6 | 8.3 |
| Micah Peavy | 98% | 9.9<br><sub>17,10,1,-,-</sub> | 2.3<br><sub>0,0,0,-,-</sub> |  | 1.9<br><sub>5,2,0,-,-</sub> |  | 0.4<br><sub>1,1,0,-,-</sub> |  | 0.1<br><sub>0,0,0,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.6 |
| Nikola Topic | 86% | 9.9<br><sub>-,-,1,9,14</sub> | 3.4<br><sub>-,-,0,4,6</sub> |  | 1.2<br><sub>-,-,0,1,3</sub> |  | 1.6<br><sub>-,-,1,0,2</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.0 | 0.9 | 6.2 |
| Josh Dix | 63% | 9.8<br><sub>-,-,-,-,3</sub> | 2.4<br><sub>-,-,-,-,0</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.2 | 4.1 |
| Brooks Barnhizer | 58% | 6.0<br><sub>1,-,1,-,3</sub> | 1.7<br><sub>2,-,0,-,0</sub> |  | 1.4<br><sub>0,-,1,-,1</sub> |  | 0.4<br><sub>0,-,0,-,0</sub> |  | 0.0<br><sub>0,-,0,-,0</sub> |  | 0.2 | 0.1 | 0.2 | 3.5 |

</details>

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid | 99% | 35.0<br><sub>40,36,32,33,32</sub> | 19.6<br><sub>24,22,8,4,7</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 8.8<br><sub>14,8,14,9,6</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>1,2,1,3,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>3,4,2,0,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.7 | 2.8 | 31.1 |
| Brandon Miller | 99% | 34.4<br><sub>29,32,36,33,32</sub> | 23.9<br><sub>18,11,25,23,23</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>4,5,9,4,13</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 3.6<br><sub>2,3,1,4,6</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.4<br><sub>2,3,4,2,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.7 | 3.1 | 33.2 |
| Moussa Diabate | 93% | 31.4<br><sub>31,36,30,26,25</sub> | 10.8<br><sub>19,15,11,10,10</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 10.9<br><sub>11,9,10,16,10</sub> | 10.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>2,3,1,2,0</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.0 | 1.6 | 24.2 |
| Grayson Allen | 99% | 30.5<br><sub>35,34,27,29,28</sub> | 15.2<br><sub>13,15,10,16,7</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>4,2,5,0,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.4<br><sub>3,3,1,2,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.7<br><sub>2,2,2,4,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.3 | 1.9 | 22.1 |
| Grant Williams | 96% | 22.3<br><sub>19,19,19,22,20</sub> | 8.4<br><sub>0,11,2,8,6</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>4,0,4,0,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>1,0,4,0,1</sub> |  | 1.4<br><sub>0,3,0,2,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.5 | 0.5 | 1.1 | 13.6 |
| Dennis Schroder | 88% | 20.9<br><sub>16,15,21,12,18</sub> | 8.0<br><sub>8,1,12,2,5</sub> | 10.5 · –<br><sub>o 44% · u 56%</sub> | 2.4<br><sub>2,0,1,2,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 3.2<br><sub>1,2,2,4,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 0.7<br><sub>1,0,2,0,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.6 | 0.1 | 1.7 | 13.6 |
| Christian Anderson | 98% | 20.7<br><sub>9,7,21,16,19</sub> | 8.8<br><sub>3,2,10,12,14</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>0,0,4,3,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>0,0,1,2,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>1,0,2,4,4</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.6 | 0.3 | 1.3 | 13.7 |
| Ryan Kalkbrenner | 99% | 19.2<br><sub>11,13,13,18,21</sub> | 5.2<br><sub>0,2,2,5,7</sub> |  | 5.2<br><sub>2,5,2,3,10</sub> |  | 1.2<br><sub>2,1,0,3,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.0 | 0.8 | 11.6 |
| Sion James | 99% | 17.5<br><sub>13,15,8,4,3</sub> | 4.6<br><sub>4,3,0,0,0</sub> |  | 2.8<br><sub>2,4,1,1,0</sub> |  | 1.6<br><sub>0,0,1,0,0</sub> |  | 0.6<br><sub>0,1,0,0,0</sub> |  | 0.5 | 0.1 | 0.7 | 9.0 |
| Royce O'Neale | 38% | 17.3<br><sub>-,-,-,-,-</sub> | 5.3<br><sub>-,-,-,-,-</sub> |  | 3.1<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.6 | 9.5 |
| Tidjane Salaun | 67% | 14.0<br><sub>5,-,-,15,14</sub> | 5.6<br><sub>2,-,-,9,9</sub> |  | 3.6<br><sub>2,-,-,2,5</sub> |  | 0.6<br><sub>0,-,-,0,0</sub> |  | 0.8<br><sub>0,-,-,3,3</sub> |  | 0.3 | 0.3 | 0.6 | 9.7 |

</details>


### LAC @ MIA
Out: Bradley Beal (LAC), Aaron Gordon (LAC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland 3PM over 2.5 (3+) | LAC @ MIA | draftkings | 2.38 | 2.35 | 1.90 | 52.7% | 39.5% | 42.6% | +1.5% | +25.4% | 0.3% |
| Brook Lopez REB over 4.5 (5+) | LAC @ MIA | draftkings | 2.05 | 2.04 | 1.70 | 58.9% | 45.8% | 48.9% | +0.3% | +20.8% | 0.1% |
| Brook Lopez PR over 14.5 (15+) | LAC @ MIA | draftkings | 1.89 | 1.89 | 1.59 | 63.0% | 49.7% | 52.8% | +0.0% | +19.3% | 0.0% |

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram | 98% | 34.8<br><sub>-,37,35,41,26</sub> | 21.9<br><sub>-,35,18,22,12</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>-,4,4,6,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 4.5<br><sub>-,4,8,6,1</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.7<br><sub>-,2,2,1,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.6 | 3.2 | 32.1 |
| Darius Garland | 99% | 32.8<br><sub>20,32,34,38,23</sub> | 21.5<br><sub>8,16,22,28,10</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>3,2,1,4,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 6.8<br><sub>8,7,7,7,6</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>1,1,3,1,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.2 | 3.4 | 30.8 |
| Brook Lopez | 99% | 26.9<br><sub>29,26,23,27,22</sub> | 12.0<br><sub>26,1,7,0,7</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 5.4<br><sub>11,7,2,2,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>2,1,1,2,0</sub> |  | 1.5<br><sub>4,0,0,0,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.6 | 1.0 | 1.1 | 19.1 |
| Max Strus | 99% | 26.9<br><sub>28,24,21,24,20</sub> | 9.1<br><sub>3,10,5,3,3</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>5,4,4,9,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.7<br><sub>3,5,1,1,0</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>1,1,1,1,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.2 | 1.2 | 16.4 |
| Keaton Wagler | 99% | 25.3<br><sub>29,17,16,17,26</sub> | 12.9<br><sub>29,9,10,7,14</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>3,1,8,2,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>4,1,1,3,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>4,0,1,1,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.8 | 0.2 | 1.8 | 19.4 |
| Kobe Sanders | 91% | 22.6<br><sub>30,7,14,14,24</sub> | 8.1<br><sub>7,2,6,6,9</sub> | 9.5 · –<br><sub>o 44% · u 56%</sub> | 2.8<br><sub>5,1,1,3,3</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.9<br><sub>2,0,0,1,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.2<br><sub>1,0,2,2,3</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.8 | 0.2 | 1.0 | 12.8 |
| Isaiah Jackson | 99% | 22.4<br><sub>14,22,11,25,17</sub> | 9.5<br><sub>11,10,7,6,4</sub> | 6.5 · –<br><sub>o 56% · u 44%</sub> | 6.8<br><sub>5,4,3,6,7</sub> | 4.5<br><sub>o 60% · u 40%</sub> | 1.9<br><sub>2,1,0,2,3</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.1 | 1.3 | 18.1 |
| Baba Miller | 63% | 17.6<br><sub>18,-,14,-,16</sub> | 7.4<br><sub>4,-,16,-,4</sub> |  | 2.7<br><sub>6,-,2,-,2</sub> |  | 1.7<br><sub>2,-,0,-,1</sub> |  | 0.4<br><sub>1,-,0,-,0</sub> |  | 0.7 | 0.5 | 1.0 | 11.8 |
| Gradey Dick | 52% | 16.6<br><sub>11,-,-,-,9</sub> | 7.1<br><sub>2,-,-,-,9</sub> |  | 2.6<br><sub>2,-,-,-,2</sub> |  | 0.9<br><sub>1,-,-,-,0</sub> |  | 0.6<br><sub>0,-,-,-,1</sub> |  | 0.6 | 0.1 | 0.7 | 10.6 |
| Yanic Konan Niederhauser | 88% | 14.5<br><sub>-,-,-,-,-</sub> | 4.2<br><sub>-,-,-,-,-</sub> |  | 3.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.7 | 0.7 | 8.4 |
| Cam Christie | 52% | 11.4<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 6.5 |
| Nick Martinelli | 58% | 11.3<br><sub>-,-,-,-,3</sub> | 3.3<br><sub>-,-,-,-,0</sub> |  | 2.7<br><sub>-,-,-,-,1</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.2 | 0.5 | 6.7 |
| Jalen Pickett | 23% | 11.3<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 6.6 |
| Blake Wesley | 52% | 11.3<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.8 | 6.9 |

</details>

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Davion Mitchell | 99% | 36.2<br><sub>34,24,38,35,37</sub> | 14.6<br><sub>11,7,15,10,16</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>2,3,1,4,6</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 8.6<br><sub>8,5,7,14,10</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>1,1,1,2,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.3 | 2.7 | 26.2 |
| Bam Adebayo | 99% | 35.3<br><sub>34,23,31,35,38</sub> | 21.4<br><sub>20,20,11,30,30</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 9.7<br><sub>1,11,14,7,5</sub> | 8.5<br><sub>o 55% · u 45%</sub> | 3.8<br><sub>1,6,2,1,1</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>1,3,0,2,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.4 | 0.7 | 1.7 | 34.9 |
| Giannis Antetokounmpo | 91% | 34.3<br><sub>-,27,33,33,34</sub> | 28.6<br><sub>-,21,23,28,12</sub> | 26.5 · –<br><sub>o 51% · u 49%</sub> | 13.6<br><sub>-,4,16,13,20</sub> | 11.5<br><sub>o 57% · u 43%</sub> | 5.8<br><sub>-,7,7,10,3</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 0.5<br><sub>-,0,1,0,0</sub> |  | 1.0 | 1.1 | 3.2 | 48.0 |
| Pelle Larsson | 96% | 27.6<br><sub>29,23,-,28,30</sub> | 10.4<br><sub>14,10,-,7,8</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>6,1,-,2,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 3.0<br><sub>2,1,-,3,5</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0<br><sub>0,0,-,0,2</sub> |  | 1.0 | 0.2 | 1.8 | 16.6 |
| Klay Thompson | 98% | 23.9<br><sub>19,23,22,28,22</sub> | 12.4<br><sub>6,12,15,14,11</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>1,4,1,3,2</sub> |  | 1.9<br><sub>4,5,0,3,2</sub> |  | 2.4<br><sub>0,4,3,4,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.5 | 0.9 | 16.3 |
| Ryan Conwell | 98% | 21.7<br><sub>20,19,28,20,27</sub> | 9.1<br><sub>8,19,17,9,14</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>3,0,4,0,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.4<br><sub>1,1,0,2,1</sub> |  | 1.5<br><sub>2,5,4,2,4</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.2 | 1.1 | 12.6 |
| Andrew Wiggins | 99% | 19.6<br><sub>21,22,19,18,16</sub> | 8.1<br><sub>10,12,5,6,3</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>5,3,0,3,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>2,3,0,0,0</sub> |  | 1.0<br><sub>2,2,1,0,1</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 0.7 | 0.6 | 0.8 | 12.2 |
| Bobby Portis | 99% | 15.1<br><sub>17,21,15,15,16</sub> | 6.9<br><sub>11,10,12,3,6</sub> |  | 4.4<br><sub>6,5,7,4,4</sub> |  | 0.9<br><sub>0,0,0,0,1</sub> |  | 0.9<br><sub>1,2,4,1,2</sub> |  | 0.4 | 0.2 | 0.6 | 12.2 |
| Nikola Jovic | 88% | 11.7<br><sub>27,13,17,16,9</sub> | 4.8<br><sub>12,8,6,15,6</sub> |  | 2.2<br><sub>5,2,4,2,0</sub> |  | 1.5<br><sub>9,3,1,0,1</sub> |  | 0.6<br><sub>2,2,2,4,2</sub> |  | 0.3 | 0.2 | 0.6 | 8.4 |
| Dru Smith | 67% | 9.9<br><sub>3,23,10,13,10</sub> | 2.7<br><sub>0,6,0,3,0</sub> |  | 1.4<br><sub>0,4,1,2,1</sub> |  | 1.5<br><sub>0,6,0,0,4</sub> |  | 0.2<br><sub>0,0,0,1,0</sub> |  | 0.8 | 0.2 | 0.6 | 5.6 |
| Tim Hardaway Jr. | 25% | 8.5<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.8 |
| Myron Gardner | 63% | 8.5<br><sub>15,3,27,-,-</sub> | 2.7<br><sub>6,0,0,-,-</sub> |  | 1.9<br><sub>4,0,7,-,-</sub> |  | 0.6<br><sub>0,0,3,-,-</sub> |  | 0.2<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.3 |
| Simone Fontecchio | 43% | 8.0<br><sub>17,8,-,-,-</sub> | 4.0<br><sub>10,6,-,-,-</sub> |  | 1.5<br><sub>3,0,-,-,-</sub> |  | 0.6<br><sub>1,1,-,-,-</sub> |  | 0.5<br><sub>2,2,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 6.1 |
| Keshad Johnson | 52% | 6.0<br><sub>-,6,-,-,-</sub> | 2.7<br><sub>-,0,-,-,-</sub> |  | 1.4<br><sub>-,2,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.5 |
| Nick Richards | 38% | 5.7<br><sub>4,7,-,-,-</sub> | 2.5<br><sub>2,8,-,-,-</sub> |  | 2.2<br><sub>2,3,-,-,-</sub> |  | 0.2<br><sub>0,1,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.1 | 0.2 | 0.5 | 5.0 |
| Vladislav Goldin | 38% | 5.2<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.4 | 0.4 | 3.8 |
| Tre Donaldson | 36% | 5.0<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.9 | 2.5 |

</details>


### NYK @ WAS
Out: Justin Champagnie (WAS), Tristan Vukcevic (WAS), Jamir Watkins (WAS), Jordan Clarkson (NYK), Mohamed Diawara (NYK), Miles McBride (NYK)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Anthony Davis AST over 2.5 (3+) | NYK @ WAS | draftkings | 1.99 | 1.98 | 1.63 | 61.3% | 47.1% | 50.4% | +0.4% | +22.1% | 0.1% |

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 99% | 36.1<br><sub>38,37,37,36,39</sub> | 29.1<br><sub>37,22,24,17,25</sub> | 25.5 · –<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>3,1,3,3,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 7.2<br><sub>7,5,6,3,12</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>3,1,2,1,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.2 | 2.4 | 39.5 |
| OG Anunoby | 99% | 33.7<br><sub>-,-,26,31,34</sub> | 17.6<br><sub>-,-,21,17,20</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>-,-,8,5,10</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>-,-,1,3,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 2.4<br><sub>-,-,7,4,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.5 | 0.9 | 1.5 | 25.5 |
| Karl-Anthony Towns | 99% | 33.2<br><sub>33,38,31,28,36</sub> | 22.2<br><sub>20,33,15,17,16</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 13.3<br><sub>13,10,15,13,11</sub> | 12.5<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>2,6,1,2,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.7<br><sub>1,3,0,0,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.8 | 2.6 | 40.0 |
| Mikal Bridges | 99% | 33.1<br><sub>31,33,38,41,32</sub> | 13.8<br><sub>11,20,16,30,5</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>2,4,7,3,1</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>8,2,4,3,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>1,1,4,6,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.6 | 1.2 | 21.3 |
| Josh Hart | 99% | 32.0<br><sub>34,27,32,27,35</sub> | 9.9<br><sub>15,11,2,4,18</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 7.2<br><sub>8,2,5,7,4</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 5.0<br><sub>4,5,1,9,2</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.2<br><sub>3,1,0,0,5</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.3 | 0.2 | 1.3 | 22.1 |
| Landry Shamet | 99% | 30.2<br><sub>34,35,26,34,29</sub> | 11.2<br><sub>15,15,3,19,17</sub> | 11.5 · –<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>2,7,2,5,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>2,1,1,2,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.1<br><sub>3,4,1,5,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.8 | 0.2 | 0.8 | 16.1 |
| Tyler Kolek | 71% | 13.2<br><sub>-,-,17,12,9</sub> | 4.5<br><sub>-,-,11,3,2</sub> |  | 1.6<br><sub>-,-,1,2,0</sub> |  | 3.7<br><sub>-,-,4,4,3</sub> |  | 0.4<br><sub>-,-,1,0,0</sub> |  | 0.5 | 0.1 | 0.7 | 9.8 |
| James Wiseman | 80% | 11.9<br><sub>2,-,6,17,12</sub> | 4.5<br><sub>0,-,1,6,4</sub> |  | 4.1<br><sub>1,-,3,6,6</sub> |  | 0.6<br><sub>0,-,0,2,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.2 | 0.7 | 0.8 | 9.1 |
| Andre Drummond | 64% | 11.3<br><sub>13,10,12,-,-</sub> | 3.6<br><sub>6,0,2,-,-</sub> |  | 5.2<br><sub>5,1,5,-,-</sub> |  | 0.7<br><sub>1,0,0,-,-</sub> |  | 0.1<br><sub>0,0,0,-,-</sub> |  | 0.4 | 0.5 | 0.6 | 9.5 |
| Jose Alvarado | 80% | 11.2<br><sub>9,11,6,-,1</sub> | 4.0<br><sub>0,5,0,-,0</sub> |  | 1.3<br><sub>0,0,0,-,0</sub> |  | 1.9<br><sub>0,2,0,-,0</sub> |  | 0.5<br><sub>0,1,0,-,0</sub> |  | 0.6 | 0.1 | 0.6 | 7.2 |
| Dalton Knecht | 58% | 8.2<br><sub>-,3,-,4,12</sub> | 3.1<br><sub>-,0,-,0,7</sub> |  | 1.4<br><sub>-,0,-,0,1</sub> |  | 0.5<br><sub>-,0,-,1,0</sub> |  | 0.4<br><sub>-,0,-,0,1</sub> |  | 0.2 | 0.1 | 0.2 | 4.9 |
| Pacome Dadiet | 52% | 7.5<br><sub>-,4,-,2,-</sub> | 2.9<br><sub>-,0,-,0,-</sub> |  | 1.1<br><sub>-,0,-,0,-</sub> |  | 0.6<br><sub>-,0,-,0,-</sub> |  | 0.2<br><sub>-,0,-,0,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.6 |
| Jaden Akins | 30% | 7.1<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 0.9 |
| Tyler Nickel | 67% | 5.8<br><sub>6,-,-,-,1</sub> | 2.4<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.4<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.2 | 3.0 |

</details>

<details><summary>WAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Anthony Davis | 99% | 36.4<br><sub>40,33,32,33,38</sub> | 22.9<br><sub>37,15,12,25,31</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 11.9<br><sub>16,14,11,13,19</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>4,7,2,1,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.6<br><sub>0,0,0,0,1</sub> |  | 1.1 | 1.8 | 2.1 | 38.1 |
| AJ Dybantsa | 99% | 35.9<br><sub>35,35,35,34,32</sub> | 16.8<br><sub>22,16,12,15,19</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 7.8<br><sub>8,10,10,4,5</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>2,2,1,4,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>2,0,0,3,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.6 | 2.2 | 27.8 |
| Trae Young | 99% | 35.0<br><sub>35,33,34,31,36</sub> | 17.5<br><sub>15,26,16,17,17</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>2,5,1,3,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 9.4<br><sub>12,12,4,6,12</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>2,5,2,2,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.2 | 2.8 | 29.6 |
| Kyshawn George | 99% | 34.3<br><sub>38,36,33,31,29</sub> | 15.6<br><sub>19,17,12,5,9</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>3,8,7,9,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 4.2<br><sub>5,2,5,4,1</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>4,3,2,0,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 1.1 | 2.2 | 24.9 |
| Alex Sarr | 99% | 25.3<br><sub>19,29,27,31,18</sub> | 9.7<br><sub>2,6,13,17,5</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 5.8<br><sub>5,5,4,4,8</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>2,2,4,2,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>0,0,1,3,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.6 | 1.4 | 1.1 | 17.3 |
| Bilal Coulibaly | 99% | 22.3<br><sub>24,23,22,12,24</sub> | 6.5<br><sub>7,5,7,0,6</sub> | 5.5 · –<br><sub>o 54% · u 46%</sub> | 3.2<br><sub>3,2,2,1,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.2<br><sub>0,1,0,1,1</sub> |  | 0.8<br><sub>1,1,1,0,0</sub> |  | 0.8 | 0.6 | 0.9 | 11.0 |
| Will Riley | 98% | 18.3<br><sub>22,15,20,18,28</sub> | 7.0<br><sub>10,5,6,5,15</sub> |  | 2.0<br><sub>2,2,1,1,1</sub> |  | 1.2<br><sub>2,1,0,2,0</sub> |  | 0.7<br><sub>1,1,2,1,1</sub> |  | 0.5 | 0.1 | 0.8 | 10.2 |
| Tre Johnson | 98% | 14.2<br><sub>15,20,15,19,6</sub> | 5.8<br><sub>0,11,10,8,0</sub> |  | 1.3<br><sub>1,1,1,2,0</sub> |  | 0.7<br><sub>0,0,1,1,0</sub> |  | 0.8<br><sub>0,3,2,2,0</sub> |  | 0.3 | 0.1 | 0.5 | 7.8 |
| Khris Middleton | 93% | 14.1<br><sub>12,16,21,5,13</sub> | 4.0<br><sub>3,5,2,1,3</sub> |  | 2.1<br><sub>2,3,6,0,0</sub> |  | 1.3<br><sub>0,2,3,0,1</sub> |  | 0.4<br><sub>1,0,0,0,1</sub> |  | 0.4 | 0.1 | 0.8 | 7.3 |
| Bub Carrington | 58% | 14.0<br><sub>-,-,-,17,14</sub> | 4.4<br><sub>-,-,-,5,9</sub> |  | 1.5<br><sub>-,-,-,0,4</sub> |  | 1.7<br><sub>-,-,-,0,1</sub> |  | 0.6<br><sub>-,-,-,1,3</sub> |  | 0.3 | 0.1 | 0.9 | 7.6 |
| Deandre Ayton | 52% | 9.6<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 3.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 6.0 |
| Anthony Gill | 25% | 6.6<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |
| Tre Mann | 48% | 5.8<br><sub>-,-,-,3,-</sub> | 2.1<br><sub>-,-,-,0,-</sub> |  | 0.8<br><sub>-,-,-,1,-</sub> |  | 0.6<br><sub>-,-,-,1,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.5 |

</details>


### UTA @ BOS
Out: Devin Carter (BOS), Josh Green (UTA), Darryn Peterson (UTA)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jusuf Nurkic PTS over 6.5 (7+) | UTA @ BOS | draftkings | 1.91 | 1.90 | 1.57 | 63.7% | 49.3% | 52.7% | +0.6% | +21.7% | 0.2% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 106.9–118.0 | UTA 22% | 4.63 / 1.28 | BOS -10.5 | 224.5 | BOS -12.5 covers 46%; o222.5 55% |
| Expected (weighted by chance each plays) | 107.1–118.8 | UTA 19% | 5.16 / 1.24 | BOS -11.5 | 225.5 | BOS -12.5 covers 47%; o222.5 57% |
| if Baylor Scheierman plays | 106.8–118.8 | UTA 20% | 5.11 / 1.24 | BOS -11.5 | 225.5 | BOS -12.5 covers 48%; o222.5 57% |
| if Payton Pritchard plays | 107.3–119.1 | UTA 20% | 5.02 / 1.25 | BOS -11.5 | 226.5 | BOS -12.5 covers 48%; o222.5 58% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Baylor Scheierman (BOS) | Questionable | 55% | 26.6 | 10.6 | 5.9 | 2.6 | 1.9 | 1.1 | 0.1 | 1.1 | 19.1 | full tables below |
| Payton Pritchard (BOS) | Questionable | 55% | 28.0 | 14.5 | 3.2 | 4.5 | 2.3 | 0.7 | 0.1 | 1.2 | 22.2 | full tables below |

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 35.1<br><sub>36,36,32,38,28</sub> | 18.6<br><sub>22,26,12,25,17</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>5,4,2,2,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>7,13,8,8,2</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>1,4,0,3,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.8 | 0.2 | 3.0 | 28.4 |
| Lauri Markkanen | 98% | 31.2<br><sub>-,29,23,35,26</sub> | 17.3<br><sub>-,24,9,19,11</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>-,5,4,5,6</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>-,0,2,0,2</sub> |  | 2.3<br><sub>-,3,0,4,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.4 | 1.6 | 25.1 |
| Ace Bailey | 99% | 30.5<br><sub>32,36,18,33,30</sub> | 12.8<br><sub>23,14,8,17,14</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>5,2,3,3,1</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>2,1,0,2,1</sub> |  | 1.7<br><sub>2,2,0,3,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.7 | 1.5 | 19.1 |
| Brice Sensabaugh | 99% | 23.5<br><sub>34,24,30,22,25</sub> | 11.6<br><sub>19,13,35,6,13</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>4,3,9,6,13</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>0,3,0,0,0</sub> |  | 1.7<br><sub>3,3,6,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.6 | 0.2 | 1.5 | 17.2 |
| Jusuf Nurkic | 96% | 22.9<br><sub>19,22,25,21,22</sub> | 8.7<br><sub>6,8,15,2,6</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 8.4<br><sub>8,11,11,9,5</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>7,6,6,6,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 0.5<br><sub>0,0,1,0,0</sub> | 0.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.5 | 1.9 | 21.7 |
| Jaren Jackson Jr. | 98% | 19.5<br><sub>-,-,-,17,16</sub> | 10.8<br><sub>-,-,-,13,12</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>-,-,-,4,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>-,-,-,2,1</sub> |  | 1.0<br><sub>-,-,-,1,1</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 0.7 | 0.8 | 1.6 | 15.8 |
| Svi Mykhailiuk | 80% | 19.4<br><sub>-,-,18,25,21</sub> | 6.6<br><sub>-,-,9,6,3</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>-,-,0,1,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>-,-,1,2,2</sub> |  | 1.1<br><sub>-,-,3,0,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.4 | 0.1 | 0.8 | 10.0 |
| Jaxson Hayes | 97% | 19.2<br><sub>26,26,19,21,16</sub> | 7.1<br><sub>18,19,5,16,2</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 4.7<br><sub>9,2,9,3,2</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.2<br><sub>2,4,1,2,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.6 | 0.9 | 13.0 |
| Isaiah Collier | 52% | 14.5<br><sub>18,-,10,-,16</sub> | 5.5<br><sub>11,-,3,-,5</sub> |  | 1.9<br><sub>4,-,1,-,1</sub> |  | 3.5<br><sub>5,-,5,-,4</sub> |  | 0.3<br><sub>2,-,1,-,0</sub> |  | 0.5 | 0.1 | 1.2 | 10.8 |
| Cam Thomas | 96% | 13.6<br><sub>14,18,9,12,16</sub> | 6.8<br><sub>4,8,7,10,7</sub> |  | 1.4<br><sub>2,4,1,2,2</sub> |  | 1.9<br><sub>3,3,1,2,7</sub> |  | 0.7<br><sub>1,0,1,2,0</sub> |  | 0.3 | 0.1 | 0.9 | 10.1 |
| Josh Okogie | 99% | 12.3<br><sub>13,6,14,6,11</sub> | 3.2<br><sub>2,0,0,0,5</sub> |  | 1.8<br><sub>0,0,2,1,2</sub> |  | 0.7<br><sub>3,0,3,2,0</sub> |  | 0.3<br><sub>0,0,0,0,1</sub> |  | 0.5 | 0.2 | 0.5 | 5.8 |
| Kyle Filipowski | 76% | 11.0<br><sub>16,8,5,-,7</sub> | 5.2<br><sub>10,2,7,-,1</sub> |  | 3.5<br><sub>7,2,1,-,0</sub> |  | 1.1<br><sub>0,0,1,-,0</sub> |  | 0.4<br><sub>1,0,1,-,0</sub> |  | 0.3 | 0.2 | 0.7 | 9.7 |
| Mo Bamba | 63% | 10.9<br><sub>3,-,5,-,6</sub> | 3.5<br><sub>0,-,2,-,0</sub> |  | 3.3<br><sub>0,-,1,-,0</sub> |  | 0.5<br><sub>0,-,1,-,0</sub> |  | 0.2<br><sub>0,-,0,-,0</sub> |  | 0.2 | 0.5 | 0.4 | 7.2 |

</details>

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 37.0<br><sub>37,41,38,-,40</sub> | 31.1<br><sub>33,14,36,-,36</sub> | 27.5 · –<br><sub>o 51% · u 49%</sub> | 8.7<br><sub>10,18,6,-,7</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 7.2<br><sub>3,7,11,-,6</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>7,0,5,-,4</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.5 | 0.7 | 3.4 | 47.0 |
| Derrick White | 96% | 34.0<br><sub>32,36,36,31,-</sub> | 18.4<br><sub>16,19,22,23,-</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>1,4,0,4,-</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 6.1<br><sub>5,2,4,9,-</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.7<br><sub>2,4,3,3,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.8 | 1.6 | 28.6 |
| Paul George | 71% | 33.0<br><sub>34,37,-,25,-</sub> | 20.6<br><sub>9,22,-,10,-</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>5,6,-,3,-</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>3,5,-,6,-</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 3.0<br><sub>1,4,-,2,-</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.1 | 0.5 | 2.6 | 30.4 |
| Sam Hauser | 99% | 28.3<br><sub>13,13,30,22,34</sub> | 10.9<br><sub>3,2,16,14,13</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>2,3,3,1,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>1,0,3,4,1</sub> |  | 2.4<br><sub>1,0,4,4,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.3 | 0.5 | 16.9 |
| Neemias Queta | 99% | 27.3<br><sub>27,22,-,27,28</sub> | 12.6<br><sub>8,7,-,17,18</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 9.2<br><sub>6,5,-,7,11</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>3,3,-,4,6</sub> |  | 0.2<br><sub>1,1,-,1,0</sub> |  | 0.8 | 1.3 | 1.6 | 24.5 |
| Mitchell Robinson | 99% | 23.1<br><sub>21,26,28,-,20</sub> | 6.1<br><sub>7,6,7,-,9</sub> | 5.5 · –<br><sub>o 52% · u 48%</sub> | 8.6<br><sub>15,6,7,-,5</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 0.9<br><sub>0,0,0,-,2</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 1.0 | 1.3 | 0.9 | 15.6 |
| Jordan Walsh | 91% | 22.5<br><sub>13,9,13,18,25</sub> | 7.9<br><sub>2,3,5,11,12</sub> |  | 4.5<br><sub>0,0,3,5,4</sub> |  | 0.9<br><sub>0,1,1,0,0</sub> |  | 1.1<br><sub>0,1,1,3,2</sub> |  | 0.8 | 0.4 | 0.6 | 13.3 |
| Mike Conley | 64% | 21.1<br><sub>-,-,15,10,28</sub> | 7.4<br><sub>-,-,6,0,12</sub> |  | 2.4<br><sub>-,-,1,1,4</sub> |  | 4.2<br><sub>-,-,5,5,8</sub> |  | 1.2<br><sub>-,-,2,0,0</sub> |  | 1.1 | 0.2 | 0.9 | 14.1 |
| Hugo Gonzalez | 88% | 18.9<br><sub>12,-,17,28,11</sub> | 5.5<br><sub>11,-,3,6,0</sub> |  | 4.1<br><sub>1,-,6,8,2</sub> |  | 1.0<br><sub>0,-,0,2,0</sub> |  | 0.6<br><sub>2,-,0,0,0</sub> |  | 0.7 | 0.4 | 0.7 | 10.7 |
| Ron Harper Jr. | 67% | 16.7<br><sub>-,-,13,20,17</sub> | 6.0<br><sub>-,-,6,6,5</sub> |  | 2.1<br><sub>-,-,1,2,1</sub> |  | 1.0<br><sub>-,-,0,1,2</sub> |  | 0.9<br><sub>-,-,2,2,1</sub> |  | 0.7 | 0.3 | 0.4 | 9.0 |
| Luka Garza | 63% | 15.4<br><sub>-,-,17,21,-</sub> | 6.7<br><sub>-,-,2,20,-</sub> |  | 3.2<br><sub>-,-,3,1,-</sub> |  | 1.2<br><sub>-,-,1,3,-</sub> |  | 0.7<br><sub>-,-,0,3,-</sub> |  | 0.4 | 0.5 | 0.7 | 11.2 |
| Chris Cenac Jr. | 26% | 10.1<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 3.0<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.7 | 7.1 |

</details>

<details><summary>if Payton Pritchard plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | 99% | 35.7<br><sub>37,41,38,-,40</sub> | 28.6<br><sub>33,14,36,-,36</sub> | 27.5 · –<br><sub>o 51% · u 49%</sub> | 8.4<br><sub>10,18,6,-,7</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 6.8<br><sub>3,7,11,-,6</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>7,0,5,-,4</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.6 | 3.0 | 43.7 |
| Derrick White (BOS) | 96% | 32.0<br><sub>32,36,36,31,-</sub> | 15.8<br><sub>16,19,22,23,-</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>1,4,0,4,-</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>5,2,4,9,-</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.5<br><sub>2,4,3,3,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.9 | 1.3 | 24.9 |
| Paul George (BOS) | 71% | 31.0<br><sub>34,37,-,25,-</sub> | 18.8<br><sub>9,22,-,10,-</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>5,6,-,3,-</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>3,5,-,6,-</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.9<br><sub>1,4,-,2,-</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.0 | 0.5 | 2.2 | 27.8 |
| Payton Pritchard (BOS) | 100% | 28.0<br><sub>33,27,-,-,-</sub> | 14.5<br><sub>20,7,-,-,-</sub> | 14.5 · – | 3.2<br><sub>2,1,-,-,-</sub> | 2.5 | 4.5<br><sub>5,2,-,-,-</sub> | 3.5 | 2.3<br><sub>2,1,-,-,-</sub> | 2.5 | 0.7 | 0.1 | 1.2 | 22.2 |
| Neemias Queta (BOS) | 99% | 25.5<br><sub>27,22,-,27,28</sub> | 11.9<br><sub>8,7,-,17,18</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 8.6<br><sub>6,5,-,7,11</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>3,3,-,4,6</sub> |  | 0.2<br><sub>1,1,-,1,0</sub> |  | 0.7 | 1.2 | 1.4 | 22.9 |
| Sam Hauser (BOS) | 99% | 23.9<br><sub>13,13,30,22,34</sub> | 9.4<br><sub>3,2,16,14,13</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>2,3,3,1,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>1,0,3,4,1</sub> |  | 1.9<br><sub>1,0,4,4,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.6 | 0.2 | 0.5 | 14.5 |
| Mitchell Robinson (BOS) | 99% | 21.0<br><sub>21,26,28,-,20</sub> | 5.6<br><sub>7,6,7,-,9</sub> | 5.5 · –<br><sub>o 52% · u 48%</sub> | 7.6<br><sub>15,6,7,-,5</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 0.8<br><sub>0,0,0,-,2</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.9 | 1.2 | 0.8 | 14.0 |
| Jordan Walsh (BOS) | 91% | 17.6<br><sub>13,9,13,18,25</sub> | 6.2<br><sub>2,3,5,11,12</sub> |  | 3.6<br><sub>0,0,3,5,4</sub> |  | 0.7<br><sub>0,1,1,0,0</sub> |  | 0.8<br><sub>0,1,1,3,2</sub> |  | 0.7 | 0.3 | 0.5 | 10.6 |
| Mike Conley (BOS) | 64% | 15.9<br><sub>-,-,15,10,28</sub> | 5.8<br><sub>-,-,6,0,12</sub> |  | 1.8<br><sub>-,-,1,1,4</sub> |  | 3.2<br><sub>-,-,5,5,8</sub> |  | 0.9<br><sub>-,-,2,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 10.8 |
| Hugo Gonzalez (BOS) | 88% | 15.2<br><sub>12,-,17,28,11</sub> | 4.5<br><sub>11,-,3,6,0</sub> |  | 3.4<br><sub>1,-,6,8,2</sub> |  | 0.8<br><sub>0,-,0,2,0</sub> |  | 0.4<br><sub>2,-,0,0,0</sub> |  | 0.6 | 0.3 | 0.6 | 8.7 |
| Ron Harper Jr. (BOS) | 67% | 13.1<br><sub>-,-,13,20,17</sub> | 5.2<br><sub>-,-,6,6,5</sub> |  | 1.6<br><sub>-,-,1,2,1</sub> |  | 0.8<br><sub>-,-,0,1,2</sub> |  | 0.8<br><sub>-,-,2,2,1</sub> |  | 0.6 | 0.2 | 0.3 | 7.6 |
| Luka Garza (BOS) | 63% | 12.1<br><sub>-,-,17,21,-</sub> | 5.7<br><sub>-,-,2,20,-</sub> |  | 2.5<br><sub>-,-,3,1,-</sub> |  | 1.0<br><sub>-,-,1,3,-</sub> |  | 0.5<br><sub>-,-,0,3,-</sub> |  | 0.3 | 0.4 | 0.5 | 9.3 |
| Chris Cenac Jr. (BOS) | 26% | 7.6<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.3 |
| Keyonte George (UTA) | 99% | 35.1<br><sub>36,36,32,38,28</sub> | 18.8<br><sub>22,26,12,25,17</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>5,4,2,2,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 6.1<br><sub>7,13,8,8,2</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>1,4,0,3,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.8 | 0.2 | 3.0 | 28.5 |
| Lauri Markkanen (UTA) | 98% | 31.2<br><sub>-,29,23,35,26</sub> | 17.4<br><sub>-,24,9,19,11</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>-,5,4,5,6</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>-,0,2,0,2</sub> |  | 2.3<br><sub>-,3,0,4,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.4 | 1.6 | 25.2 |
| Ace Bailey (UTA) | 99% | 30.5<br><sub>32,36,18,33,30</sub> | 12.8<br><sub>23,14,8,17,14</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>5,2,3,3,1</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>2,1,0,2,1</sub> |  | 1.7<br><sub>2,2,0,3,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.7 | 1.5 | 19.2 |
| Brice Sensabaugh (UTA) | 99% | 23.5<br><sub>34,24,30,22,25</sub> | 11.7<br><sub>19,13,35,6,13</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>4,3,9,6,13</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>0,3,0,0,0</sub> |  | 1.7<br><sub>3,3,6,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.6 | 0.2 | 1.5 | 17.4 |
| Jusuf Nurkic (UTA) | 96% | 22.9<br><sub>19,22,25,21,22</sub> | 8.7<br><sub>6,8,15,2,6</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 8.4<br><sub>8,11,11,9,5</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>7,6,6,6,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 0.5<br><sub>0,0,1,0,0</sub> | 0.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.5 | 1.9 | 21.7 |
| Jaren Jackson Jr. (UTA) | 98% | 19.5<br><sub>-,-,-,17,16</sub> | 10.9<br><sub>-,-,-,13,12</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>-,-,-,4,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>-,-,-,2,1</sub> |  | 1.0<br><sub>-,-,-,1,1</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 0.7 | 0.8 | 1.6 | 15.9 |
| Jaxson Hayes (UTA) | 97% | 19.3<br><sub>26,26,19,21,16</sub> | 7.2<br><sub>18,19,5,16,2</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 4.7<br><sub>9,2,9,3,2</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.2<br><sub>2,4,1,2,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.6 | 0.9 | 13.1 |
| Svi Mykhailiuk (UTA) | 80% | 19.3<br><sub>-,-,18,25,21</sub> | 6.6<br><sub>-,-,9,6,3</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>-,-,0,1,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>-,-,1,2,2</sub> |  | 1.1<br><sub>-,-,3,0,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.4 | 0.1 | 0.8 | 10.0 |
| Isaiah Collier (UTA) | 52% | 14.5<br><sub>18,-,10,-,16</sub> | 5.5<br><sub>11,-,3,-,5</sub> |  | 1.9<br><sub>4,-,1,-,1</sub> |  | 3.5<br><sub>5,-,5,-,4</sub> |  | 0.3<br><sub>2,-,1,-,0</sub> |  | 0.5 | 0.1 | 1.2 | 10.9 |
| Cam Thomas (UTA) | 96% | 13.7<br><sub>14,18,9,12,16</sub> | 6.8<br><sub>4,8,7,10,7</sub> |  | 1.4<br><sub>2,4,1,2,2</sub> |  | 1.9<br><sub>3,3,1,2,7</sub> |  | 0.7<br><sub>1,0,1,2,0</sub> |  | 0.3 | 0.1 | 0.9 | 10.2 |
| Josh Okogie (UTA) | 99% | 12.4<br><sub>13,6,14,6,11</sub> | 3.2<br><sub>2,0,0,0,5</sub> |  | 1.8<br><sub>0,0,2,1,2</sub> |  | 0.7<br><sub>3,0,3,2,0</sub> |  | 0.2<br><sub>0,0,0,0,1</sub> |  | 0.5 | 0.2 | 0.5 | 5.7 |
| Kyle Filipowski (UTA) | 76% | 11.0<br><sub>16,8,5,-,7</sub> | 5.2<br><sub>10,2,7,-,1</sub> |  | 3.5<br><sub>7,2,1,-,0</sub> |  | 1.1<br><sub>0,0,1,-,0</sub> |  | 0.4<br><sub>1,0,1,-,0</sub> |  | 0.3 | 0.2 | 0.7 | 9.8 |
| Mo Bamba (UTA) | 63% | 10.9<br><sub>3,-,5,-,6</sub> | 3.4<br><sub>0,-,2,-,0</sub> |  | 3.3<br><sub>0,-,1,-,0</sub> |  | 0.5<br><sub>0,-,1,-,0</sub> |  | 0.2<br><sub>0,-,0,-,0</sub> |  | 0.2 | 0.6 | 0.4 | 7.2 |

</details>

<details><summary>if Baylor Scheierman plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | 99% | 36.5<br><sub>37,41,38,-,40</sub> | 31.1<br><sub>33,14,36,-,36</sub> | 27.5 · –<br><sub>o 51% · u 49%</sub> | 8.6<br><sub>10,18,6,-,7</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 7.2<br><sub>3,7,11,-,6</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>7,0,5,-,4</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.4 | 0.6 | 3.2 | 46.9 |
| Derrick White (BOS) | 96% | 32.8<br><sub>32,36,36,31,-</sub> | 16.4<br><sub>16,19,22,23,-</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>1,4,0,4,-</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 5.8<br><sub>5,2,4,9,-</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.5<br><sub>2,4,3,3,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.8 | 1.4 | 26.1 |
| Paul George (BOS) | 71% | 31.6<br><sub>34,37,-,25,-</sub> | 19.0<br><sub>9,22,-,10,-</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>5,6,-,3,-</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 4.2<br><sub>3,5,-,6,-</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.9<br><sub>1,4,-,2,-</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.0 | 0.4 | 2.3 | 28.4 |
| Baylor Scheierman (BOS) | 100% | 26.6<br><sub>19,28,30,26,30</sub> | 10.6<br><sub>2,14,12,25,14</sub> | 6.5 · – | 5.9<br><sub>2,10,5,14,7</sub> | 3.5 | 2.6<br><sub>2,2,3,5,2</sub> |  | 1.9<br><sub>0,4,4,5,2</sub> | 1.5 | 1.1 | 0.1 | 1.1 | 19.1 |
| Neemias Queta (BOS) | 99% | 26.2<br><sub>27,22,-,27,28</sub> | 11.8<br><sub>8,7,-,17,18</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 8.6<br><sub>6,5,-,7,11</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>3,3,-,4,6</sub> |  | 0.2<br><sub>1,1,-,1,0</sub> |  | 0.7 | 1.2 | 1.6 | 22.9 |
| Sam Hauser (BOS) | 99% | 25.0<br><sub>13,13,30,22,34</sub> | 9.8<br><sub>3,2,16,14,13</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>2,3,3,1,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>1,0,3,4,1</sub> |  | 2.0<br><sub>1,0,4,4,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.3 | 0.5 | 15.1 |
| Mitchell Robinson (BOS) | 99% | 21.4<br><sub>21,26,28,-,20</sub> | 5.8<br><sub>7,6,7,-,9</sub> | 5.5 · –<br><sub>o 52% · u 48%</sub> | 7.8<br><sub>15,6,7,-,5</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 0.8<br><sub>0,0,0,-,2</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.9 | 1.2 | 0.8 | 14.5 |
| Jordan Walsh (BOS) | 91% | 19.2<br><sub>13,9,13,18,25</sub> | 6.8<br><sub>2,3,5,11,12</sub> |  | 3.9<br><sub>0,0,3,5,4</sub> |  | 0.8<br><sub>0,1,1,0,0</sub> |  | 0.9<br><sub>0,1,1,3,2</sub> |  | 0.7 | 0.4 | 0.5 | 11.6 |
| Mike Conley (BOS) | 64% | 17.5<br><sub>-,-,15,10,28</sub> | 6.0<br><sub>-,-,6,0,12</sub> |  | 2.0<br><sub>-,-,1,1,4</sub> |  | 3.8<br><sub>-,-,5,5,8</sub> |  | 1.0<br><sub>-,-,2,0,0</sub> |  | 0.9 | 0.2 | 0.8 | 11.8 |
| Hugo Gonzalez (BOS) | 88% | 16.0<br><sub>12,-,17,28,11</sub> | 4.7<br><sub>11,-,3,6,0</sub> |  | 3.5<br><sub>1,-,6,8,2</sub> |  | 0.9<br><sub>0,-,0,2,0</sub> |  | 0.5<br><sub>2,-,0,0,0</sub> |  | 0.6 | 0.4 | 0.6 | 9.1 |
| Ron Harper Jr. (BOS) | 67% | 13.9<br><sub>-,-,13,20,17</sub> | 5.3<br><sub>-,-,6,6,5</sub> |  | 1.7<br><sub>-,-,1,2,1</sub> |  | 0.8<br><sub>-,-,0,1,2</sub> |  | 0.8<br><sub>-,-,2,2,1</sub> |  | 0.6 | 0.2 | 0.4 | 7.8 |
| Luka Garza (BOS) | 63% | 12.5<br><sub>-,-,17,21,-</sub> | 5.9<br><sub>-,-,2,20,-</sub> |  | 2.6<br><sub>-,-,3,1,-</sub> |  | 1.1<br><sub>-,-,1,3,-</sub> |  | 0.6<br><sub>-,-,0,3,-</sub> |  | 0.3 | 0.4 | 0.6 | 9.6 |
| Chris Cenac Jr. (BOS) | 26% | 8.3<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.6 | 5.8 |
| Keyonte George (UTA) | 99% | 35.1<br><sub>36,36,32,38,28</sub> | 18.7<br><sub>22,26,12,25,17</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>5,4,2,2,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 6.1<br><sub>7,13,8,8,2</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>1,4,0,3,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.8 | 0.2 | 3.0 | 28.4 |
| Lauri Markkanen (UTA) | 98% | 31.2<br><sub>-,29,23,35,26</sub> | 17.2<br><sub>-,24,9,19,11</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>-,5,4,5,6</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>-,0,2,0,2</sub> |  | 2.3<br><sub>-,3,0,4,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.4 | 1.6 | 25.1 |
| Ace Bailey (UTA) | 99% | 30.6<br><sub>32,36,18,33,30</sub> | 12.8<br><sub>23,14,8,17,14</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>5,2,3,3,1</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>2,1,0,2,1</sub> |  | 1.7<br><sub>2,2,0,3,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.7 | 1.5 | 19.1 |
| Brice Sensabaugh (UTA) | 99% | 23.5<br><sub>34,24,30,22,25</sub> | 11.7<br><sub>19,13,35,6,13</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>4,3,9,6,13</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>0,3,0,0,0</sub> |  | 1.7<br><sub>3,3,6,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.6 | 0.2 | 1.5 | 17.3 |
| Jusuf Nurkic (UTA) | 96% | 22.9<br><sub>19,22,25,21,22</sub> | 8.7<br><sub>6,8,15,2,6</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 8.4<br><sub>8,11,11,9,5</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>7,6,6,6,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 0.5<br><sub>0,0,1,0,0</sub> | 0.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.5 | 1.9 | 21.7 |
| Jaren Jackson Jr. (UTA) | 98% | 19.5<br><sub>-,-,-,17,16</sub> | 10.9<br><sub>-,-,-,13,12</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>-,-,-,4,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>-,-,-,2,1</sub> |  | 1.0<br><sub>-,-,-,1,1</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 0.7 | 0.8 | 1.6 | 15.9 |
| Svi Mykhailiuk (UTA) | 80% | 19.3<br><sub>-,-,18,25,21</sub> | 6.5<br><sub>-,-,9,6,3</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>-,-,0,1,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>-,-,1,2,2</sub> |  | 1.1<br><sub>-,-,3,0,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.4 | 0.1 | 0.8 | 9.9 |
| Jaxson Hayes (UTA) | 97% | 19.2<br><sub>26,26,19,21,16</sub> | 7.2<br><sub>18,19,5,16,2</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 4.7<br><sub>9,2,9,3,2</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.1<br><sub>2,4,1,2,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.6 | 0.9 | 13.0 |
| Isaiah Collier (UTA) | 52% | 14.5<br><sub>18,-,10,-,16</sub> | 5.5<br><sub>11,-,3,-,5</sub> |  | 1.9<br><sub>4,-,1,-,1</sub> |  | 3.5<br><sub>5,-,5,-,4</sub> |  | 0.3<br><sub>2,-,1,-,0</sub> |  | 0.5 | 0.1 | 1.2 | 10.9 |
| Cam Thomas (UTA) | 96% | 13.6<br><sub>14,18,9,12,16</sub> | 6.7<br><sub>4,8,7,10,7</sub> |  | 1.4<br><sub>2,4,1,2,2</sub> |  | 1.9<br><sub>3,3,1,2,7</sub> |  | 0.6<br><sub>1,0,1,2,0</sub> |  | 0.3 | 0.1 | 0.9 | 10.1 |
| Josh Okogie (UTA) | 99% | 12.3<br><sub>13,6,14,6,11</sub> | 3.2<br><sub>2,0,0,0,5</sub> |  | 1.8<br><sub>0,0,2,1,2</sub> |  | 0.7<br><sub>3,0,3,2,0</sub> |  | 0.2<br><sub>0,0,0,0,1</sub> |  | 0.5 | 0.2 | 0.5 | 5.7 |
| Kyle Filipowski (UTA) | 76% | 11.0<br><sub>16,8,5,-,7</sub> | 5.2<br><sub>10,2,7,-,1</sub> |  | 3.4<br><sub>7,2,1,-,0</sub> |  | 1.1<br><sub>0,0,1,-,0</sub> |  | 0.4<br><sub>1,0,1,-,0</sub> |  | 0.3 | 0.2 | 0.7 | 9.7 |
| Mo Bamba (UTA) | 63% | 10.8<br><sub>3,-,5,-,6</sub> | 3.4<br><sub>0,-,2,-,0</sub> |  | 3.2<br><sub>0,-,1,-,0</sub> |  | 0.5<br><sub>0,-,1,-,0</sub> |  | 0.2<br><sub>0,-,0,-,0</sub> |  | 0.2 | 0.5 | 0.4 | 7.1 |

</details>


### ORL @ BKN
Out: Chaney Johnson (BKN), Drake Powell (BKN), Ben Saraf (BKN), Nolan Traore (BKN), Paolo Banchero (ORL), Jonathan Isaac (ORL), Noah Penda (ORL), Franz Wagner (ORL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Anthony Black STL over 1.5 (2+) | ORL @ BKN | draftkings | 2.50 | 2.49 | 2.05 | 48.8% | 37.5% | 40.1% | +0.3% | +21.9% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.2–107.8 | ORL 62% | 1.60 / 2.66 | BKN +4.5 | 219.5 | BKN +4.5 covers 49%; o214.5 61% |
| Expected (weighted by chance each plays) | 113.2–108.4 | ORL 63% | 1.58 / 2.73 | BKN +5.5 | 221.5 | BKN +4.5 covers 48%; o214.5 65% |
| if Egor Demin plays | 112.8–108.7 | ORL 62% | 1.62 / 2.61 | BKN +4.5 | 221.5 | BKN +4.5 covers 50%; o214.5 64% |
| if Wendell Carter Jr. plays | 113.1–107.6 | ORL 65% | 1.53 / 2.87 | BKN +5.5 | 220.5 | BKN +4.5 covers 47%; o214.5 63% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Egor Demin (BKN) | Questionable | 55% | 21.4 | 9.7 | 2.2 | 2.9 | 1.5 | 0.8 | 0.3 | 1.7 | 14.7 | full tables below |
| Wendell Carter Jr. (ORL) | Questionable | 55% | 31.0 | 12.0 | 7.8 | 1.8 | 0.8 | 0.9 | 0.8 | 1.5 | 21.6 | full tables below |

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Desmond Bane | 99% | 36.0<br><sub>35,34,36,28,31</sub> | 22.7<br><sub>20,19,20,18,22</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>3,2,4,3,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.1<br><sub>3,2,4,4,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.8<br><sub>3,5,4,4,7</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.3 | 0.4 | 2.4 | 30.8 |
| Tristan da Silva | 98% | 33.7<br><sub>30,28,32,33,25</sub> | 15.8<br><sub>14,5,15,17,7</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 4.1<br><sub>3,1,3,5,1</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>1,0,2,5,0</sub> |  | 2.8<br><sub>4,1,5,3,1</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.3 | 1.4 | 22.1 |
| Anthony Black | 99% | 33.4<br><sub>30,25,30,31,31</sub> | 15.9<br><sub>8,5,10,26,7</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>8,4,8,3,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 5.6<br><sub>3,6,6,8,1</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>0,1,2,5,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.7 | 0.7 | 2.5 | 26.3 |
| Goga Bitadze | 98% | 30.6<br><sub>29,26,28,28,32</sub> | 9.7<br><sub>8,6,6,16,9</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 9.4<br><sub>9,9,11,7,9</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>1,0,2,4,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.8 | 1.4 | 21.1 |
| Jalen Suggs | 99% | 30.2<br><sub>27,21,27,31,26</sub> | 15.3<br><sub>13,3,22,26,11</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>5,6,5,10,3</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 5.4<br><sub>1,3,4,7,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>1,1,5,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.7 | 0.6 | 2.9 | 25.6 |
| Kevin Porter Jr. | 88% | 24.4<br><sub>14,22,17,21,21</sub> | 13.4<br><sub>5,24,14,10,15</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>4,5,1,5,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>2,3,2,0,6</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 0.9<br><sub>0,3,0,2,2</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 1.3 | 0.3 | 2.3 | 22.4 |
| Nikola Vucevic | 91% | 17.3<br><sub>8,10,11,13,12</sub> | 6.9<br><sub>0,0,0,4,13</sub> |  | 4.8<br><sub>2,3,5,5,6</sub> |  | 1.6<br><sub>0,0,1,2,2</sub> |  | 0.6<br><sub>0,0,0,0,1</sub> |  | 0.4 | 0.4 | 0.7 | 13.4 |
| Jevon Carter | 91% | 16.5<br><sub>1,6,6,12,19</sub> | 6.4<br><sub>0,0,3,2,9</sub> |  | 1.5<br><sub>0,0,0,1,0</sub> |  | 1.9<br><sub>0,0,1,3,3</sub> |  | 1.1<br><sub>0,0,0,0,2</sub> |  | 0.8 | 0.2 | 0.6 | 9.9 |
| Jamal Cain | 71% | 15.7<br><sub>1,-,2,4,7</sub> | 5.8<br><sub>0,-,0,3,1</sub> |  | 2.8<br><sub>0,-,0,1,0</sub> |  | 0.8<br><sub>0,-,0,0,0</sub> |  | 0.6<br><sub>0,-,0,1,0</sub> |  | 0.5 | 0.2 | 0.7 | 9.4 |
| Jase Richardson | 67% | 14.8<br><sub>1,-,2,4,8</sub> | 5.5<br><sub>0,-,4,4,4</sub> |  | 1.6<br><sub>0,-,0,0,2</sub> |  | 1.6<br><sub>0,-,0,0,2</sub> |  | 0.4<br><sub>0,-,0,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 8.7 |
| Alex Morales | 63% | 12.0<br><sub>-,-,-,4,4</sub> | 2.6<br><sub>-,-,-,0,0</sub> |  | 2.0<br><sub>-,-,-,1,0</sub> |  | 1.0<br><sub>-,-,-,0,1</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 5.6 |
| Colin Castleton | 58% | 9.0<br><sub>-,-,-,4,3</sub> | 3.0<br><sub>-,-,-,0,3</sub> |  | 2.6<br><sub>-,-,-,1,1</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.2 | 0.2 | 0.5 | 6.1 |

</details>

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 34.6<br><sub>31,42,32,35,35</sub> | 22.7<br><sub>24,32,26,25,28</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>8,6,8,11,5</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 4.5<br><sub>4,4,4,1,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>2,1,2,3,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.2 | 3.7 | 33.2 |
| Trey Murphy III | 99% | 33.8<br><sub>-,34,34,-,33</sub> | 17.6<br><sub>-,22,12,-,19</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>-,5,4,-,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>-,2,3,-,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>-,5,2,-,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.4 | 0.5 | 1.8 | 25.4 |
| Mikel Brown Jr. | 99% | 29.7<br><sub>29,34,30,31,31</sub> | 15.2<br><sub>12,29,18,22,21</sub> | 16.5 · –<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>1,1,5,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 4.3<br><sub>3,5,4,8,1</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>2,5,4,3,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.2 | 2.3 | 22.0 |
| Day'Ron Sharpe | 99% | 28.4<br><sub>28,34,27,27,34</sub> | 10.2<br><sub>4,2,13,5,9</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 8.7<br><sub>9,13,9,8,11</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>5,3,1,4,6</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 0.3<br><sub>0,0,1,0,0</sub> |  | 1.4 | 1.2 | 1.9 | 23.3 |
| Danny Wolf | 98% | 25.8<br><sub>26,33,32,15,32</sub> | 9.8<br><sub>22,21,8,0,10</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 5.4<br><sub>10,12,6,3,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>4,5,4,0,2</sub> |  | 1.6<br><sub>6,6,2,0,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.6 | 0.6 | 1.5 | 17.6 |
| Noah Clowney | 99% | 24.7<br><sub>27,31,28,38,19</sub> | 9.3<br><sub>9,9,9,21,3</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>4,3,3,4,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>1,1,2,1,0</sub> |  | 1.4<br><sub>0,2,2,2,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.6 | 0.7 | 1.1 | 14.2 |
| Jordan Poole | 98% | 20.4<br><sub>-,17,8,23,16</sub> | 10.8<br><sub>-,8,3,10,8</sub> |  | 1.8<br><sub>-,3,1,1,2</sub> |  | 2.5<br><sub>-,3,2,2,0</sub> |  | 1.6<br><sub>-,1,1,2,2</sub> |  | 0.7 | 0.3 | 1.6 | 15.1 |
| Grant Nelson | 98% | 15.1<br><sub>15,16,-,21,14</sub> | 3.3<br><sub>6,2,-,6,2</sub> |  | 3.0<br><sub>3,3,-,2,6</sub> |  | 1.9<br><sub>3,5,-,0,4</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.8 | 0.7 | 8.3 |
| Keon Ellis | 98% | 14.4<br><sub>18,16,10,23,4</sub> | 3.6<br><sub>9,0,0,0,2</sub> |  | 1.4<br><sub>0,4,1,2,0</sub> |  | 0.9<br><sub>0,1,0,2,0</sub> |  | 0.4<br><sub>1,0,0,0,0</sub> |  | 0.7 | 0.3 | 0.4 | 6.0 |
| Moritz Wagner | 98% | 12.2<br><sub>-,-,-,-,-</sub> | 5.9<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.8 | 9.5 |
| Josh Minott | 47% | 8.1<br><sub>5,-,8,-,-</sub> | 3.7<br><sub>0,-,3,-,-</sub> |  | 1.3<br><sub>1,-,0,-,-</sub> |  | 0.4<br><sub>1,-,0,-,-</sub> |  | 0.4<br><sub>0,-,1,-,-</sub> |  | 0.5 | 0.2 | 0.4 | 5.4 |
| Tyler Bilodeau | 52% | 5.9<br><sub>5,1,5,-,-</sub> | 2.8<br><sub>3,0,0,-,-</sub> |  | 1.3<br><sub>2,0,2,-,-</sub> |  | 0.5<br><sub>0,0,0,-,-</sub> |  | 0.2<br><sub>1,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.6 |

</details>

<details><summary>if Wendell Carter Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle (BKN) | 99% | 34.6<br><sub>31,42,32,35,35</sub> | 22.6<br><sub>24,32,26,25,28</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>8,6,8,11,5</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 4.5<br><sub>4,4,4,1,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>2,1,2,3,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.2 | 3.7 | 33.1 |
| Trey Murphy III (BKN) | 99% | 33.8<br><sub>-,34,34,-,33</sub> | 17.5<br><sub>-,22,12,-,19</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>-,5,4,-,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>-,2,3,-,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>-,5,2,-,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.4 | 0.5 | 1.8 | 25.3 |
| Mikel Brown Jr. (BKN) | 99% | 29.7<br><sub>29,34,30,31,31</sub> | 15.2<br><sub>12,29,18,22,21</sub> | 16.5 · –<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>1,1,5,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 4.3<br><sub>3,5,4,8,1</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>2,5,4,3,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.2 | 2.3 | 22.0 |
| Day'Ron Sharpe (BKN) | 99% | 28.5<br><sub>28,34,27,27,34</sub> | 10.2<br><sub>4,2,13,5,9</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 8.8<br><sub>9,13,9,8,11</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>5,3,1,4,6</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 0.3<br><sub>0,0,1,0,0</sub> |  | 1.4 | 1.2 | 1.9 | 23.3 |
| Danny Wolf (BKN) | 98% | 25.9<br><sub>26,33,32,15,32</sub> | 9.8<br><sub>22,21,8,0,10</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 5.4<br><sub>10,12,6,3,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>4,5,4,0,2</sub> |  | 1.6<br><sub>6,6,2,0,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.6 | 0.6 | 1.5 | 17.7 |
| Noah Clowney (BKN) | 99% | 24.7<br><sub>27,31,28,38,19</sub> | 9.3<br><sub>9,9,9,21,3</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>4,3,3,4,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>1,1,2,1,0</sub> |  | 1.4<br><sub>0,2,2,2,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.7 | 0.7 | 1.1 | 14.2 |
| Jordan Poole (BKN) | 98% | 20.4<br><sub>-,17,8,23,16</sub> | 10.7<br><sub>-,8,3,10,8</sub> |  | 1.8<br><sub>-,3,1,1,2</sub> |  | 2.5<br><sub>-,3,2,2,0</sub> |  | 1.6<br><sub>-,1,1,2,2</sub> |  | 0.7 | 0.3 | 1.6 | 14.9 |
| Grant Nelson (BKN) | 98% | 15.0<br><sub>15,16,-,21,14</sub> | 3.3<br><sub>6,2,-,6,2</sub> |  | 3.0<br><sub>3,3,-,2,6</sub> |  | 1.9<br><sub>3,5,-,0,4</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.8 | 0.7 | 8.2 |
| Keon Ellis (BKN) | 98% | 14.4<br><sub>18,16,10,23,4</sub> | 3.7<br><sub>9,0,0,0,2</sub> |  | 1.4<br><sub>0,4,1,2,0</sub> |  | 0.9<br><sub>0,1,0,2,0</sub> |  | 0.4<br><sub>1,0,0,0,0</sub> |  | 0.7 | 0.3 | 0.4 | 6.0 |
| Moritz Wagner (BKN) | 98% | 12.2<br><sub>-,-,-,-,-</sub> | 5.9<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.8 | 9.5 |
| Josh Minott (BKN) | 47% | 8.1<br><sub>5,-,8,-,-</sub> | 3.7<br><sub>0,-,3,-,-</sub> |  | 1.3<br><sub>1,-,0,-,-</sub> |  | 0.4<br><sub>1,-,0,-,-</sub> |  | 0.4<br><sub>0,-,1,-,-</sub> |  | 0.5 | 0.2 | 0.4 | 5.4 |
| Tyler Bilodeau (BKN) | 52% | 6.0<br><sub>5,1,5,-,-</sub> | 2.8<br><sub>3,0,0,-,-</sub> |  | 1.4<br><sub>2,0,2,-,-</sub> |  | 0.5<br><sub>0,0,0,-,-</sub> |  | 0.2<br><sub>1,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.6 |
| Desmond Bane (ORL) | 99% | 34.8<br><sub>35,34,36,28,31</sub> | 22.8<br><sub>20,19,20,18,22</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>3,2,4,3,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>3,2,4,4,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>3,5,4,4,7</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.3 | 0.4 | 2.3 | 30.6 |
| Anthony Black (ORL) | 99% | 31.2<br><sub>30,25,30,31,31</sub> | 14.5<br><sub>8,5,10,26,7</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>8,4,8,3,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>3,6,6,8,1</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>0,1,2,5,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.7 | 0.7 | 2.5 | 24.1 |
| Wendell Carter Jr. (ORL) | 100% | 31.0<br><sub>27,31,31,26,21</sub> | 12.0<br><sub>13,18,6,7,11</sub> | 11.5 · – | 7.8<br><sub>7,11,10,7,8</sub> | 7.5 | 1.8<br><sub>2,0,1,0,0</sub> |  | 0.8<br><sub>1,0,0,1,3</sub> | 0.5 | 0.9 | 0.8 | 1.5 | 21.6 |
| Tristan da Silva (ORL) | 98% | 30.2<br><sub>30,28,32,33,25</sub> | 14.2<br><sub>14,5,15,17,7</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>3,1,3,5,1</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>1,0,2,5,0</sub> |  | 2.5<br><sub>4,1,5,3,1</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.8 | 0.3 | 1.4 | 19.8 |
| Jalen Suggs (ORL) | 99% | 28.3<br><sub>27,21,27,31,26</sub> | 13.5<br><sub>13,3,22,26,11</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>5,6,5,10,3</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 5.3<br><sub>1,3,4,7,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>1,1,5,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.7 | 0.5 | 2.9 | 23.3 |
| Goga Bitadze (ORL) | 98% | 26.2<br><sub>29,26,28,28,32</sub> | 8.4<br><sub>8,6,6,16,9</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 7.9<br><sub>9,9,11,7,9</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 1.7<br><sub>1,0,2,4,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.6 | 1.3 | 18.0 |
| Kevin Porter Jr. (ORL) | 88% | 21.6<br><sub>14,22,17,21,21</sub> | 12.1<br><sub>5,24,14,10,15</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>4,5,1,5,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>2,3,2,0,6</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 0.8<br><sub>0,3,0,2,2</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.2 | 2.1 | 20.3 |
| Jevon Carter (ORL) | 91% | 14.0<br><sub>1,6,6,12,19</sub> | 5.4<br><sub>0,0,3,2,9</sub> |  | 1.3<br><sub>0,0,0,1,0</sub> |  | 1.8<br><sub>0,0,1,3,3</sub> |  | 0.8<br><sub>0,0,0,0,2</sub> |  | 0.7 | 0.2 | 0.5 | 8.5 |
| Nikola Vucevic (ORL) | 91% | 13.9<br><sub>8,10,11,13,12</sub> | 5.5<br><sub>0,0,0,4,13</sub> |  | 3.8<br><sub>2,3,5,5,6</sub> |  | 1.3<br><sub>0,0,1,2,2</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.3 | 0.3 | 0.6 | 10.6 |
| Jamal Cain (ORL) | 71% | 12.1<br><sub>1,-,2,4,7</sub> | 4.4<br><sub>0,-,0,3,1</sub> |  | 2.1<br><sub>0,-,0,1,0</sub> |  | 0.6<br><sub>0,-,0,0,0</sub> |  | 0.4<br><sub>0,-,0,1,0</sub> |  | 0.4 | 0.2 | 0.6 | 7.1 |
| Jase Richardson (ORL) | 67% | 11.7<br><sub>1,-,2,4,8</sub> | 4.5<br><sub>0,-,4,4,4</sub> |  | 1.2<br><sub>0,-,0,0,2</sub> |  | 1.4<br><sub>0,-,0,0,2</sub> |  | 0.3<br><sub>0,-,0,0,0</sub> |  | 0.6 | 0.1 | 0.5 | 7.1 |
| Alex Morales (ORL) | 63% | 8.6<br><sub>-,-,-,4,4</sub> | 1.8<br><sub>-,-,-,0,0</sub> |  | 1.4<br><sub>-,-,-,1,0</sub> |  | 0.7<br><sub>-,-,-,0,1</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.0 |
| Colin Castleton (ORL) | 58% | 6.5<br><sub>-,-,-,4,3</sub> | 2.3<br><sub>-,-,-,0,3</sub> |  | 1.9<br><sub>-,-,-,1,1</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.2 | 0.2 | 0.4 | 4.6 |

</details>

<details><summary>if Egor Demin plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle (BKN) | 99% | 33.0<br><sub>31,42,32,35,35</sub> | 21.4<br><sub>24,32,26,25,28</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>8,6,8,11,5</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 4.2<br><sub>4,4,4,1,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.7<br><sub>2,1,2,3,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.2 | 3.2 | 31.3 |
| Trey Murphy III (BKN) | 99% | 31.8<br><sub>-,34,34,-,33</sub> | 16.2<br><sub>-,22,12,-,19</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>-,5,4,-,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>-,2,3,-,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>-,5,2,-,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.4 | 0.5 | 1.6 | 23.4 |
| Mikel Brown Jr. (BKN) | 99% | 27.5<br><sub>29,34,30,31,31</sub> | 14.1<br><sub>12,29,18,22,21</sub> | 16.5 · –<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>1,1,5,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 3.8<br><sub>3,5,4,8,1</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>2,5,4,3,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.2 | 2.0 | 20.1 |
| Day'Ron Sharpe (BKN) | 99% | 26.7<br><sub>28,34,27,27,34</sub> | 9.5<br><sub>4,2,13,5,9</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 8.2<br><sub>9,13,9,8,11</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>5,3,1,4,6</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 0.3<br><sub>0,0,1,0,0</sub> |  | 1.4 | 1.2 | 1.8 | 21.8 |
| Danny Wolf (BKN) | 98% | 24.3<br><sub>26,33,32,15,32</sub> | 9.1<br><sub>22,21,8,0,10</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>10,12,6,3,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>4,5,4,0,2</sub> |  | 1.4<br><sub>6,6,2,0,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.6 | 0.5 | 1.4 | 16.4 |
| Noah Clowney (BKN) | 99% | 23.1<br><sub>27,31,28,38,19</sub> | 8.6<br><sub>9,9,9,21,3</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>4,3,3,4,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>1,1,2,1,0</sub> |  | 1.3<br><sub>0,2,2,2,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.6 | 0.6 | 1.0 | 13.1 |
| Egor Demin (BKN) | 100% | 21.4<br><sub>20,17,17,27,21</sub> | 9.7<br><sub>6,5,10,19,16</sub> | 9.5 · – | 2.2<br><sub>3,0,0,4,0</sub> | 2.5 | 2.9<br><sub>3,2,4,3,2</sub> | 2.5 | 1.5<br><sub>0,0,2,2,4</sub> | 1.5 | 0.8 | 0.3 | 1.7 | 14.7 |
| Jordan Poole (BKN) | 98% | 18.9<br><sub>-,17,8,23,16</sub> | 9.9<br><sub>-,8,3,10,8</sub> |  | 1.6<br><sub>-,3,1,1,2</sub> |  | 2.3<br><sub>-,3,2,2,0</sub> |  | 1.4<br><sub>-,1,1,2,2</sub> |  | 0.7 | 0.2 | 1.4 | 13.8 |
| Grant Nelson (BKN) | 98% | 14.0<br><sub>15,16,-,21,14</sub> | 3.2<br><sub>6,2,-,6,2</sub> |  | 2.9<br><sub>3,3,-,2,6</sub> |  | 1.8<br><sub>3,5,-,0,4</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.8 | 0.7 | 7.9 |
| Keon Ellis (BKN) | 98% | 12.4<br><sub>18,16,10,23,4</sub> | 3.0<br><sub>9,0,0,0,2</sub> |  | 1.2<br><sub>0,4,1,2,0</sub> |  | 0.8<br><sub>0,1,0,2,0</sub> |  | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.3 | 0.4 | 5.1 |
| Moritz Wagner (BKN) | 98% | 9.8<br><sub>-,-,-,-,-</sub> | 4.8<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.7 | 7.7 |
| Josh Minott (BKN) | 47% | 7.2<br><sub>5,-,8,-,-</sub> | 3.3<br><sub>0,-,3,-,-</sub> |  | 1.1<br><sub>1,-,0,-,-</sub> |  | 0.4<br><sub>1,-,0,-,-</sub> |  | 0.4<br><sub>0,-,1,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 4.8 |
| Tyler Bilodeau (BKN) | 52% | 5.6<br><sub>5,1,5,-,-</sub> | 2.5<br><sub>3,0,0,-,-</sub> |  | 1.2<br><sub>2,0,2,-,-</sub> |  | 0.5<br><sub>0,0,0,-,-</sub> |  | 0.2<br><sub>1,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.2 |
| Desmond Bane (ORL) | 99% | 36.0<br><sub>35,34,36,28,31</sub> | 22.8<br><sub>20,19,20,18,22</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>3,2,4,3,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>3,2,4,4,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.8<br><sub>3,5,4,4,7</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.3 | 0.4 | 2.4 | 30.9 |
| Tristan da Silva (ORL) | 98% | 33.7<br><sub>30,28,32,33,25</sub> | 15.9<br><sub>14,5,15,17,7</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 4.1<br><sub>3,1,3,5,1</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>1,0,2,5,0</sub> |  | 2.8<br><sub>4,1,5,3,1</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.3 | 1.4 | 22.1 |
| Anthony Black (ORL) | 99% | 33.5<br><sub>30,25,30,31,31</sub> | 16.0<br><sub>8,5,10,26,7</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>8,4,8,3,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 5.6<br><sub>3,6,6,8,1</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.5<br><sub>0,1,2,5,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.7 | 0.7 | 2.6 | 26.5 |
| Goga Bitadze (ORL) | 98% | 30.5<br><sub>29,26,28,28,32</sub> | 9.6<br><sub>8,6,6,16,9</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 9.4<br><sub>9,9,11,7,9</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>1,0,2,4,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.8 | 1.4 | 21.0 |
| Jalen Suggs (ORL) | 99% | 30.1<br><sub>27,21,27,31,26</sub> | 15.2<br><sub>13,3,22,26,11</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>5,6,5,10,3</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 5.4<br><sub>1,3,4,7,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>1,1,5,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.7 | 0.6 | 2.9 | 25.5 |
| Kevin Porter Jr. (ORL) | 88% | 24.4<br><sub>14,22,17,21,21</sub> | 13.5<br><sub>5,24,14,10,15</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>4,5,1,5,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>2,3,2,0,6</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 0.9<br><sub>0,3,0,2,2</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 1.3 | 0.3 | 2.3 | 22.5 |
| Nikola Vucevic (ORL) | 91% | 17.4<br><sub>8,10,11,13,12</sub> | 6.9<br><sub>0,0,0,4,13</sub> |  | 4.9<br><sub>2,3,5,5,6</sub> |  | 1.6<br><sub>0,0,1,2,2</sub> |  | 0.6<br><sub>0,0,0,0,1</sub> |  | 0.4 | 0.4 | 0.8 | 13.4 |
| Jevon Carter (ORL) | 91% | 16.5<br><sub>1,6,6,12,19</sub> | 6.3<br><sub>0,0,3,2,9</sub> |  | 1.5<br><sub>0,0,0,1,0</sub> |  | 1.9<br><sub>0,0,1,3,3</sub> |  | 1.1<br><sub>0,0,0,0,2</sub> |  | 0.8 | 0.2 | 0.6 | 9.8 |
| Jamal Cain (ORL) | 71% | 15.6<br><sub>1,-,2,4,7</sub> | 5.8<br><sub>0,-,0,3,1</sub> |  | 2.8<br><sub>0,-,0,1,0</sub> |  | 0.8<br><sub>0,-,0,0,0</sub> |  | 0.6<br><sub>0,-,0,1,0</sub> |  | 0.5 | 0.2 | 0.7 | 9.3 |
| Jase Richardson (ORL) | 67% | 15.0<br><sub>1,-,2,4,8</sub> | 5.6<br><sub>0,-,4,4,4</sub> |  | 1.6<br><sub>0,-,0,0,2</sub> |  | 1.7<br><sub>0,-,0,0,2</sub> |  | 0.4<br><sub>0,-,0,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 8.9 |
| Alex Morales (ORL) | 63% | 11.9<br><sub>-,-,-,4,4</sub> | 2.6<br><sub>-,-,-,0,0</sub> |  | 2.0<br><sub>-,-,-,1,0</sub> |  | 1.0<br><sub>-,-,-,0,1</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.1 | 0.6 | 5.6 |
| Colin Castleton (ORL) | 58% | 9.0<br><sub>-,-,-,4,3</sub> | 3.0<br><sub>-,-,-,0,3</sub> |  | 2.6<br><sub>-,-,-,1,1</sub> |  | 0.5<br><sub>-,-,-,0,0</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.2 | 0.2 | 0.5 | 6.1 |

</details>


### CLE @ DET
Out: Cade Cunningham (DET), Taurean Prince (DET), Nae'Qwan Tomlin (CLE)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.8–112.7 | CLE 45% | 2.24 / 1.81 | DET -2.5 | 223.5 | DET -1.5 covers 52%; o222.5 52% |
| Expected (weighted by chance each plays) | 111.1–113.5 | CLE 43% | 2.32 / 1.76 | DET -2.5 | 224.5 | DET -1.5 covers 54%; o222.5 54% |
| if Paul Reed plays | 111.1–113.3 | CLE 44% | 2.28 / 1.78 | DET -2.5 | 224.5 | DET -1.5 covers 53%; o222.5 54% |
| if Isaiah Joe plays | 111.1–113.4 | CLE 44% | 2.29 / 1.78 | DET -2.5 | 224.5 | DET -1.5 covers 53%; o222.5 54% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Paul Reed (DET) | Doubtful | 20% | 20.4 | 10.3 | 5.6 | 1.7 | 0.2 | 1.2 | 0.9 | 1.1 | 17.6 | full tables below |
| Isaiah Joe (DET) | Questionable | 55% | 28.3 | 14.1 | 3.0 | 2.8 | 2.7 | 1.3 | 0.2 | 1.0 | 19.9 | full tables below |
| Javonte Green (DET) | Doubtful | 20% | 16.0 | 6.2 | 2.5 | 0.6 | 0.8 | 0.9 | 0.3 | 0.4 | 9.3 | small |

<details><summary>CLE players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell | 99% | 33.8<br><sub>37,29,37,36,34</sub> | 24.0<br><sub>31,20,38,23,18</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>5,5,4,6,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 4.8<br><sub>8,3,4,7,7</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>4,2,6,2,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.4 | 0.4 | 3.0 | 33.0 |
| James Harden | 99% | 33.4<br><sub>35,26,37,36,33</sub> | 18.4<br><sub>12,20,16,24,26</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>5,5,3,5,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 6.2<br><sub>5,4,9,9,7</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.4<br><sub>4,2,3,3,4</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.5 | 3.4 | 28.8 |
| Evan Mobley | 99% | 31.9<br><sub>-,25,36,35,35</sub> | 15.2<br><sub>-,2,25,12,24</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 7.8<br><sub>-,6,10,8,12</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 3.1<br><sub>-,1,4,4,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>-,0,1,2,3</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.8 | 1.4 | 1.9 | 26.0 |
| Jarrett Allen | 98% | 27.3<br><sub>32,24,24,32,28</sub> | 11.8<br><sub>14,7,4,15,14</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 7.8<br><sub>9,4,3,12,7</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>4,1,0,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.0 | 1.3 | 21.1 |
| Sam Merrill | 99% | 23.4<br><sub>26,18,28,30,30</sub> | 8.1<br><sub>5,4,6,12,12</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>0,1,4,2,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>5,1,2,2,2</sub> |  | 1.4<br><sub>1,0,0,4,4</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.8 | 0.2 | 0.7 | 11.9 |
| Peyton Watson | 97% | 22.7<br><sub>31,22,31,21,18</sub> | 9.7<br><sub>18,2,7,10,7</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>4,4,4,2,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>0,1,4,0,1</sub> |  | 1.0<br><sub>4,0,0,0,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.7 | 0.9 | 1.3 | 14.5 |
| Meleek Thomas | 98% | 17.8<br><sub>-,-,21,17,18</sub> | 8.0<br><sub>-,-,6,13,8</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>-,-,3,2,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.3<br><sub>-,-,2,1,0</sub> |  | 1.1<br><sub>-,-,0,2,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.7 | 0.1 | 0.9 | 11.1 |
| Jaylon Tyson | 88% | 13.0<br><sub>24,29,-,13,3</sub> | 4.9<br><sub>3,10,-,0,0</sub> |  | 2.0<br><sub>1,3,-,0,0</sub> |  | 1.0<br><sub>0,2,-,0,0</sub> |  | 0.5<br><sub>1,2,-,0,0</sub> |  | 0.4 | 0.2 | 0.8 | 7.8 |
| Thomas Bryant | 58% | 12.8<br><sub>16,-,-,-,15</sub> | 5.5<br><sub>6,-,-,-,5</sub> |  | 3.5<br><sub>3,-,-,-,2</sub> |  | 0.6<br><sub>0,-,-,-,2</sub> |  | 0.6<br><sub>1,-,-,-,1</sub> |  | 0.3 | 0.4 | 0.6 | 9.6 |
| Craig Porter Jr. | 58% | 9.0<br><sub>1,-,-,-,17</sub> | 2.2<br><sub>0,-,-,-,11</sub> |  | 1.7<br><sub>0,-,-,-,3</sub> |  | 1.4<br><sub>0,-,-,-,3</sub> |  | 0.1<br><sub>0,-,-,-,1</sub> |  | 0.4 | 0.2 | 0.6 | 5.3 |
| Tyrese Proctor | 98% | 8.8<br><sub>20,27,6,5,3</sub> | 3.4<br><sub>8,6,0,0,0</sub> |  | 1.1<br><sub>2,4,0,1,2</sub> |  | 0.9<br><sub>1,1,0,0,0</sub> |  | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.3 |
| Norchad Omier | 86% | 8.5<br><sub>-,17,15,15,3</sub> | 2.6<br><sub>-,8,2,4,2</sub> |  | 2.8<br><sub>-,9,5,5,0</sub> |  | 0.7<br><sub>-,1,2,0,1</sub> |  | 0.1<br><sub>-,1,0,0,0</sub> |  | 0.3 | 0.2 | 0.4 | 6.1 |
| Mario Hezonja | 64% | 8.4<br><sub>11,15,-,-,3</sub> | 3.6<br><sub>7,4,-,-,3</sub> |  | 2.1<br><sub>2,5,-,-,0</sub> |  | 0.7<br><sub>0,1,-,-,0</sub> |  | 0.3<br><sub>0,0,-,-,0</sub> |  | 0.2 | 0.1 | 0.5 | 6.4 |

</details>

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 34.6<br><sub>37,28,33,35,31</sub> | 18.0<br><sub>22,20,23,21,14</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>2,1,2,2,5</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 5.3<br><sub>3,6,4,3,5</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.4<br><sub>4,4,5,5,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.2 | 0.2 | 2.1 | 27.0 |
| Ausar Thompson | 99% | 32.7<br><sub>35,29,30,32,28</sub> | 13.1<br><sub>18,12,9,12,12</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 8.6<br><sub>13,11,8,9,11</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 6.0<br><sub>10,7,2,6,5</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.8 | 1.4 | 2.0 | 27.7 |
| Duncan Robinson | 99% | 32.3<br><sub>30,30,32,32,30</sub> | 16.5<br><sub>10,15,18,10,17</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>1,2,3,3,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>3,2,2,2,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>1,3,3,1,3</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.2 | 1.2 | 21.6 |
| John Collins | 99% | 29.1<br><sub>28,24,33,18,30</sub> | 15.3<br><sub>14,18,19,8,15</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 5.7<br><sub>3,4,9,1,5</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.3<br><sub>0,1,2,2,2</sub> |  | 1.7<br><sub>2,4,2,0,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.8 | 1.6 | 22.3 |
| Kevin Huerter | 99% | 28.1<br><sub>31,31,25,19,22</sub> | 11.8<br><sub>9,9,10,8,10</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 3.5<br><sub>4,7,1,1,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 3.4<br><sub>3,3,2,3,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.5<br><sub>1,1,2,0,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.5 | 1.5 | 18.7 |
| Jalen Duren | 98% | 21.7<br><sub>-,-,-,-,17</sub> | 12.5<br><sub>-,-,-,-,11</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 7.6<br><sub>-,-,-,-,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 1.7<br><sub>-,-,-,-,3</sub> |  | 0.1<br><sub>-,-,-,-,2</sub> |  | 0.6 | 0.8 | 1.5 | 21.9 |
| Ronald Holland II | 99% | 20.7<br><sub>14,19,19,16,21</sub> | 8.8<br><sub>6,8,5,9,11</sub> |  | 4.1<br><sub>3,1,5,3,3</sub> |  | 1.7<br><sub>1,2,2,0,2</sub> |  | 0.7<br><sub>0,0,0,0,1</sub> |  | 1.0 | 0.4 | 1.0 | 14.5 |
| Ebuka Okorie | 72% | 17.9<br><sub>-,20,15,15,19</sub> | 7.7<br><sub>-,5,13,10,4</sub> |  | 1.4<br><sub>-,1,1,0,0</sub> |  | 1.6<br><sub>-,2,1,0,2</sub> |  | 0.6<br><sub>-,0,0,0,0</sub> |  | 0.7 | 0.1 | 1.0 | 10.8 |
| Tolu Smith | 80% | 17.9<br><sub>4,24,21,25,16</sub> | 6.1<br><sub>1,11,6,4,0</sub> |  | 6.0<br><sub>1,10,8,9,6</sub> |  | 1.1<br><sub>0,0,4,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.9 | 13.2 |
| Chaz Lanier | 67% | 17.2<br><sub>2,4,-,10,23</sub> | 6.3<br><sub>0,0,-,5,14</sub> |  | 1.3<br><sub>0,1,-,0,1</sub> |  | 0.9<br><sub>0,0,-,0,3</sub> |  | 1.1<br><sub>0,0,-,1,4</sub> |  | 0.5 | 0.1 | 0.3 | 8.5 |
| Elijah Harkless | 58% | 13.8<br><sub>13,-,-,-,2</sub> | 4.8<br><sub>0,-,-,-,0</sub> |  | 1.7<br><sub>1,-,-,-,0</sub> |  | 3.2<br><sub>2,-,-,-,0</sub> |  | 0.4<br><sub>0,-,-,-,0</sub> |  | 0.6 | 0.1 | 1.0 | 9.6 |
| Isaac Jones | 38% | 7.0<br><sub>-,-,-,5,-</sub> | 2.4<br><sub>-,-,-,4,-</sub> |  | 2.0<br><sub>-,-,-,1,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.4 | 0.4 | 4.7 |

</details>

<details><summary>if Paul Reed plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell (CLE) | 99% | 33.8<br><sub>37,29,37,36,34</sub> | 24.0<br><sub>31,20,38,23,18</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>5,5,4,6,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 4.8<br><sub>8,3,4,7,7</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>4,2,6,2,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.4 | 0.4 | 3.0 | 33.0 |
| James Harden (CLE) | 99% | 33.3<br><sub>35,26,37,36,33</sub> | 18.3<br><sub>12,20,16,24,26</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>5,5,3,5,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 6.2<br><sub>5,4,9,9,7</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>4,2,3,3,4</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.5 | 3.4 | 28.8 |
| Evan Mobley (CLE) | 99% | 31.9<br><sub>-,25,36,35,35</sub> | 15.2<br><sub>-,2,25,12,24</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 7.8<br><sub>-,6,10,8,12</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>-,1,4,4,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>-,0,1,2,3</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.8 | 1.4 | 1.9 | 26.0 |
| Jarrett Allen (CLE) | 98% | 27.3<br><sub>32,24,24,32,28</sub> | 11.7<br><sub>14,7,4,15,14</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 7.8<br><sub>9,4,3,12,7</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>4,1,0,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.0 | 1.3 | 21.0 |
| Sam Merrill (CLE) | 99% | 23.3<br><sub>26,18,28,30,30</sub> | 8.1<br><sub>5,4,6,12,12</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>0,1,4,2,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>5,1,2,2,2</sub> |  | 1.4<br><sub>1,0,0,4,4</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.8 | 0.2 | 0.6 | 11.9 |
| Peyton Watson (CLE) | 97% | 22.6<br><sub>31,22,31,21,18</sub> | 9.7<br><sub>18,2,7,10,7</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>4,4,4,2,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>0,1,4,0,1</sub> |  | 1.0<br><sub>4,0,0,0,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.7 | 0.9 | 1.3 | 14.5 |
| Meleek Thomas (CLE) | 98% | 17.9<br><sub>-,-,21,17,18</sub> | 7.9<br><sub>-,-,6,13,8</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>-,-,3,2,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.3<br><sub>-,-,2,1,0</sub> |  | 1.1<br><sub>-,-,0,2,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.7 | 0.1 | 0.9 | 11.1 |
| Jaylon Tyson (CLE) | 88% | 13.1<br><sub>24,29,-,13,3</sub> | 4.9<br><sub>3,10,-,0,0</sub> |  | 2.0<br><sub>1,3,-,0,0</sub> |  | 1.0<br><sub>0,2,-,0,0</sub> |  | 0.5<br><sub>1,2,-,0,0</sub> |  | 0.4 | 0.2 | 0.8 | 7.9 |
| Thomas Bryant (CLE) | 58% | 12.8<br><sub>16,-,-,-,15</sub> | 5.6<br><sub>6,-,-,-,5</sub> |  | 3.5<br><sub>3,-,-,-,2</sub> |  | 0.6<br><sub>0,-,-,-,2</sub> |  | 0.6<br><sub>1,-,-,-,1</sub> |  | 0.4 | 0.4 | 0.6 | 9.6 |
| Craig Porter Jr. (CLE) | 58% | 9.0<br><sub>1,-,-,-,17</sub> | 2.2<br><sub>0,-,-,-,11</sub> |  | 1.7<br><sub>0,-,-,-,3</sub> |  | 1.4<br><sub>0,-,-,-,3</sub> |  | 0.1<br><sub>0,-,-,-,1</sub> |  | 0.4 | 0.2 | 0.6 | 5.3 |
| Tyrese Proctor (CLE) | 98% | 8.8<br><sub>20,27,6,5,3</sub> | 3.4<br><sub>8,6,0,0,0</sub> |  | 1.1<br><sub>2,4,0,1,2</sub> |  | 0.9<br><sub>1,1,0,0,0</sub> |  | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.3 |
| Norchad Omier (CLE) | 86% | 8.5<br><sub>-,17,15,15,3</sub> | 2.6<br><sub>-,8,2,4,2</sub> |  | 2.7<br><sub>-,9,5,5,0</sub> |  | 0.7<br><sub>-,1,2,0,1</sub> |  | 0.1<br><sub>-,1,0,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 6.0 |
| Mario Hezonja (CLE) | 64% | 8.4<br><sub>11,15,-,-,3</sub> | 3.5<br><sub>7,4,-,-,3</sub> |  | 2.2<br><sub>2,5,-,-,0</sub> |  | 0.7<br><sub>0,1,-,-,0</sub> |  | 0.2<br><sub>0,0,-,-,0</sub> |  | 0.2 | 0.1 | 0.5 | 6.4 |
| Daniss Jenkins (DET) | 99% | 33.3<br><sub>37,28,33,35,31</sub> | 16.8<br><sub>22,20,23,21,14</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>2,1,2,2,5</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 5.1<br><sub>3,6,4,3,5</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>4,4,5,5,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.2 | 2.1 | 25.4 |
| Ausar Thompson (DET) | 99% | 31.5<br><sub>35,29,30,32,28</sub> | 12.3<br><sub>18,12,9,12,12</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 8.1<br><sub>13,11,8,9,11</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>10,7,2,6,5</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.8 | 1.3 | 1.9 | 26.2 |
| Duncan Robinson (DET) | 99% | 30.3<br><sub>30,30,32,32,30</sub> | 15.0<br><sub>10,15,18,10,17</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>1,2,3,3,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>3,2,2,2,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>1,3,3,1,3</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.2 | 1.1 | 19.9 |
| John Collins (DET) | 99% | 26.9<br><sub>28,24,33,18,30</sub> | 13.9<br><sub>14,18,19,8,15</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>3,4,9,1,5</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.2<br><sub>0,1,2,2,2</sub> |  | 1.6<br><sub>2,4,2,0,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.8 | 1.5 | 20.3 |
| Kevin Huerter (DET) | 99% | 26.0<br><sub>31,31,25,19,22</sub> | 10.7<br><sub>9,9,10,8,10</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>4,7,1,1,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 3.1<br><sub>3,3,2,3,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>1,1,2,0,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.5 | 1.4 | 17.0 |
| Jalen Duren (DET) | 98% | 20.5<br><sub>-,-,-,-,17</sub> | 12.4<br><sub>-,-,-,-,11</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 7.2<br><sub>-,-,-,-,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 1.7<br><sub>-,-,-,-,3</sub> |  | 0.1<br><sub>-,-,-,-,2</sub> |  | 0.6 | 0.8 | 1.4 | 21.3 |
| Paul Reed (DET) | 100% | 20.4<br><sub>12,-,-,-,-</sub> | 10.3<br><sub>2,-,-,-,-</sub> |  | 5.6<br><sub>1,-,-,-,-</sub> |  | 1.7<br><sub>2,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 1.2 | 0.9 | 1.1 | 17.6 |
| Ronald Holland II (DET) | 99% | 17.5<br><sub>14,19,19,16,21</sub> | 7.5<br><sub>6,8,5,9,11</sub> |  | 3.5<br><sub>3,1,5,3,3</sub> |  | 1.5<br><sub>1,2,2,0,2</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.8 | 0.4 | 0.8 | 12.4 |
| Ebuka Okorie (DET) | 72% | 15.1<br><sub>-,20,15,15,19</sub> | 6.7<br><sub>-,5,13,10,4</sub> |  | 1.2<br><sub>-,1,1,0,0</sub> |  | 1.4<br><sub>-,2,1,0,2</sub> |  | 0.5<br><sub>-,0,0,0,0</sub> |  | 0.6 | 0.1 | 0.9 | 9.3 |
| Chaz Lanier (DET) | 67% | 14.1<br><sub>2,4,-,10,23</sub> | 5.3<br><sub>0,0,-,5,14</sub> |  | 1.1<br><sub>0,1,-,0,1</sub> |  | 0.8<br><sub>0,0,-,0,3</sub> |  | 0.9<br><sub>0,0,-,1,4</sub> |  | 0.4 | 0.1 | 0.3 | 7.2 |
| Tolu Smith (DET) | 80% | 14.1<br><sub>4,24,21,25,16</sub> | 4.9<br><sub>1,11,6,4,0</sub> |  | 4.8<br><sub>1,10,8,9,6</sub> |  | 0.9<br><sub>0,0,4,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.7 | 0.7 | 10.6 |
| Elijah Harkless (DET) | 58% | 10.1<br><sub>13,-,-,-,2</sub> | 3.4<br><sub>0,-,-,-,0</sub> |  | 1.2<br><sub>1,-,-,-,0</sub> |  | 2.4<br><sub>2,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.7 | 7.0 |
| Isaac Jones (DET) | 38% | 5.6<br><sub>-,-,-,5,-</sub> | 2.0<br><sub>-,-,-,4,-</sub> |  | 1.6<br><sub>-,-,-,1,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.3 | 3.9 |

</details>

<details><summary>if Isaiah Joe plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell (CLE) | 99% | 33.8<br><sub>37,29,37,36,34</sub> | 24.0<br><sub>31,20,38,23,18</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>5,5,4,6,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 4.8<br><sub>8,3,4,7,7</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>4,2,6,2,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.4 | 0.4 | 3.0 | 33.0 |
| James Harden (CLE) | 99% | 33.4<br><sub>35,26,37,36,33</sub> | 18.4<br><sub>12,20,16,24,26</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>5,5,3,5,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 6.2<br><sub>5,4,9,9,7</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.4<br><sub>4,2,3,3,4</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.5 | 3.4 | 28.8 |
| Evan Mobley (CLE) | 99% | 31.9<br><sub>-,25,36,35,35</sub> | 15.2<br><sub>-,2,25,12,24</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 7.7<br><sub>-,6,10,8,12</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 3.1<br><sub>-,1,4,4,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>-,0,1,2,3</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.8 | 1.3 | 1.9 | 26.0 |
| Jarrett Allen (CLE) | 98% | 27.3<br><sub>32,24,24,32,28</sub> | 11.7<br><sub>14,7,4,15,14</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 7.8<br><sub>9,4,3,12,7</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>4,1,0,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.0 | 1.3 | 21.0 |
| Sam Merrill (CLE) | 99% | 23.3<br><sub>26,18,28,30,30</sub> | 8.1<br><sub>5,4,6,12,12</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>0,1,4,2,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>5,1,2,2,2</sub> |  | 1.4<br><sub>1,0,0,4,4</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.8 | 0.2 | 0.7 | 11.9 |
| Peyton Watson (CLE) | 97% | 22.6<br><sub>31,22,31,21,18</sub> | 9.7<br><sub>18,2,7,10,7</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>4,4,4,2,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>0,1,4,0,1</sub> |  | 1.0<br><sub>4,0,0,0,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.7 | 0.9 | 1.3 | 14.5 |
| Meleek Thomas (CLE) | 98% | 17.9<br><sub>-,-,21,17,18</sub> | 8.0<br><sub>-,-,6,13,8</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>-,-,3,2,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.3<br><sub>-,-,2,1,0</sub> |  | 1.1<br><sub>-,-,0,2,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.8 | 0.1 | 0.9 | 11.2 |
| Jaylon Tyson (CLE) | 88% | 13.1<br><sub>24,29,-,13,3</sub> | 5.0<br><sub>3,10,-,0,0</sub> |  | 2.0<br><sub>1,3,-,0,0</sub> |  | 1.0<br><sub>0,2,-,0,0</sub> |  | 0.5<br><sub>1,2,-,0,0</sub> |  | 0.4 | 0.2 | 0.8 | 8.0 |
| Thomas Bryant (CLE) | 58% | 12.9<br><sub>16,-,-,-,15</sub> | 5.6<br><sub>6,-,-,-,5</sub> |  | 3.5<br><sub>3,-,-,-,2</sub> |  | 0.6<br><sub>0,-,-,-,2</sub> |  | 0.6<br><sub>1,-,-,-,1</sub> |  | 0.3 | 0.4 | 0.6 | 9.6 |
| Craig Porter Jr. (CLE) | 58% | 9.0<br><sub>1,-,-,-,17</sub> | 2.2<br><sub>0,-,-,-,11</sub> |  | 1.7<br><sub>0,-,-,-,3</sub> |  | 1.4<br><sub>0,-,-,-,3</sub> |  | 0.1<br><sub>0,-,-,-,1</sub> |  | 0.4 | 0.2 | 0.6 | 5.3 |
| Tyrese Proctor (CLE) | 98% | 8.8<br><sub>20,27,6,5,3</sub> | 3.4<br><sub>8,6,0,0,0</sub> |  | 1.1<br><sub>2,4,0,1,2</sub> |  | 0.9<br><sub>1,1,0,0,0</sub> |  | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.3 |
| Mario Hezonja (CLE) | 64% | 8.5<br><sub>11,15,-,-,3</sub> | 3.6<br><sub>7,4,-,-,3</sub> |  | 2.2<br><sub>2,5,-,-,0</sub> |  | 0.7<br><sub>0,1,-,-,0</sub> |  | 0.3<br><sub>0,0,-,-,0</sub> |  | 0.2 | 0.1 | 0.5 | 6.4 |
| Norchad Omier (CLE) | 86% | 8.4<br><sub>-,17,15,15,3</sub> | 2.6<br><sub>-,8,2,4,2</sub> |  | 2.7<br><sub>-,9,5,5,0</sub> |  | 0.7<br><sub>-,1,2,0,1</sub> |  | 0.1<br><sub>-,1,0,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 6.0 |
| Daniss Jenkins (DET) | 99% | 32.3<br><sub>37,28,33,35,31</sub> | 15.8<br><sub>22,20,23,21,14</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>2,1,2,2,5</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 4.9<br><sub>3,6,4,3,5</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>4,4,5,5,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.2 | 1.9 | 24.1 |
| Ausar Thompson (DET) | 99% | 30.8<br><sub>35,29,30,32,28</sub> | 11.9<br><sub>18,12,9,12,12</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 8.1<br><sub>13,11,8,9,11</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>10,7,2,6,5</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.7 | 1.4 | 1.8 | 25.5 |
| Duncan Robinson (DET) | 99% | 30.0<br><sub>30,30,32,32,30</sub> | 15.1<br><sub>10,15,18,10,17</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>1,2,3,3,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>3,2,2,2,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>1,3,3,1,3</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.2 | 1.0 | 19.9 |
| Isaiah Joe (DET) | 100% | 28.3<br><sub>32,31,32,35,-</sub> | 14.1<br><sub>21,12,5,15,-</sub> | 13.5 · – | 3.0<br><sub>1,5,3,4,-</sub> | 2.5 | 2.8<br><sub>0,8,4,7,-</sub> | 2.5 | 2.7<br><sub>5,2,1,3,-</sub> | 2.5 | 1.3 | 0.2 | 1.0 | 19.9 |
| John Collins (DET) | 99% | 26.9<br><sub>28,24,33,18,30</sub> | 14.0<br><sub>14,18,19,8,15</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>3,4,9,1,5</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.2<br><sub>0,1,2,2,2</sub> |  | 1.5<br><sub>2,4,2,0,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.8 | 1.4 | 20.5 |
| Kevin Huerter (DET) | 99% | 24.8<br><sub>31,31,25,19,22</sub> | 10.0<br><sub>9,9,10,8,10</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>4,7,1,1,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.9<br><sub>3,3,2,3,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.3<br><sub>1,1,2,0,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.5 | 1.3 | 16.0 |
| Jalen Duren (DET) | 98% | 20.2<br><sub>-,-,-,-,17</sub> | 12.0<br><sub>-,-,-,-,11</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 7.2<br><sub>-,-,-,-,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 1.7<br><sub>-,-,-,-,3</sub> |  | 0.1<br><sub>-,-,-,-,2</sub> |  | 0.6 | 0.8 | 1.4 | 20.9 |
| Ronald Holland II (DET) | 99% | 18.4<br><sub>14,19,19,16,21</sub> | 7.7<br><sub>6,8,5,9,11</sub> |  | 3.7<br><sub>3,1,5,3,3</sub> |  | 1.5<br><sub>1,2,2,0,2</sub> |  | 0.6<br><sub>0,0,0,0,1</sub> |  | 0.8 | 0.4 | 0.9 | 13.0 |
| Tolu Smith (DET) | 80% | 15.3<br><sub>4,24,21,25,16</sub> | 5.3<br><sub>1,11,6,4,0</sub> |  | 5.1<br><sub>1,10,8,9,6</sub> |  | 1.0<br><sub>0,0,4,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.8 | 0.8 | 11.4 |
| Ebuka Okorie (DET) | 72% | 13.9<br><sub>-,20,15,15,19</sub> | 6.2<br><sub>-,5,13,10,4</sub> |  | 1.1<br><sub>-,1,1,0,0</sub> |  | 1.3<br><sub>-,2,1,0,2</sub> |  | 0.4<br><sub>-,0,0,0,0</sub> |  | 0.6 | 0.1 | 0.8 | 8.6 |
| Chaz Lanier (DET) | 67% | 12.3<br><sub>2,4,-,10,23</sub> | 4.5<br><sub>0,0,-,5,14</sub> |  | 0.9<br><sub>0,1,-,0,1</sub> |  | 0.7<br><sub>0,0,-,0,3</sub> |  | 0.7<br><sub>0,0,-,1,4</sub> |  | 0.3 | 0.1 | 0.2 | 6.1 |
| Elijah Harkless (DET) | 58% | 8.8<br><sub>13,-,-,-,2</sub> | 2.9<br><sub>0,-,-,-,0</sub> |  | 1.1<br><sub>1,-,-,-,0</sub> |  | 2.1<br><sub>2,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 6.1 |
| Isaac Jones (DET) | 38% | 5.6<br><sub>-,-,-,5,-</sub> | 2.0<br><sub>-,-,-,4,-</sub> |  | 1.6<br><sub>-,-,-,1,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.3 | 3.9 |

</details>


### GSW @ TOR
Out: Scottie Barnes (TOR), Trayce Jackson-Davis (TOR), Kawhi Leonard (TOR), Jimmy Butler III (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 107.9–109.2 | GSW 47% | 2.14 / 1.88 | TOR -1.5 | 217.5 | TOR +2.5 covers 59%; o224.5 34% |
| Expected (weighted by chance each plays) | 110.1–110.4 | GSW 49% | 2.04 / 1.96 | TOR +0.5 | 220.5 | TOR +2.5 covers 57%; o224.5 42% |
| if Collin Murray-Boyles plays | 107.2–110.3 | GSW 41% | 2.42 / 1.70 | TOR -3.5 | 217.5 | TOR +2.5 covers 65%; o224.5 35% |
| if Stephen Curry plays | 110.4–109.7 | GSW 52% | 1.92 / 2.09 | TOR +1.5 | 220.5 | TOR +2.5 covers 54%; o224.5 41% |
| if Draymond Green plays | 109.2–109.4 | GSW 49% | 2.02 / 1.98 | TOR +0.5 | 218.5 | TOR +2.5 covers 57%; o224.5 37% |
| if De'Anthony Melton plays | 110.0–109.4 | GSW 52% | 1.92 / 2.08 | TOR +1.5 | 219.5 | TOR +2.5 covers 54%; o224.5 39% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Collin Murray-Boyles (TOR) | Questionable | 55% | 25.0 | 11.7 | 5.6 | 2.1 | 0.6 | 1.3 | 1.1 | 1.8 | 19.3 | full tables below |
| Stephen Curry (GSW) | Questionable | 55% | 31.7 | 26.5 | 3.6 | 4.8 | 4.5 | 1.0 | 0.4 | 3.0 | 34.9 | full tables below |
| Draymond Green (GSW) | Questionable | 55% | 28.2 | 6.5 | 5.0 | 5.7 | 0.8 | 1.0 | 0.6 | 2.8 | 17.2 | full tables below |
| De'Anthony Melton (GSW) | Questionable | 55% | 26.2 | 11.7 | 3.7 | 3.3 | 1.9 | 1.4 | 0.5 | 2.3 | 18.7 | full tables below |

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Yaxel Lendeborg | 99% | 34.6<br><sub>26,33,36,33,29</sub> | 20.5<br><sub>8,25,27,12,15</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 7.2<br><sub>9,9,7,8,5</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 5.1<br><sub>4,8,9,3,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>0,0,3,2,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.7 | 3.6 | 32.8 |
| Brandin Podziemski | 99% | 34.5<br><sub>37,33,37,30,31</sub> | 17.9<br><sub>12,23,24,4,26</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>9,7,6,6,4</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 4.8<br><sub>1,7,6,5,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>3,3,4,1,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.3 | 2.5 | 27.7 |
| Gui Santos | 98% | 27.2<br><sub>22,24,25,22,25</sub> | 11.2<br><sub>13,16,6,6,16</sub> |  | 4.5<br><sub>8,1,1,2,2</sub> |  | 3.2<br><sub>1,6,4,3,2</sub> |  | 1.2<br><sub>2,4,0,0,2</sub> |  | 0.9 | 0.4 | 2.0 | 18.9 |
| Will Richard | 67% | 23.8<br><sub>9,18,-,-,21</sub> | 6.8<br><sub>0,2,-,-,6</sub> |  | 2.8<br><sub>0,4,-,-,3</sub> |  | 1.6<br><sub>3,0,-,-,0</sub> |  | 0.8<br><sub>0,0,-,-,0</sub> |  | 1.1 | 0.2 | 1.0 | 11.2 |
| Charles Bassey | 99% | 22.7<br><sub>18,21,24,15,19</sub> | 10.3<br><sub>14,14,12,5,4</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 8.0<br><sub>11,9,7,2,6</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 1.3<br><sub>1,0,3,1,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.2 | 1.5 | 19.6 |
| Georges Niang | 99% | 22.4<br><sub>25,24,18,16,14</sub> | 8.6<br><sub>2,9,6,7,2</sub> |  | 3.0<br><sub>4,3,2,1,3</sub> |  | 1.4<br><sub>0,4,0,2,0</sub> |  | 1.4<br><sub>0,1,2,1,0</sub> |  | 0.4 | 0.2 | 1.2 | 13.0 |
| Brandon Williams | 97% | 21.4<br><sub>15,18,13,15,17</sub> | 13.4<br><sub>13,12,2,22,11</sub> |  | 2.6<br><sub>1,3,0,1,3</sub> |  | 3.2<br><sub>1,2,0,0,1</sub> |  | 0.9<br><sub>0,1,0,3,1</sub> |  | 0.8 | 0.3 | 1.9 | 19.2 |
| Gary Payton II | 98% | 20.2<br><sub>-,14,10,14,17</sub> | 7.4<br><sub>-,0,0,4,4</sub> |  | 3.4<br><sub>-,3,4,1,4</sub> |  | 1.6<br><sub>-,1,2,3,1</sub> |  | 0.6<br><sub>-,0,0,0,0</sub> |  | 1.0 | 0.3 | 1.0 | 12.4 |
| Al Horford | 99% | 18.6<br><sub>7,22,21,5,15</sub> | 5.8<br><sub>0,12,5,0,5</sub> |  | 3.9<br><sub>3,4,4,0,0</sub> |  | 2.0<br><sub>0,4,2,0,1</sub> |  | 0.8<br><sub>0,4,1,0,1</sub> |  | 0.5 | 0.9 | 0.6 | 11.7 |
| LJ Cryer | 58% | 17.3<br><sub>-,3,-,-,15</sub> | 7.8<br><sub>-,6,-,-,10</sub> |  | 1.3<br><sub>-,0,-,-,4</sub> |  | 1.7<br><sub>-,0,-,-,0</sub> |  | 1.4<br><sub>-,2,-,-,2</sub> |  | 0.4 | 0.1 | 0.9 | 10.8 |
| Graham Ike | 88% | 13.8<br><sub>2,-,2,-,6</sub> | 5.3<br><sub>0,-,0,-,1</sub> |  | 3.0<br><sub>1,-,0,-,1</sub> |  | 1.5<br><sub>0,-,0,-,2</sub> |  | 0.3<br><sub>0,-,0,-,0</sub> |  | 0.5 | 0.6 | 0.8 | 9.8 |
| Malevy Leons | 52% | 11.9<br><sub>-,3,-,-,7</sub> | 3.3<br><sub>-,0,-,-,6</sub> |  | 2.2<br><sub>-,2,-,-,0</sub> |  | 0.7<br><sub>-,2,-,-,1</sub> |  | 0.1<br><sub>-,0,-,-,1</sub> |  | 0.5 | 0.4 | 0.6 | 6.2 |

</details>

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett | 99% | 35.7<br><sub>-,23,29,-,33</sub> | 24.5<br><sub>-,17,16,-,17</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 6.3<br><sub>-,3,2,-,4</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 5.1<br><sub>-,3,5,-,2</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>-,2,2,-,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.4 | 3.3 | 35.9 |
| Immanuel Quickley | 98% | 34.9<br><sub>32,35,33,32,28</sub> | 19.0<br><sub>8,16,12,17,9</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>4,7,5,5,5</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 8.3<br><sub>10,11,11,2,6</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>1,3,1,0,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.1 | 2.1 | 31.7 |
| Ja'Kobe Walter | 99% | 34.3<br><sub>30,33,36,30,32</sub> | 14.1<br><sub>5,5,21,2,12</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>4,3,6,3,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.4<br><sub>1,3,1,2,4</sub> |  | 2.4<br><sub>1,1,3,0,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.5 | 0.3 | 1.4 | 20.5 |
| Jakob Poeltl | 98% | 31.7<br><sub>34,23,33,29,30</sub> | 14.2<br><sub>18,10,14,10,24</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 9.1<br><sub>10,9,13,1,4</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>2,0,1,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.2 | 1.0 | 1.9 | 26.0 |
| Allen Graves | 99% | 29.2<br><sub>20,16,13,15,32</sub> | 9.8<br><sub>0,2,0,7,4</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 5.6<br><sub>4,3,3,2,7</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>0,1,0,0,0</sub> |  | 1.3<br><sub>0,0,0,1,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.4 | 1.1 | 16.7 |
| Jamison Battle | 42% | 26.6<br><sub>25,22,17,30,-</sub> | 12.1<br><sub>14,23,7,15,-</sub> |  | 4.4<br><sub>5,2,4,11,-</sub> |  | 1.1<br><sub>2,0,1,2,-</sub> |  | 2.1<br><sub>3,7,1,2,-</sub> |  | 0.7 | 0.1 | 1.0 | 17.6 |
| Jamal Shead | 99% | 25.2<br><sub>26,21,20,18,20</sub> | 9.5<br><sub>3,10,9,3,3</sub> |  | 1.9<br><sub>3,2,1,0,3</sub> |  | 6.4<br><sub>8,4,3,0,8</sub> |  | 1.1<br><sub>0,1,1,1,0</sub> |  | 1.1 | 0.2 | 1.9 | 17.9 |
| Alijah Martin | 91% | 19.1<br><sub>19,5,17,16,16</sub> | 7.0<br><sub>9,5,5,3,3</sub> |  | 2.7<br><sub>1,1,4,3,4</sub> |  | 1.3<br><sub>1,0,1,1,0</sub> |  | 0.7<br><sub>0,1,1,1,0</sub> |  | 0.7 | 0.2 | 1.1 | 11.0 |
| Malachi Smith | 67% | 18.0<br><sub>-,-,-,15,13</sub> | 6.4<br><sub>-,-,-,8,6</sub> |  | 2.6<br><sub>-,-,-,2,1</sub> |  | 2.3<br><sub>-,-,-,1,0</sub> |  | 0.7<br><sub>-,-,-,2,1</sub> |  | 0.6 | 0.2 | 0.8 | 11.3 |
| Kyle Anderson | 52% | 16.0<br><sub>-,-,-,5,2</sub> | 4.7<br><sub>-,-,-,2,0</sub> |  | 3.0<br><sub>-,-,-,1,1</sub> |  | 2.8<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.7 | 0.5 | 0.8 | 10.5 |
| Nate Bittle | 67% | 12.7<br><sub>-,-,7,11,7</sub> | 4.7<br><sub>-,-,2,3,0</sub> |  | 2.3<br><sub>-,-,1,0,3</sub> |  | 0.7<br><sub>-,-,0,1,1</sub> |  | 0.6<br><sub>-,-,0,1,0</sub> |  | 0.4 | 0.5 | 0.5 | 7.7 |

</details>

<details><summary>if De'Anthony Melton plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 99% | 34.6<br><sub>37,33,37,30,31</sub> | 17.4<br><sub>12,23,24,4,26</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>9,7,6,6,4</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 4.3<br><sub>1,7,6,5,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>3,3,4,1,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.3 | 2.3 | 26.7 |
| Yaxel Lendeborg (GSW) | 99% | 33.9<br><sub>26,33,36,33,29</sub> | 19.4<br><sub>8,25,27,12,15</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>9,9,7,8,5</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 4.6<br><sub>4,8,9,3,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.7<br><sub>0,0,3,2,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.7 | 3.4 | 31.1 |
| De'Anthony Melton (GSW) | 100% | 26.2<br><sub>22,-,24,25,-</sub> | 11.7<br><sub>6,-,10,19,-</sub> |  | 3.7<br><sub>5,-,3,2,-</sub> |  | 3.3<br><sub>3,-,3,2,-</sub> |  | 1.9<br><sub>0,-,2,5,-</sub> |  | 1.4 | 0.5 | 2.3 | 18.7 |
| Gui Santos (GSW) | 98% | 24.4<br><sub>22,24,25,22,25</sub> | 10.2<br><sub>13,16,6,6,16</sub> |  | 4.1<br><sub>8,1,1,2,2</sub> |  | 2.6<br><sub>1,6,4,3,2</sub> |  | 1.1<br><sub>2,4,0,0,2</sub> |  | 0.8 | 0.3 | 1.8 | 16.8 |
| Charles Bassey (GSW) | 99% | 20.9<br><sub>18,21,24,15,19</sub> | 9.8<br><sub>14,14,12,5,4</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 7.4<br><sub>11,9,7,2,6</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 1.1<br><sub>1,0,3,1,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.4 | 18.2 |
| Will Richard (GSW) | 67% | 20.0<br><sub>9,18,-,-,21</sub> | 5.8<br><sub>0,2,-,-,6</sub> |  | 2.4<br><sub>0,4,-,-,3</sub> |  | 1.2<br><sub>3,0,-,-,0</sub> |  | 0.6<br><sub>0,0,-,-,0</sub> |  | 0.9 | 0.2 | 0.8 | 9.4 |
| Georges Niang (GSW) | 99% | 18.9<br><sub>25,24,18,16,14</sub> | 7.3<br><sub>2,9,6,7,2</sub> |  | 2.6<br><sub>4,3,2,1,3</sub> |  | 1.1<br><sub>0,4,0,2,0</sub> |  | 1.1<br><sub>0,1,2,1,0</sub> |  | 0.3 | 0.2 | 1.0 | 11.0 |
| Brandon Williams (GSW) | 97% | 18.6<br><sub>15,18,13,15,17</sub> | 11.9<br><sub>13,12,2,22,11</sub> |  | 2.2<br><sub>1,3,0,1,3</sub> |  | 2.6<br><sub>1,2,0,0,1</sub> |  | 0.8<br><sub>0,1,0,3,1</sub> |  | 0.6 | 0.3 | 1.6 | 16.7 |
| Gary Payton II (GSW) | 98% | 17.4<br><sub>-,14,10,14,17</sub> | 6.1<br><sub>-,0,0,4,4</sub> |  | 2.9<br><sub>-,3,4,1,4</sub> |  | 1.3<br><sub>-,1,2,3,1</sub> |  | 0.4<br><sub>-,0,0,0,0</sub> |  | 0.8 | 0.2 | 0.9 | 10.3 |
| Al Horford (GSW) | 99% | 16.4<br><sub>7,22,21,5,15</sub> | 5.2<br><sub>0,12,5,0,5</sub> |  | 3.5<br><sub>3,4,4,0,0</sub> |  | 1.7<br><sub>0,4,2,0,1</sub> |  | 0.7<br><sub>0,4,1,0,1</sub> |  | 0.4 | 0.8 | 0.5 | 10.4 |
| LJ Cryer (GSW) | 58% | 14.2<br><sub>-,3,-,-,15</sub> | 6.6<br><sub>-,6,-,-,10</sub> |  | 1.1<br><sub>-,0,-,-,4</sub> |  | 1.3<br><sub>-,0,-,-,0</sub> |  | 1.1<br><sub>-,2,-,-,2</sub> |  | 0.3 | 0.1 | 0.7 | 9.1 |
| Graham Ike (GSW) | 88% | 10.9<br><sub>2,-,2,-,6</sub> | 4.3<br><sub>0,-,0,-,1</sub> |  | 2.4<br><sub>1,-,0,-,1</sub> |  | 1.1<br><sub>0,-,0,-,2</sub> |  | 0.2<br><sub>0,-,0,-,0</sub> |  | 0.4 | 0.5 | 0.7 | 7.8 |
| Malevy Leons (GSW) | 52% | 8.9<br><sub>-,3,-,-,7</sub> | 2.6<br><sub>-,0,-,-,6</sub> |  | 1.7<br><sub>-,2,-,-,0</sub> |  | 0.6<br><sub>-,2,-,-,1</sub> |  | 0.1<br><sub>-,0,-,-,1</sub> |  | 0.4 | 0.3 | 0.5 | 4.8 |
| RJ Barrett (TOR) | 99% | 35.7<br><sub>-,23,29,-,33</sub> | 24.5<br><sub>-,17,16,-,17</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 6.3<br><sub>-,3,2,-,4</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 5.1<br><sub>-,3,5,-,2</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>-,2,2,-,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.4 | 3.3 | 35.8 |
| Immanuel Quickley (TOR) | 98% | 34.9<br><sub>32,35,33,32,28</sub> | 19.1<br><sub>8,16,12,17,9</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>4,7,5,5,5</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 8.3<br><sub>10,11,11,2,6</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>1,3,1,0,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.3 | 0.1 | 2.1 | 31.8 |
| Ja'Kobe Walter (TOR) | 99% | 34.3<br><sub>30,33,36,30,32</sub> | 14.0<br><sub>5,5,21,2,12</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>4,3,6,3,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.4<br><sub>1,3,1,2,4</sub> |  | 2.4<br><sub>1,1,3,0,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.5 | 0.3 | 1.4 | 20.4 |
| Jakob Poeltl (TOR) | 98% | 31.7<br><sub>34,23,33,29,30</sub> | 14.3<br><sub>18,10,14,10,24</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 9.1<br><sub>10,9,13,1,4</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>2,0,1,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.2 | 1.0 | 1.9 | 26.1 |
| Allen Graves (TOR) | 99% | 29.3<br><sub>20,16,13,15,32</sub> | 9.9<br><sub>0,2,0,7,4</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 5.6<br><sub>4,3,3,2,7</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>0,1,0,0,0</sub> |  | 1.3<br><sub>0,0,0,1,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.3 | 1.1 | 16.7 |
| Jamison Battle (TOR) | 42% | 26.6<br><sub>25,22,17,30,-</sub> | 12.2<br><sub>14,23,7,15,-</sub> |  | 4.4<br><sub>5,2,4,11,-</sub> |  | 1.1<br><sub>2,0,1,2,-</sub> |  | 2.1<br><sub>3,7,1,2,-</sub> |  | 0.7 | 0.1 | 1.0 | 17.7 |
| Jamal Shead (TOR) | 99% | 25.2<br><sub>26,21,20,18,20</sub> | 9.5<br><sub>3,10,9,3,3</sub> |  | 1.9<br><sub>3,2,1,0,3</sub> |  | 6.5<br><sub>8,4,3,0,8</sub> |  | 1.1<br><sub>0,1,1,1,0</sub> |  | 1.1 | 0.2 | 1.9 | 17.9 |
| Alijah Martin (TOR) | 91% | 19.0<br><sub>19,5,17,16,16</sub> | 7.0<br><sub>9,5,5,3,3</sub> |  | 2.8<br><sub>1,1,4,3,4</sub> |  | 1.3<br><sub>1,0,1,1,0</sub> |  | 0.7<br><sub>0,1,1,1,0</sub> |  | 0.7 | 0.2 | 1.1 | 11.0 |
| Malachi Smith (TOR) | 67% | 17.9<br><sub>-,-,-,15,13</sub> | 6.4<br><sub>-,-,-,8,6</sub> |  | 2.6<br><sub>-,-,-,2,1</sub> |  | 2.2<br><sub>-,-,-,1,0</sub> |  | 0.7<br><sub>-,-,-,2,1</sub> |  | 0.6 | 0.2 | 0.8 | 11.3 |
| Kyle Anderson (TOR) | 52% | 16.0<br><sub>-,-,-,5,2</sub> | 4.8<br><sub>-,-,-,2,0</sub> |  | 2.9<br><sub>-,-,-,1,1</sub> |  | 2.8<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.7 | 0.5 | 0.8 | 10.4 |
| Nate Bittle (TOR) | 67% | 12.8<br><sub>-,-,7,11,7</sub> | 4.7<br><sub>-,-,2,3,0</sub> |  | 2.3<br><sub>-,-,1,0,3</sub> |  | 0.7<br><sub>-,-,0,1,1</sub> |  | 0.6<br><sub>-,-,0,1,0</sub> |  | 0.4 | 0.5 | 0.5 | 7.7 |

</details>

<details><summary>if Collin Murray-Boyles plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Yaxel Lendeborg (GSW) | 99% | 34.5<br><sub>26,33,36,33,29</sub> | 20.5<br><sub>8,25,27,12,15</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 7.2<br><sub>9,9,7,8,5</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 5.1<br><sub>4,8,9,3,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>0,0,3,2,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.7 | 3.5 | 32.8 |
| Brandin Podziemski (GSW) | 99% | 34.5<br><sub>37,33,37,30,31</sub> | 17.9<br><sub>12,23,24,4,26</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>9,7,6,6,4</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 4.8<br><sub>1,7,6,5,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>3,3,4,1,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.2 | 2.5 | 27.8 |
| Gui Santos (GSW) | 98% | 27.3<br><sub>22,24,25,22,25</sub> | 11.2<br><sub>13,16,6,6,16</sub> |  | 4.5<br><sub>8,1,1,2,2</sub> |  | 3.2<br><sub>1,6,4,3,2</sub> |  | 1.3<br><sub>2,4,0,0,2</sub> |  | 1.0 | 0.4 | 2.0 | 18.9 |
| Will Richard (GSW) | 67% | 24.0<br><sub>9,18,-,-,21</sub> | 6.8<br><sub>0,2,-,-,6</sub> |  | 2.8<br><sub>0,4,-,-,3</sub> |  | 1.6<br><sub>3,0,-,-,0</sub> |  | 0.8<br><sub>0,0,-,-,0</sub> |  | 1.1 | 0.2 | 1.0 | 11.3 |
| Charles Bassey (GSW) | 99% | 22.7<br><sub>18,21,24,15,19</sub> | 10.3<br><sub>14,14,12,5,4</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 8.0<br><sub>11,9,7,2,6</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 1.3<br><sub>1,0,3,1,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.5 | 19.6 |
| Georges Niang (GSW) | 99% | 22.3<br><sub>25,24,18,16,14</sub> | 8.5<br><sub>2,9,6,7,2</sub> |  | 3.0<br><sub>4,3,2,1,3</sub> |  | 1.4<br><sub>0,4,0,2,0</sub> |  | 1.3<br><sub>0,1,2,1,0</sub> |  | 0.4 | 0.2 | 1.2 | 12.9 |
| Brandon Williams (GSW) | 97% | 21.4<br><sub>15,18,13,15,17</sub> | 13.2<br><sub>13,12,2,22,11</sub> |  | 2.6<br><sub>1,3,0,1,3</sub> |  | 3.2<br><sub>1,2,0,0,1</sub> |  | 0.9<br><sub>0,1,0,3,1</sub> |  | 0.7 | 0.3 | 1.9 | 19.1 |
| Gary Payton II (GSW) | 98% | 20.2<br><sub>-,14,10,14,17</sub> | 7.3<br><sub>-,0,0,4,4</sub> |  | 3.4<br><sub>-,3,4,1,4</sub> |  | 1.6<br><sub>-,1,2,3,1</sub> |  | 0.6<br><sub>-,0,0,0,0</sub> |  | 1.0 | 0.3 | 1.0 | 12.4 |
| Al Horford (GSW) | 99% | 18.5<br><sub>7,22,21,5,15</sub> | 5.8<br><sub>0,12,5,0,5</sub> |  | 3.8<br><sub>3,4,4,0,0</sub> |  | 2.0<br><sub>0,4,2,0,1</sub> |  | 0.8<br><sub>0,4,1,0,1</sub> |  | 0.5 | 0.9 | 0.6 | 11.6 |
| LJ Cryer (GSW) | 58% | 17.4<br><sub>-,3,-,-,15</sub> | 7.8<br><sub>-,6,-,-,10</sub> |  | 1.3<br><sub>-,0,-,-,4</sub> |  | 1.7<br><sub>-,0,-,-,0</sub> |  | 1.4<br><sub>-,2,-,-,2</sub> |  | 0.4 | 0.1 | 0.9 | 10.9 |
| Graham Ike (GSW) | 88% | 13.9<br><sub>2,-,2,-,6</sub> | 5.3<br><sub>0,-,0,-,1</sub> |  | 3.0<br><sub>1,-,0,-,1</sub> |  | 1.5<br><sub>0,-,0,-,2</sub> |  | 0.3<br><sub>0,-,0,-,0</sub> |  | 0.5 | 0.6 | 0.8 | 9.8 |
| Malevy Leons (GSW) | 52% | 11.9<br><sub>-,3,-,-,7</sub> | 3.3<br><sub>-,0,-,-,6</sub> |  | 2.2<br><sub>-,2,-,-,0</sub> |  | 0.7<br><sub>-,2,-,-,1</sub> |  | 0.1<br><sub>-,0,-,-,1</sub> |  | 0.5 | 0.4 | 0.6 | 6.2 |
| RJ Barrett (TOR) | 99% | 35.2<br><sub>-,23,29,-,33</sub> | 23.6<br><sub>-,17,16,-,17</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 6.0<br><sub>-,3,2,-,4</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 5.0<br><sub>-,3,5,-,2</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>-,2,2,-,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.4 | 2.9 | 34.6 |
| Immanuel Quickley (TOR) | 98% | 33.9<br><sub>32,35,33,32,28</sub> | 18.2<br><sub>8,16,12,17,9</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>4,7,5,5,5</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 8.1<br><sub>10,11,11,2,6</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>1,3,1,0,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.3 | 0.1 | 2.0 | 30.4 |
| Ja'Kobe Walter (TOR) | 99% | 32.7<br><sub>30,33,36,30,32</sub> | 12.6<br><sub>5,5,21,2,12</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>4,3,6,3,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>1,3,1,2,4</sub> |  | 2.1<br><sub>1,1,3,0,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.4 | 0.3 | 1.2 | 18.6 |
| Jakob Poeltl (TOR) | 98% | 30.2<br><sub>34,23,33,29,30</sub> | 13.1<br><sub>18,10,14,10,24</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 8.7<br><sub>10,9,13,1,4</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>2,0,1,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.0 | 1.8 | 24.2 |
| Allen Graves (TOR) | 99% | 27.2<br><sub>20,16,13,15,32</sub> | 8.6<br><sub>0,2,0,7,4</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 5.1<br><sub>4,3,3,2,7</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.1<br><sub>0,1,0,0,0</sub> |  | 1.1<br><sub>0,0,0,1,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.4 | 0.9 | 14.8 |
| Collin Murray-Boyles (TOR) | 100% | 25.0<br><sub>14,25,-,-,-</sub> | 11.7<br><sub>6,15,-,-,-</sub> |  | 5.6<br><sub>4,5,-,-,-</sub> |  | 2.1<br><sub>2,1,-,-,-</sub> |  | 0.6<br><sub>1,1,-,-,-</sub> |  | 1.3 | 1.1 | 1.8 | 19.3 |
| Jamison Battle (TOR) | 42% | 24.0<br><sub>25,22,17,30,-</sub> | 11.1<br><sub>14,23,7,15,-</sub> |  | 3.8<br><sub>5,2,4,11,-</sub> |  | 0.9<br><sub>2,0,1,2,-</sub> |  | 1.9<br><sub>3,7,1,2,-</sub> |  | 0.6 | 0.1 | 0.8 | 15.9 |
| Jamal Shead (TOR) | 99% | 23.0<br><sub>26,21,20,18,20</sub> | 8.5<br><sub>3,10,9,3,3</sub> |  | 1.7<br><sub>3,2,1,0,3</sub> |  | 6.0<br><sub>8,4,3,0,8</sub> |  | 1.0<br><sub>0,1,1,1,0</sub> |  | 1.0 | 0.2 | 1.7 | 16.2 |
| Alijah Martin (TOR) | 91% | 16.5<br><sub>19,5,17,16,16</sub> | 5.9<br><sub>9,5,5,3,3</sub> |  | 2.3<br><sub>1,1,4,3,4</sub> |  | 1.1<br><sub>1,0,1,1,0</sub> |  | 0.5<br><sub>0,1,1,1,0</sub> |  | 0.7 | 0.2 | 1.0 | 9.4 |
| Malachi Smith (TOR) | 67% | 15.3<br><sub>-,-,-,15,13</sub> | 5.5<br><sub>-,-,-,8,6</sub> |  | 2.1<br><sub>-,-,-,2,1</sub> |  | 2.0<br><sub>-,-,-,1,0</sub> |  | 0.6<br><sub>-,-,-,2,1</sub> |  | 0.6 | 0.2 | 0.7 | 9.6 |
| Kyle Anderson (TOR) | 52% | 11.8<br><sub>-,-,-,5,2</sub> | 3.4<br><sub>-,-,-,2,0</sub> |  | 2.2<br><sub>-,-,-,1,1</sub> |  | 2.1<br><sub>-,-,-,1,0</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.4 | 0.6 | 7.7 |
| Nate Bittle (TOR) | 67% | 10.2<br><sub>-,-,7,11,7</sub> | 3.8<br><sub>-,-,2,3,0</sub> |  | 1.8<br><sub>-,-,1,0,3</sub> |  | 0.6<br><sub>-,-,0,1,1</sub> |  | 0.4<br><sub>-,-,0,1,0</sub> |  | 0.3 | 0.4 | 0.5 | 6.2 |

</details>

<details><summary>if Stephen Curry plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 99% | 35.2<br><sub>37,33,37,30,31</sub> | 16.0<br><sub>12,23,24,4,26</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>9,7,6,6,4</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 4.0<br><sub>1,7,6,5,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>3,3,4,1,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.3 | 2.1 | 25.1 |
| Yaxel Lendeborg (GSW) | 99% | 34.5<br><sub>26,33,36,33,29</sub> | 18.4<br><sub>8,25,27,12,15</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 7.3<br><sub>9,9,7,8,5</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 4.4<br><sub>4,8,9,3,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>0,0,3,2,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.7 | 3.2 | 30.1 |
| Stephen Curry (GSW) | 100% | 31.7<br><sub>31,27,30,33,-</sub> | 26.5<br><sub>47,23,24,40,-</sub> | 25.5 · – | 3.6<br><sub>2,1,4,4,-</sub> | 3.5 | 4.8<br><sub>3,6,2,3,-</sub> | 3.5 | 4.5<br><sub>9,6,3,8,-</sub> | 4.5 | 1.0 | 0.4 | 3.0 | 34.9 |
| Gui Santos (GSW) | 98% | 24.2<br><sub>22,24,25,22,25</sub> | 9.2<br><sub>13,16,6,6,16</sub> |  | 4.0<br><sub>8,1,1,2,2</sub> |  | 2.6<br><sub>1,6,4,3,2</sub> |  | 1.0<br><sub>2,4,0,0,2</sub> |  | 0.8 | 0.3 | 1.6 | 15.8 |
| Charles Bassey (GSW) | 99% | 20.1<br><sub>18,21,24,15,19</sub> | 8.7<br><sub>14,14,12,5,4</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 7.0<br><sub>11,9,7,2,6</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 1.1<br><sub>1,0,3,1,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 1.3 | 16.8 |
| Will Richard (GSW) | 67% | 18.9<br><sub>9,18,-,-,21</sub> | 4.9<br><sub>0,2,-,-,6</sub> |  | 2.3<br><sub>0,4,-,-,3</sub> |  | 1.1<br><sub>3,0,-,-,0</sub> |  | 0.5<br><sub>0,0,-,-,0</sub> |  | 0.9 | 0.2 | 0.7 | 8.3 |
| Georges Niang (GSW) | 99% | 18.2<br><sub>25,24,18,16,14</sub> | 6.2<br><sub>2,9,6,7,2</sub> |  | 2.5<br><sub>4,3,2,1,3</sub> |  | 1.1<br><sub>0,4,0,2,0</sub> |  | 0.9<br><sub>0,1,2,1,0</sub> |  | 0.3 | 0.2 | 0.9 | 9.8 |
| Brandon Williams (GSW) | 97% | 17.7<br><sub>15,18,13,15,17</sub> | 10.3<br><sub>13,12,2,22,11</sub> |  | 2.1<br><sub>1,3,0,1,3</sub> |  | 2.5<br><sub>1,2,0,0,1</sub> |  | 0.7<br><sub>0,1,0,3,1</sub> |  | 0.6 | 0.3 | 1.4 | 15.0 |
| Gary Payton II (GSW) | 98% | 16.5<br><sub>-,14,10,14,17</sub> | 5.2<br><sub>-,0,0,4,4</sub> |  | 2.8<br><sub>-,3,4,1,4</sub> |  | 1.2<br><sub>-,1,2,3,1</sub> |  | 0.4<br><sub>-,0,0,0,0</sub> |  | 0.8 | 0.3 | 0.8 | 9.2 |
| Al Horford (GSW) | 99% | 15.8<br><sub>7,22,21,5,15</sub> | 4.4<br><sub>0,12,5,0,5</sub> |  | 3.4<br><sub>3,4,4,0,0</sub> |  | 1.6<br><sub>0,4,2,0,1</sub> |  | 0.6<br><sub>0,4,1,0,1</sub> |  | 0.3 | 0.7 | 0.5 | 9.4 |
| LJ Cryer (GSW) | 58% | 13.1<br><sub>-,3,-,-,15</sub> | 5.7<br><sub>-,6,-,-,10</sub> |  | 1.0<br><sub>-,0,-,-,4</sub> |  | 1.2<br><sub>-,0,-,-,0</sub> |  | 0.9<br><sub>-,2,-,-,2</sub> |  | 0.3 | 0.1 | 0.6 | 8.0 |
| Graham Ike (GSW) | 88% | 9.3<br><sub>2,-,2,-,6</sub> | 3.4<br><sub>0,-,0,-,1</sub> |  | 2.0<br><sub>1,-,0,-,1</sub> |  | 1.0<br><sub>0,-,0,-,2</sub> |  | 0.2<br><sub>0,-,0,-,0</sub> |  | 0.3 | 0.4 | 0.6 | 6.5 |
| Malevy Leons (GSW) | 52% | 8.1<br><sub>-,3,-,-,7</sub> | 2.1<br><sub>-,0,-,-,6</sub> |  | 1.5<br><sub>-,2,-,-,0</sub> |  | 0.5<br><sub>-,2,-,-,1</sub> |  | 0.1<br><sub>-,0,-,-,1</sub> |  | 0.3 | 0.3 | 0.4 | 4.2 |
| RJ Barrett (TOR) | 99% | 35.8<br><sub>-,23,29,-,33</sub> | 24.6<br><sub>-,17,16,-,17</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 6.3<br><sub>-,3,2,-,4</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 5.1<br><sub>-,3,5,-,2</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>-,2,2,-,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.4 | 3.3 | 35.9 |
| Immanuel Quickley (TOR) | 98% | 34.9<br><sub>32,35,33,32,28</sub> | 19.1<br><sub>8,16,12,17,9</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>4,7,5,5,5</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 8.3<br><sub>10,11,11,2,6</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>1,3,1,0,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.1 | 2.1 | 31.8 |
| Ja'Kobe Walter (TOR) | 99% | 34.3<br><sub>30,33,36,30,32</sub> | 14.1<br><sub>5,5,21,2,12</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>4,3,6,3,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>1,3,1,2,4</sub> |  | 2.4<br><sub>1,1,3,0,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.5 | 0.3 | 1.4 | 20.5 |
| Jakob Poeltl (TOR) | 98% | 31.7<br><sub>34,23,33,29,30</sub> | 14.2<br><sub>18,10,14,10,24</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 9.1<br><sub>10,9,13,1,4</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>2,0,1,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.0 | 1.9 | 25.9 |
| Allen Graves (TOR) | 99% | 29.2<br><sub>20,16,13,15,32</sub> | 9.9<br><sub>0,2,0,7,4</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 5.6<br><sub>4,3,3,2,7</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>0,1,0,0,0</sub> |  | 1.3<br><sub>0,0,0,1,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.3 | 1.1 | 16.7 |
| Jamison Battle (TOR) | 42% | 26.7<br><sub>25,22,17,30,-</sub> | 12.3<br><sub>14,23,7,15,-</sub> |  | 4.5<br><sub>5,2,4,11,-</sub> |  | 1.1<br><sub>2,0,1,2,-</sub> |  | 2.1<br><sub>3,7,1,2,-</sub> |  | 0.7 | 0.1 | 1.0 | 17.8 |
| Jamal Shead (TOR) | 99% | 25.2<br><sub>26,21,20,18,20</sub> | 9.6<br><sub>3,10,9,3,3</sub> |  | 1.9<br><sub>3,2,1,0,3</sub> |  | 6.4<br><sub>8,4,3,0,8</sub> |  | 1.1<br><sub>0,1,1,1,0</sub> |  | 1.1 | 0.2 | 1.9 | 17.9 |
| Alijah Martin (TOR) | 91% | 19.0<br><sub>19,5,17,16,16</sub> | 7.0<br><sub>9,5,5,3,3</sub> |  | 2.8<br><sub>1,1,4,3,4</sub> |  | 1.3<br><sub>1,0,1,1,0</sub> |  | 0.7<br><sub>0,1,1,1,0</sub> |  | 0.7 | 0.2 | 1.1 | 11.0 |
| Malachi Smith (TOR) | 67% | 17.9<br><sub>-,-,-,15,13</sub> | 6.4<br><sub>-,-,-,8,6</sub> |  | 2.7<br><sub>-,-,-,2,1</sub> |  | 2.2<br><sub>-,-,-,1,0</sub> |  | 0.7<br><sub>-,-,-,2,1</sub> |  | 0.6 | 0.2 | 0.8 | 11.3 |
| Kyle Anderson (TOR) | 52% | 16.0<br><sub>-,-,-,5,2</sub> | 4.8<br><sub>-,-,-,2,0</sub> |  | 2.9<br><sub>-,-,-,1,1</sub> |  | 2.8<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.7 | 0.5 | 0.8 | 10.5 |
| Nate Bittle (TOR) | 67% | 12.8<br><sub>-,-,7,11,7</sub> | 4.8<br><sub>-,-,2,3,0</sub> |  | 2.3<br><sub>-,-,1,0,3</sub> |  | 0.7<br><sub>-,-,0,1,1</sub> |  | 0.6<br><sub>-,-,0,1,0</sub> |  | 0.4 | 0.5 | 0.5 | 7.7 |

</details>

<details><summary>if Draymond Green plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 99% | 34.7<br><sub>37,33,37,30,31</sub> | 18.0<br><sub>12,23,24,4,26</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>9,7,6,6,4</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 4.2<br><sub>1,7,6,5,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.4<br><sub>3,3,4,1,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.2 | 2.4 | 27.3 |
| Yaxel Lendeborg (GSW) | 99% | 34.1<br><sub>26,33,36,33,29</sub> | 20.1<br><sub>8,25,27,12,15</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>9,9,7,8,5</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 4.4<br><sub>4,8,9,3,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.7<br><sub>0,0,3,2,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.7 | 3.4 | 31.6 |
| Draymond Green (GSW) | 100% | 28.2<br><sub>26,-,-,32,25</sub> | 6.5<br><sub>5,-,-,10,0</sub> | 4.5 · – | 5.0<br><sub>10,-,-,4,2</sub> | 4.5 | 5.7<br><sub>9,-,-,7,5</sub> | 5.5 | 0.8<br><sub>0,-,-,1,0</sub> | 0.5 | 1.0 | 0.6 | 2.8 | 17.2 |
| Gui Santos (GSW) | 98% | 23.7<br><sub>22,24,25,22,25</sub> | 10.2<br><sub>13,16,6,6,16</sub> |  | 3.9<br><sub>8,1,1,2,2</sub> |  | 2.6<br><sub>1,6,4,3,2</sub> |  | 1.1<br><sub>2,4,0,0,2</sub> |  | 0.8 | 0.3 | 1.7 | 16.7 |
| Charles Bassey (GSW) | 99% | 20.5<br><sub>18,21,24,15,19</sub> | 9.9<br><sub>14,14,12,5,4</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 7.2<br><sub>11,9,7,2,6</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 1.1<br><sub>1,0,3,1,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 1.4 | 18.3 |
| Will Richard (GSW) | 67% | 20.4<br><sub>9,18,-,-,21</sub> | 6.2<br><sub>0,2,-,-,6</sub> |  | 2.4<br><sub>0,4,-,-,3</sub> |  | 1.3<br><sub>3,0,-,-,0</sub> |  | 0.7<br><sub>0,0,-,-,0</sub> |  | 0.9 | 0.2 | 0.8 | 9.8 |
| Brandon Williams (GSW) | 97% | 19.3<br><sub>15,18,13,15,17</sub> | 12.7<br><sub>13,12,2,22,11</sub> |  | 2.3<br><sub>1,3,0,1,3</sub> |  | 2.7<br><sub>1,2,0,0,1</sub> |  | 0.8<br><sub>0,1,0,3,1</sub> |  | 0.7 | 0.3 | 1.8 | 17.7 |
| Georges Niang (GSW) | 99% | 18.2<br><sub>25,24,18,16,14</sub> | 7.2<br><sub>2,9,6,7,2</sub> |  | 2.5<br><sub>4,3,2,1,3</sub> |  | 1.1<br><sub>0,4,0,2,0</sub> |  | 1.1<br><sub>0,1,2,1,0</sub> |  | 0.3 | 0.2 | 1.0 | 10.7 |
| Gary Payton II (GSW) | 98% | 17.8<br><sub>-,14,10,14,17</sub> | 6.5<br><sub>-,0,0,4,4</sub> |  | 3.0<br><sub>-,3,4,1,4</sub> |  | 1.3<br><sub>-,1,2,3,1</sub> |  | 0.5<br><sub>-,0,0,0,0</sub> |  | 0.8 | 0.2 | 0.9 | 10.8 |
| Al Horford (GSW) | 99% | 16.2<br><sub>7,22,21,5,15</sub> | 5.3<br><sub>0,12,5,0,5</sub> |  | 3.4<br><sub>3,4,4,0,0</sub> |  | 1.7<br><sub>0,4,2,0,1</sub> |  | 0.7<br><sub>0,4,1,0,1</sub> |  | 0.4 | 0.8 | 0.6 | 10.4 |
| LJ Cryer (GSW) | 58% | 15.1<br><sub>-,3,-,-,15</sub> | 7.3<br><sub>-,6,-,-,10</sub> |  | 1.2<br><sub>-,0,-,-,4</sub> |  | 1.4<br><sub>-,0,-,-,0</sub> |  | 1.2<br><sub>-,2,-,-,2</sub> |  | 0.3 | 0.1 | 0.8 | 9.9 |
| Graham Ike (GSW) | 88% | 9.5<br><sub>2,-,2,-,6</sub> | 3.9<br><sub>0,-,0,-,1</sub> |  | 2.1<br><sub>1,-,0,-,1</sub> |  | 1.0<br><sub>0,-,0,-,2</sub> |  | 0.2<br><sub>0,-,0,-,0</sub> |  | 0.3 | 0.4 | 0.6 | 7.0 |
| Malevy Leons (GSW) | 52% | 8.6<br><sub>-,3,-,-,7</sub> | 2.6<br><sub>-,0,-,-,6</sub> |  | 1.6<br><sub>-,2,-,-,0</sub> |  | 0.5<br><sub>-,2,-,-,1</sub> |  | 0.1<br><sub>-,0,-,-,1</sub> |  | 0.4 | 0.3 | 0.5 | 4.8 |
| RJ Barrett (TOR) | 99% | 35.8<br><sub>-,23,29,-,33</sub> | 24.5<br><sub>-,17,16,-,17</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 6.3<br><sub>-,3,2,-,4</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 5.1<br><sub>-,3,5,-,2</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>-,2,2,-,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.4 | 3.3 | 35.9 |
| Immanuel Quickley (TOR) | 98% | 34.9<br><sub>32,35,33,32,28</sub> | 19.1<br><sub>8,16,12,17,9</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>4,7,5,5,5</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 8.3<br><sub>10,11,11,2,6</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>1,3,1,0,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.3 | 0.1 | 2.1 | 31.8 |
| Ja'Kobe Walter (TOR) | 99% | 34.3<br><sub>30,33,36,30,32</sub> | 14.0<br><sub>5,5,21,2,12</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>4,3,6,3,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.4<br><sub>1,3,1,2,4</sub> |  | 2.4<br><sub>1,1,3,0,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.5 | 0.3 | 1.4 | 20.4 |
| Jakob Poeltl (TOR) | 98% | 31.7<br><sub>34,23,33,29,30</sub> | 14.4<br><sub>18,10,14,10,24</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 9.2<br><sub>10,9,13,1,4</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>2,0,1,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.2 | 1.0 | 1.9 | 26.1 |
| Allen Graves (TOR) | 99% | 29.2<br><sub>20,16,13,15,32</sub> | 9.8<br><sub>0,2,0,7,4</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 5.6<br><sub>4,3,3,2,7</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>0,1,0,0,0</sub> |  | 1.3<br><sub>0,0,0,1,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.3 | 1.1 | 16.7 |
| Jamison Battle (TOR) | 42% | 26.7<br><sub>25,22,17,30,-</sub> | 12.2<br><sub>14,23,7,15,-</sub> |  | 4.5<br><sub>5,2,4,11,-</sub> |  | 1.1<br><sub>2,0,1,2,-</sub> |  | 2.1<br><sub>3,7,1,2,-</sub> |  | 0.7 | 0.1 | 1.0 | 17.8 |
| Jamal Shead (TOR) | 99% | 25.2<br><sub>26,21,20,18,20</sub> | 9.5<br><sub>3,10,9,3,3</sub> |  | 1.9<br><sub>3,2,1,0,3</sub> |  | 6.4<br><sub>8,4,3,0,8</sub> |  | 1.1<br><sub>0,1,1,1,0</sub> |  | 1.1 | 0.2 | 1.9 | 17.9 |
| Alijah Martin (TOR) | 91% | 19.0<br><sub>19,5,17,16,16</sub> | 7.0<br><sub>9,5,5,3,3</sub> |  | 2.8<br><sub>1,1,4,3,4</sub> |  | 1.2<br><sub>1,0,1,1,0</sub> |  | 0.7<br><sub>0,1,1,1,0</sub> |  | 0.7 | 0.2 | 1.1 | 11.0 |
| Malachi Smith (TOR) | 67% | 18.0<br><sub>-,-,-,15,13</sub> | 6.5<br><sub>-,-,-,8,6</sub> |  | 2.7<br><sub>-,-,-,2,1</sub> |  | 2.2<br><sub>-,-,-,1,0</sub> |  | 0.7<br><sub>-,-,-,2,1</sub> |  | 0.6 | 0.2 | 0.8 | 11.4 |
| Kyle Anderson (TOR) | 52% | 16.0<br><sub>-,-,-,5,2</sub> | 4.7<br><sub>-,-,-,2,0</sub> |  | 2.9<br><sub>-,-,-,1,1</sub> |  | 2.8<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.7 | 0.5 | 0.8 | 10.4 |
| Nate Bittle (TOR) | 67% | 12.8<br><sub>-,-,7,11,7</sub> | 4.7<br><sub>-,-,2,3,0</sub> |  | 2.3<br><sub>-,-,1,0,3</sub> |  | 0.7<br><sub>-,-,0,1,1</sub> |  | 0.6<br><sub>-,-,0,1,0</sub> |  | 0.4 | 0.5 | 0.5 | 7.7 |

</details>


### HOU @ MEM
Out: Cameron Boozer (MEM), GG Jackson (MEM), Ty Jerome (MEM)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Amen Thompson AST over 3.5 (4+) | HOU @ MEM | draftkings | 2.31 | 2.31 | 1.93 | 51.7% | 40.7% | 43.3% | +0.1% | +19.5% | 0.0% |
| Cam Spencer 3PM under 2.5 | HOU @ MEM | draftkings | 1.90 | 1.90 | 1.57 | 63.8% | 49.2% | 52.6% | +0.0% | +21.3% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 114.5–110.3 | HOU 62% | 1.62 / 2.61 | MEM +4.5 | 224.5 | MEM +4.5 covers 50%; o221.5 56% |
| Expected (weighted by chance each plays) | 114.2–110.8 | HOU 59% | 1.69 / 2.46 | MEM +3.5 | 224.5 | MEM +4.5 covers 53%; o221.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Quinten Post (MEM) | Doubtful | 20% | 6.4 | 2.5 | 1.4 | 0.3 | 0.2 | 0.2 | 0.1 | 0.3 | 4.2 | small |
| Steven Adams (HOU) | Questionable | 55% | 13.3 | 3.5 | 4.9 | 0.8 | 0.0 | 0.4 | 0.5 | 0.6 | 9.2 | small |
| Lawson Lovering (MEM) | Day-To-Day | 70% | 6.4 | 1.9 | 1.5 | 0.3 | 0.0 | 0.2 | 0.2 | 0.4 | 3.7 | small |

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant | 99% | 36.6<br><sub>30,34,38,37,30</sub> | 23.2<br><sub>15,33,26,27,21</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>1,3,3,9,1</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>3,8,6,3,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>0,5,1,2,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.8 | 0.9 | 2.7 | 32.9 |
| Amen Thompson | 97% | 35.1<br><sub>31,27,38,42,21</sub> | 17.5<br><sub>11,12,31,26,10</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 7.3<br><sub>7,8,7,17,4</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.8<br><sub>4,1,1,6,5</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.6<br><sub>0,0,2,2,1</sub> |  | 1.3 | 0.7 | 1.9 | 28.6 |
| Alperen Sengun | 84% | 34.8<br><sub>37,33,33,-,26</sub> | 21.1<br><sub>35,21,18,-,15</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 9.3<br><sub>12,10,8,-,6</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 7.0<br><sub>8,11,11,-,5</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 0.7<br><sub>1,0,0,-,0</sub> |  | 1.1 | 1.1 | 3.0 | 37.5 |
| Jabari Smith Jr. | 99% | 34.2<br><sub>36,30,34,38,24</sub> | 15.0<br><sub>20,17,9,17,14</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 6.9<br><sub>6,5,9,8,10</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>3,1,1,4,2</sub> |  | 2.0<br><sub>1,5,0,1,0</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.7 | 0.9 | 1.2 | 23.7 |
| Fred VanVleet | 72% | 31.4<br><sub>24,29,34,-,24</sub> | 12.8<br><sub>9,8,3,-,11</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 2.8<br><sub>2,3,1,-,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>8,6,7,-,5</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>1,2,1,-,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.5 | 1.4 | 21.1 |
| Tari Eason | 99% | 25.2<br><sub>19,23,23,37,20</sub> | 10.4<br><sub>8,11,10,16,15</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 5.8<br><sub>6,6,4,7,5</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>0,0,1,3,3</sub> |  | 1.1<br><sub>1,3,0,2,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.1 | 0.9 | 1.2 | 17.7 |
| Marcus Smart | 93% | 23.6<br><sub>25,19,23,33,19</sub> | 7.7<br><sub>2,3,10,9,7</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>4,3,3,5,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.8<br><sub>2,3,3,4,5</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.0<br><sub>0,0,1,1,2</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.0 | 0.5 | 1.6 | 12.9 |
| Reed Sheppard | 98% | 19.7<br><sub>24,18,13,19,21</sub> | 8.7<br><sub>18,14,0,0,13</sub> |  | 1.8<br><sub>2,2,0,1,3</sub> |  | 2.1<br><sub>3,1,2,0,4</sub> |  | 1.5<br><sub>4,4,0,0,2</sub> |  | 1.0 | 0.5 | 0.9 | 12.6 |
| Clint Capela | 58% | 12.0<br><sub>-,1,4,-,14</sub> | 3.2<br><sub>-,0,0,-,4</sub> |  | 4.1<br><sub>-,0,0,-,6</sub> |  | 0.8<br><sub>-,0,0,-,0</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.4 | 0.8 | 0.5 | 8.0 |
| Bogdan Bogdanovic | 67% | 11.5<br><sub>-,10,-,10,10</sub> | 4.1<br><sub>-,2,-,6,0</sub> |  | 1.3<br><sub>-,2,-,0,0</sub> |  | 1.0<br><sub>-,2,-,0,0</sub> |  | 0.5<br><sub>-,0,-,2,0</sub> |  | 0.3 | 0.1 | 0.5 | 6.3 |
| Oscar Tshiebwe | 58% | 8.7<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 3.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 7.3 |
| Isaiah Crawford | 64% | 7.6<br><sub>2,1,-,6,9</sub> | 2.3<br><sub>0,0,-,0,0</sub> |  | 1.6<br><sub>0,0,-,0,1</sub> |  | 0.4<br><sub>0,0,-,1,0</sub> |  | 0.1<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.3 |
| Jae'Sean Tate | 52% | 6.5<br><sub>2,1,-,-,6</sub> | 2.0<br><sub>0,0,-,-,0</sub> |  | 1.5<br><sub>0,0,-,-,1</sub> |  | 0.4<br><sub>0,0,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |

</details>

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward | 99% | 31.4<br><sub>28,34,30,36,33</sub> | 19.1<br><sub>9,17,25,44,27</sub> | 20.5 · –<br><sub>o 46% · u 54%</sub> | 7.5<br><sub>8,8,11,6,10</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>2,4,7,6,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>1,3,6,4,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.5 | 2.3 | 30.4 |
| Cam Spencer | 99% | 30.6<br><sub>32,37,29,35,32</sub> | 16.2<br><sub>24,15,25,12,20</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>5,6,3,1,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 7.1<br><sub>7,6,8,6,11</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>5,1,5,3,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.2 | 1.8 | 26.6 |
| Kris Murray | 98% | 25.5<br><sub>27,23,28,26,31</sub> | 6.1<br><sub>9,5,8,4,7</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>7,1,9,5,6</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.7<br><sub>4,1,3,4,2</sub> |  | 0.6<br><sub>1,1,1,0,1</sub> |  | 1.1 | 0.5 | 0.8 | 11.7 |
| Jaylen Wells | 99% | 25.3<br><sub>26,26,20,23,24</sub> | 10.7<br><sub>9,7,8,6,11</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>6,4,4,0,5</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.3<br><sub>1,1,3,2,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.6<br><sub>2,1,2,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.8 | 0.2 | 0.7 | 15.0 |
| Zach Edey | 97% | 22.4<br><sub>22,19,23,26,26</sub> | 9.4<br><sub>9,5,19,10,6</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 7.3<br><sub>7,11,8,6,6</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 1.1<br><sub>1,1,2,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.2 | 17.8 |
| Jerami Grant | 99% | 22.2<br><sub>-,-,17,25,21</sub> | 11.0<br><sub>-,-,7,18,11</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>-,-,1,3,0</sub> |  | 1.4<br><sub>-,-,2,2,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>-,-,1,4,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.5 | 1.1 | 14.5 |
| Isaiah Stewart | 99% | 19.0<br><sub>21,20,19,20,20</sub> | 9.4<br><sub>13,8,10,15,11</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>7,6,4,8,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 0.8<br><sub>2,0,0,1,0</sub> |  | 0.6<br><sub>0,0,1,2,2</sub> |  | 0.3 | 1.0 | 1.0 | 14.3 |
| Javon Small | 99% | 18.1<br><sub>8,11,19,14,17</sub> | 9.1<br><sub>6,5,17,13,11</sub> |  | 2.6<br><sub>3,3,5,1,1</sub> |  | 3.8<br><sub>1,3,9,7,6</sub> |  | 1.0<br><sub>0,1,3,1,3</sub> |  | 0.6 | 0.2 | 1.2 | 15.6 |
| Taylor Hendricks | 98% | 17.3<br><sub>18,28,21,14,12</sub> | 7.4<br><sub>8,10,6,6,2</sub> |  | 3.2<br><sub>5,7,2,2,2</sub> |  | 0.8<br><sub>0,2,0,0,0</sub> |  | 0.8<br><sub>1,0,0,1,0</sub> |  | 0.7 | 0.4 | 0.8 | 11.4 |
| Scotty Pippen Jr. | 98% | 15.4<br><sub>-,19,14,10,12</sub> | 7.8<br><sub>-,11,6,6,3</sub> |  | 2.0<br><sub>-,1,3,0,4</sub> |  | 2.5<br><sub>-,1,3,1,2</sub> |  | 0.8<br><sub>-,2,0,2,1</sub> |  | 0.9 | 0.2 | 1.3 | 12.3 |
| Jahmai Mashack | 91% | 13.8<br><sub>23,11,11,11,12</sub> | 3.3<br><sub>0,0,0,1,4</sub> |  | 1.7<br><sub>4,2,2,2,2</sub> |  | 1.4<br><sub>0,2,1,0,1</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.3 | 0.8 | 6.5 |
| Olivier-Maxence Prosper | 58% | 9.8<br><sub>6,12,4,-,-</sub> | 4.6<br><sub>0,8,3,-,-</sub> |  | 1.8<br><sub>2,1,0,-,-</sub> |  | 0.5<br><sub>0,0,0,-,-</sub> |  | 0.3<br><sub>0,1,0,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 6.8 |

</details>


### PHX @ MIL
Out: Jaime Jaquez Jr. (MIL), Kam Jones (MIL), Cormac Ryan (MIL), Myles Turner (MIL), Collin Gillespie (PHX), Mark Williams (PHX)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.3–106.7 | PHX 78% | 1.29 / 4.44 | MIL +10.5 | 223.5 | MIL +6.5 covers 39%; o226.5 44% |
| Expected (weighted by chance each plays) | 116.8–107.8 | PHX 74% | 1.36 / 3.80 | MIL +8.5 | 224.5 | MIL +6.5 covers 43%; o226.5 45% |
| if Tyler Herro plays | 116.5–108.4 | PHX 72% | 1.39 / 3.55 | MIL +8.5 | 224.5 | MIL +6.5 covers 45%; o226.5 46% |
| if Nate Ament plays | 116.2–107.5 | PHX 73% | 1.37 / 3.73 | MIL +8.5 | 223.5 | MIL +6.5 covers 44%; o226.5 44% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro (MIL) | Questionable | 55% | 32.6 | 21.2 | 4.3 | 4.7 | 2.8 | 0.8 | 0.2 | 2.7 | 30.2 | full tables below |
| Luke Kennard (PHX) | Questionable | 55% | 18.1 | 6.7 | 2.0 | 1.6 | 1.0 | 0.6 | 0.1 | 0.5 | 10.2 | small |
| Nate Ament (MIL) | Doubtful | 20% | 24.6 | 8.9 | 4.0 | 1.1 | 0.9 | 0.7 | 0.3 | 1.4 | 14.1 | full tables below |

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 37.2<br><sub>35,39,36,33,36</sub> | 29.6<br><sub>31,19,22,33,40</sub> | 25.5 · –<br><sub>o 53% · u 47%</sub> | 3.5<br><sub>0,3,0,1,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 6.4<br><sub>5,7,3,2,4</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>1,1,1,4,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.3 | 2.7 | 39.4 |
| Dillon Brooks | 99% | 33.3<br><sub>36,36,31,31,33</sub> | 21.8<br><sub>32,33,28,16,28</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>2,3,4,2,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>0,2,1,4,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.6<br><sub>3,5,3,1,2</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 0.8 | 0.2 | 1.7 | 28.6 |
| Miles Bridges | 99% | 31.6<br><sub>27,25,29,33,25</sub> | 16.6<br><sub>13,11,26,19,12</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>8,3,6,8,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>2,2,2,2,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>3,1,2,2,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.5 | 1.2 | 27.1 |
| Dejounte Murray | 98% | 27.1<br><sub>-,18,20,18,25</sub> | 13.3<br><sub>-,12,8,11,7</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>-,2,6,2,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.0<br><sub>-,2,4,1,1</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>-,1,0,1,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.3 | 0.3 | 2.0 | 22.9 |
| Jordan Goodwin | 99% | 26.7<br><sub>16,24,22,17,30</sub> | 9.4<br><sub>0,14,10,0,6</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 5.8<br><sub>4,8,2,3,8</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 3.5<br><sub>1,0,2,3,7</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.6<br><sub>0,2,2,0,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.5 | 0.3 | 0.9 | 18.8 |
| Oso Ighodaro | 99% | 25.1<br><sub>19,19,14,21,25</sub> | 6.8<br><sub>4,3,2,4,4</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>3,4,2,7,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>3,2,1,2,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.2 | 15.8 |
| Khaman Maluach | 99% | 22.7<br><sub>25,28,19,24,21</sub> | 8.6<br><sub>10,4,0,12,15</sub> | 9.5 · –<br><sub>o 44% · u 56%</sub> | 7.6<br><sub>7,9,5,10,7</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 0.9<br><sub>3,0,0,3,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.0 | 1.0 | 17.1 |
| Ryan Dunn | 99% | 18.8<br><sub>19,20,19,24,16</sub> | 5.0<br><sub>2,5,0,4,2</sub> |  | 4.4<br><sub>2,6,2,3,4</sub> |  | 1.4<br><sub>1,1,2,0,2</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.8 | 0.5 | 0.5 | 10.8 |
| Jamaree Bouyea | 72% | 15.4<br><sub>12,1,3,3,23</sub> | 5.2<br><sub>0,0,7,0,6</sub> |  | 2.1<br><sub>1,0,0,1,5</sub> |  | 2.6<br><sub>1,0,1,2,4</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.3 | 0.7 | 9.9 |
| Rasheer Fleming | 72% | 8.6<br><sub>2,1,3,3,2</sub> | 3.1<br><sub>2,0,2,0,0</sub> |  | 1.5<br><sub>0,0,0,0,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.3 | 0.3 | 4.9 |
| Pat Spencer | 67% | 8.4<br><sub>-,1,3,-,2</sub> | 2.9<br><sub>-,0,0,-,0</sub> |  | 1.1<br><sub>-,0,0,-,1</sub> |  | 1.4<br><sub>-,0,1,-,0</sub> |  | 0.2<br><sub>-,0,0,-,0</sub> |  | 0.4 | 0.1 | 0.5 | 5.4 |
| Duop Reath | 63% | 7.6<br><sub>2,-,-,-,2</sub> | 3.0<br><sub>2,-,-,-,0</sub> |  | 1.7<br><sub>3,-,-,-,0</sub> |  | 0.4<br><sub>0,-,-,-,0</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 5.2 |
| Drew Timme | 80% | 7.6<br><sub>-,-,-,3,-</sub> | 2.7<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.7 |

</details>

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kel'el Ware | 99% | 29.6<br><sub>32,28,27,32,28</sub> | 14.9<br><sub>8,9,13,12,7</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 10.3<br><sub>9,10,9,8,9</sub> | 10.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>1,1,0,3,3</sub> |  | 1.2<br><sub>0,3,1,2,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.9 | 1.2 | 1.9 | 27.4 |
| Pete Nance | 98% | 28.8<br><sub>13,22,29,26,30</sub> | 8.3<br><sub>5,10,12,3,7</sub> |  | 4.3<br><sub>2,3,3,1,5</sub> |  | 2.1<br><sub>0,1,3,2,0</sub> |  | 1.2<br><sub>1,2,4,1,2</sub> |  | 0.7 | 0.5 | 1.1 | 14.6 |
| Ryan Rollins | 99% | 28.8<br><sub>29,17,20,32,23</sub> | 17.0<br><sub>12,4,5,24,16</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 4.3<br><sub>5,1,2,3,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.1<br><sub>5,2,2,4,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.4 | 2.8 | 26.4 |
| Kyle Kuzma | 92% | 28.3<br><sub>16,26,-,-,-</sub> | 15.3<br><sub>4,10,-,-,-</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>0,2,-,-,-</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>0,2,-,-,-</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>0,1,-,-,-</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.7 | 0.5 | 2.2 | 22.8 |
| Brayden Burries | 99% | 28.0<br><sub>22,26,25,25,27</sub> | 15.7<br><sub>7,13,14,21,18</sub> |  | 6.0<br><sub>3,8,1,6,3</sub> |  | 3.9<br><sub>5,2,4,4,6</sub> |  | 1.5<br><sub>1,1,2,3,1</sub> |  | 1.1 | 0.2 | 1.9 | 25.6 |
| Ousmane Dieng | 88% | 25.2<br><sub>26,11,17,16,27</sub> | 10.3<br><sub>9,4,2,4,12</sub> |  | 4.0<br><sub>6,1,1,2,5</sub> |  | 4.0<br><sub>6,1,5,4,4</sub> |  | 1.2<br><sub>1,1,0,0,2</sub> |  | 0.7 | 0.4 | 1.7 | 18.3 |
| AJ Green | 93% | 22.3<br><sub>17,15,15,22,16</sub> | 9.1<br><sub>13,5,6,10,8</sub> |  | 2.3<br><sub>2,1,1,2,5</sub> |  | 1.6<br><sub>1,1,2,1,1</sub> |  | 1.8<br><sub>4,1,2,2,2</sub> |  | 0.4 | 0.1 | 0.8 | 12.9 |
| Caris LeVert | 71% | 21.6<br><sub>4,-,5,25,21</sub> | 7.4<br><sub>0,-,0,3,5</sub> | 7.5 · –<br><sub>o 43% · u 57%</sub> | 2.7<br><sub>0,-,0,3,3</sub> |  | 2.1<br><sub>0,-,1,2,1</sub> |  | 0.7<br><sub>0,-,0,1,0</sub> |  | 0.9 | 0.5 | 1.1 | 12.2 |
| Kasparas Jakucionis | 72% | 18.3<br><sub>4,-,-,-,-</sub> | 8.7<br><sub>9,-,-,-,-</sub> |  | 2.6<br><sub>1,-,-,-,-</sub> |  | 3.1<br><sub>0,-,-,-,-</sub> |  | 1.1<br><sub>1,-,-,-,-</sub> |  | 0.7 | 0.1 | 1.4 | 14.4 |
| Jericho Sims | 63% | 18.1<br><sub>7,-,12,3,21</sub> | 3.9<br><sub>1,-,2,0,4</sub> |  | 5.0<br><sub>1,-,6,0,7</sub> |  | 1.5<br><sub>0,-,1,0,3</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.3 | 1.0 | 10.4 |
| Gary Trent Jr. | 52% | 17.8<br><sub>-,-,-,-,12</sub> | 8.1<br><sub>-,-,-,-,12</sub> |  | 1.4<br><sub>-,-,-,-,0</sub> |  | 0.9<br><sub>-,-,-,-,2</sub> |  | 1.3<br><sub>-,-,-,-,3</sub> |  | 0.6 | 0.1 | 0.7 | 10.4 |

</details>

<details><summary>if Tyler Herro plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro (MIL) | 100% | 32.6<br><sub>30,38,32,27,28</sub> | 21.2<br><sub>20,25,17,8,15</sub> | 21.5 · – | 4.3<br><sub>4,5,1,2,2</sub> | 4.5 | 4.7<br><sub>3,7,4,5,1</sub> | 4.5 | 2.8<br><sub>4,5,3,2,3</sub> | 2.5 | 0.8 | 0.2 | 2.7 | 30.2 |
| Kel'el Ware (MIL) | 99% | 27.9<br><sub>32,28,27,32,28</sub> | 12.8<br><sub>8,9,13,12,7</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 9.6<br><sub>9,10,9,8,9</sub> | 10.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>1,1,0,3,3</sub> |  | 1.2<br><sub>0,3,1,2,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.9 | 1.2 | 1.5 | 24.2 |
| Ryan Rollins (MIL) | 99% | 27.3<br><sub>29,17,20,32,23</sub> | 14.6<br><sub>12,4,5,24,16</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>5,1,2,3,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.5<br><sub>5,2,2,4,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.2 | 0.3 | 2.5 | 23.1 |
| Kyle Kuzma (MIL) | 92% | 26.5<br><sub>16,26,-,-,-</sub> | 13.3<br><sub>4,10,-,-,-</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>0,2,-,-,-</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>0,2,-,-,-</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>0,1,-,-,-</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.6 | 0.4 | 1.8 | 20.2 |
| Pete Nance (MIL) | 98% | 26.5<br><sub>13,22,29,26,30</sub> | 7.3<br><sub>5,10,12,3,7</sub> |  | 3.9<br><sub>2,3,3,1,5</sub> |  | 1.9<br><sub>0,1,3,2,0</sub> |  | 1.1<br><sub>1,2,4,1,2</sub> |  | 0.6 | 0.4 | 0.9 | 13.1 |
| Brayden Burries (MIL) | 99% | 26.0<br><sub>22,26,25,25,27</sub> | 13.2<br><sub>7,13,14,21,18</sub> |  | 5.6<br><sub>3,8,1,6,3</sub> |  | 3.3<br><sub>5,2,4,4,6</sub> |  | 1.3<br><sub>1,1,2,3,1</sub> |  | 1.0 | 0.2 | 1.7 | 22.2 |
| Ousmane Dieng (MIL) | 88% | 21.6<br><sub>26,11,17,16,27</sub> | 8.1<br><sub>9,4,2,4,12</sub> |  | 3.4<br><sub>6,1,1,2,5</sub> |  | 3.3<br><sub>6,1,5,4,4</sub> |  | 1.0<br><sub>1,1,0,0,2</sub> |  | 0.7 | 0.3 | 1.4 | 14.8 |
| Caris LeVert (MIL) | 71% | 17.7<br><sub>4,-,5,25,21</sub> | 5.5<br><sub>0,-,0,3,5</sub> | 7.5 · –<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>0,-,0,3,3</sub> |  | 1.6<br><sub>0,-,1,2,1</sub> |  | 0.5<br><sub>0,-,0,1,0</sub> |  | 0.7 | 0.4 | 0.8 | 9.4 |
| AJ Green (MIL) | 93% | 17.6<br><sub>17,15,15,22,16</sub> | 6.6<br><sub>13,5,6,10,8</sub> |  | 1.9<br><sub>2,1,1,2,5</sub> |  | 1.2<br><sub>1,1,2,1,1</sub> |  | 1.2<br><sub>4,1,2,2,2</sub> |  | 0.3 | 0.1 | 0.6 | 9.7 |
| Jericho Sims (MIL) | 63% | 15.0<br><sub>7,-,12,3,21</sub> | 3.2<br><sub>1,-,2,0,4</sub> |  | 4.2<br><sub>1,-,6,0,7</sub> |  | 1.3<br><sub>0,-,1,0,3</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.3 | 0.2 | 0.8 | 8.7 |
| Gary Trent Jr. (MIL) | 52% | 14.2<br><sub>-,-,-,-,12</sub> | 6.3<br><sub>-,-,-,-,12</sub> |  | 1.2<br><sub>-,-,-,-,0</sub> |  | 0.7<br><sub>-,-,-,-,2</sub> |  | 1.0<br><sub>-,-,-,-,3</sub> |  | 0.5 | 0.1 | 0.5 | 8.2 |
| Kasparas Jakucionis (MIL) | 72% | 13.3<br><sub>4,-,-,-,-</sub> | 5.9<br><sub>9,-,-,-,-</sub> |  | 1.9<br><sub>1,-,-,-,-</sub> |  | 2.3<br><sub>0,-,-,-,-</sub> |  | 0.7<br><sub>1,-,-,-,-</sub> |  | 0.5 | 0.1 | 1.1 | 10.1 |
| Devin Booker (PHX) | 99% | 37.2<br><sub>35,39,36,33,36</sub> | 29.6<br><sub>31,19,22,33,40</sub> | 25.5 · –<br><sub>o 53% · u 47%</sub> | 3.5<br><sub>0,3,0,1,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 6.3<br><sub>5,7,3,2,4</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>1,1,1,4,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.3 | 2.8 | 39.4 |
| Dillon Brooks (PHX) | 99% | 33.3<br><sub>36,36,31,31,33</sub> | 21.7<br><sub>32,33,28,16,28</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>2,3,4,2,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>0,2,1,4,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.6<br><sub>3,5,3,1,2</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 0.8 | 0.2 | 1.7 | 28.5 |
| Miles Bridges (PHX) | 99% | 31.7<br><sub>27,25,29,33,25</sub> | 16.7<br><sub>13,11,26,19,12</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>8,3,6,8,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>2,2,2,2,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>3,1,2,2,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.5 | 1.2 | 27.3 |
| Dejounte Murray (PHX) | 98% | 27.1<br><sub>-,18,20,18,25</sub> | 13.3<br><sub>-,12,8,11,7</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>-,2,6,2,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.0<br><sub>-,2,4,1,1</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>-,1,0,1,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.3 | 0.3 | 2.0 | 22.9 |
| Jordan Goodwin (PHX) | 99% | 26.8<br><sub>16,24,22,17,30</sub> | 9.4<br><sub>0,14,10,0,6</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 5.8<br><sub>4,8,2,3,8</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>1,0,2,3,7</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.6<br><sub>0,2,2,0,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.5 | 0.3 | 0.9 | 18.8 |
| Oso Ighodaro (PHX) | 99% | 25.1<br><sub>19,19,14,21,25</sub> | 6.8<br><sub>4,3,2,4,4</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>3,4,2,7,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>3,2,1,2,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.8 | 1.2 | 15.8 |
| Khaman Maluach (PHX) | 99% | 22.7<br><sub>25,28,19,24,21</sub> | 8.5<br><sub>10,4,0,12,15</sub> | 9.5 · –<br><sub>o 44% · u 56%</sub> | 7.7<br><sub>7,9,5,10,7</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 0.9<br><sub>3,0,0,3,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.0 | 1.1 | 17.1 |
| Ryan Dunn (PHX) | 99% | 18.8<br><sub>19,20,19,24,16</sub> | 5.0<br><sub>2,5,0,4,2</sub> |  | 4.5<br><sub>2,6,2,3,4</sub> |  | 1.4<br><sub>1,1,2,0,2</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.8 | 0.5 | 0.5 | 10.8 |
| Jamaree Bouyea (PHX) | 72% | 15.5<br><sub>12,1,3,3,23</sub> | 5.3<br><sub>0,0,7,0,6</sub> |  | 2.1<br><sub>1,0,0,1,5</sub> |  | 2.6<br><sub>1,0,1,2,4</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.3 | 0.7 | 10.0 |
| Rasheer Fleming (PHX) | 72% | 8.7<br><sub>2,1,3,3,2</sub> | 3.1<br><sub>2,0,2,0,0</sub> |  | 1.5<br><sub>0,0,0,0,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.3 | 0.3 | 5.0 |
| Pat Spencer (PHX) | 67% | 8.2<br><sub>-,1,3,-,2</sub> | 2.8<br><sub>-,0,0,-,0</sub> |  | 1.1<br><sub>-,0,0,-,1</sub> |  | 1.4<br><sub>-,0,1,-,0</sub> |  | 0.2<br><sub>-,0,0,-,0</sub> |  | 0.4 | 0.1 | 0.5 | 5.2 |
| Duop Reath (PHX) | 63% | 7.7<br><sub>2,-,-,-,2</sub> | 3.1<br><sub>2,-,-,-,0</sub> |  | 1.7<br><sub>3,-,-,-,0</sub> |  | 0.4<br><sub>0,-,-,-,0</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 5.2 |
| Drew Timme (PHX) | 80% | 7.5<br><sub>-,-,-,3,-</sub> | 2.6<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.7 |

</details>

<details><summary>if Nate Ament plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kel'el Ware (MIL) | 99% | 28.2<br><sub>32,28,27,32,28</sub> | 13.7<br><sub>8,9,13,12,7</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 9.7<br><sub>9,10,9,8,9</sub> | 10.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>1,1,0,3,3</sub> |  | 1.2<br><sub>0,3,1,2,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.9 | 1.2 | 1.8 | 25.4 |
| Ryan Rollins (MIL) | 99% | 27.7<br><sub>29,17,20,32,23</sub> | 16.1<br><sub>12,4,5,24,16</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 4.1<br><sub>5,1,2,3,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.9<br><sub>5,2,2,4,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.2 | 0.4 | 2.7 | 25.1 |
| Pete Nance (MIL) | 98% | 27.4<br><sub>13,22,29,26,30</sub> | 8.0<br><sub>5,10,12,3,7</sub> |  | 4.0<br><sub>2,3,3,1,5</sub> |  | 2.0<br><sub>0,1,3,2,0</sub> |  | 1.2<br><sub>1,2,4,1,2</sub> |  | 0.7 | 0.4 | 1.0 | 14.0 |
| Brayden Burries (MIL) | 99% | 26.9<br><sub>22,26,25,25,27</sub> | 14.7<br><sub>7,13,14,21,18</sub> |  | 5.8<br><sub>3,8,1,6,3</sub> |  | 3.6<br><sub>5,2,4,4,6</sub> |  | 1.4<br><sub>1,1,2,3,1</sub> |  | 1.1 | 0.2 | 1.8 | 24.1 |
| Kyle Kuzma (MIL) | 92% | 26.7<br><sub>16,26,-,-,-</sub> | 13.8<br><sub>4,10,-,-,-</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>0,2,-,-,-</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>0,2,-,-,-</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>0,1,-,-,-</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.6 | 0.5 | 2.1 | 20.9 |
| Nate Ament (MIL) | 100% | 24.6<br><sub>16,25,23,32,-</sub> | 8.9<br><sub>2,19,4,19,-</sub> |  | 4.0<br><sub>0,5,4,4,-</sub> |  | 1.1<br><sub>1,2,0,0,-</sub> |  | 0.9<br><sub>0,1,0,3,-</sub> |  | 0.7 | 0.3 | 1.4 | 14.1 |
| Ousmane Dieng (MIL) | 88% | 22.6<br><sub>26,11,17,16,27</sub> | 9.1<br><sub>9,4,2,4,12</sub> |  | 3.6<br><sub>6,1,1,2,5</sub> |  | 3.6<br><sub>6,1,5,4,4</sub> |  | 1.1<br><sub>1,1,0,0,2</sub> |  | 0.7 | 0.3 | 1.6 | 16.2 |
| AJ Green (MIL) | 93% | 19.8<br><sub>17,15,15,22,16</sub> | 8.0<br><sub>13,5,6,10,8</sub> |  | 2.1<br><sub>2,1,1,2,5</sub> |  | 1.5<br><sub>1,1,2,1,1</sub> |  | 1.6<br><sub>4,1,2,2,2</sub> |  | 0.3 | 0.1 | 0.8 | 11.6 |
| Caris LeVert (MIL) | 71% | 19.6<br><sub>4,-,5,25,21</sub> | 6.8<br><sub>0,-,0,3,5</sub> | 7.5 · –<br><sub>o 43% · u 57%</sub> | 2.5<br><sub>0,-,0,3,3</sub> |  | 1.9<br><sub>0,-,1,2,1</sub> |  | 0.7<br><sub>0,-,0,1,0</sub> |  | 0.8 | 0.5 | 1.0 | 11.2 |
| Jericho Sims (MIL) | 63% | 16.8<br><sub>7,-,12,3,21</sub> | 3.6<br><sub>1,-,2,0,4</sub> |  | 4.6<br><sub>1,-,6,0,7</sub> |  | 1.4<br><sub>0,-,1,0,3</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.3 | 1.0 | 9.6 |
| Kasparas Jakucionis (MIL) | 72% | 16.3<br><sub>4,-,-,-,-</sub> | 7.9<br><sub>9,-,-,-,-</sub> |  | 2.3<br><sub>1,-,-,-,-</sub> |  | 3.0<br><sub>0,-,-,-,-</sub> |  | 0.9<br><sub>1,-,-,-,-</sub> |  | 0.6 | 0.1 | 1.3 | 13.2 |
| Gary Trent Jr. (MIL) | 52% | 16.0<br><sub>-,-,-,-,12</sub> | 7.3<br><sub>-,-,-,-,12</sub> |  | 1.3<br><sub>-,-,-,-,0</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> |  | 1.2<br><sub>-,-,-,-,3</sub> |  | 0.5 | 0.1 | 0.6 | 9.4 |
| Devin Booker (PHX) | 99% | 37.3<br><sub>35,39,36,33,36</sub> | 29.5<br><sub>31,19,22,33,40</sub> | 25.5 · –<br><sub>o 53% · u 47%</sub> | 3.5<br><sub>0,3,0,1,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 6.3<br><sub>5,7,3,2,4</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>1,1,1,4,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.3 | 2.8 | 39.4 |
| Dillon Brooks (PHX) | 99% | 33.3<br><sub>36,36,31,31,33</sub> | 21.7<br><sub>32,33,28,16,28</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>2,3,4,2,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>0,2,1,4,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.6<br><sub>3,5,3,1,2</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 0.8 | 0.2 | 1.7 | 28.6 |
| Miles Bridges (PHX) | 99% | 31.7<br><sub>27,25,29,33,25</sub> | 16.6<br><sub>13,11,26,19,12</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>8,3,6,8,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>2,2,2,2,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>3,1,2,2,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.5 | 1.2 | 27.2 |
| Dejounte Murray (PHX) | 98% | 27.1<br><sub>-,18,20,18,25</sub> | 13.3<br><sub>-,12,8,11,7</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>-,2,6,2,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.0<br><sub>-,2,4,1,1</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>-,1,0,1,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.3 | 0.3 | 2.0 | 22.9 |
| Jordan Goodwin (PHX) | 99% | 26.7<br><sub>16,24,22,17,30</sub> | 9.4<br><sub>0,14,10,0,6</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 5.8<br><sub>4,8,2,3,8</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 3.5<br><sub>1,0,2,3,7</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.6<br><sub>0,2,2,0,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.5 | 0.3 | 0.9 | 18.8 |
| Oso Ighodaro (PHX) | 99% | 25.2<br><sub>19,19,14,21,25</sub> | 6.8<br><sub>4,3,2,4,4</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>3,4,2,7,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>3,2,1,2,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.8 | 1.2 | 15.8 |
| Khaman Maluach (PHX) | 99% | 22.7<br><sub>25,28,19,24,21</sub> | 8.5<br><sub>10,4,0,12,15</sub> | 9.5 · –<br><sub>o 44% · u 56%</sub> | 7.6<br><sub>7,9,5,10,7</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 0.9<br><sub>3,0,0,3,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.0 | 1.0 | 17.1 |
| Ryan Dunn (PHX) | 99% | 18.7<br><sub>19,20,19,24,16</sub> | 4.9<br><sub>2,5,0,4,2</sub> |  | 4.4<br><sub>2,6,2,3,4</sub> |  | 1.4<br><sub>1,1,2,0,2</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.8 | 0.5 | 0.5 | 10.7 |
| Jamaree Bouyea (PHX) | 72% | 15.6<br><sub>12,1,3,3,23</sub> | 5.2<br><sub>0,0,7,0,6</sub> |  | 2.2<br><sub>1,0,0,1,5</sub> |  | 2.6<br><sub>1,0,1,2,4</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.3 | 0.7 | 10.0 |
| Rasheer Fleming (PHX) | 72% | 8.6<br><sub>2,1,3,3,2</sub> | 3.1<br><sub>2,0,2,0,0</sub> |  | 1.5<br><sub>0,0,0,0,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.3 | 0.3 | 5.0 |
| Pat Spencer (PHX) | 67% | 8.4<br><sub>-,1,3,-,2</sub> | 2.8<br><sub>-,0,0,-,0</sub> |  | 1.1<br><sub>-,0,0,-,1</sub> |  | 1.4<br><sub>-,0,1,-,0</sub> |  | 0.2<br><sub>-,0,0,-,0</sub> |  | 0.4 | 0.1 | 0.5 | 5.3 |
| Duop Reath (PHX) | 63% | 7.6<br><sub>2,-,-,-,2</sub> | 3.0<br><sub>2,-,-,-,0</sub> |  | 1.7<br><sub>3,-,-,-,0</sub> |  | 0.4<br><sub>0,-,-,-,0</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 5.1 |
| Drew Timme (PHX) | 80% | 7.6<br><sub>-,-,-,3,-</sub> | 2.7<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.7 |

</details>


### LAL @ MIN
Out: Joan Beringer (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.2–110.6 | LAL 52% | 1.94 / 2.07 | MIN +1.5 | 221.5 | MIN -3.5 covers 40%; o224.5 44% |
| Expected (weighted by chance each plays) | 111.4–113.3 | LAL 44% | 2.26 / 1.79 | MIN -2.5 | 224.5 | MIN -3.5 covers 47%; o224.5 49% |
| if Terrence Shannon Jr. plays | 110.7–111.9 | LAL 46% | 2.16 / 1.87 | MIN -1.5 | 222.5 | MIN -3.5 covers 44%; o224.5 46% |
| if Jonathan Kuminga plays | 110.6–112.2 | LAL 45% | 2.20 / 1.83 | MIN -2.5 | 222.5 | MIN -3.5 covers 46%; o224.5 46% |
| if Luka Doncic plays | 112.7–112.5 | LAL 50% | 1.98 / 2.02 | MIN +0.5 | 224.5 | MIN -3.5 covers 41%; o224.5 51% |
| if Bones Hyland plays | 111.0–111.8 | LAL 47% | 2.11 / 1.90 | MIN -1.5 | 222.5 | MIN -3.5 covers 44%; o224.5 46% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Terrence Shannon Jr. (MIN) | Questionable | 55% | 28.6 | 15.8 | 3.1 | 3.2 | 1.6 | 0.8 | 0.1 | 2.0 | 22.0 | full tables below |
| Jonathan Kuminga (MIN) | Questionable | 55% | 34.9 | 16.7 | 5.7 | 2.7 | 1.7 | 1.0 | 0.6 | 2.3 | 25.1 | full tables below |
| Luka Doncic (LAL) | Questionable | 55% | 36.6 | 33.6 | 6.8 | 6.8 | 4.2 | 1.7 | 0.5 | 4.3 | 47.2 | full tables below |
| Bones Hyland (MIN) | Questionable | 55% | 27.8 | 17.9 | 3.2 | 4.8 | 3.4 | 1.1 | 0.4 | 2.2 | 25.8 | full tables below |

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves | 99% | 38.2<br><sub>38,39,35,36,39</sub> | 28.8<br><sub>19,26,34,31,35</sub> | 24.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>4,5,3,3,10</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.7<br><sub>4,6,7,10,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>2,2,0,1,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.5 | 3.7 | 39.3 |
| Walker Kessler | 99% | 33.8<br><sub>32,33,35,34,34</sub> | 12.7<br><sub>11,6,12,10,7</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 11.6<br><sub>10,11,12,10,12</sub> | 11.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>0,6,4,2,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.0 | 2.4 | 2.0 | 27.0 |
| Quentin Grimes | 99% | 33.6<br><sub>32,21,39,40,32</sub> | 15.7<br><sub>14,14,24,19,14</sub> |  | 3.8<br><sub>2,1,2,8,4</sub> |  | 3.2<br><sub>4,2,3,5,1</sub> |  | 1.9<br><sub>2,2,2,5,3</sub> |  | 0.9 | 0.4 | 2.1 | 22.6 |
| Jake LaRavia | 99% | 27.1<br><sub>19,21,24,29,28</sub> | 7.7<br><sub>2,11,2,15,6</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>4,2,4,8,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>2,1,3,3,4</sub> |  | 0.7<br><sub>0,2,0,2,0</sub> |  | 1.3 | 0.6 | 1.2 | 14.1 |
| Matisse Thybulle | 99% | 25.9<br><sub>11,25,26,27,25</sub> | 7.5<br><sub>2,3,10,9,0</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>1,3,5,2,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.3<br><sub>0,2,3,0,2</sub> |  | 1.1<br><sub>0,1,1,1,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 2.3 | 0.7 | 1.1 | 11.7 |
| Sandro Mamukelashvili | 99% | 19.7<br><sub>17,14,17,22,17</sub> | 9.1<br><sub>7,6,10,9,4</sub> |  | 3.9<br><sub>2,6,1,3,0</sub> |  | 1.3<br><sub>1,0,0,1,3</sub> |  | 0.9<br><sub>1,1,2,0,0</sub> |  | 0.7 | 0.5 | 0.9 | 14.3 |
| Ziaire Williams | 99% | 19.6<br><sub>25,26,21,17,13</sub> | 8.0<br><sub>20,17,5,4,3</sub> |  | 2.4<br><sub>4,3,2,3,3</sub> |  | 1.1<br><sub>1,2,0,3,0</sub> |  | 1.0<br><sub>5,5,1,0,1</sub> |  | 0.9 | 0.3 | 0.9 | 11.5 |
| Collin Sexton | 99% | 18.5<br><sub>12,11,20,18,11</sub> | 11.9<br><sub>9,7,16,9,6</sub> |  | 2.0<br><sub>3,1,3,1,1</sub> |  | 2.1<br><sub>2,0,2,4,1</sub> |  | 1.1<br><sub>0,1,1,3,0</sub> |  | 0.7 | 0.2 | 1.7 | 16.0 |
| Jarred Vanderbilt | 64% | 9.9<br><sub>9,9,-,4,-</sub> | 2.3<br><sub>0,0,-,2,-</sub> |  | 2.8<br><sub>3,0,-,3,-</sub> |  | 0.7<br><sub>0,1,-,0,-</sub> |  | 0.0<br><sub>0,0,-,0,-</sub> |  | 0.5 | 0.2 | 0.5 | 5.7 |
| Carson Cooper | 38% | 9.9<br><sub>-,-,13,-,-</sub> | 3.1<br><sub>-,-,4,-,-</sub> |  | 2.9<br><sub>-,-,4,-,-</sub> |  | 1.4<br><sub>-,-,4,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.3 | 0.6 | 7.5 |
| Adou Thiero | 72% | 9.3<br><sub>6,4,9,11,8</sub> | 2.8<br><sub>0,0,2,3,4</sub> |  | 2.0<br><sub>0,1,2,1,1</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.6 | 5.3 |
| Cameron Carr | 38% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.1 |
| Arthur Kaluma | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.1 |
| Kevon Looney | 16% | 8.0<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.8 |
| Jaden Hardy | 16% | 7.4<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.3 |
| Chris Manon | 52% | 6.2<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.2 |

</details>

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels | 91% | 38.1<br><sub>-,39,30,39,39</sub> | 21.0<br><sub>-,7,11,21,15</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>-,5,4,13,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 4.3<br><sub>-,7,4,7,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>-,0,1,2,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.6 | 0.9 | 3.0 | 32.0 |
| Ayo Dosunmu | 99% | 37.9<br><sub>34,35,36,36,42</sub> | 22.8<br><sub>10,21,23,18,28</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>2,5,2,4,10</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.2<br><sub>3,2,8,2,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>2,1,4,2,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.4 | 0.4 | 2.8 | 32.5 |
| LaMelo Ball | 99% | 34.9<br><sub>-,-,-,30,39</sub> | 24.5<br><sub>-,-,-,29,22</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>-,-,-,4,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 8.7<br><sub>-,-,-,7,17</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 4.1<br><sub>-,-,-,7,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.6 | 0.3 | 3.9 | 38.0 |
| Rudy Gobert | 91% | 32.7<br><sub>32,36,35,36,18</sub> | 11.8<br><sub>9,11,12,9,5</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 11.2<br><sub>7,13,9,12,5</sub> | 9.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>2,1,6,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.1 | 1.5 | 25.3 |
| Trey Lyles | 99% | 30.7<br><sub>36,23,29,18,26</sub> | 12.0<br><sub>17,10,2,11,21</sub> |  | 6.7<br><sub>10,7,6,4,7</sub> |  | 1.7<br><sub>0,1,0,0,2</sub> |  | 1.9<br><sub>3,2,0,2,4</sub> |  | 0.9 | 0.5 | 1.4 | 20.4 |
| Zyon Pullin | 91% | 22.7<br><sub>9,17,25,15,18</sub> | 8.9<br><sub>3,12,25,4,2</sub> |  | 2.5<br><sub>1,3,1,1,2</sub> |  | 3.2<br><sub>0,1,4,3,2</sub> |  | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.8 | 0.2 | 1.1 | 14.6 |
| Jaylen Clark | 80% | 22.0<br><sub>-,-,-,-,17</sub> | 7.4<br><sub>-,-,-,-,5</sub> |  | 2.7<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,3</sub> |  | 0.9<br><sub>-,-,-,-,1</sub> |  | 1.2 | 0.2 | 0.7 | 11.4 |
| Johni Broome | 64% | 14.0<br><sub>-,12,13,4,5</sub> | 5.2<br><sub>-,2,5,0,2</sub> |  | 3.6<br><sub>-,5,3,0,3</sub> |  | 0.5<br><sub>-,0,0,0,0</sub> |  | 0.4<br><sub>-,0,0,0,0</sub> |  | 0.5 | 0.3 | 0.7 | 9.3 |
| Cody Williams | 52% | 12.0<br><sub>10,-,2,-,-</sub> | 1.2<br><sub>2,-,0,-,-</sub> |  | 1.4<br><sub>0,-,0,-,-</sub> |  | 0.5<br><sub>1,-,0,-,-</sub> |  | 0.1<br><sub>0,-,0,-,-</sub> |  | 0.4 | 0.3 | 0.5 | 3.0 |
| Rocco Zikarsky | 35% | 8.5<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.7 | 0.5 | 5.8 |

</details>

<details><summary>if Luka Doncic plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic (LAL) | 100% | 36.6<br><sub>38,37,-,-,35</sub> | 33.6<br><sub>45,27,-,-,42</sub> | 32.5 · – | 6.8<br><sub>12,10,-,-,4</sub> | 6.5 | 6.8<br><sub>11,8,-,-,4</sub> | 7.5 | 4.2<br><sub>7,3,-,-,8</sub> | 3.5 | 1.7 | 0.5 | 4.3 | 47.2 |
| Austin Reaves (LAL) | 99% | 36.2<br><sub>38,39,35,36,39</sub> | 22.7<br><sub>19,26,34,31,35</sub> | 24.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>4,5,3,3,10</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.6<br><sub>4,6,7,10,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>2,2,0,1,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.5 | 3.1 | 31.7 |
| Walker Kessler (LAL) | 99% | 31.2<br><sub>32,33,35,34,34</sub> | 10.3<br><sub>11,6,12,10,7</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 10.6<br><sub>10,11,12,10,12</sub> | 11.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>0,6,4,2,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.9 | 2.3 | 1.6 | 23.0 |
| Quentin Grimes (LAL) | 99% | 28.3<br><sub>32,21,39,40,32</sub> | 10.8<br><sub>14,14,24,19,14</sub> |  | 3.1<br><sub>2,1,2,8,4</sub> |  | 2.4<br><sub>4,2,3,5,1</sub> |  | 1.4<br><sub>2,2,2,5,3</sub> |  | 0.8 | 0.4 | 1.6 | 16.3 |
| Jake LaRavia (LAL) | 99% | 24.0<br><sub>19,21,24,29,28</sub> | 6.2<br><sub>2,11,2,15,6</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>4,2,4,8,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>2,1,3,3,4</sub> |  | 0.6<br><sub>0,2,0,2,0</sub> |  | 1.1 | 0.5 | 1.0 | 11.9 |
| Matisse Thybulle (LAL) | 99% | 21.3<br><sub>11,25,26,27,25</sub> | 5.4<br><sub>2,3,10,9,0</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>1,3,5,2,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.9<br><sub>0,2,3,0,2</sub> |  | 0.8<br><sub>0,1,1,1,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.8 | 0.6 | 0.8 | 8.9 |
| Sandro Mamukelashvili (LAL) | 99% | 16.7<br><sub>17,14,17,22,17</sub> | 6.3<br><sub>7,6,10,9,4</sub> |  | 3.3<br><sub>2,6,1,3,0</sub> |  | 1.0<br><sub>1,0,0,1,3</sub> |  | 0.7<br><sub>1,1,2,0,0</sub> |  | 0.6 | 0.4 | 0.7 | 10.6 |
| Ziaire Williams (LAL) | 99% | 15.3<br><sub>25,26,21,17,13</sub> | 5.3<br><sub>20,17,5,4,3</sub> |  | 1.9<br><sub>4,3,2,3,3</sub> |  | 0.8<br><sub>1,2,0,3,0</sub> |  | 0.6<br><sub>5,5,1,0,1</sub> |  | 0.7 | 0.2 | 0.6 | 7.9 |
| Collin Sexton (LAL) | 99% | 13.5<br><sub>12,11,20,18,11</sub> | 7.6<br><sub>9,7,16,9,6</sub> |  | 1.5<br><sub>3,1,3,1,1</sub> |  | 1.4<br><sub>2,0,2,4,1</sub> |  | 0.7<br><sub>0,1,1,3,0</sub> |  | 0.5 | 0.1 | 1.1 | 10.4 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| AK Okereke (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Carson Cooper (LAL) | 38% | 6.9<br><sub>-,-,13,-,-</sub> | 2.1<br><sub>-,-,4,-,-</sub> |  | 2.0<br><sub>-,-,4,-,-</sub> |  | 0.9<br><sub>-,-,4,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.0 |
| Adou Thiero (LAL) | 72% | 6.9<br><sub>6,4,9,11,8</sub> | 2.0<br><sub>0,0,2,3,4</sub> |  | 1.5<br><sub>0,1,2,1,1</sub> |  | 0.4<br><sub>0,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 3.9 |
| Kevon Looney (LAL) | 16% | 6.6<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 3.9 |
| Jarred Vanderbilt (LAL) | 64% | 6.6<br><sub>9,9,-,4,-</sub> | 1.4<br><sub>0,0,-,2,-</sub> |  | 1.8<br><sub>3,0,-,3,-</sub> |  | 0.4<br><sub>0,1,-,0,-</sub> |  | 0.0<br><sub>0,0,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.7 |
| Cameron Carr (LAL) | 38% | 6.0<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |
| Jaden Hardy (LAL) | 16% | 5.9<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.2 |
| Chris Manon (LAL) | 52% | 5.4<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 2.8 |
| Jaden McDaniels (MIN) | 91% | 38.1<br><sub>-,39,30,39,39</sub> | 21.1<br><sub>-,7,11,21,15</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>-,5,4,13,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 4.3<br><sub>-,7,4,7,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>-,0,1,2,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.6 | 0.9 | 3.0 | 32.2 |
| Ayo Dosunmu (MIN) | 99% | 37.9<br><sub>34,35,36,36,42</sub> | 23.1<br><sub>10,21,23,18,28</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>2,5,2,4,10</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.2<br><sub>3,2,8,2,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>2,1,4,2,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.4 | 0.4 | 2.9 | 32.8 |
| LaMelo Ball (MIN) | 99% | 34.9<br><sub>-,-,-,30,39</sub> | 24.7<br><sub>-,-,-,29,22</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>-,-,-,4,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 8.6<br><sub>-,-,-,7,17</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 4.1<br><sub>-,-,-,7,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.5 | 0.2 | 3.9 | 38.2 |
| Rudy Gobert (MIN) | 91% | 32.7<br><sub>32,36,35,36,18</sub> | 11.9<br><sub>9,11,12,9,5</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 11.2<br><sub>7,13,9,12,5</sub> | 9.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>2,1,6,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.1 | 1.5 | 25.5 |
| Trey Lyles (MIN) | 99% | 30.7<br><sub>36,23,29,18,26</sub> | 12.2<br><sub>17,10,2,11,21</sub> |  | 6.7<br><sub>10,7,6,4,7</sub> |  | 1.7<br><sub>0,1,0,0,2</sub> |  | 1.9<br><sub>3,2,0,2,4</sub> |  | 0.9 | 0.5 | 1.3 | 20.5 |
| Zyon Pullin (MIN) | 91% | 22.7<br><sub>9,17,25,15,18</sub> | 8.9<br><sub>3,12,25,4,2</sub> |  | 2.5<br><sub>1,3,1,1,2</sub> |  | 3.2<br><sub>0,1,4,3,2</sub> |  | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.8 | 0.2 | 1.0 | 14.6 |
| Jaylen Clark (MIN) | 80% | 22.0<br><sub>-,-,-,-,17</sub> | 7.5<br><sub>-,-,-,-,5</sub> |  | 2.7<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,3</sub> |  | 0.9<br><sub>-,-,-,-,1</sub> |  | 1.2 | 0.2 | 0.7 | 11.6 |
| Johni Broome (MIN) | 64% | 14.0<br><sub>-,12,13,4,5</sub> | 5.2<br><sub>-,2,5,0,2</sub> |  | 3.6<br><sub>-,5,3,0,3</sub> |  | 0.5<br><sub>-,0,0,0,0</sub> |  | 0.4<br><sub>-,0,0,0,0</sub> |  | 0.5 | 0.3 | 0.7 | 9.3 |
| Cody Williams (MIN) | 52% | 12.0<br><sub>10,-,2,-,-</sub> | 1.2<br><sub>2,-,0,-,-</sub> |  | 1.4<br><sub>0,-,0,-,-</sub> |  | 0.5<br><sub>1,-,0,-,-</sub> |  | 0.1<br><sub>0,-,0,-,-</sub> |  | 0.4 | 0.3 | 0.5 | 3.0 |
| Rocco Zikarsky (MIN) | 35% | 8.5<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.7 | 0.5 | 5.7 |

</details>

<details><summary>if Jonathan Kuminga plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves (LAL) | 99% | 38.2<br><sub>38,39,35,36,39</sub> | 28.6<br><sub>19,26,34,31,35</sub> | 24.5 · –<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>4,5,3,3,10</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.7<br><sub>4,6,7,10,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>2,2,0,1,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.5 | 3.6 | 39.1 |
| Walker Kessler (LAL) | 99% | 33.7<br><sub>32,33,35,34,34</sub> | 12.7<br><sub>11,6,12,10,7</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 11.6<br><sub>10,11,12,10,12</sub> | 11.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>0,6,4,2,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.0 | 2.4 | 2.0 | 26.9 |
| Quentin Grimes (LAL) | 99% | 33.6<br><sub>32,21,39,40,32</sub> | 15.6<br><sub>14,14,24,19,14</sub> |  | 3.8<br><sub>2,1,2,8,4</sub> |  | 3.3<br><sub>4,2,3,5,1</sub> |  | 1.9<br><sub>2,2,2,5,3</sub> |  | 1.0 | 0.4 | 2.2 | 22.6 |
| Jake LaRavia (LAL) | 99% | 27.1<br><sub>19,21,24,29,28</sub> | 7.6<br><sub>2,11,2,15,6</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>4,2,4,8,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>2,1,3,3,4</sub> |  | 0.7<br><sub>0,2,0,2,0</sub> |  | 1.3 | 0.6 | 1.2 | 14.1 |
| Matisse Thybulle (LAL) | 99% | 25.9<br><sub>11,25,26,27,25</sub> | 7.4<br><sub>2,3,10,9,0</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>1,3,5,2,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.3<br><sub>0,2,3,0,2</sub> |  | 1.1<br><sub>0,1,1,1,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 2.4 | 0.7 | 1.1 | 11.7 |
| Sandro Mamukelashvili (LAL) | 99% | 19.8<br><sub>17,14,17,22,17</sub> | 9.1<br><sub>7,6,10,9,4</sub> |  | 3.9<br><sub>2,6,1,3,0</sub> |  | 1.3<br><sub>1,0,0,1,3</sub> |  | 0.9<br><sub>1,1,2,0,0</sub> |  | 0.7 | 0.5 | 0.9 | 14.3 |
| Ziaire Williams (LAL) | 99% | 19.6<br><sub>25,26,21,17,13</sub> | 7.9<br><sub>20,17,5,4,3</sub> |  | 2.4<br><sub>4,3,2,3,3</sub> |  | 1.1<br><sub>1,2,0,3,0</sub> |  | 1.0<br><sub>5,5,1,0,1</sub> |  | 0.9 | 0.3 | 0.9 | 11.4 |
| Collin Sexton (LAL) | 99% | 18.6<br><sub>12,11,20,18,11</sub> | 12.1<br><sub>9,7,16,9,6</sub> |  | 2.0<br><sub>3,1,3,1,1</sub> |  | 2.1<br><sub>2,0,2,4,1</sub> |  | 1.1<br><sub>0,1,1,3,0</sub> |  | 0.7 | 0.2 | 1.7 | 16.2 |
| Carson Cooper (LAL) | 38% | 9.9<br><sub>-,-,13,-,-</sub> | 3.1<br><sub>-,-,4,-,-</sub> |  | 2.9<br><sub>-,-,4,-,-</sub> |  | 1.4<br><sub>-,-,4,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.3 | 0.6 | 7.4 |
| Jarred Vanderbilt (LAL) | 64% | 9.9<br><sub>9,9,-,4,-</sub> | 2.2<br><sub>0,0,-,2,-</sub> |  | 2.8<br><sub>3,0,-,3,-</sub> |  | 0.6<br><sub>0,1,-,0,-</sub> |  | 0.0<br><sub>0,0,-,0,-</sub> |  | 0.5 | 0.2 | 0.5 | 5.7 |
| Adou Thiero (LAL) | 72% | 9.3<br><sub>6,4,9,11,8</sub> | 2.8<br><sub>0,0,2,3,4</sub> |  | 2.0<br><sub>0,1,2,1,1</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.6 | 5.3 |
| Cameron Carr (LAL) | 38% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.1 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| AK Okereke (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.1 |
| Kevon Looney (LAL) | 16% | 8.0<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.3 | 4.9 |
| Jaden Hardy (LAL) | 16% | 7.4<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.3 |
| Chris Manon (LAL) | 52% | 6.1<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.2 |
| Ayo Dosunmu (MIN) | 99% | 37.2<br><sub>34,35,36,36,42</sub> | 20.9<br><sub>10,21,23,18,28</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>2,5,2,4,10</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.0<br><sub>3,2,8,2,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>2,1,4,2,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.4 | 0.4 | 2.5 | 30.4 |
| Jaden McDaniels (MIN) | 91% | 36.9<br><sub>-,39,30,39,39</sub> | 18.6<br><sub>-,7,11,21,15</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 6.5<br><sub>-,5,4,13,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 4.0<br><sub>-,7,4,7,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>-,0,1,2,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.5 | 0.9 | 2.5 | 29.2 |
| Jonathan Kuminga (MIN) | 100% | 34.9<br><sub>38,28,35,29,34</sub> | 16.7<br><sub>21,9,25,7,18</sub> | 15.5 · – | 5.7<br><sub>5,4,6,3,5</sub> | 5.5 | 2.7<br><sub>3,2,2,1,2</sub> | 1.5 | 1.7<br><sub>1,1,5,1,3</sub> | 1.5 | 1.0 | 0.6 | 2.3 | 25.1 |
| LaMelo Ball (MIN) | 99% | 34.1<br><sub>-,-,-,30,39</sub> | 22.1<br><sub>-,-,-,29,22</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>-,-,-,4,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 8.0<br><sub>-,-,-,7,17</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>-,-,-,7,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.5 | 0.2 | 3.7 | 34.9 |
| Rudy Gobert (MIN) | 91% | 32.0<br><sub>32,36,35,36,18</sub> | 10.4<br><sub>9,11,12,9,5</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 10.9<br><sub>7,13,9,12,5</sub> | 9.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>2,1,6,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.2 | 1.4 | 23.5 |
| Trey Lyles (MIN) | 99% | 26.7<br><sub>36,23,29,18,26</sub> | 9.8<br><sub>17,10,2,11,21</sub> |  | 5.9<br><sub>10,7,6,4,7</sub> |  | 1.4<br><sub>0,1,0,0,2</sub> |  | 1.5<br><sub>3,2,0,2,4</sub> |  | 0.8 | 0.5 | 1.1 | 17.1 |
| Zyon Pullin (MIN) | 91% | 18.5<br><sub>9,17,25,15,18</sub> | 7.5<br><sub>3,12,25,4,2</sub> |  | 2.1<br><sub>1,3,1,1,2</sub> |  | 2.6<br><sub>0,1,4,3,2</sub> |  | 0.2<br><sub>0,0,1,0,0</sub> |  | 0.7 | 0.2 | 0.9 | 12.2 |
| Jaylen Clark (MIN) | 80% | 17.9<br><sub>-,-,-,-,17</sub> | 5.8<br><sub>-,-,-,-,5</sub> |  | 2.2<br><sub>-,-,-,-,0</sub> |  | 1.2<br><sub>-,-,-,-,3</sub> |  | 0.7<br><sub>-,-,-,-,1</sub> |  | 1.0 | 0.2 | 0.6 | 9.2 |
| Johni Broome (MIN) | 64% | 8.8<br><sub>-,12,13,4,5</sub> | 3.2<br><sub>-,2,5,0,2</sub> |  | 2.3<br><sub>-,5,3,0,3</sub> |  | 0.4<br><sub>-,0,0,0,0</sub> |  | 0.2<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.5 | 5.8 |
| Cody Williams (MIN) | 52% | 7.7<br><sub>10,-,2,-,-</sub> | 0.7<br><sub>2,-,0,-,-</sub> |  | 0.9<br><sub>0,-,0,-,-</sub> |  | 0.3<br><sub>1,-,0,-,-</sub> |  | 0.0<br><sub>0,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 1.9 |
| Rocco Zikarsky (MIN) | 35% | 6.9<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.6 | 0.4 | 4.8 |

</details>

<details><summary>if Bones Hyland plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves (LAL) | 99% | 38.2<br><sub>38,39,35,36,39</sub> | 28.7<br><sub>19,26,34,31,35</sub> | 24.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>4,5,3,3,10</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.7<br><sub>4,6,7,10,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>2,2,0,1,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.5 | 3.7 | 39.2 |
| Walker Kessler (LAL) | 99% | 33.8<br><sub>32,33,35,34,34</sub> | 12.8<br><sub>11,6,12,10,7</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 11.7<br><sub>10,11,12,10,12</sub> | 11.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>0,6,4,2,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.9 | 2.4 | 2.0 | 27.0 |
| Quentin Grimes (LAL) | 99% | 33.5<br><sub>32,21,39,40,32</sub> | 15.7<br><sub>14,14,24,19,14</sub> |  | 3.8<br><sub>2,1,2,8,4</sub> |  | 3.2<br><sub>4,2,3,5,1</sub> |  | 1.9<br><sub>2,2,2,5,3</sub> |  | 0.9 | 0.4 | 2.1 | 22.7 |
| Jake LaRavia (LAL) | 99% | 27.1<br><sub>19,21,24,29,28</sub> | 7.6<br><sub>2,11,2,15,6</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>4,2,4,8,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>2,1,3,3,4</sub> |  | 0.7<br><sub>0,2,0,2,0</sub> |  | 1.3 | 0.6 | 1.2 | 14.1 |
| Matisse Thybulle (LAL) | 99% | 25.9<br><sub>11,25,26,27,25</sub> | 7.5<br><sub>2,3,10,9,0</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>1,3,5,2,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.3<br><sub>0,2,3,0,2</sub> |  | 1.1<br><sub>0,1,1,1,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 2.4 | 0.7 | 1.1 | 11.8 |
| Sandro Mamukelashvili (LAL) | 99% | 19.8<br><sub>17,14,17,22,17</sub> | 9.1<br><sub>7,6,10,9,4</sub> |  | 3.9<br><sub>2,6,1,3,0</sub> |  | 1.3<br><sub>1,0,0,1,3</sub> |  | 0.9<br><sub>1,1,2,0,0</sub> |  | 0.7 | 0.5 | 0.9 | 14.2 |
| Ziaire Williams (LAL) | 99% | 19.6<br><sub>25,26,21,17,13</sub> | 7.9<br><sub>20,17,5,4,3</sub> |  | 2.4<br><sub>4,3,2,3,3</sub> |  | 1.1<br><sub>1,2,0,3,0</sub> |  | 1.0<br><sub>5,5,1,0,1</sub> |  | 0.9 | 0.3 | 0.9 | 11.4 |
| Collin Sexton (LAL) | 99% | 18.6<br><sub>12,11,20,18,11</sub> | 12.0<br><sub>9,7,16,9,6</sub> |  | 2.0<br><sub>3,1,3,1,1</sub> |  | 2.1<br><sub>2,0,2,4,1</sub> |  | 1.1<br><sub>0,1,1,3,0</sub> |  | 0.7 | 0.2 | 1.7 | 16.1 |
| Carson Cooper (LAL) | 38% | 9.9<br><sub>-,-,13,-,-</sub> | 3.1<br><sub>-,-,4,-,-</sub> |  | 2.9<br><sub>-,-,4,-,-</sub> |  | 1.4<br><sub>-,-,4,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.3 | 0.6 | 7.5 |
| Jarred Vanderbilt (LAL) | 64% | 9.9<br><sub>9,9,-,4,-</sub> | 2.2<br><sub>0,0,-,2,-</sub> |  | 2.8<br><sub>3,0,-,3,-</sub> |  | 0.6<br><sub>0,1,-,0,-</sub> |  | 0.0<br><sub>0,0,-,0,-</sub> |  | 0.5 | 0.2 | 0.5 | 5.7 |
| Adou Thiero (LAL) | 72% | 9.4<br><sub>6,4,9,11,8</sub> | 2.8<br><sub>0,0,2,3,4</sub> |  | 2.0<br><sub>0,1,2,1,1</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.6 | 5.4 |
| Cameron Carr (LAL) | 38% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.2 |
| AK Okereke (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 6.0 |
| Arthur Kaluma (LAL) | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Kevon Looney (LAL) | 16% | 8.1<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.0 |
| Jaden Hardy (LAL) | 16% | 7.5<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.6 | 5.3 |
| Chris Manon (LAL) | 52% | 6.2<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.2 |
| Ayo Dosunmu (MIN) | 99% | 37.5<br><sub>34,35,36,36,42</sub> | 20.3<br><sub>10,21,23,18,28</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>2,5,2,4,10</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.5<br><sub>3,2,8,2,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>2,1,4,2,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.4 | 0.4 | 2.3 | 29.4 |
| Jaden McDaniels (MIN) | 91% | 37.5<br><sub>-,39,30,39,39</sub> | 18.3<br><sub>-,7,11,21,15</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 6.6<br><sub>-,5,4,13,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>-,7,4,7,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>-,0,1,2,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.5 | 0.9 | 2.5 | 28.9 |
| LaMelo Ball (MIN) | 99% | 34.5<br><sub>-,-,-,30,39</sub> | 21.8<br><sub>-,-,-,29,22</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>-,-,-,4,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 7.8<br><sub>-,-,-,7,17</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>-,-,-,7,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.5 | 0.2 | 3.6 | 34.5 |
| Rudy Gobert (MIN) | 91% | 32.4<br><sub>32,36,35,36,18</sub> | 10.4<br><sub>9,11,12,9,5</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 11.1<br><sub>7,13,9,12,5</sub> | 9.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>2,1,6,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.2 | 1.4 | 23.6 |
| Trey Lyles (MIN) | 99% | 28.6<br><sub>36,23,29,18,26</sub> | 10.1<br><sub>17,10,2,11,21</sub> |  | 6.2<br><sub>10,7,6,4,7</sub> |  | 1.5<br><sub>0,1,0,0,2</sub> |  | 1.6<br><sub>3,2,0,2,4</sub> |  | 0.8 | 0.5 | 1.1 | 17.8 |
| Bones Hyland (MIN) | 100% | 27.8<br><sub>28,25,34,25,-</sub> | 17.9<br><sub>17,21,28,20,-</sub> | 12.5 · – | 3.2<br><sub>5,3,5,8,-</sub> |  | 4.8<br><sub>4,1,6,5,-</sub> | 3.5 | 3.4<br><sub>3,6,7,4,-</sub> | 2.5 | 1.1 | 0.4 | 2.2 | 25.8 |
| Zyon Pullin (MIN) | 91% | 18.4<br><sub>9,17,25,15,18</sub> | 7.3<br><sub>3,12,25,4,2</sub> |  | 2.1<br><sub>1,3,1,1,2</sub> |  | 2.4<br><sub>0,1,4,3,2</sub> |  | 0.2<br><sub>0,0,1,0,0</sub> |  | 0.7 | 0.2 | 0.9 | 11.9 |
| Jaylen Clark (MIN) | 80% | 17.8<br><sub>-,-,-,-,17</sub> | 5.7<br><sub>-,-,-,-,5</sub> |  | 2.2<br><sub>-,-,-,-,0</sub> |  | 1.1<br><sub>-,-,-,-,3</sub> |  | 0.7<br><sub>-,-,-,-,1</sub> |  | 0.9 | 0.2 | 0.6 | 9.0 |
| Johni Broome (MIN) | 64% | 10.1<br><sub>-,12,13,4,5</sub> | 3.6<br><sub>-,2,5,0,2</sub> |  | 2.6<br><sub>-,5,3,0,3</sub> |  | 0.4<br><sub>-,0,0,0,0</sub> |  | 0.2<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.2 | 0.5 | 6.7 |
| Cody Williams (MIN) | 52% | 9.1<br><sub>10,-,2,-,-</sub> | 0.8<br><sub>2,-,0,-,-</sub> |  | 1.1<br><sub>0,-,0,-,-</sub> |  | 0.3<br><sub>1,-,0,-,-</sub> |  | 0.0<br><sub>0,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 2.2 |
| Rocco Zikarsky (MIN) | 35% | 7.4<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.7 | 0.4 | 4.9 |

</details>

<details><summary>if Terrence Shannon Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves (LAL) | 99% | 38.2<br><sub>38,39,35,36,39</sub> | 28.6<br><sub>19,26,34,31,35</sub> | 24.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>4,5,3,3,10</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.6<br><sub>4,6,7,10,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>2,2,0,1,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.5 | 3.7 | 39.1 |
| Walker Kessler (LAL) | 99% | 33.8<br><sub>32,33,35,34,34</sub> | 12.8<br><sub>11,6,12,10,7</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 11.7<br><sub>10,11,12,10,12</sub> | 11.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>0,6,4,2,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.9 | 2.4 | 2.0 | 27.1 |
| Quentin Grimes (LAL) | 99% | 33.6<br><sub>32,21,39,40,32</sub> | 15.5<br><sub>14,14,24,19,14</sub> |  | 3.8<br><sub>2,1,2,8,4</sub> |  | 3.3<br><sub>4,2,3,5,1</sub> |  | 1.9<br><sub>2,2,2,5,3</sub> |  | 0.9 | 0.4 | 2.1 | 22.5 |
| Jake LaRavia (LAL) | 99% | 27.1<br><sub>19,21,24,29,28</sub> | 7.7<br><sub>2,11,2,15,6</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>4,2,4,8,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>2,1,3,3,4</sub> |  | 0.7<br><sub>0,2,0,2,0</sub> |  | 1.3 | 0.6 | 1.2 | 14.2 |
| Matisse Thybulle (LAL) | 99% | 26.0<br><sub>11,25,26,27,25</sub> | 7.5<br><sub>2,3,10,9,0</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>1,3,5,2,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.3<br><sub>0,2,3,0,2</sub> |  | 1.1<br><sub>0,1,1,1,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 2.4 | 0.7 | 1.1 | 11.8 |
| Sandro Mamukelashvili (LAL) | 99% | 19.7<br><sub>17,14,17,22,17</sub> | 9.0<br><sub>7,6,10,9,4</sub> |  | 3.9<br><sub>2,6,1,3,0</sub> |  | 1.3<br><sub>1,0,0,1,3</sub> |  | 0.9<br><sub>1,1,2,0,0</sub> |  | 0.7 | 0.5 | 0.9 | 14.2 |
| Ziaire Williams (LAL) | 99% | 19.6<br><sub>25,26,21,17,13</sub> | 8.0<br><sub>20,17,5,4,3</sub> |  | 2.4<br><sub>4,3,2,3,3</sub> |  | 1.1<br><sub>1,2,0,3,0</sub> |  | 1.0<br><sub>5,5,1,0,1</sub> |  | 0.9 | 0.3 | 0.9 | 11.5 |
| Collin Sexton (LAL) | 99% | 18.5<br><sub>12,11,20,18,11</sub> | 12.0<br><sub>9,7,16,9,6</sub> |  | 2.0<br><sub>3,1,3,1,1</sub> |  | 2.1<br><sub>2,0,2,4,1</sub> |  | 1.1<br><sub>0,1,1,3,0</sub> |  | 0.7 | 0.2 | 1.7 | 16.1 |
| Carson Cooper (LAL) | 38% | 9.9<br><sub>-,-,13,-,-</sub> | 3.1<br><sub>-,-,4,-,-</sub> |  | 2.9<br><sub>-,-,4,-,-</sub> |  | 1.4<br><sub>-,-,4,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.3 | 0.6 | 7.4 |
| Jarred Vanderbilt (LAL) | 64% | 9.9<br><sub>9,9,-,4,-</sub> | 2.2<br><sub>0,0,-,2,-</sub> |  | 2.8<br><sub>3,0,-,3,-</sub> |  | 0.7<br><sub>0,1,-,0,-</sub> |  | 0.0<br><sub>0,0,-,0,-</sub> |  | 0.5 | 0.2 | 0.5 | 5.7 |
| Adou Thiero (LAL) | 72% | 9.3<br><sub>6,4,9,11,8</sub> | 2.8<br><sub>0,0,2,3,4</sub> |  | 2.0<br><sub>0,1,2,1,1</sub> |  | 0.5<br><sub>0,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.6 | 5.3 |
| Cameron Carr (LAL) | 38% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.1 |
| AK Okereke (LAL) | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 6.1 |
| Kevon Looney (LAL) | 16% | 8.0<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 4.9 |
| Jaden Hardy (LAL) | 16% | 7.5<br><sub>-,-,-,-,-</sub> | 4.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.4 |
| Chris Manon (LAL) | 52% | 6.2<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.2 |
| Ayo Dosunmu (MIN) | 99% | 37.4<br><sub>34,35,36,36,42</sub> | 20.7<br><sub>10,21,23,18,28</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>2,5,2,4,10</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.7<br><sub>3,2,8,2,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>2,1,4,2,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.4 | 0.4 | 2.4 | 29.9 |
| Jaden McDaniels (MIN) | 91% | 37.0<br><sub>-,39,30,39,39</sub> | 18.7<br><sub>-,7,11,21,15</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 6.5<br><sub>-,5,4,13,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 4.0<br><sub>-,7,4,7,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>-,0,1,2,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.5 | 0.9 | 2.5 | 29.2 |
| LaMelo Ball (MIN) | 99% | 34.1<br><sub>-,-,-,30,39</sub> | 22.4<br><sub>-,-,-,29,22</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>-,-,-,4,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 7.9<br><sub>-,-,-,7,17</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>-,-,-,7,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.5 | 0.2 | 3.6 | 35.1 |
| Rudy Gobert (MIN) | 91% | 32.3<br><sub>32,36,35,36,18</sub> | 10.6<br><sub>9,11,12,9,5</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 11.2<br><sub>7,13,9,12,5</sub> | 9.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>2,1,6,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.2 | 1.4 | 23.9 |
| Terrence Shannon Jr. (MIN) | 100% | 28.6<br><sub>36,24,-,-,-</sub> | 15.8<br><sub>18,13,-,-,-</sub> |  | 3.1<br><sub>2,0,-,-,-</sub> |  | 3.2<br><sub>5,2,-,-,-</sub> |  | 1.6<br><sub>2,3,-,-,-</sub> |  | 0.8 | 0.1 | 2.0 | 22.0 |
| Trey Lyles (MIN) | 99% | 28.5<br><sub>36,23,29,18,26</sub> | 10.3<br><sub>17,10,2,11,21</sub> |  | 6.3<br><sub>10,7,6,4,7</sub> |  | 1.5<br><sub>0,1,0,0,2</sub> |  | 1.6<br><sub>3,2,0,2,4</sub> |  | 0.8 | 0.5 | 1.1 | 18.1 |
| Zyon Pullin (MIN) | 91% | 18.1<br><sub>9,17,25,15,18</sub> | 7.3<br><sub>3,12,25,4,2</sub> |  | 2.0<br><sub>1,3,1,1,2</sub> |  | 2.4<br><sub>0,1,4,3,2</sub> |  | 0.2<br><sub>0,0,1,0,0</sub> |  | 0.7 | 0.2 | 0.9 | 11.7 |
| Jaylen Clark (MIN) | 80% | 17.3<br><sub>-,-,-,-,17</sub> | 5.6<br><sub>-,-,-,-,5</sub> |  | 2.1<br><sub>-,-,-,-,0</sub> |  | 1.1<br><sub>-,-,-,-,3</sub> |  | 0.6<br><sub>-,-,-,-,1</sub> |  | 0.9 | 0.2 | 0.6 | 8.8 |
| Johni Broome (MIN) | 64% | 10.3<br><sub>-,12,13,4,5</sub> | 3.7<br><sub>-,2,5,0,2</sub> |  | 2.7<br><sub>-,5,3,0,3</sub> |  | 0.4<br><sub>-,0,0,0,0</sub> |  | 0.2<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.2 | 0.5 | 6.9 |
| Cody Williams (MIN) | 52% | 9.3<br><sub>10,-,2,-,-</sub> | 0.9<br><sub>2,-,0,-,-</sub> |  | 1.1<br><sub>0,-,0,-,-</sub> |  | 0.3<br><sub>1,-,0,-,-</sub> |  | 0.0<br><sub>0,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 2.3 |
| Rocco Zikarsky (MIN) | 35% | 7.1<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.6 | 0.4 | 4.8 |

</details>


### SAC @ NOP
Out: Bennedict Mathurin (NOP), Karlo Matkovic (NOP), Jaron Pierre Jr. (NOP), Jonathan Mogbo (SAC), Keegan Murray (SAC), Ben Simmons (SAC)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.6–117.4 | SAC 36% | 2.75 / 1.57 | NOP -4.5 | 229.5 | NOP -8.5 covers 40%; o230.5 49% |
| Expected (weighted by chance each plays) | 112.6–117.8 | SAC 35% | 2.82 / 1.55 | NOP -5.5 | 229.5 | NOP -8.5 covers 40%; o230.5 49% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bryce McGowens (NOP) | Questionable | 55% | 13.5 | 5.3 | 1.5 | 1.0 | 0.5 | 0.6 | 0.2 | 0.4 | 7.8 | small |

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 37.4<br><sub>34,37,41,38,34</sub> | 26.3<br><sub>23,22,29,36,10</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>3,3,8,5,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 6.7<br><sub>4,5,7,5,7</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 3.1<br><sub>4,2,4,7,0</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.1 | 0.4 | 3.5 | 36.9 |
| De'Andre Hunter | 97% | 34.8<br><sub>35,37,37,34,33</sub> | 15.5<br><sub>9,26,25,14,14</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>2,10,4,2,7</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>2,4,1,1,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 2.1<br><sub>1,3,3,3,4</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.3 | 1.8 | 22.9 |
| Zach LaVine | 91% | 32.5<br><sub>-,-,-,32,29</sub> | 19.0<br><sub>-,-,-,20,14</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>-,-,-,8,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>-,-,-,3,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>-,-,-,3,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.4 | 2.1 | 25.4 |
| Domantas Sabonis | 99% | 28.0<br><sub>33,30,29,19,21</sub> | 13.3<br><sub>21,8,5,6,12</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 11.9<br><sub>11,13,13,7,10</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>6,4,1,1,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.4 | 2.3 | 29.3 |
| Maxime Raynaud | 98% | 22.1<br><sub>11,15,19,24,23</sub> | 10.8<br><sub>6,4,11,16,10</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 6.2<br><sub>2,2,3,6,9</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>2,5,2,5,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.3<br><sub>0,0,0,2,0</sub> |  | 0.5 | 0.5 | 1.2 | 18.6 |
| Precious Achiuwa | 99% | 21.6<br><sub>7,30,20,25,17</sub> | 9.3<br><sub>2,9,9,8,12</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 6.0<br><sub>2,5,7,6,8</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>0,2,1,0,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.8 | 1.0 | 16.6 |
| Emanuel Sharp | 99% | 16.5<br><sub>29,9,11,19,19</sub> | 5.3<br><sub>17,0,9,2,7</sub> |  | 1.4<br><sub>4,1,1,1,1</sub> |  | 0.9<br><sub>1,0,0,1,1</sub> |  | 0.7<br><sub>3,0,1,0,1</sub> |  | 0.7 | 0.3 | 0.7 | 7.6 |
| Malik Monk | 71% | 16.1<br><sub>-,-,12,8,19</sub> | 8.3<br><sub>-,-,4,0,12</sub> |  | 1.5<br><sub>-,-,1,0,2</sub> |  | 2.7<br><sub>-,-,1,0,2</sub> |  | 1.1<br><sub>-,-,0,0,1</sub> |  | 0.5 | 0.3 | 1.2 | 12.5 |
| Gabe Vincent | 91% | 15.0<br><sub>14,15,17,15,16</sub> | 5.4<br><sub>6,9,0,0,8</sub> |  | 1.2<br><sub>0,0,0,4,0</sub> |  | 1.4<br><sub>1,5,3,1,2</sub> |  | 0.7<br><sub>2,1,0,0,1</sub> |  | 0.5 | 0.2 | 0.7 | 8.1 |
| Leaky Black | 98% | 13.4<br><sub>22,16,15,19,3</sub> | 2.8<br><sub>9,4,2,1,0</sub> |  | 2.4<br><sub>4,1,2,4,1</sub> |  | 1.0<br><sub>2,0,0,4,1</sub> |  | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.7 | 0.5 | 0.4 | 6.2 |
| Daeqwon Plowden | 67% | 11.0<br><sub>19,13,-,2,7</sub> | 3.9<br><sub>2,3,-,5,3</sub> |  | 1.2<br><sub>3,1,-,1,0</sub> |  | 0.6<br><sub>1,0,-,0,1</sub> |  | 0.5<br><sub>0,1,-,0,1</sub> |  | 0.4 | 0.1 | 0.4 | 5.7 |
| Dylan Cardwell | 88% | 10.2<br><sub>6,3,-,5,4</sub> | 2.6<br><sub>0,0,-,2,0</sub> |  | 3.7<br><sub>1,1,-,0,1</sub> |  | 0.6<br><sub>0,0,-,0,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.3 | 0.8 | 0.5 | 7.0 |

</details>

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Michael Porter Jr. | 98% | 35.0<br><sub>-,42,34,33,31</sub> | 20.0<br><sub>-,21,28,13,15</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 6.5<br><sub>-,13,7,2,5</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>-,2,1,1,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 3.1<br><sub>-,3,3,3,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.1 | 0.5 | 1.8 | 28.7 |
| Zion Williamson | 96% | 34.8<br><sub>32,39,35,34,36</sub> | 24.3<br><sub>29,31,23,24,28</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 6.1<br><sub>9,5,3,5,5</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>3,6,3,3,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 0.5<br><sub>2,1,0,2,0</sub> |  | 1.4 | 1.1 | 2.5 | 34.3 |
| Jeremiah Fears | 99% | 30.5<br><sub>25,24,23,30,29</sub> | 16.4<br><sub>14,4,12,14,12</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>4,2,5,1,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 5.3<br><sub>3,2,4,5,5</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.3<br><sub>2,0,2,2,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.6 | 2.4 | 26.0 |
| Jalen Green | 99% | 29.3<br><sub>28,31,26,30,29</sub> | 15.7<br><sub>19,12,4,21,18</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>2,4,3,6,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>1,4,2,4,6</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>3,2,0,0,3</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.4 | 1.9 | 22.9 |
| Saddiq Bey | 99% | 28.0<br><sub>27,32,16,23,24</sub> | 13.8<br><sub>7,11,7,5,15</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>3,5,3,3,5</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>4,2,2,1,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.9<br><sub>2,3,1,1,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.2 | 0.8 | 20.5 |
| Herbert Jones | 99% | 25.4<br><sub>15,29,24,18,29</sub> | 7.2<br><sub>3,3,8,0,9</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>3,3,3,1,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>1,1,1,1,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9<br><sub>1,1,1,0,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.5 | 0.4 | 1.0 | 12.3 |
| Derik Queen | 99% | 22.7<br><sub>15,24,28,24,18</sub> | 11.3<br><sub>7,14,14,14,6</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 7.0<br><sub>4,5,10,7,5</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>2,1,5,3,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.4<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.3 | 2.0 | 20.8 |
| Yves Missi | 99% | 19.6<br><sub>13,20,19,17,20</sub> | 5.9<br><sub>2,7,8,6,4</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 6.8<br><sub>5,5,10,8,1</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.1<br><sub>0,0,2,1,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.4 | 0.7 | 13.8 |
| Trendon Watford | 96% | 15.8<br><sub>18,14,11,16,15</sub> | 5.2<br><sub>3,4,5,4,6</sub> |  | 3.1<br><sub>5,0,3,4,3</sub> |  | 1.5<br><sub>2,0,1,2,1</sub> |  | 0.2<br><sub>0,0,1,0,2</sub> |  | 0.6 | 0.4 | 0.8 | 9.8 |
| DeAndre Jordan | 23% | 12.3<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 5.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.6 | 0.6 | 9.3 |
| Terance Mann | 38% | 8.9<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.2 |

</details>


### CHI @ SAS
Out: De'Aaron Fox (SAS), Keldon Johnson (SAS), Tobe Awaka (CHI), Jaylin Sellers (CHI), Dailyn Swain (CHI), Caleb Wilson (CHI)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Smith 3PM under 1.5 | CHI @ SAS | draftkings | 2.26 | 2.24 | 1.80 | 55.6% | 41.3% | 44.7% | +1.1% | +25.7% | 0.2% |

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Norman Powell | 98% | 28.2<br><sub>-,26,-,34,25</sub> | 18.9<br><sub>-,14,-,34,14</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>-,1,-,3,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>-,2,-,2,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>-,1,-,5,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.2 | 1.7 | 24.1 |
| Matas Buzelis | 99% | 27.1<br><sub>21,26,37,22,28</sub> | 14.0<br><sub>8,10,18,12,19</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 4.9<br><sub>4,2,8,5,3</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>3,5,2,0,4</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>2,2,3,0,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.6 | 0.9 | 1.6 | 20.7 |
| Josh Giddey | 99% | 26.8<br><sub>-,32,26,30,26</sub> | 11.2<br><sub>-,18,9,14,9</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 6.5<br><sub>-,8,3,8,10</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 7.1<br><sub>-,4,11,7,6</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 1.2<br><sub>-,3,1,2,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.4 | 2.3 | 24.8 |
| Isaac Okoro | 99% | 23.9<br><sub>19,34,28,27,26</sub> | 7.9<br><sub>1,9,18,12,15</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>4,3,7,4,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>2,2,2,2,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8<br><sub>0,1,3,0,2</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 0.7 | 0.3 | 0.7 | 12.3 |
| Jalen Smith | 99% | 23.7<br><sub>18,24,24,29,24</sub> | 11.2<br><sub>2,14,4,4,12</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 7.1<br><sub>5,9,10,7,8</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>1,1,4,3,4</sub> |  | 1.5<br><sub>0,3,0,1,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.6 | 0.6 | 1.1 | 20.2 |
| Tre Jones | 99% | 19.4<br><sub>24,20,25,18,17</sub> | 10.9<br><sub>10,17,11,13,13</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>5,3,0,3,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 4.2<br><sub>6,1,5,4,11</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 0.3<br><sub>0,1,0,0,0</sub> |  | 0.8 | 0.1 | 1.2 | 17.4 |
| Nic Claxton | 99% | 18.8<br><sub>18,24,24,25,18</sub> | 7.4<br><sub>11,5,15,6,6</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>3,6,5,6,5</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 1.5<br><sub>0,2,0,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.6 | 0.8 | 13.4 |
| Buddy Hield | 98% | 17.2<br><sub>16,22,18,13,16</sub> | 7.8<br><sub>11,10,14,6,16</sub> |  | 2.6<br><sub>1,5,3,2,5</sub> |  | 1.4<br><sub>0,1,1,1,3</sub> |  | 1.4<br><sub>3,1,4,2,4</sub> |  | 0.6 | 0.1 | 0.8 | 11.8 |
| Patrick Williams | 98% | 16.7<br><sub>18,18,16,22,21</sub> | 5.9<br><sub>5,0,3,10,11</sub> | 4.5 · –<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>1,1,0,5,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1<br><sub>2,3,2,0,0</sub> |  | 0.7<br><sub>1,0,1,2,2</sub> |  | 0.6 | 0.3 | 0.8 | 9.4 |
| Jordan Hawkins | 91% | 11.9<br><sub>12,-,28,-,-</sub> | 5.0<br><sub>3,-,19,-,-</sub> |  | 1.4<br><sub>1,-,1,-,-</sub> |  | 0.8<br><sub>3,-,0,-,-</sub> |  | 0.6<br><sub>0,-,3,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 7.2 |
| Noa Essengue | 92% | 11.5<br><sub>19,13,15,20,8</sub> | 4.9<br><sub>6,9,4,9,3</sub> |  | 2.4<br><sub>3,2,3,2,1</sub> |  | 0.6<br><sub>1,0,1,2,0</sub> |  | 0.4<br><sub>2,1,0,1,0</sub> |  | 0.5 | 0.1 | 0.6 | 7.9 |
| Leonard Miller | 58% | 8.8<br><sub>12,-,-,-,7</sub> | 4.2<br><sub>2,-,-,-,7</sub> |  | 2.2<br><sub>2,-,-,-,3</sub> |  | 0.6<br><sub>1,-,-,-,0</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.4 | 7.1 |
| Zach Collins | 52% | 7.8<br><sub>12,-,-,-,6</sub> | 3.3<br><sub>7,-,-,-,2</sub> |  | 2.1<br><sub>1,-,-,-,5</sub> |  | 0.8<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>1,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.4 | 6.1 |
| Orlando Robinson | 25% | 6.7<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.4 |

</details>

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle | 99% | 31.4<br><sub>32,36,40,36,28</sub> | 18.6<br><sub>20,15,17,23,21</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>4,5,6,6,2</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 7.8<br><sub>4,5,6,14,8</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>2,3,1,3,0</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.2 | 0.4 | 2.6 | 31.6 |
| Victor Wembanyama | 99% | 31.3<br><sub>35,39,39,31,27</sub> | 31.3<br><sub>35,30,46,39,26</sub> | 32.5 · –<br><sub>o 46% · u 54%</sub> | 12.2<br><sub>14,14,15,12,16</sub> | 12.5<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>1,1,8,1,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>4,2,2,2,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2 | 3.2 | 2.3 | 46.9 |
| Devin Vassell | 99% | 30.6<br><sub>35,32,38,36,27</sub> | 12.3<br><sub>16,13,12,16,13</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>3,6,5,2,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 3.2<br><sub>5,3,1,0,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>3,3,2,2,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.5 | 0.5 | 0.9 | 19.4 |
| Dylan Harper | 99% | 28.7<br><sub>8,32,-,-,32</sub> | 16.6<br><sub>5,11,-,-,17</sub> | 19.5 · –<br><sub>o 45% · u 55%</sub> | 4.7<br><sub>1,4,-,-,4</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 4.9<br><sub>0,7,-,-,7</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.0<br><sub>0,0,-,-,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 1.0 | 0.2 | 1.9 | 26.2 |
| Julian Champagnie | 99% | 28.2<br><sub>32,30,30,32,31</sub> | 9.8<br><sub>6,5,2,6,6</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>7,5,4,4,7</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>2,3,0,2,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>2,1,0,1,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.5 | 0.7 | 16.7 |
| Carter Bryant | 99% | 22.6<br><sub>17,22,31,26,28</sub> | 6.6<br><sub>0,7,6,5,10</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>2,3,6,3,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>1,0,2,3,0</sub> |  | 1.0<br><sub>0,1,1,1,2</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.6 | 0.6 | 0.8 | 11.9 |
| Tobias Harris | 97% | 20.3<br><sub>-,-,15,22,-</sub> | 10.0<br><sub>-,-,6,11,-</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>-,-,4,6,-</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>-,-,1,2,-</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.8<br><sub>-,-,1,1,-</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.5 | 1.0 | 16.0 |
| Harrison Barnes | 91% | 15.3<br><sub>11,14,19,13,14</sub> | 5.0<br><sub>0,0,4,4,0</sub> |  | 1.8<br><sub>2,2,2,2,0</sub> |  | 1.0<br><sub>3,0,1,1,0</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.4 | 0.1 | 0.4 | 7.9 |
| Jordan McLaughlin | 88% | 14.9<br><sub>11,6,15,15,17</sub> | 4.3<br><sub>8,0,1,5,4</sub> |  | 2.1<br><sub>1,1,2,1,6</sub> |  | 2.4<br><sub>0,0,3,4,2</sub> |  | 0.4<br><sub>2,0,0,1,0</sub> |  | 1.1 | 0.1 | 0.6 | 8.8 |
| Tarris Reed Jr. | 80% | 12.2<br><sub>11,9,3,18,20</sub> | 3.6<br><sub>0,0,0,8,6</sub> |  | 4.6<br><sub>6,2,1,4,8</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 0.9 | 8.6 |
| Luke Kornet | 99% | 11.9<br><sub>-,-,11,-,-</sub> | 3.0<br><sub>-,-,0,-,-</sub> |  | 3.3<br><sub>-,-,0,-,-</sub> |  | 1.1<br><sub>-,-,1,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.5 | 0.3 | 7.4 |
| Ja'Kobi Gillespie | 67% | 11.0<br><sub>-,-,24,11,11</sub> | 4.0<br><sub>-,-,17,0,3</sub> |  | 1.0<br><sub>-,-,1,1,0</sub> |  | 1.1<br><sub>-,-,2,2,0</sub> |  | 0.6<br><sub>-,-,5,0,1</sub> |  | 0.7 | 0.1 | 0.4 | 6.2 |
| David Jones Garcia | 52% | 6.1<br><sub>1,-,-,-,2</sub> | 2.5<br><sub>0,-,-,-,0</sub> |  | 1.3<br><sub>2,-,-,-,1</sub> |  | 0.9<br><sub>0,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.4 | 4.7 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-18/`._
