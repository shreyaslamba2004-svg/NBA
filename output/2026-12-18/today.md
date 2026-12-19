# NBA model · Fri 18 Dec 2026 (US date)

Updated **Sat 19 Dec, 12:09 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-18/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Green PTS over 9.5 (10+) | PHX @ MIL | draftkings | 2.89 | 2.45 | 2.31 | 43.2% | 40.2% | 40.9% | +18.1% | +24.9% | 2.0% |
| Quentin Grimes PTS over 11.5 (12+) | LAL @ MIN | draftkings | 2.53 | 2.35 | 2.51 | 39.9% | 43.5% | 42.6% | +7.8% | +0.9% | 1.3% |
| Bam Adebayo PTS over 24.5 (25+) | LAC @ MIA | draftkings | 3.77 | 3.53 | 2.52 | 39.7% | 24.8% | 28.3% | +6.8% | +49.8% | 0.6% |
| MIL to win | PHX @ MIL | draftkings | 3.21 | 3.03 | 4.62 | 21.7% | 33.0% | 33.0% | +6.0% | -30.5% | 0.7% |
| Oso Ighodaro AST over 3.5 (4+) | PHX @ MIL | draftkings | 3.60 | 3.41 | 2.49 | 40.2% | 26.0% | 29.3% | +5.5% | +44.7% | 0.5% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bam Adebayo PTS over 34.5 (35+) | LAC @ MIA | draftkings | 22.00 | 16.81 | 8.71 | 11.5% | 4.2% | 5.9% | +31.0% | +152.6% | 0.4% |
| Giannis Antetokounmpo PA over 54.5 (55+) | LAC @ MIA | draftkings | 23.00 | 18.83 | 10.70 | 9.3% | 4.1% | 5.3% | +22.1% | +115.1% | 0.2% |
| Giannis Antetokounmpo REB over 19.5 (20+) | LAC @ MIA | draftkings | 17.60 | 14.62 | 8.47 | 11.8% | 5.3% | 6.8% | +20.4% | +107.7% | 0.3% |
| Bam Adebayo PTS over 29.5 (30+) | LAC @ MIA | draftkings | 9.00 | 7.56 | 4.45 | 22.5% | 10.4% | 13.2% | +19.1% | +102.2% | 0.6% |
| Giannis Antetokounmpo PA over 49.5 (50+) | LAC @ MIA | draftkings | 12.20 | 10.37 | 6.22 | 16.1% | 7.7% | 9.6% | +17.7% | +96.0% | 0.4% |
| Kevin Durant PRA over 44.5 (45+) | HOU @ MEM | draftkings | 14.20 | 12.14 | 7.34 | 13.6% | 6.6% | 8.2% | +17.0% | +93.4% | 0.3% |
| Giannis Antetokounmpo REB over 17.5 (18+) | LAC @ MIA | draftkings | 9.20 | 7.88 | 4.79 | 20.9% | 10.2% | 12.7% | +16.7% | +92.1% | 0.5% |
| Luka Doncic PA over 59.5 (60+) | LAL @ MIN | draftkings | 21.00 | 18.05 | 11.01 | 9.1% | 4.5% | 5.5% | +16.4% | +90.8% | 0.2% |
| Kevin Durant PRA over 49.5 (50+) | HOU @ MEM | draftkings | 27.00 | 23.26 | 14.25 | 7.0% | 3.5% | 4.3% | +16.1% | +89.5% | 0.2% |
| Bobby Portis REB over 9.5 (10+) | LAC @ MIA | draftkings | 11.40 | 9.86 | 6.09 | 16.4% | 8.2% | 10.1% | +15.6% | +87.1% | 0.4% |
| Kevin Durant PA over 39.5 (40+) | HOU @ MEM | draftkings | 15.60 | 13.51 | 8.36 | 12.0% | 6.0% | 7.4% | +15.4% | +86.6% | 0.3% |
| Miles Bridges AST over 5.5 (6+) | PHX @ MIL | draftkings | 11.40 | 10.06 | 6.42 | 15.6% | 8.2% | 9.9% | +13.3% | +77.6% | 0.3% |
| Oso Ighodaro AST over 5.5 (6+) | PHX @ MIL | draftkings | 12.80 | 11.34 | 7.27 | 13.8% | 7.3% | 8.8% | +13.0% | +76.0% | 0.3% |
| Kevin Durant PR over 39.5 (40+) | HOU @ MEM | draftkings | 12.80 | 11.45 | 7.49 | 13.4% | 7.3% | 8.7% | +11.7% | +70.9% | 0.2% |
| Luka Doncic PA over 54.5 (55+) | LAL @ MIN | draftkings | 11.40 | 10.25 | 6.75 | 14.8% | 8.2% | 9.8% | +11.3% | +68.9% | 0.3% |
| Kevin Durant PTS over 39.5 (40+) | HOU @ MEM | draftkings | 30.00 | 27.10 | 17.98 | 5.6% | 3.1% | 3.7% | +10.8% | +66.9% | 0.1% |
| Bobby Portis REB over 11.5 (12+) | LAC @ MIA | draftkings | 24.00 | 21.74 | 14.55 | 6.9% | 3.9% | 4.6% | +10.3% | +64.9% | 0.1% |
| Kevin Durant PTS over 34.5 (35+) | HOU @ MEM | draftkings | 14.20 | 12.89 | 8.64 | 11.6% | 6.6% | 7.8% | +10.2% | +64.4% | 0.2% |
| Brook Lopez REB over 7.5 (8+) | LAC @ MIA | draftkings | 7.70 | 7.00 | 4.71 | 21.2% | 12.1% | 14.3% | +10.0% | +63.6% | 0.4% |
| Bam Adebayo REB over 13.5 (14+) | LAC @ MIA | draftkings | 9.20 | 8.38 | 5.67 | 17.6% | 10.2% | 11.9% | +9.7% | +62.4% | 0.3% |
| Oso Ighodaro PR over 14.5 (15+) | PHX @ MIL | draftkings | 4.87 | 4.44 | 3.00 | 33.3% | 19.2% | 22.5% | +9.7% | +62.3% | 0.6% |
| Kevin Durant PR over 44.5 (45+) | HOU @ MEM | draftkings | 24.00 | 21.93 | 14.86 | 6.7% | 3.9% | 4.6% | +9.5% | +61.5% | 0.1% |
| Kevin Durant PRA over 39.5 (40+) | HOU @ MEM | draftkings | 6.64 | 6.07 | 4.12 | 24.3% | 14.1% | 16.5% | +9.4% | +61.1% | 0.4% |
| Oso Ighodaro REB over 7.5 (8+) | PHX @ MIL | draftkings | 6.43 | 5.90 | 4.03 | 24.8% | 14.5% | 17.0% | +9.0% | +59.5% | 0.4% |
| Bobby Portis REB over 7.5 (8+) | LAC @ MIA | draftkings | 4.70 | 4.31 | 2.95 | 33.9% | 19.9% | 23.2% | +9.0% | +59.3% | 0.6% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jovic PTS over 5.5 (6+) | LAC @ MIA | tab | 1.95 | 1.73 | 1.53 | 65.5% | 55.6% | 57.9% | +13.1% | +27.9% | 2.0% |
| Giannis Antetokounmpo REB over 14.5 (15+) | LAC @ MIA | draftkings | 3.47 | 3.29 | 2.41 | 41.6% | 26.9% | 30.4% | +5.5% | +44.3% | 0.5% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dylan Harper PTS under 18.5 | CHI @ SAS | draftkings | 1.98 | 1.88 | 1.54 | 65.1% | 49.6% | 53.3% | +5.5% | +28.9% | 1.4% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| LAC @ MIA | Sat 19 Dec 12:00 | 109.4–118.4 | LAC 26% | 3.83 / 1.35 | MIA -9.5 | 227.5 | MIA -9.5 covers 49%; o232.5 40% |
| HOU @ MEM | Sat 19 Dec 12:00 | 114.5–110.3 | HOU 62% | 1.62 / 2.61 | MEM +4.5 | 224.5 | MEM +5.5 covers 53%; o222.5 54% |
| PHX @ MIL | Sat 19 Dec 12:00 | 117.0–106.1 | PHX 78% | 1.28 / 4.62 | MIL +10.5 | 223.5 | MIL +7.5 covers 41%; o223.5 49% |
| LAL @ MIN | Sat 19 Dec 12:00 | 112.5–114.1 | LAL 45% | 2.20 / 1.83 | MIN -1.5 | 226.5 | MIN -1.5 covers 52%; o225.5 52% |
| SAC @ NOP | Sat 19 Dec 12:00 | 112.6–117.4 | SAC 36% | 2.75 / 1.57 | NOP -4.5 | 229.5 | NOP -8.5 covers 40%; o232.5 45% |
| CHI @ SAS | Sat 19 Dec 12:00 | 109.9–118.4 | CHI 27% | 3.64 / 1.38 | SAS -8.5 | 227.5 | SAS -12.5 covers 39%; o224.5 57% |

