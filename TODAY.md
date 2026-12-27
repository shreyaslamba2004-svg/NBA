# NBA model · Sun 27 Dec 2026 (US date)

Updated **Mon 28 Dec, 08:03 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-27/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brayden Burries AST over 5.5 (6+) | MIL @ ORL | draftkings | 9.30 | 7.47 | 4.03 | 24.8% | 10.1% | 13.4% | +24.6% | +131.1% | 0.7% |
| Brayden Burries AST over 7.5 (8+) | MIL @ ORL | draftkings | 28.00 | 23.31 | 13.22 | 7.6% | 3.3% | 4.3% | +20.2% | +111.8% | 0.2% |
| Ryan Rollins AST over 9.5 (10+) | MIL @ ORL | draftkings | 17.00 | 14.64 | 8.79 | 11.4% | 5.5% | 6.8% | +16.1% | +93.4% | 0.2% |
| Grayson Allen PTS over 29.5 (30+) | CHA @ MIA | draftkings | 19.60 | 17.30 | 10.79 | 9.3% | 4.8% | 5.8% | +13.4% | +81.6% | 0.2% |
| Jarrett Allen REB over 13.5 (14+) | WAS @ CLE | draftkings | 10.80 | 9.53 | 5.95 | 16.8% | 8.6% | 10.5% | +13.3% | +81.4% | 0.3% |
| Grayson Allen PA over 34.5 (35+) | CHA @ MIA | draftkings | 18.80 | 16.67 | 10.48 | 9.5% | 5.0% | 6.0% | +12.9% | +79.3% | 0.2% |
| Grayson Allen PA over 29.5 (30+) | CHA @ MIA | draftkings | 9.20 | 8.16 | 5.15 | 19.4% | 10.2% | 12.2% | +12.7% | +78.6% | 0.4% |
| Giannis Antetokounmpo PTS over 44.5 (45+) | CHA @ MIA | draftkings | 25.00 | 22.17 | 14.02 | 7.1% | 3.7% | 4.5% | +12.6% | +78.3% | 0.1% |
| VJ Edgecombe AST over 9.5 (10+) | PHI @ LAC | draftkings | 26.00 | 23.20 | 14.81 | 6.8% | 3.6% | 4.3% | +12.0% | +75.5% | 0.1% |
| Brayden Burries REB over 9.5 (10+) | MIL @ ORL | draftkings | 13.00 | 11.63 | 7.44 | 13.4% | 7.2% | 8.6% | +11.8% | +74.7% | 0.2% |
| Jarrett Allen REB over 15.5 (16+) | WAS @ CLE | draftkings | 21.00 | 18.87 | 12.18 | 8.2% | 4.5% | 5.3% | +11.3% | +72.4% | 0.1% |
| Grayson Allen PRA over 39.5 (40+) | CHA @ MIA | draftkings | 20.00 | 17.99 | 11.63 | 8.6% | 4.7% | 5.6% | +11.2% | +71.9% | 0.1% |
| Grayson Allen PRA over 34.5 (35+) | CHA @ MIA | draftkings | 10.00 | 9.03 | 5.87 | 17.0% | 9.3% | 11.1% | +10.8% | +70.2% | 0.3% |
| Ryan Rollins AST over 7.5 (8+) | MIL @ ORL | draftkings | 6.30 | 5.69 | 3.71 | 27.0% | 14.8% | 17.6% | +10.8% | +70.0% | 0.5% |
| De'Andre Hunter AST over 3.5 (4+) | UTA @ SAC | draftkings | 8.10 | 7.32 | 4.78 | 20.9% | 11.5% | 13.7% | +10.7% | +69.6% | 0.4% |
| IND to win | IND @ DEN | draftkings | 4.96 | 4.51 | 4.43 | 22.6% | 22.1% | 22.1% | +9.9% | +11.9% | 0.6% |
| Grayson Allen PTS over 24.5 (25+) | CHA @ MIA | draftkings | 8.30 | 7.57 | 5.03 | 19.9% | 11.3% | 13.2% | +9.6% | +65.0% | 0.3% |
| Anthony Davis AST over 5.5 (6+) | WAS @ CLE | draftkings | 12.80 | 11.68 | 7.76 | 12.9% | 7.3% | 8.6% | +9.6% | +64.9% | 0.2% |
| Stephen Curry PRA over 54.5 (55+) | MIN @ GSW | draftkings | 17.20 | 15.72 | 10.50 | 9.5% | 5.4% | 6.4% | +9.4% | +63.8% | 0.1% |
| Brayden Burries REB over 7.5 (8+) | MIL @ ORL | draftkings | 5.06 | 4.67 | 3.17 | 31.5% | 18.5% | 21.4% | +8.4% | +59.6% | 0.5% |
| Donovan Mitchell PRA over 54.5 (55+) | WAS @ CLE | draftkings | 21.00 | 19.46 | 13.31 | 7.5% | 4.5% | 5.1% | +8.0% | +57.8% | 0.1% |
| Domantas Sabonis AST over 7.5 (8+) | UTA @ SAC | draftkings | 11.40 | 10.58 | 7.27 | 13.8% | 8.2% | 9.4% | +7.8% | +56.7% | 0.2% |
| Andrew Nembhard AST over 15.5 (16+) | IND @ DEN | draftkings | 26.00 | 24.15 | 16.67 | 6.0% | 3.6% | 4.1% | +7.6% | +56.0% | 0.1% |
| Jarrett Allen REB over 11.5 (12+) | WAS @ CLE | draftkings | 4.99 | 4.66 | 3.23 | 30.9% | 18.7% | 21.5% | +7.2% | +54.3% | 0.4% |
| Grayson Allen PRA over 29.5 (30+) | CHA @ MIA | draftkings | 4.88 | 4.55 | 3.17 | 31.6% | 19.1% | 22.0% | +7.2% | +54.1% | 0.5% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ryan Rollins AST over 6.5 (7+) | MIL @ ORL | draftkings | 3.82 | 3.62 | 2.59 | 38.6% | 24.5% | 27.7% | +5.6% | +47.3% | 0.5% |

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Keaton Wagler PRA under 22.5 | PHI @ LAC | draftkings | 1.92 | Darius Garland | 70.5% | 85.0% | +7.5% |
| Keaton Wagler PTS under 14.5 | PHI @ LAC | draftkings | 2.00 | Darius Garland | 68.2% | 81.1% | +7.4% |
| Luke Kornet PRA under 15.5 | ATL @ SAS | draftkings | 1.93 | Stephon Castle | 71.9% | 85.7% | +7.3% |
| Luke Kornet PR under 13.5 | ATL @ SAS | draftkings | 1.89 | Stephon Castle | 73.5% | 85.5% | +6.8% |
| Keaton Wagler PA under 18.5 | PHI @ LAC | draftkings | 1.85 | Darius Garland | 72.2% | 86.0% | +6.6% |
| Tyrese Maxey AST over 5.5 (6+) | PHI @ LAC | draftkings | 2.84 | Joel Embiid | 54.6% | 42.0% | +5.6% |
| Keaton Wagler PR under 19.5 | PHI @ LAC | draftkings | 1.82 | Darius Garland | 71.6% | 84.0% | +5.5% |
| Quentin Grimes PTS under 18.5 | MEM @ LAL | draftkings | 1.92 | Luka Doncic | 71.3% | 90.9% | +5.1% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brayden Burries AST over 3.5 (4+) | MIL @ ORL | draftkings | 2.80 | 2.57 | 1.73 | 57.6% | 33.4% | 38.9% | +8.8% | +61.4% | 1.2% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| WAS @ CLE | Mon 28 Dec 10:00 | 109.2–120.2 | WAS 21% | 4.68 / 1.27 | CLE -10.5 | 229.5 | CLE -10.5 covers 51%; o227.5 54% |
| CHA @ MIA | Mon 28 Dec 10:00 | 109.0–116.9 | CHA 29% | 3.47 / 1.41 | MIA -7.5 | 225.5 | MIA -10.5 covers 42%; o216.5 70% |
| BKN @ NYK | Mon 28 Dec 10:00 | 105.9–113.0 | BKN 31% | 3.27 / 1.44 | NYK -7.5 | 218.5 | NYK -10.5 covers 40%; o212.5 63% |
| MIL @ ORL | Mon 28 Dec 10:00 | 103.1–112.0 | MIL 27% | 3.76 / 1.36 | ORL -8.5 | 214.5 | ORL -8.5 covers 51%; o221.5 36% |
| UTA @ SAC | Mon 28 Dec 10:00 | 119.8–117.4 | UTA 57% | 1.77 / 2.31 | SAC +2.5 | 237.5 | SAC +2.5 covers 49%; o234.5 56% |
| POR @ DET | Mon 28 Dec 11:00 | 109.0–113.8 | POR 37% | 2.73 / 1.58 | DET -4.5 | 222.5 | DET -1.5 covers 61%; o218.5 59% |
| ATL @ SAS | Mon 28 Dec 11:00 | 107.4–109.6 | ATL 44% | 2.30 / 1.77 | SAS -2.5 | 216.5 | SAS -3.5 covers 47%; o218.5 46% |
| IND @ DEN | Mon 28 Dec 12:00 | 110.6–122.4 | IND 21% | 4.86 / 1.26 | DEN -11.5 | 232.5 | DEN -11.5 covers 51%; o231.5 53% |
| MIN @ GSW | Mon 28 Dec 12:30 | 111.5–116.2 | MIN 37% | 2.70 / 1.59 | GSW -4.5 | 227.5 | GSW +1.5 covers 66%; o230.5 44% |
| PHI @ LAC | Mon 28 Dec 13:00 | 111.3–107.1 | PHI 62% | 1.62 / 2.61 | LAC +4.5 | 218.5 | LAC +9.5 covers 65%; o220.5 45% |
| MEM @ LAL | Mon 28 Dec 13:00 | 111.7–113.6 | MEM 44% | 2.25 / 1.80 | LAL -2.5 | 225.5 | LAL -2.5 covers 49%; o222.5 56% |

### WAS @ CLE
Out: Norchad Omier (CLE), Nae'Qwan Tomlin (CLE), Jaylon Tyson (CLE), Justin Champagnie (WAS), Kyshawn George (WAS), Tristan Vukcevic (WAS), Jamir Watkins (WAS)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.2–120.2 | WAS 21% | 4.68 / 1.27 | CLE -10.5 | 229.5 | CLE -10.5 covers 51%; o227.5 54% |
| Expected (weighted by chance each plays) | 109.3–119.8 | WAS 22% | 4.51 / 1.29 | CLE -10.5 | 228.5 | CLE -10.5 covers 50%; o227.5 53% |
| if Will Riley plays | 109.4–119.9 | WAS 22% | 4.45 / 1.29 | CLE -10.5 | 229.5 | CLE -10.5 covers 50%; o227.5 53% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Will Riley (WAS) | Questionable | 55% | 27.3 | 10.8 | 3.1 | 1.9 | 1.3 | 0.9 | 0.2 | 1.1 | 15.8 | full tables below |

<details><summary>WAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Dybantsa | 99% | 36.7<br><sub>36,37,35,33,34</sub> | 19.2<br><sub>18,10,23,18,25</sub> | 19.5 · –<br><sub>o 46% · u 54%</sub> | 6.8<br><sub>6,9,6,5,3</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 4.0<br><sub>2,6,5,4,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>3,0,1,1,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.5 | 2.6 | 30.1 |
| Anthony Davis | 99% | 36.4<br><sub>-,35,33,-,-</sub> | 25.9<br><sub>-,23,15,-,-</sub> | 23.5 · –<br><sub>o 49% · u 51%</sub> | 11.8<br><sub>-,9,16,-,-</sub> | 10.5<br><sub>o 55% · u 45%</sub> | 3.3<br><sub>-,3,1,-,-</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.6<br><sub>-,0,1,-,-</sub> |  | 1.3 | 1.6 | 2.3 | 41.0 |
| Trae Young | 99% | 35.9<br><sub>33,37,34,33,34</sub> | 19.6<br><sub>13,21,12,19,13</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>2,3,4,3,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 9.8<br><sub>10,9,11,6,10</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>2,5,1,2,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.2 | 3.2 | 32.4 |
| Alex Sarr | 99% | 31.0<br><sub>29,28,27,31,32</sub> | 13.4<br><sub>18,11,12,9,24</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 7.0<br><sub>5,9,5,4,10</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>2,2,1,2,0</sub> |  | 1.6<br><sub>3,2,2,3,4</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9 | 1.7 | 1.4 | 22.6 |
| Bilal Coulibaly | 99% | 26.4<br><sub>20,17,26,25,19</sub> | 8.2<br><sub>6,2,8,15,0</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>4,2,2,6,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>0,1,0,2,4</sub> |  | 1.0<br><sub>0,0,1,3,0</sub> |  | 1.1 | 0.7 | 1.0 | 13.7 |
| Tre Johnson | 99% | 22.4<br><sub>20,-,13,24,23</sub> | 9.6<br><sub>9,-,3,15,13</sub> |  | 2.2<br><sub>3,-,2,3,2</sub> |  | 1.4<br><sub>2,-,0,3,2</sub> |  | 1.6<br><sub>2,-,1,3,3</sub> |  | 0.6 | 0.1 | 0.9 | 13.2 |
| Bub Carrington | 86% | 18.2<br><sub>6,15,4,6,23</sub> | 6.2<br><sub>3,8,0,0,9</sub> |  | 2.0<br><sub>1,2,1,1,2</sub> |  | 2.1<br><sub>1,0,0,0,5</sub> |  | 1.0<br><sub>1,2,0,0,3</sub> |  | 0.5 | 0.1 | 1.0 | 10.4 |
| Khris Middleton | 76% | 16.6<br><sub>16,13,6,9,-</sub> | 5.1<br><sub>5,2,0,0,-</sub> |  | 2.3<br><sub>0,3,1,1,-</sub> |  | 1.4<br><sub>2,0,0,0,-</sub> |  | 0.5<br><sub>1,0,0,0,-</sub> |  | 0.6 | 0.1 | 0.9 | 8.8 |
| Deandre Ayton | 58% | 16.4<br><sub>20,-,-,17,15</sub> | 5.0<br><sub>8,-,-,4,8</sub> |  | 5.1<br><sub>11,-,-,5,5</sub> |  | 0.7<br><sub>0,-,-,1,2</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.5 | 0.7 | 10.8 |
| John Ukomadu | 48% | 15.1<br><sub>-,-,-,-,17</sub> | 5.0<br><sub>-,-,-,-,7</sub> |  | 3.5<br><sub>-,-,-,-,6</sub> |  | 1.2<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.5 | 0.8 | 9.7 |
| Anthony Gill | 16% | 11.8<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 6.8 |
| Tre Mann | 38% | 9.0<br><sub>-,3,-,-,-</sub> | 3.0<br><sub>-,3,-,-,-</sub> |  | 1.3<br><sub>-,0,-,-,-</sub> |  | 0.9<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,1,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 5.2 |
| Felix Okpara | 52% | 8.5<br><sub>-,-,-,-,2</sub> | 2.4<br><sub>-,-,-,-,0</sub> |  | 1.9<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.3 | 0.4 | 4.8 |

</details>

<details><summary>CLE players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| James Harden | 99% | 34.9<br><sub>33,36,34,35,36</sub> | 20.6<br><sub>26,13,22,17,26</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>4,7,4,2,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 7.7<br><sub>7,7,8,7,11</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 2.9<br><sub>4,3,2,3,5</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.5 | 3.2 | 33.0 |
| Donovan Mitchell | 99% | 34.8<br><sub>34,35,37,35,34</sub> | 26.8<br><sub>18,26,28,18,21</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>3,3,2,4,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.5<br><sub>7,3,4,7,6</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.9<br><sub>3,2,5,2,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.7 | 0.3 | 2.8 | 36.9 |
| Evan Mobley | 99% | 33.7<br><sub>35,29,36,36,33</sub> | 18.1<br><sub>24,12,13,22,14</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 9.7<br><sub>12,6,9,12,10</sub> | 8.5<br><sub>o 54% · u 46%</sub> | 3.7<br><sub>2,4,1,3,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>3,0,2,4,0</sub> |  | 0.9 | 1.3 | 1.6 | 31.6 |
| Jarrett Allen | 98% | 29.0<br><sub>28,28,27,32,26</sub> | 14.7<br><sub>14,12,11,11,19</sub> | 12.5 · –<br><sub>o 54% · u 46%</sub> | 9.8<br><sub>7,7,5,11,11</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>3,2,0,5,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.4 | 1.1 | 26.5 |
| Sam Merrill | 99% | 28.0<br><sub>30,32,22,34,30</sub> | 10.0<br><sub>12,6,6,26,8</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>3,3,3,2,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>2,5,4,2,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>4,2,2,8,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.2 | 0.7 | 15.5 |
| Peyton Watson | 98% | 26.4<br><sub>18,30,26,-,25</sub> | 12.0<br><sub>7,17,16,-,13</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 4.3<br><sub>4,3,3,-,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>1,0,1,-,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2<br><sub>1,2,0,-,1</sub> |  | 0.9 | 1.1 | 1.4 | 18.2 |
| Meleek Thomas | 99% | 20.1<br><sub>18,23,20,18,20</sub> | 8.9<br><sub>8,16,5,5,5</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>2,3,2,4,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>0,2,0,3,1</sub> |  | 1.4<br><sub>2,3,1,1,1</sub> |  | 0.8 | 0.2 | 0.9 | 13.0 |
| Craig Porter Jr. | 80% | 18.0<br><sub>17,14,26,29,20</sub> | 4.4<br><sub>11,2,6,0,8</sub> |  | 3.8<br><sub>3,2,7,8,3</sub> |  | 3.2<br><sub>3,2,8,3,3</sub> |  | 0.3<br><sub>1,0,1,0,2</sub> |  | 0.9 | 0.5 | 1.0 | 11.4 |
| Thomas Bryant | 84% | 14.7<br><sub>15,13,12,17,15</sub> | 7.5<br><sub>5,5,12,8,11</sub> |  | 4.3<br><sub>2,2,3,2,6</sub> |  | 0.7<br><sub>2,0,2,0,0</sub> |  | 0.9<br><sub>1,0,4,2,2</sub> |  | 0.4 | 0.4 | 0.5 | 12.6 |
| Tyrese Proctor | 52% | 10.1<br><sub>3,-,-,-,-</sub> | 3.9<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>2,-,-,-,-</sub> |  | 1.1<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 6.4 |
| Mario Hezonja | 38% | 9.2<br><sub>3,-,-,-,-</sub> | 4.0<br><sub>3,-,-,-,-</sub> |  | 2.6<br><sub>0,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 7.4 |
| Khalifa Diop | 48% | 5.4<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 4.0 |

</details>

<details><summary>if Will Riley plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| James Harden (CLE) | 99% | 34.8<br><sub>33,36,34,35,36</sub> | 20.6<br><sub>26,13,22,17,26</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>4,7,4,2,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 7.7<br><sub>7,7,8,7,11</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 2.9<br><sub>4,3,2,3,5</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.5 | 3.2 | 33.0 |
| Donovan Mitchell (CLE) | 99% | 34.8<br><sub>34,35,37,35,34</sub> | 26.6<br><sub>18,26,28,18,21</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>3,3,2,4,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.5<br><sub>7,3,4,7,6</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.9<br><sub>3,2,5,2,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.7 | 0.3 | 2.7 | 36.8 |
| Evan Mobley (CLE) | 99% | 33.7<br><sub>35,29,36,36,33</sub> | 18.1<br><sub>24,12,13,22,14</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 9.6<br><sub>12,6,9,12,10</sub> | 8.5<br><sub>o 54% · u 46%</sub> | 3.7<br><sub>2,4,1,3,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>3,0,2,4,0</sub> |  | 0.9 | 1.3 | 1.7 | 31.4 |
| Jarrett Allen (CLE) | 98% | 29.0<br><sub>28,28,27,32,26</sub> | 14.7<br><sub>14,12,11,11,19</sub> | 12.5 · –<br><sub>o 54% · u 46%</sub> | 9.8<br><sub>7,7,5,11,11</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>3,2,0,5,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.4 | 1.1 | 26.5 |
| Sam Merrill (CLE) | 99% | 28.0<br><sub>30,32,22,34,30</sub> | 10.1<br><sub>12,6,6,26,8</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>3,3,3,2,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>2,5,4,2,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>4,2,2,8,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.2 | 0.7 | 15.6 |
| Peyton Watson (CLE) | 98% | 26.4<br><sub>18,30,26,-,25</sub> | 12.1<br><sub>7,17,16,-,13</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 4.3<br><sub>4,3,3,-,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>1,0,1,-,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2<br><sub>1,2,0,-,1</sub> |  | 0.9 | 1.1 | 1.4 | 18.2 |
| Meleek Thomas (CLE) | 99% | 20.2<br><sub>18,23,20,18,20</sub> | 9.0<br><sub>8,16,5,5,5</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>2,3,2,4,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>0,2,0,3,1</sub> |  | 1.4<br><sub>2,3,1,1,1</sub> |  | 0.8 | 0.2 | 0.9 | 13.1 |
| Craig Porter Jr. (CLE) | 80% | 18.1<br><sub>17,14,26,29,20</sub> | 4.4<br><sub>11,2,6,0,8</sub> |  | 3.8<br><sub>3,2,7,8,3</sub> |  | 3.2<br><sub>3,2,8,3,3</sub> |  | 0.3<br><sub>1,0,1,0,2</sub> |  | 0.9 | 0.5 | 1.0 | 11.4 |
| Thomas Bryant (CLE) | 84% | 14.7<br><sub>15,13,12,17,15</sub> | 7.5<br><sub>5,5,12,8,11</sub> |  | 4.3<br><sub>2,2,3,2,6</sub> |  | 0.7<br><sub>2,0,2,0,0</sub> |  | 0.9<br><sub>1,0,4,2,2</sub> |  | 0.4 | 0.4 | 0.5 | 12.6 |
| Tyrese Proctor (CLE) | 52% | 10.1<br><sub>3,-,-,-,-</sub> | 3.8<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>2,-,-,-,-</sub> |  | 1.1<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 6.3 |
| Mario Hezonja (CLE) | 38% | 9.2<br><sub>3,-,-,-,-</sub> | 3.9<br><sub>3,-,-,-,-</sub> |  | 2.6<br><sub>0,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 7.3 |
| Khalifa Diop (CLE) | 48% | 5.5<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 4.0 |
| AJ Dybantsa (WAS) | 99% | 35.8<br><sub>36,37,35,33,34</sub> | 18.2<br><sub>18,10,23,18,25</sub> | 19.5 · –<br><sub>o 46% · u 54%</sub> | 6.9<br><sub>6,9,6,5,3</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 3.8<br><sub>2,6,5,4,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>3,0,1,1,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.5 | 2.4 | 28.9 |
| Anthony Davis (WAS) | 99% | 35.7<br><sub>-,35,33,-,-</sub> | 24.1<br><sub>-,23,15,-,-</sub> | 23.5 · –<br><sub>o 49% · u 51%</sub> | 11.7<br><sub>-,9,16,-,-</sub> | 10.5<br><sub>o 55% · u 45%</sub> | 3.3<br><sub>-,3,1,-,-</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.6<br><sub>-,0,1,-,-</sub> |  | 1.2 | 1.5 | 2.1 | 39.1 |
| Trae Young (WAS) | 99% | 34.6<br><sub>33,37,34,33,34</sub> | 18.9<br><sub>13,21,12,19,13</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>2,3,4,3,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 9.5<br><sub>10,9,11,6,10</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>2,5,1,2,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.2 | 3.1 | 31.2 |
| Alex Sarr (WAS) | 99% | 28.8<br><sub>29,28,27,31,32</sub> | 12.2<br><sub>18,11,12,9,24</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>5,9,5,4,10</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>2,2,1,2,0</sub> |  | 1.5<br><sub>3,2,2,3,4</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.8 | 1.5 | 1.3 | 20.9 |
| Will Riley (WAS) | 100% | 27.3<br><sub>28,22,26,26,42</sub> | 10.8<br><sub>10,4,13,6,24</sub> |  | 3.1<br><sub>2,1,4,1,9</sub> |  | 1.9<br><sub>1,0,2,3,2</sub> |  | 1.3<br><sub>2,0,1,1,4</sub> |  | 0.9 | 0.2 | 1.1 | 15.8 |
| Bilal Coulibaly (WAS) | 99% | 22.7<br><sub>20,17,26,25,19</sub> | 7.0<br><sub>6,2,8,15,0</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>4,2,2,6,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>0,1,0,2,4</sub> |  | 0.8<br><sub>0,0,1,3,0</sub> |  | 1.0 | 0.6 | 0.9 | 11.7 |
| Tre Johnson (WAS) | 99% | 18.9<br><sub>20,-,13,24,23</sub> | 8.0<br><sub>9,-,3,15,13</sub> |  | 1.9<br><sub>3,-,2,3,2</sub> |  | 1.1<br><sub>2,-,0,3,2</sub> |  | 1.2<br><sub>2,-,1,3,3</sub> |  | 0.5 | 0.1 | 0.8 | 11.0 |
| Bub Carrington (WAS) | 86% | 14.8<br><sub>6,15,4,6,23</sub> | 5.0<br><sub>3,8,0,0,9</sub> |  | 1.7<br><sub>1,2,1,1,2</sub> |  | 1.8<br><sub>1,0,0,0,5</sub> |  | 0.7<br><sub>1,2,0,0,3</sub> |  | 0.4 | 0.1 | 0.8 | 8.5 |
| Deandre Ayton (WAS) | 58% | 14.2<br><sub>20,-,-,17,15</sub> | 4.4<br><sub>8,-,-,4,8</sub> |  | 4.5<br><sub>11,-,-,5,5</sub> |  | 0.7<br><sub>0,-,-,1,2</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.4 | 0.6 | 9.6 |
| Khris Middleton (WAS) | 76% | 13.2<br><sub>16,13,6,9,-</sub> | 4.0<br><sub>5,2,0,0,-</sub> |  | 1.8<br><sub>0,3,1,1,-</sub> |  | 1.2<br><sub>2,0,0,0,-</sub> |  | 0.4<br><sub>1,0,0,0,-</sub> |  | 0.5 | 0.1 | 0.8 | 7.0 |
| John Ukomadu (WAS) | 48% | 12.5<br><sub>-,-,-,-,17</sub> | 4.5<br><sub>-,-,-,-,7</sub> |  | 2.9<br><sub>-,-,-,-,6</sub> |  | 0.9<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.4 | 0.7 | 8.3 |
| Anthony Gill (WAS) | 16% | 8.8<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.1 |
| Felix Okpara (WAS) | 52% | 6.7<br><sub>-,-,-,-,2</sub> | 2.2<br><sub>-,-,-,-,0</sub> |  | 1.5<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.0 |
| Tre Mann (WAS) | 38% | 6.6<br><sub>-,3,-,-,-</sub> | 2.5<br><sub>-,3,-,-,-</sub> |  | 1.0<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,1,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.1 |

