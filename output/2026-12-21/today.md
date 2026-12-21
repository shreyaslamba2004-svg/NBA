# NBA model · Mon 21 Dec 2026 (US date)

Updated **Tue 22 Dec, 04:44 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-21/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Mikal Bridges PRA over 34.5 (35+) | NYK @ CLE | draftkings | 13.40 | 10.60 | 5.61 | 17.8% | 7.0% | 9.4% | +26.3% | +138.9% | 0.5% |
| Mikal Bridges AST over 7.5 (8+) | NYK @ CLE | draftkings | 19.00 | 15.24 | 8.20 | 12.2% | 4.9% | 6.6% | +24.7% | +131.8% | 0.3% |
| Mikal Bridges PRA over 39.5 (40+) | NYK @ CLE | draftkings | 26.00 | 21.55 | 12.18 | 8.2% | 3.6% | 4.6% | +20.6% | +113.4% | 0.2% |
| Karl-Anthony Towns AST over 7.5 (8+) | NYK @ CLE | draftkings | 14.40 | 12.05 | 6.89 | 14.5% | 6.5% | 8.3% | +19.6% | +109.1% | 0.4% |
| Mikal Bridges PR over 29.5 (30+) | NYK @ CLE | draftkings | 11.00 | 9.61 | 5.89 | 17.0% | 8.5% | 10.4% | +14.5% | +86.8% | 0.4% |
| Mikal Bridges PTS over 24.5 (25+) | NYK @ CLE | draftkings | 9.90 | 8.72 | 5.43 | 18.4% | 9.4% | 11.5% | +13.6% | +82.5% | 0.4% |
| Mikal Bridges PR over 34.5 (35+) | NYK @ CLE | draftkings | 24.00 | 21.23 | 13.31 | 7.5% | 3.9% | 4.7% | +13.1% | +80.3% | 0.1% |
| Mikal Bridges PTS over 29.5 (30+) | NYK @ CLE | draftkings | 23.00 | 20.45 | 12.98 | 7.7% | 4.1% | 4.9% | +12.4% | +77.1% | 0.1% |
| Darius Garland PA over 39.5 (40+) | DEN @ LAC | draftkings | 12.00 | 10.71 | 6.82 | 14.7% | 7.8% | 9.3% | +12.1% | +76.0% | 0.3% |
| Darius Garland PA over 44.5 (45+) | DEN @ LAC | draftkings | 23.00 | 20.58 | 13.19 | 7.6% | 4.1% | 4.9% | +11.8% | +74.4% | 0.1% |
| Luka Doncic STL over 3.5 (4+) | IND @ LAL | draftkings | 13.20 | 11.95 | 7.81 | 12.8% | 7.1% | 8.4% | +10.5% | +69.1% | 0.2% |
| Giannis Antetokounmpo PA over 54.5 (55+) | CHI @ MIA | draftkings | 21.00 | 19.01 | 12.43 | 8.1% | 4.5% | 5.3% | +10.5% | +69.0% | 0.1% |
| Darius Garland AST over 11.5 (12+) | DEN @ LAC | draftkings | 10.90 | 9.88 | 6.48 | 15.4% | 8.6% | 10.1% | +10.3% | +68.1% | 0.3% |
| Desmond Bane PTS over 34.5 (35+) | SAC @ ORL | draftkings | 16.80 | 15.24 | 10.03 | 10.0% | 5.6% | 6.6% | +10.2% | +67.4% | 0.2% |
| Giannis Antetokounmpo PTS over 49.5 (50+) | CHI @ MIA | draftkings | 27.00 | 24.57 | 16.25 | 6.2% | 3.5% | 4.1% | +9.9% | +66.2% | 0.1% |
| Wendell Carter Jr. AST over 3.5 (4+) | SAC @ ORL | draftkings | 10.30 | 9.42 | 6.28 | 15.9% | 9.1% | 10.6% | +9.4% | +64.0% | 0.2% |
| Bam Adebayo PTS over 34.5 (35+) | CHI @ MIA | draftkings | 18.40 | 16.84 | 11.25 | 8.9% | 5.1% | 5.9% | +9.3% | +63.5% | 0.1% |
| LAC to win | DEN @ LAC | draftkings | 4.20 | 3.84 | 3.10 | 32.3% | 26.0% | 26.0% | +9.3% | +35.6% | 0.7% |
| Giannis Antetokounmpo PTS over 44.5 (45+) | CHI @ MIA | draftkings | 14.40 | 13.23 | 8.92 | 11.2% | 6.5% | 7.6% | +8.8% | +61.5% | 0.2% |
| Deni Avdija PA over 49.5 (50+) | POR @ BKN | draftkings | 22.00 | 20.28 | 13.79 | 7.2% | 4.2% | 4.9% | +8.4% | +59.5% | 0.1% |
| Giannis Antetokounmpo PA over 49.5 (50+) | CHI @ MIA | draftkings | 11.40 | 10.53 | 7.16 | 14.0% | 8.2% | 9.5% | +8.3% | +59.1% | 0.2% |
| Darius Garland AST over 13.5 (14+) | DEN @ LAC | draftkings | 24.00 | 22.22 | 15.23 | 6.6% | 3.9% | 4.5% | +8.0% | +57.6% | 0.1% |
| Tristan da Silva AST over 3.5 (4+) | SAC @ ORL | draftkings | 7.70 | 7.16 | 4.94 | 20.3% | 12.1% | 14.0% | +7.6% | +56.0% | 0.3% |
| Mikal Bridges PR over 24.5 (25+) | NYK @ CLE | draftkings | 4.55 | 4.23 | 2.92 | 34.3% | 20.5% | 23.6% | +7.6% | +55.9% | 0.5% |
| Darius Garland PA over 34.5 (35+) | DEN @ LAC | draftkings | 5.69 | 5.29 | 3.65 | 27.4% | 16.4% | 18.9% | +7.5% | +55.8% | 0.4% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Jrue Holiday AST over 5.5 (6+) | POR @ BKN | draftkings | 3.75 | Jrue Holiday | void | 40.9% | +6.7% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Mikal Bridges PRA over 24.5 (25+) | NYK @ CLE | draftkings | 2.61 | 2.46 | 1.74 | 57.5% | 35.8% | 40.7% | +6.3% | +50.2% | 1.0% |
| Mikel Brown Jr. PR under 19.5 | POR @ BKN | draftkings | 1.96 | 1.87 | 1.35 | 73.9% | 47.6% | 53.6% | +5.1% | +44.9% | 1.3% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| PHI @ CHA | Tue 22 Dec 11:00 | 104.8–108.9 | PHI 38% | 2.61 / 1.62 | CHA -4.5 | 213.5 | CHA +1.5 covers 65%; o214.5 48% |
| NYK @ CLE | Tue 22 Dec 11:00 | 112.6–110.5 | NYK 56% | 1.80 / 2.26 | CLE +2.5 | 223.5 | CLE -1.5 covers 41%; o219.5 57% |
| SAC @ ORL | Tue 22 Dec 11:00 | 103.5–115.1 | SAC 20% | 4.93 / 1.25 | ORL -11.5 | 218.5 | ORL -11.5 covers 50%; o215.5 57% |
| POR @ BKN | Tue 22 Dec 11:30 | 112.6–109.5 | POR 59% | 1.70 / 2.42 | BKN +3.5 | 221.5 | BKN +7.5 covers 62%; o220.5 53% |
| CHI @ MIA | Tue 22 Dec 11:30 | 115.2–122.1 | CHI 31% | 3.18 / 1.46 | MIA -6.5 | 237.5 | MIA -7.5 covers 48%; o235.5 54% |
| PHX @ MIN | Tue 22 Dec 12:00 | 110.0–116.1 | PHX 33% | 3.00 / 1.50 | MIN -6.5 | 226.5 | MIN -8.5 covers 43%; o221.5 60% |
| MEM @ NOP | Tue 22 Dec 12:00 | 118.1–115.1 | MEM 59% | 1.70 / 2.42 | NOP +3.5 | 233.5 | NOP +4.5 covers 54%; o226.5 64% |
| MIL @ SAS | Tue 22 Dec 12:00 | 103.9–119.7 | MIL 13% | 7.67 / 1.15 | SAS -15.5 | 223.5 | SAS -15.5 covers 51%; o223.5 50% |
| IND @ LAL | Tue 22 Dec 14:00 | 108.7–120.2 | IND 21% | 4.86 / 1.26 | LAL -11.5 | 228.5 | LAL -9.5 covers 56%; o230.5 46% |
| DEN @ LAC | Tue 22 Dec 14:30 | 118.1–110.8 | DEN 70% | 1.43 / 3.33 | LAC +7.5 | 228.5 | LAC +10.5 covers 59%; o231.5 44% |

### PHI @ CHA
Out: PJ Hall (CHA), Kon Knueppel (CHA), Liam McNeeley (CHA), Hannes Steinbach (CHA), Joel Embiid (PHI), Ariel Hukporti (PHI)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 104.8–108.9 | PHI 38% | 2.61 / 1.62 | CHA -4.5 | 213.5 | CHA +1.5 covers 65%; o214.5 48% |
| Expected (weighted by chance each plays) | 105.1–109.0 | PHI 39% | 2.57 / 1.64 | CHA -4.5 | 213.5 | CHA +1.5 covers 64%; o214.5 48% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Rayan Rupert (PHI) | Doubtful | 20% | 6.8 | 2.6 | 1.4 | 0.5 | 0.1 | 0.3 | 0.1 | 0.3 | 4.4 | small |

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 97% | 34.3<br><sub>40,33,34,31,33</sub> | 23.2<br><sub>15,19,29,15,31</sub> | 25.5 · –<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>4,4,1,3,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 4.7<br><sub>4,4,2,2,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>0,0,0,1,5</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.4 | 2.1 | 31.1 |
| VJ Edgecombe | 99% | 34.0<br><sub>36,30,38,34,40</sub> | 13.8<br><sub>15,7,9,5,16</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>6,3,5,3,5</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 4.3<br><sub>6,3,6,4,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>2,1,0,1,3</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.4 | 1.5 | 23.3 |
| LeBron James | 99% | 32.8<br><sub>36,32,33,29,38</sub> | 17.9<br><sub>28,12,16,14,21</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>4,8,4,1,7</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 5.6<br><sub>4,4,5,6,6</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>5,1,3,2,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.5 | 2.6 | 29.6 |
| Jaylen Brown | 99% | 30.8<br><sub>-,-,-,-,25</sub> | 20.3<br><sub>-,-,-,-,6</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>-,-,-,-,3</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 3.2<br><sub>-,-,-,-,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>-,-,-,-,0</sub> |  | 1.0 | 0.4 | 2.5 | 28.8 |
| Dean Wade | 88% | 23.2<br><sub>-,-,-,-,23</sub> | 4.0<br><sub>-,-,-,-,3</sub> | 3.5 · –<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>-,-,-,-,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.2<br><sub>-,-,-,-,4</sub> |  | 0.5<br><sub>-,-,-,-,1</sub> |  | 0.9 | 0.3 | 0.4 | 9.1 |
| Kentavious Caldwell-Pope | 99% | 21.5<br><sub>24,25,30,25,16</sub> | 5.3<br><sub>4,3,11,6,0</sub> | 4.5 · –<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>0,1,2,2,1</sub> |  | 1.3<br><sub>0,1,2,1,2</sub> |  | 0.7<br><sub>1,1,3,0,0</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.2 | 0.6 | 8.7 |
| Anfernee Simons | 99% | 19.1<br><sub>20,28,24,20,12</sub> | 8.2<br><sub>0,6,9,8,2</sub> |  | 1.5<br><sub>0,3,2,1,1</sub> |  | 1.1<br><sub>2,1,0,1,0</sub> |  | 1.3<br><sub>0,0,3,2,0</sub> |  | 0.5 | 0.1 | 0.7 | 10.8 |
| Dominick Barlow | 82% | 17.3<br><sub>25,23,14,14,18</sub> | 5.7<br><sub>8,12,6,6,2</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>5,5,2,2,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 0.7<br><sub>0,2,1,0,0</sub> |  | 0.1<br><sub>0,0,0,1,0</sub> |  | 0.6 | 0.7 | 0.6 | 10.2 |
| Adem Bona | 99% | 10.9<br><sub>13,13,8,14,4</sub> | 2.7<br><sub>0,6,2,2,0</sub> |  | 2.8<br><sub>2,3,6,3,0</sub> |  | 0.5<br><sub>0,1,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 0.5 | 5.9 |
| Jabari Walker | 98% | 9.5<br><sub>12,9,7,9,-</sub> | 3.3<br><sub>4,0,0,3,-</sub> |  | 2.4<br><sub>4,2,3,1,-</sub> |  | 0.4<br><sub>0,0,1,0,-</sub> |  | 0.2<br><sub>0,0,0,1,-</sub> |  | 0.3 | 0.1 | 0.3 | 6.1 |
| Justin Edwards | 63% | 7.6<br><sub>-,5,9,12,-</sub> | 2.9<br><sub>-,2,0,6,-</sub> |  | 1.0<br><sub>-,1,0,0,-</sub> |  | 0.4<br><sub>-,0,1,1,-</sub> |  | 0.3<br><sub>-,0,0,2,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Labaron Philon Jr. | 64% | 7.1<br><sub>-,9,3,14,-</sub> | 3.2<br><sub>-,10,2,7,-</sub> |  | 0.8<br><sub>-,1,0,0,-</sub> |  | 0.7<br><sub>-,0,0,2,-</sub> |  | 0.2<br><sub>-,0,0,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.7 |
| Tacko Fall | 72% | 6.0<br><sub>-,7,5,2,-</sub> | 1.9<br><sub>-,2,2,0,-</sub> |  | 1.5<br><sub>-,3,2,0,-</sub> |  | 0.2<br><sub>-,0,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.1 | 0.6 | 0.3 | 3.6 |

</details>

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid | 99% | 34.0<br><sub>32,33,32,36,43</sub> | 16.9<br><sub>8,4,7,14,28</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 8.7<br><sub>14,9,6,8,8</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>1,3,3,6,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>2,0,1,3,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.8 | 2.5 | 28.4 |
| Brandon Miller | 99% | 31.4<br><sub>36,33,32,17,38</sub> | 19.3<br><sub>25,23,23,7,18</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>9,4,13,5,2</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>1,4,6,4,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>4,2,1,1,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.6 | 2.2 | 27.8 |
| Grayson Allen | 99% | 30.4<br><sub>27,29,28,36,39</sub> | 14.1<br><sub>10,16,7,28,8</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 3.5<br><sub>5,0,3,1,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.3<br><sub>1,2,5,4,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.5<br><sub>2,4,1,5,0</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.3 | 1.6 | 21.0 |
| Coby White | 84% | 28.7<br><sub>33,30,28,-,36</sub> | 20.8<br><sub>16,21,21,-,30</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>2,2,5,-,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 4.5<br><sub>8,6,2,-,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>2,1,3,-,6</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.2 | 2.7 | 28.9 |
| Moussa Diabate | 96% | 28.4<br><sub>30,26,25,16,36</sub> | 9.7<br><sub>11,10,10,7,5</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 9.9<br><sub>10,16,10,4,9</sub> | 9.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>1,2,0,0,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.0 | 1.3 | 21.9 |
| Dennis Schroder | 91% | 20.5<br><sub>21,12,18,23,16</sub> | 7.0<br><sub>12,2,5,6,2</sub> |  | 2.2<br><sub>1,2,2,1,0</sub> |  | 3.5<br><sub>2,4,2,6,4</sub> |  | 0.7<br><sub>2,0,0,2,0</sub> |  | 0.6 | 0.1 | 1.5 | 12.8 |
| Grant Williams | 98% | 18.7<br><sub>19,22,20,29,13</sub> | 6.8<br><sub>2,8,6,11,5</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 2.9<br><sub>4,0,2,4,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.2<br><sub>4,0,1,1,0</sub> |  | 1.1<br><sub>0,2,2,3,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.4 | 0.5 | 0.7 | 10.8 |
| Ryan Kalkbrenner | 99% | 17.5<br><sub>13,18,21,26,17</sub> | 5.2<br><sub>2,5,7,16,4</sub> |  | 5.3<br><sub>2,3,10,13,6</sub> |  | 1.0<br><sub>0,3,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.3 | 0.7 | 11.6 |
| Christian Anderson | 98% | 16.7<br><sub>21,16,19,25,14</sub> | 7.1<br><sub>10,12,14,16,2</sub> |  | 2.0<br><sub>4,3,2,3,3</sub> |  | 2.2<br><sub>1,2,1,4,1</sub> |  | 1.1<br><sub>2,4,4,4,0</sub> |  | 0.4 | 0.2 | 1.0 | 11.3 |
| Royce O'Neale | 26% | 13.2<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 7.0 |
| Tidjane Salaun | 80% | 13.0<br><sub>-,15,14,18,12</sub> | 5.1<br><sub>-,9,9,12,6</sub> |  | 3.0<br><sub>-,2,5,3,2</sub> |  | 0.7<br><sub>-,0,0,3,1</sub> |  | 0.7<br><sub>-,3,3,4,2</sub> |  | 0.4 | 0.3 | 0.5 | 8.8 |
| Sion James | 76% | 10.2<br><sub>8,4,3,14,-</sub> | 2.6<br><sub>0,0,0,4,-</sub> |  | 1.7<br><sub>1,1,0,2,-</sub> |  | 1.0<br><sub>1,0,0,1,-</sub> |  | 0.2<br><sub>0,0,0,1,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.2 |

</details>


### NYK @ CLE
Out: Nae'Qwan Tomlin (CLE), Jalen Brunson (NYK), Jordan Clarkson (NYK), Mohamed Diawara (NYK), Miles McBride (NYK), Landry Shamet (NYK)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.6–110.5 | NYK 56% | 1.80 / 2.26 | CLE +2.5 | 223.5 | CLE -1.5 covers 41%; o219.5 57% |
| Expected (weighted by chance each plays) | 112.8–110.5 | NYK 56% | 1.78 / 2.29 | CLE +2.5 | 223.5 | CLE -1.5 covers 41%; o219.5 58% |
| if Peyton Watson plays | 112.7–110.5 | NYK 56% | 1.79 / 2.27 | CLE +2.5 | 223.5 | CLE -1.5 covers 41%; o219.5 58% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Peyton Watson (CLE) | Questionable | 55% | 25.0 | 10.9 | 3.6 | 1.6 | 1.1 | 0.7 | 0.9 | 1.2 | 16.1 | full tables below |

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Mikal Bridges | 99% | 36.7<br><sub>33,38,41,32,35</sub> | 18.1<br><sub>20,16,30,5,18</sub> | 14.5 · –<br><sub>o 54% · u 46%</sub> | 4.0<br><sub>4,7,3,1,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>2,4,3,3,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>1,4,6,1,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.5 | 1.9 | 26.8 |
| OG Anunoby | 99% | 36.0<br><sub>-,26,31,34,33</sub> | 22.0<br><sub>-,21,17,20,10</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>-,8,5,10,2</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>-,1,3,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>-,7,4,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.5 | 0.8 | 2.0 | 30.2 |
| Karl-Anthony Towns | 99% | 35.1<br><sub>38,31,28,36,33</sub> | 25.3<br><sub>33,15,17,16,23</sub> | 23.5 · –<br><sub>o 49% · u 51%</sub> | 13.5<br><sub>10,15,13,11,15</sub> | 12.5<br><sub>o 54% · u 46%</sub> | 4.9<br><sub>6,1,2,4,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>3,0,0,1,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.8 | 3.2 | 43.7 |
| Josh Hart | 99% | 34.5<br><sub>27,32,27,35,32</sub> | 12.8<br><sub>11,2,4,18,5</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 7.0<br><sub>2,5,7,4,7</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 6.1<br><sub>5,1,9,2,8</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>1,0,0,5,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.4 | 0.2 | 2.0 | 25.9 |
| Tyler Kolek | 80% | 23.1<br><sub>-,17,12,9,17</sub> | 9.3<br><sub>-,11,3,2,6</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>-,1,2,0,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 6.2<br><sub>-,4,4,3,4</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 1.1<br><sub>-,1,0,0,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.7 | 0.1 | 1.4 | 18.4 |
| Jose Alvarado | 86% | 21.9<br><sub>11,6,-,1,17</sub> | 9.0<br><sub>5,0,-,0,8</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>0,0,-,0,1</sub> |  | 3.3<br><sub>2,0,-,0,1</sub> |  | 1.4<br><sub>1,0,-,0,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.2 | 1.2 | 14.6 |
| James Wiseman | 86% | 18.6<br><sub>-,6,17,12,15</sub> | 7.0<br><sub>-,1,6,4,4</sub> |  | 6.2<br><sub>-,3,6,6,8</sub> |  | 0.9<br><sub>-,0,2,0,1</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.8 | 1.1 | 14.1 |
| Dalton Knecht | 64% | 17.0<br><sub>3,-,4,12,17</sub> | 7.2<br><sub>0,-,0,7,3</sub> |  | 2.5<br><sub>0,-,0,1,3</sub> |  | 0.8<br><sub>0,-,1,0,0</sub> |  | 1.0<br><sub>0,-,0,1,1</sub> |  | 0.4 | 0.3 | 0.6 | 10.5 |
| Andre Drummond | 52% | 16.1<br><sub>10,12,-,-,-</sub> | 5.4<br><sub>0,2,-,-,-</sub> |  | 6.9<br><sub>1,5,-,-,-</sub> |  | 1.0<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.6 | 0.6 | 0.8 | 13.2 |
| Pacome Dadiet | 58% | 14.6<br><sub>4,-,2,-,4</sub> | 5.7<br><sub>0,-,0,-,0</sub> |  | 2.0<br><sub>0,-,0,-,0</sub> |  | 1.0<br><sub>0,-,0,-,0</sub> |  | 0.7<br><sub>0,-,0,-,0</sub> |  | 0.4 | 0.1 | 0.5 | 8.6 |
| Tyler Nickel | 67% | 11.5<br><sub>-,-,-,1,-</sub> | 4.1<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.3 | 0.5 | 5.2 |
| Jaden Akins | 30% | 10.3<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 1.3 |