### LAC @ MIA
Out: Keshad Johnson (MIA), Davion Mitchell (MIA), Andrew Wiggins (MIA), Bradley Beal (LAC), Aaron Gordon (LAC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Isaiah Jackson PTS over 7.5 (8+) | LAC @ MIA | pointsbetau | 1.90 | 1.85 | 1.64 | 61.0% | 51.9% | 54.0% | +2.8% | +15.9% | 0.8% |
| Bam Adebayo PTS over 19.5 (20+) | LAC @ MIA | draftkings | 1.92 | 1.88 | 1.62 | 61.9% | 50.4% | 53.2% | +1.9% | +18.7% | 0.5% |
| Darius Garland PTS over 19.5 (20+) | LAC @ MIA | draftkings | 2.04 | 2.01 | 1.83 | 54.7% | 48.3% | 49.8% | +1.6% | +11.7% | 0.4% |
| Brook Lopez REB over 4.5 (5+) | LAC @ MIA | draftkings | 2.08 | 2.06 | 1.67 | 60.0% | 45.0% | 48.6% | +1.0% | +24.8% | 0.2% |
| Bobby Portis PTS over 8.5 (9+) | LAC @ MIA | draftkings | 2.00 | 1.98 | 1.78 | 56.3% | 48.6% | 50.4% | +0.8% | +12.6% | 0.2% |
| Giannis Antetokounmpo REB over 12.5 (13+) | LAC @ MIA | draftkings | 2.08 | 2.07 | 1.69 | 59.2% | 44.9% | 48.3% | +0.4% | +23.1% | 0.1% |
| Bam Adebayo PA over 23.5 (24+) | LAC @ MIA | draftkings | 1.88 | 1.88 | 1.56 | 64.1% | 50.0% | 53.3% | +0.1% | +20.4% | 0.0% |
| Bobby Portis PR over 13.5 (14+) | LAC @ MIA | draftkings | 1.90 | 1.90 | 1.57 | 63.9% | 49.2% | 52.7% | +0.1% | +21.4% | 0.0% |

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram | 98% | 34.8<br><sub>-,37,35,41,26</sub> | 21.9<br><sub>-,35,18,22,12</sub> | 20.5 · 20.5<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>-,4,4,6,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 4.5<br><sub>-,4,8,6,1</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.7<br><sub>-,2,2,1,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.6 | 3.2 | 32.0 |
| Darius Garland | 99% | 32.9<br><sub>20,32,34,38,23</sub> | 21.5<br><sub>8,16,22,28,10</sub> | 18.5 · 18.5<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>3,2,1,4,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 6.8<br><sub>8,7,7,7,6</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>1,1,3,1,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.2 | 3.4 | 30.9 |
| Max Strus | 99% | 27.0<br><sub>28,24,21,24,20</sub> | 9.0<br><sub>3,10,5,3,3</sub> | 8.5 · 8.5<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>5,4,4,9,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>3,5,1,1,0</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>1,1,1,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.2 | 1.2 | 16.4 |
| Brook Lopez | 99% | 26.9<br><sub>29,26,23,27,22</sub> | 12.0<br><sub>26,1,7,0,7</sub> | 9.5 · 9.5<br><sub>o 51% · u 49%</sub> | 5.4<br><sub>11,7,2,2,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>2,1,1,2,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>4,0,0,0,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.6 | 1.0 | 1.1 | 19.2 |
| Keaton Wagler | 99% | 25.3<br><sub>29,17,16,17,26</sub> | 12.9<br><sub>29,9,10,7,14</sub> | 12.5 · 12.5<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>3,1,8,2,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>4,1,1,3,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>4,0,1,1,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.8 | 0.2 | 1.8 | 19.4 |
| Isaiah Jackson | 99% | 22.6<br><sub>14,22,11,25,17</sub> | 9.5<br><sub>11,10,7,6,4</sub> | 8.5 · 7.5<br><sub>o 54% · u 46%</sub> | 6.8<br><sub>5,4,3,6,7</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>2,1,0,2,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.1<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 13% · u 87%</sub> | 1.1 | 1.1 | 1.3 | 18.2 |
| Kobe Sanders | 91% | 22.6<br><sub>30,7,14,14,24</sub> | 8.1<br><sub>7,2,6,6,9</sub> | 9.5 · 9.5<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>5,1,1,3,3</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.9<br><sub>2,0,0,1,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>1,0,2,2,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.2 | 1.0 | 12.7 |
| Baba Miller | 63% | 17.6<br><sub>18,-,14,-,16</sub> | 7.4<br><sub>4,-,16,-,4</sub> |  | 2.8<br><sub>6,-,2,-,2</sub> |  | 1.7<br><sub>2,-,0,-,1</sub> |  | 0.4<br><sub>1,-,0,-,0</sub> |  | 0.7 | 0.5 | 1.0 | 11.9 |
| Gradey Dick | 52% | 16.7<br><sub>11,-,-,-,9</sub> | 7.0<br><sub>2,-,-,-,9</sub> |  | 2.6<br><sub>2,-,-,-,2</sub> |  | 0.9<br><sub>1,-,-,-,0</sub> |  | 0.6<br><sub>0,-,-,-,1</sub> |  | 0.6 | 0.1 | 0.7 | 10.6 |
| Yanic Konan Niederhauser | 88% | 14.4<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 3.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.7 | 0.7 | 8.4 |
| Jalen Pickett | 23% | 11.5<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 6.7 |
| Blake Wesley | 52% | 11.4<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.8 | 7.0 |
| Cam Christie | 52% | 11.3<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 6.4 |
| Nick Martinelli | 58% | 11.3<br><sub>-,-,-,-,3</sub> | 3.3<br><sub>-,-,-,-,0</sub> |  | 2.8<br><sub>-,-,-,-,1</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.2 | 0.5 | 6.7 |

</details>

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bam Adebayo | 99% | 36.9<br><sub>34,23,31,35,38</sub> | 23.2<br><sub>20,20,11,30,30</sub> | 19.5 · 19.5<br><sub>o 53% · u 47%</sub> | 10.1<br><sub>1,11,14,7,5</sub> | 8.5<br><sub>o 56% · u 44%</sub> | 4.7<br><sub>1,6,2,1,1</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.5<br><sub>1,3,0,2,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.5 | 0.7 | 2.0 | 38.0 |
| Giannis Antetokounmpo | 91% | 35.7<br><sub>-,27,33,33,34</sub> | 30.3<br><sub>-,21,23,28,12</sub> | 28.5 · 27.5<br><sub>o 52% · u 48%</sub> | 13.9<br><sub>-,4,16,13,20</sub> | 12.5<br><sub>o 48% · u 52%</sub> | 7.1<br><sub>-,7,7,10,3</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 0.5<br><sub>-,0,1,0,0</sub> | 0.5<br><sub>o 40% · u 60%</sub> | 1.1 | 1.1 | 3.8 | 51.3 |
| Pelle Larsson | 96% | 32.5<br><sub>29,23,-,28,30</sub> | 12.4<br><sub>14,10,-,7,8</sub> | 10.5 · 11.5<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>6,1,-,2,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 4.3<br><sub>2,1,-,3,5</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>0,0,-,0,2</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.2 | 0.2 | 2.2 | 20.6 |
| Klay Thompson | 98% | 29.9<br><sub>19,23,22,28,22</sub> | 15.4<br><sub>6,12,15,14,11</sub> | 14.5 · 14.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>1,4,1,3,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.8<br><sub>4,5,0,3,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>0,4,3,4,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.6 | 1.2 | 20.8 |
| Ryan Conwell | 98% | 29.6<br><sub>20,19,28,20,27</sub> | 12.0<br><sub>8,19,17,9,14</sub> | 10.5 · 11.5<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>3,0,4,0,0</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>1,1,0,2,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.2<br><sub>2,5,4,2,4</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.1 | 0.2 | 1.4 | 17.0 |
| Bobby Portis | 99% | 22.9<br><sub>17,21,15,15,16</sub> | 10.0<br><sub>11,10,12,3,6</sub> | 8.5 · 8.5<br><sub>o 50% · u 50%</sub> | 6.4<br><sub>6,5,7,4,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 1.3<br><sub>0,0,0,0,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.5<br><sub>1,2,4,1,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.7 | 0.3 | 0.8 | 17.8 |
| Nikola Jovic | 88% | 20.4<br><sub>27,13,17,16,9</sub> | 7.8<br><sub>12,8,6,15,6</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>5,2,4,2,0</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>9,3,1,0,1</sub> |  | 1.1<br><sub>2,2,2,4,2</sub> |  | 0.6 | 0.5 | 0.9 | 14.2 |
| Myron Gardner | 63% | 19.5<br><sub>15,3,27,-,-</sub> | 6.2<br><sub>6,0,0,-,-</sub> |  | 4.3<br><sub>4,0,7,-,-</sub> |  | 1.5<br><sub>0,0,3,-,-</sub> |  | 0.7<br><sub>0,0,0,-,-</sub> |  | 0.6 | 0.5 | 0.8 | 12.0 |
| Tim Hardaway Jr. | 25% | 17.0<br><sub>-,-,-,-,-</sub> | 6.4<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 9.1 |
| Dru Smith | 67% | 16.8<br><sub>3,23,10,13,10</sub> | 4.3<br><sub>0,6,0,3,0</sub> | 6.5 · –<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>0,4,1,2,1</sub> | 3.5<br><sub>o 36% · u 64%</sub> | 2.6<br><sub>0,6,0,0,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 0.4<br><sub>0,0,0,1,0</sub> | 0.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.3 | 0.8 | 9.2 |
| Simone Fontecchio | 43% | 15.5<br><sub>17,8,-,-,-</sub> | 7.1<br><sub>10,6,-,-,-</sub> |  | 2.7<br><sub>3,0,-,-,-</sub> |  | 1.1<br><sub>1,1,-,-,-</sub> |  | 1.1<br><sub>2,2,-,-,-</sub> |  | 0.5 | 0.2 | 0.6 | 10.9 |
| Nick Richards | 38% | 9.7<br><sub>4,7,-,-,-</sub> | 3.7<br><sub>2,8,-,-,-</sub> |  | 3.5<br><sub>2,3,-,-,-</sub> |  | 0.4<br><sub>0,1,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.5 | 0.6 | 7.6 |
| Tre Donaldson | 36% | 8.1<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 1.3 | 3.6 |

</details>


### HOU @ MEM
Out: Cameron Boozer (MEM), GG Jackson (MEM), Ty Jerome (MEM), Steven Adams (HOU)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zach Edey PTS under 9.5 | HOU @ MEM | draftkings | 2.01 | 1.97 | 1.76 | 56.9% | 48.9% | 50.8% | +2.1% | +14.4% | 0.5% |
| Isaiah Stewart PTS under 9.5 | HOU @ MEM | draftkings | 1.98 | 1.96 | 1.75 | 57.1% | 49.3% | 51.1% | +1.2% | +13.0% | 0.3% |
| Jaylen Wells PTS over 8.5 (9+) | HOU @ MEM | pointsbetau | 1.90 | 1.88 | 1.64 | 61.2% | 50.8% | 53.2% | +1.2% | +16.2% | 0.3% |
| Cedric Coward PTS under 20.5 | HOU @ MEM | draftkings | 1.89 | 1.88 | 1.60 | 62.6% | 50.4% | 53.3% | +0.9% | +18.6% | 0.2% |
| Tari Eason PTS over 8.5 (9+) | HOU @ MEM | sportsbet | 1.96 | 1.95 | 1.68 | 59.4% | 48.9% | 51.3% | +0.7% | +16.6% | 0.2% |
| Amen Thompson PTS over 15.5 (16+) | HOU @ MEM | pointsbetau | 2.00 | 1.99 | 1.80 | 55.6% | 48.7% | 50.3% | +0.7% | +11.2% | 0.2% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 114.5–110.3 | HOU 62% | 1.62 / 2.61 | MEM +4.5 | 224.5 | MEM +5.5 covers 53%; o222.5 54% |
| Expected (weighted by chance each plays) | 114.5–110.4 | HOU 61% | 1.63 / 2.59 | MEM +4.5 | 224.5 | MEM +5.5 covers 53%; o222.5 55% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Lawson Lovering (MEM) | Day-To-Day | 70% | 6.4 | 1.9 | 1.5 | 0.3 | 0.0 | 0.2 | 0.2 | 0.4 | 3.7 | small |

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant | 99% | 36.6<br><sub>30,34,38,37,30</sub> | 23.2<br><sub>15,33,26,27,21</sub> | 20.5 · 21.5<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>1,3,3,9,1</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>3,8,6,3,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>0,5,1,2,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.9 | 2.7 | 32.9 |
| Amen Thompson | 97% | 35.1<br><sub>31,27,38,42,21</sub> | 17.5<br><sub>11,12,31,26,10</sub> | 15.5 · 15.5<br><sub>o 50% · u 50%</sub> | 7.3<br><sub>7,8,7,17,4</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 3.8<br><sub>4,1,1,6,5</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 0.6<br><sub>0,0,2,2,1</sub> |  | 1.3 | 0.7 | 1.9 | 28.6 |
| Alperen Sengun | 84% | 34.8<br><sub>37,33,33,-,26</sub> | 21.1<br><sub>35,21,18,-,15</sub> | 20.5 · 20.5<br><sub>o 49% · u 51%</sub> | 9.3<br><sub>12,10,8,-,6</sub> | 8.5<br><sub>o 55% · u 45%</sub> | 7.0<br><sub>8,11,11,-,5</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 0.7<br><sub>1,0,0,-,0</sub> |  | 1.1 | 1.1 | 3.0 | 37.5 |
| Jabari Smith Jr. | 99% | 34.2<br><sub>36,30,34,38,24</sub> | 15.0<br><sub>20,17,9,17,14</sub> | 13.5 · 13.5<br><sub>o 51% · u 49%</sub> | 6.9<br><sub>6,5,9,8,10</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>3,1,1,4,2</sub> |  | 2.0<br><sub>1,5,0,1,0</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.7 | 0.9 | 1.2 | 23.7 |
| Fred VanVleet | 72% | 31.4<br><sub>24,29,34,-,24</sub> | 12.8<br><sub>9,8,3,-,11</sub> | 11.5 · 11.5<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>2,3,1,-,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 5.5<br><sub>8,6,7,-,5</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.3<br><sub>1,2,1,-,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.3 | 0.5 | 1.4 | 21.1 |
| Tari Eason | 99% | 25.2<br><sub>19,23,23,37,20</sub> | 10.4<br><sub>8,11,10,16,15</sub> | 8.5 · 8.5<br><sub>o 51% · u 49%</sub> | 5.8<br><sub>6,6,4,7,5</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>0,0,1,3,3</sub> |  | 1.1<br><sub>1,3,0,2,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.1 | 0.9 | 1.2 | 17.7 |
| Marcus Smart | 93% | 23.6<br><sub>25,19,23,33,19</sub> | 7.7<br><sub>2,3,10,9,7</sub> | 5.5 · 5.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>4,3,3,5,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.8<br><sub>2,3,3,4,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.0<br><sub>0,0,1,1,2</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.0 | 0.5 | 1.6 | 12.9 |
| Reed Sheppard | 98% | 19.7<br><sub>24,18,13,19,21</sub> | 8.7<br><sub>18,14,0,0,13</sub> | 7.5 · 7.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>2,2,0,1,3</sub> |  | 2.1<br><sub>3,1,2,0,4</sub> |  | 1.5<br><sub>4,4,0,0,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.5 | 0.9 | 12.6 |
| Clint Capela | 58% | 12.0<br><sub>-,1,4,-,14</sub> | 3.2<br><sub>-,0,0,-,4</sub> |  | 4.1<br><sub>-,0,0,-,6</sub> |  | 0.8<br><sub>-,0,0,-,0</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.4 | 0.8 | 0.5 | 8.0 |
| Bogdan Bogdanovic | 67% | 11.5<br><sub>-,10,-,10,10</sub> | 4.1<br><sub>-,2,-,6,0</sub> |  | 1.3<br><sub>-,2,-,0,0</sub> |  | 1.0<br><sub>-,2,-,0,0</sub> |  | 0.5<br><sub>-,0,-,2,0</sub> |  | 0.3 | 0.1 | 0.5 | 6.3 |
| Oscar Tshiebwe | 58% | 8.7<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 3.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 7.3 |
| Isaiah Crawford | 64% | 7.6<br><sub>2,1,-,6,9</sub> | 2.3<br><sub>0,0,-,0,0</sub> |  | 1.6<br><sub>0,0,-,0,1</sub> |  | 0.4<br><sub>0,0,-,1,0</sub> |  | 0.1<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.3 |
| Jae'Sean Tate | 52% | 6.5<br><sub>2,1,-,-,6</sub> | 2.0<br><sub>0,0,-,-,0</sub> |  | 1.5<br><sub>0,0,-,-,1</sub> |  | 0.4<br><sub>0,0,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |

</details>

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward | 99% | 31.4<br><sub>28,34,30,36,33</sub> | 19.1<br><sub>9,17,25,44,27</sub> | 20.5 · 20.5<br><sub>o 47% · u 53%</sub> | 7.5<br><sub>8,8,11,6,10</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>2,4,7,6,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>1,3,6,4,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.5 | 2.3 | 30.4 |
| Cam Spencer | 99% | 30.6<br><sub>32,37,29,35,32</sub> | 16.2<br><sub>24,15,25,12,20</sub> | 15.5 · 16.5<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>5,6,3,1,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 7.1<br><sub>7,6,8,6,11</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>5,1,5,3,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.2 | 1.8 | 26.6 |
| Kris Murray | 98% | 25.5<br><sub>27,23,28,26,31</sub> | 6.1<br><sub>9,5,8,4,7</sub> | 5.5 · 5.5<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>7,1,9,5,6</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.7<br><sub>4,1,3,4,2</sub> |  | 0.6<br><sub>1,1,1,0,1</sub> |  | 1.1 | 0.5 | 0.8 | 11.7 |
| Jaylen Wells | 99% | 25.3<br><sub>26,26,20,23,24</sub> | 10.7<br><sub>9,7,8,6,11</sub> | 8.5 · 8.5<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>6,4,4,0,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.3<br><sub>1,1,3,2,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>2,1,2,1,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.2 | 0.7 | 15.0 |
| Zach Edey | 97% | 22.4<br><sub>22,19,23,26,26</sub> | 9.4<br><sub>9,5,19,10,6</sub> | 9.5 · 9.5<br><sub>o 49% · u 51%</sub> | 7.3<br><sub>7,11,8,6,6</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>1,1,2,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.2 | 17.8 |
| Jerami Grant | 99% | 22.2<br><sub>-,-,17,25,21</sub> | 11.0<br><sub>-,-,7,18,11</sub> | 9.5 · 9.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>-,-,1,3,0</sub> |  | 1.4<br><sub>-,-,2,2,3</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>-,-,1,4,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.5 | 1.1 | 14.5 |
| Isaiah Stewart | 99% | 19.0<br><sub>21,20,19,20,20</sub> | 9.4<br><sub>13,8,10,15,11</sub> | 9.5 · 9.5<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>7,6,4,8,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>2,0,0,1,0</sub> |  | 0.6<br><sub>0,0,1,2,2</sub> |  | 0.3 | 1.0 | 1.0 | 14.3 |
| Javon Small | 99% | 18.1<br><sub>8,11,19,14,17</sub> | 9.1<br><sub>6,5,17,13,11</sub> |  | 2.6<br><sub>3,3,5,1,1</sub> |  | 3.8<br><sub>1,3,9,7,6</sub> |  | 1.0<br><sub>0,1,3,1,3</sub> |  | 0.6 | 0.2 | 1.2 | 15.6 |
| Taylor Hendricks | 98% | 17.3<br><sub>18,28,21,14,12</sub> | 7.4<br><sub>8,10,6,6,2</sub> |  | 3.2<br><sub>5,7,2,2,2</sub> |  | 0.8<br><sub>0,2,0,0,0</sub> |  | 0.8<br><sub>1,0,0,1,0</sub> |  | 0.7 | 0.4 | 0.8 | 11.4 |
| Scotty Pippen Jr. | 98% | 15.4<br><sub>-,19,14,10,12</sub> | 7.8<br><sub>-,11,6,6,3</sub> |  | 2.0<br><sub>-,1,3,0,4</sub> |  | 2.5<br><sub>-,1,3,1,2</sub> |  | 0.8<br><sub>-,2,0,2,1</sub> |  | 0.9 | 0.2 | 1.3 | 12.3 |
| Jahmai Mashack | 91% | 13.8<br><sub>23,11,11,11,12</sub> | 3.3<br><sub>0,0,0,1,4</sub> |  | 1.7<br><sub>4,2,2,2,2</sub> |  | 1.4<br><sub>0,2,1,0,1</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.3 | 0.8 | 6.5 |
| Olivier-Maxence Prosper | 58% | 9.8<br><sub>6,12,4,-,-</sub> | 4.6<br><sub>0,8,3,-,-</sub> |  | 1.8<br><sub>2,1,0,-,-</sub> |  | 0.5<br><sub>0,0,0,-,-</sub> |  | 0.3<br><sub>0,1,0,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 6.8 |

</details>


### PHX @ MIL
Out: Nate Ament (MIL), Tyler Herro (MIL), Jaime Jaquez Jr. (MIL), Kam Jones (MIL), Caris LeVert (MIL), Cormac Ryan (MIL), Myles Turner (MIL), Collin Gillespie (PHX), Luke Kennard (PHX), Drew Timme (PHX), Mark Williams (PHX)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Green PTS over 9.5 (10+) | PHX @ MIL | draftkings | 2.89 | 2.45 | 2.31 | 43.2% | 40.2% | 40.9% | +18.1% | +24.9% | 2.0% |
| Ousmane Dieng PTS over 9.5 (10+) | PHX @ MIL | pointsbetau | 2.00 | 1.97 | 1.88 | 53.1% | 50.0% | 50.7% | +1.5% | +6.2% | 0.4% |
| Jordan Goodwin PTS under 9.5 | PHX @ MIL | tab | 1.90 | 1.89 | 1.78 | 56.0% | 51.9% | 52.9% | +0.5% | +6.5% | 0.1% |
| Devin Booker AST over 5.5 (6+) | PHX @ MIL | draftkings | 2.12 | 2.11 | 1.76 | 56.8% | 44.4% | 47.3% | +0.3% | +20.4% | 0.1% |
| Ryan Rollins PTS under 16.5 | PHX @ MIL | pointsbetau | 1.95 | 1.95 | 1.89 | 52.8% | 50.9% | 51.4% | +0.3% | +3.1% | 0.1% |
| Miles Bridges PTS over 13.5 (14+) | PHX @ MIL | pointsbetau | 1.83 | 1.83 | 1.59 | 62.8% | 52.2% | 54.7% | +0.3% | +15.2% | 0.1% |
| Miles Bridges PRA over 23.5 (24+) | PHX @ MIL | draftkings | 1.93 | 1.93 | 1.59 | 63.0% | 48.5% | 51.9% | +0.0% | +21.3% | 0.0% |

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 37.1<br><sub>35,39,36,33,36</sub> | 29.4<br><sub>31,19,22,33,40</sub> | 26.5 · 26.5<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>0,3,0,1,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 6.2<br><sub>5,7,3,2,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>1,1,1,4,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.3 | 2.8 | 39.1 |
| Dillon Brooks | 99% | 33.1<br><sub>36,36,31,31,33</sub> | 22.0<br><sub>32,33,28,16,28</sub> | 20.5 · 20.5<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>2,3,4,2,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>0,2,1,4,1</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 2.6<br><sub>3,5,3,1,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.8 | 0.2 | 1.7 | 28.8 |
| Miles Bridges | 99% | 31.7<br><sub>27,25,29,33,25</sub> | 16.6<br><sub>13,11,26,19,12</sub> | 14.5 · 14.5<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>8,3,6,8,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>2,2,2,2,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>3,1,2,2,3</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.5 | 1.2 | 27.2 |
| Dejounte Murray | 98% | 27.2<br><sub>-,18,20,18,25</sub> | 13.9<br><sub>-,12,8,11,7</sub> | 13.5 · 12.5<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>-,2,6,2,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>-,2,4,1,1</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>-,1,0,1,1</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 1.3 | 0.3 | 2.0 | 23.5 |
| Jordan Goodwin | 99% | 26.9<br><sub>16,24,22,17,30</sub> | 9.5<br><sub>0,14,10,0,6</sub> | 8.5 · 9.5<br><sub>o 52% · u 48%</sub> | 5.7<br><sub>4,8,2,3,8</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>1,0,2,3,7</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.6<br><sub>0,2,2,0,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.5 | 0.3 | 0.9 | 18.8 |
| Oso Ighodaro | 99% | 25.2<br><sub>19,19,14,21,25</sub> | 6.9<br><sub>4,3,2,4,4</sub> | 5.5 · 5.5<br><sub>o 52% · u 48%</sub> | 5.7<br><sub>3,4,2,7,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>3,2,1,2,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.2 | 15.9 |
| Khaman Maluach | 99% | 23.2<br><sub>25,28,19,24,21</sub> | 8.7<br><sub>10,4,0,12,15</sub> | 8.5 · 9.5<br><sub>o 50% · u 50%</sub> | 7.8<br><sub>7,9,5,10,7</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 0.9<br><sub>3,0,0,3,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.1 | 1.1 | 17.4 |
| Ryan Dunn | 99% | 19.0<br><sub>19,20,19,24,16</sub> | 5.0<br><sub>2,5,0,4,2</sub> |  | 4.5<br><sub>2,6,2,3,4</sub> |  | 1.4<br><sub>1,1,2,0,2</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.8 | 0.5 | 0.5 | 10.8 |
| Jamaree Bouyea | 72% | 15.7<br><sub>12,1,3,3,23</sub> | 5.3<br><sub>0,0,7,0,6</sub> |  | 2.1<br><sub>1,0,0,1,5</sub> |  | 2.6<br><sub>1,0,1,2,4</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.3 | 0.7 | 10.1 |
| Rasheer Fleming | 72% | 9.0<br><sub>2,1,3,3,2</sub> | 3.2<br><sub>2,0,2,0,0</sub> |  | 1.6<br><sub>0,0,0,0,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.3 | 0.3 | 5.2 |
| Pat Spencer | 67% | 8.9<br><sub>-,1,3,-,2</sub> | 3.0<br><sub>-,0,0,-,0</sub> |  | 1.2<br><sub>-,0,0,-,1</sub> |  | 1.5<br><sub>-,0,1,-,0</sub> |  | 0.2<br><sub>-,0,0,-,0</sub> |  | 0.4 | 0.1 | 0.5 | 5.7 |
| Duop Reath | 63% | 7.9<br><sub>2,-,-,-,2</sub> | 3.1<br><sub>2,-,-,-,0</sub> |  | 1.8<br><sub>3,-,-,-,0</sub> |  | 0.4<br><sub>0,-,-,-,0</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 5.3 |

</details>

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Pete Nance | 98% | 29.7<br><sub>13,22,29,26,30</sub> | 9.0<br><sub>5,10,12,3,7</sub> |  | 4.3<br><sub>2,3,3,1,5</sub> |  | 2.2<br><sub>0,1,3,2,0</sub> |  | 1.3<br><sub>1,2,4,1,2</sub> |  | 0.7 | 0.5 | 1.1 | 15.5 |
| Kel'el Ware | 99% | 29.6<br><sub>32,28,27,32,28</sub> | 15.2<br><sub>8,9,13,12,7</sub> | 14.5 · 14.5<br><sub>o 50% · u 50%</sub> | 10.3<br><sub>9,10,9,8,9</sub> | 9.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>1,1,0,3,3</sub> |  | 1.3<br><sub>0,3,1,2,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.9 | 1.2 | 2.0 | 27.6 |
| Ryan Rollins | 99% | 28.8<br><sub>29,17,20,32,23</sub> | 17.1<br><sub>12,4,5,24,16</sub> | 16.5 · 16.5<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>5,1,2,3,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.1<br><sub>5,2,2,4,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.2 | 0.3 | 2.9 | 26.5 |
| Kyle Kuzma | 99% | 28.5<br><sub>16,26,-,-,-</sub> | 15.8<br><sub>4,10,-,-,-</sub> | 14.5 · 14.5<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>0,2,-,-,-</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>0,2,-,-,-</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>0,1,-,-,-</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.5 | 2.3 | 23.5 |
| Brayden Burries | 99% | 28.0<br><sub>22,26,25,25,27</sub> | 16.1<br><sub>7,13,14,21,18</sub> | 16.5 · 15.5<br><sub>o 47% · u 53%</sub> | 5.9<br><sub>3,8,1,6,3</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 3.9<br><sub>5,2,4,4,6</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>1,1,2,3,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.2 | 1.9 | 25.9 |
| Ousmane Dieng | 88% | 25.9<br><sub>26,11,17,16,27</sub> | 10.7<br><sub>9,4,2,4,12</sub> | 10.5 · 9.5<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>6,1,1,2,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>6,1,5,4,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>1,1,0,0,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.4 | 1.8 | 18.9 |
| AJ Green | 93% | 23.8<br><sub>17,15,15,22,16</sub> | 9.3<br><sub>13,5,6,10,8</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>2,1,1,2,5</sub> |  | 1.7<br><sub>1,1,2,1,1</sub> |  | 2.0<br><sub>4,1,2,2,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.4 | 0.1 | 0.9 | 13.5 |
| Kasparas Jakucionis | 72% | 20.3<br><sub>4,-,-,-,-</sub> | 9.5<br><sub>9,-,-,-,-</sub> |  | 2.8<br><sub>1,-,-,-,-</sub> |  | 3.5<br><sub>0,-,-,-,-</sub> |  | 1.2<br><sub>1,-,-,-,-</sub> |  | 0.8 | 0.2 | 1.5 | 15.8 |
| Gary Trent Jr. | 52% | 19.7<br><sub>-,-,-,-,12</sub> | 9.0<br><sub>-,-,-,-,12</sub> |  | 1.5<br><sub>-,-,-,-,0</sub> |  | 1.0<br><sub>-,-,-,-,2</sub> |  | 1.5<br><sub>-,-,-,-,3</sub> |  | 0.7 | 0.1 | 0.7 | 11.6 |
| Jericho Sims | 63% | 18.8<br><sub>7,-,12,3,21</sub> | 4.1<br><sub>1,-,2,0,4</sub> |  | 5.2<br><sub>1,-,6,0,7</sub> |  | 1.6<br><sub>0,-,1,0,3</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.3 | 1.0 | 10.8 |

</details>


### LAL @ MIN
Out: Joan Beringer (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN), Terrence Shannon Jr. (MIN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Quentin Grimes PTS over 11.5 (12+) | LAL @ MIN | draftkings | 2.53 | 2.35 | 2.51 | 39.9% | 43.5% | 42.6% | +7.8% | +0.9% | 1.3% |
| LaMelo Ball PTS under 21.5 | LAL @ MIN | betright | 1.90 | 1.85 | 1.67 | 59.8% | 52.1% | 53.9% | +2.5% | +13.7% | 0.7% |
| Austin Reaves PTS under 23.5 | LAL @ MIN | tab | 1.95 | 1.92 | 1.72 | 58.1% | 50.1% | 52.0% | +1.5% | +13.5% | 0.4% |
| Rudy Gobert PTS over 8.5 (9+) | LAL @ MIN | pointsbetau | 1.90 | 1.89 | 1.71 | 58.4% | 51.2% | 52.9% | +0.6% | +10.9% | 0.2% |
| Austin Reaves PTS under 24.5 | LAL @ MIN | pointsbetau | 1.90 | 1.89 | 1.61 | 62.3% | 50.0% | 52.9% | +0.6% | +18.4% | 0.2% |
| Walker Kessler PTS under 10.5 | LAL @ MIN | tab | 1.95 | 1.94 | 1.76 | 56.9% | 49.8% | 51.5% | +0.5% | +11.2% | 0.1% |
| Luka Doncic STL over 1.5 (2+) | LAL @ MIN | draftkings | 2.37 | 2.37 | 1.96 | 50.9% | 39.6% | 42.3% | +0.2% | +20.7% | 0.0% |

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic | 99% | 36.5<br><sub>38,37,-,-,35</sub> | 33.7<br><sub>45,27,-,-,42</sub> | 32.5 · 32.5<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>12,10,-,-,4</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>11,8,-,-,4</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 4.2<br><sub>7,3,-,-,8</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.8 | 0.5 | 4.4 | 47.4 |
| Austin Reaves | 99% | 36.3<br><sub>38,39,35,36,39</sub> | 22.9<br><sub>19,26,34,31,35</sub> | 22.5 · 22.5<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>4,5,3,3,10</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>4,6,7,10,4</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 2.2<br><sub>2,2,0,1,5</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.5 | 3.1 | 31.9 |
| Walker Kessler | 99% | 31.3<br><sub>32,33,35,34,34</sub> | 10.3<br><sub>11,6,12,10,7</sub> | 10.5 · 10.5<br><sub>o 48% · u 52%</sub> | 10.7<br><sub>10,11,12,10,12</sub> | 10.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>0,6,4,2,4</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.9 | 2.3 | 1.6 | 23.1 |
| Quentin Grimes | 99% | 28.4<br><sub>32,21,39,40,32</sub> | 10.9<br><sub>14,14,24,19,14</sub> | 9.5 · 9.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>2,1,2,8,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>4,2,3,5,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>2,2,2,5,3</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.8 | 0.4 | 1.6 | 16.5 |
| Jake LaRavia | 99% | 24.1<br><sub>19,21,24,29,28</sub> | 6.2<br><sub>2,11,2,15,6</sub> | 6.5 · 5.5<br><sub>o 45% · u 55%</sub> | 4.1<br><sub>4,2,4,8,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>2,1,3,3,4</sub> |  | 0.6<br><sub>0,2,0,2,0</sub> |  | 1.1 | 0.5 | 1.0 | 11.9 |
| Matisse Thybulle | 99% | 21.4<br><sub>11,25,26,27,25</sub> | 5.5<br><sub>2,3,10,9,0</sub> | 5.5 · 5.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>1,3,5,2,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.9<br><sub>0,2,3,0,2</sub> |  | 0.8<br><sub>0,1,1,1,0</sub> | 1.5<br><sub>o 30% · u 70%</sub> | 1.9 | 0.6 | 0.8 | 8.9 |
| Sandro Mamukelashvili | 99% | 16.9<br><sub>17,14,17,22,17</sub> | 6.3<br><sub>7,6,10,9,4</sub> |  | 3.3<br><sub>2,6,1,3,0</sub> |  | 1.0<br><sub>1,0,0,1,3</sub> |  | 0.7<br><sub>1,1,2,0,0</sub> |  | 0.6 | 0.4 | 0.7 | 10.7 |
| Ziaire Williams | 99% | 15.3<br><sub>25,26,21,17,13</sub> | 5.3<br><sub>20,17,5,4,3</sub> |  | 1.9<br><sub>4,3,2,3,3</sub> |  | 0.8<br><sub>1,2,0,3,0</sub> |  | 0.6<br><sub>5,5,1,0,1</sub> |  | 0.7 | 0.2 | 0.6 | 8.0 |
| Collin Sexton | 99% | 13.6<br><sub>12,11,20,18,11</sub> | 7.6<br><sub>9,7,16,9,6</sub> |  | 1.5<br><sub>3,1,3,1,1</sub> |  | 1.4<br><sub>2,0,2,4,1</sub> |  | 0.7<br><sub>0,1,1,3,0</sub> |  | 0.5 | 0.1 | 1.1 | 10.5 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Arthur Kaluma | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 6.0 |
| Carson Cooper | 38% | 7.1<br><sub>-,-,13,-,-</sub> | 2.2<br><sub>-,-,4,-,-</sub> |  | 2.1<br><sub>-,-,4,-,-</sub> |  | 0.9<br><sub>-,-,4,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.1 | 0.2 | 0.4 | 5.2 |
| Adou Thiero | 72% | 6.9<br><sub>6,4,9,11,8</sub> | 2.0<br><sub>0,0,2,3,4</sub> |  | 1.5<br><sub>0,1,2,1,1</sub> |  | 0.4<br><sub>0,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 3.9 |
| Jarred Vanderbilt | 64% | 6.6<br><sub>9,9,-,4,-</sub> | 1.4<br><sub>0,0,-,2,-</sub> |  | 1.8<br><sub>3,0,-,3,-</sub> |  | 0.4<br><sub>0,1,-,0,-</sub> |  | 0.0<br><sub>0,0,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.6 |
| Kevon Looney | 16% | 6.5<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 3.9 |
| Cameron Carr | 38% | 6.0<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.7 |
| Jaden Hardy | 16% | 6.0<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.2 |
| Chris Manon | 52% | 5.3<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 2.8 |

</details>

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 99% | 36.3<br><sub>34,35,36,36,42</sub> | 19.5<br><sub>10,21,23,18,28</sub> | 18.5 · 18.5<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>2,5,2,4,10</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>3,2,8,2,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.2<br><sub>2,1,4,2,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.4 | 2.2 | 28.2 |
| Jaden McDaniels | 91% | 35.7<br><sub>-,39,30,39,39</sub> | 17.4<br><sub>-,7,11,21,15</sub> | 16.5 · 16.5<br><sub>o 51% · u 49%</sub> | 6.3<br><sub>-,5,4,13,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 3.7<br><sub>-,7,4,7,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>-,0,1,2,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.4 | 0.9 | 2.3 | 27.4 |
| Jonathan Kuminga | 98% | 33.7<br><sub>38,28,35,29,34</sub> | 15.0<br><sub>21,9,25,7,18</sub> | 14.5 · 15.5<br><sub>o 48% · u 52%</sub> | 5.6<br><sub>5,4,6,3,5</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>3,2,2,1,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>1,1,5,1,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.6 | 2.1 | 23.1 |
| LaMelo Ball | 99% | 32.9<br><sub>-,-,-,30,39</sub> | 20.5<br><sub>-,-,-,29,22</sub> | 20.5 · 21.5<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>-,-,-,4,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 7.3<br><sub>-,-,-,7,17</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 3.6<br><sub>-,-,-,7,5</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.5 | 0.2 | 3.3 | 32.7 |
| Rudy Gobert | 91% | 30.9<br><sub>32,36,35,36,18</sub> | 10.1<br><sub>9,11,12,9,5</sub> | 8.5 · 8.5<br><sub>o 53% · u 47%</sub> | 10.6<br><sub>7,13,9,12,5</sub> | 9.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>2,1,6,2,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.1 | 1.3 | 22.8 |
| Bones Hyland | 76% | 24.4<br><sub>28,25,34,25,-</sub> | 16.0<br><sub>17,21,28,20,-</sub> | 15.5 · 14.5<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>5,3,5,8,-</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 4.1<br><sub>4,1,6,5,-</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.9<br><sub>3,6,7,4,-</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.3 | 1.9 | 23.0 |
| Trey Lyles | 99% | 24.4<br><sub>36,23,29,18,26</sub> | 8.8<br><sub>17,10,2,11,21</sub> | 8.5 · 7.5<br><sub>o 53% · u 47%</sub> | 5.5<br><sub>10,7,6,4,7</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.2<br><sub>0,1,0,0,2</sub> |  | 1.3<br><sub>3,2,0,2,4</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.4 | 0.9 | 15.5 |
| Zyon Pullin | 91% | 16.2<br><sub>9,17,25,15,18</sub> | 6.4<br><sub>3,12,25,4,2</sub> |  | 1.8<br><sub>1,3,1,1,2</sub> |  | 2.1<br><sub>0,1,4,3,2</sub> |  | 0.2<br><sub>0,0,1,0,0</sub> |  | 0.6 | 0.2 | 0.8 | 10.3 |
| Jaylen Clark | 80% | 15.5<br><sub>-,-,-,-,17</sub> | 5.0<br><sub>-,-,-,-,5</sub> |  | 1.9<br><sub>-,-,-,-,0</sub> |  | 1.0<br><sub>-,-,-,-,3</sub> |  | 0.5<br><sub>-,-,-,-,1</sub> |  | 0.9 | 0.2 | 0.5 | 8.0 |
| Johni Broome | 64% | 7.6<br><sub>-,12,13,4,5</sub> | 2.7<br><sub>-,2,5,0,2</sub> |  | 2.1<br><sub>-,5,3,0,3</sub> |  | 0.4<br><sub>-,0,0,0,0</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.4 | 5.2 |
| Cody Williams | 52% | 6.5<br><sub>10,-,2,-,-</sub> | 0.6<br><sub>2,-,0,-,-</sub> |  | 0.8<br><sub>0,-,0,-,-</sub> |  | 0.3<br><sub>1,-,0,-,-</sub> |  | 0.0<br><sub>0,-,0,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 1.7 |
| Rocco Zikarsky | 35% | 6.1<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.5 | 0.3 | 4.2 |

</details>


### SAC @ NOP
Out: Bennedict Mathurin (NOP), Karlo Matkovic (NOP), Bryce McGowens (NOP), Jaron Pierre Jr. (NOP), Jonathan Mogbo (SAC), Keegan Murray (SAC), Ben Simmons (SAC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Saddiq Bey PTS over 11.5 (12+) | SAC @ NOP | pointsbetau | 2.00 | 1.93 | 1.68 | 59.6% | 49.6% | 51.9% | +3.9% | +19.1% | 1.0% |
| Saddiq Bey PTS over 10.5 (11+) | SAC @ NOP | neds | 1.85 | 1.80 | 1.51 | 66.3% | 52.1% | 55.5% | +2.5% | +22.6% | 0.8% |
| Zach LaVine PTS over 17.5 (18+) | SAC @ NOP | pointsbetau | 2.00 | 1.98 | 1.89 | 52.9% | 49.6% | 50.4% | +0.8% | +5.9% | 0.2% |
| Jeremiah Fears PTS over 14.5 (15+) | SAC @ NOP | draftkings | 1.98 | 1.97 | 1.80 | 55.5% | 49.3% | 50.7% | +0.5% | +9.8% | 0.1% |
| Derik Queen PTS under 11.5 | SAC @ NOP | sportsbet | 1.96 | 1.96 | 1.75 | 57.3% | 49.3% | 51.1% | +0.3% | +12.3% | 0.1% |
| Zion Williamson PTS under 23.5 | SAC @ NOP | pointsbetau | 2.00 | 1.99 | 1.93 | 51.9% | 49.6% | 50.1% | +0.3% | +3.8% | 0.1% |
| Maxime Raynaud PTS over 8.5 (9+) | SAC @ NOP | sportsbet | 1.88 | 1.87 | 1.64 | 61.1% | 51.0% | 53.4% | +0.2% | +14.6% | 0.1% |

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 37.4<br><sub>34,37,41,38,34</sub> | 26.3<br><sub>23,22,29,36,10</sub> | 25.5 · 25.5<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>3,3,8,5,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>4,5,7,5,7</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 3.1<br><sub>4,2,4,7,0</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.4 | 3.5 | 36.9 |
| De'Andre Hunter | 97% | 34.8<br><sub>35,37,37,34,33</sub> | 15.5<br><sub>9,26,25,14,14</sub> | 14.5 · 14.5<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>2,10,4,2,7</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>2,4,1,1,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.1<br><sub>1,3,3,3,4</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.8 | 0.3 | 1.8 | 22.9 |
| Zach LaVine | 91% | 32.5<br><sub>-,-,-,32,29</sub> | 19.0<br><sub>-,-,-,20,14</sub> | 17.5 · 17.5<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>-,-,-,8,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>-,-,-,3,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>-,-,-,3,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.4 | 2.1 | 25.4 |
| Domantas Sabonis | 99% | 28.0<br><sub>33,30,29,19,21</sub> | 13.3<br><sub>21,8,5,6,12</sub> | 12.5 · 12.5<br><sub>o 51% · u 49%</sub> | 11.9<br><sub>11,13,13,7,10</sub> | 11.5<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>6,4,1,1,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.4 | 2.3 | 29.3 |
| Maxime Raynaud | 98% | 22.1<br><sub>11,15,19,24,23</sub> | 10.8<br><sub>6,4,11,16,10</sub> | 8.5 · 8.5<br><sub>o 53% · u 47%</sub> | 6.2<br><sub>2,2,3,6,9</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>2,5,2,5,0</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.3<br><sub>0,0,0,2,0</sub> |  | 0.5 | 0.5 | 1.2 | 18.6 |
| Precious Achiuwa | 99% | 21.6<br><sub>7,30,20,25,17</sub> | 9.3<br><sub>2,9,9,8,12</sub> | 8.5 · 8.5<br><sub>o 52% · u 48%</sub> | 6.0<br><sub>2,5,7,6,8</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.3<br><sub>0,2,1,0,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.8 | 1.0 | 16.6 |
| Emanuel Sharp | 99% | 16.5<br><sub>29,9,11,19,19</sub> | 5.3<br><sub>17,0,9,2,7</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>4,1,1,1,1</sub> |  | 0.9<br><sub>1,0,0,1,1</sub> |  | 0.7<br><sub>3,0,1,0,1</sub> |  | 0.7 | 0.3 | 0.7 | 7.6 |
| Malik Monk | 71% | 16.1<br><sub>-,-,12,8,19</sub> | 8.3<br><sub>-,-,4,0,12</sub> |  | 1.5<br><sub>-,-,1,0,2</sub> |  | 2.7<br><sub>-,-,1,0,2</sub> |  | 1.1<br><sub>-,-,0,0,1</sub> |  | 0.5 | 0.3 | 1.2 | 12.5 |
| Gabe Vincent | 91% | 15.0<br><sub>14,15,17,15,16</sub> | 5.4<br><sub>6,9,0,0,8</sub> |  | 1.2<br><sub>0,0,0,4,0</sub> |  | 1.4<br><sub>1,5,3,1,2</sub> |  | 0.7<br><sub>2,1,0,0,1</sub> |  | 0.5 | 0.2 | 0.7 | 8.1 |
| Leaky Black | 98% | 13.4<br><sub>22,16,15,19,3</sub> | 2.8<br><sub>9,4,2,1,0</sub> |  | 2.4<br><sub>4,1,2,4,1</sub> |  | 1.0<br><sub>2,0,0,4,1</sub> |  | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.7 | 0.5 | 0.4 | 6.2 |
| Daeqwon Plowden | 67% | 11.0<br><sub>19,13,-,2,7</sub> | 3.9<br><sub>2,3,-,5,3</sub> |  | 1.2<br><sub>3,1,-,1,0</sub> |  | 0.6<br><sub>1,0,-,0,1</sub> |  | 0.5<br><sub>0,1,-,0,1</sub> |  | 0.4 | 0.1 | 0.4 | 5.7 |
| Dylan Cardwell | 88% | 10.2<br><sub>6,3,-,5,4</sub> | 2.6<br><sub>0,0,-,2,0</sub> |  | 3.7<br><sub>1,1,-,0,1</sub> |  | 0.6<br><sub>0,0,-,0,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.3 | 0.8 | 0.5 | 7.0 |

</details>

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Michael Porter Jr. | 98% | 35.0<br><sub>-,42,34,33,31</sub> | 20.0<br><sub>-,21,28,13,15</sub> | 19.5 · 19.5<br><sub>o 49% · u 51%</sub> | 6.5<br><sub>-,13,7,2,5</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>-,2,1,1,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 3.1<br><sub>-,3,3,3,3</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.5 | 1.8 | 28.7 |
| Zion Williamson | 96% | 34.8<br><sub>32,39,35,34,36</sub> | 24.3<br><sub>29,31,23,24,28</sub> | 23.5 · 23.5<br><sub>o 50% · u 50%</sub> | 6.1<br><sub>9,5,3,5,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 3.8<br><sub>3,6,3,3,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 0.5<br><sub>2,1,0,2,0</sub> |  | 1.4 | 1.1 | 2.5 | 34.3 |
| Jeremiah Fears | 99% | 30.5<br><sub>25,24,23,30,29</sub> | 16.4<br><sub>14,4,12,14,12</sub> | 14.5 · 14.5<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>4,2,5,1,5</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.3<br><sub>3,2,4,5,5</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>2,0,2,2,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.6 | 2.4 | 26.0 |
| Jalen Green | 99% | 29.3<br><sub>28,31,26,30,29</sub> | 15.7<br><sub>19,12,4,21,18</sub> | 15.5 · 15.5<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>2,4,3,6,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>1,4,2,4,6</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>3,2,0,0,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.4 | 1.9 | 22.9 |
| Saddiq Bey | 99% | 28.0<br><sub>27,32,16,23,24</sub> | 13.8<br><sub>7,11,7,5,15</sub> | 11.5 · 10.5<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>3,5,3,3,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>4,2,2,1,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.9<br><sub>2,3,1,1,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.2 | 0.8 | 20.5 |
| Herbert Jones | 99% | 25.4<br><sub>15,29,24,18,29</sub> | 7.2<br><sub>3,3,8,0,9</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>3,3,3,1,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>1,1,1,1,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9<br><sub>1,1,1,0,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.5 | 0.4 | 1.0 | 12.3 |
| Derik Queen | 99% | 22.7<br><sub>15,24,28,24,18</sub> | 11.3<br><sub>7,14,14,14,6</sub> | 11.5 · 11.5<br><sub>o 49% · u 51%</sub> | 7.0<br><sub>4,5,10,7,5</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>2,1,5,3,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.4<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.3 | 2.0 | 20.8 |
| Yves Missi | 99% | 19.6<br><sub>13,20,19,17,20</sub> | 5.9<br><sub>2,7,8,6,4</sub> | 5.5 · 5.5<br><sub>o 50% · u 50%</sub> | 6.8<br><sub>5,5,10,8,1</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>0,0,2,1,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.4 | 0.7 | 13.8 |
| Trendon Watford | 96% | 15.8<br><sub>18,14,11,16,15</sub> | 5.2<br><sub>3,4,5,4,6</sub> |  | 3.1<br><sub>5,0,3,4,3</sub> |  | 1.5<br><sub>2,0,1,2,1</sub> |  | 0.2<br><sub>0,0,1,0,2</sub> |  | 0.6 | 0.4 | 0.8 | 9.8 |
| DeAndre Jordan | 23% | 12.3<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 5.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.6 | 0.6 | 9.3 |
| Terance Mann | 38% | 8.9<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.2 |

</details>


### CHI @ SAS
Out: De'Aaron Fox (SAS), Keldon Johnson (SAS), Tobe Awaka (CHI), Noa Essengue (CHI), Jaylin Sellers (CHI), Dailyn Swain (CHI), Caleb Wilson (CHI)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Josh Giddey PTS over 11.5 (12+) | CHI @ SAS | draftkings | 2.16 | 2.14 | 2.20 | 45.5% | 47.0% | 46.6% | +0.7% | -1.6% | 0.2% |
| Tobias Harris PTS under 10.5 | CHI @ SAS | tab | 1.90 | 1.89 | 1.68 | 59.4% | 51.0% | 53.0% | +0.7% | +12.8% | 0.2% |
| Dylan Harper PRA under 28.5 | CHI @ SAS | draftkings | 1.93 | 1.92 | 1.58 | 63.3% | 48.5% | 52.0% | +0.2% | +21.9% | 0.1% |
| Dylan Harper PA under 23.5 | CHI @ SAS | draftkings | 1.92 | 1.92 | 1.58 | 63.3% | 48.7% | 52.2% | +0.1% | +21.5% | 0.0% |

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Norman Powell | 98% | 29.1<br><sub>-,26,-,34,25</sub> | 19.3<br><sub>-,14,-,34,14</sub> | 19.5 · 19.5<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>-,1,-,3,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>-,2,-,2,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 2.1<br><sub>-,1,-,5,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.2 | 1.9 | 24.7 |
| Matas Buzelis | 99% | 28.3<br><sub>21,26,37,22,28</sub> | 14.5<br><sub>8,10,18,12,19</sub> | 13.5 · 14.5<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>4,2,8,5,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>3,5,2,0,4</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>2,2,3,0,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.6 | 1.0 | 1.7 | 21.6 |
| Josh Giddey | 99% | 28.0<br><sub>-,32,26,30,26</sub> | 11.6<br><sub>-,18,9,14,9</sub> | 10.5 · 10.5<br><sub>o 51% · u 49%</sub> | 7.0<br><sub>-,8,3,8,10</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 7.5<br><sub>-,4,11,7,6</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>-,3,1,2,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.4 | 2.4 | 26.1 |
| Isaac Okoro | 99% | 25.3<br><sub>19,34,28,27,26</sub> | 8.5<br><sub>1,9,18,12,15</sub> | 7.5 · 7.5<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>4,3,7,4,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>2,2,2,2,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9<br><sub>0,1,3,0,2</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.7 | 0.3 | 0.8 | 13.2 |
| Jalen Smith | 99% | 25.0<br><sub>18,24,24,29,24</sub> | 12.1<br><sub>2,14,4,4,12</sub> | 11.5 · 11.5<br><sub>o 49% · u 51%</sub> | 7.7<br><sub>5,9,10,7,8</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>1,1,4,3,4</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>0,3,0,1,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.6 | 0.6 | 1.1 | 21.8 |
| Tre Jones | 99% | 20.4<br><sub>24,20,25,18,17</sub> | 11.5<br><sub>10,17,11,13,13</sub> | 10.5 · 10.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>5,3,0,3,0</sub> |  | 4.4<br><sub>6,1,5,4,11</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 0.4<br><sub>0,1,0,0,0</sub> |  | 0.8 | 0.2 | 1.3 | 18.4 |
| Nic Claxton | 99% | 19.9<br><sub>18,24,24,25,18</sub> | 7.7<br><sub>11,5,15,6,6</sub> | 7.5 · 6.5<br><sub>o 53% · u 47%</sub> | 4.9<br><sub>3,6,5,6,5</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>0,2,0,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.7 | 0.9 | 14.2 |
| Patrick Williams | 98% | 18.2<br><sub>18,18,16,22,21</sub> | 6.4<br><sub>5,0,3,10,11</sub> | 5.5 · 5.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>1,1,0,5,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.2<br><sub>2,3,2,0,0</sub> |  | 0.8<br><sub>1,0,1,2,2</sub> |  | 0.6 | 0.3 | 0.8 | 10.3 |
| Buddy Hield | 98% | 18.0<br><sub>16,22,18,13,16</sub> | 8.2<br><sub>11,10,14,6,16</sub> |  | 2.8<br><sub>1,5,3,2,5</sub> |  | 1.5<br><sub>0,1,1,1,3</sub> |  | 1.4<br><sub>3,1,4,2,4</sub> |  | 0.7 | 0.2 | 0.8 | 12.5 |
| Jordan Hawkins | 91% | 13.4<br><sub>12,-,28,-,-</sub> | 5.5<br><sub>3,-,19,-,-</sub> |  | 1.6<br><sub>1,-,1,-,-</sub> |  | 0.9<br><sub>3,-,0,-,-</sub> |  | 0.7<br><sub>0,-,3,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 8.0 |
| Leonard Miller | 58% | 9.7<br><sub>12,-,-,-,7</sub> | 4.5<br><sub>2,-,-,-,7</sub> |  | 2.5<br><sub>2,-,-,-,3</sub> |  | 0.6<br><sub>1,-,-,-,0</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.4 | 7.6 |
| Zach Collins | 52% | 8.6<br><sub>12,-,-,-,6</sub> | 3.5<br><sub>7,-,-,-,2</sub> |  | 2.3<br><sub>1,-,-,-,5</sub> |  | 0.8<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>1,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.4 | 6.7 |
| Orlando Robinson | 25% | 6.9<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.5 |

</details>

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle | 99% | 31.4<br><sub>32,36,40,36,28</sub> | 18.6<br><sub>20,15,17,23,21</sub> | 16.5 · 17.5<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>4,5,6,6,2</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 7.8<br><sub>4,5,6,14,8</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>2,3,1,3,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.4 | 2.6 | 31.5 |
| Victor Wembanyama | 99% | 31.3<br><sub>35,39,39,31,27</sub> | 31.5<br><sub>35,30,46,39,26</sub> | 30.5 · 30.5<br><sub>o 49% · u 51%</sub> | 12.2<br><sub>14,14,15,12,16</sub> | 12.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>1,1,8,1,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.2<br><sub>4,2,2,2,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2 | 3.2 | 2.3 | 47.0 |
| Devin Vassell | 99% | 30.6<br><sub>35,32,38,36,27</sub> | 12.4<br><sub>16,13,12,16,13</sub> | 12.5 · 12.5<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>3,6,5,2,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>5,3,1,0,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>3,3,2,2,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.5 | 0.5 | 0.9 | 19.5 |
| Dylan Harper | 99% | 28.6<br><sub>8,32,-,-,32</sub> | 16.6<br><sub>5,11,-,-,17</sub> | 18.5 · 19.5<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>1,4,-,-,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 5.0<br><sub>0,7,-,-,7</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.0<br><sub>0,0,-,-,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.0 | 0.2 | 1.9 | 26.3 |
| Julian Champagnie | 99% | 28.2<br><sub>32,30,30,32,31</sub> | 9.9<br><sub>6,5,2,6,6</sub> | 9.5 · 9.5<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>7,5,4,4,7</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>2,3,0,2,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>2,1,0,1,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.5 | 0.7 | 16.7 |
| Carter Bryant | 99% | 22.6<br><sub>17,22,31,26,28</sub> | 6.7<br><sub>0,7,6,5,10</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>2,3,6,3,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>1,0,2,3,0</sub> |  | 1.0<br><sub>0,1,1,1,2</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.6 | 0.6 | 0.8 | 11.9 |
| Tobias Harris | 97% | 20.4<br><sub>-,-,15,22,-</sub> | 10.0<br><sub>-,-,6,11,-</sub> | 10.5 · 10.5<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>-,-,4,6,-</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>-,-,1,2,-</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.8<br><sub>-,-,1,1,-</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.5 | 1.0 | 16.1 |
| Harrison Barnes | 91% | 15.3<br><sub>11,14,19,13,14</sub> | 5.1<br><sub>0,0,4,4,0</sub> |  | 1.8<br><sub>2,2,2,2,0</sub> |  | 1.1<br><sub>3,0,1,1,0</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.4 | 0.1 | 0.4 | 7.9 |
| Jordan McLaughlin | 88% | 15.0<br><sub>11,6,15,15,17</sub> | 4.3<br><sub>8,0,1,5,4</sub> |  | 2.1<br><sub>1,1,2,1,6</sub> |  | 2.4<br><sub>0,0,3,4,2</sub> |  | 0.4<br><sub>2,0,0,1,0</sub> |  | 1.1 | 0.1 | 0.6 | 8.8 |
| Tarris Reed Jr. | 80% | 12.2<br><sub>11,9,3,18,20</sub> | 3.6<br><sub>0,0,0,8,6</sub> |  | 4.6<br><sub>6,2,1,4,8</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 0.9 | 8.6 |
| Luke Kornet | 99% | 12.0<br><sub>-,-,11,-,-</sub> | 3.0<br><sub>-,-,0,-,-</sub> |  | 3.4<br><sub>-,-,0,-,-</sub> |  | 1.1<br><sub>-,-,1,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.5 | 0.3 | 7.4 |
| Ja'Kobi Gillespie | 67% | 11.2<br><sub>-,-,24,11,11</sub> | 4.1<br><sub>-,-,17,0,3</sub> |  | 1.0<br><sub>-,-,1,1,0</sub> |  | 1.2<br><sub>-,-,2,2,0</sub> |  | 0.5<br><sub>-,-,5,0,1</sub> |  | 0.7 | 0.1 | 0.4 | 6.3 |
| David Jones Garcia | 52% | 6.0<br><sub>1,-,-,-,2</sub> | 2.5<br><sub>0,-,-,-,0</sub> |  | 1.2<br><sub>2,-,-,-,1</sub> |  | 0.9<br><sub>0,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.4 | 4.7 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-18/`._