</details>


### CHA @ MIA
Out: Moussa Diabate (CHA), Kon Knueppel (CHA), Naz Reid (CHA), Coby White (CHA)

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Miller | 99% | 34.2<br><sub>17,38,31,39,36</sub> | 24.9<br><sub>7,18,14,35,19</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 5.6<br><sub>5,2,5,3,5</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>4,4,3,3,7</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.3<br><sub>1,2,2,4,2</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.5 | 3.0 | 35.0 |
| Grayson Allen | 99% | 30.5<br><sub>36,39,36,8,-</sub> | 18.2<br><sub>28,8,22,0,-</sub> | 14.5 · –<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>1,4,6,1,-</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 4.2<br><sub>4,2,4,1,-</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>5,0,5,0,-</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.2 | 1.9 | 26.0 |
| Dennis Schroder | 93% | 30.4<br><sub>23,16,18,26,33</sub> | 13.6<br><sub>6,2,6,19,20</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>1,0,6,3,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 5.4<br><sub>6,4,3,4,5</sub> | 5.5<br><sub>o 44% · u 55%</sub> | 1.5<br><sub>2,0,0,3,3</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.1 | 2.4 | 22.4 |
| Ryan Kalkbrenner | 99% | 28.1<br><sub>26,17,26,31,26</sub> | 8.5<br><sub>16,4,10,7,3</sub> | 8.5 · –<br><sub>o 44% · u 56%</sub> | 8.4<br><sub>13,6,7,9,5</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>1,0,2,6,4</sub> |  | 0.1<br><sub>0,0,0,0,1</sub> |  | 0.7 | 1.5 | 1.5 | 19.2 |
| Christian Anderson | 99% | 27.7<br><sub>25,14,18,23,26</sub> | 12.4<br><sub>16,2,7,2,6</sub> |  | 3.3<br><sub>3,3,4,2,1</sub> |  | 4.0<br><sub>4,1,2,6,1</sub> |  | 2.0<br><sub>4,0,2,0,2</sub> |  | 0.8 | 0.3 | 1.7 | 19.8 |
| Grant Williams | 98% | 27.3<br><sub>29,13,11,26,24</sub> | 10.8<br><sub>11,5,0,20,3</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>4,1,1,1,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>1,0,0,1,1</sub> |  | 1.7<br><sub>3,1,0,3,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.8 | 0.6 | 1.2 | 17.1 |
| Sion James | 72% | 22.4<br><sub>14,-,-,9,20</sub> | 6.6<br><sub>4,-,-,4,15</sub> |  | 3.7<br><sub>2,-,-,1,2</sub> |  | 2.3<br><sub>1,-,-,3,1</sub> |  | 0.8<br><sub>1,-,-,0,3</sub> |  | 0.7 | 0.2 | 0.9 | 12.7 |
| Hannes Steinbach | 64% | 20.5<br><sub>-,-,-,14,16</sub> | 7.2<br><sub>-,-,-,6,6</sub> |  | 7.2<br><sub>-,-,-,4,5</sub> |  | 0.9<br><sub>-,-,-,1,0</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.6 | 0.9 | 15.2 |
| Royce O'Neale | 38% | 20.2<br><sub>-,-,-,-,14</sub> | 6.7<br><sub>-,-,-,-,8</sub> |  | 3.6<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 1.1<br><sub>-,-,-,-,2</sub> |  | 0.6 | 0.3 | 0.7 | 11.7 |
| Tidjane Salaun | 88% | 19.8<br><sub>18,12,15,15,12</sub> | 7.7<br><sub>12,6,10,6,0</sub> |  | 4.7<br><sub>3,2,2,2,4</sub> |  | 1.0<br><sub>3,1,0,0,2</sub> |  | 1.2<br><sub>4,2,2,2,0</sub> |  | 0.6 | 0.4 | 0.8 | 13.4 |
| Liam McNeeley | 48% | 11.8<br><sub>-,-,-,1,-</sub> | 4.5<br><sub>-,-,-,0,-</sub> |  | 2.3<br><sub>-,-,-,0,-</sub> |  | 0.8<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 7.6 |
| PJ Hall | 25% | 11.1<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 3.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.5 | 0.8 | 8.5 |
| Michael Ajayi | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 6.0 |
| Kylan Boswell | 35% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |

</details>

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bam Adebayo | 99% | 33.8<br><sub>36,34,36,28,22</sub> | 19.4<br><sub>18,30,24,4,10</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 8.4<br><sub>10,15,8,6,7</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>4,2,0,7,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>2,2,0,0,0</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 1.3 | 0.7 | 1.6 | 31.1 |
| Davion Mitchell | 91% | 32.7<br><sub>-,32,33,32,20</sub> | 12.9<br><sub>-,9,14,12,4</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>-,4,3,2,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 7.8<br><sub>-,9,9,9,2</sub> | 7.5<br><sub>o 46% · u 53%</sub> | 1.4<br><sub>-,0,1,1,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.2 | 2.1 | 23.5 |
| Giannis Antetokounmpo | 96% | 32.1<br><sub>32,33,29,25,28</sub> | 27.0<br><sub>30,33,24,28,21</sub> | 25.5 · –<br><sub>o 50% · u 50%</sub> | 11.4<br><sub>14,10,9,9,7</sub> | 11.5<br><sub>o 45% · u 55%</sub> | 5.0<br><sub>6,6,4,3,1</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 0.7<br><sub>0,1,1,2,2</sub> |  | 1.0 | 1.1 | 2.9 | 43.4 |
| Pelle Larsson | 98% | 25.1<br><sub>26,30,33,24,18</sub> | 10.2<br><sub>18,8,20,11,4</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>3,4,10,0,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.5<br><sub>3,0,2,4,0</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9<br><sub>1,1,2,2,0</sub> |  | 0.7 | 0.2 | 1.2 | 15.6 |
| Klay Thompson | 98% | 23.3<br><sub>27,27,30,23,19</sub> | 11.7<br><sub>14,11,18,14,2</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>4,2,1,3,2</sub> |  | 1.6<br><sub>1,1,2,1,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>4,3,4,3,0</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 0.6 | 0.5 | 0.8 | 15.4 |
| Andrew Wiggins | 80% | 19.8<br><sub>-,-,18,14,27</sub> | 7.7<br><sub>-,-,5,7,9</sub> |  | 2.4<br><sub>-,-,1,1,3</sub> |  | 1.2<br><sub>-,-,3,1,0</sub> |  | 1.0<br><sub>-,-,1,1,1</sub> |  | 0.6 | 0.5 | 0.7 | 11.4 |
| Ryan Conwell | 99% | 17.6<br><sub>20,24,15,13,18</sub> | 7.1<br><sub>9,3,3,8,3</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>2,0,1,1,2</sub> |  | 1.2<br><sub>3,0,4,0,4</sub> |  | 1.1<br><sub>3,1,1,2,1</sub> |  | 0.6 | 0.1 | 0.8 | 9.8 |
| Bobby Portis | 99% | 15.7<br><sub>14,19,19,16,20</sub> | 7.0<br><sub>2,6,8,2,8</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 4.0<br><sub>2,9,4,4,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>2,1,1,1,2</sub> |  | 0.9<br><sub>0,1,2,0,2</sub> |  | 0.4 | 0.3 | 0.5 | 11.9 |
| Nikola Jovic | 91% | 15.4<br><sub>23,25,22,17,18</sub> | 5.8<br><sub>5,15,10,4,5</sub> |  | 2.5<br><sub>5,4,2,2,0</sub> |  | 1.7<br><sub>4,5,4,0,2</sub> |  | 0.8<br><sub>1,3,2,1,1</sub> |  | 0.4 | 0.3 | 0.7 | 10.1 |
| Dru Smith | 64% | 12.8<br><sub>26,-,-,7,24</sub> | 3.5<br><sub>4,-,-,0,7</sub> |  | 1.8<br><sub>2,-,-,0,4</sub> |  | 1.9<br><sub>4,-,-,2,4</sub> |  | 0.2<br><sub>0,-,-,0,1</sub> |  | 1.0 | 0.2 | 0.7 | 7.2 |
| Tim Hardaway Jr. | 58% | 11.7<br><sub>19,16,-,10,10</sub> | 5.3<br><sub>14,4,-,13,6</sub> |  | 1.3<br><sub>5,2,-,2,0</sub> |  | 0.6<br><sub>1,1,-,1,0</sub> |  | 0.7<br><sub>2,0,-,3,2</sub> |  | 0.3 | 0.1 | 0.3 | 7.2 |
| Myron Gardner | 72% | 9.8<br><sub>13,-,5,16,8</sub> | 3.3<br><sub>3,-,2,5,6</sub> |  | 2.0<br><sub>2,-,2,2,1</sub> |  | 0.6<br><sub>1,-,0,1,0</sub> |  | 0.3<br><sub>1,-,0,1,2</sub> |  | 0.4 | 0.2 | 0.4 | 5.9 |
| Simone Fontecchio | 58% | 7.3<br><sub>2,-,-,7,4</sub> | 3.2<br><sub>0,-,-,0,0</sub> |  | 1.2<br><sub>0,-,-,2,1</sub> |  | 0.5<br><sub>0,-,-,0,0</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 5.0 |
| Keshad Johnson | 52% | 5.9<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Nick Richards | 52% | 5.7<br><sub>1,-,-,7,4</sub> | 2.4<br><sub>0,-,-,2,0</sub> |  | 1.7<br><sub>0,-,-,2,1</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.1 | 0.2 | 0.4 | 4.4 |
| Vladislav Goldin | 26% | 5.2<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.3 | 3.5 |
| Tre Donaldson | 43% | 5.2<br><sub>2,-,-,-,-</sub> | 2.5<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.6 | 3.1 |

</details>