</details>

<details><summary>CLE players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell | 99% | 36.8<br><sub>37,36,34,35,37</sub> | 25.8<br><sub>38,23,18,26,28</sub> | 24.5 · –<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>4,6,3,3,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.1<br><sub>4,7,7,3,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>6,2,3,2,5</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.3 | 0.4 | 2.8 | 35.5 |
| James Harden | 99% | 36.5<br><sub>37,36,33,36,34</sub> | 19.7<br><sub>16,24,26,13,22</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>3,5,4,7,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 6.9<br><sub>9,9,7,7,8</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>3,3,4,3,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.5 | 3.2 | 31.4 |
| Evan Mobley | 99% | 34.6<br><sub>36,35,35,29,36</sub> | 16.0<br><sub>25,12,24,12,13</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 8.2<br><sub>10,8,12,6,9</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 3.3<br><sub>4,4,2,4,1</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.6<br><sub>1,2,3,0,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.7 | 1.3 | 1.8 | 27.5 |
| Jarrett Allen | 98% | 29.9<br><sub>24,32,28,28,27</sub> | 12.1<br><sub>4,15,14,12,11</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 8.3<br><sub>3,12,7,7,5</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>0,2,3,2,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.2 | 1.3 | 22.1 |
| Sam Merrill | 99% | 26.9<br><sub>28,30,30,32,22</sub> | 9.4<br><sub>6,12,12,6,6</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>4,2,3,3,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>2,2,2,5,4</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.8<br><sub>0,4,4,2,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.7 | 0.2 | 0.7 | 14.0 |
| Meleek Thomas | 98% | 22.1<br><sub>21,17,18,23,20</sub> | 10.1<br><sub>6,13,8,16,5</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>3,2,2,3,2</sub> |  | 1.5<br><sub>2,1,0,2,0</sub> |  | 1.6<br><sub>0,2,2,3,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.2 | 0.9 | 13.9 |
| Craig Porter Jr. | 67% | 17.5<br><sub>-,-,17,14,26</sub> | 4.3<br><sub>-,-,11,2,6</sub> |  | 3.1<br><sub>-,-,3,2,7</sub> |  | 3.0<br><sub>-,-,3,2,8</sub> |  | 0.3<br><sub>-,-,1,0,1</sub> |  | 0.7 | 0.5 | 0.9 | 10.3 |
| Jaylon Tyson | 58% | 16.3<br><sub>-,13,3,-,-</sub> | 5.8<br><sub>-,0,0,-,-</sub> |  | 2.4<br><sub>-,0,0,-,-</sub> |  | 1.3<br><sub>-,0,0,-,-</sub> |  | 0.7<br><sub>-,0,0,-,-</sub> |  | 0.4 | 0.2 | 0.8 | 9.5 |
| Thomas Bryant | 71% | 14.1<br><sub>-,-,15,13,12</sub> | 6.4<br><sub>-,-,5,5,12</sub> |  | 3.7<br><sub>-,-,2,2,3</sub> |  | 0.7<br><sub>-,-,2,0,2</sub> |  | 0.8<br><sub>-,-,1,0,4</sub> |  | 0.3 | 0.4 | 0.5 | 10.7 |
| Tyrese Proctor | 63% | 13.0<br><sub>6,5,3,-,-</sub> | 4.8<br><sub>0,0,0,-,-</sub> |  | 1.6<br><sub>0,1,2,-,-</sub> |  | 1.2<br><sub>0,0,0,-,-</sub> |  | 0.5<br><sub>0,0,0,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 7.6 |
| Mario Hezonja | 52% | 11.7<br><sub>-,-,3,-,-</sub> | 5.0<br><sub>-,-,3,-,-</sub> |  | 3.1<br><sub>-,-,0,-,-</sub> |  | 0.9<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 9.0 |
| Norchad Omier | 58% | 11.2<br><sub>15,15,3,-,-</sub> | 3.2<br><sub>2,4,2,-,-</sub> |  | 3.6<br><sub>5,5,0,-,-</sub> |  | 0.9<br><sub>2,0,1,-,-</sub> |  | 0.1<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 7.7 |

</details>

<details><summary>if Peyton Watson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell (CLE) | 99% | 35.3<br><sub>37,36,34,35,37</sub> | 24.4<br><sub>38,23,18,26,28</sub> | 24.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>4,6,3,3,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.9<br><sub>4,7,7,3,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>6,2,3,2,5</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.3 | 0.3 | 2.7 | 33.6 |
| James Harden (CLE) | 99% | 34.6<br><sub>37,36,33,36,34</sub> | 18.4<br><sub>16,24,26,13,22</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>3,5,4,7,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 6.7<br><sub>9,9,7,7,8</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>3,3,4,3,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.5 | 3.0 | 29.7 |
| Evan Mobley (CLE) | 99% | 32.5<br><sub>36,35,35,29,36</sub> | 15.2<br><sub>25,12,24,12,13</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 7.7<br><sub>10,8,12,6,9</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 3.2<br><sub>4,4,2,4,1</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.5<br><sub>1,2,3,0,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.6 | 1.2 | 1.7 | 26.0 |
| Jarrett Allen (CLE) | 98% | 27.9<br><sub>24,32,28,28,27</sub> | 11.6<br><sub>4,15,14,12,11</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 7.8<br><sub>3,12,7,7,5</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>0,2,3,2,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.1 | 1.2 | 20.9 |
| Peyton Watson (CLE) | 100% | 25.0<br><sub>31,21,18,30,26</sub> | 10.9<br><sub>7,10,7,17,16</sub> | 9.5 · – | 3.6<br><sub>4,2,4,3,3</sub> | 3.5 | 1.6<br><sub>4,0,1,0,1</sub> |  | 1.1<br><sub>0,0,1,2,0</sub> | 1.5 | 0.7 | 0.9 | 1.2 | 16.1 |
| Sam Merrill (CLE) | 99% | 23.2<br><sub>28,30,30,32,22</sub> | 7.9<br><sub>6,12,12,6,6</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>4,2,3,3,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>2,2,2,5,4</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.4<br><sub>0,4,4,2,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.6 | 0.2 | 0.6 | 11.9 |
| Meleek Thomas (CLE) | 98% | 19.4<br><sub>21,17,18,23,20</sub> | 8.7<br><sub>6,13,8,16,5</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>3,2,2,3,2</sub> |  | 1.3<br><sub>2,1,0,2,0</sub> |  | 1.3<br><sub>0,2,2,3,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.7 | 0.2 | 0.9 | 12.1 |
| Craig Porter Jr. (CLE) | 67% | 14.2<br><sub>-,-,17,14,26</sub> | 3.4<br><sub>-,-,11,2,6</sub> |  | 2.5<br><sub>-,-,3,2,7</sub> |  | 2.5<br><sub>-,-,3,2,8</sub> |  | 0.2<br><sub>-,-,1,0,1</sub> |  | 0.6 | 0.4 | 0.8 | 8.4 |
| Thomas Bryant (CLE) | 71% | 13.4<br><sub>-,-,15,13,12</sub> | 6.2<br><sub>-,-,5,5,12</sub> |  | 3.5<br><sub>-,-,2,2,3</sub> |  | 0.6<br><sub>-,-,2,0,2</sub> |  | 0.7<br><sub>-,-,1,0,4</sub> |  | 0.3 | 0.4 | 0.5 | 10.3 |
| Jaylon Tyson (CLE) | 58% | 12.3<br><sub>-,13,3,-,-</sub> | 4.4<br><sub>-,0,0,-,-</sub> |  | 1.9<br><sub>-,0,0,-,-</sub> |  | 0.9<br><sub>-,0,0,-,-</sub> |  | 0.5<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 7.2 |
| Mario Hezonja (CLE) | 52% | 8.6<br><sub>-,-,3,-,-</sub> | 3.6<br><sub>-,-,3,-,-</sub> |  | 2.3<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 6.6 |
| Norchad Omier (CLE) | 58% | 8.2<br><sub>15,15,3,-,-</sub> | 2.5<br><sub>2,4,2,-,-</sub> |  | 2.8<br><sub>5,5,0,-,-</sub> |  | 0.7<br><sub>2,0,1,-,-</sub> |  | 0.1<br><sub>0,0,0,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Tyrese Proctor (CLE) | 63% | 8.2<br><sub>6,5,3,-,-</sub> | 3.0<br><sub>0,0,0,-,-</sub> |  | 1.0<br><sub>0,1,2,-,-</sub> |  | 0.8<br><sub>0,0,0,-,-</sub> |  | 0.3<br><sub>0,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.9 |
| Mikal Bridges (NYK) | 99% | 36.7<br><sub>33,38,41,32,35</sub> | 18.1<br><sub>20,16,30,5,18</sub> | 14.5 · –<br><sub>o 54% · u 46%</sub> | 4.0<br><sub>4,7,3,1,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>2,4,3,3,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>1,4,6,1,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.2 | 0.5 | 1.9 | 26.9 |
| OG Anunoby (NYK) | 99% | 36.0<br><sub>-,26,31,34,33</sub> | 22.0<br><sub>-,21,17,20,10</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>-,8,5,10,2</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>-,1,3,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>-,7,4,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.4 | 0.8 | 1.9 | 30.2 |
| Karl-Anthony Towns (NYK) | 99% | 35.1<br><sub>38,31,28,36,33</sub> | 25.4<br><sub>33,15,17,16,23</sub> | 23.5 · –<br><sub>o 49% · u 51%</sub> | 13.6<br><sub>10,15,13,11,15</sub> | 12.5<br><sub>o 54% · u 46%</sub> | 4.9<br><sub>6,1,2,4,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>3,0,0,1,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.8 | 3.2 | 43.9 |
| Josh Hart (NYK) | 99% | 34.6<br><sub>27,32,27,35,32</sub> | 12.8<br><sub>11,2,4,18,5</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 7.0<br><sub>2,5,7,4,7</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 6.1<br><sub>5,1,9,2,8</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>1,0,0,5,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.4 | 0.2 | 2.0 | 26.0 |
| Tyler Kolek (NYK) | 80% | 23.1<br><sub>-,17,12,9,17</sub> | 9.3<br><sub>-,11,3,2,6</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>-,1,2,0,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 6.3<br><sub>-,4,4,3,4</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 1.1<br><sub>-,1,0,0,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.7 | 0.1 | 1.4 | 18.4 |
| Jose Alvarado (NYK) | 86% | 21.9<br><sub>11,6,-,1,17</sub> | 9.1<br><sub>5,0,-,0,8</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>0,0,-,0,1</sub> |  | 3.3<br><sub>2,0,-,0,1</sub> |  | 1.4<br><sub>1,0,-,0,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.2 | 1.2 | 14.7 |
| James Wiseman (NYK) | 86% | 18.6<br><sub>-,6,17,12,15</sub> | 7.0<br><sub>-,1,6,4,4</sub> |  | 6.2<br><sub>-,3,6,6,8</sub> |  | 0.9<br><sub>-,0,2,0,1</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.8 | 1.1 | 14.0 |
| Dalton Knecht (NYK) | 64% | 16.8<br><sub>3,-,4,12,17</sub> | 7.1<br><sub>0,-,0,7,3</sub> |  | 2.5<br><sub>0,-,0,1,3</sub> |  | 0.8<br><sub>0,-,1,0,0</sub> |  | 1.0<br><sub>0,-,0,1,1</sub> |  | 0.4 | 0.3 | 0.6 | 10.4 |
| Andre Drummond (NYK) | 52% | 16.0<br><sub>10,12,-,-,-</sub> | 5.3<br><sub>0,2,-,-,-</sub> |  | 6.8<br><sub>1,5,-,-,-</sub> |  | 1.0<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.6 | 0.6 | 0.9 | 13.1 |
| Pacome Dadiet (NYK) | 58% | 14.5<br><sub>4,-,2,-,4</sub> | 5.7<br><sub>0,-,0,-,0</sub> |  | 2.0<br><sub>0,-,0,-,0</sub> |  | 1.0<br><sub>0,-,0,-,0</sub> |  | 0.7<br><sub>0,-,0,-,0</sub> |  | 0.4 | 0.1 | 0.5 | 8.7 |
| Tyler Nickel (NYK) | 67% | 11.5<br><sub>-,-,-,1,-</sub> | 4.1<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.8<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.3 | 0.5 | 5.2 |
| Jaden Akins (NYK) | 30% | 10.3<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 1.3 |

</details>


### SAC @ ORL
Out: Paolo Banchero (ORL), Goga Bitadze (ORL), Jonathan Isaac (ORL), Noah Penda (ORL), Franz Wagner (ORL), Ben Simmons (SAC)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 103.5–115.1 | SAC 20% | 4.93 / 1.25 | ORL -11.5 | 218.5 | ORL -11.5 covers 50%; o215.5 57% |
| Expected (weighted by chance each plays) | 103.7–115.0 | SAC 21% | 4.74 / 1.27 | ORL -11.5 | 218.5 | ORL -11.5 covers 49%; o215.5 57% |
| if Keegan Murray plays | 103.9–115.0 | SAC 21% | 4.66 / 1.27 | ORL -11.5 | 218.5 | ORL -11.5 covers 49%; o215.5 57% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keegan Murray (SAC) | Day-To-Day | 70% | 25.6 | 9.1 | 4.0 | 1.3 | 1.0 | 0.7 | 0.7 | 0.9 | 14.3 | full tables below |

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 36.0<br><sub>41,38,34,37,33</sub> | 22.2<br><sub>29,36,10,20,25</sub> | 23.5 · –<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>8,5,3,3,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 7.0<br><sub>7,5,7,11,13</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>4,7,0,1,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.3 | 3.0 | 32.8 |
| De'Andre Hunter | 98% | 33.9<br><sub>37,34,33,36,38</sub> | 14.1<br><sub>25,14,14,12,18</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 4.5<br><sub>4,2,7,6,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>1,1,1,3,3</sub> |  | 1.9<br><sub>3,3,4,2,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.8 | 0.3 | 1.6 | 20.7 |
| Zach LaVine | 96% | 31.3<br><sub>-,32,29,27,34</sub> | 17.1<br><sub>-,20,14,24,19</sub> | 17.5 · –<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>-,8,3,2,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.4<br><sub>-,3,2,0,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.4<br><sub>-,3,4,5,3</sub> |  | 0.8 | 0.3 | 1.9 | 22.7 |
| Domantas Sabonis | 99% | 30.3<br><sub>29,19,21,37,36</sub> | 13.7<br><sub>5,6,12,22,20</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 11.6<br><sub>13,7,10,19,15</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>1,1,2,3,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.3 | 2.4 | 29.3 |
| Precious Achiuwa | 99% | 26.5<br><sub>20,25,17,37,34</sub> | 10.4<br><sub>9,8,12,21,8</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 6.5<br><sub>7,6,8,11,5</sub> | 7.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>1,0,1,2,1</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 1.0 | 0.8 | 1.1 | 18.3 |
| Maxime Raynaud | 98% | 17.0<br><sub>19,24,23,11,12</sub> | 7.7<br><sub>11,16,10,6,4</sub> |  | 4.6<br><sub>3,6,9,4,4</sub> |  | 1.2<br><sub>2,5,0,2,1</sub> |  | 0.2<br><sub>0,2,0,0,0</sub> |  | 0.4 | 0.3 | 1.0 | 13.4 |
| Emanuel Sharp | 99% | 15.0<br><sub>11,19,19,13,13</sub> | 4.3<br><sub>9,2,7,3,2</sub> |  | 1.4<br><sub>1,1,1,4,2</sub> |  | 0.7<br><sub>0,1,1,0,2</sub> |  | 0.5<br><sub>1,0,1,1,0</sub> |  | 0.7 | 0.2 | 0.5 | 6.4 |
| Leaky Black | 98% | 14.5<br><sub>15,19,3,20,12</sub> | 3.1<br><sub>2,1,0,8,0</sub> |  | 2.3<br><sub>2,4,1,4,3</sub> |  | 1.0<br><sub>0,4,1,1,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.5 | 0.4 | 6.4 |
| Malik Monk | 84% | 14.3<br><sub>12,8,19,11,10</sub> | 6.9<br><sub>4,0,12,7,6</sub> |  | 1.3<br><sub>1,0,2,2,0</sub> |  | 2.2<br><sub>1,0,2,3,0</sub> |  | 0.8<br><sub>0,0,1,1,2</sub> |  | 0.4 | 0.2 | 1.1 | 10.4 |
| Gabe Vincent | 96% | 13.6<br><sub>17,15,16,11,13</sub> | 4.4<br><sub>0,0,8,0,5</sub> |  | 1.0<br><sub>0,4,0,0,2</sub> |  | 1.2<br><sub>3,1,2,2,1</sub> |  | 0.5<br><sub>0,0,1,0,1</sub> |  | 0.5 | 0.1 | 0.6 | 6.7 |
| Dylan Cardwell | 72% | 9.2<br><sub>-,5,4,-,5</sub> | 2.1<br><sub>-,2,0,-,0</sub> |  | 3.1<br><sub>-,0,1,-,4</sub> |  | 0.5<br><sub>-,0,0,-,0</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.6 | 0.5 | 5.8 |
| Jonathan Mogbo | 52% | 9.1<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 4.6 |
| Sean Pedulla | 16% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.8 |
| Daeqwon Plowden | 64% | 8.0<br><sub>-,2,7,-,2</sub> | 2.8<br><sub>-,5,3,-,0</sub> |  | 0.9<br><sub>-,1,0,-,0</sub> |  | 0.4<br><sub>-,0,1,-,0</sub> |  | 0.2<br><sub>-,0,1,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.1 |
| Alex Karaban | 52% | 6.6<br><sub>-,-,3,-,-</sub> | 0.9<br><sub>-,-,0,-,-</sub> |  | 1.1<br><sub>-,-,1,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.3 |

