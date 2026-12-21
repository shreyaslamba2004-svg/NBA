# NBA model · Mon 21 Dec 2026 (US date)

Updated **Mon 21 Dec, 10:34 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-21/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Anthony Black 3PM over 1.5 (2+) | SAC @ ORL | draftkings | 2.25 | 2.06 | 2.26 | 44.3% | 49.9% | 48.6% | +9.3% | -0.4% | 1.9% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Mikal Bridges AST over 7.5 (8+) | NYK @ CLE | draftkings | 19.60 | 14.25 | 6.99 | 14.3% | 4.8% | 7.0% | +37.6% | +180.4% | 0.5% |
| Luka Doncic PA over 59.5 (60+) | IND @ LAL | draftkings | 16.80 | 13.83 | 7.93 | 12.6% | 5.6% | 7.2% | +21.4% | +111.8% | 0.3% |
| Karl-Anthony Towns AST over 7.5 (8+) | NYK @ CLE | draftkings | 14.00 | 11.59 | 6.69 | 14.9% | 6.7% | 8.6% | +20.8% | +109.1% | 0.4% |
| De'Andre Hunter AST over 3.5 (4+) | SAC @ ORL | draftkings | 11.20 | 9.51 | 5.71 | 17.5% | 8.3% | 10.5% | +17.7% | +96.3% | 0.4% |
| Mikal Bridges PR over 29.5 (30+) | NYK @ CLE | draftkings | 9.80 | 8.44 | 5.17 | 19.3% | 9.5% | 11.8% | +16.1% | +89.5% | 0.5% |
| Darius Garland PA over 39.5 (40+) | DEN @ LAC | draftkings | 12.00 | 10.36 | 6.38 | 15.7% | 7.8% | 9.7% | +15.8% | +88.1% | 0.4% |
| Josh Giddey AST over 13.5 (14+) | CHI @ MIA | draftkings | 16.60 | 14.49 | 9.07 | 11.0% | 5.6% | 6.9% | +14.6% | +83.0% | 0.2% |
| Luka Doncic PA over 54.5 (55+) | IND @ LAL | draftkings | 9.30 | 8.12 | 5.10 | 19.6% | 10.1% | 12.3% | +14.4% | +82.4% | 0.4% |
| Mikal Bridges PR over 34.5 (35+) | NYK @ CLE | draftkings | 20.80 | 18.25 | 11.53 | 8.7% | 4.5% | 5.5% | +14.0% | +80.4% | 0.2% |
| Darius Garland PRA over 44.5 (45+) | DEN @ LAC | draftkings | 14.40 | 12.66 | 8.03 | 12.4% | 6.5% | 7.9% | +13.7% | +79.2% | 0.3% |
| Zion Williamson PTS over 39.5 (40+) | MEM @ NOP | draftkings | 31.00 | 27.47 | 17.60 | 5.7% | 3.0% | 3.6% | +13.0% | +76.1% | 0.1% |
| Giannis Antetokounmpo PTS over 49.5 (50+) | CHI @ MIA | draftkings | 26.00 | 23.04 | 14.83 | 6.7% | 3.6% | 4.3% | +12.8% | +75.3% | 0.1% |
| Darius Garland PA over 44.5 (45+) | DEN @ LAC | draftkings | 22.00 | 19.57 | 12.68 | 7.9% | 4.2% | 5.1% | +12.4% | +73.5% | 0.1% |
| Kyle Kuzma PTS over 24.5 (25+) | MIL @ SAS | draftkings | 20.00 | 17.86 | 11.64 | 8.6% | 4.7% | 5.6% | +11.9% | +71.8% | 0.2% |
| Khaman Maluach REB over 11.5 (12+) | PHX @ MIN | draftkings | 8.80 | 7.86 | 5.13 | 19.5% | 10.6% | 12.7% | +11.9% | +71.6% | 0.4% |
| Kyle Kuzma AST over 5.5 (6+) | MIL @ SAS | draftkings | 17.00 | 15.31 | 10.11 | 9.9% | 5.5% | 6.5% | +11.1% | +68.1% | 0.2% |
| Desmond Bane PTS over 34.5 (35+) | SAC @ ORL | draftkings | 16.40 | 14.81 | 9.85 | 10.2% | 5.7% | 6.8% | +10.7% | +66.5% | 0.2% |
| Kyle Kuzma PTS over 19.5 (20+) | MIL @ SAS | draftkings | 7.50 | 6.78 | 4.51 | 22.1% | 12.5% | 14.8% | +10.6% | +66.1% | 0.4% |
| Bam Adebayo PR over 44.5 (45+) | CHI @ MIA | draftkings | 14.60 | 13.23 | 8.82 | 11.3% | 6.4% | 7.6% | +10.4% | +65.4% | 0.2% |
| Zion Williamson PA over 39.5 (40+) | MEM @ NOP | draftkings | 16.00 | 14.51 | 9.71 | 10.3% | 5.8% | 6.9% | +10.3% | +64.8% | 0.2% |
| Anthony Black AST over 7.5 (8+) | SAC @ ORL | draftkings | 8.60 | 7.80 | 5.23 | 19.1% | 10.9% | 12.8% | +10.2% | +64.5% | 0.3% |
| Darius Garland PRA over 39.5 (40+) | DEN @ LAC | draftkings | 7.30 | 6.64 | 4.47 | 22.4% | 12.8% | 15.1% | +10.0% | +63.4% | 0.4% |
| Bam Adebayo PTS over 34.5 (35+) | CHI @ MIA | draftkings | 18.80 | 17.09 | 11.51 | 8.7% | 5.0% | 5.9% | +10.0% | +63.3% | 0.1% |
| Luka Doncic STL over 3.5 (4+) | IND @ LAL | draftkings | 13.00 | 11.83 | 7.99 | 12.5% | 7.2% | 8.5% | +9.8% | +62.8% | 0.2% |
| Khaman Maluach REB over 13.5 (14+) | PHX @ MIN | draftkings | 17.60 | 16.05 | 10.87 | 9.2% | 5.3% | 6.2% | +9.6% | +62.0% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Jrue Holiday AST over 5.5 (6+) | POR @ BKN | draftkings | 3.76 | Jrue Holiday | void | 44.7% | +11.0% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Mikal Bridges AST over 3.5 (4+) | NYK @ CLE | draftkings | 2.10 | 1.98 | 1.45 | 69.1% | 44.7% | 50.5% | +6.0% | +45.1% | 1.4% |
| Mikel Brown Jr. PA under 21.5 | POR @ BKN | draftkings | 1.93 | 1.83 | 1.33 | 75.1% | 48.3% | 54.6% | +5.7% | +45.4% | 1.5% |
| Mikel Brown Jr. PR under 19.5 | POR @ BKN | draftkings | 1.96 | 1.86 | 1.35 | 73.9% | 47.6% | 53.8% | +5.6% | +44.9% | 1.5% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| PHI @ CHA | Tue 22 Dec 11:00 | 104.9–108.7 | PHI 39% | 2.55 / 1.65 | CHA -4.5 | 213.5 | CHA +2.5 covers 67%; o212.5 52% |
| NYK @ CLE | Tue 22 Dec 11:00 | 111.8–111.6 | NYK 51% | 1.98 / 2.02 | CLE +0.5 | 223.5 | CLE -2.5 covers 43%; o219.5 58% |
| SAC @ ORL | Tue 22 Dec 11:00 | 104.3–113.4 | SAC 26% | 3.83 / 1.35 | ORL -9.5 | 217.5 | ORL -11.5 covers 43%; o217.5 50% |
| POR @ BKN | Tue 22 Dec 11:30 | 112.6–110.0 | POR 57% | 1.74 / 2.35 | BKN +2.5 | 222.5 | BKN +6.5 covers 60%; o221.5 52% |
| CHI @ MIA | Tue 22 Dec 11:30 | 114.5–123.5 | CHI 26% | 3.84 / 1.35 | MIA -9.5 | 237.5 | MIA -7.5 covers 54%; o235.5 55% |
| PHX @ MIN | Tue 22 Dec 12:00 | 109.9–115.5 | PHX 35% | 2.90 / 1.53 | MIN -5.5 | 225.5 | MIN -9.5 covers 39%; o221.5 58% |
| MEM @ NOP | Tue 22 Dec 12:00 | 118.6–115.2 | MEM 60% | 1.68 / 2.48 | NOP +3.5 | 233.5 | NOP +4.5 covers 53%; o229.5 59% |
| MIL @ SAS | Tue 22 Dec 12:00 | 104.2–120.5 | MIL 12% | 8.14 / 1.14 | SAS -16.5 | 224.5 | SAS -14.5 covers 55%; o223.5 52% |
| IND @ LAL | Tue 22 Dec 14:00 | 110.0–118.8 | IND 26% | 3.79 / 1.36 | LAL -8.5 | 228.5 | LAL -9.5 covers 48%; o228.5 50% |
| DEN @ LAC | Tue 22 Dec 14:30 | 116.6–109.9 | DEN 69% | 1.46 / 3.18 | LAC +6.5 | 226.5 | LAC +8.5 covers 55%; o230.5 41% |

### PHI @ CHA
Out: PJ Hall (CHA), Kon Knueppel (CHA), Liam McNeeley (CHA), Hannes Steinbach (CHA), Joel Embiid (PHI), Ariel Hukporti (PHI)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 104.9–108.7 | PHI 39% | 2.55 / 1.65 | CHA -4.5 | 213.5 | CHA +2.5 covers 67%; o212.5 52% |
| Expected (weighted by chance each plays) | 105.2–108.8 | PHI 40% | 2.52 / 1.66 | CHA -3.5 | 213.5 | CHA +2.5 covers 66%; o212.5 53% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Rayan Rupert (PHI) | Doubtful | 20% | 6.7 | 2.5 | 1.4 | 0.5 | 0.1 | 0.4 | 0.1 | 0.3 | 4.3 | small |

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 97% | 34.5<br><sub>40,33,34,31,33</sub> | 23.3<br><sub>15,19,29,15,31</sub> | 26.5 · –<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>4,4,1,3,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 4.8<br><sub>4,4,2,2,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>0,0,0,1,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.4 | 2.0 | 31.3 |
| VJ Edgecombe | 99% | 34.0<br><sub>36,30,38,34,40</sub> | 13.8<br><sub>15,7,9,5,16</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>6,3,5,3,5</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 4.3<br><sub>6,3,6,4,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>2,1,0,1,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.5 | 0.4 | 1.4 | 23.2 |
| LeBron James | 99% | 32.8<br><sub>36,32,33,29,38</sub> | 18.2<br><sub>28,12,16,14,21</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 6.0<br><sub>4,8,4,1,7</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 5.6<br><sub>4,4,5,6,6</sub> | 6.5<br><sub>o 41% · u 59%</sub> | 1.5<br><sub>5,1,3,2,3</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.5 | 2.6 | 29.8 |
| Jaylen Brown | 99% | 30.7<br><sub>-,-,-,-,25</sub> | 20.4<br><sub>-,-,-,-,6</sub> | 17.5 · –<br><sub>o 53% · u 47%</sub> | 5.3<br><sub>-,-,-,-,3</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 3.2<br><sub>-,-,-,-,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>-,-,-,-,0</sub> |  | 0.9 | 0.4 | 2.5 | 28.9 |
| Dean Wade | 88% | 23.3<br><sub>-,-,-,-,23</sub> | 3.9<br><sub>-,-,-,-,3</sub> | 4.5 · –<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>-,-,-,-,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.3<br><sub>-,-,-,-,4</sub> |  | 0.5<br><sub>-,-,-,-,1</sub> |  | 0.8 | 0.3 | 0.4 | 8.9 |
| Kentavious Caldwell-Pope | 99% | 21.4<br><sub>24,25,30,25,16</sub> | 5.3<br><sub>4,3,11,6,0</sub> | 4.5 · –<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>0,1,2,2,1</sub> |  | 1.3<br><sub>0,1,2,1,2</sub> |  | 0.7<br><sub>1,1,3,0,0</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 0.8 | 0.3 | 0.6 | 8.6 |
| Anfernee Simons | 99% | 19.4<br><sub>20,28,24,20,12</sub> | 8.4<br><sub>0,6,9,8,2</sub> |  | 1.5<br><sub>0,3,2,1,1</sub> |  | 1.2<br><sub>2,1,0,1,0</sub> |  | 1.4<br><sub>0,0,3,2,0</sub> |  | 0.4 | 0.1 | 0.7 | 11.1 |
| Dominick Barlow | 82% | 17.0<br><sub>25,23,14,14,18</sub> | 5.6<br><sub>8,12,6,6,2</sub> | 7.5 · –<br><sub>o 43% · u 57%</sub> | 3.7<br><sub>5,5,2,2,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 0.7<br><sub>0,2,1,0,0</sub> |  | 0.1<br><sub>0,0,0,1,0</sub> |  | 0.6 | 0.6 | 0.6 | 10.0 |
| Adem Bona | 99% | 10.2<br><sub>13,13,8,14,4</sub> | 2.7<br><sub>0,6,2,2,0</sub> |  | 2.5<br><sub>2,3,6,3,0</sub> |  | 0.4<br><sub>0,1,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 0.5 | 5.6 |
| Jabari Walker | 98% | 9.3<br><sub>12,9,7,9,-</sub> | 3.2<br><sub>4,0,0,3,-</sub> |  | 2.4<br><sub>4,2,3,1,-</sub> |  | 0.4<br><sub>0,0,1,0,-</sub> |  | 0.2<br><sub>0,0,0,1,-</sub> |  | 0.3 | 0.1 | 0.3 | 6.0 |
| Justin Edwards | 63% | 7.7<br><sub>-,5,9,12,-</sub> | 2.9<br><sub>-,2,0,6,-</sub> |  | 1.0<br><sub>-,1,0,0,-</sub> |  | 0.4<br><sub>-,0,1,1,-</sub> |  | 0.3<br><sub>-,0,0,2,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.3 |
| Labaron Philon Jr. | 64% | 7.3<br><sub>-,9,3,14,-</sub> | 3.2<br><sub>-,10,2,7,-</sub> |  | 0.9<br><sub>-,1,0,0,-</sub> |  | 0.8<br><sub>-,0,0,2,-</sub> |  | 0.2<br><sub>-,0,0,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.9 |
| Tacko Fall | 72% | 5.9<br><sub>-,7,5,2,-</sub> | 1.9<br><sub>-,2,2,0,-</sub> |  | 1.5<br><sub>-,3,2,0,-</sub> |  | 0.2<br><sub>-,0,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.1 | 0.6 | 0.4 | 3.6 |

