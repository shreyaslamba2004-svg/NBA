# NBA model · Thu 31 Dec 2026 (US date)

Updated **Fri 01 Jan, 01:08 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-31/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Pascal Siakam PRA over 44.5 (45+) | ORL @ IND | draftkings | 14.60 | 12.66 | 8.15 | 12.3% | 6.4% | 7.9% | +15.4% | +79.1% | 0.3% |
| Pascal Siakam PRA over 49.5 (50+) | ORL @ IND | draftkings | 26.00 | 22.78 | 14.94 | 6.7% | 3.6% | 4.4% | +14.1% | +74.0% | 0.1% |
| Trey Lyles REB over 9.5 (10+) | DEN @ MIN | draftkings | 10.90 | 9.74 | 6.58 | 15.2% | 8.6% | 10.3% | +12.0% | +65.8% | 0.3% |
| Kel'el Ware AST over 3.5 (4+) | MIL @ ATL | draftkings | 6.12 | 5.51 | 3.77 | 26.5% | 15.3% | 18.1% | +11.0% | +62.2% | 0.5% |
| Domantas Sabonis AST over 7.5 (8+) | BKN @ SAC | draftkings | 14.20 | 12.87 | 8.90 | 11.2% | 6.6% | 7.8% | +10.4% | +59.6% | 0.2% |
| Kel'el Ware AST over 5.5 (6+) | MIL @ ATL | draftkings | 25.00 | 22.83 | 15.99 | 6.2% | 3.7% | 4.4% | +9.6% | +56.3% | 0.1% |
| NOP to win | LAL @ NOP | unibet | 6.40 | 5.90 | 4.05 | 24.7% | 17.0% | 17.0% | +8.5% | +57.9% | 0.4% |
| Wendell Carter Jr. REB over 13.5 (14+) | ORL @ IND | draftkings | 15.20 | 14.04 | 10.07 | 9.9% | 6.2% | 7.1% | +8.2% | +50.9% | 0.1% |
| Tyler Herro AST over 7.5 (8+) | MIL @ ATL | draftkings | 8.00 | 7.42 | 5.36 | 18.7% | 11.7% | 13.5% | +7.8% | +49.4% | 0.3% |
| Wendell Carter Jr. REB over 11.5 (12+) | ORL @ IND | draftkings | 7.00 | 6.50 | 4.69 | 21.3% | 13.4% | 15.4% | +7.8% | +49.3% | 0.3% |
| Tyler Herro AST over 9.5 (10+) | MIL @ ATL | draftkings | 23.00 | 21.41 | 15.50 | 6.5% | 4.1% | 4.7% | +7.5% | +48.4% | 0.1% |
| Shai Gilgeous-Alexander AST over 9.5 (10+) | MIA @ OKC | draftkings | 8.50 | 7.99 | 5.91 | 16.9% | 11.0% | 12.5% | +6.4% | +43.9% | 0.2% |
| Bennett Stirtz PRA over 19.5 (20+) | MIA @ OKC | draftkings | 5.22 | 4.91 | 3.63 | 27.5% | 17.9% | 20.4% | +6.3% | +43.8% | 0.4% |
| Jaden McDaniels AST over 7.5 (8+) | DEN @ MIN | draftkings | 19.80 | 18.62 | 13.78 | 7.3% | 4.7% | 5.4% | +6.3% | +43.7% | 0.1% |
| Jaden McDaniels AST over 5.5 (6+) | DEN @ MIN | draftkings | 5.98 | 5.63 | 4.17 | 24.0% | 15.6% | 17.8% | +6.2% | +43.4% | 0.3% |
| Victor Wembanyama PTS over 49.5 (50+) | SAS @ CHA | draftkings | 29.00 | 27.32 | 20.22 | 4.9% | 3.2% | 3.7% | +6.2% | +43.4% | 0.1% |
| Bennett Stirtz PRA over 24.5 (25+) | MIA @ OKC | draftkings | 12.80 | 12.08 | 8.98 | 11.1% | 7.3% | 8.3% | +6.0% | +42.6% | 0.1% |
| Trey Lyles REB over 11.5 (12+) | DEN @ MIN | draftkings | 24.00 | 22.68 | 16.87 | 5.9% | 3.9% | 4.4% | +5.9% | +42.2% | 0.1% |
| Trey Lyles REB over 7.5 (8+) | DEN @ MIN | draftkings | 4.27 | 4.03 | 3.01 | 33.2% | 21.9% | 24.8% | +5.9% | +41.9% | 0.4% |
| Ayo Dosunmu AST over 7.5 (8+) | DEN @ MIN | draftkings | 12.00 | 11.35 | 8.48 | 11.8% | 7.8% | 8.8% | +5.8% | +41.5% | 0.1% |
| Zuby Ejiofor REB over 9.5 (10+) | MIL @ ATL | draftkings | 14.20 | 13.42 | 10.04 | 10.0% | 6.6% | 7.4% | +5.7% | +41.4% | 0.1% |
| Walker Kessler BLK over 4.5 (5+) | LAL @ NOP | draftkings | 7.10 | 6.72 | 5.03 | 19.9% | 13.2% | 14.9% | +5.7% | +41.1% | 0.2% |
| Kingston Flemings AST over 11.5 (12+) | MIL @ ATL | draftkings | 18.20 | 17.27 | 12.97 | 7.7% | 5.1% | 5.8% | +5.5% | +40.3% | 0.1% |
| Walker Kessler BLK over 5.5 (6+) | LAL @ NOP | draftkings | 14.00 | 13.30 | 10.04 | 10.0% | 6.7% | 7.5% | +5.2% | +39.5% | 0.1% |
| LAC to win | LAC @ CLE | betfair_ex_au | 5.46 | 5.19 | 3.64 | 27.4% | 19.2% | 19.2% | +5.2% | +50.0% | 0.3% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Keegan Murray REB over 3.5 (4+) | BKN @ SAC | draftkings | 2.16 | Keegan Murray | void | 65.4% | +5.1% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| OG Anunoby AST over 2.5 (3+) | NYK @ PHX | draftkings | 2.36 | 2.22 | 3.24 | 30.8% | 50.0% | 45.1% | +6.4% | -27.2% | 1.2% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| SAS @ CHA | Fri 01 Jan 05:00 | 111.0–105.6 | SAS 65% | 1.54 / 2.87 | CHA +5.5 | 216.5 | CHA +8.5 covers 58%; o206.5 71% |
| MIL @ ATL | Fri 01 Jan 07:00 | 103.2–114.1 | MIL 23% | 4.44 / 1.29 | ATL -10.5 | 217.5 | ATL -10.5 covers 51%; o228.5 27% |
| LAC @ CLE | Fri 01 Jan 07:00 | 106.7–115.8 | LAC 26% | 3.86 / 1.35 | CLE -9.5 | 222.5 | CLE -11.5 covers 43%; o229.5 35% |
| ORL @ IND | Fri 01 Jan 07:00 | 108.6–111.7 | ORL 41% | 2.43 / 1.70 | IND -3.5 | 220.5 | IND -1.5 covers 56%; o218.5 53% |
| DEN @ MIN | Fri 01 Jan 08:00 | 114.6–112.4 | DEN 56% | 1.77 / 2.29 | MIN +2.5 | 226.5 | MIN +2.5 covers 50%; o230.5 42% |
| BKN @ SAC | Fri 01 Jan 10:00 | 114.3–108.0 | BKN 67% | 1.49 / 3.06 | SAC +6.5 | 222.5 | SAC +4.5 covers 45%; o224.5 45% |
| LAL @ NOP | Fri 01 Jan 12:00 | 120.3–108.9 | LAL 79% | 1.27 / 4.77 | NOP +11.5 | 228.5 | NOP +12.5 covers 53%; o226.5 55% |
| MIA @ OKC | Fri 01 Jan 12:00 | 113.8–117.9 | MIA 38% | 2.62 / 1.62 | OKC -4.5 | 231.5 | OKC -2.5 covers 56%; o228.5 56% |
| NYK @ PHX | Fri 01 Jan 13:00 | 112.8–108.2 | NYK 63% | 1.59 / 2.69 | PHX +4.5 | 220.5 | PHX +2.5 covers 43%; o214.5 63% |

### SAS @ CHA
Out: PJ Hall (CHA), Kon Knueppel (CHA), Coby White (CHA), De'Aaron Fox (SAS), Keldon Johnson (SAS)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dylan Harper PTS under 18.5 | SAS @ CHA | draftkings | 1.98 | 1.96 | 1.62 | 61.9% | 47.2% | 50.9% | +0.9% | +22.5% | 0.2% |
| Dennis Schroder PA under 16.5 | SAS @ CHA | draftkings | 1.91 | 1.90 | 1.59 | 63.0% | 48.9% | 52.6% | +0.3% | +20.3% | 0.1% |
| Dylan Harper PR under 23.5 | SAS @ CHA | draftkings | 1.95 | 1.95 | 1.63 | 61.4% | 47.9% | 51.3% | +0.2% | +19.9% | 0.1% |
| Dylan Harper RA under 10.5 | SAS @ CHA | draftkings | 1.87 | 1.87 | 1.57 | 63.7% | 50.0% | 53.5% | +0.1% | +19.2% | 0.0% |
| Grayson Allen PTS under 14.5 | SAS @ CHA | draftkings | 1.79 | 1.79 | 1.50 | 66.6% | 52.3% | 56.0% | +0.0% | +19.1% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.0–105.6 | SAS 65% | 1.54 / 2.87 | CHA +5.5 | 216.5 | CHA +8.5 covers 58%; o206.5 71% |
| Expected (weighted by chance each plays) | 110.9–105.7 | SAS 65% | 1.54 / 2.85 | CHA +5.5 | 216.5 | CHA +8.5 covers 59%; o206.5 71% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Maliq Brown (SAS) | Day-To-Day | 70% | 6.4 | 0.3 | 1.5 | 0.6 | 0.0 | 0.1 | 0.2 | 0.3 | 2.4 | small |

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Victor Wembanyama | 99% | 33.6<br><sub>-,34,35,-,28</sub> | 28.8<br><sub>-,25,41,-,25</sub> | 28.5 · –<br><sub>o 49% · u 51%</sub> | 12.1<br><sub>-,16,13,-,9</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>-,0,0,-,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>-,1,2,-,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.2 | 3.2 | 2.5 | 43.7 |
| Stephon Castle | 99% | 32.7<br><sub>31,33,35,28,29</sub> | 17.7<br><sub>25,14,4,24,19</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>3,1,3,4,6</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 6.7<br><sub>6,7,7,4,8</sub> | 7.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>4,3,1,3,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.3 | 2.6 | 29.0 |
| Devin Vassell | 99% | 31.8<br><sub>-,32,37,27,29</sub> | 11.6<br><sub>-,5,15,11,8</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>-,2,7,7,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>-,3,1,5,7</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>-,1,3,2,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.5 | 0.7 | 18.2 |
| Dylan Harper | 99% | 31.3<br><sub>32,35,35,28,33</sub> | 17.3<br><sub>30,21,4,26,20</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>5,8,3,4,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 4.6<br><sub>7,2,9,8,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.2<br><sub>2,1,0,4,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.2 | 1.7 | 26.8 |
| Julian Champagnie | 99% | 29.9<br><sub>35,32,35,23,28</sub> | 9.6<br><sub>8,11,7,11,10</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>7,7,5,8,6</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>4,2,2,2,1</sub> |  | 1.8<br><sub>2,2,2,3,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.4 | 0.7 | 16.3 |
| Tobias Harris | 98% | 24.2<br><sub>26,23,22,28,25</sub> | 10.1<br><sub>16,5,8,11,12</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>3,8,8,7,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.5<br><sub>2,4,1,3,1</sub> |  | 1.0<br><sub>3,0,1,2,2</sub> |  | 0.9 | 0.5 | 0.9 | 16.7 |
| Carter Bryant | 99% | 18.6<br><sub>27,17,16,25,21</sub> | 6.2<br><sub>19,8,5,21,18</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>8,1,4,3,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.0<br><sub>1,0,0,2,1</sub> |  | 0.9<br><sub>4,1,1,4,3</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.6 | 0.4 | 0.6 | 10.1 |
| Luke Kornet | 99% | 14.6<br><sub>22,4,13,22,20</sub> | 3.2<br><sub>6,0,4,2,8</sub> |  | 3.3<br><sub>5,1,3,6,6</sub> |  | 0.9<br><sub>3,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.4 | 7.4 |
| Ja'Kobi Gillespie | 91% | 12.2<br><sub>15,13,11,18,18</sub> | 3.2<br><sub>2,2,5,7,3</sub> |  | 1.0<br><sub>1,0,0,5,0</sub> |  | 1.2<br><sub>1,2,0,4,3</sub> |  | 0.3<br><sub>0,0,1,1,1</sub> |  | 0.5 | 0.1 | 0.3 | 5.3 |
| Harrison Barnes | 63% | 9.3<br><sub>6,3,-,18,-</sub> | 2.8<br><sub>0,0,-,6,-</sub> |  | 1.0<br><sub>0,1,-,1,-</sub> |  | 0.6<br><sub>0,0,-,2,-</sub> |  | 0.3<br><sub>0,0,-,2,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.3 |
| Jordan McLaughlin | 80% | 8.6<br><sub>14,4,-,-,8</sub> | 2.0<br><sub>4,0,-,-,0</sub> |  | 1.2<br><sub>1,0,-,-,2</sub> |  | 1.1<br><sub>1,2,-,-,2</sub> |  | 0.1<br><sub>1,0,-,-,0</sub> |  | 0.5 | 0.1 | 0.4 | 4.3 |
| Tarris Reed Jr. | 63% | 7.9<br><sub>21,10,-,17,-</sub> | 2.1<br><sub>6,3,-,7,-</sub> |  | 2.4<br><sub>9,1,-,9,-</sub> |  | 0.3<br><sub>2,0,-,2,-</sub> |  | 0.0<br><sub>0,0,-,0,-</sub> |  | 0.2 | 0.3 | 0.5 | 4.8 |
| David Jones Garcia | 63% | 5.9<br><sub>10,-,-,7,-</sub> | 2.6<br><sub>2,-,-,6,-</sub> |  | 1.2<br><sub>4,-,-,1,-</sub> |  | 0.9<br><sub>3,-,-,1,-</sub> |  | 0.1<br><sub>0,-,-,1,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.7 |

</details>

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid | 99% | 33.1<br><sub>37,36,34,-,31</sub> | 18.4<br><sub>17,23,31,-,20</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 8.3<br><sub>16,9,10,-,10</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>3,4,3,-,5</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>2,6,3,-,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.8 | 0.7 | 2.6 | 29.5 |
| Brandon Miller | 99% | 32.1<br><sub>31,39,36,36,26</sub> | 20.1<br><sub>14,35,19,33,18</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>5,3,5,5,7</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>3,3,7,4,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.6<br><sub>2,4,2,4,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.5 | 2.2 | 28.7 |
| Grayson Allen | 99% | 27.8<br><sub>36,8,-,34,26</sub> | 12.7<br><sub>22,0,-,24,11</sub> | 14.5 · –<br><sub>o 43% · u 57%</sub> | 3.3<br><sub>6,1,-,6,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.9<br><sub>4,1,-,2,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>5,0,-,4,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.2 | 1.6 | 18.9 |
| Moussa Diabate | 96% | 27.5<br><sub>21,-,-,-,31</sub> | 9.6<br><sub>3,-,-,-,12</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 9.3<br><sub>7,-,-,-,5</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>4,-,-,-,3</sub> |  | 0.0<br><sub>0,-,-,-,0</sub> |  | 0.8 | 0.8 | 1.2 | 21.2 |
| Dennis Schroder | 96% | 26.1<br><sub>18,26,33,34,28</sub> | 10.7<br><sub>6,19,20,17,13</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>6,3,2,2,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>3,4,5,7,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.0<br><sub>0,3,3,1,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.7 | 0.1 | 1.8 | 17.9 |
| Grant Williams | 98% | 21.7<br><sub>11,26,24,31,23</sub> | 7.5<br><sub>0,20,3,19,2</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>1,1,3,6,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.3<br><sub>0,1,1,0,1</sub> |  | 1.1<br><sub>0,3,1,4,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.5 | 0.4 | 0.8 | 12.0 |
| Christian Anderson | 99% | 21.5<br><sub>18,23,26,20,25</sub> | 8.6<br><sub>7,2,6,7,18</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>4,2,1,1,0</sub> |  | 2.9<br><sub>2,6,1,6,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.3<br><sub>2,0,2,1,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.6 | 0.2 | 1.3 | 13.8 |
| Sion James | 86% | 18.6<br><sub>-,9,20,15,24</sub> | 4.9<br><sub>-,4,15,8,6</sub> |  | 3.0<br><sub>-,1,2,2,7</sub> |  | 1.7<br><sub>-,3,1,1,0</sub> |  | 0.6<br><sub>-,0,3,2,0</sub> |  | 0.5 | 0.1 | 0.7 | 9.6 |
| Ryan Kalkbrenner | 99% | 18.1<br><sub>26,31,26,28,12</sub> | 5.3<br><sub>10,7,3,6,2</sub> |  | 4.9<br><sub>7,9,5,4,3</sub> |  | 1.4<br><sub>2,6,4,1,3</sub> |  | 0.0<br><sub>0,0,1,0,0</sub> |  | 0.4 | 0.9 | 0.7 | 11.5 |
| Tidjane Salaun | 91% | 12.4<br><sub>15,15,12,16,8</sub> | 4.5<br><sub>10,6,0,11,0</sub> |  | 2.9<br><sub>2,2,4,5,2</sub> |  | 0.6<br><sub>0,0,2,0,1</sub> |  | 0.6<br><sub>2,2,0,3,0</sub> |  | 0.3 | 0.2 | 0.5 | 8.0 |
| Royce O'Neale | 48% | 10.2<br><sub>-,-,14,6,-</sub> | 2.9<br><sub>-,-,8,0,-</sub> |  | 1.7<br><sub>-,-,0,0,-</sub> |  | 0.6<br><sub>-,-,1,0,-</sub> |  | 0.3<br><sub>-,-,2,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 5.1 |
| Hannes Steinbach | 76% | 10.0<br><sub>-,14,16,19,4</sub> | 3.3<br><sub>-,6,6,4,0</sub> |  | 3.1<br><sub>-,4,5,7,2</sub> |  | 0.5<br><sub>-,1,0,2,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.2 | 0.3 | 0.4 | 6.9 |
| Kylan Boswell | 30% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.1 |
| Liam McNeeley | 52% | 6.2<br><sub>-,1,-,-,3</sub> | 2.4<br><sub>-,0,-,-,0</sub> |  | 1.2<br><sub>-,0,-,-,0</sub> |  | 0.4<br><sub>-,0,-,-,0</sub> |  | 0.1<br><sub>-,0,-,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.0 |

</details>