</details>

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Desmond Bane | 99% | 35.4<br><sub>36,28,31,37,35</sub> | 22.6<br><sub>20,18,22,12,22</sub> | 19.5 · –<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>4,3,3,5,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>4,4,3,4,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 4.0<br><sub>4,4,7,2,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.5 | 1.9 | 30.8 |
| Tristan da Silva | 98% | 34.3<br><sub>32,33,25,33,36</sub> | 16.0<br><sub>15,17,7,12,17</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>3,5,1,4,4</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 2.3<br><sub>2,5,0,1,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 2.9<br><sub>5,3,1,3,3</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.3 | 1.3 | 22.8 |
| Wendell Carter Jr. | 99% | 33.0<br><sub>31,26,21,-,35</sub> | 13.0<br><sub>6,7,11,-,7</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 9.2<br><sub>10,7,8,-,10</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>1,0,0,-,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.9<br><sub>0,1,3,-,1</sub> |  | 0.9 | 0.9 | 1.5 | 24.2 |
| Anthony Black | 99% | 32.1<br><sub>30,31,31,33,26</sub> | 15.1<br><sub>10,26,7,9,4</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>8,3,3,5,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 5.1<br><sub>6,8,1,5,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>2,5,0,1,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.7 | 0.8 | 2.0 | 24.9 |
| Jalen Suggs | 99% | 32.0<br><sub>27,31,26,36,32</sub> | 18.0<br><sub>22,26,11,45,21</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>5,10,3,7,9</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>4,7,7,7,3</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>5,3,1,3,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.8 | 0.6 | 3.0 | 29.2 |
| Nikola Vucevic | 93% | 25.9<br><sub>11,13,12,33,31</sub> | 10.5<br><sub>0,4,13,6,3</sub> | 11.5 · –<br><sub>o 45% · u 55%</sub> | 7.7<br><sub>5,5,6,11,9</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>1,2,2,2,6</sub> |  | 1.0<br><sub>0,0,1,0,1</sub> |  | 0.5 | 0.6 | 1.0 | 20.8 |
| Kevin Porter Jr. | 91% | 23.6<br><sub>17,21,21,18,23</sub> | 12.7<br><sub>14,10,15,4,13</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>1,5,4,1,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 4.4<br><sub>2,0,6,1,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 0.8<br><sub>0,2,2,0,0</sub> |  | 1.4 | 0.3 | 1.9 | 21.0 |
| Jevon Carter | 71% | 15.6<br><sub>6,12,19,17,-</sub> | 5.8<br><sub>3,2,9,2,-</sub> |  | 1.6<br><sub>0,1,0,0,-</sub> |  | 1.8<br><sub>1,3,3,1,-</sub> |  | 0.9<br><sub>0,0,2,0,-</sub> |  | 0.7 | 0.2 | 0.5 | 9.1 |
| Jamal Cain | 52% | 13.5<br><sub>2,4,7,-,-</sub> | 5.1<br><sub>0,3,1,-,-</sub> |  | 2.5<br><sub>0,1,0,-,-</sub> |  | 0.6<br><sub>0,0,0,-,-</sub> |  | 0.5<br><sub>0,1,0,-,-</sub> |  | 0.4 | 0.2 | 0.6 | 8.2 |
| Jase Richardson | 52% | 12.4<br><sub>2,4,8,-,-</sub> | 4.6<br><sub>4,4,4,-,-</sub> |  | 1.4<br><sub>0,0,2,-,-</sub> |  | 1.4<br><sub>0,0,2,-,-</sub> |  | 0.3<br><sub>0,0,0,-,-</sub> |  | 0.6 | 0.2 | 0.5 | 7.4 |
| Alex Morales | 52% | 9.5<br><sub>-,4,4,-,-</sub> | 2.0<br><sub>-,0,0,-,-</sub> |  | 1.6<br><sub>-,1,0,-,-</sub> |  | 0.8<br><sub>-,0,1,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.3 |
| Colin Castleton | 48% | 7.8<br><sub>-,4,3,-,-</sub> | 2.7<br><sub>-,0,3,-,-</sub> |  | 2.4<br><sub>-,1,1,-,-</sub> |  | 0.5<br><sub>-,0,0,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 5.6 |

</details>

<details><summary>if Keegan Murray plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Desmond Bane (ORL) | 99% | 35.4<br><sub>36,28,31,37,35</sub> | 22.6<br><sub>20,18,22,12,22</sub> | 19.5 · –<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>4,3,3,5,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 4.0<br><sub>4,4,3,4,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>4,4,7,2,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.5 | 1.9 | 30.7 |
| Tristan da Silva (ORL) | 98% | 34.3<br><sub>32,33,25,33,36</sub> | 15.9<br><sub>15,17,7,12,17</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>3,5,1,4,4</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 2.3<br><sub>2,5,0,1,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 3.0<br><sub>5,3,1,3,3</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.3 | 1.3 | 22.7 |
| Wendell Carter Jr. (ORL) | 99% | 33.1<br><sub>31,26,21,-,35</sub> | 13.0<br><sub>6,7,11,-,7</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 9.2<br><sub>10,7,8,-,10</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>1,0,0,-,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.9<br><sub>0,1,3,-,1</sub> |  | 1.0 | 0.9 | 1.5 | 24.3 |
| Jalen Suggs (ORL) | 99% | 32.1<br><sub>27,31,26,36,32</sub> | 18.1<br><sub>22,26,11,45,21</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 5.4<br><sub>5,10,3,7,9</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>4,7,7,7,3</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>5,3,1,3,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.8 | 0.6 | 3.0 | 29.3 |
| Anthony Black (ORL) | 99% | 32.0<br><sub>30,31,31,33,26</sub> | 15.0<br><sub>10,26,7,9,4</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>8,3,3,5,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 5.0<br><sub>6,8,1,5,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>2,5,0,1,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.7 | 0.8 | 2.0 | 24.8 |
| Nikola Vucevic (ORL) | 93% | 25.9<br><sub>11,13,12,33,31</sub> | 10.5<br><sub>0,4,13,6,3</sub> | 11.5 · –<br><sub>o 45% · u 55%</sub> | 7.7<br><sub>5,5,6,11,9</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>1,2,2,2,6</sub> |  | 1.0<br><sub>0,0,1,0,1</sub> |  | 0.5 | 0.6 | 1.0 | 20.9 |
| Kevin Porter Jr. (ORL) | 91% | 23.6<br><sub>17,21,21,18,23</sub> | 12.8<br><sub>14,10,15,4,13</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>1,5,4,1,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 4.4<br><sub>2,0,6,1,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 0.8<br><sub>0,2,2,0,0</sub> |  | 1.4 | 0.3 | 1.9 | 21.1 |
| Jevon Carter (ORL) | 71% | 15.7<br><sub>6,12,19,17,-</sub> | 5.8<br><sub>3,2,9,2,-</sub> |  | 1.6<br><sub>0,1,0,0,-</sub> |  | 1.8<br><sub>1,3,3,1,-</sub> |  | 1.0<br><sub>0,0,2,0,-</sub> |  | 0.7 | 0.2 | 0.5 | 9.2 |
| Jamal Cain (ORL) | 52% | 13.4<br><sub>2,4,7,-,-</sub> | 5.0<br><sub>0,3,1,-,-</sub> |  | 2.4<br><sub>0,1,0,-,-</sub> |  | 0.6<br><sub>0,0,0,-,-</sub> |  | 0.5<br><sub>0,1,0,-,-</sub> |  | 0.4 | 0.2 | 0.6 | 8.1 |
| Jase Richardson (ORL) | 52% | 12.5<br><sub>2,4,8,-,-</sub> | 4.6<br><sub>4,4,4,-,-</sub> |  | 1.4<br><sub>0,0,2,-,-</sub> |  | 1.4<br><sub>0,0,2,-,-</sub> |  | 0.3<br><sub>0,0,0,-,-</sub> |  | 0.6 | 0.2 | 0.5 | 7.5 |
| Alex Morales (ORL) | 52% | 9.5<br><sub>-,4,4,-,-</sub> | 2.0<br><sub>-,0,0,-,-</sub> |  | 1.6<br><sub>-,1,0,-,-</sub> |  | 0.8<br><sub>-,0,1,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.4 |
| Colin Castleton (ORL) | 48% | 7.8<br><sub>-,4,3,-,-</sub> | 2.7<br><sub>-,0,3,-,-</sub> |  | 2.4<br><sub>-,1,1,-,-</sub> |  | 0.5<br><sub>-,0,0,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 5.6 |
| Darius Acuff Jr. (SAC) | 99% | 33.6<br><sub>41,38,34,37,33</sub> | 20.5<br><sub>29,36,10,20,25</sub> | 23.5 · –<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>8,5,3,3,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 6.5<br><sub>7,5,7,11,13</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>4,7,0,1,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.3 | 2.8 | 30.2 |
| De'Andre Hunter (SAC) | 98% | 31.1<br><sub>37,34,33,36,38</sub> | 12.6<br><sub>25,14,14,12,18</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>4,2,7,6,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>1,1,1,3,3</sub> |  | 1.6<br><sub>3,3,4,2,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.9 | 0.2 | 1.5 | 18.6 |
| Zach LaVine (SAC) | 96% | 28.8<br><sub>-,32,29,27,34</sub> | 15.4<br><sub>-,20,14,24,19</sub> | 17.5 · –<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>-,8,3,2,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>-,3,2,0,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.0<br><sub>-,3,4,5,3</sub> |  | 0.8 | 0.3 | 1.8 | 20.5 |
| Domantas Sabonis (SAC) | 99% | 27.7<br><sub>29,19,21,37,36</sub> | 12.5<br><sub>5,6,12,22,20</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 10.7<br><sub>13,7,10,19,15</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>1,1,2,3,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.3 | 2.3 | 26.8 |
| Keegan Murray (SAC) | 100% | 25.6<br><sub>38,-,12,-,-</sub> | 9.1<br><sub>15,-,0,-,-</sub> | 10.5 · – | 4.0<br><sub>9,-,0,-,-</sub> | 4.5 | 1.3<br><sub>2,-,0,-,-</sub> |  | 1.0<br><sub>2,-,0,-,-</sub> | 1.5 | 0.7 | 0.7 | 0.9 | 14.3 |
| Precious Achiuwa (SAC) | 99% | 23.1<br><sub>20,25,17,37,34</sub> | 9.2<br><sub>9,8,12,21,8</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>7,6,8,11,5</sub> | 7.5<br><sub>o 41% · u 59%</sub> | 1.1<br><sub>1,0,1,2,1</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.8 | 0.7 | 1.0 | 16.1 |
| Maxime Raynaud (SAC) | 98% | 15.9<br><sub>19,24,23,11,12</sub> | 7.3<br><sub>11,16,10,6,4</sub> |  | 4.2<br><sub>3,6,9,4,4</sub> |  | 1.1<br><sub>2,5,0,2,1</sub> |  | 0.2<br><sub>0,2,0,0,0</sub> |  | 0.4 | 0.3 | 1.0 | 12.7 |
| Emanuel Sharp (SAC) | 99% | 13.5<br><sub>11,19,19,13,13</sub> | 3.9<br><sub>9,2,7,3,2</sub> |  | 1.2<br><sub>1,1,1,4,2</sub> |  | 0.7<br><sub>0,1,1,0,2</sub> |  | 0.4<br><sub>1,0,1,1,0</sub> |  | 0.6 | 0.2 | 0.5 | 5.9 |
| Malik Monk (SAC) | 84% | 13.2<br><sub>12,8,19,11,10</sub> | 6.3<br><sub>4,0,12,7,6</sub> |  | 1.2<br><sub>1,0,2,2,0</sub> |  | 2.0<br><sub>1,0,2,3,0</sub> |  | 0.7<br><sub>0,0,1,1,2</sub> |  | 0.4 | 0.2 | 1.0 | 9.6 |
| Leaky Black (SAC) | 98% | 12.5<br><sub>15,19,3,20,12</sub> | 2.7<br><sub>2,1,0,8,0</sub> |  | 2.0<br><sub>2,4,1,4,3</sub> |  | 0.9<br><sub>0,4,1,1,0</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.4 | 0.4 | 5.6 |
| Gabe Vincent (SAC) | 96% | 12.3<br><sub>17,15,16,11,13</sub> | 4.2<br><sub>0,0,8,0,5</sub> |  | 0.9<br><sub>0,4,0,0,2</sub> |  | 1.2<br><sub>3,1,2,2,1</sub> |  | 0.5<br><sub>0,0,1,0,1</sub> |  | 0.4 | 0.1 | 0.5 | 6.3 |
| Sean Pedulla (SAC) | 16% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Dylan Cardwell (SAC) | 72% | 7.8<br><sub>-,5,4,-,5</sub> | 2.1<br><sub>-,2,0,-,0</sub> |  | 2.7<br><sub>-,0,1,-,4</sub> |  | 0.5<br><sub>-,0,0,-,0</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.5 | 0.4 | 5.2 |
| Jonathan Mogbo (SAC) | 52% | 7.3<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 3.8 |
| Daeqwon Plowden (SAC) | 64% | 6.9<br><sub>-,2,7,-,2</sub> | 2.6<br><sub>-,5,3,-,0</sub> |  | 0.8<br><sub>-,1,0,-,0</sub> |  | 0.3<br><sub>-,0,1,-,0</sub> |  | 0.2<br><sub>-,0,1,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |
| Alex Karaban (SAC) | 52% | 6.0<br><sub>-,-,3,-,-</sub> | 0.9<br><sub>-,-,0,-,-</sub> |  | 1.0<br><sub>-,-,1,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.2 |

</details>


### POR @ BKN
Out: Nolan Traore (BKN), Vit Krejci (POR), Damian Lillard (POR), Shaedon Sharpe (POR), Chris Youngblood (POR)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.6–109.5 | POR 59% | 1.70 / 2.42 | BKN +3.5 | 221.5 | BKN +7.5 covers 62%; o220.5 53% |
| Expected (weighted by chance each plays) | 113.5–109.6 | POR 61% | 1.64 / 2.56 | BKN +4.5 | 223.5 | BKN +7.5 covers 60%; o220.5 56% |
| if Jrue Holiday plays | 114.2–109.8 | POR 62% | 1.60 / 2.65 | BKN +4.5 | 223.5 | BKN +7.5 covers 59%; o220.5 57% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jrue Holiday (POR) | Questionable | 55% | 29.7 | 13.7 | 4.2 | 5.2 | 2.1 | 1.2 | 0.2 | 2.4 | 23.1 | full tables below |

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Toumani Camara | 99% | 35.4<br><sub>32,37,35,37,39</sub> | 14.8<br><sub>17,20,13,18,23</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>4,4,4,6,3</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>3,2,2,0,2</sub> |  | 2.6<br><sub>4,4,3,6,7</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.3 | 0.6 | 1.7 | 21.5 |
| Deni Avdija | 96% | 35.2<br><sub>33,35,37,36,40</sub> | 26.6<br><sub>27,25,25,22,16</sub> | 24.5 · –<br><sub>o 49% · u 51%</sub> | 7.2<br><sub>9,8,3,10,12</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 7.1<br><sub>4,11,6,7,9</sub> | 5.5<br><sub>o 58% · u 42%</sub> | 2.2<br><sub>3,3,1,1,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.0 | 0.6 | 4.2 | 40.9 |
| Ja Morant | 91% | 34.9<br><sub>32,39,34,36,39</sub> | 23.8<br><sub>12,20,21,21,31</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>3,1,7,5,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 7.7<br><sub>0,7,4,13,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>0,2,1,1,4</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.3 | 3.8 | 35.2 |
| Donovan Clingan | 99% | 30.0<br><sub>27,31,27,30,31</sub> | 11.3<br><sub>6,10,13,9,4</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 11.1<br><sub>10,12,8,9,10</sub> | 11.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>3,3,3,3,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.7<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 53% · u 47%</sub> | 0.7 | 2.0 | 1.4 | 24.8 |
| Scoot Henderson | 99% | 29.9<br><sub>21,25,29,22,29</sub> | 15.5<br><sub>9,19,11,6,18</sub> |  | 3.1<br><sub>3,3,4,1,3</sub> |  | 3.5<br><sub>3,2,2,4,3</sub> |  | 2.0<br><sub>1,5,2,2,2</sub> |  | 1.0 | 0.3 | 2.4 | 22.1 |
| Sidy Cissoko | 99% | 26.3<br><sub>27,29,24,27,14</sub> | 7.7<br><sub>14,3,9,8,2</sub> |  | 3.5<br><sub>2,7,5,4,2</sub> |  | 2.0<br><sub>3,5,0,0,1</sub> |  | 1.0<br><sub>4,0,1,2,0</sub> |  | 1.0 | 0.4 | 1.1 | 13.2 |
| Jayson Kent | 88% | 21.1<br><sub>8,26,26,34,18</sub> | 7.2<br><sub>3,14,10,14,6</sub> |  | 2.8<br><sub>1,4,5,4,4</sub> |  | 0.7<br><sub>0,0,1,1,0</sub> |  | 1.3<br><sub>1,4,2,4,2</sub> |  | 0.7 | 0.1 | 0.9 | 10.7 |
| Robert Williams III | 91% | 18.5<br><sub>19,13,15,15,21</sub> | 6.2<br><sub>3,0,0,10,10</sub> |  | 6.7<br><sub>10,2,7,7,10</sub> |  | 1.0<br><sub>0,1,0,1,2</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.3 | 0.8 | 14.0 |
| Micah Potter | 58% | 10.0<br><sub>16,5,1,-,-</sub> | 3.6<br><sub>2,3,0,-,-</sub> |  | 2.7<br><sub>5,1,0,-,-</sub> |  | 0.6<br><sub>2,0,0,-,-</sub> |  | 0.3<br><sub>0,1,0,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 6.9 |
| Branden Carlson | 52% | 8.0<br><sub>5,-,8,-,-</sub> | 2.2<br><sub>0,-,3,-,-</sub> |  | 2.0<br><sub>2,-,1,-,-</sub> |  | 0.4<br><sub>1,-,1,-,-</sub> |  | 0.1<br><sub>0,-,1,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 4.6 |
| Yang Hansen | 48% | 7.2<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.7 | 4.7 |

</details>

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 31.5<br><sub>32,35,35,37,38</sub> | 19.9<br><sub>26,25,28,24,15</sub> | 22.5 · –<br><sub>o 45% · u 55%</sub> | 5.8<br><sub>8,11,5,9,8</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 3.8<br><sub>4,1,3,3,8</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 1.5<br><sub>2,3,2,3,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.2 | 3.1 | 29.5 |
| Trey Murphy III | 99% | 29.9<br><sub>34,-,33,35,33</sub> | 14.4<br><sub>12,-,19,13,22</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>4,-,5,5,0</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>3,-,3,2,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>2,-,4,3,5</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.6 | 0.4 | 1.4 | 20.9 |
| Mikel Brown Jr. | 99% | 25.6<br><sub>30,31,31,32,32</sub> | 13.5<br><sub>18,22,21,20,20</sub> | 17.5 · –<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>5,2,2,2,8</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>4,8,1,4,4</sub> | 4.5<br><sub>o 39% · u 61%</sub> | 1.8<br><sub>4,3,5,4,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.1 | 1.9 | 19.1 |
| Day'Ron Sharpe | 99% | 24.1<br><sub>27,27,34,27,27</sub> | 10.1<br><sub>13,5,9,9,11</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 7.6<br><sub>9,8,11,13,6</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>1,4,6,4,2</sub> | 4.5<br><sub>o 38% · u 62%</sub> | 0.3<br><sub>1,0,0,0,1</sub> |  | 1.3 | 0.9 | 1.6 | 21.0 |
| Danny Wolf | 98% | 20.6<br><sub>32,15,32,20,21</sub> | 7.6<br><sub>8,0,10,5,5</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>6,3,4,7,3</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 1.8<br><sub>4,0,2,2,1</sub> |  | 1.0<br><sub>2,0,2,1,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.5 | 1.1 | 13.9 |
| Egor Demin | 99% | 19.1<br><sub>17,27,21,-,25</sub> | 8.9<br><sub>10,19,16,-,17</sub> | 10.5 · –<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>0,4,0,-,6</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>4,3,2,-,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.2<br><sub>2,2,4,-,5</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.3 | 1.5 | 13.4 |
| Noah Clowney | 99% | 18.8<br><sub>28,38,19,27,9</sub> | 6.8<br><sub>9,21,3,6,0</sub> |  | 3.0<br><sub>3,4,3,7,1</sub> |  | 1.0<br><sub>2,1,0,3,0</sub> |  | 0.8<br><sub>2,2,1,1,0</sub> |  | 0.6 | 0.5 | 0.8 | 10.8 |
| Jordan Poole | 98% | 16.5<br><sub>8,23,16,20,16</sub> | 8.8<br><sub>3,10,8,8,3</sub> |  | 1.4<br><sub>1,1,2,2,1</sub> |  | 1.7<br><sub>2,2,0,0,1</sub> |  | 1.2<br><sub>1,2,2,2,1</sub> |  | 0.6 | 0.2 | 1.2 | 11.9 |
| Keon Ellis | 98% | 14.5<br><sub>10,23,4,21,18</sub> | 3.8<br><sub>0,0,2,6,3</sub> |  | 1.4<br><sub>1,2,0,2,0</sub> |  | 1.0<br><sub>0,2,0,4,0</sub> |  | 0.4<br><sub>0,0,0,2,0</sub> |  | 0.8 | 0.3 | 0.5 | 6.3 |
| Grant Nelson | 98% | 11.7<br><sub>-,21,14,15,9</sub> | 3.3<br><sub>-,6,2,4,4</sub> |  | 2.4<br><sub>-,2,6,3,1</sub> |  | 1.8<br><sub>-,0,4,3,1</sub> |  | 0.1<br><sub>-,0,0,1,0</sub> |  | 0.4 | 0.7 | 0.6 | 7.5 |
| Moritz Wagner | 98% | 11.7<br><sub>-,-,-,6,13</sub> | 6.7<br><sub>-,-,-,2,5</sub> |  | 2.7<br><sub>-,-,-,1,6</sub> |  | 1.1<br><sub>-,-,-,0,4</sub> |  | 0.5<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.2 | 0.8 | 10.5 |
| Ben Saraf | 48% | 8.9<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 1.0 | 6.1 |
| Josh Minott | 36% | 7.2<br><sub>8,-,-,-,-</sub> | 3.6<br><sub>3,-,-,-,-</sub> |  | 1.2<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>1,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.4 | 5.2 |
| Drake Powell | 52% | 7.0<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.2 |
| Chaney Johnson | 52% | 6.4<br><sub>9,1,-,-,-</sub> | 2.0<br><sub>3,0,-,-,-</sub> |  | 1.0<br><sub>1,0,-,-,-</sub> |  | 0.4<br><sub>1,0,-,-,-</sub> |  | 0.1<br><sub>1,0,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 3.5 |
| Tyler Bilodeau | 38% | 5.7<br><sub>5,-,-,-,-</sub> | 3.0<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>2,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 4.8 |
| Joshua Jefferson | 52% | 5.7<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.2 | 0.9 |

