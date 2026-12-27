# NBA model · Sun 27 Dec 2026 (US date)

Updated **Mon 28 Dec, 01:34 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-27/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| OKC @ HOU | player minutes | Nique Clifford projected 29 min; most in his last 10 games is 24 | minutes 29 vs 15 this season; new team (was SAC last season); teammates out: Caruso, Gilgeous-Alexander, Hartenstein, Holmgren (~208 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ryan Rollins AST over 9.5 (10+) | MIL @ ORL | draftkings | 19.00 | 15.62 | 8.73 | 11.5% | 4.9% | 6.4% | +21.5% | +117.7% | 0.3% |
| Kevin Durant PRA over 44.5 (45+) | OKC @ HOU | draftkings | 15.00 | 12.90 | 7.73 | 12.9% | 6.2% | 7.8% | +16.2% | +94.0% | 0.3% |
| Kevin Durant PA over 39.5 (40+) | OKC @ HOU | draftkings | 17.40 | 15.11 | 9.17 | 10.9% | 5.4% | 6.6% | +15.2% | +89.7% | 0.2% |
| OKC to win | OKC @ HOU | betfair_ex_au | 9.55 | 8.34 | 3.84 | 26.1% | 12.0% | 12.0% | +14.5% | +148.8% | 0.4% |
| Ryan Rollins AST over 7.5 (8+) | MIL @ ORL | draftkings | 6.81 | 5.95 | 3.66 | 27.3% | 13.7% | 16.8% | +14.4% | +86.2% | 0.6% |
| Kevin Durant AST over 7.5 (8+) | OKC @ HOU | draftkings | 17.40 | 15.36 | 9.59 | 10.4% | 5.4% | 6.5% | +13.3% | +81.4% | 0.2% |
| Jarrett Allen REB over 13.5 (14+) | WAS @ CLE | draftkings | 11.00 | 9.80 | 6.24 | 16.0% | 8.5% | 10.2% | +12.2% | +76.2% | 0.3% |
| Jarrett Allen REB over 15.5 (16+) | WAS @ CLE | draftkings | 22.00 | 19.76 | 12.77 | 7.8% | 4.2% | 5.1% | +11.3% | +72.3% | 0.1% |
| Stephen Curry PRA over 54.5 (55+) | MIN @ GSW | draftkings | 17.40 | 15.72 | 10.25 | 9.8% | 5.4% | 6.4% | +10.7% | +69.8% | 0.2% |
| Ryan Rollins PA over 34.5 (35+) | MIL @ ORL | draftkings | 14.00 | 12.72 | 8.41 | 11.9% | 6.7% | 7.9% | +10.0% | +66.6% | 0.2% |
| De'Andre Hunter AST over 3.5 (4+) | UTA @ SAC | draftkings | 7.90 | 7.20 | 4.78 | 20.9% | 11.8% | 13.9% | +9.7% | +65.4% | 0.4% |
| Donovan Mitchell PTS over 44.5 (45+) | WAS @ CLE | draftkings | 28.00 | 25.58 | 16.98 | 5.9% | 3.3% | 3.9% | +9.6% | +64.9% | 0.1% |
| Donovan Mitchell PRA over 54.5 (55+) | WAS @ CLE | draftkings | 21.00 | 19.23 | 12.85 | 7.8% | 4.5% | 5.2% | +9.3% | +63.4% | 0.1% |
| Kevin Durant PRA over 39.5 (40+) | OKC @ HOU | draftkings | 6.96 | 6.39 | 4.29 | 23.3% | 13.4% | 15.7% | +9.0% | +62.3% | 0.4% |
| Giannis Antetokounmpo PTS over 44.5 (45+) | CHA @ MIA | draftkings | 25.00 | 22.99 | 15.51 | 6.5% | 3.7% | 4.3% | +8.8% | +61.2% | 0.1% |
| Amen Thompson PTS over 29.5 (30+) | OKC @ HOU | draftkings | 25.00 | 23.04 | 15.65 | 6.4% | 3.7% | 4.3% | +8.4% | +59.7% | 0.1% |
| James Harden AST over 11.5 (12+) | WAS @ CLE | draftkings | 13.40 | 12.36 | 8.40 | 11.9% | 7.0% | 8.1% | +8.4% | +59.5% | 0.2% |
| Amen Thompson PTS over 24.5 (25+) | OKC @ HOU | draftkings | 10.30 | 9.53 | 6.52 | 15.3% | 9.1% | 10.5% | +8.0% | +57.9% | 0.2% |
| Jarrett Allen PA over 24.5 (25+) | WAS @ CLE | draftkings | 12.20 | 11.33 | 7.78 | 12.9% | 7.7% | 8.8% | +7.8% | +56.8% | 0.2% |
| Kevin Durant AST over 5.5 (6+) | OKC @ HOU | draftkings | 5.15 | 4.81 | 3.34 | 29.9% | 18.1% | 20.8% | +7.2% | +54.2% | 0.4% |
| Kevin Durant PA over 34.5 (35+) | OKC @ HOU | draftkings | 7.30 | 6.83 | 4.78 | 20.9% | 12.8% | 14.6% | +6.8% | +52.7% | 0.3% |
| Jarrett Allen REB over 11.5 (12+) | WAS @ CLE | draftkings | 5.16 | 4.84 | 3.40 | 29.4% | 18.1% | 20.7% | +6.7% | +51.8% | 0.4% |
| Stephen Curry PRA over 49.5 (50+) | MIN @ GSW | draftkings | 9.50 | 8.91 | 6.27 | 16.0% | 9.8% | 11.2% | +6.6% | +51.6% | 0.2% |
| Amen Thompson PRA over 39.5 (40+) | OKC @ HOU | draftkings | 14.80 | 13.93 | 9.85 | 10.2% | 6.3% | 7.2% | +6.3% | +50.3% | 0.1% |
| LaMelo Ball AST over 11.5 (12+) | MIN @ GSW | draftkings | 8.80 | 8.31 | 5.93 | 16.9% | 10.6% | 12.0% | +5.9% | +48.4% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| De'Andre Hunter AST over 2.5 (3+) | UTA @ SAC | draftkings | 3.65 | 3.45 | 2.47 | 40.5% | 25.6% | 29.0% | +5.7% | +47.8% | 0.5% |

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Luke Kornet RA under 7.5 | ATL @ SAS | draftkings | 2.02 | Victor Wembanyama | 73.0% | 81.1% | +6.9% |
| Keaton Wagler 3PM under 1.5 | PHI @ LAC | draftkings | 2.16 | Darius Garland | 63.6% | 72.1% | +6.3% |
| Keaton Wagler PR under 18.5 | PHI @ LAC | draftkings | 1.97 | Darius Garland | 66.8% | 79.9% | +6.2% |
| Keaton Wagler PRA under 22.5 | PHI @ LAC | draftkings | 1.85 | Darius Garland | 70.6% | 84.6% | +5.9% |
| Keaton Wagler PTS under 14.5 | PHI @ LAC | draftkings | 1.92 | Darius Garland | 68.3% | 80.6% | +5.5% |
| Dennis Schroder PRA under 20.5 | CHA @ MIA | draftkings | 1.96 | Coby White | 47.8% | 63.5% | +5.5% |
| Quentin Grimes PTS under 18.5 | MEM @ LAL | draftkings | 1.89 | Luka Doncic | 71.4% | 90.8% | +5.1% |
| Quentin Grimes PRA under 25.5 | MEM @ LAL | draftkings | 1.94 | Luka Doncic | 68.8% | 90.1% | +5.1% |
| Keaton Wagler PA under 18.5 | PHI @ LAC | draftkings | 1.78 | Darius Garland | 71.9% | 85.4% | +5.0% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Mikel Brown Jr. 3PM under 2.5 | BKN @ NYK | draftkings | 2.27 | 2.13 | 1.50 | 66.7% | 41.2% | 46.9% | +6.6% | +51.4% | 1.3% |
| Mikel Brown Jr. PRA under 24.5 | BKN @ NYK | draftkings | 1.93 | 1.82 | 1.31 | 76.3% | 48.5% | 54.8% | +5.6% | +47.0% | 1.5% |
| Mikel Brown Jr. PA under 21.5 | BKN @ NYK | draftkings | 1.95 | 1.85 | 1.33 | 75.2% | 47.9% | 54.1% | +5.5% | +46.9% | 1.5% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| OKC @ HOU | Mon 28 Dec 07:30 | 107.9–116.9 | OKC 26% | 3.84 / 1.35 | HOU -8.5 | 224.5 | HOU -16.5 covers 30%; o219.5 60% |
| WAS @ CLE | Mon 28 Dec 10:00 | 107.6–121.3 | WAS 16% | 6.17 / 1.19 | CLE -13.5 | 228.5 | CLE -11.5 covers 56%; o228.5 51% |
| CHA @ MIA | Mon 28 Dec 10:00 | 108.7–116.4 | CHA 29% | 3.44 / 1.41 | MIA -7.5 | 225.5 | MIA -9.5 covers 45%; o218.5 64% |
| BKN @ NYK | Mon 28 Dec 10:00 | 106.6–113.1 | BKN 32% | 3.14 / 1.47 | NYK -6.5 | 219.5 | NYK -11.5 covers 36%; o212.5 65% |
| MIL @ ORL | Mon 28 Dec 10:00 | 103.3–111.9 | MIL 27% | 3.68 / 1.37 | ORL -8.5 | 214.5 | ORL -8.5 covers 50%; o220.5 38% |
| UTA @ SAC | Mon 28 Dec 10:00 | 119.8–117.4 | UTA 57% | 1.77 / 2.31 | SAC +2.5 | 237.5 | SAC +2.5 covers 49%; o235.5 54% |
| POR @ DET | Mon 28 Dec 11:00 | 109.4–114.0 | POR 37% | 2.67 / 1.60 | DET -4.5 | 223.5 | DET -3.5 covers 54%; o217.5 62% |
| ATL @ SAS | Mon 28 Dec 11:00 | 106.2–112.1 | ATL 34% | 2.97 / 1.51 | SAS -5.5 | 218.5 | SAS -5.5 covers 51%; o221.5 43% |
| IND @ DEN | Mon 28 Dec 12:00 | 114.4–120.2 | IND 34% | 2.95 / 1.51 | DEN -5.5 | 234.5 | DEN -10.5 covers 37%; o232.5 54% |
| MIN @ GSW | Mon 28 Dec 12:30 | 111.7–116.3 | MIN 37% | 2.69 / 1.59 | GSW -4.5 | 227.5 | GSW +1.5 covers 66%; o225.5 55% |
| PHI @ LAC | Mon 28 Dec 13:00 | 114.1–108.2 | PHI 66% | 1.51 / 2.95 | LAC +6.5 | 222.5 | LAC +8.5 covers 57%; o219.5 56% |
| MEM @ LAL | Mon 28 Dec 13:00 | 112.9–113.5 | MEM 48% | 2.08 / 1.92 | LAL -1.5 | 226.5 | LAL -2.5 covers 46%; o221.5 60% |

### OKC @ HOU
Out: Alex Caruso (OKC), Shai Gilgeous-Alexander (OKC), Isaiah Hartenstein (OKC), Chet Holmgren (OKC), Ajay Mitchell (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Jaylin Williams (OKC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Aday Mara BLK under 1.5 | OKC @ HOU | draftkings | 2.27 | 2.27 | 1.84 | 54.3% | 41.2% | 44.1% | +0.2% | +23.4% | 0.0% |

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jared McCain | 99% | 34.0<br><sub>31,30,31,34,34</sub> | 22.5<br><sub>23,25,15,22,31</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>1,2,4,5,5</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>5,1,2,3,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>4,5,2,4,5</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.2 | 2.4 | 28.6 |
| Aday Mara | 91% | 32.4<br><sub>26,25,30,31,25</sub> | 17.2<br><sub>6,12,16,25,13</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 9.7<br><sub>4,7,7,7,10</sub> | 9.5<br><sub>o 53% · u 47%</sub> | 3.4<br><sub>1,2,6,7,0</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.6 | 2.4 | 30.3 |
| Kenrich Williams | 99% | 31.8<br><sub>30,28,26,32,28</sub> | 15.3<br><sub>12,14,14,10,2</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 5.1<br><sub>4,2,2,8,6</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>3,2,0,5,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>1,2,2,2,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.2 | 1.5 | 23.7 |
| Bennett Stirtz | 99% | 29.6<br><sub>26,29,25,24,18</sub> | 14.7<br><sub>7,13,5,10,2</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 2.8<br><sub>3,2,2,5,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 3.0<br><sub>0,5,3,3,2</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 2.1<br><sub>1,3,1,2,0</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.2 | 1.2 | 20.4 |
| Nique Clifford | 91% | 29.2<br><sub>8,24,20,23,7</sub> | 11.2<br><sub>0,9,12,6,0</sub> |  | 4.0<br><sub>2,3,1,2,1</sub> |  | 2.2<br><sub>0,0,2,1,1</sub> |  | 0.9<br><sub>0,1,2,0,0</sub> |  | 1.0 | 0.3 | 1.8 | 17.5 |
| Nikola Topic | 91% | 27.5<br><sub>22,18,17,13,12</sub> | 12.1<br><sub>15,3,5,2,6</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>2,2,2,4,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 5.2<br><sub>1,3,3,2,4</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>1,0,1,0,0</sub> |  | 1.1 | 0.1 | 3.2 | 20.5 |
| Micah Peavy | 98% | 26.5<br><sub>-,-,-,4,16</sub> | 7.2<br><sub>-,-,-,0,7</sub> |  | 4.5<br><sub>-,-,-,1,2</sub> |  | 1.3<br><sub>-,-,-,0,1</sub> |  | 0.8<br><sub>-,-,-,0,2</sub> |  | 0.9 | 0.3 | 0.7 | 12.9 |
| Josh Dix | 64% | 23.1<br><sub>-,14,16,11,-</sub> | 6.3<br><sub>-,0,0,0,-</sub> |  | 2.6<br><sub>-,1,5,0,-</sub> |  | 1.6<br><sub>-,0,2,1,-</sub> |  | 0.7<br><sub>-,0,0,0,-</sub> |  | 0.6 | 0.2 | 0.5 | 10.5 |
| Brooks Barnhizer | 52% | 16.5<br><sub>1,6,4,-,-</sub> | 5.2<br><sub>0,0,0,-,-</sub> |  | 3.9<br><sub>0,3,1,-,-</sub> |  | 1.1<br><sub>0,1,0,-,-</sub> |  | 0.2<br><sub>0,0,0,-,-</sub> |  | 0.6 | 0.2 | 0.8 | 10.2 |

</details>

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant | 99% | 35.9<br><sub>37,30,29,35,30</sub> | 22.8<br><sub>27,21,16,21,26</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 5.4<br><sub>9,1,1,1,6</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>3,3,3,2,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>2,0,0,1,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.7 | 0.8 | 2.9 | 32.6 |
| Alperen Sengun | 88% | 34.8<br><sub>-,26,34,36,32</sub> | 21.2<br><sub>-,15,25,26,27</sub> | 21.5 · –<br><sub>o 47% · u 53%</sub> | 9.6<br><sub>-,6,5,10,11</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 7.6<br><sub>-,5,7,7,7</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 0.7<br><sub>-,0,1,2,1</sub> |  | 1.1 | 0.9 | 3.1 | 38.4 |
| Amen Thompson | 98% | 34.0<br><sub>42,21,32,31,30</sub> | 17.3<br><sub>26,10,16,4,20</sub> | 14.5 · –<br><sub>o 54% · u 46%</sub> | 7.0<br><sub>17,4,5,8,4</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>6,5,4,1,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 0.8<br><sub>2,1,1,1,2</sub> |  | 1.1 | 0.7 | 2.0 | 28.0 |
| Fred VanVleet | 88% | 31.0<br><sub>-,24,27,34,24</sub> | 12.4<br><sub>-,11,9,22,2</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>-,3,3,3,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>-,5,7,3,2</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>-,3,1,6,0</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.5 | 1.3 | 20.6 |
| Jabari Smith Jr. | 92% | 30.2<br><sub>38,24,29,12,-</sub> | 14.1<br><sub>17,14,13,6,-</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 6.3<br><sub>8,10,6,4,-</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.7<br><sub>4,2,1,1,-</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>1,0,1,0,-</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.5 | 0.8 | 1.1 | 22.1 |
| Tari Eason | 99% | 24.3<br><sub>37,20,26,28,28</sub> | 10.8<br><sub>16,15,15,13,12</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 5.9<br><sub>7,5,7,3,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>3,3,2,2,1</sub> |  | 1.3<br><sub>2,1,3,3,3</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.8 | 1.4 | 18.1 |
| Marcus Smart | 96% | 22.5<br><sub>33,19,23,21,29</sub> | 8.0<br><sub>9,7,22,4,16</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>5,1,0,6,5</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.7<br><sub>4,5,3,2,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.2<br><sub>1,2,4,0,4</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.3 | 1.6 | 13.3 |
| Reed Sheppard | 98% | 17.9<br><sub>19,21,21,20,17</sub> | 8.1<br><sub>0,13,12,6,3</sub> |  | 1.7<br><sub>1,3,1,2,2</sub> |  | 2.0<br><sub>0,4,1,3,3</sub> |  | 1.3<br><sub>0,2,1,2,1</sub> |  | 0.9 | 0.3 | 0.9 | 11.9 |
| Steven Adams | 58% | 12.9<br><sub>18,9,-,-,13</sub> | 3.4<br><sub>6,2,-,-,2</sub> |  | 4.8<br><sub>13,5,-,-,4</sub> |  | 0.9<br><sub>2,1,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.4 | 0.7 | 9.1 |
| Bogdan Bogdanovic | 67% | 9.2<br><sub>10,10,-,6,13</sub> | 3.5<br><sub>6,0,-,0,3</sub> |  | 1.1<br><sub>0,0,-,0,3</sub> |  | 0.8<br><sub>0,0,-,0,3</sub> |  | 0.4<br><sub>2,0,-,0,1</sub> |  | 0.3 | 0.1 | 0.4 | 5.5 |
| Clint Capela | 58% | 8.3<br><sub>-,14,14,10,-</sub> | 2.3<br><sub>-,4,2,4,-</sub> |  | 3.1<br><sub>-,6,5,9,-</sub> |  | 0.6<br><sub>-,0,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.5 | 0.4 | 6.0 |
| Oscar Tshiebwe | 48% | 6.7<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Isaiah Crawford | 64% | 5.7<br><sub>6,9,3,-,5</sub> | 1.9<br><sub>0,0,0,-,0</sub> |  | 1.2<br><sub>0,1,2,-,2</sub> |  | 0.3<br><sub>1,0,0,-,0</sub> |  | 0.1<br><sub>0,0,0,-,0</sub> |  | 0.1 | 0.1 | 0.2 | 3.5 |
| Jae'Sean Tate | 71% | 5.7<br><sub>-,6,3,6,5</sub> | 2.1<br><sub>-,0,1,0,4</sub> |  | 1.5<br><sub>-,1,2,5,1</sub> |  | 0.4<br><sub>-,0,1,1,0</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.0 |

</details>


### WAS @ CLE
Out: Norchad Omier (CLE), Nae'Qwan Tomlin (CLE), Jaylon Tyson (CLE), Justin Champagnie (WAS), Tristan Vukcevic (WAS), Jamir Watkins (WAS)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 107.6–121.3 | WAS 16% | 6.17 / 1.19 | CLE -13.5 | 228.5 | CLE -11.5 covers 56%; o228.5 51% |
| Expected (weighted by chance each plays) | 109.7–119.6 | WAS 24% | 4.15 / 1.32 | CLE -9.5 | 229.5 | CLE -11.5 covers 45%; o228.5 51% |
| if Kyshawn George plays | 109.1–120.7 | WAS 20% | 5.06 / 1.25 | CLE -11.5 | 229.5 | CLE -11.5 covers 50%; o228.5 52% |
| if Anthony Davis plays | 109.3–120.0 | WAS 22% | 4.54 / 1.28 | CLE -10.5 | 229.5 | CLE -11.5 covers 48%; o228.5 51% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kyshawn George (WAS) | Day-To-Day | 70% | 34.7 | 19.2 | 4.8 | 4.3 | 2.6 | 1.2 | 1.0 | 2.5 | 28.3 | full tables below |
| Anthony Davis (WAS) | Day-To-Day | 70% | 35.5 | 24.2 | 11.6 | 3.2 | 0.6 | 1.2 | 1.5 | 2.1 | 39.1 | full tables below |

<details><summary>WAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Dybantsa | 99% | 36.5<br><sub>36,37,35,33,34</sub> | 20.3<br><sub>18,10,23,18,25</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 6.9<br><sub>6,9,6,5,3</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>2,6,5,4,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>3,0,1,1,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.5 | 2.7 | 31.4 |
| Trae Young | 99% | 35.1<br><sub>33,37,34,33,34</sub> | 21.0<br><sub>13,21,12,19,13</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>2,3,4,3,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 9.7<br><sub>10,9,11,6,10</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>2,5,1,2,1</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.2 | 0.2 | 3.3 | 33.6 |
| Alex Sarr | 99% | 31.0<br><sub>29,28,27,31,32</sub> | 14.8<br><sub>18,11,12,9,24</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 7.4<br><sub>5,9,5,4,10</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>2,2,1,2,0</sub> |  | 1.8<br><sub>3,2,2,3,4</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.9 | 1.7 | 1.5 | 24.4 |
| Will Riley | 98% | 30.9<br><sub>28,22,26,26,42</sub> | 13.7<br><sub>10,4,13,6,24</sub> |  | 3.6<br><sub>2,1,4,1,9</sub> |  | 2.2<br><sub>1,0,2,3,2</sub> |  | 1.7<br><sub>2,0,1,1,4</sub> |  | 1.1 | 0.3 | 1.5 | 19.5 |
| Bilal Coulibaly | 99% | 26.7<br><sub>20,17,26,25,19</sub> | 9.1<br><sub>6,2,8,15,0</sub> |  | 4.0<br><sub>4,2,2,6,1</sub> |  | 1.7<br><sub>0,1,0,2,4</sub> |  | 1.0<br><sub>0,0,1,3,0</sub> |  | 1.1 | 0.8 | 1.1 | 14.8 |
| Tre Johnson | 99% | 23.3<br><sub>20,-,13,24,23</sub> | 10.3<br><sub>9,-,3,15,13</sub> |  | 2.3<br><sub>3,-,2,3,2</sub> |  | 1.5<br><sub>2,-,0,3,2</sub> |  | 1.7<br><sub>2,-,1,3,3</sub> |  | 0.6 | 0.1 | 1.0 | 14.1 |
| Khris Middleton | 76% | 19.0<br><sub>16,13,6,9,-</sub> | 6.3<br><sub>5,2,0,0,-</sub> |  | 2.7<br><sub>0,3,1,1,-</sub> |  | 1.7<br><sub>2,0,0,0,-</sub> |  | 0.7<br><sub>1,0,0,0,-</sub> |  | 0.7 | 0.1 | 1.0 | 10.7 |
| Bub Carrington | 86% | 18.8<br><sub>6,15,4,6,23</sub> | 7.0<br><sub>3,8,0,0,9</sub> |  | 2.2<br><sub>1,2,1,1,2</sub> |  | 2.3<br><sub>1,0,0,0,5</sub> |  | 1.1<br><sub>1,2,0,0,3</sub> |  | 0.5 | 0.1 | 1.0 | 11.5 |
| Deandre Ayton | 58% | 16.6<br><sub>20,-,-,17,15</sub> | 5.4<br><sub>8,-,-,4,8</sub> |  | 5.3<br><sub>11,-,-,5,5</sub> |  | 0.8<br><sub>0,-,-,1,2</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.5 | 0.7 | 11.5 |
| John Ukomadu | 48% | 15.6<br><sub>-,-,-,-,17</sub> | 5.6<br><sub>-,-,-,-,7</sub> |  | 3.6<br><sub>-,-,-,-,6</sub> |  | 1.2<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.5 | 0.8 | 10.3 |
| Anthony Gill | 16% | 14.3<br><sub>-,-,-,-,-</sub> | 5.3<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.3 | 0.6 | 8.7 |
| Felix Okpara | 52% | 11.7<br><sub>-,-,-,-,2</sub> | 3.3<br><sub>-,-,-,-,0</sub> |  | 2.7<br><sub>-,-,-,-,0</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.4 | 0.5 | 6.6 |
| Tre Mann | 38% | 9.8<br><sub>-,3,-,-,-</sub> | 3.4<br><sub>-,3,-,-,-</sub> |  | 1.4<br><sub>-,0,-,-,-</sub> |  | 1.0<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,1,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 5.9 |

</details>

<details><summary>CLE players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| James Harden | 99% | 34.9<br><sub>33,36,34,35,36</sub> | 20.6<br><sub>26,13,22,17,26</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>4,7,4,2,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 7.7<br><sub>7,7,8,7,11</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 2.9<br><sub>4,3,2,3,5</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.5 | 3.2 | 32.9 |
| Donovan Mitchell | 99% | 34.8<br><sub>34,35,37,35,34</sub> | 27.0<br><sub>18,26,28,18,21</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>3,3,2,4,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.5<br><sub>7,3,4,7,6</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 3.0<br><sub>3,2,5,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.7 | 0.3 | 2.7 | 37.1 |
| Evan Mobley | 99% | 33.7<br><sub>35,29,36,36,33</sub> | 18.1<br><sub>24,12,13,22,14</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 9.6<br><sub>12,6,9,12,10</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>2,4,1,3,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>3,0,2,4,0</sub> |  | 0.9 | 1.3 | 1.6 | 31.5 |
| Jarrett Allen | 98% | 29.0<br><sub>28,28,27,32,26</sub> | 14.7<br><sub>14,12,11,11,19</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 9.8<br><sub>7,7,5,11,11</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>3,2,0,5,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.4 | 1.1 | 26.5 |
| Sam Merrill | 99% | 28.0<br><sub>30,32,22,34,30</sub> | 10.2<br><sub>12,6,6,26,8</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>3,3,3,2,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.4<br><sub>2,5,4,2,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>4,2,2,8,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.2 | 0.7 | 15.6 |
| Peyton Watson | 98% | 26.4<br><sub>18,30,26,-,25</sub> | 12.2<br><sub>7,17,16,-,13</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>4,3,3,-,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>1,0,1,-,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>1,2,0,-,1</sub> |  | 0.9 | 1.1 | 1.4 | 18.4 |
| Meleek Thomas | 99% | 20.1<br><sub>18,23,20,18,20</sub> | 9.1<br><sub>8,16,5,5,5</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>2,3,2,4,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>0,2,0,3,1</sub> |  | 1.4<br><sub>2,3,1,1,1</sub> |  | 0.8 | 0.2 | 0.9 | 13.2 |
| Craig Porter Jr. | 80% | 18.2<br><sub>17,14,26,29,20</sub> | 4.4<br><sub>11,2,6,0,8</sub> |  | 3.8<br><sub>3,2,7,8,3</sub> |  | 3.2<br><sub>3,2,8,3,3</sub> |  | 0.3<br><sub>1,0,1,0,2</sub> |  | 0.9 | 0.5 | 1.0 | 11.5 |
| Thomas Bryant | 84% | 14.7<br><sub>15,13,12,17,15</sub> | 7.6<br><sub>5,5,12,8,11</sub> |  | 4.3<br><sub>2,2,3,2,6</sub> |  | 0.7<br><sub>2,0,2,0,0</sub> |  | 0.9<br><sub>1,0,4,2,2</sub> |  | 0.4 | 0.4 | 0.5 | 12.7 |
| Tyrese Proctor | 52% | 10.0<br><sub>3,-,-,-,-</sub> | 3.8<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>2,-,-,-,-</sub> |  | 1.1<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 6.3 |
| Mario Hezonja | 38% | 9.2<br><sub>3,-,-,-,-</sub> | 3.9<br><sub>3,-,-,-,-</sub> |  | 2.6<br><sub>0,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 7.3 |
| Khalifa Diop | 48% | 5.4<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 4.0 |

</details>

<details><summary>if Kyshawn George plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| James Harden (CLE) | 99% | 34.9<br><sub>33,36,34,35,36</sub> | 20.6<br><sub>26,13,22,17,26</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>4,7,4,2,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 7.7<br><sub>7,7,8,7,11</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 2.9<br><sub>4,3,2,3,5</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.5 | 3.2 | 33.0 |
| Donovan Mitchell (CLE) | 99% | 34.8<br><sub>34,35,37,35,34</sub> | 26.8<br><sub>18,26,28,18,21</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>3,3,2,4,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.5<br><sub>7,3,4,7,6</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.9<br><sub>3,2,5,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.7 | 0.3 | 2.7 | 37.0 |
| Evan Mobley (CLE) | 99% | 33.7<br><sub>35,29,36,36,33</sub> | 18.2<br><sub>24,12,13,22,14</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 9.7<br><sub>12,6,9,12,10</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 3.8<br><sub>2,4,1,3,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>3,0,2,4,0</sub> |  | 0.9 | 1.3 | 1.7 | 31.6 |
| Jarrett Allen (CLE) | 98% | 29.0<br><sub>28,28,27,32,26</sub> | 14.7<br><sub>14,12,11,11,19</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 9.8<br><sub>7,7,5,11,11</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>3,2,0,5,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.4 | 1.1 | 26.4 |
| Sam Merrill (CLE) | 99% | 28.0<br><sub>30,32,22,34,30</sub> | 10.1<br><sub>12,6,6,26,8</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>3,3,3,2,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>2,5,4,2,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>4,2,2,8,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.2 | 0.7 | 15.5 |
| Peyton Watson (CLE) | 98% | 26.4<br><sub>18,30,26,-,25</sub> | 12.0<br><sub>7,17,16,-,13</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>4,3,3,-,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>1,0,1,-,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>1,2,0,-,1</sub> |  | 0.9 | 1.1 | 1.4 | 18.2 |
| Meleek Thomas (CLE) | 99% | 20.1<br><sub>18,23,20,18,20</sub> | 8.9<br><sub>8,16,5,5,5</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>2,3,2,4,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>0,2,0,3,1</sub> |  | 1.4<br><sub>2,3,1,1,1</sub> |  | 0.8 | 0.2 | 0.9 | 13.0 |
| Craig Porter Jr. (CLE) | 80% | 18.0<br><sub>17,14,26,29,20</sub> | 4.4<br><sub>11,2,6,0,8</sub> |  | 3.8<br><sub>3,2,7,8,3</sub> |  | 3.2<br><sub>3,2,8,3,3</sub> |  | 0.3<br><sub>1,0,1,0,2</sub> |  | 0.9 | 0.5 | 1.0 | 11.4 |
| Thomas Bryant (CLE) | 84% | 14.7<br><sub>15,13,12,17,15</sub> | 7.5<br><sub>5,5,12,8,11</sub> |  | 4.3<br><sub>2,2,3,2,6</sub> |  | 0.8<br><sub>2,0,2,0,0</sub> |  | 0.9<br><sub>1,0,4,2,2</sub> |  | 0.4 | 0.4 | 0.5 | 12.6 |
| Tyrese Proctor (CLE) | 52% | 10.1<br><sub>3,-,-,-,-</sub> | 3.9<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>2,-,-,-,-</sub> |  | 1.1<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 6.4 |
| Mario Hezonja (CLE) | 38% | 9.2<br><sub>3,-,-,-,-</sub> | 3.9<br><sub>3,-,-,-,-</sub> |  | 2.6<br><sub>0,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 7.4 |
| Khalifa Diop (CLE) | 48% | 5.4<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 4.0 |
| AJ Dybantsa (WAS) | 99% | 35.6<br><sub>36,37,35,33,34</sub> | 19.0<br><sub>18,10,23,18,25</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 7.0<br><sub>6,9,6,5,3</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>2,6,5,4,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>3,0,1,1,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.5 | 2.4 | 29.8 |
| Kyshawn George (WAS) | 100% | 34.7<br><sub>34,33,37,35,-</sub> | 19.2<br><sub>18,18,23,26,-</sub> | 16.5 · – | 4.8<br><sub>6,3,5,2,-</sub> | 4.5 | 4.3<br><sub>6,1,3,5,-</sub> | 4.5 | 2.6<br><sub>2,3,2,3,-</sub> | 1.5 | 1.2 | 1.0 | 2.5 | 28.3 |
| Trae Young (WAS) | 99% | 34.3<br><sub>33,37,34,33,34</sub> | 19.3<br><sub>13,21,12,19,13</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>2,3,4,3,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 9.1<br><sub>10,9,11,6,10</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>2,5,1,2,1</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.2 | 0.2 | 3.0 | 31.3 |
| Alex Sarr (WAS) | 99% | 28.5<br><sub>29,28,27,31,32</sub> | 12.5<br><sub>18,11,12,9,24</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 6.7<br><sub>5,9,5,4,10</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>2,2,1,2,0</sub> |  | 1.5<br><sub>3,2,2,3,4</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.8 | 1.5 | 1.3 | 21.1 |
| Will Riley (WAS) | 98% | 27.4<br><sub>28,22,26,26,42</sub> | 11.4<br><sub>10,4,13,6,24</sub> |  | 3.1<br><sub>2,1,4,1,9</sub> |  | 1.9<br><sub>1,0,2,3,2</sub> |  | 1.3<br><sub>2,0,1,1,4</sub> |  | 1.0 | 0.2 | 1.2 | 16.4 |
| Bilal Coulibaly (WAS) | 99% | 22.7<br><sub>20,17,26,25,19</sub> | 7.4<br><sub>6,2,8,15,0</sub> |  | 3.3<br><sub>4,2,2,6,1</sub> |  | 1.4<br><sub>0,1,0,2,4</sub> |  | 0.8<br><sub>0,0,1,3,0</sub> |  | 1.0 | 0.7 | 0.9 | 12.1 |
| Tre Johnson (WAS) | 99% | 19.3<br><sub>20,-,13,24,23</sub> | 8.4<br><sub>9,-,3,15,13</sub> |  | 1.9<br><sub>3,-,2,3,2</sub> |  | 1.1<br><sub>2,-,0,3,2</sub> |  | 1.3<br><sub>2,-,1,3,3</sub> |  | 0.5 | 0.1 | 0.8 | 11.5 |
| Bub Carrington (WAS) | 86% | 15.1<br><sub>6,15,4,6,23</sub> | 5.3<br><sub>3,8,0,0,9</sub> |  | 1.8<br><sub>1,2,1,1,2</sub> |  | 1.8<br><sub>1,0,0,0,5</sub> |  | 0.8<br><sub>1,2,0,0,3</sub> |  | 0.4 | 0.1 | 0.8 | 8.8 |
| Deandre Ayton (WAS) | 58% | 14.4<br><sub>20,-,-,17,15</sub> | 4.7<br><sub>8,-,-,4,8</sub> |  | 4.6<br><sub>11,-,-,5,5</sub> |  | 0.7<br><sub>0,-,-,1,2</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.4 | 0.6 | 10.0 |
| Khris Middleton (WAS) | 76% | 14.0<br><sub>16,13,6,9,-</sub> | 4.3<br><sub>5,2,0,0,-</sub> |  | 2.0<br><sub>0,3,1,1,-</sub> |  | 1.2<br><sub>2,0,0,0,-</sub> |  | 0.4<br><sub>1,0,0,0,-</sub> |  | 0.5 | 0.1 | 0.8 | 7.5 |
| John Ukomadu (WAS) | 48% | 12.7<br><sub>-,-,-,-,17</sub> | 4.7<br><sub>-,-,-,-,7</sub> |  | 2.9<br><sub>-,-,-,-,6</sub> |  | 0.9<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.4 | 0.7 | 8.5 |
| Anthony Gill (WAS) | 16% | 9.0<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.4 |
| Tre Mann (WAS) | 38% | 6.9<br><sub>-,3,-,-,-</sub> | 2.5<br><sub>-,3,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,1,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.3 |
| Felix Okpara (WAS) | 52% | 6.8<br><sub>-,-,-,-,2</sub> | 2.2<br><sub>-,-,-,-,0</sub> |  | 1.6<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.1 |

</details>

<details><summary>if Anthony Davis plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| James Harden (CLE) | 99% | 34.9<br><sub>33,36,34,35,36</sub> | 20.5<br><sub>26,13,22,17,26</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>4,7,4,2,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 7.7<br><sub>7,7,8,7,11</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 2.9<br><sub>4,3,2,3,5</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.5 | 3.2 | 32.9 |
| Donovan Mitchell (CLE) | 99% | 34.8<br><sub>34,35,37,35,34</sub> | 26.8<br><sub>18,26,28,18,21</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>3,3,2,4,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.6<br><sub>7,3,4,7,6</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.9<br><sub>3,2,5,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.7 | 0.3 | 2.8 | 36.9 |
| Evan Mobley (CLE) | 99% | 33.7<br><sub>35,29,36,36,33</sub> | 18.2<br><sub>24,12,13,22,14</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 9.7<br><sub>12,6,9,12,10</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>2,4,1,3,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>3,0,2,4,0</sub> |  | 0.9 | 1.3 | 1.7 | 31.6 |
| Jarrett Allen (CLE) | 98% | 29.0<br><sub>28,28,27,32,26</sub> | 14.7<br><sub>14,12,11,11,19</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 9.8<br><sub>7,7,5,11,11</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>3,2,0,5,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.4 | 1.1 | 26.4 |
| Sam Merrill (CLE) | 99% | 28.0<br><sub>30,32,22,34,30</sub> | 10.1<br><sub>12,6,6,26,8</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>3,3,3,2,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>2,5,4,2,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>4,2,2,8,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.2 | 0.7 | 15.6 |
| Peyton Watson (CLE) | 98% | 26.4<br><sub>18,30,26,-,25</sub> | 12.0<br><sub>7,17,16,-,13</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>4,3,3,-,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>1,0,1,-,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>1,2,0,-,1</sub> |  | 0.9 | 1.1 | 1.4 | 18.2 |
| Meleek Thomas (CLE) | 99% | 20.2<br><sub>18,23,20,18,20</sub> | 8.9<br><sub>8,16,5,5,5</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>2,3,2,4,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>0,2,0,3,1</sub> |  | 1.4<br><sub>2,3,1,1,1</sub> |  | 0.8 | 0.2 | 0.9 | 13.0 |
| Craig Porter Jr. (CLE) | 80% | 18.1<br><sub>17,14,26,29,20</sub> | 4.4<br><sub>11,2,6,0,8</sub> |  | 3.8<br><sub>3,2,7,8,3</sub> |  | 3.2<br><sub>3,2,8,3,3</sub> |  | 0.3<br><sub>1,0,1,0,2</sub> |  | 0.9 | 0.5 | 1.0 | 11.4 |
| Thomas Bryant (CLE) | 84% | 14.7<br><sub>15,13,12,17,15</sub> | 7.5<br><sub>5,5,12,8,11</sub> |  | 4.3<br><sub>2,2,3,2,6</sub> |  | 0.8<br><sub>2,0,2,0,0</sub> |  | 0.9<br><sub>1,0,4,2,2</sub> |  | 0.4 | 0.4 | 0.5 | 12.5 |
| Tyrese Proctor (CLE) | 52% | 10.1<br><sub>3,-,-,-,-</sub> | 3.8<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>2,-,-,-,-</sub> |  | 1.1<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 6.3 |
| Mario Hezonja (CLE) | 38% | 9.2<br><sub>3,-,-,-,-</sub> | 3.9<br><sub>3,-,-,-,-</sub> |  | 2.6<br><sub>0,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 7.3 |
| Khalifa Diop (CLE) | 48% | 5.5<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 4.0 |
| AJ Dybantsa (WAS) | 99% | 35.6<br><sub>36,37,35,33,34</sub> | 18.3<br><sub>18,10,23,18,25</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>6,9,6,5,3</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>2,6,5,4,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>3,0,1,1,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.5 | 2.4 | 28.9 |
| Anthony Davis (WAS) | 100% | 35.5<br><sub>-,35,33,-,-</sub> | 24.2<br><sub>-,23,15,-,-</sub> | 23.5 · – | 11.6<br><sub>-,9,16,-,-</sub> | 11.5 | 3.2<br><sub>-,3,1,-,-</sub> | 2.5 | 0.6<br><sub>-,0,1,-,-</sub> |  | 1.2 | 1.5 | 2.1 | 39.1 |
| Trae Young (WAS) | 99% | 34.3<br><sub>33,37,34,33,34</sub> | 18.4<br><sub>13,21,12,19,13</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>2,3,4,3,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 9.4<br><sub>10,9,11,6,10</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>2,5,1,2,1</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.1 | 0.2 | 3.0 | 30.7 |
| Alex Sarr (WAS) | 99% | 28.6<br><sub>29,28,27,31,32</sub> | 12.1<br><sub>18,11,12,9,24</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 6.7<br><sub>5,9,5,4,10</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>2,2,1,2,0</sub> |  | 1.5<br><sub>3,2,2,3,4</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.8 | 1.5 | 1.3 | 20.7 |
| Will Riley (WAS) | 98% | 27.3<br><sub>28,22,26,26,42</sub> | 10.8<br><sub>10,4,13,6,24</sub> |  | 3.1<br><sub>2,1,4,1,9</sub> |  | 1.9<br><sub>1,0,2,3,2</sub> |  | 1.3<br><sub>2,0,1,1,4</sub> |  | 0.9 | 0.2 | 1.1 | 15.7 |
| Bilal Coulibaly (WAS) | 99% | 22.7<br><sub>20,17,26,25,19</sub> | 7.0<br><sub>6,2,8,15,0</sub> |  | 3.2<br><sub>4,2,2,6,1</sub> |  | 1.5<br><sub>0,1,0,2,4</sub> |  | 0.8<br><sub>0,0,1,3,0</sub> |  | 1.0 | 0.6 | 0.9 | 11.6 |
| Tre Johnson (WAS) | 99% | 18.8<br><sub>20,-,13,24,23</sub> | 8.0<br><sub>9,-,3,15,13</sub> |  | 1.8<br><sub>3,-,2,3,2</sub> |  | 1.1<br><sub>2,-,0,3,2</sub> |  | 1.2<br><sub>2,-,1,3,3</sub> |  | 0.5 | 0.1 | 0.8 | 10.9 |
| Bub Carrington (WAS) | 86% | 14.8<br><sub>6,15,4,6,23</sub> | 5.0<br><sub>3,8,0,0,9</sub> |  | 1.6<br><sub>1,2,1,1,2</sub> |  | 1.8<br><sub>1,0,0,0,5</sub> |  | 0.7<br><sub>1,2,0,0,3</sub> |  | 0.4 | 0.1 | 0.8 | 8.4 |
| Deandre Ayton (WAS) | 58% | 14.3<br><sub>20,-,-,17,15</sub> | 4.5<br><sub>8,-,-,4,8</sub> |  | 4.5<br><sub>11,-,-,5,5</sub> |  | 0.6<br><sub>0,-,-,1,2</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.4 | 0.6 | 9.7 |
| Khris Middleton (WAS) | 76% | 13.2<br><sub>16,13,6,9,-</sub> | 4.0<br><sub>5,2,0,0,-</sub> |  | 1.8<br><sub>0,3,1,1,-</sub> |  | 1.2<br><sub>2,0,0,0,-</sub> |  | 0.3<br><sub>1,0,0,0,-</sub> |  | 0.5 | 0.1 | 0.8 | 7.0 |
| John Ukomadu (WAS) | 48% | 12.5<br><sub>-,-,-,-,17</sub> | 4.5<br><sub>-,-,-,-,7</sub> |  | 2.9<br><sub>-,-,-,-,6</sub> |  | 0.9<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.4 | 0.7 | 8.2 |
| Anthony Gill (WAS) | 16% | 9.0<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.3 |
| Felix Okpara (WAS) | 52% | 6.7<br><sub>-,-,-,-,2</sub> | 2.2<br><sub>-,-,-,-,0</sub> |  | 1.5<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.1 |
| Tre Mann (WAS) | 38% | 6.6<br><sub>-,3,-,-,-</sub> | 2.5<br><sub>-,3,-,-,-</sub> |  | 1.0<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,1,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |

</details>


### CHA @ MIA
Out: Kon Knueppel (CHA)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 108.7–116.4 | CHA 29% | 3.44 / 1.41 | MIA -7.5 | 225.5 | MIA -9.5 covers 45%; o218.5 64% |
| Expected (weighted by chance each plays) | 110.8–115.5 | CHA 36% | 2.76 / 1.57 | MIA -5.5 | 226.5 | MIA -9.5 covers 37%; o218.5 67% |
| if Coby White plays | 110.6–116.6 | CHA 33% | 3.02 / 1.49 | MIA -6.5 | 227.5 | MIA -9.5 covers 40%; o218.5 68% |
| if Moussa Diabate plays | 109.3–116.3 | CHA 31% | 3.26 / 1.44 | MIA -7.5 | 225.5 | MIA -9.5 covers 43%; o218.5 65% |
| if Grayson Allen plays | 109.7–116.5 | CHA 31% | 3.22 / 1.45 | MIA -7.5 | 226.5 | MIA -9.5 covers 43%; o218.5 66% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Coby White (CHA) | Day-To-Day | 70% | 27.3 | 20.0 | 3.2 | 4.4 | 2.6 | 0.7 | 0.2 | 2.5 | 27.6 | full tables below |
| Moussa Diabate (CHA) | Day-To-Day | 70% | 27.9 | 9.4 | 9.9 | 2.4 | 0.0 | 0.9 | 0.8 | 1.5 | 21.7 | full tables below |
| Grayson Allen (CHA) | Day-To-Day | 70% | 29.3 | 15.6 | 3.4 | 3.6 | 2.5 | 1.1 | 0.2 | 1.6 | 22.5 | full tables below |

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid | 99% | 35.3<br><sub>36,43,37,36,34</sub> | 21.6<br><sub>14,28,17,23,31</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 9.3<br><sub>8,8,16,9,10</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>6,3,3,4,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>3,2,2,6,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.7 | 3.3 | 34.2 |
| Brandon Miller | 99% | 33.9<br><sub>17,38,31,39,36</sub> | 24.7<br><sub>7,18,14,35,19</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 5.4<br><sub>5,2,5,3,5</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 4.5<br><sub>4,4,3,3,7</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>1,2,2,4,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.0 | 0.5 | 2.9 | 34.5 |
| Dennis Schroder | 93% | 30.3<br><sub>23,16,18,26,33</sub> | 13.0<br><sub>6,2,6,19,20</sub> | 12.5 · –<br><sub>o 43% · u 57%</sub> | 3.3<br><sub>1,0,6,3,2</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 5.4<br><sub>6,4,3,4,5</sub> | 5.5<br><sub>o 40% · u 60%</sub> | 1.4<br><sub>2,0,0,3,3</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.1 | 2.3 | 21.7 |
| Christian Anderson | 99% | 27.9<br><sub>25,14,18,23,26</sub> | 12.1<br><sub>16,2,7,2,6</sub> |  | 3.2<br><sub>3,3,4,2,1</sub> |  | 3.9<br><sub>4,1,2,6,1</sub> |  | 2.0<br><sub>4,0,2,0,2</sub> |  | 0.8 | 0.3 | 1.7 | 19.2 |
| Grant Williams | 98% | 26.4<br><sub>29,13,11,26,24</sub> | 9.9<br><sub>11,5,0,20,3</sub> |  | 4.1<br><sub>4,1,1,1,3</sub> |  | 1.8<br><sub>1,0,0,1,1</sub> |  | 1.5<br><sub>3,1,0,3,1</sub> |  | 0.8 | 0.6 | 1.2 | 15.8 |
| Ryan Kalkbrenner | 99% | 26.0<br><sub>26,17,26,31,26</sub> | 7.3<br><sub>16,4,10,7,3</sub> |  | 7.6<br><sub>13,6,7,9,5</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>1,0,2,6,4</sub> |  | 0.0<br><sub>0,0,0,0,1</sub> |  | 0.6 | 1.4 | 1.3 | 16.9 |
| Sion James | 72% | 22.2<br><sub>14,-,-,9,20</sub> | 6.3<br><sub>4,-,-,4,15</sub> |  | 3.5<br><sub>2,-,-,1,2</sub> |  | 2.2<br><sub>1,-,-,3,1</sub> |  | 0.8<br><sub>1,-,-,0,3</sub> |  | 0.7 | 0.1 | 0.9 | 12.1 |
| Royce O'Neale | 38% | 19.6<br><sub>-,-,-,-,14</sub> | 6.0<br><sub>-,-,-,-,8</sub> |  | 3.4<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 1.0<br><sub>-,-,-,-,2</sub> |  | 0.6 | 0.2 | 0.7 | 10.7 |
| Tidjane Salaun | 88% | 19.5<br><sub>18,12,15,15,12</sub> | 7.3<br><sub>12,6,10,6,0</sub> |  | 4.4<br><sub>3,2,2,2,4</sub> |  | 1.0<br><sub>3,1,0,0,2</sub> |  | 1.1<br><sub>4,2,2,2,0</sub> |  | 0.6 | 0.4 | 0.8 | 12.7 |
| Hannes Steinbach | 64% | 19.3<br><sub>-,-,-,14,16</sub> | 6.6<br><sub>-,-,-,6,6</sub> |  | 6.5<br><sub>-,-,-,4,5</sub> |  | 0.9<br><sub>-,-,-,1,0</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.6 | 0.9 | 13.9 |
| Liam McNeeley | 48% | 13.2<br><sub>-,-,-,1,-</sub> | 5.0<br><sub>-,-,-,0,-</sub> |  | 2.5<br><sub>-,-,-,0,-</sub> |  | 0.9<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.1 | 0.6 | 8.4 |
| PJ Hall | 25% | 9.7<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 3.2<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.7 | 7.4 |
| Kylan Boswell | 35% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Michael Ajayi | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |

</details>

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bam Adebayo | 99% | 33.9<br><sub>36,34,36,28,22</sub> | 19.3<br><sub>18,30,24,4,10</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 8.4<br><sub>10,15,8,6,7</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 3.3<br><sub>4,2,0,7,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.2<br><sub>2,2,0,0,0</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 1.3 | 0.7 | 1.7 | 31.1 |
| Davion Mitchell | 91% | 32.7<br><sub>-,32,33,32,20</sub> | 12.8<br><sub>-,9,14,12,4</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>-,4,3,2,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 7.8<br><sub>-,9,9,9,2</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>-,0,1,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.2 | 2.1 | 23.4 |
| Giannis Antetokounmpo | 96% | 32.0<br><sub>32,33,29,25,28</sub> | 26.7<br><sub>30,33,24,28,21</sub> | 25.5 · –<br><sub>o 51% · u 49%</sub> | 11.4<br><sub>14,10,9,9,7</sub> | 10.5<br><sub>o 55% · u 45%</sub> | 5.0<br><sub>6,6,4,3,1</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 0.7<br><sub>0,1,1,2,2</sub> |  | 1.0 | 1.1 | 2.8 | 43.1 |
| Pelle Larsson | 98% | 25.1<br><sub>26,30,33,24,18</sub> | 10.2<br><sub>18,8,20,11,4</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>3,4,10,0,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.4<br><sub>3,0,2,4,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9<br><sub>1,1,2,2,0</sub> |  | 0.7 | 0.2 | 1.2 | 15.6 |
| Klay Thompson | 98% | 23.3<br><sub>27,27,30,23,19</sub> | 11.8<br><sub>14,11,18,14,2</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>4,2,1,3,2</sub> |  | 1.6<br><sub>1,1,2,1,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>4,3,4,3,0</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 0.6 | 0.5 | 0.8 | 15.5 |
| Andrew Wiggins | 80% | 19.9<br><sub>-,-,18,14,27</sub> | 7.8<br><sub>-,-,5,7,9</sub> |  | 2.4<br><sub>-,-,1,1,3</sub> |  | 1.2<br><sub>-,-,3,1,0</sub> |  | 1.0<br><sub>-,-,1,1,1</sub> |  | 0.6 | 0.5 | 0.7 | 11.4 |
| Ryan Conwell | 99% | 17.5<br><sub>20,24,15,13,18</sub> | 7.1<br><sub>9,3,3,8,3</sub> | 5.5 · –<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>2,0,1,1,2</sub> |  | 1.2<br><sub>3,0,4,0,4</sub> |  | 1.1<br><sub>3,1,1,2,1</sub> |  | 0.6 | 0.1 | 0.8 | 9.8 |
| Bobby Portis | 99% | 15.7<br><sub>14,19,19,16,20</sub> | 7.0<br><sub>2,6,8,2,8</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>2,9,4,4,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>2,1,1,1,2</sub> |  | 0.9<br><sub>0,1,2,0,2</sub> |  | 0.4 | 0.3 | 0.5 | 11.8 |
| Nikola Jovic | 91% | 15.5<br><sub>23,25,22,17,18</sub> | 5.8<br><sub>5,15,10,4,5</sub> |  | 2.5<br><sub>5,4,2,2,0</sub> |  | 1.7<br><sub>4,5,4,0,2</sub> |  | 0.8<br><sub>1,3,2,1,1</sub> |  | 0.4 | 0.3 | 0.7 | 10.1 |
| Dru Smith | 64% | 12.8<br><sub>26,-,-,7,24</sub> | 3.5<br><sub>4,-,-,0,7</sub> |  | 1.8<br><sub>2,-,-,0,4</sub> |  | 1.9<br><sub>4,-,-,2,4</sub> |  | 0.2<br><sub>0,-,-,0,1</sub> |  | 1.0 | 0.2 | 0.7 | 7.2 |
| Tim Hardaway Jr. | 58% | 11.8<br><sub>19,16,-,10,10</sub> | 5.4<br><sub>14,4,-,13,6</sub> |  | 1.3<br><sub>5,2,-,2,0</sub> |  | 0.6<br><sub>1,1,-,1,0</sub> |  | 0.7<br><sub>2,0,-,3,2</sub> |  | 0.2 | 0.1 | 0.3 | 7.2 |
| Myron Gardner | 72% | 9.8<br><sub>13,-,5,16,8</sub> | 3.3<br><sub>3,-,2,5,6</sub> |  | 2.0<br><sub>2,-,2,2,1</sub> |  | 0.7<br><sub>1,-,0,1,0</sub> |  | 0.3<br><sub>1,-,0,1,2</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Simone Fontecchio | 58% | 7.3<br><sub>2,-,-,7,4</sub> | 3.2<br><sub>0,-,-,0,0</sub> |  | 1.3<br><sub>0,-,-,2,1</sub> |  | 0.5<br><sub>0,-,-,0,0</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.1 | 0.2 | 4.9 |
| Keshad Johnson | 52% | 5.9<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Nick Richards | 52% | 5.7<br><sub>1,-,-,7,4</sub> | 2.5<br><sub>0,-,-,2,0</sub> |  | 1.8<br><sub>0,-,-,2,1</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.1 | 0.2 | 0.4 | 4.5 |
| Vladislav Goldin | 26% | 5.2<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.3 | 3.6 |
| Tre Donaldson | 43% | 5.1<br><sub>2,-,-,-,-</sub> | 2.5<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.6 | 3.1 |

</details>

<details><summary>if Grayson Allen plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid (CHA) | 99% | 35.0<br><sub>36,43,37,36,34</sub> | 20.0<br><sub>14,28,17,23,31</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 9.2<br><sub>8,8,16,9,10</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>6,3,3,4,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.5<br><sub>3,2,2,6,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.7 | 3.0 | 32.0 |
| Brandon Miller (CHA) | 99% | 33.5<br><sub>17,38,31,39,36</sub> | 23.1<br><sub>7,18,14,35,19</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>5,2,5,3,5</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 3.9<br><sub>4,4,3,3,7</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>1,2,2,4,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.0 | 0.5 | 2.6 | 32.3 |
| Grayson Allen (CHA) | 100% | 29.3<br><sub>36,39,36,8,-</sub> | 15.6<br><sub>28,8,22,0,-</sub> | 12.5 · – | 3.4<br><sub>1,4,6,1,-</sub> | 3.5 | 3.6<br><sub>4,2,4,1,-</sub> |  | 2.5<br><sub>5,0,5,0,-</sub> | 2.5 | 1.1 | 0.2 | 1.6 | 22.5 |
| Dennis Schroder (CHA) | 93% | 28.1<br><sub>23,16,18,26,33</sub> | 11.2<br><sub>6,2,6,19,20</sub> | 12.5 · –<br><sub>o 43% · u 57%</sub> | 3.1<br><sub>1,0,6,3,2</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 4.9<br><sub>6,4,3,4,5</sub> | 5.5<br><sub>o 40% · u 60%</sub> | 1.3<br><sub>2,0,0,3,3</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.8 | 0.2 | 2.1 | 19.1 |
| Ryan Kalkbrenner (CHA) | 99% | 24.3<br><sub>26,17,26,31,26</sub> | 6.7<br><sub>16,4,10,7,3</sub> |  | 7.2<br><sub>13,6,7,9,5</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>1,0,2,6,4</sub> |  | 0.0<br><sub>0,0,0,0,1</sub> |  | 0.5 | 1.4 | 1.2 | 15.8 |
| Christian Anderson (CHA) | 99% | 23.8<br><sub>25,14,18,23,26</sub> | 9.9<br><sub>16,2,7,2,6</sub> |  | 2.7<br><sub>3,3,4,2,1</sub> |  | 3.3<br><sub>4,1,2,6,1</sub> |  | 1.6<br><sub>4,0,2,0,2</sub> |  | 0.7 | 0.2 | 1.4 | 15.9 |
| Grant Williams (CHA) | 98% | 23.5<br><sub>29,13,11,26,24</sub> | 8.5<br><sub>11,5,0,20,3</sub> |  | 3.6<br><sub>4,1,1,1,3</sub> |  | 1.5<br><sub>1,0,0,1,1</sub> |  | 1.3<br><sub>3,1,0,3,1</sub> |  | 0.7 | 0.5 | 1.0 | 13.6 |
| Sion James (CHA) | 72% | 18.3<br><sub>14,-,-,9,20</sub> | 5.1<br><sub>4,-,-,4,15</sub> |  | 2.9<br><sub>2,-,-,1,2</sub> |  | 1.9<br><sub>1,-,-,3,1</sub> |  | 0.6<br><sub>1,-,-,0,3</sub> |  | 0.6 | 0.1 | 0.7 | 9.8 |
| Royce O'Neale (CHA) | 38% | 17.3<br><sub>-,-,-,-,14</sub> | 5.4<br><sub>-,-,-,-,8</sub> |  | 3.0<br><sub>-,-,-,-,0</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.9<br><sub>-,-,-,-,2</sub> |  | 0.5 | 0.2 | 0.6 | 9.4 |
| Hannes Steinbach (CHA) | 64% | 16.4<br><sub>-,-,-,14,16</sub> | 5.6<br><sub>-,-,-,6,6</sub> |  | 5.5<br><sub>-,-,-,4,5</sub> |  | 0.8<br><sub>-,-,-,1,0</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.5 | 0.8 | 11.9 |
| Tidjane Salaun (CHA) | 88% | 15.9<br><sub>18,12,15,15,12</sub> | 5.9<br><sub>12,6,10,6,0</sub> |  | 3.6<br><sub>3,2,2,2,4</sub> |  | 0.8<br><sub>3,1,0,0,2</sub> |  | 0.8<br><sub>4,2,2,2,0</sub> |  | 0.5 | 0.4 | 0.7 | 10.4 |
| Michael Ajayi (CHA) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.8 |
| Kylan Boswell (CHA) | 35% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Liam McNeeley (CHA) | 48% | 7.9<br><sub>-,-,-,1,-</sub> | 3.1<br><sub>-,-,-,0,-</sub> |  | 1.6<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.3 |
| PJ Hall (CHA) | 25% | 7.8<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.6 | 6.1 |
| Bam Adebayo (MIA) | 99% | 33.8<br><sub>36,34,36,28,22</sub> | 19.4<br><sub>18,30,24,4,10</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 8.5<br><sub>10,15,8,6,7</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 3.3<br><sub>4,2,0,7,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.2<br><sub>2,2,0,0,0</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 1.3 | 0.7 | 1.6 | 31.1 |
| Davion Mitchell (MIA) | 91% | 32.7<br><sub>-,32,33,32,20</sub> | 12.8<br><sub>-,9,14,12,4</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>-,4,3,2,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 7.8<br><sub>-,9,9,9,2</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>-,0,1,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.2 | 2.1 | 23.5 |
| Giannis Antetokounmpo (MIA) | 96% | 32.1<br><sub>32,33,29,25,28</sub> | 26.9<br><sub>30,33,24,28,21</sub> | 25.5 · –<br><sub>o 51% · u 49%</sub> | 11.4<br><sub>14,10,9,9,7</sub> | 10.5<br><sub>o 55% · u 45%</sub> | 5.0<br><sub>6,6,4,3,1</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 0.7<br><sub>0,1,1,2,2</sub> |  | 1.0 | 1.1 | 2.8 | 43.2 |
| Pelle Larsson (MIA) | 98% | 25.1<br><sub>26,30,33,24,18</sub> | 10.2<br><sub>18,8,20,11,4</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>3,4,10,0,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>3,0,2,4,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9<br><sub>1,1,2,2,0</sub> |  | 0.7 | 0.2 | 1.2 | 15.6 |
| Klay Thompson (MIA) | 98% | 23.3<br><sub>27,27,30,23,19</sub> | 11.8<br><sub>14,11,18,14,2</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>4,2,1,3,2</sub> |  | 1.6<br><sub>1,1,2,1,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>4,3,4,3,0</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 0.6 | 0.5 | 0.8 | 15.5 |
| Andrew Wiggins (MIA) | 80% | 19.8<br><sub>-,-,18,14,27</sub> | 7.8<br><sub>-,-,5,7,9</sub> |  | 2.4<br><sub>-,-,1,1,3</sub> |  | 1.2<br><sub>-,-,3,1,0</sub> |  | 1.0<br><sub>-,-,1,1,1</sub> |  | 0.6 | 0.5 | 0.7 | 11.3 |
| Ryan Conwell (MIA) | 99% | 17.6<br><sub>20,24,15,13,18</sub> | 7.1<br><sub>9,3,3,8,3</sub> | 5.5 · –<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>2,0,1,1,2</sub> |  | 1.2<br><sub>3,0,4,0,4</sub> |  | 1.1<br><sub>3,1,1,2,1</sub> |  | 0.6 | 0.1 | 0.8 | 9.9 |
| Bobby Portis (MIA) | 99% | 15.7<br><sub>14,19,19,16,20</sub> | 6.9<br><sub>2,6,8,2,8</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>2,9,4,4,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>2,1,1,1,2</sub> |  | 0.9<br><sub>0,1,2,0,2</sub> |  | 0.4 | 0.3 | 0.5 | 11.8 |
| Nikola Jovic (MIA) | 91% | 15.4<br><sub>23,25,22,17,18</sub> | 5.8<br><sub>5,15,10,4,5</sub> |  | 2.5<br><sub>5,4,2,2,0</sub> |  | 1.7<br><sub>4,5,4,0,2</sub> |  | 0.8<br><sub>1,3,2,1,1</sub> |  | 0.4 | 0.3 | 0.7 | 10.0 |
| Dru Smith (MIA) | 64% | 12.8<br><sub>26,-,-,7,24</sub> | 3.5<br><sub>4,-,-,0,7</sub> |  | 1.8<br><sub>2,-,-,0,4</sub> |  | 1.9<br><sub>4,-,-,2,4</sub> |  | 0.2<br><sub>0,-,-,0,1</sub> |  | 1.0 | 0.2 | 0.7 | 7.2 |
| Tim Hardaway Jr. (MIA) | 58% | 11.7<br><sub>19,16,-,10,10</sub> | 5.3<br><sub>14,4,-,13,6</sub> |  | 1.3<br><sub>5,2,-,2,0</sub> |  | 0.6<br><sub>1,1,-,1,0</sub> |  | 0.7<br><sub>2,0,-,3,2</sub> |  | 0.3 | 0.1 | 0.3 | 7.2 |
| Myron Gardner (MIA) | 72% | 9.8<br><sub>13,-,5,16,8</sub> | 3.3<br><sub>3,-,2,5,6</sub> |  | 2.0<br><sub>2,-,2,2,1</sub> |  | 0.7<br><sub>1,-,0,1,0</sub> |  | 0.3<br><sub>1,-,0,1,2</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Simone Fontecchio (MIA) | 58% | 7.3<br><sub>2,-,-,7,4</sub> | 3.2<br><sub>0,-,-,0,0</sub> |  | 1.3<br><sub>0,-,-,2,1</sub> |  | 0.5<br><sub>0,-,-,0,0</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.1 | 0.2 | 4.9 |
| Keshad Johnson (MIA) | 52% | 5.9<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Nick Richards (MIA) | 52% | 5.7<br><sub>1,-,-,7,4</sub> | 2.4<br><sub>0,-,-,2,0</sub> |  | 1.7<br><sub>0,-,-,2,1</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.1 | 0.2 | 0.4 | 4.4 |
| Tre Donaldson (MIA) | 43% | 5.2<br><sub>2,-,-,-,-</sub> | 2.5<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.5 | 3.1 |
| Vladislav Goldin (MIA) | 26% | 5.2<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.3 | 3.6 |

</details>

<details><summary>if Coby White plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid (CHA) | 99% | 35.3<br><sub>36,43,37,36,34</sub> | 19.4<br><sub>14,28,17,23,31</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 9.3<br><sub>8,8,16,9,10</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>6,3,3,4,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.5<br><sub>3,2,2,6,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.7 | 2.8 | 31.6 |
| Brandon Miller (CHA) | 99% | 34.1<br><sub>17,38,31,39,36</sub> | 22.2<br><sub>7,18,14,35,19</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>5,2,5,3,5</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 3.9<br><sub>4,4,3,3,7</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>1,2,2,4,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.0 | 0.5 | 2.5 | 31.4 |
| Dennis Schroder (CHA) | 93% | 28.9<br><sub>23,16,18,26,33</sub> | 10.8<br><sub>6,2,6,19,20</sub> | 12.5 · –<br><sub>o 43% · u 57%</sub> | 3.1<br><sub>1,0,6,3,2</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 4.9<br><sub>6,4,3,4,5</sub> | 5.5<br><sub>o 40% · u 60%</sub> | 1.2<br><sub>2,0,0,3,3</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.1 | 2.0 | 18.8 |
| Coby White (CHA) | 100% | 27.3<br><sub>-,36,25,13,-</sub> | 20.0<br><sub>-,30,18,7,-</sub> |  | 3.2<br><sub>-,1,0,2,-</sub> |  | 4.4<br><sub>-,4,4,3,-</sub> |  | 2.6<br><sub>-,6,2,0,-</sub> |  | 0.7 | 0.2 | 2.5 | 27.6 |
| Ryan Kalkbrenner (CHA) | 99% | 24.4<br><sub>26,17,26,31,26</sub> | 6.5<br><sub>16,4,10,7,3</sub> |  | 7.2<br><sub>13,6,7,9,5</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 1.7<br><sub>1,0,2,6,4</sub> |  | 0.0<br><sub>0,0,0,0,1</sub> |  | 0.5 | 1.4 | 1.1 | 15.4 |
| Christian Anderson (CHA) | 99% | 24.3<br><sub>25,14,18,23,26</sub> | 9.8<br><sub>16,2,7,2,6</sub> |  | 2.7<br><sub>3,3,4,2,1</sub> |  | 3.2<br><sub>4,1,2,6,1</sub> |  | 1.6<br><sub>4,0,2,0,2</sub> |  | 0.7 | 0.3 | 1.4 | 15.7 |
| Grant Williams (CHA) | 98% | 23.5<br><sub>29,13,11,26,24</sub> | 8.2<br><sub>11,5,0,20,3</sub> |  | 3.5<br><sub>4,1,1,1,3</sub> |  | 1.5<br><sub>1,0,0,1,1</sub> |  | 1.2<br><sub>3,1,0,3,1</sub> |  | 0.6 | 0.5 | 1.0 | 13.2 |
| Sion James (CHA) | 72% | 19.0<br><sub>14,-,-,9,20</sub> | 5.0<br><sub>4,-,-,4,15</sub> |  | 3.0<br><sub>2,-,-,1,2</sub> |  | 1.9<br><sub>1,-,-,3,1</sub> |  | 0.6<br><sub>1,-,-,0,3</sub> |  | 0.6 | 0.1 | 0.7 | 9.9 |
| Royce O'Neale (CHA) | 38% | 17.4<br><sub>-,-,-,-,14</sub> | 5.1<br><sub>-,-,-,-,8</sub> |  | 3.0<br><sub>-,-,-,-,0</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> |  | 0.6 | 0.2 | 0.5 | 9.2 |
| Hannes Steinbach (CHA) | 64% | 16.8<br><sub>-,-,-,14,16</sub> | 5.7<br><sub>-,-,-,6,6</sub> |  | 5.6<br><sub>-,-,-,4,5</sub> |  | 0.8<br><sub>-,-,-,1,0</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.5 | 0.8 | 12.1 |
| Tidjane Salaun (CHA) | 88% | 15.9<br><sub>18,12,15,15,12</sub> | 5.6<br><sub>12,6,10,6,0</sub> |  | 3.6<br><sub>3,2,2,2,4</sub> |  | 0.8<br><sub>3,1,0,0,2</sub> |  | 0.8<br><sub>4,2,2,2,0</sub> |  | 0.5 | 0.3 | 0.6 | 10.0 |
| Michael Ajayi (CHA) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Kylan Boswell (CHA) | 35% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| PJ Hall (CHA) | 25% | 8.5<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.4 | 0.6 | 6.4 |
| Liam McNeeley (CHA) | 48% | 7.8<br><sub>-,-,-,1,-</sub> | 2.8<br><sub>-,-,-,0,-</sub> |  | 1.5<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.9 |
| Bam Adebayo (MIA) | 99% | 33.9<br><sub>36,34,36,28,22</sub> | 19.4<br><sub>18,30,24,4,10</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 8.4<br><sub>10,15,8,6,7</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 3.3<br><sub>4,2,0,7,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.2<br><sub>2,2,0,0,0</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 1.3 | 0.7 | 1.6 | 31.2 |
| Davion Mitchell (MIA) | 91% | 32.8<br><sub>-,32,33,32,20</sub> | 12.8<br><sub>-,9,14,12,4</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>-,4,3,2,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 7.8<br><sub>-,9,9,9,2</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>-,0,1,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.2 | 2.1 | 23.5 |
| Giannis Antetokounmpo (MIA) | 96% | 32.0<br><sub>32,33,29,25,28</sub> | 26.9<br><sub>30,33,24,28,21</sub> | 25.5 · –<br><sub>o 51% · u 49%</sub> | 11.4<br><sub>14,10,9,9,7</sub> | 10.5<br><sub>o 55% · u 45%</sub> | 5.0<br><sub>6,6,4,3,1</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 0.7<br><sub>0,1,1,2,2</sub> |  | 1.0 | 1.1 | 2.8 | 43.2 |
| Pelle Larsson (MIA) | 98% | 25.0<br><sub>26,30,33,24,18</sub> | 10.1<br><sub>18,8,20,11,4</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>3,4,10,0,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>3,0,2,4,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9<br><sub>1,1,2,2,0</sub> |  | 0.7 | 0.2 | 1.2 | 15.5 |
| Klay Thompson (MIA) | 98% | 23.4<br><sub>27,27,30,23,19</sub> | 11.8<br><sub>14,11,18,14,2</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>4,2,1,3,2</sub> |  | 1.6<br><sub>1,1,2,1,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>4,3,4,3,0</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 0.6 | 0.5 | 0.8 | 15.5 |
| Andrew Wiggins (MIA) | 80% | 19.9<br><sub>-,-,18,14,27</sub> | 7.8<br><sub>-,-,5,7,9</sub> |  | 2.5<br><sub>-,-,1,1,3</sub> |  | 1.2<br><sub>-,-,3,1,0</sub> |  | 1.0<br><sub>-,-,1,1,1</sub> |  | 0.6 | 0.5 | 0.7 | 11.4 |
| Ryan Conwell (MIA) | 99% | 17.6<br><sub>20,24,15,13,18</sub> | 7.1<br><sub>9,3,3,8,3</sub> | 5.5 · –<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>2,0,1,1,2</sub> |  | 1.2<br><sub>3,0,4,0,4</sub> |  | 1.1<br><sub>3,1,1,2,1</sub> |  | 0.6 | 0.1 | 0.8 | 9.8 |
| Bobby Portis (MIA) | 99% | 15.8<br><sub>14,19,19,16,20</sub> | 7.0<br><sub>2,6,8,2,8</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 4.1<br><sub>2,9,4,4,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>2,1,1,1,2</sub> |  | 0.9<br><sub>0,1,2,0,2</sub> |  | 0.5 | 0.3 | 0.5 | 11.9 |
| Nikola Jovic (MIA) | 91% | 15.4<br><sub>23,25,22,17,18</sub> | 5.8<br><sub>5,15,10,4,5</sub> |  | 2.5<br><sub>5,4,2,2,0</sub> |  | 1.7<br><sub>4,5,4,0,2</sub> |  | 0.8<br><sub>1,3,2,1,1</sub> |  | 0.4 | 0.3 | 0.7 | 10.0 |
| Dru Smith (MIA) | 64% | 12.8<br><sub>26,-,-,7,24</sub> | 3.5<br><sub>4,-,-,0,7</sub> |  | 1.8<br><sub>2,-,-,0,4</sub> |  | 1.9<br><sub>4,-,-,2,4</sub> |  | 0.2<br><sub>0,-,-,0,1</sub> |  | 1.0 | 0.2 | 0.7 | 7.2 |
| Tim Hardaway Jr. (MIA) | 58% | 11.9<br><sub>19,16,-,10,10</sub> | 5.5<br><sub>14,4,-,13,6</sub> |  | 1.3<br><sub>5,2,-,2,0</sub> |  | 0.6<br><sub>1,1,-,1,0</sub> |  | 0.7<br><sub>2,0,-,3,2</sub> |  | 0.3 | 0.1 | 0.3 | 7.3 |
| Myron Gardner (MIA) | 72% | 9.8<br><sub>13,-,5,16,8</sub> | 3.3<br><sub>3,-,2,5,6</sub> |  | 2.0<br><sub>2,-,2,2,1</sub> |  | 0.7<br><sub>1,-,0,1,0</sub> |  | 0.3<br><sub>1,-,0,1,2</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Simone Fontecchio (MIA) | 58% | 7.3<br><sub>2,-,-,7,4</sub> | 3.2<br><sub>0,-,-,0,0</sub> |  | 1.2<br><sub>0,-,-,2,1</sub> |  | 0.5<br><sub>0,-,-,0,0</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.1 | 0.2 | 4.9 |
| Keshad Johnson (MIA) | 52% | 5.9<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Nick Richards (MIA) | 52% | 5.8<br><sub>1,-,-,7,4</sub> | 2.5<br><sub>0,-,-,2,0</sub> |  | 1.7<br><sub>0,-,-,2,1</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.1 | 0.2 | 0.4 | 4.5 |
| Tre Donaldson (MIA) | 43% | 5.1<br><sub>2,-,-,-,-</sub> | 2.5<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.6 | 3.1 |
| Vladislav Goldin (MIA) | 26% | 5.1<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.3 | 3.5 |

</details>

<details><summary>if Moussa Diabate plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid (CHA) | 99% | 35.2<br><sub>36,43,37,36,34</sub> | 21.3<br><sub>14,28,17,23,31</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 9.2<br><sub>8,8,16,9,10</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>6,3,3,4,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>3,2,2,6,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.7 | 3.1 | 33.5 |
| Brandon Miller (CHA) | 99% | 33.6<br><sub>17,38,31,39,36</sub> | 24.4<br><sub>7,18,14,35,19</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>5,2,5,3,5</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 4.1<br><sub>4,4,3,3,7</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>1,2,2,4,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.0 | 0.5 | 2.8 | 33.9 |
| Dennis Schroder (CHA) | 93% | 29.1<br><sub>23,16,18,26,33</sub> | 12.4<br><sub>6,2,6,19,20</sub> | 12.5 · –<br><sub>o 43% · u 57%</sub> | 3.0<br><sub>1,0,6,3,2</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 5.2<br><sub>6,4,3,4,5</sub> | 5.5<br><sub>o 40% · u 60%</sub> | 1.4<br><sub>2,0,0,3,3</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.8 | 0.1 | 2.3 | 20.7 |
| Moussa Diabate (CHA) | 100% | 27.9<br><sub>16,36,21,-,-</sub> | 9.4<br><sub>7,5,3,-,-</sub> |  | 9.9<br><sub>4,9,7,-,-</sub> |  | 2.4<br><sub>0,4,4,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.9 | 0.8 | 1.5 | 21.7 |
| Christian Anderson (CHA) | 99% | 25.1<br><sub>25,14,18,23,26</sub> | 10.9<br><sub>16,2,7,2,6</sub> |  | 2.8<br><sub>3,3,4,2,1</sub> |  | 3.6<br><sub>4,1,2,6,1</sub> |  | 1.8<br><sub>4,0,2,0,2</sub> |  | 0.7 | 0.2 | 1.7 | 17.3 |
| Ryan Kalkbrenner (CHA) | 99% | 24.1<br><sub>26,17,26,31,26</sub> | 7.0<br><sub>16,4,10,7,3</sub> |  | 7.1<br><sub>13,6,7,9,5</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>1,0,2,6,4</sub> |  | 0.0<br><sub>0,0,0,0,1</sub> |  | 0.5 | 1.3 | 1.2 | 15.9 |
| Grant Williams (CHA) | 98% | 22.5<br><sub>29,13,11,26,24</sub> | 8.5<br><sub>11,5,0,20,3</sub> |  | 3.4<br><sub>4,1,1,1,3</sub> |  | 1.5<br><sub>1,0,0,1,1</sub> |  | 1.2<br><sub>3,1,0,3,1</sub> |  | 0.6 | 0.5 | 1.1 | 13.3 |
| Sion James (CHA) | 72% | 19.5<br><sub>14,-,-,9,20</sub> | 5.4<br><sub>4,-,-,4,15</sub> |  | 3.0<br><sub>2,-,-,1,2</sub> |  | 2.1<br><sub>1,-,-,3,1</sub> |  | 0.7<br><sub>1,-,-,0,3</sub> |  | 0.6 | 0.1 | 0.8 | 10.5 |
| Royce O'Neale (CHA) | 38% | 16.5<br><sub>-,-,-,-,14</sub> | 5.1<br><sub>-,-,-,-,8</sub> |  | 2.9<br><sub>-,-,-,-,0</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> |  | 0.5 | 0.2 | 0.6 | 9.0 |
| Hannes Steinbach (CHA) | 64% | 15.5<br><sub>-,-,-,14,16</sub> | 5.3<br><sub>-,-,-,6,6</sub> |  | 5.2<br><sub>-,-,-,4,5</sub> |  | 0.8<br><sub>-,-,-,1,0</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.5 | 0.8 | 11.3 |
| Tidjane Salaun (CHA) | 88% | 14.6<br><sub>18,12,15,15,12</sub> | 5.4<br><sub>12,6,10,6,0</sub> |  | 3.3<br><sub>3,2,2,2,4</sub> |  | 0.8<br><sub>3,1,0,0,2</sub> |  | 0.8<br><sub>4,2,2,2,0</sub> |  | 0.4 | 0.3 | 0.6 | 9.5 |
| Liam McNeeley (CHA) | 48% | 9.4<br><sub>-,-,-,1,-</sub> | 3.6<br><sub>-,-,-,0,-</sub> |  | 1.8<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.5 | 6.1 |
| Michael Ajayi (CHA) | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 6.0 |
| Kylan Boswell (CHA) | 35% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| PJ Hall (CHA) | 25% | 8.4<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.4 | 0.6 | 6.5 |
| Bam Adebayo (MIA) | 99% | 33.8<br><sub>36,34,36,28,22</sub> | 19.2<br><sub>18,30,24,4,10</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 8.4<br><sub>10,15,8,6,7</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 3.3<br><sub>4,2,0,7,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.2<br><sub>2,2,0,0,0</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 1.3 | 0.7 | 1.6 | 31.0 |
| Davion Mitchell (MIA) | 91% | 32.7<br><sub>-,32,33,32,20</sub> | 12.8<br><sub>-,9,14,12,4</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>-,4,3,2,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 7.8<br><sub>-,9,9,9,2</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>-,0,1,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.2 | 2.1 | 23.5 |
| Giannis Antetokounmpo (MIA) | 96% | 32.1<br><sub>32,33,29,25,28</sub> | 26.9<br><sub>30,33,24,28,21</sub> | 25.5 · –<br><sub>o 51% · u 49%</sub> | 11.4<br><sub>14,10,9,9,7</sub> | 10.5<br><sub>o 55% · u 45%</sub> | 5.0<br><sub>6,6,4,3,1</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 0.7<br><sub>0,1,1,2,2</sub> |  | 1.0 | 1.1 | 2.8 | 43.3 |
| Pelle Larsson (MIA) | 98% | 25.1<br><sub>26,30,33,24,18</sub> | 10.1<br><sub>18,8,20,11,4</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>3,4,10,0,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>3,0,2,4,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9<br><sub>1,1,2,2,0</sub> |  | 0.7 | 0.2 | 1.2 | 15.6 |
| Klay Thompson (MIA) | 98% | 23.3<br><sub>27,27,30,23,19</sub> | 11.7<br><sub>14,11,18,14,2</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>4,2,1,3,2</sub> |  | 1.6<br><sub>1,1,2,1,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>4,3,4,3,0</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 0.6 | 0.5 | 0.8 | 15.4 |
| Andrew Wiggins (MIA) | 80% | 19.9<br><sub>-,-,18,14,27</sub> | 7.7<br><sub>-,-,5,7,9</sub> |  | 2.4<br><sub>-,-,1,1,3</sub> |  | 1.2<br><sub>-,-,3,1,0</sub> |  | 1.0<br><sub>-,-,1,1,1</sub> |  | 0.6 | 0.5 | 0.7 | 11.3 |
| Ryan Conwell (MIA) | 99% | 17.6<br><sub>20,24,15,13,18</sub> | 7.1<br><sub>9,3,3,8,3</sub> | 5.5 · –<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>2,0,1,1,2</sub> |  | 1.2<br><sub>3,0,4,0,4</sub> |  | 1.1<br><sub>3,1,1,2,1</sub> |  | 0.6 | 0.1 | 0.8 | 9.9 |
| Bobby Portis (MIA) | 99% | 15.7<br><sub>14,19,19,16,20</sub> | 7.0<br><sub>2,6,8,2,8</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>2,9,4,4,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>2,1,1,1,2</sub> |  | 0.9<br><sub>0,1,2,0,2</sub> |  | 0.4 | 0.3 | 0.5 | 11.8 |
| Nikola Jovic (MIA) | 91% | 15.4<br><sub>23,25,22,17,18</sub> | 5.8<br><sub>5,15,10,4,5</sub> |  | 2.5<br><sub>5,4,2,2,0</sub> |  | 1.7<br><sub>4,5,4,0,2</sub> |  | 0.8<br><sub>1,3,2,1,1</sub> |  | 0.4 | 0.3 | 0.7 | 10.0 |
| Dru Smith (MIA) | 64% | 12.8<br><sub>26,-,-,7,24</sub> | 3.5<br><sub>4,-,-,0,7</sub> |  | 1.8<br><sub>2,-,-,0,4</sub> |  | 1.9<br><sub>4,-,-,2,4</sub> |  | 0.2<br><sub>0,-,-,0,1</sub> |  | 1.0 | 0.2 | 0.7 | 7.2 |
| Tim Hardaway Jr. (MIA) | 58% | 11.8<br><sub>19,16,-,10,10</sub> | 5.5<br><sub>14,4,-,13,6</sub> |  | 1.3<br><sub>5,2,-,2,0</sub> |  | 0.6<br><sub>1,1,-,1,0</sub> |  | 0.7<br><sub>2,0,-,3,2</sub> |  | 0.3 | 0.1 | 0.3 | 7.3 |
| Myron Gardner (MIA) | 72% | 9.8<br><sub>13,-,5,16,8</sub> | 3.3<br><sub>3,-,2,5,6</sub> |  | 2.0<br><sub>2,-,2,2,1</sub> |  | 0.6<br><sub>1,-,0,1,0</sub> |  | 0.3<br><sub>1,-,0,1,2</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Simone Fontecchio (MIA) | 58% | 7.3<br><sub>2,-,-,7,4</sub> | 3.2<br><sub>0,-,-,0,0</sub> |  | 1.2<br><sub>0,-,-,2,1</sub> |  | 0.5<br><sub>0,-,-,0,0</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.1 | 0.2 | 4.9 |
| Keshad Johnson (MIA) | 52% | 6.0<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Nick Richards (MIA) | 52% | 5.6<br><sub>1,-,-,7,4</sub> | 2.4<br><sub>0,-,-,2,0</sub> |  | 1.7<br><sub>0,-,-,2,1</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.1 | 0.2 | 0.4 | 4.3 |
| Tre Donaldson (MIA) | 43% | 5.2<br><sub>2,-,-,-,-</sub> | 2.6<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.6 | 3.2 |
| Vladislav Goldin (MIA) | 26% | 5.2<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.3 | 3.6 |

</details>


### BKN @ NYK
Out: Mohamed Diawara (NYK), Miles McBride (NYK), Nolan Traore (BKN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trey Murphy III 3PM under 2.5 | BKN @ NYK | draftkings | 1.97 | 1.97 | 1.61 | 62.3% | 47.4% | 50.8% | +0.1% | +22.8% | 0.0% |
| Trey Murphy III AST under 2.5 | BKN @ NYK | draftkings | 1.94 | 1.94 | 1.59 | 63.1% | 48.1% | 51.5% | +0.0% | +22.6% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 106.6–113.1 | BKN 32% | 3.14 / 1.47 | NYK -6.5 | 219.5 | NYK -11.5 covers 36%; o212.5 65% |
| Expected (weighted by chance each plays) | 106.2–113.5 | BKN 30% | 3.37 / 1.42 | NYK -7.5 | 219.5 | NYK -11.5 covers 38%; o212.5 65% |
| if Landry Shamet plays | 105.9–113.7 | BKN 29% | 3.50 / 1.40 | NYK -7.5 | 219.5 | NYK -11.5 covers 39%; o212.5 65% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Landry Shamet (NYK) | Questionable | 55% | 23.6 | 9.7 | 2.0 | 1.5 | 1.8 | 0.7 | 0.1 | 0.7 | 13.3 | full tables below |

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 30.9<br><sub>37,38,22,39,39</sub> | 18.0<br><sub>24,15,10,19,33</sub> | 21.5 · –<br><sub>o 45% · u 55%</sub> | 6.2<br><sub>9,8,5,14,9</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>3,8,1,5,3</sub> | 4.5<br><sub>o 39% · u 61%</sub> | 1.4<br><sub>3,2,1,0,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.2 | 2.9 | 27.6 |
| Trey Murphy III | 99% | 29.6<br><sub>35,33,-,35,35</sub> | 14.4<br><sub>13,22,-,13,27</sub> | 17.5 · –<br><sub>o 43% · u 57%</sub> | 4.0<br><sub>5,0,-,7,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>2,2,-,1,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>3,5,-,3,4</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.4 | 1.3 | 20.6 |
| Mikel Brown Jr. | 99% | 26.1<br><sub>32,32,-,36,31</sub> | 13.9<br><sub>20,20,-,12,23</sub> | 17.5 · –<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>2,8,-,1,6</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>4,4,-,5,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>4,4,-,2,5</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.7 | 0.1 | 2.0 | 19.5 |
| Day'Ron Sharpe | 99% | 23.5<br><sub>27,27,-,24,29</sub> | 8.9<br><sub>9,11,-,7,6</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 7.0<br><sub>13,6,-,7,8</sub> | 8.5<br><sub>o 43% · u 57%</sub> | 2.8<br><sub>4,2,-,2,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 0.3<br><sub>0,1,-,0,0</sub> |  | 1.0 | 0.9 | 1.6 | 18.7 |
| Danny Wolf | 98% | 21.0<br><sub>20,21,25,22,29</sub> | 7.8<br><sub>5,5,8,7,0</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>7,3,10,4,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>2,1,3,0,2</sub> |  | 1.1<br><sub>1,1,2,1,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.4 | 0.5 | 1.1 | 13.9 |
| Egor Demin | 99% | 17.9<br><sub>-,25,30,21,17</sub> | 8.9<br><sub>-,17,19,11,9</sub> |  | 1.9<br><sub>-,6,2,2,0</sub> |  | 2.1<br><sub>-,4,2,0,2</sub> |  | 1.2<br><sub>-,5,3,3,1</sub> |  | 0.6 | 0.3 | 1.4 | 12.8 |
| Tyler Bilodeau | 64% | 15.3<br><sub>-,-,32,17,23</sub> | 5.8<br><sub>-,-,19,6,9</sub> |  | 2.9<br><sub>-,-,6,3,5</sub> |  | 0.9<br><sub>-,-,4,0,1</sub> |  | 0.8<br><sub>-,-,4,2,2</sub> |  | 0.3 | 0.3 | 0.7 | 9.6 |
| Noah Clowney | 99% | 13.6<br><sub>27,9,24,4,9</sub> | 5.3<br><sub>6,0,7,0,0</sub> |  | 2.1<br><sub>7,1,4,3,0</sub> |  | 0.7<br><sub>3,0,4,0,0</sub> |  | 0.7<br><sub>1,0,1,0,0</sub> |  | 0.3 | 0.4 | 0.6 | 8.1 |
| Grant Nelson | 98% | 12.3<br><sub>15,9,24,13,15</sub> | 2.9<br><sub>4,4,4,3,1</sub> |  | 2.4<br><sub>3,1,2,2,6</sub> |  | 1.9<br><sub>3,1,7,2,2</sub> |  | 0.0<br><sub>1,0,0,0,0</sub> |  | 0.3 | 0.6 | 0.6 | 7.2 |
| Jordan Poole | 98% | 11.3<br><sub>20,16,18,9,4</sub> | 6.0<br><sub>8,3,17,5,2</sub> |  | 1.0<br><sub>2,1,3,1,0</sub> |  | 1.2<br><sub>0,1,2,2,0</sub> |  | 0.7<br><sub>2,1,2,1,0</sub> |  | 0.3 | 0.1 | 0.9 | 8.3 |
| Moritz Wagner | 98% | 9.8<br><sub>6,13,17,11,4</sub> | 5.4<br><sub>2,5,9,4,0</sub> |  | 2.2<br><sub>1,6,5,2,1</sub> |  | 1.0<br><sub>0,4,3,2,2</sub> |  | 0.5<br><sub>0,0,2,0,0</sub> |  | 0.3 | 0.1 | 0.7 | 8.7 |
| Keon Ellis | 63% | 9.7<br><sub>21,18,22,-,-</sub> | 2.8<br><sub>6,3,13,-,-</sub> |  | 0.9<br><sub>2,0,2,-,-</sub> |  | 0.6<br><sub>4,0,0,-,-</sub> |  | 0.3<br><sub>2,0,1,-,-</sub> |  | 0.4 | 0.2 | 0.3 | 4.3 |
| Ben Saraf | 48% | 8.8<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 1.0 | 5.8 |
| Joshua Jefferson | 80% | 8.4<br><sub>-,-,26,8,5</sub> | 2.9<br><sub>-,-,6,3,3</sub> |  | 1.8<br><sub>-,-,9,1,1</sub> |  | 0.4<br><sub>-,-,1,1,0</sub> |  | 0.3<br><sub>-,-,1,1,1</sub> |  | 0.3 | 0.2 | 0.4 | 5.1 |
| Josh Minott | 23% | 7.3<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.4 |
| Drake Powell | 48% | 6.9<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.2 |
| Chaney Johnson | 52% | 6.5<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.4 |

</details>

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 99% | 35.3<br><sub>39,37,-,38,38</sub> | 26.7<br><sub>25,28,-,29,32</sub> | 24.5 · –<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>1,1,-,2,7</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 6.7<br><sub>12,4,-,7,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>1,2,-,2,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.2 | 2.6 | 36.3 |
| Mikal Bridges | 99% | 33.9<br><sub>32,35,36,40,38</sub> | 14.0<br><sub>5,18,14,27,0</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>1,5,6,1,6</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>3,4,5,4,5</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>1,4,2,7,0</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.2 | 0.6 | 1.2 | 21.6 |
| Karl-Anthony Towns | 99% | 32.9<br><sub>36,33,36,38,35</sub> | 20.0<br><sub>16,23,22,22,15</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 12.7<br><sub>11,15,19,15,11</sub> | 12.5<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>4,4,6,3,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>1,2,2,0,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.8 | 2.7 | 36.8 |
| OG Anunoby | 99% | 32.8<br><sub>34,33,34,31,36</sub> | 16.3<br><sub>20,10,15,12,8</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 5.0<br><sub>10,2,5,4,6</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>2,2,3,3,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 2.2<br><sub>2,1,3,2,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.4 | 0.8 | 1.5 | 23.6 |
| Josh Hart | 99% | 32.7<br><sub>35,32,35,41,33</sub> | 10.5<br><sub>18,5,9,11,17</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 6.8<br><sub>4,7,8,7,10</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 5.3<br><sub>2,8,4,9,3</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.5<br><sub>5,1,2,1,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.3 | 1.5 | 22.6 |
| Jose Alvarado | 91% | 19.5<br><sub>1,17,29,16,24</sub> | 7.4<br><sub>0,8,10,6,9</sub> |  | 2.0<br><sub>0,1,3,1,3</sub> |  | 2.7<br><sub>0,1,5,0,1</sub> |  | 1.1<br><sub>0,2,2,2,1</sub> |  | 0.9 | 0.2 | 1.0 | 12.2 |
| Jordan Clarkson | 80% | 15.2<br><sub>-,-,-,-,15</sub> | 7.0<br><sub>-,-,-,-,4</sub> |  | 2.0<br><sub>-,-,-,-,2</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.8 | 10.1 |
| Tyler Kolek | 88% | 12.8<br><sub>9,17,20,10,2</sub> | 4.6<br><sub>2,6,13,0,0</sub> |  | 1.6<br><sub>0,2,1,2,1</sub> |  | 3.2<br><sub>3,4,2,2,1</sub> |  | 0.5<br><sub>0,2,3,0,0</sub> |  | 0.5 | 0.1 | 0.7 | 9.3 |
| Pacome Dadiet | 76% | 12.2<br><sub>-,4,14,17,10</sub> | 4.5<br><sub>-,0,12,2,4</sub> |  | 1.6<br><sub>-,0,0,1,1</sub> |  | 0.8<br><sub>-,0,1,1,0</sub> |  | 0.5<br><sub>-,0,3,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 6.9 |
| James Wiseman | 91% | 12.0<br><sub>12,15,12,8,10</sub> | 4.2<br><sub>4,4,2,5,2</sub> |  | 3.9<br><sub>6,8,2,2,2</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.6 | 0.7 | 8.6 |
| Andre Drummond | 52% | 9.4<br><sub>-,-,-,2,-</sub> | 2.9<br><sub>-,-,-,0,-</sub> |  | 3.9<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.4 | 0.5 | 7.2 |
| Dalton Knecht | 52% | 8.8<br><sub>12,17,17,-,-</sub> | 3.5<br><sub>7,3,3,-,-</sub> |  | 1.4<br><sub>1,3,3,-,-</sub> |  | 0.5<br><sub>0,0,0,-,-</sub> |  | 0.4<br><sub>1,1,1,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.4 |
| Jaden Akins | 38% | 6.6<br><sub>-,-,6,-,-</sub> | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 0.9 |
| Tyler Nickel | 67% | 5.8<br><sub>1,-,-,-,-</sub> | 2.7<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.3 |

</details>

<details><summary>if Landry Shamet plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle (BKN) | 99% | 30.8<br><sub>37,38,22,39,39</sub> | 17.9<br><sub>24,15,10,19,33</sub> | 21.5 · –<br><sub>o 45% · u 55%</sub> | 6.1<br><sub>9,8,5,14,9</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>3,8,1,5,3</sub> | 4.5<br><sub>o 39% · u 61%</sub> | 1.4<br><sub>3,2,1,0,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.2 | 2.9 | 27.5 |
| Trey Murphy III (BKN) | 99% | 29.5<br><sub>35,33,-,35,35</sub> | 14.4<br><sub>13,22,-,13,27</sub> | 17.5 · –<br><sub>o 43% · u 57%</sub> | 4.0<br><sub>5,0,-,7,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>2,2,-,1,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>3,5,-,3,4</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.4 | 1.3 | 20.6 |
| Mikel Brown Jr. (BKN) | 99% | 26.0<br><sub>32,32,-,36,31</sub> | 13.8<br><sub>20,20,-,12,23</sub> | 17.5 · –<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>2,8,-,1,6</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>4,4,-,5,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>4,4,-,2,5</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.7 | 0.1 | 2.0 | 19.4 |
| Day'Ron Sharpe (BKN) | 99% | 23.5<br><sub>27,27,-,24,29</sub> | 8.8<br><sub>9,11,-,7,6</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 7.0<br><sub>13,6,-,7,8</sub> | 8.5<br><sub>o 43% · u 57%</sub> | 2.9<br><sub>4,2,-,2,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 0.3<br><sub>0,1,-,0,0</sub> |  | 0.9 | 0.9 | 1.6 | 18.7 |
| Danny Wolf (BKN) | 98% | 21.1<br><sub>20,21,25,22,29</sub> | 7.9<br><sub>5,5,8,7,0</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>7,3,10,4,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>2,1,3,0,2</sub> |  | 1.2<br><sub>1,1,2,1,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.4 | 0.5 | 1.1 | 13.9 |
| Egor Demin (BKN) | 99% | 18.1<br><sub>-,25,30,21,17</sub> | 9.0<br><sub>-,17,19,11,9</sub> |  | 1.9<br><sub>-,6,2,2,0</sub> |  | 2.1<br><sub>-,4,2,0,2</sub> |  | 1.2<br><sub>-,5,3,3,1</sub> |  | 0.6 | 0.3 | 1.4 | 13.0 |
| Tyler Bilodeau (BKN) | 64% | 15.2<br><sub>-,-,32,17,23</sub> | 5.7<br><sub>-,-,19,6,9</sub> |  | 2.9<br><sub>-,-,6,3,5</sub> |  | 0.8<br><sub>-,-,4,0,1</sub> |  | 0.7<br><sub>-,-,4,2,2</sub> |  | 0.3 | 0.3 | 0.7 | 9.4 |
| Noah Clowney (BKN) | 99% | 13.6<br><sub>27,9,24,4,9</sub> | 5.2<br><sub>6,0,7,0,0</sub> |  | 2.1<br><sub>7,1,4,3,0</sub> |  | 0.7<br><sub>3,0,4,0,0</sub> |  | 0.6<br><sub>1,0,1,0,0</sub> |  | 0.3 | 0.3 | 0.6 | 8.1 |
| Grant Nelson (BKN) | 98% | 12.3<br><sub>15,9,24,13,15</sub> | 2.9<br><sub>4,4,4,3,1</sub> |  | 2.4<br><sub>3,1,2,2,6</sub> |  | 1.9<br><sub>3,1,7,2,2</sub> |  | 0.0<br><sub>1,0,0,0,0</sub> |  | 0.3 | 0.6 | 0.6 | 7.2 |
| Jordan Poole (BKN) | 98% | 11.3<br><sub>20,16,18,9,4</sub> | 5.9<br><sub>8,3,17,5,2</sub> |  | 1.0<br><sub>2,1,3,1,0</sub> |  | 1.2<br><sub>0,1,2,2,0</sub> |  | 0.7<br><sub>2,1,2,1,0</sub> |  | 0.3 | 0.1 | 0.9 | 8.2 |
| Moritz Wagner (BKN) | 98% | 9.8<br><sub>6,13,17,11,4</sub> | 5.4<br><sub>2,5,9,4,0</sub> |  | 2.2<br><sub>1,6,5,2,1</sub> |  | 1.0<br><sub>0,4,3,2,2</sub> |  | 0.5<br><sub>0,0,2,0,0</sub> |  | 0.3 | 0.1 | 0.7 | 8.6 |
| Keon Ellis (BKN) | 63% | 9.7<br><sub>21,18,22,-,-</sub> | 2.8<br><sub>6,3,13,-,-</sub> |  | 0.9<br><sub>2,0,2,-,-</sub> |  | 0.6<br><sub>4,0,0,-,-</sub> |  | 0.2<br><sub>2,0,1,-,-</sub> |  | 0.5 | 0.2 | 0.3 | 4.3 |
| Ben Saraf (BKN) | 48% | 8.8<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 1.0 | 5.8 |
| Joshua Jefferson (BKN) | 80% | 8.4<br><sub>-,-,26,8,5</sub> | 2.9<br><sub>-,-,6,3,3</sub> |  | 1.7<br><sub>-,-,9,1,1</sub> |  | 0.4<br><sub>-,-,1,1,0</sub> |  | 0.3<br><sub>-,-,1,1,1</sub> |  | 0.3 | 0.2 | 0.4 | 5.0 |
| Josh Minott (BKN) | 23% | 7.2<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.4 |
| Drake Powell (BKN) | 48% | 7.0<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.2 |
| Chaney Johnson (BKN) | 52% | 6.5<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.5 |
| Jalen Brunson (NYK) | 99% | 32.3<br><sub>39,37,-,38,38</sub> | 24.2<br><sub>25,28,-,29,32</sub> | 24.5 · –<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>1,1,-,2,7</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 6.3<br><sub>12,4,-,7,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>1,2,-,2,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.2 | 2.3 | 33.3 |
| Mikal Bridges (NYK) | 99% | 30.5<br><sub>32,35,36,40,38</sub> | 12.6<br><sub>5,18,14,27,0</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>1,5,6,1,6</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>3,4,5,4,5</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>1,4,2,7,0</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.5 | 1.1 | 19.6 |
| Karl-Anthony Towns (NYK) | 99% | 29.5<br><sub>36,33,36,38,35</sub> | 18.8<br><sub>16,23,22,22,15</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 11.8<br><sub>11,15,19,15,11</sub> | 12.5<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>4,4,6,3,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>1,2,2,0,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.7 | 2.4 | 34.2 |
| OG Anunoby (NYK) | 99% | 29.4<br><sub>34,33,34,31,36</sub> | 15.2<br><sub>20,10,15,12,8</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>10,2,5,4,6</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>2,2,3,3,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.9<br><sub>2,1,3,2,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.3 | 0.7 | 1.3 | 21.8 |
| Josh Hart (NYK) | 99% | 29.0<br><sub>35,32,35,41,33</sub> | 9.5<br><sub>18,5,9,11,17</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 6.2<br><sub>4,7,8,7,10</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 4.8<br><sub>2,8,4,9,3</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.3<br><sub>5,1,2,1,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.3 | 1.3 | 20.5 |
| Landry Shamet (NYK) | 100% | 23.6<br><sub>29,-,-,-,-</sub> | 9.7<br><sub>17,-,-,-,-</sub> |  | 2.0<br><sub>3,-,-,-,-</sub> |  | 1.5<br><sub>1,-,-,-,-</sub> |  | 1.8<br><sub>4,-,-,-,-</sub> |  | 0.7 | 0.1 | 0.7 | 13.3 |
| Jose Alvarado (NYK) | 91% | 17.3<br><sub>1,17,29,16,24</sub> | 6.9<br><sub>0,8,10,6,9</sub> |  | 1.9<br><sub>0,1,3,1,3</sub> |  | 2.6<br><sub>0,1,5,0,1</sub> |  | 1.0<br><sub>0,2,2,2,1</sub> |  | 0.8 | 0.2 | 0.9 | 11.3 |
| Jordan Clarkson (NYK) | 80% | 13.0<br><sub>-,-,-,-,15</sub> | 6.4<br><sub>-,-,-,-,4</sub> |  | 1.8<br><sub>-,-,-,-,2</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 9.2 |
| Pacome Dadiet (NYK) | 76% | 11.2<br><sub>-,4,14,17,10</sub> | 4.5<br><sub>-,0,12,2,4</sub> |  | 1.5<br><sub>-,0,0,1,1</sub> |  | 0.8<br><sub>-,0,1,1,0</sub> |  | 0.5<br><sub>-,0,3,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 6.7 |
| James Wiseman (NYK) | 91% | 11.2<br><sub>12,15,12,8,10</sub> | 4.1<br><sub>4,4,2,5,2</sub> |  | 3.7<br><sub>6,8,2,2,2</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.6 | 0.7 | 8.4 |
| Tyler Kolek (NYK) | 88% | 10.9<br><sub>9,17,20,10,2</sub> | 4.2<br><sub>2,6,13,0,0</sub> |  | 1.4<br><sub>0,2,1,2,1</sub> |  | 3.1<br><sub>3,4,2,2,1</sub> |  | 0.4<br><sub>0,2,3,0,0</sub> |  | 0.4 | 0.1 | 0.7 | 8.7 |
| Andre Drummond (NYK) | 52% | 8.1<br><sub>-,-,-,2,-</sub> | 2.5<br><sub>-,-,-,0,-</sub> |  | 3.5<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.4 | 0.5 | 6.5 |
| Dalton Knecht (NYK) | 52% | 7.7<br><sub>12,17,17,-,-</sub> | 3.4<br><sub>7,3,3,-,-</sub> |  | 1.3<br><sub>1,3,3,-,-</sub> |  | 0.4<br><sub>0,0,0,-,-</sub> |  | 0.3<br><sub>1,1,1,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.1 |
| Jaden Akins (NYK) | 38% | 6.0<br><sub>-,-,6,-,-</sub> | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 0.8 |
| Tyler Nickel (NYK) | 67% | 5.7<br><sub>1,-,-,-,-</sub> | 2.6<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.2 |

</details>


### MIL @ ORL
Out: Paolo Banchero (ORL), Goga Bitadze (ORL), Jonathan Isaac (ORL), Noah Penda (ORL), Franz Wagner (ORL), Ousmane Dieng (MIL), Jaime Jaquez Jr. (MIL), Kam Jones (MIL), Kyle Kuzma (MIL), Myles Turner (MIL)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 103.3–111.9 | MIL 27% | 3.68 / 1.37 | ORL -8.5 | 214.5 | ORL -8.5 covers 50%; o220.5 38% |
| Expected (weighted by chance each plays) | 103.3–112.2 | MIL 27% | 3.76 / 1.36 | ORL -8.5 | 215.5 | ORL -8.5 covers 51%; o220.5 39% |
| if Kel'el Ware plays | 103.0–111.9 | MIL 27% | 3.77 / 1.36 | ORL -8.5 | 214.5 | ORL -8.5 covers 51%; o220.5 38% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kel'el Ware (MIL) | Questionable | 55% | 30.5 | 14.8 | 10.1 | 2.2 | 1.3 | 1.0 | 1.5 | 1.9 | 27.0 | full tables below |
| Jase Richardson (ORL) | Day-To-Day | 70% | 14.0 | 5.3 | 1.5 | 1.7 | 0.5 | 0.7 | 0.2 | 0.6 | 8.5 | small |
| Kevin Porter Jr. (ORL) | Day-To-Day | 70% | 17.5 | 9.5 | 3.1 | 3.4 | 0.6 | 1.0 | 0.2 | 1.6 | 15.9 | small |

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brayden Burries | 99% | 33.6<br><sub>27,38,33,33,36</sub> | 17.3<br><sub>18,16,4,18,15</sub> |  | 6.6<br><sub>3,8,6,5,7</sub> |  | 4.4<br><sub>6,4,4,1,2</sub> |  | 1.6<br><sub>1,1,0,3,1</sub> |  | 1.6 | 0.3 | 2.3 | 28.3 |
| Ryan Rollins | 99% | 32.7<br><sub>23,33,29,33,37</sub> | 18.9<br><sub>16,19,24,20,21</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 4.8<br><sub>3,5,7,3,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 6.1<br><sub>4,7,5,6,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>1,3,4,2,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.7 | 0.4 | 3.6 | 29.7 |
| Tyler Herro | 76% | 31.4<br><sub>28,-,-,-,-</sub> | 20.9<br><sub>15,-,-,-,-</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>2,-,-,-,-</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 5.1<br><sub>1,-,-,-,-</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>3,-,-,-,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.2 | 3.1 | 30.0 |
| Pete Nance | 98% | 28.9<br><sub>30,16,20,30,26</sub> | 9.1<br><sub>7,2,4,5,4</sub> |  | 3.8<br><sub>5,2,1,3,3</sub> |  | 2.1<br><sub>0,1,1,2,1</sub> |  | 1.3<br><sub>2,0,0,0,1</sub> |  | 0.7 | 0.5 | 1.1 | 15.0 |
| AJ Green | 97% | 28.2<br><sub>16,21,19,31,32</sub> | 11.3<br><sub>8,6,1,15,12</sub> |  | 3.0<br><sub>5,1,4,4,5</sub> |  | 2.0<br><sub>1,3,1,1,2</sub> |  | 2.2<br><sub>2,2,0,5,3</sub> |  | 0.6 | 0.1 | 1.1 | 16.4 |
| Nate Ament | 99% | 27.2<br><sub>-,-,-,19,-</sub> | 9.9<br><sub>-,-,-,4,-</sub> |  | 4.1<br><sub>-,-,-,1,-</sub> |  | 1.4<br><sub>-,-,-,4,-</sub> |  | 1.0<br><sub>-,-,-,0,-</sub> |  | 0.8 | 0.4 | 1.5 | 15.4 |
| Jericho Sims | 63% | 19.6<br><sub>21,-,-,20,14</sub> | 3.8<br><sub>4,-,-,6,2</sub> |  | 5.1<br><sub>7,-,-,8,1</sub> |  | 1.7<br><sub>3,-,-,0,2</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.3 | 1.0 | 10.7 |
| Caris LeVert | 66% | 19.5<br><sub>21,-,-,-,-</sub> | 6.0<br><sub>5,-,-,-,-</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>3,-,-,-,-</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>1,-,-,-,-</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.9 | 0.5 | 1.0 | 10.3 |
| Kasparas Jakucionis | 58% | 18.3<br><sub>-,19,14,-,-</sub> | 8.1<br><sub>-,8,1,-,-</sub> |  | 2.6<br><sub>-,3,4,-,-</sub> |  | 3.0<br><sub>-,1,1,-,-</sub> |  | 0.8<br><sub>-,0,0,-,-</sub> |  | 0.6 | 0.1 | 1.4 | 13.7 |
| Bogoljub Markovic | 52% | 13.6<br><sub>-,-,-,1,7</sub> | 8.8<br><sub>-,-,-,0,0</sub> |  | 3.2<br><sub>-,-,-,1,1</sub> |  | 0.7<br><sub>-,-,-,0,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.5 | 0.7 | 12.6 |
| Cormac Ryan | 58% | 13.3<br><sub>7,-,14,1,-</sub> | 6.0<br><sub>7,-,5,0,-</sub> |  | 1.7<br><sub>0,-,2,0,-</sub> |  | 1.0<br><sub>0,-,1,0,-</sub> |  | 0.8<br><sub>2,-,1,0,-</sub> |  | 0.6 | 0.2 | 0.7 | 8.7 |

</details>

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Desmond Bane | 99% | 35.7<br><sub>37,35,27,39,38</sub> | 24.4<br><sub>12,22,30,28,29</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>5,2,2,3,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.5<br><sub>4,4,2,4,6</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.5<br><sub>2,5,7,4,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.5 | 2.1 | 33.1 |
| Tristan da Silva | 98% | 34.7<br><sub>33,36,31,39,35</sub> | 16.5<br><sub>12,17,13,10,17</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>4,4,4,6,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>1,2,2,3,0</sub> |  | 3.2<br><sub>3,3,3,2,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.2 | 1.5 | 23.6 |
| Anthony Black | 99% | 34.3<br><sub>33,26,28,34,37</sub> | 17.3<br><sub>9,4,11,19,18</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>5,5,5,3,7</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 5.8<br><sub>5,4,4,3,6</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>1,0,1,3,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.6 | 0.8 | 2.5 | 28.3 |
| Wendell Carter Jr. | 99% | 33.2<br><sub>-,35,26,35,36</sub> | 13.3<br><sub>-,7,15,10,7</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 9.3<br><sub>-,10,7,3,12</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>-,2,2,2,4</sub> |  | 1.0<br><sub>-,1,0,1,1</sub> |  | 0.9 | 0.8 | 1.4 | 24.9 |
| Jalen Suggs | 99% | 32.7<br><sub>36,32,25,35,33</sub> | 19.1<br><sub>45,21,22,15,8</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>7,9,2,7,7</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 6.6<br><sub>7,3,11,9,3</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>3,2,2,3,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.7 | 0.5 | 3.0 | 31.4 |
| Nikola Vucevic | 96% | 27.2<br><sub>33,31,26,25,28</sub> | 12.2<br><sub>6,3,18,16,7</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 8.8<br><sub>11,9,7,8,12</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>2,6,3,1,4</sub> |  | 1.4<br><sub>0,1,2,3,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.6 | 0.6 | 1.0 | 24.2 |
| Jevon Carter | 88% | 18.0<br><sub>17,-,17,4,17</sub> | 6.4<br><sub>2,-,0,0,0</sub> |  | 1.7<br><sub>0,-,4,0,1</sub> |  | 2.1<br><sub>1,-,1,2,0</sub> |  | 1.2<br><sub>0,-,0,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 10.2 |
| Jamal Cain | 67% | 15.1<br><sub>-,-,6,1,11</sub> | 5.8<br><sub>-,-,5,0,5</sub> |  | 3.4<br><sub>-,-,5,1,5</sub> |  | 0.7<br><sub>-,-,0,0,1</sub> |  | 0.7<br><sub>-,-,1,0,1</sub> |  | 0.4 | 0.3 | 0.6 | 9.9 |
| Colin Castleton | 52% | 12.2<br><sub>-,-,17,12,-</sub> | 3.9<br><sub>-,-,2,6,-</sub> |  | 3.9<br><sub>-,-,3,6,-</sub> |  | 0.8<br><sub>-,-,1,1,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.3 | 0.6 | 8.6 |
| Alex Morales | 52% | 11.7<br><sub>-,-,6,1,-</sub> | 2.8<br><sub>-,-,5,0,-</sub> |  | 2.0<br><sub>-,-,0,0,-</sub> |  | 1.0<br><sub>-,-,1,0,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.8 |

</details>

<details><summary>if Kel'el Ware plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brayden Burries (MIL) | 99% | 32.5<br><sub>27,38,33,33,36</sub> | 15.6<br><sub>18,16,4,18,15</sub> |  | 6.3<br><sub>3,8,6,5,7</sub> |  | 4.1<br><sub>6,4,4,1,2</sub> |  | 1.6<br><sub>1,1,0,3,1</sub> |  | 1.6 | 0.3 | 2.1 | 26.0 |
| Ryan Rollins (MIL) | 99% | 32.0<br><sub>23,33,29,33,37</sub> | 17.2<br><sub>16,19,24,20,21</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 4.7<br><sub>3,5,7,3,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 5.9<br><sub>4,7,5,6,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>1,3,4,2,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.7 | 0.4 | 3.2 | 27.8 |
| Tyler Herro (MIL) | 76% | 30.5<br><sub>28,-,-,-,-</sub> | 19.3<br><sub>15,-,-,-,-</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>2,-,-,-,-</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 4.7<br><sub>1,-,-,-,-</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>3,-,-,-,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.2 | 2.8 | 28.0 |
| Kel'el Ware (MIL) | 100% | 30.5<br><sub>28,36,32,25,33</sub> | 14.8<br><sub>7,27,20,12,19</sub> | 13.5 · – | 10.1<br><sub>9,8,6,10,19</sub> | 9.5 | 2.2<br><sub>3,1,2,2,2</sub> |  | 1.3<br><sub>0,1,2,1,1</sub> | 1.5 | 1.0 | 1.5 | 1.9 | 27.0 |
| Pete Nance (MIL) | 98% | 27.6<br><sub>30,16,20,30,26</sub> | 8.1<br><sub>7,2,4,5,4</sub> |  | 3.5<br><sub>5,2,1,3,3</sub> |  | 1.9<br><sub>0,1,1,2,1</sub> |  | 1.2<br><sub>2,0,0,0,1</sub> |  | 0.7 | 0.5 | 1.0 | 13.5 |
| AJ Green (MIL) | 97% | 25.0<br><sub>16,21,19,31,32</sub> | 9.6<br><sub>8,6,1,15,12</sub> |  | 2.6<br><sub>5,1,4,4,5</sub> |  | 1.8<br><sub>1,3,1,1,2</sub> |  | 1.9<br><sub>2,2,0,5,3</sub> |  | 0.5 | 0.1 | 1.0 | 13.9 |
| Nate Ament (MIL) | 99% | 22.5<br><sub>-,-,-,19,-</sub> | 8.0<br><sub>-,-,-,4,-</sub> |  | 3.3<br><sub>-,-,-,1,-</sub> |  | 1.1<br><sub>-,-,-,4,-</sub> |  | 0.8<br><sub>-,-,-,0,-</sub> |  | 0.7 | 0.3 | 1.2 | 12.4 |
| Caris LeVert (MIL) | 66% | 16.2<br><sub>21,-,-,-,-</sub> | 4.7<br><sub>5,-,-,-,-</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>3,-,-,-,-</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>1,-,-,-,-</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.7 | 0.4 | 0.7 | 8.3 |
| Jericho Sims (MIL) | 63% | 15.9<br><sub>21,-,-,20,14</sub> | 3.2<br><sub>4,-,-,6,2</sub> |  | 4.1<br><sub>7,-,-,8,1</sub> |  | 1.4<br><sub>3,-,-,0,2</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.3 | 0.8 | 8.7 |
| Kasparas Jakucionis (MIL) | 58% | 15.4<br><sub>-,19,14,-,-</sub> | 6.8<br><sub>-,8,1,-,-</sub> |  | 2.2<br><sub>-,3,4,-,-</sub> |  | 2.5<br><sub>-,1,1,-,-</sub> |  | 0.6<br><sub>-,0,0,-,-</sub> |  | 0.5 | 0.1 | 1.3 | 11.5 |
| Cormac Ryan (MIL) | 58% | 11.3<br><sub>7,-,14,1,-</sub> | 5.0<br><sub>7,-,5,0,-</sub> |  | 1.4<br><sub>0,-,2,0,-</sub> |  | 0.8<br><sub>0,-,1,0,-</sub> |  | 0.6<br><sub>2,-,1,0,-</sub> |  | 0.5 | 0.1 | 0.7 | 7.2 |
| Bogoljub Markovic (MIL) | 52% | 9.6<br><sub>-,-,-,1,7</sub> | 5.9<br><sub>-,-,-,0,0</sub> |  | 2.2<br><sub>-,-,-,1,1</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 8.5 |
| Desmond Bane (ORL) | 99% | 35.7<br><sub>37,35,27,39,38</sub> | 24.4<br><sub>12,22,30,28,29</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>5,2,2,3,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.5<br><sub>4,4,2,4,6</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.5<br><sub>2,5,7,4,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.5 | 2.1 | 33.1 |
| Tristan da Silva (ORL) | 98% | 34.7<br><sub>33,36,31,39,35</sub> | 16.5<br><sub>12,17,13,10,17</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>4,4,4,6,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>1,2,2,3,0</sub> |  | 3.2<br><sub>3,3,3,2,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 0.9 | 0.2 | 1.5 | 23.7 |
| Anthony Black (ORL) | 99% | 34.2<br><sub>33,26,28,34,37</sub> | 17.3<br><sub>9,4,11,19,18</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>5,5,5,3,7</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 5.8<br><sub>5,4,4,3,6</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>1,0,1,3,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.6 | 0.8 | 2.5 | 28.3 |
| Wendell Carter Jr. (ORL) | 99% | 33.3<br><sub>-,35,26,35,36</sub> | 13.4<br><sub>-,7,15,10,7</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 9.3<br><sub>-,10,7,3,12</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>-,2,2,2,4</sub> |  | 1.0<br><sub>-,1,0,1,1</sub> |  | 0.9 | 0.8 | 1.4 | 25.0 |
| Jalen Suggs (ORL) | 99% | 32.6<br><sub>36,32,25,35,33</sub> | 19.1<br><sub>45,21,22,15,8</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>7,9,2,7,7</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 6.6<br><sub>7,3,11,9,3</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>3,2,2,3,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.7 | 0.5 | 3.0 | 31.4 |
| Nikola Vucevic (ORL) | 96% | 27.2<br><sub>33,31,26,25,28</sub> | 12.2<br><sub>6,3,18,16,7</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 8.8<br><sub>11,9,7,8,12</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>2,6,3,1,4</sub> |  | 1.4<br><sub>0,1,2,3,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.6 | 0.6 | 1.1 | 24.2 |
| Jevon Carter (ORL) | 88% | 18.1<br><sub>17,-,17,4,17</sub> | 6.3<br><sub>2,-,0,0,0</sub> |  | 1.7<br><sub>0,-,4,0,1</sub> |  | 2.1<br><sub>1,-,1,2,0</sub> |  | 1.2<br><sub>0,-,0,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 10.1 |
| Jamal Cain (ORL) | 67% | 15.0<br><sub>-,-,6,1,11</sub> | 5.8<br><sub>-,-,5,0,5</sub> |  | 3.4<br><sub>-,-,5,1,5</sub> |  | 0.7<br><sub>-,-,0,0,1</sub> |  | 0.7<br><sub>-,-,1,0,1</sub> |  | 0.4 | 0.2 | 0.6 | 9.9 |
| Colin Castleton (ORL) | 52% | 12.1<br><sub>-,-,17,12,-</sub> | 3.9<br><sub>-,-,2,6,-</sub> |  | 3.9<br><sub>-,-,3,6,-</sub> |  | 0.8<br><sub>-,-,1,1,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.3 | 0.6 | 8.6 |
| Alex Morales (ORL) | 52% | 11.6<br><sub>-,-,6,1,-</sub> | 2.8<br><sub>-,-,5,0,-</sub> |  | 2.0<br><sub>-,-,0,0,-</sub> |  | 1.0<br><sub>-,-,1,0,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.4 | 0.1 | 0.5 | 5.8 |

</details>


### UTA @ SAC
Out: Leaky Black (SAC), Jonathan Mogbo (SAC), Keegan Murray (SAC), Ben Simmons (SAC), Josh Green (UTA), Jusuf Nurkic (UTA), Darryn Peterson (UTA)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zach LaVine 3PM over 2.5 (3+) | UTA @ SAC | draftkings | 2.18 | 2.16 | 1.75 | 57.2% | 43.2% | 46.4% | +1.0% | +24.8% | 0.2% |

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 34.4<br><sub>28,27,36,37,35</sub> | 20.6<br><sub>17,9,21,17,17</sub> | 19.5 · –<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>2,1,6,6,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 7.6<br><sub>2,5,12,17,8</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>4,0,2,1,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.2 | 3.3 | 31.9 |
| Lauri Markkanen | 99% | 33.3<br><sub>26,27,35,40,37</sub> | 20.9<br><sub>11,13,20,30,19</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>6,4,9,5,8</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>2,3,2,1,2</sub> |  | 3.1<br><sub>3,3,3,7,3</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.6 | 1.6 | 29.7 |
| Ace Bailey | 99% | 31.3<br><sub>30,30,34,31,33</sub> | 15.0<br><sub>14,18,24,22,13</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>1,3,4,3,9</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>1,5,0,1,2</sub> |  | 1.9<br><sub>1,3,5,2,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.7 | 1.5 | 21.7 |
| Jaren Jackson Jr. | 98% | 23.6<br><sub>16,17,21,19,22</sub> | 15.1<br><sub>12,17,10,8,15</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>1,2,7,5,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>1,0,2,1,1</sub> |  | 1.3<br><sub>1,1,0,0,2</sub> |  | 1.0 | 1.1 | 1.9 | 21.6 |
| Jaxson Hayes | 98% | 22.2<br><sub>16,18,28,20,26</sub> | 9.2<br><sub>2,1,19,11,12</sub> |  | 5.8<br><sub>2,5,7,6,6</sub> |  | 1.7<br><sub>1,0,5,1,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.0 | 1.1 | 16.7 |
| Brice Sensabaugh | 99% | 22.1<br><sub>25,21,19,24,21</sub> | 11.8<br><sub>13,20,9,8,7</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>13,1,2,2,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>0,3,0,0,3</sub> |  | 1.8<br><sub>1,3,1,2,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.7 | 0.2 | 1.4 | 17.1 |
| Svi Mykhailiuk | 91% | 20.5<br><sub>21,18,22,22,21</sub> | 7.5<br><sub>3,6,3,6,6</sub> |  | 2.2<br><sub>1,0,3,1,0</sub> |  | 1.7<br><sub>2,0,3,3,0</sub> |  | 1.3<br><sub>1,2,1,2,2</sub> |  | 0.5 | 0.1 | 0.8 | 11.3 |
| Cam Thomas | 98% | 17.7<br><sub>16,23,12,13,24</sub> | 10.2<br><sub>7,19,5,16,18</sub> |  | 2.0<br><sub>2,4,1,4,2</sub> |  | 2.7<br><sub>7,5,0,1,5</sub> |  | 1.1<br><sub>0,3,1,2,2</sub> |  | 0.4 | 0.1 | 1.1 | 14.8 |
| Josh Okogie | 99% | 14.2<br><sub>11,13,14,17,15</sub> | 3.8<br><sub>5,9,0,3,3</sub> |  | 2.3<br><sub>2,4,4,3,5</sub> |  | 0.9<br><sub>0,0,0,1,1</sub> |  | 0.4<br><sub>1,1,0,1,1</sub> |  | 0.8 | 0.3 | 0.5 | 7.0 |
| Isaiah Collier | 52% | 13.1<br><sub>16,21,-,-,6</sub> | 5.7<br><sub>5,8,-,-,4</sub> |  | 1.8<br><sub>1,2,-,-,1</sub> |  | 3.3<br><sub>4,1,-,-,1</sub> |  | 0.3<br><sub>0,2,-,-,0</sub> |  | 0.5 | 0.1 | 1.2 | 10.8 |
| Mo Bamba | 38% | 11.2<br><sub>6,-,-,-,-</sub> | 4.0<br><sub>0,-,-,-,-</sub> |  | 3.8<br><sub>0,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.8 | 0.5 | 8.4 |
| Kyle Filipowski | 48% | 9.7<br><sub>7,-,-,-,-</sub> | 4.9<br><sub>1,-,-,-,-</sub> |  | 3.1<br><sub>0,-,-,-,-</sub> |  | 1.1<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.7 | 9.1 |
| Harrison Ingram | 43% | 8.2<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 1.1 |
| Jonas Aidoo | 52% | 7.6<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 3.9<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.6 |
| Kobe Bufkin | 38% | 6.6<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.5 |

</details>

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 37.7<br><sub>34,37,33,29,42</sub> | 26.6<br><sub>10,20,25,17,28</sub> | 25.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>3,3,3,1,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 8.2<br><sub>7,11,13,6,11</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>0,1,2,2,6</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.4 | 3.2 | 38.6 |
| De'Andre Hunter | 98% | 34.5<br><sub>33,36,38,27,25</sub> | 15.2<br><sub>14,12,18,18,5</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>7,6,4,5,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>1,3,3,1,1</sub> |  | 2.1<br><sub>4,2,3,2,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.3 | 1.7 | 22.4 |
| Domantas Sabonis | 99% | 33.1<br><sub>21,37,36,22,36</sub> | 16.0<br><sub>12,22,20,9,14</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 13.4<br><sub>10,19,15,9,7</sub> | 12.5<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>2,3,3,2,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.4 | 2.6 | 34.3 |
| Zach LaVine | 96% | 32.5<br><sub>29,27,34,18,33</sub> | 20.0<br><sub>14,24,19,7,25</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>3,2,4,1,2</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 2.7<br><sub>2,0,3,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 3.0<br><sub>4,5,3,1,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.3 | 1.9 | 26.3 |
| Precious Achiuwa | 99% | 31.5<br><sub>17,37,34,24,42</sub> | 13.4<br><sub>12,21,8,7,18</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 8.1<br><sub>8,11,5,2,7</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>1,2,1,3,1</sub> |  | 0.4<br><sub>0,1,0,1,0</sub> |  | 1.2 | 1.1 | 1.5 | 23.4 |
| Maxime Raynaud | 98% | 18.4<br><sub>23,11,12,21,12</sub> | 8.8<br><sub>10,6,4,9,4</sub> |  | 5.5<br><sub>9,4,4,7,1</sub> |  | 1.4<br><sub>0,2,1,4,2</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.4 | 0.9 | 15.7 |
| Emanuel Sharp | 99% | 16.5<br><sub>19,13,13,26,14</sub> | 5.1<br><sub>7,3,2,3,5</sub> |  | 1.6<br><sub>1,4,2,2,1</sub> |  | 0.9<br><sub>1,0,2,1,0</sub> |  | 0.7<br><sub>1,1,0,0,0</sub> |  | 0.9 | 0.3 | 0.6 | 7.7 |
| Malik Monk | 88% | 16.2<br><sub>19,11,10,19,18</sub> | 8.8<br><sub>12,7,6,12,9</sub> |  | 1.5<br><sub>2,2,0,1,0</sub> |  | 2.7<br><sub>2,3,0,4,3</sub> |  | 1.1<br><sub>1,1,2,1,1</sub> |  | 0.6 | 0.2 | 1.2 | 13.0 |
| Daeqwon Plowden | 76% | 12.4<br><sub>7,-,2,10,13</sub> | 4.5<br><sub>3,-,0,1,3</sub> |  | 1.5<br><sub>0,-,0,2,2</sub> |  | 0.7<br><sub>1,-,0,1,1</sub> |  | 0.6<br><sub>1,-,0,0,1</sub> |  | 0.4 | 0.1 | 0.4 | 6.7 |
| Gabe Vincent | 96% | 12.2<br><sub>16,11,13,15,5</sub> | 3.9<br><sub>8,0,5,8,0</sub> |  | 1.1<br><sub>0,0,2,1,0</sub> |  | 1.2<br><sub>2,2,1,1,1</sub> |  | 0.5<br><sub>1,0,1,1,0</sub> |  | 0.4 | 0.1 | 0.6 | 6.2 |
| Dylan Cardwell | 64% | 11.7<br><sub>4,-,5,15,-</sub> | 3.1<br><sub>0,-,0,10,-</sub> |  | 4.5<br><sub>1,-,4,9,-</sub> |  | 0.7<br><sub>0,-,0,0,-</sub> |  | 0.0<br><sub>0,-,0,0,-</sub> |  | 0.4 | 0.9 | 0.5 | 8.3 |
| Alex Karaban | 48% | 9.3<br><sub>3,-,-,-,-</sub> | 1.1<br><sub>0,-,-,-,-</sub> |  | 1.5<br><sub>1,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 3.0 |

</details>


### POR @ DET
Out: Cade Cunningham (DET), Jalen Duren (DET), Taurean Prince (DET), Vit Krejci (POR), Damian Lillard (POR), Shaedon Sharpe (POR)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.4–114.0 | POR 37% | 2.67 / 1.60 | DET -4.5 | 223.5 | DET -3.5 covers 54%; o217.5 62% |
| Expected (weighted by chance each plays) | 109.2–114.2 | POR 36% | 2.77 / 1.56 | DET -5.5 | 223.5 | DET -3.5 covers 55%; o217.5 62% |
| if John Collins plays | 109.0–114.2 | POR 36% | 2.81 / 1.55 | DET -5.5 | 223.5 | DET -3.5 covers 56%; o217.5 62% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| John Collins (DET) | Day-To-Day | 70% | 22.3 | 11.8 | 4.7 | 1.0 | 1.3 | 0.7 | 0.8 | 1.3 | 17.5 | full tables below |

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija | 98% | 33.1<br><sub>36,40,32,44,34</sub> | 21.4<br><sub>22,16,12,27,9</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 7.1<br><sub>10,12,6,12,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 5.5<br><sub>7,9,6,9,4</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>1,2,0,1,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.9 | 0.6 | 3.7 | 33.9 |
| Toumani Camara | 99% | 32.5<br><sub>37,39,31,41,35</sub> | 13.3<br><sub>18,23,13,25,16</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>6,3,5,7,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>0,2,1,2,2</sub> |  | 2.2<br><sub>6,7,3,6,2</sub> | 2.5<br><sub>o 46% · u 53%</sub> | 1.1 | 0.5 | 1.5 | 19.6 |
| Ja Morant | 76% | 29.7<br><sub>36,39,17,-,36</sub> | 19.3<br><sub>21,31,11,-,35</sub> |  | 3.4<br><sub>5,3,1,-,8</sub> |  | 5.5<br><sub>13,7,5,-,9</sub> |  | 1.4<br><sub>1,4,1,-,3</sub> |  | 1.0 | 0.2 | 3.3 | 28.2 |
| Jrue Holiday | 80% | 28.6<br><sub>-,34,28,36,29</sub> | 12.7<br><sub>-,9,14,15,13</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>-,9,3,2,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>-,6,6,5,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>-,1,3,2,2</sub> |  | 1.2 | 0.2 | 2.4 | 20.8 |
| Donovan Clingan | 99% | 26.4<br><sub>30,31,21,31,24</sub> | 10.8<br><sub>9,4,13,9,22</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 10.0<br><sub>9,10,8,6,14</sub> | 11.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>3,1,0,1,1</sub> |  | 0.7<br><sub>0,0,0,1,0</sub> |  | 0.6 | 1.7 | 1.3 | 22.5 |
| Scoot Henderson | 99% | 26.4<br><sub>22,29,32,37,25</sub> | 12.2<br><sub>6,18,11,7,9</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>1,3,3,4,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>4,3,0,4,0</sub> |  | 1.5<br><sub>2,2,3,1,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.2 | 2.1 | 17.3 |
| Sidy Cissoko | 99% | 19.2<br><sub>27,14,24,27,12</sub> | 5.4<br><sub>8,2,1,11,0</sub> |  | 2.4<br><sub>4,2,1,1,2</sub> |  | 1.2<br><sub>0,1,2,2,1</sub> |  | 0.6<br><sub>2,0,0,3,0</sub> |  | 0.7 | 0.3 | 0.8 | 9.0 |
| Robert Williams III | 96% | 16.2<br><sub>15,21,9,19,17</sub> | 5.4<br><sub>10,10,4,3,6</sub> |  | 6.2<br><sub>7,10,3,8,10</sub> |  | 0.8<br><sub>1,2,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 0.8 | 12.4 |
| Jayson Kent | 91% | 14.7<br><sub>34,18,21,16,14</sub> | 4.8<br><sub>14,6,4,0,3</sub> |  | 1.9<br><sub>4,4,3,2,1</sub> |  | 0.4<br><sub>1,0,0,1,0</sub> |  | 0.7<br><sub>4,2,0,0,1</sub> |  | 0.4 | 0.1 | 0.6 | 7.2 |
| Gary Trent Jr. | 64% | 13.5<br><sub>-,-,-,-,11</sub> | 6.0<br><sub>-,-,-,-,0</sub> |  | 0.9<br><sub>-,-,-,-,2</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.6 | 7.5 |
| Micah Potter | 58% | 8.2<br><sub>-,-,6,15,-</sub> | 3.1<br><sub>-,-,4,7,-</sub> |  | 2.2<br><sub>-,-,2,3,-</sub> |  | 0.5<br><sub>-,-,0,0,-</sub> |  | 0.3<br><sub>-,-,0,2,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.7 |
| Branden Carlson | 48% | 6.7<br><sub>-,-,11,-,-</sub> | 2.1<br><sub>-,-,4,-,-</sub> |  | 1.6<br><sub>-,-,2,-,-</sub> |  | 0.3<br><sub>-,-,1,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 4.0 |
| Chris Youngblood | 86% | 6.3<br><sub>2,-,-,-,-</sub> | 2.8<br><sub>0,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.0 |
| John Tonje | 52% | 5.9<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.0 |
| Yang Hansen | 52% | 5.8<br><sub>-,-,6,-,3</sub> | 2.2<br><sub>-,-,4,-,0</sub> |  | 1.4<br><sub>-,-,2,-,0</sub> |  | 0.5<br><sub>-,-,2,-,1</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.1 | 0.1 | 0.5 | 4.1 |

</details>

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 33.0<br><sub>36,31,36,21,37</sub> | 16.7<br><sub>15,23,21,10,9</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>1,1,5,4,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 4.9<br><sub>5,4,6,4,13</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>3,4,5,2,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.3 | 2.0 | 25.0 |
| Duncan Robinson | 99% | 31.3<br><sub>29,34,33,22,31</sub> | 15.0<br><sub>11,15,22,8,16</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>1,3,5,1,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>2,6,2,5,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>3,5,5,2,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.3 | 1.0 | 20.0 |
| Isaiah Joe | 99% | 29.5<br><sub>31,27,30,24,32</sub> | 15.5<br><sub>13,6,14,17,28</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>0,4,0,1,0</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>3,1,8,2,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>3,0,4,2,7</sub> | 3.5<br><sub>o 37% · u 63%</sub> | 1.3 | 0.3 | 1.2 | 20.8 |
| Ausar Thompson | 99% | 29.4<br><sub>31,30,31,23,24</sub> | 12.6<br><sub>18,12,12,7,12</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 7.7<br><sub>13,8,5,8,3</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>4,7,13,2,5</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 0.1<br><sub>0,0,0,1,0</sub> |  | 2.0 | 1.2 | 1.8 | 25.3 |
| Kevin Huerter | 99% | 27.6<br><sub>34,29,25,25,29</sub> | 11.4<br><sub>17,15,8,12,7</sub> |  | 3.2<br><sub>2,2,3,5,1</sub> |  | 3.1<br><sub>6,6,2,7,3</sub> |  | 1.3<br><sub>3,3,0,2,1</sub> |  | 1.1 | 0.6 | 1.4 | 17.8 |
| Paul Reed | 91% | 22.0<br><sub>-,18,21,16,21</sub> | 11.7<br><sub>-,4,12,10,8</sub> |  | 6.4<br><sub>-,5,8,7,5</sub> |  | 1.8<br><sub>-,1,2,0,3</sub> |  | 0.3<br><sub>-,0,0,0,0</sub> |  | 1.5 | 1.1 | 1.2 | 19.9 |
| Ronald Holland II | 99% | 19.3<br><sub>16,18,12,15,23</sub> | 9.4<br><sub>11,7,9,7,16</sub> |  | 3.9<br><sub>2,4,2,1,8</sub> |  | 1.5<br><sub>3,2,1,0,1</sub> |  | 0.7<br><sub>1,1,1,0,1</sub> |  | 1.0 | 0.6 | 1.0 | 14.8 |
| Tolu Smith | 67% | 17.4<br><sub>18,-,-,11,24</sub> | 6.3<br><sub>9,-,-,2,8</sub> |  | 5.9<br><sub>5,-,-,3,9</sub> |  | 1.0<br><sub>0,-,-,1,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.8 | 0.9 | 13.2 |
| Javonte Green | 99% | 14.2<br><sub>-,7,9,21,7</sub> | 5.1<br><sub>-,3,6,0,3</sub> |  | 2.0<br><sub>-,0,0,1,0</sub> |  | 0.4<br><sub>-,0,1,0,0</sub> |  | 0.6<br><sub>-,0,2,0,0</sub> |  | 0.9 | 0.3 | 0.4 | 7.6 |
| Ebuka Okorie | 91% | 12.1<br><sub>12,16,12,20,13</sub> | 6.1<br><sub>8,14,6,14,8</sub> |  | 1.0<br><sub>1,0,0,4,0</sub> |  | 0.9<br><sub>2,1,1,1,0</sub> |  | 0.4<br><sub>1,2,0,0,0</sub> |  | 0.5 | 0.2 | 0.7 | 8.0 |
| Elijah Harkless | 52% | 9.5<br><sub>-,-,-,13,-</sub> | 3.2<br><sub>-,-,-,4,-</sub> |  | 1.1<br><sub>-,-,-,0,-</sub> |  | 1.8<br><sub>-,-,-,2,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.1 | 0.7 | 6.1 |
| Ugonna Onyenso | 2% | 8.8 | 3.9 |  | 1.6 |  | 0.8 |  | 0.3 |  | 0.3 | 0.2 | 0.5 | 6.2 |
| Chaz Lanier | 52% | 8.2<br><sub>3,-,-,8,-</sub> | 2.9<br><sub>3,-,-,0,-</sub> |  | 0.6<br><sub>0,-,-,0,-</sub> |  | 0.4<br><sub>0,-,-,0,-</sub> |  | 0.3<br><sub>1,-,-,0,-</sub> |  | 0.2 | 0.0 | 0.2 | 3.9 |
| Isaac Jones | 38% | 6.0<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.3 | 4.0 |

</details>

<details><summary>if John Collins plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins (DET) | 99% | 31.2<br><sub>36,31,36,21,37</sub> | 15.2<br><sub>15,23,21,10,9</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>1,1,5,4,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 4.7<br><sub>5,4,6,4,13</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>3,4,5,2,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.3 | 1.9 | 23.1 |
| Duncan Robinson (DET) | 99% | 28.9<br><sub>29,34,33,22,31</sub> | 13.8<br><sub>11,15,22,8,16</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>1,3,5,1,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>2,6,2,5,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>3,5,5,2,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.2 | 1.0 | 18.6 |
| Ausar Thompson (DET) | 99% | 27.9<br><sub>31,30,31,23,24</sub> | 11.7<br><sub>18,12,12,7,12</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 7.2<br><sub>13,8,5,8,3</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>4,7,13,2,5</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 0.1<br><sub>0,0,0,1,0</sub> |  | 1.9 | 1.1 | 1.7 | 23.7 |
| Isaiah Joe (DET) | 99% | 27.7<br><sub>31,27,30,24,32</sub> | 14.2<br><sub>13,6,14,17,28</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>0,4,0,1,0</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.6<br><sub>3,1,8,2,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>3,0,4,2,7</sub> | 3.5<br><sub>o 37% · u 63%</sub> | 1.2 | 0.2 | 1.1 | 19.2 |
| Kevin Huerter (DET) | 99% | 26.0<br><sub>34,29,25,25,29</sub> | 10.6<br><sub>17,15,8,12,7</sub> |  | 3.0<br><sub>2,2,3,5,1</sub> |  | 3.0<br><sub>6,6,2,7,3</sub> |  | 1.2<br><sub>3,3,0,2,1</sub> |  | 1.1 | 0.5 | 1.3 | 16.6 |
| John Collins (DET) | 100% | 22.3<br><sub>30,30,31,21,1</sub> | 11.8<br><sub>13,16,17,11,0</sub> |  | 4.7<br><sub>13,10,5,1,0</sub> |  | 1.0<br><sub>3,4,0,2,0</sub> |  | 1.3<br><sub>1,3,3,2,0</sub> |  | 0.7 | 0.8 | 1.3 | 17.5 |
| Paul Reed (DET) | 91% | 20.6<br><sub>-,18,21,16,21</sub> | 10.6<br><sub>-,4,12,10,8</sub> |  | 6.0<br><sub>-,5,8,7,5</sub> |  | 1.7<br><sub>-,1,2,0,3</sub> |  | 0.2<br><sub>-,0,0,0,0</sub> |  | 1.4 | 1.0 | 1.1 | 18.2 |
| Ronald Holland II (DET) | 99% | 17.2<br><sub>16,18,12,15,23</sub> | 8.3<br><sub>11,7,9,7,16</sub> |  | 3.5<br><sub>2,4,2,1,8</sub> |  | 1.4<br><sub>3,2,1,0,1</sub> |  | 0.6<br><sub>1,1,1,0,1</sub> |  | 0.9 | 0.5 | 0.9 | 13.1 |
| Tolu Smith (DET) | 67% | 14.7<br><sub>18,-,-,11,24</sub> | 5.3<br><sub>9,-,-,2,8</sub> |  | 5.1<br><sub>5,-,-,3,9</sub> |  | 0.8<br><sub>0,-,-,1,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.7 | 0.8 | 11.3 |
| Javonte Green (DET) | 99% | 12.8<br><sub>-,7,9,21,7</sub> | 4.7<br><sub>-,3,6,0,3</sub> |  | 1.9<br><sub>-,0,0,1,0</sub> |  | 0.4<br><sub>-,0,1,0,0</sub> |  | 0.6<br><sub>-,0,2,0,0</sub> |  | 0.8 | 0.3 | 0.4 | 7.0 |
| Ebuka Okorie (DET) | 91% | 11.2<br><sub>12,16,12,20,13</sub> | 5.9<br><sub>8,14,6,14,8</sub> |  | 1.0<br><sub>1,0,0,4,0</sub> |  | 0.9<br><sub>2,1,1,1,0</sub> |  | 0.3<br><sub>1,2,0,0,0</sub> |  | 0.5 | 0.1 | 0.6 | 7.8 |
| Ugonna Onyenso (DET) | 2% | 8.5 | 3.6 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.2 | 0.2 | 0.4 | 6.1 |
| Elijah Harkless (DET) | 52% | 7.9<br><sub>-,-,-,13,-</sub> | 2.6<br><sub>-,-,-,4,-</sub> |  | 1.0<br><sub>-,-,-,0,-</sub> |  | 1.6<br><sub>-,-,-,2,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.1 | 0.6 | 5.2 |
| Chaz Lanier (DET) | 52% | 6.8<br><sub>3,-,-,8,-</sub> | 2.4<br><sub>3,-,-,0,-</sub> |  | 0.5<br><sub>0,-,-,0,-</sub> |  | 0.4<br><sub>0,-,-,0,-</sub> |  | 0.2<br><sub>1,-,-,0,-</sub> |  | 0.2 | 0.0 | 0.1 | 3.3 |
| Isaac Jones (DET) | 38% | 5.7<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 3.9 |
| Deni Avdija (POR) | 98% | 33.1<br><sub>36,40,32,44,34</sub> | 21.1<br><sub>22,16,12,27,9</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 7.1<br><sub>10,12,6,12,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 5.5<br><sub>7,9,6,9,4</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>1,2,0,1,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.9 | 0.6 | 3.7 | 33.6 |
| Toumani Camara (POR) | 99% | 32.6<br><sub>37,39,31,41,35</sub> | 13.3<br><sub>18,23,13,25,16</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>6,3,5,7,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>0,2,1,2,2</sub> |  | 2.2<br><sub>6,7,3,6,2</sub> | 2.5<br><sub>o 46% · u 53%</sub> | 1.1 | 0.5 | 1.5 | 19.6 |
| Ja Morant (POR) | 76% | 29.7<br><sub>36,39,17,-,36</sub> | 19.4<br><sub>21,31,11,-,35</sub> |  | 3.4<br><sub>5,3,1,-,8</sub> |  | 5.5<br><sub>13,7,5,-,9</sub> |  | 1.4<br><sub>1,4,1,-,3</sub> |  | 1.0 | 0.3 | 3.4 | 28.2 |
| Jrue Holiday (POR) | 80% | 28.5<br><sub>-,34,28,36,29</sub> | 12.4<br><sub>-,9,14,15,13</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>-,9,3,2,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>-,6,6,5,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>-,1,3,2,2</sub> |  | 1.2 | 0.2 | 2.4 | 20.5 |
| Donovan Clingan (POR) | 99% | 26.5<br><sub>30,31,21,31,24</sub> | 10.8<br><sub>9,4,13,9,22</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 10.0<br><sub>9,10,8,6,14</sub> | 11.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>3,1,0,1,1</sub> |  | 0.7<br><sub>0,0,0,1,0</sub> |  | 0.6 | 1.7 | 1.3 | 22.6 |
| Scoot Henderson (POR) | 99% | 26.4<br><sub>22,29,32,37,25</sub> | 12.1<br><sub>6,18,11,7,9</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>1,3,3,4,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>4,3,0,4,0</sub> |  | 1.5<br><sub>2,2,3,1,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.2 | 2.1 | 17.3 |
| Sidy Cissoko (POR) | 99% | 19.2<br><sub>27,14,24,27,12</sub> | 5.3<br><sub>8,2,1,11,0</sub> |  | 2.4<br><sub>4,2,1,1,2</sub> |  | 1.2<br><sub>0,1,2,2,1</sub> |  | 0.6<br><sub>2,0,0,3,0</sub> |  | 0.7 | 0.3 | 0.8 | 9.0 |
| Robert Williams III (POR) | 96% | 16.3<br><sub>15,21,9,19,17</sub> | 5.4<br><sub>10,10,4,3,6</sub> |  | 6.2<br><sub>7,10,3,8,10</sub> |  | 0.8<br><sub>1,2,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 0.8 | 12.4 |
| Jayson Kent (POR) | 91% | 14.8<br><sub>34,18,21,16,14</sub> | 4.9<br><sub>14,6,4,0,3</sub> |  | 1.9<br><sub>4,4,3,2,1</sub> |  | 0.4<br><sub>1,0,0,1,0</sub> |  | 0.7<br><sub>4,2,0,0,1</sub> |  | 0.4 | 0.1 | 0.6 | 7.2 |
| Gary Trent Jr. (POR) | 64% | 13.4<br><sub>-,-,-,-,11</sub> | 5.9<br><sub>-,-,-,-,0</sub> |  | 0.9<br><sub>-,-,-,-,2</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.5 | 7.4 |
| Micah Potter (POR) | 58% | 8.1<br><sub>-,-,6,15,-</sub> | 3.1<br><sub>-,-,4,7,-</sub> |  | 2.1<br><sub>-,-,2,3,-</sub> |  | 0.5<br><sub>-,-,0,0,-</sub> |  | 0.3<br><sub>-,-,0,2,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.7 |
| Branden Carlson (POR) | 48% | 6.6<br><sub>-,-,11,-,-</sub> | 2.0<br><sub>-,-,4,-,-</sub> |  | 1.6<br><sub>-,-,2,-,-</sub> |  | 0.3<br><sub>-,-,1,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 3.9 |
| Chris Youngblood (POR) | 86% | 6.4<br><sub>2,-,-,-,-</sub> | 2.8<br><sub>0,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.0 |
| John Tonje (POR) | 52% | 6.0<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.0 |
| Yang Hansen (POR) | 52% | 5.7<br><sub>-,-,6,-,3</sub> | 2.1<br><sub>-,-,4,-,0</sub> |  | 1.4<br><sub>-,-,2,-,0</sub> |  | 0.5<br><sub>-,-,2,-,1</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.1 | 0.1 | 0.5 | 4.0 |

</details>


### ATL @ SAS
Out: De'Aaron Fox (SAS), Keldon Johnson (SAS), Mouhamed Gueye (ATL), Jalen Johnson (ATL), CJ McCollum (ATL), Asa Newell (ATL), Aaron Wiggins (ATL)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 106.2–112.1 | ATL 34% | 2.97 / 1.51 | SAS -5.5 | 218.5 | SAS -5.5 covers 51%; o221.5 43% |
| Expected (weighted by chance each plays) | 105.9–112.5 | ATL 32% | 3.13 / 1.47 | SAS -6.5 | 218.5 | SAS -5.5 covers 53%; o221.5 43% |
| if Victor Wembanyama plays | 104.7–114.8 | ATL 24% | 4.26 / 1.31 | SAS -10.5 | 219.5 | SAS -5.5 covers 64%; o221.5 45% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Maliq Brown (SAS) | Day-To-Day | 70% | 8.1 | 0.4 | 2.0 | 0.8 | 0.0 | 0.2 | 0.2 | 0.3 | 3.2 | small |
| Victor Wembanyama (SAS) | Doubtful | 20% | 33.0 | 30.8 | 12.5 | 3.3 | 2.2 | 1.3 | 3.2 | 2.5 | 46.5 | full tables below |

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels | 99% | 34.3<br><sub>35,33,34,31,35</sub> | 11.2<br><sub>12,8,6,2,22</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 8.4<br><sub>11,9,6,6,14</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 6.0<br><sub>8,7,7,6,4</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 0.6<br><sub>0,0,0,0,2</sub> |  | 2.4 | 0.4 | 1.6 | 25.6 |
| Nickeil Alexander-Walker | 99% | 34.1<br><sub>33,32,36,32,31</sub> | 21.3<br><sub>32,24,22,19,12</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>4,7,3,2,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>4,6,2,5,4</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 2.8<br><sub>5,3,3,1,1</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.5 | 2.3 | 28.7 |
| Onyeka Okongwu | 99% | 32.9<br><sub>29,26,36,26,33</sub> | 17.1<br><sub>17,9,28,21,29</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 8.1<br><sub>8,8,10,5,8</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>2,3,5,2,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>3,1,6,3,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.8 | 1.6 | 28.1 |
| Kingston Flemings | 96% | 32.6<br><sub>35,33,36,26,35</sub> | 11.8<br><sub>19,12,14,11,12</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>6,2,6,2,1</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 6.3<br><sub>3,6,8,5,8</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 0.7<br><sub>2,2,0,0,0</sub> |  | 0.9 | 0.2 | 2.7 | 22.0 |
| Luguentz Dort | 99% | 31.8<br><sub>33,30,33,29,33</sub> | 12.2<br><sub>11,6,15,27,19</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>5,4,5,9,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.7<br><sub>4,0,2,4,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>0,2,3,4,4</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.2 | 1.2 | 18.1 |
| Corey Kispert | 97% | 23.8<br><sub>25,31,21,29,18</sub> | 11.5<br><sub>16,15,9,16,0</sub> |  | 3.6<br><sub>4,3,2,5,2</sub> |  | 1.8<br><sub>2,5,2,0,2</sub> |  | 1.7<br><sub>2,2,1,4,0</sub> |  | 0.4 | 0.2 | 1.0 | 16.8 |
| Zuby Ejiofor | 98% | 22.2<br><sub>20,18,18,21,20</sub> | 8.3<br><sub>9,8,12,13,6</sub> |  | 5.0<br><sub>8,3,1,9,3</sub> |  | 1.4<br><sub>1,1,0,0,3</sub> |  | 0.8<br><sub>2,1,2,2,0</sub> |  | 0.6 | 0.5 | 0.9 | 14.7 |
| Jock Landale | 86% | 17.5<br><sub>19,22,12,21,15</sub> | 7.8<br><sub>4,9,0,11,5</sub> |  | 4.3<br><sub>5,5,3,6,3</sub> |  | 1.4<br><sub>1,4,2,2,1</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.4 | 0.8 | 13.6 |
| RayJ Dennis | 67% | 14.5<br><sub>-,9,11,22,13</sub> | 5.9<br><sub>-,5,2,9,2</sub> |  | 2.1<br><sub>-,0,0,4,2</sub> |  | 2.3<br><sub>-,1,0,5,2</sub> |  | 0.6<br><sub>-,1,0,0,0</sub> |  | 0.5 | 0.2 | 1.0 | 10.3 |
| Jalen Wilson | 48% | 9.6<br><sub>-,6,-,4,-</sub> | 3.6<br><sub>-,3,-,0,-</sub> |  | 1.6<br><sub>-,1,-,0,-</sub> |  | 0.6<br><sub>-,0,-,0,-</sub> |  | 0.3<br><sub>-,1,-,0,-</sub> |  | 0.2 | 0.0 | 0.5 | 5.8 |
| Dorian Finney-Smith | 52% | 9.4<br><sub>-,-,4,-,8</sub> | 2.2<br><sub>-,-,2,-,0</sub> |  | 1.4<br><sub>-,-,1,-,0</sub> |  | 0.5<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.1 |
| Rafael Castro | 2% | 8.8 | 3.7 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.3 | 0.2 | 0.5 | 6.1 |

</details>

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle | 99% | 34.1<br><sub>36,32,31,33,35</sub> | 21.6<br><sub>15,16,25,14,4</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>4,4,3,1,3</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 8.3<br><sub>10,9,6,7,7</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>2,2,4,3,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.3 | 0.5 | 3.6 | 35.1 |
| Devin Vassell | 99% | 34.1<br><sub>35,31,-,32,37</sub> | 16.1<br><sub>8,21,-,5,15</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>3,6,-,2,7</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 3.6<br><sub>2,5,-,3,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.3<br><sub>0,3,-,1,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.5 | 1.2 | 24.1 |
| Julian Champagnie | 99% | 33.3<br><sub>31,33,35,32,35</sub> | 13.2<br><sub>14,24,8,11,7</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 6.0<br><sub>5,9,7,7,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>0,1,4,2,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 2.4<br><sub>4,4,2,2,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.6 | 1.0 | 21.3 |
| Dylan Harper | 99% | 32.6<br><sub>32,34,32,35,35</sub> | 21.9<br><sub>25,13,30,21,4</sub> | 24.5 · –<br><sub>o 44% · u 56%</sub> | 5.3<br><sub>3,7,5,8,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 5.8<br><sub>4,7,7,2,9</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>1,0,2,1,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.3 | 2.5 | 33.0 |
| Tobias Harris | 98% | 25.3<br><sub>23,-,26,23,22</sub> | 12.9<br><sub>10,-,16,5,8</sub> |  | 6.0<br><sub>12,-,3,8,8</sub> |  | 2.1<br><sub>1,-,2,4,1</sub> |  | 1.1<br><sub>0,-,3,0,1</sub> |  | 1.1 | 0.6 | 1.3 | 21.0 |
| Carter Bryant | 99% | 23.7<br><sub>20,30,27,17,16</sub> | 7.9<br><sub>3,5,19,8,5</sub> |  | 4.1<br><sub>0,7,8,1,4</sub> |  | 1.4<br><sub>2,2,1,0,0</sub> |  | 1.2<br><sub>1,1,4,1,1</sub> |  | 0.8 | 0.6 | 1.0 | 13.5 |
| Harrison Barnes | 67% | 15.8<br><sub>-,20,6,3,-</sub> | 5.3<br><sub>-,3,0,0,-</sub> |  | 1.9<br><sub>-,1,0,1,-</sub> |  | 1.0<br><sub>-,1,0,0,-</sub> |  | 0.7<br><sub>-,1,0,0,-</sub> |  | 0.4 | 0.2 | 0.5 | 8.3 |
| Luke Kornet | 99% | 15.0<br><sub>12,13,22,4,13</sub> | 3.9<br><sub>4,0,6,0,4</sub> | 6.5 · –<br><sub>o 41% · u 59%</sub> | 4.3<br><sub>4,3,5,1,3</sub> | 6.5<br><sub>o 39% · u 61%</sub> | 1.3<br><sub>0,0,3,0,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.4 | 9.5 |
| Ja'Kobi Gillespie | 88% | 13.2<br><sub>3,4,15,13,11</sub> | 4.0<br><sub>0,0,2,2,5</sub> |  | 1.2<br><sub>0,0,1,0,0</sub> |  | 1.2<br><sub>0,0,1,2,0</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.6 | 0.2 | 0.5 | 6.4 |
| Jordan McLaughlin | 72% | 13.1<br><sub>12,8,14,4,-</sub> | 3.6<br><sub>0,0,4,0,-</sub> |  | 1.9<br><sub>2,3,1,0,-</sub> |  | 1.8<br><sub>0,1,1,2,-</sub> |  | 0.3<br><sub>0,0,1,0,-</sub> |  | 0.8 | 0.2 | 0.6 | 7.3 |
| Tarris Reed Jr. | 67% | 10.9<br><sub>2,1,21,10,-</sub> | 3.2<br><sub>0,0,6,3,-</sub> |  | 4.1<br><sub>0,1,9,1,-</sub> |  | 0.5<br><sub>0,0,2,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.5 | 0.8 | 7.8 |
| David Jones Garcia | 52% | 8.5<br><sub>-,1,10,-,-</sub> | 3.5<br><sub>-,0,2,-,-</sub> |  | 1.9<br><sub>-,0,4,-,-</sub> |  | 1.3<br><sub>-,0,3,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.4 | 0.2 | 0.6 | 6.7 |

</details>

<details><summary>if Victor Wembanyama plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels (ATL) | 99% | 34.2<br><sub>35,33,34,31,35</sub> | 11.1<br><sub>12,8,6,2,22</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 8.4<br><sub>11,9,6,6,14</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 6.0<br><sub>8,7,7,6,4</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 0.6<br><sub>0,0,0,0,2</sub> |  | 2.4 | 0.4 | 1.6 | 25.5 |
| Nickeil Alexander-Walker (ATL) | 99% | 34.0<br><sub>33,32,36,32,31</sub> | 21.0<br><sub>32,24,22,19,12</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>4,7,3,2,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>4,6,2,5,4</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 2.7<br><sub>5,3,3,1,1</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.5 | 2.3 | 28.3 |
| Onyeka Okongwu (ATL) | 99% | 32.8<br><sub>29,26,36,26,33</sub> | 16.9<br><sub>17,9,28,21,29</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 8.1<br><sub>8,8,10,5,8</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>2,3,5,2,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>3,1,6,3,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.8 | 1.6 | 28.0 |
| Kingston Flemings (ATL) | 96% | 32.6<br><sub>35,33,36,26,35</sub> | 11.5<br><sub>19,12,14,11,12</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>6,2,6,2,1</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 6.3<br><sub>3,6,8,5,8</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 0.7<br><sub>2,2,0,0,0</sub> |  | 0.9 | 0.2 | 2.7 | 21.7 |
| Luguentz Dort (ATL) | 99% | 31.8<br><sub>33,30,33,29,33</sub> | 12.1<br><sub>11,6,15,27,19</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>5,4,5,9,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.7<br><sub>4,0,2,4,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>0,2,3,4,4</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.2 | 1.2 | 18.0 |
| Corey Kispert (ATL) | 97% | 23.8<br><sub>25,31,21,29,18</sub> | 11.3<br><sub>16,15,9,16,0</sub> |  | 3.6<br><sub>4,3,2,5,2</sub> |  | 1.8<br><sub>2,5,2,0,2</sub> |  | 1.7<br><sub>2,2,1,4,0</sub> |  | 0.4 | 0.2 | 1.0 | 16.7 |
| Zuby Ejiofor (ATL) | 98% | 22.2<br><sub>20,18,18,21,20</sub> | 8.3<br><sub>9,8,12,13,6</sub> |  | 4.9<br><sub>8,3,1,9,3</sub> |  | 1.4<br><sub>1,1,0,0,3</sub> |  | 0.8<br><sub>2,1,2,2,0</sub> |  | 0.6 | 0.4 | 0.9 | 14.7 |
| Jock Landale (ATL) | 86% | 17.5<br><sub>19,22,12,21,15</sub> | 7.7<br><sub>4,9,0,11,5</sub> |  | 4.3<br><sub>5,5,3,6,3</sub> |  | 1.5<br><sub>1,4,2,2,1</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.4 | 0.8 | 13.5 |
| RayJ Dennis (ATL) | 67% | 14.6<br><sub>-,9,11,22,13</sub> | 6.0<br><sub>-,5,2,9,2</sub> |  | 2.1<br><sub>-,0,0,4,2</sub> |  | 2.3<br><sub>-,1,0,5,2</sub> |  | 0.6<br><sub>-,1,0,0,0</sub> |  | 0.5 | 0.2 | 1.0 | 10.4 |
| Jalen Wilson (ATL) | 48% | 9.5<br><sub>-,6,-,4,-</sub> | 3.6<br><sub>-,3,-,0,-</sub> |  | 1.6<br><sub>-,1,-,0,-</sub> |  | 0.6<br><sub>-,0,-,0,-</sub> |  | 0.3<br><sub>-,1,-,0,-</sub> |  | 0.2 | 0.0 | 0.4 | 5.7 |
| Dorian Finney-Smith (ATL) | 52% | 9.4<br><sub>-,-,4,-,8</sub> | 2.2<br><sub>-,-,2,-,0</sub> |  | 1.4<br><sub>-,-,1,-,0</sub> |  | 0.5<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.1 |
| Rafael Castro (ATL) | 2% | 8.8 | 3.9 |  | 1.5 |  | 0.8 |  | 0.3 |  | 0.3 | 0.2 | 0.5 | 6.2 |
| Victor Wembanyama (SAS) | 100% | 33.0<br><sub>34,35,-,34,35</sub> | 30.8<br><sub>28,27,-,25,41</sub> |  | 12.5<br><sub>13,12,-,16,13</sub> |  | 3.3<br><sub>3,1,-,0,0</sub> |  | 2.2<br><sub>3,0,-,1,2</sub> |  | 1.3 | 3.2 | 2.5 | 46.5 |
| Stephon Castle (SAS) | 99% | 32.3<br><sub>36,32,31,33,35</sub> | 17.9<br><sub>15,16,25,14,4</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>4,4,3,1,3</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 7.7<br><sub>10,9,6,7,7</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>2,2,4,3,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.4 | 3.1 | 30.4 |
| Devin Vassell (SAS) | 99% | 32.2<br><sub>35,31,-,32,37</sub> | 12.9<br><sub>8,21,-,5,15</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>3,6,-,2,7</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 3.1<br><sub>2,5,-,3,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>0,3,-,1,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.5 | 1.0 | 20.1 |
| Dylan Harper (SAS) | 99% | 30.9<br><sub>32,34,32,35,35</sub> | 17.9<br><sub>25,13,30,21,4</sub> | 24.5 · –<br><sub>o 44% · u 56%</sub> | 4.8<br><sub>3,7,5,8,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>4,7,7,2,9</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>1,0,2,1,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.2 | 2.1 | 27.9 |
| Julian Champagnie (SAS) | 99% | 30.7<br><sub>31,33,35,32,35</sub> | 10.8<br><sub>14,24,8,11,7</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 5.3<br><sub>5,9,7,7,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>0,1,4,2,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>4,4,2,2,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.6 | 0.8 | 17.9 |
| Tobias Harris (SAS) | 98% | 22.5<br><sub>23,-,26,23,22</sub> | 9.9<br><sub>10,-,16,5,8</sub> |  | 5.1<br><sub>12,-,3,8,8</sub> |  | 1.7<br><sub>1,-,2,4,1</sub> |  | 0.9<br><sub>0,-,3,0,1</sub> |  | 0.9 | 0.5 | 1.0 | 16.7 |
| Carter Bryant (SAS) | 99% | 18.9<br><sub>20,30,27,17,16</sub> | 5.6<br><sub>3,5,19,8,5</sub> |  | 3.2<br><sub>0,7,8,1,4</sub> |  | 1.1<br><sub>2,2,1,0,0</sub> |  | 0.8<br><sub>1,1,4,1,1</sub> |  | 0.7 | 0.5 | 0.7 | 9.9 |
| Luke Kornet (SAS) | 99% | 13.1<br><sub>12,13,22,4,13</sub> | 3.2<br><sub>4,0,6,0,4</sub> | 6.5 · –<br><sub>o 41% · u 59%</sub> | 3.7<br><sub>4,3,5,1,3</sub> | 6.5<br><sub>o 39% · u 61%</sub> | 1.1<br><sub>0,0,3,0,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.4 | 8.0 |
| Ja'Kobi Gillespie (SAS) | 88% | 10.2<br><sub>3,4,15,13,11</sub> | 3.0<br><sub>0,0,2,2,5</sub> |  | 0.9<br><sub>0,0,1,0,0</sub> |  | 0.9<br><sub>0,0,1,2,0</sub> |  | 0.3<br><sub>0,0,0,0,1</sub> |  | 0.5 | 0.1 | 0.4 | 4.8 |
| Harrison Barnes (SAS) | 67% | 9.6<br><sub>-,20,6,3,-</sub> | 3.0<br><sub>-,3,0,0,-</sub> |  | 1.2<br><sub>-,1,0,1,-</sub> |  | 0.6<br><sub>-,1,0,0,-</sub> |  | 0.3<br><sub>-,1,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.8 |
| Jordan McLaughlin (SAS) | 72% | 8.6<br><sub>12,8,14,4,-</sub> | 2.3<br><sub>0,0,4,0,-</sub> |  | 1.2<br><sub>2,3,1,0,-</sub> |  | 1.2<br><sub>0,1,1,2,-</sub> |  | 0.1<br><sub>0,0,1,0,-</sub> |  | 0.6 | 0.1 | 0.4 | 4.7 |
| Tarris Reed Jr. (SAS) | 67% | 7.6<br><sub>2,1,21,10,-</sub> | 2.2<br><sub>0,0,6,3,-</sub> |  | 2.8<br><sub>0,1,9,1,-</sub> |  | 0.3<br><sub>0,0,2,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.2 | 0.4 | 0.6 | 5.3 |
| David Jones Garcia (SAS) | 52% | 6.4<br><sub>-,1,10,-,-</sub> | 2.8<br><sub>-,0,2,-,-</sub> |  | 1.5<br><sub>-,0,4,-,-</sub> |  | 1.1<br><sub>-,0,3,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.3 |

</details>


### IND @ DEN
Out: Trevon Brazile (DEN), DeMar DeRozan (DEN), Spencer Jones (DEN), Tyrese Haliburton (IND), Quenton Jackson (IND), Ben Sheppard (IND)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 114.4–120.2 | IND 34% | 2.95 / 1.51 | DEN -5.5 | 234.5 | DEN -10.5 covers 37%; o232.5 54% |
| Expected (weighted by chance each plays) | 114.2–120.4 | IND 33% | 3.04 / 1.49 | DEN -6.5 | 234.5 | DEN -10.5 covers 38%; o232.5 54% |
| if Rui Hachimura plays | 113.4–121.2 | IND 29% | 3.44 / 1.41 | DEN -7.5 | 234.5 | DEN -10.5 covers 42%; o232.5 54% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Rui Hachimura (DEN) | Doubtful | 20% | 28.3 | 13.0 | 5.3 | 1.3 | 1.8 | 0.8 | 0.3 | 0.9 | 19.6 | full tables below |

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 98% | 30.7<br><sub>37,33,37,27,31</sub> | 13.1<br><sub>10,21,12,4,10</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>5,5,2,5,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 8.3<br><sub>9,10,9,9,6</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>2,3,2,0,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.1 | 2.3 | 24.2 |
| Pascal Siakam | 99% | 30.2<br><sub>36,36,36,25,34</sub> | 20.6<br><sub>18,24,22,20,20</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>1,5,5,8,5</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 3.7<br><sub>3,3,2,1,8</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 1.7<br><sub>1,2,2,1,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.4 | 1.9 | 29.2 |
| Aaron Nesmith | 98% | 28.9<br><sub>33,31,33,26,34</sub> | 14.9<br><sub>22,16,23,24,18</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>2,4,4,3,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>1,2,5,2,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>3,3,4,3,4</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.3 | 1.5 | 21.2 |
| Kelly Oubre Jr. | 98% | 26.5<br><sub>24,26,29,26,30</sub> | 12.8<br><sub>9,12,11,6,18</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>3,1,3,7,8</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>0,2,0,0,0</sub> |  | 1.5<br><sub>0,1,1,1,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.5 | 1.0 | 18.0 |
| Ivica Zubac | 98% | 26.4<br><sub>28,29,25,27,34</sub> | 12.4<br><sub>16,16,8,13,14</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 9.5<br><sub>10,13,9,8,14</sub> | 10.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>2,1,0,1,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.6 | 1.5 | 24.1 |
| Obi Toppin | 98% | 18.6<br><sub>21,17,20,23,17</sub> | 10.6<br><sub>9,16,12,25,6</sub> |  | 3.6<br><sub>1,7,5,5,2</sub> |  | 1.6<br><sub>2,2,3,0,1</sub> |  | 1.4<br><sub>3,4,2,5,1</sub> |  | 0.5 | 0.2 | 0.9 | 15.8 |
| T.J. McConnell | 86% | 16.9<br><sub>16,16,-,21,17</sub> | 8.8<br><sub>6,13,-,6,10</sub> |  | 2.4<br><sub>1,2,-,4,3</sub> |  | 5.4<br><sub>3,6,-,8,4</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.9 | 0.2 | 1.3 | 16.6 |
| Blake Wesley | 80% | 14.9<br><sub>-,16,19,27,14</sub> | 4.6<br><sub>-,7,3,2,5</sub> |  | 1.8<br><sub>-,1,3,5,0</sub> |  | 2.4<br><sub>-,1,6,6,0</sub> |  | 0.3<br><sub>-,1,1,0,1</sub> |  | 0.6 | 0.2 | 0.9 | 8.8 |
| Johnny Furphy | 98% | 12.6<br><sub>-,7,10,10,12</sub> | 4.3<br><sub>-,0,4,2,9</sub> |  | 3.0<br><sub>-,3,2,1,5</sub> |  | 1.1<br><sub>-,0,1,0,0</sub> |  | 0.3<br><sub>-,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.6 | 8.3 |
| Jalen Slawson | 98% | 12.4<br><sub>27,13,16,8,7</sub> | 3.8<br><sub>8,0,6,0,3</sub> |  | 2.7<br><sub>9,2,2,1,3</sub> |  | 1.4<br><sub>4,1,2,0,0</sub> |  | 0.3<br><sub>1,0,2,0,1</sub> |  | 0.6 | 0.5 | 0.6 | 8.0 |
| Larry Nance Jr. | 88% | 11.7<br><sub>-,16,5,11,12</sub> | 4.6<br><sub>-,7,7,4,5</sub> |  | 2.4<br><sub>-,3,1,0,3</sub> |  | 0.8<br><sub>-,2,0,0,0</sub> |  | 0.5<br><sub>-,1,1,0,1</sub> |  | 0.5 | 0.2 | 0.5 | 7.8 |
| Braden Smith | 72% | 9.4<br><sub>6,-,-,-,-</sub> | 2.9<br><sub>0,-,-,-,-</sub> |  | 1.1<br><sub>1,-,-,-,-</sub> |  | 2.1<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.6 | 6.1 |
| Jay Huff | 64% | 9.1<br><sub>10,-,10,5,-</sub> | 4.3<br><sub>0,-,0,2,-</sub> |  | 1.7<br><sub>1,-,2,1,-</sub> |  | 0.6<br><sub>1,-,0,0,-</sub> |  | 0.4<br><sub>0,-,0,0,-</sub> |  | 0.3 | 0.5 | 0.4 | 6.6 |
| Jarace Walker | 52% | 8.9<br><sub>1,-,-,4,-</sub> | 4.0<br><sub>0,-,-,3,-</sub> |  | 2.1<br><sub>0,-,-,1,-</sub> |  | 1.1<br><sub>0,-,-,0,-</sub> |  | 0.3<br><sub>0,-,-,1,-</sub> |  | 0.3 | 0.1 | 0.5 | 7.1 |
| Kobe Brown | 52% | 8.2<br><sub>1,-,-,-,-</sub> | 3.1<br><sub>2,-,-,-,-</sub> |  | 1.6<br><sub>1,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.4 |

</details>

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 36.3<br><sub>39,39,26,30,37</sub> | 27.0<br><sub>33,29,15,39,27</sub> | 26.5 · –<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>5,7,3,7,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 6.1<br><sub>10,10,5,7,7</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 3.2<br><sub>4,3,1,8,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.1 | 0.7 | 2.3 | 37.6 |
| Nikola Jokic | 99% | 36.0<br><sub>39,37,29,30,36</sub> | 25.5<br><sub>29,18,13,14,22</sub> | 24.5 · –<br><sub>o 49% · u 51%</sub> | 11.2<br><sub>11,4,8,6,14</sub> | 11.5<br><sub>o 46% · u 54%</sub> | 9.6<br><sub>9,7,12,10,14</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>2,1,1,2,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.5 | 0.8 | 3.3 | 46.3 |
| Christian Braun | 99% | 31.5<br><sub>33,33,19,18,30</sub> | 12.0<br><sub>6,9,4,9,13</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>3,5,4,2,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>3,4,1,2,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.2<br><sub>0,2,0,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.4 | 0.9 | 18.7 |
| Cameron Johnson | 99% | 29.4<br><sub>27,29,20,20,32</sub> | 13.5<br><sub>8,14,12,11,15</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>3,5,3,5,5</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>1,0,1,4,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>2,2,2,1,1</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.3 | 0.9 | 19.8 |
| Derrick Jones Jr. | 99% | 28.4<br><sub>-,21,18,23,33</sub> | 10.9<br><sub>-,12,9,12,10</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>-,3,11,4,8</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.1<br><sub>-,1,0,1,0</sub> |  | 1.1<br><sub>-,2,1,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.1 | 1.0 | 0.9 | 17.1 |
| Kris Dunn | 99% | 21.7<br><sub>-,16,20,20,26</sub> | 5.1<br><sub>-,5,4,11,0</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>-,1,3,2,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.1<br><sub>-,2,7,5,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 0.6<br><sub>-,1,1,3,0</sub> |  | 1.7 | 0.3 | 0.9 | 11.2 |
| Julian Strawther | 96% | 20.3<br><sub>22,9,17,21,25</sub> | 11.1<br><sub>10,0,13,15,19</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>1,2,3,6,3</sub> |  | 1.6<br><sub>2,1,1,2,2</sub> |  | 1.5<br><sub>2,0,1,3,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.6 | 0.1 | 1.0 | 15.6 |
| Marvin Bagley III | 99% | 14.6<br><sub>20,11,19,14,12</sub> | 6.7<br><sub>6,6,13,2,6</sub> |  | 4.0<br><sub>5,2,6,3,3</sub> |  | 0.7<br><sub>0,0,1,1,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.5 | 11.5 |
| Bryce Hopkins | 58% | 12.0<br><sub>-,-,-,-,9</sub> | 4.0<br><sub>-,-,-,-,4</sub> |  | 2.2<br><sub>-,-,-,-,5</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.5 | 6.7 |
| Ryan Nembhard | 64% | 9.1<br><sub>9,-,9,5,-</sub> | 3.1<br><sub>0,-,2,1,-</sub> |  | 1.0<br><sub>2,-,0,1,-</sub> |  | 1.7<br><sub>2,-,4,0,-</sub> |  | 0.1<br><sub>0,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.8 |
| Cam Whitmore | 58% | 8.8<br><sub>-,-,-,-,-</sub> | 4.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 6.6 |
| Tyus Jones | 52% | 7.9<br><sub>-,-,5,3,-</sub> | 2.1<br><sub>-,-,0,1,-</sub> |  | 0.8<br><sub>-,-,2,0,-</sub> |  | 1.3<br><sub>-,-,1,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.1 |
| Alpha Diallo | 52% | 7.5<br><sub>-,-,9,5,-</sub> | 2.6<br><sub>-,-,3,3,-</sub> |  | 1.3<br><sub>-,-,2,1,-</sub> |  | 0.5<br><sub>-,-,0,1,-</sub> |  | 0.2<br><sub>-,-,1,1,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.4 |
| DaRon Holmes II | 52% | 6.4<br><sub>-,-,-,4,-</sub> | 2.8<br><sub>-,-,-,2,-</sub> |  | 1.3<br><sub>-,-,-,2,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.1 | 0.1 | 0.3 | 4.5 |

</details>

<details><summary>if Rui Hachimura plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray (DEN) | 99% | 34.5<br><sub>39,39,26,30,37</sub> | 25.2<br><sub>33,29,15,39,27</sub> | 26.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>5,7,3,7,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 6.1<br><sub>10,10,5,7,7</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 3.2<br><sub>4,3,1,8,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.7 | 2.2 | 35.5 |
| Nikola Jokic (DEN) | 99% | 34.3<br><sub>39,37,29,30,36</sub> | 24.1<br><sub>29,18,13,14,22</sub> | 24.5 · –<br><sub>o 49% · u 51%</sub> | 10.9<br><sub>11,4,8,6,14</sub> | 11.5<br><sub>o 46% · u 54%</sub> | 10.0<br><sub>9,7,12,10,14</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>2,1,1,2,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.4 | 0.8 | 3.2 | 44.9 |
| Christian Braun (DEN) | 99% | 29.1<br><sub>33,33,19,18,30</sub> | 11.2<br><sub>6,9,4,9,13</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>3,5,4,2,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>3,4,1,2,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1<br><sub>0,2,0,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.4 | 0.9 | 17.5 |
| Rui Hachimura (DEN) | 100% | 28.3<br><sub>-,33,22,30,-</sub> | 13.0<br><sub>-,9,23,12,-</sub> |  | 5.3<br><sub>-,6,4,6,-</sub> |  | 1.3<br><sub>-,0,2,0,-</sub> |  | 1.8<br><sub>-,1,4,2,-</sub> |  | 0.8 | 0.3 | 0.9 | 19.6 |
| Cameron Johnson (DEN) | 99% | 26.7<br><sub>27,29,20,20,32</sub> | 12.4<br><sub>8,14,12,11,15</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>3,5,3,5,5</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>1,0,1,4,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>2,2,2,1,1</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.3 | 0.8 | 18.3 |
| Derrick Jones Jr. (DEN) | 99% | 25.2<br><sub>-,21,18,23,33</sub> | 9.7<br><sub>-,12,9,12,10</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>-,3,11,4,8</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.0<br><sub>-,1,0,1,0</sub> |  | 1.0<br><sub>-,2,1,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.9 | 0.8 | 15.3 |
| Kris Dunn (DEN) | 99% | 20.0<br><sub>-,16,20,20,26</sub> | 4.8<br><sub>-,5,4,11,0</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>-,1,3,2,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.0<br><sub>-,2,7,5,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 0.5<br><sub>-,1,1,3,0</sub> |  | 1.6 | 0.3 | 0.9 | 10.6 |
| Julian Strawther (DEN) | 96% | 18.1<br><sub>22,9,17,21,25</sub> | 9.8<br><sub>10,0,13,15,19</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>1,2,3,6,3</sub> |  | 1.6<br><sub>2,1,1,2,2</sub> |  | 1.3<br><sub>2,0,1,3,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.5 | 0.1 | 0.9 | 14.0 |
| Marvin Bagley III (DEN) | 99% | 13.5<br><sub>20,11,19,14,12</sub> | 6.5<br><sub>6,6,13,2,6</sub> |  | 3.8<br><sub>5,2,6,3,3</sub> |  | 0.7<br><sub>0,0,1,1,1</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.5 | 11.1 |
| Bryce Hopkins (DEN) | 58% | 8.6<br><sub>-,-,-,-,9</sub> | 3.0<br><sub>-,-,-,-,4</sub> |  | 1.6<br><sub>-,-,-,-,5</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.1 | 0.4 | 4.9 |
| Cam Whitmore (DEN) | 58% | 7.2<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.6 |
| Ryan Nembhard (DEN) | 64% | 7.1<br><sub>9,-,9,5,-</sub> | 2.4<br><sub>0,-,2,1,-</sub> |  | 0.8<br><sub>2,-,0,1,-</sub> |  | 1.5<br><sub>2,-,4,0,-</sub> |  | 0.1<br><sub>0,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.7 |
| Tyus Jones (DEN) | 52% | 6.3<br><sub>-,-,5,3,-</sub> | 1.8<br><sub>-,-,0,1,-</sub> |  | 0.6<br><sub>-,-,2,0,-</sub> |  | 1.1<br><sub>-,-,1,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.6 |
| Alpha Diallo (DEN) | 52% | 6.0<br><sub>-,-,9,5,-</sub> | 2.1<br><sub>-,-,3,3,-</sub> |  | 1.0<br><sub>-,-,2,1,-</sub> |  | 0.5<br><sub>-,-,0,1,-</sub> |  | 0.1<br><sub>-,-,1,1,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.6 |
| DaRon Holmes II (DEN) | 52% | 5.6<br><sub>-,-,-,4,-</sub> | 2.5<br><sub>-,-,-,2,-</sub> |  | 1.2<br><sub>-,-,-,2,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.1 | 0.1 | 0.3 | 4.0 |
| Andrew Nembhard (IND) | 98% | 30.7<br><sub>37,33,37,27,31</sub> | 13.0<br><sub>10,21,12,4,10</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>5,5,2,5,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 8.3<br><sub>9,10,9,9,6</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>2,3,2,0,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.1 | 2.3 | 24.2 |
| Pascal Siakam (IND) | 99% | 30.2<br><sub>36,36,36,25,34</sub> | 20.5<br><sub>18,24,22,20,20</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>1,5,5,8,5</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 3.8<br><sub>3,3,2,1,8</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 1.7<br><sub>1,2,2,1,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.4 | 1.9 | 29.2 |
| Aaron Nesmith (IND) | 98% | 28.9<br><sub>33,31,33,26,34</sub> | 14.9<br><sub>22,16,23,24,18</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>2,4,4,3,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>1,2,5,2,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>3,3,4,3,4</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.3 | 1.5 | 21.2 |
| Kelly Oubre Jr. (IND) | 98% | 26.5<br><sub>24,26,29,26,30</sub> | 12.7<br><sub>9,12,11,6,18</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>3,1,3,7,8</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>0,2,0,0,0</sub> |  | 1.5<br><sub>0,1,1,1,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.5 | 1.0 | 17.9 |
| Ivica Zubac (IND) | 98% | 26.3<br><sub>28,29,25,27,34</sub> | 12.4<br><sub>16,16,8,13,14</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 9.5<br><sub>10,13,9,8,14</sub> | 10.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>2,1,0,1,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 1.5 | 24.1 |
| Obi Toppin (IND) | 98% | 18.7<br><sub>21,17,20,23,17</sub> | 10.6<br><sub>9,16,12,25,6</sub> |  | 3.6<br><sub>1,7,5,5,2</sub> |  | 1.6<br><sub>2,2,3,0,1</sub> |  | 1.4<br><sub>3,4,2,5,1</sub> |  | 0.5 | 0.2 | 0.9 | 15.8 |
| T.J. McConnell (IND) | 86% | 16.9<br><sub>16,16,-,21,17</sub> | 8.7<br><sub>6,13,-,6,10</sub> |  | 2.4<br><sub>1,2,-,4,3</sub> |  | 5.4<br><sub>3,6,-,8,4</sub> |  | 0.1<br><sub>0,0,-,0,0</sub> |  | 0.9 | 0.2 | 1.3 | 16.5 |
| Blake Wesley (IND) | 80% | 15.1<br><sub>-,16,19,27,14</sub> | 4.6<br><sub>-,7,3,2,5</sub> |  | 1.8<br><sub>-,1,3,5,0</sub> |  | 2.5<br><sub>-,1,6,6,0</sub> |  | 0.3<br><sub>-,1,1,0,1</sub> |  | 0.6 | 0.2 | 0.9 | 8.8 |
| Jalen Slawson (IND) | 98% | 12.5<br><sub>27,13,16,8,7</sub> | 3.8<br><sub>8,0,6,0,3</sub> |  | 2.8<br><sub>9,2,2,1,3</sub> |  | 1.4<br><sub>4,1,2,0,0</sub> |  | 0.3<br><sub>1,0,2,0,1</sub> |  | 0.7 | 0.5 | 0.6 | 8.0 |
| Johnny Furphy (IND) | 98% | 12.4<br><sub>-,7,10,10,12</sub> | 4.3<br><sub>-,0,4,2,9</sub> |  | 2.9<br><sub>-,3,2,1,5</sub> |  | 1.0<br><sub>-,0,1,0,0</sub> |  | 0.3<br><sub>-,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.6 | 8.2 |
| Larry Nance Jr. (IND) | 88% | 11.7<br><sub>-,16,5,11,12</sub> | 4.5<br><sub>-,7,7,4,5</sub> |  | 2.4<br><sub>-,3,1,0,3</sub> |  | 0.8<br><sub>-,2,0,0,0</sub> |  | 0.5<br><sub>-,1,1,0,1</sub> |  | 0.5 | 0.2 | 0.5 | 7.8 |
| Braden Smith (IND) | 72% | 9.5<br><sub>6,-,-,-,-</sub> | 2.9<br><sub>0,-,-,-,-</sub> |  | 1.1<br><sub>1,-,-,-,-</sub> |  | 2.1<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.6 | 6.1 |
| Jay Huff (IND) | 64% | 9.1<br><sub>10,-,10,5,-</sub> | 4.3<br><sub>0,-,0,2,-</sub> |  | 1.7<br><sub>1,-,2,1,-</sub> |  | 0.6<br><sub>1,-,0,0,-</sub> |  | 0.4<br><sub>0,-,0,0,-</sub> |  | 0.3 | 0.5 | 0.4 | 6.6 |
| Jarace Walker (IND) | 52% | 8.9<br><sub>1,-,-,4,-</sub> | 3.9<br><sub>0,-,-,3,-</sub> |  | 2.1<br><sub>0,-,-,1,-</sub> |  | 1.1<br><sub>0,-,-,0,-</sub> |  | 0.3<br><sub>0,-,-,1,-</sub> |  | 0.3 | 0.1 | 0.5 | 7.0 |
| Kobe Brown (IND) | 52% | 8.1<br><sub>1,-,-,-,-</sub> | 3.0<br><sub>2,-,-,-,-</sub> |  | 1.5<br><sub>1,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.3 |

</details>


### MIN @ GSW
Out: Jimmy Butler III (GSW), De'Anthony Melton (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW), Joan Beringer (MIN), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN), Bones Hyland (MIN), Terrence Shannon Jr. (MIN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.7–116.3 | MIN 37% | 2.69 / 1.59 | GSW -4.5 | 227.5 | GSW +1.5 covers 66%; o225.5 55% |
| Expected (weighted by chance each plays) | 112.4–115.8 | MIN 41% | 2.45 / 1.69 | GSW -3.5 | 228.5 | GSW +1.5 covers 62%; o225.5 56% |
| if Jonathan Kuminga plays | 113.0–115.1 | MIN 44% | 2.26 / 1.79 | GSW -2.5 | 228.5 | GSW +1.5 covers 59%; o225.5 55% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jonathan Kuminga (MIN) | Questionable | 55% | 34.8 | 17.3 | 6.0 | 3.0 | 1.6 | 1.0 | 0.6 | 2.5 | 26.4 | full tables below |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels | 96% | 37.5<br><sub>39,39,32,36,36</sub> | 22.3<br><sub>15,24,13,9,22</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 6.6<br><sub>5,8,4,6,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 4.5<br><sub>4,4,0,2,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>1,2,1,0,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.5 | 0.9 | 2.9 | 33.4 |
| Ayo Dosunmu | 99% | 37.3<br><sub>42,39,24,36,35</sub> | 22.5<br><sub>28,16,7,14,18</sub> | 18.5 · –<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>10,4,2,2,7</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.1<br><sub>3,4,1,6,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>1,2,1,0,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.4 | 0.4 | 2.9 | 32.0 |
| LaMelo Ball | 99% | 35.5<br><sub>39,32,35,31,35</sub> | 24.7<br><sub>22,28,39,11,21</sub> | 21.5 · –<br><sub>o 52% · u 48%</sub> | 5.1<br><sub>5,3,4,5,6</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 8.5<br><sub>17,8,7,8,4</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>5,2,6,1,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.5 | 0.2 | 3.9 | 38.3 |
| Rudy Gobert | 96% | 34.5<br><sub>18,40,36,40,33</sub> | 12.8<br><sub>5,13,13,23,10</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 11.9<br><sub>5,10,14,18,13</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>3,1,6,3,5</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.1 | 1.7 | 27.8 |
| Trey Lyles | 99% | 31.3<br><sub>26,17,22,20,27</sub> | 12.5<br><sub>21,2,7,8,9</sub> |  | 7.0<br><sub>7,4,5,3,6</sub> |  | 2.2<br><sub>2,4,1,0,3</sub> |  | 1.9<br><sub>4,0,1,2,1</sub> |  | 0.9 | 0.5 | 1.2 | 21.7 |
| Zyon Pullin | 96% | 26.6<br><sub>18,3,19,5,24</sub> | 10.3<br><sub>2,0,7,0,9</sub> |  | 2.9<br><sub>2,0,1,2,1</sub> |  | 3.9<br><sub>2,1,4,3,1</sub> |  | 0.4<br><sub>0,0,0,0,1</sub> |  | 0.9 | 0.2 | 1.3 | 17.2 |
| Johni Broome | 80% | 13.4<br><sub>5,3,2,-,10</sub> | 3.7<br><sub>2,0,0,-,2</sub> |  | 4.0<br><sub>3,1,1,-,4</sub> |  | 0.7<br><sub>0,0,0,-,2</sub> |  | 0.2<br><sub>0,0,0,-,0</sub> |  | 0.5 | 0.6 | 0.7 | 8.4 |
| Cody Williams | 30% | 12.2<br><sub>-,-,-,-,-</sub> | 1.1<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.5 | 3.2 |
| Isaiah Evans | 25% | 11.4<br><sub>-,-,-,-,-</sub> | 10.1<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.4 | 12.9 |
| Rocco Zikarsky | 43% | 10.1<br><sub>-,-,-,3,-</sub> | 3.0<br><sub>-,-,-,0,-</sub> |  | 3.0<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.8 | 0.5 | 6.6 |

</details>

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 99% | 34.7<br><sub>37,34,33,37,34</sub> | 17.1<br><sub>14,15,29,24,16</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>6,5,4,5,5</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 4.1<br><sub>4,3,11,1,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>2,3,7,5,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.3 | 1.7 | 26.3 |
| Yaxel Lendeborg | 99% | 34.0<br><sub>29,34,33,34,36</sub> | 18.3<br><sub>6,26,13,9,15</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 7.1<br><sub>2,6,4,10,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 4.7<br><sub>6,4,6,8,8</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>0,2,1,1,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.8 | 2.7 | 30.1 |
| Stephen Curry | 82% | 31.1<br><sub>34,31,-,31,30</sub> | 28.7<br><sub>19,31,-,32,23</sub> | 26.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>7,2,-,10,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>7,6,-,3,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>2,6,-,5,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.4 | 2.6 | 36.9 |
| Gui Santos | 99% | 24.8<br><sub>27,24,27,23,30</sub> | 10.2<br><sub>12,2,18,2,17</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>4,5,3,1,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>2,3,3,2,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0<br><sub>0,0,4,0,1</sub> |  | 0.8 | 0.4 | 1.4 | 16.7 |
| Draymond Green | 66% | 24.7<br><sub>-,-,-,31,20</sub> | 5.8<br><sub>-,-,-,4,3</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>-,-,-,5,2</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>-,-,-,8,2</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.9 | 0.6 | 2.2 | 15.0 |
| Brandon Williams | 98% | 17.6<br><sub>18,19,16,16,20</sub> | 11.5<br><sub>12,11,4,17,9</sub> |  | 2.2<br><sub>0,3,1,1,4</sub> |  | 2.3<br><sub>2,2,3,2,3</sub> |  | 0.7<br><sub>0,0,0,2,0</sub> |  | 0.7 | 0.3 | 1.4 | 16.0 |
| Al Horford | 99% | 17.1<br><sub>22,18,-,13,24</sub> | 5.3<br><sub>9,2,-,0,12</sub> |  | 3.7<br><sub>6,3,-,1,7</sub> |  | 1.8<br><sub>4,1,-,0,2</sub> |  | 0.8<br><sub>3,0,-,0,2</sub> |  | 0.4 | 0.9 | 0.5 | 10.8 |
| Will Richard | 88% | 16.2<br><sub>13,16,25,11,14</sub> | 4.7<br><sub>12,3,15,0,0</sub> |  | 2.0<br><sub>1,6,2,0,2</sub> |  | 0.9<br><sub>1,0,1,0,2</sub> |  | 0.5<br><sub>4,1,1,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 7.7 |
| Charles Bassey | 99% | 15.6<br><sub>24,29,30,16,5</sub> | 7.3<br><sub>8,13,13,12,2</sub> |  | 5.6<br><sub>4,13,13,5,2</sub> |  | 1.0<br><sub>4,3,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.9 | 13.9 |
| Gary Payton II | 98% | 14.9<br><sub>24,19,13,13,14</sub> | 5.8<br><sub>18,11,4,4,4</sub> |  | 2.9<br><sub>3,7,3,5,5</sub> |  | 1.2<br><sub>3,5,1,1,1</sub> |  | 0.4<br><sub>2,1,0,0,0</sub> |  | 0.8 | 0.2 | 0.7 | 10.0 |
| Georges Niang | 99% | 13.5<br><sub>14,17,15,16,12</sub> | 5.4<br><sub>2,2,11,5,7</sub> |  | 1.8<br><sub>1,1,2,4,0</sub> |  | 1.0<br><sub>3,3,3,2,2</sub> |  | 0.7<br><sub>0,0,1,1,1</sub> |  | 0.3 | 0.1 | 0.7 | 8.2 |
| LJ Cryer | 47% | 8.8<br><sub>-,-,15,-,-</sub> | 4.5<br><sub>-,-,5,-,-</sub> |  | 0.8<br><sub>-,-,2,-,-</sub> |  | 0.8<br><sub>-,-,1,-,-</sub> |  | 0.6<br><sub>-,-,1,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 6.1 |
| Graham Ike | 58% | 7.4<br><sub>-,-,18,-,-</sub> | 2.9<br><sub>-,-,4,-,-</sub> |  | 1.6<br><sub>-,-,2,-,-</sub> |  | 0.9<br><sub>-,-,4,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 5.4 |
| Malevy Leons | 38% | 6.8<br><sub>-,-,14,-,-</sub> | 2.1<br><sub>-,-,2,-,-</sub> |  | 1.3<br><sub>-,-,3,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.3 | 3.8 |

</details>

<details><summary>if Jonathan Kuminga plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 99% | 34.8<br><sub>37,34,33,37,34</sub> | 17.1<br><sub>14,15,29,24,16</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>6,5,4,5,5</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 4.1<br><sub>4,3,11,1,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>2,3,7,5,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.3 | 1.7 | 26.2 |
| Yaxel Lendeborg (GSW) | 99% | 34.0<br><sub>29,34,33,34,36</sub> | 18.2<br><sub>6,26,13,9,15</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 7.1<br><sub>2,6,4,10,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 4.7<br><sub>6,4,6,8,8</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>0,2,1,1,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.8 | 2.7 | 30.0 |
| Stephen Curry (GSW) | 82% | 31.1<br><sub>34,31,-,31,30</sub> | 28.5<br><sub>19,31,-,32,23</sub> | 26.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>7,2,-,10,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>7,6,-,3,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.4<br><sub>2,6,-,5,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.4 | 2.6 | 36.8 |
| Gui Santos (GSW) | 99% | 25.0<br><sub>27,24,27,23,30</sub> | 10.2<br><sub>12,2,18,2,17</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>4,5,3,1,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>2,3,3,2,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0<br><sub>0,0,4,0,1</sub> |  | 0.9 | 0.4 | 1.4 | 16.8 |
| Draymond Green (GSW) | 66% | 24.8<br><sub>-,-,-,31,20</sub> | 5.9<br><sub>-,-,-,4,3</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>-,-,-,5,2</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>-,-,-,8,2</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.9 | 0.6 | 2.2 | 15.0 |
| Brandon Williams (GSW) | 98% | 17.5<br><sub>18,19,16,16,20</sub> | 11.4<br><sub>12,11,4,17,9</sub> |  | 2.2<br><sub>0,3,1,1,4</sub> |  | 2.3<br><sub>2,2,3,2,3</sub> |  | 0.7<br><sub>0,0,0,2,0</sub> |  | 0.7 | 0.3 | 1.4 | 15.9 |
| Al Horford (GSW) | 99% | 17.0<br><sub>22,18,-,13,24</sub> | 5.3<br><sub>9,2,-,0,12</sub> |  | 3.7<br><sub>6,3,-,1,7</sub> |  | 1.7<br><sub>4,1,-,0,2</sub> |  | 0.7<br><sub>3,0,-,0,2</sub> |  | 0.4 | 0.8 | 0.5 | 10.7 |
| Will Richard (GSW) | 88% | 16.0<br><sub>13,16,25,11,14</sub> | 4.6<br><sub>12,3,15,0,0</sub> |  | 2.0<br><sub>1,6,2,0,2</sub> |  | 0.9<br><sub>1,0,1,0,2</sub> |  | 0.5<br><sub>4,1,1,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 7.6 |
| Charles Bassey (GSW) | 99% | 15.6<br><sub>24,29,30,16,5</sub> | 7.2<br><sub>8,13,13,12,2</sub> |  | 5.6<br><sub>4,13,13,5,2</sub> |  | 1.0<br><sub>4,3,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.9 | 13.8 |
| Gary Payton II (GSW) | 98% | 14.9<br><sub>24,19,13,13,14</sub> | 5.8<br><sub>18,11,4,4,4</sub> |  | 2.9<br><sub>3,7,3,5,5</sub> |  | 1.2<br><sub>3,5,1,1,1</sub> |  | 0.4<br><sub>2,1,0,0,0</sub> |  | 0.8 | 0.2 | 0.7 | 9.9 |
| Georges Niang (GSW) | 99% | 13.6<br><sub>14,17,15,16,12</sub> | 5.3<br><sub>2,2,11,5,7</sub> |  | 1.8<br><sub>1,1,2,4,0</sub> |  | 1.0<br><sub>3,3,3,2,2</sub> |  | 0.7<br><sub>0,0,1,1,1</sub> |  | 0.3 | 0.1 | 0.7 | 8.2 |
| LJ Cryer (GSW) | 47% | 8.9<br><sub>-,-,15,-,-</sub> | 4.5<br><sub>-,-,5,-,-</sub> |  | 0.8<br><sub>-,-,2,-,-</sub> |  | 0.8<br><sub>-,-,1,-,-</sub> |  | 0.6<br><sub>-,-,1,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 6.1 |
| Graham Ike (GSW) | 58% | 7.5<br><sub>-,-,18,-,-</sub> | 2.9<br><sub>-,-,4,-,-</sub> |  | 1.6<br><sub>-,-,2,-,-</sub> |  | 0.9<br><sub>-,-,4,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 5.5 |
| Malevy Leons (GSW) | 38% | 6.6<br><sub>-,-,14,-,-</sub> | 2.0<br><sub>-,-,2,-,-</sub> |  | 1.3<br><sub>-,-,3,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.3 | 3.7 |
| Jaden McDaniels (MIN) | 96% | 36.8<br><sub>39,39,32,36,36</sub> | 19.3<br><sub>15,24,13,9,22</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 6.5<br><sub>5,8,4,6,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 4.2<br><sub>4,4,0,2,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>1,2,1,0,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.4 | 0.9 | 2.4 | 30.0 |
| Ayo Dosunmu (MIN) | 99% | 36.5<br><sub>42,39,24,36,35</sub> | 20.5<br><sub>28,16,7,14,18</sub> | 18.5 · –<br><sub>o 53% · u 47%</sub> | 4.3<br><sub>10,4,2,2,7</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.7<br><sub>3,4,1,6,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>1,2,1,0,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.4 | 0.4 | 2.4 | 29.5 |
| LaMelo Ball (MIN) | 99% | 34.8<br><sub>39,32,35,31,35</sub> | 23.0<br><sub>22,28,39,11,21</sub> | 21.5 · –<br><sub>o 52% · u 48%</sub> | 5.1<br><sub>5,3,4,5,6</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 8.1<br><sub>17,8,7,8,4</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>5,2,6,1,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.5 | 0.2 | 3.6 | 36.2 |
| Jonathan Kuminga (MIN) | 100% | 34.8<br><sub>34,37,29,37,-</sub> | 17.3<br><sub>18,20,7,23,-</sub> | 15.5 · – | 6.0<br><sub>5,7,6,8,-</sub> | 5.5 | 3.0<br><sub>2,1,3,2,-</sub> | 2.5 | 1.6<br><sub>3,3,0,2,-</sub> | 1.5 | 1.0 | 0.6 | 2.5 | 26.4 |
| Rudy Gobert (MIN) | 96% | 34.0<br><sub>18,40,36,40,33</sub> | 11.9<br><sub>5,13,13,23,10</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 11.6<br><sub>5,10,14,18,13</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>3,1,6,3,5</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.2 | 1.5 | 26.2 |
| Trey Lyles (MIN) | 99% | 25.8<br><sub>26,17,22,20,27</sub> | 9.5<br><sub>21,2,7,8,9</sub> |  | 5.7<br><sub>7,4,5,3,6</sub> |  | 1.6<br><sub>2,4,1,0,3</sub> |  | 1.4<br><sub>4,0,1,2,1</sub> |  | 0.7 | 0.4 | 0.9 | 16.9 |
| Zyon Pullin (MIN) | 96% | 21.8<br><sub>18,3,19,5,24</sub> | 8.2<br><sub>2,0,7,0,9</sub> |  | 2.4<br><sub>2,0,1,2,1</sub> |  | 3.2<br><sub>2,1,4,3,1</sub> |  | 0.3<br><sub>0,0,0,0,1</sub> |  | 0.8 | 0.2 | 1.1 | 13.7 |
| Johni Broome (MIN) | 80% | 9.1<br><sub>5,3,2,-,10</sub> | 2.5<br><sub>2,0,0,-,2</sub> |  | 2.7<br><sub>3,1,1,-,4</sub> |  | 0.5<br><sub>0,0,0,-,2</sub> |  | 0.1<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.4 | 0.5 | 5.7 |
| Cody Williams (MIN) | 30% | 7.9<br><sub>-,-,-,-,-</sub> | 0.8<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 2.1 |
| Rocco Zikarsky (MIN) | 43% | 7.7<br><sub>-,-,-,3,-</sub> | 2.5<br><sub>-,-,-,0,-</sub> |  | 2.4<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.6 | 0.4 | 5.3 |
| Isaiah Evans (MIN) | 25% | 6.7<br><sub>-,-,-,-,-</sub> | 6.1<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 7.9 |

</details>


### PHI @ LAC
Out: Bradley Beal (LAC), Isaiah Jackson (LAC), Ariel Hukporti (PHI)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 114.1–108.2 | PHI 66% | 1.51 / 2.95 | LAC +6.5 | 222.5 | LAC +8.5 covers 57%; o219.5 56% |
| Expected (weighted by chance each plays) | 113.6–108.9 | PHI 63% | 1.59 / 2.69 | LAC +4.5 | 222.5 | LAC +8.5 covers 61%; o219.5 57% |
| if Joel Embiid plays | 114.4–108.8 | PHI 66% | 1.53 / 2.90 | LAC +5.5 | 223.5 | LAC +8.5 covers 58%; o219.5 58% |
| if Darius Garland plays | 113.3–109.0 | PHI 62% | 1.62 / 2.61 | LAC +4.5 | 222.5 | LAC +8.5 covers 62%; o219.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Joel Embiid (PHI) | Doubtful | 20% | 27.9 | 18.9 | 7.0 | 3.9 | 0.8 | 0.7 | 0.9 | 2.5 | 29.9 | full tables below |
| Darius Garland (LAC) | Day-To-Day | 70% | 29.6 | 18.0 | 2.6 | 6.7 | 2.4 | 0.8 | 0.2 | 3.1 | 27.3 | full tables below |

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 98% | 34.6<br><sub>31,33,36,31,37</sub> | 24.0<br><sub>15,31,18,17,29</sub> | 25.5 · –<br><sub>o 45% · u 55%</sub> | 3.4<br><sub>3,2,1,6,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>2,4,3,2,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>1,5,1,0,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.3 | 0.5 | 2.1 | 32.4 |
| VJ Edgecombe | 99% | 32.9<br><sub>34,40,37,29,31</sub> | 13.7<br><sub>5,16,9,7,21</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>3,5,7,1,6</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>4,4,5,3,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>1,3,0,1,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.5 | 0.4 | 1.5 | 23.4 |
| LeBron James | 99% | 32.3<br><sub>29,38,34,-,32</sub> | 18.4<br><sub>14,21,21,-,24</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 6.5<br><sub>1,7,5,-,12</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 6.5<br><sub>6,6,9,-,6</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>2,3,5,-,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.4 | 2.5 | 31.4 |
| Jaylen Brown | 99% | 30.2<br><sub>-,25,32,31,26</sub> | 20.3<br><sub>-,6,25,20,12</sub> | 20.5 · –<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>-,3,3,5,3</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 3.5<br><sub>-,2,2,6,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>-,0,1,2,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.4 | 2.5 | 29.0 |
| Dean Wade | 91% | 21.6<br><sub>-,23,21,23,22</sub> | 4.0<br><sub>-,3,6,6,5</sub> |  | 3.9<br><sub>-,5,1,5,4</sub> |  | 1.4<br><sub>-,4,1,2,3</sub> |  | 0.5<br><sub>-,1,2,2,1</sub> |  | 0.7 | 0.3 | 0.5 | 9.2 |
| Kentavious Caldwell-Pope | 99% | 19.8<br><sub>25,16,22,20,17</sub> | 5.1<br><sub>6,0,3,5,6</sub> |  | 2.1<br><sub>2,1,3,4,3</sub> |  | 1.3<br><sub>1,2,1,1,0</sub> |  | 0.7<br><sub>0,0,1,1,2</sub> |  | 0.8 | 0.2 | 0.6 | 8.5 |
| Anfernee Simons | 99% | 19.0<br><sub>20,12,14,26,18</sub> | 8.3<br><sub>8,2,5,12,9</sub> |  | 1.5<br><sub>1,1,0,2,1</sub> |  | 1.3<br><sub>1,0,0,2,4</sub> |  | 1.4<br><sub>2,0,1,2,3</sub> |  | 0.5 | 0.1 | 0.7 | 11.2 |
| Dominick Barlow | 91% | 18.1<br><sub>14,18,14,13,23</sub> | 6.5<br><sub>6,2,4,4,10</sub> |  | 4.0<br><sub>2,4,2,1,4</sub> |  | 0.8<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.7 | 0.7 | 0.6 | 11.2 |
| Adem Bona | 99% | 16.0<br><sub>14,4,25,19,17</sub> | 4.5<br><sub>2,0,4,8,4</sub> |  | 4.2<br><sub>3,0,3,5,2</sub> |  | 0.7<br><sub>1,0,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.8 | 0.8 | 9.4 |
| Jabari Walker | 98% | 9.8<br><sub>9,-,6,20,5</sub> | 3.6<br><sub>3,-,1,9,0</sub> |  | 2.6<br><sub>1,-,1,1,3</sub> |  | 0.5<br><sub>0,-,0,0,1</sub> |  | 0.2<br><sub>1,-,0,2,0</sub> |  | 0.3 | 0.1 | 0.4 | 6.8 |
| Justin Edwards | 66% | 7.6<br><sub>12,-,-,7,4</sub> | 3.0<br><sub>6,-,-,5,0</sub> |  | 1.0<br><sub>0,-,-,2,1</sub> |  | 0.5<br><sub>1,-,-,1,0</sub> |  | 0.3<br><sub>2,-,-,1,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.5 |
| Rayan Rupert | 58% | 6.8<br><sub>-,-,-,5,-</sub> | 2.5<br><sub>-,-,-,2,-</sub> |  | 1.4<br><sub>-,-,-,1,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.5 |
| Tacko Fall | 71% | 6.6<br><sub>2,-,-,8,4</sub> | 2.5<br><sub>0,-,-,2,6</sub> |  | 1.9<br><sub>0,-,-,0,3</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.5 | 0.4 | 4.5 |
| Labaron Philon Jr. | 67% | 6.6<br><sub>14,-,-,7,4</sub> | 2.9<br><sub>7,-,-,0,0</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.9<br><sub>2,-,-,2,1</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.5 |
| Caleb Love | 63% | 5.7<br><sub>9,-,-,-,-</sub> | 2.5<br><sub>3,-,-,-,-</sub> |  | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.6 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram | 98% | 31.8<br><sub>9,30,24,36,29</sub> | 19.3<br><sub>5,22,6,11,19</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>4,3,3,3,1</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>3,2,0,6,0</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>0,3,1,1,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.7 | 0.6 | 2.9 | 28.0 |
| Aaron Gordon | 99% | 28.7<br><sub>-,-,23,32,22</sub> | 13.2<br><sub>-,-,13,19,10</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>-,-,7,4,6</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>-,-,1,5,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.1<br><sub>-,-,0,2,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.7 | 0.4 | 1.5 | 21.7 |
| Max Strus | 99% | 28.3<br><sub>26,36,20,37,20</sub> | 10.3<br><sub>8,25,5,18,5</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>2,5,4,12,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>2,2,1,4,2</sub> |  | 2.0<br><sub>2,7,1,4,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.6 | 0.1 | 1.4 | 18.7 |
| Baba Miller | 88% | 26.8<br><sub>31,26,23,27,30</sub> | 11.6<br><sub>7,15,7,11,10</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>5,9,5,6,10</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>3,3,4,3,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.7<br><sub>1,0,0,1,1</sub> |  | 0.8 | 0.6 | 1.7 | 19.8 |
| Brook Lopez | 99% | 25.5<br><sub>18,28,20,22,22</sub> | 12.7<br><sub>9,21,12,18,14</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>2,8,0,7,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>2,1,1,3,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>3,3,4,5,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.5 | 1.0 | 1.1 | 19.5 |
| Keaton Wagler | 99% | 24.2<br><sub>24,28,31,-,17</sub> | 12.3<br><sub>20,9,7,-,7</sub> | 14.5 · –<br><sub>o 44% · u 56%</sub> | 3.8<br><sub>4,3,5,-,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.9<br><sub>1,2,2,-,1</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.3<br><sub>3,1,0,-,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.1 | 1.8 | 19.0 |
| Kobe Sanders | 96% | 23.6<br><sub>26,29,19,26,18</sub> | 8.8<br><sub>6,9,4,16,4</sub> |  | 2.8<br><sub>2,0,1,4,2</sub> |  | 2.0<br><sub>0,2,2,0,2</sub> |  | 1.3<br><sub>0,1,0,4,1</sub> |  | 0.8 | 0.2 | 1.2 | 13.6 |
| Jalen Pickett | 63% | 22.2<br><sub>12,-,23,17,25</sub> | 7.6<br><sub>8,-,5,6,7</sub> |  | 2.5<br><sub>1,-,0,0,3</sub> |  | 4.3<br><sub>3,-,5,5,7</sub> |  | 1.1<br><sub>2,-,1,0,2</sub> |  | 0.6 | 0.2 | 1.2 | 14.5 |
| Gradey Dick | 80% | 20.1<br><sub>18,17,19,13,20</sub> | 8.2<br><sub>5,5,2,5,7</sub> |  | 4.1<br><sub>0,6,11,3,6</sub> |  | 1.5<br><sub>0,2,3,3,2</sub> |  | 0.8<br><sub>1,1,0,1,0</sub> |  | 0.6 | 0.2 | 0.9 | 13.7 |
| Yanic Konan Niederhauser | 91% | 17.4<br><sub>20,-,20,15,14</sub> | 6.3<br><sub>9,-,10,8,7</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 5.0<br><sub>7,-,6,5,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 0.8<br><sub>0,-,0,0,2</sub> |  | 0.2<br><sub>0,-,1,0,0</sub> |  | 0.4 | 0.8 | 1.2 | 12.1 |
| Cam Christie | 67% | 13.5<br><sub>15,-,9,6,9</sub> | 5.0<br><sub>7,-,11,0,2</sub> |  | 2.0<br><sub>1,-,3,0,1</sub> |  | 1.2<br><sub>2,-,1,1,1</sub> |  | 0.5<br><sub>1,-,3,0,0</sub> |  | 0.5 | 0.1 | 0.7 | 8.2 |
| Nick Martinelli | 58% | 11.8<br><sub>11,-,9,-,7</sub> | 5.1<br><sub>4,-,6,-,6</sub> |  | 3.3<br><sub>5,-,1,-,2</sub> |  | 1.0<br><sub>3,-,0,-,0</sub> |  | 0.3<br><sub>0,-,0,-,0</sub> |  | 0.4 | 0.2 | 0.6 | 9.4 |
| Zeke Nnaji | 52% | 11.2<br><sub>-,-,-,-,7</sub> | 4.0<br><sub>-,-,-,-,2</sub> |  | 2.4<br><sub>-,-,-,-,3</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.5 | 0.5 | 7.0 |

</details>

<details><summary>if Darius Garland plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram (LAC) | 98% | 31.1<br><sub>9,30,24,36,29</sub> | 17.6<br><sub>5,22,6,11,19</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>4,3,3,3,1</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>3,2,0,6,0</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>0,3,1,1,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.7 | 0.6 | 2.8 | 25.9 |
| Darius Garland (LAC) | 100% | 29.6<br><sub>27,37,-,8,-</sub> | 18.0<br><sub>16,18,-,2,-</sub> |  | 2.6<br><sub>2,3,-,0,-</sub> |  | 6.7<br><sub>7,13,-,2,-</sub> |  | 2.4<br><sub>2,1,-,0,-</sub> |  | 0.8 | 0.2 | 3.1 | 27.3 |
| Aaron Gordon (LAC) | 99% | 27.4<br><sub>-,-,23,32,22</sub> | 11.9<br><sub>-,-,13,19,10</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>-,-,7,4,6</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.6<br><sub>-,-,1,5,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.0<br><sub>-,-,0,2,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.6 | 0.4 | 1.4 | 19.8 |
| Max Strus (LAC) | 99% | 24.9<br><sub>26,36,20,37,20</sub> | 8.6<br><sub>8,25,5,18,5</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>2,5,4,12,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>2,2,1,4,2</sub> |  | 1.6<br><sub>2,7,1,4,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.6 | 0.1 | 1.1 | 15.5 |
| Brook Lopez (LAC) | 99% | 23.5<br><sub>18,28,20,22,22</sub> | 11.2<br><sub>9,21,12,18,14</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>2,8,0,7,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>2,1,1,3,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.5<br><sub>3,3,4,5,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.5 | 1.0 | 0.9 | 17.4 |
| Baba Miller (LAC) | 88% | 21.6<br><sub>31,26,23,27,30</sub> | 8.8<br><sub>7,15,7,11,10</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 4.2<br><sub>5,9,5,6,10</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>3,3,4,3,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.5<br><sub>1,0,0,1,1</sub> |  | 0.6 | 0.6 | 1.3 | 15.1 |
| Keaton Wagler (LAC) | 99% | 20.8<br><sub>24,28,31,-,17</sub> | 10.2<br><sub>20,9,7,-,7</sub> | 14.5 · –<br><sub>o 44% · u 56%</sub> | 3.3<br><sub>4,3,5,-,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>1,2,2,-,1</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.0<br><sub>3,1,0,-,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.6 | 0.1 | 1.4 | 15.5 |
| Kobe Sanders (LAC) | 96% | 19.1<br><sub>26,29,19,26,18</sub> | 6.6<br><sub>6,9,4,16,4</sub> |  | 2.2<br><sub>2,0,1,4,2</sub> |  | 1.4<br><sub>0,2,2,0,2</sub> |  | 0.9<br><sub>0,1,0,4,1</sub> |  | 0.6 | 0.2 | 0.9 | 10.2 |
| Jalen Pickett (LAC) | 63% | 18.5<br><sub>12,-,23,17,25</sub> | 6.1<br><sub>8,-,5,6,7</sub> |  | 2.1<br><sub>1,-,0,0,3</sub> |  | 3.3<br><sub>3,-,5,5,7</sub> |  | 0.9<br><sub>2,-,1,0,2</sub> |  | 0.5 | 0.1 | 0.9 | 11.5 |
| Gradey Dick (LAC) | 80% | 16.2<br><sub>18,17,19,13,20</sub> | 6.5<br><sub>5,5,2,5,7</sub> |  | 3.3<br><sub>0,6,11,3,6</sub> |  | 1.1<br><sub>0,2,3,3,2</sub> |  | 0.6<br><sub>1,1,0,1,0</sub> |  | 0.5 | 0.1 | 0.7 | 10.8 |
| Yanic Konan Niederhauser (LAC) | 91% | 15.0<br><sub>20,-,20,15,14</sub> | 5.5<br><sub>9,-,10,8,7</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 4.3<br><sub>7,-,6,5,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 0.6<br><sub>0,-,0,0,2</sub> |  | 0.1<br><sub>0,-,1,0,0</sub> |  | 0.3 | 0.7 | 1.0 | 10.4 |
| Nick Martinelli (LAC) | 58% | 9.7<br><sub>11,-,9,-,7</sub> | 4.7<br><sub>4,-,6,-,6</sub> |  | 2.7<br><sub>5,-,1,-,2</sub> |  | 0.8<br><sub>3,-,0,-,0</sub> |  | 0.3<br><sub>0,-,0,-,0</sub> |  | 0.4 | 0.2 | 0.5 | 8.1 |
| Cam Christie (LAC) | 67% | 9.3<br><sub>15,-,9,6,9</sub> | 3.7<br><sub>7,-,11,0,2</sub> |  | 1.4<br><sub>1,-,3,0,1</sub> |  | 0.8<br><sub>2,-,1,1,1</sub> |  | 0.3<br><sub>1,-,3,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 5.8 |
| Zeke Nnaji (LAC) | 52% | 8.1<br><sub>-,-,-,-,7</sub> | 3.0<br><sub>-,-,-,-,2</sub> |  | 1.8<br><sub>-,-,-,-,3</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.3 | 0.4 | 5.2 |
| Tyrese Maxey (PHI) | 98% | 34.6<br><sub>31,33,36,31,37</sub> | 24.0<br><sub>15,31,18,17,29</sub> | 25.5 · –<br><sub>o 45% · u 55%</sub> | 3.4<br><sub>3,2,1,6,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>2,4,3,2,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>1,5,1,0,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.2 | 0.5 | 2.1 | 32.5 |
| VJ Edgecombe (PHI) | 99% | 32.9<br><sub>34,40,37,29,31</sub> | 13.7<br><sub>5,16,9,7,21</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>3,5,7,1,6</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>4,4,5,3,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>1,3,0,1,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.5 | 0.4 | 1.5 | 23.4 |
| LeBron James (PHI) | 99% | 32.4<br><sub>29,38,34,-,32</sub> | 18.3<br><sub>14,21,21,-,24</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 6.6<br><sub>1,7,5,-,12</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 6.4<br><sub>6,6,9,-,6</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>2,3,5,-,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.4 | 2.5 | 31.3 |
| Jaylen Brown (PHI) | 99% | 30.2<br><sub>-,25,32,31,26</sub> | 20.3<br><sub>-,6,25,20,12</sub> | 20.5 · –<br><sub>o 46% · u 54%</sub> | 5.1<br><sub>-,3,3,5,3</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 3.5<br><sub>-,2,2,6,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>-,0,1,2,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.4 | 2.5 | 28.9 |
| Dean Wade (PHI) | 91% | 21.7<br><sub>-,23,21,23,22</sub> | 4.0<br><sub>-,3,6,6,5</sub> |  | 3.9<br><sub>-,5,1,5,4</sub> |  | 1.4<br><sub>-,4,1,2,3</sub> |  | 0.5<br><sub>-,1,2,2,1</sub> |  | 0.7 | 0.3 | 0.5 | 9.2 |
| Kentavious Caldwell-Pope (PHI) | 99% | 19.9<br><sub>25,16,22,20,17</sub> | 5.1<br><sub>6,0,3,5,6</sub> |  | 2.1<br><sub>2,1,3,4,3</sub> |  | 1.3<br><sub>1,2,1,1,0</sub> |  | 0.7<br><sub>0,0,1,1,2</sub> |  | 0.8 | 0.2 | 0.6 | 8.5 |
| Anfernee Simons (PHI) | 99% | 19.0<br><sub>20,12,14,26,18</sub> | 8.3<br><sub>8,2,5,12,9</sub> |  | 1.6<br><sub>1,1,0,2,1</sub> |  | 1.3<br><sub>1,0,0,2,4</sub> |  | 1.4<br><sub>2,0,1,2,3</sub> |  | 0.5 | 0.1 | 0.7 | 11.2 |
| Dominick Barlow (PHI) | 91% | 18.0<br><sub>14,18,14,13,23</sub> | 6.4<br><sub>6,2,4,4,10</sub> |  | 4.0<br><sub>2,4,2,1,4</sub> |  | 0.8<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.7 | 0.7 | 0.6 | 11.2 |
| Adem Bona (PHI) | 99% | 16.0<br><sub>14,4,25,19,17</sub> | 4.4<br><sub>2,0,4,8,4</sub> |  | 4.3<br><sub>3,0,3,5,2</sub> |  | 0.7<br><sub>1,0,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.8 | 0.8 | 9.4 |
| Jabari Walker (PHI) | 98% | 9.8<br><sub>9,-,6,20,5</sub> | 3.6<br><sub>3,-,1,9,0</sub> |  | 2.6<br><sub>1,-,1,1,3</sub> |  | 0.5<br><sub>0,-,0,0,1</sub> |  | 0.2<br><sub>1,-,0,2,0</sub> |  | 0.3 | 0.1 | 0.4 | 6.7 |
| Justin Edwards (PHI) | 66% | 7.4<br><sub>12,-,-,7,4</sub> | 3.0<br><sub>6,-,-,5,0</sub> |  | 1.0<br><sub>0,-,-,2,1</sub> |  | 0.5<br><sub>1,-,-,1,0</sub> |  | 0.3<br><sub>2,-,-,1,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.5 |
| Rayan Rupert (PHI) | 58% | 6.8<br><sub>-,-,-,5,-</sub> | 2.5<br><sub>-,-,-,2,-</sub> |  | 1.4<br><sub>-,-,-,1,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.5 |
| Tacko Fall (PHI) | 71% | 6.6<br><sub>2,-,-,8,4</sub> | 2.5<br><sub>0,-,-,2,6</sub> |  | 1.9<br><sub>0,-,-,0,3</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.5 | 0.4 | 4.6 |
| Labaron Philon Jr. (PHI) | 67% | 6.6<br><sub>14,-,-,7,4</sub> | 2.9<br><sub>7,-,-,0,0</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.9<br><sub>2,-,-,2,1</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.5 |
| Caleb Love (PHI) | 63% | 5.8<br><sub>9,-,-,-,-</sub> | 2.4<br><sub>3,-,-,-,-</sub> |  | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.6 |

</details>

<details><summary>if Joel Embiid plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram (LAC) | 98% | 31.8<br><sub>9,30,24,36,29</sub> | 19.4<br><sub>5,22,6,11,19</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>4,3,3,3,1</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>3,2,0,6,0</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>0,3,1,1,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.7 | 0.6 | 2.9 | 28.1 |
| Aaron Gordon (LAC) | 99% | 28.7<br><sub>-,-,23,32,22</sub> | 13.2<br><sub>-,-,13,19,10</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>-,-,7,4,6</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 3.0<br><sub>-,-,1,5,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.1<br><sub>-,-,0,2,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.7 | 0.4 | 1.5 | 21.8 |
| Max Strus (LAC) | 99% | 28.3<br><sub>26,36,20,37,20</sub> | 10.4<br><sub>8,25,5,18,5</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>2,5,4,12,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>2,2,1,4,2</sub> |  | 2.0<br><sub>2,7,1,4,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.1 | 1.4 | 18.7 |
| Baba Miller (LAC) | 88% | 26.8<br><sub>31,26,23,27,30</sub> | 11.6<br><sub>7,15,7,11,10</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>5,9,5,6,10</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>3,3,4,3,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.7<br><sub>1,0,0,1,1</sub> |  | 0.8 | 0.7 | 1.6 | 19.9 |
| Brook Lopez (LAC) | 99% | 25.5<br><sub>18,28,20,22,22</sub> | 12.7<br><sub>9,21,12,18,14</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>2,8,0,7,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>2,1,1,3,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>3,3,4,5,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.5 | 1.0 | 1.1 | 19.5 |
| Keaton Wagler (LAC) | 99% | 24.2<br><sub>24,28,31,-,17</sub> | 12.4<br><sub>20,9,7,-,7</sub> | 14.5 · –<br><sub>o 44% · u 56%</sub> | 3.9<br><sub>4,3,5,-,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.8<br><sub>1,2,2,-,1</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.3<br><sub>3,1,0,-,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.1 | 1.8 | 19.1 |
| Kobe Sanders (LAC) | 96% | 23.6<br><sub>26,29,19,26,18</sub> | 8.8<br><sub>6,9,4,16,4</sub> |  | 2.8<br><sub>2,0,1,4,2</sub> |  | 2.0<br><sub>0,2,2,0,2</sub> |  | 1.3<br><sub>0,1,0,4,1</sub> |  | 0.7 | 0.2 | 1.2 | 13.6 |
| Jalen Pickett (LAC) | 63% | 22.2<br><sub>12,-,23,17,25</sub> | 7.7<br><sub>8,-,5,6,7</sub> |  | 2.5<br><sub>1,-,0,0,3</sub> |  | 4.3<br><sub>3,-,5,5,7</sub> |  | 1.2<br><sub>2,-,1,0,2</sub> |  | 0.6 | 0.2 | 1.2 | 14.5 |
| Gradey Dick (LAC) | 80% | 20.1<br><sub>18,17,19,13,20</sub> | 8.2<br><sub>5,5,2,5,7</sub> |  | 4.1<br><sub>0,6,11,3,6</sub> |  | 1.5<br><sub>0,2,3,3,2</sub> |  | 0.8<br><sub>1,1,0,1,0</sub> |  | 0.6 | 0.2 | 0.9 | 13.8 |
| Yanic Konan Niederhauser (LAC) | 91% | 17.4<br><sub>20,-,20,15,14</sub> | 6.4<br><sub>9,-,10,8,7</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 5.0<br><sub>7,-,6,5,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 0.8<br><sub>0,-,0,0,2</sub> |  | 0.2<br><sub>0,-,1,0,0</sub> |  | 0.4 | 0.7 | 1.1 | 12.2 |
| Cam Christie (LAC) | 67% | 13.5<br><sub>15,-,9,6,9</sub> | 5.0<br><sub>7,-,11,0,2</sub> |  | 2.0<br><sub>1,-,3,0,1</sub> |  | 1.2<br><sub>2,-,1,1,1</sub> |  | 0.5<br><sub>1,-,3,0,0</sub> |  | 0.5 | 0.1 | 0.7 | 8.2 |
| Nick Martinelli (LAC) | 58% | 11.8<br><sub>11,-,9,-,7</sub> | 5.2<br><sub>4,-,6,-,6</sub> |  | 3.3<br><sub>5,-,1,-,2</sub> |  | 1.0<br><sub>3,-,0,-,0</sub> |  | 0.3<br><sub>0,-,0,-,0</sub> |  | 0.4 | 0.2 | 0.6 | 9.4 |
| Zeke Nnaji (LAC) | 52% | 11.2<br><sub>-,-,-,-,7</sub> | 4.1<br><sub>-,-,-,-,2</sub> |  | 2.4<br><sub>-,-,-,-,3</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.5 | 0.5 | 7.0 |
| Tyrese Maxey (PHI) | 98% | 33.0<br><sub>31,33,36,31,37</sub> | 21.1<br><sub>15,31,18,17,29</sub> | 25.5 · –<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>3,2,1,6,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>2,4,3,2,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>1,5,1,0,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.3 | 0.5 | 1.8 | 29.2 |
| VJ Edgecombe (PHI) | 99% | 30.7<br><sub>34,40,37,29,31</sub> | 11.5<br><sub>5,16,9,7,21</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 4.8<br><sub>3,5,7,1,6</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>4,4,5,3,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>1,3,0,1,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.4 | 1.3 | 20.7 |
| LeBron James (PHI) | 99% | 30.4<br><sub>29,38,34,-,32</sub> | 16.0<br><sub>14,21,21,-,24</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>1,7,5,-,12</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>6,6,9,-,6</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>2,3,5,-,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.4 | 2.3 | 28.3 |
| Jaylen Brown (PHI) | 99% | 28.4<br><sub>-,25,32,31,26</sub> | 18.0<br><sub>-,6,25,20,12</sub> | 20.5 · –<br><sub>o 46% · u 54%</sub> | 4.7<br><sub>-,3,3,5,3</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 3.3<br><sub>-,2,2,6,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>-,0,1,2,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.4 | 2.2 | 26.1 |
| Joel Embiid (PHI) | 100% | 27.9<br><sub>29,31,-,-,-</sub> | 18.9<br><sub>26,30,-,-,-</sub> |  | 7.0<br><sub>9,3,-,-,-</sub> |  | 3.9<br><sub>4,1,-,-,-</sub> |  | 0.8<br><sub>0,1,-,-,-</sub> |  | 0.7 | 0.9 | 2.5 | 29.9 |
| Dean Wade (PHI) | 91% | 19.9<br><sub>-,23,21,23,22</sub> | 3.7<br><sub>-,3,6,6,5</sub> |  | 3.6<br><sub>-,5,1,5,4</sub> |  | 1.3<br><sub>-,4,1,2,3</sub> |  | 0.4<br><sub>-,1,2,2,1</sub> |  | 0.7 | 0.3 | 0.4 | 8.6 |
| Kentavious Caldwell-Pope (PHI) | 99% | 17.9<br><sub>25,16,22,20,17</sub> | 4.5<br><sub>6,0,3,5,6</sub> |  | 1.9<br><sub>2,1,3,4,3</sub> |  | 1.2<br><sub>1,2,1,1,0</sub> |  | 0.6<br><sub>0,0,1,1,2</sub> |  | 0.8 | 0.2 | 0.5 | 7.6 |
| Anfernee Simons (PHI) | 99% | 17.4<br><sub>20,12,14,26,18</sub> | 7.3<br><sub>8,2,5,12,9</sub> |  | 1.3<br><sub>1,1,0,2,1</sub> |  | 1.3<br><sub>1,0,0,2,4</sub> |  | 1.2<br><sub>2,0,1,2,3</sub> |  | 0.5 | 0.1 | 0.6 | 9.9 |
| Dominick Barlow (PHI) | 91% | 15.5<br><sub>14,18,14,13,23</sub> | 5.3<br><sub>6,2,4,4,10</sub> |  | 3.4<br><sub>2,4,2,1,4</sub> |  | 0.7<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.5 | 0.6 | 9.5 |
| Adem Bona (PHI) | 99% | 12.0<br><sub>14,4,25,19,17</sub> | 3.3<br><sub>2,0,4,8,4</sub> |  | 3.1<br><sub>3,0,3,5,2</sub> |  | 0.6<br><sub>1,0,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 0.5 | 6.9 |
| Jabari Walker (PHI) | 98% | 8.4<br><sub>9,-,6,20,5</sub> | 3.1<br><sub>3,-,1,9,0</sub> |  | 2.2<br><sub>1,-,1,1,3</sub> |  | 0.5<br><sub>0,-,0,0,1</sub> |  | 0.2<br><sub>1,-,0,2,0</sub> |  | 0.3 | 0.1 | 0.3 | 5.8 |
| Justin Edwards (PHI) | 66% | 6.4<br><sub>12,-,-,7,4</sub> | 2.7<br><sub>6,-,-,5,0</sub> |  | 0.9<br><sub>0,-,-,2,1</sub> |  | 0.4<br><sub>1,-,-,1,0</sub> |  | 0.2<br><sub>2,-,-,1,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.0 |
| Rayan Rupert (PHI) | 58% | 6.4<br><sub>-,-,-,5,-</sub> | 2.5<br><sub>-,-,-,2,-</sub> |  | 1.3<br><sub>-,-,-,1,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.3 |
| Labaron Philon Jr. (PHI) | 67% | 6.2<br><sub>14,-,-,7,4</sub> | 2.9<br><sub>7,-,-,0,0</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.9<br><sub>2,-,-,2,1</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.1 | 0.4 | 4.5 |
| Tacko Fall (PHI) | 71% | 5.9<br><sub>2,-,-,8,4</sub> | 2.5<br><sub>0,-,-,2,6</sub> |  | 1.7<br><sub>0,-,-,0,3</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.5 | 0.4 | 4.4 |
| Caleb Love (PHI) | 63% | 5.7<br><sub>9,-,-,-,-</sub> | 2.4<br><sub>3,-,-,-,-</sub> |  | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.6 |

</details>


### MEM @ LAL
Out: GG Jackson (MEM), Ty Jerome (MEM)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.9–113.5 | MEM 48% | 2.08 / 1.92 | LAL -1.5 | 226.5 | LAL -2.5 covers 46%; o221.5 60% |
| Expected (weighted by chance each plays) | 112.4–114.0 | MEM 45% | 2.21 / 1.83 | LAL -2.5 | 226.5 | LAL -2.5 covers 49%; o221.5 60% |
| if Luka Doncic plays | 111.6–116.6 | MEM 36% | 2.79 / 1.56 | LAL -5.5 | 228.5 | LAL -2.5 covers 58%; o221.5 64% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cameron Carr (LAL) | Questionable | 55% | 8.8 | 4.3 | 1.2 | 0.6 | 0.5 | 0.2 | 0.1 | 0.6 | 6.0 | small |
| Luka Doncic (LAL) | Doubtful | 20% | 35.3 | 33.1 | 6.4 | 7.7 | 4.3 | 1.7 | 0.5 | 4.0 | 47.2 | full tables below |
| Lawson Lovering (MEM) | Day-To-Day | 70% | 5.8 | 1.8 | 1.4 | 0.3 | 0.0 | 0.2 | 0.1 | 0.4 | 3.5 | small |

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward | 99% | 29.2<br><sub>24,36,31,25,28</sub> | 18.2<br><sub>11,31,18,24,15</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>5,6,9,3,6</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 3.3<br><sub>0,3,6,2,6</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>1,7,4,5,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.4 | 2.5 | 28.2 |
| Cam Spencer | 99% | 29.1<br><sub>27,36,34,32,31</sub> | 14.4<br><sub>25,11,14,21,20</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>5,6,3,2,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 7.0<br><sub>3,7,7,11,11</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>2,1,3,4,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.2 | 0.2 | 2.1 | 24.6 |
| Jaylen Wells | 99% | 22.3<br><sub>24,23,11,27,25</sub> | 8.8<br><sub>0,6,7,14,4</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 2.9<br><sub>4,5,2,2,5</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.2<br><sub>0,0,0,2,2</sub> |  | 1.2<br><sub>0,1,1,1,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.1 | 0.8 | 12.8 |
| Kris Murray | 98% | 22.2<br><sub>23,31,28,22,24</sub> | 5.2<br><sub>0,8,7,6,4</sub> | 5.5 · –<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>2,6,7,1,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>0,1,6,2,3</sub> |  | 0.6<br><sub>0,2,1,2,0</sub> |  | 0.9 | 0.3 | 0.9 | 10.1 |
| Cameron Boozer | 99% | 21.6<br><sub>-,-,20,21,20</sub> | 10.8<br><sub>-,-,11,9,11</sub> | 12.5 · –<br><sub>o 44% · u 56%</sub> | 5.7<br><sub>-,-,6,5,6</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>-,-,2,6,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.0<br><sub>-,-,0,0,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.6 | 0.4 | 2.2 | 19.6 |
| Jerami Grant | 99% | 20.8<br><sub>21,20,26,20,19</sub> | 10.6<br><sub>12,9,9,19,7</sub> |  | 2.2<br><sub>1,2,4,4,4</sub> |  | 1.4<br><sub>2,0,2,1,2</sub> |  | 1.3<br><sub>0,1,3,5,0</sub> |  | 0.6 | 0.4 | 1.1 | 14.1 |
| Zach Edey | 98% | 18.7<br><sub>19,25,15,22,17</sub> | 7.8<br><sub>9,6,11,9,9</sub> |  | 6.3<br><sub>6,8,8,5,4</sub> |  | 0.9<br><sub>0,3,1,2,0</sub> |  | 0.0<br><sub>1,0,0,0,0</sub> |  | 0.5 | 0.9 | 1.2 | 15.0 |
| Scotty Pippen Jr. | 98% | 18.5<br><sub>18,15,17,22,23</sub> | 8.9<br><sub>12,5,0,20,18</sub> |  | 2.4<br><sub>1,2,3,3,3</sub> |  | 2.9<br><sub>2,0,2,4,1</sub> |  | 0.9<br><sub>1,1,0,2,2</sub> |  | 1.1 | 0.2 | 1.7 | 14.2 |
| Javon Small | 99% | 17.4<br><sub>21,12,14,16,19</sub> | 7.8<br><sub>10,4,10,0,5</sub> |  | 2.5<br><sub>3,2,4,2,2</sub> |  | 3.7<br><sub>5,1,1,3,4</sub> |  | 0.9<br><sub>2,0,2,0,1</sub> |  | 0.7 | 0.1 | 1.3 | 14.0 |
| Taylor Hendricks | 98% | 16.3<br><sub>22,11,12,15,19</sub> | 7.6<br><sub>13,2,3,10,23</sub> |  | 3.0<br><sub>3,1,2,4,4</sub> |  | 0.7<br><sub>1,0,1,0,1</sub> |  | 0.7<br><sub>2,0,0,2,0</sub> |  | 0.6 | 0.4 | 0.7 | 11.3 |
| Isaiah Stewart | 99% | 15.1<br><sub>21,22,21,12,12</sub> | 7.4<br><sub>3,14,12,9,4</sub> |  | 3.4<br><sub>4,5,5,5,1</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.4<br><sub>0,0,0,1,0</sub> |  | 0.3 | 0.7 | 0.9 | 11.3 |
| Jahmai Mashack | 91% | 9.3<br><sub>16,11,-,-,-</sub> | 2.2<br><sub>3,0,-,-,-</sub> |  | 1.2<br><sub>2,1,-,-,-</sub> |  | 1.1<br><sub>1,2,-,-,-</sub> |  | 0.1<br><sub>1,0,-,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 4.5 |
| Olivier-Maxence Prosper | 72% | 9.2<br><sub>5,-,12,5,4</sub> | 4.4<br><sub>6,-,0,0,2</sub> |  | 1.6<br><sub>0,-,1,0,0</sub> |  | 0.5<br><sub>0,-,1,0,0</sub> |  | 0.3<br><sub>1,-,0,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 6.4 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves | 99% | 37.0<br><sub>38,36,37,27,34</sub> | 28.0<br><sub>35,27,16,18,25</sub> | 28.5 · –<br><sub>o 45% · u 55%</sub> | 4.5<br><sub>7,4,2,3,7</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 6.2<br><sub>8,8,6,4,6</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>6,4,0,1,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.5 | 3.5 | 38.8 |
| Walker Kessler | 99% | 32.3<br><sub>30,35,34,25,28</sub> | 13.1<br><sub>12,12,17,5,7</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 11.6<br><sub>8,13,20,4,15</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>3,0,3,0,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.5 | 1.8 | 26.9 |
| Quentin Grimes | 99% | 31.4<br><sub>31,37,20,22,32</sub> | 15.4<br><sub>9,25,3,4,18</sub> | 18.5 · –<br><sub>o 44% · u 56%</sub> | 3.4<br><sub>2,3,3,4,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>3,7,0,2,5</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>3,2,0,0,3</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.8 | 0.4 | 2.0 | 22.4 |
| Jake LaRavia | 99% | 28.1<br><sub>34,37,33,18,28</sub> | 8.3<br><sub>11,13,9,4,5</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>2,2,5,3,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>3,1,1,0,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.9<br><sub>2,2,1,1,1</sub> |  | 1.3 | 0.6 | 1.2 | 14.8 |
| Matisse Thybulle | 99% | 24.3<br><sub>6,-,23,16,27</sub> | 7.4<br><sub>0,-,3,0,13</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>0,-,1,4,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>0,-,3,0,0</sub> |  | 1.1<br><sub>0,-,1,0,3</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 2.2 | 0.8 | 1.0 | 11.5 |
| Ziaire Williams | 99% | 21.0<br><sub>20,32,23,18,19</sub> | 8.4<br><sub>3,14,5,16,4</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>1,6,3,1,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>0,3,1,0,0</sub> |  | 1.1<br><sub>1,3,1,2,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.3 | 0.9 | 12.1 |
| Collin Sexton | 99% | 19.7<br><sub>17,23,12,13,20</sub> | 13.2<br><sub>8,14,10,10,14</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>3,2,1,0,4</sub> |  | 2.6<br><sub>2,4,1,1,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>1,0,2,2,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.7 | 0.2 | 1.7 | 17.9 |
| Sandro Mamukelashvili | 99% | 17.0<br><sub>9,19,11,16,13</sub> | 7.5<br><sub>0,6,5,7,7</sub> |  | 3.5<br><sub>2,6,2,6,1</sub> |  | 1.2<br><sub>1,2,0,0,0</sub> |  | 0.8<br><sub>0,0,1,2,1</sub> |  | 0.6 | 0.4 | 0.7 | 12.2 |
| Jarred Vanderbilt | 80% | 12.2<br><sub>-,11,11,11,14</sub> | 2.6<br><sub>-,0,2,0,2</sub> |  | 3.8<br><sub>-,5,4,6,6</sub> |  | 0.9<br><sub>-,1,1,2,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 7.2 |
| Adou Thiero | 88% | 10.9<br><sub>19,-,-,16,9</sub> | 3.4<br><sub>11,-,-,3,0</sub> |  | 2.2<br><sub>1,-,-,6,1</sub> |  | 0.7<br><sub>1,-,-,1,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.5 | 0.6 | 0.6 | 6.2 |
| Carson Cooper | 35% | 9.6<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.6 | 7.5 |
| Jaden Hardy | 52% | 8.8<br><sub>-,-,-,6,6</sub> | 5.1<br><sub>-,-,-,6,0</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.9<br><sub>-,-,-,2,1</sub> |  | 0.7<br><sub>-,-,-,2,0</sub> |  | 0.2 | 0.1 | 0.7 | 6.8 |
| Arthur Kaluma | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.1 |
| AK Okereke | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 6.1 |
| Kevon Looney | 35% | 7.7<br><sub>-,-,-,7,-</sub> | 1.9<br><sub>-,-,-,2,-</sub> |  | 2.8<br><sub>-,-,-,3,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.2 |
| Bronny James | 52% | 7.6<br><sub>-,-,-,9,6</sub> | 2.4<br><sub>-,-,-,0,7</sub> |  | 0.8<br><sub>-,-,-,0,1</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.1<br><sub>-,-,-,0,1</sub> |  | 0.2 | 0.1 | 0.4 | 3.6 |
| Chris Manon | 52% | 6.0<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.4 |

</details>

<details><summary>if Luka Doncic plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic (LAL) | 100% | 35.3<br><sub>37,-,36,24,-</sub> | 33.1<br><sub>42,-,39,24,-</sub> |  | 6.4<br><sub>7,-,6,2,-</sub> |  | 7.7<br><sub>11,-,7,8,-</sub> |  | 4.3<br><sub>6,-,5,4,-</sub> |  | 1.7 | 0.5 | 4.0 | 47.2 |
| Austin Reaves (LAL) | 99% | 34.7<br><sub>38,36,37,27,34</sub> | 22.7<br><sub>35,27,16,18,25</sub> | 28.5 · –<br><sub>o 45% · u 55%</sub> | 4.3<br><sub>7,4,2,3,7</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>8,8,6,4,6</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>6,4,0,1,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.4 | 2.9 | 32.2 |
| Walker Kessler (LAL) | 99% | 29.9<br><sub>30,35,34,25,28</sub> | 10.8<br><sub>12,12,17,5,7</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 10.7<br><sub>8,13,20,4,15</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>3,0,3,0,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.4 | 1.4 | 23.4 |
| Quentin Grimes (LAL) | 99% | 27.1<br><sub>31,37,20,22,32</sub> | 11.1<br><sub>9,25,3,4,18</sub> | 18.5 · –<br><sub>o 44% · u 56%</sub> | 3.0<br><sub>2,3,3,4,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>3,7,0,2,5</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>3,2,0,0,3</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.7 | 0.3 | 1.5 | 16.8 |
| Jake LaRavia (LAL) | 99% | 25.8<br><sub>34,37,33,18,28</sub> | 6.8<br><sub>11,13,9,4,5</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>2,2,5,3,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>3,1,1,0,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8<br><sub>2,2,1,1,1</sub> |  | 1.2 | 0.5 | 1.0 | 12.7 |
| Matisse Thybulle (LAL) | 99% | 19.4<br><sub>6,-,23,16,27</sub> | 5.2<br><sub>0,-,3,0,13</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>0,-,1,4,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.0<br><sub>0,-,3,0,0</sub> |  | 0.8<br><sub>0,-,1,0,3</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.7 | 0.6 | 0.7 | 8.4 |
| Ziaire Williams (LAL) | 99% | 18.1<br><sub>20,32,23,18,19</sub> | 6.4<br><sub>3,14,5,16,4</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>1,6,3,1,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.9<br><sub>0,3,1,0,0</sub> |  | 0.9<br><sub>1,3,1,2,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.2 | 0.7 | 9.6 |
| Collin Sexton (LAL) | 99% | 15.9<br><sub>17,23,12,13,20</sub> | 9.3<br><sub>8,14,10,10,14</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>3,2,1,0,4</sub> |  | 1.9<br><sub>2,4,1,1,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.9<br><sub>1,0,2,2,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.6 | 0.2 | 1.3 | 12.9 |
| Sandro Mamukelashvili (LAL) | 99% | 14.6<br><sub>9,19,11,16,13</sub> | 5.7<br><sub>0,6,5,7,7</sub> |  | 3.1<br><sub>2,6,2,6,1</sub> |  | 1.0<br><sub>1,2,0,0,0</sub> |  | 0.6<br><sub>0,0,1,2,1</sub> |  | 0.5 | 0.4 | 0.6 | 9.8 |
| Jarred Vanderbilt (LAL) | 80% | 9.7<br><sub>-,11,11,11,14</sub> | 2.1<br><sub>-,0,2,0,2</sub> |  | 3.0<br><sub>-,5,4,6,6</sub> |  | 0.7<br><sub>-,1,1,2,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.7 | 0.1 | 0.4 | 5.8 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| AK Okereke (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.8 |
| Adou Thiero (LAL) | 88% | 8.2<br><sub>19,-,-,16,9</sub> | 2.5<br><sub>11,-,-,3,0</sub> |  | 1.7<br><sub>1,-,-,6,1</sub> |  | 0.5<br><sub>1,-,-,1,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.5 | 0.5 | 4.7 |
| Carson Cooper (LAL) | 35% | 6.9<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.3 |
| Kevon Looney (LAL) | 35% | 6.6<br><sub>-,-,-,7,-</sub> | 1.6<br><sub>-,-,-,2,-</sub> |  | 2.5<br><sub>-,-,-,3,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.5 |
| Jaden Hardy (LAL) | 52% | 6.4<br><sub>-,-,-,6,6</sub> | 3.8<br><sub>-,-,-,6,0</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.7<br><sub>-,-,-,2,1</sub> |  | 0.4<br><sub>-,-,-,2,0</sub> |  | 0.2 | 0.1 | 0.5 | 5.1 |
| Bronny James (LAL) | 52% | 5.7<br><sub>-,-,-,9,6</sub> | 1.9<br><sub>-,-,-,0,7</sub> |  | 0.6<br><sub>-,-,-,0,1</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.1<br><sub>-,-,-,0,1</sub> |  | 0.2 | 0.1 | 0.3 | 2.8 |
| Chris Manon (LAL) | 52% | 5.3<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.0 |
| Cedric Coward (MEM) | 99% | 29.3<br><sub>24,36,31,25,28</sub> | 18.2<br><sub>11,31,18,24,15</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>5,6,9,3,6</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 3.4<br><sub>0,3,6,2,6</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>1,7,4,5,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.4 | 2.6 | 28.3 |
| Cam Spencer (MEM) | 99% | 29.1<br><sub>27,36,34,32,31</sub> | 14.3<br><sub>25,11,14,21,20</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>5,6,3,2,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 7.0<br><sub>3,7,7,11,11</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>2,1,3,4,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.2 | 0.2 | 2.1 | 24.6 |
| Jaylen Wells (MEM) | 99% | 22.5<br><sub>24,23,11,27,25</sub> | 8.8<br><sub>0,6,7,14,4</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 2.9<br><sub>4,5,2,2,5</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.2<br><sub>0,0,0,2,2</sub> |  | 1.2<br><sub>0,1,1,1,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.1 | 0.8 | 12.8 |
| Kris Murray (MEM) | 98% | 22.1<br><sub>23,31,28,22,24</sub> | 5.1<br><sub>0,8,7,6,4</sub> | 5.5 · –<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>2,6,7,1,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>0,1,6,2,3</sub> |  | 0.5<br><sub>0,2,1,2,0</sub> |  | 0.9 | 0.3 | 0.9 | 10.1 |
| Cameron Boozer (MEM) | 99% | 21.6<br><sub>-,-,20,21,20</sub> | 10.7<br><sub>-,-,11,9,11</sub> | 12.5 · –<br><sub>o 44% · u 56%</sub> | 5.7<br><sub>-,-,6,5,6</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>-,-,2,6,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.0<br><sub>-,-,0,0,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.6 | 0.4 | 2.2 | 19.5 |
| Jerami Grant (MEM) | 99% | 20.9<br><sub>21,20,26,20,19</sub> | 10.5<br><sub>12,9,9,19,7</sub> |  | 2.2<br><sub>1,2,4,4,4</sub> |  | 1.4<br><sub>2,0,2,1,2</sub> |  | 1.3<br><sub>0,1,3,5,0</sub> |  | 0.6 | 0.4 | 1.1 | 14.1 |
| Zach Edey (MEM) | 98% | 18.8<br><sub>19,25,15,22,17</sub> | 7.8<br><sub>9,6,11,9,9</sub> |  | 6.3<br><sub>6,8,8,5,4</sub> |  | 0.9<br><sub>0,3,1,2,0</sub> |  | 0.0<br><sub>1,0,0,0,0</sub> |  | 0.5 | 0.9 | 1.2 | 15.0 |
| Scotty Pippen Jr. (MEM) | 98% | 18.5<br><sub>18,15,17,22,23</sub> | 8.9<br><sub>12,5,0,20,18</sub> |  | 2.4<br><sub>1,2,3,3,3</sub> |  | 2.9<br><sub>2,0,2,4,1</sub> |  | 0.9<br><sub>1,1,0,2,2</sub> |  | 1.1 | 0.2 | 1.7 | 14.2 |
| Javon Small (MEM) | 99% | 17.5<br><sub>21,12,14,16,19</sub> | 7.8<br><sub>10,4,10,0,5</sub> |  | 2.5<br><sub>3,2,4,2,2</sub> |  | 3.7<br><sub>5,1,1,3,4</sub> |  | 0.9<br><sub>2,0,2,0,1</sub> |  | 0.6 | 0.1 | 1.3 | 14.0 |
| Taylor Hendricks (MEM) | 98% | 16.4<br><sub>22,11,12,15,19</sub> | 7.5<br><sub>13,2,3,10,23</sub> |  | 3.0<br><sub>3,1,2,4,4</sub> |  | 0.7<br><sub>1,0,1,0,1</sub> |  | 0.7<br><sub>2,0,0,2,0</sub> |  | 0.6 | 0.4 | 0.7 | 11.3 |
| Isaiah Stewart (MEM) | 99% | 15.1<br><sub>21,22,21,12,12</sub> | 7.3<br><sub>3,14,12,9,4</sub> |  | 3.5<br><sub>4,5,5,5,1</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.4<br><sub>0,0,0,1,0</sub> |  | 0.3 | 0.7 | 0.9 | 11.3 |
| Jahmai Mashack (MEM) | 91% | 9.3<br><sub>16,11,-,-,-</sub> | 2.2<br><sub>3,0,-,-,-</sub> |  | 1.2<br><sub>2,1,-,-,-</sub> |  | 1.1<br><sub>1,2,-,-,-</sub> |  | 0.1<br><sub>1,0,-,-,-</sub> |  | 0.5 | 0.2 | 0.5 | 4.5 |
| Olivier-Maxence Prosper (MEM) | 72% | 9.2<br><sub>5,-,12,5,4</sub> | 4.4<br><sub>6,-,0,0,2</sub> |  | 1.5<br><sub>0,-,1,0,0</sub> |  | 0.5<br><sub>0,-,1,0,0</sub> |  | 0.3<br><sub>1,-,0,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 6.3 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-27/`._