### BKN @ NYK
Out: Mohamed Diawara (NYK), Miles McBride (NYK), Chaney Johnson (BKN), Drake Powell (BKN), Ben Saraf (BKN), Nolan Traore (BKN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trey Murphy III 3PM under 2.5 | BKN @ NYK | draftkings | 2.13 | 2.12 | 1.72 | 58.2% | 43.9% | 47.1% | +0.3% | +23.9% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 105.9–113.0 | BKN 31% | 3.27 / 1.44 | NYK -7.5 | 218.5 | NYK -10.5 covers 40%; o212.5 63% |
| Expected (weighted by chance each plays) | 105.8–113.3 | BKN 29% | 3.43 / 1.41 | NYK -7.5 | 219.5 | NYK -10.5 covers 42%; o212.5 64% |
| if Landry Shamet plays | 105.7–113.5 | BKN 29% | 3.49 / 1.40 | NYK -7.5 | 219.5 | NYK -10.5 covers 42%; o212.5 64% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Landry Shamet (NYK) | Questionable | 55% | 23.7 | 9.7 | 2.0 | 1.6 | 1.8 | 0.7 | 0.1 | 0.7 | 13.3 | full tables below |

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 32.6<br><sub>37,38,22,39,39</sub> | 19.1<br><sub>24,15,10,19,33</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 6.5<br><sub>9,8,5,14,9</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>3,8,1,5,3</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>3,2,1,0,3</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.2 | 3.0 | 29.4 |
| Trey Murphy III | 99% | 31.3<br><sub>35,33,-,35,35</sub> | 15.4<br><sub>13,22,-,13,27</sub> | 17.5 · –<br><sub>o 45% · u 55%</sub> | 4.2<br><sub>5,0,-,7,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>2,2,-,1,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>3,5,-,3,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.4 | 1.3 | 21.9 |
| Mikel Brown Jr. | 99% | 28.5<br><sub>32,32,-,36,31</sub> | 14.9<br><sub>20,20,-,12,23</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>2,8,-,1,6</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>4,4,-,5,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.2<br><sub>4,4,-,2,5</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.1 | 2.2 | 21.1 |
| Day'Ron Sharpe | 99% | 25.3<br><sub>27,27,-,24,29</sub> | 8.8<br><sub>9,11,-,7,6</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 7.7<br><sub>13,6,-,7,8</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>4,2,-,2,5</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 0.3<br><sub>0,1,-,0,0</sub> |  | 1.0 | 0.9 | 1.6 | 19.6 |
| Danny Wolf | 98% | 23.4<br><sub>20,21,25,22,29</sub> | 8.3<br><sub>5,5,8,7,0</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>7,3,10,4,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>2,1,3,0,2</sub> |  | 1.3<br><sub>1,1,2,1,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.5 | 0.5 | 1.2 | 15.2 |
| Egor Demin | 99% | 20.4<br><sub>-,25,30,21,17</sub> | 9.5<br><sub>-,17,19,11,9</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>-,6,2,2,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>-,4,2,0,2</sub> |  | 1.4<br><sub>-,5,3,3,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.3 | 1.6 | 13.9 |
| Tyler Bilodeau | 64% | 17.9<br><sub>-,-,32,17,23</sub> | 6.6<br><sub>-,-,19,6,9</sub> |  | 3.3<br><sub>-,-,6,3,5</sub> |  | 1.0<br><sub>-,-,4,0,1</sub> |  | 0.9<br><sub>-,-,4,2,2</sub> |  | 0.4 | 0.3 | 0.8 | 10.9 |
| Noah Clowney | 99% | 14.9<br><sub>27,9,24,4,9</sub> | 5.3<br><sub>6,0,7,0,0</sub> |  | 2.3<br><sub>7,1,4,3,0</sub> |  | 0.8<br><sub>3,0,4,0,0</sub> |  | 0.7<br><sub>1,0,1,0,0</sub> |  | 0.3 | 0.4 | 0.6 | 8.3 |
| Grant Nelson | 98% | 14.1<br><sub>15,9,24,13,15</sub> | 3.2<br><sub>4,4,4,3,1</sub> |  | 2.8<br><sub>3,1,2,2,6</sub> |  | 2.1<br><sub>3,1,7,2,2</sub> |  | 0.0<br><sub>1,0,0,0,0</sub> |  | 0.4 | 0.7 | 0.6 | 8.1 |
| Jordan Poole | 98% | 12.9<br><sub>20,16,18,9,4</sub> | 6.4<br><sub>8,3,17,5,2</sub> |  | 1.2<br><sub>2,1,3,1,0</sub> |  | 1.4<br><sub>0,1,2,2,0</sub> |  | 0.8<br><sub>2,1,2,1,0</sub> |  | 0.4 | 0.1 | 1.0 | 9.0 |
| Keon Ellis | 63% | 11.4<br><sub>21,18,22,-,-</sub> | 3.2<br><sub>6,3,13,-,-</sub> |  | 1.1<br><sub>2,0,2,-,-</sub> |  | 0.7<br><sub>4,0,0,-,-</sub> |  | 0.3<br><sub>2,0,1,-,-</sub> |  | 0.5 | 0.2 | 0.4 | 5.0 |
| Moritz Wagner | 98% | 10.9<br><sub>6,13,17,11,4</sub> | 5.4<br><sub>2,5,9,4,0</sub> |  | 2.4<br><sub>1,6,5,2,1</sub> |  | 1.1<br><sub>0,4,3,2,2</sub> |  | 0.5<br><sub>0,0,2,0,0</sub> |  | 0.3 | 0.1 | 0.7 | 8.9 |
| Joshua Jefferson | 80% | 8.9<br><sub>-,-,26,8,5</sub> | 2.9<br><sub>-,-,6,3,3</sub> |  | 1.8<br><sub>-,-,9,1,1</sub> |  | 0.4<br><sub>-,-,1,1,0</sub> |  | 0.3<br><sub>-,-,1,1,1</sub> |  | 0.3 | 0.2 | 0.4 | 5.1 |
| Josh Minott | 23% | 7.4<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.3 | 5.3 |

</details>

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 99% | 35.3<br><sub>39,37,-,38,38</sub> | 26.6<br><sub>25,28,-,29,32</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>1,1,-,2,7</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 6.7<br><sub>12,4,-,7,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 2.3<br><sub>1,2,-,2,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.2 | 2.6 | 36.2 |
| Mikal Bridges | 99% | 34.0<br><sub>32,35,36,40,38</sub> | 14.0<br><sub>5,18,14,27,0</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>1,5,6,1,6</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>3,4,5,4,5</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>1,4,2,7,0</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.2 | 0.6 | 1.2 | 21.6 |
| Karl-Anthony Towns | 99% | 32.9<br><sub>36,33,36,38,35</sub> | 20.2<br><sub>16,23,22,22,15</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 12.8<br><sub>11,15,19,15,11</sub> | 12.5<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>4,4,6,3,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.5<br><sub>1,2,2,0,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.8 | 2.7 | 37.0 |
| OG Anunoby | 99% | 32.8<br><sub>34,33,34,31,36</sub> | 16.2<br><sub>20,10,15,12,8</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 5.1<br><sub>10,2,5,4,6</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>2,2,3,3,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.2<br><sub>2,1,3,2,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.4 | 0.8 | 1.5 | 23.6 |
| Josh Hart | 99% | 32.6<br><sub>35,32,35,41,33</sub> | 10.4<br><sub>18,5,9,11,17</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 6.8<br><sub>4,7,8,7,10</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 5.3<br><sub>2,8,4,9,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>5,1,2,1,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.3 | 1.5 | 22.5 |
| Jose Alvarado | 91% | 19.5<br><sub>1,17,29,16,24</sub> | 7.5<br><sub>0,8,10,6,9</sub> |  | 2.0<br><sub>0,1,3,1,3</sub> |  | 2.7<br><sub>0,1,5,0,1</sub> |  | 1.1<br><sub>0,2,2,2,1</sub> |  | 0.9 | 0.2 | 1.0 | 12.3 |
| Jordan Clarkson | 80% | 15.1<br><sub>-,-,-,-,15</sub> | 7.0<br><sub>-,-,-,-,4</sub> |  | 2.0<br><sub>-,-,-,-,2</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.8 | 10.1 |
| Tyler Kolek | 88% | 12.8<br><sub>9,17,20,10,2</sub> | 4.6<br><sub>2,6,13,0,0</sub> |  | 1.6<br><sub>0,2,1,2,1</sub> |  | 3.2<br><sub>3,4,2,2,1</sub> |  | 0.5<br><sub>0,2,3,0,0</sub> |  | 0.5 | 0.1 | 0.7 | 9.4 |
| Pacome Dadiet | 76% | 12.2<br><sub>-,4,14,17,10</sub> | 4.5<br><sub>-,0,12,2,4</sub> |  | 1.6<br><sub>-,0,0,1,1</sub> |  | 0.8<br><sub>-,0,1,1,0</sub> |  | 0.5<br><sub>-,0,3,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 6.9 |
| James Wiseman | 91% | 12.0<br><sub>12,15,12,8,10</sub> | 4.2<br><sub>4,4,2,5,2</sub> |  | 3.9<br><sub>6,8,2,2,2</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.6 | 0.7 | 8.5 |
| Andre Drummond | 52% | 9.4<br><sub>-,-,-,2,-</sub> | 2.9<br><sub>-,-,-,0,-</sub> |  | 3.9<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.4 | 0.5 | 7.3 |
| Dalton Knecht | 52% | 8.8<br><sub>12,17,17,-,-</sub> | 3.5<br><sub>7,3,3,-,-</sub> |  | 1.4<br><sub>1,3,3,-,-</sub> |  | 0.5<br><sub>0,0,0,-,-</sub> |  | 0.4<br><sub>1,1,1,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.4 |
| Jaden Akins | 38% | 6.5<br><sub>-,-,6,-,-</sub> | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 0.9 |
| Tyler Nickel | 67% | 5.9<br><sub>1,-,-,-,-</sub> | 2.8<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.4 |

</details>

<details><summary>if Landry Shamet plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle (BKN) | 99% | 32.5<br><sub>37,38,22,39,39</sub> | 19.1<br><sub>24,15,10,19,33</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 6.5<br><sub>9,8,5,14,9</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>3,8,1,5,3</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>3,2,1,0,3</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.2 | 3.0 | 29.4 |
| Trey Murphy III (BKN) | 99% | 31.2<br><sub>35,33,-,35,35</sub> | 15.4<br><sub>13,22,-,13,27</sub> | 17.5 · –<br><sub>o 45% · u 55%</sub> | 4.2<br><sub>5,0,-,7,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>2,2,-,1,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>3,5,-,3,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.4 | 1.3 | 21.9 |
| Mikel Brown Jr. (BKN) | 99% | 28.5<br><sub>32,32,-,36,31</sub> | 15.0<br><sub>20,20,-,12,23</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>2,8,-,1,6</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>4,4,-,5,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.2<br><sub>4,4,-,2,5</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.1 | 2.2 | 21.1 |
| Day'Ron Sharpe (BKN) | 99% | 25.3<br><sub>27,27,-,24,29</sub> | 8.9<br><sub>9,11,-,7,6</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 7.7<br><sub>13,6,-,7,8</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>4,2,-,2,5</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 0.3<br><sub>0,1,-,0,0</sub> |  | 1.0 | 0.9 | 1.6 | 19.7 |
| Danny Wolf (BKN) | 98% | 23.3<br><sub>20,21,25,22,29</sub> | 8.2<br><sub>5,5,8,7,0</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>7,3,10,4,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>2,1,3,0,2</sub> |  | 1.3<br><sub>1,1,2,1,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.5 | 0.5 | 1.1 | 15.1 |
| Egor Demin (BKN) | 99% | 20.2<br><sub>-,25,30,21,17</sub> | 9.5<br><sub>-,17,19,11,9</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>-,6,2,2,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>-,4,2,0,2</sub> |  | 1.4<br><sub>-,5,3,3,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.3 | 1.6 | 13.8 |
| Tyler Bilodeau (BKN) | 64% | 17.9<br><sub>-,-,32,17,23</sub> | 6.5<br><sub>-,-,19,6,9</sub> |  | 3.3<br><sub>-,-,6,3,5</sub> |  | 1.0<br><sub>-,-,4,0,1</sub> |  | 0.9<br><sub>-,-,4,2,2</sub> |  | 0.4 | 0.3 | 0.8 | 10.8 |
| Noah Clowney (BKN) | 99% | 14.9<br><sub>27,9,24,4,9</sub> | 5.4<br><sub>6,0,7,0,0</sub> |  | 2.3<br><sub>7,1,4,3,0</sub> |  | 0.8<br><sub>3,0,4,0,0</sub> |  | 0.7<br><sub>1,0,1,0,0</sub> |  | 0.3 | 0.4 | 0.6 | 8.4 |
| Grant Nelson (BKN) | 98% | 14.0<br><sub>15,9,24,13,15</sub> | 3.1<br><sub>4,4,4,3,1</sub> |  | 2.7<br><sub>3,1,2,2,6</sub> |  | 2.1<br><sub>3,1,7,2,2</sub> |  | 0.0<br><sub>1,0,0,0,0</sub> |  | 0.4 | 0.7 | 0.6 | 8.0 |
| Jordan Poole (BKN) | 98% | 12.9<br><sub>20,16,18,9,4</sub> | 6.4<br><sub>8,3,17,5,2</sub> |  | 1.2<br><sub>2,1,3,1,0</sub> |  | 1.4<br><sub>0,1,2,2,0</sub> |  | 0.8<br><sub>2,1,2,1,0</sub> |  | 0.4 | 0.1 | 1.0 | 9.0 |
| Keon Ellis (BKN) | 63% | 11.4<br><sub>21,18,22,-,-</sub> | 3.1<br><sub>6,3,13,-,-</sub> |  | 1.1<br><sub>2,0,2,-,-</sub> |  | 0.7<br><sub>4,0,0,-,-</sub> |  | 0.3<br><sub>2,0,1,-,-</sub> |  | 0.5 | 0.2 | 0.3 | 4.9 |
| Moritz Wagner (BKN) | 98% | 10.8<br><sub>6,13,17,11,4</sub> | 5.4<br><sub>2,5,9,4,0</sub> |  | 2.4<br><sub>1,6,5,2,1</sub> |  | 1.1<br><sub>0,4,3,2,2</sub> |  | 0.5<br><sub>0,0,2,0,0</sub> |  | 0.3 | 0.1 | 0.7 | 8.8 |
| Joshua Jefferson (BKN) | 80% | 9.0<br><sub>-,-,26,8,5</sub> | 2.9<br><sub>-,-,6,3,3</sub> |  | 1.8<br><sub>-,-,9,1,1</sub> |  | 0.4<br><sub>-,-,1,1,0</sub> |  | 0.3<br><sub>-,-,1,1,1</sub> |  | 0.3 | 0.2 | 0.4 | 5.1 |
| Josh Minott (BKN) | 23% | 7.3<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.3 | 5.2 |
| Jalen Brunson (NYK) | 99% | 32.3<br><sub>39,37,-,38,38</sub> | 24.1<br><sub>25,28,-,29,32</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>1,1,-,2,7</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 6.3<br><sub>12,4,-,7,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>1,2,-,2,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.2 | 2.3 | 33.2 |
| Mikal Bridges (NYK) | 99% | 30.4<br><sub>32,35,36,40,38</sub> | 12.7<br><sub>5,18,14,27,0</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>1,5,6,1,6</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>3,4,5,4,5</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.7<br><sub>1,4,2,7,0</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.5 | 1.1 | 19.6 |
| Karl-Anthony Towns (NYK) | 99% | 29.6<br><sub>36,33,36,38,35</sub> | 18.7<br><sub>16,23,22,22,15</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 11.8<br><sub>11,15,19,15,11</sub> | 12.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>4,4,6,3,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.3<br><sub>1,2,2,0,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.7 | 2.4 | 34.3 |
| OG Anunoby (NYK) | 99% | 29.4<br><sub>34,33,34,31,36</sub> | 15.2<br><sub>20,10,15,12,8</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>10,2,5,4,6</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>2,2,3,3,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.0<br><sub>2,1,3,2,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.3 | 0.7 | 1.3 | 21.9 |
| Josh Hart (NYK) | 99% | 29.0<br><sub>35,32,35,41,33</sub> | 9.5<br><sub>18,5,9,11,17</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 6.2<br><sub>4,7,8,7,10</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>2,8,4,9,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>5,1,2,1,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.2 | 1.4 | 20.5 |
| Landry Shamet (NYK) | 100% | 23.7<br><sub>29,-,-,-,-</sub> | 9.7<br><sub>17,-,-,-,-</sub> | 7.5 · – | 2.0<br><sub>3,-,-,-,-</sub> |  | 1.6<br><sub>1,-,-,-,-</sub> |  | 1.8<br><sub>4,-,-,-,-</sub> | 1.5 | 0.7 | 0.1 | 0.7 | 13.3 |
| Jose Alvarado (NYK) | 91% | 17.3<br><sub>1,17,29,16,24</sub> | 6.8<br><sub>0,8,10,6,9</sub> |  | 1.9<br><sub>0,1,3,1,3</sub> |  | 2.6<br><sub>0,1,5,0,1</sub> |  | 1.0<br><sub>0,2,2,2,1</sub> |  | 0.8 | 0.2 | 0.9 | 11.3 |
| Jordan Clarkson (NYK) | 80% | 13.0<br><sub>-,-,-,-,15</sub> | 6.4<br><sub>-,-,-,-,4</sub> |  | 1.8<br><sub>-,-,-,-,2</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 9.2 |
| James Wiseman (NYK) | 91% | 11.2<br><sub>12,15,12,8,10</sub> | 4.1<br><sub>4,4,2,5,2</sub> |  | 3.7<br><sub>6,8,2,2,2</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.5 | 0.7 | 8.2 |
| Pacome Dadiet (NYK) | 76% | 11.1<br><sub>-,4,14,17,10</sub> | 4.4<br><sub>-,0,12,2,4</sub> |  | 1.4<br><sub>-,0,0,1,1</sub> |  | 0.8<br><sub>-,0,1,1,0</sub> |  | 0.5<br><sub>-,0,3,0,0</sub> |  | 0.4 | 0.1 | 0.3 | 6.6 |
| Tyler Kolek (NYK) | 88% | 10.9<br><sub>9,17,20,10,2</sub> | 4.2<br><sub>2,6,13,0,0</sub> |  | 1.4<br><sub>0,2,1,2,1</sub> |  | 3.0<br><sub>3,4,2,2,1</sub> |  | 0.4<br><sub>0,2,3,0,0</sub> |  | 0.4 | 0.1 | 0.7 | 8.6 |
| Andre Drummond (NYK) | 52% | 8.1<br><sub>-,-,-,2,-</sub> | 2.5<br><sub>-,-,-,0,-</sub> |  | 3.5<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.4 | 0.5 | 6.4 |
| Dalton Knecht (NYK) | 52% | 7.8<br><sub>12,17,17,-,-</sub> | 3.4<br><sub>7,3,3,-,-</sub> |  | 1.3<br><sub>1,3,3,-,-</sub> |  | 0.4<br><sub>0,0,0,-,-</sub> |  | 0.3<br><sub>1,1,1,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.1 |
| Jaden Akins (NYK) | 38% | 6.1<br><sub>-,-,6,-,-</sub> | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 0.8 |
| Tyler Nickel (NYK) | 67% | 5.6<br><sub>1,-,-,-,-</sub> | 2.6<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.2 |

</details>


### MIL @ ORL
Out: Paolo Banchero (ORL), Goga Bitadze (ORL), Jonathan Isaac (ORL), Noah Penda (ORL), Jase Richardson (ORL), Franz Wagner (ORL), Ousmane Dieng (MIL), Jaime Jaquez Jr. (MIL), Kam Jones (MIL), Kyle Kuzma (MIL), Myles Turner (MIL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ryan Rollins RA over 9.5 (10+) | MIL @ ORL | draftkings | 2.05 | 2.05 | 1.67 | 59.8% | 45.7% | 48.9% | +0.2% | +22.6% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 103.1–112.0 | MIL 27% | 3.76 / 1.36 | ORL -8.5 | 214.5 | ORL -8.5 covers 51%; o221.5 36% |
| Expected (weighted by chance each plays) | 103.3–112.1 | MIL 27% | 3.72 / 1.37 | ORL -8.5 | 215.5 | ORL -8.5 covers 51%; o221.5 37% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Porter Jr. (ORL) | Questionable | 55% | 17.5 | 9.3 | 3.1 | 3.4 | 0.6 | 1.0 | 0.2 | 1.5 | 15.8 | small |

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brayden Burries | 99% | 32.7<br><sub>27,38,33,33,36</sub> | 15.7<br><sub>18,16,4,18,15</sub> | 12.5 · –<br><sub>o 55% · u 45%</sub> | 6.4<br><sub>3,8,6,5,7</sub> | 4.5<br><sub>o 61% · u 39%</sub> | 4.1<br><sub>6,4,4,1,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.6<br><sub>1,1,0,3,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.6 | 0.3 | 2.1 | 26.2 |
| Ryan Rollins | 99% | 32.1<br><sub>23,33,29,33,37</sub> | 17.3<br><sub>16,19,24,20,21</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>3,5,7,3,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 6.0<br><sub>4,7,5,6,4</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>1,3,4,2,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.7 | 0.4 | 3.3 | 28.0 |
| Tyler Herro | 76% | 30.6<br><sub>28,-,-,-,-</sub> | 19.3<br><sub>15,-,-,-,-</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>2,-,-,-,-</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.8<br><sub>1,-,-,-,-</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>3,-,-,-,-</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.2 | 2.8 | 28.0 |
| Kel'el Ware | 99% | 30.5<br><sub>28,36,32,25,33</sub> | 14.7<br><sub>7,27,20,12,19</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 10.1<br><sub>9,8,6,10,19</sub> | 9.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>3,1,2,2,2</sub> |  | 1.3<br><sub>0,1,2,1,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.0 | 1.5 | 1.9 | 26.9 |
| Pete Nance | 98% | 27.5<br><sub>30,16,20,30,26</sub> | 8.0<br><sub>7,2,4,5,4</sub> |  | 3.6<br><sub>5,2,1,3,3</sub> |  | 1.9<br><sub>0,1,1,2,1</sub> |  | 1.2<br><sub>2,0,0,0,1</sub> |  | 0.7 | 0.5 | 1.0 | 13.5 |
| AJ Green | 97% | 25.1<br><sub>16,21,19,31,32</sub> | 9.6<br><sub>8,6,1,15,12</sub> |  | 2.6<br><sub>5,1,4,4,5</sub> |  | 1.8<br><sub>1,3,1,1,2</sub> |  | 1.9<br><sub>2,2,0,5,3</sub> |  | 0.5 | 0.1 | 1.0 | 13.9 |
| Nate Ament | 99% | 22.5<br><sub>-,-,-,19,-</sub> | 8.0<br><sub>-,-,-,4,-</sub> |  | 3.3<br><sub>-,-,-,1,-</sub> |  | 1.1<br><sub>-,-,-,4,-</sub> |  | 0.8<br><sub>-,-,-,0,-</sub> |  | 0.7 | 0.3 | 1.2 | 12.4 |
| Caris LeVert | 71% | 16.3<br><sub>21,-,-,-,-</sub> | 4.7<br><sub>5,-,-,-,-</sub> |  | 2.0<br><sub>3,-,-,-,-</sub> |  | 1.6<br><sub>1,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.7 | 0.4 | 0.7 | 8.3 |
| Jericho Sims | 63% | 16.0<br><sub>21,-,-,20,14</sub> | 3.3<br><sub>4,-,-,6,2</sub> |  | 4.2<br><sub>7,-,-,8,1</sub> |  | 1.4<br><sub>3,-,-,0,2</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.3 | 0.8 | 8.8 |
| Kasparas Jakucionis | 58% | 15.7<br><sub>-,19,14,-,-</sub> | 6.9<br><sub>-,8,1,-,-</sub> |  | 2.2<br><sub>-,3,4,-,-</sub> |  | 2.5<br><sub>-,1,1,-,-</sub> |  | 0.6<br><sub>-,0,0,-,-</sub> |  | 0.5 | 0.1 | 1.3 | 11.7 |
| Cormac Ryan | 58% | 11.2<br><sub>7,-,14,1,-</sub> | 5.0<br><sub>7,-,5,0,-</sub> |  | 1.4<br><sub>0,-,2,0,-</sub> |  | 0.8<br><sub>0,-,1,0,-</sub> |  | 0.6<br><sub>2,-,1,0,-</sub> |  | 0.5 | 0.1 | 0.7 | 7.2 |
| Bogoljub Markovic | 52% | 9.5<br><sub>-,-,-,1,7</sub> | 5.8<br><sub>-,-,-,0,0</sub> |  | 2.2<br><sub>-,-,-,1,1</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.3 | 0.5 | 8.4 |

</details>

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Desmond Bane | 99% | 35.7<br><sub>37,35,27,39,38</sub> | 24.4<br><sub>12,22,30,28,29</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>5,2,2,3,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.5<br><sub>4,4,2,4,6</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>2,5,7,4,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.5 | 2.2 | 33.1 |
| Tristan da Silva | 98% | 34.7<br><sub>33,36,31,39,35</sub> | 16.4<br><sub>12,17,13,10,17</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>4,4,4,6,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>1,2,2,3,0</sub> |  | 3.1<br><sub>3,3,3,2,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 0.9 | 0.2 | 1.5 | 23.6 |
| Anthony Black | 99% | 34.2<br><sub>33,26,28,34,37</sub> | 17.2<br><sub>9,4,11,19,18</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 5.2<br><sub>5,5,5,3,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 5.8<br><sub>5,4,4,3,6</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>1,0,1,3,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.6 | 0.8 | 2.5 | 28.2 |
| Wendell Carter Jr. | 99% | 33.3<br><sub>-,35,26,35,36</sub> | 13.4<br><sub>-,7,15,10,7</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 9.3<br><sub>-,10,7,3,12</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>-,2,2,2,4</sub> |  | 1.0<br><sub>-,1,0,1,1</sub> |  | 0.9 | 0.8 | 1.4 | 25.0 |
| Jalen Suggs | 99% | 32.6<br><sub>36,32,25,35,33</sub> | 19.1<br><sub>45,21,22,15,8</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>7,9,2,7,7</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 6.6<br><sub>7,3,11,9,3</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>3,2,2,3,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.7 | 0.5 | 3.0 | 31.4 |
| Nikola Vucevic | 96% | 27.2<br><sub>33,31,26,25,28</sub> | 12.2<br><sub>6,3,18,16,7</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 8.9<br><sub>11,9,7,8,12</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>2,6,3,1,4</sub> |  | 1.4<br><sub>0,1,2,3,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.6 | 0.6 | 1.0 | 24.3 |
| Jevon Carter | 88% | 18.1<br><sub>17,-,17,4,17</sub> | 6.3<br><sub>2,-,0,0,0</sub> |  | 1.7<br><sub>0,-,4,0,1</sub> |  | 2.1<br><sub>1,-,1,2,0</sub> |  | 1.2<br><sub>0,-,0,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 10.2 |
| Jamal Cain | 67% | 15.0<br><sub>-,-,6,1,11</sub> | 5.8<br><sub>-,-,5,0,5</sub> |  | 3.4<br><sub>-,-,5,1,5</sub> |  | 0.7<br><sub>-,-,0,0,1</sub> |  | 0.7<br><sub>-,-,1,0,1</sub> |  | 0.4 | 0.2 | 0.6 | 9.9 |
| Colin Castleton | 52% | 12.1<br><sub>-,-,17,12,-</sub> | 3.9<br><sub>-,-,2,6,-</sub> |  | 3.9<br><sub>-,-,3,6,-</sub> |  | 0.8<br><sub>-,-,1,1,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.4 | 0.6 | 8.6 |
| Alex Morales | 52% | 11.6<br><sub>-,-,6,1,-</sub> | 2.8<br><sub>-,-,5,0,-</sub> |  | 2.1<br><sub>-,-,0,0,-</sub> |  | 1.0<br><sub>-,-,1,0,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.8 |

</details>


### UTA @ SAC
Out: Leaky Black (SAC), Jonathan Mogbo (SAC), Keegan Murray (SAC), Ben Simmons (SAC), Josh Green (UTA), Jusuf Nurkic (UTA), Darryn Peterson (UTA)

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 34.4<br><sub>28,27,36,37,35</sub> | 20.5<br><sub>17,9,21,17,17</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>2,1,6,6,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 7.6<br><sub>2,5,12,17,8</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>4,0,2,1,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.2 | 3.3 | 31.9 |
| Lauri Markkanen | 99% | 33.6<br><sub>26,27,35,40,37</sub> | 21.1<br><sub>11,13,20,30,19</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 6.8<br><sub>6,4,9,5,8</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>2,3,2,1,2</sub> |  | 3.1<br><sub>3,3,3,7,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.6 | 1.6 | 30.0 |
| Ace Bailey | 99% | 31.3<br><sub>30,30,34,31,33</sub> | 14.9<br><sub>14,18,24,22,13</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>1,3,4,3,9</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>1,5,0,1,2</sub> |  | 1.9<br><sub>1,3,5,2,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.7 | 1.5 | 21.7 |
| Jaren Jackson Jr. | 98% | 23.6<br><sub>16,17,21,19,22</sub> | 15.0<br><sub>12,17,10,8,15</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>1,2,7,5,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>1,0,2,1,1</sub> |  | 1.3<br><sub>1,1,0,0,2</sub> |  | 0.9 | 1.2 | 1.9 | 21.5 |
| Jaxson Hayes | 98% | 22.3<br><sub>16,18,28,20,26</sub> | 9.3<br><sub>2,1,19,11,12</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 5.9<br><sub>2,5,7,6,6</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>1,0,5,1,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.1 | 1.1 | 16.9 |
| Brice Sensabaugh | 99% | 22.1<br><sub>25,21,19,24,21</sub> | 11.9<br><sub>13,20,9,8,7</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>13,1,2,2,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>0,3,0,0,3</sub> |  | 1.8<br><sub>1,3,1,2,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.7 | 0.2 | 1.4 | 17.1 |
| Svi Mykhailiuk | 91% | 20.7<br><sub>21,18,22,22,21</sub> | 7.5<br><sub>3,6,3,6,6</sub> |  | 2.1<br><sub>1,0,3,1,0</sub> |  | 1.7<br><sub>2,0,3,3,0</sub> |  | 1.3<br><sub>1,2,1,2,2</sub> |  | 0.6 | 0.1 | 0.8 | 11.3 |
| Cam Thomas | 98% | 17.6<br><sub>16,23,12,13,24</sub> | 10.1<br><sub>7,19,5,16,18</sub> |  | 2.0<br><sub>2,4,1,4,2</sub> |  | 2.6<br><sub>7,5,0,1,5</sub> |  | 1.0<br><sub>0,3,1,2,2</sub> |  | 0.4 | 0.1 | 1.1 | 14.7 |
| Josh Okogie | 99% | 14.3<br><sub>11,13,14,17,15</sub> | 3.8<br><sub>5,9,0,3,3</sub> |  | 2.3<br><sub>2,4,4,3,5</sub> |  | 0.9<br><sub>0,0,0,1,1</sub> |  | 0.4<br><sub>1,1,0,1,1</sub> |  | 0.8 | 0.3 | 0.5 | 7.0 |
| Isaiah Collier | 52% | 13.3<br><sub>16,21,-,-,6</sub> | 5.8<br><sub>5,8,-,-,4</sub> |  | 1.9<br><sub>1,2,-,-,1</sub> |  | 3.3<br><sub>4,1,-,-,1</sub> |  | 0.3<br><sub>0,2,-,-,0</sub> |  | 0.6 | 0.1 | 1.2 | 10.9 |
| Mo Bamba | 38% | 11.3<br><sub>6,-,-,-,-</sub> | 4.0<br><sub>0,-,-,-,-</sub> |  | 3.8<br><sub>0,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.8 | 0.5 | 8.3 |
| Kyle Filipowski | 48% | 9.8<br><sub>7,-,-,-,-</sub> | 4.9<br><sub>1,-,-,-,-</sub> |  | 3.1<br><sub>0,-,-,-,-</sub> |  | 1.1<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.7 | 9.2 |
| Kobe Bufkin | 38% | 6.7<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.5 |

</details>

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 37.7<br><sub>34,37,33,29,42</sub> | 26.6<br><sub>10,20,25,17,28</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>3,3,3,1,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 8.2<br><sub>7,11,13,6,11</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>0,1,2,2,6</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.4 | 3.2 | 38.6 |
| De'Andre Hunter | 98% | 34.5<br><sub>33,36,38,27,25</sub> | 15.2<br><sub>14,12,18,18,5</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 4.9<br><sub>7,6,4,5,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>1,3,3,1,1</sub> |  | 2.1<br><sub>4,2,3,2,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.3 | 1.7 | 22.4 |
| Domantas Sabonis | 99% | 33.1<br><sub>21,37,36,22,36</sub> | 16.0<br><sub>12,22,20,9,14</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 13.4<br><sub>10,19,15,9,7</sub> | 12.5<br><sub>o 52% · u 48%</sub> | 4.8<br><sub>2,3,3,2,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.4 | 2.6 | 34.3 |
| Zach LaVine | 96% | 32.5<br><sub>29,27,34,18,33</sub> | 20.0<br><sub>14,24,19,7,25</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>3,2,4,1,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>2,0,3,2,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 3.0<br><sub>4,5,3,1,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.3 | 1.9 | 26.3 |
| Precious Achiuwa | 99% | 31.5<br><sub>17,37,34,24,42</sub> | 13.4<br><sub>12,21,8,7,18</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 8.1<br><sub>8,11,5,2,7</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>1,2,1,3,1</sub> |  | 0.4<br><sub>0,1,0,1,0</sub> |  | 1.2 | 1.1 | 1.5 | 23.4 |
| Maxime Raynaud | 98% | 18.4<br><sub>23,11,12,21,12</sub> | 8.8<br><sub>10,6,4,9,4</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>9,4,4,7,1</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>0,2,1,4,2</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.4 | 0.9 | 15.7 |
| Emanuel Sharp | 99% | 16.5<br><sub>19,13,13,26,14</sub> | 5.1<br><sub>7,3,2,3,5</sub> |  | 1.6<br><sub>1,4,2,2,1</sub> |  | 0.9<br><sub>1,0,2,1,0</sub> |  | 0.7<br><sub>1,1,0,0,0</sub> |  | 0.9 | 0.3 | 0.6 | 7.7 |
| Malik Monk | 88% | 16.2<br><sub>19,11,10,19,18</sub> | 8.8<br><sub>12,7,6,12,9</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>2,2,0,1,0</sub> |  | 2.7<br><sub>2,3,0,4,3</sub> |  | 1.1<br><sub>1,1,2,1,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.6 | 0.2 | 1.2 | 13.0 |
| Daeqwon Plowden | 76% | 12.4<br><sub>7,-,2,10,13</sub> | 4.5<br><sub>3,-,0,1,3</sub> |  | 1.5<br><sub>0,-,0,2,2</sub> |  | 0.7<br><sub>1,-,0,1,1</sub> |  | 0.6<br><sub>1,-,0,0,1</sub> |  | 0.4 | 0.1 | 0.4 | 6.7 |
| Gabe Vincent | 96% | 12.2<br><sub>16,11,13,15,5</sub> | 3.9<br><sub>8,0,5,8,0</sub> |  | 1.1<br><sub>0,0,2,1,0</sub> |  | 1.2<br><sub>2,2,1,1,1</sub> |  | 0.5<br><sub>1,0,1,1,0</sub> |  | 0.4 | 0.1 | 0.6 | 6.2 |
| Dylan Cardwell | 64% | 11.7<br><sub>4,-,5,15,-</sub> | 3.1<br><sub>0,-,0,10,-</sub> |  | 4.5<br><sub>1,-,4,9,-</sub> |  | 0.7<br><sub>0,-,0,0,-</sub> |  | 0.0<br><sub>0,-,0,0,-</sub> |  | 0.4 | 0.9 | 0.5 | 8.3 |
| Alex Karaban | 48% | 9.3<br><sub>3,-,-,-,-</sub> | 1.1<br><sub>0,-,-,-,-</sub> |  | 1.5<br><sub>1,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 3.0 |

</details>


### POR @ DET
Out: John Collins (DET), Cade Cunningham (DET), Jalen Duren (DET), Taurean Prince (DET), Vit Krejci (POR), Damian Lillard (POR), Shaedon Sharpe (POR), Robert Williams III (POR), Chris Youngblood (POR)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Isaiah Joe RA under 5.5 | POR @ DET | draftkings | 2.14 | 2.13 | 1.73 | 57.7% | 43.8% | 46.9% | +0.4% | +23.5% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.0–113.8 | POR 37% | 2.73 / 1.58 | DET -4.5 | 222.5 | DET -1.5 covers 61%; o218.5 59% |
| Expected (weighted by chance each plays) | 109.0–114.0 | POR 36% | 2.80 / 1.55 | DET -5.5 | 222.5 | DET -1.5 covers 61%; o218.5 59% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tolu Smith (DET) | Questionable | 55% | 17.4 | 6.3 | 5.9 | 1.0 | 0.0 | 0.4 | 0.8 | 0.9 | 13.2 | small |

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija | 98% | 34.7<br><sub>36,40,32,44,34</sub> | 22.6<br><sub>22,16,12,27,9</sub> | 23.5 · –<br><sub>o 46% · u 54%</sub> | 7.5<br><sub>10,12,6,12,6</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 5.7<br><sub>7,9,6,9,4</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>1,2,0,1,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.6 | 3.8 | 35.7 |
| Toumani Camara | 99% | 34.0<br><sub>37,39,31,41,35</sub> | 13.7<br><sub>18,23,13,25,16</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>6,3,5,7,7</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>0,2,1,2,2</sub> |  | 2.4<br><sub>6,7,3,6,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.5 | 1.5 | 20.4 |
| Ja Morant | 76% | 31.7<br><sub>36,39,17,-,36</sub> | 20.5<br><sub>21,31,11,-,35</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>5,3,1,-,8</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>13,7,5,-,9</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>1,4,1,-,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.3 | 3.5 | 29.9 |
| Jrue Holiday | 80% | 30.6<br><sub>-,34,28,36,29</sub> | 13.4<br><sub>-,9,14,15,13</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>-,9,3,2,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.6<br><sub>-,6,6,5,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>-,1,3,2,2</sub> |  | 1.3 | 0.2 | 2.5 | 22.1 |
| Scoot Henderson | 99% | 28.6<br><sub>22,29,32,37,25</sub> | 13.2<br><sub>6,18,11,7,9</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>1,3,3,4,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>4,3,0,4,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.7<br><sub>2,2,3,1,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.2 | 2.2 | 18.7 |
| Donovan Clingan | 99% | 28.2<br><sub>30,31,21,31,24</sub> | 11.0<br><sub>9,4,13,9,22</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 10.7<br><sub>9,10,8,6,14</sub> | 11.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>3,1,0,1,1</sub> |  | 0.7<br><sub>0,0,0,1,0</sub> |  | 0.7 | 1.9 | 1.4 | 23.6 |
| Sidy Cissoko | 99% | 21.6<br><sub>27,14,24,27,12</sub> | 5.9<br><sub>8,2,1,11,0</sub> |  | 2.8<br><sub>4,2,1,1,2</sub> |  | 1.4<br><sub>0,1,2,2,1</sub> |  | 0.7<br><sub>2,0,0,3,0</sub> |  | 0.7 | 0.3 | 0.9 | 10.0 |
| Jayson Kent | 91% | 16.1<br><sub>34,18,21,16,14</sub> | 5.4<br><sub>14,6,4,0,3</sub> |  | 2.1<br><sub>4,4,3,2,1</sub> |  | 0.4<br><sub>1,0,0,1,0</sub> |  | 0.7<br><sub>4,2,0,0,1</sub> |  | 0.5 | 0.1 | 0.6 | 8.0 |
| Gary Trent Jr. | 64% | 15.0<br><sub>-,-,-,-,11</sub> | 6.7<br><sub>-,-,-,-,0</sub> |  | 1.1<br><sub>-,-,-,-,2</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.6 | 8.4 |
| Micah Potter | 58% | 9.5<br><sub>-,-,6,15,-</sub> | 3.5<br><sub>-,-,4,7,-</sub> |  | 2.6<br><sub>-,-,2,3,-</sub> |  | 0.5<br><sub>-,-,0,0,-</sub> |  | 0.3<br><sub>-,-,0,2,-</sub> |  | 0.2 | 0.2 | 0.5 | 6.5 |
| Branden Carlson | 48% | 8.4<br><sub>-,-,11,-,-</sub> | 2.6<br><sub>-,-,4,-,-</sub> |  | 2.0<br><sub>-,-,2,-,-</sub> |  | 0.4<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.4 | 0.4 | 5.1 |
| Yang Hansen | 52% | 6.6<br><sub>-,-,6,-,3</sub> | 2.4<br><sub>-,-,4,-,0</sub> |  | 1.7<br><sub>-,-,2,-,0</sub> |  | 0.5<br><sub>-,-,2,-,1</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.1 | 0.1 | 0.5 | 4.6 |
| John Tonje | 52% | 6.3<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.3 |

</details>

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 33.5<br><sub>36,31,36,21,37</sub> | 17.2<br><sub>15,23,21,10,9</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>1,1,5,4,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 4.9<br><sub>5,4,6,4,13</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>3,4,5,2,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.2 | 0.3 | 2.0 | 25.6 |
| Duncan Robinson | 99% | 31.9<br><sub>29,34,33,22,31</sub> | 15.7<br><sub>11,15,22,8,16</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>1,3,5,1,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>2,6,2,5,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>3,5,5,2,4</sub> | 3.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.3 | 1.1 | 20.9 |
| Isaiah Joe | 99% | 30.3<br><sub>31,27,30,24,32</sub> | 15.8<br><sub>13,6,14,17,28</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>0,4,0,1,0</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.7<br><sub>3,1,8,2,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>3,0,4,2,7</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.3 | 1.2 | 21.2 |
| Ausar Thompson | 99% | 30.1<br><sub>31,30,31,23,24</sub> | 12.9<br><sub>18,12,12,7,12</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 8.0<br><sub>13,8,5,8,3</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>4,7,13,2,5</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 0.1<br><sub>0,0,0,1,0</sub> |  | 2.0 | 1.3 | 1.8 | 25.9 |
| Kevin Huerter | 99% | 28.7<br><sub>34,29,25,25,29</sub> | 12.0<br><sub>17,15,8,12,7</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>2,2,3,5,1</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 3.2<br><sub>6,6,2,7,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>3,3,0,2,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.6 | 1.4 | 18.7 |
| Paul Reed | 91% | 23.6<br><sub>-,18,21,16,21</sub> | 12.2<br><sub>-,4,12,10,8</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 7.0<br><sub>-,5,8,7,5</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>-,1,2,0,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.3<br><sub>-,0,0,0,0</sub> |  | 1.6 | 1.2 | 1.3 | 21.1 |
| Ronald Holland II | 99% | 21.3<br><sub>16,18,12,15,23</sub> | 10.2<br><sub>11,7,9,7,16</sub> |  | 4.5<br><sub>2,4,2,1,8</sub> |  | 1.6<br><sub>3,2,1,0,1</sub> |  | 0.8<br><sub>1,1,1,0,1</sub> |  | 1.1 | 0.6 | 1.1 | 16.3 |
| Javonte Green | 99% | 15.1<br><sub>-,7,9,21,7</sub> | 5.5<br><sub>-,3,6,0,3</sub> |  | 2.2<br><sub>-,0,0,1,0</sub> |  | 0.5<br><sub>-,0,1,0,0</sub> |  | 0.7<br><sub>-,0,2,0,0</sub> |  | 0.9 | 0.3 | 0.4 | 8.2 |
| Ebuka Okorie | 91% | 13.1<br><sub>12,16,12,20,13</sub> | 6.5<br><sub>8,14,6,14,8</sub> |  | 1.1<br><sub>1,0,0,4,0</sub> |  | 1.0<br><sub>2,1,1,1,0</sub> |  | 0.4<br><sub>1,2,0,0,0</sub> |  | 0.5 | 0.2 | 0.7 | 8.6 |
| Elijah Harkless | 52% | 11.5<br><sub>-,-,-,13,-</sub> | 3.9<br><sub>-,-,-,4,-</sub> |  | 1.4<br><sub>-,-,-,0,-</sub> |  | 2.2<br><sub>-,-,-,2,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.6 | 0.2 | 0.8 | 7.5 |
| Chaz Lanier | 52% | 9.5<br><sub>3,-,-,8,-</sub> | 3.3<br><sub>3,-,-,0,-</sub> |  | 0.7<br><sub>0,-,-,0,-</sub> |  | 0.5<br><sub>0,-,-,0,-</sub> |  | 0.4<br><sub>1,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.5 |
| Isaac Jones | 38% | 6.6<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.4 | 0.3 | 4.4 |

</details>


### ATL @ SAS
Out: De'Aaron Fox (SAS), Keldon Johnson (SAS), Jordan McLaughlin (SAS), Victor Wembanyama (SAS), Mouhamed Gueye (ATL), Jalen Johnson (ATL), Corey Kispert (ATL), CJ McCollum (ATL), Asa Newell (ATL), Aaron Wiggins (ATL)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 107.4–109.6 | ATL 44% | 2.30 / 1.77 | SAS -2.5 | 216.5 | SAS -3.5 covers 47%; o218.5 46% |
| Expected (weighted by chance each plays) | 106.4–110.5 | ATL 39% | 2.56 / 1.64 | SAS -4.5 | 216.5 | SAS -3.5 covers 52%; o218.5 46% |
| if Stephon Castle plays | 105.9–111.6 | ATL 34% | 2.94 / 1.52 | SAS -5.5 | 217.5 | SAS -3.5 covers 57%; o218.5 47% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle (SAS) | Questionable | 55% | 34.9 | 21.9 | 5.4 | 8.2 | 2.2 | 1.3 | 0.5 | 3.6 | 35.5 | full tables below |
| Maliq Brown (SAS) | Day-To-Day | 70% | 12.9 | 0.6 | 3.0 | 1.4 | 0.0 | 0.3 | 0.3 | 0.5 | 5.0 | small |

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nickeil Alexander-Walker | 99% | 34.5<br><sub>33,32,36,32,31</sub> | 22.4<br><sub>32,24,22,19,12</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>4,7,3,2,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>4,6,2,5,4</sub> | 2.5<br><sub>o 62% · u 38%</sub> | 2.8<br><sub>5,3,3,1,1</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.5 | 2.4 | 29.8 |
| Dyson Daniels | 99% | 34.3<br><sub>35,33,34,31,35</sub> | 12.2<br><sub>12,8,6,2,22</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 8.3<br><sub>11,9,6,6,14</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 6.1<br><sub>8,7,7,6,4</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 0.7<br><sub>0,0,0,0,2</sub> |  | 2.4 | 0.4 | 1.7 | 26.6 |
| Luguentz Dort | 99% | 34.1<br><sub>33,30,33,29,33</sub> | 13.8<br><sub>11,6,15,27,19</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>5,4,5,9,2</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>4,0,2,4,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>0,2,3,4,4</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.3 | 1.2 | 20.0 |
| Onyeka Okongwu | 99% | 33.7<br><sub>29,26,36,26,33</sub> | 18.9<br><sub>17,9,28,21,29</sub> | 15.5 · –<br><sub>o 54% · u 46%</sub> | 8.1<br><sub>8,8,10,5,8</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>2,3,5,2,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>3,1,6,3,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.8 | 1.8 | 30.2 |
| Kingston Flemings | 96% | 33.6<br><sub>35,33,36,26,35</sub> | 13.0<br><sub>19,12,14,11,12</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>6,2,6,2,1</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 6.5<br><sub>3,6,8,5,8</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 0.8<br><sub>2,2,0,0,0</sub> |  | 0.9 | 0.2 | 3.0 | 23.5 |
| Zuby Ejiofor | 98% | 25.0<br><sub>20,18,18,21,20</sub> | 9.4<br><sub>9,8,12,13,6</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>8,3,1,9,3</sub> |  | 1.7<br><sub>1,1,0,0,3</sub> |  | 1.0<br><sub>2,1,2,2,0</sub> |  | 0.7 | 0.5 | 1.0 | 16.5 |
| Jock Landale | 86% | 18.8<br><sub>19,22,12,21,15</sub> | 8.3<br><sub>4,9,0,11,5</sub> |  | 4.7<br><sub>5,5,3,6,3</sub> |  | 1.6<br><sub>1,4,2,2,1</sub> |  | 0.7<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.4 | 0.8 | 14.6 |
| RayJ Dennis | 67% | 16.4<br><sub>-,9,11,22,13</sub> | 7.0<br><sub>-,5,2,9,2</sub> |  | 2.4<br><sub>-,0,0,4,2</sub> |  | 2.6<br><sub>-,1,0,5,2</sub> |  | 0.7<br><sub>-,1,0,0,0</sub> |  | 0.5 | 0.2 | 1.0 | 12.0 |
| Jalen Wilson | 48% | 13.5<br><sub>-,6,-,4,-</sub> | 5.1<br><sub>-,3,-,0,-</sub> |  | 2.2<br><sub>-,1,-,0,-</sub> |  | 0.9<br><sub>-,0,-,0,-</sub> |  | 0.5<br><sub>-,1,-,0,-</sub> |  | 0.4 | 0.1 | 0.6 | 8.2 |
| Dorian Finney-Smith | 52% | 13.3<br><sub>-,-,4,-,8</sub> | 3.3<br><sub>-,-,2,-,0</sub> |  | 2.0<br><sub>-,-,1,-,0</sub> |  | 0.8<br><sub>-,-,0,-,0</sub> |  | 0.3<br><sub>-,-,0,-,0</sub> |  | 0.4 | 0.1 | 0.4 | 6.0 |
| Rafael Castro | 2% | 8.2 | 3.6 |  | 1.5 |  | 0.7 |  | 0.2 |  | 0.2 | 0.2 | 0.4 | 5.8 |

</details>

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Vassell | 99% | 35.7<br><sub>35,31,-,32,37</sub> | 19.4<br><sub>8,21,-,5,15</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>3,6,-,2,7</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.2<br><sub>2,5,-,3,1</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>0,3,-,1,3</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 1.4 | 0.5 | 1.6 | 28.3 |
| Julian Champagnie | 99% | 33.6<br><sub>31,33,35,32,35</sub> | 14.9<br><sub>14,24,8,11,7</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>5,9,7,7,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>0,1,4,2,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 2.5<br><sub>4,4,2,2,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.6 | 1.4 | 23.5 |
| Dylan Harper | 99% | 33.6<br><sub>32,34,32,35,35</sub> | 25.1<br><sub>25,13,30,21,4</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 5.5<br><sub>3,7,5,8,3</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>4,7,7,2,9</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.4<br><sub>1,0,2,1,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.3 | 3.1 | 36.8 |
| Tobias Harris | 98% | 29.0<br><sub>23,-,26,23,22</sub> | 16.5<br><sub>10,-,16,5,8</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>12,-,3,8,8</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>1,-,2,4,1</sub> |  | 1.3<br><sub>0,-,3,0,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.2 | 0.6 | 1.9 | 25.7 |
| Carter Bryant | 99% | 28.8<br><sub>20,30,27,17,16</sub> | 10.5<br><sub>3,5,19,8,5</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 4.9<br><sub>0,7,8,1,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>2,2,1,0,0</sub> |  | 1.6<br><sub>1,1,4,1,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.7 | 1.5 | 17.4 |
| Harrison Barnes | 67% | 21.4<br><sub>-,20,6,3,-</sub> | 7.5<br><sub>-,3,0,0,-</sub> |  | 2.6<br><sub>-,1,0,1,-</sub> |  | 1.4<br><sub>-,1,0,0,-</sub> |  | 1.0<br><sub>-,1,0,0,-</sub> |  | 0.5 | 0.2 | 0.8 | 11.5 |
| Ja'Kobi Gillespie | 88% | 20.4<br><sub>3,4,15,13,11</sub> | 6.5<br><sub>0,0,2,2,5</sub> |  | 1.7<br><sub>0,0,1,0,0</sub> |  | 1.7<br><sub>0,0,1,2,0</sub> |  | 0.9<br><sub>0,0,0,0,1</sub> |  | 1.0 | 0.2 | 0.9 | 9.9 |
| Luke Kornet | 99% | 19.0<br><sub>12,13,22,4,13</sub> | 5.2<br><sub>4,0,6,0,4</sub> | 7.5 · –<br><sub>o 41% · u 59%</sub> | 5.4<br><sub>4,3,5,1,3</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>0,0,3,0,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.6 | 0.6 | 12.6 |
| Tarris Reed Jr. | 67% | 15.2<br><sub>2,1,21,10,-</sub> | 5.1<br><sub>0,0,6,3,-</sub> |  | 5.8<br><sub>0,1,9,1,-</sub> |  | 0.8<br><sub>0,0,2,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.4 | 0.7 | 1.2 | 11.7 |
| David Jones Garcia | 52% | 13.0<br><sub>-,1,10,-,-</sub> | 5.3<br><sub>-,0,2,-,-</sub> |  | 2.8<br><sub>-,0,4,-,-</sub> |  | 2.0<br><sub>-,0,3,-,-</sub> |  | 0.4<br><sub>-,0,0,-,-</sub> |  | 0.6 | 0.3 | 0.9 | 10.1 |

</details>

<details><summary>if Stephon Castle plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nickeil Alexander-Walker (ATL) | 99% | 34.5<br><sub>33,32,36,32,31</sub> | 22.2<br><sub>32,24,22,19,12</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>4,7,3,2,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>4,6,2,5,4</sub> | 2.5<br><sub>o 62% · u 38%</sub> | 2.8<br><sub>5,3,3,1,1</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.5 | 2.3 | 29.6 |
| Dyson Daniels (ATL) | 99% | 34.3<br><sub>35,33,34,31,35</sub> | 12.0<br><sub>12,8,6,2,22</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 8.3<br><sub>11,9,6,6,14</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 6.1<br><sub>8,7,7,6,4</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 0.6<br><sub>0,0,0,0,2</sub> |  | 2.4 | 0.4 | 1.7 | 26.4 |
| Luguentz Dort (ATL) | 99% | 34.1<br><sub>33,30,33,29,33</sub> | 13.7<br><sub>11,6,15,27,19</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>5,4,5,9,2</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>4,0,2,4,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>0,2,3,4,4</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.3 | 1.2 | 19.9 |
| Kingston Flemings (ATL) | 96% | 33.7<br><sub>35,33,36,26,35</sub> | 13.0<br><sub>19,12,14,11,12</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>6,2,6,2,1</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 6.6<br><sub>3,6,8,5,8</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 0.8<br><sub>2,2,0,0,0</sub> |  | 0.9 | 0.2 | 3.0 | 23.5 |
| Onyeka Okongwu (ATL) | 99% | 33.7<br><sub>29,26,36,26,33</sub> | 18.9<br><sub>17,9,28,21,29</sub> | 15.5 · –<br><sub>o 54% · u 46%</sub> | 8.1<br><sub>8,8,10,5,8</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>2,3,5,2,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>3,1,6,3,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.8 | 1.8 | 30.1 |
| Zuby Ejiofor (ATL) | 98% | 25.0<br><sub>20,18,18,21,20</sub> | 9.3<br><sub>9,8,12,13,6</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>8,3,1,9,3</sub> |  | 1.7<br><sub>1,1,0,0,3</sub> |  | 1.0<br><sub>2,1,2,2,0</sub> |  | 0.7 | 0.5 | 1.0 | 16.4 |
| Jock Landale (ATL) | 86% | 18.8<br><sub>19,22,12,21,15</sub> | 8.3<br><sub>4,9,0,11,5</sub> |  | 4.7<br><sub>5,5,3,6,3</sub> |  | 1.6<br><sub>1,4,2,2,1</sub> |  | 0.7<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.4 | 0.8 | 14.6 |
| RayJ Dennis (ATL) | 67% | 16.4<br><sub>-,9,11,22,13</sub> | 6.9<br><sub>-,5,2,9,2</sub> |  | 2.4<br><sub>-,0,0,4,2</sub> |  | 2.6<br><sub>-,1,0,5,2</sub> |  | 0.7<br><sub>-,1,0,0,0</sub> |  | 0.5 | 0.2 | 1.0 | 11.8 |
| Dorian Finney-Smith (ATL) | 52% | 13.3<br><sub>-,-,4,-,8</sub> | 3.2<br><sub>-,-,2,-,0</sub> |  | 2.0<br><sub>-,-,1,-,0</sub> |  | 0.8<br><sub>-,-,0,-,0</sub> |  | 0.3<br><sub>-,-,0,-,0</sub> |  | 0.4 | 0.1 | 0.4 | 5.9 |
| Jalen Wilson (ATL) | 48% | 13.3<br><sub>-,6,-,4,-</sub> | 5.0<br><sub>-,3,-,0,-</sub> |  | 2.2<br><sub>-,1,-,0,-</sub> |  | 0.9<br><sub>-,0,-,0,-</sub> |  | 0.5<br><sub>-,1,-,0,-</sub> |  | 0.4 | 0.1 | 0.6 | 8.1 |
| Rafael Castro (ATL) | 2% | 8.6 | 3.6 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.2 | 0.2 | 0.4 | 6.1 |
| Stephon Castle (SAS) | 100% | 34.9<br><sub>36,32,31,33,35</sub> | 21.9<br><sub>15,16,25,14,4</sub> | 19.5 · – | 5.4<br><sub>4,4,3,1,3</sub> | 5.5 | 8.2<br><sub>10,9,6,7,7</sub> | 7.5 | 2.2<br><sub>2,2,4,3,1</sub> | 1.5 | 1.3 | 0.5 | 3.6 | 35.5 |
| Devin Vassell (SAS) | 99% | 34.9<br><sub>35,31,-,32,37</sub> | 16.7<br><sub>8,21,-,5,15</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>3,6,-,2,7</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 3.5<br><sub>2,5,-,3,1</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>0,3,-,1,3</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 1.4 | 0.5 | 1.3 | 24.6 |
| Julian Champagnie (SAS) | 99% | 33.8<br><sub>31,33,35,32,35</sub> | 13.4<br><sub>14,24,8,11,7</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>5,9,7,7,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>0,1,4,2,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 2.5<br><sub>4,4,2,2,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.6 | 1.0 | 21.6 |
| Dylan Harper (SAS) | 99% | 33.4<br><sub>32,34,32,35,35</sub> | 22.1<br><sub>25,13,30,21,4</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 5.4<br><sub>3,7,5,8,3</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>4,7,7,2,9</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>1,0,2,1,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.3 | 2.6 | 33.3 |
| Tobias Harris (SAS) | 98% | 26.4<br><sub>23,-,26,23,22</sub> | 13.4<br><sub>10,-,16,5,8</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 6.1<br><sub>12,-,3,8,8</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>1,-,2,4,1</sub> |  | 1.1<br><sub>0,-,3,0,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.6 | 1.4 | 21.7 |
| Carter Bryant (SAS) | 99% | 24.7<br><sub>20,30,27,17,16</sub> | 8.1<br><sub>3,5,19,8,5</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>0,7,8,1,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>2,2,1,0,0</sub> |  | 1.3<br><sub>1,1,4,1,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.6 | 1.0 | 13.8 |
| Harrison Barnes (SAS) | 67% | 16.2<br><sub>-,20,6,3,-</sub> | 5.4<br><sub>-,3,0,0,-</sub> |  | 2.0<br><sub>-,1,0,1,-</sub> |  | 1.0<br><sub>-,1,0,0,-</sub> |  | 0.7<br><sub>-,1,0,0,-</sub> |  | 0.4 | 0.2 | 0.5 | 8.4 |
| Luke Kornet (SAS) | 99% | 15.6<br><sub>12,13,22,4,13</sub> | 4.0<br><sub>4,0,6,0,4</sub> | 7.5 · –<br><sub>o 41% · u 59%</sub> | 4.5<br><sub>4,3,5,1,3</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>0,0,3,0,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.4 | 9.9 |
| Ja'Kobi Gillespie (SAS) | 88% | 14.2<br><sub>3,4,15,13,11</sub> | 4.2<br><sub>0,0,2,2,5</sub> |  | 1.2<br><sub>0,0,1,0,0</sub> |  | 1.3<br><sub>0,0,1,2,0</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.7 | 0.2 | 0.5 | 6.7 |
| Tarris Reed Jr. (SAS) | 67% | 11.5<br><sub>2,1,21,10,-</sub> | 3.2<br><sub>0,0,6,3,-</sub> |  | 4.4<br><sub>0,1,9,1,-</sub> |  | 0.5<br><sub>0,0,2,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.6 | 0.8 | 8.1 |
| David Jones Garcia (SAS) | 52% | 9.0<br><sub>-,1,10,-,-</sub> | 3.5<br><sub>-,0,2,-,-</sub> |  | 2.0<br><sub>-,0,4,-,-</sub> |  | 1.4<br><sub>-,0,3,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.4 | 0.2 | 0.6 | 6.9 |

</details>


### IND @ DEN
Out: Trevon Brazile (DEN), DeMar DeRozan (DEN), Spencer Jones (DEN), Tyrese Haliburton (IND), Quenton Jackson (IND), Aaron Nesmith (IND), Ben Sheppard (IND), Pascal Siakam (IND)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.6–122.4 | IND 21% | 4.86 / 1.26 | DEN -11.5 | 232.5 | DEN -11.5 covers 51%; o231.5 53% |
| Expected (weighted by chance each plays) | 111.3–121.9 | IND 23% | 4.43 / 1.29 | DEN -10.5 | 232.5 | DEN -11.5 covers 48%; o231.5 53% |
| if Rui Hachimura plays | 110.3–122.7 | IND 20% | 5.13 / 1.24 | DEN -12.5 | 232.5 | DEN -11.5 covers 53%; o231.5 53% |
| if T.J. McConnell plays | 111.6–121.6 | IND 24% | 4.10 / 1.32 | DEN -10.5 | 233.5 | DEN -11.5 covers 46%; o231.5 53% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Rui Hachimura (DEN) | Doubtful | 20% | 28.3 | 13.0 | 5.3 | 1.3 | 1.8 | 0.8 | 0.3 | 0.9 | 19.6 | full tables below |
| Johnny Furphy (IND) | Questionable | 55% | 19.0 | 7.0 | 4.3 | 1.6 | 0.6 | 0.7 | 0.2 | 1.1 | 12.8 | small |
| T.J. McConnell (IND) | Questionable | 55% | 22.8 | 12.9 | 3.2 | 7.3 | 0.3 | 1.3 | 0.2 | 1.9 | 23.4 | full tables below |

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 98% | 34.5<br><sub>37,33,37,27,31</sub> | 18.1<br><sub>10,21,12,4,10</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>5,5,2,5,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 9.8<br><sub>9,10,9,9,6</sub> | 7.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>2,3,2,0,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.2 | 3.2 | 31.3 |
| Kelly Oubre Jr. | 98% | 33.4<br><sub>24,26,29,26,30</sub> | 18.9<br><sub>9,12,11,6,18</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 5.1<br><sub>3,1,3,7,8</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>0,2,0,0,0</sub> |  | 2.0<br><sub>0,1,1,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.6 | 1.7 | 26.1 |
| Ivica Zubac | 98% | 30.4<br><sub>28,29,25,27,34</sub> | 16.0<br><sub>16,16,8,13,14</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 11.5<br><sub>10,13,9,8,14</sub> | 10.5<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>2,1,0,1,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.6 | 2.0 | 30.2 |
| Blake Wesley | 80% | 25.1<br><sub>-,16,19,27,14</sub> | 8.3<br><sub>-,7,3,2,5</sub> |  | 3.1<br><sub>-,1,3,5,0</sub> |  | 4.4<br><sub>-,1,6,6,0</sub> |  | 0.7<br><sub>-,1,1,0,1</sub> |  | 1.0 | 0.2 | 1.7 | 15.8 |
| Obi Toppin | 98% | 24.9<br><sub>21,17,20,23,17</sub> | 16.3<br><sub>9,16,12,25,6</sub> |  | 4.7<br><sub>1,7,5,5,2</sub> |  | 2.4<br><sub>2,2,3,0,1</sub> |  | 2.3<br><sub>3,4,2,5,1</sub> |  | 0.7 | 0.2 | 1.4 | 23.4 |
| Braden Smith | 72% | 23.2<br><sub>6,-,-,-,-</sub> | 7.6<br><sub>0,-,-,-,-</sub> |  | 3.0<br><sub>1,-,-,-,-</sub> |  | 5.3<br><sub>1,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 1.1 | 0.3 | 1.7 | 15.9 |
| Jalen Slawson | 98% | 21.9<br><sub>27,13,16,8,7</sub> | 8.0<br><sub>8,0,6,0,3</sub> |  | 4.8<br><sub>9,2,2,1,3</sub> |  | 2.8<br><sub>4,1,2,0,0</sub> |  | 0.8<br><sub>1,0,2,0,1</sub> |  | 1.1 | 0.7 | 1.2 | 15.6 |
| Kobe Brown | 52% | 19.7<br><sub>1,-,-,-,-</sub> | 8.1<br><sub>2,-,-,-,-</sub> |  | 3.8<br><sub>1,-,-,-,-</sub> |  | 2.0<br><sub>0,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.6 | 0.2 | 1.1 | 13.8 |
| Larry Nance Jr. | 88% | 19.5<br><sub>-,16,5,11,12</sub> | 7.9<br><sub>-,7,7,4,5</sub> |  | 3.8<br><sub>-,3,1,0,3</sub> |  | 1.4<br><sub>-,2,0,0,0</sub> |  | 1.0<br><sub>-,1,1,0,1</sub> |  | 0.8 | 0.3 | 0.8 | 13.1 |
| Jarace Walker | 52% | 19.5<br><sub>1,-,-,4,-</sub> | 9.8<br><sub>0,-,-,3,-</sub> |  | 4.5<br><sub>0,-,-,1,-</sub> |  | 2.3<br><sub>0,-,-,0,-</sub> |  | 1.1<br><sub>0,-,-,1,-</sub> |  | 0.7 | 0.2 | 1.1 | 16.5 |
| Jay Huff | 64% | 17.4<br><sub>10,-,10,5,-</sub> | 8.7<br><sub>0,-,0,2,-</sub> |  | 3.2<br><sub>1,-,2,1,-</sub> |  | 1.3<br><sub>1,-,0,0,-</sub> |  | 1.1<br><sub>0,-,0,0,-</sub> |  | 0.4 | 0.9 | 0.8 | 13.3 |

</details>

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 36.3<br><sub>39,39,26,30,37</sub> | 27.1<br><sub>33,29,15,39,27</sub> | 26.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>5,7,3,7,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 6.1<br><sub>10,10,5,7,7</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 3.2<br><sub>4,3,1,8,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.7 | 2.3 | 37.6 |
| Nikola Jokic | 99% | 36.0<br><sub>39,37,29,30,36</sub> | 25.6<br><sub>29,18,13,14,22</sub> | 24.5 · –<br><sub>o 50% · u 50%</sub> | 11.2<br><sub>11,4,8,6,14</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 9.6<br><sub>9,7,12,10,14</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>2,1,1,2,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.4 | 0.8 | 3.4 | 46.4 |
| Christian Braun | 99% | 31.5<br><sub>33,33,19,18,30</sub> | 12.0<br><sub>6,9,4,9,13</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>3,5,4,2,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>3,4,1,2,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.2<br><sub>0,2,0,1,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.4 | 0.9 | 18.8 |
| Cameron Johnson | 99% | 29.4<br><sub>27,29,20,20,32</sub> | 13.6<br><sub>8,14,12,11,15</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>3,5,3,5,5</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>1,0,1,4,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>2,2,2,1,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.0 | 0.3 | 0.9 | 19.9 |
| Derrick Jones Jr. | 99% | 28.4<br><sub>-,21,18,23,33</sub> | 10.9<br><sub>-,12,9,12,10</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>-,3,11,4,8</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.1<br><sub>-,1,0,1,0</sub> |  | 1.1<br><sub>-,2,1,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.1 | 1.0 | 0.9 | 17.1 |
| Kris Dunn | 99% | 21.8<br><sub>-,16,20,20,26</sub> | 5.2<br><sub>-,5,4,11,0</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>-,1,3,2,1</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 3.1<br><sub>-,2,7,5,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 0.6<br><sub>-,1,1,3,0</sub> |  | 1.7 | 0.3 | 0.9 | 11.2 |
| Julian Strawther | 96% | 20.3<br><sub>22,9,17,21,25</sub> | 11.1<br><sub>10,0,13,15,19</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>1,2,3,6,3</sub> |  | 1.6<br><sub>2,1,1,2,2</sub> |  | 1.5<br><sub>2,0,1,3,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.6 | 0.1 | 1.0 | 15.6 |
| Marvin Bagley III | 99% | 14.6<br><sub>20,11,19,14,12</sub> | 6.8<br><sub>6,6,13,2,6</sub> |  | 4.0<br><sub>5,2,6,3,3</sub> |  | 0.8<br><sub>0,0,1,1,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.5 | 11.6 |
| Bryce Hopkins | 58% | 12.0<br><sub>-,-,-,-,9</sub> | 4.1<br><sub>-,-,-,-,4</sub> |  | 2.2<br><sub>-,-,-,-,5</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 6.7 |
| Ryan Nembhard | 64% | 9.0<br><sub>9,-,9,5,-</sub> | 3.1<br><sub>0,-,2,1,-</sub> |  | 1.0<br><sub>2,-,0,1,-</sub> |  | 1.7<br><sub>2,-,4,0,-</sub> |  | 0.1<br><sub>0,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.8 |
| Cam Whitmore | 58% | 8.7<br><sub>-,-,-,-,-</sub> | 4.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 6.6 |
| Tyus Jones | 52% | 7.8<br><sub>-,-,5,3,-</sub> | 2.1<br><sub>-,-,0,1,-</sub> |  | 0.8<br><sub>-,-,2,0,-</sub> |  | 1.2<br><sub>-,-,1,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.1 |
| Alpha Diallo | 52% | 7.5<br><sub>-,-,9,5,-</sub> | 2.6<br><sub>-,-,3,3,-</sub> |  | 1.3<br><sub>-,-,2,1,-</sub> |  | 0.5<br><sub>-,-,0,1,-</sub> |  | 0.2<br><sub>-,-,1,1,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.4 |
| DaRon Holmes II | 52% | 6.4<br><sub>-,-,-,4,-</sub> | 2.8<br><sub>-,-,-,2,-</sub> |  | 1.3<br><sub>-,-,-,2,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.1 | 0.1 | 0.3 | 4.5 |

</details>

<details><summary>if Rui Hachimura plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray (DEN) | 99% | 34.5<br><sub>39,39,26,30,37</sub> | 25.5<br><sub>33,29,15,39,27</sub> | 26.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>5,7,3,7,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 6.1<br><sub>10,10,5,7,7</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 3.1<br><sub>4,3,1,8,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.7 | 2.2 | 35.8 |
| Nikola Jokic (DEN) | 99% | 34.2<br><sub>39,37,29,30,36</sub> | 24.1<br><sub>29,18,13,14,22</sub> | 24.5 · –<br><sub>o 50% · u 50%</sub> | 10.9<br><sub>11,4,8,6,14</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 10.0<br><sub>9,7,12,10,14</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>2,1,1,2,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.4 | 0.8 | 3.2 | 45.0 |
| Christian Braun (DEN) | 99% | 29.1<br><sub>33,33,19,18,30</sub> | 11.2<br><sub>6,9,4,9,13</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>3,5,4,2,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>3,4,1,2,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1<br><sub>0,2,0,1,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.4 | 0.9 | 17.6 |
| Rui Hachimura (DEN) | 100% | 28.3<br><sub>-,33,22,30,-</sub> | 13.0<br><sub>-,9,23,12,-</sub> |  | 5.3<br><sub>-,6,4,6,-</sub> |  | 1.3<br><sub>-,0,2,0,-</sub> |  | 1.8<br><sub>-,1,4,2,-</sub> |  | 0.8 | 0.3 | 0.9 | 19.6 |
| Cameron Johnson (DEN) | 99% | 26.7<br><sub>27,29,20,20,32</sub> | 12.5<br><sub>8,14,12,11,15</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>3,5,3,5,5</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>1,0,1,4,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>2,2,2,1,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.0 | 0.3 | 0.8 | 18.4 |
| Derrick Jones Jr. (DEN) | 99% | 25.3<br><sub>-,21,18,23,33</sub> | 9.8<br><sub>-,12,9,12,10</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>-,3,11,4,8</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.0<br><sub>-,1,0,1,0</sub> |  | 1.0<br><sub>-,2,1,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.9 | 0.8 | 15.4 |
| Kris Dunn (DEN) | 99% | 19.9<br><sub>-,16,20,20,26</sub> | 4.8<br><sub>-,5,4,11,0</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>-,1,3,2,1</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 3.0<br><sub>-,2,7,5,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 0.5<br><sub>-,1,1,3,0</sub> |  | 1.6 | 0.3 | 0.9 | 10.6 |
| Julian Strawther (DEN) | 96% | 18.1<br><sub>22,9,17,21,25</sub> | 9.9<br><sub>10,0,13,15,19</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>1,2,3,6,3</sub> |  | 1.6<br><sub>2,1,1,2,2</sub> |  | 1.3<br><sub>2,0,1,3,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.6 | 0.1 | 0.9 | 14.0 |
| Marvin Bagley III (DEN) | 99% | 13.5<br><sub>20,11,19,14,12</sub> | 6.6<br><sub>6,6,13,2,6</sub> |  | 3.8<br><sub>5,2,6,3,3</sub> |  | 0.7<br><sub>0,0,1,1,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.4 | 0.5 | 11.1 |
| Bryce Hopkins (DEN) | 58% | 8.6<br><sub>-,-,-,-,9</sub> | 3.0<br><sub>-,-,-,-,4</sub> |  | 1.7<br><sub>-,-,-,-,5</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.1 | 0.4 | 5.0 |
| Ryan Nembhard (DEN) | 64% | 7.1<br><sub>9,-,9,5,-</sub> | 2.4<br><sub>0,-,2,1,-</sub> |  | 0.8<br><sub>2,-,0,1,-</sub> |  | 1.5<br><sub>2,-,4,0,-</sub> |  | 0.1<br><sub>0,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.7 |
| Cam Whitmore (DEN) | 58% | 7.1<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.5 |
| Tyus Jones (DEN) | 52% | 6.3<br><sub>-,-,5,3,-</sub> | 1.8<br><sub>-,-,0,1,-</sub> |  | 0.6<br><sub>-,-,2,0,-</sub> |  | 1.1<br><sub>-,-,1,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.6 |
| Alpha Diallo (DEN) | 52% | 5.9<br><sub>-,-,9,5,-</sub> | 2.1<br><sub>-,-,3,3,-</sub> |  | 1.0<br><sub>-,-,2,1,-</sub> |  | 0.5<br><sub>-,-,0,1,-</sub> |  | 0.1<br><sub>-,-,1,1,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.6 |
| DaRon Holmes II (DEN) | 52% | 5.7<br><sub>-,-,-,4,-</sub> | 2.5<br><sub>-,-,-,2,-</sub> |  | 1.1<br><sub>-,-,-,2,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.1 | 0.1 | 0.3 | 4.0 |
| Andrew Nembhard (IND) | 98% | 34.5<br><sub>37,33,37,27,31</sub> | 18.0<br><sub>10,21,12,4,10</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>5,5,2,5,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 9.9<br><sub>9,10,9,9,6</sub> | 7.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>2,3,2,0,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.2 | 3.2 | 31.2 |
| Kelly Oubre Jr. (IND) | 98% | 33.4<br><sub>24,26,29,26,30</sub> | 18.9<br><sub>9,12,11,6,18</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 5.1<br><sub>3,1,3,7,8</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>0,2,0,0,0</sub> |  | 2.0<br><sub>0,1,1,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.6 | 1.7 | 26.1 |
| Ivica Zubac (IND) | 98% | 30.4<br><sub>28,29,25,27,34</sub> | 15.9<br><sub>16,16,8,13,14</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 11.5<br><sub>10,13,9,8,14</sub> | 10.5<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>2,1,0,1,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.6 | 1.9 | 30.1 |
| Obi Toppin (IND) | 98% | 25.1<br><sub>21,17,20,23,17</sub> | 16.4<br><sub>9,16,12,25,6</sub> |  | 4.7<br><sub>1,7,5,5,2</sub> |  | 2.4<br><sub>2,2,3,0,1</sub> |  | 2.3<br><sub>3,4,2,5,1</sub> |  | 0.7 | 0.2 | 1.4 | 23.6 |
| Blake Wesley (IND) | 80% | 24.9<br><sub>-,16,19,27,14</sub> | 8.2<br><sub>-,7,3,2,5</sub> |  | 3.0<br><sub>-,1,3,5,0</sub> |  | 4.4<br><sub>-,1,6,6,0</sub> |  | 0.7<br><sub>-,1,1,0,1</sub> |  | 1.0 | 0.2 | 1.7 | 15.7 |
| Braden Smith (IND) | 72% | 23.3<br><sub>6,-,-,-,-</sub> | 7.7<br><sub>0,-,-,-,-</sub> |  | 3.0<br><sub>1,-,-,-,-</sub> |  | 5.3<br><sub>1,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 1.1 | 0.3 | 1.7 | 15.9 |
| Jalen Slawson (IND) | 98% | 21.9<br><sub>27,13,16,8,7</sub> | 8.0<br><sub>8,0,6,0,3</sub> |  | 4.8<br><sub>9,2,2,1,3</sub> |  | 2.7<br><sub>4,1,2,0,0</sub> |  | 0.8<br><sub>1,0,2,0,1</sub> |  | 1.1 | 0.7 | 1.2 | 15.6 |
| Kobe Brown (IND) | 52% | 19.6<br><sub>1,-,-,-,-</sub> | 8.0<br><sub>2,-,-,-,-</sub> |  | 3.7<br><sub>1,-,-,-,-</sub> |  | 1.9<br><sub>0,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.5 | 0.2 | 1.1 | 13.7 |
| Larry Nance Jr. (IND) | 88% | 19.5<br><sub>-,16,5,11,12</sub> | 7.9<br><sub>-,7,7,4,5</sub> |  | 3.9<br><sub>-,3,1,0,3</sub> |  | 1.4<br><sub>-,2,0,0,0</sub> |  | 1.0<br><sub>-,1,1,0,1</sub> |  | 0.8 | 0.3 | 0.8 | 13.1 |
| Jarace Walker (IND) | 52% | 19.5<br><sub>1,-,-,4,-</sub> | 9.9<br><sub>0,-,-,3,-</sub> |  | 4.5<br><sub>0,-,-,1,-</sub> |  | 2.3<br><sub>0,-,-,0,-</sub> |  | 1.1<br><sub>0,-,-,1,-</sub> |  | 0.7 | 0.2 | 1.1 | 16.6 |
| Jay Huff (IND) | 64% | 17.5<br><sub>10,-,10,5,-</sub> | 8.8<br><sub>0,-,0,2,-</sub> |  | 3.3<br><sub>1,-,2,1,-</sub> |  | 1.3<br><sub>1,-,0,0,-</sub> |  | 1.1<br><sub>0,-,0,0,-</sub> |  | 0.4 | 0.9 | 0.8 | 13.3 |

</details>

<details><summary>if T.J. McConnell plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray (DEN) | 99% | 36.2<br><sub>39,39,26,30,37</sub> | 26.9<br><sub>33,29,15,39,27</sub> | 26.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>5,7,3,7,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 6.1<br><sub>10,10,5,7,7</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 3.2<br><sub>4,3,1,8,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.7 | 2.3 | 37.4 |
| Nikola Jokic (DEN) | 99% | 36.0<br><sub>39,37,29,30,36</sub> | 25.6<br><sub>29,18,13,14,22</sub> | 24.5 · –<br><sub>o 50% · u 50%</sub> | 11.2<br><sub>11,4,8,6,14</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 9.6<br><sub>9,7,12,10,14</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>2,1,1,2,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.5 | 0.8 | 3.3 | 46.4 |
| Christian Braun (DEN) | 99% | 31.5<br><sub>33,33,19,18,30</sub> | 12.0<br><sub>6,9,4,9,13</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>3,5,4,2,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>3,4,1,2,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.2<br><sub>0,2,0,1,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.4 | 0.9 | 18.8 |
| Cameron Johnson (DEN) | 99% | 29.4<br><sub>27,29,20,20,32</sub> | 13.6<br><sub>8,14,12,11,15</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>3,5,3,5,5</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>1,0,1,4,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>2,2,2,1,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.0 | 0.3 | 0.9 | 19.9 |
| Derrick Jones Jr. (DEN) | 99% | 28.6<br><sub>-,21,18,23,33</sub> | 11.0<br><sub>-,12,9,12,10</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>-,3,11,4,8</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.1<br><sub>-,1,0,1,0</sub> |  | 1.2<br><sub>-,2,1,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.1 | 1.0 | 0.9 | 17.2 |
| Kris Dunn (DEN) | 99% | 21.6<br><sub>-,16,20,20,26</sub> | 5.1<br><sub>-,5,4,11,0</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>-,1,3,2,1</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 3.1<br><sub>-,2,7,5,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 0.6<br><sub>-,1,1,3,0</sub> |  | 1.7 | 0.3 | 0.9 | 11.1 |
| Julian Strawther (DEN) | 96% | 20.3<br><sub>22,9,17,21,25</sub> | 11.2<br><sub>10,0,13,15,19</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>1,2,3,6,3</sub> |  | 1.6<br><sub>2,1,1,2,2</sub> |  | 1.5<br><sub>2,0,1,3,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.6 | 0.2 | 1.0 | 15.6 |
| Marvin Bagley III (DEN) | 99% | 14.6<br><sub>20,11,19,14,12</sub> | 6.8<br><sub>6,6,13,2,6</sub> |  | 4.0<br><sub>5,2,6,3,3</sub> |  | 0.8<br><sub>0,0,1,1,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.5 | 11.6 |
| Bryce Hopkins (DEN) | 58% | 12.0<br><sub>-,-,-,-,9</sub> | 4.1<br><sub>-,-,-,-,4</sub> |  | 2.2<br><sub>-,-,-,-,5</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 6.7 |
| Ryan Nembhard (DEN) | 64% | 9.1<br><sub>9,-,9,5,-</sub> | 3.1<br><sub>0,-,2,1,-</sub> |  | 1.0<br><sub>2,-,0,1,-</sub> |  | 1.7<br><sub>2,-,4,0,-</sub> |  | 0.1<br><sub>0,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.8 |
| Cam Whitmore (DEN) | 58% | 8.8<br><sub>-,-,-,-,-</sub> | 4.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 6.6 |
| Tyus Jones (DEN) | 52% | 7.8<br><sub>-,-,5,3,-</sub> | 2.1<br><sub>-,-,0,1,-</sub> |  | 0.8<br><sub>-,-,2,0,-</sub> |  | 1.2<br><sub>-,-,1,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.1 |
| Alpha Diallo (DEN) | 52% | 7.5<br><sub>-,-,9,5,-</sub> | 2.6<br><sub>-,-,3,3,-</sub> |  | 1.3<br><sub>-,-,2,1,-</sub> |  | 0.5<br><sub>-,-,0,1,-</sub> |  | 0.2<br><sub>-,-,1,1,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.4 |
| DaRon Holmes II (DEN) | 52% | 6.4<br><sub>-,-,-,4,-</sub> | 2.8<br><sub>-,-,-,2,-</sub> |  | 1.3<br><sub>-,-,-,2,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.4 |
| Andrew Nembhard (IND) | 98% | 33.6<br><sub>37,33,37,27,31</sub> | 17.0<br><sub>10,21,12,4,10</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>5,5,2,5,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 9.1<br><sub>9,10,9,9,6</sub> | 7.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>2,3,2,0,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.2 | 2.8 | 29.3 |
| Kelly Oubre Jr. (IND) | 98% | 32.4<br><sub>24,26,29,26,30</sub> | 17.4<br><sub>9,12,11,6,18</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 4.9<br><sub>3,1,3,7,8</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>0,2,0,0,0</sub> |  | 2.0<br><sub>0,1,1,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.6 | 1.6 | 24.1 |
| Ivica Zubac (IND) | 98% | 30.2<br><sub>28,29,25,27,34</sub> | 15.3<br><sub>16,16,8,13,14</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 11.2<br><sub>10,13,9,8,14</sub> | 10.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>2,1,0,1,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.6 | 1.8 | 29.0 |
| Obi Toppin (IND) | 98% | 24.8<br><sub>21,17,20,23,17</sub> | 15.1<br><sub>9,16,12,25,6</sub> |  | 4.7<br><sub>1,7,5,5,2</sub> |  | 2.3<br><sub>2,2,3,0,1</sub> |  | 2.2<br><sub>3,4,2,5,1</sub> |  | 0.7 | 0.3 | 1.3 | 22.1 |
| T.J. McConnell (IND) | 100% | 22.8<br><sub>16,16,-,21,17</sub> | 12.9<br><sub>6,13,-,6,10</sub> |  | 3.2<br><sub>1,2,-,4,3</sub> |  | 7.3<br><sub>3,6,-,8,4</sub> |  | 0.3<br><sub>0,0,-,0,0</sub> |  | 1.3 | 0.2 | 1.9 | 23.4 |
| Blake Wesley (IND) | 80% | 22.6<br><sub>-,16,19,27,14</sub> | 6.9<br><sub>-,7,3,2,5</sub> |  | 2.8<br><sub>-,1,3,5,0</sub> |  | 3.9<br><sub>-,1,6,6,0</sub> |  | 0.5<br><sub>-,1,1,0,1</sub> |  | 1.0 | 0.3 | 1.4 | 13.5 |
| Jalen Slawson (IND) | 98% | 20.4<br><sub>27,13,16,8,7</sub> | 7.0<br><sub>8,0,6,0,3</sub> |  | 4.5<br><sub>9,2,2,1,3</sub> |  | 2.4<br><sub>4,1,2,0,0</sub> |  | 0.7<br><sub>1,0,2,0,1</sub> |  | 1.0 | 0.7 | 1.0 | 13.8 |
| Braden Smith (IND) | 72% | 19.8<br><sub>6,-,-,-,-</sub> | 6.1<br><sub>0,-,-,-,-</sub> |  | 2.5<br><sub>1,-,-,-,-</sub> |  | 4.5<br><sub>1,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.9 | 0.3 | 1.3 | 13.0 |
| Larry Nance Jr. (IND) | 88% | 18.0<br><sub>-,16,5,11,12</sub> | 6.9<br><sub>-,7,7,4,5</sub> |  | 3.6<br><sub>-,3,1,0,3</sub> |  | 1.2<br><sub>-,2,0,0,0</sub> |  | 0.9<br><sub>-,1,1,0,1</sub> |  | 0.8 | 0.3 | 0.7 | 11.7 |
| Jarace Walker (IND) | 52% | 17.9<br><sub>1,-,-,4,-</sub> | 8.4<br><sub>0,-,-,3,-</sub> |  | 4.2<br><sub>0,-,-,1,-</sub> |  | 1.9<br><sub>0,-,-,0,-</sub> |  | 1.0<br><sub>0,-,-,1,-</sub> |  | 0.6 | 0.3 | 1.0 | 14.5 |
| Kobe Brown (IND) | 52% | 17.1<br><sub>1,-,-,-,-</sub> | 6.5<br><sub>2,-,-,-,-</sub> |  | 3.3<br><sub>1,-,-,-,-</sub> |  | 1.6<br><sub>0,-,-,-,-</sub> |  | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.9 | 11.4 |
| Jay Huff (IND) | 64% | 15.8<br><sub>10,-,10,5,-</sub> | 7.3<br><sub>0,-,0,2,-</sub> |  | 3.0<br><sub>1,-,2,1,-</sub> |  | 1.1<br><sub>1,-,0,0,-</sub> |  | 0.9<br><sub>0,-,0,0,-</sub> |  | 0.4 | 0.8 | 0.7 | 11.3 |

</details>


### MIN @ GSW
Out: Jimmy Butler III (GSW), De'Anthony Melton (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW), Joan Beringer (MIN), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN), Bones Hyland (MIN), Terrence Shannon Jr. (MIN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.5–116.2 | MIN 37% | 2.70 / 1.59 | GSW -4.5 | 227.5 | GSW +1.5 covers 66%; o230.5 44% |
| Expected (weighted by chance each plays) | 112.2–116.1 | MIN 39% | 2.54 / 1.65 | GSW -3.5 | 228.5 | GSW +1.5 covers 64%; o230.5 44% |
| if Jonathan Kuminga plays | 112.7–115.7 | MIN 42% | 2.39 / 1.72 | GSW -3.5 | 228.5 | GSW +1.5 covers 61%; o230.5 45% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jonathan Kuminga (MIN) | Questionable | 55% | 34.8 | 17.4 | 6.1 | 3.0 | 1.6 | 1.0 | 0.6 | 2.5 | 26.5 | full tables below |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels | 96% | 37.7<br><sub>39,39,32,36,36</sub> | 22.6<br><sub>15,24,13,9,22</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 6.8<br><sub>5,8,4,6,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 4.6<br><sub>4,4,0,2,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>1,2,1,0,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.5 | 0.9 | 2.9 | 34.0 |
| Ayo Dosunmu | 99% | 37.4<br><sub>42,39,24,36,35</sub> | 22.7<br><sub>28,16,7,14,18</sub> | 18.5 · –<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>10,4,2,2,7</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 5.2<br><sub>3,4,1,6,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>1,2,1,0,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.4 | 2.9 | 32.3 |
| LaMelo Ball | 99% | 35.6<br><sub>39,32,35,31,35</sub> | 24.9<br><sub>22,28,39,11,21</sub> | 21.5 · –<br><sub>o 52% · u 48%</sub> | 5.2<br><sub>5,3,4,5,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 8.8<br><sub>17,8,7,8,4</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>5,2,6,1,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.5 | 0.2 | 3.9 | 38.9 |
| Rudy Gobert | 96% | 34.9<br><sub>18,40,36,40,33</sub> | 12.9<br><sub>5,13,13,23,10</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 12.1<br><sub>5,10,14,18,13</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>3,1,6,3,5</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.2 | 1.7 | 28.0 |
| Trey Lyles | 99% | 31.5<br><sub>26,17,22,20,27</sub> | 12.7<br><sub>21,2,7,8,9</sub> |  | 7.1<br><sub>7,4,5,3,6</sub> |  | 2.3<br><sub>2,4,1,0,3</sub> |  | 1.8<br><sub>4,0,1,2,1</sub> |  | 0.9 | 0.5 | 1.3 | 22.1 |
| Zyon Pullin | 96% | 26.5<br><sub>18,3,19,5,24</sub> | 10.3<br><sub>2,0,7,0,9</sub> |  | 2.9<br><sub>2,0,1,2,1</sub> |  | 3.9<br><sub>2,1,4,3,1</sub> |  | 0.3<br><sub>0,0,0,0,1</sub> |  | 0.9 | 0.2 | 1.3 | 17.1 |
| Johni Broome | 80% | 13.3<br><sub>5,3,2,-,10</sub> | 3.6<br><sub>2,0,0,-,2</sub> |  | 3.9<br><sub>3,1,1,-,4</sub> |  | 0.7<br><sub>0,0,0,-,2</sub> |  | 0.2<br><sub>0,0,0,-,0</sub> |  | 0.5 | 0.6 | 0.7 | 8.2 |
| Cody Williams | 30% | 12.1<br><sub>-,-,-,-,-</sub> | 1.1<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.5 | 3.1 |
| Isaiah Evans | 25% | 11.6<br><sub>-,-,-,-,-</sub> | 10.3<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.4 | 13.2 |

</details>

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 99% | 34.8<br><sub>37,34,33,37,34</sub> | 17.1<br><sub>14,15,29,24,16</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>6,5,4,5,5</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 4.0<br><sub>4,3,11,1,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>2,3,7,5,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.3 | 1.7 | 26.3 |
| Yaxel Lendeborg | 99% | 34.0<br><sub>29,34,33,34,36</sub> | 18.3<br><sub>6,26,13,9,15</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 7.1<br><sub>2,6,4,10,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 4.7<br><sub>6,4,6,8,8</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>0,2,1,1,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.8 | 2.7 | 30.1 |
| Stephen Curry | 82% | 31.1<br><sub>34,31,-,31,30</sub> | 28.7<br><sub>19,31,-,32,23</sub> | 26.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>7,2,-,10,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>7,6,-,3,2</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 4.4<br><sub>2,6,-,5,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.4 | 2.6 | 37.0 |
| Gui Santos | 99% | 25.0<br><sub>27,24,27,23,30</sub> | 10.2<br><sub>12,2,18,2,17</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>4,5,3,1,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>2,3,3,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0<br><sub>0,0,4,0,1</sub> |  | 0.9 | 0.4 | 1.4 | 16.8 |
| Draymond Green | 66% | 24.8<br><sub>-,-,-,31,20</sub> | 5.9<br><sub>-,-,-,4,3</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>-,-,-,5,2</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>-,-,-,8,2</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.9 | 0.6 | 2.2 | 15.1 |
| Brandon Williams | 98% | 17.5<br><sub>18,19,16,16,20</sub> | 11.4<br><sub>12,11,4,17,9</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>0,3,1,1,4</sub> |  | 2.3<br><sub>2,2,3,2,3</sub> |  | 0.7<br><sub>0,0,0,2,0</sub> |  | 0.7 | 0.3 | 1.3 | 15.9 |
| Al Horford | 99% | 17.0<br><sub>22,18,-,13,24</sub> | 5.3<br><sub>9,2,-,0,12</sub> |  | 3.6<br><sub>6,3,-,1,7</sub> |  | 1.8<br><sub>4,1,-,0,2</sub> |  | 0.8<br><sub>3,0,-,0,2</sub> |  | 0.4 | 0.8 | 0.5 | 10.7 |
| Will Richard | 88% | 16.0<br><sub>13,16,25,11,14</sub> | 4.7<br><sub>12,3,15,0,0</sub> |  | 2.0<br><sub>1,6,2,0,2</sub> |  | 0.9<br><sub>1,0,1,0,2</sub> |  | 0.5<br><sub>4,1,1,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 7.6 |
| Charles Bassey | 99% | 15.6<br><sub>24,29,30,16,5</sub> | 7.2<br><sub>8,13,13,12,2</sub> |  | 5.6<br><sub>4,13,13,5,2</sub> |  | 0.9<br><sub>4,3,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.9 | 13.8 |
| Gary Payton II | 98% | 14.9<br><sub>24,19,13,13,14</sub> | 5.8<br><sub>18,11,4,4,4</sub> |  | 2.9<br><sub>3,7,3,5,5</sub> |  | 1.2<br><sub>3,5,1,1,1</sub> |  | 0.4<br><sub>2,1,0,0,0</sub> |  | 0.8 | 0.2 | 0.7 | 10.0 |
| Georges Niang | 99% | 13.6<br><sub>14,17,15,16,12</sub> | 5.4<br><sub>2,2,11,5,7</sub> |  | 1.8<br><sub>1,1,2,4,0</sub> |  | 1.0<br><sub>3,3,3,2,2</sub> |  | 0.7<br><sub>0,0,1,1,1</sub> |  | 0.3 | 0.1 | 0.7 | 8.2 |
| LJ Cryer | 47% | 8.9<br><sub>-,-,15,-,-</sub> | 4.5<br><sub>-,-,5,-,-</sub> |  | 0.8<br><sub>-,-,2,-,-</sub> |  | 0.8<br><sub>-,-,1,-,-</sub> |  | 0.6<br><sub>-,-,1,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 6.1 |
| Graham Ike | 58% | 7.5<br><sub>-,-,18,-,-</sub> | 2.9<br><sub>-,-,4,-,-</sub> |  | 1.6<br><sub>-,-,2,-,-</sub> |  | 0.9<br><sub>-,-,4,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 5.5 |
| Malevy Leons | 38% | 6.6<br><sub>-,-,14,-,-</sub> | 2.1<br><sub>-,-,2,-,-</sub> |  | 1.2<br><sub>-,-,3,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.3 | 3.8 |

</details>

<details><summary>if Jonathan Kuminga plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 99% | 34.7<br><sub>37,34,33,37,34</sub> | 17.0<br><sub>14,15,29,24,16</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>6,5,4,5,5</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 4.1<br><sub>4,3,11,1,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>2,3,7,5,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.3 | 1.7 | 26.2 |
| Yaxel Lendeborg (GSW) | 99% | 34.0<br><sub>29,34,33,34,36</sub> | 18.1<br><sub>6,26,13,9,15</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 7.2<br><sub>2,6,4,10,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 4.7<br><sub>6,4,6,8,8</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>0,2,1,1,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.8 | 2.6 | 29.9 |
| Stephen Curry (GSW) | 82% | 31.2<br><sub>34,31,-,31,30</sub> | 28.6<br><sub>19,31,-,32,23</sub> | 26.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>7,2,-,10,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>7,6,-,3,2</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 4.4<br><sub>2,6,-,5,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.4 | 2.6 | 36.9 |
| Gui Santos (GSW) | 99% | 24.9<br><sub>27,24,27,23,30</sub> | 10.2<br><sub>12,2,18,2,17</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>4,5,3,1,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>2,3,3,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0<br><sub>0,0,4,0,1</sub> |  | 0.9 | 0.4 | 1.4 | 16.8 |
| Draymond Green (GSW) | 66% | 24.8<br><sub>-,-,-,31,20</sub> | 5.8<br><sub>-,-,-,4,3</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>-,-,-,5,2</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>-,-,-,8,2</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.9 | 0.6 | 2.2 | 15.0 |
| Brandon Williams (GSW) | 98% | 17.5<br><sub>18,19,16,16,20</sub> | 11.4<br><sub>12,11,4,17,9</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>0,3,1,1,4</sub> |  | 2.3<br><sub>2,2,3,2,3</sub> |  | 0.7<br><sub>0,0,0,2,0</sub> |  | 0.7 | 0.3 | 1.3 | 15.8 |
| Al Horford (GSW) | 99% | 17.0<br><sub>22,18,-,13,24</sub> | 5.3<br><sub>9,2,-,0,12</sub> |  | 3.7<br><sub>6,3,-,1,7</sub> |  | 1.8<br><sub>4,1,-,0,2</sub> |  | 0.7<br><sub>3,0,-,0,2</sub> |  | 0.4 | 0.8 | 0.5 | 10.7 |
| Will Richard (GSW) | 88% | 16.0<br><sub>13,16,25,11,14</sub> | 4.7<br><sub>12,3,15,0,0</sub> |  | 2.0<br><sub>1,6,2,0,2</sub> |  | 0.9<br><sub>1,0,1,0,2</sub> |  | 0.5<br><sub>4,1,1,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 7.6 |
| Charles Bassey (GSW) | 99% | 15.7<br><sub>24,29,30,16,5</sub> | 7.3<br><sub>8,13,13,12,2</sub> |  | 5.7<br><sub>4,13,13,5,2</sub> |  | 1.0<br><sub>4,3,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.9 | 14.0 |
| Gary Payton II (GSW) | 98% | 14.9<br><sub>24,19,13,13,14</sub> | 5.8<br><sub>18,11,4,4,4</sub> |  | 2.9<br><sub>3,7,3,5,5</sub> |  | 1.2<br><sub>3,5,1,1,1</sub> |  | 0.4<br><sub>2,1,0,0,0</sub> |  | 0.8 | 0.2 | 0.7 | 10.0 |
| Georges Niang (GSW) | 99% | 13.5<br><sub>14,17,15,16,12</sub> | 5.3<br><sub>2,2,11,5,7</sub> |  | 1.8<br><sub>1,1,2,4,0</sub> |  | 1.0<br><sub>3,3,3,2,2</sub> |  | 0.7<br><sub>0,0,1,1,1</sub> |  | 0.3 | 0.1 | 0.7 | 8.1 |
| LJ Cryer (GSW) | 47% | 8.8<br><sub>-,-,15,-,-</sub> | 4.5<br><sub>-,-,5,-,-</sub> |  | 0.8<br><sub>-,-,2,-,-</sub> |  | 0.8<br><sub>-,-,1,-,-</sub> |  | 0.6<br><sub>-,-,1,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 6.1 |
| Graham Ike (GSW) | 58% | 7.4<br><sub>-,-,18,-,-</sub> | 2.9<br><sub>-,-,4,-,-</sub> |  | 1.6<br><sub>-,-,2,-,-</sub> |  | 1.0<br><sub>-,-,4,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 5.4 |
| Malevy Leons (GSW) | 38% | 6.7<br><sub>-,-,14,-,-</sub> | 2.0<br><sub>-,-,2,-,-</sub> |  | 1.3<br><sub>-,-,3,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.3 | 3.8 |
| Jaden McDaniels (MIN) | 96% | 37.0<br><sub>39,39,32,36,36</sub> | 19.4<br><sub>15,24,13,9,22</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 6.7<br><sub>5,8,4,6,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 4.2<br><sub>4,4,0,2,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>1,2,1,0,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.5 | 0.9 | 2.5 | 30.4 |
| Ayo Dosunmu (MIN) | 99% | 36.5<br><sub>42,39,24,36,35</sub> | 20.4<br><sub>28,16,7,14,18</sub> | 18.5 · –<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>10,4,2,2,7</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 4.6<br><sub>3,4,1,6,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>1,2,1,0,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.4 | 2.3 | 29.4 |
| Jonathan Kuminga (MIN) | 100% | 34.8<br><sub>34,37,29,37,-</sub> | 17.4<br><sub>18,20,7,23,-</sub> | 15.5 · – | 6.1<br><sub>5,7,6,8,-</sub> | 5.5 | 3.0<br><sub>2,1,3,2,-</sub> | 2.5 | 1.6<br><sub>3,3,0,2,-</sub> | 1.5 | 1.0 | 0.6 | 2.5 | 26.5 |
| LaMelo Ball (MIN) | 99% | 34.7<br><sub>39,32,35,31,35</sub> | 23.0<br><sub>22,28,39,11,21</sub> | 21.5 · –<br><sub>o 52% · u 48%</sub> | 5.1<br><sub>5,3,4,5,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 7.8<br><sub>17,8,7,8,4</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>5,2,6,1,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.5 | 0.2 | 3.5 | 35.9 |
| Rudy Gobert (MIN) | 96% | 34.3<br><sub>18,40,36,40,33</sub> | 12.1<br><sub>5,13,13,23,10</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 12.1<br><sub>5,10,14,18,13</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>3,1,6,3,5</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.2 | 1.5 | 27.0 |
| Trey Lyles (MIN) | 99% | 26.2<br><sub>26,17,22,20,27</sub> | 9.7<br><sub>21,2,7,8,9</sub> |  | 5.9<br><sub>7,4,5,3,6</sub> |  | 1.7<br><sub>2,4,1,0,3</sub> |  | 1.4<br><sub>4,0,1,2,1</sub> |  | 0.7 | 0.4 | 0.8 | 17.3 |
| Zyon Pullin (MIN) | 96% | 22.2<br><sub>18,3,19,5,24</sub> | 8.3<br><sub>2,0,7,0,9</sub> |  | 2.5<br><sub>2,0,1,2,1</sub> |  | 3.2<br><sub>2,1,4,3,1</sub> |  | 0.3<br><sub>0,0,0,0,1</sub> |  | 0.8 | 0.2 | 1.1 | 14.1 |
| Johni Broome (MIN) | 80% | 9.2<br><sub>5,3,2,-,10</sub> | 2.6<br><sub>2,0,0,-,2</sub> |  | 2.8<br><sub>3,1,1,-,4</sub> |  | 0.5<br><sub>0,0,0,-,2</sub> |  | 0.1<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.4 | 0.5 | 5.8 |
| Cody Williams (MIN) | 30% | 8.0<br><sub>-,-,-,-,-</sub> | 0.8<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 2.2 |
| Isaiah Evans (MIN) | 25% | 6.7<br><sub>-,-,-,-,-</sub> | 6.2<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 7.9 |

</details>


### PHI @ LAC
Out: Bradley Beal (LAC), Isaiah Jackson (LAC), Ariel Hukporti (PHI), LeBron James (PHI)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.3–107.1 | PHI 62% | 1.62 / 2.61 | LAC +4.5 | 218.5 | LAC +9.5 covers 65%; o220.5 45% |
| Expected (weighted by chance each plays) | 111.0–107.9 | PHI 59% | 1.71 / 2.41 | LAC +3.5 | 218.5 | LAC +9.5 covers 67%; o220.5 46% |
| if Joel Embiid plays | 113.7–107.5 | PHI 67% | 1.49 / 3.02 | LAC +6.5 | 221.5 | LAC +9.5 covers 59%; o220.5 52% |
| if Darius Garland plays | 110.0–108.2 | PHI 55% | 1.81 / 2.23 | LAC +2.5 | 218.5 | LAC +9.5 covers 71%; o220.5 45% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Joel Embiid (PHI) | Doubtful | 20% | 30.2 | 21.3 | 8.0 | 4.5 | 0.8 | 0.8 | 1.0 | 2.9 | 33.8 | full tables below |
| Darius Garland (LAC) | Day-To-Day | 70% | 29.7 | 18.0 | 2.6 | 6.7 | 2.4 | 0.8 | 0.2 | 3.1 | 27.2 | full tables below |

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 98% | 36.4<br><sub>31,33,36,31,37</sub> | 26.4<br><sub>15,31,18,17,29</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>3,2,1,6,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 6.1<br><sub>2,4,3,2,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>1,5,1,0,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.3 | 0.5 | 2.5 | 36.2 |
| VJ Edgecombe | 99% | 35.1<br><sub>34,40,37,29,31</sub> | 16.0<br><sub>5,16,9,7,21</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 5.7<br><sub>3,5,7,1,6</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>4,4,5,3,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>1,3,0,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.6 | 0.4 | 1.9 | 27.1 |
| Jaylen Brown | 99% | 31.8<br><sub>-,25,32,31,26</sub> | 22.6<br><sub>-,6,25,20,12</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>-,3,3,5,3</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 4.3<br><sub>-,2,2,6,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>-,0,1,2,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.4 | 2.9 | 32.5 |
| Dean Wade | 91% | 25.9<br><sub>-,23,21,23,22</sub> | 4.5<br><sub>-,3,6,6,5</sub> |  | 4.6<br><sub>-,5,1,5,4</sub> |  | 1.9<br><sub>-,4,1,2,3</sub> |  | 0.6<br><sub>-,1,2,2,1</sub> |  | 0.8 | 0.3 | 0.5 | 11.1 |
| Kentavious Caldwell-Pope | 99% | 22.6<br><sub>25,16,22,20,17</sub> | 5.9<br><sub>6,0,3,5,6</sub> |  | 2.4<br><sub>2,1,3,4,3</sub> |  | 1.6<br><sub>1,2,1,1,0</sub> |  | 0.8<br><sub>0,0,1,1,2</sub> |  | 0.9 | 0.2 | 0.7 | 9.9 |
| Dominick Barlow | 91% | 21.7<br><sub>14,18,14,13,23</sub> | 7.7<br><sub>6,2,4,4,10</sub> |  | 4.8<br><sub>2,4,2,1,4</sub> |  | 1.0<br><sub>0,0,0,0,0</sub> |  | 0.2<br><sub>1,0,0,0,0</sub> |  | 0.9 | 0.8 | 0.8 | 13.5 |
| Anfernee Simons | 99% | 21.3<br><sub>20,12,14,26,18</sub> | 10.1<br><sub>8,2,5,12,9</sub> |  | 1.7<br><sub>1,1,0,2,1</sub> |  | 1.6<br><sub>1,0,0,2,4</sub> |  | 1.7<br><sub>2,0,1,2,3</sub> |  | 0.5 | 0.1 | 0.8 | 13.4 |
| Adem Bona | 99% | 18.5<br><sub>14,4,25,19,17</sub> | 5.1<br><sub>2,0,4,8,4</sub> |  | 5.0<br><sub>3,0,3,5,2</sub> |  | 0.9<br><sub>1,0,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 0.9 | 11.1 |
| Jabari Walker | 98% | 14.4<br><sub>9,-,6,20,5</sub> | 5.4<br><sub>3,-,1,9,0</sub> |  | 3.9<br><sub>1,-,1,1,3</sub> |  | 0.8<br><sub>0,-,0,0,1</sub> |  | 0.4<br><sub>1,-,0,2,0</sub> |  | 0.4 | 0.1 | 0.6 | 10.1 |
| Justin Edwards | 66% | 11.9<br><sub>12,-,-,7,4</sub> | 4.8<br><sub>6,-,-,5,0</sub> |  | 1.6<br><sub>0,-,-,2,1</sub> |  | 0.8<br><sub>1,-,-,1,0</sub> |  | 0.5<br><sub>2,-,-,1,0</sub> |  | 0.5 | 0.1 | 0.5 | 7.2 |
| Tacko Fall | 71% | 8.9<br><sub>2,-,-,8,4</sub> | 3.0<br><sub>0,-,-,2,6</sub> |  | 2.5<br><sub>0,-,-,0,3</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.7 | 0.5 | 5.9 |
| Labaron Philon Jr. | 67% | 8.9<br><sub>14,-,-,7,4</sub> | 3.8<br><sub>7,-,-,0,0</sub> |  | 1.0<br><sub>0,-,-,0,0</sub> |  | 1.2<br><sub>2,-,-,2,1</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.6 | 6.0 |
| Rayan Rupert | 58% | 8.5<br><sub>-,-,-,5,-</sub> | 3.1<br><sub>-,-,-,2,-</sub> |  | 1.8<br><sub>-,-,-,1,-</sub> |  | 0.7<br><sub>-,-,-,1,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.1 | 0.5 | 5.6 |
| Caleb Love | 63% | 7.1<br><sub>9,-,-,-,-</sub> | 2.8<br><sub>3,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.1 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram | 98% | 31.9<br><sub>9,30,24,36,29</sub> | 19.1<br><sub>5,22,6,11,19</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>4,3,3,3,1</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>3,2,0,6,0</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.5<br><sub>0,3,1,1,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.7 | 0.6 | 2.9 | 27.9 |
| Aaron Gordon | 99% | 28.6<br><sub>-,-,23,32,22</sub> | 13.1<br><sub>-,-,13,19,10</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 5.5<br><sub>-,-,7,4,6</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>-,-,1,5,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.1<br><sub>-,-,0,2,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.7 | 0.4 | 1.5 | 21.6 |
| Max Strus | 99% | 28.4<br><sub>26,36,20,37,20</sub> | 10.4<br><sub>8,25,5,18,5</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>2,5,4,12,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 3.2<br><sub>2,2,1,4,2</sub> |  | 2.0<br><sub>2,7,1,4,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.1 | 1.4 | 18.8 |
| Baba Miller | 88% | 26.8<br><sub>31,26,23,27,30</sub> | 11.5<br><sub>7,15,7,11,10</sub> | 10.5 · –<br><sub>o 45% · u 55%</sub> | 5.2<br><sub>5,9,5,6,10</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>3,3,4,3,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.7<br><sub>1,0,0,1,1</sub> |  | 0.8 | 0.7 | 1.6 | 19.7 |
| Brook Lopez | 99% | 25.6<br><sub>18,28,20,22,22</sub> | 12.5<br><sub>9,21,12,18,14</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>2,8,0,7,2</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>2,1,1,3,0</sub> |  | 1.7<br><sub>3,3,4,5,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.5 | 1.0 | 1.1 | 19.4 |
| Keaton Wagler | 99% | 24.3<br><sub>24,28,31,-,17</sub> | 12.4<br><sub>20,9,7,-,7</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>4,3,5,-,4</sub> | 4.5<br><sub>o 39% · u 61%</sub> | 2.8<br><sub>1,2,2,-,1</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.3<br><sub>3,1,0,-,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.6 | 0.1 | 1.8 | 19.1 |
| Kobe Sanders | 96% | 23.6<br><sub>26,29,19,26,18</sub> | 8.8<br><sub>6,9,4,16,4</sub> |  | 2.8<br><sub>2,0,1,4,2</sub> |  | 2.0<br><sub>0,2,2,0,2</sub> |  | 1.3<br><sub>0,1,0,4,1</sub> |  | 0.8 | 0.2 | 1.2 | 13.6 |
| Jalen Pickett | 63% | 22.3<br><sub>12,-,23,17,25</sub> | 7.7<br><sub>8,-,5,6,7</sub> |  | 2.5<br><sub>1,-,0,0,3</sub> |  | 4.3<br><sub>3,-,5,5,7</sub> |  | 1.1<br><sub>2,-,1,0,2</sub> |  | 0.6 | 0.2 | 1.2 | 14.6 |
| Gradey Dick | 80% | 20.0<br><sub>18,17,19,13,20</sub> | 8.0<br><sub>5,5,2,5,7</sub> |  | 4.0<br><sub>0,6,11,3,6</sub> |  | 1.5<br><sub>0,2,3,3,2</sub> |  | 0.8<br><sub>1,1,0,1,0</sub> |  | 0.6 | 0.2 | 0.9 | 13.6 |
| Yanic Konan Niederhauser | 91% | 17.4<br><sub>20,-,20,15,14</sub> | 6.3<br><sub>9,-,10,8,7</sub> | 6.5 · –<br><sub>o 45% · u 55%</sub> | 5.0<br><sub>7,-,6,5,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 0.8<br><sub>0,-,0,0,2</sub> |  | 0.2<br><sub>0,-,1,0,0</sub> |  | 0.4 | 0.8 | 1.1 | 12.1 |
| Cam Christie | 67% | 13.3<br><sub>15,-,9,6,9</sub> | 4.9<br><sub>7,-,11,0,2</sub> |  | 2.0<br><sub>1,-,3,0,1</sub> |  | 1.2<br><sub>2,-,1,1,1</sub> |  | 0.5<br><sub>1,-,3,0,0</sub> |  | 0.4 | 0.1 | 0.7 | 8.1 |
| Nick Martinelli | 58% | 11.9<br><sub>11,-,9,-,7</sub> | 5.1<br><sub>4,-,6,-,6</sub> |  | 3.3<br><sub>5,-,1,-,2</sub> |  | 1.0<br><sub>3,-,0,-,0</sub> |  | 0.3<br><sub>0,-,0,-,0</sub> |  | 0.4 | 0.2 | 0.6 | 9.3 |
| Zeke Nnaji | 52% | 11.2<br><sub>-,-,-,-,7</sub> | 4.1<br><sub>-,-,-,-,2</sub> |  | 2.3<br><sub>-,-,-,-,3</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.5 | 0.5 | 7.0 |

</details>

<details><summary>if Darius Garland plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram (LAC) | 98% | 31.1<br><sub>9,30,24,36,29</sub> | 17.6<br><sub>5,22,6,11,19</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>4,3,3,3,1</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>3,2,0,6,0</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>0,3,1,1,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.7 | 0.6 | 2.8 | 25.9 |
| Darius Garland (LAC) | 100% | 29.7<br><sub>27,37,-,8,-</sub> | 18.0<br><sub>16,18,-,2,-</sub> |  | 2.6<br><sub>2,3,-,0,-</sub> |  | 6.7<br><sub>7,13,-,2,-</sub> |  | 2.4<br><sub>2,1,-,0,-</sub> |  | 0.8 | 0.2 | 3.1 | 27.2 |
| Aaron Gordon (LAC) | 99% | 27.3<br><sub>-,-,23,32,22</sub> | 11.8<br><sub>-,-,13,19,10</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>-,-,7,4,6</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>-,-,1,5,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0<br><sub>-,-,0,2,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.6 | 0.4 | 1.3 | 19.7 |
| Max Strus (LAC) | 99% | 25.0<br><sub>26,36,20,37,20</sub> | 8.6<br><sub>8,25,5,18,5</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>2,5,4,12,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.4<br><sub>2,2,1,4,2</sub> |  | 1.6<br><sub>2,7,1,4,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.6 | 0.1 | 1.1 | 15.5 |
| Brook Lopez (LAC) | 99% | 23.4<br><sub>18,28,20,22,22</sub> | 11.2<br><sub>9,21,12,18,14</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>2,8,0,7,2</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.5<br><sub>2,1,1,3,0</sub> |  | 1.5<br><sub>3,3,4,5,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.5 | 1.0 | 0.9 | 17.4 |
| Baba Miller (LAC) | 88% | 21.6<br><sub>31,26,23,27,30</sub> | 8.8<br><sub>7,15,7,11,10</sub> | 10.5 · –<br><sub>o 45% · u 55%</sub> | 4.2<br><sub>5,9,5,6,10</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>3,3,4,3,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.5<br><sub>1,0,0,1,1</sub> |  | 0.6 | 0.5 | 1.3 | 15.0 |
| Keaton Wagler (LAC) | 99% | 20.8<br><sub>24,28,31,-,17</sub> | 10.1<br><sub>20,9,7,-,7</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 3.3<br><sub>4,3,5,-,4</sub> | 4.5<br><sub>o 39% · u 61%</sub> | 2.0<br><sub>1,2,2,-,1</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.0<br><sub>3,1,0,-,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.6 | 0.1 | 1.5 | 15.4 |
| Kobe Sanders (LAC) | 96% | 19.1<br><sub>26,29,19,26,18</sub> | 6.5<br><sub>6,9,4,16,4</sub> |  | 2.2<br><sub>2,0,1,4,2</sub> |  | 1.4<br><sub>0,2,2,0,2</sub> |  | 0.9<br><sub>0,1,0,4,1</sub> |  | 0.6 | 0.2 | 0.9 | 10.1 |
| Jalen Pickett (LAC) | 63% | 18.6<br><sub>12,-,23,17,25</sub> | 6.1<br><sub>8,-,5,6,7</sub> |  | 2.1<br><sub>1,-,0,0,3</sub> |  | 3.3<br><sub>3,-,5,5,7</sub> |  | 0.9<br><sub>2,-,1,0,2</sub> |  | 0.5 | 0.1 | 0.9 | 11.5 |
| Gradey Dick (LAC) | 80% | 16.2<br><sub>18,17,19,13,20</sub> | 6.4<br><sub>5,5,2,5,7</sub> |  | 3.3<br><sub>0,6,11,3,6</sub> |  | 1.1<br><sub>0,2,3,3,2</sub> |  | 0.6<br><sub>1,1,0,1,0</sub> |  | 0.5 | 0.1 | 0.7 | 10.8 |
| Yanic Konan Niederhauser (LAC) | 91% | 15.0<br><sub>20,-,20,15,14</sub> | 5.5<br><sub>9,-,10,8,7</sub> | 6.5 · –<br><sub>o 45% · u 55%</sub> | 4.3<br><sub>7,-,6,5,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 0.6<br><sub>0,-,0,0,2</sub> |  | 0.1<br><sub>0,-,1,0,0</sub> |  | 0.3 | 0.7 | 1.0 | 10.4 |
| Nick Martinelli (LAC) | 58% | 9.7<br><sub>11,-,9,-,7</sub> | 4.7<br><sub>4,-,6,-,6</sub> |  | 2.7<br><sub>5,-,1,-,2</sub> |  | 0.8<br><sub>3,-,0,-,0</sub> |  | 0.3<br><sub>0,-,0,-,0</sub> |  | 0.4 | 0.2 | 0.5 | 8.1 |
| Cam Christie (LAC) | 67% | 9.3<br><sub>15,-,9,6,9</sub> | 3.7<br><sub>7,-,11,0,2</sub> |  | 1.4<br><sub>1,-,3,0,1</sub> |  | 0.8<br><sub>2,-,1,1,1</sub> |  | 0.3<br><sub>1,-,3,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 5.8 |
| Zeke Nnaji (LAC) | 52% | 8.1<br><sub>-,-,-,-,7</sub> | 3.0<br><sub>-,-,-,-,2</sub> |  | 1.8<br><sub>-,-,-,-,3</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.3 | 0.4 | 5.1 |
| Tyrese Maxey (PHI) | 98% | 36.4<br><sub>31,33,36,31,37</sub> | 26.2<br><sub>15,31,18,17,29</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>3,2,1,6,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 6.1<br><sub>2,4,3,2,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>1,5,1,0,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.3 | 0.5 | 2.5 | 35.9 |
| VJ Edgecombe (PHI) | 99% | 35.1<br><sub>34,40,37,29,31</sub> | 15.9<br><sub>5,16,9,7,21</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 5.6<br><sub>3,5,7,1,6</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>4,4,5,3,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>1,3,0,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.6 | 0.4 | 1.9 | 27.1 |
| Jaylen Brown (PHI) | 99% | 31.8<br><sub>-,25,32,31,26</sub> | 22.4<br><sub>-,6,25,20,12</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>-,3,3,5,3</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 4.3<br><sub>-,2,2,6,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>-,0,1,2,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.4 | 2.9 | 32.3 |
| Dean Wade (PHI) | 91% | 25.8<br><sub>-,23,21,23,22</sub> | 4.4<br><sub>-,3,6,6,5</sub> |  | 4.6<br><sub>-,5,1,5,4</sub> |  | 1.9<br><sub>-,4,1,2,3</sub> |  | 0.6<br><sub>-,1,2,2,1</sub> |  | 0.8 | 0.3 | 0.5 | 10.9 |
| Kentavious Caldwell-Pope (PHI) | 99% | 22.6<br><sub>25,16,22,20,17</sub> | 5.9<br><sub>6,0,3,5,6</sub> |  | 2.4<br><sub>2,1,3,4,3</sub> |  | 1.6<br><sub>1,2,1,1,0</sub> |  | 0.8<br><sub>0,0,1,1,2</sub> |  | 0.9 | 0.2 | 0.7 | 9.9 |
| Dominick Barlow (PHI) | 91% | 21.7<br><sub>14,18,14,13,23</sub> | 7.7<br><sub>6,2,4,4,10</sub> |  | 4.8<br><sub>2,4,2,1,4</sub> |  | 1.0<br><sub>0,0,0,0,0</sub> |  | 0.2<br><sub>1,0,0,0,0</sub> |  | 0.8 | 0.8 | 0.8 | 13.4 |
| Anfernee Simons (PHI) | 99% | 21.2<br><sub>20,12,14,26,18</sub> | 10.0<br><sub>8,2,5,12,9</sub> |  | 1.7<br><sub>1,1,0,2,1</sub> |  | 1.6<br><sub>1,0,0,2,4</sub> |  | 1.6<br><sub>2,0,1,2,3</sub> |  | 0.5 | 0.1 | 0.8 | 13.4 |
| Adem Bona (PHI) | 99% | 18.6<br><sub>14,4,25,19,17</sub> | 5.1<br><sub>2,0,4,8,4</sub> |  | 5.1<br><sub>3,0,3,5,2</sub> |  | 0.9<br><sub>1,0,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 0.9 | 11.1 |
| Jabari Walker (PHI) | 98% | 14.5<br><sub>9,-,6,20,5</sub> | 5.3<br><sub>3,-,1,9,0</sub> |  | 3.9<br><sub>1,-,1,1,3</sub> |  | 0.8<br><sub>0,-,0,0,1</sub> |  | 0.4<br><sub>1,-,0,2,0</sub> |  | 0.4 | 0.2 | 0.6 | 10.1 |
| Justin Edwards (PHI) | 66% | 11.8<br><sub>12,-,-,7,4</sub> | 4.8<br><sub>6,-,-,5,0</sub> |  | 1.6<br><sub>0,-,-,2,1</sub> |  | 0.8<br><sub>1,-,-,1,0</sub> |  | 0.5<br><sub>2,-,-,1,0</sub> |  | 0.5 | 0.1 | 0.5 | 7.2 |
| Tacko Fall (PHI) | 71% | 8.9<br><sub>2,-,-,8,4</sub> | 3.0<br><sub>0,-,-,2,6</sub> |  | 2.6<br><sub>0,-,-,0,3</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.7 | 0.5 | 5.9 |
| Labaron Philon Jr. (PHI) | 67% | 8.9<br><sub>14,-,-,7,4</sub> | 3.8<br><sub>7,-,-,0,0</sub> |  | 1.0<br><sub>0,-,-,0,0</sub> |  | 1.2<br><sub>2,-,-,2,1</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.6 | 6.0 |
| Rayan Rupert (PHI) | 58% | 8.4<br><sub>-,-,-,5,-</sub> | 3.0<br><sub>-,-,-,2,-</sub> |  | 1.8<br><sub>-,-,-,1,-</sub> |  | 0.7<br><sub>-,-,-,1,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.1 | 0.5 | 5.5 |
| Caleb Love (PHI) | 63% | 7.1<br><sub>9,-,-,-,-</sub> | 2.7<br><sub>3,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.1 |

</details>

<details><summary>if Joel Embiid plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram (LAC) | 98% | 31.9<br><sub>9,30,24,36,29</sub> | 19.2<br><sub>5,22,6,11,19</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>4,3,3,3,1</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>3,2,0,6,0</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>0,3,1,1,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.7 | 0.6 | 2.9 | 27.9 |
| Aaron Gordon (LAC) | 99% | 28.7<br><sub>-,-,23,32,22</sub> | 13.1<br><sub>-,-,13,19,10</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 5.5<br><sub>-,-,7,4,6</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>-,-,1,5,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.1<br><sub>-,-,0,2,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.7 | 0.4 | 1.5 | 21.6 |
| Max Strus (LAC) | 99% | 28.4<br><sub>26,36,20,37,20</sub> | 10.4<br><sub>8,25,5,18,5</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>2,5,4,12,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 3.2<br><sub>2,2,1,4,2</sub> |  | 2.0<br><sub>2,7,1,4,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.1 | 1.4 | 18.8 |
| Baba Miller (LAC) | 88% | 26.8<br><sub>31,26,23,27,30</sub> | 11.6<br><sub>7,15,7,11,10</sub> | 10.5 · –<br><sub>o 45% · u 55%</sub> | 5.2<br><sub>5,9,5,6,10</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>3,3,4,3,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.7<br><sub>1,0,0,1,1</sub> |  | 0.8 | 0.7 | 1.6 | 19.8 |
| Brook Lopez (LAC) | 99% | 25.5<br><sub>18,28,20,22,22</sub> | 12.6<br><sub>9,21,12,18,14</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>2,8,0,7,2</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>2,1,1,3,0</sub> |  | 1.7<br><sub>3,3,4,5,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.5 | 1.0 | 1.1 | 19.4 |
| Keaton Wagler (LAC) | 99% | 24.2<br><sub>24,28,31,-,17</sub> | 12.4<br><sub>20,9,7,-,7</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>4,3,5,-,4</sub> | 4.5<br><sub>o 39% · u 61%</sub> | 2.8<br><sub>1,2,2,-,1</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.3<br><sub>3,1,0,-,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.1 | 1.8 | 19.1 |
| Kobe Sanders (LAC) | 96% | 23.5<br><sub>26,29,19,26,18</sub> | 8.8<br><sub>6,9,4,16,4</sub> |  | 2.8<br><sub>2,0,1,4,2</sub> |  | 2.0<br><sub>0,2,2,0,2</sub> |  | 1.3<br><sub>0,1,0,4,1</sub> |  | 0.8 | 0.2 | 1.2 | 13.6 |
| Jalen Pickett (LAC) | 63% | 22.3<br><sub>12,-,23,17,25</sub> | 7.7<br><sub>8,-,5,6,7</sub> |  | 2.6<br><sub>1,-,0,0,3</sub> |  | 4.3<br><sub>3,-,5,5,7</sub> |  | 1.2<br><sub>2,-,1,0,2</sub> |  | 0.6 | 0.2 | 1.2 | 14.6 |
| Gradey Dick (LAC) | 80% | 20.1<br><sub>18,17,19,13,20</sub> | 8.1<br><sub>5,5,2,5,7</sub> |  | 4.1<br><sub>0,6,11,3,6</sub> |  | 1.5<br><sub>0,2,3,3,2</sub> |  | 0.8<br><sub>1,1,0,1,0</sub> |  | 0.6 | 0.2 | 0.9 | 13.7 |
| Yanic Konan Niederhauser (LAC) | 91% | 17.3<br><sub>20,-,20,15,14</sub> | 6.3<br><sub>9,-,10,8,7</sub> | 6.5 · –<br><sub>o 45% · u 55%</sub> | 4.9<br><sub>7,-,6,5,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 0.8<br><sub>0,-,0,0,2</sub> |  | 0.2<br><sub>0,-,1,0,0</sub> |  | 0.4 | 0.8 | 1.2 | 12.0 |
| Cam Christie (LAC) | 67% | 13.4<br><sub>15,-,9,6,9</sub> | 5.0<br><sub>7,-,11,0,2</sub> |  | 2.0<br><sub>1,-,3,0,1</sub> |  | 1.2<br><sub>2,-,1,1,1</sub> |  | 0.5<br><sub>1,-,3,0,0</sub> |  | 0.5 | 0.1 | 0.7 | 8.1 |
| Nick Martinelli (LAC) | 58% | 12.0<br><sub>11,-,9,-,7</sub> | 5.1<br><sub>4,-,6,-,6</sub> |  | 3.3<br><sub>5,-,1,-,2</sub> |  | 1.0<br><sub>3,-,0,-,0</sub> |  | 0.3<br><sub>0,-,0,-,0</sub> |  | 0.4 | 0.2 | 0.6 | 9.4 |
| Zeke Nnaji (LAC) | 52% | 11.1<br><sub>-,-,-,-,7</sub> | 4.0<br><sub>-,-,-,-,2</sub> |  | 2.3<br><sub>-,-,-,-,3</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.5 | 0.5 | 6.9 |
| Tyrese Maxey (PHI) | 98% | 34.9<br><sub>31,33,36,31,37</sub> | 23.1<br><sub>15,31,18,17,29</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>3,2,1,6,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>2,4,3,2,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>1,5,1,0,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.3 | 0.5 | 2.1 | 31.8 |
| VJ Edgecombe (PHI) | 99% | 33.0<br><sub>34,40,37,29,31</sub> | 13.2<br><sub>5,16,9,7,21</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>3,5,7,1,6</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>4,4,5,3,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>1,3,0,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.5 | 0.4 | 1.5 | 23.0 |
| Jaylen Brown (PHI) | 99% | 30.4<br><sub>-,25,32,31,26</sub> | 19.9<br><sub>-,6,25,20,12</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>-,3,3,5,3</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 3.6<br><sub>-,2,2,6,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>-,0,1,2,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.4 | 2.5 | 28.6 |
| Joel Embiid (PHI) | 100% | 30.2<br><sub>29,31,-,-,-</sub> | 21.3<br><sub>26,30,-,-,-</sub> |  | 8.0<br><sub>9,3,-,-,-</sub> |  | 4.5<br><sub>4,1,-,-,-</sub> |  | 0.8<br><sub>0,1,-,-,-</sub> |  | 0.8 | 1.0 | 2.9 | 33.8 |
| Dean Wade (PHI) | 91% | 22.0<br><sub>-,23,21,23,22</sub> | 3.8<br><sub>-,3,6,6,5</sub> |  | 3.7<br><sub>-,5,1,5,4</sub> |  | 1.5<br><sub>-,4,1,2,3</sub> |  | 0.5<br><sub>-,1,2,2,1</sub> |  | 0.7 | 0.3 | 0.5 | 9.0 |
| Kentavious Caldwell-Pope (PHI) | 99% | 19.8<br><sub>25,16,22,20,17</sub> | 4.9<br><sub>6,0,3,5,6</sub> |  | 2.1<br><sub>2,1,3,4,3</sub> |  | 1.3<br><sub>1,2,1,1,0</sub> |  | 0.7<br><sub>0,0,1,1,2</sub> |  | 0.8 | 0.2 | 0.6 | 8.3 |
| Dominick Barlow (PHI) | 91% | 19.5<br><sub>14,18,14,13,23</sub> | 6.8<br><sub>6,2,4,4,10</sub> |  | 4.2<br><sub>2,4,2,1,4</sub> |  | 0.9<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.8 | 0.7 | 0.7 | 11.9 |
| Anfernee Simons (PHI) | 99% | 19.0<br><sub>20,12,14,26,18</sub> | 8.2<br><sub>8,2,5,12,9</sub> |  | 1.6<br><sub>1,1,0,2,1</sub> |  | 1.4<br><sub>1,0,0,2,4</sub> |  | 1.4<br><sub>2,0,1,2,3</sub> |  | 0.5 | 0.1 | 0.6 | 11.2 |
| Adem Bona (PHI) | 99% | 14.2<br><sub>14,4,25,19,17</sub> | 3.8<br><sub>2,0,4,8,4</sub> |  | 3.7<br><sub>3,0,3,5,2</sub> |  | 0.6<br><sub>1,0,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.7 | 0.7 | 8.2 |
| Jabari Walker (PHI) | 98% | 11.2<br><sub>9,-,6,20,5</sub> | 4.0<br><sub>3,-,1,9,0</sub> |  | 2.9<br><sub>1,-,1,1,3</sub> |  | 0.6<br><sub>0,-,0,0,1</sub> |  | 0.3<br><sub>1,-,0,2,0</sub> |  | 0.3 | 0.1 | 0.4 | 7.5 |
| Justin Edwards (PHI) | 66% | 8.0<br><sub>12,-,-,7,4</sub> | 3.2<br><sub>6,-,-,5,0</sub> |  | 1.1<br><sub>0,-,-,2,1</sub> |  | 0.5<br><sub>1,-,-,1,0</sub> |  | 0.3<br><sub>2,-,-,1,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.8 |
| Rayan Rupert (PHI) | 58% | 6.8<br><sub>-,-,-,5,-</sub> | 2.5<br><sub>-,-,-,2,-</sub> |  | 1.4<br><sub>-,-,-,1,-</sub> |  | 0.6<br><sub>-,-,-,1,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.4 |
| Labaron Philon Jr. (PHI) | 67% | 6.7<br><sub>14,-,-,7,4</sub> | 2.9<br><sub>7,-,-,0,0</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.9<br><sub>2,-,-,2,1</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.6 |
| Tacko Fall (PHI) | 71% | 6.3<br><sub>2,-,-,8,4</sub> | 2.3<br><sub>0,-,-,2,6</sub> |  | 1.8<br><sub>0,-,-,0,3</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.5 | 0.4 | 4.4 |
| Caleb Love (PHI) | 63% | 5.8<br><sub>9,-,-,-,-</sub> | 2.4<br><sub>3,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.6 |

</details>


### MEM @ LAL
Out: GG Jackson (MEM), Ty Jerome (MEM)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.7–113.6 | MEM 44% | 2.25 / 1.80 | LAL -2.5 | 225.5 | LAL -2.5 covers 49%; o222.5 56% |
| Expected (weighted by chance each plays) | 112.0–114.1 | MEM 44% | 2.26 / 1.79 | LAL -2.5 | 225.5 | LAL -2.5 covers 50%; o222.5 57% |
| if Kris Murray plays | 112.0–113.2 | MEM 46% | 2.16 / 1.86 | LAL -1.5 | 225.5 | LAL -2.5 covers 47%; o222.5 56% |
| if Luka Doncic plays | 110.8–116.5 | MEM 34% | 2.94 / 1.52 | LAL -5.5 | 227.5 | LAL -2.5 covers 60%; o222.5 60% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kris Murray (MEM) | Questionable | 55% | 23.8 | 5.5 | 3.5 | 1.8 | 0.6 | 1.0 | 0.4 | 0.9 | 10.8 | full tables below |
| Luka Doncic (LAL) | Doubtful | 20% | 35.2 | 32.8 | 6.4 | 7.7 | 4.3 | 1.7 | 0.5 | 4.0 | 46.9 | full tables below |
| Lawson Lovering (MEM) | Day-To-Day | 70% | 7.7 | 2.0 | 1.7 | 0.4 | 0.0 | 0.3 | 0.2 | 0.5 | 4.2 | small |
| Scotty Pippen Jr. (MEM) | Questionable | 55% | 19.3 | 9.1 | 2.5 | 3.0 | 1.0 | 1.2 | 0.3 | 1.6 | 14.6 | small |

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cam Spencer | 99% | 31.8<br><sub>27,36,34,32,31</sub> | 16.3<br><sub>25,11,14,21,20</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>5,6,3,2,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 7.9<br><sub>3,7,7,11,11</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>2,1,3,4,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.2 | 2.3 | 27.7 |
| Cedric Coward | 99% | 31.5<br><sub>24,36,31,25,28</sub> | 19.9<br><sub>11,31,18,24,15</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 7.2<br><sub>5,6,9,3,6</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 3.9<br><sub>0,3,6,2,6</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>1,7,4,5,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.5 | 2.7 | 31.0 |
| Jaylen Wells | 99% | 24.9<br><sub>24,23,11,27,25</sub> | 9.9<br><sub>0,6,7,14,4</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>4,5,2,2,5</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.3<br><sub>0,0,0,2,2</sub> |  | 1.4<br><sub>0,1,1,1,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.1 | 0.8 | 14.4 |
| Cameron Boozer | 99% | 23.9<br><sub>-,-,20,21,20</sub> | 11.9<br><sub>-,-,11,9,11</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 6.2<br><sub>-,-,6,5,6</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.5<br><sub>-,-,2,6,1</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>-,-,0,0,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.7 | 0.5 | 2.4 | 21.6 |
| Jerami Grant | 99% | 23.6<br><sub>21,20,26,20,19</sub> | 11.5<br><sub>12,9,9,19,7</sub> |  | 2.4<br><sub>1,2,4,4,4</sub> |  | 1.6<br><sub>2,0,2,1,2</sub> |  | 1.6<br><sub>0,1,3,5,0</sub> |  | 0.6 | 0.5 | 1.2 | 15.6 |
| Zach Edey | 98% | 20.8<br><sub>19,25,15,22,17</sub> | 8.6<br><sub>9,6,11,9,9</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 7.1<br><sub>6,8,8,5,4</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 1.0<br><sub>0,3,1,2,0</sub> |  | 0.0<br><sub>1,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.3 | 16.6 |
| Javon Small | 99% | 19.8<br><sub>21,12,14,16,19</sub> | 8.7<br><sub>10,4,10,0,5</sub> |  | 2.9<br><sub>3,2,4,2,2</sub> |  | 4.2<br><sub>5,1,1,3,4</sub> |  | 1.1<br><sub>2,0,2,0,1</sub> |  | 0.7 | 0.1 | 1.4 | 15.8 |
| Taylor Hendricks | 98% | 19.3<br><sub>22,11,12,15,19</sub> | 8.5<br><sub>13,2,3,10,23</sub> |  | 3.6<br><sub>3,1,2,4,4</sub> |  | 0.8<br><sub>1,0,1,0,1</sub> |  | 0.9<br><sub>2,0,0,2,0</sub> |  | 0.7 | 0.5 | 0.8 | 12.9 |
| Isaiah Stewart | 99% | 18.4<br><sub>21,22,21,12,12</sub> | 8.7<br><sub>3,14,12,9,4</sub> |  | 4.2<br><sub>4,5,5,5,1</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.3 | 0.9 | 1.0 | 13.6 |
| Jahmai Mashack | 91% | 13.6<br><sub>16,11,-,-,-</sub> | 3.2<br><sub>3,0,-,-,-</sub> |  | 1.7<br><sub>2,1,-,-,-</sub> |  | 1.5<br><sub>1,2,-,-,-</sub> |  | 0.2<br><sub>1,0,-,-,-</sub> |  | 0.7 | 0.3 | 0.7 | 6.4 |
| Olivier-Maxence Prosper | 72% | 13.5<br><sub>5,-,12,5,4</sub> | 6.0<br><sub>6,-,0,0,2</sub> |  | 2.3<br><sub>0,-,1,0,0</sub> |  | 0.7<br><sub>0,-,1,0,0</sub> |  | 0.6<br><sub>1,-,0,0,0</sub> |  | 0.5 | 0.1 | 0.6 | 9.0 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves | 99% | 36.9<br><sub>38,36,37,27,34</sub> | 27.7<br><sub>35,27,16,18,25</sub> | 28.5 · –<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>7,4,2,3,7</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 6.2<br><sub>8,8,6,4,6</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>6,4,0,1,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.5 | 3.5 | 38.5 |
| Walker Kessler | 99% | 32.2<br><sub>30,35,34,25,28</sub> | 13.0<br><sub>12,12,17,5,7</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 11.6<br><sub>8,13,20,4,15</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>3,0,3,0,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.5 | 1.8 | 26.8 |
| Quentin Grimes | 99% | 31.4<br><sub>31,37,20,22,32</sub> | 15.4<br><sub>9,25,3,4,18</sub> | 18.5 · –<br><sub>o 44% · u 56%</sub> | 3.4<br><sub>2,3,3,4,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>3,7,0,2,5</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>3,2,0,0,3</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.8 | 0.4 | 2.0 | 22.4 |
| Jake LaRavia | 99% | 28.1<br><sub>34,37,33,18,28</sub> | 8.2<br><sub>11,13,9,4,5</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>2,2,5,3,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>3,1,1,0,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.9<br><sub>2,2,1,1,1</sub> |  | 1.3 | 0.6 | 1.2 | 14.8 |
| Matisse Thybulle | 99% | 24.3<br><sub>6,-,23,16,27</sub> | 7.3<br><sub>0,-,3,0,13</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>0,-,1,4,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>0,-,3,0,0</sub> |  | 1.1<br><sub>0,-,1,0,3</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 2.2 | 0.8 | 1.0 | 11.4 |
| Ziaire Williams | 99% | 21.1<br><sub>20,32,23,18,19</sub> | 8.4<br><sub>3,14,5,16,4</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>1,6,3,1,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.2<br><sub>0,3,1,0,0</sub> |  | 1.2<br><sub>1,3,1,2,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.9 | 0.3 | 0.9 | 12.2 |
| Collin Sexton | 99% | 19.7<br><sub>17,23,12,13,20</sub> | 13.1<br><sub>8,14,10,10,14</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>3,2,1,0,4</sub> |  | 2.7<br><sub>2,4,1,1,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>1,0,2,2,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.2 | 1.7 | 17.8 |
| Sandro Mamukelashvili | 99% | 16.9<br><sub>9,19,11,16,13</sub> | 7.4<br><sub>0,6,5,7,7</sub> |  | 3.5<br><sub>2,6,2,6,1</sub> |  | 1.2<br><sub>1,2,0,0,0</sub> |  | 0.8<br><sub>0,0,1,2,1</sub> |  | 0.6 | 0.4 | 0.7 | 12.1 |
| Jarred Vanderbilt | 80% | 12.3<br><sub>-,11,11,11,14</sub> | 2.5<br><sub>-,0,2,0,2</sub> |  | 3.8<br><sub>-,5,4,6,6</sub> |  | 0.9<br><sub>-,1,1,2,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 7.3 |
| Adou Thiero | 88% | 11.0<br><sub>19,-,-,16,9</sub> | 3.4<br><sub>11,-,-,3,0</sub> |  | 2.2<br><sub>1,-,-,6,1</sub> |  | 0.7<br><sub>1,-,-,1,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.5 | 0.6 | 0.6 | 6.3 |
| Carson Cooper | 35% | 9.6<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.6 | 7.5 |
| Cameron Carr | 32% | 9.2<br><sub>-,8,-,12,5</sub> | 4.4<br><sub>-,3,-,11,2</sub> |  | 1.2<br><sub>-,2,-,2,1</sub> |  | 0.6<br><sub>-,0,-,1,1</sub> |  | 0.5<br><sub>-,1,-,3,0</sub> |  | 0.2 | 0.1 | 0.6 | 6.2 |
| Jaden Hardy | 52% | 8.9<br><sub>-,-,-,6,6</sub> | 5.1<br><sub>-,-,-,6,0</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.9<br><sub>-,-,-,2,1</sub> |  | 0.7<br><sub>-,-,-,2,0</sub> |  | 0.2 | 0.1 | 0.7 | 6.8 |
| Arthur Kaluma | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| AK Okereke | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.9 |
| Kevon Looney | 35% | 7.7<br><sub>-,-,-,7,-</sub> | 1.9<br><sub>-,-,-,2,-</sub> |  | 2.8<br><sub>-,-,-,3,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.2 |
| Bronny James | 52% | 7.6<br><sub>-,-,-,9,6</sub> | 2.4<br><sub>-,-,-,0,7</sub> |  | 0.8<br><sub>-,-,-,0,1</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.1<br><sub>-,-,-,0,1</sub> |  | 0.2 | 0.1 | 0.4 | 3.6 |
| Chris Manon | 52% | 6.0<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.4 |

</details>

<details><summary>if Luka Doncic plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic (LAL) | 100% | 35.2<br><sub>37,-,36,24,-</sub> | 32.8<br><sub>42,-,39,24,-</sub> |  | 6.4<br><sub>7,-,6,2,-</sub> |  | 7.7<br><sub>11,-,7,8,-</sub> |  | 4.3<br><sub>6,-,5,4,-</sub> |  | 1.7 | 0.5 | 4.0 | 46.9 |
| Austin Reaves (LAL) | 99% | 34.7<br><sub>38,36,37,27,34</sub> | 22.6<br><sub>35,27,16,18,25</sub> | 28.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>7,4,2,3,7</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.2<br><sub>8,8,6,4,6</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>6,4,0,1,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.4 | 2.9 | 32.1 |
| Walker Kessler (LAL) | 99% | 29.9<br><sub>30,35,34,25,28</sub> | 10.7<br><sub>12,12,17,5,7</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 10.7<br><sub>8,13,20,4,15</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>3,0,3,0,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.4 | 1.4 | 23.2 |
| Quentin Grimes (LAL) | 99% | 27.0<br><sub>31,37,20,22,32</sub> | 11.1<br><sub>9,25,3,4,18</sub> | 18.5 · –<br><sub>o 44% · u 56%</sub> | 3.0<br><sub>2,3,3,4,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>3,7,0,2,5</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>3,2,0,0,3</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.7 | 0.3 | 1.5 | 16.7 |
| Jake LaRavia (LAL) | 99% | 25.8<br><sub>34,37,33,18,28</sub> | 6.8<br><sub>11,13,9,4,5</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>2,2,5,3,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>3,1,1,0,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8<br><sub>2,2,1,1,1</sub> |  | 1.2 | 0.5 | 1.0 | 12.7 |
| Matisse Thybulle (LAL) | 99% | 19.5<br><sub>6,-,23,16,27</sub> | 5.2<br><sub>0,-,3,0,13</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>0,-,1,4,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.0<br><sub>0,-,3,0,0</sub> |  | 0.8<br><sub>0,-,1,0,3</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.7 | 0.6 | 0.7 | 8.4 |
| Ziaire Williams (LAL) | 99% | 18.0<br><sub>20,32,23,18,19</sub> | 6.3<br><sub>3,14,5,16,4</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>1,6,3,1,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.9<br><sub>0,3,1,0,0</sub> |  | 0.9<br><sub>1,3,1,2,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.8 | 0.2 | 0.7 | 9.5 |
| Collin Sexton (LAL) | 99% | 15.8<br><sub>17,23,12,13,20</sub> | 9.3<br><sub>8,14,10,10,14</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>3,2,1,0,4</sub> |  | 1.9<br><sub>2,4,1,1,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.9<br><sub>1,0,2,2,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.6 | 0.2 | 1.3 | 12.9 |
| Sandro Mamukelashvili (LAL) | 99% | 14.6<br><sub>9,19,11,16,13</sub> | 5.7<br><sub>0,6,5,7,7</sub> |  | 3.1<br><sub>2,6,2,6,1</sub> |  | 1.0<br><sub>1,2,0,0,0</sub> |  | 0.6<br><sub>0,0,1,2,1</sub> |  | 0.5 | 0.4 | 0.6 | 9.8 |
| Jarred Vanderbilt (LAL) | 80% | 9.8<br><sub>-,11,11,11,14</sub> | 2.1<br><sub>-,0,2,0,2</sub> |  | 2.9<br><sub>-,5,4,6,6</sub> |  | 0.7<br><sub>-,1,1,2,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.7 | 0.1 | 0.5 | 5.8 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| AK Okereke (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Adou Thiero (LAL) | 88% | 8.3<br><sub>19,-,-,16,9</sub> | 2.5<br><sub>11,-,-,3,0</sub> |  | 1.7<br><sub>1,-,-,6,1</sub> |  | 0.5<br><sub>1,-,-,1,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.5 | 0.5 | 4.7 |
| Carson Cooper (LAL) | 35% | 6.9<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.3 |
| Jaden Hardy (LAL) | 52% | 6.5<br><sub>-,-,-,6,6</sub> | 3.8<br><sub>-,-,-,6,0</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.7<br><sub>-,-,-,2,1</sub> |  | 0.4<br><sub>-,-,-,2,0</sub> |  | 0.2 | 0.1 | 0.5 | 5.1 |
| Kevon Looney (LAL) | 35% | 6.5<br><sub>-,-,-,7,-</sub> | 1.6<br><sub>-,-,-,2,-</sub> |  | 2.5<br><sub>-,-,-,3,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.5 |
| Cameron Carr (LAL) | 32% | 6.4<br><sub>-,8,-,12,5</sub> | 3.3<br><sub>-,3,-,11,2</sub> |  | 0.9<br><sub>-,2,-,2,1</sub> |  | 0.4<br><sub>-,0,-,1,1</sub> |  | 0.3<br><sub>-,1,-,3,0</sub> |  | 0.2 | 0.1 | 0.4 | 4.6 |
| Bronny James (LAL) | 52% | 5.8<br><sub>-,-,-,9,6</sub> | 2.0<br><sub>-,-,-,0,7</sub> |  | 0.6<br><sub>-,-,-,0,1</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.1<br><sub>-,-,-,0,1</sub> |  | 0.2 | 0.1 | 0.3 | 2.9 |
| Chris Manon (LAL) | 52% | 5.3<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.0 |
| Cam Spencer (MEM) | 99% | 32.0<br><sub>27,36,34,32,31</sub> | 16.4<br><sub>25,11,14,21,20</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>5,6,3,2,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 7.9<br><sub>3,7,7,11,11</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>2,1,3,4,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.2 | 2.3 | 27.8 |
| Cedric Coward (MEM) | 99% | 31.5<br><sub>24,36,31,25,28</sub> | 19.8<br><sub>11,31,18,24,15</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>5,6,9,3,6</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 3.9<br><sub>0,3,6,2,6</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>1,7,4,5,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.5 | 2.7 | 30.9 |
| Jaylen Wells (MEM) | 99% | 24.9<br><sub>24,23,11,27,25</sub> | 9.9<br><sub>0,6,7,14,4</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>4,5,2,2,5</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.3<br><sub>0,0,0,2,2</sub> |  | 1.5<br><sub>0,1,1,1,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.1 | 0.8 | 14.4 |
| Cameron Boozer (MEM) | 99% | 23.9<br><sub>-,-,20,21,20</sub> | 11.9<br><sub>-,-,11,9,11</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 6.2<br><sub>-,-,6,5,6</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.5<br><sub>-,-,2,6,1</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>-,-,0,0,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.7 | 0.5 | 2.4 | 21.6 |
| Jerami Grant (MEM) | 99% | 23.6<br><sub>21,20,26,20,19</sub> | 11.6<br><sub>12,9,9,19,7</sub> |  | 2.4<br><sub>1,2,4,4,4</sub> |  | 1.6<br><sub>2,0,2,1,2</sub> |  | 1.6<br><sub>0,1,3,5,0</sub> |  | 0.6 | 0.5 | 1.2 | 15.6 |
| Zach Edey (MEM) | 98% | 20.8<br><sub>19,25,15,22,17</sub> | 8.5<br><sub>9,6,11,9,9</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 7.1<br><sub>6,8,8,5,4</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 1.0<br><sub>0,3,1,2,0</sub> |  | 0.0<br><sub>1,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.3 | 16.5 |
| Javon Small (MEM) | 99% | 19.8<br><sub>21,12,14,16,19</sub> | 8.8<br><sub>10,4,10,0,5</sub> |  | 2.9<br><sub>3,2,4,2,2</sub> |  | 4.2<br><sub>5,1,1,3,4</sub> |  | 1.1<br><sub>2,0,2,0,1</sub> |  | 0.7 | 0.1 | 1.3 | 15.8 |
| Taylor Hendricks (MEM) | 98% | 19.3<br><sub>22,11,12,15,19</sub> | 8.4<br><sub>13,2,3,10,23</sub> |  | 3.6<br><sub>3,1,2,4,4</sub> |  | 0.8<br><sub>1,0,1,0,1</sub> |  | 0.8<br><sub>2,0,0,2,0</sub> |  | 0.7 | 0.4 | 0.8 | 12.8 |
| Isaiah Stewart (MEM) | 99% | 18.4<br><sub>21,22,21,12,12</sub> | 8.7<br><sub>3,14,12,9,4</sub> |  | 4.2<br><sub>4,5,5,5,1</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.3 | 0.9 | 1.0 | 13.5 |
| Jahmai Mashack (MEM) | 91% | 13.5<br><sub>16,11,-,-,-</sub> | 3.2<br><sub>3,0,-,-,-</sub> |  | 1.7<br><sub>2,1,-,-,-</sub> |  | 1.5<br><sub>1,2,-,-,-</sub> |  | 0.2<br><sub>1,0,-,-,-</sub> |  | 0.7 | 0.3 | 0.7 | 6.4 |
| Olivier-Maxence Prosper (MEM) | 72% | 13.4<br><sub>5,-,12,5,4</sub> | 5.9<br><sub>6,-,0,0,2</sub> |  | 2.3<br><sub>0,-,1,0,0</sub> |  | 0.7<br><sub>0,-,1,0,0</sub> |  | 0.5<br><sub>1,-,0,0,0</sub> |  | 0.5 | 0.2 | 0.6 | 8.8 |

</details>

<details><summary>if Kris Murray plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves (LAL) | 99% | 37.0<br><sub>38,36,37,27,34</sub> | 27.8<br><sub>35,27,16,18,25</sub> | 28.5 · –<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>7,4,2,3,7</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 6.2<br><sub>8,8,6,4,6</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>6,4,0,1,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.5 | 3.5 | 38.6 |
| Walker Kessler (LAL) | 99% | 32.2<br><sub>30,35,34,25,28</sub> | 13.0<br><sub>12,12,17,5,7</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 11.6<br><sub>8,13,20,4,15</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>3,0,3,0,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.5 | 1.8 | 26.8 |
| Quentin Grimes (LAL) | 99% | 31.3<br><sub>31,37,20,22,32</sub> | 15.3<br><sub>9,25,3,4,18</sub> | 18.5 · –<br><sub>o 44% · u 56%</sub> | 3.4<br><sub>2,3,3,4,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>3,7,0,2,5</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>3,2,0,0,3</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.8 | 0.4 | 2.1 | 22.2 |
| Jake LaRavia (LAL) | 99% | 28.2<br><sub>34,37,33,18,28</sub> | 8.2<br><sub>11,13,9,4,5</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>2,2,5,3,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>3,1,1,0,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.9<br><sub>2,2,1,1,1</sub> |  | 1.3 | 0.6 | 1.3 | 14.8 |
| Matisse Thybulle (LAL) | 99% | 24.3<br><sub>6,-,23,16,27</sub> | 7.3<br><sub>0,-,3,0,13</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>0,-,1,4,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>0,-,3,0,0</sub> |  | 1.1<br><sub>0,-,1,0,3</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 2.2 | 0.8 | 1.0 | 11.4 |
| Ziaire Williams (LAL) | 99% | 21.2<br><sub>20,32,23,18,19</sub> | 8.4<br><sub>3,14,5,16,4</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>1,6,3,1,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.2<br><sub>0,3,1,0,0</sub> |  | 1.2<br><sub>1,3,1,2,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.9 | 0.3 | 1.0 | 12.1 |
| Collin Sexton (LAL) | 99% | 19.7<br><sub>17,23,12,13,20</sub> | 13.1<br><sub>8,14,10,10,14</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>3,2,1,0,4</sub> |  | 2.6<br><sub>2,4,1,1,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>1,0,2,2,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.2 | 1.7 | 17.8 |
| Sandro Mamukelashvili (LAL) | 99% | 16.9<br><sub>9,19,11,16,13</sub> | 7.4<br><sub>0,6,5,7,7</sub> |  | 3.5<br><sub>2,6,2,6,1</sub> |  | 1.2<br><sub>1,2,0,0,0</sub> |  | 0.8<br><sub>0,0,1,2,1</sub> |  | 0.6 | 0.4 | 0.7 | 12.1 |
| Jarred Vanderbilt (LAL) | 80% | 12.3<br><sub>-,11,11,11,14</sub> | 2.5<br><sub>-,0,2,0,2</sub> |  | 3.8<br><sub>-,5,4,6,6</sub> |  | 0.9<br><sub>-,1,1,2,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 7.3 |
| Adou Thiero (LAL) | 88% | 10.9<br><sub>19,-,-,16,9</sub> | 3.3<br><sub>11,-,-,3,0</sub> |  | 2.2<br><sub>1,-,-,6,1</sub> |  | 0.7<br><sub>1,-,-,1,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.5 | 0.6 | 0.6 | 6.2 |
| Carson Cooper (LAL) | 35% | 9.6<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.6 | 7.4 |
| Cameron Carr (LAL) | 32% | 9.3<br><sub>-,8,-,12,5</sub> | 4.5<br><sub>-,3,-,11,2</sub> |  | 1.2<br><sub>-,2,-,2,1</sub> |  | 0.6<br><sub>-,0,-,1,1</sub> |  | 0.6<br><sub>-,1,-,3,0</sub> |  | 0.2 | 0.1 | 0.6 | 6.2 |
| Jaden Hardy (LAL) | 52% | 8.9<br><sub>-,-,-,6,6</sub> | 5.1<br><sub>-,-,-,6,0</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.9<br><sub>-,-,-,2,1</sub> |  | 0.7<br><sub>-,-,-,2,0</sub> |  | 0.2 | 0.1 | 0.7 | 6.8 |
| AK Okereke (LAL) | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.1 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Kevon Looney (LAL) | 35% | 7.6<br><sub>-,-,-,7,-</sub> | 1.8<br><sub>-,-,-,2,-</sub> |  | 2.8<br><sub>-,-,-,3,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.2 |
| Bronny James (LAL) | 52% | 7.5<br><sub>-,-,-,9,6</sub> | 2.4<br><sub>-,-,-,0,7</sub> |  | 0.8<br><sub>-,-,-,0,1</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.1<br><sub>-,-,-,0,1</sub> |  | 0.2 | 0.1 | 0.4 | 3.6 |
| Chris Manon (LAL) | 52% | 5.9<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.3 |
| Cam Spencer (MEM) | 99% | 30.8<br><sub>27,36,34,32,31</sub> | 16.3<br><sub>25,11,14,21,20</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>5,6,3,2,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 7.9<br><sub>3,7,7,11,11</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>2,1,3,4,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.2 | 2.4 | 27.6 |
| Cedric Coward (MEM) | 99% | 30.7<br><sub>24,36,31,25,28</sub> | 19.8<br><sub>11,31,18,24,15</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 7.0<br><sub>5,6,9,3,6</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 3.6<br><sub>0,3,6,2,6</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>1,7,4,5,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.5 | 2.7 | 30.3 |
| Kris Murray (MEM) | 100% | 23.8<br><sub>23,31,28,22,24</sub> | 5.5<br><sub>0,8,7,6,4</sub> | 5.5 · – | 3.5<br><sub>2,6,7,1,3</sub> | 3.5 | 1.8<br><sub>0,1,6,2,3</sub> |  | 0.6<br><sub>0,2,1,2,0</sub> |  | 1.0 | 0.4 | 0.9 | 10.8 |
| Jaylen Wells (MEM) | 99% | 23.2<br><sub>24,23,11,27,25</sub> | 9.4<br><sub>0,6,7,14,4</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>4,5,2,2,5</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.2<br><sub>0,0,0,2,2</sub> |  | 1.3<br><sub>0,1,1,1,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.1 | 0.7 | 13.6 |
| Cameron Boozer (MEM) | 99% | 22.1<br><sub>-,-,20,21,20</sub> | 11.2<br><sub>-,-,11,9,11</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 5.8<br><sub>-,-,6,5,6</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.2<br><sub>-,-,2,6,1</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.0<br><sub>-,-,0,0,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.6 | 0.4 | 2.4 | 20.2 |
| Jerami Grant (MEM) | 99% | 21.4<br><sub>21,20,26,20,19</sub> | 11.1<br><sub>12,9,9,19,7</sub> |  | 2.2<br><sub>1,2,4,4,4</sub> |  | 1.4<br><sub>2,0,2,1,2</sub> |  | 1.4<br><sub>0,1,3,5,0</sub> |  | 0.5 | 0.5 | 1.1 | 14.8 |
| Zach Edey (MEM) | 98% | 19.1<br><sub>19,25,15,22,17</sub> | 8.1<br><sub>9,6,11,9,9</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 6.4<br><sub>6,8,8,5,4</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 0.9<br><sub>0,3,1,2,0</sub> |  | 0.0<br><sub>1,0,0,0,0</sub> |  | 0.5 | 0.9 | 1.3 | 15.4 |
| Javon Small (MEM) | 99% | 18.2<br><sub>21,12,14,16,19</sub> | 8.3<br><sub>10,4,10,0,5</sub> |  | 2.6<br><sub>3,2,4,2,2</sub> |  | 4.0<br><sub>5,1,1,3,4</sub> |  | 1.0<br><sub>2,0,2,0,1</sub> |  | 0.7 | 0.1 | 1.4 | 14.9 |
| Taylor Hendricks (MEM) | 98% | 16.8<br><sub>22,11,12,15,19</sub> | 7.7<br><sub>13,2,3,10,23</sub> |  | 3.1<br><sub>3,1,2,4,4</sub> |  | 0.7<br><sub>1,0,1,0,1</sub> |  | 0.8<br><sub>2,0,0,2,0</sub> |  | 0.6 | 0.4 | 0.8 | 11.6 |
| Isaiah Stewart (MEM) | 99% | 16.0<br><sub>21,22,21,12,12</sub> | 7.8<br><sub>3,14,12,9,4</sub> |  | 3.6<br><sub>4,5,5,5,1</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.5<br><sub>0,0,0,1,0</sub> |  | 0.3 | 0.7 | 0.9 | 12.0 |
| Jahmai Mashack (MEM) | 91% | 11.2<br><sub>16,11,-,-,-</sub> | 2.6<br><sub>3,0,-,-,-</sub> |  | 1.4<br><sub>2,1,-,-,-</sub> |  | 1.3<br><sub>1,2,-,-,-</sub> |  | 0.1<br><sub>1,0,-,-,-</sub> |  | 0.6 | 0.2 | 0.7 | 5.3 |
| Olivier-Maxence Prosper (MEM) | 72% | 9.8<br><sub>5,-,12,5,4</sub> | 4.6<br><sub>6,-,0,0,2</sub> |  | 1.6<br><sub>0,-,1,0,0</sub> |  | 0.5<br><sub>0,-,1,0,0</sub> |  | 0.4<br><sub>1,-,0,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 6.8 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-27/`._