</details>

<details><summary>if Jrue Holiday plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle (BKN) | 99% | 31.6<br><sub>32,35,35,37,38</sub> | 20.0<br><sub>26,25,28,24,15</sub> | 22.5 · –<br><sub>o 45% · u 55%</sub> | 5.8<br><sub>8,11,5,9,8</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 3.8<br><sub>4,1,3,3,8</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 1.5<br><sub>2,3,2,3,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.2 | 3.1 | 29.6 |
| Trey Murphy III (BKN) | 99% | 29.9<br><sub>34,-,33,35,33</sub> | 14.4<br><sub>12,-,19,13,22</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>4,-,5,5,0</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>3,-,3,2,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>2,-,4,3,5</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.6 | 0.4 | 1.4 | 21.0 |
| Mikel Brown Jr. (BKN) | 99% | 25.5<br><sub>30,31,31,32,32</sub> | 13.5<br><sub>18,22,21,20,20</sub> | 17.5 · –<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>5,2,2,2,8</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>4,8,1,4,4</sub> | 4.5<br><sub>o 39% · u 61%</sub> | 1.8<br><sub>4,3,5,4,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.1 | 1.8 | 19.1 |
| Day'Ron Sharpe (BKN) | 99% | 24.1<br><sub>27,27,34,27,27</sub> | 10.1<br><sub>13,5,9,9,11</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 7.6<br><sub>9,8,11,13,6</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>1,4,6,4,2</sub> | 4.5<br><sub>o 38% · u 62%</sub> | 0.3<br><sub>1,0,0,0,1</sub> |  | 1.3 | 0.9 | 1.6 | 21.0 |
| Danny Wolf (BKN) | 98% | 20.7<br><sub>32,15,32,20,21</sub> | 7.5<br><sub>8,0,10,5,5</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>6,3,4,7,3</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 1.8<br><sub>4,0,2,2,1</sub> |  | 1.0<br><sub>2,0,2,1,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.5 | 1.1 | 13.9 |
| Egor Demin (BKN) | 99% | 19.3<br><sub>17,27,21,-,25</sub> | 8.9<br><sub>10,19,16,-,17</sub> | 10.5 · –<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>0,4,0,-,6</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>4,3,2,-,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.2<br><sub>2,2,4,-,5</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.3 | 1.5 | 13.4 |
| Noah Clowney (BKN) | 99% | 18.8<br><sub>28,38,19,27,9</sub> | 6.8<br><sub>9,21,3,6,0</sub> |  | 3.0<br><sub>3,4,3,7,1</sub> |  | 1.0<br><sub>2,1,0,3,0</sub> |  | 0.8<br><sub>2,2,1,1,0</sub> |  | 0.6 | 0.5 | 0.8 | 10.8 |
| Jordan Poole (BKN) | 98% | 16.4<br><sub>8,23,16,20,16</sub> | 8.9<br><sub>3,10,8,8,3</sub> |  | 1.4<br><sub>1,1,2,2,1</sub> |  | 1.7<br><sub>2,2,0,0,1</sub> |  | 1.2<br><sub>1,2,2,2,1</sub> |  | 0.6 | 0.2 | 1.2 | 11.9 |
| Keon Ellis (BKN) | 98% | 14.7<br><sub>10,23,4,21,18</sub> | 3.9<br><sub>0,0,2,6,3</sub> |  | 1.5<br><sub>1,2,0,2,0</sub> |  | 1.0<br><sub>0,2,0,4,0</sub> |  | 0.4<br><sub>0,0,0,2,0</sub> |  | 0.8 | 0.3 | 0.5 | 6.3 |
| Grant Nelson (BKN) | 98% | 11.6<br><sub>-,21,14,15,9</sub> | 3.3<br><sub>-,6,2,4,4</sub> |  | 2.4<br><sub>-,2,6,3,1</sub> |  | 1.7<br><sub>-,0,4,3,1</sub> |  | 0.1<br><sub>-,0,0,1,0</sub> |  | 0.4 | 0.7 | 0.6 | 7.5 |
| Moritz Wagner (BKN) | 98% | 11.6<br><sub>-,-,-,6,13</sub> | 6.7<br><sub>-,-,-,2,5</sub> |  | 2.7<br><sub>-,-,-,1,6</sub> |  | 1.1<br><sub>-,-,-,0,4</sub> |  | 0.5<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.2 | 0.8 | 10.5 |
| Ben Saraf (BKN) | 48% | 8.9<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 1.0 | 6.1 |
| Josh Minott (BKN) | 36% | 7.2<br><sub>8,-,-,-,-</sub> | 3.7<br><sub>3,-,-,-,-</sub> |  | 1.2<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>1,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.4 | 5.3 |
| Drake Powell (BKN) | 52% | 7.0<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.2 |
| Chaney Johnson (BKN) | 52% | 6.4<br><sub>9,1,-,-,-</sub> | 2.0<br><sub>3,0,-,-,-</sub> |  | 1.1<br><sub>1,0,-,-,-</sub> |  | 0.4<br><sub>1,0,-,-,-</sub> |  | 0.1<br><sub>1,0,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 3.5 |
| Joshua Jefferson (BKN) | 52% | 5.8<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.2 | 0.9 |
| Tyler Bilodeau (BKN) | 38% | 5.7<br><sub>5,-,-,-,-</sub> | 3.0<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>2,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 4.9 |
| Toumani Camara (POR) | 99% | 32.9<br><sub>32,37,35,37,39</sub> | 13.4<br><sub>17,20,13,18,23</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>4,4,4,6,3</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>3,2,2,0,2</sub> |  | 2.4<br><sub>4,4,3,6,7</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.5 | 1.5 | 19.7 |
| Deni Avdija (POR) | 96% | 32.5<br><sub>33,35,37,36,40</sub> | 24.3<br><sub>27,25,25,22,16</sub> | 24.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>9,8,3,10,12</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 6.2<br><sub>4,11,6,7,9</sub> | 5.5<br><sub>o 58% · u 42%</sub> | 2.0<br><sub>3,3,1,1,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.9 | 0.5 | 3.6 | 37.2 |
| Ja Morant (POR) | 91% | 31.7<br><sub>32,39,34,36,39</sub> | 21.1<br><sub>12,20,21,21,31</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>3,1,7,5,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 6.9<br><sub>0,7,4,13,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>0,2,1,1,4</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.3 | 3.3 | 31.4 |
| Jrue Holiday (POR) | 100% | 29.7<br><sub>-,-,-,-,34</sub> | 13.7<br><sub>-,-,-,-,9</sub> | 13.5 · – | 4.2<br><sub>-,-,-,-,9</sub> | 4.5 | 5.2<br><sub>-,-,-,-,6</sub> | 3.5 | 2.1<br><sub>-,-,-,-,1</sub> | 1.5 | 1.2 | 0.2 | 2.4 | 23.1 |
| Donovan Clingan (POR) | 99% | 27.9<br><sub>27,31,27,30,31</sub> | 10.7<br><sub>6,10,13,9,4</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 10.5<br><sub>10,12,8,9,10</sub> | 11.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>3,3,3,3,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.7<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 53% · u 47%</sub> | 0.7 | 1.8 | 1.2 | 23.3 |
| Scoot Henderson (POR) | 99% | 26.6<br><sub>21,25,29,22,29</sub> | 13.6<br><sub>9,19,11,6,18</sub> |  | 2.7<br><sub>3,3,4,1,3</sub> |  | 3.0<br><sub>3,2,2,4,3</sub> |  | 1.8<br><sub>1,5,2,2,2</sub> |  | 0.9 | 0.2 | 2.1 | 19.3 |
| Sidy Cissoko (POR) | 99% | 21.8<br><sub>27,29,24,27,14</sub> | 6.5<br><sub>14,3,9,8,2</sub> |  | 2.9<br><sub>2,7,5,4,2</sub> |  | 1.6<br><sub>3,5,0,0,1</sub> |  | 0.8<br><sub>4,0,1,2,0</sub> |  | 0.8 | 0.3 | 0.8 | 11.0 |
| Jayson Kent (POR) | 88% | 17.7<br><sub>8,26,26,34,18</sub> | 6.4<br><sub>3,14,10,14,6</sub> |  | 2.4<br><sub>1,4,5,4,4</sub> |  | 0.7<br><sub>0,0,1,1,0</sub> |  | 1.1<br><sub>1,4,2,4,2</sub> |  | 0.6 | 0.1 | 0.7 | 9.4 |
| Robert Williams III (POR) | 91% | 17.3<br><sub>19,13,15,15,21</sub> | 6.0<br><sub>3,0,0,10,10</sub> |  | 6.5<br><sub>10,2,7,7,10</sub> |  | 1.0<br><sub>0,1,0,1,2</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.2 | 0.8 | 13.5 |
| Micah Potter (POR) | 58% | 7.2<br><sub>16,5,1,-,-</sub> | 2.6<br><sub>2,3,0,-,-</sub> |  | 2.0<br><sub>5,1,0,-,-</sub> |  | 0.5<br><sub>2,0,0,-,-</sub> |  | 0.2<br><sub>0,1,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.1 |
| Branden Carlson (POR) | 52% | 6.2<br><sub>5,-,8,-,-</sub> | 1.8<br><sub>0,-,3,-,-</sub> |  | 1.6<br><sub>2,-,1,-,-</sub> |  | 0.3<br><sub>1,-,1,-,-</sub> |  | 0.1<br><sub>0,-,1,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 3.7 |
| Yang Hansen (POR) | 48% | 6.1<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.6 | 4.0 |

</details>


### CHI @ MIA
Out: Tobe Awaka (CHI), Jaylin Sellers (CHI), Jalen Smith (CHI), Caleb Wilson (CHI)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 115.2–122.1 | CHI 31% | 3.18 / 1.46 | MIA -6.5 | 237.5 | MIA -7.5 covers 48%; o235.5 54% |
| Expected (weighted by chance each plays) | 115.1–122.8 | CHI 30% | 3.39 / 1.42 | MIA -7.5 | 238.5 | MIA -7.5 covers 50%; o235.5 55% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Wiggins (MIA) | Day-To-Day | 70% | 18.3 | 7.5 | 2.5 | 1.3 | 0.9 | 0.7 | 0.6 | 0.8 | 11.3 | small |
| Noa Essengue (CHI) | Questionable | 55% | 12.0 | 5.0 | 2.5 | 0.6 | 0.5 | 0.4 | 0.2 | 0.7 | 8.1 | small |

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Norman Powell | 99% | 31.1<br><sub>-,34,25,31,26</sub> | 22.3<br><sub>-,34,14,24,16</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>-,3,2,1,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>-,2,2,1,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.5<br><sub>-,5,2,4,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.2 | 2.1 | 28.1 |
| Josh Giddey | 99% | 29.9<br><sub>26,30,26,33,24</sub> | 13.6<br><sub>9,14,9,13,2</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>3,8,10,10,4</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 8.8<br><sub>11,7,6,10,6</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 1.5<br><sub>1,2,1,1,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.5 | 2.9 | 29.5 |
| Matas Buzelis | 99% | 29.5<br><sub>37,22,28,25,25</sub> | 17.7<br><sub>18,12,19,12,19</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>8,5,3,2,3</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>2,0,4,1,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>3,0,3,3,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.6 | 1.2 | 2.1 | 24.9 |
| Isaac Okoro | 99% | 29.0<br><sub>28,27,26,35,24</sub> | 9.8<br><sub>18,12,15,14,2</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>7,4,2,1,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>2,2,1,5,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.1<br><sub>3,0,2,3,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.4 | 1.0 | 15.2 |
| Patrick Williams | 98% | 23.3<br><sub>16,22,21,25,27</sub> | 8.2<br><sub>3,10,11,5,8</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>0,5,3,3,6</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>2,0,0,3,5</sub> |  | 1.1<br><sub>1,2,2,1,2</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.8 | 0.5 | 1.1 | 13.6 |
| Nic Claxton | 92% | 21.8<br><sub>24,25,18,20,22</sub> | 7.7<br><sub>15,6,6,8,6</sub> | 9.5 · –<br><sub>o 45% · u 55%</sub> | 5.4<br><sub>5,6,5,4,4</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>0,3,1,1,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.8 | 1.0 | 14.7 |
| Tre Jones | 99% | 21.7<br><sub>25,18,17,19,21</sub> | 13.8<br><sub>11,13,13,15,23</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>0,3,0,3,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 4.9<br><sub>5,4,11,4,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 0.4<br><sub>0,0,0,0,1</sub> |  | 0.9 | 0.2 | 1.5 | 21.2 |
| Buddy Hield | 98% | 19.7<br><sub>18,13,16,20,18</sub> | 9.9<br><sub>14,6,16,7,3</sub> |  | 3.1<br><sub>3,2,5,4,4</sub> |  | 1.8<br><sub>1,1,3,4,3</sub> |  | 1.8<br><sub>4,2,4,1,1</sub> |  | 0.8 | 0.2 | 1.0 | 14.8 |
| Leonard Miller | 58% | 16.2<br><sub>-,-,7,-,21</sub> | 7.5<br><sub>-,-,7,-,15</sub> |  | 4.0<br><sub>-,-,3,-,4</sub> |  | 1.1<br><sub>-,-,0,-,2</sub> |  | 0.7<br><sub>-,-,0,-,1</sub> |  | 0.4 | 0.4 | 0.8 | 12.6 |
| Zach Collins | 52% | 14.9<br><sub>-,-,6,-,16</sub> | 5.8<br><sub>-,-,2,-,6</sub> |  | 3.9<br><sub>-,-,5,-,1</sub> |  | 1.4<br><sub>-,-,0,-,0</sub> |  | 0.5<br><sub>-,-,0,-,2</sub> |  | 0.3 | 0.4 | 0.9 | 11.2 |
| Jordan Hawkins | 91% | 14.5<br><sub>28,-,-,4,10</sub> | 6.7<br><sub>19,-,-,0,4</sub> |  | 1.7<br><sub>1,-,-,1,0</sub> |  | 1.0<br><sub>0,-,-,0,1</sub> |  | 0.9<br><sub>3,-,-,0,0</sub> |  | 0.4 | 0.2 | 0.6 | 9.4 |
| Dailyn Swain | 63% | 9.7<br><sub>-,-,13,-,8</sub> | 3.7<br><sub>-,-,2,-,3</sub> |  | 1.3<br><sub>-,-,3,-,0</sub> |  | 1.4<br><sub>-,-,5,-,1</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.1 | 0.6 | 6.5 |

</details>

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bam Adebayo | 99% | 35.7<br><sub>31,35,38,36,34</sub> | 22.0<br><sub>11,30,30,18,30</sub> | 19.5 · –<br><sub>o 53% · u 47%</sub> | 9.9<br><sub>14,7,5,10,15</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>2,1,1,4,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>0,2,2,2,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.5 | 0.8 | 1.8 | 35.6 |
| Davion Mitchell | 84% | 35.7<br><sub>38,35,37,-,32</sub> | 14.3<br><sub>15,10,16,-,9</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>1,4,6,-,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 9.1<br><sub>7,14,10,-,9</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>1,2,1,-,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.3 | 0.3 | 2.2 | 26.4 |
| Giannis Antetokounmpo | 91% | 34.3<br><sub>33,33,34,32,33</sub> | 30.7<br><sub>23,28,12,30,33</sub> | 28.5 · –<br><sub>o 51% · u 49%</sub> | 13.0<br><sub>16,13,20,14,10</sub> | 12.5<br><sub>o 50% · u 50%</sub> | 6.1<br><sub>7,10,3,6,6</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 0.5<br><sub>1,0,0,0,1</sub> |  | 1.1 | 1.4 | 3.0 | 49.8 |
| Pelle Larsson | 98% | 29.0<br><sub>-,28,30,26,30</sub> | 11.2<br><sub>-,7,8,18,8</sub> | 11.5 · –<br><sub>o 45% · u 55%</sub> | 3.4<br><sub>-,2,4,3,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.1<br><sub>-,3,5,3,0</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.0<br><sub>-,0,2,1,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.1 | 0.3 | 1.6 | 17.6 |
| Klay Thompson | 98% | 26.2<br><sub>22,28,22,27,27</sub> | 13.4<br><sub>15,14,11,14,11</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>1,3,2,4,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.9<br><sub>0,3,2,1,1</sub> |  | 2.5<br><sub>3,4,3,4,3</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 0.6 | 0.6 | 0.9 | 17.7 |
| Ryan Conwell | 98% | 23.2<br><sub>28,20,27,20,24</sub> | 9.1<br><sub>17,9,14,9,3</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>4,0,0,2,0</sub> |  | 1.4<br><sub>0,2,1,3,0</sub> |  | 1.5<br><sub>4,2,4,3,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.2 | 1.0 | 12.6 |
| Nikola Jovic | 88% | 18.6<br><sub>17,16,9,23,25</sub> | 7.1<br><sub>6,15,6,5,15</sub> |  | 3.4<br><sub>4,2,0,5,4</sub> |  | 2.4<br><sub>1,0,1,4,5</sub> |  | 0.9<br><sub>2,4,2,1,3</sub> |  | 0.5 | 0.4 | 0.9 | 12.8 |
| Bobby Portis | 99% | 17.5<br><sub>15,15,16,14,19</sub> | 8.0<br><sub>12,3,6,2,6</sub> |  | 5.0<br><sub>7,4,4,2,9</sub> |  | 0.9<br><sub>0,0,1,2,1</sub> |  | 1.0<br><sub>4,1,2,0,1</sub> |  | 0.6 | 0.3 | 0.6 | 13.9 |
| Tim Hardaway Jr. | 52% | 13.4<br><sub>-,-,-,19,16</sub> | 5.6<br><sub>-,-,-,14,4</sub> |  | 1.5<br><sub>-,-,-,5,2</sub> |  | 0.7<br><sub>-,-,-,1,1</sub> |  | 0.8<br><sub>-,-,-,2,0</sub> |  | 0.3 | 0.1 | 0.4 | 7.8 |
| Dru Smith | 63% | 12.8<br><sub>10,13,10,26,-</sub> | 3.4<br><sub>0,3,0,4,-</sub> |  | 1.8<br><sub>1,2,1,2,-</sub> |  | 2.0<br><sub>0,0,4,4,-</sub> |  | 0.2<br><sub>0,1,0,0,-</sub> |  | 1.2 | 0.2 | 0.6 | 7.1 |
| Myron Gardner | 58% | 12.1<br><sub>27,-,-,13,-</sub> | 3.8<br><sub>0,-,-,3,-</sub> |  | 2.7<br><sub>7,-,-,2,-</sub> |  | 0.9<br><sub>3,-,-,1,-</sub> |  | 0.4<br><sub>0,-,-,1,-</sub> |  | 0.4 | 0.3 | 0.5 | 7.4 |
| Simone Fontecchio | 48% | 10.9<br><sub>-,-,-,2,-</sub> | 5.1<br><sub>-,-,-,0,-</sub> |  | 1.9<br><sub>-,-,-,0,-</sub> |  | 0.8<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.1 | 0.4 | 7.9 |
| Keshad Johnson | 52% | 7.3<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.3 | 5.2 |
| Vladislav Goldin | 38% | 6.2<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.6 | 0.4 | 4.6 |
| Nick Richards | 47% | 6.2<br><sub>-,-,-,1,-</sub> | 2.5<br><sub>-,-,-,0,-</sub> |  | 2.3<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.1 | 0.3 | 0.4 | 5.0 |
| Tre Donaldson | 43% | 5.7<br><sub>-,-,-,2,-</sub> | 2.8<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.5 |