</details>

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid | 99% | 33.9<br><sub>32,33,32,36,43</sub> | 16.9<br><sub>8,4,7,14,28</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 8.5<br><sub>14,9,6,8,8</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>1,3,3,6,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>2,0,1,3,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.8 | 0.8 | 2.5 | 28.1 |
| Brandon Miller | 99% | 31.4<br><sub>36,33,32,17,38</sub> | 19.6<br><sub>25,23,23,7,18</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>9,4,13,5,2</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>1,4,6,4,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>4,2,1,1,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.6 | 2.2 | 27.9 |
| Grayson Allen | 99% | 30.5<br><sub>27,29,28,36,39</sub> | 14.3<br><sub>10,16,7,28,8</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>5,0,3,1,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>1,2,5,4,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.5<br><sub>2,4,1,5,0</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.3 | 1.7 | 20.9 |
| Coby White | 84% | 28.7<br><sub>33,30,28,-,36</sub> | 20.5<br><sub>16,21,21,-,30</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>2,2,5,-,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>8,6,2,-,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>2,1,3,-,6</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.2 | 2.8 | 28.6 |
| Moussa Diabate | 96% | 28.5<br><sub>30,26,25,16,36</sub> | 9.6<br><sub>11,10,10,7,5</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 9.8<br><sub>10,16,10,4,9</sub> | 10.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>1,2,0,0,4</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.0 | 1.3 | 21.7 |
| Dennis Schroder | 91% | 20.6<br><sub>21,12,18,23,16</sub> | 7.2<br><sub>12,2,5,6,2</sub> |  | 2.2<br><sub>1,2,2,1,0</sub> |  | 3.4<br><sub>2,4,2,6,4</sub> |  | 0.7<br><sub>2,0,0,2,0</sub> |  | 0.6 | 0.1 | 1.6 | 12.9 |
| Grant Williams | 98% | 18.9<br><sub>19,22,20,29,13</sub> | 6.9<br><sub>2,8,6,11,5</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>4,0,2,4,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.3<br><sub>4,0,1,1,0</sub> |  | 1.1<br><sub>0,2,2,3,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.5 | 0.5 | 0.8 | 11.1 |
| Ryan Kalkbrenner | 99% | 17.5<br><sub>13,18,21,26,17</sub> | 5.0<br><sub>2,5,7,16,4</sub> |  | 5.2<br><sub>2,3,10,13,6</sub> |  | 1.1<br><sub>0,3,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.1 | 0.7 | 11.3 |
| Christian Anderson | 98% | 16.7<br><sub>21,16,19,25,14</sub> | 7.0<br><sub>10,12,14,16,2</sub> |  | 2.0<br><sub>4,3,2,3,3</sub> |  | 2.2<br><sub>1,2,1,4,1</sub> |  | 1.1<br><sub>2,4,4,4,0</sub> |  | 0.4 | 0.2 | 1.0 | 11.2 |
| Royce O'Neale | 26% | 13.3<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 7.2 |
| Tidjane Salaun | 80% | 12.9<br><sub>-,15,14,18,12</sub> | 5.0<br><sub>-,9,9,12,6</sub> |  | 3.0<br><sub>-,2,5,3,2</sub> |  | 0.7<br><sub>-,0,0,3,1</sub> |  | 0.7<br><sub>-,3,3,4,2</sub> |  | 0.3 | 0.2 | 0.5 | 8.7 |
| Sion James | 76% | 11.0<br><sub>8,4,3,14,-</sub> | 2.9<br><sub>0,0,0,4,-</sub> |  | 1.8<br><sub>1,1,0,2,-</sub> |  | 1.1<br><sub>1,0,0,1,-</sub> |  | 0.3<br><sub>0,0,0,1,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.7 |

</details>


### NYK @ CLE
Out: Nae'Qwan Tomlin (CLE), Jalen Brunson (NYK), Jordan Clarkson (NYK), Mohamed Diawara (NYK), Miles McBride (NYK), Landry Shamet (NYK)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Josh Hart PTS over 10.5 (11+) | NYK @ CLE | draftkings | 1.94 | 1.94 | 1.61 | 62.0% | 48.2% | 51.5% | +0.0% | +20.5% | 0.0% |

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Mikal Bridges | 99% | 37.0<br><sub>33,38,41,32,35</sub> | 18.7<br><sub>20,16,30,5,18</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>4,7,3,1,5</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>2,4,3,3,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>1,4,6,1,4</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 1.3 | 0.5 | 1.9 | 27.6 |
| OG Anunoby | 99% | 35.9<br><sub>-,26,31,34,33</sub> | 21.6<br><sub>-,21,17,20,10</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 5.5<br><sub>-,8,5,10,2</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>-,1,3,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.7<br><sub>-,7,4,2,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.5 | 0.8 | 2.0 | 29.8 |
| Karl-Anthony Towns | 99% | 35.1<br><sub>38,31,28,36,33</sub> | 25.5<br><sub>33,15,17,16,23</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 13.8<br><sub>10,15,13,11,15</sub> | 12.5<br><sub>o 55% · u 45%</sub> | 5.0<br><sub>6,1,2,4,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>3,0,0,1,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.8 | 3.2 | 44.3 |
| Josh Hart | 99% | 34.8<br><sub>27,32,27,35,32</sub> | 12.8<br><sub>11,2,4,18,5</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 7.2<br><sub>2,5,7,4,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 6.3<br><sub>5,1,9,2,8</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>1,0,0,5,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.2 | 2.0 | 26.3 |
| Tyler Kolek | 80% | 23.6<br><sub>-,17,12,9,17</sub> | 9.2<br><sub>-,11,3,2,6</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 2.9<br><sub>-,1,2,0,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 6.3<br><sub>-,4,4,3,4</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>-,1,0,0,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.8 | 0.1 | 1.3 | 18.4 |
| Jose Alvarado | 86% | 22.0<br><sub>11,6,-,1,17</sub> | 9.0<br><sub>5,0,-,0,8</sub> | 6.5 · –<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>0,0,-,0,1</sub> |  | 3.3<br><sub>2,0,-,0,1</sub> |  | 1.3<br><sub>1,0,-,0,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.2 | 1.2 | 14.7 |
| James Wiseman | 86% | 18.8<br><sub>-,6,17,12,15</sub> | 6.9<br><sub>-,1,6,4,4</sub> |  | 6.2<br><sub>-,3,6,6,8</sub> |  | 0.8<br><sub>-,0,2,0,1</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.9 | 1.1 | 13.9 |
| Dalton Knecht | 64% | 16.5<br><sub>3,-,4,12,17</sub> | 6.7<br><sub>0,-,0,7,3</sub> |  | 2.4<br><sub>0,-,0,1,3</sub> |  | 0.8<br><sub>0,-,1,0,0</sub> |  | 1.0<br><sub>0,-,0,1,1</sub> |  | 0.3 | 0.3 | 0.6 | 9.9 |
| Andre Drummond | 52% | 16.4<br><sub>10,12,-,-,-</sub> | 5.2<br><sub>0,2,-,-,-</sub> |  | 7.0<br><sub>1,5,-,-,-</sub> |  | 0.9<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.5 | 0.6 | 0.9 | 13.1 |
| Pacome Dadiet | 58% | 14.7<br><sub>4,-,2,-,4</sub> | 5.6<br><sub>0,-,0,-,0</sub> |  | 2.0<br><sub>0,-,0,-,0</sub> |  | 1.0<br><sub>0,-,0,-,0</sub> |  | 0.7<br><sub>0,-,0,-,0</sub> |  | 0.4 | 0.1 | 0.5 | 8.7 |
| Jaden Akins | 30% | 11.4<br><sub>-,-,-,-,-</sub> | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 1.4 |
| Tyler Nickel | 67% | 10.3<br><sub>-,-,-,1,-</sub> | 3.6<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.2 | 0.4 | 4.6 |

</details>

<details><summary>CLE players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell | 99% | 34.4<br><sub>29,37,36,34,35</sub> | 23.3<br><sub>20,38,23,18,26</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>5,4,6,3,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.0<br><sub>3,4,7,7,3</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>2,6,2,3,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.4 | 0.4 | 2.6 | 32.7 |
| James Harden | 99% | 34.1<br><sub>26,37,36,33,36</sub> | 18.5<br><sub>20,16,24,26,13</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>5,3,5,4,7</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 6.6<br><sub>4,9,9,7,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>2,3,3,4,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.5 | 3.0 | 29.6 |
| Evan Mobley | 99% | 31.5<br><sub>25,36,35,35,29</sub> | 15.1<br><sub>2,25,12,24,12</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 7.6<br><sub>6,10,8,12,6</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 3.4<br><sub>1,4,4,2,4</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.4<br><sub>0,1,2,3,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.7 | 1.3 | 1.6 | 26.0 |
| Jarrett Allen | 98% | 27.7<br><sub>24,24,32,28,28</sub> | 11.8<br><sub>7,4,15,14,12</sub> | 13.5 · –<br><sub>o 44% · u 56%</sub> | 8.0<br><sub>4,3,12,7,7</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>1,0,2,3,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.1 | 1.2 | 21.4 |
| Peyton Watson | 98% | 24.9<br><sub>22,31,21,18,30</sub> | 10.8<br><sub>2,7,10,7,17</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>4,4,2,4,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>1,4,0,1,0</sub> |  | 1.2<br><sub>0,0,0,1,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.7 | 1.0 | 1.2 | 16.2 |
| Sam Merrill | 99% | 24.9<br><sub>18,28,30,30,32</sub> | 8.4<br><sub>4,6,12,12,6</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>1,4,2,3,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>1,2,2,2,5</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.5<br><sub>0,0,4,4,2</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.8 | 0.2 | 0.6 | 12.6 |
| Meleek Thomas | 98% | 18.9<br><sub>-,21,17,18,23</sub> | 8.9<br><sub>-,6,13,8,16</sub> | 9.5 · –<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>-,3,2,2,3</sub> |  | 1.4<br><sub>-,2,1,0,2</sub> |  | 1.3<br><sub>-,0,2,2,3</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.8 | 0.1 | 0.9 | 12.3 |
| Thomas Bryant | 66% | 13.0<br><sub>-,-,-,15,13</sub> | 5.7<br><sub>-,-,-,5,5</sub> |  | 3.5<br><sub>-,-,-,2,2</sub> |  | 0.6<br><sub>-,-,-,2,0</sub> |  | 0.6<br><sub>-,-,-,1,0</sub> |  | 0.3 | 0.4 | 0.5 | 9.8 |
| Jaylon Tyson | 67% | 11.7<br><sub>29,-,13,3,-</sub> | 4.1<br><sub>10,-,0,0,-</sub> |  | 1.8<br><sub>3,-,0,0,-</sub> |  | 0.9<br><sub>2,-,0,0,-</sub> |  | 0.4<br><sub>2,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.6 | 6.9 |
| Craig Porter Jr. | 64% | 10.2<br><sub>-,-,-,17,14</sub> | 2.5<br><sub>-,-,-,11,2</sub> |  | 1.8<br><sub>-,-,-,3,2</sub> |  | 1.7<br><sub>-,-,-,3,2</sub> |  | 0.1<br><sub>-,-,-,1,0</sub> |  | 0.4 | 0.3 | 0.6 | 6.0 |
| Mario Hezonja | 52% | 7.9<br><sub>15,-,-,3,-</sub> | 3.2<br><sub>4,-,-,3,-</sub> |  | 2.1<br><sub>5,-,-,0,-</sub> |  | 0.6<br><sub>1,-,-,0,-</sub> |  | 0.3<br><sub>0,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 6.0 |
| Norchad Omier | 66% | 7.6<br><sub>17,15,15,3,-</sub> | 2.3<br><sub>8,2,4,2,-</sub> |  | 2.4<br><sub>9,5,5,0,-</sub> |  | 0.7<br><sub>1,2,0,1,-</sub> |  | 0.1<br><sub>1,0,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.4 |
| Tyrese Proctor | 76% | 7.6<br><sub>27,6,5,3,-</sub> | 2.9<br><sub>6,0,0,0,-</sub> |  | 1.0<br><sub>4,0,1,2,-</sub> |  | 0.8<br><sub>1,0,0,0,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 0.2 | 0.0 | 0.3 | 4.7 |
| Zack Austin | 76% | 6.1<br><sub>9,5,-,-,-</sub> | 2.4<br><sub>6,2,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>1,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 3.0 |
| Ernest Udeh Jr. | 58% | 5.9<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 3.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 1.1 | 0.2 | 2.4 | 3.8 |
| Khalifa Diop | 52% | 5.4<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.5 | 3.9 |

</details>