### MIL @ ATL
Out: Mouhamed Gueye (ATL), Jalen Johnson (ATL), Asa Newell (ATL), Aaron Wiggins (ATL), Jaime Jaquez Jr. (MIL), Kam Jones (MIL), Kyle Kuzma (MIL), Ryan Rollins (MIL), Myles Turner (MIL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kingston Flemings PTS under 12.5 | MIL @ ATL | draftkings | 1.89 | 1.89 | 1.58 | 63.3% | 49.4% | 52.9% | +0.2% | +19.9% | 0.1% |
| AJ Green 3PM under 2.5 | MIL @ ATL | draftkings | 2.04 | 2.04 | 1.71 | 58.5% | 45.8% | 49.1% | +0.1% | +19.3% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 103.2–114.1 | MIL 23% | 4.44 / 1.29 | ATL -10.5 | 217.5 | ATL -10.5 covers 51%; o228.5 27% |
| Expected (weighted by chance each plays) | 103.8–114.9 | MIL 21% | 4.70 / 1.27 | ATL -10.5 | 219.5 | ATL -10.5 covers 51%; o228.5 31% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Wilson (ATL) | Questionable | 55% | 12.9 | 5.6 | 2.2 | 0.9 | 0.6 | 0.4 | 0.1 | 0.6 | 8.7 | small |
| RayJ Dennis (ATL) | Questionable | 55% | 11.9 | 4.8 | 1.8 | 1.9 | 0.5 | 0.4 | 0.2 | 0.8 | 8.6 | small |
| Rafael Castro (ATL) | Questionable | 55% | 6.8 | 2.3 | 1.5 | 0.5 | 0.1 | 0.4 | 0.2 | 0.4 | 4.2 | small |

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro | 88% | 33.3<br><sub>-,-,-,30,36</sub> | 21.2<br><sub>-,-,-,13,21</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>-,-,-,7,7</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.3<br><sub>-,-,-,4,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.8<br><sub>-,-,-,3,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.8 | 0.2 | 3.3 | 30.9 |
| Brayden Burries | 99% | 32.9<br><sub>33,33,36,24,37</sub> | 17.2<br><sub>4,18,15,16,24</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 6.3<br><sub>6,5,7,2,5</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 4.1<br><sub>4,1,2,1,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.7<br><sub>0,3,1,2,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.5 | 0.3 | 2.4 | 27.5 |
| Kel'el Ware | 99% | 31.2<br><sub>32,25,33,31,36</sub> | 15.7<br><sub>20,12,19,16,17</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 10.6<br><sub>6,10,19,11,10</sub> | 10.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>2,2,2,2,4</sub> |  | 1.1<br><sub>2,1,1,0,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 1.2 | 2.3 | 28.9 |
| AJ Green | 98% | 28.8<br><sub>19,31,32,29,33</sub> | 11.2<br><sub>1,15,12,6,6</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>4,4,5,1,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>1,1,2,0,5</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>0,5,3,2,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.6 | 0.2 | 1.2 | 16.1 |
| Nate Ament | 99% | 24.7<br><sub>-,19,-,18,27</sub> | 8.9<br><sub>-,4,-,9,11</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>-,1,-,3,5</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.2<br><sub>-,4,-,0,0</sub> |  | 1.0<br><sub>-,0,-,1,3</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.7 | 0.3 | 1.6 | 13.8 |
| Ousmane Dieng | 96% | 24.3<br><sub>24,27,23,-,23</sub> | 9.4<br><sub>9,12,0,-,9</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 3.8<br><sub>7,4,1,-,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>7,6,4,-,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>1,0,0,-,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.7 | 0.4 | 2.0 | 17.8 |
| Pete Nance | 99% | 21.9<br><sub>20,30,26,16,11</sub> | 6.3<br><sub>4,5,4,3,3</sub> |  | 2.9<br><sub>1,3,3,1,2</sub> |  | 1.4<br><sub>1,2,1,0,0</sub> |  | 0.9<br><sub>0,0,1,1,1</sub> |  | 0.5 | 0.4 | 0.9 | 10.7 |
| Kasparas Jakucionis | 67% | 19.5<br><sub>14,-,-,26,17</sub> | 9.0<br><sub>1,-,-,16,13</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 2.8<br><sub>4,-,-,4,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>1,-,-,6,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.9<br><sub>0,-,-,1,2</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.8 | 0.1 | 1.7 | 15.0 |
| Caris LeVert | 52% | 18.2<br><sub>-,-,-,-,-</sub> | 6.0<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.4 | 0.9 | 10.0 |
| Cormac Ryan | 67% | 16.1<br><sub>14,1,-,5,6</sub> | 7.8<br><sub>5,0,-,0,0</sub> |  | 1.8<br><sub>2,0,-,0,0</sub> |  | 1.4<br><sub>1,0,-,2,1</sub> |  | 1.1<br><sub>1,0,-,0,0</sub> |  | 0.6 | 0.2 | 1.1 | 10.9 |
| Jericho Sims | 72% | 15.2<br><sub>-,20,14,16,12</sub> | 3.5<br><sub>-,6,2,5,0</sub> |  | 4.0<br><sub>-,8,1,1,2</sub> |  | 1.5<br><sub>-,0,2,1,3</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.2 | 1.1 | 9.0 |
| Bogoljub Markovic | 52% | 13.9<br><sub>-,1,7,17,-</sub> | 3.0<br><sub>-,0,0,2,-</sub> |  | 2.9<br><sub>-,1,1,4,-</sub> |  | 0.9<br><sub>-,0,0,2,-</sub> |  | 0.2<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.2 | 0.5 | 6.8 |

</details>

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels | 99% | 33.7<br><sub>34,31,35,26,36</sub> | 11.7<br><sub>6,2,22,13,18</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 8.8<br><sub>6,6,14,8,15</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 6.7<br><sub>7,6,4,3,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 0.6<br><sub>0,0,2,1,0</sub> |  | 2.9 | 0.5 | 1.6 | 27.1 |
| Nickeil Alexander-Walker | 99% | 32.6<br><sub>36,32,31,26,32</sub> | 22.6<br><sub>22,19,12,7,28</sub> | 22.5 · –<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>3,2,4,1,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.9<br><sub>2,5,4,1,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.3<br><sub>3,1,1,1,6</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.6 | 2.1 | 29.9 |
| Kingston Flemings | 97% | 31.5<br><sub>36,26,35,30,30</sub> | 12.0<br><sub>14,11,12,13,16</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>6,2,1,1,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 7.0<br><sub>8,5,8,5,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>0,0,0,0,2</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 1.2 | 0.2 | 2.4 | 22.8 |
| Onyeka Okongwu | 99% | 31.5<br><sub>36,26,33,25,29</sub> | 17.6<br><sub>28,21,29,12,15</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 8.4<br><sub>10,5,8,9,8</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>5,2,3,3,0</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>6,3,3,2,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.0 | 1.0 | 1.6 | 29.1 |
| Luguentz Dort | 99% | 29.2<br><sub>33,29,33,23,29</sub> | 11.5<br><sub>15,27,19,2,8</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>5,9,2,3,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>2,4,0,1,1</sub> |  | 1.9<br><sub>3,4,4,0,0</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.3 | 0.3 | 1.1 | 17.2 |
| Zuby Ejiofor | 98% | 24.0<br><sub>18,21,20,29,26</sub> | 9.5<br><sub>12,13,6,10,9</sub> | 9.5 · –<br><sub>o 45% · u 55%</sub> | 6.0<br><sub>1,9,3,10,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>0,0,3,1,1</sub> |  | 1.0<br><sub>2,2,0,1,1</sub> |  | 0.6 | 0.6 | 0.9 | 17.1 |
| Corey Kispert | 98% | 24.0<br><sub>21,29,18,-,23</sub> | 12.2<br><sub>9,16,0,-,11</sub> |  | 3.9<br><sub>2,5,2,-,6</sub> |  | 2.1<br><sub>2,0,2,-,2</sub> |  | 2.1<br><sub>1,4,0,-,3</sub> |  | 0.4 | 0.2 | 1.0 | 18.1 |
| CJ McCollum | 99% | 23.9<br><sub>-,-,-,-,18</sub> | 14.1<br><sub>-,-,-,-,2</sub> | 10.5 · –<br><sub>o 55% · u 45%</sub> | 2.9<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.4 | 1.8 | 20.6 |
| Jock Landale | 88% | 17.0<br><sub>12,21,15,19,18</sub> | 7.6<br><sub>0,11,5,11,5</sub> |  | 4.8<br><sub>3,6,3,6,3</sub> |  | 1.8<br><sub>2,2,1,2,5</sub> |  | 0.6<br><sub>0,0,0,1,1</sub> |  | 0.5 | 0.5 | 0.7 | 14.2 |
| Dorian Finney-Smith | 52% | 9.0<br><sub>4,-,8,9,-</sub> | 2.2<br><sub>2,-,0,0,-</sub> |  | 1.3<br><sub>1,-,0,0,-</sub> |  | 0.6<br><sub>0,-,0,1,-</sub> |  | 0.2<br><sub>0,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |

</details>


### LAC @ CLE
Out: Norchad Omier (CLE), Nae'Qwan Tomlin (CLE), Jaylon Tyson (CLE), Bradley Beal (LAC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Sam Merrill 3PM under 2.5 | LAC @ CLE | draftkings | 1.85 | 1.85 | 1.55 | 64.6% | 50.4% | 54.0% | +0.2% | +19.9% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 106.7–115.8 | LAC 26% | 3.86 / 1.35 | CLE -9.5 | 222.5 | CLE -11.5 covers 43%; o229.5 35% |
| Expected (weighted by chance each plays) | 107.9–116.2 | LAC 27% | 3.64 / 1.38 | CLE -8.5 | 223.5 | CLE -11.5 covers 42%; o229.5 39% |
| if Darius Garland plays | 108.2–116.4 | LAC 28% | 3.58 / 1.39 | CLE -8.5 | 224.5 | CLE -11.5 covers 41%; o229.5 40% |
| if Keaton Wagler plays | 107.1–116.3 | LAC 25% | 3.93 / 1.34 | CLE -9.5 | 223.5 | CLE -11.5 covers 44%; o229.5 37% |
| if Baba Miller plays | 107.0–115.9 | LAC 26% | 3.81 / 1.36 | CLE -8.5 | 222.5 | CLE -11.5 covers 43%; o229.5 36% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland (LAC) | Questionable | 55% | 30.2 | 18.7 | 2.3 | 6.8 | 2.3 | 1.0 | 0.2 | 2.9 | 27.8 | full tables below |
| Keaton Wagler (LAC) | Questionable | 55% | 28.1 | 14.5 | 4.0 | 3.2 | 1.8 | 0.8 | 0.2 | 2.0 | 21.6 | full tables below |
| Baba Miller (LAC) | Questionable | 55% | 25.5 | 11.7 | 4.8 | 3.0 | 0.8 | 1.0 | 0.7 | 1.5 | 19.5 | full tables below |

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram | 99% | 33.6<br><sub>24,36,29,-,35</sub> | 21.0<br><sub>6,11,19,-,18</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>3,3,1,-,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 5.0<br><sub>0,6,0,-,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>1,1,2,-,0</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.5 | 3.1 | 30.8 |
| Max Strus | 99% | 32.7<br><sub>20,37,20,33,31</sub> | 12.6<br><sub>5,18,5,11,14</sub> |  | 5.6<br><sub>4,12,3,9,5</sub> |  | 4.0<br><sub>1,4,2,4,4</sub> |  | 2.5<br><sub>1,4,0,1,4</sub> |  | 0.9 | 0.2 | 1.8 | 22.2 |
| Aaron Gordon | 99% | 30.7<br><sub>23,32,22,30,29</sub> | 15.5<br><sub>13,19,10,13,21</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 5.9<br><sub>7,4,6,7,10</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>1,5,3,7,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>0,2,0,1,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.7 | 0.4 | 1.8 | 25.4 |
| Kobe Sanders | 97% | 30.2<br><sub>19,26,18,29,27</sub> | 11.5<br><sub>4,16,4,15,6</sub> |  | 3.2<br><sub>1,4,2,1,2</sub> |  | 2.6<br><sub>2,0,2,1,1</sub> |  | 2.0<br><sub>0,4,1,5,2</sub> |  | 1.1 | 0.2 | 1.6 | 17.3 |
| Brook Lopez | 99% | 27.8<br><sub>20,22,22,35,23</sub> | 14.2<br><sub>12,18,14,21,3</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 5.3<br><sub>0,7,2,9,7</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>1,3,0,2,2</sub> |  | 2.1<br><sub>4,5,1,6,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 1.0 | 1.3 | 21.7 |
| Gradey Dick | 88% | 24.1<br><sub>19,13,20,21,15</sub> | 10.5<br><sub>2,5,7,14,3</sub> |  | 4.3<br><sub>11,3,6,4,0</sub> |  | 1.8<br><sub>3,3,2,0,1</sub> |  | 1.2<br><sub>0,1,0,2,1</sub> |  | 0.8 | 0.2 | 1.1 | 16.5 |
| Cam Christie | 63% | 23.9<br><sub>9,6,9,30,-</sub> | 8.3<br><sub>11,0,2,7,-</sub> |  | 3.0<br><sub>3,0,1,2,-</sub> |  | 2.2<br><sub>1,1,1,3,-</sub> |  | 1.0<br><sub>3,0,0,1,-</sub> |  | 0.9 | 0.2 | 1.1 | 13.5 |
| Jalen Pickett | 71% | 22.0<br><sub>23,17,25,21,15</sub> | 7.8<br><sub>5,6,7,6,7</sub> |  | 2.7<br><sub>0,0,3,3,3</sub> |  | 4.2<br><sub>5,5,7,3,6</sub> |  | 1.0<br><sub>1,0,2,0,1</sub> |  | 0.6 | 0.1 | 1.1 | 14.7 |
| Yanic Konan Niederhauser | 96% | 20.8<br><sub>20,15,14,13,17</sub> | 8.2<br><sub>10,8,7,9,6</sub> |  | 5.9<br><sub>6,5,5,2,7</sub> |  | 0.7<br><sub>0,0,2,0,0</sub> |  | 0.2<br><sub>1,0,0,0,0</sub> |  | 0.5 | 0.8 | 1.3 | 14.7 |
| Isaiah Jackson | 76% | 16.2<br><sub>-,-,-,-,-</sub> | 7.1<br><sub>-,-,-,-,-</sub> |  | 4.6<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.9 | 0.7 | 0.9 | 13.0 |
| Zeke Nnaji | 38% | 13.7<br><sub>-,-,7,-,-</sub> | 5.0<br><sub>-,-,2,-,-</sub> |  | 2.8<br><sub>-,-,3,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.5 | 0.6 | 8.6 |

</details>

<details><summary>CLE players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell | 99% | 36.2<br><sub>37,35,34,37,36</sub> | 27.0<br><sub>28,18,21,34,24</sub> | 25.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>2,4,2,4,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.6<br><sub>4,7,6,5,5</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 3.1<br><sub>5,2,2,5,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.6 | 0.3 | 2.8 | 37.0 |
| James Harden | 99% | 36.1<br><sub>34,35,36,36,36</sub> | 20.6<br><sub>22,17,26,29,24</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>4,2,2,5,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 7.5<br><sub>8,7,11,7,4</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 2.9<br><sub>2,3,5,2,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.5 | 3.5 | 32.9 |
| Evan Mobley | 99% | 34.6<br><sub>36,36,33,33,34</sub> | 16.9<br><sub>13,22,14,17,21</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 9.0<br><sub>9,12,10,6,8</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>1,3,4,4,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>2,4,0,0,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.8 | 1.2 | 1.8 | 29.6 |
| Jarrett Allen | 98% | 29.2<br><sub>27,32,26,31,27</sub> | 13.4<br><sub>11,11,19,16,10</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 9.0<br><sub>5,11,11,10,6</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>0,5,2,2,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.1 | 1.2 | 24.4 |
| Sam Merrill | 99% | 28.8<br><sub>22,34,30,29,32</sub> | 10.6<br><sub>6,26,8,10,15</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>3,2,1,8,6</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.4<br><sub>4,2,3,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>2,8,2,2,5</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.2 | 0.8 | 16.2 |
| Peyton Watson | 98% | 26.7<br><sub>26,-,25,23,30</sub> | 11.5<br><sub>16,-,13,3,17</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>3,-,5,3,5</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>1,-,2,0,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.2<br><sub>0,-,1,1,3</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 1.1 | 1.3 | 17.4 |
| Craig Porter Jr. | 88% | 16.6<br><sub>26,29,20,20,18</sub> | 3.7<br><sub>6,0,8,5,0</sub> | 4.5 · –<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>7,8,3,3,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.7<br><sub>8,3,3,1,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.2<br><sub>1,0,2,1,0</sub> |  | 0.8 | 0.5 | 0.9 | 9.5 |
| Meleek Thomas | 99% | 15.2<br><sub>20,18,20,17,6</sub> | 6.9<br><sub>5,5,5,9,2</sub> |  | 1.8<br><sub>2,4,3,1,2</sub> |  | 1.2<br><sub>0,3,1,5,0</sub> |  | 1.0<br><sub>1,1,1,1,0</sub> |  | 0.6 | 0.1 | 0.7 | 9.9 |
| Thomas Bryant | 88% | 13.2<br><sub>12,17,15,12,11</sub> | 5.9<br><sub>12,8,11,0,2</sub> |  | 3.5<br><sub>3,2,6,4,1</sub> |  | 0.6<br><sub>2,0,0,1,0</sub> |  | 0.7<br><sub>4,2,2,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 10.0 |
| Tyrese Proctor | 63% | 11.9<br><sub>-,-,-,2,12</sub> | 4.5<br><sub>-,-,-,0,5</sub> |  | 1.5<br><sub>-,-,-,0,1</sub> |  | 1.2<br><sub>-,-,-,1,0</sub> |  | 0.5<br><sub>-,-,-,0,1</sub> |  | 0.4 | 0.1 | 0.6 | 7.3 |
| Mario Hezonja | 35% | 8.7<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 6.9 |
| Khalifa Diop | 52% | 5.4<br><sub>-,-,-,1,-</sub> | 2.2<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,1,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.0 |

</details>

<details><summary>if Darius Garland plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell (CLE) | 99% | 36.2<br><sub>37,35,34,37,36</sub> | 27.0<br><sub>28,18,21,34,24</sub> | 25.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>2,4,2,4,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.6<br><sub>4,7,6,5,5</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 3.1<br><sub>5,2,2,5,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.6 | 0.3 | 2.9 | 37.1 |
| James Harden (CLE) | 99% | 36.1<br><sub>34,35,36,36,36</sub> | 20.7<br><sub>22,17,26,29,24</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>4,2,2,5,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 7.5<br><sub>8,7,11,7,4</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 3.0<br><sub>2,3,5,2,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.5 | 3.5 | 33.0 |
| Evan Mobley (CLE) | 99% | 34.6<br><sub>36,36,33,33,34</sub> | 17.0<br><sub>13,22,14,17,21</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 9.0<br><sub>9,12,10,6,8</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>1,3,4,4,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>2,4,0,0,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.8 | 1.2 | 1.8 | 29.7 |
| Jarrett Allen (CLE) | 98% | 29.3<br><sub>27,32,26,31,27</sub> | 13.4<br><sub>11,11,19,16,10</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 8.9<br><sub>5,11,11,10,6</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>0,5,2,2,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.1 | 1.2 | 24.4 |
| Sam Merrill (CLE) | 99% | 28.8<br><sub>22,34,30,29,32</sub> | 10.7<br><sub>6,26,8,10,15</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>3,2,1,8,6</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.4<br><sub>4,2,3,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>2,8,2,2,5</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.2 | 0.8 | 16.3 |
| Peyton Watson (CLE) | 98% | 26.8<br><sub>26,-,25,23,30</sub> | 11.5<br><sub>16,-,13,3,17</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>3,-,5,3,5</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>1,-,2,0,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.2<br><sub>0,-,1,1,3</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 1.1 | 1.3 | 17.4 |
| Craig Porter Jr. (CLE) | 88% | 16.6<br><sub>26,29,20,20,18</sub> | 3.7<br><sub>6,0,8,5,0</sub> | 4.5 · –<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>7,8,3,3,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.7<br><sub>8,3,3,1,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.2<br><sub>1,0,2,1,0</sub> |  | 0.8 | 0.5 | 0.9 | 9.4 |
| Meleek Thomas (CLE) | 99% | 15.3<br><sub>20,18,20,17,6</sub> | 6.9<br><sub>5,5,5,9,2</sub> |  | 1.8<br><sub>2,4,3,1,2</sub> |  | 1.2<br><sub>0,3,1,5,0</sub> |  | 1.0<br><sub>1,1,1,1,0</sub> |  | 0.6 | 0.1 | 0.7 | 10.0 |
| Thomas Bryant (CLE) | 88% | 13.3<br><sub>12,17,15,12,11</sub> | 6.0<br><sub>12,8,11,0,2</sub> |  | 3.5<br><sub>3,2,6,4,1</sub> |  | 0.6<br><sub>2,0,0,1,0</sub> |  | 0.7<br><sub>4,2,2,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 10.1 |
| Tyrese Proctor (CLE) | 63% | 11.7<br><sub>-,-,-,2,12</sub> | 4.5<br><sub>-,-,-,0,5</sub> |  | 1.5<br><sub>-,-,-,0,1</sub> |  | 1.2<br><sub>-,-,-,1,0</sub> |  | 0.5<br><sub>-,-,-,0,1</sub> |  | 0.4 | 0.1 | 0.6 | 7.2 |
| Mario Hezonja (CLE) | 35% | 8.7<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 6.8 |
| Khalifa Diop (CLE) | 52% | 5.3<br><sub>-,-,-,1,-</sub> | 2.2<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,1,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.0 |
| Brandon Ingram (LAC) | 99% | 33.2<br><sub>24,36,29,-,35</sub> | 19.2<br><sub>6,11,19,-,18</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>3,3,1,-,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 4.0<br><sub>0,6,0,-,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>1,1,2,-,0</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.5 | 2.7 | 27.9 |
| Max Strus (LAC) | 99% | 30.7<br><sub>20,37,20,33,31</sub> | 11.2<br><sub>5,18,5,11,14</sub> |  | 5.2<br><sub>4,12,3,9,5</sub> |  | 3.4<br><sub>1,4,2,4,4</sub> |  | 2.2<br><sub>1,4,0,1,4</sub> |  | 0.8 | 0.2 | 1.4 | 19.8 |
| Darius Garland (LAC) | 100% | 30.2<br><sub>-,8,-,-,-</sub> | 18.7<br><sub>-,2,-,-,-</sub> | 16.5 · – | 2.3<br><sub>-,0,-,-,-</sub> | 2.5 | 6.8<br><sub>-,2,-,-,-</sub> | 6.5 | 2.3<br><sub>-,0,-,-,-</sub> | 2.5 | 1.0 | 0.2 | 2.9 | 27.8 |
| Aaron Gordon (LAC) | 99% | 30.0<br><sub>23,32,22,30,29</sub> | 14.4<br><sub>13,19,10,13,21</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>7,4,6,7,10</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>1,5,3,7,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.2<br><sub>0,2,0,1,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.7 | 0.4 | 1.6 | 23.3 |
| Brook Lopez (LAC) | 99% | 27.2<br><sub>20,22,22,35,23</sub> | 13.0<br><sub>12,18,14,21,3</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 5.1<br><sub>0,7,2,9,7</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>1,3,0,2,2</sub> |  | 1.9<br><sub>4,5,1,6,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 1.1 | 1.1 | 19.9 |
| Kobe Sanders (LAC) | 97% | 26.6<br><sub>19,26,18,29,27</sub> | 9.3<br><sub>4,16,4,15,6</sub> |  | 2.9<br><sub>1,4,2,1,2</sub> |  | 2.0<br><sub>2,0,2,1,1</sub> |  | 1.6<br><sub>0,4,1,5,2</sub> |  | 1.0 | 0.2 | 1.2 | 14.2 |
| Gradey Dick (LAC) | 88% | 19.7<br><sub>19,13,20,21,15</sub> | 8.1<br><sub>2,5,7,14,3</sub> |  | 3.5<br><sub>11,3,6,4,0</sub> |  | 1.3<br><sub>3,3,2,0,1</sub> |  | 0.9<br><sub>0,1,0,2,1</sub> |  | 0.7 | 0.1 | 0.9 | 12.9 |
| Cam Christie (LAC) | 63% | 18.2<br><sub>9,6,9,30,-</sub> | 6.2<br><sub>11,0,2,7,-</sub> |  | 2.4<br><sub>3,0,1,2,-</sub> |  | 1.6<br><sub>1,1,1,3,-</sub> |  | 0.7<br><sub>3,0,0,1,-</sub> |  | 0.7 | 0.2 | 0.9 | 10.1 |
| Jalen Pickett (LAC) | 71% | 17.2<br><sub>23,17,25,21,15</sub> | 5.8<br><sub>5,6,7,6,7</sub> |  | 2.2<br><sub>0,0,3,3,3</sub> |  | 3.3<br><sub>5,5,7,3,6</sub> |  | 0.7<br><sub>1,0,2,0,1</sub> |  | 0.5 | 0.1 | 0.8 | 11.2 |
| Yanic Konan Niederhauser (LAC) | 96% | 17.1<br><sub>20,15,14,13,17</sub> | 6.6<br><sub>10,8,7,9,6</sub> |  | 4.9<br><sub>6,5,5,2,7</sub> |  | 0.6<br><sub>0,0,2,0,0</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.4 | 0.7 | 1.1 | 12.0 |
| Isaiah Jackson (LAC) | 76% | 14.6<br><sub>-,-,-,-,-</sub> | 6.1<br><sub>-,-,-,-,-</sub> |  | 4.2<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.7 | 0.8 | 11.4 |
| Zeke Nnaji (LAC) | 38% | 10.9<br><sub>-,-,7,-,-</sub> | 3.9<br><sub>-,-,2,-,-</sub> |  | 2.2<br><sub>-,-,3,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.4 | 0.5 | 6.6 |

</details>

<details><summary>if Baba Miller plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell (CLE) | 99% | 36.2<br><sub>37,35,34,37,36</sub> | 26.9<br><sub>28,18,21,34,24</sub> | 25.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>2,4,2,4,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.6<br><sub>4,7,6,5,5</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 3.1<br><sub>5,2,2,5,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.6 | 0.3 | 2.8 | 37.1 |
| James Harden (CLE) | 99% | 36.1<br><sub>34,35,36,36,36</sub> | 20.6<br><sub>22,17,26,29,24</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>4,2,2,5,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 7.4<br><sub>8,7,11,7,4</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 3.0<br><sub>2,3,5,2,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.5 | 3.5 | 32.8 |
| Evan Mobley (CLE) | 99% | 34.6<br><sub>36,36,33,33,34</sub> | 16.9<br><sub>13,22,14,17,21</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 9.0<br><sub>9,12,10,6,8</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>1,3,4,4,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>2,4,0,0,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.8 | 1.2 | 1.8 | 29.6 |
| Jarrett Allen (CLE) | 98% | 29.2<br><sub>27,32,26,31,27</sub> | 13.4<br><sub>11,11,19,16,10</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 8.9<br><sub>5,11,11,10,6</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>0,5,2,2,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.1 | 1.2 | 24.3 |
| Sam Merrill (CLE) | 99% | 28.9<br><sub>22,34,30,29,32</sub> | 10.7<br><sub>6,26,8,10,15</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>3,2,1,8,6</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.4<br><sub>4,2,3,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>2,8,2,2,5</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.2 | 0.8 | 16.2 |
| Peyton Watson (CLE) | 98% | 26.8<br><sub>26,-,25,23,30</sub> | 11.5<br><sub>16,-,13,3,17</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>3,-,5,3,5</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>1,-,2,0,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.2<br><sub>0,-,1,1,3</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 1.1 | 1.4 | 17.4 |
| Craig Porter Jr. (CLE) | 88% | 16.6<br><sub>26,29,20,20,18</sub> | 3.7<br><sub>6,0,8,5,0</sub> | 4.5 · –<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>7,8,3,3,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.7<br><sub>8,3,3,1,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.2<br><sub>1,0,2,1,0</sub> |  | 0.8 | 0.5 | 0.9 | 9.5 |
| Meleek Thomas (CLE) | 99% | 15.4<br><sub>20,18,20,17,6</sub> | 7.0<br><sub>5,5,5,9,2</sub> |  | 1.9<br><sub>2,4,3,1,2</sub> |  | 1.2<br><sub>0,3,1,5,0</sub> |  | 1.0<br><sub>1,1,1,1,0</sub> |  | 0.6 | 0.1 | 0.7 | 10.1 |
| Thomas Bryant (CLE) | 88% | 13.2<br><sub>12,17,15,12,11</sub> | 5.8<br><sub>12,8,11,0,2</sub> |  | 3.5<br><sub>3,2,6,4,1</sub> |  | 0.6<br><sub>2,0,0,1,0</sub> |  | 0.7<br><sub>4,2,2,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 9.9 |
| Tyrese Proctor (CLE) | 63% | 11.8<br><sub>-,-,-,2,12</sub> | 4.5<br><sub>-,-,-,0,5</sub> |  | 1.6<br><sub>-,-,-,0,1</sub> |  | 1.2<br><sub>-,-,-,1,0</sub> |  | 0.5<br><sub>-,-,-,0,1</sub> |  | 0.4 | 0.1 | 0.6 | 7.3 |
| Mario Hezonja (CLE) | 35% | 8.8<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 6.9 |
| Khalifa Diop (CLE) | 52% | 5.3<br><sub>-,-,-,1,-</sub> | 2.2<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,1,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.9 |
| Brandon Ingram (LAC) | 99% | 33.0<br><sub>24,36,29,-,35</sub> | 20.0<br><sub>6,11,19,-,18</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>3,3,1,-,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>0,6,0,-,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>1,1,2,-,0</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.5 | 3.0 | 29.1 |
| Max Strus (LAC) | 99% | 31.1<br><sub>20,37,20,33,31</sub> | 11.5<br><sub>5,18,5,11,14</sub> |  | 5.2<br><sub>4,12,3,9,5</sub> |  | 3.7<br><sub>1,4,2,4,4</sub> |  | 2.3<br><sub>1,4,0,1,4</sub> |  | 0.8 | 0.2 | 1.6 | 20.4 |
| Aaron Gordon (LAC) | 99% | 30.1<br><sub>23,32,22,30,29</sub> | 15.1<br><sub>13,19,10,13,21</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>7,4,6,7,10</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>1,5,3,7,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.2<br><sub>0,2,0,1,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.7 | 0.4 | 1.8 | 24.2 |
| Kobe Sanders (LAC) | 97% | 27.7<br><sub>19,26,18,29,27</sub> | 10.2<br><sub>4,16,4,15,6</sub> |  | 2.9<br><sub>1,4,2,1,2</sub> |  | 2.4<br><sub>2,0,2,1,1</sub> |  | 1.7<br><sub>0,4,1,5,2</sub> |  | 1.1 | 0.2 | 1.5 | 15.4 |
| Brook Lopez (LAC) | 99% | 27.5<br><sub>20,22,22,35,23</sub> | 13.3<br><sub>12,18,14,21,3</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 5.2<br><sub>0,7,2,9,7</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>1,3,0,2,2</sub> |  | 1.9<br><sub>4,5,1,6,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 1.1 | 1.3 | 20.5 |
| Baba Miller (LAC) | 100% | 25.5<br><sub>23,27,30,-,19</sub> | 11.7<br><sub>7,11,10,-,19</sub> | 10.5 · – | 4.8<br><sub>5,6,10,-,5</sub> | 4.5 | 3.0<br><sub>4,3,0,-,2</sub> | 1.5 | 0.8<br><sub>0,1,1,-,1</sub> |  | 1.0 | 0.7 | 1.5 | 19.5 |
| Gradey Dick (LAC) | 88% | 20.7<br><sub>19,13,20,21,15</sub> | 8.8<br><sub>2,5,7,14,3</sub> |  | 3.6<br><sub>11,3,6,4,0</sub> |  | 1.5<br><sub>3,3,2,0,1</sub> |  | 1.0<br><sub>0,1,0,2,1</sub> |  | 0.8 | 0.1 | 1.0 | 13.9 |
| Cam Christie (LAC) | 63% | 19.6<br><sub>9,6,9,30,-</sub> | 6.8<br><sub>11,0,2,7,-</sub> |  | 2.5<br><sub>3,0,1,2,-</sub> |  | 1.8<br><sub>1,1,1,3,-</sub> |  | 0.8<br><sub>3,0,0,1,-</sub> |  | 0.8 | 0.2 | 0.9 | 11.1 |
| Jalen Pickett (LAC) | 71% | 18.2<br><sub>23,17,25,21,15</sub> | 6.2<br><sub>5,6,7,6,7</sub> |  | 2.2<br><sub>0,0,3,3,3</sub> |  | 3.6<br><sub>5,5,7,3,6</sub> |  | 0.8<br><sub>1,0,2,0,1</sub> |  | 0.5 | 0.1 | 1.0 | 12.0 |
| Yanic Konan Niederhauser (LAC) | 96% | 17.9<br><sub>20,15,14,13,17</sub> | 6.8<br><sub>10,8,7,9,6</sub> |  | 5.0<br><sub>6,5,5,2,7</sub> |  | 0.6<br><sub>0,0,2,0,0</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.4 | 0.8 | 1.2 | 12.4 |
| Isaiah Jackson (LAC) | 76% | 15.4<br><sub>-,-,-,-,-</sub> | 6.6<br><sub>-,-,-,-,-</sub> |  | 4.4<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.7 | 0.9 | 12.2 |
| Zeke Nnaji (LAC) | 38% | 11.4<br><sub>-,-,7,-,-</sub> | 4.1<br><sub>-,-,2,-,-</sub> |  | 2.3<br><sub>-,-,3,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.5 | 0.5 | 7.1 |

</details>

<details><summary>if Keaton Wagler plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell (CLE) | 99% | 36.2<br><sub>37,35,34,37,36</sub> | 26.9<br><sub>28,18,21,34,24</sub> | 25.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>2,4,2,4,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.6<br><sub>4,7,6,5,5</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 3.1<br><sub>5,2,2,5,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.6 | 0.3 | 2.8 | 37.0 |
| James Harden (CLE) | 99% | 36.1<br><sub>34,35,36,36,36</sub> | 20.7<br><sub>22,17,26,29,24</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>4,2,2,5,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 7.4<br><sub>8,7,11,7,4</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 3.0<br><sub>2,3,5,2,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.5 | 3.5 | 32.9 |
| Evan Mobley (CLE) | 99% | 34.6<br><sub>36,36,33,33,34</sub> | 16.9<br><sub>13,22,14,17,21</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 9.0<br><sub>9,12,10,6,8</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>1,3,4,4,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>2,4,0,0,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.8 | 1.2 | 1.8 | 29.6 |
| Jarrett Allen (CLE) | 98% | 29.2<br><sub>27,32,26,31,27</sub> | 13.5<br><sub>11,11,19,16,10</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 8.9<br><sub>5,11,11,10,6</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>0,5,2,2,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.1 | 1.2 | 24.4 |
| Sam Merrill (CLE) | 99% | 28.8<br><sub>22,34,30,29,32</sub> | 10.7<br><sub>6,26,8,10,15</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>3,2,1,8,6</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.4<br><sub>4,2,3,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>2,8,2,2,5</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.2 | 0.8 | 16.2 |
| Peyton Watson (CLE) | 98% | 26.8<br><sub>26,-,25,23,30</sub> | 11.5<br><sub>16,-,13,3,17</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>3,-,5,3,5</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>1,-,2,0,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.2<br><sub>0,-,1,1,3</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 1.1 | 1.3 | 17.4 |
| Craig Porter Jr. (CLE) | 88% | 16.7<br><sub>26,29,20,20,18</sub> | 3.7<br><sub>6,0,8,5,0</sub> | 4.5 · –<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>7,8,3,3,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.7<br><sub>8,3,3,1,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.2<br><sub>1,0,2,1,0</sub> |  | 0.8 | 0.5 | 0.9 | 9.6 |
| Meleek Thomas (CLE) | 99% | 15.2<br><sub>20,18,20,17,6</sub> | 6.9<br><sub>5,5,5,9,2</sub> |  | 1.8<br><sub>2,4,3,1,2</sub> |  | 1.2<br><sub>0,3,1,5,0</sub> |  | 1.0<br><sub>1,1,1,1,0</sub> |  | 0.6 | 0.1 | 0.7 | 9.9 |
| Thomas Bryant (CLE) | 88% | 13.2<br><sub>12,17,15,12,11</sub> | 5.9<br><sub>12,8,11,0,2</sub> |  | 3.5<br><sub>3,2,6,4,1</sub> |  | 0.6<br><sub>2,0,0,1,0</sub> |  | 0.7<br><sub>4,2,2,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 10.0 |
| Tyrese Proctor (CLE) | 63% | 11.8<br><sub>-,-,-,2,12</sub> | 4.5<br><sub>-,-,-,0,5</sub> |  | 1.6<br><sub>-,-,-,0,1</sub> |  | 1.2<br><sub>-,-,-,1,0</sub> |  | 0.5<br><sub>-,-,-,0,1</sub> |  | 0.4 | 0.1 | 0.6 | 7.3 |
| Mario Hezonja (CLE) | 35% | 8.7<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 6.9 |
| Khalifa Diop (CLE) | 52% | 5.3<br><sub>-,-,-,1,-</sub> | 2.2<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,1,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.9 |
| Brandon Ingram (LAC) | 99% | 33.2<br><sub>24,36,29,-,35</sub> | 19.6<br><sub>6,11,19,-,18</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>3,3,1,-,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 4.3<br><sub>0,6,0,-,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>1,1,2,-,0</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.5 | 2.8 | 28.6 |
| Max Strus (LAC) | 99% | 31.1<br><sub>20,37,20,33,31</sub> | 11.4<br><sub>5,18,5,11,14</sub> |  | 5.3<br><sub>4,12,3,9,5</sub> |  | 3.8<br><sub>1,4,2,4,4</sub> |  | 2.2<br><sub>1,4,0,1,4</sub> |  | 0.9 | 0.2 | 1.5 | 20.5 |
| Aaron Gordon (LAC) | 99% | 30.2<br><sub>23,32,22,30,29</sub> | 14.7<br><sub>13,19,10,13,21</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>7,4,6,7,10</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>1,5,3,7,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.2<br><sub>0,2,0,1,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.7 | 0.4 | 1.7 | 23.9 |
| Keaton Wagler (LAC) | 100% | 28.1<br><sub>31,-,17,24,29</sub> | 14.5<br><sub>7,-,7,19,21</sub> |  | 4.0<br><sub>5,-,4,5,3</sub> |  | 3.2<br><sub>2,-,1,5,1</sub> |  | 1.8<br><sub>0,-,0,4,4</sub> |  | 0.8 | 0.2 | 2.0 | 21.6 |
| Kobe Sanders (LAC) | 97% | 27.6<br><sub>19,26,18,29,27</sub> | 9.9<br><sub>4,16,4,15,6</sub> |  | 2.9<br><sub>1,4,2,1,2</sub> |  | 2.3<br><sub>2,0,2,1,1</sub> |  | 1.6<br><sub>0,4,1,5,2</sub> |  | 1.1 | 0.2 | 1.4 | 15.2 |
| Brook Lopez (LAC) | 99% | 27.3<br><sub>20,22,22,35,23</sub> | 13.0<br><sub>12,18,14,21,3</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 5.1<br><sub>0,7,2,9,7</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>1,3,0,2,2</sub> |  | 1.9<br><sub>4,5,1,6,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 1.1 | 1.3 | 20.1 |
| Gradey Dick (LAC) | 88% | 20.3<br><sub>19,13,20,21,15</sub> | 8.4<br><sub>2,5,7,14,3</sub> |  | 3.6<br><sub>11,3,6,4,0</sub> |  | 1.4<br><sub>3,3,2,0,1</sub> |  | 0.9<br><sub>0,1,0,2,1</sub> |  | 0.7 | 0.1 | 0.9 | 13.4 |
| Cam Christie (LAC) | 63% | 19.3<br><sub>9,6,9,30,-</sub> | 6.5<br><sub>11,0,2,7,-</sub> |  | 2.5<br><sub>3,0,1,2,-</sub> |  | 1.8<br><sub>1,1,1,3,-</sub> |  | 0.7<br><sub>3,0,0,1,-</sub> |  | 0.8 | 0.2 | 0.9 | 10.7 |
| Jalen Pickett (LAC) | 71% | 17.9<br><sub>23,17,25,21,15</sub> | 6.0<br><sub>5,6,7,6,7</sub> |  | 2.2<br><sub>0,0,3,3,3</sub> |  | 3.5<br><sub>5,5,7,3,6</sub> |  | 0.8<br><sub>1,0,2,0,1</sub> |  | 0.5 | 0.1 | 0.9 | 11.7 |
| Yanic Konan Niederhauser (LAC) | 96% | 17.7<br><sub>20,15,14,13,17</sub> | 6.6<br><sub>10,8,7,9,6</sub> |  | 5.0<br><sub>6,5,5,2,7</sub> |  | 0.6<br><sub>0,0,2,0,0</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.4 | 0.8 | 1.2 | 12.2 |
| Isaiah Jackson (LAC) | 76% | 15.0<br><sub>-,-,-,-,-</sub> | 6.3<br><sub>-,-,-,-,-</sub> |  | 4.3<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.7 | 0.9 | 11.8 |
| Zeke Nnaji (LAC) | 38% | 11.3<br><sub>-,-,7,-,-</sub> | 4.1<br><sub>-,-,2,-,-</sub> |  | 2.3<br><sub>-,-,3,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.5 | 0.5 | 7.0 |

</details>


### ORL @ IND
Out: Tyrese Haliburton (IND), Quenton Jackson (IND), Ben Sheppard (IND), Paolo Banchero (ORL), Goga Bitadze (ORL), Jonathan Isaac (ORL), Noah Penda (ORL), Franz Wagner (ORL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Wendell Carter Jr. REB over 7.5 (8+) | ORL @ IND | draftkings | 1.91 | 1.90 | 1.60 | 62.5% | 49.2% | 52.6% | +0.4% | +19.4% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 108.6–111.7 | ORL 41% | 2.43 / 1.70 | IND -3.5 | 220.5 | IND -1.5 covers 56%; o218.5 53% |
| Expected (weighted by chance each plays) | 108.7–112.0 | ORL 40% | 2.49 / 1.67 | IND -3.5 | 220.5 | IND -1.5 covers 57%; o218.5 54% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| T.J. McConnell (IND) | Questionable | 55% | 15.3 | 7.4 | 2.1 | 4.6 | 0.1 | 0.9 | 0.2 | 1.2 | 14.2 | small |

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Desmond Bane | 99% | 34.3<br><sub>27,39,38,29,27</sub> | 20.6<br><sub>30,28,29,19,3</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>2,3,2,3,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>2,4,6,3,1</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>7,4,3,3,0</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.5 | 1.9 | 27.9 |
| Tristan da Silva | 99% | 34.0<br><sub>31,39,35,28,35</sub> | 14.5<br><sub>13,10,17,16,10</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>4,6,3,3,8</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 2.0<br><sub>2,3,0,2,1</sub> |  | 2.5<br><sub>3,2,3,2,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.3 | 1.3 | 21.0 |
| Anthony Black | 99% | 32.3<br><sub>28,34,37,36,30</sub> | 14.3<br><sub>11,19,18,20,5</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>5,3,7,7,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>4,3,6,5,6</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>1,3,1,1,0</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.6 | 0.8 | 2.3 | 23.6 |
| Wendell Carter Jr. | 99% | 32.2<br><sub>26,35,36,28,28</sub> | 11.5<br><sub>15,10,7,13,6</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 8.9<br><sub>7,3,12,8,6</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>2,2,4,6,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.9<br><sub>0,1,1,2,0</sub> |  | 0.8 | 0.9 | 1.4 | 22.6 |
| Jalen Suggs | 99% | 31.7<br><sub>25,35,33,31,32</sub> | 16.5<br><sub>22,15,8,9,10</sub> | 14.5 · –<br><sub>o 53% · u 47%</sub> | 5.0<br><sub>2,7,7,2,3</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 5.2<br><sub>11,9,3,3,3</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>2,3,1,1,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.6 | 0.5 | 2.8 | 26.8 |
| Nikola Vucevic | 97% | 24.6<br><sub>26,25,28,26,25</sub> | 9.0<br><sub>18,16,7,2,11</sub> | 9.5 · –<br><sub>o 45% · u 55%</sub> | 7.7<br><sub>7,8,12,7,7</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>3,1,4,4,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0<br><sub>2,3,1,0,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.6 | 0.6 | 0.9 | 19.2 |
| Kevin Porter Jr. | 96% | 20.8<br><sub>19,15,5,24,24</sub> | 12.1<br><sub>12,10,3,27,19</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>3,2,2,8,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>2,3,0,4,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.8<br><sub>1,0,1,4,0</sub> |  | 1.1 | 0.3 | 1.8 | 19.2 |
| Jamal Cain | 83% | 17.9<br><sub>6,1,11,16,24</sub> | 6.1<br><sub>5,0,5,4,9</sub> |  | 3.7<br><sub>5,1,5,1,5</sub> |  | 0.8<br><sub>0,0,1,0,1</sub> |  | 0.6<br><sub>1,0,1,0,0</sub> |  | 0.5 | 0.3 | 0.7 | 10.5 |
| Jevon Carter | 91% | 12.4<br><sub>17,4,17,11,4</sub> | 4.0<br><sub>0,0,0,0,2</sub> |  | 1.2<br><sub>4,0,1,1,0</sub> |  | 1.2<br><sub>1,2,0,1,0</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.1 | 0.4 | 6.4 |
| Jase Richardson | 64% | 11.1<br><sub>12,-,-,-,4</sub> | 4.0<br><sub>3,-,-,-,0</sub> |  | 1.2<br><sub>0,-,-,-,0</sub> |  | 1.2<br><sub>3,-,-,-,1</sub> |  | 0.3<br><sub>1,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.4 | 6.4 |
| Colin Castleton | 64% | 7.8<br><sub>17,12,-,5,4</sub> | 2.5<br><sub>2,6,-,0,4</sub> |  | 2.3<br><sub>3,6,-,0,0</sub> |  | 0.5<br><sub>1,1,-,0,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.2 | 0.4 | 5.3 |
| Alex Morales | 66% | 7.7<br><sub>6,1,-,5,4</sub> | 2.0<br><sub>5,0,-,3,0</sub> |  | 1.3<br><sub>0,0,-,1,0</sub> |  | 0.6<br><sub>1,0,-,0,0</sub> |  | 0.1<br><sub>0,0,-,1,0</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |

</details>

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 99% | 33.1<br><sub>37,27,31,26,33</sub> | 13.3<br><sub>12,4,10,2,10</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>2,5,4,2,0</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 9.0<br><sub>9,9,6,7,9</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 1.5<br><sub>2,0,1,0,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.2 | 2.5 | 25.1 |
| Pascal Siakam | 99% | 32.8<br><sub>36,25,34,-,33</sub> | 23.3<br><sub>22,20,20,-,26</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 5.3<br><sub>5,8,5,-,3</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 4.3<br><sub>2,1,8,-,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>2,1,2,-,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.5 | 1.9 | 32.9 |
| Aaron Nesmith | 98% | 32.4<br><sub>33,26,34,-,35</sub> | 15.6<br><sub>23,24,18,-,14</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>4,3,1,-,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 3.0<br><sub>5,2,3,-,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>4,3,4,-,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.4 | 1.6 | 22.7 |
| Kelly Oubre Jr. | 99% | 29.6<br><sub>29,26,30,29,33</sub> | 13.6<br><sub>11,6,18,14,19</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>3,7,8,2,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>0,0,0,0,3</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.6<br><sub>1,1,2,3,4</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.7 | 1.2 | 19.1 |
| Ivica Zubac | 98% | 27.6<br><sub>25,27,34,25,25</sub> | 12.6<br><sub>8,13,14,13,11</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 10.5<br><sub>9,8,14,11,11</sub> | 10.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>0,1,2,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.7 | 1.6 | 25.2 |
| Obi Toppin | 99% | 19.7<br><sub>20,23,17,23,21</sub> | 11.0<br><sub>12,25,6,13,18</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>5,5,2,4,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>3,0,1,2,4</sub> |  | 1.5<br><sub>2,5,1,3,4</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.6 | 0.3 | 1.0 | 16.7 |
| Jalen Slawson | 98% | 13.5<br><sub>16,8,7,21,12</sub> | 4.3<br><sub>6,0,3,11,6</sub> |  | 2.9<br><sub>2,1,3,5,4</sub> |  | 1.4<br><sub>2,0,0,3,0</sub> |  | 0.3<br><sub>2,0,1,2,0</sub> |  | 0.7 | 0.7 | 0.7 | 8.5 |
| Braden Smith | 80% | 13.0<br><sub>-,-,-,21,-</sub> | 3.6<br><sub>-,-,-,4,-</sub> |  | 1.4<br><sub>-,-,-,2,-</sub> |  | 2.8<br><sub>-,-,-,3,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.7 | 0.2 | 0.9 | 7.8 |
| Blake Wesley | 88% | 13.0<br><sub>19,27,14,19,14</sub> | 4.0<br><sub>3,2,5,2,12</sub> |  | 1.5<br><sub>3,5,0,1,3</sub> |  | 1.9<br><sub>6,6,0,1,2</sub> |  | 0.3<br><sub>1,0,1,0,2</sub> |  | 0.5 | 0.2 | 0.8 | 7.5 |
| Johnny Furphy | 98% | 11.1<br><sub>10,10,12,-,9</sub> | 3.5<br><sub>4,2,9,-,4</sub> |  | 2.5<br><sub>2,1,5,-,1</sub> |  | 0.8<br><sub>1,0,0,-,0</sub> |  | 0.2<br><sub>0,0,0,-,0</sub> |  | 0.4 | 0.2 | 0.5 | 6.7 |
| Jarace Walker | 52% | 11.1<br><sub>-,4,-,23,-</sub> | 4.7<br><sub>-,3,-,13,-</sub> |  | 2.4<br><sub>-,1,-,4,-</sub> |  | 1.2<br><sub>-,0,-,4,-</sub> |  | 0.5<br><sub>-,1,-,2,-</sub> |  | 0.4 | 0.2 | 0.7 | 8.3 |
| Kobe Brown | 58% | 10.2<br><sub>-,-,-,15,-</sub> | 3.6<br><sub>-,-,-,5,-</sub> |  | 1.9<br><sub>-,-,-,5,-</sub> |  | 0.9<br><sub>-,-,-,1,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.4 |
| Jay Huff | 72% | 9.9<br><sub>10,5,-,23,3</sub> | 4.8<br><sub>0,2,-,21,0</sub> |  | 1.9<br><sub>2,1,-,3,1</sub> |  | 0.7<br><sub>0,0,-,1,1</sub> |  | 0.5<br><sub>0,0,-,3,0</sub> |  | 0.2 | 0.7 | 0.5 | 7.3 |
| Larry Nance Jr. | 91% | 9.8<br><sub>5,11,12,6,8</sub> | 3.4<br><sub>7,4,5,2,0</sub> |  | 1.9<br><sub>1,0,3,1,1</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.3<br><sub>1,0,1,0,0</sub> |  | 0.4 | 0.2 | 0.4 | 5.9 |

</details>


### DEN @ MIN
Out: Joan Beringer (MIN), Jaylen Clark (MIN), Anthony Edwards (MIN), Bones Hyland (MIN), Jonathan Kuminga (MIN), Terrence Shannon Jr. (MIN), Trevon Brazile (DEN), Rui Hachimura (DEN), Spencer Jones (DEN), Derrick Jones Jr. (DEN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels AST over 3.5 (4+) | DEN @ MIN | draftkings | 2.10 | 2.09 | 1.75 | 57.1% | 44.7% | 47.9% | +0.6% | +19.9% | 0.1% |
| Trey Lyles REB over 5.5 (6+) | DEN @ MIN | draftkings | 2.06 | 2.05 | 1.70 | 58.7% | 45.4% | 48.8% | +0.5% | +20.9% | 0.1% |
| Kris Dunn 3PM under 0.5 | DEN @ MIN | draftkings | 2.51 | 2.50 | 2.09 | 48.0% | 37.2% | 40.0% | +0.4% | +20.4% | 0.1% |
| Jaden McDaniels RA over 9.5 (10+) | DEN @ MIN | draftkings | 2.05 | 2.04 | 1.71 | 58.6% | 45.6% | 48.9% | +0.3% | +20.2% | 0.1% |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 37.8<br><sub>26,30,37,37,37</sub> | 27.3<br><sub>15,39,27,38,19</sub> | 25.5 · –<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>3,7,3,4,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.7<br><sub>5,7,7,3,9</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>1,8,5,4,1</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.9 | 2.5 | 37.6 |
| Nikola Jokic | 99% | 36.9<br><sub>29,30,36,30,36</sub> | 25.3<br><sub>13,14,22,24,32</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 10.4<br><sub>8,6,14,7,7</sub> | 10.5<br><sub>o 47% · u 53%</sub> | 8.4<br><sub>12,10,14,12,2</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>1,2,0,1,4</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.5 | 1.0 | 3.6 | 44.2 |
| Christian Braun | 99% | 33.2<br><sub>19,18,30,20,35</sub> | 12.1<br><sub>4,9,13,9,16</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>4,2,3,4,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>1,2,0,2,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>0,1,1,1,4</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.5 | 1.1 | 18.9 |
| Cameron Johnson | 99% | 31.6<br><sub>20,20,32,28,25</sub> | 12.9<br><sub>12,11,15,6,0</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>3,5,5,3,1</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>1,4,2,2,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.8<br><sub>2,1,1,1,0</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.1 | 0.4 | 1.0 | 18.9 |
| Kris Dunn | 99% | 28.2<br><sub>20,20,26,26,30</sub> | 6.5<br><sub>4,11,0,4,7</sub> | 7.5 · –<br><sub>o 44% · u 56%</sub> | 4.1<br><sub>3,2,1,8,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 3.5<br><sub>7,5,3,4,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 0.7<br><sub>1,3,0,0,1</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 2.2 | 0.4 | 1.2 | 14.1 |
| Julian Strawther | 96% | 25.1<br><sub>17,21,25,25,26</sub> | 12.4<br><sub>13,15,19,18,9</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>3,6,3,3,1</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.9<br><sub>1,2,2,3,3</sub> |  | 1.6<br><sub>1,3,2,1,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.8 | 0.2 | 1.2 | 17.5 |
| Marvin Bagley III | 99% | 19.3<br><sub>19,14,12,15,18</sub> | 8.2<br><sub>13,2,6,6,8</sub> | 6.5 · –<br><sub>o 54% · u 46%</sub> | 5.3<br><sub>6,3,3,5,6</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 0.9<br><sub>1,1,1,0,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 0.8 | 14.4 |
| Bryce Hopkins | 67% | 16.6<br><sub>-,-,9,14,15</sub> | 4.8<br><sub>-,-,4,4,2</sub> |  | 3.9<br><sub>-,-,5,7,6</sub> |  | 0.5<br><sub>-,-,0,0,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.5 | 0.2 | 0.7 | 9.1 |
| Ryan Nembhard | 76% | 12.5<br><sub>9,5,-,4,3</sub> | 4.2<br><sub>2,1,-,7,0</sub> |  | 1.4<br><sub>0,1,-,0,0</sub> |  | 2.1<br><sub>4,0,-,1,2</sub> |  | 0.3<br><sub>0,0,-,1,0</sub> |  | 0.5 | 0.1 | 0.8 | 7.7 |
| Tyus Jones | 64% | 9.8<br><sub>5,3,-,3,3</sub> | 2.4<br><sub>0,1,-,0,0</sub> |  | 1.0<br><sub>2,0,-,0,0</sub> |  | 1.4<br><sub>1,0,-,0,0</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 4.8 |
| Cam Whitmore | 67% | 9.7<br><sub>-,-,-,3,3</sub> | 4.3<br><sub>-,-,-,2,0</sub> |  | 1.7<br><sub>-,-,-,1,0</sub> |  | 0.5<br><sub>-,-,-,1,0</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.2 | 0.5 | 6.4 |
| Alpha Diallo | 64% | 9.5<br><sub>9,5,-,3,3</sub> | 3.2<br><sub>3,3,-,0,3</sub> |  | 1.4<br><sub>2,1,-,0,0</sub> |  | 0.5<br><sub>0,1,-,0,0</sub> |  | 0.2<br><sub>1,1,-,0,1</sub> |  | 0.3 | 0.3 | 0.4 | 5.0 |
| DaRon Holmes II | 64% | 8.8<br><sub>-,4,-,3,3</sub> | 2.8<br><sub>-,2,-,0,2</sub> |  | 1.7<br><sub>-,2,-,1,1</sub> |  | 0.4<br><sub>-,0,-,0,0</sub> |  | 0.3<br><sub>-,0,-,0,0</sub> |  | 0.2 | 0.2 | 0.4 | 4.9 |

</details>

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels | 96% | 36.9<br><sub>32,36,36,33,34</sub> | 20.4<br><sub>13,9,22,22,25</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 6.5<br><sub>4,6,5,5,4</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 4.1<br><sub>0,2,3,4,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>1,0,2,2,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.8 | 2.3 | 31.0 |
| Ayo Dosunmu | 99% | 36.6<br><sub>24,36,35,34,33</sub> | 19.6<br><sub>7,14,18,8,16</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>2,2,7,2,9</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>1,6,4,6,4</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 2.2<br><sub>1,0,3,1,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.2 | 0.6 | 2.5 | 28.9 |
| Rudy Gobert | 97% | 35.1<br><sub>36,40,33,36,36</sub> | 12.9<br><sub>13,23,10,17,17</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 12.9<br><sub>14,18,13,14,20</sub> | 11.5<br><sub>o 56% · u 44%</sub> | 2.9<br><sub>6,3,5,0,6</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.1 | 1.6 | 28.7 |
| LaMelo Ball | 99% | 34.1<br><sub>35,31,35,32,27</sub> | 22.4<br><sub>39,11,21,15,14</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>4,5,6,5,3</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 7.6<br><sub>7,8,4,6,7</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>6,1,3,2,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.3 | 0.2 | 3.7 | 35.0 |
| Trey Lyles | 99% | 27.8<br><sub>22,20,27,23,24</sub> | 10.4<br><sub>7,8,9,5,8</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 6.4<br><sub>5,3,6,11,4</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>1,0,3,2,4</sub> |  | 1.6<br><sub>1,2,1,1,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.7 | 0.4 | 0.9 | 18.6 |
| Donte DiVincenzo | 97% | 25.8<br><sub>-,-,24,-,21</sub> | 12.1<br><sub>-,-,13,-,8</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>-,-,0,-,5</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 3.2<br><sub>-,-,3,-,3</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 2.3<br><sub>-,-,4,-,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.3 | 1.4 | 18.5 |
| Zyon Pullin | 96% | 20.0<br><sub>19,5,24,18,17</sub> | 7.5<br><sub>7,0,9,4,5</sub> |  | 2.4<br><sub>1,2,1,2,2</sub> |  | 3.2<br><sub>4,3,1,4,4</sub> |  | 0.3<br><sub>0,0,1,0,1</sub> |  | 0.7 | 0.1 | 1.1 | 13.2 |
| Cody Williams | 52% | 17.4<br><sub>-,-,-,16,24</sub> | 4.9<br><sub>-,-,-,11,7</sub> | 6.5 · –<br><sub>o 43% · u 57%</sub> | 2.5<br><sub>-,-,-,3,5</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.5<br><sub>-,-,-,0,1</sub> |  | 0.4<br><sub>-,-,-,3,0</sub> | 0.5<br><sub>o 54% · u 46%</sub> | 0.5 | 0.4 | 0.8 | 7.9 |
| Johni Broome | 88% | 12.8<br><sub>2,-,10,12,12</sub> | 4.2<br><sub>0,-,2,4,10</sub> |  | 3.5<br><sub>1,-,4,1,3</sub> |  | 0.6<br><sub>0,-,2,0,1</sub> |  | 0.2<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.5 | 0.6 | 8.4 |
| Isaiah Evans | 52% | 12.8<br><sub>-,-,-,18,12</sub> | 4.3<br><sub>-,-,-,7,3</sub> |  | 1.9<br><sub>-,-,-,5,1</sub> |  | 1.1<br><sub>-,-,-,2,2</sub> |  | 0.5<br><sub>-,-,-,1,1</sub> |  | 0.3 | 0.4 | 0.5 | 7.3 |
| Rocco Zikarsky | 43% | 7.5<br><sub>-,3,-,-,-</sub> | 2.3<br><sub>-,0,-,-,-</sub> |  | 2.5<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.6 | 0.3 | 5.2 |

</details>


### BKN @ SAC
Out: Leaky Black (SAC), Jonathan Mogbo (SAC), Ben Simmons (SAC), Gabe Vincent (SAC), Chaney Johnson (BKN), Drake Powell (BKN), Ben Saraf (BKN), Nolan Traore (BKN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Mikel Brown Jr. 3PM under 2.5 | BKN @ SAC | draftkings | 2.14 | 2.13 | 1.77 | 56.6% | 43.7% | 47.0% | +0.6% | +21.2% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 114.3–108.0 | BKN 67% | 1.49 / 3.06 | SAC +6.5 | 222.5 | SAC +4.5 covers 45%; o224.5 45% |
| Expected (weighted by chance each plays) | 113.9–108.9 | BKN 64% | 1.57 / 2.75 | SAC +4.5 | 222.5 | SAC +4.5 covers 49%; o224.5 46% |
| if Keegan Murray plays | 113.8–108.8 | BKN 64% | 1.56 / 2.78 | SAC +5.5 | 222.5 | SAC +4.5 covers 48%; o224.5 46% |
| if De'Andre Hunter plays | 113.8–108.9 | BKN 64% | 1.57 / 2.75 | SAC +4.5 | 222.5 | SAC +4.5 covers 49%; o224.5 46% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keegan Murray (SAC) | Questionable | 55% | 30.0 | 11.1 | 4.7 | 1.5 | 1.3 | 0.9 | 0.8 | 1.0 | 17.3 | full tables below |
| De'Andre Hunter (SAC) | Questionable | 55% | 34.4 | 14.1 | 4.7 | 2.2 | 1.9 | 0.9 | 0.2 | 1.7 | 20.9 | full tables below |

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 33.5<br><sub>22,39,39,30,35</sub> | 22.4<br><sub>10,19,33,23,26</sub> | 23.5 · –<br><sub>o 46% · u 54%</sub> | 6.7<br><sub>5,14,9,7,6</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 4.4<br><sub>1,5,3,2,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>1,0,3,3,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.2 | 3.1 | 33.6 |
| Trey Murphy III | 99% | 31.8<br><sub>-,35,35,26,29</sub> | 16.5<br><sub>-,13,27,9,10</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>-,7,5,3,6</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>-,1,3,0,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>-,3,4,0,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.3 | 0.5 | 1.4 | 23.4 |
| Mikel Brown Jr. | 99% | 28.7<br><sub>-,36,31,28,28</sub> | 15.6<br><sub>-,12,23,10,13</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>-,1,6,2,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>-,5,4,5,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.4<br><sub>-,2,5,1,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.2 | 2.2 | 22.4 |
| Day'Ron Sharpe | 99% | 26.6<br><sub>-,24,29,28,29</sub> | 10.2<br><sub>-,7,6,11,5</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 8.7<br><sub>-,7,8,8,9</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>-,2,5,6,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 0.3<br><sub>-,0,0,1,1</sub> |  | 1.2 | 1.1 | 1.4 | 22.5 |
| Danny Wolf | 99% | 24.2<br><sub>25,22,29,24,27</sub> | 8.9<br><sub>8,7,0,8,14</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>10,4,4,7,2</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>3,0,2,4,3</sub> |  | 1.4<br><sub>2,1,0,2,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.6 | 1.1 | 16.4 |
| Egor Demin | 99% | 17.9<br><sub>30,21,17,19,13</sub> | 8.9<br><sub>19,11,9,9,6</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>2,2,0,2,2</sub> |  | 2.3<br><sub>2,0,2,4,2</sub> |  | 1.4<br><sub>3,3,1,3,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.3 | 1.3 | 13.1 |
| Noah Clowney | 99% | 15.1<br><sub>24,4,9,22,8</sub> | 5.8<br><sub>7,0,0,10,2</sub> |  | 2.5<br><sub>4,3,0,6,2</sub> |  | 0.9<br><sub>4,0,0,0,2</sub> |  | 0.8<br><sub>1,0,0,2,0</sub> |  | 0.4 | 0.4 | 0.6 | 9.2 |
| Tyler Bilodeau | 72% | 15.1<br><sub>32,17,23,16,15</sub> | 5.1<br><sub>19,6,9,8,6</sub> |  | 2.9<br><sub>6,3,5,2,4</sub> |  | 0.8<br><sub>4,0,1,0,0</sub> |  | 0.7<br><sub>4,2,2,2,2</sub> |  | 0.5 | 0.3 | 0.6 | 8.8 |
| Jordan Poole | 98% | 14.5<br><sub>18,9,4,5,19</sub> | 8.2<br><sub>17,5,2,0,17</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>3,1,0,0,1</sub> |  | 1.7<br><sub>2,2,0,0,3</sub> |  | 1.1<br><sub>2,1,0,0,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.5 | 0.2 | 1.0 | 11.3 |
| Grant Nelson | 98% | 12.2<br><sub>24,13,15,12,9</sub> | 3.0<br><sub>4,3,1,2,4</sub> |  | 2.5<br><sub>2,2,6,1,1</sub> |  | 2.0<br><sub>7,2,2,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.6 | 0.5 | 7.4 |
| Moritz Wagner | 99% | 11.6<br><sub>17,11,4,8,11</sub> | 6.1<br><sub>9,4,0,3,6</sub> |  | 2.8<br><sub>5,2,1,1,4</sub> |  | 1.1<br><sub>3,2,2,0,1</sub> |  | 0.5<br><sub>2,0,0,1,1</sub> |  | 0.4 | 0.2 | 0.7 | 10.0 |
| Keon Ellis | 72% | 11.5<br><sub>22,-,-,14,3</sub> | 3.3<br><sub>13,-,-,6,0</sub> |  | 1.2<br><sub>2,-,-,3,0</sub> |  | 0.8<br><sub>0,-,-,1,0</sub> |  | 0.3<br><sub>1,-,-,1,0</sub> |  | 0.6 | 0.3 | 0.3 | 5.3 |
| Joshua Jefferson | 88% | 9.7<br><sub>26,8,5,5,15</sub> | 3.1<br><sub>6,3,3,0,9</sub> |  | 1.9<br><sub>9,1,1,2,1</sub> |  | 0.7<br><sub>1,1,0,1,2</sub> |  | 0.3<br><sub>1,1,1,0,3</sub> |  | 0.3 | 0.1 | 0.4 | 5.7 |
| Josh Minott | 38% | 7.1<br><sub>-,-,-,5,-</sub> | 3.8<br><sub>-,-,-,7,-</sub> |  | 1.2<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,2,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.4 |

</details>

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 37.7<br><sub>33,29,42,36,30</sub> | 25.1<br><sub>25,17,28,37,14</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>3,1,3,0,6</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 7.9<br><sub>13,6,11,5,5</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>2,2,6,4,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.4 | 3.5 | 36.5 |
| Zach LaVine | 97% | 33.6<br><sub>34,18,33,36,20</sub> | 19.4<br><sub>19,7,25,19,7</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>4,1,2,5,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.9<br><sub>3,2,3,4,0</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>3,1,3,1,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.3 | 2.1 | 25.9 |
| Precious Achiuwa | 99% | 33.1<br><sub>34,24,42,33,21</sub> | 13.6<br><sub>8,7,18,8,5</sub> |  | 7.5<br><sub>5,2,7,5,5</sub> |  | 1.8<br><sub>1,3,1,1,0</sub> |  | 0.4<br><sub>0,1,0,0,0</sub> |  | 1.4 | 1.0 | 1.6 | 22.9 |
| Domantas Sabonis | 99% | 32.6<br><sub>36,22,36,29,20</sub> | 16.4<br><sub>20,9,14,25,5</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 12.6<br><sub>15,9,7,12,11</sub> | 11.5<br><sub>o 53% · u 47%</sub> | 4.6<br><sub>3,2,2,7,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 0.3<br><sub>0,0,0,2,0</sub> |  | 0.9 | 0.3 | 2.9 | 33.6 |
| Malik Monk | 91% | 23.5<br><sub>10,19,18,13,28</sub> | 11.7<br><sub>6,12,9,7,14</sub> |  | 2.3<br><sub>0,1,0,2,6</sub> |  | 4.0<br><sub>0,4,3,1,8</sub> |  | 1.6<br><sub>2,1,1,1,2</sub> |  | 0.8 | 0.4 | 1.5 | 18.1 |
| Maxime Raynaud | 98% | 23.4<br><sub>12,21,12,18,22</sub> | 10.7<br><sub>4,9,4,6,12</sub> |  | 6.2<br><sub>4,7,1,5,4</sub> |  | 1.9<br><sub>1,4,2,3,3</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.5 | 1.3 | 18.9 |
| Emanuel Sharp | 99% | 21.8<br><sub>13,26,14,13,22</sub> | 6.0<br><sub>2,3,5,0,0</sub> |  | 1.9<br><sub>2,2,1,0,0</sub> |  | 1.1<br><sub>2,1,0,0,0</sub> |  | 0.8<br><sub>0,0,0,0,0</sub> |  | 1.2 | 0.3 | 0.7 | 9.0 |
| Alex Karaban | 52% | 17.8<br><sub>-,-,-,-,16</sub> | 5.3<br><sub>-,-,-,-,8</sub> |  | 2.8<br><sub>-,-,-,-,4</sub> |  | 0.9<br><sub>-,-,-,-,1</sub> |  | 0.6<br><sub>-,-,-,-,2</sub> |  | 0.6 | 0.2 | 0.7 | 8.9 |
| Daeqwon Plowden | 86% | 16.3<br><sub>2,10,13,14,8</sub> | 5.5<br><sub>0,1,3,3,8</sub> |  | 2.0<br><sub>0,2,2,5,4</sub> |  | 0.8<br><sub>0,1,1,1,1</sub> |  | 0.8<br><sub>0,0,1,1,1</sub> |  | 0.6 | 0.2 | 0.5 | 8.3 |
| Dylan Cardwell | 72% | 16.1<br><sub>5,15,-,1,15</sub> | 4.9<br><sub>0,10,-,0,8</sub> |  | 5.7<br><sub>4,9,-,0,9</sub> |  | 0.9<br><sub>0,0,-,0,1</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.5 | 1.1 | 0.7 | 11.5 |

</details>

<details><summary>if De'Andre Hunter plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle (BKN) | 99% | 33.5<br><sub>22,39,39,30,35</sub> | 22.2<br><sub>10,19,33,23,26</sub> | 23.5 · –<br><sub>o 46% · u 54%</sub> | 6.7<br><sub>5,14,9,7,6</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 4.4<br><sub>1,5,3,2,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>1,0,3,3,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.2 | 3.0 | 33.4 |
| Trey Murphy III (BKN) | 99% | 31.8<br><sub>-,35,35,26,29</sub> | 16.5<br><sub>-,13,27,9,10</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>-,7,5,3,6</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>-,1,3,0,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>-,3,4,0,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.3 | 0.5 | 1.4 | 23.4 |
| Mikel Brown Jr. (BKN) | 99% | 28.6<br><sub>-,36,31,28,28</sub> | 15.5<br><sub>-,12,23,10,13</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>-,1,6,2,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>-,5,4,5,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.4<br><sub>-,2,5,1,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.2 | 2.2 | 22.3 |
| Day'Ron Sharpe (BKN) | 99% | 26.6<br><sub>-,24,29,28,29</sub> | 10.1<br><sub>-,7,6,11,5</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 8.7<br><sub>-,7,8,8,9</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>-,2,5,6,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 0.3<br><sub>-,0,0,1,1</sub> |  | 1.2 | 1.1 | 1.4 | 22.5 |
| Danny Wolf (BKN) | 99% | 24.2<br><sub>25,22,29,24,27</sub> | 8.9<br><sub>8,7,0,8,14</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>10,4,4,7,2</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>3,0,2,4,3</sub> |  | 1.3<br><sub>2,1,0,2,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.6 | 1.2 | 16.4 |
| Egor Demin (BKN) | 99% | 17.9<br><sub>30,21,17,19,13</sub> | 8.8<br><sub>19,11,9,9,6</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>2,2,0,2,2</sub> |  | 2.3<br><sub>2,0,2,4,2</sub> |  | 1.4<br><sub>3,3,1,3,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.3 | 1.3 | 13.1 |
| Tyler Bilodeau (BKN) | 72% | 15.1<br><sub>32,17,23,16,15</sub> | 5.1<br><sub>19,6,9,8,6</sub> |  | 2.9<br><sub>6,3,5,2,4</sub> |  | 0.8<br><sub>4,0,1,0,0</sub> |  | 0.7<br><sub>4,2,2,2,2</sub> |  | 0.5 | 0.3 | 0.6 | 8.8 |
| Noah Clowney (BKN) | 99% | 15.1<br><sub>24,4,9,22,8</sub> | 5.8<br><sub>7,0,0,10,2</sub> |  | 2.5<br><sub>4,3,0,6,2</sub> |  | 0.9<br><sub>4,0,0,0,2</sub> |  | 0.8<br><sub>1,0,0,2,0</sub> |  | 0.4 | 0.4 | 0.6 | 9.2 |
| Jordan Poole (BKN) | 98% | 14.5<br><sub>18,9,4,5,19</sub> | 8.2<br><sub>17,5,2,0,17</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>3,1,0,0,1</sub> |  | 1.8<br><sub>2,2,0,0,3</sub> |  | 1.1<br><sub>2,1,0,0,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.5 | 0.2 | 1.0 | 11.3 |
| Grant Nelson (BKN) | 98% | 12.2<br><sub>24,13,15,12,9</sub> | 3.0<br><sub>4,3,1,2,4</sub> |  | 2.5<br><sub>2,2,6,1,1</sub> |  | 2.0<br><sub>7,2,2,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.6 | 0.5 | 7.4 |
| Moritz Wagner (BKN) | 99% | 11.6<br><sub>17,11,4,8,11</sub> | 6.1<br><sub>9,4,0,3,6</sub> |  | 2.7<br><sub>5,2,1,1,4</sub> |  | 1.1<br><sub>3,2,2,0,1</sub> |  | 0.5<br><sub>2,0,0,1,1</sub> |  | 0.4 | 0.2 | 0.7 | 10.0 |
| Keon Ellis (BKN) | 72% | 11.5<br><sub>22,-,-,14,3</sub> | 3.3<br><sub>13,-,-,6,0</sub> |  | 1.2<br><sub>2,-,-,3,0</sub> |  | 0.8<br><sub>0,-,-,1,0</sub> |  | 0.3<br><sub>1,-,-,1,0</sub> |  | 0.6 | 0.3 | 0.3 | 5.2 |
| Joshua Jefferson (BKN) | 88% | 9.7<br><sub>26,8,5,5,15</sub> | 3.1<br><sub>6,3,3,0,9</sub> |  | 2.0<br><sub>9,1,1,2,1</sub> |  | 0.7<br><sub>1,1,0,1,2</sub> |  | 0.3<br><sub>1,1,1,0,3</sub> |  | 0.3 | 0.1 | 0.4 | 5.8 |
| Josh Minott (BKN) | 38% | 7.1<br><sub>-,-,-,5,-</sub> | 3.8<br><sub>-,-,-,7,-</sub> |  | 1.2<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,2,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.4 |
| Darius Acuff Jr. (SAC) | 99% | 36.9<br><sub>33,29,42,36,30</sub> | 23.7<br><sub>25,17,28,37,14</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>3,1,3,0,6</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 7.8<br><sub>13,6,11,5,5</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>2,2,6,4,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.4 | 3.2 | 35.0 |
| De'Andre Hunter (SAC) | 100% | 34.4<br><sub>38,27,25,36,30</sub> | 14.1<br><sub>18,18,5,9,4</sub> | 12.5 · – | 4.7<br><sub>4,5,3,7,2</sub> | 4.5 | 2.2<br><sub>3,1,1,4,0</sub> |  | 1.9<br><sub>3,2,1,1,1</sub> | 1.5 | 0.9 | 0.2 | 1.7 | 20.9 |
| Zach LaVine (SAC) | 97% | 32.6<br><sub>34,18,33,36,20</sub> | 18.2<br><sub>19,7,25,19,7</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>4,1,2,5,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.9<br><sub>3,2,3,4,0</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>3,1,3,1,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.3 | 1.9 | 24.6 |
| Domantas Sabonis (SAC) | 99% | 31.5<br><sub>36,22,36,29,20</sub> | 15.0<br><sub>20,9,14,25,5</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 12.0<br><sub>15,9,7,12,11</sub> | 11.5<br><sub>o 53% · u 47%</sub> | 4.5<br><sub>3,2,2,7,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 0.3<br><sub>0,0,0,2,0</sub> |  | 0.8 | 0.3 | 2.7 | 31.6 |
| Precious Achiuwa (SAC) | 99% | 30.0<br><sub>34,24,42,33,21</sub> | 11.9<br><sub>8,7,18,8,5</sub> |  | 6.9<br><sub>5,2,7,5,5</sub> |  | 1.6<br><sub>1,3,1,1,0</sub> |  | 0.3<br><sub>0,1,0,0,0</sub> |  | 1.2 | 0.9 | 1.5 | 20.4 |
| Maxime Raynaud (SAC) | 98% | 20.9<br><sub>12,21,12,18,22</sub> | 9.4<br><sub>4,9,4,6,12</sub> |  | 5.6<br><sub>4,7,1,5,4</sub> |  | 1.6<br><sub>1,4,2,3,3</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 1.2 | 16.7 |
| Malik Monk (SAC) | 91% | 20.4<br><sub>10,19,18,13,28</sub> | 10.0<br><sub>6,12,9,7,14</sub> |  | 2.0<br><sub>0,1,0,2,6</sub> |  | 3.7<br><sub>0,4,3,1,8</sub> |  | 1.4<br><sub>2,1,1,1,2</sub> |  | 0.7 | 0.3 | 1.4 | 15.7 |
| Emanuel Sharp (SAC) | 99% | 18.1<br><sub>13,26,14,13,22</sub> | 4.9<br><sub>2,3,5,0,0</sub> |  | 1.6<br><sub>2,2,1,0,0</sub> |  | 1.0<br><sub>2,1,0,0,0</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.3 | 0.6 | 7.5 |
| Daeqwon Plowden (SAC) | 86% | 12.9<br><sub>2,10,13,14,8</sub> | 4.3<br><sub>0,1,3,3,8</sub> |  | 1.6<br><sub>0,2,2,5,4</sub> |  | 0.7<br><sub>0,1,1,1,1</sub> |  | 0.6<br><sub>0,0,1,1,1</sub> |  | 0.5 | 0.1 | 0.4 | 6.6 |
| Dylan Cardwell (SAC) | 72% | 12.7<br><sub>5,15,-,1,15</sub> | 3.7<br><sub>0,10,-,0,8</sub> |  | 4.6<br><sub>4,9,-,0,9</sub> |  | 0.7<br><sub>0,0,-,0,1</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.8 | 0.5 | 9.0 |
| Alex Karaban (SAC) | 52% | 12.7<br><sub>-,-,-,-,16</sub> | 3.5<br><sub>-,-,-,-,8</sub> |  | 1.9<br><sub>-,-,-,-,4</sub> |  | 0.7<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,2</sub> |  | 0.4 | 0.2 | 0.5 | 6.2 |

</details>

<details><summary>if Keegan Murray plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle (BKN) | 99% | 33.6<br><sub>22,39,39,30,35</sub> | 22.3<br><sub>10,19,33,23,26</sub> | 23.5 · –<br><sub>o 46% · u 54%</sub> | 6.8<br><sub>5,14,9,7,6</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 4.4<br><sub>1,5,3,2,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>1,0,3,3,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.2 | 3.0 | 33.5 |
| Trey Murphy III (BKN) | 99% | 31.8<br><sub>-,35,35,26,29</sub> | 16.5<br><sub>-,13,27,9,10</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>-,7,5,3,6</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>-,1,3,0,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>-,3,4,0,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.3 | 0.5 | 1.4 | 23.4 |
| Mikel Brown Jr. (BKN) | 99% | 28.6<br><sub>-,36,31,28,28</sub> | 15.6<br><sub>-,12,23,10,13</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>-,1,6,2,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>-,5,4,5,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.4<br><sub>-,2,5,1,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.2 | 2.2 | 22.3 |
| Day'Ron Sharpe (BKN) | 99% | 26.6<br><sub>-,24,29,28,29</sub> | 10.1<br><sub>-,7,6,11,5</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 8.6<br><sub>-,7,8,8,9</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>-,2,5,6,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 0.3<br><sub>-,0,0,1,1</sub> |  | 1.2 | 1.1 | 1.4 | 22.5 |
| Danny Wolf (BKN) | 99% | 24.2<br><sub>25,22,29,24,27</sub> | 8.8<br><sub>8,7,0,8,14</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>10,4,4,7,2</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>3,0,2,4,3</sub> |  | 1.3<br><sub>2,1,0,2,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.6 | 1.2 | 16.4 |
| Egor Demin (BKN) | 99% | 17.9<br><sub>30,21,17,19,13</sub> | 8.8<br><sub>19,11,9,9,6</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>2,2,0,2,2</sub> |  | 2.3<br><sub>2,0,2,4,2</sub> |  | 1.4<br><sub>3,3,1,3,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.3 | 1.3 | 13.0 |
| Tyler Bilodeau (BKN) | 72% | 15.1<br><sub>32,17,23,16,15</sub> | 5.1<br><sub>19,6,9,8,6</sub> |  | 2.9<br><sub>6,3,5,2,4</sub> |  | 0.8<br><sub>4,0,1,0,0</sub> |  | 0.7<br><sub>4,2,2,2,2</sub> |  | 0.5 | 0.3 | 0.6 | 8.8 |
| Noah Clowney (BKN) | 99% | 15.1<br><sub>24,4,9,22,8</sub> | 5.8<br><sub>7,0,0,10,2</sub> |  | 2.5<br><sub>4,3,0,6,2</sub> |  | 0.9<br><sub>4,0,0,0,2</sub> |  | 0.8<br><sub>1,0,0,2,0</sub> |  | 0.4 | 0.4 | 0.6 | 9.2 |
| Jordan Poole (BKN) | 98% | 14.4<br><sub>18,9,4,5,19</sub> | 8.1<br><sub>17,5,2,0,17</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>3,1,0,0,1</sub> |  | 1.7<br><sub>2,2,0,0,3</sub> |  | 1.1<br><sub>2,1,0,0,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.5 | 0.2 | 1.0 | 11.2 |
| Grant Nelson (BKN) | 98% | 12.2<br><sub>24,13,15,12,9</sub> | 2.9<br><sub>4,3,1,2,4</sub> |  | 2.4<br><sub>2,2,6,1,1</sub> |  | 2.0<br><sub>7,2,2,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.6 | 0.5 | 7.4 |
| Moritz Wagner (BKN) | 99% | 11.6<br><sub>17,11,4,8,11</sub> | 6.1<br><sub>9,4,0,3,6</sub> |  | 2.8<br><sub>5,2,1,1,4</sub> |  | 1.1<br><sub>3,2,2,0,1</sub> |  | 0.5<br><sub>2,0,0,1,1</sub> |  | 0.4 | 0.2 | 0.7 | 10.0 |
| Keon Ellis (BKN) | 72% | 11.5<br><sub>22,-,-,14,3</sub> | 3.3<br><sub>13,-,-,6,0</sub> |  | 1.2<br><sub>2,-,-,3,0</sub> |  | 0.8<br><sub>0,-,-,1,0</sub> |  | 0.3<br><sub>1,-,-,1,0</sub> |  | 0.6 | 0.3 | 0.3 | 5.2 |
| Joshua Jefferson (BKN) | 88% | 9.7<br><sub>26,8,5,5,15</sub> | 3.1<br><sub>6,3,3,0,9</sub> |  | 1.9<br><sub>9,1,1,2,1</sub> |  | 0.7<br><sub>1,1,0,1,2</sub> |  | 0.3<br><sub>1,1,1,0,3</sub> |  | 0.3 | 0.1 | 0.4 | 5.8 |
| Josh Minott (BKN) | 38% | 7.0<br><sub>-,-,-,5,-</sub> | 3.7<br><sub>-,-,-,7,-</sub> |  | 1.2<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,2,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.3 |
| Darius Acuff Jr. (SAC) | 99% | 37.4<br><sub>33,29,42,36,30</sub> | 24.1<br><sub>25,17,28,37,14</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>3,1,3,0,6</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 7.9<br><sub>13,6,11,5,5</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>2,2,6,4,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.4 | 3.3 | 35.5 |
| Zach LaVine (SAC) | 97% | 33.1<br><sub>34,18,33,36,20</sub> | 18.6<br><sub>19,7,25,19,7</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>4,1,2,5,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.0<br><sub>3,2,3,4,0</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>3,1,3,1,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.3 | 1.8 | 25.1 |
| Domantas Sabonis (SAC) | 99% | 32.1<br><sub>36,22,36,29,20</sub> | 15.3<br><sub>20,9,14,25,5</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 12.3<br><sub>15,9,7,12,11</sub> | 11.5<br><sub>o 53% · u 47%</sub> | 4.5<br><sub>3,2,2,7,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 0.3<br><sub>0,0,0,2,0</sub> |  | 0.9 | 0.3 | 2.6 | 32.2 |
| Precious Achiuwa (SAC) | 99% | 30.8<br><sub>34,24,42,33,21</sub> | 12.2<br><sub>8,7,18,8,5</sub> |  | 7.1<br><sub>5,2,7,5,5</sub> |  | 1.6<br><sub>1,3,1,1,0</sub> |  | 0.3<br><sub>0,1,0,0,0</sub> |  | 1.3 | 0.9 | 1.5 | 20.9 |
| Keegan Murray (SAC) | 100% | 30.0<br><sub>-,-,-,-,-</sub> | 11.1<br><sub>-,-,-,-,-</sub> |  | 4.7<br><sub>-,-,-,-,-</sub> | 3.5 | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.9 | 0.8 | 1.0 | 17.3 |
| Maxime Raynaud (SAC) | 98% | 21.3<br><sub>12,21,12,18,22</sub> | 9.6<br><sub>4,9,4,6,12</sub> |  | 5.7<br><sub>4,7,1,5,4</sub> |  | 1.7<br><sub>1,4,2,3,3</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 1.2 | 17.0 |
| Malik Monk (SAC) | 91% | 20.8<br><sub>10,19,18,13,28</sub> | 10.2<br><sub>6,12,9,7,14</sub> |  | 2.0<br><sub>0,1,0,2,6</sub> |  | 3.6<br><sub>0,4,3,1,8</sub> |  | 1.4<br><sub>2,1,1,1,2</sub> |  | 0.7 | 0.3 | 1.5 | 15.8 |
| Emanuel Sharp (SAC) | 99% | 18.5<br><sub>13,26,14,13,22</sub> | 5.0<br><sub>2,3,5,0,0</sub> |  | 1.6<br><sub>2,2,1,0,0</sub> |  | 0.9<br><sub>2,1,0,0,0</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 1.1 | 0.3 | 0.7 | 7.6 |
| Dylan Cardwell (SAC) | 72% | 13.5<br><sub>5,15,-,1,15</sub> | 4.0<br><sub>0,10,-,0,8</sub> |  | 4.8<br><sub>4,9,-,0,9</sub> |  | 0.7<br><sub>0,0,-,0,1</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.5 | 0.9 | 0.6 | 9.5 |
| Alex Karaban (SAC) | 52% | 13.4<br><sub>-,-,-,-,16</sub> | 3.7<br><sub>-,-,-,-,8</sub> |  | 2.1<br><sub>-,-,-,-,4</sub> |  | 0.7<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,2</sub> |  | 0.4 | 0.2 | 0.6 | 6.5 |
| Daeqwon Plowden (SAC) | 86% | 12.9<br><sub>2,10,13,14,8</sub> | 4.3<br><sub>0,1,3,3,8</sub> |  | 1.6<br><sub>0,2,2,5,4</sub> |  | 0.7<br><sub>0,1,1,1,1</sub> |  | 0.6<br><sub>0,0,1,1,1</sub> |  | 0.4 | 0.1 | 0.4 | 6.6 |

</details>


### LAL @ NOP
| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 120.3–108.9 | LAL 79% | 1.27 / 4.77 | NOP +11.5 | 228.5 | NOP +12.5 covers 53%; o226.5 55% |
| Expected (weighted by chance each plays) | 119.4–109.9 | LAL 75% | 1.33 / 4.05 | NOP +9.5 | 229.5 | NOP +12.5 covers 58%; o226.5 56% |
| if Michael Porter Jr. plays | 119.5–109.3 | LAL 76% | 1.31 / 4.24 | NOP +10.5 | 228.5 | NOP +12.5 covers 57%; o226.5 55% |
| if Saddiq Bey plays | 119.8–109.3 | LAL 77% | 1.30 / 4.37 | NOP +10.5 | 228.5 | NOP +12.5 covers 56%; o226.5 55% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Michael Porter Jr. (NOP) | Day-To-Day | 70% | 30.4 | 16.9 | 6.1 | 2.0 | 2.3 | 0.8 | 0.3 | 1.7 | 24.9 | full tables below |
| Saddiq Bey (NOP) | Day-To-Day | 70% | 25.3 | 13.1 | 4.0 | 1.9 | 1.7 | 0.9 | 0.2 | 0.9 | 19.0 | full tables below |

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves | 99% | 34.3<br><sub>37,27,34,36,35</sub> | 23.8<br><sub>16,18,25,40,19</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>2,3,7,3,2</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 5.7<br><sub>6,4,6,9,7</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>0,1,1,4,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.4 | 3.0 | 33.6 |
| Luka Doncic | 99% | 34.1<br><sub>36,24,-,-,35</sub> | 34.4<br><sub>39,24,-,-,40</sub> | 33.5 · –<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>6,2,-,-,3</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 8.0<br><sub>7,8,-,-,10</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 4.2<br><sub>5,4,-,-,6</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.7 | 0.5 | 4.1 | 48.6 |
| Walker Kessler | 99% | 29.6<br><sub>34,25,28,34,33</sub> | 10.7<br><sub>17,5,7,5,13</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 11.7<br><sub>20,4,15,11,14</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>3,0,1,3,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 3.0 | 1.4 | 24.2 |
| Quentin Grimes | 99% | 27.6<br><sub>20,22,32,36,30</sub> | 11.8<br><sub>3,4,18,23,21</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>3,4,2,3,6</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.9<br><sub>0,2,5,5,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>0,0,3,3,7</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.3 | 1.7 | 17.8 |
| Jake LaRavia | 99% | 23.0<br><sub>33,18,28,24,18</sub> | 6.7<br><sub>9,4,5,8,15</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>5,3,5,4,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.5<br><sub>1,0,1,3,1</sub> |  | 0.7<br><sub>1,1,1,1,2</sub> |  | 1.1 | 0.6 | 0.9 | 12.3 |
| Matisse Thybulle | 99% | 20.0<br><sub>23,16,27,29,24</sub> | 5.1<br><sub>3,0,13,4,0</sub> | 5.5 · –<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>1,4,2,1,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0<br><sub>3,0,0,2,2</sub> |  | 0.7<br><sub>1,0,3,1,0</sub> |  | 1.9 | 0.6 | 0.7 | 8.3 |
| Ziaire Williams | 99% | 16.9<br><sub>23,18,19,18,16</sub> | 6.5<br><sub>5,16,4,10,2</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>3,1,2,4,1</sub> |  | 0.8<br><sub>1,0,0,2,0</sub> |  | 0.8<br><sub>1,2,0,2,0</sub> |  | 0.8 | 0.2 | 0.6 | 9.7 |
| Sandro Mamukelashvili | 99% | 15.8<br><sub>11,16,13,16,20</sub> | 6.6<br><sub>5,7,7,6,8</sub> |  | 3.6<br><sub>2,6,1,4,5</sub> |  | 1.1<br><sub>0,0,0,3,2</sub> |  | 0.7<br><sub>1,2,1,0,0</sub> |  | 0.5 | 0.4 | 0.6 | 11.3 |
| Collin Sexton | 99% | 13.8<br><sub>12,13,20,20,8</sub> | 8.3<br><sub>10,10,14,11,6</sub> |  | 1.5<br><sub>1,0,4,1,0</sub> |  | 1.8<br><sub>1,1,5,1,3</sub> |  | 0.8<br><sub>2,2,2,1,0</sub> |  | 0.6 | 0.1 | 1.2 | 11.6 |
| Carson Cooper | 52% | 11.1<br><sub>-,-,-,14,15</sub> | 2.8<br><sub>-,-,-,0,4</sub> |  | 3.3<br><sub>-,-,-,5,1</sub> |  | 0.8<br><sub>-,-,-,0,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.3 | 0.6 | 6.9 |
| AK Okereke | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Arthur Kaluma | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Jarred Vanderbilt | 52% | 7.8<br><sub>11,11,14,-,-</sub> | 1.7<br><sub>2,0,2,-,-</sub> |  | 2.6<br><sub>4,6,6,-,-</sub> |  | 0.6<br><sub>1,2,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.1 | 0.3 | 4.8 |
| Adou Thiero | 91% | 7.2<br><sub>-,16,9,12,2</sub> | 2.2<br><sub>-,3,0,3,0</sub> |  | 1.6<br><sub>-,6,1,3,0</sub> |  | 0.4<br><sub>-,1,0,0,0</sub> |  | 0.1<br><sub>-,0,0,1,0</sub> |  | 0.3 | 0.4 | 0.4 | 4.2 |
| Kevon Looney | 25% | 6.6<br><sub>-,7,-,-,-</sub> | 1.7<br><sub>-,2,-,-,-</sub> |  | 2.8<br><sub>-,3,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.9 |
| Cameron Carr | 54% | 6.0<br><sub>-,12,5,-,-</sub> | 3.1<br><sub>-,11,2,-,-</sub> |  | 0.9<br><sub>-,2,1,-,-</sub> |  | 0.4<br><sub>-,1,1,-,-</sub> |  | 0.3<br><sub>-,3,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.4 |
| Jaden Hardy | 52% | 6.0<br><sub>-,6,6,-,2</sub> | 3.8<br><sub>-,6,0,-,3</sub> |  | 0.7<br><sub>-,0,0,-,1</sub> |  | 0.7<br><sub>-,2,1,-,0</sub> |  | 0.5<br><sub>-,2,0,-,1</sub> |  | 0.2 | 0.1 | 0.5 | 5.2 |
| Bronny James | 52% | 5.4<br><sub>-,9,6,-,2</sub> | 2.0<br><sub>-,0,7,-,0</sub> |  | 0.4<br><sub>-,0,1,-,0</sub> |  | 0.2<br><sub>-,0,0,-,0</sub> |  | 0.1<br><sub>-,0,1,-,0</sub> |  | 0.2 | 0.1 | 0.4 | 2.7 |
| Chris Manon | 47% | 5.3<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.1 |

</details>

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson | 98% | 34.5<br><sub>29,-,39,30,32</sub> | 22.1<br><sub>8,-,29,12,17</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>3,-,4,3,5</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 3.3<br><sub>0,-,4,2,0</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.5<br><sub>0,-,1,0,0</sub> |  | 1.4 | 0.8 | 2.8 | 30.9 |
| Jeremiah Fears | 99% | 32.4<br><sub>36,39,32,29,30</sub> | 16.3<br><sub>16,24,15,14,8</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>3,5,5,4,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 5.3<br><sub>5,6,4,6,3</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>0,2,0,0,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.4 | 0.5 | 2.8 | 25.8 |
| Jalen Green | 99% | 29.3<br><sub>34,35,19,27,28</sub> | 15.8<br><sub>16,19,11,14,19</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>4,0,1,1,2</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 3.1<br><sub>5,1,0,1,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>2,2,1,1,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.3 | 2.2 | 22.2 |
| Derik Queen | 99% | 22.6<br><sub>16,25,15,20,21</sub> | 10.9<br><sub>2,7,8,6,15</sub> |  | 7.0<br><sub>4,6,5,9,10</sub> |  | 2.7<br><sub>3,3,2,5,6</sub> |  | 0.3<br><sub>0,1,0,0,0</sub> |  | 1.1 | 0.9 | 2.2 | 20.6 |
| Bryce McGowens | 91% | 22.1<br><sub>14,23,18,7,27</sub> | 8.2<br><sub>2,9,0,0,2</sub> |  | 2.4<br><sub>3,1,2,0,3</sub> |  | 1.4<br><sub>1,1,0,0,1</sub> |  | 0.8<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.3 | 0.9 | 12.0 |
| Herbert Jones | 99% | 20.3<br><sub>12,17,19,21,17</sub> | 5.6<br><sub>3,5,3,4,1</sub> |  | 2.1<br><sub>1,2,0,5,1</sub> |  | 1.5<br><sub>2,0,0,0,2</sub> |  | 0.6<br><sub>1,1,0,0,0</sub> |  | 1.2 | 0.3 | 1.0 | 9.2 |
| Bennedict Mathurin | 88% | 19.7<br><sub>-,-,-,10,25</sub> | 9.3<br><sub>-,-,-,6,20</sub> |  | 2.9<br><sub>-,-,-,1,3</sub> |  | 1.4<br><sub>-,-,-,1,1</sub> |  | 0.7<br><sub>-,-,-,1,2</sub> |  | 0.5 | 0.2 | 1.3 | 13.7 |
| Trendon Watford | 98% | 18.9<br><sub>20,22,7,16,20</sub> | 5.9<br><sub>12,5,0,3,2</sub> |  | 3.6<br><sub>3,6,0,2,5</sub> |  | 1.5<br><sub>0,3,0,1,1</sub> |  | 0.3<br><sub>2,0,0,1,0</sub> |  | 0.6 | 0.4 | 1.1 | 11.0 |
| Yves Missi | 99% | 16.1<br><sub>23,19,17,6,7</sub> | 5.2<br><sub>7,2,6,2,2</sub> |  | 5.3<br><sub>6,6,6,2,3</sub> |  | 0.9<br><sub>0,4,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.8 | 0.7 | 11.4 |
| DeAndre Jordan | 64% | 15.3<br><sub>-,1,17,15,19</sub> | 3.9<br><sub>-,0,2,0,7</sub> |  | 5.8<br><sub>-,0,7,6,5</sub> |  | 0.8<br><sub>-,0,0,0,3</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.8 | 10.5 |
| Karlo Matkovic | 67% | 12.4<br><sub>-,-,-,3,7</sub> | 4.5<br><sub>-,-,-,2,2</sub> |  | 2.8<br><sub>-,-,-,1,1</sub> |  | 0.6<br><sub>-,-,-,0,1</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.5 | 0.6 | 7.9 |
| Jaron Pierre Jr. | 58% | 12.3<br><sub>-,-,-,-,-</sub> | 5.3<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.7 | 8.0 |
| Terance Mann | 58% | 9.9<br><sub>-,-,-,8,7</sub> | 2.2<br><sub>-,-,-,6,2</sub> |  | 1.1<br><sub>-,-,-,1,0</sub> |  | 0.8<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,2,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.2 |
| AJ Johnson | 35% | 7.7<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.9 |
| Julian Reese | 52% | 6.9<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.3 | 3.6 |
| Malik Dia | 48% | 6.8<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.5 |

</details>

<details><summary>if Michael Porter Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic (LAL) | 99% | 34.2<br><sub>36,24,-,-,35</sub> | 34.2<br><sub>39,24,-,-,40</sub> | 33.5 · –<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>6,2,-,-,3</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 8.0<br><sub>7,8,-,-,10</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 4.2<br><sub>5,4,-,-,6</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.7 | 0.5 | 4.2 | 48.5 |
| Austin Reaves (LAL) | 99% | 34.2<br><sub>37,27,34,36,35</sub> | 23.6<br><sub>16,18,25,40,19</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>2,3,7,3,2</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 5.6<br><sub>6,4,6,9,7</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>0,1,1,4,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.4 | 3.0 | 33.4 |
| Walker Kessler (LAL) | 99% | 29.7<br><sub>34,25,28,34,33</sub> | 10.7<br><sub>17,5,7,5,13</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 11.7<br><sub>20,4,15,11,14</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>3,0,1,3,3</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.7 | 3.0 | 1.4 | 24.3 |
| Quentin Grimes (LAL) | 99% | 27.7<br><sub>20,22,32,36,30</sub> | 11.8<br><sub>3,4,18,23,21</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>3,4,2,3,6</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 3.0<br><sub>0,2,5,5,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>0,0,3,3,7</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.3 | 1.7 | 17.9 |
| Jake LaRavia (LAL) | 99% | 23.0<br><sub>33,18,28,24,18</sub> | 6.7<br><sub>9,4,5,8,15</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>5,3,5,4,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.5<br><sub>1,0,1,3,1</sub> |  | 0.7<br><sub>1,1,1,1,2</sub> |  | 1.1 | 0.6 | 0.9 | 12.3 |
| Matisse Thybulle (LAL) | 99% | 20.1<br><sub>23,16,27,29,24</sub> | 5.1<br><sub>3,0,13,4,0</sub> | 5.5 · –<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>1,4,2,1,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0<br><sub>3,0,0,2,2</sub> |  | 0.7<br><sub>1,0,3,1,0</sub> |  | 1.9 | 0.6 | 0.7 | 8.3 |
| Ziaire Williams (LAL) | 99% | 16.9<br><sub>23,18,19,18,16</sub> | 6.5<br><sub>5,16,4,10,2</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>3,1,2,4,1</sub> |  | 0.8<br><sub>1,0,0,2,0</sub> |  | 0.8<br><sub>1,2,0,2,0</sub> |  | 0.7 | 0.2 | 0.6 | 9.6 |
| Sandro Mamukelashvili (LAL) | 99% | 15.8<br><sub>11,16,13,16,20</sub> | 6.5<br><sub>5,7,7,6,8</sub> |  | 3.6<br><sub>2,6,1,4,5</sub> |  | 1.1<br><sub>0,0,0,3,2</sub> |  | 0.7<br><sub>1,2,1,0,0</sub> |  | 0.5 | 0.4 | 0.6 | 11.2 |
| Collin Sexton (LAL) | 99% | 13.6<br><sub>12,13,20,20,8</sub> | 8.1<br><sub>10,10,14,11,6</sub> |  | 1.5<br><sub>1,0,4,1,0</sub> |  | 1.8<br><sub>1,1,5,1,3</sub> |  | 0.8<br><sub>2,2,2,1,0</sub> |  | 0.6 | 0.1 | 1.1 | 11.4 |
| Carson Cooper (LAL) | 52% | 11.0<br><sub>-,-,-,14,15</sub> | 2.7<br><sub>-,-,-,0,4</sub> |  | 3.2<br><sub>-,-,-,5,1</sub> |  | 0.9<br><sub>-,-,-,0,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.3 | 0.6 | 6.8 |
| AK Okereke (LAL) | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Jarred Vanderbilt (LAL) | 52% | 7.7<br><sub>11,11,14,-,-</sub> | 1.6<br><sub>2,0,2,-,-</sub> |  | 2.5<br><sub>4,6,6,-,-</sub> |  | 0.5<br><sub>1,2,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.1 | 0.3 | 4.7 |
| Adou Thiero (LAL) | 91% | 7.2<br><sub>-,16,9,12,2</sub> | 2.2<br><sub>-,3,0,3,0</sub> |  | 1.6<br><sub>-,6,1,3,0</sub> |  | 0.4<br><sub>-,1,0,0,0</sub> |  | 0.1<br><sub>-,0,0,1,0</sub> |  | 0.3 | 0.4 | 0.4 | 4.2 |
| Kevon Looney (LAL) | 25% | 6.6<br><sub>-,7,-,-,-</sub> | 1.6<br><sub>-,2,-,-,-</sub> |  | 2.8<br><sub>-,3,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.8 |
| Cameron Carr (LAL) | 54% | 6.0<br><sub>-,12,5,-,-</sub> | 3.1<br><sub>-,11,2,-,-</sub> |  | 0.9<br><sub>-,2,1,-,-</sub> |  | 0.4<br><sub>-,1,1,-,-</sub> |  | 0.3<br><sub>-,3,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.4 |
| Jaden Hardy (LAL) | 52% | 6.0<br><sub>-,6,6,-,2</sub> | 3.8<br><sub>-,6,0,-,3</sub> |  | 0.7<br><sub>-,0,0,-,1</sub> |  | 0.7<br><sub>-,2,1,-,0</sub> |  | 0.4<br><sub>-,2,0,-,1</sub> |  | 0.2 | 0.1 | 0.5 | 5.2 |
| Bronny James (LAL) | 52% | 5.4<br><sub>-,9,6,-,2</sub> | 2.0<br><sub>-,0,7,-,0</sub> |  | 0.4<br><sub>-,0,1,-,0</sub> |  | 0.2<br><sub>-,0,0,-,0</sub> |  | 0.1<br><sub>-,0,1,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 2.6 |
| Chris Manon (LAL) | 47% | 5.3<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.1 |
| Zion Williamson (NOP) | 98% | 32.2<br><sub>29,-,39,30,32</sub> | 20.2<br><sub>8,-,29,12,17</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>3,-,4,3,5</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 3.0<br><sub>0,-,4,2,0</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.4<br><sub>0,-,1,0,0</sub> |  | 1.3 | 0.7 | 2.7 | 28.3 |
| Michael Porter Jr. (NOP) | 100% | 30.4<br><sub>31,28,32,25,-</sub> | 16.9<br><sub>11,11,19,10,-</sub> | 16.5 · – | 6.1<br><sub>10,9,9,0,-</sub> | 5.5 | 2.0<br><sub>4,1,3,2,-</sub> |  | 2.3<br><sub>2,1,1,2,-</sub> | 2.5 | 0.8 | 0.3 | 1.7 | 24.9 |
| Jeremiah Fears (NOP) | 99% | 29.9<br><sub>36,39,32,29,30</sub> | 14.3<br><sub>16,24,15,14,8</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>3,5,5,4,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.9<br><sub>5,6,4,6,3</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>0,2,0,0,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.3 | 0.5 | 2.6 | 23.1 |
| Jalen Green (NOP) | 99% | 27.5<br><sub>34,35,19,27,28</sub> | 14.3<br><sub>16,19,11,14,19</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>4,0,1,1,2</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 2.8<br><sub>5,1,0,1,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>2,2,1,1,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.3 | 2.0 | 20.2 |
| Derik Queen (NOP) | 99% | 20.1<br><sub>16,25,15,20,21</sub> | 9.5<br><sub>2,7,8,6,15</sub> |  | 6.3<br><sub>4,6,5,9,10</sub> |  | 2.4<br><sub>3,3,2,5,6</sub> |  | 0.3<br><sub>0,1,0,0,0</sub> |  | 1.0 | 0.9 | 2.0 | 18.2 |
| Herbert Jones (NOP) | 99% | 18.1<br><sub>12,17,19,21,17</sub> | 4.8<br><sub>3,5,3,4,1</sub> |  | 1.9<br><sub>1,2,0,5,1</sub> |  | 1.2<br><sub>2,0,0,0,2</sub> |  | 0.5<br><sub>1,1,0,0,0</sub> |  | 1.1 | 0.3 | 0.8 | 7.9 |
| Bryce McGowens (NOP) | 91% | 17.6<br><sub>14,23,18,7,27</sub> | 6.3<br><sub>2,9,0,0,2</sub> |  | 1.9<br><sub>3,1,2,0,3</sub> |  | 1.1<br><sub>1,1,0,0,1</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.2 | 0.7 | 9.3 |
| Bennedict Mathurin (NOP) | 88% | 16.9<br><sub>-,-,-,10,25</sub> | 7.8<br><sub>-,-,-,6,20</sub> |  | 2.4<br><sub>-,-,-,1,3</sub> |  | 1.2<br><sub>-,-,-,1,1</sub> |  | 0.6<br><sub>-,-,-,1,2</sub> |  | 0.5 | 0.1 | 1.1 | 11.4 |
| Trendon Watford (NOP) | 98% | 16.4<br><sub>20,22,7,16,20</sub> | 4.9<br><sub>12,5,0,3,2</sub> |  | 3.1<br><sub>3,6,0,2,5</sub> |  | 1.3<br><sub>0,3,0,1,1</sub> |  | 0.3<br><sub>2,0,0,1,0</sub> |  | 0.5 | 0.3 | 1.0 | 9.3 |
| DeAndre Jordan (NOP) | 64% | 13.9<br><sub>-,1,17,15,19</sub> | 3.3<br><sub>-,0,2,0,7</sub> |  | 5.3<br><sub>-,0,7,6,5</sub> |  | 0.8<br><sub>-,0,0,0,3</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.4 | 0.7 | 9.4 |
| Yves Missi (NOP) | 99% | 13.2<br><sub>23,19,17,6,7</sub> | 3.9<br><sub>7,2,6,2,2</sub> |  | 4.4<br><sub>6,6,6,2,3</sub> |  | 0.7<br><sub>0,4,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.7 | 0.6 | 9.1 |
| Karlo Matkovic (NOP) | 67% | 9.1<br><sub>-,-,-,3,7</sub> | 3.0<br><sub>-,-,-,2,2</sub> |  | 2.1<br><sub>-,-,-,1,1</sub> |  | 0.4<br><sub>-,-,-,0,1</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.3 | 0.4 | 5.6 |
| Jaron Pierre Jr. (NOP) | 58% | 8.8<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.7 |
| Terance Mann (NOP) | 58% | 7.7<br><sub>-,-,-,8,7</sub> | 1.7<br><sub>-,-,-,6,2</sub> |  | 0.8<br><sub>-,-,-,1,0</sub> |  | 0.7<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,2,0</sub> |  | 0.2 | 0.1 | 0.3 | 3.2 |
| AJ Johnson (NOP) | 35% | 6.4<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.3 |
| Julian Reese (NOP) | 52% | 5.9<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.1 |
| Malik Dia (NOP) | 48% | 5.8<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.1 |

</details>

<details><summary>if Saddiq Bey plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves (LAL) | 99% | 34.3<br><sub>37,27,34,36,35</sub> | 23.6<br><sub>16,18,25,40,19</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>2,3,7,3,2</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 5.7<br><sub>6,4,6,9,7</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>0,1,1,4,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.4 | 3.0 | 33.4 |
| Luka Doncic (LAL) | 99% | 34.1<br><sub>36,24,-,-,35</sub> | 34.3<br><sub>39,24,-,-,40</sub> | 33.5 · –<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>6,2,-,-,3</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 8.0<br><sub>7,8,-,-,10</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 4.2<br><sub>5,4,-,-,6</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.7 | 0.5 | 4.1 | 48.5 |
| Walker Kessler (LAL) | 99% | 29.7<br><sub>34,25,28,34,33</sub> | 10.7<br><sub>17,5,7,5,13</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 11.8<br><sub>20,4,15,11,14</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>3,0,1,3,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 3.0 | 1.4 | 24.3 |
| Quentin Grimes (LAL) | 99% | 27.7<br><sub>20,22,32,36,30</sub> | 11.8<br><sub>3,4,18,23,21</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>3,4,2,3,6</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.9<br><sub>0,2,5,5,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>0,0,3,3,7</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.3 | 1.7 | 17.9 |
| Jake LaRavia (LAL) | 99% | 22.9<br><sub>33,18,28,24,18</sub> | 6.7<br><sub>9,4,5,8,15</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>5,3,5,4,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.5<br><sub>1,0,1,3,1</sub> |  | 0.7<br><sub>1,1,1,1,2</sub> |  | 1.1 | 0.6 | 0.9 | 12.2 |
| Matisse Thybulle (LAL) | 99% | 20.0<br><sub>23,16,27,29,24</sub> | 5.0<br><sub>3,0,13,4,0</sub> | 5.5 · –<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>1,4,2,1,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0<br><sub>3,0,0,2,2</sub> |  | 0.7<br><sub>1,0,3,1,0</sub> |  | 1.9 | 0.6 | 0.7 | 8.3 |
| Ziaire Williams (LAL) | 99% | 16.9<br><sub>23,18,19,18,16</sub> | 6.5<br><sub>5,16,4,10,2</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>3,1,2,4,1</sub> |  | 0.8<br><sub>1,0,0,2,0</sub> |  | 0.8<br><sub>1,2,0,2,0</sub> |  | 0.7 | 0.2 | 0.6 | 9.7 |
| Sandro Mamukelashvili (LAL) | 99% | 15.8<br><sub>11,16,13,16,20</sub> | 6.6<br><sub>5,7,7,6,8</sub> |  | 3.6<br><sub>2,6,1,4,5</sub> |  | 1.1<br><sub>0,0,0,3,2</sub> |  | 0.7<br><sub>1,2,1,0,0</sub> |  | 0.5 | 0.4 | 0.6 | 11.3 |
| Collin Sexton (LAL) | 99% | 13.7<br><sub>12,13,20,20,8</sub> | 8.2<br><sub>10,10,14,11,6</sub> |  | 1.4<br><sub>1,0,4,1,0</sub> |  | 1.8<br><sub>1,1,5,1,3</sub> |  | 0.8<br><sub>2,2,2,1,0</sub> |  | 0.6 | 0.1 | 1.2 | 11.4 |
| Carson Cooper (LAL) | 52% | 11.1<br><sub>-,-,-,14,15</sub> | 2.8<br><sub>-,-,-,0,4</sub> |  | 3.3<br><sub>-,-,-,5,1</sub> |  | 0.9<br><sub>-,-,-,0,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.3 | 0.6 | 6.9 |
| AK Okereke (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Arthur Kaluma (LAL) | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.8 |
| Jarred Vanderbilt (LAL) | 52% | 7.7<br><sub>11,11,14,-,-</sub> | 1.6<br><sub>2,0,2,-,-</sub> |  | 2.5<br><sub>4,6,6,-,-</sub> |  | 0.5<br><sub>1,2,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.1 | 0.3 | 4.7 |
| Adou Thiero (LAL) | 91% | 7.2<br><sub>-,16,9,12,2</sub> | 2.2<br><sub>-,3,0,3,0</sub> |  | 1.6<br><sub>-,6,1,3,0</sub> |  | 0.4<br><sub>-,1,0,0,0</sub> |  | 0.1<br><sub>-,0,0,1,0</sub> |  | 0.3 | 0.4 | 0.4 | 4.2 |
| Kevon Looney (LAL) | 25% | 6.7<br><sub>-,7,-,-,-</sub> | 1.6<br><sub>-,2,-,-,-</sub> |  | 2.8<br><sub>-,3,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.9 |
| Cameron Carr (LAL) | 54% | 6.1<br><sub>-,12,5,-,-</sub> | 3.1<br><sub>-,11,2,-,-</sub> |  | 0.9<br><sub>-,2,1,-,-</sub> |  | 0.4<br><sub>-,1,1,-,-</sub> |  | 0.3<br><sub>-,3,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.4 |
| Jaden Hardy (LAL) | 52% | 6.0<br><sub>-,6,6,-,2</sub> | 3.9<br><sub>-,6,0,-,3</sub> |  | 0.7<br><sub>-,0,0,-,1</sub> |  | 0.7<br><sub>-,2,1,-,0</sub> |  | 0.5<br><sub>-,2,0,-,1</sub> |  | 0.2 | 0.1 | 0.5 | 5.2 |
| Bronny James (LAL) | 52% | 5.4<br><sub>-,9,6,-,2</sub> | 2.0<br><sub>-,0,7,-,0</sub> |  | 0.4<br><sub>-,0,1,-,0</sub> |  | 0.2<br><sub>-,0,0,-,0</sub> |  | 0.1<br><sub>-,0,1,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 2.6 |
| Chris Manon (LAL) | 47% | 5.4<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.1 |
| Zion Williamson (NOP) | 98% | 32.1<br><sub>29,-,39,30,32</sub> | 20.3<br><sub>8,-,29,12,17</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>3,-,4,3,5</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 3.1<br><sub>0,-,4,2,0</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.4<br><sub>0,-,1,0,0</sub> |  | 1.3 | 0.7 | 2.7 | 28.5 |
| Jeremiah Fears (NOP) | 99% | 30.0<br><sub>36,39,32,29,30</sub> | 14.4<br><sub>16,24,15,14,8</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>3,5,5,4,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.9<br><sub>5,6,4,6,3</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.0<br><sub>0,2,0,0,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.3 | 0.5 | 2.7 | 23.2 |
| Jalen Green (NOP) | 99% | 27.6<br><sub>34,35,19,27,28</sub> | 14.6<br><sub>16,19,11,14,19</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>4,0,1,1,2</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 2.9<br><sub>5,1,0,1,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>2,2,1,1,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.3 | 2.0 | 20.6 |
| Saddiq Bey (NOP) | 100% | 25.3<br><sub>26,31,25,23,-</sub> | 13.1<br><sub>13,16,17,16,-</sub> |  | 4.0<br><sub>4,6,8,3,-</sub> |  | 1.9<br><sub>1,2,2,2,-</sub> |  | 1.7<br><sub>3,2,2,2,-</sub> |  | 0.9 | 0.2 | 0.9 | 19.0 |
| Derik Queen (NOP) | 99% | 20.7<br><sub>16,25,15,20,21</sub> | 9.9<br><sub>2,7,8,6,15</sub> |  | 6.5<br><sub>4,6,5,9,10</sub> |  | 2.5<br><sub>3,3,2,5,6</sub> |  | 0.3<br><sub>0,1,0,0,0</sub> |  | 1.0 | 0.9 | 2.0 | 18.8 |
| Bryce McGowens (NOP) | 91% | 18.9<br><sub>14,23,18,7,27</sub> | 7.0<br><sub>2,9,0,0,2</sub> |  | 2.1<br><sub>3,1,2,0,3</sub> |  | 1.1<br><sub>1,1,0,0,1</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.2 | 0.8 | 10.2 |
| Herbert Jones (NOP) | 99% | 18.6<br><sub>12,17,19,21,17</sub> | 5.1<br><sub>3,5,3,4,1</sub> |  | 1.9<br><sub>1,2,0,5,1</sub> |  | 1.3<br><sub>2,0,0,0,2</sub> |  | 0.6<br><sub>1,1,0,0,0</sub> |  | 1.1 | 0.3 | 0.9 | 8.4 |
| Bennedict Mathurin (NOP) | 88% | 17.9<br><sub>-,-,-,10,25</sub> | 8.5<br><sub>-,-,-,6,20</sub> |  | 2.5<br><sub>-,-,-,1,3</sub> |  | 1.3<br><sub>-,-,-,1,1</sub> |  | 0.6<br><sub>-,-,-,1,2</sub> |  | 0.5 | 0.1 | 1.2 | 12.3 |
| Trendon Watford (NOP) | 98% | 17.1<br><sub>20,22,7,16,20</sub> | 5.2<br><sub>12,5,0,3,2</sub> |  | 3.3<br><sub>3,6,0,2,5</sub> |  | 1.3<br><sub>0,3,0,1,1</sub> |  | 0.3<br><sub>2,0,0,1,0</sub> |  | 0.5 | 0.3 | 1.1 | 9.8 |
| DeAndre Jordan (NOP) | 64% | 14.4<br><sub>-,1,17,15,19</sub> | 3.5<br><sub>-,0,2,0,7</sub> |  | 5.5<br><sub>-,0,7,6,5</sub> |  | 0.8<br><sub>-,0,0,0,3</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.4 | 0.7 | 9.7 |
| Yves Missi (NOP) | 99% | 13.8<br><sub>23,19,17,6,7</sub> | 4.3<br><sub>7,2,6,2,2</sub> |  | 4.7<br><sub>6,6,6,2,3</sub> |  | 0.8<br><sub>0,4,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.7 | 0.6 | 9.7 |
| Karlo Matkovic (NOP) | 67% | 9.8<br><sub>-,-,-,3,7</sub> | 3.3<br><sub>-,-,-,2,2</sub> |  | 2.3<br><sub>-,-,-,1,1</sub> |  | 0.5<br><sub>-,-,-,0,1</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 6.1 |
| Jaron Pierre Jr. (NOP) | 58% | 9.3<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.1 |
| Terance Mann (NOP) | 58% | 7.9<br><sub>-,-,-,8,7</sub> | 1.8<br><sub>-,-,-,6,2</sub> |  | 0.9<br><sub>-,-,-,1,0</sub> |  | 0.7<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,2,0</sub> |  | 0.2 | 0.1 | 0.3 | 3.3 |
| AJ Johnson (NOP) | 35% | 6.5<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.4 |
| Julian Reese (NOP) | 52% | 6.1<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 3.3 |
| Malik Dia (NOP) | 48% | 5.9<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.0 |

</details>


### MIA @ OKC
Out: Chet Holmgren (OKC), Ajay Mitchell (OKC), Cason Wallace (OKC), Jalen Williams (OKC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Giannis Antetokounmpo PTS under 26.5 | MIA @ OKC | draftkings | 1.97 | 1.97 | 1.65 | 60.5% | 47.4% | 50.8% | +0.0% | +19.2% | 0.0% |

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bam Adebayo | 99% | 34.9<br><sub>36,28,22,36,36</sub> | 19.2<br><sub>24,4,10,26,17</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 9.2<br><sub>8,6,7,10,6</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>0,7,2,6,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>0,0,0,1,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.6 | 2.1 | 32.1 |
| Davion Mitchell | 91% | 34.2<br><sub>33,32,20,37,37</sub> | 12.7<br><sub>14,12,4,11,11</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>3,2,3,2,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 7.9<br><sub>9,9,2,6,9</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>1,1,1,1,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.2 | 2.3 | 23.4 |
| Giannis Antetokounmpo | 97% | 33.6<br><sub>29,25,28,35,34</sub> | 25.1<br><sub>24,28,21,27,12</sub> | 26.5 · –<br><sub>o 49% · u 51%</sub> | 12.2<br><sub>9,9,7,10,9</sub> | 12.5<br><sub>o 45% · u 55%</sub> | 5.3<br><sub>4,3,1,5,4</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 0.8<br><sub>1,2,2,3,0</sub> |  | 0.9 | 1.0 | 3.2 | 42.6 |
| Pelle Larsson | 98% | 23.9<br><sub>33,24,18,25,18</sub> | 9.5<br><sub>20,11,4,13,10</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>10,0,1,4,3</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 2.3<br><sub>2,4,0,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9<br><sub>2,2,0,1,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.6 | 0.2 | 1.5 | 14.6 |
| Klay Thompson | 99% | 23.8<br><sub>30,23,19,22,26</sub> | 12.2<br><sub>18,14,2,16,13</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>1,3,2,1,1</sub> |  | 1.6<br><sub>2,1,2,0,1</sub> |  | 2.3<br><sub>4,3,0,3,4</sub> | 3.5<br><sub>o 37% · u 63%</sub> | 0.5 | 0.6 | 0.9 | 15.7 |
| Andrew Wiggins | 88% | 16.8<br><sub>18,14,27,24,6</sub> | 6.7<br><sub>5,7,9,8,0</sub> | 5.5 · –<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>1,1,3,2,0</sub> |  | 1.0<br><sub>3,1,0,0,1</sub> |  | 0.8<br><sub>1,1,1,2,0</sub> |  | 0.5 | 0.4 | 0.8 | 10.0 |
| Nikola Jovic | 96% | 16.0<br><sub>22,17,18,12,22</sub> | 6.0<br><sub>10,4,5,2,6</sub> |  | 2.7<br><sub>2,2,0,2,4</sub> |  | 2.0<br><sub>4,0,2,3,4</sub> |  | 0.8<br><sub>2,1,1,0,1</sub> |  | 0.4 | 0.3 | 0.9 | 10.8 |
| Ryan Conwell | 99% | 14.1<br><sub>15,13,18,26,4</sub> | 5.5<br><sub>3,8,3,9,0</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 1.1<br><sub>1,1,2,1,0</sub> |  | 1.0<br><sub>4,0,4,2,0</sub> |  | 0.8<br><sub>1,2,1,2,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.4 | 0.1 | 0.7 | 7.6 |
| Myron Gardner | 67% | 13.2<br><sub>5,16,8,-,26</sub> | 4.9<br><sub>2,5,6,-,17</sub> |  | 3.0<br><sub>2,2,1,-,7</sub> |  | 0.9<br><sub>0,1,0,-,1</sub> |  | 0.6<br><sub>0,1,2,-,5</sub> |  | 0.4 | 0.3 | 0.7 | 8.8 |
| Tim Hardaway Jr. | 58% | 13.1<br><sub>-,10,10,-,18</sub> | 6.2<br><sub>-,13,6,-,8</sub> |  | 1.4<br><sub>-,2,0,-,0</sub> |  | 0.7<br><sub>-,1,0,-,1</sub> |  | 0.9<br><sub>-,3,2,-,2</sub> |  | 0.3 | 0.1 | 0.4 | 8.2 |
| Bobby Portis | 99% | 11.9<br><sub>19,16,20,12,4</sub> | 5.5<br><sub>8,2,8,11,0</sub> |  | 3.2<br><sub>4,4,2,4,0</sub> |  | 0.7<br><sub>1,1,2,1,1</sub> |  | 0.7<br><sub>2,0,2,3,0</sub> |  | 0.3 | 0.2 | 0.5 | 9.4 |
| Dru Smith | 76% | 11.5<br><sub>-,7,24,10,9</sub> | 3.1<br><sub>-,0,7,0,5</sub> |  | 1.5<br><sub>-,0,4,2,1</sub> |  | 1.8<br><sub>-,2,4,6,0</sub> |  | 0.2<br><sub>-,0,1,0,1</sub> |  | 0.8 | 0.2 | 0.7 | 6.5 |
| Simone Fontecchio | 48% | 7.2<br><sub>-,7,4,-,-</sub> | 3.5<br><sub>-,0,0,-,-</sub> |  | 1.3<br><sub>-,2,1,-,-</sub> |  | 0.5<br><sub>-,0,0,-,-</sub> |  | 0.4<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.2 |
| Keshad Johnson | 52% | 6.2<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.5 |
| Nick Richards | 48% | 5.9<br><sub>-,7,4,-,-</sub> | 2.7<br><sub>-,2,0,-,-</sub> |  | 2.1<br><sub>-,2,1,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.1 | 0.2 | 0.5 | 5.1 |

</details>

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 35.2<br><sub>36,35,38,-,35</sub> | 34.9<br><sub>31,20,38,-,40</sub> | 31.5 · –<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>2,4,4,-,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 6.8<br><sub>4,4,7,-,9</sub> | 5.5<br><sub>o 59% · u 41%</sub> | 2.1<br><sub>1,3,2,-,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.4 | 1.0 | 2.6 | 45.9 |
| Jared McCain | 99% | 31.3<br><sub>31,34,34,31,32</sub> | 19.4<br><sub>15,22,31,29,16</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>4,5,5,5,1</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 2.2<br><sub>2,3,1,5,2</sub> |  | 3.0<br><sub>2,4,5,5,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 0.8 | 0.2 | 1.5 | 24.8 |
| Isaiah Hartenstein | 72% | 29.0<br><sub>34,32,32,-,32</sub> | 10.1<br><sub>19,13,8,-,16</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 11.3<br><sub>12,11,9,-,8</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>2,6,2,-,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 0.4<br><sub>2,1,2,-,2</sub> |  | 1.0 | 0.8 | 1.7 | 25.1 |
| Aday Mara | 91% | 27.2<br><sub>30,31,25,29,30</sub> | 13.0<br><sub>16,25,13,13,13</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 8.8<br><sub>7,7,10,6,11</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>6,7,0,2,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.1<br><sub>0,0,0,1,0</sub> |  | 0.6 | 1.8 | 1.6 | 24.4 |
| Kenrich Williams | 99% | 25.6<br><sub>26,32,28,24,23</sub> | 10.0<br><sub>14,10,2,10,5</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>2,8,6,3,1</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>0,5,3,2,0</sub> |  | 1.4<br><sub>2,2,0,1,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.8 | 0.2 | 0.7 | 16.5 |
| Bennett Stirtz | 99% | 24.5<br><sub>25,24,18,36,24</sub> | 11.0<br><sub>5,10,2,19,13</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 2.7<br><sub>2,5,1,5,4</sub> |  | 2.4<br><sub>3,3,2,8,1</sub> |  | 1.8<br><sub>1,2,0,3,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.8 | 0.2 | 0.6 | 16.1 |
| Alex Caruso | 58% | 24.3<br><sub>-,-,30,-,29</sub> | 10.7<br><sub>-,-,7,-,11</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>-,-,2,-,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>-,-,5,-,6</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>-,-,0,-,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.3 | 0.5 | 1.2 | 17.5 |
| Nikola Topic | 96% | 15.2<br><sub>17,13,12,22,17</sub> | 6.0<br><sub>5,2,6,20,2</sub> |  | 1.9<br><sub>2,4,2,3,1</sub> |  | 2.6<br><sub>3,2,4,1,2</sub> |  | 0.5<br><sub>1,0,0,5,0</sub> |  | 0.6 | 0.1 | 1.3 | 10.5 |
| Micah Peavy | 76% | 15.1<br><sub>-,4,16,31,-</sub> | 3.8<br><sub>-,0,7,8,-</sub> |  | 3.1<br><sub>-,1,2,7,-</sub> |  | 0.7<br><sub>-,0,1,2,-</sub> |  | 0.3<br><sub>-,0,2,0,-</sub> |  | 0.5 | 0.2 | 0.5 | 7.5 |
| Nique Clifford | 96% | 14.5<br><sub>20,23,7,18,13</sub> | 4.5<br><sub>12,6,0,2,0</sub> |  | 2.3<br><sub>1,2,1,4,1</sub> |  | 0.9<br><sub>2,1,1,0,1</sub> |  | 0.3<br><sub>2,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.6 | 7.8 |
| Jaylin Williams | 52% | 13.8<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.5 | 9.1 |
| Josh Dix | 72% | 11.8<br><sub>16,11,-,26,4</sub> | 2.7<br><sub>0,0,-,8,0</sub> |  | 1.5<br><sub>5,0,-,6,0</sub> |  | 0.8<br><sub>2,1,-,1,0</sub> |  | 0.2<br><sub>0,0,-,2,0</sub> |  | 0.4 | 0.1 | 0.3 | 5.0 |
| Brooks Barnhizer | 66% | 7.2<br><sub>4,-,-,23,1</sub> | 2.4<br><sub>0,-,-,10,0</sub> |  | 1.7<br><sub>1,-,-,1,0</sub> |  | 0.5<br><sub>0,-,-,1,0</sub> |  | 0.1<br><sub>0,-,-,1,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.6 |

</details>


### NYK @ PHX
Out: Dillon Brooks (PHX), Mark Williams (PHX), Mohamed Diawara (NYK), Miles McBride (NYK)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ryan Dunn REB under 4.5 | NYK @ PHX | draftkings | 2.13 | 2.10 | 1.72 | 58.1% | 43.9% | 47.5% | +1.2% | +23.8% | 0.3% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.8–108.2 | NYK 63% | 1.59 / 2.69 | PHX +4.5 | 220.5 | PHX +2.5 covers 43%; o214.5 63% |
| Expected (weighted by chance each plays) | 112.7–108.1 | NYK 63% | 1.59 / 2.69 | PHX +4.5 | 220.5 | PHX +2.5 covers 43%; o214.5 63% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Nickel (NYK) | Day-To-Day | 70% | 5.5 | 2.2 | 0.2 | 0.4 | 0.2 | 0.1 | 0.1 | 0.3 | 2.8 | small |

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 99% | 35.1<br><sub>-,38,38,36,39</sub> | 26.9<br><sub>-,29,32,27,23</sub> | 25.5 · –<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>-,2,7,3,4</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 6.2<br><sub>-,7,5,7,6</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 2.4<br><sub>-,2,1,1,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.8 | 0.2 | 2.6 | 36.0 |
| Mikal Bridges | 99% | 32.7<br><sub>36,40,38,36,33</sub> | 14.0<br><sub>14,27,0,27,14</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>6,1,6,0,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>5,4,5,2,0</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.9<br><sub>2,7,0,3,2</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.5 | 1.3 | 20.4 |
| Karl-Anthony Towns | 99% | 32.3<br><sub>36,38,35,35,37</sub> | 19.6<br><sub>22,22,15,24,20</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 12.3<br><sub>19,15,11,13,13</sub> | 12.5<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>6,3,2,4,8</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>2,0,1,2,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.7 | 2.7 | 36.0 |
| OG Anunoby | 99% | 31.9<br><sub>34,31,36,26,40</sub> | 15.6<br><sub>15,12,8,14,25</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>5,4,6,2,8</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>3,3,3,1,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>3,2,0,2,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.8 | 1.5 | 22.4 |
| Josh Hart | 99% | 31.6<br><sub>35,41,33,35,35</sub> | 9.7<br><sub>9,11,17,3,15</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>8,7,10,11,7</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 4.7<br><sub>4,9,3,6,6</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.3<br><sub>2,1,3,1,3</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.2 | 1.5 | 21.2 |
| Landry Shamet | 88% | 25.9<br><sub>-,-,-,23,24</sub> | 9.7<br><sub>-,-,-,6,5</sub> |  | 2.3<br><sub>-,-,-,3,2</sub> |  | 1.5<br><sub>-,-,-,2,0</sub> |  | 1.7<br><sub>-,-,-,2,0</sub> |  | 0.7 | 0.1 | 0.8 | 13.4 |
| Jose Alvarado | 91% | 15.1<br><sub>29,16,24,16,13</sub> | 5.7<br><sub>10,6,9,7,2</sub> |  | 1.7<br><sub>3,1,3,2,2</sub> |  | 2.1<br><sub>5,0,1,4,5</sub> |  | 0.8<br><sub>2,2,1,1,0</sub> |  | 0.6 | 0.1 | 0.8 | 9.4 |
| Jordan Clarkson | 88% | 12.0<br><sub>-,-,15,14,10</sub> | 5.8<br><sub>-,-,4,3,5</sub> |  | 1.6<br><sub>-,-,2,2,2</sub> |  | 0.8<br><sub>-,-,0,2,0</sub> |  | 0.4<br><sub>-,-,0,1,1</sub> |  | 0.3 | 0.1 | 0.7 | 8.2 |
| James Wiseman | 91% | 10.3<br><sub>12,8,10,13,8</sub> | 3.7<br><sub>2,5,2,2,6</sub> |  | 3.2<br><sub>2,2,2,5,2</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.4 | 0.6 | 7.4 |
| Andre Drummond | 38% | 8.2<br><sub>-,2,-,-,-</sub> | 2.5<br><sub>-,0,-,-,-</sub> |  | 3.4<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 6.4 |
| Tyler Kolek | 67% | 8.2<br><sub>20,10,2,1,-</sub> | 3.0<br><sub>13,0,0,0,-</sub> |  | 1.1<br><sub>1,2,1,0,-</sub> |  | 2.0<br><sub>2,2,1,0,-</sub> |  | 0.2<br><sub>3,0,0,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.0 |
| Pacome Dadiet | 88% | 7.9<br><sub>14,17,10,6,3</sub> | 3.0<br><sub>12,2,4,2,0</sub> |  | 1.0<br><sub>0,1,1,1,0</sub> |  | 0.5<br><sub>1,1,0,0,0</sub> |  | 0.2<br><sub>3,0,0,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.5 |
| Dalton Knecht | 52% | 6.8<br><sub>17,-,-,1,-</sub> | 2.7<br><sub>3,-,-,0,-</sub> |  | 1.0<br><sub>3,-,-,0,-</sub> |  | 0.4<br><sub>0,-,-,0,-</sub> |  | 0.3<br><sub>1,-,-,0,-</sub> |  | 0.1 | 0.1 | 0.2 | 4.1 |
| Jaden Akins | 38% | 5.5<br><sub>6,-,-,-,-</sub> | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 0.7 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 35.5<br><sub>37,28,38,39,38</sub> | 26.4<br><sub>40,26,31,32,36</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>4,2,5,1,1</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 5.2<br><sub>7,1,4,4,6</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>3,2,4,5,5</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.8 | 0.2 | 3.0 | 34.9 |
| Miles Bridges | 99% | 32.8<br><sub>38,27,38,35,40</sub> | 17.1<br><sub>23,8,16,21,33</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>4,4,5,8,6</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>1,0,4,2,6</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>3,0,2,1,6</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.7 | 0.5 | 1.3 | 26.0 |
| Dejounte Murray | 99% | 25.6<br><sub>31,17,22,30,21</sub> | 12.3<br><sub>18,3,9,23,9</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>5,2,0,2,1</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>5,3,1,6,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.1<br><sub>0,1,1,3,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0 | 0.2 | 2.3 | 19.9 |
| Collin Gillespie | 99% | 25.4<br><sub>-,-,27,17,27</sub> | 11.2<br><sub>-,-,14,11,19</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>-,-,3,0,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 3.6<br><sub>-,-,5,2,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>-,-,4,2,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.2 | 1.3 | 18.1 |
| Jordan Goodwin | 99% | 23.0<br><sub>24,24,26,23,27</sub> | 8.2<br><sub>9,6,16,1,3</sub> |  | 4.4<br><sub>6,3,3,5,7</sub> |  | 2.2<br><sub>2,2,2,3,1</sub> |  | 1.3<br><sub>2,2,3,0,1</sub> |  | 1.1 | 0.2 | 0.8 | 14.8 |
| Khaman Maluach | 99% | 20.7<br><sub>23,17,18,29,19</sub> | 6.9<br><sub>2,4,10,2,2</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 6.4<br><sub>7,4,6,9,8</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 0.7<br><sub>1,0,0,2,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.0 | 1.0 | 14.0 |
| Ryan Dunn | 99% | 20.6<br><sub>18,21,23,29,20</sub> | 5.6<br><sub>4,6,7,14,3</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>1,5,5,7,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.2<br><sub>0,0,2,3,2</sub> |  | 0.6<br><sub>0,0,1,1,1</sub> |  | 0.8 | 0.4 | 0.6 | 11.2 |
| Oso Ighodaro | 99% | 20.1<br><sub>23,27,29,18,13</sub> | 5.2<br><sub>4,4,4,4,4</sub> |  | 4.2<br><sub>9,4,1,3,6</sub> |  | 1.9<br><sub>3,3,2,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.6 | 0.9 | 11.3 |
| Luke Kennard | 99% | 17.0<br><sub>18,13,15,15,21</sub> | 6.1<br><sub>12,0,2,2,9</sub> |  | 1.8<br><sub>2,1,2,1,1</sub> |  | 1.3<br><sub>2,1,0,2,1</sub> |  | 0.9<br><sub>2,0,0,0,3</sub> |  | 0.4 | 0.1 | 0.6 | 9.2 |
| Jamaree Bouyea | 63% | 8.6<br><sub>15,31,-,2,-</sub> | 3.2<br><sub>6,11,-,0,-</sub> |  | 1.0<br><sub>1,4,-,0,-</sub> |  | 1.2<br><sub>4,2,-,0,-</sub> |  | 0.1<br><sub>0,1,-,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.5 |
| Rasheer Fleming | 91% | 7.9<br><sub>13,22,4,5,6</sub> | 2.5<br><sub>1,7,0,0,0</sub> |  | 1.5<br><sub>5,5,1,1,2</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.3 | 0.2 | 0.3 | 4.3 |
| Drew Timme | 88% | 7.9<br><sub>-,-,-,-,9</sub> | 3.0<br><sub>-,-,-,-,5</sub> |  | 1.3<br><sub>-,-,-,-,2</sub> |  | 0.6<br><sub>-,-,-,-,1</sub> |  | 0.2<br><sub>-,-,-,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 4.9 |
| Pat Spencer | 47% | 6.3<br><sub>-,9,-,-,-</sub> | 2.3<br><sub>-,7,-,-,-</sub> |  | 0.8<br><sub>-,1,-,-,-</sub> |  | 1.1<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 4.2 |
| Duop Reath | 48% | 5.5<br><sub>-,4,-,-,-</sub> | 2.2<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.5 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-31/`._