</details>


### PHX @ MIN
Out: Joan Beringer (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN), Collin Gillespie (PHX), Mark Williams (PHX)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.0–116.1 | PHX 33% | 3.00 / 1.50 | MIN -6.5 | 226.5 | MIN -8.5 covers 43%; o221.5 60% |
| Expected (weighted by chance each plays) | 110.1–117.3 | PHX 32% | 3.17 / 1.46 | MIN -7.5 | 227.5 | MIN -8.5 covers 46%; o221.5 62% |
| if Terrence Shannon Jr. plays | 109.8–117.7 | PHX 29% | 3.42 / 1.41 | MIN -7.5 | 227.5 | MIN -8.5 covers 48%; o221.5 62% |
| if Bones Hyland plays | 109.8–117.9 | PHX 29% | 3.48 / 1.40 | MIN -8.5 | 227.5 | MIN -8.5 covers 49%; o221.5 63% |
| if Dillon Brooks plays | 110.9–115.5 | PHX 37% | 2.71 / 1.58 | MIN -4.5 | 226.5 | MIN -8.5 covers 39%; o221.5 60% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Terrence Shannon Jr. (MIN) | Questionable | 55% | 24.6 | 13.9 | 2.9 | 2.5 | 1.4 | 0.7 | 0.1 | 1.5 | 19.4 | full tables below |
| Bones Hyland (MIN) | Questionable | 55% | 23.5 | 15.6 | 2.9 | 4.0 | 2.6 | 0.9 | 0.3 | 1.7 | 22.4 | full tables below |
| Dillon Brooks (PHX) | Day-To-Day | 70% | 29.5 | 16.5 | 3.4 | 1.9 | 1.8 | 0.8 | 0.2 | 1.7 | 21.8 | full tables below |

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 36.5<br><sub>36,33,36,36,39</sub> | 29.6<br><sub>22,33,40,34,35</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>0,1,4,7,9</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 5.5<br><sub>3,2,4,6,5</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>1,4,2,6,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.3 | 3.1 | 38.9 |
| Miles Bridges | 99% | 32.6<br><sub>29,33,25,34,38</sub> | 16.2<br><sub>26,19,12,26,19</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 6.5<br><sub>6,8,5,5,6</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.9<br><sub>2,2,3,2,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>2,2,3,3,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.5 | 1.6 | 25.5 |
| Dejounte Murray | 99% | 30.1<br><sub>20,18,25,27,32</sub> | 15.1<br><sub>8,11,7,9,15</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>6,2,4,4,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.5<br><sub>4,1,1,3,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>0,1,1,1,1</sub> | 0.5<br><sub>o 68% · u 32%</sub> | 1.2 | 0.3 | 2.7 | 24.4 |
| Oso Ighodaro | 99% | 25.3<br><sub>14,21,25,16,25</sub> | 6.7<br><sub>2,4,4,2,6</sub> |  | 5.5<br><sub>2,7,4,3,7</sub> |  | 2.8<br><sub>1,2,5,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.4 | 15.1 |
| Jordan Goodwin | 99% | 24.7<br><sub>22,17,30,24,20</sub> | 8.6<br><sub>10,0,6,6,12</sub> |  | 4.9<br><sub>2,3,8,3,2</sub> |  | 2.6<br><sub>2,3,7,1,2</sub> |  | 1.3<br><sub>2,0,2,0,4</sub> |  | 1.3 | 0.3 | 1.0 | 16.1 |
| Khaman Maluach | 99% | 24.4<br><sub>19,24,21,31,22</sub> | 9.0<br><sub>0,12,15,14,4</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 7.5<br><sub>5,10,7,12,6</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 1.0<br><sub>0,3,0,1,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 12% · u 88%</sub> | 0.5 | 1.2 | 1.4 | 17.5 |
| Ryan Dunn | 99% | 22.1<br><sub>19,24,16,24,20</sub> | 5.3<br><sub>0,4,2,5,2</sub> |  | 4.7<br><sub>2,3,4,7,6</sub> |  | 1.4<br><sub>2,0,2,1,2</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.8 | 0.4 | 0.7 | 11.4 |
| Luke Kennard | 99% | 19.6<br><sub>-,-,-,-,14</sub> | 7.0<br><sub>-,-,-,-,2</sub> |  | 2.2<br><sub>-,-,-,-,2</sub> |  | 1.6<br><sub>-,-,-,-,0</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.1 | 0.7 | 10.8 |
| Jamaree Bouyea | 86% | 17.9<br><sub>3,3,23,21,16</sub> | 6.7<br><sub>7,0,6,10,5</sub> |  | 2.2<br><sub>0,1,5,1,0</sub> |  | 2.6<br><sub>1,2,4,5,0</sub> |  | 0.4<br><sub>0,0,0,1,1</sub> |  | 0.7 | 0.4 | 1.0 | 11.5 |
| Rasheer Fleming | 86% | 14.7<br><sub>3,3,2,18,14</sub> | 5.0<br><sub>2,0,0,7,5</sub> |  | 2.5<br><sub>0,0,0,4,4</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.6<br><sub>0,0,0,1,1</sub> |  | 0.5 | 0.4 | 0.7 | 8.0 |
| Pat Spencer | 52% | 8.4<br><sub>3,-,2,-,-</sub> | 3.0<br><sub>0,-,0,-,-</sub> |  | 1.1<br><sub>0,-,1,-,-</sub> |  | 1.3<br><sub>1,-,0,-,-</sub> |  | 0.2<br><sub>0,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.3 |
| Drew Timme | 80% | 8.4<br><sub>-,3,-,-,-</sub> | 3.1<br><sub>-,0,-,-,-</sub> |  | 1.5<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.2 |
| Duop Reath | 52% | 7.9<br><sub>-,-,2,-,-</sub> | 3.1<br><sub>-,-,0,-,-</sub> |  | 1.7<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 5.1 |

</details>

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 99% | 37.9<br><sub>35,36,36,42,39</sub> | 21.6<br><sub>21,23,18,28,16</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>5,2,4,10,4</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 4.8<br><sub>2,8,2,3,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>1,4,2,1,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.3 | 0.4 | 2.4 | 31.1 |
| Jaden McDaniels | 91% | 37.3<br><sub>39,30,39,39,39</sub> | 19.2<br><sub>7,11,21,15,24</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 6.5<br><sub>5,4,13,5,8</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 4.3<br><sub>7,4,7,4,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>0,1,2,1,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.5 | 1.0 | 2.5 | 30.0 |
| Jonathan Kuminga | 98% | 35.6<br><sub>28,35,29,34,37</sub> | 17.6<br><sub>9,25,7,18,20</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 6.0<br><sub>4,6,3,5,7</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>2,2,1,2,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>1,5,1,3,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.6 | 2.2 | 26.4 |
| LaMelo Ball | 99% | 34.1<br><sub>-,-,30,39,32</sub> | 24.6<br><sub>-,-,29,22,28</sub> | 21.5 · –<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>-,-,4,5,3</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 7.8<br><sub>-,-,7,17,8</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 4.0<br><sub>-,-,7,5,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.5 | 0.2 | 3.4 | 37.6 |
| Rudy Gobert | 91% | 33.7<br><sub>36,35,36,18,40</sub> | 11.9<br><sub>11,12,9,5,13</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 11.5<br><sub>13,9,12,5,10</sub> | 11.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>1,6,2,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.4 | 1.4 | 25.8 |
| Trey Lyles | 99% | 24.2<br><sub>23,29,18,26,17</sub> | 8.4<br><sub>10,2,11,21,2</sub> |  | 5.4<br><sub>7,6,4,7,4</sub> |  | 1.4<br><sub>1,0,0,2,4</sub> |  | 1.2<br><sub>2,0,2,4,0</sub> |  | 0.7 | 0.4 | 0.9 | 15.3 |
| Jaylen Clark | 86% | 16.5<br><sub>-,-,-,17,11</sub> | 5.5<br><sub>-,-,-,5,5</sub> |  | 2.2<br><sub>-,-,-,0,4</sub> |  | 1.0<br><sub>-,-,-,3,0</sub> |  | 0.6<br><sub>-,-,-,1,0</sub> |  | 0.9 | 0.2 | 0.6 | 8.7 |
| Zyon Pullin | 91% | 15.1<br><sub>17,25,15,18,3</sub> | 5.8<br><sub>12,25,4,2,0</sub> |  | 1.9<br><sub>3,1,1,2,0</sub> |  | 1.9<br><sub>1,4,3,2,1</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.6 | 0.2 | 0.7 | 9.7 |
| Cody Williams | 47% | 8.3<br><sub>-,2,-,-,-</sub> | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.9<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 2.0 |
| Johni Broome | 67% | 7.6<br><sub>12,13,4,5,3</sub> | 2.4<br><sub>2,5,0,2,0</sub> |  | 2.0<br><sub>5,3,0,3,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.4 | 4.8 |
| Rocco Zikarsky | 26% | 7.5<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.7 | 0.4 | 5.1 |

</details>

<details><summary>if Dillon Brooks plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu (MIN) | 99% | 37.8<br><sub>35,36,36,42,39</sub> | 21.6<br><sub>21,23,18,28,16</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>5,2,4,10,4</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 4.7<br><sub>2,8,2,3,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>1,4,2,1,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.4 | 0.4 | 2.4 | 31.0 |
| Jaden McDaniels (MIN) | 91% | 37.3<br><sub>39,30,39,39,39</sub> | 19.1<br><sub>7,11,21,15,24</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 6.5<br><sub>5,4,13,5,8</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 4.3<br><sub>7,4,7,4,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>0,1,2,1,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.5 | 1.0 | 2.5 | 29.9 |
| Jonathan Kuminga (MIN) | 98% | 35.6<br><sub>28,35,29,34,37</sub> | 17.5<br><sub>9,25,7,18,20</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 6.1<br><sub>4,6,3,5,7</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>2,2,1,2,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.7<br><sub>1,5,1,3,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.6 | 2.2 | 26.4 |
| LaMelo Ball (MIN) | 99% | 34.1<br><sub>-,-,30,39,32</sub> | 24.6<br><sub>-,-,29,22,28</sub> | 21.5 · –<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>-,-,4,5,3</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 7.8<br><sub>-,-,7,17,8</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 4.0<br><sub>-,-,7,5,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.5 | 0.2 | 3.4 | 37.6 |
| Rudy Gobert (MIN) | 91% | 33.8<br><sub>36,35,36,18,40</sub> | 11.9<br><sub>11,12,9,5,13</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 11.5<br><sub>13,9,12,5,10</sub> | 11.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>1,6,2,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.4 | 1.4 | 25.8 |
| Trey Lyles (MIN) | 99% | 24.2<br><sub>23,29,18,26,17</sub> | 8.4<br><sub>10,2,11,21,2</sub> |  | 5.4<br><sub>7,6,4,7,4</sub> |  | 1.4<br><sub>1,0,0,2,4</sub> |  | 1.2<br><sub>2,0,2,4,0</sub> |  | 0.7 | 0.4 | 0.9 | 15.3 |
| Jaylen Clark (MIN) | 86% | 16.5<br><sub>-,-,-,17,11</sub> | 5.6<br><sub>-,-,-,5,5</sub> |  | 2.3<br><sub>-,-,-,0,4</sub> |  | 0.9<br><sub>-,-,-,3,0</sub> |  | 0.6<br><sub>-,-,-,1,0</sub> |  | 0.9 | 0.1 | 0.6 | 8.8 |
| Zyon Pullin (MIN) | 91% | 15.1<br><sub>17,25,15,18,3</sub> | 5.8<br><sub>12,25,4,2,0</sub> |  | 1.9<br><sub>3,1,1,2,0</sub> |  | 1.9<br><sub>1,4,3,2,1</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.6 | 0.2 | 0.7 | 9.7 |
| Cody Williams (MIN) | 47% | 8.3<br><sub>-,2,-,-,-</sub> | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.9<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 2.0 |
| Johni Broome (MIN) | 67% | 7.6<br><sub>12,13,4,5,3</sub> | 2.4<br><sub>2,5,0,2,0</sub> |  | 2.0<br><sub>5,3,0,3,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.4 | 4.8 |
| Rocco Zikarsky (MIN) | 26% | 7.4<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.7 | 0.4 | 5.1 |
| Devin Booker (PHX) | 99% | 35.6<br><sub>36,33,36,36,39</sub> | 27.2<br><sub>22,33,40,34,35</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>0,1,4,7,9</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 5.1<br><sub>3,2,4,6,5</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>1,4,2,6,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.8 | 0.3 | 2.9 | 35.9 |
| Miles Bridges (PHX) | 99% | 31.1<br><sub>29,33,25,34,38</sub> | 14.8<br><sub>26,19,12,26,19</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 6.1<br><sub>6,8,5,5,6</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>2,2,3,2,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>2,2,3,3,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.5 | 1.4 | 23.6 |
| Dillon Brooks (PHX) | 100% | 29.5<br><sub>31,31,33,8,-</sub> | 16.5<br><sub>28,16,28,6,-</sub> | 16.5 · – | 3.4<br><sub>4,2,3,0,-</sub> | 3.5 | 1.9<br><sub>1,4,1,2,-</sub> | 1.5 | 1.8<br><sub>3,1,2,0,-</sub> | 1.5 | 0.8 | 0.2 | 1.7 | 21.8 |
| Dejounte Murray (PHX) | 99% | 28.0<br><sub>20,18,25,27,32</sub> | 13.4<br><sub>8,11,7,9,15</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>6,2,4,4,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.2<br><sub>4,1,1,3,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>0,1,1,1,1</sub> | 0.5<br><sub>o 68% · u 32%</sub> | 1.2 | 0.3 | 2.6 | 22.0 |
| Jordan Goodwin (PHX) | 99% | 22.8<br><sub>22,17,30,24,20</sub> | 7.4<br><sub>10,0,6,6,12</sub> |  | 4.5<br><sub>2,3,8,3,2</sub> |  | 2.4<br><sub>2,3,7,1,2</sub> |  | 1.1<br><sub>2,0,2,0,4</sub> |  | 1.2 | 0.2 | 0.8 | 14.3 |
| Khaman Maluach (PHX) | 99% | 22.4<br><sub>19,24,21,31,22</sub> | 7.9<br><sub>0,12,15,14,4</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 6.9<br><sub>5,10,7,12,6</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 0.9<br><sub>0,3,0,1,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 12% · u 88%</sub> | 0.5 | 1.1 | 1.3 | 15.6 |
| Oso Ighodaro (PHX) | 99% | 21.8<br><sub>14,21,25,16,25</sub> | 5.4<br><sub>2,4,4,2,6</sub> |  | 4.8<br><sub>2,7,4,3,7</sub> |  | 2.4<br><sub>1,2,5,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.7 | 1.2 | 12.6 |
| Ryan Dunn (PHX) | 99% | 17.8<br><sub>19,24,16,24,20</sub> | 4.1<br><sub>0,4,2,5,2</sub> |  | 3.9<br><sub>2,3,4,7,6</sub> |  | 1.1<br><sub>2,0,2,1,2</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.7 | 0.4 | 0.6 | 9.1 |
| Luke Kennard (PHX) | 99% | 17.2<br><sub>-,-,-,-,14</sub> | 5.7<br><sub>-,-,-,-,2</sub> |  | 1.9<br><sub>-,-,-,-,2</sub> |  | 1.4<br><sub>-,-,-,-,0</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.6 | 9.0 |
| Jamaree Bouyea (PHX) | 86% | 14.4<br><sub>3,3,23,21,16</sub> | 5.3<br><sub>7,0,6,10,5</sub> |  | 1.8<br><sub>0,1,5,1,0</sub> |  | 2.0<br><sub>1,2,4,5,0</sub> |  | 0.3<br><sub>0,0,0,1,1</sub> |  | 0.6 | 0.3 | 0.8 | 9.1 |
| Rasheer Fleming (PHX) | 86% | 10.3<br><sub>3,3,2,18,14</sub> | 3.5<br><sub>2,0,0,7,5</sub> |  | 1.8<br><sub>0,0,0,4,4</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.3<br><sub>0,0,0,1,1</sub> |  | 0.3 | 0.3 | 0.5 | 5.6 |
| Pat Spencer (PHX) | 52% | 6.8<br><sub>3,-,2,-,-</sub> | 2.6<br><sub>0,-,0,-,-</sub> |  | 0.9<br><sub>0,-,1,-,-</sub> |  | 1.0<br><sub>1,-,0,-,-</sub> |  | 0.1<br><sub>0,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.5 |
| Drew Timme (PHX) | 80% | 6.3<br><sub>-,3,-,-,-</sub> | 2.4<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.0 |
| Duop Reath (PHX) | 52% | 5.9<br><sub>-,-,2,-,-</sub> | 2.5<br><sub>-,-,0,-,-</sub> |  | 1.3<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.1 |

</details>

