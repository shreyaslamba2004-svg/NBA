# NBA model · Fri 01 Jan 2027 (US date)

Updated **Sat 02 Jan, 12:43 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2027-01-01/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| DAL @ HOU | player minutes | Walter Clayton Jr. projected 29 min; most in his last 10 games is 21 | minutes 29 vs 16 this season; teammates out: Irving, II, Washington (~78 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trae Young AST over 13.5 (14+) | SAS @ WAS | draftkings | 17.60 | 11.68 | 5.56 | 18.0% | 5.3% | 8.6% | +50.6% | +216.8% | 0.8% |
| Victor Wembanyama PTS over 49.5 (50+) | SAS @ WAS | draftkings | 24.00 | 19.01 | 10.84 | 9.2% | 3.9% | 5.3% | +26.2% | +121.3% | 0.3% |
| Trae Young PRA over 49.5 (50+) | SAS @ WAS | draftkings | 24.00 | 19.69 | 11.71 | 8.5% | 3.9% | 5.1% | +22.0% | +105.0% | 0.2% |
| AJ Dybantsa PTS over 34.5 (35+) | SAS @ WAS | draftkings | 27.00 | 22.57 | 13.79 | 7.2% | 3.5% | 4.4% | +19.7% | +95.8% | 0.2% |
| AJ Dybantsa PRA over 44.5 (45+) | SAS @ WAS | draftkings | 16.20 | 13.59 | 8.34 | 12.0% | 5.8% | 7.4% | +19.2% | +94.2% | 0.3% |
| Victor Wembanyama PTS over 44.5 (45+) | SAS @ WAS | draftkings | 12.60 | 10.59 | 6.53 | 15.3% | 7.4% | 9.4% | +18.9% | +93.0% | 0.4% |
| Keyonte George PTS over 34.5 (35+) | BOS @ UTA | draftkings | 24.00 | 20.20 | 12.47 | 8.0% | 3.9% | 5.0% | +18.8% | +92.5% | 0.2% |
| Victor Wembanyama PRA over 64.5 (65+) | SAS @ WAS | draftkings | 15.20 | 12.79 | 7.90 | 12.7% | 6.2% | 7.8% | +18.8% | +92.5% | 0.3% |
| Victor Wembanyama PRA over 69.5 (70+) | SAS @ WAS | draftkings | 24.00 | 20.37 | 12.73 | 7.9% | 3.9% | 4.9% | +17.8% | +88.6% | 0.2% |
| AJ Dybantsa PA over 39.5 (40+) | SAS @ WAS | draftkings | 27.00 | 22.94 | 14.33 | 7.0% | 3.5% | 4.4% | +17.8% | +88.5% | 0.2% |
| Keyonte George PTS over 29.5 (30+) | BOS @ UTA | draftkings | 11.00 | 9.44 | 6.00 | 16.7% | 8.5% | 10.6% | +16.4% | +83.2% | 0.4% |
| AJ Dybantsa PR over 39.5 (40+) | SAS @ WAS | draftkings | 14.20 | 12.25 | 7.86 | 12.7% | 6.6% | 8.2% | +15.8% | +80.8% | 0.3% |
| Tyrese Maxey AST over 9.5 (10+) | PHI @ MIL | draftkings | 18.80 | 16.37 | 10.63 | 9.4% | 5.0% | 6.1% | +14.8% | +76.8% | 0.2% |
| Kevin Durant AST over 7.5 (8+) | DAL @ HOU | draftkings | 18.80 | 16.47 | 10.81 | 9.2% | 5.0% | 6.1% | +14.0% | +73.9% | 0.2% |
| Jaren Jackson Jr. PA over 24.5 (25+) | BOS @ UTA | draftkings | 11.00 | 9.65 | 6.35 | 15.8% | 8.5% | 10.4% | +13.9% | +73.4% | 0.4% |
| Keyonte George PRA over 44.5 (45+) | BOS @ UTA | draftkings | 12.20 | 10.74 | 7.10 | 14.1% | 7.7% | 9.3% | +13.5% | +71.9% | 0.3% |
| RJ Barrett PTS over 39.5 (40+) | LAC @ TOR | draftkings | 20.40 | 18.08 | 12.07 | 8.3% | 4.6% | 5.5% | +12.8% | +69.0% | 0.2% |
| Victor Wembanyama PRA over 59.5 (60+) | SAS @ WAS | draftkings | 8.60 | 7.67 | 5.18 | 19.3% | 10.9% | 13.0% | +12.0% | +66.1% | 0.4% |
| Kevin Durant AST over 5.5 (6+) | DAL @ HOU | draftkings | 5.70 | 5.11 | 3.47 | 28.8% | 16.4% | 19.6% | +11.5% | +64.1% | 0.6% |
| Keyonte George PRA over 49.5 (50+) | BOS @ UTA | draftkings | 23.00 | 20.66 | 14.08 | 7.1% | 4.1% | 4.8% | +11.3% | +63.3% | 0.1% |
| Kevin Porter Jr. REB over 5.5 (6+) | ORL @ DET | draftkings | 8.30 | 7.46 | 5.09 | 19.7% | 11.3% | 13.4% | +11.3% | +63.2% | 0.4% |
| Jaren Jackson Jr. PRA over 29.5 (30+) | BOS @ UTA | draftkings | 8.80 | 7.93 | 5.43 | 18.4% | 10.6% | 12.6% | +11.0% | +62.0% | 0.4% |
| Joel Embiid AST over 7.5 (8+) | PHI @ MIL | draftkings | 13.20 | 11.89 | 8.15 | 12.3% | 7.1% | 8.4% | +11.0% | +62.0% | 0.2% |
| Trae Young PTS over 29.5 (30+) | SAS @ WAS | draftkings | 10.00 | 9.02 | 6.19 | 16.2% | 9.3% | 11.1% | +10.9% | +61.6% | 0.3% |
| Jaren Jackson Jr. PRA over 34.5 (35+) | BOS @ UTA | draftkings | 19.00 | 17.18 | 11.84 | 8.5% | 4.9% | 5.8% | +10.6% | +60.5% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant AST over 4.5 (5+) | DAL @ HOU | draftkings | 3.21 | 3.04 | 2.27 | 44.0% | 29.1% | 32.9% | +5.7% | +41.2% | 0.6% |

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| AJ Dybantsa PRA over 34.5 (35+) | SAS @ WAS | draftkings | 3.94 | Alex Sarr | 44.4% | 37.9% | +7.9% |
| Aaron Gordon PRA under 21.5 | LAC @ TOR | draftkings | 1.96 | Baba Miller | 68.4% | 74.4% | +6.1% |
| Bub Carrington PRA over 11.5 (12+) | SAS @ WAS | draftkings | 1.93 | Will Riley | 84.3% | 73.8% | +5.3% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trae Young AST over 9.5 (10+) | SAS @ WAS | draftkings | 3.37 | 2.93 | 1.90 | 52.5% | 27.7% | 34.1% | +14.9% | +77.0% | 1.6% |
| Trae Young RA over 10.5 (11+) | SAS @ WAS | draftkings | 1.93 | 1.84 | 1.40 | 71.6% | 48.4% | 54.3% | +5.1% | +38.5% | 1.4% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| SAS @ WAS | Sat 02 Jan 09:00 | 117.7–103.7 | SAS 84% | 1.19 / 6.29 | WAS +13.5 | 221.5 | WAS +12.5 covers 46%; o218.5 56% |
| ORL @ DET | Sat 02 Jan 11:30 | 106.5–113.4 | ORL 31% | 3.21 / 1.45 | DET -6.5 | 219.5 | DET -7.5 covers 48%; o211.5 67% |
| LAC @ TOR | Sat 02 Jan 11:30 | 106.6–110.5 | LAC 39% | 2.56 / 1.64 | TOR -4.5 | 216.5 | TOR -8.5 covers 37%; o218.5 47% |
| PHI @ MIL | Sat 02 Jan 12:00 | 115.5–104.8 | PHI 78% | 1.29 / 4.50 | MIL +10.5 | 220.5 | MIL +11.5 covers 52%; o228.5 33% |
| DAL @ HOU | Sat 02 Jan 12:30 | 109.0–116.2 | DAL 30% | 3.28 / 1.44 | HOU -7.5 | 225.5 | HOU -14.5 covers 30%; o220.5 60% |
| BOS @ UTA | Sat 02 Jan 13:30 | 117.9–107.0 | BOS 78% | 1.28 / 4.56 | UTA +10.5 | 224.5 | UTA +8.5 covers 43%; o225.5 49% |

### SAS @ WAS
Out: Justin Champagnie (WAS), Kyshawn George (WAS), Draymond Green (WAS), Moses Moody (WAS), Kristaps Porzingis (WAS), Tristan Vukcevic (WAS), Jamir Watkins (WAS), De'Aaron Fox (SAS), Keldon Johnson (SAS)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Dybantsa AST over 3.5 (4+) | SAS @ WAS | draftkings | 2.27 | 2.25 | 1.87 | 53.4% | 41.4% | 44.5% | +1.0% | +21.2% | 0.2% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.7–103.7 | SAS 84% | 1.19 / 6.29 | WAS +13.5 | 221.5 | WAS +12.5 covers 46%; o218.5 56% |
| Expected (weighted by chance each plays) | 117.4–104.3 | SAS 82% | 1.21 / 5.68 | WAS +13.5 | 221.5 | WAS +12.5 covers 48%; o218.5 56% |
| if Alex Sarr plays | 117.1–104.3 | SAS 82% | 1.22 / 5.49 | WAS +12.5 | 221.5 | WAS +12.5 covers 49%; o218.5 56% |
| if Will Riley plays | 117.8–103.8 | SAS 84% | 1.19 / 6.28 | WAS +13.5 | 221.5 | WAS +12.5 covers 46%; o218.5 57% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Alex Sarr (WAS) | Questionable | 55% | 32.9 | 16.4 | 7.4 | 2.3 | 1.9 | 0.9 | 1.8 | 1.5 | 26.0 | full tables below |
| Maliq Brown (SAS) | Day-To-Day | 70% | 6.5 | 0.3 | 1.6 | 0.6 | 0.0 | 0.2 | 0.2 | 0.3 | 2.5 | small |
| Will Riley (WAS) | Questionable | 55% | 28.0 | 12.6 | 3.4 | 2.0 | 1.3 | 0.9 | 0.2 | 1.4 | 18.0 | full tables below |

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle | 99% | 32.2<br><sub>33,35,28,29,35</sub> | 19.4<br><sub>14,4,24,19,28</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>1,3,4,6,2</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 7.6<br><sub>7,7,4,8,14</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>3,1,3,2,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.2 | 0.3 | 2.7 | 31.8 |
| Victor Wembanyama | 99% | 31.8<br><sub>34,35,-,28,28</sub> | 31.8<br><sub>25,41,-,25,31</sub> | 29.5 · –<br><sub>o 49% · u 51%</sub> | 12.3<br><sub>16,13,-,9,13</sub> | 11.5<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>0,0,-,4,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>1,2,-,3,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.2 | 3.4 | 2.5 | 47.1 |
| Devin Vassell | 99% | 30.8<br><sub>32,37,27,29,32</sub> | 11.7<br><sub>5,15,11,8,16</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>2,7,7,3,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 3.0<br><sub>3,1,5,7,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>1,3,2,0,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.4 | 0.8 | 19.0 |
| Dylan Harper | 99% | 30.5<br><sub>35,35,28,33,31</sub> | 17.7<br><sub>21,4,26,20,6</sub> | 19.5 · –<br><sub>o 44% · u 56%</sub> | 5.0<br><sub>8,3,4,6,6</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 5.1<br><sub>2,9,8,6,7</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>1,0,4,2,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.2 | 1.8 | 27.8 |
| Julian Champagnie | 99% | 30.0<br><sub>32,35,23,28,36</sub> | 9.9<br><sub>11,7,11,10,11</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 5.3<br><sub>7,5,8,6,2</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>2,2,2,1,2</sub> |  | 1.9<br><sub>2,2,3,3,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.4 | 0.8 | 17.0 |
| Tobias Harris | 98% | 22.5<br><sub>23,22,28,25,21</sub> | 9.9<br><sub>5,8,11,12,13</sub> |  | 5.2<br><sub>8,8,7,7,4</sub> |  | 1.6<br><sub>4,1,3,1,0</sub> |  | 0.9<br><sub>0,1,2,2,1</sub> |  | 0.8 | 0.4 | 0.8 | 16.7 |
| Carter Bryant | 99% | 21.4<br><sub>17,16,25,21,27</sub> | 6.9<br><sub>8,5,21,18,0</sub> |  | 3.6<br><sub>1,4,3,3,5</sub> |  | 1.3<br><sub>0,0,2,1,1</sub> |  | 1.1<br><sub>1,1,4,3,0</sub> |  | 0.8 | 0.4 | 0.7 | 11.8 |
| Luke Kornet | 99% | 15.0<br><sub>4,13,22,20,15</sub> | 4.1<br><sub>0,4,2,8,7</sub> |  | 4.3<br><sub>1,3,6,6,3</sub> |  | 1.1<br><sub>0,0,1,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.3 | 9.5 |
| Ja'Kobi Gillespie | 93% | 12.2<br><sub>13,11,18,18,13</sub> | 3.5<br><sub>2,5,7,3,3</sub> |  | 1.1<br><sub>0,0,5,0,1</sub> |  | 1.4<br><sub>2,0,4,3,2</sub> |  | 0.4<br><sub>0,1,1,1,1</sub> |  | 0.5 | 0.1 | 0.4 | 6.1 |
| Harrison Barnes | 52% | 9.4<br><sub>3,-,18,-,-</sub> | 3.0<br><sub>0,-,6,-,-</sub> |  | 1.1<br><sub>1,-,1,-,-</sub> |  | 0.7<br><sub>0,-,2,-,-</sub> |  | 0.3<br><sub>0,-,2,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.8 |
| Jordan McLaughlin | 64% | 8.0<br><sub>4,-,-,8,-</sub> | 2.2<br><sub>0,-,-,0,-</sub> |  | 1.2<br><sub>0,-,-,2,-</sub> |  | 1.2<br><sub>2,-,-,2,-</sub> |  | 0.1<br><sub>0,-,-,0,-</sub> |  | 0.5 | 0.1 | 0.4 | 4.6 |
| Tarris Reed Jr. | 67% | 7.7<br><sub>10,-,17,-,2</sub> | 2.5<br><sub>3,-,7,-,0</sub> |  | 3.2<br><sub>1,-,9,-,1</sub> |  | 0.4<br><sub>0,-,2,-,0</sub> |  | 0.0<br><sub>0,-,0,-,0</sub> |  | 0.2 | 0.3 | 0.4 | 6.1 |
| David Jones Garcia | 63% | 6.1<br><sub>-,-,7,-,-</sub> | 2.8<br><sub>-,-,6,-,-</sub> |  | 1.4<br><sub>-,-,1,-,-</sub> |  | 1.1<br><sub>-,-,1,-,-</sub> |  | 0.1<br><sub>-,-,1,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.2 |

</details>

<details><summary>WAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Dybantsa | 99% | 36.9<br><sub>35,33,34,32,32</sub> | 22.4<br><sub>23,18,25,12,19</sub> | 17.5 · –<br><sub>o 53% · u 47%</sub> | 7.6<br><sub>6,5,3,4,7</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 4.0<br><sub>5,4,5,3,2</sub> | 3.5<br><sub>o 44% · u 55%</sub> | 1.4<br><sub>1,1,0,0,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0 | 0.5 | 3.2 | 34.1 |
| Trae Young | 99% | 35.6<br><sub>34,33,34,34,32</sub> | 21.9<br><sub>12,19,13,24,17</sub> | 17.5 · –<br><sub>o 55% · u 45%</sub> | 3.3<br><sub>4,3,5,5,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 10.0<br><sub>11,6,10,13,9</sub> | 7.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>1,2,1,5,2</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 1.1 | 0.2 | 3.8 | 35.2 |
| Tre Johnson | 99% | 30.9<br><sub>13,24,23,18,28</sub> | 15.2<br><sub>3,15,13,7,12</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>2,3,2,2,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>0,3,2,1,5</sub> |  | 2.2<br><sub>1,3,3,1,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.2 | 1.6 | 20.5 |
| Bilal Coulibaly | 99% | 28.9<br><sub>26,25,19,20,30</sub> | 10.3<br><sub>8,15,0,2,9</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>2,6,1,1,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>0,2,4,2,1</sub> |  | 1.0<br><sub>1,3,0,0,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.1 | 0.8 | 1.4 | 16.8 |
| Bub Carrington | 88% | 28.4<br><sub>4,6,23,26,24</sub> | 11.4<br><sub>0,0,9,14,4</sub> | 6.5 · –<br><sub>o 54% · u 46%</sub> | 3.2<br><sub>1,1,2,4,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 3.5<br><sub>0,0,5,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>0,0,3,4,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.7 | 0.2 | 1.7 | 18.2 |
| John Ukomadu | 63% | 27.0<br><sub>-,-,17,14,26</sub> | 10.5<br><sub>-,-,7,8,6</sub> |  | 6.3<br><sub>-,-,6,9,2</sub> |  | 1.9<br><sub>-,-,1,1,2</sub> |  | 1.1<br><sub>-,-,0,2,1</sub> |  | 1.2 | 0.7 | 1.4 | 18.7 |
| Khris Middleton | 52% | 21.8<br><sub>6,9,-,-,-</sub> | 7.8<br><sub>0,0,-,-,-</sub> |  | 3.4<br><sub>1,1,-,-,-</sub> |  | 2.1<br><sub>0,0,-,-,-</sub> |  | 0.8<br><sub>0,0,-,-,-</sub> |  | 0.7 | 0.1 | 1.3 | 13.3 |
| Deandre Ayton | 58% | 20.8<br><sub>-,17,15,-,12</sub> | 7.2<br><sub>-,4,8,-,0</sub> |  | 6.5<br><sub>-,5,5,-,4</sub> |  | 1.0<br><sub>-,1,2,-,0</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.4 | 0.5 | 0.8 | 14.7 |
| Tre Mann | 52% | 20.5<br><sub>-,-,-,9,22</sub> | 8.2<br><sub>-,-,-,3,6</sub> |  | 2.7<br><sub>-,-,-,1,5</sub> |  | 2.2<br><sub>-,-,-,1,2</sub> |  | 1.0<br><sub>-,-,-,1,1</sub> |  | 0.8 | 0.2 | 1.0 | 13.2 |
| Anthony Gill | 38% | 16.3<br><sub>-,-,-,-,1</sub> | 5.3<br><sub>-,-,-,-,3</sub> |  | 2.9<br><sub>-,-,-,-,0</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,1</sub> |  | 0.5 | 0.3 | 0.7 | 9.3 |
| Felix Okpara | 52% | 14.4<br><sub>-,-,2,-,-</sub> | 3.9<br><sub>-,-,0,-,-</sub> |  | 3.6<br><sub>-,-,0,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.5 | 0.6 | 8.2 |

</details>

<details><summary>if Alex Sarr plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle (SAS) | 99% | 32.3<br><sub>33,35,28,29,35</sub> | 19.3<br><sub>14,4,24,19,28</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>1,3,4,6,2</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 7.6<br><sub>7,7,4,8,14</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>3,1,3,2,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.2 | 0.3 | 2.7 | 31.8 |
| Victor Wembanyama (SAS) | 99% | 31.7<br><sub>34,35,-,28,28</sub> | 31.6<br><sub>25,41,-,25,31</sub> | 29.5 · –<br><sub>o 49% · u 51%</sub> | 12.3<br><sub>16,13,-,9,13</sub> | 11.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>0,0,-,4,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>1,2,-,3,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.2 | 3.5 | 2.5 | 47.0 |
| Devin Vassell (SAS) | 99% | 30.8<br><sub>32,37,27,29,32</sub> | 11.7<br><sub>5,15,11,8,16</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>2,7,7,3,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 3.0<br><sub>3,1,5,7,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>1,3,2,0,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.4 | 0.8 | 18.9 |
| Dylan Harper (SAS) | 99% | 30.5<br><sub>35,35,28,33,31</sub> | 17.6<br><sub>21,4,26,20,6</sub> | 19.5 · –<br><sub>o 44% · u 56%</sub> | 5.0<br><sub>8,3,4,6,6</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 5.1<br><sub>2,9,8,6,7</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>1,0,4,2,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.2 | 1.8 | 27.7 |
| Julian Champagnie (SAS) | 99% | 30.0<br><sub>32,35,23,28,36</sub> | 9.8<br><sub>11,7,11,10,11</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>7,5,8,6,2</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>2,2,2,1,2</sub> |  | 1.9<br><sub>2,2,3,3,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.4 | 0.8 | 16.9 |
| Tobias Harris (SAS) | 98% | 22.4<br><sub>23,22,28,25,21</sub> | 9.8<br><sub>5,8,11,12,13</sub> |  | 5.2<br><sub>8,8,7,7,4</sub> |  | 1.6<br><sub>4,1,3,1,0</sub> |  | 0.9<br><sub>0,1,2,2,1</sub> |  | 0.8 | 0.4 | 0.8 | 16.6 |
| Carter Bryant (SAS) | 99% | 21.5<br><sub>17,16,25,21,27</sub> | 7.0<br><sub>8,5,21,18,0</sub> |  | 3.6<br><sub>1,4,3,3,5</sub> |  | 1.3<br><sub>0,0,2,1,1</sub> |  | 1.1<br><sub>1,1,4,3,0</sub> |  | 0.8 | 0.4 | 0.7 | 11.9 |
| Luke Kornet (SAS) | 99% | 15.0<br><sub>4,13,22,20,15</sub> | 4.0<br><sub>0,4,2,8,7</sub> |  | 4.3<br><sub>1,3,6,6,3</sub> |  | 1.1<br><sub>0,0,1,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.4 | 9.5 |
| Ja'Kobi Gillespie (SAS) | 93% | 12.3<br><sub>13,11,18,18,13</sub> | 3.5<br><sub>2,5,7,3,3</sub> |  | 1.1<br><sub>0,0,5,0,1</sub> |  | 1.4<br><sub>2,0,4,3,2</sub> |  | 0.4<br><sub>0,1,1,1,1</sub> |  | 0.5 | 0.1 | 0.4 | 6.1 |
| Harrison Barnes (SAS) | 52% | 9.4<br><sub>3,-,18,-,-</sub> | 3.1<br><sub>0,-,6,-,-</sub> |  | 1.1<br><sub>1,-,1,-,-</sub> |  | 0.7<br><sub>0,-,2,-,-</sub> |  | 0.3<br><sub>0,-,2,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.9 |
| Jordan McLaughlin (SAS) | 64% | 7.9<br><sub>4,-,-,8,-</sub> | 2.2<br><sub>0,-,-,0,-</sub> |  | 1.2<br><sub>0,-,-,2,-</sub> |  | 1.2<br><sub>2,-,-,2,-</sub> |  | 0.1<br><sub>0,-,-,0,-</sub> |  | 0.5 | 0.1 | 0.4 | 4.6 |
| Tarris Reed Jr. (SAS) | 67% | 7.7<br><sub>10,-,17,-,2</sub> | 2.5<br><sub>3,-,7,-,0</sub> |  | 3.2<br><sub>1,-,9,-,1</sub> |  | 0.4<br><sub>0,-,2,-,0</sub> |  | 0.0<br><sub>0,-,0,-,0</sub> |  | 0.2 | 0.3 | 0.4 | 6.1 |
| David Jones Garcia (SAS) | 63% | 6.2<br><sub>-,-,7,-,-</sub> | 2.8<br><sub>-,-,6,-,-</sub> |  | 1.4<br><sub>-,-,1,-,-</sub> |  | 1.0<br><sub>-,-,1,-,-</sub> |  | 0.1<br><sub>-,-,1,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.2 |
| AJ Dybantsa (WAS) | 99% | 37.8<br><sub>35,33,34,32,32</sub> | 20.9<br><sub>23,18,25,12,19</sub> | 17.5 · –<br><sub>o 53% · u 47%</sub> | 7.6<br><sub>6,5,3,4,7</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 4.0<br><sub>5,4,5,3,2</sub> | 3.5<br><sub>o 44% · u 55%</sub> | 1.3<br><sub>1,1,0,0,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0 | 0.5 | 3.0 | 32.4 |
| Trae Young (WAS) | 99% | 36.3<br><sub>34,33,34,34,32</sub> | 21.2<br><sub>12,19,13,24,17</sub> | 17.5 · –<br><sub>o 55% · u 45%</sub> | 3.2<br><sub>4,3,5,5,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 10.2<br><sub>11,6,10,13,9</sub> | 7.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>1,2,1,5,2</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 1.2 | 0.2 | 3.6 | 34.6 |
| Alex Sarr (WAS) | 100% | 32.9<br><sub>27,31,32,31,32</sub> | 16.4<br><sub>12,9,24,6,24</sub> | 13.5 · – | 7.4<br><sub>5,4,10,4,4</sub> | 7.5 | 2.3<br><sub>1,2,0,1,1</sub> |  | 1.9<br><sub>2,3,4,2,2</sub> | 1.5 | 0.9 | 1.8 | 1.5 | 26.0 |
| Tre Johnson (WAS) | 99% | 29.4<br><sub>13,24,23,18,28</sub> | 13.3<br><sub>3,15,13,7,12</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>2,3,2,2,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>0,3,2,1,5</sub> |  | 2.0<br><sub>1,3,3,1,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.7 | 0.2 | 1.3 | 18.3 |
| Bilal Coulibaly (WAS) | 99% | 29.2<br><sub>26,25,19,20,30</sub> | 9.7<br><sub>8,15,0,2,9</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>2,6,1,1,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>0,2,4,2,1</sub> |  | 1.0<br><sub>1,3,0,0,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.1 | 0.8 | 1.2 | 15.7 |
| Bub Carrington (WAS) | 88% | 26.9<br><sub>4,6,23,26,24</sub> | 9.6<br><sub>0,0,9,14,4</sub> | 6.5 · –<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>1,1,2,4,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>0,0,5,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>0,0,3,4,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.2 | 1.4 | 15.8 |
| John Ukomadu (WAS) | 63% | 24.5<br><sub>-,-,17,14,26</sub> | 8.3<br><sub>-,-,7,8,6</sub> |  | 5.6<br><sub>-,-,6,9,2</sub> |  | 1.7<br><sub>-,-,1,1,2</sub> |  | 0.9<br><sub>-,-,0,2,1</sub> |  | 1.1 | 0.7 | 1.2 | 15.6 |
| Khris Middleton (WAS) | 52% | 18.5<br><sub>6,9,-,-,-</sub> | 6.0<br><sub>0,0,-,-,-</sub> |  | 2.9<br><sub>1,1,-,-,-</sub> |  | 1.6<br><sub>0,0,-,-,-</sub> |  | 0.6<br><sub>0,0,-,-,-</sub> |  | 0.6 | 0.1 | 1.0 | 10.5 |
| Tre Mann (WAS) | 52% | 17.4<br><sub>-,-,-,9,22</sub> | 6.2<br><sub>-,-,-,3,6</sub> |  | 2.3<br><sub>-,-,-,1,5</sub> |  | 1.9<br><sub>-,-,-,1,2</sub> |  | 0.7<br><sub>-,-,-,1,1</sub> |  | 0.7 | 0.1 | 0.8 | 10.5 |
| Deandre Ayton (WAS) | 58% | 17.2<br><sub>-,17,15,-,12</sub> | 5.5<br><sub>-,4,8,-,0</sub> |  | 5.4<br><sub>-,5,5,-,4</sub> |  | 0.8<br><sub>-,1,2,-,0</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.4 | 0.4 | 0.7 | 11.7 |
| Anthony Gill (WAS) | 38% | 13.0<br><sub>-,-,-,-,1</sub> | 3.9<br><sub>-,-,-,-,3</sub> |  | 2.3<br><sub>-,-,-,-,0</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,1</sub> |  | 0.4 | 0.2 | 0.5 | 7.1 |
| Felix Okpara (WAS) | 52% | 11.3<br><sub>-,-,2,-,-</sub> | 2.9<br><sub>-,-,0,-,-</sub> |  | 2.7<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.4 | 0.5 | 6.3 |

</details>

<details><summary>if Will Riley plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle (SAS) | 99% | 32.3<br><sub>33,35,28,29,35</sub> | 19.4<br><sub>14,4,24,19,28</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>1,3,4,6,2</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 7.6<br><sub>7,7,4,8,14</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>3,1,3,2,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.2 | 0.3 | 2.7 | 31.8 |
| Victor Wembanyama (SAS) | 99% | 31.7<br><sub>34,35,-,28,28</sub> | 31.7<br><sub>25,41,-,25,31</sub> | 29.5 · –<br><sub>o 49% · u 51%</sub> | 12.3<br><sub>16,13,-,9,13</sub> | 11.5<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>0,0,-,4,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>1,2,-,3,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.2 | 3.4 | 2.5 | 47.1 |
| Devin Vassell (SAS) | 99% | 30.8<br><sub>32,37,27,29,32</sub> | 11.7<br><sub>5,15,11,8,16</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>2,7,7,3,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 3.1<br><sub>3,1,5,7,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>1,3,2,0,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.4 | 0.8 | 19.0 |
| Dylan Harper (SAS) | 99% | 30.5<br><sub>35,35,28,33,31</sub> | 17.6<br><sub>21,4,26,20,6</sub> | 19.5 · –<br><sub>o 44% · u 56%</sub> | 5.0<br><sub>8,3,4,6,6</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 5.1<br><sub>2,9,8,6,7</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>1,0,4,2,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.2 | 1.8 | 27.7 |
| Julian Champagnie (SAS) | 99% | 30.0<br><sub>32,35,23,28,36</sub> | 9.9<br><sub>11,7,11,10,11</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>7,5,8,6,2</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>2,2,2,1,2</sub> |  | 1.9<br><sub>2,2,3,3,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.4 | 0.8 | 17.0 |
| Tobias Harris (SAS) | 98% | 22.4<br><sub>23,22,28,25,21</sub> | 9.8<br><sub>5,8,11,12,13</sub> |  | 5.2<br><sub>8,8,7,7,4</sub> |  | 1.6<br><sub>4,1,3,1,0</sub> |  | 0.9<br><sub>0,1,2,2,1</sub> |  | 0.8 | 0.4 | 0.8 | 16.6 |
| Carter Bryant (SAS) | 99% | 21.5<br><sub>17,16,25,21,27</sub> | 7.0<br><sub>8,5,21,18,0</sub> |  | 3.6<br><sub>1,4,3,3,5</sub> |  | 1.3<br><sub>0,0,2,1,1</sub> |  | 1.1<br><sub>1,1,4,3,0</sub> |  | 0.8 | 0.4 | 0.7 | 11.9 |
| Luke Kornet (SAS) | 99% | 15.0<br><sub>4,13,22,20,15</sub> | 4.1<br><sub>0,4,2,8,7</sub> |  | 4.3<br><sub>1,3,6,6,3</sub> |  | 1.1<br><sub>0,0,1,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.4 | 9.5 |
| Ja'Kobi Gillespie (SAS) | 93% | 12.3<br><sub>13,11,18,18,13</sub> | 3.5<br><sub>2,5,7,3,3</sub> |  | 1.1<br><sub>0,0,5,0,1</sub> |  | 1.4<br><sub>2,0,4,3,2</sub> |  | 0.4<br><sub>0,1,1,1,1</sub> |  | 0.5 | 0.1 | 0.4 | 6.1 |
| Harrison Barnes (SAS) | 52% | 9.4<br><sub>3,-,18,-,-</sub> | 3.1<br><sub>0,-,6,-,-</sub> |  | 1.2<br><sub>1,-,1,-,-</sub> |  | 0.7<br><sub>0,-,2,-,-</sub> |  | 0.3<br><sub>0,-,2,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.9 |
| Jordan McLaughlin (SAS) | 64% | 7.9<br><sub>4,-,-,8,-</sub> | 2.2<br><sub>0,-,-,0,-</sub> |  | 1.2<br><sub>0,-,-,2,-</sub> |  | 1.2<br><sub>2,-,-,2,-</sub> |  | 0.1<br><sub>0,-,-,0,-</sub> |  | 0.5 | 0.1 | 0.4 | 4.6 |
| Tarris Reed Jr. (SAS) | 67% | 7.7<br><sub>10,-,17,-,2</sub> | 2.5<br><sub>3,-,7,-,0</sub> |  | 3.3<br><sub>1,-,9,-,1</sub> |  | 0.4<br><sub>0,-,2,-,0</sub> |  | 0.0<br><sub>0,-,0,-,0</sub> |  | 0.2 | 0.3 | 0.4 | 6.1 |
| David Jones Garcia (SAS) | 63% | 6.2<br><sub>-,-,7,-,-</sub> | 2.9<br><sub>-,-,6,-,-</sub> |  | 1.4<br><sub>-,-,1,-,-</sub> |  | 1.1<br><sub>-,-,1,-,-</sub> |  | 0.1<br><sub>-,-,1,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.3 |
| AJ Dybantsa (WAS) | 99% | 37.4<br><sub>35,33,34,32,32</sub> | 21.1<br><sub>23,18,25,12,19</sub> | 17.5 · –<br><sub>o 53% · u 47%</sub> | 7.5<br><sub>6,5,3,4,7</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 4.0<br><sub>5,4,5,3,2</sub> | 3.5<br><sub>o 44% · u 55%</sub> | 1.2<br><sub>1,1,0,0,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0 | 0.5 | 2.9 | 32.6 |
| Trae Young (WAS) | 99% | 35.7<br><sub>34,33,34,34,32</sub> | 21.2<br><sub>12,19,13,24,17</sub> | 17.5 · –<br><sub>o 55% · u 45%</sub> | 3.2<br><sub>4,3,5,5,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 10.1<br><sub>11,6,10,13,9</sub> | 7.5<br><sub>o 57% · u 43%</sub> | 2.5<br><sub>1,2,1,5,2</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 1.2 | 0.2 | 3.5 | 34.5 |
| Tre Johnson (WAS) | 99% | 28.7<br><sub>13,24,23,18,28</sub> | 13.4<br><sub>3,15,13,7,12</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>2,3,2,2,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>0,3,2,1,5</sub> |  | 1.9<br><sub>1,3,3,1,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.7 | 0.2 | 1.4 | 18.4 |
| Will Riley (WAS) | 100% | 28.0<br><sub>26,26,42,22,-</sub> | 12.6<br><sub>13,6,24,6,-</sub> | 10.5 · – | 3.4<br><sub>4,1,9,2,-</sub> | 2.5 | 2.0<br><sub>2,3,2,3,-</sub> |  | 1.3<br><sub>1,1,4,1,-</sub> | 1.5 | 0.9 | 0.2 | 1.4 | 18.0 |
| Bilal Coulibaly (WAS) | 99% | 27.9<br><sub>26,25,19,20,30</sub> | 9.5<br><sub>8,15,0,2,9</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>2,6,1,1,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>0,2,4,2,1</sub> |  | 1.0<br><sub>1,3,0,0,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.1 | 0.8 | 1.2 | 15.3 |
| Bub Carrington (WAS) | 88% | 25.8<br><sub>4,6,23,26,24</sub> | 9.8<br><sub>0,0,9,14,4</sub> | 6.5 · –<br><sub>o 54% · u 46%</sub> | 3.0<br><sub>1,1,2,4,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>0,0,5,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>0,0,3,4,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.2 | 1.4 | 16.0 |
| John Ukomadu (WAS) | 63% | 24.8<br><sub>-,-,17,14,26</sub> | 9.0<br><sub>-,-,7,8,6</sub> |  | 5.7<br><sub>-,-,6,9,2</sub> |  | 1.7<br><sub>-,-,1,1,2</sub> |  | 0.9<br><sub>-,-,0,2,1</sub> |  | 1.1 | 0.6 | 1.2 | 16.4 |
| Khris Middleton (WAS) | 52% | 19.0<br><sub>6,9,-,-,-</sub> | 6.5<br><sub>0,0,-,-,-</sub> |  | 3.0<br><sub>1,1,-,-,-</sub> |  | 1.7<br><sub>0,0,-,-,-</sub> |  | 0.7<br><sub>0,0,-,-,-</sub> |  | 0.6 | 0.1 | 1.1 | 11.2 |
| Deandre Ayton (WAS) | 58% | 18.8<br><sub>-,17,15,-,12</sub> | 6.4<br><sub>-,4,8,-,0</sub> |  | 5.9<br><sub>-,5,5,-,4</sub> |  | 0.9<br><sub>-,1,2,-,0</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.4 | 0.5 | 0.7 | 13.1 |
| Tre Mann (WAS) | 52% | 16.5<br><sub>-,-,-,9,22</sub> | 6.0<br><sub>-,-,-,3,6</sub> |  | 2.2<br><sub>-,-,-,1,5</sub> |  | 1.8<br><sub>-,-,-,1,2</sub> |  | 0.7<br><sub>-,-,-,1,1</sub> |  | 0.7 | 0.1 | 0.8 | 10.0 |
| Anthony Gill (WAS) | 38% | 13.9<br><sub>-,-,-,-,1</sub> | 4.3<br><sub>-,-,-,-,3</sub> |  | 2.5<br><sub>-,-,-,-,0</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,1</sub> |  | 0.4 | 0.3 | 0.5 | 7.7 |
| Felix Okpara (WAS) | 52% | 11.8<br><sub>-,-,2,-,-</sub> | 3.1<br><sub>-,-,0,-,-</sub> |  | 2.9<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.4 | 0.5 | 6.7 |

</details>


### ORL @ DET
Out: John Collins (DET), Cade Cunningham (DET), Taurean Prince (DET), Paolo Banchero (ORL), Goga Bitadze (ORL), Jonathan Isaac (ORL), Noah Penda (ORL), Franz Wagner (ORL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Isaiah Joe 3PM under 2.5 | ORL @ DET | draftkings | 2.22 | 2.21 | 1.84 | 54.4% | 42.1% | 45.2% | +0.5% | +20.8% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 106.5–113.4 | ORL 31% | 3.21 / 1.45 | DET -6.5 | 219.5 | DET -7.5 covers 48%; o211.5 67% |
| Expected (weighted by chance each plays) | 106.5–113.4 | ORL 31% | 3.23 / 1.45 | DET -6.5 | 219.5 | DET -7.5 covers 48%; o211.5 67% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Elijah Harkless (DET) | Questionable | 55% | 8.1 | 2.6 | 0.9 | 1.6 | 0.1 | 0.4 | 0.1 | 0.6 | 5.2 | small |

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Desmond Bane | 99% | 34.7<br><sub>39,38,29,27,25</sub> | 19.5<br><sub>28,29,19,3,22</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>3,2,3,3,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.2<br><sub>4,6,3,1,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.2<br><sub>4,3,3,0,3</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.5 | 2.0 | 26.4 |
| Tristan da Silva | 99% | 32.6<br><sub>39,35,28,35,27</sub> | 13.3<br><sub>10,17,16,10,11</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>6,3,3,8,2</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>3,0,2,1,1</sub> |  | 2.2<br><sub>2,3,2,2,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.3 | 1.5 | 19.1 |
| Anthony Black | 99% | 32.4<br><sub>34,37,36,30,26</sub> | 13.2<br><sub>19,18,20,5,17</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>3,7,7,5,7</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 4.0<br><sub>3,6,5,6,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>3,1,1,0,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.6 | 0.7 | 2.5 | 21.9 |
| Wendell Carter Jr. | 99% | 32.3<br><sub>35,36,28,28,25</sub> | 11.1<br><sub>10,7,13,6,16</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 8.2<br><sub>3,12,8,6,5</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>2,4,6,1,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0<br><sub>1,1,2,0,3</sub> |  | 0.8 | 0.8 | 1.5 | 21.2 |
| Jalen Suggs | 99% | 32.1<br><sub>35,33,31,32,26</sub> | 14.6<br><sub>15,8,9,10,8</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>7,7,2,3,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>9,3,3,3,13</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>3,1,1,0,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.7 | 0.5 | 3.2 | 24.6 |
| Nikola Vucevic | 98% | 25.4<br><sub>25,28,26,25,28</sub> | 9.3<br><sub>16,7,2,11,13</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 7.5<br><sub>8,12,7,7,9</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>1,4,4,1,4</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>3,1,0,2,3</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.6 | 0.6 | 1.0 | 19.0 |
| Kevin Porter Jr. | 96% | 22.2<br><sub>15,5,24,24,23</sub> | 12.0<br><sub>10,3,27,19,15</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>2,2,8,3,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 3.5<br><sub>3,0,4,4,8</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 0.8<br><sub>0,1,4,0,2</sub> |  | 1.2 | 0.3 | 2.1 | 19.2 |
| Jamal Cain | 88% | 17.1<br><sub>1,11,16,24,25</sub> | 5.9<br><sub>0,5,4,9,16</sub> |  | 3.4<br><sub>1,5,1,5,5</sub> |  | 0.7<br><sub>0,1,0,1,2</sub> |  | 0.6<br><sub>0,1,0,0,2</sub> |  | 0.5 | 0.2 | 0.8 | 9.9 |
| Jevon Carter | 91% | 13.2<br><sub>4,17,11,4,15</sub> | 4.0<br><sub>0,0,0,2,3</sub> |  | 1.3<br><sub>0,1,1,0,1</sub> |  | 1.2<br><sub>2,0,1,0,1</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.6 | 0.2 | 0.4 | 6.4 |
| Jase Richardson | 67% | 11.6<br><sub>-,-,-,4,8</sub> | 4.0<br><sub>-,-,-,0,10</sub> |  | 1.2<br><sub>-,-,-,0,2</sub> |  | 1.3<br><sub>-,-,-,1,3</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.1 | 0.5 | 6.6 |
| Colin Castleton | 67% | 8.6<br><sub>12,-,5,4,7</sub> | 2.7<br><sub>6,-,0,4,4</sub> |  | 2.3<br><sub>6,-,0,0,1</sub> |  | 0.5<br><sub>1,-,0,0,1</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.2 | 0.2 | 0.4 | 5.6 |
| Alex Morales | 71% | 8.2<br><sub>1,-,5,4,6</sub> | 2.1<br><sub>0,-,3,0,0</sub> |  | 1.2<br><sub>0,-,1,0,0</sub> |  | 0.6<br><sub>0,-,0,0,1</sub> |  | 0.1<br><sub>0,-,1,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 3.9 |

</details>

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 32.6<br><sub>36,21,37,29,33</sub> | 15.5<br><sub>21,10,9,9,15</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>5,4,4,0,4</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 5.3<br><sub>6,4,13,5,7</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>5,2,0,1,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.1 | 0.2 | 1.9 | 24.1 |
| Duncan Robinson | 99% | 30.4<br><sub>33,22,31,31,26</sub> | 14.5<br><sub>22,8,16,12,11</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>5,1,2,4,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>2,5,2,2,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.6<br><sub>5,2,4,4,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.3 | 1.0 | 19.5 |
| Isaiah Joe | 99% | 29.8<br><sub>30,24,32,32,31</sub> | 14.9<br><sub>14,17,28,13,20</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>0,1,0,5,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>8,2,3,3,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>4,2,7,1,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.4 | 0.2 | 1.2 | 20.5 |
| Ausar Thompson | 99% | 29.5<br><sub>31,23,24,37,23</sub> | 11.8<br><sub>12,7,12,10,10</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 7.5<br><sub>5,8,3,15,6</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 5.4<br><sub>13,2,5,9,5</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 0.1<br><sub>0,1,0,0,0</sub> |  | 1.8 | 1.2 | 1.8 | 24.7 |
| Kevin Huerter | 99% | 27.0<br><sub>25,25,29,32,24</sub> | 11.2<br><sub>8,12,7,19,12</sub> | 8.5 · –<br><sub>o 56% · u 44%</sub> | 3.0<br><sub>3,5,1,6,0</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 3.2<br><sub>2,7,3,4,2</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.4<br><sub>0,2,1,4,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.5 | 1.3 | 17.4 |
| Paul Reed | 96% | 22.6<br><sub>21,16,21,26,22</sub> | 10.6<br><sub>12,10,8,15,2</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 6.3<br><sub>8,7,5,11,5</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>2,0,3,1,2</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 1.3 | 1.2 | 1.2 | 18.8 |
| Ronald Holland II | 99% | 19.5<br><sub>12,15,23,17,24</sub> | 9.0<br><sub>9,7,16,15,11</sub> |  | 3.8<br><sub>2,1,8,2,6</sub> |  | 1.4<br><sub>1,0,1,0,0</sub> |  | 0.7<br><sub>1,0,1,0,1</sub> |  | 0.9 | 0.5 | 1.0 | 14.2 |
| Jalen Duren | 76% | 19.3<br><sub>-,-,-,-,16</sub> | 11.0<br><sub>-,-,-,-,12</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>-,-,-,-,11</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>-,-,-,-,1</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.8 | 1.5 | 19.6 |
| Ebuka Okorie | 91% | 12.9<br><sub>12,20,13,18,17</sub> | 6.8<br><sub>6,14,8,5,12</sub> |  | 0.9<br><sub>0,4,0,2,0</sub> |  | 1.5<br><sub>1,1,0,4,5</sub> |  | 0.5<br><sub>0,0,0,1,2</sub> |  | 0.5 | 0.1 | 0.7 | 9.2 |
| Tolu Smith | 72% | 12.7<br><sub>-,11,24,-,10</sub> | 4.1<br><sub>-,2,8,-,1</sub> |  | 4.1<br><sub>-,3,9,-,1</sub> |  | 0.8<br><sub>-,1,0,-,2</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.6 | 0.6 | 9.0 |
| Javonte Green | 99% | 11.4<br><sub>9,21,7,5,7</sub> | 4.3<br><sub>6,0,3,2,6</sub> |  | 1.6<br><sub>0,1,0,0,0</sub> |  | 0.4<br><sub>1,0,0,1,0</sub> |  | 0.5<br><sub>2,0,0,0,2</sub> |  | 0.6 | 0.2 | 0.3 | 6.3 |
| Chaz Lanier | 64% | 7.4<br><sub>-,8,-,5,6</sub> | 2.8<br><sub>-,0,-,0,3</sub> |  | 0.5<br><sub>-,0,-,1,1</sub> |  | 0.4<br><sub>-,0,-,0,0</sub> |  | 0.3<br><sub>-,0,-,0,1</sub> |  | 0.2 | 0.0 | 0.1 | 3.7 |
| Isaac Jones | 43% | 5.9<br><sub>-,-,-,9,-</sub> | 1.9<br><sub>-,-,-,4,-</sub> |  | 1.6<br><sub>-,-,-,2,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.3 | 3.9 |

</details>


### LAC @ TOR
Out: Scottie Barnes (TOR), Trayce Jackson-Davis (TOR), Kawhi Leonard (TOR), Bradley Beal (LAC)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 106.6–110.5 | LAC 39% | 2.56 / 1.64 | TOR -4.5 | 216.5 | TOR -8.5 covers 37%; o218.5 47% |
| Expected (weighted by chance each plays) | 106.1–113.0 | LAC 32% | 3.17 / 1.46 | TOR -7.5 | 219.5 | TOR -8.5 covers 47%; o218.5 51% |
| if Immanuel Quickley plays | 105.3–113.5 | LAC 28% | 3.56 / 1.39 | TOR -8.5 | 218.5 | TOR -8.5 covers 49%; o218.5 50% |
| if Jakob Poeltl plays | 105.2–112.9 | LAC 29% | 3.43 / 1.41 | TOR -7.5 | 217.5 | TOR -8.5 covers 48%; o218.5 49% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Immanuel Quickley (TOR) | Questionable | 55% | 33.1 | 20.9 | 4.0 | 7.6 | 2.6 | 1.2 | 0.1 | 2.1 | 32.4 | full tables below |
| Jakob Poeltl (TOR) | Questionable | 55% | 28.5 | 14.3 | 8.4 | 2.4 | 0.0 | 1.0 | 1.0 | 1.7 | 25.1 | full tables below |
| Kevin McCullar Jr. (TOR) | Day-To-Day | 70% | 11.8 | 4.0 | 2.1 | 1.4 | 0.3 | 0.6 | 0.1 | 0.6 | 7.6 | small |
| Baba Miller (LAC) | Day-To-Day | 70% | 17.1 | 7.0 | 3.1 | 1.5 | 0.4 | 0.6 | 0.5 | 1.3 | 11.6 | small |

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram | 99% | 31.3<br><sub>36,29,-,35,24</sub> | 16.6<br><sub>11,19,-,18,10</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>3,1,-,4,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 3.4<br><sub>6,0,-,6,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.3<br><sub>1,2,-,0,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.6 | 2.8 | 24.4 |
| Darius Garland | 99% | 30.0<br><sub>8,-,-,-,28</sub> | 17.1<br><sub>2,-,-,-,23</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>0,-,-,-,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 6.1<br><sub>2,-,-,-,4</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>0,-,-,-,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.2 | 3.4 | 25.5 |
| Aaron Gordon | 99% | 27.2<br><sub>32,22,30,29,21</sub> | 11.0<br><sub>19,10,13,21,7</sub> | 13.5 · –<br><sub>o 42% · u 58%</sub> | 5.2<br><sub>4,6,7,10,6</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>5,3,7,1,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.9<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.6 | 0.4 | 1.4 | 18.8 |
| Max Strus | 99% | 26.9<br><sub>37,20,33,31,23</sub> | 9.0<br><sub>18,5,11,14,12</sub> |  | 4.4<br><sub>12,3,9,5,3</sub> |  | 2.4<br><sub>4,2,4,4,1</sub> |  | 1.6<br><sub>4,0,1,4,3</sub> |  | 0.7 | 0.1 | 1.4 | 15.7 |
| Kobe Sanders | 98% | 24.1<br><sub>26,18,29,27,28</sub> | 7.9<br><sub>16,4,15,6,3</sub> |  | 2.4<br><sub>4,2,1,2,2</sub> |  | 1.5<br><sub>0,2,1,1,2</sub> |  | 1.1<br><sub>4,1,5,2,1</sub> |  | 0.8 | 0.2 | 1.2 | 11.8 |
| Brook Lopez | 99% | 23.7<br><sub>22,22,35,23,18</sub> | 10.6<br><sub>18,14,21,3,9</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>7,2,9,7,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>3,0,2,2,0</sub> |  | 1.5<br><sub>5,1,6,0,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.5 | 1.3 | 1.1 | 16.4 |
| Keaton Wagler | 99% | 22.8<br><sub>-,17,24,29,21</sub> | 11.2<br><sub>-,7,19,21,15</sub> |  | 3.1<br><sub>-,4,5,3,1</sub> |  | 2.3<br><sub>-,1,5,1,6</sub> |  | 1.2<br><sub>-,0,4,4,1</sub> |  | 0.7 | 0.1 | 1.7 | 16.6 |
| Gradey Dick | 88% | 18.2<br><sub>13,20,21,15,24</sub> | 6.8<br><sub>5,7,14,3,8</sub> |  | 3.0<br><sub>3,6,4,0,2</sub> |  | 1.1<br><sub>3,2,0,1,2</sub> |  | 0.7<br><sub>1,0,2,1,2</sub> |  | 0.7 | 0.1 | 1.0 | 10.8 |
| Yanic Konan Niederhauser | 96% | 16.9<br><sub>15,14,13,17,20</sub> | 7.3<br><sub>8,7,9,6,21</sub> |  | 5.0<br><sub>5,5,2,7,9</sub> |  | 0.6<br><sub>0,2,0,0,1</sub> |  | 0.2<br><sub>0,0,0,0,1</sub> |  | 0.4 | 1.0 | 1.3 | 12.9 |
| Jalen Pickett | 76% | 13.4<br><sub>17,25,21,15,12</sub> | 4.5<br><sub>6,7,6,7,8</sub> |  | 1.5<br><sub>0,3,3,3,0</sub> |  | 2.3<br><sub>5,7,3,6,3</sub> |  | 0.5<br><sub>0,2,0,1,2</sub> |  | 0.4 | 0.1 | 0.7 | 8.3 |
| Cam Christie | 67% | 12.7<br><sub>6,9,30,-,10</sub> | 4.3<br><sub>0,2,7,-,3</sub> |  | 1.6<br><sub>0,1,2,-,0</sub> |  | 0.9<br><sub>1,1,3,-,1</sub> |  | 0.4<br><sub>0,0,1,-,0</sub> |  | 0.5 | 0.1 | 0.7 | 6.8 |
| Isaiah Jackson | 84% | 12.6<br><sub>-,-,-,-,10</sub> | 5.0<br><sub>-,-,-,-,4</sub> |  | 3.6<br><sub>-,-,-,-,3</sub> |  | 0.9<br><sub>-,-,-,-,1</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.7 | 0.8 | 0.8 | 9.6 |
| Zeke Nnaji | 36% | 7.9<br><sub>-,7,-,-,-</sub> | 3.0<br><sub>-,2,-,-,-</sub> |  | 1.7<br><sub>-,3,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.4 | 0.4 | 5.1 |
| Nick Martinelli | 64% | 7.9<br><sub>-,7,5,-,-</sub> | 3.5<br><sub>-,6,2,-,-</sub> |  | 2.1<br><sub>-,2,1,-,-</sub> |  | 0.5<br><sub>-,0,0,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 6.1 |

</details>

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett | 99% | 36.7<br><sub>33,29,38,36,36</sub> | 26.7<br><sub>9,19,28,27,35</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 6.8<br><sub>5,3,9,4,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 6.0<br><sub>3,3,5,5,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>1,2,1,1,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.3 | 3.3 | 39.5 |
| Ja'Kobe Walter | 99% | 35.0<br><sub>31,21,37,21,37</sub> | 15.2<br><sub>5,5,5,9,9</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>5,0,1,1,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>2,0,3,0,1</sub> |  | 2.5<br><sub>1,1,1,3,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.5 | 0.3 | 1.4 | 21.9 |
| Collin Murray-Boyles | 91% | 32.9<br><sub>35,25,27,30,31</sub> | 17.7<br><sub>22,14,12,14,16</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 8.2<br><sub>11,6,9,13,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.7<br><sub>4,4,2,2,5</sub> | 3.5<br><sub>o 42% · u 57%</sub> | 0.6<br><sub>1,1,1,0,1</sub> |  | 1.9 | 1.5 | 2.4 | 29.6 |
| Jamal Shead | 99% | 31.2<br><sub>33,23,17,25,34</sub> | 12.5<br><sub>8,14,0,2,17</sub> |  | 2.7<br><sub>5,2,2,3,5</sub> |  | 8.1<br><sub>4,4,4,5,10</sub> |  | 1.3<br><sub>0,1,0,0,1</sub> |  | 1.2 | 0.3 | 2.4 | 23.3 |
| Allen Graves | 99% | 28.9<br><sub>24,29,29,18,25</sub> | 9.0<br><sub>2,3,9,2,5</sub> |  | 5.9<br><sub>4,8,7,5,2</sub> |  | 1.3<br><sub>0,1,0,0,1</sub> |  | 0.9<br><sub>0,0,1,0,1</sub> |  | 1.0 | 0.4 | 0.9 | 16.2 |
| Jamison Battle | 71% | 25.4<br><sub>24,-,-,22,14</sub> | 11.9<br><sub>11,-,-,5,8</sub> |  | 4.6<br><sub>3,-,-,5,5</sub> |  | 1.1<br><sub>0,-,-,0,1</sub> |  | 2.1<br><sub>3,-,-,1,2</sub> |  | 0.6 | 0.1 | 0.8 | 17.6 |
| Alijah Martin | 98% | 19.7<br><sub>16,22,15,17,10</sub> | 7.1<br><sub>3,11,0,6,0</sub> |  | 3.0<br><sub>4,3,1,2,1</sub> |  | 1.4<br><sub>0,1,1,1,0</sub> |  | 0.8<br><sub>1,2,0,2,0</sub> |  | 0.7 | 0.2 | 1.0 | 11.4 |
| Tyreke Key | 38% | 16.1<br><sub>-,18,-,-,-</sub> | 4.5<br><sub>-,3,-,-,-</sub> |  | 1.9<br><sub>-,2,-,-,-</sub> |  | 1.3<br><sub>-,1,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.9 | 0.2 | 0.9 | 7.8 |
| Nate Bittle | 88% | 13.8<br><sub>4,25,7,5,8</sub> | 5.3<br><sub>2,20,4,0,0</sub> |  | 2.8<br><sub>3,2,2,1,3</sub> |  | 0.7<br><sub>0,1,0,0,0</sub> |  | 0.6<br><sub>0,6,0,0,0</sub> |  | 0.4 | 0.8 | 0.7 | 8.8 |
| Jaden Bradley | 63% | 13.7<br><sub>-,-,-,3,14</sub> | 4.3<br><sub>-,-,-,0,4</sub> |  | 1.8<br><sub>-,-,-,0,3</sub> |  | 1.8<br><sub>-,-,-,0,2</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.2 | 0.9 | 7.8 |
| Malachi Smith | 67% | 13.1<br><sub>4,15,11,3,-</sub> | 4.3<br><sub>0,3,4,0,-</sub> |  | 1.8<br><sub>0,2,0,0,-</sub> |  | 1.7<br><sub>0,4,1,0,-</sub> |  | 0.4<br><sub>0,1,0,0,-</sub> |  | 0.5 | 0.1 | 0.4 | 7.9 |
| Kyle Anderson | 52% | 12.5<br><sub>-,12,-,3,-</sub> | 3.7<br><sub>-,0,-,0,-</sub> |  | 2.4<br><sub>-,1,-,0,-</sub> |  | 2.1<br><sub>-,2,-,0,-</sub> |  | 0.0<br><sub>-,0,-,0,-</sub> |  | 0.6 | 0.4 | 0.6 | 8.2 |

</details>

<details><summary>if Jakob Poeltl plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram (LAC) | 99% | 31.4<br><sub>36,29,-,35,24</sub> | 16.6<br><sub>11,19,-,18,10</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>3,1,-,4,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 3.4<br><sub>6,0,-,6,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.3<br><sub>1,2,-,0,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.6 | 2.8 | 24.3 |
| Darius Garland (LAC) | 99% | 30.0<br><sub>8,-,-,-,28</sub> | 16.9<br><sub>2,-,-,-,23</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>0,-,-,-,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 6.1<br><sub>2,-,-,-,4</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>0,-,-,-,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.2 | 3.4 | 25.3 |
| Aaron Gordon (LAC) | 99% | 27.0<br><sub>32,22,30,29,21</sub> | 10.9<br><sub>19,10,13,21,7</sub> | 13.5 · –<br><sub>o 42% · u 58%</sub> | 5.2<br><sub>4,6,7,10,6</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>5,3,7,1,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.9<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.6 | 0.4 | 1.5 | 18.6 |
| Max Strus (LAC) | 99% | 26.9<br><sub>37,20,33,31,23</sub> | 8.9<br><sub>18,5,11,14,12</sub> |  | 4.4<br><sub>12,3,9,5,3</sub> |  | 2.4<br><sub>4,2,4,4,1</sub> |  | 1.6<br><sub>4,0,1,4,3</sub> |  | 0.7 | 0.1 | 1.4 | 15.7 |
| Kobe Sanders (LAC) | 98% | 24.2<br><sub>26,18,29,27,28</sub> | 7.9<br><sub>16,4,15,6,3</sub> |  | 2.3<br><sub>4,2,1,2,2</sub> |  | 1.6<br><sub>0,2,1,1,2</sub> |  | 1.1<br><sub>4,1,5,2,1</sub> |  | 0.8 | 0.2 | 1.2 | 11.8 |
| Brook Lopez (LAC) | 99% | 23.8<br><sub>22,22,35,23,18</sub> | 10.6<br><sub>18,14,21,3,9</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>7,2,9,7,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>3,0,2,2,0</sub> |  | 1.5<br><sub>5,1,6,0,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.5 | 1.3 | 1.1 | 16.4 |
| Keaton Wagler (LAC) | 99% | 22.8<br><sub>-,17,24,29,21</sub> | 11.1<br><sub>-,7,19,21,15</sub> |  | 3.1<br><sub>-,4,5,3,1</sub> |  | 2.3<br><sub>-,1,5,1,6</sub> |  | 1.3<br><sub>-,0,4,4,1</sub> |  | 0.7 | 0.1 | 1.7 | 16.5 |
| Gradey Dick (LAC) | 88% | 18.1<br><sub>13,20,21,15,24</sub> | 6.7<br><sub>5,7,14,3,8</sub> |  | 3.0<br><sub>3,6,4,0,2</sub> |  | 1.1<br><sub>3,2,0,1,2</sub> |  | 0.7<br><sub>1,0,2,1,2</sub> |  | 0.6 | 0.1 | 1.0 | 10.8 |
| Yanic Konan Niederhauser (LAC) | 96% | 16.9<br><sub>15,14,13,17,20</sub> | 7.2<br><sub>8,7,9,6,21</sub> |  | 5.0<br><sub>5,5,2,7,9</sub> |  | 0.6<br><sub>0,2,0,0,1</sub> |  | 0.2<br><sub>0,0,0,0,1</sub> |  | 0.4 | 0.9 | 1.3 | 12.8 |
| Jalen Pickett (LAC) | 76% | 13.3<br><sub>17,25,21,15,12</sub> | 4.5<br><sub>6,7,6,7,8</sub> |  | 1.5<br><sub>0,3,3,3,0</sub> |  | 2.2<br><sub>5,7,3,6,3</sub> |  | 0.5<br><sub>0,2,0,1,2</sub> |  | 0.4 | 0.1 | 0.7 | 8.2 |
| Isaiah Jackson (LAC) | 84% | 12.7<br><sub>-,-,-,-,10</sub> | 5.0<br><sub>-,-,-,-,4</sub> |  | 3.6<br><sub>-,-,-,-,3</sub> |  | 0.9<br><sub>-,-,-,-,1</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.7 | 0.7 | 0.8 | 9.6 |
| Cam Christie (LAC) | 67% | 12.6<br><sub>6,9,30,-,10</sub> | 4.2<br><sub>0,2,7,-,3</sub> |  | 1.6<br><sub>0,1,2,-,0</sub> |  | 0.9<br><sub>1,1,3,-,1</sub> |  | 0.4<br><sub>0,0,1,-,0</sub> |  | 0.5 | 0.1 | 0.7 | 6.7 |
| Nick Martinelli (LAC) | 64% | 7.9<br><sub>-,7,5,-,-</sub> | 3.5<br><sub>-,6,2,-,-</sub> |  | 2.0<br><sub>-,2,1,-,-</sub> |  | 0.5<br><sub>-,0,0,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 6.0 |
| Zeke Nnaji (LAC) | 36% | 7.9<br><sub>-,7,-,-,-</sub> | 3.0<br><sub>-,2,-,-,-</sub> |  | 1.7<br><sub>-,3,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.4 | 0.4 | 5.1 |
| RJ Barrett (TOR) | 99% | 36.1<br><sub>33,29,38,36,36</sub> | 26.1<br><sub>9,19,28,27,35</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 6.6<br><sub>5,3,9,4,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 5.7<br><sub>3,3,5,5,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>1,2,1,1,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.3 | 3.2 | 38.4 |
| Ja'Kobe Walter (TOR) | 99% | 33.3<br><sub>31,21,37,21,37</sub> | 13.3<br><sub>5,5,5,9,9</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>5,0,1,1,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.5<br><sub>2,0,3,0,1</sub> |  | 2.2<br><sub>1,1,1,3,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.4 | 0.2 | 1.2 | 19.6 |
| Collin Murray-Boyles (TOR) | 91% | 30.8<br><sub>35,25,27,30,31</sub> | 16.2<br><sub>22,14,12,14,16</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 7.6<br><sub>11,6,9,13,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>4,4,2,2,5</sub> | 3.5<br><sub>o 42% · u 57%</sub> | 0.6<br><sub>1,1,1,0,1</sub> |  | 1.8 | 1.4 | 2.2 | 27.4 |
| Jamal Shead (TOR) | 99% | 29.9<br><sub>33,23,17,25,34</sub> | 11.3<br><sub>8,14,0,2,17</sub> |  | 2.5<br><sub>5,2,2,3,5</sub> |  | 7.6<br><sub>4,4,4,5,10</sub> |  | 1.2<br><sub>0,1,0,0,1</sub> |  | 1.1 | 0.3 | 2.2 | 21.4 |
| Jakob Poeltl (TOR) | 100% | 28.5<br><sub>-,-,24,29,31</sub> | 14.3<br><sub>-,-,5,20,19</sub> | 11.5 · – | 8.4<br><sub>-,-,9,9,9</sub> | 7.5 | 2.4<br><sub>-,-,0,4,2</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 1.0 | 1.0 | 1.7 | 25.1 |
| Allen Graves (TOR) | 99% | 26.7<br><sub>24,29,29,18,25</sub> | 7.8<br><sub>2,3,9,2,5</sub> |  | 5.4<br><sub>4,8,7,5,2</sub> |  | 1.2<br><sub>0,1,0,0,1</sub> |  | 0.8<br><sub>0,0,1,0,1</sub> |  | 0.9 | 0.4 | 0.8 | 14.4 |
| Jamison Battle (TOR) | 71% | 22.7<br><sub>24,-,-,22,14</sub> | 10.4<br><sub>11,-,-,5,8</sub> |  | 4.0<br><sub>3,-,-,5,5</sub> |  | 0.9<br><sub>0,-,-,0,1</sub> |  | 1.7<br><sub>3,-,-,1,2</sub> |  | 0.5 | 0.1 | 0.7 | 15.4 |
| Alijah Martin (TOR) | 98% | 16.0<br><sub>16,22,15,17,10</sub> | 5.6<br><sub>3,11,0,6,0</sub> |  | 2.3<br><sub>4,3,1,2,1</sub> |  | 1.1<br><sub>0,1,1,1,0</sub> |  | 0.6<br><sub>1,2,0,2,0</sub> |  | 0.6 | 0.1 | 0.9 | 9.0 |
| Tyreke Key (TOR) | 38% | 13.4<br><sub>-,18,-,-,-</sub> | 3.5<br><sub>-,3,-,-,-</sub> |  | 1.5<br><sub>-,2,-,-,-</sub> |  | 1.0<br><sub>-,1,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.8 | 0.2 | 0.8 | 6.0 |
| Jaden Bradley (TOR) | 63% | 12.6<br><sub>-,-,-,3,14</sub> | 4.1<br><sub>-,-,-,0,4</sub> |  | 1.6<br><sub>-,-,-,0,3</sub> |  | 1.7<br><sub>-,-,-,0,2</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.2 | 1.0 | 7.4 |
| Malachi Smith (TOR) | 67% | 10.3<br><sub>4,15,11,3,-</sub> | 3.4<br><sub>0,3,4,0,-</sub> |  | 1.4<br><sub>0,2,0,0,-</sub> |  | 1.4<br><sub>0,4,1,0,-</sub> |  | 0.3<br><sub>0,1,0,0,-</sub> |  | 0.4 | 0.1 | 0.4 | 6.2 |
| Nate Bittle (TOR) | 88% | 10.1<br><sub>4,25,7,5,8</sub> | 4.2<br><sub>2,20,4,0,0</sub> |  | 2.0<br><sub>3,2,2,1,3</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.5<br><sub>0,6,0,0,0</sub> |  | 0.3 | 0.6 | 0.5 | 6.8 |
| Kyle Anderson (TOR) | 52% | 9.4<br><sub>-,12,-,3,-</sub> | 2.9<br><sub>-,0,-,0,-</sub> |  | 1.8<br><sub>-,1,-,0,-</sub> |  | 1.7<br><sub>-,2,-,0,-</sub> |  | 0.0<br><sub>-,0,-,0,-</sub> |  | 0.4 | 0.3 | 0.5 | 6.3 |

</details>

<details><summary>if Immanuel Quickley plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram (LAC) | 99% | 31.4<br><sub>36,29,-,35,24</sub> | 16.5<br><sub>11,19,-,18,10</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>3,1,-,4,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 3.4<br><sub>6,0,-,6,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.3<br><sub>1,2,-,0,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.6 | 2.8 | 24.3 |
| Darius Garland (LAC) | 99% | 30.0<br><sub>8,-,-,-,28</sub> | 16.9<br><sub>2,-,-,-,23</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>0,-,-,-,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 6.1<br><sub>2,-,-,-,4</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>0,-,-,-,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.2 | 3.4 | 25.3 |
| Aaron Gordon (LAC) | 99% | 27.1<br><sub>32,22,30,29,21</sub> | 10.9<br><sub>19,10,13,21,7</sub> | 13.5 · –<br><sub>o 42% · u 58%</sub> | 5.2<br><sub>4,6,7,10,6</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>5,3,7,1,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.9<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.6 | 0.4 | 1.4 | 18.6 |
| Max Strus (LAC) | 99% | 26.8<br><sub>37,20,33,31,23</sub> | 8.9<br><sub>18,5,11,14,12</sub> |  | 4.4<br><sub>12,3,9,5,3</sub> |  | 2.4<br><sub>4,2,4,4,1</sub> |  | 1.6<br><sub>4,0,1,4,3</sub> |  | 0.7 | 0.1 | 1.4 | 15.7 |
| Kobe Sanders (LAC) | 98% | 24.1<br><sub>26,18,29,27,28</sub> | 7.8<br><sub>16,4,15,6,3</sub> |  | 2.3<br><sub>4,2,1,2,2</sub> |  | 1.5<br><sub>0,2,1,1,2</sub> |  | 1.1<br><sub>4,1,5,2,1</sub> |  | 0.8 | 0.2 | 1.2 | 11.7 |
| Brook Lopez (LAC) | 99% | 23.8<br><sub>22,22,35,23,18</sub> | 10.6<br><sub>18,14,21,3,9</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>7,2,9,7,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>3,0,2,2,0</sub> |  | 1.5<br><sub>5,1,6,0,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.6 | 1.3 | 1.1 | 16.4 |
| Keaton Wagler (LAC) | 99% | 22.8<br><sub>-,17,24,29,21</sub> | 11.0<br><sub>-,7,19,21,15</sub> |  | 3.1<br><sub>-,4,5,3,1</sub> |  | 2.3<br><sub>-,1,5,1,6</sub> |  | 1.3<br><sub>-,0,4,4,1</sub> |  | 0.7 | 0.1 | 1.7 | 16.4 |
| Gradey Dick (LAC) | 88% | 18.1<br><sub>13,20,21,15,24</sub> | 6.8<br><sub>5,7,14,3,8</sub> |  | 3.0<br><sub>3,6,4,0,2</sub> |  | 1.1<br><sub>3,2,0,1,2</sub> |  | 0.7<br><sub>1,0,2,1,2</sub> |  | 0.6 | 0.1 | 1.0 | 10.8 |
| Yanic Konan Niederhauser (LAC) | 96% | 16.9<br><sub>15,14,13,17,20</sub> | 7.2<br><sub>8,7,9,6,21</sub> |  | 5.0<br><sub>5,5,2,7,9</sub> |  | 0.6<br><sub>0,2,0,0,1</sub> |  | 0.2<br><sub>0,0,0,0,1</sub> |  | 0.4 | 0.9 | 1.3 | 12.9 |
| Jalen Pickett (LAC) | 76% | 13.2<br><sub>17,25,21,15,12</sub> | 4.4<br><sub>6,7,6,7,8</sub> |  | 1.5<br><sub>0,3,3,3,0</sub> |  | 2.2<br><sub>5,7,3,6,3</sub> |  | 0.5<br><sub>0,2,0,1,2</sub> |  | 0.4 | 0.1 | 0.7 | 8.2 |
| Isaiah Jackson (LAC) | 84% | 12.6<br><sub>-,-,-,-,10</sub> | 5.0<br><sub>-,-,-,-,4</sub> |  | 3.7<br><sub>-,-,-,-,3</sub> |  | 0.9<br><sub>-,-,-,-,1</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.7 | 0.7 | 0.8 | 9.6 |
| Cam Christie (LAC) | 67% | 12.5<br><sub>6,9,30,-,10</sub> | 4.2<br><sub>0,2,7,-,3</sub> |  | 1.6<br><sub>0,1,2,-,0</sub> |  | 0.9<br><sub>1,1,3,-,1</sub> |  | 0.4<br><sub>0,0,1,-,0</sub> |  | 0.5 | 0.1 | 0.7 | 6.7 |
| Nick Martinelli (LAC) | 64% | 7.9<br><sub>-,7,5,-,-</sub> | 3.5<br><sub>-,6,2,-,-</sub> |  | 2.1<br><sub>-,2,1,-,-</sub> |  | 0.5<br><sub>-,0,0,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 6.1 |
| Zeke Nnaji (LAC) | 36% | 7.9<br><sub>-,7,-,-,-</sub> | 2.9<br><sub>-,2,-,-,-</sub> |  | 1.7<br><sub>-,3,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.4 | 0.4 | 5.0 |
| RJ Barrett (TOR) | 99% | 35.5<br><sub>33,29,38,36,36</sub> | 25.1<br><sub>9,19,28,27,35</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 6.5<br><sub>5,3,9,4,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 5.0<br><sub>3,3,5,5,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>1,2,1,1,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.3 | 2.8 | 36.7 |
| Immanuel Quickley (TOR) | 100% | 33.1<br><sub>35,21,35,30,-</sub> | 20.9<br><sub>40,12,17,23,-</sub> | 17.5 · – | 4.0<br><sub>3,4,5,4,-</sub> | 3.5 | 7.6<br><sub>6,4,6,10,-</sub> | 7.5 | 2.6<br><sub>4,2,0,3,-</sub> | 2.5 | 1.2 | 0.1 | 2.1 | 32.4 |
| Ja'Kobe Walter (TOR) | 99% | 32.4<br><sub>31,21,37,21,37</sub> | 12.6<br><sub>5,5,5,9,9</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>5,0,1,1,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>2,0,3,0,1</sub> |  | 2.1<br><sub>1,1,1,3,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.4 | 0.2 | 1.0 | 18.5 |
| Collin Murray-Boyles (TOR) | 91% | 30.1<br><sub>35,25,27,30,31</sub> | 15.1<br><sub>22,14,12,14,16</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 7.6<br><sub>11,6,9,13,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>4,4,2,2,5</sub> | 3.5<br><sub>o 42% · u 57%</sub> | 0.6<br><sub>1,1,1,0,1</sub> |  | 1.8 | 1.4 | 1.9 | 25.9 |
| Jamal Shead (TOR) | 99% | 27.9<br><sub>33,23,17,25,34</sub> | 9.9<br><sub>8,14,0,2,17</sub> |  | 2.4<br><sub>5,2,2,3,5</sub> |  | 6.6<br><sub>4,4,4,5,10</sub> |  | 1.0<br><sub>0,1,0,0,1</sub> |  | 1.1 | 0.2 | 1.9 | 19.0 |
| Allen Graves (TOR) | 99% | 26.2<br><sub>24,29,29,18,25</sub> | 7.6<br><sub>2,3,9,2,5</sub> |  | 5.4<br><sub>4,8,7,5,2</sub> |  | 1.1<br><sub>0,1,0,0,1</sub> |  | 0.8<br><sub>0,0,1,0,1</sub> |  | 0.9 | 0.4 | 0.7 | 14.1 |
| Jamison Battle (TOR) | 71% | 21.9<br><sub>24,-,-,22,14</sub> | 9.8<br><sub>11,-,-,5,8</sub> |  | 4.0<br><sub>3,-,-,5,5</sub> |  | 0.9<br><sub>0,-,-,0,1</sub> |  | 1.7<br><sub>3,-,-,1,2</sub> |  | 0.5 | 0.1 | 0.6 | 14.6 |
| Alijah Martin (TOR) | 98% | 14.2<br><sub>16,22,15,17,10</sub> | 4.8<br><sub>3,11,0,6,0</sub> |  | 2.1<br><sub>4,3,1,2,1</sub> |  | 0.9<br><sub>0,1,1,1,0</sub> |  | 0.5<br><sub>1,2,0,2,0</sub> |  | 0.5 | 0.1 | 0.7 | 7.9 |
| Tyreke Key (TOR) | 38% | 12.7<br><sub>-,18,-,-,-</sub> | 3.5<br><sub>-,3,-,-,-</sub> |  | 1.5<br><sub>-,2,-,-,-</sub> |  | 0.9<br><sub>-,1,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.8 | 0.2 | 0.7 | 5.9 |
| Nate Bittle (TOR) | 88% | 10.2<br><sub>4,25,7,5,8</sub> | 4.1<br><sub>2,20,4,0,0</sub> |  | 2.1<br><sub>3,2,2,1,3</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.4<br><sub>0,6,0,0,0</sub> |  | 0.3 | 0.6 | 0.5 | 6.7 |
| Jaden Bradley (TOR) | 63% | 10.1<br><sub>-,-,-,3,14</sub> | 3.2<br><sub>-,-,-,0,4</sub> |  | 1.3<br><sub>-,-,-,0,3</sub> |  | 1.3<br><sub>-,-,-,0,2</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.1 | 0.7 | 5.8 |
| Malachi Smith (TOR) | 67% | 9.5<br><sub>4,15,11,3,-</sub> | 3.1<br><sub>0,3,4,0,-</sub> |  | 1.3<br><sub>0,2,0,0,-</sub> |  | 1.1<br><sub>0,4,1,0,-</sub> |  | 0.2<br><sub>0,1,0,0,-</sub> |  | 0.4 | 0.1 | 0.3 | 5.5 |
| Kyle Anderson (TOR) | 52% | 8.7<br><sub>-,12,-,3,-</sub> | 2.6<br><sub>-,0,-,0,-</sub> |  | 1.6<br><sub>-,1,-,0,-</sub> |  | 1.5<br><sub>-,2,-,0,-</sub> |  | 0.0<br><sub>-,0,-,0,-</sub> |  | 0.4 | 0.3 | 0.4 | 5.8 |

</details>


### PHI @ MIL
Out: Jaime Jaquez Jr. (MIL), Kyle Kuzma (MIL), Myles Turner (MIL), Ariel Hukporti (PHI)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Joel Embiid AST over 3.5 (4+) | PHI @ MIL | draftkings | 1.91 | 1.88 | 1.56 | 64.2% | 49.3% | 53.1% | +1.4% | +22.6% | 0.4% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 115.5–104.8 | PHI 78% | 1.29 / 4.50 | MIL +10.5 | 220.5 | MIL +11.5 covers 52%; o228.5 33% |
| Expected (weighted by chance each plays) | 116.1–106.2 | PHI 76% | 1.31 / 4.18 | MIL +9.5 | 221.5 | MIL +11.5 covers 55%; o228.5 36% |
| if Ryan Rollins plays | 115.4–106.9 | PHI 73% | 1.37 / 3.69 | MIL +8.5 | 222.5 | MIL +11.5 covers 59%; o228.5 37% |
| if Kentavious Caldwell-Pope plays | 116.0–105.5 | PHI 77% | 1.29 / 4.40 | MIL +10.5 | 221.5 | MIL +11.5 covers 53%; o228.5 35% |
| if VJ Edgecombe plays | 117.0–104.7 | PHI 81% | 1.24 / 5.20 | MIL +12.5 | 221.5 | MIL +11.5 covers 48%; o228.5 36% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ryan Rollins (MIL) | Day-To-Day | 70% | 27.7 | 14.9 | 4.3 | 5.0 | 2.0 | 1.2 | 0.4 | 2.7 | 24.2 | full tables below |
| Kentavious Caldwell-Pope (PHI) | Questionable | 55% | 21.3 | 5.2 | 2.1 | 1.3 | 0.8 | 1.0 | 0.2 | 0.5 | 8.7 | full tables below |
| VJ Edgecombe (PHI) | Questionable | 55% | 31.8 | 12.6 | 5.0 | 4.4 | 1.6 | 1.6 | 0.5 | 1.3 | 22.0 | full tables below |

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 98% | 36.4<br><sub>31,37,39,23,38</sub> | 24.6<br><sub>17,29,39,18,34</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>6,4,5,2,5</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 6.0<br><sub>2,4,8,9,8</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.8<br><sub>0,2,7,3,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.5 | 0.6 | 1.9 | 34.4 |
| LeBron James | 99% | 33.8<br><sub>-,32,-,23,-</sub> | 18.6<br><sub>-,24,-,16,-</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 7.0<br><sub>-,12,-,10,-</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 7.0<br><sub>-,6,-,11,-</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>-,2,-,3,-</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.5 | 2.4 | 32.6 |
| Joel Embiid | 99% | 33.1<br><sub>-,-,31,28,-</sub> | 23.1<br><sub>-,-,16,18,-</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 9.3<br><sub>-,-,10,11,-</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>-,-,4,1,-</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 0.8<br><sub>-,-,1,0,-</sub> |  | 1.0 | 1.1 | 2.6 | 37.3 |
| Jaylen Brown | 99% | 33.1<br><sub>31,26,31,-,37</sub> | 21.7<br><sub>20,12,12,-,36</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>5,3,8,-,6</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>6,3,1,-,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>2,0,0,-,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.4 | 2.4 | 31.2 |
| Dean Wade | 96% | 23.4<br><sub>23,22,21,15,26</sub> | 3.8<br><sub>6,5,5,6,3</sub> |  | 4.2<br><sub>5,4,3,2,6</sub> |  | 1.4<br><sub>2,3,0,0,2</sub> |  | 0.6<br><sub>2,1,1,2,1</sub> |  | 0.9 | 0.3 | 0.4 | 9.4 |
| Dominick Barlow | 96% | 22.7<br><sub>13,23,26,29,29</sub> | 7.4<br><sub>4,10,6,22,5</sub> |  | 4.5<br><sub>1,4,4,3,3</sub> |  | 1.1<br><sub>0,0,1,2,4</sub> |  | 0.2<br><sub>0,0,0,2,0</sub> |  | 0.9 | 0.9 | 0.6 | 13.0 |
| Anfernee Simons | 99% | 22.6<br><sub>26,18,20,26,24</sub> | 9.2<br><sub>12,9,17,5,15</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>2,1,4,2,3</sub> |  | 1.7<br><sub>2,4,1,3,0</sub> |  | 1.8<br><sub>2,3,5,1,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.6 | 0.1 | 0.6 | 12.8 |
| Adem Bona | 99% | 15.5<br><sub>19,17,14,18,19</sub> | 3.5<br><sub>8,4,2,5,2</sub> |  | 4.7<br><sub>5,2,5,13,6</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 0.6 | 8.8 |
| Jabari Walker | 88% | 12.2<br><sub>20,5,-,12,12</sub> | 4.2<br><sub>9,0,-,6,3</sub> |  | 3.3<br><sub>1,3,-,3,3</sub> |  | 0.6<br><sub>0,1,-,0,0</sub> |  | 0.4<br><sub>2,0,-,2,1</sub> |  | 0.4 | 0.1 | 0.4 | 8.1 |
| Justin Edwards | 52% | 8.9<br><sub>7,4,-,11,-</sub> | 3.7<br><sub>5,0,-,9,-</sub> |  | 1.1<br><sub>2,1,-,1,-</sub> |  | 0.6<br><sub>1,0,-,0,-</sub> |  | 0.4<br><sub>1,0,-,1,-</sub> |  | 0.4 | 0.1 | 0.3 | 5.3 |
| Labaron Philon Jr. | 67% | 8.7<br><sub>7,4,-,15,2</sub> | 3.5<br><sub>0,0,-,7,0</sub> |  | 0.9<br><sub>0,0,-,1,0</sub> |  | 1.1<br><sub>2,1,-,3,0</sub> |  | 0.3<br><sub>0,0,-,1,0</sub> |  | 0.3 | 0.1 | 0.4 | 5.5 |
| Rayan Rupert | 58% | 8.1<br><sub>5,-,-,-,-</sub> | 2.8<br><sub>2,-,-,-,-</sub> |  | 1.8<br><sub>1,-,-,-,-</sub> |  | 0.6<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 5.2 |
| Caleb Love | 52% | 7.1<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.0 |
| Tacko Fall | 52% | 7.0<br><sub>8,4,-,-,-</sub> | 2.4<br><sub>2,6,-,-,-</sub> |  | 2.1<br><sub>0,3,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.5 | 0.4 | 4.7 |

</details>

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro | 88% | 32.9<br><sub>-,-,30,36,34</sub> | 21.5<br><sub>-,-,13,21,13</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>-,-,7,7,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.6<br><sub>-,-,4,4,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>-,-,3,5,0</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.6 | 0.3 | 3.1 | 31.6 |
| Brayden Burries | 99% | 32.7<br><sub>33,36,24,37,37</sub> | 17.7<br><sub>18,15,16,24,26</sub> |  | 6.0<br><sub>5,7,2,5,3</sub> |  | 4.4<br><sub>1,2,1,4,5</sub> |  | 1.8<br><sub>3,1,2,3,4</sub> |  | 1.3 | 0.2 | 2.4 | 28.1 |
| Kel'el Ware | 99% | 31.5<br><sub>25,33,31,36,36</sub> | 16.0<br><sub>12,19,16,17,29</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 10.8<br><sub>10,19,11,10,13</sub> | 9.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>2,2,2,4,4</sub> |  | 1.4<br><sub>1,1,0,0,5</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.7 | 1.1 | 1.9 | 29.4 |
| AJ Green | 98% | 28.2<br><sub>31,32,29,33,29</sub> | 10.6<br><sub>15,12,6,6,9</sub> |  | 3.0<br><sub>4,5,1,1,3</sub> |  | 2.0<br><sub>1,2,0,5,0</sub> |  | 2.3<br><sub>5,3,2,2,3</sub> |  | 0.5 | 0.2 | 1.1 | 15.7 |
| Nate Ament | 99% | 25.3<br><sub>19,-,18,27,26</sub> | 9.6<br><sub>4,-,9,11,17</sub> |  | 3.9<br><sub>1,-,3,5,3</sub> |  | 1.2<br><sub>4,-,0,0,1</sub> |  | 1.1<br><sub>0,-,1,3,1</sub> |  | 0.6 | 0.3 | 1.4 | 14.7 |
| Ousmane Dieng | 96% | 24.6<br><sub>27,23,-,23,24</sub> | 9.1<br><sub>12,0,-,9,3</sub> |  | 4.0<br><sub>4,1,-,3,7</sub> |  | 4.5<br><sub>6,4,-,5,8</sub> |  | 1.1<br><sub>0,0,-,1,1</sub> |  | 0.6 | 0.4 | 1.9 | 17.7 |
| Pete Nance | 99% | 22.8<br><sub>30,26,16,11,20</sub> | 6.6<br><sub>5,4,3,3,5</sub> |  | 3.2<br><sub>3,3,1,2,4</sub> |  | 1.6<br><sub>2,1,0,0,4</sub> |  | 0.9<br><sub>0,1,1,1,1</sub> |  | 0.4 | 0.4 | 0.9 | 11.5 |
| Kasparas Jakucionis | 72% | 21.1<br><sub>-,-,26,17,20</sub> | 10.2<br><sub>-,-,16,13,9</sub> |  | 3.1<br><sub>-,-,4,3,4</sub> |  | 3.5<br><sub>-,-,6,2,1</sub> |  | 1.2<br><sub>-,-,1,2,2</sub> |  | 0.8 | 0.1 | 1.8 | 16.8 |
| Caris LeVert | 52% | 17.2<br><sub>-,-,-,-,-</sub> | 5.4<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.4 | 0.9 | 9.5 |
| Jericho Sims | 80% | 13.9<br><sub>20,14,16,12,7</sub> | 2.9<br><sub>6,2,5,0,0</sub> |  | 3.7<br><sub>8,1,1,2,1</sub> |  | 1.4<br><sub>0,2,1,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.2 | 0.9 | 8.0 |
| Bogoljub Markovic | 58% | 11.9<br><sub>1,7,17,-,7</sub> | 1.9<br><sub>0,0,2,-,0</sub> |  | 2.3<br><sub>1,1,4,-,0</sub> |  | 0.8<br><sub>0,0,2,-,0</sub> |  | 0.1<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 4.9 |
| Cormac Ryan | 76% | 11.5<br><sub>1,-,5,6,1</sub> | 5.3<br><sub>0,-,0,0,0</sub> |  | 1.4<br><sub>0,-,0,0,0</sub> |  | 1.1<br><sub>0,-,2,1,0</sub> |  | 0.7<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.2 | 0.7 | 7.7 |
| Kam Jones | 48% | 8.3<br><sub>1,-,-,-,-</sub> | 2.2<br><sub>2,-,-,-,-</sub> |  | 1.0<br><sub>0,-,-,-,-</sub> |  | 1.8<br><sub>1,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.0 |

</details>

<details><summary>if Ryan Rollins plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro (MIL) | 88% | 31.7<br><sub>-,-,30,36,34</sub> | 19.8<br><sub>-,-,13,21,13</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>-,-,7,7,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 4.8<br><sub>-,-,4,4,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>-,-,3,5,0</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.6 | 0.3 | 2.9 | 28.9 |
| Brayden Burries (MIL) | 99% | 30.5<br><sub>33,36,24,37,37</sub> | 15.7<br><sub>18,15,16,24,26</sub> |  | 5.8<br><sub>5,7,2,5,3</sub> |  | 3.6<br><sub>1,2,1,4,5</sub> |  | 1.7<br><sub>3,1,2,3,4</sub> |  | 1.2 | 0.2 | 2.1 | 25.1 |
| Kel'el Ware (MIL) | 99% | 30.4<br><sub>25,33,31,36,36</sub> | 15.1<br><sub>12,19,16,17,29</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 10.7<br><sub>10,19,11,10,13</sub> | 9.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>2,2,2,4,4</sub> |  | 1.3<br><sub>1,1,0,0,5</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.7 | 1.1 | 1.7 | 28.1 |
| Ryan Rollins (MIL) | 100% | 27.7<br><sub>33,37,25,-,-</sub> | 14.9<br><sub>20,21,6,-,-</sub> |  | 4.3<br><sub>3,5,3,-,-</sub> |  | 5.0<br><sub>6,4,5,-,-</sub> |  | 2.0<br><sub>2,2,0,-,-</sub> |  | 1.2 | 0.4 | 2.7 | 24.2 |
| AJ Green (MIL) | 98% | 24.5<br><sub>31,32,29,33,29</sub> | 9.2<br><sub>15,12,6,6,9</sub> |  | 2.6<br><sub>4,5,1,1,3</sub> |  | 1.7<br><sub>1,2,0,5,0</sub> |  | 1.8<br><sub>5,3,2,2,3</sub> |  | 0.4 | 0.1 | 0.8 | 13.4 |
| Nate Ament (MIL) | 99% | 22.7<br><sub>19,-,18,27,26</sub> | 8.5<br><sub>4,-,9,11,17</sub> |  | 3.6<br><sub>1,-,3,5,3</sub> |  | 1.1<br><sub>4,-,0,0,1</sub> |  | 0.9<br><sub>0,-,1,3,1</sub> |  | 0.5 | 0.2 | 1.2 | 13.2 |
| Ousmane Dieng (MIL) | 96% | 22.4<br><sub>27,23,-,23,24</sub> | 8.0<br><sub>12,0,-,9,3</sub> |  | 3.7<br><sub>4,1,-,3,7</sub> |  | 3.9<br><sub>6,4,-,5,8</sub> |  | 0.9<br><sub>0,0,-,1,1</sub> |  | 0.5 | 0.3 | 1.7 | 15.5 |
| Pete Nance (MIL) | 99% | 19.8<br><sub>30,26,16,11,20</sub> | 5.8<br><sub>5,4,3,3,5</sub> |  | 2.9<br><sub>3,3,1,2,4</sub> |  | 1.4<br><sub>2,1,0,0,4</sub> |  | 0.8<br><sub>0,1,1,1,1</sub> |  | 0.4 | 0.3 | 0.7 | 10.1 |
| Kasparas Jakucionis (MIL) | 72% | 17.9<br><sub>-,-,26,17,20</sub> | 8.5<br><sub>-,-,16,13,9</sub> |  | 2.7<br><sub>-,-,4,3,4</sub> |  | 2.7<br><sub>-,-,6,2,1</sub> |  | 0.9<br><sub>-,-,1,2,2</sub> |  | 0.7 | 0.1 | 1.5 | 13.9 |
| Caris LeVert (MIL) | 52% | 12.3<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.3 | 0.6 | 6.7 |
| Jericho Sims (MIL) | 80% | 12.0<br><sub>20,14,16,12,7</sub> | 2.5<br><sub>6,2,5,0,0</sub> |  | 3.2<br><sub>8,1,1,2,1</sub> |  | 1.1<br><sub>0,2,1,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.2 | 0.7 | 6.8 |
| Bogoljub Markovic (MIL) | 58% | 9.2<br><sub>1,7,17,-,7</sub> | 1.5<br><sub>0,0,2,-,0</sub> |  | 1.7<br><sub>1,1,4,-,0</sub> |  | 0.6<br><sub>0,0,2,-,0</sub> |  | 0.1<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 3.8 |
| Cormac Ryan (MIL) | 76% | 8.2<br><sub>1,-,5,6,1</sub> | 4.0<br><sub>0,-,0,0,0</sub> |  | 1.0<br><sub>0,-,0,0,0</sub> |  | 0.7<br><sub>0,-,2,1,0</sub> |  | 0.4<br><sub>0,-,0,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.7 |
| Kam Jones (MIL) | 48% | 7.1<br><sub>1,-,-,-,-</sub> | 2.0<br><sub>2,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 1.6<br><sub>1,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.5 |
| Tyrese Maxey (PHI) | 98% | 36.4<br><sub>31,37,39,23,38</sub> | 24.6<br><sub>17,29,39,18,34</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>6,4,5,2,5</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 6.1<br><sub>2,4,8,9,8</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.8<br><sub>0,2,7,3,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.5 | 0.6 | 1.9 | 34.3 |
| LeBron James (PHI) | 99% | 33.8<br><sub>-,32,-,23,-</sub> | 18.6<br><sub>-,24,-,16,-</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 7.0<br><sub>-,12,-,10,-</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 7.1<br><sub>-,6,-,11,-</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>-,2,-,3,-</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.5 | 2.4 | 32.6 |
| Jaylen Brown (PHI) | 99% | 33.0<br><sub>31,26,31,-,37</sub> | 21.6<br><sub>20,12,12,-,36</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>5,3,8,-,6</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>6,3,1,-,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>2,0,0,-,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.4 | 2.5 | 31.1 |
| Joel Embiid (PHI) | 99% | 33.0<br><sub>-,-,31,28,-</sub> | 23.2<br><sub>-,-,16,18,-</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 9.3<br><sub>-,-,10,11,-</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>-,-,4,1,-</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 0.8<br><sub>-,-,1,0,-</sub> |  | 1.0 | 1.0 | 2.6 | 37.3 |
| Dean Wade (PHI) | 96% | 23.4<br><sub>23,22,21,15,26</sub> | 3.8<br><sub>6,5,5,6,3</sub> |  | 4.2<br><sub>5,4,3,2,6</sub> |  | 1.4<br><sub>2,3,0,0,2</sub> |  | 0.5<br><sub>2,1,1,2,1</sub> |  | 0.9 | 0.3 | 0.4 | 9.4 |
| Dominick Barlow (PHI) | 96% | 22.8<br><sub>13,23,26,29,29</sub> | 7.4<br><sub>4,10,6,22,5</sub> |  | 4.5<br><sub>1,4,4,3,3</sub> |  | 1.1<br><sub>0,0,1,2,4</sub> |  | 0.2<br><sub>0,0,0,2,0</sub> |  | 0.9 | 0.9 | 0.6 | 13.1 |
| Anfernee Simons (PHI) | 99% | 22.5<br><sub>26,18,20,26,24</sub> | 9.2<br><sub>12,9,17,5,15</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>2,1,4,2,3</sub> |  | 1.7<br><sub>2,4,1,3,0</sub> |  | 1.8<br><sub>2,3,5,1,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.6 | 0.1 | 0.6 | 12.8 |
| Adem Bona (PHI) | 99% | 15.5<br><sub>19,17,14,18,19</sub> | 3.5<br><sub>8,4,2,5,2</sub> |  | 4.7<br><sub>5,2,5,13,6</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 0.6 | 8.8 |
| Jabari Walker (PHI) | 88% | 12.2<br><sub>20,5,-,12,12</sub> | 4.2<br><sub>9,0,-,6,3</sub> |  | 3.3<br><sub>1,3,-,3,3</sub> |  | 0.6<br><sub>0,1,-,0,0</sub> |  | 0.4<br><sub>2,0,-,2,1</sub> |  | 0.4 | 0.1 | 0.4 | 8.1 |
| Justin Edwards (PHI) | 52% | 8.9<br><sub>7,4,-,11,-</sub> | 3.6<br><sub>5,0,-,9,-</sub> |  | 1.1<br><sub>2,1,-,1,-</sub> |  | 0.6<br><sub>1,0,-,0,-</sub> |  | 0.4<br><sub>1,0,-,1,-</sub> |  | 0.4 | 0.1 | 0.3 | 5.3 |
| Labaron Philon Jr. (PHI) | 67% | 8.7<br><sub>7,4,-,15,2</sub> | 3.5<br><sub>0,0,-,7,0</sub> |  | 0.9<br><sub>0,0,-,1,0</sub> |  | 1.1<br><sub>2,1,-,3,0</sub> |  | 0.3<br><sub>0,0,-,1,0</sub> |  | 0.3 | 0.1 | 0.4 | 5.5 |
| Rayan Rupert (PHI) | 58% | 8.1<br><sub>5,-,-,-,-</sub> | 2.8<br><sub>2,-,-,-,-</sub> |  | 1.8<br><sub>1,-,-,-,-</sub> |  | 0.6<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 5.2 |
| Caleb Love (PHI) | 52% | 6.9<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.9 |
| Tacko Fall (PHI) | 52% | 6.8<br><sub>8,4,-,-,-</sub> | 2.4<br><sub>2,6,-,-,-</sub> |  | 2.1<br><sub>0,3,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.5 | 0.4 | 4.7 |

</details>

<details><summary>if VJ Edgecombe plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro (MIL) | 88% | 32.9<br><sub>-,-,30,36,34</sub> | 21.4<br><sub>-,-,13,21,13</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>-,-,7,7,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.6<br><sub>-,-,4,4,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>-,-,3,5,0</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.6 | 0.3 | 3.0 | 31.4 |
| Brayden Burries (MIL) | 99% | 32.8<br><sub>33,36,24,37,37</sub> | 17.7<br><sub>18,15,16,24,26</sub> |  | 6.0<br><sub>5,7,2,5,3</sub> |  | 4.4<br><sub>1,2,1,4,5</sub> |  | 1.8<br><sub>3,1,2,3,4</sub> |  | 1.3 | 0.2 | 2.5 | 28.2 |
| Kel'el Ware (MIL) | 99% | 31.5<br><sub>25,33,31,36,36</sub> | 16.1<br><sub>12,19,16,17,29</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 10.7<br><sub>10,19,11,10,13</sub> | 9.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>2,2,2,4,4</sub> |  | 1.4<br><sub>1,1,0,0,5</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.7 | 1.1 | 2.0 | 29.5 |
| AJ Green (MIL) | 98% | 28.2<br><sub>31,32,29,33,29</sub> | 10.7<br><sub>15,12,6,6,9</sub> |  | 3.0<br><sub>4,5,1,1,3</sub> |  | 2.0<br><sub>1,2,0,5,0</sub> |  | 2.3<br><sub>5,3,2,2,3</sub> |  | 0.5 | 0.2 | 1.1 | 15.7 |
| Nate Ament (MIL) | 99% | 25.2<br><sub>19,-,18,27,26</sub> | 9.6<br><sub>4,-,9,11,17</sub> |  | 3.9<br><sub>1,-,3,5,3</sub> |  | 1.2<br><sub>4,-,0,0,1</sub> |  | 1.1<br><sub>0,-,1,3,1</sub> |  | 0.6 | 0.3 | 1.4 | 14.7 |
| Ousmane Dieng (MIL) | 96% | 24.5<br><sub>27,23,-,23,24</sub> | 9.1<br><sub>12,0,-,9,3</sub> |  | 4.0<br><sub>4,1,-,3,7</sub> |  | 4.5<br><sub>6,4,-,5,8</sub> |  | 1.1<br><sub>0,0,-,1,1</sub> |  | 0.6 | 0.4 | 1.9 | 17.7 |
| Pete Nance (MIL) | 99% | 22.8<br><sub>30,26,16,11,20</sub> | 6.7<br><sub>5,4,3,3,5</sub> |  | 3.3<br><sub>3,3,1,2,4</sub> |  | 1.6<br><sub>2,1,0,0,4</sub> |  | 1.0<br><sub>0,1,1,1,1</sub> |  | 0.4 | 0.4 | 0.9 | 11.6 |
| Kasparas Jakucionis (MIL) | 72% | 21.1<br><sub>-,-,26,17,20</sub> | 10.1<br><sub>-,-,16,13,9</sub> |  | 3.1<br><sub>-,-,4,3,4</sub> |  | 3.5<br><sub>-,-,6,2,1</sub> |  | 1.2<br><sub>-,-,1,2,2</sub> |  | 0.8 | 0.1 | 1.8 | 16.8 |
| Caris LeVert (MIL) | 52% | 17.1<br><sub>-,-,-,-,-</sub> | 5.5<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.4 | 0.9 | 9.5 |
| Jericho Sims (MIL) | 80% | 13.9<br><sub>20,14,16,12,7</sub> | 2.9<br><sub>6,2,5,0,0</sub> |  | 3.8<br><sub>8,1,1,2,1</sub> |  | 1.4<br><sub>0,2,1,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.2 | 0.8 | 8.0 |
| Bogoljub Markovic (MIL) | 58% | 11.9<br><sub>1,7,17,-,7</sub> | 1.9<br><sub>0,0,2,-,0</sub> |  | 2.2<br><sub>1,1,4,-,0</sub> |  | 0.8<br><sub>0,0,2,-,0</sub> |  | 0.1<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 4.9 |
| Cormac Ryan (MIL) | 76% | 11.5<br><sub>1,-,5,6,1</sub> | 5.3<br><sub>0,-,0,0,0</sub> |  | 1.4<br><sub>0,-,0,0,0</sub> |  | 1.1<br><sub>0,-,2,1,0</sub> |  | 0.7<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.2 | 0.7 | 7.7 |
| Kam Jones (MIL) | 48% | 8.3<br><sub>1,-,-,-,-</sub> | 2.2<br><sub>2,-,-,-,-</sub> |  | 1.0<br><sub>0,-,-,-,-</sub> |  | 1.8<br><sub>1,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.0 |
| Tyrese Maxey (PHI) | 98% | 33.7<br><sub>31,37,39,23,38</sub> | 22.7<br><sub>17,29,39,18,34</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>6,4,5,2,5</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 5.7<br><sub>2,4,8,9,8</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>0,2,7,3,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.4 | 0.5 | 1.7 | 31.9 |
| VJ Edgecombe (PHI) | 100% | 31.8<br><sub>29,31,37,30,28</sub> | 12.6<br><sub>7,21,16,16,8</sub> | 12.5 · – | 5.0<br><sub>1,6,5,4,4</sub> | 5.5 | 4.4<br><sub>3,4,4,4,2</sub> | 3.5 | 1.6<br><sub>1,1,4,2,0</sub> | 1.5 | 1.6 | 0.5 | 1.3 | 22.0 |
| LeBron James (PHI) | 99% | 31.1<br><sub>-,32,-,23,-</sub> | 17.5<br><sub>-,24,-,16,-</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 6.4<br><sub>-,12,-,10,-</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 6.7<br><sub>-,6,-,11,-</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>-,2,-,3,-</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.4 | 2.2 | 30.6 |
| Joel Embiid (PHI) | 99% | 30.8<br><sub>-,-,31,28,-</sub> | 21.7<br><sub>-,-,16,18,-</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 8.6<br><sub>-,-,10,11,-</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>-,-,4,1,-</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 0.7<br><sub>-,-,1,0,-</sub> |  | 0.9 | 1.0 | 2.4 | 34.8 |
| Jaylen Brown (PHI) | 99% | 30.4<br><sub>31,26,31,-,37</sub> | 19.9<br><sub>20,12,12,-,36</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 5.4<br><sub>5,3,8,-,6</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>6,3,1,-,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>2,0,0,-,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.4 | 2.2 | 28.8 |
| Dean Wade (PHI) | 96% | 20.5<br><sub>23,22,21,15,26</sub> | 3.7<br><sub>6,5,5,6,3</sub> |  | 3.8<br><sub>5,4,3,2,6</sub> |  | 1.1<br><sub>2,3,0,0,2</sub> |  | 0.5<br><sub>2,1,1,2,1</sub> |  | 0.8 | 0.3 | 0.3 | 8.6 |
| Anfernee Simons (PHI) | 99% | 19.6<br><sub>26,18,20,26,24</sub> | 8.8<br><sub>12,9,17,5,15</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>2,1,4,2,3</sub> |  | 1.6<br><sub>2,4,1,3,0</sub> |  | 1.6<br><sub>2,3,5,1,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.5 | 0.1 | 0.5 | 12.0 |
| Dominick Barlow (PHI) | 96% | 19.3<br><sub>13,23,26,29,29</sub> | 6.9<br><sub>4,10,6,22,5</sub> |  | 3.9<br><sub>1,4,4,3,3</sub> |  | 1.0<br><sub>0,0,1,2,4</sub> |  | 0.2<br><sub>0,0,0,2,0</sub> |  | 0.8 | 0.7 | 0.5 | 11.8 |
| Adem Bona (PHI) | 99% | 13.6<br><sub>19,17,14,18,19</sub> | 3.3<br><sub>8,4,2,5,2</sub> |  | 4.2<br><sub>5,2,5,13,6</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.8 | 0.5 | 8.0 |
| Jabari Walker (PHI) | 88% | 10.2<br><sub>20,5,-,12,12</sub> | 3.6<br><sub>9,0,-,6,3</sub> |  | 2.7<br><sub>1,3,-,3,3</sub> |  | 0.6<br><sub>0,1,-,0,0</sub> |  | 0.3<br><sub>2,0,-,2,1</sub> |  | 0.4 | 0.1 | 0.3 | 6.9 |
| Justin Edwards (PHI) | 52% | 7.0<br><sub>7,4,-,11,-</sub> | 3.2<br><sub>5,0,-,9,-</sub> |  | 0.9<br><sub>2,1,-,1,-</sub> |  | 0.5<br><sub>1,0,-,0,-</sub> |  | 0.3<br><sub>1,0,-,1,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.6 |
| Rayan Rupert (PHI) | 58% | 6.5<br><sub>5,-,-,-,-</sub> | 2.4<br><sub>2,-,-,-,-</sub> |  | 1.4<br><sub>1,-,-,-,-</sub> |  | 0.5<br><sub>1,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.4 |
| Labaron Philon Jr. (PHI) | 67% | 6.2<br><sub>7,4,-,15,2</sub> | 2.8<br><sub>0,0,-,7,0</sub> |  | 0.7<br><sub>0,0,-,1,0</sub> |  | 0.9<br><sub>2,1,-,3,0</sub> |  | 0.2<br><sub>0,0,-,1,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.4 |
| Tacko Fall (PHI) | 52% | 5.9<br><sub>8,4,-,-,-</sub> | 2.4<br><sub>2,6,-,-,-</sub> |  | 1.8<br><sub>0,3,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.5 | 0.4 | 4.4 |
| Caleb Love (PHI) | 52% | 5.6<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.6 |

</details>

<details><summary>if Kentavious Caldwell-Pope plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro (MIL) | 88% | 32.9<br><sub>-,-,30,36,34</sub> | 21.5<br><sub>-,-,13,21,13</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>-,-,7,7,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.6<br><sub>-,-,4,4,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>-,-,3,5,0</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.6 | 0.3 | 3.1 | 31.5 |
| Brayden Burries (MIL) | 99% | 32.7<br><sub>33,36,24,37,37</sub> | 17.7<br><sub>18,15,16,24,26</sub> |  | 6.0<br><sub>5,7,2,5,3</sub> |  | 4.4<br><sub>1,2,1,4,5</sub> |  | 1.8<br><sub>3,1,2,3,4</sub> |  | 1.3 | 0.2 | 2.4 | 28.1 |
| Kel'el Ware (MIL) | 99% | 31.6<br><sub>25,33,31,36,36</sub> | 16.2<br><sub>12,19,16,17,29</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 10.8<br><sub>10,19,11,10,13</sub> | 9.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>2,2,2,4,4</sub> |  | 1.4<br><sub>1,1,0,0,5</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.7 | 1.1 | 2.0 | 29.6 |
| AJ Green (MIL) | 98% | 28.3<br><sub>31,32,29,33,29</sub> | 10.7<br><sub>15,12,6,6,9</sub> |  | 3.0<br><sub>4,5,1,1,3</sub> |  | 2.0<br><sub>1,2,0,5,0</sub> |  | 2.3<br><sub>5,3,2,2,3</sub> |  | 0.5 | 0.2 | 1.1 | 15.7 |
| Nate Ament (MIL) | 99% | 25.3<br><sub>19,-,18,27,26</sub> | 9.7<br><sub>4,-,9,11,17</sub> |  | 3.9<br><sub>1,-,3,5,3</sub> |  | 1.2<br><sub>4,-,0,0,1</sub> |  | 1.1<br><sub>0,-,1,3,1</sub> |  | 0.6 | 0.3 | 1.4 | 14.8 |
| Ousmane Dieng (MIL) | 96% | 24.6<br><sub>27,23,-,23,24</sub> | 9.1<br><sub>12,0,-,9,3</sub> |  | 4.0<br><sub>4,1,-,3,7</sub> |  | 4.5<br><sub>6,4,-,5,8</sub> |  | 1.1<br><sub>0,0,-,1,1</sub> |  | 0.6 | 0.4 | 1.9 | 17.7 |
| Pete Nance (MIL) | 99% | 22.7<br><sub>30,26,16,11,20</sub> | 6.7<br><sub>5,4,3,3,5</sub> |  | 3.2<br><sub>3,3,1,2,4</sub> |  | 1.6<br><sub>2,1,0,0,4</sub> |  | 0.9<br><sub>0,1,1,1,1</sub> |  | 0.4 | 0.4 | 0.9 | 11.6 |
| Kasparas Jakucionis (MIL) | 72% | 21.1<br><sub>-,-,26,17,20</sub> | 10.1<br><sub>-,-,16,13,9</sub> |  | 3.1<br><sub>-,-,4,3,4</sub> |  | 3.5<br><sub>-,-,6,2,1</sub> |  | 1.2<br><sub>-,-,1,2,2</sub> |  | 0.8 | 0.1 | 1.8 | 16.8 |
| Caris LeVert (MIL) | 52% | 17.1<br><sub>-,-,-,-,-</sub> | 5.5<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.4 | 0.9 | 9.5 |
| Jericho Sims (MIL) | 80% | 14.0<br><sub>20,14,16,12,7</sub> | 2.9<br><sub>6,2,5,0,0</sub> |  | 3.8<br><sub>8,1,1,2,1</sub> |  | 1.4<br><sub>0,2,1,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.2 | 0.8 | 8.1 |
| Bogoljub Markovic (MIL) | 58% | 12.0<br><sub>1,7,17,-,7</sub> | 1.9<br><sub>0,0,2,-,0</sub> |  | 2.3<br><sub>1,1,4,-,0</sub> |  | 0.7<br><sub>0,0,2,-,0</sub> |  | 0.1<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 4.9 |
| Cormac Ryan (MIL) | 76% | 11.5<br><sub>1,-,5,6,1</sub> | 5.3<br><sub>0,-,0,0,0</sub> |  | 1.4<br><sub>0,-,0,0,0</sub> |  | 1.1<br><sub>0,-,2,1,0</sub> |  | 0.7<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.2 | 0.7 | 7.7 |
| Kam Jones (MIL) | 48% | 8.3<br><sub>1,-,-,-,-</sub> | 2.2<br><sub>2,-,-,-,-</sub> |  | 1.0<br><sub>0,-,-,-,-</sub> |  | 1.8<br><sub>1,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.0 |
| Tyrese Maxey (PHI) | 98% | 33.8<br><sub>31,37,39,23,38</sub> | 23.8<br><sub>17,29,39,18,34</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>6,4,5,2,5</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 5.8<br><sub>2,4,8,9,8</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>0,2,7,3,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.4 | 0.5 | 1.8 | 33.1 |
| LeBron James (PHI) | 99% | 31.6<br><sub>-,32,-,23,-</sub> | 17.9<br><sub>-,24,-,16,-</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 6.5<br><sub>-,12,-,10,-</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 6.7<br><sub>-,6,-,11,-</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>-,2,-,3,-</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.4 | 2.3 | 31.1 |
| Jaylen Brown (PHI) | 99% | 30.9<br><sub>31,26,31,-,37</sub> | 20.9<br><sub>20,12,12,-,36</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 5.4<br><sub>5,3,8,-,6</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>6,3,1,-,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>2,0,0,-,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.4 | 2.3 | 30.0 |
| Joel Embiid (PHI) | 99% | 30.9<br><sub>-,-,31,28,-</sub> | 22.2<br><sub>-,-,16,18,-</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 8.7<br><sub>-,-,10,11,-</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>-,-,4,1,-</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 0.7<br><sub>-,-,1,0,-</sub> |  | 0.9 | 1.0 | 2.4 | 35.6 |
| Dean Wade (PHI) | 96% | 21.4<br><sub>23,22,21,15,26</sub> | 3.8<br><sub>6,5,5,6,3</sub> |  | 3.8<br><sub>5,4,3,2,6</sub> |  | 1.2<br><sub>2,3,0,0,2</sub> |  | 0.5<br><sub>2,1,1,2,1</sub> |  | 0.9 | 0.3 | 0.3 | 8.9 |
| Kentavious Caldwell-Pope (PHI) | 100% | 21.3<br><sub>20,17,21,9,24</sub> | 5.2<br><sub>5,6,6,0,11</sub> | 4.5 · – | 2.1<br><sub>4,3,1,0,1</sub> |  | 1.3<br><sub>1,0,1,0,1</sub> |  | 0.8<br><sub>1,2,1,0,3</sub> |  | 1.0 | 0.2 | 0.5 | 8.7 |
| Dominick Barlow (PHI) | 96% | 21.1<br><sub>13,23,26,29,29</sub> | 7.3<br><sub>4,10,6,22,5</sub> |  | 4.2<br><sub>1,4,4,3,3</sub> |  | 1.1<br><sub>0,0,1,2,4</sub> |  | 0.2<br><sub>0,0,0,2,0</sub> |  | 0.8 | 0.8 | 0.6 | 12.6 |
| Anfernee Simons (PHI) | 99% | 21.1<br><sub>26,18,20,26,24</sub> | 9.3<br><sub>12,9,17,5,15</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>2,1,4,2,3</sub> |  | 1.6<br><sub>2,4,1,3,0</sub> |  | 1.7<br><sub>2,3,5,1,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.6 | 0.1 | 0.6 | 12.8 |
| Adem Bona (PHI) | 99% | 14.8<br><sub>19,17,14,18,19</sub> | 3.5<br><sub>8,4,2,5,2</sub> |  | 4.7<br><sub>5,2,5,13,6</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 0.5 | 8.7 |
| Jabari Walker (PHI) | 88% | 11.4<br><sub>20,5,-,12,12</sub> | 4.1<br><sub>9,0,-,6,3</sub> |  | 3.1<br><sub>1,3,-,3,3</sub> |  | 0.6<br><sub>0,1,-,0,0</sub> |  | 0.3<br><sub>2,0,-,2,1</sub> |  | 0.4 | 0.1 | 0.4 | 7.8 |
| Justin Edwards (PHI) | 52% | 7.3<br><sub>7,4,-,11,-</sub> | 3.3<br><sub>5,0,-,9,-</sub> |  | 0.9<br><sub>2,1,-,1,-</sub> |  | 0.5<br><sub>1,0,-,0,-</sub> |  | 0.3<br><sub>1,0,-,1,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.7 |
| Rayan Rupert (PHI) | 58% | 6.9<br><sub>5,-,-,-,-</sub> | 2.5<br><sub>2,-,-,-,-</sub> |  | 1.5<br><sub>1,-,-,-,-</sub> |  | 0.6<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.6 |
| Labaron Philon Jr. (PHI) | 67% | 6.7<br><sub>7,4,-,15,2</sub> | 3.0<br><sub>0,0,-,7,0</sub> |  | 0.7<br><sub>0,0,-,1,0</sub> |  | 1.0<br><sub>2,1,-,3,0</sub> |  | 0.2<br><sub>0,0,-,1,0</sub> |  | 0.2 | 0.1 | 0.4 | 4.6 |
| Tacko Fall (PHI) | 52% | 5.9<br><sub>8,4,-,-,-</sub> | 2.2<br><sub>2,6,-,-,-</sub> |  | 1.9<br><sub>0,3,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.5 | 0.4 | 4.3 |
| Caleb Love (PHI) | 52% | 5.9<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.5 |

</details>


### DAL @ HOU
Out: Kyrie Irving (DAL), Dereck Lively II (DAL), P.J. Washington (DAL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant AST over 3.5 (4+) | DAL @ HOU | draftkings | 1.97 | 1.95 | 1.62 | 61.8% | 47.5% | 51.2% | +0.9% | +21.8% | 0.2% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.0–116.2 | DAL 30% | 3.28 / 1.44 | HOU -7.5 | 225.5 | HOU -14.5 covers 30%; o220.5 60% |
| Expected (weighted by chance each plays) | 108.8–115.6 | DAL 32% | 3.08 / 1.48 | HOU -6.5 | 224.5 | HOU -14.5 covers 29%; o220.5 58% |
| if Tari Eason plays | 109.4–116.5 | DAL 31% | 3.27 / 1.44 | HOU -7.5 | 225.5 | HOU -14.5 covers 30%; o220.5 61% |
| if Caleb Martin plays | 108.7–115.8 | DAL 30% | 3.28 / 1.44 | HOU -7.5 | 224.5 | HOU -14.5 covers 30%; o220.5 58% |
| if Daniel Gafford plays | 107.8–115.0 | DAL 30% | 3.28 / 1.44 | HOU -7.5 | 222.5 | HOU -14.5 covers 30%; o220.5 55% |
| if Cooper Flagg plays | 108.9–115.0 | DAL 33% | 3.02 / 1.49 | HOU -6.5 | 223.5 | HOU -14.5 covers 27%; o220.5 57% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tari Eason (HOU) | Questionable | 55% | 21.9 | 9.5 | 4.8 | 1.4 | 1.0 | 1.1 | 0.8 | 1.2 | 15.8 | full tables below |
| Caleb Martin (DAL) | Doubtful | 20% | 30.2 | 11.7 | 4.7 | 3.8 | 1.4 | 1.3 | 0.4 | 2.0 | 20.3 | full tables below |
| Daniel Gafford (DAL) | Doubtful | 20% | 31.0 | 15.0 | 8.1 | 2.7 | 0.5 | 1.0 | 1.3 | 2.5 | 25.8 | full tables below |
| Cooper Flagg (DAL) | Doubtful | 20% | 36.7 | 29.6 | 7.1 | 8.4 | 1.7 | 1.8 | 1.1 | 4.2 | 45.1 | full tables below |

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Morez Johnson Jr. | 99% | 34.5<br><sub>35,31,33,30,27</sub> | 15.4<br><sub>14,16,14,8,9</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 7.9<br><sub>9,13,5,10,6</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>5,2,2,2,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.6<br><sub>0,0,0,0,1</sub> |  | 1.1 | 0.5 | 2.8 | 26.8 |
| Zaccharie Risacher | 99% | 33.1<br><sub>33,29,35,20,27</sub> | 15.3<br><sub>15,20,14,3,13</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 5.6<br><sub>5,2,7,2,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 1.9<br><sub>2,2,0,1,1</sub> |  | 1.5<br><sub>1,2,0,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.7 | 1.9 | 22.9 |
| Santi Aldama | 99% | 32.3<br><sub>25,19,24,26,32</sub> | 17.8<br><sub>7,6,2,18,24</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>8,3,5,3,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>4,3,2,2,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>1,0,0,3,4</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.5 | 2.4 | 28.0 |
| Naji Marshall | 88% | 30.4<br><sub>23,12,-,15,24</sub> | 17.6<br><sub>10,3,-,10,15</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>5,0,-,1,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>2,1,-,1,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.5<br><sub>0,1,-,1,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.7 | 0.2 | 2.6 | 25.3 |
| Walter Clayton Jr. | 99% | 29.4<br><sub>19,17,10,8,9</sub> | 15.8<br><sub>14,3,0,0,1</sub> |  | 3.2<br><sub>0,1,0,0,1</sub> |  | 4.8<br><sub>2,5,2,2,0</sub> |  | 2.0<br><sub>2,1,0,0,0</sub> |  | 1.0 | 0.2 | 2.4 | 23.8 |
| Max Christie | 99% | 29.3<br><sub>12,30,23,22,19</sub> | 14.8<br><sub>3,22,9,11,3</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>2,2,2,3,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>0,3,0,0,2</sub> |  | 2.4<br><sub>0,6,3,3,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.4 | 1.8 | 20.2 |
| Sergio de Larrea | 67% | 26.3<br><sub>-,-,9,9,9</sub> | 9.8<br><sub>-,-,1,2,4</sub> |  | 4.7<br><sub>-,-,3,2,1</sub> |  | 2.9<br><sub>-,-,1,2,2</sub> |  | 0.9<br><sub>-,-,0,0,0</sub> |  | 0.7 | 0.3 | 1.6 | 17.3 |
| Marcus Sasser | 52% | 22.4<br><sub>2,-,2,-,-</sub> | 9.9<br><sub>0,-,0,-,-</sub> |  | 1.9<br><sub>0,-,0,-,-</sub> |  | 2.6<br><sub>0,-,0,-,-</sub> |  | 1.5<br><sub>0,-,0,-,-</sub> |  | 0.8 | 0.1 | 1.4 | 14.4 |
| Moussa Cisse | 64% | 18.6<br><sub>10,5,4,2,-</sub> | 5.5<br><sub>3,0,0,0,-</sub> |  | 6.8<br><sub>6,5,0,0,-</sub> |  | 0.6<br><sub>1,0,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.6 | 1.2 | 1.1 | 12.9 |
| Tarik Biberovic | 30% | 8.8<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |

</details>

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant | 99% | 35.6<br><sub>35,30,36,33,-</sub> | 22.2<br><sub>21,26,18,16,-</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>1,6,4,3,-</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>2,3,3,5,-</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>1,3,0,0,-</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.8 | 2.9 | 31.4 |
| Alperen Sengun | 93% | 35.3<br><sub>36,32,40,38,34</sub> | 21.9<br><sub>26,27,36,28,17</sub> | 22.5 · –<br><sub>o 46% · u 54%</sub> | 9.5<br><sub>10,11,18,8,10</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 7.4<br><sub>7,7,4,6,9</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 0.7<br><sub>2,1,1,1,0</sub> |  | 1.2 | 0.8 | 3.2 | 38.8 |
| Amen Thompson | 98% | 35.1<br><sub>31,30,32,37,38</sub> | 16.4<br><sub>4,20,11,15,15</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 7.1<br><sub>8,4,10,8,7</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 4.2<br><sub>1,3,2,8,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 0.7<br><sub>1,2,0,0,0</sub> |  | 1.4 | 0.6 | 1.9 | 27.7 |
| Jabari Smith Jr. | 99% | 32.8<br><sub>12,-,29,33,38</sub> | 15.0<br><sub>6,-,13,13,28</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>4,-,3,5,2</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>1,-,1,0,3</sub> |  | 2.1<br><sub>0,-,2,3,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.9 | 1.1 | 22.8 |
| Fred VanVleet | 91% | 31.2<br><sub>34,24,31,30,-</sub> | 12.2<br><sub>22,2,8,8,-</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>3,3,0,2,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 5.5<br><sub>3,2,5,3,-</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>6,0,2,2,-</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4 | 0.5 | 1.3 | 20.4 |
| Marcus Smart | 98% | 23.8<br><sub>21,29,16,16,33</sub> | 8.2<br><sub>4,16,0,6,10</sub> |  | 2.4<br><sub>6,5,1,0,3</sub> |  | 2.8<br><sub>2,3,2,2,2</sub> |  | 1.3<br><sub>0,4,0,2,2</sub> |  | 1.1 | 0.5 | 1.5 | 13.5 |
| Reed Sheppard | 99% | 22.1<br><sub>20,17,16,23,31</sub> | 10.2<br><sub>6,3,4,23,15</sub> |  | 2.0<br><sub>2,2,1,1,2</sub> |  | 2.5<br><sub>3,3,0,1,5</sub> |  | 1.8<br><sub>2,1,0,7,3</sub> |  | 1.4 | 0.5 | 1.0 | 14.6 |
| Bogdan Bogdanovic | 67% | 12.5<br><sub>6,13,5,-,21</sub> | 4.9<br><sub>0,3,0,-,11</sub> |  | 1.5<br><sub>0,3,0,-,2</sub> |  | 1.2<br><sub>0,3,1,-,2</sub> |  | 0.6<br><sub>0,1,0,-,1</sub> |  | 0.5 | 0.1 | 0.6 | 7.5 |
| Isaiah Crawford | 80% | 12.4<br><sub>-,5,1,11,21</sub> | 3.5<br><sub>-,0,0,0,3</sub> |  | 2.3<br><sub>-,2,1,0,3</sub> |  | 0.6<br><sub>-,0,0,0,1</sub> |  | 0.3<br><sub>-,0,0,0,1</sub> |  | 0.4 | 0.3 | 0.4 | 6.4 |
| Steven Adams | 58% | 11.9<br><sub>-,13,6,13,-</sub> | 3.2<br><sub>-,2,1,2,-</sub> |  | 4.2<br><sub>-,4,2,3,-</sub> |  | 0.7<br><sub>-,0,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.4 | 0.6 | 8.2 |
| Clint Capela | 64% | 11.5<br><sub>10,-,-,4,12</sub> | 3.4<br><sub>4,-,-,0,4</sub> |  | 4.5<br><sub>9,-,-,2,11</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.7 | 0.5 | 8.5 |
| Jae'Sean Tate | 88% | 8.9<br><sub>6,5,1,4,13</sub> | 2.8<br><sub>0,4,0,2,2</sub> |  | 2.3<br><sub>5,1,0,3,6</sub> |  | 0.7<br><sub>1,0,0,2,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.1 | 0.5 | 5.9 |
| Oscar Tshiebwe | 52% | 6.5<br><sub>-,-,1,-,-</sub> | 2.6<br><sub>-,-,0,-,-</sub> |  | 2.5<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.6 |
| Quadir Copeland | 52% | 6.2<br><sub>-,5,-,-,-</sub> | 2.6<br><sub>-,3,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 3.5 |
| Bruce Thornton | 52% | 6.0<br><sub>-,5,-,-,-</sub> | 3.1<br><sub>-,3,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,1,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |

</details>

<details><summary>if Caleb Martin plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Morez Johnson Jr. (DAL) | 99% | 33.4<br><sub>35,31,33,30,27</sub> | 14.2<br><sub>14,16,14,8,9</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 7.5<br><sub>9,13,5,10,6</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>5,2,2,2,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.5<br><sub>0,0,0,0,1</sub> |  | 1.1 | 0.5 | 2.6 | 25.0 |
| Zaccharie Risacher (DAL) | 99% | 32.3<br><sub>33,29,35,20,27</sub> | 14.4<br><sub>15,20,14,3,13</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>5,2,7,2,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 1.9<br><sub>2,2,0,1,1</sub> |  | 1.4<br><sub>1,2,0,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.7 | 1.8 | 21.6 |
| Santi Aldama (DAL) | 99% | 31.1<br><sub>25,19,24,26,32</sub> | 16.5<br><sub>7,6,2,18,24</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 6.4<br><sub>8,3,5,3,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.3<br><sub>4,3,2,2,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.7<br><sub>1,0,0,3,4</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.5 | 2.3 | 26.1 |
| Caleb Martin (DAL) | 100% | 30.2<br><sub>28,26,28,34,23</sub> | 11.7<br><sub>7,16,26,13,3</sub> |  | 4.7<br><sub>3,1,6,4,5</sub> |  | 3.8<br><sub>5,4,0,3,2</sub> |  | 1.4<br><sub>1,4,4,2,1</sub> |  | 1.3 | 0.4 | 2.0 | 20.3 |
| Naji Marshall (DAL) | 88% | 29.7<br><sub>23,12,-,15,24</sub> | 16.3<br><sub>10,3,-,10,15</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>5,0,-,1,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>2,1,-,1,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>0,1,-,1,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.6 | 0.2 | 2.5 | 23.9 |
| Max Christie (DAL) | 99% | 28.5<br><sub>12,30,23,22,19</sub> | 13.7<br><sub>3,22,9,11,3</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>2,2,2,3,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.7<br><sub>0,3,0,0,2</sub> |  | 2.3<br><sub>0,6,3,3,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.7 | 0.4 | 1.6 | 18.7 |
| Walter Clayton Jr. (DAL) | 99% | 24.9<br><sub>19,17,10,8,9</sub> | 12.2<br><sub>14,3,0,0,1</sub> |  | 2.7<br><sub>0,1,0,0,1</sub> |  | 3.9<br><sub>2,5,2,2,0</sub> |  | 1.6<br><sub>2,1,0,0,0</sub> |  | 0.8 | 0.2 | 1.9 | 18.8 |
| Sergio de Larrea (DAL) | 67% | 21.6<br><sub>-,-,9,9,9</sub> | 7.7<br><sub>-,-,1,2,4</sub> |  | 3.7<br><sub>-,-,3,2,1</sub> |  | 2.5<br><sub>-,-,1,2,2</sub> |  | 0.7<br><sub>-,-,0,0,0</sub> |  | 0.6 | 0.2 | 1.3 | 13.8 |
| Marcus Sasser (DAL) | 52% | 17.9<br><sub>2,-,2,-,-</sub> | 7.8<br><sub>0,-,0,-,-</sub> |  | 1.4<br><sub>0,-,0,-,-</sub> |  | 2.0<br><sub>0,-,0,-,-</sub> |  | 1.1<br><sub>0,-,0,-,-</sub> |  | 0.6 | 0.1 | 1.1 | 11.2 |
| Moussa Cisse (DAL) | 64% | 14.5<br><sub>10,5,4,2,-</sub> | 4.2<br><sub>3,0,0,0,-</sub> |  | 5.2<br><sub>6,5,0,0,-</sub> |  | 0.4<br><sub>1,0,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.9 | 0.8 | 9.8 |
| Tarik Biberovic (DAL) | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Kevin Durant (HOU) | 99% | 35.6<br><sub>35,30,36,33,-</sub> | 22.1<br><sub>21,26,18,16,-</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>1,6,4,3,-</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 4.5<br><sub>2,3,3,5,-</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>1,3,0,0,-</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.8 | 2.9 | 31.3 |
| Alperen Sengun (HOU) | 93% | 35.3<br><sub>36,32,40,38,34</sub> | 21.9<br><sub>26,27,36,28,17</sub> | 22.5 · –<br><sub>o 46% · u 54%</sub> | 9.5<br><sub>10,11,18,8,10</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 7.4<br><sub>7,7,4,6,9</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 0.7<br><sub>2,1,1,1,0</sub> |  | 1.2 | 0.8 | 3.2 | 38.8 |
| Amen Thompson (HOU) | 98% | 35.2<br><sub>31,30,32,37,38</sub> | 16.4<br><sub>4,20,11,15,15</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 7.1<br><sub>8,4,10,8,7</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 4.2<br><sub>1,3,2,8,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 0.7<br><sub>1,2,0,0,0</sub> |  | 1.4 | 0.6 | 1.9 | 27.7 |
| Jabari Smith Jr. (HOU) | 99% | 32.8<br><sub>12,-,29,33,38</sub> | 14.8<br><sub>6,-,13,13,28</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>4,-,3,5,2</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>1,-,1,0,3</sub> |  | 2.1<br><sub>0,-,2,3,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.9 | 1.1 | 22.7 |
| Fred VanVleet (HOU) | 91% | 31.3<br><sub>34,24,31,30,-</sub> | 12.2<br><sub>22,2,8,8,-</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>3,3,0,2,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 5.5<br><sub>3,2,5,3,-</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>6,0,2,2,-</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4 | 0.5 | 1.3 | 20.4 |
| Marcus Smart (HOU) | 98% | 23.9<br><sub>21,29,16,16,33</sub> | 8.3<br><sub>4,16,0,6,10</sub> |  | 2.5<br><sub>6,5,1,0,3</sub> |  | 2.8<br><sub>2,3,2,2,2</sub> |  | 1.3<br><sub>0,4,0,2,2</sub> |  | 1.1 | 0.5 | 1.5 | 13.6 |
| Reed Sheppard (HOU) | 99% | 22.0<br><sub>20,17,16,23,31</sub> | 10.2<br><sub>6,3,4,23,15</sub> |  | 2.0<br><sub>2,2,1,1,2</sub> |  | 2.5<br><sub>3,3,0,1,5</sub> |  | 1.8<br><sub>2,1,0,7,3</sub> |  | 1.4 | 0.5 | 1.0 | 14.6 |
| Bogdan Bogdanovic (HOU) | 67% | 12.5<br><sub>6,13,5,-,21</sub> | 4.9<br><sub>0,3,0,-,11</sub> |  | 1.5<br><sub>0,3,0,-,2</sub> |  | 1.2<br><sub>0,3,1,-,2</sub> |  | 0.7<br><sub>0,1,0,-,1</sub> |  | 0.5 | 0.1 | 0.6 | 7.6 |
| Isaiah Crawford (HOU) | 80% | 12.3<br><sub>-,5,1,11,21</sub> | 3.4<br><sub>-,0,0,0,3</sub> |  | 2.3<br><sub>-,2,1,0,3</sub> |  | 0.6<br><sub>-,0,0,0,1</sub> |  | 0.3<br><sub>-,0,0,0,1</sub> |  | 0.4 | 0.3 | 0.4 | 6.3 |
| Steven Adams (HOU) | 58% | 11.8<br><sub>-,13,6,13,-</sub> | 3.2<br><sub>-,2,1,2,-</sub> |  | 4.2<br><sub>-,4,2,3,-</sub> |  | 0.7<br><sub>-,0,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.4 | 0.6 | 8.1 |
| Clint Capela (HOU) | 64% | 11.4<br><sub>10,-,-,4,12</sub> | 3.4<br><sub>4,-,-,0,4</sub> |  | 4.5<br><sub>9,-,-,2,11</sub> |  | 0.6<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.7 | 0.5 | 8.4 |
| Jae'Sean Tate (HOU) | 88% | 8.8<br><sub>6,5,1,4,13</sub> | 2.8<br><sub>0,4,0,2,2</sub> |  | 2.3<br><sub>5,1,0,3,6</sub> |  | 0.7<br><sub>1,0,0,2,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.8 |
| Oscar Tshiebwe (HOU) | 52% | 6.5<br><sub>-,-,1,-,-</sub> | 2.6<br><sub>-,-,0,-,-</sub> |  | 2.5<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.6 |
| Quadir Copeland (HOU) | 52% | 6.3<br><sub>-,5,-,-,-</sub> | 2.6<br><sub>-,3,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 3.5 |
| Bruce Thornton (HOU) | 52% | 5.9<br><sub>-,5,-,-,-</sub> | 3.1<br><sub>-,3,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,1,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |

</details>

<details><summary>if Daniel Gafford plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Morez Johnson Jr. (DAL) | 99% | 33.2<br><sub>35,31,33,30,27</sub> | 14.0<br><sub>14,16,14,8,9</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 7.4<br><sub>9,13,5,10,6</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>5,2,2,2,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.5<br><sub>0,0,0,0,1</sub> |  | 1.1 | 0.5 | 2.6 | 24.6 |
| Zaccharie Risacher (DAL) | 99% | 32.2<br><sub>33,29,35,20,27</sub> | 14.2<br><sub>15,20,14,3,13</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>5,2,7,2,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 1.9<br><sub>2,2,0,1,1</sub> |  | 1.4<br><sub>1,2,0,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.7 | 1.8 | 21.3 |
| Santi Aldama (DAL) | 99% | 31.2<br><sub>25,19,24,26,32</sub> | 16.3<br><sub>7,6,2,18,24</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 6.4<br><sub>8,3,5,3,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.3<br><sub>4,3,2,2,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.7<br><sub>1,0,0,3,4</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.5 | 2.3 | 26.0 |
| Daniel Gafford (DAL) | 100% | 31.0<br><sub>20,33,34,34,32</sub> | 15.0<br><sub>7,13,12,11,4</sub> |  | 8.1<br><sub>5,13,7,7,4</sub> |  | 2.7<br><sub>0,6,5,0,2</sub> |  | 0.5<br><sub>1,1,0,0,0</sub> |  | 1.0 | 1.3 | 2.5 | 25.8 |
| Naji Marshall (DAL) | 88% | 29.0<br><sub>23,12,-,15,24</sub> | 15.4<br><sub>10,3,-,10,15</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>5,0,-,1,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>2,1,-,1,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>0,1,-,1,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.6 | 0.2 | 2.4 | 22.9 |
| Max Christie (DAL) | 99% | 27.7<br><sub>12,30,23,22,19</sub> | 13.0<br><sub>3,22,9,11,3</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>2,2,2,3,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>0,3,0,0,2</sub> |  | 2.3<br><sub>0,6,3,3,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.7 | 0.4 | 1.5 | 17.9 |
| Walter Clayton Jr. (DAL) | 99% | 24.9<br><sub>19,17,10,8,9</sub> | 11.9<br><sub>14,3,0,0,1</sub> |  | 2.8<br><sub>0,1,0,0,1</sub> |  | 4.0<br><sub>2,5,2,2,0</sub> |  | 1.6<br><sub>2,1,0,0,0</sub> |  | 0.8 | 0.2 | 1.9 | 18.7 |
| Sergio de Larrea (DAL) | 67% | 20.2<br><sub>-,-,9,9,9</sub> | 7.1<br><sub>-,-,1,2,4</sub> |  | 3.4<br><sub>-,-,3,2,1</sub> |  | 2.3<br><sub>-,-,1,2,2</sub> |  | 0.6<br><sub>-,-,0,0,0</sub> |  | 0.5 | 0.2 | 1.2 | 12.8 |
| Marcus Sasser (DAL) | 52% | 18.0<br><sub>2,-,2,-,-</sub> | 7.6<br><sub>0,-,0,-,-</sub> |  | 1.4<br><sub>0,-,0,-,-</sub> |  | 2.0<br><sub>0,-,0,-,-</sub> |  | 1.1<br><sub>0,-,0,-,-</sub> |  | 0.6 | 0.1 | 1.1 | 11.0 |
| Moussa Cisse (DAL) | 64% | 14.1<br><sub>10,5,4,2,-</sub> | 4.1<br><sub>3,0,0,0,-</sub> |  | 5.1<br><sub>6,5,0,0,-</sub> |  | 0.4<br><sub>1,0,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.4 | 0.9 | 0.8 | 9.6 |
| Tarik Biberovic (DAL) | 30% | 8.5<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Kevin Durant (HOU) | 99% | 35.6<br><sub>35,30,36,33,-</sub> | 21.9<br><sub>21,26,18,16,-</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>1,6,4,3,-</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 4.5<br><sub>2,3,3,5,-</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>1,3,0,0,-</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.8 | 2.9 | 31.1 |
| Alperen Sengun (HOU) | 93% | 35.4<br><sub>36,32,40,38,34</sub> | 21.9<br><sub>26,27,36,28,17</sub> | 22.5 · –<br><sub>o 46% · u 54%</sub> | 9.6<br><sub>10,11,18,8,10</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 7.4<br><sub>7,7,4,6,9</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 0.7<br><sub>2,1,1,1,0</sub> |  | 1.2 | 0.8 | 3.2 | 38.8 |
| Amen Thompson (HOU) | 98% | 35.1<br><sub>31,30,32,37,38</sub> | 16.4<br><sub>4,20,11,15,15</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 7.2<br><sub>8,4,10,8,7</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 4.2<br><sub>1,3,2,8,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 0.7<br><sub>1,2,0,0,0</sub> |  | 1.4 | 0.6 | 1.9 | 27.8 |
| Jabari Smith Jr. (HOU) | 99% | 32.8<br><sub>12,-,29,33,38</sub> | 14.9<br><sub>6,-,13,13,28</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>4,-,3,5,2</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>1,-,1,0,3</sub> |  | 2.1<br><sub>0,-,2,3,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.9 | 1.1 | 22.7 |
| Fred VanVleet (HOU) | 91% | 31.3<br><sub>34,24,31,30,-</sub> | 12.2<br><sub>22,2,8,8,-</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>3,3,0,2,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 5.5<br><sub>3,2,5,3,-</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>6,0,2,2,-</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4 | 0.5 | 1.3 | 20.4 |
| Marcus Smart (HOU) | 98% | 23.9<br><sub>21,29,16,16,33</sub> | 8.2<br><sub>4,16,0,6,10</sub> |  | 2.5<br><sub>6,5,1,0,3</sub> |  | 2.8<br><sub>2,3,2,2,2</sub> |  | 1.3<br><sub>0,4,0,2,2</sub> |  | 1.1 | 0.5 | 1.5 | 13.5 |
| Reed Sheppard (HOU) | 99% | 21.9<br><sub>20,17,16,23,31</sub> | 10.1<br><sub>6,3,4,23,15</sub> |  | 2.0<br><sub>2,2,1,1,2</sub> |  | 2.4<br><sub>3,3,0,1,5</sub> |  | 1.8<br><sub>2,1,0,7,3</sub> |  | 1.4 | 0.5 | 1.0 | 14.5 |
| Bogdan Bogdanovic (HOU) | 67% | 12.5<br><sub>6,13,5,-,21</sub> | 4.9<br><sub>0,3,0,-,11</sub> |  | 1.5<br><sub>0,3,0,-,2</sub> |  | 1.2<br><sub>0,3,1,-,2</sub> |  | 0.6<br><sub>0,1,0,-,1</sub> |  | 0.5 | 0.1 | 0.6 | 7.6 |
| Isaiah Crawford (HOU) | 80% | 12.4<br><sub>-,5,1,11,21</sub> | 3.5<br><sub>-,0,0,0,3</sub> |  | 2.3<br><sub>-,2,1,0,3</sub> |  | 0.6<br><sub>-,0,0,0,1</sub> |  | 0.3<br><sub>-,0,0,0,1</sub> |  | 0.4 | 0.3 | 0.4 | 6.4 |
| Steven Adams (HOU) | 58% | 11.9<br><sub>-,13,6,13,-</sub> | 3.2<br><sub>-,2,1,2,-</sub> |  | 4.2<br><sub>-,4,2,3,-</sub> |  | 0.7<br><sub>-,0,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.4 | 0.6 | 8.1 |
| Clint Capela (HOU) | 64% | 11.4<br><sub>10,-,-,4,12</sub> | 3.3<br><sub>4,-,-,0,4</sub> |  | 4.5<br><sub>9,-,-,2,11</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.8 | 0.5 | 8.5 |
| Jae'Sean Tate (HOU) | 88% | 8.8<br><sub>6,5,1,4,13</sub> | 2.8<br><sub>0,4,0,2,2</sub> |  | 2.3<br><sub>5,1,0,3,6</sub> |  | 0.7<br><sub>1,0,0,2,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.1 | 0.5 | 5.8 |
| Oscar Tshiebwe (HOU) | 52% | 6.5<br><sub>-,-,1,-,-</sub> | 2.6<br><sub>-,-,0,-,-</sub> |  | 2.6<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.6 |
| Quadir Copeland (HOU) | 52% | 6.2<br><sub>-,5,-,-,-</sub> | 2.5<br><sub>-,3,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 3.4 |
| Bruce Thornton (HOU) | 52% | 5.9<br><sub>-,5,-,-,-</sub> | 3.1<br><sub>-,3,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,1,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |

</details>

<details><summary>if Tari Eason plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Morez Johnson Jr. (DAL) | 99% | 34.5<br><sub>35,31,33,30,27</sub> | 15.5<br><sub>14,16,14,8,9</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 7.9<br><sub>9,13,5,10,6</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>5,2,2,2,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.7<br><sub>0,0,0,0,1</sub> |  | 1.1 | 0.5 | 2.7 | 26.8 |
| Zaccharie Risacher (DAL) | 99% | 33.1<br><sub>33,29,35,20,27</sub> | 15.3<br><sub>15,20,14,3,13</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 5.6<br><sub>5,2,7,2,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 1.9<br><sub>2,2,0,1,1</sub> |  | 1.5<br><sub>1,2,0,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.7 | 1.9 | 22.9 |
| Santi Aldama (DAL) | 99% | 32.2<br><sub>25,19,24,26,32</sub> | 17.8<br><sub>7,6,2,18,24</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>8,3,5,3,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>4,3,2,2,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>1,0,0,3,4</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.5 | 2.4 | 27.9 |
| Naji Marshall (DAL) | 88% | 30.5<br><sub>23,12,-,15,24</sub> | 17.7<br><sub>10,3,-,10,15</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>5,0,-,1,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>2,1,-,1,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.5<br><sub>0,1,-,1,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.7 | 0.2 | 2.6 | 25.4 |
| Max Christie (DAL) | 99% | 29.4<br><sub>12,30,23,22,19</sub> | 14.8<br><sub>3,22,9,11,3</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>2,2,2,3,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>0,3,0,0,2</sub> |  | 2.4<br><sub>0,6,3,3,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.4 | 1.9 | 20.2 |
| Walter Clayton Jr. (DAL) | 99% | 29.4<br><sub>19,17,10,8,9</sub> | 15.8<br><sub>14,3,0,0,1</sub> |  | 3.2<br><sub>0,1,0,0,1</sub> |  | 4.7<br><sub>2,5,2,2,0</sub> |  | 2.0<br><sub>2,1,0,0,0</sub> |  | 1.0 | 0.2 | 2.4 | 23.7 |
| Sergio de Larrea (DAL) | 67% | 26.3<br><sub>-,-,9,9,9</sub> | 9.7<br><sub>-,-,1,2,4</sub> |  | 4.7<br><sub>-,-,3,2,1</sub> |  | 2.9<br><sub>-,-,1,2,2</sub> |  | 0.9<br><sub>-,-,0,0,0</sub> |  | 0.7 | 0.3 | 1.6 | 17.3 |
| Marcus Sasser (DAL) | 52% | 22.5<br><sub>2,-,2,-,-</sub> | 9.8<br><sub>0,-,0,-,-</sub> |  | 1.9<br><sub>0,-,0,-,-</sub> |  | 2.6<br><sub>0,-,0,-,-</sub> |  | 1.5<br><sub>0,-,0,-,-</sub> |  | 0.8 | 0.1 | 1.4 | 14.3 |
| Moussa Cisse (DAL) | 64% | 18.6<br><sub>10,5,4,2,-</sub> | 5.5<br><sub>3,0,0,0,-</sub> |  | 6.8<br><sub>6,5,0,0,-</sub> |  | 0.6<br><sub>1,0,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.6 | 1.1 | 1.1 | 13.0 |
| Tarik Biberovic (DAL) | 30% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Kevin Durant (HOU) | 99% | 33.4<br><sub>35,30,36,33,-</sub> | 21.0<br><sub>21,26,18,16,-</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>1,6,4,3,-</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 4.3<br><sub>2,3,3,5,-</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>1,3,0,0,-</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.8 | 2.7 | 29.7 |
| Alperen Sengun (HOU) | 93% | 33.0<br><sub>36,32,40,38,34</sub> | 20.9<br><sub>26,27,36,28,17</sub> | 22.5 · –<br><sub>o 46% · u 54%</sub> | 9.0<br><sub>10,11,18,8,10</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 7.2<br><sub>7,7,4,6,9</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 0.7<br><sub>2,1,1,1,0</sub> |  | 1.1 | 0.8 | 3.0 | 37.1 |
| Amen Thompson (HOU) | 98% | 32.5<br><sub>31,30,32,37,38</sub> | 15.8<br><sub>4,20,11,15,15</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 6.7<br><sub>8,4,10,8,7</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 4.0<br><sub>1,3,2,8,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 0.7<br><sub>1,2,0,0,0</sub> |  | 1.3 | 0.6 | 1.9 | 26.5 |
| Jabari Smith Jr. (HOU) | 99% | 29.9<br><sub>12,-,29,33,38</sub> | 13.9<br><sub>6,-,13,13,28</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>4,-,3,5,2</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 1.7<br><sub>1,-,1,0,3</sub> |  | 1.9<br><sub>0,-,2,3,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.6 | 0.8 | 1.0 | 21.1 |
| Fred VanVleet (HOU) | 91% | 28.8<br><sub>34,24,31,30,-</sub> | 11.4<br><sub>22,2,8,8,-</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>3,3,0,2,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>3,2,5,3,-</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>6,0,2,2,-</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4 | 0.4 | 1.3 | 19.3 |
| Tari Eason (HOU) | 100% | 21.9<br><sub>28,28,25,-,-</sub> | 9.5<br><sub>13,12,11,-,-</sub> | 8.5 · – | 4.8<br><sub>3,7,7,-,-</sub> | 4.5 | 1.4<br><sub>2,1,1,-,-</sub> |  | 1.0<br><sub>3,3,0,-,-</sub> | 1.5 | 1.1 | 0.8 | 1.2 | 15.8 |
| Marcus Smart (HOU) | 98% | 21.6<br><sub>21,29,16,16,33</sub> | 7.6<br><sub>4,16,0,6,10</sub> |  | 2.3<br><sub>6,5,1,0,3</sub> |  | 2.6<br><sub>2,3,2,2,2</sub> |  | 1.1<br><sub>0,4,0,2,2</sub> |  | 1.0 | 0.4 | 1.4 | 12.5 |
| Reed Sheppard (HOU) | 99% | 19.9<br><sub>20,17,16,23,31</sub> | 9.7<br><sub>6,3,4,23,15</sub> |  | 1.8<br><sub>2,2,1,1,2</sub> |  | 2.4<br><sub>3,3,0,1,5</sub> |  | 1.7<br><sub>2,1,0,7,3</sub> |  | 1.3 | 0.4 | 0.9 | 13.9 |
| Bogdan Bogdanovic (HOU) | 67% | 11.3<br><sub>6,13,5,-,21</sub> | 4.7<br><sub>0,3,0,-,11</sub> |  | 1.4<br><sub>0,3,0,-,2</sub> |  | 1.2<br><sub>0,3,1,-,2</sub> |  | 0.6<br><sub>0,1,0,-,1</sub> |  | 0.4 | 0.1 | 0.5 | 7.2 |
| Steven Adams (HOU) | 58% | 10.0<br><sub>-,13,6,13,-</sub> | 2.8<br><sub>-,2,1,2,-</sub> |  | 3.7<br><sub>-,4,2,3,-</sub> |  | 0.7<br><sub>-,0,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.3 | 0.6 | 7.2 |
| Clint Capela (HOU) | 64% | 9.5<br><sub>10,-,-,4,12</sub> | 2.9<br><sub>4,-,-,0,4</sub> |  | 3.8<br><sub>9,-,-,2,11</sub> |  | 0.6<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.6 | 0.5 | 7.3 |
| Isaiah Crawford (HOU) | 80% | 8.9<br><sub>-,5,1,11,21</sub> | 2.8<br><sub>-,0,0,0,3</sub> |  | 1.7<br><sub>-,2,1,0,3</sub> |  | 0.5<br><sub>-,0,0,0,1</sub> |  | 0.2<br><sub>-,0,0,0,1</sub> |  | 0.3 | 0.3 | 0.3 | 5.0 |
| Jae'Sean Tate (HOU) | 88% | 7.0<br><sub>6,5,1,4,13</sub> | 2.4<br><sub>0,4,0,2,2</sub> |  | 1.9<br><sub>5,1,0,3,6</sub> |  | 0.6<br><sub>1,0,0,2,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.8 |
| Oscar Tshiebwe (HOU) | 52% | 6.1<br><sub>-,-,1,-,-</sub> | 2.7<br><sub>-,-,0,-,-</sub> |  | 2.5<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.7 |
| Quadir Copeland (HOU) | 52% | 5.8<br><sub>-,5,-,-,-</sub> | 2.6<br><sub>-,3,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.1 | 0.1 | 0.5 | 3.5 |
| Bruce Thornton (HOU) | 52% | 5.7<br><sub>-,5,-,-,-</sub> | 3.2<br><sub>-,3,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,1,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |

</details>

<details><summary>if Cooper Flagg plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 100% | 36.7<br><sub>33,37,38,40,37</sub> | 29.6<br><sub>48,29,39,41,39</sub> |  | 7.1<br><sub>7,8,7,7,11</sub> |  | 8.4<br><sub>8,7,15,15,10</sub> |  | 1.7<br><sub>2,3,2,0,5</sub> |  | 1.8 | 1.1 | 4.2 | 45.1 |
| Morez Johnson Jr. (DAL) | 99% | 32.2<br><sub>35,31,33,30,27</sub> | 12.4<br><sub>14,16,14,8,9</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 7.2<br><sub>9,13,5,10,6</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>5,2,2,2,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.4<br><sub>0,0,0,0,1</sub> |  | 1.1 | 0.5 | 2.0 | 22.3 |
| Zaccharie Risacher (DAL) | 99% | 31.6<br><sub>33,29,35,20,27</sub> | 12.7<br><sub>15,20,14,3,13</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>5,2,7,2,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 1.5<br><sub>2,2,0,1,1</sub> |  | 1.3<br><sub>1,2,0,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.7 | 1.5 | 19.3 |
| Santi Aldama (DAL) | 99% | 30.5<br><sub>25,19,24,26,32</sub> | 14.4<br><sub>7,6,2,18,24</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 6.1<br><sub>8,3,5,3,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>4,3,2,2,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>1,0,0,3,4</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.5 | 1.7 | 23.3 |
| Naji Marshall (DAL) | 88% | 28.8<br><sub>23,12,-,15,24</sub> | 14.1<br><sub>10,3,-,10,15</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>5,0,-,1,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>2,1,-,1,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.2<br><sub>0,1,-,1,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.6 | 0.1 | 1.9 | 20.9 |
| Max Christie (DAL) | 99% | 27.0<br><sub>12,30,23,22,19</sub> | 11.2<br><sub>3,22,9,11,3</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>2,2,2,3,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>0,3,0,0,2</sub> |  | 2.0<br><sub>0,6,3,3,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.7 | 0.4 | 1.1 | 15.7 |
| Walter Clayton Jr. (DAL) | 99% | 21.8<br><sub>19,17,10,8,9</sub> | 8.9<br><sub>14,3,0,0,1</sub> |  | 2.4<br><sub>0,1,0,0,1</sub> |  | 3.2<br><sub>2,5,2,2,0</sub> |  | 1.3<br><sub>2,1,0,0,0</sub> |  | 0.7 | 0.2 | 1.5 | 14.6 |
| Sergio de Larrea (DAL) | 67% | 19.0<br><sub>-,-,9,9,9</sub> | 6.0<br><sub>-,-,1,2,4</sub> |  | 3.4<br><sub>-,-,3,2,1</sub> |  | 1.9<br><sub>-,-,1,2,2</sub> |  | 0.5<br><sub>-,-,0,0,0</sub> |  | 0.5 | 0.2 | 0.8 | 11.2 |
| Marcus Sasser (DAL) | 52% | 16.9<br><sub>2,-,2,-,-</sub> | 6.3<br><sub>0,-,0,-,-</sub> |  | 1.3<br><sub>0,-,0,-,-</sub> |  | 1.8<br><sub>0,-,0,-,-</sub> |  | 0.9<br><sub>0,-,0,-,-</sub> |  | 0.6 | 0.1 | 0.8 | 9.4 |
| Moussa Cisse (DAL) | 64% | 13.7<br><sub>10,5,4,2,-</sub> | 3.5<br><sub>3,0,0,0,-</sub> |  | 5.0<br><sub>6,5,0,0,-</sub> |  | 0.4<br><sub>1,0,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.9 | 0.6 | 8.8 |
| Tarik Biberovic (DAL) | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Kevin Durant (HOU) | 99% | 35.5<br><sub>35,30,36,33,-</sub> | 22.0<br><sub>21,26,18,16,-</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>1,6,4,3,-</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 4.5<br><sub>2,3,3,5,-</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>1,3,0,0,-</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.8 | 2.9 | 31.2 |
| Alperen Sengun (HOU) | 93% | 35.3<br><sub>36,32,40,38,34</sub> | 21.8<br><sub>26,27,36,28,17</sub> | 22.5 · –<br><sub>o 46% · u 54%</sub> | 9.5<br><sub>10,11,18,8,10</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 7.4<br><sub>7,7,4,6,9</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 0.7<br><sub>2,1,1,1,0</sub> |  | 1.2 | 0.8 | 3.2 | 38.7 |
| Amen Thompson (HOU) | 98% | 35.1<br><sub>31,30,32,37,38</sub> | 16.3<br><sub>4,20,11,15,15</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 7.2<br><sub>8,4,10,8,7</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 4.2<br><sub>1,3,2,8,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 0.7<br><sub>1,2,0,0,0</sub> |  | 1.4 | 0.7 | 1.9 | 27.7 |
| Jabari Smith Jr. (HOU) | 99% | 32.7<br><sub>12,-,29,33,38</sub> | 14.9<br><sub>6,-,13,13,28</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>4,-,3,5,2</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>1,-,1,0,3</sub> |  | 2.1<br><sub>0,-,2,3,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.9 | 1.1 | 22.7 |
| Fred VanVleet (HOU) | 91% | 31.2<br><sub>34,24,31,30,-</sub> | 12.2<br><sub>22,2,8,8,-</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>3,3,0,2,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 5.5<br><sub>3,2,5,3,-</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>6,0,2,2,-</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4 | 0.5 | 1.3 | 20.4 |
| Marcus Smart (HOU) | 98% | 24.0<br><sub>21,29,16,16,33</sub> | 8.3<br><sub>4,16,0,6,10</sub> |  | 2.5<br><sub>6,5,1,0,3</sub> |  | 2.8<br><sub>2,3,2,2,2</sub> |  | 1.3<br><sub>0,4,0,2,2</sub> |  | 1.1 | 0.5 | 1.5 | 13.6 |
| Reed Sheppard (HOU) | 99% | 22.0<br><sub>20,17,16,23,31</sub> | 10.1<br><sub>6,3,4,23,15</sub> |  | 2.0<br><sub>2,2,1,1,2</sub> |  | 2.5<br><sub>3,3,0,1,5</sub> |  | 1.8<br><sub>2,1,0,7,3</sub> |  | 1.4 | 0.5 | 1.0 | 14.6 |
| Bogdan Bogdanovic (HOU) | 67% | 12.6<br><sub>6,13,5,-,21</sub> | 4.9<br><sub>0,3,0,-,11</sub> |  | 1.5<br><sub>0,3,0,-,2</sub> |  | 1.2<br><sub>0,3,1,-,2</sub> |  | 0.7<br><sub>0,1,0,-,1</sub> |  | 0.5 | 0.1 | 0.6 | 7.6 |
| Isaiah Crawford (HOU) | 80% | 12.4<br><sub>-,5,1,11,21</sub> | 3.5<br><sub>-,0,0,0,3</sub> |  | 2.3<br><sub>-,2,1,0,3</sub> |  | 0.6<br><sub>-,0,0,0,1</sub> |  | 0.3<br><sub>-,0,0,0,1</sub> |  | 0.4 | 0.3 | 0.4 | 6.4 |
| Steven Adams (HOU) | 58% | 11.9<br><sub>-,13,6,13,-</sub> | 3.2<br><sub>-,2,1,2,-</sub> |  | 4.2<br><sub>-,4,2,3,-</sub> |  | 0.7<br><sub>-,0,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.4 | 0.6 | 8.1 |
| Clint Capela (HOU) | 64% | 11.4<br><sub>10,-,-,4,12</sub> | 3.3<br><sub>4,-,-,0,4</sub> |  | 4.5<br><sub>9,-,-,2,11</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.7 | 0.5 | 8.4 |
| Jae'Sean Tate (HOU) | 88% | 8.8<br><sub>6,5,1,4,13</sub> | 2.8<br><sub>0,4,0,2,2</sub> |  | 2.3<br><sub>5,1,0,3,6</sub> |  | 0.7<br><sub>1,0,0,2,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.8 |
| Oscar Tshiebwe (HOU) | 52% | 6.4<br><sub>-,-,1,-,-</sub> | 2.6<br><sub>-,-,0,-,-</sub> |  | 2.5<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.6 |
| Quadir Copeland (HOU) | 52% | 6.3<br><sub>-,5,-,-,-</sub> | 2.6<br><sub>-,3,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 3.5 |
| Bruce Thornton (HOU) | 52% | 6.0<br><sub>-,5,-,-,-</sub> | 3.1<br><sub>-,3,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,1,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |

</details>


### BOS @ UTA
Out: Ace Bailey (UTA), Josh Green (UTA), Jaxson Hayes (UTA), Jusuf Nurkic (UTA), Darryn Peterson (UTA)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Josh Okogie REB under 3.5 | BOS @ UTA | draftkings | 2.02 | 2.00 | 1.64 | 61.0% | 46.3% | 50.0% | +1.1% | +23.1% | 0.3% |
| Jaren Jackson Jr. PTS over 12.5 (13+) | BOS @ UTA | draftkings | 1.97 | 1.97 | 1.67 | 60.0% | 47.6% | 50.8% | +0.1% | +18.2% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.9–107.0 | BOS 78% | 1.28 / 4.56 | UTA +10.5 | 224.5 | UTA +8.5 covers 43%; o225.5 49% |
| Expected (weighted by chance each plays) | 119.6–107.5 | BOS 81% | 1.24 / 5.18 | UTA +11.5 | 227.5 | UTA +8.5 covers 40%; o225.5 54% |
| if Jayson Tatum plays | 120.6–108.3 | BOS 81% | 1.24 / 5.20 | UTA +12.5 | 228.5 | UTA +8.5 covers 39%; o225.5 57% |
| if Mitchell Robinson plays | 118.2–107.0 | BOS 79% | 1.27 / 4.71 | UTA +11.5 | 225.5 | UTA +8.5 covers 42%; o225.5 49% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | Questionable | 55% | 35.2 | 28.7 | 7.6 | 6.7 | 3.2 | 1.6 | 0.6 | 3.0 | 43.0 | full tables below |
| Mitchell Robinson (BOS) | Questionable | 55% | 20.9 | 5.8 | 7.8 | 1.0 | 0.0 | 1.0 | 1.2 | 0.9 | 14.6 | full tables below |
| Chucky Hepburn (UTA) | Questionable | 55% | 12.6 | 0.4 | 1.4 | 1.9 | 0.0 | 0.4 | 0.2 | 0.6 | 3.7 | small |
| Devin Carter (BOS) | Doubtful | 20% | 8.9 | 4.0 | 1.8 | 1.2 | 0.3 | 0.5 | 0.1 | 0.6 | 6.9 | small |

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Paul George | 91% | 33.3<br><sub>32,43,25,35,33</sub> | 21.9<br><sub>30,21,6,20,25</sub> | 21.5 · –<br><sub>o 46% · u 54%</sub> | 5.4<br><sub>4,3,3,8,5</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 4.5<br><sub>2,1,2,6,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 3.1<br><sub>6,3,2,4,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.2 | 0.4 | 2.6 | 31.9 |
| Derrick White | 98% | 32.6<br><sub>36,38,23,33,28</sub> | 17.8<br><sub>16,15,20,12,5</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>5,9,6,3,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.8<br><sub>7,6,2,7,2</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>3,1,2,2,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.9 | 1.5 | 27.9 |
| Payton Pritchard | 91% | 32.2<br><sub>31,30,27,34,35</sub> | 19.7<br><sub>12,11,19,28,27</sub> | 18.5 · –<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>2,4,2,3,5</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 5.3<br><sub>4,2,6,5,3</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 2.8<br><sub>2,1,3,7,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 0.9 | 0.2 | 1.7 | 28.7 |
| Neemias Queta | 99% | 26.3<br><sub>-,27,28,23,20</sub> | 13.3<br><sub>-,17,15,16,11</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 9.0<br><sub>-,16,9,7,5</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>-,2,3,1,0</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.4<br><sub>-,3,1,0,1</sub> |  | 0.7 | 1.2 | 1.6 | 25.0 |
| Sam Hauser | 99% | 24.6<br><sub>13,16,15,17,18</sub> | 9.8<br><sub>3,0,3,6,6</sub> |  | 3.7<br><sub>0,2,1,2,3</sub> |  | 1.7<br><sub>4,2,0,1,0</sub> |  | 2.0<br><sub>1,0,1,2,2</sub> |  | 0.7 | 0.3 | 0.4 | 15.2 |
| Baylor Scheierman | 91% | 24.5<br><sub>18,28,16,16,26</sub> | 10.2<br><sub>2,6,13,7,5</sub> |  | 5.7<br><sub>9,4,4,4,8</sub> |  | 2.2<br><sub>1,1,1,4,0</sub> |  | 1.6<br><sub>0,2,3,1,1</sub> |  | 0.9 | 0.2 | 1.1 | 18.2 |
| Jordan Walsh | 97% | 17.6<br><sub>19,15,19,18,7</sub> | 6.7<br><sub>2,7,10,8,2</sub> |  | 4.0<br><sub>4,6,7,3,4</sub> |  | 0.8<br><sub>1,2,1,1,0</sub> |  | 0.9<br><sub>0,1,2,2,0</sub> |  | 0.7 | 0.4 | 0.4 | 11.5 |
| Luka Garza | 77% | 16.3<br><sub>20,-,7,5,5</sub> | 7.6<br><sub>6,-,10,3,3</sub> |  | 3.7<br><sub>3,-,5,1,0</sub> |  | 1.6<br><sub>0,-,1,1,0</sub> |  | 0.8<br><sub>2,-,1,1,1</sub> |  | 0.4 | 0.5 | 0.6 | 12.8 |
| Hugo Gonzalez | 96% | 15.7<br><sub>9,4,12,5,9</sub> | 5.2<br><sub>0,0,3,2,5</sub> |  | 3.4<br><sub>5,0,0,1,2</sub> |  | 0.8<br><sub>0,0,0,0,0</sub> |  | 0.6<br><sub>0,0,1,0,1</sub> |  | 0.6 | 0.4 | 0.6 | 9.4 |
| Mike Conley | 43% | 14.4<br><sub>-,-,7,-,-</sub> | 5.4<br><sub>-,-,0,-,-</sub> |  | 1.7<br><sub>-,-,1,-,-</sub> |  | 2.8<br><sub>-,-,2,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.7 | 0.2 | 0.7 | 9.8 |
| Ron Harper Jr. | 58% | 12.4<br><sub>-,-,7,-,1</sub> | 4.7<br><sub>-,-,0,-,0</sub> |  | 1.5<br><sub>-,-,1,-,1</sub> |  | 0.7<br><sub>-,-,1,-,0</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.5 | 0.2 | 0.3 | 6.9 |
| Chris Cenac Jr. | 52% | 10.1<br><sub>-,-,5,-,4</sub> | 3.7<br><sub>-,-,2,-,0</sub> |  | 3.0<br><sub>-,-,2,-,1</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.4 | 0.2 | 0.5 | 7.2 |
| Dillon Mitchell | 52% | 8.9<br><sub>-,-,7,-,-</sub> | 7.2<br><sub>-,-,0,-,-</sub> |  | 2.1<br><sub>-,-,3,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.2 | 0.4 | 9.8 |
| Amari Williams | 35% | 6.9<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.4 | 4.1 |

</details>

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 35.8<br><sub>36,37,35,38,37</sub> | 21.4<br><sub>21,17,17,21,19</sub> | 17.5 · –<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>6,6,3,1,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 8.3<br><sub>12,17,8,14,11</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>2,1,2,1,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.2 | 3.6 | 33.2 |
| Lauri Markkanen | 99% | 35.4<br><sub>35,40,37,38,35</sub> | 20.8<br><sub>20,30,19,25,24</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 6.8<br><sub>9,5,8,4,8</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>2,1,2,3,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 3.3<br><sub>3,7,3,6,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.5 | 1.9 | 29.6 |
| Svi Mykhailiuk | 91% | 27.4<br><sub>22,22,21,28,27</sub> | 10.0<br><sub>3,6,6,10,23</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>3,1,0,3,6</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>3,3,0,1,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 2.0<br><sub>1,2,2,2,7</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.5 | 0.2 | 1.0 | 15.0 |
| Jaren Jackson Jr. | 98% | 26.3<br><sub>21,19,22,21,20</sub> | 15.1<br><sub>10,8,15,7,8</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>7,5,4,7,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>2,1,1,5,2</sub> |  | 1.4<br><sub>0,0,2,1,0</sub> |  | 0.9 | 0.9 | 2.0 | 22.2 |
| Brice Sensabaugh | 99% | 25.8<br><sub>19,24,21,10,22</sub> | 13.0<br><sub>9,8,7,0,14</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>2,2,1,2,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>0,0,3,0,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.2<br><sub>1,2,1,0,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.2 | 1.4 | 18.9 |
| Mo Bamba | 48% | 22.8<br><sub>-,-,-,-,28</sub> | 6.9<br><sub>-,-,-,-,6</sub> |  | 7.1<br><sub>-,-,-,-,12</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.5 | 1.2 | 0.9 | 15.1 |
| Cam Thomas | 98% | 21.5<br><sub>12,13,24,24,12</sub> | 11.7<br><sub>5,16,18,18,5</sub> | 13.5 · –<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>1,4,2,2,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 3.1<br><sub>0,1,5,4,0</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.3<br><sub>1,2,2,0,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.5 | 0.1 | 1.4 | 17.1 |
| Josh Okogie | 99% | 19.7<br><sub>14,17,15,10,16</sub> | 5.5<br><sub>0,3,3,5,0</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>4,3,5,4,0</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>0,1,1,1,0</sub> |  | 0.7<br><sub>0,1,1,1,0</sub> | 1.5<br><sub>o 30% · u 70%</sub> | 0.9 | 0.3 | 0.8 | 9.8 |
| Isaiah Collier | 67% | 17.6<br><sub>-,-,6,10,12</sub> | 7.3<br><sub>-,-,4,7,0</sub> |  | 2.4<br><sub>-,-,1,2,1</sub> |  | 4.2<br><sub>-,-,1,4,3</sub> |  | 0.5<br><sub>-,-,0,0,0</sub> |  | 0.6 | 0.2 | 1.3 | 14.0 |
| Kyle Filipowski | 48% | 14.9<br><sub>-,-,-,4,-</sub> | 7.0<br><sub>-,-,-,0,-</sub> |  | 4.8<br><sub>-,-,-,1,-</sub> |  | 1.5<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.2 | 0.9 | 13.3 |
| Harrison Ingram | 23% | 11.7<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 1.4 |
| Jonas Aidoo | 28% | 11.0<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 6.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 7.1 |

</details>

<details><summary>if Jayson Tatum plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | 100% | 35.2<br><sub>36,41,30,34,35</sub> | 28.7<br><sub>35,26,30,22,24</sub> | 27.5 · – | 7.6<br><sub>9,6,4,4,6</sub> | 7.5 | 6.7<br><sub>4,4,9,7,10</sub> | 7.5 | 3.2<br><sub>4,2,5,2,2</sub> | 3.5 | 1.6 | 0.6 | 3.0 | 43.0 |
| Paul George (BOS) | 91% | 31.9<br><sub>32,43,25,35,33</sub> | 18.4<br><sub>30,21,6,20,25</sub> | 21.5 · –<br><sub>o 46% · u 54%</sub> | 5.0<br><sub>4,3,3,8,5</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 3.7<br><sub>2,1,2,6,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>6,3,2,4,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.1 | 0.4 | 1.9 | 27.1 |
| Derrick White (BOS) | 98% | 31.7<br><sub>36,38,23,33,28</sub> | 14.4<br><sub>16,15,20,12,5</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>5,9,6,3,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 4.8<br><sub>7,6,2,7,2</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>3,1,2,2,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.8 | 1.2 | 23.2 |
| Payton Pritchard (BOS) | 91% | 30.6<br><sub>31,30,27,34,35</sub> | 15.7<br><sub>12,11,19,28,27</sub> | 18.5 · –<br><sub>o 46% · u 54%</sub> | 3.3<br><sub>2,4,2,3,5</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 4.4<br><sub>4,2,6,5,3</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 2.4<br><sub>2,1,3,7,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 0.8 | 0.2 | 1.3 | 23.4 |
| Neemias Queta (BOS) | 99% | 23.9<br><sub>-,27,28,23,20</sub> | 11.1<br><sub>-,17,15,16,11</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 7.8<br><sub>-,16,9,7,5</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>-,2,3,1,0</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.3<br><sub>-,3,1,0,1</sub> |  | 0.7 | 1.2 | 1.2 | 21.0 |
| Baylor Scheierman (BOS) | 91% | 21.5<br><sub>18,28,16,16,26</sub> | 8.0<br><sub>2,6,13,7,5</sub> |  | 4.9<br><sub>9,4,4,4,8</sub> |  | 1.7<br><sub>1,1,1,4,0</sub> |  | 1.2<br><sub>0,2,3,1,1</sub> |  | 0.8 | 0.1 | 0.8 | 14.6 |
| Sam Hauser (BOS) | 99% | 19.2<br><sub>13,16,15,17,18</sub> | 6.7<br><sub>3,0,3,6,6</sub> |  | 2.8<br><sub>0,2,1,2,3</sub> |  | 1.2<br><sub>4,2,0,1,0</sub> |  | 1.2<br><sub>1,0,1,2,2</sub> |  | 0.5 | 0.2 | 0.3 | 10.7 |
| Jordan Walsh (BOS) | 97% | 13.9<br><sub>19,15,19,18,7</sub> | 5.1<br><sub>2,7,10,8,2</sub> |  | 3.1<br><sub>4,6,7,3,4</sub> |  | 0.6<br><sub>1,2,1,1,0</sub> |  | 0.6<br><sub>0,1,2,2,0</sub> |  | 0.5 | 0.3 | 0.3 | 8.7 |
| Luka Garza (BOS) | 77% | 12.0<br><sub>20,-,7,5,5</sub> | 5.4<br><sub>6,-,10,3,3</sub> |  | 2.7<br><sub>3,-,5,1,0</sub> |  | 1.0<br><sub>0,-,1,1,0</sub> |  | 0.5<br><sub>2,-,1,1,1</sub> |  | 0.3 | 0.3 | 0.4 | 9.1 |
| Hugo Gonzalez (BOS) | 96% | 11.9<br><sub>9,4,12,5,9</sub> | 3.7<br><sub>0,0,3,2,5</sub> |  | 2.5<br><sub>5,0,0,1,2</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.3<br><sub>0,0,1,0,1</sub> |  | 0.5 | 0.3 | 0.4 | 6.8 |
| Mike Conley (BOS) | 43% | 11.0<br><sub>-,-,7,-,-</sub> | 3.7<br><sub>-,-,0,-,-</sub> |  | 1.3<br><sub>-,-,1,-,-</sub> |  | 2.0<br><sub>-,-,2,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.6 | 0.1 | 0.5 | 7.0 |
| Ron Harper Jr. (BOS) | 58% | 8.1<br><sub>-,-,7,-,1</sub> | 3.1<br><sub>-,-,0,-,0</sub> |  | 1.0<br><sub>-,-,1,-,1</sub> |  | 0.4<br><sub>-,-,1,-,0</sub> |  | 0.3<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.1 | 0.2 | 4.5 |
| Chris Cenac Jr. (BOS) | 52% | 6.3<br><sub>-,-,5,-,4</sub> | 2.5<br><sub>-,-,2,-,0</sub> |  | 1.9<br><sub>-,-,2,-,1</sub> |  | 0.3<br><sub>-,-,0,-,0</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.8 |
| Dillon Mitchell (BOS) | 52% | 6.3<br><sub>-,-,7,-,-</sub> | 5.0<br><sub>-,-,0,-,-</sub> |  | 1.6<br><sub>-,-,3,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.8 |
| Amari Williams (BOS) | 35% | 5.2<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.3 | 3.2 |
| Keyonte George (UTA) | 99% | 35.7<br><sub>36,37,35,38,37</sub> | 21.3<br><sub>21,17,17,21,19</sub> | 17.5 · –<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>6,6,3,1,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 8.3<br><sub>12,17,8,14,11</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>2,1,2,1,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.2 | 3.6 | 33.3 |
| Lauri Markkanen (UTA) | 99% | 35.4<br><sub>35,40,37,38,35</sub> | 21.0<br><sub>20,30,19,25,24</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 6.8<br><sub>9,5,8,4,8</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>2,1,2,3,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 3.3<br><sub>3,7,3,6,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.5 | 1.9 | 29.8 |
| Svi Mykhailiuk (UTA) | 91% | 27.4<br><sub>22,22,21,28,27</sub> | 10.1<br><sub>3,6,6,10,23</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>3,1,0,3,6</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>3,3,0,1,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 2.1<br><sub>1,2,2,2,7</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.5 | 0.2 | 1.0 | 15.1 |
| Jaren Jackson Jr. (UTA) | 98% | 26.2<br><sub>21,19,22,21,20</sub> | 15.2<br><sub>10,8,15,7,8</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>7,5,4,7,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>2,1,1,5,2</sub> |  | 1.4<br><sub>0,0,2,1,0</sub> |  | 0.9 | 0.9 | 2.0 | 22.3 |
| Brice Sensabaugh (UTA) | 99% | 25.8<br><sub>19,24,21,10,22</sub> | 13.1<br><sub>9,8,7,0,14</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>2,2,1,2,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>0,0,3,0,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.2<br><sub>1,2,1,0,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.2 | 1.4 | 19.0 |
| Mo Bamba (UTA) | 48% | 22.8<br><sub>-,-,-,-,28</sub> | 6.9<br><sub>-,-,-,-,6</sub> |  | 7.1<br><sub>-,-,-,-,12</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.5 | 1.1 | 0.9 | 15.1 |
| Cam Thomas (UTA) | 98% | 21.5<br><sub>12,13,24,24,12</sub> | 11.8<br><sub>5,16,18,18,5</sub> | 13.5 · –<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>1,4,2,2,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 3.1<br><sub>0,1,5,4,0</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.3<br><sub>1,2,2,0,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.4 | 0.1 | 1.4 | 17.1 |
| Josh Okogie (UTA) | 99% | 19.8<br><sub>14,17,15,10,16</sub> | 5.6<br><sub>0,3,3,5,0</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>4,3,5,4,0</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>0,1,1,1,0</sub> |  | 0.7<br><sub>0,1,1,1,0</sub> | 1.5<br><sub>o 30% · u 70%</sub> | 0.9 | 0.3 | 0.8 | 9.9 |
| Isaiah Collier (UTA) | 67% | 17.6<br><sub>-,-,6,10,12</sub> | 7.3<br><sub>-,-,4,7,0</sub> |  | 2.4<br><sub>-,-,1,2,1</sub> |  | 4.2<br><sub>-,-,1,4,3</sub> |  | 0.5<br><sub>-,-,0,0,0</sub> |  | 0.6 | 0.2 | 1.3 | 14.0 |
| Kyle Filipowski (UTA) | 48% | 14.8<br><sub>-,-,-,4,-</sub> | 7.0<br><sub>-,-,-,0,-</sub> |  | 4.7<br><sub>-,-,-,1,-</sub> |  | 1.5<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.2 | 0.9 | 13.2 |
| Harrison Ingram (UTA) | 23% | 11.7<br><sub>-,-,-,-,-</sub> | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 1.5 |
| Jonas Aidoo (UTA) | 28% | 10.9<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 6.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 7.2 |

</details>

<details><summary>if Mitchell Robinson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Paul George (BOS) | 91% | 32.4<br><sub>32,43,25,35,33</sub> | 21.9<br><sub>30,21,6,20,25</sub> | 21.5 · –<br><sub>o 46% · u 54%</sub> | 5.1<br><sub>4,3,3,8,5</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 4.5<br><sub>2,1,2,6,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 3.1<br><sub>6,3,2,4,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.2 | 0.4 | 2.5 | 31.4 |
| Derrick White (BOS) | 98% | 31.8<br><sub>36,38,23,33,28</sub> | 17.8<br><sub>16,15,20,12,5</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>5,9,6,3,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.5<br><sub>7,6,2,7,2</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>3,1,2,2,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.8 | 1.6 | 27.5 |
| Payton Pritchard (BOS) | 91% | 31.3<br><sub>31,30,27,34,35</sub> | 19.4<br><sub>12,11,19,28,27</sub> | 18.5 · –<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>2,4,2,3,5</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 5.2<br><sub>4,2,6,5,3</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 2.7<br><sub>2,1,3,7,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 0.9 | 0.1 | 1.8 | 28.0 |
| Neemias Queta (BOS) | 99% | 24.4<br><sub>-,27,28,23,20</sub> | 12.4<br><sub>-,17,15,16,11</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 8.1<br><sub>-,16,9,7,5</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>-,2,3,1,0</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.4<br><sub>-,3,1,0,1</sub> |  | 0.6 | 1.1 | 1.5 | 23.0 |
| Baylor Scheierman (BOS) | 91% | 23.0<br><sub>18,28,16,16,26</sub> | 9.7<br><sub>2,6,13,7,5</sub> |  | 5.2<br><sub>9,4,4,4,8</sub> |  | 2.1<br><sub>1,1,1,4,0</sub> |  | 1.5<br><sub>0,2,3,1,1</sub> |  | 0.9 | 0.1 | 1.1 | 17.0 |
| Sam Hauser (BOS) | 99% | 22.3<br><sub>13,16,15,17,18</sub> | 9.1<br><sub>3,0,3,6,6</sub> |  | 3.3<br><sub>0,2,1,2,3</sub> |  | 1.6<br><sub>4,2,0,1,0</sub> |  | 1.7<br><sub>1,0,1,2,2</sub> |  | 0.6 | 0.2 | 0.5 | 14.0 |
| Mitchell Robinson (BOS) | 100% | 20.9<br><sub>26,24,14,20,19</sub> | 5.8<br><sub>12,4,0,10,2</sub> |  | 7.8<br><sub>11,11,6,6,7</sub> |  | 1.0<br><sub>4,0,1,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.2 | 0.9 | 14.6 |
| Jordan Walsh (BOS) | 97% | 15.6<br><sub>19,15,19,18,7</sub> | 6.1<br><sub>2,7,10,8,2</sub> |  | 3.4<br><sub>4,6,7,3,4</sub> |  | 0.8<br><sub>1,2,1,1,0</sub> |  | 0.7<br><sub>0,1,2,2,0</sub> |  | 0.6 | 0.3 | 0.4 | 10.2 |
| Hugo Gonzalez (BOS) | 96% | 13.5<br><sub>9,4,12,5,9</sub> | 4.3<br><sub>0,0,3,2,5</sub> |  | 2.9<br><sub>5,0,0,1,2</sub> |  | 0.7<br><sub>0,0,0,0,0</sub> |  | 0.5<br><sub>0,0,1,0,1</sub> |  | 0.5 | 0.3 | 0.6 | 7.9 |
| Luka Garza (BOS) | 77% | 12.7<br><sub>20,-,7,5,5</sub> | 6.2<br><sub>6,-,10,3,3</sub> |  | 2.9<br><sub>3,-,5,1,0</sub> |  | 1.2<br><sub>0,-,1,1,0</sub> |  | 0.6<br><sub>2,-,1,1,1</sub> |  | 0.3 | 0.3 | 0.5 | 10.3 |
| Mike Conley (BOS) | 43% | 12.1<br><sub>-,-,7,-,-</sub> | 4.5<br><sub>-,-,0,-,-</sub> |  | 1.3<br><sub>-,-,1,-,-</sub> |  | 2.4<br><sub>-,-,2,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.6 | 0.1 | 0.6 | 8.3 |
| Ron Harper Jr. (BOS) | 58% | 9.9<br><sub>-,-,7,-,1</sub> | 3.9<br><sub>-,-,0,-,0</sub> |  | 1.2<br><sub>-,-,1,-,1</sub> |  | 0.6<br><sub>-,-,1,-,0</sub> |  | 0.5<br><sub>-,-,0,-,0</sub> |  | 0.4 | 0.2 | 0.3 | 5.6 |
| Chris Cenac Jr. (BOS) | 52% | 8.3<br><sub>-,-,5,-,4</sub> | 3.2<br><sub>-,-,2,-,0</sub> |  | 2.5<br><sub>-,-,2,-,1</sub> |  | 0.5<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.2 | 0.6 | 6.2 |
| Dillon Mitchell (BOS) | 52% | 7.9<br><sub>-,-,7,-,-</sub> | 6.6<br><sub>-,-,0,-,-</sub> |  | 1.9<br><sub>-,-,3,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 9.0 |
| Amari Williams (BOS) | 35% | 6.0<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 3.6 |
| Keyonte George (UTA) | 99% | 35.9<br><sub>36,37,35,38,37</sub> | 21.3<br><sub>21,17,17,21,19</sub> | 17.5 · –<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>6,6,3,1,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 8.3<br><sub>12,17,8,14,11</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>2,1,2,1,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.2 | 3.6 | 33.2 |
| Lauri Markkanen (UTA) | 99% | 35.4<br><sub>35,40,37,38,35</sub> | 20.8<br><sub>20,30,19,25,24</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 6.8<br><sub>9,5,8,4,8</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>2,1,2,3,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 3.3<br><sub>3,7,3,6,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.4 | 1.9 | 29.7 |
| Svi Mykhailiuk (UTA) | 91% | 27.4<br><sub>22,22,21,28,27</sub> | 10.0<br><sub>3,6,6,10,23</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>3,1,0,3,6</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>3,3,0,1,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 2.1<br><sub>1,2,2,2,7</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.5 | 0.2 | 1.0 | 15.0 |
| Jaren Jackson Jr. (UTA) | 98% | 26.2<br><sub>21,19,22,21,20</sub> | 15.0<br><sub>10,8,15,7,8</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>7,5,4,7,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>2,1,1,5,2</sub> |  | 1.4<br><sub>0,0,2,1,0</sub> |  | 0.9 | 0.9 | 2.0 | 22.1 |
| Brice Sensabaugh (UTA) | 99% | 25.8<br><sub>19,24,21,10,22</sub> | 13.0<br><sub>9,8,7,0,14</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>2,2,1,2,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>0,0,3,0,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.2<br><sub>1,2,1,0,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.2 | 1.4 | 18.9 |
| Mo Bamba (UTA) | 48% | 22.8<br><sub>-,-,-,-,28</sub> | 6.8<br><sub>-,-,-,-,6</sub> |  | 7.1<br><sub>-,-,-,-,12</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.5 | 1.2 | 0.9 | 15.0 |
| Cam Thomas (UTA) | 98% | 21.6<br><sub>12,13,24,24,12</sub> | 11.8<br><sub>5,16,18,18,5</sub> | 13.5 · –<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>1,4,2,2,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 3.1<br><sub>0,1,5,4,0</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.3<br><sub>1,2,2,0,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.4 | 0.1 | 1.4 | 17.1 |
| Josh Okogie (UTA) | 99% | 19.8<br><sub>14,17,15,10,16</sub> | 5.6<br><sub>0,3,3,5,0</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>4,3,5,4,0</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>0,1,1,1,0</sub> |  | 0.7<br><sub>0,1,1,1,0</sub> | 1.5<br><sub>o 30% · u 70%</sub> | 0.9 | 0.3 | 0.7 | 9.9 |
| Isaiah Collier (UTA) | 67% | 17.6<br><sub>-,-,6,10,12</sub> | 7.3<br><sub>-,-,4,7,0</sub> |  | 2.4<br><sub>-,-,1,2,1</sub> |  | 4.2<br><sub>-,-,1,4,3</sub> |  | 0.5<br><sub>-,-,0,0,0</sub> |  | 0.6 | 0.2 | 1.3 | 13.9 |
| Kyle Filipowski (UTA) | 48% | 14.8<br><sub>-,-,-,4,-</sub> | 7.0<br><sub>-,-,-,0,-</sub> |  | 4.8<br><sub>-,-,-,1,-</sub> |  | 1.5<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.2 | 0.9 | 13.3 |
| Harrison Ingram (UTA) | 23% | 11.6<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 1.4 |
| Jonas Aidoo (UTA) | 28% | 11.1<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 6.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 7.2 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2027-01-01/`._
