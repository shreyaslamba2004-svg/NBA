# NBA model · Thu 10 Dec 2026 (US date)

Updated **Fri 11 Dec, 04:40 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-10/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

2 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| MIN @ SAC | player points | Bones Hyland projected 23.0 pts vs DraftKings line 15.5 | minutes 31 vs 17 this season; scoring 0.75/min vs 0.70 this season, 0.51 last season; teammates out: Ball, Clark, DiVincenzo, Edwards (~106 min a game) |
| MIN @ SAC | player points | Ayo Dosunmu projected 24.3 pts vs DraftKings line 18.5 | minutes 36 vs 32 this season; scoring 0.67/min vs 0.55 this season, 0.54 last season; teammates out: Ball, Clark, DiVincenzo, Edwards (~106 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard AST over 11.5 (12+) | IND @ WAS | draftkings | 21.00 | 14.47 | 6.47 | 15.4% | 4.5% | 6.9% | +45.2% | +224.4% | 0.6% |
| Pascal Siakam PTS over 39.5 (40+) | IND @ WAS | draftkings | 29.00 | 22.12 | 11.10 | 9.0% | 3.2% | 4.5% | +31.0% | +161.2% | 0.3% |
| Pascal Siakam PA over 39.5 (40+) | IND @ WAS | draftkings | 15.80 | 12.35 | 6.38 | 15.7% | 5.9% | 8.1% | +28.0% | +147.5% | 0.5% |
| Pascal Siakam PTS over 34.5 (35+) | IND @ WAS | draftkings | 13.60 | 10.94 | 5.89 | 17.0% | 6.9% | 9.1% | +24.3% | +131.1% | 0.5% |
| Anthony Davis AST over 5.5 (6+) | IND @ WAS | draftkings | 14.20 | 11.74 | 6.56 | 15.2% | 6.6% | 8.5% | +21.0% | +116.5% | 0.4% |
| Kevin Durant AST over 7.5 (8+) | HOU @ LAC | draftkings | 18.80 | 15.70 | 8.93 | 11.2% | 5.0% | 6.4% | +19.7% | +110.6% | 0.3% |
| Ja Morant PTS over 34.5 (35+) | POR @ DAL | draftkings | 21.00 | 17.61 | 10.08 | 9.9% | 4.5% | 5.7% | +19.2% | +108.4% | 0.2% |
| Trae Young AST over 15.5 (16+) | IND @ WAS | draftkings | 23.00 | 19.53 | 11.38 | 8.8% | 4.1% | 5.1% | +17.8% | +102.2% | 0.2% |
| Trae Young AST over 13.5 (14+) | IND @ WAS | draftkings | 10.80 | 9.17 | 5.36 | 18.7% | 8.6% | 10.9% | +17.7% | +101.5% | 0.4% |
| Pascal Siakam PR over 44.5 (45+) | IND @ WAS | draftkings | 17.60 | 14.97 | 8.74 | 11.4% | 5.3% | 6.7% | +17.6% | +101.3% | 0.3% |
| Pascal Siakam PA over 34.5 (35+) | IND @ WAS | draftkings | 7.10 | 6.10 | 3.62 | 27.6% | 13.2% | 16.4% | +16.4% | +96.0% | 0.7% |
| Kevin Huerter PRA over 29.5 (30+) | DET @ PHI | draftkings | 14.20 | 12.27 | 7.36 | 13.6% | 6.6% | 8.2% | +15.7% | +92.9% | 0.3% |
| Daniss Jenkins PA over 34.5 (35+) | DET @ PHI | draftkings | 19.00 | 16.72 | 10.36 | 9.7% | 4.9% | 6.0% | +13.6% | +83.4% | 0.2% |
| Ja Morant PTS over 29.5 (30+) | POR @ DAL | draftkings | 9.20 | 8.18 | 5.16 | 19.4% | 10.2% | 12.2% | +12.5% | +78.3% | 0.4% |
| Shai Gilgeous-Alexander AST over 9.5 (10+) | OKC @ PHX | draftkings | 10.00 | 8.96 | 5.73 | 17.4% | 9.3% | 11.2% | +11.6% | +74.4% | 0.3% |
| Shai Gilgeous-Alexander AST over 11.5 (12+) | OKC @ PHX | draftkings | 26.00 | 23.31 | 14.94 | 6.7% | 3.6% | 4.3% | +11.5% | +74.0% | 0.1% |
| Pascal Siakam PR over 39.5 (40+) | IND @ WAS | draftkings | 8.50 | 7.63 | 4.89 | 20.4% | 11.0% | 13.1% | +11.5% | +73.9% | 0.4% |
| Pascal Siakam PTS over 29.5 (30+) | IND @ WAS | draftkings | 5.77 | 5.18 | 3.33 | 30.0% | 16.2% | 19.3% | +11.4% | +73.4% | 0.6% |
| Kevin Durant AST over 5.5 (6+) | HOU @ LAC | draftkings | 5.60 | 5.03 | 3.24 | 30.9% | 16.7% | 19.9% | +11.3% | +73.0% | 0.6% |
| Kevin Durant PRA over 44.5 (45+) | HOU @ LAC | draftkings | 15.40 | 13.87 | 8.95 | 11.2% | 6.1% | 7.2% | +11.1% | +72.1% | 0.2% |
| Kevin Huerter PRA over 24.5 (25+) | DET @ PHI | draftkings | 5.74 | 5.17 | 3.34 | 29.9% | 16.3% | 19.3% | +11.0% | +71.7% | 0.6% |
| Anthony Davis PTS over 44.5 (45+) | IND @ WAS | draftkings | 28.00 | 25.38 | 16.54 | 6.0% | 3.3% | 3.9% | +10.4% | +69.3% | 0.1% |
| Tyrese Maxey PA over 44.5 (45+) | DET @ PHI | draftkings | 23.00 | 20.83 | 13.63 | 7.3% | 4.1% | 4.8% | +10.3% | +68.7% | 0.1% |
| Daniss Jenkins PA over 29.5 (30+) | DET @ PHI | draftkings | 8.10 | 7.34 | 4.80 | 20.8% | 11.5% | 13.6% | +10.3% | +68.6% | 0.4% |
| Anthony Davis REB over 17.5 (18+) | IND @ WAS | draftkings | 11.60 | 10.53 | 6.89 | 14.5% | 8.1% | 9.5% | +10.2% | +68.3% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Anthony Davis AST over 3.5 (4+) | IND @ WAS | draftkings | 3.72 | AJ Dybantsa | 47.7% | 42.5% | +9.7% |
| Trae Young PA over 29.5 (30+) | IND @ WAS | draftkings | 3.12 | AJ Dybantsa | 53.0% | 42.8% | +5.6% |
| Trae Young PR over 24.5 (25+) | IND @ WAS | draftkings | 3.95 | AJ Dybantsa | 43.0% | 32.3% | +5.3% |
| Trey Lyles PTS over 9.5 (10+) | MIN @ SAC | draftkings | 2.80 | Terrence Shannon Jr. | 63.5% | 51.0% | +5.0% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard AST over 7.5 (8+) | IND @ WAS | draftkings | 3.67 | 3.17 | 1.91 | 52.4% | 25.5% | 31.5% | +15.6% | +92.5% | 1.5% |
| Ousmane Dieng AST under 2.5 | TOR @ MIL | draftkings | 2.26 | 2.12 | 1.48 | 67.7% | 41.3% | 47.3% | +6.8% | +53.0% | 1.4% |
| Pascal Siakam PA over 29.5 (30+) | IND @ WAS | draftkings | 3.33 | 3.15 | 2.26 | 44.3% | 28.1% | 31.7% | +5.6% | +47.6% | 0.6% |
| Kel'el Ware PR under 23.5 | TOR @ MIL | draftkings | 1.93 | 1.83 | 1.31 | 76.4% | 48.5% | 54.8% | +5.5% | +47.2% | 1.5% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| NYK @ CHA | Fri 11 Dec 11:00 | 109.6–105.5 | NYK 61% | 1.63 / 2.60 | CHA +4.5 | 214.5 | CHA +4.5 covers 51%; o208.5 63% |
| CHI @ ORL | Fri 11 Dec 11:00 | 111.5–117.0 | CHI 35% | 2.86 / 1.54 | ORL -5.5 | 228.5 | ORL -8.5 covers 42%; o222.5 62% |
| IND @ WAS | Fri 11 Dec 11:00 | 120.6–114.7 | IND 66% | 1.50 / 2.98 | WAS +5.5 | 235.5 | WAS +5.5 covers 49%; o233.5 54% |
| NOP @ BKN | Fri 11 Dec 11:30 | 115.9–112.8 | NOP 59% | 1.71 / 2.41 | BKN +3.5 | 228.5 | BKN +1.5 covers 44%; o229.5 48% |
| CLE @ MIA | Fri 11 Dec 11:30 | 117.9–118.5 | CLE 48% | 2.08 / 1.92 | MIA -1.5 | 236.5 | MIA -1.5 covers 49%; o233.5 56% |
| TOR @ MIL | Fri 11 Dec 12:00 | 115.6–110.0 | TOR 65% | 1.53 / 2.89 | MIL +5.5 | 225.5 | MIL +6.5 covers 52%; o227.5 45% |
| OKC @ PHX | Fri 11 Dec 13:00 | 113.8–112.1 | OKC 55% | 1.83 / 2.21 | PHX +2.5 | 225.5 | PHX +3.5 covers 54%; o221.5 59% |
| DEN @ GSW | Fri 11 Dec 14:00 | 113.8–113.8 | DEN 50% | 1.99 / 2.01 | GSW +0.5 | 227.5 | GSW +1.5 covers 53%; o232.5 39% |
| UTA @ LAL | Fri 11 Dec 14:00 | 109.2–117.3 | UTA 28% | 3.52 / 1.40 | LAL -8.5 | 226.5 | LAL -6.5 covers 54%; o222.5 58% |
| MIN @ SAC | Fri 11 Dec 14:00 | 116.9–108.2 | MIN 73% | 1.36 / 3.75 | SAC +8.5 | 224.5 | SAC +9.5 covers 52%; o215.5 70% |
| HOU @ LAC | Fri 11 Dec 14:30 | 113.3–108.7 | HOU 63% | 1.59 / 2.69 | LAC +4.5 | 221.5 | LAC +9.5 covers 64%; o220.5 53% |
| DET @ PHI | Fri 11 Dec 11:00 | 108.5–110.3 | DET 45% | 2.22 / 1.82 | PHI -2.5 | 218.5 | PHI -4.5 covers 43%; o214.5 59% |
| POR @ DAL | Fri 11 Dec 12:00 | 115.0–113.5 | POR 54% | 1.84 / 2.19 | DAL +1.5 | 228.5 | DAL -1.5 covers 43%; o225.5 56% |

### NYK @ CHA
Out: PJ Hall (CHA), Kon Knueppel (CHA), Liam McNeeley (CHA), Hannes Steinbach (CHA), Jordan Clarkson (NYK)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.6–105.5 | NYK 61% | 1.63 / 2.60 | CHA +4.5 | 214.5 | CHA +4.5 covers 51%; o208.5 63% |
| Expected (weighted by chance each plays) | 109.8–105.1 | NYK 63% | 1.59 / 2.71 | CHA +4.5 | 214.5 | CHA +4.5 covers 49%; o208.5 63% |
| if OG Anunoby plays | 110.3–104.7 | NYK 66% | 1.52 / 2.92 | CHA +5.5 | 214.5 | CHA +4.5 covers 46%; o208.5 63% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| OG Anunoby (NYK) | Doubtful | 20% | 32.1 | 16.3 | 4.6 | 1.7 | 1.9 | 1.5 | 0.8 | 1.4 | 22.6 | full tables below |
| Dalton Knecht (NYK) | Day-To-Day | 70% | 6.9 | 2.7 | 1.1 | 0.3 | 0.3 | 0.2 | 0.1 | 0.2 | 4.1 | small |

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 99% | 35.5<br><sub>40,31,35,38,38</sub> | 28.4<br><sub>27,20,27,13,37</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>3,2,4,3,3</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 6.2<br><sub>8,3,6,9,7</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>2,1,1,1,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.2 | 2.4 | 37.6 |
| Karl-Anthony Towns | 99% | 33.0<br><sub>34,33,32,-,33</sub> | 20.1<br><sub>19,27,23,-,20</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 10.5<br><sub>10,11,13,-,13</sub> | 11.5<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>4,4,7,-,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>1,2,2,-,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.8 | 2.8 | 34.9 |
| Josh Hart | 99% | 32.5<br><sub>32,-,-,35,34</sub> | 10.3<br><sub>6,-,-,17,15</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 7.1<br><sub>9,-,-,5,8</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 4.8<br><sub>8,-,-,3,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.4<br><sub>1,-,-,5,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.4 | 0.3 | 1.5 | 22.2 |
| Mikal Bridges | 99% | 31.3<br><sub>34,29,37,35,31</sub> | 12.4<br><sub>16,6,22,16,11</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>6,2,4,3,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>2,5,7,2,8</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>2,0,2,4,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.5 | 1.1 | 19.0 |
| Landry Shamet | 99% | 30.0<br><sub>38,28,28,28,34</sub> | 11.4<br><sub>13,9,7,11,15</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>7,0,5,3,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.9<br><sub>3,0,5,3,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>1,2,2,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.7 | 0.2 | 0.8 | 15.6 |
| Miles McBride | 91% | 17.3<br><sub>-,18,16,20,19</sub> | 6.6<br><sub>-,13,3,8,3</sub> |  | 1.6<br><sub>-,3,2,4,3</sub> |  | 1.2<br><sub>-,1,0,2,2</sub> |  | 1.1<br><sub>-,3,1,2,1</sub> |  | 0.6 | 0.2 | 0.4 | 9.4 |
| Mohamed Diawara | 86% | 15.7<br><sub>3,4,18,18,21</sub> | 5.5<br><sub>0,0,7,12,5</sub> |  | 2.2<br><sub>1,0,3,3,2</sub> |  | 1.3<br><sub>1,0,2,1,0</sub> |  | 0.7<br><sub>0,0,1,4,1</sub> |  | 0.4 | 0.2 | 0.6 | 9.0 |
| Andre Drummond | 99% | 13.6<br><sub>-,-,-,-,13</sub> | 4.2<br><sub>-,-,-,-,6</sub> |  | 5.0<br><sub>-,-,-,-,5</sub> |  | 0.8<br><sub>-,-,-,-,1</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.5 | 0.7 | 10.0 |
| Jose Alvarado | 93% | 11.8<br><sub>15,15,12,10,9</sub> | 4.4<br><sub>7,3,7,0,0</sub> |  | 1.4<br><sub>2,2,2,1,0</sub> |  | 1.8<br><sub>2,3,1,2,0</sub> |  | 0.5<br><sub>1,1,1,0,0</sub> |  | 0.5 | 0.1 | 0.7 | 7.6 |
| Pacome Dadiet | 52% | 10.9<br><sub>21,19,5,-,-</sub> | 4.2<br><sub>4,8,0,-,-</sub> |  | 1.4<br><sub>3,1,1,-,-</sub> |  | 0.7<br><sub>1,3,0,-,-</sub> |  | 0.4<br><sub>0,2,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 6.4 |
| Tyler Kolek | 63% | 9.5<br><sub>8,9,10,-,-</sub> | 3.2<br><sub>2,2,2,-,-</sub> |  | 1.2<br><sub>0,1,0,-,-</sub> |  | 2.3<br><sub>0,3,3,-,-</sub> |  | 0.3<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 6.7 |
| James Wiseman | 83% | 9.4<br><sub>14,15,13,19,2</sub> | 3.2<br><sub>11,5,2,6,0</sub> |  | 2.6<br><sub>1,9,3,3,1</sub> |  | 0.4<br><sub>0,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.5 | 0.6 | 6.2 |
| Jaden Akins | 30% | 6.8<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.2 | 0.8 |
| Tyler Nickel | 63% | 6.5<br><sub>1,-,-,-,6</sub> | 2.5<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.5<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.2 | 0.1 | 0.2 | 3.2 |

</details>

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid | 99% | 33.0<br><sub>35,38,29,32,40</sub> | 17.1<br><sub>18,27,16,9,24</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 7.5<br><sub>8,4,10,3,14</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>2,2,4,1,1</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 2.0<br><sub>2,1,2,1,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.8 | 2.0 | 27.0 |
| Brandon Miller | 99% | 31.7<br><sub>34,33,32,35,29</sub> | 18.9<br><sub>35,4,24,12,18</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>3,1,3,3,4</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 3.0<br><sub>1,3,6,3,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.7<br><sub>4,0,2,2,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.6 | 2.2 | 26.3 |
| Moussa Diabate | 88% | 29.6<br><sub>38,-,30,31,31</sub> | 9.2<br><sub>14,-,7,10,19</sub> | 7.5 · –<br><sub>o 55% · u 45%</sub> | 9.5<br><sub>14,-,7,9,11</sub> | 9.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>2,-,6,3,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.9 | 0.9 | 1.3 | 20.9 |
| Grayson Allen | 98% | 27.8<br><sub>-,26,26,27,35</sub> | 13.3<br><sub>-,16,11,10,13</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>-,1,3,9,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 3.0<br><sub>-,2,3,3,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.2<br><sub>-,2,3,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.3 | 1.5 | 19.5 |
| Coby White | 98% | 26.5<br><sub>25,31,31,30,31</sub> | 17.7<br><sub>11,37,32,25,20</sub> | 19.5 · –<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>5,3,2,3,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.8<br><sub>6,4,2,4,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>0,5,7,4,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.7 | 0.2 | 2.4 | 24.5 |
| Grant Williams | 93% | 19.8<br><sub>15,22,23,23,19</sub> | 7.1<br><sub>0,7,9,13,0</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>1,4,4,4,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.1<br><sub>0,1,0,1,1</sub> |  | 1.1<br><sub>0,2,1,3,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.5 | 0.4 | 0.8 | 11.6 |
| Dennis Schroder | 67% | 18.2<br><sub>-,-,-,-,16</sub> | 6.7<br><sub>-,-,-,-,8</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>-,-,-,-,2</sub> |  | 2.8<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.6<br><sub>-,-,-,-,1</sub> |  | 0.6 | 0.2 | 1.4 | 11.5 |
| Sion James | 99% | 17.5<br><sub>26,23,17,13,13</sub> | 4.5<br><sub>5,2,1,6,4</sub> |  | 2.7<br><sub>5,2,2,6,2</sub> |  | 1.7<br><sub>2,4,0,1,0</sub> |  | 0.5<br><sub>1,0,0,0,0</sub> |  | 0.5 | 0.1 | 0.6 | 8.9 |
| Christian Anderson | 97% | 14.4<br><sub>28,17,23,22,9</sub> | 5.4<br><sub>15,5,7,4,3</sub> |  | 1.6<br><sub>1,2,3,5,0</sub> |  | 2.1<br><sub>4,8,6,3,0</sub> |  | 0.7<br><sub>3,1,1,0,1</sub> |  | 0.4 | 0.2 | 1.0 | 9.1 |
| Ryan Kalkbrenner | 99% | 14.3<br><sub>-,26,18,16,11</sub> | 3.7<br><sub>-,8,6,4,0</sub> |  | 3.7<br><sub>-,6,5,4,2</sub> |  | 0.8<br><sub>-,1,3,2,2</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.8 | 0.5 | 8.2 |
| Royce O'Neale | 52% | 13.4<br><sub>23,7,-,-,-</sub> | 3.8<br><sub>0,0,-,-,-</sub> |  | 2.2<br><sub>6,2,-,-,-</sub> |  | 0.7<br><sub>2,0,-,-,-</sub> |  | 0.6<br><sub>0,0,-,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 6.8 |
| Tidjane Salaun | 88% | 8.5<br><sub>8,-,11,11,5</sub> | 3.0<br><sub>4,-,2,6,2</sub> |  | 2.0<br><sub>1,-,6,1,2</sub> |  | 0.3<br><sub>0,-,0,1,0</sub> |  | 0.3<br><sub>1,-,0,1,0</sub> |  | 0.2 | 0.2 | 0.3 | 5.4 |

</details>

<details><summary>if OG Anunoby plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid (CHA) | 99% | 32.9<br><sub>35,38,29,32,40</sub> | 17.0<br><sub>18,27,16,9,24</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 7.5<br><sub>8,4,10,3,14</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>2,2,4,1,1</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 2.0<br><sub>2,1,2,1,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.8 | 2.0 | 26.8 |
| Brandon Miller (CHA) | 99% | 31.7<br><sub>34,33,32,35,29</sub> | 18.8<br><sub>35,4,24,12,18</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>3,1,3,3,4</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 3.0<br><sub>1,3,6,3,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.7<br><sub>4,0,2,2,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.6 | 2.2 | 26.2 |
| Moussa Diabate (CHA) | 88% | 29.6<br><sub>38,-,30,31,31</sub> | 9.1<br><sub>14,-,7,10,19</sub> | 7.5 · –<br><sub>o 55% · u 45%</sub> | 9.4<br><sub>14,-,7,9,11</sub> | 9.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>2,-,6,3,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.9 | 0.9 | 1.3 | 20.8 |
| Grayson Allen (CHA) | 98% | 27.8<br><sub>-,26,26,27,35</sub> | 13.3<br><sub>-,16,11,10,13</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>-,1,3,9,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 3.0<br><sub>-,2,3,3,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.2<br><sub>-,2,3,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.3 | 1.5 | 19.5 |
| Coby White (CHA) | 98% | 26.5<br><sub>25,31,31,30,31</sub> | 17.7<br><sub>11,37,32,25,20</sub> | 19.5 · –<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>5,3,2,3,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.8<br><sub>6,4,2,4,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>0,5,7,4,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.7 | 0.2 | 2.4 | 24.4 |
| Grant Williams (CHA) | 93% | 19.8<br><sub>15,22,23,23,19</sub> | 7.1<br><sub>0,7,9,13,0</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>1,4,4,4,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.1<br><sub>0,1,0,1,1</sub> |  | 1.1<br><sub>0,2,1,3,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.5 | 0.4 | 0.8 | 11.6 |
| Dennis Schroder (CHA) | 67% | 18.4<br><sub>-,-,-,-,16</sub> | 6.7<br><sub>-,-,-,-,8</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>-,-,-,-,2</sub> |  | 2.8<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.6<br><sub>-,-,-,-,1</sub> |  | 0.6 | 0.2 | 1.4 | 11.7 |
| Sion James (CHA) | 99% | 17.6<br><sub>26,23,17,13,13</sub> | 4.4<br><sub>5,2,1,6,4</sub> |  | 2.8<br><sub>5,2,2,6,2</sub> |  | 1.7<br><sub>2,4,0,1,0</sub> |  | 0.5<br><sub>1,0,0,0,0</sub> |  | 0.5 | 0.1 | 0.6 | 8.9 |
| Ryan Kalkbrenner (CHA) | 99% | 14.4<br><sub>-,26,18,16,11</sub> | 3.7<br><sub>-,8,6,4,0</sub> |  | 3.7<br><sub>-,6,5,4,2</sub> |  | 0.8<br><sub>-,1,3,2,2</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.8 | 0.5 | 8.2 |
| Christian Anderson (CHA) | 97% | 14.2<br><sub>28,17,23,22,9</sub> | 5.3<br><sub>15,5,7,4,3</sub> |  | 1.5<br><sub>1,2,3,5,0</sub> |  | 2.1<br><sub>4,8,6,3,0</sub> |  | 0.7<br><sub>3,1,1,0,1</sub> |  | 0.4 | 0.2 | 1.0 | 8.9 |
| Royce O'Neale (CHA) | 52% | 13.5<br><sub>23,7,-,-,-</sub> | 3.8<br><sub>0,0,-,-,-</sub> |  | 2.2<br><sub>6,2,-,-,-</sub> |  | 0.7<br><sub>2,0,-,-,-</sub> |  | 0.6<br><sub>0,0,-,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 6.8 |
| Tidjane Salaun (CHA) | 88% | 8.5<br><sub>8,-,11,11,5</sub> | 3.0<br><sub>4,-,2,6,2</sub> |  | 2.0<br><sub>1,-,6,1,2</sub> |  | 0.3<br><sub>0,-,0,1,0</sub> |  | 0.3<br><sub>1,-,0,1,0</sub> |  | 0.2 | 0.2 | 0.3 | 5.3 |
| Jalen Brunson (NYK) | 99% | 33.0<br><sub>40,31,35,38,38</sub> | 25.5<br><sub>27,20,27,13,37</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>3,2,4,3,3</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 6.2<br><sub>8,3,6,9,7</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 2.4<br><sub>2,1,1,1,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.2 | 2.3 | 34.5 |
| OG Anunoby (NYK) | 100% | 32.1<br><sub>-,32,35,37,-</sub> | 16.3<br><sub>-,10,17,20,-</sub> |  | 4.6<br><sub>-,5,1,12,-</sub> |  | 1.7<br><sub>-,1,1,7,-</sub> |  | 1.9<br><sub>-,0,1,3,-</sub> |  | 1.5 | 0.8 | 1.4 | 22.6 |
| Karl-Anthony Towns (NYK) | 99% | 29.8<br><sub>34,33,32,-,33</sub> | 17.7<br><sub>19,27,23,-,20</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 9.4<br><sub>10,11,13,-,13</sub> | 11.5<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>4,4,7,-,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>1,2,2,-,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.8 | 2.5 | 31.2 |
| Josh Hart (NYK) | 99% | 29.3<br><sub>32,-,-,35,34</sub> | 9.2<br><sub>6,-,-,17,15</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 6.4<br><sub>9,-,-,5,8</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 4.4<br><sub>8,-,-,3,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>1,-,-,5,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.2 | 1.3 | 20.0 |
| Mikal Bridges (NYK) | 99% | 28.5<br><sub>34,29,37,35,31</sub> | 11.0<br><sub>16,6,22,16,11</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>6,2,4,3,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>2,5,7,2,8</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.3<br><sub>2,0,2,4,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.4 | 1.0 | 17.0 |
| Landry Shamet (NYK) | 99% | 26.4<br><sub>38,28,28,28,34</sub> | 9.9<br><sub>13,9,7,11,15</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>7,0,5,3,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.7<br><sub>3,0,5,3,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>1,2,2,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.6 | 0.1 | 0.8 | 13.6 |
| Miles McBride (NYK) | 91% | 15.6<br><sub>-,18,16,20,19</sub> | 5.9<br><sub>-,13,3,8,3</sub> |  | 1.4<br><sub>-,3,2,4,3</sub> |  | 1.1<br><sub>-,1,0,2,2</sub> |  | 1.0<br><sub>-,3,1,2,1</sub> |  | 0.5 | 0.1 | 0.4 | 8.4 |
| Andre Drummond (NYK) | 99% | 11.8<br><sub>-,-,-,-,13</sub> | 3.5<br><sub>-,-,-,-,6</sub> |  | 4.3<br><sub>-,-,-,-,5</sub> |  | 0.7<br><sub>-,-,-,-,1</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.5 | 0.7 | 8.6 |
| Mohamed Diawara (NYK) | 86% | 10.2<br><sub>3,4,18,18,21</sub> | 3.7<br><sub>0,0,7,12,5</sub> |  | 1.5<br><sub>1,0,3,3,2</sub> |  | 1.0<br><sub>1,0,2,1,0</sub> |  | 0.4<br><sub>0,0,1,4,1</sub> |  | 0.3 | 0.1 | 0.4 | 6.1 |
| Jose Alvarado (NYK) | 93% | 9.9<br><sub>15,15,12,10,9</sub> | 3.7<br><sub>7,3,7,0,0</sub> |  | 1.2<br><sub>2,2,2,1,0</sub> |  | 1.6<br><sub>2,3,1,2,0</sub> |  | 0.4<br><sub>1,1,1,0,0</sub> |  | 0.5 | 0.1 | 0.6 | 6.5 |
| Tyler Kolek (NYK) | 63% | 7.8<br><sub>8,9,10,-,-</sub> | 2.8<br><sub>2,2,2,-,-</sub> |  | 1.0<br><sub>0,1,0,-,-</sub> |  | 2.0<br><sub>0,3,3,-,-</sub> |  | 0.2<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.8 |
| James Wiseman (NYK) | 83% | 7.7<br><sub>14,15,13,19,2</sub> | 2.7<br><sub>11,5,2,6,0</sub> |  | 2.1<br><sub>1,9,3,3,1</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.1 | 0.4 | 0.5 | 5.2 |
| Pacome Dadiet (NYK) | 52% | 7.0<br><sub>21,19,5,-,-</sub> | 2.8<br><sub>4,8,0,-,-</sub> |  | 0.9<br><sub>3,1,1,-,-</sub> |  | 0.5<br><sub>1,3,0,-,-</sub> |  | 0.2<br><sub>0,2,0,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.2 |
| Jaden Akins (NYK) | 30% | 6.8<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 0.8 |
| Tyler Nickel (NYK) | 63% | 5.8<br><sub>1,-,-,-,6</sub> | 2.5<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.4<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.1 | 0.2 | 0.3 | 3.1 |

</details>


### CHI @ ORL
Out: Paolo Banchero (ORL), Colin Castleton (ORL), Jonathan Isaac (ORL), Noah Penda (ORL), Tobe Awaka (CHI), Jaylin Sellers (CHI), Dailyn Swain (CHI), Caleb Wilson (CHI)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Smith 3PM under 1.5 | CHI @ ORL | draftkings | 2.39 | 2.38 | 1.91 | 52.4% | 39.1% | 42.1% | +0.6% | +25.2% | 0.1% |
| Anthony Black STL over 1.5 (2+) | CHI @ ORL | draftkings | 2.37 | 2.36 | 1.94 | 51.5% | 39.7% | 42.3% | +0.3% | +22.1% | 0.1% |

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Matas Buzelis | 99% | 27.6<br><sub>34,35,32,30,21</sub> | 15.4<br><sub>24,22,26,16,8</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>5,7,5,4,4</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>0,0,3,3,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>0,2,3,1,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.6 | 1.0 | 1.9 | 21.9 |
| Josh Giddey | 99% | 26.8<br><sub>34,-,31,26,-</sub> | 10.7<br><sub>12,-,6,12,-</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>11,-,4,7,-</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 7.6<br><sub>7,-,12,5,-</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>0,-,0,2,-</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.6 | 2.8 | 24.6 |
| Norman Powell | 98% | 25.0<br><sub>-,-,-,-,-</sub> | 17.1<br><sub>-,-,-,-,-</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.0 | 0.2 | 1.8 | 21.6 |
| Jalen Smith | 99% | 23.6<br><sub>-,30,31,26,18</sub> | 11.4<br><sub>-,9,26,13,2</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 6.3<br><sub>-,12,1,10,5</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>-,3,4,4,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.6<br><sub>-,2,6,2,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.7 | 0.8 | 1.2 | 19.5 |
| Isaac Okoro | 99% | 21.7<br><sub>31,24,27,18,19</sub> | 6.8<br><sub>10,4,2,5,1</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>3,2,5,0,4</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>0,1,2,3,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.7<br><sub>1,0,0,1,0</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 0.7 | 0.3 | 0.7 | 10.3 |
| Tre Jones | 99% | 20.2<br><sub>20,36,20,19,24</sub> | 10.9<br><sub>10,19,16,13,10</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>4,2,3,4,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>8,8,7,1,6</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.2 | 1.3 | 17.5 |
| Buddy Hield | 96% | 18.6<br><sub>27,32,17,30,16</sub> | 9.3<br><sub>9,19,6,17,11</sub> |  | 2.6<br><sub>4,6,1,8,1</sub> |  | 1.5<br><sub>4,8,0,1,0</sub> |  | 1.6<br><sub>3,5,2,5,3</sub> |  | 0.8 | 0.2 | 1.0 | 13.4 |
| Nic Claxton | 98% | 17.7<br><sub>29,18,17,17,18</sub> | 6.9<br><sub>10,7,4,4,11</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>2,2,3,5,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>0,1,3,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.8 | 0.9 | 12.4 |
| Patrick Williams | 96% | 16.1<br><sub>15,24,17,14,18</sub> | 5.6<br><sub>11,5,8,6,5</sub> |  | 2.3<br><sub>1,4,6,1,1</sub> |  | 1.0<br><sub>0,1,0,0,2</sub> |  | 0.7<br><sub>3,1,2,2,1</sub> |  | 0.6 | 0.3 | 0.8 | 8.9 |
| Jordan Hawkins | 88% | 12.0<br><sub>21,16,31,21,12</sub> | 5.2<br><sub>10,10,18,0,3</sub> |  | 1.4<br><sub>3,3,4,1,1</sub> |  | 0.9<br><sub>2,0,3,2,3</sub> |  | 0.6<br><sub>3,1,5,0,0</sub> |  | 0.3 | 0.2 | 0.5 | 7.4 |
| Noa Essengue | 98% | 11.6<br><sub>11,13,17,25,19</sub> | 4.8<br><sub>5,6,11,9,6</sub> |  | 2.4<br><sub>0,3,5,4,3</sub> |  | 0.5<br><sub>2,1,1,0,1</sub> |  | 0.5<br><sub>1,0,2,1,2</sub> |  | 0.5 | 0.2 | 0.7 | 7.8 |
| Zach Collins | 64% | 10.3<br><sub>19,-,-,3,12</sub> | 4.1<br><sub>6,-,-,5,7</sub> |  | 2.4<br><sub>3,-,-,1,1</sub> |  | 1.0<br><sub>2,-,-,1,0</sub> |  | 0.3<br><sub>2,-,-,1,1</sub> |  | 0.3 | 0.3 | 0.6 | 7.6 |
| Leonard Miller | 58% | 10.3<br><sub>-,-,-,9,12</sub> | 4.7<br><sub>-,-,-,4,2</sub> |  | 2.4<br><sub>-,-,-,4,2</sub> |  | 0.7<br><sub>-,-,-,2,1</sub> |  | 0.3<br><sub>-,-,-,1,0</sub> |  | 0.3 | 0.3 | 0.5 | 7.7 |
| Orlando Robinson | 25% | 7.0<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.2 |

</details>

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Franz Wagner | 99% | 35.0<br><sub>38,30,37,37,37</sub> | 26.9<br><sub>20,23,31,26,37</sub> | 27.5 · –<br><sub>o 48% · u 52%</sub> | 6.7<br><sub>9,4,6,12,7</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 6.8<br><sub>6,6,7,6,7</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 1.3<br><sub>0,1,1,1,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.5 | 2.8 | 40.3 |
| Desmond Bane | 99% | 33.6<br><sub>34,29,34,36,35</sub> | 20.0<br><sub>21,7,27,22,20</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>1,3,6,2,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 3.4<br><sub>5,5,2,2,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 3.1<br><sub>4,1,4,7,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.4 | 0.5 | 1.8 | 27.6 |
| Wendell Carter Jr. | 99% | 30.8<br><sub>38,27,38,35,27</sub> | 12.3<br><sub>9,17,11,7,13</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 8.5<br><sub>13,7,10,9,7</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>2,4,2,2,2</sub> |  | 0.8<br><sub>1,2,0,0,1</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.9 | 1.4 | 22.9 |
| Anthony Black | 99% | 29.4<br><sub>28,-,19,32,30</sub> | 13.2<br><sub>5,-,7,11,8</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>4,-,2,8,8</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 4.4<br><sub>2,-,5,8,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.2<br><sub>0,-,0,0,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.8 | 0.7 | 2.1 | 21.9 |
| Jalen Suggs | 98% | 27.6<br><sub>33,28,33,23,27</sub> | 10.8<br><sub>4,11,11,4,13</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>3,8,8,3,5</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.7<br><sub>5,11,6,4,1</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>0,2,3,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.8 | 0.6 | 2.2 | 19.8 |
| Tristan da Silva | 96% | 27.3<br><sub>33,27,29,31,30</sub> | 12.8<br><sub>16,22,9,23,14</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>3,4,4,8,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>1,2,2,1,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>4,6,3,7,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.3 | 0.9 | 18.4 |
| Goga Bitadze | 97% | 18.5<br><sub>13,33,25,18,29</sub> | 6.0<br><sub>2,4,4,5,8</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 6.3<br><sub>8,11,9,1,9</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 1.2<br><sub>1,1,2,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.4 | 0.8 | 13.6 |
| Kevin Porter Jr. | 66% | 15.6<br><sub>-,-,-,13,14</sub> | 7.4<br><sub>-,-,-,0,5</sub> |  | 2.9<br><sub>-,-,-,5,4</sub> |  | 3.2<br><sub>-,-,-,3,2</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 1.1 | 0.2 | 1.2 | 13.4 |
| Nikola Vucevic | 86% | 12.0<br><sub>-,26,19,15,8</sub> | 5.0<br><sub>-,15,3,6,0</sub> |  | 3.6<br><sub>-,9,5,1,2</sub> |  | 1.2<br><sub>-,2,1,0,0</sub> |  | 0.4<br><sub>-,1,1,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 9.8 |
| Jevon Carter | 80% | 8.6<br><sub>19,26,6,-,1</sub> | 3.6<br><sub>9,17,5,-,0</sub> |  | 0.9<br><sub>0,5,1,-,0</sub> |  | 0.9<br><sub>0,3,2,-,0</sub> |  | 0.5<br><sub>3,5,1,-,0</sub> |  | 0.4 | 0.1 | 0.3 | 5.5 |
| Jase Richardson | 58% | 7.7<br><sub>1,4,-,-,1</sub> | 2.9<br><sub>0,0,-,-,0</sub> |  | 0.8<br><sub>0,0,-,-,0</sub> |  | 0.9<br><sub>0,0,-,-,0</sub> |  | 0.2<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.6 |
| Jamal Cain | 64% | 7.3<br><sub>1,6,-,-,1</sub> | 2.9<br><sub>0,0,-,-,0</sub> |  | 1.5<br><sub>0,1,-,-,0</sub> |  | 0.3<br><sub>0,0,-,-,0</sub> |  | 0.2<br><sub>0,0,-,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.7 |
| Alex Morales | 52% | 6.4<br><sub>1,4,-,-,-</sub> | 1.5<br><sub>0,0,-,-,-</sub> |  | 1.1<br><sub>0,0,-,-,-</sub> |  | 0.5<br><sub>0,0,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.0 | 0.3 | 3.2 |

</details>


### IND @ WAS
Out: Justin Champagnie (WAS), Tristan Vukcevic (WAS), Jamir Watkins (WAS), Johnny Furphy (IND), Quenton Jackson (IND), Ben Sheppard (IND)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 120.6–114.7 | IND 66% | 1.50 / 2.98 | WAS +5.5 | 235.5 | WAS +5.5 covers 49%; o233.5 54% |
| Expected (weighted by chance each plays) | 120.6–114.9 | IND 66% | 1.52 / 2.92 | WAS +5.5 | 235.5 | WAS +5.5 covers 49%; o233.5 54% |
| if AJ Dybantsa plays | 120.5–115.2 | IND 65% | 1.54 / 2.84 | WAS +5.5 | 235.5 | WAS +5.5 covers 50%; o233.5 54% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Dybantsa (WAS) | Questionable | 55% | 36.0 | 18.7 | 8.3 | 3.5 | 1.4 | 1.1 | 0.5 | 2.2 | 30.4 | full tables below |

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Pascal Siakam | 98% | 32.3<br><sub>25,30,33,33,25</sub> | 25.3<br><sub>11,14,38,24,22</sub> | 21.5 · –<br><sub>o 52% · u 48%</sub> | 5.9<br><sub>2,5,2,8,1</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 3.9<br><sub>2,4,4,2,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>0,1,3,3,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.3 | 1.8 | 35.1 |
| Andrew Nembhard | 97% | 31.7<br><sub>26,38,27,35,27</sub> | 14.2<br><sub>14,9,5,10,5</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>4,1,2,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 8.1<br><sub>3,9,5,12,6</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>2,0,1,2,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.2 | 2.2 | 25.1 |
| Aaron Nesmith | 91% | 29.2<br><sub>24,35,34,32,30</sub> | 12.3<br><sub>6,19,6,16,17</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>4,6,5,4,2</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>0,4,1,3,4</sub> |  | 1.6<br><sub>0,3,1,2,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.8 | 0.4 | 1.3 | 18.5 |
| Kelly Oubre Jr. | 97% | 26.3<br><sub>17,37,31,24,32</sub> | 12.0<br><sub>8,19,17,14,16</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>3,4,4,3,5</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>0,0,2,2,1</sub> |  | 1.2<br><sub>0,2,3,1,4</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.6 | 0.9 | 17.4 |
| Ivica Zubac | 96% | 25.5<br><sub>24,34,30,19,24</sub> | 12.1<br><sub>5,14,5,12,16</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 10.5<br><sub>16,16,11,4,12</sub> | 10.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>2,4,1,2,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.7 | 1.4 | 24.5 |
| Tyrese Haliburton | 98% | 25.1<br><sub>-,-,16,-,21</sub> | 14.9<br><sub>-,-,12,-,33</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>-,-,2,-,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 7.3<br><sub>-,-,6,-,4</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>-,-,2,-,6</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.5 | 1.5 | 25.8 |
| Obi Toppin | 96% | 18.9<br><sub>15,22,18,16,24</sub> | 10.7<br><sub>2,15,8,8,13</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>3,2,3,2,6</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>1,0,0,3,1</sub> |  | 1.4<br><sub>0,3,0,2,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.5 | 0.2 | 0.9 | 16.3 |
| T.J. McConnell | 88% | 14.9<br><sub>-,12,18,-,17</sub> | 7.8<br><sub>-,8,14,-,5</sub> |  | 2.0<br><sub>-,1,3,-,1</sub> |  | 4.6<br><sub>-,2,6,-,6</sub> |  | 0.1<br><sub>-,0,0,-,1</sub> |  | 0.9 | 0.2 | 1.0 | 14.4 |
| Braden Smith | 80% | 12.9<br><sub>21,-,-,26,4</sub> | 3.6<br><sub>2,-,-,8,0</sub> |  | 1.4<br><sub>1,-,-,4,0</sub> |  | 2.7<br><sub>1,-,-,11,0</sub> |  | 0.3<br><sub>0,-,-,2,0</sub> |  | 0.7 | 0.2 | 0.7 | 7.7 |
| Jarace Walker | 67% | 12.2<br><sub>15,10,-,-,8</sub> | 5.0<br><sub>6,3,-,-,1</sub> |  | 2.9<br><sub>5,0,-,-,3</sub> |  | 1.4<br><sub>3,1,-,-,0</sub> |  | 0.5<br><sub>0,1,-,-,0</sub> |  | 0.4 | 0.2 | 0.7 | 9.3 |
| Larry Nance Jr. | 98% | 11.1<br><sub>8,10,15,8,19</sub> | 4.0<br><sub>2,4,11,6,7</sub> |  | 2.6<br><sub>2,5,6,3,4</sub> |  | 0.7<br><sub>2,0,0,0,1</sub> |  | 0.4<br><sub>0,0,1,1,1</sub> |  | 0.5 | 0.2 | 0.4 | 7.4 |
| Jalen Slawson | 96% | 10.0<br><sub>21,13,-,12,4</sub> | 3.4<br><sub>4,2,-,4,3</sub> |  | 2.4<br><sub>6,2,-,2,1</sub> |  | 1.0<br><sub>4,1,-,2,0</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.6 | 0.5 | 0.5 | 6.8 |
| Jay Huff | 67% | 9.7<br><sub>22,-,-,20,3</sub> | 4.9<br><sub>18,-,-,12,0</sub> |  | 2.0<br><sub>1,-,-,4,2</sub> |  | 0.6<br><sub>0,-,-,0,1</sub> |  | 0.5<br><sub>2,-,-,1,0</sub> |  | 0.2 | 0.6 | 0.4 | 7.5 |
| Kobe Brown | 67% | 7.9<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.0 |

</details>

<details><summary>WAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Anthony Davis | 99% | 38.2<br><sub>37,-,38,37,40</sub> | 27.8<br><sub>33,-,20,19,37</sub> | 24.5 · –<br><sub>o 52% · u 48%</sub> | 13.2<br><sub>13,-,10,14,16</sub> | 10.5<br><sub>o 58% · u 42%</sub> | 3.6<br><sub>1,-,7,4,4</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.7<br><sub>1,-,0,0,0</sub> |  | 1.3 | 1.6 | 2.4 | 44.6 |
| Kyshawn George | 99% | 36.8<br><sub>38,30,33,30,38</sub> | 20.2<br><sub>24,13,13,28,19</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 5.6<br><sub>9,5,4,6,3</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 5.3<br><sub>3,4,5,7,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>4,0,1,5,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.2 | 1.0 | 2.7 | 31.1 |
| Trae Young | 99% | 35.4<br><sub>35,31,31,30,35</sub> | 21.0<br><sub>17,19,26,12,15</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>0,3,2,2,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 10.2<br><sub>12,7,7,10,12</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>1,4,5,3,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.2 | 3.0 | 34.2 |
| Alex Sarr | 99% | 27.4<br><sub>24,29,21,29,19</sub> | 11.9<br><sub>7,9,9,4,2</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>2,4,5,6,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>0,1,0,2,2</sub> |  | 1.2<br><sub>1,1,1,1,0</sub> |  | 0.9 | 1.3 | 1.3 | 21.0 |
| Bilal Coulibaly | 99% | 26.8<br><sub>22,27,26,19,24</sub> | 9.1<br><sub>10,15,0,0,7</sub> | 6.5 · –<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>3,4,3,1,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>1,1,1,2,0</sub> |  | 1.0<br><sub>2,4,0,0,1</sub> |  | 1.1 | 0.8 | 1.0 | 15.0 |
| Tre Johnson | 98% | 19.1<br><sub>8,15,15,24,15</sub> | 8.2<br><sub>0,7,6,22,0</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>1,2,1,1,1</sub> |  | 1.0<br><sub>0,3,0,1,0</sub> |  | 1.2<br><sub>0,1,1,6,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.6 | 0.1 | 0.8 | 11.1 |
| Will Riley | 96% | 17.8<br><sub>5,17,16,21,22</sub> | 7.6<br><sub>5,6,2,7,10</sub> |  | 2.4<br><sub>0,2,2,2,2</sub> |  | 1.3<br><sub>0,0,0,2,2</sub> |  | 0.7<br><sub>1,0,0,1,1</sub> |  | 0.6 | 0.2 | 0.8 | 11.2 |
| Khris Middleton | 88% | 17.6<br><sub>18,9,16,3,12</sub> | 5.7<br><sub>0,0,6,0,3</sub> |  | 2.7<br><sub>5,0,1,1,2</sub> |  | 1.4<br><sub>0,1,0,1,0</sub> |  | 0.7<br><sub>0,0,2,0,1</sub> |  | 0.5 | 0.1 | 1.0 | 9.9 |
| Bub Carrington | 52% | 13.8<br><sub>7,14,-,-,-</sub> | 4.6<br><sub>0,0,-,-,-</sub> |  | 1.6<br><sub>2,2,-,-,-</sub> |  | 1.8<br><sub>0,2,-,-,-</sub> |  | 0.6<br><sub>0,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.7 | 7.9 |
| Deandre Ayton | 99% | 13.7<br><sub>5,21,10,10,-</sub> | 4.1<br><sub>0,4,4,4,-</sub> |  | 4.4<br><sub>2,7,2,2,-</sub> |  | 0.6<br><sub>0,0,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.4 | 0.6 | 9.2 |
| Anthony Gill | 38% | 11.1<br><sub>-,4,-,-,-</sub> | 3.8<br><sub>-,0,-,-,-</sub> |  | 2.0<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 6.6 |
| John Ukomadu | 2% | 8.6 | 3.4 |  | 1.4 |  | 0.7 |  | 0.2 |  | 0.2 | 0.2 | 0.5 | 5.6 |
| Tre Mann | 52% | 7.3<br><sub>1,9,-,2,-</sub> | 2.6<br><sub>0,2,-,0,-</sub> |  | 1.0<br><sub>0,2,-,0,-</sub> |  | 0.8<br><sub>1,0,-,0,-</sub> |  | 0.2<br><sub>0,0,-,0,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.4 |

</details>

<details><summary>if AJ Dybantsa plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Pascal Siakam (IND) | 98% | 32.3<br><sub>25,30,33,33,25</sub> | 25.3<br><sub>11,14,38,24,22</sub> | 21.5 · –<br><sub>o 52% · u 48%</sub> | 5.9<br><sub>2,5,2,8,1</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 3.9<br><sub>2,4,4,2,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>0,1,3,3,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.3 | 1.8 | 35.1 |
| Andrew Nembhard (IND) | 97% | 31.7<br><sub>26,38,27,35,27</sub> | 14.1<br><sub>14,9,5,10,5</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>4,1,2,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 8.0<br><sub>3,9,5,12,6</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>2,0,1,2,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.2 | 2.2 | 25.1 |
| Aaron Nesmith (IND) | 91% | 29.1<br><sub>24,35,34,32,30</sub> | 12.4<br><sub>6,19,6,16,17</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>4,6,5,4,2</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>0,4,1,3,4</sub> |  | 1.6<br><sub>0,3,1,2,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.8 | 0.4 | 1.3 | 18.6 |
| Kelly Oubre Jr. (IND) | 97% | 26.3<br><sub>17,37,31,24,32</sub> | 12.1<br><sub>8,19,17,14,16</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>3,4,4,3,5</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>0,0,2,2,1</sub> |  | 1.3<br><sub>0,2,3,1,4</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.6 | 0.9 | 17.4 |
| Ivica Zubac (IND) | 96% | 25.4<br><sub>24,34,30,19,24</sub> | 11.9<br><sub>5,14,5,12,16</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 10.5<br><sub>16,16,11,4,12</sub> | 10.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>2,4,1,2,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.7 | 1.4 | 24.4 |
| Tyrese Haliburton (IND) | 98% | 25.1<br><sub>-,-,16,-,21</sub> | 14.9<br><sub>-,-,12,-,33</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>-,-,2,-,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 7.3<br><sub>-,-,6,-,4</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>-,-,2,-,6</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.5 | 1.5 | 25.8 |
| Obi Toppin (IND) | 96% | 18.9<br><sub>15,22,18,16,24</sub> | 10.7<br><sub>2,15,8,8,13</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>3,2,3,2,6</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>1,0,0,3,1</sub> |  | 1.4<br><sub>0,3,0,2,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.5 | 0.2 | 0.9 | 16.3 |
| T.J. McConnell (IND) | 88% | 14.9<br><sub>-,12,18,-,17</sub> | 7.8<br><sub>-,8,14,-,5</sub> |  | 2.0<br><sub>-,1,3,-,1</sub> |  | 4.6<br><sub>-,2,6,-,6</sub> |  | 0.1<br><sub>-,0,0,-,1</sub> |  | 0.9 | 0.2 | 1.0 | 14.4 |
| Braden Smith (IND) | 80% | 12.9<br><sub>21,-,-,26,4</sub> | 3.7<br><sub>2,-,-,8,0</sub> |  | 1.4<br><sub>1,-,-,4,0</sub> |  | 2.6<br><sub>1,-,-,11,0</sub> |  | 0.3<br><sub>0,-,-,2,0</sub> |  | 0.7 | 0.1 | 0.7 | 7.7 |
| Jarace Walker (IND) | 67% | 12.1<br><sub>15,10,-,-,8</sub> | 5.0<br><sub>6,3,-,-,1</sub> |  | 2.9<br><sub>5,0,-,-,3</sub> |  | 1.3<br><sub>3,1,-,-,0</sub> |  | 0.5<br><sub>0,1,-,-,0</sub> |  | 0.4 | 0.2 | 0.7 | 9.2 |
| Larry Nance Jr. (IND) | 98% | 11.2<br><sub>8,10,15,8,19</sub> | 4.0<br><sub>2,4,11,6,7</sub> |  | 2.6<br><sub>2,5,6,3,4</sub> |  | 0.7<br><sub>2,0,0,0,1</sub> |  | 0.4<br><sub>0,0,1,1,1</sub> |  | 0.5 | 0.2 | 0.4 | 7.4 |
| Jalen Slawson (IND) | 96% | 9.9<br><sub>21,13,-,12,4</sub> | 3.4<br><sub>4,2,-,4,3</sub> |  | 2.3<br><sub>6,2,-,2,1</sub> |  | 1.0<br><sub>4,1,-,2,0</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.6 | 0.5 | 0.5 | 6.7 |
| Jay Huff (IND) | 67% | 9.6<br><sub>22,-,-,20,3</sub> | 4.8<br><sub>18,-,-,12,0</sub> |  | 1.9<br><sub>1,-,-,4,2</sub> |  | 0.6<br><sub>0,-,-,0,1</sub> |  | 0.5<br><sub>2,-,-,1,0</sub> |  | 0.2 | 0.6 | 0.4 | 7.3 |
| Kobe Brown (IND) | 67% | 7.9<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.0 |
| Anthony Davis (WAS) | 99% | 36.7<br><sub>37,-,38,37,40</sub> | 26.1<br><sub>33,-,20,19,37</sub> | 24.5 · –<br><sub>o 52% · u 48%</sub> | 12.6<br><sub>13,-,10,14,16</sub> | 10.5<br><sub>o 58% · u 42%</sub> | 3.4<br><sub>1,-,7,4,4</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.7<br><sub>1,-,0,0,0</sub> |  | 1.2 | 1.6 | 2.2 | 42.1 |
| AJ Dybantsa (WAS) | 100% | 36.0<br><sub>41,36,33,35,35</sub> | 18.7<br><sub>20,16,17,25,22</sub> | 18.5 · – | 8.3<br><sub>11,6,6,14,8</sub> | 6.5 | 3.5<br><sub>7,3,4,3,2</sub> | 3.5 | 1.4<br><sub>2,2,2,1,2</sub> | 1.5 | 1.1 | 0.5 | 2.2 | 30.4 |
| Kyshawn George (WAS) | 99% | 35.0<br><sub>38,30,33,30,38</sub> | 18.2<br><sub>24,13,13,28,19</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>9,5,4,6,3</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 4.9<br><sub>3,4,5,7,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>4,0,1,5,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 1.0 | 2.3 | 28.3 |
| Trae Young (WAS) | 99% | 34.2<br><sub>35,31,31,30,35</sub> | 18.7<br><sub>17,19,26,12,15</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>0,3,2,2,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 10.1<br><sub>12,7,7,10,12</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>1,4,5,3,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.2 | 2.8 | 31.6 |
| Alex Sarr (WAS) | 99% | 24.8<br><sub>24,29,21,29,19</sub> | 10.4<br><sub>7,9,9,4,2</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 6.3<br><sub>2,4,5,6,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>0,1,0,2,2</sub> |  | 1.1<br><sub>1,1,1,1,0</sub> |  | 0.8 | 1.2 | 1.1 | 18.5 |
| Bilal Coulibaly (WAS) | 99% | 23.1<br><sub>22,27,26,19,24</sub> | 7.5<br><sub>10,15,0,0,7</sub> | 6.5 · –<br><sub>o 55% · u 45%</sub> | 3.6<br><sub>3,4,3,1,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>1,1,1,2,0</sub> |  | 0.8<br><sub>2,4,0,0,1</sub> |  | 0.9 | 0.7 | 0.9 | 12.6 |
| Tre Johnson (WAS) | 98% | 15.4<br><sub>8,15,15,24,15</sub> | 6.4<br><sub>0,7,6,22,0</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>1,2,1,1,1</sub> |  | 0.8<br><sub>0,3,0,1,0</sub> |  | 0.9<br><sub>0,1,1,6,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.4 | 0.1 | 0.6 | 8.7 |
| Will Riley (WAS) | 96% | 14.0<br><sub>5,17,16,21,22</sub> | 5.6<br><sub>5,6,2,7,10</sub> |  | 1.8<br><sub>0,2,2,2,2</sub> |  | 1.0<br><sub>0,0,0,2,2</sub> |  | 0.5<br><sub>1,0,0,1,1</sub> |  | 0.5 | 0.1 | 0.7 | 8.5 |
| Khris Middleton (WAS) | 88% | 13.2<br><sub>18,9,16,3,12</sub> | 3.9<br><sub>0,0,6,0,3</sub> |  | 2.0<br><sub>5,0,1,1,2</sub> |  | 1.1<br><sub>0,1,0,1,0</sub> |  | 0.4<br><sub>0,0,2,0,1</sub> |  | 0.4 | 0.1 | 0.7 | 7.0 |
| Deandre Ayton (WAS) | 99% | 9.8<br><sub>5,21,10,10,-</sub> | 2.9<br><sub>0,4,4,4,-</sub> |  | 3.2<br><sub>2,7,2,2,-</sub> |  | 0.4<br><sub>0,0,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.2 | 0.3 | 0.4 | 6.6 |
| Bub Carrington (WAS) | 52% | 9.7<br><sub>7,14,-,-,-</sub> | 3.1<br><sub>0,0,-,-,-</sub> |  | 1.1<br><sub>2,2,-,-,-</sub> |  | 1.3<br><sub>0,2,-,-,-</sub> |  | 0.3<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.5 |
| John Ukomadu (WAS) | 2% | 8.5 | 3.5 |  | 1.5 |  | 0.7 |  | 0.2 |  | 0.2 | 0.2 | 0.5 | 5.7 |
| Anthony Gill (WAS) | 38% | 7.0<br><sub>-,4,-,-,-</sub> | 2.5<br><sub>-,0,-,-,-</sub> |  | 1.3<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.3 |
| Tre Mann (WAS) | 52% | 5.7<br><sub>1,9,-,2,-</sub> | 2.3<br><sub>0,2,-,0,-</sub> |  | 0.8<br><sub>0,2,-,0,-</sub> |  | 0.7<br><sub>1,0,-,0,-</sub> |  | 0.1<br><sub>0,0,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.8 |

</details>


### NOP @ BKN
Out: Chaney Johnson (BKN), Drake Powell (BKN), Ben Saraf (BKN), Nolan Traore (BKN), Moritz Wagner (BKN), Jaron Pierre Jr. (NOP)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 115.9–112.8 | NOP 59% | 1.71 / 2.41 | BKN +3.5 | 228.5 | BKN +1.5 covers 44%; o229.5 48% |
| Expected (weighted by chance each plays) | 116.1–112.6 | NOP 60% | 1.67 / 2.49 | BKN +3.5 | 228.5 | BKN +1.5 covers 43%; o229.5 48% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Karlo Matkovic (NOP) | Questionable | 55% | 8.1 | 2.8 | 1.8 | 0.4 | 0.2 | 0.3 | 0.4 | 0.4 | 5.1 | small |
| Bennedict Mathurin (NOP) | Questionable | 55% | 9.5 | 4.4 | 1.6 | 0.8 | 0.2 | 0.3 | 0.1 | 0.6 | 6.7 | small |
| DeAndre Jordan (NOP) | Questionable | 55% | 8.3 | 2.2 | 3.1 | 0.4 | 0.0 | 0.3 | 0.4 | 0.4 | 5.7 | small |

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trey Murphy III | 99% | 31.9<br><sub>34,35,-,35,30</sub> | 17.0<br><sub>25,30,-,21,12</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>2,5,-,6,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>0,3,-,3,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>3,4,-,3,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.5 | 0.4 | 1.6 | 24.8 |
| Zion Williamson | 91% | 31.7<br><sub>31,-,38,35,32</sub> | 22.5<br><sub>25,-,34,18,29</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 6.0<br><sub>7,-,12,5,9</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>5,-,5,5,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 0.4<br><sub>0,-,2,0,2</sub> | 0.5<br><sub>o 31% · u 69%</sub> | 1.3 | 0.8 | 2.2 | 31.7 |
| Jeremiah Fears | 99% | 30.4<br><sub>28,37,37,34,25</sub> | 16.1<br><sub>11,11,21,20,14</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>1,2,3,7,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.4<br><sub>4,5,6,10,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>0,1,0,0,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.4 | 0.6 | 2.7 | 25.8 |
| Saddiq Bey | 99% | 29.4<br><sub>25,31,29,32,27</sub> | 14.5<br><sub>8,6,12,20,7</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>6,7,3,4,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>3,5,0,3,4</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 2.0<br><sub>0,0,2,3,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.2 | 1.0 | 21.6 |
| Jalen Green | 99% | 27.0<br><sub>-,-,-,-,28</sub> | 13.7<br><sub>-,-,-,-,19</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>-,-,-,-,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 2.9<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>-,-,-,-,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.4 | 2.1 | 20.3 |
| Herbert Jones | 99% | 22.3<br><sub>34,32,-,-,15</sub> | 6.2<br><sub>7,2,-,-,3</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>6,5,-,-,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>3,2,-,-,1</sub> |  | 0.8<br><sub>1,0,-,-,1</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 1.2 | 0.4 | 1.1 | 10.8 |
| Jordan Poole | 96% | 19.5<br><sub>23,24,19,19,21</sub> | 10.6<br><sub>16,23,10,6,13</sub> |  | 1.8<br><sub>5,1,2,0,1</sub> |  | 2.5<br><sub>2,0,3,2,3</sub> |  | 1.7<br><sub>3,3,2,1,3</sub> |  | 0.7 | 0.3 | 1.3 | 14.8 |
| Derik Queen | 99% | 18.9<br><sub>16,31,19,20,15</sub> | 9.7<br><sub>11,22,7,12,7</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 5.8<br><sub>8,12,4,10,4</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>2,1,3,1,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.4<br><sub>0,2,1,0,0</sub> |  | 0.8 | 0.9 | 1.8 | 17.4 |
| Yves Missi | 98% | 15.7<br><sub>31,12,-,17,13</sub> | 4.5<br><sub>2,2,-,2,2</sub> | 4.5 · –<br><sub>o 45% · u 55%</sub> | 5.2<br><sub>12,5,-,9,5</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 0.9<br><sub>4,0,-,1,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 1.0 | 0.7 | 10.5 |
| Trendon Watford | 91% | 15.2<br><sub>18,24,22,18,18</sub> | 5.0<br><sub>0,10,7,2,3</sub> |  | 3.1<br><sub>6,3,6,4,5</sub> |  | 1.4<br><sub>3,1,2,1,2</sub> |  | 0.1<br><sub>0,0,1,0,0</sub> |  | 0.5 | 0.4 | 1.0 | 9.6 |
| Bryce McGowens | 86% | 14.6<br><sub>-,11,34,31,15</sub> | 5.6<br><sub>-,3,18,22,10</sub> |  | 1.7<br><sub>-,3,2,6,1</sub> |  | 1.0<br><sub>-,1,2,3,0</sub> |  | 0.5<br><sub>-,0,4,3,2</sub> |  | 0.6 | 0.2 | 0.5 | 8.3 |

</details>

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Michael Porter Jr. | 96% | 35.2<br><sub>31,37,38,41,32</sub> | 21.8<br><sub>17,23,24,35,21</sub> | 22.5 · –<br><sub>o 46% · u 54%</sub> | 7.1<br><sub>2,7,8,6,6</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>0,3,5,2,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>3,4,6,6,5</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.4 | 2.3 | 31.7 |
| Julius Randle | 99% | 34.7<br><sub>31,35,35,37,31</sub> | 22.8<br><sub>21,28,20,18,24</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>5,6,6,5,8</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>5,3,4,7,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>0,3,4,0,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.2 | 3.4 | 34.4 |
| Mikel Brown Jr. | 99% | 28.9<br><sub>25,26,31,29,29</sub> | 15.0<br><sub>21,9,9,24,12</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>2,0,2,6,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 4.3<br><sub>2,5,6,3,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>4,1,1,5,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.2 | 2.2 | 21.8 |
| Day'Ron Sharpe | 99% | 26.8<br><sub>20,29,28,28,28</sub> | 11.8<br><sub>7,19,15,8,4</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 9.0<br><sub>4,12,6,3,9</sub> | 8.5<br><sub>o 54% · u 46%</sub> | 4.0<br><sub>2,5,0,8,5</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 0.3<br><sub>0,1,0,0,0</sub> |  | 1.4 | 1.4 | 2.0 | 24.7 |
| Noah Clowney | 99% | 25.3<br><sub>21,24,21,27,27</sub> | 10.3<br><sub>6,8,15,12,9</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>3,4,2,6,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>3,2,2,2,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>1,2,4,2,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.7 | 0.8 | 1.1 | 16.2 |
| Danny Wolf | 96% | 24.8<br><sub>22,24,25,27,26</sub> | 10.0<br><sub>5,3,3,11,22</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>2,2,6,11,10</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>3,1,2,1,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.5<br><sub>1,1,1,2,6</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.6 | 0.7 | 1.5 | 18.5 |
| Egor Demin | 99% | 23.1<br><sub>17,22,20,18,20</sub> | 10.4<br><sub>7,16,9,3,6</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>1,2,2,1,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 3.3<br><sub>1,3,3,6,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>1,4,1,1,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.4 | 1.9 | 16.3 |
| Keon Ellis | 98% | 21.7<br><sub>17,24,21,24,18</sub> | 6.2<br><sub>0,6,4,8,9</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>1,4,1,4,0</sub> |  | 1.5<br><sub>1,4,1,2,0</sub> |  | 0.9<br><sub>0,1,1,2,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.1 | 0.6 | 0.7 | 9.9 |
| Grant Nelson | 96% | 13.6<br><sub>21,20,21,9,15</sub> | 3.4<br><sub>0,6,2,0,6</sub> |  | 3.1<br><sub>5,2,4,3,3</sub> |  | 1.4<br><sub>4,1,2,1,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.8 | 0.7 | 7.9 |
| Terance Mann | 58% | 11.8<br><sub>7,-,-,-,5</sub> | 2.9<br><sub>2,-,-,-,2</sub> |  | 1.4<br><sub>0,-,-,-,0</sub> |  | 1.1<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.4 | 0.2 | 0.5 | 5.4 |
| Josh Minott | 52% | 10.8<br><sub>9,-,-,-,5</sub> | 5.2<br><sub>3,-,-,-,0</sub> |  | 2.0<br><sub>1,-,-,-,1</sub> |  | 0.6<br><sub>0,-,-,-,1</sub> |  | 0.6<br><sub>1,-,-,-,0</sub> |  | 0.6 | 0.5 | 0.6 | 7.7 |
| Tyler Bilodeau | 58% | 8.1<br><sub>-,-,-,-,5</sub> | 2.9<br><sub>-,-,-,-,3</sub> |  | 1.9<br><sub>-,-,-,-,2</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.3 | 0.1 | 0.5 | 5.3 |

</details>


### CLE @ MIA
Out: Norchad Omier (CLE), Craig Porter Jr. (CLE), Nae'Qwan Tomlin (CLE)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.9–118.5 | CLE 48% | 2.08 / 1.92 | MIA -1.5 | 236.5 | MIA -1.5 covers 49%; o233.5 56% |
| Expected (weighted by chance each plays) | 117.9–120.5 | CLE 43% | 2.33 / 1.75 | MIA -2.5 | 237.5 | MIA -1.5 covers 54%; o233.5 60% |
| if Giannis Antetokounmpo plays | 117.4–121.1 | CLE 40% | 2.52 / 1.66 | MIA -3.5 | 238.5 | MIA -1.5 covers 57%; o233.5 60% |
| if Klay Thompson plays | 118.0–120.6 | CLE 43% | 2.35 / 1.74 | MIA -2.5 | 238.5 | MIA -1.5 covers 55%; o233.5 60% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Giannis Antetokounmpo (MIA) | Questionable | 55% | 34.9 | 31.4 | 12.0 | 5.6 | 0.6 | 1.1 | 1.0 | 3.3 | 48.9 | full tables below |
| Klay Thompson (MIA) | Questionable | 55% | 27.5 | 15.4 | 2.4 | 2.3 | 3.0 | 0.6 | 0.6 | 1.1 | 20.2 | full tables below |
| Meleek Thomas (CLE) | Questionable | 55% | 17.3 | 8.5 | 2.0 | 1.5 | 1.2 | 0.8 | 0.1 | 0.8 | 12.0 | small |

<details><summary>CLE players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell | 99% | 34.7<br><sub>34,35,36,36,37</sub> | 27.3<br><sub>30,27,27,22,31</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>4,4,1,6,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.5<br><sub>4,9,3,4,8</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.8<br><sub>1,2,1,2,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.5 | 0.3 | 2.9 | 37.3 |
| James Harden | 99% | 34.6<br><sub>36,34,-,32,35</sub> | 20.1<br><sub>28,20,-,19,12</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>1,4,-,5,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>5,9,-,9,5</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>1,2,-,4,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.4 | 3.4 | 31.8 |
| Jarrett Allen | 96% | 29.4<br><sub>32,33,32,32,32</sub> | 13.7<br><sub>10,21,9,22,14</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 9.1<br><sub>5,11,12,12,9</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>1,2,3,1,4</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.1 | 1.4 | 24.6 |
| Peyton Watson | 93% | 28.0<br><sub>27,27,28,28,31</sub> | 12.6<br><sub>8,11,17,18,18</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>5,2,2,4,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>2,1,3,2,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.5<br><sub>2,2,1,1,4</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.8 | 1.1 | 1.5 | 19.2 |
| Evan Mobley | 92% | 27.6<br><sub>-,-,-,-,-</sub> | 13.9<br><sub>-,-,-,-,-</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 7.2<br><sub>-,-,-,-,-</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.7 | 1.2 | 1.6 | 24.0 |
| Jaylon Tyson | 98% | 23.7<br><sub>29,25,31,28,24</sub> | 8.7<br><sub>6,4,10,4,3</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>6,4,6,5,1</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>4,3,2,3,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.3<br><sub>2,0,2,0,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.7 | 0.3 | 1.1 | 14.7 |
| Sam Merrill | 99% | 23.4<br><sub>24,20,29,23,26</sub> | 8.9<br><sub>5,3,20,14,5</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>1,1,5,3,0</sub> |  | 2.0<br><sub>0,2,3,2,5</sub> |  | 1.7<br><sub>1,1,6,2,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.1 | 0.6 | 13.3 |
| Tyrese Proctor | 98% | 19.3<br><sub>16,17,19,21,20</sub> | 7.8<br><sub>2,10,2,2,8</sub> |  | 2.3<br><sub>3,0,1,1,2</sub> |  | 2.3<br><sub>1,1,3,2,1</sub> |  | 1.1<br><sub>0,1,0,0,1</sub> |  | 0.6 | 0.1 | 0.9 | 12.5 |
| Thomas Bryant | 96% | 13.2<br><sub>16,12,16,16,16</sub> | 6.0<br><sub>5,2,4,7,6</sub> |  | 3.8<br><sub>8,4,7,6,3</sub> |  | 0.6<br><sub>1,0,0,0,0</sub> |  | 0.6<br><sub>1,0,0,1,1</sub> |  | 0.3 | 0.4 | 0.6 | 10.4 |
| Mario Hezonja | 84% | 12.8<br><sub>10,11,15,-,11</sub> | 5.2<br><sub>0,3,7,-,7</sub> |  | 3.5<br><sub>3,2,4,-,2</sub> |  | 1.1<br><sub>0,1,2,-,0</sub> |  | 0.5<br><sub>0,1,1,-,0</sub> |  | 0.3 | 0.1 | 0.6 | 9.8 |
| Ernest Udeh Jr. | 58% | 5.9<br><sub>-,-,-,-,1</sub> | 0.3<br><sub>-,-,-,-,0</sub> |  | 3.2<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 2.1 | 0.2 | 1.8 | 3.9 |
| Zack Austin | 63% | 5.5<br><sub>-,-,-,3,4</sub> | 2.1<br><sub>-,-,-,3,0</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.6<br><sub>-,-,-,0,1</sub> |  | 0.2<br><sub>-,-,-,1,0</sub> |  | 0.1 | 0.1 | 0.2 | 2.9 |

</details>

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Davion Mitchell | 99% | 37.8<br><sub>36,37,37,37,34</sub> | 18.2<br><sub>12,14,16,16,11</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>1,1,2,2,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 9.7<br><sub>9,9,9,12,8</sub> | 9.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>1,1,3,2,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.3 | 0.3 | 2.8 | 31.2 |
| Bam Adebayo | 99% | 36.5<br><sub>37,38,36,35,34</sub> | 24.5<br><sub>25,19,8,23,20</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 10.3<br><sub>7,9,10,13,1</sub> | 9.5<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>0,3,5,9,1</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>1,2,0,2,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.6 | 0.7 | 2.0 | 39.2 |
| Pelle Larsson | 93% | 31.7<br><sub>30,30,29,17,29</sub> | 14.3<br><sub>11,12,13,0,14</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>1,4,1,1,6</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 4.2<br><sub>3,5,3,2,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.4<br><sub>1,2,1,0,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.2 | 2.2 | 22.5 |
| Andrew Wiggins | 99% | 29.6<br><sub>24,22,23,18,21</sub> | 15.0<br><sub>7,9,5,8,10</sub> |  | 4.0<br><sub>4,2,4,1,5</sub> |  | 2.3<br><sub>2,2,1,0,2</sub> |  | 1.8<br><sub>1,1,1,1,2</sub> |  | 0.9 | 0.8 | 1.3 | 21.4 |
| Ryan Conwell | 98% | 28.5<br><sub>25,18,23,27,20</sub> | 11.7<br><sub>8,6,4,13,8</sub> |  | 3.3<br><sub>2,2,5,2,3</sub> |  | 2.4<br><sub>1,3,2,3,1</sub> |  | 1.9<br><sub>2,2,0,3,2</sub> |  | 1.0 | 0.2 | 1.2 | 17.4 |
| Bobby Portis | 99% | 23.9<br><sub>15,18,17,14,17</sub> | 11.8<br><sub>9,8,2,8,11</sub> |  | 6.6<br><sub>2,9,5,8,6</sub> |  | 1.6<br><sub>0,0,1,1,0</sub> |  | 1.6<br><sub>1,2,0,2,1</sub> |  | 0.7 | 0.3 | 0.9 | 19.9 |
| Nikola Jovic | 64% | 22.0<br><sub>-,-,5,13,27</sub> | 9.2<br><sub>-,-,1,0,12</sub> |  | 4.1<br><sub>-,-,2,1,5</sub> |  | 3.0<br><sub>-,-,0,3,9</sub> |  | 1.3<br><sub>-,-,0,0,2</sub> |  | 0.7 | 0.5 | 1.1 | 16.4 |
| Myron Gardner | 91% | 18.8<br><sub>11,10,10,15,15</sub> | 7.5<br><sub>5,3,2,10,6</sub> |  | 4.2<br><sub>1,1,2,0,4</sub> |  | 1.6<br><sub>0,0,0,0,0</sub> |  | 0.9<br><sub>1,1,0,2,0</sub> |  | 0.7 | 0.4 | 0.8 | 13.2 |
| Simone Fontecchio | 52% | 18.0<br><sub>-,-,-,-,17</sub> | 8.8<br><sub>-,-,-,-,10</sub> |  | 3.2<br><sub>-,-,-,-,3</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 1.4<br><sub>-,-,-,-,2</sub> |  | 0.6 | 0.2 | 0.7 | 13.4 |
| Tim Hardaway Jr. | 38% | 16.8<br><sub>9,4,-,-,-</sub> | 7.5<br><sub>3,0,-,-,-</sub> |  | 1.9<br><sub>0,0,-,-,-</sub> |  | 1.0<br><sub>1,0,-,-,-</sub> |  | 1.1<br><sub>1,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 10.3 |
| Dru Smith | 38% | 13.8<br><sub>-,-,-,-,3</sub> | 4.8<br><sub>-,-,-,-,0</sub> |  | 2.0<br><sub>-,-,-,-,0</sub> |  | 2.3<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.9 | 0.2 | 0.7 | 9.1 |
| Keshad Johnson | 52% | 9.4<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.5 | 6.3 |
| Nick Richards | 47% | 9.1<br><sub>-,-,-,-,4</sub> | 3.5<br><sub>-,-,-,-,2</sub> |  | 3.1<br><sub>-,-,-,-,2</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.4 | 0.6 | 7.0 |

</details>

<details><summary>if Klay Thompson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell (CLE) | 99% | 34.7<br><sub>34,35,36,36,37</sub> | 27.3<br><sub>30,27,27,22,31</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>4,4,1,6,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.6<br><sub>4,9,3,4,8</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.8<br><sub>1,2,1,2,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.5 | 0.3 | 2.9 | 37.4 |
| James Harden (CLE) | 99% | 34.6<br><sub>36,34,-,32,35</sub> | 20.1<br><sub>28,20,-,19,12</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>1,4,-,5,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>5,9,-,9,5</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>1,2,-,4,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.4 | 3.4 | 31.8 |
| Jarrett Allen (CLE) | 96% | 29.5<br><sub>32,33,32,32,32</sub> | 13.7<br><sub>10,21,9,22,14</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 9.1<br><sub>5,11,12,12,9</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>1,2,3,1,4</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.1 | 1.4 | 24.7 |
| Peyton Watson (CLE) | 93% | 28.0<br><sub>27,27,28,28,31</sub> | 12.6<br><sub>8,11,17,18,18</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>5,2,2,4,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>2,1,3,2,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.5<br><sub>2,2,1,1,4</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9 | 1.1 | 1.5 | 19.2 |
| Evan Mobley (CLE) | 92% | 27.5<br><sub>-,-,-,-,-</sub> | 13.9<br><sub>-,-,-,-,-</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 7.1<br><sub>-,-,-,-,-</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.7 | 1.2 | 1.6 | 23.9 |
| Jaylon Tyson (CLE) | 98% | 23.7<br><sub>29,25,31,28,24</sub> | 8.8<br><sub>6,4,10,4,3</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>6,4,6,5,1</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>4,3,2,3,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.3<br><sub>2,0,2,0,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.6 | 0.3 | 1.1 | 14.8 |
| Sam Merrill (CLE) | 99% | 23.5<br><sub>24,20,29,23,26</sub> | 8.9<br><sub>5,3,20,14,5</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>1,1,5,3,0</sub> |  | 2.0<br><sub>0,2,3,2,5</sub> |  | 1.7<br><sub>1,1,6,2,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.1 | 0.7 | 13.4 |
| Tyrese Proctor (CLE) | 98% | 19.3<br><sub>16,17,19,21,20</sub> | 7.8<br><sub>2,10,2,2,8</sub> |  | 2.4<br><sub>3,0,1,1,2</sub> |  | 2.2<br><sub>1,1,3,2,1</sub> |  | 1.1<br><sub>0,1,0,0,1</sub> |  | 0.6 | 0.1 | 0.9 | 12.4 |
| Thomas Bryant (CLE) | 96% | 13.3<br><sub>16,12,16,16,16</sub> | 6.0<br><sub>5,2,4,7,6</sub> |  | 3.8<br><sub>8,4,7,6,3</sub> |  | 0.6<br><sub>1,0,0,0,0</sub> |  | 0.6<br><sub>1,0,0,1,1</sub> |  | 0.3 | 0.4 | 0.5 | 10.4 |
| Mario Hezonja (CLE) | 84% | 12.8<br><sub>10,11,15,-,11</sub> | 5.3<br><sub>0,3,7,-,7</sub> |  | 3.5<br><sub>3,2,4,-,2</sub> |  | 1.1<br><sub>0,1,2,-,0</sub> |  | 0.5<br><sub>0,1,1,-,0</sub> |  | 0.3 | 0.1 | 0.6 | 9.9 |
| Ernest Udeh Jr. (CLE) | 58% | 5.9<br><sub>-,-,-,-,1</sub> | 0.3<br><sub>-,-,-,-,0</sub> |  | 3.2<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 2.1 | 0.1 | 1.8 | 3.9 |
| Zack Austin (CLE) | 63% | 5.6<br><sub>-,-,-,3,4</sub> | 2.1<br><sub>-,-,-,3,0</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.6<br><sub>-,-,-,0,1</sub> |  | 0.2<br><sub>-,-,-,1,0</sub> |  | 0.2 | 0.1 | 0.2 | 2.9 |
| Davion Mitchell (MIA) | 99% | 37.3<br><sub>36,37,37,37,34</sub> | 17.3<br><sub>12,14,16,16,11</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>1,1,2,2,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 9.3<br><sub>9,9,9,12,8</sub> | 9.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>1,1,3,2,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.3 | 2.6 | 29.7 |
| Bam Adebayo (MIA) | 99% | 36.5<br><sub>37,38,36,35,34</sub> | 23.1<br><sub>25,19,8,23,20</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 10.1<br><sub>7,9,10,13,1</sub> | 9.5<br><sub>o 52% · u 48%</sub> | 4.1<br><sub>0,3,5,9,1</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>1,2,0,2,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.6 | 0.7 | 1.9 | 37.3 |
| Pelle Larsson (MIA) | 93% | 29.1<br><sub>30,30,29,17,29</sub> | 12.8<br><sub>11,12,13,0,14</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>1,4,1,1,6</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.5<br><sub>3,5,3,2,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>1,2,1,0,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.2 | 1.9 | 19.9 |
| Klay Thompson (MIA) | 100% | 27.5<br><sub>21,30,28,29,19</sub> | 15.4<br><sub>6,17,27,18,6</sub> | 14.5 · – | 2.4<br><sub>2,3,3,4,1</sub> | 2.5 | 2.3<br><sub>7,1,1,1,4</sub> |  | 3.0<br><sub>2,3,7,3,0</sub> | 3.5 | 0.6 | 0.6 | 1.1 | 20.2 |
| Andrew Wiggins (MIA) | 99% | 27.3<br><sub>24,22,23,18,21</sub> | 12.8<br><sub>7,9,5,8,10</sub> |  | 3.7<br><sub>4,2,4,1,5</sub> |  | 1.9<br><sub>2,2,1,0,2</sub> |  | 1.6<br><sub>1,1,1,1,2</sub> |  | 0.8 | 0.8 | 1.1 | 18.4 |
| Ryan Conwell (MIA) | 98% | 24.1<br><sub>25,18,23,27,20</sub> | 9.7<br><sub>8,6,4,13,8</sub> |  | 2.8<br><sub>2,2,5,2,3</sub> |  | 1.8<br><sub>1,3,2,3,1</sub> |  | 1.5<br><sub>2,2,0,3,2</sub> |  | 0.9 | 0.2 | 0.9 | 14.3 |
| Bobby Portis (MIA) | 99% | 19.9<br><sub>15,18,17,14,17</sub> | 9.5<br><sub>9,8,2,8,11</sub> |  | 5.5<br><sub>2,9,5,8,6</sub> |  | 1.3<br><sub>0,0,1,1,0</sub> |  | 1.3<br><sub>1,2,0,2,1</sub> |  | 0.6 | 0.3 | 0.7 | 16.3 |
| Nikola Jovic (MIA) | 64% | 19.5<br><sub>-,-,5,13,27</sub> | 7.9<br><sub>-,-,1,0,12</sub> |  | 3.5<br><sub>-,-,2,1,5</sub> |  | 2.6<br><sub>-,-,0,3,9</sub> |  | 1.0<br><sub>-,-,0,0,2</sub> |  | 0.6 | 0.4 | 1.0 | 14.1 |
| Simone Fontecchio (MIA) | 52% | 15.3<br><sub>-,-,-,-,17</sub> | 7.6<br><sub>-,-,-,-,10</sub> |  | 2.7<br><sub>-,-,-,-,3</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 1.1<br><sub>-,-,-,-,2</sub> |  | 0.5 | 0.1 | 0.6 | 11.4 |
| Myron Gardner (MIA) | 91% | 15.2<br><sub>11,10,10,15,15</sub> | 5.7<br><sub>5,3,2,10,6</sub> |  | 3.4<br><sub>1,1,2,0,4</sub> |  | 1.2<br><sub>0,0,0,0,0</sub> |  | 0.7<br><sub>1,1,0,2,0</sub> |  | 0.5 | 0.3 | 0.7 | 10.2 |
| Tim Hardaway Jr. (MIA) | 38% | 13.2<br><sub>9,4,-,-,-</sub> | 5.8<br><sub>3,0,-,-,-</sub> |  | 1.5<br><sub>0,0,-,-,-</sub> |  | 0.7<br><sub>1,0,-,-,-</sub> |  | 0.8<br><sub>1,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 7.9 |
| Dru Smith (MIA) | 38% | 10.0<br><sub>-,-,-,-,3</sub> | 3.4<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,0</sub> |  | 1.5<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.7 | 0.2 | 0.6 | 6.3 |
| Keshad Johnson (MIA) | 52% | 7.7<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.4 |
| Nick Richards (MIA) | 47% | 7.1<br><sub>-,-,-,-,4</sub> | 2.8<br><sub>-,-,-,-,2</sub> |  | 2.5<br><sub>-,-,-,-,2</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.1 | 0.3 | 0.5 | 5.5 |

</details>

<details><summary>if Giannis Antetokounmpo plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell (CLE) | 99% | 34.8<br><sub>34,35,36,36,37</sub> | 27.4<br><sub>30,27,27,22,31</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>4,4,1,6,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.6<br><sub>4,9,3,4,8</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.8<br><sub>1,2,1,2,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.5 | 0.4 | 2.9 | 37.5 |
| James Harden (CLE) | 99% | 34.6<br><sub>36,34,-,32,35</sub> | 20.1<br><sub>28,20,-,19,12</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>1,4,-,5,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>5,9,-,9,5</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>1,2,-,4,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.4 | 3.4 | 31.8 |
| Jarrett Allen (CLE) | 96% | 29.5<br><sub>32,33,32,32,32</sub> | 13.7<br><sub>10,21,9,22,14</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 9.1<br><sub>5,11,12,12,9</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>1,2,3,1,4</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.1 | 1.4 | 24.7 |
| Peyton Watson (CLE) | 93% | 27.9<br><sub>27,27,28,28,31</sub> | 12.6<br><sub>8,11,17,18,18</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>5,2,2,4,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>2,1,3,2,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.5<br><sub>2,2,1,1,4</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9 | 1.1 | 1.5 | 19.3 |
| Evan Mobley (CLE) | 92% | 27.6<br><sub>-,-,-,-,-</sub> | 13.9<br><sub>-,-,-,-,-</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 7.2<br><sub>-,-,-,-,-</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.7 | 1.2 | 1.6 | 23.9 |
| Jaylon Tyson (CLE) | 98% | 23.7<br><sub>29,25,31,28,24</sub> | 8.7<br><sub>6,4,10,4,3</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>6,4,6,5,1</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>4,3,2,3,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.3<br><sub>2,0,2,0,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.6 | 0.2 | 1.1 | 14.8 |
| Sam Merrill (CLE) | 99% | 23.4<br><sub>24,20,29,23,26</sub> | 8.9<br><sub>5,3,20,14,5</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>1,1,5,3,0</sub> |  | 2.0<br><sub>0,2,3,2,5</sub> |  | 1.7<br><sub>1,1,6,2,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.1 | 0.6 | 13.3 |
| Tyrese Proctor (CLE) | 98% | 19.2<br><sub>16,17,19,21,20</sub> | 7.8<br><sub>2,10,2,2,8</sub> |  | 2.4<br><sub>3,0,1,1,2</sub> |  | 2.3<br><sub>1,1,3,2,1</sub> |  | 1.1<br><sub>0,1,0,0,1</sub> |  | 0.6 | 0.1 | 0.9 | 12.4 |
| Thomas Bryant (CLE) | 96% | 13.3<br><sub>16,12,16,16,16</sub> | 6.0<br><sub>5,2,4,7,6</sub> |  | 3.9<br><sub>8,4,7,6,3</sub> |  | 0.6<br><sub>1,0,0,0,0</sub> |  | 0.6<br><sub>1,0,0,1,1</sub> |  | 0.3 | 0.4 | 0.5 | 10.4 |
| Mario Hezonja (CLE) | 84% | 12.7<br><sub>10,11,15,-,11</sub> | 5.2<br><sub>0,3,7,-,7</sub> |  | 3.5<br><sub>3,2,4,-,2</sub> |  | 1.1<br><sub>0,1,2,-,0</sub> |  | 0.5<br><sub>0,1,1,-,0</sub> |  | 0.3 | 0.1 | 0.6 | 9.8 |
| Ernest Udeh Jr. (CLE) | 58% | 5.8<br><sub>-,-,-,-,1</sub> | 0.3<br><sub>-,-,-,-,0</sub> |  | 3.1<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 2.0 | 0.2 | 1.7 | 3.9 |
| Zack Austin (CLE) | 63% | 5.6<br><sub>-,-,-,3,4</sub> | 2.1<br><sub>-,-,-,3,0</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.6<br><sub>-,-,-,0,1</sub> |  | 0.2<br><sub>-,-,-,1,0</sub> |  | 0.1 | 0.1 | 0.2 | 2.9 |
| Davion Mitchell (MIA) | 99% | 37.6<br><sub>36,37,37,37,34</sub> | 15.8<br><sub>12,14,16,16,11</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>1,1,2,2,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 8.7<br><sub>9,9,9,12,8</sub> | 9.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>1,1,3,2,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.3 | 2.4 | 27.6 |
| Bam Adebayo (MIA) | 99% | 36.5<br><sub>37,38,36,35,34</sub> | 20.9<br><sub>25,19,8,23,20</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 9.7<br><sub>7,9,10,13,1</sub> | 9.5<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>0,3,5,9,1</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>1,2,0,2,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.6 | 0.7 | 1.7 | 34.6 |
| Giannis Antetokounmpo (MIA) | 100% | 34.9<br><sub>32,32,32,34,-</sub> | 31.4<br><sub>22,36,27,29,-</sub> | 27.5 · – | 12.0<br><sub>23,9,9,13,-</sub> | 12.5 | 5.6<br><sub>3,4,5,3,-</sub> | 4.5 | 0.6<br><sub>0,0,2,1,-</sub> |  | 1.1 | 1.0 | 3.3 | 48.9 |
| Pelle Larsson (MIA) | 93% | 29.2<br><sub>30,30,29,17,29</sub> | 11.8<br><sub>11,12,13,0,14</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>1,4,1,1,6</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>3,5,3,2,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.1<br><sub>1,2,1,0,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.2 | 1.8 | 18.5 |
| Andrew Wiggins (MIA) | 99% | 25.7<br><sub>24,22,23,18,21</sub> | 10.8<br><sub>7,9,5,8,10</sub> |  | 3.3<br><sub>4,2,4,1,5</sub> |  | 1.8<br><sub>2,2,1,0,2</sub> |  | 1.4<br><sub>1,1,1,1,2</sub> |  | 0.8 | 0.8 | 1.0 | 15.9 |
| Ryan Conwell (MIA) | 98% | 23.9<br><sub>25,18,23,27,20</sub> | 9.0<br><sub>8,6,4,13,8</sub> |  | 2.6<br><sub>2,2,5,2,3</sub> |  | 1.6<br><sub>1,3,2,3,1</sub> |  | 1.4<br><sub>2,2,0,3,2</sub> |  | 0.8 | 0.2 | 0.9 | 13.2 |
| Bobby Portis (MIA) | 99% | 17.5<br><sub>15,18,17,14,17</sub> | 7.8<br><sub>9,8,2,8,11</sub> |  | 4.7<br><sub>2,9,5,8,6</sub> |  | 1.0<br><sub>0,0,1,1,0</sub> |  | 1.0<br><sub>1,2,0,2,1</sub> |  | 0.5 | 0.2 | 0.6 | 13.5 |
| Nikola Jovic (MIA) | 64% | 14.5<br><sub>-,-,5,13,27</sub> | 5.4<br><sub>-,-,1,0,12</sub> |  | 2.6<br><sub>-,-,2,1,5</sub> |  | 1.8<br><sub>-,-,0,3,9</sub> |  | 0.6<br><sub>-,-,0,0,2</sub> |  | 0.5 | 0.3 | 0.7 | 9.8 |
| Tim Hardaway Jr. (MIA) | 38% | 12.8<br><sub>9,4,-,-,-</sub> | 5.3<br><sub>3,0,-,-,-</sub> |  | 1.4<br><sub>0,0,-,-,-</sub> |  | 0.6<br><sub>1,0,-,-,-</sub> |  | 0.7<br><sub>1,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 7.2 |
| Simone Fontecchio (MIA) | 52% | 12.7<br><sub>-,-,-,-,17</sub> | 5.8<br><sub>-,-,-,-,10</sub> |  | 2.2<br><sub>-,-,-,-,3</sub> |  | 0.9<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> |  | 0.4 | 0.1 | 0.4 | 8.9 |
| Myron Gardner (MIA) | 91% | 12.4<br><sub>11,10,10,15,15</sub> | 4.4<br><sub>5,3,2,10,6</sub> |  | 2.7<br><sub>1,1,2,0,4</sub> |  | 0.9<br><sub>0,0,0,0,0</sub> |  | 0.5<br><sub>1,1,0,2,0</sub> |  | 0.4 | 0.3 | 0.5 | 8.0 |
| Dru Smith (MIA) | 38% | 9.1<br><sub>-,-,-,-,3</sub> | 2.8<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.2 | 0.5 | 5.5 |
| Keshad Johnson (MIA) | 52% | 7.0<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.3 | 4.8 |
| Nick Richards (MIA) | 47% | 6.4<br><sub>-,-,-,-,4</sub> | 2.4<br><sub>-,-,-,-,2</sub> |  | 2.2<br><sub>-,-,-,-,2</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.1 | 0.2 | 0.4 | 4.8 |

</details>


### TOR @ MIL
Out: Myles Turner (MIL), Trayce Jackson-Davis (TOR), Kawhi Leonard (TOR), Malachi Smith (TOR)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 115.6–110.0 | TOR 65% | 1.53 / 2.89 | MIL +5.5 | 225.5 | MIL +6.5 covers 52%; o227.5 45% |
| Expected (weighted by chance each plays) | 116.1–110.5 | TOR 66% | 1.52 / 2.91 | MIL +5.5 | 226.5 | MIL +6.5 covers 52%; o227.5 47% |
| if RJ Barrett plays | 116.6–111.1 | TOR 65% | 1.53 / 2.89 | MIL +5.5 | 227.5 | MIL +6.5 covers 52%; o227.5 50% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett (TOR) | Questionable | 55% | 28.8 | 18.9 | 5.4 | 3.9 | 1.7 | 0.8 | 0.4 | 1.9 | 28.3 | full tables below |

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Scottie Barnes | 84% | 36.1<br><sub>36,38,38,-,39</sub> | 29.0<br><sub>34,41,39,-,54</sub> | 27.5 · –<br><sub>o 48% · u 52%</sub> | 7.3<br><sub>1,10,4,-,7</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 7.3<br><sub>5,4,9,-,7</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 1.2<br><sub>2,2,2,-,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.7 | 1.4 | 3.2 | 43.5 |
| Immanuel Quickley | 96% | 33.0<br><sub>38,33,33,-,32</sub> | 19.3<br><sub>24,18,15,-,8</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>10,1,3,-,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 7.8<br><sub>14,14,9,-,10</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 3.0<br><sub>4,3,3,-,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.1 | 1.7 | 31.0 |
| Ja'Kobe Walter | 99% | 30.9<br><sub>24,36,34,20,30</sub> | 12.3<br><sub>3,15,12,8,5</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>3,4,2,2,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>3,2,1,0,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>0,3,1,1,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.4 | 0.3 | 0.9 | 18.5 |
| Jakob Poeltl | 98% | 29.5<br><sub>35,27,28,30,34</sub> | 13.1<br><sub>17,6,11,16,18</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 9.2<br><sub>9,7,8,10,10</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>2,3,2,5,2</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.2 | 1.1 | 1.7 | 25.2 |
| Allen Graves | 99% | 25.9<br><sub>33,23,29,37,20</sub> | 9.2<br><sub>9,7,12,25,0</sub> |  | 5.1<br><sub>9,3,7,8,4</sub> |  | 1.3<br><sub>1,1,0,3,0</sub> |  | 1.2<br><sub>3,1,2,3,0</sub> |  | 1.2 | 0.4 | 0.8 | 15.7 |
| Jamal Shead | 99% | 25.2<br><sub>18,20,19,37,26</sub> | 9.8<br><sub>4,4,10,23,3</sub> |  | 2.2<br><sub>2,3,0,1,3</sub> |  | 6.8<br><sub>7,6,3,9,8</sub> |  | 1.2<br><sub>0,0,2,2,0</sub> |  | 1.1 | 0.3 | 1.7 | 18.8 |
| Jamison Battle | 99% | 24.7<br><sub>23,21,24,31,25</sub> | 11.2<br><sub>9,2,6,10,14</sub> |  | 3.9<br><sub>3,4,4,7,5</sub> |  | 0.9<br><sub>0,1,0,0,2</sub> |  | 2.1<br><sub>1,0,1,2,3</sub> |  | 0.6 | 0.1 | 0.7 | 15.9 |
| Collin Murray-Boyles | 91% | 24.0<br><sub>25,27,25,-,14</sub> | 11.2<br><sub>19,18,6,-,6</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 5.6<br><sub>7,5,5,-,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>1,0,1,-,2</sub> |  | 0.4<br><sub>1,0,0,-,1</sub> |  | 1.3 | 1.1 | 1.6 | 18.9 |
| Alijah Martin | 88% | 14.8<br><sub>7,5,-,32,19</sub> | 5.5<br><sub>5,0,-,12,9</sub> |  | 2.0<br><sub>0,0,-,3,1</sub> |  | 1.1<br><sub>0,0,-,3,1</sub> |  | 0.5<br><sub>1,0,-,0,0</sub> |  | 0.7 | 0.2 | 0.8 | 8.6 |
| Kyle Anderson | 43% | 9.5<br><sub>-,-,-,10,-</sub> | 2.9<br><sub>-,-,-,2,-</sub> |  | 1.8<br><sub>-,-,-,3,-</sub> |  | 1.9<br><sub>-,-,-,3,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.3 | 0.5 | 6.7 |
| Nate Bittle | 52% | 7.8<br><sub>-,-,-,9,-</sub> | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.4 | 1.0 | 0.7 |

</details>

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro | 99% | 30.2<br><sub>35,-,32,35,30</sub> | 19.4<br><sub>20,-,19,19,20</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>3,-,3,5,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 4.2<br><sub>4,-,6,7,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>2,-,2,3,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.3 | 2.6 | 27.6 |
| Ryan Rollins | 99% | 25.2<br><sub>30,38,34,33,29</sub> | 12.2<br><sub>12,28,21,13,12</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>4,4,7,0,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.1<br><sub>6,6,8,6,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>2,7,5,3,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.2 | 0.3 | 2.4 | 20.1 |
| Jaime Jaquez Jr. | 99% | 24.5<br><sub>35,-,-,21,25</sub> | 12.4<br><sub>16,-,-,4,19</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>11,-,-,3,8</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 3.0<br><sub>3,-,-,3,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.1<br><sub>1,-,-,0,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.7 | 0.2 | 1.8 | 19.7 |
| Kyle Kuzma | 99% | 24.2<br><sub>30,-,26,30,16</sub> | 12.0<br><sub>11,-,18,23,4</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>3,-,9,8,0</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>3,-,2,4,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>3,-,2,3,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.6 | 0.4 | 1.6 | 18.1 |
| Kel'el Ware | 98% | 21.9<br><sub>20,31,29,30,32</sub> | 10.9<br><sub>7,30,20,18,8</sub> | 13.5 · –<br><sub>o 44% · u 56%</sub> | 7.6<br><sub>7,13,11,13,9</sub> | 10.5<br><sub>o 40% · u 60%</sub> | 1.3<br><sub>2,1,5,2,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.8<br><sub>1,2,2,0,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.8 | 1.2 | 1.2 | 19.8 |
| Brayden Burries | 99% | 20.0<br><sub>28,37,15,19,22</sub> | 10.1<br><sub>23,20,7,10,7</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>6,7,5,9,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>1,5,3,1,5</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.8<br><sub>2,1,0,1,1</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 0.7 | 0.2 | 1.4 | 16.7 |
| Ousmane Dieng | 72% | 14.9<br><sub>-,28,31,23,26</sub> | 5.8<br><sub>-,13,17,7,9</sub> | 7.5 · –<br><sub>o 44% · u 56%</sub> | 2.4<br><sub>-,9,7,3,6</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>-,9,7,4,6</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.6<br><sub>-,3,3,1,1</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 0.4 | 0.2 | 1.0 | 10.2 |
| Cormac Ryan | 48% | 14.3<br><sub>-,-,-,-,-</sub> | 7.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 1.0 | 10.3 |
| AJ Green | 88% | 13.0<br><sub>5,24,23,20,17</sub> | 5.2<br><sub>0,5,17,12,13</sub> |  | 1.3<br><sub>1,2,3,4,2</sub> |  | 0.8<br><sub>0,3,2,2,1</sub> |  | 0.9<br><sub>0,1,5,4,4</sub> |  | 0.2 | 0.1 | 0.5 | 7.3 |
| Pete Nance | 98% | 13.0<br><sub>9,28,19,18,13</sub> | 3.9<br><sub>0,9,7,8,5</sub> |  | 2.1<br><sub>0,4,5,5,2</sub> |  | 0.9<br><sub>0,3,3,2,0</sub> |  | 0.4<br><sub>0,1,1,2,1</sub> |  | 0.2 | 0.2 | 0.5 | 6.9 |
| Nate Ament | 98% | 12.6<br><sub>13,20,16,10,16</sub> | 4.2<br><sub>0,2,0,0,2</sub> |  | 2.1<br><sub>4,7,2,1,0</sub> |  | 0.5<br><sub>1,1,1,0,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.7 | 6.8 |
| Jericho Sims | 48% | 9.0<br><sub>-,-,-,-,7</sub> | 2.2<br><sub>-,-,-,-,1</sub> |  | 2.3<br><sub>-,-,-,-,1</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.5 | 5.1 |
| Kasparas Jakucionis | 91% | 8.8<br><sub>-,-,-,-,4</sub> | 4.4<br><sub>-,-,-,-,9</sub> |  | 1.2<br><sub>-,-,-,-,1</sub> |  | 1.5<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.3 | 0.1 | 0.8 | 7.2 |
| Kam Jones | 43% | 8.0<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 4.7 |
| Gary Trent Jr. | 43% | 7.7<br><sub>-,20,-,-,-</sub> | 3.6<br><sub>-,4,-,-,-</sub> |  | 0.6<br><sub>-,2,-,-,-</sub> |  | 0.3<br><sub>-,1,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.0 | 0.3 | 4.5 |
| Caris LeVert | 63% | 7.3<br><sub>6,-,16,-,4</sub> | 2.7<br><sub>2,-,6,-,0</sub> |  | 0.9<br><sub>1,-,1,-,0</sub> |  | 0.7<br><sub>0,-,1,-,0</sub> |  | 0.1<br><sub>0,-,0,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 4.4 |
| Bogoljub Markovic | 36% | 5.5<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.4 | 3.6 |

</details>

<details><summary>if RJ Barrett plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro (MIL) | 99% | 30.2<br><sub>35,-,32,35,30</sub> | 19.4<br><sub>20,-,19,19,20</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>3,-,3,5,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 4.2<br><sub>4,-,6,7,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>2,-,2,3,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.3 | 2.6 | 27.6 |
| Ryan Rollins (MIL) | 99% | 25.2<br><sub>30,38,34,33,29</sub> | 12.4<br><sub>12,28,21,13,12</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>4,4,7,0,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.1<br><sub>6,6,8,6,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>2,7,5,3,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.2 | 0.3 | 2.4 | 20.2 |
| Jaime Jaquez Jr. (MIL) | 99% | 24.5<br><sub>35,-,-,21,25</sub> | 12.5<br><sub>16,-,-,4,19</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>11,-,-,3,8</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.9<br><sub>3,-,-,3,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.1<br><sub>1,-,-,0,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.7 | 0.2 | 1.8 | 19.7 |
| Kyle Kuzma (MIL) | 99% | 24.2<br><sub>30,-,26,30,16</sub> | 12.1<br><sub>11,-,18,23,4</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>3,-,9,8,0</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>3,-,2,4,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>3,-,2,3,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.6 | 0.4 | 1.6 | 18.1 |
| Kel'el Ware (MIL) | 98% | 21.7<br><sub>20,31,29,30,32</sub> | 10.9<br><sub>7,30,20,18,8</sub> | 13.5 · –<br><sub>o 44% · u 56%</sub> | 7.5<br><sub>7,13,11,13,9</sub> | 10.5<br><sub>o 40% · u 60%</sub> | 1.2<br><sub>2,1,5,2,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.8<br><sub>1,2,2,0,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.8 | 1.2 | 1.2 | 19.7 |
| Brayden Burries (MIL) | 99% | 19.9<br><sub>28,37,15,19,22</sub> | 10.0<br><sub>23,20,7,10,7</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>6,7,5,9,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>1,5,3,1,5</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.8<br><sub>2,1,0,1,1</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 0.7 | 0.2 | 1.4 | 16.7 |
| Ousmane Dieng (MIL) | 72% | 15.0<br><sub>-,28,31,23,26</sub> | 5.9<br><sub>-,13,17,7,9</sub> | 7.5 · –<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>-,9,7,3,6</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>-,9,7,4,6</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.7<br><sub>-,3,3,1,1</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 0.4 | 0.2 | 1.0 | 10.3 |
| Cormac Ryan (MIL) | 48% | 14.2<br><sub>-,-,-,-,-</sub> | 7.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 1.1 | 10.3 |
| AJ Green (MIL) | 88% | 12.9<br><sub>5,24,23,20,17</sub> | 5.2<br><sub>0,5,17,12,13</sub> |  | 1.3<br><sub>1,2,3,4,2</sub> |  | 0.8<br><sub>0,3,2,2,1</sub> |  | 0.9<br><sub>0,1,5,4,4</sub> |  | 0.2 | 0.1 | 0.5 | 7.3 |
| Pete Nance (MIL) | 98% | 12.9<br><sub>9,28,19,18,13</sub> | 3.9<br><sub>0,9,7,8,5</sub> |  | 2.1<br><sub>0,4,5,5,2</sub> |  | 0.9<br><sub>0,3,3,2,0</sub> |  | 0.4<br><sub>0,1,1,2,1</sub> |  | 0.2 | 0.2 | 0.5 | 7.0 |
| Nate Ament (MIL) | 98% | 12.6<br><sub>13,20,16,10,16</sub> | 4.2<br><sub>0,2,0,0,2</sub> |  | 2.1<br><sub>4,7,2,1,0</sub> |  | 0.5<br><sub>1,1,1,0,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.7 | 6.9 |
| Jericho Sims (MIL) | 48% | 9.2<br><sub>-,-,-,-,7</sub> | 2.3<br><sub>-,-,-,-,1</sub> |  | 2.3<br><sub>-,-,-,-,1</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.6 | 5.2 |
| Kasparas Jakucionis (MIL) | 91% | 8.8<br><sub>-,-,-,-,4</sub> | 4.4<br><sub>-,-,-,-,9</sub> |  | 1.2<br><sub>-,-,-,-,1</sub> |  | 1.5<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.3 | 0.1 | 0.8 | 7.2 |
| Kam Jones (MIL) | 43% | 7.9<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 4.6 |
| Gary Trent Jr. (MIL) | 43% | 7.7<br><sub>-,20,-,-,-</sub> | 3.6<br><sub>-,4,-,-,-</sub> |  | 0.6<br><sub>-,2,-,-,-</sub> |  | 0.3<br><sub>-,1,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.0 | 0.3 | 4.5 |
| Caris LeVert (MIL) | 63% | 7.3<br><sub>6,-,16,-,4</sub> | 2.7<br><sub>2,-,6,-,0</sub> |  | 0.9<br><sub>1,-,1,-,0</sub> |  | 0.7<br><sub>0,-,1,-,0</sub> |  | 0.1<br><sub>0,-,0,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 4.4 |
| Bogoljub Markovic (MIL) | 36% | 5.6<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 3.7 |
| Scottie Barnes (TOR) | 84% | 32.9<br><sub>36,38,38,-,39</sub> | 24.6<br><sub>34,41,39,-,54</sub> | 27.5 · –<br><sub>o 48% · u 52%</sub> | 6.9<br><sub>1,10,4,-,7</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 6.8<br><sub>5,4,9,-,7</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>2,2,2,-,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.5 | 1.1 | 2.7 | 38.3 |
| Immanuel Quickley (TOR) | 96% | 29.6<br><sub>38,33,33,-,32</sub> | 16.0<br><sub>24,18,15,-,8</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>10,1,3,-,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 7.0<br><sub>14,14,9,-,10</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>4,3,3,-,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.1 | 1.4 | 26.6 |
| RJ Barrett (TOR) | 100% | 28.8<br><sub>-,-,-,-,-</sub> | 18.9<br><sub>-,-,-,-,-</sub> | 16.5 · – | 5.4<br><sub>-,-,-,-,-</sub> | 4.5 | 3.9<br><sub>-,-,-,-,-</sub> | 2.5 | 1.7<br><sub>-,-,-,-,-</sub> | 1.5 | 0.8 | 0.4 | 1.9 | 28.3 |
| Ja'Kobe Walter (TOR) | 99% | 27.6<br><sub>24,36,34,20,30</sub> | 10.7<br><sub>3,15,12,8,5</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 3.3<br><sub>3,4,2,2,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>3,2,1,0,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>0,3,1,1,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.2 | 0.8 | 16.1 |
| Jakob Poeltl (TOR) | 98% | 26.2<br><sub>35,27,28,30,34</sub> | 11.4<br><sub>17,6,11,16,18</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 8.0<br><sub>9,7,8,10,10</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>2,3,2,5,2</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.0 | 1.4 | 21.9 |
| Jamal Shead (TOR) | 99% | 22.3<br><sub>18,20,19,37,26</sub> | 8.0<br><sub>4,4,10,23,3</sub> |  | 1.9<br><sub>2,3,0,1,3</sub> |  | 6.1<br><sub>7,6,3,9,8</sub> |  | 1.0<br><sub>0,0,2,2,0</sub> |  | 0.9 | 0.2 | 1.4 | 16.0 |
| Collin Murray-Boyles (TOR) | 91% | 20.8<br><sub>25,27,25,-,14</sub> | 9.8<br><sub>19,18,6,-,6</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>7,5,5,-,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.7<br><sub>1,0,1,-,2</sub> |  | 0.3<br><sub>1,0,0,-,1</sub> |  | 1.2 | 0.9 | 1.3 | 16.4 |
| Allen Graves (TOR) | 99% | 20.7<br><sub>33,23,29,37,20</sub> | 7.5<br><sub>9,7,12,25,0</sub> |  | 4.2<br><sub>9,3,7,8,4</sub> |  | 1.0<br><sub>1,1,0,3,0</sub> |  | 0.9<br><sub>3,1,2,3,0</sub> |  | 1.0 | 0.4 | 0.7 | 12.7 |
| Jamison Battle (TOR) | 99% | 19.7<br><sub>23,21,24,31,25</sub> | 9.1<br><sub>9,2,6,10,14</sub> |  | 3.0<br><sub>3,4,4,7,5</sub> |  | 0.7<br><sub>0,1,0,0,2</sub> |  | 1.6<br><sub>1,0,1,2,3</sub> |  | 0.4 | 0.1 | 0.5 | 12.8 |
| Alijah Martin (TOR) | 88% | 12.9<br><sub>7,5,-,32,19</sub> | 5.2<br><sub>5,0,-,12,9</sub> |  | 1.8<br><sub>0,0,-,3,1</sub> |  | 0.9<br><sub>0,0,-,3,1</sub> |  | 0.5<br><sub>1,0,-,0,0</sub> |  | 0.6 | 0.2 | 0.8 | 7.9 |
| Kyle Anderson (TOR) | 43% | 7.0<br><sub>-,-,-,10,-</sub> | 2.4<br><sub>-,-,-,2,-</sub> |  | 1.3<br><sub>-,-,-,3,-</sub> |  | 1.4<br><sub>-,-,-,3,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.2 | 0.3 | 5.1 |
| Nate Bittle (TOR) | 52% | 6.4<br><sub>-,-,-,9,-</sub> | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.7 | 0.5 |

</details>


### OKC @ PHX
Out: Mark Williams (PHX), Chet Holmgren (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Jaylin Williams (OKC)

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 35.8<br><sub>37,35,36,36,38</sub> | 32.6<br><sub>32,31,31,33,23</sub> | 31.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>3,1,6,7,5</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 6.8<br><sub>5,8,6,8,13</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>1,4,2,2,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.4 | 0.8 | 2.6 | 43.9 |
| Ajay Mitchell | 99% | 31.8<br><sub>31,33,35,31,36</sub> | 17.7<br><sub>25,24,16,13,17</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>3,4,6,2,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>3,6,7,4,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.3<br><sub>2,2,1,1,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.4 | 0.3 | 1.8 | 25.9 |
| Jared McCain | 99% | 29.0<br><sub>28,31,25,27,33</sub> | 15.5<br><sub>9,9,20,12,21</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>1,4,3,0,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.7<br><sub>1,1,1,1,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>1,1,2,2,4</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.2 | 1.3 | 20.4 |
| Isaiah Hartenstein | 99% | 28.1<br><sub>31,32,33,26,30</sub> | 9.2<br><sub>8,2,6,2,8</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 11.0<br><sub>16,12,13,11,13</sub> | 10.5<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>6,4,1,3,0</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 0.7 | 1.9 | 23.9 |
| Alex Caruso | 88% | 23.2<br><sub>26,24,25,27,30</sub> | 9.4<br><sub>11,13,16,19,9</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>2,3,3,4,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>2,4,0,4,5</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.4<br><sub>3,3,3,2,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.5 | 1.2 | 15.2 |
| Aday Mara | 58% | 23.0<br><sub>-,-,-,21,26</sub> | 10.4<br><sub>-,-,-,12,14</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 7.7<br><sub>-,-,-,8,14</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>-,-,-,2,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.6 | 1.4 | 1.7 | 20.0 |
| Kenrich Williams | 99% | 22.5<br><sub>25,22,21,23,27</sub> | 8.7<br><sub>13,8,9,10,9</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>5,4,6,1,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>1,1,0,1,1</sub> |  | 1.3<br><sub>3,2,1,3,3</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.2 | 0.8 | 14.6 |
| Bennett Stirtz | 99% | 16.8<br><sub>24,17,27,20,10</sub> | 6.2<br><sub>6,6,9,6,12</sub> |  | 1.8<br><sub>1,1,2,2,1</sub> |  | 1.2<br><sub>2,0,3,1,0</sub> |  | 1.0<br><sub>1,2,3,0,4</sub> |  | 0.6 | 0.1 | 0.6 | 9.2 |
| Micah Peavy | 97% | 13.9<br><sub>25,24,15,17,10</sub> | 3.6<br><sub>2,6,0,0,0</sub> |  | 2.9<br><sub>7,9,1,5,2</sub> |  | 0.6<br><sub>0,1,1,1,1</sub> |  | 0.3<br><sub>0,2,0,0,0</sub> |  | 0.5 | 0.2 | 0.4 | 7.0 |
| Nique Clifford | 67% | 11.4<br><sub>12,16,17,11,-</sub> | 3.7<br><sub>0,9,2,2,-</sub> |  | 1.9<br><sub>2,2,6,5,-</sub> |  | 0.8<br><sub>0,1,0,1,-</sub> |  | 0.2<br><sub>0,1,0,0,-</sub> |  | 0.4 | 0.1 | 0.5 | 6.4 |
| Josh Dix | 58% | 11.4<br><sub>-,5,-,-,-</sub> | 3.3<br><sub>-,3,-,-,-</sub> |  | 1.3<br><sub>-,1,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,1,-,-,-</sub> |  | 0.4 | 0.1 | 0.2 | 5.4 |
| Brooks Barnhizer | 52% | 6.7<br><sub>-,-,6,1,-</sub> | 2.0<br><sub>-,-,0,2,-</sub> |  | 1.6<br><sub>-,-,2,0,-</sub> |  | 0.5<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.0 |
| Nikola Topic | 64% | 6.7<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.0 | 0.6 | 4.7 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 35.4<br><sub>38,35,36,35,35</sub> | 23.9<br><sub>31,23,13,31,31</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>5,4,2,5,0</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 5.9<br><sub>5,2,6,4,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>5,2,2,3,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.8 | 0.3 | 3.2 | 33.3 |
| Dillon Brooks | 99% | 30.0<br><sub>28,28,31,27,36</sub> | 17.6<br><sub>12,13,25,20,32</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 3.9<br><sub>3,2,4,3,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>3,1,0,2,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.3<br><sub>0,2,3,2,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.2 | 1.7 | 23.6 |
| Miles Bridges | 99% | 28.0<br><sub>30,31,32,28,27</sub> | 13.7<br><sub>13,14,18,13,13</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 6.5<br><sub>5,7,6,4,8</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>0,1,4,4,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>1,2,2,1,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.5 | 1.2 | 23.1 |
| Dejounte Murray | 98% | 27.7<br><sub>-,-,-,-,-</sub> | 12.7<br><sub>-,-,-,-,-</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 4.8<br><sub>-,-,-,-,-</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.3<br><sub>-,-,-,-,-</sub> |  | 1.3 | 0.3 | 2.4 | 22.2 |
| Collin Gillespie | 99% | 25.0<br><sub>30,28,18,29,32</sub> | 10.7<br><sub>14,10,5,17,12</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>9,6,1,8,6</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>3,5,0,4,8</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>2,2,1,3,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.2 | 1.4 | 18.0 |
| Oso Ighodaro | 99% | 21.7<br><sub>33,27,26,20,19</sub> | 6.2<br><sub>5,10,6,4,4</sub> | 4.5 · –<br><sub>o 55% · u 45%</sub> | 5.2<br><sub>5,6,7,2,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>7,5,1,3,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.7 | 1.2 | 14.0 |
| Jordan Goodwin | 99% | 18.7<br><sub>25,22,17,27,16</sub> | 7.1<br><sub>8,13,0,5,0</sub> |  | 4.1<br><sub>4,4,2,7,4</sub> |  | 2.1<br><sub>5,3,1,7,1</sub> |  | 1.1<br><sub>2,3,0,1,0</sub> |  | 1.0 | 0.2 | 0.8 | 13.2 |
| Khaman Maluach | 99% | 18.0<br><sub>15,21,13,26,25</sub> | 6.9<br><sub>6,7,5,11,10</sub> | 8.5 · –<br><sub>o 44% · u 56%</sub> | 5.8<br><sub>4,7,9,11,7</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 0.7<br><sub>0,0,0,0,3</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.8 | 1.1 | 13.4 |
| Luke Kennard | 99% | 15.7<br><sub>11,14,24,23,14</sub> | 6.1<br><sub>6,0,9,5,0</sub> |  | 1.8<br><sub>2,0,5,2,1</sub> |  | 1.3<br><sub>1,1,1,1,0</sub> |  | 0.9<br><sub>2,0,1,1,0</sub> |  | 0.4 | 0.1 | 0.6 | 9.2 |
| Ryan Dunn | 99% | 13.0<br><sub>12,11,13,12,19</sub> | 3.9<br><sub>9,0,0,10,2</sub> |  | 3.3<br><sub>5,2,2,7,2</sub> |  | 1.0<br><sub>2,2,2,0,1</sub> |  | 0.4<br><sub>2,0,0,2,0</sub> |  | 0.4 | 0.3 | 0.5 | 8.2 |
| Jamaree Bouyea | 52% | 7.1<br><sub>-,-,-,3,12</sub> | 3.0<br><sub>-,-,-,0,0</sub> |  | 1.0<br><sub>-,-,-,0,1</sub> |  | 1.1<br><sub>-,-,-,0,1</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 5.1 |
| Pat Spencer | 52% | 6.4<br><sub>-,-,-,2,-</sub> | 2.4<br><sub>-,-,-,0,-</sub> |  | 0.9<br><sub>-,-,-,0,-</sub> |  | 1.1<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.4 |
| Rasheer Fleming | 52% | 6.2<br><sub>-,-,-,2,2</sub> | 2.7<br><sub>-,-,-,0,2</sub> |  | 1.2<br><sub>-,-,-,1,0</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.1 |
| Drew Timme | 3% | 6.1 | 2.4 |  | 1.1 |  | 0.6 |  | 0.2 |  | 0.1 | 0.1 | 0.4 | 4.1 |
| Koa Peat | 58% | 6.0<br><sub>-,-,-,2,2</sub> | 3.3<br><sub>-,-,-,0,2</sub> |  | 1.4<br><sub>-,-,-,1,0</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.1 | 0.2 | 0.3 | 5.0 |
| Duop Reath | 52% | 5.8<br><sub>-,-,-,2,2</sub> | 2.5<br><sub>-,-,-,0,2</sub> |  | 1.4<br><sub>-,-,-,1,3</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.2 |

</details>


### DEN @ GSW
Out: Jimmy Butler III (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW), Bryce Hopkins (DEN), Spencer Jones (DEN), Cam Whitmore (DEN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 113.8–113.8 | DEN 50% | 1.99 / 2.01 | GSW +0.5 | 227.5 | GSW +1.5 covers 53%; o232.5 39% |
| Expected (weighted by chance each plays) | 113.8–114.1 | DEN 49% | 2.03 / 1.97 | GSW +0.5 | 227.5 | GSW +1.5 covers 54%; o232.5 40% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Gary Payton II (GSW) | Questionable | 55% | 9.3 | 4.2 | 1.7 | 0.7 | 0.2 | 0.5 | 0.1 | 0.4 | 6.7 | small |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic | 99% | 37.2<br><sub>36,39,36,39,35</sub> | 24.7<br><sub>17,24,28,18,30</sub> | 24.5 · –<br><sub>o 49% · u 51%</sub> | 12.3<br><sub>9,8,18,13,13</sub> | 11.5<br><sub>o 54% · u 46%</sub> | 10.0<br><sub>15,4,5,11,10</sub> | 9.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>2,1,2,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.5 | 0.8 | 3.6 | 47.1 |
| Jamal Murray | 99% | 36.4<br><sub>35,34,-,36,31</sub> | 23.6<br><sub>36,18,-,39,15</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>5,3,-,3,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 5.8<br><sub>1,4,-,3,6</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>3,0,-,7,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.6 | 2.5 | 33.8 |
| Christian Braun | 99% | 33.2<br><sub>32,31,-,34,34</sub> | 12.2<br><sub>20,11,-,7,7</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>8,5,-,5,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>3,4,-,2,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>2,1,-,0,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.4 | 0.4 | 1.0 | 19.6 |
| Aaron Gordon | 99% | 29.7<br><sub>28,31,-,21,31</sub> | 12.2<br><sub>8,13,-,3,9</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>6,5,-,2,7</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>4,0,-,2,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.2<br><sub>0,1,-,1,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.6 | 0.5 | 1.3 | 20.1 |
| Cameron Johnson | 99% | 29.5<br><sub>28,27,36,31,18</sub> | 12.5<br><sub>14,10,18,11,3</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>2,3,3,3,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>3,3,1,3,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>2,2,1,3,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.0 | 0.3 | 1.2 | 18.7 |
| DeMar DeRozan | 98% | 21.5<br><sub>22,21,-,10,30</sub> | 10.4<br><sub>10,6,-,6,19</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>2,2,-,0,5</sub> |  | 2.4<br><sub>0,2,-,0,2</sub> |  | 0.3<br><sub>0,0,-,0,0</sub> |  | 0.7 | 0.2 | 1.1 | 15.0 |
| Trevon Brazile | 99% | 16.1<br><sub>4,8,28,16,17</sub> | 4.5<br><sub>0,2,7,5,5</sub> |  | 3.7<br><sub>0,4,11,2,2</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.4<br><sub>0,0,1,1,1</sub> |  | 0.4 | 0.4 | 0.5 | 8.7 |
| Julian Strawther | 83% | 15.5<br><sub>15,17,28,17,14</sub> | 7.0<br><sub>5,12,16,4,7</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>3,1,1,4,6</sub> |  | 1.2<br><sub>2,2,4,1,2</sub> |  | 0.9<br><sub>1,1,4,0,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.5 | 0.1 | 0.7 | 10.3 |
| Marvin Bagley III | 99% | 14.6<br><sub>12,9,27,8,13</sub> | 6.8<br><sub>6,7,5,2,9</sub> |  | 4.4<br><sub>5,3,7,2,4</sub> |  | 0.7<br><sub>1,1,1,1,0</sub> |  | 0.3<br><sub>0,1,0,0,1</sub> |  | 0.4 | 0.5 | 0.8 | 11.8 |
| Ryan Nembhard | 72% | 13.7<br><sub>10,11,35,15,17</sub> | 4.9<br><sub>2,2,9,4,11</sub> |  | 1.4<br><sub>0,1,3,1,1</sub> |  | 2.5<br><sub>3,2,8,2,3</sub> |  | 0.3<br><sub>0,0,0,0,1</sub> |  | 0.5 | 0.1 | 0.9 | 8.7 |
| Tyus Jones | 52% | 7.7<br><sub>-,-,11,-,-</sub> | 1.9<br><sub>-,-,2,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 1.3<br><sub>-,-,3,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.9 |
| Alpha Diallo | 52% | 7.1<br><sub>-,-,9,9,-</sub> | 2.5<br><sub>-,-,2,2,-</sub> |  | 1.2<br><sub>-,-,0,2,-</sub> |  | 0.5<br><sub>-,-,0,1,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.2 |
| Zeke Nnaji | 48% | 6.6<br><sub>-,-,3,4,-</sub> | 2.3<br><sub>-,-,0,2,-</sub> |  | 1.4<br><sub>-,-,0,1,-</sub> |  | 0.4<br><sub>-,-,1,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.3 | 0.3 | 4.1 |

</details>

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 98% | 32.9<br><sub>32,35,34,36,37</sub> | 16.2<br><sub>13,16,24,21,12</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>2,4,2,3,9</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 3.7<br><sub>6,4,2,5,1</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>3,3,5,3,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.3 | 1.4 | 24.9 |
| Yaxel Lendeborg | 99% | 31.6<br><sub>31,30,38,34,26</sub> | 17.5<br><sub>15,18,26,22,8</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 7.3<br><sub>8,7,8,8,9</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>2,2,6,3,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>0,1,3,4,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.7 | 2.8 | 28.4 |
| Stephen Curry | 98% | 27.0<br><sub>-,-,-,-,31</sub> | 22.5<br><sub>-,-,-,-,47</sub> | 25.5 · –<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>-,-,-,-,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 4.2<br><sub>-,-,-,-,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>-,-,-,-,9</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.3 | 2.0 | 30.0 |
| Draymond Green | 98% | 24.7<br><sub>26,27,26,24,26</sub> | 5.6<br><sub>6,3,6,7,5</sub> | 4.5 · –<br><sub>o 54% · u 46%</sub> | 4.7<br><sub>4,5,5,0,10</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 5.5<br><sub>11,2,2,1,9</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 0.7<br><sub>2,0,2,1,0</sub> |  | 0.9 | 0.6 | 1.9 | 15.8 |
| De'Anthony Melton | 99% | 22.5<br><sub>27,27,30,24,22</sub> | 9.7<br><sub>24,17,3,13,6</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>4,7,6,1,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>7,3,9,3,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>8,5,1,1,0</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.3 | 0.4 | 1.4 | 16.3 |
| Gui Santos | 98% | 18.0<br><sub>24,8,17,25,22</sub> | 8.0<br><sub>22,5,4,9,13</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>3,2,0,5,8</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.8<br><sub>1,0,2,3,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8<br><sub>2,1,0,1,2</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.7 | 0.2 | 1.1 | 13.4 |
| Georges Niang | 99% | 16.5<br><sub>19,14,20,14,25</sub> | 7.0<br><sub>11,0,9,5,2</sub> |  | 2.4<br><sub>3,0,4,0,4</sub> |  | 1.0<br><sub>2,0,2,0,0</sub> |  | 1.1<br><sub>3,0,3,1,0</sub> |  | 0.4 | 0.1 | 0.6 | 10.4 |
| Charles Bassey | 98% | 16.5<br><sub>22,23,23,22,18</sub> | 8.1<br><sub>10,12,17,7,14</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 6.5<br><sub>7,5,12,6,11</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 0.9<br><sub>1,2,0,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 1.1 | 15.6 |
| Brandon Williams | 93% | 14.8<br><sub>13,13,14,18,15</sub> | 8.9<br><sub>14,6,9,15,13</sub> |  | 2.0<br><sub>2,2,3,4,1</sub> |  | 2.5<br><sub>3,2,5,2,1</sub> |  | 0.5<br><sub>0,1,1,1,0</sub> |  | 0.6 | 0.3 | 1.2 | 13.5 |
| Will Richard | 99% | 12.3<br><sub>17,22,9,12,9</sub> | 3.7<br><sub>3,2,3,0,0</sub> |  | 1.5<br><sub>2,2,2,4,0</sub> |  | 0.8<br><sub>1,2,1,2,3</sub> |  | 0.4<br><sub>1,0,1,0,0</sub> |  | 0.6 | 0.1 | 0.4 | 6.1 |
| Al Horford | 99% | 12.0<br><sub>13,20,16,16,7</sub> | 4.0<br><sub>2,6,2,5,0</sub> |  | 2.7<br><sub>2,9,7,5,3</sub> |  | 1.3<br><sub>2,4,1,3,0</sub> |  | 0.5<br><sub>0,2,0,1,0</sub> |  | 0.3 | 0.6 | 0.3 | 8.1 |
| LJ Cryer | 52% | 7.0<br><sub>-,2,-,-,-</sub> | 3.5<br><sub>-,2,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.0 | 0.3 | 4.8 |
| Graham Ike | 80% | 6.4<br><sub>-,-,-,-,2</sub> | 2.8<br><sub>-,-,-,-,0</sub> |  | 1.6<br><sub>-,-,-,-,1</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.3 | 0.4 | 5.1 |
| Malevy Leons | 48% | 5.5<br><sub>-,2,-,-,-</sub> | 1.9<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.3 |

</details>


### UTA @ LAL
Out: Luka Doncic (LAL), Josh Green (UTA), Jaren Jackson Jr. (UTA), Svi Mykhailiuk (UTA)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Collin Sexton AST under 2.5 | UTA @ LAL | draftkings | 2.18 | 2.17 | 1.76 | 56.7% | 42.9% | 46.0% | +0.2% | +23.7% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.2–117.3 | UTA 28% | 3.52 / 1.40 | LAL -8.5 | 226.5 | LAL -6.5 covers 54%; o222.5 58% |
| Expected (weighted by chance each plays) | 109.1–117.3 | UTA 29% | 3.50 / 1.40 | LAL -8.5 | 226.5 | LAL -6.5 covers 55%; o222.5 58% |
| if Lauri Markkanen plays | 109.2–117.3 | UTA 28% | 3.52 / 1.40 | LAL -8.5 | 226.5 | LAL -6.5 covers 54%; o222.5 58% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Adou Thiero (LAL) | Questionable | 55% | 7.9 | 2.3 | 1.9 | 0.6 | 0.0 | 0.4 | 0.3 | 0.5 | 4.8 | small |
| Lauri Markkanen (UTA) | Questionable | 55% | 27.9 | 16.1 | 5.6 | 1.6 | 2.2 | 0.9 | 0.4 | 1.6 | 23.3 | full tables below |

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 36.8<br><sub>38,39,40,40,36</sub> | 20.9<br><sub>25,32,18,19,22</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>4,3,4,3,5</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>4,5,5,3,7</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>5,7,2,1,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.2 | 3.7 | 31.3 |
| Darryn Peterson | 99% | 34.0<br><sub>34,33,40,37,30</sub> | 17.4<br><sub>20,19,19,22,21</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>5,3,5,2,1</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.4<br><sub>3,2,4,3,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>1,2,2,1,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.9 | 2.6 | 26.1 |
| Ace Bailey | 99% | 33.6<br><sub>24,34,34,38,32</sub> | 15.8<br><sub>8,18,26,13,23</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 5.6<br><sub>3,6,6,8,5</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>1,3,0,4,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>1,4,3,1,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.8 | 2.2 | 23.7 |
| Brice Sensabaugh | 99% | 28.3<br><sub>20,26,34,28,34</sub> | 15.4<br><sub>12,12,18,12,19</sub> |  | 4.1<br><sub>4,1,4,0,4</sub> |  | 2.3<br><sub>3,3,6,3,0</sub> |  | 2.4<br><sub>2,2,4,2,3</sub> |  | 1.0 | 0.2 | 2.2 | 21.8 |
| Jaxson Hayes | 96% | 24.7<br><sub>22,20,28,25,26</sub> | 9.0<br><sub>12,1,6,16,18</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>5,6,10,10,9</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.4<br><sub>1,2,3,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.8 | 1.2 | 17.1 |
| Jusuf Nurkic | 91% | 22.1<br><sub>18,21,20,22,19</sub> | 8.9<br><sub>5,10,9,5,6</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 8.3<br><sub>6,13,7,4,8</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 4.6<br><sub>11,13,9,2,7</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 0.5<br><sub>1,2,1,0,0</sub> |  | 1.0 | 0.5 | 1.9 | 21.8 |
| Isaiah Collier | 52% | 17.4<br><sub>-,-,-,-,18</sub> | 7.4<br><sub>-,-,-,-,11</sub> |  | 2.4<br><sub>-,-,-,-,4</sub> |  | 4.5<br><sub>-,-,-,-,5</sub> |  | 0.4<br><sub>-,-,-,-,2</sub> |  | 0.8 | 0.2 | 1.6 | 14.3 |
| Cam Thomas | 91% | 17.2<br><sub>-,-,16,19,14</sub> | 8.7<br><sub>-,-,5,17,4</sub> |  | 1.6<br><sub>-,-,1,0,2</sub> |  | 2.2<br><sub>-,-,2,2,3</sub> |  | 0.9<br><sub>-,-,1,2,1</sub> |  | 0.5 | 0.1 | 1.4 | 12.5 |
| Josh Okogie | 98% | 16.4<br><sub>12,20,16,17,13</sub> | 4.5<br><sub>1,8,3,5,2</sub> |  | 2.4<br><sub>0,2,2,3,0</sub> |  | 0.9<br><sub>0,0,1,1,3</sub> |  | 0.4<br><sub>0,1,1,1,0</sub> |  | 0.9 | 0.2 | 0.7 | 7.8 |
| Kyle Filipowski | 88% | 15.1<br><sub>21,14,9,13,16</sub> | 7.0<br><sub>6,4,8,0,10</sub> |  | 4.9<br><sub>6,7,5,4,7</sub> |  | 1.5<br><sub>5,2,0,0,0</sub> |  | 0.6<br><sub>0,0,1,0,1</sub> |  | 0.6 | 0.3 | 1.1 | 13.4 |
| Mo Bamba | 67% | 14.9<br><sub>-,4,-,-,3</sub> | 4.8<br><sub>-,2,-,-,0</sub> |  | 5.0<br><sub>-,2,-,-,0</sub> |  | 0.6<br><sub>-,0,-,-,0</sub> |  | 0.3<br><sub>-,0,-,-,0</sub> |  | 0.4 | 0.8 | 0.7 | 10.5 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves | 99% | 37.4<br><sub>36,37,40,38,39</sub> | 28.9<br><sub>21,27,18,19,26</sub> | 30.5 · –<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>8,8,0,4,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 6.0<br><sub>1,6,4,4,6</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.8<br><sub>5,3,3,2,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.5 | 3.4 | 39.5 |
| Walker Kessler | 99% | 32.9<br><sub>35,35,32,32,33</sub> | 14.2<br><sub>10,11,10,11,6</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 12.9<br><sub>13,16,12,10,11</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>4,2,1,0,6</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.0 | 2.1 | 1.9 | 29.5 |
| Quentin Grimes | 99% | 29.7<br><sub>26,24,22,32,21</sub> | 14.9<br><sub>9,7,6,14,14</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>0,1,1,2,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>1,0,4,4,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>2,1,1,2,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.4 | 1.7 | 21.8 |
| Jake LaRavia | 99% | 26.7<br><sub>34,26,25,19,21</sub> | 8.3<br><sub>10,5,5,2,11</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>3,6,7,4,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>0,2,2,2,1</sub> |  | 0.9<br><sub>2,1,1,0,2</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 1.3 | 0.6 | 1.2 | 15.3 |
| Matisse Thybulle | 99% | 24.6<br><sub>21,23,22,11,25</sub> | 8.3<br><sub>0,3,14,2,3</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>2,2,4,1,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>2,0,0,0,2</sub> |  | 1.3<br><sub>0,1,2,0,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 2.3 | 0.8 | 1.1 | 12.5 |
| Ziaire Williams | 99% | 23.9<br><sub>16,20,17,25,26</sub> | 10.9<br><sub>0,5,7,20,17</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 3.0<br><sub>2,4,5,4,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>3,0,0,1,2</sub> |  | 1.6<br><sub>0,1,1,5,5</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.3 | 0.9 | 15.6 |
| Sandro Mamukelashvili | 99% | 20.8<br><sub>13,16,28,17,14</sub> | 10.4<br><sub>3,1,17,7,6</sub> |  | 4.9<br><sub>4,2,6,2,6</sub> |  | 1.7<br><sub>0,2,2,1,0</sub> |  | 1.2<br><sub>1,0,5,1,1</sub> |  | 0.8 | 0.5 | 0.8 | 17.0 |
| Collin Sexton | 99% | 18.8<br><sub>15,15,10,12,11</sub> | 12.7<br><sub>12,6,2,9,7</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>4,2,2,3,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.5<br><sub>0,1,0,2,0</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>1,0,0,0,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.2 | 1.6 | 17.2 |
| Jarred Vanderbilt | 96% | 12.3<br><sub>6,9,8,9,9</sub> | 2.9<br><sub>0,0,0,0,0</sub> |  | 3.6<br><sub>1,1,3,3,0</sub> |  | 1.0<br><sub>0,0,0,0,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.2 | 0.6 | 7.4 |
| Cameron Carr | 48% | 9.5<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 5.6 |
| Kevon Looney | 23% | 9.5<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 3.4<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.3 | 6.0 |
| Carson Cooper | 35% | 9.0<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 6.2 |
| Arthur Kaluma | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.1 |
| AK Okereke | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Jaden Hardy | 23% | 7.9<br><sub>-,-,-,-,-</sub> | 4.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.5 |
| Chris Manon | 52% | 6.6<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.2 | 3.7 |
| Bronny James | 38% | 6.2<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 2.6 |

</details>

<details><summary>if Lauri Markkanen plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves (LAL) | 99% | 37.4<br><sub>36,37,40,38,39</sub> | 28.9<br><sub>21,27,18,19,26</sub> | 30.5 · –<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>8,8,0,4,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 6.0<br><sub>1,6,4,4,6</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.8<br><sub>5,3,3,2,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.5 | 3.4 | 39.5 |
| Walker Kessler (LAL) | 99% | 32.9<br><sub>35,35,32,32,33</sub> | 14.2<br><sub>10,11,10,11,6</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 12.9<br><sub>13,16,12,10,11</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>4,2,1,0,6</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.0 | 2.1 | 1.9 | 29.5 |
| Quentin Grimes (LAL) | 99% | 29.7<br><sub>26,24,22,32,21</sub> | 14.9<br><sub>9,7,6,14,14</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>0,1,1,2,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>1,0,4,4,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>2,1,1,2,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.4 | 1.7 | 21.8 |
| Jake LaRavia (LAL) | 99% | 26.7<br><sub>34,26,25,19,21</sub> | 8.3<br><sub>10,5,5,2,11</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>3,6,7,4,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>0,2,2,2,1</sub> |  | 0.9<br><sub>2,1,1,0,2</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 1.3 | 0.6 | 1.2 | 15.3 |
| Matisse Thybulle (LAL) | 99% | 24.6<br><sub>21,23,22,11,25</sub> | 8.3<br><sub>0,3,14,2,3</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>2,2,4,1,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>2,0,0,0,2</sub> |  | 1.3<br><sub>0,1,2,0,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 2.3 | 0.8 | 1.1 | 12.5 |
| Ziaire Williams (LAL) | 99% | 23.9<br><sub>16,20,17,25,26</sub> | 10.9<br><sub>0,5,7,20,17</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 3.0<br><sub>2,4,5,4,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>3,0,0,1,2</sub> |  | 1.6<br><sub>0,1,1,5,5</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.3 | 0.9 | 15.6 |
| Sandro Mamukelashvili (LAL) | 99% | 20.8<br><sub>13,16,28,17,14</sub> | 10.4<br><sub>3,1,17,7,6</sub> |  | 4.9<br><sub>4,2,6,2,6</sub> |  | 1.7<br><sub>0,2,2,1,0</sub> |  | 1.2<br><sub>1,0,5,1,1</sub> |  | 0.8 | 0.5 | 0.8 | 17.0 |
| Collin Sexton (LAL) | 99% | 18.8<br><sub>15,15,10,12,11</sub> | 12.7<br><sub>12,6,2,9,7</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>4,2,2,3,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.5<br><sub>0,1,0,2,0</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>1,0,0,0,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.2 | 1.6 | 17.2 |
| Jarred Vanderbilt (LAL) | 96% | 12.3<br><sub>6,9,8,9,9</sub> | 2.9<br><sub>0,0,0,0,0</sub> |  | 3.6<br><sub>1,1,3,3,0</sub> |  | 1.0<br><sub>0,0,0,0,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.2 | 0.6 | 7.4 |
| Cameron Carr (LAL) | 48% | 9.5<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 5.6 |
| Kevon Looney (LAL) | 23% | 9.5<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 3.4<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.3 | 6.0 |
| Carson Cooper (LAL) | 35% | 9.0<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 6.2 |
| Arthur Kaluma (LAL) | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.1 |
| AK Okereke (LAL) | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Jaden Hardy (LAL) | 23% | 7.9<br><sub>-,-,-,-,-</sub> | 4.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.5 |
| Chris Manon (LAL) | 52% | 6.6<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.2 | 3.7 |
| Bronny James (LAL) | 38% | 6.2<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 2.6 |
| Keyonte George (UTA) | 99% | 36.8<br><sub>38,39,40,40,36</sub> | 19.4<br><sub>25,32,18,19,22</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>4,3,4,3,5</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>4,5,5,3,7</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>5,7,2,1,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.2 | 3.8 | 29.7 |
| Darryn Peterson (UTA) | 99% | 34.0<br><sub>34,33,40,37,30</sub> | 16.2<br><sub>20,19,19,22,21</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>5,3,5,2,1</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.5<br><sub>3,2,4,3,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>1,2,2,1,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.9 | 2.6 | 24.9 |
| Ace Bailey (UTA) | 99% | 33.6<br><sub>24,34,34,38,32</sub> | 14.6<br><sub>8,18,26,13,23</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 5.6<br><sub>3,6,6,8,5</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>1,3,0,4,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>1,4,3,1,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.8 | 2.2 | 22.5 |
| Brice Sensabaugh (UTA) | 99% | 28.3<br><sub>20,26,34,28,34</sub> | 14.2<br><sub>12,12,18,12,19</sub> |  | 4.1<br><sub>4,1,4,0,4</sub> |  | 2.3<br><sub>3,3,6,3,0</sub> |  | 2.3<br><sub>2,2,4,2,3</sub> |  | 1.0 | 0.2 | 2.2 | 20.6 |
| Lauri Markkanen (UTA) | 100% | 27.9<br><sub>-,-,-,-,-</sub> | 16.1<br><sub>-,-,-,-,-</sub> | 17.5 · – | 5.6<br><sub>-,-,-,-,-</sub> | 5.5 | 1.6<br><sub>-,-,-,-,-</sub> | 1.5 | 2.2<br><sub>-,-,-,-,-</sub> | 2.5 | 0.9 | 0.4 | 1.6 | 23.3 |
| Jaxson Hayes (UTA) | 96% | 24.7<br><sub>22,20,28,25,26</sub> | 8.4<br><sub>12,1,6,16,18</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>5,6,10,10,9</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.4<br><sub>1,2,3,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.8 | 1.2 | 16.6 |
| Jusuf Nurkic (UTA) | 91% | 22.1<br><sub>18,21,20,22,19</sub> | 8.3<br><sub>5,10,9,5,6</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 8.3<br><sub>6,13,7,4,8</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 4.6<br><sub>11,13,9,2,7</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 0.5<br><sub>1,2,1,0,0</sub> |  | 1.0 | 0.5 | 1.9 | 21.2 |
| Isaiah Collier (UTA) | 52% | 17.4<br><sub>-,-,-,-,18</sub> | 7.0<br><sub>-,-,-,-,11</sub> |  | 2.4<br><sub>-,-,-,-,4</sub> |  | 4.5<br><sub>-,-,-,-,5</sub> |  | 0.4<br><sub>-,-,-,-,2</sub> |  | 0.8 | 0.2 | 1.6 | 13.8 |
| Cam Thomas (UTA) | 91% | 17.2<br><sub>-,-,16,19,14</sub> | 8.1<br><sub>-,-,5,17,4</sub> |  | 1.6<br><sub>-,-,1,0,2</sub> |  | 2.2<br><sub>-,-,2,2,3</sub> |  | 0.9<br><sub>-,-,1,2,1</sub> |  | 0.5 | 0.1 | 1.4 | 11.9 |
| Josh Okogie (UTA) | 98% | 16.4<br><sub>12,20,16,17,13</sub> | 4.2<br><sub>1,8,3,5,2</sub> |  | 2.4<br><sub>0,2,2,3,0</sub> |  | 0.9<br><sub>0,0,1,1,3</sub> |  | 0.4<br><sub>0,1,1,1,0</sub> |  | 0.9 | 0.2 | 0.7 | 7.5 |
| Kyle Filipowski (UTA) | 88% | 15.2<br><sub>21,14,9,13,16</sub> | 6.6<br><sub>6,4,8,0,10</sub> |  | 4.9<br><sub>6,7,5,4,7</sub> |  | 1.5<br><sub>5,2,0,0,0</sub> |  | 0.6<br><sub>0,0,1,0,1</sub> |  | 0.6 | 0.3 | 1.1 | 13.1 |
| Mo Bamba (UTA) | 67% | 14.9<br><sub>-,4,-,-,3</sub> | 4.5<br><sub>-,2,-,-,0</sub> |  | 5.0<br><sub>-,2,-,-,0</sub> |  | 0.6<br><sub>-,0,-,-,0</sub> |  | 0.3<br><sub>-,0,-,-,0</sub> |  | 0.4 | 0.8 | 0.7 | 10.1 |

</details>


### MIN @ SAC
Out: Zach LaVine (SAC), Jonathan Mogbo (SAC), Ben Simmons (SAC), LaMelo Ball (MIN), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 116.9–108.2 | MIN 73% | 1.36 / 3.75 | SAC +8.5 | 224.5 | SAC +9.5 covers 52%; o215.5 70% |
| Expected (weighted by chance each plays) | 117.4–107.7 | MIN 76% | 1.32 / 4.16 | SAC +9.5 | 224.5 | SAC +9.5 covers 49%; o215.5 70% |
| if Terrence Shannon Jr. plays | 117.6–108.3 | MIN 75% | 1.33 / 3.99 | SAC +9.5 | 225.5 | SAC +9.5 covers 50%; o215.5 71% |
| if Joan Beringer plays | 116.7–107.7 | MIN 74% | 1.35 / 3.86 | SAC +9.5 | 224.5 | SAC +9.5 covers 51%; o215.5 68% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Terrence Shannon Jr. (MIN) | Questionable | 55% | 33.0 | 19.5 | 4.0 | 4.0 | 1.9 | 0.9 | 0.1 | 1.8 | 27.4 | full tables below |
| Joan Beringer (MIN) | Questionable | 55% | 23.6 | 8.9 | 8.3 | 1.0 | 0.0 | 0.8 | 2.0 | 0.9 | 18.3 | full tables below |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jonathan Kuminga | 96% | 36.1<br><sub>40,32,35,34,38</sub> | 21.0<br><sub>19,14,20,16,21</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 6.6<br><sub>6,5,7,9,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 3.7<br><sub>1,3,4,4,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>1,2,2,2,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.6 | 2.5 | 31.3 |
| Ayo Dosunmu | 99% | 36.0<br><sub>37,38,37,29,34</sub> | 24.3<br><sub>27,34,6,10,10</sub> | 18.5 · –<br><sub>o 54% · u 46%</sub> | 4.5<br><sub>4,6,4,2,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.3<br><sub>8,6,0,2,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>4,4,0,0,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.3 | 2.6 | 34.1 |
| Jaden McDaniels | 76% | 36.0<br><sub>29,29,30,37,-</sub> | 21.8<br><sub>13,6,17,11,-</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 6.5<br><sub>8,3,7,12,-</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 4.1<br><sub>2,2,2,7,-</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>1,0,3,1,-</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.5 | 0.8 | 2.5 | 32.4 |
| Rudy Gobert | 84% | 32.7<br><sub>35,26,29,-,32</sub> | 12.5<br><sub>13,15,13,-,9</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 11.6<br><sub>5,11,12,-,7</sub> | 10.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>6,2,3,-,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.8 | 1.2 | 1.4 | 26.3 |
| Trey Lyles | 99% | 31.5<br><sub>23,21,24,20,36</sub> | 12.0<br><sub>5,9,11,5,17</sub> |  | 6.9<br><sub>3,6,9,3,10</sub> |  | 2.2<br><sub>2,2,3,0,0</sub> |  | 1.9<br><sub>1,1,3,1,3</sub> |  | 0.9 | 0.4 | 0.9 | 21.1 |
| Bones Hyland | 99% | 30.8<br><sub>28,24,22,25,28</sub> | 23.0<br><sub>16,15,16,32,17</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>4,4,5,2,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 6.1<br><sub>4,4,8,3,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 3.7<br><sub>4,3,3,8,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.4 | 0.4 | 2.4 | 32.7 |
| Zyon Pullin | 80% | 19.3<br><sub>5,19,13,16,9</sub> | 7.7<br><sub>0,7,5,8,3</sub> |  | 2.5<br><sub>0,4,1,2,1</sub> |  | 2.6<br><sub>0,3,2,3,0</sub> |  | 0.5<br><sub>0,0,1,0,0</sub> |  | 0.7 | 0.1 | 0.9 | 12.8 |
| Cody Williams | 63% | 14.3<br><sub>-,-,4,9,10</sub> | 1.2<br><sub>-,-,0,0,2</sub> |  | 1.7<br><sub>-,-,0,2,0</sub> |  | 0.5<br><sub>-,-,0,0,1</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.5 | 0.4 | 0.5 | 3.5 |
| Isaiah Evans | 25% | 11.0<br><sub>-,-,-,-,-</sub> | 5.3<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.1 | 0.5 | 8.0 |
| Johni Broome | 23% | 9.1<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.3 | 6.0 |

</details>

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 36.8<br><sub>37,38,40,34,37</sub> | 25.4<br><sub>22,31,32,23,22</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>4,6,2,3,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 6.9<br><sub>9,5,7,4,5</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>3,2,2,4,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.4 | 3.5 | 35.9 |
| De'Andre Hunter | 96% | 34.2<br><sub>39,30,36,35,37</sub> | 14.6<br><sub>15,4,7,9,26</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>7,3,1,2,10</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>3,1,3,2,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.6<br><sub>3,0,0,1,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.3 | 1.9 | 21.9 |
| Keegan Murray | 99% | 32.4<br><sub>42,18,34,30,36</sub> | 12.4<br><sub>18,2,14,6,17</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>4,2,7,5,6</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>2,0,1,3,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>2,0,1,0,5</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.9 | 1.0 | 1.2 | 19.2 |
| Domantas Sabonis | 99% | 31.1<br><sub>37,31,16,33,30</sub> | 15.3<br><sub>27,14,6,21,8</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 12.4<br><sub>10,19,7,11,13</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>6,3,2,6,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.8 | 0.3 | 2.9 | 32.7 |
| Precious Achiuwa | 99% | 22.5<br><sub>17,20,35,7,30</sub> | 10.1<br><sub>11,18,14,2,9</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>4,4,8,2,5</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.3<br><sub>2,1,4,0,2</sub> |  | 0.3<br><sub>1,1,0,0,0</sub> |  | 0.9 | 0.8 | 1.1 | 17.1 |
| Maxime Raynaud | 97% | 17.2<br><sub>-,-,-,11,15</sub> | 8.3<br><sub>-,-,-,6,4</sub> |  | 4.9<br><sub>-,-,-,2,2</sub> |  | 1.1<br><sub>-,-,-,2,5</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.4 | 1.0 | 14.4 |
| Leaky Black | 96% | 16.3<br><sub>20,19,9,22,16</sub> | 3.6<br><sub>3,0,2,9,4</sub> |  | 2.8<br><sub>4,5,2,4,1</sub> |  | 1.1<br><sub>2,1,1,2,0</sub> |  | 0.3<br><sub>1,0,0,1,0</sub> |  | 1.0 | 0.4 | 0.5 | 7.4 |
| Malik Monk | 52% | 15.8<br><sub>13,27,-,-,-</sub> | 8.7<br><sub>5,15,-,-,-</sub> |  | 1.5<br><sub>0,3,-,-,-</sub> |  | 2.7<br><sub>4,1,-,-,-</sub> |  | 1.0<br><sub>0,3,-,-,-</sub> |  | 0.5 | 0.3 | 1.3 | 12.9 |
| Emanuel Sharp | 99% | 14.6<br><sub>25,28,12,29,9</sub> | 4.5<br><sub>9,9,6,17,0</sub> |  | 1.3<br><sub>2,2,0,4,1</sub> |  | 0.8<br><sub>3,2,0,1,0</sub> |  | 0.6<br><sub>3,2,2,3,0</sub> |  | 0.6 | 0.2 | 0.7 | 6.5 |
| Gabe Vincent | 88% | 13.8<br><sub>-,13,14,14,15</sub> | 5.6<br><sub>-,3,12,6,9</sub> |  | 1.1<br><sub>-,1,1,0,0</sub> |  | 1.2<br><sub>-,0,0,1,5</sub> |  | 0.7<br><sub>-,1,3,2,1</sub> |  | 0.6 | 0.1 | 0.7 | 8.0 |
| Daeqwon Plowden | 67% | 13.2<br><sub>-,-,14,19,13</sub> | 4.6<br><sub>-,-,2,2,3</sub> |  | 1.5<br><sub>-,-,1,3,1</sub> |  | 0.6<br><sub>-,-,1,1,0</sub> |  | 0.5<br><sub>-,-,0,0,1</sub> |  | 0.4 | 0.1 | 0.5 | 6.7 |
| Dylan Cardwell | 98% | 11.8<br><sub>9,16,30,6,3</sub> | 3.2<br><sub>0,2,10,0,0</sub> |  | 4.2<br><sub>3,4,10,1,1</sub> |  | 0.8<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.8 | 0.6 | 8.2 |
| Alex Karaban | 52% | 6.8<br><sub>2,-,-,-,-</sub> | 1.1<br><sub>0,-,-,-,-</sub> |  | 1.0<br><sub>1,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.5 |

</details>

<details><summary>if Terrence Shannon Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jonathan Kuminga (MIN) | 96% | 35.4<br><sub>40,32,35,34,38</sub> | 17.9<br><sub>19,14,20,16,21</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 6.6<br><sub>6,5,7,9,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 3.2<br><sub>1,3,4,4,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>1,2,2,2,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.6 | 2.1 | 27.7 |
| Jaden McDaniels (MIN) | 76% | 35.4<br><sub>29,29,30,37,-</sub> | 20.0<br><sub>13,6,17,11,-</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 6.6<br><sub>8,3,7,12,-</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>2,2,2,7,-</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>1,0,3,1,-</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.5 | 0.8 | 2.1 | 30.4 |
| Ayo Dosunmu (MIN) | 99% | 35.3<br><sub>37,38,37,29,34</sub> | 21.1<br><sub>27,34,6,10,10</sub> | 18.5 · –<br><sub>o 54% · u 46%</sub> | 4.4<br><sub>4,6,4,2,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.6<br><sub>8,6,0,2,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>4,4,0,0,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.3 | 2.2 | 30.1 |
| Terrence Shannon Jr. (MIN) | 100% | 33.0<br><sub>30,30,29,30,36</sub> | 19.5<br><sub>14,12,17,21,18</sub> | 16.5 · – | 4.0<br><sub>6,4,1,2,2</sub> | 3.5 | 4.0<br><sub>4,4,2,1,5</sub> | 3.5 | 1.9<br><sub>0,1,3,3,2</sub> | 1.5 | 0.9 | 0.1 | 1.8 | 27.4 |
| Rudy Gobert (MIN) | 84% | 32.1<br><sub>35,26,29,-,32</sub> | 11.1<br><sub>13,15,13,-,9</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 11.5<br><sub>5,11,12,-,7</sub> | 10.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>6,2,3,-,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.9 | 1.3 | 1.3 | 24.7 |
| Trey Lyles (MIN) | 99% | 29.6<br><sub>23,21,24,20,36</sub> | 10.3<br><sub>5,9,11,5,17</sub> |  | 6.6<br><sub>3,6,9,3,10</sub> |  | 1.9<br><sub>2,2,3,0,0</sub> |  | 1.6<br><sub>1,1,3,1,3</sub> |  | 0.8 | 0.4 | 0.8 | 18.8 |
| Bones Hyland (MIN) | 99% | 28.0<br><sub>28,24,22,25,28</sub> | 19.2<br><sub>16,15,16,32,17</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>4,4,5,2,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 5.3<br><sub>4,4,8,3,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>4,3,3,8,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.4 | 2.0 | 27.9 |
| Zyon Pullin (MIN) | 80% | 14.2<br><sub>5,19,13,16,9</sub> | 5.2<br><sub>0,7,5,8,3</sub> |  | 1.9<br><sub>0,4,1,2,1</sub> |  | 2.0<br><sub>0,3,2,3,0</sub> |  | 0.2<br><sub>0,0,1,0,0</sub> |  | 0.5 | 0.1 | 0.7 | 9.1 |
| Cody Williams (MIN) | 63% | 11.8<br><sub>-,-,4,9,10</sub> | 1.0<br><sub>-,-,0,0,2</sub> |  | 1.5<br><sub>-,-,0,2,0</sub> |  | 0.4<br><sub>-,-,0,0,1</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.3 | 0.5 | 3.0 |
| Isaiah Evans (MIN) | 25% | 7.3<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 5.5 |
| Johni Broome (MIN) | 23% | 6.7<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.7 |
| Darius Acuff Jr. (SAC) | 99% | 36.8<br><sub>37,38,40,34,37</sub> | 25.4<br><sub>22,31,32,23,22</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>4,6,2,3,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 7.0<br><sub>9,5,7,4,5</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>3,2,2,4,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.4 | 3.6 | 35.9 |
| De'Andre Hunter (SAC) | 96% | 34.2<br><sub>39,30,36,35,37</sub> | 14.5<br><sub>15,4,7,9,26</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>7,3,1,2,10</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>3,1,3,2,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.6<br><sub>3,0,0,1,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.3 | 1.9 | 21.8 |
| Keegan Murray (SAC) | 99% | 32.4<br><sub>42,18,34,30,36</sub> | 12.3<br><sub>18,2,14,6,17</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>4,2,7,5,6</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>2,0,1,3,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>2,0,1,0,5</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.9 | 1.0 | 1.2 | 19.1 |
| Domantas Sabonis (SAC) | 99% | 31.1<br><sub>37,31,16,33,30</sub> | 15.3<br><sub>27,14,6,21,8</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 12.3<br><sub>10,19,7,11,13</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>6,3,2,6,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.8 | 0.3 | 2.9 | 32.7 |
| Precious Achiuwa (SAC) | 99% | 22.5<br><sub>17,20,35,7,30</sub> | 10.1<br><sub>11,18,14,2,9</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>4,4,8,2,5</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.3<br><sub>2,1,4,0,2</sub> |  | 0.3<br><sub>1,1,0,0,0</sub> |  | 0.9 | 0.8 | 1.1 | 17.2 |
| Maxime Raynaud (SAC) | 97% | 17.2<br><sub>-,-,-,11,15</sub> | 8.5<br><sub>-,-,-,6,4</sub> |  | 5.0<br><sub>-,-,-,2,2</sub> |  | 1.1<br><sub>-,-,-,2,5</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.4 | 1.0 | 14.6 |
| Leaky Black (SAC) | 96% | 16.2<br><sub>20,19,9,22,16</sub> | 3.6<br><sub>3,0,2,9,4</sub> |  | 2.8<br><sub>4,5,2,4,1</sub> |  | 1.1<br><sub>2,1,1,2,0</sub> |  | 0.4<br><sub>1,0,0,1,0</sub> |  | 1.0 | 0.4 | 0.5 | 7.4 |
| Malik Monk (SAC) | 52% | 15.7<br><sub>13,27,-,-,-</sub> | 8.5<br><sub>5,15,-,-,-</sub> |  | 1.5<br><sub>0,3,-,-,-</sub> |  | 2.7<br><sub>4,1,-,-,-</sub> |  | 1.0<br><sub>0,3,-,-,-</sub> |  | 0.5 | 0.3 | 1.3 | 12.7 |
| Emanuel Sharp (SAC) | 99% | 14.7<br><sub>25,28,12,29,9</sub> | 4.5<br><sub>9,9,6,17,0</sub> |  | 1.2<br><sub>2,2,0,4,1</sub> |  | 0.8<br><sub>3,2,0,1,0</sub> |  | 0.6<br><sub>3,2,2,3,0</sub> |  | 0.7 | 0.2 | 0.7 | 6.5 |
| Gabe Vincent (SAC) | 88% | 13.8<br><sub>-,13,14,14,15</sub> | 5.8<br><sub>-,3,12,6,9</sub> |  | 1.1<br><sub>-,1,1,0,0</sub> |  | 1.2<br><sub>-,0,0,1,5</sub> |  | 0.8<br><sub>-,1,3,2,1</sub> |  | 0.6 | 0.1 | 0.7 | 8.1 |
| Daeqwon Plowden (SAC) | 67% | 13.2<br><sub>-,-,14,19,13</sub> | 4.6<br><sub>-,-,2,2,3</sub> |  | 1.5<br><sub>-,-,1,3,1</sub> |  | 0.6<br><sub>-,-,1,1,0</sub> |  | 0.5<br><sub>-,-,0,0,1</sub> |  | 0.4 | 0.1 | 0.5 | 6.7 |
| Dylan Cardwell (SAC) | 98% | 11.7<br><sub>9,16,30,6,3</sub> | 3.2<br><sub>0,2,10,0,0</sub> |  | 4.2<br><sub>3,4,10,1,1</sub> |  | 0.8<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.8 | 0.6 | 8.2 |
| Alex Karaban (SAC) | 52% | 6.8<br><sub>2,-,-,-,-</sub> | 1.1<br><sub>0,-,-,-,-</sub> |  | 1.1<br><sub>1,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.5 |

</details>

<details><summary>if Joan Beringer plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu (MIN) | 99% | 35.7<br><sub>37,38,37,29,34</sub> | 22.8<br><sub>27,34,6,10,10</sub> | 18.5 · –<br><sub>o 54% · u 46%</sub> | 4.3<br><sub>4,6,4,2,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.2<br><sub>8,6,0,2,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>4,4,0,0,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.3 | 2.6 | 32.3 |
| Jaden McDaniels (MIN) | 76% | 35.2<br><sub>29,29,30,37,-</sub> | 21.1<br><sub>13,6,17,11,-</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 6.4<br><sub>8,3,7,12,-</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>2,2,2,7,-</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>1,0,3,1,-</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.5 | 0.8 | 2.4 | 31.4 |
| Jonathan Kuminga (MIN) | 96% | 35.0<br><sub>40,32,35,34,38</sub> | 19.3<br><sub>19,14,20,16,21</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 6.2<br><sub>6,5,7,9,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 3.4<br><sub>1,3,4,4,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>1,2,2,2,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.6 | 2.3 | 28.8 |
| Rudy Gobert (MIN) | 84% | 32.5<br><sub>35,26,29,-,32</sub> | 12.0<br><sub>13,15,13,-,9</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 11.4<br><sub>5,11,12,-,7</sub> | 10.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>6,2,3,-,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.8 | 1.2 | 1.4 | 25.7 |
| Trey Lyles (MIN) | 99% | 29.5<br><sub>23,21,24,20,36</sub> | 10.7<br><sub>5,9,11,5,17</sub> |  | 6.4<br><sub>3,6,9,3,10</sub> |  | 1.9<br><sub>2,2,3,0,0</sub> |  | 1.6<br><sub>1,1,3,1,3</sub> |  | 0.8 | 0.4 | 0.9 | 19.0 |
| Bones Hyland (MIN) | 99% | 29.4<br><sub>28,24,22,25,28</sub> | 21.5<br><sub>16,15,16,32,17</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 3.4<br><sub>4,4,5,2,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 5.9<br><sub>4,4,8,3,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 3.5<br><sub>4,3,3,8,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.3 | 0.4 | 2.3 | 30.9 |
| Joan Beringer (MIN) | 100% | 23.6<br><sub>13,22,18,40,16</sub> | 8.9<br><sub>2,4,8,21,8</sub> |  | 8.3<br><sub>4,6,7,12,8</sub> |  | 1.0<br><sub>0,2,0,4,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.0 | 0.9 | 18.3 |
| Zyon Pullin (MIN) | 80% | 16.1<br><sub>5,19,13,16,9</sub> | 6.2<br><sub>0,7,5,8,3</sub> |  | 2.0<br><sub>0,4,1,2,1</sub> |  | 2.4<br><sub>0,3,2,3,0</sub> |  | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.6 | 0.1 | 0.8 | 10.6 |
| Cody Williams (MIN) | 63% | 11.9<br><sub>-,-,4,9,10</sub> | 1.0<br><sub>-,-,0,0,2</sub> |  | 1.5<br><sub>-,-,0,2,0</sub> |  | 0.4<br><sub>-,-,0,0,1</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.3 | 0.5 | 3.0 |
| Isaiah Evans (MIN) | 25% | 8.6<br><sub>-,-,-,-,-</sub> | 4.4<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 6.5 |
| Johni Broome (MIN) | 23% | 7.7<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.3 | 5.3 |
| Darius Acuff Jr. (SAC) | 99% | 36.8<br><sub>37,38,40,34,37</sub> | 25.3<br><sub>22,31,32,23,22</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>4,6,2,3,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 7.0<br><sub>9,5,7,4,5</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>3,2,2,4,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.4 | 3.6 | 35.8 |
| De'Andre Hunter (SAC) | 96% | 34.2<br><sub>39,30,36,35,37</sub> | 14.6<br><sub>15,4,7,9,26</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>7,3,1,2,10</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>3,1,3,2,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.6<br><sub>3,0,0,1,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.3 | 1.9 | 21.8 |
| Keegan Murray (SAC) | 99% | 32.3<br><sub>42,18,34,30,36</sub> | 12.2<br><sub>18,2,14,6,17</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>4,2,7,5,6</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>2,0,1,3,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.3<br><sub>2,0,1,0,5</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.9 | 1.0 | 1.2 | 19.0 |
| Domantas Sabonis (SAC) | 99% | 31.1<br><sub>37,31,16,33,30</sub> | 15.3<br><sub>27,14,6,21,8</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 12.4<br><sub>10,19,7,11,13</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>6,3,2,6,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.8 | 0.3 | 2.9 | 32.8 |
| Precious Achiuwa (SAC) | 99% | 22.5<br><sub>17,20,35,7,30</sub> | 10.0<br><sub>11,18,14,2,9</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>4,4,8,2,5</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.3<br><sub>2,1,4,0,2</sub> |  | 0.3<br><sub>1,1,0,0,0</sub> |  | 0.9 | 0.8 | 1.1 | 17.1 |
| Maxime Raynaud (SAC) | 97% | 17.2<br><sub>-,-,-,11,15</sub> | 8.4<br><sub>-,-,-,6,4</sub> |  | 4.9<br><sub>-,-,-,2,2</sub> |  | 1.1<br><sub>-,-,-,2,5</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.4 | 1.0 | 14.5 |
| Leaky Black (SAC) | 96% | 16.3<br><sub>20,19,9,22,16</sub> | 3.6<br><sub>3,0,2,9,4</sub> |  | 2.8<br><sub>4,5,2,4,1</sub> |  | 1.1<br><sub>2,1,1,2,0</sub> |  | 0.3<br><sub>1,0,0,1,0</sub> |  | 1.0 | 0.4 | 0.5 | 7.4 |
| Malik Monk (SAC) | 52% | 15.7<br><sub>13,27,-,-,-</sub> | 8.5<br><sub>5,15,-,-,-</sub> |  | 1.5<br><sub>0,3,-,-,-</sub> |  | 2.7<br><sub>4,1,-,-,-</sub> |  | 1.0<br><sub>0,3,-,-,-</sub> |  | 0.5 | 0.3 | 1.3 | 12.7 |
| Emanuel Sharp (SAC) | 99% | 14.7<br><sub>25,28,12,29,9</sub> | 4.5<br><sub>9,9,6,17,0</sub> |  | 1.3<br><sub>2,2,0,4,1</sub> |  | 0.8<br><sub>3,2,0,1,0</sub> |  | 0.6<br><sub>3,2,2,3,0</sub> |  | 0.7 | 0.2 | 0.7 | 6.5 |
| Gabe Vincent (SAC) | 88% | 13.8<br><sub>-,13,14,14,15</sub> | 5.7<br><sub>-,3,12,6,9</sub> |  | 1.1<br><sub>-,1,1,0,0</sub> |  | 1.2<br><sub>-,0,0,1,5</sub> |  | 0.7<br><sub>-,1,3,2,1</sub> |  | 0.6 | 0.1 | 0.7 | 8.0 |
| Daeqwon Plowden (SAC) | 67% | 13.1<br><sub>-,-,14,19,13</sub> | 4.6<br><sub>-,-,2,2,3</sub> |  | 1.5<br><sub>-,-,1,3,1</sub> |  | 0.6<br><sub>-,-,1,1,0</sub> |  | 0.5<br><sub>-,-,0,0,1</sub> |  | 0.4 | 0.1 | 0.5 | 6.7 |
| Dylan Cardwell (SAC) | 98% | 11.8<br><sub>9,16,30,6,3</sub> | 3.2<br><sub>0,2,10,0,0</sub> |  | 4.2<br><sub>3,4,10,1,1</sub> |  | 0.8<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.8 | 0.6 | 8.2 |
| Alex Karaban (SAC) | 52% | 6.9<br><sub>2,-,-,-,-</sub> | 1.1<br><sub>0,-,-,-,-</sub> |  | 1.1<br><sub>1,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.5 |

</details>


### HOU @ LAC
Out: Bradley Beal (LAC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Amen Thompson AST over 3.5 (4+) | HOU @ LAC | draftkings | 2.14 | 2.13 | 1.76 | 56.9% | 44.0% | 46.9% | +0.3% | +21.8% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 113.3–108.7 | HOU 63% | 1.59 / 2.69 | LAC +4.5 | 221.5 | LAC +9.5 covers 64%; o220.5 53% |
| Expected (weighted by chance each plays) | 113.2–108.8 | HOU 62% | 1.61 / 2.63 | LAC +4.5 | 221.5 | LAC +9.5 covers 64%; o220.5 53% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Yanic Konan Niederhauser (LAC) | Questionable | 55% | 7.8 | 2.4 | 1.8 | 0.4 | 0.0 | 0.2 | 0.4 | 0.4 | 4.5 | small |

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Alperen Sengun | 98% | 36.0<br><sub>32,31,36,39,37</sub> | 22.6<br><sub>23,21,27,19,35</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 9.6<br><sub>11,7,3,10,12</sub> | 8.5<br><sub>o 56% · u 44%</sub> | 7.3<br><sub>11,4,8,8,8</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 0.9<br><sub>3,0,1,0,1</sub> |  | 1.3 | 0.9 | 3.1 | 39.6 |
| Kevin Durant | 99% | 35.7<br><sub>33,25,32,39,30</sub> | 21.7<br><sub>20,16,15,23,15</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 5.7<br><sub>10,2,4,6,1</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 4.5<br><sub>2,4,0,9,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>1,1,2,3,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.7 | 3.1 | 31.9 |
| Amen Thompson | 96% | 35.5<br><sub>36,26,39,36,31</sub> | 16.8<br><sub>18,20,22,18,11</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 7.0<br><sub>10,5,6,2,7</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>4,5,2,1,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 0.4<br><sub>0,0,2,1,0</sub> |  | 1.5 | 0.7 | 2.1 | 27.9 |
| Jabari Smith Jr. | 99% | 33.8<br><sub>32,27,36,24,36</sub> | 15.0<br><sub>13,17,18,14,20</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 6.7<br><sub>4,6,11,4,6</sub> | 5.5<br><sub>o 58% · u 42%</sub> | 1.9<br><sub>1,0,2,0,3</sub> |  | 2.0<br><sub>2,4,2,2,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.7 | 0.7 | 1.3 | 23.6 |
| Fred VanVleet | 80% | 31.4<br><sub>34,23,32,-,24</sub> | 12.8<br><sub>13,13,9,-,9</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>3,3,1,-,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 5.4<br><sub>6,3,10,-,8</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>3,3,2,-,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.3 | 0.4 | 1.5 | 21.1 |
| Marcus Smart | 88% | 22.2<br><sub>18,21,25,28,25</sub> | 6.8<br><sub>4,6,2,11,2</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>3,3,1,2,4</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.6<br><sub>3,6,5,4,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.9<br><sub>0,2,0,0,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.1 | 0.3 | 1.6 | 11.7 |
| Tari Eason | 99% | 20.9<br><sub>15,23,14,26,19</sub> | 8.3<br><sub>7,15,2,13,8</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 5.2<br><sub>2,4,4,11,6</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>0,4,2,3,0</sub> |  | 0.9<br><sub>1,3,0,0,1</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 1.0 | 0.5 | 1.1 | 14.8 |
| Reed Sheppard | 98% | 19.0<br><sub>15,19,16,21,24</sub> | 8.5<br><sub>7,9,13,12,18</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>1,3,1,1,2</sub> |  | 2.3<br><sub>1,6,0,1,3</sub> |  | 1.5<br><sub>1,2,3,2,4</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.4 | 1.0 | 12.7 |
| Steven Adams | 64% | 12.4<br><sub>16,-,-,16,9</sub> | 3.4<br><sub>6,-,-,1,3</sub> |  | 4.5<br><sub>7,-,-,3,2</sub> |  | 0.8<br><sub>1,-,-,1,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.3 | 0.6 | 8.7 |
| Bogdan Bogdanovic | 64% | 9.2<br><sub>10,13,-,12,-</sub> | 3.4<br><sub>5,2,-,8,-</sub> |  | 1.1<br><sub>0,3,-,1,-</sub> |  | 0.8<br><sub>1,2,-,0,-</sub> |  | 0.4<br><sub>1,0,-,2,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.4 |
| Clint Capela | 43% | 8.9<br><sub>-,8,12,-,-</sub> | 2.5<br><sub>-,2,2,-,-</sub> |  | 3.2<br><sub>-,3,4,-,-</sub> |  | 0.7<br><sub>-,2,1,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.5 | 0.4 | 6.4 |
| Quadir Copeland | 2% | 8.5 | 3.6 |  | 1.6 |  | 0.7 |  | 0.3 |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Oscar Tshiebwe | 64% | 7.3<br><sub>-,7,-,-,-</sub> | 3.0<br><sub>-,0,-,-,-</sub> |  | 3.1<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.6 |
| Isaiah Crawford | 52% | 5.8<br><sub>-,5,-,-,2</sub> | 1.9<br><sub>-,2,-,-,0</sub> |  | 1.2<br><sub>-,2,-,-,0</sub> |  | 0.3<br><sub>-,0,-,-,0</sub> |  | 0.1<br><sub>-,0,-,-,0</sub> |  | 0.2 | 0.1 | 0.2 | 3.5 |
| Julian Phillips | 3% | 5.6 | 1.9 |  | 0.7 |  | 0.3 |  | 0.1 |  | 0.3 | 0.1 | 0.2 | 2.8 |
| Jae'Sean Tate | 52% | 5.5<br><sub>-,4,-,-,2</sub> | 1.8<br><sub>-,2,-,-,0</sub> |  | 1.3<br><sub>-,0,-,-,0</sub> |  | 0.4<br><sub>-,0,-,-,0</sub> |  | 0.0<br><sub>-,0,-,-,0</sub> |  | 0.2 | 0.1 | 0.2 | 3.5 |
| Bruce Thornton | 52% | 5.3<br><sub>-,6,-,-,2</sub> | 2.5<br><sub>-,6,-,-,0</sub> |  | 0.2<br><sub>-,0,-,-,0</sub> |  | 0.3<br><sub>-,0,-,-,0</sub> |  | 0.2<br><sub>-,2,-,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 3.0 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram | 98% | 32.5<br><sub>32,30,34,-,37</sub> | 19.1<br><sub>15,8,18,-,35</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>5,7,6,-,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 4.2<br><sub>3,4,9,-,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.5<br><sub>0,0,4,-,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.7 | 2.6 | 28.4 |
| Darius Garland | 99% | 30.0<br><sub>32,34,33,20,32</sub> | 17.9<br><sub>19,10,28,8,16</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>3,1,2,3,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 6.5<br><sub>9,8,7,8,7</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>3,1,5,1,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.2 | 2.9 | 26.7 |
| Rui Hachimura | 99% | 28.3<br><sub>38,33,32,-,24</sub> | 13.0<br><sub>14,19,17,-,7</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>7,7,2,-,2</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>4,2,1,-,0</sub> |  | 1.7<br><sub>4,3,3,-,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.3 | 1.0 | 19.0 |
| Derrick Jones Jr. | 99% | 26.3<br><sub>29,26,28,33,30</sub> | 9.9<br><sub>12,16,11,27,9</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>3,7,3,7,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.1<br><sub>0,2,0,0,1</sub> |  | 1.1<br><sub>1,1,0,4,0</sub> |  | 1.1 | 0.7 | 0.9 | 14.8 |
| Max Strus | 99% | 23.2<br><sub>23,25,30,28,24</sub> | 7.3<br><sub>9,12,3,3,10</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>6,3,5,5,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>3,4,4,3,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>3,4,1,1,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.7 | 0.1 | 1.0 | 13.5 |
| Brook Lopez | 99% | 23.2<br><sub>28,28,15,29,26</sub> | 11.6<br><sub>17,14,6,26,1</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 4.7<br><sub>6,6,4,11,7</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>1,3,2,2,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>2,1,2,4,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.6 | 0.9 | 1.0 | 18.0 |
| Kris Dunn | 99% | 21.6<br><sub>22,21,24,28,21</sub> | 5.7<br><sub>2,9,2,5,5</sub> |  | 3.1<br><sub>7,2,7,2,6</sub> |  | 3.0<br><sub>4,3,1,4,2</sub> |  | 0.5<br><sub>0,1,0,0,1</sub> |  | 1.4 | 0.3 | 1.0 | 11.8 |
| Keaton Wagler | 99% | 18.4<br><sub>14,19,15,29,17</sub> | 9.3<br><sub>5,4,9,29,9</sub> |  | 2.5<br><sub>4,2,2,3,1</sub> |  | 2.1<br><sub>0,4,1,4,1</sub> |  | 0.9<br><sub>0,0,1,4,0</sub> |  | 0.5 | 0.1 | 1.5 | 13.9 |
| Isaiah Jackson | 99% | 14.4<br><sub>10,17,17,14,22</sub> | 6.5<br><sub>9,11,10,11,10</sub> |  | 4.2<br><sub>5,4,6,5,4</sub> |  | 1.1<br><sub>1,2,0,2,1</sub> |  | 0.1<br><sub>0,1,0,0,0</sub> |  | 0.7 | 0.8 | 0.8 | 11.9 |
| Kobe Sanders | 88% | 11.9<br><sub>3,6,-,30,7</sub> | 4.4<br><sub>0,0,-,7,2</sub> |  | 1.3<br><sub>0,2,-,5,1</sub> |  | 1.0<br><sub>0,0,-,2,0</sub> |  | 0.5<br><sub>0,0,-,1,0</sub> |  | 0.5 | 0.1 | 0.6 | 6.7 |
| Gradey Dick | 52% | 9.0<br><sub>-,-,-,11,-</sub> | 3.6<br><sub>-,-,-,2,-</sub> |  | 1.4<br><sub>-,-,-,2,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.4 |
| Baba Miller | 58% | 8.1<br><sub>-,-,12,18,-</sub> | 3.6<br><sub>-,-,0,4,-</sub> |  | 1.3<br><sub>-,-,2,6,-</sub> |  | 0.9<br><sub>-,-,1,2,-</sub> |  | 0.2<br><sub>-,-,0,1,-</sub> |  | 0.3 | 0.2 | 0.5 | 5.8 |
| Nick Martinelli | 52% | 6.1<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.4 |
| Jalen Pickett | 35% | 5.9<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.7 |
| Blake Wesley | 52% | 5.6<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.5 |
| Cam Christie | 58% | 5.5<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.0 | 0.3 | 3.3 |

</details>


### DET @ PHI
Out: Jaylen Brown (PHI), Ariel Hukporti (PHI), Dean Wade (PHI), Cade Cunningham (DET), Jalen Duren (DET), Javonte Green (DET), Taurean Prince (DET), Paul Reed (DET)

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 35.7<br><sub>28,34,33,35,37</sub> | 17.6<br><sub>13,9,4,24,22</sub> | 14.5 · –<br><sub>o 54% · u 46%</sub> | 4.2<br><sub>2,4,4,3,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 5.7<br><sub>3,4,2,4,3</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>3,1,0,2,4</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.3 | 2.7 | 27.5 |
| Ausar Thompson | 99% | 32.7<br><sub>26,36,29,33,35</sub> | 13.0<br><sub>12,11,10,11,18</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 8.2<br><sub>6,7,3,4,13</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 6.3<br><sub>4,7,6,6,10</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.8 | 1.3 | 2.3 | 27.5 |
| Isaiah Joe | 98% | 31.5<br><sub>27,33,31,36,32</sub> | 17.5<br><sub>22,23,18,15,21</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>1,2,8,0,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>3,4,10,1,0</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>5,4,4,4,5</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.3 | 0.3 | 1.3 | 23.5 |
| Kevin Huerter | 99% | 31.3<br><sub>24,27,-,26,31</sub> | 13.3<br><sub>6,12,-,6,9</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>2,2,-,8,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>5,3,-,5,3</sub> | 2.5<br><sub>o 62% · u 38%</sub> | 1.6<br><sub>0,2,-,0,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.6 | 1.9 | 21.2 |
| Duncan Robinson | 99% | 30.9<br><sub>-,-,21,27,30</sub> | 14.7<br><sub>-,-,6,12,10</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>-,-,2,1,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>-,-,2,1,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.6<br><sub>-,-,2,1,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.3 | 1.2 | 19.8 |
| John Collins | 99% | 28.7<br><sub>25,24,30,23,28</sub> | 14.1<br><sub>12,5,33,8,14</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 5.8<br><sub>8,3,4,3,3</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>1,1,1,1,0</sub> |  | 1.5<br><sub>1,0,6,0,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.7 | 0.9 | 1.6 | 21.0 |
| Ronald Holland II | 98% | 19.1<br><sub>20,20,22,13,14</sub> | 7.8<br><sub>7,16,3,6,6</sub> |  | 4.1<br><sub>7,3,2,3,3</sub> |  | 1.6<br><sub>1,0,6,2,1</sub> |  | 0.6<br><sub>1,2,0,0,0</sub> |  | 0.7 | 0.5 | 1.1 | 13.5 |
| Elijah Harkless | 84% | 16.8<br><sub>27,12,16,14,13</sub> | 5.9<br><sub>14,0,3,6,0</sub> |  | 2.1<br><sub>4,2,3,1,1</sub> |  | 3.7<br><sub>8,5,6,2,2</sub> |  | 0.5<br><sub>2,0,1,1,0</sub> |  | 0.7 | 0.2 | 1.3 | 11.7 |
| Chaz Lanier | 63% | 12.9<br><sub>13,-,20,-,2</sub> | 4.6<br><sub>3,-,11,-,0</sub> |  | 1.0<br><sub>1,-,0,-,0</sub> |  | 0.7<br><sub>1,-,1,-,0</sub> |  | 0.7<br><sub>1,-,3,-,0</sub> |  | 0.3 | 0.1 | 0.2 | 6.3 |
| Tolu Smith | 58% | 10.9<br><sub>-,7,18,-,4</sub> | 4.2<br><sub>-,0,10,-,1</sub> |  | 3.8<br><sub>-,3,8,-,1</sub> |  | 0.6<br><sub>-,0,1,-,0</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.6 | 0.6 | 8.6 |
| Ebuka Okorie | 52% | 7.8<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.5 |
| Isaac Jones | 26% | 6.8<br><sub>-,-,-,-,-</sub> | 7.3<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.3 | 9.4 |

</details>

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 96% | 36.5<br><sub>29,26,38,33,40</sub> | 23.4<br><sub>14,17,29,26,15</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>1,2,2,11,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 5.5<br><sub>6,7,4,7,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.4<br><sub>0,2,2,1,0</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.4 | 0.5 | 2.5 | 32.6 |
| VJ Edgecombe | 98% | 35.2<br><sub>32,31,34,32,36</sub> | 14.5<br><sub>9,14,11,26,15</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 5.6<br><sub>5,4,6,3,6</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>7,7,6,4,6</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.7<br><sub>1,1,1,5,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.5 | 0.5 | 1.8 | 24.5 |
| LeBron James | 99% | 34.3<br><sub>27,-,38,-,36</sub> | 18.3<br><sub>21,-,20,-,28</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 7.0<br><sub>7,-,7,-,4</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 6.1<br><sub>6,-,7,-,4</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>3,-,2,-,5</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.6 | 2.8 | 31.5 |
| Joel Embiid | 99% | 33.5<br><sub>28,-,35,-,35</sub> | 23.8<br><sub>14,-,14,-,24</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 9.0<br><sub>11,-,11,-,7</sub> | 9.5<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>3,-,9,-,9</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.0<br><sub>1,-,0,-,2</sub> |  | 0.9 | 1.4 | 3.2 | 37.5 |
| Kentavious Caldwell-Pope | 99% | 24.3<br><sub>21,25,21,34,24</sub> | 5.9<br><sub>8,14,8,6,4</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>0,2,4,4,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.4<br><sub>1,4,0,0,0</sub> |  | 0.9<br><sub>2,2,1,2,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.9 | 0.3 | 0.8 | 9.6 |
| Anfernee Simons | 99% | 21.3<br><sub>25,18,20,23,20</sub> | 9.1<br><sub>19,9,0,13,0</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>2,1,1,0,0</sub> |  | 1.3<br><sub>3,0,1,1,2</sub> |  | 1.5<br><sub>5,3,0,3,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.5 | 0.1 | 0.9 | 12.1 |
| Dominick Barlow | 67% | 19.5<br><sub>18,-,30,-,25</sub> | 6.5<br><sub>12,-,16,-,8</sub> | 8.5 · –<br><sub>o 43% · u 57%</sub> | 4.7<br><sub>8,-,9,-,5</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 0.8<br><sub>1,-,1,-,0</sub> |  | 0.1<br><sub>0,-,0,-,0</sub> |  | 0.7 | 0.9 | 0.7 | 11.9 |
| Jabari Walker | 98% | 14.5<br><sub>23,23,10,24,12</sub> | 5.2<br><sub>4,6,5,6,4</sub> |  | 4.0<br><sub>4,5,3,7,4</sub> |  | 0.6<br><sub>1,0,0,1,0</sub> |  | 0.4<br><sub>1,0,0,0,0</sub> |  | 0.4 | 0.2 | 0.6 | 9.8 |
| Adem Bona | 92% | 13.4<br><sub>14,27,10,27,13</sub> | 3.3<br><sub>0,8,0,14,0</sub> |  | 3.9<br><sub>3,7,4,15,2</sub> |  | 0.5<br><sub>0,2,0,3,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.7 | 7.7 |
| Justin Edwards | 58% | 9.7<br><sub>7,12,-,30,-</sub> | 3.8<br><sub>3,3,-,14,-</sub> |  | 1.3<br><sub>1,2,-,4,-</sub> |  | 0.5<br><sub>0,0,-,0,-</sub> |  | 0.4<br><sub>1,0,-,3,-</sub> |  | 0.4 | 0.1 | 0.4 | 5.5 |
| Rayan Rupert | 52% | 7.6<br><sub>-,27,-,4,-</sub> | 2.6<br><sub>-,10,-,0,-</sub> |  | 1.6<br><sub>-,7,-,3,-</sub> |  | 0.5<br><sub>-,1,-,1,-</sub> |  | 0.2<br><sub>-,1,-,0,-</sub> |  | 0.4 | 0.1 | 0.5 | 4.7 |
| Labaron Philon Jr. | 66% | 7.5<br><sub>11,21,4,15,-</sub> | 2.9<br><sub>3,8,0,6,-</sub> |  | 0.8<br><sub>0,2,0,3,-</sub> |  | 0.9<br><sub>2,2,0,3,-</sub> |  | 0.2<br><sub>1,0,0,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.6 |
| Tacko Fall | 58% | 7.2<br><sub>4,14,-,14,-</sub> | 2.1<br><sub>4,2,-,8,-</sub> |  | 2.0<br><sub>1,2,-,4,-</sub> |  | 0.3<br><sub>0,0,-,1,-</sub> |  | 0.0<br><sub>0,0,-,0,-</sub> |  | 0.1 | 0.6 | 0.4 | 4.4 |
| Caleb Love | 52% | 6.0<br><sub>-,16,-,3,-</sub> | 2.8<br><sub>-,2,-,0,-</sub> |  | 0.7<br><sub>-,1,-,1,-</sub> |  | 0.4<br><sub>-,0,-,0,-</sub> |  | 0.2<br><sub>-,0,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |

</details>


### POR @ DAL
Out: Sergio de Larrea (DAL), Dereck Lively II (DAL), Jrue Holiday (POR), Vit Krejci (POR), Damian Lillard (POR), Shaedon Sharpe (POR)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ja Morant REB over 3.5 (4+) | POR @ DAL | draftkings | 2.31 | 2.30 | 1.88 | 53.3% | 40.6% | 43.5% | +0.4% | +23.2% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 115.0–113.5 | POR 54% | 1.84 / 2.19 | DAL +1.5 | 228.5 | DAL -1.5 covers 43%; o225.5 56% |
| Expected (weighted by chance each plays) | 114.7–114.3 | POR 51% | 1.97 / 2.03 | DAL +0.5 | 228.5 | DAL -1.5 covers 46%; o225.5 57% |
| if P.J. Washington plays | 114.5–114.7 | POR 49% | 2.03 / 1.97 | DAL +0.5 | 229.5 | DAL -1.5 covers 47%; o225.5 58% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Walter Clayton Jr. (DAL) | Questionable | 55% | 15.1 | 5.5 | 2.0 | 2.2 | 0.6 | 0.6 | 0.1 | 1.1 | 9.6 | small |
| P.J. Washington (DAL) | Questionable | 55% | 32.4 | 14.3 | 7.1 | 1.6 | 1.9 | 1.2 | 0.9 | 1.5 | 23.0 | full tables below |

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija | 91% | 35.2<br><sub>37,15,35,33,39</sub> | 26.0<br><sub>26,7,20,27,23</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 7.7<br><sub>7,7,15,8,9</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 6.8<br><sub>7,0,7,10,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>0,0,0,3,4</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.6 | 4.0 | 40.4 |
| Toumani Camara | 99% | 35.0<br><sub>31,33,38,34,37</sub> | 14.1<br><sub>20,6,26,18,5</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>8,5,4,8,6</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>2,1,0,1,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.1<br><sub>4,0,6,4,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.3 | 0.6 | 1.6 | 21.6 |
| Scoot Henderson | 99% | 33.1<br><sub>31,34,28,33,34</sub> | 18.3<br><sub>18,20,11,26,15</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>6,5,3,3,3</sub> | 2.5<br><sub>o 62% · u 38%</sub> | 4.0<br><sub>7,4,2,2,3</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 2.2<br><sub>2,2,0,4,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.1 | 0.3 | 2.7 | 26.0 |
| Ja Morant | 71% | 31.6<br><sub>-,28,29,26,33</sub> | 22.2<br><sub>-,24,12,14,26</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>-,3,4,1,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 7.4<br><sub>-,10,3,4,1</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>-,2,1,2,4</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.3 | 3.6 | 33.5 |
| Donovan Clingan | 99% | 31.3<br><sub>31,36,35,31,28</sub> | 13.4<br><sub>10,11,17,13,12</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 12.9<br><sub>12,13,13,14,6</sub> | 11.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>2,2,3,1,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0<br><sub>1,2,0,0,2</sub> |  | 0.7 | 2.3 | 1.6 | 29.0 |
| Sidy Cissoko | 99% | 28.5<br><sub>30,36,25,28,21</sub> | 9.0<br><sub>4,18,4,2,2</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>3,6,3,4,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,0,1,2,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2<br><sub>0,2,0,0,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.5 | 1.3 | 15.4 |
| Robert Williams III | 84% | 18.4<br><sub>16,-,-,-,17</sub> | 6.5<br><sub>12,-,-,-,0</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 7.1<br><sub>8,-,-,-,10</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.2<br><sub>0,-,-,-,1</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.6 | 1.3 | 0.8 | 14.7 |
| Jayson Kent | 67% | 13.2<br><sub>15,-,-,6,7</sub> | 4.9<br><sub>3,-,-,3,0</sub> |  | 1.8<br><sub>2,-,-,2,0</sub> |  | 0.6<br><sub>0,-,-,0,0</sub> |  | 0.7<br><sub>1,-,-,1,0</sub> |  | 0.5 | 0.1 | 0.5 | 7.2 |
| Chris Youngblood | 93% | 12.8<br><sub>-,-,-,8,8</sub> | 5.2<br><sub>-,-,-,0,5</sub> |  | 1.6<br><sub>-,-,-,2,0</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.7<br><sub>-,-,-,0,1</sub> |  | 0.3 | 0.2 | 0.5 | 7.6 |
| Micah Potter | 80% | 11.6<br><sub>13,17,12,16,10</sub> | 4.2<br><sub>11,6,0,3,0</sub> |  | 3.1<br><sub>4,5,4,5,2</sub> |  | 0.7<br><sub>0,2,0,3,1</sub> |  | 0.4<br><sub>2,2,0,0,0</sub> |  | 0.3 | 0.3 | 0.6 | 8.1 |
| Yang Hansen | 64% | 9.1<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.7 | 6.1 |
| Branden Carlson | 71% | 8.9<br><sub>1,8,9,-,2</sub> | 2.8<br><sub>0,0,4,-,0</sub> |  | 2.3<br><sub>0,2,2,-,1</sub> |  | 0.4<br><sub>0,1,0,-,0</sub> |  | 0.1<br><sub>0,0,0,-,0</sub> |  | 0.2 | 0.4 | 0.5 | 5.5 |
| John Tonje | 52% | 7.0<br><sub>1,-,-,-,2</sub> | 2.6<br><sub>0,-,-,-,0</sub> |  | 1.4<br><sub>0,-,-,-,0</sub> |  | 0.6<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.7 |

</details>

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg | 99% | 38.0<br><sub>31,42,31,40,41</sub> | 26.9<br><sub>24,34,17,28,38</sub> | 24.5 · –<br><sub>o 51% · u 49%</sub> | 7.4<br><sub>6,7,7,8,7</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 7.0<br><sub>12,8,5,10,8</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>1,1,2,1,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 2.1 | 1.2 | 3.1 | 41.4 |
| Kyrie Irving | 99% | 35.5<br><sub>34,-,29,37,30</sub> | 22.2<br><sub>11,-,15,15,16</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>5,-,2,5,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 4.8<br><sub>6,-,4,6,8</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.8<br><sub>1,-,1,0,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.4 | 0.5 | 2.1 | 31.3 |
| Daniel Gafford | 99% | 29.7<br><sub>27,21,18,33,33</sub> | 13.0<br><sub>13,8,2,5,32</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 8.4<br><sub>6,8,1,8,11</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>3,1,3,0,5</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.2<br><sub>0,0,0,0,3</sub> |  | 1.2 | 1.8 | 1.4 | 23.5 |
| Zaccharie Risacher | 98% | 27.0<br><sub>21,31,25,22,23</sub> | 9.1<br><sub>12,10,3,6,6</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>6,6,2,2,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>1,1,1,0,2</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.9<br><sub>1,1,1,0,0</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.1 | 0.8 | 1.1 | 15.6 |
| Naji Marshall | 98% | 22.6<br><sub>22,31,20,19,5</sub> | 10.4<br><sub>14,14,9,4,0</sub> |  | 3.1<br><sub>1,2,1,5,1</sub> |  | 2.5<br><sub>2,5,0,2,0</sub> |  | 0.8<br><sub>1,2,0,0,0</sub> |  | 1.3 | 0.1 | 1.4 | 16.0 |
| Santi Aldama | 98% | 22.0<br><sub>10,12,22,2,32</sub> | 8.8<br><sub>3,6,17,0,5</sub> |  | 5.2<br><sub>1,3,4,0,11</sub> |  | 1.6<br><sub>0,2,0,0,3</sub> |  | 1.0<br><sub>1,0,1,0,1</sub> |  | 0.7 | 0.5 | 1.0 | 15.6 |
| Caleb Martin | 98% | 21.9<br><sub>30,14,-,-,-</sub> | 6.0<br><sub>13,5,-,-,-</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>4,3,-,-,-</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>4,4,-,-,-</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.7<br><sub>3,1,-,-,-</sub> |  | 1.2 | 0.4 | 0.7 | 11.7 |
| Morez Johnson Jr. | 99% | 19.6<br><sub>19,26,23,15,14</sub> | 6.8<br><sub>9,4,8,10,4</sub> |  | 4.2<br><sub>10,4,4,3,2</sub> |  | 1.6<br><sub>1,4,2,1,1</sub> |  | 0.4<br><sub>1,0,0,0,0</sub> |  | 0.7 | 0.2 | 1.1 | 12.6 |
| Max Christie | 99% | 19.4<br><sub>4,20,22,16,17</sub> | 7.1<br><sub>2,16,17,7,3</sub> |  | 2.3<br><sub>1,3,4,0,2</sub> |  | 1.0<br><sub>0,2,1,0,0</sub> |  | 1.1<br><sub>0,2,5,1,1</sub> |  | 0.6 | 0.4 | 0.8 | 10.4 |
| Marcus Sasser | 52% | 12.4<br><sub>-,-,1,-,-</sub> | 4.4<br><sub>-,-,0,-,-</sub> |  | 1.1<br><sub>-,-,0,-,-</sub> |  | 1.3<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.1 | 0.6 | 6.8 |
| Moussa Cisse | 48% | 7.5<br><sub>2,-,5,-,-</sub> | 2.5<br><sub>0,-,0,-,-</sub> |  | 2.7<br><sub>0,-,0,-,-</sub> |  | 0.2<br><sub>0,-,0,-,-</sub> |  | 0.0<br><sub>0,-,0,-,-</sub> |  | 0.3 | 0.5 | 0.4 | 5.5 |
| Jett Howard | 38% | 7.5<br><sub>-,-,5,-,-</sub> | 3.2<br><sub>-,-,0,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.5 |
| Tobi Lawal | 52% | 7.4<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.4 |

</details>

<details><summary>if P.J. Washington plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 99% | 36.8<br><sub>31,42,31,40,41</sub> | 26.7<br><sub>24,34,17,28,38</sub> | 24.5 · –<br><sub>o 51% · u 49%</sub> | 7.3<br><sub>6,7,7,8,7</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 6.8<br><sub>12,8,5,10,8</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>1,1,2,1,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.9 | 1.1 | 3.0 | 40.8 |
| Kyrie Irving (DAL) | 99% | 34.2<br><sub>34,-,29,37,30</sub> | 21.4<br><sub>11,-,15,15,16</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>5,-,2,5,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 4.7<br><sub>6,-,4,6,8</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>1,-,1,0,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.3 | 0.5 | 2.0 | 30.1 |
| P.J. Washington (DAL) | 100% | 32.4<br><sub>25,25,21,44,39</sub> | 14.3<br><sub>14,7,11,19,18</sub> | 12.5 · – | 7.1<br><sub>6,6,7,8,8</sub> | 6.5 | 1.6<br><sub>0,1,2,0,2</sub> | 1.5 | 1.9<br><sub>1,1,1,4,4</sub> | 1.5 | 1.2 | 0.9 | 1.5 | 23.0 |
| Daniel Gafford (DAL) | 99% | 25.8<br><sub>27,21,18,33,33</sub> | 11.3<br><sub>13,8,2,5,32</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 7.4<br><sub>6,8,1,8,11</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>3,1,3,0,5</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.2<br><sub>0,0,0,0,3</sub> |  | 1.1 | 1.6 | 1.3 | 20.6 |
| Zaccharie Risacher (DAL) | 98% | 22.9<br><sub>21,31,25,22,23</sub> | 7.7<br><sub>12,10,3,6,6</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>6,6,2,2,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>1,1,1,0,2</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.7<br><sub>1,1,1,0,0</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.0 | 0.7 | 0.9 | 13.2 |
| Naji Marshall (DAL) | 98% | 18.3<br><sub>22,31,20,19,5</sub> | 8.5<br><sub>14,14,9,4,0</sub> |  | 2.5<br><sub>1,2,1,5,1</sub> |  | 2.1<br><sub>2,5,0,2,0</sub> |  | 0.6<br><sub>1,2,0,0,0</sub> |  | 1.0 | 0.1 | 1.1 | 13.2 |
| Caleb Martin (DAL) | 98% | 17.4<br><sub>30,14,-,-,-</sub> | 4.8<br><sub>13,5,-,-,-</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>4,3,-,-,-</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>4,4,-,-,-</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.5<br><sub>3,1,-,-,-</sub> |  | 1.0 | 0.3 | 0.6 | 9.4 |
| Max Christie (DAL) | 99% | 16.5<br><sub>4,20,22,16,17</sub> | 6.1<br><sub>2,16,17,7,3</sub> |  | 1.9<br><sub>1,3,4,0,2</sub> |  | 0.9<br><sub>0,2,1,0,0</sub> |  | 0.9<br><sub>0,2,5,1,1</sub> |  | 0.5 | 0.3 | 0.7 | 8.9 |
| Santi Aldama (DAL) | 98% | 16.4<br><sub>10,12,22,2,32</sub> | 6.5<br><sub>3,6,17,0,5</sub> |  | 4.0<br><sub>1,3,4,0,11</sub> |  | 1.2<br><sub>0,2,0,0,3</sub> |  | 0.7<br><sub>1,0,1,0,1</sub> |  | 0.5 | 0.4 | 0.8 | 11.7 |
| Morez Johnson Jr. (DAL) | 99% | 15.1<br><sub>19,26,23,15,14</sub> | 5.4<br><sub>9,4,8,10,4</sub> |  | 3.3<br><sub>10,4,4,3,2</sub> |  | 1.3<br><sub>1,4,2,1,1</sub> |  | 0.2<br><sub>1,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.9 | 10.1 |
| Marcus Sasser (DAL) | 52% | 8.0<br><sub>-,-,1,-,-</sub> | 2.9<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.9<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.5 |
| Moussa Cisse (DAL) | 48% | 6.2<br><sub>2,-,5,-,-</sub> | 2.2<br><sub>0,-,0,-,-</sub> |  | 2.3<br><sub>0,-,0,-,-</sub> |  | 0.2<br><sub>0,-,0,-,-</sub> |  | 0.0<br><sub>0,-,0,-,-</sub> |  | 0.2 | 0.4 | 0.3 | 4.8 |
| Tobi Lawal (DAL) | 52% | 6.1<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.1 |
| Jett Howard (DAL) | 38% | 6.0<br><sub>-,-,5,-,-</sub> | 2.6<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 3.7 |
| Deni Avdija (POR) | 91% | 35.2<br><sub>37,15,35,33,39</sub> | 26.1<br><sub>26,7,20,27,23</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 7.6<br><sub>7,7,15,8,9</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 6.8<br><sub>7,0,7,10,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>0,0,0,3,4</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.6 | 4.0 | 40.5 |
| Toumani Camara (POR) | 99% | 35.0<br><sub>31,33,38,34,37</sub> | 14.1<br><sub>20,6,26,18,5</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>8,5,4,8,6</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>2,1,0,1,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>4,0,6,4,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.3 | 0.6 | 1.6 | 21.6 |
| Scoot Henderson (POR) | 99% | 33.1<br><sub>31,34,28,33,34</sub> | 18.2<br><sub>18,20,11,26,15</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>6,5,3,3,3</sub> | 2.5<br><sub>o 62% · u 38%</sub> | 4.0<br><sub>7,4,2,2,3</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 2.2<br><sub>2,2,0,4,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.1 | 0.3 | 2.7 | 26.0 |
| Ja Morant (POR) | 71% | 31.4<br><sub>-,28,29,26,33</sub> | 22.0<br><sub>-,24,12,14,26</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>-,3,4,1,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 7.3<br><sub>-,10,3,4,1</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>-,2,1,2,4</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.3 | 3.5 | 33.2 |
| Donovan Clingan (POR) | 99% | 31.3<br><sub>31,36,35,31,28</sub> | 13.4<br><sub>10,11,17,13,12</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 12.9<br><sub>12,13,13,14,6</sub> | 11.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>2,2,3,1,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>1,2,0,0,2</sub> |  | 0.7 | 2.3 | 1.6 | 28.9 |
| Sidy Cissoko (POR) | 99% | 28.6<br><sub>30,36,25,28,21</sub> | 9.1<br><sub>4,18,4,2,2</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>3,6,3,4,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,0,1,2,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2<br><sub>0,2,0,0,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.5 | 1.3 | 15.4 |
| Robert Williams III (POR) | 84% | 18.4<br><sub>16,-,-,-,17</sub> | 6.5<br><sub>12,-,-,-,0</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 7.1<br><sub>8,-,-,-,10</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.1<br><sub>0,-,-,-,1</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.6 | 1.3 | 0.8 | 14.7 |
| Jayson Kent (POR) | 67% | 13.2<br><sub>15,-,-,6,7</sub> | 4.8<br><sub>3,-,-,3,0</sub> |  | 1.8<br><sub>2,-,-,2,0</sub> |  | 0.6<br><sub>0,-,-,0,0</sub> |  | 0.6<br><sub>1,-,-,1,0</sub> |  | 0.5 | 0.1 | 0.5 | 7.2 |
| Chris Youngblood (POR) | 93% | 12.9<br><sub>-,-,-,8,8</sub> | 5.2<br><sub>-,-,-,0,5</sub> |  | 1.6<br><sub>-,-,-,2,0</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.8<br><sub>-,-,-,0,1</sub> |  | 0.4 | 0.2 | 0.5 | 7.7 |
| Micah Potter (POR) | 80% | 11.7<br><sub>13,17,12,16,10</sub> | 4.3<br><sub>11,6,0,3,0</sub> |  | 3.2<br><sub>4,5,4,5,2</sub> |  | 0.7<br><sub>0,2,0,3,1</sub> |  | 0.4<br><sub>2,2,0,0,0</sub> |  | 0.3 | 0.3 | 0.6 | 8.2 |
| Yang Hansen (POR) | 64% | 9.1<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.7 | 6.0 |
| Branden Carlson (POR) | 71% | 9.0<br><sub>1,8,9,-,2</sub> | 2.8<br><sub>0,0,4,-,0</sub> |  | 2.3<br><sub>0,2,2,-,1</sub> |  | 0.4<br><sub>0,1,0,-,0</sub> |  | 0.1<br><sub>0,0,0,-,0</sub> |  | 0.2 | 0.4 | 0.5 | 5.5 |
| John Tonje (POR) | 52% | 7.0<br><sub>1,-,-,-,2</sub> | 2.6<br><sub>0,-,-,-,0</sub> |  | 1.4<br><sub>0,-,-,-,0</sub> |  | 0.6<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.6 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-10/`._