<details><summary>if Bones Hyland plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu (MIN) | 99% | 36.7<br><sub>35,36,36,42,39</sub> | 19.6<br><sub>21,23,18,28,16</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>5,2,4,10,4</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 4.1<br><sub>2,8,2,3,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>1,4,2,1,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.3 | 0.4 | 2.1 | 28.3 |
| Jaden McDaniels (MIN) | 91% | 36.0<br><sub>39,30,39,39,39</sub> | 17.4<br><sub>7,11,21,15,24</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 6.3<br><sub>5,4,13,5,8</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>7,4,7,4,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>0,1,2,1,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.4 | 0.9 | 2.3 | 27.6 |
| Jonathan Kuminga (MIN) | 98% | 34.3<br><sub>28,35,29,34,37</sub> | 15.9<br><sub>9,25,7,18,20</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 5.9<br><sub>4,6,3,5,7</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>2,2,1,2,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>1,5,1,3,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.6 | 2.0 | 24.4 |
| LaMelo Ball (MIN) | 99% | 32.6<br><sub>-,-,30,39,32</sub> | 21.9<br><sub>-,-,29,22,28</sub> | 21.5 · –<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>-,-,4,5,3</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 7.0<br><sub>-,-,7,17,8</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 3.7<br><sub>-,-,7,5,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.4 | 0.2 | 3.1 | 34.0 |
| Rudy Gobert (MIN) | 91% | 32.4<br><sub>36,35,36,18,40</sub> | 11.2<br><sub>11,12,9,5,13</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 11.0<br><sub>13,9,12,5,10</sub> | 11.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>1,6,2,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.4 | 1.3 | 24.3 |
| Bones Hyland (MIN) | 100% | 23.5<br><sub>25,34,25,-,19</sub> | 15.6<br><sub>21,28,20,-,8</sub> | 12.5 · – | 2.9<br><sub>3,5,8,-,0</sub> | 2.5 | 4.0<br><sub>1,6,5,-,7</sub> | 3.5 | 2.6<br><sub>6,7,4,-,1</sub> | 2.5 | 0.9 | 0.3 | 1.7 | 22.4 |
| Trey Lyles (MIN) | 99% | 21.2<br><sub>23,29,18,26,17</sub> | 7.0<br><sub>10,2,11,21,2</sub> |  | 4.7<br><sub>7,6,4,7,4</sub> |  | 1.2<br><sub>1,0,0,2,4</sub> |  | 0.9<br><sub>2,0,2,4,0</sub> |  | 0.6 | 0.4 | 0.7 | 13.0 |
| Jaylen Clark (MIN) | 86% | 13.9<br><sub>-,-,-,17,11</sub> | 4.6<br><sub>-,-,-,5,5</sub> |  | 1.9<br><sub>-,-,-,0,4</sub> |  | 0.8<br><sub>-,-,-,3,0</sub> |  | 0.5<br><sub>-,-,-,1,0</sub> |  | 0.7 | 0.1 | 0.5 | 7.3 |
| Zyon Pullin (MIN) | 91% | 12.2<br><sub>17,25,15,18,3</sub> | 4.7<br><sub>12,25,4,2,0</sub> |  | 1.5<br><sub>3,1,1,2,0</sub> |  | 1.5<br><sub>1,4,3,2,1</sub> |  | 0.1<br><sub>0,1,0,0,0</sub> |  | 0.5 | 0.1 | 0.6 | 7.7 |
| Cody Williams (MIN) | 47% | 6.6<br><sub>-,2,-,-,-</sub> | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 1.6 |
| Rocco Zikarsky (MIN) | 26% | 6.4<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.5 | 0.4 | 4.5 |
| Johni Broome (MIN) | 67% | 6.1<br><sub>12,13,4,5,3</sub> | 2.1<br><sub>2,5,0,2,0</sub> |  | 1.6<br><sub>5,3,0,3,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.2 | 0.4 | 4.0 |
| Devin Booker (PHX) | 99% | 36.5<br><sub>36,33,36,36,39</sub> | 29.3<br><sub>22,33,40,34,35</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>0,1,4,7,9</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 5.5<br><sub>3,2,4,6,5</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>1,4,2,6,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.3 | 3.0 | 38.7 |
| Miles Bridges (PHX) | 99% | 32.6<br><sub>29,33,25,34,38</sub> | 16.2<br><sub>26,19,12,26,19</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 6.5<br><sub>6,8,5,5,6</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.9<br><sub>2,2,3,2,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>2,2,3,3,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.5 | 1.6 | 25.6 |
| Dejounte Murray (PHX) | 99% | 30.1<br><sub>20,18,25,27,32</sub> | 15.2<br><sub>8,11,7,9,15</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>6,2,4,4,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.6<br><sub>4,1,1,3,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>0,1,1,1,1</sub> | 0.5<br><sub>o 68% · u 32%</sub> | 1.2 | 0.3 | 2.6 | 24.5 |
| Oso Ighodaro (PHX) | 99% | 25.3<br><sub>14,21,25,16,25</sub> | 6.7<br><sub>2,4,4,2,6</sub> |  | 5.6<br><sub>2,7,4,3,7</sub> |  | 2.8<br><sub>1,2,5,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.4 | 15.1 |
| Jordan Goodwin (PHX) | 99% | 24.8<br><sub>22,17,30,24,20</sub> | 8.6<br><sub>10,0,6,6,12</sub> |  | 4.9<br><sub>2,3,8,3,2</sub> |  | 2.5<br><sub>2,3,7,1,2</sub> |  | 1.3<br><sub>2,0,2,0,4</sub> |  | 1.3 | 0.3 | 1.0 | 16.1 |
| Khaman Maluach (PHX) | 99% | 24.3<br><sub>19,24,21,31,22</sub> | 9.0<br><sub>0,12,15,14,4</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 7.5<br><sub>5,10,7,12,6</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 1.0<br><sub>0,3,0,1,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 12% · u 88%</sub> | 0.5 | 1.2 | 1.4 | 17.5 |
| Ryan Dunn (PHX) | 99% | 22.1<br><sub>19,24,16,24,20</sub> | 5.4<br><sub>0,4,2,5,2</sub> |  | 4.8<br><sub>2,3,4,7,6</sub> |  | 1.4<br><sub>2,0,2,1,2</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.8 | 0.5 | 0.7 | 11.5 |
| Luke Kennard (PHX) | 99% | 19.6<br><sub>-,-,-,-,14</sub> | 7.0<br><sub>-,-,-,-,2</sub> |  | 2.2<br><sub>-,-,-,-,2</sub> |  | 1.6<br><sub>-,-,-,-,0</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.1 | 0.7 | 10.8 |
| Jamaree Bouyea (PHX) | 86% | 17.9<br><sub>3,3,23,21,16</sub> | 6.6<br><sub>7,0,6,10,5</sub> |  | 2.2<br><sub>0,1,5,1,0</sub> |  | 2.6<br><sub>1,2,4,5,0</sub> |  | 0.4<br><sub>0,0,0,1,1</sub> |  | 0.7 | 0.4 | 1.0 | 11.4 |
| Rasheer Fleming (PHX) | 86% | 14.8<br><sub>3,3,2,18,14</sub> | 5.0<br><sub>2,0,0,7,5</sub> |  | 2.5<br><sub>0,0,0,4,4</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.6<br><sub>0,0,0,1,1</sub> |  | 0.5 | 0.4 | 0.7 | 8.0 |
| Pat Spencer (PHX) | 52% | 8.4<br><sub>3,-,2,-,-</sub> | 2.9<br><sub>0,-,0,-,-</sub> |  | 1.1<br><sub>0,-,1,-,-</sub> |  | 1.3<br><sub>1,-,0,-,-</sub> |  | 0.2<br><sub>0,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.2 |
| Drew Timme (PHX) | 80% | 8.4<br><sub>-,3,-,-,-</sub> | 3.0<br><sub>-,0,-,-,-</sub> |  | 1.5<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.2 |
| Duop Reath (PHX) | 52% | 7.9<br><sub>-,-,2,-,-</sub> | 3.1<br><sub>-,-,0,-,-</sub> |  | 1.7<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 5.1 |

</details>

<details><summary>if Terrence Shannon Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu (MIN) | 99% | 36.4<br><sub>35,36,36,42,39</sub> | 19.9<br><sub>21,23,18,28,16</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>5,2,4,10,4</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 4.2<br><sub>2,8,2,3,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>1,4,2,1,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.3 | 0.4 | 2.2 | 28.8 |
| Jaden McDaniels (MIN) | 91% | 35.8<br><sub>39,30,39,39,39</sub> | 17.6<br><sub>7,11,21,15,24</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 6.3<br><sub>5,4,13,5,8</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 4.0<br><sub>7,4,7,4,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.4<br><sub>0,1,2,1,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.4 | 0.9 | 2.3 | 27.9 |
| Jonathan Kuminga (MIN) | 98% | 34.1<br><sub>28,35,29,34,37</sub> | 16.0<br><sub>9,25,7,18,20</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 5.8<br><sub>4,6,3,5,7</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>2,2,1,2,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.5<br><sub>1,5,1,3,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.6 | 2.1 | 24.4 |
| LaMelo Ball (MIN) | 99% | 32.1<br><sub>-,-,30,39,32</sub> | 21.9<br><sub>-,-,29,22,28</sub> | 21.5 · –<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>-,-,4,5,3</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 7.2<br><sub>-,-,7,17,8</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 3.6<br><sub>-,-,7,5,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.4 | 0.2 | 3.1 | 34.0 |
| Rudy Gobert (MIN) | 91% | 32.0<br><sub>36,35,36,18,40</sub> | 11.4<br><sub>11,12,9,5,13</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 10.9<br><sub>13,9,12,5,10</sub> | 11.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>1,6,2,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.4 | 1.3 | 24.4 |
| Terrence Shannon Jr. (MIN) | 100% | 24.6<br><sub>24,-,-,-,-</sub> | 13.9<br><sub>13,-,-,-,-</sub> |  | 2.9<br><sub>0,-,-,-,-</sub> |  | 2.5<br><sub>2,-,-,-,-</sub> |  | 1.4<br><sub>3,-,-,-,-</sub> |  | 0.7 | 0.1 | 1.5 | 19.4 |
| Trey Lyles (MIN) | 99% | 21.1<br><sub>23,29,18,26,17</sub> | 7.2<br><sub>10,2,11,21,2</sub> |  | 4.7<br><sub>7,6,4,7,4</sub> |  | 1.2<br><sub>1,0,0,2,4</sub> |  | 1.0<br><sub>2,0,2,4,0</sub> |  | 0.6 | 0.4 | 0.7 | 13.1 |
| Jaylen Clark (MIN) | 86% | 13.7<br><sub>-,-,-,17,11</sub> | 4.6<br><sub>-,-,-,5,5</sub> |  | 1.9<br><sub>-,-,-,0,4</sub> |  | 0.8<br><sub>-,-,-,3,0</sub> |  | 0.5<br><sub>-,-,-,1,0</sub> |  | 0.7 | 0.1 | 0.4 | 7.3 |
| Zyon Pullin (MIN) | 91% | 11.8<br><sub>17,25,15,18,3</sub> | 4.7<br><sub>12,25,4,2,0</sub> |  | 1.5<br><sub>3,1,1,2,0</sub> |  | 1.5<br><sub>1,4,3,2,1</sub> |  | 0.1<br><sub>0,1,0,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 7.7 |
| Cody Williams (MIN) | 47% | 6.1<br><sub>-,2,-,-,-</sub> | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 1.6 |
| Rocco Zikarsky (MIN) | 26% | 6.1<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.5 | 0.4 | 4.5 |
| Johni Broome (MIN) | 67% | 5.9<br><sub>12,13,4,5,3</sub> | 2.0<br><sub>2,5,0,2,0</sub> |  | 1.6<br><sub>5,3,0,3,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.2 | 0.4 | 4.0 |
| Devin Booker (PHX) | 99% | 36.5<br><sub>36,33,36,36,39</sub> | 29.5<br><sub>22,33,40,34,35</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>0,1,4,7,9</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 5.5<br><sub>3,2,4,6,5</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>1,4,2,6,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.3 | 3.1 | 38.8 |
| Miles Bridges (PHX) | 99% | 32.7<br><sub>29,33,25,34,38</sub> | 16.2<br><sub>26,19,12,26,19</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 6.5<br><sub>6,8,5,5,6</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.9<br><sub>2,2,3,2,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>2,2,3,3,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.5 | 1.6 | 25.6 |
| Dejounte Murray (PHX) | 99% | 30.1<br><sub>20,18,25,27,32</sub> | 15.2<br><sub>8,11,7,9,15</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>6,2,4,4,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.6<br><sub>4,1,1,3,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>0,1,1,1,1</sub> | 0.5<br><sub>o 68% · u 32%</sub> | 1.3 | 0.3 | 2.7 | 24.5 |
| Oso Ighodaro (PHX) | 99% | 25.4<br><sub>14,21,25,16,25</sub> | 6.8<br><sub>2,4,4,2,6</sub> |  | 5.6<br><sub>2,7,4,3,7</sub> |  | 2.8<br><sub>1,2,5,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.4 | 15.2 |
| Jordan Goodwin (PHX) | 99% | 24.9<br><sub>22,17,30,24,20</sub> | 8.6<br><sub>10,0,6,6,12</sub> |  | 4.9<br><sub>2,3,8,3,2</sub> |  | 2.6<br><sub>2,3,7,1,2</sub> |  | 1.3<br><sub>2,0,2,0,4</sub> |  | 1.3 | 0.3 | 1.0 | 16.1 |
| Khaman Maluach (PHX) | 99% | 24.3<br><sub>19,24,21,31,22</sub> | 9.0<br><sub>0,12,15,14,4</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 7.5<br><sub>5,10,7,12,6</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 1.0<br><sub>0,3,0,1,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 12% · u 88%</sub> | 0.5 | 1.2 | 1.4 | 17.5 |
| Ryan Dunn (PHX) | 99% | 22.0<br><sub>19,24,16,24,20</sub> | 5.3<br><sub>0,4,2,5,2</sub> |  | 4.7<br><sub>2,3,4,7,6</sub> |  | 1.4<br><sub>2,0,2,1,2</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.8 | 0.4 | 0.7 | 11.4 |
| Luke Kennard (PHX) | 99% | 19.6<br><sub>-,-,-,-,14</sub> | 7.0<br><sub>-,-,-,-,2</sub> |  | 2.2<br><sub>-,-,-,-,2</sub> |  | 1.6<br><sub>-,-,-,-,0</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.1 | 0.7 | 10.8 |
| Jamaree Bouyea (PHX) | 86% | 17.9<br><sub>3,3,23,21,16</sub> | 6.7<br><sub>7,0,6,10,5</sub> |  | 2.2<br><sub>0,1,5,1,0</sub> |  | 2.6<br><sub>1,2,4,5,0</sub> |  | 0.4<br><sub>0,0,0,1,1</sub> |  | 0.8 | 0.4 | 1.0 | 11.5 |
| Rasheer Fleming (PHX) | 86% | 14.8<br><sub>3,3,2,18,14</sub> | 5.0<br><sub>2,0,0,7,5</sub> |  | 2.5<br><sub>0,0,0,4,4</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.6<br><sub>0,0,0,1,1</sub> |  | 0.5 | 0.4 | 0.7 | 8.0 |
| Pat Spencer (PHX) | 52% | 8.4<br><sub>3,-,2,-,-</sub> | 2.9<br><sub>0,-,0,-,-</sub> |  | 1.1<br><sub>0,-,1,-,-</sub> |  | 1.2<br><sub>1,-,0,-,-</sub> |  | 0.2<br><sub>0,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.2 |
| Drew Timme (PHX) | 80% | 8.3<br><sub>-,3,-,-,-</sub> | 3.0<br><sub>-,0,-,-,-</sub> |  | 1.5<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.2 |
| Duop Reath (PHX) | 52% | 7.9<br><sub>-,-,2,-,-</sub> | 3.1<br><sub>-,-,0,-,-</sub> |  | 1.7<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 5.1 |

</details>


### MEM @ NOP
Out: Bennedict Mathurin (NOP), Karlo Matkovic (NOP), Cameron Boozer (MEM), GG Jackson (MEM), Ty Jerome (MEM)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 118.1–115.1 | MEM 59% | 1.70 / 2.42 | NOP +3.5 | 233.5 | NOP +4.5 covers 54%; o226.5 64% |
| Expected (weighted by chance each plays) | 118.0–115.4 | MEM 58% | 1.73 / 2.37 | NOP +3.5 | 233.5 | NOP +4.5 covers 55%; o226.5 64% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trendon Watford (NOP) | Day-To-Day | 70% | 11.4 | 3.9 | 2.3 | 1.0 | 0.2 | 0.3 | 0.3 | 0.7 | 7.3 | small |
| Lawson Lovering (MEM) | Day-To-Day | 70% | 6.4 | 2.0 | 1.6 | 0.3 | 0.0 | 0.2 | 0.2 | 0.4 | 3.9 | small |

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward | 99% | 31.7<br><sub>30,36,33,24,36</sub> | 21.3<br><sub>25,44,27,11,31</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 8.0<br><sub>11,6,10,5,6</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>7,6,4,0,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>6,4,2,1,7</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.6 | 2.7 | 33.0 |
| Cam Spencer | 99% | 31.5<br><sub>29,35,32,27,36</sub> | 17.1<br><sub>25,12,20,25,11</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>3,1,4,5,6</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 7.5<br><sub>8,6,11,3,7</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>5,3,3,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.2 | 2.1 | 28.3 |
| Kris Murray | 98% | 25.3<br><sub>28,26,31,23,31</sub> | 6.2<br><sub>8,4,7,0,8</sub> | 5.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>9,5,6,2,6</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>3,4,2,0,1</sub> |  | 0.6<br><sub>1,0,1,0,2</sub> |  | 1.0 | 0.6 | 0.8 | 12.4 |
| Jaylen Wells | 99% | 24.7<br><sub>20,23,24,24,23</sub> | 10.8<br><sub>8,6,11,0,6</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>4,0,5,4,5</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.4<br><sub>3,2,2,0,0</sub> |  | 1.5<br><sub>2,1,2,0,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.2 | 0.8 | 15.5 |
| Zach Edey | 98% | 22.3<br><sub>23,26,26,19,25</sub> | 10.1<br><sub>19,10,6,9,6</sub> |  | 8.0<br><sub>8,6,6,6,8</sub> |  | 1.1<br><sub>2,2,0,0,3</sub> |  | 0.1<br><sub>0,0,0,1,0</sub> |  | 0.5 | 1.5 | 1.3 | 19.1 |
| Jerami Grant | 99% | 21.5<br><sub>17,25,21,21,20</sub> | 11.4<br><sub>7,18,11,12,9</sub> |  | 2.2<br><sub>1,3,0,1,2</sub> |  | 1.5<br><sub>2,2,3,2,0</sub> |  | 1.4<br><sub>1,4,1,0,1</sub> |  | 0.6 | 0.6 | 1.1 | 15.1 |
| Isaiah Stewart | 99% | 19.0<br><sub>19,20,20,21,22</sub> | 9.9<br><sub>10,15,11,3,14</sub> |  | 4.7<br><sub>4,8,5,4,5</sub> |  | 0.7<br><sub>0,1,0,0,0</sub> |  | 0.6<br><sub>1,2,2,0,0</sub> |  | 0.3 | 1.2 | 1.1 | 15.3 |
| Scotty Pippen Jr. | 98% | 17.1<br><sub>14,10,12,18,15</sub> | 8.9<br><sub>6,6,3,12,5</sub> |  | 2.2<br><sub>3,0,4,1,2</sub> |  | 2.7<br><sub>3,1,2,2,0</sub> |  | 0.9<br><sub>0,2,1,1,1</sub> |  | 1.0 | 0.3 | 1.6 | 13.8 |
| Javon Small | 99% | 16.7<br><sub>19,14,17,21,12</sub> | 8.7<br><sub>17,13,11,10,4</sub> |  | 2.4<br><sub>5,1,1,3,2</sub> |  | 3.7<br><sub>9,7,6,5,1</sub> |  | 1.0<br><sub>3,1,3,2,0</sub> |  | 0.6 | 0.2 | 1.3 | 14.8 |
| Taylor Hendricks | 98% | 16.2<br><sub>21,14,12,22,11</sub> | 7.2<br><sub>6,6,2,13,2</sub> |  | 3.3<br><sub>2,2,2,3,1</sub> |  | 0.8<br><sub>0,0,0,1,0</sub> |  | 0.7<br><sub>0,1,0,2,0</sub> |  | 0.6 | 0.5 | 0.8 | 11.2 |
| Jahmai Mashack | 91% | 13.3<br><sub>11,11,12,16,11</sub> | 3.1<br><sub>0,1,4,3,0</sub> |  | 1.8<br><sub>2,2,2,2,1</sub> |  | 1.5<br><sub>1,0,1,1,2</sub> |  | 0.2<br><sub>0,0,0,1,0</sub> |  | 0.6 | 0.3 | 0.7 | 6.3 |
| Olivier-Maxence Prosper | 52% | 9.5<br><sub>4,-,-,5,-</sub> | 4.8<br><sub>3,-,-,6,-</sub> |  | 1.9<br><sub>0,-,-,0,-</sub> |  | 0.5<br><sub>0,-,-,0,-</sub> |  | 0.4<br><sub>0,-,-,1,-</sub> |  | 0.3 | 0.1 | 0.4 | 7.2 |

</details>

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson | 96% | 33.8<br><sub>35,34,36,36,40</sub> | 22.3<br><sub>23,24,28,20,17</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 5.8<br><sub>3,5,5,6,4</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>3,3,2,3,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 0.5<br><sub>0,2,0,0,1</sub> |  | 1.2 | 1.1 | 2.4 | 31.5 |
| Michael Porter Jr. | 98% | 32.8<br><sub>34,33,31,31,30</sub> | 18.1<br><sub>28,13,15,24,12</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>7,2,5,6,11</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>1,1,1,3,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>3,3,3,4,0</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.5 | 1.7 | 26.6 |
| Jeremiah Fears | 99% | 30.6<br><sub>23,30,29,34,37</sub> | 15.2<br><sub>12,14,12,8,12</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>5,1,5,7,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 4.6<br><sub>4,5,5,5,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>2,2,1,0,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.2 | 0.6 | 2.3 | 24.0 |
| Jalen Green | 99% | 28.8<br><sub>26,30,29,34,32</sub> | 15.7<br><sub>4,21,18,23,15</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>3,6,2,5,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>2,4,6,4,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>0,0,3,2,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.4 | 1.9 | 22.5 |
| Saddiq Bey | 99% | 24.1<br><sub>16,23,24,23,17</sub> | 11.5<br><sub>7,5,15,16,8</sub> |  | 3.7<br><sub>3,3,5,3,2</sub> |  | 1.8<br><sub>2,1,1,2,0</sub> |  | 1.5<br><sub>1,1,2,2,1</sub> |  | 0.7 | 0.2 | 0.8 | 17.0 |
| Derik Queen | 99% | 21.7<br><sub>28,24,18,16,24</sub> | 10.9<br><sub>14,14,6,4,8</sub> |  | 6.8<br><sub>10,7,5,5,10</sub> |  | 2.2<br><sub>5,3,1,2,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.2 | 2.1 | 19.9 |
| Herbert Jones | 99% | 19.8<br><sub>24,18,29,22,9</sub> | 5.2<br><sub>8,0,9,3,0</sub> |  | 2.1<br><sub>3,1,3,0,0</sub> |  | 1.4<br><sub>1,1,0,0,1</sub> |  | 0.6<br><sub>1,0,1,1,0</sub> |  | 1.1 | 0.3 | 0.8 | 8.7 |
| Yves Missi | 99% | 18.3<br><sub>19,17,20,19,19</sub> | 5.4<br><sub>8,6,4,9,9</sub> | 4.5 · –<br><sub>o 51% · u 49%</sub> | 5.9<br><sub>10,8,1,4,9</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>2,1,0,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.2 | 0.8 | 12.4 |
| Bryce McGowens | 88% | 17.7<br><sub>23,17,7,-,23</sub> | 6.5<br><sub>13,2,0,-,13</sub> |  | 2.0<br><sub>2,1,1,-,3</sub> |  | 1.3<br><sub>3,0,2,-,3</sub> |  | 0.6<br><sub>2,0,0,-,1</sub> |  | 0.7 | 0.3 | 0.6 | 9.8 |
| DeAndre Jordan | 38% | 9.7<br><sub>-,-,-,7,-</sub> | 2.5<br><sub>-,-,-,1,-</sub> |  | 3.6<br><sub>-,-,-,1,-</sub> |  | 0.6<br><sub>-,-,-,1,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.4 | 0.5 | 6.7 |
| Jaron Pierre Jr. | 58% | 9.3<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.0 |
| Terance Mann | 52% | 9.2<br><sub>-,-,-,6,10</sub> | 2.4<br><sub>-,-,-,0,2</sub> |  | 1.1<br><sub>-,-,-,0,1</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.2 | 0.4 | 4.3 |
| AJ Johnson | 35% | 6.3<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.6 |
| Malik Dia | 48% | 6.1<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.3 |
| Julian Reese | 52% | 6.1<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.7 |