### SAC @ ORL
Out: Paolo Banchero (ORL), Goga Bitadze (ORL), Jonathan Isaac (ORL), Noah Penda (ORL), Franz Wagner (ORL), Keegan Murray (SAC), Ben Simmons (SAC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Anthony Black 3PM over 1.5 (2+) | SAC @ ORL | draftkings | 2.25 | 2.06 | 2.26 | 44.3% | 49.9% | 48.6% | +9.3% | -0.4% | 1.9% |
| Anthony Black AST over 4.5 (5+) | SAC @ ORL | draftkings | 2.08 | 2.08 | 1.70 | 58.7% | 44.9% | 48.2% | +0.2% | +22.1% | 0.1% |
| Nikola Vucevic REB under 8.5 | SAC @ ORL | draftkings | 1.93 | 1.93 | 1.59 | 62.8% | 48.3% | 51.7% | +0.1% | +21.5% | 0.0% |

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 36.8<br><sub>37,41,38,34,37</sub> | 23.0<br><sub>22,29,36,10,20</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>3,8,5,3,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 6.7<br><sub>5,7,5,7,11</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>2,4,7,0,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.3 | 3.1 | 33.3 |
| De'Andre Hunter | 98% | 34.4<br><sub>37,37,34,33,36</sub> | 14.1<br><sub>26,25,14,14,12</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>10,4,2,7,6</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>4,1,1,1,3</sub> |  | 1.9<br><sub>3,3,3,4,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.3 | 1.7 | 20.7 |
| Zach LaVine | 91% | 31.5<br><sub>-,-,32,29,27</sub> | 17.3<br><sub>-,-,20,14,24</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>-,-,8,3,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.5<br><sub>-,-,3,2,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.4<br><sub>-,-,3,4,5</sub> |  | 0.8 | 0.3 | 1.9 | 23.1 |
| Domantas Sabonis | 99% | 30.3<br><sub>30,29,19,21,37</sub> | 13.5<br><sub>8,5,6,12,22</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 11.4<br><sub>13,13,7,10,19</sub> | 11.5<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>4,1,1,2,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.4 | 2.4 | 28.9 |
| Precious Achiuwa | 99% | 26.3<br><sub>30,20,25,17,37</sub> | 10.8<br><sub>9,9,8,12,21</sub> |  | 6.5<br><sub>5,7,6,8,11</sub> |  | 1.4<br><sub>2,1,0,1,2</sub> |  | 0.3<br><sub>0,0,0,0,1</sub> |  | 1.0 | 0.9 | 1.2 | 18.7 |
| Maxime Raynaud | 98% | 18.4<br><sub>15,19,24,23,11</sub> | 8.1<br><sub>4,11,16,10,6</sub> |  | 5.0<br><sub>2,3,6,9,4</sub> |  | 1.3<br><sub>5,2,5,0,2</sub> |  | 0.3<br><sub>0,0,2,0,0</sub> |  | 0.4 | 0.4 | 1.1 | 14.4 |
| Leaky Black | 98% | 16.7<br><sub>16,15,19,3,20</sub> | 3.7<br><sub>4,2,1,0,8</sub> |  | 2.6<br><sub>1,2,4,1,4</sub> |  | 1.1<br><sub>0,0,4,1,1</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 1.1 | 0.5 | 0.4 | 7.4 |
| Emanuel Sharp | 99% | 15.1<br><sub>9,11,19,19,13</sub> | 4.5<br><sub>0,9,2,7,3</sub> |  | 1.4<br><sub>1,1,1,1,4</sub> |  | 0.7<br><sub>0,0,1,1,0</sub> |  | 0.6<br><sub>0,1,0,1,1</sub> |  | 0.6 | 0.2 | 0.6 | 6.6 |
| Malik Monk | 80% | 14.7<br><sub>-,12,8,19,11</sub> | 7.1<br><sub>-,4,0,12,7</sub> |  | 1.3<br><sub>-,1,0,2,2</sub> |  | 2.4<br><sub>-,1,0,2,3</sub> |  | 0.8<br><sub>-,0,0,1,1</sub> |  | 0.5 | 0.2 | 1.1 | 10.8 |
| Gabe Vincent | 93% | 13.2<br><sub>15,17,15,16,11</sub> | 4.4<br><sub>9,0,0,8,0</sub> |  | 1.1<br><sub>0,0,4,0,0</sub> |  | 1.2<br><sub>5,3,1,2,2</sub> |  | 0.6<br><sub>1,0,0,1,0</sub> |  | 0.5 | 0.1 | 0.6 | 6.7 |
| Jonathan Mogbo | 52% | 11.0<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.3 | 0.4 | 5.5 |
| Dylan Cardwell | 67% | 9.5<br><sub>3,-,5,4,-</sub> | 2.3<br><sub>0,-,2,0,-</sub> |  | 3.3<br><sub>1,-,0,1,-</sub> |  | 0.6<br><sub>0,-,0,0,-</sub> |  | 0.0<br><sub>0,-,0,0,-</sub> |  | 0.3 | 0.7 | 0.5 | 6.1 |
| Daeqwon Plowden | 58% | 9.3<br><sub>13,-,2,7,-</sub> | 3.2<br><sub>3,-,5,3,-</sub> |  | 1.1<br><sub>1,-,1,0,-</sub> |  | 0.4<br><sub>0,-,0,1,-</sub> |  | 0.3<br><sub>1,-,0,1,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.6 |
| Sean Pedulla | 16% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 5.9 |
| Alex Karaban | 52% | 6.8<br><sub>-,-,-,3,-</sub> | 0.9<br><sub>-,-,-,0,-</sub> |  | 1.0<br><sub>-,-,-,1,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.2 |

</details>

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Desmond Bane | 99% | 35.4<br><sub>36,28,31,37,35</sub> | 22.6<br><sub>20,18,22,12,22</sub> | 19.5 · –<br><sub>o 53% · u 47%</sub> | 4.2<br><sub>4,3,3,5,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>4,4,3,4,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.8<br><sub>4,4,7,2,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.5 | 2.0 | 30.9 |
| Tristan da Silva | 98% | 34.7<br><sub>32,33,25,33,36</sub> | 16.1<br><sub>15,17,7,12,17</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>3,5,1,4,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>2,5,0,1,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 3.0<br><sub>5,3,1,3,3</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.3 | 1.4 | 22.9 |
| Wendell Carter Jr. | 99% | 33.3<br><sub>31,26,21,-,35</sub> | 12.7<br><sub>6,7,11,-,7</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 9.3<br><sub>10,7,8,-,10</sub> | 8.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>1,0,0,-,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9<br><sub>0,1,3,-,1</sub> |  | 0.9 | 0.9 | 1.5 | 24.1 |
| Anthony Black | 99% | 32.1<br><sub>30,31,31,33,26</sub> | 14.8<br><sub>10,26,7,9,4</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 4.8<br><sub>8,3,3,5,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 5.3<br><sub>6,8,1,5,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>2,5,0,1,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.6 | 0.7 | 2.0 | 25.0 |
| Jalen Suggs | 99% | 31.7<br><sub>27,31,26,36,32</sub> | 17.9<br><sub>22,26,11,45,21</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 5.4<br><sub>5,10,3,7,9</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 5.8<br><sub>4,7,7,7,3</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>5,3,1,3,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.8 | 0.6 | 3.0 | 29.1 |
| Nikola Vucevic | 93% | 25.2<br><sub>11,13,12,33,31</sub> | 9.7<br><sub>0,4,13,6,3</sub> | 11.5 · –<br><sub>o 43% · u 57%</sub> | 7.7<br><sub>5,5,6,11,9</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>1,2,2,2,6</sub> |  | 1.0<br><sub>0,0,1,0,1</sub> |  | 0.5 | 0.6 | 1.0 | 20.1 |
| Kevin Porter Jr. | 91% | 23.6<br><sub>17,21,21,18,23</sub> | 12.8<br><sub>14,10,15,4,13</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>1,5,4,1,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 4.5<br><sub>2,0,6,1,1</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 0.8<br><sub>0,2,2,0,0</sub> |  | 1.4 | 0.3 | 2.0 | 21.3 |
| Jevon Carter | 71% | 15.5<br><sub>6,12,19,17,-</sub> | 5.7<br><sub>3,2,9,2,-</sub> |  | 1.5<br><sub>0,1,0,0,-</sub> |  | 1.8<br><sub>1,3,3,1,-</sub> |  | 0.9<br><sub>0,0,2,0,-</sub> |  | 0.7 | 0.2 | 0.5 | 9.1 |
| Jamal Cain | 52% | 13.8<br><sub>2,4,7,-,-</sub> | 5.0<br><sub>0,3,1,-,-</sub> |  | 2.6<br><sub>0,1,0,-,-</sub> |  | 0.7<br><sub>0,0,0,-,-</sub> |  | 0.5<br><sub>0,1,0,-,-</sub> |  | 0.4 | 0.2 | 0.6 | 8.2 |
| Jase Richardson | 52% | 12.5<br><sub>2,4,8,-,-</sub> | 4.5<br><sub>4,4,4,-,-</sub> |  | 1.4<br><sub>0,0,2,-,-</sub> |  | 1.5<br><sub>0,0,2,-,-</sub> |  | 0.3<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.2 | 0.5 | 7.4 |
| Alex Morales | 52% | 9.8<br><sub>-,4,4,-,-</sub> | 2.2<br><sub>-,0,0,-,-</sub> |  | 1.7<br><sub>-,1,0,-,-</sub> |  | 0.8<br><sub>-,0,1,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.8 |
| Colin Castleton | 48% | 7.7<br><sub>-,4,3,-,-</sub> | 2.6<br><sub>-,0,3,-,-</sub> |  | 2.3<br><sub>-,1,1,-,-</sub> |  | 0.5<br><sub>-,0,0,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.3 |

</details>


### POR @ BKN
Out: Nolan Traore (BKN), Vit Krejci (POR), Damian Lillard (POR), Shaedon Sharpe (POR), Chris Youngblood (POR)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Day'Ron Sharpe REB under 8.5 | POR @ BKN | draftkings | 2.02 | 2.01 | 1.63 | 61.3% | 46.3% | 49.8% | +0.6% | +23.8% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.6–110.0 | POR 57% | 1.74 / 2.35 | BKN +2.5 | 222.5 | BKN +6.5 covers 60%; o221.5 52% |
| Expected (weighted by chance each plays) | 113.4–110.2 | POR 59% | 1.70 / 2.43 | BKN +3.5 | 223.5 | BKN +6.5 covers 59%; o221.5 55% |
| if Jrue Holiday plays | 114.0–110.6 | POR 60% | 1.68 / 2.48 | BKN +3.5 | 224.5 | BKN +6.5 covers 58%; o221.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jrue Holiday (POR) | Questionable | 55% | 29.6 | 13.7 | 4.2 | 5.4 | 2.0 | 1.2 | 0.2 | 2.3 | 23.3 | full tables below |

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Toumani Camara | 99% | 35.6<br><sub>32,37,35,37,39</sub> | 15.0<br><sub>17,20,13,18,23</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>4,4,4,6,3</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>3,2,2,0,2</sub> |  | 2.6<br><sub>4,4,3,6,7</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.3 | 0.6 | 1.8 | 21.9 |
| Deni Avdija | 96% | 35.1<br><sub>33,35,37,36,40</sub> | 27.1<br><sub>27,25,25,22,16</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 7.3<br><sub>9,8,3,10,12</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 7.4<br><sub>4,11,6,7,9</sub> | 5.5<br><sub>o 58% · u 42%</sub> | 2.2<br><sub>3,3,1,1,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.0 | 0.6 | 4.1 | 41.7 |
| Ja Morant | 91% | 34.9<br><sub>32,39,34,36,39</sub> | 23.8<br><sub>12,20,21,21,31</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>3,1,7,5,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 7.7<br><sub>0,7,4,13,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>0,2,1,1,4</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.3 | 3.8 | 35.2 |
| Donovan Clingan | 99% | 30.2<br><sub>27,31,27,30,31</sub> | 11.7<br><sub>6,10,13,9,4</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 11.2<br><sub>10,12,8,9,10</sub> | 10.5<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>3,3,3,3,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.8<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 52% · u 48%</sub> | 0.7 | 1.9 | 1.5 | 25.4 |
| Scoot Henderson | 99% | 29.6<br><sub>21,25,29,22,29</sub> | 15.5<br><sub>9,19,11,6,18</sub> |  | 3.1<br><sub>3,3,4,1,3</sub> |  | 3.5<br><sub>3,2,2,4,3</sub> |  | 2.0<br><sub>1,5,2,2,2</sub> |  | 0.9 | 0.3 | 2.4 | 22.0 |
| Sidy Cissoko | 99% | 26.3<br><sub>27,29,24,27,14</sub> | 7.5<br><sub>14,3,9,8,2</sub> |  | 3.5<br><sub>2,7,5,4,2</sub> |  | 1.9<br><sub>3,5,0,0,1</sub> |  | 1.0<br><sub>4,0,1,2,0</sub> |  | 1.0 | 0.4 | 1.1 | 13.0 |
| Jayson Kent | 88% | 21.4<br><sub>8,26,26,34,18</sub> | 7.5<br><sub>3,14,10,14,6</sub> |  | 2.8<br><sub>1,4,5,4,4</sub> |  | 0.7<br><sub>0,0,1,1,0</sub> |  | 1.3<br><sub>1,4,2,4,2</sub> |  | 0.7 | 0.1 | 0.9 | 11.0 |
| Robert Williams III | 91% | 18.4<br><sub>19,13,15,15,21</sub> | 6.0<br><sub>3,0,0,10,10</sub> |  | 6.7<br><sub>10,2,7,7,10</sub> |  | 1.1<br><sub>0,1,0,1,2</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.3 | 0.8 | 13.8 |
| Micah Potter | 58% | 9.9<br><sub>16,5,1,-,-</sub> | 3.5<br><sub>2,3,0,-,-</sub> |  | 2.6<br><sub>5,1,0,-,-</sub> |  | 0.6<br><sub>2,0,0,-,-</sub> |  | 0.3<br><sub>0,1,0,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.7 |
| Branden Carlson | 52% | 8.1<br><sub>5,-,8,-,-</sub> | 2.4<br><sub>0,-,3,-,-</sub> |  | 2.0<br><sub>2,-,1,-,-</sub> |  | 0.4<br><sub>1,-,1,-,-</sub> |  | 0.1<br><sub>0,-,1,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 4.8 |
| Yang Hansen | 48% | 7.3<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.7 | 4.7 |

</details>

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 31.9<br><sub>42,32,35,35,37</sub> | 20.7<br><sub>32,26,25,28,24</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 6.1<br><sub>6,8,11,5,9</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>4,4,1,3,3</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.5<br><sub>1,2,3,2,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.2 | 3.0 | 30.6 |
| Trey Murphy III | 99% | 30.3<br><sub>34,34,-,33,35</sub> | 14.7<br><sub>22,12,-,19,13</sub> | 17.5 · –<br><sub>o 43% · u 57%</sub> | 4.4<br><sub>5,4,-,5,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>2,3,-,3,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>5,2,-,4,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.6 | 0.4 | 1.6 | 21.7 |
| Mikel Brown Jr. | 99% | 25.7<br><sub>34,30,31,31,32</sub> | 13.6<br><sub>29,18,22,21,20</sub> | 17.5 · –<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>1,5,2,2,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>5,4,8,1,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>5,4,3,5,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.2 | 1.8 | 19.4 |
| Day'Ron Sharpe | 99% | 24.4<br><sub>34,27,27,34,27</sub> | 10.1<br><sub>2,13,5,9,9</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 7.8<br><sub>13,9,8,11,13</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>3,1,4,6,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.2<br><sub>0,1,0,0,0</sub> |  | 1.3 | 1.0 | 1.6 | 21.4 |
| Noah Clowney | 99% | 22.2<br><sub>31,28,38,19,27</sub> | 8.2<br><sub>9,9,21,3,6</sub> |  | 3.5<br><sub>3,3,4,3,7</sub> |  | 1.2<br><sub>1,2,1,0,3</sub> |  | 1.1<br><sub>2,2,2,1,1</sub> |  | 0.7 | 0.6 | 0.9 | 13.0 |
| Danny Wolf | 98% | 20.6<br><sub>33,32,15,32,20</sub> | 7.6<br><sub>21,8,0,10,5</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 4.7<br><sub>12,6,3,4,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>5,4,0,2,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.0<br><sub>6,2,0,2,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.6 | 0.5 | 1.2 | 14.3 |
| Jordan Poole | 98% | 18.2<br><sub>17,8,23,16,20</sub> | 9.9<br><sub>8,3,10,8,8</sub> |  | 1.6<br><sub>3,1,1,2,2</sub> |  | 2.0<br><sub>3,2,2,0,0</sub> |  | 1.4<br><sub>1,1,2,2,2</sub> |  | 0.7 | 0.2 | 1.3 | 13.5 |
| Egor Demin | 99% | 17.0<br><sub>17,17,27,21,-</sub> | 7.8<br><sub>5,10,19,16,-</sub> |  | 1.8<br><sub>0,0,4,0,-</sub> |  | 2.2<br><sub>2,4,3,2,-</sub> |  | 1.0<br><sub>0,2,2,4,-</sub> |  | 0.7 | 0.2 | 1.4 | 11.8 |
| Keon Ellis | 98% | 14.9<br><sub>16,10,23,4,21</sub> | 3.6<br><sub>0,0,0,2,6</sub> |  | 1.5<br><sub>4,1,2,0,2</sub> |  | 1.1<br><sub>1,0,2,0,4</sub> |  | 0.4<br><sub>0,0,0,0,2</sub> |  | 0.8 | 0.4 | 0.4 | 6.3 |
| Grant Nelson | 98% | 13.0<br><sub>16,-,21,14,15</sub> | 3.3<br><sub>2,-,6,2,4</sub> |  | 2.9<br><sub>3,-,2,6,3</sub> |  | 1.8<br><sub>5,-,0,4,3</sub> |  | 0.1<br><sub>0,-,0,0,1</sub> |  | 0.4 | 0.7 | 0.6 | 8.0 |
| Moritz Wagner | 98% | 9.4<br><sub>-,-,-,-,6</sub> | 5.5<br><sub>-,-,-,-,2</sub> |  | 2.1<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 8.3 |
| Ben Saraf | 48% | 7.8<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.8 | 5.4 |
| Drake Powell | 52% | 7.0<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.2 |
| Josh Minott | 38% | 6.8<br><sub>-,8,-,-,-</sub> | 3.4<br><sub>-,3,-,-,-</sub> |  | 1.2<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,1,-,-,-</sub> |  | 0.5 | 0.2 | 0.3 | 5.0 |
| Chaney Johnson | 52% | 6.3<br><sub>-,9,1,-,-</sub> | 2.0<br><sub>-,3,0,-,-</sub> |  | 1.1<br><sub>-,1,0,-,-</sub> |  | 0.4<br><sub>-,1,0,-,-</sub> |  | 0.1<br><sub>-,1,0,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.4 |
| Tyler Bilodeau | 48% | 5.6<br><sub>1,5,-,-,-</sub> | 2.8<br><sub>0,0,-,-,-</sub> |  | 1.3<br><sub>0,2,-,-,-</sub> |  | 0.5<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 4.5 |
| Joshua Jefferson | 52% | 5.5<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.2 | 0.9 |

</details>

<details><summary>if Jrue Holiday plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle (BKN) | 99% | 31.9<br><sub>42,32,35,35,37</sub> | 20.8<br><sub>32,26,25,28,24</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 6.1<br><sub>6,8,11,5,9</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>4,4,1,3,3</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.5<br><sub>1,2,3,2,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.2 | 3.0 | 30.8 |
| Trey Murphy III (BKN) | 99% | 30.4<br><sub>34,34,-,33,35</sub> | 14.7<br><sub>22,12,-,19,13</sub> | 17.5 · –<br><sub>o 43% · u 57%</sub> | 4.4<br><sub>5,4,-,5,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>2,3,-,3,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>5,2,-,4,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.6 | 0.4 | 1.6 | 21.7 |
| Mikel Brown Jr. (BKN) | 99% | 25.6<br><sub>34,30,31,31,32</sub> | 13.6<br><sub>29,18,22,21,20</sub> | 17.5 · –<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>1,5,2,2,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>5,4,8,1,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>5,4,3,5,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.2 | 1.8 | 19.3 |
| Day'Ron Sharpe (BKN) | 99% | 24.4<br><sub>34,27,27,34,27</sub> | 10.2<br><sub>2,13,5,9,9</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 7.8<br><sub>13,9,8,11,13</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>3,1,4,6,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.2<br><sub>0,1,0,0,0</sub> |  | 1.3 | 1.0 | 1.5 | 21.5 |
| Noah Clowney (BKN) | 99% | 22.2<br><sub>31,28,38,19,27</sub> | 8.3<br><sub>9,9,21,3,6</sub> |  | 3.6<br><sub>3,3,4,3,7</sub> |  | 1.2<br><sub>1,2,1,0,3</sub> |  | 1.1<br><sub>2,2,2,1,1</sub> |  | 0.7 | 0.6 | 0.9 | 13.1 |
| Danny Wolf (BKN) | 98% | 20.7<br><sub>33,32,15,32,20</sub> | 7.6<br><sub>21,8,0,10,5</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 4.8<br><sub>12,6,3,4,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>5,4,0,2,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.0<br><sub>6,2,0,2,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.6 | 0.5 | 1.2 | 14.3 |
| Jordan Poole (BKN) | 98% | 18.2<br><sub>17,8,23,16,20</sub> | 9.9<br><sub>8,3,10,8,8</sub> |  | 1.6<br><sub>3,1,1,2,2</sub> |  | 2.0<br><sub>3,2,2,0,0</sub> |  | 1.4<br><sub>1,1,2,2,2</sub> |  | 0.7 | 0.2 | 1.3 | 13.5 |
| Egor Demin (BKN) | 99% | 16.9<br><sub>17,17,27,21,-</sub> | 7.8<br><sub>5,10,19,16,-</sub> |  | 1.8<br><sub>0,0,4,0,-</sub> |  | 2.2<br><sub>2,4,3,2,-</sub> |  | 1.0<br><sub>0,2,2,4,-</sub> |  | 0.8 | 0.2 | 1.4 | 11.8 |
| Keon Ellis (BKN) | 98% | 14.9<br><sub>16,10,23,4,21</sub> | 3.7<br><sub>0,0,0,2,6</sub> |  | 1.5<br><sub>4,1,2,0,2</sub> |  | 1.1<br><sub>1,0,2,0,4</sub> |  | 0.4<br><sub>0,0,0,0,2</sub> |  | 0.8 | 0.4 | 0.4 | 6.3 |
| Grant Nelson (BKN) | 98% | 12.9<br><sub>16,-,21,14,15</sub> | 3.3<br><sub>2,-,6,2,4</sub> |  | 2.9<br><sub>3,-,2,6,3</sub> |  | 1.8<br><sub>5,-,0,4,3</sub> |  | 0.1<br><sub>0,-,0,0,1</sub> |  | 0.4 | 0.7 | 0.6 | 8.0 |
| Moritz Wagner (BKN) | 98% | 9.5<br><sub>-,-,-,-,6</sub> | 5.4<br><sub>-,-,-,-,2</sub> |  | 2.1<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.2 | 0.6 | 8.3 |
| Ben Saraf (BKN) | 48% | 7.6<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.8 | 5.2 |
| Josh Minott (BKN) | 38% | 7.0<br><sub>-,8,-,-,-</sub> | 3.5<br><sub>-,3,-,-,-</sub> |  | 1.2<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,1,-,-,-</sub> |  | 0.5 | 0.2 | 0.4 | 5.2 |
| Drake Powell (BKN) | 52% | 7.0<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.2 |
| Chaney Johnson (BKN) | 52% | 6.4<br><sub>-,9,1,-,-</sub> | 2.0<br><sub>-,3,0,-,-</sub> |  | 1.1<br><sub>-,1,0,-,-</sub> |  | 0.4<br><sub>-,1,0,-,-</sub> |  | 0.1<br><sub>-,1,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 3.5 |
| Joshua Jefferson (BKN) | 52% | 5.6<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.2 | 0.9 |
| Tyler Bilodeau (BKN) | 48% | 5.5<br><sub>1,5,-,-,-</sub> | 2.7<br><sub>0,0,-,-,-</sub> |  | 1.3<br><sub>0,2,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 4.5 |
| Toumani Camara (POR) | 99% | 32.9<br><sub>32,37,35,37,39</sub> | 13.4<br><sub>17,20,13,18,23</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>4,4,4,6,3</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>3,2,2,0,2</sub> |  | 2.3<br><sub>4,4,3,6,7</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.5 | 1.5 | 19.6 |
| Deni Avdija (POR) | 96% | 32.6<br><sub>33,35,37,36,40</sub> | 24.8<br><sub>27,25,25,22,16</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 6.7<br><sub>9,8,3,10,12</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 6.4<br><sub>4,11,6,7,9</sub> | 5.5<br><sub>o 58% · u 42%</sub> | 2.0<br><sub>3,3,1,1,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.0 | 0.5 | 3.6 | 37.9 |
| Ja Morant (POR) | 91% | 31.6<br><sub>32,39,34,36,39</sub> | 20.7<br><sub>12,20,21,21,31</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>3,1,7,5,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 6.8<br><sub>0,7,4,13,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>0,2,1,1,4</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.3 | 3.3 | 30.9 |
| Jrue Holiday (POR) | 100% | 29.6<br><sub>-,-,-,-,34</sub> | 13.7<br><sub>-,-,-,-,9</sub> | 13.5 · – | 4.2<br><sub>-,-,-,-,9</sub> | 4.5 | 5.4<br><sub>-,-,-,-,6</sub> | 3.5 | 2.0<br><sub>-,-,-,-,1</sub> | 1.5 | 1.2 | 0.2 | 2.3 | 23.3 |
| Donovan Clingan (POR) | 99% | 28.0<br><sub>27,31,27,30,31</sub> | 10.9<br><sub>6,10,13,9,4</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 10.5<br><sub>10,12,8,9,10</sub> | 10.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>3,3,3,3,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.7<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 52% · u 48%</sub> | 0.7 | 1.8 | 1.2 | 23.5 |
| Scoot Henderson (POR) | 99% | 26.6<br><sub>21,25,29,22,29</sub> | 13.8<br><sub>9,19,11,6,18</sub> |  | 2.7<br><sub>3,3,4,1,3</sub> |  | 3.1<br><sub>3,2,2,4,3</sub> |  | 1.8<br><sub>1,5,2,2,2</sub> |  | 0.9 | 0.2 | 2.1 | 19.6 |
| Sidy Cissoko (POR) | 99% | 21.5<br><sub>27,29,24,27,14</sub> | 6.4<br><sub>14,3,9,8,2</sub> |  | 2.9<br><sub>2,7,5,4,2</sub> |  | 1.7<br><sub>3,5,0,0,1</sub> |  | 0.8<br><sub>4,0,1,2,0</sub> |  | 0.8 | 0.3 | 0.8 | 10.9 |
| Jayson Kent (POR) | 88% | 17.9<br><sub>8,26,26,34,18</sub> | 6.5<br><sub>3,14,10,14,6</sub> |  | 2.3<br><sub>1,4,5,4,4</sub> |  | 0.6<br><sub>0,0,1,1,0</sub> |  | 1.1<br><sub>1,4,2,4,2</sub> |  | 0.6 | 0.1 | 0.8 | 9.4 |
| Robert Williams III (POR) | 91% | 17.3<br><sub>19,13,15,15,21</sub> | 6.0<br><sub>3,0,0,10,10</sub> |  | 6.6<br><sub>10,2,7,7,10</sub> |  | 1.0<br><sub>0,1,0,1,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.2 | 0.8 | 13.5 |
| Micah Potter (POR) | 58% | 7.2<br><sub>16,5,1,-,-</sub> | 2.8<br><sub>2,3,0,-,-</sub> |  | 1.9<br><sub>5,1,0,-,-</sub> |  | 0.5<br><sub>2,0,0,-,-</sub> |  | 0.2<br><sub>0,1,0,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.1 |
| Branden Carlson (POR) | 52% | 6.3<br><sub>5,-,8,-,-</sub> | 2.0<br><sub>0,-,3,-,-</sub> |  | 1.5<br><sub>2,-,1,-,-</sub> |  | 0.3<br><sub>1,-,1,-,-</sub> |  | 0.1<br><sub>0,-,1,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.8 |
| Yang Hansen (POR) | 48% | 6.0<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.6 | 4.0 |

</details>


### CHI @ MIA
Out: Andrew Wiggins (MIA), Tobe Awaka (CHI), Jaylin Sellers (CHI), Jalen Smith (CHI), Caleb Wilson (CHI)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nic Claxton BLK under 0.5 | CHI @ MIA | draftkings | 2.78 | 2.71 | 2.11 | 47.5% | 33.6% | 36.9% | +2.5% | +32.0% | 0.4% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 114.5–123.5 | CHI 26% | 3.84 / 1.35 | MIA -9.5 | 237.5 | MIA -7.5 covers 54%; o235.5 55% |
| Expected (weighted by chance each plays) | 114.3–123.7 | CHI 25% | 3.95 / 1.34 | MIA -9.5 | 237.5 | MIA -7.5 covers 55%; o235.5 55% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Noa Essengue (CHI) | Questionable | 55% | 12.3 | 5.1 | 2.6 | 0.7 | 0.5 | 0.5 | 0.1 | 0.7 | 8.4 | small |

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Norman Powell | 99% | 31.2<br><sub>-,34,25,31,26</sub> | 21.9<br><sub>-,34,14,24,16</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>-,3,2,1,4</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.5<br><sub>-,2,2,1,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.6<br><sub>-,5,2,4,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.2 | 2.1 | 27.7 |
| Josh Giddey | 99% | 30.0<br><sub>26,30,26,33,24</sub> | 13.3<br><sub>9,14,9,13,2</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 7.3<br><sub>3,8,10,10,4</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 9.0<br><sub>11,7,6,10,6</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>1,2,1,1,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.5 | 2.8 | 29.6 |
| Matas Buzelis | 99% | 29.4<br><sub>37,22,28,25,25</sub> | 17.3<br><sub>18,12,19,12,19</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>8,5,3,2,3</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.1<br><sub>2,0,4,1,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>3,0,3,3,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.6 | 1.2 | 2.2 | 24.7 |
| Isaac Okoro | 99% | 28.8<br><sub>28,27,26,35,24</sub> | 9.7<br><sub>18,12,15,14,2</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>7,4,2,1,4</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>2,2,1,5,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1<br><sub>3,0,2,3,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.9 | 0.4 | 1.1 | 15.1 |
| Patrick Williams | 98% | 23.8<br><sub>16,22,21,25,27</sub> | 8.0<br><sub>3,10,11,5,8</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>0,5,3,3,6</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.9<br><sub>2,0,0,3,5</sub> |  | 1.2<br><sub>1,2,2,1,2</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.8 | 0.5 | 1.2 | 13.4 |
| Nic Claxton | 92% | 21.9<br><sub>24,25,18,20,22</sub> | 7.7<br><sub>15,6,6,8,6</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 5.4<br><sub>5,6,5,4,4</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>0,3,1,1,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.8 | 1.0 | 14.8 |
| Tre Jones | 99% | 21.8<br><sub>25,18,17,19,21</sub> | 13.7<br><sub>11,13,13,15,23</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>0,3,0,3,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 5.0<br><sub>5,4,11,4,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 0.4<br><sub>0,0,0,0,1</sub> |  | 0.9 | 0.2 | 1.4 | 21.3 |
| Buddy Hield | 98% | 19.6<br><sub>18,13,16,20,18</sub> | 10.0<br><sub>14,6,16,7,3</sub> |  | 3.2<br><sub>3,2,5,4,4</sub> |  | 1.8<br><sub>1,1,3,4,3</sub> |  | 1.8<br><sub>4,2,4,1,1</sub> |  | 0.7 | 0.2 | 1.0 | 15.0 |
| Leonard Miller | 58% | 16.3<br><sub>-,-,7,-,21</sub> | 7.4<br><sub>-,-,7,-,15</sub> |  | 4.2<br><sub>-,-,3,-,4</sub> |  | 1.1<br><sub>-,-,0,-,2</sub> |  | 0.6<br><sub>-,-,0,-,1</sub> |  | 0.5 | 0.5 | 0.9 | 12.7 |
| Zach Collins | 52% | 15.0<br><sub>-,-,6,-,16</sub> | 5.9<br><sub>-,-,2,-,6</sub> |  | 3.9<br><sub>-,-,5,-,1</sub> |  | 1.4<br><sub>-,-,0,-,0</sub> |  | 0.5<br><sub>-,-,0,-,2</sub> |  | 0.4 | 0.4 | 0.9 | 11.2 |
| Jordan Hawkins | 91% | 14.5<br><sub>28,-,-,4,10</sub> | 6.7<br><sub>19,-,-,0,4</sub> |  | 1.7<br><sub>1,-,-,1,0</sub> |  | 1.0<br><sub>0,-,-,0,1</sub> |  | 0.9<br><sub>3,-,-,0,0</sub> |  | 0.4 | 0.2 | 0.6 | 9.4 |
| Dailyn Swain | 63% | 9.6<br><sub>-,-,13,-,8</sub> | 3.9<br><sub>-,-,2,-,3</sub> |  | 1.2<br><sub>-,-,3,-,0</sub> |  | 1.4<br><sub>-,-,5,-,1</sub> |  | 0.3<br><sub>-,-,0,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 6.6 |

</details>

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Davion Mitchell | 76% | 36.6<br><sub>24,38,35,37,-</sub> | 14.8<br><sub>7,15,10,16,-</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>3,1,4,6,-</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 9.2<br><sub>5,7,14,10,-</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>1,1,2,1,-</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.4 | 0.4 | 2.5 | 27.0 |
| Bam Adebayo | 99% | 36.3<br><sub>23,31,35,38,36</sub> | 22.1<br><sub>20,11,30,30,18</sub> | 19.5 · –<br><sub>o 52% · u 48%</sub> | 10.3<br><sub>11,14,7,5,10</sub> | 8.5<br><sub>o 57% · u 43%</sub> | 3.8<br><sub>6,2,1,1,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>3,0,2,2,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.5 | 0.8 | 1.8 | 36.1 |
| Giannis Antetokounmpo | 91% | 34.7<br><sub>27,33,33,34,32</sub> | 30.3<br><sub>21,23,28,12,30</sub> | 29.5 · –<br><sub>o 49% · u 51%</sub> | 13.2<br><sub>4,16,13,20,14</sub> | 12.5<br><sub>o 53% · u 47%</sub> | 6.2<br><sub>7,7,10,3,6</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 0.5<br><sub>0,1,0,0,0</sub> |  | 1.2 | 1.2 | 3.2 | 49.6 |
| Pelle Larsson | 97% | 28.6<br><sub>23,-,28,30,26</sub> | 11.3<br><sub>10,-,7,8,18</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>1,-,2,4,3</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 3.3<br><sub>1,-,3,5,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.0<br><sub>0,-,0,2,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.1 | 0.2 | 1.6 | 17.9 |
| Klay Thompson | 98% | 26.7<br><sub>23,22,28,22,27</sub> | 14.2<br><sub>12,15,14,11,14</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>4,1,3,2,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.1<br><sub>5,0,3,2,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 2.7<br><sub>4,3,4,3,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.6 | 0.6 | 1.0 | 18.7 |
| Ryan Conwell | 98% | 22.7<br><sub>19,28,20,27,20</sub> | 9.8<br><sub>19,17,9,14,9</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>0,4,0,0,2</sub> |  | 1.5<br><sub>1,0,2,1,3</sub> |  | 1.6<br><sub>5,4,2,4,3</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.2 | 1.0 | 13.5 |
| Nikola Jovic | 88% | 16.8<br><sub>13,17,16,9,23</sub> | 6.3<br><sub>8,6,15,6,5</sub> |  | 3.2<br><sub>2,4,2,0,5</sub> |  | 2.1<br><sub>3,1,0,1,4</sub> |  | 0.8<br><sub>2,2,4,2,1</sub> |  | 0.6 | 0.4 | 0.8 | 11.6 |
| Bobby Portis | 99% | 16.8<br><sub>21,15,15,16,14</sub> | 7.7<br><sub>10,12,3,6,2</sub> |  | 4.8<br><sub>5,7,4,4,2</sub> |  | 0.9<br><sub>0,0,0,1,2</sub> |  | 1.0<br><sub>2,4,1,2,0</sub> |  | 0.5 | 0.3 | 0.6 | 13.3 |
| Dru Smith | 72% | 14.6<br><sub>23,10,13,10,26</sub> | 3.8<br><sub>6,0,3,0,4</sub> |  | 2.0<br><sub>4,1,2,1,2</sub> |  | 2.2<br><sub>6,0,0,4,4</sub> |  | 0.3<br><sub>0,0,1,0,0</sub> |  | 1.4 | 0.3 | 0.7 | 8.0 |
| Myron Gardner | 67% | 13.5<br><sub>3,27,-,-,13</sub> | 4.2<br><sub>0,0,-,-,3</sub> |  | 3.0<br><sub>0,7,-,-,2</sub> |  | 0.9<br><sub>0,3,-,-,1</sub> |  | 0.4<br><sub>0,0,-,-,1</sub> |  | 0.5 | 0.4 | 0.5 | 8.2 |
| Tim Hardaway Jr. | 43% | 12.9<br><sub>-,-,-,-,19</sub> | 5.2<br><sub>-,-,-,-,14</sub> |  | 1.5<br><sub>-,-,-,-,5</sub> |  | 0.7<br><sub>-,-,-,-,1</sub> |  | 0.7<br><sub>-,-,-,-,2</sub> |  | 0.3 | 0.1 | 0.4 | 7.4 |
| Simone Fontecchio | 52% | 11.1<br><sub>8,-,-,-,2</sub> | 5.1<br><sub>6,-,-,-,0</sub> |  | 2.0<br><sub>0,-,-,-,0</sub> |  | 0.8<br><sub>1,-,-,-,0</sub> |  | 0.7<br><sub>2,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 7.9 |
| Keshad Johnson | 52% | 7.1<br><sub>6,-,-,-,-</sub> | 3.2<br><sub>0,-,-,-,-</sub> |  | 1.7<br><sub>2,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.3 | 5.2 |
| Vladislav Goldin | 38% | 6.3<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.5 | 0.5 | 4.7 |
| Nick Richards | 52% | 6.2<br><sub>7,-,-,-,1</sub> | 2.5<br><sub>8,-,-,-,0</sub> |  | 2.3<br><sub>3,-,-,-,0</sub> |  | 0.3<br><sub>1,-,-,-,0</sub> |  | 0.0<br><sub>0,-,-,-,0</sub> |  | 0.1 | 0.3 | 0.5 | 5.1 |
| Tre Donaldson | 48% | 5.7<br><sub>-,-,-,-,2</sub> | 2.8<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.1 | 0.5 | 3.4 |

</details>


### PHX @ MIN
Out: Joan Beringer (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN), Dillon Brooks (PHX), Collin Gillespie (PHX), Mark Williams (PHX)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Khaman Maluach PRA over 16.5 (17+) | PHX @ MIN | draftkings | 1.93 | 1.93 | 1.59 | 62.9% | 48.3% | 51.7% | +0.1% | +21.6% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.9–115.5 | PHX 35% | 2.90 / 1.53 | MIN -5.5 | 225.5 | MIN -9.5 covers 39%; o221.5 58% |
| Expected (weighted by chance each plays) | 110.0–117.0 | PHX 31% | 3.19 / 1.46 | MIN -6.5 | 227.5 | MIN -9.5 covers 43%; o221.5 62% |
| if Terrence Shannon Jr. plays | 110.1–117.0 | PHX 32% | 3.17 / 1.46 | MIN -6.5 | 227.5 | MIN -9.5 covers 43%; o221.5 62% |
| if Bones Hyland plays | 110.0–117.1 | PHX 31% | 3.23 / 1.45 | MIN -7.5 | 227.5 | MIN -9.5 covers 43%; o221.5 62% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Terrence Shannon Jr. (MIN) | Questionable | 55% | 24.1 | 13.2 | 2.8 | 2.6 | 1.3 | 0.7 | 0.1 | 1.4 | 18.6 | full tables below |
| Bones Hyland (MIN) | Questionable | 55% | 23.6 | 15.4 | 2.9 | 4.1 | 2.6 | 0.9 | 0.3 | 1.7 | 22.3 | full tables below |

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 37.3<br><sub>39,36,33,36,36</sub> | 29.0<br><sub>19,22,33,40,34</sub> | 27.5 · –<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>3,0,1,4,7</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 5.7<br><sub>7,3,2,4,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.3<br><sub>1,1,4,2,6</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.4 | 3.5 | 38.3 |
| Miles Bridges | 99% | 33.0<br><sub>25,29,33,25,34</sub> | 16.7<br><sub>11,26,19,12,26</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 6.7<br><sub>3,6,8,5,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>2,2,2,3,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>1,2,2,3,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.5 | 1.7 | 26.4 |
| Dejounte Murray | 98% | 28.9<br><sub>18,20,18,25,27</sub> | 15.0<br><sub>12,8,11,7,9</sub> | 12.5 · –<br><sub>o 54% · u 46%</sub> | 4.9<br><sub>2,6,2,4,4</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 4.5<br><sub>2,4,1,1,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>1,0,1,1,1</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 1.3 | 0.3 | 2.7 | 24.4 |
| Khaman Maluach | 99% | 26.8<br><sub>28,19,24,21,31</sub> | 9.9<br><sub>4,0,12,15,14</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 8.5<br><sub>9,5,10,7,12</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>0,0,3,0,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 12% · u 88%</sub> | 0.5 | 1.3 | 1.6 | 19.5 |
| Jordan Goodwin | 99% | 26.5<br><sub>24,22,17,30,24</sub> | 9.0<br><sub>14,10,0,6,6</sub> |  | 5.5<br><sub>8,2,3,8,3</sub> |  | 3.0<br><sub>0,2,3,7,1</sub> |  | 1.4<br><sub>2,2,0,2,0</sub> |  | 1.4 | 0.3 | 1.1 | 17.5 |
| Oso Ighodaro | 99% | 25.0<br><sub>19,14,21,25,16</sub> | 6.5<br><sub>3,2,4,4,2</sub> |  | 5.6<br><sub>4,2,7,4,3</sub> |  | 2.8<br><sub>2,1,2,5,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.4 | 14.9 |
| Ryan Dunn | 99% | 23.7<br><sub>20,19,24,16,24</sub> | 6.1<br><sub>5,0,4,2,5</sub> |  | 5.0<br><sub>6,2,3,4,7</sub> |  | 1.4<br><sub>1,2,0,2,1</sub> |  | 0.6<br><sub>1,0,0,0,1</sub> |  | 0.9 | 0.5 | 0.8 | 12.6 |
| Luke Kennard | 99% | 20.2<br><sub>-,-,-,-,-</sub> | 7.3<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.1 | 0.7 | 11.2 |
| Jamaree Bouyea | 80% | 18.1<br><sub>1,3,3,23,21</sub> | 6.5<br><sub>0,7,0,6,10</sub> |  | 2.4<br><sub>0,0,1,5,1</sub> |  | 2.9<br><sub>0,1,2,4,5</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.8 | 0.5 | 1.1 | 11.8 |
| Rasheer Fleming | 80% | 14.5<br><sub>1,3,3,2,18</sub> | 5.1<br><sub>0,2,0,0,7</sub> |  | 2.4<br><sub>0,0,0,0,4</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.6<br><sub>0,0,0,0,1</sub> |  | 0.5 | 0.5 | 0.7 | 8.0 |
| Pat Spencer | 58% | 9.0<br><sub>1,3,-,2,-</sub> | 3.1<br><sub>0,0,-,0,-</sub> |  | 1.1<br><sub>0,0,-,1,-</sub> |  | 1.4<br><sub>0,1,-,0,-</sub> |  | 0.2<br><sub>0,0,-,0,-</sub> |  | 0.4 | 0.1 | 0.6 | 5.7 |
| Drew Timme | 80% | 8.7<br><sub>-,-,3,-,-</sub> | 3.2<br><sub>-,-,0,-,-</sub> |  | 1.6<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.4 |
| Duop Reath | 52% | 8.0<br><sub>-,-,-,2,-</sub> | 3.1<br><sub>-,-,-,0,-</sub> |  | 1.6<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.3 | 5.0 |

</details>

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 99% | 37.8<br><sub>35,36,36,42,39</sub> | 22.0<br><sub>21,23,18,28,16</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>5,2,4,10,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.8<br><sub>2,8,2,3,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.4<br><sub>1,4,2,1,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.3 | 0.4 | 2.3 | 31.5 |
| Jaden McDaniels | 91% | 37.5<br><sub>39,30,39,39,39</sub> | 19.1<br><sub>7,11,21,15,24</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 6.7<br><sub>5,4,13,5,8</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>7,4,7,4,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>0,1,2,1,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.5 | 1.0 | 2.5 | 30.2 |
| Jonathan Kuminga | 98% | 35.7<br><sub>28,35,29,34,37</sub> | 17.2<br><sub>9,25,7,18,20</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 6.0<br><sub>4,6,3,5,7</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>2,2,1,2,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>1,5,1,3,3</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.6 | 2.3 | 26.1 |
| LaMelo Ball | 99% | 34.1<br><sub>-,-,30,39,32</sub> | 25.1<br><sub>-,-,29,22,28</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>-,-,4,5,3</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 7.7<br><sub>-,-,7,17,8</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 4.2<br><sub>-,-,7,5,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.5 | 0.2 | 3.5 | 37.8 |
| Rudy Gobert | 91% | 34.0<br><sub>36,35,36,18,40</sub> | 11.9<br><sub>11,12,9,5,13</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 11.7<br><sub>13,9,12,5,10</sub> | 11.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>1,6,2,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.4 | 1.4 | 26.0 |
| Trey Lyles | 99% | 24.6<br><sub>23,29,18,26,17</sub> | 8.6<br><sub>10,2,11,21,2</sub> |  | 5.5<br><sub>7,6,4,7,4</sub> |  | 1.5<br><sub>1,0,0,2,4</sub> |  | 1.2<br><sub>2,0,2,4,0</sub> |  | 0.7 | 0.4 | 0.9 | 15.6 |
| Jaylen Clark | 86% | 16.3<br><sub>-,-,-,17,11</sub> | 5.7<br><sub>-,-,-,5,5</sub> |  | 2.3<br><sub>-,-,-,0,4</sub> |  | 1.0<br><sub>-,-,-,3,0</sub> |  | 0.6<br><sub>-,-,-,1,0</sub> |  | 0.9 | 0.2 | 0.6 | 8.9 |
| Zyon Pullin | 91% | 14.8<br><sub>17,25,15,18,3</sub> | 6.0<br><sub>12,25,4,2,0</sub> |  | 1.8<br><sub>3,1,1,2,0</sub> |  | 2.0<br><sub>1,4,3,2,1</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.5 | 0.2 | 0.7 | 9.8 |
| Cody Williams | 47% | 8.3<br><sub>-,2,-,-,-</sub> | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.9<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 2.0 |
| Johni Broome | 67% | 7.9<br><sub>12,13,4,5,3</sub> | 2.8<br><sub>2,5,0,2,0</sub> |  | 2.1<br><sub>5,3,0,3,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.4 | 5.1 |
| Rocco Zikarsky | 26% | 7.1<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.7 | 0.4 | 4.9 |

</details>

<details><summary>if Bones Hyland plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu (MIN) | 99% | 36.7<br><sub>35,36,36,42,39</sub> | 19.5<br><sub>21,23,18,28,16</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>5,2,4,10,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.1<br><sub>2,8,2,3,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>1,4,2,1,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.3 | 0.4 | 2.2 | 28.2 |
| Jaden McDaniels (MIN) | 91% | 35.9<br><sub>39,30,39,39,39</sub> | 17.2<br><sub>7,11,21,15,24</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 6.5<br><sub>5,4,13,5,8</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 3.9<br><sub>7,4,7,4,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.4<br><sub>0,1,2,1,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.4 | 0.9 | 2.2 | 27.6 |
| Jonathan Kuminga (MIN) | 98% | 34.2<br><sub>28,35,29,34,37</sub> | 15.6<br><sub>9,25,7,18,20</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 5.8<br><sub>4,6,3,5,7</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>2,2,1,2,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.5<br><sub>1,5,1,3,3</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.6 | 2.0 | 24.0 |
| Rudy Gobert (MIN) | 91% | 32.4<br><sub>36,35,36,18,40</sub> | 11.1<br><sub>11,12,9,5,13</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 11.2<br><sub>13,9,12,5,10</sub> | 11.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>1,6,2,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.4 | 1.3 | 24.5 |
| LaMelo Ball (MIN) | 99% | 32.3<br><sub>-,-,30,39,32</sub> | 22.0<br><sub>-,-,29,22,28</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>-,-,4,5,3</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 7.0<br><sub>-,-,7,17,8</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 3.7<br><sub>-,-,7,5,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.4 | 0.2 | 3.1 | 34.1 |
| Bones Hyland (MIN) | 100% | 23.6<br><sub>25,34,25,-,19</sub> | 15.4<br><sub>21,28,20,-,8</sub> | 12.5 · – | 2.9<br><sub>3,5,8,-,0</sub> | 2.5 | 4.1<br><sub>1,6,5,-,7</sub> | 3.5 | 2.6<br><sub>6,7,4,-,1</sub> | 2.5 | 0.9 | 0.3 | 1.7 | 22.3 |
| Trey Lyles (MIN) | 99% | 21.3<br><sub>23,29,18,26,17</sub> | 7.2<br><sub>10,2,11,21,2</sub> |  | 4.8<br><sub>7,6,4,7,4</sub> |  | 1.2<br><sub>1,0,0,2,4</sub> |  | 0.9<br><sub>2,0,2,4,0</sub> |  | 0.6 | 0.4 | 0.8 | 13.2 |
| Jaylen Clark (MIN) | 86% | 14.1<br><sub>-,-,-,17,11</sub> | 4.7<br><sub>-,-,-,5,5</sub> |  | 2.0<br><sub>-,-,-,0,4</sub> |  | 0.8<br><sub>-,-,-,3,0</sub> |  | 0.5<br><sub>-,-,-,1,0</sub> |  | 0.8 | 0.1 | 0.5 | 7.5 |
| Zyon Pullin (MIN) | 91% | 12.6<br><sub>17,25,15,18,3</sub> | 5.1<br><sub>12,25,4,2,0</sub> |  | 1.5<br><sub>3,1,1,2,0</sub> |  | 1.7<br><sub>1,4,3,2,1</sub> |  | 0.1<br><sub>0,1,0,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 8.3 |
| Cody Williams (MIN) | 47% | 6.7<br><sub>-,2,-,-,-</sub> | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 1.6 |
| Johni Broome (MIN) | 67% | 6.3<br><sub>12,13,4,5,3</sub> | 2.2<br><sub>2,5,0,2,0</sub> |  | 1.7<br><sub>5,3,0,3,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.1 | 0.4 | 4.2 |
| Rocco Zikarsky (MIN) | 26% | 6.1<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.5 | 0.3 | 4.3 |
| Devin Booker (PHX) | 99% | 37.3<br><sub>39,36,33,36,36</sub> | 29.0<br><sub>19,22,33,40,34</sub> | 27.5 · –<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>3,0,1,4,7</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 5.7<br><sub>7,3,2,4,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.3<br><sub>1,1,4,2,6</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.4 | 3.5 | 38.3 |
| Miles Bridges (PHX) | 99% | 33.0<br><sub>25,29,33,25,34</sub> | 16.6<br><sub>11,26,19,12,26</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 6.7<br><sub>3,6,8,5,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.1<br><sub>2,2,2,3,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>1,2,2,3,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.5 | 1.7 | 26.4 |
| Dejounte Murray (PHX) | 98% | 29.0<br><sub>18,20,18,25,27</sub> | 15.1<br><sub>12,8,11,7,9</sub> | 12.5 · –<br><sub>o 54% · u 46%</sub> | 4.8<br><sub>2,6,2,4,4</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 4.5<br><sub>2,4,1,1,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>1,0,1,1,1</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 1.3 | 0.3 | 2.7 | 24.5 |
| Khaman Maluach (PHX) | 99% | 26.8<br><sub>28,19,24,21,31</sub> | 9.8<br><sub>4,0,12,15,14</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 8.5<br><sub>9,5,10,7,12</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>0,0,3,0,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 12% · u 88%</sub> | 0.5 | 1.3 | 1.6 | 19.5 |
| Jordan Goodwin (PHX) | 99% | 26.5<br><sub>24,22,17,30,24</sub> | 9.1<br><sub>14,10,0,6,6</sub> |  | 5.6<br><sub>8,2,3,8,3</sub> |  | 3.0<br><sub>0,2,3,7,1</sub> |  | 1.4<br><sub>2,2,0,2,0</sub> |  | 1.4 | 0.3 | 1.1 | 17.6 |
| Oso Ighodaro (PHX) | 99% | 25.1<br><sub>19,14,21,25,16</sub> | 6.6<br><sub>3,2,4,4,2</sub> |  | 5.6<br><sub>4,2,7,4,3</sub> |  | 2.8<br><sub>2,1,2,5,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.4 | 14.9 |
| Ryan Dunn (PHX) | 99% | 23.6<br><sub>20,19,24,16,24</sub> | 6.1<br><sub>5,0,4,2,5</sub> |  | 5.0<br><sub>6,2,3,4,7</sub> |  | 1.4<br><sub>1,2,0,2,1</sub> |  | 0.6<br><sub>1,0,0,0,1</sub> |  | 0.9 | 0.5 | 0.8 | 12.5 |
| Luke Kennard (PHX) | 99% | 20.2<br><sub>-,-,-,-,-</sub> | 7.3<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.1 | 0.7 | 11.3 |
| Jamaree Bouyea (PHX) | 80% | 18.1<br><sub>1,3,3,23,21</sub> | 6.5<br><sub>0,7,0,6,10</sub> |  | 2.4<br><sub>0,0,1,5,1</sub> |  | 2.9<br><sub>0,1,2,4,5</sub> |  | 0.4<br><sub>0,0,0,0,1</sub> |  | 0.8 | 0.4 | 1.1 | 11.8 |
| Rasheer Fleming (PHX) | 80% | 14.5<br><sub>1,3,3,2,18</sub> | 5.0<br><sub>0,2,0,0,7</sub> |  | 2.4<br><sub>0,0,0,0,4</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.6<br><sub>0,0,0,0,1</sub> |  | 0.5 | 0.5 | 0.7 | 8.0 |
| Pat Spencer (PHX) | 58% | 8.9<br><sub>1,3,-,2,-</sub> | 3.1<br><sub>0,0,-,0,-</sub> |  | 1.1<br><sub>0,0,-,1,-</sub> |  | 1.4<br><sub>0,1,-,0,-</sub> |  | 0.2<br><sub>0,0,-,0,-</sub> |  | 0.4 | 0.1 | 0.6 | 5.6 |
| Drew Timme (PHX) | 80% | 8.6<br><sub>-,-,3,-,-</sub> | 3.2<br><sub>-,-,0,-,-</sub> |  | 1.6<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.4 |
| Duop Reath (PHX) | 52% | 8.1<br><sub>-,-,-,2,-</sub> | 3.1<br><sub>-,-,-,0,-</sub> |  | 1.6<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.3 | 5.1 |

</details>

<details><summary>if Terrence Shannon Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu (MIN) | 99% | 36.3<br><sub>35,36,36,42,39</sub> | 19.7<br><sub>21,23,18,28,16</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>5,2,4,10,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.2<br><sub>2,8,2,3,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>1,4,2,1,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.3 | 0.4 | 2.1 | 28.5 |
| Jaden McDaniels (MIN) | 91% | 35.6<br><sub>39,30,39,39,39</sub> | 17.3<br><sub>7,11,21,15,24</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 6.5<br><sub>5,4,13,5,8</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.0<br><sub>7,4,7,4,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.4<br><sub>0,1,2,1,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.4 | 0.9 | 2.2 | 27.7 |
| Jonathan Kuminga (MIN) | 98% | 33.8<br><sub>28,35,29,34,37</sub> | 15.7<br><sub>9,25,7,18,20</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 5.7<br><sub>4,6,3,5,7</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>2,2,1,2,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.5<br><sub>1,5,1,3,3</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.6 | 2.0 | 24.1 |
| LaMelo Ball (MIN) | 99% | 32.1<br><sub>-,-,30,39,32</sub> | 22.5<br><sub>-,-,29,22,28</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>-,-,4,5,3</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 7.2<br><sub>-,-,7,17,8</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 3.8<br><sub>-,-,7,5,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.4 | 0.2 | 3.1 | 34.7 |
| Rudy Gobert (MIN) | 91% | 31.9<br><sub>36,35,36,18,40</sub> | 11.2<br><sub>11,12,9,5,13</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 11.0<br><sub>13,9,12,5,10</sub> | 11.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>1,6,2,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.4 | 1.3 | 24.3 |
| Terrence Shannon Jr. (MIN) | 100% | 24.1<br><sub>24,-,-,-,-</sub> | 13.2<br><sub>13,-,-,-,-</sub> |  | 2.8<br><sub>0,-,-,-,-</sub> |  | 2.6<br><sub>2,-,-,-,-</sub> |  | 1.3<br><sub>3,-,-,-,-</sub> |  | 0.7 | 0.1 | 1.4 | 18.6 |
| Trey Lyles (MIN) | 99% | 21.1<br><sub>23,29,18,26,17</sub> | 7.3<br><sub>10,2,11,21,2</sub> |  | 4.7<br><sub>7,6,4,7,4</sub> |  | 1.2<br><sub>1,0,0,2,4</sub> |  | 0.9<br><sub>2,0,2,4,0</sub> |  | 0.6 | 0.4 | 0.7 | 13.2 |
| Jaylen Clark (MIN) | 86% | 13.8<br><sub>-,-,-,17,11</sub> | 4.7<br><sub>-,-,-,5,5</sub> |  | 1.9<br><sub>-,-,-,0,4</sub> |  | 0.9<br><sub>-,-,-,3,0</sub> |  | 0.5<br><sub>-,-,-,1,0</sub> |  | 0.8 | 0.1 | 0.5 | 7.5 |
| Zyon Pullin (MIN) | 91% | 11.8<br><sub>17,25,15,18,3</sub> | 5.0<br><sub>12,25,4,2,0</sub> |  | 1.4<br><sub>3,1,1,2,0</sub> |  | 1.6<br><sub>1,4,3,2,1</sub> |  | 0.1<br><sub>0,1,0,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 8.0 |
| Cody Williams (MIN) | 47% | 6.3<br><sub>-,2,-,-,-</sub> | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 1.5 |
| Johni Broome (MIN) | 67% | 6.0<br><sub>12,13,4,5,3</sub> | 2.1<br><sub>2,5,0,2,0</sub> |  | 1.6<br><sub>5,3,0,3,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.1 | 0.4 | 4.1 |
| Rocco Zikarsky (MIN) | 26% | 6.0<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.5 | 0.4 | 4.3 |
| Devin Booker (PHX) | 99% | 37.3<br><sub>39,36,33,36,36</sub> | 29.1<br><sub>19,22,33,40,34</sub> | 27.5 · –<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>3,0,1,4,7</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 5.7<br><sub>7,3,2,4,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.3<br><sub>1,1,4,2,6</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.4 | 3.5 | 38.3 |
| Miles Bridges (PHX) | 99% | 32.9<br><sub>25,29,33,25,34</sub> | 16.8<br><sub>11,26,19,12,26</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 6.7<br><sub>3,6,8,5,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.1<br><sub>2,2,2,3,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>1,2,2,3,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.5 | 1.7 | 26.5 |
| Dejounte Murray (PHX) | 98% | 28.9<br><sub>18,20,18,25,27</sub> | 15.0<br><sub>12,8,11,7,9</sub> | 12.5 · –<br><sub>o 54% · u 46%</sub> | 4.8<br><sub>2,6,2,4,4</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 4.5<br><sub>2,4,1,1,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>1,0,1,1,1</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 1.3 | 0.3 | 2.7 | 24.3 |
| Khaman Maluach (PHX) | 99% | 26.9<br><sub>28,19,24,21,31</sub> | 9.8<br><sub>4,0,12,15,14</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 8.6<br><sub>9,5,10,7,12</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>0,0,3,0,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 12% · u 88%</sub> | 0.5 | 1.3 | 1.6 | 19.5 |
| Jordan Goodwin (PHX) | 99% | 26.6<br><sub>24,22,17,30,24</sub> | 9.0<br><sub>14,10,0,6,6</sub> |  | 5.6<br><sub>8,2,3,8,3</sub> |  | 3.0<br><sub>0,2,3,7,1</sub> |  | 1.4<br><sub>2,2,0,2,0</sub> |  | 1.4 | 0.3 | 1.1 | 17.5 |
| Oso Ighodaro (PHX) | 99% | 25.0<br><sub>19,14,21,25,16</sub> | 6.6<br><sub>3,2,4,4,2</sub> |  | 5.5<br><sub>4,2,7,4,3</sub> |  | 2.8<br><sub>2,1,2,5,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.4 | 14.8 |
| Ryan Dunn (PHX) | 99% | 23.7<br><sub>20,19,24,16,24</sub> | 6.1<br><sub>5,0,4,2,5</sub> |  | 5.0<br><sub>6,2,3,4,7</sub> |  | 1.4<br><sub>1,2,0,2,1</sub> |  | 0.6<br><sub>1,0,0,0,1</sub> |  | 0.9 | 0.5 | 0.8 | 12.5 |
| Luke Kennard (PHX) | 99% | 20.2<br><sub>-,-,-,-,-</sub> | 7.3<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.1 | 0.7 | 11.3 |
| Jamaree Bouyea (PHX) | 80% | 18.1<br><sub>1,3,3,23,21</sub> | 6.5<br><sub>0,7,0,6,10</sub> |  | 2.3<br><sub>0,0,1,5,1</sub> |  | 2.9<br><sub>0,1,2,4,5</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.8 | 0.4 | 1.1 | 11.7 |
| Rasheer Fleming (PHX) | 80% | 14.4<br><sub>1,3,3,2,18</sub> | 5.1<br><sub>0,2,0,0,7</sub> |  | 2.4<br><sub>0,0,0,0,4</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.6<br><sub>0,0,0,0,1</sub> |  | 0.5 | 0.4 | 0.7 | 8.0 |
| Pat Spencer (PHX) | 58% | 8.9<br><sub>1,3,-,2,-</sub> | 3.1<br><sub>0,0,-,0,-</sub> |  | 1.1<br><sub>0,0,-,1,-</sub> |  | 1.4<br><sub>0,1,-,0,-</sub> |  | 0.2<br><sub>0,0,-,0,-</sub> |  | 0.4 | 0.1 | 0.6 | 5.6 |
| Drew Timme (PHX) | 80% | 8.6<br><sub>-,-,3,-,-</sub> | 3.2<br><sub>-,-,0,-,-</sub> |  | 1.6<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.4 |
| Duop Reath (PHX) | 52% | 8.0<br><sub>-,-,-,2,-</sub> | 3.1<br><sub>-,-,-,0,-</sub> |  | 1.6<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.3 | 5.1 |

</details>


### MEM @ NOP
Out: Bennedict Mathurin (NOP), Karlo Matkovic (NOP), Trendon Watford (NOP), Cameron Boozer (MEM), GG Jackson (MEM), Ty Jerome (MEM)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 118.6–115.2 | MEM 60% | 1.68 / 2.48 | NOP +3.5 | 233.5 | NOP +4.5 covers 53%; o229.5 59% |
| Expected (weighted by chance each plays) | 118.9–115.0 | MEM 61% | 1.63 / 2.59 | NOP +4.5 | 233.5 | NOP +4.5 covers 51%; o229.5 59% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Johnson (NOP) | Day-To-Day | 70% | 6.0 | 2.2 | 0.7 | 0.5 | 0.1 | 0.2 | 0.1 | 0.3 | 3.3 | small |
| Lawson Lovering (MEM) | Day-To-Day | 70% | 6.2 | 1.8 | 1.6 | 0.3 | 0.0 | 0.2 | 0.2 | 0.5 | 3.8 | small |

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward | 99% | 31.2<br><sub>34,30,36,33,24</sub> | 19.9<br><sub>17,25,44,27,11</sub> | 21.5 · –<br><sub>o 45% · u 55%</sub> | 8.3<br><sub>8,11,6,10,5</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>4,7,6,4,0</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>3,6,4,2,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.6 | 2.4 | 31.9 |
| Cam Spencer | 99% | 30.0<br><sub>37,29,35,32,27</sub> | 16.6<br><sub>15,25,12,20,25</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>6,3,1,4,5</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 7.2<br><sub>6,8,6,11,3</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>1,5,3,3,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.2 | 2.1 | 27.3 |
| Jaylen Wells | 99% | 25.0<br><sub>26,20,23,24,24</sub> | 10.7<br><sub>7,8,6,11,0</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>4,4,0,5,4</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.4<br><sub>1,3,2,2,0</sub> |  | 1.5<br><sub>1,2,1,2,0</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.7 | 0.2 | 0.7 | 15.6 |
| Kris Murray | 98% | 23.8<br><sub>23,28,26,31,23</sub> | 5.8<br><sub>5,8,4,7,0</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>1,9,5,6,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>1,3,4,2,0</sub> |  | 0.5<br><sub>1,1,0,1,0</sub> |  | 1.0 | 0.5 | 0.8 | 11.6 |
| Jerami Grant | 99% | 22.2<br><sub>-,17,25,21,21</sub> | 12.1<br><sub>-,7,18,11,12</sub> |  | 2.3<br><sub>-,1,3,0,1</sub> |  | 1.6<br><sub>-,2,2,3,2</sub> |  | 1.5<br><sub>-,1,4,1,0</sub> |  | 0.6 | 0.6 | 1.1 | 16.1 |
| Zach Edey | 98% | 21.4<br><sub>19,23,26,26,19</sub> | 10.0<br><sub>5,19,10,6,9</sub> |  | 8.0<br><sub>11,8,6,6,6</sub> |  | 1.0<br><sub>1,2,2,0,0</sub> |  | 0.1<br><sub>0,0,0,0,1</sub> |  | 0.5 | 1.4 | 1.3 | 19.0 |
| Javon Small | 99% | 19.0<br><sub>11,19,14,17,21</sub> | 9.9<br><sub>5,17,13,11,10</sub> |  | 2.8<br><sub>3,5,1,1,3</sub> |  | 4.3<br><sub>3,9,7,6,5</sub> |  | 1.2<br><sub>1,3,1,3,2</sub> |  | 0.7 | 0.2 | 1.4 | 17.0 |
| Taylor Hendricks | 98% | 18.7<br><sub>28,21,14,12,22</sub> | 8.6<br><sub>10,6,6,2,13</sub> |  | 3.8<br><sub>7,2,2,2,3</sub> |  | 0.9<br><sub>2,0,0,0,1</sub> |  | 0.9<br><sub>0,0,1,0,2</sub> |  | 0.7 | 0.6 | 0.8 | 13.3 |
| Isaiah Stewart | 99% | 18.5<br><sub>20,19,20,20,21</sub> | 9.5<br><sub>8,10,15,11,3</sub> |  | 4.7<br><sub>6,4,8,5,4</sub> |  | 0.7<br><sub>0,0,1,0,0</sub> |  | 0.6<br><sub>0,1,2,2,0</sub> |  | 0.3 | 1.3 | 1.1 | 14.9 |
| Scotty Pippen Jr. | 98% | 17.0<br><sub>19,14,10,12,18</sub> | 8.9<br><sub>11,6,6,3,12</sub> |  | 2.3<br><sub>1,3,0,4,1</sub> |  | 2.8<br><sub>1,3,1,2,2</sub> |  | 0.9<br><sub>2,0,2,1,1</sub> |  | 1.0 | 0.3 | 1.5 | 14.1 |
| Jahmai Mashack | 91% | 14.3<br><sub>11,11,11,12,16</sub> | 3.3<br><sub>0,0,1,4,3</sub> |  | 1.9<br><sub>2,2,2,2,2</sub> |  | 1.5<br><sub>2,1,0,1,1</sub> |  | 0.2<br><sub>0,0,0,0,1</sub> |  | 0.7 | 0.3 | 0.8 | 6.7 |
| Olivier-Maxence Prosper | 64% | 10.1<br><sub>12,4,-,-,5</sub> | 5.2<br><sub>8,3,-,-,6</sub> |  | 1.9<br><sub>1,0,-,-,0</sub> |  | 0.6<br><sub>0,0,-,-,0</sub> |  | 0.4<br><sub>1,0,-,-,1</sub> |  | 0.4 | 0.2 | 0.5 | 7.7 |

</details>

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson | 96% | 34.2<br><sub>39,35,34,36,36</sub> | 23.1<br><sub>31,23,24,28,20</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>5,3,5,5,6</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>6,3,3,2,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.5<br><sub>1,0,2,0,0</sub> |  | 1.2 | 1.0 | 2.4 | 32.7 |
| Michael Porter Jr. | 98% | 33.8<br><sub>42,34,33,31,31</sub> | 19.8<br><sub>21,28,13,15,24</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 6.4<br><sub>13,7,2,5,6</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>2,1,1,1,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 2.8<br><sub>3,3,3,3,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.1 | 0.5 | 1.9 | 28.2 |
| Jeremiah Fears | 99% | 30.4<br><sub>24,23,30,29,34</sub> | 15.3<br><sub>4,12,14,12,8</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>2,5,1,5,7</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 5.0<br><sub>2,4,5,5,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.2<br><sub>0,2,2,1,0</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 1.2 | 0.6 | 2.5 | 24.7 |
| Jalen Green | 99% | 29.2<br><sub>31,26,30,29,34</sub> | 15.6<br><sub>12,4,21,18,23</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>4,3,6,2,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>4,2,4,6,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>2,0,0,3,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.4 | 1.9 | 22.6 |
| Saddiq Bey | 99% | 26.6<br><sub>32,16,23,24,23</sub> | 13.0<br><sub>11,7,5,15,16</sub> |  | 4.2<br><sub>5,3,3,5,3</sub> |  | 2.1<br><sub>2,2,1,1,2</sub> |  | 1.7<br><sub>3,1,1,2,2</sub> |  | 0.8 | 0.2 | 0.9 | 19.3 |
| Herbert Jones | 99% | 22.4<br><sub>29,24,18,29,22</sub> | 6.3<br><sub>3,8,0,9,3</sub> |  | 2.6<br><sub>3,3,1,3,0</sub> |  | 1.6<br><sub>1,1,1,0,0</sub> |  | 0.8<br><sub>1,1,0,1,1</sub> |  | 1.3 | 0.4 | 1.0 | 10.5 |
| Derik Queen | 99% | 20.7<br><sub>24,28,24,18,16</sub> | 10.3<br><sub>14,14,14,6,4</sub> |  | 6.3<br><sub>5,10,7,5,5</sub> |  | 2.2<br><sub>1,5,3,1,2</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.1 | 2.0 | 18.8 |
| Yves Missi | 99% | 18.4<br><sub>20,19,17,20,19</sub> | 5.6<br><sub>7,8,6,4,9</sub> | 4.5 · –<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>5,10,8,1,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 1.1<br><sub>0,2,1,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.2 | 0.8 | 12.9 |
| Bryce McGowens | 84% | 12.5<br><sub>-,23,17,7,-</sub> | 4.6<br><sub>-,13,2,0,-</sub> |  | 1.4<br><sub>-,2,1,1,-</sub> |  | 0.9<br><sub>-,3,0,2,-</sub> |  | 0.4<br><sub>-,2,0,0,-</sub> |  | 0.5 | 0.2 | 0.4 | 6.8 |
| DeAndre Jordan | 38% | 11.3<br><sub>-,-,-,-,7</sub> | 2.9<br><sub>-,-,-,-,1</sub> |  | 4.2<br><sub>-,-,-,-,1</sub> |  | 0.7<br><sub>-,-,-,-,1</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.5 | 0.6 | 7.8 |
| Jaron Pierre Jr. | 58% | 9.1<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 6.0 |
| Terance Mann | 48% | 8.0<br><sub>-,-,-,-,6</sub> | 2.2<br><sub>-,-,-,-,0</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.9 |
| Malik Dia | 48% | 5.7<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.9 |
| Julian Reese | 52% | 5.7<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.2 | 3.4 |

</details>


### MIL @ SAS
Out: De'Aaron Fox (SAS), Keldon Johnson (SAS), Nate Ament (MIL), Tyler Herro (MIL), Jaime Jaquez Jr. (MIL), Caris LeVert (MIL), Myles Turner (MIL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ryan Rollins PTS over 13.5 (14+) | MIL @ SAS | draftkings | 1.92 | 1.92 | 1.58 | 63.4% | 48.7% | 52.2% | +0.1% | +21.7% | 0.0% |

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brayden Burries | 99% | 32.3<br><sub>26,25,25,27,38</sub> | 16.0<br><sub>13,14,21,18,16</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 6.8<br><sub>8,1,6,3,8</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 4.4<br><sub>2,4,4,6,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.5<br><sub>1,2,3,1,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.2 | 0.2 | 1.8 | 27.1 |
| Kel'el Ware | 99% | 31.5<br><sub>28,27,32,28,36</sub> | 15.2<br><sub>9,13,12,7,27</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 9.9<br><sub>10,9,8,9,8</sub> | 9.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>1,0,3,3,1</sub> |  | 1.4<br><sub>3,1,2,0,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.9 | 1.1 | 1.8 | 27.2 |
| Ryan Rollins | 99% | 31.5<br><sub>17,20,32,23,33</sub> | 16.8<br><sub>4,5,24,16,19</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 4.8<br><sub>1,2,3,3,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 5.4<br><sub>2,2,4,4,7</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>0,1,1,1,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.4 | 0.3 | 2.9 | 26.9 |
| Kyle Kuzma | 99% | 31.4<br><sub>26,-,-,-,34</sub> | 14.9<br><sub>10,-,-,-,17</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 5.5<br><sub>2,-,-,-,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>2,-,-,-,5</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>1,-,-,-,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.6 | 0.5 | 1.9 | 23.4 |
| Pete Nance | 98% | 24.9<br><sub>22,29,26,30,16</sub> | 7.4<br><sub>10,12,3,7,2</sub> |  | 3.9<br><sub>3,3,1,5,2</sub> |  | 1.8<br><sub>1,3,2,0,1</sub> |  | 1.1<br><sub>2,4,1,2,0</sub> |  | 0.5 | 0.3 | 0.8 | 13.1 |
| Ousmane Dieng | 91% | 22.6<br><sub>11,17,16,27,18</sub> | 8.4<br><sub>4,2,4,12,2</sub> |  | 3.7<br><sub>1,1,2,5,1</sub> |  | 3.5<br><sub>1,5,4,4,2</sub> |  | 1.0<br><sub>1,0,0,2,0</sub> |  | 0.6 | 0.3 | 1.4 | 15.6 |
| AJ Green | 96% | 22.5<br><sub>15,15,22,16,21</sub> | 7.6<br><sub>5,6,10,8,6</sub> |  | 2.4<br><sub>1,1,2,5,1</sub> |  | 1.6<br><sub>1,2,1,1,3</sub> |  | 1.5<br><sub>1,2,2,2,2</sub> |  | 0.3 | 0.1 | 0.7 | 11.7 |
| Gary Trent Jr. | 52% | 22.1<br><sub>-,-,-,12,25</sub> | 9.0<br><sub>-,-,-,12,16</sub> |  | 1.7<br><sub>-,-,-,0,1</sub> |  | 1.3<br><sub>-,-,-,2,2</sub> |  | 1.5<br><sub>-,-,-,3,3</sub> |  | 0.8 | 0.1 | 0.7 | 12.0 |
| Kasparas Jakucionis | 80% | 19.9<br><sub>-,-,-,-,19</sub> | 8.6<br><sub>-,-,-,-,8</sub> |  | 2.9<br><sub>-,-,-,-,3</sub> |  | 3.1<br><sub>-,-,-,-,1</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 0.7 | 0.1 | 1.5 | 14.6 |
| Jericho Sims | 52% | 16.2<br><sub>-,12,3,21,-</sub> | 3.5<br><sub>-,2,0,4,-</sub> |  | 4.3<br><sub>-,6,0,7,-</sub> |  | 1.4<br><sub>-,1,0,3,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.2 | 0.8 | 9.2 |
| Kam Jones | 43% | 15.8<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 3.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.1 | 1.0 | 8.9 |
| Cormac Ryan | 58% | 14.8<br><sub>-,5,-,7,-</sub> | 6.4<br><sub>-,6,-,7,-</sub> |  | 1.8<br><sub>-,2,-,0,-</sub> |  | 1.1<br><sub>-,1,-,0,-</sub> |  | 0.9<br><sub>-,2,-,2,-</sub> |  | 0.6 | 0.1 | 0.9 | 9.2 |
| Bogoljub Markovic | 30% | 9.8<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 6.3 |

</details>

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle | 99% | 32.0<br><sub>36,40,36,28,36</sub> | 18.9<br><sub>15,17,23,21,15</sub> |  | 5.4<br><sub>5,6,6,2,4</sub> |  | 8.2<br><sub>5,6,14,8,10</sub> |  | 2.3<br><sub>3,1,3,0,2</sub> |  | 1.1 | 0.4 | 2.6 | 32.5 |
| Victor Wembanyama | 99% | 31.5<br><sub>39,39,31,27,34</sub> | 31.5<br><sub>30,46,39,26,28</sub> |  | 12.8<br><sub>14,15,12,16,13</sub> |  | 3.6<br><sub>1,8,1,3,3</sub> |  | 2.4<br><sub>2,2,2,2,3</sub> |  | 1.2 | 3.3 | 2.3 | 47.9 |
| Devin Vassell | 99% | 30.9<br><sub>32,38,36,27,35</sub> | 13.3<br><sub>13,12,16,13,8</sub> |  | 4.0<br><sub>6,5,2,2,3</sub> |  | 3.2<br><sub>3,1,0,3,2</sub> |  | 2.1<br><sub>3,2,2,2,0</sub> |  | 1.3 | 0.5 | 0.8 | 20.5 |
| Dylan Harper | 99% | 28.9<br><sub>32,-,-,32,32</sub> | 18.1<br><sub>11,-,-,17,25</sub> |  | 4.8<br><sub>4,-,-,4,3</sub> |  | 5.0<br><sub>7,-,-,7,4</sub> |  | 1.2<br><sub>0,-,-,1,1</sub> |  | 0.9 | 0.2 | 1.7 | 27.8 |
| Julian Champagnie | 99% | 28.2<br><sub>30,30,32,31,31</sub> | 10.5<br><sub>5,2,6,6,14</sub> |  | 5.2<br><sub>5,4,4,7,5</sub> |  | 1.9<br><sub>3,0,2,2,0</sub> |  | 2.1<br><sub>1,0,1,2,4</sub> |  | 0.9 | 0.5 | 0.7 | 17.6 |
| Tobias Harris | 98% | 21.8<br><sub>-,15,22,-,23</sub> | 10.8<br><sub>-,6,11,-,10</sub> |  | 5.3<br><sub>-,4,6,-,12</sub> |  | 1.7<br><sub>-,1,2,-,1</sub> |  | 0.8<br><sub>-,1,1,-,0</sub> |  | 0.9 | 0.5 | 1.1 | 17.8 |
| Carter Bryant | 99% | 20.9<br><sub>22,31,26,28,20</sub> | 6.5<br><sub>7,6,5,10,3</sub> |  | 3.6<br><sub>3,6,3,2,0</sub> |  | 1.5<br><sub>0,2,3,0,2</sub> |  | 1.1<br><sub>1,1,1,2,1</sub> |  | 0.5 | 0.5 | 0.7 | 11.6 |
| Jordan McLaughlin | 88% | 13.4<br><sub>6,15,15,17,12</sub> | 3.8<br><sub>0,1,5,4,0</sub> |  | 2.0<br><sub>1,2,1,6,2</sub> |  | 2.1<br><sub>0,3,4,2,0</sub> |  | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.9 | 0.1 | 0.5 | 7.9 |
| Luke Kornet | 99% | 13.4<br><sub>-,11,-,-,12</sub> | 3.6<br><sub>-,0,-,-,4</sub> |  | 3.7<br><sub>-,0,-,-,4</sub> |  | 1.2<br><sub>-,1,-,-,0</sub> |  | 0.0<br><sub>-,0,-,-,0</sub> |  | 0.4 | 0.5 | 0.3 | 8.6 |
| Harrison Barnes | 71% | 11.8<br><sub>14,19,13,14,-</sub> | 4.3<br><sub>0,4,4,0,-</sub> |  | 1.4<br><sub>2,2,2,0,-</sub> |  | 0.9<br><sub>0,1,1,0,-</sub> |  | 0.5<br><sub>0,0,1,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 6.6 |
| Tarris Reed Jr. | 86% | 8.7<br><sub>9,3,18,20,2</sub> | 2.6<br><sub>0,0,8,6,0</sub> |  | 3.2<br><sub>2,1,4,8,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.4 | 0.6 | 6.2 |
| Ja'Kobi Gillespie | 76% | 8.0<br><sub>-,24,11,11,3</sub> | 2.9<br><sub>-,17,0,3,0</sub> |  | 0.8<br><sub>-,1,1,0,0</sub> |  | 0.9<br><sub>-,2,2,0,0</sub> |  | 0.4<br><sub>-,5,0,1,0</sub> |  | 0.4 | 0.1 | 0.3 | 4.5 |
| Maliq Brown | 52% | 6.5<br><sub>-,-,-,2,-</sub> | 0.4<br><sub>-,-,-,0,-</sub> |  | 1.6<br><sub>-,-,-,1,-</sub> |  | 0.8<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.2 | 0.4 | 2.7 |
| David Jones Garcia | 52% | 6.0<br><sub>-,-,-,2,-</sub> | 2.6<br><sub>-,-,-,0,-</sub> |  | 1.2<br><sub>-,-,-,1,-</sub> |  | 1.0<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.7 |

</details>


### IND @ LAL
Out: Tyrese Haliburton (IND), Quenton Jackson (IND), Ben Sheppard (IND), Braden Smith (IND)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic STL over 1.5 (2+) | IND @ LAL | draftkings | 2.36 | 2.34 | 1.89 | 52.9% | 39.7% | 42.8% | +1.0% | +24.9% | 0.2% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.0–118.8 | IND 26% | 3.79 / 1.36 | LAL -8.5 | 228.5 | LAL -9.5 covers 48%; o228.5 50% |
| Expected (weighted by chance each plays) | 109.9–119.0 | IND 25% | 3.99 / 1.33 | LAL -9.5 | 228.5 | LAL -9.5 covers 49%; o228.5 51% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Matisse Thybulle (LAL) | Questionable | 55% | 15.4 | 4.3 | 1.9 | 0.7 | 0.6 | 1.5 | 0.5 | 0.5 | 6.9 | small |
| Adou Thiero (LAL) | Questionable | 55% | 8.3 | 2.7 | 1.8 | 0.5 | 0.0 | 0.3 | 0.4 | 0.4 | 5.0 | small |

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 98% | 34.6<br><sub>27,28,38,29,37</sub> | 13.9<br><sub>5,4,11,8,10</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>2,3,3,2,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 9.3<br><sub>6,4,10,6,9</sub> | 7.5<br><sub>o 58% · u 42%</sub> | 1.7<br><sub>1,0,3,0,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.1 | 3.0 | 26.2 |
| Pascal Siakam | 98% | 33.0<br><sub>25,28,30,23,36</sub> | 21.4<br><sub>22,20,19,14,18</sub> | 22.5 · –<br><sub>o 46% · u 54%</sub> | 5.5<br><sub>1,6,5,2,1</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>4,3,3,2,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>3,4,2,1,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.4 | 2.2 | 31.1 |
| Aaron Nesmith | 96% | 32.4<br><sub>30,33,34,23,33</sub> | 14.7<br><sub>17,10,32,13,22</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>2,6,6,1,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.8<br><sub>4,4,3,2,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>2,2,6,3,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.4 | 1.9 | 21.6 |
| Kelly Oubre Jr. | 98% | 29.5<br><sub>32,33,31,30,24</sub> | 13.7<br><sub>16,14,8,33,9</sub> |  | 4.3<br><sub>5,7,4,2,3</sub> |  | 1.5<br><sub>1,0,2,1,0</sub> |  | 1.6<br><sub>4,2,2,8,0</sub> |  | 1.2 | 0.5 | 1.4 | 19.6 |
| Ivica Zubac | 98% | 29.0<br><sub>24,32,36,24,28</sub> | 13.0<br><sub>16,14,28,7,16</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 11.2<br><sub>12,13,16,8,10</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>4,1,3,2,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.5 | 1.9 | 26.3 |
| Obi Toppin | 98% | 20.9<br><sub>24,20,18,24,21</sub> | 10.5<br><sub>13,9,9,15,9</sub> |  | 3.9<br><sub>6,5,4,4,1</sub> |  | 1.8<br><sub>1,0,3,2,2</sub> |  | 1.4<br><sub>2,1,1,3,3</sub> |  | 0.6 | 0.2 | 1.2 | 16.2 |
| Jalen Slawson | 98% | 18.2<br><sub>4,9,14,21,27</sub> | 5.5<br><sub>3,3,5,5,8</sub> |  | 4.0<br><sub>1,0,2,7,9</sub> |  | 2.0<br><sub>0,2,0,4,4</sub> |  | 0.5<br><sub>0,1,1,1,1</sub> |  | 1.1 | 0.7 | 0.9 | 11.5 |
| T.J. McConnell | 91% | 17.1<br><sub>17,15,18,16,16</sub> | 8.3<br><sub>5,4,8,8,6</sub> |  | 2.3<br><sub>1,1,3,3,1</sub> |  | 5.7<br><sub>6,4,2,7,3</sub> |  | 0.2<br><sub>1,0,0,0,0</sub> |  | 1.1 | 0.2 | 1.5 | 16.3 |
| Jay Huff | 88% | 12.8<br><sub>3,16,2,10,10</sub> | 5.7<br><sub>0,13,0,5,0</sub> |  | 2.4<br><sub>2,5,0,3,1</sub> |  | 0.8<br><sub>1,1,0,0,1</sub> |  | 0.6<br><sub>0,3,0,0,0</sub> |  | 0.4 | 0.6 | 0.6 | 8.8 |
| Jarace Walker | 64% | 12.0<br><sub>8,-,-,10,1</sub> | 4.7<br><sub>1,-,-,6,0</sub> |  | 2.7<br><sub>3,-,-,2,0</sub> |  | 1.3<br><sub>0,-,-,2,0</sub> |  | 0.5<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.2 | 0.8 | 8.8 |
| Kobe Brown | 72% | 11.4<br><sub>-,-,-,-,1</sub> | 4.0<br><sub>-,-,-,-,2</sub> |  | 2.1<br><sub>-,-,-,-,1</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 7.2 |
| Larry Nance Jr. | 67% | 10.1<br><sub>19,-,10,10,-</sub> | 3.4<br><sub>7,-,0,2,-</sub> |  | 2.2<br><sub>4,-,0,1,-</sub> |  | 0.6<br><sub>1,-,2,1,-</sub> |  | 0.3<br><sub>1,-,0,0,-</sub> |  | 0.5 | 0.1 | 0.5 | 6.2 |
| Johnny Furphy | 3% | 9.6 | 2.6 |  | 2.4 |  | 0.9 |  | 0.2 |  | 0.4 | 0.1 | 0.5 | 6.0 |
| Blake Wesley | 52% | 7.6<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 4.8 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic | 99% | 37.3<br><sub>-,-,35,37,-</sub> | 36.0<br><sub>-,-,42,42,-</sub> | 32.5 · –<br><sub>o 51% · u 49%</sub> | 7.2<br><sub>-,-,4,7,-</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 8.2<br><sub>-,-,4,11,-</sub> | 6.5<br><sub>o 58% · u 42%</sub> | 4.6<br><sub>-,-,8,6,-</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.8 | 0.5 | 4.3 | 51.5 |
| Austin Reaves | 99% | 36.9<br><sub>35,36,39,38,36</sub> | 24.5<br><sub>34,31,35,35,27</sub> | 23.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>3,3,10,7,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.5<br><sub>7,10,4,8,8</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>0,1,5,6,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.5 | 2.9 | 34.7 |
| Walker Kessler | 99% | 33.0<br><sub>35,34,34,30,35</sub> | 11.1<br><sub>12,10,7,12,12</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 12.1<br><sub>12,10,12,8,13</sub> | 10.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>4,2,4,3,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.9 | 2.6 | 1.4 | 25.3 |
| Quentin Grimes | 99% | 32.4<br><sub>39,40,32,31,37</sub> | 13.1<br><sub>24,19,14,9,25</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>2,8,4,2,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 3.1<br><sub>3,5,1,3,7</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>2,5,3,3,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.4 | 1.5 | 19.8 |
| Jake LaRavia | 99% | 29.2<br><sub>24,29,28,34,37</sub> | 8.0<br><sub>2,15,6,11,13</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>4,8,4,2,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>3,3,4,3,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9<br><sub>0,2,0,2,2</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 1.4 | 0.6 | 1.0 | 14.9 |
| Ziaire Williams | 99% | 21.5<br><sub>21,17,13,20,32</sub> | 7.0<br><sub>5,4,3,3,14</sub> |  | 2.8<br><sub>2,3,3,1,6</sub> |  | 1.1<br><sub>0,3,0,0,3</sub> |  | 1.1<br><sub>1,0,1,1,3</sub> |  | 1.0 | 0.3 | 0.7 | 10.9 |
| Collin Sexton | 99% | 17.7<br><sub>20,18,11,17,23</sub> | 9.8<br><sub>16,9,6,8,14</sub> |  | 2.0<br><sub>3,1,1,3,2</sub> |  | 2.0<br><sub>2,4,1,2,4</sub> |  | 1.0<br><sub>1,3,0,1,0</sub> |  | 0.7 | 0.2 | 1.4 | 13.9 |
| Sandro Mamukelashvili | 99% | 17.3<br><sub>17,22,17,9,19</sub> | 6.4<br><sub>10,9,4,0,6</sub> |  | 3.8<br><sub>1,3,0,2,6</sub> |  | 1.2<br><sub>0,1,3,1,2</sub> |  | 0.7<br><sub>2,0,0,0,0</sub> |  | 0.6 | 0.4 | 0.6 | 11.4 |
| Jarred Vanderbilt | 63% | 10.0<br><sub>-,4,-,-,11</sub> | 2.0<br><sub>-,2,-,-,0</sub> |  | 3.0<br><sub>-,3,-,-,5</sub> |  | 0.7<br><sub>-,0,-,-,1</sub> |  | 0.0<br><sub>-,0,-,-,0</sub> |  | 0.6 | 0.2 | 0.4 | 5.7 |
| Arthur Kaluma | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Cameron Carr | 48% | 7.9<br><sub>-,-,-,-,8</sub> | 3.4<br><sub>-,-,-,-,3</sub> |  | 1.1<br><sub>-,-,-,-,2</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.3 | 0.1 | 0.4 | 4.9 |
| Carson Cooper | 35% | 7.9<br><sub>13,-,-,-,-</sub> | 2.4<br><sub>4,-,-,-,-</sub> |  | 2.5<br><sub>4,-,-,-,-</sub> |  | 1.1<br><sub>4,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Kevon Looney | 8% | 7.2<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.4 |
| Jaden Hardy | 16% | 6.5<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.4 |
| Chris Manon | 52% | 5.5<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 2.9 |
| Bronny James | 36% | 5.3<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.2 |

</details>


### DEN @ LAC
Out: Bradley Beal (LAC), Aaron Gordon (LAC), Yanic Konan Niederhauser (LAC), Trevon Brazile (DEN), Bryce Hopkins (DEN), Cam Whitmore (DEN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Rui Hachimura 3PM under 1.5 | DEN @ LAC | draftkings | 2.37 | 2.35 | 1.89 | 52.9% | 39.4% | 42.6% | +1.0% | +25.5% | 0.2% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 116.6–109.9 | DEN 69% | 1.46 / 3.18 | LAC +6.5 | 226.5 | LAC +8.5 covers 55%; o230.5 41% |
| Expected (weighted by chance each plays) | 116.2–110.5 | DEN 66% | 1.52 / 2.94 | LAC +5.5 | 226.5 | LAC +8.5 covers 58%; o230.5 42% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Isaiah Jackson (LAC) | Day-To-Day | 70% | 19.7 | 8.3 | 5.9 | 1.6 | 0.1 | 1.0 | 1.0 | 1.0 | 15.9 | small |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 34.0<br><sub>37,32,33,39,39</sub> | 23.0<br><sub>17,31,20,33,29</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>2,5,2,5,7</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.7<br><sub>7,4,2,10,10</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>1,5,2,4,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.6 | 2.4 | 32.8 |
| Nikola Jokic | 99% | 33.9<br><sub>32,30,34,39,37</sub> | 24.1<br><sub>18,19,30,29,18</sub> | 24.5 · –<br><sub>o 49% · u 51%</sub> | 10.6<br><sub>4,5,5,11,4</sub> | 11.5<br><sub>o 44% · u 56%</sub> | 9.2<br><sub>7,10,6,9,7</sub> | 8.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>2,0,1,2,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.7 | 3.6 | 43.8 |
| Christian Braun | 99% | 28.7<br><sub>30,29,32,33,33</sub> | 10.5<br><sub>10,19,9,6,9</sub> | 11.5 · –<br><sub>o 45% · u 55%</sub> | 4.0<br><sub>4,2,7,3,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>4,2,1,3,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>1,3,1,0,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.0 | 0.3 | 1.1 | 16.9 |
| Rui Hachimura | 99% | 27.5<br><sub>-,-,-,-,33</sub> | 11.1<br><sub>-,-,-,-,9</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>-,-,-,-,6</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>-,-,-,-,0</sub> |  | 1.5<br><sub>-,-,-,-,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.8 | 0.3 | 0.9 | 17.3 |
| Cameron Johnson | 99% | 26.3<br><sub>21,23,26,27,29</sub> | 11.8<br><sub>13,13,9,8,14</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>1,5,3,3,5</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>0,8,2,1,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.7<br><sub>3,2,1,2,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.2 | 1.0 | 17.6 |
| Derrick Jones Jr. | 99% | 21.5<br><sub>-,-,-,-,21</sub> | 7.9<br><sub>-,-,-,-,12</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>-,-,-,-,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.0<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.6 | 0.8 | 12.2 |
| DeMar DeRozan | 98% | 17.6<br><sub>23,21,22,21,13</sub> | 9.0<br><sub>15,9,17,12,4</sub> |  | 2.0<br><sub>2,1,4,4,4</sub> |  | 2.0<br><sub>3,4,1,4,1</sub> |  | 0.2<br><sub>0,0,1,0,0</sub> |  | 0.6 | 0.2 | 0.9 | 13.0 |
| Kris Dunn | 99% | 16.2<br><sub>-,-,-,-,16</sub> | 4.3<br><sub>-,-,-,-,5</sub> | 3.5 · –<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.2<br><sub>-,-,-,-,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.3<br><sub>-,-,-,-,1</sub> |  | 1.1 | 0.2 | 0.9 | 8.9 |
| Marvin Bagley III | 99% | 13.4<br><sub>12,15,14,20,11</sub> | 6.8<br><sub>5,8,10,6,6</sub> |  | 3.7<br><sub>3,2,1,5,2</sub> |  | 0.7<br><sub>0,0,2,0,0</sub> |  | 0.3<br><sub>1,0,2,0,0</sub> |  | 0.4 | 0.4 | 0.6 | 11.2 |
| Julian Strawther | 91% | 12.8<br><sub>23,16,16,22,9</sub> | 6.4<br><sub>17,17,10,10,0</sub> |  | 1.8<br><sub>5,5,1,1,2</sub> |  | 1.0<br><sub>2,1,4,2,1</sub> |  | 0.8<br><sub>3,2,0,2,0</sub> |  | 0.4 | 0.1 | 0.7 | 9.2 |
| Spencer Jones | 72% | 8.6<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.7 |
| Ryan Nembhard | 67% | 7.7<br><sub>11,16,15,9,-</sub> | 2.5<br><sub>0,5,5,0,-</sub> |  | 0.8<br><sub>2,0,2,2,-</sub> |  | 1.4<br><sub>2,3,3,2,-</sub> |  | 0.1<br><sub>0,1,1,0,-</sub> |  | 0.3 | 0.1 | 0.6 | 4.7 |
| Tyus Jones | 48% | 6.2<br><sub>4,3,-,-,-</sub> | 1.6<br><sub>0,0,-,-,-</sub> |  | 0.6<br><sub>0,0,-,-,-</sub> |  | 1.1<br><sub>0,0,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.2 |
| Alpha Diallo | 47% | 5.8<br><sub>4,3,-,-,-</sub> | 2.1<br><sub>2,0,-,-,-</sub> |  | 1.0<br><sub>1,1,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.5 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland | 99% | 34.4<br><sub>32,34,38,23,27</sub> | 22.3<br><sub>16,22,28,10,16</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>2,1,4,1,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 7.7<br><sub>7,7,7,6,7</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 2.7<br><sub>1,3,1,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.2 | 3.7 | 32.9 |
| Brandon Ingram | 98% | 33.1<br><sub>37,35,41,26,9</sub> | 20.4<br><sub>35,18,22,12,5</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 5.6<br><sub>4,4,6,4,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>4,8,6,1,3</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>2,2,1,1,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.7 | 2.8 | 30.4 |
| Max Strus | 99% | 29.5<br><sub>24,21,24,20,26</sub> | 10.2<br><sub>10,5,3,3,8</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>4,4,9,3,2</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>5,1,1,0,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>1,1,1,1,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.8 | 0.2 | 1.2 | 18.5 |
| Keaton Wagler | 99% | 29.0<br><sub>17,16,17,26,24</sub> | 15.2<br><sub>9,10,7,14,20</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>1,8,2,3,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 3.5<br><sub>1,1,3,2,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>0,1,1,1,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.2 | 2.1 | 23.1 |
| Brook Lopez | 99% | 27.8<br><sub>26,23,27,22,18</sub> | 13.1<br><sub>1,7,0,7,9</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>7,2,2,3,2</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.1<br><sub>1,1,2,0,2</sub> |  | 1.8<br><sub>0,0,0,1,3</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.7 | 1.1 | 1.1 | 20.7 |
| Kobe Sanders | 91% | 27.8<br><sub>7,14,14,24,26</sub> | 10.1<br><sub>2,6,6,9,6</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>1,1,3,3,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.2<br><sub>0,0,1,2,0</sub> |  | 1.5<br><sub>0,2,2,3,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.2 | 1.2 | 15.7 |
| Baba Miller | 67% | 24.8<br><sub>-,14,-,16,31</sub> | 10.3<br><sub>-,16,-,4,7</sub> |  | 4.1<br><sub>-,2,-,2,5</sub> |  | 2.5<br><sub>-,0,-,1,3</sub> |  | 0.6<br><sub>-,0,-,0,1</sub> |  | 0.8 | 0.7 | 1.2 | 17.0 |
| Gradey Dick | 58% | 21.1<br><sub>-,-,-,9,18</sub> | 9.1<br><sub>-,-,-,9,5</sub> |  | 3.3<br><sub>-,-,-,2,0</sub> |  | 1.1<br><sub>-,-,-,0,0</sub> |  | 0.8<br><sub>-,-,-,1,1</sub> |  | 0.8 | 0.2 | 0.8 | 13.5 |
| Cam Christie | 58% | 18.0<br><sub>-,-,-,-,15</sub> | 6.1<br><sub>-,-,-,-,7</sub> |  | 2.5<br><sub>-,-,-,-,1</sub> |  | 1.3<br><sub>-,-,-,-,2</sub> |  | 0.6<br><sub>-,-,-,-,1</sub> |  | 0.7 | 0.2 | 0.8 | 9.9 |
| Jalen Pickett | 38% | 17.0<br><sub>-,-,-,-,12</sub> | 6.1<br><sub>-,-,-,-,8</sub> |  | 2.2<br><sub>-,-,-,-,1</sub> |  | 2.7<br><sub>-,-,-,-,3</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> |  | 0.5 | 0.1 | 0.8 | 11.1 |
| Zeke Nnaji | 52% | 16.7<br><sub>4,3,-,-,-</sub> | 5.7<br><sub>3,2,-,-,-</sub> |  | 3.4<br><sub>0,0,-,-,-</sub> |  | 0.8<br><sub>0,0,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.6 | 0.7 | 0.7 | 9.9 |
| Nick Martinelli | 63% | 16.4<br><sub>-,-,-,3,11</sub> | 6.2<br><sub>-,-,-,0,4</sub> |  | 4.4<br><sub>-,-,-,1,5</sub> |  | 1.7<br><sub>-,-,-,0,3</sub> |  | 0.5<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.3 | 0.8 | 12.3 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-21/`._