</details>


### MIL @ SAS
Out: De'Aaron Fox (SAS), Keldon Johnson (SAS), Nate Ament (MIL), Jaime Jaquez Jr. (MIL), Myles Turner (MIL)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 103.9–119.7 | MIL 13% | 7.67 / 1.15 | SAS -15.5 | 223.5 | SAS -15.5 covers 51%; o223.5 50% |
| Expected (weighted by chance each plays) | 104.8–119.3 | MIL 15% | 6.50 / 1.18 | SAS -14.5 | 223.5 | SAS -15.5 covers 47%; o223.5 51% |
| if Tyler Herro plays | 105.2–119.0 | MIL 16% | 6.13 / 1.19 | SAS -13.5 | 223.5 | SAS -15.5 covers 45%; o223.5 51% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Caris LeVert (MIL) | Day-To-Day | 70% | 16.6 | 5.3 | 2.1 | 1.6 | 0.5 | 0.7 | 0.4 | 0.7 | 9.1 | small |
| Tyler Herro (MIL) | Day-To-Day | 70% | 31.4 | 18.7 | 4.2 | 4.4 | 2.5 | 0.8 | 0.2 | 2.6 | 27.3 | full tables below |

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brayden Burries | 99% | 31.6<br><sub>25,25,27,38,33</sub> | 15.2<br><sub>14,21,18,16,4</sub> | 14.5 · –<br><sub>o 45% · u 55%</sub> | 6.7<br><sub>1,6,3,8,6</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 4.2<br><sub>4,4,6,4,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.5<br><sub>2,3,1,1,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.3 | 0.2 | 1.8 | 26.1 |
| Kel'el Ware | 99% | 30.7<br><sub>27,32,28,36,32</sub> | 14.6<br><sub>13,12,7,27,20</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 9.7<br><sub>9,8,9,8,6</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>0,3,3,1,2</sub> |  | 1.3<br><sub>1,2,0,1,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.9 | 1.0 | 1.7 | 26.2 |
| Kyle Kuzma | 99% | 30.0<br><sub>-,-,-,34,26</sub> | 14.0<br><sub>-,-,-,17,7</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 5.4<br><sub>-,-,-,5,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 3.1<br><sub>-,-,-,5,4</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>-,-,-,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.6 | 0.4 | 1.8 | 22.5 |
| Ryan Rollins | 99% | 29.6<br><sub>20,32,23,33,29</sub> | 16.3<br><sub>5,24,16,19,24</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>2,3,3,5,7</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.1<br><sub>2,4,4,7,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>1,1,1,3,4</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.3 | 2.7 | 26.0 |
| Ousmane Dieng | 91% | 24.1<br><sub>17,16,27,18,24</sub> | 8.9<br><sub>2,4,12,2,9</sub> |  | 4.0<br><sub>1,2,5,1,7</sub> |  | 3.7<br><sub>5,4,4,2,7</sub> |  | 1.0<br><sub>0,0,2,0,1</sub> |  | 0.6 | 0.3 | 1.4 | 16.6 |
| Gary Trent Jr. | 63% | 24.1<br><sub>-,-,12,25,28</sub> | 10.7<br><sub>-,-,12,16,26</sub> |  | 2.0<br><sub>-,-,0,1,1</sub> |  | 1.2<br><sub>-,-,2,2,0</sub> |  | 1.8<br><sub>-,-,3,3,6</sub> |  | 0.8 | 0.1 | 0.8 | 13.9 |
| Pete Nance | 98% | 24.1<br><sub>29,26,30,16,20</sub> | 7.0<br><sub>12,3,7,2,4</sub> |  | 3.5<br><sub>3,1,5,2,1</sub> |  | 1.7<br><sub>3,2,0,1,1</sub> |  | 1.0<br><sub>4,1,2,0,0</sub> |  | 0.5 | 0.4 | 0.8 | 12.2 |
| AJ Green | 96% | 20.8<br><sub>15,22,16,21,19</sub> | 7.4<br><sub>6,10,8,6,1</sub> |  | 2.4<br><sub>1,2,5,1,4</sub> |  | 1.4<br><sub>2,1,1,3,1</sub> |  | 1.4<br><sub>2,2,2,2,0</sub> |  | 0.4 | 0.1 | 0.7 | 11.2 |
| Kasparas Jakucionis | 86% | 19.0<br><sub>-,-,-,19,14</sub> | 8.3<br><sub>-,-,-,8,1</sub> |  | 2.8<br><sub>-,-,-,3,4</sub> |  | 2.9<br><sub>-,-,-,1,1</sub> |  | 0.9<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.1 | 1.3 | 14.1 |
| Jericho Sims | 52% | 16.0<br><sub>12,3,21,-,-</sub> | 3.6<br><sub>2,0,4,-,-</sub> |  | 4.3<br><sub>6,0,7,-,-</sub> |  | 1.2<br><sub>1,0,3,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.2 | 0.8 | 9.2 |
| Cormac Ryan | 64% | 15.7<br><sub>5,-,7,-,14</sub> | 7.0<br><sub>6,-,7,-,5</sub> |  | 2.1<br><sub>2,-,0,-,2</sub> |  | 1.2<br><sub>1,-,0,-,1</sub> |  | 1.0<br><sub>2,-,2,-,1</sub> |  | 0.6 | 0.2 | 0.9 | 10.3 |
| Kam Jones | 43% | 14.7<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.1 | 1.0 | 8.3 |
| Bogoljub Markovic | 30% | 9.2<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 6.0 |

</details>

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Victor Wembanyama | 99% | 31.4<br><sub>39,31,27,34,35</sub> | 30.8<br><sub>46,39,26,28,27</sub> | 30.5 · –<br><sub>o 47% · u 53%</sub> | 12.8<br><sub>15,12,16,13,12</sub> | 11.5<br><sub>o 54% · u 46%</sub> | 3.5<br><sub>8,1,3,3,1</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.3<br><sub>2,2,2,3,0</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.1 | 3.2 | 2.1 | 47.1 |
| Stephon Castle | 99% | 31.2<br><sub>40,36,28,36,32</sub> | 18.5<br><sub>17,23,21,15,16</sub> |  | 5.0<br><sub>6,6,2,4,4</sub> |  | 8.1<br><sub>6,14,8,10,9</sub> |  | 2.2<br><sub>1,3,0,2,2</sub> |  | 1.1 | 0.4 | 2.7 | 31.6 |
| Devin Vassell | 99% | 30.2<br><sub>38,36,27,35,31</sub> | 12.9<br><sub>12,16,13,8,21</sub> |  | 3.9<br><sub>5,2,2,3,6</sub> |  | 3.2<br><sub>1,0,3,2,5</sub> |  | 2.0<br><sub>2,2,2,0,3</sub> |  | 1.3 | 0.5 | 0.8 | 19.9 |
| Dylan Harper | 99% | 29.2<br><sub>-,-,32,32,34</sub> | 17.8<br><sub>-,-,17,25,13</sub> | 19.5 · –<br><sub>o 45% · u 55%</sub> | 4.8<br><sub>-,-,4,3,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 5.1<br><sub>-,-,7,4,7</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>-,-,1,1,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.2 | 1.8 | 27.7 |
| Julian Champagnie | 99% | 28.8<br><sub>30,32,31,31,33</sub> | 10.9<br><sub>2,6,6,14,24</sub> |  | 5.3<br><sub>4,4,7,5,9</sub> |  | 1.9<br><sub>0,2,2,0,1</sub> |  | 2.3<br><sub>0,1,2,4,4</sub> |  | 0.9 | 0.5 | 0.7 | 18.1 |
| Carter Bryant | 99% | 22.9<br><sub>31,26,28,20,30</sub> | 6.7<br><sub>6,5,10,3,5</sub> |  | 3.9<br><sub>6,3,2,0,7</sub> |  | 1.6<br><sub>2,3,0,2,2</sub> |  | 1.2<br><sub>1,1,2,1,1</sub> |  | 0.6 | 0.5 | 0.8 | 12.2 |
| Tobias Harris | 98% | 21.2<br><sub>15,22,-,23,-</sub> | 10.8<br><sub>6,11,-,10,-</sub> |  | 5.2<br><sub>4,6,-,12,-</sub> |  | 1.7<br><sub>1,2,-,1,-</sub> |  | 0.8<br><sub>1,1,-,0,-</sub> |  | 1.0 | 0.5 | 1.0 | 17.7 |
| Harrison Barnes | 76% | 16.0<br><sub>19,13,14,-,20</sub> | 5.5<br><sub>4,4,0,-,3</sub> |  | 2.0<br><sub>2,2,0,-,1</sub> |  | 1.2<br><sub>1,1,0,-,1</sub> |  | 0.8<br><sub>0,1,0,-,1</sub> |  | 0.3 | 0.1 | 0.4 | 8.6 |
| Luke Kornet | 99% | 13.7<br><sub>11,-,-,12,13</sub> | 3.6<br><sub>0,-,-,4,0</sub> |  | 3.9<br><sub>0,-,-,4,3</sub> |  | 1.1<br><sub>1,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.5 | 0.4 | 8.6 |
| Jordan McLaughlin | 91% | 12.5<br><sub>15,15,17,12,8</sub> | 3.6<br><sub>1,5,4,0,0</sub> |  | 2.0<br><sub>2,1,6,2,3</sub> |  | 1.8<br><sub>3,4,2,0,1</sub> |  | 0.3<br><sub>0,1,0,0,0</sub> |  | 0.9 | 0.1 | 0.5 | 7.4 |
| Ja'Kobi Gillespie | 84% | 7.9<br><sub>24,11,11,3,4</sub> | 2.9<br><sub>17,0,3,0,0</sub> |  | 0.8<br><sub>1,1,0,0,0</sub> |  | 0.7<br><sub>2,2,0,0,0</sub> |  | 0.4<br><sub>5,0,1,0,0</sub> |  | 0.4 | 0.1 | 0.2 | 4.4 |
| Tarris Reed Jr. | 88% | 7.8<br><sub>3,18,20,2,1</sub> | 2.4<br><sub>0,8,6,0,0</sub> |  | 3.0<br><sub>1,4,8,0,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.3 | 0.5 | 5.7 |
| Maliq Brown | 52% | 6.7<br><sub>-,-,2,-,-</sub> | 0.4<br><sub>-,-,0,-,-</sub> |  | 1.6<br><sub>-,-,1,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 2.6 |
| David Jones Garcia | 58% | 6.1<br><sub>-,-,2,-,1</sub> | 2.6<br><sub>-,-,0,-,0</sub> |  | 1.2<br><sub>-,-,1,-,0</sub> |  | 0.9<br><sub>-,-,0,-,0</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.7 |

</details>

<details><summary>if Tyler Herro plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro (MIL) | 100% | 31.4<br><sub>32,27,28,-,-</sub> | 18.7<br><sub>17,8,15,-,-</sub> | 17.5 · – | 4.2<br><sub>1,2,2,-,-</sub> | 3.5 | 4.4<br><sub>4,5,1,-,-</sub> | 4.5 | 2.5<br><sub>3,2,3,-,-</sub> | 2.5 | 0.8 | 0.2 | 2.6 | 27.3 |
| Kel'el Ware (MIL) | 99% | 28.4<br><sub>27,32,28,36,32</sub> | 12.8<br><sub>13,12,7,27,20</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 8.5<br><sub>9,8,9,8,6</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>0,3,3,1,2</sub> |  | 1.2<br><sub>1,2,0,1,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 1.0 | 1.3 | 23.1 |
| Kyle Kuzma (MIL) | 99% | 27.8<br><sub>-,-,-,34,26</sub> | 12.5<br><sub>-,-,-,17,7</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 4.8<br><sub>-,-,-,5,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>-,-,-,5,4</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>-,-,-,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.6 | 0.4 | 1.5 | 19.8 |
| Brayden Burries (MIL) | 99% | 27.7<br><sub>25,25,27,38,33</sub> | 12.4<br><sub>14,21,18,16,4</sub> | 14.5 · –<br><sub>o 45% · u 55%</sub> | 5.7<br><sub>1,6,3,8,6</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.4<br><sub>4,4,6,4,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.3<br><sub>2,3,1,1,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.2 | 1.4 | 21.5 |
| Ryan Rollins (MIL) | 99% | 27.5<br><sub>20,32,23,33,29</sub> | 13.9<br><sub>5,24,16,19,24</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>2,3,3,5,7</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.6<br><sub>2,4,4,7,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>1,1,1,3,4</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.3 | 2.2 | 22.7 |
| Pete Nance (MIL) | 98% | 21.2<br><sub>29,26,30,16,20</sub> | 5.8<br><sub>12,3,7,2,4</sub> |  | 3.0<br><sub>3,1,5,2,1</sub> |  | 1.4<br><sub>3,2,0,1,1</sub> |  | 0.8<br><sub>4,1,2,0,0</sub> |  | 0.5 | 0.3 | 0.6 | 10.2 |
| Ousmane Dieng (MIL) | 91% | 21.0<br><sub>17,16,27,18,24</sub> | 7.5<br><sub>2,4,12,2,9</sub> |  | 3.4<br><sub>1,2,5,1,7</sub> |  | 3.1<br><sub>5,4,4,2,7</sub> |  | 0.8<br><sub>0,0,2,0,1</sub> |  | 0.6 | 0.3 | 1.2 | 14.0 |
| Gary Trent Jr. (MIL) | 63% | 18.8<br><sub>-,-,12,25,28</sub> | 8.0<br><sub>-,-,12,16,26</sub> |  | 1.6<br><sub>-,-,0,1,1</sub> |  | 0.9<br><sub>-,-,2,2,0</sub> |  | 1.2<br><sub>-,-,3,3,6</sub> |  | 0.6 | 0.1 | 0.6 | 10.5 |
| AJ Green (MIL) | 96% | 16.7<br><sub>15,22,16,21,19</sub> | 5.3<br><sub>6,10,8,6,1</sub> |  | 1.9<br><sub>1,2,5,1,4</sub> |  | 1.1<br><sub>2,1,1,3,1</sub> |  | 0.9<br><sub>2,2,2,2,0</sub> |  | 0.3 | 0.1 | 0.5 | 8.4 |
| Kasparas Jakucionis (MIL) | 86% | 16.0<br><sub>-,-,-,19,14</sub> | 6.5<br><sub>-,-,-,8,1</sub> |  | 2.4<br><sub>-,-,-,3,4</sub> |  | 2.4<br><sub>-,-,-,1,1</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.1 | 1.2 | 11.3 |
| Cormac Ryan (MIL) | 64% | 13.5<br><sub>5,-,7,-,14</sub> | 6.1<br><sub>6,-,7,-,5</sub> |  | 1.8<br><sub>2,-,0,-,2</sub> |  | 1.0<br><sub>1,-,0,-,1</sub> |  | 0.8<br><sub>2,-,2,-,1</sub> |  | 0.6 | 0.1 | 0.7 | 9.0 |
| Jericho Sims (MIL) | 52% | 10.9<br><sub>12,3,21,-,-</sub> | 2.4<br><sub>2,0,4,-,-</sub> |  | 2.9<br><sub>6,0,7,-,-</sub> |  | 0.8<br><sub>1,0,3,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 6.0 |
| Kam Jones (MIL) | 43% | 10.3<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 5.6 |
| Bogoljub Markovic (MIL) | 30% | 7.3<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.7 |
| Victor Wembanyama (SAS) | 99% | 31.4<br><sub>39,31,27,34,35</sub> | 30.7<br><sub>46,39,26,28,27</sub> | 30.5 · –<br><sub>o 47% · u 53%</sub> | 12.8<br><sub>15,12,16,13,12</sub> | 11.5<br><sub>o 54% · u 46%</sub> | 3.5<br><sub>8,1,3,3,1</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.3<br><sub>2,2,2,3,0</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.1 | 3.2 | 2.1 | 47.0 |
| Stephon Castle (SAS) | 99% | 31.2<br><sub>40,36,28,36,32</sub> | 18.4<br><sub>17,23,21,15,16</sub> |  | 5.1<br><sub>6,6,2,4,4</sub> |  | 8.1<br><sub>6,14,8,10,9</sub> |  | 2.1<br><sub>1,3,0,2,2</sub> |  | 1.1 | 0.4 | 2.7 | 31.5 |
| Devin Vassell (SAS) | 99% | 30.1<br><sub>38,36,27,35,31</sub> | 12.8<br><sub>12,16,13,8,21</sub> |  | 3.8<br><sub>5,2,2,3,6</sub> |  | 3.1<br><sub>1,0,3,2,5</sub> |  | 2.0<br><sub>2,2,2,0,3</sub> |  | 1.3 | 0.5 | 0.8 | 19.8 |
| Dylan Harper (SAS) | 99% | 29.1<br><sub>-,-,32,32,34</sub> | 17.6<br><sub>-,-,17,25,13</sub> | 19.5 · –<br><sub>o 45% · u 55%</sub> | 4.8<br><sub>-,-,4,3,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 5.1<br><sub>-,-,7,4,7</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>-,-,1,1,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.2 | 1.8 | 27.5 |
| Julian Champagnie (SAS) | 99% | 28.8<br><sub>30,32,31,31,33</sub> | 10.8<br><sub>2,6,6,14,24</sub> |  | 5.3<br><sub>4,4,7,5,9</sub> |  | 1.9<br><sub>0,2,2,0,1</sub> |  | 2.3<br><sub>0,1,2,4,4</sub> |  | 0.9 | 0.5 | 0.7 | 18.0 |
| Carter Bryant (SAS) | 99% | 22.9<br><sub>31,26,28,20,30</sub> | 6.7<br><sub>6,5,10,3,5</sub> |  | 4.0<br><sub>6,3,2,0,7</sub> |  | 1.6<br><sub>2,3,0,2,2</sub> |  | 1.2<br><sub>1,1,2,1,1</sub> |  | 0.6 | 0.5 | 0.8 | 12.2 |
| Tobias Harris (SAS) | 98% | 21.2<br><sub>15,22,-,23,-</sub> | 10.8<br><sub>6,11,-,10,-</sub> |  | 5.2<br><sub>4,6,-,12,-</sub> |  | 1.8<br><sub>1,2,-,1,-</sub> |  | 0.8<br><sub>1,1,-,0,-</sub> |  | 1.0 | 0.5 | 1.0 | 17.7 |
| Harrison Barnes (SAS) | 76% | 16.1<br><sub>19,13,14,-,20</sub> | 5.5<br><sub>4,4,0,-,3</sub> |  | 2.0<br><sub>2,2,0,-,1</sub> |  | 1.2<br><sub>1,1,0,-,1</sub> |  | 0.8<br><sub>0,1,0,-,1</sub> |  | 0.3 | 0.1 | 0.4 | 8.7 |
| Luke Kornet (SAS) | 99% | 13.7<br><sub>11,-,-,12,13</sub> | 3.6<br><sub>0,-,-,4,0</sub> |  | 3.9<br><sub>0,-,-,4,3</sub> |  | 1.2<br><sub>1,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.5 | 0.4 | 8.6 |
| Jordan McLaughlin (SAS) | 91% | 12.5<br><sub>15,15,17,12,8</sub> | 3.6<br><sub>1,5,4,0,0</sub> |  | 2.0<br><sub>2,1,6,2,3</sub> |  | 1.9<br><sub>3,4,2,0,1</sub> |  | 0.3<br><sub>0,1,0,0,0</sub> |  | 0.9 | 0.1 | 0.4 | 7.4 |
| Ja'Kobi Gillespie (SAS) | 84% | 7.9<br><sub>24,11,11,3,4</sub> | 2.9<br><sub>17,0,3,0,0</sub> |  | 0.8<br><sub>1,1,0,0,0</sub> |  | 0.8<br><sub>2,2,0,0,0</sub> |  | 0.4<br><sub>5,0,1,0,0</sub> |  | 0.4 | 0.1 | 0.2 | 4.4 |
| Tarris Reed Jr. (SAS) | 88% | 7.8<br><sub>3,18,20,2,1</sub> | 2.4<br><sub>0,8,6,0,0</sub> |  | 3.0<br><sub>1,4,8,0,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.3 | 0.5 | 5.7 |
| Maliq Brown (SAS) | 52% | 6.7<br><sub>-,-,2,-,-</sub> | 0.4<br><sub>-,-,0,-,-</sub> |  | 1.6<br><sub>-,-,1,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 2.6 |
| David Jones Garcia (SAS) | 58% | 6.1<br><sub>-,-,2,-,1</sub> | 2.6<br><sub>-,-,0,-,0</sub> |  | 1.2<br><sub>-,-,1,-,0</sub> |  | 0.9<br><sub>-,-,0,-,0</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.8 |

</details>


### IND @ LAL
Out: Tyrese Haliburton (IND), Quenton Jackson (IND), Ben Sheppard (IND)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic STL over 1.5 (2+) | IND @ LAL | draftkings | 2.38 | 2.35 | 1.88 | 53.2% | 39.5% | 42.6% | +1.4% | +26.5% | 0.2% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 108.7–120.2 | IND 21% | 4.86 / 1.26 | LAL -11.5 | 228.5 | LAL -9.5 covers 56%; o230.5 46% |
| Expected (weighted by chance each plays) | 109.3–120.2 | IND 21% | 4.70 / 1.27 | LAL -10.5 | 229.5 | LAL -9.5 covers 54%; o230.5 47% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Matisse Thybulle (LAL) | Questionable | 55% | 16.1 | 4.5 | 2.0 | 0.8 | 0.6 | 1.6 | 0.5 | 0.5 | 7.2 | small |
| Adou Thiero (LAL) | Questionable | 55% | 8.4 | 2.6 | 1.8 | 0.6 | 0.0 | 0.4 | 0.4 | 0.5 | 5.0 | small |
| Braden Smith (IND) | Day-To-Day | 70% | 9.8 | 2.8 | 1.1 | 2.2 | 0.2 | 0.5 | 0.1 | 0.7 | 6.1 | small |

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 98% | 33.1<br><sub>28,38,29,37,33</sub> | 13.9<br><sub>4,11,8,10,21</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 2.9<br><sub>3,3,2,5,5</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 9.0<br><sub>4,10,6,9,10</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>0,3,0,2,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.1 | 2.8 | 25.8 |
| Pascal Siakam | 98% | 32.2<br><sub>28,30,23,36,36</sub> | 20.7<br><sub>20,19,14,18,24</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>6,5,2,1,5</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 3.8<br><sub>3,3,2,3,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>4,2,1,1,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.3 | 2.0 | 29.7 |
| Aaron Nesmith | 96% | 31.1<br><sub>33,34,23,33,31</sub> | 14.2<br><sub>10,32,13,22,16</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>6,6,1,2,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>4,3,2,1,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>2,6,3,3,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.4 | 1.6 | 20.9 |
| Ivica Zubac | 98% | 28.0<br><sub>32,36,24,28,29</sub> | 12.8<br><sub>14,28,7,16,16</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 10.6<br><sub>13,16,8,10,13</sub> | 11.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>1,3,2,2,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.5 | 1.8 | 25.4 |
| Kelly Oubre Jr. | 98% | 27.9<br><sub>33,31,30,24,26</sub> | 12.9<br><sub>14,8,33,9,12</sub> |  | 3.8<br><sub>7,4,2,3,1</sub> |  | 1.5<br><sub>0,2,1,0,2</sub> |  | 1.5<br><sub>2,2,8,0,1</sub> |  | 1.0 | 0.5 | 1.1 | 18.2 |
| Obi Toppin | 98% | 19.6<br><sub>20,18,24,21,17</sub> | 10.5<br><sub>9,9,15,9,16</sub> |  | 3.8<br><sub>5,4,4,1,7</sub> |  | 1.7<br><sub>0,3,2,2,2</sub> |  | 1.4<br><sub>1,1,3,3,4</sub> |  | 0.6 | 0.2 | 1.1 | 16.0 |
| T.J. McConnell | 93% | 16.9<br><sub>15,18,16,16,16</sub> | 8.3<br><sub>4,8,8,6,13</sub> |  | 2.2<br><sub>1,3,3,1,2</sub> |  | 5.4<br><sub>4,2,7,3,6</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 1.1 | 0.2 | 1.5 | 15.9 |
| Jalen Slawson | 98% | 15.2<br><sub>9,14,21,27,13</sub> | 4.3<br><sub>3,5,5,8,0</sub> |  | 3.3<br><sub>0,2,7,9,2</sub> |  | 1.6<br><sub>2,0,4,4,1</sub> |  | 0.3<br><sub>1,1,1,1,0</sub> |  | 0.9 | 0.5 | 0.7 | 9.1 |
| Blake Wesley | 63% | 13.4<br><sub>-,-,-,-,16</sub> | 4.7<br><sub>-,-,-,-,7</sub> |  | 1.5<br><sub>-,-,-,-,1</sub> |  | 1.9<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,1</sub> |  | 0.6 | 0.2 | 1.0 | 8.2 |
| Larry Nance Jr. | 72% | 12.5<br><sub>-,10,10,-,16</sub> | 4.1<br><sub>-,0,2,-,7</sub> |  | 2.5<br><sub>-,0,1,-,3</sub> |  | 0.9<br><sub>-,2,1,-,2</sub> |  | 0.4<br><sub>-,0,0,-,1</sub> |  | 0.6 | 0.2 | 0.5 | 7.5 |
| Johnny Furphy | 96% | 11.5<br><sub>-,-,-,-,7</sub> | 3.3<br><sub>-,-,-,-,0</sub> |  | 2.7<br><sub>-,-,-,-,3</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.6 | 7.0 |
| Jay Huff | 67% | 11.4<br><sub>16,2,10,10,-</sub> | 5.0<br><sub>13,0,5,0,-</sub> |  | 2.1<br><sub>5,0,3,1,-</sub> |  | 0.7<br><sub>1,0,0,1,-</sub> |  | 0.6<br><sub>3,0,0,0,-</sub> |  | 0.3 | 0.5 | 0.6 | 7.9 |
| Jarace Walker | 52% | 11.2<br><sub>-,-,10,1,-</sub> | 4.4<br><sub>-,-,6,0,-</sub> |  | 2.5<br><sub>-,-,2,0,-</sub> |  | 1.2<br><sub>-,-,2,0,-</sub> |  | 0.5<br><sub>-,-,0,0,-</sub> |  | 0.4 | 0.2 | 0.7 | 8.2 |
| Kobe Brown | 63% | 9.6<br><sub>-,-,-,1,-</sub> | 3.4<br><sub>-,-,-,2,-</sub> |  | 1.7<br><sub>-,-,-,1,-</sub> |  | 0.9<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.0 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic | 99% | 37.4<br><sub>-,-,35,37,-</sub> | 36.4<br><sub>-,-,42,42,-</sub> | 33.5 · –<br><sub>o 49% · u 51%</sub> | 7.2<br><sub>-,-,4,7,-</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 8.2<br><sub>-,-,4,11,-</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>-,-,8,6,-</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.9 | 0.5 | 4.2 | 51.8 |
| Austin Reaves | 99% | 37.3<br><sub>35,36,39,38,36</sub> | 24.9<br><sub>34,31,35,35,27</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>3,3,10,7,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.6<br><sub>7,10,4,8,8</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>0,1,5,6,4</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.5 | 2.8 | 35.2 |
| Walker Kessler | 99% | 33.0<br><sub>35,34,34,30,35</sub> | 11.2<br><sub>12,10,7,12,12</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 12.3<br><sub>12,10,12,8,13</sub> | 10.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>4,2,4,3,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.9 | 2.6 | 1.4 | 25.6 |
| Quentin Grimes | 99% | 32.4<br><sub>39,40,32,31,37</sub> | 12.9<br><sub>24,19,14,9,25</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>2,8,4,2,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 3.2<br><sub>3,5,1,3,7</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>2,5,3,3,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.4 | 1.5 | 19.6 |
| Jake LaRavia | 99% | 28.7<br><sub>24,29,28,34,37</sub> | 8.0<br><sub>2,15,6,11,13</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>4,8,4,2,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>3,3,4,3,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9<br><sub>0,2,0,2,2</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 1.4 | 0.6 | 0.9 | 14.7 |
| Ziaire Williams | 99% | 21.7<br><sub>21,17,13,20,32</sub> | 7.2<br><sub>5,4,3,3,14</sub> |  | 2.8<br><sub>2,3,3,1,6</sub> |  | 1.2<br><sub>0,3,0,0,3</sub> |  | 1.1<br><sub>1,0,1,1,3</sub> |  | 1.0 | 0.3 | 0.7 | 11.2 |
| Collin Sexton | 99% | 17.6<br><sub>20,18,11,17,23</sub> | 9.7<br><sub>16,9,6,8,14</sub> |  | 1.9<br><sub>3,1,1,3,2</sub> |  | 2.0<br><sub>2,4,1,2,4</sub> |  | 1.0<br><sub>1,3,0,1,0</sub> |  | 0.7 | 0.2 | 1.4 | 13.7 |
| Sandro Mamukelashvili | 99% | 17.1<br><sub>17,22,17,9,19</sub> | 6.4<br><sub>10,9,4,0,6</sub> |  | 3.6<br><sub>1,3,0,2,6</sub> |  | 1.2<br><sub>0,1,3,1,2</sub> |  | 0.7<br><sub>2,0,0,0,0</sub> |  | 0.6 | 0.4 | 0.5 | 11.2 |
| Jarred Vanderbilt | 63% | 9.9<br><sub>-,4,-,-,11</sub> | 2.0<br><sub>-,2,-,-,0</sub> |  | 3.0<br><sub>-,3,-,-,5</sub> |  | 0.7<br><sub>-,0,-,-,1</sub> |  | 0.0<br><sub>-,0,-,-,0</sub> |  | 0.6 | 0.2 | 0.4 | 5.7 |
| Arthur Kaluma | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Cameron Carr | 48% | 8.3<br><sub>-,-,-,-,8</sub> | 3.5<br><sub>-,-,-,-,3</sub> |  | 1.2<br><sub>-,-,-,-,2</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.4 | 0.1 | 0.5 | 5.2 |
| Carson Cooper | 35% | 8.1<br><sub>13,-,-,-,-</sub> | 2.4<br><sub>4,-,-,-,-</sub> |  | 2.4<br><sub>4,-,-,-,-</sub> |  | 1.0<br><sub>4,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 5.8 |
| Kevon Looney | 8% | 7.3<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.7 |
| Jaden Hardy | 16% | 6.2<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 4.1 |
| Chris Manon | 52% | 5.5<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.0 |
| Bronny James | 36% | 5.2<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 2.2 |

</details>


### DEN @ LAC
Out: Bradley Beal (LAC), Aaron Gordon (LAC), Yanic Konan Niederhauser (LAC), Trevon Brazile (DEN), Bryce Hopkins (DEN), Cam Whitmore (DEN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Rui Hachimura 3PM under 1.5 | DEN @ LAC | draftkings | 2.44 | 2.43 | 1.96 | 50.9% | 38.3% | 41.1% | +0.4% | +24.2% | 0.1% |
| Max Strus RA over 7.5 (8+) | DEN @ LAC | draftkings | 2.11 | 2.11 | 1.72 | 58.1% | 44.3% | 47.4% | +0.1% | +22.5% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 118.1–110.8 | DEN 70% | 1.43 / 3.33 | LAC +7.5 | 228.5 | LAC +10.5 covers 59%; o231.5 44% |
| Expected (weighted by chance each plays) | 117.6–111.2 | DEN 68% | 1.48 / 3.10 | LAC +6.5 | 228.5 | LAC +10.5 covers 61%; o231.5 44% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Isaiah Jackson (LAC) | Day-To-Day | 70% | 17.9 | 7.4 | 5.2 | 1.5 | 0.1 | 0.9 | 0.8 | 0.9 | 14.1 | small |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 33.6<br><sub>37,32,33,39,39</sub> | 22.8<br><sub>17,31,20,33,29</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>2,5,2,5,7</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.7<br><sub>7,4,2,10,10</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>1,5,2,4,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.6 | 2.4 | 32.6 |
| Nikola Jokic | 99% | 33.6<br><sub>32,30,34,39,37</sub> | 23.7<br><sub>18,19,30,29,18</sub> | 24.5 · –<br><sub>o 49% · u 51%</sub> | 10.5<br><sub>4,5,5,11,4</sub> | 10.5<br><sub>o 52% · u 48%</sub> | 9.2<br><sub>7,10,6,9,7</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>2,0,1,2,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.4 | 0.7 | 3.5 | 43.4 |
| Christian Braun | 99% | 28.5<br><sub>30,29,32,33,33</sub> | 10.6<br><sub>10,19,9,6,9</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>4,2,7,3,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>4,2,1,3,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>1,3,1,0,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.3 | 1.0 | 16.9 |
| Rui Hachimura | 99% | 27.4<br><sub>-,-,-,-,33</sub> | 11.6<br><sub>-,-,-,-,9</sub> | 13.5 · –<br><sub>o 44% · u 56%</sub> | 5.0<br><sub>-,-,-,-,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>-,-,-,-,0</sub> |  | 1.6<br><sub>-,-,-,-,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.3 | 0.9 | 17.8 |
| Cameron Johnson | 99% | 26.2<br><sub>21,23,26,27,29</sub> | 12.1<br><sub>13,13,9,8,14</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>1,5,3,3,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>0,8,2,1,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.7<br><sub>3,2,1,2,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.2 | 0.9 | 17.8 |
| Derrick Jones Jr. | 99% | 21.4<br><sub>-,-,-,-,21</sub> | 8.0<br><sub>-,-,-,-,12</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>-,-,-,-,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.0<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.5 | 0.8 | 12.3 |
| DeMar DeRozan | 98% | 17.8<br><sub>23,21,22,21,13</sub> | 9.1<br><sub>15,9,17,12,4</sub> |  | 2.0<br><sub>2,1,4,4,4</sub> |  | 2.1<br><sub>3,4,1,4,1</sub> |  | 0.2<br><sub>0,0,1,0,0</sub> |  | 0.6 | 0.2 | 0.9 | 13.1 |
| Kris Dunn | 99% | 16.3<br><sub>-,-,-,-,16</sub> | 4.4<br><sub>-,-,-,-,5</sub> | 3.5 · –<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>-,-,-,-,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.4<br><sub>-,-,-,-,1</sub> |  | 1.1 | 0.2 | 0.9 | 9.0 |
| Marvin Bagley III | 99% | 13.0<br><sub>12,15,14,20,11</sub> | 6.5<br><sub>5,8,10,6,6</sub> |  | 3.6<br><sub>3,2,1,5,2</sub> |  | 0.7<br><sub>0,0,2,0,0</sub> |  | 0.3<br><sub>1,0,2,0,0</sub> |  | 0.4 | 0.4 | 0.6 | 10.7 |
| Julian Strawther | 91% | 12.9<br><sub>23,16,16,22,9</sub> | 6.6<br><sub>17,17,10,10,0</sub> |  | 1.8<br><sub>5,5,1,1,2</sub> |  | 1.1<br><sub>2,1,4,2,1</sub> |  | 0.8<br><sub>3,2,0,2,0</sub> |  | 0.4 | 0.1 | 0.7 | 9.4 |
| Spencer Jones | 72% | 9.2<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.3 |
| Ryan Nembhard | 67% | 7.8<br><sub>11,16,15,9,-</sub> | 2.6<br><sub>0,5,5,0,-</sub> |  | 0.8<br><sub>2,0,2,2,-</sub> |  | 1.5<br><sub>2,3,3,2,-</sub> |  | 0.2<br><sub>0,1,1,0,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.0 |
| Tyus Jones | 48% | 6.2<br><sub>4,3,-,-,-</sub> | 1.8<br><sub>0,0,-,-,-</sub> |  | 0.6<br><sub>0,0,-,-,-</sub> |  | 1.1<br><sub>0,0,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.4 |
| Alpha Diallo | 47% | 6.1<br><sub>4,3,-,-,-</sub> | 2.2<br><sub>2,0,-,-,-</sub> |  | 1.1<br><sub>1,1,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland | 99% | 34.1<br><sub>34,38,23,27,37</sub> | 21.2<br><sub>22,28,10,16,18</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>1,4,1,2,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 8.0<br><sub>7,7,6,7,13</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>3,1,2,2,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.2 | 3.5 | 32.0 |
| Brandon Ingram | 98% | 32.3<br><sub>35,41,26,9,30</sub> | 20.0<br><sub>18,22,12,5,22</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 5.4<br><sub>4,6,4,4,3</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 4.3<br><sub>8,6,1,3,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>2,1,1,0,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.7 | 2.5 | 29.7 |
| Max Strus | 99% | 32.2<br><sub>21,24,20,26,36</sub> | 11.9<br><sub>5,3,3,8,25</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 5.4<br><sub>4,9,3,2,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>1,1,0,2,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>1,1,1,2,7</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.2 | 1.3 | 20.6 |
| Kobe Sanders | 93% | 29.3<br><sub>14,14,24,26,29</sub> | 10.7<br><sub>6,6,9,6,9</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>1,3,3,2,0</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.4<br><sub>0,1,2,0,2</sub> |  | 1.6<br><sub>2,2,3,0,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.3 | 1.2 | 16.4 |
| Keaton Wagler | 99% | 29.3<br><sub>16,17,26,24,28</sub> | 14.3<br><sub>10,7,14,20,9</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>8,2,3,4,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 3.3<br><sub>1,3,2,1,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>1,1,1,3,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.2 | 1.8 | 22.0 |
| Brook Lopez | 99% | 28.4<br><sub>23,27,22,18,28</sub> | 13.5<br><sub>7,0,7,9,21</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 5.7<br><sub>2,2,3,2,8</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>1,2,0,2,1</sub> |  | 1.8<br><sub>0,0,1,3,3</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.7 | 1.0 | 1.1 | 21.3 |
| Baba Miller | 72% | 26.3<br><sub>14,-,16,31,26</sub> | 11.1<br><sub>16,-,4,7,15</sub> |  | 4.6<br><sub>2,-,2,5,9</sub> |  | 2.9<br><sub>0,-,1,3,3</sub> |  | 0.6<br><sub>0,-,0,1,0</sub> |  | 0.9 | 0.7 | 1.3 | 18.5 |
| Gradey Dick | 63% | 20.0<br><sub>-,-,9,18,17</sub> | 8.2<br><sub>-,-,9,5,5</sub> |  | 3.2<br><sub>-,-,2,0,6</sub> |  | 1.1<br><sub>-,-,0,0,2</sub> |  | 0.8<br><sub>-,-,1,1,1</sub> |  | 0.7 | 0.1 | 0.8 | 12.6 |
| Zeke Nnaji | 52% | 16.0<br><sub>-,-,-,-,-</sub> | 5.4<br><sub>-,-,-,-,-</sub> |  | 3.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.7 | 0.7 | 9.7 |
| Cam Christie | 52% | 15.7<br><sub>-,-,-,15,-</sub> | 5.3<br><sub>-,-,-,7,-</sub> |  | 2.3<br><sub>-,-,-,1,-</sub> |  | 1.1<br><sub>-,-,-,2,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.6 | 0.1 | 0.7 | 8.7 |
| Jalen Pickett | 38% | 15.0<br><sub>-,-,-,12,-</sub> | 5.2<br><sub>-,-,-,8,-</sub> |  | 1.9<br><sub>-,-,-,1,-</sub> |  | 2.5<br><sub>-,-,-,3,-</sub> |  | 0.7<br><sub>-,-,-,2,-</sub> |  | 0.4 | 0.1 | 0.7 | 9.6 |
| Nick Martinelli | 52% | 14.2<br><sub>-,-,3,11,-</sub> | 5.8<br><sub>-,-,0,4,-</sub> |  | 3.8<br><sub>-,-,1,5,-</sub> |  | 1.4<br><sub>-,-,0,3,-</sub> |  | 0.5<br><sub>-,-,0,0,-</sub> |  | 0.5 | 0.3 | 0.7 | 11.0 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-21/`._
